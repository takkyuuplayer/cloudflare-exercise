# 02-5 wrangler と Terraform の管理範囲

## 方針

| 管理するもの | ツール |
| --- | --- |
| Worker のコード・バインディング・`compatibility_date`・`vars` | wrangler（`wrangler.jsonc`） |
| Worker が使うデータストア（KV namespace など） | Terraform |
| アカウント・ゾーンの設定（DNS、SSL/TLS、WAF、Access など） | Terraform |
| API トークン | Dashboard で手作業（Terraform では管理しない） |

## 1. Worker は wrangler、それ以外は Terraform にする理由

### 利点

- Worker を開発するときの流れ（`wrangler dev`、Vitest、`wrangler types`、`wrangler tail`、`wrangler rollback`）が、`wrangler.jsonc` を前提に組み立てられている。Worker を Terraform に移すと、この流れから外れる
- コードの変更は頻繁で、インフラの変更はまれ。変更の頻度が違うものを、別のツール・別のトークンで扱える
- トークンを分けられる。wrangler 用は `01-workers-intro` の Worker だけ、Terraform 用は KV など、と権限を分けられる

### 欠点

- 2 つのツールの間で、ID を受け渡す必要がある（3 で扱う）
- バインディングの宣言（wrangler）と、バインディング先のリソース（Terraform）が別のリポジトリ・別の state に分かれる。Terraform 側で namespace を消しても、wrangler 側では気付けない
- deploy する Worker のトークンに KV の権限が要らないので、Terraform 側で KV の権限を絞っても、Worker からはアカウント内のどの KV にも届きうる（NOTES.md の「学んだこと」）。ツールを分けても、権限の境界にはならない

## 2. Terraform で Worker スクリプトまで管理すると困ること

- `cloudflare_workers_script` は、ビルド済みの JavaScript を受け取る。TypeScript のビルドは wrangler（esbuild）がやっていたので、ビルドの手順を別に用意する必要がある
- `wrangler dev` と Vitest は `wrangler.jsonc` からバインディングを読む。Terraform にもバインディングを書くと、同じ設定を 2 か所に持つことになる
- `wrangler rollback` や versions / gradual deployments は wrangler の機能で、Terraform の state とずれる（rollback すると、Terraform から見るとドリフトになる）
- コードを変えるたびに `terraform apply` が要る。コードの deploy に、インフラ用の強いトークンが要るようになる

## 3. KV namespace の ID の受け渡し

| 方法 | 評価 |
| --- | --- |
| 手でコピーする（今回） | namespace を作り直さない限り、ID は変わらない。変わる頻度が低いので、今の規模ならこれで十分 |
| `terraform output` を読んで `wrangler.jsonc` を書き換えるスクリプト | CI で自動化するときに使う。今は過剰 |
| wrangler の Automatic provisioning（ID を書かずにバインディングだけ書く） | wrangler が deploy のときに namespace を作り、ID を設定ファイルに書き戻す。namespace を Terraform ではなく wrangler で管理することになり、方針とぶつかる |

当面は手でコピーする。19（CI/CD）で自動化を考える。

- 参考: [Automatic provisioning](https://developers.cloudflare.com/workers/wrangler/configuration/#automatic-provisioning)

## 4. トークンの分け方と渡し方

### 分け方

| トークン | 権限 | 使うツール |
| --- | --- | --- |
| `cloudflare-exercise-wrangler` | Workers（対象は `01-workers-intro`） | wrangler |
| `cloudflare-exercise-terraform` | Account Settings Read、Workers KV Storage | Terraform、`cf-terraforming` |

### 渡し方

- wrangler・Terraform の provider・`cf-terraforming` の 3 つが、どれも `CLOUDFLARE_API_TOKEN` を読む。02 で取り違えが 3 回起きた
- `CLOUDFLARE_API_TOKEN` は wrangler 用にする。Terraform は `TF_VAR_cloudflare_api_token` から読む。`cf-terraforming` には、実行するときだけ `CLOUDFLARE_API_TOKEN="$TF_VAR_cloudflare_api_token"` を付けて渡す
- 迷ったら `tokens/verify` の `id` で、どのトークンが入っているかを確かめる

### トークンを Terraform で管理しない理由

- トークンを作るリソース（`cloudflare_account_token`）には、`Account API Tokens Write` の権限が要る。この権限を持つトークンは、自分より強い権限のトークンを作れるかもしれない（未確認）。そうなら、アカウントの全権限を持つのと同じになり、Terraform 用のトークンを強くしすぎる
- 作ったトークンの値（`value`）は state に入る。provider では Sensitive だが、それは画面に出さないだけで、state には平文で残る
- Terraform 自身が使うトークンは、Terraform で作れない（鶏と卵）
- 参考: [cloudflare_account_token (v5.28.0)](https://github.com/cloudflare/terraform-provider-cloudflare/blob/v5.28.0/docs/resources/account_token.md)
