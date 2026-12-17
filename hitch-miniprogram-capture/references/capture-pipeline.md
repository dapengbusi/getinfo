# 采集链路字段与参数参考

只记录结构（函数名、字段名、阈值），不含任何真实值、token、ticket、signature、appKey 或坐标。行号对应 `hitch-tool/hitch.py` 撰写时的版本，接口与字段可能变更，以代码为准。

## 1. 抓包产物 → 本地文件

`init()`（293–336）用 `mitmproxy.io.FlowReader` 流式读 `~/hello.flows`：

| 筛选条件 | 取出的字段 | 输出 |
| --- | --- | --- |
| `request.path` 含 `?hitch.driver.journeyList` 且 `response` 的 `code==0`（取最后一个） | headers：`content-type`、`User-Agent`、`Referer`；完整 `body` | `config.json` = `{"headers": ..., "body": ...}`，0600 |
| `request.path` 含 `phmap.regeo.coding.search` | `arg1.signature`、`arg1.timestamp`、`arg1.appKey`、`appName`、headers 的 `Referer` | `phmap.json`，0600 |

`config.json` 的 `body` 关键字段（由抓包复制，不手工构造）：`riskControlData`、`version`、`releaseVersion`、`systemCode`、`appName`、`mobileModel`、`weChatVersion`、`mobileSystem`、`SDKVersion`、`systemPlatform`、`from`、`lon`、`lat`、`cityCode`、`adCode`、`action`、`requestType`、`sortMethod`、`requestType3Param`、`pageIndex`、`pageSize`、`pageSessionId`、`journeyTypeList`、`currentOrderGuids`、`pickOrderCardImprove`、`miniSimuProductCodeAllShow`、`token`、`ticket`。

`load_cfg()`（288）每次请求前读盘；`load_settings()`（133–147）用 `body.lon/lat` 初始化 `SET["me"]`，`save_settings()`（150–153）0600。

## 2. 订单列表与视图轮换

统一入口 `URL`（34）= `https://taxiapi.hellobike.com/api?hitch.driver.journeyList`，`POST`，headers 取自 `config.json`。

- `upstream()`（1210–1268）：复制 `cfg["body"]` 后覆盖 `pageIndex`/`pageSize`、`currentOrderGuids`、`sortMethod`、`requestType`、可选 `journeyTypeList`/`requestType2Param`、`lon`/`lat`、`requestType3Param`、`riskControlData`。
- `VIEWS`（1189–1197）共 7 组视图，`next_views()`（1271）轮换并维护 `VIEW_CURSOR`；`deep` 控制页数，页间 `PAGE_DELAY=0.9`。
- 响应读 `data.list`、`totalCount`、`hasNext`；`norm()`（417–445）映射为内部订单字段，`startAddr`/`endAddr` 交给 `keep_addr()`（606）进内存 `POIS`。
- `refresh_worker()`（1455）按 `id` 合并进 `STATE["pool"]`，维护 `seen`/`first_seen`/`_generation`/`prev_ids`/`total`，并 `record()`（2029）写 `stats.db`。
- `get_items()`（1506）单飞 + `MIN_REFRESH=6` 限速；`poller()`/`poll_once()`（2184–2202）、`poll_gap()`（2177）随机 5–10 秒，下限 `POLL_FLOOR=5`；失败指数退避 `min(300, 10*2**min(failures-1,5))` 写 `retry_at`。

## 3. 其他接口（均为 POST）

