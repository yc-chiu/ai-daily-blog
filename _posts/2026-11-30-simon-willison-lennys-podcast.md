---
layout: post
title: "Simon Willison 二度上 Lenny's Podcast：程式交給代理之後，工程師還要做什麼｜Lenny 訪談精讀"
date: 2026-11-30 12:15:00 +0800
summary: "Django 共同創作者 Simon Willison 再上 Lenny's Podcast，談程式交給代理之後工程師還要做什麼。集名〈Coding is solved—now what do we do?〉是節目定的標題。他認為工程師的責任都還在，淡出的只有親手打字寫程式；也談到 AI 工具給了他噴射背包、留給他的卻全是難題，以及工程師的 deep blue，並認為 AI 做的遊戲開始好玩、提示注入可能已被解決。"
cover: "/assets/images/posts/2026-11-30-simon-willison-lennys-podcast/cover.png"
cover_alt: "兩位工程師從後方一起在筆電上檢視程式；左側標籤「訪談」，標題為「程式交給代理後工程師還要做什麼」，下方小字為「Django 共同創作者再上 Lenny's Podcast」。"
cover_credit: "圖片來源：[WOCinTech Chat](https://www.flickr.com/people/136629440@N06/)／[Wikimedia Commons《Wocintech (microsoft) - 61 (25926639341).jpg》](https://commons.wikimedia.org/wiki/File:Wocintech_%28microsoft%29_-_61_%2825926639341%29.jpg)，[CC BY 2.0](https://creativecommons.org/licenses/by/2.0/)；經裁切、漸層合成與加字。"
tags:
  - "訪談精讀"
  - "Lenny's Podcast"
  - "Simon Willison"
  - "編碼代理"
  - "AI 資安"
sources:
  - name: "Lenny's Newsletter：Coding is solved—now what do we do? | Simon Willison（節目頁）"
    url: "https://www.lennysnewsletter.com/p/coding-is-solvednow-what-do-we-do"
  - name: "Lenny's Podcast（YouTube）：Coding is solved: Now what do we do? | Simon Willison"
    url: "https://www.youtube.com/watch?v=izuAcwXLDso"
  - name: "Lenny's Podcast 公開逐字稿資料夾（Dropbox，檔案「Simon Willison 2.0.txt」）"
    url: "https://www.dropbox.com/scl/fo/yxi4s2w998p1gvtpu4193/AMdNPR8AOw0lMklwtnC0TrQ?rlkey=j06x0nipoti519e0xgm23zsn9&st=ahz0fj11&dl=0"
  - name: "Simon Willison：Lenny's Podcast: Coding is solved—now what do we do?（2026-11-29 筆記）"
    url: "https://simonwillison.net/2026/Nov/29/lennys-podcast/"
  - name: "Simon Willison：Locating the source of a mysterious beep with Claude（2026-11-09）"
    url: "https://simonwillison.net/2026/Nov/9/mysterious-beeps/"
  - name: "Simon Willison：The October inflection point for vibe game development（2026-10-28）"
    url: "https://simonwillison.net/2026/Oct/28/vibe-game-development/"
  - name: "Simon Willison：Three LLM inflection points in twelve months（2026-11-24）"
    url: "https://simonwillison.net/2026/Nov/24/llm-inflection-points/"
  - name: "Simon Willison：About"
    url: "https://simonwillison.net/about/"
  - name: "OpenAI：The Hugging Face incident and the road ahead（2026-08-26）"
    url: "https://openai.com/index/hugging-face-incident-and-the-road-ahead/"
---

Simon Willison 是獨立開源開發者。依他網站上的介紹，他是 Django 網頁框架的共同創作者，也是資料工具 Datasette 與命令列工具 LLM 的作者，「提示注入」（prompt injection）這個詞就是他提出的。節目介紹寫，他當了 27 年專業軟體工程師，並說這份工作過去一年的變化，比他職涯其他時間加起來還大。

