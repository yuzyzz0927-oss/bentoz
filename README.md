# ゾンビ弁当 / ZOMBIE BENTO

YUZUHIKA GAMES のスマホ向けお弁当詰めゲーム（試作版）。
キッチンカーの窓口に来るゾンビのお客さんの注文どおりにお弁当を詰めて、ふたを閉めて、窓口まで渡す。

## 遊び方
- 作業台の左の容器（四角・丸・小判）をタップしてお弁当箱を出す
- 食材をドラッグで詰める／タップで回転（ドラッグ中にもう1本の指でタップしても回転）
- 食材をタップだけすると、空いている場所に自動で入る
- 箱の外にドラッグすると取り出せる
- 右のふた（必要なら包み・箸）をドラッグ → お弁当を受け渡しカウンターまでドラッグ → お代をタップ

## ファイル
- `index.html` … ゲーム本体（HTML/CSS/JSのみ、外部素材なし。効果音はWeb Audioで合成）
- `intro.mp4` … 起動時のYUZUHIKA GAMESロゴ（ならべびよりと同じ）
- データは `index.html` の `FOODS` / `BOXES` / `ZOMBIES`（注文は `ZOMBIES[].orders`）
- 画像の差し替え: `ASSETS`（outside / table / storage）に背景画像、`ZOMBIES[].img = {idle, happy, hmm}` にゾンビ画像、`FOODS[].binImg` に食材の容器画像を入れるとそれで描画
- 食材画像の差し替え: `FOODS` の各食材に `img:'images/karaage.png'` のように書くとその画像で描画（当たり判定は `poly` のまま）
- 売上・接客数・音のオンオフは端末の localStorage（`zombieBento.v1`）に保存
