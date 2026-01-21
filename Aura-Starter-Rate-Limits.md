# 🛡️ Aura Starter Rate Limits

Aura provides a built-in "Magic Moment" trial via our hosted proxy. This allows you to explore the framework's capabilities (Gen-AI, Search, Video) instantly. To maintain service quality for everyone, we use a tiered tapering strategy.

## 1. The 7-Day Tiered Trial

Your limits are calculated based on your first interaction with the proxy:

| Time Period | Gemini 2.5 (Chat) | Google Search | YouTube Search |
| :--- | :--- | :--- | :--- |
| **Day 1 (Trial)** | **1,000 requests** | **25 requests** | **25 requests** |
| **Day 2-7 (Weekly)** | **250 requests** | **5 requests** | **5 requests** |
| **Day 8+ (Expired)** | 0 requests | 0 requests | 0 requests |

> [!NOTE]
> On Days 2-7, the system will inject a reminder header in the UI to notify you of your remaining trial days.

## 2. Global Safety Caps

To protect the shared ecosystem, a global daily cap applies across all trial users:
- **Total Searches per Day**: 2,500.
- **Behavior**: If the global cap is reached, the proxy will return a `503 GLOBAL_MAINTENANCE` error. 

## 3. Quota Errors

If you exceed your individual or global limits, you may encounter:
- `429 TOO_MANY_REQUESTS`: You have exhausted your daily individual quota.
- `SEARCH_LIMIT_EXCEEDED`: The specific Search or YouTube trial quota for the day is reached.
- `503 GLOBAL_MAINTENANCE`: The global safety circuit breaker has been triggered.

---

### Moving Beyond Limits
When you are ready for unlimited development, follow the [[Aura Starter Upgrade Guide]] to use your own API keys.
