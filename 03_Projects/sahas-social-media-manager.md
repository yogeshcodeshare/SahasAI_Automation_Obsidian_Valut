---
title: Sahas Social Media Manager (Claude skills system)
created: 2026-11-19
tags: [project, social-media, personal-brand, claude-skills, zernio]
source: Claude Code sessions 2026-11-15 to 2026-11-19 (repo research, reference-reel analysis, build)
origin: ai
author: claude-code
maturity: emerging
---

# Sahas Social Media Manager

A Claude Code "social media manager" for Yogesh's personal brand. It is built and has passed local tests, but **nothing has been published through it yet**.

## What exists (built 2026-11-19)
- **Skills** in `Ai Automation/.claude/skills/`:
  - `sahas-social-manager` (orchestrator)
  - `social-research`, `social-competitor`
  - `social-instagram`, `social-youtube`
  - `social-editor`, `social-publish`, `social-analytics`
- **Workspace** `Ai Automation/Social Media/`:
  - brand files (voice, pillars, guardrails, channel registry with no credentials)
  - `tracker.md`, `memory/winning-hooks.md`, weekly plans and reports
  - research, including a repo review and an analysis of two reference reels
  - drafts, media in and out, a publish log
  - a beginner how-to guide and a style guide
  - `PLAN.md`, which holds every resource link
- **Upstream code:**
  - Instagram and YouTube writing skills are forked from Jake Schincariol's MIT packs. Their local tools were patched to read Devanagari and to treat तुम्ही / तुमचा as speaking to the viewer.
  - The publish approval card is adapted from PostZen's `ig-publish`.

## Decisions (Yogesh, Nov 2026)
- **Accounts:** personal Instagram `@yogeshmohite.ai` (to create, as a Creator account) and YouTube `@yogeshmohiteai` first. `@sahas_ai_automation` stays the agency account.
- **Publisher:** Zernio (free for 2 accounts) is approved as the only third-party destination, on 2026-11-15. Postiz self-hosted on the VPS comes later. GoHighLevel is optional, for the DEMO comment-to-DM funnel.
- **Hard rule:** draft first. Claude publishes only after Yogesh replies "approved" to the exact card showing account, media, caption and time in IST.
- **v1 scope** also covers a researcher, competitor ideas (from shared reels and public pages only, no scraping), analytics with a weekly report, and a winning-hooks memory with a tracker.
- **Face:** Yogesh's real face for the main reels. An AI avatar may come later, for extras only.
- **Cadence:** 3 reels plus 1–2 carousels a week.

## Learned
- Instagram publishing through any API needs a **Creator or Business** account.
- Self-hosting Postiz means registering your own Meta, Google and LinkedIn developer apps. Meta's review takes weeks.
- Plain Whisper is weak on Marathi. Build captions from the known script and use Whisper only for timing (`social-editor/tools/make_captions.py`, tested).
- **Reference reels** ("6 AI employees" and "35 agents"):
  - Both are agency lead-gen ads.
  - "35 agents" really means about 35 sub-tasks spread over 5 agents.
  - Their structure matches ours.
- **Excluded from third-party repos:**
  - Ootto's `agent-reach`: forces itself on every URL, installs from a remote doc, scrapes with login cookies.
  - Ootto's `comment-responder`: auto-DMs people with no review.
  - The autopilot's `AUTO_POST` / `--dangerously-skip-permissions`.
  - `seed-skill` and `whale-skill`: they send through the Gmail connector.

## Pending
- Create the Instagram account.
- Make the Gmail primary owner of the YouTube channel.
- Install the Zernio plugin and complete the OAuth sign-in.
- Send a first test post.
- Measure Yogesh's spoken Marathi speed (words per minute).
- Write down the banned audience phrases.
- HyperFrames is not installed yet.

Related: [[personal-brand-content-plan]], [[sahas-ai-social-channel-status]], [[sahas-ai-reel-production-plan]], [[sahas-content-language-conventions]].

## Update 2026-11-28 — tools added and reviewed
- Installed (global skills): `watch` v0.3.2 local-only, `cinematic-film`, `lemo-opuscar` (code-drawn animated films, for a future animated channel), `earshot` (code SFX), `kokoro-tts` (English-only local voice).
- Google Flow avatar approved: clean-shaven look, attach "Me" avatar from the asset menu; template in `Social Media/brand/avatar.md`. AI clips stay labelled — Gemini watermark removal declined.
- Weekly AI-news feeds (16 public RSS sources) wired into `social-research` (`Social Media/research/sources.md`).
- Full repo verdicts: [[github-repo-review-index]].
