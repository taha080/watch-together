# YouTube Watch Together

Watch the same YouTube video at the same time with a friend anywhere in the world, and talk over voice chat while you watch. No camera, no face video — just the video, in sync, and your voices.

**Live demo:** https://taha080.github.io/watch-together/

## Features

- Create a room and get a short 6-character code to share
- Friend opens the same page, enters the code, and joins
- Play, pause and seek stay in sync on both sides
- Built-in voice chat (audio only, camera never opens)
- Mic mute, friend's voice volume control, and a "Sync" button
- Small text chat inside the room
- Works on laptop and mobile browsers

## How to use

1. Open the live demo link.
2. Paste a YouTube video link and press **Room banao** (Create room).
3. Send the 6-character room code to your friend.
4. Your friend opens the same link, enters the code, and joins.
5. Press play — the video runs in sync for both of you while you talk.

Use headphones on both sides so the video sound does not echo into the mic.

## Notes

- Some videos have embedding disabled by their owner, and some anime is region-locked; those videos will not play here. Most YouTube videos work.
- Voice chat is peer-to-peer (WebRTC via PeerJS); nothing is recorded or stored.

## Tech stack

- Single-file HTML/CSS/JavaScript, no build step
- YouTube IFrame Player API for playback and sync
- PeerJS (WebRTC data + audio) for room connection, sync messages and voice chat
- Hosted free on GitHub Pages
