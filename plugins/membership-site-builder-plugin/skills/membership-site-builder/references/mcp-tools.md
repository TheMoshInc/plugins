# MCP Tool リファレンス

membership-site-builder で使用する MCP ツール 24 件のパラメータ詳細。

> ツール名は OpenAPI の `operationId` で記載する。MCP クライアントが実際に提示するツール名にはサーバー識別子の接頭辞（例: `mcp__<server>__getCreatorMembershipSites`）が付くが、その形はユーザー環境により異なるため本ドキュメントでは付けない。

すべてのツールで、ログイン中クリエイターが所有していない会員サイトを指定すると「見つからない」応答になる（存在しない場合と区別できない）。

## 会員サイト

### `getCreatorMembershipSites` — 会員サイト一覧を取得

```
queryParams: { limit?, offset? }
```

- `limit`: 1 以上（既定 `20`）
- `offset`: 0 以上（既定 `0`）

レスポンス: `{ membershipSites: [...], totalCount }`。`totalCount` は**総件数**。取得済み件数より多いときは `offset` をずらして続きを取得する。1 件も無い場合は空配列・`totalCount: 0`（エラーではない）。

各要素: `id` / `slug` / `name` / `isPublished` / `isMigratedFromLegacySite` / `headerLogoImageId` / `linkedProductPlanCount` / `createdAt` / `updatedAt`。

- `linkedProductPlanCount`: このサイトを提供している商品プランの件数。1 以上なら削除できない（`deleteCreatorMembershipSite` の項。非公開にしたときの影響は [content-schema.md](content-schema.md) の「削除で消えるもの」の下）
- `isMigratedFromLegacySite`: 旧サービス（申込者向けサイト）から一括移行で作ったサイトか。移行中・移行失敗も `true`

### `getCreatorMembershipSite` — 会員サイト詳細を取得

```
pathParams: { id }
```

サイトの設定値（`name` / `isPublished` / `isFixedViewingOrder` / `headerLogoImageId` / `themeColor` / `homeIconImageId` / `homeTitle` / `isContentThumbnailVisible`）に `id` / `slug` / `isMigratedFromLegacySite` / `createdAt` / `updatedAt` を加えて返す。フォルダ・コンテンツ・タグは含まれない。

**`patchCreatorMembershipSite` の前には必ずこれを呼ぶ**（全置換のため、変えない項目の現在値が要る）。ただし `themeColor` だけは、返ってきた値をそのまま送り返せないことがある（`patchCreatorMembershipSite` の項を参照）。

### `postCreatorMembershipSites` — 会員サイトを作成

```
bodyParams: { name }
```

- `name`: 1〜100 文字

指定できるのは名前だけ。作成直後は**非公開**で、他の設定は初期値になる。レスポンスは `{ id, slug }`。

作成できるサイト数の上限を超えると、上限超過を示す応答になる。

### `patchCreatorMembershipSite` — 会員サイトを更新

```
pathParams: { id }
bodyParams: { name, isPublished, isFixedViewingOrder, headerLogoImageId, themeColor, homeIconImageId, homeTitle, isContentThumbnailVisible }
```

**8 項目すべて必須の全置換。** 省くと弾かれる（省いても消えはしない）。

- `name`: 1〜100 文字
- `isPublished`: 公開 / 非公開
- `isFixedViewingOrder`: 設定順に閲覧させる制約。`true` → `false` は**全ゲストの閲覧完了状態が消え、元に戻せない**
- `headerLogoImageId` / `homeIconImageId`: 文字列 または `null`（`null` で外す）。付けるときは `postMeMediaUploadUrls` で `isPrivate` を付けずに発行した `moshMediaId`（手順と注意は [media-upload.md](media-upload.md) の「ヘッダーロゴ・ホーム画面アイコン」が正）
- `themeColor`: 下の 8 色のいずれか。大文字で書く（小文字は弾かれる）
- `homeTitle`: ホーム画面表示名
- `isContentThumbnailVisible`: 会員サイトのコンテンツ一覧にサムネイルを出すか。`false` にするとタイトルを縦に並べた表示になる

