# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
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
      + source_code_hash               = "brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0="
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
- STEP 4 の `cloudfront_distribution_id`：`E7IHMAAE46T1V`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`（本文は`{"message":"Unauthorized"}`）
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T14:20:25.023000+00:00 2026/12/06/[$LATEST]41f52494399943af953daa8d497cba73 Using model: us.amazon.nova-lite-v1:0
2026-12-06T14:20:29.151000+00:00 2026/12/06/[$LATEST]41f52494399943af953daa8d497cba73 Bedrock response: {"output": {"message": {"content": [{"text": "AWS Lambda は、Amazon Web Services (AWS) が提供するサーバレスコンピューティングサービスです。このサービスを使用すると、バックグラウンドでコードを実行し、特定のトリガー（例：HTTPリクエスト、データベースの更新、ファイルアップロードなど）に応じて自動的にスケールアップまたはスケールダウンすることができます。\n\n主な特徴は以下の通りです：\n\n1. **サーバレス**: サーバーを管理する必要がないため、インフラストラクチャの管理にかかる時間とコストを削減できます。\n\n2. **イベント駆動型**: 特定のイベントやトリガーに応じてLambda関数が自動的に実行されます。例えば、Amazon S3バケットへのファイルのアップロード、Amazon DynamoDBテーブルの更新、HTTPリクエストなどです。\n\n3. **自動スケーリング**: Lambdaは自動的にリソースをスケールし、要求に応じてコンピューティングパワーを調整します。これにより、コスト効率が高くなります。\n\n4. **多言語サポート**: AWS LambdaはNode.js、Python、Java、C#、Ruby、Go、PowerShell、カスタムランタイムなど、多数のプログラミング言語をサポートしています。\n\n5. **短命な実行**: Lambda関数は短時間で実行され、最大15分まで実行可能です（ただし、設定によって変更可能）。\n\n6. **統合**: AWSの他のサービス（例：Amazon S3、Amazon DynamoDB、Amazon API Gatewayなど）とシームレスに統合できます。\n\n7. **セキュリティ**: AWSのセキュリティ機能（IAMロール、VPCサポート、KMSなど）を使用してLambda関数を保護できます。\n\n以下はAWS Lambdaの基本的な使用例です：\n\n- **ウェブアプリケーションのバックエンド処理**: HTTPリクエストに応じてLambda関数を実行し、データベースからのデータを取得したり、ビジネスロジックを実行したりします。\n- **データ処理パイプライン**: S3バケットにアップロードされたファイルをトリガーとして使用し、データの変換や処理を行うことができます。\n- **リアルタイムファイル処理**: ファイルのアップロード時にLambda関数を実行し、画像のサイズ変更や変換、テキストの抽出などを行います。\n\nAWS Lambdaは、アプリケーションの特定の部分をコードとして実行し、他の部分をAWSのサービスに任せるサー"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 8, "outputTokens": 512, "totalTokens": 520, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T14:20:29.164000+00:00 2026/12/06/[$LATEST]41f52494399943af953daa8d497cba73 REPORT RequestId: 76add56b-f832-4176-b8b5-1eaf17321bcc	Duration: 5941.33 ms	Billed Duration: 6274 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 332.49 ms
```

