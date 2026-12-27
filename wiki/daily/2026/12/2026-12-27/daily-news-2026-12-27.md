---
title: "2026-12-27 每日全球與科技 AI 新聞"
date: 2026-12-27
type: daily-news
---

# 2026-12-27 每日全球與科技 AI 新聞

研究截點｜2026-12-27 08:00:53（Asia/Taipei）  
全球新聞 24 小時視窗｜2026-12-26 08:00:53 至 2026-12-27 08:00:53（Asia/Taipei）  
科技／AI 產品 14 日視窗｜2026-12-13 08:00:53 至 2026-12-27 08:00:53（Asia/Taipei）

## 科技／AI 產品 14 日視窗

本期 6 則產品與功能變更、4 則 AI 與產業動態。審閱 119 筆候選，另核對 17 筆已篩除項。

### T1. GitHub 新增 Anthropic 與 Baseten 憑證偵測，推送保護擴及 Anthropic

發佈時間｜2026-12-27 04:43:11（Asia/Taipei）  
公司／產品｜GitHub／Secret Scanning  
事件／發佈時間基準｜官方更新紀錄 12/26 20:43:11 UTC  
續報／去重｜前 14 天可用日報未收錄此項獨立變更。  
重點摘要｜GitHub 新增四類憑證偵測，啟用推送保護的儲存庫將預設攔截兩類 Anthropic 憑證。  
為何重要｜開發者可在提交前發現部分憑證外洩，降低公開後才撤銷的風險。  
關鍵事實：
- 新增 Anthropic OAuth 權杖及用戶端密鑰、Baseten API 金鑰、LogicMonitor SCIM 權杖與 Stone Pagamentos 金鑰。
- 公開儲存庫免費；組織的私人及內部儲存庫需有 GitHub Secret Protection。

