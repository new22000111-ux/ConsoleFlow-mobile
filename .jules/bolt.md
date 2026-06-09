## 2026-06-09 - [Plugin JSON Parsing Overhead]
**Learning:** Parsing the plugins JSON from SharedPreferences on every resource interception causes massive CPU and memory overhead.
**Action:** Use an in-memory cache tied to the raw string content for fast validation to prevent redundant JSON parsing and object allocations.
