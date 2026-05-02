# FloatingMacro プリセット集

[FloatingMacro](https://github.com/veltrea/floatingmacro) で読み込めるプリセット（ボタン定義の JSON）を置いています。

FloatingMacro は初回起動時にこのリポジトリの `index.json` を見て、`defaults` に列挙されたプリセットを自動でインストールします。インターネットに繋がらない場合はアプリに同梱された同じファイルがフォールバックされます。

## 収録プリセット

| ID | 名前 | 内容 |
|---|---|---|
| `cud-palette`    | 🎨 CUD カラー (色覚多様性対応)         | グループ色を色覚タイプを問わず識別しやすい配色に |
| `focus-colors`   | 🧠 集中力カラー (心理効果)             | 作業集中向けの落ち着いた配色 |
| `high-contrast`  | 🔲 高コントラスト (弱視向け)           | 弱視・低照度環境向けの高コントラスト配色 |
| `logic-pro`      | 🎹 Logic Pro                            | Logic Pro 用 F-key 主体ショートカット集 |
| `midjourney`     | MidJourney 用                           | MidJourney プロンプト断片の貼り付け集 |
| `note-hashtags`  | note.com ハッシュタグ                   | note.com 投稿用ハッシュタグ集 |
| `soft-vision`    | ☁️ やさしい配色 (老眼・疲れ目向け)     | 彩度を抑えた目に優しい配色 |

## 個別にダウンロードして使う

`presets/` の中の JSON を Raw 形式でダウンロードし、

- FloatingMacro 設定 → プリセットメニュー → 「インポート…」で読み込む
- または `~/Library/Application Support/FloatingMacro/presets/` に直接置く

## 寄稿

PR 歓迎です。`presets/` に JSON を追加し、`index.json` の `presets` 配列に項目を足してください。`defaults` への追加（= 全ユーザーに自動配布）はメンテナの判断で行います。

JSON のスキーマは FloatingMacro 本体の `Sources/FloatingMacroCore/Config/Preset.swift` を参照してください。

## ライセンス

各プリセット JSON は MIT License で配布します（FloatingMacro 本体と同じ）。
