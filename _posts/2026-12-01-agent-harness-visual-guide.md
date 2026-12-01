---
layout: post
title: "同一款模型換個 harness 就變成另一個代理：圖解 Pi、OpenCode、Hermes、OpenClaw 的差別"
date: 2026-12-01 10:55:00 +0800
summary: "《Hands-On LLMs》共同作者 Maarten Grootendorst 讀了 Pi、OpenCode、Hermes、OpenClaw 四套開源 agent harness 的原始碼，用圖解說明 harness 是什麼，以及同一款模型放進不同 harness 為何會變成不同的代理。本文用白話整理他的比較，並對照各專案的官方文件。"
cover: "/assets/images/posts/2026-12-01-agent-harness-visual-guide/cover.png"
cover_alt: "1934 年汽車的裸露底盤與外露引擎，後方是已上殼的車身；左側標籤「圖解」，標題為「同一款模型換個 harness 就成另一個代理」，下方小字為「整理自一篇開源 harness 圖解」。"
cover_credit: "圖片來源：[joergens.mi](https://commons.wikimedia.org/wiki/User:Joergens.mi)／[Wikimedia Commons《Sunbeam 25 rolling chassis 1934 (Volante) jm20559.jpg》](https://commons.wikimedia.org/wiki/File:Sunbeam_25_rolling_chassis_1934_%28Volante%29_jm20559.jpg)，[CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/)；經裁切、漸層合成與加字。"
tags:
  - "AI 代理"
  - "agent harness"
  - "開源"
  - "圖解"
sources:
  - name: "Maarten Grootendorst：A Visual Guide to Agent Harnesses"
    url: "https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses"
  - name: "GitHub：earendil-works/pi（作者分析的 v1.2.0 快照）"
    url: "https://github.com/earendil-works/pi/tree/381a2d8eb62b9f7e4c710cf66aa516f8a92cb9bd"
  - name: "Pi 官方文件：Compaction"
    url: "https://github.com/earendil-works/pi/blob/381a2d8eb62b9f7e4c710cf66aa516f8a92cb9bd/packages/coding-agent/docs/compaction.md"
  - name: "GitHub：anomalyco/opencode（作者分析的 v2.0.29 快照）"
    url: "https://github.com/anomalyco/opencode/tree/34d8ded0c58dd66808c1d60e081e8c66da12a896"
  - name: "OpenCode 官方文件：Agents"
    url: "https://github.com/anomalyco/opencode/blob/34d8ded0c58dd66808c1d60e081e8c66da12a896/packages/web/src/content/docs/agents.mdx"
  - name: "OpenCode 官方文件：Server"
    url: "https://github.com/anomalyco/opencode/blob/34d8ded0c58dd66808c1d60e081e8c66da12a896/packages/web/src/content/docs/server.mdx"
  - name: "GitHub：NousResearch/hermes-agent（作者分析的 0e427d7 快照）"
    url: "https://github.com/NousResearch/hermes-agent/tree/0e427d788d253630d38a3a51cd76849e73cd6925"
  - name: "Hermes Agent 官方文件：Persistent Memory"
    url: "https://github.com/NousResearch/hermes-agent/blob/0e427d788d253630d38a3a51cd76849e73cd6925/website/docs/user-guide/features/memory.md"
  - name: "Hermes Agent 官方文件：Subagent Delegation"
    url: "https://github.com/NousResearch/hermes-agent/blob/0e427d788d253630d38a3a51cd76849e73cd6925/website/docs/user-guide/features/delegation.md"
  - name: "GitHub：openclaw/openclaw（作者分析的 v2026.10.3 快照）"
    url: "https://github.com/openclaw/openclaw/tree/a05ccb5b279d513b3248955fb79265d2dbd55c70"
  - name: "OpenClaw 官方文件：Heartbeat"
    url: "https://github.com/openclaw/openclaw/blob/a05ccb5b279d513b3248955fb79265d2dbd55c70/docs/gateway/heartbeat.md"
  - name: "OpenClaw 官方文件：Groups"
    url: "https://github.com/openclaw/openclaw/blob/a05ccb5b279d513b3248955fb79265d2dbd55c70/docs/channels/groups.md"
  - name: "OpenClaw 官方文件：Memory"
    url: "https://github.com/openclaw/openclaw/blob/a05ccb5b279d513b3248955fb79265d2dbd55c70/docs/concepts/memory.md"
