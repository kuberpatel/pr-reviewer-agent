# PR Reviewer Agent

An agentic GitHub App that reviews pull requests using Claude 
with tool-use. Reads the diff, fetches related files from the 
repo, runs lint/tests in a sandbox, and posts inline review 
comments back to the PR.

## Status
🚧 In active development (May 2026 — Aug 2026)

## Stack
- **TypeScript** · Next.js (App Router) · tRPC
- **Claude API** (Anthropic) — agentic loop with tool calls
- **Postgres** + Drizzle ORM
- **GitHub** Webhooks · GitHub Apps · Octokit
- **Vercel** deployment · Inngest for background jobs

## How it works (planned)
