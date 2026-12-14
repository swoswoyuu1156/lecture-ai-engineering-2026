# 第7回 解答

## 演習

- STEP 3 の plan の最後の行：

```text
Plan: 36 to add, 0 to change, 0 to destroy.
```

- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック：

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

- STEP 4 の apply の最後の行：

```text
Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
```

- STEP 4 の `cloudfront_distribution_id`：

```text
E38FZROD6UJRV8
```

- STEP 5 のログイン前の API の結果：

```text
HTTP/2 401
```

- STEP 5 の Lambda のログ：

```text
2026-12-07T06:56:28.231000+00:00 2026/12/07/[$LATEST]7bf90bb9d4524beea5476d06c5a92e37 Bedrock response: {"output": {"message": {"content": [{"text": "機械学習と深層学習は、人工知能の分野における重要な技術ですが、その違いを以下に説明します：\n\n### 機械学習\n- **定義**: 機械学習は、コンピューターシステムがデータから学習し、パターンを認識して予測や意思決定を行う能力を獲得する技術です。\n- **種類**: 機械学習には、監督学習（分類や回帰タスク）、非監督学習（クラスタリング）、強化学習（エージェントが環境と相互作用して最適な行動を学ぶ）などがあります。\n- **モデル**: 機械学習のモデルには、線形回帰、ロジスティック回帰、決定木、サポートベクターマシン（SVM）、ナイーブベイズ分類器などがあります。\n- **複雑さ**: 機械学習モデルは比較的単純で、特定のタスクに特化したモデルが構築されます。\n\n### 深層学習\n- **定義**: 深層学習は、機械学習の一種で、人工ニューラルネットワーク（特に深層ニューラルネットワーク）を使用して、複雑なパターンや特徴を自動的に学習する技術です。\n- **種類**: 深層学習は主に監督学習と非監督学習で使用されますが、強化学習との組み合わせでも活用されています。\n- **モデル**: 深層学習のモデルには、多層パーセプトロン（MLP）、畳み込みニューラルネットワーク（CNN）、再帰ニューラルネットワーク（RNN）、生成対立ネットワーク（GAN）などがあります。\n- **複雑さ**: 深層学習モデルは非常に複雑で、多層のニューラルネットワークを使用し、大規模なデータセットで学習することで高性能なモデルを構築します。\n\n### 主な違い\n- **モデルの構造**: 機械学習では比較的単純なモデルを使用し、深層学習では深い層を持つニューラルネットワークを使用します。\n- **データの量**: 深層学習は多くの場合、大規模なデータセットを必要とし、機械学習は比較的少ないデータでも機能することがあります。\n- **特徴エンジニアリング**: 機械学習では手"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 16, "outputTokens": 512, "totalTokens": 528, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T06:56:28.251000+00:00 2026/12/07/[$LATEST]7bf90bb9d4524beea5476d06c5a92e37 REPORT RequestId: cb25ef3c-68ab-4ea4-8c1f-d86477a7079b Duration: 6391.49 ms Billed Duration: 6749 ms Memory Size: 128 MB Max Memory Used: 90 MB Init Duration: 357.28 ms
```

- 気づき・疑問：

Terraformを用いることで、複数のAWSサービスをまとめて構築できることを確認した。また、ログインしていない状態でAPIを呼び出すと401エラーが返り、認証によってアクセスが制限されていることを確認できた。

CloudWatch Logsから、トークン数や実行時間、メモリ使用量などを確認できることも分かった。一方で、出力が512トークンの上限に達し、回答が途中で切れたため、生成設定の調整も重要であると感じた。

## 宿題

- どこまで進んだか：発展2（2-1まで完了、2-2は未実施）

- やったこと：

Terraformを使用してAWS上にチャットアプリをデプロイし、認証、回答生成、ログの確認を行った。また、実際の入出力トークン数を基に月額推論費用を試算した。

実装ではAmazon Nova LiteからAmazon Nova Microへのモデル変更と切り戻しを行った。

発展1では、LLMの接続先をAmazon BedrockからGoogle Gemini APIに変更し、AWS Secrets Managerを利用したAPIキーの管理を行った。

