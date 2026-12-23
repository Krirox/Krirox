<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:14120b,100:1c1814&height=168&section=header&text=Krishiv%20Agarwal&fontSize=48&fontColor=f4efe6&fontAlignY=34&desc=Krirox%20%C2%B7%20Bangalore%20%C2%B7%20AI%2FML&descAlignY=58&descSize=16" width="100%" alt="Krishiv Agarwal" />

Agent records, shop software, and products with a camera or a voice in the loop.

[email](mailto:agarwalkrishiv06@gmail.com) · [linkedin](https://www.linkedin.com/in/krishivag) · [github](https://github.com/Krirox) · [elitefolks](https://www.elitefolks.com/)

<br/>

<img src="https://img.shields.io/badge/B.Tech_AI%2FML-Polaris_School_of_Technology-1c1814?style=flat-square&labelColor=14120b" alt="Polaris" />
<img src="https://img.shields.io/badge/open_to-internships_%26_product_roles-c4a574?style=flat-square&labelColor=14120b" alt="Open to work" />
<img src="https://img.shields.io/github/stars/Coder-s-OG-s/Trajectory-IR?style=flat-square&label=Trajectory%20IR&color=1c1814&labelColor=14120b" alt="Trajectory IR stars" />
<img src="https://img.shields.io/github/stars/Krirox/anti-ai-slop-skills?style=flat-square&label=anti-ai-slop&color=1c1814&labelColor=14120b" alt="anti-ai-slop stars" />

</div>

I am Krishiv Agarwal. I study artificial intelligence at Polaris School of Technology, Bangalore (B.Tech, 2025–2029), and I build the software around that study: a coding product students can talk to, counters that turn a messy shop message into a bill, and a camera try-on for a jewellery store.

The research thread is [Trajectory IR](https://github.com/Coder-s-OG-s/Trajectory-IR). It is a flight recorder for AI agents. I co-authored the paper with Siddharth Singh: *Trajectory IR: A Portable Record for Resuming Sealed Agent Plans*. I also land fixes on the Go client.

Write to me if you want someone who has shipped a product and can also read a crash log.

<div align="center">

## Now

<table>
<tr>
<td width="33%" valign="top">

**Research**

Sealed agent plans, effect classes, and the `.tir` package. The paper is written. The library is Apache-2.0, Go first, Python in step with it.

</td>
<td width="33%" valign="top">

**Product**

[EliteFolks](https://www.elitefolks.com/): voice tutor, in-browser IDE, mock interviews, and a 1v1 coding arena.

</td>
<td width="33%" valign="top">

**In the store**

Virtual try-on at a jewellery counter. Billing for building-material shops. Both are private builds. I can walk through either.

</td>
</tr>
</table>

</div>

## Research

An agent that can deploy, charge, or send mail is a bad place to learn that "resume" means "try again." Trajectory IR keeps the plan the model already committed to, and a rule for tools that must not start twice.

A run is an append-only log of typed nodes. The plan for a step, arguments filled in, is sealed before any tool that changes the world is allowed to run. If the process dies mid-call, resume replays that seal. It does not ask the model for a fresh plan of the same step. A non-idempotent call with no stored result stops and waits for a person. The log exports as a `.tir` zip that Go and Python are specified to hash the same way. An optional Ed25519 signature covers the package.

It sits on top of durable engines such as Temporal, DBOS, and Restate. It does not replace them, and it is not another agent framework. The project is preparing a CNCF Sandbox application. That is not a membership.

On the repository I have merged work on the client itself: reject a plan that cannot run before the `DECISION` seal, keep durable memos exact across a lost save, page node reads so a list does not pull the whole trajectory, and keep the OpenSSF Scorecard notes honest.

The paper states that contract. It does not claim a conference or a journal, and it does not re-run the conformance suite. Siddhartha Singh leads the project. I am a contributor and a co-author, not a maintainer.

[Repository](https://github.com/Coder-s-OG-s/Trajectory-IR) · [spec](https://github.com/Coder-s-OG-s/Trajectory-IR/blob/main/docs/MASTER_SPECIFICATION.md) · [v0.4.0](https://github.com/Coder-s-OG-s/Trajectory-IR) · [scorecard](https://scorecard.dev/viewer/?uri=github.com/Coder-s-OG-s/Trajectory-IR)

## Selected work

### Public

**[EliteFolks](https://www.elitefolks.com/)** — coding school you can talk to.
Voice tutor on the Gemini Live API, with the editor, console, and the lesson in context. Chat tutor beside it. Monaco in the browser, Python through Pyodide, plus other languages. XP, streaks, a skill radar, mock interviews, and a live 1v1 arena. Next.js 16, React 19, TypeScript, Tailwind, Appwrite, Cloudflare Turnstile. The data layer moved from Supabase to Appwrite. Keys stay on the server.

**[anti-ai-slop](https://github.com/Krirox/anti-ai-slop-skills)** — a skill that refuses the average AI website.
Ten-point rubric for generic UI: purple gradients, three identical cards, copy that could belong to any company. It picks an aesthetic and holds it. The profile you are reading is trying to pass that test.

**[MilestoneNest](https://github.com/Krirox/MilestoneNest)** — goals broken into milestones, not a flat to-do list.
React and Vite, Express, MongoDB, JWT, Socket.io, drag-and-drop boards, Recharts, Three.js, and Gemini summaries.

**[OpenEnv data cleaning](https://github.com/Krirox/openenv-data-cleaning)** — an RL environment where the agent repairs a SQLite database with SQL.
Dedup, email cleanup, and filling null salaries from department averages. Docker, FastAPI, OpenEnv.

**[AvQuint](https://github.com/Krirox/AvQuint)** — a MERN task app with a dark mode.

### On a counter, a phone, or a call

These repos are private. The work is real.

**Jewel-on** — virtual try-on for one jewellery store.
Staff sign in for that store, photograph a piece, and the background comes off. The customer faces the camera, or holds up a hand, and the piece sits on the ear, neck, forehead, nose, finger, or wrist. The owner adds staff. A second store cannot see the first store's catalog. Expo, FastAPI on the shop PC, SQLite, MediaPipe, and background removal. Live view and the saved photo are the same canvas.

**Yaad** — a spoken memory, searched against unclaimed family money.
The caller can say a name, a village, and "do lakh." The ranker keeps the life policy and shows the near-misses it refused. If two records are close, it asks one question. Unknown families are refused. Python, FastAPI, speech in and speech out. Built for the Gnani challenge on a practice index and synthetic audio. No real phone numbers, PAN, or Aadhaar.

**DeskBill** — the bill for a building-material counter.
Hardware, wire, pipe, bath fittings, tiles, plywood, cement, steel. The person pastes a WhatsApp scrap, drops a PDF, or drops a photo of a list. The PC reads it, matches that shop's own list, and asks when the line is thin. A price in the message does not overwrite the shop rate. Go and TypeScript. Tesseract stays on that PC. It does not log into WhatsApp.

**Shop systems** — Soni Jewellers (orders and stock, Next.js), AE Services (offline store work), BillVantage, and a hardware inventory desk. Freelance work for people who sell things across a counter.

### Shorter builds

| | |
|---|---|
| Swiggy Resonance | Campus demo for a Swiggy challenge at DTU Rohini. Students with the same taste and a free window get one suggested order. Each person is delivered separately. TypeScript. Private repo. |
| InfoZenko | OSINT dashboard, 14 modules, for authorized research. React, FastAPI, PostgreSQL, Redis, JWT, rate limits. Private. |
| Vera | magicpin challenge bot. Stateful replies on Gemini. It will not invent a metric the context does not contain. Private. |
| [Datacom kudos](https://github.com/Krirox/datacom-kudos-portal) | Forage simulation. An internal kudos portal. |
| [mera.health take-home](https://github.com/Krirox/mera-health-takehome) | Engineering exercise. Python. |

## Stack

Used in these projects. Not a wishlist.

<div align="center">

<img src="https://skillicons.dev/icons?i=ts,js,py,go,html,css,react,nextjs,vite,tailwind,nodejs,express,fastapi,mongodb,postgres,sqlite,redis,firebase,docker,git,linux,vercel,threejs&theme=dark&perline=12" alt="Languages, web, data, and tools" />

</div>

| | |
|---|---|
| Languages | TypeScript, JavaScript, Python, Go, SQL, HTML, CSS |
| Web | Next.js, React, Vite, Expo, Tailwind CSS, Monaco, Three.js, React Three Fiber, GSAP, Framer Motion, Recharts, Socket.io |
| Services | Node.js, Express, FastAPI, Appwrite, MongoDB, PostgreSQL, SQLite, Redis, Firebase, JWT |
| Models and media | Gemini Live and Gemini text, Claude, Groq, MediaPipe, background removal, Pyodide, speech recognition and synthesis, Tesseract on the billing PC |
| Agent work | Sealed decisions, six effect classes, `.tir` packages, the Go SDK, the Python port, conformance tests, MCP status tools |
| Shipping | Docker, Vercel, GitHub Actions, Cloudflare Turnstile, Sentry, PostHog, Upstash, Stripe, pytest, Vitest |

Coursework beside that: data structures, and Java at a beginner level. I do not ship Java.

## What I want to be hired for

- Agent infrastructure. Crash recovery, effect types, audit logs, Go or Python.
- Product engineering. Next.js or FastAPI, from a blank repo to something a stranger can use.
- Applied vision and voice. Try-on, speech in, a careful answer out.
- Internships. I am in the degree now. I can start, and I can show the repos.

If a role is "make the dashboard purple," send it to someone else. [The skill](https://github.com/Krirox/anti-ai-slop-skills) is public for a reason.

## School

**Polaris School of Technology**, Bangalore. B.Tech in Artificial Intelligence and Machine Learning, 2025–2029.

Independent work alongside it: the jewellery and hardware systems above, hiring exercises, and the Trajectory IR paper.

<div align="center">

## GitHub

<a href="https://github.com/Krirox">
<img src="https://streak-stats.demolab.com/?user=Krirox&theme=dark&hide_border=true&background=14120b&stroke=3a342c&ring=c4a574&fire=c4a574&currStreakLabel=f4efe6&sideLabels=a39886&currStreakNum=f4efe6&sideNums=f4efe6&dates=8a8172" alt="GitHub streak" width="70%" />
</a>

<br/>

<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Krirox&layout=compact&hide_border=true&bg_color=14120b&title_color=f4efe6&text_color=c9c2b2&langs_count=8" alt="Top languages" />

</div>

## Reach me

**Krishiv Agarwal** · Bangalore
[agarwalkrishiv06@gmail.com](mailto:agarwalkrishiv06@gmail.com) · [linkedin.com/in/krishivag](https://www.linkedin.com/in/krishivag) · [github.com/Krirox](https://github.com/Krirox)

Best note is a specific one: a repo, a role, or a bug you want read. I answer those.
