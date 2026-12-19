# Tag Arena

Online multiplayer tag in the browser — no server needed, so it runs on GitHub Pages.

## How to play
1. Open the game, type your name and click **Create room**.
2. Share the 5-letter room code (or the **Copy invite link** button) with friends — up to 8 players.
3. The host picks a round length and clicks **Start game**.
4. One player is **IT** (red ring). Touch someone to pass it on.
5. When the clock runs out, whoever spent the **least time as IT** wins.

Controls: WASD / arrow keys, or on phones drag anywhere on the screen.

Rules: no freeze after a tag — the game never pauses. The new IT just can't tag the person who tagged them for 1.5 s (no instant tag-backs). IT moves slightly faster.

## How it works
- Single `index.html`, no build step.
- Players connect peer-to-peer with WebRTC via [PeerJS](https://peerjs.com). The free PeerJS cloud server is only used to find each other by room code.
- The room creator's browser is the host: it runs the tag rules and timer and streams positions to everyone (30×/s). Each player moves their own character locally, so your movement has zero lag; opponents are drawn smoothly ~100 ms behind using timestamped updates. If the host leaves, the room closes.
- **Relay fallback:** some networks (often school/college/office Wi-Fi) block the UDP traffic direct connections need. The game detects this and automatically plays through a free public relay ([shiftr.io](https://www.shiftr.io) public MQTT broker over secure WebSockets on port 443) instead. It works on those networks with a bit more lag (the HUD shows `relay`). Your own movement is still instant.
- Optional: for lower lag on blocked networks, add TURN credentials (e.g. metered.ca or Cloudflare) to `TURN_SERVERS` near the top of the script.

## Run locally
```
python3 -m http.server 8000
```
Then open http://localhost:8000 in two tabs.
