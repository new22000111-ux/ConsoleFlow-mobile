## 2024-06-17 - SharedPreferences JSON Overhead
**Learning:** Storing complex structured data (like list of plugins) as JSON in SharedPreferences causes significant CPU and memory overhead if parsed repeatedly on the UI thread or in tight loops.
**Action:** Use an in-memory cache tying the raw JSON string to the parsed objects (e.g. `@Volatile Pair<String, List<Object>>`) to skip parsing if the raw string has not changed.
