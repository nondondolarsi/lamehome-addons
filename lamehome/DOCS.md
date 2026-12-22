# Lame Home

Checks your home every few minutes, installs updates safely (backup first), learns your habits and gives you an
assistant that can set things up for you: in the Lame Home app or the sidebar.

## Setup
1. Start the add-on, then **Open web UI** (Home Assistant administrators only).
2. **Restart Home Assistant** there. It takes a minute or two; the page continues by itself and connects Lame Home.
3. **Show QR code**, scan it with your phone, sign in with your email and tap "Connect this home". The assistant is then
   included. You can skip this and do it later, or enter your own OpenRouter API key in the Configuration tab.
   Without either, checks, updates and notifications still work.

Lame Home is in the sidebar from then on. If the setup can't connect it: Settings → Devices & services →
**Lame Home discovered** → Configure.

## Your data
Everything stays in this add-on on your Home Assistant (part of your backups). The assistant sends what it
needs for an answer to the language model you configured.

## Phone and remote access
Open Lame Home in the sidebar → Activity → **Phone and remote access** → **Show QR code** (Home Assistant
administrators only). Scan it with your phone, sign in with your email and tap "Connect this home". Your home gets its own
address (`https://<id>.lamehome.app`), protected by your Home Assistant login, and the assistant is included.

- The QR code works once, for ten minutes, and only connects the home to an account. It doesn't open your home.
- Disconnect there or at https://app.lamehome.app. The address stops working at once.
- "Remote access" in the Configuration tab turns the connection off altogether.
- If Home Assistant allows login without a password from trusted networks, remote access stays off for safety.
- During the pilot, accounts are open to invited email addresses. An invite code under Configuration still works.
