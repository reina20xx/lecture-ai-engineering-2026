# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：`glossary_search_glossary`
- STEP 2 の [tool call]：`glossary_search_glossary({'query': '3レベル'})`
- STEP 3 の [tool call]：`fetch_fetch({'url': 'https://modelcontextprotocol.io/'})`
- STEP 4 の [tool call]：`aws_aws___search_documentation({'search_phrase': 'Amazon S3 versioning overview', 'topics': ['general']})`
- 気づき・疑問：MCP サーバーのツール名には設定したサーバー名が付くため、同じサーバーからの別ツールや別サーバーのツールを区別できた。STEP 2〜4 はいずれもツールの結果を受け取った後に回答し、モデル応答は2回だった。コマンド起動の glossary/fetch と URL 接続の aws が同じエージェントから使えた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：実装
- やったこと：`app/tools.py` に `make_quiz(lecture: int)` を実装し、指定回の用語から1問をランダムに選び、問題文と定義を JSON で返すようにした。指定回に用語がない場合は出題できないことと、用語が登録されている回を返す。`app/mcp_server.py` でツールを公開し、`app/mcp_agent.py` の指示にもクイズ依頼時に利用することを追加した。`tests/test_tools.py` と `tests/test_mcp_server.py` に正常系・範囲外入力・公開確認のテストを追加した。
- 結果：第99回を指定した実行で、`[tool call] glossary_make_quiz({'lecture': 99})` が呼ばれ、`[tool return] glossary_make_quiz -> 第99回の用語が用語集にないため、クイズを作れません。出題できる回: 1、2、3、4、6…` がモデルに渡った。モデルは出題可能な回を案内して回答した。`uv run pytest -q tests/test_tools.py tests/test_mcp_server.py` は17件すべて成功。MCP のツール一覧にも `glossary_make_quiz` が表示された。
- 気づき・疑問：範囲外入力を例外にせず説明文として返すと、MCP の tool return としてモデルに渡り、ユーザーへの案内に使われる。出題可能な回は用語集の登録状況から算出するため、講義要約があっても用語が未登録の回は対象にならない。
