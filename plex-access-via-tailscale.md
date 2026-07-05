# Accessing the Plex Server via Tailscale

> The Plex server is behind CGNAT (no public port), so access is over **Tailscale** —
> a free, secure app you install once. After that, Plex works like normal. Setup is a
> one-time ~5 minutes.

---

## First — which devices work
This needs the **Tailscale app**, which only runs on certain devices:

| Works ✅ | Doesn't work ❌ |
|---|---|
| iPhone / iPad / Android phone & tablet | **Roku** (no Tailscale app) |
| Windows / Mac / Linux (Plex in a browser or app) | **Smart-TV built-in Plex apps** (Samsung, LG, etc.) |
| **Apple TV**, **Android TV / Google TV**, **Amazon Fire TV** | Game-console Plex apps |

If your main TV is a **Roku or a smart-TV app**, use a **phone, computer, Apple TV, or
Fire TV** instead (or cast from your phone).

---

## What you'll need
- A free **Plex account** (you'll get an email invite to the shared libraries).
- The free **Tailscale app** on each device you'll watch on.
- A supported device from the list above.

---

## Setup (one time)

**1. Accept the Tailscale invite.** The owner sends you a **Tailscale invite link** — open
it, sign in (Google / Microsoft / GitHub / email, free), and accept. This gives your
devices a private, encrypted path to the server. It does **not** route your normal
internet — only the connection to the server.

**2. Install & turn ON Tailscale** on each device you'll watch on:
- Phone/tablet: App Store / Google Play → "Tailscale"
- Computer: https://tailscale.com/download
- Apple TV / Android TV / Fire TV: the device's app store → "Tailscale"

Open it, sign in, and make sure it says **Connected**. Leave it on — it's lightweight.

**3. Accept the Plex invite & sign in.** Accept the **Plex** library-share email, then
install **Plex** (App Store / Google Play / https://plex.tv/downloads) and sign into your
Plex account.

**4. Watch.** With Tailscale **on** and Plex signed in, the server should appear in your
Plex app automatically. Pick a library and play. (If it doesn't show up, open the server
address the owner gives you in a browser to confirm you can reach it, then restart Plex.)

---

## Troubleshooting
- **Server missing / "unavailable"?** → Make sure **Tailscale is ON** (open the app; it
  should say Connected). This is the #1 cause — most issues are just Tailscale toggled off.
- **Buffering / low quality?** → The stream comes from the owner's home internet, so it
  depends on their upload speed. Lower the playback quality in Plex if needed.
- **New device?** → It needs Tailscale installed + on, signed into the same account.
- **Still stuck?** → Tell the owner which device you're on and exactly what you see.
