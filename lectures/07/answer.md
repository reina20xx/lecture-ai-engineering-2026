# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
# aws_s3_object.index_html will be created
  + resource "aws_s3_object" "index_html" {
      + acl                    = (known after apply)
      + arn                    = (known after apply)
      + bucket                 = (known after apply)
      + bucket_key_enabled     = (known after apply)
      + cache_control          = "no-cache"
      + checksum_crc32         = (known after apply)
      + checksum_crc32c        = (known after apply)
      + checksum_crc64nvme     = (known after apply)
      + checksum_sha1          = (known after apply)
      + checksum_sha256        = (known after apply)
      + content                = <<-EOT
            <!DOCTYPE html>
            <html lang="ja">
              <head>
                <meta charset="utf-8" />
                <meta name="viewport" content="width=device-width, initial-scale=1" />
                <meta name="theme-color" content="#000000" />
                <meta
                  name="description"
                  content="Amazon Bedrock を使用したチャットボットアプリケーション"
                />
                <title>Bedrock チャットボット</title>
                <!-- デプロイ時に、Terraform がここに config.js（API の URL など）を読み込むタグを差し込む -->
                <script type="module" crossorigin src="/assets/index-Y9S7VBKr.js"></script>
                <link rel="stylesheet" crossorigin href="/assets/index-CcxwEGk7.css">
              <script src="/config.js"></script></head>
              <body>
                <noscript>このアプリを実行するには、JavaScriptを有効にする必要があります。</noscript>
                <div id="root"></div>
              </body>
            </html>
        EOT
      + content_type           = "text/html"
      + etag                   = (known after apply)
      + force_destroy          = false
      + id                     = (known after apply)
      + key                    = "index.html"
      + kms_key_id             = (known after apply)
      + region                 = "us-east-1"
      + server_side_encryption = (known after apply)
      + storage_class          = (known after apply)
      + tags_all               = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + version_id             = (known after apply)
    }
```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：EA09P8CUIGJ5E
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
Bedrock response: {"output": {"message": {"content": [{"text": "私はさまざまな方法であなたを支援することができます。以下はいくつかの例です：\n\n1. **情報提供**：一般的な知識や特定のトピックに関する情報を提供します。\n   \n2. **質問への回答**：科学、技術、歴史、文化など幅広い分野に関する質問に答えます。\n\n3. **ライティングのサポート**：エッセイ、レポート、ビジネスレターなど、さまざまなタイプの文書の作成を支援します。\n\n4. **言語翻訳**：英語と他の言語（日本語を含む）の間で文章を翻訳します。\n\n5. **プログラミングの質問**：プログラミング言語（Python、JavaScript、Javaなど）に関する質問に答え、コードの例を提供します。\n\n6. **数学の問題解決**：基本的な算術から微積分まで、数学の問題を解き、解説します。\n\n7. **生活のアドバイス**：学習方法、時間管理、健康的な生活習慣などについてのアドバイスを提供します。\n\n8. **クリエイティブなアイデア**：ストーリーのアイデア、詩、創作など、クリエイティブなプロジェクトを支援します。\n\n9. **技術的なサポート**：基本的なIT問題やソフトウェアの使用方法についてサポートします。\n\n10. **学習リソースの推奨**：特定のトピックについて学ぶための本、オンラインコース、ウェブサイトなどを推奨します。\n\n他にもさまざまなニーズに対応できるかもしれません。具体的な質問やリクエストがあれば、お気軽にお知らせください。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 6, "outputTokens": 336, "totalTokens": 342, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
```

