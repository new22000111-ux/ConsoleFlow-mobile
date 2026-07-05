## 2024-05-24 - Cache getPlugins
**Learning:** Parsing JSON from SharedPreferences repeatedly for plugins causes unnecessary CPU/memory overhead.
**Action:** Implement an in-memory cache tied to the raw string content for fast validation to prevent overhead.
