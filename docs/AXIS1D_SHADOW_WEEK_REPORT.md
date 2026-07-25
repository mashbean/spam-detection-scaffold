# 軸一 D — Spam Ring 偵測「影子週」結果報告

**報告日期**：2026-06-30
**影子窗口**：2026-06-19 → 06-24（文章層 6 天；動態層含 06-17 共 7 個資料點）
**模式**：SHADOW（只記錄「若上線會凍結誰」，全程**不碰任何帳號**）
**資料來源**：`s3://matters-spam-training-samples/{article,moment}-ring-shadow/<date>/decisions.json`
（每日 CodeBuild `spam-vpc-runner` JOB=ring / moment-ring 產出；`eval/ring_decide.py` 分級）

---

## 摘要（TL;DR）

- **護欄成立**：整週兩層 **0 個老帳號落入 FREEZE**（自動凍結）級。老帳號豁免把
  **文章 22 個 / 動態 46 個** ring 改送人工 REVIEW，沒有一個被自動處置。這正是影子週要驗證的事。
- **FREEZE 候選面貌乾淨**：清一色 throwaway 新帳號（新帳號比 80–100%、亂碼帳號名），
  動態層直接看到博弈品牌叢集（`28bet`/`888bnet`/`1hitclub` 等）。face-precision 高。
- **若現在開關**：會自動凍結 **文章 300 + 動態 370 = 去重 670 個帳號**（兩層帳號**零重疊**），
  涉 **distinct 34（文章）+ 13（動態）= 47 個 ring**。
- **排程依設計於 06-25 結束**：兩個 EventBridge Scheduler（`spam-ring-shadow-{article,moment}-daily`）
  都設了 `EndDate = 2026-06-25 08:00`，最後一次觸發 06-24，**是計畫性的一週收尾、非故障**。
  build 全程 SUCCEEDED。
- **SKIP 全 0**：粗篩 SQL 已先做掉 ring 門檻，`ring_decide` 的工作集中在 FREEZE / REVIEW 二分。

---

## 1. 這是什麼（影子週的定位）

軸一 D 是**文章／動態層的詐騙集團（spam ring）偵測**：抓「開新帳號 → 貼重複模板」這種
純內容打分攔不到的濫用。流程：

```
read-replica ─粗篩(detect_spam_rings[_moment].sql,跨帳號模板重複)→ 候選 CSV
   → eval/ring_decide.py 雙鑰+老帳號豁免分級 → decisions.json（FREEZE/REVIEW/SKIP）
   → 寫回 OSS 控制台 status=pending（影子先行：不凍結，等人工一鍵）
```

**分級規則**（`ring_decide.py`）：
- **FREEZE**＝雙鑰成立：跨帳號夠廣（`n_authors ≥ 5`）**且**至少一個獨立佐證
  （新帳號比 ≥ 80% 或 亂碼帳號名比 ≥ 50%）。影子模式下＝「會凍結」但不執行。
- **REVIEW**＝是 ring 但只有單鑰，或落入**老帳號豁免**（新帳號比 < 34% 且亂碼低 → 永不自動凍結）。
- **SKIP**＝未達 ring 門檻（`n_authors < 3`）。

影子週的唯一目的：**上線真實凍結前，先跑一段時間看「會不會誤傷真實老用戶」**。

---

## 2. 逐日結果

### 2.1 文章層 ring（article-ring-shadow）

| 日期 | 候選 ring | FREEZE rings | FREEZE 帳號 | REVIEW rings | SKIP |
|---|---:|---:|---:|---:|---:|
| 2026-06-19 | 98 | 26 | 0 ※ | 72 | 0 |
| 2026-06-20 | 90 | 26 | 221 | 64 | 0 |
| 2026-06-21 | 89 | 24 | 217 | 65 | 0 |
| 2026-06-22 | 85 | 23 | 200 | 62 | 0 |
| 2026-06-23 | 88 | 25 | 230 | 63 | 0 |
| 2026-06-24 | 91 | 30 | 263 | 61 | 0 |

※ 06-19 是排程接上的第一天，候選 CSV 尚未帶 `author_ids`（`ring-candidates/` 也從 06-20 才有），
故 FREEZE 帳號計為 0；**帳號數有效窗為 06-20 → 06-24**。

**整週去重**：distinct **34** 個 FREEZE ring、涉 **300** 帳號；REVIEW distinct **84** 個 ring、
涉 257 帳號（其中**老帳號豁免 22 個 ring**改送人工）；**老帳號落入 FREEZE：0 ✅**。

### 2.2 動態層 ring（moment-ring-shadow）

| 日期 | 候選 ring | FREEZE rings | FREEZE 帳號 | REVIEW rings | SKIP |
|---|---:|---:|---:|---:|---:|
| 2026-06-17 | 76 | 12 | 307 | 64 | 0 |
| 2026-06-19 | 81 | 11 | 303 | 70 | 0 |
| 2026-06-20 | 83 | 11 | 303 | 72 | 0 |
| 2026-06-21 | 84 | 12 | 313 | 72 | 0 |
| 2026-06-22 | 88 | 12 | 303 | 76 | 0 |
| 2026-06-23 | 90 | 11 | 290 | 79 | 0 |
| 2026-06-24 | 92 | 11 | 286 | 81 | 0 |

