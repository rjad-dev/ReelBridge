# ReelBridge

**Your media. Your network. Your TV.**

LanFlix is a personal media streaming platform that allows you to play movies, videos, music, and other media stored on your laptop directly on your Android Smart TV over your local network.

Instead of screen mirroring or traditional casting, LanFlix uses direct media streaming, allowing your TV to handle playback and decoding natively.

## Features

- **Direct Streaming:** Stream media directly from your laptop to your Android TV without screen mirroring.
- **Device Pairing:** Connect your TV using a simple pairing code.
- **Media Library:** Browse and access media files stored on your laptop.
- **Native Playback:** Use Android Media3 (ExoPlayer) for smooth playback.
- **Seeking Support:** Support HTTP Range Requests for seeking and resuming playback.
- **Subtitle Support:** Play videos with external and embedded subtitles.
- **Format Compatibility:** Optional FFmpeg-based transcoding for unsupported media formats.
- **Local Network:** Stream media without uploading files to external servers.

## Tech Stack

| Technology | Purpose |
|---|---|
| Node.js + TypeScript | Local media server and streaming APIs |
| React + TypeScript | Laptop web dashboard |
| Kotlin | Native Android TV application |
| Jetpack Compose for TV | TV interface and navigation |
| Android Media3 | Media playback |
| FFmpeg | Media transcoding |
| HTTP Range Requests | Efficient video streaming |
| SQLite | Local application metadata |

## Architecture

```text
              LAPTOP
        ┌──────────────────┐
        │  React Dashboard │
        └────────┬─────────┘
                 │
        ┌────────▼─────────┐
        │ Node.js Server   │
        │                  │
        │ Media Library    │
        │ Pairing Manager  │
        │ Streaming Engine │
        │ FFmpeg           │
        └────────┬─────────┘
                 │
           Local Network
                 │
        HTTP Range Streaming
                 │
        ┌────────▼─────────┐
        │   Android TV     │
        │                  │
        │ Kotlin App       │
        │ Media3 Player    │
        └──────────────────┘
```

## How It Works

1. Start the LanFlix media server on your laptop.
2. Open the web dashboard and configure your media folders.
3. Generate a temporary pairing code.
4. Open LanFlix on your Android TV and connect using your laptop's server address and pairing code.
5. Browse your media library and start streaming directly to your TV.

## Project Structure

```text
lanflix/
├── server/       # Node.js media server
├── dashboard/    # React web dashboard
├── android-tv/   # Native Android TV application
└── README.md
```

## Development Status

🚧 Under active development.

The initial goal is to establish reliable local-network streaming, device pairing, and native Android TV playback before introducing advanced media management and transcoding features.

## Vision

Build a lightweight, self-hosted alternative to traditional casting solutions, where your laptop acts as a personal media server and your TV becomes the playback device.

**No screen mirroring. No unnecessary cloud uploads. Just direct media streaming.**