発展2-1では、Lambdaのバージョンとエイリアスを利用したBlue/Greenデプロイを行い、カナリアテスト、完全切り替え、切り戻し、Terraformを通さない変更によるドリフトの検出と修正まで行った。

- 基礎の記録（動作・公開範囲・構成・月額試算）：

### 動作

2026年12月7日15時56分頃（日本時間）に、チャットアプリから「機械学習と深層学習の違いを教えてください。」と質問し、回答が生成されることを確認した。

| 項目 | 結果 |
|---|---|
| 使用モデル | us.amazon.nova-lite-v1:0 |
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

なお、参考単価はAWS公式ブログに掲載されたAmazon Nova Liteの米国東部（オハイオ）の料金を使用した。実際に適用されるリージョンごとの最新料金については別途確認が必要である。

この金額は無料利用枠適用前の推論費用のみであり、Lambda、API Gateway、CloudFront、S3、Cognito、CloudWatch Logsなどの料金は含んでいない。

また、会話を続ける場合は過去の会話履歴も入力に含まれるため、入力トークン数と利用料金が増加する可能性がある。

参考資料：

- Amazon Bedrockの料金：https://aws.amazon.com/bedrock/pricing/
- AWS公式ブログ：https://aws.amazon.com/blogs/machine-learning/effective-cost-optimization-strategies-for-amazon-bedrock/

- AI ツールを使った箇所と、自分で確かめた範囲：

ChatGPTを利用して、演習の手順の整理、実行するコマンドの確認、実装コードの作成支援、実行結果の分析、月額推論費用の計算、answer.mdの文章化を行った。

AWSへのログイン、Terraformのplanとapplyの実行、チャットアプリの動作確認、質問の送信、未認証APIへのアクセス、Lambdaのログの取得は自分で行った。

発展2-1では、ChatGPTの支援を受けてTerraformの設定ファイルの編集用スクリプトとテストコマンドを用意し、自分で実行した。また、変更計画、カナリアテスト、完全切り替え、切り戻し、ドリフトの修正結果についても実際の出力を確認した。

発展2-2のAIコーディングエージェントによる3段階の承認実験は実施していない。

- 気づき・疑問：

今回の試算では、入力トークンよりも出力トークンの費用の方が大きかった。生成する文章の長さや会話履歴によって実際の利用料金が変化するため、生成設定を調整する際には回答品質だけでなく、処理時間や費用も考慮する必要があると感じた。

### 実装 の記録

- 変更したところと理由：

`simplechat/terraform/terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` から `us.amazon.nova-micro-v1:0` に変更した。

軽量なモデルに変更することで、回答内容や処理時間、トークン数、メモリ使用量にどのような違いが生じるかを確認するためである。

- plan の差分（最後の行と、変わるリソース）：

```text
Plan: 0 to add, 1 to change, 0 to destroy.
```

`aws_lambda_function.chat` の環境変数 `MODEL_ID` が、以下のように更新されることを確認した。

```text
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

```text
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

一方、入出力のトークン数は変わらず、両モデルとも出力上限の512トークンに達したことで回答が途中で切れた。また、最大メモリ使用量にも大きな違いは見られなかった。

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

Lambdaの環境変数にはシークレットのARNのみを渡し、実行時にboto3を使用してAPIキーを取得する構成とした。

また、取得したAPIキーをグローバル変数にキャッシュすることで、毎回Secrets Managerへアクセスする必要がないようにした。

APIキーそのものはPythonコード、Terraformの設定ファイル、state、Git、ログには記録しない構成とした。

- 観測した失敗と、その原因・修正の根拠：

Gemini APIの単体テスト、Terraformによるデプロイ、LambdaからのAPI呼び出しにおいて、APIの接続エラーや認証エラーは確認されなかった。

操作途中でログの出力例をターミナルに入力してしまい、command not foundが発生したが、これはアプリケーションのエラーではなかった。正しいログ取得コマンドを実行することで解決した。

また、1回目の質問では終了理由がMAX_TOKENSとなり、出力上限に達した。一方、追加質問では終了理由がSTOPとなり、正常に生成が終了した。

