# NBG DocSign — Setup Guide

## What this is
A document signing platform for NetBounce Global LLC. Create NDAs and MSAs, send them to clients for e-signing, track status, and store signed copies — all from `sign.netbounceglobal.com`.

---

## Step 1 — Create a Supabase project

1. Go to [supabase.com](https://supabase.com) → **New Project**
2. Name it `nbg-docsign`, choose a region close to the US (e.g. US East)
3. Set a strong database password and save it
4. Once created, go to **Settings → API** and copy:
   - **Project URL** → `NEXT_PUBLIC_SUPABASE_URL`
   - **anon public key** → `NEXT_PUBLIC_SUPABASE_ANON_KEY`
   - **service_role key** → `SUPABASE_SERVICE_ROLE_KEY`
5. Go to **SQL Editor → New Query**, paste the contents of `supabase/schema.sql`, and click **Run**
6. Go to **Authentication → Users → Add User** and create your team login email + password

---

## Step 2 — Set up environment variables

Copy `.env.example` to `.env.local`:

```bash
cp .env.example .env.local
```

Fill in your Supabase values. For local dev, set:
```
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

---

## Step 3 — Run locally

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) — you'll be redirected to the login page.

---

## Step 4 — Deploy to Vercel

1. Push this repo to GitHub
2. Go to [vercel.com](https://vercel.com) → **New Project** → import the repo
3. Add all environment variables from `.env.example` in the Vercel project settings
4. Deploy

---

## Step 5 — Connect your domain

In Vercel → Project → **Domains** → add `sign.netbounceglobal.com`

In Hostinger DNS, add a CNAME record:
- **Name:** `sign`
- **Value:** `cname.vercel-dns.com`

---

## Step 6 — Set up Gmail sending (optional for production)

1. Go to [console.cloud.google.com](https://console.cloud.google.com)
2. Create a project → Enable **Gmail API**
3. Create **OAuth 2.0 credentials** (Web application)
4. Add `https://developers.google.com/oauthplayground` as a redirect URI
5. Go to [OAuth Playground](https://developers.google.com/oauthplayground) → settings → use your own credentials
6. Authorize `https://mail.google.com/` scope
7. Exchange for tokens → copy **Refresh Token**
8. Add to `.env.local`:
   ```
   GMAIL_CLIENT_ID=...
   GMAIL_CLIENT_SECRET=...
   GMAIL_REFRESH_TOKEN=...
   GMAIL_SENDER_EMAIL=myteam@netbounceglobal.com
   ```

> **Without Gmail configured:** The app still works fully. The signing link is logged to the server console and returned in the API response — you can copy-paste it manually to test. Production deployment should have Gmail set up.

---

## Folder structure

```
app/
  (auth)/login/          Login page (NBG team only)
  (dashboard)/           Authenticated internal dashboard
    page.tsx             Document list + stats
    new/page.tsx         Create NDA or MSA
    documents/[id]/      Document detail + audit trail
  sign/[token]/          Client signing page (public)
  sign/[token]/complete/ Confirmation page
  api/
    send-signing-email/  Sends email via Gmail API
    download-pdf/        Returns print-ready HTML
    email-copy/          Emails a copy to client

components/
  ui/
    Sidebar.tsx          Dashboard navigation
    SignatureModal.tsx   Type / draw / upload signature
    DocumentActions.tsx  Copy link, resend, download
  preview/
    DocPreview.tsx       Live document renderer

lib/
  supabase.ts            Supabase client (browser + server)
  types.ts               Shared TypeScript types
  templates/
    nda.ts               NDA field definitions + renderer
    msa.ts               MSA field definitions + section config

supabase/
  schema.sql             Run this once to set up the database
```

---

## Adding team members

In Supabase → **Authentication → Users → Invite User** → enter their email.
They'll receive an invite link and can set their password.
