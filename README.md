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

### open source

Merged into the tools I build with.

<p>
<a href="https://github.com/strapi/strapi/pull/28995"><img src="https://img.shields.io/badge/%40strapi-0d1117?style=flat-square&logoSize=auto&logo=strapi&logoColor=8E75FF" alt="@strapi" height="28" /></a>
<a href="https://github.com/sanity-io/sanity/pull/17264"><img src="https://img.shields.io/badge/%40sanity--io-0d1117?style=flat-square&logoSize=auto&logo=sanity&logoColor=F03E2F" alt="@sanity-io" height="28" /></a>
<a href="https://github.com/idurar/idurar-erp-crm/pull/1551"><img src="https://img.shields.io/badge/%40idurar-0d1117?style=flat-square&logoSize=auto&logo=data%3Aimage%2Fpng%3Bbase64%2CiVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAIAAAD8GO2jAAACYklEQVR4nOyTTUhUURSAz333vKfOvGnGNHAca8TC1xghUpsiwWjRD7hQIuhnkYGLFkHgxj8wIcNdENSmZVCLNlFtpCy3BlEYiFoMLWwkRK1x3vh%2B7n03HLxk4qTVG2gx392cc%2B695xvOvItCiNEP3%2Fsezr5NmswDX0AFDtUFhy7UnDgYJi8nvp28Oc19ar1%2BUQVG%2Bg06Fb40u%2BDKop8IAVNfLILnxplXgPZyVkrhugMA80CRcaEoCoqCouAvBEhJOEBl5rdApWSkvz55t9GoLpU1XwX3OuPNRqCMsmfd9eVB6rOgq7Wqo6UikzEty6qJiMdd%2B5D6J2g9HBm%2BWJPJZHIZWJbdbJTduRKX%2B3mh0NAp47w0xsue9xjMznLuISIhRAjBOT92oGJh2X3zyZQHNwFl8BMC0NseVaky%2FCRluaIqgk%2B76xEcWlIaCqmQw3WZ6zoAcPty7XTKejGRlrc3QuDsuIzXGDof622PMcZm5pz7o%2FMdx3c1xEoUhSjK5vNcyrAjfZPTKUsW8guaE3pPW%2FXppkg6nebcU1VV14Ny83d8nFs5c2smtehmHS%2Bv4KihvxowBHcdx0WkiKhpmjy2BZxzSqkH8D5ptg7PpJbcjV9RZQgfXd9rr2QZY8FgIBAIbL87ANi2bZpZc3k5EaWvb%2ByP7VR%2FERACD67VVUeorgd1Xad0Wy9o%2FdI0zfM8xrhlWbGwNzaY2F2x5lgV9LZFTzVFEDHf37gliBgK6TtyIKq1lerYYGJPZW4GLQOTLhOFIPl1JX71HUkt2tFy7Y9%2F8%2Fb4PG%2BvvkmZFgTln27%2FD4IfAwBxKCtMkQi%2FFAAAAABJRU5ErkJggg%3D%3D" alt="@idurar" height="28" /></a>
</p>

| org | what merged |
|---|---|
| **[@strapi](https://github.com/strapi/strapi/pull/28995)** | scope content-api token revoke to content-api tokens |
| **[@sanity-io](https://github.com/sanity-io/sanity/pull/17264)** | render collapsible chevrons at readable size |
| **[@idurar](https://github.com/idurar/idurar-erp-crm/pull/1551)** | secure password reset tokens |

Open PRs sitting in [payload](https://github.com/payloadcms/payload), [next.js](https://github.com/vercel/next.js) and [Rocket.Chat](https://github.com/RocketChat/Rocket.Chat). Hacktoberfest completed.

---

### stack

JavaScript · Next.js · React · Redux · Zustand · Node · Express · Tailwind · shadcn/ui
MongoDB · PostgreSQL · Supabase · Strapi · Sanity
AWS (EC2 · S3 · Lambda · IAM · RDS · DynamoDB · Route53 · SNS · SQS) · Docker · MCP · n8n · GitHub Actions

4th place at the MMCOE Pune hackathon.

Usually found somewhere between a Postman tab, an n8n canvas and an EC2 console at 1 AM.

---

### activity

<img src="activity/2026.svg" alt="2026 activity" width="520" />

<details><summary><b>2025</b></summary><br/><img src="activity/2025.svg" alt="2025 activity" width="520" /></details>
<details><summary><b>2024</b></summary><br/><img src="activity/2024.svg" alt="2024 activity" width="520" /></details>
<details><summary><b>2023</b></summary><br/><img src="activity/2023.svg" alt="2023 activity" width="520" /></details>

---

### links

[portfolio](https://uzerqureshi.vercel.app/) · [linkedin](https://www.linkedin.com/in/uzairqureshi0803/) · [email](mailto:uzerqureshi26@gmail.com)