テーマカラーに指定できる 8 色:

| 値 | 色 |
|---|---|
| `#FA6F78` | ピンク |
| `#D92500` | レッド |
| `#F06A1F` | オレンジ |
| `#AE4F0F` | ブラウン |
| `#15803D` | グリーン |
| `#0369A1` | ブルー |
| `#5B21B6` | パープル |
| `#111827` | ブラック |

`getCreatorMembershipSite` で読んだ値がこの 8 色に無いときは、そのまま送り返すと弾かれ、**他の項目の更新も一緒に失敗する**。どの色に変えるかをユーザーに確認してから送る。

閲覧順の固定を ON にできないときの理由コード:

| コード | 意味 |
|---|---|
| `BLOCKED_BY_ACTIVE_GUESTS` | 有効な閲覧権限を持つ会員が既にいる（期限切れ・停止中・ブロック済みは数えない） |
| `BLOCKED_BY_FOLDER_SPLIT_LICENSE` | 一部のフォルダだけを見せる閲覧権限がある。今後追加されるフォルダを自動で閲覧可にしない設定の権限があり、現時点で全フォルダを見せている場合も含む |

非公開から公開に変えるときだけ、公開できるサイト数の上限を判定する。

### `deleteCreatorMembershipSite` — 会員サイトを削除

```
pathParams: { id }
```

復元できない。消える範囲は [content-schema.md](content-schema.md) の「削除で消えるもの」を参照。商品のプランで提供中のサイトは削除できない。

実行前に、サイト名（`getCreatorMembershipSite`）・フォルダ数とコンテンツ数（`getCreatorMembershipSiteFolders`）・会員数（`getCreatorMembershipSiteDashboardMembers`）を取得して提示する。会員数に入るのは有効な閲覧権限が残る会員だけで、それ以外のゲストのデータも消えるため、**会員数は消えるゲストの下限**になる。0 人と返っても消えるゲストがいることを添えて伝える。

### `getCreatorMembershipSiteDashboardMembers` — 会員数を取得

```
pathParams: { id }
```

`{ activeMemberCount }` を返す。数えるのは有効な閲覧権限を 1 件以上持つ会員だけで、ブロック・一時停止された権限と、有効期限または閲覧可能日数を過ぎた権限は数えない。そのため、サイトに在籍しているゲストの数より少ないことがある。

会員の一覧・氏名・視聴状況は返らない。サイトを削除する前の件数提示に使う。

## フォルダ

### `getCreatorMembershipSiteFolders` — フォルダ一覧を取得

```
pathParams: { id }
```

**サイトの中身を見る唯一の入口。** コンテンツだけを一覧するツールは存在しない。

各フォルダが `id` / `name` / `displayType` / `isPublished` / `thumbnailAssetId` / `thumbnailUrl`（フォルダのサムネイル。無ければ `null`）/ `createdAt` / `updatedAt` と、配下コンテンツの概要 `contents` を表示順で持つ。コンテンツ概要に入るのは `id` / `slug` / `title` / `description` / `thumbnailUrl` / `isPublished` / `contentType` / `scheduledPublishAt` / `scheduledUnpublishAt` / `visibleAfterPurchaseDays` / `visibleAfterPurchaseHours` / `visibleAfterPurchaseMinutes` / `unpublishAfterPurchaseDays` / `tagNames` / `tagIds` / `createdAt` / `updatedAt`。**本文とチャプターは含まない。**

ページングは無く、全フォルダ・全コンテンツの概要が 1 回で返る。概要は 1 件あたり最大 10,000 文字のため、コンテンツ数が多いサイトでは応答が大きくなる。

### `postCreatorMembershipSiteFolders` — フォルダを作成

```
pathParams: { id }
bodyParams: { name, displayType, isPublished, thumbnailAssetId }
```

**4 項目すべて必須。**

