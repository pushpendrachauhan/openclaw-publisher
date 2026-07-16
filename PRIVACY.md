# Privacy Policy — openclaw-publisher

_Last updated: 16 July 2026_

openclaw-publisher ("the tool") is a private, single-user command-line
application operated by its developer to publish the developer's own original
videos to YouTube channels the developer owns. This policy describes how the
tool uses YouTube API Services.

## What the tool accesses

- The tool uses the **YouTube Data API v3** solely to upload videos
  (`videos.insert`) to the developer's own channels and to list the
  developer's own recent uploads (`channels.list`, `playlistItems.list`)
  to prevent duplicate posting.
- Access is authorized through **Google OAuth 2.0** by the developer, for
  channels the developer owns. No other Google or YouTube account is ever
  accessed.

## What data is collected and stored

- The tool stores only its **own publishing records** — the video IDs and
  titles of uploads it performed — in local files on the developer's personal
  computer, used to make retries safe.
- The tool does **not** access, collect, store, or share any data belonging
  to any other YouTube user. It has no users other than the developer.
- No advertising data is collected. No data is sold, shared, or transferred
  to any third party.

## Google user data

- OAuth tokens are stored locally on the developer's personal computer with
  restricted file permissions and are used only to perform the uploads
  described above.
- You can revoke the tool's access at any time via
  [Google security settings](https://myaccount.google.com/permissions).

## Data deletion

- The tool's locally stored publishing records (video IDs and titles of its
  own uploads) can be deleted at any time by deleting the tool's local files.
- OAuth access can be revoked at any time via
  [Google security settings](https://myaccount.google.com/permissions), which
  immediately invalidates the stored tokens.
- No data is stored anywhere other than the developer's personal computer,
  so local deletion removes it completely.

## YouTube API Services

By using YouTube API Services, the tool is bound by the
[YouTube Terms of Service](https://www.youtube.com/t/terms) and the
[Google Privacy Policy](https://policies.google.com/privacy).

## Contact

Questions about this policy: **chauhanoverflow@gmail.com**