| 用途 | 函数 | 接口 / 关键字段 | 缓存与节流 |
| --- | --- | --- | --- |
| 订单详情 | `fetch_detail`（569） | `hitch.driver.preJourneyDetailV2`；`passengerJourneyGuid`、`enumPreJourneyDetailType`、`productCodes` | 内存 `DETAIL`/`OFFICIAL`，`detail_poller` 30 秒 |
| 乘客资料 | `fetch_pax`（744） | `hitch.passenger.selectPaxInfoByUserNewId`；`paxUserGuid`、`paxOrderGuid` | 仅内存 `PAX`；`PAX_PERIOD=0.6`、`PAX_BATCH=2`、`PAX_WORKERS=2`、`PAX_RETRY_AFTER=300`、`PAX_MAX=1200`，失败记 `PAX_FAIL_AT` |
| 反查地理编码 | `regeo_phmap`（655） | `/api?phmap.regeo.coding.search`；`riskControlData`、`arg0.locations`、`arg1.signature/appKey/timestamp/src`、`_impl` | `regeo()`（718）按坐标 `round(...,3)` 缓存 1800 秒；失败退 `regeo_near()`（625）。该请求不带 `token`/`ticket`，只靠签名，且签名不绑定坐标 |
| 我的订单 | `my_orders`（990） | `user.in.progress.order`（`journeyTypeList`）、`hitch.core.checkJourneyListV2`（`cityCode`/`adCode`/`lon`/`lat`/`journeyTypeList`/`userNewId`） | `MY_TTL=30` |
| 抢单 | `take_order`（774）、`pk_watch`（855） | `hitch.driver.receiveOrder`（`sourceType`、`paxJourneyGuid`、`driverStartAddress`、`planArriveTime`、`receiveProductCode`、`simuCallComboKey`、`extOther` 等）；`hello.driver.getPassengerOrderStatus`（`paxOrderNo`）查 `orderStatus` | 每 3 秒查一次，上限 150 秒 |
| 取消（H5） | `h5_call`（965）、`cancel_reasons`（1027）、`_cancel_order`（1055） | 独立最小 body：`from`/`platform`/`riskControlData`/`token`/`ticket`，改 `Referer`/`origin`；接口 `hitch.passenger.cancleReasonListV2`、`hitch.driver.detainWindow`、`hitch.driver.cancelOrder`、`hitch.common.updateReason` | 原因列表缓存 6 小时，兜底 `REASON_FALLBACK`；取消不自动重试 |

`post_action()`（735）用同一个 `URL`，通过覆盖 `action` 字段切换接口。`prune_pool()`（1285）按 `pool_minutes` 淘汰并清理 `DETAIL`/`OFFICIAL`/`PAX`；`reset_pool()`（1408）清内存与快照。

## 4. 落盘边界

- 0600：`config.json`、`phmap.json`、`settings.json`、`won.json`、`pool_cache.json` 及 `.tmp`、`web-sessions.json`；独立空间的 `access-code`/`space.json` 为 0600、目录 0700。
- `POOL_CACHE_FIELDS`（1303）白名单写 `pool_cache.json`：15 秒节流、`.tmp` 原子替换、版本不符即 `drop_pool_cache()`，恢复行打 `restored` 标记。
- 绝不落盘：乘客资料 `PAX`、详情 `DETAIL`/`OFFICIAL`、地址 `POIS`/`ADDR`、`ROUTE_CACHE`、乘客 id `pax`、签名串 `ext_raw`、`POOL_CACHE_MEMORY_ONLY`；`stats.db` 的 `orders` 表只存网格 `glon/glat`、区域、时段、价格、里程；`won.json` 只存订单号与路线。
- `.gitignore` 忽略上述配置文件、`url.txt`、`*.db`、`*.log`、`*.flows`、`bin/`。
- 独立空间 `Workspace.activate()`（`account_space.py` 48–59）拒绝存在 `config.json`/`phmap.json`；`PLATFORM_ENABLED` 与 `init` 命令不向其提供平台凭据；高德凭据只从进程环境变量读。

## 5. 失效信号与处理

`UpstreamError`（1203–1207）：上游 `code=="103"` 置 `fatal=True`，固定提示「登录已失效，请重新抓包运行 init 并重启服务」。`refresh_worker()` 异常分支（1492）同样置 `STATE["fatal"]`；之后 `poll_once`、`get_items`、`detail_tick`、`pax_tick` 全部停摆，`pool_status()`（1445）与 `/api/list` 暴露 `fatal`，页面显示「登录失效，请更新授权」。

`init()` 是唯一清 `fatal` 的地方，且需重启 `serve` 生效。`phmap.json` 缺签名时 `regeo_phmap` 抛出含「重新抓包后运行 init」的提示，但 `regeo()` 会自动降级，不必因此中断订单采集。