---

最近常聽到「agent harness」這個詞，但它到底是什麼？《Hands-On Large Language Models》與《An Illustrated Guide to AI Agents》的共同作者 Maarten Grootendorst 發表了一篇長文〈A Visual Guide to Agent Harnesses〉，副標是「Exploring Pi, OpenCode, Hermes, and OpenClaw」。他說自己鑽進這幾套開源工具的原始碼，畫了超過 30 張圖，從頭說明它們怎麼運作。文中的圖解很值得一看，請直接到[原文](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses)欣賞，本文只用文字整理重點。

先說清楚這篇文章的性質：這是作者讀原始碼後的整理，不是跑分或基準測試。作者也特別說明，因為這些框架更新很快，他選定了特定的版本快照來分析：Pi v1.2.0、OpenCode v2.0.29、Hermes 0e427d7、OpenClaw v2026.10.3。下文提到的功能與數字，都只代表這些版本。

## Harness 是把語言模型變成代理的那一層外殼

作者的出發點很簡單。他寫道，單獨的大型語言模型只是「文字進、文字出的機器」（"a text-in -> text-out machine"），讀進 token、再生成 token。要讓它做更多事，就得替它加上記憶、工具等能力，讓它能和外界互動。

於是作者把代理拆成兩塊：一塊是模型權重，也就是模型本身；另一塊是 agent harness，作者的定義是「增強 LLM、並把它的 token 轉成行動的東西」（"What augments the LLM and converts its tokens into actions"）。他進一步說明，模型本身沒有狀態，不會記得過去發生的事；harness 則是模型周圍的一切，負責組出提示詞、執行工具、保存對話紀錄、執行防護規則等等。

用白話說，模型像大腦，harness 像身體加上工作環境：手（工具）、筆記本（記憶），還有一套「想一下、動手、看結果」的工作流程。作者指出，他比較的所有框架都還在用 2022 年提出的 ReAct 迴圈：模型先推理下一步，再呼叫工具，最後把工具結果放回記憶，重複到它認為資訊足夠為止。他和共同作者在書裡做的教學用 harness TinyAgent，核心迴圈不到二十行 Python。

## 作者認為 harness 對結果的影響不輸給模型本身

這篇文章最核心的觀點寫在開頭。作者說：「如果把完全相同的 LLM 放進每一個 harness，我們會得到四個完全不同的代理」（"if we place the exact same LLM inside each of them, we get four completely different agents"）。

他承認，選小模型的表現會比前沿模型差，但接著寫道，harness「對輸出的影響可說同樣大，甚至可能更大」（"arguably has an equal and perhaps even greater influence on the output"）。有的 harness 很精簡，有的工具很多，有的防護較少，有的連接器較多。作者也把四者分成兩類：四套都有能讀、改、執行程式碼的「Coding」核心，Hermes 和 OpenClaw 則再多一層「Personal Assistant」，處理聊天連接器、個人記憶和定時喚醒。

| Harness | 作者分析的版本 | 官方 README 的自我介紹 |
|---|---|---|
| Pi | v1.2.0 | "a minimal, extensible agent harness that you can make your own" |
| OpenCode | v2.0.29 | "The open source AI coding agent." |
| Hermes | 0e427d7 | "The self-improving AI agent built by Nous Research." |
| OpenClaw | v2026.10.3 | "Your assistant, on your devices, in your chats" |

## Pi 走極簡路線，把功能留給使用者自己加

