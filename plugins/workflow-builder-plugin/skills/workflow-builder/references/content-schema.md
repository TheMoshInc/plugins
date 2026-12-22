# ワークフローコンテンツ構造リファレンス

`patchCreatorScenario` の `stages` フィールドに渡す JSON の詳細仕様（プロダクト呼称は「ワークフロー」、API / JSON のキー名は `scenario*`）。

## ライフサイクル

```
INACTIVE  : 停止中（作成直後 / 一時停止）
ACTIVE    : 有効（稼働中）
ARCHIVED  : アーカイブ済（事実上の廃止）
```

`getCreatorScenarios` のクエリ enum だけ別物で、`"INACTIVE_ACTIVE"` / `"ARCHIVED"` の2値のみ。

### ライフサイクルの遷移

作成直後は必ず `INACTIVE`。`INACTIVE` / `ACTIVE` / `ARCHIVED` 間の遷移は `patchCreatorScenariosLifecycle` で行う。`ACTIVE` 化（公開）時のみ、参照リソースの実在と同時稼働数の上限が確認され、満たさない場合は理由を示すエラーが返る。

## stages の全体構造

```json
{
  "stages": [
    {
      "trigger": { /* triggerType と1つの実フィールド + 残り全て null */ },
      "action":  { /* actionType と1つの実フィールド + 残り全て null */ }
    },
    {
      "action":  { ... }
    }
  ]
}
```

通常パターンは「先頭 stage のみ `trigger` を持ち、以降は `trigger` フィールド自体を省略する」。`trigger: null` は Zod バリデーションで弾かれるため使用禁止。

## 検査の二層構造: 構文解析 → 意味解析

ワークフローの JSON を点検するときは、コンパイラと同じ順序で**構文 → 意味**の二層に分けて見る。順序を守る理由は、構文が壊れている JSON に意味の検査を当てても結果が信用できないため。

二層の分岐点は「API が弾くか」ではなく、**判定結果が個々の対象者（コンタクト／ゲスト）のデータに依存するか**。API が通してしまう設定でも、対象者が誰であっても一律に失敗する・意図と異なる動作になるものは構文側に置く。同一テナント内の設定状態（参照リソースの実在・他ワークフローの公開状態）は対象者ごとに変わらないので、これだけで決まるものも構文側に含める。

| 層 | 見るもの | 弾かれるタイミング |
|---|---|---|
| **構文解析**（字句解析を含む） | ワークフロー単体の JSON 構造、または同一テナント内の設定状態だけから、**対象者が誰であっても一律に**判定できるもの。①フィールド型・enum 値・「対応する 1 サブフィールドだけ実オブジェクト、残りは `null`」の規律・ID の型・`messages[]` の形（本ファイル「trigger の構造」〜「ID の型一覧」）②木の整形性＝WAIT_TIME 終端禁止・両 branch 空禁止（[best-practices.md](best-practices.md) の「ノード接続ルール」）③参照整合性＝参照先の実在、流入経路・LINEキーワード応答・リッチメニューが属する LINE 公式アカウントとワークフローの一致、`urlActions[].url` と本文 URL の一致、`urlActions` と `isTrackingEnabled` の組み合わせ、`messages` 空配列（本ファイル「TEXT の `urlActions`」「INACTIVE 状態の PATCH 検証」＋ best-practices「トリガー × アクションの相性」「メッセージ内容の参照整合性」）④埋め込み変数の使用可否（「埋め込み変数」対応表。使えるかどうかは trigger × action の組み合わせだけで決まる）⑤同一ワークフロー内の順序矛盾（タグ付与前にそのタグで判定している構成は、判定時点でタグが必ず未付与なので構造上100%falseになる） | ①と③の一部（PATCH 時の参照 ID 実在検証・公開時の流入経路・LINEキーワード応答のチャンネル一致）は API が 400 で弾く。それ以外は API は弾かず、実行時に**対象者を選ばず一律に**失敗する（`urlActions` + `isTrackingEnabled: false`）か、エラーにならず一律に意図と異なる動作になる（両 branch 空・順序矛盾・URL 不一致・埋め込み変数の空文字）。弾かれなくても対象者非依存なので構文側 |
| **意味解析** | 個々の対象者の属性・その時点の状態で**結果が変わる**もの。①トリガーが供給する識別子と action / condition が要求する識別子の適合＝コンタクト↔MOSH ID の紐付け有無（後述「コンテキスト適合表」の △）②`SEND_EMAIL` の宛先＝メールアドレス保有（同表 ※4）③LINE 系ステップの対象＝該当 LINE 公式アカウントの友だち状態・ブロック（同表 ※5）④**テナント横断の充足性**＝①の紐付けが成立する入口（トラッキング有効 URL の配信）がテナント内の他ワークフロー・一斉配信に存在するか、`CONDITION` の一時点判定では拾えない「直後・いつでも」の意図を担う専用トリガーのワークフローが存在するか（「CONDITION は一時点の判定」節） | **保存・公開では弾かれない**。対象者ごとに成否が分かれ、失敗した対象者は `FAILED`（後続ステップも打ち切り）になる。構造だけでは「失敗しうる」までしか言えず、対象者の状態（紐付け・メール保有・友だち状態）をユーザーに確認して初めて判定できる。④はワークフロー単体では判定できず、テナント内の他のワークフロー・一斉配信を横断して裏取りする（具体的な調べ方は [best-practices.md](best-practices.md) の「単一ワークフローで閉じない要件」参照） |

> **確認済みの事実**: API スキーマは `triggerType` と `actionType` を独立した enum として持ち、trigger 種別によって置ける action 種別を**構造的には制限していない**（両者を突き合わせる相互制約のバリデーションは無い）。公開時の相互チェックも「LINE 関連の trigger / action があるならワークフローに `creatorLineChannelId` が必須」「流入経路が属する LINE 公式アカウントとワークフローの `creatorLineChannelId` が一致」「LINEキーワード応答が属する LINE 公式アカウントとワークフローの `creatorLineChannelId` が一致」の 3 点だけ。したがってトリガー × ステップの組み合わせはどれもスキーマを通り、動くかどうかは対象者の紐付け状態に依存する＝**意味解析**の領域。「コンテキスト適合表」で判定する。

## trigger の構造

### triggerType と対応サブフィールド

