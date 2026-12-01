<!-- 2026-11-02: 精簡（277→250 內）：歷次改版註解收成此行；離線匯出教訓改寫為規則清單、§1b 舊數字同步、考題驗證腳本改寫為
     catalog 驅動（21 份／1065 題，2026-12-01）。原文見 backups/pipeline-script-catalog.md.bak-2026-11-02-2（更早的見 .bak-2026-09-03～-11-02）。 -->
# Pipeline 腳本目錄（原 §7 companion）

> 本檔是逐支腳本用途、輸入輸出與陷阱的唯一權威目錄。執行順序仍以
> `playbook/pipeline-reference.md` 對應小節為準；deterministic publication overlays 詳節見
> `playbook/deterministic-publication-overlays.md`。新增或改變腳本行為時更新本檔，不要把完整目錄複製回主檔。

**SSOT / 抽取**
- `build_manifest.py` — 章節定義 SSOT 生成器，唯一硬編 `GUIDES_BY_LEVEL` 之處；開 PDF 算 `page_range`（0-based）寫入 `toc_manifest.json`。
- `resource_catalog.py` — 驗證／查詢 committed `data/resource_catalog.json`；等級、考卷、route、題庫檔、預期題數、PDF、legacy asset key 的唯一共用入口。
- `extract_pdfs.py` — pdfplumber 為主、PyMuPDF fallback 的整檔抽取 → `extracted/`；guide PDF 來自 manifest，考題／參考資源 PDF 來自 resource catalog。
- `extract_pdf_pages_structured.py` — 頁面忠實抽取：每頁文字 + text/image/table bbox + 裁切 PNG → `page_extract/{key}/assets/`。
- `clean_pdf_page_text.py` — 清 header/footer/頁碼/表格標籤、標記跨頁接續、重建 per-PDF outline → `page_clean/{key}/`。
- `ocr_extract.py` — Track B 轉接層：PaddleOCR-VL 逐頁 md → `pages_cache/{key}/page_NNN.json`；
  page type 由規則＋5 筆 committed override 決定，舊 Gemini backup 僅診斷（見 §1a）。
