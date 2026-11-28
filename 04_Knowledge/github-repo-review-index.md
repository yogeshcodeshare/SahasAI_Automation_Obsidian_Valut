---
title: GitHub Repo Review Index (social media and content tools)
created: 2026-11-28
tags: [knowledge, github, tools, social-media, content-creation, review]
source: Claude Code session reviews 2026-11-15 to 2026-11-28 (READMEs, licences, code read without running; installs tested locally)
origin: ai
author: claude-code
maturity: supported
---

> Working copy: `Ai Automation/Social Media/research/github-repos-index.md`. Verdicts are for Yogesh's setup as of Nov 2026 (no GPU, Marathi-first, no scraping, Zernio as the only third-party publisher). Re-check a repo before installing it later; repos change.


One place to look up any repo Yogesh shared (Nov 2026). Search this file (Ctrl+F) for the repo name.

**Status key:**
- ✅ **Installed:** on this PC.
- 🔧 **Borrowed:** we copied ideas or parts into our own skills.
- ⏳ **Later:** useful once something else is in place.
- ❌ **Skipped:** not used.

**PC context:** Windows with Intel UHD graphics only. There's no NVIDIA GPU, so GPU-only models can't run here.

**Locations:**
- Global skills: `C:\Users\user\.claude\skills\`
- Project skills: `Ai Automation\.claude\skills\`
- More detail: `repo-review.md`, `avatar-and-lipsync-review.md`, `animation-and-sfx-tools.md` (same folder)

## Claude content skills
| Repo | Status | Verdict / where it lives |
|---|---|---|
| [Ootto-AI/claude-content-skills](https://github.com/Ootto-AI/claude-content-skills) | 🔧 | Good creative prompts. **Excluded:** `agent-reach` (forces itself on URLs, cookie scraping) and `comment-responder` (auto-DM) |
| [Ootto-AI/claude-virality-skill](https://github.com/Ootto-AI/claude-virality-skill) | 🔧 | Hook checklist → `social-instagram/references/upstream/ootto-virality.md` |
| [Ootto-AI/claude-instagram-autopilot](https://github.com/Ootto-AI/claude-instagram-autopilot) | ❌ | Only the Remotion template idea; its CI auto-posts with `--dangerously-skip-permissions` |
| [Ootto-AI/claude-scheduling-skills](https://github.com/Ootto-AI/claude-scheduling-skills) | ❌ | About meetings, not posts |
| [Blotato Claude skills](https://help.blotato.com/claude-skills/claude-skills) | 🔧 | Approval wording only ("a draft is not permission to publish"); no licence; paid service |

## Social media managers and publishing
| Repo | Status | Verdict |
|---|---|---|
| [zernio-dev/zernio-claude-plugin](https://github.com/zernio-dev/zernio-claude-plugin) | ⏳ | **Our publisher** (MIT, OAuth, hosted MCP). Yogesh installs it himself: `/plugin marketplace add …`, then `/mcp` sign-in |
| [gitroomhq/postiz-app](https://github.com/gitroomhq/postiz-app) · [docs](https://docs.postiz.com/general/introduction) · [postiz-agent](https://github.com/gitroomhq/postiz-agent) | ⏳ | Later self-hosted backend (AGPL). Needs your own Meta, Google and LinkedIn developer apps |
| [composiohq/composio](https://github.com/composiohq/composio) | ⏳ | Fallback publisher; Composio holds your tokens |
| [filnik/social-media-manager-AI](https://github.com/filnik/social-media-manager-AI) | 🔧 | Brand-folder layout → `Social Media/brand/` |
| [mehmetkirkoca/social-media-manager](https://github.com/mehmetkirkoca/social-media-manager) | ❌ | No Instagram or YouTube; heavy Docker stack |
| [cbsshekhawat18-lab/social-stats-social-media-manager](https://github.com/cbsshekhawat18-lab/social-stats-social-media-manager) | ❌ | Too new; watch as an Indian competitor |
| [langchain-ai/social-media-agent](https://github.com/langchain-ai/social-media-agent) | ❌ | X and LinkedIn only; FireCrawl scraping; posts outside Zernio |
| [krillinai/OpenCreator](https://github.com/krillinai/OpenCreator) | ❌ | Cloud APIs; downloads videos with platform cookies; duplicates our skills |

## Platform writing skills
| Repo | Status | Verdict |
|---|---|---|
| [Jakeschincariol/instagram-agent-skill](https://github.com/Jakeschincariol/instagram-agent-skill) | ✅🔧 | Forked into `social-instagram` (MIT); tools patched for Devanagari |
| [postzen-dev/instagram-agent-skill](https://github.com/postzen-dev/instagram-agent-skill) | 🔧 | Its `ig-publish` approval card → `social-publish` (retargeted to Zernio) |
| [Jakeschincariol/youtube-agent-skill](https://github.com/Jakeschincariol/youtube-agent-skill) | ✅🔧 | Forked into `social-youtube` |
| [Jakeschincariol/linkedin-agent-skill](https://github.com/Jakeschincariol/linkedin-agent-skill) | ⏳ | Base for `social-linkedin` later |
| [sergebulaev/linkedin-skills](https://github.com/sergebulaev/linkedin-skills) | ⏳🔧 | Approval card, unpublish and untrusted-content rule. Skip its Apify scraping and Publora funnel |
| [Jakeschincariol/x-agent-skill](https://github.com/Jakeschincariol/x-agent-skill) | ❌ | X not planned |
| [Jakeschincariol/master-skills](https://github.com/Jakeschincariol/master-skills) | 🔧 | `/edit` idea → `social-editor` |
| [Jakeschincariol/founder-skill](https://github.com/Jakeschincariol/founder-skill) | ⏳ | Maybe later, for testing Sahas AI offers |
| [Jakeschincariol/seed-skill](https://github.com/Jakeschincariol/seed-skill) · [whale-skill](https://github.com/Jakeschincariol/whale-skill) | ❌ | Off-topic; they send through the Gmail connector (Iksula account, forbidden) |

## Research
| Repo | Status | Verdict |
|---|---|---|
| [ScrapeCreators/social-media-research-skills](https://github.com/ScrapeCreators/social-media-research-skills) | ❌ | A paid platform-scraping API, which is banned |
| [LearningCircuit/local-deep-research](https://github.com/LearningCircuit/local-deep-research) | ❌ | Needs a 20B local model, too heavy for CPU; we have `deep-research` |
| [bradautomates/claude-video](https://github.com/bradautomates/claude-video) | ✅ | The `watch` skill, updated to v0.3.2 **local only** (Gemini off, Groq off) |

## Video, editing and animation
| Repo | Status | Verdict |
|---|---|---|
| [FFmpeg/FFmpeg](https://github.com/ffmpeg/ffmpeg) | ✅ | 8.1.2 installed; the core of `social-editor` |
| [openai/whisper](https://github.com/openai/whisper) | ❌ | Use faster-whisper instead (installed) |
| [yt-dlp/yt-dlp](https://github.com/yt-dlp/yt-dlp) | ✅ | Installed; for studying reference reels only, never for reusing content |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | ⏳ | HTML to MP4 text cards (Apache-2.0); install when needed |
| [Moh4696/cinematic-skill](https://github.com/Moh4696/cinematic-skill) | ✅ | `cinematic-film` skill + skia-python; narrated films drawn in code |
| [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) | ✅ | 99+ film styles skill; films you make are yours. Don't reuse its demo voices or the Clawd mascot |
| [Anil-matcha/AI-Youtube-Shorts-Generator](https://github.com/Anil-matcha/AI-Youtube-Shorts-Generator) | ❌ | Long-to-short clipping; sends video to MuAPI, OpenAI or Gemini |
| [GTAI-1/flow-mcp](https://github.com/GTAI-1/flow-mcp) | ❌ | Bot-drives Google Flow in Chrome (account risk, a week old, no licence). Yogesh said don't install |
| [GargantuaX/gemini-watermark-remover](https://github.com/GargantuaX/gemini-watermark-remover) | ❌ | Not installed: it removes the AI-content label (Google's terms, platform disclosure rules). Keep the logo and tick the platform AI label |

## AI avatar and lip-sync (all need a GPU)
| Repo | Status | Verdict |
|---|---|---|
| [meituan-longcat/LongCat-Video](https://github.com/meituan-longcat/LongCat-Video) · [HF demo](https://huggingface.co/spaces/meituan-longcat/LongCat-Video-Avatar-1.5-Demo) | ⏳ | Strongest open model (MIT) but needs datacenter GPUs; the demo uploads your face to Hugging Face |
| [heygen-com/skills](https://github.com/heygen-com/skills) | ⏳ | Wrappers for the paid HeyGen API; maybe for Hindi avatar videos |
| [Bhavyakruthi/Lip-Sync-](https://github.com/Bhavyakruthi/Lip-Sync-) | ❌ | No licence; non-commercial parts; Marathi falls back to robotic gTTS |
| [smtiitm/generate_Lipsync_videos](https://github.com/smtiitm/generate_Lipsync_videos) | ❌ | No real lip-sync; only speeds video up or down |
| [justdubit/just-dub-it](https://github.com/justdubit/just-dub-it) | ⏳ | Archived; moved to Lightricks LTX-2 LipDub; needs a large GPU |
| Found in research: bytedance/LatentSync, TMElyralab/MuseTalk | ⏳ | Best future route to Hindi lip-sync of real-face reels (rented GPU) |

## Audio: voice, sound effects, music
| Repo | Status | Verdict |
|---|---|---|
| [Leonxlnx/earshot](https://github.com/Leonxlnx/earshot) | ✅ | Code-made sound effects (MIT); skill + Python package; tested |
| [Clipwing/skills](https://github.com/Clipwing/skills) ([real-sfx](https://github.com/Clipwing/skills/tree/edbefcbc3474869e6cc1e8a7ca583b0efd0dab7e/skills/real-sfx)) | ❌ | No licence |
| [WordPress/openverse](https://github.com/wordpress/openverse) | ❌ | Doesn't verify media licences |
| [nazdridoy/kokoro-tts](https://github.com/nazdridoy/kokoro-tts) | ✅ | Local TTS; **English only** (Hindi rejected, no Marathi); models in `C:\Users\user\kokoro-tts-models\` |
| [ace-step/ACE-Step-1.5](https://github.com/ace-step/ACE-Step-1.5) | ❌ | Music generation; about 10 GB, very slow on CPU, copyright-similarity risk |
| [souzatharsis/podcastfy](https://github.com/souzatharsis/podcastfy) | ❌ | Podcast format; cloud TTS and LLM |

## Images
| Repo | Status | Verdict |
|---|---|---|
| [black-forest-labs/flux2](https://github.com/black-forest-labs/flux2) | ❌ | Needs a GPU; Devanagari text in images is unreliable; only klein 4B is licensed for commercial use |

## Also found in research (not shared by Yogesh)
remotion-dev skills (an alternative to HyperFrames) · AI4Bharat Vistaar / IndicWhisper (free Marathi speech-to-text, to test) · Sarvam Saaras / Bulbul (paid Marathi speech-to-text and TTS) · Indic Parler-TTS / IndicF5.

Related: [[sahas-social-media-manager]], [[on-demand-skill-installation-policy]], [[agent-reach-opencli-on-demand-policy]].
