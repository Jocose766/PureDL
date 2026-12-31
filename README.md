# PureDL

An iOS Shortcut for watermark-free downloads from Douyin, Xiaohongshu (RedNote), X, and TikTok. Always picks the highest available quality and saves straight to Photos.

## Supported

- **Douyin**: video (original stream, parsed locally), image posts, live photos, mixed image+live posts (image/live parsing via the rcuts API)
- **Xiaohongshu**: video (original file), images (original), live photos (parsed locally)
- **X**: video, images (via the rcuts API)
- **TikTok**: video (via the rcuts API)

## Install

The shortcut file is unsigned. Sign it on a Mac, then open it (it syncs to iPhone via iCloud):

```bash
shortcuts sign -m anyone -i "~/Downloads/PureDL.shortcut" -o "~/Downloads/PureDL-signed.shortcut" && open "~/Downloads/PureDL-signed.shortcut"
```

The `ERROR: Unrecognized attribute string flag` messages during signing on macOS Sonoma are harmless.

## Usage

Share a post to this shortcut from Douyin / Xiaohongshu / X / TikTok, or copy a link and run it.
