# Bond Better

A platform to help couples, and people in the talking stage, get to know each other better.

Partners link their accounts and answer five curated questions every day. Each of you sees the other's answers once you have both answered, and keeping it up builds a streak. You can also write your own questions and share them as a link for someone to answer.

## Features

- Daily questions for two, from a curated question bank
- Partner requests to link two accounts
- Current and best answering streaks
- Custom question sets shared by link, with multiple-choice or free-text answers
- Google sign-in

## Tech

Next.js 13 (pages router), NextAuth with the Prisma adapter, Prisma on Postgres, Tailwind CSS and React Query.

## Running locally

1. Install dependencies: `npm install` (this also runs `prisma generate`).
2. Copy `.env.example` to `.env.local` and fill it in. You need a Postgres database, a NextAuth secret and a Google OAuth client whose redirect URI is `http://localhost:3000/api/auth/callback/google`.
3. Create the tables: `npx prisma db push`.
4. Load questions into the `QuestionBank` table. `fm.json` and `nice.json` hold curated question lists.
5. Start the app: `npm run dev`, then open http://localhost:3000.

## Deploying

The app runs on Vercel. Set the same environment variables there, with `NEXTAUTH_URL` set to your production URL, and add the production callback URL to the Google OAuth client.

## License

See [LICENSE](LICENSE).
