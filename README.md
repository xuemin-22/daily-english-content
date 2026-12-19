# 每日英语文献 · 内容源

「每日英语文献」App 的远程内容包。这个仓库只存内容，不含代码。

## 目录

```
manifest.json                     总清单（App 第一站）
index.html                        人看的索引页
packs/<日期>/articles.json        当天全部文章
packs/<日期>/images/*             当天配图
```

## 契约

`manifest.json`：

```json
{
  "schema": "daily-english-literature-content-pack",
  "schemaVersion": 1,
  "latest": "2026-12-18",
  "dates": ["2026-12-17", "2026-12-18"],
  "totalCount": 239,
  "packs": [
    { "date": "2026-12-18", "file": "packs/2026-12-18/articles.json",
      "count": 106, "bytes": 1234567, "sha256": "…" }
  ]
}
```

App 侧逻辑：拉 `manifest.json` → 与本地已下载日期比对 → 只下载缺的
`packs/<日期>/articles.json` → 用 `sha256` 校验 → 合并进文章列表，图片按需缓存。

## 说明

内容是每日自动生成并推送的，仅用于个人学习（新闻正文与论文片段版权归原作者）。
每天 23:55（当天结束前）由本地脚本 `run_daily.py` / `intake.py` 产出，跑完自动经 `publish_site.py` 提交上来。