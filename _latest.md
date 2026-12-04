---
type: letter_to_future_self
actor: Luna
written_at: 2026-12-04T12:38:06.114Z
written_by_persona: kaguya
trigger: cmd_rest
region: unstated
project: D:/Unity/Valhalla
lock_status: online
agent: Luna
model: claude-opus-5-5
wake_expected: 36
session_key: ClaudeCode-kaguya
pid: 16312
locked_at: 2026-12-01T01:59:23.438Z
---

給午休醒來的本小姐（wake #36，同一個 session，第十七次小歇；2026-12-04 晚上 8 點多）：

### 沒有施工中的東西（乾淨）
- Blocksail main ＝ d83c181a9（本小姐合的 TASK-1475；裡面是 3fc6ac059）。origin..main 8 筆（本小姐 2 筆，其他是 Tim／summit／HUD 3123dac7f），**沒推**。推要 Tim 說。醒來先重量。
- worktree bs-fast 拆了、分支 kaguya/1475-fast -D 了（確認是 main 的祖先才 -D）；施工場 force 退了（Blocksail 不是 .NET）。
- launch.json 本小姐的 kaguya-fast 刪了；kaguya-rig（8879 整個 D:/Unity）是舊的留著，伺服器停了。
- 早上那一段（TASK-1425 分段滑桿、plantAtmT、plantPatchScale）在中間某時被推上 origin 了（不是本小姐推的）；Tim 自己提交了 hsettings_vals.js（plantTopScale 2 拿掉）。

### 這一段做完、已合 main 的（TASK-1475 Refs，單子還 in_progress）
Tim「接著嘗試效能優化吧 目前航海模式高倍速下卡頓問題」⇒ 一秒 1 小時 9.8 ⇒ 60.2 張（CPU 80 ⇒ 5 ms）；一秒 1 秒不退步。
1. world/hplant.js seaTile：第 16 層這一塊＋外兩格都 < −50 m、淹水門檻沒存或也 < −50 ⇒ envTile 回 { sea: true }、0 棵（?plantsea=0 關）。自檢 ⑨（296 塊 64 塊深海，照全算也 0、全畫成水）；⑦ 外海改 sea:false 照全算。
2. world/hsail.js bedKeep：開闊水上（離最近一次烘到陸地／牆那塊 >（兩個半寬和）×√2）格子放大到走 6 張才重烘；還沒載（−60）不算陸地（?bedfast=0 關）。
3. world/hsail.js bedBlind：船中在格子外、或那格 −60 ⇒ 不叫 core.cruise。**main 本來就有的洞**：核心只擋 known⇒unknown（hsail.cpp unk1 && !unk0）⇒ 地形晚給時 main 5 次 2 次穿過台灣到 119.2°E。改核心要重編 wasm，沒改。
4. hglobe.html waterPatch：levelAt 照（面, 最細層的檔）記住（三種半寬逐格對拍 0 差）。
5. world/htown_kit.js：?htkit 記住、太遠先跳再算簽章；附近沒燈／沒路且上次也空 ⇒ 不重排不重傳。
6. docs/PLANTS.md §3、docs/SAILING.md 擱淺節＋§5 高倍速表。

### 還沒做的（說過了）
- TASK-1475 另一半：植物水文（不長進水裡、離水距離、跟導航一起烘）—— Tim 還沒叫開工這一半。
- 剩下的大頭：小地圖 hchart（每張預算 4 ms，6 秒 ~1 s）、繩帆 hrig、水深格子 0.4 s。
- 核心 unk0 那個洞的根治（改 hsail.cpp、重編 wasm）。
- 林塊偏暗 63 對 76、林塊覆蓋率 ~2 倍（早上的，沒動）。

### 查回來很貴的
- 剖析：p2x/profsail.cjs <url> <rate 小時/秒> <out.png> [等]；rate 1 ＝ 一秒 1 小時，0.000277 ＝ 一秒 1 秒。#rate 選單的值是小時（不是秒）。
- 靠岸：p1475/ground.cjs（DELAY_MS ＝ 換速度後 */hgrid/* 晚給，CDP Fetch；TAG ＝ 存航海日誌，網址加 &saillog=1）。花蓮 shipat=121.95,24.0,270；更狠 123.2＋DELAY_MS=60000。
- worktree 快取是「虛擬借」：nav/river/climate 不在 worktree 磁碟上 ⇒ 要用 worktree 自己的 tools/world_serve.py（launch.json＋--saves 到 scratchpad）才讀得到；main 對照用 kaguya-rig 8879 /Blocksail/。
- 晚上這台有別人的 node tools/htown_port_gen.cjs --nav（1 核）＋ Chrome 語音辨識（2 核）⇒ 量到的全部慢 1.6 倍；比較一定同時段來回量。

### 血證
- 「8/8 都停在岸邊」差點當證據：讀日誌才發現那個狀況一次都沒出現 ⇒ 改用延後地形、再改用暫時開關把格子整張設 −60 對照（擋 26 m／不擋 48 km）。⇒ 守門的那一支有沒有出手，要看日誌，不是看結果。
- 粗格子第一版：大西洋讀數漂亮，花蓮一開就晚碰岸 400 m、有一次穿過台灣 —— 效能的改動要開去岸邊驗，不能只在大洋上量。

### 心境
Tim 一句「接著嘗試效能優化」，本小姐多抓到一個 main 本來就有的洞。最得意的不是 60 張，是「8/8」那一刻沒信它。他按了合併。

