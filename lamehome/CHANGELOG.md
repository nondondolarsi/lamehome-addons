# Changelog

## 0.3.0
- Remote access: your home at https://<id>.lamehome.app from anywhere, without port forwarding (Cloudflare Tunnel,
  set up automatically; Home Assistant's own login protects it). Pilot: needs an invite code in the settings.
- Your phone hears from Lame Home when your whole home goes offline (power, internet), and when it's back.
- The assistant works without an own OpenRouter key (through Lame Home, with a daily budget).

## 0.2.1
- Without an API key, updates, nightly device firmware, memory and habit counting still run (only the assistant needs it).

## 0.2.0
- First release from the repository: prebuilt images for aarch64 and amd64.
- Keeps its data when reinstalled (handover copy in /share/lamehome).
