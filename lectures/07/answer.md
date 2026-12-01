# 第7回 演習・宿題（準備中）

## 現在の状態

AWSアカウントへのログイン、実行先の照合、実際のplan・apply・動作確認は**未実施**。この作業でAWSリソースはまだ作成していない。基礎・実装・発展の完了は、実際に試して記録するまで判定しない。

第7回開始タグ `lec07-start` から作業を開始し、AWSに接続しない範囲で次を確認した。

- `npm ci` と `npm run build`：成功。画面のビルドファイルをローカルに生成した。
- `terraform fmt -check -recursive`：成功。
- `terraform init -backend=false -lockfile=readonly -input=false`：成功。固定されたproviderを取得した。
- `terraform validate -no-color`：成功。これはTerraform構文・設定の検証であり、AWS上のplanや動作の検証ではない。

## 構成の確認

教材のTerraform定義から、CloudFrontで画面を配信し、画面ファイルはS3に保存される。API GatewayのPOSTにはCognito認証が設定され、LambdaがBedrockを呼び出す。ログはCloudWatch Logsに記録する。コードを読んで確認した内容であり、実際に作成・アクセスできたという結果ではない。

## 演習

- STEP 1：講座用AWSアカウントへのSSOログインと実行先確認は未実施。
- STEP 2：state用S3バケットの作成は未実施。画面ビルドのみローカルで完了。
- STEP 3：AWSに接続するplanは未実施。作成件数やLambdaの実際の計画は未確認。
- STEP 4：apply、CloudFrontの作成は未実施。
- STEP 5：ログイン、質問、認証なしAPIの確認、CloudWatch Logsの確認は未実施。

アカウントID・メールアドレス・トークン・パスワード・画面URLはこのファイルに書かない。planの記録は講座指定の手順でIDとメールアドレスを伏せてから行う。

## 宿題

基礎の初回デプロイと動作確認は未実施。実装・発展1・発展2は、講座の順序に従い基礎完了後に進める。料金試算は実際のモデル、使用量とその時点の公式料金を確認してから記録する。

- AIツールを使った箇所：教材の確認、ローカルビルドとTerraform設定の構文検証。
- 本人が確認した範囲：未記入。

## 片付け

この作業ではAWSのリソースをまだ作成していない。今後作成した場合は、演習・宿題を終えて利用をやめる際に削除対象を確認し、stateを含めて片付けた結果を記録する。