| triggerType | 対応する非 null サブフィールド | サブフィールドの形 |
|---|---|---|
| `MARKETING_LEAD_BENEFIT_RECEIVED` | `marketingLeadBenefitReceivedTrigger` | `{ benefitId: string }`。特典提供終了により**新規設定は不可**（既存ワークフローの読み取り・維持のみ） |
| `LINE_CHANNEL_CONTACT_REGISTERED` | なし（サブフィールド不要） | LINE公式アカウントはリクエストボディ最上位の `creatorLineChannelId` で指定 |
| `SERVICE_APPLIED` | `serviceAppliedTrigger` | `{ serviceId: string, paymentMethod: "CASH"\|"CARD"\|"BANK_TRANSFER"\|null }` |
| `SERVICE_SCHEDULE_REMINDER` | `serviceScheduleReminder` | `{ serviceId: string, remindTimeType: "RELATIVE"\|"ABSOLUTE", beforeDays: 0-30, hours: 0-23\|null, minutes: 0-59\|null }`。**`remindTimeType` の意味**: `ABSOLUTE` は「`beforeDays` 日前の `hours`:`minutes` 時」（例: 前日18:00 = `beforeDays:1, hours:18, minutes:0`）、`RELATIVE` は「開催の `beforeDays` 日 `hours` 時間 `minutes` 分前」（例: 15分前 = `beforeDays:0, hours:0, minutes:15`、3時間前 = `0, 3, 0`）。`hours` / `minutes` が `null` なら開催時刻と同じ時刻。**1件の予約につき、トリガーが指す時刻に到達した瞬間の1回だけ評価される**。予約された時点でその時刻がすでに過去なら、その予約に対して二度と発火しない（後から追いつかない）。複数タイミングでリマインドしたい場合に `WAIT_TIME` で1本のワークフローへ繋いではいけない理由は [best-practices.md](best-practices.md) の「予約リマインドは複数のトリガーに分ける」参照 |
| `CONTACT_TAG_ADDED` | `contactTagAdded` | `{ contactTagId: number }` |
| `INFLOW_ACTION_CONVERTED` | `inflowActionConverted` | `{ inflowActionId: number }`（流入経路は LINE 公式アカウントに属する。ボディ最上位の `creatorLineChannelId` を流入経路が属するアカウントと一致させること） |
| `INSTALLMENT_PAYMENT_FAILED` | なし（サブフィールド不要） | 詳細フィールドは不要。同一分割回の決済リトライ失敗では再発火しない |
| `SUBSCRIPTION_PAYMENT_FAILED` | なし（サブフィールド不要） | 詳細フィールドは不要。初回失敗のみ発火し、同一請求期間内の決済リトライ失敗では再発火しない |
| `LINE_KEYWORD_RESPONSE_MATCHED` | `lineKeywordResponseMatched` | `{ lineKeywordResponseId: number }`。LINEキーワード応答（LINE 公式アカウントに属する。ボディ最上位の `creatorLineChannelId` を一致させないと公開時に 400）。発火条件: 友だちが送った**テキストメッセージ（ユーザー発信のテキストのみ。再送は無視）の全文が、同じ `creatorLineChannelId` のキーワードと完全一致**（大文字小文字は区別。全角/半角などの正規化の有無は未確認）し、かつキーワード応答が**稼働中（`active`）**のとき。キーワード応答の反応頻度が「初回のみ」（`once`）なら同じ友だちには初回一致の1回だけ、「毎回」（`everyTime`）なら**一致のたびに**ワークフローが起動する（ワークフロー側に重複抑止は無い）。キーワード応答の応答メッセージの ON/OFF に関係なく起動する。対象者は送信したコンタクト（コンタクト ID のみ） |
| `CALENDAR_BOOKING_CONFIRMED` | `calendarBookingConfirmed` | `{ calendarBookingItemId: string, bookingStartAt: string\|null }`。予約の申し込みで開始する。`calendarBookingItemId` は予約メニューの ID（数値の文字列）。`bookingStartAt` は対象にする予約の開始日時（`+09:00` 付き）で、その日時に始まる予約の申し込みだけで開始する。`null` なら全日程が対象。開始条件の絞り込み（`triggerFilter`）は設定できない |
| `SCHEDULED_PROCESSING` | `scheduledProcessing` | `{ targetType: "contactLine"\|"guest"\|"all", scheduleRules: ScheduleRule[] }`。**出来事ではなく日時で発火する唯一のトリガー**で、発火時点の母集団（`targetType` で決まる）を丸ごと対象にする。`targetType` が `contactLine` / `all` の場合はワークフロー最上位の `creatorLineChannelId` が必須。詳細は後述「SCHEDULED_PROCESSING: `scheduledProcessing`」 |

### trigger テンプレート（必ず10フィールド全部指定）

`ScenarioTrigger` 型のサブフィールドは `triggerType` + `triggerFilter` + 8つ。**`triggerFilter`（開始条件の絞り込み）はキーの省略が不可**で、新しく作るときは `null`。`getCreatorScenario` で読んだ値はそのまま残す。ただし読んだ `triggerFilter` が `null` でないまま triggerType（`SCHEDULED_PROCESSING` は `targetType`）を変えると、絞り込みに対応しない開始条件では 400「この開始条件には絞り込みを設定できません。」（`SCHEDULED_PROCESSING` で `targetType` を `contactLine` 以外にした場合は「スケジュール設定開始条件の絞り込みはLINEコンタクト向けのときだけ設定できます。」）になる。このときは、管理画面で付けた開始条件の絞り込みが外れることをユーザーに伝え、了承を得てから `null` にする。`lineChannelContactRegisteredTrigger` は型定義に存在しないため指定禁止。

```json
{
  "triggerType": "CONTACT_TAG_ADDED",
  "triggerFilter": null,
  "marketingLeadBenefitReceivedTrigger": null,
  "serviceAppliedTrigger": null,
  "serviceScheduleReminder": null,
  "contactTagAdded": { "contactTagId": 1 },
  "inflowActionConverted": null,
  "scheduledProcessing": null,
  "lineKeywordResponseMatched": null,
  "calendarBookingConfirmed": null
}
```

⚠️ **`scheduledProcessing` / `lineKeywordResponseMatched` / `calendarBookingConfirmed` はキーの省略が不可**（他のサブフィールドと同じく `required`）。使わないトリガーでも `null` を明示しないと `patchCreatorScenario` が 400 で弾く。

`LINE_KEYWORD_RESPONSE_MATCHED` は `lineKeywordResponseMatched: { "lineKeywordResponseId": <line_keyword_response_id> }` だけを実オブジェクトにし、残り7つと `triggerFilter` を `null` にする（形は上の `CONTACT_TAG_ADDED` と同じ要領）。

`LINE_CHANNEL_CONTACT_REGISTERED` の場合はサブフィールドが全て `null`。LINE公式アカウントはボディ最上位の `creatorLineChannelId` で指定する:

```json
{
  "triggerType": "LINE_CHANNEL_CONTACT_REGISTERED",
  "triggerFilter": null,
  "marketingLeadBenefitReceivedTrigger": null,
  "serviceAppliedTrigger": null,
  "serviceScheduleReminder": null,
  "contactTagAdded": null,
  "inflowActionConverted": null,
  "scheduledProcessing": null,
  "lineKeywordResponseMatched": null,
  "calendarBookingConfirmed": null
}
```

`INSTALLMENT_PAYMENT_FAILED` / `SUBSCRIPTION_PAYMENT_FAILED` も同様にサブフィールドが全て `null`（前提となる既存リソースの確認も不要。トリガー自体に ID を持たない）。

`SCHEDULED_PROCESSING` の場合は `scheduledProcessing` だけを実オブジェクトにする:

```json
{
  "triggerType": "SCHEDULED_PROCESSING",
  "triggerFilter": null,
  "marketingLeadBenefitReceivedTrigger": null,
  "serviceAppliedTrigger": null,
  "serviceScheduleReminder": null,
  "contactTagAdded": null,
  "inflowActionConverted": null,
  "scheduledProcessing": {
    "targetType": "contactLine",
    "scheduleRules": [
      {
        "frequency": "weekly",
        "interval": 1,
        "startDate": "2026-10-01",
        "hour": 10,
        "minute": 0,
        "daysOfWeek": ["saturday"],
        "daysOfWeekBySetPos": null,
        "daysOfMonth": null,
        "endCondition": null
      }
    ]
  },
  "lineKeywordResponseMatched": null,
  "calendarBookingConfirmed": null
}
```

### SCHEDULED_PROCESSING: `scheduledProcessing`

日時で発火するトリガー。他のトリガーが「1人に起きた出来事」を起点にするのに対し、これは**発火時点の母集団全員**に対して一斉に実行が作られる。

`scheduledProcessing` のフィールドは 2 つ（どちらも必須）:

