# OpenClaw LinkedIn Agent

A collection of OpenClaw skills and agents for automating LinkedIn candidate sourcing.

## Skills

### `linkedin-sourcing-skill`
Automates LinkedIn candidate sourcing using a headless browser via the `agent-browser-clawdbot` skill. Detects login state automatically — switches to visible mode only when login or CAPTCHA verification is needed, then returns to headless for all browsing.

**Capabilities:**
- Search for candidates by role, skill, and location
- Extract profile data (name, title, location, company, skills)
- Run Google X-ray searches to discover LinkedIn profiles
- Handle login and CAPTCHA checkpoints with user hand-off

## Agents

### `linkedin-openclaw-agent`
Agent definition for the LinkedIn sourcing workflow.

## Platform

Built for [OpenClaw](https://clawhub.ai) — the agent skill platform.
