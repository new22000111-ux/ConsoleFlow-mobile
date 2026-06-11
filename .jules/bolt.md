## 2026-06-11 - [In-Memory caching for SharedPreferences JSON]
**Learning:** Repeatedly parsing complex JSON payloads from SharedPreferences causes overhead in Android.
**Action:** Use an in-memory atomic cache validated by the raw JSON string from SharedPreferences.