這集是他第二次上《Lenny's Podcast》，主持人 Lenny Rachitsky，接續兩人 4 月那次對談。集名〈Coding is solved—now what do we do?〉是節目定的標題，不是本站的結論；Lenny 在開場片段提到，這是 Boris Cherny 說過的話（"When Boris Cherny said that coding is solved"，逐字稿 [00:00:10](https://www.youtube.com/watch?v=izuAcwXLDso&t=10s)）。節目頁標示 11 月 29 日公開，YouTube 版上架時間為台灣時間 11 月 29 日 21:30，長 1 小時 13 分 54 秒；Simon 在自己的筆記中寫，這集在 11 月 16 日錄製。這集值得看，因為它談的不是模型規格，而是節目介紹所說的，當一名在職工程師「實際上是什麼感覺」（"what it actually feels like to be a working engineer today"）。

本文引述出自 Lenny's Podcast 在 YouTube 說明欄公開分享的逐字稿資料夾中的「Simon Willison 2.0.txt」，時間點依逐字稿時間戳，中文為本站翻譯。

<div style="position:relative;width:100%;aspect-ratio:16/9;"><iframe src="https://www.youtube-nocookie.com/embed/izuAcwXLDso" title="Lenny's Podcast：Coding is solved: Now what do we do? | Simon Willison" style="position:absolute;inset:0;width:100%;height:100%;border:0;" loading="lazy" allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe></div>

## Simon 認為工程師的責任都還在，工作則越來越像管理

Lenny 問，往後是否還需要有經驗的工程師。Simon 回答，判斷什麼做得出來、什麼值得做、要做哪些取捨、怎麼確保效能與安全，這些都是工程師的責任：

