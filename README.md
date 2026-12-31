# Commend

**Job references from people who know your work.** They answer a few short questions, AI helps with the writing, and nothing is shared until they sign it.

**[Try the live demo](https://commend-app.vercel.app/demo)**. It takes about a minute, needs no account, and lets you be the student, the referee and the employer.

![A drafted letter with one sentence highlighted, next to the referee's answer that it came from](docs/review.png)

*The referee's review screen. Choosing a sentence shows the answer it came from.*

## How it works

1. **A student asks** someone they've worked with, by email or with a private link.
2. **The referee answers** up to five questions, by typing or talking. Three are required.
3. **AI drafts a letter** using only those answers. The referee can check, edit or decline it.
4. **The referee signs**, and the student gets one link to send with job applications.

![The signed letter an employer sees, with notes on how it was written and what Commend doesn't check](docs/letter.png)

*What the employer sees, including what Commend doesn't check.*

## Keeping the AI honest

A reference is only worth reading if a real person stands behind it, so the AI gets a small job and several checks.

| Risk | What Commend does |
| --- | --- |
| AI invents a fact | Names and numbers missing from the referee's answers are flagged for them to check |
| Nobody can tell where a claim came from | Each drafted sentence is stored with the answer it came from |
| A letter goes out unread | The server shows employers nothing until the referee signs |
| A signed letter is changed later | Signed letters are locked. The referee can take one back, which switches off every link already shared |
| Someone types instructions to the AI | Answers are passed as marked text, and the model is told to ignore instructions in them |
| AI guesses "he" or "she" | Drafts that guess a pronoun are thrown out |
| The AI service is down | It tries the next model, then builds the letter from the referee's own words |

The checks help the referee; they don't replace them. A flag can miss something, and the last word is always the referee's.

## Built with

TypeScript, Next.js, React, PostgreSQL with Drizzle, and Zod. The AI can be any service that speaks the OpenAI chat format, and the default is Groq.

Private links are signed with HMAC and checked on the server, so nobody needs an account. The student, the referee and the employer each get a different link.

| Path | What it does |
| --- | --- |
| `src/server/references.ts` | The rules for requests, letters and recordings |
| `src/lib/ai.ts` | Prompts, structured replies and model fallback |
| `src/lib/letter.ts` | Sentence sources, flagged details, and drafting without AI |
| `src/lib/helper.ts` | Keeps the chat helper to what the person actually typed |
| `src/lib/tokens.ts` | Signed private links |
| `src/components/referee-desk.tsx` | The referee's screen, shared by the demo and the real flow |
| `src/db/`, `drizzle/` | Database schema and migration |

## Run it yourself

You need Node.js 20.9 or newer. You don't need any keys or a database.

```bash
git clone https://github.com/aren-gg/commend.git
cd commend
npm install
npm run dev
```

Open http://localhost:3000. The demo uses sample data and a letter prepared in advance, and nothing leaves your browser. `/request` runs the real flow on a local Postgres stored in `.data/`. Without an AI key, letters use the referee's own words.

```bash
npm test            # 76 tests
npm run typecheck
npm run lint
```

<details>
<summary><strong>Deploy your own copy</strong></summary>

Any Node host works. With no settings, the site and demo run and real requests are switched off.

To accept real requests:

1. Set the values in [`.env.example`](.env.example). `DATABASE_URL`, `APP_SECRET` and `APP_URL` are required. AI, voice and email are optional.
2. Create the tables with `npm run db:migrate`.
3. To send invitations by email, verify a domain with Resend.

References are deleted after six months by a daily job in `vercel.json`. On another host, call `/api/cleanup` once a day.

</details>

## Known limits

- Commend doesn't check who people are or where they worked, and the letter page says so.
- Request limits (10 a day per IP address, 3 a day per referee) trust the host to set `X-Forwarded-For`.
- Voice answers need a Gemini key. Recordings are stored in Postgres, up to 3 MB each, and should move to object storage before heavy use.
- Students have no account, so a lost private link can't be recovered.

## Credits

Commend grew out of a team hackathon project by [@aren-gg](https://github.com/aren-gg), [@ranjitodedra](https://github.com/ranjitodedra) and [@GitShard1](https://github.com/GitShard1). This version is a rebuild by [@aren-gg](https://github.com/aren-gg), written with help from Claude.
