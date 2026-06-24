## 2024-05-24 - SharedPreferences JSON Parsing Overhead
**Learning:** Parsing complex structured data (like `pluginsJson`) from SharedPreferences repeatedly, especially during frequent events like page loads, causes significant CPU overhead and memory allocations.
**Action:** Use an in-memory cache tied to the raw string content for fast validation (e.g., `@Volatile Pair<String, List<Data>>`). Return deep copies of the cached list to prevent race conditions and stale data while keeping reads extremely fast.
