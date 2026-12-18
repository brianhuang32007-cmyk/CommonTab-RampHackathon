<p align="center">
  <img src="public/brand/commontab-logo.svg" alt="CommonTab" width="260" />
</p>

# CommonTab

A full-stack, AI-assisted payment-coordination app that lets clubs, group trips and roommates split shared costs, collect proof of payment and settle up in one place.

## The problem

Groups that share costs track them across group chats, spreadsheets, screenshots and Venmo history. Nobody is sure who still owes what, organizers end up chasing people for money and receipts, and when someone disagrees with their share, the argument happens in front of the whole group. Payment apps move money, but none of them hold the context around a shared cost: what it was for, how it was split, the receipt, the deadline and the proof that each person paid.

## The solution

CommonTab gives every shared cost a single record that the whole group works from: the purpose, amount, split, receipt, deadline, each person's status and their proof of payment. Money still moves through the apps people already use (Venmo, PayPal, Zelle); CommonTab coordinates everything around it, with AI that reads receipts, checks payment screenshots and verifies documents, while every approval stays with a person.

## Demo and features

[Live app](https://common-tab.vercel.app)

![CommonTab landing page](docs/screenshots/landing.jpg)

The images under each feature come from the product preview on the live landing page. The app itself sits behind sign-in.

### Groups and real-time chat

Users create groups with owner, organizer and member roles and talk in group chats and direct messages with @mentions and file attachments. Messages, request cards and unread counts arrive live over Supabase Realtime `postgres_changes` subscriptions (14 channels across the app), and every message is written with a client-generated UUID, so a retried send is a no-op (`on conflict (id) do nothing`) instead of a duplicate. When an owner leaves, ownership passes to the first organizer or member added, and deleting a chat closes its files and open viewers for everyone.

### Payment requests in the chat

<img src="docs/screenshots/preview-chat.png" alt="A payment request card in a group chat with each member's status" width="480" />

An organizer requests money from inside a chat: amount, equal or custom split, due date and an optional receipt. A live card appears in the conversation showing each tagged person's status, from Pending to Confirmed, Marked paid, Settled or Disputed, and everyone tagged gets an alert. All amounts are stored as integer cents and every split is computed in plain TypeScript, never by a model, so totals always reconcile to the cent.

### AI receipt scanning

<img src="docs/screenshots/preview-receipt.png" alt="AI receipt check with itemized lines and a suggested split" width="480" />

Attaching a receipt photo turns it into an itemized digital receipt (vendor, date, line items, totals) that pre-fills the request form. The photo is downscaled in the browser to stay under Vercel's 4.5 MB request limit, then sent to a server route that calls the model with a Zod-typed structured output schema via the Vercel AI SDK's `generateText` and `Output`. The model only transcribes what is printed; the requester reviews and corrects it, and code computes the split.

### Confirm, dispute and negotiate

Each payer confirms their share or opens a dispute. A dispute gets its own page with a private chat on one side and a negotiation panel on the other, where the payer and requester propose, counter, accept or decline new amounts, each offer stored as its own row (`dispute_proposals`) so the full negotiation history is kept. If the person who opened the dispute cancels it, the share returns to Pending at its original amount.

### Pay through Venmo, PayPal or Zelle and prove it

The payer settles with a method they already have on their profile: CommonTab builds a Venmo deep link (`?txn=pay&amount=…&note=…`) or a PayPal.me link with the amount pre-filled, or shows the Zelle handle to copy. They then upload a screenshot as proof, and an AI check compares it against the record: amount, recipient handle, payment app, completion status and recency. The result is saved on the proof for both sides, but the requester makes the final call to approve the payment, which marks the share paid, or to reject it with a reason, which asks the payer to resubmit. Proof files sit in a private storage bucket and are only visible to those two people.

### Document requests and AI Verify

Anyone in a group can request a document such as a receipt, invoice, signed form or spending record. Uploads open in a built-in viewer (PDF.js for PDFs, mammoth for Word files, read-excel-file for spreadsheets) through signed URLs that expire after an hour and renew automatically. AI Verify reads the file with the caller's own session, so Storage policies decide what it can open. It then checks the file against the request and extracts a summary, key details and a transcript before the requester accepts it into the chat's Files tab.

### Document Drafting

Fill Out a Form turns a blank PDF, Word document or photo of a form into a short questionnaire, pre-fills answers from the user's profile, remembered answers and the chat's context (each answer labeled with its source), and writes the result back into the PDF's form fields with pdf-lib, or generates a new PDF. Build a Spreadsheet reads the chats a user picks and has the model plan the rows, assigning categories and flagging anything unclear, while every total is computed in code. Payment request amounts always come from the database rather than the model. The export is an `.xlsx` with live formulas whose cached values are patched into the sheet XML with fflate, and the workbook is flagged `fullCalcOnLoad`, so totals display correctly even in viewers that don't recalculate.

### Dashboard and alerts

<img src="docs/screenshots/preview-dashboard.png" alt="Dashboard with amounts owed, owed to you, overdue items and settlement progress" width="480" />

The dashboard shows what you owe, what you're owed, documents to review, settlement progress per request, items needing attention and recent activity across every group. An Alerts & Reminders center, with Action needed, Recent updates and Unread-only views and search by payment ID, shares one live client-side alert store with the notification bell, so every counter in the UI stays consistent.

### CommonTab AI assistant

<img src="docs/screenshots/preview-ai.png" alt="CommonTab AI answering what the user owes this week" width="480" />

A streaming chat assistant answers questions like "who still owes me for the cabin?" and renders payment and document cards built from the database. It runs `streamText` with 13 tools, capped at 8 agent steps. The tools list chats, read recent messages and contacts, fetch the user's payments, document requests, accepted documents, account and drafts, and split totals with a deterministic `split_evenly` tool. Every tool runs under the signed-in user's own Supabase session, so row-level security, not the prompt, limits what the model can see, and none of them can post, approve or pay.

## Tech stack

- **Frontend:** Next.js 16 (App Router, Turbopack, Cache Components, partial prefetching) with React 19 and TypeScript, styled with Tailwind CSS 4. Responsive layouts for desktop and phone.
- **Backend:** Next.js route handlers and server actions. `src/proxy.ts` (Next 16's replacement for middleware) refreshes the Supabase session cookie and guards protected routes.
- **Database:** Supabase Postgres with 29 tables across 35 versioned SQL migrations (about 5,300 lines of SQL). There are 89 Postgres functions, most `security definer`, and 41 row-level security policies.
- **Auth:** Supabase Auth with email and password, Google OAuth, and password reset through an `/auth/callback` code exchange.
- **Real time:** Supabase Realtime `postgres_changes` subscriptions for chats, request cards, dashboards and alerts.
- **Storage:** six private Supabase Storage buckets (avatars, group pictures, chat files, payment proofs, request documents, drafts) with per-bucket policies and short-lived signed URLs.
- **AI:** Vercel AI SDK v7 through Vercel AI Gateway. Gemini 2.5 Flash-Lite is the default and GPT-4o mini the automatic fallback, both configured by environment variable. The SDK provides structured outputs with Zod 4 schemas, multimodal file inputs (images and PDFs) and tool calling. Deployed functions authenticate to the gateway with Vercel OIDC, so production stores no AI key.
- **Documents:** PDF.js (pdfjs-dist) renders PDFs, pdf-lib fills and generates them, mammoth previews Word files, read-excel-file and write-excel-file handle spreadsheets, and fflate edits xlsx zips.
- **Infra:** Vercel hosting with automatic deploys from `main`.

### How it fits together

```mermaid
flowchart LR
  Browser["Next.js client<br/>(React 19, Tailwind 4)"]
  subgraph Vercel
    Proxy["proxy.ts<br/>session refresh + route guard"]
    Server["Route handlers +<br/>server actions"]
    AI["/api/ai/*<br/>6 AI routes"]
  end
  subgraph Supabase
    PG[("Postgres<br/>RLS + security definer RPCs")]
    RT["Realtime"]
    ST["Storage<br/>6 private buckets"]
    AU["Auth<br/>email + Google"]
  end
  GW["Vercel AI Gateway<br/>Gemini 2.5 Flash-Lite<br/>fallback GPT-4o mini"]

  Browser --> Proxy --> Server
  Browser -- "RPC calls" --> PG
  Browser <-- "live changes" --> RT
  Browser -- "signed URLs" --> ST
  Server --> AU
  AI -- "user's session" --> PG
  AI --> ST
  AI --> GW
  RT --- PG
```

The browser talks to Supabase directly for reads, realtime updates and file access, always under the user's own JWT, so Postgres row-level security is the single source of authorization. Group, chat, payment and document writes go through `security definer` functions that check roles and inputs in SQL before touching a table; simple profile and preference edits are direct updates guarded by RLS policies. The six AI routes run only on the server: each one reserves a slot in the database's daily limit, loads files with the caller's session, calls the model through AI Gateway with a typed schema, and logs the model used, token counts and outcome to `ai_calls`.

### Technical highlights

- **Authorization lives in the database.** Row-level security is enabled on every table, and every group, chat, payment and document mutation goes through a `security definer` SQL function that re-checks membership, role and state (for example, only the group owner or the request's creator can delete a payment request). Because the server and the AI tools act with the caller's own session, a bug in application code can't widen anyone's access. See `supabase/migrations/`.
- **Idempotent writes from the client.** Messages, requests and drafts get their primary key from `crypto.randomUUID()` on the client. Retries on flaky mobile connections collapse into one row through `on conflict (id) do nothing`, or fail with a clear "id already used" error instead of creating a second payment request.
- **Race-free AI rate limiting.** `start_ai_call` takes a `pg_advisory_xact_lock` keyed on user and feature before counting the last 24 hours of calls, so two parallel requests can't both slip under the cap. Limits are per feature (30 assistant messages, 20 receipt scans, document checks, form fills and payment checks, and 10 spreadsheets a day), enforced in SQL so the client can't bypass them. See `supabase/migrations/20261110100000_ai_calls.sql`.
- **A trust boundary around AI output.** Models only read and draft. Money math runs in code on integer cents, and payment amounts are always reloaded from the database. AI results that another user relies on, such as AI Verify on a document, can only be saved by the server: it presents `AI_VERIFY_SECRET`, which the database checks against a SHA-256 hash stored in a migration. A client can't forge a "verified" badge.
- **Model resilience and observability.** Each request names a default model and a gateway fallback from a different provider (Google, then OpenAI). The `ai_calls` log records which model actually answered and how many tokens it used, which is how a silent fallback was caught during development.
- **In-browser document pipeline.** PDFs, Word files and spreadsheets are parsed and rendered on the client. Photos are downscaled before upload to fit serverless request limits, filled PDFs are produced with pdf-lib, and spreadsheet exports carry real Excel formulas with precomputed cached values.

### Run it locally

You need Node.js 20.9 or newer and a Supabase project.

```bash
git clone https://github.com/brianhuang32007-cmyk/CommonTab.git
cd CommonTab
npm install
```

1. In the Supabase SQL Editor, run each file in `supabase/migrations/` once, in filename order.
2. In Supabase Auth URL settings, allow `http://localhost:3000/**` as a redirect URL. Enable the Google provider if you want Google sign-in.
3. Create `.env.local` with:

| Variable | Purpose |
|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | Your Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` | Supabase publishable (anon) key, safe for the browser |
| `AI_GATEWAY_API_KEY` | Vercel AI Gateway key for local AI calls. Deployed functions use Vercel OIDC instead |
| `AI_MODEL_DEFAULT` | Gateway model id, for example `google/gemini-2.5-flash-lite` |
| `AI_MODEL_FALLBACK` | Backup model id, for example `openai/gpt-4o-mini` |
| `AI_VERIFY_SECRET` | Server-only secret that lets AI Verify save results. Its SHA-256 must match the hash in the database |

```bash
npm run dev    # http://localhost:3000
npm run build  # production build
npm run lint   # ESLint
```

## Key metrics

| Metric | Value | Source |
|---|---|---|
| Application code | ~24,000 lines of TypeScript/TSX across 129 files | `git ls-files` on `main` |
| Database | 29 tables, 89 SQL functions, 41 RLS policies, 35 migrations (~5,300 lines of SQL) | `supabase/migrations/` |
| AI features | 6 server routes; assistant with 13 tools and an 8-step cap | `src/app/api/ai/` |
| Private storage buckets | 6 | `src/` storage calls |
| Build time | MVP designed, built and deployed in 2 days (Nov 9 to 10, 2026) | commit history |

Built by Brian Huang and Wei Wei Wang.
