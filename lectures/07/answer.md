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
              + "SHARED_BEDROCK_ROLE_ARN" = null
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`EPTLZFR6AS46J`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（該当呼び出し。`Bedrock response` は使用量と終了理由を抜粋）：

```text
Using model: us.amazon.nova-lite-v1:0
Bedrock response: {"usage": {"inputTokens": 26, "outputTokens": 512, "totalTokens": 538, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}, "stopReason": "max_tokens", "metrics": null}
REPORT RequestId: ba0406fc-d35e-4bef-8d0c-d8273df2dd64  Duration: 4661.63 ms    Billed Duration: 4991 ms    Memory Size: 128 MB Max Memory Used: 90 MB  Init Duration: 328.64 ms
```

- 気づき・疑問：配布教材を `lec07` に取り込み、`npm ci` と `npm run build` が成功。Terraform 1.17.2 の `fmt -check` と `init -backend=false -lockfile=readonly` も成功。ローカル実行環境では provider の Unix ソケット作成が制限されていたため、講座指定の Codespaces に切り替えた。Codespaces で `validate` が成功し、保存済み plan を確認した。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎と実装を完了。
- やったこと：講座指定の Codespaces でフロントエンドをビルドし、AWS CLI の実行先が受講者用アカウントの Student ロール、対象リージョンが us-east-1 であることを確認した。指定 Nova Lite へ短い入力を送り、CLI で応答を確認した。承認を得て state 用 S3 を準備し、構文検証と plan を実行した。保存した plan を適用し、36件の作成完了を確認した。CloudFront は HTTP 200 でサインイン画面を表示し、未認証の質問 API は HTTP 401 を返した。state 用 S3 は公開ブロック4項目、バージョニング、AES256 暗号化、HTTPS 強制を実環境で確認した。
- 基礎の記録（構成と公開範囲の設計）：CloudFront が非公開 S3 の画面ファイルを HTTPS で配信する。画面の URL にはアクセスできる設計で、API Gateway の質問用 POST は Cognito トークンを要求する。自己サインアップを無効とし、管理者が登録した利用者だけがログインできる構成。API から Lambda（Python、128 MB）を呼び、バージニア北部を起点に Amazon Bedrock の米国内推論プロファイル `us.amazon.nova-lite-v1:0` を利用する。Lambda のログは CloudWatch Logs、Terraform state は画面配信用とは別の非公開 S3 に保存する。
- AI ツールを使った箇所と、自分で確かめた範囲：AI が教材の取り込み、構成確認、ローカルビルド、Terraform の書式確認、暫定費用の計算と記録を実施。受講者本人が GitHub と AWS にサインインし、state 用 S3 の作成とアプリの適用を承認した。受講者本人が Cognito の初回パスワード設定を行い、チャット画面にログインした。AI が認証済み画面から質問を送信し、回答と対応するログを確認した。実装では AI が変更と両方向の plan を確認し、受講者本人が再適用を承認した。受講者本人は Omnicampus の回答内容と、提出後の AWS 利用予定を最終確認する。
- 気づき・疑問：state 用 S3 の準備はアプリの apply より前に AWS 側の変更を伴うため、承認を分ける。デプロイ後の確認では、未認証の POST と認証後の質問を別に実行し、回答を返した呼び出しのトークン数と実行時間をログで照合する。

#### 月額試算

利用者1人、月200質問、1質問あたり入力2,000・出力500トークン、Lambda の課金時間2秒を仮定。米ドル、無料枠・クレジット・税を計算に含めず、CloudFront は日本の無料枠超過後最初の従量単価で換算した。下表は利用量を仮定した比較用の試算。

| サービス | 月間想定と単価 | 月額（USD） |
|---|---|---:|
| Amazon Bedrock | 入力40万・出力10万トークン。100万トークンあたり入力 $0.06、出力 $0.24 | 0.048000 |
| AWS Lambda | 200回 × 2秒 × 0.125 GB × $0.0000166667/GB秒 ＋ 200回 × $0.20/100万回 | 0.000873 |
| Amazon API Gateway | POST と OPTIONS を合わせて400回 × $3.50/100万回 ＋ 0.001 GB × $0.09/GB | 0.001490 |
| Amazon CloudFront | 日本向け転送0.1 GB × $0.114/GB ＋ HTTPS 500回 × $0.012/1万回 | 0.012000 |
| Amazon S3 | 画面・state を合わせて 0.01 GB × $0.023/GB月 ＋ 書込50回 × $0.005/千回 ＋ 読取100回 × $0.0004/千回 | 0.000520 |
| Amazon CloudWatch Logs | 取込0.001 GB × $0.50/GB ＋ 保存0.001 GB × $0.03/GB月 | 0.000530 |
| Amazon Cognito | Essentials 想定、1 MAU × $0.015 | 0.015000 |
| 合計 | 丸め前の値で合算 | **0.078413** |

