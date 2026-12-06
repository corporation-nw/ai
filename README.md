# NW AI Garage LP

公開先（予定）：https://cnw2026.com/ai/ （GitHub リポジトリ `corporation-nw/ai` の GitHub Pages）

- `index.html` … 1ページの LP。アクセス解析は本体サイトの `/js/analytics.js` を読む
- `media/` … 画像・動画。写真・動画は Gemini で作ったイメージ（動画は Gemini の画像を ffmpeg で動かしたもの）
- 申し込みフォームは Formspree（NW agent と同じフォーム。件名「【NW AI Garage】…」で区別）
- ローカル確認：`python3 ../../cnw-corporate/tools/serve_preview.py 8765` → http://localhost:8765/ai/
