# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：

[server] glossary: コマンドで起動（uv run python -m app.mcp_server）
モデルに見えているツール: 1 個

[glossary_search_glossary]
  講座の用語集から用語を検索し、定義と、どの回で扱うかを返す。
  
  AIエンジニアリングの用語や、この講座（AIE2026）に固有の言葉について
  答える前に使うこと。query には調べたい用語を1つだけ入れる（例: "LoRA"）。
  引数: {"query": {"title": "Query", "type": "string"}}

- STEP 2 の [tool call]：

  "AIE2026の講座の宿題にある「3レベル」とは何ですか？"
[server] glossary: コマンドで起動（uv run python -m app.mcp_server）
[model] gemini-3.5-flash-lite
[tools] MCP サーバー（app/mcp_servers.json）
AIE2026の宿題における「3レベル」とは、宿題の構成を示す3つの段階（**基礎・実装・発展**）のことです。

それぞれ以下のような内容になっています。

* **基礎**：講義内容の確認（知識の定着を図るレベル）
* **実装**：自分でコードを書く（実際に手を動かして試すレベル）
* **発展**：調査や試行（より深く学ぶための応用レベル）

受講にあたっては、この3つのうち**どれか1つ**に取り組めばその回の宿題は完了となります。ご自身の理解度や目的に合わせて選んでみてください。原則として採点などは行われません。

（第1回）

--- trace ---
[tool call]   glossary_search_glossary({'query': '3レベル'})
[tool return] glossary_search_glossary -> [{"term": "宿題の3レベル", "lecture": 1, "definition": "AIE2026の宿題の構成。「基礎（講義内容の確認）」「実装（自分でコードを書く）」「発展（調査や試行）」の3段階があり、どれか1つに取り組…
[usage] 入力 715 tokens / 出力 178 tokens / モデル応答 2 回

- STEP 3 の [tool call]：

[tools] MCP サーバー（app/mcp_servers.json）
HTTP Request: GET https://modelcontextprotocol.io/robots.txt "HTTP/1.1 200 OK"
HTTP Request: GET https://modelcontextprotocol.io/ "HTTP/1.1 307 Temporary Redirect"
HTTP Request: GET https://modelcontextprotocol.io/robots.txt "HTTP/1.1 200 OK"
HTTP Request: GET https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro.md "HTTP/1.1 200 OK"
MCP（Model Context Protocol）は、AIアプリケーションとデータソースや外部ツールを接続するためのオープンな標準規格です。
AIにとっての「USB-Cポート」のような役割を果たし、様々なAIアプリから外部のファイルやデータベース、検索ツールなどに共通してアクセスできるようにします。
これにより、開発者は一度実装するだけで多様なAIエージェントやクライアントへ簡単に機能を統合できるようになります。

（関連回：第3回、第6回）

--- trace ---
[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
[tool return] fetch_fetch -> Contents of https://modelcontextprotocol.io/:
> ## Documentation Index
> Fetch the complete documentation index at: http…
[tool call]   glossary_search_glossary({'query': 'MCP'})
[tool return] glossary_search_glossary -> [{"term": "MCP（Model Context Protocol）", "lecture": 3, "definition": "AIアプリと外部のツールやデータソースをつなぐためのオープンな標準プロトコル。MCPサーバーとして公…
[usage] 入力 4,241 tokens / 出力 140 tokens / モデル応答 3 回

- STEP 4 の [tool call]：

  "AWSのドキュメントを検索して、Amazon S3 のバージョニングを2行で説明して"
[server] glossary: コマンドで起動（uv run python -m app.mcp_server）
[server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
[server] aws: URL に接続（https://knowledge-mcp.global.api.aws）
[model] gemini-3.5-flash-lite
[tools] MCP サーバー（app/mcp_servers.json）
Amazon S3のバージョニングとは、同一のバケット内で1つのオブジェクトに対して複数のバージョン（バリアント）を保持し、すべての世代の保存、取得、復元を行える機能です。
これにより、誤った上書きや削除（削除マーカーの挿入など）といった偶発的な操作やアプリケーションの障害からデータを容易に回復できるようになります。

--- trace ---
[tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 versioning overview', 'topics': ['general']})
[tool return] aws_aws___search_documentation -> {'content': {'result': [{'rank_order': 1, 'title': 'Amazon S3 FAQs', 'context': '#### What is Versioning?\n\nVersioning …
[usage] 入力 6,359 tokens / 出力 111 tokens / モデル応答 2 回

- 気づき・疑問：MCPを修正するだけで、入力に対して適切と思われるツールを使えるようにできることがわかった。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：MCPサーバーが「get_lecture_summary」も公開するように修正した。
- 結果：

以下のように使えるツールが１個増えて８個となった。
出力結果：モデルに見えているツール: 8 個

- 気づき・疑問：特になし。
