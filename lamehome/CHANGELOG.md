# Changelog

## 0.7.2
- Setting up on the phone itself: the button to go on comes before the QR code.
- The "Lame Home" link on this page leads to the step-by-step setup.

## 0.7.1
- Ready for the Lame Home app for iPhone (in testing).
- Activity says so when the add-on can't be reached.

## 0.6.2
- Restarting Home Assistant no longer counts as "the device is back": muted devices stay muted, and you don't get the same
  message again.

## 0.6.1
- Unplugged something on purpose? "Mute until it's back" on its message keeps Lame Home quiet about it. Once the device is
  back, it is watched again as usual. Muted devices are listed under Activity.

## 0.6.0
- Setup page: start the add-on and "Open web UI". It restarts Home Assistant once (after your OK), connects Lame Home by
  itself and shows the QR code for your phone.
- A device that can't be reached is one message now, not one for each of its values.
- The temperature on Home comes from thermostats and real thermometers only. Sensors that just
  report their own chip's temperature (door, water, simple motion sensors) no longer count.

## 0.5.0
- Connect your home with a QR code: Lame Home → Activity → "Phone and remote access". Scan, sign in with your email,
  done. No invite code needed; your home gets its own address only once you connected it.
- Homes with an invite code keep working as before, and can be connected to an account too (same address).
- Disconnect at any time, here or at https://app.lamehome.app.

## 0.4.1
- Smaller download, and no registry login needed any more.

## 0.4.0
- Your own home screen: below the overview, put what you want to see (rooms, single devices, temperatures,
  doors, heating with − / +, scenes, people, graphs). Tap "Edit" to drag, resize, remove and add.
- Or just ask the assistant: "add the living room temperature to my home", "put the front door at the top".
  Every change can be undone.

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
