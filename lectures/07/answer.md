# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行： Plan: 36 to add, 0 to change, 0 to destroy.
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
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行： Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`： `E169MG1SDQG693`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）： `HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-07T06:57:37.190000+00:00 2026/12/07/[$LATEST]06e2d98acc4d4c1586025cc40e6a6650 Using model: us.amazon.nova-lite-v1:0
2026-12-07T06:57:38.038000+00:00 2026/12/07/[$LATEST]06e2d98acc4d4c1586025cc40e6a6650 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどのようなお手伝いをすることができますか？何か質問や話したいことがありましたら、ぜひ教えてくださいね。元気ですか？😊"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 35, "totalTokens": 37, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T06:57:38.051000+00:00 2026/12/07/[$LATEST]06e2d98acc4d4c1586025cc40e6a6650 REPORT RequestId: 158a46d4-4f1b-419c-8f0b-0a412bb1cbd5	Duration: 2599.11 ms	Billed Duration: 2948 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 348.79 ms
```

- 気づき・疑問： 適用前に、Lambda の実行環境が Python 3.14、タイムアウトが 30 秒、モデルが Nova Lite であることを確認できた。未認証の POST は 401 になり、有効な認証がチャット API の利用に必要だと分かった。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと： 保存した plan を適用して AWS にチャットアプリをデプロイした。未認証の API 応答と CloudWatch の推論ログを確認し、構成と月額推論費をまとめた。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：2026-12-07 06:57:37 UTC に `us.amazon.nova-lite-v1:0` が呼び出され、06:57:38 UTC に応答が記録された。入力は 2 トークン、出力は 35 トークン（計 37）。Lambda の `Duration` は 2,599.11 ms、初期化時間は 348.79 ms だった。
  - 公開範囲：CloudFront の画面と API Gateway のエンドポイントにはインターネットから到達できる。画面でログインできるのは `allowed_emails` で事前登録した Cognito ユーザーで、セルフサインアップは無効。未ログインでも画面は表示できるが、`POST /chat` に有効な認証トークンがなければ回答を生成できない（実測で 401）。
  - 構成：`aws_cloudfront_distribution.website` が配信し、公開アクセスをブロックした `aws_s3_bucket.website` が画面ファイルを保持する。`aws_cognito_user_pool.chatbot` と `aws_cognito_user.allowed` が利用者を管理し、`aws_api_gateway_authorizer.cognito` が `aws_api_gateway_rest_api.chatbot` のチャットリクエストを認証する。`aws_lambda_function.chat` が Bedrock の Nova Lite を呼び出し、`aws_cloudwatch_log_group.chat_lambda` に実行ログを記録する。Terraform の state は画面用とは別の S3 バケットに保存する。
  - 月額試算：100 人 × 1 日 10 回 × 20 日 = 月 20,000 回と仮定。1 回の実測値（入力 2、出力 35 トークン）と Nova Lite のオンデマンド単価（100 万トークンあたり入力 0.06 USD、出力 0.24 USD）を使うと、`20,000 × (2 × 0.06 + 35 × 0.24) ÷ 1,000,000 = 0.1704 USD/月`。無料枠適用前の Bedrock 推論費のみで、Lambda・API Gateway・CloudFront・S3・CloudWatch Logs などの費用は別途かかる。[AWS の Nova Lite 単価](https://aws.amazon.com/blogs/migration-and-modernization/migrate-your-ai-workloads-to-amazon-bedrock-with-aws-transform/)
- AI ツールを使った箇所と、自分で確かめた範囲： 初回の plan・apply、未承認のPOSTが401になるか確認、ブラウザから質問、料金の調査・試算の確認。エージェントはCloudWatchのログの取得、料金の調査と試算に使用した。
- 気づき・疑問：会話履歴が入力に加わるため、短い 1 回の実測値を使った試算は長い会話にも当てはまるか、複数ターンの `usage` を測って確かめたい。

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

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済
- Terraform の削除結果（保存した削除計画を `terraform apply` で適用）：`Apply complete! Resources: 0 added, 0 changed, 36 destroyed.`
- state 用のバケットの削除（アカウント ID は伏せています）：バケット `simplechat-tfstate-<ACCOUNT_ID>-us-east-1` を削除しました。
