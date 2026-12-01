<p align="center">
  <img src="brand/nexa-chrome-knot.png" alt="Nexa" width="120">
</p>

<h1 align="center">Nexa Agents</h1>

<p align="center">AI agents that do the work: research, writing, planning, analysis, support and creative ideas, in one studio.</p>

<p align="center">
  <a href="https://github.com/nexaagents/nexa-agents/releases/download/tutorial-v1/nexa-tutorial.mp4">
    <img src="brand/video/nexa-tutorial-cover.png" alt="Watch the Nexa tutorial video" width="100%">
  </a>
  <br>
  <a href="https://github.com/nexaagents/nexa-agents/releases/download/tutorial-v1/nexa-tutorial.mp4"><b>▶ Watch the tutorial</b></a> · <a href="https://github.com/nexaagents/nexa-agents/releases/tag/tutorial-v1">All downloads</a>
</p>

## Features

- **Six built-in agents**: Scout (research), Quill (writing), Atlas (planning), Sage (data), Echo (support), Nova (creative)
- **Autonomous tasks**: give a goal, and the agent plans, searches the web, reads pages, does the math and delivers a report
- **Deep research**: many sources, cross-checked, a long report with chapters, exportable as PDF, Markdown or CSV
- **Read PDFs and images**: attach a file and ask anything about it
- **Chat history**: every conversation is kept, searchable and reopenable
- **Agent Builder**: create your own agents with their own tone and knowledge, and share them by link
- **Accounts and sync** across devices, with a daily allowance per user
- **Installable app** (PWA) with offline support
- **Dashboard** with activity, tasks and usage

## Tech

- Plain HTML, CSS and JavaScript front end (`agents-site/`), WebGL aurora background
- Node.js backend with no framework (`backend/`)
- [Gemini API](https://aistudio.google.com) for the AI, [Tavily](https://tavily.com) for web search, [Supabase](https://supabase.com) for accounts, sync and limits

## Run it locally

Requires Node.js 20 or newer.

```bash
cd backend
npm install
cp .env.example .env   # then fill in your own keys
npm start
```

Open http://localhost:4317.

Set up the database once by running `backend/supabase-setup.sql` and then `backend/supabase-limits.sql` in the Supabase SQL editor.

### Environment variables

| Name | Needed for |
| --- | --- |
| `GEMINI_API_KEY` | AI replies, tasks and deep research |
| `TAVILY_API_KEY` | Web search |
| `SUPABASE_URL`, `SUPABASE_PUBLISHABLE_KEY`, `SUPABASE_SECRET_KEY` | Accounts, sync, share links, limits |
| `TRUST_PROXY=1` | When hosted behind a proxy, so rate limits use the real visitor address |

Optional limits (`AI_DAILY_LIMIT`, `TASK_DAILY_LIMIT`, `DEEP_DAILY_LIMIT` and more) are documented in `backend/.env.example`.

Never commit your `.env` file. It is ignored by git.

## Security

- API keys stay on the server; the browser never sees them
- AI features require sign-in and have daily limits
- The page reader used by tasks only opens public web addresses
- Strict security headers and a hash-based content security policy

## Contact

nexaagentscom@gmail.com
