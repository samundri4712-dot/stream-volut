# StreamVault — Modern HD Video Streaming Platform & Admin Dashboard

StreamVault is a production-grade video streaming web application built with **Next.js 14 (App Router)**, **TypeScript**, **Tailwind CSS**, **Prisma ORM**, and **NextAuth**. It features a responsive Netflix/YouTube-inspired dark theme UI, proxied HTTP Range streaming from Google Drive, and a comprehensive admin management panel.

---

## Features

### 🎬 Public Frontend
- **Responsive Media Grid**: 6 thumbnails/row layout adaptively scaling across mobile, tablet, and desktop screens.
- **Dynamic Categories & Filtering**: Browse content by custom categories with slug-based routing.
- **Sectioned Homepage**: Dedicated rows for *Featured*, *Latest Uploads*, and *Most Watched* content.
- **Video Watch Experience**:
  - HLS & proxied HTML5 video player with adaptive playback and seek capability.
  - Video details, category badge, publication date, view counter, and related recommendations.
- **Instant Search**: Full-text client/server video search with custom filters and query debouncing.

### 🛡️ Admin Dashboard (`/admin`)
- **Video Management**: Create, edit, publish, draft, or delete video metadata, thumbnails, and streaming URLs.
- **Google Drive Integration**:
  - OAuth 2.0 authentication flow with encrypted token storage (`AES-256-GCM`).
  - One-click import and automatic metadata extraction (duration, title, file size, thumbnail).
- **Category CRUD**: Manage navigation visibility, display order, and slugs.
- **Settings & Ads**: Configure site branding, Google Drive settings, and ad unit placements.
- **Analytics Overview**: Dashboard metrics for total videos, views, categories, and storage usage.

### 🔒 Security & Architecture
- **Credential Protection**: Google Drive OAuth refresh tokens are encrypted at rest using AES-256-GCM.
- **Proxy Streaming**: All video streams are proxied server-side via `/api/stream/[id]` with full HTTP Range Request support (`206 Partial Content`), ensuring raw Google Drive URLs and API credentials are never exposed to the frontend.
- **Rate Limiting**: Built-in rate limiter protecting all public and admin API endpoints against abuse.
- **Strict Validation**: Zod schema validation on all incoming API requests.

---

## Tech Stack

- **Framework**: Next.js 14 (App Router, Server Components & Server Actions)
- **Language**: TypeScript
- **Styling**: Tailwind CSS (Custom dark surface design system)
- **Database**: PostgreSQL (via Supabase) with Prisma ORM
- **Authentication**: NextAuth.js (Credentials Provider with role-based admin access)
- **Icons**: Lucide React
- **Video Playback**: HLS.js + standard HTML5 Video API

---

## Getting Started

### Prerequisites
- **Node.js**: v18.x or v20.x installed
- **PostgreSQL Database**: Local PostgreSQL instance or Supabase project

### 1. Installation

Clone the repository and install dependencies:

```bash
npm install
```

### 2. Environment Setup

Copy `.env.example` to `.env.local`:

```bash
cp .env.example .env.local
```

Fill in the required configuration variables:

```env
# Application URL
NEXT_PUBLIC_SITE_URL=http://localhost:3000

# Supabase / PostgreSQL Connection Strings
DATABASE_URL="postgresql://user:password@host:6543/postgres?pgbouncer=true&connection_limit=1"
DIRECT_URL="postgresql://user:password@host:5432/postgres"

# NextAuth Configuration
NEXTAUTH_SECRET="your-32-byte-base64-secret"
NEXTAUTH_URL=http://localhost:3000

# Token Encryption Key (64 hex characters)
# Generate via: node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
TOKEN_ENCRYPTION_KEY="your-64-character-hex-string"

# Google Drive API Credentials (OAuth 2.0)
GOOGLE_CLIENT_ID="your-client-id.apps.googleusercontent.com"
GOOGLE_CLIENT_SECRET="your-client-secret"
GOOGLE_DRIVE_ROOT_FOLDER_ID=""
```

### 3. Database Migration & Setup

Generate Prisma Client and push schema to your database:

```bash
npx prisma generate
npx prisma db push
```

*(Optional)* Seed default categories and initial data:

```bash
npx prisma db seed
```

### 4. Running the Application

Start the local development server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## Production Build

To create an optimized production build:

```bash
npm run build
npm run start
```

---

## License

MIT License. Developed for high-performance video delivery.
