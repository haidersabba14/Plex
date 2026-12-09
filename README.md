# HAIDER PLEX ULTIMATE

A responsive, installable personal media-library web app for videos you own or are authorized to access.

## Included in this build
- Add local video files from your device.
- Store video blobs and library records in IndexedDB.
- Movies and series/episode labels, including season and episode numbers.
- Edit title, year, genre, description and personal rating.
- Search titles, genres and descriptions.
- Filter by media type, watched status and favorites.
- My List / favorites.
- Continue watching and resume playback from saved progress.
- Mark items watched or unwatched.
- In-browser video playback.
- Load external subtitle files (WebVTT is the most compatible format).
- Export library metadata as JSON (video files are not included).
- Responsive layout and offline app-shell caching through a service worker.

## Deploy
Enable GitHub Pages: **Settings → Pages → Deploy from a branch → main → /(root)**.

## Current limitations
This is still a browser-local application. Video files are stored in the browser's IndexedDB on the device that imported them. Clearing browser site data can delete that local library. Exporting JSON backs up metadata only, not the video files.

Not included yet: server-side accounts, multi-device sync, remote streaming, hardware transcoding, automatic movie/TV metadata and artwork matching, cloud storage, DLNA/Chromecast/AirPlay integrations, native iOS IPA or Android APK builds. Those need a real backend/home media server and platform-specific clients. GitHub Pages is static hosting, not a media server. A no-subscription remote setup is most realistic with a home server you control; cloud bandwidth and storage are rarely unlimited and free.