- 気づき・疑問：一旦指示通りに進めたのでエラーなく進めることができた。実際に使えるレベルにする上で、どこまで知識として持っておかないといけないのか気になった。極論、ほとんど知識０でもできると思うが、その場合、今までと同じように、動くことが確認できればいいのか、他に気にしないといけないことがあるのか知りたい。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：発展2（2-1・2-2完了）
- やったこと：2-1のBlue/Green、カナリア、切り替え、切り戻しと、2-2のAIによる段階的なplan/apply・カナリア確認・切り戻しを実施
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
- AI ツールを使った箇所と、自分で確かめた範囲：Copilot で変更・差分、Terraform plan/apply、Lambdaの実行バージョンとログを確認。未認証APIがHTTP 401を返すことも確認。2-1では30回のカナリア呼び出しを集計し、切り替え後と切り戻し後のバージョンも確認
- 気づき・疑問：

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：`simplechat/lambda/index.py` の `temperature` を `0.7` から `0.2` に変更し、生成結果のばらつきを抑える設定を試す
- plan の差分（最後の行と、変わるリソース）：`Plan: 3 to add, 3 to change, 2 to destroy.` Lambda のバージョン発行と `live` エイリアス作成、API Gateway の接続先・デプロイ更新、Lambda 権限の置き換え
- 変更の前後の結果（同じ質問での違い）：未確認（同じ質問での比較は未実施）。apply 後の API は未認証で HTTP 401。Lambda の `live` エイリアスはバージョン 1 を指し、追加の振り分け設定はなし
- 戻し方と、戻した結果：`temperature` を `0.7` に戻し、`Plan: 0 to add, 2 to change, 0 to destroy.` を確認してapply。Lambda version 2を基準版として発行し、`live` を向けた

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

### 発展1 の記録

- 接続先と、使ったモデル：Gemini API `POST /v1beta/models/gemini-3.5-flash-lite:generateContent`、`gemini-3.5-flash-lite`
- API の仕様（認証・リクエストとレスポンスの形）：`x-goog-api-key` ヘッダーで認証。リクエストは `contents` の `role`（`user` / `model`）と `parts[].text`。回答は `candidates[0].content.parts[0].text`、終了理由は `finishReason`、トークン数は `usageMetadata`
- API キーの渡し方：Codespaces の `GEMINI_API_KEY` を AWS Secrets Manager の `simplechat/gemini-api-key` に保存。Lambda 実行ロールにはそのシークレットだけの `secretsmanager:GetSecretValue` を付与し、Lambda 起動後に読み込む。キーの値は Terraform state に渡さない
- 観測した失敗と、その原因・修正の根拠：最小リクエスト、Lambda ともに失敗なし。最小リクエストは HTTP 200、Lambda は `statusCode=200`・`success=true`。API エラーがなかったため修正なし
- 動作の結果（Lambda のログなど）：`Using model: gemini-3.5-flash-lite`。桃太郎の質問に回答し、`usageMetadata` は入力9・出力38・合計47トークン。Lambda の `REPORT` は実行時間 10,220.89 ms、初期化 349.52 ms、最大メモリ 91 MB
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：復元 plan は `Plan: 0 to add, 2 to change, 1 to destroy.`、apply は `0 added, 2 changed, 1 destroyed`。Gemini 用権限を削除し、`model_id` を Nova Lite に戻した。ログは `Using model: us.amazon.nova-lite-v1:0`、応答成功（既存設定 `maxTokens=16` により `stopReason=max_tokens`）

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：Green の実行エラーが 0 件、回答が空でなく質問に沿い `stopReason` が `max_tokens` ではない、コールドスタートを除いた Green の p95 実行時間が Blue の 2 倍以内、Green の回答を 3 件以上確認できること。30 回で Green が 3 件未満なら、追加で 30 回呼ぶ
- 2-1 Green の変更：`model_id` を `us.amazon.nova-micro-v1:0` にし、Blue を version 2、Green への重みを 10% に設定
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：エイリアス化 `Plan: 3 to add, 3 to change, 2 to destroy.`／基準版の復元 `Plan: 0 to add, 2 to change, 0 to destroy.`／カナリア `Plan: 0 to add, 2 to change, 0 to destroy.`／切り替え `Plan: 0 to add, 1 to change, 0 to destroy.`／切り戻し `Plan: 0 to add, 1 to change, 0 to destroy.`／CLIによる変更後の差分 `Plan: 0 to add, 1 to change, 0 to destroy.`
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：30 回の呼び出しで version 2 が 25 回、version 3 が 5 回。すべて `statusCode=200`、Lambda の `FunctionError` はなし。ログは version 2 が Nova Lite、version 3 が Nova Micro、両方 `stopReason=end_turn`。コールドスタートを除く p95 は Blue 約 760 ms、Green 約 464 ms（Green 4 件）。Green の回答 5 件は空でなく、Hello への応答として確認
- 2-1 切り替えたか、切り戻したか、その理由：基準をすべて満たしたためGreenのversion 3へ切り替え。その後、手順どおりBlueのversion 2へ切り戻した
- 2-1 切り戻しにかかった時間：plan開始からapply完了まで約28.4秒
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：AWS CLIで一時的にversion 3へ変更。planで `function_version = "3" -> "2"` を確認し、Terraform設定のversion 2へapplyしてそろえた
- 2-2 使った AI と、指示（貼り付け）：Copilot（VS Code）。指示：

  ```text
  simplechat の Lambda を live エイリアスで Blue/Green に切り替えてください。
  Green は index.py の maxTokens を 16 にする変更だけにし、Blue は version 2 のままにします。
  判断基準は、Lambdaエラー0件、Greenが3件以上、回答が空でなく途中で切れていないこと
  （stopReason が max_tokens ではない）、コールドスタートを除くGreenのp95がBlueの2倍以内です。
  30回でGreenが3件未満なら追加で30回呼んでください。
  ① Greenのterraform plan後、実行先・件数・変更リソース・削除や置き換えの有無を報告して停止。
  ② カナリア確認後、バージョン別の回数・エラー・応答時間・stopReason・回答品質を報告し、
     基準に照らして切り替えか切り戻しかを提案して停止。
  ③ 切り替え（または切り戻し）のplanを報告して停止し、承認後にapplyして確認。
  applyには承認されたplanファイルだけを渡し、-auto-approve、terraform state、
  force-unlock、destroy、AWS設定の直接変更は使わないでください。
  アカウントID・メールアドレス・トークンは報告せず、不明点があれば停止してください。
  ```
