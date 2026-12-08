# Hakka Muse 客語拼音與歌曲創作靈感

以純 HTML、CSS 與 JavaScript 製作的靜態網站，可直接部署至 Vercel 或 GitHub Pages。

## 使用

直接開啟 `index.html`，或部署此資料夾。拼音查詢提供常用音節索引、聲母／韻母音位表、六腔聲調表與多語近似發音提示。歌曲工作室可組合主題、曲風、腔調、情緒、速度、人聲與關鍵字，生成故事起點、歌詞段落和 AI 音樂 Prompt。

## 部署至 Vercel

將此資料夾推送至 GitHub 後，在 Vercel 匯入 repository 即可自動部署；也可於專案目錄執行 `vercel` 建立預覽版、`vercel --prod` 部署正式版。GitHub Pages workflow 已放在 `.github/workflows/pages.yml`，推送到 `main` 後會自動發布（需先在 repository Settings → Pages 選擇 GitHub Actions）。

## 拼音資料說明

拼音元件與調型參照教育部《臺灣客語拼音方案》（方案含六腔聲母、81 個韻母及六腔聲調表）。本頁音節索引以示例詞呈現，不等同字典完整詞庫；各腔調讀音、音位搭配、變調和地方腔差異請參照[教育部官方方案及六腔音節表](https://language.moe.gov.tw/files/people_files/hakka_pinyin1.pdf)。IPA／注音／日韓英欄位為學習近似提示，不是精確的一對一轉寫。