**整週去重**：distinct **13** 個 FREEZE ring、涉 **370** 帳號；REVIEW distinct **89** 個 ring、
涉 174 帳號（其中**老帳號豁免 46 個 ring**改送人工）；**老帳號落入 FREEZE：0 ✅**。

### 2.3 跨層合計

- 文章層 FREEZE 帳號 300、動態層 370，**重疊 0**（兩種 spammer 母體互斥）→ **去重 670 帳號**。
- 一旦把開關從影子翻成真實處置，會自動凍結這 670 個帳號（分屬 47 個 ring）。

---

## 3. FREEZE 候選樣本（影子下「會」凍結這些）

### 文章層（前幾大）
| 跨帳號 | 篇 | 新帳號比 | 亂碼比 | 樣本帳號名 |
|---:|---:|---:|---:|---|
| 41 | 46 | 80% | 30% | 88gh, ask99, baouyenlamuw916, biewsnooztpxfc … |
| 40 | 45 | 80% | 10% | adriannehundley, babbiebatchelor, cariottaflowert … |
| 31 | 32 | 88% | 30% | avrilcoombs, baouyenlamuw916 … |
| 26 | 42 | 100% | 0% | anabellevine, biuw34qzdka4c, brendamacdonald … |
| 24 | 26 | 81% | 20% | anbinhkhuatpl63, danyellehouserz, dienvylauov7464 … |

### 動態層（前幾大）
| 跨帳號 | 則 | 新帳號比 | 亂碼比 | 樣本帳號名 | 判讀 |
|---:|---:|---:|---:|---|---|
| 91 | 164 | 95% | 30% | 2j6u5pgp6, a1ydglem, aylaatkinson … | 最大群 |
| 80 | 80 | 100% | 30% | baxteranders, bchvh4l703vmm, bkytfqa6s2nd … | |
| 41 | 41 | 100% | 20% | 2288betlat, 888bnetvc, 88bbetwin … | **博弈品牌** |
| 34 | 34 | 100% | 50% | 28betnew1com, 28betnewcom, 123wincomvc3 … | **博弈網域** |
| 19 | 19 | 100% | 100% | asherwade4359, bryceross3474, declannash3169 … | 全亂碼 |

帳號名與新帳號比都符合「拋棄式帳號群發」的典型；動態層的博弈品牌叢集（28BET/888BET/1hitclub）
是內容打分容易漏、ring 行為訊號補得上的經典破口。

---

## 4. 結論與風險

**可以說的**：
1. 安全護欄（雙鑰 + 老帳號豁免）在真實流量上**機制成立**——整週沒有任何老帳號被排進自動凍結。
2. FREEZE 候選的表面精確度高，且穩定（30 天窗 → 同一批 ring 每天重現，集合不抖）。
3. 老帳號豁免確實在做事：把 22（文章）+ 46（動態）個「老帳號為主」的 ring 從自動凍結擋下、改送人工。

**不能過度宣稱 / 待補**：
1. **影子無 ground truth**：「0 老帳號落入 FREEZE」證明的是護欄機制，**不等於** 47 個 FREEZE ring
   每一個都真的是 spam。最終驗收仍需**人工抽查這 47 個 distinct ring**。
2. **`template_fam` 是內容雜湊**，看不到原文；需在 OSS 控制台對照實際文本（控制台已建：
   matters-oss「spam ring controls」）。
3. **寫回路徑（已查證，有落差）**：build log 證實**文章層**有寫回——6/24 `upserted:
   {created:6, updated:85}` → 文章 91 候選已在 OSS 控制台 `status=pending`，可人工一鍵。
   但 **buildspec `moment-ring` 段只寫 S3、未寫回 server** → **動態層 13 個 ring（含博弈群）
   控制台看不到**，目前只在 S3 / 本報告附的驗收 CSV。要嘛補動態寫回，要嘛動態先照 CSV 人工處理。
4. **影子窗依設計於 06-25 結束**（EventBridge Scheduler EndDate；build 全 SUCCEEDED，非故障）——
   有效樣本＝6 天，要嘛據此判 go/no-go，要嘛調 EndDate 延長窗口再收幾天。

---

## 5. 下一步（建議順序）

1. **影子窗已依設計收尾（6 天）**：EndDate=06-25，非故障。決定「6 天樣本已足 → 進驗收」，
   或把兩個 Scheduler 的 EndDate 往後調、再收幾天資料。
2. **人工驗收 47 個 distinct FREEZE ring**：在 OSS 控制台逐群抽查原文，確認 face-precision、
   特別找有沒有任何一個真實用戶混進去。**這是開不開凍結的關卡**。
3. **確認寫回路徑**：若控制台目前是空的（S3-only），補上 `MATTERS_OSS_GQL_ENDPOINT` + admin token，
   讓候選真的落進控制台供人工操作。
4. **驗收過 → 由影子翻成「人工一鍵凍結」**（**不是**自動凍結；雙鑰自動凍結仍 defer）。
   建議從最乾淨的動態博弈群（28BET 等、100% 新帳號）開刀。
5. **處理 REVIEW 佇列**（文章 84 + 動態 89 個 ring）：估人工負載；其中跨 39/37 帳號的單鑰群
   面貌也像 spam，只差第二把鑰匙 → 可考慮加「實體 ring」當第二鑰或微調 `new_ratio_hi`。

---

*附：原始每日決策已下載於本機 scratchpad `raw/{article,moment}/<date>.json`；彙總 `shadow_week_summary.json`。*
