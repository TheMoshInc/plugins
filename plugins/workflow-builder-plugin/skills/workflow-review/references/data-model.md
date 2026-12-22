# データモデル（構造と実行実績の読み方）

レイヤー0に着手する前に必ず読む。**誤読が誤診断に直結する**箇所だけを集めている。

## 構造（`getCreatorScenario`）の読み方

**本スキルの主軸。実行データが1件も無くてもここまでは確定できる。**

```json
{
  "stages": [
    { "handle": "<uuid>", "trigger": { "triggerType": "...", ... }, "action": { ... } },
    { "handle": "<uuid>", "action": {
        "actionType": "CONDITION",
        "condition": {
          "conditionType": "SERVICE_APPLICATION_STATUS",
          "conditionServiceApplicationStatus": { "serviceId": "<service_id>", "serviceApplicationStatus": "APPLIED" },
          "branches": [
            { "matchValue": true,  "stages": [] },
            { "matchValue": false, "stages": [
                { "handle": "<uuid>", "action": { "actionType": "SEND_LINE_MESSAGE", "sendLineMessage": { ... } } }
            ] }
          ]
        }
    } }
  ]
}
```

- `stages[]` は上から順に実行される直列の並び。先頭 stage だけが `trigger` を持つ
- **`branches[]` の各要素が `matchValue`（true / false）と、その分岐で実行する子ステージの木（`stages[]`）を丸ごと埋め込んでいる**。ジャンプ先の参照ではなく実体なので、**どちらの側で何が起きるかを構造だけで 100% 確定できる**（trueなら◯◯、falseなら△△、と日本語で書き下せる）
- **`stages: []`（空配列）は「その側では何もしない」**。その側の人は何もせずに CONDITION の後ろ（合流後）へ進み、合流後にステップが無ければそこで終わる。もう片方の branch に入るのではない
- 分岐は再帰する（branch の中にさらに CONDITION を置ける）
- `conditionType` ごとのサブフィールド、`actionType` ごとのサブフィールド、ID の型といった**構造スキーマの網羅表は builder の content-schema.md が正本**。本ファイルでは再掲しない
- **trigger のサブフィールド名は、構造（`getCreatorScenario`）と実績（`getCreatorScenariosExecutions`）で違う**。構造側は builder の content-schema.md「triggerType と対応サブフィールド」の形（例: キーワード応答は `lineKeywordResponseMatched: { lineKeywordResponseId }`）、実績側は下の「`getCreatorScenariosExecutions` レスポンスの読み方」の表の形（同 `lineKeywordResponseMatchedTrigger: { lineKeywordResponseId, name }`）。片方のキー名でもう片方を探して「trigger が無い」と誤読しない

### 親子・前後関係の読み方（S-2 の順序判定に使う）

「あるステージが別のステージより前か」は、埋め込み構造をたどれば機械的に決まる。

- **前（上流）**: 同じ `stages[]` 配列内で添字が小さい／その配列を含む branch の CONDITION ステージ、およびそのさらに祖先
- **到達しない**: 別の branch サブツリーの中にあるステージ同士は、**互いに実行されない**（true 側の人は false 側のステージを一切通らない）。「上に書いてあるから先に実行される」は誤り
- **合流**: CONDITION ステージの**次の要素（同じ配列内の後続ステージ）**には、両 branch を通った人（空の branch の人も含む）が合流して到達する。合流は正常な構成で、意図との食い違いの判定は [mistake-patterns.md](mistake-patterns.md) の S-3 が正本

## 実行モデルとスナップショット

```
ワークフロー本体（編集するとここが変わる）
  └─ スナップショット        ← 公開（稼働ON）のたびに1件作られる「凍結コピー」
       └─ ステージスナップショット
            └─ ステージ実行（1コンタクト × 1ステージ = 1行）
```

実行時に参照されるのはスナップショットであって編集中の構造ではない。**構造（`getCreatorScenario`）と実績（`getCreatorScenariosExecutions`）は別世代を見ている可能性がある** — 公開後に編集していれば、画面上の構造と実績のステージが対応しない。スナップショットを本スキルでは利用者向けに「バージョン」と呼ぶ。

