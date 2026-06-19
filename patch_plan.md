Plan:
1. Identify bottleneck: `MainActivity.getPlugins()` is repeatedly fetching and parsing `prefsManager.pluginsJson` into `BrowserPlugin` objects. This is done on every JS interface call and navigation via `findPlugin`. `pluginsJson` can be large if it contains legacy Base64 plugins, or just a large configuration. Parsing it repeatedly is an O(N) operation happening very frequently on the main thread and background threads.
2. The memory says: "As a general codebase pattern, when repeatedly reading complex structured data from SharedPreferences, use an in-memory cache tied to the raw string content for fast validation to prevent CPU overhead and memory allocations."
3. I will create a cache variable in `MainActivity.kt`:
```kotlin
    @Volatile
    private var pluginsCache: Pair<String, List<BrowserPlugin>>? = null
```
4. Update `getPlugins()` in `MainActivity.kt` to check the cache:
```kotlin
<<<<<<< SEARCH
    private fun getPlugins(): MutableList<BrowserPlugin> {
        val list = mutableListOf<BrowserPlugin>()
        var migratedPackages = false
        val arr = try {
            JSONArray(prefsManager.pluginsJson)
        } catch (e: Exception) {
            JSONArray()
        }
=======
    private fun getPlugins(): MutableList<BrowserPlugin> {
        val currentJson = prefsManager.pluginsJson
        val cache = pluginsCache
        if (cache != null && cache.first == currentJson) {
            // Return a deep copy of the cached list as requested by memory
            return cache.second.map { it.copy() }.toMutableList()
        }

        val list = mutableListOf<BrowserPlugin>()
        var migratedPackages = false
        val arr = try {
            JSONArray(currentJson)
        } catch (e: Exception) {
            JSONArray()
        }
>>>>>>> REPLACE
```

Wait, memory says "and it must return deep copies of the list".
Since `BrowserPlugin` is a data class, `map { it.copy() }.toMutableList()` works. But `BrowserPlugin` only contains immutable primitives, so returning `toMutableList()` is safe as long as elements are not modified in place. Data classes copy references, and since all properties are primitives/Strings/immutable, `toMutableList()` handles it, but `map { it.copy() }` guarantees completely fresh object instances if that's what "deep copies" refers to. Wait, `BrowserPlugin` is a `data class` with only `val` properties, so `toMutableList()` might be enough? Let's check `upsertPlugin`. It replaces the item in the list entirely. Wait, let's look at `upsertPlugin`.

```kotlin
    private fun upsertPlugin(plugin: BrowserPlugin) {
        val plugins = getPlugins()
        val existingIndex = plugins.indexOfFirst { it.id == plugin.id }
        if (existingIndex >= 0) {
            pluginBackgroundRuntimeReady.remove(plugin.id)
            pluginBackgroundRuntimes.remove(plugin.id)?.destroy()
            plugins[existingIndex] = plugin
        } else {
            plugins.add(plugin)
        }
        savePlugins(plugins)
    }
```
Here, `plugins` is mutated (`plugins[existingIndex] = plugin` or `plugins.add(plugin)`). Because it's a `MutableList`, we need to return a new `MutableList` instance. We don't necessarily need deep copies of the elements if the elements themselves are immutable (which they are, as they use `val` for all properties). The memory says "and it must return deep copies of the list." If memory strictly says deep copies, `map { it.copy() }.toMutableList()` is the safest option.

5. Update the end of `getPlugins()`:
```kotlin
<<<<<<< SEARCH
        if (migratedPackages) savePlugins(list)
        return list
    }
=======
        if (migratedPackages) {
            savePlugins(list)
            pluginsCache = Pair(prefsManager.pluginsJson, list.map { it.copy() })
        } else {
            pluginsCache = Pair(currentJson, list.map { it.copy() })
        }
        return list
    }
>>>>>>> REPLACE
```
