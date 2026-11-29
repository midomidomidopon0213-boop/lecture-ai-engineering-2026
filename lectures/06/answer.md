# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'}), glossary_search_glossary({'query': 'MCP'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要'}),aws_aws___search_documentation({'search_phrase': 'What is S3 Versioning', 'topics': ['general']})
- 気づき・疑問：
mcp_servers.jsonを変更することで、fetchができるようになった。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 
- やったこと：ツールをもう一つ公開した。
- 結果：実際に「uv run python -m app.mcp_agent --trace \
"第2回では何を学びますか？ "」を実行すると、[tool call]   glossary_get_lecture_summary({'lecture': 2})が実行され、講義の要点を得ていることがわかった。
- 気づき・疑問：
エージェントは、起動するたびに、公開されているツールの一覧
をサーバーに問い合わせるため、エージェント側を変えなくても、
足したツールが使えた。