- `merge_guide_ocr.py` — Track A 轉接層：OCR 內容合併進 `page_extract/`，首次執行會備份原檔（見 §1a）。
- `guide_publication_overlays.py` — s1c2/s1c4/s2c3 deterministic structure transform SSOT；exporter 在 staging 套用，legacy `apply_manual_guide_fixes.py` 共用同一映射。
- `build_errata.py` / `apply_errata.py` — 勘誤表 OCR → `errata_corrections.json`；套用到兩軌，冪等（見 `deterministic-publication-overlays.md`「修正 4」）。
- `apply_track_b_ocr_fixes.py` — Track B 的 78 筆 reviewed correction overlay；`--check` 以 committed canonical SHA 為必要層，完整本機 cache 存在時再做重建深比對。
- `build_codex_section_prompts.py` — 小節粒度出題 prompt。⚠️ `--heat-total` 的配額**必須對整科算完再篩章節**；`--batch-target`（預設 9）把連續區塊打包，因為每次 codex 呼叫固定開銷約 108 秒與題數無關（不打包時平均每次只出 1.6 題）；`--run-dir` 兩種寫法都吃。
- `export_guide_mindmap.py` — guideNav ＋ 考古題標註 → `guideMindmap/{subjectId}.json`（前端 `/mindmap` 章節熱度圖）。只讀 committed 產物、無 API 花費、可隨時重跑。⚠️ 各章題數**不可相加**（一題常引用多章：905 vs 實際 450 題）。
- `imggen_client.py` — **產圖一律走這裡**（`codex-imggen` HTTP 服務，`~/projects/codex-imggen`，`docker compose up -d`，`http://localhost:8090`）。`generate()` 文生圖、`edit()` 圖生圖、`require_service()` 開跑前健康檢查。⚠️ **不要再直接 `codex exec` 產圖**：那會把 session rollout 與原始 PNG 堆在 host `~/.codex/`、在 repo 根目錄亂丟 png，而且產物檔名慣例隨 codex-cli 版本變（2026-08-08 就因此讓 `generate_images.py` 靜默壞掉）。服務直接回傳圖片 bytes。
- `verify_generated_images.py` — 用 `codex exec --image` 讀回概念圖卡上的中文並逐條判定（garbled／nonword／truncated／terminology／wrong）→ `data/audit/image_text_review.json`。`--sample N`／`--all`／`--ids`／`--report`；已驗過的會跳過，`--force` 重驗。官方用詞清單從 `toc_manifest.json`（SSOT）＋ `topics.json` 組出來，不另建。
- `regenerate_flagged_images.py` — 重生 `verdict=fail` 的圖卡直到通過。⚠️ 保護：回饋跨輪累積、**所有嘗試都沒過就還原備份**（`build/image_backup/`）、`error` 不算 pass、技術失敗另計（`--infra-retries`）、失敗候選圖留在 `build/image_candidates/`；理由見 `08-topic-labeling.md` §7-6。
- `generate_images.py` — 產圖後**自動跑文字檢查**，不過就帶著問題回饋重試（`--no-verify` 可跳過，不建議）。原本的重試只處理 timeout 與抓不到 session id。⚠️ 產物路徑是 `~/.codex/generated_images/<session>/`，**檔名慣例會隨 codex-cli 版本變**（舊 `ig_*.png`、0.146 起 `exec-<uuid>.png`），腳本已改成取目錄裡最新的 PNG；若又出現「找不到產圖 PNG」先去看那個目錄。
- `export_generated_questions.py` — 把小節管線產出的題目併進 `data/{level}/questions/subject{N}_questions.json`（**2026-08-09 補上，原本完全沒有這一步**）。寫入前重驗每一批、檢查 id 與題幹唯一、**要求每批有通過的 `.verify.json`**，任一項不過整批拒寫。⚠️ 預設要求整科完整（只匯出一章會抹掉其他章），要只替換某幾章得加 `--replace-chapters`。
- `verify_batch_answers.py` — 單批答案交叉驗證，供 runner（`--verify-answers`）與 export 當閘門。結果存輸出檔旁 `<batch>.verify.json`，可續跑可稽核；**驗不到不算過**；圖片題跳過。判準看 `wrong_consensus`（不同意者都選同一個錯答才是真的錯）。金鑰 `LLMSHARE_API_KEY` 放 `.env`（gitignored）。
- `sample_card_review.py` — 確定性分層抽樣題目 `card` 欄位 → `data/audit/card_sample_review.json`；`--tally` 讀回判定算錯誤率。同 `--size`／`--seed` 重跑會拿到同一批題，才能改完驗同一批。
- `fix_card_defects.py` — 修 `card.frequency` 值域外（依所在章熱度分段給值）與解析尾端黏上的「參考書目」附件。冪等，`--dry-run` 先看。
- `assign_question_topics.py` — 詞彙表 → 官方卷／練習題概念標註（`--source exam|practice`），兩段式：別名比對零花費，比對不到的才送模型且限定從詞彙表挑；`--verify-all --verify-model <另一個模型>` 逐標籤驗收並濾掉「錯誤」。輸出每個名稱旁同時帶穩定 id，快取是 `topic-cache/v2`；**`--backfill-ids` 不呼叫模型**，只把既有標註與快取補上 id（純新增、冪等、寫入前先證明無損；概念改名後依 id 自動換新名稱）。⚠️ 快取 gitignored、是付費產物：腳本只新增不刪，寫入為原子；`--limit` 試跑務必配 `--out`。見 `pipeline-reference.md` §5b。
- `export_topic_heat.py` — 概念標註 ＋ 詞彙表 ＋ 考古題標註 → `topicHeat.json`（前端 `/mindmap` 概念軸）。只讀 committed 產物、無 API 花費、可隨時重跑、輸出確定性（跨 `PYTHONHASHSEED` 位元相同）。每列帶詞彙表的穩定 `id`（排第一），詞彙表任一概念沒有 id 就拒絕輸出。⚠️ 採計只算 `verdict=正確`；「散落章數」用 `guideChapterCount`，**不是** `chapterCount`（後者把大綱章與指引章各記一次，虛胖 32%）。細節見 `08-topic-labeling.md` §7-3。
- `export_concept_graph.py` — 概念關聯圖：把詞彙表、id 帳本（只取 `previousNames`）、兩份標註、熱度、名詞解釋、題幹併成 `conceptGraph.json`（前端 `/concepts`）。只讀 committed 產物、無 API 花費、可隨時重跑、**不寫時間戳**（重跑要 byte-identical）。概念與共現邊以穩定 id 為鍵、`name` 只作顯示；標註的 `topicId`／名稱與詞彙表不一致就拒絕建圖（先跑 `assign_question_topics.py --backfill-ids`）。⚠️ `questionCount` 的 official／practice 不可相加當熱度。見 §5b。
- `build_glossary.py` — 名詞解釋生成（詞表由 `topicHeat.json` 熱度決定，來源＝講義原文段落＋詳解片段）→ `frontend/src/generated/{primary,middle}Glossary.json`。`--dry-run` 只看選詞與來源覆蓋、不花錢；`--apply` 才寫前端；既有詞條預設保留不覆蓋（`--regenerate` 才重寫）。生成模型不可與 `verify_glossary_terms.py` 的審核名單重疊。見 §5a。
- `verify_glossary_terms.py` — 釋義閘門：三模型盲審每一條，`wrong` 票 ≥2 就 flagged。`--self-test` 拿 4 條故意寫錯的＋4 條乾淨孿生驗閘門本身（要 4/4 抓到、0 誤報）；`--term` 只重驗改過的那條。金鑰 `LLMSHARE_API_KEY`（`.env`，gitignored）。
- `export_guide_hierarchy.py` — 接成完整階層樹，並產導覽用的兩個衍生檔 → `guideHierarchy.json`、`guideNav.json`、`guideSearchIndex.json`（見 §1b）。
- `pdf_vision_extract.py` — 每頁 PNG（2x）送 Gemini Vision → `pages_cache/{key}/page_NNN.json`（{type, headings, markdown, usage}）；完成後自動生成 `page_index.json`。重跑只補 missing/failed。
- `gemini_exam_vision_extract.py` — 考題 Vision OCR 稽核 sidecar → `exam_pages_cache/`；`parse_exams_v2.py` 不消費，不能當 production 題庫來源。

