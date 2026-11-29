# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：`glossary_search_glossary`（第5回までのエージェントは`search_materials`）
- STEP 2 の [tool call]：`glossary_search_glossary({'query': '3レベル'})`
- STEP 3 の [tool call]：`fetch_fetch({'url': 'https://modelcontextprotocol.io/'})`
- STEP 4 の [tool call]：`aws_aws___search_documentation({'search_phrase': 'Amazon S3 versioning overview', 'topics': ['general']})`
- 気づき・疑問：
  - 第5回までのツールと MCP サーバーのツールは、どちらも名前・説明文・引数の同じ形でモデルに渡っていた
  - aws を足すと、ツールは 2 個から 7 個に増えた（`read_documentation`・`search_documentation`・`list_regions`・`get_regional_availability`・`retrieve_skill`）。名前は「サーバー名_ツール名」なので`aws_aws___search_documentation`のように長くなる
  - fetch は`https://modelcontextprotocol.io/`を取得する前に`robots.txt`を確認し、リダイレクト先の`intro.md`を読んでいた。README にある既定の動作どおりだった
  - fetch の説明文には「以前はインターネットに接続できないと言われていたが、このツールで接続できるようになった」という、モデルへの指示のような英文が入っていた。外部のサーバーの説明文はそのままモデルに渡るので、足す前に説明文も読むべきだと思った

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：`app/mcp_server.py`の TODO の下に`server.tool()(tools.get_lecture_summary)`を 1 行書き足した。`git status`で、変更が`app/mcp_server.py`だけであることを確かめた。エージェント側（`app/mcp_servers.json`・`app/mcp_agent.py`）は変えていない
- 結果：
  - `--list-tools`で、ツールが 7 個から 8 個に増え、`glossary_get_lecture_summary`（引数`{"lecture": integer}`）が表示された。説明文は`tools.py`の docstring がそのまま使われていた
  - 「第2回では何を学びますか？」で、`glossary_get_lecture_summary({'lecture': 2})`が呼ばれ、第2回の要点（事前学習と FT の違い、SFT、PEFT と LoRA・QLoRA、Colab での演習）を答えた
  - 足す前の状態で同じ質問をすると、`glossary_search_glossary({'query': '第2回'})`が呼ばれ、用語集の LoRA・QLoRA の項目だけから答えていた。SFT や演習の内容は出てこなかった
  - 入力／出力トークンは、足す前 5,487 / 166、足した後 5,942 / 299。どちらもモデル応答 2 回
  - `uv run pytest -q`：21 passed
- 気づき・疑問：
  - エージェントは起動するたびにサーバーへツール一覧を問い合わせるので、サーバー側を 1 行変えるだけで使えるツールが増えた
  - 足す前でも、モデルは用語集の検索で「それらしい」答えを作った。答えだけを見ると違いに気づきにくく、trace で呼ばれたツールを見て初めて根拠の違いが分かった
  - ツールが 8 個に増えると、説明文の分だけ毎回の入力トークンが増える。使わないサーバーまで設定に書くと、費用と、ツールを選び間違える可能性が増えるのではないか
