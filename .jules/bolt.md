## 2024-05-24 - [SharedPreferences parsing bottleneck]
**Learning:** [In Android applications, reading and parsing large JSON strings from SharedPreferences repeatedly, such as the plugins configuration in ConsoleFlow, causes measurable CPU and memory overhead.]
**Action:** [Use an in-memory cache validated against the raw string stored in SharedPreferences to prevent unnecessary JSON parsing, and ensure you return deep copies of the cached objects to prevent caller mutations.]