- `name`: 1〜100 文字
- `displayType`: `"carousel"` | `"folderView"` | `"tile"`（日本語表記は [content-schema.md](content-schema.md)）
- `isPublished`: `true` にすると、閲覧権限のある会員にすぐ公開される。今後追加されるフォルダを自動で閲覧可にする権限には作成と同時に追加されるため、下書きとして用意するなら `false`
- `thumbnailAssetId`: `postCreatorMembershipSiteImageAssets` で登録した画像の `assetId`。付けないなら `null`。会員に見えるのは `displayType` がリスト（`folderView`）のときだけで、`null` なら先頭コンテンツのサムネイルが代わりに出る。動画・音声の `assetId` は弾かれる

レスポンスは `{ id }`。既存フォルダの末尾に追加される。

### `patchCreatorMembershipSiteFolder` — フォルダを更新

```
pathParams: { id, folderId }
bodyParams: { name?, displayType?, isPublished?, thumbnailAssetId? }
```

送った項目だけが変わる。`thumbnailAssetId` は作成と同じ値を使い、外すなら `null`。表示形式をリスト以外に変えてもサムネイルは残る（会員には見えなくなる）。1 項目も送らないと弾かれる。`isPublished` を `false` にすると中のコンテンツは会員から見えなくなる（コンテンツ自体の公開状態は変わらない。公開中の別のフォルダにも入っているコンテンツは、そちらからは見え続ける）。

### `deleteCreatorMembershipSiteFolder` — フォルダを削除

```
pathParams: { id, folderId }
```

復元できない。**このフォルダにだけ入っているコンテンツはまとめて消える。** 他のフォルダにも入っているコンテンツは、このフォルダから外れるだけで残る。中身の有無は確認されないため、空でないフォルダでもそのまま消える。残ったフォルダの並び順は詰め直されない。

削除の前に `getCreatorMembershipSiteFolders` を読み、このフォルダの `contents` を他のフォルダの `contents`（同じ `id` は同じコンテンツ）と照らして、「消えるコンテンツ」と「外れるだけのコンテンツ」の件数を分ける。フォルダ名と、消えるコンテンツのタイトル・公開状態を添えて提示し、承認を得てから実行する。

削除したフォルダは、そのフォルダを閲覧対象にしていた会員の閲覧権限からも外れる。そのフォルダだけを閲覧対象にしていた権限では対象が 0 件になり、購入済みの会員はサイトには入れるがコンテンツが 1 件も見えなくなる。フォルダを作り直しても、今後追加されるフォルダを自動で閲覧可にする設定が OFF の権限には戻らず、管理画面で付け直しが要る（MCP に閲覧権限を変えるツールは無い）。

## タグ

### `getCreatorMembershipSiteTags` — タグ一覧を取得

```
pathParams: { id }
```

`{ tags: [{ id, name }] }` を表示順で返す。1 件も無い場合は空配列。

`name` は保存されている値をそのまま返すため、前後に空白が残った名前が返ることがある。

### `postCreatorMembershipSiteTags` — タグを作成

```
pathParams: { id }
bodyParams: { name }
```

- `name`: 1〜50 文字。**サイト内で一意**。前後の空白は取り除かれて保存され、空白だけの名前は弾かれる

同じ名前のタグが既にあると弾かれる。重複の判定でも、保存済みのタグ名から前後の空白を取り除いて比べる。作る前に必ず一覧を引き、あればその `id` を使い回す（コンテンツに付ける目的なら作成は不要）。弾かれたときは一覧を引き直して既存のタグ名をユーザーに示し、そのタグを使うか別の名前にするかを確認する。

タグが会員側の一覧に出るのは、その会員に見えているコンテンツに 1 件以上付いているときだけ。作成しただけでは会員サイトに出ない。

### `patchCreatorMembershipSiteTag` — タグを更新

```
pathParams: { id, tagId }
bodyParams: { name }
```

