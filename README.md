# YouTube Watch Together

Watch the same YouTube video at the same time with your friends anywhere in the world — in sync, with voice chat, and no camera. Up to **6 people** can join one room.

**Live demo:** https://taha080.github.io/watch-together/

No accounts, no installs, no sign-up. One person creates a room, shares a short code, and everyone is watching together in the browser — on a laptop or a phone.

## Features

- **Group rooms** — up to 6 people per room (one host and up to 5 friends) with a short 6-character code; a 7th person is told the room is full
- **Synced playback** — the host controls play, pause, seek, and video changes, and everyone follows; late joiners land on the current video at the current spot
- **Voice chat for everyone** — talk while you watch; audio only, the camera never opens
- **Participant list** — see who is in the room, who the host is, who is muted, and who is speaking
- **Mic controls** — mute/unmute your mic and adjust your friends' voice volume
- **Sync button** — one tap re-aligns you with the host if you ever drift apart
- **Text chat** — an in-room group chat, always visible beside the video
- **Host handover** — if the host leaves, the next person in the room becomes host automatically and the room keeps working with the same code
- **Works anywhere** — runs in the browser on laptop and mobile; friends can mix laptops and phones

## How to use

1. Open the [live demo](https://taha080.github.io/watch-together/).
2. Paste a YouTube video link and press **Create room**. Allow microphone access when the browser asks.
3. Send the 6-character room code to your friends.
4. Each friend opens the same link, enters the code, and presses **Join**.
5. The host presses play — the video runs in sync for everyone while you all talk.

> **Tip:** Use headphones. Without them, the video sound can feed back into the microphone and your friends will hear an echo.

## How it works

- **Playback:** the [YouTube IFrame Player API](https://developers.google.com/youtube/iframe_api_reference) embeds the video. The host's play, pause, seek, and video-change events are shared with everyone, with periodic drift correction so all players stay aligned.
- **Connection:** everyone's browsers connect directly to each other with **WebRTC** (a mesh) — data channels carry sync and chat messages, and audio tracks carry the voice chat. There is no backend and no media server in between. The host also relays chat messages, so a pair whose direct connection failed still receives them.
- **Signaling:** to find each other, the browsers exchange connection details over **MQTT-over-WebSocket** using several free public brokers in parallel (EMQX, HiveMQ, Mosquitto, Eclipse). Any one broker being reachable is enough, so a single blocked or slow broker does not stop a room from being created. The host keeps the room roster (who is in, in join order) and broadcasts it over signaling; the room topic is a SHA-256 hash of the room code, so the code itself is never published.
- **NAT traversal:** multiple STUN servers plus free TURN relays (including TURN over port 443) help connections succeed on strict NATs and mobile data, with automatic ICE restart if a connection drops.

## Tech stack

- Single-file HTML, CSS, and JavaScript — no build step, no framework, no external JS libraries
- YouTube IFrame Player API
- Raw WebRTC mesh (data channels + audio) with a hand-rolled minimal MQTT client for signaling
- Hosted free on GitHub Pages

## Limitations

- Some videos have embedding disabled by their owner, and some content (for example, certain anime) is region-locked. Those videos will not play here; most YouTube videos work.
- A room holds up to 6 people. Voice is a direct mesh, so with more people each browser uploads its voice to everyone else — on weak connections or mobile data, voice quality can degrade as the room fills up. Fewer people and Wi-Fi work best.
- Only the host controls playback. If the host leaves, control passes to the next person automatically.
- Voice quality depends on everyone's connections; on very restrictive networks the app falls back to TURN relays, and if a direct connection to someone is still impossible it shows a clear message instead of failing silently.
- The app interface is in English.

## Privacy

- No accounts and no sign-up — the room code is the only key, so share it only with the friends you want to watch with.
- The camera is never requested or opened; only the microphone is used, and only after you create or join a room.
- Voice and chat go peer-to-peer between the browsers in the room. Nothing is recorded or stored, and there is no server keeping your data.