**組裝 / 解析**
- `parse_guides.py` — pages_cache → canonical Track B `guide/subject{N}_guide.json`；cache 不合格即停止，legacy regex 必須明確加 `--allow-regex-fallback`，輸出帶來源標記。
- `export_guide_sections.py` — canonical Track B → committed `guide_sections/subject{N}.json`；記錄來源 SHA 與切片參數，可由現行 canonical exact rebuild。兩個 section 出題入口都會先拒絕 stale payload。
- `parse_exams_v2.py` — 依 catalog 從 extracted JSON 解析題目／答案 → 指定 `questions/*.json`；頁面圖片才套 `legacyAssetKey`。
- `build_guide_tree.py` — 從 page_clean 建驗證過的章節樹（heading 深度、sibling 連續性、頁範圍、內嵌習題檢查）→ `guide_tree/{key}/tree.json, blocks.json, warnings.json`（gitignored）。
- `build_pdf_outline.py` — 從 page_extract 建可審閱的 PDF 階層 outline（有 Vision headings 用之，否則 regex）→ `outline/{key}_outline.{json,md}`。

**審核**
- `audit_chapters.py` — Claude Haiku 逐章審 subtopics 覆蓋 → `subject{N}_audit_report.json`。
- `pdf_vision_audit.py` — 第二次 Vision pass（AUDIT_PROMPT，結構化 blocks）→ `audit_cache/`。用途是審核與增補，不是內容替換。
- `codex_audit_compare.py` — Codex CLI 比對 audit_cache 標題結構 vs guide JSON → `audit_compare/`。
- `supplement_guide_from_audit.py` — 用 audit_cache（或 pages_cache）重組 Markdown 補 fail 章節，原檔備 `*.bak`。
- `codex_review_pdf_pages.py` — Codex CLI（read-only sandbox）逐頁審 cleaned pages → `codex_page_review/{key}/`。
- `verify_data_alignment.py` — manifest vs build_manifest vs PDF 頁標 vs guide/questions 一致性檢查。
- `track_a_ocr_repairs.py` — Track A 169 筆 review/inventory registry、3 筆 publication overlay 與 3 筆 structure contract＋唯讀 publication gate；真正套用由 `export_guide_outline_data.py` 內建完成，並在 commit staged outputs 前再跑同一 gate。預期簽章在 `track_a_ocr_expected_signatures.json`。
- `verify_exam_ocr_repairs.py` — 依 catalog 鎖定 production 題庫（現為 21 份／1065 題）、人工覆蓋與來源歧義註記，並串入逐頁 direct-view gate。
- `verify_exam_visual_reviews.py` — 驗 `data/exam_visual_review/*.json` 對 catalog 全部考卷（現 21 卷／1065 題）的 PDF/question SHA、全頁與完整 qid inventory；缺卷、stale SHA、非 pass 或 unresolved issue 一律失敗。
- `reconcile_exam_vision_sidecar.py` — 唯讀建立 raw Vision sidecar 的 verified overlay；只有 catalog 全部 production 題都有 cache 且零 mismatch 才允許 promotion（`--promotion-gate`）。
- `verify_question_guide_alignment.py` — 唯讀。量題庫與講義的引文對齊：章節引用完整性、
  `guide_exercises` 逐字引文（對 page_clean，含跨頁串接）、章節正文新舊漂移。
  與 `page_extract_before_ocr_merge/` 舊版比，能區分「本輪造成的退化」與「舊版就這樣」。
  `--level` / `--json out.json`。跑一次兩級約 20–40 分鐘。
