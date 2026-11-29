# Jonathan Gallardo-Kerth

Full-stack engineer in Portland, OR. I build React, TypeScript, and Next.js apps
and the Python and Node.js APIs behind them, mostly serverless on AWS and GCP.
I work across the UI, REST APIs, and SQL databases.

### What I'm working on

**Portland General Electric** (full-stack engineer, internal tools)

- Built a new outage dashboard, UI plus the Python API endpoints and PostgreSQL queries, that outage coordinators and leadership use to track outages (15 people on a normal day, up to 150 during storms)
- Fixed outage pages that were timing out at the 30-second Lambda limit on ~1M rows by paginating the queries, adding indexes on Amazon RDS (PostgreSQL) through Liquibase, and loading the summary before the list
- Helped build a storm-prediction tool our meteorologists use to decide how many crews to stage before a storm
- Built a dispatcher upload tool and crew-board TV display that 12 dispatchers use every day, replacing printed boards
- Built Kiro agents for docs, Jira, and PR review. All 20 engineers on the team use the docs and Jira agents, and doc updates went from about an hour to a few minutes
- Build and maintain Python Lambda pipelines that feed company-wide Snowflake reporting, refreshing millions of rows every 15 minutes

**[ToffeeLinks](https://toffeelinks.app)**: a football transfer-news app where I'm the sole developer, working with a partner who is a designer and reviews the transfer rumors. 100 to 200 daily users during transfer windows.

- Next.js and TypeScript frontend with fan voting, a source-reliability leaderboard, shareable pages, and Stripe supporter payments
- Python ingestion on GCP Cloud Functions, with a Claude (Anthropic API) job every 6 hours that triages social posts for my partner to review
- Cut the homepage from 320 requests and 3+ MB to 167 requests and 1 MB
- 4,500+ Vitest tests plus Playwright and pytest, run before every push

I'm looking for a new full-stack role, ideally at an early-stage company.

[Portfolio](https://www.jonathankerth.com/Projects) · [Resume](https://www.jonathankerth.com) ·
[LinkedIn](https://www.linkedin.com/in/jonathankerth/) · [Email](mailto:jonathanpkerth@gmail.com)

---

### Tech

**Languages:** TypeScript, JavaScript, Python, SQL<br>
**Frontend:** React, Next.js, Vite, Redux Toolkit, Tailwind CSS, Material UI<br>
**Backend:** Node.js, REST APIs, AWS Lambda, API Gateway, GCP Cloud Functions, Stripe<br>
**Databases:** PostgreSQL, Amazon RDS, Liquibase, Snowflake, Firestore, DynamoDB<br>
**Cloud & DevOps:** AWS (Amplify, Cognito, S3, CloudWatch), Terraform, CloudFormation, Jenkins, GitHub Actions, Docker, Vercel<br>
**Testing:** Playwright, Vitest, Jest<br>
**AI:** Anthropic API (Claude), OpenAI API, LLM evals, Claude Code, Kiro, MCP

---

### Outside of work

Been to 6 of 7 continents (last one in December). I cook a lot, read fantasy books, and speak conversational Spanish.
