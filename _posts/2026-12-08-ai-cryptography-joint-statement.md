---
layout: post
title: "Anthropic 與 OpenAI 聯合聲明：測試未發表模型時發現部分網路加密的數學弱點，NSA 傳出考慮限制相關研究"
date: 2026-12-08 07:47:00 +0800
summary: "Anthropic 與 OpenAI 發表聯合聲明，表示兩家公司在測試未發表模型時，各自發現部分保護網路的加密在底層數學上有弱點，並說這不影響 NIST 的後量子標準，對大眾也不是立即威脅。Reuters 引述兩名匿名消息來源報導，NSA 正在考慮限制 AI 公司的密碼學研究，這些提議是否會成為正式規定仍不明。"
cover: "/assets/images/posts/2026-12-08-ai-cryptography-joint-statement/cover.png"
cover_alt: "CERN 資料中心的長走道，兩側排滿伺服器機櫃，左側為深色漸層；標籤「資安」，標題為「兩家 AI 公司聯合聲明發現加密數學弱點」，下方小字為「公司稱非立即威脅；NSA 傳考慮限制研究」。"
cover_credit: "圖片來源：[SimonWaldherr](https://commons.wikimedia.org/wiki/User:SimonWaldherr)／[Wikimedia Commons《CERN Computer Center 03》](https://commons.wikimedia.org/wiki/File:CERN_Computer_Center_03.jpg)，[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)；經裁切、漸層合成與加字。"
tags:
  - "Anthropic"
  - "OpenAI"
  - "密碼學"
  - "後量子密碼學"
  - "NSA"
sources:
  - name: "Anthropic：Joint statement from Anthropic and OpenAI on recent advances in cryptography"
    url: "https://www.anthropic.com/news/joint-statement-cryptography"
  - name: "OpenAI：Joint statement from OpenAI and Anthropic on recent advances in cryptography"
    url: "https://openai.com/index/joint-statement-recent-advances-cryptography/"
  - name: "CISA：Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities（ONCD、NSA、CISA 聯合聲明）"
    url: "https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities"
  - name: "Reuters 報導（CNBC 轉載）：NSA is weighing restrictions on AI-powered cryptography work"
    url: "https://www.cnbc.com/2026/12/06/nsa-ai-restrictions-cryptography.html"
  - name: "Hacker News 討論串"
    url: "https://news.ycombinator.com/item?id=50775641"
  - name: "François Chollet 的 X 貼文"
    url: "https://x.com/fchollet/status/2129285542634570186"
---

Anthropic 與 OpenAI 分別在兩家官網發表一份聯合聲明，頁面都標示 2026 年 12 月 5 日。聲明說，近幾個月兩家公司的研究人員在測試尚未發表的模型時，各自發現部分保護網路的加密有弱點。聲明沒有指名是哪一種演算法。在此之前，美國國家網路總監辦公室（ONCD）、NSA 與 CISA 在 12 月 2 日發表聯合聲明，提到美國 AI 公司揭露了影響部分現行加密安全的發現。

## 兩家公司說弱點藏在數學本身，而且一直都存在

聲明寫道，這些弱點「在底層的數學裡，而且一直都存在」（"are in the underlying mathematics and have always existed"）。兩家公司表示，這些發現不影響 NIST 的後量子標準，對大眾也「不是立即的威脅」（"aren't an immediate threat to the public"）。兩家公司也說，已經即時通報美國政府，並在揭露什麼、何時揭露上和政府密切商議。

政府的說法相近。ONCD、NSA 與 CISA 的聲明說，他們和這些科技公司商議後的評估是，近期 SI（聲明用語，意為超級智慧）的進展對這類加密「不構成立即且廣泛的威脅」（"do not present an immediate and widespread threat"），但產業與政府需要盡快升級數位基礎設施。

## 公開金鑰加密靠的是難解的數學題，後量子密碼學換了一套數學

聲明沒有說明受影響的是哪一類加密，但要理解兩家公司為何催促改用後量子密碼學，可以先認識公開金鑰加密。上網購物、登入銀行或傳訊息時，你的裝置和遠端伺服器常靠「公開金鑰加密」建立安全連線：任何人都能拿公開的鑰匙把資料鎖起來，只有握有私密鑰匙的一方能打開。它的安全性建立在某些數學題極難解出。如果有人找到捷徑，鎖就沒那麼牢。

「後量子密碼學」是為了抵抗未來量子電腦攻擊而設計的新一代加密標準。兩家公司說，新標準「依賴不同的數學原理」（"rely on different math principles"），沒有同樣的弱點，並強力支持政府加速遷移的呼籲。政府聲明也提到，美國總統川普在 6 月簽署 14412 號行政命令，加速美國轉向後量子密碼學。

## 兩家公司把自家系統的遷移提前到 2027 年上半年

聲明說，兩家公司正積極把自家系統的遷移，從原本的好幾年後提前到 2027 年上半年，關鍵系統會更早完成。兩家公司也表示已限制這些發現的存取、加強最強模型的安全措施，不公開方法與確切的發現時間，並在商用與內部模型加上防護，避免模型幫人開發針對常用加密的新攻擊。

## Reuters 報導 NSA 正在考慮限制 AI 公司的密碼學研究

Reuters 引述兩名要求匿名的知情人士報導，NSA 正在權衡對 AI 公司的 AI 密碼學研究施加廣泛限制，可能的規定包括要求 AI 產業中做敏感密碼學工作的人取得政府安全許可、限制商用 AI 使用者找出演算法弱點，NSA 也在考慮要求 AI 破密的重大發現先讓 NSA 過目。報導引述消息來源說，Google、OpenAI 與 Anthropic「已經應 NSA 要求暫停」相關研究（"have already paused AI-powered cryptography research at the request of the NSA"）。Reuters 也說，無法確定這些提議是否會成為正式規定、又由哪個機關執行；NSA 與三家公司都沒有即時回應置評。

兩家公司的聲明則提到，「放慢正當研究，並不能阻止對手做出類似發現」（"slowing legitimate research will not prevent adversaries from making similar discoveries"），這句話是援引圖靈獎得主 Shafi Goldwasser 的觀點。

## 外界反應熱烈，但官方聲明沒有點名任何演算法

這份聲明在 Hacker News 引發大量討論。François Chollet 在 X 上寫「ECC（橢圓曲線密碼學）已被破解／削弱」（"ECC has been broken / weakened"），但這是他個人的看法，比兩家公司和政府的說法強烈得多，官方聲明都沒有點名任何演算法。Reuters 則報導，NSA 與美國科技公司稍早的宣布，促使 Google 與 Mozilla 加快轉向更先進加密的腳步。

本站認為，一般人目前不必恐慌，真正要升級加密的是網站、銀行與軟體業者；本站建議照常更新瀏覽器、手機系統與 App。
