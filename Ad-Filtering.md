Ad Filtering (beta)

This page explains the built‑in Ad Filtering capability introduced in v2.0. It focuses on safe, site‑scoped filtering designed to minimize side effects.

⸻

Overview

• Cosmetic rules (ABP‑style element hiding) from popular lists are applied per‑site to remove common ad containers.
• A Cookie Notice Hiding category is available (includes EasyList Cookie General Hide).
• Session‑scoped site packs (news/portals) reduce video ads by redirecting certain ad modules to safe no‑op stubs and blocking ad SDKs only when initiated from those sites.

⸻

Enable & Configure

1) Open Settings → Ad Filtering tab
2) Toggle Ad Filtering on
3) Choose lists:
   • EasyList, EasyPrivacy, Fanboy’s (and related regional lists)
   • Cookie Notice Hiding
4) Strength: Low / Medium / High
   • Low = conservative (skips placeholder collapsing)
5) Sync rules:
   • Checked lists auto‑sync once
   • You can also trigger manual “Sync” per list

⸻

Video Ads (Site Packs)

For major news/portal sites (NYTimes, CNN, Reuters, Bloomberg, Guardian, Yahoo, CNET):
• Safely redirect ad modules to local stubs (e.g., IMA loader) to avoid breaking players
• Block GPT/Amazon/Media.net when the initiator is the specific site
• Session rules: loaded only while a tab of the site is open; removed automatically when you leave

NYTimes (safer pre‑roll filtering in v2.0.6):
• Limit to DoubleClick/Google Ads/gampad
• Remove IMA override
• Improved auto‑skip behavior

⸻

Notes & Limits

• Rules are stored locally; no browsing data is uploaded.
• Filtering is per‑site and conservative by default to avoid false positives.
• Some sites continuously change their ad stack; site packs are updated over time.
• If a page looks broken, reload or temporarily disable filtering for that site.

⸻

Troubleshooting

• After changing lists/strength, click Sync and refresh the page.
• If video playback fails on a site pack page, reload; rules are session‑scoped and will reset when you close the tab.
• File an issue with the URL and a brief description if a site regresses.