| フィールド | 型 | 内容 |
|---|---|---|
| `targetType` | `"contactLine"` \| `"guest"` \| `"all"` | 対象母集団。`contactLine`=該当 LINE 公式アカウントの LINE コンタクト（ブロック・無効を除く）／`guest`=クリエイターの MOSH ゲスト（購入者）／`all`=両方。`contactLine` と `all` は**ワークフロー最上位の `creatorLineChannelId` が必須**（未設定だと稼働できない）。`all` は LINE コンタクトと紐付け済みのゲストを重複除外するので、同じ人に二重配信はされない |
| `scheduleRules` | 配列（**最大1件**） | 発火スケジュール。下書き中は空配列 `[]` を許容するが、公開（`ACTIVE` 化）には1件必須。複数化を見込んで配列だが、現状2件以上は保存できない |

`scheduleRules[]` の各要素（`scenarioScheduledProcessingScheduleRule`。**全フィールド指定必須**、使わないものは `null` を明示）:

| フィールド | 型 | 内容 |
|---|---|---|
| `frequency` | `"once"` \| `"daily"` \| `"weekly"` \| `"monthly"` | 発火頻度。`once` は `startDate` に1回だけ |
| `interval` | integer 1-50 \| null | 繰り返し間隔（`daily`=日、`weekly`=週、`monthly`=月）。`once` のときは `null`、それ以外は指定必須 |
| `startDate` | string `YYYY-MM-DD` | 発火の起点日（`once` では発火日そのもの）。この日以降が発火対象 |
| `hour` | integer 0-23 | 発火時刻の時（Asia/Tokyo） |
| `minute` | integer 0-59 | 発火時刻の分（Asia/Tokyo） |
| `daysOfWeek` | `["monday"..."sunday"]`（**1件のみ**）\| null | `weekly` のとき、または `monthly` の第n曜日指定のときに指定。それ以外は `null` |
| `daysOfWeekBySetPos` | integer 1-5 \| null | 第n曜日指定の n。`daysOfWeek` とセットで「第n の指定曜日」を表す（`monthly` の第n曜日指定のときのみ）。それ以外は `null` |
| `daysOfMonth` | `[1-31]`（**1件のみ**）\| null | `monthly` の日付指定のときに指定。それ以外は `null` |
| `endCondition` | object \| null | 繰り返しの終了条件。`frequency` が `once` 以外のときに指定できる。終了条件を設けないなら `null` |

`endCondition` の形（`type` / `count` / `date` の3フィールド必須。`count` と `date` は**同時指定不可**で、使わない側を `null` にする）:

```json
{ "type": "count", "count": 10, "date": null }
```
```json
{ "type": "date", "count": null, "date": "2026-12-31" }
```

`frequency` 別の組み合わせ（この組み合わせ以外は指定しない）:

| frequency | interval | daysOfWeek | daysOfWeekBySetPos | daysOfMonth |
|---|---|---|---|---|
| `once` | `null` | `null` | `null` | `null` |
| `daily` | 1-50 | `null` | `null` | `null` |
| `weekly` | 1-50 | 1件 | `null` | `null` |
| `monthly`（日付指定: 毎月15日） | 1-50 | `null` | `null` | 1件 |
| `monthly`（第n曜日指定: 第1土曜日） | 1-50 | 1件 | 1-5 | `null` |

⚠️ **存在しない日はスキップされる**（繰り越されない）。`monthly` で `daysOfMonth: [31]` にすると2月・4月等は発火せず、第n曜日指定もその月に該当曜日が n 回無ければ（例: 第5土曜日）その月は発火しない。「毎月必ず1回」を意図しているなら 28 日以前か第1〜4曜日を選ぶようユーザーに確認する。日時はすべて日本時間（Asia/Tokyo）として解釈される。

## action の構造（POST 用 = `scenarioAction`）

### actionType と対応サブフィールド

| actionType | 対応する非 null サブフィールド | サブフィールドの形 |
|---|---|---|
| `SEND_EMAIL` | `sendEmail` | `{ subject: string(最大50字), message: string, isTrackingEnabled: boolean }` |
| `SEND_LINE_MESSAGE` | `sendLineMessage` | `{ messages }`（トップレベルは `messages` のみ。`messageType` / `isTrackingEnabled` は各要素内に置く。後述） |
| `WAIT_TIME` | `waitTime` | `{ waitTimeType, actionDate: date\|null, actionAfterDays: 0-30, actionHours: 0-23\|null, actionMinutes: 0-59\|null }` |
| `CONDITION` | `condition` | `{ conditionType, branches[], conditionXxx }`（後述） |
| `ADD_CONTACT_TAG` | `addContactTag` | `{ contactTagId: number }` |
| `REMOVE_CONTACT_TAG` | `removeContactTag` | `{ contactTagId: number }` |
| `LINK_LINE_RICH_MENU` | `linkLineRichMenu` | `{ lineRichMenuId: number }` |
| `UNLINK_LINE_RICH_MENU` | （なし） | 全詳細フィールド `null` |

どの actionType でも、上の詳細フィールドとは別に `isContinueOnFailure`（boolean・必須）を付ける（後述）。

### action テンプレート（必ず9フィールド全部指定）

```json
{
  "actionType": "SEND_EMAIL",
  "sendEmail": {
    "subject": "ウェルカムメッセージ",
    "message": "ご登録ありがとうございます。",
    "isTrackingEnabled": true
  },
  "sendLineMessage": null,
  "waitTime": null,
  "condition": null,
  "addContactTag": null,
  "removeContactTag": null,
  "linkLineRichMenu": null,
  "isContinueOnFailure": false
}
```

### `isContinueOnFailure`（失敗しても次のステップへ進む）

- `false`: そのステップで失敗した人は、そこでワークフローが止まる（従来の動作）。本ファイル・best-practices の「後続ステップも打ち切り」はこの場合の話
- `true`: 失敗した人も次のステップへ進む。そのステップの実行は「失敗」ではなく「スキップ」として記録され、理由のコード（`errorCode` / `errorDetailCode`）は失敗と同じ体系で残る。エラーの種類（LINE 未連携・ブロック・コンタクト不在・送信エラー等）では区別しない
- `WAIT_TIME` と `CONDITION` では無視され、`true` を送っても `false` で保存される（条件分岐の判定に失敗した人は、この設定に関係なく止まる）
- `true` にしても失敗自体は防げない。コンテキスト適合表の △（紐付け未成立）や配信上限は、ステップを飛ばして次へ進むだけになる。「確実に届く」とは伝えない

## actionType 別: 個別フィールド詳細

### SEND_LINE_MESSAGE: `sendLineMessage`

`sendLineMessage` はトップレベルに `messages` の**1フィールドのみ**（`type` や `isTrackingEnabled` を
トップレベルに置かない）。`messages` は **最大5件の配列**（スキーマ上は0件も許容されるが下書き専用。稼働させるには1件以上必要）で、各要素が自分自身の `messageType`
（大文字・種別を判別するリテラル）を持つオブジェクト。**`messages: ["文字列", ...]` のような
プレーン文字列配列は誤り**（TEXTタイプであっても、必ず `{ messageType: "TEXT", text, ... }` の
オブジェクトを1件ずつ並べる）。

```json
{
  "messages": [
    {
      "messageType": "TEXT",
      "text": "こんにちは！",
      "isTrackingEnabled": false,
      "urlActions": null
    },
    {
      "messageType": "TEXT",
      "text": "もう一通テキストを送ります",
      "isTrackingEnabled": false,
      "urlActions": null
    }
  ]
}
```

`messages[]` 各要素の形（`messageType` で判別。5種類）:

