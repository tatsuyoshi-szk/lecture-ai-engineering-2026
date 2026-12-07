# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。 -->

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック：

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
      + version                        = (known after apply)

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

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`E30Y37YLV43M5X`
- STEP 5 のログイン前の API の結果：HTTP status `401`（`curl -w` で確認）
- STEP 5 の Lambda のログ：未取得。Cognitoログイン後の質問送信が未完了のため、後続の更新で追記します。
- 気づき・疑問：plan は追加のみで、変更・削除はありませんでした。未認証の API 呼び出しは 401 になりました。認証後の回答と Lambda ログは未確認です。

## 宿題

- どこまで進んだか：基礎（途中まで。ログイン後の確認・月額試算は未完了）
- やったこと：AWS SSO、state 用 S3 バケット作成、フロントエンドのビルド、Terraform の `fmt -check`・`validate`・plan・apply、未認証 API の 401 確認。
- 基礎の記録（動作・公開範囲・構成・月額試算）：
  - 動作：未認証アクセスで 401 を確認。ログイン後の回答・モデル・トークン数・実行時間は未確認。
  - 公開範囲：画面は CloudFront から配信。ログインできるのは設定したメールアドレスに限られ、API は Cognito 認証が必要。未認証の API 呼び出しは 401。
  - 構成：CloudFront（画面配信）、S3（画面ファイルと Terraform state）、Cognito（認証）、API Gateway（API入口）、Lambda（処理）、Bedrock Nova Lite（回答生成）、CloudWatch Logs（ログ）。
  - 月額試算：未算出。ログから1回分の入力・出力トークン数を確認後、質問数と Bedrock 単価で追記します。推論以外の AWS 利用料も別途発生します。
- AI ツールを使った箇所と、自分で確かめた範囲：Codex を使って手順実行を補助し、Terraform の書式・構文、plan の追加件数と IAM 権限、apply、未認証 API の応答を確認しました。AWS のログイン承認は本人が行いました。認証後の動作は未確認です。
- 気づき・疑問：AWS リソースは片付けるまで料金が続くため、動作確認・提出後に片付けます。

### 実装 の記録

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

### 発展1 の記録

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

- 2-1 判断の基準（Green を出す前に決めたもの）：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

- 片付けの状況：後で行う（予定の時期：基礎課題の動作確認後）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
