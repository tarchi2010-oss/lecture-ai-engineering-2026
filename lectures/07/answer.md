# 第7回 解答


## 演習


- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.

- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：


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
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::801829805030:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```


- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.

- STEP 4 の `cloudfront_distribution_id`：E3EP6EAWZJWHXK

- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401

- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：


```text
2026-12-03T06:25:32.818000+00:00 2026/12/03/[$LATEST]960afc27625340ed94985095be4ecd45 Using model: us.amazon.nova-lite-v1:0
2026-12-03T06:25:33.991000+00:00 2026/12/03/[$LATEST]960afc27625340ed94985095be4ecd45 Bedrock response: {"output": {"message": {"content": [{"text": "日本の首都は東京です。東京は日本政府の所在地であり、政治、経済、文化の中心地として機能しています。東京は世界有数の大都市で、多数の観光名所や歴史的建造物があり、国際的な都市として知られています。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 7, "outputTokens": 60, "totalTokens": 67, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-03T06:25:33.998000+00:00 2026/12/03/[$LATEST]960afc27625340ed94985095be4ecd45 REPORT RequestId: ec46dc9c-fddb-436f-a871-1341cd1ea2c5 Duration: 2940.71 ms Billed Duration: 3276 ms Memory Size: 128 MB Max Memory Used: 90 MB Init Duration: 335.26 ms
```


- 気づき・疑問：
  - plan を先に読んで、作られるものが 36 個の作成だけであることと、Lambda に許可される操作が Bedrock の 2 つだけであることを確かめてから apply できたので、安心して実行できた。
  - apply では CloudFront の作成に約 3 分かかった。
  - 最初のログインで、AWS アクセスポータルで決めたパスワードと、招待メールの仮パスワードを取り違えて、一度ログインに失敗した。画面ごとに使うパスワードが違うことを確かめた。


## 宿題


- どこまで進んだか：基礎

- やったこと：演習の初回デプロイを完了し、ログイン、質問への回答、ログイン前の API が 401 で断られること、Lambda のログを確認した。ログの usage をもとに、推論の月額試算を行った。

- 基礎の記録（動作・公開範囲・構成・月額試算）：
  - 動作：2026-12-03 15:25（日本時間）ごろ、画面から質問「日本の首都はどこですか？」を送り、回答が返った。Lambda のログで確かめた内容は次のとおり。使ったモデルは us.amazon.nova-lite-v1:0、入力 7 トークン、出力 60 トークン（合計 67 トークン）、Lambda の実行時間は 2940.71 ms（課金対象 3276 ms、メモリは 128 MB 中最大 90 MB 使用）。
  - 公開範囲：画面の URL 自体は誰でも開けるが、ログインできるのは `allowed_emails` に書いた自分のアドレスだけ。サインアップの画面はなく、登録していないアドレスではログインできない。API はログインのトークンがないと 401（Unauthorized）を返し、Lambda は呼ばれない。
  - 構成：作られた 36 個のリソースと、アプリの役割の対応は次のとおり。
    - 画面の配信：aws_cloudfront_distribution（CloudFront）
    - 画面のファイル置き場：aws_s3_bucket と aws_s3_object（index.html、config.js、assets の JS/CSS）
    - ログインの管理：aws_cognito_user_pool、aws_cognito_user_pool_client、aws_cognito_user（許可したアドレスのユーザー）
    - 質問の受け付けと認証の確認：aws_api_gateway_rest_api と、その resource、method、integration、deployment、stage、authorizer（Cognito）
    - 質問への回答を作る処理：aws_lambda_function.chat（関数名 simplechat-chat）
    - AI の呼び出し：Amazon Bedrock の us.amazon.nova-lite-v1:0
    - Lambda の権限：aws_iam_role と aws_iam_role_policy（Bedrock は InvokeModel と InvokeModelWithResponseStream だけを許可）
    - ログの保存：aws_cloudwatch_log_group
    - Terraform の state の保存：setup-state-bucket.sh で作った S3 バケット
  - 月額試算：前提は、利用者 100 人 × 1 日 10 回 × 20 日 = 月 20,000 回の質問。1 回あたりのトークン数は、STEP 5 のログの usage から入力 7、出力 60。単価は Amazon Bedrock の料金ページで確かめた Nova Lite（us-east-1、オンデマンド）の入力 0.06 ドル／100 万トークン、出力 0.24 ドル／100 万トークン。
    - 1 回あたり = 7 × 0.06／1,000,000 ＋ 60 × 0.24／1,000,000 = 0.00001482 ドル
    - 推論の月額 = 20,000 回 × 0.00001482 ドル = 0.2964 ドル ≒ 約 0.30 ドル（無料利用枠を引く前）
    - 会話を続けると、それまでの会話が入力に含まれるため、入力トークンは増える。また、Lambda、API Gateway、CloudFront、S3、CloudWatch Logs の料金は別にかかる。

- AI ツールを使った箇所と、自分で確かめた範囲：手順の案内と、この記録の文案の作成に AI アシスタント（Muse）を使った。コマンドの実行、plan の確認、apply、ログインと動作の確認、401 とログの確認は、すべて自分で行った。

- 気づき・疑問：
  - 推論の月額は約 0.30 ドルと小さかった。今回の 1 回では、出力のトークン数（60）が入力（7）の約 8.6 倍で、単価も出力が入力の 4 倍なので、費用のほとんどは出力側だった。回答が長くなる使い方では、出力の量が費用を左右すると思った。


## 片付け


- 片付けの状況：済

- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.

- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-************-us-east-1 を削除しました。