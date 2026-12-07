### Hi, I'm Saba 👋

Engineer at [Altinity](https://altinity.com), based in Spain.

---

### Building now

**[solo-crew](https://github.com/Elmo33/solo-crew)** · *early, open source*

Running Audio Twin alone meant being engineer, support, marketing and legal at once, with the context scattered everywhere and re-explained to AI in every new chat. solo-crew fixes that: a team of AI specialists that share one company memory, kept as plain markdown files you own.

- Specialists consult each other and hand off work, so a marketing question can pull in legal without you repeating yourself
- They can work in your code, GitHub, Neon and Vercel, behind a security gate: anything that changes something needs your approval
- Runs locally; the same memory works inside Claude Code

---

### Things I've built

**[Audio Twin](https://github.com/Elmo33/audio-twin)** · *December 2026 · [live](https://www.audiotwinapp.com), in maintenance mode*

Spotify Wrapped 2026 matched people with an anonymous "Audio Twin" but gave them no way to reach each other. Audio Twin let twins find one another: each person entered what their card showed, and a matching engine paired them up.

**Live less than two hours after Wrapped dropped.** Spotify released Wrapped on 2 December; Audio Twin was deployed that same afternoon, then shipped 350+ commits in six days while it scaled.

**450,000+ people in 148 countries** made a card in the first six days, and **386 twin pairs** confirmed they'd found each other.

- Matching engine comparing every card on music overlap, age, star sign and join date, with a PostGIS distance filter
- Privacy-first: no accounts or passwords, and a versioned privacy policy where each card keeps the terms it was made under, with nothing used beyond what those terms allow
- Built with [Claude](https://claude.ai), which wrote most of the code. I designed the product, directed and reviewed the work, set [rules for the AI agents](https://github.com/Elmo33/audio-twin/blob/main/AGENTS.md) so no change could mishandle people's data, and ran it in production, with help from [four contributors](https://github.com/Elmo33/audio-twin#contributors)

<sub>Next.js 16 · Postgres + PostGIS · Vercel + Neon</sub>

<img src="https://raw.githubusercontent.com/Elmo33/audio-twin/main/docs/home.png" width="180" alt="Audio Twin home page"> <img src="https://raw.githubusercontent.com/Elmo33/audio-twin/main/docs/match.png" width="180" alt="Audio Twin match page">

**[AWS-Cleanup](https://github.com/Elmo33/AWS-Cleanup)**: finds and cleans up every resource tied to an AWS VPC or EC2 instance.

---

**Tools I use:** TypeScript · Python · Next.js · PostgreSQL · AWS

Thanks to everyone who [sponsored](https://github.com/sponsors/Elmo33) my work ❤️