### 取得していないことを言い切らない

- **`lifecycle: INACTIVE` は「未公開」「下書き」のどちらとも言い切らない**。作成直後の下書きも、公開後に停止した状態も `INACTIVE`。「一度も公開・稼働していない」と言えるのは `getCreatorScenarioSnapshots` が空配列、または `getCreatorScenariosExecutions` が 404（スナップショット不在）のときだけ。`INACTIVE` だけなら「今は公開されていません（下書き、または停止中）」まで
- **実績を取得していないのに「実行された記録はない」「実績は無い」と書かない**。取得していなければ「実績は確認していません」と書く
- **上の2点はレポートの「見た範囲」にもそのまま適用する**。構造だけ見たときは「構造だけを見たレビューです。実績は確認していません」と書き、「実績がない」とは書かない
- **ユーザー向けのステップ番号は SKILL.md 提示規約 5 のフロー図の数え方に合わせる**（トリガーを①とし、アクション・待機・分岐を②以降に番号付け）。見本 `examples/structure-review-report.md` も同じ数え方。トリガーとアクションが JSON 上は同じステージに入っている構成でも、利用者には別の番号で見せる。番号だけに頼らず、必ず中身（「◯日待機のあとのLINE配信」）を併記する（SKILL.md 提示規約4）
- **`CONTACT_TAG_ADDED` は新規付与のときだけ発火する**。既に付いている人への付け直しは反応しないが、**いったん外してから付け直せば新規付与として発火する**。「外して付けても反応しない」とは書かない（S-7 の自己ループもこの仕様が前提）

### バージョン（スナップショット）ごとの実績【最重要】

`getCreatorScenariosExecutions` は **`snapshotId` を省略すると最新のバージョンの分だけ**を返す。編集して公開し直すと新しいバージョンができ、最新のバージョンの件数は 0 から数え直しになる（前のバージョンの実績は消えない）。最新のバージョンだけを見ると「実績0件」が「壊れている」のか「昨日公開し直したばかり」なのか区別できないので、次の順で見る:

1. `getCreatorScenarioSnapshots`（`pathParams: { id }`）でバージョンの一覧を取る。返却は `{ snapshots: [{ id, triggeredCount, completedCount, failedCount, startedAt }] }` で、**稼働開始日時の新しい順**。空配列なら一度も稼働していない。この件数にスキップは出ない（届いたかはステップ別の `skippedCount` で見る）
2. **最後に公開した日＝`snapshots[0].startedAt`**。ユーザーに聞かずに確定できる。各バージョンの期間は「そのバージョンの `startedAt` 〜 1つ新しいバージョンの `startedAt`」（稼働終了日時は返らないため、途中で停止していた期間は分からない）
3. バージョンごとの件数（`triggeredCount` ほか。延べ回数で人数ではないので、「◯人」と言い換えない）で、どのバージョンに実績があるかを先に見る
4. 最新のバージョンが浅い（SKILL.md 必須ルール B の観測不足）なら、実績のある前のバージョンの `id` を `getCreatorScenariosExecutions` の `queryParams.snapshotId` に渡し、ステップ別の件数を取る。失敗理由もそのバージョンの `stageSnapshotId` で取れる
5. **バージョンごとに分けて報告する**。バージョンによってステップの数・並び・`stageSnapshotId` が違うので、バージョンをまたいでステップ別の件数を足し合わせない。前のバージョンで出ていた失敗が今のバージョンでも起きるとは限らない（直した後かもしれない）。**前のバージョンだけで起きた失敗を、今のワークフローへの `要修正` の根拠にしない**。今の構成で同じ失敗が起きうるかを構造（レイヤー0）から判定し、言えなければ「前のバージョンではこう失敗していた」という事実の報告にとどめる。件数は延べ回数として書き、「◯人」と言い換えない

