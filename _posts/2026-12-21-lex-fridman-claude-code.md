---
layout: post
title: "Claude Code 作者 Boris Cherny 說，Claude Code 約一年來 100% 由 Claude 撰寫：他覺得今年 2 月左右起 Claude 寫得比自己好，也說自動化愈多、工作愈多｜Lex Fridman 訪談精讀"
date: 2026-12-21 16:58:00 +0800
summary: "Lex Fridman Podcast 第 507 集專訪 Anthropic 的 Claude Code 作者 Boris Cherny 與 Claude 平台工程負責人 Katelyn Lesse。Boris 說 Claude Code 約一年來 100% 由 Claude 撰寫，今年 2 月左右起他覺得 Claude 寫的程式比自己寫的好；Katelyn 說他們已逐步取消傳統程式面試，改為測試應徵者與模型協作解決問題的能力。兩人都是 Anthropic 員工，談的是自家產品與團隊的做法。"
cover: "/assets/images/posts/2026-12-21-lex-fridman-claude-code/cover.png"
cover_alt: "右側是一位留鬍子的受訪者的特寫，看向畫面右方；左上角珊瑚色標籤「訪談精讀」，標題兩行為「Claude Code」「100% 由 Claude 寫」，出處行為「Lex Fridman Podcast #507 專訪（作者稱約一年來）」，左下角為「AI 每日快報」。"
cover_credit: "圖片來源：[Lex Fridman Podcast #507 節目頁](https://lexfridman.com/boris-cherny-katelyn-lesse/)的縮圖，用於新聞報導；經裁切、漸層合成與加字。"
tags:
  - "訪談精讀"
  - "Lex Fridman"
  - "Claude Code"
  - "Anthropic"
  - "AI 代理"
sources:
  - name: "Lex Fridman：Transcript for Anthropic, Claude, Claude Code, AI Agents & the Future of Programming | Lex Fridman Podcast #507"
    url: "https://lexfridman.com/boris-cherny-katelyn-lesse-transcript"
  - name: "Lex Fridman Podcast：#507 – Anthropic, Claude, Claude Code, AI Agents & the Future of Programming"
    url: "https://lexfridman.com/boris-cherny-katelyn-lesse/"
  - name: "Lex Fridman（YouTube）：Anthropic, Claude, Claude Code, AI Agents & the Future of Programming | Lex Fridman Podcast #507"
    url: "https://www.youtube.com/watch?v=Ghu6Od2nCuA"
---

Lex Fridman Podcast 第 507 集邀請了兩位 Anthropic 工程師：Claude Code 的作者暨負責人 Boris Cherny，以及 Claude 平台工程負責人 Katelyn Lesse。這集在 YouTube 上長約 2 小時 34 分。這段對談值得聽，因為兩人直接描述了自家團隊的工程師現在怎麼工作：程式由誰寫、審查由誰做、面試考什麼，以及自動化之後工作量為什麼沒有變少。兩人都是 Anthropic 員工，談的是自家產品與團隊的做法，以下引述都是他們的說法。

本文引述皆出自 Lex Fridman 官方人工逐字稿，中文為本站翻譯。

<div style="position:relative;width:100%;aspect-ratio:16/9;"><iframe src="https://www.youtube-nocookie.com/embed/Ghu6Od2nCuA" title="Lex Fridman Podcast #507：Anthropic, Claude, Claude Code, AI Agents &amp; the Future of Programming" style="position:absolute;inset:0;width:100%;height:100%;border:0;" loading="lazy" allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe></div>

## Boris 說 Claude Code 約一年來 100% 由 Claude 撰寫

Lex 提到，他在 10 月看到一個說法，說 Claude 撰寫了 Claude Code 約 90% 的程式碼，並問 Boris 現在的狀況如何。Boris 回答：

> 「其實大約一年來都是 100%。」
>
> "It’s actually been 100% for about a year." — Boris Cherny，Lex Fridman 官方逐字稿

他說，他們當時只是想把最後那 10% 的歸屬弄清楚，好讓說法準確。Boris 也描述自己的轉變：2025 年底 Opus 4.5 推出時，他大部分寫程式的時間還在用 IDE，後來有一陣子發現自己大約一個月沒打開 IDE，因為所有程式都交給 Claude。他說，以前的流程是 Claude 寫大約九成，最後一成由他進 IDE 手動調整，因為他很在乎程式碼，不放心全部交給 Claude。

## Boris 說今年 2 月左右起，Claude 寫的程式比他自己寫的好

Boris 接著說，過去一年 Claude 產出的程式愈來愈好：

> 「它寫的東西幾乎每一樣，都比我會寫出來的更好。那大約是今年 2 月左右的事。」
>
> "for pretty much anything it writes, it’s better than what I would have written. That happened maybe February of this year or something." — Boris Cherny，Lex Fridman 官方逐字稿

Lex 問他，放下親手寫程式這門技藝是什麼感覺。Boris 說，程式對他來說是一種自我表達的方式，就像散文或其他藝術形式一樣有美感；但當他們不再親手寫程式之後，他並沒有想念親手寫程式。他說，他原本以為會想念，結果並沒有，可能是因為他玩得很開心：現在他有了點子就能做出來，限制他的是他能想出多少點子，而以前限制他的是他打字的速度。

