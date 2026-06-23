## 2024-05-24 - SharedPreferences JSON Caching Pattern
**Learning:** ConsoleFlow repeatedly reads complex extension structures (`pluginsJson`) from SharedPreferences into objects on the main thread, acting as a CPU and GC bottleneck, especially during JS interactions (`findPlugin`).
**Action:** Implemented a single `@Volatile` in-memory cache tied to the raw `pluginsJson` string. This allows extremely fast equality validation (`==`) to skip redundant JSON parsing/allocations without sacrificing correctness.
