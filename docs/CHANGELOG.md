# 观澜 GUANLAN · 更新日志 / CHANGELOG

> 观天下赛事，览竞技风云。当前版本：桌面 1.3.9 / Android 1.4.18。发布页：https://github.com/John-Liu1/guanlan/releases


## Android 1.4.18（2027-01-02）

- 手机日历改回白底：cobalt.css 末尾新增 @media (max-width:720px) 覆盖，仅手机端 #m-cal-pop 容器改回 #fff、深色文字、浅色边框/阴影，桌面保持不变；CDP 390×844 实测背景 rgb(255,255,255)、无背景图、文字 rgb(11,27,62)，截图 shots/m_calendar_white_1418.png。
- 移除投屏：删除 public/index.html 的 #cast-btn、app.js 的 __glCastResult 与 cast-btn 绑定、MainActivity 的 Bridge.castStart/pushCast/castResult、CastHelper.java；Manifest 去掉 ACCESS_WIFI_STATE/CHANGE_WIFI_MULTICAST_STATE/NEARBY_WIFI_DEVICES；bridge.cpp 的 GL_BIND 改回 127.0.0.1 并重编 nodebridge.so（50448 B，无 0.0.0.0 字符串）。
- 修复画中画点了没反应：根因是 Manifest 把 android:supportsPictureInPicture="true" 写在 <application> 上而未写在 <activity android:name=".MainActivity"> 上，系统不把 MainActivity 视为支持 PiP，enterPipNow 抛异常被吞；现移到 MainActivity 活动声明（aapt2 xmltree 验证 supportsPictureInPicture=true 在 MainActivity 下），enterPipNow 检查系统 FEATURE_PICTURE_IN_PICTURE，失败时回调 window.__glPipFail 弹出提示；录屏中点击给出「录屏中不能进入画中画」提示。
- 构建：Android 1.4.18（versionCode 41，versionName 1.4.18，138,687,880 B，sha256 23020356e96026cdad25ad466d03022e4d0d25076bc1a8e7f7800e164ce522ad，v3 签名通过）；权限仅 INTERNET/ACCESS_NETWORK_STATE/REQUEST_INSTALL_PACKAGES/FOREGROUND_SERVICE/FOREGROUND_SERVICE_MEDIA_PLAYBACK/POST_NOTIFICATIONS/SCHEDULE_EXACT_ALARM；dex 无 CastHelper/castStart，assets/public/app.js 含 __glPipFail 且无 castStart/cast-btn，assets/public/cobalt.css 含手机白底覆盖；桌面 1.3.9 不变。

## 1.3.9 / Android 1.4.17（2027-01-02）

