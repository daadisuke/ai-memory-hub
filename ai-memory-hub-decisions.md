# AI Memory Hub 決定事項まとめ

最終更新: 2026-05-06

## 1. プロジェクトの目的

自分専用の **AI Memory Hub** を作る。

目的は、ChatGPT / Claude Code / Cursor など複数のAIツールで分断される会話履歴・作業履歴・設計判断を、プロジェクト単位で保存・検索・再利用できるようにすること。

将来的にはSaaS化も視野に入れるが、最初は自分専用のローカルファーストツールとして作る。

---

## 2. 解決したい課題

現在のAI開発では、以下のような課題がある。

- ChatGPTで設計相談した内容を、Claude CodeやCursorが知らない
- Claude Codeでレビューした内容を、ChatGPTが知らない
- Cursorで実装した文脈が、他AIに自動共有されない
- ChatGPTの共有リンクは閲覧用であり、現在の会話へ自動で文脈同期されない
- AIごとに会話・記憶が分断される
- 過去の設計判断やバグ対応を毎回説明する必要がある

そのため、AIごとの記憶ではなく、**プロジェクト単位の共通記憶** が必要。

---

## 3. 基本コンセプト

AI Memory Hubは、単なる会話ログ保存ツールではなく、以下を目指す。

> 複数AIコーディングツールをまたいで、プロジェクト単位の意思決定・バグ・設計履歴を共有するローカルファーストMemory Hub

重要な考え方:

- AI単位ではなく、プロジェクト単位で記憶する
- すべての会話をそのまま保存するのではなく、要約・分類して保存する
- 古い記憶や間違った記憶を管理できるようにする
- 将来的にMCP Serverを通じてAIから検索できるようにする
- 最初は自分専用、後でSaaS化可能な構造にする

---

## 4. 最初はSaaSではなくローカルファースト

最初からSaaSとして作るのではなく、まずはローカルツールとして作る。

理由:

- 認証、課金、チーム管理、権限管理、監査ログなどを最初から入れると重い
- まず「自分が本当に便利に使えるか」を検証したい
- 会話ログやコード断片を扱うため、ローカル保存の方が安全
- 将来SaaS化できるように、DB設計とアーキテクチャだけは拡張可能にしておく

最初の方針:

- 1ユーザー
- ローカルDB
- 複数プロジェクト対応
- Docker Composeで起動
- CLI / API / Web UI / MCP Serverへ段階的に拡張

---

## 5. 技術スタック方針

自分の得意不得意を無視した場合、AI Memory Hubの心臓部はPythonが向いている。

ただし、UIはNext.jsが向いている。

最終的な推奨スタック:

- AI Core / API: Python
- Backend API: FastAPI
- Frontend: Next.js App Router + TypeScript
- DB: PostgreSQL + pgvector
- RAG / Embedding: Python中心
- CLI: Python Typer または Node.js CLI
- MCP Server: Python または TypeScript
- 起動管理: Docker Compose

最初のMVPでは、以下から始める。

- Python
- FastAPI
- PostgreSQL
- pgvector
- Docker Compose
- OpenAI Embeddings
- CLIまたは簡単なAPI

---

## 6. PostgreSQL + pgvector を使う理由

DBは **PostgreSQL + pgvector** を第一候補にする。

理由:

- 通常の構造化データとベクトル検索を1つのDBで扱える
- project / memory_entries / tags / sources などの管理に向いている
- pgvectorにより意味検索ができる
- 専用Vector DBを別に立てるより構成がシンプル
- 将来SaaS化する場合もユーザー管理・組織管理・監査ログなどを拡張しやすい
- FastAPI / SQLAlchemy / Prisma / NestJSなど主要技術と相性が良い
- ローカル開発しやすい
- Docker Composeで管理しやすい

専用Vector DBは、数千万〜数億件規模になってから検討する。

---

## 7. RAGの位置づけ

AI Memory HubではRAGを中核技術として使う。

RAGとは:

> 必要な情報を検索してから、AIに回答させる仕組み

AI Memory Hubでの流れ:

1. ChatGPT / Claude Code / Cursor の会話ログを保存
2. 会話ログを要約・分類する
3. チャンク分割する
4. Embedding化する
5. PostgreSQL + pgvectorに保存する
6. 質問に応じて関連記憶を検索する
7. 検索結果をAIに渡して回答・実装・レビューに使う

---

## 8. 保存する記憶の種類

すべての会話を保存するのではなく、保存対象を絞る。

保存するもの:

- 決定事項
- 設計方針
- バグ原因
- レビュー指摘
- API制約
- 環境構築手順
- よく使うコマンド
- 仕様変更
- 調査結果
- 未解決課題

保存しない、またはマスクするもの:

- APIキー
- パスワード
- DB接続文字列
- 顧客情報
- 個人情報
- 一時的な雑談
- 秘密情報

---

## 9. 記憶の状態管理

AI Memory Hubでは、記憶に状態を持たせる。

候補:

- draft: 仮メモ
- confirmed: 確定済み
- deprecated: 古い
- wrong: 間違い

