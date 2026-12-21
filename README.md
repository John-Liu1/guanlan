# 观澜 GUANLAN · 观天下赛事，览竞技风云

本地聚合直播应用：实时比分看板 + 赛程列表 + 多线路自动探测 + 内置 HLS 播放 + 多联赛技术统计（电脑/手机同一套页面）。
品牌：中文名「观澜」、英文名「GUANLAN」、slogan「观天下赛事，览竞技风云」；logo 源文件 `logo/guanlan-logo-4k.png`（2048×2048 RGBA，透明圆角），成品 `public/logo.png`（128）、`favicon-32.png`、`favicon.png`（48）、`icon-180.png`（apple-touch）、`icon-192.png`、`icon-512.png`，PWA manifest 同名。

## 运行

```bash
cd C:\AIwork\nba-live
node server.mjs
```

打开 http://127.0.0.1:5178 （手机与电脑同一局域网则用启动日志里的 LAN 地址，如 http://192.168.x.x:5178）。

- 端口：默认 5178，改 `PORT=xxxx node server.mjs`
- 需要本机有 Chrome 或 Edge（仅「sportsteam/paps 加密线路」解密时用无头 Chrome 执行页面 JS，端口 9334；找不到时设 `CHROME=路径`）
- 无 npm 依赖，Node 18+ 直接跑
- 官方线路登录态（可选，环境变量）：
  - `MIGU_USER_ID` + `MIGU_TOKEN` — 咪咕视频登录态，用于拿 NBA/CBA 直播流（未登录只能拿已结束场次回放）
  - `TENCENT_COOKIE` — 腾讯体育会员 Cookie，用于 `info.zb.video.qq.com` 取流
  - 例：`set MIGU_USER_ID=xxx&& set MIGU_TOKEN=yyy&& node server.mjs`

Windows 双击 `start.bat` 亦可。

## 页面结构

| Tab | 数据来源 |
|---|---|
| NBA（默认） | `/match/1/live`（浅色赛程菜单页） |
| CBA | `/match/2/live` |
| 男篮亚洲杯 | 首页 `/` 按标题关键词 `亚洲杯\|亚锦赛\|男篮亚洲` 过滤 |
| 奥运男篮 | 首页按 `奥运` 过滤 |
| 男篮世锦赛 | 首页按 `世界杯\|世锦赛\|FIBA World` 过滤 |
| 篮球综合 | `/match/4/live` |
| NBA数据 | ESPN Web API（`site.web.api.espn.com` / `sports.core.api.espn.com`）—— 积分榜 + 7 类球员榜 |

## 接口

- `GET /api/games?key=nba|cba|asiacup|olympic|world|fb-epl|fb-laliga|fb-csl|fb-bundesliga|fb-ucl|fb-world|fb-euro` — 赛程列表（窗口：今天起 16 天；按日期、时间、赛事、主客队、是否直播中；NBA/CBA 合并腾讯赛程，腾讯补齐的场次 `ext:"tencent"`、`id:"tc-{columnId}-{midSuffix}"`）
- `GET /api/streams?id={比赛id}&force=1` — 解析 `/live/{id}/source`（6+base64+2 编码），逐条解线路并探活：`play.88player.top` 取 url 参数；`sportsteam7777` 取 wrapper 页 playerUrlBase64+encodedStr → 无头 Chrome 打开 paps 页读 `window.originalUrl`；其余直连。同时并行追加官方线路（咪咕官方 / 腾讯体育官方，见下节）。探活跟随 302、校验 200+#EXTM3U、主清单校验首个子清单，官方线路优先、其后按延迟排序，缓存 40s。`id` 支持站点数字 id 与腾讯 `tc-` id
- `GET /api/hls?u={编码后的源地址}` — HLS 代理，重写 m3u8 内所有分片与 `URI="..."`（KEY/EXT-X-MAP），补齐 Referer/UA
- `GET /api/health`
- ~~`GET /api/live`~~ — v2.3 已随实时比分页一起移除
- `GET /api/stats/standings` — NBA 2026-27 东西部积分榜（ESPN standings，缓存 120s）
- `GET /api/stats/leaders` — NBA 球员榜 7 类（场均得分/篮板/助攻/抢断/盖帽/三分命中率/投篮命中率，ESPN core leaders，各类 top5，缓存 600s）
- `GET /api/box?id={比赛id}&date=&home=&away=` — 单场技术统计（节比分 + 两队球员 14 列 + 球员PK + 本场数据王 + 球队对比）；NBA 走 ESPN summary（按北京日期 ±1 天匹配），CBA 走球探/新球体育（`titan007.com`，联赛 SclassID=5），WCBA 走球探 SclassID=36（暂无球员统计时返回 `available:false, reason:"该场暂无球员技术统计"`）；未开赛返回 `available:false`
- `GET /api/calendar?key=nba|cba|fb-*&month=YYYY-MM` — 赛历数据 `{month, days:{"YYYY-MM-DD": 场次数}}`：窗口（今天 ±45 天）内用 `/api/games` 现成场次，窗口外 NBA 调 ESPN scoreboard、CBA 调腾讯赛程（与 88kanqiu 主赛程合并），缓存 300s
- `GET /api/player?id={球员id}&league=nba|cba&photo={可选}` — 球员资料卡：NBA 走 ESPN common v3 athletes（`displayName/displayHeight/displayWeight/age/displayDraft/college/birthPlace/displayExperience/headshot/team.color/statistics.splits` 赛季场均与 FG%）；CBA/WCBA 走球探球员页（`/cn/team/player.aspx?playerid=`，头图取技术统计里的 `/files/Player/*.jpg`）；返回 `{player:{...}}`，找不到 404
- `GET /api/box`（窗口外场次）— 支持 `date/home/away/time/type` 覆盖参数：菜单页窗口外（±45 天）的 NBA `nba-` 场次与腾讯 `tc-` 场次没有 88kanqiu 直播源，点「技术统计」自动走该通道

## 数据统计（v1.1 新增）

- 顶栏「NBA数据」Tab：东西部积分榜（胜/负/胜率/胜差/场均得/场均失/净胜/近10场，前 8 名绿色标记）+ 球员榜（7 类切换，头像/姓名/球队/数值）
- 播放层「技术统计」子页签：显示当场比分、状态、球队对比表、两队球员表（中文表头），比赛中每 20s 自动刷新
- 队名映射：站点中文队名 → ESPN 缩写（30 队完整表 `CN_TEAM` / `ABBR_CN` 在 `server.mjs`）
- NBA 官方接口（`cdn.nba.com/.../liveData`、`stats.nba.com`、`data.nba.com`）在本机 IP 被 Akamai 403 拦截，仅静态赛程 `cdn.nba.com/static/json/staticData/scheduleLeagueV2_1.json` 可访问，故统计改走 ESPN Web API

## 官方直播源（v1.2 新增）

对 NBA / CBA / WCBA 场次，`/api/streams` 在站点线路之外并行拉官方线路，混排进 chips（名称前缀「咪咕官方」「腾讯体育官方」）。

### 咪咕视频

1. 赛程：`http://v0-sc.miguvideo.com/vms-match/v6/staticcache/basic/match-list/normal-match-list/0/all/default/1/miguvideo` → `body.matchList[YYYYMMDD][]`（含 `mgdbId`/`pID`/`confrontTeams[].name`/`startTime`/`title`），缓存 10 分钟
2. 场次详情：`https://vms-sc.miguvideo.com/vms-match/v6/staticcache/basic/basic-data/{mgdbId}/miguvideo` → `body.multiPlayList.liveList[]`（1–4 条：主线路/多解说/英文原声/赛场原声；过滤「同看」）
3. 取流：`https://play.miguvideo.com/playurl/v1/play/playurl?sign=&rateType=3&contId={pID}&timestamp=&salt=&flvEnable=true&super4k=true&4kvivid=true&2Kvivid=true&vivid=2`
   - 请求头：`AppVersion: 2600034600`、`TerminalId: android`、`X-UP-CLIENT-CHANNEL-ID: 2600034600-99000-201600010010028`、`ClientId: md5(ts)`
   - `sign = md5(md5(ts + pID + "26000346") + "2cac4f2c6c3346a5b34e085725ef7e33migu" + salt[0:4])`，`salt = 6位随机数字 + "25"`
   - 返回 `body.urlInfo.url` 后再做 `ddCalcu` 混淆：`puData` 尾部反转交错 + 第 1/2/3/4 轮插入 `v` / `keys[当月十位数]` / `keys[pID[6]]` / `a`（`keys="cdabyzwxkl"`），追加 `&ddCalcu=...&sv=10004&ct=android`
   - 登录态（`MIGU_USER_ID`+`MIGU_TOKEN`）：`AppVersion: 26000370`、`X-UP-CLIENT-CHANNEL-ID: 2600037000-99000-200300220100002`、`UserId`/`UserToken` 头、`salt=1230024`、sign 后缀 `3ce941cc3cbc40528bfd1c64f9fdf6c0migu0123`、`ddCalcu` 第三插取 `keys[userId[7]]`（`userId` 4–8 位时取 `'e'`）
4. 鉴权：未登录时**直播**返回 `TIPS_NEED_LOGIN`（"由于版权原因，请登录后观看"），**已结束**场次可用未登录 720p 流程拿到回放 m3u8（实测 970485644 成功）；实测 2026-12-17 WCBA「赛场原声」未登录直接出流且可播（1280×720，h264）
5. 队名匹配：站点短名（独行侠/浙江稠州金租）↔ 咪咕全名（达拉斯独行侠/浙江稠州银行），去后缀（金租/银行/…）+ 包含 + 4 字公共前缀；仍不中时走打分（相同/包含 10、前缀≥4 记 6、前缀≥2 记 3；开赛时间差 ≤15 分钟加 4、≤60 分钟加 2；总分最高且不并列才配）；再不行才开赛时间 ±60 分钟单场兜底
6. 实测 12-17 WCBA：站点「北京北汽 vs 福建金篮」「浙江稠州金租 vs 陕西」咪咕列表为「晋江众腾 VS 北京首钢」「陕西榆林天泽 VS 浙江稠州银行」，靠 2 字前缀 + 时间打分命中，未登录「赛场原声」线路取流并探活 200，页内 1280×720 可播

### 腾讯体育

1. 赛程：`https://matchweb.sports.qq.com/matchUnion/list?today=YYYY-MM-DD&startTime=&endTime=&columnId=100000&index=3&isInit=true&timestamp=`（`100000` NBA / `100008` CBA / `100343` WCBA）
2. 取流：`https://info.zb.video.qq.com/?liveid={liveId}`（需带 `TENCENT_COOKIE` 会员 Cookie）；无 `liveId` 或未登录时返回 `iretcode 1001`（直播状态异常），线路显示为不可用并带原因
3. 腾讯页面（`sports.qq.com/kbsweb/game.htm?mid=…`）不内嵌 m3u8，匿名无取流接口，故只做 liveId 探测

### HLS 代理

`/api/hls` 现在按**重定向后的最终地址**（`r.url`）解析相对分片与 `URI="..."`——咪咕直播会 302 到 `hlsztemgsplive.miguvideo.com:8080`，按原始地址解析会拿到 661；Referer 按域名切换（miguvideo → `https://www.miguvideo.com/`，其余 → `https://play.88player.top/`）。

## 日期菜单与画质（v1.3 新增）

- 每个赛程分页顶部一条横向滑动日期栏（`#date-bar`）：显示分类内全部比赛日期，按钮为 `MM-DD / 今天·明天·周X · N 场`，默认选中今天（当天无赛程则取最近有赛程的一天），切换 Tab 重置
- 交互：点击切换当天赛程；鼠标拖拽横向滚动、滚轮横滚、选中项自动居中；`NBA数据` Tab 隐藏日期栏
- 画质：hls.js 关闭 `capLevelToPlayerSize`、`abrEwmaDefaultEstimate=6Mbps`，`MANIFEST_PARSED` 时把 `startLevel` 指向分辨率/码率最高档，之后 ABR 自适应；播放条显示当前档位（`720p · 2085kbps`，无 RESOLUTION 信息时用 `videoVideoWidth/Height` 兜底）
- 咪咕官方登录态（`MIGU_USER_ID`+`MIGU_TOKEN`）按 5→4→3 码率顺序尝试，匿名固定 rateType=3（实测 4/5/6 返回 409）；匿名 2=标清、3=高清，两者都是 2Mbps 720p
- 实测 88player 与咪咕匿名线路均为单档 720p（2085kbps），线路本身无 1080p 源

## 16 天赛程与腾讯赛程补齐（v1.4 新增）

- 赛程窗口：北京日期今天起 16 天（今天 + 往后 15 天），前端日期栏同步显示全部窗口日期
- 88kanqiu `/match/{1,2,4}/live` 本身只列 4 天且无分页/日期参数，超出部分由腾讯 `matchUnion/list` 补齐：
  - `https://matchweb.sports.qq.com/matchUnion/list?today={START}&startTime={START}&endTime={END}&columnId={COL}&index=3&isInit=true&timestamp=`，`COL` = `100000` NBA / `100008` CBA / `100343` WCBA
  - 行字段：`mid`（`100000:10022600368`）、`startTime`（`YYYY-MM-DD HH:MM:SS`）、`leftName`、`rightName`、`liveId`、`isPay`；方向按列不同：**NBA（100000）左客右主，CBA/WCBA（100008/100343）左主右客**，`getTencentSchedule` 用 `homeLeft = col !== '100000'` 统一
  - 过滤噪音行：含 `《|》|回顾|集锦|节目|前瞻|赛后|采访|Tip-Off|录播|花絮|发布会|训练|NBA TV`，或左右队名为空
  - 去重：同一天主客队与站点已有场次相同则跳过（站点场次保留原始数字 id 和站点线路）
  - 腾讯补齐场次：`id = tc-{columnId}-{midSuffix}`、`ext:"tencent"`、`href:""`；是否直播按 `startTime-5min ~ startTime+3.2h` 计算
- 腾讯补齐场次点开：`resolveGame` 走 `findTencentMeta`（不请求站点 `/live/{id}/source`），仍按队名匹配出咪咕官方线路；腾讯体育官方只有 `liveId` 非空时才能取流，否则显示「腾讯无该场直播ID」
- 腾讯赛程缓存 10 分钟；`/api/streams`、`/api/box` 的 id 校验已放宽为 `^(\d+|tc-\d+-\d+)$`
- 实测：NBA 123 场 / 15 天（12-25 腾讯只有「精彩回顾」无正赛）、CBA 138 场 / 16 天（12-17 19:30 腾讯补齐「北京首钢 vs 福建众腾」等多场 WCBA）

## 比分卡片与已结束场次（v1.5 新增）

- 比分来源：腾讯赛程行的 `leftGoal`/`rightGoal`/`matchPeriod`/`quarter` 字段（按上述 `homeLeft` 取向换算 `homeScore`/`awayScore`；`matchPeriod`: `0` 未开赛 / `1` 进行中 / `2` 已结束）
- `getTencentSchedule` 行新增 `status`、`homeScore`、`awayScore`、`quarter`；`mergeSchedule` 改 `applyTcState`：
  - 腾讯补齐场次直接带状态与比分
  - 站点已有场次按「同日 + 主客队名命中」匹配后贴状态与比分（保留站点 id 与站点线路）
  - `finished` → `status:"finished"`、`live:false`、`label:"已结束"`；`live` → `status:"live"`、`live:true`、`quarter` 原样带回
- 前端卡片：
  - 已结束：中间显示 `主队得分 : 客队得分`，底部 `已结束` + `点击看技术统计 ▸`，整卡可点
  - 直播中：中间显示实时比分（有比分时），状态行 `直播中 · 第N节`
  - 未开播：保持 `VS` + `未开播 · 开赛后刷新`
- 点击已结束卡片 → `openPlayer(id, 'stats')`：直接进「技术统计」子页签并隐藏底部线路条（`.player-box.stats-open .player-foot{display:none}`）；切到「直播」子页签时才懒加载线路（`state.streamsLoaded` 门控）
- 实测（2026-12-17 20:59）：NBA 当日 13 场全部 `finished`，`凯尔特人 119:114 奇才` 点击直达技术统计（球队对比 + 两队球员表）；切回「直播」后咪咕官方回放可用（1280×720）
- 边界：CBA/WCBA 的 `/api/box` 已由 v1.7 接入球探数据（WCBA 无数据时返回 `available:false`）；无腾讯赛程匹配的站点场次没有比分，卡片保持原样

## 播放逻辑

- 点击「直播中」卡片进入播放层，自动选最优可用线路，hls.js 播放
- 线路 chips 显示延迟/不可用，手动可切
- 网络错误 2s 重试当前线路；连续失败自动切下一条；全挂 6s 后重新拉取线路
- 播放层每 60s 静默重拉一次线路（签名过期自动换新）；赛程页每 2 分钟自动刷新
- 有音源自动播放被浏览器拦截时，自动降级为静音播放

## 文件

- `server.mjs` 聚合后端（无依赖；含赛程/线路解析、HLS 代理、ESPN 统计与单场 box score）
- `public/index.html` / `style.css` / `app.js` 前端
- `public/vendor/hls.min.js` hls.js 1.5.17
- `public/manifest.webmanifest` 可「添加到主屏幕」
- `shots/` 验证截图（`date16_*` 为 16 天赛程与腾讯补齐场次截图）
- `test_proxy.mjs` / `shot.mjs` / `shot_stats.mjs` 自测与截图脚本

## 已知边界

- 源只在比赛直播时段出现，未开赛/已结束站点返回空列表；开赛后点「刷新」或重新进入即可
- 个别比赛站点本身无源（8 条线路中 3 条可用属正常）
- paps 类线路需要 Chrome；没装 Chrome 时这几条会显示「不可用」，其余线路照常播放
- 腾讯补齐场次没有站点线路，腾讯无 `liveId` 时仅剩咪咕官方线路（无咪咕匹配时显示「线路不可用，稍后重试」）
- 比分来自腾讯赛程缓存（10 分钟）；站点场次若在腾讯赛程表中匹配不到，则卡片不显示比分
- 12-25 NBA 无正赛（腾讯当日只有「精彩回顾」），该日不出现在 NBA 日期栏；01-01 之后的赛程尚未放出

## 技术统计界面（虎扑风，v1.6 新增）

- 数据源不变：`/api/box` → ESPN summary。`server.mjs` 的 `getBox` 扩展返回：`linescores` 每节比分、`scoring` 得分走势（仅保留比分变化的 scoringPlay）、`dnp` 未出场名单、`leaders` 本场得分/篮板/助攻王、`record` 战绩、`venue`。
- 前端 `renderBox(j)` 重写为浅色卡片布局（`public/app.js` + `public/style.css` 的 `.hp-*` 样式）：
  - 深色比分区：客队（左）/ 主队（右），中间比分、状态（已结束 / 进行中·第N节）、日期时间
  - 节比分表（第1-4节 + 加时 + 总分）
- 无得分走势图（v1.6 按要求移除，`/api/box` 的 `scoring` 字段保留）
  - 两队球员表：球员（头像/先发/位置，左侧固定列）、时间、得分、篮板、助攻、投篮、三分、罚球、抢断、盖帽、失误、犯规、±；含总计行与命中率行；`<details>` 列出本场未出场球员
  - 球员PK：两队得分最高球员对比（得分/篮板/助攻/投篮/三分，橙蓝双向条）
  - 本场数据王：得分/篮板/助攻三项全场最高
  - 球队统计：得分、篮板、助攻、投篮/三分/罚球命中率、抢断、盖帽、失误、犯规 双向对比条
- 直播中比赛每 5 秒静默刷新一次（`BOX_POLL_MS=5000`，递归 setTimeout 不叠加请求；隐藏页面暂停；不闪烁、不重置滚动位置；比赛结束自动停止）；`stats-open` 时底部线路条隐藏。
- 边界：投篮热图未实现（ESPN summary 无可靠出手坐标）；CBA/WCBA 技术统计由 v1.7 接入球探数据。
- 验证：1280×950 桌面 / 390×844 手机，`shots/hp_desktop_1..4.png`、`shots/hp_mobile_1..4.png`（2026-12-17，凯尔特人 119:114 奇才）。

## WCBA 官方线路补齐（v1.6）

- 站点 134634 北京北汽 vs 福建金篮 的 3 条「线路C5」全是 `rrty-sound.hunbiad.cn/rrty/hd-zh-2-3958971_gqzm.m3u8` 403（CDN 封禁），原有匹配逻辑打不中咪咕场次，导致只剩 3 条不可用线
- 修复后 `officialLines` 命中咪咕场次 120000600507，liveList 取「赛场原声」（pID 970205869），匿名即可出流（720p），`/api/streams?id=134634` 首条即 `咪咕官方 · 赛场原声 ok`
- 同一场次腾讯 `100343:2318124` 无 `liveId`（显示「腾讯无该场直播ID」）；咪咕多解说/多视角线路（CBA 场次 1–4 条）随 liveList 一起展开

