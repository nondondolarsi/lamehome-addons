# Lame Home

Checks your home every few minutes, installs updates safely (backup first), learns your habits and gives you an
assistant that can set things up for you: in the Lame Home app or the sidebar.

## Setup
1. Start the add-on. It adds its integration to Home Assistant; restart Home Assistant once.
2. Settings → Devices & services → **Lame Home discovered** → Configure.
3. Until the Lame Home cloud exists, the assistant needs an OpenRouter API key (Configuration tab).
   Without it, checks, updates and notifications still work.

## Your data
Everything stays in this add-on on your Home Assistant (part of your backups). The assistant sends what it
needs for an answer to the language model you configured.

## Remote access (pilot)
Enter your invite code under Configuration. Lame Home then creates your address (`https://<id>.lamehome.app`, shown
in the add-on log) and keeps it connected. Sign in there with your normal Home Assistant account. Turn
"Remote access" off to stop it. If Home Assistant allows login without a password from trusted networks, remote
access stays off for safety.
