---
layout: post
title: "AI 代理操作電腦，在 Linux 上贏過人類，在 iOS 和 macOS 上卻落後超過 25 個百分點"
date: 2026-12-04 13:09:00 +0800
summary: "OS-Omni 是一套讓 AI 代理在 Windows、Linux、macOS、iOS、Android 與網頁上完成長流程任務的跨平台評測。論文宣稱，最強的 Claude Opus 5.5 平均成功率 68.5%，低於人類的 77.3%；三款前沿模型在 Linux 上都超過人類，在 iOS 與 macOS 上則落後超過 25 個百分點。"
cover: "/assets/images/posts/2026-12-04-os-omni-computer-agents/cover.png"
cover_alt: "一支 iPhone 斜放在打開的 MacBook Pro 鍵盤上，左側為深色漸層；標籤「新研究」，標題為「AI 代理操作電腦 蘋果系統落後逾 25 個百分點」，下方小字為「論文宣稱；長任務上 Linux 反而贏過人類」。"
cover_credit: "圖片來源：[SimonWaldherr](https://commons.wikimedia.org/wiki/User:SimonWaldherr)／[Wikimedia Commons《Apple iPhone 13 Pro on MacBook Pro 01》](https://commons.wikimedia.org/wiki/File:Apple_iPhone_13_Pro_on_MacBook_Pro_01.jpg)，[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)；經裁切、漸層合成與加字。"
tags:
  - "OS-Omni"
  - "電腦操作代理"
  - "評測"
  - "macOS"
  - "Linux"
sources:
  - name: "OS-Omni：Benchmarking Generalist Computer-Using Agents on Long-Horizon Workflows Across Platforms（arXiv:2611.34232）"
    url: "https://arxiv.org/abs/2611.34232"
  - name: "Hugging Face Papers：OS-Omni"
    url: "https://huggingface.co/papers/2611.34232"
  - name: "OS-Omni 專案頁"
    url: "https://os-copilot.github.io/OS-Omni-Home/"
  - name: "GitHub：OS-Copilot/OS-Omni"
    url: "https://github.com/OS-Copilot/OS-Omni"
---

讓 AI 代理幫你操作電腦，已經不只是「點一下設定」這麼簡單。OS-Omni 團隊在 arXiv 發表的論文，讓多款 AI 代理在六種平台上完成長流程任務，再和人類比較。論文宣稱，最強的 Claude Opus 5.5 平均成功率為 68.5%，低於人類參考值 77.3%；但拆開平台來看，三款前沿模型在 Linux 上都超過人類，在 iOS 與 macOS 上，最好的結果卻落後人類超過 25 個百分點。arXiv 頁面的備註欄寫著「NeurIPS 2026」。

## 任務長得像一份要跨好幾個應用程式完成的工作清單

論文在引言舉了一個例子：使用者要籌備一場小型活動，代理可能得在購物服務裡比較用品、把選好的東西放進購物車、在桌機的預算試算表上更新數字、在手機上建立後續的行事曆行程、匯出一份簡短文件，再附上正確的細節傳訊息。

論文附錄的 macOS 錯誤案例，則要求代理在 Thunderbird Calendar 建立五個行事曆項目，包括四個單次事件和一個重複系列，最後行事曆裡五個標題必須剛好各出現一次，並以月檢視顯示。這類任務的共同點是步驟多、牽涉的狀態多。論文宣稱，人類完成 OS-Omni 任務平均需要 67.54 個操作步驟，而 OSWorld 的參考值是 15.0 步。

## 評測涵蓋六個平台，只看最後留下的狀態算不算成功

OS-Omni 第一版（v1）共有 300 個任務：Windows、Linux、macOS、iOS、Android 與 Web 各 48 個，另有 12 個跨裝置流程。每個跨裝置流程都在同一個畫面上進行：Ubuntu 或 Windows 桌機會用 scrcpy 視窗顯示一台搭配使用的 Android 手機。論文評估了九款模型，預設只給代理看螢幕截圖，以及最近三步的操作與截圖。

成功與否只看最終狀態。論文寫道，OS-Omni「嚴格透過檢查保存下來的系統狀態來評分，而不是看中途的畫面進度」（"scores tasks strictly by inspecting the persisted system state rather than intermediate visual progress"）。文件看起來完成了，匯出的檔案卻可能是錯的；購物流程看似結束，購物車或預算紀錄卻可能對不上。

人類對照組方面，論文說參與者「具備基本的軟體使用技能，但先前沒有接觸過這些任務」（"possess basic software usage skills but have not been exposed to the tasks before"）。

## 三款前沿模型在 Linux 上超過人類，在蘋果系統上明顯落後

論文表 1 列出各平台的任務成功率（%）：

| 平台 | Human Performance | GPT-6-Astra | Claude Opus 5.5 | Gemini 4 Argon |
| --- | --- | --- | --- | --- |
| Windows | 78.4 | 66.7 | 62.5 | 58.3 |
| Linux | 74.6 | 89.6 | 85.4 | 95.8 |
| macOS | 79.8 | 50.0 | 54.2 | 39.6 |
| iOS | 75.2 | 33.3 | 41.7 | 18.8 |
| Android | 72.6 | 77.1 | 81.3 | 66.7 |
| Web | 76.9 | 87.5 | 70.8 | 81.3 |
| Cross-Platform | 83.3 | 58.3 | 83.3 | 50.0 |
| Macro-Avg. | 77.3 | 66.1 | 68.5 | 58.6 |

論文指出，人類在各平台的表現相當一致（72.6–83.3%），代理卻隨作業系統大幅起伏。在 Linux 上，三款前沿模型都超過人類的 74.6%；在 iOS 與 macOS 上，最好的模型則分別落後人類 33.5 和 25.6 個百分點。

## 作者認為代理還沒學會在每個平台上都穩定完成任務

論文並沒有針對 iOS 與 macOS 的差距提出單獨的解釋，而是從整體結果歸納出代理的限制。引言寫道，換了平台，互動的瓶頸也會改變：在桌機對話框裡很直接的行事曆更新，到了手機上可能需要滾輪選擇器、彈出式面板和螢幕鍵盤輸入。

論文檢查代理的操作軌跡後，把最常見的錯誤分成四類：點到旁邊的控制項或誤讀密集畫面的視覺定位錯誤；在應用程式之間弄丟複製內容的狀態追蹤錯誤；畫面看起來正確、實際卻沒有保存或送出的持久化錯誤；以及對話框、載入延遲或漏掉確認步驟造成的平台與時間錯誤。引言在列出各平台的結果後寫道，這些結果顯示目前的代理「還沒有學會跨平台穩健的長流程電腦操作」（"have not yet learned platform-robust, long-horizon computer use"）：代理能解決許多畫面明確的任務，但當成功需要持續追蹤狀態、平台特有的操作方式，以及能保存下來的最終變更時，往往會失敗。作者也在結論寫道，「在單一平台上表現出色，並不代表具有通用性」（"strong performance on one platform does not imply generality"）。

本站認為，這份結果提醒讀者：看到某款代理「會操作電腦」，最好再問一句是在哪個系統上。平均分數相近的模型，換到 iOS 或 macOS 上，表現可能差很多。
