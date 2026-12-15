# Joteni-英単語学習サイト-

Target 1400 の英単語をFSRSで毎日学習・復習するスマホ向けサイト。

FSRS（間隔反復）で復習タイミングを自動計算する英単語学習サイト。
単語は Target 1400 の全1,400語（意味は1つ目のみ収録）。
アバター／たまこっちはなし。ランキングあり（新規）。

## 構成

- `index.html` … ホーム（範囲登録・学習モード設定）
- `study.html` … 学習（日→英／英→日／スペル入力）
- `stats.html` … 統計
- `ranking.html` … ランキング
- `js/words.js` … 単語データ（1400語）
- `js/fsrs.js` … FSRSスケジューリング
- `js/makochip.js` … マコチップ／ログイン連続記録
- `js/sync.js` … ランキング同期（GAS連携）
- `gas/Code.gs` … ランキングAPI（Google Apps Script）

学習データはブラウザの localStorage に保存されます。
旧サイトと衝突しないよう、キーはすべて `t1400_` プレフィックス付きです。

## ランキングのセットアップ（初回のみ）

ランキングは新しいスプレッドシート＋GASで運用します（旧サイトとは別データ）。

1. https://sheets.new で新しいスプレッドシートを作る
2. メニュー「拡張機能」→「Apps Script」を開く
3. `gas/Code.gs` の中身をすべて貼り付けて保存する
4. 「デプロイ」→「新しいデプロイ」→ 種類「ウェブアプリ」
   - 次のユーザーとして実行：「自分」
   - アクセスできるユーザー：「全員」
5. 表示されたURLをコピーし、`js/sync.js` の `API_URL` に貼る

`API_URL` が空の間は同期せず、ランキングページに未設定の旨が表示されます。

## 公開（GitHub Pages）

このフォルダの中身をリポジトリに push し、Settings → Pages で
ブランチのルートを公開元に設定してください。

## ランキング用スプレッドシート（作成済み）

「英単語やったんぞ Target 1400 ランキング」
https://docs.google.com/spreadsheets/d/122MgI9n4kt7-1lZskFjJwbYvwomSO9lINsrYypEeEcw/edit
（個人アカウントで作成。学校アカウントでは「全員」公開が選べなかったため）

Apps Scriptはウェブアプリとしてデプロイ済み（アクセスできるユーザー「全員」）。
デプロイURLは `js/sync.js` の `API_URL` に設定済み:
https://script.google.com/macros/s/AKfycbxXbhi4JI2mFJKp8WeWAk2X354y4DdDGx7AKR3SEtHM-d9z4NRx5LzLkll5AFXFV225/exec
コードを変更したら、Apps Script側で「デプロイを管理」から新バージョンをデプロイすること。
