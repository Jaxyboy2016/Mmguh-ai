# MMGUH AI — deployable full-stack app

This is a real full-stack starting point, not a canned-reply demo. It includes a live OpenAI Responses API backend, PostgreSQL-backed accounts/chat history, password hashing, email verification codes via Resend, sign-in/out, and saved brightness settings.

## Required services
- Render Web Service (Node 20+)
- Managed PostgreSQL database (set `DATABASE_URL`)
- OpenAI API key with API billing/usage enabled (set `OPENAI_API_KEY`)
- Resend account and verified sender/domain (set `RESEND_API_KEY` and `EMAIL_FROM`)

## Render setup
1. Upload this folder to a private GitHub repository.
2. In Render, create a **Web Service** from that repository. Runtime: Node. Build command: `npm install`. Start command: `npm start`.
3. Create a Render PostgreSQL database and add its internal connection string as `DATABASE_URL`.
4. Add these environment variables in Render (never put secrets in `public/` or HTML):
   - `OPENAI_API_KEY` = a newly created API key
   - `OPENAI_MODEL` = `gpt-4.1-mini` (or a model available to your API account)
   - `RESEND_API_KEY` = your Resend API key
   - `EMAIL_FROM` = a sender address verified with Resend, e.g. `MMGUH AI <hello@your-verified-domain.com>`
5. Deploy. Open the Render URL and test signup, email verification, sign-in, chat, and history.

The server creates its PostgreSQL tables on startup. Use the database's internal URL where possible.

## Important
- A website cannot be made publicly live from this folder alone; it must be deployed to your hosting account and connected to the services above.
- Image generation and video generation are not wired in this build. They require separate compatible provider endpoints and configuration; this app does not pretend those features work.
- The user-provided API key mentioned in the earlier chat should be treated as exposed. Revoke it and create a fresh key before deployment. Never send it in chat or place it in browser code.
- Before inviting users, add production rate limiting, password reset, abuse controls, and a privacy/terms page. Email verification and authenticated chat storage are implemented, but this is an initial production-oriented foundation, not a security audit.
