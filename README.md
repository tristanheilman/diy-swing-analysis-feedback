# DIY Swing Analysis – Public Issue Tracker

This repository is used **only for tracking bugs, feature requests, and feedback** for the DIY Swing Analysis desktop app.

The actual application code lives in a separate private repository. Use this repo to report problems, request improvements, or share ideas.

---

## What is DIY Swing Analysis?

DIY Swing Analysis is a local-first golf swing analyzer:

- Uses computer vision (pose estimation) to extract swing metrics.
- Provides AI-powered coaching feedback using your own Claude API key.
- Processes video **entirely on your machine** – no uploads, no accounts, no subscription.

You can find:

- **Website / landing page:**  
  `https://tristanheilman.github.io/diy-swing-analysis/`
- **Releases / downloads:**  
  See the Releases page on the main project (linked from the website).

---

## How to Report a Bug

Click **Issues → New issue** and include:

1. **Title**  
   Short summary, e.g. `Mac: app crashes after analyzing second video`.

2. **Environment**

   - OS: (e.g. macOS 14.4, Apple Silicon / Intel, or Windows 11)
   - App version: (e.g. `v1.2.0` from the About screen or release name)
   - GPU (optional): if you think it’s relevant

3. **Steps to reproduce**

   Be as specific as possible:

   1. What you clicked or selected (e.g. “Import swing”, then chose `7i_range.mp4`).
   2. What settings you used (if any).
   3. What happened next.

4. **Expected vs. actual behavior**

   - Expected: what you thought should happen.
   - Actual: what actually happened (include any error messages).

5. **Attachments (optional but very helpful)**

   - Screenshots of the UI, especially error dialogs.
   - Small sample swing video (if you’re comfortable sharing).
   - Logs if the app provides them.

> Please avoid posting full personal information or API keys in issues.

---

## How to Request a Feature

For feature ideas or UX improvements, open a **Feature request** issue and include:

1. **Problem / motivation**

   - What are you trying to do?
   - What feels cumbersome or missing right now?

2. **Proposed solution**

   - Describe the feature or change you’d like to see.
   - If relevant, mention other apps/tools that do something similar.

3. **Nice-to-have details**

   - Rough priority (nice-to-have vs. critical for you).
   - Any mockups or sketches (optional).

Examples:

- “Let me save and compare two swings side by side.”
- “Add an overlay to show a reference pro swing.”
- “Allow left-handed mode.”

---

## Known Limitations (Current Versions)

Before filing an issue, be aware of some current limitations:

- Optimized primarily for **right-handed golfers**.
- Works best with a **single golfer in frame** and a **stable camera**.
- Claude integration requires your own **Claude API key**.
- Results may vary with very low frame rate or heavily compressed videos.

If your concern falls within one of these, still feel free to open an issue — it helps prioritize what to tackle next.

---

## Security & Privacy

This repository is public, so:

- Do **not** post API keys, access tokens, or secrets.
- Do **not** share videos or screenshots you’re not comfortable making public.
- If you believe you’ve found a security-related issue (e.g. something that might leak data), describe it at a high level and we can coordinate details privately.

---

## Thanks

DIY Swing Analysis is a side project. Thoughtful bug reports and feature requests go a long way toward making it better. Thanks for taking the time to share feedback and help improve the tool.
