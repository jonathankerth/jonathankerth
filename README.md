# Hi, I'm Jonathan Gallardo-Kerth

I'm a full-stack engineer in Portland, OR. I build React, TypeScript, and Next.js apps
and the Python and Node.js APIs behind them, mostly serverless on AWS and GCP.
Day to day, I work across the UI, REST APIs, and SQL databases.

I'm looking for my next full-stack role, anywhere from UI-heavy to an even split of
frontend and backend, ideally at an early-stage company.

[Resume (PDF)](https://www.jonathankerth.com/Jonathan-Gallardo-Kerth-Resume.pdf) ·
[Portfolio](https://www.jonathankerth.com) · [LinkedIn](https://www.linkedin.com/in/jonathankerth/) ·
[Email](mailto:jonathanpkerth@gmail.com)

---

## What I'm working on

### Portland General Electric

I'm a full-stack engineer on PGE's internal operations tools, the apps people use to track outages, plan for storms, and dispatch field crews.

- Led the build of a storm-prediction tool from scratch, across the full stack, except for the machine learning. Our meteorologists use it to decide how many crews to stage before a storm and to predict storm damage.
- Built a new page on the outage dashboard (the UI, Python API endpoints, and PostgreSQL queries) that shows open and restored outages by location and feeder, and clarified the filters that separate storm outages from planned ones. About 15 people use it on a normal day and up to 150 during storms.
- Fixed outage pages that were timing out at the 30-second Lambda limit on ~1M rows by paginating the queries, adding indexes on Amazon RDS (PostgreSQL) through Liquibase, and loading the summary before the list.
- Met with dispatchers to find out why nobody used the equipment assignment feature, then replaced its 30-second reload on every save with optimistic updates in React. It saves each of our 12 dispatchers 5 to 10 minutes a day.
- Built a dispatcher upload tool and crew-board TV display that 12 dispatchers use every day. It replaced printed boards that had to be reprinted after every change and saves about 30 minutes per shift.
- Built Kiro agents for docs, Jira, and PR review. All 20 engineers on the team use the docs and Jira agents, and a doc update went from about an hour to a few minutes.
- Build and maintain Python Lambda pipelines that feed company-wide Snowflake reporting, refreshing millions of rows every 15 minutes.

### [Toffee Links](https://toffeelinks.app)

A football transfer-news app I co-founded. I'm the only developer, and I work with a partner who designs it and reviews the transfer rumors. It gets 100 to 200 daily users during transfer windows, and fans have cast over 16,000 votes.

- Next.js and TypeScript frontend with fan voting, a source-reliability leaderboard, shareable pages, and Stripe supporter payments.
- Python ingestion on GCP Cloud Functions. Every 6 hours a Claude (Anthropic API) job sorts new social posts so my partner can review them.
- Cut the homepage from 320 image requests and 3+ MB down to 167 requests and 1 MB.
- 4,800+ automated tests across Vitest, Playwright, and pytest, with the 4,500-test Vitest suite running before every push.

---

## Tech

**Languages:** TypeScript, JavaScript, Python, SQL<br>
**Frontend:** React, Next.js, Vite, Redux Toolkit, Tailwind CSS, Material UI<br>
**Backend:** Node.js, REST APIs, AWS Lambda, API Gateway, GCP Cloud Functions, Stripe<br>
**Databases:** PostgreSQL, Amazon RDS, Liquibase, Snowflake, Firestore, DynamoDB<br>
**Cloud & DevOps:** AWS (Amplify, Cognito, S3, CloudWatch), Terraform, CloudFormation, Jenkins, GitHub Actions, Docker, Vercel<br>
**Testing:** Playwright, Vitest, Jest<br>
**AI:** Anthropic API (Claude), OpenAI API, LLM evals, Claude Code, Kiro, MCP

---

## Outside of work

I've been to all 7 continents, most recently Antarctica. I also cook a lot, read fantasy books, and am a home lab enthusiast, with one NAS holding all my photo backups and another storing my front- and back-door camera footage securely and locally.
