---
layout: post
title: "Earendil 推出 Pi Roam 公開 alpha：跑在自己機器上、多人依角色共用的「代理作業系統」，同日宣布 2,500 萬美元種子輪"
date: 2026-12-22 08:49:34 +0800
summary: "Pi 背後的 Earendil 推出 Pi Roam 公開 alpha，官方稱它為「給代理用的小型作業系統」。它跑在使用者自己控制的機器上，多人可依 Viewer 到 Admin 的角色共用，所有功能都做成外掛，代理也能自己寫外掛。官方說明目前還沒有沙盒，代理對它所在的機器有完整權限。同一天，Balderton 宣布參與 Earendil 的 2,500 萬美元種子輪。"
cover: "/assets/images/posts/2026-12-22-earendil-pi-roam/cover.png"
cover_alt: "深色封面，左側寫著「Pi Roam 登場／代理作業系統」，右側是 Pi Roam 桌面程式裡代理打造的 3D 列印外掛，顯示彩色方塊組成的 Pi logo 模型與尺寸滑桿。"
cover_credit: "封面圖取自 Earendil 官方公告〈Pi Goes Roaming〉（earendil.com/posts/pi-roam/）的截圖「A 3D printing plugin the agent built in Roam.」，用於新聞報導，經裁切、漸層合成與加字。"
tags:
  - "Earendil"
  - "Pi Roam"
  - "Pi"
  - "AI 代理"
  - "開源"
sources:
  - name: "Earendil：Pi Goes Roaming"
    url: "https://earendil.com/posts/pi-roam/"
  - name: "Pi：Pi Roam 產品頁"
    url: "https://pi.dev/roam"
  - name: "Pi 官方文件：Pi Roam"
    url: "https://docs.earendil.com/pi/latest/roam"
  - name: "Balderton Capital：Earendil raises $25M in seed funding to give people more agency over AI"
    url: "https://www.balderton.com/news/earendil-raises-25m-in-seed-funding-to-give-people-more-agency-over-ai/"
  - name: "GitHub：earendil-works/pi（含 apps/roam 與 MIT 授權檔）"
    url: "https://github.com/earendil-works/pi"
  - name: "TechCrunch：Earendil releases Pi Roam, an open source agentic operating system"
    url: "https://techcrunch.com/2026/12/21/earendil-releases-pi-roam-an-open-source-agentic-operating-system/"
---

Earendil 發布了 Pi Roam 的公開 alpha 版，官方公告〈Pi Goes Roaming〉標示日期為 2026 年 12 月 21 日。同一天，投資機構 Balderton 宣布參與 Earendil 的 2,500 萬美元種子輪。Pi Roam 延續 Pi 的設計，但官方說它「是完全不同的產品體驗」（"a different product experience altogether"）。

## 官方把 Pi Roam 稱為「給代理用的小型作業系統」

官方公告請讀者這樣理解 Pi Roam：「可以把 Pi Roam 想成給代理用的小型作業系統」（"Think of Pi Roam as a small operating system for agents."）。它跑在使用者自己控制的機器上，附有桌面程式可以連線，也能直接用網頁瀏覽器開啟，並邀請其他人一起使用。官方文件則稱它是 Earendil 的「實驗性代理作業系統與平台」（"an experimental agentic operating system and platform"）。

官方列出三個基礎。第一是資料由自己掌控：對話、文件與憑證都留在自己的機器上，「而不是別人的雲端」（"not in someone else's cloud"）。第二是不只一個人：同事可以被邀進一個寫程式的工作階段或整個專案，每個人可以有細分的角色。第三是不只寫程式：官方希望 Pi Roam 成為寫程式以外的代理互動的家。

## 多人共用時，每個人可以拿到 Viewer 到 Admin 的不同角色

產品頁說，每個人都能看到為自己客製的畫面，並擁有特定角色，「從 Viewer 到 Admin」（"from Viewers to Admins"），「每個人都能做你允許的事，不能做更多」（"Everyone can do what you allow, and nothing more"）。官方文件列出的角色共有四種：Viewer、Participant、Editor 與 Admin。官方也強調網頁路線的好處：只要有瀏覽器就能使用，邀請別人時傳一個連結，對方幾秒內就能加入，甚至不需要帳號。

