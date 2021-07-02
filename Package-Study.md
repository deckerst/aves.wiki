# Video

## befovy/fijkplayer
As of v0.8.7, backed by `befovy/ijkplayer` & `befovy/FFmpeg ff4.0--ijk0.8.25--20200627--926`:
* ✔️ support content URIs
* ✔️ custom codec support (unsupported XVID, AC3 by default)
* ✔️ can play if only the video or audio stream is supported
* ❌ crash when calling `seekTo` for some files (cf [issue](https://github.com/befovy/fijkplayer/issues/360), related to artwork stream) by default, but workaround by downgrading FFmpeg to `ff4.0--ijk0.8.20--20180704--001`
* ❌ HW acceleration (disabled by default) yields edge smear / green bar for videos with non-16x dimension, cf [issue](https://github.com/flutter/flutter/issues/34642)
* ❌ HW acceleration codecs intermittently fail (e.g. `[OMX.Exynos.avc.dec] ERROR(0x8000100b)`) when seek-starting some videos (e.g. MP2TS with h264/HDPR)

## CaiJingLong/flutter_ijkplayer
As of v0.3.5+1, backed by `CaiJingLong/ijkplayer` & `bilibili/FFmpeg ff3.4--ijk0.8.7--20180103--001`:
* ✔️ support content URIs (`DataSource.photoManagerUrl` from v0.3.6, but need fork to support content URIs on Android <Q)
* ✔️ custom codec support (unsupported AC3 by default)
* ✔️ can play if only the video or audio stream is supported
* ❌ unmaintained
* ❌ HW acceleration (enabled by default) yields edge smear / green bar for videos with non-16x dimension, cf [issue](https://github.com/flutter/flutter/issues/34642)
* ❌ HW acceleration codecs intermittently fail (e.g. `[OMX.Exynos.avc.dec] ERROR(0x8000100b)`) when seek-starting some videos (e.g. MP2TS with h264/HDPR)

## solid-software/flutter_vlc_player
As of v6.0.1, backed by VLC:
* ❌ unsupported content URIs
* ✔️ extensive codec support
* ✔️ HW acceleration yields no edge smear / green bar
* ❌ based on `PlatformView` (virtual display), so: widget required for controller init, virtual display size limit, minSdkVersion 20
* ❌ large: release appbundle (for android-arm64) at 70 MB v. 22 MB with `fijkplayer` v. 16 MB with `video_player`

## video_player (flutter/plugins)
As of v2.1.1, backed by ExoPlayer & device codecs:
* ✔️ support content URIs (via `network` constructor)
* ❌ limited codec support (unsupported AVI/XVID, AC3, H.264 High?, unseekable FLV)
* ❌ cannot play if only the video or audio stream is supported
* ❌ HW acceleration (forced) yields edge smear / green bar for videos with non-16x dimension, cf [issue](https://github.com/flutter/flutter/issues/34642)

# Image

## brendan-duncan/image
As of v2.1.19:
* ❌ does not support TIFF with JPEG compression (issue #184)
* ❌ TIFF tile decoding is not public (issue #258)

## dnfield/flutter_svg
As of v0.22.0:
* ✔️ Dart-native rendering
* ❌ CSS support out of scope ([issue #105](https://github.com/dnfield/flutter_svg/issues/105), etc.)
* ❌ unsupported `currentColor` ([issue #31](https://github.com/dnfield/flutter_svg/issues/31))
* ❌ unsupported out of order defs/references ([issue #102](https://github.com/dnfield/flutter_svg/issues/102))
* ❌ limited support for %, mm or pt unit ([issue #110](https://github.com/dnfield/flutter_svg/issues/110))
