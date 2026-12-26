<img src="./assets/hero.svg" width="100%" alt="Umar Javaid (Omii), frontend developer moving into cloud and DevOps. Animated diagram of VaultDocs serving a file: browser to EC2 to RDS, then a direct download from S3 with a signed link.">
 
I build web apps with Next.js, React and TypeScript, and I’m now learning to run them on AWS with Docker and Linux. I study Software Engineering at the Virtual University of Pakistan and I’m open to frontend and cloud opportunities.
 
**[Portfolio](https://omiii.vercel.app)** &nbsp;&nbsp; **[Docker Hub](https://hub.docker.com/u/omarii927)**
 
## What I’m building
 
<details open>
<summary><b>VaultDocs</b>: document management on AWS (in progress)</summary>
 
A portfolio SaaS designed around law, healthcare and accounting firms. Decisions so far:
 
- **No SSH.** Server access goes through Systems Manager Session Manager.
- **No secrets in code.** They live in Parameter Store.
- **Downloads skip the API.** Files come straight from S3 through presigned URLs.
- **Free Tier only.** EC2 sits in a public subnet to avoid a NAT Gateway bill, while RDS stays private.
 
Built with Node.js, PostgreSQL, Docker, EC2, S3, RDS and IAM, and written up as a 15-phase engineering handbook.
 
</details>
 
<details>
<summary><b>WatchVault</b>: your YouTube Watch Later, actually organized (in progress)</summary>
 
A Chrome extension in vanilla JavaScript (Manifest V3) that will add a sidebar to Watch Later with live search, tags, duration filters and bulk delete. Data stays in your browser, with no external APIs.
 
</details>
 
<details>
<summary><b>Design Inspector</b>: read any page’s design (in progress)</summary>
 
A Chrome extension that shows fonts, colors, sizes and ratios, and extracts a theme palette from the page you’re on.
 
</details>
 
<details>
<summary><b>S3 CLI</b>: file uploads from the terminal</summary>
 
Built with AWS SDK v3: streaming uploads, multipart support and presigned URLs.
 
</details>
 
<br>
 
<img src="./assets/roadmap.svg" width="100%" alt="Roadmap: foundations done, AWS Cloud Practitioner in progress, then Solutions Architect Associate, IaC and containers, DevOps and observability, security and FinOps, AI engineering.">
 
## Toolbox
 
```console
$ omii status
 
SERVICE    STATE       RUNNING ON
frontend   healthy     Next.js, React, TypeScript, Tailwind CSS
backend    healthy     Node.js, REST APIs, PostgreSQL
cloud      deploying   AWS (EC2, S3, RDS, IAM), Docker, Linux, Git
security   learning    networking, SIEM and SOC basics, Nmap
```
 
<details>
<summary><b>Courses and labs</b></summary>
 
- **Google:** Foundations of Cybersecurity; Play It Safe: Manage Security Risks; Networks & Network Security; Operating Systems: Power User; Technical Support Fundamentals
- **Meta:** React Basics
- **University of London:** OOP in C++; C++ Classes & Data
- **TryHackMe:** defensive security, offensive security, SIEM and SOC rooms
 
</details>
 
