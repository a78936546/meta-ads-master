# 廣告大師 Meta Ads Master

一個給 [Claude Code](https://claude.com/claude-code) 用的 Skill，把 Meta 廣告（Facebook / Instagram Ads）的代操知識打包成可以直接查用的策略顧問。

繁體中文、台灣用語，內容依 **2026 年**的 Meta 平台現況撰寫。

## 這個 Skill 能做什麼

它不串接 Meta 廣告 API，不會幫你在後台按按鈕。它的價值是「腦袋」：

- **策略規劃** — campaign 該開幾個、預算怎麼分、ABO 還是 CBO
- **成效診斷** — ROAS 掉了、CPA 變貴，照四層 SOP 排查真正的病因
- **數字翻譯** — 貼一張後台截圖或一串數字，判斷健康狀況並解釋成白話
- **素材與文案建議** — hook rate 判準、測試配比、創意疲乏的預警訊號

設計上刻意偏向「先給判斷，再給步驟」，而不是丟一篇教科書。

## 內容架構

`SKILL.md` 只放大原則和查閱索引，實際數字與 SOP 分在 `references/` 底下，依主題按需載入：

| 檔案 | 主題 |
|---|---|
| `campaign-structure.md` | Campaign／Ad set 架構、ABO vs CBO、學習期與結構的關係 |
| `audience-targeting.md` | Advantage+ Audience、興趣定向的退場、排除名單 |
| `budget-scaling.md` | 學習期門檻、日預算怎麼抓、垂直／水平擴量節奏 |
| `creative-testing.md` | Hook rate 基準、60/30/10 測試配比、創意疲乏、UGC |
| `advantage-shopping.md` | 電商：Advantage+ Shopping Campaigns、CAPI、排除名單 |
| `lead-gen-coaching.md` | 服務型：招生、教練、顧問的名單開發邏輯 |
| `troubleshooting-diagnosis.md` | 成效變差的四層排查 SOP、後台操作路徑 |

## 幾個內容重點

- **興趣定向的時代結束了。** 2026 年 1 月 15 日起 Meta 棄用 interest stacking，細節定向現在只是「建議」不是篩選條件。8-9 成的帳戶用 Advantage+ Audience 表現優於手動挑興趣。
- **素材才是新的定向。** 決定廣告投給誰看的是素材本身傳遞的訊號，不是你勾的受眾條件。
- **電商跟服務型的邏輯要分開。** 賣實體商品用 ASC + 購物車再行銷；賣課程／教練服務要用「名單」目標，強迫用購買目標會很難投得動。
- **診斷要有順序。** 素材疲乏 → 追蹤歸因 → 預算 → 受眾。約 60-70% 的成效下滑源自素材疲乏，但追蹤問題造成的「假性衰退」也不能略過不查。

## 安裝

複製到 Claude Code 的 skills 目錄即可：

```bash
git clone https://github.com/<your-username>/meta-ads-master.git ~/.claude/skills/meta-ads-master
```

之後只要對話中提到廣告相關的事情就會自動觸發，不需要特別呼叫。

## 注意

裡面的數字（hook rate 中位數、CTR 區間、ASC 佔比等）是 2026 年的產業參考基準，會隨平台改版和產業變化而變動，拿來當判斷起點就好，實際還是要以自己帳戶累積的歷史數據為準。