- `verify_question_answers.py` — 多模型盲答交叉驗證答案（出題產物／官方考卷／已上線題庫）→ `verification/`；cache 綁題目／來源頁與實際有序圖片 path＋SHA-256＋byte length，legacy、stale、缺圖或執行中換圖一律失效（見 §3 與 `07-question-generation.md` §4a）。
- `audit_resources.py` — **發佈前確定性審核閘門**，`build_web.py` 會先跑它，FAIL 就中止 build；例外寫 `data/audit_allowlist.json`（要附理由）。
- `review_committed_notebooks.py` — 複查 committed notebook（累積執行 + 語意）→ `data/notebook_review/`（見 §5）。
- `llm_review_guide_headings.py`、`question_dedupe.py`、`annotate_exam_code_images.py` — 輔助（先讀 docstring）。

**前端匯出（`frontend/src/generated/` 是 committed 靜態輸入）**
- `export_guide_outline_data.py` — page_clean/guide_tree → `guideOutlines.json` + `guideContent/{key}/`；staging 驗證後一起替換，失敗 rollback，partial 保留其他等級。
- `export_guide_embedded_exercises.py` — 抽 guide PDF 內嵌官方習題 → `questions/subject{N}_guide_exercises.json`（與 AI 生成題分開）；在結構化 appendix 前停止，寫檔前拒絕 bibliography bleed、ID 漂移與 card 遺失，production 契約為 179 題／179 cards。
- `export_question_generation_data.py` — Track A seed → `subject{N}_reading_guide.json`，初始化／保留 `subject{N}_questions.json`；不寫 canonical Track B。
- `export_pdf_image_gallery.py` — page_extract 裁圖 → `frontend/public/pdf-assets/{level}/` +
  `frontend/src/generated/pdfGallery.json`（`#/images` 檢視器）；partial export 會合併未指定等級。不再寫無消費者的 `public/.../gallery.json`。
- `export_resource_summary.py` — 章節/題數/覆蓋統計 + `visuals` 概念圖卡計數 → `resourceSummary.json`（首頁統計用；題目 JSON 得以 lazy load）。
- `export_exam_reference_answers.py` — 以 v2 generation-input SHA-256 provenance 對 canonical qid，驗 overlay 指紋並要求 published/production inventory 完全相等；不得改回無條件 legacy ID offset（細節見 `07-question-generation.md` §4a）。
  <!-- 2026-11-02 --> 2026-11-01 起匯出時套 `guide_block_id_migrations.py`（`data/guide_block_id_migrations.json`＋人工 `data/guide_citation_overrides.json`），未決或不存在的 block id 一律 fail closed。
  <!-- 2026-11-03: 新增 curated primary 合併 --> 匯出時再併 `data/guide_citation_primary.json`：curated primary 排 citations 第 1 位，其餘引用 why 加「補充：」降為次要（prominence 名次上限因此 2→3）；block 不存在或文字 hash 不符、題目指紋變了一律 fail closed。
- `generate_citation_primary.py` — 逐題重產「主要出處」→ `data/guide_citation_primary.json`＋內部缺口清單 `data/audit/guide_content_gaps.json`（不上前端）。`prepare`（同等級全講義 BM25，K=20，題目＋正解＋key_concepts；章末解析只能當 secondary）→ `run`（cshare 呼叫網關模型，預設 deepseek-v4.1-flash:1017，≤4 路，`--budget-usd` 以 `/key/info` spend 停損，原始輸出留在 `--work-dir`）→ `finalize`（綁 block 文字 hash，驗證不過拒寫）→ `review`（嚴格重判：只沾關鍵字／上位或相鄰概念的 primary 降為 secondary、缺的概念寫進 gap；`--pass 2` 對全保留題再判一次）→ `apply-review`。2026-11-03 實測：生成 1.77＋重判 0.58 美元，primary 為空 387/815；2026-12-01 增量補 250 題（0.59＋0.12 美元），primary 為空 520/1065。⚠️ `finalize` 會整份覆寫輸出：增量時要以獨立 work-dir 產出新題後**只追加**到既有檔，並同步 `guide_content_gaps.json` 表頭 `count`／`primaryEmpty`（測試會核對）。guideContent 重建後若匯出報 hash 不符，就重跑這三步。
- `build_guide_block_id_migrations.py` — guideContent 重編 block id 後，比對 `--old-ref` 與現行內容產生舊→新對照表（exact／normalized／fuzzy／unmapped）與待審引用候選；`--check` 驗表是否最新。無 API。人工裁決不寫這裡，寫 overrides。
- `cjk_parentheses.py` — 中文語境半形括號→全形的純函式，`export_guide_outline_data.py` 最後一道 pass 使用（規則見 `deterministic-publication-overlays.md`）。
- `export_colab_metadata.py`、`export_guide_images_data.py`、`export_guide_image_units.py`、`export_learning_articles.py`、`export_guide_exam_annotations.py` — 各自把後端產物轉前端 JSON；改了上游資料記得重跑對應那支。
  `export_guide_images_data.py` 除 `guideImages.json` 外，另輸出每章一檔 `guideImagesByChapter/{guideKey}/{nodeId}.json`（GuidePage 只載入當前章節；重跑會清掉該目錄下已不存在章節的舊檔；`test_pipeline_output_safety.py` 核對兩者一致）。
  `export_guide_exam_annotations.py`（2026-11-01）每筆標註另帶 `citationRank`／`citationBlockCount`／`supplement`／`prominence`：引用順位 ≤2、非「補充」、說明不含「未直接」、該引用涵蓋 ≤10 個 block 才是 `primary`（2026-11-01 依 60 筆人工抽樣由 ≤5 放寬）。`prominence` **只給 GuidePage 決定徽章顯示**（主要題算「考過 N 題」，次要題收進「另有 N 題相關」或灰色「相關 N 題」）；topicHeat、conceptGraph、心智圖仍採計全部標註，不得改成只數 primary。
