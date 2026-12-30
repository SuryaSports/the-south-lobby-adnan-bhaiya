# The South Indian Lobby: Telegram redirect page

Blank white page, no build step: only `index.html`.

It opens Telegram by itself as soon as MetaTrack has made the visitor's personal invite link, after 0.4 s at the earliest and 4 s at the latest.

Settings are at the top of `index.html`. The page sends only `PageView` (once `PIXEL_ID` is filled in). MetaTrack sends `Subscribe` from the server for each real join request, so never add Subscribe in the page or as a Meta rule.

Never commit a Conversions API token here: this repo is public.
