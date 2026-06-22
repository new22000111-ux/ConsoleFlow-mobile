## 2024-05-19 - SharedPreferences structured data overhead
**Learning:** Parsing large stringified JSON stored in SharedPreferences frequently introduces huge CPU spikes and garbage collection pauses, specifically for complex structured data like BrowserPlugins.
**Action:** Always maintain an in-memory `@Volatile` cache referencing the original raw string as a validation key, mapping to the parsed state. Return deep copies to prevent state mutation leaks.