- `export_context_maps.py` — 學習指引每章最上方的「本章脈絡」（2026-11-14 新增，41 章）。來源是人工策展、committed 的 `data/context_maps/chapters/<nodeId>.json`（格式見同目錄 `SCHEMA.md`）與 `source_notes.json`（已核 PDF 的原書疑誤註記，只加註、不改正文），輸出 `frontend/src/generated/contextMaps/`。每個知識點／關係的引用句去空白後必須逐字出現在所引 block、重點裡的數字必須在引用原文、concept 須在詞彙表且一章只掛一個節點、文案不得透露生成方式，任一不符 exit 1 不寫檔；`--check` 另比對產物（`test_context_maps.py`，在 run_all 的 test_track_a_ocr_repairs 項內）。題數讀 `conceptGraph.json`，所以排在 `export_concept_graph.py` 之後；guideContent 重建、block 重編號後一定要重跑，失敗訊息會指出哪一章哪個引用對不上（照 block id 遷移表改來源 JSON）。初級章節「公告試題常考、正文找不到」的概念只連到中級脈絡圖上掛同一 concept 的知識點；**不要加詞面比對備援**（初級考的「任務分解」是代理式 AI，中級正文同名段落是專案時程）。
- `audit_guide_vision_coverage.py` — 用 Apple Vision（獨立於 PaddleOCR-VL）逐頁 OCR 學習指引 PDF，與已發佈 `guideContent` 比對文字覆蓋度（2026-11-14 新增）。`ocr` 子命令需 macOS＋pyobjc-framework-vision＋pypdfium2（用 `~/projects/ocr-lab/.venv/bin/python`，`--shard i/n` 可平行，706 頁約 1 分鐘）；`compare [--check]` 純標準庫，輸出每份指引加權召回、無發佈內容頁、低召回頁與缺漏候選行，快取／報告在 gitignored 的 `logs/guide_vision_ocr/`。只驗「PDF 的字有沒有進發佈內容」，不驗反向多字與公式／表格語意；公式、圖內標籤、章節頁眉會讓召回落在約 94–98%，`candidateLines` 要人工看。換版 PDF 或重建 guideContent 後可重跑。2026-11-14 基準：5 份皆無缺頁、無真遺漏（中級科目1 p127 PDPA 為官方勘誤改寫）。
- ~~`render_guide_page_images.py`~~ — **已退場（2026-08-29），不要重跑**。產物 `public/guide-pages/` 前端從未引用、已從版控刪除；
  前端讀的是 `guideContent` 與 `pdfGallery`，都指向 `pdf-assets/`。

**實務學習 MVP**
- `validate_learning_content.py --all --check` — 檢查 `content/learning/` 的契約、來源引用與審查缺口；不寫入產物。
- `build_learning_content.py --preview` — 建立獨立本機候選與 preview 指標；`--check`／`--dry-run` 不寫入。
  正式模式才可更新 current 指標，且須通過發布閘門。預覽資產留在候選目錄，不寫入 `frontend/public/`。
- `build_learning_assessment.py --preview` — 組成已審診斷題、固定組卷與有限範圍官方選讀；通用建置會自動串接此流程與 Lab 資產，不依賴暫存 run。
- `generate_learning_lab.py` — 建立首個 Lab 的合成資料與 notebook 資產；`--check` 檢查重建差異。
- `verify_learning_labs.py --lab lab-imbalanced-classification --profile cpu` — 執行 Lab 驗證；`--check` 不寫入執行證據。
  Notebook 工具需 `uv run --group learning-lab`；本機執行紀錄不代表已完成真人 Colab 走查。
