This page lists common issues and their solutions for SummarizerX AI Reader.

⸻

❓ Floating Panel Does Not Appear
	•	Make sure the extension is installed and enabled in Chrome:
	•	Go to chrome://extensions/ and check if SummarizerX AI Reader is active.
	•	Try clicking the extension icon in the toolbar.
	•	If it still doesn’t open, check if the page type is supported:
	•	Note: chrome:// pages, extension pages, and PDF viewer do not allow content injection.

⸻

❓ Summary or Translation Is Empty
	•	Ensure you have a valid API key or are in trial mode.
	•	If using your own model, check that the endpoint URL and key are correct.
	•	Try switching to another model (OpenAI / DeepSeek) to confirm it’s not a provider issue.

⸻

❓ API Key Error
	•	Double-check that your API key is entered correctly in Settings.
	•	For custom models, confirm that your endpoint follows the OpenAI-compatible API format.
	•	If rate-limited, wait a few minutes and try again.

⸻

❓ Translation Does Not Show
	•	For right-click translation, make sure you selected text before using the menu.
	•	For full-page translation, check if the page allows dynamic content injection (some special web apps may block it).
	•	If translations appear but are not clear, try switching the output language in Settings.

⸻

❓ Hotkey Not Working
	•	Confirm your hotkey is set in Settings.
	•	Ensure it doesn’t conflict with an existing Chrome or system shortcut.
	•	Try resetting the hotkey to another key combination.

⸻

❓ Theme or Language Not Updating
	•	After changing theme (light/dark/auto), the panel should update immediately.
	•	After switching interface language (Chinese/English), all UI text should refresh instantly.
	•	If not, try closing and reopening the panel.

⸻

❓ Can’t Install or Load Extension
	•	If installing from the Web Store: restart Chrome and try again.
	•	If installing manually:
	•	Make sure the folder contains manifest.json at the top level.
	•	Do not load the ZIP file directly — unzip first.

⸻

📌 Still Need Help?
	•	Check the [Issues](https://github.com/mallocfeng/SummarizerX/issues) page on GitHub.
	•	Open a new issue if your problem is not listed.