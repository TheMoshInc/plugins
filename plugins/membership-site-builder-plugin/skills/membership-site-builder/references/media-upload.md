# 動画・音声・画像のアップロード手順

会員サイトの動画・音声コンテンツに本体を付ける手順と、コンテンツ・フォルダにサムネイル画像を付ける手順、サイトにヘッダーロゴ・ホーム画面アイコンを付ける手順、コンテンツの本文に画像を入れる手順。どの手順も**順番は入れ替えられない。**

## 前提: ファイルを送れる環境か

MCP が発行するのはアップロード先の URL まで。ファイル本体をその URL へ HTTP PUT するのはクライアント側の仕事になる。

- シェルを実行できる環境（Claude Code 等）で、ファイルが手元にある → 下の手順で最後まで進める
- シェルを実行できない環境、またはファイルが手元に無い → タイトル・本文・タグまでを `isPublished: false` の下書きで作り（概要・チャプターは空のままにする。入れると管理画面で付けた AI 要約・目次が反映されない）、本体の紐付けと公開は管理画面で行ってもらう。作業後に確認を頼まれたら `getCreatorMembershipSiteFolders` で読み戻す

**ユーザーが概要を指定していても、確認せずに下書きへ入れない。** 「指定の概要を使う（AI 要約は使わない）」か「空にして AI 要約に任せる」かを先に聞き、答えに合わせて作る。

サムネイル画像も同じで、送れない環境なら `thumbnailAssetId` を `null` のまま作り（フォルダ作成でも `null` を送る）、画像は管理画面で付けてもらう。ヘッダーロゴ・ホーム画面アイコンも、送れない環境なら管理画面（会員サイト設定）で付けてもらう。本文の画像も、送れない環境なら本文に画像を入れず、管理画面の本文エディタで入れてもらう（文章や書式は MCP で書いてよい）。

## 動画・音声の手順

1. **聞くこと**: ファイルの置き場所、字幕を自動で作るか。AI 要約・目次（チャプター）は発行時にしか指定できず、**指示が無ければ作る（`isGenerateAiSummary: true`）**。要らないと言われたときだけ `false`。AI に作らせるときは概要・チャプターを聞かない（空で作ったときだけ生成結果が入る。手順 7）。ユーザーが自分で書きたいと言ったら、AI 要約を作らない（`false`）か、生成が終わってから書き足すかを確認する
2. **ID をそろえる**: `getCreatorMembershipSites` でサイトの `id`、`getCreatorMembershipSiteFolders` でフォルダの ID（`folderIds` に入れる）
3. **サイズを測る**: `stat -f%z "<ファイル>"`（macOS）/ `stat -c%s "<ファイル>"`（Linux）。上限は動画 20GB・音声 500MB
4. **発行**: `postCreatorMembershipSiteAssets` に `assetType`・`fileSizeBytes`・`isGenerateSubtitles`・`isGenerateAiSummary` を渡し、`uploadUrl`・`assetId` を受け取る
5. **PUT**: 発行から 1 時間以内に送り切る。ファイル全体を 1 回で PUT する（分割は不要）

   ```bash
   curl -sS -X PUT -T "<ファイル>" "<uploadUrl>" -o /dev/null -w '%{http_code}\n'
   ```

   200 番台なら成功。大きいファイルはコマンドの時間制限を超えることがあるので、バックグラウンドで実行して終わるのを待つ。1 時間で送り切れる回線速度が要る（目安: 20GB ならおよそ 45Mbps 以上）。間に合いそうにないときは管理画面でのアップロードを案内する
6. **READY 待ち**: `getCreatorMembershipSiteAsset` を 10 秒程度の間隔で呼び、`status` が `READY` になるまで待つ。省かない
7. **紐付け**:
   - 新しく作る → `postCreatorMembershipSiteContents` の `contentType` を `assetType` と同じにし、`assetIds: [assetId]`。AI 要約・目次を作るときは `description: ""`・`chapters: []` で作る（空のときだけ生成結果が入る）。AI 要約を作らない（`isGenerateAiSummary: false`）ときは `aiGenerationStatus` が `notRequested` のまま変わらないので、待たずに概要・目次を入れて作ってよい。AI 生成のあとに自分で書き足すときだけ、`aiGenerationStatus` が `completed` か `failed` になってから `patchCreatorMembershipSiteContent` で書く
   - 既存コンテンツの本体を差し替える → `patchCreatorMembershipSiteContent` の `assetIds`。配列ごと置き換わるので、先に `getCreatorMembershipSiteContent` で現在値を読む
