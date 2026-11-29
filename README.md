# 情報 解説ツール（joho-explainer）

高校情報Ⅰ向けの対話型 解説Webツールの配布リポジトリ。GitHub Pages で公開。

- 公開URL: https://mikikof.github.io/joho-explainer/
- 各ツールは外部依存ゼロの単一HTML（CDN・ライブラリ不使用）。

## 収録
- `sampling-theorem.html` … 標本化定理
- `color-digitization.html` … 色のデジタル化（RGB・ビット深度・階調）
- `image-resolution.html` … 画像の解像度（画素・データ量）
- `compression.html` … データ圧縮（可逆＝ランレングス・ハフマン／非可逆＝写真JPEG・音MP3・拡張子）
- `os-abstraction/` … OS の目的とハードウェアインタフェース
- `complement-subtraction/` … 補数と桁上がり（発展 3 ページを含む 6 ページ）
- `logic-gates/` … 階段スイッチと真理値表
- `instruction-execution/` … 命令の並びと退避
- `loop-range/` … 範囲と条件の書き方
- `array-index-trace/` … 配列と添字
- `binary-search/` … 二分探索
- `update-order/` … 確定的モデル
- `queue-start-time/` … 待ち行列

## 更新
開発正本は my-company（private）の `.company/media/webツール/情報/`。
編集はそちらで行い、`./sync_from_dev.sh` でこの配布リポへ反映 → commit & push。
配布リポは Pages で即時公開されるため、push 前に http で実機確認すること。