相關實體／概念｜GitHub／憑證管理／推送保護  
不確定性／歧異｜預設攔截並非涵蓋所有新偵測項；公開庫發現 Baseten 金鑰時會通知發行方。  
來源｜[GitHub Changelog](https://blog.github.com/changelog/2026-12-26-secret-scanning-adds-anthropic-and-baseten-detectors/)

### T2. Windows 11 剪取工具開始測試文字標註與通知直接分享

發佈時間｜2026-12-15（官方發布日期）  
公司／產品｜Microsoft／Snipping Tool 11.2611.29.0  
事件／發佈時間基準｜12/15 Windows Insider 版本紀錄  
續報／去重｜前 14 天可用日報未收錄此項獨立變更。  
重點摘要｜截圖後可直接在畫面加入文字，也能從通知開啟分享選單。  
為何重要｜使用者不必先把截圖存檔再開另一個程式，就能標示問題位置。  
關鍵事實：
- 快速標記和編輯畫面均支援文字工具，可調整字型、顏色與文字框角度。
- 新版也改善螢幕錄影及外接裝置收音的穩定性。

相關實體／概念｜Windows Insider／截圖／快速標記  
不確定性／歧異｜目前推送至 Experimental、Beta 與 Release Preview，非所有正式版用戶。  
來源｜[Microsoft Learn](https://learn.microsoft.com/en-us/windows-insider/release-notes/apps/snipping-tool)；[科技新報](https://technews.tw/2026/12/26/microsoft-finally-brings-this-important-feature-to-the-snipping-tool/)

### T3. Google 釋出 GNM Body 預覽版，把身體、臉部與雙手納入同一套 3D 骨架

發佈時間｜2026-12-21（官方發布日期）  
公司／產品｜Google／GNM Body  
事件／發佈時間基準｜12/21 專案更新及 Body 預覽說明  
續報／去重｜前 14 天可用日報未收錄此項獨立變更。  
重點摘要｜開發者可用參數調整人體形狀、關節姿勢及表情，並在不同框架使用同一模型。  
為何重要｜研究團隊可在同一人體模型驗證姿勢和形狀，不需分別拼接頭部與手部。  
關鍵事實：
- 預覽版有 64 個控制關節及 24 個輔助關節，採線性混合蒙皮。
- 支援 NumPy、JAX、PyTorch 與 TensorFlow，程式庫採 Apache 2.0 授權。

相關實體／概念｜人體建模／GNM Shape／可微分模型  
不確定性／歧異｜尚未加入訓練完成的姿態修正，現有影像推估工具也只輸出頭部網格。  
來源｜[Google GNM](https://github.com/google/gnm/blob/main/README.md)；[模型說明](https://google.github.io/GNM/body/index.html)；[INSIDE](https://www.inside.com.tw/article/43258-google-gnm-body-preview-open-source-parametric-human-model-pytorch-tensorflow)

### T4. Google 移除個人帳號的 Gemini Gems，既有指令轉為 Skills

發佈時間｜2026-12-17（官方事件日）  
公司／產品｜Google／Gemini Apps  
事件／發佈時間基準｜官方支援頁個人帳號時程 12/17 移除  
續報／去重｜前 14 天可用日報未收錄此項獨立變更。  
重點摘要｜個人帳號使用者已無法從 Gemini 取回舊 Gems，Google 將既有指令轉成可重複使用的 Skills。  
為何重要｜儲存在舊工具中的指令和附件有不同的移轉規則，使用者應檢查新技能是否保留必要內容。  
關鍵事實：
- 11 月 17 日先轉為唯讀，12 月 17 日才停止存取。
- 成年個人帳號可在同一對話組合多個技能，工作與學校帳號另有時程。

相關實體／概念｜Gemini／Gems／Skills  
不確定性／歧異｜部分知識檔案不會移轉；若未在截止前下載，無法再從舊介面存取。  
來源｜[Google 支援](https://support.google.com/gemini/answer/18560919?hl=en)；[WIRED](https://www.wired.com/story/google-gemini-ai-gems-are-becoming-skills-and-theyre-free-for-everyone-to-use/)

### T5. 中華電信啟用 5G A+ 獨立組網，首波涵蓋八都與交通樞紐

發佈時間｜2026-12-21（官方發布日期）  
公司／產品｜中華電信／5G A+  
事件／發佈時間基準｜12/21 中華電信正式啟用公告  
續報／去重｜前 14 天可用日報未收錄此項獨立變更。  
重點摘要｜中華電信開始提供 5G SA 服務，使用者須搭配相容終端及支援 SUCI 的 SIM 或 eSIM。  
為何重要｜是否能使用新網路取決於手機、門號方案和地點，而非只看手機是否顯示 5G。  
關鍵事實：
- 精采 5G 月租 1,399 元以上可免費體驗至 2027 年 6 月底。
- 月租 599 至 1,199 元提供兩日及三十日加購方案，首波涵蓋都會區、商圈和交通樞紐。

相關實體／概念｜5G SA／SUCI／行動網路  
不確定性／歧異｜全台 22 縣市為後續擴展目標，實際延遲及覆蓋仍受所在地影響。  
來源｜[中華電信](https://www.cht.com.tw/home/cht/messages/2026/1221-1000?category=86F3795F01B14D7FADFD148D9FC695EA&list=%7B8DAECF69-AEF0-4F1B-B066-3306E547C0CC%7D&month=12&year=2026)；[Yahoo奇摩](https://tw.news.yahoo.com/%E4%B8%AD%E8%8F%AF%E9%9B%BB%E4%BF%A15g-sa%E7%B6%B2%E8%B7%AF-5g-%E6%AD%A3%E5%BC%8F%E5%95%9F%E7%94%A8-%E9%80%99%E9%A1%9E%E4%BA%BA%E5%85%8D%E8%B2%BB-030300103.html)

### T6. Apple 發布 iOS 與 iPadOS 27.3.1，修補三項安全問題

發佈時間｜2026-12-21（官方發布日期）  
公司／產品｜Apple／iOS 27.3.1、iPadOS 27.3.1  
事件／發佈時間基準｜Apple 12/21 安全公告的 Released 欄  
續報／去重｜前 14 天可用日報未收錄此項獨立變更。  
重點摘要｜本次更新處理網路流量、資料庫和隱私轉送相關風險，與 27.3 的功能改版不同。  
為何重要｜Apple 表示已收到舊版系統可能遭到針對性攻擊的通報，適用裝置應核對更新狀態。  
關鍵事實：
- 支援 iPhone 11 及後續機型，以及公告所列 iPad。
- 三項修正包括網路流量攔截、SQLite 處理及使用私密轉送時的 IP 位址揭露。

相關實體／概念｜Apple／作業系統／安全修補  
不確定性／歧異｜疑似利用涉及 27.3 之前的特定目標，不能推論所有使用者都已受影響。  
來源｜[Apple 支援](https://support.apple.com/en-ae/150281)；[INSIDE](https://www.inside.com.tw/article/43228-apple-ios-27-3-1-vulnerability-fix)

### T7. SK hynix 宣布提前量產八層 HBM4E，單顆容量 32 GB

發佈時間｜2026-12-27 07:31:00（Asia/Taipei）  
公司／產品｜SK hynix／8-High HBM4E  
事件／發佈時間基準｜公司新聞稿 12/26 23:31 UTC，首爾日期 12/27  
續報／去重｜前 14 天可用日報未收錄此項獨立變更。  
重點摘要｜SK hynix 完成新一代高頻寬記憶體開發，率先將八層版本投入量產。  
為何重要｜AI 系統廠商可提早取得量產級元件進行驗證，調整記憶體與運算平台配置。  
關鍵事實：
- 八顆 32 Gb DRAM 晶粒堆疊成 32 GB，與六月送樣的十二層 48 GB 版本不同。
- 廠商稱每接腳速率超過 16 Gbps，能效較 HBM4 改善逾 20%。

相關實體／概念｜HBM4E／DRAM／AI 伺服器  
不確定性／歧異｜效能及能效為公司數據，未公布各客戶出貨量及驗證結果。  
來源｜[SK hynix 新聞稿](https://www.prnewswire.com/news-releases/sk-hynix-completes-development-and-begins-mass-production-of-hbm4e-302975041.html)

### T8. micro1 簽署收購 OpenHands 協議，交易價值超過 1 億美元

發佈時間｜2026-12-21（官方發布日期）  
公司／產品｜micro1／OpenHands  
事件／發佈時間基準｜12/21 公司收購聲明  
續報／去重｜前 14 天可用日報未收錄此項獨立變更。  
重點摘要｜micro1 將取得開源代理平台 OpenHands，交易估值包含員工留任方案。  
為何重要｜代理工具與訓練資料業務整合後，開發者對資料用途及授權的選擇更重要。  
關鍵事實：
- 共同創辦人 Robert Brennan 將負責整合 OpenHands 和 Cortex。
- 公司表示既有產品體驗不變，擬向自願提供訓練資料的開發者提供免費額度。

相關實體／概念｜OpenHands／Cortex／AI 代理  
不確定性／歧異｜公告確認簽約，未另列交割完成日期；交易總值不等於現金支付額。  
來源｜[micro1](https://www.micro1.ai/blog/micro1-acquires-openhands)；[科技新報](https://technews.tw/2026/12/22/micro1-acquires-openhands-over-100m/)

### T9. 意法半導體推出 ST Lumiere 光互連平台，取得 Almae 雷射技術

發佈時間｜2026-12-16 14:00:47（Asia/Taipei）  
公司／產品｜STMicroelectronics／ST Lumiere  
事件／發佈時間基準｜官方新聞稿 12/16 06:00:47 UTC  
續報／去重｜前 14 天可用日報未收錄此項獨立變更。  
重點摘要｜新平台整合光源、光訊號傳輸與電子控制，面向 AI 資料中心的高速互連需求。  
為何重要｜運算設備擴充後，晶片與伺服器之間的資料傳輸也會影響整體效率。  
關鍵事實：
- 平台結合磷化銦、矽光子、BiCMOS 與嵌入式非揮發性記憶體。
- 公司取得 Almae 技術授權、研發人員及既有產能，計畫在法國圖爾擴大量產。

相關實體／概念｜光互連／矽光子／InP  
不確定性／歧異｜這是技術與產能協議，不是收購整家公司；量產時程仍待確認。  
來源｜[ST News](https://newsroom.st.com/media-center/press-item.html/stmicroelectronics-acquires-laser-capabilities-from-almae-and-unveils-st-lumiere-2026-c3430.html)；[科技新報](https://technews.tw/2026/12/21/stmicroelectronics-st-lumiere/)

### T10. 資安公司 Cyera 募得 10 億美元，估值升至 200 億美元

發佈時間｜2026-12-16（官方發布日期）  
公司／產品｜Cyera／企業資料與代理安全  
事件／發佈時間基準｜12/16 公司募資公告  
續報／去重｜前 14 天可用日報未收錄此項獨立變更。  
重點摘要｜Cyera 宣布新一輪融資，由 Cyberstarts 領投，資金將投入研發、國際拓展與策略併購。  
為何重要｜企業開始讓代理存取內部資料，如何按身分和任務限制操作成為資安採購重點。  
關鍵事實：
- 本輪估值由前次的 120 億美元提高至 200 億美元。
- 參與者包括 Accel、Blackstone、Coatue 與淡馬錫。

相關實體／概念｜Cyera Omni／資料安全／創投  
不確定性／歧異｜估值為本輪交易條件，不能當成營收或平台成效的證明。  
來源｜[Cyera](https://www.cyera.com/press-releases/cyera-raises-1-billion-to-deliver-the-intelligent-platform-needed-to-secure-the-agentic-enterprise)；[TechCrunch](https://techcrunch.com/2026/12/16/cyera-a-cybersecurity-startup-focused-on-agent-safety-raises-1b/)

## 全球 Top 10

### 1. 續報｜基輔遇襲後烏方通報一人死亡、13 人住院，部分地區停水

發佈時間｜2026-12-26 16:32:47（Asia/Taipei）  
事件／發佈時間基準｜美聯社 12/26 08:32:47 UTC 引述烏克蘭緊急服務部門  
續報／去重｜12/26 已報停火到期後遇襲；新增傷亡與供水中斷。  
重點摘要｜烏克蘭緊急服務部門公布基輔遭攻擊後的傷亡，市長通報第聶伯河兩岸部分區域停水。  
為何重要｜停火結束後的攻擊已影響居民基本生活，居民須面對供水中斷與救援需求。  
關鍵事實：
- 市長稱左岸及右岸部分地區供水中斷。
- 俄國國防部稱擊中一座熱電廠，指該設施供電給烏軍。

相關實體／概念｜烏克蘭／基輔／熱電廠  
不確定性／歧異｜俄方對電廠用途的說法未獲獨立確認；住院數不等於全部傷者。  
來源｜[美聯社](https://apnews.com/article/08ca5e9d0296462084e720b09efafcf0)；[CityNews](https://winnipeg.citynews.ca/2026/12/26/russia-hits-kyiv-with-missiles-after-christmas-truce-ends-killing-1/)

### 2. 續報｜加薩再遭以軍攻擊，衛生部門通報至少 10 人死亡

發佈時間｜2026-12-26 19:03:51（Asia/Taipei）  
事件／發佈時間基準｜美聯社 12/26 11:03:51 UTC 報導新一輪攻擊  
續報／去重｜12/26 已報三處空襲與住戶失去住所；新增週六傷亡。  
重點摘要｜加薩衛生部門稱至少 10 人喪生，以軍表示已對武裝人員發動多次攻擊。  
為何重要｜新一輪傷亡使停火執行及平民保障再受關注。  
關鍵事實：
- 衛生官員通報加薩市西部沙提難民營有兩人死亡。
- 路透社引述民防部門稱死者包括一名兒童，哈瑪斯另稱一名幹部死亡。

相關實體／概念｜加薩／以色列／民防部門  
不確定性／歧異｜民防部門經路透報導的數字由八人增為九人，與衛生部統計不同，不能相加。  
來源｜[美聯社](https://apnews.com/article/d7a6af6987eec5bfa5d93818ef3c0b5a)；[路透社](https://www.streetinsider.com/Reuters/Israeli%2Bstrikes%2Bin%2BGaza%2Bkill%2Beight%2Bpeople%2C%2BPalestinian%2Bofficials%2Bsay/27514844.html)；[Arab News](https://www.arabnews.com/middle-east/israeli-strikes-in-gaza-kill-eight-people-palestinian-officials-say-3017848)

### 3. 以軍空襲貝魯特以南住宅區，稱鎖定真主黨高階軍事人員

發佈時間｜2026-12-27 03:53:54（Asia/Taipei）  
事件／發佈時間基準｜美聯社 12/26 19:53:54 UTC 報導空襲  
續報／去重｜12/25 為抗議暫停，本次是新的空襲。  
重點摘要｜以軍說在黎巴嫩山區打擊真主黨高階成員，黎巴嫩國家通訊社稱一處住宅遭擊中。  
為何重要｜這是數月來最靠近黎巴嫩首都的以軍攻擊之一，考驗六月以來的停火。  
關鍵事實：
- 當地媒體指受襲地點位於貝魯特南方的住宅社區。
- 以軍官員向媒體表示目標是真主黨參謀長比拉爾・阿布伊薩。

相關實體／概念｜黎巴嫩／貝魯特／真主黨  
不確定性／歧異｜截至截點，目標人物是否死亡仍未確認。  
來源｜[美聯社](https://apnews.com/article/6258d868814cc80d84033723ce013083)；[Arab News](https://www.arabnews.com/middle-east/israeli-military-says-it-struck-senior-hezbollah-member-3017873)；[路透社](https://www.streetinsider.com/Reuters/Israeli%2Bmilitary%2Bsays%2Bit%2Bstruck%2BHezbollah%27s%2Bchief%2Bof%2Bstaff/27514863.html)

### 4. 伊拉克將全國軍警警戒升至最高層級，回應民兵威脅

發佈時間｜2026-12-26 20:15（Asia/Taipei）  
事件／發佈時間基準｜路透社 12/26 07:15 美東時間首報，09:05 補充命令  
續報／去重｜同期未見此項警戒命令。  
重點摘要｜伊拉克政府下令軍隊和安全機構提高戒備，並加強情報工作。  
為何重要｜美國使館附近的安全威脅，讓政府收回民兵武器的政策面臨考驗。  
關鍵事實：
- 親伊朗民兵真主黨旅警告巴格達美國使館附近居民撤離。
- 該組織也威脅總理扎伊迪的商業夥伴，安全媒體小組確認全國戒備指令。

相關實體／概念｜伊拉克／巴格達／Kataib Hezbollah  
不確定性／歧異｜民兵發出威脅不等於使館已遭攻擊；伊拉克真主黨旅與黎巴嫩真主黨不同。  
來源｜[路透社首報](https://new.streetinsider.com/Reuters/Iraq%2Bputs%2Bnationwide%2Bsecurity%2Bforces%2Bon%2Bhighest%2Balert%2Bafter%2Bmilitia%2Bthreat/27514828.html)；[路透社](https://new.streetinsider.com/Reuters/Iraq%2Bputs%2Bsecurity%2Bforces%2Bon%2Bhighest%2Balert%2Bnationwide%2Bafter%2BKataib%2BHezbollah%2Bthreats/27514841.html)；[Dawn](https://www.dawn.com/news/2053945)

### 5. 衣索比亞否認快速支援部隊從境內發動攻擊，呼籲立即停火

發佈時間｜2026-12-26 15:58（Asia/Taipei）  
事件／發佈時間基準｜路透社 12/26 02:58 美東時間報導外交部聲明  
續報／去重｜同期未見此項外交回應。  
重點摘要｜蘇丹軍隊與快速支援部隊在邊境附近交戰，衣索比亞否認讓境內成為攻擊出發地。  
為何重要｜交火涉及兩國邊境，蘇丹內戰可能波及鄰國居民與交通。  
關鍵事實：
- 蘇丹軍方和當地居民稱快速支援部隊從衣索比亞境內進攻。
- 衣索比亞外交部稱局勢令人憂慮，要求透過談判解決。

相關實體／概念｜衣索比亞／蘇丹／RSF  
不確定性／歧異｜雙方對跨境支援的指控相互矛盾，攻擊起點尚未獨立核實。  
來源｜[路透社](https://www.streetinsider.com/Reuters/Ethiopia%2Bcalls%2BSudan%2Bborder%2Bconflict%2Balarming%2C%2Bdenies%2Battacks%2Bcame%2Bfrom%2Bits%2Bterritory/27514817.html)；[WTBX](https://wtbx.com/2026/12/26/ethiopia-calls-sudan-border-conflict-alarming-denies-attacks-came-from-its-territory/)

### 6. 續報｜孟加拉加強哈西娜預定返國口岸警戒，邊防人員遭攻擊

發佈時間｜2026-12-26 10:38:26（Asia/Taipei）  
事件／發佈時間基準｜美聯社 12/26 02:38:26 UTC 報導邊境警戒及衝突  
續報／去重｜12/26 已報哈西娜擬返國；新增口岸部署及邊防傷亡。  
重點摘要｜孟加拉前總理哈西娜擬於週一返國，邊境口岸加強警戒，支持者與安全部隊再起衝突。  
為何重要｜支持者封路已影響南部與西南部多個地區的交通。  
關鍵事實：
- 美聯社記者在貝納波爾口岸觀察到警力增加。
- 當地媒體報導三輛邊防巡邏車遭縱火，至少四名邊防人員受傷。

相關實體／概念｜孟加拉／印度／哈西娜  
不確定性／歧異｜返國日期仍為計畫，政府是否准許入境尚未確定。  
來源｜[美聯社](https://apnews.com/article/5cd12d293e8804191896e0fa318c16e8)；[路透社轉載](https://thereader.ai/news/world/ousted-bangladeshi-pm-hasina-reaffirms-return-plan-government-dismisses-it-6b2fb2dfedb5af7e7437bd92)

### 7. 續報｜厄瓜多北部兩條河川溢流，搜救人員持續尋找受困居民

發佈時間｜2026-12-26（事件日）  
事件／發佈時間基準｜美聯社 12/26 現場報導，週六溢流事件  
續報／去重｜12/21 已報聖維森特搜救；本次為埃斯梅拉達斯省新災情。  
重點摘要｜埃斯梅拉達斯省連日大雨，兩條河流溢出河道，至少四個區域再度淹水。  
為何重要｜新的淹水阻礙搜救，也使部分聯外道路受損。  
關鍵事實：
- 美聯社報導前一天土石流造成 17 人死亡，週六仍在搜尋失蹤及受困居民。
- 國家風險管理部門統計，八月以來全國已有 106 人死亡、三人失蹤。

相關實體／概念｜厄瓜多／埃斯梅拉達斯／聖嬰現象  
不確定性／歧異｜106 人是全國累計，並非這場土石流的死亡數，不與 17 人相加。  
來源｜[美聯社西語報導](https://www.ourmidland.com/news/world/article/el-ni-o-golpea-a-esmeraldas-con-nuevas-22598203.php)

### 8. 續報｜芬蘭調查俄軍機疑再度侵犯領空，地點在波爾沃外海

發佈時間｜2026-12-26 11:57（Asia/Taipei）  
事件／發佈時間基準｜衛報 12/26 03:57 UTC 報導芬蘭國防部新通報  
續報／去重｜12/26 已報先前擊落物體的辨識結果；本次是另一架軍機。  
重點摘要｜芬蘭國防部稱一架俄羅斯軍機在芬蘭灣疑似越界，已啟動調查。  
為何重要｜短期接連出現領空事件，使北約東側成員的空域監控受到關注。  
關鍵事實：
- 軍方在波爾沃外海監測該機，國防部長稱飛機越過海上邊界。
- 此前遭擊落的物體被初步判定為巡弋飛彈，本次不涉及相同物體。

相關實體／概念｜芬蘭／俄羅斯／芬蘭灣  
不確定性／歧異｜調查尚未確認新事件的原因與意圖。  
來源｜[衛報](https://www.aol.co.uk/articles/ukraine-war-briefing-finland-reports-031449000.html)；[美聯社](https://apnews.com/article/08ca5e9d0296462084e720b09efafcf0)

### 9. 續報｜美國風暴短暫減弱，東岸新一輪強風雨可能影響 14 州

發佈時間｜2026-12-26 23:08:06（Asia/Taipei）  
事件／發佈時間基準｜美聯社 12/26 15:08:06 UTC 報導新預警  
續報／去重｜12/25 已報平安夜停飛；新增週末停電及下週風暴預警。  
重點摘要｜美國東岸多地積水未退，氣象部門預計週一將再迎來強風與降雨。  
為何重要｜河流水位仍高，降溫和新一輪降雨可能帶來結冰及再度淹水。  
關鍵事實：
- 預測影響範圍涵蓋至少 14 州及華府，約 6,000 萬人。
- 康乃狄克州諾里奇準備提供沙包，緬因州仍有約 3.9 萬戶停電。

相關實體／概念｜美國國家氣象局／東北風暴／交通  
不確定性／歧異｜影響人口是預測值，並非已受災人數；停電數也會隨搶修改變。  
來源｜[美聯社](https://apnews.com/article/629c52aedba8488833bcb722da8a9239)；[WRAL](https://www.wral.com/news/ap/629c5-weekend-pause-in-violent-storms-as-skies-reload-for-early-week-impact-on-east-and-west-coasts/)

### 10. 續報｜五角大廈官員稱古巴附近軍艦活動屬例行訓練

發佈時間｜2026-12-27 02:21:29（Asia/Taipei）  
事件／發佈時間基準｜美國之音 12/26 18:21:29 UTC 刊出五角大廈官員回應  
續報／去重｜12/23 已報美軍演習，12/26 已報中方表態；新增美方就軍艦目擊事件的回應。  
重點摘要｜美方官員表示，支援訓練與演習的部隊移動屬例行活動，未宣布對古巴採取軍事行動。  
為何重要｜在華府與哈瓦那關係緊張之際，官方說明與實際部署仍需分開判讀。  
關鍵事實：
- 路透社先前報導美軍艦艇出現在古巴東部沿岸約 12 公里外。
- 美軍南方司令部拒絕證實或否認軍事資產的位置與移動。

相關實體／概念｜古巴／美國／五角大廈  
不確定性／歧異｜官員未公開姓名，軍艦位置與後續任務不能由此核定。  
來源｜[美國之音](https://www.voanews.com/a/pentagon-official-to-voa-military-movements-near-cuba-routine/8240355.html)；[TIME](https://time.com/article/2026/12/26/cuba-warns-against-u-s-invasion-as-trump-weighs-military-action/)