8. **公開**: SKILL.md の「6. 公開」に従う（`isNotifyOnPublish` の確認とユーザーの承認）

## 動画・音声で失敗したとき

| 状態 | 対応 |
|---|---|
| PUT が 200 番台以外・途中で切れた | 手順 4 の発行からやり直す（`WAITING_UPLOAD` のまま残る） |
| PUT は成功したのに `WAITING_UPLOAD` のまま | 手順 4 からやり直す |
| `ERRORED` | 使えない。手順 4 からやり直す。1 時間を超えた場合もこうなるので、大きいファイルなら回線の速さを先に確かめる |

使わなかったアセットを MCP から消す手段は無い。コンテンツに紐づけない限り会員には見えない。

## 動画・音声で守ること

- **READY になる前に公開しない**（理由は SKILL.md 必須ルール B）
- **アセットは発行したサイトのコンテンツにだけ使う。** 別サイトのコンテンツにも紐づけられてしまい、エラーにならない
- **`uploadUrl`・`assetId`・`uploadId` をユーザーに見せない。** 「アップロード中です」「変換が終わりました」のように状態で伝える
- **サムネイル画像は下の「サムネイル画像」の手順で別に付ける。** 付けないなら `thumbnailAssetId` は `null` のまま（見え方は [content-schema.md](content-schema.md) の `thumbnailAssetId` の行）

## サムネイル画像

コンテンツ一覧と再生画面に出る画像。動画・音声・記事のどのコンテンツにも付けられる。フォルダにも付けられる（会員に見えるのは表示形式がリストのときだけ。付けないと先頭コンテンツのサムネイルが代わりに出る）。形式は JPEG・PNG・WebP、100MB まで。管理画面の推奨は横長の 16:9。

1. **発行**: `postMeMediaUploadUrls` に `name`（拡張子つきのファイル名）と `type`（JPEG は `imageJpeg`、PNG は `imagePng`、WebP は `imageWebp`）と **`isPrivate: true`**（サムネイルは署名付き URL で表示するため。省略すると公開で発行される）を渡し、`moshMediaId`・`uploadUrl` を受け取る。**このサムネイルのために毎回新しく発行する**（別の用途で発行した画像も受け付けてしまうため、使い回さない）
2. **PUT**: 発行から 15 分以内に送る。`Content-Type` ヘッダーは付けなくてよい

   ```bash
   curl -sS -X PUT -T "<画像ファイル>" "<uploadUrl>" -o /dev/null -w '%{http_code}\n'
   ```

   200 番台なら成功
3. **登録**: `postCreatorMembershipSiteImageAssets` に会員サイトの `id` と `moshMediaId` を渡し、`assetId` を受け取る。画像の変換が終わるまでは「画像の処理が完了していません」と返るので、10 秒程度おいて**同じ `moshMediaId` で**呼び直す（PUT はやり直さない）
4. **紐付け**:
   - 新しく作る → `postCreatorMembershipSiteContents` の `thumbnailAssetId` に `assetId` を入れる
   - 既存コンテンツに付ける・差し替える → `patchCreatorMembershipSiteContent` の `thumbnailAssetId` だけを送る（他の項目は元の値のまま残る）
   - フォルダ → 作成は `postCreatorMembershipSiteFolders`、既存は `patchCreatorMembershipSiteFolder` の `thumbnailAssetId`

### サムネイル画像で失敗したとき

| 状態 | 対応 |
|---|---|
| PUT が 200 番台以外・15 分を過ぎた | 手順 1 の発行からやり直す |
| 数分たっても「画像の処理が完了していません」が続く | 変換に失敗している可能性がある。手順 1 からやり直す |
| 登録が弾かれた | 形式が JPEG・PNG・WebP 以外か、100MB を超えている。`type` に画像以外を選んで発行した場合と、`postMeMediaUploadUrls` 以外（ファイル共有の画像アップロード等）で作った画像を渡した場合も弾かれる。形式を確かめて手順 1 からやり直す |
| コンテンツ・フォルダへの指定が弾かれた | `thumbnailAssetId` に動画・音声の `assetId` を入れている。画像は手順 3 で返った `assetId` だけを使う |

