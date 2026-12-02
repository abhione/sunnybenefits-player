# Sunny branded Mux player

A small static watch page that plays any public Mux playback ID in Mux Player, with the Sunny Benefits logo in the footer in place of the hosted player.mux.com “Powered by Mux” mark.

## URL pattern

```
https://HOST/?playback-id=PLAYBACK_ID
https://HOST/?playback-id=PLAYBACK_ID&thumbnail-time=SECONDS
https://HOST/?playback-id=PLAYBACK_ID&thumbnail-time=SECONDS&title=Sunny%20for%20Elevance
```

Aliases: `playbackId`, `poster-time`, `thumbnailTime`, `posterTime`.

## Branding

- Logo: official wordmark from https://sunnybenefits.com/wp-content/themes/frankel-base/images/logo.svg (local copy: `sunny-logo.svg`)
- Accent: Sunny primary gold `#FDB913`
- Favicon: site icon from sunnybenefits.com (`favicon.png`) plus the SVG wordmark

## Mux Data

Mux Player reports views to the Mux Data environment of the playback ID automatically (no env key). This page sets `metadata-player-name` to `sunny-branded-player` and `metadata-page-type` to `watchpage` so those views can be filtered apart from player.mux.com.