| messageType | 対応フィールド | 制約 |
|---|---|---|
| `TEXT` | `text: string(1-5000)`, `isTrackingEnabled: boolean`, `urlActions: UrlAction[] \| null` | 1メッセージにつき本文1件（配列ではない） |
| `CAROUSEL` | `altText: string(1-50)`, `carousels: CarouselItem[]` | carousels は1〜4件 |
| `IMAGE_CAROUSEL` | `altText: string(1-50)`, `imageCarousels: ImageCarouselItem[]` | imageCarousels は1〜4件 |
| `VIDEO` | `muxAssetId: number`, `previewMoshImageId: string` | — |
| `RICH_MESSAGE` | `altText`, `imageUrl`, `imageWidth(300-1024)`, `imageHeight(300-1024)`, `splitPattern`, `cells: RichMessageCell[]` | 1枚画像を分割しマスごとにタップ設定。cells の要素数は splitPattern に対応（後述） |

いずれのタイプも `messages` 配列の**要素数は最大5件**（同じ `messageType` に限らず、TEXTとCAROUSEL等を混在させてもよい）。

**TEXT の `urlActions`**（本文中のURLタップでコンタクトタグを操作したい場合のみ設定。不要なら `null`）:
```json
"urlActions": [
  {
    "url": "https://example.com/guide",
    "postbackActions": [
      { "postbackActionType": "addContactTag", "contactTagId": 1 }
    ],
    "urlExpiration": null
  }
]
```
- `url` — 本文中に含まれるURLと完全一致でキーにする
- `postbackActions` — 1〜3件。`postbackActionType` は `"addContactTag"` | `"removeContactTag"`（+ `contactTagId`）。`null` もありうる（管理画面で URL に有効期限だけを付けた要素を読んだとき）
- ⚠️ **`urlActions` を設定するメッセージは `isTrackingEnabled: true` が必須**。`isTrackingEnabled: false` のまま `urlActions` を 1 件以上入れると、保存・公開は通るが**実行時に「トラッキング無効ではアクションは使用できません」で `FAILED`** になり、そのコンタクトの後続ステップも打ち切られる（保存時・公開時のガードは無い）。`urlActions` 不要なら `null`、使うなら `isTrackingEnabled: true` の組み合わせだけが有効

**`urlExpiration`（URL の有効期限）**: TEXT の `urlActions[]` の要素・CarouselItem・ImageCarouselItem・RichMessageCell の4か所にあり、**どれもキーの省略は不可**（省略すると入力検証で弾かれ、保存できない）。
- 新しく作る要素は `null`（期限なし）にする
- `getCreatorScenario` で読んだ要素を送り返すときは、**値をそのまま残す**。`stages` は配列まるごとの置き換えなので、`null` にすると管理画面で設定した期限が黙って消える
- 期限を新しく付ける・変えることはこのスキルでは行わない。頼まれたら、MOSH の管理画面のワークフロー編集で設定するよう案内する（使えるかはアカウントによって異なる）
- 値の形は `{ "expirationType": "relative", "afterDays": 0-30, "afterHours": 0-23, "afterMinutes": 0-59 }`（送信からの時間）。期限が付いた URL を含む TEXT メッセージの `isTrackingEnabled` を `false` にすると 400 になる（期限は計測用の短縮 URL に付くため）
- 403「URL の有効期限は利用できません。」が返ったら、`null` にして送り直さない（期限が消える）。そのアカウントでは期限付きのまま MCP から編集できないことを伝え、管理画面での編集を案内する

CarouselItem の形（`postbackActions`・`urlExpiration` はキー省略不可。設定しない場合は `null` を明示する）:
```json
{
  "imageUrl": "https://...",
  "title": "タイトル(1-40)",
  "text": "本文(1-60)",
  "buttonText": "ボタン(1-20)",
  "buttonUrl": "https://...（設定しない場合は null）",
  "postbackActions": null,
  "urlExpiration": null
}
```
- `postbackActions` — ボタンタップ時に実行するアクション（1〜3件。キー自体の省略は不可で、設定しない場合は `null` を明示）。
  `postbackActionType` は `"sendMessage"`（+ `messages: [{ messageType: "text"（小文字）, message: string }]` で自動返信）
  | `"addContactTag"` | `"removeContactTag"`（+ `contactTagId`）。
  ⚠ `sendMessage` の内側の `messageType` は**小文字 `"text"`**（トップレベルの `messages[].messageType` の
  大文字 `"TEXT"` とは綴りが異なるので混同しない）。

ImageCarouselItem の形（`postbackActions`・`urlExpiration` の仕様は CarouselItem と同じ）:
```json
{
  "image": "https://...",
  "url": "https://...（設定しない場合は null）",
  "postbackActions": null,
  "urlExpiration": null
}
```

**画像・動画を MCP から上げられるのは、シェル（Bash など）を実行できる環境だけ**: 下の `CAROUSEL`/`IMAGE_CAROUSEL`/`RICH_MESSAGE` の画像、`VIDEO` の動画とサムネイルは、MCP が発行した URL へファイル本体を `curl` で送る手順で、この送信は MCP が代行しない。最初に、手元のファイルを読めて、外部の URL へ送信できるシェルがあるかで分ける（シェルがあっても、ファイルが見えない・外へ送れない環境は「使えない」側）。分からなければ、`curl` の PUT が失敗した時点で「使えない」側に切り替える。

- **シェルが使える（Claude Code・Codex など）**: 下の手順で上げる。上げる前に容量を測り（`wc -c < "<ファイルパス>"` など）、上限（画像 10MB、動画のサムネイル 1MB、動画 200MB）を超えていたら上げない。リッチメッセージの画像は縦横も測り（macOS は `sips -g pixelWidth -g pixelHeight "<ファイルパス>"`、それ以外は `file "<ファイルパス>"` の出力にある `W x H` か ImageMagick の `identify -format "%w %h" "<ファイルパス>"`）、縦横それぞれ 300〜1024px で、高さが幅の3倍以下であることを確かめる。どれでも測れないときは推測せず、ユーザーに縦横を確認する。測った値を `imageWidth` / `imageHeight` に入れる。条件を外れたときの縮小・切り抜き・形式変換はユーザーの意図を変えるので、どうするか確認してから行う
- **シェルが使えない（Claude のデスクトップ・Web、ChatGPT など）**: 手元のファイルは MCP から上げられない。ただし、ユーザーが実在する公開の画像URLを持っている場合（`CAROUSEL`/`IMAGE_CAROUSEL`/`RICH_MESSAGE`）や、管理画面などで上げ済みの画像の ID を渡された場合（`previewMoshImageId`。下の「ユーザーから ID を渡された場合」で確かめる）は、MCP だけで設定できる。リッチメッセージに外部の URL を使うときは寸法を測れないので、`imageWidth` / `imageHeight` をユーザーに確認する。それ以外は、ワークフロー本体を MCP で作り、画像・動画のメッセージだけ MOSH の管理画面のワークフロー編集で足してもらう。そのワークフローの編集画面の URL（`<接続先の環境のホスト>/creator/scenarios/<ワークフローの id>/edit`。本番なら `https://mosh.jp/creator/scenarios/<id>/edit`。id は `postCreatorScenario` の返り値）を伝える。案内では条件を数値で伝える（画像は JPEG か PNG・10MB 以下、リッチメッセージの画像は縦横 300〜1024px・高さは幅の3倍まで、動画は mp4・200MB 以下、動画のサムネイルは JPEG か PNG・1MB 以下）。画像の URL・`moshMediaId`・`muxAssetId` を推測して入れない

