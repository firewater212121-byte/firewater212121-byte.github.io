# Tokyo Transport Guide — 公開網站

已上線（2026-12-15）：https://firewater212121-byte.github.io/（免費 GitHub Pages）。
`/en/`、`/zh/` 雙語（2026-12-20 檢查：每語 499 個目錄（496 頁指南＋3 頁信任頁）），另有 sitemap、robots、404。
賺錢未開始：聯盟／AdSense 位置仍係佔位註解，冇廣告代碼，冇收入。

## 未完成（要用戶決定／提供）
- 買域名（約 HK$87/年）後先換全站 `firewater212121-byte.github.io` 做真域名，唔好提前換。
- Google Search Console 驗證（用戶提供 HTML meta tag）同提交 sitemap。
- Travelpayouts／Airalo 註冊後先換聯盟佔位連結，保留 `rel="sponsored noopener"`。
- About／Privacy 嘅 `arloisdumb@muse.ai` 佔位電郵換真電郵。
- 逐頁核實票價／班次同相片授權（見 VERIFICATION-CHECKLIST.md），有穩定流量先申請
  AdSense（香港提款門檻 HK$800；美國籍稅表用 W-9）。

## 重新生成
指南更新後重新抽取頁面（en/zh）再跑 `python3 build_site.py`；抽取數據喺
`~/workspace/tokyo-guide-work/`。互動工具喺公開版只保留文字內容。
