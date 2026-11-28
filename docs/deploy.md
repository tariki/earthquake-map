# Cloud Run デプロイ手順

Google Cloud を初めて使う人向けに、Cloud Run へデプロイするまでの手順と、各手順の意味を説明します。構成の考え方は [`architecture.md`](architecture.md) を参照してください。

コマンドはすべて Mac のターミナルで実行します。

## 全体の流れ

```text
準備                        Google Cloud の設定                  デプロイと確認
① gcloud を入れる  ─▶  ③ プロジェクト作成   ─▶  ⑥ サービスアカウント  ─▶  ⑦ デプロイ
② ログイン              ④ API を有効にする        （Cloud Run の身分証）     ⑧ 動作確認
                        ⑤ キーを Secret Manager                            ⑨ 費用の上限
```

### 最初に決めておくこと

| 項目 | おすすめ | 理由 |
| --- | --- | --- |
| プロジェクト | **Cloud Run 用に新しく作る** | Gemini のキーを発行したプロジェクトに請求先アカウントをつなぐと、Gemini が自動で有料枠に切り替わる。無料枠を使い続けるには、プロジェクトを分ける |
| リージョン（サーバーを置く場所） | `asia-northeast1`（東京） | 日本の利用者に近く、応答が速い |

### 事前に必要なもの