## 多联赛技术统计（v1.7 新增）

- 数据源路由：`getBox(id, override)` 读取 `findGameMeta(id)` 的联赛键（`nba` → ESPN；`cba` / `wcba` → 球探）
- 球探/新球体育（`titan007.com`）不能直连（Node/curl 被断），统一走本机无头 Chrome（CDP 9334）在页面源内 `fetch`：
  - 赛程：`https://zq.titan007.com/jsData/matchResult/26-27/l{SclassID}_1_2026_12.js`（月度 JS，`arrTeam` + `arrData`，含 `matchID / 主队ID / 客队ID / 主分 / 客分`），按队名相似度 + 日期匹配
  - 技术统计：`https://zq.titan007.com/jsData/tech/{id[0]}/{id[1:3]}/{id}.js`（如 `743701` → `/jsData/tech/7/43/743701.js`），解析 `twoData` 中两队球员行（号码、位置、姓名、时间、得分、篮板、助攻、投篮、三分、罚球、抢断、盖帽、失误、犯规）与总计/命中率行
- 联赛 SclassID：CBA = 5，WCBA = 36
- 返回字段与 ESPN 版一致（`teams / athletes / teamStats / leaders / linescores`），`sport="cba"`；`league` 回显前端标题
- 前端：`renderBox` 自动适配无 `linescores`（球探无节比分，节比分表隐藏）；CBA 标题显示「主队 vs 客队 · CBA」
- 实测 12-17：CBA `133979` 福建晋江 82:98 北京控股（两队 10 人球员表 + 14 项球队统计 + 球员PK + 数据王）；WCBA `134634` 返回「该场暂无球员技术统计」
- 「篮球综合」Tab 与 `/api/games?key=misc` 已移除（站点 `/match/4/live` 无有效内容）

## 实时比分页（v1.8 新增）

- 顶部 Tab 第 1 位新增「实时比分」（默认打开）：`#live-view` 展示今日及进行中的 NBA/CBA/WCBA 全部场次
- 三段分组：直播中（红点、实时比分、`直播中 · 第N节`、点击观看）→ 未开始 → 已结束（比分、点击看技术统计）
- 每 5 秒静默轮询 `/api/live`：比分变化时整行加 `.bump`（分数弹跳高亮 0.9s），不整页重绘、不闪屏；右上角显示「更新于 HH:MM:SS · 每 5 秒自动刷新」
- 直播中卡片点开 → 播放层；已结束卡片点开 → 技术统计（CBA 走球探，NBA 走 ESPN）
- 验证截图：`shots/live_desktop.png`、`shots/live_desktop_cba.png`、`shots/live_mobile.png`


## 技术统计实时同步（v1.9）

- 轮询：技术统计面板在比赛进行中每 5 秒静默刷新（`BOX_POLL_MS = 5000`，递归 `setTimeout`，上一次返回后才排下一次，不叠加请求；`document.hidden` 时跳过；切走页签/关闭播放层清定时器；比赛结束（`state=post`）自动停）
- 触发条件：服务端返回 `state=in`，或当前选中的场次在赛程里为直播中（`live/status=live`）——开赛初期统计尚未生成时也会持续轮询，出数据即显示、结束即停
- 服务端缓存：直播场次的 `/api/box` 缓存 3 秒（NBA/ESPN 与 CBA/球探一致），非直播场次 30 秒；前端请求带 `&_=Date.now()`，响应 `Cache-Control: no-store`，不会被浏览器缓存挡住
- CBA/WCBA 直播态：`titanBox` 按赛程里的场次状态返回 `state:in`、`status:"进行中"`、`period`（取赛程 `quarter`），比分头部优先用赛程实时比分（`homeScore/awayScore`），与技术统计来自同一场次；技术统计球员数据取球探 `tech/{id}.js`，由球探在比赛中更新
- NBA：ESPN summary 的 `state/period/displayClock` 直接驱动头部「进行中 · 第N节 mm:ss」与两队比分、球员表、球队对比、球员PK、本场数据王的整块刷新
- 实时比分看板轮询同步改为 5 秒（`/api/live`）
- 实测（无头 Chrome，2026-12-17 21:50）：对 `/api/box?id=133979` 强制标记直播态后，4 秒内 1 次请求 → 15 秒时 3 次（5 秒节奏）→ 模拟结束标记后定时器清空、不再请求；刷新过程中面板 `scrollTop=300` 保持不变、24 行球员表正常渲染


## 浅色赛程菜单页（v2.0 新增）

- 联赛页（NBA / CBA / 男篮亚洲杯 / 奥运男篮 / 男篮世锦赛）改为 ESPN「Games & Scores」风格的浅色页面：`#menu-view`，大标题 `NBA GAMES & SCORES`（按联赛切换），白色工具条 + 白底比分卡（左侧主卡 + 右侧数据栏），选中菜单页时 `main.menu-mode` 全宽铺底
- 工具条：月份下拉（`#m-month`，16 天窗口内所有月份，切换即跳到该月首个有赛程的日期）；周日~周六 7 天日期条（`#date-bar`，窗口内可点，其他 disabled，选中下划线，有赛程点金点，今天有标记）；`隐藏比分` 开关（`#hide-scores`，持久化 `localStorage.hideScores`，隐藏比分/战绩/数据栏数值）
- 卡片：客队（左，logo + 队名 + 战绩）— 中间比分 + 状态（直播中红点 + `第N节 mm:ss`，已结束，或未开赛 + 日期 + 开赛时间）— 主队（右）；下方「▶ 观看」「技术统计」；底部「● 直播源 · 咪咕 / 腾讯体育」；未开赛时观看按钮置灰；点按钮或卡片空白处进入播放层对应页签
- 右侧数据栏：`赛季领先`（未开赛：ESPN 球队赛季场均得分王 PPG/RPG/APG，含头像/号码/位置）或 `本场之星`（进行中/已结束：`/api/box` 两队得分最高球员 得分/篮板/助攻）；4 路并发懒加载，加载中显示骨架屏；CBA/WCBA 未开赛无数据时自动收起右栏、卡片单列
- 服务端新增：
  - `GET /api/day?key=nba&date=YYYY-MM-DD` → 该日卡片数据（`state` pre/in/post、`detail`、`homeLogo/awayLogo`、`homeRecord/awayRecord`、ESPN 比分与状态；ESPN 按美东日期归档，自动探测 D-1/D/D+1 三天比分板并按主客队配对；返回 16 天窗口 `window.start/end`）
  - `GET /api/seasonleaders?abbrs=OKC,CHA` → 两队赛季领先（ESPN core `teams/{id}/leaders` 的 pointsPerGame 榜首 → athlete + statistics，10 分钟缓存）
  - `/api/box`（ESPN）运动员补充 `jersey` 字段（CBA 球探版同样带号码）
- 定时：菜单页每 15 秒静默刷新 `/api/day`；顶部刷新按钮按当前页签刷新；`/api/games` 仍供实时比分/统计/直播页与日期条计数使用
- 验证截图：`shots/menu_today_desktop.png`、`shots/menu_pregame_desktop.png`、`shots/menu_today_mobile.png`、`shots/menu_hide_scores_desktop.png`、`shots/menu_cba_desktop.png`、`shots/menu_open_stats.png`


## 画质优先与流畅度（v2.1 新增）

- **候选画质探测**（`server.mjs`）：`probe()` 成功后再解析画质——
  - 主清单：读所有 `#EXT-X-STREAM-INF` 的 `RESOLUTION` / `BANDWIDTH`，取最高档；
  - 媒体清单：取首个分片前 512KB（Range），在 H.264 Annex-B 里找 SPS NAL（type 7），去防竞争字节后按 exp-golomb 解出 `pic_width_in_mbs` / `pic_height_in_map_units` 与裁剪，得到真实 `width × height`（加密流/ fMP4 跳过，交给播放器显示）；
  - 候选字段新增 `width / height / kbps`，芯片显示 `1080p 1957ms`，tooltip 带 `1920×1080 · kbps`。
- **自动选线按画质排序**：`ok 优先 → 分辨率/码率降序（height×10000+kbps）→ 官方线路 → 延迟`；实测 134393/134394 自动选中 `线路X(原声)1`（1920×1080），此前按延迟排会落到 720p 的 paps 线。
- **播放器 Hls 配置**（`playIndex`）：`maxBufferLength 60`、`maxMaxBufferLength 120`、`maxBufferSize 90MB`、`backBufferLength 30`、`liveSyncDurationCount 3`、`liveMaxLatencyDurationCount 8`、`startFragPrefetch`、`testBandwidth:false`（跳过起播测速，直接按最高档起播）、`abrEwmaDefaultEstimate 12Mbps`、`abrBandWidthFactor 0.95`、`fragLoadingMaxRetry 4`。
- **清晰度选择**：多码率主清单时 `#p-quality` 变为下拉（`最高（1080p · xxxkbps）` / `自动` / 各档），偏好存 `localStorage.qpref`，默认锁定最高档；单码率流隐藏下拉，分辨率并入状态行 `正在播放：线路名 · 1080p（via）`，`title` 显示 `当前画质 1920×1080`。
- **卡顿自降档**：锁定高画质时若 `video` 持续 `waiting` ≥3.5 秒，自动切回自适应（`hls.currentLevel=-1`，`qpref=auto`，状态提示「网络波动，已自动切到自适应画质」），恢复流畅优先；`playing` 事件清掉计时器。
- **HLS 代理流式转发**：媒体分片改为边收边发（ReadableStream → `res.write` + drain 背压），不再整段缓冲；`Cache-Control: public, max-age=60`（分片不可变，重试/回看不回源）；`Accept-Encoding: identity` 避免解压开销；客户端断开即 abort 上游；播放列表仍 `no-store` 并改写 URI。
- 实测（无头 Chrome CDP，2026-12-18 10:33）：打开今日 NBA 直播 → 自动 `线路X(原声)1 · 1080p（88player）`，`video.videoWidth×videoHeight = 1920×1080`，`readyState 4`，`paused=false`，`buffered 0–10s`，`hls.bandwidthEstimate` 64–169 Mbps；截图 `shots/quality_live_desktop.png`。
- 限制：paps 系线路（M⑥/Q⑤）分片为加密或不带 SPS 可读信息时无法静态探测分辨率，按原延迟排在已探测线路之后，仍可手动点选。

## 日历弹层与球员资料卡（v2.2 新增）

- **ESPN 风格月历**：工具条左侧月份按钮 `#m-month-btn`（`2026年12月` + 日历图标 + ▾）点击弹出 `#m-cal-pop` 浮层——顶部 `‹ 2026年12月 ›` 与 `TODAY`；周标题 周日~周六；7 列网格，每格上方小号日期数字，下方该日场次数大号粗体 + `GAMES`（无赛程只显示日期，灰色；窗口 ±45 天外禁用）；选中日黑底白字，今天金色小标记；点日期关闭浮层并切换 `state.date` 加载该日；`‹/›` 翻月重新拉 `/api/calendar`；点浮层外/Esc 关闭；手机端浮层 fixed 居中（宽 `min(94vw,392px)`，最大高 76vh 可滚）
- 日期条可操作范围由 16 天扩为 **今天 ±45 天**（`menuWindow()`），服务端 `/api/games` 仍为 16 天窗口；窗口外的 NBA / CBA 场次由 `/api/day` 按需从 ESPN scoreboard / 腾讯月赛程拉取并合并 88kanqiu 主赛程，含队标、战绩、状态
- **球员资料卡**：`#player-card` 覆盖层（`z-index:90`），点击技术统计里任意球员名/头像（两队球员表、球员 PK、本场数据王、本场之星赛季领先）弹出：
  - 顶部队色渐变（队标色 `team.color` + 暗色）+ 队标水印，左侧姓名两行（名/姓或中文名）、标签（`CBA / WCBA 球员` 或球队缩写）、`位置 · #号码 · 球队`、`身高 · 体重 · 年龄`
  - 白卡叠压头图：赛季标签、四大数（得分/篮板/助攻/FG%）、资料格（NBA：大学/出生地/选秀/新秀赛季/年资；CBA：球队/位置/出生日期）、底部「赛季平均」表（GP/上场时间/得分/篮板/助攻/STL）
  - 加载中旋转提示、失败可重试、点背景或 `✕` 或 Esc 关闭
  - 窗口外菜单场次点「观看」自动改为打开「技术统计」（无直播源），窗口内维持原逻辑
- 验证截图：`shots/cal_desktop.png`（月历）、`shots/cal_desktop_day.png`（选 12-14 窗口外 NBA 日）、`shots/cal_mobile.png`、`shots/pc_desktop.png`（NBA 资料卡）、`shots/pc_cba.png`（CBA 资料卡）
- 回归（CDP）：`/api/calendar?key=nba&month=2026-12` → 13 天有赛程；点 12-14 → 6 场；`nba-401910098` 资料 `28` 人；CBA 窗口外 `tc-100008-100110647`（12-10）override 后 `26` 人；窗口内 `134394` 点观看仍进「直播」页签

## 日历修复 + 移除实时比分页（v2.3）

- **日历场次修复**：`getCalendar` 对窗口外 NBA 日期原先按「ESPN 美东日期 = 北京日期」过滤，漏掉全部跨日凌晨场（美东晚间 = 北京次日早上），导致 1 月大部分日期无标记。改为：对本页月份内每个窗口外北京日期 D，拉美东 D-1 与 D 两天的 ESPN scoreboard，按事件 `bjDate` 归桶计数（`mapLimit 6` 并发，同一查询只拉一次），窗口内日期继续用 `/api/games` 计数；CBA 月历不变（腾讯月赛程已按北京日期）。实测 `2026-12` NBA 28 天有赛（12-10、12-25 真实无赛，与 `/api/day` 一致）、`2027-01` 31 天全部有数（01-05:6、01-10:6、01-17:7、01-20:7 与 `/api/day` 逐日一致）；CBA 12 月 31 天有数（12-10:7、12-14:6、12-17:4 一致）。
- **移除实时比分页**：顶部导航去掉「实时比分」（`TABS` 第一项），删除 `#live-view` 区块及 `loadLive/scoreSig/liveRowHtml/renderLive/liveState`、5 秒轮询、刷新分支；服务端删除 `/api/live` 路由；默认页改为 NBA 赛程菜单（`state.tab='nba'`，初始化直接 `loadGames()`）。菜单页 15 秒自动刷新、顶部刷新按钮、直播/统计/播放层逻辑不变。
- 验证截图：`shots/cal_fixed_desktop.png`（12 月日历 28 天有数）、`shots/home_desktop.png`、`shots/home_mobile.png`（默认 NBA 页，无实时比分 Tab）；服务端 PID 27900，端口 5178。

## 足球板块（v2.4 新增）

- **入口**：顶部导航在 CBA 之后新增「足球」Tab（`TABS key='soccer'`）；页内联赛条 `#league-bar` 七个热门联赛：英超 `fb-epl`、西甲 `fb-laliga`、中超 `fb-csl`、德甲 `fb-bundesliga`、欧冠 `fb-ucl`、世界杯 `fb-world`、欧洲杯 `fb-euro`（`SOCCER_LEAGUES` / 服务端 `SOCCER` 表）。
- **布局**：与篮球菜单页完全同一套组件（浅色 ESPN Games & Scores 风格）——标题 `PREMIER LEAGUE GAMES & SCORES` 等、月份日历弹层、周日期条、隐藏比分开关、赛程卡片（队徽/队名/战绩/开赛时间或比分/观看+技术统计按钮/直播源行）；右侧栏未开赛显示**联赛积分**（前 5 名：积分/净胜，ESPN standings），已结束/进行中显示**本场之星**（两队各 1 人：进球/助攻/射门，取 `/api/box` 的 `stars`）。
- **赛程数据**：ESPN soccer scoreboard 按北京日期逐日拉取（16 天窗口，`mapLimit 6`）→ `/api/games?key=fb-*` 与 `/api/day?key=fb-*&date=`。事件映射：`id=fb-{slug}-{espnId}`，`home/away` + `homeLogo/awayLogo` + `homeRecord/awayRecord`（总战绩）+ `homeScore/awayScore`（未开赛为空）+ `state` + `detail`（上半场/下半场/中场/加时 + 分钟）。ESPN scoreboard 的 `dates` 区间参数无效（返回 0），必须逐日请求。
- **直播源匹配**：88kanqiu.tw 足球分类（`/match/8|9|14|7|12/live`）与篮球相同的 `parseGames`，按「北京日期 + 开赛时间」挂 `liveId`；同一时间多场时用队名别名表 `SOC_CN`（88kanqiu 中文名 ↔ ESPN 英文名，英超/西甲/德甲 56 支球队全覆盖）精确配对（如 12-19 英超 23:00 三场 → 133301/133302/133303）。前端 `openPlayer` 把 `state.selected.streamId = liveId`，`loadStreams`/`scheduleRefresh` 走 `/api/streams?id={liveId}`（原 88kanqiu 解析、探活、画质探测全部复用）；无 `liveId` 或未开赛时「观看」按钮禁用。中超 88kanqiu 页面当前无列表，故中超暂无 `liveId`。
- **技术统计面板**（`renderSoccerBox`，`/api/box?id=fb-{slug}-{espnId}`）：深色头图（客/主队徽 + 比分 + 状态 + 时间）→ **比赛事件**（分钟、进球/黄牌/红牌/换人/其他图标、原文事件、右侧球队标签，按分钟升序）→ **球队统计**（12 项对比条：控球率、射门、射正、射门转化率、传球、传球成功率、传球成功率占比、角球、犯规、越位、黄牌、红牌、扑救、神扑、解围、抢断、拦截等 ESPN 提供项）→ **本场之星** → **两队球员表**（进球/助攻/射门/射正/犯规/黄牌/红牌/扑救，首发在前，按进球降序；球员名可点开资料卡，复用 `/api/player` ESPN 接口）。
- **接口**：新增 `GET /api/soccer/standings?key=fb-*`（ESPN standings，缓存 600s）；`/api/box` id 正则扩展 `fb-[a-z0-9.]+-\d+`；`getCalendar?key=fb-*` 按 88 场次逐日计数（月份前后各多拉 1 天以覆盖时区差）。
- **验证（CDP，2026-12-18 11:20）**：足球 Tab → 英超默认 12-19，4 场，右侧「联赛积分」Arsenal 34 / Man City 28 / Brighton 27 / Liverpool 26 / Brentford 25；12-15 已结束场 `Hull City 2-0 Tottenham Hotspur` → 事件 19 条、球员 40 行、球队对比 12 行、本场之星 2 人；德甲切换 → `BUNDESLIGA GAMES & SCORES`，5 场；欧冠/世界杯 → 空日提示「这一天没有赛程」；月历 12 月 19 天有赛（1、2、3…均有标记）；截图 `shots/soccer_epl_desktop.png`、`soccer_bundesliga_desktop.png`、`soccer_box_desktop.png/2/3`、`soccer_epl_mobile.png`、`soccer_box_mobile.png`、`soccer_cal_desktop.png`。
- 限制：ESPN 不提供中文队名/人名（保持英文）；足球「观看」仅在未来/直播场次且 88kanqiu 有对应 page 时可用（历史场次 88kanqiu 不保留列表，按钮禁用并标 `title="该场暂无可用直播源"`）；足球无「节比分」与「球员PK」区块（足球无此概念，按 Hupu 足球统计习惯改为事件流 + 球员表）；NBA 球员资料卡仍走 `/api/player?league=nba`，足球球员同理。


## 篮球归组 + 足球球员资料卡（v2.5）