同じ `moshMediaId` で登録し直しても、新しいアセットは作られず同じ `assetId` が返る。

### サムネイル画像で守ること

- **登録した画像は、登録したサイトのコンテンツにだけ使う。** 同じクリエイターの別サイトのコンテンツにも指定できてしまい、エラーにならない
- **`uploadUrl`・`moshMediaId`・`assetId` をユーザーに見せない。** 「サムネイル画像を設定しました」のように結果で伝える
- 付けたサムネイルを外すときは `thumbnailAssetId: null` を送る

## ヘッダーロゴ・ホーム画面アイコン

サイトのヘッダーに出るロゴと、スマートフォンのホーム画面に追加したときのアイコン。形式は JPEG・PNG・WebP、100MB まで。管理画面の推奨は、ロゴが 512×512px か 1280×720px の背景透過 PNG、アイコンが 1:1（512×512px）。サムネイルと違い、会員サイトのアセットには登録しない。

1. **発行**: `postMeMediaUploadUrls` に `name` と `type`（`imageJpeg` / `imagePng` / `imageWebp`）を渡す。**`isPrivate` は付けない**（会員側は公開 URL で表示するため、非公開で発行すると画像が出ない）
2. **PUT**: サムネイルの手順 2 と同じ（発行から 15 分以内、200 番台なら成功）
3. **設定**: `getCreatorMembershipSite` で現在値を読み、`headerLogoImageId`（ロゴ）または `homeIconImageId`（アイコン）に `moshMediaId` を入れて `patchCreatorMembershipSite` で全項目を送る。ロゴとアイコンに同じ画像を使うなら同じ `moshMediaId` を両方に入れてよい

サーバーは ID の中身を確かめないため、PUT に失敗した ID や別の値を入れても保存は通り、会員側で画像が出ないだけになる。PUT が 200 番台だったことを確かめ、`getMeMediaImage` で `status` が `ready` になってから設定する（`failed` なら手順 1 からやり直す）。外すときは `null` を送る。

## 本文の画像

記事などのコンテンツの本文（`body`）の中に表示する画像。管理画面の本文エディタで入れた画像と同じ形で入る。形式は JPEG・PNG・WebP。

1. **発行**: `postMeMediaUploadUrls` に `name` と `type`（`imageJpeg` / `imagePng` / `imageWebp`）を渡す。**`isPrivate` は付けない**（会員の画面は公開 URL で画像を表示するため、非公開で発行すると画像が出ない）。画像 1 枚ごとに新しく発行する
2. **PUT**: サムネイルの手順 2 と同じ（発行から 15 分以内、200 番台なら成功）
3. **変換を待つ**: `getMeMediaImage` に `moshMediaId` を渡し、10 秒程度の間隔で `status` が `ready` になるまで呼ぶ。`failed` なら手順 1 からやり直す
4. **本文に入れる**: `src` を `https://mosh.jp/images/<moshMediaId>`（`https://mosh.jp/images/` の後ろに `moshMediaId` をつなげたもの）にした画像ノードを本文に入れて保存する。ノードの形は [rich-body.md](rich-body.md) の表の `image` 行、既存の本文に足すときの守ること（取得した本文を土台にする）は同ファイルの「書くときに守ること」に従う

### 本文の画像で失敗したとき

| 状態 | 対応 |
|---|---|
| PUT が 200 番台以外・15 分を過ぎた | 手順 1 の発行からやり直す |
| `failed` | 変換に失敗している。手順 1 からやり直す |
| 数分たっても `processing` のまま | 変換に失敗している可能性がある。手順 1 からやり直す |
| 保存したのに画像が出ない | 手順 4 の `src` の形と、`isPrivate` を付けずに発行したかを確かめる |

### 本文の画像で守ること

- **`src` には、この手順で上げた画像の URL だけを入れる。** 外部サイトの画像 URL を直接入れない（元の画像が消えたり差し替えられたりすると、会員の画面でも消える）。URL しか渡されなかったら、手元のファイルを聞くか、ダウンロードして上げ直してよいかを確認する
- **`isPrivate: true` で発行した画像（サムネイル用など）を本文に使わない。** 会員の画面に出ない
- **`uploadUrl`・`moshMediaId`・画像の URL をユーザーに見せない。** 「本文の最後に画像を入れました」のように結果で伝える
