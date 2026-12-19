# Tag Arena

Online multiplayer tag in the browser — no server needed, so it runs on GitHub Pages.

## How to play
1. Open the game, type your name and click **Create room**.
2. Share the 5-letter room code (or the **Copy invite link** button) with friends — up to 8 players.
3. The host picks a round length and clicks **Start game**.
4. One player is **IT** (red ring). Touch someone to pass it on.
5. When the clock runs out, whoever spent the **least time as IT** wins.

Controls: WASD / arrow keys, or on phones drag anywhere on the screen.

Rules: a newly tagged player is frozen for 1.2 s, and can't tag the person who tagged them for 2 s (no tag-backs). IT moves slightly faster.

## How it works
- Single `index.html`, no build step.
- Players connect peer-to-peer with WebRTC via [PeerJS](https://peerjs.com). The free PeerJS cloud server is only used to find each other by room code.
- The room creator's browser is the host: it runs the game and streams positions to everyone else. If the host leaves, the room closes.
- Some strict networks (certain corporate / mobile carrier NATs) can block direct WebRTC connections. Adding a TURN server to the `new Peer(...)` config fixes that.

## Run locally
```
python3 -m http.server 8000
```
Then open http://localhost:8000 in two tabs.
