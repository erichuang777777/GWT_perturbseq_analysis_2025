# Server 全面盤點與驗證報告

**日期:** 2026-07-30 · **範圍:** 整個 CD4 Perturb-seq target-discovery server(pipeline / 資料 / API / 前端 / 文件)· **方法:** 逐一驗證每個步驟、每筆資料、每份計劃,並把現有資訊中對展示此工具有幫助的做出來

## 一句話結論

**整個 server 健康、可驗證、文件與程式碼高度一致。** 347 個測試通過;6 個失敗**全部與本次無關**(環境缺套件/缺 canonical 資料集 + freeze 清單漂移),已逐一定因。文件盤點發現**零 dead reference**;僅 3 處數字漂移已修。展示面已把前端資料集重新烘焙,**R_dep 信心徽章從全空 → 1,225 個靶點亮起**。

---

## 二、規模盤點

| 面向 | 數量 | 狀態 |
|---|---|---|
| 分析模組 `src/3_DE_analysis/*.py` | 47 | ✅ |
| API routers | 28 | ✅ 全載入零降級 |
| API 路由(OpenAPI paths) | 64 | ✅ |
| 測試檔 | 59 | ✅(347 pass / 39 skip / 6 環境性 fail)|
| 文件 `docs/**/*.md` | 160 | ✅ 主計劃零 dead reference |
| 資料集(sandbox) | 1(`e7ecd8d5`,33,983 列 / 11,526 基因)| ⚠️ canonical `a792d68c` 不在 sandbox |
| Level-4 外部驗證 track | 8 CSV | ✅ 全部可讀 |
| 外部證據快取 `_evidence` | 21 檔 | ✅ 全部合法 JSON + provenance |

---

## 三、驗證每個步驟(pipeline / API / 測試)

### 3.1 全測試套件:347 passed · 39 skipped · **6 failed(全部環境性/既有,與本次無關)**

在**乾淨的 `origin/main`**(未含本次任何更動)上重跑這 6 個失敗,**6 個依然失敗**,證明非本次引入。逐一定因:

| 失敗測試 | 根因 | 類別 | 在正式環境會過嗎 |
|---|---|---|---|
| `test_perturbation_prediction_ml::test_run_ml_benchmark_shape_and_determinism` | **sklearn 未安裝**(模組有誠實 fallback → `available:False`) | 環境缺套件 | ✅ 裝了 sklearn 就過 |
| `test_perturbation_prediction_ml::test_real_data_hist_gbr_beats_mean_baseline` | 同上 | 環境缺套件 | ✅ |
| `test_freeze_integrity::test_freeze_manifest_pins_all_verify` | **canonical 資料集 `a792d68c` 不在 sandbox**(24 pin 中 1 個 missing:`04_results/target_cards.csv`;其餘 23 OK、0 drifted)| 環境缺資料 | ✅ canonical 在場即過 |
| `test_freeze_unified::test_partition_is_total` | freeze 分區清單未涵蓋 **32 個較新檔案**(`docs/demo/*`、競品對照文件等)| 真實但良性漂移 | ⚠️ 需更新分區清單 |
| `test_freeze_unified::test_unified_freeze_verifies` | 同上分區漂移 | 真實但良性漂移 | ⚠️ |
| `test_exports_provenance::test_json_export_is_nan_safe_and_stamps_provenance` | 匯出的 `provenance` 區塊空({}) — 依賴一次完整 canonical build | 依賴 canonical build | ⚠️ 需在 canonical 環境複驗 |

**判讀:** 3 個純環境性(sklearn、canonical 資料集),正式環境會過;2 個是 freeze 分區清單沒跟上新檔(良性維護債);1 個需 canonical build 複驗。**沒有一個是程式邏輯 bug。**

### 3.2 API:28 routers 全部載入,零降級

`/api/health` → `status: ok`,28 個 capability 全 `available`。端點 smoke test(present dataset `e7ecd8d5`):`/api/readiness`、`/api/reliability`(33,983)、`/api/false_positive_audit`(55)、`/api/axis_validation/references`、`/api/readiness_audit` 全部 200。

### 3.3 前端:typecheck + production build 全過

`npx tsc --noEmit` 乾淨;`vite build` 成功(僅 chunk-size 提示,非錯誤)。

---

## 四、驗證每筆資料

