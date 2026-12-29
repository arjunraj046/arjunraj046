![Arjun Raj, Full Stack Developer](./banner.svg)

# Hi, I'm Arjun Raj

**Full Stack Developer with 3+ years of experience**, based in Kochi, India. I build and deploy web applications with the MERN stack and TypeScript, from database design and REST APIs to the React front end. I currently work remotely on Learning Management System (LMS) platforms at AVAIBE, and recently built a multi-tenant AI SaaS from architecture to production. My security training (CEH, CPT) shapes how I design authentication, tenant isolation and APIs.

[![Portfolio](https://img.shields.io/badge/Portfolio-0F766E?style=for-the-badge)](https://portfolio-website-arjun.vercel.app) [![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/arjun046/) [![Email](https://img.shields.io/badge/Email-334155?style=for-the-badge)](mailto:arjunraj004466@gmail.com)

## Featured project: Mozhi AI

**A multi-tenant AI customer support SaaS.** Businesses add their own knowledge (text, Markdown or PDF) and embed an AI support assistant on any website with one script tag.

[![Mozhi AI home page](./mozhi-ai.jpg)](https://mozhiai.duckdns.org)

| Area | What I built |
| --- | --- |
| **RAG pipeline** | Topic-aware chunking, local embeddings in pgvector with an HNSW index, workspace-scoped cosine search, and grounded Gemini answers with safe fallbacks |
| **LLM safety and cost** | Prompt-injection defences, budget guards, per-bot limits and Redis caching |
| **Security** | Tenant isolation on every query, JWT auth with HttpOnly refresh cookies, email one-time codes, domain-locked widget endpoints, rate limiting and upload allow-lists |
| **Product** | Shadow DOM chat widget, React dashboard and Razorpay subscription billing |
| **Delivery** | Docker Compose, Nginx and HTTPS on Oracle Cloud, GitHub Actions CI/CD, and 320+ pytest tests |

<details>
<summary><b>Architecture: how a question is answered</b></summary>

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

`Python` `Django REST Framework` `React` `PostgreSQL + pgvector` `Google Gemini` `Redis` `Docker`

**[View live demo](https://mozhiai.duckdns.org)** · Source code is private

## More projects

### [ClassLens](https://github.com/arjunraj046/classlens)

Assesses recorded online classes and returns a rating, a score out of 100 and timestamped evidence. Only the extracted audio is sent to Gemini, and the final label is calculated in code, so the same ratings always give the same result.

`Node.js` `Express.js` `React` `MongoDB` `Google Gemini` `ffmpeg` `Docker`

[Live demo](https://classlens.mozhiai.duckdns.org) · [Source code](https://github.com/arjunraj046/classlens)

### [Gameo](https://github.com/arjunraj046/Gameo-e-commerce-platform-)

A server-rendered e-commerce store with Razorpay payments, Twilio OTP verification, session auth with bcrypt hashing, Cloudinary uploads and a Chart.js admin dashboard.

`Node.js` `Express.js` `Handlebars` `MongoDB` `Bootstrap` `Razorpay` `Twilio`

[Live demo](https://gameo.onrender.com/) · [Source code](https://github.com/arjunraj046/Gameo-e-commerce-platform-)

## Experience

**Full Stack Developer, AVAIBE** · Remote · Aug 2024 to present

- Build and maintain LMS platforms end to end, from backend APIs to the web front end
- Deliver features across multiple LMS products as part of a fully remote team

**Full Stack Engineer, Cygnotech Labs** · Kochi, India · Nov 2023 to Apr 2024

- Built REST APIs and full stack applications with React, TypeScript, Node.js, Express.js, MongoDB and PostgreSQL
- Deployed applications on AWS (EC2, S3, Route 53) and contributed to a clean, scalable architecture

**Java Developer Intern, Inmakes Infotech** · Kochi, India · Jan 2023 to Jun 2023

- Supported backend development in Core Java and built responsive React interfaces with Tailwind CSS

## Technical skills

![JavaScript, TypeScript, React, Redux, Tailwind CSS, Node.js, Express, MongoDB, PostgreSQL, Redis, AWS, Docker, Nginx and GitHub Actions](https://skillicons.dev/icons?i=js,ts,react,redux,tailwind,nodejs,express,mongodb,postgres,redis,aws,docker,nginx,githubactions&perline=14)

| Area | Tools and practices |
| --- | --- |
| **Languages** | JavaScript (ES6+), TypeScript, Core Java |
| **Frontend** | React, Redux Toolkit, RTK Query, HTML5, CSS3, Tailwind CSS, Bootstrap, shadcn/ui |
| **Backend** | Node.js, Express.js, REST APIs, JWT authentication, WebSockets (Socket.IO) |
| **Databases** | MongoDB, PostgreSQL, pgvector, Redis, Firebase |
| **Cloud and DevOps** | AWS (EC2, S3, Route 53), Oracle Cloud, Docker, Nginx, GitHub Actions, Git, Postman |
| **AI and LLM** | Retrieval-augmented generation, Google Gemini, embeddings, vector search |
| **Engineering** | System design, clean architecture, database design, application security, performance optimization, payment integration |
| **Familiar with** | Python, Django REST Framework, pytest, Jest |

## Education and certifications

- **Master of Computer Applications (MCA), AI & ML**, Amity University Online, 2023 to 2025
- **Bachelor of Commerce (B.Com), Computer Applications**, Mahatma Gandhi University, 2017 to 2020
- **Certified Ethical Hacker (CEH)** and **Certified Penetration Tester (CPT)**, with a six-month cybersecurity internship at Red Team Hacker Academy, 2021

## Contact

Reach me by [email](mailto:arjunraj004466@gmail.com) or on [LinkedIn](https://www.linkedin.com/in/arjun046/). I'm based in Kochi, India (UTC+5:30).
