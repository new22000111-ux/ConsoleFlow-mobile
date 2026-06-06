## 2026-06-06 - SharedPreferences Caching
**Learning:** Repeatedly parsing complex JSON data from SharedPreferences causes unnecessary CPU overhead and memory allocations.
**Action:** Use an in-memory cache validated against the raw string content (e.g., `Pair<String, List<T>>`) to safely return deep copies and prevent stale data.
