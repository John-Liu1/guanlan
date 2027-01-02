# 观澜 GUANLAN

**观天下赛事，览竞技风云**

<p align="center">
  <img src="docs/shots/logo.png" width="150" alt="观澜 GUANLAN">
</p>

观澜是一款聚合式体育赛事直播应用：用一个页面看篮球、足球、NFL 的**实时比分、赛程、直播线路和技术统计**，一次安装覆盖 Windows 桌面端、Android 手机端，也可以直接跑网页版。

直播线路来自多个公开渠道的自动聚合与实测选线，播放器内置低延迟 HLS、清晰度探测、线路切换与录屏；技术统计、排名、对阵图一应俱全。桌面端和手机端都内置完整服务，无需额外配置，且支持应用内自动更新。

下载：[Releases 最新版本](https://github.com/John-Liu1/guanlan/releases/latest)

---

## 功能特色

### 🏀 篮球 / ⚽ 足球 / 🏈 NFL

- **篮球**：NBA、CBA、男篮亚洲杯、奥运男篮、FIFA 世界杯、NBA 数据榜
- **足球**：英超、西甲、中超、德甲、欧冠、世界杯、欧洲杯
- **NFL**：常规赛/季后赛赛程、比分、技术统计
- 赛程按日期分组，顶部 16 天日期条 + 月历弹窗（可翻月、TODAY 回今天），每天场次数一目了然

### 📺 直播线路

- 每个比赛自动聚合多条线路：咪咕官方、腾讯体育、88 看球、IPTV 体育频道、Twitch 主播、抖音直播、embedme 等
- 自动实测每条线路的**可用性、清晰度、延迟**，并按「清晰度优先、延迟其次」自动选线
- 线路以标签形式展示，点击即可切换；不可用线路灰显并注明原因
- 低延迟播放：目标缓冲 2 秒、最大 4 秒，落后自动 1.25 倍速追赶，落后超过 8 秒自动跳回直播
- **只有直播中的比赛才能看**：未开赛、已结束的场次「观看」按钮禁用（技术统计始终可看）
- 全屏（手机自动横屏，退出恢复竖屏）、**录屏**（保存到系统相册/视频目录）
- 内置 HLS 代理 `/api/hls`，解决跨域与防盗链

### 📊 技术统计

- **节比分 / 半场比分 / 加时**，足球含比赛事件（进球、黄牌、换人…）
- **球员技术统计表**：得分、篮板、助攻、投篮/三分/罚球、抢断、盖帽、失误、犯规、± 值
- **球员卡**：点击任意球员看头像、身高体重、生日、选秀/大学、赛季场均数据
- **球员 PK**：两队当家球星的五项数据对比条
- **本场数据王** & **球队统计**对比条
- **未出场（DNP）** 名单
- CBA 使用中文球员名与队标，NBA/足球/NFL 使用原文姓名
- 足球/篮球/NFL 联赛积分榜、赛季领先榜、NBA 球队排名与球员数据榜
- **对阵图**：季后赛/淘汰赛晋级树（NBA、欧冠、世界杯、欧洲杯、奥运男篮，出现淘汰赛时自动显示）

### 🎨 主题：钴蓝球场

- 全站统一为**钴蓝球场**主题（钴蓝顶栏、Bebas Neue 刊头、蓝色日期条、橙色观看按钮、浅蓝本场之星侧栏）
- 原「素雅 / 国风 / 赛博」三套主题与右上角主题切换按钮已移除，手机端与电脑端一致，不再保存主题偏好

### 📱 多端

- **Windows 桌面端**（Electron）：安装包向导，可选安装目录、桌面快捷方式、自动启动
- **Android 手机端**：内置 Node 服务 + WebView，开箱即用，不需要连电脑
- **网页端**：`node server.mjs` 即可在局域网或公网隧道访问

### 🔄 自动更新

- 桌面端与 Android 端启动后自动检查更新（每小时最多一次，可在「设置/⚙」里手动检查）
- 更新包下载带超时、多线路（gh-proxy 镜像 → 直连 → 备用镜像）与 SHA-256 校验
- 桌面端下载后自动替换并重启；Android 下载 APK 后自动拉起安装

---

## 截图

### 桌面端（钴蓝球场主题）

<table>
<tr>
<td width="50%"><img src="docs/shots/home-light.jpg" alt="桌面端首页"></td>
<td width="50%"><img src="docs/shots/calendar-desktop.jpg" alt="日历弹窗"></td>
</tr>
<tr>
<td><img src="docs/shots/stats.jpg" alt="技术统计"></td>
<td><img src="docs/shots/player.jpg" alt="直播播放器（多线路）"></td>
</tr>
</table>

<p align="center"><img src="docs/shots/bracket.jpg" width="88%" alt="淘汰赛对阵图"></p>

### 手机端

<table>
<tr>
<td width="32%"><img src="docs/shots/mobile-home.jpg" alt="手机端赛程"></td>
<td width="32%"><img src="docs/shots/mobile-calendar.jpg" alt="手机端日历"></td>
<td width="32%"><img src="docs/shots/mobile-stats.jpg" alt="手机端技术统计"></td>
</tr>
</table>

---

## 下载与安装

### Windows 桌面端

1. 打开 [Releases](https://github.com/John-Liu1/guanlan/releases/latest) 下载 `Guanlan-Setup.exe`（约 141 MB）
2. 双击运行安装向导 → 选择安装目录（默认 `%LOCALAPPDATA%\Programs\Guanlan`）→ 可选「创建桌面快捷方式」「安装后启动」
3. 安装完成后桌面出现 **观澜** 图标，双击即用
4. 卸载：系统「设置 → 应用 → 观澜 → 卸载」，或运行安装目录下的「卸载观澜.cmd」

> 系统要求：Windows 10/11 x64。若 SmartScreen 提示未知发布者，点「更多信息 → 仍要运行」。
> 安装目录里的 `观澜.exe` 是启动器，`GuanlanCore.exe` 是主程序，请勿单独重命名/移动。

### Android 手机端

1. 打开 [Releases](https://github.com/John-Liu1/guanlan/releases/latest) 下载 `Guanlan-Android.apk`（约 118 MB）
2. 手机浏览器下载后点击安装；如提示「禁止安装未知应用」，在系统设置里给浏览器开「安装未知应用」权限
3. 打开 **观澜**，第一次启动会解压内置服务（几秒），随后直接进入首页，无需电脑、无需配置

> 系统要求：Android 11 及以上（arm64 / x86_64）。内置服务默认地址 `http://127.0.0.1:5178`。
> 右上角 ⚙ 打开设置：可改服务器地址（比如指向电脑或公网隧道）、手动检查更新、恢复内置服务。

### 网页端 / 服务器

```bash
# 需要 Node.js 20+（开发时使用 v24）
node server.mjs            # 默认监听 0.0.0.0:5178
PORT=8899 node server.mjs  # 自定义端口
```

启动后浏览器打开 `http://127.0.0.1:5178`。

可选功能（`local.env`）：

```ini
# 设为 1 时开启公网隧道（ssh localhost.run），/api/tunnel 返回公网地址，页面顶栏显示“公网”链接
GUANLAN_TUNNEL=1
```

---

## 使用说明

| 操作 | 说明 |
| --- | --- |
| 顶部 篮球 / 足球 / NFL | 切换运动大类 |
| 分类标签（NBA、CBA、英超、NFL 各联赛…） | 切换联赛与数据榜 |
| 日期条左右箭头 | 上一周 / 下一周 |
| 月份按钮 | 打开月历，点击日期跳转，`TODAY` 回今天 |
| 隐藏比分 | 隐藏/显示所有比分（防剧透） |
| ▶ 观看 | 仅**直播中**的比赛可点，打开播放器并自动选线 |
| 技术统计 | 打开比赛统计面板（直播中可随时切回「直播」页签） |
| 线路标签 | 切换线路；标签显示 来源·名称、清晰度、延迟(ms) |
| 回到直播 | 落后较多时出现，一键追到最新 |
| 重新获取线路 | 重新探测所有线路 |
| 录屏 / 全屏 | 录屏保存到相册/视频目录；全屏手机自动横屏 |
| ⚙（手机端） | 设置：服务器地址、检查更新、恢复内置服务 |
| 书签图标（我的预约） | 只看已预约的比赛，右上角角标显示预约场次；未预约时点卡片上的「预约」添加 |
| ⟳（右上角） | 刷新赛程 |

---

## 直播源与数据来源

观澜本身不生产任何视频流，也不做登录验证，所有直播流与数据都来自公开第三方接口，应用只负责**聚合、探测与转发**。主要来源：

| 类型 | 说明 |
| --- | --- |
| 咪咕 / 腾讯体育 | 官方直播流（部分线路需要登录态；`local.env` 里配置 `MIGU_USER_ID` / `MIGU_TOKEN` 后启用） |
| 88 看球 | 第三方直播站，解析其线路并探测清晰度 |
| IPTV 公开频道 | iptv-org 公开列表中的体育频道（ESPN、beIN Sports、CBS/NBC 等），按赛事筛选；**NFL 按本场转播台匹配**（CBS→CBS/NFL 转播、FOX→Fox 台、NBC→NBC 台、ESPN→ESPN、ABC→ABC、Sky Sports NFL），不再把无关体育频道当 NFL 线路 |
| Twitch | 搜索正在播该赛事的主播直播（需本机代理） |
| 抖音直播 | 赛事官方直播间（NFL 超级碗）；仅在房间**正在直播且标题与对阵双方匹配**时出现，停播或播别的比赛不会挂线 |
| embedme | 部分赛事的嵌入直播源 |

- 每场比赛的线路数量与质量随来源可用性变化，**不可用/没线路是正常现象**（尤其是冷门赛事、已结束比赛）
- 线路可用性由服务端实时探测（HEAD/分段检测），结果缓存 30 秒
- 遇到能播但卡顿时，换一条线路或点「重新获取线路」；播放器自带卡顿保护：3.5 秒无画面→自动降低缓冲档/跳直播沿，8.5 秒仍无画面→自动换下一条线路，60 秒内累计 3 次长卡顿也会自动换线

数据接口（均可在 `/api/...` 下看到）：

- 比分/赛程：ESPN scoreboard & summary
- 技术统计：ESPN boxscore / titan007（CBA）、腾讯体育（CBA）
- 排名/数据榜：ESPN standings / leaders / season leaders
- 对阵图：ESPN 季后赛首轮比分 + 自建淘汰赛推演

---

## 自动更新

- 更新信息来自仓库 Release 里的 `latest.json`，并发布在 [Releases](https://github.com/John-Liu1/guanlan/releases/latest) 中
- 桌面端：发现新版本 → 弹窗确认 → 下载到临时目录（带进度）→ 校验 SHA-256 → 替换文件并重启
- Android：发现新版本 → 弹窗确认 → 系统下载管理器下载 APK（列出下载进度）→ 自动打开安装器
- 下载源按顺序尝试：`gh-proxy.com` 镜像 → GitHub 直连 → `ghfast.top` → GitHub API 资产接口；单个线路失败自动换下一个
- 自动检查每 1 小时最多一次；也可在设置里手动检查

---

## 常见问题

**Q：为什么「观看」按钮是灰的？**
A：只有正在直播（未结束且已开赛）的比赛才有直播流，未开赛/已结束的比赛按钮禁用。技术统计不受影响。因时差，凌晨的比赛在页面上按北京时间显示。

**Q：点开线路全是「不可用」？**
A：该场没有可用的公开直播源，或来源临时维护。稍后再试，或点「重新获取线路」。

**Q：提示更新失败？**
A：多为网络问题（GitHub 连接不稳定）。应用会自动切换镜像重试；也可直接到 Releases 页面手动下载新版覆盖安装。

**Q：手动改了服务器地址，怎么恢复？**
A：手机端点 ⚙ →「恢复内置服务」；桌面端不需要配置，安装即用。

**Q：手机需要连电脑同一个 Wi-Fi 吗？**
A：不需要。手机端内置完整服务，直接用；如果想让手机看电脑上的服务，可在电脑上跑 `node server.mjs` 并用同一网络访问 `http://电脑IP:5178`，或开启 `GUANLAN_TUNNEL=1` 用公网隧道。

**Q：录屏保存在哪？**
A：桌面端在「视频」目录的 `guanlan-recording-*.webm`；Android 保存在相册/ Movies 的 `Guanlan` 文件夹。

**Q：端口 5178 被占用？**
A：设环境变量 `PORT=8899` 后重新启动服务，或关闭占用端口的程序。

---

## 技术架构

```
┌───────────────────── 客户端 ─────────────────────┐
│ Windows：Electron  (main.js 启动内置 node 服务)   │
│ Android： WebView + nodejs-mobile (libnode.so)   │
│ 网页：   任意现代浏览器                           │
└───────────────┬──────────────────────────────────┘
                │ HTTP /api/*
┌───────────────▼──────────────────────────────────┐
│ server.mjs  （纯 Node 内置模块，零 npm 依赖）      │
│  /api/games /api/day /api/calendar /api/streams   │
│  /api/box /api/stats/* /api/player /api/bracket   │
│  /api/hls  /api/tunnel /api/health                │
│  adapter：ESPN · 88kanqiu · 咪咕 · 腾讯 · IPTV     │
│           Twitch · 抖音 · embedme                 │
└──────────────────────────────────────────────────┘
```

- **服务端**：单文件 `server.mjs`（Node 24，ESM，仅用 `node:*` 内置模块）+ `bracket.mjs`（淘汰赛推演）
- **前端**：原生 JS/CSS（无构建步骤）；`public/vendor/hls.min.js` 本地加载
- **主题**：唯一主题钴蓝球场：`tokens.css` 变量 + `design.css` + `cobalt.css` + `motion.css`
- **桌面端**：Electron 43，`desktop/main.js` 负责启动内置服务、窗口、更新与退出
- **Android**：原生 Java WebView 壳，`libnode.so`（nodejs-mobile）跑同一份 `server.mjs`，通过 `http://127.0.0.1:5178` 访问
- **安装器**：`desktop/custom-installer/installer.cs`（C# WinForms 单文件安装向导，自解压 payload、写快捷方式与卸载注册表）

---

## 项目结构

```
nba-live/
├─ server.mjs                 # 服务端主程序（路由、探测、聚合）
├─ bracket.mjs                # 对阵图推演
├─ local.env                  # 可选配置（咪咕登录态、代理、隧道开关）
├─ public/                    # 网页前端（index.html / app.js / *.css / logo / hls）
├─ desktop/                   # Electron 桌面端 + 自定义安装器 + 构建产物
│  ├─ main.js                 #   Electron 主进程
│  ├─ custom-installer/       #   installer.cs 安装向导源码
│  └─ dist/                   #   打包输出（Guanlan-x.y.z-win-x64、installer）
├─ android/                   # Android 壳工程、libnode、构建脚本 build_apk.ps1
├─ release/                   # 发布用 Guanlan-Setup.exe / Guanlan-Android.apk / latest.json
├─ docs/
│  ├─ shots/                  # README 截图
│  └─ CHANGELOG.md            # 完整开发日志
└─ README.md
```

---

## 本地开发与打包

```bash
# 1. 运行服务
node server.mjs                 # http://127.0.0.1:5178

# 2. 桌面端
cd desktop
npm install                     # electron 43 + electron-builder
npm start                       # 开发运行（会启动内置服务）
node node_modules/@electron/asar/bin/asar.js pack _stage resources/app.asar   # 更新 asar
csc /target:winexe /win32icon:build\icon.ico /resource:dist\payload-x.y.z.zip,payload.zip /out:dist\installer\观澜安装程序.exe custom-installer\installer.cs

# 3. Android（需要 JDK 21 + Android SDK build-tools）
pwsh -File android/build_apk.ps1 -Version 1.2.x   # 输出 android/Guanlan-x.y.x.apk
```

主要环境变量：`PORT`（默认 5178）、`GUANLAN_TUNNEL`（1 开公网隧道）、`MIGU_USER_ID` / `MIGU_TOKEN`（咪咕账号，可选）、`GL_PROXY`（本机代理，可选）。

---

## 版本

| 版本 | 内容 |
| --- | --- |
| 1.3.4 / Android 1.4.12 | 转播中心直播卡状态两行排版（修复 LIVE/节次/队名重叠）；内置全网公开直播源发现（7 个公开列表→实测可用频道→按 NBA/足球/NFL 补充候选线路，设置页开关+立即搜源）；后台网络超时不再导致服务退出 |
| 1.3.3 / Android 1.4.11 | 换日期与本场之星提速：完场比赛直接取 ESPN 记分牌 leaders（不再逐场 /api/box）；/api/day 缓存+合并、scoreboard 并行；赛季领先者并行拉取与预热；前端日期内存缓存、本场之星并发 8 |
| 1.3.2 / Android 1.4.10 | 修复手机端日期条点不动（按下不再提前捕获指针，仅横向拖动后才接管手势）；点日期、箭头、整周滑动切换正常 |
| 1.3.1 / Android 1.4.9 | 转播中心篮球/足球/NFL 按运动联动真实数据（足球积分榜+赛前排名、NFL 码数+分区排名、切换时显示载入态）；恢复原「观澜」logo；修复 15 秒轮询重建头图导致闪烁 |
| 1.3.0 / Android 1.4.8 | 电脑端全新「观澜 BROADCAST STUDIO 转播中心」视觉（ON AIR 实时比分条、今日主题头图、比分战报流、今日战报卡片、接下来/得分王/积分榜右栏）；电脑端「我的预约」改为圆形书签图标（带角标）；手机端日期条恢复两侧箭头并修复左右滑动切周/日历换月；Android 同步最新前端 |
| 1.2.9 / Android 1.4.7 | 「我的预约」汇总所有日期/联赛的预约（可取消、点条目跳回对应联赛和日期并高亮），电脑端新增浅蓝胶囊「我的预约 N」；手机端日期条左右滑动切换周；手机端卡片、直播/技术统计、设置、预约面板支持从屏幕边缘向内滑动关闭（只关窗口不退出 App）；手机端长队名两行显示 |
| 1.2.8 / Android 1.4.6 | 删除素雅 / 国风 / 赛博三套主题与右上角主题切换按钮，只保留钴蓝球场；「我的预约」筛选按钮改为浅灰圆形底 + 黑色书签线框图标（选中为钴蓝底白色书签），预约场次以右上角角标显示，手机端与电脑端同步 |
| 1.2.7 / Android 1.4.5 | 手机端日历固定：节点挂到 body 改 fixed 定位，打开期间锁住页面滚动、不再跟随页面滑动（桌面日历不受影响） |
| 1.2.6 / Android 1.4.4 | 修复电脑版日历被卡片遮挡；手机篮球/足球/NFL 页签满宽可横滑并居中；手机联赛条单行横滑自动居中；手机日历紧凑完整+左右滑动换月；钴蓝强制默认（gl-theme-v2）；钴蓝页刷新按钮恢复 |
| 1.2.5 / Android 1.4.3 | 新主题「钴蓝球场」设为默认：钴蓝顶栏、Bebas Neue 刊头、蓝色日期条、橙色观看按钮、浅蓝本场之星侧栏；主题按钮按 钴蓝→素雅→国风→赛博 循环 |
| 1.2.4 / Android 1.4.2 | 去掉「隐藏比分」开关；「⏰ 我的预约」筛选按钮移到原隐藏比分位置（日期条右侧），不再单独占一行 |
| 1.2.3 / Android 1.4.1 | 去掉顶部搜索框与搜索逻辑，只保留「⏰ 我的预约」筛选 |
| 1.2.2 / Android 1.4.0 | 收藏改为「预约」：未开赛比赛按钮变「预约 / 已预约」，开赛时提醒（应用内 + 系统通知，安卓原生闹钟通知后台也提醒），开赛后按钮自动变回「观看」；顶部筛选改为「⏰ 我的预约 N」 |
| 1.2.1 / Android 1.3.1 | 安卓 1.3.1：前台保活服务（播放/录屏常驻通知）、画中画（按 Home 自动小窗 + 设置内按钮）、原生诊断信息；桌面 1.2.1：修复开机自启开关动作名；工程化：scripts/check.mjs 静态检查、Android 构建脚本自动递增版本号 |
| 1.2.0 / Android 1.3.0 | 搜索/收藏/开赛提醒、线路详情与学习排序、设置与诊断、桌面托盘/窗口记忆/开机自启、HLS 磁盘缓存与安全加固 |
| 1.1.11 / Android 1.2.17 | 电脑版图标修复；安卓拦截视频原生全屏（会盖住录屏/⛶ 按钮）→ 自动切页面内全屏横屏，录屏与退出全屏按钮保留，返回键可退回竖屏；隐藏原生全屏键 |
| 1.1.10 / Android 1.2.15 | 电脑版应用内更新修复：下载改走 Node 直连 + 系统代理双通道，新增 gh-proxy.org / hk.gh-proxy.com 镜像，失败自动换线路并记录响应摘要 |
| 1.1.9 / Android 1.2.15 | 直播首帧提速（可用线路先开播、其余后台补全）；上次成功线路优先 + 失败冷却；带宽选画质 / 缓冲低水位自动降档；开赛时间兜底状态；Chrome 自检拉起、统计磁盘缓存；安卓返回键关弹层；桌面快捷方式自修正、稍后不再提示同版本 |
| 1.1.8 / Android 1.2.14 | 修复抖音 NFL 直播源：官方号 @NFL超级碗 开播时正确出线（页面 roomInfo 有两处，之前读到空占位）；标题含 NFL/超级碗/橄榄球 即认定本场 |
| 1.1.7 / Android 1.2.13 | 直播卡顿优化：缓冲上调、HLS 重试收紧、卡顿 3.5s 跳直播沿 / 8.5s 换线 / 60s 内 3 次长卡顿自动换线；NFL 线路改为按 ESPN 转播台匹配，不再放无关 IPTV 频道；抖音仅直播中且标题匹配才出线 |
| 1.1.6 / Android 1.2.12 | 手机日历弹窗改为贴合月份按钮（不随页面滚动）并缩小；更新下载多线路与超时 |
| 1.1.5 / Android 1.2.11 | 修复桌面更新 HTTP 400（镜像优先 + 超时 + 校验）；手机更新节流优化 |
| 1.1.4 / Android 1.2.10 | 修复 12:00 后赛程显示「这一天没有赛程」；手机启动提速（首次 6 秒 → 600ms） |
| 1.1.3 / Android 1.2.9 | 应用内自动更新（Releases + latest.json）；Android 增加「检查更新」按钮 |
| 1.1.2 / Android 1.2.6 | 手机端日历可关闭/可滚动；全屏自动横屏；安装向导支持自选目录 |
| 1.1.0 / Android 1.2.0 | 内置服务上线：手机/桌面均不依赖电脑；多线路（IPTV、Twitch、抖音等） |
| 1.0.x | 实时比分、赛程、日历、技术统计、三主题、观澜品牌 |

更详细的开发记录见 [docs/CHANGELOG.md](docs/CHANGELOG.md)。

---

## 说明

- 直播流与数据均来自公开第三方来源，版权归原版权方所有，应用只做聚合、探测与转发。
- 第三方接口可能随时变更或失效，如遇接口失效欢迎 issue 反馈。