- 预约提醒（public/app.js）：checkReminders 改为 async，轮询所有预约对应的 /api/day（remindDayCache 20s 缓存），仅 gameStateOf(g)==="in" 时按 GL.reminded 提醒一次；不再因 in/post/过期自动删除 GL.reserves，仅 post 时取消安卓本地提醒；CDP 验证提醒一次 + 预约保留 + post 仍保留。
- Android 画中画：.v-tools 新增 #pip-btn（仅 GuanlanNative.enterPip 存在时显示），点击先退页面内全屏再调原生 enterPip；MainActivity 在 setPlaying/setRecording 时 setAutoEnterEnabled(isPlaying && !isRecording)，onPictureInPictureModeChanged 通知页面 __glPipMode 切换 html.pip-mode（只留视频铺满）；onPause/onResume 在播放/录屏/画中画期间不暂停 WebView；foreground 播放通知保活保留。CDP（390×844 + 桥桩）验证按钮可见、pip-mode 铺满且隐藏工具栏、点击触发 enterPip。
- Android 投屏：CastHelper.java 新增 SSDP 发现 MediaRenderer + AVTransport SetAVTransportURI/Play；Bridge.castStart(path,title) 搜索同 Wi-Fi 设备，多设备弹窗选择；媒体地址为 http://<手机IP>:5178/api/hls?u=...；bridge.cpp 设置 GL_BIND=0.0.0.0 后重编 nodebridge.so；Manifest 加 ACCESS_WIFI_STATE/CHANGE_WIFI_MULTICAST_STATE。
- IPTV 淘汰与自愈（server.mjs）：iptvStats 记录频道 ok/fail/streak，连续失败 ≥2 或成功率 <35% 进入 30 分钟隔离，iptvChannelSources 跳过隔离频道；每 20 分钟 maintainIptv 全量探活，成功自动解封；频道列表超 2h 强制重抓；可用率 <35% 触发 discovery.refreshIfStale 补位。/api/iptv 暴露 quarantine/maintain；以 GL_IPTV_MAINTAIN_MS=60000 实测两轮后 10/20 频道隔离、日志 maintain 10/20 quarantined=10。
- 线路质量自学习（lib/lines.mjs + server.mjs）：新增 lineFeatureOf（via|hostname 跨场键）、recordProbe、__global 全局档案（500 次减半）、lineRate 贝叶斯（全局先验 + 单场平滑）；probeAndOrder 每次实测及发现源 probed 候选都计入，排序 learnScore=成功率*1.2 + 画质分/2e7 + 来源rank*0.03 - 耗时*0.08 + tier*0.005；单测 8 次成功后线路线路 rate 0.944、失败线 0.056，跨场先验 0.833/0.167；/api/streams 实测 6 条发现源写入统计。
- 安装器清理：installer.cs 新增 CleanOldInstall，在解压前删除 resources\server\public 与 resources\server\lib 整目录及 server 目录 *.bak/*.old/*.tmp，保留 GuanlanData 与 cache；静默安装 _t139 实测旧 old-ink.css/old-cyber.mjs/server.mjs.bak 被清、keep.txt 与 cache 保留、INSTALL_OK 134 文件。
- 代码签名：使用自签名代码签名证书 CN=Guanlan（RSA3072/SHA256，5 年，thumbprint BCA2A9FE…2EE2，私钥签名用 PFX 存 signing/，公钥证书 signing/guanlan-codesign.cer 随安装目录附带）由 signtool 对 GuanlanCore.exe、观澜.exe、观澜安装程序.exe 做 Authenticode 签名（Get-AuthenticodeSignature 均显示签名者 CN=Guanlan，链因自签名未受信任显示 UnknownError，需信任 .cer 后变 Valid）；Android APK 继续使用 guanlan.jks v3 签名。
- 构建：桌面 1.3.9 安装程序 163,704,128 B（sha256 b52afcc9406c40af8d0106775a471430856adac380e42fbf2b21a5df40d9d431，payload-1.3.9.zip 163546868 B）；Android 1.4.17（versionCode 40，versionName 1.4.17，Manifest 增加 NEARBY_WIFI_DEVICES（neverForLocation）保障 Android 13+ SSDP 组播权限，138,691,976 B，sha256 9028951e5a23d6471a78e34b5e3841fbeee3c095a1d92268eacc668c4c9c6f22，v3 签名通过；APP_VER 16，assets 含 __glPipMode/__glCastResult/CastHelper/nodebridge GL_BIND）；scripts/check.mjs ALL CHECKS PASSED
## 1.3.8 / Android 1.4.16（2027-01-02）

- 根因：positionCalPop 打开后缓存位置（calState.pos && !recalc 直接返回），页面滚动时浮层停在原视口坐标，用户滚动后日期条与比赛列表移到日历上方，看起来「日历掉到了战报下面」；日历本身背景 rgb(14,26,46) 不透明
- 修复 public/app.js：去掉位置缓存，每次调用都按 #m-month-btn 的 getBoundingClientRect() 重算；新增 rAF 节流的 window scroll 监听实时调用 positionCalPop；按钮滚出视口（bottom<0 或 top>vh）时 calOpen(false) 自动收起；top 始终为按钮 bottom+8，超出底部视口改 maxHeight+内部滚动，仍不翻面
- 验证：node --check；CDP 1440×1000 滚动 +120：btnBottom 338→popTop 346 gap 8；滚 −80：btnBottom 418→popTop 426 gap 8；按钮滚出视口自动 hidden；390×844 滚动 +160：btnBottom 110→popTop 118 gap 8；scripts/check.mjs 新增滚动跟随断言 ALL CHECKS PASSED
- 构建：桌面 1.3.8 安装包 163693056 B（sha256 2047e4afa60d193807f58543304287dfb90df677bc89d616c123a2f5238dc0a8，payload-1.3.8.zip 163538291 B，静默安装 _t138 INSTALL_OK 132 文件，安装目录 app.js 含滚动跟随代码）；Android 1.4.16（versionCode 39，138683784 B，sha256 4ca3d836acea8e61ecf16c38e28ed3f619b755dcedd4cd8111e7aead7e2513e6，v3 签名通过，APK assets/public/app.js 含 calScrollRaf/同步跟随月份按钮）
## 1.3.7 / Android 1.4.15（2027-01-02）

- 转播中心实时化：studio.js 新增 bestBasketLeaderFromGames / sameHeroStar / paintHeroStar / refreshHeroLive；renderStudio 签名加入各场 leaders.points；同签名轮询也会刷新头部读数与「今晚最高分」球员卡；loadHeroStar 在比分/leader 变化时重新取数（同分时也更新 name/value）
- 修复 heroStarHtml 无头像时 return 空串导致整张英雄卡消失的问题，改为无头像兜底卡；篮球直接采用各场 leaders 最高分，无需等待 box 慢请求
- 日历弹层：positionCalPop 去掉上翻逻辑，始终 top = 按钮 bottom + 8；超出视口时内部滚动，仍 fixed 挂 body、滚动页面不移动；缓存位置翻月不跳
- 验证：node --check 通过；CDP 模拟比分与 leaders 变化 400ms 内读数/球员卡更新（无头像 TEST STAR、同分 88 分换人）；桌面 1440×900 日历 btnBottom 605→popTop 613；手机 390×844 btnBottom 90→popTop 98，滚动后 top 不变；scripts/check.mjs 新增 3 条断言全部 PASSED
- 构建：桌面 1.3.7 安装包 163692544 B（sha256 6b063b2e09f392daaac96a8e7a4c6397f22d74e24bcfea16aa2dc4397ae26e9e，payload-1.3.7.zip 163538063 B，静默安装 _t137 INSTALL_OK 132 文件，APP_VERSION=1.3.7）；Android 1.4.15（versionCode 38，138683784 B，sha256 b434ab777295b8e0780eb00b89f5ea3c83af9fed437b9a11bb822d46748cb125，v3 签名通过，APK assets 含最新 studio.js/app.js/version.mjs）
## 1.3.6 / Android 1.4.14（2027-01-02）

- 日历固定方式调整（用户要求：日历点开后固定在原地，但页面可以自由滑动）：calMountForViewport 不再切换 html/body 的 cal-lock（滚动锁移除），日历本身仍 fixed 挂在 body 顶层
- positionCalPop 新增坐标锚定：打开时按真实网格高度定位一次并记录 calState.pos；renderCalendar 在翻月/异步加载完成后的重绘沿用同一 left/top/width，不再重新按按钮位置计算导致页面滚动后日历跳位；窗口 resize 才重算（positionCalPop(true)）
- 定位时序修正：calOpen 先同步渲染月份网格（loadCalendar → renderCalendar）再定位，避免打开瞬间弹层无内容量到空高度、按钮贴近视口底部时被压成 160px 窄条
- CDP 实测（1440×900 / 390×844）：打开后 page wheel 与手机触摸上滑均使 scrollY 0→325/400/640，同时弹层 top/left 保持不变（桌面 top235 h558、手机 top278 h377），&lt;html&gt;/&lt;body&gt; 无 cal-lock，overflow visible；翻月后位置不变（高度随月份 490/336 变化）；node --check 通过
- 构建：桌面 1.3.6 安装包 163691520 B（sha256 bc8d0efc781748c5735805a2d922ae706238ec6fea0e130c3c7e89984e3433dc，payload-1.3.6.zip 163537205 B，静默安装 _t136 INSTALL_OK 132 文件，APP_VERSION=1.3.6）；Android 1.4.14（versionCode 37，138679688 B，sha256 6453ad839d9a4cc7b0254a2977f69c973e18584da76e5293820944960bc7490a，v3 签名通过，APK assets 含最新 app.js 与 version.mjs）
## 1.3.5 / Android 1.4.13（2027-01-02）

- 日历弹层可读性修复：根因是桌面 .s-deck 的 transform 动画形成层叠上下文，日历（z-index 400）被后绘制的半透明比赛列表叠住；改为所有宽度都 append 到 document.body、position:fixed、z-index:600、纯色 #0E1A2E 不透明背景、去掉 backdrop-filter，并在 positionCalPop 里按月份按钮位置夹紧到视口内（放不下时上翻或内部滚动）；实测 1440×1000 深色不透明、中心命中 BUTTON.mc-cell、390×844 移动端 rect [10,278,340,377] 正常
- 移除转播中心右栏「接下来 UP NEXT」：public/studio.js renderRail 去掉 railUpPanel(games) 调用（保留 .st-up 样式给预约面板复用）；桌面实测 #studio-rail 无 .st-up-list 与「接下来」文案
- README 更新：简介/功能新增电脑端「观澜 · 转播中心 BROADCAST STUDIO」、我的预约、全网发现源；截图全部换新（docs/shots/studio-home.jpg、studio-calendar.jpg、studio-stats.jpg、studio-player.jpg、mobile-home.jpg、mobile-calendar.jpg、mobile-stats.jpg），旧图从仓库删除；安装包大小与 Android 架构说明同步
- 验证：node --check public/app.js / studio.js 通过；CDP 1440×900 截取转播中心首页/日历/技术统计/播放器（88看球 · 线路Q1 1080p 正在播放 NBA 火箭 vs 独行侠）与 390×844 手机端首页/日历/技术统计；node scripts/check.mjs ALL CHECKS PASSED
- 构建：桌面 1.3.5 安装包 163691520 B（sha256 5ea629bddebedee08cb66f3593f61221ba03f09f222e50125be3b9c7ef647504，payload-1.3.5.zip 163536841 B，静默安装 _t135 INSTALL_OK 132 文件，lib/version.mjs APP_VERSION=1.3.5）；Android 1.4.13（versionCode 36，138679688 B，sha256 24a7b44517561030475ce46336f65502245b5a3d42b370959a169b2c7c3ab9d6，v3 签名通过，APK assets 含 app.js/studio.js/cobalt.css 最新版）
## 1.3.4 / Android 1.4.12（2027-01-02）

- 转播中心直播卡状态两行排版：public/studio.js 把状态拆为徽标（LIVE / FULL TIME / FINAL / TIP-OFF / KICK-OFF）与副行（直播中节次时钟 / 终场 / 非当天月日），public/studio.css 新增 .st-g-sub 与 18px 胶囊样式，时间列宽调为 72/66/62/58px；实测直播卡 LIVE 与「第4节 5:16」上下两行、队名从 x=150 起不再重叠
- 新增 lib/discover.mjs（createDiscovery）：抓取 7 个公开 IPTV 列表（iptv-org sports/cn/zho、jsDelivr us/uk、fanmingming ipv6、vbskycn iptv4），parseM3u 取最后一逗号后的频道名，discoverTags 只用频道名分类（排除高尔夫/掷沙包/钓鱼等冷门项目），合并同名 URL 后按优先级取最多 110 个频道 × 3 地址，并发 12 做 probe + iptvSpeedCheck，按画质/码率/耗时打分落盘 cache/discovered.json
- server.mjs：resolveGame 在官方/88看球/IPTV 之外接入 discovery.sourcesFor(meta,{limit:6})（NFL 按转播商匹配，NBA/足球按频道名相关度优选），新增 GET/POST /api/discover；lib/settings.mjs 增 discover:true；lib/ext-routes.mjs /api/settings 与 /api/diag 接入；监听后 12s 检查过期候选池并每小时检查；进程级记录 unhandledRejection/uncaughtException 不再因后台网络超时退出
- 前端：public/index.html 设置弹层新增「自动发现全网直播源（公开 IPTV 列表）」#set-discover、#btn-discover-refresh「立即搜源」、#set-discover-status；public/app.js 新增 refreshDiscoverStatus 轮询、保存时提交 discover、诊断显示发现源状态
- 验证：本机 POST /api/discover {action:"refresh",maxChannels:110} 67.7s 完成 → 7 列表 6 成功，found 260，tested 110（112 地址），可用 40 个（噪声频道 0）；/api/streams?id=tc-100000-10022600486&force=1 返回 6 条发现源候选全部 ok（beIN SPORTS XTRA 1080p 12395kbps 765ms、beIN SPORTS XTRA en Espanol 1080p、ESPNU HD 1080p、ESPN HD 1080p、ESPN 2 HD 1080p、ESPN 720p）；设置 discover 关/开接口与状态同步正确；node scripts/check.mjs ALL CHECKS PASSED
- 构建：桌面 1.3.4 安装包 163691008 B（sha256 b441497d04174a6f5ad7dc3ba0d59420cd4f0858bab04310c0d8b80a793152ef，payload-1.3.4.zip 163536437 B，lib/version.mjs APP_VERSION=1.3.4，静默安装 _t134 INSTALL_OK 132 文件）；Android 1.4.12（versionCode 35，138679688 B，sha256 bdd24518bdba9743e370121a2c6061434a651ab44d75525a470197e4012d9a87，v3 签名通过；APK assets/lib/discover.mjs 含 let out 与 lastIndexOf 修正）
## 1.3.3 / Android 1.4.11（2027-01-02）

- 提速「换日期数据更新慢 / 本场之星加载中…」：ESPN NBA scoreboard 每个 competitor 自带 leaders（points/rebounds/assists/rating），server.mjs espnScoreboard 新增 compactLeaders 提取（name/short/headshot/jersey/pos/display/value；headshot 兼容字符串 URL），buildDay 的 NBA 历史与窗口内场次直接带 leaders 字段
- public/app.js loadLeaders：非赛前 NBA 若有 g.leaders 立即用 scoreboard 本场领先者生成「本场之星」卡（得分/篮板/助攻），不再对每场 fetch /api/box；只对无 leaders 的赛事（英超/足球、CBA 等）保留原 box 路径；fillLeaders 并发 worker 4→8
- public/studio.js loadHeroStar：NBA 有 leaders 时直接从各场 points 最高者选头图球星（paintStar 同步更新头像/球衣/得分读数/球队与队友数据），不看 /api/box 脸色
- server.mjs：/api/day 增加 dayCache/dayInflight（历史 600s、今天 8s、未来 60s，并发合并）；buildDay NBA 的 [-1,0,1] scoreboard 改 Promise.all；/api/box 对 nba-<id> 直取 event id（跳过三天扫描）并去掉冗余 espnEventMeta 预请求；espnBox 缓存按状态 post 30 分钟 / in 3 秒；teamSeasonLeader 的 athlete 与 statistics 改 Promise.all；新增 prewarmNbaTeamLeaders（启动 700ms 后先热当天出战球队并发 10，1.8s 后其余球队后台并发 4）；reqText 统一 fetch（无缓存 getJson 并发去重）
- public/app.js：dayMem 内存缓存（已看日期切回立即渲染旧数据并后台静默刷新，最多 60 条）；无缓存时显示 4 个骨架并通知 studioPending
- 验证（dev server 本地 CDP 1440×900）：首次 2027-01-02 待开赛 6 场 firstRows/allStars 2876ms（改前 6860ms）；切 2026-12-26 rows/allStars 1033ms（改前 5331ms），无 /api/box 请求，stars 显示真实球员（Victor Wembanyama 马刺 #1 F 41分 13板 9助 等）；连续切 2027-01-03（pre 10 场）482/569ms、2026-12-27（post 8 场）497/497ms、2027-01-04（pre）89/89ms、2026-12-24（post 15 场）1681/1681ms、回切 12-26 93/93ms；/api/day?key=nba&date=2026-12-26 5 场全部带 leaders；`node scripts/check.mjs` ALL CHECKS PASSED
- 构建：桌面 1.3.3 安装包 163681280 B（sha256 160afbe06150d99e0e7cd713aac392fed965ca70ab7688b2bda220fa586c26fa，payload-1.3.3.zip 163526972 B，asar 167126 B，服务端 lib/version.mjs=1.3.3，静默安装 _t133 INSTALL_OK 131 文件）；Android 1.4.11（versionCode 34，138667331 B，sha256 cdfe459080da4f1283791d493a22b5fd0dd060af60b0435d84843bb9c84f577d，v3 签名通过；APK assets/public/studio.js 含 const paintStar / g.leaders）
## 1.3.2 / Android 1.4.10（2027-01-02）

- 修复手机端日期条（周日期条）点不动：initDateSwipe 在 pointerdown 时调用 wrap.setPointerCapture，导致随后的 pointerup/click 被重定向到外层 .m-week-wrap，按钮自身的 click 不触发；改为按下只记录起点，只有 pointermove 横向位移 >7px 且明显横向时才 setPointerCapture 并 preventDefault，pointerup/pointercancel 监听移到 window
- 效果：点任意日期、两侧 ‹ › 箭头、整周左右滑动切换上一周/下一周、日历弹层换月全部可用；滑动时不会误选日期
- CDP 手机 390×844 触摸测试（Input.dispatchTouchEvent）：点 2026-12-27 → state.date=2026-12-27 且 active 同步；点下一周箭头 → 2027-01-03（周 01-03~01-09）；点 2027-01-04 → 选中；左滑 → 2027-01-11；右滑 → 2027-01-04；pageErrors 0
- 构建：桌面 1.3.2 安装包 163678720 B（sha256 4db88092a795b6ea0e5adc2367d6ad47dfc134c64f93ce2bd9c4dee07ccb9630，payload-1.3.2.zip 163524025 B）；Android 1.4.10（versionCode 33，138663235 B，sha256 31725ab07eb1d90bd13944ef94af527020a2ab74524870376feb1af669f4eef6，APP_VER 15）；静默安装 _t132 INSTALL_OK（131 文件，含修复版 app.js）
## 1.3.1 / Android 1.4.9（2027-01-01）

- 转播中心（桌面 ≥721px）按运动项目/联赛联动：basket 使用「最高个人得分/最大分差/单场最高总分」与 NBA/CBA 场均得分榜+积分榜；soccer 使用「最多进球/单场最高总进球」、联赛积分榜与主客队赛前排名；NFL 使用「最高个人码数（码）/最大分差/单场最高总分」与 AFC/NFC 分区排名；首屏标题、标签、状态文案、统计口径随运动切换
- 切换运动/联赛时立即进入「正在载入 X 赛程…」占位并清空上一项的头图/右栏/战报/卡片，异步请求返回后校验当前联赛 key 才应用，修复选足球仍显示 NBA、选 NFL 显示英超残留的问题
- 品牌区 .brand-logo 恢复显示原「观澜」logo（38×38），移除 ::before 的蓝色六边形「观」字标
- 新增 renderSig：15 秒轮询数据未变化时不重绘转播中心 DOM，修复头图动画反复重播导致的闪烁；切换联赛/预约变化/数据变化才重绘
- 足球/NFL 头图数据：完场取 /api/box 的 stars（进球/助攻、码数/达阵），未开赛取 /api/soccer/standings 或 /api/nfl/standings 的榜首展示「联赛榜首/分区榜首」
- CDP 验证（1440×900）：NBA 头图 Donovan Mitchell 42 分、场均得分+积分榜；切英超约 3s 完成，头图「今日 7 场待开赛」，卡片「英超 · 赛前 Everton 第14名 · Leeds United 第5名」，右栏联赛积分榜 Arsenal 41 分 + 我的预约 3 场；切西甲显示 Barcelona 51 分；切 NFL 头图「今夜 1 场战罢」、最高个人码数 410 码、Joe Burrow 本场之星、右栏 AFC/NFC 分区排名 + 我的预约，卡片 Joe Burrow 410码 4TD；16 秒后头图 DOM 节点与文本保持不变（不重播），pageErrors 0；scripts/check.mjs ALL CHECKS PASSED
- 构建：桌面 1.3.1 安装包 163678208 B（sha256 51fd18e44006acfb6ff5d27d83af7f025ebacbb3c7c6c7d1308127b8464114f9，payload-1.3.1.zip 163523854 B）；Android 1.4.9（versionCode 32，138663235 B，sha256 723464118978a078352ec281e9e5ccb8b8ecd67859064bec182d3f34171bc7b0）；静默安装 _t131 INSTALL_OK（131 文件，含 studio.js 新逻辑）
## 1.3.0 / Android 1.4.8（2027-01-01）

- 电脑端（≥721px）接入「观澜 BROADCAST STUDIO 转播中心」：public/studio.css + public/studio.js + public/studio-players/ 20 位球星头像 + public/fonts/NotoSansSC.ttf；index.html 条件加载 studio.css 并引入 studio.js；app.js 保留既有 DOM 作为逻辑数据源，studio 层只读渲染/代理操作（不重复请求业务源）
- 顶部状态栏：ON AIR 呼吸点 + 实时北京时间时钟 + 横向滚动的实时/当日比分条；今日主题头图按联赛与状态生成主题色与标题，赛后展示完场数/最高个人得分/最大分差/单场最高总分，赛季得分王/ MVP 头像与数据卡，待开赛展示倒计时与预约引导；SCORE FEED 比分战报流自动滚动；今日战报卡片列出全部比赛并保留预约/观看/技术统计按钮；右栏为接下来可预约比赛、场均得分榜、东西部积分榜
- 电脑端「我的预约」按钮改为 40×40 圆形书签图标（与手机端同款），角标数字显示预约场次；点击打开跨日期汇总面板（所有日期、所有联赛的预约按开赛时间排序，可取消，点条目跳回对应联赛与日期并高亮）
- 手机端日期条修复：恢复两侧 ‹ › 箭头（cobalt.css .m-arrow 从 display:none 改为可见按钮样式），重写 initDateSwipe（Pointer Events 优先 + touch 兜底，setPointerCapture、左滑下一周/右滑上一周、日历弹层左右滑换月，箭头与滑动状态同步）
- CDP 验证：1440×900 转播中心主题 cobalt 加载无报错，顶部状态栏/头图/SCORE FEED/今日战报 9 场/右栏三块（接下来 6 场、场均得分 5 人、积分榜 8 队）正常，预约按钮 40×40 圆形，点击预约加入/取消与跨日期面板 4 条联动正常，技术统计弹层可打开；1024×768 布局两栏协调；390×844 手机端原生卡片 9 张、圆形书签 36×36、日期条左右滑动在 2027-01-01 与 2027-01-08 之间切换正常、日历弹层左右滑换月正常
- 构建：桌面 1.3.0 安装包 163,675,648 B（sha256 aa23737dfea2f42b24c544d5f04214908ffec4520dfe152eb206507c4d5f74b5，payload-1.3.0.zip 163,520,926 B）；Android 1.4.8（versionCode 31，138,663,235 B，sha256 12b8ddebd10fecd3e63b9dc7c43b1617c83757bfa2aa33588b841ceb7fe4ae0e，APP_VER 13）；静默安装 _t130 INSTALL_OK（131 文件，含 studio.js/studio.css/studio-players 20 张/NotoSansSC.ttf，app.asar 版本 1.3.0）；APK 69 项含 studio 资源；scripts/check.mjs ALL CHECKS PASSED
## 1.2.9 / Android 1.4.7（2027-01-01）

- 我的预约面板（#resv-layer / #resv-panel）：右上角「我的预约」打开，汇总 localStorage gl-reserves 中所有日期、所有联赛的预约，按开赛时间升序（无时间置后）；每条显示日期/星期/时间、联赛标签、对阵、取消预约按钮；点击条目按记录的 league（旧记录按 id 推断）跳到对应 tab / 联赛 / 日期并高亮该场（.g-card.focus-flash 1.6s）；取消后角标与「我的预约 N」同步更新；空态给出引导
- 电脑端：日期条右侧 #btn-fav-only 改为浅蓝胶囊按钮（h 38px、r 12px、#F3F7FF 底 / #1548D4 字、书签 SVG + 「我的预约」+ 深蓝数字徽标，0 也显示）；手机端保留 36×36 圆形书签按钮（#EEF1F5 底 / 黑色图标），有预约时右上角显示角标（.has）
- 手机端日期条 initDateSwipe：在 #date-bar 上左滑（dx<0）→ 下一周（selectDate(+7)），右滑 → 上一周（selectDate(-7)）；阈值 |dx|≥40 且 |dx|>|dy|*1.4、dt<900ms；与 ‹ › 按钮 disabled 状态同步；捕获 click 阻止滑动后误选日期；touch-action:pan-y + touchmove preventDefault 防止被浏览器当成返回手势
- 手机端侧滑关闭浮层 initEdgeSwipe：从屏幕左右边缘 34px 内向内滑，跟手 translate3d 移动 .player-box / #pc-body / .settings-box / #resv-panel，半透明遮罩跟随；松手位移 ≥ min(96px, vw*26%) 或速度 >0.45 则关闭对应浮层（closePlayer / closePlayerCard / closeSettings / closeResvPanel），否则回弹；全屏播放时禁用；优先顺序 resv-layer → settings → player-card → player；__glBack 与 Escape 同样优先关闭设置/预约面板；不退出 App
- CDP 验证（_t_resv.mjs，1440×900 与 390×844 touch 模拟）：桌面按钮「我的预约 3」131×38 圆角 12px；面板 580×372 居中 3 条跨日期（英超/NFL/西甲）按时间排序；点第一条跳到足球-英超-2027-01-02 并高亮；取消后剩 2 条且角标=2；手机按钮 36×36 白底圆角 50%；日期条左滑 01-01→01-08、右滑回 01-01；面板底部抽屉 rect [0,467,390,377] 贴底、3 条队名完整两行换行；左缘右滑关闭预约/卡片，右缘左滑关闭设置，直播层侧滑隐藏，__glBack 依次关闭设置/预约，浏览器 URL 仍为 127.0.0.1:5178；控制台错误 0
- 构建：桌面 1.2.9 安装包（148,527,616 B，sha256 78a666226f567279fac8214824b5852eeea259939070a622ea1e45c3d72745e2，payload-1.2.9.zip 148,372,954 B）；Android 1.4.7（versionCode 30，123,497,660 B，sha256 11f2582d79a4def09537db3127815450226c7d512a5b5a91a145c3688fce7ef6，APP_VER 12）；静默安装 _t129 INSTALL_OK（107 文件，cobalt.css 含 .resv-layer、app.js 含 initEdgeSwipe）；scripts/check.mjs ALL CHECKS PASSED
## 1.2.8 / Android 1.4.6（2027-01-01）

- 只保留钴蓝球场主题：移除 public/ink.css、public/cyber.css、public/bg-art-ink.svg、public/bg-art-cyber.svg；index.html 不再加载 ink/cyber 样式、删除 #btn-theme 主题切换按钮；app.js 删除 initTheme 循环逻辑，固定 data-theme="cobalt" 并清理 gl-theme / gl-theme-v2 旧偏好
- 「我的预约」筛选按钮改为书签线框图标：桌面端与手机端共用 #btn-fav-only（浅灰圆形底 #EEF1F5、1px #E3E8F0 描边、18px 黑色书签线框 SVG）；只看预约激活时为钴蓝渐变圆形 + 白色书签；角标 .resv-badge 只显示已预约场次数（0 时隐藏）；aria-label / title 同步说明当前状态
- 手机端布局：圆形书签按钮 38px 位于日期条第一行右侧（原「⏰ 我的预约 N」文字按钮移除），日期条 7 天完整显示；空筛选提示文案改为「点右上角书签图标关闭我的预约筛选」
- CDP 验证：旧 localStorage gl-theme/gl-theme-v2 设为 cyber 后加载仍为 cobalt 且旧键清空；样式表仅 tokens/style/motion/design/cobalt 5 个；#btn-theme 不存在；390×844 与 1440×900 按钮 rect 均 38×38、border-radius 50%、背景 rgb(238,241,245)、18px 书签 SVG；预约后角标 1、aria-label「我的预约（1 场）」；点击筛选后按钮变钴蓝渐变底白图标、aria-pressed=true
- 构建：桌面 1.2.8 安装包（148,521,984 B，sha256 147906ab9db8a8c15b3fa3b96b6b0affff6c19e7ce88fc47d0d179b0e25bdabf，payload-1.2.8.zip）；Android 1.4.6（versionCode 29，123,493,564 B，sha256 4b826ab346d12c2f78a74952338d420c06d61e7d24f680cc5515ffeacffe6cc0，APP_VER 11）；静默安装 _t128 INSTALL_OK（107 文件，public 内无 ink/cyber 文件）；scripts/check.mjs ALL CHECKS PASSED
## 1.2.7 / Android 1.4.5（2026-12-29）

- 手机端日历固定不随页面滑动：calOpen 打开时通过 calMountForViewport() 把 #m-cal-pop 从 .m-cal-wrap 移到 document.body（移动端 ≤720px），position:fixed 相对视口定位；桌面端保持原父容器 absolute 定位（resize 跨断点时自动迁移）
- 打开期间给 html 与 body 加 .cal-lock：style.css 新增 `html.cal-lock, html.cal-lock body{overflow:hidden !important; overscroll-behavior:none}`，页面后台不可滚动；关闭/选日期/掉出后 calOpen(false) 自动解除并恢复滚动
- 关闭逻辑修正：document 点击外部关闭时忽略 #m-cal-pop 内部（节点移到 body 后不再属于 #m-cal-wrap）
- CDP 验证（390×844）：打开后 parent=BODY、pos=fixed、rect [10,298,340,361]；在日历上上下滑 6 次与日历下方滑页面 scrollY 均保持 0、rect 不变；水平滑动切到 2027年1月；关闭后 lock 移除，页面可正常滚动到 scrollY=804；桌面 1440×900 打开 parent=m-month-wrap、pos=absolute、点击选日期正常
- 构建：桌面 1.2.7 安装包（148,538,368 B，sha256 7aed0570fe03fb39826ef0a7ce35c1d3f9a0efc621624f705e1fbc330bdd8b10，payload-1.2.7.zip 148,383,936 B）；Android 1.4.5（versionCode 28，123,510,234 B，sha256 3c9b0bcca9b08bb4ed021e156cefb1e80fe8e16b27aedb72b2d484f3355e4f2c）；静默安装 _t127 INSTALL_OK（111 文件）
## 1.2.6 / Android 1.4.4（2026-12-29）

- 修复电脑版钴蓝主题日历点不出来：cobalt.css `.m-month-wrap` 的 `overflow:hidden` 裁剪了 `.m-cal-pop`，改为 `overflow:visible`；CDP 实测桌面日历可翻月、点格选日期并收起
- 手机端 #tabs 改为整行满宽 40px 可横向滑动（scroll-snap），motion.js syncTabsActive 在切换页签时把 active 页签滚动到居中，胶囊滑块同步；三个页签均分 116px
- 手机端联赛条 #league-bar / #league-bar-stats 改为单行 nowrap 横滑并隐藏滚动条，renderLeagueBar 后调用 centerActiveChip 自动居中当前项（实测点击 FIBA世界杯 scrollLeft=124）
- 手机端日历：cobalt.css 移动块重排（宽 min(100vw-20px,340px)、cell 39px、隐藏 GAMES 改为「场」、保留场次蓝点、今日红色日号/选中蓝底）；positionCalPop 按真实高度决定上方/下方定位并确保不超出视口，renderCalendar 末尾重排；initCalSwipe 支持左右滑动换月（阈值 44px、900ms）
- 主题强制默认钴蓝：index.html 头部内联脚本与 app.js initTheme 改用 gl-theme-v2，并删除旧 gl-theme；无偏好时默认 cobalt（旧用户刷新即进入钴蓝）
- 钴蓝页刷新按钮恢复：cobalt.css 移动块 #btn-refresh 由 display:none 改为 inline-flex
- 构建：desktop 1.2.6 安装包（148,537,856 B，sha256 8ff95be258b174dded81d5a369504ef5b23cf98bcb4726f4cef6f21314515a73，payload-1.2.6.zip 148,383,500 B）；Android 1.4.4（versionCode 27，123,510,234 B，sha256 d6cb0b18308b29a09560bdc9cfa538cc97ebe3887a1ec3ecf212af29c30798ba）
- 验证：桌面 1440×900 日历 rect [192,259,400,488] 可点击翻月选中；手机 390×844 钴蓝默认、刷新可见、页签满宽、联赛条单行横滑居中、日历 rect [10,298,340,361] 完整显示并可左右滑动从 2026-12 到 2027-01；静默安装 _t126 INSTALL_OK（111 文件）
## 1.2.5 / Android 1.4.3（2026-12-29）

主题「钴蓝球场」（Cobalt Court）：新增 public/cobalt.css，所有规则挂在 html[data-theme="cobalt"]，内置 Bebas Neue / Barlow Condensed 字体（public/fonts），覆盖顶栏渐变、刊头、tab 胶囊、日期条、赛况 ticker、卡片、观看/预约按钮、本场之星浅蓝侧栏、日历/统计/设置弹层及移动端适配
- index.html 默认 data-theme="cobalt"，主题初始化默认为钴蓝，主题按钮循环顺序 钴蓝 → 素雅 → 国风 → 赛博（修复从素雅主题切换卡住的问题）
- 桌面 1.2.5 安装包（148,536,320 B，sha256 7232b618f7145fd930da3a684013153375a7027fd119a126df11b48eaadbd1bb）；Android 1.4.3（versionCode 26，123,506,138 B，sha256 a70c2734c3a2e0fa6542043cba86e1cdf0af0f7f740f1e5ceef5e78784748069）
## 1.2.4 / Android 1.4.2（2026-12-28）

- 去掉「隐藏比分」开关与相关逻辑（menuState.hideScores / applyHideScores / change 监听 / localStorage hideScores / .hide-scores CSS 失效）
- 「⏰ 我的预约」筛选按钮（#btn-fav-only）从独立 .gl-tools 行移入 .m-bar，位于日期条右侧（原隐藏比分位置）；.m-bar .m-reserve-btn 样式适配桌面与 ≤720px
- 检查脚本 check.mjs 更新为「搜索框已移除」断言
## 1.2.3 / Android 1.4.1（2026-12-28）

- 去掉顶部搜索框（#game-search / #search-clear）及搜索过滤、空态文案、5000ms 同步定时器
- 赛程页工具条只保留「⏰ 我的预约」筛选按钮
## 1.2.2 / Android 1.4.0（2026-12-28）

- 收藏功能移除，改为「预约」：未开赛的比赛卡片按钮显示「⏰ 预约」，已预约显示「✓ 已预约」，点击可预约/取消（localStorage gl-reserves）
- 预约的比赛开赛时提醒：状态变为进行中或到达开赛时间后触发一次应用内提示 + 系统通知 + 震动；已开赛/已结束或过期 6 小时后自动移除预约
- 开赛后卡片按钮自动变回「▶ 观看」并可点击进直播；已结束仍禁用「比赛已结束，暂无直播」
- 顶部筛选按钮改为「⏰ 我的预约 N」，只显示已预约的比赛；卡片上的收藏星标移除，旧收藏数据不再使用
- 安卓 1.4.0（versionCode 23）：新增 GuanlanNative.remindAt / cancelRemind，AlarmManager 精确定时 + RemindReceiver 系统通知（点击回到观澜），退出后台也能提醒；新增 SCHEDULE_EXACT_ALARM 权限声明与 POST_NOTIFICATIONS 运行时申请
- 桌面 1.2.2：安装包与服务端版本号更新（同一套前端预约逻辑）
## 1.2.1 / Android 1.3.1（2026-12-28）

- 安卓 1.3.1：新增 KeepAliveService 前台保活服务（播放/录屏期间常驻低优先级通知，降低切后台被系统回收 WebView 的概率）
- 安卓 1.3.1：新增画中画（播放中按 Home 键自动进入 PiP；设置面板「进入画中画」按钮手动触发；录屏时不进 PiP）
- 安卓 1.3.1：原生诊断（设备型号、Android API、ABI、versionName/versionCode、服务地址、保活运行中、播放/录屏状态、PiP 支持）合并进设置与诊断面板
- 桌面 1.2.1：修复设置面板「开机自动启动」动作名（autostart → set-autostart）与字段（enabled）不匹配导致开关无效
- 工程化：新增 scripts/check.mjs 与 npm run check（语法检查 + 19 项集成断言，全部通过）
- 工程化：android/build_apk.ps1 不传 -Version 时自动把 versionName 补丁号 +1、versionCode +1 并写回 AndroidManifest.xml 并按其命名 APK
## 1.2.0 / Android 1.3.0（2026-12-28）

- 新增搜索（比赛/球队）、收藏球队（开赛前提醒）
- 线路详情面板：每条线路的来源/状态/耗时/最近失败原因；线路成功与失败上报，自动学习排序
- 设置与诊断面板：隧道开关（默认关闭，仅本机可访问）、HLS 磁盘缓存上限、代理、咪咕凭据、日志目录、一键诊断
- 桌面端：系统托盘（关闭最小化到托盘）、窗口位置/大小记忆、开机自启、更新前备份 app.asar
- 服务端：多源探测提速、线路记忆、分片磁盘缓存、HLS 域名白名单 + 私有地址拦截、ETag 静态缓存
- 修复与体验：统计页主题适配、日历跨年跳转、空态文案

## Android 1.2.17（2026-12-22）

- 修复安卓点视频原生控件里的全屏键进入原生全屏后，网页被盖住（录屏、⛶ 按钮全部消失，回不了竖屏）的问题。
- MainActivity.onShowCustomView 不再播放原生全屏：立刻 onCustomViewHidden() 并调用网页钩子 `__glAndroidNativeFs()` 切到页面内全屏。
- app.js onFsChange：安卓下检测到非 wrapper 的原生全屏元素 → exitFullscreen() 后 setPseudoFullscreen(true)。
- 结果：进入全屏 = 页面内横屏铺满，录屏与退出全屏（⛶）按钮保留；点 ⛶ 或按返回键回竖屏。

## Android 1.2.16（2026-12-22）

- 安卓应用内全屏改为页面内全屏（`.video-wrap.is-full` 铺满屏幕 + 原生桥 `GuanlanNative.setFullscreen` 切横屏/全屏），录屏与退出全屏按钮全程保留在画面上。
- 隐藏视频原生控件里的全屏按钮（`::-webkit-media-controls-fullscreen-button`），避免进入不带录屏按钮的原生全屏。
- 安卓返回键在全屏时先退出全屏，再关播放器。

## 1.1.11 / Android 1.2.15（2026-12-22）

- `GuanlanCore.exe` 补打观澜 logo 图标（rcedit --set-icon 填入 build/icon.ico），不再显示 Electron 默认原子图标。
- `syncShortcuts()` 快捷方式图标改指向带 logo 的启动器 `观澜.exe`；比对 target + icon，旧快捷方式下次启动自动纠正。
- Android 1.2.15 未变更。

## 1.1.10 / Android 1.2.15（2026-12-21）

- **电脑版应用内更新 400 修复（desktop/main.js）**：根因是更新下载只走 Electron net.fetch（Chromium 系统代理，本机 Clash 节点偶发 connect timeout 时返回 400 / 连接关闭），4 条线路同时失败。修复：`netJson` / `downloadFile` 改为「Node 直连（globalThis.fetch，不走代理）→ Electron net.fetch（走系统代理）」两条通道各试一次；下载线路新增 gh-proxy.org、hk.gh-proxy.com 镜像；失败时日志记录 HTTP 状态与响应前 120 字摘要。
- Android 1.2.15 未变更。

## 1.1.9 / Android 1.2.15（2026-12-21）

- **两段式直播源解析（server.mjs resolveGame + app.js pollPartial）**：候选探测改为先到先返，首个可播线路立刻返回并开播，其余线路在后台继续探测；前端 3 秒后无感拉取完整列表并保持当前播放线路。
- **线路记忆与冷却（app.js）**：`gl-last:<id>` 记住上次播放成功的线路并优先使用；`gl-fail:<id>` 记录失败，10 分钟内失败 2 次的线路冷却 10 分钟；自动换线跳过冷却线路。
- **网络自适应（app.js）**：按 `navigator.connection.downlink × 0.75` 选初始清晰度（max 档）；播放中缓冲余量连续 2 次低于 2.5 秒无感降到自适应 45 秒。
- **状态兜底（server.mjs effState）**：官方状态为 pre 但开赛时间已过 2 分钟 → 视为 in；中场 `halftime` 只取说明文案，不再强制把状态判成 in。
- **服务稳定性（server.mjs）**：Chrome 解析服务 30 秒自检（连续 2 次不在自动拉起 ensureChrome）；探测/请求超时统一 8 秒；统计/榜单 JSON 磁盘缓存（`cache/stats.json`）。
- **体验（app.js / MainActivity.java / desktop main.js）**：赛程空态区分「休赛期/未开赛」；安卓返回键先关弹层/退一级；桌面启动时把桌面/开始菜单 .lnk 同步到当前 exe；更新提示选「稍后」本次运行不再提示同版本。

## 1.1.8 / Android 1.2.14（2026-12-21）

- **抖音 NFL 直播源修复（server.mjs）**
  - 页面里有两处 `roomInfo`：前一处是空占位 `{}`，真正带 `room` 的数据在后面。旧解析读到空占位 → status=0 → 抖音线路永远不出。
  - 改为优先匹配 `"roomInfo":{"room":{`，解析 `status` / `title`（8KB 窗口）；从 `web_rid ... anchor.nickname` 取账号名「NFL超级碗」。
  - 出线条件：`status=2`（直播中）；标题命中双方队名，或标题含 `NFL / 橄榄球 / 超级碗`；线路名 `抖音 · <房间标题 16 字>`，取 `FULL_HD1 → HD1 → SD1 → SD2`。
  - 非直播时段（status 4）不出线，避免放错内容；抖音 NFL 版权场次由官方号 @NFL超级碗（`live.douyin.com/NFLSuperBowl`）直播。

## 1.1.7 / Android 1.2.13（2026-12-21）

- **播放器防卡顿（app.js）**
  - HLS 重试收紧：主清单 10s / 2 次，分片 12s / 2 次；IPTV 线路 liveSyncDurationCount 2、maxLatencyDurationCount 4、maxLiveSyncPlaybackRate 1.15。
  - 等待（waiting）超过 3.5s 未恢复 → 跳到直播最新画面；再 5s 仍卡住，或 60s 内长卡顿 ≥3 次且存在其它可用候选 → 自动切换下一条线路。
  - 多条候选时换线前清空缓冲重试。
- **NFL 线路来源修正（server.mjs）**
  - 按 ESPN 转播台（broadcasts）匹配 IPTV 频道：CBS → CBS-NFL / CBS.*；NBC → NBC-NFL / NBC.*；FOX → Fox.*；ESPN / ABC / Sky 同理；不再出现与 NFL 无关的频道。
  - 抖音房间仅在 room.status=2（直播中）且标题命中 NFL 关键词时出候选。
  - 新增调试路由 `GET /api/iptv`（各 IPTV 频道健康检查）。
- **发布**：Release `v1.1.7` — Guanlan-Setup.exe（148,259,328 B）、Guanlan-Android.apk（123,337,444 B）、latest.json。

## 1.1.6 / Android 1.2.12（2026-12-21）

- 手机日历弹窗改为贴合月份按钮下方（不随页面滚动）并缩小。
- 更新下载支持多线路与超时设置。

## 1.1.5 / Android 1.2.11（2026-12-21）

- 修复桌面端应用内更新 HTTP 400：镜像优先 + 超时 + 内容校验。
- 手机更新节流优化。

## 1.1.4 / Android 1.2.10（2026-12-21）

- 修复 12:00 后赛程被误判显示「这一天没有赛程」。
- 手机端启动提速（首次 6 秒 → 约 600ms）。

## 1.1.3 / Android 1.2.9（2026-12-21）

- 应用内自动更新（GitHub Releases + latest.json）；Android 增加「检查更新」按钮。

## 1.1.2 / Android 1.2.6（2026-12-20）

- 手机端日历可关闭、可滚动；全屏自动横屏；桌面安装向导支持自选目录。

## 1.1.0 / Android 1.2.0（2026-12-20）

- 内置服务上线：手机 / 桌面均不依赖电脑，多线路（IPTV、Twitch、抖音等）。

## 1.0.x（2026-12-17 ~ 12-20）

- 实时比分、赛程、日历、技术统计（节比分 / 球员 PK / 数据王 / 球队统计 / 球员卡）、三主题（素雅 / 国风 / 赛博）、观澜品牌与 logo、对阵图、球员头像。