発展1の終了後にAWSの認証エラーが発生したため、SSOによる認証設定とTerraformの実行環境を再確認した。

Codespacesを再作成した場合にはAWSのプロファイルやGitの管理対象外となっている設定ファイルが存在しないことがあるため、AWSのSSO設定、Terraformの設定ファイル、stateへの接続を復元する必要があることを学んだ。

- 動作の結果（Lambda のログなど）：

Pythonの構文チェックとTerraformの構文検証が正常に完了した。

変更計画は以下のとおりであった。

```text
Plan: 1 to add, 1 to change, 0 to destroy.
```

`aws_iam_role_policy.chat_lambda_gemini` が新規作成され、`aws_lambda_function.chat` のソースコード、MODEL_ID、GEMINI_SECRET_ARNが更新されることを確認した。

Secrets Managerへのアクセス権限が対象シークレットに限定されていることを確認し、applyを実行した。

```text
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

発展1の終了後、PythonコードとTerraformの設定を元に戻した。

当初はAWSの認証エラーによって作業を中断したが、作業再開時にAWSのSSO認証設定、state用S3バケットへの接続、フロントエンドのビルド、Terraformの設定ファイルの復元を行った。

Terraformのplanでは以下の結果が得られた。

```text
No changes. Your infrastructure matches the configuration.
```

applyの結果は以下のとおりであった。

```text
Apply complete! Resources: 0 added, 0 changed, 0 destroyed.
```

再開時点のAWS環境とTerraformの設定が一致しており、モデルの設定値がus.amazon.nova-lite-v1:0となっていることを確認した。

以前とはCloudFrontのディストリビューションIDが異なっていたため、Gemini構成からの切り戻し適用そのものを確認したわけではなく、Bedrock構成への復帰を確認した結果として記録する。

さらに、2026年12月14日15時32分頃（日本時間）にチャットアプリから質問を送信し、LambdaのログからAmazon Nova Liteによって回答が生成されることを確認した。

```text
Using model: us.amazon.nova-lite-v1:0
```

| 項目 | 結果 |
|---|---:|
| 入力トークン数 | 16 |
| 出力トークン数 | 512 |
| 合計トークン数 | 528 |
| Lambda実行時間 | 2848.42 ms |
| 課金対象実行時間 | 2849 ms |
| 最大メモリ使用量 | 90 MB |
| 回答終了理由 | max_tokens |

以上より、Bedrockを使用する構成で正常に回答が生成されることを確認した。

### 発展2 の記録

- 2-1 判断の基準（Green を出す前に決めたもの）：

以下の条件を満たした場合にGreenへ切り替えることとした。

1. エラー件数が0件であること。
2. コールドスタートを除いたGreenの平均実行時間がBlueの2倍以内であること。
3. 質問に沿った回答が生成されること。
4. Greenへの振り分けが3件以上であること。

Greenへの振り分けが3件未満の場合は、追加で30回呼び出して確認することとした。

- 2-1 Green の変更：

Lambdaのpublishをtrueにしてバージョン管理を有効にし、liveエイリアスを作成した。また、API Gatewayの接続先とLambdaの呼び出し許可をエイリアスに変更した。

BlueではAmazon Nova Liteを使用し、GreenではAmazon Nova Microに変更した。

| 項目 | Blue | Green |
|---|---|---|
| バージョン | 1 | 2 |
| モデル | Nova Lite | Nova Micro |
| モデルID | us.amazon.nova-lite-v1:0 | us.amazon.nova-micro-v1:0 |
| 設定上の振り分け | 90% | 10% |

stable_versionを1、canary_weightを0.1とすることで、Blueに90%、Greenに10%振り分ける構成とした。

- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：

エイリアス化：

```text
Plan: 3 to add, 3 to change, 2 to destroy.
```

```text
Apply complete! Resources: 3 added, 3 changed, 2 destroyed.
```

カナリア：

```text
Plan: 0 to add, 2 to change, 0 to destroy.
```

```text
Apply complete! Resources: 0 added, 2 changed, 0 destroyed.
```

完全切り替え：

```text
Plan: 0 to add, 1 to change, 0 to destroy.
```

```text
Apply complete! Resources: 0 added, 1 changed, 0 destroyed.
```

切り戻し：

```text
Plan: 0 to add, 1 to change, 0 to destroy.
```

```text
Apply complete! Resources: 0 added, 1 changed, 0 destroyed.
```

エイリアス化で発生した2件の削除は、API GatewayのデプロイとLambdaの呼び出し許可の置き換えに伴うものであった。

カナリアではLambdaの環境変数MODEL_IDとエイリアスのrouting_configが更新された。

完全切り替えと切り戻しでは、エイリアスのみが更新されることを確認した。

- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：

2026年12月14日16時01分頃（日本時間）から、liveエイリアスを30回呼び出し、同じ「Hello」という質問で動作を確認した。

| 比較項目 | Blue | Green |
|---|---:|---:|
| バージョン | 1 | 2 |
| 使用モデル | Nova Lite | Nova Micro |
| 設定上の割合 | 90% | 10% |
| 実際の呼び出し回数 | 26回 | 4回 |
| 実際の割合 | 86.67% | 13.33% |
| エラー件数 | 0件 | 0件 |
| 成功率 | 100% | 100% |
| 平均実行時間（コールドスタート除外） | 612.38 ms | 377.86 ms |
| 平均の算出対象件数 | 26回 | 3回 |
| 最短実行時間（通常時） | 392.74 ms | 360.66 ms |
| 最長実行時間（通常時） | 1534.64 ms | 403.50 ms |
| 回答終了理由 | end_turn | end_turn |

30回の呼び出しがすべて成功し、正常な回答が生成されることを確認した。

バージョン別の集計結果は以下のとおりであった。

```text
Version 1: 26回, エラー 0件
Version 2: 4回, エラー 0件
```

CloudWatch Logsのログストリーム名とUsing modelの行から、バージョンごとに異なるモデルが使用されていることを確認した。

```text
[1] Using model: us.amazon.nova-lite-v1:0
[2] Using model: us.amazon.nova-micro-v1:0
```

Greenの最初の呼び出しでは、Lambdaの実行時間が2525.30 ms、Init Durationが353.53 msであり、コールドスタートが発生していたため平均実行時間の算出から除外した。

また、カナリア開始前のBlueの動作確認も集計対象から除外した。

平均実行時間の短縮率は以下のとおりである。

```text
(612.38 - 377.86) / 612.38 × 100 ≒ 38.30%
```

今回の測定では、Greenの平均実行時間がBlueより約38.30%短くなった。

実際の振り分け割合は設定した90%対10%と完全には一致しなかったが、確率的な振り分けであることを考慮すると想定と整合する結果であった。

ただし、今回のテストは簡単な挨拶に限定しており、Greenの測定回数も少ないため、一般的なモデル性能や回答品質の優劣を断定することはできない。

- 2-1 切り替えたか、切り戻したか、その理由：

カナリアテストでは、エラーが0件で、Greenの平均実行時間がBlueの2倍以内であり、質問に沿った回答が生成された。

また、Greenへの振り分けも4件であったため、事前に設定した判断基準をすべて満たした。

以上の結果から、Greenへの完全切り替えを行った。

stable_versionを2、canary_weightを0に変更し、Terraformのplanとapplyを実行した。

エイリアスの確認結果は以下のとおりであった。

```json
{
    "Version": "2",
    "Routing": null
}
```

完全切り替え後に30回の呼び出しテストを2回行い、両方ともすべてバージョン2が使用されることを確認した。

```text
30 2
30 2
```

合計60回中60回がバージョン2であったため、Greenへの完全切り替えが成功したことを確認した。

その後、切り戻しの仕組みを確認するため、stable_versionを1に変更し、再度Terraformのplanとapplyを実行した。

エイリアスの確認結果は以下のとおりであった。

```json
{
    "Version": "1",
    "Routing": null
}
```

切り戻し後に30回の呼び出しテストを行い、すべてバージョン1が使用されることを確認した。

```text
30 1
```

以上より、Lambdaのエイリアスを変更するだけで、Greenへの完全切り替えとBlueへの切り戻しが可能であることを確認した。

また、terraform.tfvarsのmodel_idがNova Microのままであっても、エイリアスがバージョン1を指している場合には、そのバージョンに固定されたNova Liteの設定が使用されることを理解した。

なお、切り替え・切り戻し後の追加テストではExecutedVersionのみを集計しており、回答品質やエラー率については別途測定していない。

- 2-1 切り戻しにかかった時間：

`time terraform apply rollback.tfplan` を実行して、切り戻しの適用時間を計測した。

```text
real    0m12.302s
```

切り戻しのapplyにかかった時間は12.302秒であった。

この測定にはplanの作成や切り戻し後の動作確認にかかった時間は含まれていない。

既存のLambdaバージョンを再利用することによって、アプリケーション全体を再構築することなく、比較的短い時間で切り戻せることを確認した。

- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：

AWS CLIのlambda update-aliasを使用し、liveエイリアスの参照先を直接バージョン2に変更した。

一方、Terraform側のstable_versionは1のままであったため、実際のAWS環境とTerraformの設定にずれが生じた。

Terraformのplanでは以下の差分が確認された。

```text
# aws_lambda_alias.live will be updated in-place
~ function_version = "2" -> "1"

