## 2024-06-12 - [SharedPreferences parsing bottleneck]
**Learning:** Parsing JSON from SharedPreferences repeatedly incurs heavy memory and CPU overhead.
**Action:** Use an in-memory cache validated against the original JSON string, combined with defensive deep-copying, to optimize repeated SharedPreferences accesses safely.
