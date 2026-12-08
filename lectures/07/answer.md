# 第7回 演習・宿題（途中）

## 現在の状態

受講用AWSアカウントにSSOで接続し、Studentロールと配布されたアカウントを照合した。state保存用S3バケットを作り、本人がplanを承認してアプリ本体をapplyした。本人がログインし、チャットの回答とログを確認した。モデルを変更して比較し、元に戻した。発展1はGemini APIの混雑エラーを観測した後、再試行で成功し、元に戻した。発展2では段階的な配信と切り戻しを確認した。使用後、AWSリソースを片付けた。

## 演習

- STEP 1：講座のSSOでログイン。アカウントとロールを照合し、BedrockのNova Liteを直接呼び出せることを確認。
- STEP 2：既存のstateバケットがないことを確認して新規作成し、非公開・バージョニング・暗号化などを設定。画面の `npm ci` と `npm run build` は成功。
- STEP 3：`terraform fmt -check -recursive`、`terraform validate` は成功。planの最後は **36 to add, 0 to change, 0 to destroy**。CloudFront、S3、Cognito、API Gateway、Lambda、CloudWatch Logs、IAMロールなどが作成対象。
- LambdaにはBedrockの `InvokeModel` と `InvokeModelWithResponseStream` を許可する。教材の設定では対象リソースが `*` で、共有Bedrock用ロールを引き受ける許可も含まれる。共有用設定は残っているが、今回の直接呼び出し確認では自分のアカウントのBedrockが利用可能だった。
- STEP 4：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 5：画面URLへのGETはHTTP 200。ログインせずPOSTしたAPIはHTTP **401**。招待された本人が初回ログインできた。「LoRAとは何ですか？短く教えてください。」と質問し、LoRAが低ランクの更新を用いてモデルを効率よく微調整する技術だという回答を得た。

### STEP 3 のplanから、Lambdaのブロック

アカウントIDは伏せている。

```text
  # aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)
      + logging_config (known after apply)
      + tracing_config (known after apply)
    }
```

## 宿題

### 基礎

