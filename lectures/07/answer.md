# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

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
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E27GIS1CYS0HY5
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T18:40:54.752000+00:00 2026/12/06/[$LATEST]4ab28dd499694c08ab394aa81f8817b0 Using model: us.amazon.nova-lite-v1:0
2026-12-06T18:40:56.408000+00:00 2026/12/06/[$LATEST]4ab28dd499694c08ab394aa81f8817b0 Bedrock response: {"output": {"message": {"content": [{"text": "日本は国家であり、アジアに位置する島国です。東京都は日本にありますが、東京都は国家ではありません。では、首都とは何でしょうか。\n\n首都は、首（す）の都（みやこ）と書き、その国の政治の中心地を指します。例えば、日本国内で言えば、東京都は日本政府の所在地であり、首相官邸や国会議事堂、最高裁判所が所在する都市です。更に琉球政府時代の首都である那覇市を含める場合もあります。\n\nしたがって、東京都は日本の首都と言えるでしょう。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 5, "outputTokens": 134, "totalTokens": 139, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T18:40:56.412000+00:00 2026/12/06/[$LATEST]4ab28dd499694c08ab394aa81f8817b0 REPORT RequestId: 485be43e-68bc-42a9-bc4f-a5180a0562c8    Duration: 3728.59 ms   Billed Duration: 4096 ms Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 366.99 ms
```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装 / 発展1 / 発展2
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作（Lambda `simplechat-chat` の CloudWatch Logs で確認）：
    - 時刻：2026-12-06 18:40:54〜18:40:56（UTC）／2026-12-07 03:40:54〜03:40:56（JST）
    - 使ったモデル：`us.amazon.nova-lite-v1:0`（ログの `Using model:` の行。環境変数 `MODEL_ID` と同じ）
    - トークン数：入力 5／出力 134／合計 139（`stopReason: end_turn` で、途中で切れずに最後まで生成された）
    - 実行時間：Duration 3728.59 ms（課金対象は 4096 ms）。コールドスタートだったため、Init Duration 366.99 ms が別にかかった。`Using model` から `Bedrock response` までの約 1.7 秒が Bedrock の応答待ち
    - メモリ：割り当て 128 MB のうち、最大 90 MB を使用
  - 公開範囲：
    - 画面の URL（CloudFront）：URL を知っていれば誰でも開ける（地域の制限なし、HTTP は HTTPS へリダイレクト）。開けるのはログイン画面と画面ファイル（HTML・JS）だけ。S3 バケットはパブリックアクセスをブロックしていて、CloudFront 経由（OAC）でしか読めない
    - API（API Gateway の `POST /chat`）：エンドポイントは公開されているが、Cognito のトークン（`Authorization` ヘッダー）がないと API Gateway が 401 を返し、Lambda は呼ばれない（ログにも出ない）。認証なしで通るのは CORS のプリフライト（`OPTIONS`）だけ
    - サインアップ：誰もできない（`allow_admin_create_user_only = true`）。画面に Create Account のタブはなく、ユーザーは Terraform が `allowed_emails` のアドレスだけを作る。チャットを使えるのは、そのアドレスで招待メールの仮パスワードからログインした人だけ
    - ログインしないとできないこと：チャットの送信（Bedrock の呼び出し）全部。ログイン失敗時に「ユーザーがいない」とは返さない設定（`prevent_user_existence_errors`）なので、登録済みのアドレスを外から調べることもできない

- AI ツールを使った箇所と、自分で確かめた範囲：
- 気づき・疑問：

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
