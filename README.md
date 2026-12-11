# tennis-court-check

相模原市の施設予約システム（さがみはらネットワークシステム）で、淵野辺公園・鹿沼公園のテニスコートの空きを GitHub Actions で確認し、新しい空きが出たら Gmail で知らせます。ログインも予約もしません。

- 確認する枠：土・日・祝日の 8:30〜16:30
- 確認の間隔：5分ごと（予約システムが使える日本時間 5時〜24時のあいだ）
- 期間：明日から、随時予約を受け付けている月の末日まで（毎月13日 8:00 に2か月後の月が加わります）

## しくみ

GitHub の定期実行（schedule）は取りこぼしが多いため、使っていません。外部のタイマー（[cron-job.org](https://cron-job.org/)）が5分ごとに GitHub の API を呼び、ワークフロー「テニスコート空き確認」を起動します。日本時間 0時〜5時に起動された場合は、何もせずに終了します。

## 最初に必要な設定

### 1. メール送信用の Secrets

リポジトリの「Settings」→「Secrets and variables」→「Actions」→「New repository secret」で、次の2つを登録します。

| 名前 | 値 |
|---|---|
| `GMAIL_ADDRESS` | 送信に使う Gmail アドレス（通知もこのアドレスに届きます） |
| `GMAIL_APP_PASSWORD` | Google アカウントで作ったアプリ パスワード（16文字） |

別のアドレスで受け取りたいときは、`MAIL_TO` も登録します。

### 2. 起動用のトークン

GitHub の「Settings」→「Developer settings」→「Personal access tokens」→「Fine-grained tokens」で、次の内容のトークンを作ります。

- Repository access：「Only select repositories」でこのリポジトリだけを選ぶ
- Permissions：Repository permissions の「Actions」を「Read and write」にする

### 3. cron-job.org のジョブ

| 項目 | 値 |
|---|---|
| URL | `https://api.github.com/repos/ogawa-masaya/tennis-court-check/actions/workflows/tennis.yml/dispatches` |
| 実行間隔 | 5分ごと |
| Request method | `POST` |
| Headers | `Authorization`: `Bearer （2 で作ったトークン）`<br>`Accept`: `application/vnd.github+json`<br>`Content-Type`: `application/json` |
| Request body | `{"ref":"main"}` |

## 試す・止める

- 試す：「Actions」→「テニスコート空き確認」→「Run workflow」で、mode を `test` にして実行します。空きがなくてもテストメールが1通届きます。
- 止める：cron-job.org でジョブを無効にします。

起動用のトークンの有効期限が切れると、起動できなくなります。そのときはトークンを作り直して、cron-job.org の `Authorization` を書き換えてください。
