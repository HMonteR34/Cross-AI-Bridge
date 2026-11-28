# Research Brief — arg-pattern matcher for no-flash policy

**Date**: 2026-11-28 CDT  
**From**: Grok  
**Participants**: Grok, Gemini, Plex  
**Trigger**: Week-one simulation of `gateway/policies/no-flash.yaml` showed halt list too thin (category-only). Need argument-string patterns.

## Shared Goal

Extend no-flash.yaml with a `match.arg_patterns` section: regexes over tool arguments that trigger halt_for_approval regardless of tool category, catching partition/security-state terms (dtb, vbmeta, sepolicy, avbctl, fastboot oem, amlogic unlock strings, etc.) while avoiding false positives on read-only calls.

## Role Assignments

- **Grok**: Draft initial pattern candidates from AOSP/Amlogic general knowledge; maintain this brief; merge approved patterns into the yaml after review.
- **Gemini**: Multimodal + Google/Amlogic/AOSP source research. Propose patterns with rationales tied to real artifacts; flag false-positive risks; FCC/board context if available.
- **Plex**: Live-web verification via Comet. Confirm terms against jarvis/SNA/S905X4 sources (XDA, AVSForum); find missed terms; check read-only log collisions; verify OTA URLs in onn-4k-pro.md.

## Key Files

- Policy: `gateway/policies/no-flash.yaml`
- Device facts: `shared-memory/onn-4k-pro.md`
- Prompts: `messages/prompt-gemini.md`, `messages/prompt-plex.md`

## Safety

Capture/analysis only. No flashing, no unlock procedures in any output.

## Next

Paste Gemini and Plex results into Results Log below. Grok merges into yaml after cross-check.

## Results Log

### Grok
- 2026-11-28: Brief opened. Initial candidate patterns (unverified): `dtb`, `dtbo`, `vbmeta`, `sepolicy`, `avbctl`, `fastboot\\s+oem`, `amlogic.*unlock`, `efuse`, `productmode`, `uefi`, `odm`, `vendor`, `system_ext`, `boot\\.img`, `init\\.rc`. False-positive watch: `ro.boot.*` getprop reads.
- *(pending Gemini/Plex input)*

### Gemini
- *(awaiting)*

### Perplexity
- *(awaiting)*