**`CAROUSEL`（`imageUrl`）/ `IMAGE_CAROUSEL`（`image`）/ `RICH_MESSAGE`（`imageUrl`）の画像は MCP からアップロードできる（MCP対応済み）**: これらはスキーマ上 `format: uri` の単なる文字列で、ID ではなく URL を入れる。ユーザーから渡された画像ファイルがある場合、`VIDEO` の `previewMoshImageId` と同じ手順で**公開の画像**として上げ、その画像の URL を組み立てて `imageUrl`/`image` に設定する。

1. 画像は **JPEG か PNG** に限る（LINE が受け付ける形式。WebP・GIF はアップロードできても配信で使えない）
2. 下の「`previewMoshImageId` の取得方法」の手順1〜3と同じ手順（`postCreatorMediaUploadUrls` → `uploadUrl` へ PUT → `getMeMediaImage` で `ready` を確かめる）で、`ready` になった `moshMediaId` を得る。ユーザーから `moshMediaId` を渡された場合は、下の「ユーザーから ID を渡された場合」で確かめてから使う
3. `<接続先の環境のホスト>/images/<moshMediaId>` を組み立てて設定する。ホストは本番なら `https://mosh.jp`。接続先が分からなければユーザーに確認し、推測しない。`moshMediaId` を推測・創作しない

- **ファイル共有（`postCreatorMaterialImageUpload` / `postCreatorMaterialImage`）で上げた画像と、その共有URL（`/materials/<slug>`）は使わない。** 共有URLは画像そのものではなく閲覧用のページを返すため、LINE で画像として表示されない（ファイル共有の画像自体も非公開で、ID を流用しても使えない）
- **`getCreatorMaterialImage` が返す `imageUrl`（画像本体URL）も使わない。** 発行から1時間で切れる署名付きURLで、時間をおいて配信するワークフローでは配信時に画像が表示されない

ユーザーが既に実在する外部の画像URLを持っている場合は、`VIDEO`と異なりそのまま使ってよい（MOSHホスト画像である必要はない）。

**VIDEO の `muxAssetId` の取得方法（MCP対応済み）**: `muxAssetId` は捏造・流用不可。ユーザーから渡された mp4 を以下の手順で MCP からアップロードして採番する。

1. `postCreatorLineMessageMuxAsset` を呼ぶ（引数無し）。レスポンス `{ id (=muxAssetId), uploadUrl }` を受け取る
2. `uploadUrl`（署名付きURL）へ Bash で `curl -X PUT --data-binary @<file> "<uploadUrl>"`。**200MB まで**。この PUT は MCP が代行しないので自分で実行する
3. `getCreatorLineMessageMuxAsset`（`pathParams: { id: muxAssetId }`）を**10秒間隔**でポーリングし、`staticRenditions` に `name: "highest.mp4"` かつ `status: "ready"` の要素が現れるまで待つ（`playbackId` が空文字の間はまだ未完了）。`status` が `ERRORED` になったら 1. からやり直す
4. 完了したら `muxAssetId` をそのまま `VIDEO` メッセージの `muxAssetId` に使う

この手順で得られる `muxAssetId` はワークフローとは独立に MOSH 側へ保存される（どの `messages[]` にも紐付けなくても失われない）。ただし **`previewMoshImageId` が無いまま `VIDEO` メッセージだけ先に保存することはできない**理由は次項の末尾を参照。

**`previewMoshImageId`（動画のサムネイル代わりに表示する静止画）の取得方法**: `muxAssetId` と異なりサーバー側で実在検証されないため、捏造すると「保存はできるが配信時に壊れた画像になる」無言の失敗になる。`previewMoshImageId` は MOSH 共通の「Core Media（画像）」ID で、**公開**の画像でなければならない。次の手順で取得する。

1. `postCreatorMediaUploadUrls` に `name`（拡張子つきのファイル名）と `mimeType`（JPEG は `image/jpeg`、PNG は `image/png`）を渡し、`moshMediaId` と `uploadUrl` を受け取る。画像は公開で、今いるテナントのオーナーの持ち物として作られる
2. `uploadUrl`（**発行から15分で失効**）へ Bash で `curl -sS -X PUT --fail-with-body --upload-file "<ファイルパス>" "<uploadUrl>"` を実行する（Content-Type は不要）。失効後に失敗したら手順1からやり直す（`moshMediaId` も変わるため古い値は使わない）
3. `getMeMediaImage`（`pathParams: { moshMediaId }`）で処理状況を確かめる。`processing` なら10秒ほど待って取り直す（最大6回）。`failed`、または6回とも `processing` なら手順1からやり直す。やり直しても同じなら、保存せずユーザーに伝える
4. `ready` になった `moshMediaId` を `previewMoshImageId` に設定する

**ユーザーから ID を渡された場合**（「アップロード済み」など）も、保存の前に手順3と同じく `getMeMediaImage` で確かめる。

- `ready`: 使う
- `failed`、または6回とも `processing`: その ID では保存しない。元の画像ファイルをもらって手順1から上げ直す（シェルが使えない環境では、管理画面で足してもらう）
- 404（見つからない）: ログイン中の本人がその ID を発行した記録が無い、という意味で、画像が壊れているとは限らない（ほかのメンバーが上げた画像や、記録が残るようになる前に上げた画像でも 404 になる）。ID の写し間違いが無いか、MOSH に上げ済みの公開の画像の ID か（ファイル共有の画像ではないか）をユーザーに確かめ、そうだと確認できたときだけ使う。確認できなければ使わず、`failed` と同じく上げ直す

**`postMeMediaUploadUrls` は使わない。** ログイン中の本人の持ち物になるため、チームに切り替えたメンバーが上げると、そのメンバーが退会したときに画像が消え、配信で画像が表示されなくなる。

**ファイル共有（`postCreatorMaterialImageUpload` / `postCreatorMaterialImage`）で上げた画像は使わない。** ファイル共有の画像は非公開のため、サムネイルとして表示できない。確実な取得経路が用意できない場合（ユーザーが画像を渡せない等）は、捏造せず VIDEO メッセージの追加を保留してユーザーに相談する。

**`messages[]` の各要素はスキーマ上 `previewMoshImageId` が必須（`min(1)` の文字列）で、これは PATCH（下書き保存）時にも構造検証される。** `benefitId`/`serviceId` のように「保存は通り、稼働時にだけ検証される」参照IDとは扱いが異なり、`VIDEO` メッセージオブジェクトを `messages[]` に入れる時点で両方揃っていないと 400 になる。「`muxAssetId` だけ入れて `previewMoshImageId` は後で埋める」という半端な `VIDEO` メッセージは保存できない。`messages` 配列自体は0件のままでも下書き保存できるため、動画メッセージを保留する場合は配列からその要素を外しておく。

RichMessageCell の形（`postbackActions`・`urlExpiration` の仕様は CarouselItem と同じ。`cells` の要素数は
`splitPattern` に対応: `ONE_BLOCK`=1 / `LEFT_RIGHT_SPLIT`=2 / `TOP_BOTTOM_SPLIT`=2 / `GRID_FOUR`=4。
マスは左上から右下への行優先順）:
```json
{
  "url": "https://...（設定しない場合は null）",
  "postbackActions": null,
  "urlExpiration": null
}
```

### WAIT_TIME: `waitTime`

```json
{
  "waitTimeType": "RELATIVE",
  "actionDate": null,
  "actionAfterDays": 3,
  "actionHours": 10,
  "actionMinutes": 0
}
```

**起点は waitTimeType で変わる**。`RELATIVE` / `ABSOLUTE` は直前ステップの実行時刻が起点で、`actionHours` / `actionMinutes` の解釈だけが異なる。`FIXED` はカレンダー日付の絶対日時。