理由:

AIの記憶は古くなったり、間違った内容を含んだりする可能性がある。  
そのため、古い記憶や誤った記憶を検索結果から除外・低優先度化できる設計にする。

---

## 10. Dockerでまとめて管理する

プロジェクト全体はDocker Composeでまとめて管理する。

理由:

- PostgreSQL + pgvectorを簡単に起動できる
- API / Web / Worker / MCP Serverをまとめて起動できる
- ローカル環境を汚さない
- 別PCでも再現しやすい
- 将来SaaS化しやすい

基本方針:

- 1サービス = 1コンテナ
- すべてを1コンテナに詰め込まない
- DBデータはvolumeで永続化する
- `.env` はGit管理しない
- `.env.example` を用意する

---

## 11. コンテナ構成

最初は以下の構成から始める。

Phase 1:

- db
- api

Phase 2:

- db
- api
- web

Phase 3:

- db
- api
- web
- worker

Phase 4:

- db
- api
- web
- worker
- mcp-server

役割:

- db: PostgreSQL + pgvector
- api: FastAPIなどのAPIサーバー
- web: Next.js管理画面
- worker: 要約・分類・Embedding生成などの裏方処理
- mcp-server: Claude Code / Cursor / ChatGPTなどAIツールから記憶を検索する入口

---

## 12. Workerの役割

Workerは、時間がかかる裏方処理を担当する。

主な処理:

- 会話ログの要約
- 記憶タイプの分類
- タグ付け
- チャンク分割
- Embedding生成
- PostgreSQL + pgvectorへの保存
- 重複検出
- 古い記憶の整理

Workerは、APIリクエスト中に重い処理を直接実行しないために分離する。

---

## 13. MCP Serverの役割

MCP Serverは、AIツールがMemory Hubを使うための入口。

将来的に以下のようなtoolを提供する。

- memory.search
- memory.add
- memory.get_decisions
- memory.get_project_context
- memory.export_context

想定フロー:

1. Claude Code / Cursor / ChatGPTがMCP Serverへ問い合わせる
2. MCP ServerがAPIまたはDBへアクセスする
3. 関連する記憶を検索する
4. AIへ検索結果を返す
5. AIがその記憶を元に回答・実装・レビューする

---

## 14. リポジトリ構成

最初は **1リポジトリのモノレポ** にする。

理由:

- web / api / worker / mcp-server / cli / core が密接に関係する
- 仕様変更時にまとめて修正しやすい
- Docker Composeでまとめて起動しやすい
- 共通ロジックを使い回しやすい
- 初期開発が速い
- 後から分離できる

将来、必要になったら以下を別リポジトリ化する。

- ai-memory-mcp-server
- ai-memory-cli
- ai-memory-sdk
- ai-memory-hub SaaS本体

---

## 15. モノレポ構成案

Python + Next.js を前提とした構成案。

```txt
ai-memory-hub/
├─ apps/
│  └─ web/                    # Next.js
│
├─ services/
│  ├─ api/                    # FastAPI
│  ├─ worker/                 # 要約・embedding処理
│  └─ mcp-server/             # MCP Server
│
├─ packages/
│  └─ memory-core/            # Python共通ロジック
│
├─ db/
│  ├─ migrations/
│  └─ seeds/
│
├─ docker/
│  ├─ api.Dockerfile
│  ├─ web.Dockerfile
│  ├─ worker.Dockerfile
│  └─ mcp-server.Dockerfile
│
├─ docs/
│  ├─ architecture.md
│  ├─ memory-design.md
│  └─ roadmap.md
│
├─ .ai/
│  ├─ context.md
│  ├─ decisions.md
│  └─ session-log.md
│
├─ docker-compose.yml
├─ .env.example
└─ README.md
```

---

## 16. `.ai` フォルダの役割

AI同士の記憶共有には `.ai` フォルダを使う。

```txt
.ai/
├─ context.md
├─ decisions.md
├─ session-log.md
└─ todo.md
```

役割:

- context.md: 現在の前提・状況
- decisions.md: 決定事項
- session-log.md: AIとの作業ログ
- todo.md: 次にやること

これはMemory Hub完成前の暫定的な共有記憶としても使える。

---

## 17. session-log方式

session-log方式とは、AIの会話や意思決定をMarkdownの議事録として残し、他のAIに読ませる方法。

目的:

- Claude Code / Cursor / ChatGPT間で擬似的に会話履歴を共有する
- AIが過去の判断を参照できるようにする
- Memory Hubへ取り込む元データにする

書くべき内容:

- 概要
- 決定事項
- 作業内容
- 課題
- 次のタスク

会話全文ではなく、要約と決定事項を中心に書く。

---

## 18. Claude-Memとの位置づけ

Claude-Memは、Claude Code向けの長期記憶・永続メモリのような仕組み。

ただし、Claude-Memの記憶をそのままChatGPTやCursorと直接共有することは難しい。

そのため、以下のハイブリッド構成が良い。

