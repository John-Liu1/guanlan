# 瑙傛緶 GUANLAN 路 瑙傚ぉ涓嬭禌浜嬶紝瑙堢珵鎶€椋庝簯

鏈湴鑱氬悎鐩存挱搴旂敤锛氬疄鏃舵瘮鍒嗙湅鏉� + 璧涚▼鍒楄〃 + 澶氱嚎璺嚜鍔ㄦ帰娴� + 鍐呯疆 HLS 鎾斁 + 澶氳仈璧涙妧鏈粺璁★紙鐢佃剳/鎵嬫満鍚屼竴濂楅〉闈級銆�
鍝佺墝锛氫腑鏂囧悕銆岃婢溿€嶃€佽嫳鏂囧悕銆孏UANLAN銆嶃€乻logan銆岃澶╀笅璧涗簨锛岃绔炴妧椋庝簯銆嶏紱logo 婧愭枃浠� `logo/guanlan-logo-4k.png`锛�2048脳2048 RGBA锛岄€忔槑鍦嗚锛夛紝鎴愬搧 `public/logo.png`锛�128锛夈€乣favicon-32.png`銆乣favicon.png`锛�48锛夈€乣icon-180.png`锛坅pple-touch锛夈€乣icon-192.png`銆乣icon-512.png`锛孭WA manifest 鍚屽悕銆�

## 杩愯

```bash
cd C:\AIwork\nba-live
node server.mjs
```

鎵撳紑 http://127.0.0.1:5178 锛堟墜鏈轰笌鐢佃剳鍚屼竴灞€鍩熺綉鍒欑敤鍚姩鏃ュ織閲岀殑 LAN 鍦板潃锛屽 http://192.168.x.x:5178锛夈€�

- 绔彛锛氶粯璁� 5178锛屾敼 `PORT=xxxx node server.mjs`
- 闇€瑕佹湰鏈烘湁 Chrome 鎴� Edge锛堜粎銆宻portsteam/paps 鍔犲瘑绾胯矾銆嶈В瀵嗘椂鐢ㄦ棤澶� Chrome 鎵ц椤甸潰 JS锛岀鍙� 9334锛涙壘涓嶅埌鏃惰 `CHROME=璺緞`锛�
- 鏃� npm 渚濊禆锛孨ode 18+ 鐩存帴璺�
- 瀹樻柟绾胯矾鐧诲綍鎬侊紙鍙€夛紝鐜鍙橀噺锛夛細
  - `MIGU_USER_ID` + `MIGU_TOKEN` 鈥� 鍜挄瑙嗛鐧诲綍鎬侊紝鐢ㄤ簬鎷� NBA/CBA 鐩存挱娴侊紙鏈櫥褰曞彧鑳芥嬁宸茬粨鏉熷満娆″洖鏀撅級
  - `TENCENT_COOKIE` 鈥� 鑵捐浣撹偛浼氬憳 Cookie锛岀敤浜� `info.zb.video.qq.com` 鍙栨祦
  - 渚嬶細`set MIGU_USER_ID=xxx&& set MIGU_TOKEN=yyy&& node server.mjs`

Windows 鍙屽嚮 `start.bat` 浜﹀彲銆�

## 椤甸潰缁撴瀯

| Tab | 鏁版嵁鏉ユ簮 |
|---|---|
| NBA锛堥粯璁わ級 | `/match/1/live`锛堟祬鑹茶禌绋嬭彍鍗曢〉锛� |
| CBA | `/match/2/live` |
| 鐢风浜氭床鏉� | 棣栭〉 `/` 鎸夋爣棰樺叧閿瘝 `浜氭床鏉痋|浜氶敠璧沑|鐢风浜氭床` 杩囨护 |
| 濂ヨ繍鐢风 | 棣栭〉鎸� `濂ヨ繍` 杩囨护 |
| 鐢风涓栭敠璧� | 棣栭〉鎸� `涓栫晫鏉痋|涓栭敠璧沑|FIBA World` 杩囨护 |
| 绡悆缁煎悎 | `/match/4/live` |
| NBA鏁版嵁 | ESPN Web API锛坄site.web.api.espn.com` / `sports.core.api.espn.com`锛夆€斺€� 绉垎姒� + 7 绫荤悆鍛樻 |

## 鎺ュ彛

