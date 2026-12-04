# 第7回 演習・宿題（途中）

## 現在の状態

受講用AWSアカウントにSSOで接続し、Studentロールと配布されたアカウントを照合した。state保存用S3バケットを作り、画面をビルドした。本人がplanを承認し、アプリ本体をapplyした。未認証での画面表示・APIの拒否は確認済み。**本人のログイン・質問の送信・宿題は未実施。** 片付けはまだ行っていない。

## 演習

- STEP 1：講座のSSOでログイン。アカウントとロールを照合し、BedrockのNova Liteを直接呼び出せることを確認。
- STEP 2：既存のstateバケットがないことを確認して新規作成し、非公開・バージョニング・暗号化などを設定。画面の `npm ci` と `npm run build` は成功。
- STEP 3：`terraform fmt -check -recursive`、`terraform validate` は成功。planの最後は **36 to add, 0 to change, 0 to destroy**。CloudFront、S3、Cognito、API Gateway、Lambda、CloudWatch Logs、IAMロールなどが作成対象。
- LambdaにはBedrockの `InvokeModel` と `InvokeModelWithResponseStream` を許可する。教材の設定では対象リソースが `*` で、共有Bedrock用ロールを引き受ける許可も含まれる。共有用設定は残っているが、今回の直接呼び出し確認では自分のアカウントのBedrockが利用可能だった。
- STEP 4：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.` CloudFront distribution ID：`E3ETIPA0ZASGHS`。
- STEP 5：画面URLへのGETはHTTP 200。ログインせずPOSTしたAPIはHTTP **401**。招待メールの到着を確認した。本人のログイン・質問の送信・回答・CloudWatch Logsの確認は未実施。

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

基礎の初回デプロイは完了したが、ログイン後の動作確認は未実施。実装・発展1・発展2は、講座の順序に従い基礎完了後に進める。料金試算は実際のモデル、使用量とその時点の公式料金を確認してから記録する。

- AIを使った箇所：教材の確認、実行環境の準備、アカウント照合、state保存先の作成、planの作成と記録。
- 本人が行ったこと：AWS SSOのサインインと認証、招待先メールアドレスの選択、planの承認。

## 片付け

state保存用S3バケットとアプリ本体のリソースを作成済み。**片付けは未実施。** 宿題を終えてAWSを使わなくなったとき、作成したリソースとstateの削除結果を記録する。