他也承認，這種轉變讓人有失落感。他說，這種感覺是真實的，既有悲傷的空間，也有興奮的空間，兩者同時成立；在 Claude Code 團隊裡，兩種工程師都有。

## 工程師的工作重心轉向想點子、做新功能

Boris 說，工程工作的某些部分已經完全自動化，例如程式碼審查，以及審查之後決定這項變更該不該合併。維護程式碼這部分還沒有完全自動化，但他們正在往那個方向前進。他說：

> 「我們還沒有真正自動化的，是打造新功能、想出新點子，而這剛好也是我覺得最有趣的事，也是模型最不擅長的事。」
>
> "The thing that we haven’t really automated yet is building new features, coming up with new ideas, and that also happens to be the thing that’s the most fun for me, and the thing that the model was the worst at." — Boris Cherny，Lex Fridman 官方逐字稿

他說，所以這就是工程師現在花時間的地方。他也說，在 Anthropic，一位工程師現在做的工作，大約相當於幾年前十位或一百位工程師的工作量；這是他對自家公司的描述。

Katelyn 則從團隊的角度描述變化。她說，以前工程師很討厭同時接一個以上的專案，但現在每位工程師大概會同時參與好幾個專案；一個五人工程團隊，任何時候可能同時有十個、二十個專案在進行。她也提到，有些事情仍然需要同樣長的實際時間，例如安全地把一項變更推出到系統上。

## Katelyn 說他們已逐步取消程式面試，改測與模型協作解題的能力

Lex 問，過去幾個月招聘有什麼改變，還會不會做程式面試。Katelyn 先回答「不會」，接著說：

> 「我們已經逐步取消了程式面試，取而代之的是要能證明……他們已經很擅長和模型合作解決問題。我們現在測試的就是這件事。」
>
> "We have phased out coding interviews, which we replaced with just being able to show that" — Katelyn Lesse，Lex Fridman 官方逐字稿

她說，他們其實正在嘗試幾種不同的面試形式，因為目前還不清楚要怎麼看出一個人有沒有這種能力。她舉例，可能是拿某個系統，和 Claude 一起修正其中的問題；也可能是從零開始，用 Claude 做出有趣又有企圖心的東西，並且能解釋它為什麼這樣運作、能做些什麼。

談到給年輕人的建議，Katelyn 說，理解至少比自己實際工作低一層的抽象層級，一直都很有價值。Boris 則說，他沒有讀電腦科學，而是讀經濟學，後來輟學創業；他認為各種人都有空間，工具和做法變了，但路徑大致還是一樣。

## Boris 說他自動化得愈多，工作反而愈多

談到自動化自己的工作，Boris 說，工程師和其他工作不同的地方，就是他們會做自動化。他說，即使在 Claude 出現之前，他也會把重複的程式碼審查意見寫成 lint 規則，讓系統自動偵測。接著他說：

> 「但結果很奇怪，工作反而愈來愈多，而且我自動化得愈多，工作就愈多。」
>
> "But it turns out weirdly enough that there’s more and more work, and the more that I automate, the more work there is." — Boris Cherny，Lex Fridman 官方逐字稿

他說，他一直在思考這件奇怪的事：一方面他們自動化得更多，另一方面又有更多工作出現。Lex 問，這是否是宇宙的基本定律。Boris 回答，這可能就像探索一片前沿，你愈探索，描述這片前沿的那條線就愈長。

對於擔心未來的軟體工程師，Boris 建議「使用所有工具」（"Use all the tools."）。他說，忽視正在發生的事，並不會讓人想清楚這件事；學會使用工具之後，會覺得好一點，也更能掌握自己的方向。

## Boris 用書和馬鞍比喻 harness，並說魔法至少八成來自模型

Lex 請 Boris 說明 harness 和模型的差別。Boris 說，如果模型像一個故事，harness 就像一本書、像書頁；如果模型像一匹馬，harness 就像馬鞍。他說，harness 就是你和模型互動的方式，裡面包括介面和權限系統等。他也說，模型變好之後，他們會從 harness 裡刪掉一些東西，因為模型不再需要那些提示或專用工具。

Lex 問，寫程式體驗的魔法有多少來自 harness、多少來自模型。Boris 回答：

> 「我認為至少八成來自模型。」
>
> "I think it’s like eighty percent model at least." — Boris Cherny，Lex Fridman 官方逐字稿

Katelyn 說，Claude Code 是建立在 API 之上的一種 harness，而醫療、法律等領域的軟體，也都在 API 之上建立了某種 harness，於是形成了整個 harness engineering 領域。她說，做出好的 harness 對良好的使用者體驗至關重要，但她也認為很多魔法來自模型本身夠優秀。想先了解 harness 是什麼，可以參考本站先前的[圖解文章]({{ site.baseurl }}{% post_url 2026-12-01-agent-harness-visual-guide %})。

## 對你的意義在於分清楚誰在說，以及說的是誰的經驗

本站認為，這集最值得帶走的是兩位工程師對工作變化的描述：寫程式和審查交給模型之後，人的重心轉向想點子、做新功能，面試也開始考和模型合作的能力。這些都是 Anthropic 工程師描述自家團隊的經驗，不代表所有公司或所有工程師都是如此。本站建議，讀者可以把這些說法當作一種參考，再對照自己的工作情境來判斷。