2026年12月14日 00:02:20 JST に、認証済み画面から Terraform の plan の説明を質問した。Nova Lite の入力26・出力512トークン、Lambda の課金時間4.991秒を観測。同じ利用量でこの1回の実測を当てはめると、Bedrock 月額 $0.024888、Lambda 月額 $0.002120、その他の仮定も含めた合計は **約 $0.057／月**。単発の初回測定のため、会話履歴や質問の長さによって金額は変わる。

招待メールの追加送信、再試行、想定以上のアクセスやログ、Codespaces の費用は利用条件に応じて別途確認する。

[AWS公式・Bedrock](https://aws.amazon.com/bedrock/pricing/) / [Lambda](https://aws.amazon.com/lambda/pricing/) / [API Gateway](https://aws.amazon.com/api-gateway/pricing/) / [CloudFront](https://aws.amazon.com/cloudfront/pricing/pay-as-you-go/) / [S3](https://aws.amazon.com/s3/pricing/) / [CloudWatch](https://aws.amazon.com/cloudwatch/pricing/) / [Cognito](https://aws.amazon.com/cognito/pricing/)

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：`simplechat/lambda/index.py` の `inferenceConfig.maxTokens` を512から768に変更。変更前の回答が上限で途中終了したため、同じ質問に対して回答が完結するか検証する。
- plan の差分（最後の行と、変わるリソース）：`Plan: 0 to add, 1 to change, 0 to destroy.`。 `aws_lambda_function.chat` のコードハッシュの更新を確認した。承認後、`Apply complete! Resources: 0 added, 1 changed, 0 destroyed.` を確認した。
- 変更の前後の結果（同じ質問での違い）：両方とも新規の会話で「Terraformのplanを、初心者向けに具体例を含めて日本語で400字程度で説明してください。」を送った。変更前は入力26・出力512トークンで `max_tokens` により説明の途中で止まった。変更後は入力26・出力737トークンで `end_turn` となり、S3の差分例と説明が結びまで表示された。Lambda の課金時間は4.991秒から5.775秒になった。各条件1回の比較で、回答の長さや所要時間には試行間のばらつきがある。
- 変更後（2026年12月14日 00:08:50 JST）のログ：

```text
Using model: us.amazon.nova-lite-v1:0
Bedrock response: {"usage": {"inputTokens": 26, "outputTokens": 737, "totalTokens": 763, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}, "stopReason": "end_turn", "metrics": null}
REPORT RequestId: adc6e9a8-cfca-4b4c-b9e3-35e8cd026f17  Duration: 5430.07 ms    Billed Duration: 5775 ms    Memory Size: 128 MB Max Memory Used: 90 MB  Init Duration: 344.66 ms
```

- 変更後の月額試算：同じ月200問、無料枠・クレジット・税の控除なし。上記の実測値と基礎の周辺費用を使うと、推論 $0.035688、Lambda 約 $0.002446、合計は **約 $0.068／月**（変更前は約 $0.057／月）。
- 戻し方と、戻した結果：`maxTokens` を512に戻して再度 `terraform plan` し、Lambda 更新1件、追加・削除0件になることを検証した。戻す場合はその時点の計画を確認して承認後に適用する。検証後に作業コードは768に戻し、AWS に切り戻しの適用はしていない。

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

- 片付けの状況：作業のため、state 用 S3 を1件とアプリの Terraform 管理対象を36件作成した。実装確認後の `terraform state list` は44件で、AWS上に作成した管理対象と参照用データソースを含む。提出後に最終課題での再利用要否を確認し、第7回アプリの利用終了後に削除計画を確認する。承認を得てアプリ、state 保管用バケットの順に片付け、S3・CloudFront・Lambda・API Gateway・Cognito・CloudWatch Logs の残存を点検する。
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
