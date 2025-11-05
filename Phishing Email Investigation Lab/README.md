# SOC Phishing Email Analysis Report

**Title:** Phishing “Microsoft account unusual sign-in activity”  
**Analyst:** Marvellous Kayode  
**Date/Time (UTC):** 2025-11-05 05:00 UTC  

---

## Summary
A spoofed email pretending to be from Microsoft warned of “unusual sign-in activity.”  
It tries to make the user click “Report The User” or “Unsubscribe,” both linked to a malicious address  
(`mailto:media-protection@usual-assist.com`).  
A credential-phishing and email-harvesting attempt.

---

## Source Details
- **From (display):** Microsoft account team <no-reply@microsoft.com>  
- **Real sender / Return path:** bounce@nisihfjoz.co.uk  
- **Real domain:** xtbmondo.com  
- **To:** user@company.com  
- **SPF:** none  
- **DKIM:** fail  
- **DMARC:** fail  
- **Message-ID:** `<randomid@xtbmondo.com>`  
- **Origin IP / Domain:** 143.92.60.168 (xtbmondo.com)

---

## Email Content
- **Subject:** Microsoft account unusual sign-in activity  
- **Body summary:** Fake Microsoft alert claiming a suspicious login.  
  Urges the user to click a “Report The User” button. Poor grammar, no personalization.  
- **Attachments:** None  
- **Links:**  
  - "Report The User" → `mailto:media-protection@usual-assist.com`  
  - "Unsubscribe" → same  
  - Tracking pixel → `http://sefnet.net/track/open/...`

---

## Indicators of Compromise (IOCs)
| Type | Indicator | Notes |
|------|------------|-------|
| Domain | xtbmondo.com | Spoofed sender domain |
| Domain | nisihfjoz.co.uk | Used as return path |
| Email | media-protection@usual-assist.com | Attacker collection address |
| URL | http://sefnet.net/track/open/... | Tracking pixel host |
| IP | 185.172.110.55 | Hosting fake domain |

---

## Technical Analysis
- SPF/DKIM/DMARC all failed → definite spoofing.  
- Domain WHOIS unrelated to Microsoft.  
- Embedded tracking image reveals open events.  
- Links are **mailto:** not HTTPS → likely to collect user replies.  
- **TTPs:** Brand impersonation, social engineering, basic email spoofing.

---

## Impact / Risk
- **Target:** General organization users  
- **Impact:** Possible credential exposure or email validation to attacker  
- **Confidence:** High — confirmed phishing attempt  

---

## Actions Taken
- Email quarantined and removed from inboxes  
- Blocked sender domains (`xtbmondo.com`, `nisihfjoz.co.uk`)  
- Added IOCs to SIEM and mail-gateway filters  
- Notified affected user; advised password reset and 2FA  
- Reported sample to Microsoft and internal threat-intel share  

---

## Recommendations
- Enforce DMARC policy = `reject`  
- Continue user phishing-awareness training  
- Hunt for similar emails using the same subject or domains  
- Add detection rule for “Microsoft sign-in activity” templates  

---

## Evidence
- `.eml` file: `\SOC\Evidence\phish_microsoft_20251105.eml`  
- Screenshot: `\SOC\Screenshots\microsoft_phish_20251105.png`  
- Header log: `\SOC\Analysis\header_microsoft_phish.txt`
