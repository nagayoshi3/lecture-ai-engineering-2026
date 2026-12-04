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

- どこまで進んだか：基礎 / 実装 / 発展1 / 発展2
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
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
