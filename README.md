# PortSwigger Web Security Academy: Broken brute-force protection, multiple credentials per request (EXPERT)

**Difficulty:** Expert  
**Solved:** January 2026  
**Time taken:** 2 days of persistent grinding (2 late-night sessions debugging JSON arrays and response codes)

## Lab Overview
This lab hides a sneaky logic flaw in brute-force protection. Instead of blocking after N failed attempts, the app processes password arrays in JSON payloads as separate checks in one request — bypassing typical rate limits entirely.

**Goal:** Brute-force `carlos`'s password and access his account page.

**Key Insight:**  
Login submits JSON → Change `"password": "wrong"` to `"password": ["123456", "password", ..., "correct_one"]` → Server iterates internally → Successful login on match without per-attempt blocks.

## Solution Steps (High-Level – No Full Exploit Code Here)
1. Intercept login POST to `/login` (JSON body).
2. Send to Repeater.
3. Replace password string with array from candidate list.
4. Fire → Observe 302 redirect on success.
5. Refresh in browser → "My account" as carlos → Lab solved.

**Tools Used:** Burp Suite Professional (Repeater + Inspector), Kali Linux VM.

Shoutout to the old ways: manual analysis + creative payload crafting still beats automated noise sometimes. But forward view? AI-assisted fuzzing + deep payload inspection is the future.

Stay skeptical of "secure by default" auth flows. They rarely are.

#WebSecurity #PortSwiggerAcademy #BruteForceBypass #InfoSec