```txt
Claude-Mem
  ↓ 要約・書き出し
.ai/context.md / .ai/session-log.md
  ↓
AI Memory Hubに取り込み
  ↓
ChatGPT / Cursor / Claude Codeが参照
```

Claude-MemはClaude専用の深い記憶。  
AI Memory Hubは複数AIで共有するプロジェクト記憶。

---

## 19. ChatGPT共有リンクの扱い

ChatGPTの共有リンクは、会話を閲覧するためのURLであり、現在のチャットへ会話履歴を自動インポートするものではない。

そのため、共有リンクだけでは以下はできない。

- 現在のチャットに過去会話を自動統合する
- Claude Code / Cursorへ自動共有する
- AI Memoryとして永続化する
- 別セッションに完全な文脈を引き継ぐ

必要な内容は、手動またはツールで要約し、`.ai/session-log.md` やMemory Hubに取り込む。

---

## 20. 既存サービスとの差別化

似たものは存在する。

例:

- MCP Memory Server系
- Claude-Mem
- Cursor-Mem Integration
- MemoryGraph
- mcp-memory-service
- SuperMemory MCP
- Microsoft Agent Framework memory
- Oracle Agent Memory
- 個人開発のSupabase + pgvector + MCP memory

差別化ポイント:

- AI単位ではなくプロジェクト単位の記憶
- 開発プロジェクト向けの決定事項・バグ・設計履歴管理
- ローカルファースト
- `.ai/context.md` / `CLAUDE.md` / `AGENTS.md` へのExport
- 記憶の状態管理
- MCP Server対応
- 将来SaaS化可能な構造

---

## 21. MVPで作るべき機能

最初のMVPでは以下を作る。

P0:

- プロジェクト登録
- 会話ログ追加
- 要約
- 記憶タイプ分類
- Embedding生成
- PostgreSQL + pgvector保存
- 検索
- `.ai/context.md` 出力
- `.ai/decisions.md` 出力

P1:

- Web UI
- タグ編集
- deprecated / wrong / confirmed の状態変更
- Export preview

P2:

- MCP Server
- memory.search
- memory.add
- Claude Code / Cursor連携

P3:

- SaaS化
- 認証
- チーム共有
- 権限管理
- 監査ログ
- 課金

---

## 22. 最初の開発順序

推奨する開発順序:

1. Docker ComposeでPostgreSQL + pgvectorを起動
2. FastAPIで最小APIを作る
3. memory add機能を作る
4. summary生成を作る
5. embedding生成を作る
6. pgvectorに保存する
7. memory searchを作る
8. `.ai/context.md` / `.ai/decisions.md` exportを作る
9. Workerに処理を分離する
10. Next.jsでWeb UIを作る
11. MCP Serverを追加する
12. SaaS化のためにuser / organization / apiKey / auditLogを追加する

---

## 23. 将来のSaaS化で追加するもの

SaaS化する段階で追加するもの:

- users
- organizations
- organization_members
- roles
- api_keys
- audit_logs
- subscriptions
- usage_events
- billing
- team projects
- access control
- encryption
- secret masking
- backup / restore
- admin dashboard

ただし、MVP段階では入れない。

---

## 24. DB設計の初期案

最低限のテーブル:

- projects
- sources
- memory_entries
- memory_chunks
- tags
- memory_entry_tags

将来追加:

- users
- organizations
- organization_members
- api_keys
- audit_logs
- subscriptions
- usage_events

---

## 25. MemoryEntryの型イメージ

```ts
type MemoryEntry = {
  id: string;
  projectId: string;
  sourceId: string;
  type: "decision" | "bug" | "todo" | "context" | "review" | "spec" | "command";
  status: "draft" | "confirmed" | "deprecated" | "wrong";
  title: string;
  summary: string;
  rawText: string;
  tags: string[];
  filePaths?: string[];
  createdAt: Date;
  updatedAt: Date;
};
```

---

## 26. MemoryChunkの型イメージ

```ts
type MemoryChunk = {
  id: string;
  memoryEntryId: string;
  content: string;
  embedding: number[];
  chunkIndex: number;
};
```

長文はそのまま保存するのではなく、chunkに分けて検索精度を上げる。

---

## 27. 現時点の最終方針

現時点の最終方針は以下。

```txt
プロダクト:
- 自分専用AI Memory Hub

開発方針:
- 最初はローカルファースト
- 将来SaaS化可能な構造
- モノレポ
- Docker Compose管理
- 1サービス = 1コンテナ

技術:
- Python FastAPI
- Next.js
- PostgreSQL + pgvector
- Worker
- MCP Server
- RAG

記憶方針:
- AI単位ではなくプロジェクト単位
- すべて保存せず要約・分類
- confirmed / deprecated / wrong など状態管理
- `.ai/context.md` / `.ai/decisions.md` へExport
```

---

## 28. 一言まとめ

AI Memory Hubは、

> ChatGPT / Claude Code / Cursor など複数AIの会話・作業履歴を、プロジェクト単位の長期記憶として保存・検索・再利用するためのローカルファースト基盤

として作る。
