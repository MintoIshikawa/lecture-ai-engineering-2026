# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
及び
glossary_search_glossary({'query': 'MCP'})
- STEP 4 の [tool call]： aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング'})
と
aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Using versioning in S3 buckets'})
- 気づき・疑問：安全性に気をつけながら外部のMCPサーバーを利用すると、AIエージェントにurlからWebサイトを読ませたり外部の文章を読ませたりできることがわかった。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 
- やったこと：ツール名get_lecture_summaryを一つサーバー型に加えた。
- 結果：エージェントが使うことが可能なtoolが一つ増え講義の要約を行うことが可能となった。
- 気づき・疑問：MCPサーバーを経由することでエージェント自体の開発とツールの開発とを分担することができ、効率よくAIエージェントの開発ができることがわかった。