- **顶部两级导航**：顶栏改为三个大 Tab —— `篮球`（key `basket`）、`足球`（key `soccer`）、`NBA数据`（key `stats`）。篮球 Tab 下用原来的 `#league-bar` 平铺 5 个篮球联赛：NBA / CBA / 男篮亚洲杯 / 奥运男篮 / 男篮世锦赛；足球 Tab 下平铺 7 个足球联赛：英超 / 西甲 / 中超 / 德甲 / 欧冠 / 世界杯 / 欧洲杯。切大 Tab 后各记各的选中联赛（`state.bleague` 默认 `nba`，`state.league` 默认 `fb-epl`），`curKey()` 统一解析成接口 key；标题由 `MENU_TITLES[state.bleague]` / `SOCCER_LEAGUES[].title` 生成。
- **足球球员资料卡**：`/api/player` 新增 `league=soccer&key=fb-*` 分支 → `espnSoccerPlayer(id, slug, key, name)`，数据取 `https://site.web.api.espn.com/apis/common/v3/sports/soccer/{slug}/athletes/{id}`（`athlete` + `statsSummary`：Starts-Substitute Appearances / Total Goals / Assists / Tackles / Saves / Clean Sheet / Goals Against）。`renderPlayerCard` 新增 soccer 分支：头部 `{联赛名} 球员` 标签、四项核心数据（进球 / 助攻 / 首发 / 抢断或扑救，门将显示扑救）、资料格（球队 / 位置 / 国籍 / 出生日期）、底部「赛季数据」逐行表；卡片头部配色过滤过亮队色（亮度 ≥ 0.62 的队色丢弃，改用副色或深蓝 `#1f3a68`，修正热刺等白队头图白字不可见问题）。
- **修复**：技术统计面板里点球员名原本用 `/^tc-/` 判断联赛，导致腾讯列的 NBA 场次（`tc-100000-*`）被当成 CBA 去 NFT 球员库而空卡；改为按 `eventId` 是否以 `titan-` 开头判断（CBA/WCBA 球探数据 vs NBA/WNBA ESPN）。
- **验证（CDP，2026-12-18 11:28）**：顶栏 `篮球 / 足球 / NBA数据`；篮球联赛条 5 项默认 NBA，切 CBA 标题 `CBA GAMES & SCORES`，男篮亚洲杯 `FIBA ASIA CUP GAMES & SCORES`；足球联赛条 7 项；英超 12-15 赫尔城 2-0 热刺 → 点 Pedro Porro 出卡：`英超 球员 · Defender · #23 · TOT · 5' 8" · 150 lbs · 27 岁`，进球 0 / 助攻 1 / 首发 8 / 抢断 13，赛季数据 4 行；NBA 回归（`tc-100000-10022600381` → Toumani Camara 卡正常）；手机 390×844 联赛条可横向滚动。截图 `shots/grp_desktop_basket.png`、`grp_desktop_basket_cba.png`、`grp_desktop_soccer.png`、`grp_desktop_soccer_card.png`、`grp_desktop_nba_card.png`、`grp_mobile_basket.png`、`grp_mobile_soccer.png`。
- 服务端 PID 11588，端口 5178。

## 赛历升级：FIBA世界杯命名 / NBA数据归入篮球 / 晋级赛对阵图（v2.6）

- **命名**：篮球联赛条 `男篮世锦赛` → `FIBA世界杯`（`BASKET_LEAGUES`，标题仍为 `FIBA WORLD CUP GAMES & SCORES`，接口 key `world` 不变）。
- **NBA数据并入篮球**：顶栏只保留 `篮球` / `足球` 两个大 Tab；`BASKET_LEAGUES` 末尾新增 `{key:'stats', label:'NBA数据'}`，选中即切到 `#stats-view`（`isStats()` = `tab==='basket' && bleague==='stats'`；`applyView()` 统一切视图，`main.stats-mode` 解除 1080 限制）。
- **NBA数据页浅色化**：`#stats-view` 局部重定义 CSS 变量（`--panel:#fff --line:#e3e6ea --text:#111 --muted:#6b7280`），页面底色 `#f1f2f4`、白色圆角卡片、浅灰表头、深灰文字，与赛程菜单页同一视觉语言；`standings` / `leaders` / 子 Tab 全部跟随浅色。
- **晋级赛对阵图（2K 风格）**：新增 `bracket.mjs` + `GET /api/bracket?key=`；前端 `#bracket` 放在篮球/足球联赛条下方，随联赛切换自动加载/隐藏。数据源 ESPN scoreboard：
  - NBA：季后赛月份（4 月按天 4/15–4/30，5/6 月按月）+ `standings?season=Y` 取 `playoffSeed`；轮次取 `competitions[0].notes[0].headline`（`East/West 1st Round` / `Semifinals` / `Finals` / `NBA Finals`），系列赛胜场取 `series.competitors[].wins`；输出 `2026 NBA 季后赛对阵`（西部 / 东部各 4-2-1，中间总决赛），文字示例 `NBA总决赛：第 1 场 - New York Knicks @ San Antonio Spurs：2026年6月4日`。
  - 奥运男篮：`mens-olympics-basketball` 2024-08（Quarterfinal/Semifinal/Gold Medal Game）→ `2024 奥运男篮淘汰赛`。
  - 足球淘汰赛：欧冠 `uefa.champions` 2026-03~05（round-of-16/quarterfinals/semifinals/final，两回合总比分+点球注释判定晋级）、世界杯 `fifa.world` 2026-06~07（32 强→决赛五轮）、欧洲杯 `uefa.euro` 2024-06~07。
  - 无淘汰赛数据或非淘汰赛联赛（英超/西甲/中超/德甲、CBA、亚洲杯、FIBA世界杯）返回 `available:false` 不渲染。
- **对阵图 UI**：深蓝渐变卡片（`radial-gradient`），左半区 / 右半区各列 `justify-content:space-around` 形成阶梯；系列赛两块队色渐变行（`--tc` 队色 + color-mix 压暗），左侧大号胜场/比分、`(种子)`、队名（篮球用中文队名、足球用缩写）、右侧圆形队徽；已结束系列赛负方行降透明度；中间绿色渐变总决赛箱（大号比分 + 名字大写 + 队徽，未产生时显示「总决赛 待定」）；底部黑底说明条；`br-grid.wide` 列宽压缩适配 32 强九列；手机端横向滑动（标题旁「左右滑动查看」提示）。`brLum()` 对浅色队色自动切深色文字。
- **验证（CDP，2026-12-18 11:43）**：`/api/bracket?key=nba` → available，西部 `OKC(1)4-PHX(8)0 / LAL(4)4-HOU(5)2 / DEN(3)2-MIN(6)4 / SA(2)4-POR(7)1`，东部 `DET(1)4-ORL(8)3 / CLE(4)4-TOR(5)3 / NY(3)4-ATL(6)2 / BOS(2)3-PHI(7)4`，总决赛 `NY 4-1 SA`；`fb-world` → 五轮 16/8/4/2/1，决赛 `ESP 1-0 ARG`；`fb-ucl` → 决赛 `PSG 点球 4-3 胜 ARS`；`fb-euro` → 决赛 `ESP 2-1 ENG`；`olympic` → `USA 98-87 FRA`。UI：篮球 Tab 联赛条 `NBA | CBA | 男篮亚洲杯 | 奥运男篮 | FIBA世界杯 | NBA数据`；NBA 数据浅色页正常；截图 `shots/br_nba_desktop.png`、`br_ucl_desktop.png`、`br_world_desktop.png`、`br_nba_mobile.png`、`br_world_mobile_page.png`、`stats_light_desktop.png`、`stats_light_mobile.png`。
- **限制**：Bracket 展示的是最近一届已结束/进行中的淘汰赛（如 12 月显示 2026 年 4–6 月的 2026 季后赛），非当前常规赛期间无对阵；足球对阵两回合/半区分组按比赛时间顺序切分，非官方种子树；CBA / FIBA世界杯 / 亚洲杯 ESPN 无淘汰赛事件，暂不渲染。

## 对阵图按赛程自动放出 / 收起（v2.7）

- **规则**：对阵图只在「当前届淘汰赛赛程已公布且未结束」时显示，平时常规赛/休赛期自动隐藏。
  - 当前届年份按今天推算：NBA 7 月起算下一赛季（2026-12 查 2027 年 4–6 月）；欧冠 6 月起算下一届（查次年 2–6 月）；世界杯（4k+2 年）与欧洲杯（4k 年）8 月起算下一届；奥运男篮（4k 年）9 月起算，查 7–8 月。
  - 该届淘汰赛事件存在即「赛程已排好」；最后一个事件（决赛）结束超过 72 小时后隐藏（`tooOld`，`TAIL_MS = 3*86400000`）。
  - 不再回退显示上一届：2026-12-18 实测 `nba/fb-ucl/fb-world/fb-euro/olympic` 全部 `available:false`（NBA 2027、欧冠 2027 等赛程 ESPN 尚未排出）。
- **NBA 查询优化**：4/5/6 月查询加 `limit=1000`（月查询 100 条上限会截掉季后赛），3 次请求取代原先 18 次按天请求；验证 `202604&limit=1000` 返回 144 场含 42 场 post-season。
- **实时同步**：`/api/bracket` 缓存按可用状态区分——可用 30 秒、不可用 5 分钟；前端在赛程菜单页每 30 秒 `loadBracket(true)` 静默轮询（比较去掉 `updatedAt` 后的签名，内容无变化不重绘）。效果：季后赛开打/赛程一公布，最多约 30–60 秒自动出现在页面；系列赛大比分变化同步刷新；决赛结束后自动收起。
- **单场淘汰 completed 修正**：奥运淘汰赛 `completed` 改读 ESPN `status.type.completed`；足球两回合 `completed` 改读末回合 `status.type.completed`，未踢完不判晋级、不标已结束。
- **可测试开关**：`BRACKET_NOW=2026-04-20T12:00:00+08:00` 环境变量可模拟当前时间（不设则用真实时间）。
- **验证**：日期门控脚本 2026-04-20→NBA/欧冠 YES；2026-07-05→世界杯 YES；2026-07-25→世界杯 no；2026-06-25→NBA no（ended）；2026-10-15、2026-12-18→NBA no。UI 实测（无刷新）：正常服务器隐藏 → 切 `BRACKET_NOW=2026-04-20` 服务器 40 秒内自动出现「2026 NBA 季后赛对阵」（截图 `shots/gate_active_desktop.png`）→ 切 `BRACKET_NOW=2026-10-15`（赛季结束）后 40 秒内自动隐藏。

## 只保留男子赛事 + 技术统计头像 + CBA 队标（v2.8）

- **男子赛事过滤**：服务端统一 `WOMEN_RE = /WCBA|WNBA|女篮|女足|女子|女性|女超|女甲|women/i`；`parseGames`（88kanqiu 所有分类）、腾讯赛程/月表（`getTencentSchedule` / `tcRowsFromJson`）、`mergeSchedule`、`getGames`、`buildDay` 全部过滤；`TC_COLS.cba` 去掉 `100343`（WCBA 列），`TENCENT_COL` 去掉 wcba，`leagueKey` 不再识别 WCBA。2026-12-18 实测 CBA 84 场 0 场女子（此前含 53 场 WCBA），日历 12-18 由 13 场降为 10 场；nba/asiacup/olympic/world/fb-* 均为 0。
- **CBA 队标**：`CBA_LOGO`（20 队 + 别名：北京首钢→beijing、浙江浙商证券/浙江方兴渡→guangsha、四川锦城/四川丰谷→sichuan、长白山→jilin、宁波→image.cbaleague.com、深圳→sd.qunliao.info 等）；`cbaLogoOf(name)` 在 `getGames`、`mergeSchedule`（含重复场次）、`buildDay`、`titanBox` 球队、球员卡 `team.logo` 统一填充。
- **腾讯图床防盗链**：`mat1.gtimg.com` 带 `Referer: 127.0.0.1` 返回 403、无 Referer 200。页面头部加 `<meta name="referrer" content="no-referrer">`，所有 `<img>`（菜单卡队标、技术统计队标、球员卡背景标、对阵图、排名）统一不带 Referer，实测 CBA 菜单 8/8 队标加载。
- **CBA 技术统计头像**：球探图片 `https://nba.titan007.com/files/Player/xxx.png` 浏览器直连带 Referer 被拒、Node fetch 被断连；只有 `curl.exe -k -e https://nba.titan007.com/`（不带 Chrome UA）返回 200。新增代理 `/api/titanimg?u=/files/Player/xxx.png`（`spawn('curl.exe', ...)` + 6h 内存缓存 + 校验 PNG/JPEG/RIFF 头，404 兜底），`titanBox` 球员 `headshot`、`titanPlayer` 头像（兼容已编码的代理 URL）、`team.logo` 全部改走代理。实测 CBA 已结束场次技术统计 27 张图 27 张加载成功（18 张球员头像 + 2 张队标），球员卡头像 115px 加载正常、标签改「CBA 球员」。
- **NBA**：ESPN 技术统计头像原本可用（a.espncdn.com）；**足球**：ESPN soccer athlete 无 headshot 字段、`/i/headshots/soccer/players/full/<id>.png` 全 404，无可拉头像，技术统计球员行保持无头像。

## 直播低延迟调优（v2.9）

- **hls.js 播放位置贴近直播边缘**：`liveSyncDurationCount: 3 → 1`（目标落后直播边缘 1 个分片；2s 分片=约 2 秒）、`liveMaxLatencyDurationCount: 8 → 2`（落后超过 4 秒即回直播边）、`maxLiveSyncPlaybackRate: 1.25`（略快播放平滑追赶，不跳帧）；画质偏好 `testBandwidth:false`、`startFragPrefetch`、最高档锁定逻辑保持不变。
- **缓冲参数收紧但保留余量**：`maxBufferLength 60→30`、`maxMaxBufferLength 120→60`、`maxBufferSize 90MB→60MB`、`backBufferLength 30→15`，不影响画质与正常播放流畅度。
- **延迟看门狗 + 回到直播按钮**：播放器底栏新增 `#p-latency`（`index.html` / `style.css`）；每秒对比 `hls.liveSyncPosition` 与 `video.currentTime`——正常显示「● 直播中」，落后超过 1.5s 显示「回到直播 · 落后约 N 秒」（`far` 橙色），点击跳到直播边缘；落后超过 6s（切后台、长时间卡顿）自动跳回直播边缘；VOD/回放（`liveSyncPosition=null`）隐藏按钮。定时器在 `destroyHls` → `state._qCleanup` 清理。
- **服务端 HLS 代理**：对上游清单/分片请求加 `Cache-Control: no-cache`、`Pragma: no-cache`，避免 CDN 返回过期清单（不改 URL 查询串，不影响签名 URL）；分片仍流式转发 + 60s 浏览器缓存。
- **实测**（2026-12-18 12:19 掘金 vs 老鹰 134395，线路X(原声)1 1080p，2s 分片、清单 3 片滑动窗口）：稳定播放时落后清单边缘 0.83–2.45 秒（旧配置目标=3 分片=6 秒 + 8 分片才回收，实际通常落后 8–16 秒）；手动拖后 4 秒后 1.4 秒内显示「回到直播 · 落后约 4 秒」，点击后回到「● 直播中」边缘 2.5 秒；人为拖后 10 秒后 watchdog 2.2 秒内自动追回直播边缘。截图 `shots/latency_live_desktop.png`。
- 说明：技术统计/比分接口本身是实时数据，视频链路仍有一层 HLS 分片与上游转码延迟，因此统计比画面快约 2–5 秒属正常；相比旧配置已压缩 4–10 秒。

## 直播流畅度：服务端扩窗 + 低速缓冲保护（v2.10）

- **根因**：88player 上游直播列表只保留最近 3 个分片（2s/段，窗口 6s）。播放器把目标延迟压在直播沿后 3–5s 时，真实前向缓冲只有 1–2s，上游列表每 6s 才批量更新一次（+3 段），缓冲一空就微卡；把目标延迟直接调大到 5–9s 又会把播放位置顶到 6s 窗口之外，反而更卡。
- **服务端扩窗** `extendHlsWindow()`（server.mjs）：按上游媒体列表 URL 做 key，缓存见过的分片行（含改写后的代理地址），把旧分片接回新列表，对外给出约 12 段（24s）滑动窗口；`#EXT-X-MEDIA-SEQUENCE` 改为窗口最早序号；遇 `#EXT-X-DISCONTINUITY`（换场）清窗口重开；KEY/MAP/ENDLIST/多码率主列表不处理；序列断档时重置；10 分钟未用自动回收。CDN 旧分片实测 60s 后仍可 200 取回，足够覆盖 24s 窗口 + 缓冲。
- **播放器参数**（app.js `playIndex`）：`liveSyncDurationCount 2.5`（目标落后直播沿约 5s）、`liveMaxLatencyDurationCount 4`（8s）、`maxLiveSyncPlaybackRate 1.15`（落后时 1.0–1.15× 追）：目标 5s，窗口 24s，前向缓冲 3–5s。
- **卡顿保护**：`waiting` 持续 ≥300ms 才进入保护模式——目标改 4 段（8s）、上限 6 段（12s），保持 5 分钟，期间无卡顿自动回落；<300ms 的瞬时抖动不触发。3.5s 仍卡才会按原逻辑切自适应画质。
- **验证**：用 ffmpeg 造同样参数的测试直播（1280×720、2s 段、3 段窗口）经 `/api/hls` 代理播放：45s 内 `waiting` 0 次，`hls.latency` 稳定 5.0s，前向缓冲 3–5s；对照（3/8 无追速）延迟 7.1s、缓冲 5–7s、同样 0 卡顿。扩窗后列表 3→6→…→12 段滚动正常。真实 88player 直播在改动中途的一次 45s 采样里前 40s 0 次 `waiting`、缓冲 2.1–5.4s；当日晚间 CBA 开赛后为最终实测窗口。
- 回放/有 `#EXT-X-ENDLIST` 的流不吃这套参数（`relaxForStall` 对无 `liveSyncPosition` 的流直接返回）。

## NFL 板块（v3.0）

- 顶栏第三个板块 `NFL`（`TABS` 增加 `nfl`），赛程页标题 `NFL GAMES & SCORES`，不显示联赛条（只有 NFL 一个联赛）。
- 数据源 ESPN NFL（`/site/v2/sports/football/nfl/scoreboard?dates=YYYYMMDD`，按美东日期逐日拉取后按北京时间归日）：
  - 16 天窗口 `/api/games?key=nfl`、单日 `/api/day?key=nfl&date=`、月历 `/api/calendar?key=nfl&month=`（三个月历接口 key 校验已放行 `nfl`）。
  - 卡片显示球队 logos/战绩；已结束/进行中右侧「本场之星」= 传球/冲球/接球码数最高者（码数、达阵）；未开赛右侧「赛季战绩」= 两队分区排名/净胜分/走势（来自 `/api/nfl/standings`）。
  - NFL 暂未接入直播源（88kanqiu 无 NFL 直播页），「观看」按钮禁用，占位提示 `NFL 暂未接入直播源，可查看技术统计。`
- 技术统计 `/api/box?id=nfl-<eventId>`：
  - 头部：客/主队标、比分、状态（进行中 `第X节 mm:ss` / 已结束）、北京时间。
  - 节比分（Q1–Q4 + 加时 + 总分）、本场之星（头像）、球队统计 12 项对比条（首攻/总码数/传球码数/冲球码数/传球/三档转换/四档转换/失误/控球时间/犯规/被擒杀/防守达阵）。
  - 两队分组球员表：传球、冲球、接球、掉球、防守、抄截、开球回攻、弃踢回攻、踢球、弃踢，列名中文映射（C/ATT→传/接、YDS→码数、TD→达阵…），每名球员带头像（`a.espncdn.com/i/headshots/nfl/players/full/<id>.png`）。
  - 点击球员名弹资料卡 `/api/player?id=<athleteId>&league=nfl`：大学/选秀/年资/出生地 + 赛季四项（传球码数/达阵/抄截/评分，位置不同自动换冲球/接球/防守四项）+ 该分类全部赛季数据行（GP、CMP、ATT、CMP%、YDS、AVG、TD、INT、LNG、SACK、RTG、QBR…）。
- 验证（2026-12-18）：`/api/games?key=nfl` 33 场（12-18 SF 31:21 LAC 已结束）；`/api/box?id=nfl-401873124` 两队 10 个统计分组、89 行球员数据、本场之星 4 人；`/api/player?id=4038941&league=nfl` = Justin Herbert（传球码数 2,603、达阵 13、抄截 14、评分 79.6）；`/api/nfl/standings` AFC/NFC 各 16 队。UI 桌面/手机截图 `shots/nfl_desktop_today.png`、`nfl_desktop_pregame.png`、`nfl_box_desktop.png`、`nfl_player_card.png`、`nfl_mobile.png`。

## 直播源自建聚合 / NFL 与足球可播（v3.1）

- **直播源完全自建，不再依赖 88kanqiu**：`resolveGame` 只走三个适配器——`miguSources`（咪咕视频列表接口 + `playurl`，篮球/足球全联赛，匿名 rateType=3 720p，登录态 4/5 档）、`tencentSources`（`matchweb.sports.qq.com` 列表 + `info.zb.video.qq.com` 取流，NBA/CBA/NFL，`TENCENT_COOKIE` 可拿会员流）、`iptvChannelSources`（iptv-org 中国列表里的 CCTV5/5+/16、广东体育、五星体育、劲爆体育等体育频道，每 10 分钟探活一次）。官方源有可播线路时 IPTV 只保留可播的，否则最多给 8 条。站点 `/live/{id}/source`、`play.88player.top`、`paps` 线路全部移除。
- **NFL 接入直播源**：`TC_TYPE` 增加 `100005: NFL`；`findNflMeta` 用 ESPN 事件（队名、北京时间）匹配腾讯 `columnId=100005` 同一时间窗的场次；`tencentSources` 用 `tcRowStartMin` 取 `x.time`（腾讯列表行只有 `date`+`time` 字段，没有 `startTime`，之前取不到开赛分钟导致 NFL 永远匹配不上）。NFL 卡片「观看」按钮不再禁用，已结束/进行中点击进入播放器解析腾讯体育直播流。
- **足球/篮球「观看」按钮统一放开**：`gameCardHtml` 去掉 `isSoc`/`nfl-` 的 `noLiveSrc` 特判，`watchDisabled` 只由 `st === 'pre'` 决定；`loadStreams` 删除 NFL 占位分支。
- 验证（2026-12-18 19:25）：CBA 当日 `tc-100008-100110760` 辽宁 vs 江苏 → 5 条线路（咪咕·连睿刘铁秋童 可播；腾讯无直播ID；咪咕赛场原声/主队线需登录）；`fb-eng.1-401878740` 考文垂 vs 伯恩茅斯 → 3 条线路，咪咕·刘焕 可播；NFL `nfl-401873124` 已结束场次 → 腾讯体育 1 条（`iretcode 1001` 无回放流，属正常）；UI 点 NFL 卡片「观看」正常打开播放器并显示「解析到 1 条线路，但当前都不可播放」。截图 `shots/nfl_player_ui.png`。

