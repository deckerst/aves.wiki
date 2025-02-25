# With `media_kit`

## Instructions

You can create your own builds for libmpv + FFmpeg + media_kit by:
1. Fork https://github.com/media-kit/libmpv-android-video-build & enable GitHub actions.
2. Modify the FFmpeg [`configure` step](https://github.com/media-kit/libmpv-android-video-build/blob/42772c7c856ec17def6e94cb818058d19a9c6bef/buildscripts/scripts/ffmpeg.sh#L31-L202), especially `--enable-decoder`, `--enable-demuxer` & `--enable-parser`.
3. The GitHub actions will compile the project(s) & resulting binaries will be automatically uploaded as release & artifact.
4. Remove `media_kit_libs_android_video` from `pubspec.yaml`.
5. Bundle your *.jar(s) with your application by modifying `build.gradle`, [something like this](https://github.com/alexmercerind/media_kit/blob/6d0f0401b8d87596a6167fd629912cff92003edc/media_kit_libs_android_video/android/build.gradle#L50-L224).
