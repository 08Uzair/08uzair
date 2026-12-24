# mohammad uzer qureshi

BCA @ Amity University, Noida. Full stack developer -> REST APIs -> MCP servers -> n8n agents -> one-request AWS deploys -> etc. Two internships in, most of it shipped outside the syllabus.

Any API is an agent that hasn't shipped yet.

---

### what I'm working on

- **AI Integration Generator** — a developer tool that scans an existing API and generates the whole AI integration around it: a typed MCP server, a streaming chat backend on Groq, and a drop-in `AiChat.jsx`. Docker config and docs included, zipped and ready to run. Eight steps in a wizard, zero code written. [live](https://uzerqureshi-mcpgenerator.vercel.app/) · [repo](https://github.com/08Uzair/Ai-Integration-Generator)
- **ai-integration-generator-cli** — the same eight steps without the browser. One terminal command drops a standalone integration project in the current directory. Published to npm.
- **n8n agent workflows** — workflows that read intent and call the right REST endpoint on their own. Started as one blog agent, turned into how I wire anything that would otherwise be a CRUD screen.
- **AWS playground** — IAM, EC2, S3, Lambda, RDS, DynamoDB, Route53, SNS, SQS, wired together until the free tier started asking questions. Most of it now lives in deployment scripts.

---

### things I've built

| project | what |
|---|---|
| [AI Integration Generator](https://github.com/08Uzair/Ai-Integration-Generator) | scans your API, generates an MCP server + Groq chat backend + React chat component + Docker setup. nothing in the original codebase changes. |
| [AWS EC2 automation](https://github.com/08Uzair/aws-ec2-automation) | one API request provisions an EC2 instance and deploys a Dockerized app from GitHub. User Data installs Docker, builds, and brings the container up. nobody touches the console. [demo](https://youtu.be/jxxod8CJKP8) |
| [Blogii](https://github.com/08Uzair/Uzer-2025) | AI blog platform. an n8n agent does full CRUD through plain language — OpenAI reads the intent, the workflow picks the REST operation. Next.js, Tailwind, JWT. [live](https://uzerqureshi-blog.netlify.app/) · [demo](https://youtu.be/uINd_sg_WIo) |
| [e-commerce storefront + admin](https://github.com/08Uzair/Uzer-2024) | two front ends over one Node/Express/MongoDB API. persistent cart, end-to-end order flow, admin dashboard with analytics. one contract instead of two codebases drifting apart. [storefront](https://youtu.be/yDyqnpCzAOU) · [admin](https://youtu.be/aHzWbpDV-KA) |
| [social media app](https://github.com/08Uzair/Social-Media-Application) | auth, posts, stories, likes, bookmarks, follow system. Cloudinary for media, Node + Express API, split across Vercel and Render. |
| multi-vendor e-commerce @ Techchaze | React, Next.js, React Native, Strapi. rebuilt the frontend architecture and dragged Page Speed from 30 to 85. |
| hospital site @ BharatKare | React frontend over a WordPress CMS. cleared 50+ critical bugs and made it stable enough to stop being an emergency. |
| [portfolio v1](https://uzerqureshi-portfolio.vercel.app/) | conversational portfolio — you ask it things instead of scrolling. still up, still answering. |

---

### stack

JavaScript · Next.js · React · Redux · Zustand · Node · Express · Tailwind · shadcn/ui
MongoDB · PostgreSQL · Supabase · Strapi · Sanity
AWS (EC2 · S3 · Lambda · IAM · RDS · DynamoDB · Route53 · SNS · SQS) · Docker · MCP · n8n · GitHub Actions

4th place at the MMCOE Pune hackathon. Hacktoberfest completed.

Usually found somewhere between a Postman tab, an n8n canvas and an EC2 console at 1 AM.

---

### links

[portfolio](https://uzerqureshi.vercel.app/) · [linkedin](https://www.linkedin.com/in/uzairqureshi0803/) · [email](mailto:uzerqureshi26@gmail.com)
