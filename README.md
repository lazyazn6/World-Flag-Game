# World Flag Championship

A live, mobile-friendly multiplayer flag tournament for 10–20 players. Uses 195 locally bundled flat SVG flags. **No npm install or third-party server packages required.**

## Start

Install Node.js 20 or later. In this folder, run:

```bash
node server.js
```

Open `http://localhost:3000` on the host laptop, select **Host a new game**, and share the room PIN or QR code.

**Important:** `localhost` only works on the host computer. For phones on the same Wi-Fi, visit `http://HOST-LAN-IP:3000` on the host to create the room so the generated join link uses that address. For phones on different networks, deploy this app to a public HTTPS Node.js hosting service. Set the host's public URL in the browser before creating the room. A QR image is requested from `api.qrserver.com`; if that service is blocked, players can type the join URL and room PIN instead. Host and player screens require a shared running Node server; opening `index.html` directly will not work.

## Gameplay

- Qualifying: 15 flags, top 6 advance.
- Wildcard: 5 flags for nonqualifiers, top 2 earn semifinal spots. Direct qualifiers play as audience members during wildcard.
- Semifinals: 10 flags, top 3 advance.
- Final: 10 flags, highest scorer wins.
- All other players continue answering for audience points.
- 15 seconds per question; correct answers earn 100 + up to 20 speed points.
- Host controls start, reveal, next, and reset. Questions auto-reveal when the 15 seconds expire.
- One response per player per question; no repeated flags in a session.

## Operational notes

This is an event prototype. Room state is stored in server memory and is lost if the server restarts. Players reconnect using a token saved in their browser; host credentials are saved in the host tab's session storage. Keep the host tab open and do not share its access. Room PINs are not intended to be security boundaries. For a public high-stakes event, add persistent storage, rate limiting, a proper host login, and monitoring.

Ties are broken by aggregate answer response time for that round, then join order. A live sudden-death tiebreaker is not implemented in this prototype.
