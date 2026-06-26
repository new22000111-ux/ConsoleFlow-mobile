## $(date +%Y-%m-%d) - Immutable Data Class Copying
**Learning:** `BrowserPlugin` in this codebase is an immutable data class. Therefore, creating a shallow copy of every individual item in the cache list is redundant and adds unnecessary CPU overhead.
**Action:** When returning a cached list of immutable objects, simply create a new list containing references to the existing immutable objects (e.g., `cachedList.toMutableList()`) rather than doing `cachedList.map { it.copy() }.toMutableList()`.
