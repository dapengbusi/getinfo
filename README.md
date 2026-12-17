# getinfo

存放可复用的 WorkBuddy / CodeBuddy skill 文档。

## hitch-miniprogram-capture

把「抓包哈啰顺风车微信小程序 → 提取登录态 → 持续采集订单」的过程沉淀成 skill：
`SKILL.md` 是流程、排障与凭据边界，`references/capture-pipeline.md` 是接口字段、限速与缓存口径。

安装：把 `hitch-miniprogram-capture/` 整个目录复制到 `~/.workbuddy/skills/`（用户级）
或项目的 `.workbuddy/skills/`（项目级）。

## 安全边界

本仓库只记录流程、函数名和字段名。以下内容一律不得提交：
抓包原始文件（`*.flows`）、`config.json`、`phmap.json`、`settings.json`、
`pool_cache.json`、`won.json`、`*.db`、`*.log`、访问码与带访问码的链接，
以及任何 token、ticket、signature、appKey、坐标或个人信息。
