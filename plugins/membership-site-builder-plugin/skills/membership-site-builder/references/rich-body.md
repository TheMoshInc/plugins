# 本文の書き方（見出し・太字・文字色・中央揃え・箇条書き・表・リンク・Vimeo 埋め込み・画像）

コンテンツの本文（`body`）は、管理画面のエディタと同じ **Tiptap JSON を文字列にしたもの**を送ると、見出しや太字などの装飾付きで会員に表示される。プレーンテキストで送った場合は、改行が段落になるだけで装飾は付かない。

完全な例は [../examples/article-rich-body.json](../examples/article-rich-body.json)。

## 形

- `body` は JSON の**文字列**（`"{\"type\":\"doc\",\"content\":[...]}"`）。オブジェクトのまま送らない
- 先頭は必ず `{"type":"doc","content":[...]}`。`{` で始まる本文だけが Tiptap JSON として読まれる
- 表示テキストは 30,000 文字まで（JSON 全体は 300,000 文字まで）

## 使える要素（これ以外は使わない）

**エディタが知らない要素名が 1 つでも入ると、本文全体が空白で表示される。** 下の一覧にある名前だけを使う。

| やりたいこと | ノード / マーク | 書き方 |
|---|---|---|
| 段落 | `paragraph` | `{"type":"paragraph","content":[{"type":"text","text":"…"}]}`。空行は `{"type":"paragraph"}` |
| 見出し | `heading` | `"attrs":{"level":2}`。`level` は 1〜3 だけ |
| 中央揃え | 段落・見出しの `attrs` | `"attrs":{"textAlign":"center"}`（見出しは `{"level":2,"textAlign":"center"}`）。左揃えに戻すときは `textAlign` を外す |
| 箇条書き | `bulletList` > `listItem` > `paragraph` | `listItem` の中は必ず `paragraph` で包む |
| 番号付きリスト | `orderedList` > `listItem` > `paragraph` | 同上 |
| チェックリスト | `taskList` > `taskItem` > `paragraph` | `taskItem` に `"attrs":{"checked":false}` |
| 引用 | `blockquote` > `paragraph` | — |
| 区切り線 | `horizontalRule` | 中身なし |
| 段落内の改行 | `hardBreak` | 段落の `content` に入れる |
| 表 | `table` > `tableRow` > `tableHeader` / `tableCell` > `paragraph` | 見出し行のセルは `tableHeader`、それ以外は `tableCell`。セルの中は必ず `paragraph` で包む。どの行もセルの数を揃える。表はセルごとに JSON が大きくなり、表示文字数より先に JSON 全体の上限（300,000 文字）に届く。数百セルを超える大きな表は分けるか、管理画面で作るよう案内する。例: `{"type":"table","content":[{"type":"tableRow","content":[{"type":"tableHeader","content":[{"type":"paragraph","content":[{"type":"text","text":"項目"}]}]},…]},…]}` |
| Vimeo 埋め込み | `vimeoEmbed` | `"attrs":{"src":"https://player.vimeo.com/video/{動画ID}"}`。限定公開は `?h={ハッシュ}` を付ける。`vimeo.com/{ID}` や `vimeo.com/{ID}/{ハッシュ}` で渡されたら、この形に直す。ハッシュは英小文字と数字だけ。player.vimeo.com の形でない `src`（YouTube 等を含む）はエラーにならず埋め込みだけが表示されないので、保存前に形を確かめる |
| 画像 | `image` | `{"type":"image","attrs":{"src":"https://mosh.jp/images/<moshMediaId>","alt":null,"title":null,"width":null,"height":null}}`。段落の外（`doc` の `content` の並び）に置く。`src` は [media-upload.md](media-upload.md) の「本文の画像」の手順で上げた画像の URL だけ。`width` は表示幅（px の数値）で、`null` なら元の大きさ。`alt` は画像の説明文（無ければ `null`） |
| 太字・斜体・下線・取り消し線 | マーク `bold` / `italic` / `underline` / `strike` | `{"type":"text","marks":[{"type":"bold"}],"text":"…"}` |
| 文字色 | マーク `textStyle` | `"marks":[{"type":"textStyle","attrs":{"color":"#cc0011"}}]`。管理画面と同じ色を使う: 赤 `#cc0011`・緑 `#187e1b`・青 `#057eff`（黒は付けない＝既定の色） |
| 文字の背景色 | マーク `highlight` | `"attrs":{"color":"#fffbc5"}`。管理画面と同じ色を使う: ピンク `#ffdbdb`・イエロー `#fffbc5`・グリーン `#daffc5`・ミント `#c5ffef` |
| リンク | マーク `link` | `"marks":[{"type":"link","attrs":{"href":"https://…","target":"_blank"}}]` |

ほかに `codeBlock`・マーク `code` もあるが、クリエイター向けの本文では使わない。`textStyle` の文字サイズ・フォント（`fontSize` / `fontFamily`）は会員の画面に表示されないので使わない。

**画像（`image`）は、ファイルを送れる環境でだけ入れる。** 手元の画像を上げてから入れる（手順と、送れない環境の扱いは [media-upload.md](media-upload.md) の「本文の画像」と「前提」）。送れない環境なら、画像は管理画面の本文エディタで入れるよう案内する。

## 使えない書式を頼まれたとき

一覧に無い色（オレンジ・紫など）、文字の大きさ・フォントの変更、右揃え（両端揃えなども含む）、Vimeo 以外（YouTube 等）の動画埋め込みを頼まれたら、**本文を書き換えずに確認する。**

- これらは**管理画面のエディタでもできない**（文字色は黒・赤・緑・青、背景色はピンク・イエロー・グリーン・ミントだけ。揃えは中央揃えの切り替えだけ（外すと左揃え）で、文字の大きさ・フォントを変える機能も、YouTube 等の埋め込みも無い）。「管理画面ならできる」と案内しない
- 近い色（オレンジなら赤）を勝手に選んだり、一覧に無い色コードを入れたりしない
- 代わりにできること（文字色の3色・背景色の4色・太字・見出しにする・中央揃え）を示し、どれにするかを聞いてから書く。YouTube 等なら、URL をリンクとして載せるか、Vimeo に置いて埋め込むか、動画ファイルを上げて動画コンテンツにするかを示す
- 画像はこれらと違い、MCP でも管理画面のエディタでも入れられる（上の段落のとおり進める）

## 書くときに守ること

- **既存の本文を直すときは、取得した JSON を土台に、該当のノードだけを書き換える。** 既にある画像や、上の一覧に無い要素もそのまま残す（一覧に無い要素は新しくは作らない）。画像を足すときも、取得した JSON の入れたい位置に画像ノードを差し込む。一から組み直すと、管理画面で入れた画像・埋め込み・書式が消える。取得した本文が JSON でない（旧サイトの HTML 断片やプレーンテキスト）なら、作り直してよいかをユーザーに確認する
- `text` は空文字にしない（空の段落は `content` を省く）。空の `text` があると、一覧に無い要素と同じく本文全体が空白で表示される
- 本文の JSON はユーザーに見せない。保存後は「見出し 2 つと表を入れました」のように内容で伝える
- 保存後は `getCreatorMembershipSiteContent` で読み戻し、送った JSON がそのまま入っていることを確かめる
