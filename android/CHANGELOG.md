## 3.0.1

* 16 KB page devices: every arm64-v8a and x86_64 library of FFmpegKit and FFmpeg now ends its read-only-after-load (RELRO) segment on a 16 KB boundary. Before, only the load segments were 16 KB aligned.
* A log line from an FFmpeg context that has no name callback is formatted with the default name instead of calling a null pointer.
* FFmpeg n9.1, built from sk3llo/ffmpeg-kit `76f7d04`. The licence notices name the `android-apple-9.1.1` tag.

## 3.0.0

* FFmpeg n9.1, stable: the `3.0.0-beta02` native libraries, unchanged. Their licence notices name the `android-apple-9.1` tag.

## 3.0.0-beta02

* A failing log or statistics callback no longer crashes the app (sk3llo/ffmpeg_kit_flutter#177). When the Java heap was full, or an app's callback threw an `Error`, the native callback thread aborted the process; now that one log line or statistics update is dropped and a warning goes to logcat.
* Smaller: the AAR leaves out 32-bit x86 and the armeabi-v7a build without NEON, which FFmpegKit never loaded. It ships arm64-v8a, armeabi-v7a (NEON) and x86_64.

## 3.0.0-beta01

* FFmpeg n9.1 (was n8.1.3), with FFmpeg 9's multi-threaded fftools, ported from FFmpegKitNext. The Java API is unchanged.
* HTTPS certificates are checked by default (FFmpeg 9): expired, self-signed and wrong-host certificates now fail, and GnuTLS checks against Android's system certificates. `-tls_verify 0` before an input's `-i` turns the check off for it.
* Removed `ffmpeg` options: `-vsync` (use `-fps_mode`), `-map_channel`, `-psnr`, `-top`, `-absf`, `-vbsf`, `-filter_script`, `-filter_complex_script`, `-qphist` and `-adrift_threshold`. `-copytb` is accepted but has no effect.
* Newer libraries, in the variants that include them: GnuTLS 3.8.14 with GNU Libtasn1 4.21.0, FreeType 2.15.0, HarfBuzz 15.2.0, OpenH264 2.7.0, snappy 1.3.1 and giflib 6.1.3.

## 2.3.0

* First release of the converter-gpl variant (sk3llo/ffmpeg_kit_flutter#166): FFmpeg n8.1.3 with the external encoders that converting between common audio and video formats needs: H.264 (x264 core 165), HEVC (x265 4.2), MP3 (LAME 3.100), Opus (1.6.1), Vorbis (libvorbis 1.3.7), VP8 and VP9 (libvpx 1.17.0) and WebP (libwebp 1.6.0), plus the dav1d 1.5.5 AV1 decoder. Licensed GPL-3.0-or-later.
* Its version matches the other variants' 2.3.0, which are built from the same FFmpeg source and build scripts.
* The AAR carries `LICENSES/`: the licence notices for FFmpeg, FFmpegKit and each third-party library in this variant. Apps don't package it.
