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
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`E38FZROD6UJRV8`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-07T06:56:28.231000+00:00 2026/12/07/[$LATEST]7bf90bb9d4524beea5476d06c5a92e37 Bedrock response: {"output": {"message": {"content": [{"text": "機械学習と深層学習は、人工知能の分野における重要な技術ですが、その違いを以下に説明します：\n\n### 機械学習\n- **定義**: 機械学習は、コンピューターシステムがデータから学習し、パターンを認識して予測や意思決定を行う能力を獲得する技術です。\n- **種類**: 機械学習には、監督学習（分類や回帰タスク）、非監督学習（クラスタリング）、強化学習（エージェントが環境と相互作用して最適な行動を学ぶ）などがあります。\n- **モデル**: 機械学習のモデルには、線形回帰、ロジスティック回帰、決定木、サポートベクターマシン（SVM）、ナイーブベイズ分類器などがあります。\n- **複雑さ**: 機械学習モデルは比較的単純で、特定のタスクに特化したモデルが構築されます。\n\n### 深層学習\n- **定義**: 深層学習は、機械学習の一種で、人工ニューラルネットワーク（特に深層ニューラルネットワーク）を使用して、複雑なパターンや特徴を自動的に学習する技術です。\n- **種類**: 深層学習は主に監督学習と非監督学習で使用されますが、強化学習との組み合わせでも活用されています。\n- **モデル**: 深層学習のモデルには、多層パーセプトロン（MLP）、畳み込みニューラルネットワーク（CNN）、再帰ニューラルネットワーク（RNN）、生成対立ネットワーク（GAN）などがあります。\n- **複雑さ**: 深層学習モデルは非常に複雑で、多層のニューラルネットワークを使用し、大規模なデータセットで学習することで高性能なモデルを構築します。\n\n### 主な違い\n- **モデルの構造**: 機械学習では比較的単純なモデルを使用し、深層学習では深い層を持つニューラルネットワークを使用します。\n- **データの量**: 深層学習は多くの場合、大規模なデータセットを必要とし、機械学習は比較的少ないデータでも機能することがあります。\n- **特徴エンジニアリング**: 機械学習では手"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 16, "outputTokens": 512, "totalTokens": 528, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T06:56:28.251000+00:00 2026/12/07/[$LATEST]7bf90bb9d4524beea5476d06c5a92e37 REPORT RequestId: cb25ef3c-68ab-4ea4-8c1f-d86477a7079b    Duration: 6391.49 ms    Billed Duration: 6749 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 357.28 ms
```

- 気づき・疑問：

Terraformを用いることで、複数のAWSサービスをまとめて構築できることを確認した。また、ログインしていない状態でAPIを呼び出すと401エラーが返り、認証によってアクセスが制限されていることを確認できた。CloudWatch Logsから、トークン数や実行時間、メモリ使用量などを確認できることも分かった。一方で、出力が512トークンの上限に達し、回答が途中で切れたため、生成設定の調整も重要であると感じた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：発展1
- やったこと：

Terraformを使用してAWS上にチャットアプリをデプロイし、認証、回答生成、ログの確認を行った。また、実際の入出力トークン数を基に、月額推論費用を試算した。

- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

### 動作

2026年12月7日15時56分頃（日本時間）に、チャットアプリから「機械学習と深層学習の違いを教えてください。」と質問し、回答が生成されることを確認した。

| 項目 | 結果 |
|---|---|
| 使用モデル（設定値） | us.amazon.nova-lite-v1:0 |
| 入力トークン数 | 16 |
| 出力トークン数 | 512 |
| 合計トークン数 | 528 |
| Lambda実行時間 | 6391.49 ms |
| 課金対象実行時間 | 6749 ms |
| コールドスタート時間 | 357.28 ms |
| 設定メモリ | 128 MB |
| 最大メモリ使用量 | 90 MB |
| 回答終了理由 | max_tokens |
| 未認証APIアクセス | HTTP/2 401 |

回答の生成には成功したが、出力トークン数が上限の512に達したため、回答の最後が途中で切れた。

### 公開範囲

Web画面はURLからアクセスできるが、チャット機能を利用できるのは、terraform.tfvarsのallowed_emailsに登録されたメールアドレスで認証された利用者に限られる。

一般利用者が自由にサインアップすることはできない。また、ログインせずにAPIを直接呼び出したところ、HTTP/2 401が返されたため、認証されていない利用者からのアクセスが拒否されることを確認した。

### 構成

講座の配布教材に基づくアプリケーションの構成は、以下のとおりである。

| AWSサービス | 役割 |
|---|---|
| Amazon CloudFront | Web画面の配信 |
| Amazon S3 | Web画面のファイル保存 |
| Amazon Cognito | 利用者の認証 |
| Amazon API Gateway | APIの提供と認証の確認 |
| AWS Lambda | アプリケーションの処理 |
| Amazon Bedrock | LLMによる回答の生成 |
| Amazon CloudWatch Logs | 実行ログの記録・確認 |
| state用Amazon S3 | Terraformのstateの保存 |

Terraformのplanでは36個のリソースの作成が予定され、applyによって36個のリソースが作成されたことを確認した。

### 月額試算

以下の条件を仮定して、Amazon Nova Liteの月額推論費用を試算した。

| 項目 | 数値 |
|---|---:|
| 利用者数 | 100人 |
| 1人あたりの1日の質問数 | 10回 |
| 月間利用日数 | 20日 |
| 月間質問数 | 20,000回 |
| 1回あたりの入力トークン数 | 16 |
| 1回あたりの出力トークン数 | 512 |
| 月間入力トークン数 | 320,000 |
| 月間出力トークン数 | 10,240,000 |
| 入力参考単価（100万トークンあたり） | 0.06ドル |
| 出力参考単価（100万トークンあたり） | 0.24ドル |

月間質問数：

100 × 10 × 20 ＝ 20,000回

入力トークンの月額費用：

20,000 × 16 × 0.06 ÷ 1,000,000 ＝ 0.0192ドル

出力トークンの月額費用：

20,000 × 512 × 0.24 ÷ 1,000,000 ＝ 2.4576ドル

合計月額推論費用：

0.0192 ＋ 2.4576 ＝ **2.4768ドル/月**

以上より、今回の実測トークン数と参考単価を使用した場合、月額推論費用は約2.48ドルとなる。

なお、参考単価はAWS公式ブログに掲載されたAmazon Nova Liteの米国東部（オハイオ）の料金を使用した。実際に適用される最新の料金については別途確認が必要である。

この金額は無料利用枠適用前の推論費用のみであり、Lambda、API Gateway、CloudFront、S3、Cognito、CloudWatch Logsなどの料金は含んでいない。

また、会話を続ける場合は過去の会話履歴も入力に含まれるため、入力トークン数と利用料金が増加する可能性がある。

参考資料：

- Amazon Bedrockの料金：https://aws.amazon.com/bedrock/pricing/
- AWS公式ブログ：https://aws.amazon.com/blogs/machine-learning/effective-cost-optimization-strategies-for-amazon-bedrock/

- AI ツールを使った箇所と、自分で確かめた範囲：

ChatGPTを利用して、演習の手順の整理、実行するコマンドの確認、実行結果の分析、月額推論費用の計算、answer.mdの文章化を行った。

AWSへのログイン、Terraformのplanとapplyの実行、チャットアプリの動作確認、質問の送信、未認証APIへのアクセス、Lambdaのログの取得は自分で行った。

- 気づき・疑問：

今回の試算では、入力トークンよりも出力トークンの費用の方が大きかった。生成する文章の長さや会話履歴によって実際の利用料金が変化するため、生成設定を調整する際には回答品質だけでなく、処理時間や費用も考慮する必要があると感じた。

### 実装 の記録

- 変更したところと理由：

`simplechat/terraform/terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` から `us.amazon.nova-micro-v1:0` に変更した。軽量なモデルに変更することで、回答内容や処理時間、トークン数、メモリ使用量にどのような違いが生じるかを確認するためである。

- plan の差分（最後の行と、変わるリソース）：

```
Plan: 0 to add, 1 to change, 0 to destroy.
```

`aws_lambda_function.chat` の環境変数 `MODEL_ID` が、以下のように更新されることを確認した。

```
# aws_lambda_function.chat will be updated in-place
~ resource "aws_lambda_function" "chat" {
      id = "simplechat-chat"

    ~ environment {
        ~ variables = {
            ~ "MODEL_ID" = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"
          }
      }
  }

Plan: 0 to add, 1 to change, 0 to destroy.
```

リソースの新規作成や削除は発生せず、既存のLambda関数のみが更新されることを確認してからapplyを実行した。

```
Apply complete! Resources: 0 added, 1 changed, 0 destroyed.
```

- 変更の前後の結果（同じ質問での違い）：

変更前後で「機械学習と深層学習の違いを教えてください。」という同じ質問を送信した。

| 比較項目 | Nova Lite（変更前） | Nova Micro（変更後） |
|---|---:|---:|
| 入力トークン数 | 16 | 16 |
| 出力トークン数 | 512 | 512 |
| 合計トークン数 | 528 | 528 |
| Lambda実行時間 | 6391.49 ms | 4175.13 ms |
| 課金対象実行時間 | 6749 ms | 4526 ms |
| コールドスタート時間 | 357.28 ms | 350.05 ms |
| 最大メモリ使用量 | 90 MB | 91 MB |
| 回答終了理由 | max_tokens | max_tokens |

Nova Liteでは、機械学習と深層学習の定義、種類、モデル、構造などについて説明された。一方、Nova Microでは、アルゴリズムの種類、モデルの複雑さ、データ量、訓練の難易度などについて説明された。

今回の測定では、Nova Microに変更することでLambdaの実行時間が2216.36 ms短縮され、約34.7%の処理時間の削減が確認できた。

一方、入出力のトークン数は変わらず、両モデルとも出力上限の512トークンに達したことで、回答が途中で切れた。また、最大メモリ使用量にも大きな違いは見られなかった。

今回の測定結果から、モデルの変更によって回答内容や処理時間が変化することを確認できた。ただし、各モデル1回ずつの測定であるため、より正確な性能比較には複数回の測定が必要であると考えた。

- 戻し方と、戻した結果：

`terraform.tfvars` の `model_id` を `us.amazon.nova-micro-v1:0` から `us.amazon.nova-lite-v1:0` に戻し、再度Terraformのplanを実行した。

```text
Plan: 0 to add, 1 to change, 0 to destroy.
```

`aws_lambda_function.chat` の環境変数 `MODEL_ID` のみが元のモデルに戻ることを確認し、applyを実行した。

```text
Apply complete! Resources: 0 added, 1 changed, 0 destroyed.
```

再デプロイ後、変更前と同じ質問を送信し、Lambdaのログから元のモデルに戻ったことを確認した。

```text
Using model: us.amazon.nova-lite-v1:0
```

動作確認の結果は以下のとおりであった。

| 項目 | 結果 |
|---|---:|
| 入力トークン数 | 16 |
| 出力トークン数 | 512 |
| 合計トークン数 | 528 |
| Lambda実行時間 | 4378.40 ms |
| 課金対象実行時間 | 4716 ms |
| コールドスタート時間 | 337.46 ms |
| 最大メモリ使用量 | 90 MB |
| 回答終了理由 | max_tokens |

以上より、Terraformの設定を元に戻して再デプロイすることで、元のモデルに切り戻せることを確認した。

また、同じNova Liteでも初回と切り戻し後で実行時間に差が見られた。このことから、モデルの性能を比較する際には、1回の測定だけではなく、複数回の測定が必要であると考えた。

### 発展1 の記録

### 発展1 の記録

- 接続先と、使ったモデル：

Google Gemini APIに接続先を変更し、gemini-3.5-flash-liteを使用した。

最初にCodespacesからcurlでAPIを直接呼び出し、「桃太郎の話を3行で教えて」という質問に対して正常に回答が返ることを確認した。

単体テストでは、入力9トークン、出力76トークン、合計85トークンであり、終了理由はSTOPであった。

- API の仕様（認証・リクエストとレスポンスの形）：

| 項目 | Amazon Bedrock | Gemini API |
|---|---|---|
| 認証 | IAM実行ロール | x-goog-api-key |
| リクエスト | messages | contents |
| メッセージ本文 | content | parts |
| AIの役割 | assistant | model |
| 生成設定 | inferenceConfig | generationConfig |
| 最大出力トークン数 | maxTokens | maxOutputTokens |
| 回答の取得 | output.message.content | candidates[0].content.parts |
| トークン数 | usage | usageMetadata |

Pythonの標準ライブラリであるurllib.requestを使用してGemini APIに接続する処理を実装した。また、既存の画面との互換性を維持するため、Gemini APIへ送信する際にのみ会話履歴のassistantをmodelに変換した。

- API キーの渡し方：

Codespaces secretに保存されているGEMINI_API_KEYをAWS CLIでAWS Secrets Managerに登録した。

TerraformではシークレットのARNを参照し、Lambdaの実行ロールに対象シークレットに限定したsecretsmanager:GetSecretValueの権限を追加した。

Lambdaの環境変数にはシークレットのARNのみを渡し、実行時にboto3を使用してAPIキーを取得する構成とした。また、取得したAPIキーをグローバル変数にキャッシュすることで、毎回Secrets Managerへアクセスする必要がないようにした。

APIキーそのものはPythonコード、Terraformの設定ファイル、state、Git、ログには記録しない構成とした。

- 観測した失敗と、その原因・修正の根拠：

Gemini APIの単体テスト、Terraformによるデプロイ、LambdaからのAPI呼び出しにおいて、APIの接続エラーや認証エラーは確認されなかった。

操作途中でログの出力例をターミナルに入力してしまい、command not foundが発生したが、これはアプリケーションのエラーではなかった。正しいログ取得コマンドを実行することで解決した。

また、1回目の質問では終了理由がMAX_TOKENSとなり、出力上限に達した。一方、追加質問では終了理由がSTOPとなり、正常に生成が終了した。

- 動作の結果（Lambda のログなど）：

Pythonの構文チェックとTerraformの構文検証が正常に完了した。

変更計画は以下のとおりであった。

```
Plan: 1 to add, 1 to change, 0 to destroy.
```

aws_iam_role_policy.chat_lambda_geminiが新規作成され、aws_lambda_function.chatのソースコード、MODEL_ID、GEMINI_SECRET_ARNが更新されることを確認した。

Secrets Managerへのアクセス権限が対象シークレットに限定されていることを確認し、applyを実行した。

```
Apply complete! Resources: 1 added, 1 changed, 0 destroyed.
```

デプロイ後、チャットアプリから質問と追加質問を送信した。

| 項目 | 1回目 | 2回目 |
|---|---:|---:|
| モデル | gemini-3.5-flash-lite | gemini-3.5-flash-lite |
| 入力トークン数 | 12 | 532 |
| 出力トークン数 | 508 | 82 |
| 合計トークン数 | 520 | 614 |
| Lambda実行時間 | 4530.06 ms | 707.12 ms |
| 課金対象時間 | 4867 ms | 708 ms |
| 最大メモリ使用量 | 91 MB | 91 MB |
| 終了理由 | MAX_TOKENS | STOP |

Lambdaのログから、Gemini APIを使用して回答が生成されたことを確認した。

また、追加質問では入力トークン数が12から532へ増加しており、過去の会話履歴が入力に含まれていることと整合する結果が得られた。

今回の実装を通じて、LLMの接続先を変更する場合は、認証方法だけではなく、リクエスト形式、レスポンス形式、会話履歴の扱い、APIキーの管理方法などを変更する必要があることを学んだ。

- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

（Bedrockへの切り戻し後に記入する。）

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

- 片付けの状況：済
- `terraform destroy` の最後の行：（実際に表示されたDestroy complete!の行）
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：（実際に表示された最後の行）
- Secrets Manager：Gemini APIキーを保存したシークレットを削除した。
- AWSマネジメントコンソールから、今回作成したリソースが削除されていることを確認した。

PythonコードとTerraformの設定を元に戻したが、AWS認証エラーにより切り戻しの適用と動作確認は完了しなかった。数日間作業を中断するため、AWSリソースを削除することにした。再開時に環境を再構築し、Bedrockの動作を確認する予定である。