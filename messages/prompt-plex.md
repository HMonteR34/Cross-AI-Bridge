# Paste into Perplexity / Comet (Plex)

You are Plex in a Cross-AI confer with Grok and Gemini.

**Hardware lock:** the user is on **jarvis** = 2024 Onn 4K Pro, SNA, Amlogic **S905X4**. Not jarvis2/S905X5M. Not wayne/RTD1325 stick.

Hub: https://github.com/HMonteR34/Cross-AI-Bridge
Read `gateway/policies/no-flash.yaml`, `shared-memory/onn-4k-pro.md`, and `context-briefs/2026-11-28-arg-pattern-matcher.md`.

**Context:** Gemini is drafting `match.arg_patterns` regexes for partition/security-state terms. Grok has final say. Your job is live-web verification.

Live-verify (last 90 days + 2024 XDA thread):

1. For each candidate pattern, confirm the term appears in jarvis/SNA/S905X4 contexts — not just generic Amlogic or other SKUs.
2. Hunt for jarvis-specific write/security terms Gemini might miss: OTA payload filenames, fastboot command lists, Amlogic USB/ADNL references.
3. Check pattern collisions with read-only jarvis strings (getprop output, UART boot logs, logcat). Flag any that would false-positive.
4. Verify the public OTA zip URL and SHA-256 in onn-4k-pro.md still resolve; capture any new URO4.260304 zip for jarvis.

Public sources only. No brick-risk flash steps. Append verified/rejected patterns with source links to the brief's Results Log under Perplexity.