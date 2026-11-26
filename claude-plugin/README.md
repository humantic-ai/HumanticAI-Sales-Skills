# Humantic AI plugin for Claude

Buyer intelligence for sellers, inside Claude. This plugin connects Claude to Humantic AI and adds seven sales skills that use it.

- **Account Research Agent:** research a target account: priorities, stakeholders and buying roles, tech stack, hiring, discovery questions and next best actions.
- **People Research Agent:** understand how a buyer communicates, decides and what motivates them, from a LinkedIn URL, work email, or name and company.
- **Buyer Signals:** see what changed at your accounts and with your buyers, each with a suggested action.
- **HumanMail Agent:** write first emails, rewrites, replies and follow-ups matched to the person reading them.

Skills: buyer read, meeting prep, pursuit plan, prospecting, sales email, buying committee and expansion play.

You need a Humantic AI account. Claude asks you to sign in the first time a skill uses Humantic AI.

## What this plugin runs and sends

- **One remote MCP server:** `https://mcp.humantic.ai/mcp`, run by Humantic AI, Inc. and declared in `.mcp.json`. Sign-in is OAuth 2.0; the plugin stores no credentials.
- **What Claude sends to it:** only what a request needs, such as a company name or domain, a LinkedIn URL, a work email, a person's name and company, notes you ask Claude to add to a profile, or an email draft you ask Claude to rewrite.
- **What it doesn't do:** it runs no local code, hooks or scripts, reads no files on your computer, and sends nothing anywhere else. It never sends email; it only drafts.
- **Where data lives:** profiles, reports and drafts are stored in your Humantic AI workspace. Humantic AI builds them from publicly available professional and company information. Anyone can opt out at https://humantic.ai/optout.
- Privacy policy: https://humantic.ai/privacy · Terms: https://humantic.ai/tos · Support: help@humantic.ai

This folder is generated from the repository's `skills/` folder by `scripts/build-packages.py`. Edit the skills there, not here.
