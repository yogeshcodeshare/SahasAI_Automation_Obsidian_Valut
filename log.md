# Operation Log

Append-only record of every ingest, query-filed-back, and lint pass against this vault.
**Never edit or delete past entries — only append.**

Why it exists: five different tools write here (Claude Code, Codex, Hermes, Claude.ai, ChatGPT).
This log is the shared audit trail that lets any of them see what already happened, avoid
re-ingesting the same source, and answer "when did we learn this?".

## Entry format

Start every entry with this exact prefix so the log stays greppable with plain tools:

```
## [YYYY-MM-DD] <op> | <Title>
```

Where `<op>` is one of `ingest`, `query`, `lint`. Follow with 1–3 lines: what was processed,
which notes were created/updated, and the agent that did it.

Recent entries:

```bash
grep "^## \[" log.md | tail -10
```

---

## [2026-08-02] setup | Vault initialized
Structure, protocol files, and sync configured. No knowledge content ingested yet.
Agent: claude-code

## [2026-09-28] ingest | n8n Sahas AI production deployment

Created [[n8n-sahas-ai-production-deployment]] from Yogesh's Dokploy and n8n deployment session. The note records the reachable `https://n8n.sahasai.in` instance, owner-login confirmation, PostgreSQL 17 active volume, retained PostgreSQL 16 rollback volume, deferred automatic backups/2FA, workflow-folder limitation, and observed task-runner/shell warnings. Linked it from [[MOC]] and [[03_Projects/_index]]. No encryption key, database password, or other secret was recorded. GitHub pull/push is currently blocked because the local network cannot reach GitHub.
Agent: codex

## [2026-09-28] ingest | Renault India Telegram support assistant

Created [[renault-telegram-assistant]] with the user-approved language, respectful-address, plain-text Telegram formatting, concise response, Renault-only scope, and vehicle-safety rules. Recorded prior workflow architecture and state as historical observations only; live configuration and end-to-end prompt behavior remain unverified. Linked the note from [[MOC]] and [[03_Projects/_index]]. No credentials, tokens, or personal contact details stored. Agent: codex.

## [2026-09-28] ingest | Sahas AI GHL location and LC Email DNS setup

Created [[ghl-sahas-ai-location-email-setup]] from the current chat and Yogesh's GHL/BigRock screenshots. The note records the provider-managed location boundary, the public/legal identity boundary, the existing Zoho root-domain records, the safer `mg.sahasai.in` sending-subdomain decision, the five generated record shapes, and the fact that final GHL verification and end-to-end delivery remain unconfirmed. Full DKIM/SPF values and all credentials were excluded. GitHub pull was unavailable through the current network; unrelated existing vault changes were preserved.
Agent: codex

## [2026-08-02] ingest | Full agency knowledge base
Ingested the Sahas AI knowledge base from the Claude planning chats: 6 agency notes (01_Agency), 4 Manovedh client notes (02_Clients/manovedh), 3 GMB Sarathi project companions (03_Projects), 6 knowledge/research notes (04_Knowledge). MOC + all _index.md updated. 19 notes total; no duplicates of the existing 5 pattern notes.
Agent: claude-code

## [2026-08-04] setup | Phase 0 conventions + MCP rule
Added maturity: front-matter, decision-record template, reweave operation, lint mechanical/substantive split, multi-agent transaction discipline, and MCP usage rule. CLAUDE.md + AGENTS.md updated.
Agent: claude-code


## [2026-08-04] setup | MCP tool guardrails
Named the specific Obsidian MCP tools agents may and may not call (no vault_delete, no command_execute; prefer git for writes). CLAUDE.md + AGENTS.md updated. Codex and Claude Code both verified connected.
Agent: claude-code

## [2026-08-05] ingest | Website, WhatsApp onboarding, and current brand boundaries
Processed the local Sahas Website project documents and founder design direction. Created website, WhatsApp onboarding, and logo-direction notes; corrected the AI-written brand note to distinguish the chosen public brand from unverified registration status.
Agent: codex

## [2026-09-28] ingest | Car dealership WhatsApp and n8n automation research

Created [[car-dealership-whatsapp-n8n-automation]] from the Work 1 dealership research. Recorded the recommended inbound-enquiry to CRM ownership to test-drive pilot, n8n orchestration boundaries, official WhatsApp/provider and human-handoff safeguards, source limitations, and discovery questions. Linked the note from [[MOC]] and [[04_Knowledge/_index]]. The earlier GHL account setup plan remained deferred; no secrets or client personal contact details were stored. GitHub pull was unavailable through the local network; pre-existing vault changes were preserved.
Agent: codex

## [2026-08-05] ingest | Sahas AI website production deployment
Added the verified public website, legal-name display, Dokploy, domain, firewall, and stale-checkout record as [[sahas-ai-website-production]]. Updated MOC.md and 03_Projects/_index.md.
Agent: codex

## [2026-08-05] ingest | Website record reconciliation
Reconciled the architecture and brand-boundary notes with the production deployment record: the public site is live, but the formal legal/trade-name status is still tracked separately.
Agent: codex


## [2026-08-05] ingest | WhatsApp automation SOP, CRM model, forms and templates
Ingested 12 new notes + 5 append-sections drafted in Claude Desktop (which has no vault write access). New: whatsapp-lead-sop-8-stage, crm-and-field-model, lead-stages-pipeline, agency-automation-plan, whatsapp-message-templates-mr-hi-en, agency-intake-form, coaching-intake-form, client-onboarding-brief (01_Agency); whatsapp-api-pricing-model-india, sop-agent-7-step-method, training-lesson-3-sop-crm-logic (04_Knowledge); whatsapp-automation-deliverables (03_Projects). Appended to sahas-ai-overview, pricing-ladder, ai-tools-stack-3-layer, coaching-class-vertical-playbook, whatsapp-automation-vendors. Desktop's overlap map was stale (built before codex added whatsapp-api-onboarding); the Veblika append was trimmed to capacity/building-blocks and cross-linked instead of restating onboarding status. The pricing-ladder append was trimmed to avoid duplicating the existing price table. All notes maturity: supported except whatsapp-automation-deliverables (established, per founder). ai-tools-stack-3-layer promotion still pending founder confirmation. MOC.md and three _index.md updated.
Agent: claude-code

## [2026-08-05] lint | Backfill maturity across all pre-schema notes
Added the maturity: field to 24 notes written before the field existed (2026-08-04). Founder approved: established for gst-legal-structure, bizautomation-reseller-deal, manovedh-profile, gmb-sarathi-build-status, gmb-sarathi-tech-setup, gmb-sarathi-uat-fix-list. emerging for pricing-ladder (its own text says validate on first 3 sales calls), manovedh-review-hesitancy, manovedh-free-month-plan, grexa-competitor-intel, coaching-class-vertical-playbook. Remainder supported. gmb-sarathi and the 5 GMB build-pattern notes defaulted to supported pending founder review - not self-promoted. Welcome.md and PROTOCOL.md left alone (not knowledge notes). Verified the earlier 19-note ingest (commit 912252d) landed complete: all on disk, tracked, indexed in MOC and folder indexes.
Agent: claude-code

## [2026-08-05] lint | Full vault pass
Audited all 41 knowledge notes. Clean: every note listed in MOC.md, zero broken wikilinks, zero front-matter gaps, maturity present everywhere. Fixed 2 orphans by adding inbound links - gmb-sarathi now lists its three companion records, and whatsapp-lead-sop-8-stage links the shipped deliverables note. Verified commits 2576c84 (brand/website/WhatsApp onboarding, ChatGPT) and dca2b49 (website production record, Codex) both landed complete. Flagged for founder: the ChatGPT "Plan Sahas AI website build" session only READ the vault and wrote nothing, so its planning content is not captured.
Agent: claude-code

## [2026-08-05] ingest | Website visual addendum and self-hosting decision
Appended the approved visual/interaction direction to [[sahas-ai-website]] and the Hostinger KVM2 + Dokploy website/n8n decision record, including the rejected Vercel alternative, dependencies, review triggers, and planned Dokploy/n8n subdomains. No MOC or folder-index entries were added because both target notes were already indexed. Confirmed the GMB Sarathi VPS-vs-Vercel flag is a separate application decision and was not changed. Both addenda remain maturity: supported.
Agent: codex

## [2026-08-05] ingest | Business-plan sequence and current operating state
Created [[agency-go-to-market-sequence]] and appended current operating state to [[sahas-ai-overview]] plus the explicit 5–8-client reseller review trigger to [[bizautomation-reseller-deal]]. Pricing and existing offer/vertical/SOP notes were intentionally left unchanged.
Agent: chatgpt

