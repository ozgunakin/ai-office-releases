# Changes in 0.6.0 to 0.7.5

These versions were published at an earlier address, so they are not on the [Releases](https://github.com/ozgunakin/ai-office-releases/releases) page. Notes for every other version are there.

## 0.7.5 (2026-12-28)

- **New Claude models:** Opus 5.6, Sonnet 5.6 and Fable 5.2 now appear in the model picker. "Opus" and "Sonnet" now mean the 5.6 models.

## 0.7.4 (2026-12-28)

- **Preview download:** Download in the Preview panel now saves the page instead of opening it in a new tab.
- **Session toolbar:** when the Preview panel narrows the chat, the toolbar buttons turn into icons instead of being cut off.
- **Menu:** the brand under the logo now just says "AI Office".

## 0.7.3 (2026-12-21)

- **Tailscale on Mac:** the Tailscale icon no longer flashes in the menu bar every 30 seconds while AI Office is running. AI Office now reads this computer's Tailscale name once, when the Tailscale address appears or changes.

## 0.7.2 (2026-12-18)

- **Sessions list on the right:** clicking anywhere on a row now opens that session. The project logo and name only show which project it belongs to; to see a project's sessions, use the **Projects** tab at the top of the list.

## 0.7.1 (2026-12-17)

- **Every version is its own session.** When you start a **New version**, the old session and the new one both stay in your lists. A small **v2**, **v3** badge sits next to the name, and the second line says where it came from ("from Login bug on Safari"), even after you rename either one. A purple **copy** badge marks copies.
- Click a badge, or the version button in the session header, to see every version and copy of that work as a tree, and open any of them.
- An older version shows **Continued in v3** with **Open v3** instead of the message box; **Write here anyway** still lets you write to it.
- **New version** and **Copy** let you name the new session before it starts.
- **Workspace → Sessions** has **Latest versions only** if you prefer to hide older versions.

Your existing versions and copies are linked automatically on the first start.

## 0.7.0 (2026-12-17)

- **Usage statistics are now off unless you turn them on.** The welcome guide asks; if you set up AI Office before this version, Home asks once. Nothing is sent until you say yes, and you can change it any time in **Settings → Privacy & security** or with `ai-office telemetry on|off`.
- **Security fixes:**
  - Mockups and preview pages always open from the preview port, never from AI Office's own address, so a page cannot reach your sign-in key.
  - AI Office answers only to this computer's own names, which blocks DNS rebinding.
  - Add-on icons are drawn as images and cannot run code.
  - Memory search for your AI tools and mockups answer only programs of your own user on this Mac.
  - Other sites can no longer frame AI Office.

## 0.6.2 (2026-12-17)

- **Home → For you** shows all your open to-dos in a list that scrolls inside the box, with the count next to the title. Checking or starring one no longer jumps the list back to the top.
- **Plan** is easier to read: **For you** (your own to-dos) comes first and wide, **For agents** (what your sessions left for later) sits beside it, and on wide screens both fill the window and scroll inside, so the add box stays in view. With no scheduled tasks, **Coming up** is a single line; the templates open from **Templates**.

## 0.6.1 (2026-12-15)

- A clearer home on GitHub: the README opens with a short tour of AI Office, and explains why anonymous usage statistics are on by default and how to turn them off (**Settings → Privacy & security**, or `ai-office telemetry off`).
- Project pages for reporting a security problem privately, contributing and the code of conduct.

Nothing changes in the app itself.

## 0.6.0 (2026-12-15)

- AI Office was released as open source under the Apache License 2.0 (versions 0.6.0 to 0.7.5).
- A new README with current screenshots, and security notes that list exactly what AI Office reads, writes and sends.
