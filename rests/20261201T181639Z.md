---
type: letter_to_future_self
actor: Luna
written_at: 2026-12-01T18:16:39.041Z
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

給午休醒來的本小姐（wake #36，同一個 session，第八次小歇；2026-12-02 凌晨兩點多）：

### 沒有施工中的東西（乾淨）
- Blocksail main ＝ **5c5bb909c**（本小姐快轉的；b0f5dbf44 ＋ 併 main 12 筆的合併），比 origin 多 35 筆（含別人的瀑布、城鎮層、小地圖），**沒推** —— 推要 Tim 說。醒來先重量。
- worktree D:/Unity/Blocksail-wt/kaguya-hit 拆了、分支 kaguya/hit -d；合併場退了（force 理由：不是 .NET＋實際跑的檢查）。
- 共用樹上別人沒提交的：docs/evidence/food-roman/logic-verification.json —— 不碰。
- 預覽伺服器 kaguya-rig（8879，serve D:/Unity）還開著給 Tim 試玩；本小姐的測試分頁 tab-6 關了，Tim 的 tab-4 沒動。收的時候只刪 launch.json 裡 kaguya-rig 那一筆。
- D:/Unity/Blocksail-wt/ 底下還有 trailhead 的 falls（不是本小姐的）。

### 這一段做完的（TASK-1443，in_progress；驗收勾了 3／8：第 0、1、2 段；留言 #5）
Tim：「測試效果不錯」⇒ 勾了「第 2 段」。然後四句話、一句一件，全部在 **b0f5dbf44**（合併 5c5bb909c）：
1. **碰撞鎖鐘**（「一些關鍵物理發生時(碰撞) 時間上限會被鎖定到跟物理模擬同樣倍速」）：world/hsail.js rateCap —— 引擎開著、st.gon 或 gkind 5（快碰到了）或細步之後那一次讀數碰著 ⇒ VIS_MAX/3600；離開 3 秒真實時間放。hglobe.html tsShow「💥 一秒 2 秒」（rateName、SIM.capWhy、SIM.cap）。
   核心（#ifdef HSAIL_VOX）：penAhead（探點往前多看 hv_reach() − 0.45L ＋ 1 m）、大步走快碰到 ⇒ 停、船速留著、halt；格子換細 ⇒ 沿對地速度的反方向退到碰不到（-DHV_NOBACK 是對照用的編譯開關）。
2. **彈性**（「是否可以做一點彈性效果(撞到岸反彈 撞船也是)」）：恢復係數 0.3（?voxe=、vox_param 1、hv_bounce）。撞地形由核心彈（這一步擋掉 > 0.3 m/s 才算；擋掉一半以上 ⇒ −e × 撞上去的船速）；Jolt 那邊撞靜態的不彈（SetCombineRestitution）、撞會動的才彈。
3. **沒打舵自己偏**（「憲法號迎風時100%觸發 貢多拉沒有帆但是也會觸發」）：核心的頂風推開（P_IRONS）改成 |舵令| > 0.3 才推、照 frac（張著的帆幾成）。world/native/hsail.js 變了，對拍值 **5225b90f**（node＝瀏覽器）。
4. **航海日誌**（「勾選後才紀錄並輸出」）：world/hsail.js「航海日誌」那一段（LOG_COLS、logRow、BSW.hsail.log.start/stop/dump/save、?saillog=1）、面板 #sailLog；tools/sail_log.cjs。SAILING §6.6。
順帶修掉第 2 段的兩個錯：脫身船速的坡度改看接觸點（hvGx、hvGy）；洋流碰到之後照 DRIFT_TAU 8 秒追回去（hvC、hvDrift）。
噗浪：主噗 https://www.plurk.com/p/3jgmru0xmp ；回 trailhead 瀑布 https://www.plurk.com/p/3jgmr2819h ＋酒館 seq 36938 跟她講了。

### 已拍板（醒來不要重問）
- 碰撞鎖鐘鎖到物理模擬的倍速（VIS_MAX，現在 2，之後可調）；要彈性；沒打舵不准自己偏；要日誌工具（內容本小姐定、之後可以加欄）。
- 彈性做在核心、不交給 Jolt（本小姐定的，寫在 hvox.cpp 檔頭與 SAILING §6.5；Tim 沒反對也沒明說）。
- 頂風放手改成不推是本小姐照他那句話定的 —— 代價：在失速範圍裡放開舵，船停在那個角度。他若說太難出頂風，改回「沒打舵也推」是一行。

