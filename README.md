![Arjun Raj, Full Stack Developer](./banner.svg)

# Hi, I'm Arjun 👋

**Full Stack Developer in Kochi, India.** I build web applications with the MERN stack and TypeScript, and AI products using retrieval-augmented generation (RAG). I currently work remotely on Learning Management System (LMS) platforms at AVAIBE.

[![Portfolio](https://img.shields.io/badge/Portfolio-0F172A?style=for-the-badge&logo=vercel&logoColor=white)](https://portfolio-website-arjun.vercel.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/arjun046/)
[![Email](https://img.shields.io/badge/Email-B91C1C?style=for-the-badge&logo=gmail&logoColor=white)](mailto:arjunraj004466@gmail.com)

## Featured projects

### [Mozhi AI](https://mozhiai.duckdns.org) · AI customer support SaaS
Businesses add their own knowledge and embed an AI support assistant on any website with one script tag.

- RAG pipeline with topic-aware chunking, pgvector (HNSW) search and grounded Gemini answers
- Tenant isolation on every query, prompt-injection defences, budget guards and rate limits
- Deployed on Oracle Cloud with Docker, Nginx and GitHub Actions, and covered by 320+ tests

`Python` `Django REST Framework` `React` `PostgreSQL + pgvector` `Redis` `Docker` · [Live demo](https://mozhiai.duckdns.org) · Source is private

<details>
<summary><b>How Mozhi AI answers a question</b></summary>

```mermaid
flowchart LR
  A[Business knowledge<br/>text, Markdown, PDF] --> B[Topic-aware chunking]
  B --> C[Local embeddings]
  C --> D[(pgvector<br/>HNSW index)]
  V[Visitor question] --> W[Chat widget]
  W --> G[Budget guards<br/>and rate limits]
  G --> S[Workspace-scoped<br/>vector search]
  D --> S
  S --> L[Grounded Gemini answer<br/>or safe fallback]
```

</details>

### [ClassLens](https://github.com/arjunraj046/classlens) · AI class quality assessment
Turns a recorded online class into a rating, a score out of 100 and timestamped evidence.

- Sends only extracted audio to Gemini; the video never leaves the server
- The final label is calculated in code, so the same ratings always give the same result

`Node.js` `Express` `React` `MongoDB` `Gemini` `ffmpeg` `Docker` · [Live demo](https://classlens.mozhiai.duckdns.org) · [Code](https://github.com/arjunraj046/classlens)

### [Gameo](https://github.com/arjunraj046/Gameo-e-commerce-platform-) · E-commerce store
A server-rendered store for games and consoles with payments, OTP verification and an admin dashboard.

`Node.js` `Express` `Handlebars` `MongoDB` `Razorpay` `Twilio` `Cloudinary` · [Live demo](https://gameo.onrender.com/) · [Code](https://github.com/arjunraj046/Gameo-e-commerce-platform-)

## Tech stack

[![Main technologies](https://skillicons.dev/icons?i=js,ts,react,redux,tailwind,nodejs,express,mongodb,postgres,redis,aws,docker,nginx,githubactions,python,django&perline=8)](https://skillicons.dev)

| Area | Tools |
| --- | --- |
| **Languages** | JavaScript (ES6+), TypeScript, Core Java |
| **Frontend** | React, Redux Toolkit, RTK Query, Tailwind CSS, shadcn/ui |
| **Backend** | Node.js, Express, REST APIs, Socket.IO, JWT |
| **Databases** | MongoDB, PostgreSQL, pgvector, Redis, Firebase |
| **Cloud and DevOps** | AWS (EC2, S3, Route 53), Oracle Cloud, Docker, Nginx, GitHub Actions |
| **AI** | RAG, Google Gemini, embeddings, vector search |
| **Familiar with** | Python, Django REST Framework, pytest, Jest |

## Background

- **Full Stack Developer**, AVAIBE (Aug 2024 to present)
- **Full Stack Engineer**, Cygnotech Labs (Nov 2023 to Apr 2024)
- **MCA, AI & ML**, Amity University Online
- **Certifications:** Certified Ethical Hacker (CEH), Certified Penetration Tester (CPT)
