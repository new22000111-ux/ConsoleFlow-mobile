## 2026-06-20 - [Optimize SharedPreferences JSON parsing]
**Learning:** Parsing large JSON strings from SharedPreferences in hot paths (like `serveLocalBrowserRequest`) causes severe CPU and memory overhead.
**Action:** Use an in-memory `@Volatile Pair<String, List<BrowserPlugin>>` cache that checks the raw string against the cache before parsing, always returning deep copies to avoid accidental state mutation.