## 自建直播源池（v3.2）

- **彻底断开 88kanqiu**：无 88player / paps / 88kanqiu 接口，直播线路只来自 咪咕视频、腾讯体育、公共 IPTV 源池（iptv-org）。
- **IPTV 源池**（server.mjs）：
  - 列表：`iptv-org.github.io/iptv/categories/sports.m3u` + `cdn.jsdelivr.net/gh/iptv-org/iptv@master/streams/us.m3u` + `…/uk.m3u`。
  - `IPTV_KEEP_ID` 白名单：NBA TV / NBA AntenaPlay / NFL Channel / NFL RedZone / ESPN / ESPN2 / ESPNU / ESPN3 / Fox Sports 1 / CBS Sports HQ / CBS Sports Golazo / beIN Sports 1-8 / beIN English 1-2 / beIN XTRA / Sky Sports NFL·Football·Premier·Action·MainEvent；含 Women/女 的条目丢弃。
  - 同一频道多流按 `@HD` / 名字含 HD / 标称分辨率排序取前 2 条。
  - 标签：id 含 nba → nba；nfl/redzone → nfl；sky football/premier → soccer；其余（ESPN/beIN/Fox/CBS）→ nba+nfl+soccer；按比赛类型筛（`sportOfMeta`：NFL → nfl，足球联赛 → soccer，其余 nba）。
- **健康检查（每 10 分钟，并发 8，启动时预热）**：`probe()` 拿播放列表后 `iptvSpeedCheck()` 拉最后一个分片、读 2.5 秒实测吞吐并校验 TS 同步字节 `0x47`；`≥200KB 且 ≥500kbps` 才 ok，否则标 `信号过慢 XKB/Ys`。结果带分辨率/码率/延迟。
- **排序**：官方 ok 优先；IPTV 仅列 ok，按 分辨率 → 码率 → 延迟 排序，官方有线时取前 12 条、否则前 20 条。`probed` 标记避免 `/api/streams` 重复探测。
- **播放**：IPTV 线路 HLS 配置 `liveSyncDurationCount 1`、`liveMaxLatencyDurationCount 3`、`maxLiveSyncPlaybackRate 1.2`（靠近直播沿，旧分片会 400/404）；`extendHlsWindow` 只对 `miguvideo.com|qq.com|gtimg.com` 生效，IPTV 播放列表原样转发；网络错误同线路最多重试 1 次后换下一条；IPTV 首帧 12 秒无画面自动换下一条。
- **实测 2026-12-18 20:0x**：25 个频道 10 个过测（beIN 1-8、English 1/2、XTRA、ESPN、ESPN 2 HD 等）；`/api/streams?id=tc-100000-10022600381` 返回 14 条候选；UI 打开自动播 `IPTV 频道 · beIN SPORTS XTRA` 1080p，video readyState 4、播放时间推进，截图 `shots/iptv_player2.png`。
- **顺带修复**：`/api/box` 500（`leagueKey is not defined`，恢复脚本遗留）——补回 `leagueKey(type)`（NBA/CBA/亚洲杯/奥运/世锦赛 → 联赛键）。

## 88kanqiu 第三方直播源抓取（v3.3）

- **适配器**（`server.mjs` 的 `kqList / kqLinks / kqSources`）：
  - 分类 `KQ_CATS`：NBA→1、CBA→2、NFL→25、英超→8、西甲→9、意甲→10、德甲→14、法甲→15、欧冠→12、欧联→13、中超→7、亚冠→11；`https://www.88kanqiu.cx/match/{cat}/live` 列表 45 秒缓存，按 `<li class="list-group-item live-list-group-time|group-game-item">` 解析日期/时间/联赛/主客队/data-id。
  - 匹配：先按队名（`nameHits`）再 `bestMatch`（队名相似度 + 开赛时间 ±15/60 分钟加分，平分不算），只取「直播中」条目；`WOMEN_RE` 过滤女子赛事。
  - 取源：先 GET `/live/{id}/play` 拿 `_session_id` cookie（`kqCookieUpdate`），再 GET `/live/{id}/source`（`X-Requested-With: XMLHttpRequest` + Referer + Cookie）；响应 `{"data":"<6位前缀><base64><2位后缀>"}`，`slice(6,-2)` 后 base64 解码得 JSON，`links[] = {url, name}`。
  - `url` 形如 `https://play.88player.top/m3u8.html?url=<真实 m3u8 带 auth_key/token>`，取 `url=` 后整段为真实流地址；按路径去重，最多 6 条，候选 `via:'kq'`、`tier:1`、`Referer: https://play.88player.top/`。源缓存 12 秒。
- **排序**（`resolveGame`）：ok 优先 → 赛事专属源（咪咕/腾讯/88看球）排在通用 IPTV 频道之前 → 分辨率/码率降序 → 官方 tier → 延迟；探测并发 4→8。
- **实测（2026-12-18 20:25 CBA 直播）**：`tc-100008-100110769` → 88看球 线路X(原声)1 1080p、线路X1 720p、咪咕·吕程周鹏 可播；`tc-100008-100110760` 自动选 88看球·线路X1 720p 并播放正常（`readyState 4`、`1280×720`、`currentTime` 推进，截图 `shots/kq_player.png`）。首次 resolve 约 8–12 秒（含 4–6 条慢线路探测），20 秒内缓存。
- 说明：看片页「稳定线路 / 飞球直播」入口未抓；其他第三方站点暂未加适配器，后续可按同样结构扩。

## 账号登录态接入（v4.0）

- 配置文件 `local.env`（不进代码，启动自动读入）：
  - local.env 已清空、不再随包分发任何账号登录态（原 v4 文档中的咪咕 userId/userToken 与手机号已移除）；需要咪咕登录线路时自行在 local.env 填 `MIGU_USER_ID` / `MIGU_TOKEN`。
  - `TENCENT_COOKIE=`（待填：腾讯体育 QQ 登录后的 Cookie）
- 咪咕：有登录态时 playurl 用 26000370 签名 + UserId/UserToken + `ddCalcu` 追加，`rateType` 依次试 5/4/3。实测账号非钻石会员：5/4 返回 `TIPS_NEED_MEMBER 412`，3 可用且 **CBA 直播实际解码 1920×1080**（如天津 vs 北京、青岛 vs 深圳等今日 7 场 CBA 全部有 4~5 路咪咕线路：赛场原声/主队/解说/球搭子）；NBA 咪咕线路返回 `TIPS_NEED_MEMBER`（需钻石会员）。
- 排序调整：`官方平台（咪咕/腾讯）> 88看球 > IPTV 频道`，组内画质优先、延迟次之；CBA 有咪咕源时自动选咪咕 1080p。
- 性能：`collectSources` 先并发取咪咕/腾讯/88看球，任何一路 ok 就不等 IPTV 探活（原先首次会拖 10 秒）。
- 验证：`/api/streams?id=tc-100008-100110775` 首选 `咪咕 · 赛场原声`，界面播放 `1920×1080`；截图 `shots/migu_login_play.png`。
  - local.env 已清空、不再随包分发任何账号登录态（原 v4 文档中的咪咕 userId/userToken 与手机号已移除）；需要咪咕登录线路时自行在 local.env 填 `MIGU_USER_ID` / `MIGU_TOKEN`。

## 88kanqiu 解析修复 + NFL 直播源接入（v3.5）

- **88kanqiu 列表正则修复**：`kqParseList` 旧正则要求 `<li class="list-group-item group-game-item">` 紧跟单 class，实际 li 带多 class（如 `list-group-item group-game-item live`）→ 解析 0 条。改为 `/<li class="list-group-item ([^"]*)">([\s\S]*?)<\/li>/g`，`/live-list-group-time/.test(cls)` 取日期、`/group-game-item/.test(cls)` 取比赛。实测 cat1 NBA 40 场、cat2 CBA 49 场、cat8 英超 40 场；cat25（NFL）该站本身为空列表。
- **验证**：`/api/streams?id=tc-100008-100110762`（CBA 深圳 vs 青岛）返回 11 条候选：`88看球 · 线路X(原声)1 1080p 1461ms`、`国内线路④ 720p 184ms`、`线路X1 720p 1435ms`、`国内线路 M③ 118ms`（ok）；`线路⑤`/`线路H2` 404。直播中的 CBA 场次 88kanqiu 有 4–9 条线路（`/live/{id}/source` 的 `links[]`，`slice(6,-2)` 后 base64 JSON）。
- **NFL 直播源适配器**（`reedSources` / `reedMatches` / `reedResolve`，server.mjs 新增）：
  - 列表：`https://sportsurge.rocks/NFL/` 页面内 `fetch('https://reedstreams.pk/api/matches/all')`（经 CDP 取，node 直连超时）。返回 104 场全体育赛事，其中 `category=american-football` 25 场（NFL 15 + NCAA 10），字段 `id / title("Seattle Seahawks at Philadelphia Eagles") / league_name:"NFL" / date / ends_at / sources[{name, source, embedUrl}]`。
  - 匹配：`title.toLowerCase()` 同时包含 `meta.away` 与 `meta.home`（ESPN 全名），`league_name` 含 NFL。
  - 解析：`sources[i].embedUrl`（形如 `https://taifood-blog.asia/embed/nfl/2026-12-19/sea-phi`）→ 复用 `_cdpCaptureMedia(embedUrl, {wait:12000})` 用无头 Chrome 打开嵌入页，在 `Network.requestWillBeSent` 里抓 `\.m3u8` → 形如 `https://p19-common-sign.indianservers.st/secure/<32位token>/<窗口起>/<窗口止>/philadelphiaeagles_fox/index.m3u8`；结果缓存 5 分钟。嵌入页的 `/fetch` POST（body 为 `nfl/2026-12-19/sea-phi`）返回 255 字节混淆体（尾部明文 `philadelphiaeagles_fox`），token 由页面 js/wasm 生成，不能静态复刻。
  - 探活：带 `Referer: https://taifood-blog.asia/` 探测。**当前实测（2026-12-18 21:40，比赛未开始）该 m3u8 返回 HTTP 403**（路径内窗口 `1797706800–1797739200`，即 2026-12-20 03:00–12:00 CST，SEA@PHI 12-20 06:00 CST 开球；窗口未开前 CDN 403），候选显示 `NFL直播 · HD | Fox [reed] HTTP 403`。开球窗口内是否变 200 需到点复测。
  - 其他探测结论：nflbite.rest/io 已变成 parklogic 停放页；nflbite1.live→methstreams1.site 已挂；streameast.xyz「Domain Seized」；v2.streameast.ga / sportsurge.net Cloudflare 403；buffstreams.tv/vipbox.live 无 NFL 链接；iptv-org us.m3u 已无 NFLNetwork/RedZone 条目（0 条），网上搜到的 `23.237.104.106:8080/USA_NFL_NETWORK/index.m3u8` 404、`pb-we3ltka9xobj6.akamaized.net/master.m3u8` 403、`s.rocketdns.info:8080/...` 401；IPTV 池里 NFL 频道（NFLChannel）当前无 ok。
  - 腾讯 NFL 仍 iretcode 1001（需 `TENCENT_COOKIE` 登录态，QQ 登录 tcaptcha 未过）。
- 代码位置：`server.mjs` 的 `reedMatches / reedResolve / reedSources`（`collectSources` 里 `needReed = /NFL/i.test(meta.type)` 时并发调用）；重启后 pid 40484，端口 5178。

## 腾讯登录态持久化（v3.6）

- `ensureChrome()` 改为固定 profile `C:\AIwork\nba-live\chrome-profile`（可用 `CHROME_PROFILE` 覆盖），默认有界面启动并打开 `https://v.qq.com/`（`CHROME_HEADLESS=1` 切无头）。登录一次后 profile 跨重启保留。
- `refreshTencentCookie()`：CDP 新建标签 → 访问 v.qq.com → `Network.getAllCookies` 取所有 `*qq.com` 域 cookie → 拼 `TENCENT_COOKIE=…` 写 `local.env`（去重旧行）并热更新 `process.env.TENCENT_COOKIE`，无需重启。6 小时节流队列，并发串行。
- 触发：启动后 8 秒跑一次；每 30 分钟检查（超 6h 才真刷）；`GET /api/tencent/refresh` 强刷；`GET /api/tencent/status` 看 `hasCookie/hasSkey/hasPSkey/last`；`tencentSources` 收到 `iretcode 1001` 时强刷一次并重试。
- 实测（2026-12-18 21:59）：QQ 登录后抓到 75 个 qq.com cookie，`TENCENT_COOKIE` 4055 字符写入 local.env；关键登录 cookie：`v_vuserid`/`v_vusession`/`v_vurefresh` 8760h（1 年）、`.graph.qq.com p_skey` session、`.ptlogin2.qq.com superkey/supertoken/superuin` session。
- 注意：`skey` 不需要——QQ 登录后 v.qq.com 用的是 `p_skey` + `v_vusession`。
- 腾讯流验证：`info.zb.video.qq.com/?liveid=…` 对已结束/未开赛的场次无论带不带 cookie 都返回 `iretcode 1001 · 直播状态异常`，所以登录态效果要等下一场腾讯有直播 ID 的直播（NBA 12-19 08:00 雷霆 vs 黄蜂 liveId 1398522400，免费；NFL 12-20 06:00 海鹰 vs 老鹰 liveId 1783100900，需会员）才能确认；CBA 在腾讯赛程里 liveId 为空。
- 可选：`GET /api/games?key=nba` 等赛程仍是公开接口，不需要 cookie。

## 动效层（recent.design 风格，v3.2）

新增两个文件，不改业务逻辑，全部 CSS/JS 渐进增强，`prefers-reduced-motion` 下自动关闭：

- `public/motion.css`：设计 token `--spring: cubic-bezier(.34,1.56,.64,1)`、`--ease: cubic-bezier(.22,1,.36,1)`；顶栏渐变扫光线 `lineSweep`；品牌 logo hover 旋 12°；赛事 Tab 滑动胶囊 `.tab-pill`（transform/width 0.52s spring，`switchTab` 时只移胶囊不重建 Tab）；菜单页环境光 `bgDrift` 20s；深色跑马灯 `.ticker`（36px、左右渐隐、红点 `dotPing`、内容双份 `tickMove` 0→-50% 无缝循环、hover 暂停、条目按 直播中→未开始→已结束 取前 22 条）；筛选 chip 错峰弹入；日期格 hover 上浮 / 选中下划线；卡片 3D 倾角 + 追光（`perspective(1200px) rotateX/rotateY`、`--mx/--my` 径向高光、hover 抬升 3px）；比分变化 `.g-num.bump` 弹跳 + 卡片 `.score-flash`；直播红点 `gDotPing`；按钮流光、表格行 hover、数据条 `barGrow`；弹层 `fadeIn` + 面板 `boxIn`（回弹）；播放器线路 chip 错峰 `chipIn`；浅色骨架屏扫光。
- `public/motion.js`：`moveTabPill(animate)`（ResizeObserver + resize 跟随，滚动容器内自动补偿 scrollLeft）、`syncTabsActive()`、`initCardTilt()`（pointermove 设置倾角与追光坐标，最大约 ±2°，仅 `hover:hover` 且 `pointer:fine`，`prefers-reduced-motion` 直接跳过）、`renderTicker()`（从 `state.games` 生成，时长按宽度 62px/s 反算，无赛程自动隐藏）、`initMotion()`。
- `public/app.js`：`renderGames()` 改差量渲染——卡片 id 集合不变时只原地更新 `.g-num` 比分（触发 bump/flash）和 `.g-state` 节次，不整表重绘、不打断 hover/滚动；整表重绘时 `animation-delay: calc(var(--i) * 46ms)` 错峰入场；`loadGames()` 拿到赛程后调用 `renderTicker()`；`renderChips()` 追加 `animationDelay`。
- `public/index.html`：引入 `motion.css`、`motion.js`，`#games` 上方加入 `#ticker`。
- 验证：headless Chrome CDP 实测 Tab 切换后 `.tab-pill` 为 `translateX(60px)`、卡片 hover 后 `--rx=-1.01deg / --ry=1.38deg / --mx=84.5%`、模拟比分 +2 后 `sameNode:true / bump:g-num bump / flash:g-card score-flash`、技术统计弹层开合正常；截图 `shots/mo_final_desktop.png`、`shots/mo_final_mobile.png`、`shots/mo_hover.png`、`shots/mo_modal.png`、`shots/mo_tab_mid.png`。

### 背景氛围层（v3.3）

针对「浅色页面背景太素」：`#menu-view` / `#stats-view` 叠了 5 层背景，全部纯 CSS + 一小段注入脚本，无图片资源：

- **纸底 + 四角色雾**：`#menu-view,#stats-view` 改为暖纸底 `linear-gradient(180deg,#fbf8f1,#f3efe6 46%,#e8ecf5)` + 三组大径向渐变（右上蓝、左上橙、底部朱红）。
- **球场蓝图**：`--court-light` 内联 SVG（边线、中线、中圈、两侧三分弧、罚球区、罚球圈、篮筐圈、中线刻度），`.bg-court` 宽 `min(1320px,134vw)` 居中顶部、透明度 0.5，`courtDrift` 28s 左右 ±2° 摆动 + 上下 22px 漂移。
- **彩色雾团**：`.bg-orb.o1/o2/o3` 三团 `filter: blur(64px)` 的橙/蓝/墨色光斑，`orbA/orbB/orbC` 22–30s 缓慢位移缩放。
- **半调网点**：`.bg-dots` 右上角 16px 点阵（深色点 + 错位白色点），径向遮罩渐隐。
- **纸纹颗粒**：`.bg-fx::after` 用 `feTurbulence` 生成 200px 噪点贴图，`mix-blend-mode:multiply`，透明度 0.32。
- **深色顶栏**：顶部栏加左橙右蓝两团光晕 + 纵向渐变，与浅色页衔接。
- **注入方式**：`motion.js` 的 `mountBackdrop()` 在初始化时给 `#menu-view`、`#stats-view` 各 prepend 一个 `.bg-fx`（court / orb×3 / dots），父容器 `isolation:isolate`，内容始终在背景之上；`overflow:clip` 防横向溢出（实测 `scrollWidth - clientWidth = 0`）。
- 验证：桌面 1440 / 移动 390 / 日历弹层 / NBA 数据页四张截图（`shots/bg_desktop.png`、`bg_mobile.png`、`bg_calendar.png`、`bg_stats.png`）均正常，日历弹层未被裁切。

### 背景美化 v3.4：青绿潮汐（与新 logo 同色系）

- **配色**：从上一版的橙/蓝雾团改为 logo 的墨青—薄荷—暖纸体系；`--court-teal` 球场蓝图描边 `#0d474c`、透明度 0.42；`#menu-view,#stats-view` 底 `linear-gradient(180deg,#fcfbf6,#f3f1e9 44%,#e3efec)`，三团雾分别 薄荷 `rgba(90,212,196,.85)`、墨青 `rgba(14,112,120,.72)`、暖沙 `rgba(255,176,104,.55)`。
- **底部三层波浪**：`--wave-bg` 内联 SVG（1600×420，`preserveAspectRatio=none` 拉满宽度；三条曲线色 `#c9efe8/.78`、`#84d9ce/.62`、`#3aa5a0/.46`），`.bg-wave` 高 `min(440px,44vh)` 贴底、透明度 .72、`waveSway 18s` 上下 16px 摆动并轻微纵向缩放。
- **顶栏**：改为墨青底 `rgba(8,30,34)` + 左薄荷 `rgba(88,214,198,.20)`、右墨青 `rgba(12,86,96,.60)` 光晕。
- **网点**：改墨青 `rgba(12,74,80,.40)`。
- **标题高光**：`#menu-view::before/#stats-view::before` 顶部 220px 白色渐隐带，让标题区更亮、与下方内容分层。
- **注入**：`motion.js` 的 `mountBackdrop()` 增加 `<i class="bg-wave"></i>`，两个浅色视图各 6 层（court / orb×3 / dots / wave）。
- 验证：桌面首屏 `shots/bg2_desktop.png`、滚到底 `shots/bg2_bottom.png`、移动端 `shots/bg2_mobile.png`、NBA 数据页 `shots/bg2_stats.png`；`hscroll=0`，`node --check` 通过。

