---
name: hitch-miniprogram-capture
description: 复现 hitch-tool 的「抓包微信小程序 → 提取登录态 → 持续采集订单」链路；用于登录已失效、首次部署、换手机后重新抓包，以及排查订单池为空、详情/乘客资料/反查/取消接口异常。包含 mitmproxy 抓包步骤、init 提取规则、接口字段与限速缓存口径、凭据绝不入库或上传的边界。
---

# 哈啰顺风车小程序抓包与采集链路

## When to Use

- 页面提示「登录失效，请更新授权」、`/api/list` 带 `fatal`、或上游返回 `code=103`。
- 首次部署、换手机、换微信账号、登录态过期后需要重新抓取。
- 排查订单池为空、详情或乘客资料缺失、反查地理编码失败、抢单或取消异常。
- 需要解释「抓包 → init → serve → 轮询」这条链路，或把它交接给另一个实例。

适用范围：只对本人账号、本人设备的流量抓包，取回自己可见的订单数据。`~/hello.flows`、`config.json`、`phmap.json` 及其内容都是凭据，绝不写入仓库、提交历史、聊天、日志或命令行参数。

## 环境事实（每次先核对，不要凭记忆）

| 项 | 值 |
| --- | --- |
| 抓包工具 | mitmproxy，装在独立 venv（本机为 `~/mitm-env`） |
| 代理 | `mitmweb`：`--listen-host 0.0.0.0 --listen-port 8080 --web-port 8081 -w ~/hello.flows` |
| 抓包产物 | `~/hello.flows`（mitmproxy flow dump，可达数百 MB，绝不入库） |
| 提取命令 | `~/mitm-env/bin/python hitch.py init`（需能 `import mitmproxy.io`） |
| 生成文件 | `config.json`、`phmap.json`，两者 `0600` |
| 服务命令 | `python3 hitch.py serve`；高德凭据只从进程环境变量读取 |
| 列表接口 | `POST https://taxiapi.hellobike.com/api?hitch.driver.journeyList` |

## Steps

### 1. 准备代理与手机

在 Mac 上创建 venv 并安装 mitmproxy，启动 `mitmweb`，监听 `8080`、Web 界面 `8081`，用 `-w ~/hello.flows` 持续落盘。启动后确认端口在监听，并记下电脑局域网 IP。

手机与电脑连同一 Wi-Fi，把 Wi-Fi 的 HTTP 代理设为手动（电脑 IP + `8080`）；手机浏览器打开 `mitm.it` 下载并安装 CA 证书，iOS 还需在「设置 → 通用 → 关于本机 → 证书信任设置」开启完全信任。微信小程序走系统代理、无证书绑定，从这里入手；不要为了抓包去处理 App 的证书校验或绕过客户端保护。

### 2. 触发并记录目标请求

打开微信里的哈啰顺风车小程序，操作订单/车主列表页面，让抓包界面里出现 `?hitch.driver.journeyList` 且响应 `code=0` 的请求；顺带触发一次反查请求 `phmap.regeo.coding.search`。用 Web 界面按域名过滤确认流量可见，不必逐条记录参数：`init` 会直接从 flow dump 里挑出最后一个成功请求。

抓完关掉代理、把手机 Wi-Fi 代理改回自动；`~/hello.flows` 保留在本机私有位置。

### 3. 提取登录态

在项目目录运行 `init`（用能导入 `mitmproxy.io` 的解释器）。它流式读 `~/hello.flows`：

- 找**最后一个** `?hitch.driver.journeyList` 且响应 `code==0` 的 flow，取请求 headers 的 `content-type`、`User-Agent`、`Referer` 与完整 `body`，写入 `config.json`。
- 找 `phmap.regeo.coding.search` 的 flow，从 `arg1` 取 `signature`/`timestamp`/`appKey`，以及 `appName` 和 `Referer`，写入 `phmap.json`（反查用，缺签名时反查会降级）。
- 两个文件都 `chmod 0600`；清 `STATE["fatal"]`，提示重启 `serve`。
- 没有成功的 `journeyList` 时直接退出并报错，此时不要手写 `config.json`，回去补抓。

`load_settings()` 另从 `config.json` 的 `body.lon/lat` 初始化本机位置 `SET["me"]`。

### 4. 启动与验证

启动 `serve`，用 `?k=<access_key>` 链接或登录页访问码进入页面，检查：

- `/api/list` 能返回 `items`，且没有 `error`/`fatal`；`plans` 有规划方案。
- `[pool]` 从快照恢复的数量合理；订单池在轮询间隔后继续增长。
- `/api/hotspots`、`/api/route/insight` 等区域看板与路线接口正常。
- 若提示登录失效，回到第 1 步重新抓包，不要试图续期或伪造登录态。

具体接口字段、限速与缓存参数见 `references/capture-pipeline.md`。

## Pitfalls

- `python3 hitch.py init` 用系统解释器会失败：系统 Python 未装 mitmproxy，需用抓包 venv 的解释器。
- `hello.flows` 很大（几百 MB），`init` 是流式读取，不要整文件读进内存、不要放进仓库、不要用文本编辑器打开找 token。
- 换手机、微信重新登录、上游 `code=103` 都会让旧登录态失效；症状是订单池停止增长并出现 `fatal`，唯一修法是重新抓包执行 `init` 并重启 `serve`。
- 登录态里的 `token`/`ticket`/`signature` 等字段只能由 `init` 从自己抓包文件复制，绝不手工拼接、绝不跨账号复用。
- `config.json`、`phmap.json`、`settings.json`、`pool_cache.json`、`won.json`、`hello.flows`、`*.db`、`*.log`、`url.txt` 都在 `.gitignore` 内；发布代码时只同步代码文件，绝不上传这些文件。
- 独立司机空间（`HITCH_DATA_DIR`）**不接受平台凭据**：`activate()` 遇到 `config.json`/`phmap.json` 会直接拒绝，`init` 命令也不向其提供平台登录态。
- 上游字段属私有接口，可能变更；排查时先看 `norm()` 的字段映射与 `upstream()` 的 body 覆盖，不要凭旧字段名猜。
- 乘客资料 `PAX`、详情 `DETAIL`、地址 `POIS` 等只存内存；`stats.db` 只存网格/时段/价格/里程级聚合，不做乘客个人信息画像。

## Verification

逐项满足才算链路可用：

1. `~/hello.flows` 里存在响应 `code=0` 的 `journeyList` 请求；`init` 成功写出 0600 的 `config.json` 与 `phmap.json`。
2. `serve` 启动后 `/api/list` 返回非空 `items`、无 `fatal`；轮询后订单池继续更新。
3. 详情、乘客资料、反查地理编码各自可用或按设计降级，不出现 `code=103`。
4. 凭据文件未出现在任何提交、日志输出或聊天记录里；`git status --short` 不含这些文件。