**前のバージョンの中身は一部しか取れない**: バージョンを指定した `getCreatorScenariosExecutions` は、そのバージョンの `trigger`（種別と表示名）と `steps`（ステップの種類・`waitTime`・分岐の入れ子）を返す。今の構造（`getCreatorScenario`）とステップの種類や数が違えば、「そのバージョン以降に組み方を変えた」とは言える。一方、**メッセージ本文・条件分岐の条件・付けるタグなどの設定内容は取れない**。「前のバージョンでは何を送っていたか」「何を直したか」は、公開日時を示してユーザーに確かめる。「今と同じ内容のメール」「お礼のメール」のように、**前のバージョンの本文・件名を言い当てる書き方もしない**（分かるのは「メール配信のステップがあった」まで）。推測で書くときは「推定」と明記する

## `getCreatorScenariosExecutions` レスポンスの読み方

パラメータは `pathParams: { id: <ワークフローID・整数> }` と `queryParams: { snapshotId?: <バージョンのID> }`。`snapshotId` を省略すると最新のバージョン、そのワークフローに属さない `snapshotId` は 404。

```
{
  trigger: { type, <type別サブオブジェクト> },
  steps: [
    { stageSnapshotId, type, waitTime, totalCount, completedCount, failedCount, skippedCount, steps: [...] },
    ...
  ]
}
```

**`trigger` の type別サブオブジェクトには表示名が入っている**ので、参照リソースを別途引き直す必要はない:

| type | サブオブジェクト | 表示に使う値 |
|---|---|---|
| `LINE_CHANNEL_CONTACT_REGISTERED` | `lineChannelContactRegisteredTrigger` | `displayName`（LINE公式アカウント名） |
| `SERVICE_APPLIED` | `serviceAppliedTrigger` | `title` |
| `SERVICE_SCHEDULE_REMINDER` | `serviceScheduleReminderTrigger` | `title`, `remindTimeType`, `beforeDays` |
| `CONTACT_TAG_ADDED` | `contactTagAddedTrigger` | `name`（タグ名） |
| `INFLOW_ACTION_CONVERTED` | `inflowActionConvertedTrigger` | `name`（流入経路名） |
| `MARKETING_LEAD_BENEFIT_RECEIVED` | `marketingLeadBenefitReceivedTrigger` | `title` |
| `LINE_KEYWORD_RESPONSE_MATCHED` | `lineKeywordResponseMatchedTrigger` | `name`（キーワード応答の設定名。**公開時点の名前**を保存したもの＝公開後に管理画面で名前を変えていれば食い違う。公開した時点で保存され、下書き側のトリガーは ID しか持たない）。現在の設定名・キーワード等は `getCreatorLineKeywordResponse` で取れるので、**公開時点の名前との食い違い**（公開後に改名）だけ実績側と見比べて分かる |
| `CALENDAR_BOOKING_CONFIRMED` | `calendarBookingConfirmedTrigger` | `name`（予約メニュー名）, `bookingStartAt`（対象にする予約の開始日時。`null` なら全日程） |
| `SCHEDULED_PROCESSING` | `scheduledProcessingTrigger` | 表示名なし。`targetType` と `scheduleRules`（発火スケジュール） |
| `INSTALLMENT_PAYMENT_FAILED` / `SUBSCRIPTION_PAYMENT_FAILED` | なし | — |

