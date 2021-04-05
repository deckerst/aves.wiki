# fijkplayer
As of v0.8.7, backed by `befovy/ijkplayer` & `befovy/FFmpeg ff4.0--ijk0.8.25--20200627--926`:
* ✔️ support content URIs
* ✔️ custom audio/video codec selection (unsupported XVID, AC3 by default)
* ✔️ can play if only the video or audio stream is supported
* ✔️ no edge smear
* ❌ crash when calling `seekTo` for some files (cf https://github.com/befovy/fijkplayer/issues/360, related to artwork stream) by default, but workaround by downgrading FFmpeg to `ff4.0--ijk0.8.20--20180704--001`

# flutter_ijkplayer
As of v0.3.5+1, backed by `CaiJingLong/ijkplayer` & `bilibili/FFmpeg ff3.4--ijk0.8.7--20180103--001`:
* ✔️ support content URIs (`DataSource.photoManagerUrl` from v0.3.6, but need fork to support content URIs on Android <Q)
* ✔️ custom audio/video codec selection (unsupported AC3 by default)
* ✔️ can play if only the video or audio stream is supported
* ❌ edge smear on some videos, depending on dimensions (dimension not multiple of 16?)
* ❌ unmaintained

# video_player
As of v0.10.8+2, backed by ExoPlayer:
* ❌ unsupported content URIs (by default, but trivial by fork)
* ❌ unsupported AVI/XVID, AC3
* ❌ cannot play if only the video or audio stream is supported

# brendan-duncan/image
As of v2.1.19:
* ❌ does not support TIFF with JPEG compression (issue #184)
* ❌ TIFF tile decoding is not public (issue #258)