- 2-2 ① デプロイの報告と、自分の判断：planは `Plan: 0 to add, 2 to change, 0 to destroy.` Lambdaとliveエイリアスのみで、削除・置き換えなし。確認後に承認し、applyは `0 added, 2 changed, 0 destroyed`
- 2-2 ② カナリアの状況の報告と、自分の判断：30回中 version 2 が25回、Green version 4 が5回。全件 `statusCode=200`、Lambda `FunctionError` なし。ログはBlueが `end_turn` 25回、Greenが `max_tokens` 5回。Greenの回答は5件とも途中で切れていた。コールドスタートを除くp95はBlue約1,039 ms、Green約438 msで時間基準は通過したが、回答品質基準に失敗。AIは切り戻しを提案。最終判断は確認中
- 2-2 ③ 切り替えの報告と、自分の判断：Greenの回答品質が基準未達のため、version 2へ戻すplan（`Plan: 0 to add, 1 to change, 0 to destroy.`）を提示。承認後にapply（`0 added, 1 changed, 0 destroyed`）。10回の確認ですべてversion 2・`statusCode=200`、liveの追加振り分けなし、最後のplanは `No changes.`。Green version 4は発行済みだがliveには流していない
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：ルール違反なし。2-1は基準を通過したので切り替えた後、演習手順としてBlueへ戻した。2-2はAIが品質未達を検知して切り戻しを提案し、人の承認を得てからapplyした

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済
- `terraform destroy` の最後の行：Apply complete! Resources: 0 added, 0 changed, 37 destroyed.（保存した destroy plan を apply）
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。
- 発展1で作成した Secrets Manager のシークレットも削除済み
