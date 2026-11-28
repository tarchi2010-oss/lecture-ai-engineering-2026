# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})
- 気づき・疑問：設定ファイル（mcp_servers.json）にサーバーの行を足すだけで、コマンドで起動する fetch や、URL で接続する AWS のように、作りも場所も違うツールが同じエージェントから使えるようになった。共通のつなぎ方（MCP）の力だと分かった。一方で、AWS のサーバーにつなぐと質問の内容が外部に送られるので、つなぐ相手によっては送ってよい情報かどうか注意が要ると思った。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：app/mcp_server.py に server.tool()(tools.get_lecture_summary) の1行を追加し、get_lecture_summary を MCP ツールとして公開した。エージェント側の変更はなし。
- 結果：--list-tools で glossary_get_lecture_summary が追加され、ツールは7個から8個になった。--trace「第2回では何を学びますか？」で glossary_get_lecture_summary({'lecture': 2}) が呼ばれ、第2回（ファインチューニングとLoRA）の要点が返った。pytest は21件すべて passed。
- 気づき・疑問：エージェント側は一切変えていないのに、サーバー側の1行だけで新しいツールが使えるようになった。エージェントが起動時にサーバーへツール一覧を聞き直す仕組みのためで、ツールの追加がサーバー側だけで済むのが MCP の良さだと実感した。