# Tokyo Transport Guide — 公開網站（準備版）

靜態網站，未部署、未買域名、未註冊任何賺錢計劃。用戶確認先至上線。

## 內容

- `/en/` 英文版、`/zh/` 繁體中文版，每版344 頁指南＋首頁
- `/en/about/`、`/privacy/`、`/disclosure/`（中文版同樣有）：信任頁
- `/sitemap.xml`、`/robots.txt`、`/404.html`
- `/assets/style.css`、`/assets/img/`（指南相片，Wikimedia Commons 來源，見核實清單）
- 聯盟連結位：機場、Pass、新幹線、eSIM、行李、酒店、門票頁有虛線框佔位，
  HTML 入面有 `<!-- AFFILIATE: ... -->` 註解，`href="#"` 待換真連結
- AdSense 位：只有 `<!-- ADSENSE ... -->` 註解，冇廣告代碼
- `build_site.py`：由指南抽取數據重新生成網站嘅腳本
- `VERIFICATION-CHECKLIST.md`：上線前人手核實清單

## 上線步驟（要用戶做／確認）

1. **買域名**：Cloudflare Registrar 約 US$11.17／年（約 HK$87）。
2. **換域名佔位符**：全站 `https://firewater212121-byte.github.io` 換做真域名：
   `grep -rl 'firewater212121-byte.github.io' . | xargs sed -i 's|https://firewater212121-byte.github.io|https://你的域名|g'`
   （canonical、hreflang、sitemap、robots 都會一齊換。）
3. **部署 Cloudflare Pages（免費）**：Cloudflare dashboard → Workers & Pages →
   Create → Pages → Upload assets，將呢個資料夾（唔包 `build_site.py` 同
   `VERIFICATION-CHECKLIST.md` 都得，包咗都冇害）上載，再綁定域名。
   之後更新：重新生成後再上載一次。
4. **聯盟註冊**（唔使等流量）：Travelpayouts（包 Klook／Booking／Agoda）
   ＋ Airalo 直接計劃。拎到連結後，將佔位框嘅 `href="#"` 換做真連結，
   保留 `rel="sponsored noopener"`。
5. **Google Search Console**：驗證域名、提交 `sitemap.xml`。
6. **內容核實**：跟 `VERIFICATION-CHECKLIST.md` 逐頁核實票價／班次，
   加原創內容，先好申請 AdSense。
7. **AdSense**：有穩定流量（每日約 50–100 訪客）先申請；批咗之後將代碼
   貼入頁面 `<!-- ADSENSE ... -->` 註解位置。香港提款門檻 HK$800；
   美國籍稅表用 W-9。
8. **聯絡電郵**：About／Privacy 頁有 `arloisdumb@muse.ai` 佔位，
   上線前換真電郵。

## 重新生成

指南更新後：重新 export 指南 HTML → 抽取頁面（en/zh）→
`python3 build_site.py`。抽取腳本同數據喺 `~/workspace/tokyo-guide-work/extract/`（暫存，
重開機可能冇咗；要長期保存就搬去 workspace）。

## 注意

- 互動工具（路線查詢、行程規劃等）喺公開版只保留文字內容，唔識計數；
  要保留工具功能需要另外加 JavaScript，見核實清單。
- 相片係 Wikimedia Commons 真相片；上線前要逐張確認授權同署名要求。
- 票價／班次以指南抽取時（2026 年 12 月）為準，上線前必須核實。