## 播放器线路区滚动修（v3.5）

- 线路很多时（咪咕/腾讯/88看球/IPTV 合计 20–30 条），线路 chips 区不再把底部「重新获取线路」顶出屏幕：`.line-chips` 设为独立滚动区（`max-height:min(190px,26vh)`，移动端 `34vh`），`.player-foot` 固定在最底，弹层整体 `max-height:calc(100vh - 32px)`，视频区 `flex:0 1 auto;min-height:100px` 随高度收缩；`#chips` 内容超出时加 `.can-scroll`，上下 14/16px 渐隐提示还有更多（motion.js `initChipsFade` + ResizeObserver，app.js `renderChips` 结束时刷新）。
- CDP 实测 1440×900、29 条线路：box 868px、视频 540px、chips 可视 190/内容 272、footer 底 883 ≤ 900，`footVisible:true`，按钮「● 直播中」「重新获取线路」都在屏幕内；截图 `shots/kq_manychips.png`。

## 88看球画质提升（v3.6）

- **根因**：`probe()` 遇到主清单时把 `url` 返回成「第一个子清单」，`resolveGame()` 的 `Object.assign(c, p)` 又把 `c.url` 覆盖成这条单一子清单，hls.js 只看到 1 档，前端「最高」预选无从发挥；`qualityFromMaster()` 只认 `RESOLUTION=`，没有 RESOLUTION 的主清单（88看球 的 sportsteam 转发线路）`height=0` 被排到后面、也显示不出画质；`kqSources()` 上限 6 条，源站 12 条里的 `原声1`、`原声2`、`H1`、`H2` 被截掉。
- **改法**（`server.mjs`）：
  - `qualityFromMaster()` 换成 `masterVariants(text, base)`：解析全部 `#EXT-X-STREAM-INF`，收 RESOLUTION 与 BANDWIDTH，按 分辨率降序 → 码率降序排。
  - `probe()` 主清单分支：按序从高到低 fetch 子清单，取第一个 HTTP 200 的为 `top`；`top.height` 有就报它的分辨率，没有就把 `top` 的子清单文本交给 `detectMediaQuality()`（首段 Range 512KB 找 H.264 SPS）拿真实宽高；返回 `url: top.url` 与 `master: cur`。
  - `resolveGame()`：`if (p.ok && p.master) { c.entry = p.url; c.url = p.master; }` —— 播放地址保留主清单，hls.js 拿到全部码率档，`pref='max'` 自动选最高档（`height*1e6 + bitrate`）；最高档子清单记在 `entry`。
  - `kqSources()` 上限 6 → 12，12 条 88看球 线路全部进入探测/展示。
- **验证**：待重启服务后看 `/api/streams?id=tc-100000-10022600390`（kq 项应带真实 height 与 master url）。

## 直播页录屏（v3.7）

- **入口**：直播画面右上角悬浮胶囊按钮 `#rec-btn`（`public/index.html` / `.video-wrap` 内）：玻璃拟态深色底 + 毛玻璃、红色呼吸点（`recPulse` 2.4s 外扩光环）、悬停上浮 + 斜向高光扫过（`::after`）、点击缩放反馈；录制中变为红色渐变底、圆点变白色小方块（停止符）、按钮文字「停止」+ 等宽计时 `00:00`；保存中禁用显示「保存中」；`stats-open` 时自动隐藏。移动端更小（32px 高）。
- **录制**：`app.js` 的 `REC` 模块。优先 `video.captureStream()`（Chrome/Edge/Android Chrome，含音轨）；没有则回退 canvas 30fps 重绘 + Web Audio（`createMediaElementSource`→`MediaStreamDestination`）接声音（Safari）。`MediaRecorder` 码率按画面高度取 4–12 Mbps（`height*11000` 钳在 [4e6, 12e6]），`start(1000)` 每秒切片，单段上限 10 分钟自动停；`closePlayer()` 关闭播放层时自动停并保存。
- **电脑保存**：停止后 `POST /api/recording?name=<主客队>`（body 为 webm/mp4 二进制），`server.mjs` 的 `handleRecordingUpload` 直接写入 `%USERPROFILE%\Videos\观澜录屏\观澜_<名>_YYYYMMDD-HHmmss.webm`（`REC_DIR` 环境变量可改），4 GB 上限、同名去重、写入失败清理半成品；返回 `{ok,name,dir,size}`。提示条带「打开文件夹」按钮 → `GET /api/recording/reveal?name=` → `explorer.exe /select,<file>` 定位文件。上传失败则回退浏览器 `<a download>` 下载。
- **手机保存**：`recIsMobile()`（coarse pointer 或 UA）判定；停止后自动调 `navigator.share({files})` 唤起系统分享（iOS「保存视频」→相册 / Android「相册」），被拒或不可用时提示条出现「保存到相册」按钮重试，仍不支持则下载。`navigator.canShare` 判定，`AbortError/NotAllowedError` 给按钮、其它错误走下载兜底。
- **提示**：屏幕底部居中 `.rec-toast` 状态条（成功/警告/录制中/进行中四态）：「已保存到 视频\观澜录屏」「已交给系统保存」「画面还没出来」「浏览器不支持录屏」「单段上限 10 分钟」等；6–12s 自动淡出。
- **验证**：本机 shell（pwsh）不可用，本轮只改了代码未跑自动化实测；重启 `node server.mjs` 后生效。

## 全屏（v3.8）

- **整块画面进全屏**：新增 `#fs-btn`（`.v-tools` 内，与录屏按钮同款玻璃圆钮：四角展开/收拢图标，`.on` 切换）；点击 → `video-wrap.requestFullscreen()`，`video-wrap:fullscreen` 设为 `position:fixed; inset:0; 100vw×100vh; aspect-ratio:auto; max-height:none`，`video` `object-fit:contain`。录屏按钮、全屏按钮跟着留在右上角。
- **入口**：按钮点击、视频双击（仅 pointer:fine）、键盘 `F`；`Esc` 由浏览器退出全屏。桌面端用 CSS 隐藏原生控件全屏按钮（`video::-webkit-media-controls-fullscreen-button{display:none}`，`@media (hover:hover) and (pointer:fine)`），双击 `preventDefault` 走 wrapper 全屏。iPhone Safari 无元素全屏 API 时回退 `video.webkitEnterFullscreen()`（此时录屏按钮不可见）。
- **全屏锁最高画质**：`fullscreenchange` → `onFsChange()` → `state._fsMaxQuality()`：`hls.currentLevel = bestIndex()`、`qEl.value='max'`；退出全屏 → `state._fsRestoreQuality()` → `applyPref()` 还原用户选项。全屏期间 `onWait`（卡顿 3.5s 自动降 auto）加了 `!isWrapFullscreen()` 保护，不会把画质切低；`destroyHls()` 清空两个 hook。
- **收尾**：`closePlayer()` 先 `exitWrapFullscreen()`；切到「技术统计」也会退出全屏（`setPlayerTab` 内）。
- **验证**：shell 仍不可用，未跑自动化实测；重启服务并刷新页面后生效。

## Design System 重构：token 化 + 组件层（v3.9）

- **新增文件**：`public/tokens.css`（Primitive → Semantic 两层 token）、`public/design.css`（组件层，只消费语义 token）。`index.html` 加载顺序改为 `tokens.css → style.css → motion.css → design.css`；`theme-color` 改 `#0B2E35`。旧 `style.css` 不动，作为回退底。
- **三道 token**：① Primitive：ink（墨青 #0B2E35…）、amber（能量橙 #FF6A1A）、blue、neutral 9 阶、status、dark surface（顶栏/播放器 `--dk-*`）。② Semantic：`--surface-page/1/2/3`、`--text-1/2/3`、`--border-1/2`、`--action-bg/fg`、`--live/ok/warn/danger`、`--viz-home/away/track`。③ 尺度：`--fs-2xs…--fs-4xl` + `--fs-display:clamp(26px,2.6vw,32px)`、`--lh-*`、`--fw-*`、`--ls-*`；`--sp-1…16`（4/8/12/16/20/24/28/32/40/48/64）。
- **视觉层级 L0–L4**：L0 页面底 `--surface-page` + 氛围层（球场/雾团/网点/波浪 透明度降到 .2–.42）→ L1 面板 `--surface-1`+`--elev-1` → L2 卡片 `--elev-1/2` → L3 卡内嵌 `--surface-2`+`--border-1` → L4 浮层 `--elev-4`。
- **留白比例**：`--page-max:1080px`、`--pad-page-x:max(16px,50vw-540px)`、桌面 top 32 / bottom 64（手机 20/40）；`--gap-section:40`（手机 24）→ `--gap-card:16`（12）→ `--pad-card:20`（16）→ `--gap-group:12`（8）→ `--gap-inline:8`（4）。比例 10:4:5:3:2（以 4pt 为 1）。
- **圆角 / 阴影**：`--r-xs 6 / sm 8 / md 10 / lg 16 / xl 20 / 2xl 24 / pill`（卡片旧 2px 方角全部统一为 16）；`--elev-1…4` 四级阴影；`--dur-1…4`、`--ease-out/in-out/spring`；`--z-sticky/pop/layer/card/toast`。
- **组件覆盖**：topbar（56 高、品牌墨青底、tab pill）、`#menu-view`/`#stats-view` 外壳、`.m-title`、league `.lg-chip`（36 高）、`.m-bar`+日历按钮+`.m-day`+`.m-cal-pop`、`.ticker`、`.g-card`（圆角 16、主区 20/24 padding、`g-num` 40px、`.g-btn` 42 高圆角 10、`.g-leaders` 360 列）、`#stats-view .stats-block`（gap 40、padding 24、圆角 16）、表格行 `--row-py 11px`、`.leaders`、`.player-box`（圆角 20、1040 宽）、`.chip`、`.stats-panel` 整套 `.hp-*`（局部 `--sp-*` 变量，卡 16 圆角、表头 11.5px、行 10px、PK 轨 8px）、`.pc-*` 球员卡、`.bracket-card` 换墨青渐变。
- **无障碍**：全局 `:focus-visible` 2px 墨青 outline；移动端触屏 `@media(pointer:coarse)` 可点元素最小 44px；数字统一 `font-variant-numeric:tabular-nums`；`prefers-reduced-motion` 兜底。
- **字体**：`--font-display` 优先 Fira Sans / Fira Code（可选，本地未装则回退系统字体，无外链依赖）。
- **验证**：pwsh 仍 `spawn … pwsh.exe ENOENT`，本轮未跑浏览器实测；重启服务并刷新即可（CSS 文件改动无需重启，刷新强制缓存即可）。

## 赛博朋克主题（v3.10，已被 v3.11 国风主题替换，cyber.css 已删除）

- **切换**：`<html data-theme="cyber">` 默认赛博；顶栏 `#btn-theme`（`CYBER` / `浅色`）切换，写 `localStorage['gl-theme']`（`cyber` | `light`），`<head>` 内联脚本在 CSS 前读一次避免闪烁；切换时同步 `meta[name=theme-color]`（`#05070C` / `#0B2E35`）。浅色即原 v3.9 主题（去掉 `data-theme`）。
- **文件**：新增 `public/cyber.css`（唯一新增；`index.html` 里排在 `design.css` 之后）。所有规则以 `html[data-theme="cyber"]` 限定，不改布局。
- **Token 覆盖**（在 `html[data-theme="cyber"]` 块内重定义语义层）：`--cy-*` 霓虹 Primitive（青 `#00F0FF`、品红 `#FF2E88`、黄 `#FFE600`、紫 `#9A5CFF`、深底 `#02040A…#16324A`）；`--surface-page #05070C / surface-1 #0A1018 / 2 #0E1622 / 3 #142030`；`--text-1 #E6F7FF / 2 #9FB8C8 / 3 #6B8598`；`--border-*` 半透明青 `rgba(0,240,255,.16/.30/.55)`；`--action-bg #00F0FF`；`--live #FF3B6B`、`--ok #3DF5A0`、`--warn/--accent #FFE600`、`--danger #FF4D6D`；`--viz-home/away` 青/品红；`--dk-*` 全部压暗、`--dk-line rgba(0,240,255,.26)`；`--elev-1…4` 改霓虹辉光；`--font-display` Orbitron/Consolas 回退、`--font-num` Share Tech Mono/Consolas 回退。
- **质感层**：`body::before` 固定扫描线（1px/3px，opacity .45，z 9000，pointer-events none）+ `body::after` 暗角与左右色散（z 8999）；`#menu-view/#stats-view` 44px 网格底 + 青/品红径向霓虹 + 深色纵向渐变，`.bg-fx` 旧水墨氛围层隐藏；顶栏墨青黑渐变 + 青/品红扫光下边（`lineSweep 6s`）；标题 `.m-title` 霓虹+色散 text-shadow；`cyFlicker` 7s 轻微闪屏（reduced-motion 关闭）。
- **组件**：`.brand-name` 等宽发光、`.tab-pill` 青紫渐变、`.tab.active` 深字；`.lg-chip` / `.g-btn` / `.chip` / `.m-cal-pop` / `.stats-block` 全部方角 4–8px、青描边、active 青辉光；`.g-card` 深色渐变 + 顶左 2px 青色光条（`::before`，不与 motion 的 `::after` 追光冲突）+ hover 青边；`.g-num` 等宽发光；`.g-leaders` 独立底；`.ticker` 黑底青边黄 badge；`#stats-view` 表头/表格等宽青字、hover 青底；播放器 `.player-box` 8px 圆角青边 + 外辉光、`.ptab.active` 青下划线、`.chip.active` 青底辉光；`.rec-btn.recording` 品红；`.hp-*` 技术统计全部深色（头图 `#082533→#040A12`、卡 `#08101A` 青边、表头 `#0A1624`、`.hp-p .st` 黄、数字等宽）；`.pc-*` 球员卡深色青边、`.pc-tag` 青胶囊。
- **验证**：pwsh 仍 `spawn … pwsh.exe ENOENT`，未跑浏览器实测；刷新页面（强刷）立即生效，切回浅色点顶栏 `CYBER` 按钮两下即可对比。

## 国风意境主题（v3.11，替换赛博主题）

- **切换**：`<html data-theme="ink">` 默认国风；顶栏 `#btn-theme`（`国风` / `素雅`）切换，`localStorage['gl-theme']`（`ink` | `light`）；`<head>` 内联脚本在 CSS 前判定：`light` 才去掉 `data-theme`，否则强制 `ink`（旧的 `cyber` 值自动归到 `ink`）；切换同步 `meta[name=theme-color]`（`#14211F` / `#0B2E35`）。`素雅` 即 v3.9 的墨青浅色主题。
- **文件**：新增 `public/ink.css`（删除 `public/cyber.css`），`index.html` 里 `ink.css` 排在 `design.css` 之后；所有规则以 `html[data-theme="ink"]` 限定，不改布局与 DOM（除 `m-title::before` 的「观」印章）。
- **Primitive**：宣纸 `--in-paper #F4EFE3 / -2 #EFE8D8 / -3 #E6DEC9 / --in-white #FBF8EF`；墨 `--in-ink #1B2624 / -2 #3E4C48 / -3 #6E7B75`；线 `--in-line #DDD3BC / -2 #C9BBA0 / -3 #B4A684`；青绿（取自 logo）`--in-teal #2F7E88 / -2 #3F9199 / -3 #8DBFBE`；朱砂 `--in-cinnabar #C2452E / -2 #A5351F / -3 #E0623F`；金 `--in-gold #B8935A / -2 #D6B77F`；墨夜 `--in-night #14211F / -2 #0E1817`。
- **Semantic 覆盖**：`--surface-page #F4EFE3 / surface-1 #FBF8EF / 2 #F3EDDF / 3 #EAE3D2 / inset #F7F2E7`；`--text-1 #1B2624 / 2 #47554F / 3 #7A857F`；`--border-1 #E1D8C4 / 2 #CFC3A9 / strong #B3A688`；`--action-bg #2F7E88`、`--action-fg #FBF8EF`、`--focus/--live/--accent/--viz-home #C2452E`、`--viz-away #2F7E88`、`--viz-track #E8E0CD`、`--ok #4E8A62`、`--warn #A8781E`、`--danger #B23A2A`；`--dk-*` 改墨夜（`#0B1211…#3A5852`、`--dk-line #2A3E3A`、`--dk-text #F3EDDF`）；圆角收小（`--r-xs 4 … --r-xl 14`）；`--elev-*` 改纸面层次（内白高光 + 暖色投影）。
- **字体**：`--font-display` = STKaiti/KaiTi/FangSong/Noto Serif SC/SimSun 回退（标题、联赛芯片、统计页 h2、播放器标题走楷/宋）；`--font-num` = Baskerville/Georgia/STKaiti 回退（比分、日期数字、排名）；正文 `--font-sans` 不变。
- **质感层**：`body::before` 纸纤维（横竖 repeating-linear-gradient，multiply，z 9000）+ `body::after` 纸边做旧暗角（radial，z 8999）；`#menu-view/#stats-view` 宣纸渐变 + 底部远山 SVG（双峰青绿/墨色，data URI，280px 高）+ 两团淡青/淡朱径向晕染；`.bg-fx` 旧水墨动画层隐藏；`#menu-view::before` 顶部白光减弱为 .7。
- **顶栏**：墨夜渐变（`#182927→#0F1B1A`）+ 金色 1px 下边 + 金/朱扫光线（12s）；品牌名楷体加字距 `#F3EAD6`，slogan 金 `rgba(214,183,127,.72)`；tab-pill 青绿渐变（`#3F9199→#27646C`）、tab 文字楷体米色；`.icon-btn` 米色微透明底。
- **标题与芯片**：`.m-title` 楷体 + 左侧「观」字朱砂印（36×36 圆角 5、内描边、`linear-gradient(160deg,#D0583B,#A5351F)`）；联赛芯片纸白 + 墨线，激活为朱砂印红渐变（`#CE5237→#A5351F`），文字米白。
- **日期/赛历**：`.m-bar` 纸白圆角 8；`.m-day.active::before` 朱砂下划线、`.m-day.has::after` 青绿点；`.m-cal-pop` 纸白圆角 8，选中格朱砂填充圆角 4，今日数字朱砂。
- **跑马灯**：`#14211F` 墨夜底 + 金线边，badge 金字 `#D6B77F`、直播点 `#E0623F`。
- **比赛卡**：`#FDFAF2→#F8F3E6` 纸面渐变、8px 圆角、墨线边；卡顶 1px 金线（`::before`，不冲突 motion 的 `::after` 追光——追光改淡朱 `rgba(194,69,46,.05)`）；比分 `--font-num` 宋体墨色；`观看` 按钮青绿实心（`#3C8C95→#286A72`，米白字），`技术统计` 纸白描边；本场之星侧栏 `#F7F2E4`；直播点/比分跳动高亮朱砂。
- **数据页**：`.stats-block` 纸白圆角 10；`h2` 楷体 + 左侧朱砂竖条；分区名（`.conf-name`）墨绿横条 `#21332F→#162421` 米白字；表格 hover 淡青 `rgba(47,126,136,.06)`；`.tabs.sub .tab.active` 朱砂印红；数据榜前三名次金色。
- **播放器**：墨夜框 `#121D1B` + 金线边、圆角 10；`.ptab.active` 青绿下划线；`.chip` 墨青胶囊（圆角 6）、active 青绿渐变；`.match-title` 楷体。
- **技术统计 / 球员卡**：`.stats-panel` 局部 `--hp-*` 全部纸墨值，头图墨绿渐变 `#243C36→#111C1A` + 金线底边，卡片纸白圆角 8，表头 `#F2ECDC`，`.hp-p .st` 朱砂；`#pc-body` 纸白圆角 14 + 墨线边，`.pc-avg` 纸色内嵌，数字 `--font-num`。
- **验证**：pwsh 仍不可用（spawn pwsh.exe ENOENT），本轮未跑浏览器实测；刷新（Ctrl+F5）即生效，点顶栏 `国风` 按钮可切回素雅主题。

## 三主题切换 + 赛博 v2（v3.12）

