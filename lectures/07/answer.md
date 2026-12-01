# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```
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

- STEP 4 の apply の最後の行：
Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E1ACY9A2UHXNVV
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```2026-12-01T11:55:10.885000+00:00 2026/12/01/[$LATEST]fc648d44ccaf4012872a351f67b585d9 Using model: us.amazon.nova-lite-v1:0
2026-12-01T11:55:12.666000+00:00 2026/12/01/[$LATEST]fc648d44ccaf4012872a351f67b585d9 Bedrock response: {"output": {"message": {"content": [{"text": "私は様々なトピックに関する質問に答えることができます。例えば：\n\n1. **一般知識**：歴史、科学、地理、文化などに関する質問。\n2. **技術**：プログラミング、機械工学、電気工学、コンピューターサイエンスなど。\n3. **教育**：数学、物理学、化学、生物学など。\n4. **生活**：料理、健康、フィットネス、旅行など。\n5. **趣味**：ゲーム、スポーツ、音楽、映画など。\n6. **言語**：翻訳、文法、語彙など。\n\n具体的な質問があれば、お気軽にお尋ねください！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 9, "outputTokens": 149, "totalTokens": 158, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-01T11:55:12.686000+00:00 2026/12/01/[$LATEST]fc648d44ccaf4012872a351f67b585d9 REPORT RequestId: 4ab3e45b-b4b1-4110-b40d-7d92b8734733  Duration: 3732.18 ms    Billed Duration: 4121 ms      Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 388.77 ms

```

- 気づき・疑問：
講義で概要を習った認証部分の組み立てや、ユーザIDやコマンドを隠すための仕組みなどを実装していき、講師が言っていたbackendにadminがあると様々な脅威があることや、認証システム（Cognito）の動作や仕組みなどを概ね理解することができた。他方、頑張ってコマンドで出力された内容を読み取ろうとしたものの、途中から何の作業を実施しているのか追うことができなかった。講師のおっしゃっていた人がきちんと確認（もしくは自動化）のためにも、そもそもの仕組みを理解しておく重要性を感じた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：実装 
- やったこと：公開URLで動作を確かめる
- 基礎の記録（動作・公開範囲・構成・月額試算）：
動作：不正なログイン可能か、別のブラウザでurlをダイレクトに叩いても認証画面となり、他の無効なものなどは問題なかった。
公開範囲：awsのアカウントや、この認証された人のアドレスなど非公開部分について否定する回答をしており、公開範囲は適切
構成：時刻とリクエストIDに基づき、設定された構成となっていた。
月額試算：
参考：AWSのLambdaの料金: 128 MB のメモリで
$0.000016667/sec
$0.000000208333/request
試算仮定：週３時間程度
1 週間に 10,800 秒の実行時間があるとすると、1 ヶ月（約4週間）の計算は10,800 秒/週 × 4 週/月 = 43,200 秒/月
43,200 秒 × $0.000016667/秒 = $0.72
トークンの処理が毎秒 1 トークンで、1 トークンあたりの処理にかかる時間は 0.01 秒とすると
4,320,000 トークン × $0.000000208333/トークン = $0.90

月額試算（１個人の場合で簡単な質疑のみ）：$0.72 + $0.90 = $1.62
- AI ツールを使った箇所と、自分で確かめた範囲：
　説明通り続けたため、AIツールはなし、自分で確かめた範囲は、チャット自身にadminを聞いたり、チャットボットが知らないAIEの話の回答についての揺れを確認。また、英語での質問と日本語でtoken数の増減を確認した。

- 気づき・疑問：
作成したチャットボットが途中で回答が途切れる上に冗長な回答だったため、実装まで実施してこの変化があるのか確認してみる。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：上記の基礎で、回答が冗長であったり、途切れてしまうことが多々あり、応答指示を実施できないか検討
index/lambdaへ以下を加えて実装
# モデルID
MODEL_ID = os.environ.get("MODEL_ID", "us.amazon.nova-lite-v1:0")
SYSTEM_PROMPT = (
    "質問の言語に合わせて回答してください。最初に結論を述べ、要点に絞って簡潔にまとめてください。"
    "通常は数文以内とし、詳しい説明や箇条書きは求められた場合、または理解に必要な場合だけ加えてください。"
    "重要な注意点は省略しないでください。"
) 

- plan の差分（最後の行と、変わるリソース）：
Plan: 0 to add, 1 to change, 0 to destroy.
 # aws_lambda_function.chat will be updated in-place
  ~ resource "aws_lambda_function" "chat" {
        id                             = "simplechat-chat"
      ~ last_modified                  = "2026-12-01T11:43:27.020+0000" -> (known after apply)
- 変更の前後の結果（同じ質問での違い）：
表示に数十行かかっていた内容が３行程度に圧縮され"inputTokens": 81, "outputTokens": 98, "totalTokens": 179と同じ質問でも１／１０程度となった。
- 戻し方と、戻した結果：
戻す前で一度コミットし、PRしておき、元に戻し回答が概ねもとに戻った。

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
