## 2024-05-24 - SharedPreferences JSON parsing overhead
**Learning:** Parsing large JSON arrays (like Chrome extension payloads) directly from SharedPreferences on frequent events (like page loads) causes significant CPU overhead and memory allocations.
**Action:** As a general codebase pattern, when repeatedly reading complex structured data from SharedPreferences, use an in-memory cache tied to the raw string content for fast validation to prevent CPU overhead and memory allocations.