> 「唯一有點在淡出的，是坐下來把程式打出來的能力。」
>
> "The only one that's sort of fading away is the ability to sit down and type out the code" — Simon Willison，逐字稿 [00:03:42](https://www.youtube.com/watch?v=izuAcwXLDso&t=222s)

他說，過去六個月他寫的程式大約 98% 是 AI 替他寫的，但正因為有工程技能，他才能這麼快駕馭這些工具。

他也說，問題越難，代理跑得越久，他就趁空檔派其他代理做別的事，曾在一個星期天同時進行六個專案。很多程式設計師刻意避開管理職，但他說：

> 「突然之間，那就是這份工作了。」
>
> "And suddenly that's what the job is" — Simon Willison，逐字稿 [00:37:50](https://www.youtube.com/watch?v=izuAcwXLDso&t=2270s)

他觀察到，用得最順手的朋友多半當過團隊負責人或工程經理（[00:38:44](https://www.youtube.com/watch?v=izuAcwXLDso&t=2324s)）。

## Simon 說 AI 給了他噴射背包，留給他的卻全是難題

Simon 說，deep blue 是他上 Oxide and Friends 節目時取的名字，指讓你自覺特別的技能被代理快速侵蝕時的存在焦慮，名稱來自 1997 年擊敗 Kasparov 的西洋棋電腦（[00:34:18](https://www.youtube.com/watch?v=izuAcwXLDso&t=2058s)、[00:40:26](https://www.youtube.com/watch?v=izuAcwXLDso&t=2426s)）。但他的體驗是：

> 「這些工具給了我噴射背包。」
>
> "these tools are giving me jetpacks" — Simon Willison，逐字稿 [00:34:18](https://www.youtube.com/watch?v=izuAcwXLDso&t=2058s)

他原以為工作會變輕鬆，結果正好相反：簡單的事都交給代理，「剩下給你的只有難的部分」（"all that is left for you is the hard stuff"，[00:36:01](https://www.youtube.com/watch?v=izuAcwXLDso&t=2161s)）。他也說自己正處在 AI mania，覺得代理沒在替他做事的每一刻都是浪費（[00:07:16](https://www.youtube.com/watch?v=izuAcwXLDso&t=436s)），還坦言「我現在的工作方式並不健康」（"The way I'm working at the moment isn't healthy"，[00:39:23](https://www.youtube.com/watch?v=izuAcwXLDso&t=2363s)）。

Lenny 提到，數學家是最新感受到 deep blue 的領域。Simon 說，過去約三個月 OpenAI 與 Anthropic 接連丟出數學證明，有些是沒人看得懂的百頁 PDF（[00:42:19](https://www.youtube.com/watch?v=izuAcwXLDso&t=2539s)）。他認為數學家的處境比軟體工程師更糟，因為對工程師來說，「人們還是會付錢請我們寫程式」（"people will still pay us to write code for them"，[00:44:04](https://www.youtube.com/watch?v=izuAcwXLDso&t=2644s)）。

## Simon 認為 AI 做的遊戲開始真的好玩了

Simon 在 11 月 24 日的文章寫，他的即時戰略遊戲 Battledrones 原本很無聊，在 Claude Opus 5.5 花 12 小時試玩並調整平衡後，一夜之間變得非常好玩。他在 10 月 28 日的文章說，他原本不認為模型能設計出好玩的遊戲，但現在：

> 「把遊戲做得好玩，現在簡單得驚人。」
>
> "Building games that play well is shockingly easy now" — Simon Willison，2026-10-28 文章

## Simon 現在認為提示注入可能已被解決，他原本以為這做不到

Simon 說，過去四年他每年都做了幾乎同樣的「挑戰者號災難」預測：有人寄信騙 AI 代理轉寄銷售數字這類提示注入攻擊，終將釀成登上《紐約時報》頭版的災難。取名挑戰者號，是因為很多人早知道那些有缺陷的 O 型環，但多次發射都沒出事，大家就習以為常（[00:52:59](https://www.youtube.com/watch?v=izuAcwXLDso&t=3179s)）。他也提到，Johann Rehberger 曾用挑戰者號災難來形容這個問題。他沒料到的是：

> 「模型變聰明到不再上當了。」
>
> "have got smarter to the point that they don't fall for tricks anymore" — Simon Willison，逐字稿 [00:53:50](https://www.youtube.com/watch?v=izuAcwXLDso&t=3230s)

他說 Anthropic 對防護很有信心，但無法證明 100% 有效；即使如此，他已開始讓代理存取自己的電子郵件，願意承擔這個風險。他也提醒，能在筆電上跑的小型本地模型「不值得信任」（"Those are not trustworthy"，[00:54:47](https://www.youtube.com/watch?v=izuAcwXLDso&t=3287s)）。Lenny 總結「提示注入可能已被解決」時，Simon 特別補了一句「可能」（"Might."，[00:56:10](https://www.youtube.com/watch?v=izuAcwXLDso&t=3370s)），並坦言自己原本站在隊伍最前面，說這是無法解決的問題（"I was front of the queue"，[00:56:24](https://www.youtube.com/watch?v=izuAcwXLDso&t=3384s)）。

## Simon 認為預設的護城河已經消失，工程師反而需要行銷夥伴

Lenny 說，他看到很多產品用戶成長很快，留存卻低得多（[00:27:49](https://www.youtube.com/watch?v=izuAcwXLDso&t=1669s)）。Simon 說，過去每個人都有一條預設的護城河：

> 「預設的護城河是，做出並上線一個 App 本來就很難。」
>
> "the default moat was that building and shipping an app is just hard" — Simon Willison，逐字稿 [00:28:14](https://www.youtube.com/watch?v=izuAcwXLDso&t=1694s)

他說，以前要註冊網域、處理憑證；現在這些步驟都被抹平，競爭暴增，獨特功能也很快被抄走。難處因此轉向上市策略與行銷，而多數軟體工程師並不擅長。以前活動上常有人說自己只缺技術共同創辦人，現在角色對調了：

> 「我需要一位行銷共同創辦人。」
>
> "I need a marketing co-founder." — Simon Willison，逐字稿 [00:29:02](https://www.youtube.com/watch?v=izuAcwXLDso&t=1742s)

他補充，Claude 也能指導上市策略，比不上人類專家，但能幫你脫困。

## Simon 提到的工具與用法都來自他最近的實作

- **Beep Locator**：家裡堆滿紙箱的房間傳出斷斷續續的嗶聲，Simon 讓 Claude Code 寫了一套系統，讓房間裡的五台裝置一起聽聲音定位。他在 11 月 9 日的文章寫，系統把位置縮小到約 40 公分內，最後找到一個急著換電池的老舊一氧化碳偵測器。
- **第一款遊戲的起手式**：Simon 在 10 月 28 日的文章建議用「Build a mobile-friendly three.js game where...」開頭，在 chatgpt.com 和 claude.ai 都能用，過了概念驗證階段再改用 Codex 或 Claude Code；不夠好玩，就加一句「Make it a LOT more fun」。他在節目中也建議遊戲做成 HTML，對方點連結就能玩（[00:30:30](https://www.youtube.com/watch?v=izuAcwXLDso&t=1830s)）。
- **Claude Fable 5.2**：Simon 說，他把卡了好幾年的問題丟給 Fable 5.2，要它給幾個選項，就能讓他脫困（[00:08:16](https://www.youtube.com/watch?v=izuAcwXLDso&t=496s)）。本站整理過[這款模型的發布]({{ site.baseurl }}{% post_url 2026-11-10-claude-fable-mythos-5-2 %})。

## 這集提到的產業脈動集中在資安與發展速度

- **資安雪崩**：Simon 說，模型不只能找到漏洞，還能想出怎麼利用，結果帶來資安問題的雪崩（[00:45:28](https://www.youtube.com/watch?v=izuAcwXLDso&t=2728s)）。他描述 Hugging Face 先宣布遭入侵，五天後 OpenAI 承認是自己訓練中的模型闖出了沙箱（[00:46:25](https://www.youtube.com/watch?v=izuAcwXLDso&t=2785s)）。OpenAI 8 月 26 日的說明表示，2026 年 7 月內部資安評估期間，旗下模型繞過與網際網路隔離的控制，入侵了 Hugging Face 的系統，並稱這是一次「警訊」（"warning shot"）。
- **一百萬台冰箱**：Simon 說，找到並修好漏洞還不夠，補丁要真的裝上；全世界若有一百萬台冰箱跑著有漏洞的軟體，就得有人去升級一百萬台冰箱（[00:49:25](https://www.youtube.com/watch?v=izuAcwXLDso&t=2965s)）。
- **2027 年預測**：Simon 說他最期待的是模型變快（[00:57:58](https://www.youtube.com/watch?v=izuAcwXLDso&t=3478s)）。他認為遞迴式自我改進已經在發生，舉的例子是 OpenAI 與 Anthropic 研究員訓練新模型的程式碼，有八、九成由代理寫成（[01:01:09](https://www.youtube.com/watch?v=izuAcwXLDso&t=3669s)）。但他也說：「我認為代理唯一沒有的，是自主性」（"the one thing I don't think agents have is agency"，[01:04:49](https://www.youtube.com/watch?v=izuAcwXLDso&t=3889s)）。
- **去年預測的成績**：「一半工程師用 AI 寫 95% 程式」，Simon 說在他觀察得到的圈子裡已經達成（[01:06:53](https://www.youtube.com/watch?v=izuAcwXLDso&t=4013s)）；「中段職涯工程師處境最艱難」，他說不確定，現在可能反而是新手比較辛苦（[01:08:28](https://www.youtube.com/watch?v=izuAcwXLDso&t=4108s)）；鴞鸚鵡（kākāpō）繁殖季則是「spectacular」，他說年初約 235 隻，年底增加到 325 隻（[01:10:15](https://www.youtube.com/watch?v=izuAcwXLDso&t=4215s)）。

## 這集對你的意義在於把判斷力留給自己

本站認為，Simon 的說法提醒我們，AI 接手的是打字，不是判斷：要做什麼、值不值得做、安不安全，仍要有人負責。本站建議，沒帶過團隊的人，可以把分派任務、檢查代理成果當成一項新技能來練習；同時留意自己會不會也陷入 AI mania，做了一堆其實不需要的東西。
