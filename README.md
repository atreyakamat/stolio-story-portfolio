# Stolio

Turns a resume into a portfolio website that tells your story. Paste your resume, pick a theme, and get a page to share.

## What it does

- Writes your portfolio from resume text using AI, and rewrites any part you don't like.
- Five looks: Minimal, Glassmorphism, Neobrutalism, Y2K and Clay.
- A public page for each user at `/portfolio/<username>`.
- A chat assistant on the page that answers visitors' questions about you.
- A dashboard with views and messages, and an editor for the text.
- Can bring in GitHub projects.

## Stack

Next.js 16, React, TypeScript, Framer Motion, and Prisma with SQLite. AI comes from Ollama or OpenRouter.

## Run it

```bash
npm install
npx prisma generate
npx prisma migrate dev
npm run dev      # http://localhost:3000
```

Put these in `.env`:

| Variable | What it is |
|---|---|
| `JWT_SECRET` | A long random string for sign-in |
| `OLLAMA_URL`, `OLLAMA_API_KEY` | If you use Ollama |
| `OPENROUTER_API_KEY`, `OPENROUTER_MODEL` | If you use OpenRouter |
| `GITHUB_TOKEN` | Optional, for bringing in GitHub projects |

The app always reads the SQLite file `dev.db` in the project folder.
