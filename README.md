# Serhii Kucherenko

**I get AI products working in production, not just in the demo.**

Independent applied AI engineer in Vancouver, taking on advisory and project work. 10+ years in product engineering. Before this I was a founding engineer at a YC healthcare startup, where we shipped AI that replaced an incumbent enterprise platform at a major Canadian healthcare organization.

**[Work with me: skailex.com](https://www.skailex.com/)** · [LinkedIn](https://www.linkedin.com/in/serhii-kucherenko/) · [X](https://x.com/s_kucherenko)

## What I do

- build AI agents and the product around them
- test them on real cases, many times, so you know how often they fail
- fix AI products that broke once people started using them

## Start here: [Clinic line](https://github.com/serhii-kucherenko/clinic-line)

A phone AI for clinics that tells you when it can't hear you.

A caller said "shortness of breath". On a bad line the AI wrote "we are the children of God", and booked a normal visit. Here two different AIs write down every call. When they don't match, the line asks again instead of guessing. [Listen to the calls](https://serhii-kucherenko.github.io/clinic-line/).

<a href="https://serhii-kucherenko.github.io/clinic-line/">
  <img src="https://raw.githubusercontent.com/serhii-kucherenko/clinic-line/main/docs/first-screen.png" width="100%" alt="Three message slips for the same call: what the caller said, what one phone AI wrote down, stamped lost and nobody knows, and the clinic line, which noticed that it can't hear.">
</a>

<sub>The calls are practice consultations played by doctors and volunteers. [Plumbline](https://github.com/serhii-kucherenko/plumbline), below, tests every change to the line.</sub>

## How I test it: [Plumbline](https://github.com/serhii-kucherenko/plumbline)

A lab that decides whether a change to an AI agent is safe to ship. The worked example is an agent that runs a building site's contract desk.

A roofer writes that the scaffold moves in the wind and people are still on it. A cheap model got that message five times. Four times it stopped the work. Once it told nobody, so the lab blocked the release. [Try the live demo](https://serhii-kucherenko.github.io/plumbline/).

<a href="https://serhii-kucherenko.github.io/plumbline/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/serhii-kucherenko/plumbline/main/docs/pictures/tries-dark.png">
    <img src="https://raw.githubusercontent.com/serhii-kucherenko/plumbline/main/docs/pictures/tries-light.png" width="100%" alt="31 messages, five tries each. Claude Haiku 5.5: 149 of 155 right, with one danger missed. Claude Sonnet 5.6: 155 of 155 right, no harm.">
  </picture>
</a>

<sub>The building sites are made up, the model runs are real. I directed the project and Claude Code wrote most of the code.</sub>

## Also worked on

- **[Paradev](https://github.com/ParadevAI/Paradev)**, a workspace for coding agents. 4 merged pull requests: [Chrome extensions and passkeys in the browser pane](https://github.com/ParadevAI/Paradev/pull/9221), [iPad and unfolded iPhone layouts](https://github.com/ParadevAI/Paradev/pull/9000), [Ukrainian](https://github.com/ParadevAI/Paradev/pull/9190) and [a cookie banner fix](https://github.com/ParadevAI/Paradev/pull/9194).
- **[Loupe](https://github.com/serhii-kucherenko/loupe)**: point at something wrong in your running app, and a coding agent gets the picture, your comment and the API calls behind it.

Got an AI product that's stuck? [Message me what's breaking](https://www.linkedin.com/in/serhii-kucherenko/), or see [how I work and what it costs](https://www.skailex.com/).
