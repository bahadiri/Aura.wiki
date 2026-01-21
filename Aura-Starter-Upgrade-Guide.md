# 🚀 Aura Starter Upgrade Guide

Once your 7-day trial expires, or if you need higher throughput for production, you must transition from the Aura Trial Proxy to your own infrastructure.

## 1. Using Personal API Keys

The simplest way to upgrade is to provide your own API keys. Aura will automatically detect these and bypass the trial proxy.

Create or update your `.env` file in the project root:

```env
# Gemini (LLM)
VITE_GEMINI_API_KEY=your_gemini_key_here

# Google Search (Tools)
VITE_GOOGLE_SEARCH_CX=your_cx_here
VITE_GOOGLE_SEARCH_KEY=your_search_api_key_here

# YouTube (Video Search)
VITE_YOUTUBE_API_KEY=your_youtube_api_key_here
```

### Where to get keys?
- **Gemini**: [Google AI Studio](https://aistudio.google.com/)
- **Search/YouTube**: [Google Cloud Console](https://console.cloud.google.com/)

## 2. Self-Hosting the Backend

For full control, security, and lower latency, you may choose to host your own Aura Backend. 

### Implementation Options
1.  **Proxy Node**: You can deploy the `proxy-backend` found in the main repository to your own Cloud Run or Heroku instance.
2.  **Aura SDK**: Integrate the Aura Proxy Middleware directly into your existing Node.js/Express server.

Once deployed, update your frontend environment:
```env
VITE_AURA_API_URL=https://your-custom-backend.com
```

## 3. Production Hardening

When moving to production, ensure you:
-   **Disable Development Logging**: Set `NODE_ENV=production`.
-   **Review CORS Policies**: Restrict access to your proxy to only your authorized domains.
-   **Monitor Quotas**: Keep track of your Google Cloud billing to avoid service interruptions.

---

### Need Help?
Check out the [[Developer-Guide]] for advanced integration patterns.