- `actionAfterDays`（0-30）は RELATIVE / ABSOLUTE の相対加算日数（起点に N 日を足す）。FIXED では 0。
- `actionDate` は FIXED のみ YYYY-MM-DD。RELATIVE / ABSOLUTE は null。
- `waitTimeType: "RELATIVE"` — `actionHours` / `actionMinutes` は起点の時刻に**加算する**時間・分（「起点から N日 H時間 M分 後」）。`null` のフィールドは加算なし。
- `waitTimeType: "ABSOLUTE"` — `actionAfterDays` 日後の日付に、時刻を `actionHours:actionMinutes` へ**セット**する（クロック時刻指定）。`actionHours` と `actionMinutes` のどちらかでも `null` なら時刻セットは行われず、起点の時刻がそのまま維持される。
- `waitTimeType: "FIXED"` — `actionDate` の日付に、時刻を `actionHours:actionMinutes` へセットする（Asia/Tokyo）。時分は必須。稼働時に指定日時が過去だと 400。
- `actionHours` / `actionMinutes` は RELATIVE / ABSOLUTE では `nullable: true`（時刻指定なしも可）。FIXED では必須。
- ⚠️ RELATIVE / ABSOLUTE で計算結果の実行時刻が現在より過去になると、後続ステップはスケジュールされずそこで停止する（ユーザーへの通知は無い）。「配信されない」という相談の典型パターンなので、待機日数・時刻の設定はユーザーの意図（起点からの相対か、特定の時刻に揃えたいか、カレンダー日付か）を確認してから `RELATIVE` / `ABSOLUTE` / `FIXED` を選ぶ。
- 待機0（結果が起点と同時刻になる設定）は即時実行される。

### CONDITION: `condition`

`conditionType` に応じてサブフィールドが切り替わるネスト構造。

```json
{
  "conditionType": "CONTACT_TAG",
  "branches": [
    { "matchValue": true,  "stages": [ { "action": { ... } } ] },
    { "matchValue": false, "stages": [ { "action": { ... } } ] }
  ],
  "conditionServiceApplicationStatus": null,
  "conditionContactTag": { "contactTagId": 1 },
  "conditionAutoWebinarParticipation": null,
  "conditionAutoWebinarWatchTime": null,
  "conditionBankTransferStatus": null
}
```

`condition` のサブフィールドは `conditionType` + 5つ（全て指定必須。対応する1つだけ実オブジェクト、残り4つは `null`）。

| conditionType | 対応する非 null サブフィールド | 形 |
|---|---|---|
| `SERVICE_APPLICATION_STATUS` | `conditionServiceApplicationStatus` | `{ serviceId: string, serviceApplicationStatus: "APPLIED" }` |
| `CONTACT_TAG` | `conditionContactTag` | `{ contactTagId: number }` |
| `AUTO_WEBINAR_PARTICIPATION` | `conditionAutoWebinarParticipation` | `{ autoWebinarId: number }`（オートウェビナーへの参加有無。ID は `getCreatorAutoWebinars` で取得可） |
| `AUTO_WEBINAR_WATCH_TIME` | `conditionAutoWebinarWatchTime` | `{ autoWebinarId: number, metricType: "WATCH_POSITION"\|"TOTAL_PLAY_TIME", thresholdSeconds: number(0-86400) }`（オートウェビナーの視聴時間条件。`WATCH_POSITION`=到達した最大視聴位置、`TOTAL_PLAY_TIME`=視聴した総再生時間。`thresholdSeconds`は「以上」で判定。ID は `getCreatorAutoWebinars` で取得可） |
| `BANK_TRANSFER_STATUS` | `conditionBankTransferStatus` | `{ serviceId: string, bankTransferStatus: "PENDING"\|"COMPLETED"\|"REJECTED"\|"CANCELED" }`（対象ゲストの指定プラン・サービスへの注文が、指定した銀行振込の振込状況に一致するかで分岐。`PENDING`=振込待ち・未入金、`COMPLETED`=振込完了・入金の反映待ちを含む、`REJECTED`=振込期限切れ、`CANCELED`=キャンセル。クレジットカード等、銀行振込以外の支払い方法の申し込みは常に「一致しない」側に進む） |

`branches` の各要素:
- `matchValue: boolean` — 条件にマッチしたら true 側、外れたら false 側を実行
- `stages: Stage[]` — その分岐で実行する一連のステージ（再帰構造）

#### CONDITION は「一時点の判定」— 常時待ち受けたいなら専用トリガーが要る

`CONDITION` は、実行がそのステージに**到達した瞬間に 1 回だけ**評価される（WAIT_TIME の待機明けなど）。到達より後に状態が変わっても再評価されず、到達より前に起きた出来事にも即時には反応しない。したがって「◯◯したら**すぐに**」「◯◯したら**いつでも**」という要件は、`CONDITION` を含むワークフローをどう直しても実現できず、その出来事を**起点にする別ワークフロー**（専用トリガー）が必要になる。

専用トリガーが存在する conditionType は次の 2 つだけ（trigger 種別一覧は本ファイル「triggerType と対応サブフィールド」）:

| conditionType（一時点の判定） | 対応する専用 triggerType（出来事の直後に起動） | 同一対象と見なす条件 |
|---|---|---|
| `SERVICE_APPLICATION_STATUS` | `SERVICE_APPLIED` | `conditionServiceApplicationStatus.serviceId` と `serviceAppliedTrigger.serviceId` が一致（文字列比較）。`paymentMethod` を絞っていると一部の申込では起動しない |
| `CONTACT_TAG` | `CONTACT_TAG_ADDED` | `conditionContactTag.contactTagId` と `contactTagAdded.contactTagId` が一致。`CONTACT_TAG_ADDED` は**新規付与のときだけ**発火する（同表） |
| `BANK_TRANSFER_STATUS` | **無し** | — |
| `AUTO_WEBINAR_PARTICIPATION` / `AUTO_WEBINAR_WATCH_TIME` | **無し** | — |

専用トリガーが無い 3 つの conditionType に「即時反応」の要望が出た場合は、トリガー一覧に該当するものが無い事実だけを伝える（同じ論法で別のトリガーを代用案として捏造しない）。ヒアリングでの確認文・既存ワークフローの探し方は [best-practices.md](best-practices.md) の「単一ワークフローで閉じない要件」参照。

### ADD_CONTACT_TAG / REMOVE_CONTACT_TAG

```json
{ "contactTagId": 1 }
```

## PATCH 専用: `scenarioActionForUpdate` 差分

`patchCreatorScenario` の `stages[].action` は **`scenarioActionForUpdate`** 型を使う。差分は **`condition` フィールドだけ**:

- POST 用: `condition` は `scenarioActionCondition`
- PATCH 用: `condition` は `scenarioActionConditionForUpdate`

両者の違いは `branches[].stages[].action` の型:

- POST 側 (`scenarioActionConditionBranch`): `action` も `scenarioAction` で完全な型定義
- PATCH 側 (`scenarioActionConditionBranchForUpdate`): `action` は `additionalProperties: true` の汎用オブジェクト扱い（循環参照を避けるため。サーバー側で再帰 zod 検証）

PATCH で分岐内アクションを組むときは、型エラーが出にくいぶん**仕様逸脱の検知が遅れる**ことに留意。content-schema の制約は同等に満たす必要がある。

## ID の型一覧