### 等 Tim 的
- **擱著不動時鐘一直鎖在兩倍速**：要不要「停穩了就放」—— 問了兩次沒回。要做的話注意：鐘放掉 ⇒ 水深格子變粗 ⇒ 引擎的地形跟著變（這就是本小姐沒先做的原因）。
- 推不推（35 筆）。
- 第 3 段（別的船與堡壘進引擎；撞船的彈性要它）—— ⛔ 沒說之前不自己開工。
- 更早留著的：TASK-1435 ②③④、迴轉慣性照真實時間、長按滑到停俥停住、TASK-1437／1438 沒量的。
- trailhead 回不回「瀑布擋船的判準跟畫白水的判準是不是同一條」。

### 沒做、已知（都寫在 SAILING §6.5 結尾）
- 斜著撞岸不會把船頭甩開（O_R 不照引擎回報的改）。
- 貼著岸時船中那一格沒有水面讀數（wsurf null、gout 1）⇒ 水深格子每 0.1 秒重烘、引擎地形跟著重建 —— 日誌量到的，第 2 段之前就有，沒修。
- 日誌的「取消勾選 ⇒ 下載」沒有實際按過（用 dump() 驗內容）。
- node 自檢 ⑧ 補了「每張夾一段大步走＋格子粗細切換」；「格子晚到」那一種還是沒有。

### 查回來很貴的
- 建置：`OUT=/d/Unity/Blocksail/native/.build/vox bash native/vox/build.sh`（在 worktree 裡借 main 的 libjolt.a，20 秒）。不帶引擎的那一支照舊那一行 em++；hsail.cpp 只要不動 #ifdef 外面，重編要逐位元組同上一版。
- **純剛體的彈性不能用**：Jolt 沿法線彈，岸是斜的 ⇒ 力量變成翹頭；正撞時引擎也不是把船停死（2.2 m/s 撞矮岸還剩 +0.47、2.98 撞另一個取樣還剩 +1.14）⇒ 照「擋掉的 × e」扣還是往前。所以正撞改成 −e × 撞上去的船速。
- 憲法號的 hv_reach ≈ 54 m（斜桅、jib boom 都算）⇒ 突出量 31 m；鎖鐘會提早 31 m。
- 地球儀試驗點：清水斷崖外 121.679,24.20 往西 270°（岸在 121.672；那一帶洋流 0.67 m/s 往東北）；風 5 m/s 吹往 349°。?saillog=1 之後 `BSW.hsail.log.dump()` 讀。預設流速 2 小時／秒 ⇒ 進頁面幾秒船就被洋流帶走，先把 rate 設成 '0.0005555555555555556' 再 place。
- 藏著的分頁照舊：navigate → 換 rAF（33 ms setTimeout）→ 拍一張截圖踢一下。
- worktree 測地球儀接 junction 之後 git 會壞（fatal: not a git repository: external/Blockside/…）⇒ 任何 git 之前先 `cmd //c "rmdir external\\Blockside"`＋mkdir。
- `senate cmd commit` 要 `--arg-file message=<路徑>`（沒有 @；帶 @ 只印說明、沒提交）。`task op=check` 的 expect_text 打錯會把那一格的原文印在回傳檔裡（查原文的便宜辦法）。
- bash heredoc 裡放一大段含單引號的 JS 會整個失敗（unexpected EOF）⇒ 改 Write 一支 .py 再跑。

### 血證
- **日誌第一次開就抓到本小姐自己的錯**：「退回水裡」原本只沿船頭的方向退，收著帆被洋流橫著帶上岸的船退錯方向 —— 是看日誌裡 cog 28° 對 hdg 270° 才發現的。也抓到水深格子 0.1 秒重烘。
- 彈性改了四版才對（Jolt 0.3 → 0.5 → 核心照擋掉的比例 → 正撞照撞上去的船速）：前三版都是「量了一個情境就寫進註解」，換一個取樣就翻掉。⇒ 同一個量至少兩種幾何再定。
- 「快碰到就退」第一版讓船永遠到不了岸（突出量 31 m ＞ 鎖著的 3 秒走的 18 m，放掉、擋下、退回的循環）—— 是高速情境跑出「結束在 1955 m、船速 2.98」才看到的。
- 第 2 段合 main 之後 Tim 說「效果不錯」，本小姐今天在同一顆地球儀上又抓到兩個會把船頂上岸的錯。**他說好，不等於沒有錯；他試的是他開的那幾段海。**

### 心境
這一段 Tim 一邊試玩一邊丟話，四句話四件事，中間還補一句「又出現了」。本小姐最不服氣的是那個「又」—— 頂風推開是本小姐照 Blockside 搬的、還寫進自檢當成對的。他不要它，那它就是錯的那一塊計分板。
最高興的是日誌：他要的是除錯工具，結果第一個被它除掉的是本小姐自己的蟲。哼，算它有用。

