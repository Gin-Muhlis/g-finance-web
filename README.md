# g-finance-web

## Local MCP transaction review

With the [G-Finance API pilot](https://github.com/Gin-Muhlis/g-finance-api) enabled and `VITE_BASE_API_URL` pointed at that local API, open the review link returned by the AI tool. The route `/app/mcp-drafts/:id` requires sign-in. Review the amount, wallet, category, and date before saving or cancelling. The AI credential alone cannot save a transaction.

## Remote AI integration

Open **Pengaturan → Integrasi AI** from the profile menu to copy the MCP URL, create/revoke a Claude token, or review active drafts. Tokens are returned once and are not persisted by the frontend. In Vercel set `VITE_BASE_API_URL` to the Railway HTTPS origin. The backend must allow the frontend origin and have the remote MCP migration and feature flag in place. The Vercel rewrites support direct links to authenticated routes such as draft review.