- `curate_learning_questions.py --check` — 預檢已獨立審查的診斷題策展；移除 `--check` 才追加題庫。
  此流程保留原題與 cards，審查輸入放 `content/learning/evidence/assessment/`；不將暫存 run 目錄當唯一來源。
  本輪範圍與驗收進度見 [`specifications/learning-platform/progress.md`](../specifications/learning-platform/progress.md)。
- `migrate_topic_ids.py --dry-run --report <path>` — 唯讀盤點 topic 詞彙表：canonical／alias、既有引用、
  consumer 與候選 id 規則的碰撞。只支援 `--dry-run`（沒帶會 exit 2），不寫 `data/topics/topics.json`，
  連跑兩次 byte-identical。id 規則提案與遷移順序見
  [`specifications/learning-platform/topic-id-migration.md`](../specifications/learning-platform/topic-id-migration.md)。

**生成（花錢/花時間）**
- `generate_questions.py` — Claude API 出題（`--subject N`）或補 card 欄位（`--enrich`）。`--dry-run` 先看 prompt。
- `multi_ai_pipeline.py` — 三 CLI（gemini/codex/claude）subprocess pipeline，含答題驗證與 flagged。
- `generate_colab_notebooks.py` — 三階段 Colab notebook pipeline（見 §5）。
- `generate_images.py` — Codex 圖像 API 逐 unit 生成資訊圖 → WebP → `frontend/public/images/`。
- `run_codex_exam_reference_answers.py` — reference-answer producer；輸出保存題目、情境、圖片與來源頁 v2 provenance，targeted rerun 先擋重編號 carrier 覆寫；canonical qid 契約見 §4／`07-question-generation.md` §4a。
- `build_codex_*_prompts.py` / `run_codex_*_generation.py` / `merge_codex_mock_exam_outputs.py` / `validate_codex_*_output.py` / `export_codex_mock_exam_questions.py` — Codex 批次出題家族：build prompts → run → validate → merge → export。

**離線匯出（`exports/` 是產物，gitignored，隨時可重建）**
- `export_notebooklm_pack.py` — 講義正文＋官方試題與參考詳解＋章節練習＋學習指引練習＋名詞解釋＋考點分布
  → `exports/notebooklm/{level}/*.md`（每級 10 檔）。`--level 初級|中級|all`（預設 all）。
- `export_guide_epub.py` — 只出 5 份學習指引正文 → `exports/epub/*.epub`（EPUB 3，內嵌 17 張原書插圖）。

  兩支共用 `render_table`／`block_items` 與勘誤函式，**改一邊要驗另一邊**。最容易踩的事（2026-09-03～09-06 教訓）：
  1. **一律從 `blocks[]` 重建，不要用 `.content`**：`.content` 的標題被降級成裸編號（原 PDF 那層是圖片）。
  2. **但勘誤只套在 `.content`**，所以兩支自己再跑一次 `errata_corrections.json` 的空白容錯替換並把套用筆數寫進
     輸出；報不出筆數就不要寫「已套用官方勘誤」。判定內文是勘誤前或後**不能用整段字串相似度**（詞級小修兩邊都
     命中，曾把 5 筆誤報成 10 筆），用 `difflib` 只比相異片段（各加約 6 字前後文）。
  3. **只取 leaf 節點**（`nodesById[id].children` 為空），否則 `pdf-cN` 父節點會把整章再重複一次；父節點獨有的
     章導言另用 `parent_only_blocks()` 撈回來。
  4. **表格不要盲目拿 `rows[0]` 當表頭**（曾 34 張中 14 張被捏造表頭並吃掉第一筆資料）：`looks_like_header()`／
     `merge_split_header()` 判「幾乎全空／圖說當表頭／重複欄名／被切成兩列」，無表頭就不輸出 `<thead>`；補的佔位列
     **留空**，不要填「欄1/欄2」。切欄用 `(?<!\\)\|` 且**先切欄再還原跳脫**。
  5. **EPUB 標題用 `depth`，不要用 `level`**（`level` 是 Markdown 版專用，沿用會讓全書 h2 直接跳 h4）。
  6. **刻意排除的內容要在產物裡交代**（章末練習題、勘誤三分類等寫進書前說明），不然讀者以為拿到完整講義。
  7. **序與職能基準不在章節樹裡**：從 Track B `pages_cache` 補一章並標明來源，**不要動 `build_manifest.py` 的章節 SSOT**。
  8. **公式轉 MathML，不要丟 LaTeX 原始碼**：一個 `class="tex"` 區塊常含多條公式夾說明文字，要逐條轉；KaTeX 的
     `\min`／`\max` 會帶不可見 U+2061，放進 `<msub>` 違反 arity（RSC-005）要移除；manifest 標 `properties="mathml"`。
  9. **合規 ≠ 專業**：一律跑 `epubcheck`，另查驗證器不報的封面、無障礙 metadata、`page-list`、`landmarks`。
     `pagebreak` 錨點 id 用頁碼會撞號（逐檔去重加序號）；`pageBreakSource` 不在保留詞彙表（OPF-027）；landmarks 不能
     指向不在 spine 的 `nav.xhtml`（RSC-011）；`dcterms:modified` 支援 `SOURCE_DATE_EPOCH` 保持位元可重現。
  10. **`guideImages.json` 是 AI 產的「概念圖卡」，不是原書插圖**（欄位名看起來像原書圖，第一版因此寫出 637 行錯誤
      頁碼指引）。原書插圖只認 `blocks[].type == "source_image"`（全 5 本共 17 張，在 `frontend/public/pdf-assets/`）。

