# 无水印下载（正式版）

iOS 快捷指令：抖音 / 小红书 / X / TikTok 无水印下载，默认最高画质，保存到相册。

## 支持范围

- 抖音：视频（本地解析原画）、图集、实况、图片+实况混合帖（图集/实况借 rcuts 解析接口）
- 小红书：视频（原片）、图片（原图）、实况（本地解析）
- X：视频、图片（借 rcuts 解析接口）
- TikTok：视频（借 rcuts 解析接口）

## 安装

快捷指令文件未签名，需在 Mac 上签名后安装（iCloud 同步到 iPhone）：

```bash
shortcuts sign -m anyone -i "~/Downloads/无水印下载-正式版.shortcut" -o "~/Downloads/无水印下载.shortcut" && open "~/Downloads/无水印下载.shortcut"
```

签名时出现的 `ERROR: Unrecognized attribute string flag` 是 macOS Sonoma 的无害报错，忽略即可。

## 用法

在抖音/小红书/X/TikTok 分享里选这个快捷指令，或复制链接后运行。
