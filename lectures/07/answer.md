# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：`No changes. Your infrastructure matches the configuration.`（以前の apply でデプロイ済みのため、変更なしだった）
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（デプロイ済みで plan に `will be created` が出ないため、`terraform show -no-color` で現在の state から表示した）：

```text
# aws_lambda_function.chat:
resource "aws_lambda_function" "chat" {
    architectures                  = [
        "x86_64",
    ]
    arn                            = "arn:aws:lambda:us-east-1:<ACCOUNT_ID>:function:simplechat-chat"
    code_sha256                    = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
    code_signing_config_arn        = null
    description                    = null
    filename                       = "./.build/chat_lambda.zip"
    function_name                  = "simplechat-chat"
    handler                        = "index.lambda_handler"
    id                             = "simplechat-chat"
    image_uri                      = null
    invoke_arn                     = "arn:aws:apigateway:us-east-1:lambda:path/2015-03-31/functions/arn:aws:lambda:us-east-1:<ACCOUNT_ID>:function:simplechat-chat/invocations"
    kms_key_arn                    = null
    last_modified                  = "2026-12-04T00:58:15.416+0000"
    memory_size                    = 128
    package_type                   = "Zip"
    publish                        = false
    qualified_arn                  = "arn:aws:lambda:us-east-1:<ACCOUNT_ID>:function:simplechat-chat:$LATEST"
    qualified_invoke_arn           = "arn:aws:apigateway:us-east-1:lambda:path/2015-03-31/functions/arn:aws:lambda:us-east-1:<ACCOUNT_ID>:function:simplechat-chat:$LATEST/invocations"
    region                         = "us-east-1"
    reserved_concurrent_executions = -1
    response_streaming_invoke_arn  = "arn:aws:apigateway:us-east-1:lambda:path/2021-11-15/functions/arn:aws:lambda:us-east-1:<ACCOUNT_ID>:function:simplechat-chat/response-streaming-invocations"
    role                           = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-chat-lambda-role"
    runtime                        = "python3.14"
    signing_job_arn                = null
    signing_profile_version_arn    = null
    skip_destroy                   = false
    source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
    source_code_size               = 4171
    source_kms_key_arn             = null
    tags_all                       = {
        "Environment" = "Dev"
        "ManagedBy"   = "Terraform"
        "Project"     = "simplechat"
    }
    timeout                        = 30
    version                        = "$LATEST"

    environment {
        variables = {
            "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
            "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
        }
    }

    ephemeral_storage {
        size = 512
    }

    logging_config {
        application_log_level = null
        log_format            = "Text"
        log_group             = "/aws/lambda/simplechat-chat"
        system_log_level      = null
    }

    tracing_config {
        mode = "PassThrough"
    }
}
```

