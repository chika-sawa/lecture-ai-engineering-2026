# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：`glossary_search_glossary`
- STEP 2 の [tool call]：`glossary_search_glossary({'query': '3レベル'})`
- STEP 3 の [tool call]：`fetch_fetch({'url': 'https://modelcontextprotocol.io/'})`
- STEP 4 の [tool call]：
  - `aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング'})`
  - `aws_aws___search_documentation({'search_phrase': 'Using versioning in S3 buckets', 'topics': ['general']})`
- 気づき・疑問：自作の用語集サーバー、公開 fetch サーバー、AWS の外部サーバーはいずれも、ツール名・説明・引数がエージェントに渡り、同じ形式で呼び出せた。AWS の検索では、回答に必要な情報を得るため検索ツールが2回呼ばれた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

### 取り組んだレベル

発展（自分が使っているソフトウェア（Claude Code、Codex、Gemini CLI など）を1つ選び、MCP サーバーの設定方法を公式ドキュメントで調べる。特に使っているものがない場合は、VS Code を調べる。調べた設定方法を、演習で使った `app/mcp_servers.json` と比べる。）

### やったこと

現在メインで使用している VS Code について、公式ドキュメントで MCP サーバーの設定方法を調査した。

調査した4項目（設定場所・コマンド起動の書き方・URL 接続の書き方・有効範囲）を、演習で使用した `app/mcp_servers.json` と比較し、違いを整理した。

### 参照した公式ドキュメント

- [MCP configuration reference](https://code.visualstudio.com/docs/agents/reference/mcp-configuration)
- [Add and use MCP servers in VS Code](https://code.visualstudio.com/docs/agent-customization/mcp-servers)
- [Manage and troubleshoot MCP servers](https://code.visualstudio.com/docs/agents/run/manage-mcp-servers)
- [Integrate MCP servers with Copilot](https://code.visualstudio.com/api/extension-guides/ai/mcp)

### 結果

VS Code の設定方法と、演習で使った `app/mcp_servers.json` を4項目で比較した。

#### 設定を書く場所

- **VS Code**
  - プロジェクト用：`.mcp.json`（Copilot ネイティブのポータブル形式）または `.vscode/mcp.json`（VS Code エディター管理形式）
  - ユーザー用：`~/.copilot/mcp-config.json`（`$COPILOT_HOME/mcp-config.json`）またはユーザープロファイルの `mcp.json`
  - UI／CLI：コマンドパレットの `MCP: Add Server` や `Chat: Open Customizations → MCP Servers`、CLI の `code --add-mcp`
- **演習**：プロジェクト内の `app/mcp_servers.json` にサーバーを追加していく1ファイル構成。
- **違い**：VS Code は用途や範囲ごとに複数の設定場所があり、UI やコマンドからの登録にも対応している。

#### コマンドで起動する書き方

- **VS Code**：`"type": "stdio"` を指定し、`"command"`・`"args"`（必要に応じて `"env"`・`"cwd"`）を記述する。
  - `.mcp.json` のトップレベルキーは `"mcpServers"`。
  - `.vscode/mcp.json` のトップレベルキーは `"servers"`。`inputs`・`envFile`・`dev`・`sandboxEnabled` も利用できる。
- **演習**：トップレベルキー `"mcpServers"` の配下に、`"glossary"`（`"command": "uv"`）や `"fetch"`（`"command": "uvx"`）のように `"command"` と `"args"` を記述する。`"type"` の指定はない。
- **違い**：VS Code では `"type": "stdio"` を明示する。`.vscode/mcp.json` を使う場合は、トップレベルキーも `"servers"` になる。

#### URL で接続する書き方

- **VS Code**：`"type": "http"`（Streamable HTTP、未対応時は SSE へフォールバック）または `"type": "sse"` を指定し、`"url"` と必要に応じて `"headers"` を記述する。
- **演習**：`"aws"` のように `"url"` キーを記述する。`"type"` の指定はない。
- **違い**：VS Code では `"url"` に加えて `"type": "http"`（または `"sse"`）を明示する。

#### 有効になる範囲

- **VS Code**
  - プロジェクト単位：ワークスペース直下の `.mcp.json` や `.vscode/mcp.json`（Workspace Trust を継承）。
  - すべてのプロジェクト：`~/.copilot/mcp-config.json` やユーザープロファイルの `mcp.json`（Settings Sync で端末間同期可能）。
- **演習**：`app/mcp_servers.json` は、その演習プロジェクト内でのみ有効。
- **違い**：VS Code では、プロジェクト限定と全プロジェクト共通（グローバル）を使い分けられる。

### 気づき・疑問

通常 VS Code を使用する場合、プロジェクト用（`.mcp.json`）とユーザー用（`~/.copilot/mcp-config.json`）のどちらを使うのがよいのか、推奨があるのか疑問に思った。

調べたところ、普段の個人利用では「ユーザー用（`~/.copilot/mcp-config.json`）」を基本とし、プロジェクト固有のサーバーやチームで共有したいものだけ「プロジェクト用（`.mcp.json`）」に書く使い分けが、VS Code 公式の推奨のようだった。
