# Attribution

This repository packages the McKinsey 7-step problem solving framework as a Claude Code skill. The MIT license (see `LICENSE`) applies to the packaging and integration choices in this repository. **The underlying intellectual framework belongs to its original authors.**

## Source material

The `/problem-solving` skill is 100% distilled from:

> **Charles Conn & Robert McLean, *Bulletproof Problem Solving: The One Skill That Changes Everything*** (Wiley, 2019).
>
> ISBN: 978-1119553021
> [Wiley](https://www.wiley.com/en-us/Bulletproof+Problem+Solving%3A+The+One+Skill+That+Changes+Everything-p-9781119553021) • [Amazon](https://www.amazon.com/Bulletproof-Problem-Solving-Skill-Everything/dp/1119553024)

The book is the first public, systematic description of the 7-step problem solving method used internally at McKinsey & Company for 50+ years. It contains 30 worked examples across business, personal, and public policy domains — none of which are reproduced in this repo. **If you find the framework useful, buy the book.** The worked examples are worth 10x the cover price.

## About the authors

**Charles Conn** is a former McKinsey partner and was CEO of the Rhodes Trust. He drafted the original internal McKinsey presentation on problem solving — "7 Easy Steps to Bulletproof Problem Solving" — in the 1980s when he and Rob McLean were young consultants in Toronto.

**Robert McLean AM** is a Director Emeritus of McKinsey & Company. He led McKinsey's Australian and New Zealand practice for eight years and served on the firm's global Director's Committee.

## What's original in this repo

- The packaging of the 7-step method into a portable Claude Code skill file
- The integration with AI agent workflows
- The observation that AI agents benefit from this framework more acutely than human-only teams (because they can produce plausible-but-hollow outputs at scale)
- The case study in `examples/` applying the method to a real B2B sales decision
- The CLAUDE.md default-language that makes the framework ambient across agent conversations

## If you publish derivatives

Please credit **Conn, McLean, and Wiley** explicitly — not just this repo. The frameworks you see here are their decades of distilled McKinsey practice. This repo is a formatter.

## Inspiration

- **Dominic Barton** (former Managing Director of McKinsey) wrote the foreword and championed the book
- **Barbara Minto** — developer of the Pyramid Principle referenced in Step 7
- **Barry Nalebuff** (Yale) and **Dan Lovallo** (University of Sydney) — game theory and behavioral decision-making, referenced throughout the book
- **Philip Tetlock** — *Superforecasting*, referenced in Steps 4-5
- **Jesse Vincent / [obra/superpowers](https://github.com/obra/superpowers)** — the Claude Code skills framework pattern that this repo follows

## Companion resource

For the full operating system (adds `/work-plan` and `/mochary-method` alongside `/problem-solving`): **[github.com/chefjefff/mckinsey-mochary](https://github.com/chefjefff/mckinsey-mochary)**.
