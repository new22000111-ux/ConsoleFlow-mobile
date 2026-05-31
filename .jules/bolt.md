## 2024-05-31 - Avoid Redundant SharedPreferences Parsing
**Learning:** `getPlugins()` in `MainActivity.kt` was parsing a large JSON string from SharedPreferences on every invocation, causing significant CPU overhead and memory allocations.
**Action:** When repeatedly reading structured data from SharedPreferences, implement an in-memory cache using `@Volatile Pair<String, Data>` to tie the parsed data to the raw string content for fast validation, and always return deep copies to prevent side effects.
