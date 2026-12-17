# Someday — 公式 LP

iOS アプリ「Someday - やりたいこと バケットリスト」の紹介ページ。
GitHub Pages で公開: https://fumy98.github.io/someday/

- `index.html`（日本語・英語）・`img/`（スクリーンショット、ja/en 各6枚・552px JPEG）・共有カード用の画像。外部 CDN なし
- `privacy.html`（iOS 版）・`privacy-android.html`（Android 版「100 List」）のプライバシーポリシー
- `ogp.png`(1200x630) は SNS・チャットのリンクカード用。data: URI はクローラーが読めないため実ファイルで置く。作り直すときは LP の意匠に合わせたテンプレートを Chrome の headless で 1200x630 に描画する
- `en.html` + `ogp-en.png` は英語のリンクカード用。英語圏に共有するときは `https://fumy98.github.io/someday/en.html` を貼る(開くと `./#en` に移る。説明文・画像が英語になる)。`ogp-en.png` は日本語版と同じ組み立てで headless Chrome で描画
- `icon-180.png` / `favicon-32.png` はアプリアイコン(`bucketlist-app` の AppIcon.png)から生成
- App Store: https://apps.apple.com/app/apple-store/id6804606288?pt=129352997&ct=LP&mt=8
- 掲載するのは App Store で公開済みの情報のみ。アプリ本体のソースは別の非公開リポジトリで管理
- 2026-10-05: v1.2 の内容(共有・リアクション・思い出・並び替え)に合わせて全面更新。スクリーンショットは `bucketlist-app/docs/appstore/screenshots/ja/` の素撮りを 560px JPEG にして埋め込み
- 2026-10-08: 料金セクションを請求額主体(月 ¥480 を最大表示・無料期間は補足)に変更、1.2.2 の機能と FAQ を追記。スクリーンショットも 1.2.2 の素撮り(`bucketlist-app/docs/appstore/screenshots/ja/`、2026-10-06 撮影。ヘッダー 使い方/プレミアム/メンバー・写真帯)に差し替え
- 2026-11-13: fumy98.github.io のトップ・HoshoBox の LP と同じ組み立てに全面作り直し（罫線の背景・朱の斜線の見出し・使い方5枚・特長・料金・FAQ・英語版）。スクリーンショットは base64 をやめて `img/` に置いた。プライバシーポリシーもこのリポジトリに置き、広告（AdMob）・共有・課金を追記
- 2026-11-14: 1,000 ダウンロード突破のエンブレムをヒーロー上部(日英)に大きく表示、日本語の説明文にも追記。英語のリンクカード用に `en.html` と `ogp-en.png` を追加
- 2026-11-14: 英語部分を表示している間はメニューを英語(How it works / Pricing / Contact)に切り替える(スクロール位置で判定)。英語の見出しの改行を直した(PC は2行目が1語だけにならない・スマホは自動改行)
- 2026-12-15: 無料期間を14日間から7日間に変更（App Store 側の変更に合わせた）。年額プラン ¥4,000 を追記し、販売を終えたサポータープランの案内を削除
- 2026-12-18: ウィジェットの章を追加（日英）。無料6種は紙の地、プレミアムは暗い地の専用の章（波形・光の輪・稜線・のびる線・水位・写真と波形、4色、ロック画面）。画像は `img/widgets/`（webp）。すべて `bucketlist-app` のウィジェットのコードをシミュレータで描いたもの。**`widgets` ブランチに置き、ウィジェット入りの版が App Store で公開されてから main に入れる**（掲載は公開済みの情報だけのため）
