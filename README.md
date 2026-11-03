# Clarity Labs

A skin analysis prototype I built for Babson's summer program in 2026. Upload a photo and a trained vision model finds and labels blemishes. Then an AI model writes a skincare routine at three price levels.

**Live:** https://anche-gamma.vercel.app

- Detects blackheads, whiteheads, papules, pustules, nodules and dark spots
- Shows boxes and counts by type, without a medical severity rating
- Includes an audience Q&A page and a private presenter board for live demos
- API keys stay in serverless functions. Photos are never stored or sent to the language model.

Built with Roboflow for detection, Groq (Llama 3.3 70B) for the plan and Upstash Redis for the Q&A board, hosted on Vercel.

**Env vars:** `ROBOFLOW_API_KEY`, `GROQ_API_KEY`, `AUDIENCE_BOARD_KEY`, plus the Upstash/KV variables Vercel adds automatically.

Educational prototype only, not a diagnostic tool.

## License

© 2026 Teddy Aaron. All rights reserved. Public to view only. Don't copy, reuse, deploy or redistribute any of it without written permission. See [LICENSE](LICENSE).