- **三种主题**：`国风（ink）` → `赛博（cyber）` → `素雅（light，去掉 data-theme）`，顶栏 `#btn-theme` 单击循环（按钮文字随当前主题显示 国风/赛博/素雅），写 `localStorage['gl-theme']`；`<head>` 内联脚本先读一次：`light` 去 attr、`cyber` 设 cyber、其余一律 `ink`；`meta theme-color` 同步（ink `#14211F`、cyber `#05070C`、light `#0B2E35`）。
- **文件**：重新加入 `public/cyber.css`（v2 优化版，`index.html` 里排在 `ink.css` 之后）；全部规则限定在 `html[data-theme="cyber"]`，不改布局与 DOM。
- **赛博 v2 优化（对比 v1）**：
  - 霓虹只给交互与比分/数字，正文与数据表回到高对比冷白（`--text-1 #E9F6FF`、表格 td `#D6EAF6`），去掉全站发光/全等宽导致的可读性下降；
  - 扫描线 opacity .34、节距 3px，暗角 z 8999；底网格 48px + 青/品红径向晕染衰减收窄；
  - 圆角统一 3–10px；`--elev-*` 辉光半径收小（-18px ~ -22px）；卡片右上 14px 青色 HUD 角标（`.g-card::before`、`.stats-block::before`），motion 的 `::after` 追光改青 `rgba(34,230,255,.08)`；
  - 字体：`--font-display: Bahnschrift / DIN Alternate / Rajdhani / Orbitron`（Win10+ 自带 DIN 风）、`--font-num: Cascadia Mono / Consolas`；
  - 配色：`--action-bg #22E6FF`、`--live/--danger #FF4D6D`、`--accent/--focus #FF3D9A`、`--warn #FFE14D`、`--ok #46F0A8`、`--viz-home #22E6FF`、`--viz-away #FF3D9A`、`--dk-*` 深空（`#02040A…#1F3A50`、`--dk-line rgba(90,220,255,.22)`）；
  - 比赛卡：`linear-gradient(180deg,#0B1524,#070D18)` + 青边 hover 辉光；`观看` 青底深字、`技术统计` 深底青边；`.g-leaders` `#080F1C`；比分青白等宽 + `numPopCy` 跳动；直播点品红发光；
  - 数据页：`.stats-block` `rgba(9,16,29,.92)` 青边 + HUD 角标；h2 青/品红竖条；分区名青渐变条；表格隔行 `rgba(90,220,255,.025)`、hover `.08`；子 tab 激活青底深字；前三名次黄 `#FFE14D`；
  - 播放器：`player-box #070E18` 青边、`.ptab.active` 青底深字、`.chip` 4px 圆角等宽、active 青辉光；
  - 技术统计 `.stats-panel` 深色 `--hp-*`（`#0A1424/#0D1B2E`，`#050A14` 底，头图 `#0B2A3C→#040B14`）；球员卡 `#0A1220` 青边。
- **验证**：pwsh 仍 `spawn … pwsh.exe ENOENT`，本轮未跑浏览器实测；强刷后点顶栏主题按钮三次循环即可对比三种风格。

## 默认主题 / 移动端标语 / 国风毛笔字（v3.13）

- 默认主题改为「素雅」（light，无 `data-theme`）：`index.html` 去掉初始 `data-theme="ink"`，首屏脚本只在 `localStorage['gl-theme']` 为 `ink` / `cyber` 时加属性；`app.js` `initTheme` 的 `ORDER` 改为 `['light','ink','cyber']`、`norm` 默认 `light`、`saved` 默认 `light`；按钮初始文案「素雅」，title「切换主题：素雅 → 国风 → 赛博」；`meta theme-color` 初始 `#0B2E35`。桌面与移动端一致：素雅 → 国风 → 赛博 → 素雅 循环。
- 移动端顶栏显示标语：`style.css` 的隐藏规则收窄为 `@media (min-width:721px) and (max-width:1180px)`；≤720px 时 `.brand` 改 grid（logo 跨两行，右侧 `观澜` + 标语两行），`.brand-slogan` 显示（12px，不截断，实测宽度 211px / 视口 390）。
- 国风毛笔字：`public/fonts/STXINGKA.TTF`（华文行楷，4,016,288 字节）随站点提供，`ink.css` 顶部 `@font-face { font-family:"GL Brush"; src:url("/fonts/STXINGKA.TTF") format("truetype"); }`；`html[data-theme="ink"] .brand-name`（桌面 28px / 移动 25px）和 `.brand-slogan`（15px / 12px）改用 `"GL Brush","STXingkai","华文行楷",...`；`server.mjs` MIME 表加 `.ttf: font/ttf`，静态取后缀统一小写（实际内容类型 `font/ttf`）。
- 实测（CDP headless Chrome）：默认 `theme:null` 按钮「素雅」；移动端标语可见且无溢出；切国风后 `document.fonts.check('20px "GL Brush"') === true`，计算字体为 GL Brush；循环点击按钮 ink→cyber→light→ink 正确；截图 `shots/v4_*.png`。

## NFL 转播频道补充（v3.14）

- `server.mjs` 新增 `IPTV_EXTRA`：CBS（NFL 转播，720p，`http://85.237.89.160:9590/usa-s/CBS/index.m3u8`）与 NBC（NFL 转播，720p，`http://85.237.89.160:9590/usa-s/NBC-HD/index.m3u8`），tag `nfl`，只在 NFL 赛事候选里出现；与 IPTV 源池同一台服务器（ESPN/ESPN2 同源）。
- `iptvSpeedCheck` 阈值放宽到 `分片 ≥ 120KB 且吞吐 ≥ 380kbps`（CBS 实测 467–2335kbps 波动，原 500kbps 阈值偶发误杀）。
- 实测 `/api/streams?id=nfl-401873125`：21 条候选，19 条 OK —— 含 CBS 720p 902kbps、NBC 720p 673kbps、ESPN 2 HD、ESPNU HD、ESPN×2、Fox Sports 1、beIN SPORTS XTRA/1-8/English 1-2；腾讯体育 iretcode 1001（需会员 cookie）、reed HTTP 403。
- 其它尝试：nflbite.run（22 个第三方 embed，headless 抓不到 m3u8）、sportsurges.st（赛前 1 小时才放流）、Pluto NFL Channel（分片域名 `siloh-ns1.plutotv.net` 本机 DNS 不解析）、Sky Sports NFL（stmify 403/404）。

## 背景插画（v4.1）

- 三个主题各配一张手绘 SVG 背景板，挂在 `#menu-view` / `#stats-view` 的 `.bg-art` 层（`position:absolute; inset:0; z-index:-1`，在卡片下面）。
  - 素雅：`public/bg-art.svg` — 顶部球馆灯光、左上篮板+篮筐+篮网、右上篮球线稿、速度线、底部透视球场（禁区/中圈/三分弧）、左下网点、右侧虚线圈。
  - 国风：`public/bg-art-ink.svg` — 月+朱日、飞鸟、三层水墨远山、云雾、山脊宝塔、左上松枝、右侧墨笔篮筐、底部水纹、朱砂印「观」、祥云线。
  - 赛博：`public/bg-art-cyber.svg` — 透视地面网格、霓虹球场光圈、右上线框球、左上霓虹斜条、粒子、HUD 角标、底部刻度文字。
- 原 `.bg-fx`（球场/雾团/网点/波浪）在素雅主题下停用（design.css 里 `display:none`），国风/赛博原本就隐藏。
- 接入：`design.css` 定义 `.bg-art`，`ink.css`、`cyber.css` 末尾各自覆写 `background-image`；指针事件全部 `pointer-events:none`，不影响点击。
- 背景图 `background-size:100% auto; background-position:center top`，页面越长只有顶部有画，底部保持原渐变。

## 动态背景（v4.2）

- `.bg-art` 改为 `position:fixed; inset:0;`，`background-size:cover`，赛程再多往下滑背景也一直铺满视口（不再只在页头出现）。
- 动画分两层：
  - CSS 层：`.bg-art` 26s 呼吸缩放（1.02→1.08）；`::before` 青绿/暖橙光晕 18s 漂浮；`::after` 112° 高光扫过（素雅 16s、国风 20s、赛博 11s，赛博改用 screen 混合）。
  - SVG 内 SMIL（作为背景图同样播放）：素雅——篮球 90s 自转、虚线环 80s 旋转、灯光呼吸 8s、速度线闪烁 2.6s、橙点 3.4s；国风——云雾左右漂 18/24s、飞鸟 22s 右飞、松枝 9s 轻摆、水纹 10/13s 横向流动（位移 80 = 波纹周期，无缝）、月晕 7s 呼吸；赛博——线框球 48s 旋转、扫描带 7s 自上而下、网格明暗 5s、地平线 4s、粒子闪烁 3.6/4.2s、HUD 角标 3s、球面亮点 1.8/2.3s。
- 实测（headless Chrome 1440×1000，文档高 3051/3187/3188px）：背景 `position:fixed`、`background-size:cover`，滚到底部截图三套主题背景仍在；隔 2.6s 两帧对比变化像素：素雅 432,590、国风 53,911、赛博 106,842（动画确实在跑）。移动端 390×844 同样覆盖（`shots/dynm_*.png`）。
- 相关文件：`public/design.css`、`public/ink.css`、`public/cyber.css`、`public/bg-art.svg`、`public/bg-art-ink.svg`、`public/bg-art-cyber.svg`。

## 足球跨午夜直播修复（v4.4）

- 现象：00:30 后打开「足球」，昨晚 22:00/23:00 开球仍在踢的比赛（英超 3 场、西甲 1 场）点「观看」显示无直播源，或直接跳到技术统计显示「已结束」。
- 根因：
  1. `findAnyMeta('fb-…')` 只在 `getSoccerWindow()` 里找比赛，而窗口从「今天」起，不含昨天 → 拿不到 meta → `/api/streams` 返回空候选。
  2. `openPlayer()` 对日期不在 [今天, +15] 窗口的场次强制跳到技术统计 tab，昨天开球的 live 场次被当成已结束。
  3. `buildSoccerDay()` 只取 `bjDate === date`，今天的列表看不到昨晚还在踢的场次。
- 修复（server.mjs / public/app.js）：
  - `findAnyMeta` 的 `fb-` 分支直接用 ESPN summary `event=` 取日期/时间/主客队/联赛名（时区 +8h），不再依赖窗口。
  - `getSoccerWindow` 起点改为昨天；`buildSoccerDay` 把昨天 `state==='in'` 的比赛并入今天列表并排最前（live 优先，再按时间）。
  - `openPlayer` 的 `liveNow` 判断允许 `status==='live'` 的跨天场次进直播 tab。
- 验证（2026-12-20 00:5x）：西甲 Valencia vs Espanyol（71' 直播中）→ 28 候选、22 个 OK，自动选中「咪咕 · 赛场原声 1080p」，播放 1920×1080；英超 3 场同样有咪咕/88看球原声 1080p、国内线路⑦ 1080p 等线路。
- APK「base.apk(1).1」（live.renren.top / 人人体育）：域名已过期停放（CNAME → overdue.aliyun.com），dex 为 360 加固 + 加密配置，接不出接口；其「原声」线路与咪咕/88看球同源，现已从这两个源直接拿到 1080p 原声。

## NFL 直播源（v4.5）

- **embedme（ESPN 英文原声）**：`nfl-<espnId>` → `https://hls.embedme.cfd/live/espn-<id>/index.m3u8`（Referer `https://clappr.embedme.cfd/`）。
  - 分片在 `*.tiktokcdn-us.com`，本机直连被 SNI 阻断 → 走本机代理（Clash Verge mixed-port `127.0.0.1:27258`，可用 `OUTBOUND_PROXY` 覆盖；需保持 Clash Verge 运行）。
  - 分片是「PNG 容器里塞 TS」：解 IDAT → RGB → weave → 校验头 `000eafa6` → gzip(1f8b) → TS；`unwrapEmbedmeSegment()` 处理多种合成策略（weave / LSB / TPIX / prefixed / raw gz / RAW / TSGZ）。
  - 播放列表经 `/api/hls` 改写为代理地址，`handleHls` 对 tiktokcdn 分片先 `proxyGet()` 再解码输出 `video/mp2t`。
- **抖音 · NFL超级碗（中文解说 1080p）**：官方账号抖音号 `NFLSuperBowl`，直播间 `https://live.douyin.com/NFLSuperBowl`。
  - 直接 GET 该页 HTML（无需登录/滑块）→ 解析内嵌 `hls_pull_url_map`（`\u0026` 转义，去 `\"` 后 `JSON.parse`）→ 取 `FULL_HD1`（3520x1984 母版，实际 1920x1080）或 `HD1`。
  - 缓存 60 秒（`_dyCache`）；`handleHls` 对 `douyinliving.com` / `livehwc4.com` 自动补 `Referer: https://live.douyin.com/`。
  - 仅 NFL 赛事挂此源（`douyinSources(meta)` 检查 `/NFL/i.test(meta.type)`）。
- 两者都在 NFL 直播卡的线路面板里，标 `embedme · ESPN` / `抖音 · NFL超级碗`，与 IPTV 兜底频道一起按分辨率和延迟排序。
- 实测（2026-12-20 比尔 vs 熊）：`/api/streams?id=nfl-401873126&force=1` → `embedme · ESPN` OK、`抖音 · NFL超级碗` OK；UI 切换两个源都能播（embedme 1280×720、抖音 1920×1080）。

## NFL 直播源扩展 + 画质/流畅度（v5.0，2026-12-20）

### 新增 NFL 专属源（仅 NFL 比赛触发）
- **企鹅直播 qie.tv**：拉 `https://m.qie.tv/directory/game/MLB?from=qq`（移动 UA）房间卡片（`live-room-card` / `live-room-card-title`），用队名中英文别名表（`NFL_CN_ALIAS`：熊/比尔/老鹰/酋长…，外加英文姓氏如 `bills`/`bears`）匹配标题命中主客两队，再请求 `https://m.qie.tv/<roomId>` 取内嵌 `"hls_url"`；候选带 `Referer: https://m.qie.tv/`，`/api/hls` 转发时对 `qiecdn.com` 补 `Referer/Origin: https://m.qie.tv/`。实测 3 个 NFL 房间（凉面小麦/薯片哥2/晓波解说）|1080p 约 600ms。房间列表缓存 90s。
- **Twitch**：专用无头 Chrome（`--remote-debugging-port=9433`，profile `chrome-profile-twitch`，`--proxy-server=$OUTBOUND_PROXY` 本机 Clash）渲染 `https://www.twitch.tv/directory/all/tags/nfl`，抽 `a[data-a-target="preview-card-channel-link"]` 的 login 与卡片标题，同样按队名匹配；对命中频道（最多 2 个）开 `https://www.twitch.tv/<login>`，用 `Target.setAutoAttach`+worker `Network.requestWillBeSent` 捕获 `usher.ttvnw.net/api/v2/channel/hls/<login>.m3u8?acmb=…` 播放入口。候选标 `proxy:true`：`probe()` 改走 `curlFetchLike`（系统 curl 走 `OUTBOUND_PROXY`，`-L` 跟随重定向，替代 Node 直连），`/api/hls` 对 `ttvnw.net/twitch.tv` 用 `curlProxyGetFull` 取包并改写 m3u8 / 透传分片。频道列表缓存 120s，单频道流地址缓存 120s。实测 `Twitch · leekkon1` 1080p 约 4.7s、`yungdjreacts` 720p 约 9s。
- 依赖：本机 Clash Verge 代理 `OUTBOUND_PROXY=http://127.0.0.1:27258`（在跑才行；不跑时 twitch 源/embedme 源会失败，其余源不受影响）。诊断接口：`GET /api/twitch/status[?login=xxx]`。
- 调试坑：`_twDs` 里 `Runtime.evaluate` 的表达式漏一个 `)` 会静默返回 SyntaxError 对象导致频道列表恒为空——已在 2026-12-20 修复。

### 画质与流畅度（app.js playIndex）
- Hls 配置：`maxBufferLength 45→60`、`maxMaxBufferLength 90→120`、`maxBufferSize 80M→120M`、`abrEwmaDefaultEstimate 12M→20M`。
- 卡顿降级不再写死 `qpref=auto`：`waiting` 超过 3.5s 先临时 `currentLevel=-1` 并把 `autoTmpUntil=now+60s`，提示「临时切到自适应画质（1 分钟后恢复）」；`updLatency` 每秒检查，60s 后且 `readyState>=3` 时 `applyPref()` 恢复用户原偏好（默认最高）。用户手动在画质下拉选「自动」仍会持久化。
- 企鹅直播（20s 分段）特判：`hls.config.liveSyncDuration = 6; liveMaxLatencyDuration = 16`（按段数算会落后 50s）。

## 桌面版 / 安卓版打包（v5）

### Windows 桌面板（Electron 43）
- 源码 `desktop/`：`main.js`（找端口 5178、起内置 server、读 local.env 环境变量、单实例、外链走系统浏览器、菜单、F12/F11/F5）、`package.json`（electron-builder win x64 / `signAndEditExecutable:false`）。
- 构建：`cd desktop && npm i && npm run build`（需 `ELECTRON_BUILDER_CACHE=C:\AIwork\ebcache` 与 `ELECTRON_BUILDER_BINARIES_MIRROR=https://registry.npmmirror.com/-/binary/electron-builder-binaries/`）。NSIS portable 报 `makensis ... error creating mmap`，改发绿色版目录 + zip。
- 产物：`desktop/dist/Guanlan-1.0.0-win-x64/` 与 `Guanlan-1.1.0-win-x64/`（`观澜.exe` + `resources/app.asar` + `resources/server/`；asar 内含 `main.js`，server 含 `server.mjs`、`bracket.mjs`、`public/`、`local.env`）+ 对应 zip（1.1.0 版 141.1 MB）+ `使用说明.txt`。
- 运行：解压后双击 `观澜.exe`（或命令行加 `--no-sandbox`）。首次运行在 exe 同目录生成 `GuanlanData`（Chromium 用户数据）。测试时注意本会话环境变量 `ELECTRON_RUN_AS_NODE=1` 会让 Electron 以 node 模式启动，需先 `Remove-Item Env:ELECTRON_RUN_AS_NODE`。
- 打包后已实测启动成功（CDP 9402，页面标题「观澜 — 观天下赛事，览竞技风云」，tab 篮球/足球/NFL，12 张赛程卡）。

### 安卓版（WebView 壳，minSdk 24 / target 34）
- 源码 `android/app/`：`AndroidManifest.xml`（`com.guanlan.app`，label 观澜，`usesCleartextTraffic=true`，icon `@mipmap/ic_launcher`，theme `Theme.Material.NoActionBar`，v1.1.0 起 versionCode 2 / versionName 1.1.0）、`java/com/guanlan/app/MainActivity.java`（WebView 全屏播放 onShowCustomView、自动播放、页面顶栏 `.top-right` 由 JS 注入 ⚙ 按钮弹原生地址框并持久化 SharedPreferences `guanlan.url`，默认 `http://10.125.191.126:5178`，返回键优先退出全屏/网页后退；另有隐藏 WebView 浏览器服务，见下）。
- SDK：`android/sdk`（cmdline-tools/latest、platforms/android-34、build-tools/34.0.0、platform-tools）；JDK 21 编译：`javac --release 8 -parameters -classpath android.jar`（必须加 `-parameters`，否则 d8 8.2.2 对匿名内部类 `MethodParameters` 空名 NPE）、`jar cf classes.jar`、`d8 --lib android.jar --min-api 24 --output dexout classes.jar`。
- 打包链：`aapt2 compile --dir res -o compiled.zip` → `aapt2 link -o base.apk -I android.jar --manifest app/AndroidManifest.xml --min-sdk-version 24 --target-sdk-version 34 compiled.zip` → Python zipfile 加 `classes.dex` → `zipalign -f 4` → `apksigner sign --ks guanlan.jks`（v2+v3 已验证）→ `aapt2 dump badging`。
- 图标：`android/res/mipmap-{mdpi,hdpi,xhdpi,xxhdpi,xxxhdpi}/ic_launcher.png` 由 `public/icon-512.png` 生成。
- 产物：`android/Guanlan-1.0.0.apk`（131.9 KB）与 `android/Guanlan-1.1.0.apk`（135,975 字节，含 MainActivity 及内部类共 5 个 class + resources.arsc + manifest + 5 套图标 + classes.dex，签名 v2/v3 通过）。手机与服务器同一局域网，打开 App 即连 `http://10.125.191.126:5178`，点顶栏 ⚙ 可改地址。

## 公网访问（任意网络都能用）—— v5.1

- server.mjs 启动后自动拉起 SSH 反向隧道（Windows 自带 `C:\Windows\System32\OpenSSH\ssh.exe`，`-R 80:127.0.0.1:5178 nokey@localhost.run`），从输出里抓 `https://xxxx.app.lhr.life` 存到 `/api/tunnel`；6 秒自动重连；`/api/tunnel` 返回 `{enabled,status,url,since,tries,err}`。
- 页面右上角显示「公网 · xxxx.app.lhr.life」chip（id `#tunnel-link`，app.js 的 `refreshTunnelLink()` 每 15s 刷新，点击直达）；移动端 <=720px 时隐藏 slogan 给 chip 让位。
- 手机在任意网络（移动数据、别的 Wi-Fi）直接打开该 https 地址即可；Android App 里点 ⚙ 把地址填进去（`MainActivity.onReceivedError` 在主页加载失败时会自动弹出地址输入框）。
- 开关：`GUANLAN_TUNNEL=0` 关闭；`GUANLAN_TUNNEL_USER`/`GUANLAN_TUNNEL_HOST`/`GUANLAN_SSH` 可覆盖；`GUANLAN_TUNNEL_USER=xxx@localhost.run` 走注册账号。
- 注意：localhost.run 免费隧道域名每次重连会轮换；同一 IP 同时只能保证一条隧道（多开会互相挤掉）；流量走共享带宽，视频经隧道会经过电脑转发。
- 实测：`https://2e2a8b09dc286a.app.lhr.life/` → 200；打包版 `观澜.exe` 启动后同样出现 `公网 · 4197747e9f9200.app.lhr.life`（已用 CDP 验证页面 chip 与 4 张赛程卡）。
- 重新打包：desktop 用 `npx electron-builder --win dir --x64` 出 win-unpacked 后复制为 `Guanlan-1.0.0-win-x64` 并 zip；Android 用上面的 javac/d8/aapt2/apksigner 链重打（v5.1 的 MainActivity 加了 onReceivedError → showUrlDialog）。

