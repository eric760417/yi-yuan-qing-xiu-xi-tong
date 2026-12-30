# 醫院請修系統（公版）

靜態 PWA 公版：快速/掃碼/緊急報修、工單派工與驗收、預防保養、備品庫存、報表、多人帳號五級權限。
起始空白、不含任何個人資料、API Key 與公開同步專案。資料存使用者自己的瀏覽器（localStorage），可設定三雲即時同步跨裝置（見下），請定期匯出 JSON 備份。
進階 AI 功能由每位使用者填自己的 API Key，費用自付；本 repo 不含任何 API Key。

- 線上使用：https://eric760417.github.io/yi-yuan-qing-xiu-xi-tong/
- Android APK v1.0.3：https://github.com/eric760417/yi-yuan-qing-xiu-xi-tong/releases/download/v1.0.3/yi-yuan-qing-xiu-xi-tong.apk （未簽章 debug 版，安裝需允許未知來源）

## v1.3.0 三雲即時同步・即時推播・AI 估價（2026-12-30，APK v1.0.3）

- **即時同步三選一**：Supabase（自填 Project URL＋anon key，建表 SQL 含 grant 在頁內，表 `qingxiu_state` 單列 id=main，勿填 service_role）／Firebase Firestore（自填 Project ID＋Web API Key，文件 `qingxiu_state/main`，規則範本在頁內，單文件上限 1 MiB）／Appwrite（自填 Endpoint／Project／Database／Collection ID，文件 main 的 data／updated_at 字串屬性，API Key 選填且建議不填）。**不內建公開預設專案**，由使用單位填自己的雲端專案；整份資料（含帳號雜湊、工單、照片）以同步密碼（至少 8 字元）AES-GCM 加密後才上傳，雲端只存密文，忘記同步密碼無法解密。設定一次並啟用後開啟自動下載、變更自動上傳、每 10 秒輪詢、回前景／恢復連線立即更新，衝突以最新時間為準；新裝置可在登入頁填同一組設定下載帳號工單後登入。清除設定回本機模式。同步設定只存本機、不進 JSON／HTML 匯出。
- **即時推播**：ntfy（手機 App 訂閱難猜主題）／Webhook（POST JSON 含 text／content）／Telegram（Bot Token＋Chat ID）任填一種、三種可同時；新報修、派單、接單到場、進度、完工待驗收、結案／退回、低庫存與帳號申請即時推播，設定只存本機。裝置提醒：瀏覽器授權後，同步收到給我的新通知與逾期未結案（同一工單每天最多一次）跳系統通知；網頁完全關閉時不提醒，手機請用 ntfy／Telegram。LINE／簡訊／Email 未串接。
- **AI 估價**：報修表單可免 Key 試算、送出自動試算並存入工單，工單詳情可重新試算；依故障類型／標籤／關鍵字、備品庫存價格與同類已結案工單實際成本，估算建議品項規格、材料費、工時與總價區間、優先級與安全事項，工資率假設可在基本資料維護調整。填自己的 API Key（Gemini／OpenAI）後可在工單詳情 AI 精修，費用自付。估算非報價，實際以現場勘查與核定為準。
- 既有功能與資料格式保留（舊備份可匯入，新增欄位自動補預設）；清除本機資料會一併清除同步設定，雲端密文保留、不被空白覆蓋。

## v1.2.0 unslop 改版「派工票根・值班檯」（2026-12-27，APK v1.0.2）

墨黑紙白、朱紅只給急件／逾期／印章、髮絲線、方角、宋體標題、等寬數字；手機底部導覽報修改朱紅方章、電腦左側紙白導覽。功能與資料格式不變，起始空白。設計方法：unslop（Damir Sokolovsky，CC BY 4.0）https://github.com/heydamir/unslop

## v1.1.0 人性化 UI（2026-12-25，APK v1.0.1）

主導覽收斂 5 入口（總覽／報修／工單／保養備品／管理），手機底部導覽報修置中大按鈕、電腦左側導覽；總覽逾期 SLA／急件警示置頂、今日待辦一點直達；報修快速／掃碼／緊急三入口大按鈕、三段步驟、照片前置、草稿自動儲存；工單篩選膠囊與詳情抽屜；44px 觸控、深淺色對比提升，手機電腦都好用。

分享一個「醫院請修系統」公版工具，免費使用：
https://eric760417.github.io/yi-yuan-qing-xiu-xi-tong/
功能：快速／掃碼／緊急報修、工單派工與驗收、預防保養、備品庫存、報表、多人帳號五級權限、三雲加密即時同步、ntfy／Webhook／Telegram 即時推播、AI 估價。第一次開啟先建立管理員帳號，科室清冊可改成自己醫院的；同步與推播在「管理 → 設定與備份」填自己單位的雲端專案與同步密碼。記得定期匯出 JSON 備份。Android APK：https://github.com/eric760417/yi-yuan-qing-xiu-xi-tong/releases/download/v1.0.3/yi-yuan-qing-xiu-xi-tong.apk