## 所有功能都做成外掛，代理也能自己寫外掛

官方說，Pi Roam 開箱即用時是一個寫程式代理，但裡面的一切都建立在外掛上，連寫程式代理本身也是。外掛可以是任何東西：「一個問題追蹤器、一個行事曆、一份閱讀清單、一個植物追蹤器，或任何其他東西」（"an issue tracker, a calendar, a reading list, a plant tracker, or really anything else"）。代理能寫這些外掛，官方說這種體驗「沒有限制」（"there are no limits to that experience"）。公告附了一張截圖，圖說是「代理在 Roam 裡打造的 3D 列印外掛」（"A 3D printing plugin the agent built in Roam."）。官方也舉例，使用者可以在工作階段中請它做一個看板（Kanban board），之後用這個看板來調度 Roam。

## Pi Roam 建立在 Pi 之上，但不會取代 Pi CLI

Pi 是在終端機裡使用的寫程式代理。官方說，它以極簡、節省 token、可以改成自己的樣子而受到喜愛。本站曾在[圖解 agent harness]({{ site.baseurl }}{% post_url 2026-12-01-agent-harness-visual-guide %})介紹過 Pi 這類工具如何把模型變成代理。Balderton 形容 Pi 是「開源的代理 harness」（"an open-source agent harness"），並說 Adobe、Cloudflare、GitHub、NVIDIA、Shopify 與 Vercel 等公司已經在使用；Balderton 也寫道，Earendil 由 Armin Ronacher 與 Colin Hanna 在 2025 年創立。

官方列出 Pi 家族目前有四個成員：底層函式庫 Pi AI、讓代理在當機後仍能繼續運作的 Pi Durable、終端機寫程式代理 Pi CLI，以及建立在 Durable 與 Chord 之上的新代理平台 Pi Roam。官方說，Pi Roam 不會取代 Pi CLI，兩者目前也還沒有完全對應，Roam 也還沒有好用的終端機介面。

## 目前還沒有沙盒，代理對它所在的機器有完整權限

官方寫明，Pi Roam 是 alpha 版，還缺少一些功能，而沙盒就在待推出的清單上。官方的原話是：「我們還沒有提供沙盒。代理對它所在的機器有完整權限，就像 CLI 裡你熟悉的 yolo 模式。」（"We don't ship sandboxing yet. Agents run with full access to the machines they work on, the same yolo mode you know from the CLI."）官方補充，角色決定代理能對 Roam 裡的東西做什麼，而不是它能在 shell 裡做什麼，並說沙盒之後會推出。另外，Windows 版仍是實驗性質，Linux 還沒有桌面程式，但可以用網頁版。

至於授權，Balderton 稱 Pi Roam 是「開源的作業系統」（"an open-source operating system"）。它的原始碼放在公開的 GitHub 儲存庫 earendil-works/pi 的 apps/roam 目錄下，儲存庫根目錄附有 MIT 授權檔。

## Earendil 同日宣布 2,500 萬美元種子輪

Balderton 的公告標示日期為 2026 年 12 月 21 日，寫道它參與了 Earendil 的 2,500 萬美元種子輪，「與 USV 和 Accel 一起」（"alongside USV and Accel"）。Balderton 合夥人 Daniel Waterhouse 說，他們很高興支持這個團隊，打造「由人而不是平台擁有自己的 AI」（"people, not platforms, own their AI"）的未來。TechCrunch 報導，這輪種子輪由 USV、Accel 與 Balderton 領投，資金將讓公司擴編團隊，並圍繞自家開源軟體建立事業。

本站認為，Pi Roam 的想法是讓代理不只幫人寫程式，還能替一群人做出當下需要的工具，而且這些工具和資料都留在自己的機器上。不過它仍是 alpha 版，代理對機器有完整權限，想試用的人最好先在不放重要資料的機器上使用。