## [2026-08-05] ingest | Website legal boundary and hosting decision
Appended explicit Udyam-versus-formal-record evidence boundaries to the brand, GST, and website notes; moved the Hostinger KVM2 + Dokploy decision into [[decision-hostinger-kvm2-dokploy-website-n8n]]; and replaced the duplicated deployment addendum with a pointer. Updated MOC.md and 03_Projects/_index.md.
Agent: codex

## [2026-08-05] lint | Remove PAN number; add explicit never-store list
Founder-approved redaction: removed the PAN value from gst-legal-structure.md (GSTIN retained). Added a concrete "never store" list to CLAUDE.md and AGENTS.md covering PAN, Aadhaar, bank/UPI, credentials, and client personal contact details, so no future agent re-adds them. Note: git history still contains the PAN in earlier commits - scrubbing it fully would require a history rewrite that breaks other clones; the repo is private, so redaction going forward is the proportionate fix. STILL OUTSTANDING: manovedh-profile.md holds a client's personal phone and personal email, not yet removed.
Agent: claude-code

## [2026-08-05] lint | Remove client personal contact details
Founder-approved: removed Dr Sachin Patil's personal phone and personal email from manovedh-profile.md, replaced with a pointer to the CRM. The note keeps all business context (clinic, treatments, GBP data, acquisition story, testimonial). Vault PII scan is now clean apart from Veblika's publicly listed business support line, which is fine. As with the PAN, earlier git commits still contain these values; the repo is private and a history rewrite would break other clones.
Agent: claude-code

## [2026-08-06] ingest | GMB Sarathi Day-7 UAT fixes shipped; three notes refreshed
Appended to [[gmb-sarathi-uat-fix-list]] (UAT-1..8 all resolved, one-line fix each), [[gmb-sarathi-build-status]] (demo-audit mode, seed-wide snapshot backfill, and GET /api/spend/ledger now shipped; 317 tests, main @ 9e8c891; added a "revisit after each merged sprint or when a Flag is decided" review trigger), and [[gmb-sarathi-tech-setup]] (added migration 20260718000001_business_place_id_unique). Set updated: 2026-08-06 on all three; maturity stays established — the work is verifiable on main @ 9e8c891. No MOC or _index changes because all three notes were already indexed. Flags A and B remain open, so no decision note was created.
Agent: claude-code

## [2026-08-06] ingest | GHL deferral decision record (first inbox handoff)
Processed 00_Inbox/decision-ghl-deferral.md, drafted in Claude.ai (files but no git push) using the new inbox-drop workflow. Filed to 01_Agency, INGEST directive stripped, indexed in MOC.md and 01_Agency/_index.md. Formalises the previously informal GoHighLevel deferral that had been flagged three times: decision (Veblika + n8n + Sheets), alternatives rejected (GHL now - cost + rented-rails dependency; DoubleTick - annual-only billing), depends-on including the explicit "Sheets + n8n cover the pipeline" assumption, consequences, and three review triggers. Left at origin: ai / maturity: supported - promotion to established and origin: human is the founder's call. No duplicate: the only other decision note is decision-hostinger-kvm2-dokploy-website-n8n (hosting, unrelated).
Agent: claude-code

## [2026-08-06] ingest | Class 4 video notes (compliance, tagging, contact management)
Notes created: 5, updated: 0. All in 04_Knowledge.
Source: the Class 4 course recording (39:03), transcribed via Whisper and cross-read against 39 UI screenshots, plus the Veblika knowledge-base document and veblika.com/products/whatsapp-automation. Created training-lesson-4-tagging-contacts-compliance (mirrors the Lesson 3 note), plus four atomic notes: whatsapp-marketing-capping-and-deliverability, whatsapp-number-safety-warm-up, whatsapp-tag-numbering-convention, bizautomation-contact-filtering-and-import. Dedupe: searched for capping, utility message, opt-out, cold broadcast, CSV, country code, OR group and numbering — no existing coverage, so no merges. Deliberately did NOT restate the pipeline stages or field model; those live in lead-stages-pipeline and crm-and-field-model and are linked instead. whatsapp-api-pricing-model-india covers message COST; the new capping note covers DELIVERABILITY, and the two cross-reference. All left at origin: ai / maturity: supported — these are the trainer's claims, not practices Sahas AI has validated, matching the precedent set by the Lesson 3 note. No secrets or PII in the source material. 00_Inbox/append-gtm-framework-sharpeners.md left untouched — pre-existing and unrelated to this run.
Agent: claude-code

## [2026-08-06] ingest | Class 4 second frame pass — whiteboard + curriculum
Notes created: 2, updated: 1. All in 04_Knowledge.
A second frame pass over the first 10 minutes of the Class 4 recording — a stretch the first pass never sampled, because the transcript-cue method only fires where the speaker talks about what is on screen. It surfaced two things no transcript could contain. First, a hand-drawn whiteboard reading SOP -> Automation -> AI with 'predictable' and 'defined' beneath Automation: the conceptual spine of the course, drawn in silence, now sop-automation-ai-progression. Second, the course sidebar, giving the full 12-lesson module, the platform (client.automationsaathi.com), the instructor account and the in-lesson signup link, now whatsapp-course-curriculum-map. The curriculum note also records that the local capture is 39:03 against a 50:38 original, so a topic missing from our notes may simply be outside the recorded portion — worth checking before concluding it was not taught. Updated training-lesson-4-tagging-contacts-compliance with updated: 2026-08-06, a link to the whiteboard note, and a course-context section. Both new notes left at origin: ai / maturity: supported. Method note for future runs: cue-frame sampling finds what the speaker DESCRIBES and misses what he DRAWS — a long stretch with no cue frames deserves its own sweep.
Agent: claude-code

## [2026-08-07] ingest | Class 5 video notes — WhatsApp Templates Mastery
Notes created: 4, updated: 1. All in 04_Knowledge.
Source: the Class 5 recording (55:40), transcribed via Whisper/Groq into 567 segments and cross-read against 58 UI screenshots at 1024px, plus the Veblika knowledge base. Created training-lesson-5-templates-mastery (mirrors the Lesson 3 and 4 notes) plus three atomic notes: whatsapp-template-anatomy, whatsapp-template-categories-and-approval, compress-media-before-upload. Updated whatsapp-course-curriculum-map to point lesson 5 at its note, with updated: 2026-08-07. Dedupe: searched template anatomy, carousel, quick reply, compress, header/body/footer, authentication, approval, variable, 1024 and 160-char — no existing coverage, nothing merged. The existing whatsapp-message-templates-mr-hi-en note is a template LIBRARY (content); the new anatomy note is the STRUCTURE, and they cross-reference rather than overlap. whatsapp-api-pricing-model-india covers what each category costs; the new categories note covers what each category can do. The commercially useful finding is the STOP-button practice: Meta does not require an unsubscribe quick reply on marketing templates, but a customer who taps it costs one contact while a block or report damages the number's quality rating for every contact — worth making a Sahas AI template standard. Also recorded: templates are the ONLY way to broadcast on the API, which retroactively explains why Class 4's broadcast demonstrations all depended on a lesson that had not happened yet. All new notes at origin: ai / maturity: supported. No secrets or PII in the source material.
Agent: claude-code

## [2026-08-07] ingest | Class 6 video notes — WhatsApp Catalog & Payments
Notes created: 5, updated: 1. All in 04_Knowledge.
Source: the Class 6 recording (52:02), transcribed via Whisper/Groq into 513 segments and cross-read against 64 UI screenshots at 1024px. Created training-lesson-6-catalog-payments plus four atomic notes: whatsapp-catalog-setup, meta-business-portfolio-map, whatsapp-api-billing-credit-line, whatsapp-payment-configuration-india. Updated whatsapp-course-curriculum-map to point lesson 6 at its note. Dedupe: searched catalog, catalogue, commerce manager, business portfolio, credit line, billing, razorpay, payment gateway, shops and content id — no existing coverage of the commerce material, nothing merged. meta-business-verification-notes covers the VERIFICATION process; the new portfolio note covers the settings STRUCTURE, and they cross-reference. Billing (paying Meta for messages) and payment configuration (collecting from customers) are deliberately separate notes because they are different money flows that people conflate. Three findings worth acting on. (1) A catalog template must be Marketing: mislabelling marketing as utility repeatedly teaches Meta's classifier the pattern and gets your genuine utility templates reclassified as marketing — capped and ~6x more expensive, gradually and invisibly. (2) Shops are NOT available in India, stated on Meta's own screen — catalogues and ads still work, but there is no Facebook/Instagram storefront, so check before promising a client one. (3) A client cannot send any marketing message until a card is attached at Meta, which is a finance conversation that belongs at the start of an engagement rather than on launch day. Also recorded: the trainer catalogues SERVICES not goods, which maps directly onto making the Sahas AI service-offerings a WhatsApp-sendable product list. Note on sources: neither the Veblika knowledge-base document nor veblika.com/products/whatsapp-automation mentions catalog, shopping or payments, so the video is the sole source for this lesson and nothing was supplemented from those references. All new notes at origin: ai / maturity: supported. No secrets or PII.
Agent: claude-code

