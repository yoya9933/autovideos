<div align="center">

# 🎬 VideoTurn｜AI 自動化短影音流程

**將新聞 RSS 轉為繁體中文旁白、字幕與 9:16 直式短影音的端對端自動化流水線**

[![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![MoviePy](https://img.shields.io/badge/MoviePy-2.1.2-FF6F00)](https://zulko.github.io/moviepy/)
[![FFmpeg](https://img.shields.io/badge/FFmpeg-Portable-007808?logo=ffmpeg&logoColor=white)](https://ffmpeg.org/)
[![Platform](https://img.shields.io/badge/Platform-Windows_Scheduler-0078D6?logo=windows&logoColor=white)](#windows-排程)
[![Shorts](https://img.shields.io/badge/Output-YouTube_Shorts_%7C_Reels-FF0000?logo=youtube&logoColor=white)](#自動發布流程)

</div>

---

## ✨ 專案簡介與核心亮點

**VideoTurn** 是一套以 Windows 可攜環境與 [MoneyPrinterTurbo](MoneyPrinterTurbo-Portable-Windows-1.2.6/MoneyPrinterTurbo/) 為核心的 AI 短影音自動化系統。系統會定時抓取多源新聞 RSS，依主題編輯規則進行去重與選題，由 LLM 生成繁體中文旁白腳本，搭配 Edge TTS / Azure 配音、背景音樂與素材剪輯產出 9:16 直式影片，並支援排程發布至 **YouTube Shorts**、**Instagram Reels** 與 **Facebook Reels**，最後彙整每日執行報告。

| 面向 | 特色說明 |
| :--- | :--- |
| 📰 **四條內容線並行** | 內建 `tech`、`consumer_money`、`cybersecurity`、`science_future` 四大主題設定，目標每線每日 6 支、共 24 支短影音 |
| 🧠 **智慧選題與去重** | 跨 RSS 源輪流取樣，結合 `seen.json` 跨主題去重、排除字詞過濾、LLM 編輯評分與本機關鍵字備援機制 |
| 🎥 **全自動 9:16 成片** | 整合 LLM 腳本生成、TTS 中文配音、字幕生成、Pexels / Pixabay / 本機素材剪輯與主題式 BGM 挑選 |
| 📤 **多平台發布與斷點續傳** | 支援 YouTube Shorts（含縮圖上傳）、Instagram Reels、Facebook Reels，並透過 `pending_upload.json` 支援失敗重傳 |
| 📊 **日報與監控通知** | 自動記錄每次 job 與發布狀態 JSON，支援 Email / Telegram 通知與 `daily_job_report.py` 每日彙整報告 |
| 🔌 **Web / API 模式** | 內建 FastAPI 介面（預設 `http://127.0.0.1:8080/docs`），提供影片、音訊、字幕、任務查詢與素材管理 API |

---

## 🏗️ 系統架構

```text
RSS 新聞源（四條內容線：tech / consumer_money / cybersecurity / science_future）
  → 跨源取樣、關鍵字篩選與 seen.json 去重
  → LLM 選題與繁體中文旁白腳本生成（含本機關鍵字評分退回）
  → TTS 配音 + 字幕 + 主題 BGM + 素材剪輯（MoneyPrinterTurbo / MoviePy / FFmpeg）
  → 9:16 直式 Shorts 成片
  → 排程發布（YouTube Shorts / Instagram Reels / Facebook Reels）+ 每日報告與通知
```

### 範例產出

每支影片包含：新聞標題切入的繁體中文旁白腳本、TTS 中文配音、直式字幕與背景素材剪輯；發布後會在每日報告中彙整影片連結、主題分布與執行狀態。

---

## 🚀 快速開始

### 1. 準備本機設定

首次執行時，若 `MoneyPrinterTurbo-Portable-Windows-1.2.6/MoneyPrinterTurbo/config.toml` 不存在，`app/config/config.py` 會自動從 `config.example.toml` 複製建立。請依需求填入 LLM API key、素材 API key、YouTube OAuth 或通知設定（`config.toml` 與 `.env` 已排除於 Git 之外）。

### 2. 執行試跑（Dry Run）

使用外層批次檔會自動設定可攜 FFmpeg 與 ImageMagick 路徑，並以可攜 Python 執行 `auto_publish_youtube.py`：

```powershell
# 預設內容線試跑（僅抓 RSS、挑題、建 prompt，不產片也不上傳）
.\run_daily_auto_publish.bat --dry-run

# 指定內容線試跑
.\run_daily_auto_publish.bat --dry-run --topic-profile consumer_money
.\run_daily_auto_publish.bat --topic-profile cybersecurity
.\run_daily_auto_publish.bat --topic-profile science_future

# 產出成片但不上傳（供人工審閱）
.\run_daily_auto_publish.bat --no-upload

# 覆蓋 YouTube 隱私狀態或指定發布平台
.\run_daily_auto_publish.bat --privacy unlisted
.\run_daily_auto_publish.bat --publish-platforms youtube,facebook_reels
```

批次檔輸出會寫入 `storage/auto_publish/logs/bat_YYYYMMDD.log`。

### 3. 直接執行 Python 或啟動 Web/API 模式

```powershell
# 直接呼叫 auto_publish_youtube.py
cd .\MoneyPrinterTurbo-Portable-Windows-1.2.6\MoneyPrinterTurbo
..\lib\python\python.exe auto_publish_youtube.py --dry-run

# 啟動 FastAPI 服務（預設 Swagger 文件位於 http://127.0.0.1:8080/docs）
..\lib\python\python.exe main.py
```

`auto_publish_youtube.py` 常用參數：

- `--dry-run`：抓 RSS、挑題、建立 prompt 後停止，產出狀態紀錄供檢查。
- `--topic-profile tech|consumer_money|cybersecurity|science_future`：指定內容線；省略時讀取 `daily_default_topic_profile`（預設 `tech`）。
- `--no-upload`：產生影片，但略過所有平台發布。
- `--privacy private|unlisted|public`：覆蓋 YouTube 隱私狀態。
- `--publish-platforms` / `--platforms`：指定 `youtube`、`instagram_reels`、`facebook_reels`（亦接受 `yt`、`ig`、`fb` 別名）。

`main.py` 啟動 FastAPI 後，主要 API 路由位於 `app/controllers/v1/video.py` 與 `app/controllers/v1/llm.py`，涵蓋影片、音訊、字幕、任務查詢、BGM、素材上傳與下載。

---

## 📁 專案目錄結構

```text
autovideos/
├─ README.md
├─ run_daily_auto_publish.bat        # 每日自動發布主入口（載入可攜環境並寫入 log）
├─ install_scheduler.bat             # 建立／更新 Windows 工作排程
├─ update_and_run.bat                # 更新並執行流程
├─ task_tech_4h.xml                  # Windows 排程範本：tech（每 4 小時）
├─ task_consumer_4h.xml              # Windows 排程範本：consumer_money（每 4 小時）
├─ task_cybersecurity_4h.xml         # Windows 排程範本：cybersecurity（每 4 小時）
├─ task_science_future_4h.xml        # Windows 排程範本：science_future（每 4 小時）
├─ scripts/                          # 輔助腳本
├─ PROJECT_MEMORY/                   # 專案維護記憶與紀錄
└─ MoneyPrinterTurbo-Portable-Windows-1.2.6/
   ├─ lib/python/python.exe          # 本機可攜 Python 3.11（不入版控）
   ├─ lib/ffmpeg/...                 # 本機可攜 FFmpeg（不入版控）
   ├─ lib/imagemagic/...             # 本機可攜 ImageMagick（不入版控）
   └─ MoneyPrinterTurbo/
      ├─ auto_publish_youtube.py     # 自動選題、產片與多平台發布主程式
      ├─ daily_job_report.py         # 每日彙整報告與 Gmail 寄送
      ├─ get_youtube_refresh_token.py# YouTube OAuth refresh token 取得工具
      ├─ main.py                     # FastAPI 入口
      ├─ config.example.toml         # 設定檔範例
      ├─ pyproject.toml / requirements.txt
      ├─ app/                        # 核心服務與 API 控制器
      ├─ test/                       # 單元測試（含 test/services/）
      ├─ resource/                   # 字體、BGM 等靜態資源
      └─ storage/                    # 本機執行產物（不入版控）
```

> [!NOTE]
> **執行路徑與本機資料邊界**：應用程式根目錄位於 `MoneyPrinterTurbo-Portable-Windows-1.2.6/MoneyPrinterTurbo`。`config.toml`、`.env`、OAuth token、`client_secret*.json`、`storage/`、`resource/songs/`、`lib/` 與生成的影音檔案均保留在本機，不納入 Git 版控。

---

## ⚙️ 自動發布流程

`auto_publish_youtube.py` 的完整執行步驟：

1. 讀取 `config.toml`；若檔案缺少，`app/config/config.py` 會從 `config.example.toml` 複製一份。
2. 解析發布平台：預設讀 `daily_publish_platforms`，空值時退回 `youtube`。
3. 檢查 `storage/auto_publish/pending_upload.json`；若上一輪已產生影片但上傳失敗，優先沿用既有影片嘗試重傳。
4. 依 `--topic-profile` 或 `daily_default_topic_profile` 載入對應內容線的 feeds、偏好字詞、排除字詞與編輯規則；若無 profile 設定，`tech` 相容使用舊的 `daily_rss_*` 設定。
5. 以 `daily_rss_state_file`（`seen.json`）記錄已處理條目，避免跨內容線重複發布同一事件。
6. 跨各 feed 輪流取樣，過濾低資訊量、profile 排除字詞與重複事件，收集指定數量的候選題材。
7. 由 LLM 依 profile 編輯規則挑選最適合 Shorts 的題材；LLM 失敗時以 profile 關鍵字加權的本機評分退回。
8. 嘗試抓取全文，全文較短時使用 RSS 摘要；來源資訊過少時跳過該題材。
9. 產生長標題、短標題、旁白 prompt、素材搜尋詞與發布描述。
10. `--dry-run` 於此停止並寫入 job / publish state。
11. 呼叫 `app/services/task.py` 執行影片任務：腳本、素材詞、TTS、字幕、素材下載或本機素材，合成直式成片。
12. `--no-upload` 保留影片與狀態紀錄，略過發布步驟。
13. 發布前寫入 `pending_upload.json`，確保上傳失敗時下一輪可恢復。
14. 依序呼叫各平台 publisher；YouTube 上傳成功後會同步產生並上傳縮圖。
15. 寫入 job JSON、publish status JSON，並透過 Email / Telegram 發送成功、失敗或警告通知。

---

## 🔧 設定重點

主要設定檔為 `MoneyPrinterTurbo/config.toml`（完整欄位與 feeds 清單請參閱 `config.example.toml`）：

```toml
[app]
llm_provider = "openai"
daily_default_topic_profile = "tech"
daily_rss_feeds = [
  "https://trends.google.com/trending/rss?geo=TW",
  "https://news.google.com/rss/headlines/section/topic/TECHNOLOGY?hl=zh-TW&gl=TW&ceid=TW:zh-Hant",
  "https://technews.tw/feed/",
  "https://pansci.asia/feed/",
  "https://www.ithome.com.tw/rss"
]
daily_candidate_count = 12
daily_video_source = "auto"
daily_material_term_count = 5
daily_voice_names = ["zh-TW-HsiaoChenNeural-Female", "zh-TW-HsiaoYuNeural-Female", "zh-CN-XiaoyiNeural-Female"]
daily_voice_rate = 1.15
daily_voice_rates = { "zh-TW-HsiaoYuNeural-Female" = 1.40 }
daily_bgm_type = "random"
daily_bgm_volume = 0.15
daily_publish_platforms = ["youtube"]
daily_publish_hashtags = ["shorts"]

youtube_upload_enabled = false
youtube_upload_privacy_status = "public"
youtube_upload_category_id = "22"
youtube_upload_tags = ["shorts"]

[app.daily_topic_profiles.tech]
candidate_count = 24
focus_keywords = ["AI", "人工智慧", "半導體", "晶片", "資安"]
focus_keyword_bonus = 8
excluded_keywords = []
editorial_brief = "優先選擇具有明確衝突、數字或一般人影響的科技題。"

[app.daily_topic_profiles.consumer_money]
candidate_count = 24
focus_keywords = ["漲價", "訂閱", "手續費", "退款", "物價", "信用卡", "詐騙", "會員", "定價"]
focus_keyword_bonus = 4
excluded_keywords = ["目標價", "基金申購", "信用卡推薦", "開戶禮", "限時優惠"]
editorial_brief = "先說明一般人會多付、少拿或承擔什麼風險；聚焦消費成本與風險說明。"

[app.daily_topic_profiles.cybersecurity]
candidate_count = 24
focus_keywords = ["資安", "駭客", "漏洞", "勒索軟體", "資料外洩", "個資", "釣魚", "詐騙", "惡意程式"]
editorial_brief = "先說明帳號、金錢、個資或裝置風險；聚焦防護做法與應對步驟。"

[app.daily_topic_profiles.science_future]
candidate_count = 24
focus_keywords = ["太空", "能源", "機器人", "新材料", "量子", "科學突破"]
editorial_brief = "先說明突破改變了什麼，並交代證據強度與發展階段。"
```

重點行為補充：

- **素材來源**：`daily_video_source = "auto"` 優先使用 Pexels，其次 Pixabay；皆缺少 API key 時自動退回 `storage/local_videos` 或測試資源。
- **主題 BGM**：`daily_bgm_type = "topic"` 會依題材選取 `resource/songs/ai_tools`、`resource/songs/semiconductor_stock`、`resource/songs/security_fraud` 底下的 MP3；缺少時退回隨機 BGM。
- **YouTube OAuth**：可使用 `get_youtube_refresh_token.py` 取得 refresh token；`--write-config` 僅更新 client id、client secret 與 refresh token，保留既有 `youtube_upload_privacy_status`。
- **Reels 發布**：Instagram Reels 透過 Graph API 讀取公開可存取影片 URL；Facebook Reels 支援本機檔案上傳與 CDN URL template。
- **品質控管**：可搭配 `--no-upload` 與 `daily_quality_gate_*` 門檻設定，在發布前進行人工審閱。
- **通知覆蓋**：Email 與 Telegram 通知皆支援由設定檔或環境變數覆蓋。

---

## 📦 執行產物與每日報告

每日流程產物寫入 `MoneyPrinterTurbo/storage/auto_publish/`：

```text
MoneyPrinterTurbo/storage/auto_publish/
├─ seen.json                # 已處理的 RSS entry id（自動管理保留期）
├─ pending_upload.json      # 上傳失敗後的恢復資料，下一輪優先重傳
├─ jobs/                    # 每次執行的題材、標題、影片路徑、狀態與來源稽核欄位
├─ publish_status/          # 各平台發布結果、遠端 ID、錯誤與原始回應摘要
├─ reports/                 # daily_job_report.py --save 產生的文字日報
└─ logs/                    # daily_YYYY-MM-DD.log（保留 30 天）與 bat_YYYYMMDD.log
```

### 產生與寄送每日報告

```powershell
cd .\MoneyPrinterTurbo-Portable-Windows-1.2.6\MoneyPrinterTurbo
..\lib\python\python.exe daily_job_report.py --date 2026-06-21 --save
..\lib\python\python.exe daily_job_report.py --date 2026-06-21 --send-email
..\lib\python\python.exe daily_job_report.py --send-email --send-email-on-complete --expected-jobs 24
```

報告會從 `jobs/` 與 `publish_status/` 彙整總 job 數、成功／失敗數、成功公開上傳的 YouTube video ID、失敗階段與錯誤摘要、疑似錯誤標題、四個主題實際發布數量（檢核是否各達 6 支），以及來源與素材搜尋詞統計。外層排程於台北當日累積至第 24 個 job 時自動寄出 Gmail 日報，並以寄送標記防止重複寄信。

---

## ⏰ Windows 排程

```powershell
# 僅刷新 XML 中的路徑與時間（不需管理員權限）
.\install_scheduler.bat --xml-only

# 正式建立排程（需系統管理員權限）
.\install_scheduler.bat
```

| 工作名稱 | 排程時間 | Topic Profile |
| :--- | :---: | :--- |
| `VideoTurn\AutoPublish_Tech_4h` | 00:00 起每 4 小時 | `tech` |
| `VideoTurn\AutoPublish_Consumer_4h` | 01:00 起每 4 小時 | `consumer_money` |
| `VideoTurn\AutoPublish_Cybersecurity_4h` | 02:00 起每 4 小時 | `cybersecurity` |
| `VideoTurn\AutoPublish_ScienceFuture_4h` | 03:00 起每 4 小時 | `science_future` |

各內容線獨立運作，維持四類各 6 支（共 24 支／日）；若某時段缺少合格候選則跳過，補跑時可指定相同 `--topic-profile`。安裝排程時亦會嘗試停用舊版 `VideoTurn\AutoPublish_Morning`、`VideoTurn\AutoPublish_Afternoon` 與 `\MoneyPrinterTurbo Daily Auto Publish`。

---

## 🧪 測試與維護注意事項

測試位於 `MoneyPrinterTurbo/test/` 與 `MoneyPrinterTurbo/test/services/`，涵蓋 RSS 挑題、LLM provider 設定、素材下載、BGM 路徑安全、任務流程、通知、Facebook Reels 與每日報告。

```powershell
cd .\MoneyPrinterTurbo-Portable-Windows-1.2.6\MoneyPrinterTurbo
$env:PYTHONIOENCODING = "utf-8"

# 使用 unittest
..\lib\python\python.exe -m unittest discover -s test

# 或使用 pytest
..\lib\python\python.exe -m pytest test
```

提交前檢查：

```powershell
git status --short
git diff --check
```

### 維護注意事項

- 提交範圍排除 `config.toml`、`.env`、OAuth client secret、refresh token、生成影片、log、`storage/` 與可攜 `lib/`。
- 修改發布平台時，同步檢查 `platform_publish.py`、對應 publisher、`auto_publish_youtube.py` 與 `test/services/`。
- 修改 RSS 題材挑選時，優先檢視 `rss_ingest.py` 與 `test/services/test_rss_ingest.py`。
- 修改 YouTube 上傳或 OAuth 時，先確認 `pending_upload.json` 是否存在；已有成片時優先修復上傳並沿用既有影片。
- 修改排程腳本時，先執行 `install_scheduler.bat --xml-only` 驗證 XML 更新欄位。
- PowerShell 顯示中文亂碼多屬終端顯示編碼問題，內容驗證請以 UTF-8 讀取或 Python / TOML parser 為準。