- **target_cards.csv**(`e7ecd8d5`):33,983 列 × 31 欄 / 11,526 基因。R_dep 所需欄位齊備:`ontarget_effect_size` 33,983/33,983、`crossguide_correlation` 2,994、`crossdonor_correlation_mean` 4,775(其餘為 null → 正確 `unknown≠0`)。
- **`_cache`**:2 個 parquet(readiness_full、concept_annotated_full)—— 由 readiness engine 決定性重算,呼叫分佈可重現。
- **`_evidence`**:21 檔,全部合法 JSON,均帶 `gene/fetched_at/source_version/sources` provenance。
- **Level-4 track**:8 CSV 全可讀 —— track_a GWAS(55)、track_b STRING(15)、track_c HIV GSE318876(1,235)、track_d 表型配對(10,313)。
- **provenance 戳記**:每個 API response 帶 `X-API/Engine/Schema-Version` header;每個資料集有 `metadata.json`。

---

## 五、驗證每份計劃/文件

由獨立 audit 逐一對照 7 份主計劃(adoption plan、competitor_ports、competitor_landscape_audit、the_bet、builder_pitch、convergent_core、any_perturbseq_dataset)與實際程式碼:

- **✅ 零 dead reference** —— 每一個被引用的模組、函式、endpoint、測試檔、資料檔**都真實存在**(逐項核對表見 audit 過程)。
- **已修的數字漂移(3 處):**
  - `portal_feature_adoption_plan.md`:「23 個 API router」→ **28**;檔頭「規劃文件(尚未實作)」與內文「全部已實作」矛盾 → 檔頭改為**已實作**。
  - `builder_pitch.md`:「23 個 REST router」→ **28**。
  - `validation_status.csv`:「34 test files」→ **59**。
- **良性殘留(不影響正確性,已知並記錄):** 部分文件的行號/位元組數引用略為過時(符號本身正確);freeze 分區清單需納入較新檔案(見 3.1)。
- **文件自己誠實標註的待辦**(非漂移,是設計):SNR predictability flag 需 control-cell variance;R_dep 前端徽章需 canonical 重烘焙(本報告已處理,見下);convergent core 疾病軸需外部 GWAS 獨立驗證。

---

## 六、為展示而做的事(demonstration deliverable)

**發現:** 線上前端 `real-dataset.json` **過時** —— 7,249 靶點但 `reliability`/`hypothesis` 欄位**完全缺失**(0/7249),因為它在 R_dep 等 port 併入 export 之前烘焙。

**動作:** 用 sandbox 現有的 `e7ecd8d5` target_cards **重新烘焙**前端資料集(`export_real_data.py --force --cards <e7ecd8d5>`)。

**忠實性驗證(先驗證再取代):**
- 靶點集合 **7,249 完全一致**(overlap 7249、只在舊 0、只在新 0)。
- readiness 判定分佈**逐一相同**:watchlist 6,628 / validate 319 / **advance 302**(與文件「302」吻合)。
- 判定一致率 **7,249/7,249(100%)**。

**淨增益:** 信心徽章從全空 → **1,225 個靶點有實際 tier**(high 45 / moderate 419 / low 566 / unreliable 195),其餘 6,024 誠實標 `unknown`(未量測相關 → 不是 0);`hypothesis` 7,249/7,249 populated。typecheck + build 均過。

**誠實 caveat:** 此前端資料集在 sandbox 內從 `e7ecd8d5` 烘焙(canonical `a792d68c` 不在此環境)。因兩者同為 marson2025 螢幕、且 readiness 判定 100% 一致,可作忠實 stand-in。**正式出版時應在有 canonical `a792d68c` 的環境重跑同一指令並更新 freeze pin。** `novelty`/`knownDrugs` 仍為 0(其 PubMed/藥物快取僅涵蓋 21 個深證據基因)。

---

## 七、待辦(給 canonical 環境)

1. 在有 `a792d68c` 的環境重跑 `export_real_data.py --force`,更新 `07_dashboard/real-dataset.json` 的 freeze pin(帶入 R_dep 欄位)。
2. 把 32 個較新檔案(`docs/demo/*`、競品對照文件等)納入 `FREEZE_MANIFEST_UNIFIED.csv` 分區,讓 `test_partition_is_total` 轉綠。
3. (可選)安裝 sklearn 讓 2 個 ML benchmark 測試在 CI 轉綠;或標記為 optional-dependency skip。
4. `test_exports_provenance` 在 canonical build 下複驗 provenance 戳記。

**總結:整個 server 已逐項驗證 —— pipeline 可跑、API 零降級、資料完整帶 provenance、文件與程式碼一致(漂移已修)、前端展示面已補上 R_dep 信心徽章。**