- `GET /api/games?key=nba|cba|asiacup|olympic|world|fb-epl|fb-laliga|fb-csl|fb-bundesliga|fb-ucl|fb-world|fb-euro` 鈥� 璧涚▼鍒楄〃锛堢獥鍙ｏ細浠婂ぉ璧� 16 澶╋紱鎸夋棩鏈熴€佹椂闂淬€佽禌浜嬨€佷富瀹㈤槦銆佹槸鍚︾洿鎾腑锛汵BA/CBA 鍚堝苟鑵捐璧涚▼锛岃吘璁ˉ榻愮殑鍦烘 `ext:"tencent"`銆乣id:"tc-{columnId}-{midSuffix}"`锛�
- `GET /api/streams?id={姣旇禌id}&force=1` 鈥� 瑙ｆ瀽 `/live/{id}/source`锛�6+base64+2 缂栫爜锛夛紝閫愭潯瑙ｇ嚎璺苟鎺㈡椿锛歚play.88player.top` 鍙� url 鍙傛暟锛沗sportsteam7777` 鍙� wrapper 椤� playerUrlBase64+encodedStr 鈫� 鏃犲ご Chrome 鎵撳紑 paps 椤佃 `window.originalUrl`锛涘叾浣欑洿杩炪€傚悓鏃跺苟琛岃拷鍔犲畼鏂圭嚎璺紙鍜挄瀹樻柟 / 鑵捐浣撹偛瀹樻柟锛岃涓嬭妭锛夈€傛帰娲昏窡闅� 302銆佹牎楠� 200+#EXTM3U銆佷富娓呭崟鏍￠獙棣栦釜瀛愭竻鍗曪紝瀹樻柟绾胯矾浼樺厛銆佸叾鍚庢寜寤惰繜鎺掑簭锛岀紦瀛� 40s銆俙id` 鏀寔绔欑偣鏁板瓧 id 涓庤吘璁� `tc-` id
- `GET /api/hls?u={缂栫爜鍚庣殑婧愬湴鍧€}` 鈥� HLS 浠ｇ悊锛岄噸鍐� m3u8 鍐呮墍鏈夊垎鐗囦笌 `URI="..."`锛圞EY/EXT-X-MAP锛夛紝琛ラ綈 Referer/UA
- `GET /api/health`
- ~~`GET /api/live`~~ 鈥� v2.3 宸查殢瀹炴椂姣斿垎椤典竴璧风Щ闄�
- `GET /api/stats/standings` 鈥� NBA 2026-27 涓滆タ閮ㄧН鍒嗘锛圗SPN standings锛岀紦瀛� 120s锛�
- `GET /api/stats/leaders` 鈥� NBA 鐞冨憳姒� 7 绫伙紙鍦哄潎寰楀垎/绡澘/鍔╂敾/鎶㈡柇/鐩栧附/涓夊垎鍛戒腑鐜�/鎶曠鍛戒腑鐜囷紝ESPN core leaders锛屽悇绫� top5锛岀紦瀛� 600s锛�
- `GET /api/box?id={姣旇禌id}&date=&home=&away=` 鈥� 鍗曞満鎶€鏈粺璁★紙鑺傛瘮鍒� + 涓ら槦鐞冨憳 14 鍒� + 鐞冨憳PK + 鏈満鏁版嵁鐜� + 鐞冮槦瀵规瘮锛夛紱NBA 璧� ESPN summary锛堟寜鍖椾含鏃ユ湡 卤1 澶╁尮閰嶏級锛孋BA 璧扮悆鎺�/鏂扮悆浣撹偛锛坄titan007.com`锛岃仈璧� SclassID=5锛夛紝WCBA 璧扮悆鎺� SclassID=36锛堟殏鏃犵悆鍛樼粺璁℃椂杩斿洖 `available:false, reason:"璇ュ満鏆傛棤鐞冨憳鎶€鏈粺璁�"`锛夛紱鏈紑璧涜繑鍥� `available:false`
- `GET /api/calendar?key=nba|cba|fb-*&month=YYYY-MM` 鈥� 璧涘巻鏁版嵁 `{month, days:{"YYYY-MM-DD": 鍦烘鏁皚}`锛氱獥鍙ｏ紙浠婂ぉ 卤45 澶╋級鍐呯敤 `/api/games` 鐜版垚鍦烘锛岀獥鍙ｅ NBA 璋� ESPN scoreboard銆丆BA 璋冭吘璁禌绋嬶紙涓� 88kanqiu 涓昏禌绋嬪悎骞讹級锛岀紦瀛� 300s
- `GET /api/player?id={鐞冨憳id}&league=nba|cba&photo={鍙€墋` 鈥� 鐞冨憳璧勬枡鍗★細NBA 璧� ESPN common v3 athletes锛坄displayName/displayHeight/displayWeight/age/displayDraft/college/birthPlace/displayExperience/headshot/team.color/statistics.splits` 璧涘鍦哄潎涓� FG%锛夛紱CBA/WCBA 璧扮悆鎺㈢悆鍛橀〉锛坄/cn/team/player.aspx?playerid=`锛屽ご鍥惧彇鎶€鏈粺璁￠噷鐨� `/files/Player/*.jpg`锛夛紱杩斿洖 `{player:{...}}`锛屾壘涓嶅埌 404
- `GET /api/box`锛堢獥鍙ｅ鍦烘锛夆€� 鏀寔 `date/home/away/time/type` 瑕嗙洊鍙傛暟锛氳彍鍗曢〉绐楀彛澶栵紙卤45 澶╋級鐨� NBA `nba-` 鍦烘涓庤吘璁� `tc-` 鍦烘娌℃湁 88kanqiu 鐩存挱婧愶紝鐐广€屾妧鏈粺璁°€嶈嚜鍔ㄨ蛋璇ラ€氶亾

## 鏁版嵁缁熻锛坴1.1 鏂板锛�

- 椤舵爮銆孨BA鏁版嵁銆峊ab锛氫笢瑗块儴绉垎姒滐紙鑳�/璐�/鑳滅巼/鑳滃樊/鍦哄潎寰�/鍦哄潎澶�/鍑€鑳�/杩�10鍦猴紝鍓� 8 鍚嶇豢鑹叉爣璁帮級+ 鐞冨憳姒滐紙7 绫诲垏鎹紝澶村儚/濮撳悕/鐞冮槦/鏁板€硷級
- 鎾斁灞傘€屾妧鏈粺璁°€嶅瓙椤电锛氭樉绀哄綋鍦烘瘮鍒嗐€佺姸鎬併€佺悆闃熷姣旇〃銆佷袱闃熺悆鍛樿〃锛堜腑鏂囪〃澶达級锛屾瘮璧涗腑姣� 20s 鑷姩鍒锋柊
- 闃熷悕鏄犲皠锛氱珯鐐逛腑鏂囬槦鍚� 鈫� ESPN 缂╁啓锛�30 闃熷畬鏁磋〃 `CN_TEAM` / `ABBR_CN` 鍦� `server.mjs`锛�
- NBA 瀹樻柟鎺ュ彛锛坄cdn.nba.com/.../liveData`銆乣stats.nba.com`銆乣data.nba.com`锛夊湪鏈満 IP 琚� Akamai 403 鎷︽埅锛屼粎闈欐€佽禌绋� `cdn.nba.com/static/json/staticData/scheduleLeagueV2_1.json` 鍙闂紝鏁呯粺璁℃敼璧� ESPN Web API

## 瀹樻柟鐩存挱婧愶紙v1.2 鏂板锛�

瀵� NBA / CBA / WCBA 鍦烘锛宍/api/streams` 鍦ㄧ珯鐐圭嚎璺箣澶栧苟琛屾媺瀹樻柟绾胯矾锛屾贩鎺掕繘 chips锛堝悕绉板墠缂€銆屽挭鍜曞畼鏂广€嶃€岃吘璁綋鑲插畼鏂广€嶏級銆�

### 鍜挄瑙嗛

1. 璧涚▼锛歚http://v0-sc.miguvideo.com/vms-match/v6/staticcache/basic/match-list/normal-match-list/0/all/default/1/miguvideo` 鈫� `body.matchList[YYYYMMDD][]`锛堝惈 `mgdbId`/`pID`/`confrontTeams[].name`/`startTime`/`title`锛夛紝缂撳瓨 10 鍒嗛挓
2. 鍦烘璇︽儏锛歚https://vms-sc.miguvideo.com/vms-match/v6/staticcache/basic/basic-data/{mgdbId}/miguvideo` 鈫� `body.multiPlayList.liveList[]`锛�1鈥�4 鏉★細涓荤嚎璺�/澶氳В璇�/鑻辨枃鍘熷０/璧涘満鍘熷０锛涜繃婊ゃ€屽悓鐪嬨€嶏級
3. 鍙栨祦锛歚https://play.miguvideo.com/playurl/v1/play/playurl?sign=&rateType=3&contId={pID}&timestamp=&salt=&flvEnable=true&super4k=true&4kvivid=true&2Kvivid=true&vivid=2`
   - 璇锋眰澶达細`AppVersion: 2600034600`銆乣TerminalId: android`銆乣X-UP-CLIENT-CHANNEL-ID: 2600034600-99000-201600010010028`銆乣ClientId: md5(ts)`
   - `sign = md5(md5(ts + pID + "26000346") + "2cac4f2c6c3346a5b34e085725ef7e33migu" + salt[0:4])`锛宍salt = 6浣嶉殢鏈烘暟瀛� + "25"`
   - 杩斿洖 `body.urlInfo.url` 鍚庡啀鍋� `ddCalcu` 娣锋穯锛歚puData` 灏鹃儴鍙嶈浆浜ら敊 + 绗� 1/2/3/4 杞彃鍏� `v` / `keys[褰撴湀鍗佷綅鏁癩` / `keys[pID[6]]` / `a`锛坄keys="cdabyzwxkl"`锛夛紝杩藉姞 `&ddCalcu=...&sv=10004&ct=android`
   - 鐧诲綍鎬侊紙`MIGU_USER_ID`+`MIGU_TOKEN`锛夛細`AppVersion: 26000370`銆乣X-UP-CLIENT-CHANNEL-ID: 2600037000-99000-200300220100002`銆乣UserId`/`UserToken` 澶淬€乣salt=1230024`銆乻ign 鍚庣紑 `3ce941cc3cbc40528bfd1c64f9fdf6c0migu0123`銆乣ddCalcu` 绗笁鎻掑彇 `keys[userId[7]]`锛坄userId` 4鈥�8 浣嶆椂鍙� `'e'`锛�
4. 閴存潈锛氭湭鐧诲綍鏃�**鐩存挱**杩斿洖 `TIPS_NEED_LOGIN`锛�"鐢变簬鐗堟潈鍘熷洜锛岃鐧诲綍鍚庤鐪�"锛夛紝**宸茬粨鏉�**鍦烘鍙敤鏈櫥褰� 720p 娴佺▼鎷垮埌鍥炴斁 m3u8锛堝疄娴� 970485644 鎴愬姛锛夛紱瀹炴祴 2026-12-17 WCBA銆岃禌鍦哄師澹般€嶆湭鐧诲綍鐩存帴鍑烘祦涓斿彲鎾紙1280脳720锛宧264锛�
5. 闃熷悕鍖归厤锛氱珯鐐圭煭鍚嶏紙鐙渚�/娴欐睙绋犲窞閲戠锛夆啍 鍜挄鍏ㄥ悕锛堣揪鎷夋柉鐙渚�/娴欐睙绋犲窞閾惰锛夛紝鍘诲悗缂€锛堥噾绉�/閾惰/鈥︼級+ 鍖呭惈 + 4 瀛楀叕鍏卞墠缂€锛涗粛涓嶄腑鏃惰蛋鎵撳垎锛堢浉鍚�/鍖呭惈 10銆佸墠缂€鈮�4 璁� 6銆佸墠缂€鈮�2 璁� 3锛涘紑璧涙椂闂村樊 鈮�15 鍒嗛挓鍔� 4銆佲墹60 鍒嗛挓鍔� 2锛涙€诲垎鏈€楂樹笖涓嶅苟鍒楁墠閰嶏級锛涘啀涓嶈鎵嶅紑璧涙椂闂� 卤60 鍒嗛挓鍗曞満鍏滃簳
6. 瀹炴祴 12-17 WCBA锛氱珯鐐广€屽寳浜寳姹� vs 绂忓缓閲戠銆嶃€屾禉姹熺宸為噾绉� vs 闄曡タ銆嶅挭鍜曞垪琛ㄤ负銆屾檵姹熶紬鑵� VS 鍖椾含棣栭挗銆嶃€岄檿瑗挎鏋楀ぉ娉� VS 娴欐睙绋犲窞閾惰銆嶏紝闈� 2 瀛楀墠缂€ + 鏃堕棿鎵撳垎鍛戒腑锛屾湭鐧诲綍銆岃禌鍦哄師澹般€嶇嚎璺彇娴佸苟鎺㈡椿 200锛岄〉鍐� 1280脳720 鍙挱

### 鑵捐浣撹偛

1. 璧涚▼锛歚https://matchweb.sports.qq.com/matchUnion/list?today=YYYY-MM-DD&startTime=&endTime=&columnId=100000&index=3&isInit=true&timestamp=`锛坄100000` NBA / `100008` CBA / `100343` WCBA锛�
2. 鍙栨祦锛歚https://info.zb.video.qq.com/?liveid={liveId}`锛堥渶甯� `TENCENT_COOKIE` 浼氬憳 Cookie锛夛紱鏃� `liveId` 鎴栨湭鐧诲綍鏃惰繑鍥� `iretcode 1001`锛堢洿鎾姸鎬佸紓甯革級锛岀嚎璺樉绀轰负涓嶅彲鐢ㄥ苟甯﹀師鍥�
3. 鑵捐椤甸潰锛坄sports.qq.com/kbsweb/game.htm?mid=鈥锛変笉鍐呭祵 m3u8锛屽尶鍚嶆棤鍙栨祦鎺ュ彛锛屾晠鍙仛 liveId 鎺㈡祴

### HLS 浠ｇ悊

`/api/hls` 鐜板湪鎸�**閲嶅畾鍚戝悗鐨勬渶缁堝湴鍧€**锛坄r.url`锛夎В鏋愮浉瀵瑰垎鐗囦笌 `URI="..."`鈥斺€斿挭鍜曠洿鎾細 302 鍒� `hlsztemgsplive.miguvideo.com:8080`锛屾寜鍘熷鍦板潃瑙ｆ瀽浼氭嬁鍒� 661锛汻eferer 鎸夊煙鍚嶅垏鎹紙miguvideo 鈫� `https://www.miguvideo.com/`锛屽叾浣� 鈫� `https://play.88player.top/`锛夈€�

## 鏃ユ湡鑿滃崟涓庣敾璐紙v1.3 鏂板锛�

- 姣忎釜璧涚▼鍒嗛〉椤堕儴涓€鏉℃í鍚戞粦鍔ㄦ棩鏈熸爮锛坄#date-bar`锛夛細鏄剧ず鍒嗙被鍐呭叏閮ㄦ瘮璧涙棩鏈燂紝鎸夐挳涓� `MM-DD / 浠婂ぉ路鏄庡ぉ路鍛╔ 路 N 鍦篳锛岄粯璁ら€変腑浠婂ぉ锛堝綋澶╂棤璧涚▼鍒欏彇鏈€杩戞湁璧涚▼鐨勪竴澶╋級锛屽垏鎹� Tab 閲嶇疆
- 浜や簰锛氱偣鍑诲垏鎹㈠綋澶╄禌绋嬶紱榧犳爣鎷栨嫿妯悜婊氬姩銆佹粴杞í婊氥€侀€変腑椤硅嚜鍔ㄥ眳涓紱`NBA鏁版嵁` Tab 闅愯棌鏃ユ湡鏍�
- 鐢昏川锛歨ls.js 鍏抽棴 `capLevelToPlayerSize`銆乣abrEwmaDefaultEstimate=6Mbps`锛宍MANIFEST_PARSED` 鏃舵妸 `startLevel` 鎸囧悜鍒嗚鲸鐜�/鐮佺巼鏈€楂樻。锛屼箣鍚� ABR 鑷€傚簲锛涙挱鏀炬潯鏄剧ず褰撳墠妗ｄ綅锛坄720p 路 2085kbps`锛屾棤 RESOLUTION 淇℃伅鏃剁敤 `videoVideoWidth/Height` 鍏滃簳锛�
- 鍜挄瀹樻柟鐧诲綍鎬侊紙`MIGU_USER_ID`+`MIGU_TOKEN`锛夋寜 5鈫�4鈫�3 鐮佺巼椤哄簭灏濊瘯锛屽尶鍚嶅浐瀹� rateType=3锛堝疄娴� 4/5/6 杩斿洖 409锛夛紱鍖垮悕 2=鏍囨竻銆�3=楂樻竻锛屼袱鑰呴兘鏄� 2Mbps 720p
- 瀹炴祴 88player 涓庡挭鍜曞尶鍚嶇嚎璺潎涓哄崟妗� 720p锛�2085kbps锛夛紝绾胯矾鏈韩鏃� 1080p 婧�

## 16 澶╄禌绋嬩笌鑵捐璧涚▼琛ラ綈锛坴1.4 鏂板锛�

- 璧涚▼绐楀彛锛氬寳浜棩鏈熶粖澶╄捣 16 澶╋紙浠婂ぉ + 寰€鍚� 15 澶╋級锛屽墠绔棩鏈熸爮鍚屾鏄剧ず鍏ㄩ儴绐楀彛鏃ユ湡
- 88kanqiu `/match/{1,2,4}/live` 鏈韩鍙垪 4 澶╀笖鏃犲垎椤�/鏃ユ湡鍙傛暟锛岃秴鍑洪儴鍒嗙敱鑵捐 `matchUnion/list` 琛ラ綈锛�
  - `https://matchweb.sports.qq.com/matchUnion/list?today={START}&startTime={START}&endTime={END}&columnId={COL}&index=3&isInit=true&timestamp=`锛宍COL` = `100000` NBA / `100008` CBA / `100343` WCBA
  - 琛屽瓧娈碉細`mid`锛坄100000:10022600368`锛夈€乣startTime`锛坄YYYY-MM-DD HH:MM:SS`锛夈€乣leftName`銆乣rightName`銆乣liveId`銆乣isPay`锛涙柟鍚戞寜鍒椾笉鍚岋細**NBA锛�100000锛夊乏瀹㈠彸涓伙紝CBA/WCBA锛�100008/100343锛夊乏涓诲彸瀹�**锛宍getTencentSchedule` 鐢� `homeLeft = col !== '100000'` 缁熶竴
  - 杩囨护鍣煶琛岋細鍚� `銆妡銆媩鍥為【|闆嗛敠|鑺傜洰|鍓嶇灮|璧涘悗|閲囪|Tip-Off|褰曟挱|鑺辩诞|鍙戝竷浼殀璁粌|NBA TV`锛屾垨宸﹀彸闃熷悕涓虹┖
  - 鍘婚噸锛氬悓涓€澶╀富瀹㈤槦涓庣珯鐐瑰凡鏈夊満娆＄浉鍚屽垯璺宠繃锛堢珯鐐瑰満娆′繚鐣欏師濮嬫暟瀛� id 鍜岀珯鐐圭嚎璺級
  - 鑵捐琛ラ綈鍦烘锛歚id = tc-{columnId}-{midSuffix}`銆乣ext:"tencent"`銆乣href:""`锛涙槸鍚︾洿鎾寜 `startTime-5min ~ startTime+3.2h` 璁＄畻
- 鑵捐琛ラ綈鍦烘鐐瑰紑锛歚resolveGame` 璧� `findTencentMeta`锛堜笉璇锋眰绔欑偣 `/live/{id}/source`锛夛紝浠嶆寜闃熷悕鍖归厤鍑哄挭鍜曞畼鏂圭嚎璺紱鑵捐浣撹偛瀹樻柟鍙湁 `liveId` 闈炵┖鏃舵墠鑳藉彇娴侊紝鍚﹀垯鏄剧ず銆岃吘璁棤璇ュ満鐩存挱ID銆�
- 鑵捐璧涚▼缂撳瓨 10 鍒嗛挓锛沗/api/streams`銆乣/api/box` 鐨� id 鏍￠獙宸叉斁瀹戒负 `^(\d+|tc-\d+-\d+)$`
- 瀹炴祴锛歂BA 123 鍦� / 15 澶╋紙12-25 鑵捐鍙湁銆岀簿褰╁洖椤俱€嶆棤姝ｈ禌锛夈€丆BA 138 鍦� / 16 澶╋紙12-17 19:30 鑵捐琛ラ綈銆屽寳浜閽� vs 绂忓缓浼楄吘銆嶇瓑澶氬満 WCBA锛�

## 姣斿垎鍗＄墖涓庡凡缁撴潫鍦烘锛坴1.5 鏂板锛�

- 姣斿垎鏉ユ簮锛氳吘璁禌绋嬭鐨� `leftGoal`/`rightGoal`/`matchPeriod`/`quarter` 瀛楁锛堟寜涓婅堪 `homeLeft` 鍙栧悜鎹㈢畻 `homeScore`/`awayScore`锛沗matchPeriod`: `0` 鏈紑璧� / `1` 杩涜涓� / `2` 宸茬粨鏉燂級
- `getTencentSchedule` 琛屾柊澧� `status`銆乣homeScore`銆乣awayScore`銆乣quarter`锛沗mergeSchedule` 鏀� `applyTcState`锛�
  - 鑵捐琛ラ綈鍦烘鐩存帴甯︾姸鎬佷笌姣斿垎
  - 绔欑偣宸叉湁鍦烘鎸夈€屽悓鏃� + 涓诲闃熷悕鍛戒腑銆嶅尮閰嶅悗璐寸姸鎬佷笌姣斿垎锛堜繚鐣欑珯鐐� id 涓庣珯鐐圭嚎璺級
  - `finished` 鈫� `status:"finished"`銆乣live:false`銆乣label:"宸茬粨鏉�"`锛沗live` 鈫� `status:"live"`銆乣live:true`銆乣quarter` 鍘熸牱甯﹀洖
- 鍓嶇鍗＄墖锛�
  - 宸茬粨鏉燂細涓棿鏄剧ず `涓婚槦寰楀垎 : 瀹㈤槦寰楀垎`锛屽簳閮� `宸茬粨鏉焋 + `鐐瑰嚮鐪嬫妧鏈粺璁� 鈻竊锛屾暣鍗″彲鐐�
  - 鐩存挱涓細涓棿鏄剧ず瀹炴椂姣斿垎锛堟湁姣斿垎鏃讹級锛岀姸鎬佽 `鐩存挱涓� 路 绗琋鑺俙
  - 鏈紑鎾細淇濇寔 `VS` + `鏈紑鎾� 路 寮€璧涘悗鍒锋柊`
- 鐐瑰嚮宸茬粨鏉熷崱鐗� 鈫� `openPlayer(id, 'stats')`锛氱洿鎺ヨ繘銆屾妧鏈粺璁°€嶅瓙椤电骞堕殣钘忓簳閮ㄧ嚎璺潯锛坄.player-box.stats-open .player-foot{display:none}`锛夛紱鍒囧埌銆岀洿鎾€嶅瓙椤电鏃舵墠鎳掑姞杞界嚎璺紙`state.streamsLoaded` 闂ㄦ帶锛�
- 瀹炴祴锛�2026-12-17 20:59锛夛細NBA 褰撴棩 13 鍦哄叏閮� `finished`锛宍鍑皵鐗逛汉 119:114 濂囨墠` 鐐瑰嚮鐩磋揪鎶€鏈粺璁★紙鐞冮槦瀵规瘮 + 涓ら槦鐞冨憳琛級锛涘垏鍥炪€岀洿鎾€嶅悗鍜挄瀹樻柟鍥炴斁鍙敤锛�1280脳720锛�
- 杈圭晫锛欳BA/WCBA 鐨� `/api/box` 宸茬敱 v1.7 鎺ュ叆鐞冩帰鏁版嵁锛圵CBA 鏃犳暟鎹椂杩斿洖 `available:false`锛夛紱鏃犺吘璁禌绋嬪尮閰嶇殑绔欑偣鍦烘娌℃湁姣斿垎锛屽崱鐗囦繚鎸佸師鏍�

## 鎾斁閫昏緫

- 鐐瑰嚮銆岀洿鎾腑銆嶅崱鐗囪繘鍏ユ挱鏀惧眰锛岃嚜鍔ㄩ€夋渶浼樺彲鐢ㄧ嚎璺紝hls.js 鎾斁
- 绾胯矾 chips 鏄剧ず寤惰繜/涓嶅彲鐢紝鎵嬪姩鍙垏
- 缃戠粶閿欒 2s 閲嶈瘯褰撳墠绾胯矾锛涜繛缁け璐ヨ嚜鍔ㄥ垏涓嬩竴鏉★紱鍏ㄦ寕 6s 鍚庨噸鏂版媺鍙栫嚎璺�
- 鎾斁灞傛瘡 60s 闈欓粯閲嶆媺涓€娆＄嚎璺紙绛惧悕杩囨湡鑷姩鎹㈡柊锛夛紱璧涚▼椤垫瘡 2 鍒嗛挓鑷姩鍒锋柊
- 鏈夐煶婧愯嚜鍔ㄦ挱鏀捐娴忚鍣ㄦ嫤鎴椂锛岃嚜鍔ㄩ檷绾т负闈欓煶鎾斁

## 鏂囦欢

- `server.mjs` 鑱氬悎鍚庣锛堟棤渚濊禆锛涘惈璧涚▼/绾胯矾瑙ｆ瀽銆丠LS 浠ｇ悊銆丒SPN 缁熻涓庡崟鍦� box score锛�
- `public/index.html` / `style.css` / `app.js` 鍓嶇
- `public/vendor/hls.min.js` hls.js 1.5.17
- `public/manifest.webmanifest` 鍙€屾坊鍔犲埌涓诲睆骞曘€�
- `shots/` 楠岃瘉鎴浘锛坄date16_*` 涓� 16 澶╄禌绋嬩笌鑵捐琛ラ綈鍦烘鎴浘锛�
- `test_proxy.mjs` / `shot.mjs` / `shot_stats.mjs` 鑷祴涓庢埅鍥捐剼鏈�

## 宸茬煡杈圭晫

- 婧愬彧鍦ㄦ瘮璧涚洿鎾椂娈靛嚭鐜帮紝鏈紑璧�/宸茬粨鏉熺珯鐐硅繑鍥炵┖鍒楄〃锛涘紑璧涘悗鐐广€屽埛鏂般€嶆垨閲嶆柊杩涘叆鍗冲彲
- 涓埆姣旇禌绔欑偣鏈韩鏃犳簮锛�8 鏉＄嚎璺腑 3 鏉″彲鐢ㄥ睘姝ｅ父锛�
- paps 绫荤嚎璺渶瑕� Chrome锛涙病瑁� Chrome 鏃惰繖鍑犳潯浼氭樉绀恒€屼笉鍙敤銆嶏紝鍏朵綑绾胯矾鐓у父鎾斁
- 鑵捐琛ラ綈鍦烘娌℃湁绔欑偣绾胯矾锛岃吘璁棤 `liveId` 鏃朵粎鍓╁挭鍜曞畼鏂圭嚎璺紙鏃犲挭鍜曞尮閰嶆椂鏄剧ず銆岀嚎璺笉鍙敤锛岀◢鍚庨噸璇曘€嶏級
- 姣斿垎鏉ヨ嚜鑵捐璧涚▼缂撳瓨锛�10 鍒嗛挓锛夛紱绔欑偣鍦烘鑻ュ湪鑵捐璧涚▼琛ㄤ腑鍖归厤涓嶅埌锛屽垯鍗＄墖涓嶆樉绀烘瘮鍒�
- 12-25 NBA 鏃犳璧涳紙鑵捐褰撴棩鍙湁銆岀簿褰╁洖椤俱€嶏級锛岃鏃ヤ笉鍑虹幇鍦� NBA 鏃ユ湡鏍忥紱01-01 涔嬪悗鐨勮禌绋嬪皻鏈斁鍑�

## 鎶€鏈粺璁＄晫闈紙铏庢墤椋庯紝v1.6 鏂板锛�

- 鏁版嵁婧愪笉鍙橈細`/api/box` 鈫� ESPN summary銆俙server.mjs` 鐨� `getBox` 鎵╁睍杩斿洖锛歚linescores` 姣忚妭姣斿垎銆乣scoring` 寰楀垎璧板娍锛堜粎淇濈暀姣斿垎鍙樺寲鐨� scoringPlay锛夈€乣dnp` 鏈嚭鍦哄悕鍗曘€乣leaders` 鏈満寰楀垎/绡澘/鍔╂敾鐜嬨€乣record` 鎴樼哗銆乣venue`銆�
- 鍓嶇 `renderBox(j)` 閲嶅啓涓烘祬鑹插崱鐗囧竷灞€锛坄public/app.js` + `public/style.css` 鐨� `.hp-*` 鏍峰紡锛夛細
  - 娣辫壊姣斿垎鍖猴細瀹㈤槦锛堝乏锛�/ 涓婚槦锛堝彸锛夛紝涓棿姣斿垎銆佺姸鎬侊紙宸茬粨鏉� / 杩涜涓风N鑺傦級銆佹棩鏈熸椂闂�
  - 鑺傛瘮鍒嗚〃锛堢1-4鑺� + 鍔犳椂 + 鎬诲垎锛�
- 鏃犲緱鍒嗚蛋鍔垮浘锛坴1.6 鎸夎姹傜Щ闄わ紝`/api/box` 鐨� `scoring` 瀛楁淇濈暀锛�
  - 涓ら槦鐞冨憳琛細鐞冨憳锛堝ご鍍�/鍏堝彂/浣嶇疆锛屽乏渚у浐瀹氬垪锛夈€佹椂闂淬€佸緱鍒嗐€佺鏉裤€佸姪鏀汇€佹姇绡€佷笁鍒嗐€佺綒鐞冦€佹姠鏂€佺洊甯姐€佸け璇€佺姱瑙勩€伮憋紱鍚€昏琛屼笌鍛戒腑鐜囪锛沗<details>` 鍒楀嚭鏈満鏈嚭鍦虹悆鍛�
  - 鐞冨憳PK锛氫袱闃熷緱鍒嗘渶楂樼悆鍛樺姣旓紙寰楀垎/绡澘/鍔╂敾/鎶曠/涓夊垎锛屾钃濆弻鍚戞潯锛�
  - 鏈満鏁版嵁鐜嬶細寰楀垎/绡澘/鍔╂敾涓夐」鍏ㄥ満鏈€楂�
  - 鐞冮槦缁熻锛氬緱鍒嗐€佺鏉裤€佸姪鏀汇€佹姇绡�/涓夊垎/缃氱悆鍛戒腑鐜囥€佹姠鏂€佺洊甯姐€佸け璇€佺姱瑙� 鍙屽悜瀵规瘮鏉�
- 鐩存挱涓瘮璧涙瘡 5 绉掗潤榛樺埛鏂颁竴娆★紙`BOX_POLL_MS=5000`锛岄€掑綊 setTimeout 涓嶅彔鍔犺姹傦紱闅愯棌椤甸潰鏆傚仠锛涗笉闂儊銆佷笉閲嶇疆婊氬姩浣嶇疆锛涙瘮璧涚粨鏉熻嚜鍔ㄥ仠姝級锛沗stats-open` 鏃跺簳閮ㄧ嚎璺潯闅愯棌銆�
- 杈圭晫锛氭姇绡儹鍥炬湭瀹炵幇锛圗SPN summary 鏃犲彲闈犲嚭鎵嬪潗鏍囷級锛汣BA/WCBA 鎶€鏈粺璁＄敱 v1.7 鎺ュ叆鐞冩帰鏁版嵁銆�
- 楠岃瘉锛�1280脳950 妗岄潰 / 390脳844 鎵嬫満锛宍shots/hp_desktop_1..4.png`銆乣shots/hp_mobile_1..4.png`锛�2026-12-17锛屽嚡灏旂壒浜� 119:114 濂囨墠锛夈€�

## WCBA 瀹樻柟绾胯矾琛ラ綈锛坴1.6锛�

- 绔欑偣 134634 鍖椾含鍖楁苯 vs 绂忓缓閲戠 鐨� 3 鏉°€岀嚎璺疌5銆嶅叏鏄� `rrty-sound.hunbiad.cn/rrty/hd-zh-2-3958971_gqzm.m3u8` 403锛圕DN 灏佺锛夛紝鍘熸湁鍖归厤閫昏緫鎵撲笉涓挭鍜曞満娆★紝瀵艰嚧鍙墿 3 鏉′笉鍙敤绾�
- 淇鍚� `officialLines` 鍛戒腑鍜挄鍦烘 120000600507锛宭iveList 鍙栥€岃禌鍦哄師澹般€嶏紙pID 970205869锛夛紝鍖垮悕鍗冲彲鍑烘祦锛�720p锛夛紝`/api/streams?id=134634` 棣栨潯鍗� `鍜挄瀹樻柟 路 璧涘満鍘熷０ ok`
- 鍚屼竴鍦烘鑵捐 `100343:2318124` 鏃� `liveId`锛堟樉绀恒€岃吘璁棤璇ュ満鐩存挱ID銆嶏級锛涘挭鍜曞瑙ｈ/澶氳瑙掔嚎璺紙CBA 鍦烘 1鈥�4 鏉★級闅� liveList 涓€璧峰睍寮€

## 澶氳仈璧涙妧鏈粺璁★紙v1.7 鏂板锛�

- 鏁版嵁婧愯矾鐢憋細`getBox(id, override)` 璇诲彇 `findGameMeta(id)` 鐨勮仈璧涢敭锛坄nba` 鈫� ESPN锛沗cba` / `wcba` 鈫� 鐞冩帰锛�
- 鐞冩帰/鏂扮悆浣撹偛锛坄titan007.com`锛変笉鑳界洿杩烇紙Node/curl 琚柇锛夛紝缁熶竴璧版湰鏈烘棤澶� Chrome锛圕DP 9334锛夊湪椤甸潰婧愬唴 `fetch`锛�
  - 璧涚▼锛歚https://zq.titan007.com/jsData/matchResult/26-27/l{SclassID}_1_2026_12.js`锛堟湀搴� JS锛宍arrTeam` + `arrData`锛屽惈 `matchID / 涓婚槦ID / 瀹㈤槦ID / 涓诲垎 / 瀹㈠垎`锛夛紝鎸夐槦鍚嶇浉浼煎害 + 鏃ユ湡鍖归厤
  - 鎶€鏈粺璁★細`https://zq.titan007.com/jsData/tech/{id[0]}/{id[1:3]}/{id}.js`锛堝 `743701` 鈫� `/jsData/tech/7/43/743701.js`锛夛紝瑙ｆ瀽 `twoData` 涓袱闃熺悆鍛樿锛堝彿鐮併€佷綅缃€佸鍚嶃€佹椂闂淬€佸緱鍒嗐€佺鏉裤€佸姪鏀汇€佹姇绡€佷笁鍒嗐€佺綒鐞冦€佹姠鏂€佺洊甯姐€佸け璇€佺姱瑙勶級涓庢€昏/鍛戒腑鐜囪
- 鑱旇禌 SclassID锛欳BA = 5锛學CBA = 36
- 杩斿洖瀛楁涓� ESPN 鐗堜竴鑷达紙`teams / athletes / teamStats / leaders / linescores`锛夛紝`sport="cba"`锛沗league` 鍥炴樉鍓嶇鏍囬
- 鍓嶇锛歚renderBox` 鑷姩閫傞厤鏃� `linescores`锛堢悆鎺㈡棤鑺傛瘮鍒嗭紝鑺傛瘮鍒嗚〃闅愯棌锛夛紱CBA 鏍囬鏄剧ず銆屼富闃� vs 瀹㈤槦 路 CBA銆�
- 瀹炴祴 12-17锛欳BA `133979` 绂忓缓鏅嬫睙 82:98 鍖椾含鎺ц偂锛堜袱闃� 10 浜虹悆鍛樿〃 + 14 椤圭悆闃熺粺璁� + 鐞冨憳PK + 鏁版嵁鐜嬶級锛沇CBA `134634` 杩斿洖銆岃鍦烘殏鏃犵悆鍛樻妧鏈粺璁°€�
- 銆岀鐞冪患鍚堛€峊ab 涓� `/api/games?key=misc` 宸茬Щ闄わ紙绔欑偣 `/match/4/live` 鏃犳湁鏁堝唴瀹癸級

## 瀹炴椂姣斿垎椤碉紙v1.8 鏂板锛�

- 椤堕儴 Tab 绗� 1 浣嶆柊澧炪€屽疄鏃舵瘮鍒嗐€嶏紙榛樿鎵撳紑锛夛細`#live-view` 灞曠ず浠婃棩鍙婅繘琛屼腑鐨� NBA/CBA/WCBA 鍏ㄩ儴鍦烘
- 涓夋鍒嗙粍锛氱洿鎾腑锛堢孩鐐广€佸疄鏃舵瘮鍒嗐€乣鐩存挱涓� 路 绗琋鑺俙銆佺偣鍑昏鐪嬶級鈫� 鏈紑濮� 鈫� 宸茬粨鏉燂紙姣斿垎銆佺偣鍑荤湅鎶€鏈粺璁★級
- 姣� 5 绉掗潤榛樿疆璇� `/api/live`锛氭瘮鍒嗗彉鍖栨椂鏁磋鍔� `.bump`锛堝垎鏁板脊璺抽珮浜� 0.9s锛夛紝涓嶆暣椤甸噸缁樸€佷笉闂睆锛涘彸涓婅鏄剧ず銆屾洿鏂颁簬 HH:MM:SS 路 姣� 5 绉掕嚜鍔ㄥ埛鏂般€�
- 鐩存挱涓崱鐗囩偣寮€ 鈫� 鎾斁灞傦紱宸茬粨鏉熷崱鐗囩偣寮€ 鈫� 鎶€鏈粺璁★紙CBA 璧扮悆鎺紝NBA 璧� ESPN锛�
- 楠岃瘉鎴浘锛歚shots/live_desktop.png`銆乣shots/live_desktop_cba.png`銆乣shots/live_mobile.png`


## 鎶€鏈粺璁″疄鏃跺悓姝ワ紙v1.9锛�

- 杞锛氭妧鏈粺璁￠潰鏉垮湪姣旇禌杩涜涓瘡 5 绉掗潤榛樺埛鏂帮紙`BOX_POLL_MS = 5000`锛岄€掑綊 `setTimeout`锛屼笂涓€娆¤繑鍥炲悗鎵嶆帓涓嬩竴娆★紝涓嶅彔鍔犺姹傦紱`document.hidden` 鏃惰烦杩囷紱鍒囪蛋椤电/鍏抽棴鎾斁灞傛竻瀹氭椂鍣紱姣旇禌缁撴潫锛坄state=post`锛夎嚜鍔ㄥ仠锛�
- 瑙﹀彂鏉′欢锛氭湇鍔＄杩斿洖 `state=in`锛屾垨褰撳墠閫変腑鐨勫満娆″湪璧涚▼閲屼负鐩存挱涓紙`live/status=live`锛夆€斺€斿紑璧涘垵鏈熺粺璁″皻鏈敓鎴愭椂涔熶細鎸佺画杞锛屽嚭鏁版嵁鍗虫樉绀恒€佺粨鏉熷嵆鍋�
- 鏈嶅姟绔紦瀛橈細鐩存挱鍦烘鐨� `/api/box` 缂撳瓨 3 绉掞紙NBA/ESPN 涓� CBA/鐞冩帰涓€鑷达級锛岄潪鐩存挱鍦烘 30 绉掞紱鍓嶇璇锋眰甯� `&_=Date.now()`锛屽搷搴� `Cache-Control: no-store`锛屼笉浼氳娴忚鍣ㄧ紦瀛樻尅浣�
- CBA/WCBA 鐩存挱鎬侊細`titanBox` 鎸夎禌绋嬮噷鐨勫満娆＄姸鎬佽繑鍥� `state:in`銆乣status:"杩涜涓�"`銆乣period`锛堝彇璧涚▼ `quarter`锛夛紝姣斿垎澶撮儴浼樺厛鐢ㄨ禌绋嬪疄鏃舵瘮鍒嗭紙`homeScore/awayScore`锛夛紝涓庢妧鏈粺璁℃潵鑷悓涓€鍦烘锛涙妧鏈粺璁＄悆鍛樻暟鎹彇鐞冩帰 `tech/{id}.js`锛岀敱鐞冩帰鍦ㄦ瘮璧涗腑鏇存柊
- NBA锛欵SPN summary 鐨� `state/period/displayClock` 鐩存帴椹卞姩澶撮儴銆岃繘琛屼腑 路 绗琋鑺� mm:ss銆嶄笌涓ら槦姣斿垎銆佺悆鍛樿〃銆佺悆闃熷姣斻€佺悆鍛楶K銆佹湰鍦烘暟鎹帇鐨勬暣鍧楀埛鏂�
- 瀹炴椂姣斿垎鐪嬫澘杞鍚屾鏀逛负 5 绉掞紙`/api/live`锛�
- 瀹炴祴锛堟棤澶� Chrome锛�2026-12-17 21:50锛夛細瀵� `/api/box?id=133979` 寮哄埗鏍囪鐩存挱鎬佸悗锛�4 绉掑唴 1 娆¤姹� 鈫� 15 绉掓椂 3 娆★紙5 绉掕妭濂忥級鈫� 妯℃嫙缁撴潫鏍囪鍚庡畾鏃跺櫒娓呯┖銆佷笉鍐嶈姹傦紱鍒锋柊杩囩▼涓潰鏉� `scrollTop=300` 淇濇寔涓嶅彉銆�24 琛岀悆鍛樿〃姝ｅ父娓叉煋


## 娴呰壊璧涚▼鑿滃崟椤碉紙v2.0 鏂板锛�

- 鑱旇禌椤碉紙NBA / CBA / 鐢风浜氭床鏉� / 濂ヨ繍鐢风 / 鐢风涓栭敠璧涳級鏀逛负 ESPN銆孏ames & Scores銆嶉鏍肩殑娴呰壊椤甸潰锛歚#menu-view`锛屽ぇ鏍囬 `NBA GAMES & SCORES`锛堟寜鑱旇禌鍒囨崲锛夛紝鐧借壊宸ュ叿鏉� + 鐧藉簳姣斿垎鍗★紙宸︿晶涓诲崱 + 鍙充晶鏁版嵁鏍忥級锛岄€変腑鑿滃崟椤垫椂 `main.menu-mode` 鍏ㄥ閾哄簳
- 宸ュ叿鏉★細鏈堜唤涓嬫媺锛坄#m-month`锛�16 澶╃獥鍙ｅ唴鎵€鏈夋湀浠斤紝鍒囨崲鍗宠烦鍒拌鏈堥涓湁璧涚▼鐨勬棩鏈燂級锛涘懆鏃鍛ㄥ叚 7 澶╂棩鏈熸潯锛坄#date-bar`锛岀獥鍙ｅ唴鍙偣锛屽叾浠� disabled锛岄€変腑涓嬪垝绾匡紝鏈夎禌绋嬬偣閲戠偣锛屼粖澶╂湁鏍囪锛夛紱`闅愯棌姣斿垎` 寮€鍏筹紙`#hide-scores`锛屾寔涔呭寲 `localStorage.hideScores`锛岄殣钘忔瘮鍒�/鎴樼哗/鏁版嵁鏍忔暟鍊硷級
- 鍗＄墖锛氬闃燂紙宸︼紝logo + 闃熷悕 + 鎴樼哗锛夆€� 涓棿姣斿垎 + 鐘舵€侊紙鐩存挱涓孩鐐� + `绗琋鑺� mm:ss`锛屽凡缁撴潫锛屾垨鏈紑璧� + 鏃ユ湡 + 寮€璧涙椂闂达級鈥� 涓婚槦锛堝彸锛夛紱涓嬫柟銆屸柖 瑙傜湅銆嶃€屾妧鏈粺璁°€嶏紱搴曢儴銆屸棌 鐩存挱婧� 路 鍜挄 / 鑵捐浣撹偛銆嶏紱鏈紑璧涙椂瑙傜湅鎸夐挳缃伆锛涚偣鎸夐挳鎴栧崱鐗囩┖鐧藉杩涘叆鎾斁灞傚搴旈〉绛�
- 鍙充晶鏁版嵁鏍忥細`璧涘棰嗗厛`锛堟湭寮€璧涳細ESPN 鐞冮槦璧涘鍦哄潎寰楀垎鐜� PPG/RPG/APG锛屽惈澶村儚/鍙风爜/浣嶇疆锛夋垨 `鏈満涔嬫槦`锛堣繘琛屼腑/宸茬粨鏉燂細`/api/box` 涓ら槦寰楀垎鏈€楂樼悆鍛� 寰楀垎/绡澘/鍔╂敾锛夛紱4 璺苟鍙戞噿鍔犺浇锛屽姞杞戒腑鏄剧ず楠ㄦ灦灞忥紱CBA/WCBA 鏈紑璧涙棤鏁版嵁鏃惰嚜鍔ㄦ敹璧峰彸鏍忋€佸崱鐗囧崟鍒�
- 鏈嶅姟绔柊澧烇細
  - `GET /api/day?key=nba&date=YYYY-MM-DD` 鈫� 璇ユ棩鍗＄墖鏁版嵁锛坄state` pre/in/post銆乣detail`銆乣homeLogo/awayLogo`銆乣homeRecord/awayRecord`銆丒SPN 姣斿垎涓庣姸鎬侊紱ESPN 鎸夌編涓滄棩鏈熷綊妗ｏ紝鑷姩鎺㈡祴 D-1/D/D+1 涓夊ぉ姣斿垎鏉垮苟鎸変富瀹㈤槦閰嶅锛涜繑鍥� 16 澶╃獥鍙� `window.start/end`锛�
  - `GET /api/seasonleaders?abbrs=OKC,CHA` 鈫� 涓ら槦璧涘棰嗗厛锛圗SPN core `teams/{id}/leaders` 鐨� pointsPerGame 姒滈 鈫� athlete + statistics锛�10 鍒嗛挓缂撳瓨锛�
  - `/api/box`锛圗SPN锛夎繍鍔ㄥ憳琛ュ厖 `jersey` 瀛楁锛圕BA 鐞冩帰鐗堝悓鏍峰甫鍙风爜锛�
- 瀹氭椂锛氳彍鍗曢〉姣� 15 绉掗潤榛樺埛鏂� `/api/day`锛涢《閮ㄥ埛鏂版寜閽寜褰撳墠椤电鍒锋柊锛沗/api/games` 浠嶄緵瀹炴椂姣斿垎/缁熻/鐩存挱椤典笌鏃ユ湡鏉¤鏁颁娇鐢�
- 楠岃瘉鎴浘锛歚shots/menu_today_desktop.png`銆乣shots/menu_pregame_desktop.png`銆乣shots/menu_today_mobile.png`銆乣shots/menu_hide_scores_desktop.png`銆乣shots/menu_cba_desktop.png`銆乣shots/menu_open_stats.png`


## 鐢昏川浼樺厛涓庢祦鐣呭害锛坴2.1 鏂板锛�

- **鍊欓€夌敾璐ㄦ帰娴�**锛坄server.mjs`锛夛細`probe()` 鎴愬姛鍚庡啀瑙ｆ瀽鐢昏川鈥斺€�
  - 涓绘竻鍗曪細璇绘墍鏈� `#EXT-X-STREAM-INF` 鐨� `RESOLUTION` / `BANDWIDTH`锛屽彇鏈€楂樻。锛�
  - 濯掍綋娓呭崟锛氬彇棣栦釜鍒嗙墖鍓� 512KB锛圧ange锛夛紝鍦� H.264 Annex-B 閲屾壘 SPS NAL锛坱ype 7锛夛紝鍘婚槻绔炰簤瀛楄妭鍚庢寜 exp-golomb 瑙ｅ嚭 `pic_width_in_mbs` / `pic_height_in_map_units` 涓庤鍓紝寰楀埌鐪熷疄 `width 脳 height`锛堝姞瀵嗘祦/ fMP4 璺宠繃锛屼氦缁欐挱鏀惧櫒鏄剧ず锛夛紱
  - 鍊欓€夊瓧娈垫柊澧� `width / height / kbps`锛岃姱鐗囨樉绀� `1080p 1957ms`锛宼ooltip 甯� `1920脳1080 路 kbps`銆�
- **鑷姩閫夌嚎鎸夌敾璐ㄦ帓搴�**锛歚ok 浼樺厛 鈫� 鍒嗚鲸鐜�/鐮佺巼闄嶅簭锛坔eight脳10000+kbps锛夆啋 瀹樻柟绾胯矾 鈫� 寤惰繜`锛涘疄娴� 134393/134394 鑷姩閫変腑 `绾胯矾X(鍘熷０)1`锛�1920脳1080锛夛紝姝ゅ墠鎸夊欢杩熸帓浼氳惤鍒� 720p 鐨� paps 绾裤€�
- **鎾斁鍣� Hls 閰嶇疆**锛坄playIndex`锛夛細`maxBufferLength 60`銆乣maxMaxBufferLength 120`銆乣maxBufferSize 90MB`銆乣backBufferLength 30`銆乣liveSyncDurationCount 3`銆乣liveMaxLatencyDurationCount 8`銆乣startFragPrefetch`銆乣testBandwidth:false`锛堣烦杩囪捣鎾祴閫燂紝鐩存帴鎸夋渶楂樻。璧锋挱锛夈€乣abrEwmaDefaultEstimate 12Mbps`銆乣abrBandWidthFactor 0.95`銆乣fragLoadingMaxRetry 4`銆�
- **娓呮櫚搴﹂€夋嫨**锛氬鐮佺巼涓绘竻鍗曟椂 `#p-quality` 鍙樹负涓嬫媺锛坄鏈€楂橈紙1080p 路 xxxkbps锛塦 / `鑷姩` / 鍚勬。锛夛紝鍋忓ソ瀛� `localStorage.qpref`锛岄粯璁ら攣瀹氭渶楂樻。锛涘崟鐮佺巼娴侀殣钘忎笅鎷夛紝鍒嗚鲸鐜囧苟鍏ョ姸鎬佽 `姝ｅ湪鎾斁锛氱嚎璺悕 路 1080p锛坴ia锛塦锛宍title` 鏄剧ず `褰撳墠鐢昏川 1920脳1080`銆�
- **鍗￠】鑷檷妗�**锛氶攣瀹氶珮鐢昏川鏃惰嫢 `video` 鎸佺画 `waiting` 鈮�3.5 绉掞紝鑷姩鍒囧洖鑷€傚簲锛坄hls.currentLevel=-1`锛宍qpref=auto`锛岀姸鎬佹彁绀恒€岀綉缁滄尝鍔紝宸茶嚜鍔ㄥ垏鍒拌嚜閫傚簲鐢昏川銆嶏級锛屾仮澶嶆祦鐣呬紭鍏堬紱`playing` 浜嬩欢娓呮帀璁℃椂鍣ㄣ€�
- **HLS 浠ｇ悊娴佸紡杞彂**锛氬獟浣撳垎鐗囨敼涓鸿竟鏀惰竟鍙戯紙ReadableStream 鈫� `res.write` + drain 鑳屽帇锛夛紝涓嶅啀鏁存缂撳啿锛沗Cache-Control: public, max-age=60`锛堝垎鐗囦笉鍙彉锛岄噸璇�/鍥炵湅涓嶅洖婧愶級锛沗Accept-Encoding: identity` 閬垮厤瑙ｅ帇寮€閿€锛涘鎴风鏂紑鍗� abort 涓婃父锛涙挱鏀惧垪琛ㄤ粛 `no-store` 骞舵敼鍐� URI銆�
- 瀹炴祴锛堟棤澶� Chrome CDP锛�2026-12-18 10:33锛夛細鎵撳紑浠婃棩 NBA 鐩存挱 鈫� 鑷姩 `绾胯矾X(鍘熷０)1 路 1080p锛�88player锛塦锛宍video.videoWidth脳videoHeight = 1920脳1080`锛宍readyState 4`锛宍paused=false`锛宍buffered 0鈥�10s`锛宍hls.bandwidthEstimate` 64鈥�169 Mbps锛涙埅鍥� `shots/quality_live_desktop.png`銆�
- 闄愬埗锛歱aps 绯荤嚎璺紙M鈶�/Q鈶わ級鍒嗙墖涓哄姞瀵嗘垨涓嶅甫 SPS 鍙淇℃伅鏃舵棤娉曢潤鎬佹帰娴嬪垎杈ㄧ巼锛屾寜鍘熷欢杩熸帓鍦ㄥ凡鎺㈡祴绾胯矾涔嬪悗锛屼粛鍙墜鍔ㄧ偣閫夈€�

## 鏃ュ巻寮瑰眰涓庣悆鍛樿祫鏂欏崱锛坴2.2 鏂板锛�

- **ESPN 椋庢牸鏈堝巻**锛氬伐鍏锋潯宸︿晶鏈堜唤鎸夐挳 `#m-month-btn`锛坄2026骞�12鏈坄 + 鏃ュ巻鍥炬爣 + 鈻撅級鐐瑰嚮寮瑰嚭 `#m-cal-pop` 娴眰鈥斺€旈《閮� `鈥� 2026骞�12鏈� 鈥篳 涓� `TODAY`锛涘懆鏍囬 鍛ㄦ棩~鍛ㄥ叚锛�7 鍒楃綉鏍硷紝姣忔牸涓婃柟灏忓彿鏃ユ湡鏁板瓧锛屼笅鏂硅鏃ュ満娆℃暟澶у彿绮椾綋 + `GAMES`锛堟棤璧涚▼鍙樉绀烘棩鏈燂紝鐏拌壊锛涚獥鍙� 卤45 澶╁绂佺敤锛夛紱閫変腑鏃ラ粦搴曠櫧瀛楋紝浠婂ぉ閲戣壊灏忔爣璁帮紱鐐规棩鏈熷叧闂诞灞傚苟鍒囨崲 `state.date` 鍔犺浇璇ユ棩锛沗鈥�/鈥篳 缈绘湀閲嶆柊鎷� `/api/calendar`锛涚偣娴眰澶�/Esc 鍏抽棴锛涙墜鏈虹娴眰 fixed 灞呬腑锛堝 `min(94vw,392px)`锛屾渶澶ч珮 76vh 鍙粴锛�
- 鏃ユ湡鏉″彲鎿嶄綔鑼冨洿鐢� 16 澶╂墿涓� **浠婂ぉ 卤45 澶�**锛坄menuWindow()`锛夛紝鏈嶅姟绔� `/api/games` 浠嶄负 16 澶╃獥鍙ｏ紱绐楀彛澶栫殑 NBA / CBA 鍦烘鐢� `/api/day` 鎸夐渶浠� ESPN scoreboard / 鑵捐鏈堣禌绋嬫媺鍙栧苟鍚堝苟 88kanqiu 涓昏禌绋嬶紝鍚槦鏍囥€佹垬缁┿€佺姸鎬�
- **鐞冨憳璧勬枡鍗�**锛歚#player-card` 瑕嗙洊灞傦紙`z-index:90`锛夛紝鐐瑰嚮鎶€鏈粺璁￠噷浠绘剰鐞冨憳鍚�/澶村儚锛堜袱闃熺悆鍛樿〃銆佺悆鍛� PK銆佹湰鍦烘暟鎹帇銆佹湰鍦轰箣鏄熻禌瀛ｉ鍏堬級寮瑰嚭锛�
  - 椤堕儴闃熻壊娓愬彉锛堥槦鏍囪壊 `team.color` + 鏆楄壊锛�+ 闃熸爣姘村嵃锛屽乏渚у鍚嶄袱琛岋紙鍚�/濮撴垨涓枃鍚嶏級銆佹爣绛撅紙`CBA / WCBA 鐞冨憳` 鎴栫悆闃熺缉鍐欙級銆乣浣嶇疆 路 #鍙风爜 路 鐞冮槦`銆乣韬珮 路 浣撻噸 路 骞撮緞`
  - 鐧藉崱鍙犲帇澶村浘锛氳禌瀛ｆ爣绛俱€佸洓澶ф暟锛堝緱鍒�/绡澘/鍔╂敾/FG%锛夈€佽祫鏂欐牸锛圢BA锛氬ぇ瀛�/鍑虹敓鍦�/閫夌/鏂扮璧涘/骞磋祫锛汣BA锛氱悆闃�/浣嶇疆/鍑虹敓鏃ユ湡锛夈€佸簳閮ㄣ€岃禌瀛ｅ钩鍧囥€嶈〃锛圙P/涓婂満鏃堕棿/寰楀垎/绡澘/鍔╂敾/STL锛�
  - 鍔犺浇涓棆杞彁绀恒€佸け璐ュ彲閲嶈瘯銆佺偣鑳屾櫙鎴� `鉁昤 鎴� Esc 鍏抽棴
  - 绐楀彛澶栬彍鍗曞満娆＄偣銆岃鐪嬨€嶈嚜鍔ㄦ敼涓烘墦寮€銆屾妧鏈粺璁°€嶏紙鏃犵洿鎾簮锛夛紝绐楀彛鍐呯淮鎸佸師閫昏緫
- 楠岃瘉鎴浘锛歚shots/cal_desktop.png`锛堟湀鍘嗭級銆乣shots/cal_desktop_day.png`锛堥€� 12-14 绐楀彛澶� NBA 鏃ワ級銆乣shots/cal_mobile.png`銆乣shots/pc_desktop.png`锛圢BA 璧勬枡鍗★級銆乣shots/pc_cba.png`锛圕BA 璧勬枡鍗★級
- 鍥炲綊锛圕DP锛夛細`/api/calendar?key=nba&month=2026-12` 鈫� 13 澶╂湁璧涚▼锛涚偣 12-14 鈫� 6 鍦猴紱`nba-401910098` 璧勬枡 `28` 浜猴紱CBA 绐楀彛澶� `tc-100008-100110647`锛�12-10锛塷verride 鍚� `26` 浜猴紱绐楀彛鍐� `134394` 鐐硅鐪嬩粛杩涖€岀洿鎾€嶉〉绛�

## 鏃ュ巻淇 + 绉婚櫎瀹炴椂姣斿垎椤碉紙v2.3锛�

- **鏃ュ巻鍦烘淇**锛歚getCalendar` 瀵圭獥鍙ｅ NBA 鏃ユ湡鍘熷厛鎸夈€孍SPN 缇庝笢鏃ユ湡 = 鍖椾含鏃ユ湡銆嶈繃婊わ紝婕忔帀鍏ㄩ儴璺ㄦ棩鍑屾櫒鍦猴紙缇庝笢鏅氶棿 = 鍖椾含娆℃棩鏃╀笂锛夛紝瀵艰嚧 1 鏈堝ぇ閮ㄥ垎鏃ユ湡鏃犳爣璁般€傛敼涓猴細瀵规湰椤垫湀浠藉唴姣忎釜绐楀彛澶栧寳浜棩鏈� D锛屾媺缇庝笢 D-1 涓� D 涓ゅぉ鐨� ESPN scoreboard锛屾寜浜嬩欢 `bjDate` 褰掓《璁℃暟锛坄mapLimit 6` 骞跺彂锛屽悓涓€鏌ヨ鍙媺涓€娆★級锛岀獥鍙ｅ唴鏃ユ湡缁х画鐢� `/api/games` 璁℃暟锛汣BA 鏈堝巻涓嶅彉锛堣吘璁湀璧涚▼宸叉寜鍖椾含鏃ユ湡锛夈€傚疄娴� `2026-12` NBA 28 澶╂湁璧涳紙12-10銆�12-25 鐪熷疄鏃犺禌锛屼笌 `/api/day` 涓€鑷达級銆乣2027-01` 31 澶╁叏閮ㄦ湁鏁帮紙01-05:6銆�01-10:6銆�01-17:7銆�01-20:7 涓� `/api/day` 閫愭棩涓€鑷达級锛汣BA 12 鏈� 31 澶╂湁鏁帮紙12-10:7銆�12-14:6銆�12-17:4 涓€鑷达級銆�
- **绉婚櫎瀹炴椂姣斿垎椤�**锛氶《閮ㄥ鑸幓鎺夈€屽疄鏃舵瘮鍒嗐€嶏紙`TABS` 绗竴椤癸級锛屽垹闄� `#live-view` 鍖哄潡鍙� `loadLive/scoreSig/liveRowHtml/renderLive/liveState`銆�5 绉掕疆璇€€佸埛鏂板垎鏀紱鏈嶅姟绔垹闄� `/api/live` 璺敱锛涢粯璁ら〉鏀逛负 NBA 璧涚▼鑿滃崟锛坄state.tab='nba'`锛屽垵濮嬪寲鐩存帴 `loadGames()`锛夈€傝彍鍗曢〉 15 绉掕嚜鍔ㄥ埛鏂般€侀《閮ㄥ埛鏂版寜閽€佺洿鎾�/缁熻/鎾斁灞傞€昏緫涓嶅彉銆�
- 楠岃瘉鎴浘锛歚shots/cal_fixed_desktop.png`锛�12 鏈堟棩鍘� 28 澶╂湁鏁帮級銆乣shots/home_desktop.png`銆乣shots/home_mobile.png`锛堥粯璁� NBA 椤碉紝鏃犲疄鏃舵瘮鍒� Tab锛夛紱鏈嶅姟绔� PID 27900锛岀鍙� 5178銆�

## 瓒崇悆鏉垮潡锛坴2.4 鏂板锛�

- **鍏ュ彛**锛氶《閮ㄥ鑸湪 CBA 涔嬪悗鏂板銆岃冻鐞冦€峊ab锛坄TABS key='soccer'`锛夛紱椤靛唴鑱旇禌鏉� `#league-bar` 涓冧釜鐑棬鑱旇禌锛氳嫳瓒� `fb-epl`銆佽タ鐢� `fb-laliga`銆佷腑瓒� `fb-csl`銆佸痉鐢� `fb-bundesliga`銆佹鍐� `fb-ucl`銆佷笘鐣屾澂 `fb-world`銆佹娲叉澂 `fb-euro`锛坄SOCCER_LEAGUES` / 鏈嶅姟绔� `SOCCER` 琛級銆�
- **甯冨眬**锛氫笌绡悆鑿滃崟椤靛畬鍏ㄥ悓涓€濂楃粍浠讹紙娴呰壊 ESPN Games & Scores 椋庢牸锛夆€斺€旀爣棰� `PREMIER LEAGUE GAMES & SCORES` 绛夈€佹湀浠芥棩鍘嗗脊灞傘€佸懆鏃ユ湡鏉°€侀殣钘忔瘮鍒嗗紑鍏炽€佽禌绋嬪崱鐗囷紙闃熷窘/闃熷悕/鎴樼哗/寮€璧涙椂闂存垨姣斿垎/瑙傜湅+鎶€鏈粺璁℃寜閽�/鐩存挱婧愯锛夛紱鍙充晶鏍忔湭寮€璧涙樉绀�**鑱旇禌绉垎**锛堝墠 5 鍚嶏細绉垎/鍑€鑳滐紝ESPN standings锛夛紝宸茬粨鏉�/杩涜涓樉绀�**鏈満涔嬫槦**锛堜袱闃熷悇 1 浜猴細杩涚悆/鍔╂敾/灏勯棬锛屽彇 `/api/box` 鐨� `stars`锛夈€�
- **璧涚▼鏁版嵁**锛欵SPN soccer scoreboard 鎸夊寳浜棩鏈熼€愭棩鎷夊彇锛�16 澶╃獥鍙ｏ紝`mapLimit 6`锛夆啋 `/api/games?key=fb-*` 涓� `/api/day?key=fb-*&date=`銆備簨浠舵槧灏勶細`id=fb-{slug}-{espnId}`锛宍home/away` + `homeLogo/awayLogo` + `homeRecord/awayRecord`锛堟€绘垬缁╋級+ `homeScore/awayScore`锛堟湭寮€璧涗负绌猴級+ `state` + `detail`锛堜笂鍗婂満/涓嬪崐鍦�/涓満/鍔犳椂 + 鍒嗛挓锛夈€侲SPN scoreboard 鐨� `dates` 鍖洪棿鍙傛暟鏃犳晥锛堣繑鍥� 0锛夛紝蹇呴』閫愭棩璇锋眰銆�
- **鐩存挱婧愬尮閰�**锛�88kanqiu.tw 瓒崇悆鍒嗙被锛坄/match/8|9|14|7|12/live`锛変笌绡悆鐩稿悓鐨� `parseGames`锛屾寜銆屽寳浜棩鏈� + 寮€璧涙椂闂淬€嶆寕 `liveId`锛涘悓涓€鏃堕棿澶氬満鏃剁敤闃熷悕鍒悕琛� `SOC_CN`锛�88kanqiu 涓枃鍚� 鈫� ESPN 鑻辨枃鍚嶏紝鑻辫秴/瑗跨敳/寰风敳 56 鏀悆闃熷叏瑕嗙洊锛夌簿纭厤瀵癸紙濡� 12-19 鑻辫秴 23:00 涓夊満 鈫� 133301/133302/133303锛夈€傚墠绔� `openPlayer` 鎶� `state.selected.streamId = liveId`锛宍loadStreams`/`scheduleRefresh` 璧� `/api/streams?id={liveId}`锛堝師 88kanqiu 瑙ｆ瀽銆佹帰娲汇€佺敾璐ㄦ帰娴嬪叏閮ㄥ鐢級锛涙棤 `liveId` 鎴栨湭寮€璧涙椂銆岃鐪嬨€嶆寜閽鐢ㄣ€備腑瓒� 88kanqiu 椤甸潰褰撳墠鏃犲垪琛紝鏁呬腑瓒呮殏鏃� `liveId`銆�
- **鎶€鏈粺璁￠潰鏉�**锛坄renderSoccerBox`锛宍/api/box?id=fb-{slug}-{espnId}`锛夛細娣辫壊澶村浘锛堝/涓婚槦寰� + 姣斿垎 + 鐘舵€� + 鏃堕棿锛夆啋 **姣旇禌浜嬩欢**锛堝垎閽熴€佽繘鐞�/榛勭墝/绾㈢墝/鎹汉/鍏朵粬鍥炬爣銆佸師鏂囦簨浠躲€佸彸渚х悆闃熸爣绛撅紝鎸夊垎閽熷崌搴忥級鈫� **鐞冮槦缁熻**锛�12 椤瑰姣旀潯锛氭帶鐞冪巼銆佸皠闂ㄣ€佸皠姝ｃ€佸皠闂ㄨ浆鍖栫巼銆佷紶鐞冦€佷紶鐞冩垚鍔熺巼銆佷紶鐞冩垚鍔熺巼鍗犳瘮銆佽鐞冦€佺姱瑙勩€佽秺浣嶃€侀粍鐗屻€佺孩鐗屻€佹墤鏁戙€佺鎵戙€佽В鍥淬€佹姠鏂€佹嫤鎴瓑 ESPN 鎻愪緵椤癸級鈫� **鏈満涔嬫槦** 鈫� **涓ら槦鐞冨憳琛�**锛堣繘鐞�/鍔╂敾/灏勯棬/灏勬/鐘/榛勭墝/绾㈢墝/鎵戞晳锛岄鍙戝湪鍓嶏紝鎸夎繘鐞冮檷搴忥紱鐞冨憳鍚嶅彲鐐瑰紑璧勬枡鍗★紝澶嶇敤 `/api/player` ESPN 鎺ュ彛锛夈€�
- **鎺ュ彛**锛氭柊澧� `GET /api/soccer/standings?key=fb-*`锛圗SPN standings锛岀紦瀛� 600s锛夛紱`/api/box` id 姝ｅ垯鎵╁睍 `fb-[a-z0-9.]+-\d+`锛沗getCalendar?key=fb-*` 鎸� 88 鍦烘閫愭棩璁℃暟锛堟湀浠藉墠鍚庡悇澶氭媺 1 澶╀互瑕嗙洊鏃跺尯宸級銆�
- **楠岃瘉锛圕DP锛�2026-12-18 11:20锛�**锛氳冻鐞� Tab 鈫� 鑻辫秴榛樿 12-19锛�4 鍦猴紝鍙充晶銆岃仈璧涚Н鍒嗐€岮rsenal 34 / Man City 28 / Brighton 27 / Liverpool 26 / Brentford 25锛�12-15 宸茬粨鏉熷満 `Hull City 2-0 Tottenham Hotspur` 鈫� 浜嬩欢 19 鏉°€佺悆鍛� 40 琛屻€佺悆闃熷姣� 12 琛屻€佹湰鍦轰箣鏄� 2 浜猴紱寰风敳鍒囨崲 鈫� `BUNDESLIGA GAMES & SCORES`锛�5 鍦猴紱娆у啝/涓栫晫鏉� 鈫� 绌烘棩鎻愮ず銆岃繖涓€澶╂病鏈夎禌绋嬨€嶏紱鏈堝巻 12 鏈� 19 澶╂湁璧涳紙1銆�2銆�3鈥﹀潎鏈夋爣璁帮級锛涙埅鍥� `shots/soccer_epl_desktop.png`銆乣soccer_bundesliga_desktop.png`銆乣soccer_box_desktop.png/2/3`銆乣soccer_epl_mobile.png`銆乣soccer_box_mobile.png`銆乣soccer_cal_desktop.png`銆�
- 闄愬埗锛欵SPN 涓嶆彁渚涗腑鏂囬槦鍚�/浜哄悕锛堜繚鎸佽嫳鏂囷級锛涜冻鐞冦€岃鐪嬨€嶄粎鍦ㄦ湭鏉�/鐩存挱鍦烘涓� 88kanqiu 鏈夊搴� page 鏃跺彲鐢紙鍘嗗彶鍦烘 88kanqiu 涓嶄繚鐣欏垪琛紝鎸夐挳绂佺敤骞舵爣 `title="璇ュ満鏆傛棤鍙敤鐩存挱婧�"`锛夛紱瓒崇悆鏃犮€岃妭姣斿垎銆嶄笌銆岀悆鍛楶K銆嶅尯鍧楋紙瓒崇悆鏃犳姒傚康锛屾寜 Hupu 瓒崇悆缁熻涔犳儻鏀逛负浜嬩欢娴� + 鐞冨憳琛級锛汵BA 鐞冨憳璧勬枡鍗′粛璧� `/api/player?league=nba`锛岃冻鐞冪悆鍛樺悓鐞嗐€�


## 绡悆褰掔粍 + 瓒崇悆鐞冨憳璧勬枡鍗★紙v2.5锛�

- **椤堕儴涓ょ骇瀵艰埅**锛氶《鏍忔敼涓轰笁涓ぇ Tab 鈥斺€� `绡悆`锛坘ey `basket`锛夈€乣瓒崇悆`锛坘ey `soccer`锛夈€乣NBA鏁版嵁`锛坘ey `stats`锛夈€傜鐞� Tab 涓嬬敤鍘熸潵鐨� `#league-bar` 骞抽摵 5 涓鐞冭仈璧涳細NBA / CBA / 鐢风浜氭床鏉� / 濂ヨ繍鐢风 / 鐢风涓栭敠璧涳紱瓒崇悆 Tab 涓嬪钩閾� 7 涓冻鐞冭仈璧涳細鑻辫秴 / 瑗跨敳 / 涓秴 / 寰风敳 / 娆у啝 / 涓栫晫鏉� / 娆ф床鏉€傚垏澶� Tab 鍚庡悇璁板悇鐨勯€変腑鑱旇禌锛坄state.bleague` 榛樿 `nba`锛宍state.league` 榛樿 `fb-epl`锛夛紝`curKey()` 缁熶竴瑙ｆ瀽鎴愭帴鍙� key锛涙爣棰樼敱 `MENU_TITLES[state.bleague]` / `SOCCER_LEAGUES[].title` 鐢熸垚銆�
- **瓒崇悆鐞冨憳璧勬枡鍗�**锛歚/api/player` 鏂板 `league=soccer&key=fb-*` 鍒嗘敮 鈫� `espnSoccerPlayer(id, slug, key, name)`锛屾暟鎹彇 `https://site.web.api.espn.com/apis/common/v3/sports/soccer/{slug}/athletes/{id}`锛坄athlete` + `statsSummary`锛歋tarts-Substitute Appearances / Total Goals / Assists / Tackles / Saves / Clean Sheet / Goals Against锛夈€俙renderPlayerCard` 鏂板 soccer 鍒嗘敮锛氬ご閮� `{鑱旇禌鍚峿 鐞冨憳` 鏍囩銆佸洓椤规牳蹇冩暟鎹紙杩涚悆 / 鍔╂敾 / 棣栧彂 / 鎶㈡柇鎴栨墤鏁戯紝闂ㄥ皢鏄剧ず鎵戞晳锛夈€佽祫鏂欐牸锛堢悆闃� / 浣嶇疆 / 鍥界睄 / 鍑虹敓鏃ユ湡锛夈€佸簳閮ㄣ€岃禌瀛ｆ暟鎹€嶉€愯琛紱鍗＄墖澶撮儴閰嶈壊杩囨护杩囦寒闃熻壊锛堜寒搴� 鈮� 0.62 鐨勯槦鑹蹭涪寮冿紝鏀圭敤鍓壊鎴栨繁钃� `#1f3a68`锛屼慨姝ｇ儹鍒虹瓑鐧介槦澶村浘鐧藉瓧涓嶅彲瑙侀棶棰橈級銆�
- **淇**锛氭妧鏈粺璁￠潰鏉块噷鐐圭悆鍛樺悕鍘熸湰鐢� `/^tc-/` 鍒ゆ柇鑱旇禌锛屽鑷磋吘璁垪鐨� NBA 鍦烘锛坄tc-100000-*`锛夎褰撴垚 CBA 鍘� NFT 鐞冨憳搴撹€岀┖鍗★紱鏀逛负鎸� `eventId` 鏄惁浠� `titan-` 寮€澶村垽鏂紙CBA/WCBA 鐞冩帰鏁版嵁 vs NBA/WNBA ESPN锛夈€�
- **楠岃瘉锛圕DP锛�2026-12-18 11:28锛�**锛氶《鏍� `绡悆 / 瓒崇悆 / NBA鏁版嵁`锛涚鐞冭仈璧涙潯 5 椤归粯璁� NBA锛屽垏 CBA 鏍囬 `CBA GAMES & SCORES`锛岀敺绡簹娲叉澂 `FIBA ASIA CUP GAMES & SCORES`锛涜冻鐞冭仈璧涙潯 7 椤癸紱鑻辫秴 12-15 璧皵鍩� 2-0 鐑埡 鈫� 鐐� Pedro Porro 鍑哄崱锛歚鑻辫秴 鐞冨憳 路 Defender 路 #23 路 TOT 路 5' 8" 路 150 lbs 路 27 宀乣锛岃繘鐞� 0 / 鍔╂敾 1 / 棣栧彂 8 / 鎶㈡柇 13锛岃禌瀛ｆ暟鎹� 4 琛岋紱NBA 鍥炲綊锛坄tc-100000-10022600381` 鈫� Toumani Camara 鍗℃甯革級锛涙墜鏈� 390脳844 鑱旇禌鏉″彲妯悜婊氬姩銆傛埅鍥� `shots/grp_desktop_basket.png`銆乣grp_desktop_basket_cba.png`銆乣grp_desktop_soccer.png`銆乣grp_desktop_soccer_card.png`銆乣grp_desktop_nba_card.png`銆乣grp_mobile_basket.png`銆乣grp_mobile_soccer.png`銆�
- 鏈嶅姟绔� PID 11588锛岀鍙� 5178銆�

## 璧涘巻鍗囩骇锛欶IBA涓栫晫鏉懡鍚� / NBA鏁版嵁褰掑叆绡悆 / 鏅嬬骇璧涘闃靛浘锛坴2.6锛�

- **鍛藉悕**锛氱鐞冭仈璧涙潯 `鐢风涓栭敠璧沗 鈫� `FIBA涓栫晫鏉痐锛坄BASKET_LEAGUES`锛屾爣棰樹粛涓� `FIBA WORLD CUP GAMES & SCORES`锛屾帴鍙� key `world` 涓嶅彉锛夈€�
- **NBA鏁版嵁骞跺叆绡悆**锛氶《鏍忓彧淇濈暀 `绡悆` / `瓒崇悆` 涓や釜澶� Tab锛沗BASKET_LEAGUES` 鏈熬鏂板 `{key:'stats', label:'NBA鏁版嵁'}`锛岄€変腑鍗冲垏鍒� `#stats-view`锛坄isStats()` = `tab==='basket' && bleague==='stats'`锛沗applyView()` 缁熶竴鍒囪鍥撅紝`main.stats-mode` 瑙ｉ櫎 1080 闄愬埗锛夈€�
- **NBA鏁版嵁椤垫祬鑹插寲**锛歚#stats-view` 灞€閮ㄩ噸瀹氫箟 CSS 鍙橀噺锛坄--panel:#fff --line:#e3e6ea --text:#111 --muted:#6b7280`锛夛紝椤甸潰搴曡壊 `#f1f2f4`銆佺櫧鑹插渾瑙掑崱鐗囥€佹祬鐏拌〃澶淬€佹繁鐏版枃瀛楋紝涓庤禌绋嬭彍鍗曢〉鍚屼竴瑙嗚璇█锛沗standings` / `leaders` / 瀛� Tab 鍏ㄩ儴璺熼殢娴呰壊銆�
- **鏅嬬骇璧涘闃靛浘锛�2K 椋庢牸锛�**锛氭柊澧� `bracket.mjs` + `GET /api/bracket?key=`锛涘墠绔� `#bracket` 鏀惧湪绡悆/瓒崇悆鑱旇禌鏉′笅鏂癸紝闅忚仈璧涘垏鎹㈣嚜鍔ㄥ姞杞�/闅愯棌銆傛暟鎹簮 ESPN scoreboard锛�
  - NBA锛氬鍚庤禌鏈堜唤锛�4 鏈堟寜澶� 4/15鈥�4/30锛�5/6 鏈堟寜鏈堬級+ `standings?season=Y` 鍙� `playoffSeed`锛涜疆娆″彇 `competitions[0].notes[0].headline`锛坄East/West 1st Round` / `Semifinals` / `Finals` / `NBA Finals`锛夛紝绯诲垪璧涜儨鍦哄彇 `series.competitors[].wins`锛涜緭鍑� `2026 NBA 瀛ｅ悗璧涘闃礰锛堣タ閮� / 涓滈儴鍚� 4-2-1锛屼腑闂存€诲喅璧涳級锛屾枃瀛楃ず渚� `NBA鎬诲喅璧涳細绗� 1 鍦� - New York Knicks @ San Antonio Spurs锛�2026骞�6鏈�4鏃銆�
  - 濂ヨ繍鐢风锛歚mens-olympics-basketball` 2024-08锛圦uarterfinal/Semifinal/Gold Medal Game锛夆啋 `2024 濂ヨ繍鐢风娣樻卑璧沗銆�
  - 瓒崇悆娣樻卑璧涳細娆у啝 `uefa.champions` 2026-03~05锛坮ound-of-16/quarterfinals/semifinals/final锛屼袱鍥炲悎鎬绘瘮鍒�+鐐圭悆娉ㄩ噴鍒ゅ畾鏅嬬骇锛夈€佷笘鐣屾澂 `fifa.world` 2026-06~07锛�32 寮衡啋鍐宠禌浜旇疆锛夈€佹娲叉澂 `uefa.euro` 2024-06~07銆�
  - 鏃犳窐姹拌禌鏁版嵁鎴栭潪娣樻卑璧涜仈璧涳紙鑻辫秴/瑗跨敳/涓秴/寰风敳銆丆BA銆佷簹娲叉澂銆丗IBA涓栫晫鏉級杩斿洖 `available:false` 涓嶆覆鏌撱€�
- **瀵归樀鍥� UI**锛氭繁钃濇笎鍙樺崱鐗囷紙`radial-gradient`锛夛紝宸﹀崐鍖� / 鍙冲崐鍖哄悇鍒� `justify-content:space-around` 褰㈡垚闃舵锛涚郴鍒楄禌涓ゅ潡闃熻壊娓愬彉琛岋紙`--tc` 闃熻壊 + color-mix 鍘嬫殫锛夛紝宸︿晶澶у彿鑳滃満/姣斿垎銆乣(绉嶅瓙)`銆侀槦鍚嶏紙绡悆鐢ㄤ腑鏂囬槦鍚嶃€佽冻鐞冪敤缂╁啓锛夈€佸彸渚у渾褰㈤槦寰斤紱宸茬粨鏉熺郴鍒楄禌璐熸柟琛岄檷閫忔槑搴︼紱涓棿缁胯壊娓愬彉鎬诲喅璧涚锛堝ぇ鍙锋瘮鍒� + 鍚嶅瓧澶у啓 + 闃熷窘锛屾湭浜х敓鏃舵樉绀恒€屾€诲喅璧� 寰呭畾銆嶏級锛涘簳閮ㄩ粦搴曡鏄庢潯锛沗br-grid.wide` 鍒楀鍘嬬缉閫傞厤 32 寮轰節鍒楋紱鎵嬫満绔í鍚戞粦鍔紙鏍囬鏃併€屽乏鍙虫粦鍔ㄦ煡鐪嬨€嶆彁绀猴級銆俙brLum()` 瀵规祬鑹查槦鑹茶嚜鍔ㄥ垏娣辫壊鏂囧瓧銆�
- **楠岃瘉锛圕DP锛�2026-12-18 11:43锛�**锛歚/api/bracket?key=nba` 鈫� available锛岃タ閮� `OKC(1)4-PHX(8)0 / LAL(4)4-HOU(5)2 / DEN(3)2-MIN(6)4 / SA(2)4-POR(7)1`锛屼笢閮� `DET(1)4-ORL(8)3 / CLE(4)4-TOR(5)3 / NY(3)4-ATL(6)2 / BOS(2)3-PHI(7)4`锛屾€诲喅璧� `NY 4-1 SA`锛沗fb-world` 鈫� 浜旇疆 16/8/4/2/1锛屽喅璧� `ESP 1-0 ARG`锛沗fb-ucl` 鈫� 鍐宠禌 `PSG 鐐圭悆 4-3 鑳� ARS`锛沗fb-euro` 鈫� 鍐宠禌 `ESP 2-1 ENG`锛沗olympic` 鈫� `USA 98-87 FRA`銆俇I锛氱鐞� Tab 鑱旇禌鏉� `NBA | CBA | 鐢风浜氭床鏉� | 濂ヨ繍鐢风 | FIBA涓栫晫鏉� | NBA鏁版嵁`锛汵BA 鏁版嵁娴呰壊椤垫甯革紱鎴浘 `shots/br_nba_desktop.png`銆乣br_ucl_desktop.png`銆乣br_world_desktop.png`銆乣br_nba_mobile.png`銆乣br_world_mobile_page.png`銆乣stats_light_desktop.png`銆乣stats_light_mobile.png`銆�
- **闄愬埗**锛欱racket 灞曠ず鐨勬槸鏈€杩戜竴灞婂凡缁撴潫/杩涜涓殑娣樻卑璧涳紙濡� 12 鏈堟樉绀� 2026 骞� 4鈥�6 鏈堢殑 2026 瀛ｅ悗璧涳級锛岄潪褰撳墠甯歌璧涙湡闂存棤瀵归樀锛涜冻鐞冨闃典袱鍥炲悎/鍗婂尯鍒嗙粍鎸夋瘮璧涙椂闂撮『搴忓垏鍒嗭紝闈炲畼鏂圭瀛愭爲锛汣BA / FIBA涓栫晫鏉� / 浜氭床鏉� ESPN 鏃犳窐姹拌禌浜嬩欢锛屾殏涓嶆覆鏌撱€�

## 瀵归樀鍥炬寜璧涚▼鑷姩鏀惧嚭 / 鏀惰捣锛坴2.7锛�

- **瑙勫垯**锛氬闃靛浘鍙湪銆屽綋鍓嶅眾娣樻卑璧涜禌绋嬪凡鍏竷涓旀湭缁撴潫銆嶆椂鏄剧ず锛屽钩鏃跺父瑙勮禌/浼戣禌鏈熻嚜鍔ㄩ殣钘忋€�
  - 褰撳墠灞婂勾浠芥寜浠婂ぉ鎺ㄧ畻锛歂BA 7 鏈堣捣绠椾笅涓€璧涘锛�2026-12 鏌� 2027 骞� 4鈥�6 鏈堬級锛涙鍐� 6 鏈堣捣绠椾笅涓€灞婏紙鏌ユ骞� 2鈥�6 鏈堬級锛涗笘鐣屾澂锛�4k+2 骞达級涓庢娲叉澂锛�4k 骞达級8 鏈堣捣绠椾笅涓€灞婏紱濂ヨ繍鐢风锛�4k 骞达級9 鏈堣捣绠楋紝鏌� 7鈥�8 鏈堛€�
  - 璇ュ眾娣樻卑璧涗簨浠跺瓨鍦ㄥ嵆銆岃禌绋嬪凡鎺掑ソ銆嶏紱鏈€鍚庝竴涓簨浠讹紙鍐宠禌锛夌粨鏉熻秴杩� 72 灏忔椂鍚庨殣钘忥紙`tooOld`锛宍TAIL_MS = 3*86400000`锛夈€�
  - 涓嶅啀鍥為€€鏄剧ず涓婁竴灞婏細2026-12-18 瀹炴祴 `nba/fb-ucl/fb-world/fb-euro/olympic` 鍏ㄩ儴 `available:false`锛圢BA 2027銆佹鍐� 2027 绛夎禌绋� ESPN 灏氭湭鎺掑嚭锛夈€�
- **NBA 鏌ヨ浼樺寲**锛�4/5/6 鏈堟煡璇㈠姞 `limit=1000`锛堟湀鏌ヨ 100 鏉′笂闄愪細鎴帀瀛ｅ悗璧涳級锛�3 娆¤姹傚彇浠ｅ師鍏� 18 娆℃寜澶╄姹傦紱楠岃瘉 `202604&limit=1000` 杩斿洖 144 鍦哄惈 42 鍦� post-season銆�
- **瀹炴椂鍚屾**锛歚/api/bracket` 缂撳瓨鎸夊彲鐢ㄧ姸鎬佸尯鍒嗏€斺€斿彲鐢� 30 绉掋€佷笉鍙敤 5 鍒嗛挓锛涘墠绔湪璧涚▼鑿滃崟椤垫瘡 30 绉� `loadBracket(true)` 闈欓粯杞锛堟瘮杈冨幓鎺� `updatedAt` 鍚庣殑绛惧悕锛屽唴瀹规棤鍙樺寲涓嶉噸缁橈級銆傛晥鏋滐細瀛ｅ悗璧涘紑鎵�/璧涚▼涓€鍏竷锛屾渶澶氱害 30鈥�60 绉掕嚜鍔ㄥ嚭鐜板湪椤甸潰锛涚郴鍒楄禌澶ф瘮鍒嗗彉鍖栧悓姝ュ埛鏂帮紱鍐宠禌缁撴潫鍚庤嚜鍔ㄦ敹璧枫€�
- **鍗曞満娣樻卑 completed 淇**锛氬ゥ杩愭窐姹拌禌 `completed` 鏀硅 ESPN `status.type.completed`锛涜冻鐞冧袱鍥炲悎 `completed` 鏀硅鏈洖鍚� `status.type.completed`锛屾湭韪㈠畬涓嶅垽鏅嬬骇銆佷笉鏍囧凡缁撴潫銆�
- **鍙祴璇曞紑鍏�**锛歚BRACKET_NOW=2026-04-20T12:00:00+08:00` 鐜鍙橀噺鍙ā鎷熷綋鍓嶆椂闂达紙涓嶈鍒欑敤鐪熷疄鏃堕棿锛夈€�
- **楠岃瘉**锛氭棩鏈熼棬鎺ц剼鏈� 2026-04-20鈫扤BA/娆у啝 YES锛�2026-07-05鈫掍笘鐣屾澂 YES锛�2026-07-25鈫掍笘鐣屾澂 no锛�2026-06-25鈫扤BA no锛坋nded锛夛紱2026-10-15銆�2026-12-18鈫扤BA no銆俇I 瀹炴祴锛堟棤鍒锋柊锛夛細姝ｅ父鏈嶅姟鍣ㄩ殣钘� 鈫� 鍒� `BRACKET_NOW=2026-04-20` 鏈嶅姟鍣� 40 绉掑唴鑷姩鍑虹幇銆�2026 NBA 瀛ｅ悗璧涘闃点€嶏紙鎴浘 `shots/gate_active_desktop.png`锛夆啋 鍒� `BRACKET_NOW=2026-10-15`锛堣禌瀛ｇ粨鏉燂級鍚� 40 绉掑唴鑷姩闅愯棌銆�

## 鍙繚鐣欑敺瀛愯禌浜� + 鎶€鏈粺璁″ご鍍� + CBA 闃熸爣锛坴2.8锛�

- **鐢峰瓙璧涗簨杩囨护**锛氭湇鍔＄缁熶竴 `WOMEN_RE = /WCBA|WNBA|濂崇|濂宠冻|濂冲瓙|濂虫€濂宠秴|濂崇敳|women/i`锛沗parseGames`锛�88kanqiu 鎵€鏈夊垎绫伙級銆佽吘璁禌绋�/鏈堣〃锛坄getTencentSchedule` / `tcRowsFromJson`锛夈€乣mergeSchedule`銆乣getGames`銆乣buildDay` 鍏ㄩ儴杩囨护锛沗TC_COLS.cba` 鍘绘帀 `100343`锛圵CBA 鍒楋級锛宍TENCENT_COL` 鍘绘帀 wcba锛宍leagueKey` 涓嶅啀璇嗗埆 WCBA銆�2026-12-18 瀹炴祴 CBA 84 鍦� 0 鍦哄コ瀛愶紙姝ゅ墠鍚� 53 鍦� WCBA锛夛紝鏃ュ巻 12-18 鐢� 13 鍦洪檷涓� 10 鍦猴紱nba/asiacup/olympic/world/fb-* 鍧囦负 0銆�
- **CBA 闃熸爣**锛歚CBA_LOGO`锛�20 闃� + 鍒悕锛氬寳浜閽⑩啋beijing銆佹禉姹熸禉鍟嗚瘉鍒�/娴欐睙鏂瑰叴娓♀啋guangsha銆佸洓宸濋敠鍩�/鍥涘窛涓拌胺鈫抯ichuan銆侀暱鐧藉北鈫抝ilin銆佸畞娉⑩啋image.cbaleague.com銆佹繁鍦斥啋sd.qunliao.info 绛夛級锛沗cbaLogoOf(name)` 鍦� `getGames`銆乣mergeSchedule`锛堝惈閲嶅鍦烘锛夈€乣buildDay`銆乣titanBox` 鐞冮槦銆佺悆鍛樺崱 `team.logo` 缁熶竴濉厖銆�
- **鑵捐鍥惧簥闃茬洍閾�**锛歚mat1.gtimg.com` 甯� `Referer: 127.0.0.1` 杩斿洖 403銆佹棤 Referer 200銆傞〉闈㈠ご閮ㄥ姞 `<meta name="referrer" content="no-referrer">`锛屾墍鏈� `<img>`锛堣彍鍗曞崱闃熸爣銆佹妧鏈粺璁￠槦鏍囥€佺悆鍛樺崱鑳屾櫙鏍囥€佸闃靛浘銆佹帓鍚嶏級缁熶竴涓嶅甫 Referer锛屽疄娴� CBA 鑿滃崟 8/8 闃熸爣鍔犺浇銆�
- **CBA 鎶€鏈粺璁″ご鍍�**锛氱悆鎺㈠浘鐗� `https://nba.titan007.com/files/Player/xxx.png` 娴忚鍣ㄧ洿杩炲甫 Referer 琚嫆銆丯ode fetch 琚柇杩烇紱鍙湁 `curl.exe -k -e https://nba.titan007.com/`锛堜笉甯� Chrome UA锛夎繑鍥� 200銆傛柊澧炰唬鐞� `/api/titanimg?u=/files/Player/xxx.png`锛坄spawn('curl.exe', ...)` + 6h 鍐呭瓨缂撳瓨 + 鏍￠獙 PNG/JPEG/RIFF 澶达紝404 鍏滃簳锛夛紝`titanBox` 鐞冨憳 `headshot`銆乣titanPlayer` 澶村儚锛堝吋瀹瑰凡缂栫爜鐨勪唬鐞� URL锛夈€乣team.logo` 鍏ㄩ儴鏀硅蛋浠ｇ悊銆傚疄娴� CBA 宸茬粨鏉熷満娆℃妧鏈粺璁� 27 寮犲浘 27 寮犲姞杞芥垚鍔燂紙18 寮犵悆鍛樺ご鍍� + 2 寮犻槦鏍囷級锛岀悆鍛樺崱澶村儚 115px 鍔犺浇姝ｅ父銆佹爣绛炬敼銆孋BA 鐞冨憳銆嶃€�
- **NBA**锛欵SPN 鎶€鏈粺璁″ご鍍忓師鏈彲鐢紙a.espncdn.com锛夛紱**瓒崇悆**锛欵SPN soccer athlete 鏃� headshot 瀛楁銆乣/i/headshots/soccer/players/full/<id>.png` 鍏� 404锛屾棤鍙媺澶村儚锛屾妧鏈粺璁＄悆鍛樿淇濇寔鏃犲ご鍍忋€�

## 鐩存挱浣庡欢杩熻皟浼橈紙v2.9锛�

- **hls.js 鎾斁浣嶇疆璐磋繎鐩存挱杈圭紭**锛歚liveSyncDurationCount: 3 鈫� 1`锛堢洰鏍囪惤鍚庣洿鎾竟缂� 1 涓垎鐗囷紱2s 鍒嗙墖=绾� 2 绉掞級銆乣liveMaxLatencyDurationCount: 8 鈫� 2`锛堣惤鍚庤秴杩� 4 绉掑嵆鍥炵洿鎾竟锛夈€乣maxLiveSyncPlaybackRate: 1.25`锛堢暐蹇挱鏀惧钩婊戣拷璧讹紝涓嶈烦甯э級锛涚敾璐ㄥ亸濂� `testBandwidth:false`銆乣startFragPrefetch`銆佹渶楂樻。閿佸畾閫昏緫淇濇寔涓嶅彉銆�
- **缂撳啿鍙傛暟鏀剁揣浣嗕繚鐣欎綑閲�**锛歚maxBufferLength 60鈫�30`銆乣maxMaxBufferLength 120鈫�60`銆乣maxBufferSize 90MB鈫�60MB`銆乣backBufferLength 30鈫�15`锛屼笉褰卞搷鐢昏川涓庢甯告挱鏀炬祦鐣呭害銆�
- **寤惰繜鐪嬮棬鐙� + 鍥炲埌鐩存挱鎸夐挳**锛氭挱鏀惧櫒搴曟爮鏂板 `#p-latency`锛坄index.html` / `style.css`锛夛紱姣忕瀵规瘮 `hls.liveSyncPosition` 涓� `video.currentTime`鈥斺€旀甯告樉绀恒€屸棌 鐩存挱涓€嶏紝钀藉悗瓒呰繃 1.5s 鏄剧ず銆屽洖鍒扮洿鎾� 路 钀藉悗绾� N 绉掋€嶏紙`far` 姗欒壊锛夛紝鐐瑰嚮璺冲埌鐩存挱杈圭紭锛涜惤鍚庤秴杩� 6s锛堝垏鍚庡彴銆侀暱鏃堕棿鍗￠】锛夎嚜鍔ㄨ烦鍥炵洿鎾竟缂橈紱VOD/鍥炴斁锛坄liveSyncPosition=null`锛夐殣钘忔寜閽€傚畾鏃跺櫒鍦� `destroyHls` 鈫� `state._qCleanup` 娓呯悊銆�
- **鏈嶅姟绔� HLS 浠ｇ悊**锛氬涓婃父娓呭崟/鍒嗙墖璇锋眰鍔� `Cache-Control: no-cache`銆乣Pragma: no-cache`锛岄伩鍏� CDN 杩斿洖杩囨湡娓呭崟锛堜笉鏀� URL 鏌ヨ涓诧紝涓嶅奖鍝嶇鍚� URL锛夛紱鍒嗙墖浠嶆祦寮忚浆鍙� + 60s 娴忚鍣ㄧ紦瀛樸€�
- **瀹炴祴**锛�2026-12-18 12:19 鎺橀噾 vs 鑰侀拱 134395锛岀嚎璺疿(鍘熷０)1 1080p锛�2s 鍒嗙墖銆佹竻鍗� 3 鐗囨粦鍔ㄧ獥鍙ｏ級锛氱ǔ瀹氭挱鏀炬椂钀藉悗娓呭崟杈圭紭 0.83鈥�2.45 绉掞紙鏃ч厤缃洰鏍�=3 鍒嗙墖=6 绉� + 8 鍒嗙墖鎵嶅洖鏀讹紝瀹為檯閫氬父钀藉悗 8鈥�16 绉掞級锛涙墜鍔ㄦ嫋鍚� 4 绉掑悗 1.4 绉掑唴鏄剧ず銆屽洖鍒扮洿鎾� 路 钀藉悗绾� 4 绉掋€嶏紝鐐瑰嚮鍚庡洖鍒般€屸棌 鐩存挱涓€嶈竟缂� 2.5 绉掞紱浜轰负鎷栧悗 10 绉掑悗 watchdog 2.2 绉掑唴鑷姩杩藉洖鐩存挱杈圭紭銆傛埅鍥� `shots/latency_live_desktop.png`銆�
- 璇存槑锛氭妧鏈粺璁�/姣斿垎鎺ュ彛鏈韩鏄疄鏃舵暟鎹紝瑙嗛閾捐矾浠嶆湁涓€灞� HLS 鍒嗙墖涓庝笂娓歌浆鐮佸欢杩燂紝鍥犳缁熻姣旂敾闈㈠揩绾� 2鈥�5 绉掑睘姝ｅ父锛涚浉姣旀棫閰嶇疆宸插帇缂� 4鈥�10 绉掋€�

## 鐩存挱娴佺晠搴︼細鏈嶅姟绔墿绐� + 浣庨€熺紦鍐蹭繚鎶わ紙v2.10锛�

- **鏍瑰洜**锛�88player 涓婃父鐩存挱鍒楄〃鍙繚鐣欐渶杩� 3 涓垎鐗囷紙2s/娈碉紝绐楀彛 6s锛夈€傛挱鏀惧櫒鎶婄洰鏍囧欢杩熷帇鍦ㄧ洿鎾部鍚� 3鈥�5s 鏃讹紝鐪熷疄鍓嶅悜缂撳啿鍙湁 1鈥�2s锛屼笂娓稿垪琛ㄦ瘡 6s 鎵嶆壒閲忔洿鏂颁竴娆★紙+3 娈碉級锛岀紦鍐蹭竴绌哄氨寰崱锛涙妸鐩爣寤惰繜鐩存帴璋冨ぇ鍒� 5鈥�9s 鍙堜細鎶婃挱鏀句綅缃《鍒� 6s 绐楀彛涔嬪锛屽弽鑰屾洿鍗°€�
- **鏈嶅姟绔墿绐�** `extendHlsWindow()`锛坰erver.mjs锛夛細鎸変笂娓稿獟浣撳垪琛� URL 鍋� key锛岀紦瀛樿杩囩殑鍒嗙墖琛岋紙鍚敼鍐欏悗鐨勪唬鐞嗗湴鍧€锛夛紝鎶婃棫鍒嗙墖鎺ュ洖鏂板垪琛紝瀵瑰缁欏嚭绾� 12 娈碉紙24s锛夋粦鍔ㄧ獥鍙ｏ紱`#EXT-X-MEDIA-SEQUENCE` 鏀逛负绐楀彛鏈€鏃╁簭鍙凤紱閬� `#EXT-X-DISCONTINUITY`锛堟崲鍦猴級娓呯獥鍙ｉ噸寮€锛汯EY/MAP/ENDLIST/澶氱爜鐜囦富鍒楄〃涓嶅鐞嗭紱搴忓垪鏂。鏃堕噸缃紱10 鍒嗛挓鏈敤鑷姩鍥炴敹銆侰DN 鏃у垎鐗囧疄娴� 60s 鍚庝粛鍙� 200 鍙栧洖锛岃冻澶熻鐩� 24s 绐楀彛 + 缂撳啿銆�
- **鎾斁鍣ㄥ弬鏁�**锛坅pp.js `playIndex`锛夛細`liveSyncDurationCount 2.5`锛堢洰鏍囪惤鍚庣洿鎾部绾� 5s锛夈€乣liveMaxLatencyDurationCount 4`锛�8s锛夈€乣maxLiveSyncPlaybackRate 1.15`锛堣惤鍚庢椂 1.0鈥�1.15脳 杩斤級锛氱洰鏍� 5s锛岀獥鍙� 24s锛屽墠鍚戠紦鍐� 3鈥�5s銆�
- **鍗￠】淇濇姢**锛歚waiting` 鎸佺画 鈮�300ms 鎵嶈繘鍏ヤ繚鎶ゆā寮忊€斺€旂洰鏍囨敼 4 娈碉紙8s锛夈€佷笂闄� 6 娈碉紙12s锛夛紝淇濇寔 5 鍒嗛挓锛屾湡闂存棤鍗￠】鑷姩鍥炶惤锛�<300ms 鐨勭灛鏃舵姈鍔ㄤ笉瑙﹀彂銆�3.5s 浠嶅崱鎵嶄細鎸夊師閫昏緫鍒囪嚜閫傚簲鐢昏川銆�
- **楠岃瘉**锛氱敤 ffmpeg 閫犲悓鏍峰弬鏁扮殑娴嬭瘯鐩存挱锛�1280脳720銆�2s 娈点€�3 娈电獥鍙ｏ級缁� `/api/hls` 浠ｇ悊鎾斁锛�45s 鍐� `waiting` 0 娆★紝`hls.latency` 绋冲畾 5.0s锛屽墠鍚戠紦鍐� 3鈥�5s锛涘鐓э紙3/8 鏃犺拷閫燂級寤惰繜 7.1s銆佺紦鍐� 5鈥�7s銆佸悓鏍� 0 鍗￠】銆傛墿绐楀悗鍒楄〃 3鈫�6鈫掆€︹啋12 娈垫粴鍔ㄦ甯搞€傜湡瀹� 88player 鐩存挱鍦ㄦ敼鍔ㄤ腑閫旂殑涓€娆� 45s 閲囨牱閲屽墠 40s 0 娆� `waiting`銆佺紦鍐� 2.1鈥�5.4s锛涘綋鏃ユ櫄闂� CBA 寮€璧涘悗涓烘渶缁堝疄娴嬬獥鍙ｃ€�
- 鍥炴斁/鏈� `#EXT-X-ENDLIST` 鐨勬祦涓嶅悆杩欏鍙傛暟锛坄relaxForStall` 瀵规棤 `liveSyncPosition` 鐨勬祦鐩存帴杩斿洖锛夈€�

## NFL 鏉垮潡锛坴3.0锛�

- 椤舵爮绗笁涓澘鍧� `NFL`锛坄TABS` 澧炲姞 `nfl`锛夛紝璧涚▼椤垫爣棰� `NFL GAMES & SCORES`锛屼笉鏄剧ず鑱旇禌鏉★紙鍙湁 NFL 涓€涓仈璧涳級銆�
- 鏁版嵁婧� ESPN NFL锛坄/site/v2/sports/football/nfl/scoreboard?dates=YYYYMMDD`锛屾寜缇庝笢鏃ユ湡閫愭棩鎷夊彇鍚庢寜鍖椾含鏃堕棿褰掓棩锛夛細
  - 16 澶╃獥鍙� `/api/games?key=nfl`銆佸崟鏃� `/api/day?key=nfl&date=`銆佹湀鍘� `/api/calendar?key=nfl&month=`锛堜笁涓湀鍘嗘帴鍙� key 鏍￠獙宸叉斁琛� `nfl`锛夈€�
  - 鍗＄墖鏄剧ず鐞冮槦 logos/鎴樼哗锛涘凡缁撴潫/杩涜涓彸渚с€屾湰鍦轰箣鏄熴€�= 浼犵悆/鍐茬悆/鎺ョ悆鐮佹暟鏈€楂樿€咃紙鐮佹暟銆佽揪闃碉級锛涙湭寮€璧涘彸渚с€岃禌瀛ｆ垬缁┿€�= 涓ら槦鍒嗗尯鎺掑悕/鍑€鑳滃垎/璧板娍锛堟潵鑷� `/api/nfl/standings`锛夈€�
  - NFL 鏆傛湭鎺ュ叆鐩存挱婧愶紙88kanqiu 鏃� NFL 鐩存挱椤碉級锛屻€岃鐪嬨€嶆寜閽鐢紝鍗犱綅鎻愮ず `NFL 鏆傛湭鎺ュ叆鐩存挱婧愶紝鍙煡鐪嬫妧鏈粺璁°€俙
- 鎶€鏈粺璁� `/api/box?id=nfl-<eventId>`锛�
  - 澶撮儴锛氬/涓婚槦鏍囥€佹瘮鍒嗐€佺姸鎬侊紙杩涜涓� `绗琗鑺� mm:ss` / 宸茬粨鏉燂級銆佸寳浜椂闂淬€�
  - 鑺傛瘮鍒嗭紙Q1鈥換4 + 鍔犳椂 + 鎬诲垎锛夈€佹湰鍦轰箣鏄燂紙澶村儚锛夈€佺悆闃熺粺璁� 12 椤瑰姣旀潯锛堥鏀�/鎬荤爜鏁�/浼犵悆鐮佹暟/鍐茬悆鐮佹暟/浼犵悆/涓夋。杞崲/鍥涙。杞崲/澶辫/鎺х悆鏃堕棿/鐘/琚搾鏉€/闃插畧杈鹃樀锛夈€�
  - 涓ら槦鍒嗙粍鐞冨憳琛細浼犵悆銆佸啿鐞冦€佹帴鐞冦€佹帀鐞冦€侀槻瀹堛€佹妱鎴€佸紑鐞冨洖鏀汇€佸純韪㈠洖鏀汇€佽涪鐞冦€佸純韪紝鍒楀悕涓枃鏄犲皠锛圕/ATT鈫掍紶/鎺ャ€乊DS鈫掔爜鏁般€乀D鈫掕揪闃碘€︼級锛屾瘡鍚嶇悆鍛樺甫澶村儚锛坄a.espncdn.com/i/headshots/nfl/players/full/<id>.png`锛夈€�
  - 鐐瑰嚮鐞冨憳鍚嶅脊璧勬枡鍗� `/api/player?id=<athleteId>&league=nfl`锛氬ぇ瀛�/閫夌/骞磋祫/鍑虹敓鍦� + 璧涘鍥涢」锛堜紶鐞冪爜鏁�/杈鹃樀/鎶勬埅/璇勫垎锛屼綅缃笉鍚岃嚜鍔ㄦ崲鍐茬悆/鎺ョ悆/闃插畧鍥涢」锛�+ 璇ュ垎绫诲叏閮ㄨ禌瀛ｆ暟鎹锛圙P銆丆MP銆丄TT銆丆MP%銆乊DS銆丄VG銆乀D銆両NT銆丩NG銆丼ACK銆丷TG銆丵BR鈥︼級銆�
- 楠岃瘉锛�2026-12-18锛夛細`/api/games?key=nfl` 33 鍦猴紙12-18 SF 31:21 LAC 宸茬粨鏉燂級锛沗/api/box?id=nfl-401873124` 涓ら槦 10 涓粺璁″垎缁勩€�89 琛岀悆鍛樻暟鎹€佹湰鍦轰箣鏄� 4 浜猴紱`/api/player?id=4038941&league=nfl` = Justin Herbert锛堜紶鐞冪爜鏁� 2,603銆佽揪闃� 13銆佹妱鎴� 14銆佽瘎鍒� 79.6锛夛紱`/api/nfl/standings` AFC/NFC 鍚� 16 闃熴€俇I 妗岄潰/鎵嬫満鎴浘 `shots/nfl_desktop_today.png`銆乣nfl_desktop_pregame.png`銆乣nfl_box_desktop.png`銆乣nfl_player_card.png`銆乣nfl_mobile.png`銆�

## 鐩存挱婧愯嚜寤鸿仛鍚� / NFL 涓庤冻鐞冨彲鎾紙v3.1锛�

- **鐩存挱婧愬畬鍏ㄨ嚜寤猴紝涓嶅啀渚濊禆 88kanqiu**锛歚resolveGame` 鍙蛋涓変釜閫傞厤鍣ㄢ€斺€擿miguSources`锛堝挭鍜曡棰戝垪琛ㄦ帴鍙� + `playurl`锛岀鐞�/瓒崇悆鍏ㄨ仈璧涳紝鍖垮悕 rateType=3 720p锛岀櫥褰曟€� 4/5 妗ｏ級銆乣tencentSources`锛坄matchweb.sports.qq.com` 鍒楄〃 + `info.zb.video.qq.com` 鍙栨祦锛孨BA/CBA/NFL锛宍TENCENT_COOKIE` 鍙嬁浼氬憳娴侊級銆乣iptvChannelSources`锛坕ptv-org 涓浗鍒楄〃閲岀殑 CCTV5/5+/16銆佸箍涓滀綋鑲层€佷簲鏄熶綋鑲层€佸姴鐖嗕綋鑲茬瓑浣撹偛棰戦亾锛屾瘡 10 鍒嗛挓鎺㈡椿涓€娆★級銆傚畼鏂规簮鏈夊彲鎾嚎璺椂 IPTV 鍙繚鐣欏彲鎾殑锛屽惁鍒欐渶澶氱粰 8 鏉°€傜珯鐐� `/live/{id}/source`銆乣play.88player.top`銆乣paps` 绾胯矾鍏ㄩ儴绉婚櫎銆�
- **NFL 鎺ュ叆鐩存挱婧�**锛歚TC_TYPE` 澧炲姞 `100005: NFL`锛沗findNflMeta` 鐢� ESPN 浜嬩欢锛堥槦鍚嶃€佸寳浜椂闂达級鍖归厤鑵捐 `columnId=100005` 鍚屼竴鏃堕棿绐楃殑鍦烘锛沗tencentSources` 鐢� `tcRowStartMin` 鍙� `x.time`锛堣吘璁垪琛ㄨ鍙湁 `date`+`time` 瀛楁锛屾病鏈� `startTime`锛屼箣鍓嶅彇涓嶅埌寮€璧涘垎閽熷鑷� NFL 姘歌繙鍖归厤涓嶄笂锛夈€侼FL 鍗＄墖銆岃鐪嬨€嶆寜閽笉鍐嶇鐢紝宸茬粨鏉�/杩涜涓偣鍑昏繘鍏ユ挱鏀惧櫒瑙ｆ瀽鑵捐浣撹偛鐩存挱娴併€�
- **瓒崇悆/绡悆銆岃鐪嬨€嶆寜閽粺涓€鏀惧紑**锛歚gameCardHtml` 鍘绘帀 `isSoc`/`nfl-` 鐨� `noLiveSrc` 鐗瑰垽锛宍watchDisabled` 鍙敱 `st === 'pre'` 鍐冲畾锛沗loadStreams` 鍒犻櫎 NFL 鍗犱綅鍒嗘敮銆�
- 楠岃瘉锛�2026-12-18 19:25锛夛細CBA 褰撴棩 `tc-100008-100110760` 杈藉畞 vs 姹熻嫃 鈫� 5 鏉＄嚎璺紙鍜挄路杩炵澘鍒橀搧绉嬬 鍙挱锛涜吘璁棤鐩存挱ID锛涘挭鍜曡禌鍦哄師澹�/涓婚槦绾块渶鐧诲綍锛夛紱`fb-eng.1-401878740` 鑰冩枃鍨� vs 浼仼鑼呮柉 鈫� 3 鏉＄嚎璺紝鍜挄路鍒樼剷 鍙挱锛汵FL `nfl-401873124` 宸茬粨鏉熷満娆� 鈫� 鑵捐浣撹偛 1 鏉★紙`iretcode 1001` 鏃犲洖鏀炬祦锛屽睘姝ｅ父锛夛紱UI 鐐� NFL 鍗＄墖銆岃鐪嬨€嶆甯告墦寮€鎾斁鍣ㄥ苟鏄剧ず銆岃В鏋愬埌 1 鏉＄嚎璺紝浣嗗綋鍓嶉兘涓嶅彲鎾斁銆嶃€傛埅鍥� `shots/nfl_player_ui.png`銆�

## 鑷缓鐩存挱婧愭睜锛坴3.2锛�

- **褰诲簳鏂紑 88kanqiu**锛氭棤 88player / paps / 88kanqiu 鎺ュ彛锛岀洿鎾嚎璺彧鏉ヨ嚜 鍜挄瑙嗛銆佽吘璁綋鑲层€佸叕鍏� IPTV 婧愭睜锛坕ptv-org锛夈€�
- **IPTV 婧愭睜**锛坰erver.mjs锛夛細
  - 鍒楄〃锛歚iptv-org.github.io/iptv/categories/sports.m3u` + `cdn.jsdelivr.net/gh/iptv-org/iptv@master/streams/us.m3u` + `鈥�/uk.m3u`銆�
  - `IPTV_KEEP_ID` 鐧藉悕鍗曪細NBA TV / NBA AntenaPlay / NFL Channel / NFL RedZone / ESPN / ESPN2 / ESPNU / ESPN3 / Fox Sports 1 / CBS Sports HQ / CBS Sports Golazo / beIN Sports 1-8 / beIN English 1-2 / beIN XTRA / Sky Sports NFL路Football路Premier路Action路MainEvent锛涘惈 Women/濂� 鐨勬潯鐩涪寮冦€�
  - 鍚屼竴棰戦亾澶氭祦鎸� `@HD` / 鍚嶅瓧鍚� HD / 鏍囩О鍒嗚鲸鐜囨帓搴忓彇鍓� 2 鏉°€�
  - 鏍囩锛歩d 鍚� nba 鈫� nba锛沶fl/redzone 鈫� nfl锛泂ky football/premier 鈫� soccer锛涘叾浣欙紙ESPN/beIN/Fox/CBS锛夆啋 nba+nfl+soccer锛涙寜姣旇禌绫诲瀷绛涳紙`sportOfMeta`锛歂FL 鈫� nfl锛岃冻鐞冭仈璧� 鈫� soccer锛屽叾浣� nba锛夈€�
- **鍋ュ悍妫€鏌ワ紙姣� 10 鍒嗛挓锛屽苟鍙� 8锛屽惎鍔ㄦ椂棰勭儹锛�**锛歚probe()` 鎷挎挱鏀惧垪琛ㄥ悗 `iptvSpeedCheck()` 鎷夋渶鍚庝竴涓垎鐗囥€佽 2.5 绉掑疄娴嬪悶鍚愬苟鏍￠獙 TS 鍚屾瀛楄妭 `0x47`锛沗鈮�200KB 涓� 鈮�500kbps` 鎵� ok锛屽惁鍒欐爣 `淇″彿杩囨參 XKB/Ys`銆傜粨鏋滃甫鍒嗚鲸鐜�/鐮佺巼/寤惰繜銆�
- **鎺掑簭**锛氬畼鏂� ok 浼樺厛锛汭PTV 浠呭垪 ok锛屾寜 鍒嗚鲸鐜� 鈫� 鐮佺巼 鈫� 寤惰繜 鎺掑簭锛屽畼鏂规湁绾挎椂鍙栧墠 12 鏉°€佸惁鍒欏墠 20 鏉°€俙probed` 鏍囪閬垮厤 `/api/streams` 閲嶅鎺㈡祴銆�
- **鎾斁**锛欼PTV 绾胯矾 HLS 閰嶇疆 `liveSyncDurationCount 1`銆乣liveMaxLatencyDurationCount 3`銆乣maxLiveSyncPlaybackRate 1.2`锛堥潬杩戠洿鎾部锛屾棫鍒嗙墖浼� 400/404锛夛紱`extendHlsWindow` 鍙 `miguvideo.com|qq.com|gtimg.com` 鐢熸晥锛孖PTV 鎾斁鍒楄〃鍘熸牱杞彂锛涚綉缁滈敊璇悓绾胯矾鏈€澶氶噸璇� 1 娆″悗鎹笅涓€鏉★紱IPTV 棣栧抚 12 绉掓棤鐢婚潰鑷姩鎹笅涓€鏉°€�
- **瀹炴祴 2026-12-18 20:0x**锛�25 涓閬� 10 涓繃娴嬶紙beIN 1-8銆丒nglish 1/2銆乆TRA銆丒SPN銆丒SPN 2 HD 绛夛級锛沗/api/streams?id=tc-100000-10022600381` 杩斿洖 14 鏉″€欓€夛紱UI 鎵撳紑鑷姩鎾� `IPTV 棰戦亾 路 beIN SPORTS XTRA` 1080p锛寁ideo readyState 4銆佹挱鏀炬椂闂存帹杩涳紝鎴浘 `shots/iptv_player2.png`銆�
- **椤哄甫淇**锛歚/api/box` 500锛坄leagueKey is not defined`锛屾仮澶嶈剼鏈仐鐣欙級鈥斺€旇ˉ鍥� `leagueKey(type)`锛圢BA/CBA/浜氭床鏉�/濂ヨ繍/涓栭敠璧� 鈫� 鑱旇禌閿級銆�

## 88kanqiu 绗笁鏂圭洿鎾簮鎶撳彇锛坴3.3锛�

- **閫傞厤鍣�**锛坄server.mjs` 鐨� `kqList / kqLinks / kqSources`锛夛細
  - 鍒嗙被 `KQ_CATS`锛歂BA鈫�1銆丆BA鈫�2銆丯FL鈫�25銆佽嫳瓒呪啋8銆佽タ鐢测啋9銆佹剰鐢测啋10銆佸痉鐢测啋14銆佹硶鐢测啋15銆佹鍐犫啋12銆佹鑱斺啋13銆佷腑瓒呪啋7銆佷簹鍐犫啋11锛沗https://www.88kanqiu.cx/match/{cat}/live` 鍒楄〃 45 绉掔紦瀛橈紝鎸� `<li class="list-group-item live-list-group-time|group-game-item">` 瑙ｆ瀽鏃ユ湡/鏃堕棿/鑱旇禌/涓诲闃�/data-id銆�
  - 鍖归厤锛氬厛鎸夐槦鍚嶏紙`nameHits`锛夊啀 `bestMatch`锛堥槦鍚嶇浉浼煎害 + 寮€璧涙椂闂� 卤15/60 鍒嗛挓鍔犲垎锛屽钩鍒嗕笉绠楋級锛屽彧鍙栥€岀洿鎾腑銆嶆潯鐩紱`WOMEN_RE` 杩囨护濂冲瓙璧涗簨銆�
  - 鍙栨簮锛氬厛 GET `/live/{id}/play` 鎷� `_session_id` cookie锛坄kqCookieUpdate`锛夛紝鍐� GET `/live/{id}/source`锛坄X-Requested-With: XMLHttpRequest` + Referer + Cookie锛夛紱鍝嶅簲 `{"data":"<6浣嶅墠缂€><base64><2浣嶅悗缂€>"}`锛宍slice(6,-2)` 鍚� base64 瑙ｇ爜寰� JSON锛宍links[] = {url, name}`銆�
  - `url` 褰㈠ `https://play.88player.top/m3u8.html?url=<鐪熷疄 m3u8 甯� auth_key/token>`锛屽彇 `url=` 鍚庢暣娈典负鐪熷疄娴佸湴鍧€锛涙寜璺緞鍘婚噸锛屾渶澶� 6 鏉★紝鍊欓€� `via:'kq'`銆乣tier:1`銆乣Referer: https://play.88player.top/`銆傛簮缂撳瓨 12 绉掋€�
- **鎺掑簭**锛坄resolveGame`锛夛細ok 浼樺厛 鈫� 璧涗簨涓撳睘婧愶紙鍜挄/鑵捐/88鐪嬬悆锛夋帓鍦ㄩ€氱敤 IPTV 棰戦亾涔嬪墠 鈫� 鍒嗚鲸鐜�/鐮佺巼闄嶅簭 鈫� 瀹樻柟 tier 鈫� 寤惰繜锛涙帰娴嬪苟鍙� 4鈫�8銆�
- **瀹炴祴锛�2026-12-18 20:25 CBA 鐩存挱锛�**锛歚tc-100008-100110769` 鈫� 88鐪嬬悆 绾胯矾X(鍘熷０)1 1080p銆佺嚎璺疿1 720p銆佸挭鍜暵峰悤绋嬪懆楣� 鍙挱锛沗tc-100008-100110760` 鑷姩閫� 88鐪嬬悆路绾胯矾X1 720p 骞舵挱鏀炬甯革紙`readyState 4`銆乣1280脳720`銆乣currentTime` 鎺ㄨ繘锛屾埅鍥� `shots/kq_player.png`锛夈€傞娆� resolve 绾� 8鈥�12 绉掞紙鍚� 4鈥�6 鏉℃參绾胯矾鎺㈡祴锛夛紝20 绉掑唴缂撳瓨銆�
- 璇存槑锛氱湅鐗囬〉銆岀ǔ瀹氱嚎璺� / 椋炵悆鐩存挱銆嶅叆鍙ｆ湭鎶擄紱鍏朵粬绗笁鏂圭珯鐐规殏鏈姞閫傞厤鍣紝鍚庣画鍙寜鍚屾牱缁撴瀯鎵┿€�

## 璐﹀彿鐧诲綍鎬佹帴鍏ワ紙v4.0锛�

- 閰嶇疆鏂囦欢 `local.env`锛堜笉杩涗唬鐮侊紝鍚姩鑷姩璇诲叆锛夛細
  - local.env 宸叉竻绌恒€佷笉鍐嶉殢鍖呭垎鍙戜换浣曡处鍙风櫥褰曟€侊紙鍘� v4 鏂囨。涓殑鍜挄 userId/userToken 涓庢墜鏈哄彿宸茬Щ闄わ級锛涢渶瑕佸挭鍜曠櫥褰曠嚎璺椂鑷鍦� local.env 濉� `MIGU_USER_ID` / `MIGU_TOKEN`銆�
  - `TENCENT_COOKIE=`锛堝緟濉細鑵捐浣撹偛 QQ 鐧诲綍鍚庣殑 Cookie锛�
- 鍜挄锛氭湁鐧诲綍鎬佹椂 playurl 鐢� 26000370 绛惧悕 + UserId/UserToken + `ddCalcu` 杩藉姞锛宍rateType` 渚濇璇� 5/4/3銆傚疄娴嬭处鍙烽潪閽荤煶浼氬憳锛�5/4 杩斿洖 `TIPS_NEED_MEMBER 412`锛�3 鍙敤涓� **CBA 鐩存挱瀹為檯瑙ｇ爜 1920脳1080**锛堝澶╂触 vs 鍖椾含銆侀潚宀� vs 娣卞湷绛変粖鏃� 7 鍦� CBA 鍏ㄩ儴鏈� 4~5 璺挭鍜曠嚎璺細璧涘満鍘熷０/涓婚槦/瑙ｈ/鐞冩惌瀛愶級锛汵BA 鍜挄绾胯矾杩斿洖 `TIPS_NEED_MEMBER`锛堥渶閽荤煶浼氬憳锛夈€�
- 鎺掑簭璋冩暣锛歚瀹樻柟骞冲彴锛堝挭鍜�/鑵捐锛�> 88鐪嬬悆 > IPTV 棰戦亾`锛岀粍鍐呯敾璐ㄤ紭鍏堛€佸欢杩熸涔嬶紱CBA 鏈夊挭鍜曟簮鏃惰嚜鍔ㄩ€夊挭鍜� 1080p銆�
- 鎬ц兘锛歚collectSources` 鍏堝苟鍙戝彇鍜挄/鑵捐/88鐪嬬悆锛屼换浣曚竴璺� ok 灏变笉绛� IPTV 鎺㈡椿锛堝師鍏堥娆′細鎷� 10 绉掞級銆�
- 楠岃瘉锛歚/api/streams?id=tc-100008-100110775` 棣栭€� `鍜挄 路 璧涘満鍘熷０`锛岀晫闈㈡挱鏀� `1920脳1080`锛涙埅鍥� `shots/migu_login_play.png`銆�
  - local.env 宸叉竻绌恒€佷笉鍐嶉殢鍖呭垎鍙戜换浣曡处鍙风櫥褰曟€侊紙鍘� v4 鏂囨。涓殑鍜挄 userId/userToken 涓庢墜鏈哄彿宸茬Щ闄わ級锛涢渶瑕佸挭鍜曠櫥褰曠嚎璺椂鑷鍦� local.env 濉� `MIGU_USER_ID` / `MIGU_TOKEN`銆�

## 88kanqiu 瑙ｆ瀽淇 + NFL 鐩存挱婧愭帴鍏ワ紙v3.5锛�

- **88kanqiu 鍒楄〃姝ｅ垯淇**锛歚kqParseList` 鏃ф鍒欒姹� `<li class="list-group-item group-game-item">` 绱ц窡鍗� class锛屽疄闄� li 甯﹀ class锛堝 `list-group-item group-game-item live`锛夆啋 瑙ｆ瀽 0 鏉°€傛敼涓� `/<li class="list-group-item ([^"]*)">([\s\S]*?)<\/li>/g`锛宍/live-list-group-time/.test(cls)` 鍙栨棩鏈熴€乣/group-game-item/.test(cls)` 鍙栨瘮璧涖€傚疄娴� cat1 NBA 40 鍦恒€乧at2 CBA 49 鍦恒€乧at8 鑻辫秴 40 鍦猴紱cat25锛圢FL锛夎绔欐湰韬负绌哄垪琛ㄣ€�
- **楠岃瘉**锛歚/api/streams?id=tc-100008-100110762`锛圕BA 娣卞湷 vs 闈掑矝锛夎繑鍥� 11 鏉″€欓€夛細`88鐪嬬悆 路 绾胯矾X(鍘熷０)1 1080p 1461ms`銆乣鍥藉唴绾胯矾鈶� 720p 184ms`銆乣绾胯矾X1 720p 1435ms`銆乣鍥藉唴绾胯矾 M鈶� 118ms`锛坥k锛夛紱`绾胯矾鈶/`绾胯矾H2` 404銆傜洿鎾腑鐨� CBA 鍦烘 88kanqiu 鏈� 4鈥�9 鏉＄嚎璺紙`/live/{id}/source` 鐨� `links[]`锛宍slice(6,-2)` 鍚� base64 JSON锛夈€�
- **NFL 鐩存挱婧愰€傞厤鍣�**锛坄reedSources` / `reedMatches` / `reedResolve`锛宻erver.mjs 鏂板锛夛細
  - 鍒楄〃锛歚https://sportsurge.rocks/NFL/` 椤甸潰鍐� `fetch('https://reedstreams.pk/api/matches/all')`锛堢粡 CDP 鍙栵紝node 鐩磋繛瓒呮椂锛夈€傝繑鍥� 104 鍦哄叏浣撹偛璧涗簨锛屽叾涓� `category=american-football` 25 鍦猴紙NFL 15 + NCAA 10锛夛紝瀛楁 `id / title("Seattle Seahawks at Philadelphia Eagles") / league_name:"NFL" / date / ends_at / sources[{name, source, embedUrl}]`銆�
  - 鍖归厤锛歚title.toLowerCase()` 鍚屾椂鍖呭惈 `meta.away` 涓� `meta.home`锛圗SPN 鍏ㄥ悕锛夛紝`league_name` 鍚� NFL銆�
  - 瑙ｆ瀽锛歚sources[i].embedUrl`锛堝舰濡� `https://taifood-blog.asia/embed/nfl/2026-12-19/sea-phi`锛夆啋 澶嶇敤 `_cdpCaptureMedia(embedUrl, {wait:12000})` 鐢ㄦ棤澶� Chrome 鎵撳紑宓屽叆椤碉紝鍦� `Network.requestWillBeSent` 閲屾姄 `\.m3u8` 鈫� 褰㈠ `https://p19-common-sign.indianservers.st/secure/<32浣峵oken>/<绐楀彛璧�>/<绐楀彛姝�>/philadelphiaeagles_fox/index.m3u8`锛涚粨鏋滅紦瀛� 5 鍒嗛挓銆傚祵鍏ラ〉鐨� `/fetch` POST锛坆ody 涓� `nfl/2026-12-19/sea-phi`锛夎繑鍥� 255 瀛楄妭娣锋穯浣擄紙灏鹃儴鏄庢枃 `philadelphiaeagles_fox`锛夛紝token 鐢遍〉闈� js/wasm 鐢熸垚锛屼笉鑳介潤鎬佸鍒汇€�
  - 鎺㈡椿锛氬甫 `Referer: https://taifood-blog.asia/` 鎺㈡祴銆�**褰撳墠瀹炴祴锛�2026-12-18 21:40锛屾瘮璧涙湭寮€濮嬶級璇� m3u8 杩斿洖 HTTP 403**锛堣矾寰勫唴绐楀彛 `1797706800鈥�1797739200`锛屽嵆 2026-12-20 03:00鈥�12:00 CST锛孲EA@PHI 12-20 06:00 CST 寮€鐞冿紱绐楀彛鏈紑鍓� CDN 403锛夛紝鍊欓€夋樉绀� `NFL鐩存挱 路 HD | Fox [reed] HTTP 403`銆傚紑鐞冪獥鍙ｅ唴鏄惁鍙� 200 闇€鍒扮偣澶嶆祴銆�
  - 鍏朵粬鎺㈡祴缁撹锛歯flbite.rest/io 宸插彉鎴� parklogic 鍋滄斁椤碉紱nflbite1.live鈫抦ethstreams1.site 宸叉寕锛泂treameast.xyz銆孌omain Seized銆嶏紱v2.streameast.ga / sportsurge.net Cloudflare 403锛沚uffstreams.tv/vipbox.live 鏃� NFL 閾炬帴锛沬ptv-org us.m3u 宸叉棤 NFLNetwork/RedZone 鏉＄洰锛�0 鏉★級锛岀綉涓婃悳鍒扮殑 `23.237.104.106:8080/USA_NFL_NETWORK/index.m3u8` 404銆乣pb-we3ltka9xobj6.akamaized.net/master.m3u8` 403銆乣s.rocketdns.info:8080/...` 401锛汭PTV 姹犻噷 NFL 棰戦亾锛圢FLChannel锛夊綋鍓嶆棤 ok銆�
  - 鑵捐 NFL 浠� iretcode 1001锛堥渶 `TENCENT_COOKIE` 鐧诲綍鎬侊紝QQ 鐧诲綍 tcaptcha 鏈繃锛夈€�
- 浠ｇ爜浣嶇疆锛歚server.mjs` 鐨� `reedMatches / reedResolve / reedSources`锛坄collectSources` 閲� `needReed = /NFL/i.test(meta.type)` 鏃跺苟鍙戣皟鐢級锛涢噸鍚悗 pid 40484锛岀鍙� 5178銆�

## 鑵捐鐧诲綍鎬佹寔涔呭寲锛坴3.6锛�

- `ensureChrome()` 鏀逛负鍥哄畾 profile `C:\AIwork\nba-live\chrome-profile`锛堝彲鐢� `CHROME_PROFILE` 瑕嗙洊锛夛紝榛樿鏈夌晫闈㈠惎鍔ㄥ苟鎵撳紑 `https://v.qq.com/`锛坄CHROME_HEADLESS=1` 鍒囨棤澶达級銆傜櫥褰曚竴娆″悗 profile 璺ㄩ噸鍚繚鐣欍€�
- `refreshTencentCookie()`锛欳DP 鏂板缓鏍囩 鈫� 璁块棶 v.qq.com 鈫� `Network.getAllCookies` 鍙栨墍鏈� `*qq.com` 鍩� cookie 鈫� 鎷� `TENCENT_COOKIE=鈥 鍐� `local.env`锛堝幓閲嶆棫琛岋級骞剁儹鏇存柊 `process.env.TENCENT_COOKIE`锛屾棤闇€閲嶅惎銆�6 灏忔椂鑺傛祦闃熷垪锛屽苟鍙戜覆琛屻€�
- 瑙﹀彂锛氬惎鍔ㄥ悗 8 绉掕窇涓€娆★紱姣� 30 鍒嗛挓妫€鏌ワ紙瓒� 6h 鎵嶇湡鍒凤級锛沗GET /api/tencent/refresh` 寮哄埛锛沗GET /api/tencent/status` 鐪� `hasCookie/hasSkey/hasPSkey/last`锛沗tencentSources` 鏀跺埌 `iretcode 1001` 鏃跺己鍒蜂竴娆″苟閲嶈瘯銆�
- 瀹炴祴锛�2026-12-18 21:59锛夛細QQ 鐧诲綍鍚庢姄鍒� 75 涓� qq.com cookie锛宍TENCENT_COOKIE` 4055 瀛楃鍐欏叆 local.env锛涘叧閿櫥褰� cookie锛歚v_vuserid`/`v_vusession`/`v_vurefresh` 8760h锛�1 骞达級銆乣.graph.qq.com p_skey` session銆乣.ptlogin2.qq.com superkey/supertoken/superuin` session銆�
- 娉ㄦ剰锛歚skey` 涓嶉渶瑕佲€斺€擰Q 鐧诲綍鍚� v.qq.com 鐢ㄧ殑鏄� `p_skey` + `v_vusession`銆�
- 鑵捐娴侀獙璇侊細`info.zb.video.qq.com/?liveid=鈥 瀵瑰凡缁撴潫/鏈紑璧涚殑鍦烘鏃犺甯︿笉甯� cookie 閮借繑鍥� `iretcode 1001 路 鐩存挱鐘舵€佸紓甯竊锛屾墍浠ョ櫥褰曟€佹晥鏋滆绛変笅涓€鍦鸿吘璁湁鐩存挱 ID 鐨勭洿鎾紙NBA 12-19 08:00 闆烽渾 vs 榛勮渹 liveId 1398522400锛屽厤璐癸紱NFL 12-20 06:00 娴烽拱 vs 鑰侀拱 liveId 1783100900锛岄渶浼氬憳锛夋墠鑳界‘璁わ紱CBA 鍦ㄨ吘璁禌绋嬮噷 liveId 涓虹┖銆�
- 鍙€夛細`GET /api/games?key=nba` 绛夎禌绋嬩粛鏄叕寮€鎺ュ彛锛屼笉闇€瑕� cookie銆�

## 鍔ㄦ晥灞傦紙recent.design 椋庢牸锛寁3.2锛�

鏂板涓や釜鏂囦欢锛屼笉鏀逛笟鍔￠€昏緫锛屽叏閮� CSS/JS 娓愯繘澧炲己锛宍prefers-reduced-motion` 涓嬭嚜鍔ㄥ叧闂細

- `public/motion.css`锛氳璁� token `--spring: cubic-bezier(.34,1.56,.64,1)`銆乣--ease: cubic-bezier(.22,1,.36,1)`锛涢《鏍忔笎鍙樻壂鍏夌嚎 `lineSweep`锛涘搧鐗� logo hover 鏃� 12掳锛涜禌浜� Tab 婊戝姩鑳跺泭 `.tab-pill`锛坱ransform/width 0.52s spring锛宍switchTab` 鏃跺彧绉昏兌鍥婁笉閲嶅缓 Tab锛夛紱鑿滃崟椤电幆澧冨厜 `bgDrift` 20s锛涙繁鑹茶窇椹伅 `.ticker`锛�36px銆佸乏鍙虫笎闅愩€佺孩鐐� `dotPing`銆佸唴瀹瑰弻浠� `tickMove` 0鈫�-50% 鏃犵紳寰幆銆乭over 鏆傚仠銆佹潯鐩寜 鐩存挱涓啋鏈紑濮嬧啋宸茬粨鏉� 鍙栧墠 22 鏉★級锛涚瓫閫� chip 閿欏嘲寮瑰叆锛涙棩鏈熸牸 hover 涓婃诞 / 閫変腑涓嬪垝绾匡紱鍗＄墖 3D 鍊捐 + 杩藉厜锛坄perspective(1200px) rotateX/rotateY`銆乣--mx/--my` 寰勫悜楂樺厜銆乭over 鎶崌 3px锛夛紱姣斿垎鍙樺寲 `.g-num.bump` 寮硅烦 + 鍗＄墖 `.score-flash`锛涚洿鎾孩鐐� `gDotPing`锛涙寜閽祦鍏夈€佽〃鏍艰 hover銆佹暟鎹潯 `barGrow`锛涘脊灞� `fadeIn` + 闈㈡澘 `boxIn`锛堝洖寮癸級锛涙挱鏀惧櫒绾胯矾 chip 閿欏嘲 `chipIn`锛涙祬鑹查鏋跺睆鎵厜銆�
- `public/motion.js`锛歚moveTabPill(animate)`锛圧esizeObserver + resize 璺熼殢锛屾粴鍔ㄥ鍣ㄥ唴鑷姩琛ュ伩 scrollLeft锛夈€乣syncTabsActive()`銆乣initCardTilt()`锛坧ointermove 璁剧疆鍊捐涓庤拷鍏夊潗鏍囷紝鏈€澶х害 卤2掳锛屼粎 `hover:hover` 涓� `pointer:fine`锛宍prefers-reduced-motion` 鐩存帴璺宠繃锛夈€乣renderTicker()`锛堜粠 `state.games` 鐢熸垚锛屾椂闀挎寜瀹藉害 62px/s 鍙嶇畻锛屾棤璧涚▼鑷姩闅愯棌锛夈€乣initMotion()`銆�
- `public/app.js`锛歚renderGames()` 鏀瑰樊閲忔覆鏌撯€斺€斿崱鐗� id 闆嗗悎涓嶅彉鏃跺彧鍘熷湴鏇存柊 `.g-num` 姣斿垎锛堣Е鍙� bump/flash锛夊拰 `.g-state` 鑺傛锛屼笉鏁磋〃閲嶇粯銆佷笉鎵撴柇 hover/婊氬姩锛涙暣琛ㄩ噸缁樻椂 `animation-delay: calc(var(--i) * 46ms)` 閿欏嘲鍏ュ満锛沗loadGames()` 鎷垮埌璧涚▼鍚庤皟鐢� `renderTicker()`锛沗renderChips()` 杩藉姞 `animationDelay`銆�
- `public/index.html`锛氬紩鍏� `motion.css`銆乣motion.js`锛宍#games` 涓婃柟鍔犲叆 `#ticker`銆�
- 楠岃瘉锛歨eadless Chrome CDP 瀹炴祴 Tab 鍒囨崲鍚� `.tab-pill` 涓� `translateX(60px)`銆佸崱鐗� hover 鍚� `--rx=-1.01deg / --ry=1.38deg / --mx=84.5%`銆佹ā鎷熸瘮鍒� +2 鍚� `sameNode:true / bump:g-num bump / flash:g-card score-flash`銆佹妧鏈粺璁″脊灞傚紑鍚堟甯革紱鎴浘 `shots/mo_final_desktop.png`銆乣shots/mo_final_mobile.png`銆乣shots/mo_hover.png`銆乣shots/mo_modal.png`銆乣shots/mo_tab_mid.png`銆�

### 鑳屾櫙姘涘洿灞傦紙v3.3锛�

閽堝銆屾祬鑹查〉闈㈣儗鏅お绱犮€嶏細`#menu-view` / `#stats-view` 鍙犱簡 5 灞傝儗鏅紝鍏ㄩ儴绾� CSS + 涓€灏忔娉ㄥ叆鑴氭湰锛屾棤鍥剧墖璧勬簮锛�

- **绾稿簳 + 鍥涜鑹查浘**锛歚#menu-view,#stats-view` 鏀逛负鏆栫焊搴� `linear-gradient(180deg,#fbf8f1,#f3efe6 46%,#e8ecf5)` + 涓夌粍澶у緞鍚戞笎鍙橈紙鍙充笂钃濄€佸乏涓婃銆佸簳閮ㄦ湵绾級銆�
- **鐞冨満钃濆浘**锛歚--court-light` 鍐呰仈 SVG锛堣竟绾裤€佷腑绾裤€佷腑鍦堛€佷袱渚т笁鍒嗗姬銆佺綒鐞冨尯銆佺綒鐞冨湀銆佺绛愬湀銆佷腑绾垮埢搴︼級锛宍.bg-court` 瀹� `min(1320px,134vw)` 灞呬腑椤堕儴銆侀€忔槑搴� 0.5锛宍courtDrift` 28s 宸﹀彸 卤2掳 鎽嗗姩 + 涓婁笅 22px 婕傜Щ銆�
- **褰╄壊闆惧洟**锛歚.bg-orb.o1/o2/o3` 涓夊洟 `filter: blur(64px)` 鐨勬/钃�/澧ㄨ壊鍏夋枒锛宍orbA/orbB/orbC` 22鈥�30s 缂撴參浣嶇Щ缂╂斁銆�
- **鍗婅皟缃戠偣**锛歚.bg-dots` 鍙充笂瑙� 16px 鐐归樀锛堟繁鑹茬偣 + 閿欎綅鐧借壊鐐癸級锛屽緞鍚戦伄缃╂笎闅愩€�
- **绾哥汗棰楃矑**锛歚.bg-fx::after` 鐢� `feTurbulence` 鐢熸垚 200px 鍣偣璐村浘锛宍mix-blend-mode:multiply`锛岄€忔槑搴� 0.32銆�
- **娣辫壊椤舵爮**锛氶《閮ㄦ爮鍔犲乏姗欏彸钃濅袱鍥㈠厜鏅� + 绾靛悜娓愬彉锛屼笌娴呰壊椤佃鎺ャ€�
- **娉ㄥ叆鏂瑰紡**锛歚motion.js` 鐨� `mountBackdrop()` 鍦ㄥ垵濮嬪寲鏃剁粰 `#menu-view`銆乣#stats-view` 鍚� prepend 涓€涓� `.bg-fx`锛坈ourt / orb脳3 / dots锛夛紝鐖跺鍣� `isolation:isolate`锛屽唴瀹瑰缁堝湪鑳屾櫙涔嬩笂锛沗overflow:clip` 闃叉í鍚戞孩鍑猴紙瀹炴祴 `scrollWidth - clientWidth = 0`锛夈€�
- 楠岃瘉锛氭闈� 1440 / 绉诲姩 390 / 鏃ュ巻寮瑰眰 / NBA 鏁版嵁椤靛洓寮犳埅鍥撅紙`shots/bg_desktop.png`銆乣bg_mobile.png`銆乣bg_calendar.png`銆乣bg_stats.png`锛夊潎姝ｅ父锛屾棩鍘嗗脊灞傛湭琚鍒囥€�

### 鑳屾櫙缇庡寲 v3.4锛氶潚缁挎疆姹愶紙涓庢柊 logo 鍚岃壊绯伙級

- **閰嶈壊**锛氫粠涓婁竴鐗堢殑姗�/钃濋浘鍥㈡敼涓� logo 鐨勫ⅷ闈掆€旇杽鑽封€旀殩绾镐綋绯伙紱`--court-teal` 鐞冨満钃濆浘鎻忚竟 `#0d474c`銆侀€忔槑搴� 0.42锛沗#menu-view,#stats-view` 搴� `linear-gradient(180deg,#fcfbf6,#f3f1e9 44%,#e3efec)`锛屼笁鍥㈤浘鍒嗗埆 钖勮嵎 `rgba(90,212,196,.85)`銆佸ⅷ闈� `rgba(14,112,120,.72)`銆佹殩娌� `rgba(255,176,104,.55)`銆�
- **搴曢儴涓夊眰娉㈡氮**锛歚--wave-bg` 鍐呰仈 SVG锛�1600脳420锛宍preserveAspectRatio=none` 鎷夋弧瀹藉害锛涗笁鏉℃洸绾胯壊 `#c9efe8/.78`銆乣#84d9ce/.62`銆乣#3aa5a0/.46`锛夛紝`.bg-wave` 楂� `min(440px,44vh)` 璐村簳銆侀€忔槑搴� .72銆乣waveSway 18s` 涓婁笅 16px 鎽嗗姩骞惰交寰旱鍚戠缉鏀俱€�
- **椤舵爮**锛氭敼涓哄ⅷ闈掑簳 `rgba(8,30,34)` + 宸﹁杽鑽� `rgba(88,214,198,.20)`銆佸彸澧ㄩ潚 `rgba(12,86,96,.60)` 鍏夋檿銆�
- **缃戠偣**锛氭敼澧ㄩ潚 `rgba(12,74,80,.40)`銆�
- **鏍囬楂樺厜**锛歚#menu-view::before/#stats-view::before` 椤堕儴 220px 鐧借壊娓愰殣甯︼紝璁╂爣棰樺尯鏇翠寒銆佷笌涓嬫柟鍐呭鍒嗗眰銆�
- **娉ㄥ叆**锛歚motion.js` 鐨� `mountBackdrop()` 澧炲姞 `<i class="bg-wave"></i>`锛屼袱涓祬鑹茶鍥惧悇 6 灞傦紙court / orb脳3 / dots / wave锛夈€�
- 楠岃瘉锛氭闈㈤灞� `shots/bg2_desktop.png`銆佹粴鍒板簳 `shots/bg2_bottom.png`銆佺Щ鍔ㄧ `shots/bg2_mobile.png`銆丯BA 鏁版嵁椤� `shots/bg2_stats.png`锛沗hscroll=0`锛宍node --check` 閫氳繃銆�

## 鎾斁鍣ㄧ嚎璺尯婊氬姩淇紙v3.5锛�

- 绾胯矾寰堝鏃讹紙鍜挄/鑵捐/88鐪嬬悆/IPTV 鍚堣 20鈥�30 鏉★級锛岀嚎璺� chips 鍖轰笉鍐嶆妸搴曢儴銆岄噸鏂拌幏鍙栫嚎璺€嶉《鍑哄睆骞曪細`.line-chips` 璁句负鐙珛婊氬姩鍖猴紙`max-height:min(190px,26vh)`锛岀Щ鍔ㄧ `34vh`锛夛紝`.player-foot` 鍥哄畾鍦ㄦ渶搴曪紝寮瑰眰鏁翠綋 `max-height:calc(100vh - 32px)`锛岃棰戝尯 `flex:0 1 auto;min-height:100px` 闅忛珮搴︽敹缂╋紱`#chips` 鍐呭瓒呭嚭鏃跺姞 `.can-scroll`锛屼笂涓� 14/16px 娓愰殣鎻愮ず杩樻湁鏇村锛坢otion.js `initChipsFade` + ResizeObserver锛宎pp.js `renderChips` 缁撴潫鏃跺埛鏂帮級銆�
- CDP 瀹炴祴 1440脳900銆�29 鏉＄嚎璺細box 868px銆佽棰� 540px銆乧hips 鍙 190/鍐呭 272銆乫ooter 搴� 883 鈮� 900锛宍footVisible:true`锛屾寜閽€屸棌 鐩存挱涓€嶃€岄噸鏂拌幏鍙栫嚎璺€嶉兘鍦ㄥ睆骞曞唴锛涙埅鍥� `shots/kq_manychips.png`銆�

## 88鐪嬬悆鐢昏川鎻愬崌锛坴3.6锛�

- **鏍瑰洜**锛歚probe()` 閬囧埌涓绘竻鍗曟椂鎶� `url` 杩斿洖鎴愩€岀涓€涓瓙娓呭崟銆嶏紝`resolveGame()` 鐨� `Object.assign(c, p)` 鍙堟妸 `c.url` 瑕嗙洊鎴愯繖鏉″崟涓€瀛愭竻鍗曪紝hls.js 鍙湅鍒� 1 妗ｏ紝鍓嶇銆屾渶楂樸€嶉閫夋棤浠庡彂鎸ワ紱`qualityFromMaster()` 鍙 `RESOLUTION=`锛屾病鏈� RESOLUTION 鐨勪富娓呭崟锛�88鐪嬬悆 鐨� sportsteam 杞彂绾胯矾锛塦height=0` 琚帓鍒板悗闈€€佷篃鏄剧ず涓嶅嚭鐢昏川锛沗kqSources()` 涓婇檺 6 鏉★紝婧愮珯 12 鏉￠噷鐨� `鍘熷０1`銆乣鍘熷０2`銆乣H1`銆乣H2` 琚埅鎺夈€�
- **鏀规硶**锛坄server.mjs`锛夛細
  - `qualityFromMaster()` 鎹㈡垚 `masterVariants(text, base)`锛氳В鏋愬叏閮� `#EXT-X-STREAM-INF`锛屾敹 RESOLUTION 涓� BANDWIDTH锛屾寜 鍒嗚鲸鐜囬檷搴� 鈫� 鐮佺巼闄嶅簭鎺掋€�
  - `probe()` 涓绘竻鍗曞垎鏀細鎸夊簭浠庨珮鍒颁綆 fetch 瀛愭竻鍗曪紝鍙栫涓€涓� HTTP 200 鐨勪负 `top`锛沗top.height` 鏈夊氨鎶ュ畠鐨勫垎杈ㄧ巼锛屾病鏈夊氨鎶� `top` 鐨勫瓙娓呭崟鏂囨湰浜ょ粰 `detectMediaQuality()`锛堥娈� Range 512KB 鎵� H.264 SPS锛夋嬁鐪熷疄瀹介珮锛涜繑鍥� `url: top.url` 涓� `master: cur`銆�
  - `resolveGame()`锛歚if (p.ok && p.master) { c.entry = p.url; c.url = p.master; }` 鈥斺€� 鎾斁鍦板潃淇濈暀涓绘竻鍗曪紝hls.js 鎷垮埌鍏ㄩ儴鐮佺巼妗ｏ紝`pref='max'` 鑷姩閫夋渶楂樻。锛坄height*1e6 + bitrate`锛夛紱鏈€楂樻。瀛愭竻鍗曡鍦� `entry`銆�
  - `kqSources()` 涓婇檺 6 鈫� 12锛�12 鏉� 88鐪嬬悆 绾胯矾鍏ㄩ儴杩涘叆鎺㈡祴/灞曠ず銆�
- **楠岃瘉**锛氬緟閲嶅惎鏈嶅姟鍚庣湅 `/api/streams?id=tc-100000-10022600390`锛坘q 椤瑰簲甯︾湡瀹� height 涓� master url锛夈€�

## 鐩存挱椤靛綍灞忥紙v3.7锛�

- **鍏ュ彛**锛氱洿鎾敾闈㈠彸涓婅鎮诞鑳跺泭鎸夐挳 `#rec-btn`锛坄public/index.html` / `.video-wrap` 鍐咃級锛氱幓鐠冩嫙鎬佹繁鑹插簳 + 姣涚幓鐠冦€佺孩鑹插懠鍚哥偣锛坄recPulse` 2.4s 澶栨墿鍏夌幆锛夈€佹偓鍋滀笂娴� + 鏂滃悜楂樺厜鎵繃锛坄::after`锛夈€佺偣鍑荤缉鏀惧弽棣堬紱褰曞埗涓彉涓虹孩鑹叉笎鍙樺簳銆佸渾鐐瑰彉鐧借壊灏忔柟鍧楋紙鍋滄绗︼級銆佹寜閽枃瀛椼€屽仠姝€€�+ 绛夊璁℃椂 `00:00`锛涗繚瀛樹腑绂佺敤鏄剧ず銆屼繚瀛樹腑銆嶏紱`stats-open` 鏃惰嚜鍔ㄩ殣钘忋€傜Щ鍔ㄧ鏇村皬锛�32px 楂橈級銆�
- **褰曞埗**锛歚app.js` 鐨� `REC` 妯″潡銆備紭鍏� `video.captureStream()`锛圕hrome/Edge/Android Chrome锛屽惈闊宠建锛夛紱娌℃湁鍒欏洖閫€ canvas 30fps 閲嶇粯 + Web Audio锛坄createMediaElementSource`鈫抈MediaStreamDestination`锛夋帴澹伴煶锛圫afari锛夈€俙MediaRecorder` 鐮佺巼鎸夌敾闈㈤珮搴﹀彇 4鈥�12 Mbps锛坄height*11000` 閽冲湪 [4e6, 12e6]锛夛紝`start(1000)` 姣忕鍒囩墖锛屽崟娈典笂闄� 10 鍒嗛挓鑷姩鍋滐紱`closePlayer()` 鍏抽棴鎾斁灞傛椂鑷姩鍋滃苟淇濆瓨銆�
- **鐢佃剳淇濆瓨**锛氬仠姝㈠悗 `POST /api/recording?name=<涓诲闃�>`锛坆ody 涓� webm/mp4 浜岃繘鍒讹級锛宍server.mjs` 鐨� `handleRecordingUpload` 鐩存帴鍐欏叆 `%USERPROFILE%\Videos\瑙傛緶褰曞睆\瑙傛緶_<鍚�>_YYYYMMDD-HHmmss.webm`锛坄REC_DIR` 鐜鍙橀噺鍙敼锛夛紝4 GB 涓婇檺銆佸悓鍚嶅幓閲嶃€佸啓鍏ュけ璐ユ竻鐞嗗崐鎴愬搧锛涜繑鍥� `{ok,name,dir,size}`銆傛彁绀烘潯甯︺€屾墦寮€鏂囦欢澶广€嶆寜閽� 鈫� `GET /api/recording/reveal?name=` 鈫� `explorer.exe /select,<file>` 瀹氫綅鏂囦欢銆備笂浼犲け璐ュ垯鍥為€€娴忚鍣� `<a download>` 涓嬭浇銆�
- **鎵嬫満淇濆瓨**锛歚recIsMobile()`锛坈oarse pointer 鎴� UA锛夊垽瀹氾紱鍋滄鍚庤嚜鍔ㄨ皟 `navigator.share({files})` 鍞よ捣绯荤粺鍒嗕韩锛坕OS銆屼繚瀛樿棰戙€嶁啋鐩稿唽 / Android銆岀浉鍐屻€嶏級锛岃鎷掓垨涓嶅彲鐢ㄦ椂鎻愮ず鏉″嚭鐜般€屼繚瀛樺埌鐩稿唽銆嶆寜閽噸璇曪紝浠嶄笉鏀寔鍒欎笅杞姐€俙navigator.canShare` 鍒ゅ畾锛宍AbortError/NotAllowedError` 缁欐寜閽€佸叾瀹冮敊璇蛋涓嬭浇鍏滃簳銆�
- **鎻愮ず**锛氬睆骞曞簳閮ㄥ眳涓� `.rec-toast` 鐘舵€佹潯锛堟垚鍔�/璀﹀憡/褰曞埗涓�/杩涜涓洓鎬侊級锛氥€屽凡淇濆瓨鍒� 瑙嗛\瑙傛緶褰曞睆銆嶃€屽凡浜ょ粰绯荤粺淇濆瓨銆嶃€岀敾闈㈣繕娌″嚭鏉ャ€嶃€屾祻瑙堝櫒涓嶆敮鎸佸綍灞忋€嶃€屽崟娈典笂闄� 10 鍒嗛挓銆嶇瓑锛�6鈥�12s 鑷姩娣″嚭銆�
- **楠岃瘉**锛氭湰鏈� shell锛坧wsh锛変笉鍙敤锛屾湰杞彧鏀逛簡浠ｇ爜鏈窇鑷姩鍖栧疄娴嬶紱閲嶅惎 `node server.mjs` 鍚庣敓鏁堛€�

## 鍏ㄥ睆锛坴3.8锛�

- **鏁村潡鐢婚潰杩涘叏灞�**锛氭柊澧� `#fs-btn`锛坄.v-tools` 鍐咃紝涓庡綍灞忔寜閽悓娆剧幓鐠冨渾閽細鍥涜灞曞紑/鏀舵嫝鍥炬爣锛宍.on` 鍒囨崲锛夛紱鐐瑰嚮 鈫� `video-wrap.requestFullscreen()`锛宍video-wrap:fullscreen` 璁句负 `position:fixed; inset:0; 100vw脳100vh; aspect-ratio:auto; max-height:none`锛宍video` `object-fit:contain`銆傚綍灞忔寜閽€佸叏灞忔寜閽窡鐫€鐣欏湪鍙充笂瑙掋€�
- **鍏ュ彛**锛氭寜閽偣鍑汇€佽棰戝弻鍑伙紙浠� pointer:fine锛夈€侀敭鐩� `F`锛沗Esc` 鐢辨祻瑙堝櫒閫€鍑哄叏灞忋€傛闈㈢鐢� CSS 闅愯棌鍘熺敓鎺т欢鍏ㄥ睆鎸夐挳锛坄video::-webkit-media-controls-fullscreen-button{display:none}`锛宍@media (hover:hover) and (pointer:fine)`锛夛紝鍙屽嚮 `preventDefault` 璧� wrapper 鍏ㄥ睆銆俰Phone Safari 鏃犲厓绱犲叏灞� API 鏃跺洖閫€ `video.webkitEnterFullscreen()`锛堟鏃跺綍灞忔寜閽笉鍙锛夈€�
- **鍏ㄥ睆閿佹渶楂樼敾璐�**锛歚fullscreenchange` 鈫� `onFsChange()` 鈫� `state._fsMaxQuality()`锛歚hls.currentLevel = bestIndex()`銆乣qEl.value='max'`锛涢€€鍑哄叏灞� 鈫� `state._fsRestoreQuality()` 鈫� `applyPref()` 杩樺師鐢ㄦ埛閫夐」銆傚叏灞忔湡闂� `onWait`锛堝崱椤� 3.5s 鑷姩闄� auto锛夊姞浜� `!isWrapFullscreen()` 淇濇姢锛屼笉浼氭妸鐢昏川鍒囦綆锛沗destroyHls()` 娓呯┖涓や釜 hook銆�
- **鏀跺熬**锛歚closePlayer()` 鍏� `exitWrapFullscreen()`锛涘垏鍒般€屾妧鏈粺璁°€嶄篃浼氶€€鍑哄叏灞忥紙`setPlayerTab` 鍐咃級銆�
- **楠岃瘉**锛歴hell 浠嶄笉鍙敤锛屾湭璺戣嚜鍔ㄥ寲瀹炴祴锛涢噸鍚湇鍔″苟鍒锋柊椤甸潰鍚庣敓鏁堛€�

## Design System 閲嶆瀯锛歵oken 鍖� + 缁勪欢灞傦紙v3.9锛�

- **鏂板鏂囦欢**锛歚public/tokens.css`锛圥rimitive 鈫� Semantic 涓ゅ眰 token锛夈€乣public/design.css`锛堢粍浠跺眰锛屽彧娑堣垂璇箟 token锛夈€俙index.html` 鍔犺浇椤哄簭鏀逛负 `tokens.css 鈫� style.css 鈫� motion.css 鈫� design.css`锛沗theme-color` 鏀� `#0B2E35`銆傛棫 `style.css` 涓嶅姩锛屼綔涓哄洖閫€搴曘€�
- **涓夐亾 token**锛氣憼 Primitive锛歩nk锛堝ⅷ闈� #0B2E35鈥︼級銆乤mber锛堣兘閲忔 #FF6A1A锛夈€乥lue銆乶eutral 9 闃躲€乻tatus銆乨ark surface锛堥《鏍�/鎾斁鍣� `--dk-*`锛夈€傗憽 Semantic锛歚--surface-page/1/2/3`銆乣--text-1/2/3`銆乣--border-1/2`銆乣--action-bg/fg`銆乣--live/ok/warn/danger`銆乣--viz-home/away/track`銆傗憿 灏哄害锛歚--fs-2xs鈥�--fs-4xl` + `--fs-display:clamp(26px,2.6vw,32px)`銆乣--lh-*`銆乣--fw-*`銆乣--ls-*`锛沗--sp-1鈥�16`锛�4/8/12/16/20/24/28/32/40/48/64锛夈€�
- **瑙嗚灞傜骇 L0鈥揕4**锛歀0 椤甸潰搴� `--surface-page` + 姘涘洿灞傦紙鐞冨満/闆惧洟/缃戠偣/娉㈡氮 閫忔槑搴﹂檷鍒� .2鈥�.42锛夆啋 L1 闈㈡澘 `--surface-1`+`--elev-1` 鈫� L2 鍗＄墖 `--elev-1/2` 鈫� L3 鍗″唴宓� `--surface-2`+`--border-1` 鈫� L4 娴眰 `--elev-4`銆�
- **鐣欑櫧姣斾緥**锛歚--page-max:1080px`銆乣--pad-page-x:max(16px,50vw-540px)`銆佹闈� top 32 / bottom 64锛堟墜鏈� 20/40锛夛紱`--gap-section:40`锛堟墜鏈� 24锛夆啋 `--gap-card:16`锛�12锛夆啋 `--pad-card:20`锛�16锛夆啋 `--gap-group:12`锛�8锛夆啋 `--gap-inline:8`锛�4锛夈€傛瘮渚� 10:4:5:3:2锛堜互 4pt 涓� 1锛夈€�
- **鍦嗚 / 闃村奖**锛歚--r-xs 6 / sm 8 / md 10 / lg 16 / xl 20 / 2xl 24 / pill`锛堝崱鐗囨棫 2px 鏂硅鍏ㄩ儴缁熶竴涓� 16锛夛紱`--elev-1鈥�4` 鍥涚骇闃村奖锛沗--dur-1鈥�4`銆乣--ease-out/in-out/spring`锛沗--z-sticky/pop/layer/card/toast`銆�
- **缁勪欢瑕嗙洊**锛歵opbar锛�56 楂樸€佸搧鐗屽ⅷ闈掑簳銆乼ab pill锛夈€乣#menu-view`/`#stats-view` 澶栧３銆乣.m-title`銆乴eague `.lg-chip`锛�36 楂橈級銆乣.m-bar`+鏃ュ巻鎸夐挳+`.m-day`+`.m-cal-pop`銆乣.ticker`銆乣.g-card`锛堝渾瑙� 16銆佷富鍖� 20/24 padding銆乣g-num` 40px銆乣.g-btn` 42 楂樺渾瑙� 10銆乣.g-leaders` 360 鍒楋級銆乣#stats-view .stats-block`锛坓ap 40銆乸adding 24銆佸渾瑙� 16锛夈€佽〃鏍艰 `--row-py 11px`銆乣.leaders`銆乣.player-box`锛堝渾瑙� 20銆�1040 瀹斤級銆乣.chip`銆乣.stats-panel` 鏁村 `.hp-*`锛堝眬閮� `--sp-*` 鍙橀噺锛屽崱 16 鍦嗚銆佽〃澶� 11.5px銆佽 10px銆丳K 杞� 8px锛夈€乣.pc-*` 鐞冨憳鍗°€乣.bracket-card` 鎹㈠ⅷ闈掓笎鍙樸€�
- **鏃犻殰纰�**锛氬叏灞€ `:focus-visible` 2px 澧ㄩ潚 outline锛涚Щ鍔ㄧ瑙﹀睆 `@media(pointer:coarse)` 鍙偣鍏冪礌鏈€灏� 44px锛涙暟瀛楃粺涓€ `font-variant-numeric:tabular-nums`锛沗prefers-reduced-motion` 鍏滃簳銆�
- **瀛椾綋**锛歚--font-display` 浼樺厛 Fira Sans / Fira Code锛堝彲閫夛紝鏈湴鏈鍒欏洖閫€绯荤粺瀛椾綋锛屾棤澶栭摼渚濊禆锛夈€�
- **楠岃瘉**锛歱wsh 浠� `spawn 鈥� pwsh.exe ENOENT`锛屾湰杞湭璺戞祻瑙堝櫒瀹炴祴锛涢噸鍚湇鍔″苟鍒锋柊鍗冲彲锛圕SS 鏂囦欢鏀瑰姩鏃犻渶閲嶅惎锛屽埛鏂板己鍒剁紦瀛樺嵆鍙級銆�

## 璧涘崥鏈嬪厠涓婚锛坴3.10锛屽凡琚� v3.11 鍥介涓婚鏇挎崲锛宑yber.css 宸插垹闄わ級

- **鍒囨崲**锛歚<html data-theme="cyber">` 榛樿璧涘崥锛涢《鏍� `#btn-theme`锛坄CYBER` / `娴呰壊`锛夊垏鎹紝鍐� `localStorage['gl-theme']`锛坄cyber` | `light`锛夛紝`<head>` 鍐呰仈鑴氭湰鍦� CSS 鍓嶈涓€娆￠伩鍏嶉棯鐑侊紱鍒囨崲鏃跺悓姝� `meta[name=theme-color]`锛坄#05070C` / `#0B2E35`锛夈€傛祬鑹插嵆鍘� v3.9 涓婚锛堝幓鎺� `data-theme`锛夈€�
- **鏂囦欢**锛氭柊澧� `public/cyber.css`锛堝敮涓€鏂板锛沗index.html` 閲屾帓鍦� `design.css` 涔嬪悗锛夈€傛墍鏈夎鍒欎互 `html[data-theme="cyber"]` 闄愬畾锛屼笉鏀瑰竷灞€銆�
- **Token 瑕嗙洊**锛堝湪 `html[data-theme="cyber"]` 鍧楀唴閲嶅畾涔夎涔夊眰锛夛細`--cy-*` 闇撹櫣 Primitive锛堥潚 `#00F0FF`銆佸搧绾� `#FF2E88`銆侀粍 `#FFE600`銆佺传 `#9A5CFF`銆佹繁搴� `#02040A鈥�#16324A`锛夛紱`--surface-page #05070C / surface-1 #0A1018 / 2 #0E1622 / 3 #142030`锛沗--text-1 #E6F7FF / 2 #9FB8C8 / 3 #6B8598`锛沗--border-*` 鍗婇€忔槑闈� `rgba(0,240,255,.16/.30/.55)`锛沗--action-bg #00F0FF`锛沗--live #FF3B6B`銆乣--ok #3DF5A0`銆乣--warn/--accent #FFE600`銆乣--danger #FF4D6D`锛沗--viz-home/away` 闈�/鍝佺孩锛沗--dk-*` 鍏ㄩ儴鍘嬫殫銆乣--dk-line rgba(0,240,255,.26)`锛沗--elev-1鈥�4` 鏀归湏铏硅緣鍏夛紱`--font-display` Orbitron/Consolas 鍥為€€銆乣--font-num` Share Tech Mono/Consolas 鍥為€€銆�
- **璐ㄦ劅灞�**锛歚body::before` 鍥哄畾鎵弿绾匡紙1px/3px锛宱pacity .45锛寊 9000锛宲ointer-events none锛�+ `body::after` 鏆楄涓庡乏鍙宠壊鏁ｏ紙z 8999锛夛紱`#menu-view/#stats-view` 44px 缃戞牸搴� + 闈�/鍝佺孩寰勫悜闇撹櫣 + 娣辫壊绾靛悜娓愬彉锛宍.bg-fx` 鏃ф按澧ㄦ皼鍥村眰闅愯棌锛涢《鏍忓ⅷ闈掗粦娓愬彉 + 闈�/鍝佺孩鎵厜涓嬭竟锛坄lineSweep 6s`锛夛紱鏍囬 `.m-title` 闇撹櫣+鑹叉暎 text-shadow锛沗cyFlicker` 7s 杞诲井闂睆锛坮educed-motion 鍏抽棴锛夈€�
- **缁勪欢**锛歚.brand-name` 绛夊鍙戝厜銆乣.tab-pill` 闈掔传娓愬彉銆乣.tab.active` 娣卞瓧锛沗.lg-chip` / `.g-btn` / `.chip` / `.m-cal-pop` / `.stats-block` 鍏ㄩ儴鏂硅 4鈥�8px銆侀潚鎻忚竟銆乤ctive 闈掕緣鍏夛紱`.g-card` 娣辫壊娓愬彉 + 椤跺乏 2px 闈掕壊鍏夋潯锛坄::before`锛屼笉涓� motion 鐨� `::after` 杩藉厜鍐茬獊锛�+ hover 闈掕竟锛沗.g-num` 绛夊鍙戝厜锛沗.g-leaders` 鐙珛搴曪紱`.ticker` 榛戝簳闈掕竟榛� badge锛沗#stats-view` 琛ㄥご/琛ㄦ牸绛夊闈掑瓧銆乭over 闈掑簳锛涙挱鏀惧櫒 `.player-box` 8px 鍦嗚闈掕竟 + 澶栬緣鍏夈€乣.ptab.active` 闈掍笅鍒掔嚎銆乣.chip.active` 闈掑簳杈夊厜锛沗.rec-btn.recording` 鍝佺孩锛沗.hp-*` 鎶€鏈粺璁″叏閮ㄦ繁鑹诧紙澶村浘 `#082533鈫�#040A12`銆佸崱 `#08101A` 闈掕竟銆佽〃澶� `#0A1624`銆乣.hp-p .st` 榛勩€佹暟瀛楃瓑瀹斤級锛沗.pc-*` 鐞冨憳鍗℃繁鑹查潚杈广€乣.pc-tag` 闈掕兌鍥娿€�
- **楠岃瘉**锛歱wsh 浠� `spawn 鈥� pwsh.exe ENOENT`锛屾湭璺戞祻瑙堝櫒瀹炴祴锛涘埛鏂伴〉闈紙寮哄埛锛夌珛鍗崇敓鏁堬紝鍒囧洖娴呰壊鐐归《鏍� `CYBER` 鎸夐挳涓や笅鍗冲彲瀵规瘮銆�

## 鍥介鎰忓涓婚锛坴3.11锛屾浛鎹㈣禌鍗氫富棰橈級

- **鍒囨崲**锛歚<html data-theme="ink">` 榛樿鍥介锛涢《鏍� `#btn-theme`锛坄鍥介` / `绱犻泤`锛夊垏鎹紝`localStorage['gl-theme']`锛坄ink` | `light`锛夛紱`<head>` 鍐呰仈鑴氭湰鍦� CSS 鍓嶅垽瀹氾細`light` 鎵嶅幓鎺� `data-theme`锛屽惁鍒欏己鍒� `ink`锛堟棫鐨� `cyber` 鍊艰嚜鍔ㄥ綊鍒� `ink`锛夛紱鍒囨崲鍚屾 `meta[name=theme-color]`锛坄#14211F` / `#0B2E35`锛夈€俙绱犻泤` 鍗� v3.9 鐨勫ⅷ闈掓祬鑹蹭富棰樸€�
- **鏂囦欢**锛氭柊澧� `public/ink.css`锛堝垹闄� `public/cyber.css`锛夛紝`index.html` 閲� `ink.css` 鎺掑湪 `design.css` 涔嬪悗锛涙墍鏈夎鍒欎互 `html[data-theme="ink"]` 闄愬畾锛屼笉鏀瑰竷灞€涓� DOM锛堥櫎 `m-title::before` 鐨勩€岃銆嶅嵃绔狅級銆�
- **Primitive**锛氬绾� `--in-paper #F4EFE3 / -2 #EFE8D8 / -3 #E6DEC9 / --in-white #FBF8EF`锛涘ⅷ `--in-ink #1B2624 / -2 #3E4C48 / -3 #6E7B75`锛涚嚎 `--in-line #DDD3BC / -2 #C9BBA0 / -3 #B4A684`锛涢潚缁匡紙鍙栬嚜 logo锛塦--in-teal #2F7E88 / -2 #3F9199 / -3 #8DBFBE`锛涙湵鐮� `--in-cinnabar #C2452E / -2 #A5351F / -3 #E0623F`锛涢噾 `--in-gold #B8935A / -2 #D6B77F`锛涘ⅷ澶� `--in-night #14211F / -2 #0E1817`銆�
- **Semantic 瑕嗙洊**锛歚--surface-page #F4EFE3 / surface-1 #FBF8EF / 2 #F3EDDF / 3 #EAE3D2 / inset #F7F2E7`锛沗--text-1 #1B2624 / 2 #47554F / 3 #7A857F`锛沗--border-1 #E1D8C4 / 2 #CFC3A9 / strong #B3A688`锛沗--action-bg #2F7E88`銆乣--action-fg #FBF8EF`銆乣--focus/--live/--accent/--viz-home #C2452E`銆乣--viz-away #2F7E88`銆乣--viz-track #E8E0CD`銆乣--ok #4E8A62`銆乣--warn #A8781E`銆乣--danger #B23A2A`锛沗--dk-*` 鏀瑰ⅷ澶滐紙`#0B1211鈥�#3A5852`銆乣--dk-line #2A3E3A`銆乣--dk-text #F3EDDF`锛夛紱鍦嗚鏀跺皬锛坄--r-xs 4 鈥� --r-xl 14`锛夛紱`--elev-*` 鏀圭焊闈㈠眰娆★紙鍐呯櫧楂樺厜 + 鏆栬壊鎶曞奖锛夈€�
- **瀛椾綋**锛歚--font-display` = STKaiti/KaiTi/FangSong/Noto Serif SC/SimSun 鍥為€€锛堟爣棰樸€佽仈璧涜姱鐗囥€佺粺璁￠〉 h2銆佹挱鏀惧櫒鏍囬璧版シ/瀹嬶級锛沗--font-num` = Baskerville/Georgia/STKaiti 鍥為€€锛堟瘮鍒嗐€佹棩鏈熸暟瀛椼€佹帓鍚嶏級锛涙鏂� `--font-sans` 涓嶅彉銆�
- **璐ㄦ劅灞�**锛歚body::before` 绾哥氦缁达紙妯珫 repeating-linear-gradient锛宮ultiply锛寊 9000锛�+ `body::after` 绾歌竟鍋氭棫鏆楄锛坮adial锛寊 8999锛夛紱`#menu-view/#stats-view` 瀹ｇ焊娓愬彉 + 搴曢儴杩滃北 SVG锛堝弻宄伴潚缁�/澧ㄨ壊锛宒ata URI锛�280px 楂橈級+ 涓ゅ洟娣￠潚/娣℃湵寰勫悜鏅曟煋锛沗.bg-fx` 鏃ф按澧ㄥ姩鐢诲眰闅愯棌锛沗#menu-view::before` 椤堕儴鐧藉厜鍑忓急涓� .7銆�
- **椤舵爮**锛氬ⅷ澶滄笎鍙橈紙`#182927鈫�#0F1B1A`锛�+ 閲戣壊 1px 涓嬭竟 + 閲�/鏈辨壂鍏夌嚎锛�12s锛夛紱鍝佺墝鍚嶆シ浣撳姞瀛楄窛 `#F3EAD6`锛宻logan 閲� `rgba(214,183,127,.72)`锛泃ab-pill 闈掔豢娓愬彉锛坄#3F9199鈫�#27646C`锛夈€乼ab 鏂囧瓧妤蜂綋绫宠壊锛沗.icon-btn` 绫宠壊寰€忔槑搴曘€�
- **鏍囬涓庤姱鐗�**锛歚.m-title` 妤蜂綋 + 宸︿晶銆岃銆嶅瓧鏈辩爞鍗帮紙36脳36 鍦嗚 5銆佸唴鎻忚竟銆乣linear-gradient(160deg,#D0583B,#A5351F)`锛夛紱鑱旇禌鑺墖绾哥櫧 + 澧ㄧ嚎锛屾縺娲讳负鏈辩爞鍗扮孩娓愬彉锛坄#CE5237鈫�#A5351F`锛夛紝鏂囧瓧绫崇櫧銆�
- **鏃ユ湡/璧涘巻**锛歚.m-bar` 绾哥櫧鍦嗚 8锛沗.m-day.active::before` 鏈辩爞涓嬪垝绾裤€乣.m-day.has::after` 闈掔豢鐐癸紱`.m-cal-pop` 绾哥櫧鍦嗚 8锛岄€変腑鏍兼湵鐮傚～鍏呭渾瑙� 4锛屼粖鏃ユ暟瀛楁湵鐮傘€�
- **璺戦┈鐏�**锛歚#14211F` 澧ㄥ搴� + 閲戠嚎杈癸紝badge 閲戝瓧 `#D6B77F`銆佺洿鎾偣 `#E0623F`銆�
- **姣旇禌鍗�**锛歚#FDFAF2鈫�#F8F3E6` 绾搁潰娓愬彉銆�8px 鍦嗚銆佸ⅷ绾胯竟锛涘崱椤� 1px 閲戠嚎锛坄::before`锛屼笉鍐茬獊 motion 鐨� `::after` 杩藉厜鈥斺€旇拷鍏夋敼娣℃湵 `rgba(194,69,46,.05)`锛夛紱姣斿垎 `--font-num` 瀹嬩綋澧ㄨ壊锛沗瑙傜湅` 鎸夐挳闈掔豢瀹炲績锛坄#3C8C95鈫�#286A72`锛岀背鐧藉瓧锛夛紝`鎶€鏈粺璁 绾哥櫧鎻忚竟锛涙湰鍦轰箣鏄熶晶鏍� `#F7F2E4`锛涚洿鎾偣/姣斿垎璺冲姩楂樹寒鏈辩爞銆�
- **鏁版嵁椤�**锛歚.stats-block` 绾哥櫧鍦嗚 10锛沗h2` 妤蜂綋 + 宸︿晶鏈辩爞绔栨潯锛涘垎鍖哄悕锛坄.conf-name`锛夊ⅷ缁挎í鏉� `#21332F鈫�#162421` 绫崇櫧瀛楋紱琛ㄦ牸 hover 娣￠潚 `rgba(47,126,136,.06)`锛沗.tabs.sub .tab.active` 鏈辩爞鍗扮孩锛涙暟鎹鍓嶄笁鍚嶆閲戣壊銆�
- **鎾斁鍣�**锛氬ⅷ澶滄 `#121D1B` + 閲戠嚎杈广€佸渾瑙� 10锛沗.ptab.active` 闈掔豢涓嬪垝绾匡紱`.chip` 澧ㄩ潚鑳跺泭锛堝渾瑙� 6锛夈€乤ctive 闈掔豢娓愬彉锛沗.match-title` 妤蜂綋銆�
- **鎶€鏈粺璁� / 鐞冨憳鍗�**锛歚.stats-panel` 灞€閮� `--hp-*` 鍏ㄩ儴绾稿ⅷ鍊硷紝澶村浘澧ㄧ豢娓愬彉 `#243C36鈫�#111C1A` + 閲戠嚎搴曡竟锛屽崱鐗囩焊鐧藉渾瑙� 8锛岃〃澶� `#F2ECDC`锛宍.hp-p .st` 鏈辩爞锛沗#pc-body` 绾哥櫧鍦嗚 14 + 澧ㄧ嚎杈癸紝`.pc-avg` 绾歌壊鍐呭祵锛屾暟瀛� `--font-num`銆�
- **楠岃瘉**锛歱wsh 浠嶄笉鍙敤锛坰pawn pwsh.exe ENOENT锛夛紝鏈疆鏈窇娴忚鍣ㄥ疄娴嬶紱鍒锋柊锛圕trl+F5锛夊嵆鐢熸晥锛岀偣椤舵爮 `鍥介` 鎸夐挳鍙垏鍥炵礌闆呬富棰樸€�

## 涓変富棰樺垏鎹� + 璧涘崥 v2锛坴3.12锛�

- **涓夌涓婚**锛歚鍥介锛坕nk锛塦 鈫� `璧涘崥锛坈yber锛塦 鈫� `绱犻泤锛坙ight锛屽幓鎺� data-theme锛塦锛岄《鏍� `#btn-theme` 鍗曞嚮寰幆锛堟寜閽枃瀛楅殢褰撳墠涓婚鏄剧ず 鍥介/璧涘崥/绱犻泤锛夛紝鍐� `localStorage['gl-theme']`锛沗<head>` 鍐呰仈鑴氭湰鍏堣涓€娆★細`light` 鍘� attr銆乣cyber` 璁� cyber銆佸叾浣欎竴寰� `ink`锛沗meta theme-color` 鍚屾锛坕nk `#14211F`銆乧yber `#05070C`銆乴ight `#0B2E35`锛夈€�
- **鏂囦欢**锛氶噸鏂板姞鍏� `public/cyber.css`锛坴2 浼樺寲鐗堬紝`index.html` 閲屾帓鍦� `ink.css` 涔嬪悗锛夛紱鍏ㄩ儴瑙勫垯闄愬畾鍦� `html[data-theme="cyber"]`锛屼笉鏀瑰竷灞€涓� DOM銆�
- **璧涘崥 v2 浼樺寲锛堝姣� v1锛�**锛�
  - 闇撹櫣鍙粰浜や簰涓庢瘮鍒�/鏁板瓧锛屾鏂囦笌鏁版嵁琛ㄥ洖鍒伴珮瀵规瘮鍐风櫧锛坄--text-1 #E9F6FF`銆佽〃鏍� td `#D6EAF6`锛夛紝鍘绘帀鍏ㄧ珯鍙戝厜/鍏ㄧ瓑瀹藉鑷寸殑鍙鎬т笅闄嶏紱
  - 鎵弿绾� opacity .34銆佽妭璺� 3px锛屾殫瑙� z 8999锛涘簳缃戞牸 48px + 闈�/鍝佺孩寰勫悜鏅曟煋琛板噺鏀剁獎锛�
  - 鍦嗚缁熶竴 3鈥�10px锛沗--elev-*` 杈夊厜鍗婂緞鏀跺皬锛�-18px ~ -22px锛夛紱鍗＄墖鍙充笂 14px 闈掕壊 HUD 瑙掓爣锛坄.g-card::before`銆乣.stats-block::before`锛夛紝motion 鐨� `::after` 杩藉厜鏀归潚 `rgba(34,230,255,.08)`锛�
  - 瀛椾綋锛歚--font-display: Bahnschrift / DIN Alternate / Rajdhani / Orbitron`锛圵in10+ 鑷甫 DIN 椋庯級銆乣--font-num: Cascadia Mono / Consolas`锛�
  - 閰嶈壊锛歚--action-bg #22E6FF`銆乣--live/--danger #FF4D6D`銆乣--accent/--focus #FF3D9A`銆乣--warn #FFE14D`銆乣--ok #46F0A8`銆乣--viz-home #22E6FF`銆乣--viz-away #FF3D9A`銆乣--dk-*` 娣辩┖锛坄#02040A鈥�#1F3A50`銆乣--dk-line rgba(90,220,255,.22)`锛夛紱
  - 姣旇禌鍗★細`linear-gradient(180deg,#0B1524,#070D18)` + 闈掕竟 hover 杈夊厜锛沗瑙傜湅` 闈掑簳娣卞瓧銆乣鎶€鏈粺璁 娣卞簳闈掕竟锛沗.g-leaders` `#080F1C`锛涙瘮鍒嗛潚鐧界瓑瀹� + `numPopCy` 璺冲姩锛涚洿鎾偣鍝佺孩鍙戝厜锛�
  - 鏁版嵁椤碉細`.stats-block` `rgba(9,16,29,.92)` 闈掕竟 + HUD 瑙掓爣锛沨2 闈�/鍝佺孩绔栨潯锛涘垎鍖哄悕闈掓笎鍙樻潯锛涜〃鏍奸殧琛� `rgba(90,220,255,.025)`銆乭over `.08`锛涘瓙 tab 婵€娲婚潚搴曟繁瀛楋紱鍓嶄笁鍚嶆榛� `#FFE14D`锛�
  - 鎾斁鍣細`player-box #070E18` 闈掕竟銆乣.ptab.active` 闈掑簳娣卞瓧銆乣.chip` 4px 鍦嗚绛夊銆乤ctive 闈掕緣鍏夛紱
  - 鎶€鏈粺璁� `.stats-panel` 娣辫壊 `--hp-*`锛坄#0A1424/#0D1B2E`锛宍#050A14` 搴曪紝澶村浘 `#0B2A3C鈫�#040B14`锛夛紱鐞冨憳鍗� `#0A1220` 闈掕竟銆�
- **楠岃瘉**锛歱wsh 浠� `spawn 鈥� pwsh.exe ENOENT`锛屾湰杞湭璺戞祻瑙堝櫒瀹炴祴锛涘己鍒峰悗鐐归《鏍忎富棰樻寜閽笁娆″惊鐜嵆鍙姣斾笁绉嶉鏍笺€�

## 榛樿涓婚 / 绉诲姩绔爣璇� / 鍥介姣涚瑪瀛楋紙v3.13锛�

- 榛樿涓婚鏀逛负銆岀礌闆呫€嶏紙light锛屾棤 `data-theme`锛夛細`index.html` 鍘绘帀鍒濆 `data-theme="ink"`锛岄灞忚剼鏈彧鍦� `localStorage['gl-theme']` 涓� `ink` / `cyber` 鏃跺姞灞炴€э紱`app.js` `initTheme` 鐨� `ORDER` 鏀逛负 `['light','ink','cyber']`銆乣norm` 榛樿 `light`銆乣saved` 榛樿 `light`锛涙寜閽垵濮嬫枃妗堛€岀礌闆呫€嶏紝title銆屽垏鎹富棰橈細绱犻泤 鈫� 鍥介 鈫� 璧涘崥銆嶏紱`meta theme-color` 鍒濆 `#0B2E35`銆傛闈笌绉诲姩绔竴鑷达細绱犻泤 鈫� 鍥介 鈫� 璧涘崥 鈫� 绱犻泤 寰幆銆�
- 绉诲姩绔《鏍忔樉绀烘爣璇細`style.css` 鐨勯殣钘忚鍒欐敹绐勪负 `@media (min-width:721px) and (max-width:1180px)`锛涒墹720px 鏃� `.brand` 鏀� grid锛坙ogo 璺ㄤ袱琛岋紝鍙充晶 `瑙傛緶` + 鏍囪涓よ锛夛紝`.brand-slogan` 鏄剧ず锛�12px锛屼笉鎴柇锛屽疄娴嬪搴� 211px / 瑙嗗彛 390锛夈€�
- 鍥介姣涚瑪瀛楋細`public/fonts/STXINGKA.TTF`锛堝崕鏂囪妤凤紝4,016,288 瀛楄妭锛夐殢绔欑偣鎻愪緵锛宍ink.css` 椤堕儴 `@font-face { font-family:"GL Brush"; src:url("/fonts/STXINGKA.TTF") format("truetype"); }`锛沗html[data-theme="ink"] .brand-name`锛堟闈� 28px / 绉诲姩 25px锛夊拰 `.brand-slogan`锛�15px / 12px锛夋敼鐢� `"GL Brush","STXingkai","鍗庢枃琛屾シ",...`锛沗server.mjs` MIME 琛ㄥ姞 `.ttf: font/ttf`锛岄潤鎬佸彇鍚庣紑缁熶竴灏忓啓锛堝疄闄呭唴瀹圭被鍨� `font/ttf`锛夈€�
- 瀹炴祴锛圕DP headless Chrome锛夛細榛樿 `theme:null` 鎸夐挳銆岀礌闆呫€嶏紱绉诲姩绔爣璇彲瑙佷笖鏃犳孩鍑猴紱鍒囧浗椋庡悗 `document.fonts.check('20px "GL Brush"') === true`锛岃绠楀瓧浣撲负 GL Brush锛涘惊鐜偣鍑绘寜閽� ink鈫抍yber鈫抣ight鈫抜nk 姝ｇ‘锛涙埅鍥� `shots/v4_*.png`銆�

## NFL 杞挱棰戦亾琛ュ厖锛坴3.14锛�

- `server.mjs` 鏂板 `IPTV_EXTRA`锛欳BS锛圢FL 杞挱锛�720p锛宍http://85.237.89.160:9590/usa-s/CBS/index.m3u8`锛変笌 NBC锛圢FL 杞挱锛�720p锛宍http://85.237.89.160:9590/usa-s/NBC-HD/index.m3u8`锛夛紝tag `nfl`锛屽彧鍦� NFL 璧涗簨鍊欓€夐噷鍑虹幇锛涗笌 IPTV 婧愭睜鍚屼竴鍙版湇鍔″櫒锛圗SPN/ESPN2 鍚屾簮锛夈€�
- `iptvSpeedCheck` 闃堝€兼斁瀹藉埌 `鍒嗙墖 鈮� 120KB 涓斿悶鍚� 鈮� 380kbps`锛圕BS 瀹炴祴 467鈥�2335kbps 娉㈠姩锛屽師 500kbps 闃堝€煎伓鍙戣鏉€锛夈€�
- 瀹炴祴 `/api/streams?id=nfl-401873125`锛�21 鏉″€欓€夛紝19 鏉� OK 鈥斺€� 鍚� CBS 720p 902kbps銆丯BC 720p 673kbps銆丒SPN 2 HD銆丒SPNU HD銆丒SPN脳2銆丗ox Sports 1銆乥eIN SPORTS XTRA/1-8/English 1-2锛涜吘璁綋鑲� iretcode 1001锛堥渶浼氬憳 cookie锛夈€乺eed HTTP 403銆�
- 鍏跺畠灏濊瘯锛歯flbite.run锛�22 涓涓夋柟 embed锛宧eadless 鎶撲笉鍒� m3u8锛夈€乻portsurges.st锛堣禌鍓� 1 灏忔椂鎵嶆斁娴侊級銆丳luto NFL Channel锛堝垎鐗囧煙鍚� `siloh-ns1.plutotv.net` 鏈満 DNS 涓嶈В鏋愶級銆丼ky Sports NFL锛坰tmify 403/404锛夈€�

## 鑳屾櫙鎻掔敾锛坴4.1锛�

- 涓変釜涓婚鍚勯厤涓€寮犳墜缁� SVG 鑳屾櫙鏉匡紝鎸傚湪 `#menu-view` / `#stats-view` 鐨� `.bg-art` 灞傦紙`position:absolute; inset:0; z-index:-1`锛屽湪鍗＄墖涓嬮潰锛夈€�
  - 绱犻泤锛歚public/bg-art.svg` 鈥� 椤堕儴鐞冮鐏厜銆佸乏涓婄鏉�+绡瓙+绡綉銆佸彸涓婄鐞冪嚎绋裤€侀€熷害绾裤€佸簳閮ㄩ€忚鐞冨満锛堢鍖�/涓湀/涓夊垎寮э級銆佸乏涓嬬綉鐐广€佸彸渚ц櫄绾垮湀銆�
  - 鍥介锛歚public/bg-art-ink.svg` 鈥� 鏈�+鏈辨棩銆侀楦熴€佷笁灞傛按澧ㄨ繙灞便€佷簯闆俱€佸北鑴婂疂濉斻€佸乏涓婃澗鏋濄€佸彸渚уⅷ绗旂绛愩€佸簳閮ㄦ按绾广€佹湵鐮傚嵃銆岃銆嶃€佺ゥ浜戠嚎銆�
  - 璧涘崥锛歚public/bg-art-cyber.svg` 鈥� 閫忚鍦伴潰缃戞牸銆侀湏铏圭悆鍦哄厜鍦堛€佸彸涓婄嚎妗嗙悆銆佸乏涓婇湏铏规枩鏉°€佺矑瀛愩€丠UD 瑙掓爣銆佸簳閮ㄥ埢搴︽枃瀛椼€�
- 鍘� `.bg-fx`锛堢悆鍦�/闆惧洟/缃戠偣/娉㈡氮锛夊湪绱犻泤涓婚涓嬪仠鐢紙design.css 閲� `display:none`锛夛紝鍥介/璧涘崥鍘熸湰灏遍殣钘忋€�
- 鎺ュ叆锛歚design.css` 瀹氫箟 `.bg-art`锛宍ink.css`銆乣cyber.css` 鏈熬鍚勮嚜瑕嗗啓 `background-image`锛涙寚閽堜簨浠跺叏閮� `pointer-events:none`锛屼笉褰卞搷鐐瑰嚮銆�
- 鑳屾櫙鍥� `background-size:100% auto; background-position:center top`锛岄〉闈㈣秺闀垮彧鏈夐《閮ㄦ湁鐢伙紝搴曢儴淇濇寔鍘熸笎鍙樸€�

## 鍔ㄦ€佽儗鏅紙v4.2锛�

- `.bg-art` 鏀逛负 `position:fixed; inset:0;`锛宍background-size:cover`锛岃禌绋嬪啀澶氬線涓嬫粦鑳屾櫙涔熶竴鐩撮摵婊¤鍙ｏ紙涓嶅啀鍙湪椤靛ご鍑虹幇锛夈€�
- 鍔ㄧ敾鍒嗕袱灞傦細
  - CSS 灞傦細`.bg-art` 26s 鍛煎惛缂╂斁锛�1.02鈫�1.08锛夛紱`::before` 闈掔豢/鏆栨鍏夋檿 18s 婕傛诞锛沗::after` 112掳 楂樺厜鎵繃锛堢礌闆� 16s銆佸浗椋� 20s銆佽禌鍗� 11s锛岃禌鍗氭敼鐢� screen 娣峰悎锛夈€�
  - SVG 鍐� SMIL锛堜綔涓鸿儗鏅浘鍚屾牱鎾斁锛夛細绱犻泤鈥斺€旂鐞� 90s 鑷浆銆佽櫄绾跨幆 80s 鏃嬭浆銆佺伅鍏夊懠鍚� 8s銆侀€熷害绾块棯鐑� 2.6s銆佹鐐� 3.4s锛涘浗椋庘€斺€斾簯闆惧乏鍙虫紓 18/24s銆侀楦� 22s 鍙抽銆佹澗鏋� 9s 杞绘憜銆佹按绾� 10/13s 妯悜娴佸姩锛堜綅绉� 80 = 娉㈢汗鍛ㄦ湡锛屾棤缂濓級銆佹湀鏅� 7s 鍛煎惛锛涜禌鍗氣€斺€旂嚎妗嗙悆 48s 鏃嬭浆銆佹壂鎻忓甫 7s 鑷笂鑰屼笅銆佺綉鏍兼槑鏆� 5s銆佸湴骞崇嚎 4s銆佺矑瀛愰棯鐑� 3.6/4.2s銆丠UD 瑙掓爣 3s銆佺悆闈寒鐐� 1.8/2.3s銆�
- 瀹炴祴锛坔eadless Chrome 1440脳1000锛屾枃妗ｉ珮 3051/3187/3188px锛夛細鑳屾櫙 `position:fixed`銆乣background-size:cover`锛屾粴鍒板簳閮ㄦ埅鍥句笁濂椾富棰樿儗鏅粛鍦紱闅� 2.6s 涓ゅ抚瀵规瘮鍙樺寲鍍忕礌锛氱礌闆� 432,590銆佸浗椋� 53,911銆佽禌鍗� 106,842锛堝姩鐢荤‘瀹炲湪璺戯級銆傜Щ鍔ㄧ 390脳844 鍚屾牱瑕嗙洊锛坄shots/dynm_*.png`锛夈€�
- 鐩稿叧鏂囦欢锛歚public/design.css`銆乣public/ink.css`銆乣public/cyber.css`銆乣public/bg-art.svg`銆乣public/bg-art-ink.svg`銆乣public/bg-art-cyber.svg`銆�

## 瓒崇悆璺ㄥ崍澶滅洿鎾慨澶嶏紙v4.4锛�

- 鐜拌薄锛�00:30 鍚庢墦寮€銆岃冻鐞冦€嶏紝鏄ㄦ櫄 22:00/23:00 寮€鐞冧粛鍦ㄨ涪鐨勬瘮璧涳紙鑻辫秴 3 鍦恒€佽タ鐢� 1 鍦猴級鐐广€岃鐪嬨€嶆樉绀烘棤鐩存挱婧愶紝鎴栫洿鎺ヨ烦鍒版妧鏈粺璁℃樉绀恒€屽凡缁撴潫銆嶃€�
- 鏍瑰洜锛�
  1. `findAnyMeta('fb-鈥�')` 鍙湪 `getSoccerWindow()` 閲屾壘姣旇禌锛岃€岀獥鍙ｄ粠銆屼粖澶┿€嶈捣锛屼笉鍚槰澶� 鈫� 鎷夸笉鍒� meta 鈫� `/api/streams` 杩斿洖绌哄€欓€夈€�
  2. `openPlayer()` 瀵规棩鏈熶笉鍦� [浠婂ぉ, +15] 绐楀彛鐨勫満娆″己鍒惰烦鍒版妧鏈粺璁� tab锛屾槰澶╁紑鐞冪殑 live 鍦烘琚綋鎴愬凡缁撴潫銆�
  3. `buildSoccerDay()` 鍙彇 `bjDate === date`锛屼粖澶╃殑鍒楄〃鐪嬩笉鍒版槰鏅氳繕鍦ㄨ涪鐨勫満娆°€�
- 淇锛坰erver.mjs / public/app.js锛夛細
  - `findAnyMeta` 鐨� `fb-` 鍒嗘敮鐩存帴鐢� ESPN summary `event=` 鍙栨棩鏈�/鏃堕棿/涓诲闃�/鑱旇禌鍚嶏紙鏃跺尯 +8h锛夛紝涓嶅啀渚濊禆绐楀彛銆�
  - `getSoccerWindow` 璧风偣鏀逛负鏄ㄥぉ锛沗buildSoccerDay` 鎶婃槰澶� `state==='in'` 鐨勬瘮璧涘苟鍏ヤ粖澶╁垪琛ㄥ苟鎺掓渶鍓嶏紙live 浼樺厛锛屽啀鎸夋椂闂达級銆�
  - `openPlayer` 鐨� `liveNow` 鍒ゆ柇鍏佽 `status==='live'` 鐨勮法澶╁満娆¤繘鐩存挱 tab銆�
- 楠岃瘉锛�2026-12-20 00:5x锛夛細瑗跨敳 Valencia vs Espanyol锛�71' 鐩存挱涓級鈫� 28 鍊欓€夈€�22 涓� OK锛岃嚜鍔ㄩ€変腑銆屽挭鍜� 路 璧涘満鍘熷０ 1080p銆嶏紝鎾斁 1920脳1080锛涜嫳瓒� 3 鍦哄悓鏍锋湁鍜挄/88鐪嬬悆鍘熷０ 1080p銆佸浗鍐呯嚎璺懄 1080p 绛夌嚎璺€�
- APK銆宐ase.apk(1).1銆嶏紙live.renren.top / 浜轰汉浣撹偛锛夛細鍩熷悕宸茶繃鏈熷仠鏀撅紙CNAME 鈫� overdue.aliyun.com锛夛紝dex 涓� 360 鍔犲浐 + 鍔犲瘑閰嶇疆锛屾帴涓嶅嚭鎺ュ彛锛涘叾銆屽師澹般€嶇嚎璺笌鍜挄/88鐪嬬悆鍚屾簮锛岀幇宸蹭粠杩欎袱涓簮鐩存帴鎷垮埌 1080p 鍘熷０銆�

## NFL 鐩存挱婧愶紙v4.5锛�

- **embedme锛圗SPN 鑻辨枃鍘熷０锛�**锛歚nfl-<espnId>` 鈫� `https://hls.embedme.cfd/live/espn-<id>/index.m3u8`锛圧eferer `https://clappr.embedme.cfd/`锛夈€�
  - 鍒嗙墖鍦� `*.tiktokcdn-us.com`锛屾湰鏈虹洿杩炶 SNI 闃绘柇 鈫� 璧版湰鏈轰唬鐞嗭紙Clash Verge mixed-port `127.0.0.1:27258`锛屽彲鐢� `OUTBOUND_PROXY` 瑕嗙洊锛涢渶淇濇寔 Clash Verge 杩愯锛夈€�
  - 鍒嗙墖鏄€孭NG 瀹瑰櫒閲屽 TS銆嶏細瑙� IDAT 鈫� RGB 鈫� weave 鈫� 鏍￠獙澶� `000eafa6` 鈫� gzip(1f8b) 鈫� TS锛沗unwrapEmbedmeSegment()` 澶勭悊澶氱鍚堟垚绛栫暐锛坵eave / LSB / TPIX / prefixed / raw gz / RAW / TSGZ锛夈€�
  - 鎾斁鍒楄〃缁� `/api/hls` 鏀瑰啓涓轰唬鐞嗗湴鍧€锛宍handleHls` 瀵� tiktokcdn 鍒嗙墖鍏� `proxyGet()` 鍐嶈В鐮佽緭鍑� `video/mp2t`銆�
- **鎶栭煶 路 NFL瓒呯骇纰楋紙涓枃瑙ｈ 1080p锛�**锛氬畼鏂硅处鍙锋姈闊冲彿 `NFLSuperBowl`锛岀洿鎾棿 `https://live.douyin.com/NFLSuperBowl`銆�
  - 鐩存帴 GET 璇ラ〉 HTML锛堟棤闇€鐧诲綍/婊戝潡锛夆啋 瑙ｆ瀽鍐呭祵 `hls_pull_url_map`锛坄\u0026` 杞箟锛屽幓 `\"` 鍚� `JSON.parse`锛夆啋 鍙� `FULL_HD1`锛�3520x1984 姣嶇増锛屽疄闄� 1920x1080锛夋垨 `HD1`銆�
  - 缂撳瓨 60 绉掞紙`_dyCache`锛夛紱`handleHls` 瀵� `douyinliving.com` / `livehwc4.com` 鑷姩琛� `Referer: https://live.douyin.com/`銆�
  - 浠� NFL 璧涗簨鎸傛婧愶紙`douyinSources(meta)` 妫€鏌� `/NFL/i.test(meta.type)`锛夈€�
- 涓よ€呴兘鍦� NFL 鐩存挱鍗＄殑绾胯矾闈㈡澘閲岋紝鏍� `embedme 路 ESPN` / `鎶栭煶 路 NFL瓒呯骇纰梎锛屼笌 IPTV 鍏滃簳棰戦亾涓€璧锋寜鍒嗚鲸鐜囧拰寤惰繜鎺掑簭銆�
- 瀹炴祴锛�2026-12-20 姣斿皵 vs 鐔婏級锛歚/api/streams?id=nfl-401873126&force=1` 鈫� `embedme 路 ESPN` OK銆乣鎶栭煶 路 NFL瓒呯骇纰梎 OK锛沀I 鍒囨崲涓や釜婧愰兘鑳芥挱锛坋mbedme 1280脳720銆佹姈闊� 1920脳1080锛夈€�

## NFL 鐩存挱婧愭墿灞� + 鐢昏川/娴佺晠搴︼紙v5.0锛�2026-12-20锛�

### 鏂板 NFL 涓撳睘婧愶紙浠� NFL 姣旇禌瑙﹀彂锛�
- **浼侀箙鐩存挱 qie.tv**锛氭媺 `https://m.qie.tv/directory/game/MLB?from=qq`锛堢Щ鍔� UA锛夋埧闂村崱鐗囷紙`live-room-card` / `live-room-card-title`锛夛紝鐢ㄩ槦鍚嶄腑鑻辨枃鍒悕琛紙`NFL_CN_ALIAS`锛氱唺/姣斿皵/鑰侀拱/閰嬮暱鈥︼紝澶栧姞鑻辨枃濮撴皬濡� `bills`/`bears`锛夊尮閰嶆爣棰樺懡涓富瀹袱闃燂紝鍐嶈姹� `https://m.qie.tv/<roomId>` 鍙栧唴宓� `"hls_url"`锛涘€欓€夊甫 `Referer: https://m.qie.tv/`锛宍/api/hls` 杞彂鏃跺 `qiecdn.com` 琛� `Referer/Origin: https://m.qie.tv/`銆傚疄娴� 3 涓� NFL 鎴块棿锛堝噳闈㈠皬楹�/钖墖鍝�2/鏅撴尝瑙ｈ锛墊1080p 绾� 600ms銆傛埧闂村垪琛ㄧ紦瀛� 90s銆�
- **Twitch**锛氫笓鐢ㄦ棤澶� Chrome锛坄--remote-debugging-port=9433`锛宲rofile `chrome-profile-twitch`锛宍--proxy-server=$OUTBOUND_PROXY` 鏈満 Clash锛夋覆鏌� `https://www.twitch.tv/directory/all/tags/nfl`锛屾娊 `a[data-a-target="preview-card-channel-link"]` 鐨� login 涓庡崱鐗囨爣棰橈紝鍚屾牱鎸夐槦鍚嶅尮閰嶏紱瀵瑰懡涓閬擄紙鏈€澶� 2 涓級寮€ `https://www.twitch.tv/<login>`锛岀敤 `Target.setAutoAttach`+worker `Network.requestWillBeSent` 鎹曡幏 `usher.ttvnw.net/api/v2/channel/hls/<login>.m3u8?acmb=鈥 鎾斁鍏ュ彛銆傚€欓€夋爣 `proxy:true`锛歚probe()` 鏀硅蛋 `curlFetchLike`锛堢郴缁� curl 璧� `OUTBOUND_PROXY`锛宍-L` 璺熼殢閲嶅畾鍚戯紝鏇夸唬 Node 鐩磋繛锛夛紝`/api/hls` 瀵� `ttvnw.net/twitch.tv` 鐢� `curlProxyGetFull` 鍙栧寘骞舵敼鍐� m3u8 / 閫忎紶鍒嗙墖銆傞閬撳垪琛ㄧ紦瀛� 120s锛屽崟棰戦亾娴佸湴鍧€缂撳瓨 120s銆傚疄娴� `Twitch 路 leekkon1` 1080p 绾� 4.7s銆乣yungdjreacts` 720p 绾� 9s銆�
- 渚濊禆锛氭湰鏈� Clash Verge 浠ｇ悊 `OUTBOUND_PROXY=http://127.0.0.1:27258`锛堝湪璺戞墠琛岋紱涓嶈窇鏃� twitch 婧�/embedme 婧愪細澶辫触锛屽叾浣欐簮涓嶅彈褰卞搷锛夈€傝瘖鏂帴鍙ｏ細`GET /api/twitch/status[?login=xxx]`銆�
- 璋冭瘯鍧戯細`_twDs` 閲� `Runtime.evaluate` 鐨勮〃杈惧紡婕忎竴涓� `)` 浼氶潤榛樿繑鍥� SyntaxError 瀵硅薄瀵艰嚧棰戦亾鍒楄〃鎭掍负绌衡€斺€斿凡鍦� 2026-12-20 淇銆�

### 鐢昏川涓庢祦鐣呭害锛坅pp.js playIndex锛�
- Hls 閰嶇疆锛歚maxBufferLength 45鈫�60`銆乣maxMaxBufferLength 90鈫�120`銆乣maxBufferSize 80M鈫�120M`銆乣abrEwmaDefaultEstimate 12M鈫�20M`銆�
- 鍗￠】闄嶇骇涓嶅啀鍐欐 `qpref=auto`锛歚waiting` 瓒呰繃 3.5s 鍏堜复鏃� `currentLevel=-1` 骞舵妸 `autoTmpUntil=now+60s`锛屾彁绀恒€屼复鏃跺垏鍒拌嚜閫傚簲鐢昏川锛�1 鍒嗛挓鍚庢仮澶嶏級銆嶏紱`updLatency` 姣忕妫€鏌ワ紝60s 鍚庝笖 `readyState>=3` 鏃� `applyPref()` 鎭㈠鐢ㄦ埛鍘熷亸濂斤紙榛樿鏈€楂橈級銆傜敤鎴锋墜鍔ㄥ湪鐢昏川涓嬫媺閫夈€岃嚜鍔ㄣ€嶄粛浼氭寔涔呭寲銆�
- 浼侀箙鐩存挱锛�20s 鍒嗘锛夌壒鍒わ細`hls.config.liveSyncDuration = 6; liveMaxLatencyDuration = 16`锛堟寜娈垫暟绠椾細钀藉悗 50s锛夈€�

## 妗岄潰鐗� / 瀹夊崜鐗堟墦鍖咃紙v5锛�

### Windows 妗岄潰鏉匡紙Electron 43锛�
- 婧愮爜 `desktop/`锛歚main.js`锛堟壘绔彛 5178銆佽捣鍐呯疆 server銆佽 local.env 鐜鍙橀噺銆佸崟瀹炰緥銆佸閾捐蛋绯荤粺娴忚鍣ㄣ€佽彍鍗曘€丗12/F11/F5锛夈€乣package.json`锛坋lectron-builder win x64 / `signAndEditExecutable:false`锛夈€�
- 鏋勫缓锛歚cd desktop && npm i && npm run build`锛堥渶 `ELECTRON_BUILDER_CACHE=C:\AIwork\ebcache` 涓� `ELECTRON_BUILDER_BINARIES_MIRROR=https://registry.npmmirror.com/-/binary/electron-builder-binaries/`锛夈€侼SIS portable 鎶� `makensis ... error creating mmap`锛屾敼鍙戠豢鑹茬増鐩綍 + zip銆�
- 浜х墿锛歚desktop/dist/Guanlan-1.0.0-win-x64/` 涓� `Guanlan-1.1.0-win-x64/`锛坄瑙傛緶.exe` + `resources/app.asar` + `resources/server/`锛沘sar 鍐呭惈 `main.js`锛宻erver 鍚� `server.mjs`銆乣bracket.mjs`銆乣public/`銆乣local.env`锛�+ 瀵瑰簲 zip锛�1.1.0 鐗� 141.1 MB锛�+ `浣跨敤璇存槑.txt`銆�
- 杩愯锛氳В鍘嬪悗鍙屽嚮 `瑙傛緶.exe`锛堟垨鍛戒护琛屽姞 `--no-sandbox`锛夈€傞娆¤繍琛屽湪 exe 鍚岀洰褰曠敓鎴� `GuanlanData`锛圕hromium 鐢ㄦ埛鏁版嵁锛夈€傛祴璇曟椂娉ㄦ剰鏈細璇濈幆澧冨彉閲� `ELECTRON_RUN_AS_NODE=1` 浼氳 Electron 浠� node 妯″紡鍚姩锛岄渶鍏� `Remove-Item Env:ELECTRON_RUN_AS_NODE`銆�
- 鎵撳寘鍚庡凡瀹炴祴鍚姩鎴愬姛锛圕DP 9402锛岄〉闈㈡爣棰樸€岃婢� 鈥� 瑙傚ぉ涓嬭禌浜嬶紝瑙堢珵鎶€椋庝簯銆嶏紝tab 绡悆/瓒崇悆/NFL锛�12 寮犺禌绋嬪崱锛夈€�

### 瀹夊崜鐗堬紙WebView 澹筹紝minSdk 24 / target 34锛�
- 婧愮爜 `android/app/`锛歚AndroidManifest.xml`锛坄com.guanlan.app`锛宭abel 瑙傛緶锛宍usesCleartextTraffic=true`锛宨con `@mipmap/ic_launcher`锛宼heme `Theme.Material.NoActionBar`锛寁1.1.0 璧� versionCode 2 / versionName 1.1.0锛夈€乣java/com/guanlan/app/MainActivity.java`锛圵ebView 鍏ㄥ睆鎾斁 onShowCustomView銆佽嚜鍔ㄦ挱鏀俱€侀〉闈㈤《鏍� `.top-right` 鐢� JS 娉ㄥ叆 鈿� 鎸夐挳寮瑰師鐢熷湴鍧€妗嗗苟鎸佷箙鍖� SharedPreferences `guanlan.url`锛岄粯璁� `http://10.125.191.126:5178`锛岃繑鍥為敭浼樺厛閫€鍑哄叏灞�/缃戦〉鍚庨€€锛涘彟鏈夐殣钘� WebView 娴忚鍣ㄦ湇鍔★紝瑙佷笅锛夈€�
- SDK锛歚android/sdk`锛坈mdline-tools/latest銆乸latforms/android-34銆乥uild-tools/34.0.0銆乸latform-tools锛夛紱JDK 21 缂栬瘧锛歚javac --release 8 -parameters -classpath android.jar`锛堝繀椤诲姞 `-parameters`锛屽惁鍒� d8 8.2.2 瀵瑰尶鍚嶅唴閮ㄧ被 `MethodParameters` 绌哄悕 NPE锛夈€乣jar cf classes.jar`銆乣d8 --lib android.jar --min-api 24 --output dexout classes.jar`銆�
- 鎵撳寘閾撅細`aapt2 compile --dir res -o compiled.zip` 鈫� `aapt2 link -o base.apk -I android.jar --manifest app/AndroidManifest.xml --min-sdk-version 24 --target-sdk-version 34 compiled.zip` 鈫� Python zipfile 鍔� `classes.dex` 鈫� `zipalign -f 4` 鈫� `apksigner sign --ks guanlan.jks`锛坴2+v3 宸查獙璇侊級鈫� `aapt2 dump badging`銆�
- 鍥炬爣锛歚android/res/mipmap-{mdpi,hdpi,xhdpi,xxhdpi,xxxhdpi}/ic_launcher.png` 鐢� `public/icon-512.png` 鐢熸垚銆�
- 浜х墿锛歚android/Guanlan-1.0.0.apk`锛�131.9 KB锛変笌 `android/Guanlan-1.1.0.apk`锛�135,975 瀛楄妭锛屽惈 MainActivity 鍙婂唴閮ㄧ被鍏� 5 涓� class + resources.arsc + manifest + 5 濂楀浘鏍� + classes.dex锛岀鍚� v2/v3 閫氳繃锛夈€傛墜鏈轰笌鏈嶅姟鍣ㄥ悓涓€灞€鍩熺綉锛屾墦寮€ App 鍗宠繛 `http://10.125.191.126:5178`锛岀偣椤舵爮 鈿� 鍙敼鍦板潃銆�

## 鍏綉璁块棶锛堜换鎰忕綉缁滈兘鑳界敤锛夆€斺€� v5.1

- server.mjs 鍚姩鍚庤嚜鍔ㄦ媺璧� SSH 鍙嶅悜闅ч亾锛圵indows 鑷甫 `C:\Windows\System32\OpenSSH\ssh.exe`锛宍-R 80:127.0.0.1:5178 nokey@localhost.run`锛夛紝浠庤緭鍑洪噷鎶� `https://xxxx.app.lhr.life` 瀛樺埌 `/api/tunnel`锛�6 绉掕嚜鍔ㄩ噸杩烇紱`/api/tunnel` 杩斿洖 `{enabled,status,url,since,tries,err}`銆�
- 椤甸潰鍙充笂瑙掓樉绀恒€屽叕缃� 路 xxxx.app.lhr.life銆峜hip锛坕d `#tunnel-link`锛宎pp.js 鐨� `refreshTunnelLink()` 姣� 15s 鍒锋柊锛岀偣鍑荤洿杈撅級锛涚Щ鍔ㄧ <=720px 鏃堕殣钘� slogan 缁� chip 璁╀綅銆�
- 鎵嬫満鍦ㄤ换鎰忕綉缁滐紙绉诲姩鏁版嵁銆佸埆鐨� Wi-Fi锛夌洿鎺ユ墦寮€璇� https 鍦板潃鍗冲彲锛汚ndroid App 閲岀偣 鈿� 鎶婂湴鍧€濉繘鍘伙紙`MainActivity.onReceivedError` 鍦ㄤ富椤靛姞杞藉け璐ユ椂浼氳嚜鍔ㄥ脊鍑哄湴鍧€杈撳叆妗嗭級銆�
- 寮€鍏筹細`GUANLAN_TUNNEL=0` 鍏抽棴锛沗GUANLAN_TUNNEL_USER`/`GUANLAN_TUNNEL_HOST`/`GUANLAN_SSH` 鍙鐩栵紱`GUANLAN_TUNNEL_USER=xxx@localhost.run` 璧版敞鍐岃处鍙枫€�
- 娉ㄦ剰锛歭ocalhost.run 鍏嶈垂闅ч亾鍩熷悕姣忔閲嶈繛浼氳疆鎹紱鍚屼竴 IP 鍚屾椂鍙兘淇濊瘉涓€鏉￠毀閬擄紙澶氬紑浼氫簰鐩告尋鎺夛級锛涙祦閲忚蛋鍏变韩甯﹀锛岃棰戠粡闅ч亾浼氱粡杩囩數鑴戣浆鍙戙€�
- 瀹炴祴锛歚https://2e2a8b09dc286a.app.lhr.life/` 鈫� 200锛涙墦鍖呯増 `瑙傛緶.exe` 鍚姩鍚庡悓鏍峰嚭鐜� `鍏綉 路 4197747e9f9200.app.lhr.life`锛堝凡鐢� CDP 楠岃瘉椤甸潰 chip 涓� 4 寮犺禌绋嬪崱锛夈€�
- 閲嶆柊鎵撳寘锛歞esktop 鐢� `npx electron-builder --win dir --x64` 鍑� win-unpacked 鍚庡鍒朵负 `Guanlan-1.0.0-win-x64` 骞� zip锛汚ndroid 鐢ㄤ笂闈㈢殑 javac/d8/aapt2/apksigner 閾鹃噸鎵擄紙v5.1 鐨� MainActivity 鍔犱簡 onReceivedError 鈫� showUrlDialog锛夈€�

## 绾� HTTP 鍖栵細CBA 鎶€鏈粺璁★紙鑵捐锛�+ Twitch锛坴5.2锛�2026-12-20锛�

- **CBA / WCBA 鎶€鏈粺璁�**锛歡etBox 鐨� cba 鍒嗘敮鏀硅蛋 	encentBox()锛坔ttps://matchweb.sports.qq.com/kbs/matchStat?mid=100008%3A<mid>锛岀函 HTTP锛屾棤闇€ Chrome/鐞冩帰锛夈€傛寜 	encent.gameInfo(mid) 鐨� periodGoals 鐢熸垚鍥涜妭/鍔犳椂姣斿垎锛宲layerStats.left/right 鐢熸垚涓ら槦鐞冨憳锛堝彿鐮併€佸鍚嶃€佹椂闂淬€佸緱鍒嗐€佺鏉裤€佸姪鏀汇€佹姇绡�/涓夊垎/缃氱悆鍛戒腑銆佹姠鏂€佺洊甯姐€佸け璇€佺姱瑙勩€伮憋級锛�	eamStats 鐢熸垚鐞冮槦瀵规瘮锛宭eaders 鎸夋湰鍦烘渶楂樺緱鍒�/绡澘/鍔╂敾鐢熸垚锛涙湭寮€璧涜繑鍥炴彁绀恒€屾瘮璧涙湭寮€璧涳紝鎶€鏈粺璁″皻鏈敓鎴愩€嶃€�	c-100008-<mid> 鐩存帴鐢紝闈� tc id 鎸夋棩鏈熴€侀槦鍚嶏紙涓ゅ瓧鍓嶇紑+鍘诲悗缂€锛夈€佹椂闂村湪鑵捐鍥炴斁鍒楄〃閲屽尮閰嶃€傜悆鎺� 	itanBox 宸蹭笉鍐嶈皟鐢紙浠ｇ爜淇濈暀锛�?cdn=1 绛夋棫鍙傛暟涓嶅啀鐢熸晥锛夈€�
  瀹炴祴锛�	c-100008-100110760锛�12-18 姹熻嫃鑲笣浜� 95:87 杈藉畞鏈挗锛夈€�	c-100008-100110769锛堝姞鏃� 5 鑺傦級鈫� 鍏ㄥ瓧娈碉紱	c-100008-100110793 鈫� 鏈紑璧涙彁绀恒€�
- **Twitch 鐩存挱婧�**锛氫笉鍐嶈捣 9334 鏃犲ご Chrome锛屽叏閮ㄨ蛋 https://gql.twitch.tv/gql锛圥OST锛夛細
  - 棰戦亾锛歰perationName:"BrowsePage_Popular"锛�ariables.options.freeformTags:["nfl"]锛宲ersistedQuery sha256 97fed6737c9ef90e8552fb7d02bf4e5d20da0af3cad2a5492d9c93f94e95c29e锛涜繑鍥� data.game.streams.edges[].node.broadcaster.login锛岀紦瀛� 120s锛屾寜鏍囬杩囨护锛坆ills/bears/eagles/seahawks/鈥︼級銆�
  - 鍙栨祦锛歅laybackAccessToken锛坰treamPlaybackAccessToken(channelName, params:{platform:"web",playerBackend:"mediaplayer",playerType:"site"})锛夆啋 https://usher.ttvnw.net/api/channel/hls/{login}.m3u8?client_id=kimne78kx3ncx6brgo4mv6wki5h1ko&token=鈥�&sig=鈥�&allow_source=true&allow_audio_only=true&allow_spectre=true&playlist_include_framerate=true&reassignments_supported=true&player_backend=mediaplayer&player_type=site&fast_bread=true锛屽彇 https://鈥ndex-dvr.m3u8 浣滀负鍊欓€夛紝缂撳瓨 2 鍒嗛挓銆�
  - 鍓嶆彁锛氭湰鏈鸿鏈夊彲鐢ㄤ唬鐞嗭紙GL_PROXY锛孋lash Verge 榛樿 127.0.0.1:27258/7890锛夛紱Twitch 鐨� GQL 涓� m3u8 閮界粡浠ｇ悊銆備唬鐞嗕笉閫氭椂 Twitch 鍊欓€夎嚜鍔ㄧ己甯紝鍏朵粬绾胯矾涓嶅彈褰卞搷銆�
  - 瀹炴祴锛�
fl-401873126锛圔ills vs Bears锛夆啋 Twitch 路 leekkon1 1080p銆乀witch 路 billsbears8sg 720p 鍧囧彲鐢紱/api/twitch/status 杩斿洖褰撳墠 8 涓� NFL 棰戦亾銆�
- **浠嶄緷璧栨湰鏈� Chrome锛圕DP 9334锛夌殑鍙墿**锛氱悆鎺� 	itanSched锛圕BA 璧涘鎺掑悕/璧涚▼鍥炴斁鍒楄〃锛夈€�	itanPlayer锛圕BA 鐞冨憳璧勬枡鍗★級銆乻portsurge.rocks / Reed 鎶撳彇锛圢FL 缃戦〉婧愶級銆乸aps/sportsteam 鍔犲瘑绾胯矾瑙ｅ瘑锛�/api/health 鐨� cdpUp 浠嶆槸杩欓」鐨勬€诲紑鍏筹級銆�

## 鍐呯疆娴忚鍣ㄥ紩鎿庯細妗岄潰 Electron Chromium + 瀹夊崜闅愯棌 WebView锛坴5.3锛�2026-12-20锛�

鐩殑锛氫笉鍐嶄緷璧栫敤鎴风數鑴戣 Chrome/Edge锛屼篃涓嶅繀闈犳墜鏈哄拰鐢佃剳鍚岀綉娈垫墠鑳界敤鍏ㄩ儴鍔熻兘銆�

### 妗岄潰鐗堬細Electron 鍐呯疆 Chromium 鍋氶殣钘忔祻瑙堝櫒
- `desktop/main.js` 鏂板鏈湴 HTTP 鏈嶅姟 browserSvc锛堢洃鍚� 127.0.0.1 闅忔満绔彛锛宍GET /ping`銆乣POST /eval`锛夛細
  - `POST /eval {url, wait, js, captureMedia, timeout}` 鈫� 鐢ㄩ殣钘� BrowserWindow锛坄partition: persist:guanlan-resolver`銆乣contextIsolation:true`銆乣nodeIntegration:false`銆乣backgroundThrottling:false`銆乁A Chrome/131锛夊姞杞� url锛�
  - `captureMedia:true`锛歚webRequest.onBeforeRequest` 鎶撶涓€涓� `.m3u8` 鍗宠繑鍥� `{text:'',media}`锛�
  - 鏅€氭ā寮忥細`did-finish-load`/`did-fail-load`/3鈥�12s 瓒呮椂鍚� sleep(wait鈮�15s) 鈫� `executeJavaScript(js || 'document.documentElement.outerHTML', true)` 鈫� `{text,media}`锛涗换鍔′覆琛岄槦鍒� `resolverQueue`锛涚粨鏉熷繀 `onBeforeRequest(null)` + `rwin.destroy()`銆�
- 鍚姩娴佺▼锛歚pickPort 鈫� startBrowserService() 鈫� startServer(port)`锛岃捣 server 瀛愯繘绋嬫椂娉ㄥ叆鐜鍙橀噺 `BROWSER_SVC_URL=http://127.0.0.1:<browserSvcPort>`锛涚鍙ｅ啓杩� `desktop/main.log` 鐨� `browserSvc port=...`銆�
- `server.mjs`锛歚const BROWSER_SVC = process.env.BROWSER_SVC_URL || ''`锛沗cdpGetText()` 涓� `_cdpCaptureMedia()` 鍏堣蛋 `browserSvcEval()`锛堟湁杩斿洖鍗崇敤锛夆啋 鍚﹀垯鏈満 Chrome CDP锛�9334锛夆啋 鍚﹀垯鑻� 90s 鍐呮湁鍦ㄧ嚎鎵嬫満鍥炰紶锛坄phoneLastSeen`锛夎蛋 `phoneSubmitTask` 闃熷垪 鈫� 鍚﹀垯杩斿洖绌恒€�
- 鏁堟灉锛氱悆鎺� titanSched / titanPlayer銆乻portsurge.rocks / Reed銆乸aps 鍔犲瘑绾胯矾锛坰portsteam锛夌幇鐢� Electron 鍐呯疆 Chromium 闅愯棌绐楀彛瀹屾垚锛岀數鑴戣浜嗘闈㈢増灏变笉闇€瑕佸彟瑁� Chrome/Edge锛沗/api/health` 閲� `browserSvc:true`銆�
- 瀹炴祴锛堟湰浼氳瘽鏃犱氦浜掓闈紝闇€ `ELECTRON_DISABLE_SANDBOX=1` + `--headless=new --disable-gpu` 璧� Electron锛屾櫘閫氭闈㈠弻鍑诲嵆鍙級锛�
  - dev锛歚desktop/main.log` 鈫� `browserSvc port=57380`锛宍GET http://127.0.0.1:5496/api/health` 鈫� `{"chrome":false,"browserSvc":true}`锛沗POST /eval {url:"https://example.com",js:"document.title"}` 鈫� `{"text":"Example Domain","media":""}`锛沗/api/player?id=1&league=cba` 2.9s 缁忛殣钘忕獥鍙ｈ繑鍥炪€�
  - 鎵撳寘鐗� `Guanlan-1.1.0-win-x64/瑙傛緶.exe`锛歚GET http://127.0.0.1:5179/api/health` 鈫� `browserSvc:true`锛屽悓涓婃帴鍙� 2.9s 杩斿洖锛岃瘉鏄� asar 鍐� main.js 涓� `resources/server/server.mjs` 鍧囨槸鏂扮増銆�
- 娉ㄦ剰锛歞ev 鍚姩 Electron 鍓嶉』 `Remove-Item Env:ELECTRON_RUN_AS_NODE`锛汦lectron 鏃ュ織閲� icon.ico 璀﹀憡鏉ヨ嚜 dev 鐗� `build/icon.ico` 缂哄け锛屼笉褰卞搷杩愯銆�

### 瀹夊崜鐗堬細App 鍐呴殣钘� WebView 浣滀负鎵嬫満娴忚鍣ㄥ紩鎿�
- `MainActivity.java` v1.1.0锛氫富 WebView 涔嬪寤� `helper` 闅愯棌 WebView锛�1脳1銆丟ONE锛孶A=Chrome/131 Android Pixel 7銆佹覆鏌撹繘绋� JavaScript+DOM 瀛樺偍銆乵ixed content allow锛夛紝`shouldInterceptRequest` 鎷� `.m3u8`锛宍onPageFinished` 鈫� 绛� wait 鈫� `evaluateJavascript(js||outerHTML)`锛坄decodeJsValue` 鐢� JSONTokener 瑙ｅ瓧绗︿覆锛夆啋 鍥� `{text,media}`锛涘厹搴� 12s 瀹氭椂姹傚€笺€�
- 鍚庡彴绾跨▼ `startPhonePoller()`锛坉aemon锛夛細`GET {base}/api/phone/next?timeout=20000` 闀胯疆璇� 鈫� 鏀跺埌 `task {id,url,wait,js,captureMedia}` 鈫� `runOnUiThread(startHelperTask(...))` 鈫� CountDownLatch(22s) 鈫� `POST {base}/api/phone/result {id,text,media,ok}`锛沚ase 鍙� SharedPreferences `guanlan.url`锛堝幓灏炬枩鏉狅級锛屽洜姝� App 鐨勪换鎰忓湴鍧€/鍏綉鍦板潃閮借兘鍥炰紶銆�
- 鏈嶅姟绔槦鍒楋細`phoneWaiters[]`銆乣phonePending{}`銆乣phoneSubmitTask()`锛堣秴鏃� 12鈥�20s锛夈€佽矾鐢� `/api/phone/next` `/api/phone/result`銆乣/api/health.phone`锛�90s 鍐呰杩囨墜鏈轰负 true锛夛紱`_cdpGetText`/`_cdpCaptureMedia` 鐨勫厹搴曢『搴忥細browserSvc 鈫� 鏈満 CDP 鈫� 鎵嬫満銆�
- 鍦板潃璁剧疆锛歚injectGear()` 鍦ㄧ綉椤� `.top-right` 娉ㄥ叆 `<button id="gl-gear" class="icon-btn">鈿檂锛岀偣鍑昏皟 `window.GuanlanNative.openSettings()`锛坄addJavascriptInterface(new Bridge(),"GuanlanNative")` 鈫� runOnUiThread 鈫� `showUrlDialog()`锛夛紱涓婚〉闈㈠姞杞藉け璐� `onReceivedError` 鑷姩寮瑰湴鍧€妗嗭紱鍘熸潵鎮诞鐨� 鈿� 宸茬Щ闄ゃ€�
- 瀹炴祴锛堟棤 Chrome 鐜锛歚PORT=5199 CDP_PORT=1 CHROME=_fake_chrome.exe`锛夛細`/api/player?id=100008&league=cba` 瑙﹀彂鎵嬫満浠诲姟 1 鏉★紙`url=https://nba.titan007.com/cn/team/player.aspx?playerid=100008`銆乣js=document.body.innerText`銆乣wait=2500`锛夛紝妯℃嫙鎵嬫満鍥炰紶鍚� dispatched 1 / answered 1锛宍/api/health` 鈫� `phone:true`銆�
- 鏋勫缓锛堝悓 v5 閾撅級锛歚javac --release 8 -parameters -classpath android.jar -d classes MainActivity.java gen/R.java` 鈫� `jar cf classes.jar -C classes .` 鈫� `d8 --lib android.jar --min-api 24 --output dexout classes.jar` 鈫� `aapt2 compile --dir res -o compiled.zip` 鈫� `aapt2 link ...` 鈫� ZipArchive 杩藉姞 classes.dex 鈫� `zipalign -f 4` 鈫� `apksigner sign --ks guanlan.jks --ks-pass pass:guanlan2026 --key-pass pass:guanlan2026 --out Guanlan-1.1.0.apk`锛坴2+v3 閫氳繃锛夈€�
- 浜х墿锛歚android/Guanlan-1.1.0.apk`锛�135,975 瀛楄妭锛寁ersionCode 2锛寁ersionName 1.1.0锛夈€�

## 瀹夊崜鐙珛鐗堬細鏈嶅姟绔唴缃繘 App锛坴5.4锛寁ersionCode 3 / 1.2.0锛�
鐩爣锛氭墜鏈轰笉杩炵數鑴戙€佷笉鐢ㄥ眬鍩熺綉锛屼篃涓嶇敤鍏綉闅ч亾锛孉pp 鍐呰嚜甯� Node 鏈嶅姟銆�

- 杩愯鏃讹細`AtFlun/nodejs-mobile` v22.23.2 `android-libnode.zip`锛堢粡鏈満浠ｇ悊 127.0.0.1:27258 涓嬭浇锛夆啋 `android/node/libnode/bin/arm64-v8a/libnode.so`锛�117,824,576 B锛屽鍑� `_ZN4node5StartEiPPc`锛宍.note.android.ident` API=30 鈫� 璁惧闇€ Android 11+ / arm64锛夛紜 `include/node`銆侫PK 鍐呭悓鏃跺甫 `libc++_shared.so`锛圢DK sysroot锛夈€�
- JNI 妗� `android/node/bridge.cpp`锛歚Java_com_guanlan_app_NodeBridge_start(String[] args, String cwd)` 鈫� chdir(cwd)銆乣HOME/TMPDIR=cwd`銆乣PORT=5178`銆乣GUANLAN_TUNNEL=0`銆乣node::Start(argc, argv)`锛沗android/app/java/com/guanlan/app/NodeBridge.java` 鍏� `loadLibrary("node")` 鍐� `loadLibrary("nodebridge")`銆�
- 缂栬瘧锛圢DK r27 / `android/sdk/ndk/27.2.12479018`锛屼复鏃剁洰褰曡鍙啓锛夛細
  `$env:TMP=$env:TEMP=C:\AIwork\nba-live\android\node\tmp`
  `aarch64-linux-android30-clang++.cmd -shared -fPIC -O2 -std=c++17 -I libnode\include\node -L libnode\bin\arm64-v8a -o nodebridge.so bridge.cpp -lnode '-Wl,-soname,libnodebridge.so'`锛圥S 閲� `-Wl,-soname,...` 蹇呴』鍔犲紩鍙凤級鈫� 50,400 B銆�
- `MainActivity.java` v1.2.0锛歚LOCAL_URL=http://127.0.0.1:5178`锛涘崌绾у埌 appver 3 鏃舵竻鎺夋棫 `url` 鍋忓ソ锛沗startEmbeddedServer()` 鍚庡彴绾跨▼ `extractAssets()`锛堟寜 versionCode 瑙ｅ帇 `assets/assetlist.txt` 鍒楀嚭鐨勬枃浠跺埌 `filesDir`锛屽惈 server.mjs銆乥racket.mjs銆乸ublic/**銆乴ocal.env锛夆啋 杞藉叆 libnode 鈫� `NodeBridge.start(new String[]{"node", "--max-old-space-size=512", dir+"/server.mjs"}, dir)`锛涘彟涓€绾跨▼杞 `/api/health`锛堟渶闀� 90s锛夊氨缁悗 `web.loadUrl(LOCAL_URL)`锛屾湡闂存樉绀恒€屾鍦ㄥ惎鍔ㄥ唴缃湇鍔♀€︺€嶏紱澶辫触/瓒呮椂鍙偣鍑婚噸璇曪紱`onDestroy` 300ms 鍚� `killProcess(myPid())` 鍥炴敹 Node 绾跨▼銆傞殣钘� WebView helper 杞 `httpGet(base+"/api/phone/next")` 閫昏緫涓嶅彉锛坆ase=鏈湴锛夛紝titan/paps 浠诲姟浠嶇敱鎵嬫満鑷繁瀹屾垚銆�
- `server.mjs`锛歚IS_ANDROID = process.platform === 'android'` 鏃舵敞鍐� `unhandledRejection`/`uncaughtException` 鍙褰曚笉閫€鍑猴紙鎵嬫満涓婄湅涓嶅埌宕╂簝鏍堬級銆�
- `AndroidManifest.xml`锛歷ersionCode 3 / versionName 1.2.0銆乣android:largeHeap="true"`銆乣android:extractNativeLibs="true"`锛沘apt2 link 鍙傛暟 `--min-sdk-version 30 --target-sdk-version 34`銆�
- 鏋勫缓閾撅細`aapt2 compile --dir res -o compiled.zip` 鈫� `aapt2 link -o base.apk -I android.jar --manifest app/AndroidManifest.xml -R compiled.zip -A assets --java gen --auto-add-overlay --min-sdk-version 30 --target-sdk-version 34` 鈫� `javac --release 8 -parameters -encoding UTF-8 -cp android.jar -d classes app/java/com/guanlan/app/*.java gen/.../R.java` 鈫� `d8 --release --lib android.jar --min-api 30 --output dexout <classes>` 鈫� `python make_apk.py`锛堟妸 `classes.dex` 涓� `lib/arm64-v8a/{libnode.so,libnodebridge.so,libc++_shared.so}` 鍚堣繘 base.apk锛�.so 鐢� STORED锛夆啋 `zipalign -f -p 4 unsigned.apk aligned.apk` 鈫� `apksigner sign --ks guanlan.jks --ks-pass pass:guanlan2026 --key-pass pass:guanlan2026 --ks-key-alias guanlan --out Guanlan-1.2.0.apk aligned.apk`锛坴3 绛惧悕宸查獙璇侊紝璇佷功 SHA-256 42df2d89鈥︼級銆�
- 浜х墿锛歚android/Guanlan-1.2.0.apk`锛�123,329,252 瀛楄妭锛�39 涓潯鐩紱assets 25 涓惈 assetlist.txt锛沵inSdk 30 / target 34锛沴ibnode.so 鏈帇缂╋級銆傛棤鐪熸満/妯℃嫙鍣紝杩愯鏃舵湭瀹炴祴锛涜鍒� Android 11+ arm64 鎵嬫満鍚庡惎鍔ㄥ嵆鑷捣鏈湴鏈嶅姟銆�

## 瀹夊崜鐙珛鐗� v5.5锛坴ersionCode 4 / 1.2.1锛夛細WebView 鐧介棯 + 褰曞睆瀛樼浉鍐�

- **鐧介棯淇**锛欰ndroid WebView 閲� `backdrop-filter` 涓� `<video>` 纭欢灞傚啿绐侊紙绛夋祦鏃剁櫧绯�+闂儊锛夈€俙app.js` 椤堕儴妫€娴� `window.GuanlanNative` 鈫� `<html class="android-app">`锛沗style.css` 鏂板 `html.android-app` 瑕嗙洊锛歚.topbar/.player-layer/.pc-layer/.rec-toast/.cal-pop/.bg-orb` 涓€寰� `backdrop-filter:none !important`锛宍.player-layer` 鏀逛笉閫忔槑 `#04070b`锛宍.video-wrap` 鍔� `isolation:isolate`锛宍video` 鍔� `translateZ(0)`銆�
- **鍔犺浇閬僵**锛歚playIndex()` 涓嶅啀鐩存帴闅愯棌 `#video-msg`锛岃€屾槸鍐� `<div class="vm-spin"></div><div>姝ｅ湪鍔犺浇 绾胯矾鍚� 鈥�</div>` 骞跺姞 `.loading`锛堥粦搴�+杞湀锛宍.video-msg.loading{background:#000;flex-direction:column}`锛夛紱`onPlaying` 棣栧抚鍚庢墠绉婚櫎閬僵锛沗loadStreams` 鐨勯敊璇�/绌虹嚎璺彁绀哄幓鎺� `.loading`銆傞噸璇�/鎹㈢嚎鏈熼棿涔熶竴鐩存湁閬僵锛屼笉鍐嶉棯銆�
- **褰曞睆鐩存帴瀛樼浉鍐�**锛歚Bridge.saveRecording(name, mime)`锛坄@JavascriptInterface`锛夊悗鍙扮嚎绋嬭 `filesDir/Videos/瑙傛緶褰曞睆/<name>` 鈫� `MediaStore.Video.Media` 鎻掑叆锛坄RELATIVE_PATH=Movies/瑙傛緶褰曞睆`銆乣IS_PENDING` 涓ゆ寮忋€丮IME 鎸� mp4/webm锛夛紝瀹屾垚鍚� `evaluateJavascript("window.__glRecSaved(name, ok, err)")`锛屽垹涓存椂鏂囦欢銆俙recDeliver()` 鏂板瀹夊崜鍒嗘敮锛歅OST `/api/recording?name=...`锛堟湰鍦版湇鍔¤惤鐩橈級鈫� `GuanlanNative.saveRecording()` 鈫� 鍥炶皟 `__glRecSaved` 寮广€屽凡淇濆瓨鍒扮浉鍐屻€�/澶辫触鍙噸璇曘€俙recPickMime()` 瀹夊崜浼樺厛 `video/mp4;codecs=avc1.42E01E,mp4a.40.2` / `video/mp4`锛屼笉鏀寔鍥炶惤 webm銆�
- **涓€閿瀯寤�**锛歚android/build_apk.ps1`锛堝悓姝� assets + assetlist 鈫� aapt2 compile/link 鈫� javac 鈫� d8 鈫� make_apk.py 鈫� zipalign 鈫� apksigner锛夛紝鐢ㄦ硶锛歚powershell -NoProfile -ExecutionPolicy Bypass -File android\build_apk.ps1 -Version 1.2.1`锛圥S 鎵ц绛栫暐闄愬埗 `& .\xx.ps1`锛岄渶璧� powershell.exe -File锛夈€�
- 浜х墿锛歚android/Guanlan-1.2.1.apk`锛�123,333,348 瀛楄妭锛泇ersionCode 4 / 1.2.1锛沵inSdk 30 target 34锛沝ex 28,336 B 鍚� saveRecording/__glRecSaved/MediaStore锛夈€傛闈� zip 閲屽悓姝ョ殑 public/app.js銆乻tyle.css 宸叉洿鏂帮紙`Guanlan-1.1.0-win-x64.zip` 150,856,383 B锛夈€�

## 瀹夊崜鐙珛鐗� v5.6锛坴ersionCode 5 / 1.2.2锛夛細淇� 1.2.1 鍚姩澶辫触 + 鑱旇禌鑿滃崟鎹㈣

- **1.2.1 鎵撲笉寮€鐨勬牴鍥�**锛歚build_apk.ps1` 鐢� Windows PowerShell 5 鐨� `Set-Content -Encoding UTF8` 鍐� `android/assets/assetlist.txt`锛屽甫 BOM锛坄EF BB BF`锛夆啋 APK 鍐呴琛屾垚 `\uFEFFbracket.mjs`锛宍MainActivity.extractAssets()` 鐨� `getAssets().open(line)` 鎶� `FileNotFoundException: bracket.mjs`锛屽惎鍔ㄥ嵆鏄剧ず銆屽唴缃湇鍔″惎鍔ㄥけ璐ャ€嶃€�
- **淇**锛歚build_apk.ps1` 鏀� `[System.IO.File]::WriteAllText(..., New-Object System.Text.UTF8Encoding($false))` 鍐欐棤 BOM + LF 鐨� assetlist锛沗extractAssets()` 閫愯 `replace("\uFEFF","")` 鍏滃簳锛沗APP_VER 4鈫�5`銆乣AndroidManifest.xml` versionCode 5 / 1.2.2锛堟棫 `.assets-4` 鏍囪澶辨晥锛屽崌绾у悗鑷姩閲嶆柊瑙ｅ帇鍏ㄩ儴 24 涓枃浠讹級銆�
- **鑱旇禌鑿滃崟鎴柇**锛歚style.css:487` 鐨� `@media (max-width:720px) .league-bar{overflow-x:auto;flex-wrap:nowrap}` 鎶婃湯灏俱€孨BA鏁版嵁銆嶆埅鎴愪竴鍗娿€俙design.css` 鏈熬杩藉姞 `@media (max-width:720px){.league-bar{flex-wrap:wrap;overflow-x:visible;padding-bottom:0}.lg-chip{flex:0 0 auto}}` 鈫� 鎵嬫満绔� 6 涓� chip 鍒嗕袱琛屽叏閮ㄦ樉绀猴紙390 瀹藉疄娴嬶細琛�1 NBA/CBA/鐢风浜氭床鏉�/濂ヨ繍鐢风锛岃2 FIFA涓栫晫鏉�/NBA鏁版嵁锛宻crollW=clientW=358锛夈€�
- 浜х墿锛歚android/Guanlan-1.2.2.apk`锛�123,333,348 瀛楄妭锛泇ersionCode 5 / 1.2.2锛沵inSdk 30 target 34锛沘ssetlist 鏃� BOM銆侀琛� `bracket.mjs`銆�24 琛岋紱鍚� 1.2.1 鐨勫綍灞忓瓨鐩稿唽 + 鐧介棯淇锛夈€傛闈㈠壇鏈� `design.css` 宸插悓姝ュ苟閲嶆墦 `Guanlan-1.1.0-win-x64.zip`锛�150,856,534 B锛夈€�

## 妗岄潰鐗� v5.7锛氫慨銆屽弻鍑� exe 娌″弽搴�/闂€€銆嶏紙Chromium 娌欑洅 0x80000003锛�

- **鐜拌薄**锛氶儴鍒嗙數鑴戜笂鍙屽嚮妗岄潰鍖� `瑙傛緶.exe` 绔嬪埢閫€鍑猴紝閫€鍑虹爜 `-2147483645`锛�0x80000003 STATUS_BREAKPOINT锛夛紝鏃犵獥鍙ｆ棤鎶ラ敊锛涘姞 `--no-sandbox` 鎴栬鐜鍙橀噺 `ELECTRON_DISABLE_SANDBOX=1` 鎵嶈兘璧枫€俙app.commandLine.appendSwitch('no-sandbox')` 鍐欏湪 main.js 閲屾棤鏁堬紙宕╁湪 main.js 鎵ц涔嬪墠锛夈€�
- **鍙屽眰淇**锛�
  1. `desktop/main.js`锛氶《閮ㄥ姞 `app.commandLine.appendSwitch('no-sandbox')`锛涙棩蹇楁敼鍐欏埌 `os.tmpdir()/guanlan-main.log`锛坅sar 鍐呬笉鍙啓锛夛紱閲嶆墦 `resources/app.asar`銆�
  2. 鏂板 `desktop/launcher.cs`锛坈sc 缂栬瘧锛�139,264 B锛夛細鐪熸鐨� Electron 涓荤▼搴忔敼鍚� `GuanlanCore.exe`锛宍瑙傛緶.exe` 鍙樹负鍚姩鍣ㄢ€斺€旀竻鎺� `ELECTRON_RUN_AS_NODE`銆佽 `ELECTRON_DISABLE_SANDBOX=1` 鍚庢媺璧峰悓鐩綍 `GuanlanCore.exe`锛堥€忎紶鍙傛暟锛涙壘涓嶅埌涓荤▼搴忓脊绐楁彁绀猴級銆傚惎鍔ㄥ櫒涓庝富绋嬪簭蹇呴』鏀惧湪鍚屼竴鐩綍銆�
- **楠岃瘉**锛氬惎鍔ㄥ櫒閫€鍑虹爜 0锛涗富杩涚▼绐楀彛鏍囬銆岃婢� 鈥� 瑙傚ぉ涓嬭禌浜嬶紝瑙堢珵鎶€椋庝簯銆嶏紱鍐呯疆鏈嶅姟鐩戝惉闅忔満绔彛銆侀〉闈㈡甯稿姞杞姐€�
- **浜х墿**锛歚desktop/dist/Guanlan-1.1.0-win-x64.zip`锛�141.2 MB锛屽惈 `瑙傛緶.exe` 鍚姩鍣� + `GuanlanCore.exe`锛屾棤杩愯鏃� `GuanlanData`锛夛紱`浣跨敤璇存槑.txt` 宸叉洿鏂般€�

## 绉婚櫎璐﹀彿鐧诲綍淇℃伅 + Android 婊戝姩鐧藉睆缂撹В锛堟闈㈡澘 1.1.1 / 瀹夊崜 1.2.3锛�

- **娓呯┖鐧诲綍鎬�**锛歚local.env` 鍙繚鐣欐敞閲婏紙`MIGU_USER_ID` / `MIGU_TOKEN` / `TENCENT_COOKIE` 鍏ㄩ儴绉婚櫎锛夛紝宸ヤ綔鍖哄浠藉湪 `local.env.bak`锛堜笉杩涗换浣曞畨瑁呭寘锛夛紱`android/assets/local.env`銆乣desktop/dist/*/resources/server/local.env` 鍚屾娓呯┖锛汻EADME v4.0 鑺傞噷鐨勫挭鍜� userId/token/鎵嬫満鍙峰凡娑傛帀銆傛竻绌哄悗鍜挄鐧诲綍绾胯矾鍖垮悕鍙敤鍒欑敤锛坮ateType 3锛夈€佷笉鍙敤鍒欐樉绀轰笉鍙敤銆�
- **Android 蹇€熸粦鍔ㄩ湶鐧�/鐧藉潡**锛歐ebView 鐡︾墖鍏夋爡鍖栬窡涓嶄笂 + 鍥哄畾鑳屾櫙 `.bg-art` 鐨� transform 鍔ㄧ敾涓� `will-change:transform` 甯搁┗鍚堟垚灞傘€備慨澶嶏細`MainActivity` 鍔� `s.setOffscreenPreRaster(true)`锛堝睆骞曞棰勫厜鏍呭寲锛夛紱`style.css` 鏈熬 `html.android-app` 瑕嗙洊鈥斺€擿.bg-art` 鍏冲姩鐢�/transform/will-change 骞堕殣钘� `::before/::after`锛宍.menu-view/.stats-view/.topbar::after/.g-card` 鍏冲姩鐢伙紝`.g-card/.ticker-track` 鍏� will-change锛宍.bg-court/.bg-orb/.bg-wave` 鐩存帴闅愯棌銆俙APP_VER 5鈫�6`銆乣versionCode 6 / versionName 1.2.3`锛堝崌绾у悗鑷姩閲嶆柊瑙ｅ帇 assets锛夈€�
- **浜х墿**锛�
  - `android/Guanlan-1.2.3.apk`锛�123,329,252 B锛寁ersionCode 6 / 1.2.3锛宮inSdk 30 target 34锛寁3 绛惧悕锛汚PK 鍐� `assets/local.env` 浠呮敞閲婏紝鏃� MIGU 琛岋紱`assets/public/style.css` 鍚柊瑙勫垯锛夈€�
  - `desktop/dist/Guanlan-1.1.1-win-x64.zip`锛�141.2 MB锛宍package.json` 1.1.1锛宍resources/server/local.env` 157 B 浠呮敞閲婏紝`style.css` 宸插悓姝ワ紱鍚姩鍣ㄧ儫娴嬬獥鍙ｆ爣棰樻甯革級銆�

## 妗岄潰瀹夎鍖咃紙Windows锛寁5.9 鑷爺瀹夎鍣級
- 鏂囦欢锛歚desktop\dist\installer\瑙傛緶瀹夎绋嬪簭.exe`锛�148,252,672 B锛孲HA-256 `5D65A746DDA81D91F5542FAE302EAF45E5B4EE94E982CA166FFDF0FC125EEBC4`锛屽唴宓� `payload-1.1.1.zip`锛屼笌 `Guanlan-1.1.1-win-x64.zip` 鍚屼竴濂楁枃浠讹細瑙傛緶.exe 鍚姩鍣� + GuanlanCore.exe + Electron 杩愯鏃讹級銆�
- 婧愮爜锛歚desktop\custom-installer\installer.cs`锛圕# WinForms锛�.NET Framework 4.x 鑷甫缂栬瘧鍣ㄥ嵆鍙紪璇戯紝鏃犻渶 Inno Setup锛夈€�
- 鍙屽嚮鍚戝锛氶€夋嫨瀹夎鐩綍锛堥粯璁� `%LOCALAPPDATA%\Programs\Guanlan`锛屼笉闇€瑕佺鐞嗗憳锛夆啋 杩涘害鏉� 鈫� 瀹屾垚锛涢粯璁ゅ嬀閫夈€屽湪妗岄潰鍒涘缓蹇嵎鏂瑰紡銆嶃€屽畨瑁呭畬鎴愬悗鍚姩 瑙傛緶銆嶃€�
- 瑁呭畬鑷姩锛氭闈� `瑙傛緶.lnk`锛堟寚鍚� `瑙傛緶.exe` 鍚姩鍣級銆佸紑濮嬭彍鍗� `瑙傛緶` 鐩綍锛堣婢�.lnk + 鍗歌浇瑙傛緶.lnk锛夈€乣HKCU\Software\Microsoft\Windows\CurrentVersion\Uninstall\Guanlan` 鍗歌浇椤癸紙鏄剧ず鍚嶇О/鐗堟湰/鍙戝竷鑰�/瀹夎浣嶇疆/EstimatedSize锛夛紱鍗歌浇鑴氭湰涓哄畨瑁呯洰褰� `鍗歌浇瑙傛緶.cmd`锛堢粨鏉� 瑙傛緶.exe/GuanlanCore.exe 鈫� 鍒犲揩鎹锋柟寮�/寮€濮嬭彍鍗�/娉ㄥ唽琛�/瀹夎鐩綍锛夈€�
- 闈欓粯鍙傛暟锛歚/S /DIR=<鐩綍> /NOSHORTCUT /NOSTART /NOREG /NOLAUNCH`锛涢潤榛樻ā寮忓湪 stdout 杈撳嚭 `INSTALL_OK <dir>` 鎴� stderr `INSTALL_FAIL <寮傚父>`銆�
- 瀹夎鍓嶉妫€锛坴5.10锛夛細鐐广€屽畨瑁呫€嶅厛璇曞啓鐩爣鐩綍锛屼笉鍙啓锛堟潈闄愪笉瓒� / 鐏粧鎷︽埅 / 閫変簡鍙浣嶇疆濡� `C:\Windows\System32`锛夋椂寮圭獥缁欏嚭鍘熷洜骞惰闂€屾槸鍚︽敼鐢ㄩ粯璁ょ洰褰曘€嶏紱`DoInstall` 鍒涘缓鐩綍澶辫触鏃舵姏涓枃鎻愮ず锛堝惈鐩綍璺緞 + 寤鸿閫€鍑虹伀缁掞級銆傘€屾祻瑙堚€︺€嶉€夊埌鍚嶄负 Guanlan 鐨勭洰褰曟椂涓嶅啀閲嶅鎷� `\Guanlan`銆傜洰褰曚笉鍙啓鏃跺畨瑁呭悜瀵兼妸鐘舵€佸啓銆屽畨瑁呬綅缃笉鍙啓銆嶅苟涓嶈繘鍏ュ畨瑁呫€�
- 鎺掗殰鏃ュ織锛歚%TEMP%\guanlan_installer_log.txt` 涓庡畨瑁呯▼搴忓悓鐩綍 `guanlan_installer_log.txt`锛堝揩鎹锋柟寮�/娉ㄥ唽琛ㄥけ璐ユ椂璁板綍寮傚父锛夈€�
- 娉ㄦ剰锛氭湰鏈哄瑁呮湁鐏粧瀹夊叏杞欢锛屽叾鍚庡彴鏈嶅姟 `HipsDaemon` 浼氭嫤鎴湭绛惧悕瀹夎绋嬪簭鍐欐闈�/寮€濮嬭彍鍗�/娉ㄥ唽琛紙鎶� `UnauthorizedAccessException`锛岀晫闈㈡棤鎻愮ず锛夈€傝鍏堝湪鎵樼洏鍙抽敭鐏粧 鈫� 閫€鍑猴紙纭浠诲姟绠＄悊鍣ㄩ噷娌℃湁 HipsDaemon锛夛紝鎴栨妸瀹夎绋嬪簭鍔犲叆鐏粧鐧藉悕鍗曪紝鍐嶈繍琛屽畨瑁呯▼搴忋€侷nno Setup 鏃х増 `Guanlan-1.1.1-Setup.exe` 宸插簾寮冨垹闄ゃ€�
- 閲嶆柊缂栬瘧锛堝湪 `desktop` 鐩綍锛夛細
  `C:\Windows\Microsoft.NET\Framework64\v4.0.30319\csc.exe /nologo /target:winexe /optimize+ /codepage:65001 /r:System.Windows.Forms.dll /r:System.Drawing.dll /r:System.IO.Compression.dll /r:Microsoft.CSharp.dll /win32icon:build\icon.ico /resource:dist\payload-1.1.1.zip,payload.zip /out:dist\installer\瑙傛緶瀹夎绋嬪簭.exe custom-installer\installer.cs`
- 閲嶆柊鎵撳寘杞借嵎锛氭妸 `dist\Guanlan-1.1.1-win-x64\*` 鍘嬫垚 `dist\payload-1.1.1.zip`锛堜笉鍚《灞傜洰褰曪紝`ZipFile.CreateFromDirectory(dir, zip, CompressionLevel.Optimal, false)`锛夈€�

## v5.10锛氭墜鏈虹┖璧涚▼榛戝簳淇 + 瀹夎鍣ㄧ洰褰曢妫€锛�2026-12-20锛�
- **鎵嬫満绔┖璧涚▼涓嬪崐鎴粦搴�**锛堣冻鐞�-涓秴 12-20 鏃犺禌绋嬫椂锛夛細鏍瑰洜 `tokens.css` 鎵嬫満濯掍綋鏌ヨ鎶� `--h-topbar` 璁句负 `auto`锛宍design.css` 鐨� `min-height:calc(100vh - var(--h-topbar))` 鍥犳鍙橀潪娉� calc 鈫� 璁＄畻涓� 0锛岄潰鏉垮彧鍓� 443px 楂樸€佷笅鏂归湶鍑烘繁鑹� `--dk-950` 搴曘€備慨澶嶏細`tokens.css` 鏂板绾暟鍊� `--h-topbar-px`锛坄:root` 56px锛屾墜鏈� 94px锛夛紝`design.css` `#menu-view,#stats-view` 鏀� `min-height:calc(100vh - var(--h-topbar-px,56px))`锛涢粯璁ゆ祬鑹蹭富棰� `html/body` 鑳屾櫙鏀� `#EEF2F1`锛堟繁鑹蹭富棰樹笉鍙橈級銆傚疄娴� 390脳844锛歚mvH=750`銆乣mvBottom=844`銆�
- **妗岄潰瀹夎鍣�**锛歚瑙傛緶瀹夎绋嬪簭.exe` 閲嶆柊缂栬瘧锛�148,252,672 B锛岃涓婏級锛沗Guanlan-1.1.1-win-x64.zip` / `payload-1.1.1.zip` 宸茬敤鏂� public 鏂囦欢閲嶆墦锛坄tokens.css`銆乣design.css` 涓庢簮鐮佷竴鑷达級銆�
- **Android**锛歚android\Guanlan-1.2.4.apk`锛�123,329,252 B锛寁ersionCode 7 / versionName 1.2.4锛宮inSdk 30 / target 34锛寁3 绛惧悕锛沗assets/public/tokens.css` 鍚� `--h-topbar-px` 淇锛夈€傛瀯寤猴細`powershell -NoProfile -ExecutionPolicy Bypass -File build_apk.ps1 -Version 1.2.4`锛堟湰鏈烘棤 pwsh锛岀敤 powershell 5.1锛夈€�

## v5.11锛氭湭寮€璧�/宸茬粨鏉熸瘮璧涚鐢ㄣ€岃鐪嬨€�+ 鎶€鏈粺璁″脊灞傜鐢ㄣ€岀洿鎾€嶉〉绛撅紙2026-12-20锛�
- 鍗＄墖锛歚app.js` `gameCardHtml()` `watchDisabled = !live`锛堝師鏉ュ彧绂佺敤鏈紑璧涳級锛涙湭寮€璧� / 宸茬粨鏉熼兘甯� `disabled` + `title`锛堟瘮璧涙湭寮€璧涳紝鏆傛棤鐩存挱 / 姣旇禌宸茬粨鏉燂紝鏆傛棤鐩存挱锛夛紱鍗＄墖鍙充晶銆屾妧鏈粺璁°€嶄粛鍙偣銆�
- 鎾斁寮瑰眰锛歚openPlayer()` 鐢� `gameStateOf(g) === 'in'` 鍒ょ洿鎾紱闈炵洿鎾己鍒� `tab='stats'`锛屽苟缁� `.ptab[data-v="live"]` 璁� `disabled` + 鎻愮ず锛沗setPlayerTab()` 涓庣偣鍑荤粦瀹氶兘鎷︽埅 `disabled` 鐨勯〉绛撅紝宸茬粨鏉熸瘮璧涗粠鎶€鏈粺璁¤繘寮瑰眰鍚庛€岀洿鎾€嶉〉绛剧偣涓嶈繘鍘汇€佷笉璇锋眰绾胯矾銆�
- 鏍峰紡锛歚design.css` `.ptab:not(:disabled):hover` + `.ptab:disabled{opacity:.42;cursor:not-allowed}`銆�
- 澶嶆祴锛圕DP 390脳844 / 1280脳900锛夛細12-20 宸茬粨鏉� 4 鍦� `disabled=true`锛�12-21 鏈紑璧� 10 鍦� `disabled=true`锛涙妧鏈粺璁″脊灞� `liveDisabled=true`銆乣activeTab=stats`锛岀偣鐩存挱椤电鍚庝粛 `stats`銆乣chips=0`锛涙ā鎷� `state:'in'` 鍗＄墖鎸夐挳 enabled銆�
- 閲嶆柊鎵撳寘锛歚desktop\dist\installer\瑙傛緶瀹夎绋嬪簭.exe`锛�148,252,672 B锛孲HA-256 `20C5EBBB1AD2524778C3CFF73932983956A9F610D004018B41A0C41E9E5367D5`锛夈€乣Guanlan-1.1.1-win-x64.zip`锛�148,103,184 B锛夈€乣payload-1.1.1.zip`锛�148,098,784 B锛夛紱`android\Guanlan-1.2.5.apk`锛�123,329,252 B锛寁ersionCode 8 / 1.2.5锛寁3 绛惧悕锛宍assets/public/app.js`銆乣design.css` 宸插惈鏀瑰姩锛夈€�

## v5.12锛氭墜鏈烘棩鍘嗗脊灞傚眳涓彲鍏� + 鍏ㄥ睆鑷姩妯睆锛�2026-12-20锛�
- **鎵嬫満鏃ュ巻寮瑰眰**锛堝師 `position:fixed;top:88px` 琚《鏍忓帇浣忋€佽秴灞忔棤婊氬姩銆佸彧鑳界偣澶栭儴鍏筹級锛�
  - `app.js`锛歚calOpen()` 鎳掑垱寤洪伄缃� `#m-cal-mask`锛堢偣鍑诲叧闂級锛沗renderCalendar()` 澶撮儴鍦� TODAY 鍚庡姞鍏抽棴閽� `<button class="mc-close" data-close="1">鉁�</button>`锛岀偣鍑� `calOpen(false)`銆�
  - `style.css` / `design.css` 鎵嬫満濯掍綋鏌ヨ锛歚.m-cal-pop{position:fixed;left:50%;top:50%;transform:translate(-50%,-50%);width:min(92vw,356px);max-height:calc(100vh - 32px);max-height:calc(100dvh - 32px);overflow-y:auto}`锛涢伄缃� `.m-cal-mask{position:fixed;inset:0;background:rgba(6,12,14,.42);z-index:399}`锛堟闈� `display:none`锛夛紱鏃ュ巻鏁翠綋缂╁皬锛歚.mc-cell{height:44px}`銆乣.mc-cell b{font-size:16px}`銆乣.mc-cell .d{top:3px;left:5px;font-size:10px}`銆乣.mc-dow{padding:var(--sp-1) 0;font-size:var(--fs-2xs)}`銆乣.mc-title{font-size:var(--fs-lg)}`銆乣.mc-today{padding:var(--sp-1) var(--sp-2);font-size:10px}`銆乣.mc-arrow{width:28px;height:28px;font-size:18px}`銆乣.mc-close{width:30px;height:30px;font-size:15px}`銆�
  - CDP 390脳844锛歱op top=255 bottom=589 h=334 w=356锛岄伄缃╁彲瑙併€佲湑 涓庨伄缃╃偣鍑诲潎寮瑰嚭锛坧opHidden/maskHidden=true锛夛紱320脳568 top=117 bottom=451銆乷verflowY=auto锛涙闈� 1280脳900 浠嶄负鍘熶笅鎷夛紙400脳449锛岄伄缃� display:none锛夈€�
- **鍏ㄥ睆鑷姩妯睆/閫€鍑哄洖绔栧睆**锛�
  - 缃戦〉锛坄app.js` `onFsChange()`锛夛細杩涘叆鍏ㄥ睆鏃� `screen.orientation.lock('landscape')`锛圥romise reject 闈欓粯鍚炴帀锛夛紝閫€鍑哄叏灞� `screen.orientation.unlock()`锛涙闈笉鏀寔鏃舵棤褰卞搷銆�
  - Android WebView锛坄MainActivity.java`锛夛細`onShowCustomView` 閲� `setRequestedOrientation(ActivityInfo.SCREEN_ORIENTATION_SENSOR_LANDSCAPE)`锛宍exitCustomView()` 閲� `setRequestedOrientation(ActivityInfo.SCREEN_ORIENTATION_PORTRAIT)`锛堟柊澧� `import android.content.pm.ActivityInfo`锛夛紱`configChanges` 宸插惈 orientation 涓嶉噸寤恒€�
- **21:00 瑗跨敳 M谩laga vs Rayo Vallecano 浠嶆樉绀烘湭寮€璧�**锛氬綋鏃讹紙21:02锛塃SPN 鏁版嵁閲� status 杩樻槸 pre锛堝紑鐞冩櫄浜嗗嚑鍒嗛挓锛夛紱21:10 澶嶆煡 `fb-esp.1-401882759` 宸� `state=in status=live 1-0`锛屽垪琛ㄦ瘡 15 绉� `loadDay()` 鑷姩鍒锋柊锛屽埛鏂板悗鎸夐挳鑷姩鍙偣锛涢潪浠ｇ爜闂銆傝嫢浠嶄负 pre锛屾簮绔湭寮€鐞冿紝椤甸潰涓嶄細璇垽銆�
- 閲嶆柊鎵撳寘锛�
  - `desktop\dist\installer\瑙傛緶瀹夎绋嬪簭.exe` 148,253,184 B锛孲HA-256 `42E87C474BA2C35E58E15602B7D814B13255104D5CDC8E81B7A53E60FDD57770`锛堝唴宓� payload-1.1.1.zip锛宎pp.js/design.css/style.css 宸插悓姝ワ級銆�
  - `desktop\dist\payload-1.1.1.zip` 148,099,266 B锛圫HA-256 `143DD1C424B8F81A5FB1498C62EB39C547E6A412456F3D1ED0DF987BCCA608FC`锛夛紱`desktop\dist\Guanlan-1.1.1-win-x64.zip` 148,103,666 B锛圫HA-256 `B45B84B71D591B0AB6D9EBAAF25DB06F8669161D94D5DA443EAFC9A6CB0D3A9C`锛夈€�
  - `android\Guanlan-1.2.6.apk` 123,333,348 B锛寁ersionCode 9 / versionName 1.2.6锛寁3 绛惧悕锛孲HA-256 `1A053707A57E70F2AB6B4503CA320048B1A29AC4ED9DFA3EF181DD4F8B6D0932`锛涙瀯寤哄懡浠� `powershell -NoProfile -ExecutionPolicy Bypass -File build_apk.ps1 -Version 1.2.6`銆�
## v5.14锛欸itHub Releases 搴旂敤鍐呰嚜鍔ㄦ洿鏂帮紙妗岄潰 1.1.3 / Android 1.2.9锛�2026-12-21锛�
- **浠撳簱涓庡彂甯�**锛�<https://github.com/John-Liu1/guanlan>锛孯elease `v1.1.3`锛坕d 490724042锛夈€傝祫浜э細`Guanlan-Setup.exe`锛�148,257,280 B锛孲HA-256 `5e3475a42b26b6f243a92f4404110eed49c342fadb112753ecb323ceae799b86`锛夈€乣Guanlan-Android.apk`锛圓ndroid 1.2.9锛�123,337,444 B锛孲HA-256 `1f9913f6f83d5616be2133fd2adc655658530779ffc6daff089f97508da07fc8`锛夈€乣latest.json`锛�1,160 B锛夈€�
- **鏇存柊閫氶亾**锛氫紭鍏� `api.github.com/repos/John-Liu1/guanlan/releases/latest` 鈫� 璧勪骇 `latest.json`锛坄Accept: application/octet-stream`锛夆啋 璇� `desktop` / `android` 鐨� version/size/sha256/url锛汚PI 澶辫触鍥為€€ `https://gh-proxy.com/<release asset url>`銆備笅杞介『搴忥細API 璧勪骇 URL锛�302 鍒� release-assets锛屽甫 Accept锛夆啋 `github.com` 鐩撮摼 鈫� `https://gh-proxy.com/<鐩撮摼>`銆傛湰鏈� github.com 鐩磋繛瓒呮椂锛屼絾 api.github.com銆乺elease-assets銆乬h-proxy 鍧囬€氾紱Electron `net.fetch` 涓� Android `HttpURLConnection` 瀹炴祴閮借蛋閫氾紙api 200 鈫� asset 302 鈫� 206/200锛夈€�
- **妗岄潰 1.1.3**锛坄desktop/main.js`锛夛細鍚姩 5 绉掑悗 `checkForUpdates()`锛屼箣鍚庢瘡 6 灏忔椂涓€娆★紙浠呮墦鍖呯増锛夈€傚脊绐椼€屽彂鐜版柊鐗堟湰 vX銆嶁啋銆岀珛鍗虫洿鏂般€嶁啋 杩涘害绐� 鈫� 涓嬭浇 `Guanlan-Setup.exe` 鈫� SHA-256 鏍￠獙 鈫� `spawn(exe, ['/S','/DIR=<瀹夎鐩綍>','/LAUNCH'])`锛屽畨瑁呭櫒鍏堢粨鏉熸鍦ㄨ繍琛岀殑 瑙傛緶/GuanlanCore锛堣鐩栬繍琛屼腑鏂囦欢锛夊啀闈欓粯瀹夎骞跺惎鍔ㄦ柊鐗堟湰锛涘畨瑁呭櫒 `AppVersion=1.1.3`锛屾柊澧� `/LAUNCH`銆�
- **Android 1.2.9**锛坄MainActivity.java`锛夛細`onCreate` 璋� `checkUpdate(false)`锛堝惎鍔ㄨ嚜鍔ㄦ鏌ワ紝姣忓ぉ涓€娆℃垚鍔熸椂璁板綍鏃ユ湡锛夛紝璁剧疆瀵硅瘽妗嗭紙鈿欙級閲屾柊澧炪€屾鏌ユ洿鏂般€嶆寜閽紙`checkUpdate(true)`锛夛紱鍙戠幇鏂扮増鏈脊绐椼€岀珛鍗虫洿鏂般€嶁啋 `DownloadManager` 涓嬭浇鍒� Downloads锛堜紭鍏� API 璧勪骇 URL + Accept锛屽け璐ョ敤 `dl_fallback` 鐩撮摼閲嶈瘯锛夆啋 涓嬭浇瀹屾垚閫氱煡 鈫� 鐐归€氱煡鎴栧洖鍒� App 寮广€屾槸鍚︾珛鍗冲畨瑁呫€嶁啋 鏈巿鏉冦€屽畨瑁呮湭鐭ユ潵婧愩€嶅厛璺崇郴缁熻缃紝杩斿洖鍚庣户缁� 鈫� `ACTION_VIEW` 璋冭捣绯荤粺瀹夎鍣紙`REQUEST_INSTALL_PACKAGES` 鏉冮檺锛夈€�
- **鏈鏋勫缓**锛歚desktop\dist\Guanlan-1.1.3-win-x64\`銆乣desktop\dist\payload-1.1.3.zip`锛�148,102,908 B锛夈€乣desktop\dist\installer\瑙傛緶瀹夎绋嬪簭.exe`锛�148,257,280 B锛夛紱`android\Guanlan-1.2.9.apk`锛坴ersionCode 12 / 1.2.9锛寁3 绛惧悕锛夛紱`release\` 涓嬩笁浠跺涓� GitHub Release 涓€鑷淬€�
- 閲嶆柊鎵撳寘鍛戒护锛�
  - 妗岄潰锛歚node desktop\node_modules\@electron\asar\bin\asar.js pack desktop\_stage <dir>\resources\app.asar`锛沗ZipFile.CreateFromDirectory(<Guanlan-1.1.3-win-x64>, payload-1.1.3.zip, Optimal, $false)`锛沗csc.exe /nologo /target:winexe /optimize+ /win32icon:build\icon.ico /out:dist\installer\瑙傛緶瀹夎绋嬪簭.exe /r:System.Windows.Forms.dll /r:System.Drawing.dll /r:System.IO.Compression.dll /r:System.IO.Compression.FileSystem.dll /r:Microsoft.CSharp.dll /res:payload-1.1.3.zip,payload.zip custom-installer\installer.cs`銆�
  - Android锛歚powershell -NoProfile -ExecutionPolicy Bypass -File android\build_apk.ps1 -Version 1.2.9`銆�
- 鍙戝竷鏂扮増鏈祦绋嬶細鏀� `package.json` / `AndroidManifest.xml` 鐗堟湰 鈫� 鎸変笂闈㈤噸鎵撳寘 鈫� 寤烘柊鐨� GitHub Release锛坱ag `vX.Y.Z`锛変笂浼� `Guanlan-Setup.exe`銆乣Guanlan-Android.apk`銆乣latest.json`锛堝～鏂� size/sha256锛夛紱鏃х増瀹㈡埛绔鍙� `releases/latest` 鍗虫彁绀烘洿鏂般€�
## v5.15锛氭墜鏈烘棩鍘嗙偣鍑讳慨澶� + 浠撳簱鏀瑰悕璇存槑锛�2026-12-21锛�
- **鎵嬫満鏃ュ巻鐐逛粈涔堥兘娌″弽搴旓紙鍙兘鍏抽棴锛�**锛歚app.js` `calOpen()` 鎶婇伄缃� `#m-cal-mask`锛坺-index 399锛夋寕鍦� `document.body`锛岃€屾棩鍘� `#m-cal-pop`锛坺-index 400锛夊湪 `#menu-view` 鍐咃紱`#menu-view` 鏈� `isolation:isolate` 褰㈡垚鐙珛灞傚彔涓婁笅鏂囷紝鏃ュ巻鏁翠綋钀藉埌閬僵涓嬮潰 鈫� 鐐规棩鏈�/鍒囨湀鍏ㄨ閬僵鍚冩帀锛堢偣閬僵鍙Е鍙戝叧闂級銆備慨澶嶏細閬僵鏀逛负杩藉姞鍒� `pop.closest('#menu-view') || document.body`锛屼笌鏃ュ巻鍚屼竴灞傚彔涓婁笅鏂囷紙400 > 399锛夈€侰DP 390脳844 楠岃瘉锛歚elementFromPoint` 鍛戒腑鏃ュ巻锛坄inPop=true`锛夛紱鐐� `鈥篳 鍒囧埌 2027骞�1鏈堛€乣鈥筦 鍒囧洖锛涚偣 2026-12-21 鍚� `.m-day.active=2026-12-21`銆佸脊绐椾笌閬僵鍧囧叧闂紱閬僵 rect 0,0,390,844锛涚偣閬僵鍙叧闂€�
- **GitHub 浠撳簱鍚�**锛欸itHub 浠撳簱鍚嶅彧鍏佽 ASCII 瀛楁瘝/鏁板瓧/`-`/`_`/`.`锛屾棤娉曠敤銆岃婢溿€嶄綔浠撳簱鍚嶏紙API 鏀瑰悕浼氭妸鍚嶅瓧娓呮垚 `-`锛夛紝浠撳簱淇濇寔 `John-Liu1/guanlan`锛涗粨搴撴弿杩颁笌 README 鏍囬鏀逛负銆岃婢� 鈥� 瑙傚ぉ涓嬭禌浜嬶紝瑙堢珵鎶€椋庝簯锛圵indows + Android锛夈€嶃€�
- **v1.1.4 / Android 1.2.10**锛歊elease v1.1.4锛坕d 490742271锛夛紝`Guanlan-Setup.exe` 148,257,280 B SHA-256 `50b7a465fea0a46c8fc0fd754f6c3250f63662efd290012604defdb04ca040fc`锛沗Guanlan-Android.apk` 123,337,444 B SHA-256 `8028992765e8050e955095b1a4c18c8ea598cbd99c4fa19dbf44d02786c4d39d`锛沗latest.json` 877 B銆傛棫 v1.1.3 release/tag 宸插垹銆�
## v5.16锛氭洿鏂伴€氶亾鍔犲浐锛堟闈� 1.1.5 / Android 1.2.11锛�2026-12-21锛�
- **妗岄潰鏇存柊澶辫触锛圚TTP 400锛夋牴鍥�**锛氬尶鍚嶈皟鐢� `api.github.com` 鐨勯厤棰濇寜 IP 璁＄畻锛�1.168.179.200 褰撴棩 60 娆�/h 宸茬敤灏斤紝`releases/latest` 鍙婂叾璧勪骇 URL 杩斿洖 403/闄愭祦椤碉紱鏃х増鍊欓€夐『搴忔槸銆孉PI 璧勪骇 鈫� github.com 鐩撮摼 鈫� gh-proxy銆嶏紝涓� `downloadFile` 娌℃湁瓒呮椂锛岀洿杩炴寕璧锋椂鐣岄潰灏卞崱鍦ㄤ竴鏉＄嚎璺笂銆�
- **妗岄潰 1.1.5锛坄desktop/main.js`锛�**锛歚fetchUpdateInfo` 鏀逛负鍏堣 `gh-proxy.com/.../releases/latest/download/latest.json`锛堥潤鎬佹枃浠讹紝涓嶅崰 API 閰嶉锛夛紝API 鍙綔鍏滃簳骞剁敤浜庤幏鍙栬祫浜х洿閾撅紱`downloadFile` 鍔� AbortController锛氳繛鎺� 25 s 瓒呮椂銆佽鏁版嵁 45 s 鏃犺繘灞曡秴鏃讹紱鍊欓€夌嚎璺� `gh-proxy 鈫� github 鐩撮摼 鈫� ghfast.top 鈫� API 璧勪骇`锛岄€愪釜澶辫触鑷姩鎹㈢嚎骞惰仛鍚堥敊璇紙`涓嬭浇澶辫触锛坓h-proxy:鈥︼紱github:鈥︼級`锛夈€�
- **Android 1.2.11锛坄MainActivity.java`锛�**锛氳嚜鍔ㄦ鏌ユ洿鏂拌妭娴� `24h 鈫� 1h`锛堜慨澶嶅綋澶╁彂甯冩柊鐗堝悗鎵嬫満涓嶆彁绀猴級锛沗checkUpdate` 鍏堣 gh-proxy `latest.json`锛孉PI 鍙綔鍏滃簳/鍙� APK 鐩撮摼锛沗startApkDownload` 涓荤嚎璺� `gh-proxy.com/<url>`锛屽け璐ュ洖璋� `dl_fallback` 鎹� `github.com` 鐩撮摼銆�
- **鏋勫缓**锛歚desktop\dist\Guanlan-1.1.5-win-x64\`銆乣payload-1.1.5.zip`锛�148,103,234 B锛孫ptimal锛夈€乣desktop\dist\installer\瑙傛緶瀹夎绋嬪簭.exe`锛�148,257,792 B锛孲HA-256 `4b84531f82fa29be0c7f2cef4fee26e87bff0ba317314553e4b089f6c3473f05`锛岄潤榛樺畨瑁呭埌 `C:\AIwork\_t15\Guanlan` 楠岃瘉 INSTALL_OK銆佹闈㈠揩鎹锋柟寮忋€佸嵏杞芥敞鍐岃〃椤瑰潎鐢熸垚锛夛紱`android\Guanlan-1.2.11.apk`锛坴ersionCode 14 / 1.2.11锛�123,337,444 B锛孲HA-256 `e1c6ae7846fe3405c7a85440a519114b1754c8091d77669b20bdf88803df13da`锛夈€�
- **鍙戝竷**锛歊elease `v1.1.5`锛坕d 490751810锛夛細`Guanlan-Setup.exe` 148,257,792 B銆乣Guanlan-Android.apk` 123,337,444 B銆乣latest.json` 897 B銆傜洿閾句笌 gh-proxy 鎷夊彇 `latest.json` 鍧囦负 200 涓� `version=1.1.5`锛涙棫 `v1.1.4` release 涓� tag 宸插垹銆�
- **娉ㄦ剰**锛氬凡瑁� 1.2.10 鍙婁互涓嬬殑鎵嬫満浼氳鏃х増 24h 鑺傛祦鎸′綇鎻愮ず锛岄渶瑕佹墜鍔ㄥ畨瑁呬竴娆� 1.2.11锛堟垨绛� 24 h锛夛紝涔嬪悗鎸夊皬鏃舵鏌ャ€�


## v1.1.7 / Android 1.2.13（2026-12-21）：直播卡顿优化 + NFL 转播台源 + 抖音校验

- **播放器防卡顿（app.js）**：HLS 主清单超时 10s/重试 2 次、分片 12s/2 次；IPTV 线路 liveSyncDurationCount 2 / maxLatencyDurationCount 4 / maxLiveSyncPlaybackRate 1.15；缓冲（waiting）超过 3.5s 且未恢复 → 跳到直播最新画面；5s 仍卡住或 60s 内长卡顿 ≥3 次且存在其它可用候选 → 自动换下一条线路；对多条候选清空缓冲后重试。
- **NFL 源修正（server.mjs）**：按 ESPN 转播台（broadcasts）匹配 IPTV 频道（CBS→CBS-NFL/CBS.*，NBC→NBC-NFL/NBC.*，FOX→Fox.*，EPSN/ABC/Sky 同理），不再放与 NFL 无关的频道；抖音房间需 room.status===2 且标题命中 NFL 关键词才出候选；新增 /api/iptv 调试路由（频道健康检查）。
- **抖音**：抖音需登录态与合法签名，当前仅对直播中且标题匹配的 NFL 房间出候选（如 NFL 超级碗房）；无可用房间时不出线。
- **发布**：Release v1.1.7（Guanlan-Setup.exe 148,259,328 B / Guanlan-Android.apk 123,337,444 B / latest.json）；README 同步版本表。
