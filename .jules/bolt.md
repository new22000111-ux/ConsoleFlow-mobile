## 2024-05-24 - SharedPreferences JSON Caching
**Learning:** Parsing JSON strings directly from SharedPreferences on hot paths (like plugin retrieval called from JavaScript bridges) causes massive CPU and memory overhead due to repeated object creation and string evaluation.
**Action:** Always implement an in-memory `@Volatile Pair<String, ParsedObject>` cache when dealing with frequently accessed structured SharedPreferences data, returning deep copies to prevent state mutation leaks.
