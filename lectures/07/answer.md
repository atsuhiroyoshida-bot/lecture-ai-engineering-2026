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
- STEP 4 の `cloudfront_distribution_id`：`E2AC46A16PD7X0`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`（本文は `{"message":"Unauthorized"}`）
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T22:54:01.330000+00:00 2026/12/06/[$LATEST]b4863d614123474c8ce3817aadce00c1 Using model: us.amazon.nova-lite-v1:0
2026-12-06T22:54:02.321000+00:00 2026/12/06/[$LATEST]b4863d614123474c8ce3817aadce00c1 Bedrock response: {"output": {"message": {"content": [{"text": "AWS Lambda は、サーバーレスコンピューティングサービスで、実行中のコードをホスト・実行・管理し、スケール・支払いを行います。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 15, "outputTokens": 40, "totalTokens": 55, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T22:54:02.330000+00:00 2026/12/06/[$LATEST]b4863d614123474c8ce3817aadce00c1 REPORT RequestId: 86e3cd00-9d5b-4b2d-b475-8bea1b36d4b8	Duration: 2849.15 ms	Billed Duration: 3189 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 339.25 ms
```

- 気づき・疑問：plan を読んで意外だったのは、作られる36個のうち17個が API Gateway の部品だったことです。入口が1つでも、トークンの検証役やブラウザの事前の問い合わせ（OPTIONS）への応答が、別々の資源として並ぶのだと分かりました。apply は約4分かかりましたが、そのうち2分48秒は CloudFront で、ほかは数秒ずつで終わっています。ログインせずに curl で呼ぶと 401 で断られ、その時刻の行は Lambda のログに無かったので、トークンの確認は API Gateway の段で止まっているように見えます。デプロイ直後の最初の1回は Init Duration（339 ms）が足されて、課金の時間が実行時間より長くなっていました。疑問に思ったのは、Lambda の権限で bedrock:InvokeModel の対象が `Resource = "*"` になっている点です。使うモデルは環境変数で Nova Lite に決めているだけなので、権限の側でもモデルを絞ったほうが安全ではないかと考えています。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：演習で作ったアプリをそのまま使い、動作、公開範囲、構成を自分の結果で確かめ、AWS の価格表の単価で月額を試算しました。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：2026-12-07 07:54（ログの時刻は UTC で 2026-12-06 22:54）に画面から質問を1つ送り、回答が返りました。ログでは、使ったモデルは `us.amazon.nova-lite-v1:0`、トークン数は入力15、出力40、合計55でした。Lambda の実行時間は 2,849 ms、課金の時間は 3,189 ms で、差はデプロイ直後の初回の起動（Init Duration 339 ms）の分です。メモリは 128 MB のうち 90 MB を使っていました。
  - 公開範囲：画面の URL は誰でも開けますが、出るのはログイン画面だけで、チャットは使えません。サインアップの画面は無く、Cognito の設定でも管理者だけがユーザーを作れるようになっていて、ログインできるのは `allowed_emails` に書いた自分1人です。API はトークンが無いと API Gateway の段で 401 になり、その呼び出しは Lambda のログに残っていませんでした。画面のファイルを置いた S3 は一般公開を禁止していて、読めるのはこのアプリの CloudFront だけです。
  - 構成：`terraform state list` で見ると、作った資源は36個（ほかに読み取りだけの data が8個）でした。画面の配信（CDN）は `aws_cloudfront_distribution.website` と S3 を読むための `aws_cloudfront_origin_access_control.website`、画面ファイルの保存は `aws_s3_bucket.website` と守りの設定3つ、ファイル4つ（`index.html`、CSS、JS、`config.js`）です。利用者の認証は `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]`、API の入口は `aws_api_gateway_rest_api.chatbot` をはじめとする17個、アプリの処理は `aws_lambda_function.chat` と呼び出しの許可、ログは `aws_cloudwatch_log_group.chat_lambda` です。回答の生成（Bedrock）は資源としては作られず、`aws_iam_role_policy.chat_lambda_bedrock` の呼び出す権限と、Lambda の環境変数 `MODEL_ID` で決まっています。
  - 月額試算：利用者100人×1日10回×20日＝月20,000回と置きました。ログの実測は1問1答で入力15、出力40トークンでしたが、会話を続けるとそれまでの会話も入力に入るので、5往復の会話の平均として1回あたり入力500、出力200トークンと置きました。Nova Lite の単価（us-east-1、オンデマンド）は入力 0.00006ドル／1,000トークン、出力 0.00024ドル／1,000トークンで、推論の月額は 20,000 ×（500 × 0.00006 ＋ 200 × 0.00024）÷ 1,000 ＝ 1.56ドルです。ほかのサービスも無料利用枠を引く前の額で足すと、Cognito（Essentials、100人×0.015ドル）1.50ドル、API Gateway（質問と事前の OPTIONS で40,000回）0.14ドル、Lambda（20,000回、1回3秒×128MB）0.13ドル、CloudFront（日本向けに0.49GBと8,000回）0.07ドル、CloudWatch Logs 0.02ドル、S3 はほぼ0で、合計は約3.41ドルになりました。単価は AWS の価格の API（2026-12-07 に取得）の値です。呼び出しに使っている `us.` で始まる地域をまたぐ呼び方の単価が us-east-1 と同じかは確かめていません。無料利用枠の条件も、まだ確かめていません。
- AI ツールを使った箇所と、自分で確かめた範囲：手順の確認と文章の下書きに AI ツールを補助として使いました。コマンドの実行、アカウントIDの確認、ブラウザでのログインと質問、plan と apply の結果、401 とログの確認、月額の仮定の決定と式の確認は自分で行いました。
- 気づき・疑問：月額を出してみて意外だったのは、推論の 1.56ドルに対して、ログインの仕組み（Cognito）が 1.50ドルとほぼ同じ額になったことです。推論は質問の数と長さで増えますが、Cognito は人数で決まるので、少人数がたくさん使う使い方と、大人数がたまに使う使い方では、どちらが効いてくるかが逆になりそうです。また、出力の単価が入力の4倍なので、回答を短くする指示は、そのまま費用を下げる手段になると思いました。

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
- `terraform destroy` の最後の行：`Destroy complete! Resources: 36 destroyed.`
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`（手元の Mac の標準の bash 3.2 では、`delete-state-bucket.sh` が版を消す `delete-objects` の `--query` の引用符でエラーになりました。その部分だけを、一覧を一時ファイルに書き出して `file://` で渡す形に直した写しで実行しました。片付けの後、S3、CloudFront、Lambda、API Gateway、Cognito、CloudWatch Logs に simplechat の資源が残っていないことを確かめました。）