**Build / 發佈**：`build_web.py` 先 audit 再 Vite build → `docs/`；`publish_assets.py` 可選上傳 R2（預設 copy，`--prune` 才刪除）；`verify_r2_assets.py` 全量 HEAD，正式切換不可用 `--sample`。

---

## §1b 學習指引完整階層樹

```bash
python3 scripts/export_guide_hierarchy.py                    # → guideHierarchy.json + guideNav.json + guideSearchIndex.json
python3 scripts/export_guide_hierarchy.py --print-tree s1    # 印出來目視檢查（s1/s2/mid-s1/mid-s2/mid-s3）
```

階層原本斷成兩段：`guideOutlines.json` 只到「節」（64 節點），節以下的標題散在各章的
`blocks[]` 與 `headings[]`，沒有父子關係。本腳本接成一棵樹（**1,208 節點**：23 章 +
41 節 + 1,144 標題，最深 6 層；2026-11-02 `stats`），並用 `guide_ocr` 補回 Track A 漏抓的 `N.` 層（72 個）。
只讀既有產物、可隨時重跑；跑在 `export_guide_outline_data.py` 之後。

三個實作重點（改動前先讀，都是踩過的坑）：
- **章不能與其下的節重複收標題**。章的 `pageRange` 涵蓋所有節、content 也是節的聯集，
  有子節點的章只保留「子節點頁範圍沒涵蓋到」的標題。
- **`blocks` 與 `headings[]` 互補，缺一不可**。初級 s1c1 的 blocks 只到 A. 層（缺 a. 層），
  中級 mid-s2c8 的 `headings[]` 整個是空的。以項目多的那邊當主幹，另一邊補頁碼。
  <!-- 2026-11-03 round 4 -->**2026-11-03 起 `headings[]` 由 heading blocks 推導**（`headings_from_blocks`），
  `content` 的標題行也由 `reconcile_markdown_headings` 對齊成 blocks 的標題／層級（對不到的 Markdown
  標題降為正文、「N.」碎行刪除、找不到落點即 fail closed）。兩邊已相同，主幹自然是 blocks；
  原本只存在 Markdown 的 213 個標題節點 anchor 都不在 blocks（點了不會捲動），已隨之移除。
- **補回的標題不能只按頁碼插入**。同一頁常有多個標題，只看頁碼會把「3. 資料處理與分析」
  插到同頁但實際在它前面的「E. 專家系統」之前，讓 E. 變成它的子項。同頁內要用
  guide_ocr 該頁的標題順序決定先後。

節以下的節點是既有章節頁的錨點（`href = {route}#{anchor}`），**前端路由完全不用動**。

同一支腳本另外產兩個**衍生檔**，目的是不讓全站為了兩層結構背上整棵樹：

| 檔案 | 內容 | 大小 | 誰在用 |
|---|---|---|---|
| `guideHierarchy.json` | 全部 1,208 節點 | 449 KB | GuidePage 的「本節階層」（靜態 import，進 GuidePage chunk） |
| `guideNav.json` | 只有章/節 64 節點 | 13 KB | 側欄章節樹、GuidePage 麵包屑（靜態 import，進首頁 chunk） |
| `guideSearchIndex.json` | 全部節點，欄位縮寫 | 201 KB | 搜尋對話框、`/outline`（**動態 import**，開啟時才載） |

