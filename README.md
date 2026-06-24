# 色覚シミュレーター デザインチェッカー

アップロードした画像に色変換マトリクスを適用し、5種の色覚特性での見え方をリアルタイムでシミュレートするデザイン検証ツール。

## 機能
- ドロップ or ファイル選択で画像アップロード → Canvas API でピクセル変換
- 5種シミュレーション（正常／Protanopia／Deuteranopia／Tritanopia／Achromatopsia）をタブ切り替え
- 元画像と並べて比較表示（トグル）
- カラーパレットモード：HEX最大8色を入力し、各色覚タイプでの変換後スウォッチを一覧表示
- 外部送信ゼロ（全処理ブラウザ内完結）

## 技術メモ
静的SPA・Canvas 2D getImageData/putImageData・色変換3x3マトリクス適用・Tailwind CSS CDN
