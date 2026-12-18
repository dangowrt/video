# Kodi for OpenWrt

Kodi 22.0 RC2 (tag `22.0rc2-Piers`, commit `d686683a`) built for the GBM (bare KMS/DRM) and Wayland windowing
systems with GLES rendering. X11 and framebuffer are not supported.

It links against `libffmpeg` from the packages feed's `ffmpeg` package
(FFmpeg 9.0.1); Kodi 22 is the version tracking current FFmpeg.

## Running

- On bare KMS/DRM: `/etc/init.d/kodi start` launches kodi-standalone
  with GBM windowing via procd.
- As a Wayland kiosk: `kodi-cage` runs Kodi fullscreen inside the
  cage compositor.

`/etc/uci-defaults/kodi` adds to `/etc/config/kodi` the options it
lacks, on first boot and on the first boot after an upgrade that kept
the settings: `data_dir` (`/srv/kodi`), `temp_dir` (`/tmp/kodi`), a
per-SoC `prime_render_method`, a per-SoC `env` entry and a GUI size
limit derived from the RAM size. An option that is present keeps its
value.

## FFmpeg

FFmpeg is discovered through stock pkg-config from the standard staging
locations; nothing special is needed on the Kodi side.

Kodi requires libpostproc, which upstream FFmpeg dropped in 8.0 - the
`ffmpeg` package re-adds it through LibreELEC's `postproc` patch, and
the dependency on `FFMPEG_GPL` keeps it enabled.

H.264, HEVC and VC-1 need `BUILD_PATENTED`, for hardware decoding
through V4L2 Request/DRM_PRIME as much as for software decoding. A
V4L2 Request hwaccel is an extension of the native decoder, which
parses the bitstream and drives the hardware from its own slice
callbacks, so `hevc_v4l2request_hwaccel` selects `hevc_decoder` and is
dropped together with it. The stateful V4L2 M2M path is what remains
without the option, its `*_v4l2m2m` decoders being components in their
own right; stateless hardware (rkvdec, cedrus, hantro) is reached only
through V4L2 Request.

## DRM_PRIME / hardware decoding

`patches/201` and `patches/202` are LibreELEC's `drmprime-filter`
patches (their 2026-08-22 rebase, carried on top of the decoder
fallback of `patches/127`): they let the DRM_PRIME video path run FFmpeg filters, which is
what drives the `deinterlace_v4l2m2m` filter (sun50i-di on H6) for
interlaced content.

## Python bindings

Kodi generates the Python API bindings at build time with SWIG's own
Python backend and needs SWIG 4.5.0 or newer. They are generated during
the normal build by `swig/host` from the packages feed and the host
Python from staging; nothing is pre-generated or downloaded.

## Patches

The patches come in three ranges, exported in this order from the
`wayland-host` branch of https://github.com/dangowrt/xbmc, which stacks
them on the release tag:

- `0xx`: changes merged upstream after the release tag, backported.
  None at present.
