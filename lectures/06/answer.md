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

- 取り組んだレベル：基礎
- やったこと：app/mcp_server.pyにserver.tool()(tools.get_lecture_summary)を追加し、新しいツールを公開した。
- 結果：ツール一覧にglossary_get_lecture_summaryが追加され、ツール数が7個から8個に増えた。また、「第2回では何を学びますか？」という質問に対して、追加したツールが呼び出されることを確認した。

[tool call]：[tool call]   glossary_get_lecture_summary({'lecture': 2})

テスト結果：21 passed in 4.11s

- 気づき・疑問：MCPを利用することで、エージェント側のコードや設定を変更せず、サーバー側にツールを追加するだけで新しい機能を利用できることが分かった。ツールの追加や管理が容易になるため、AIエージェントの拡張性や保守性の向上につながると感じた。