| 項目 | 意味 | 落とし穴 |
|---|---|---|
| `steps[0]` | トリガーステージ（先頭）。以降 `steps` は上流→下流の順 | — |
| `totalCount` | **`completedCount` + `failedCount` + `skippedCount` のみ** | 待機中（SCHEDULED）とキャンセル（CANCELED）は含まれない。WAIT_TIME 直後の件数減は「待機中の人が見えていないだけ」で正常 |
| トリガーの件数の読み方 | **実行履歴のレコード数（延べ回数）で、人数ではない** | 反応頻度が `毎回`（キーワード応答 `everyTime` / 流入経路 `conversionFrequencyType: everyTime`）だと、同じ人が繰り返すたびに増える。`初回のみ` なら1人1回まで。件数を人数として読み上げない |
| `completedCount` | 正常に実行できた件数 | CONDITION では「条件が false だった人」も COMPLETED に含まれる |
| `failedCount` | 実行できなかった件数 | 「条件に合わなかった」ではない（下の原因コード辞書） |
| `skippedCount` | 実行できなかったが、失敗しても次へ進む設定（`isContinueOnFailure: true`）なので次のステップへ進んだ件数 | **失敗の一種**。`failedCount` が 0 でもここが多ければ届いていない。理由コードは失敗と同じ体系 |
| `waitTime` | WAIT_TIME ステージのみ非 null。`{waitTimeType, actionDate, actionAfterDays(0-30), actionHours, actionMinutes}` | 待機の長さは `actionAfterDays` で読む |
| `steps[].steps` | CONDITION の分岐先サブツリー（CONDITION 以外では空配列） | **どちらの `matchValue` に対応するかは下記の通り未検証** |
| 404 | **一度も稼働していない**（スナップショット不在）／トリガーステージが特定できない | エラー扱いしない |

### 実績と分岐の対応づけ【未検証・フェイルセーフに扱う】

実績側の `steps[].steps`（CONDITION の子）が、構造側の `branches[]` のどちらに対応するかは、実績側から**確定できない**（実績のステージエントリ（`stageSnapshotId` / `type` / 各件数 / `steps`）に **`handle` は含まれない**。子ステップは `steps[]` に入れ子で返る）。次の順で扱う:

1. （実績に `handle` が含まれる場合のみ。現状は含まれない）構造側と同じ `handle` で対応づけて確定してよい
2. **対応づけを推測しない**。レイヤー0で確定している「true 側／false 側で何が起きるか」に、実績の合計値を突き合わせて言える範囲（例:「この分岐を通った◯人のうち、配信が実行されたのは△人」）にとどめ、`要確認` として報告する

この穴は `getCreatorScenariosExecutions` に `handle` を含める拡張（SKILL.md §未解決の制約）で根本解決する。

## 失敗の原因コード辞書

`getCreatorScenariosStageSnapshotExecutions` で、ステップ1つの実行対象ごとの `errorCode` / `errorDetailCode` を取れる（`getCreatorScenariosExecutions` の `steps[].stageSnapshotId` を渡す。条件分岐の子ステップは `steps[].steps[]` の中）。使い方:

- `executionStatus: failed` で絞る（値は `all` / `completed` / `failed` / `skipped`。失敗しても次へ進む設定＝`isContinueOnFailure: true` のステップで失敗した人は `skipped` に入り、理由コードは失敗と同じ体系）。**1ページ50件・新しい順**。`currentPage < totalPage` なら `page` を進める。件数が多いときは先頭の数ページを見て、理由の割合を「直近の傾向」として伝える（全件を数えたと言わない）
- 理由コードは**事実**として提示してよい（下表の「意味」）。「なぜその設定にしたか」は引き続き仮説で、下表の「疑うべき設定ミス」から最も確からしい1つを添える
- **個人情報（表示名・メールアドレス）を含む**。レポートには理由ごとの件数だけを書き、個人を特定する情報は転記しない
- 返却の形: `{ action, executions[], totalPage, currentPage }`。各 `executions[]` は `targetType`（例: `CONTACT_LINE`）、対象の `guest` / `contactLine` / `contactEmail`（該当しないものは `null`。表示名・アイコン URL を含む）、`executionStatus`、`errorCode` / `errorDetailCode`（成功は両方空文字）、`executedAt`。該当が無ければ `executions: []` で `totalPage: 0`
- 理由別の件数を返すツールは無い（全ページを取って数える必要がある。SKILL.md §未解決の制約の1件目）
- 他人のワークフロー・存在しない ID・そのワークフローに属さない `stageSnapshotId` は 404