- `1xx`: changes in upstream pull requests, open unless noted, each
  taken from its pull request branch on Kodi master and adapted to the
  release where needed, in dependency order: `101` (xbmc/xbmc#29962),
  `102` (xbmc/xbmc#30963, merged: the immutable flag of a DRM property
  tested directly), `103` (xbmc/xbmc#29346), `104`
  (xbmc/xbmc#29347), `105` to `107` (xbmc/xbmc#29348), `108` to `111`
  (xbmc/xbmc#29899), `112` and `113` (xbmc/xbmc#30283), `114` and `115`
  (GBM output selection), `116` to `119` (musl), `120` to `123` (cross
  builds), `124` to `126` (device volume), `127` (DRM PRIME decoder
  fallback), `128` (stop video when the display switches off), `129` to
  `131` (GBM atomic fallback request), `132` and `133` (GL rendering of a
  video the video plane refuses), `134` (GBM: clear the frame committed
  with a mode change), `135` (USB peripheral monitor kept across
  filtered udev events), `137` (GBM: HDR and colour space modeset
  requests that leave a switched-off display off), `138`
  (xbmc/xbmc#31035, merged: inherited descriptors closed in spawned
  children), and the web apps with their Wayland host and web player
  last, `139` to `186`, the series of xbmc/xbmc#30315 in the order of
  its branch on Kodi master, which needs `101` and `102`, and `132` and
  `133` for the same fallback of web video. The series starts with what
  it depends on: `139` and `140` (screenshots: the composite of video
  shown beside the GUI, and the coding of an HDR composite kept), `141`
  to `143` (the video plane moved with the render area, a picture larger
  than its buffers laid out, and the render area scaled to the screen),
  `144` (video on a DRM plane included in screenshots), `145` (GBM: the
  zpos of a plane choice committed with its frame), `146` and `147`
  (GBM: the pairs of a video and a GUI plane a playback can use, and the
  formats the video planes scan out), `148` (the AFBC layouts of the
  video plane passed to the V4L2 Request decoder, which needs the
  `drm_formats` option of the packages feed's `ffmpeg`) and `149` to
  `155` (renderer, input, keyboard dialog, audio and plane
  preparations). `156` to `162` are the Wayland host with
  `kodi_web_manager_v1` version 1, which needs the `kodi-webkit` client
  of that protocol, `163` and `164` the `kodi.webapp` add-on type, `165`
  to `175` the web player behind its web host interface, and `176` to
  `186` its features: shared content filter lists, the uplink setting,
  web app modules, software video decoding, the Widevine CDM, the red
  button of HbbTV, encrypted media, preparation progress of the filter
  lists, the built-in command of an action setting, a web app's storage
  removed with it, and web data kept apart for each Kodi profile.
- `2xx`: changes kept downstream: LibreELEC's DRM_PRIME filter patches
  (`201`, `202`, see above), the per-add-on uplinks (`203` to `216`),
  LibreELEC's patch that keeps the target build from cross-building its
  own TexturePacker (`217`), and the add-ons the OpenWrt packages
  install enabled on first start (`218`, `219`).
- `221` to `226`: changes of upstream pull requests that apply on top
  of all of the above, numbered on from the last patch in the order of
  the branch: `221` (xbmc/xbmc#29346, a manually switched off display
  woken by input and by the TV making Kodi its active source, and by
  nothing else), `222` (xbmc/xbmc#29347, help text of the pointer
  setting), `223` (xbmc/xbmc#30463, a comment of the cross builds),
  `224` (xbmc/xbmc#31034, the child of a command that cannot be executed
  exits), `225` (xbmc/xbmc#30468, software pixel formats the DRM PRIME
  decoder cannot show left to the FFmpeg decoder) and `226` (CEC: the
  display optionally switched off while the TV shows another source,
  for builds with libCEC).
- `227`: input taken by the page of a web app wakes a manually switched
  off display under the same setting as `221`; it needs `221` and the
  web player of `167`.
- `230`: the web client restarts on request once it shows no view, so
  that a client whose files a package upgrade replaced runs the new
  ones; it needs the web player of `165`.
- `231` to `233`: Kodi connects to ubus through `libubus` and `libubox`
  (`ENABLE_UBUS`) and publishes the object `kodi`, whose method
  `web_client_restart` asks for the restart of `230`.
- `234` to `236`: power off, reboot and suspend go through the `system`
  object of procd over the connection of `232`, and the power defaults
  are derived again when the capabilities change.
- `237`: the test of a deinterlace filter of `201` that finds no device
  is logged at debug level.

## libdvdread / libdvdnav

Kodi builds libdvdread and libdvdnav itself (forced on Linux, it needs
its patched libdvdnav) as meson sub-builds. The archives are declared as
additional OpenWrt downloads in the Makefile (`Download/libdvdread`,
`Download/libdvdnav`, sha256-pinned) and passed to cmake as local
`LIBDVDREAD_URL`/`LIBDVDNAV_URL`, so `make download` fetches them and
the build itself needs no network. Kodi's own SHA512 check from
`tools/depends/target/*/*-VERSION` still applies. meson is OpenWrt's
host zipapp (`staging_dir/host/bin/meson.py`), passed explicitly as
`MESON_EXECUTABLE`. libdvdcss stays off.

## crossguid

Kodi links the `crossguid` package (`ENABLE_INTERNAL_CROSSGUID=OFF`).