## 纯 HTTP 化：CBA 技术统计（腾讯）+ Twitch（v5.2，2026-12-20）

- **CBA / WCBA 技术统计**：getBox 的 cba 分支改走 	encentBox()（https://matchweb.sports.qq.com/kbs/matchStat?mid=100008%3A<mid>，纯 HTTP，无需 Chrome/球探）。按 	encent.gameInfo(mid) 的 periodGoals 生成四节/加时比分，playerStats.left/right 生成两队球员（号码、姓名、时间、得分、篮板、助攻、投篮/三分/罚球命中、抢断、盖帽、失误、犯规、±），	eamStats 生成球队对比，leaders 按本场最高得分/篮板/助攻生成；未开赛返回提示「比赛未开赛，技术统计尚未生成」。	c-100008-<mid> 直接用，非 tc id 按日期、队名（两字前缀+去后缀）、时间在腾讯回放列表里匹配。球探 	itanBox 已不再调用（代码保留，?cdn=1 等旧参数不再生效）。
  实测：	c-100008-100110760（12-18 江苏肯帝亚 95:87 辽宁本钢）、	c-100008-100110769（加时 5 节）→ 全字段；	c-100008-100110793 → 未开赛提示。
- **Twitch 直播源**：不再起 9334 无头 Chrome，全部走 https://gql.twitch.tv/gql（POST）：
  - 频道：operationName:"BrowsePage_Popular"，ariables.options.freeformTags:["nfl"]，persistedQuery sha256 97fed6737c9ef90e8552fb7d02bf4e5d20da0af3cad2a5492d9c93f94e95c29e；返回 data.game.streams.edges[].node.broadcaster.login，缓存 120s，按标题过滤（bills/bears/eagles/seahawks/…）。
  - 取流：PlaybackAccessToken（streamPlaybackAccessToken(channelName, params:{platform:"web",playerBackend:"mediaplayer",playerType:"site"})）→ https://usher.ttvnw.net/api/channel/hls/{login}.m3u8?client_id=kimne78kx3ncx6brgo4mv6wki5h1ko&token=…&sig=…&allow_source=true&allow_audio_only=true&allow_spectre=true&playlist_include_framerate=true&reassignments_supported=true&player_backend=mediaplayer&player_type=site&fast_bread=true，取 https://…index-dvr.m3u8 作为候选，缓存 2 分钟。
  - 前提：本机要有可用代理（GL_PROXY，Clash Verge 默认 127.0.0.1:27258/7890）；Twitch 的 GQL 与 m3u8 都经代理。代理不通时 Twitch 候选自动缺席，其他线路不受影响。
  - 实测：
fl-401873126（Bills vs Bears）→ Twitch · leekkon1 1080p、Twitch · billsbears8sg 720p 均可用；/api/twitch/status 返回当前 8 个 NFL 频道。
- **仍依赖本机 Chrome（CDP 9334）的只剩**：球探 	itanSched（CBA 赛季排名/赛程回放列表）、	itanPlayer（CBA 球员资料卡）、sportsurge.rocks / Reed 抓取（NFL 网页源）、paps/sportsteam 加密线路解密（/api/health 的 cdpUp 仍是这项的总开关）。

## 内置浏览器引擎：桌面 Electron Chromium + 安卓隐藏 WebView（v5.3，2026-12-20）

目的：不再依赖用户电脑装 Chrome/Edge，也不必靠手机和电脑同网段才能用全部功能。

### 桌面版：Electron 内置 Chromium 做隐藏浏览器
- `desktop/main.js` 新增本地 HTTP 服务 browserSvc（监听 127.0.0.1 随机端口，`GET /ping`、`POST /eval`）：
  - `POST /eval {url, wait, js, captureMedia, timeout}` → 用隐藏 BrowserWindow（`partition: persist:guanlan-resolver`、`contextIsolation:true`、`nodeIntegration:false`、`backgroundThrottling:false`、UA Chrome/131）加载 url；
  - `captureMedia:true`：`webRequest.onBeforeRequest` 抓第一个 `.m3u8` 即返回 `{text:'',media}`；
  - 普通模式：`did-finish-load`/`did-fail-load`/3–12s 超时后 sleep(wait≤15s) → `executeJavaScript(js || 'document.documentElement.outerHTML', true)` → `{text,media}`；任务串行队列 `resolverQueue`；结束必 `onBeforeRequest(null)` + `rwin.destroy()`。
- 启动流程：`pickPort → startBrowserService() → startServer(port)`，起 server 子进程时注入环境变量 `BROWSER_SVC_URL=http://127.0.0.1:<browserSvcPort>`；端口写进 `desktop/main.log` 的 `browserSvc port=...`。
- `server.mjs`：`const BROWSER_SVC = process.env.BROWSER_SVC_URL || ''`；`cdpGetText()` 与 `_cdpCaptureMedia()` 先走 `browserSvcEval()`（有返回即用）→ 否则本机 Chrome CDP（9334）→ 否则若 90s 内有在线手机回传（`phoneLastSeen`）走 `phoneSubmitTask` 队列 → 否则返回空。
- 效果：球探 titanSched / titanPlayer、sportsurge.rocks / Reed、paps 加密线路（sportsteam）现由 Electron 内置 Chromium 隐藏窗口完成，电脑装了桌面版就不需要另装 Chrome/Edge；`/api/health` 里 `browserSvc:true`。
- 实测（本会话无交互桌面，需 `ELECTRON_DISABLE_SANDBOX=1` + `--headless=new --disable-gpu` 起 Electron，普通桌面双击即可）：
  - dev：`desktop/main.log` → `browserSvc port=57380`，`GET http://127.0.0.1:5496/api/health` → `{"chrome":false,"browserSvc":true}`；`POST /eval {url:"https://example.com",js:"document.title"}` → `{"text":"Example Domain","media":""}`；`/api/player?id=1&league=cba` 2.9s 经隐藏窗口返回。
  - 打包版 `Guanlan-1.1.0-win-x64/观澜.exe`：`GET http://127.0.0.1:5179/api/health` → `browserSvc:true`，同上接口 2.9s 返回，证明 asar 内 main.js 与 `resources/server/server.mjs` 均是新版。
- 注意：dev 启动 Electron 前须 `Remove-Item Env:ELECTRON_RUN_AS_NODE`；Electron 日志里 icon.ico 警告来自 dev 版 `build/icon.ico` 缺失，不影响运行。

### 安卓版：App 内隐藏 WebView 作为手机浏览器引擎
- `MainActivity.java` v1.1.0：主 WebView 之外建 `helper` 隐藏 WebView（1×1、GONE，UA=Chrome/131 Android Pixel 7、渲染进程 JavaScript+DOM 存储、mixed content allow），`shouldInterceptRequest` 拦 `.m3u8`，`onPageFinished` → 等 wait → `evaluateJavascript(js||outerHTML)`（`decodeJsValue` 用 JSONTokener 解字符串）→ 回 `{text,media}`；兜底 12s 定时求值。
- 后台线程 `startPhonePoller()`（daemon）：`GET {base}/api/phone/next?timeout=20000` 长轮询 → 收到 `task {id,url,wait,js,captureMedia}` → `runOnUiThread(startHelperTask(...))` → CountDownLatch(22s) → `POST {base}/api/phone/result {id,text,media,ok}`；base 取 SharedPreferences `guanlan.url`（去尾斜杠），因此 App 的任意地址/公网地址都能回传。
- 服务端队列：`phoneWaiters[]`、`phonePending{}`、`phoneSubmitTask()`（超时 12–20s）、路由 `/api/phone/next` `/api/phone/result`、`/api/health.phone`（90s 内见过手机为 true）；`_cdpGetText`/`_cdpCaptureMedia` 的兜底顺序：browserSvc → 本机 CDP → 手机。
- 地址设置：`injectGear()` 在网页 `.top-right` 注入 `<button id="gl-gear" class="icon-btn">⚙`，点击调 `window.GuanlanNative.openSettings()`（`addJavascriptInterface(new Bridge(),"GuanlanNative")` → runOnUiThread → `showUrlDialog()`）；主页面加载失败 `onReceivedError` 自动弹地址框；原来悬浮的 ⚙ 已移除。
- 实测（无 Chrome 环境：`PORT=5199 CDP_PORT=1 CHROME=_fake_chrome.exe`）：`/api/player?id=100008&league=cba` 触发手机任务 1 条（`url=https://nba.titan007.com/cn/team/player.aspx?playerid=100008`、`js=document.body.innerText`、`wait=2500`），模拟手机回传后 dispatched 1 / answered 1，`/api/health` → `phone:true`。
- 构建（同 v5 链）：`javac --release 8 -parameters -classpath android.jar -d classes MainActivity.java gen/R.java` → `jar cf classes.jar -C classes .` → `d8 --lib android.jar --min-api 24 --output dexout classes.jar` → `aapt2 compile --dir res -o compiled.zip` → `aapt2 link ...` → ZipArchive 追加 classes.dex → `zipalign -f 4` → `apksigner sign --ks guanlan.jks --ks-pass pass:guanlan2026 --key-pass pass:guanlan2026 --out Guanlan-1.1.0.apk`（v2+v3 通过）。
- 产物：`android/Guanlan-1.1.0.apk`（135,975 字节，versionCode 2，versionName 1.1.0）。

## 安卓独立版：服务端内置进 App（v5.4，versionCode 3 / 1.2.0）
目标：手机不连电脑、不用局域网，也不用公网隧道，App 内自带 Node 服务。

- 运行时：`AtFlun/nodejs-mobile` v22.23.2 `android-libnode.zip`（经本机代理 127.0.0.1:27258 下载）→ `android/node/libnode/bin/arm64-v8a/libnode.so`（117,824,576 B，导出 `_ZN4node5StartEiPPc`，`.note.android.ident` API=30 → 设备需 Android 11+ / arm64）＋ `include/node`。APK 内同时带 `libc++_shared.so`（NDK sysroot）。
- JNI 桥 `android/node/bridge.cpp`：`Java_com_guanlan_app_NodeBridge_start(String[] args, String cwd)` → chdir(cwd)、`HOME/TMPDIR=cwd`、`PORT=5178`、`GUANLAN_TUNNEL=0`、`node::Start(argc, argv)`；`android/app/java/com/guanlan/app/NodeBridge.java` 先 `loadLibrary("node")` 再 `loadLibrary("nodebridge")`。
- 编译（NDK r27 / `android/sdk/ndk/27.2.12479018`，临时目录要可写）：
  `$env:TMP=$env:TEMP=C:\AIwork\nba-live\android\node\tmp`
  `aarch64-linux-android30-clang++.cmd -shared -fPIC -O2 -std=c++17 -I libnode\include\node -L libnode\bin\arm64-v8a -o nodebridge.so bridge.cpp -lnode '-Wl,-soname,libnodebridge.so'`（PS 里 `-Wl,-soname,...` 必须加引号）→ 50,400 B。
- `MainActivity.java` v1.2.0：`LOCAL_URL=http://127.0.0.1:5178`；升级到 appver 3 时清掉旧 `url` 偏好；`startEmbeddedServer()` 后台线程 `extractAssets()`（按 versionCode 解压 `assets/assetlist.txt` 列出的文件到 `filesDir`，含 server.mjs、bracket.mjs、public/**、local.env）→ 载入 libnode → `NodeBridge.start(new String[]{"node", "--max-old-space-size=512", dir+"/server.mjs"}, dir)`；另一线程轮询 `/api/health`（最长 90s）就绪后 `web.loadUrl(LOCAL_URL)`，期间显示「正在启动内置服务…」；失败/超时可点击重试；`onDestroy` 300ms 后 `killProcess(myPid())` 回收 Node 线程。隐藏 WebView helper 轮询 `httpGet(base+"/api/phone/next")` 逻辑不变（base=本地），titan/paps 任务仍由手机自己完成。
- `server.mjs`：`IS_ANDROID = process.platform === 'android'` 时注册 `unhandledRejection`/`uncaughtException` 只记录不退出（手机上看不到崩溃栈）。
- `AndroidManifest.xml`：versionCode 3 / versionName 1.2.0、`android:largeHeap="true"`、`android:extractNativeLibs="true"`；aapt2 link 参数 `--min-sdk-version 30 --target-sdk-version 34`。
- 构建链：`aapt2 compile --dir res -o compiled.zip` → `aapt2 link -o base.apk -I android.jar --manifest app/AndroidManifest.xml -R compiled.zip -A assets --java gen --auto-add-overlay --min-sdk-version 30 --target-sdk-version 34` → `javac --release 8 -parameters -encoding UTF-8 -cp android.jar -d classes app/java/com/guanlan/app/*.java gen/.../R.java` → `d8 --release --lib android.jar --min-api 30 --output dexout <classes>` → `python make_apk.py`（把 `classes.dex` 与 `lib/arm64-v8a/{libnode.so,libnodebridge.so,libc++_shared.so}` 合进 base.apk，.so 用 STORED）→ `zipalign -f -p 4 unsigned.apk aligned.apk` → `apksigner sign --ks guanlan.jks --ks-pass pass:guanlan2026 --key-pass pass:guanlan2026 --ks-key-alias guanlan --out Guanlan-1.2.0.apk aligned.apk`（v3 签名已验证，证书 SHA-256 42df2d89…）。
- 产物：`android/Guanlan-1.2.0.apk`（123,329,252 字节；39 个条目；assets 25 个含 assetlist.txt；minSdk 30 / target 34；libnode.so 未压缩）。无真机/模拟器，运行时未实测；装到 Android 11+ arm64 手机后启动即自起本地服务。

## 安卓独立版 v5.5（versionCode 4 / 1.2.1）：WebView 白闪 + 录屏存相册

- **白闪修复**：Android WebView 里 `backdrop-filter` 与 `<video>` 硬件层冲突（等流时白糊+闪烁）。`app.js` 顶部检测 `window.GuanlanNative` → `<html class="android-app">`；`style.css` 新增 `html.android-app` 覆盖：`.topbar/.player-layer/.pc-layer/.rec-toast/.cal-pop/.bg-orb` 一律 `backdrop-filter:none !important`，`.player-layer` 改不透明 `#04070b`，`.video-wrap` 加 `isolation:isolate`，`video` 加 `translateZ(0)`。
- **加载遮罩**：`playIndex()` 不再直接隐藏 `#video-msg`，而是写 `<div class="vm-spin"></div><div>正在加载 线路名 …</div>` 并加 `.loading`（黑底+转圈，`.video-msg.loading{background:#000;flex-direction:column}`）；`onPlaying` 首帧后才移除遮罩；`loadStreams` 的错误/空线路提示去掉 `.loading`。重试/换线期间也一直有遮罩，不再闪。
- **录屏直接存相册**：`Bridge.saveRecording(name, mime)`（`@JavascriptInterface`）后台线程读 `filesDir/Videos/观澜录屏/<name>` → `MediaStore.Video.Media` 插入（`RELATIVE_PATH=Movies/观澜录屏`、`IS_PENDING` 两段式、MIME 按 mp4/webm），完成后 `evaluateJavascript("window.__glRecSaved(name, ok, err)")`，删临时文件。`recDeliver()` 新增安卓分支：POST `/api/recording?name=...`（本地服务落盘）→ `GuanlanNative.saveRecording()` → 回调 `__glRecSaved` 弹「已保存到相册」/失败可重试。`recPickMime()` 安卓优先 `video/mp4;codecs=avc1.42E01E,mp4a.40.2` / `video/mp4`，不支持回落 webm。
- **一键构建**：`android/build_apk.ps1`（同步 assets + assetlist → aapt2 compile/link → javac → d8 → make_apk.py → zipalign → apksigner），用法：`powershell -NoProfile -ExecutionPolicy Bypass -File android\build_apk.ps1 -Version 1.2.1`（PS 执行策略限制 `& .\xx.ps1`，需走 powershell.exe -File）。
- 产物：`android/Guanlan-1.2.1.apk`（123,333,348 字节；versionCode 4 / 1.2.1；minSdk 30 target 34；dex 28,336 B 含 saveRecording/__glRecSaved/MediaStore）。桌面 zip 里同步的 public/app.js、style.css 已更新（`Guanlan-1.1.0-win-x64.zip` 150,856,383 B）。

## 安卓独立版 v5.6（versionCode 5 / 1.2.2）：修 1.2.1 启动失败 + 联赛菜单换行

- **1.2.1 打不开的根因**：`build_apk.ps1` 用 Windows PowerShell 5 的 `Set-Content -Encoding UTF8` 写 `android/assets/assetlist.txt`，带 BOM（`EF BB BF`）→ APK 内首行成 `\uFEFFbracket.mjs`，`MainActivity.extractAssets()` 的 `getAssets().open(line)` 抛 `FileNotFoundException: bracket.mjs`，启动即显示「内置服务启动失败」。
- **修复**：`build_apk.ps1` 改 `[System.IO.File]::WriteAllText(..., New-Object System.Text.UTF8Encoding($false))` 写无 BOM + LF 的 assetlist；`extractAssets()` 逐行 `replace("\uFEFF","")` 兜底；`APP_VER 4→5`、`AndroidManifest.xml` versionCode 5 / 1.2.2（旧 `.assets-4` 标记失效，升级后自动重新解压全部 24 个文件）。
- **联赛菜单截断**：`style.css:487` 的 `@media (max-width:720px) .league-bar{overflow-x:auto;flex-wrap:nowrap}` 把末尾「NBA数据」截成一半。`design.css` 末尾追加 `@media (max-width:720px){.league-bar{flex-wrap:wrap;overflow-x:visible;padding-bottom:0}.lg-chip{flex:0 0 auto}}` → 手机端 6 个 chip 分两行全部显示（390 宽实测：行1 NBA/CBA/男篮亚洲杯/奥运男篮，行2 FIFA世界杯/NBA数据，scrollW=clientW=358）。
- 产物：`android/Guanlan-1.2.2.apk`（123,333,348 字节；versionCode 5 / 1.2.2；minSdk 30 target 34；assetlist 无 BOM、首行 `bracket.mjs`、24 行；含 1.2.1 的录屏存相册 + 白闪修复）。桌面副本 `design.css` 已同步并重打 `Guanlan-1.1.0-win-x64.zip`（150,856,534 B）。

## 桌面版 v5.7：修「双击 exe 没反应/闪退」（Chromium 沙盒 0x80000003）

- **现象**：部分电脑上双击桌面包 `观澜.exe` 立刻退出，退出码 `-2147483645`（0x80000003 STATUS_BREAKPOINT），无窗口无报错；加 `--no-sandbox` 或设环境变量 `ELECTRON_DISABLE_SANDBOX=1` 才能起。`app.commandLine.appendSwitch('no-sandbox')` 写在 main.js 里无效（崩在 main.js 执行之前）。
- **双层修复**：
  1. `desktop/main.js`：顶部加 `app.commandLine.appendSwitch('no-sandbox')`；日志改写到 `os.tmpdir()/guanlan-main.log`（asar 内不可写）；重打 `resources/app.asar`。
  2. 新增 `desktop/launcher.cs`（csc 编译，139,264 B）：真正的 Electron 主程序改名 `GuanlanCore.exe`，`观澜.exe` 变为启动器——清掉 `ELECTRON_RUN_AS_NODE`、设 `ELECTRON_DISABLE_SANDBOX=1` 后拉起同目录 `GuanlanCore.exe`（透传参数；找不到主程序弹窗提示）。启动器与主程序必须放在同一目录。
- **验证**：启动器退出码 0；主进程窗口标题「观澜 — 观天下赛事，览竞技风云」；内置服务监听随机端口、页面正常加载。
- **产物**：`desktop/dist/Guanlan-1.1.0-win-x64.zip`（141.2 MB，含 `观澜.exe` 启动器 + `GuanlanCore.exe`，无运行时 `GuanlanData`）；`使用说明.txt` 已更新。

## 移除账号登录信息 + Android 滑动白屏缓解（桌面板 1.1.1 / 安卓 1.2.3）

- **清空登录态**：`local.env` 只保留注释（`MIGU_USER_ID` / `MIGU_TOKEN` / `TENCENT_COOKIE` 全部移除），工作区备份在 `local.env.bak`（不进任何安装包）；`android/assets/local.env`、`desktop/dist/*/resources/server/local.env` 同步清空；README v4.0 节里的咪咕 userId/token/手机号已涂掉。清空后咪咕登录线路匿名可用则用（rateType 3）、不可用则显示不可用。
- **Android 快速滑动露白/白块**：WebView 瓦片光栅化跟不上 + 固定背景 `.bg-art` 的 transform 动画与 `will-change:transform` 常驻合成层。修复：`MainActivity` 加 `s.setOffscreenPreRaster(true)`（屏幕外预光栅化）；`style.css` 末尾 `html.android-app` 覆盖——`.bg-art` 关动画/transform/will-change 并隐藏 `::before/::after`，`.menu-view/.stats-view/.topbar::after/.g-card` 关动画，`.g-card/.ticker-track` 关 will-change，`.bg-court/.bg-orb/.bg-wave` 直接隐藏。`APP_VER 5→6`、`versionCode 6 / versionName 1.2.3`（升级后自动重新解压 assets）。
- **产物**：
  - `android/Guanlan-1.2.3.apk`（123,329,252 B，versionCode 6 / 1.2.3，minSdk 30 target 34，v3 签名；APK 内 `assets/local.env` 仅注释，无 MIGU 行；`assets/public/style.css` 含新规则）。
  - `desktop/dist/Guanlan-1.1.1-win-x64.zip`（141.2 MB，`package.json` 1.1.1，`resources/server/local.env` 157 B 仅注释，`style.css` 已同步；启动器烟测窗口标题正常）。

## 桌面安装包（Windows，v5.9 自研安装器）
- 文件：`desktop\dist\installer\观澜安装程序.exe`（148,252,672 B，SHA-256 `5D65A746DDA81D91F5542FAE302EAF45E5B4EE94E982CA166FFDF0FC125EEBC4`，内嵌 `payload-1.1.1.zip`，与 `Guanlan-1.1.1-win-x64.zip` 同一套文件：观澜.exe 启动器 + GuanlanCore.exe + Electron 运行时）。
- 源码：`desktop\custom-installer\installer.cs`（C# WinForms，.NET Framework 4.x 自带编译器即可编译，无需 Inno Setup）。
- 双击向导：选择安装目录（默认 `%LOCALAPPDATA%\Programs\Guanlan`，不需要管理员）→ 进度条 → 完成；默认勾选「在桌面创建快捷方式」「安装完成后启动 观澜」。
- 装完自动：桌面 `观澜.lnk`（指向 `观澜.exe` 启动器）、开始菜单 `观澜` 目录（观澜.lnk + 卸载观澜.lnk）、`HKCU\Software\Microsoft\Windows\CurrentVersion\Uninstall\Guanlan` 卸载项（显示名称/版本/发布者/安装位置/EstimatedSize）；卸载脚本为安装目录 `卸载观澜.cmd`（结束 观澜.exe/GuanlanCore.exe → 删快捷方式/开始菜单/注册表/安装目录）。
- 静默参数：`/S /DIR=<目录> /NOSHORTCUT /NOSTART /NOREG /NOLAUNCH`；静默模式在 stdout 输出 `INSTALL_OK <dir>` 或 stderr `INSTALL_FAIL <异常>`。
- 安装前预检（v5.10）：点「安装」先试写目标目录，不可写（权限不足 / 火绒拦截 / 选了只读位置如 `C:\Windows\System32`）时弹窗给出原因并询问「是否改用默认目录」；`DoInstall` 创建目录失败时抛中文提示（含目录路径 + 建议退出火绒）。「浏览…」选到名为 Guanlan 的目录时不再重复拼 `\Guanlan`。目录不可写时安装向导把状态写「安装位置不可写」并不进入安装。
- 排障日志：`%TEMP%\guanlan_installer_log.txt` 与安装程序同目录 `guanlan_installer_log.txt`（快捷方式/注册表失败时记录异常）。
- 注意：本机如装有火绒安全软件，其后台服务 `HipsDaemon` 会拦截未签名安装程序写桌面/开始菜单/注册表（报 `UnauthorizedAccessException`，界面无提示）。请先在托盘右键火绒 → 退出（确认任务管理器里没有 HipsDaemon），或把安装程序加入火绒白名单，再运行安装程序。Inno Setup 旧版 `Guanlan-1.1.1-Setup.exe` 已废弃删除。
- 重新编译（在 `desktop` 目录）：
  `C:\Windows\Microsoft.NET\Framework64\v4.0.30319\csc.exe /nologo /target:winexe /optimize+ /codepage:65001 /r:System.Windows.Forms.dll /r:System.Drawing.dll /r:System.IO.Compression.dll /r:Microsoft.CSharp.dll /win32icon:build\icon.ico /resource:dist\payload-1.1.1.zip,payload.zip /out:dist\installer\观澜安装程序.exe custom-installer\installer.cs`
- 重新打包载荷：把 `dist\Guanlan-1.1.1-win-x64\*` 压成 `dist\payload-1.1.1.zip`（不含顶层目录，`ZipFile.CreateFromDirectory(dir, zip, CompressionLevel.Optimal, false)`）。

## v5.10：手机空赛程黑底修复 + 安装器目录预检（2026-12-20）
- **手机端空赛程下半截黑底**（足球-中超 12-20 无赛程时）：根因 `tokens.css` 手机媒体查询把 `--h-topbar` 设为 `auto`，`design.css` 的 `min-height:calc(100vh - var(--h-topbar))` 因此变非法 calc → 计算为 0，面板只剩 443px 高、下方露出深色 `--dk-950` 底。修复：`tokens.css` 新增纯数值 `--h-topbar-px`（`:root` 56px，手机 94px），`design.css` `#menu-view,#stats-view` 改 `min-height:calc(100vh - var(--h-topbar-px,56px))`；默认浅色主题 `html/body` 背景改 `#EEF2F1`（深色主题不变）。实测 390×844：`mvH=750`、`mvBottom=844`。
- **桌面安装器**：`观澜安装程序.exe` 重新编译（148,252,672 B，见上）；`Guanlan-1.1.1-win-x64.zip` / `payload-1.1.1.zip` 已用新 public 文件重打（`tokens.css`、`design.css` 与源码一致）。
- **Android**：`android\Guanlan-1.2.4.apk`（123,329,252 B，versionCode 7 / versionName 1.2.4，minSdk 30 / target 34，v3 签名；`assets/public/tokens.css` 含 `--h-topbar-px` 修复）。构建：`powershell -NoProfile -ExecutionPolicy Bypass -File build_apk.ps1 -Version 1.2.4`（本机无 pwsh，用 powershell 5.1）。