## [2026-08-07] ingest | Class 7 video notes — Building WhatsApp Forms
Notes created: 3, updated: 1. All in 04_Knowledge.
Source: the Class 7 recording (28:24), transcribed via Whisper/Groq into 217 segments and cross-read against 50 UI screenshots at 1024px. Created training-lesson-7-whatsapp-forms plus two atomic notes: whatsapp-forms-builder-reference and whatsapp-forms-json-portability. Updated whatsapp-course-curriculum-map to point lesson 7 at its note. Dedupe: searched whatsapp form, flow builder, playground, json, date picker, dropdown, opt-in and field type — WhatsApp Forms appeared only as forward references in the lesson 4 and 6 notes, and no existing note covers the builder itself. Nothing merged. The connection worth recording: agency-intake-form, coaching-intake-form and client-onboarding-brief already specify WHAT to ask; this lesson is HOW to ask it inside WhatsApp; and the JSON export is what makes each form reusable across client accounts. The json-portability note links all three explicitly, because building a standard form library once and deploying it per client in seconds is a concrete agency practice rather than a course detail. Two rejection rules recorded because the trainer states each twice: form button text must be 20 characters or fewer, and a variable can never sit at the very start or very end of a template body. Note a conflict with the Class 5 note: whatsapp-template-anatomy records 25 characters for CTA button titles, this lesson shows 20 enforced for the form button. Both were read from the interface; the forms note flags the discrepancy rather than silently overwriting the earlier figure. Also worth stealing: the trainer writes the template body in English and Marathi in the same message, so one approved template serves both audiences. As with Class 6, neither Veblika reference covers this material — the video is the sole source. All new notes at origin: ai / maturity: supported. No secrets or PII.
Agent: claude-code

## [2026-08-07] ingest | Class 8 video notes — Workflow vs AI Automation
Notes created: 3, updated: 2. All in 04_Knowledge.
Source: the Class 8 recording (50:59 as captured), transcribed via Whisper/Groq into 438 segments and cross-read against 81 UI and whiteboard screenshots at 1024px. Created training-lesson-8-workflow-vs-ai-automation plus two atomic notes, automation-trigger-and-action and ai-agent-five-components, plus the platform reference whatsapp-chatbot-builder-reference. Updated whatsapp-course-curriculum-map to point lesson 8 at its note. Dedupe: searched trigger, action, chatbot, agent, workflow, drip and if/else — the only genuine overlap was sop-automation-ai-progression, which already named lesson 8 as its deep treatment. Rather than create a near-duplicate, that note was APPENDED with the boundary rule it lacked (where workflow automation can be set up, AI is not needed) and its updated: field set. The distinction recorded verbatim from the whiteboard: workflow automation handles set/defined queries, AI automation handles dynamic queries. Two findings not in the trainer's audio, read from the interface: an Enable Fuzzy Matching toggle on the On Message trigger (never mentioned aloud), and the list-message limit being ten rows in TOTAL across all sections rather than ten per section. Both recorded in the builder reference. Also worth keeping: the reusable-keyword pattern — give a button a stable keyword and build one flow per keyword, so templates call a shared library of flows instead of each owning its own. Capture note: the supplied recording runs 50:59 against an original session of approximately 1:03:41, i.e. encoded at roughly 1.25x. Verified against the on-screen clock at three points (01:33/00:13, 38:22/00:58, 50:03/01:13, a constant ratio). No content is missing — the recording runs from opening recap to closing sign-off. Divide original timestamps by ~1.25 to locate them.
Agent: claude-code

## [2026-08-09] ingest | Hermes vault access protocol
Created [[05_Agent-Memory/Hermes/obsidian-vault-access]] with the chief-of-staff retrieval, client-silo, write, MCP fallback, and Git sync rules. Updated MOC.md and 05_Agent-Memory/Hermes/_index.md.
Agent: default

## [2026-08-11] ingest | Hermes model route
Appended the approved Hermes model decision to [[ai-tools-stack-3-layer]]: personal back-office only; Groq free as primary; OpenRouter/DeepSeek as capped pay-as-you-go fallback; no new monthly AI subscription until actual usage justifies it. Clarified that consumer ChatGPT/Claude subscriptions do not automatically provide API credits and that company Claude access requires permission. No MOC or folder-index changes because this was an append.
Agent: codex

## [2026-08-11] ingest | GTM revision - framework sharpeners + coaching niche validated
Appended to agency-go-to-market-sequence.md via 00_Inbox handoff: coaching-class niche confirmed as distinct from US high-ticket coaching, category-layer positioning (Admissions Machine), proof-capture SOP, manual-first-then-productise sequencing. Guardrails (pricing emerging, DataForSEO deferred, 5-8 client scale trigger) reaffirmed unchanged. No MOC/index changes - target note already indexed.
Agent: claude-code

## [2026-08-11] ingest | Jio/Interakt social automation research
Created [[social-media-automation-competitor-reference]] in 04_Knowledge and [[social-media-automation-offer-plan]] in 01_Agency from the supplied Jio social-automation video/transcript analysis and Interakt reference review. Added cross-links and guardrails to service-offerings and agency-go-to-market-sequence. Recorded the 15 August soft launch / 1 September public-launch sequence, pilot Free/Growth/Supercharge concepts, approval-first account permissions, n8n/Hermes boundary, interview-consent rule and unit-economics checklist. All new material remains maturity: emerging; pricing was not promoted to a decision. No secrets or client PII included.
Agent: codex

## [2026-08-11] ingest | Class 10 video notes — Lead Capturing, Management, Segmentation & Broadcasting
Notes created: 3, updated: 2. All in 04_Knowledge.
Source: the Class 10 recording (56:48), transcribed via the chunked Whisper/Groq wrapper into 521 segments across 8 chunks (all succeeded first attempt this run, no manual intervention needed) and cross-read against 62 UI screenshots at 1024px. Created training-lesson-10-lead-capturing-management, lead-stages-pipeline and whatsapp-bulk-broadcast-and-block-ratio. Updated whatsapp-course-curriculum-map to point lesson 10 at its note. Dedupe: searched lead, crm, tag, broadcast, segment and field before writing anything. Found two notes that already covered material this lesson demonstrated live — bizautomation-contact-filtering-and-import already had the exact AND/OR filter logic and the Broadcast bulk action verbatim, and whatsapp-tag-numbering-convention already predicted the exact 1.1-1.7 tag scheme this lesson showed as Inbox tabs. Both were APPENDED with live confirmation and updated: set, rather than duplicated. lead-stages-pipeline had been referenced by name in two existing notes (training-lesson-3-sop-crm-logic and whatsapp-tag-numbering-convention) but never created — this lesson's live Inbox-tab demonstration finally supplied enough to write it. Genuinely new material, not covered anywhere in the vault before this lesson: what happens after a bulk broadcast — sent/delivered/failed tracking per recipient, one-click rebroadcast scoped to exactly the failed subset, and a concrete health metric (engagement should run at least 3x the block count, worked example 1000 sent / 10 blocked / 30+ engaged as the healthy floor). Also recorded: video vs text follow-up message visibility (50-70% for text, 90-95% for a short video, per the trainer's own estimate). A real product limitation recorded honestly: no direct 'assign to employee' action exists in the chatbot builder today; Update Columns writing an employee name is the working substitute until Flow Builder routing is covered in a later class. Neither Veblika reference covers lead management, segmentation or broadcasting — the video is the sole source. All new/updated notes at origin: ai / maturity: supported. No secrets or PII.
Agent: claude-code

