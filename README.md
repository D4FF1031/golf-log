# ゴルフ練習記録

Androidスマホのブラウザで使う練習記録アプリ(PWA)です。1球ごとにクラブ・飛距離・弾道を記録します。

## ファイル
- `index.html` 画面の骨組み(入力 / 一覧)
- `app.js` 弾道の描画、保存・修正・削除、CSV書き出し
- `style.css` レイアウト
- `manifest.webmanifest`, `sw.js` ホーム画面への追加とオフライン対応

## 記録の列(スプレッドシート連携のため変更しない)
日付時刻 / クラブ / 飛距離 / 出だし(−3〜+3、右がプラス) / 曲がり(−3〜+3、右がプラス) / 高さ(−3〜+3、高いがプラス)

データは端末のlocalStorageに保存されます。

---

# 持ち物チェッカー(`mochimono/`)

ラウンド前の持ち物チェックリスト。練習記録アプリとは別のPWAで、ホーム画面には「持ち物チェッカー」として追加されます。公開URLは練習記録アプリのURLの末尾に `mochimono/` を付けたものです。

- `mochimono/index.html` 画面と機能(1ファイル完結)
- `mochimono/manifest.webmanifest`, `mochimono/sw.js` ホーム画面への追加とオフライン対応(範囲は `mochimono/` の中だけ)
- `mochimono/icon-*.png` 通常アイコン、`icon-maskable-*.png` アダプティブアイコン用
- 保存キーは `golfpack-v1`(練習記録アプリの `golfLog.records.v1` とは別)
- 更新したら `mochimono/sw.js` の `CACHE` の版番号を上げる
