## 2024-05-24 - SharedPreferences JSON Parsing Overhead
**Learning:** Frequent JSON parsing from SharedPreferences (e.g., `pluginsJson`) causes significant CPU overhead and memory allocations, especially when called from JavascriptInterfaces on every page load or plugin action.
**Action:** Use an in-memory cache tied to the raw string content (`@Volatile Pair<String, List<BrowserPlugin>>`) to validate and return deep copies of the parsed data, preventing repeated parsing while avoiding race conditions.
