<div align="center">

# Daryllson Jumaoas

<em>"The price of reliability is the pursuit of the utmost simplicity."</em><br>Tony Hoare, 1980 Turing Award lecture

**I build backends that stay up, stay fast and don't book the same customer twice.**

Philippines (UTC+8) &nbsp;&bull;&nbsp; Open to remote or hybrid work

<a href="https://github.com/ReidoBoss/callguard"><img src=".assets/award.svg" alt="First place, FUTURE FORGE: The ALMA Hackathon, October 2026. Won with callguard, in a team of four."></a>

<a href="https://portfolio-ryle.vercel.app/"><img src=".assets/portfolio.svg" alt="Portfolio" height="52"></a>
<a href="https://www.linkedin.com/in/jamesjumaoas/"><img src=".assets/linkedin.svg" alt="LinkedIn" height="52"></a>
<a href="mailto:work.jumaoasjames@gmail.com"><img src=".assets/email.svg" alt="Email" height="52"></a>
<a href="https://github.com/buildsbydaryll"><img src=".assets/beehive.svg" alt="Daryll's Beehive" height="52"></a>

</div>

## Latest: a small Redis, built from scratch in Rust

<a href="https://github.com/buildsbydaryll/my-redis">
  <img src="https://raw.githubusercontent.com/buildsbydaryll/my-redis/main/.assets/demo.gif" alt="Animated diagram: the first read of a product goes through Redis to PostgreSQL, and the second is answered by Redis alone." width="100%">
</a>

I wrote both the server and the client to learn how Redis works inside, then put them in front of a remote PostgreSQL database. A repeated read dropped from **109 ms to 0.55 ms**.

Then I tried to break it. Too many connections shut the server down and a frozen server left the app waiting forever, so I added limits, timeouts and a way to split the data between servers. [See what each part does, and what happens without it](https://github.com/buildsbydaryll/my-redis#what-i-built-and-what-happens-without-it).

## Projects

<div align="center">

<a href="https://github.com/ReidoBoss/callguard"><img src=".assets/project-callguard.svg" alt="callguard: Vue, Gemma 4. The problem: Call centers check the quality of their calls, but the recordings are private. What I did: Worked on the product and front end in a team of four. It checks calls with an AI model on local hardware, so the recordings stay in the building."></a>
<a href="https://github.com/buildsbydaryll/reliability-labs"><img src=".assets/project-reliability-labs.svg" alt="reliability-labs: Python, FastAPI, PostgreSQL. The problem: A booking service retried after a timeout and booked the same slot twice. What I did: Reproduced it with a failing test, then fixed it so that a repeated request can&#x27;t book again. One command runs the whole lab."></a>
<a href="https://github.com/buildsbydaryll/server-hardening"><img src=".assets/project-server-hardening.svg" alt="server-hardening: Ansible, Linux. The problem: A fresh server on the internet needs locking down, without locking yourself out. What I did: Wrote one playbook that secures an Ubuntu or Debian server and a second that checks every change without touching anything."></a>
<a href="https://github.com/buildsbydaryll/case-studies"><img src=".assets/project-case-studies.svg" alt="case-studies: Django, Docker. The problem: A rate limit had to hold under parallel requests, and a deploy could open no new ports. What I did: Wrote up what went wrong in both, what I chose, how I tested it, and what I traded away."></a>

</div>

## What I work with

Each card links to one piece of work from that area.

<div align="center">

<a href="https://github.com/buildsbydaryll/case-studies/blob/main/rate-limit-under-concurrency.md"><img src=".assets/work-backend.svg" alt="Backend: Python, FastAPI, Django, Node.js, Rust. A contact form limit that holds when requests arrive in parallel. Read the case study."></a>
<a href="https://github.com/buildsbydaryll/my-redis"><img src=".assets/work-data.svg" alt="Data: PostgreSQL, Redis. Repeated reads cut from 109 ms to 0.55 ms with a Redis I wrote myself. See the project."></a>
<a href="https://github.com/buildsbydaryll/case-studies/blob/main/staging-with-no-open-ports.md"><img src=".assets/work-servers.svg" alt="Servers: Linux, Docker, Ansible, GitHub Actions. A staging server that deploys itself without opening a new port. Read the case study."></a>
<a href="https://github.com/ReidoBoss/callguard"><img src=".assets/work-frontend.svg" alt="Front end: TypeScript, React, Next.js, Vue. The app our team of four built to win the ALMA Hackathon 2026. See the project."></a>

</div>

## Get in touch

**Looking for a backend, platform or DevOps engineer?** Tell me what you're building, or what keeps breaking. I work from the Philippines (UTC+8), and I'm open to remote or hybrid roles.

<div align="center">

<a href="mailto:work.jumaoasjames@gmail.com"><img src=".assets/contact-mail.svg" alt="Email me at work.jumaoasjames@gmail.com."></a>
<a href="https://portfolio-ryle.vercel.app/#get-in-touch"><img src=".assets/contact-call.svg" alt="Book a free call. 30 minutes, on my portfolio."></a>
<a href="https://www.linkedin.com/in/jamesjumaoas/"><img src=".assets/contact-linkedin.svg" alt="LinkedIn. See my work history."></a>

</div>

<div align="center">

<img src="https://komarev.com/ghpvc/?username=22104323&label=Profile+views&color=4f5d75&style=flat-square" alt="Profile view count">

</div>