変えられるのは名前だけで、コンテンツとの結びつきは残る。既にある名前へは変更できない。前後の空白は取り除かれて保存され、空白だけの名前は弾かれる。`getCreatorMembershipSiteTags` で読んだ名前に空白が残っていた場合、そのまま送り返すと空白の落ちた名前で保存される。

### `deleteCreatorMembershipSiteTag` — タグを削除

```
pathParams: { id, tagId }
```

復元できない。そのタグが付いていたコンテンツからは目印が外れるだけで、コンテンツ自体は消えない。実行前に `getCreatorMembershipSiteFolders` で、そのタグが付いているコンテンツの件数を数えて提示する（各コンテンツの概要に `tagIds` と `tagNames` が入っている）。

## コンテンツ

### `getCreatorMembershipSiteContent` — コンテンツ詳細を取得

```
pathParams: { id, contentId }
```

本文・チャプター・公開設定まで含めて 1 件を返す。`contentId` は `getCreatorMembershipSiteFolders` の `contents` から取る（コンテンツ ID だけを指定するツールは無く、サイトの `id` も必ず一緒に渡す）。

`body` は現在のエディタが保存した Tiptap JSON 文字列で返る（書くときの形と使える要素は [rich-body.md](rich-body.md)）。旧サイトから移行したコンテンツは HTML 断片、初期データはプレーンテキストのこともあるため、そのまま引用せずテキストを取り出して扱う。

会員の視聴進捗・コメント・ブックマークは含まれない。

### `postCreatorMembershipSiteContents` — コンテンツを作成

```
pathParams: { id }
bodyParams: 全項目必須（省略できる項目を含む内訳は content-schema.md の表）
```

`folderIds` は `getCreatorMembershipSiteFolders`、`tagIds` は `getCreatorMembershipSiteTags` で先に取得する。複数のフォルダに入れるなら `folderIds` に並べる（非推奨の `folderId` は使わない。両方送ると弾かれる）。レスポンスは `{ id }`。それぞれのフォルダの末尾に追加される。

### `patchCreatorMembershipSiteContent` — コンテンツを更新

```
pathParams: { id, contentId }
bodyParams: { folderIds?, title?, body?, description?, chapters?, thumbnailAssetId?, assetIds?, isPublished?, isNotifyOnPublish?, isCommentEnabled?, isCompletionButtonVisible?, scheduledPublishAt?, scheduledUnpublishAt?, visibleAfterPurchaseDays?, visibleAfterPurchaseHours?, visibleAfterPurchaseMinutes?, unpublishAfterPurchaseDays?, tagIds? }
```

送った項目だけが変わる。`unpublishAfterPurchaseDays` は原則送らない（例外は SKILL.md 必須ルール G）。1 項目も送らないと弾かれる。各項目の型・上限は作成と同じ（[content-schema.md](content-schema.md)）。

- `chapters` / `assetIds` / `tagIds` は**配列ごと置き換わる**。現在値を読んでから全体を送る
- `contentType` は変更できない。種類を変えるなら作り直す
- `folderIds` は所属フォルダを**その集合に置き換える**。同じ会員サイト内のフォルダを指定する。先に `getCreatorMembershipSiteContent` で今の `folderIds` を読み、そこから組み立てる
  - フォルダに足す: 今の `folderIds` に足して送る（足したフォルダだけを送ると、元のフォルダから外れる）。足したフォルダでは末尾に入り、残したフォルダの中の並びは変わらない
  - 1 つのフォルダから外す: そのフォルダを除いて送る。最後の 1 つは外せない（コンテンツはフォルダ無しには置けない）。全部のフォルダから消したいなら削除になる
  - 別のフォルダへ移す: 移し先だけを送る
  - 非推奨の `folderId` は使わない。2 つ以上のフォルダに入っているコンテンツに送ると 422 になる
- `scheduledPublishAt` と `visibleAfterPurchaseDays`、`scheduledUnpublishAt` と `unpublishAfterPurchaseDays` の排他は、送らなかった項目に既存の値を当てはめてから判定される
- `thumbnailAssetId`: `postCreatorMembershipSiteImageAssets` で登録した画像の `assetId`。外すなら `null`。動画・音声の `assetId`、存在しない ID、他のクリエイターのアセットは弾かれる

