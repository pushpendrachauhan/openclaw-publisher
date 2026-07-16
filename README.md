# openclaw-publisher

openclaw-publisher is a **private command-line tool** that uploads its owner's
original short-form videos to YouTube channels owned by the same person, using
the YouTube Data API v3 (`videos.insert`), and verifies its own uploads
(`channels.list`, `playlistItems.list`) to prevent duplicate posting.

- It is **not distributed, sold, or offered as a service**.
- It has **no third-party users** — the developer is the only user.
- It accesses **only the owner's own YouTube channels**, authorized via OAuth.

This repository exists to provide public documentation and the privacy policy
for the YouTube API Services compliance audit. See [PRIVACY.md](PRIVACY.md) and [TERMS.md](TERMS.md).

Contact: chauhanoverflow@gmail.com