Plan: 0 to add, 1 to change, 0 to destroy.
```

今回はTerraformの設定を正として、AWS上のエイリアスをバージョン1に戻すこととした。

```text
Apply complete! Resources: 0 added, 1 changed, 0 destroyed.
```

適用後、エイリアスがバージョン1を指していることを確認した。

最後にTerraformのplanを実行したところ、以下の結果が得られた。

```text
No changes. Your infrastructure matches the configuration.
```

以上より、Terraformの設定と実際のAWS環境が一致したことを確認した。

Terraformを通さない変更を行うと、構成コードと実際のリソースの間にドリフトが発生することが分かった。

緊急時にAWS CLIなどで直接変更することは可能であるが、変更後にはTerraformの設定を更新するか、Terraformの設定を基に実際の環境を元に戻し、両者を一致させることが重要であると考えた。

- 2-2 使った AI と、指示（貼り付け）：

未実施。

- 2-2 ① デプロイの報告と、自分の判断：

未実施。

- 2-2 ② カナリアの状況の報告と、自分の判断：

未実施。

- 2-2 ③ 切り替えの報告と、自分の判断：

未実施。

- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

発展2-2は未実施のため、比較は行っていない。

今回は第8回の作業へ移行するため、発展2-1までの結果を提出する。

### 発展2を通じた気づき・疑問

今回の演習では、Lambdaのバージョン管理とエイリアスを利用することで、新しいモデルを一部のリクエストに対して適用し、その結果を確認してから完全に切り替えることができると分かった。

また、切り替えの判断基準を事前に定めることで、エラー件数、処理時間、回答内容などの観測結果に基づいて判断できることを学んだ。

新しいバージョンに問題が発生した場合には、既存のバージョンへ参照先を戻すだけで切り戻せるため、サービスの安定性を維持するうえで有効な仕組みであると感じた。

さらに、作業途中でAWSの認証エラーやCodespacesの再起動が発生したが、S3に保存されたTerraformのstateと設定ファイルを使用して作業環境を復旧できた。

今回の経験から、アプリケーションの実装だけではなく、変更計画の確認、認証情報の管理、実行ログの分析、構成管理、障害発生時の復旧手順なども重要であると学んだ。

## 片付け

- 片付けの状況：後で行う（予定の時期：2026年12月14日、第7回提出後・第8回開始前）

- `terraform destroy` の最後の行：

未実施。片付け完了後に実際の結果を記録する。

- state 用のバケットの削除：

未実施。片付け完了後に実際の結果を記録する。

- Secrets Manager：

第7回で使用したGemini APIキーのシークレットが残っているか確認し、残っている場合は削除する。

- AWSマネジメントコンソールでの確認：

片付け完了後に確認する。

第7回で使用したAWSリソースのみを削除し、第8回で使用するCodespaces、GitHubの作業ブランチ、Codespaces secretに登録されているGEMINI_API_KEYは維持する。