# Hi, I'm Saba 👋

I'm a QA automation engineer at [Altinity](https://altinity.com), based in Spain. I built [Audio Twin](https://www.audiotwinapp.com), where **386 pairs** confirmed they'd found their Spotify Wrapped twin in the first six days. Running it is what got me working on solo-crew.

## Building now

**[solo-crew](https://github.com/Elmo33/solo-crew)** · early, open source

When I ran Audio Twin, I'd go from a support ticket to a marketing question and spend half the next AI chat explaining decisions I'd already made. With solo-crew, AI specialists share that context through plain Markdown files I own. It runs locally, and I can use the same files in Claude Code.

If a marketing question depends on a privacy decision, the marketing specialist can bring in the legal specialist. The specialists can also work with my code, GitHub, Neon and Vercel. Any action that changes something needs my approval.

## Things I've built

### [Audio Twin](https://github.com/Elmo33/audio-twin)

Spotify Wrapped 2026 gave people an anonymous Audio Twin and no way to say hi. I launched Audio Twin **less than two hours after Wrapped dropped**. In the first six days, **450,000+ people across 148 countries** made a card.

- **Matching.** People entered the details on their Wrapped cards. The matching engine compared music overlap, age, star sign and Spotify join date, then used PostGIS to filter by distance.
- **Privacy.** People could make a card without an account or password. Each card kept the version of the privacy policy its owner agreed to, so later policy changes didn't expand how I could use their data.
- **How I built it.** [Claude](https://claude.ai) wrote most of the code. I designed the product, directed and reviewed the work, documented the [privacy rules for AI agents](https://github.com/Elmo33/audio-twin/blob/main/AGENTS.md), and ran it in production with help from [four contributors](https://github.com/Elmo33/audio-twin#contributors).

<img src="https://raw.githubusercontent.com/Elmo33/audio-twin/main/docs/home.png" width="180" alt="Audio Twin home page"> <img src="https://raw.githubusercontent.com/Elmo33/audio-twin/main/docs/match.png" width="180" alt="Audio Twin match page">

Next.js 16 · PostgreSQL + PostGIS · Vercel + Neon  
[Live site](https://www.audiotwinapp.com) · In maintenance mode

### [AWS-Cleanup](https://github.com/Elmo33/AWS-Cleanup)

A Python tool that finds and cleans up AWS resources tied to a VPC or EC2 instance.

---

**Tools I use** · TypeScript · Python · Next.js · PostgreSQL · AWS

Thanks to everyone who [sponsored my work](https://github.com/sponsors/Elmo33) ❤️
