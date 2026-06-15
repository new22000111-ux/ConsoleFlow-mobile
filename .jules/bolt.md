## 2024-05-23 - [Cache plugins parsing in MainActivity]
**Learning:** [Repeatedly reading complex structured data from SharedPreferences and parsing JSON strings causes high CPU overhead and memory allocations.]
**Action:** [Use an in-memory cache tied to the raw string content for fast validation to prevent CPU overhead and memory allocations. Always copy mutable elements before returning to prevent accidental mutation of the cache.]
