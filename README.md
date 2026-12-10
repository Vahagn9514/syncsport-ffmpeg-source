# FFmpeg source for SyncSport Studio

SyncSport Studio includes FFmpeg (`ffmpeg/ffmpeg.exe`), a separate program the app runs to export videos.
That FFmpeg is licensed under the **GNU Lesser General Public License v3** (see `LICENSE`).

This repository provides the complete source code of each FFmpeg build that ships with the app, as the
licence requires. Every build is a [release](../../releases) with:

- `ffmpeg-syncsport-<version>-src.tar.xz`: the full source (FFmpeg, NVIDIA `nv-codec-headers`, AMD AMF headers,
  Intel `libvpl`) and the build script `build-minimal.sh` with its `README.md`
- `BUILD-INFO.txt`: versions, commits, compiler, configure line and the SHA-256 of `ffmpeg.exe`
- `SHA256SUMS.txt`: checksums of `ffmpeg.exe` and the source archive

To rebuild on Windows, unpack the archive and follow its `README.md` ("Rebuild from the source archive").

FFmpeg is a trademark of Fabrice Bellard, originator of the FFmpeg project.
