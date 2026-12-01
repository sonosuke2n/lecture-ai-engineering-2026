# 第7回 解答

## 演習

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan の aws_lambda_function.chat のブロック：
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

- STEP 4 の apply の最後の行（初回実行時に画面で確認）：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の cloudfront_distribution_id：EMNV50ZV8IXHJ
- STEP 5 のログイン前の API の結果：HTTP/2 401
- STEP 5 の Lambda のログ：
```text
2026-12-01T14:48:42.531000+00:00 2026/12/01/[$LATEST]8522694b9030415a8bd1de9855ff35f8 Using model: us.amazon.nova-lite-v1:0
2026-12-01T14:48:44.336000+00:00 2026/12/01/[$LATEST]8522694b9030415a8bd1de9855ff35f8 Bedrock response: {"output": {"message": {"content": [{"text": "日本の首都は東京です。\n\n東京は、アジア有数の大都市で、政治、経済、文化の中心地です。東京は23の特別区に分かれており、その中でも特に「東京都区部」と呼ばれる中心部の13の区は、東京の中心的な部分を形成しています。東京は、世界で最も人口の多い都市圏の一つであり、多様な文化、歴史的な場所、現代的な都市生活が混在しています。東京タワーやスカイツリー、渋谷や原宿といった場所は、国内外から多くの観光客を引き付けています。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 10, "outputTokens": 130, "totalTokens": 140, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-01T14:48:44.353000+00:00 2026/12/01/[$LATEST]8522694b9030415a8bd1de9855ff35f8 REPORT RequestId: 45875b91-1189-454a-828a-822ab223dd69	Duration: 3822.01 ms	Billed Duration: 4123 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 300.63 ms
```

- 気づき・疑問：applyが完了した後、同じplanをもう一度実行すると、Saved plan is staleと表示されました。最初の実行は成功していたので、その後ブラウザでログインし、チャットに回答が返ることを確かめました。認証情報を付けないAPIアクセスでは、401が返ることも確認しました。

## 宿題

- どこまで進んだか：基礎
- やったこと：SSO認証を設定し、フロントエンドをビルドしてTerraformでデプロイしました。ログイン後のチャット、認証なしのAPIアクセス、Lambdaのログを確認しました。実装・発展課題は未実施です。

### 基礎の記録

#### 動作

2026年12月1日23時48分ごろ（日本時間）に、「日本の首都を一言で教えてください。」と送信し、「日本の首都は東京です。」で始まる回答を確認しました。

- モデル：us.amazon.nova-lite-v1:0
- 入力10トークン、出力130トークン、合計140トークン
- Lambda Duration：3822.01 ms
- Billed Duration：4123 ms、Init Duration：300.63 ms
- メモリ設定128 MB、最大使用90 MB

処理時間は今回1回のLambdaの実測値です。ブラウザでの総待ち時間や平均値ではありません。

#### 公開範囲

構成上、画面はCloudFrontで公開配信され、チャットAPIにはCognito認証が必要です。事前登録した自分のユーザーでログインし、チャットの応答を確認しました。
認証情報なしでAPIにPOSTすると、HTTP/2 401とUnauthorizedが返り、アクセスが拒否されることを確認しました。未登録ユーザーによるログイン試験は未実施です。
配布コードの設定では、利用者が自由にサインアップすることはできず、`allowed_emails` に登録されたメールアドレスのユーザーだけがログインできる構成です。

#### 構成

| サービス | 役割 |
|---|---|
| S3 | フロントエンドを保存します。別のバケットにTerraformの状態を保存します。 |
| CloudFront | ブラウザに画面を配信します。 |
| Cognito | ユーザー認証を管理します。 |
| API Gateway | APIの入口となり、認証を確認してLambdaへ渡します。 |
| Lambda | リクエストを処理してBedrockを呼び出します。 |
| Bedrock | Nova Liteで回答を生成します。 |
| IAM | サービス間のアクセス権限を管理します。 |
| CloudWatch Logs | モデル、トークン使用量、実行時間などを記録します。 |