- 気づき・疑問：
  - 実行環境は Codespaces ではなく、手元の WSL に Terraform 1.17.2（講座と同じ版）・AWS CLI v2・Node.js LTS を入れて行った
  - STEP 1 の確認で、自分のアカウントの Bedrock（Nova Lite）を呼び出せた。ログにも`Switching to the shared Bedrock role`の行はなく、共有の Bedrock には切り替わっていない
  - 「AWS Lambda とは何ですか？」の回答は`stopReason: max_tokens`で、出力 512 トークン（`index.py`の`maxTokens`）で途中で切れていた。画面でも文の途中で終わっていた
  - 実行時間 5.9 秒のほとんどは Bedrock の応答待ちで、メモリは 128 MB のうち 90 MB しか使っていない。初回の呼び出しなので`Init Duration`（コールドスタート）0.33 秒も含まれる
  - plan の`aws_lambda_function.chat`で、`publish = false`（バージョンを作らない）になっていた。発展2 ではここを`true`にする

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：演習の STEP 1〜5 で初回デプロイを完了し、動作・公開範囲・構成・月額試算を記録した
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - **動作**：2026-12-06 14:20:25〜14:20:29（UTC。日本時間 23:20）に、画面から「AWS Lambda とは何ですか？」を 1 回送った。使ったモデルは`us.amazon.nova-lite-v1:0`。トークン数は入力 8・出力 512（合計 520）。実行時間は`Duration` 5,941 ms（課金 6,274 ms、うち`Init Duration` 332 ms）、メモリ使用 90 MB / 128 MB
  - **公開範囲**：

    | 対象 | 誰が使えるか | 確かめたこと |
    |---|---|---|
    | 画面の URL（CloudFront） | URL を知っていれば誰でも画面（HTML・JS）を開ける。地域の制限もない | 画面を開けても、ログインしないと質問できない |
    | サインアップ | 誰もできない（`allow_admin_create_user_only = true`）。画面に **Create Account** のタブがない | ユーザーは Terraform が`allowed_emails`のアドレスだけを作る |
    | ログイン | `allowed_emails`に書いた 1 アドレスだけ | 招待メールの仮パスワードでログインし、新しいパスワードに変えて使えた |
    | API（`POST /chat`） | Cognito のトークンを持つ人だけ（`authorization = "COGNITO_USER_POOLS"`） | トークンなしの`curl`は`HTTP/2 401`。API Gateway で止まり、Lambda のログにも出ない |

    ログインしないと、質問の送信（Bedrock の呼び出し）ができない。認証なしで通るのは、CORS の事前確認（`OPTIONS`）だけ
  - **構成**（`terraform state list`の 36 リソースの対応）：

    | 役割 | リソース |
    |---|---|
    | 画面の配信（CDN） | `aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website` |
    | 画面ファイルの保存 | `aws_s3_bucket.website`、`_public_access_block`、`_policy`、`_cors_configuration`、`aws_s3_object.index_html`・`config_js`・`frontend[...]`（css・js の 2 つ） |
    | 利用者の認証 | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]` |
    | API の入口 | `aws_api_gateway_rest_api.chatbot`、`_resource.chat`、`_method`・`_integration`（`chat_post`と`options`）、`_authorizer.cognito`、`_deployment.chatbot`、`_stage.prod`、`_gateway_response.cors`など 17 個 |
    | アプリの処理 | `aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`、`aws_iam_role.chat_lambda`、`aws_iam_role_policy_attachment.chat_lambda_basic` |
    | 回答の生成 | `aws_iam_role_policy.chat_lambda_bedrock`（`bedrock:InvokeModel`などの権限）と Lambda の環境変数`MODEL_ID` |
    | ログ | `aws_cloudwatch_log_group.chat_lambda` |
  - **月額試算**：
    - 前提：利用者 100 人 × 1 日 10 回 × 20 日 = 月 20,000 回。1 回あたり入力 8・出力 512 トークン（今回のログ。会話を続けると履歴が入力に加わるので、入力はこれより増える）
    - 単価：AWS の Price List API（`aws pricing get-products`、us-east-1、2026-12-06 に取得）で確かめた。Nova Lite のオンデマンドは入力 $0.00006 / 1K トークン、出力 $0.00024 / 1K トークン。料金ページは単価の表が動的に表示されるため、API の値を使った
    - 推論の月額 = 20,000 ×（8 × 0.00006 / 1,000 ＋ 512 × 0.00024 / 1,000）= 20,000 × $0.00012336 = **約 $2.47**。99% 以上が出力の分
    - 参考（無料利用枠を引く前。単価は同じ API で確認）：Lambda のリクエスト 20,000 × $0.20 / 100 万 = $0.004、実行時間 20,000 × 6.274 秒 × 0.125 GB = 15,685 GB 秒 × $0.0000166667 = 約 $0.26、API Gateway 20,000 × $3.50 / 100 万 = $0.07。ここまでの合計は**約 $2.80 / 月**。CloudFront・S3・CloudWatch Logs・Cognito は利用量が小さいので計算していない
    - 無料利用枠：Lambda には毎月 100 万リクエストと 40 万 GB 秒の無料枠があり、この利用量なら Lambda は 0 円になる見込み。条件はアカウントの種類によって違うので、別に確かめる必要がある
- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI（Claude Code）が行ったこと：ツールのインストール、state バケットの作成、`terraform.tfvars`の作成、init から apply までのコマンド実行、plan とログの要約、単価の取得と計算、この欄の下書き
  - 自分で確かめたこと：AWS SSO のログインと許可、plan の件数・作られるリソース・権限を読んで apply を承認したこと、招待メールの仮パスワードでのログインとパスワード変更、画面から質問して回答が返ったこと
- 気づき・疑問：
  - 月額の大部分は出力トークンで決まる。今回は`maxTokens = 512`で回答が切れていたので、上限を上げると回答は完全になるが、出力の分だけ費用も増える。上限は品質と費用の両方で決める必要がある
  - Lambda の実行時間は、ほとんどが Bedrock の応答待ちなのに課金される。応答が長いほど Lambda の費用も増えるので、ストリーミングにすると変わるのか気になった
  - 画面の URL 自体は誰でも開けるので、守っているのは Cognito と API Gateway の認証だ。URL を隠すことは補助で、認証が本当の守りだと分かった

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

- 片付けの状況：済（2026-12-06）
- `terraform destroy` の最後の行：`Apply complete! Resources: 0 added, 0 changed, 36 destroyed.`（`terraform plan -destroy -out=destroy.tfplan`で削除対象が`Plan: 0 to add, 0 to change, 36 to destroy.`だけであることを確かめてから、`terraform apply destroy.tfplan`で削除したため、`Destroy complete!`ではなくこの表示になった。約 3 分 25 秒）
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`（Versions 9 件・DeleteMarkers 4 件を削除）
- 残っていないことの確認：コンソールの代わりに AWS CLI で、us-east-1 の S3（simplechat で始まるバケット）・CloudFront・Lambda・API Gateway・Cognito・CloudWatch Logs（`/aws/lambda/simplechat`）・IAM ロール（simplechat で始まるもの）がすべて 0 件であることを確かめた
