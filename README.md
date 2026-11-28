# Discuss

A discussion forum built with **Next.js 15 (App Router)** and **React 19**. Users sign in with GitHub, create topics, publish posts, and reply in nested comment threads.

## Features

- GitHub sign-in with Auth.js (NextAuth v5) and the Prisma adapter
- Topics, posts, and nested comments (replies to replies)
- Post search
- Server Actions with Zod validation for creating topics, posts, and comments
- Streaming loading states with React Suspense
- On-demand revalidation with `revalidatePath`

## Tech stack

Next.js 15 · React 19 · TypeScript · Prisma (SQLite) · Auth.js · NextUI · Tailwind CSS · Zod

## Run locally

1. Clone the repo and install dependencies:
   ```bash
   git clone https://github.com/reemsh2000/discuss.git
   cd discuss
   npm install
   ```
2. Create a GitHub OAuth app and add a `.env.local` file:
   ```bash
   GITHUB_CLIENT_ID=your_client_id
   GITHUB_CLIENT_SECRET=your_client_secret
   AUTH_SECRET=any_random_string
   DATABASE_URL="file:./dev.db"
   ```
3. Create the database and start the dev server:
   ```bash
   npm run prisma:migrate:local
   npm run dev
   ```

---

By [Reem Shamia](https://www.linkedin.com/in/reem-shamia/)