* Google アカウント
* **クレジットカード**: Cloud Run を使うには請求先アカウントの登録が必要です。Cloud Run には毎月の無料枠があり、少ないアクセスなら無料枠に収まる見込みですが、登録自体は必須です。
* Gemini APIキー（[Google AI Studio](https://aistudio.google.com/apikey) で取得）

## ① gcloud（Google Cloud のコマンドツール）を入れる

**意味**: Google Cloud をターミナルから操作するための公式ツールです。ブラウザの管理画面（コンソール）でできることを、コマンドで行えます。

```bash
brew install --cask google-cloud-sdk
gcloud --version
```

Homebrew を使っていない場合は、[公式のインストール手順](https://cloud.google.com/sdk/docs/install)からインストーラーを使ってください。

## ② ログインする

**意味**: gcloud に、あなたの Google アカウントで操作する権限を与えます。

```bash
gcloud auth login
```

ブラウザが開くので、Google アカウントでログインして許可してください。

## ③ プロジェクトを作り、請求先アカウントをつなぐ

**意味**: プロジェクトは、Google Cloud で使うものをまとめる「箱」です。費用も権限もプロジェクト単位で管理されます。請求先アカウントは、費用を支払うための登録情報です。

### 3-1. 請求先アカウントを用意する

まだ持っていない場合は、ブラウザで [Google Cloud コンソールのお支払い](https://console.cloud.google.com/billing) を開き、クレジットカードを登録して作成します。初めての場合は、新規ユーザー向けの無料クレジットが付くことがあります。

### 3-2. プロジェクトを作る

プロジェクト ID は世界中で重複しない名前にする必要があります（例: `earthquake-map-` の後に好きな英数字）。以降のコマンドで使うため、最初に変数に入れておきます。

```bash
# 自分で決めたプロジェクト ID に置き換える
PROJECT_ID=earthquake-map-xxxx

gcloud projects create $PROJECT_ID --name="Earthquake Map"

# 以降のコマンドの既定のプロジェクトとリージョンを設定する
gcloud config set project $PROJECT_ID
gcloud config set run/region asia-northeast1
```

「既に使われている」というエラーが出たら、別の ID にしてください。ID が使われているかどうかは gcloud では事前に確かめられませんが、[コンソールのプロジェクト作成画面](https://console.cloud.google.com/projectcreate)では入力したそばから確認できます。失敗しても何も作られないので、作成を試しても問題ありません。

#### 組織の中に作る場合

組織（Google Workspace や Cloud Identity のドメインに付く、プロジェクトをまとめる上位の階層）がある場合は、プロジェクトを組織の中に作ると、組織の権限やセキュリティのルールがまとめて適用されます。複数のアプリを作る予定なら、組織の中に作ることをおすすめします。

```bash
# 組織の ID（数字）を調べる
gcloud organizations list

# 組織の ID を指定して作る（3-2 の gcloud projects create の代わりに実行する）
gcloud projects create $PROJECT_ID --name="Earthquake Map" --organization=<組織のID>
```

組織の中に作ったプロジェクトでは、組織のルール（`iam.automaticIamGrantsForDefaultServiceAccounts`）により、ビルド用のサービスアカウントに権限が自動で付きません。⑥-2 で権限を付与してください。

組織の外に作ったプロジェクトを、後から組織に移すこともできます。`gcloud beta projects move` は gcloud の追加部品（beta）が必要なので、入れていない場合は API を直接呼びます。

```bash
curl -s -X POST \
  -H "Authorization: Bearer $(gcloud auth print-access-token)" -H "Content-Type: application/json" \
  -d '{"destinationParent":"organizations/<組織のID>"}' \
  "https://cloudresourcemanager.googleapis.com/v3/projects/${PROJECT_ID}:move"

# 移ったか確認する（organization と組織の ID が表示されれば成功）
gcloud projects describe $PROJECT_ID --format="value(parent.type,parent.id)"
```

### 3-3. 請求先アカウントをつなぐ

```bash
# 請求先アカウントの ID（XXXXXX-XXXXXX-XXXXXX の形）を調べる
gcloud billing accounts list

# 調べた ID に置き換えて実行する
gcloud billing projects link $PROJECT_ID --billing-account=XXXXXX-XXXXXX-XXXXXX
```

> ターミナルを閉じると `PROJECT_ID` の設定は消えます。途中で再開するときは、`PROJECT_ID=...` をもう一度実行してください。

## ④ 使うサービス（API）を有効にする

**意味**: Google Cloud のサービスは、プロジェクトごとに「使う」と宣言してから使います。

```bash
gcloud services enable run.googleapis.com secretmanager.googleapis.com \
  cloudbuild.googleapis.com artifactregistry.googleapis.com
```

| サービス | 役割 |
| --- | --- |
| Cloud Run | アプリを動かす |
| Secret Manager | APIキーを保管する |
| Cloud Build | ソースコードから Docker イメージを作る |
| Artifact Registry | 作った Docker イメージを保管する |

1〜2分かかることがあります。

## ⑤ Gemini APIキーを Secret Manager に登録する

**意味**: キーを Google Cloud の金庫に暗号化して保管します。コードや設定ファイルにキーを書かずに済みます。

```bash
# キーを読み込む（画面に表示されない。貼り付けて Enter）
read -s GEMINI_API_KEY

# 登録する（printf でキーの末尾に改行が入らないようにしている）
printf '%s' "$GEMINI_API_KEY" | gcloud secrets create gemini-api-key --data-file=-

# 登録できたか確認する（キーの中身は表示されない）
gcloud secrets versions list gemini-api-key
```

`1  enabled` のような行が出れば成功です。

* キーは `""` で囲まず、キーだけを貼り付けてください。
* `echo ${#GEMINI_API_KEY}` で文字数を確認できます（通常は 39）。

## ⑥ Cloud Run 用のサービスアカウントを作る

**意味**: サービスアカウントは、人ではなく**プログラム用の身分証**です。Cloud Run のサーバーはこの身分で動きます。「APIキーの金庫を読める」という権限だけを与え、それ以外のことはできないようにします（最小権限）。

```bash
gcloud iam service-accounts create earthquake-map-run --display-name="Earthquake Map (Cloud Run)"

gcloud secrets add-iam-policy-binding gemini-api-key \
  --member="serviceAccount:earthquake-map-run@${PROJECT_ID}.iam.gserviceaccount.com" \
  --role="roles/secretmanager.secretAccessor"
```

2つ目のコマンドで「Service account ... does not exist」というエラーが出ることがあります。作成直後で情報が行き渡っていないためなので、数秒待ってからもう一度実行してください。

### ⑥-2. ビルド用のサービスアカウントの権限を最小にする

**意味**: ⑦のデプロイでは、Cloud Build が Docker イメージを作ります。そのときに使われるのは、Google が自動で作る **Compute Engine の既定のサービスアカウント**（`<プロジェクト番号>-compute@developer.gserviceaccount.com`）です。ビルドに必要な権限（`roles/run.builder`）だけを与えます。

* **組織の外に作ったプロジェクト**では、このサービスアカウントにプロジェクトのほぼすべてを変更できる**編集者**（`roles/editor`）が自動で付いています。強すぎるので、`roles/run.builder` に置き換えます。
* **組織の中に作ったプロジェクト**では、権限が何も付いていないので、`roles/run.builder` を付与しないとビルドが失敗します。

```bash
PROJECT_NUMBER=$(gcloud projects describe $PROJECT_ID --format="value(projectNumber)")
BUILD_SA="serviceAccount:${PROJECT_NUMBER}-compute@developer.gserviceaccount.com"

# ビルドに必要な権限を付与する
gcloud projects add-iam-policy-binding $PROJECT_ID --member="$BUILD_SA" \
  --role="roles/run.builder" --condition=None

# 編集者が付いていれば外す（付いていない場合はエラーになるが、問題ない）
gcloud projects remove-iam-policy-binding $PROJECT_ID --member="$BUILD_SA" \
  --role="roles/editor" --condition=None

# 権限を確認する（roles/run.builder だけが表示されればよい）
gcloud projects get-iam-policy $PROJECT_ID --flatten="bindings[]" \
  --filter="bindings.members:${PROJECT_NUMBER}-compute@developer.gserviceaccount.com" \
  --format="value(bindings.role)"
```

## ⑦ デプロイする

**意味**: 次のことを1つのコマンドでまとめて行います。

1. 手元のソースコードを Google Cloud にアップロードする
2. Cloud Build が `Dockerfile` から Docker イメージを作る
3. イメージを Artifact Registry に保管する
4. Cloud Run がそのイメージでサーバーを起動し、公開 URL を発行する

**リポジトリのルート**（`earthquake-map/`）で実行してください。

```bash
gcloud run deploy earthquake-map \
  --source . \
  --region asia-northeast1 \
  --service-account "earthquake-map-run@${PROJECT_ID}.iam.gserviceaccount.com" \
  --set-secrets GEMINI_API_KEY=gemini-api-key:latest \
  --min-instances 0 \
  --max-instances 2 \
  --allow-unauthenticated
```

| オプション | 意味 |
| --- | --- |
| `--source .` | 今いるフォルダのソースコードからビルドする |
| `--service-account` | ⑥で作った身分で動かす |
| `--set-secrets` | ⑤の金庫のキーを、環境変数 `GEMINI_API_KEY` として渡す |
| `--min-instances 0` | アクセスがないときはサーバーを0台にして、費用をかけない |
| `--max-instances 2` | アクセスが増えても2台までに抑える |
| `--allow-unauthenticated` | ログインなしで誰でもアクセスできるようにする（一般公開） |

途中で「Artifact Registry のリポジトリを作成しますか？」と聞かれたら `Y` と答えます。

ビルドに数分かかります。最後に `Service URL: https://earthquake-map-xxxxx-an.a.run.app` のような URL が表示されれば完了です。

> ⚠️ `--allow-unauthenticated` を付けると、URL を知っている人は誰でも使えます。無料枠のキーを使っている間は、利用者の入力が Google の製品改善に使われます。広く公開する前に、無料枠と有料枠のどちらで運用するかを決めてください（[README の「Gemini API の無料枠と有料枠」](../README.md#gemini-api-の無料枠と有料枠)）。

## ⑧ 動作を確認する

### 稼働確認と回数制限の確認

```bash
URL=$(gcloud run services describe earthquake-map --format='value(status.url)')
echo $URL

# 1. 稼働確認（{"status":"ok"} と出れば成功）
curl -s $URL/health; echo

# 2. 回数制限の確認（Gemini は呼ばないので費用はかからない）
#    10回目までは 422、11回目に 429 が出れば、IP ごとの制限が Cloud Run でも正しく効いている
for i in $(seq 1 11); do
  curl -s -o /dev/null -w "%{http_code} " -X POST $URL/api/ai \
    -H 'Content-Type: application/json' -d '{"task":"analyze"}'
done; echo
```

2つ目は、地震の情報を付けずに分析を頼むリクエストです。サーバーは回数を数えたうえで、Gemini を呼ばずに 422 を返します。サーバーは接続元の IP を `X-Forwarded-For` の末尾から取っているため、11回目が 429 にならない場合は、Cloud Run での IP の取り方を見直す必要があります。

### ブラウザでの確認

`$URL` をブラウザで開き、地図が表示されることと、AI機能（レポート、詳細分析、チャット）が動くことを確かめます。

### ログの確認

うまく動かないときは、サーバーのログを確認します。

```bash
gcloud run services logs read earthquake-map --limit 50
```

`Gemini 応答 (モデル名): ◯秒` の行で、どのモデルが何秒で回答したかが分かります。

## ⑨ 費用の上限（Spend Cap）を設定する

**意味**: 予期しないアクセスの急増などで、費用が膨らむのを防ぎます。

1. [Google Cloud コンソールの「予算とアラート」](https://console.cloud.google.com/billing/budgets) を開く
2. 「予算を作成」で、対象を「このプロジェクト」と「Cloud Run」にし、種類で **spend cap** を選ぶ
3. 金額を設定する（例: 月 500 円。厳密な上限ではなく超過分も請求されるため、許容額より少し低めにする）

* Gemini を無料枠で使っている場合は、Gemini の spend cap は不要です。有料枠にした場合は、Gemini API 用にも作成してください。
* 詳しくは [`architecture.md`](architecture.md) の「コスト管理」を参照してください。

## デプロイ後の運用

| やりたいこと | 方法 |
| --- | --- |
| コードを更新した | ⑦のコマンドをもう一度実行する（新しい版に置き換わる） |
| APIキーを変えた | 下記のコマンドで新しいバージョンを登録した後、⑦を実行する |
| 一時的に止めたい | `gcloud run services delete earthquake-map`（Secret Manager とサービスアカウントは残るので、⑦で再開できる） |

APIキーを変えるときのコマンド:

```bash
read -s GEMINI_API_KEY
printf '%s' "$GEMINI_API_KEY" | gcloud secrets versions add gemini-api-key --data-file=-
```

Cloud Run はサーバーの起動時にキーを読み込むため、新しいキーを登録しただけでは、動いているサーバーには反映されません。⑦で新しい版をデプロイしてください。

## つまずきやすい点

| 症状 | 対処 |
| --- | --- |
| ⑦でビルドの権限エラーが出る | ⑥-2 の `roles/run.builder` の付与を確認する。それでも出る場合は、エラーに表示されるサービスアカウントとロールを確認し、`gcloud projects add-iam-policy-binding` で付与する |
| `/healthz` など末尾が `z` のパスが 404 になる | Cloud Run では末尾が `z` のパスが予約されていて、アプリまで届かない。このアプリの稼働確認は `/health` を使う |
| サーバーが起動せず、ログに Secret Manager の `PERMISSION_DENIED` が出る | ⑥のサービスアカウント名と、⑦の `--service-account` の値が一致しているか確認する |
| AI機能で「AIの利用上限に達しました」と出る | Gemini の無料枠の回数制限に達した。[AI Studio の Rate limit 画面](https://aistudio.google.com/rate-limit)で上限を確認する |
| プロジェクト ID が使われている | ③で別の ID にする |
