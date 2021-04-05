Aves plays videos thanks to `FFmpeg`, via the `fijkplayer` and `ijkplayer` projects. These projects are forked to customize the FFmpeg build configuration:
* `ijkplayer`: https://github.com/deckerst/ijkplayer-befovy/tree/aves
* `fijkplayer`: https://github.com/deckerst/fijkplayer/tree/aves

# FFmpeg Build Configuration
```
External libraries:
openssl			xlib			zlib

External libraries providing hardware acceleration:
v4l2_m2m

Libraries:
avcodec			avformat		swresample
avfilter		avutil			swscale

Programs:

Enabled decoders:
aac			h263p			mp3on4
aac_latm		h264			mp3on4float
ac3			hevc			mpeg4
ac3_fixed		mjpeg			vp6
flac			mp3			vp6a
flv			mp3adu			vp6f
h263			mp3adufloat		vp8
h263i			mp3float		vp9

Enabled encoders:
mjpeg			png

Enabled hwaccels:

Enabled parsers:
aac			h263			mpegaudio
aac_latm		h264			mpegvideo
ac3			hevc			vp9
flac			mpeg4video

Enabled demuxers:
aac			flv			mov
ac3			hevc			mp3
avi			loas			mpegps
concat			m4v			mpegts
data			matroska		mpegvideo
flac			mjpeg			webm_dash_manifest

Enabled muxers:
mov			mp4

Enabled protocols:
async			file			ijkmediadatasource
cache			ijkhttphook		ijksegment
concat			ijkio			ijktcphook
crypto			ijklongurl		pipe
data

Enabled filters:

Enabled bsfs:
aac_adtstoasc		h264_redundant_pps	null
extract_extradata	hevc_metadata		vp9_raw_reorder
filter_units		hevc_mp4toannexb	vp9_superframe
h264_metadata		mpeg2_metadata		vp9_superframe_split
h264_mp4toannexb	mpeg4_unpack_bframes

Enabled indevs:

Enabled outdevs:

License: LGPL version 2.1 or later
```

# FFmpeg Library Versions
* FFmpeg       : ff4.0--ijk0.8.20--20180704--001
* libavutil    : 56.14.100
* libavcodec   : 58.18.100
* libavformat  : 58.12.100
* libswscale   : 5.1.100
* libswresample: 3.1.100
