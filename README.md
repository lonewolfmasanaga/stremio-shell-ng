> This branch is upstream `stremio-shell-ng` v5.0.23 plus a fix for
> streams dying/auto-skipping on transient network errors, plus a
> couple of small server-lifecycle bugs. See the
> [release](https://github.com/lonewolfmasanaga/stremio-shell-ng/releases/tag/v5.0.23-fixed)
> for a prebuilt installer, or commit [`dfb442a`](https://github.com/lonewolfmasanaga/stremio-shell-ng/commit/dfb442a)
> for the actual diff (it's the only commit here that isn't upstream).
> Unsigned build, so SmartScreen will complain on first run - that's
> expected for an unsigned indie build, not a red flag.

## Stremio shell: new gen

A Windows-only shell using WebView2 and MPV

Goals:
* Performance
* Reliability
* Easy to ship

In all three, this architecture excels the [Qt-based shell](https://github.com/Stremio/stremio-shell): it is about 2-5x more efficient depending on the use case, as it allows MPV to render directly in the window through it's optimal video output rather than using libmpv to integrate with Qt.

This is due to Qt having a complex rendering pipeline involving ANGLE and multiple levels of composing and drawing to textures, which inhibits full HW acceleration.

Meanwhile in this setup MPV uses whichever pipeline it considers to be optimal (like the mpv desktop app), which is normally d3d11, allowing full HW acceleration.

For web rendering, we use the native WebView2, which is Chromium based but shipped as a part of Windows 10: therefore we do not need to ship our own "distribution" of Chromium.

Finally, this should be a lot more reliable as it uses a much simpler and more native overall architecture.