## [2026-08-12] ingest | Class 9 video notes — Welcome Message to Appointment Booking
Notes created: 3, updated: 1. All in 04_Knowledge.
Source: the Class 9 recording (1:07:10), transcribed via a chunked Whisper/Groq pass into 677 segments and cross-read against 60 UI/whiteboard/phone screenshots at 1024px. This lesson's audio required re-splitting one chunk that repeatedly failed against the transcription service before it recovered in full - a Codex session handed off the completed, verified transcript and window plan (34 windows, 9106 words) for this session to build the document and vault entries from. Created training-lesson-9-welcome-to-appointment-booking plus two atomic notes: lead-capture-option1-vs-option2 (the showcase-first vs requirement-first framework - genuinely reusable beyond WhatsApp, directly usable in a discovery call) and appointment-booking-via-ghl (why a bare CTA link isn't a booking system, and GoHighLevel as the trainer's named alternative). Dedupe: searched appointment, GHL, testimonial, carousel, option, booking - no existing note covered any of this. The one genuine near-duplicate was carousel button limits, which whatsapp-template-anatomy already covered for card count (max 10) but not per-card button min/max (1-2) - appended rather than duplicated, along with the trainer's stated position that only video testimonials carry real weight. The document itself required patching after the first gate run failed at 73.5% coverage across 9 thin windows - each was rewritten with real transcript-sourced content rather than the threshold being lowered; second run passed at 100% coverage, 8207 words against a floor of 8187. Worth recording separately: this document also verified, ahead of vault work, that a second agent (Codex, git-authored as the user) had independently finished and ingested Class 10 while this session was mid-Class-9 - confirmed passing (7344 words, 100% coverage) rather than assumed. As with prior lessons, neither Veblika reference covers this material - the video is the sole source. All new notes at origin: ai / maturity: supported. No secrets or PII.
Agent: claude-code

## [2026-08-12] ingest | Class 11 video notes — WhatsApp Flow Mastery
Notes created: 2. Both in 04_Knowledge.
Source: the Class 11 recording (23:14), transcribed via Whisper/Groq into 195 segments (the engine's normal path, not the chunked wrapper - the shortest lesson so far, well under the chunking threshold) and cross-read against 42 UI screenshots at 1024px. Created training-lesson-11-whatsapp-flow-mastery plus the atomic reference note whatsapp-flow-builder-webhook-reference, covering the raw webhook event shape, the nfm_reply filter that isolates WhatsApp Form submissions, and the Router node's two execution modes (first-matching-branch vs all-matching-branch). Dedupe: searched webhook, router, flow-builder, auto-assign, nfm - nothing existing covered any of this; this is BizAutomation's separate Flow Builder, distinct from the Chatbot-V2 builder documented across lessons 8-10, so no near-duplicate existed to merge into. Added a new row to whatsapp-course-curriculum-map for lesson 11, which had none before this ingest. Worth recording: this lesson closes a gap explicitly left open at the end of lesson 10 - lesson 10 assigned employees by manually writing to an Employee column; lesson 11 does the same job through a dedicated Auto Assign Contact action, one per Router branch. It also contains the second genuine live debugging moment in this series (the first was lesson 9's keyword mismatch) - an 'Execution step not found' error, diagnosed and fixed on screen rather than edited out, kept in the document deliberately. Capture note: the user supplied a tentative outline with its own timestamps for this lesson; per instruction, only the outline's content and sequence were used - every timestamp in the delivered document was taken from the actual transcript. As with prior lessons, neither Veblika reference covers this material - the video is the sole source. All new notes at origin: ai / maturity: supported. No secrets or PII.
Agent: claude-code

## [2026-08-14] ingest | WhatsApp Automation Agency Phased Plan (Yogesh-approved, GHL/Hermes decisions updated)

Notes created: 3 (03_Projects/whatsapp-automation-agency-phased-plan, 04_Knowledge/hermes-desktop-and-samin12-research, 04_Knowledge/on-demand-skill-installation-policy), updated: 8 (decision-ghl-deferral, sahas-ai-overview, decision-hostinger-kvm2-dokploy-website-n8n, crm-and-field-model, agency-automation-plan, bizautomation-reseller-deal, whatsapp-api-pricing-model-india, whatsapp-automation-vendors).

Source: a multi-session Claude Code planning pass building the `What's App Automation/WhatsApp Automation template & workflow/` working folder (17 files, outside the vault) — Yogesh explicitly approved the phased roadmap via plan-mode approval twice, and confirmed the GHL-timing and Hermes-timing reversals directly.

**Superseded, not deleted, per the golden rule**: [[decision-ghl-deferral]]'s indefinite deferral (GHL now firmly scheduled at Phase 2, `status: superseded`, update appended); [[sahas-ai-overview]]'s "Hermes waits for a paying client" line (Hermes now Phase 4, update appended); [[decision-hostinger-kvm2-dokploy-website-n8n]]'s website half (now built inside the BizAutomation/GHL platform's included builder — n8n hosting on the VPS is unchanged, `status: partially superseded`).

**New CRM fields**: Authority + Timeline (completing BANT) and Problem Details (free text) added to Contact Master in [[crm-and-field-model]]; a new Campaign Log master specified for the new Module 5 (Marketing Broadcast & Win-back, appended to [[agency-automation-plan]] — was not in the original 4-module sketch).

**Module 1 (Qualify+Book) gained two new entry points** (appended to [[agency-automation-plan]]): a "Business Growth Checker" WhatsApp Form (Entry B) and a candidate missed-call trigger (Entry C, explicitly not committed). A RAG-based conversational qualifier is flagged as a possible future Entry B upgrade, deferred until Phase 1 is confirmed live.