| フィールド | 型 | 例 |
|---|---|---|
| `id`（ワークフロー・ステージ・トリガー・アクション） | integer | `<scenario_id>` |
| `serviceId` | **string**（数値文字列） | `"<service_id>"` |
| `benefitId` | **string**（数値文字列） | `"<benefit_id>"` |
| `contactTagId` | integer | `<contact_tag_id>` |
| `inflowActionId` | integer | `<inflow_action_id>` |
| `lineKeywordResponseId` | integer | `<line_keyword_response_id>` |
| `creatorLineChannelId` | integer | `<creator_line_channel_id>` |
| `autoWebinarId` | integer | `<auto_webinar_id>` |
| `muxAssetId` | integer | `<mux_asset_id>` |
| `previewMoshImageId` | string | `"<preview_mosh_image_id>"` |
| `handle`（stage） | string (uuid) | `"<stage_handle_uuid>"` |

## コンテキスト適合表（意味解析の中核）

「検査の二層構造」で言う意味解析の中核。**先頭 stage の `triggerType` が実行コンテキストに供給する識別子**と、**各 action / condition が実行時に要求する識別子**の適合を判定する。スキーマはどの組み合わせも通すので、ここで初めて「動くか」が決まる。

各トリガーが**1人の対象者に**供給する識別子は 2 種類のどちらか一方だけ（1 人の実行コンテキストに両方が積まれることは無い）:

- **コンタクト ID**: コンタクトリスト上の人物。LINE 友だち追加・タグ付与・流入経路 CV・LINEキーワード応答・特典取得はこれ
- **MOSH ID**: MOSH アカウント（ゲスト）。プラン・サービス申込・開催リマインダー・決済失敗系はこれ

例外は `SCHEDULED_PROCESSING` で、**どちらを供給するかが `targetType` で変わる**（`contactLine`=コンタクト ID / `guest`=MOSH ID）。`all` は母集団が 2 群の混在になり、**同じワークフローの中で対象者ごとに供給される識別子が違う**ため、下表では「一方は ○、もう一方は △」ではなく**両方 △**として扱う（どちらのステップも母集団の片側で失敗しうる）。

| triggerType | 供給する識別子 | `SEND_EMAIL`<br>[要: どちらか]※4 | `SEND_LINE_MESSAGE`<br>[要: コンタクト]※5 | `ADD_CONTACT_TAG` / `REMOVE_CONTACT_TAG`<br>[要: コンタクト] | `LINK_LINE_RICH_MENU` / `UNLINK_LINE_RICH_MENU`<br>[要: コンタクト]※5 | `CONDITION(CONTACT_TAG)`<br>[要: コンタクト] | `CONDITION(SERVICE_APPLICATION_STATUS)`<br>[要: MOSH] | `CONDITION(AUTO_WEBINAR_*)`<br>[要: MOSH] | `CONDITION(BANK_TRANSFER_STATUS)`<br>[要: MOSH] |
|---|---|---|---|---|---|---|---|---|---|
| `LINE_CHANNEL_CONTACT_REGISTERED` | コンタクト ID のみ | ○※4 | ○ | ○ | ○ | ○ | △ | △ | △ |
| `CONTACT_TAG_ADDED` | コンタクト ID のみ | ○※4 | ○ | ○ | ○ | ○ | △ | △ | △ |
| `INFLOW_ACTION_CONVERTED` | コンタクト ID のみ | ○※4 | ○ | ○ | ○ | ○ | △ | △ | △ |
| `LINE_KEYWORD_RESPONSE_MATCHED` | コンタクト ID のみ | ○※4 | ○ | ○ | ○ | ○ | △ | △ | △ |
| `MARKETING_LEAD_BENEFIT_RECEIVED`（既存維持のみ） | コンタクト ID のみ | ○※4 | ○ | ○ | ○ | ○ | △ | △ | △ |
| `SERVICE_APPLIED` | MOSH ID のみ | ○ | △ | △ | △ | △ | ○ | ○ | ○ |
| `SERVICE_SCHEDULE_REMINDER` | MOSH ID のみ | ○ | △ | △ | △ | △ | ○ | ○ | ○ |
| `INSTALLMENT_PAYMENT_FAILED` | MOSH ID のみ | ○ | △ | △ | △ | △ | ○ | ○ | ○ |
| `SUBSCRIPTION_PAYMENT_FAILED` | MOSH ID のみ | ○ | △ | △ | △ | △ | ○ | ○ | ○ |
| `SCHEDULED_PROCESSING`（`targetType: contactLine`） | コンタクト ID のみ | ○※4 | ○ | ○ | ○ | ○ | △ | △ | △ |
| `SCHEDULED_PROCESSING`（`targetType: guest`） | MOSH ID のみ | ○ | △ | △ | △ | △ | ○ | ○ | ○ |
| `SCHEDULED_PROCESSING`（`targetType: all`） | 対象者ごとに片方（※6） | ○※4 | △ | △ | △ | △ | △ | △ | △ |

凡例:

- **○ そのまま可** — トリガーが供給する識別子をそのまま使える
- **△ 紐付け経由・実行時に失敗しうる（要注意）** — 供給された識別子から、もう一方の識別子を**コンタクト↔MOSH ID の紐付け**で引く。紐付けが無い対象では `FAILED` になり、そのコンタクトの後続ステップも打ち切られる（※2・※3）。公開前に「対象者は紐付け済みか」をユーザーに確認し、確認できなければトリガーかステップを変える
- **× 実質不可（ほぼ必ず失敗）** — 識別子の観点で該当する組み合わせは現状無い（不適合はすべて紐付けで救いうる）。ただし識別子とは別の軸で「ほぼ全滅」する組み合わせは実在する: LINE 友だち追加起点 × `SEND_EMAIL`（※4。母集団実績は [best-practices.md](best-practices.md) の「トリガー × アクションの相性」）

脚注:

