# Goriber Chat & Call

**Live App:** [https://github.io](https://github.io)

A lightweight, peer-to-peer (P2P) browser voice calling web app built with WebRTC and PeerJS. It requires **no app installation**, **no user accounts**, and **no paid backend servers**, and is tuned specifically to stay clear and stable on slow Wi-Fi or weak mobile data connections.

## Features

- **Zero Setup & No Accounts:** Open the link, allow microphone access, share your temporary ID, and start talking.
- **Built for Slow Connections:**
  - **24 kbps Bitrate Cap:** Forces the Opus audio codec to prioritize voice clarity over high bandwidth.
  - **Single-Channel (Mono) Audio:** Cuts upload bandwidth in half compared to stereo audio.
  - **Built-in Audio Processing:** Enables browser-level echo cancellation, noise suppression, and auto-gain control.
- **Direct Peer-to-Peer Audio:** Voice streams travel directly between browsers without passing through a central media server.
- **100% Free Hosting:** Runs as a single static HTML file (`index.html`) on GitHub Pages.

## How to Use

1. Open [https://github.io](https://github.io) in a modern browser (Chrome, Safari, Firefox, Edge, or Brave) on both devices.
2. Tap **Allow** when prompted for microphone permission.
3. Device A taps **Copy My ID** and sends that ID to Device B.
4. Device B pastes the ID into the input box and taps **Call**.
5. Use **Mute Mic** anytime during the call to mute or unmute your microphone.

## Project Structure

- `index.html` — Complete single-file WebRTC voice calling app.
- `README.md` — Project documentation and usage guide.

## Troubleshooting

- **Microphone Error / Blocked:** Make sure you opened the page over `https://` and granted microphone permission in your browser's site settings.
- **Stuck on "Calling..." on Mobile Data:** Some mobile carriers use strict NAT firewalls that block direct P2P connections. If calls work on Wi-Fi but fail on cellular data, add a free TURN relay server (such as Cloudflare Calls or Metered.ca) to the `iceServers` array inside `index.html`.

## Tech Stack

- **HTML5 / CSS3 / Vanilla JavaScript**
- **WebRTC** (Browser media & Opus audio codec)
- **[PeerJS](https://peerjs.com)** (WebRTC wrapper & free public signaling server)
- **Google Public STUN Servers** (`://google.com`)
