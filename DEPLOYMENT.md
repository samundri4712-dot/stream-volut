# Deployment Guide for StreamVault

StreamVault is a Next.js 14 application powered by Prisma and PostgreSQL. It requires a Node.js server environment (such as **Vercel**, **Railway**, **Render**, or a VPS with Node.js & PM2) because it uses Server Actions, API route handlers, and server-side streaming proxies. It **cannot** be hosted on static hosting like GitHub Pages or Hostinger static HTML hosting.

---

## Recommended Deployment: Vercel (Free / Hobby / Pro)

Vercel is the creator of Next.js and provides zero-config native support for everything StreamVault uses.

### Step 1: Push to GitHub
1. Create a repository on GitHub (e.g. `stream-volut`).
2. Run these commands in your project terminal:
   ```powershell
   git remote add origin https://github.com/samundri4712-dot/stream-volut.git
   git branch -M main
   git push -u origin main
   ```

### Step 2: Set Up Database (Supabase)
1. Create a free PostgreSQL database at [Supabase](https://supabase.com).
2. Go to **Project Settings -> Database** and copy:
   - **Connection pooling (URI)** -> for `DATABASE_URL`
   - **Direct connection (URI)** -> for `DIRECT_URL`

### Step 3: Deploy on Vercel
1. Go to [Vercel](https://vercel.com) and click **Add New -> Project**.
2. Import your GitHub repository (`samundri4712-dot/stream-volut`).
3. Under **Environment Variables**, add:
   - `NEXT_PUBLIC_SITE_URL` = `https://your-app.vercel.app`
   - `DATABASE_URL` = `postgresql://...` (from Supabase)
   - `DIRECT_URL` = `postgresql://...` (from Supabase)
   - `NEXTAUTH_SECRET` = (Generate with `openssl rand -base64 32`)
   - `NEXTAUTH_URL` = `https://your-app.vercel.app`
   - `TOKEN_ENCRYPTION_KEY` = (Generate with `node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"`)
   - `GOOGLE_CLIENT_ID` = (From Google Cloud Console)
   - `GOOGLE_CLIENT_SECRET` = (From Google Cloud Console)
4. Click **Deploy**. Vercel will automatically run `prisma generate && next build` using the provided `vercel.json`.

---

## Alternative: Hostinger VPS / Ubuntu Server with Node.js

If using a Hostinger VPS (Virtual Private Server) with SSH access:

1. SSH into your VPS.
2. Install Node.js (v18+) and PM2 (`npm install -g pm2`).
3. Clone your GitHub repository.
4. Create `.env.local` with your production variables.
5. Run:
   ```bash
   npm install
   npx prisma generate
   npx prisma db push
   npm run build
   pm2 start npm --name "streamvault" -- start
   ```
6. Configure Nginx as a reverse proxy pointing to `http://localhost:3000`.