| errorCode / errorDetailCode | 主に出るアクション | 意味 | 疑うべき設定ミス |
|---|---|---|---|
| `TARGET_USER_NOT_FOUND` / `CONTACT_NOT_FOUND` | SEND_EMAIL, SEND_LINE_MESSAGE, ADD_CONTACT_TAG, REMOVE_CONTACT_TAG, LINK_LINE_RICH_MENU, UNLINK_LINE_RICH_MENU, CONDITION(CONTACT_TAG) | 実行時点で対象コンタクトが解決できない。SEND_EMAIL では**メールアドレスを持たないコンタクトが対象**のケース、LINE配信・タグ操作では**MOSH ID からコンタクトを引けない**ケースが支配的 | 2方向ある。①LINE友だち追加・LINEキーワード応答・タグ付与など**メールアドレスを持たない起点**で `SEND_EMAIL` を使っている（S-5）。②`SERVICE_APPLIED` / `SERVICE_SCHEDULE_REMINDER` / 決済失敗系の**MOSH ゲスト起点**で `SEND_LINE_MESSAGE` / タグ操作 / リッチメニュー操作 / `CONDITION(CONTACT_TAG)` を使っていて、対象ゲストにコンタクト↔MOSH ID の紐付けが無い（S-5 の逆方向。紐付けの成立条件は [builder の content-schema.md](../../workflow-builder/references/content-schema.md) の「コンテキスト適合表」※3）。また LINE 系はコンタクトが解決できても、ワークフローの LINE 公式アカウントの友だちでなければ同じコードになる。**いずれもこのコンタクトの後続ステップも打ち切られる** |
| `TARGET_USER_NOT_FOUND` / `GUEST_NOT_FOUND` | CONDITION(SERVICE_APPLICATION_STATUS / AUTO_WEBINAR_* / BANK_TRANSFER_STATUS), SEND_EMAIL | 対象の MOSH アカウントが解決できない。CONDITION ではコンタクトに MOSH アカウントが紐付いていない、SEND_EMAIL では MOSH アカウントのメールアドレスが取得できない | コンタクト起点のワークフローで、MOSH アカウント前提の条件（`SERVICE_APPLICATION_STATUS` / `BANK_TRANSFER_STATUS` / オートウェビナー系）を使っている（S-5 の同型。適合表では △） |
| `REJECTED` / `LINE_BLOCKED` | SEND_LINE_MESSAGE | 相手が LINE 公式アカウントをブロック済み | 設定ミスではない。一定割合は正常。率が突出して高い場合は配信頻度・内容の問題 |
| `QUOTA_LIMIT_ERROR` / `LINE_QUOTA_LIMIT` | SEND_LINE_MESSAGE | LINE 公式アカウントの月間配信通数上限に到達 | 設定ミスではなく運用課題。LINE 側プランの見直しを案内する |
| `TARGET_RESOURCE_NOT_FOUND` / `CREATOR_LINE_CHANNEL_NOT_FOUND` | SEND_LINE_MESSAGE | ワークフローに紐づく LINE 公式アカウントが解決できない | LINE 連携が解除された、または流入経路が属するアカウントとワークフローの LINE 公式アカウントが不一致（S-4） |
| `QUOTA_LIMIT_ERROR` / `MOSH_QUOTA_LIMIT` | SEND_LINE_MESSAGE, SEND_EMAIL | MOSH プランの配信上限に到達 | 設定ミスではなく運用課題。プランの見直しを案内する |
| `TARGET_RESOURCE_NOT_FOUND` / `CONTACT_TAG_NOT_FOUND` | ADD_CONTACT_TAG, REMOVE_CONTACT_TAG, CONDITION(CONTACT_TAG) | 指定したタグが存在しない | タグが削除された（S-4 参照先の消失）。タグ名で作り直されていないかを確認する |
| `TARGET_RESOURCE_NOT_FOUND` / `LINE_RICH_MENU_NOT_FOUND` | LINK_LINE_RICH_MENU | 指定したリッチメニューが存在しない | リッチメニューが削除された（S-4 参照先の消失） |
| `UNKNOWN_ERROR` | SEND_LINE_MESSAGE | 分類不能 | 件数が少なければ様子見。多発するならエンジニアにエスカレーション |
