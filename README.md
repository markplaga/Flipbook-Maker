# Flipbook-Maker

Turn a GIF, video, or image sequence into numbered, printable flipbook slips.

Everything runs in the browser in a single file (`index.html`) — no build step, no server, nothing uploaded.

## What it does

- **Input:** GIF, any video (MP4, MOV, WebM, AVI, MKV, WMV, FLV…), animated WebP/PNG (in browsers with `ImageDecoder`), or several images at once (ordered by filename).
- **Layout:** numbered slips laid out edge to edge on US Letter or A4, with the picture on the **left or right** and a shaded binding strip with the frame number on the opposite side.
- **Slip sizes:** Pocket 3×2 in, Card 3½×2 in, Wide 4×2½ in, Index 5×3 in, or custom.
- **Two-sided books:** put a second animation on the back of every slip (**Two animations**), or cut one animation in half so the second half carries on from the back when you turn the book over (**Split across both sides**). The PDF alternates front and back pages, with each back mirrored so it prints behind its front slip. Print double-sided, flipping on the long edge for portrait sheets or the short edge for landscape. The flip preview has a Front/Back toggle.
- **Sequence options:** video trim and frames per second, GIF resampling, repeat loops, held first/last frames, reverse, title cover slip, blank back card.
- **Print look:** black & white, contrast, brightness, cut lines.
- **Output:** a print-ready PDF (via jsPDF) or one PNG per sheet. Print at 100% / "Actual size".
- **Flip preview:** plays the slips in the page at an adjustable speed.

## Automatic MP4 conversion

If the browser can't decode a video (AVI, WMV, FLV, HEVC on some browsers, etc.), the page converts it to H.264 MP4 in the browser with [ffmpeg.wasm](https://github.com/ffmpegwasm/ffmpeg.wasm) and then extracts frames as usual. Nothing is uploaded. The converted MP4 can be saved.

The ffmpeg core lives in `ffmpeg/`: `ffmpeg-core.js` plus the 32 MB `ffmpeg-core.wasm` split into `core-0.wasm` and `core-1.wasm` (to stay under per-file hosting limits); the page rejoins them. They're only downloaded when a video needs converting. Because the page fetches these files, serve the folder over HTTP rather than opening `index.html` from disk if you need conversion.

## Silhouette print & cut

Tick **Cut on a Silhouette machine** to keep slips clear of the registration-mark corners and download a cut kit (.zip): for each sheet a page-sized PNG to print and a DXF of the cut lines (millimetres, shared edges cut once, red page frame for alignment, blue = cut), plus step-by-step instructions. DXF works in the free Basic Edition of Silhouette Studio.

## Animate with AI

- Advice for getting flipbook-friendly clips from AI video tools (locked camera, one subject and one action, plain background, bold shapes, 2–4 seconds).
- A prompt builder for text-to-video, image-to-video, or "chat AI writes the animation as code", with copy buttons.
- **Draw it with Claude:** when opened as a Claude artifact, Claude writes a `draw(ctx, t, w, h)` function and the page renders every frame straight into the flipbook. Anywhere else, copy the prompt into any chat AI and paste the code it returns.

## Running it

Open `index.html` in a browser, or serve the folder with any static host (GitHub Pages, Netlify, etc.).

The Claude-only features (Claude drawing and prompt tailoring) appear only inside Claude; everything else works anywhere.
## Seen the tour? Suggest a change

This app gets better with ideas from the people who use it.

- **Suggest a change:** tap the button in the app, or [open a suggestion](https://github.com/markplaga/Flipbook-Maker/issues/new?template=suggestion.yml). Approved ideas get built, with your name on them.
- **Show what you made:** post it in [Show and tell](https://github.com/markplaga/Flipbook-Maker/discussions/categories/show-and-tell), or tag Mark's Workshop on Instagram.

### Ideas from the community

<!-- Add one line per shipped suggestion: - Feature name, suggested by @username (#issue) -->
_Yours could be first._