**Unreconciled conflicts flagged, not resolved** (per the lint rule — report, don't silently resolve): [[bizautomation-reseller-deal]] now carries the newly-formal BizAutomation associate-partnership, a legal-entity-name question ("SPBG BizAutomation Private Limited" vs. the plain name previously assumed), an unconfirmed relationship to automationsaathi.com (different legal entity in its own footer), and a pricing conflict (public B2C tiers found — Starter ₹999/Pro ₹1,499/Elite ₹2,499/mo, WhatsApp gated to Elite — vs. the existing ~₹1,000/mo separate GHL/Veblika figures). [[whatsapp-api-pricing-model-india]] and [[whatsapp-automation-vendors]] now cross-reference a **third** conflicting Meta per-message pricing figure from a YouTube source, on top of the two already on record.

**New knowledge**: [[hermes-desktop-and-samin12-research]] records an open question (is Samin12's `hermes-desktop` GitHub repo the same Hermes ecosystem referenced in `05_Agent-Memory/Hermes/`? — not resolved) and four candidate building blocks if Hermes is built from scratch. [[on-demand-skill-installation-policy]] records the Yogesh-confirmed policy of installing third-party Claude Code skills on-demand rather than in bulk, with the `scrapling-official` install (pulled directly from Scrapling's verified upstream repo, not the unaudited third-party packaging) as the working precedent.

Dedupe: searched BANT, campaign log, business growth checker, missed call, RAG agent, hermes-desktop, samin12, scrapling, associate partner, SPBG, professional saathi before writing anything — no existing vault coverage of any of this, so nothing was merged beyond the updates listed above. All new/updated content at origin: ai / author: claude-code; the phased-plan pointer note and the skill-installation policy are maturity: established (Yogesh directly and explicitly confirmed both), everything else stays supported or emerging pending Yogesh's verification of the flagged conflicts. No secrets, credentials, or client PII in any of this material.
Agent: claude-code

## [2026-08-12] ingest | Class 12 video notes — Google Sheets Integration
Notes created: 2, updated: 1. All in 04_Knowledge.
Source: the Class 12 recording (46:59), transcribed via a chunked Whisper/Groq pass into 490 segments and cross-read against 37 UI/Google-Cloud-Console screenshots at 1024px. This lesson's transcription hit a genuine Groq service degradation - the standard 450s chunk size, which had worked for every prior lesson including a 51-minute one, failed deterministically on the very first chunk. Binary-searched the live failure threshold directly against the API (150s: 200 OK reliably; 160s+: 500 reliably) rather than retrying blind, then fixed the repo properly: added a --chunk-seconds override to ingest.py with tests, pushed as learn-from-video-Skill v3.5.0 (commit f1cad3b), and re-ran successfully at 140s chunks (21 chunks, 490 segments, complete). Created training-lesson-12-google-sheets-integration plus the atomic reference note google-oauth-setup-for-bizautomation - a step-by-step Google Cloud Console checklist that is genuinely reusable for any Google API integration, not just this course. Dedupe: searched google, sheet, oauth - nothing existing covered any of this. Appended (did not duplicate) the flowId-filtering technique and the Contains operator to whatsapp-flow-builder-webhook-reference, since both extend that note's existing Condition-node material directly rather than standing alone. Added a new row to whatsapp-course-curriculum-map for lesson 12, which had none before this ingest. Worth recording: this lesson contains the series' third genuine live debugging moment (after lesson 9's keyword mismatch and lesson 11's execution-step error) - an action node added one level too low in the router chain, which broke two branches identically because the same mistake was copied rather than made twice independently; kept in the document and flagged as a debugging-habit lesson in its own right. Also flagged a naming mismatch: the trainer calls the Google Sheets write action 'update row' verbally, but the interface's actual label is 'Create spreadsheet row'. Capture note: the user supplied a tentative timestamped outline for this lesson; per instruction, only the outline's content and sequence were used - every timestamp in the delivered document was taken from the actual transcript. As with prior lessons, neither Veblika reference covers this material - the video is the sole source. All new notes at origin: ai / maturity: supported. No secrets, credentials or PII - the real Client ID/Secret shown live in the recording were described structurally in the document, not reproduced verbatim.
Agent: claude-code

## [2026-08-15] ingest | Marathi local-business lead campaign direction

Notes created: 1, indexes updated: 2. Created [[decision-marathi-local-business-lead-campaign-direction]] in 01_Agency after Yogesh explicitly approved the future campaign direction and asked to save it. The decision records the approved original Marathi-first anchor, "ओरडून नाही, system ने business वाढतो", the missed-enquiry story, the Click-to-WhatsApp → qualify → Growth Check booking direction, and the safeguard that user-supplied MBG videos are structural inspiration only, not copyable creative or performance proof. It also records the deliberate scope boundary: WhatsApp automation is the current workstream; reel shooting scripts, Canva creatives/carousels, and social-media automation are deferred until that future workstream. Dedupe: searched existing agency, project, and knowledge notes for Marathi campaign, Click-to-WhatsApp, and missed-enquiry coverage; the existing agency plan covers entry points and the intake form covers bottlenecks, but neither captured the approved campaign decision and deferred scope. Source: user-supplied transcripts plus an earlier public research pass; Watch download of the first URL was blocked by the local proxy, so no visual claim is made. Maturity: emerging. No credentials or PII recorded.
Agent: codex

## [2026-09-15] ingest | WhatsApp current build and Claude handoff

Created [[whatsapp-sahas-ai-current-build-brief]] with the current Veblika/Chatbot-V2/Form/Flow/AI-agent roles, Business Growth Checker and date-time form decisions, template history, plan/no-Google guardrail, local source map and vault source map. Created [[whatsapp-meta-current-pricing-and-service-rules-2026-09]] to preserve the current official Meta window/billing rules without rewriting older historical price notes. Added a copy-ready Claude handoff prompt at `00_Inbox/claude-whatsapp-handoff-prompt.md`. No credentials or PII recorded.
Agent: codex

## [2026-09-06] ingest | QR review pilot and Ganpati QR offer brief
Created [[qr-review-code-pilot]] for the proposed ₹199 one-week Manovedh QR-review experiment and [[ganpati-qr-offer-poster-brief]] for Sahas AI's original Marathi-first Ganpati QR campaign planned from 2026-09-14. Added both new notes to MOC and 01_Agency/_index.md. Third-party brands, contact details, addresses and client personal or health information were excluded; the pilot includes voluntary, neutral review-request and measurement guardrails. Both notes are maturity: emerging.
Agent: codex

## [2026-09-04] ingest | Seedance video prompt patterns

Created [[seedance-video-prompt-patterns]] from the publicly accessible Dreamina Seedance 2.5 guide after Yogesh approved ingestion. The note retains only five original, transferable patterns for clean B-roll, clip continuation, precise local edits, reference consistency, and storyboard planning. It explicitly requires real supplied assets where trust matters, Canva for final important text, approval before publication, and validation on two or three real Sahas assets before promotion. Maturity: theoretical. No credentials or PII recorded. Remote pull was attempted first but could not connect to GitHub; sync remains unconfirmed.
Agent: codex

## [2026-09-04] update | Lighthouse and accessibility tooling

Installed Lighthouse globally from the official GoogleChrome Lighthouse project and verified version `13.4.1`. Added `@axe-core/playwright` `4.13.0` and Playwright `1.62.1` as development dependencies in `Sahas-AI-Website/frontend`; both imports verify. No credentials or PII recorded.
Agent: codex

## [2026-09-04] update | Sahas client-intake skill

Created and validated the global `sahas-client-intake` skill. It produces an evidence-backed, approval-ready intake brief and explicitly prevents invented business facts, unsafe data storage, unauthorized outreach, scraping, account connection, or spend. The next skill in the staged sequence is `sahas-business-research`. No credentials or PII recorded.
Agent: codex

## [2026-09-04] update | Sahas business-research skill

Created and validated the global `sahas-business-research` skill. It structures source-backed business and market research with explicit confidence levels, permitted-data boundaries, uncertainty, and a smallest-next validation action. The next skill in the staged sequence is `sahas-competitor-intelligence`. No credentials or PII recorded.
Agent: codex

## [2026-09-04] update | Sahas competitor-intelligence skill

Created and validated the global `sahas-competitor-intelligence` skill. It requires a defined comparison scope, comparable evidence, fair-use boundaries for platform data, separation of observation from inference, and one bounded opportunity-validation experiment. The next skill in the staged sequence is `sahas-website-strategy`. No credentials or PII recorded.
Agent: codex

## [2026-09-04] ingest | Agent Reach and OpenCLI deferred fallback decision

Created [[agent-reach-opencli-on-demand-policy]] after Yogesh approved saving the evaluation. Agent Reach and OpenCLI remain uninstalled and available for later retrieval; Crawlee + Playwright are the first approach for authorized scraping, with the two browser/research tools evaluated only if that approach is insufficient for a defined LinkedIn, Reddit, Facebook, or Instagram task. No credentials or PII recorded.
Agent: codex

## [2026-09-04] update | Sahas website-strategy skill

Created and validated the global `sahas-website-strategy` skill. It connects business positioning to visitor journeys, page jobs, proof boundaries, accessible design requirements, measurement, privacy, and founder approval gates. The next skill in the staged sequence is brand and creative direction. No credentials or PII recorded.
Agent: codex

## [2026-09-04] update | Sahas brand-and-creative-director skill

Created and validated the global `sahas-brand-and-creative-director` skill. It controls brand-source use, creative direction, Marathi/local-business adaptation, logo/layout rules, rights and provenance, factual claims, accessibility, and human approval before production or publishing. The next skill in the staged sequence is campaign and funnel architecture. No credentials or PII recorded.
Agent: codex

## [2026-08-23] ingest | Google Ads entry service and automation upsell

Appended the approved eight-week Google Ads learning runway, high-ticket prospecting hypothesis, controlled seven-day Google-vs-Meta pilot safeguards, client-funded ad-spend rule, and Google Ads → WhatsApp/n8n automation upsell sequence to [[agency-go-to-market-sequence]]. Pricing remains emerging and unconfirmed; health-policy and Manovedh content guardrails were linked rather than duplicated. No new MOC or folder-index lines were needed because the target note was already indexed. No credentials or client PII recorded.
Agent: codex

## [2026-08-16] ingest | Marathi webinar funnel reference library

Created [[digital-akshay-workshop-funnel-reference]] and archived eleven Yogesh-supplied reference visuals in `06_Sources/Codex/2026-08-16-digital-akshay-workshop-reference/`. The note extracts the usable event-message timing pattern while explicitly prohibiting reuse of the third party creator's branding, portrait, links, exact copy, numerical claims, and pressure/scarcity language. This is a future workshop reference only; it does not change the active Sahas consultation lead automation. Maturity: emerging. No credentials or PII recorded.
Agent: codex

## [2026-08-15] ingest | Existing-System Rescue Sprint and lead measurement model

Notes created: 2, indexes updated: 2. Created [[decision-existing-system-rescue-sprint]] for Yogesh's ₹5,000 milestone-based pilot: ₹1,000 after an accepted audit/scope, ₹2,000 after two UAT-accepted workflows, and ₹2,000 after delivery of up to two further workflows. The record explicitly tightens the ambiguous "4 or 5" automation promise to up to four independent workflows, with a fifth only as a small linked action, and preserves the pricing conflict with [[pricing-ladder]] rather than silently replacing it. Created [[sahas-lead-automation-measurement-model]] to operationalise the active WhatsApp lead work: H1/H2/H3 hook experiment, Contact Master columns, separate Activity Event Log for day/time analysis, rescue-project master, tag library, loss reasons, conversion triggers, KPI definitions, and reporting cadence. Public Trustpilot, Justdial, LinkedIn, and MBG's own grievance-policy pages were reviewed as market signals; individual complaint allegations were not treated as adjudicated facts. Outreach guardrail: no complaint-based targeting, scraped reviewer data, or vendor-negative campaign. Both notes maturity: emerging. No credentials or client PII recorded.
Agent: codex

## [2026-08-15] ingest | Recurring service catalogue without lifetime offers

Notes created: 1, indexes updated: 2. Created [[decision-service-catalog-no-lifetime]] from Yogesh's revised Starter/Pro/Elite/Supercharge and WhatsApp-only service request. The decision removes lifetime offers, records ₹1,000 as a one-time onboarding/account-registration fee, defines GHL Workspace / GHL Guided Workspace / Business Automation Suite / Supercharge Custom Build, and creates the WhatsApp Lead Engine (₹1,999/mo) and WhatsApp Lead Engine AI (₹2,499/mo) names. The AI plan includes one—not "one or two"—fixed-scope agent and up to four independently testable flows. Annual amounts are labelled prepaid plan prices rather than assumed monthly multiplication. The PDF was scanned and non-extractable locally; its plan interpretation was taken from Yogesh's supplied pasted summary. The note preserves the unresolved reseller public-price/account-ownership conflict in [[bizautomation-reseller-deal]] and leaves GST display as a publishing prerequisite. Maturity: emerging. No credentials or PII recorded.
Agent: codex

## [2026-08-15] ingest | Final package fit in lead schema

Updated [[sahas-lead-automation-measurement-model]] to add the `Recommended Plan` field and seven exclusive package-fit tags: Starter, Pro, Elite, WhatsApp Lead Engine, WhatsApp Lead Engine AI, Supercharge, and Existing-System Rescue Sprint. Confirmed WhatsApp-only prices: Lead Engine ₹1,999/mo and Lead Engine AI ₹2,499/mo. The field is authoritative; the tag is an Inbox-filter convenience. No credentials or PII recorded.
Agent: codex

## [2026-08-15] ingest | First lead automation package tags finalised

Updated [[sahas-lead-automation-measurement-model]] with Yogesh's final first-build package tags: `3.1 STARTER`, `3.2 PRO`, `3.3 ELITE`, `3.4 WHATSAPP AUTOMATION`, `3.5 AI WHATSAPP AUTOMATION`, and `3.6 SUPERCHARGE`. Existing-System Rescue Sprint remains saved in [[decision-existing-system-rescue-sprint]] but is explicitly deferred from the live Recommended Plan field and Veblika tag list. No credentials or PII recorded.
Agent: codex

## [2026-08-15] ingest | First lead pipeline tags finalised

Updated [[sahas-lead-automation-measurement-model]] to use the final exclusive 14-stage pipeline from `1.1 NEW LEAD` through `1.14 LOST`, including DEMO SHARED, NEGOTIATION, ONBOARDING, LIVE CLIENT, and REVIEW & REFERRAL. Opt-out is now explicitly native consent status rather than a manually applied pipeline tag. No credentials or PII recorded.
Agent: codex

## [2026-08-15] ingest | First lead tag groups clarified

Updated [[sahas-lead-automation-measurement-model]] to remove old source, pain, and Rescue Sprint tags from the first-build tag library. Source/campaign/hook/bottleneck remain reporting fields. The live service-interest group is now `2.1`–`2.6`, followed by the already-finalised `3.1`–`3.6` package-fit group. No credentials or PII recorded.
Agent: codex

## [2026-08-16] ingest | AI Powered WhatsApp Automation label confirmed

Updated [[sahas-lead-automation-measurement-model]] after Yogesh confirmed the exact first-lead package label: `3.5 AI POWERED WHATSAPP AUTOMATION`. The Recommended Plan dropdown uses the matching title `AI Powered WhatsApp Automation`. No credentials or PII recorded.
Agent: codex

## [2026-08-23] ingest | First lead-automation template library

Appended the reusable Sahas AI template decisions to [[whatsapp-message-templates-mr-hi-en]]. The first lead library is now ordered as ten templates from `lead_welcome` through `no_show_rebook`, with the first Veblika build recorded: English Text, `{{1}}` name variable, Utility selection, light formatting, and `Yes, Continue` plus `STOP` quick replies. The note records the distinction between Meta Lead Form and user-initiated WhatsApp entries, the later human-handoff CTA, language-version approach, working category caveat, and native opt-out stop rule. Proposal/payment/client-service/event templates remain outside the first lead library. No credentials or PII recorded.
Agent: codex

## [2026-09-04] ingest | Sahas AI global tooling and skill installation plan

Created [[sahas-ai-global-tooling-plan]] recording the approved staged-installation policy: Playwright CLI and Crawlee are globally installed and verified; Lighthouse is the next shared tool; axe-core and most repositories remain project-local or on-demand; connectors and scraping must be enabled per justified workflow with platform, privacy, licensing, and human-approval guardrails. No credentials or PII recorded.
Agent: codex

## [2026-09-13] ingest | Four-part Sahas AI content library and Sheet classification

Created [[sahas-ai-content-calendar]], [[ai-content-strategy-blueprint]], [[kewal-kishan-competitor-content]], and [[lakshit-whatsapp-automation-content]]. Indexed the two Sahas planning notes under Agency and the two competitor-source captures under Knowledge. Mirrored 115 content entries into four native Google Sheet tables and added a row-level `USP / Content Style` classification column for filtering. Competitor claims and platform specifics remain subject to current-source verification before publication. No credentials or client PII recorded.
Agent: codex

## [2026-09-16] ingest | Veblika vendor KB, lesson-document gap pass, Meta Utility library

Read the nine long-form lesson documents (`04_...Notes.docx` through `12_...Notes.docx`), the Veblika knowledge-base PDF, and the 2026-09-09 capture of Meta's 164-entry Utility Template Library. The vault's existing lesson-by-lesson coverage held up; the gaps were vendor-platform detail rather than course content. Created [[veblika-platform-admin-reference]] (dashboard metric definitions, navigation map, Gallery, Campaign Manual fill, rebroadcast-by-status, and the caveat that the vendor KB is stamped Jul-Aug 2025 and lists only four chatbot actions against sixteen live), [[veblika-gemini-ai-bot-flow]] (the vendor's five-node AI recipe, its absent knowledge base and tools, and why it is not the right starting point for the current build), and [[meta-utility-template-library-snapshot]] (library-vs-custom route and what the previews omit). Appended send-time and button mechanics to [[whatsapp-template-anatomy]], Notes/Reminders and Manual-fill/rebroadcast detail to [[bizautomation-contact-filtering-and-import]], a local-source pointer to [[whatsapp-course-curriculum-map]], and observed-but-not-conclusive Automation Saathi link evidence to [[bizautomation-reseller-deal]]. Phase-0 item 8 deliberately left open. No credentials, PII or personal contact numbers recorded.
Agent: claude-code

## [2026-09-16] refine | WhatsApp / Veblika vault navigation

Rechecked the supplied long-form Lesson 4–11 documents against [[whatsapp-course-curriculum-map]] and their matching training/reference notes. The prior gap pass already covered the material; no duplicate lesson notes were created. Reorganised the root MOC's WhatsApp area into agency delivery, course/compliance, templates, commerce, forms, chatbot/workflow/AI, lead journeys, and integrations/vendor references. This is navigation-only: no source notes were moved, deleted, or rewritten, so existing wikilinks remain stable. The vendor KB's older/incomplete feature inventory remains qualified in [[veblika-platform-admin-reference]].
Agent: codex

## [2026-09-16] ingest | Native Veblika AI Assistant screenshot evidence

Added [[veblika-native-ai-assistant-capabilities]] at Yogesh's explicit request: predefined roles, custom prompt, TXT upload limit, and earlier Chatbot AI Agent assistant selector. Direct saved-assistant reuse in the separate Flow Builder is user-reported and remains unverified. Clarified that the older Gemini recipe's missing KB step is not a platform-wide limitation. Indexed the note; no pricing or prior agency decisions changed. No personal contacts or credentials stored.
Agent: codex

## [2026-09-16] ingest | Veblika native chatbot and Flow roadmap

Ingested Yogesh's confirmed planning decisions from the WhatsApp automation discussion: the C1–C6 chatbot portfolio; immediate C1–C4 release plus F1/F2 guarded form processors; existing-client support intake exclusion; later AI Assistant, n8n, and n8n+GHL allocation; and the decision not to use native Calendly for live booking. Created [[veblika-native-chatbot-and-flow-roadmap]] and [[decision-veblika-native-chatbot-first]], with the detailed build plan retained in the local working folder. No credentials, personal contacts, or raw chat transcript were stored.
Agent: codex

## [2026-09-16] ingest | Current Veblika Chatbot-V2 action inventory

Updated [[whatsapp-chatbot-builder-reference]] from Yogesh's current Veblika screenshots: the live account shows one trigger and 17 actions, adding Fetch Contact beyond the 16 actions in the older course capture. Fetch Contact's exact output is still untested and is therefore not required for C1. No credentials or personal contact data recorded.
Agent: codex

## [2026-09-16] ingest | Live Veblika Tags and Columns verified

Updated the native chatbot roadmap and local build plan from Yogesh's current Veblika screenshots. Existing fields cover C1–C4, including Appointment Date/Time, Appointment Time, Appointment Status and Assigned To; existing numbered tags cover new lead, qualification, follow-up and human review. No duplicate tag or Column is needed. A callback form submission must not receive CALL BOOKED until Yogesh manually confirms availability.
Agent: codex

## [2026-09-20] ingest | GHL Contacts & Opportunities visual lecture

Created [[ghl-contacts-and-opportunities-lecture-visual-notes]] from the local 17:16 `1_1 Contacts & Opportunities.mp4` capture and linked it from [[MOC]] and [[04_Knowledge/_index]]. Added an evidence pointer to [[decision-ghl-deferral]] without changing the Phase 2 adoption decision. The companion Word guide was saved in the GHL Account `Video lecture` folder with embedded timestamped screenshots. Audio transcription was unavailable because the Whisper network request was refused; no personal contact details or credentials were stored. GitHub pull/push could not be completed because the local network could not reach GitHub.
Agent: codex

## [2026-09-20] ingest | GHL Sales Workflow trigger and actions visual lecture

Created [[ghl-sales-workflow-trigger-actions-lecture-visual-notes]] from the local 13:59 `1_2 Sales Workflow (Trigger & Actions).mp4` capture and linked it from [[MOC]] and [[04_Knowledge/_index]]. Cross-linked the preceding Contacts & Opportunities visual note and added a capability pointer to [[decision-ghl-deferral]] without changing the Phase 2 adoption decision. The companion Word guide was saved in the GHL Account `Video lecture` folder with embedded timestamped screenshots. Audio transcription was unavailable because the Whisper network request was refused; no personal contact details or credentials were stored. GitHub pull/push could not be completed because the local network could not reach GitHub.
Agent: codex

## [2026-09-20] ingest | GHL Ads Manager for Lead Generation visual lecture

Created [[ghl-ads-manager-lead-generation-lecture-visual-notes]] from the local 52:38 `2_1 GoHighLevel Ads Manager for Lead Generation.mp4` capture and linked it from [[MOC]], [[04_Knowledge/_index]], and [[decision-ghl-deferral]]. The companion Word guide was saved in the GHL Account `Video lecture` folder with representative embedded timestamped screenshots. Audio transcription was unavailable because the Whisper network request was refused; no personal contact details, credentials, or tokens were stored. GitHub pull/push could not be completed because the local network could not reach GitHub.
Agent: codex

## [2026-09-20] ingest | GHL Social Media Scheduling and Comment Management visual lecture

Created [[ghl-social-media-scheduling-comment-management-lecture-visual-notes]] from the local 34:07 `3_1 Social Media Scheduling and Comment Management.mp4` capture and linked it from [[MOC]], [[04_Knowledge/_index]], and [[decision-ghl-deferral]]. The companion Word guide was saved in the GHL Account `Video lecture` folder with representative embedded timestamped screenshots. The extracted frames, audio attempt, course description, frame map, and build script were retained under `Video lecture/supporting files/3_1 Social Media Scheduling and Comment Management/`. Audio transcription was unavailable because the Whisper network request was refused; raw account/comment identifiers were kept out of the vault note. GitHub pull/push could not be completed because the local network could not reach GitHub.
Agent: codex

## [2026-09-20] ingest | GHL Instagram DM Automation visual lecture

Created [[ghl-instagram-dm-automation-lecture-visual-notes]] from the refined 0:00–22:00 cut of the local `3_2 Build Instagram DM Automation in GoHighLevel.mp4` recording and linked it from [[MOC]], [[04_Knowledge/_index]], and [[decision-ghl-deferral]]. The original 52:39 recording was retained; the refined copy was verified at 22:00.021. The companion Word guide includes eight embedded timestamped screenshots. The 40 extracted frames, watch report, video verification, course description, frame index, contact sheet, and build script were retained under `Video lecture/supporting files/3_2 Build Instagram DM Automation in GoHighLevel/`. No transcript was available; no credentials, tokens, or personal contact values were stored in the vault. GitHub pull/push could not be completed because the local network could not reach GitHub.
Agent: codex

## [2026-09-20] ingest | GHL Instagram Comments and DMs visual lecture

Created [[ghl-instagram-comments-dms-lecture-visual-notes]] from the local 24:24 `3_3 Automate Instagram Comments and DMs in GoHighLevel.mp4` capture and linked it from [[MOC]], [[04_Knowledge/_index]], and [[decision-ghl-deferral]]. The companion Word guide includes eight embedded timestamped screenshots and the supporting folder retains 54 watch frames, the watch report, video verification, course description, frame index, contact sheet, and build script. No transcript was available; raw account/comment identifiers were kept out of the vault note. GitHub pull/push could not be completed because the local network could not reach GitHub.
Agent: codex

## [2026-09-25] ingest | Veblika WhatsApp Messaging API reference

Created [[veblika-whatsapp-messaging-api-reference]] from 45 screenshots supplied by Yogesh from the live BizAutomation/Veblika Developers API documentation, and linked it from [[MOC]] and [[04_Knowledge/_index]]. The note records six session-window send types, eleven POST template shapes, six GET query-parameter template variants, template listing, and message-status lookup. The review flags the side-effecting GET send design as a logging/cache/retry risk, preserves provider-specific fields such as `amount_1000`, and keeps response schemas, rate limits, retries, idempotency, webhook signatures, and media constraints explicitly unverified. The detailed local Markdown reference and screenshot archive were updated separately. No real API key, token, OTP, personal contact number, or other secret was stored.
Agent: codex

## [2026-09-27] ingest | Notebook notes-PDF skill, brand logo rules, content language conventions, Udyam figures

Created [[notebook-notes-pdf-skill]], [[sahas-notes-pdf-style-rules]], [[sahas-content-language-conventions]] and [[india-msme-udyam-registrations-2026]]. Appended the final logo set and Yogesh's logo-usage rules to [[sahas-ai-logo-direction]] (maturity kept emerging; trademark/domain check not recorded). All are linked from [[MOC]] and the 01_Agency / 04_Knowledge `_index` files. Source: a Claude Code session in which Yogesh approved the notes-PDF skill page by page. The skill repo (github.com/yogeshcodeshare/sahas-notebook-pdf-skill) was public at first push; Yogesh said he would make it private. No credentials, personal contact details or reference-creator material were stored.
Notes created: 4, updated: 1. Agent: claude-code

## [2026-09-28] ingest | Veblika API inbound multimodal boundary

Appended to [[veblika-whatsapp-messaging-api-reference]] after the API/n8n review in this chat. The 45 captured API screenshots prove outbound sending and status/template operations, while the separate Flow Builder note proves a text/interactive inbound event shape. Neither source documents inbound media retrieval for image, PDF, audio, or video. The n8n receive → AI → reply architecture is therefore only partially verified until a real inbound event provides an accessible media URL or Veblika documents an authenticated retrieval endpoint. No new note or index entry was needed; no credentials, OTPs, or personal contacts were stored.
Agent: codex

## [2026-09-28] ingest | Sahas Video Editor roadmap review closeout

Created [[sahas-video-editor-roadmap-review]] (supported) after checking MOC, folder indexes and full-text duplicates. Captured this chat's document-review status, seven proposed corrections, evidence limitations and verified current content creation/pipeline source paths. The former n8n paths are missing. The proposal remains unbuilt and V2.1 is not authorized or implemented by this ingestion. New note passed through 00_Inbox before filing in 03_Projects; MOC and project index updated. Reweave: no purchase or change to the existing buy-no-video-tools-until-funded position was approved. No raw transcript, secrets or client personal data stored. Agent: codex.

## [2026-09-28] ingest | Sahas AI reel production handoff

Created [[sahas-ai-reel-production-plan]] from this Codex chat and the local content review guide; linked it from [[MOC]] and [[01_Agency/_index]]. Recorded the three-reel weekly target, separate introduction reels, proof-first editorial rules, workbook-vs-live-sheet boundary, and unresolved calendar mismatch. No secrets or personal contact details were stored. The existing staged Veblika note was left untouched.

Agent: codex

## [2026-09-28] ingest | Sahas AI 2027 vision board and first-pilot niche

Created [[sahas-ai-2027-vision-board-print-pack]] with the confirmed 100 x 50 cm physical format, A4 cut-and-paste production rules, three-zone structure, business goal anchors, safe personal-vision summary, Canva design IDs, and the explicit unfinished verification gate. Created [[decision-car-dealership-first-pilot]] and appended a dated clarification to [[agency-go-to-market-sequence]] so the new car-dealership-first pilot priority is not confused with the older coaching-first sequence. Precise household finances, investment-account details, personal health measurements, family dates/ages, credentials, and personal contact details were intentionally excluded.
Agent: codex

## [2026-09-28] ingest | Sahas AI social channel status

Created [[sahas-ai-social-channel-status]] from Yogesh's account-setup messages and screenshots in this chat. It records the reported Instagram handle, supplied YouTube channel URL, screenshot-backed YouTube Studio feature status, closed brand-named LinkedIn personal profile, and unresolved Company Page and third-party verification state. Linked from [[MOC]] and [[01_Agency/_index]]. No login, recovery, credential, or personal contact details were stored.
Agent: codex

## [2026-10-08] ingest | AI Accountant Automation System (on hold)

Created [[ai-accountant-system]], [[ai-accountant-w1-inbox-processor]], [[decision-ai-accountant-two-ai-readers-for-images]], [[decision-ai-accountant-word-files-via-openai]], [[decision-ai-accountant-payment-detection-bank-alerts]] in 03_Projects and [[ai-document-reader-lessons-n8n]], [[living-build-guide-pdf-process]], [[google-credentials-for-n8n-standard-guide]], [[gst-purchase-bill-test-scenarios]] in 04_Knowledge, from Claude Code build sessions 2026-10-05 to 2026-10-08 and the local RESUME-AI-ACCOUNTANT.md. Linked from [[MOC]], [[03_Projects/_index]] and [[04_Knowledge/_index]]. Drive/Sheet IDs, credential values and the test kit's fictional GSTINs were kept out of the vault (IDs stay in the local resume file). All notes maturity supported.
Notes created: 9, updated: 0. Agent: claude-code

## [2026-10-09] ingest | Email AI Agent (design done, build starting)

Created [[email-ai-agent]], [[decision-email-agent-11-labels-and-vip-list]], [[decision-email-agent-drafts-only]] in 03_Projects and [[email-overload-problem-research]], [[n8n-gmail-inbox-agent-video-patterns]] in 04_Knowledge from Claude Code sessions 2026-10-08/09 and the local RESUME-EMAIL-AI-AGENT.md. Updated [[ai-accountant-system]] (project folder moved under N8N workflows/) and [[living-build-guide-pdf-process]] (client-copy generator). Yogesh's personal Gmail address and credential details kept out of the vault. Linked from [[MOC]], [[03_Projects/_index]], [[04_Knowledge/_index]].
Notes created: 5, updated: 2. Agent: claude-code

## [2026-10-10] ingest | AI Resume Screener build (Rounds A–H)
Created [[resume-screener-ai]], [[decision-resume-screener-one-at-a-time-self-call]], [[decision-resume-screener-duplicates-and-folders]] in 03_Projects and [[n8n-lessons-resume-screener]], [[n8n-read-docx-without-zlib]] in 04_Knowledge. Notes created: 5, updated: 0. Agent: claude-code

## [2026-10-10] ingest | AI Resume Screener close-out (final test passed)
Updated [[resume-screener-ai]] (final test results, two ways in, OpenAI gpt-4o-mini + Gemini models, deliverables) and [[n8n-lessons-resume-screener]] (3 close-out lessons). Notes created: 0, updated: 2. Agent: claude-code

## [2026-10-17] ingest | Renault WhatsApp RAG agent (Meta), Meta Cloud subscription fix, Veblika webhook payload, folder reorg
Created [[renault-whatsapp-rag-agent-meta]] in 03_Projects and [[meta-whatsapp-cloud-app-live-and-waba-subscription]], [[veblika-webhook-message-received-payload]] in 04_Knowledge. Updated [[whatsapp-sahas-ai-current-build-brief]] (local folder reorganised). Notes created: 3, updated: 1. Agent: claude-code

## [2026-10-17] ingest | Full-flow map rule (shape per automation, standard parts)
Updated [[living-build-guide-pdf-process]] with the "How everything connects" page rule. Notes created: 0, updated: 1. Agent: claude-code

## [2026-10-18] ingest | Renault WhatsApp agent — Veblika version complete
Created [[renault-whatsapp-agent-veblika]] in 03_Projects (shape, decisions, lessons, go-live list). Notes created: 1, updated: 0. Agent: claude-code

## [2026-10-18] ingest | badge colour rule, n8n update path, Meta agent fixes
Updated [[living-build-guide-pdf-process]] (green badge on dark screenshots), [[n8n-sahas-ai-production-deployment]] (how to update n8n via Dokploy; MCP cannot), [[renault-whatsapp-rag-agent-meta]] (two fixes applied, untested). Notes created: 0, updated: 3. Agent: claude-code

## [2026-10-19] ingest | Founder Blueprint (Codex draft) + short-term goals Oct 2026–May 2027
Notes created: 2, updated: 0. Agent: claude-code

## [2026-10-27] ingest | WhatsApp Agent Team — Agent 4 Bulk Broadcast
Created [[whatsapp-bulk-broadcast-agent]] in 03_Projects and [[whatsapp-broadcast-template-lessons]] in 04_Knowledge. Notes created: 2, updated: 0. Agent: claude-code

## [2026-10-28] ingest | WhatsApp Agent Team (all 5 agents + support) and AI voice team (Sarvam)
Created [[whatsapp-agent-team-renault]], [[whatsapp-review-feedback-agent]], [[ai-voice-calling-agents-sarvam]], [[decision-voice-team-two-agents-outbound-first]] in 03_Projects and [[sarvam-voice-agents-platform-facts]], [[google-review-gating-not-allowed]], [[n8n-lessons-whatsapp-agent-team]] in 04_Knowledge. Updated [[renault-whatsapp-agent-veblika]] and [[whatsapp-bulk-broadcast-agent]]. Notes created: 7, updated: 2. Agent: claude-code

## [2026-11-01] onboard | AI OS Day-1 context
Created [[about-yogesh]], [[priorities]], [[voice-samples]] in 01_Agency. Appended dated updates to [[sahas-ai-overview]] and [[short-term-goals-oct-2026-may-2027]]. Linked from 01_Agency/_index and MOC. Notes created: 3, updated: 2. Agent: claude-code

## [2026-11-01] update | Onboarding open decisions clarified
Appended updates to [[priorities]] (pricing → design first-three-client offers; car dealerships = current demo niche; long-term niche pending) and [[voice-samples]] (no client writing yet). Notes created: 0, updated: 2. Agent: claude-code

## [2026-11-05] ingest | V1 voice agent (Anjali) built + tested; Sarvam MCP lessons; V-2 verification; emergency-call rule
Created [[sarvam-mcp-and-agent-build-lessons]] in 04_Knowledge and [[decision-voice-emergency-calls-never-wait-until-morning]] in 03_Projects. Updated [[ai-voice-calling-agents-sarvam]] (persona split Akshay/Anjali, V1 settings, test results) and [[n8n-lessons-whatsapp-agent-team]] (V-2 testing lessons). Notes created: 2, updated: 2. Agent: claude-code

## [2026-11-07] ingest | V2 Receptionist built; instant call-back (V-0); missed-appointment rebooking (V-5); client overview PDF
Created [[voice-instant-callback-from-whatsapp]] and [[voice-missed-appointment-rebooking]] in 03_Projects. Updated [[ai-voice-calling-agents-sarvam]] (V2 build, call triggers, test placeholders, client PDF, go-live plan) and [[sarvam-mcp-and-agent-build-lessons]] (inbound-agent lessons). Notes created: 2, updated: 2. Agent: claude-code

## [2026-11-11] ingest | Personal brand plan; YouTube renamed and moved to a Brand Account
Created [[personal-brand-content-plan]] in 01_Agency. Appended a dated update to [[sahas-ai-social-channel-status]] (YouTube now Yogesh Mohite | AI Automation, @yogeshmohiteai, Brand Account; primary-owner change earliest 2026-11-18). Notes created: 1, updated: 1. Agent: claude-code

## [2026-11-19] ingest | Social media manager built; Zernio approved; reference-reel analysis
Created [[sahas-social-media-manager]] in 03_Projects. Appended a dated update to [[personal-brand-content-plan]]. Notes created: 1, updated: 1. Agent: claude-code

## [2026-11-28] ingest | GitHub repo review index; social tools installed
Created [[github-repo-review-index]] in 04_Knowledge. Appended a dated update to [[sahas-social-media-manager]]. Notes created: 1, updated: 1. Agent: claude-code