### `deleteCreatorMembershipSiteContent` — コンテンツを削除

```
pathParams: { id, contentId }
```

復元できない。入っているすべてのフォルダから消える。1 つのフォルダから外すだけなら、削除ではなく `patchCreatorMembershipSiteContent` の `folderIds` からそのフォルダを除いて送る。会員の視聴進捗・ブックマーク・コメントも一緒に消え、予約していた公開通知も送られなくなる。タグ・動画・画像との結びつきは外れるが、タグそのものとアップロード済みの動画・画像は残る。

### `postCreatorMembershipSiteContentDuplicate` — コンテンツを複製

```
pathParams: { id, contentId }
```

似た内容を作るときは、一から組み立てるよりこちらが早い。複製後の書き換えは `patchCreatorMembershipSiteContent` で行う。決まった動きは次のとおりで、変えられない。

- タイトルは「〈元のタイトル〉のコピー」になる。合計が 200 文字を超える場合は元のタイトルが切り詰められるため、実行後の値を `getCreatorMembershipSiteContent` で確認する
- 必ず非公開で作られる
- 本文・概要・チャプター・タグ・動画や画像との結びつき・サムネイル・コメントの受け付け・閲覧完了ボタンの表示は引き継がれる
- 予約公開・予約非公開・購入後◯日で公開（時刻を含む）・購入後◯日で非公開・公開時の通知（`isNotifyOnPublish`）の設定は引き継がれない（通知は必ず OFF になる）。購入後◯日で非公開は、SKILL.md 必須ルール G のとおり複製後も入れ直さない
- 複製先は、元が入っているすべてのフォルダの末尾。別のフォルダは指定できない

レスポンスは複製後の `{ id }`。実行後は、タイトルが変わることと非公開で作られることをユーザーに伝える。

## アセット（動画・音声）

手順全体と失敗時の扱いは [media-upload.md](media-upload.md)。

### `postCreatorMembershipSiteAssets` — アップロード先を発行

```
pathParams: { id }
bodyParams: { assetType, fileSizeBytes, isGenerateSubtitles, isGenerateAiSummary }
```

- `assetType`: `"video"`（上限 20GB）| `"audio"`（上限 500MB）。コンテンツの `contentType` と揃える
- `fileSizeBytes`: アップロードするファイルの実バイト数
- `isGenerateSubtitles`: 字幕を自動生成するか（音声は指定に関わらず文字起こしを作る。会員側に字幕表示は無い）
- `isGenerateAiSummary`: AI 要約・目次（チャプター）を自動生成するか。`true` なら字幕の指定に関わらず文字起こしを作る。発行後は変えられない。既定値と、コンテンツの概要・チャプターを空で作るルールは [media-upload.md](media-upload.md) の手順 1・7 が正

レスポンスは `uploadUrl` / `assetId` / `uploadId`。**ファイル本体の PUT はこのツールでは行わない。** `uploadUrl` の有効期限は発行から 1 時間。使い方の注意は [media-upload.md](media-upload.md) の「動画・音声で守ること」。

### `getCreatorMembershipSiteAsset` — 処理状態を取得

```
pathParams: { id, assetId }
```

`status`・`aiGenerationStatus`・`subtitleStatus` と再生トークンを返す。PUT のあと 10 秒程度の間隔で READY になるまで呼ぶ。

| `status` | 意味 | 次の動き |
|---|---|---|
| `WAITING_UPLOAD` | 本体を受け取っていない | PUT 前なら PUT する。PUT を終えたのにこのままなら失敗しているので発行からやり直す |
| `PROCESSING` | 変換中（長さに応じて数分） | 待って再取得 |
| `READY` | 再生できる | コンテンツに紐づけてよい |
| `ERRORED` | 失敗（期限切れを含む） | 使えない。発行からやり直す |

