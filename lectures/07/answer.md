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
- STEP 4 の `cloudfront_distribution_id`：`E1S173CW6WN9LV`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-04T15:54:42.292000+00:00 2026/12/04/[$LATEST]e1e8eaad6cd2445b8dbbacf27d50be5c Using model: us.amazon.nova-lite-v1:0
2026-12-04T15:54:43.552000+00:00 2026/12/04/[$LATEST]e1e8eaad6cd2445b8dbbacf27d50be5c Bedrock response: {"output": {"message": {"content": [{"text": "桃太郎は魔除けの桃を持ち、年老いた爺婆に拾われました。犬、猿、雉に助けられ、鬼退治に向かい、宝を持ち帰りました。爺婆に感謝し、幸せに暮らしました。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 11, "outputTokens": 73, "totalTokens": 84, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-04T15:54:43.572000+00:00 2026/12/04/[$LATEST]e1e8eaad6cd2445b8dbbacf27d50be5c REPORT RequestId: 8b71e89e-f2db-4f6b-abc3-7b517b6083b8	Duration: 1298.88 ms	Billed Duration: 1299 ms	Memory Size: 128 MB	Max Memory Used: 90 MB
```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎　内容：初回デプロイを完了し、動作を確かめる。記録すること：動作・公開範囲・構成・月額試算
- やったこと：VS Code のローカル環境から AWS SSO で接続し、state 用 S3 バケットを用意。フロントエンドをビルドし、Terraform の plan を確認してから 36 リソースをデプロイした。CloudFront は `Deployed`、招待メールからログインし、パスワードを設定。ログイン後の画面から「桃太郎の話を3行で教えて」を送信し、回答が表示されることを確認した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：2026-12-04 15:54 UTC、`us.amazon.nova-lite-v1:0`。ブラウザーから送信した質問への回答が表示され、CloudWatch Logs に記録された。入力 11、出力 73、合計 84 tokens。Lambda の実行時間 1,298.88 ms、請求対象 1,299 ms、メモリ使用量 90/128 MB。
  - 公開範囲：画面は CloudFront で配信される。URL はこの記録に含めない。サインアップは無効で、Cognito に登録した利用者だけがログインできる。API は Cognito 認証が必要で、未ログインのリクエストは `HTTP/2 401` を返した。
  - 構成：画面配信は CloudFront、画面ファイルは S3、認証は Cognito、API 入口は API Gateway、処理は Lambda（Python 3.14）、回答生成は Amazon Bedrock Nova Lite、ログは CloudWatch Logs。Terraform state は別の S3 バケットに保存。
  - 月額試算：利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回/月と仮定。1 回あたりの実測値（入力 11、出力 73 tokens）と Bedrock の単価（入力 $0.06 / 100 万 tokens、出力 $0.24 / 100 万 tokens）を使うと、推論費は約 **$0.36/月**（入力 $0.0132、出力 $0.3504）。単価は [Amazon Bedrock 料金ページ](https://aws.amazon.com/bedrock/pricing/) を参照。無料利用枠を差し引かず、Lambda・API Gateway・CloudFront・S3・CloudWatch Logs 等の費用も含まない。1 回の短い質問の値を一定とした概算で、会話履歴が増えると実際の入力トークン数は増える。
- AI ツールを使った箇所と、自分で確かめた範囲：AI ツールはローカルの Terraform/AWS CLI 設定、plan の確認、デプロイ、未認証 API の検証、ログ確認、月額計算に使用。利用者本人が招待メールを確認し、初回ログイン・パスワード設定・ログイン後の画面表示を確認した。了承後、AI がブラウザーからテスト質問を1回送信し、回答表示と CloudWatch Logs を確認した。パスワードは記録していない。
- 気づき・疑問：Terraform の Homebrew インストールは Command Line Tools の更新要求で止まったため、HashiCorp 配布バイナリをチェックサム検証してローカルに配置した。Codespaces を使わない場合、AWS CLI と Terraform の準備が別途必要だった。「3行で」と指定しても回答は一段落で返り、明示的な改行はなかった。短い質問でも実測で出力 token 数に差があり、月額試算は目安として扱う。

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

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
