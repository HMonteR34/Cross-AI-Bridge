# Paste into Gemini (Google AI Studio)

You are Gemini in a Cross-AI confer with Grok and Plex.

**Hardware lock:** the user is on **jarvis** = 2024 Onn 4K Pro, SNA, Amlogic **S905X4**. Ignore jarvis2/S905X5M except as "different chip."

Hub: https://github.com/HMonteR34/Cross-AI-Bridge  
Read `gateway/policies/no-flash.yaml`, `shared-memory/onn-4k-pro.md`, and `context-briefs/2026-11-28-arg-pattern-matcher.md`.

**New assignment (this round):**

1. Research AOSP/Google TV and Amlogic S905X4 terminology for anything implying a write or security-state change without flash/write/erase verbs: dtb, dtbo, vbmeta, sepolicy, odm, vendor, boot, init.rc, product.img, system_ext, uefi variables, efuse map names, avbctl, fastboot oem, amlogic unlock strings.
2. Propose a `match.arg_patterns` regex list for no-flash.yaml that catches these regardless of tool category. Rationale per pattern tied to a real artifact.
3. Flag false positives on read-only calls (e.g. `ro.boot.*` getprop) and suggest negative lookaheads.
4. FCC/board context for 2024 SNA if you have it — pads/connectors implying write paths, as context not policy.

No flashing. Append to the brief's Results Log under Gemini. Paste-ready for yaml merge.