## 2024-05-18 - [Plugins JSON Cache Optimization]
**Learning:** Parsing large JSON strings from SharedPreferences for complex data structures (like Chrome extension payloads) causes significant CPU overhead and memory allocations.
**Action:** Introduce an in-memory cache tied to the raw string content for fast validation to prevent repeated parsing. Return shallow copies of immutable lists to avoid race conditions and stale data.
