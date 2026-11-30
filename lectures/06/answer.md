# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：[tool call]   glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：[tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 Versioning overview'})
- 気づき・疑問：MCPを利用することで、エージェント本体のコードを変更せず、設定ファイルに接続先を追加するだけで、新しいツールを利用できることが分かった。また、自作のサーバー、公開されているサーバー、外部で動作するサーバーを同じエージェントから利用できることを確認した。ツールの数が増えた場合に、モデルが適切なツールをどの程度正確に選択できるのか気になった。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 / 実装 / 発展
- やったこと：
- 結果：
- 気づき・疑問：
