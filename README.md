# 习近平中山装出席 G20 晚宴 · 川普化身东道主（中天新闻 · 1080p）

A dependency-free web player that streams a 17-minute CTITV News report (Dec 15, 2026) on Xi Jinping at the G20 Miami dinner, with Trump as host — no download required.

**▶ Watch online: https://quant202602.github.io/xi-g20-dinner-trump-host/**

## How it works

| Piece | Role |
| --- | --- |
| `index.html` | Player page (pure HTML/CSS, no frameworks) served by GitHub Pages |
| `poster.jpg` | Poster frame extracted from the source video (Trump and Melania greeting Xi at the door) |
| [Release asset `xi_g20_dinner_1080p.mp4`](https://github.com/quant202602/xi-g20-dinner-trump-host/releases/latest/download/xi_g20_dinner_1080p.mp4) | The 1080p H.264/AAC file (~318 MB), streamed with HTTP Range requests from GitHub's release CDN |

The video lives as a GitHub **Release asset** (2 GiB per-file limit) instead of inside the repository (100 MiB per-file limit), so the repo stays tiny while GitHub's CDN serves the stream. The page uses `preload="metadata"` and the file is encoded with `+faststart`, so playback starts quickly and seeking works.

## Source & production

* **Source:** CTITV NEWS（中天新聞）, “習近平"中山裝"出席G20晚宴 川普化身"東道主"全程陪同 鏡頭意外捕捉科技大咖馬斯克.庫克身影”, 2026-12-15 — https://www.youtube.com/watch?v=XVtm0-oyePo
* **On-screen footage credit:** 路透 / AP (Reuters / AP). Venue shown on screen: G20 Miami 2026 dinner.
* **Original download:** YouTube 1080p MP4 (AV1 video ~1.2 Mbps + AAC 128k audio, 166 MB, 17:36), fetched with `yt-dlp`.
* **Encode:** 1920×1080 H.264 (NVENC, ~2.4 Mbps VBR, High profile) + AAC 128k copy, `+faststart`.
* **Captions:** the Traditional Chinese headlines are burned into the original broadcast; this repo adds no subtitles.

## Notes

* This page is a raw archive for research/reference. The on-screen captions are the broadcaster's own wording (Traditional Chinese); this repo has not verified them.
* All rights to the footage belong to CTITV News / Reuters / AP. This page is an archival, non-commercial research copy; remove it if requested by the rights holder.
