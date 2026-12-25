---
name: search
description: >
  過去チケット検索 — PivotalTracker 時代の ptosh チケット・コメント（〜2025-04、
  5,246 stories / 20,347 comments）を pt-viewer の JSON API で検索・取得する。
  「昔のチケット」「Pivotal のチケット」「この機能の元チケット・過去の経緯」など、
  Linear 移行以前の履歴を調べる時に使う。
---

# pt-viewer — 過去チケット検索 API

PivotalTracker export の読み取り専用ビューア（https://github.com/dot/pt-viewer）。
ブラウザ閲覧は Cloudflare Access のメールOTP、この skill が使う API は Service Token 認証。
トークンの取得元は 2 通りあり、環境変数があればそれを使い、無ければ 1Password の `op read` に落ちる。

## Config

### A. 環境変数（`op` CLI が使えない環境: Claude Code on the web、ローカルに 1Password CLI が無い PC）

```bash
PT_VIEWER_BASE_URL=<pt-viewer の URL>
PT_VIEWER_CLIENT_ID=<Service Token の client_id>
PT_VIEWER_CLIENT_SECRET=<Service Token の client_secret>
```

置き場所は環境ごとに決まっている。

- Claude Code on the web: cloud environment の Environment variables。あわせて Allowed domains に pt-viewer のホストを追加する
- ローカル: `.claude/settings.local.json` の `env`（gitignore 済みの場所に限る）

### B. 1Password（`op` CLI + アプリ連携がある環境）

`~/.config/pt-viewer/env`（非シークレットの座標のみ、chmod 600）:

```bash
PT_VIEWER_BASE_URL=<pt-viewer の URL>
PT_VIEWER_OP_ACCOUNT=<会社の 1Password アカウント URL>
PT_VIEWER_OP_ITEM=op://<共有保管庫>/<Service Token アイテム>
```

アイテムには `client_id` / `client_secret` フィールドが必要（会社共有保管庫、管理者 @dot が管理）。

**secret の値を echo / ログ / 会話に出さない。** `env` や `printenv` で一覧表示もしない。curl ヘッダへの変数展開・command substitution 渡しのみ。

A も B も揃っていない（環境変数が無く、env ファイルも無い・op read が失敗する）場合は、
上のどちらかのセットアップをユーザーに案内して止まる。

## 使い方

共通ヘルパー（毎回これを前置）:

```bash
[ -f ~/.config/pt-viewer/env ] && { set -a; source ~/.config/pt-viewer/env; set +a; }
if [ -n "$PT_VIEWER_CLIENT_ID" ] && [ -n "$PT_VIEWER_CLIENT_SECRET" ]; then
  pt_id() { printf '%s' "$PT_VIEWER_CLIENT_ID"; }
  pt_secret() { printf '%s' "$PT_VIEWER_CLIENT_SECRET"; }
else
  pt_id() { op read "$PT_VIEWER_OP_ITEM/client_id" --account "$PT_VIEWER_OP_ACCOUNT"; }
  pt_secret() { op read "$PT_VIEWER_OP_ITEM/client_secret" --account "$PT_VIEWER_OP_ACCOUNT"; }
fi
pt() { curl -sL \
  -H "CF-Access-Client-Id: $(pt_id)" \
  -H "CF-Access-Client-Secret: $(pt_secret)" \
  "$PT_VIEWER_BASE_URL$1"; }
```

### 検索

```bash
pt "/api/ptosh/search?q=$(python3 -c 'import urllib.parse,sys;print(urllib.parse.quote(sys.argv[1]))' '登録票')" | jq '.results[] | {id, title, permalink}'
```

クエリパラメータ（全て組み合わせ可、50件/ページ）:

| param | 意味 |
|---|---|
| `q` | 全文検索（日本語可、3文字以上で FTS / 1-2文字は LIKE）。`#12345` or 数字のみでチケット番号直接ヒット |
| `type` | feature / bug / chore / release / epic |
| `state` | accepted / unscheduled / unstarted / started |
| `label` | ラベル名（例 cdisc） |
| `user` | 表示名（requester / owner / コメント著者のいずれか一致） |
| `from` / `to` | created_at の範囲 (YYYY-MM-DD) |
| `page` | ページ番号（`has_next` で続き判定） |

結果の `comment_permalink` があればコメント位置への深リンク。

### チケット詳細（コメント・タスク・添付メタ込み）

```bash
pt "/api/ptosh/stories/165240043" | jq '{title, comments: [.comments[] | {seq, author, commented_on}]}'
```

本文が長いことがある。まず jq で構造を絞ってから必要フィールドを読む。

### プロジェクト一覧

```bash
pt "/api/projects"
```

## Notes

- **Linear に貼る permalink** は `$PT_VIEWER_BASE_URL` + `permalink`（例 `.../ptosh/stories/165240043#comment-5`）。閲覧は Access ログイン（チームメンバーのメールは許可済み）
- JSON でなく Cloudflare Access の HTML が返る場合は Service Token が無効/未設定
- 添付はメタデータのみ（`rel_path` 表示）。実体は export フォルダ保持者（@dot）に依頼
- 日付は day 精度。同日コメントの順序は `seq` が正
- ホストが変わっても、旧ホストが転送している間は `PT_VIEWER_BASE_URL` を変えなくてよい（`-L` で転送をたどる）。ただし Allowed domains を絞った環境（Claude Code on the web）では、新しいホストの追加と `PT_VIEWER_BASE_URL` の書き換えが要る
