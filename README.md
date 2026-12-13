# claude-discord-bot-architecture

Discord Botの裏側でClaude Codeを動かすときの構成です。
Discordで頼むと、手元のPCのClaude Codeが作業して返事をくれます。

## 構成

```mermaid
flowchart LR
  discord[Discord] <--> bot["Discord Bot<br>（PM2で常駐）"]
  bot -- "依頼ごとに claude -p" --> cc[Claude Code]
  cc --- hub["kiten<br>（CLAUDE.md・memory）"]
  cc --> tools[MCP・ブラウザ・シェル]
```

- **Discord Bot**：Discordとのやり取りだけをする。依頼が来るたびに `claude -p` を起動し、返事を投稿する
- **Claude Code**：作業の中身はすべてここ。ログインはそのPCのClaude Codeのアカウントを使う
- **kiten**：Claude Codeを起動する起点のrepo（下で説明）
- **MCP・ブラウザ・シェル**：各サービスはMCPで扱う。MCPが無いものは、Claude in Chromeでログイン済みのブラウザから操作する

## kiten

Claude Codeを起動する起点のrepo。ここに何かを実装することは無く、置くのは次の2つだけ。

- `CLAUDE.md`：何をどの道具でやるか（このサービスはブラウザで、ファイルはこのCLIで、など）、止めてはいけない常駐プロセス、通知先、作業の決まり
- `memory/`：「今後はこうして」と言われたことを残す、Claude Codeのmemory。gitで管理し、`~/.claude/projects/` の下からシンボリックリンクを張る

ほかのrepoでのコーディングなども、kitenで起動してから移って行う。Botにさせたいことを増やすときは、Botのコードではなく kiten の `CLAUDE.md` を書き足す。

## 会話のしかた

- **新しくメンションすると、新しいセッション**：Botはチャンネルの直近の会話と依頼をまとめて、`claude -p --output-format json` で新しいセッションを起動する
- **Botの返事にリプライすると、前のセッションの続き**：Botは自分の投稿のIDとセッションIDを覚えていて、`--resume <セッションID>` で同じ会話を続ける。Botを再起動して分からなくなったときは、返信先の本文を添えて新しく始める
- **定期実行の投稿にも、リプライで続きを頼める**：見回りなども、Botの中から同じように起動して結果を投稿する。1回で複数の投稿を出したときは、リプライごとにセッションを分ける（`--fork-session`）

## 画像・動画・ファイル

- **送る**：メッセージに添付すると、Botが手元のPCに保存し、そのパスをプロンプトに書く。画像はClaude Codeがそのまま見る。動画は、シェル（ffmpeg）で静止画を切り出したり、音声を文字起こししたりして中身を読む
- **受け取る**：Claude Codeが作った画像・動画・ファイルは、Botのトークンで会話のチャンネルに添付して送ってくる
- 添付を渡すのは本人の依頼だけ（中身はプロンプトインジェクションの判定を通らないため）

## 権限

Claude Codeは、すべて Auto mode（`--permission-mode auto`）で起動する。

| 誰の依頼か | 起動する場所 | ほかの違い |
|---|---|---|
| 本人 | kiten | ブラウザも使う |
| 本人以外 | kitenは使わない | 先にプロンプトインジェクションを判定する |

送信や削除など外に見える操作は、内容を示して確認を取り、Botの投稿への返信でOKをもらってから実行する。

## 気をつけること

- Claude CodeはBotの子プロセスなので、中からBotを再起動すると自分ごと止まる
- 返事をするとセッションは終わる。裏で動かした作業も止まるので、長い作業は返事の前に終わらせる
- kitenからほかのrepoに移って作業しても、そのrepoの `CLAUDE.md` は自動では読まれない