## v5.11：未开赛/已结束比赛禁用「观看」+ 技术统计弹层禁用「直播」页签（2026-12-20）
- 卡片：`app.js` `gameCardHtml()` `watchDisabled = !live`（原来只禁用未开赛）；未开赛 / 已结束都带 `disabled` + `title`（比赛未开赛，暂无直播 / 比赛已结束，暂无直播）；卡片右侧「技术统计」仍可点。
- 播放弹层：`openPlayer()` 用 `gameStateOf(g) === 'in'` 判直播；非直播强制 `tab='stats'`，并给 `.ptab[data-v="live"]` 设 `disabled` + 提示；`setPlayerTab()` 与点击绑定都拦截 `disabled` 的页签，已结束比赛从技术统计进弹层后「直播」页签点不进去、不请求线路。
- 样式：`design.css` `.ptab:not(:disabled):hover` + `.ptab:disabled{opacity:.42;cursor:not-allowed}`。
- 复测（CDP 390×844 / 1280×900）：12-20 已结束 4 场 `disabled=true`；12-21 未开赛 10 场 `disabled=true`；技术统计弹层 `liveDisabled=true`、`activeTab=stats`，点直播页签后仍 `stats`、`chips=0`；模拟 `state:'in'` 卡片按钮 enabled。
- 重新打包：`desktop\dist\installer\观澜安装程序.exe`（148,252,672 B，SHA-256 `20C5EBBB1AD2524778C3CFF73932983956A9F610D004018B41A0C41E9E5367D5`）、`Guanlan-1.1.1-win-x64.zip`（148,103,184 B）、`payload-1.1.1.zip`（148,098,784 B）；`android\Guanlan-1.2.5.apk`（123,329,252 B，versionCode 8 / 1.2.5，v3 签名，`assets/public/app.js`、`design.css` 已含改动）。

## v5.12：手机日历弹层居中可关 + 全屏自动横屏（2026-12-20）
- **手机日历弹层**（原 `position:fixed;top:88px` 被顶栏压住、超屏无滚动、只能点外部关）：
  - `app.js`：`calOpen()` 懒创建遮罩 `#m-cal-mask`（点击关闭）；`renderCalendar()` 头部在 TODAY 后加关闭钮 `<button class="mc-close" data-close="1">✕</button>`，点击 `calOpen(false)`。
  - `style.css` / `design.css` 手机媒体查询：`.m-cal-pop{position:fixed;left:50%;top:50%;transform:translate(-50%,-50%);width:min(92vw,356px);max-height:calc(100vh - 32px);max-height:calc(100dvh - 32px);overflow-y:auto}`；遮罩 `.m-cal-mask{position:fixed;inset:0;background:rgba(6,12,14,.42);z-index:399}`（桌面 `display:none`）；日历整体缩小：`.mc-cell{height:44px}`、`.mc-cell b{font-size:16px}`、`.mc-cell .d{top:3px;left:5px;font-size:10px}`、`.mc-dow{padding:var(--sp-1) 0;font-size:var(--fs-2xs)}`、`.mc-title{font-size:var(--fs-lg)}`、`.mc-today{padding:var(--sp-1) var(--sp-2);font-size:10px}`、`.mc-arrow{width:28px;height:28px;font-size:18px}`、`.mc-close{width:30px;height:30px;font-size:15px}`。
  - CDP 390×844：pop top=255 bottom=589 h=334 w=356，遮罩可见、✕ 与遮罩点击均弹出（popHidden/maskHidden=true）；320×568 top=117 bottom=451、overflowY=auto；桌面 1280×900 仍为原下拉（400×449，遮罩 display:none）。
- **全屏自动横屏/退出回竖屏**：
  - 网页（`app.js` `onFsChange()`）：进入全屏时 `screen.orientation.lock('landscape')`（Promise reject 静默吞掉），退出全屏 `screen.orientation.unlock()`；桌面不支持时无影响。
  - Android WebView（`MainActivity.java`）：`onShowCustomView` 里 `setRequestedOrientation(ActivityInfo.SCREEN_ORIENTATION_SENSOR_LANDSCAPE)`，`exitCustomView()` 里 `setRequestedOrientation(ActivityInfo.SCREEN_ORIENTATION_PORTRAIT)`（新增 `import android.content.pm.ActivityInfo`）；`configChanges` 已含 orientation 不重建。
- **21:00 西甲 Málaga vs Rayo Vallecano 仍显示未开赛**：当时（21:02）ESPN 数据里 status 还是 pre（开球晚了几分钟）；21:10 复查 `fb-esp.1-401882759` 已 `state=in status=live 1-0`，列表每 15 秒 `loadDay()` 自动刷新，刷新后按钮自动可点；非代码问题。若仍为 pre，源端未开球，页面不会误判。
- 重新打包：
  - `desktop\dist\installer\观澜安装程序.exe` 148,253,184 B，SHA-256 `42E87C474BA2C35E58E15602B7D814B13255104D5CDC8E81B7A53E60FDD57770`（内嵌 payload-1.1.1.zip，app.js/design.css/style.css 已同步）。
  - `desktop\dist\payload-1.1.1.zip` 148,099,266 B（SHA-256 `143DD1C424B8F81A5FB1498C62EB39C547E6A412456F3D1ED0DF987BCCA608FC`）；`desktop\dist\Guanlan-1.1.1-win-x64.zip` 148,103,666 B（SHA-256 `B45B84B71D591B0AB6D9EBAAF25DB06F8669161D94D5DA443EAFC9A6CB0D3A9C`）。
  - `android\Guanlan-1.2.6.apk` 123,333,348 B，versionCode 9 / versionName 1.2.6，v3 签名，SHA-256 `1A053707A57E70F2AB6B4503CA320048B1A29AC4ED9DFA3EF181DD4F8B6D0932`；构建命令 `powershell -NoProfile -ExecutionPolicy Bypass -File build_apk.ps1 -Version 1.2.6`。
## v5.14：GitHub Releases 应用内自动更新（桌面 1.1.3 / Android 1.2.9，2026-12-21）
- **仓库与发布**：<https://github.com/John-Liu1/guanlan>，Release `v1.1.3`（id 490724042）。资产：`Guanlan-Setup.exe`（148,257,280 B，SHA-256 `5e3475a42b26b6f243a92f4404110eed49c342fadb112753ecb323ceae799b86`）、`Guanlan-Android.apk`（Android 1.2.9，123,337,444 B，SHA-256 `1f9913f6f83d5616be2133fd2adc655658530779ffc6daff089f97508da07fc8`）、`latest.json`（1,160 B）。
- **更新通道**：优先 `api.github.com/repos/John-Liu1/guanlan/releases/latest` → 资产 `latest.json`（`Accept: application/octet-stream`）→ 读 `desktop` / `android` 的 version/size/sha256/url；API 失败回退 `https://gh-proxy.com/<release asset url>`。下载顺序：API 资产 URL（302 到 release-assets，带 Accept）→ `github.com` 直链 → `https://gh-proxy.com/<直链>`。本机 github.com 直连超时，但 api.github.com、release-assets、gh-proxy 均通；Electron `net.fetch` 与 Android `HttpURLConnection` 实测都走通（api 200 → asset 302 → 206/200）。
- **桌面 1.1.3**（`desktop/main.js`）：启动 5 秒后 `checkForUpdates()`，之后每 6 小时一次（仅打包版）。弹窗「发现新版本 vX」→「立即更新」→ 进度窗 → 下载 `Guanlan-Setup.exe` → SHA-256 校验 → `spawn(exe, ['/S','/DIR=<安装目录>','/LAUNCH'])`，安装器先结束正在运行的 观澜/GuanlanCore（覆盖运行中文件）再静默安装并启动新版本；安装器 `AppVersion=1.1.3`，新增 `/LAUNCH`。
- **Android 1.2.9**（`MainActivity.java`）：`onCreate` 调 `checkUpdate(false)`（启动自动检查，每天一次成功时记录日期），设置对话框（⚙）里新增「检查更新」按钮（`checkUpdate(true)`）；发现新版本弹窗「立即更新」→ `DownloadManager` 下载到 Downloads（优先 API 资产 URL + Accept，失败用 `dl_fallback` 直链重试）→ 下载完成通知 → 点通知或回到 App 弹「是否立即安装」→ 未授权「安装未知来源」先跳系统设置，返回后继续 → `ACTION_VIEW` 调起系统安装器（`REQUEST_INSTALL_PACKAGES` 权限）。
- **本次构建**：`desktop\dist\Guanlan-1.1.3-win-x64\`、`desktop\dist\payload-1.1.3.zip`（148,102,908 B）、`desktop\dist\installer\观澜安装程序.exe`（148,257,280 B）；`android\Guanlan-1.2.9.apk`（versionCode 12 / 1.2.9，v3 签名）；`release\` 下三件套与 GitHub Release 一致。
- 重新打包命令：
  - 桌面：`node desktop\node_modules\@electron\asar\bin\asar.js pack desktop\_stage <dir>\resources\app.asar`；`ZipFile.CreateFromDirectory(<Guanlan-1.1.3-win-x64>, payload-1.1.3.zip, Optimal, $false)`；`csc.exe /nologo /target:winexe /optimize+ /win32icon:build\icon.ico /out:dist\installer\观澜安装程序.exe /r:System.Windows.Forms.dll /r:System.Drawing.dll /r:System.IO.Compression.dll /r:System.IO.Compression.FileSystem.dll /r:Microsoft.CSharp.dll /res:payload-1.1.3.zip,payload.zip custom-installer\installer.cs`。
  - Android：`powershell -NoProfile -ExecutionPolicy Bypass -File android\build_apk.ps1 -Version 1.2.9`。
- 发布新版本流程：改 `package.json` / `AndroidManifest.xml` 版本 → 按上面重打包 → 建新的 GitHub Release（tag `vX.Y.Z`）上传 `Guanlan-Setup.exe`、`Guanlan-Android.apk`、`latest.json`（填新 size/sha256）；旧版客户端读取 `releases/latest` 即提示更新。
## v5.15：手机日历点击修复 + 仓库改名说明（2026-12-21）
- **手机日历点什么都没反应（只能关闭）**：`app.js` `calOpen()` 把遮罩 `#m-cal-mask`（z-index 399）挂在 `document.body`，而日历 `#m-cal-pop`（z-index 400）在 `#menu-view` 内；`#menu-view` 有 `isolation:isolate` 形成独立层叠上下文，日历整体落到遮罩下面 → 点日期/切月全被遮罩吃掉（点遮罩只触发关闭）。修复：遮罩改为追加到 `pop.closest('#menu-view') || document.body`，与日历同一层叠上下文（400 > 399）。CDP 390×844 验证：`elementFromPoint` 命中日历（`inPop=true`）；点 `›` 切到 2027年1月、`‹` 切回；点 2026-12-21 后 `.m-day.active=2026-12-21`、弹窗与遮罩均关闭；遮罩 rect 0,0,390,844；点遮罩可关闭。
- **GitHub 仓库名**：GitHub 仓库名只允许 ASCII 字母/数字/`-`/`_`/`.`，无法用「观澜」作仓库名（API 改名会把名字清成 `-`），仓库保持 `John-Liu1/guanlan`；仓库描述与 README 标题改为「观澜 — 观天下赛事，览竞技风云（Windows + Android）」。
- **v1.1.4 / Android 1.2.10**：Release v1.1.4（id 490742271），`Guanlan-Setup.exe` 148,257,280 B SHA-256 `50b7a465fea0a46c8fc0fd754f6c3250f63662efd290012604defdb04ca040fc`；`Guanlan-Android.apk` 123,337,444 B SHA-256 `8028992765e8050e955095b1a4c18c8ea598cbd99c4fa19dbf44d02786c4d39d`；`latest.json` 877 B。旧 v1.1.3 release/tag 已删。
## v5.16：更新通道加固（桌面 1.1.5 / Android 1.2.11，2026-12-21）
- **桌面更新失败（HTTP 400）根因**：匿名调用 `api.github.com` 的配额按 IP 计算，1.168.179.200 当日 60 次/h 已用尽，`releases/latest` 及其资产 URL 返回 403/限流页；旧版候选顺序是「API 资产 → github.com 直链 → gh-proxy」，且 `downloadFile` 没有超时，直连挂起时界面就卡在一条线路上。
- **桌面 1.1.5（`desktop/main.js`）**：`fetchUpdateInfo` 改为先读 `gh-proxy.com/.../releases/latest/download/latest.json`（静态文件，不占 API 配额），API 只作兜底并用于获取资产直链；`downloadFile` 加 AbortController：连接 25 s 超时、读数据 45 s 无进展超时；候选线路 `gh-proxy → github 直链 → ghfast.top → API 资产`，逐个失败自动换线并聚合错误（`下载失败（gh-proxy:…；github:…）`）。
- **Android 1.2.11（`MainActivity.java`）**：自动检查更新节流 `24h → 1h`（修复当天发布新版后手机不提示）；`checkUpdate` 先读 gh-proxy `latest.json`，API 只作兜底/取 APK 直链；`startApkDownload` 主线路 `gh-proxy.com/<url>`，失败回调 `dl_fallback` 换 `github.com` 直链。
- **构建**：`desktop\dist\Guanlan-1.1.5-win-x64\`、`payload-1.1.5.zip`（148,103,234 B，Optimal）、`desktop\dist\installer\观澜安装程序.exe`（148,257,792 B，SHA-256 `4b84531f82fa29be0c7f2cef4fee26e87bff0ba317314553e4b089f6c3473f05`，静默安装到 `C:\AIwork\_t15\Guanlan` 验证 INSTALL_OK、桌面快捷方式、卸载注册表项均生成）；`android\Guanlan-1.2.11.apk`（versionCode 14 / 1.2.11，123,337,444 B，SHA-256 `e1c6ae7846fe3405c7a85440a519114b1754c8091d77669b20bdf88803df13da`）。
- **发布**：Release `v1.1.5`（id 490751810）：`Guanlan-Setup.exe` 148,257,792 B、`Guanlan-Android.apk` 123,337,444 B、`latest.json` 897 B。直链与 gh-proxy 拉取 `latest.json` 均为 200 且 `version=1.1.5`；旧 `v1.1.4` release 与 tag 已删。
- **注意**：已装 1.2.10 及以下的手机会被旧版 24h 节流挡住提示，需要手动安装一次 1.2.11（或等 24 h），之后按小时检查。
