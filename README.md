<div align="center">

# Daryllson Jumaoas

**I build backends, harden the servers they run on, and test what happens when things break.**

Philippines (UTC+8) &nbsp;&bull;&nbsp; Open to remote or hybrid work

<a href="https://portfolio-ryle.vercel.app/"><picture><source media="(prefers-color-scheme: dark)" srcset=".assets/portfolio-dark.svg"><img src=".assets/portfolio-light.svg" alt="Portfolio" height="52"></picture></a>
<a href="https://www.linkedin.com/in/jamesjumaoas/"><picture><source media="(prefers-color-scheme: dark)" srcset=".assets/linkedin-dark.svg"><img src=".assets/linkedin-light.svg" alt="LinkedIn" height="52"></picture></a>
<a href="mailto:work.jumaoasjames@gmail.com"><picture><source media="(prefers-color-scheme: dark)" srcset=".assets/email-dark.svg"><img src=".assets/email-light.svg" alt="Email" height="52"></picture></a>
<a href="https://github.com/buildsbydaryll"><picture><source media="(prefers-color-scheme: dark)" srcset=".assets/beehive-dark.svg"><img src=".assets/beehive-light.svg" alt="Daryll's Beehive" height="52"></picture></a>

<img src="https://komarev.com/ghpvc/?username=22104323&label=Profile+views&color=4f5d75&style=flat-square" alt="Profile view count">

</div>

## Latest: a small Redis, built from scratch in Rust

<a href="https://github.com/buildsbydaryll/my-redis">
  <img src="https://raw.githubusercontent.com/buildsbydaryll/my-redis/main/.assets/demo.gif" alt="Animated diagram: the first read of a product goes through Redis to PostgreSQL, and the second is answered by Redis alone." width="100%">
</a>

I wrote both the server and the client to learn how Redis works inside, then put them in front of a remote PostgreSQL database. A repeated read dropped from **109 ms to 0.55 ms**.

Then I tried to break it. Too many connections shut the server down and a frozen server left the app waiting forever, so I added limits, timeouts and a way to split the data between servers. [See what each part does, and what happens without it](https://github.com/buildsbydaryll/my-redis#what-i-built-and-what-happens-without-it).

## Projects

| Project | The problem | What I did |
|---|---|---|
| [**callguard**](https://github.com/ReidoBoss/callguard)<br>Vue, Gemma 4 | Call centers check the quality of their calls, but the recordings are private. | Worked on the product and front end in a team of four. It checks calls with an AI model on local hardware, so the recordings stay in the building. **First place at the ALMA Hackathon 2026.** |
| [**reliability-labs**](https://github.com/buildsbydaryll/reliability-labs)<br>Python, FastAPI, PostgreSQL | A booking service retried after a timeout and booked the same slot twice. | Reproduced it with a failing test, then fixed it so that a repeated request can't book again. One command runs the whole lab. |
| [**server-hardening**](https://github.com/buildsbydaryll/server-hardening)<br>Ansible, Linux | A fresh server on the internet needs locking down, without locking yourself out. | Wrote one playbook that secures an Ubuntu or Debian server and a second that checks every change without touching anything. |
| [**case-studies**](https://github.com/buildsbydaryll/case-studies)<br>Django, Docker | Two problems from client work: a rate limit that had to hold under parallel requests, and a deploy with no new open ports. | Wrote up what went wrong, what I chose, how I tested it, and what I traded away. |

## What I work with

Each card links to one piece of work from that area.

<div align="center">

<a href="https://github.com/buildsbydaryll/case-studies/blob/main/rate-limit-under-concurrency.md"><picture><source media="(prefers-color-scheme: dark)" srcset=".assets/work-backend-dark.svg"><img src=".assets/work-backend-light.svg" alt="Backend: Python, FastAPI, Django, Node.js, Rust. A contact form limit that holds when requests arrive in parallel. Read the case study."></picture></a>
<a href="https://github.com/buildsbydaryll/my-redis"><picture><source media="(prefers-color-scheme: dark)" srcset=".assets/work-data-dark.svg"><img src=".assets/work-data-light.svg" alt="Data: PostgreSQL, Redis. Repeated reads cut from 109 ms to 0.55 ms with a Redis I wrote myself. See the project."></picture></a>
<a href="https://github.com/buildsbydaryll/case-studies/blob/main/staging-with-no-open-ports.md"><picture><source media="(prefers-color-scheme: dark)" srcset=".assets/work-servers-dark.svg"><img src=".assets/work-servers-light.svg" alt="Servers: Linux, Docker, Ansible, GitHub Actions. A staging server that deploys itself without opening a new port. Read the case study."></picture></a>
<a href="https://github.com/ReidoBoss/callguard"><picture><source media="(prefers-color-scheme: dark)" srcset=".assets/work-frontend-dark.svg"><img src=".assets/work-frontend-light.svg" alt="Front end: TypeScript, React, Next.js, Vue. The app our team of four built to win the ALMA Hackathon 2026. See the project."></picture></a>

</div>

## Get in touch

**Looking for a backend, platform or DevOps engineer?** Tell me what you're building, or what keeps breaking. I work from the Philippines (UTC+8), and I'm open to remote or hybrid roles.

<div align="center">

<a href="mailto:work.jumaoasjames@gmail.com"><picture><source media="(prefers-color-scheme: dark)" srcset=".assets/contact-mail-dark.svg"><img src=".assets/contact-mail-light.svg" alt="Email me. Write to me directly."></picture></a>
<a href="https://portfolio-ryle.vercel.app/#get-in-touch"><picture><source media="(prefers-color-scheme: dark)" srcset=".assets/contact-call-dark.svg"><img src=".assets/contact-call-light.svg" alt="Book a free call. 30 minutes, on my portfolio."></picture></a>
<a href="https://www.linkedin.com/in/jamesjumaoas/"><picture><source media="(prefers-color-scheme: dark)" srcset=".assets/contact-linkedin-dark.svg"><img src=".assets/contact-linkedin-light.svg" alt="LinkedIn. See my work history."></picture></a>

</div>

My email address is [work.jumaoasjames@gmail.com](mailto:work.jumaoasjames@gmail.com).
