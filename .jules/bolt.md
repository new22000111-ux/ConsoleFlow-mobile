## 2024-05-15 - Cache SharedPreferences complex data
**Learning:** Parsing complex JSON data repeatedly from SharedPreferences incurs significant CPU and memory overhead.
**Action:** Use an in-memory cache tied to the raw SharedPreferences string content (e.g., using a Pair) for fast validation and to prevent repeated parsing. Return deep copies from the cache to prevent unintentional mutation.