- CloudWatch Logsで確認した呼び出し時刻は2026-12-04 16:23:15（日本時間）。モデルは `us.amazon.nova-lite-v1:0`、入力11・出力94・合計105トークン、終了理由は `end_turn`。Lambdaの実行時間は3065.43 ms、最大メモリ使用量は90 MBだった。
- 画面自体はURLを知る人が開けるが、サインアップは無効で、ログインできるのは招待対象に設定されたユーザー。未認証ではチャットAPIを使えない。画面のS3は非公開で、CloudFront経由で配信される。
- CloudFrontとS3が画面を配信し、Cognitoが認証、API Gatewayがリクエストを受け付け、LambdaがBedrockを呼ぶ。CloudWatch Logsに実行ログを記録し、Terraformのstateは別のS3バケットで管理する。
- 月額試算：100人が1日10回、月20日利用すると仮定して20,000回。毎回の入出力が上記の11・94トークンだとし、Nova Liteの入力100万トークンあたり0.06ドル、出力100万トークンあたり0.24ドルを仮定すると、`20,000 × (11 × 0.06 + 94 × 0.24) / 1,000,000 = 0.4644ドル/月`。これは無料枠を引く前の推論料金のみ。会話履歴が長くなると入力が増え、Lambda・API Gateway・CloudFront・S3・CloudWatch Logsも別途課金される。単価は[AWSの解説記事](https://aws.amazon.com/blogs/machine-learning/effective-cost-optimization-strategies-for-amazon-bedrock/)を用いた試算であり、最新の適用単価は[料金表](https://aws.amazon.com/bedrock/pricing/)で確認する。

### 実装：モデルを1か所変えて比較

- 理由：同じAPIのまま、異なる規模のNovaモデルの回答を比較するため。`terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` から `us.amazon.nova-micro-v1:0` に変更した。
- 変更前のplanは `aws_lambda_function.chat` の環境変数 `MODEL_ID` のみをその場で更新し、**0 add, 1 change, 0 destroy**。確認したplanをapplyした。
- 基礎と同じ「LoRAとは何ですか？短く教えてください。」を、履歴なしでLambdaに直接送った。MicroもHTTP 200で回答し、LoRAを低ランク行列を用いる効率的な微調整手法と説明した。Liteも低ランクの更新による計算量・メモリ削減を説明しており、どちらも大筋は共通していた。1問1回の比較であり、品質や速度の優劣を一般化できない。Microの文中の「特定のランクの要素のみを更新」という表現は、説明としてやや分かりにくかった。
- 設定を元に戻してplanを確認し、**0 add, 1 change, 0 destroy** をapply。復元後も同じ質問にHTTP 200で回答することを確認した。

### 発展1：Geminiへの接続

最初にCodespacesから `gemini-3.5-flash-lite` に基礎と同じ質問を送り、HTTP 200で回答を得た。トークン数は入力12、出力130、合計142だった。画面側の履歴をGeminiの `user`・`model` に変換し、Secrets Managerからキーを読むコードを用意した。役割の変換、キー取得のキャッシュ、回答解析とHTTPエラー処理はモックで確認した。

本人の明示的な承認を得て、CodespacesのキーをSecrets Managerに保存。Terraformのplanは当該シークレットだけの `GetSecretValue` 権限1件の追加とLambdaの更新で、削除なし。`Apply complete! Resources: 1 added, 1 changed, 0 destroyed.` だった。キーの値はTerraformやGitに保存していない。

最初はLambdaに同じ質問を2回送り、どちらもアプリ側はHTTP 500となった。CloudWatch LogsにはGemini APIがHTTP 503を返したことが記録された。切り分けとしてCodespacesから直接呼び出したところ、`gemini-3.5-flash-lite` と他の候補モデルでも503を観測し、Gemini側からアクセス集中を示すメッセージが返った。別の候補ではHTTP 404も観測した。API自体の一時的な混雑が疑われたため、コード変更を急がず時間を置いて再試行した。

2026年12月6日、日本時間23:14頃の再試行では、同じ設定のLambdaに直接質問してHTTP 200を確認し、続けてチャット画面からも同じ質問に回答を得た。画面からの呼び出しのログには `gemini-3.5-flash-lite`、入力12・出力111・合計123トークン、Lambda実行時間985.75 msと記録された。前回は同じキー・モデルを使う直接接続でも503だったことと、今回はコードを変更せず成功したことから、一時的なサービス側の混雑と整合する。原因を断定はしない。

実験の後、発展1のコードと `model_id` を元に戻し、planでLambdaの更新とGemini用IAM権限1件の削除を確認してapplyした。`Apply complete! Resources: 0 added, 1 changed, 1 destroyed.` 復元後、画面から質問して回答を得て、ログの `Using model` が `us.amazon.nova-lite-v1:0` であること、Terraform planが `No changes` であることも確認した。Gemini実装はGitのコミット履歴に残した。Secrets Managerのキーはその時点では残し、最終的な片付けで削除した。

### 発展2：Blue/Green（実施途中）

開始前に、コードが元に戻っていること、Nova Liteに復元されていること、Terraform planが `No changes` であることを確認した。AIが `publish`、Lambdaエイリアス、API Gatewayの接続先と権限、変数・出力の変更を準備し、構文検証を行った。

初期構成のplanは **3 to add, 3 to change, 2 to destroy**。新たなエイリアス、Lambdaのバージョン公開、APIの接続先とステージの変更、APIデプロイとLambda呼び出し権限の置き換えが含まれる。アプリやS3バケット、CloudFrontの削除は計画されていない。本人がplanを確認して適用した後、AIがエイリアス `live` がNova Liteのバージョン1を指していること、チャット画面から回答が返ることを確認した。

次に、Blueをバージョン1・Nova Lite、Greenをバージョン2・Nova Microとし、90% / 10%に振り分けるplanを作成。結果は **0 to add, 2 to change, 0 to destroy**。本人から操作を任されたAIがChromeのCodespacesで適用し、同じ質問を30回送信した。Blueは26回、Greenは4回で、いずれもエラー0件、回答に「東京」を含んだ。コールドスタートを除く平均実行時間は、Blueが25件で644.0 ms、Greenが3件で337.79 msだった。少数の同一質問による観測であり、モデル全般の速度や品質の優劣を示すものではない。

AIが提案した判断基準は、エラー0件、両バージョンとも最低3件、回答が質問に沿っていること、コールドスタートを除く平均実行時間がGreenでBlueの2倍以内。今回の観測が基準に沿うとAIが判断し、本人の操作委任に基づきGreenへ100%切り替えた。30回の追加送信はすべてGreenで、エラー0件だった。

続いて元のBlueに戻し、エイリアスの更新が完了するまで12.51秒かかった（planの作成時間は含まない）。元のバージョン1に全件が向くことを確認した。また、AWS側で一時的にエイリアスをバージョン2に変更し、Terraform planが設定の差分を検出してバージョン1へ戻す計画を示すことを確認。そのplanを適用し、バージョン1に復元した。これらの操作と判断はAIが行った。

#### 2-2：AIの作業を人が確認（切り戻しまで）

CodexにChromeのCodespacesで作業を依頼し、2-1と異なる変更として、Nova Liteの回答上限 `maxTokens` を512から16にしたGreenを10%に配信する計画を立てた。AIは実行先アカウントの一致と、Lambda関数・エイリアスの **0追加・2変更・0削除** を報告した。本人は2026年12月7日にこの計画の適用を承認した。再起動したCodespacesで、AIが保存済みplanと実行先を再確認して適用し、バージョン1に90%、新しいバージョン3に10%が振り分けられることを確認した。

エイリアスを通して「Blue/Greenデプロイとは何ですか？仕組みと利点を2文で説明してください。」と30回送信した。

| 版 | 回数 | エラー | コールドスタートを除く平均実行時間 | 終了理由 |
|---|---:|---:|---:|---|
| Blue：バージョン1、512トークン | 24 | 0 | 803.95 ms（22件） | `end_turn` 24件 |
| Green：バージョン3、16トークン | 6 | 0 | 416.73 ms（5件） | `max_tokens` 6件 |

Greenの回答例は「Blue/Greenデプロイは、アプリケーションの更新時に、既存の」で途切れていた。HTTPエラーが0件でも、終了理由と回答内容を確認すると品質上の問題が見つかる。測定は1種類の質問に限り、実行時間の優劣を一般化できない。AIはGreenへの全件切り替えを避け、Blueへの切り戻しを提案し、本人は切り戻しを選択した。

AIはBlueを100%に戻す `advanced2-rollback.tfplan` を作成した。変更対象はLambdaの `live` エイリアスのみで、Greenバージョン3への重み0.1を取り除く。計画は **0追加・1変更・0削除**、置き換えなし。本人が計画の適用を承認し、AIが保存済みplanを再確認して適用した。結果は **0追加・1変更・0削除**、applyの所要時間は13.52秒。エイリアスがバージョン1を100%指すことと、同じ質問の追加送信5回すべてがバージョン1からHTTP 200で回答することを確認した。切り戻したのは配信先であり、変更したGreenのコードと公開済みバージョンは残っている。

- AIを使った箇所：教材の確認、実行環境の準備、アカウント照合、state保存先の作成、planの作成と記録。
- 本人が行ったこと：AWS SSOのサインインと認証、招待先メールアドレスの選択、planの承認、チャットアプリの初回ログインとパスワード変更。

## 片付け

2026年12月9日、本人がAWSの片付けを依頼し、SSOで再認証した。Codexが受講用アカウントを照合し、Terraformの削除計画がアプリ用リソース37件の削除のみであることを確認して適用した。結果は `0 added, 0 changed, 37 destroyed` だった。

Terraformのstateに管理中のリソースがないことと、state保存用S3バケットの中身が講座のstateとロックファイルだけであることを確認したうえで、バージョンと削除マーカーを含めてバケットを削除した。Terraform管理外の `simplechat/gemini-api-key` も削除した。

削除後、CloudFront、アプリ用とstate用のS3バケット、Lambda、API Gateway、Cognitoユーザープール、CloudWatchロググループ、Secrets Managerのシークレットが存在しないことをAWS APIで確認した。
