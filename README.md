# YouTube Watch Together

Watch the same YouTube video at the same time with a friend anywhere in the world — in sync, with voice chat, and no camera.

**Live demo:** https://taha080.github.io/watch-together/

No accounts, no installs, no sign-up. One person creates a room, shares a short code, and both of you are watching together in the browser — on a laptop or a phone.

## Features

- **Room codes** — create a room and get a short 6-character code to share with your friend
- **Synced playback** — play, pause, and seek stay in sync on both sides
- **Voice chat** — talk while you watch; audio only, the camera never opens
- **Mic controls** — mute/unmute your mic and adjust your friend's voice volume
- **Sync button** — one tap re-aligns both players if they ever drift apart
- **Text chat** — a small in-room chat as a backup if the mic is not working
- **Works anywhere** — runs in the browser on laptop and mobile; one of you can be on a laptop and the other on a phone

## How to use

1. Open the [live demo](https://taha080.github.io/watch-together/).
2. Paste a YouTube video link and press **Room banao** (Create room). Allow microphone access when the browser asks.
3. Send the 6-character room code to your friend.
4. Your friend opens the same link, enters the code, and presses **Join karo** (Join).
5. Press play — the video runs in sync for both of you while you talk.

> **Tip:** Use headphones on both sides. Without them, the video sound can feed back into the microphone and your friend will hear an echo.

## How it works

- **Playback:** the [YouTube IFrame Player API](https://developers.google.com/youtube/iframe_api_reference) embeds the video; play, pause, and seek events are shared between the two browsers so both players stay aligned, with periodic drift correction.
- **Connection:** the two browsers connect directly with **WebRTC** — a data channel carries sync and chat messages, and an audio track carries the voice chat. There is no backend and no media server in between.
- **Signaling:** to find each other, the browsers exchange connection details over **MQTT-over-WebSocket** using several free public brokers in parallel (EMQX, HiveMQ, Mosquitto, Eclipse). Any one broker being reachable is enough, so a single blocked or slow broker does not stop a room from being created. The room topic is a SHA-256 hash of the room code, so the code itself is never published.
- **NAT traversal:** multiple STUN servers plus free TURN relays (including TURN over port 443) help the connection succeed on strict NATs and mobile data, with automatic ICE restart if the connection drops.

## Tech stack

- Single-file HTML, CSS, and JavaScript — no build step, no framework, no external JS libraries
- YouTube IFrame Player API
- Raw WebRTC (data channel + audio) with a hand-rolled minimal MQTT client for signaling
- Hosted free on GitHub Pages

## Limitations

- Some videos have embedding disabled by their owner, and some content (for example, certain anime) is region-locked. Those videos will not play here; most YouTube videos work.
- A room is built for two people: one host and one guest.
- Voice quality depends on both connections; on very restrictive networks the app falls back to TURN relays, and if a direct connection is still impossible it shows a clear message instead of failing silently.
- The app interface is in Roman Urdu.

## Privacy

- No accounts and no sign-up — the room code is the only key, so share it only with the person you want to watch with.
- The camera is never requested or opened; only the microphone is used, and only after you create or join a room.
- Voice and chat go peer-to-peer between the two browsers. Nothing is recorded or stored, and there is no server keeping your data.
