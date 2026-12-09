---
layout: post
title: "OpenRouter 公布：11 月 AI 代理金鑰送出 79% 的 token，但數字只來自它自己的 API 閘道"
date: 2026-12-10 00:45:00 +0800
summary: "OpenRouter 在〈State of AI 2026〉中公布，2026 年 11 月由代理 API 金鑰送出的 token 佔 79%，2025 年 12 月為 19%。這份報告只涵蓋經過 OpenRouter 的流量，「代理」與「人類」也是它依 API 金鑰行為自行判定的分類。"
cover: "/assets/images/posts/2026-12-10-openrouter-state-of-ai-2026/cover.png"
cover_alt: "深色背景上的 OpenRouter 官方 logo，左側標題寫 AI 代理用量佔比 11 個月從 19% 暴增到 79%。"
cover_credit: "圖片來源：OpenRouter 官方標誌，取自 [OpenRouter 品牌頁](https://openrouter.ai/brand)，用於新聞報導；經漸層合成與加字。"
tags:
  - "OpenRouter"
  - "State of AI 2026"
  - "AI 代理"
  - "token"
  - "開放權重模型"
sources:
  - name: "OpenRouter：State of AI, 2026"
    url: "https://openrouter.ai/state-of-ai/2026"
  - name: "OpenRouter：State of AI 2026 資料檔（JSON，圖表數據）"
    url: "https://openrouter.ai/state-of-ai-2026.json"
  - name: "Hacker News 討論串（僅看讀者反應）"
    url: "https://news.ycombinator.com/item?id=50810899"
---

OpenRouter 是讓開發者用同一組 API 呼叫多家 AI 模型的服務。它發表年度報告〈State of AI 2026〉，並在報告檔案中標示為 2026 年 12 月發佈。報告涵蓋 2025 年 12 月到 2026 年 11 月之間約 3,130 兆個 token 與 2,090 億次請求。token 是模型計算文字量的單位，報告用它來衡量各種用法的規模。

報告引言提到，到 11 月，代理型 API 金鑰送出了 79% 的 token。這個數字有明確的範圍，後面會說明。

## OpenRouter 公布，代理金鑰送出的 token 從 2025 年 12 月的 19% 升到 11 月的 79%

報告寫道，代理型 API 金鑰在 11 月送出 79% 的 token（"agentic API keys were sending 79% of tokens"），2025 年 12 月為 19%。報告也指出，代理的 token 總量在 2 月 2 日那一週首度超過人類。

整體用量同樣大幅成長。報告指出，2025 年 12 月 1 日當週，OpenRouter 處理 5.4 兆個 token；2026 年 11 月最後一個完整週則是 250 兆個。報告還說，從 9 月 28 日起，每個完整週處理的 token，都比 2024 年 12 月到 2025 年 11 月整整一年還多。

![OpenRouter 公布的每月代理 API 金鑰 token 佔比：2025 年 12 月為 19%，2026 年 11 月為 79%]({{ '/assets/images/posts/2026-12-10-openrouter-state-of-ai-2026/agentic-token-share.png' | relative_url }})

## 報告說代理一次請求帶的內容，約是人類金鑰的 24 倍

報告指出，10 月代理型請求平均帶 86,200 個 token，而 OpenRouter 歸類為人類的金鑰約為 3,500 個，差距約 24 倍。

報告的解釋是，代理往往為了完成一件事多次呼叫模型，還會把自己的工作內容重讀數十甚至數百次。報告也寫，10 月代理用量中有 99% 是輸入 token。

另一組數字更能看出差別：報告指出，11 月代理金鑰佔 79% 的 token 和 54% 的花費，但只產生 21% 的請求次數（"generations"）。

## 開放權重模型的 token 佔比在 11 月 23 日當週達到 78%，花費卻沒有跟著翻轉

報告寫道，開放權重模型處理的 token 佔比，在 11 月 9 日當週為 73%，到 11 月 23 日當週為 78%，2025 年 12 月 1 日當週則是 31%。報告的名詞表把開放權重模型定義為「有公開權重的模型」，報告的圖表（Fig. IV.1）也排除了未對外宣布的 stealth 模型。

報告同時指出，這波 token 成長沒有帶來同樣的花費翻轉：封閉權重模型仍拿走 OpenRouter 上近四分之三的花費。報告把原因歸於多數代表性開放權重與封閉權重模型之間的成本差異。

## 「代理」是 OpenRouter 依 API 金鑰的行為打分數，不是看背後是誰

要看懂 79%，得先知道分類方式。報告說，OpenRouter 為每把有分類流量的 API 金鑰，用加權的七項訊號打 0 到 1 的分數，訊號包括工具呼叫率、請求之間的時間間隔、每次請求的回合數與平均輸入工具數。分數 0.5 以上算代理，低於 0.25 算人類，其餘為混合。

報告也自己提醒：這些標籤描述的是金鑰的行為，而不是背後是誰或是什麼（"not specifically who or what is behind it"）。例如有人可能正在密切監督一把代理金鑰。報告還說，被標成人類的流量裡，可能有一部分其實是處理較簡單任務的軟體；若真如此，代理的實際佔比會更高。

Hacker News 上有讀者質疑，報告拿工具呼叫與回合數等指標來比較人類與代理，而這些正是分類時用的依據。這是讀者看法，不是報告的資料。

## 這份報告只代表 OpenRouter 這個 API 閘道的流量，不是整個 AI 市場

報告自己寫道，OpenRouter 不是整個市場（"OpenRouter isn't the whole market"），但看得到橫跨多款模型的用量。圖表的資料來源標示為 OpenRouter 所有模型，資料到 2026 年 11 月 30 日為止。

Hacker News 也有讀者留言提到這點，例如有人說不少人是直接向模型原廠，或用訂閱方案使用模型，這些不會出現在這裡。這同樣只是讀者反應。

本站認為，把這份報告讀成「開發者透過 API 閘道怎麼使用 AI」的一份公司資料，會比當成整體市場排名更穩妥；79% 的意義，取決於 OpenRouter 怎麼定義「代理」。