⚠️ **`a`（anchor）只在該 anchor 真的存在於章節頁的 `blocks[]` 時才輸出**。
階層樹的標題有兩個來源，從 `headings[]` 來的那批只有標題文字、anchor 是 slug 推出來的，
頁面上沒有對應 DOM——帶著 `#anchor` 連過去只會停在頁頂（實測佔全部標題約兩成）。
這類節點標 `x:1`，消費端要退回連到章節頁本身或顯示為不可跳轉。
2026-08-07 量測時 1,143 個標題裡可跳轉 849、不可跳轉 294（含 OCR 補回的 72 個）。

前端吃 `#anchor` 的是 GuidePage 的 `location.hash` effect。**HashRouter 下網址形如
`#/guide/s1/s1c1#anchor`**（react-router 把第二個 `#` 之後當 `location.hash`）；內容非同步
載入，要等 `content` 到位才捲得到，所以 effect 依賴 `[location.hash, content]`。

⚠️ **捲一次不夠**。KaTeX 與圖片載入後才撐開高度，早算的位置會失準——實測目標被推到
畫面外一萬多 px，重試到 2.5 秒仍差 3,463 px。現行做法：每 250 ms 檢查 `scrollHeight`，
變動就重捲，連續 4 次不變或超過 12 秒才停，使用者一動就停手。不要退回單次捲動。

`a`（anchor）採三段式定位（數字同為 2026-08-07 量測）：自身可跳（849）→ 退到最近有區塊的上層標題並標 `x:1`
（202，前端顯示「概略位置」）→ 都沒有就連章節頁（92）。**最深的 `a.`/`b.` 層幾乎都是
第二類**，而那正是搜尋最常命中的一層——早期版本把這些做成不可點，搜「梯度下降」
兩筆結果全是死的。

---

## §5a 名詞解釋（glossary）pipeline

```bash
# 選詞＋抓來源，不打 API：看每個詞條有多少講義原文／詳解可用
python3 scripts/build_glossary.py --level 初級 --dry-run
# 生成（預設 --min-count 3：只收在官方考卷出現 ≥3 題的概念）
python3 scripts/build_glossary.py --level 初級 [--min-count 3] [--limit N] [--model glm-5.2]
# → data/{level}/pipeline/glossary/generated.json（gitignored）
python3 scripts/build_glossary.py --level 初級 --apply
# → frontend/src/generated/{primary,middle}Glossary.json（committed）

# 閘門：三模型盲審每一條釋義（必跑）
python3 scripts/verify_glossary_terms.py --glossary frontend/src/generated/primaryGlossary.json \
    --out-dir data/audit/glossary_review/初級 \
    --verifiers llm:deepseek-v4-pro,llm:kimi-k2.7-code,llm:qwen3.5:397b
python3 scripts/verify_glossary_terms.py --term 資料標準化 ...   # 修完只重驗那一條
python3 scripts/verify_glossary_terms.py --self-test              # 閘門自身的自測，見下
```

規則：

- **選詞不靠人腦**：詞表由 `topicHeat.json` 的 `count` 決定，等於「這個概念實際被考幾題」。
  科目歸屬取該概念在此等級各科的題數最大者；科目 id／名稱一律讀 `toc_manifest.json`（不變量 1）。
- **取材以講義原文為主、詳解為輔**：只把「有提到這個概念的段落」餵進 prompt，不是整章。
  比對詞用 `topics.json` 的 aliases——只比對正式名稱時，初級有 45／108 個詞完全抓不到講義段落，
  加上別名後降到 30。抓不到的詞退回用詳解，`sources` 欄位記得住是哪一種。
- **prompt 不可寫成「只根據片段」**：這樣會把某一題的情境當成定義（實測：代理式AI 被定義成
  「在解決方案圖譜的候選路徑中探索」）。正確寫法是「片段決定用詞與著重點，釋義必須是通行定義」。
- **生成模型不可出現在審核名單**：生成用 `glm-5.2`，審核名單就換成 deepseek／kimi／qwen。
- **改完詞條要重驗**：`--term` 只重跑那一條，不必重掃整份。

閘門自測（上線前必做，`--self-test`）：腳本內建 4 條故意寫錯的釋義（精確率↔召回率、
中位數寫成平均數、過擬合寫成欠擬合、監督式寫成非監督）＋4 條原樣孿生對照，
要求 4/4 抓到且 0 誤報才算閘門可用。

> 2026-08-09 教訓：第一次自測是 0/4，我差點寫成「模型判不出概念互換」。真因是
> `results` dict 用 `(subject, index)` 當 key，汙染版與乾淨孿生同 key，後寫的把前面蓋掉。
> **模型答錯之前，先確認自己的迴圈沒把答案丟掉。**

`audit_resources.py` 的 glossary 檢查涵蓋兩份檔案：空釋義／釋義長度 20–200 字外 → FAIL，
沒有案例說明／同科目內重複 → WARN。**內容對不對不在 audit 判**，那是 verify 腳本的事。