`isGenerateAiSummary: true` で発行したアセットは、READY 後にこのツールを呼んだ時点で AI 要約・目次の生成が始まる。

| 項目 | 値 | 意味 |
|---|---|---|
| `aiGenerationStatus` | `notRequested` / `pending` / `processing` / `completed` / `failed` | AI 要約・目次の生成状態（未依頼 / 依頼済み / 生成中 / 完了 / 断念） |
| `subtitleStatus` | `notCreated` / `processing` / `ready` / `failed` | 字幕の状態（作っていない / 生成中 / 表示できる / 失敗） |

ユーザーには日本語の状態で伝える（「AI 要約を作成中です」など）。生成された要約・目次そのものは `aiDescription` / `aiChapters` で読める（コンテンツの概要・目次が空ならそこへ自動で入る）。

## 画像（サムネイル・ヘッダーロゴ・ホーム画面アイコン・本文の画像）

手順全体と失敗時の扱いは [media-upload.md](media-upload.md) の「サムネイル画像」「ヘッダーロゴ・ホーム画面アイコン」「本文の画像」。

### `postMeMediaUploadUrls` — 画像のアップロード先を発行

```
bodyParams: { name, type, isPrivate }
```

- `name`: 拡張子つきのファイル名
- `isPrivate`: 省略すると公開で発行される。用途で使い分けが逆になる（サムネイルは `true`、ヘッダーロゴ・ホーム画面アイコン・本文の画像は付けない）ため、[media-upload.md](media-upload.md) の各手順が正
- `type`: 画像では `imageJpeg` / `imagePng` / `imageWebp` のどれか。ほかの値（`applicationPdf` などのファイル、`imageHeic` / `imageHeif` を含む）も選べるが、それで発行した ID はサムネイルの登録で弾かれる

レスポンスは `moshMediaId` / `uploadUrl`。**ファイル本体の PUT はこのツールでは行わない。** `uploadUrl` の有効期限は発行から 15 分で、過ぎたら発行し直す。PUT に `Content-Type` ヘッダーは要らない。画像の変換が終わったかは `getMeMediaImage` で確かめる。

### `getMeMediaImage` — 上げた画像の変換状況を確認

```
pathParams: { moshMediaId }
```

`postMeMediaUploadUrls` で発行し PUT を済ませた画像の `status` を返す。`processing`（変換中。時間をおいて呼び直す）/ `ready`（使える）/ `failed`（使えない。発行からやり直す）。ログイン中のクリエイターが発行した ID 以外は見つからない。

### `postCreatorMembershipSiteImageAssets` — サムネイル画像を登録

```
pathParams: { id }
bodyParams: { moshMediaId }
```

`postMeMediaUploadUrls`（`isPrivate: true`）で発行し PUT を済ませた `moshMediaId` を、会員サイトのアセットとして登録する。レスポンスは `{ assetId }` で、これをコンテンツ（`postCreatorMembershipSiteContents` / `patchCreatorMembershipSiteContent`）またはフォルダ（`postCreatorMembershipSiteFolders` / `patchCreatorMembershipSiteFolder`）の `thumbnailAssetId` に渡す。

- 画像の変換が終わるまでは「画像の処理が完了していません」と返る。時間をおいて同じ `moshMediaId` で呼び直す（PUT はやり直さない）。数分続くなら変換に失敗しているので発行からやり直す
- 同じ `moshMediaId` で呼び直しても、新しく作らず同じ `assetId` を返す
- 弾かれるのは次の場合: ログイン中のクリエイターが `postMeMediaUploadUrls` で発行した ID でない（ファイル共有の画像アップロード等、別のツールで作った画像も含む）、画像として見つからない（`applicationPdf` 等で発行した ID を含む）、形式が JPEG・PNG・WebP 以外、100MB 超
- 登録したアセットは会員サイトに結びつかず、同じクリエイターの別サイトのコンテンツにも指定できてしまう。登録したサイトのコンテンツにだけ使う
