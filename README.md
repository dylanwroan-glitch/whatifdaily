# whatifdaily

Storage and tools for the owner's YouTube Shorts channel. Nothing here posts on its own: a video reaches the channel only after the owner has watched and approved it.

**Current process: [studio/README.md](studio/README.md) (studio v2).** Narrated explainers, character comedy and mysteries with synthetic voices checked by Whisper, word-synced captions, synthesized music and a final-file QC tool. Approved videos are scheduled through Metricool (brand 7513806).

**Paused since 2026-11-15:** the old 3-a-day code-built routine in [PLAYBOOK.md](PLAYBOOK.md). The owner asked for an overhaul and no more videos in that format, and the scheduled task that ran it is turned off. Keep it only as a reference for posting settings and the 3D engine.

- `studio/`: the v2 process, voice and QC tools, and the pilots
- `log.md`: everything made and posted so far
- `queue.json`: every video's status and post link
- `kit/`: the original WebGL2 3D engine, captions, renderer and soundtrack code (still used for 3D scenes)
- `builds/<id>/`: each old-format video's fact sheet and source (text only, no renders)
- `references/`: notes on reference videos and methods the owner shared (notes only, no third-party clips)
- `videos/`: upload files waiting for Metricool; each is deleted once Metricool has copied it
