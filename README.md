<div align="center">

# Hi, I'm Manikanta Mettu

**Backend-leaning full-stack engineer** · B.Tech CSE (2026), IIIT Vadodara

I build backend services and automation pipelines on AWS: scheduled jobs, serverless APIs and AI-driven workflows that run every day without me touching them.

<p>
  <a href="https://manikanta-portfolio-pi.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-FF5722?style=for-the-badge&logo=todoist&logoColor=white" /></a>
  <a href="https://www.linkedin.com/in/manikanta2024/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:mettumanikanta098@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" /></a>
  <a href="https://leetcode.com/u/wJw1yURFh6/"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" /></a>
  <a href="https://www.youtube.com/@FutureBuilt-1989"><img src="https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white" /></a>
</p>

</div>

---

## About me

I'm a 2026 Computer Science graduate from IIIT Vadodara (International Campus Diu). I learned backend development in my second year and it has been the centre of my work ever since: APIs, databases, background jobs and the cloud plumbing that keeps them running.

Most of what I build starts from a problem I actually have. I run two YouTube channels, an English one about engineering and technology ([FutureBuilt](https://www.youtube.com/@FutureBuilt-1989)) and a Telugu one, and I got tired of doing the same publishing work by hand every day. So I automated it: first a scheduler that cross-posts my Reels to Facebook and X, then a full pipeline on AWS that researches, scripts, renders, fact-checks and publishes a new Short every morning. The same instinct shows up everywhere else in my repos: a screen-time tracker because I wanted to see where my day went, a Telugu voice-cloning studio for narration, a security scanner because I wanted to understand what makes a site unsafe.

What I care about when I build:

- **It has to run unattended.** Cron jobs on EventBridge, retries, per-step failure isolation, Telegram or email alerts when something breaks, and a way to recover without redeploying.
- **AI is a component, not the product.** I use LLMs (Gemini, Claude, Groq/Whisper) behind fallbacks, cost limits and grounding checks, so one bad model response can't publish something wrong.
- **Tests and guardrails before scale.** My main pipeline has about 1,480 offline tests that can never touch production, CI on every push, least-privilege IAM, and a deploy script that refuses to run against the wrong AWS account.
- **Write it down.** Every serious project has a README that explains how it works, how to run it and how to fix it when it breaks.

Right now I'm working as a software developer, and I'm looking for **backend, full-stack or SDE roles** where I can own services end to end. Alongside that I'm practising DSA in C++, learning Java, and working toward Forward Deployed Engineering: building directly with customers on real problems.


---

## Experience

### Software Development Engineering Intern · Sharp Peak
*March 2026 to present*
- Migrating an enterprise client's IoT sensor and occupancy analytics dashboard onto the company's new TypeScript platform, deciding feature by feature what to keep, rebuild or move behind role-based access.
- Rebuilding older client web apps on the new platform with full feature parity, starting from an audit of what the old app actually does.
- Setting up sensor-analytics reports in the team's internal admin app.
- Building and maintaining REST APIs in Node.js and Express, and keeping CI/CD running with GitHub Actions and Docker.
- Working in an Agile team with sprint ceremonies and code reviews.

### AI/ML Intern · IIT Tirupati
*December 2025 to March 2026*
- Built automated data preprocessing and evaluation pipelines in Python on Linux for the [DKGTrack](https://github.com/acyddl/DKGTrack) research framework.
- Tuned hyperparameters and batching to bring down model inference time.
- Wrote benchmarking and result-visualisation scripts, and documented findings in reports for the research team.

### Software Developer · Minimalistic Technology
*January 2025 to August 2025*
- Designed MongoDB schemas and optimised queries behind Node.js and Express REST APIs.
- Built React and Redux interfaces with reusable components, and wired them to those APIs.
- Added error boundaries and monitoring so the UI kept working when a backend call failed.
- Worked with product and design in an Agile team, with sprint planning, retrospectives and code reviews.

---

## Featured projects

### 🎬 FutureBuilt: autonomous YouTube Shorts engine
*Python · AWS ECS Fargate · EventBridge · S3 · DynamoDB · Lambda · Secrets Manager · FFmpeg · Gemini · Claude · Telegram*

A pipeline that turns each day's real engineering news into short videos for [@FutureBuilt-1989](https://www.youtube.com/@FutureBuilt-1989).
- An EventBridge rule starts a container on **ECS Fargate** at 06:00 IST. It collects leads from arXiv, IEEE Spectrum, NASA, Phys.org and Google News, and a history ledger drops anything already covered.
- A rule-based pre-rank builds a shortlist, then **Gemini** scores and scripts each story, with **Claude Haiku** as an automatic backup.
- Footage comes from Pexels, Pixabay and Wikimedia Commons, with frame checks for relevance. **FFmpeg** renders a 1080x1920 video with music and sound effects.
- **Claim-grounding and compliance gates** check every fact against the source. A video that fails is never auto-approved.
- A **Telegram** review card lets me approve or reject. Rejecting produces a replacement with a different story. Approved videos upload to YouTube at the next slot.
- Extras: a FastAPI "Studio" dashboard, a DynamoDB-backed publishing job queue, nightly analytics and A/B-test Lambdas, and a daily email report.
- Quality: about 1,480 offline tests, ruff, and GitHub Actions running tests on Python 3.11 and 3.12 plus a Docker build. Images build in CodeBuild and ship through ECR.

### 🧘 ChillBoard: digital wellness platform
*Node.js · Express · AWS Lambda · MongoDB · Next.js · S3 + CloudFront · Electron · SQLite · Chrome MV3 · TensorFlow.js*

A screen-time and wellbeing platform with a website, a Chrome extension and a Windows app, all talking to one backend.
- **Backend:** Express on AWS Lambda through the Serverless Framework, MongoDB, role-based JWT with admin-only routes, and a moderated reviews and challenges system.
- **Password reset done properly:** hashed 6-digit codes with a 10-minute TTL index, resend throttling, 3 requests an hour, 5 attempts per code, and email through Brevo with Resend and AWS SES as fallbacks.
- **Windows app:** Electron with a native UI Automation helper, a local SQLite store that syncs to the API, focus mode that blocks sites and apps, a per-user installer, auto-update and start-with-Windows.
- **Wellbeing AI (phase 1):** opt-in on-device classification of video types, daily features against a 28-day baseline, and a daily state with reasons and "Is this right?" feedback.
- **Chrome extension:** tracks tab usage across sessions, with the server as the source of truth. [Chrome Web Store](https://chromewebstore.google.com/detail/chillboard-extension/feaegaofmcfblfmegpkliepealjhongd)
- Tests: 16 desktop tests, plus 15 unit and 19 API tests against a scratch database.

### 📅 Instagram Reel Scheduler
*Node.js 20 · AWS Lambda · API Gateway · EventBridge · MongoDB Atlas · Cloudinary · Meta Graph API · X API · Chrome MV3*

Schedule Reels from a sidebar injected straight into instagram.com, then cross-post automatically.
- A **Lambda cron every minute** picks up due posts, publishes the Reel, then posts to Facebook Reels, Facebook Stories and X, each in its own isolated step so one platform failing never blocks the others.
- Per-platform IDs and exact error messages are stored for each post, with one-click retry and per-platform analytics in the sidebar.
- A daily cron refreshes the Instagram long-lived token before it expires. Cloudinary URL transforms create Story variants without re-uploading.
- Telegram alerts on every success or failure.

---

## More things I've built

**Backend and full-stack**
- [Mini Plant Store API](https://github.com/manikanta201104/Plant_Backend): REST catalog with search, category filters, Joi validation and admin CRUD with image upload (Express, MongoDB). Paired with a [React frontend](https://github.com/manikanta201104/mini-plant-store).
- [Video platform backend](https://github.com/manikanta201104/Backend-project): auth with access and refresh tokens, Cloudinary uploads and paginated aggregation pipelines (Express, MongoDB).
- [File sharing service](https://github.com/manikanta201104/Filesharing_Backend): upload, expiring download links and email delivery (Express, MongoDB, Multer).
- [Unified feedback inbox](https://github.com/manikanta201104/unified-feedback-inbox): Express and Prisma backend with a Next.js and React Query frontend.
- [Transcription API](https://github.com/manikanta201104/Transcribe-Backend): audio upload to text with Groq's Whisper models.
- A bilingual (English and Telugu) website and API for a legal practice: an advocate dashboard, file uploads to S3 and email through AWS SES, deployed on AWS Lambda.
- Habit and sleep tracker: Next.js 14, Prisma and PostgreSQL, JWT auth and Recharts analytics.
- [Courier management system](https://github.com/manikanta201104/courier_management_system): DBMS project in PHP and MySQL, containerised with Docker.

**AI and data**
- Telugu voice studio: voice cloning with IndicF5 on a GPU notebook, served through FastAPI, with a small React app for generating narration. Reference audio is transcribed with Whisper ([AI Telugu story narrator](https://github.com/manikanta201104/AI-Telugu-Story-Narrator)).
- [GenAI text summarizer](https://github.com/manikanta201104/genai-text-summarization-main): summarises typed text, PDFs, DOCX and audio, in a modular package with tests.
- [Customer feedback analyzer](https://github.com/manikanta201104/Customer-feedback-sentiment-analysis-with-CSV-files-Generative-Ai-main): CSV reviews in, then sentiment, themes and improvement suggestions out, using Gemini.
- [Customer churn prediction](https://github.com/manikanta201104/Customer-Churn-Prediction-main): end-to-end ML classifier with a project report.

**In progress**
- Website security scanner: an Express and Next.js app that scans a URL and reports fixes. The first phase covers security headers and TLS; browser scanning with Playwright, DNS checks (SPF, DKIM, DMARC) and exposed-file checks are next.
- AI code explainer and refactoring assistant: Node.js and TypeScript, Passport OAuth and JWT, Prisma and PostgreSQL, Python AI services.

> More on my [portfolio](https://manikanta-portfolio-pi.vercel.app/).

---

## Tech stack

<div align="center">

**Backend and data**<br>
<img src="https://skillicons.dev/icons?i=nodejs,express,python,fastapi,mongodb,postgres,mysql,redis,prisma&theme=dark" />

**Cloud and DevOps**<br>
<img src="https://skillicons.dev/icons?i=aws,docker,githubactions,linux,bash,nginx,git&theme=dark" />

**Languages and frontend**<br>
<img src="https://skillicons.dev/icons?i=js,ts,java,cpp,react,nextjs,tailwind,electron&theme=dark" />

</div>

---

## Activity

<div align="center">
<img height="170" src="https://github-readme-stats.vercel.app/api?username=manikanta201104&show_icons=true&theme=tokyonight&hide_border=true&include_all_commits=true&count_private=true&rank_icon=github&cache_seconds=86400&v=2" />
<img height="170" src="https://leetcard.jacoblin.cool/wJw1yURFh6?theme=dark&font=Fira%20Code" alt="LeetCode stats" />
</div>
