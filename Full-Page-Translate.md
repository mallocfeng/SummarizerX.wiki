Full‑Page Translate

Last updated: {DT}

This page explains how the Full‑Page Translate feature works, how to use it effectively, and common tips and troubleshooting.

⸻

Overview

• What it does: Inserts translations inline below each paragraph as a blockquote, preserving the original text and layout.
• Non‑destructive: Original content remains visible; translations appear directly beneath.
• Toggle anytime: Use the same context menu item to switch between “Translate full page” and “Show original”.
• Per‑tab state: The toggle title tracks each tab independently (v2.0+).

⸻

How to Use

1) Right‑click on the page background (not on a link or image).
2) Choose “Translate full page (inline → English/Chinese)”.
3) Translations appear progressively under each paragraph with a gentle fade‑in.
4) To revert, right‑click again and choose “Show original (remove inline translations)”.

Tips
• You can switch the target language in Settings → Output Language (中文/English).
• For complex layouts (CSS Grid), the extension attempts to align inserted translations with the original elements.
• If you only need a small portion translated, use selection translate (right‑click after selecting text).

Technical Notes

• Per‑Tab Menu State (v2.0+): The context menu title is updated on tab activation, window focus changes, and page load completion.
• Progressive rendering: Each translated block appears with a small staggered delay to avoid layout jank.
• Restore logic: Removing all inserted translation blocks also restores any paragraph margin adjustments.

⸻

Troubleshooting

• The menu shows “Show original” on a new tab: Switch tabs once or wait for load; in v2.0+ this is handled automatically per‑tab.
• Nothing happens on click: Some special pages (chrome://, extension pages, PDF viewer) do not allow content scripts.
• Performance: Very long pages translate in batches; wait for the progressive reveal to finish.