#### 月額試算

利用者100人が1日10回、月20日利用すると仮定し、月間20,000回としました。
各回が今回と同じ入力10・出力130トークンであると仮定します。
単価はAWS公式記事（2025年5月21日時点）の入力100万トークン当たり0.06米ドル、出力100万トークン当たり0.24米ドルを用います。

- 入力料金：10 × 20,000 ÷ 1,000,000 × 0.06 = 0.012米ドル
- 出力料金：130 × 20,000 ÷ 1,000,000 × 0.24 = 0.624米ドル
- Bedrock推論料金の合計：月額0.636米ドル

これは短い質問1回の使用量を全件に当てはめた試算で、実運用の平均使用量は未測定です。会話履歴や質問・回答が長くなると料金も変わります。
他のAWSサービスの料金、税金、無料枠、クレジットは含めていません。現在の請求額を示すものではありません。

単価の参照：[AWS公式記事](https://aws.amazon.com/blogs/machine-learning/effective-cost-optimization-strategies-for-amazon-bedrock/)

### 気づき・疑問

ログを見ると、使ったトークン数や処理時間を確認でき、料金の目安も計算できました。また、「一言で」と頼んでも長い説明が返ってきました。回答が返るかどうかに加えて、指定した長さや内容に合っているかも確認する必要があると感じました。

### Terraformで管理しているリソースの一覧

state用バケットは別のスクリプトで作成しています。以下の一覧にはデータソースも含まれます。

```text
data.archive_file.chat_lambda
data.aws_caller_identity.current
data.aws_cloudfront_cache_policy.caching_optimized
data.aws_cloudfront_response_headers_policy.security_headers
data.aws_iam_policy_document.chat_lambda_bedrock
data.aws_iam_policy_document.lambda_assume_role
data.aws_iam_policy_document.website_bucket
data.aws_region.current
aws_api_gateway_authorizer.cognito
aws_api_gateway_deployment.chatbot
aws_api_gateway_gateway_response.cors["DEFAULT_4XX"]
aws_api_gateway_gateway_response.cors["DEFAULT_5XX"]
aws_api_gateway_integration.chat_post
aws_api_gateway_integration.options["chat"]
aws_api_gateway_integration.options["root"]
aws_api_gateway_integration_response.options["chat"]
aws_api_gateway_integration_response.options["root"]
aws_api_gateway_method.chat_post
aws_api_gateway_method.options["chat"]
aws_api_gateway_method.options["root"]
aws_api_gateway_method_response.options["chat"]
aws_api_gateway_method_response.options["root"]
aws_api_gateway_resource.chat
aws_api_gateway_rest_api.chatbot
aws_api_gateway_stage.prod
aws_cloudfront_distribution.website
aws_cloudfront_origin_access_control.website
aws_cloudwatch_log_group.chat_lambda
aws_cognito_user.allowed[0]
aws_cognito_user_pool.chatbot
aws_cognito_user_pool_client.chatbot
aws_iam_role.chat_lambda
aws_iam_role_policy.chat_lambda_bedrock
aws_iam_role_policy_attachment.chat_lambda_basic
aws_lambda_function.chat
aws_lambda_permission.api_gateway
aws_s3_bucket.website
aws_s3_bucket_cors_configuration.website
aws_s3_bucket_policy.website
aws_s3_bucket_public_access_block.website
aws_s3_object.config_js
aws_s3_object.frontend["assets/index-CcxwEGk7.css"]
aws_s3_object.frontend["assets/index-Y9S7VBKr.js"]
aws_s3_object.index_html
```

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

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

- 片付けの状況：済（2026年12月2日）
- 実行方法：terraform plan -destroyで保存した削除計画を、terraform applyで適用しました。
- リソース削除の最後の行：Apply complete! Resources: 0 added, 0 changed, 36 destroyed.
- state用バケットの削除（delete-state-bucket.shの最後の行）：バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。
- バケット削除前に、stateに管理中のリソースがないことも確認しました。
