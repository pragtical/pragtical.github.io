---
slug: pragtical-amigaos4-morphos-v3150
title: Pragtical v3.15.0 for AmigaOS 4 and MorphOS
authors: jgmdev
---

More good news for our Amiga community! [Walkero](https://github.com/walkero-gr)
has released Pragtical v3.15.0 for AmigaOS 4 and MorphOS. This is the first
release of these ports to use LuaJIT, bringing a welcome speed boost to
single-core systems alongside more of the editor's recent features.

![Pragtical v3.15.0 on MorphOS with the About dialog and audio player open](https://storage.ko-fi.com/cdn/useruploads/display/9bc3b351-2e00-4cae-98da-c43cf0e4d518_pragtical_3.15.0_mos.png)

<!-- truncate -->

Walkero ported LuaJIT 2.1 to AmigaOS 4.1 and MorphOS, and reports Lua execution
around three to six times faster across different tasks. He describes smoother
scrolling, searching, and file loading, including on his 800 MHz microA1.

The update also enables native file and folder requesters by default, includes
an experimental terminal plugin for **AmigaOS 4 only**, and brings the built-in
audio player with playlists and optional visualization. The latter can be
CPU-intensive on these systems. The top menu bar and vertical toolbar are
also available and configurable through Settings.

Thanks to George "Walkero" Sokianos for his continued work on these ports!
Read his [full announcement on Ko-fi](https://ko-fi.com/post/Pragtical-3-15-0-is-available-for-AmigaOS-4-and-Mo-A3R72BGI66)
for more details, download links, and ways to support the port.
