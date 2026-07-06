## 2024-07-06 - SharedPreferences JSON parsing overhead
**Learning:** Calling `JSONArray(prefsManager.pluginsJson)` during operations that repeatedly query the extension list causes significant CPU and memory overhead because Android `SharedPreferences` reads strings, but parsing large JSON arrays of objects is inherently slow.
**Action:** Always maintain an in-memory `@Volatile Pair<String, List<Model>>` cache tied to the underlying SharedPreferences JSON string value for complex data objects to fast-track validation and avoid re-parsing on every fetch.
