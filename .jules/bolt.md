## 2024-03-24 - JSON Parsing Overhead
**Learning:** Frequent calls to `getPlugins` triggered redundant JSON parsing of the plugins array because it read the raw string from SharedPreferences on every call.
**Action:** Implemented an in-memory cache tied to the raw string content for fast validation to prevent CPU overhead and memory allocations.
