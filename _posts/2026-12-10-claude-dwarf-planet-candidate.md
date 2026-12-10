---
layout: post
title: "博士生用 Claude 搜尋公開資料，找到矮行星候選 TESS TNO-2：作者自己公布耗時不到五小時，尚待正式認定"
date: 2026-12-10 10:12:00 +0800
summary: "Anthropic 官網刊出多倫多大學博士生 Nolan Koblischke 的第一人稱自述：他讓 Claude 在公開的 TESS 望遠鏡資料中搜尋，得到矮行星候選 TESS TNO-2。作者自己公布耗時不到五小時；聯絡專家、交叉確認並送交小行星中心的是他，天體目前只是候選。"
cover: "/assets/images/posts/2026-12-10-claude-dwarf-planet-candidate/cover.png"
cover_alt: "Subaru 望遠鏡 2019 年影像中，十字標記圈出矮行星候選天體所在的亮點；左側標題寫博士生用 Claude 翻公開天文資料找到矮行星候選。"
cover_credit: "圖片來源：[Anthropic〈A new dwarf planet, hidden in public data〉](https://www.anthropic.com/research/new-dwarf-planet-hidden-in-public-data)文中的 Subaru 確認影像，用於新聞報導；經裁切、漸層合成與加字。"
tags:
  - "Anthropic"
  - "Claude"
  - "矮行星"
  - "TESS TNO-2"
  - "天文學"
sources:
  - name: "Anthropic：Using Claude to find a new dwarf planet candidate in public telescope data（Nolan Koblischke 第一人稱自述）"
    url: "https://www.anthropic.com/research/new-dwarf-planet-hidden-in-public-data"
  - name: "Scientific American：Astronomer discovers new dwarf planet with Anthropic’s Claude"
    url: "https://www.scientificamerican.com/article/astronomer-discovers-new-dwarf-planet-with-anthropics-claude/"
  - name: "The Guardian：New dwarf planet identified beyond Neptune – with a little help from AI"
    url: "https://www.theguardian.com/science/2026/dec/09/dwarf-planet-discovered-tess-tno-2-ai"
  - name: "arXiv：Eleven Trans-Neptunian Objects and Eight Candidates Discovered by TESS（MIT 團隊預印本）"
    url: "https://arxiv.org/abs/2611.18452"
---

Anthropic 官網刊出一篇標示 2026 年 12 月 8 日的研究文章，由多倫多大學天文物理博士生 Nolan Koblischke 以第一人稱自述：他用 Claude 在公開的 TESS 望遠鏡資料中，找到矮行星候選 TESS TNO-2。這個天體目前只是「候選」，還沒有被正式認定。Koblischke 說，他已把測量資料送交小行星中心（Minor Planet Center），但本站查閱的來源裡，沒有看到小行星中心的認定公告。

## Koblischke 說他的提示很直接：先找第九行星，找不到就找新的矮行星候選

Koblischke 在文章中說，Claude Fable 5.2 這款模型在 11 月初推出後，他照慣例拿新模型試幾個高難度的天文問題，其中一個是找出第九行星。提示的結尾還補了一句：至少在過程中，可以找一個夠亮的新矮行星候選。他也引用自己對 Claude 說的話：「這聽起來很難，因為它確實很難」（"This may sound tough, that's because it is"）。

## 據他的說明，Claude 自己寫了搜尋軟體，並在不到五小時內給出候選

Koblischke 說，Claude 先寫了一套「shift and stack」軟體。這類天體太暗，單張影像看不到，所以要依天體可能的移動路徑，把每張影像位移後再疊加，讓微弱的光落在同一批像素上。他寫道，Claude 花在扣除星光上的力氣，比其他任何步驟都多，還用植入真實影像的假天體做測試。Claude 也選了搜尋區域：銀河帶北部，他說那是少數仍可能藏著矮行星的地方。每片天區，Claude 最多嘗試 25,000 條路徑。

Koblischke 寫道，Claude 「不到五小時」（"In just under five hours"）就找到一個異常明亮的候選。這個時間是作者自己公布，本站沒有找到第三方的計時紀錄。

## Claude 在多批資料中重複找到它，但聯絡專家、交叉確認與送交的是 Koblischke

Koblischke 說，單次偵測不夠，因為嘗試這麼多路徑，一定會出現看似可信的假訊號，真正的天體必須在不同位置被反覆看到。他寫道，Claude 先在 2019 年 12 月的 TESS 視野看到它，又在 2022、2023 年的 TESS 影像、Zwicky Transient Facility，以及 2010 到 2014 年的 Pan-STARRS 影像中找到。

接著由他聯絡 Matt Holman 與 Mario Jurić 兩位專家。Koblischke 說，Jurić 建議去查其他資料庫，結果在日本 Subaru 望遠鏡的影像裡，這個天體就在預測位置。他強調，他與 Claude 沒有用這張影像計算軌道，因此這是當時最有力的證據。他在 Holman 的鼓勵下，把測量資料送交小行星中心。

據 Scientific American 報導，Koblischke 為了排除大型語言模型的幻覺，才去找其他天文學家。報導引述他說：「既然這些望遠鏡拍到了這個天體，我就知道它是真的」，「我知道這不只是程式錯誤」（"I knew it wasn't just a code error"）。

## MIT 團隊獨立列出同一個天體，合併資料後軌道更精確

Te Han 等 MIT 研究者在 arXiv 預印本（頁面標示 2026 年 11 月 13 日提交）中，宣稱用 TESS 影像盲搜找到 11 個新的海王星外天體，TESS TNO-2 是其中最大的一個。論文寫道，直徑 520 至 1300 公里是假設反照率 0.04 到 0.25 的示意範圍，「不是測量到的大小區間」（"not a measured size interval"）；反照率取 0.08 時約 910 公里。論文致謝也說，作者使用 Claude Opus 5.5、Fable 5.2 與 Codex 上的 GPT-6 Astra，協助分析程式、圖表與稿件，並由作者審閱結果、對內容負責。Koblischke 則說，MIT 團隊並沒有讓 AI 主導搜尋。

Koblischke 說，他手上有 Subaru 與 Isaac Newton Telescope 的五筆觀測是 MIT 團隊沒有的，合併後軌道擬合的精度約為對方原始結果的四倍，團隊因此邀請他成為共同作者。本站查閱時，arXiv 頁面仍只有第一版，作者欄為原本的五位。

## 它的大小仍取決於反照率，目前也還只是候選

Koblischke 估計直徑 700 到 900 公里，約為冥王星的三分之一，實際數字要看表面反射多少光。他向 Scientific American 說：「我們確定知道它有多亮」，但亮度對應的大小「取決於物體反射多少光，而這是未知數」（"which is an unknown"）。報導說，Koblischke 與 MIT 天文學家希望用電波望遠鏡的新觀測，進一步確定大小。

本站認為，這則消息值得看的不是「五小時」這個數字，而是分工：照 Koblischke 的說法，Claude 負責寫程式與大量嘗試，人負責找專家、用沒參與計算的影像交叉確認，再送交認定機構。在正式認定前，稱它「候選」才準確。
