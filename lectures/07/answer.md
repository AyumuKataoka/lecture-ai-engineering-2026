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
- STEP 4 の `cloudfront_distribution_id`：`E2H2TLKIMVZWIL`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401

- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-11-30T11:25:50.323000+00:00 2026/11/30/[$LATEST]fabf3aede16e4f6cbe00c9a7cdfc3481 Using model: us.amazon.nova-lite-v1:0
2026-11-30T11:25:53.743000+00:00 2026/11/30/[$LATEST]fabf3aede16e4f6cbe00c9a7cdfc3481 Bedrock response: {"output": {"message": {"content": [{"text": "AIに相談するには、以下のようなステップを踏むことができます：\n\n1. **明確な質問を準備する**:\n   - 具体的な質問を用意しておく。例えば、「Pythonでデータ分析を行うにはどうすればいいですか？」のような具体的な質問。\n\n2. **適切なプラットフォームを選ぶ**:\n   - **チャットボット**: 多くのウェブサイトやアプリにはAIチャットボットが搭載されています。例えば、SlackのSlackbotやGoogle Assistantなど。\n   - **フォーラムやコミュニティ**: Redditの特定のトピックに特化したサブレディット、Stack Overflowなど。\n   - **AI開発プラットフォーム**: Microsoft Azure、Google Cloud、Amazon Web Servicesなどのクラウドサービスが提供するAIツール。\n\n3. **質問を入力する**:\n   - プラットフォームに質問を入力し、AIが理解できるように明確に表現する。\n\n4. **応答を理解する**:\n   - 提供された回答をよく読み、十分に理解する。必要であれば、フォローアップの質問をする。\n\n5. **フィードバックを提供する**（必要に応じて）:\n   - 多くのAIシステムでは、ユーザーのフィードバックを元に改善が行われる。役に立った場合は、評価やフィードバック機能を利用すると良い。\n\n### 具体的な例\n\n**質問**: 「Pythonで機械学習を行うにはどうすればいいですか？」\n\n**プラットフォーム**: Stack Overflow\n\n1. Stack Overflowにアクセスする。\n2. 検索バーに「Pythonで機械学習を行うにはどうすればいいですか？」と入力する。\n3. 関連する質問や回答を探す。\n4. 役に立つ回答を見つけたら、その内容を理解し、実践してみる。\n\n**プラットフォーム**: AIチャットボット（例: Google Assistant）\n\n1. Google Assistantを起動する。\n2. 「Pythonで機械学習を行うにはどうすればいいですか？」と尋ねる。\n3. 提供された回答を読み、役立つ情報を抽出する。\n\n### オンラインツール\n\n1. **GitHub**: 機械学習やデータ分析に関するオープンソースプロジェクトを探す。\n2. **Kaggle**: データサイエンスのコンペティションや学習ノートが豊"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 4, "outputTokens": 512, "totalTokens": 516, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-11-30T11:25:53.764000+00:00 2026/11/30/[$LATEST]fabf3aede16e4f6cbe00c9a7cdfc3481 REPORT RequestId: 30769bb5-7955-4a80-b83b-f61650d3eb0b    Duration: 5233.55 ms      Billed Duration: 5569 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 335.18 ms
2026-11-30T11:26:01.020000+00:00 2026/11/30/[$LATEST]fabf3aede16e4f6cbe00c9a7cdfc3481 Using model: us.amazon.nova-lite-v1:0
2026-11-30T11:26:03.380000+00:00 2026/11/30/[$LATEST]fabf3aede16e4f6cbe00c9a7cdfc3481 Bedrock response: {"output": {"message": {"content": [{"text": "相談する内容や目的によって、最適なAIツールやプラットフォームは異なります。以下にいくつかの一般的な用途と推奨されるツールを示します：\n\n### プログラミングやコーディングの質問\n\n**ツール**:\n- **Stack Overflow**: プログラミング関連の質問に回答を提供するコミュニティ。\n- **GitHub**: コードの共有やコラボレーション、プロジェクトの探索に役立つ。\n\n**質問例**:\n- 「PythonでAPIをリクエストするにはどうすればいいですか？」\n\n### 機械学習やデータ分析\n\n**ツール**:\n- **Kaggle**: データサイエンスコンペティション、学習ノート、データセットが豊富。\n- **Google Colab**: 無料のJupyterノートブック環境で機械学習モデルの開発や実行が行える。\n\n**質問例**:\n- 「機械学習モデルを評価するための指標にはどのようなものがありますか？」\n\n### 自然言語処理\n\n**ツール**:\n- **Hugging Face**: 自然言語処理モデルの共有や使用が行える。\n- **Google Cloud Natural Language API**: テキスト分析のためのクラウドサービス。\n\n**質問例**:\n- 「テキスト分類に適した機械学習モデルを教えてください。」\n\n### 一般的な質問や知識\n\n**ツール**:\n- **Google Assistant**: 日常的な質問や知識のクエリに回答。\n- **Bing AI**: さまざまな質問に対する詳細な回答を提供。\n\n**質問例**:\n- 「人工知能の基礎知識を教えてください。」\n\n### 特定の分野の質問\n\n**ツール**:\n- **Redditの特定のサブレディット**: 特定の分野に特化した知識や経験を共有するコミュニティ。\n- **専門家フォーラム**: 特定の分野の専門家が集まるフォーラム。\n\n**質問例**:\n- 「機械学習の研究論文を読むコツを教えてください。」\n\n### 総合的なツール\n\n**ツール**:\n- **Wolfram Alpha**: 計算や知識のクエリに回答。\n- **DuckDuckGo**: 匿名性を保ちながら検索し、AIベースの回答を得られる。\n\n### まとめ\n\n- **プログラミング"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 526, "outputTokens": 512, "totalTokens": 1038, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-11-30T11:26:03.383000+00:00 2026/11/30/[$LATEST]fabf3aede16e4f6cbe00c9a7cdfc3481 REPORT RequestId: 1b36119b-a727-46e4-b048-2f4fa52f66f6    Duration: 2363.30 ms      Billed Duration: 2364 ms        Memory Size: 128 MB     Max Memory Used: 90 MB
```

- 気づき・疑問：




## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：実装
- やったこと：演習の STEP 5 まで終えたあと、実装として、モデル（`model_id`）と生成量（`maxTokens`）を 1 か所ずつ変え、plan で差分を読んでから再デプロイした。同じ質問を新しい会話で送り、4 パターン（lite / micro × 512 / 2048）の回答・トークン数・実行時間を Lambda のログで比べ、最後に元に戻した（詳しくは下の「実装 の記録」）
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI ツール（Claude Code）を使った箇所：Terraform の版のエラーの原因の調査と入れ替え（1.5.7 → 1.17.2）、別アカウント（会社の AWS）に作っていた state バケットの作り直しと、個人アカウントのプロファイルをこのディレクトリだけで使う設定、plan の作成と差分の読み取り、apply、Lambda のログの取得と 4 パターンの比較、`answer.md` への記録
  - 自分で行った・確かめた範囲：画面からのログインと質問の送信、変更する値（`maxTokens` を 2048 にすること）と比べるパターン・質問文の決定、各 plan の差分を見て apply を承認したこと、比較の結果の確認
- 気づき・疑問：
  - `maxTokens` が 512 のままだと、モデルを変えても回答が途中で切れ、モデルの違いを公平に比べられなかった。生成量の上限は、モデルを比べる前に見直す前提の設定だと分かった
  - `maxTokens` は大きければよいわけではなく、生成の速さ（約 130 トークン/秒）から、API Gateway（29 秒）と Lambda（30 秒）の上限に収まる値を逆算する必要がある
  - 安く速い micro は文字数の指示に従ったが、確かでない固有名詞が混ざった。料金・速さと内容の確かさの交換関係があり、用途ごとに選ぶ必要がある
  - 疑問：1 回ずつの比較なので、速さや指示への従い方の差がどれくらい安定しているかは分からない

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
  - 変更1（モデル）：`terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` → `us.amazon.nova-micro-v1:0`。より安く速いモデルで、回答の質・速さがどう変わるかを見るため
  - 変更2（生成量）：`simplechat/lambda/index.py` の `maxTokens` を 512 → 2048。変更1 の比較で、どちらのモデルも 512 トークンで回答が途中で切れていた（`stopReason: max_tokens`）ため。10000 も考えたが、512 トークンで約 4 秒かかっており、10000 だと API Gateway（29 秒）と Lambda（30 秒）の上限を超えるので 2048 にした
  - 4 パターンで比べた：P11（lite・512、初期状態）、P12（micro・512）、P21（lite・2048）、P22（micro・2048）
- plan の差分（最後の行と、変わるリソース）：いずれも `Plan: 0 to add, 1 to change, 0 to destroy.`、変わるのは `aws_lambda_function.chat` だけ（update in-place）
  - 変更1：`~ "MODEL_ID" = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"`
  - 変更2：`~ source_code_hash = "brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0=" -> "w2AkTsqwiewZt08EaTZOIcLG+LSwYN9ARKYCr7949rE="`
- 変更の前後の結果（同じ質問での違い）：毎回、新しい会話で送った。P1x と P2x は質問が違う（P2x は「2000文字以内で」を加えた）

  - P1x の質問：「AIの世界では、古典的なMLからLLMなどの生成AIに発展してきた歴史があります。ただ、古典的MLから生成AIには大きな飛躍があると感じています。その理由と実際の飛躍ポイントを教えてください。」
  - P2x の質問：P1x の「実際の飛躍ポイントを」のあとに「2000文字以内で、」を加えたもの

  | | モデル | maxTokens | 時刻（UTC） | 入力 / 出力トークン | stopReason | 実行時間 | 回答の文字数 |
  |---|---|---|---|---|---|---|---|
  | P11 | nova-lite | 512 | 11:37:13 | 54 / 512 | max_tokens（途中で切れた） | 4470 ms | 818 |
  | P12 | nova-micro | 512 | 11:38:43 | 54 / 512 | max_tokens（途中で切れた） | 3970 ms | 923 |
  | P21 | nova-lite | 2048 | 11:47:28 | 62 / 1597 | end_turn（書き終わった） | 11069 ms | 2566 |
  | P22 | nova-micro | 2048 | 11:49:40 | 62 / 1169 | end_turn（書き終わった） | 6828 ms | 2009 |

  - 512 では、モデルによらず回答が途中で切れた。P11 は観点ごとに古典的ML と LLM を対比する形、P12 は GPU・TPU・Attention など具体的な用語が多く、「飛躍ポイント」の節に入ったところで切れた
  - 2048 にすると、どちらのモデルも最後まで書き終わった。遅い lite でも 11 秒で、上限（29 秒）に余裕がある
  - micro は lite より出力が約 3 割少なく、時間は約 4 割短い。「2000文字以内」の指示は micro がほぼ守り（空白を除き 1882 字）、lite は守らなかった（2566 字）
  - 一方で micro の回答には、確かでない名前（「Deep Learning Research Group（DTR）」）や、「事前学習」を「前提訓練」とする不自然な用語が混ざった。lite は具体例（翻訳・会話・生成）まであるが、同じ項目（転移学習の有効性など）が 2 つの節に重なっていた
  - 速さ・料金・指示への従い方は micro、内容の確かさは lite がよい。どれも 1 回ずつの結果
- 戻し方と、戻した結果：`git restore simplechat/lambda/index.py` で `maxTokens` を 512 に、`terraform.tfvars` の `model_id` を手で `us.amazon.nova-lite-v1:0` に戻し、plan（`~ "MODEL_ID" = "us.amazon.nova-micro-v1:0" -> "us.amazon.nova-lite-v1:0"` と `source_code_hash` が元の `brxEaw…` に戻る差分だけ）を確かめてから apply した
  - `Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`
  - そのあとの `terraform plan -detailed-exitcode` は差分なし（終了コード 0）。Lambda の `MODEL_ID` は `us.amazon.nova-lite-v1:0`

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済（2026-11-30）
- `terraform destroy` の最後の行：`Apply complete! Resources: 0 added, 0 changed, 36 destroyed.`
  - `terraform plan -destroy` で 36 個の削除だけであることを確かめ、その計画を保存（`-out`）して `terraform apply` で適用したため、`Destroy complete!` ではなくこの表示になった。そのあとの `terraform state list` は 0 件
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
  - `delete-state-bucket.sh` は、state が空であることの確認（`state に管理中のリソースはありません。`）までは進んだが、中の版を消す `aws s3api` の `--query` で `Bad value for --query ... Parse error` になって止まった。macOS の標準の bash 3.2 で、`--query "{Objects: ..., Quiet: ...}"` の `{…,…}` が正しく扱われなかったためと考えられる
  - スクリプトと同じ処理（すべての版と削除マーカーを `delete-objects` で消してから `delete-bucket`）を手で実行し、`simplechat-tfstate-<ACCOUNT_ID>-us-east-1` を削除した。`head-bucket` は `404 Not Found`
- 残っていないことの確認：CLI で、S3（`simplechat` で始まるバケット）・CloudFront・Lambda・API Gateway・Cognito・CloudWatch Logs（`/aws/lambda/simplechat`）・IAM ロール・Secrets Manager が、どれも 0 件であることを確かめた
