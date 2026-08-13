# NIVI Hub

**Sean Evans** · Post Falls, ID  
Self-hosted multi-agent AI infrastructure.

NIVI Hub is the control plane for my other projects: civic-data collectors, trackers, and small-business tools. Agents are reachable from a Telegram bot and a Discord channel. The live stack stays private (hostnames, tokens, SSH, session state). This repo is the public architecture and operations write-up.

## What it does

- Runs multiple specialized agents against a shared project list instead of one unbounded chat session.
- Routes human requests from Telegram and Discord into the right agent.
- Keeps a written safety policy: no destructive git/db operations without sign-off, no inventing facts about public records, budget caps on paid model calls.
- Treats model failure as an operations event, not a surprise.

## How I evaluate agents

The job is not “prompt until it works.” It is catch the model when it is wrong before it can do damage.

Documented failure (2024–present, self-hosted): after a context-compression event, an agent lost track of its own SSH access and started acting on the wrong assumption. I:

1. Stopped the session.
2. Diagnosed it as a context/memory failure, not a host outage.
3. Corrected the agent’s standing instructions.
4. Handed the work to a new session with a written recovery note.

That is the same muscle an AI Solutions role needs: evaluate output for hallucination, isolate blast radius, recover, and write it down.

## Design rules

| Rule | Why |
|---|---|
| Collectors have **zero LLM dependency** | Courtwatch and similar scrapers must not invent case facts |
| Agents do not hold long-lived credentials in prompt context | Context compression will drop them; use a secrets store / explicit tool |
| Destructive ops need a human (or dual-agent) sign-off | `git reset --hard`, force-push, db wipes |
| Post-run audits are independent | A second check, not the same agent grading itself |
| Prefer scripted monitors over another model call | Logs first, LLM second |

## Related public work

- [Idaho Courtwatch](https://github.com/idahofidelity/courtwatch) — judge rating system (collector private)
- [Crime Clarity](https://github.com/idahofidelity/crime-clarity) — NIBRS pipeline with reconciliation checks
- [CDL incident tracker](https://github.com/idahofidelity/american-cdl-incident-tracker) — human-reviewed publish workflow
- [Failure Watch](https://github.com/idahofidelity/failure-watch) — industrial-incident tracker

Hiring managers: I can walk the live stack on a call. Email **therealduffmansean@gmail.com**.
