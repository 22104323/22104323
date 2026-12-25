<div align="center">

# Daryllson Jumaoas

**I build backends, harden the servers they run on, and test what happens when things break.**

Philippines (UTC+8) &nbsp;&bull;&nbsp; Open to remote or hybrid work

[![Portfolio][portfolio-shield]][portfolio-url]
[![Email][email-shield]][email-url]
[![Daryll's Beehive][beehive-shield]][beehive-url]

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

| Area | Tools |
|---|---|
| **Backend** | Python, FastAPI, Django, Node.js, Rust |
| **Data** | PostgreSQL, Redis |
| **Servers** | Linux, Docker, Ansible, GitHub Actions |
| **Front end** | TypeScript, React, Next.js, Vue |

## Get in touch

I'm looking for backend, platform and DevOps work. Write to me at [work.jumaoasjames@gmail.com](mailto:work.jumaoasjames@gmail.com).

[portfolio-shield]: https://img.shields.io/badge/Portfolio-2d3142?style=for-the-badge
[portfolio-url]: https://portfolio-ryle.vercel.app/
[email-shield]: https://img.shields.io/badge/Email-4f5d75?style=for-the-badge
[email-url]: mailto:work.jumaoasjames@gmail.com
[beehive-shield]: https://img.shields.io/badge/Daryll's_Beehive-bf4520?style=for-the-badge
[beehive-url]: https://github.com/buildsbydaryll
