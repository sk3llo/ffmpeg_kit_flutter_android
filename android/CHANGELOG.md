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

* FFmpeg n8.1.3. FFmpeg and every third-party library are now built from source at pinned versions, most of them upgraded. `LICENSES/NOTICE.txt` in the AAR lists each library with its version and source.
* Adds Chromaprint 1.6.2, libaom 3.15.3, OpenH264 2.6.0, OpenSSL 3.5.9, SRT 1.5.7 and Tesseract 5.5.4 (with Leptonica 1.87.0, GIFLIB 5.2.2, libjpeg-turbo 3.2.1 and LibTIFF 4.7.2), so full now has every library the iOS and macOS full builds have.
* FreeType 2.14.3 and libwebp 1.6.0 replace 2.13.0 (CVE-2025-27363) and 1.3.1 (CVE-2023-4863).
* GnuTLS 3.8.13 replaces 3.8.9.
* Rotation set with `-display_rotation`, `-display_hflip` and `-display_vflip` is now applied, and FFprobe reports each stream's side data again.
* Video with no colour information is no longer tagged as RGB when encoded.
* x86_64: FFmpeg's own x86 assembly is now built in; it was left out before.
* The AAR carries `LICENSES/`: the licence notices for FFmpeg, FFmpegKit and each third-party library in this variant. Apps don't package it.

## 2.2.3

* No library changes: the native libraries are byte-identical to the previous release (FFmpeg n8.1.2).
* Fixed the POM metadata. The name and description no longer say "FFmpeg v8.1.1", and the project and SCM URLs now point to this repository instead of a repository that does not exist.
* Removed GPL-3.0 from the POM licenses. This variant is built without `--enable-gpl`, so it is LGPL-3.0.

## 2.1.0

* Fixed the FFmpeg 8.0 compatibility issue across all platforms. The problem was that `all_channel_counts` was being set AFTER the filter was created, but FFmpeg 8.0 requires it to be set DURING filter creation.

## 2.0.0

* Initial FFmpeg 8.0 release
* Added proguard-rules.pro

## 1.2.0

* Added proguard-rules.pro to keep `ffmpeg` dependencies when minification is enabled
* Upgraded `freetype` from **2.13.0** to **2.13.3**
* Upgraded `harfbuzz` from **8.0.1** to **11.3.3**
* Upgraded `fontconfig` from **2.16.2** to 2.17.1
* Added support for `harfbuzz` library in order to support `drawtext` filter
* Fixed missing `libunibreak` for `libass.sh`

## 1.1.0

* Added support for hevc_mediacodec

## 1.0.0

* Initial release