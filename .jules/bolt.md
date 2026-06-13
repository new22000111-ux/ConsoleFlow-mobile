## 2024-05-24 - SharedPreferences parsing overhead
**Learning:** Repeatedly parsing complex JSON structures from SharedPreferences (like Chrome extension payloads) causes high CPU overhead and memory allocations.
**Action:** Cache the parsed results in memory using a Volatile Pair tied to the raw JSON string to ensure fast validation and prevent race conditions. Return deep copies of the list to prevent accidental state modification.
