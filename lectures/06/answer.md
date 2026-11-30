# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：[tool call]   glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：
  - [tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
  - [tool call]   glossary_search_glossary({'query': 'MCP'})
- STEP 4 の [tool call]：
  - [tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})
  - [tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Using versioning in S3 buckets'})
- 気づき・疑問：
  - MCP サーバーのツール名は「サーバー名_ツール名」になり、AWS のツールはサーバー側の名前 aws___search_documentation に aws_ が付いて aws_aws___search_documentation になった
  - STEP 2 では入力が約 5,400 トークンだったが、STEP 3・4 では 10,000 を超えた。取得したページや検索結果の本文がモデルに渡され、モデル応答も 3 回に増えたためだと考えられる
  - fetch_fetch の説明文には「このツールでインターネットに接続できるようになった」とモデルに伝える文が含まれていた。説明文はそのままモデルに渡るので、外部のサーバーを足す前に説明文も確認する必要があると感じた
  - STEP 3 では URL の取得に加えて、頼んでいない用語集の検索も呼ばれた。STEP 4 では日本語の検索語で関係の薄い結果が返り、英語の検索語で検索し直していた。ツールの選び方や引数はモデルが決めるので、意図どおりに呼ばれるとは限らない
  - 疑問：ツールが増えるほど、モデルが不要なツールを呼んだりトークンが増えたりするなら、使うサーバーやツールはどの程度に絞るのがよいのか

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：
  - app/mcp_server.py の TODO の下に `server.tool()(tools.get_lecture_summary)` を 1 行書き足した
  - エージェント側（app/mcp_servers.json と app/mcp_agent.py）は変更していない
- 結果：
  - `--list-tools` で、モデルに見えているツールが 7 個から 8 個に増え、一覧に glossary_get_lecture_summary が表示された
  - 「第2回では何を学びますか？」と質問すると、次のツールが呼ばれ、第2回（ファインチューニングとLoRA）の要点をもとに回答した
    - [tool call]   glossary_get_lecture_summary({'lecture': 2})
  - モデル応答は 2 回（1 回目でツールを呼び、2 回目で結果を読んで回答）
  - `uv run pytest -q` の結果：21 passed in 4.16s
- 気づき・疑問：
  - サーバー側に 1 行足すだけで、エージェント側を変えずに新しいツールが使えた。エージェントが起動のたびにサーバーへツール一覧を問い合わせているためで、複数のエージェントで同じサーバーを使っても修正が 1 か所で済むことが確かめられた
  - ツールの説明文に「『第3回では何を学ぶ？』のように聞かれたときに使う」と書かれているため、8 個のツールの中から正しく get_lecture_summary が選ばれたと考えられる。説明文の書き方がツール選択に効いている
  - 引数の型が integer と定義されているので、モデルは「第2回」という文字列を 2 という整数に変換して渡していた
  - 疑問：存在しない回（例：第99回）を聞かれたとき、このツールは何を返し、モデルはそれをどう扱うのか（実装レベルの課題につながりそう）