作者形容 Pi 是最精簡的代理：在終端機裡執行、沒有伺服器，預設只有讀、寫、編輯和 bash 四個工具。官方 README 的說法是，Pi 附有強大的預設值，但「略過子代理和規劃模式等功能」（"skips features like sub-agents and plan mode"），想要的話可以請 Pi 自己做，或安裝套件。

作者特別介紹了 Pi 的三個設計。第一是壓縮（compaction）：對話快塞滿脈絡視窗時，把較舊的內容交給模型做摘要，最近約 2 萬個 token 原樣保留；官方文件也寫明 keepRecentTokens 預設為 20k。第二是精準編輯與截斷記錄：只改需要改的那一行，跑測試產生的大量記錄則存在本機，只把最後 2,000 行和檔案路徑交給模型。第三是「中途轉向」，使用者可以在模型執行到一半時插話，讓它在下一次呼叫時看到新指示。

## OpenCode 把代理迴圈搬到伺服器上

作者指出，OpenCode 的程式碼規模和 Pi 差不多，但在代理前面加了一個 HTTP 伺服器，讓終端機、桌面版等不同用戶端共用同一份對話紀錄。官方文件也說，執行 opencode 時會同時啟動 TUI 和伺服器，這種架構讓它能支援多個用戶端。

作者覺得 OpenCode 的規劃模式很巧妙：代理迴圈完全不變，只是切到 Plan 模式時，harness 就限制編輯工具，讓模型只能專心規劃。官方文件的描述是，Plan 是「為規劃與分析設計的受限代理」（"A restricted agent designed for planning and analysis"）。作者也提到，OpenCode 會把搜尋、讀檔這類工作交給子代理，只把摘要帶回主代理，以免主代理的脈絡被雜訊塞滿；官方文件確實列出 Explore 這個唯讀子代理。

## Hermes 和 OpenClaw 想當的是全天候的個人助理

作者認為 Hermes 規模大得多，主因是多了個人助理層，能接上 Slack、WhatsApp 等聊天軟體。它用兩個 Markdown 檔記住使用者：官方文件寫道，MEMORY.md 是代理的個人筆記，記錄環境事實與學到的東西；USER.md 則是使用者檔案，記錄偏好與溝通風格。作者還描述，Hermes 會在工作階段結束後啟動一個檢討代理，判斷要不要把剛才的做法寫成新技能。官方文件則說，Hermes 可以平行派出子代理，每個子代理只把最終摘要交回主代理。

OpenClaw 是作者口中最大的框架。官方 README 說它能在 Discord、iMessage、Slack、Teams、Telegram、WhatsApp 等「另外 20 多種」（"20+ more"）頻道上與你對話。作者介紹了它的幾個特色：私訊和群組分成不同的工作階段，避免私人內容外洩到群組，官方文件也寫明私訊走主工作階段、群組各有自己的工作階段；「心跳」機制會定時喚醒代理，檢查有沒有需要處理的事，官方文件寫的預設間隔是 30 分鐘（部分驗證設定下為 1 小時）；壓縮前會先把記憶寫進每日筆記，作者稱為記憶沖刷（memory flush）；作者說它每晚還會透過「做夢」（dreaming）把重要內容整理進長期記憶 MEMORY.md。

## 本站認為選 harness 要先想清楚自己要什麼

作者在結論中寫道，模型位在 harness 的中心，但 harness 並不會改變它（"the harness does not alter it"），是模型周圍的一切讓它從很會聊天的機器人，變成能與世界互動的代理。他也說，選哪一套並不簡單，很大程度取決於你要的是什麼。

本站認為，這篇文章最實用的地方，是提醒讀者比較 AI 代理時不能只看用了哪一款模型。想在終端機裡寫程式、喜歡自己動手改，可以從 Pi 這類精簡工具看起；想讓代理長期記住你、在聊天軟體裡待命，才需要 Hermes 或 OpenClaw 這種較重的架構。我們先前整理過 Claude Code 工程師談 [harness 為何很快過時]({{ site.baseurl }}{% post_url 2026-10-13-claude-code-bitter-lesson %})，可以和這篇一起讀。