- ※1 供給識別子: タグ付与・流入経路 CV・LINE 友だち追加・LINEキーワード応答・特典取得のトリガーは実行コンテキストに**コンタクト ID だけ**を積み、プラン・サービス申込・開催リマインダー・分割決済失敗・サブスク決済失敗のトリガーは**MOSH ID だけ**を積む（コンタクト ID は空）
- ※2 △ の失敗の出方: コンタクトを要求する action / condition は、「供給されたコンタクト ID」と「供給された MOSH ID に紐付くコンタクト」を集めた結果が空だと `TARGET_USER_NOT_FOUND / CONTACT_NOT_FOUND`。MOSH ID を要求する condition は、「供給された MOSH ID」も「供給されたコンタクトに紐付く MOSH ID」も無いと `TARGET_USER_NOT_FOUND / GUEST_NOT_FOUND`。この原因コードは実行履歴（`getCreatorScenariosExecutions`）には集計値としてしか出ず、対象者単位のドリルダウンは現状 MCP から取得できない
- ※3 紐付け（コンタクト↔MOSH ID）が成立する経路: ①トラッキング有効（`isTrackingEnabled: true`）なメッセージ本文の URL、またはリッチメニューのゲートウェイリンクを**コンタクトがタップ**し、②その遷移先で **MOSH にログイン状態で到達**する（未ログインなら Cookie に保持され、次回ログイン時に紐付く）。1 コンタクトに紐付く MOSH ID は 1 つで、別の MOSH ID と既に紐付いていれば上書きされない。紐付けは事後には遡らないので、**紐付け前に実行された △ のステップは失敗したまま**。①の「トラッキング有効な URL」を配信できる場所は**ワークフローに限らない**: コンタクト向けメッセージ配信（一斉配信）も同じ紐付け経路（トラッキング用の短縮 URL）を使う。トグルの有無はメッセージ種別で異なり、**TEXT（LINE）と メール本文は `isTrackingEnabled: true` のときだけ**、**CAROUSEL / IMAGE_CAROUSEL / RICH_MESSAGE のタップ遷移先 URL はトグル無しで常にトラッキング**される（ワークフロー・一斉配信とも）。したがってテナント内に紐付けの入口があるかは、他のワークフローと一斉配信の両方を横断して探す（具体的な調べ方は [best-practices.md](best-practices.md) の「単一ワークフローで閉じない要件」参照）
- ※4 `SEND_EMAIL` の宛先解決: MOSH ID があれば MOSH アカウントのメールアドレス、無ければコンタクトの**有効かつ購読中**のメールアドレス。コンタクト起点でメールアドレスを持たないコンタクト（LINE 友だち追加だけで作られたコンタクト等）は `CONTACT_NOT_FOUND` で失敗する。識別子は適合していても**メールアドレス保有**という別条件があるので ○※4 とした
- ※5 `SEND_LINE_MESSAGE` / `LINK_LINE_RICH_MENU` / `UNLINK_LINE_RICH_MENU` は、コンタクトが解決できても**該当する LINE 公式アカウントの友だちでなければ** `CONTACT_NOT_FOUND`。照合先のアカウントは `SEND_LINE_MESSAGE` / `UNLINK_LINE_RICH_MENU` が**ワークフロー**の `creatorLineChannelId`、`LINK_LINE_RICH_MENU` だけは**リッチメニューが属する**アカウント（ワークフローのアカウントは照合に使われない）。タグ付与起点でメール由来のコンタクトが対象になる場合、ワークフローと別アカウントのリッチメニューを `LINK_LINE_RICH_MENU` に指定した場合などに起きる
- ※6 `SCHEDULED_PROCESSING` の `targetType: all`: 母集団は「該当 LINE 公式アカウントの LINE コンタクト」＋「そのコンタクトと紐付いていない MOSH ゲスト」の 2 群で、実行は対象者 1 人ごとにどちらか一方の識別子だけを持つ。したがって LINE 系ステップはゲスト側で、MOSH ID を要求する `CONDITION` はコンタクト側で、それぞれ紐付けが無ければ失敗する。**母集団の片側を確実に落としたくないなら `all` を選ばず、`contactLine` か `guest` に寄せてステップを揃える**

この表が意味解析の中核（△・※4・※5 はいずれも対象者の紐付け・メール保有・友だち状態で成否が分かれる）。次節「埋め込み変数」の対応表は、使えるかどうかが trigger × action の組み合わせだけで決まり対象者に依存しないため**構文側**に属する（保存・公開で弾かれない点は同じ）。[best-practices.md](best-practices.md) の「トリガー × アクションの相性」はこの表を前提に、△ の実務上の扱いと、LINE 公式アカウントの一致など**識別子以外の相性**（こちらは対象者非依存＝構文側）を扱う。

## 埋め込み変数（差し込み文字）

`SEND_EMAIL` / `SEND_LINE_MESSAGE` の本文には `{{variable_name}}` 形式（二重中括弧）の埋め込み変数を使える。変数が解決されるのは**メッセージ本文のみ**で、`SEND_EMAIL` の `subject`（件名）では解決されず `{{...}}` がそのまま件名に残る（件名には使わない）。**Excel等の外部ソースにある `%foo%` のようなプレースホルダ記法はMOSHでは解釈されない**（そのまま文字列として残るだけ）ので、本文を外部ドキュメントから転記する際は必ず `{{...}}` 形式に置き換えること。

### 対応変数一覧（この5つ以外は存在しない）

| 変数名 | 意味 / データソース | 使える条件 |
|---|---|---|
| `line_name` | コンタクトのLINEプロフィール表示名 | `actionType: SEND_LINE_MESSAGE` の時のみ（`SEND_EMAIL`では常に空文字） |
| `guest_name` | ゲスト（Moshユーザー）の名前 | `actionType: SEND_EMAIL` かつ `triggerType` が `SERVICE_APPLIED` / `SERVICE_SCHEDULE_REMINDER` / `INSTALLMENT_PAYMENT_FAILED` / `SUBSCRIPTION_PAYMENT_FAILED` の時のみ。`SCHEDULED_PROCESSING` は `targetType: guest`（および `all` のゲスト側の対象者）でのみ値が入り、`contactLine` 側の対象者では空文字になる＝`all` では**同じ配信の中で入る人と空の人が混ざる**ため使わない。それ以外は空文字 |
| `service_name` | トリガーに紐づくプラン・サービス名 | `triggerType` が `SERVICE_APPLIED` / `SERVICE_SCHEDULE_REMINDER` / `INSTALLMENT_PAYMENT_FAILED` / `SUBSCRIPTION_PAYMENT_FAILED` の時（決済失敗系も実行コンテキストに対象プラン・サービスの参照が積まれるため値が入る）。それ以外のトリガー（既存の `MARKETING_LEAD_BENEFIT_RECEIVED` / `LINE_CHANNEL_CONTACT_REGISTERED` / `CONTACT_TAG_ADDED` / `INFLOW_ACTION_CONVERTED` / `LINE_KEYWORD_RESPONSE_MATCHED` / `SCHEDULED_PROCESSING`）では常に空文字 |
| `reservation_time_range` | 予約日時の範囲（`YYYY年M月D日 HH:mm〜HH:mm`, JST） | `SERVICE_SCHEDULE_REMINDER`は常に対応。`SERVICE_APPLIED`はプラン・サービスの`serviceType`が「予約(event)」または「個別(private)」の場合のみ（コンテンツ/サブスク/オンライン単体のプラン・サービスでは空文字） |
| `zoom_url` | ZoomのjoinURL | `reservation_time_range`と同条件に加えて、プラン・サービスの`locationType`がオンライン/ハイブリッドかつクリエイターがZoom連携済みの場合のみ。条件を満たさない場合は静かに空文字になる（保存・送信はブロックされない） |

存在しない変数名（上表の5つ以外のキー）は**エラーにならずプレースホルダ文字列がそのまま残る**（無言の失敗）。上表の5変数は、使える条件を満たさないトリガー・アクションの組み合わせでは**空文字**に置換される（実害例: メール本文の宛名に `{{line_name}}` を書くと、保存・公開はエラーにならないが宛名が空文字のまま配信される）。どちらも意図通りに差し込まれないため、使う前に上表の条件を必ず確認する。

## 流入経路 / トラッキング同意

- 流入経路 (`inflowAction`) は LINE公式アカウントに紐づく URL を発行する仕組み。`scenarioTriggerInflowActionConverted` の `inflowActionId` で参照
- トラッキング同意は API 利用前提として `postCreatorScenariosTrackingConsent` で記録。`getCreatorScenariosTrackingConsents` で同意状態取得

## INACTIVE 状態の PATCH 検証

`INACTIVE` のワークフローに対する `patchCreatorScenario` では、参照 ID の実在検証の有無がフィールドで異なる:

- **`benefitId` / `serviceId` の2つだけは実在検証されない** — 存在しない ID を入れても 200 OK で保存される（実在が検証されるのは公開＝`ACTIVE` 化時。`benefitId` は既存の特典取得ワークフローの維持時のみ）
- それ以外の参照 ID（`contactTagId` / `inflowActionId` / `lineKeywordResponseId` / `creatorLineChannelId` / `autoWebinarId` / `muxAssetId` / `lineRichMenuId`）は **PATCH 時にも実在検証され、不正なら 400 で弾かれる**（保存できた時点で実在は保証される）
- 「保存できた」を「動く」と思い込まないこと。`serviceId`（および既存ワークフローの `benefitId`）は実在の管理画面リソースに対応しているかをユーザーに口頭で確認する