- STEP 4 の apply の最後の行：`Apply complete! Resources: 0 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`E1W04D2YR5F7AS`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-04T01:08:50.486000+00:00 2026/12/04/[$LATEST]e7010580ce7e468189ecda752b4d31c3 Using model: us.amazon.nova-lite-v1:0
2026-12-04T01:08:51.754000+00:00 2026/12/04/[$LATEST]e7010580ce7e468189ecda752b4d31c3 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はいかがお過ごしですか？何かお手伝いできることはありますか？例えば、質問の答えを探したり、特定のトピックについて情報を得たりすることはできますよ。お気軽にお尋ねください！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 3, "outputTokens": 54, "totalTokens": 57, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-04T01:08:51.763000+00:00 2026/12/04/[$LATEST]e7010580ce7e468189ecda752b4d31c3 REPORT RequestId: 647067a9-1ca1-4090-9b35-00e18a69bb90    Duration: 3126.28 ms    Billed Duration: 3492 ms   Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 365.38 ms
2026-12-04T01:10:35.024000+00:00 2026/12/04/[$LATEST]e7010580ce7e468189ecda752b4d31c3 Using model: us.amazon.nova-lite-v1:0
2026-12-04T01:10:37.253000+00:00 2026/12/04/[$LATEST]e7010580ce7e468189ecda752b4d31c3 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！LLMとは「Large Language Model（大規模言語モデル）」のことです。これは、自然言語処理の分野で使われる人工知能モデルの一種で、膨大な量のテキストデータから学習して、人間の言語を理解し、生成することができます。具体的には、チャットボット、翻訳ツール、テキスト生成ツールなどの開発に使われています。\n\nLLMは、様々な言語モデルに応用されており、オープンソースのモデルも多数公開されています。ただし、モデルの性能や用途によって、利用環境やライセンスに注意が必要となる場合もあります。\n\n何か具体的な質問や話題があれば、ぜひ教えてくださいね！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 63, "outputTokens": 160, "totalTokens": 223, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-04T01:10:37.265000+00:00 2026/12/04/[$LATEST]e7010580ce7e468189ecda752b4d31c3 REPORT RequestId: 9d88265a-5a86-4b68-a186-42b3ddf9a0c5    Duration: 2253.26 ms    Billed Duration: 2254 ms   Memory Size: 128 MB     Max Memory Used: 90 MB
2026-12-04T01:10:53.686000+00:00 2026/12/04/[$LATEST]e7010580ce7e468189ecda752b4d31c3 Using model: us.amazon.nova-lite-v1:0
2026-12-04T01:10:54.879000+00:00 2026/12/04/[$LATEST]e7010580ce7e468189ecda752b4d31c3 Bedrock response: {"output": {"message": {"content": [{"text": "申し訳ありませんが、リアルタイムの情報にアクセスすることはできません。最新のニュースについては、以下のような方法で確認することをお勧めします：\n\n1.  ニュースサイト：主要なニュースサイト（例：BBC、CNN、Reutersなど）やテクノロジーに特化したサイト（例：TechCrunch、The Vergeなど）で最新のニュースをチェックできます。\n2.  ソーシャルメディア：TwitterやRedditなどのプラットフォームで、LLMに関連する最新のトピックや議論をフォローできます。\n3.  学術誌や研究機関：最新の研究や進展については、学術誌や研究機関のウェブサイトをチェックすることをおすすめします。\n\n最新のニュースや動向については、上記の方法で調べることをお勧めします。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 237, "outputTokens": 169, "totalTokens": 406, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-04T01:10:54.881000+00:00 2026/12/04/[$LATEST]e7010580ce7e468189ecda752b4d31c3 REPORT RequestId: d5d7a31e-a964-4bd7-9d1f-5eef312d2fc5    Duration: 1194.64 ms    Billed Duration: 1195 ms   Memory Size: 128 MB     Max Memory Used: 90 MB
```

- 気づき・疑問：
  - 一度 apply したあとに plan をやり直すと `No changes.` になり、`will be created` のブロックは出なかった。state が S3 に残っているので、Codespace 側の状態に関係なく、実物との差分だけが表示されることが分かった。
  - 入力トークン数が 3 → 63 → 237 と、会話を続けるごとに増えていた。それまでの会話履歴が毎回入力に含まれるためで、月額試算では 1 回あたりの平均トークン数をどう仮定するかで金額が大きく変わりそう。
  - 1 回目の呼び出しだけ `Init Duration: 365.38 ms` が付き、Duration も約 3.1 秒と長かった（2 回目以降は 1.2〜2.3 秒）。コールドスタートの影響が見えた。
  - ログインせずに API を呼ぶと `401`（`UnauthorizedException`）が返った。API Gateway が Cognito のトークンを確認して拒否しており、Lambda は呼ばれないのでログにも出なかった。
  


## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：Terraform でチャットアプリを初回デプロイし、質問を送って Bedrock の応答を確認した。CloudWatch Logs で使用モデル、トークン数、実行時間を確認し、認証なしでチャット API に POST した場合の応答も調べた。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

  **動作**

  Terraform の初回 apply は完了し、36 リソースが作成された。リージョンは us-east-1。CloudWatch Logs で Lambda が Amazon Bedrock を呼び出し、3 回とも回答を生成したことを確認した。モデル ID は `us.amazon.nova-lite-v1:0`。

  | Bedrock の応答時刻（2026-12-04 JST） | 入力トークン | 出力トークン | 合計 | Lambda 実行時間（REPORT の Duration） |
  |---|---:|---:|---:|---:|
  | 10:08:51.754 | 3 | 54 | 57 | 3,126.28 ms |
  | 10:10:37.253 | 63 | 160 | 223 | 2,253.26 ms |
  | 10:10:54.879 | 237 | 169 | 406 | 1,194.64 ms |

  1 回目のログには初期化時間 365.38 ms が別途記録されている。会話が進むにつれて入力トークン数が増えた。

  **公開範囲**

  - 画面 URL は https://djrc0iwaeyhuj.cloudfront.net 。CloudFront がログイン前の画面を配信する構成。
  - チャット API は https://pvjkj9idx8.execute-api.us-east-1.amazonaws.com/prod/chat 。POST は Cognito の認証が必要。認証ヘッダーなしで POST を送ると HTTP 401 Unauthorized が返り、未ログインではチャット API で回答を生成できないことを確認した。
  - Cognito は管理者によるユーザー作成のみを許可する設定（`allow_admin_create_user_only = true`）。利用者は自分でサインアップできず、管理者が作成したアカウントでログインする。

  **構成**

  添付の Terraform plan・apply ログに記載されたリソースから整理した。

  | 役割 | Terraform リソース／サービス |
  |---|---|
  | ブラウザー向け画面配信 | `aws_cloudfront_distribution.website` |
  | 画面ファイルの保管 | `aws_s3_bucket.website`、`aws_s3_object.index_html`、`aws_s3_object.frontend`、`aws_s3_object.config_js` |
  | CloudFront から S3 へのアクセス | `aws_cloudfront_origin_access_control.website`、`aws_s3_bucket_policy.website` |
  | ユーザー管理・ログイン | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed` |
  | チャット API と認証 | `aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_integration.chat_post` |
  | チャット処理 | `aws_lambda_function.chat` |
  | 回答生成 | Amazon Bedrock の Amazon Nova Lite。Lambda が IAM ポリシー `aws_iam_role_policy.chat_lambda_bedrock` の権限で呼び出す |
  | 実行ログ | `aws_cloudwatch_log_group.chat_lambda` |

  **推論の月額試算**

  利用者 100 人 × 1 日 10 回 × 月 20 日で、月 20,000 回の質問を仮定した。成功した 3 回の実測平均は入力 101 トークン、出力約 127.67 トークン。Amazon Nova Lite のオンデマンド単価は入力 1,000 トークンあたり 0.00006 USD、出力 1,000 トークンあたり 0.00024 USDとして計算した。

  - 入力分は 20,000 × (303 ÷ 3) ÷ 1,000 × 0.00006 = 0.1212 USD
  - 出力分は 20,000 × (383 ÷ 3) ÷ 1,000 × 0.00024 = 0.6128 USD
  - 推論の合計は **月 0.734 USD（約 0.73 USD）**

  無料利用枠控除前の Bedrock 推論費用。Lambda、API Gateway、CloudFront、S3、CloudWatch Logs の料金は別途発生する。3 回の短いやり取りを使った概算のため、会話が長くなると履歴の分だけ入力費用が増える。

  単価の出典は [Amazon Bedrock 料金ページ](https://aws.amazon.com/bedrock/pricing/) と [AWS 公式の Nova モデル単価表](https://aws.amazon.com/blogs/machine-learning/effective-cost-optimization-strategies-for-amazon-bedrock/)。

- AI ツールを使った箇所と、自分で確かめた範囲： ChatGPTを使って、Terraformの実行ログの整理、AWSリソースとアプリ内の役割の対応付け、推論費用の試算、stateロック発生時の対処手順の確認を行った。デプロイと片付けのコマンドは自分で実行し、画面での回答、CloudWatch Logsのトークン数と実行時間、認証なしのAPIリクエストがHTTP 401になること、アプリのリソースとstate用バケットが削除されたことを確認した。
- 気づき・疑問： 3回のやり取りで、入力トークン数は3、63、237と増えた。会話履歴が入力に含まれるため、同じ質問回数でも、短いやり取りが多い場合と長い会話が続く場合では、推論費用が変わると分かった。実際の利用を想定して会話の長さごとに測定すると、今回の月額試算がどの程度変わるか気になった。

## 片付け
- 片付けの状況：済
- 削除計画：`terraform plan -destroy` で `Plan: 0 to add, 0 to change, 36 to destroy.` を確認した。
- 実行経過：確認入力の段階で中断した後、再実行して削除を完了した。CloudFront の削除には 3 分 17 秒かかった。
- `terraform destroy` の最後の行：`Destroy complete! Resources: 36 destroyed.`
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行）：`バケット simplechat-tfstate-[ACCOUNT_ID]-us-east-1 を削除しました。`
