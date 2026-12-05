# LeanType-Dictionaries

LeanType 专业词典数据仓库。每个领域独立文件、独立版本。

## 目录

```text
manifest.json
cs/2026.12/cs.json
chemistry/2026.12/chemistry.json
```

## 发布规则

1. 修改词典后提升 `versionCode`（整数，必须递增）和 `versionName`。
2. 重新计算 `cs.json` 的 SHA-256，写入 `manifest.json`。
3. `downloadUrl` 指向版本化文件；`fallbackDownloadUrl` 可指向 jsDelivr 镜像。
4. 词典 JSON 必须符合 `schemaVersion: 1`，触发词仅允许小写字母，长度 2–20。
5. 当前 `cs`、`chemistry` 均为试点数据，稳定术语尚需逐条补权威来源 URL。

## 应用内更新

在 LeanType 设置 → 中文 → 专业词典 → 检查更新。
应用只替换 `files/professional_dictionaries/<id>.json`，不会修改个人词库。
