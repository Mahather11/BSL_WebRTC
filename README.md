# Huddle WebRTC

A no-login video calling demo built with Bonezegei Scripting Language (BSL), a WebSocket signaling server, and browser WebRTC. A room supports up to five participants in a peer-to-peer mesh.

## 1. Project Overview

This is a solo project.

- **Working mode:** Solo
- **Name:** `YOUR_NAME`
- **GitHub username:** `YOUR_GITHUB_USERNAME`

Replace the placeholders above with your name and GitHub username.

## 2. Setup & Installation Guide

### Prerequisites

- The Bonezegei/BZG tools (`bzg` and `bonezegei`) installed and available in your terminal.
- OpenSSL available on your `PATH` to generate a local TLS certificate.
- A modern browser with camera and microphone access.

Clone the repository and install its BZG dependencies from the repository root:

```bash
git clone https://github.com/Mahather11/BSL_WebRTC.git
cd BSL_WebRTC
bzg install
```

The server expects a certificate and private key at `cert/cert.pem` and `cert/key.pem`. Generate a self-signed certificate for local development:

**Bash / Git Bash**

```bash
mkdir -p cert
openssl req -x509 -newkey rsa:2048 -nodes -days 365 \
  -keyout cert/key.pem \
  -out cert/cert.pem \
  -subj "/CN=localhost" \
  -addext "subjectAltName=DNS:localhost,IP:127.0.0.1"
```

**PowerShell**

```powershell
New-Item -ItemType Directory -Force cert | Out-Null
openssl req -x509 -newkey rsa:2048 -nodes -days 365 `
  -keyout cert/key.pem `
  -out cert/cert.pem `
  -subj "/CN=localhost" `
  -addext "subjectAltName=DNS:localhost,IP:127.0.0.1"
```

The generated certificate is self-signed, so your browser may show a trust warning on the first visit. The `cert/` directory and PEM/key files are ignored by Git; do not commit your private key.

Start the application:

```bash
bzg run
```

Then open [https://localhost](https://localhost) and allow camera and microphone access. Keep the terminal running while you use the app.

## 3. WebRTC & WebSocket Implementation

### Signaling server

[`app.bzg`](app.bzg) keeps connected signaling client IDs in a BSL array and uses `sizeof(...)` for its count. The server:

- Admits up to five participants and sends a `full` response to later connections.
- Sends each accepted participant a `welcome` message with their ID and the existing peer IDs, and notifies existing participants with `peer-joined`.
- Removes disconnected IDs and broadcasts `peer-left`.
- Parses and serializes messages with BSL’s `parseJSON` and `stringifyJSON` helpers. Offers, answers, and ICE candidates are relayed only to the client named by `to`; the server adds `from` to identify the sender.

The server uses HTTPS/WSS on port 443 with the certificate files described above. The bundled browser client closes its signaling socket when it receives `full`.

### Browser mesh

[`public/index.html`](public/index.html) creates one `RTCPeerConnection` per remote participant in a `peers` object keyed by peer ID, plus an `iceQueues` object to hold candidates received before the matching remote description is set.

The newcomer initiates offers to the peers listed in `welcome`. Existing participants wait for those offers after receiving `peer-joined`. Each connection exchanges its offer, answer, and ICE candidates directly through the targeted signaling relay. Remote video tiles are added when tracks arrive and removed when a participant leaves.

## 4. UI Redesign

The browser app has a premium dark theme, a branded header with connection status and an active participant count, and a responsive video grid for one to five participants. Each tile has a dark rounded background and a name label.

The bottom control bar includes **Join Call**, **Leave Call**, **Mute/Unmute**, and **Camera On/Off** controls. Microphone and camera toggles use `MediaStreamTrack.enabled` and update their labels and appearance to show their current state.

## 5. Terminal Output Logs

Paste terminal screenshots showing dependency installation and server startup below.

<!-- Example: ![Terminal output](path/to/terminal-output.png) -->

## 6. Application Screenshots

Paste screenshots of the running call below.

<!-- Example: ![Live call](path/to/live-call.png) -->

## Notes

- No login or participant identity verification is required. Anyone who can reach the signaling endpoint may attempt to join the room.
- The demo configures a STUN server. Some network setups may also require a TURN server for reliable peer connections.
