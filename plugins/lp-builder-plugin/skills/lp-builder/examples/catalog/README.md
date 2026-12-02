# プリセット JSON（6トーン）

`references/presets.md` の各プリセットに対応する、そのまま写せる LP 全体の JSON。

使い方: プリセットを1つ選び、**そのファイルだけ** Read する。**1行＝1章**（1行目は `page`、最終行は閉じ括弧）なので、`offset`/`limit`（2章ずつ）で読む（全体を1回で Read すると 25k トークンで打ち切られる）。章（`sec-NN-*`）単位でコピーし、文言・画像・href を差し替える。**プリセットで作るときは styles は変えない**（ブランド色指定時の `brand`/`accent` 置換のみ例外）。**方向から作るとき（`references/direction.md` 手順6）は、色・見出しの fontFamily・角丸に限って styles と marks を差し替える**（余白・級数・`mobileFontSize`・`hardBreak` は触らない）。章を減らす場合は `best-practices.md` の「ゴール別の構成目安」に従い、ID の順番を振り直す。

| ファイル | プリセット | ゴール | 章数 |
|---|---|---|---|
| navy_gold.json | 紺×金（高級・信頼） | D 無料相談 | 9 |
| brown_gold.json | 茶×金（温かい・上質） | D 無料相談 | 9 |
| black_vermilion.json | 黒×朱（強い・和） | D 無料相談 | 9 |
| yellow_blue.json | 黄×青（フレッシュ・テック） | D 無料相談 | 9 |
| orange_green.json | 橙×緑（ポップ・親しみ） | A LINE友だち登録 | 10 |
| purple_magenta.json | 紫×マゼンタ（オプトイン・特典配布） | A 無料特典の配布 | 6 |

**text/heading の文言を差し替えるとき（重要）**: `content` は tiptap（`content.json.content[].content[]`）。**`text` ノードの `text` だけ**を書き換え、`marks`（`fontSize`・`mobileFontSize`・`fontFamily`・`color`・bold）と `hardBreak` は触らない（方向から作るときの `color`・`fontFamily` の差し替えだけは例外。上の段落）。`content` を文字列で上書きすると `mobileFontSize` が消え、SP でも PC のサイズのままになる（エラーにならない）。行を増減するときは、既存と同じ `marks` を付けた `hardBreak` を足し引きする。プレーン文字列のまま残っている要素（PC と SP が同サイズの小さな文字）は、そのまま文字列で書き換えてよい。

**写すときの必須差し替え**
- **ID**: catalog の ID はサンプルの章順。構成案表で承認した ID（`sec-{2桁順}-{役割}`）に置き換える。章を抜いたら番号を振り直す
- **href**: 全ボタンの href は差し替えトークン付きのサンプル形式。`https://mosh.jp/services/REPLACE_WITH_SERVICE_ID?openExternalBrowser=1`（MOSH のプラン・サービス）/ `https://lin.ee/REPLACE_WITH_LINE_ID`（LINE 友だち追加）。`REPLACE_WITH_` の部分をユーザーから確認した実 ID に置換する。未確定なら `要記入` として保存前に必ず解消（`REPLACE_WITH_` が残った状態で保存・公開しない）
- **画像**: `src` はダミー写真（灰色プレースホルダ素材、またはpreset内の一部セクションではフリー素材由来のイラストレーション用写真）。いずれも公開用の実画像ではないため、公開前に必ずユーザーの実画像へ差し替える（`best-practices.md`「画像の運用」参照）
- **文言・数字**: すべて仮置き。ヒアリングシートの値に置き換え、実績は確定値のみ
- **声・実績の章**: サンプルの人名・感想・数字を残さない。許諾済みの実物に差し替えるか、素材が無ければ `（要記入：お客様の声を1件ご提供ください）` にするか章ごと省く（正本は SKILL.md「必須ルール」の事実情報ルール）

文言はサンプル（副業ライフコーチ講座 / LINE無料テンプレ配布）。数字はすべて仮置き。

**このディレクトリの JSON が正本。** `eval/catalog/gen_catalog.py` と `export_examples.py` は初版を作ったときの生成スクリプトで、その後この配布物側だけを手で更新しているため**内容が古い**（`sec-01b-problem` 章が無い、orange_green は6章のまま等）。`export_examples.py` を実行すると配布プリセットが初版に巻き戻るので**実行しない**。修正はこのディレクトリの JSON を直接編集する。
