# Third-party notices

## FFmpeg

Video Maker makes reels with FFmpeg (https://ffmpeg.org), which runs as its own program next
to PostTropa. PostTropa does not include FFmpeg's code in its own; it starts the `ffmpeg`
program and reads the video it writes.

FFmpeg is free software. The builds PostTropa uses are licensed under the GNU General Public
License (GPL), because they include GPL parts such as the x264 video encoder.

### The merchant installer (Docker image)

The image installs Debian's `ffmpeg` package with `apt-get`.

- License: GNU GPL, version 2 or later (and the LGPL for some of its libraries). The full
  license and copyright text of each Debian package is in the image under
  `/usr/share/doc/<package>/copyright`.
- Source code: the exact package version is listed at the end of this file in the image
  (`/app/THIRD-PARTY-NOTICES.md`). Its source is on Debian's servers:
  https://sources.debian.org/src/ffmpeg/ and https://snapshot.debian.org/package/ffmpeg/.
  If you can't get it there, ask PostTropa support and we will send you the source for the
  version in your image, for at least three years after we last shipped that image.

### The hosted app (Vercel)

On Vercel, PostTropa runs the static FFmpeg 4.1 build from the npm package
`@ffmpeg-installer/linux-x64` (built by John Van Sickle), licensed under the GNU GPL,
version 3. Source: https://ffmpeg.org/releases/ffmpeg-4.1.tar.xz and
https://www.johnvansickle.com/ffmpeg/. That build is not part of the merchant installer image.

## Reel music

The music clips in the app's `assets/music` folder are cut from tracks released under CC0 1.0
(public domain dedication) on OpenGameArt.org. No credit is required; the tracks and authors
are listed in `assets/music/README.md` of the app.
