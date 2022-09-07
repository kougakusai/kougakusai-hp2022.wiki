本章では開発作業の流れについて説明します。

## Issue を確認する

Issue を確認します。

このとき、 Project のステータスが`ToDo`になっている Issue が未着手の Issue です。
ただし、他の開発者が assign されている場合はその人が処理する予定であると考えられるため、本人に確認しましょう。

また、 Issue にマイルストーンが指定されている場合があります。
マイルストーンが指定されている Issue はその期限が迫っているものを優先して処理してください。

## Issue のステータスを変更する

処理する Issue が決まったら、そのステータスを`In Progress`にします。
Projects のカンバン画面で Issue をドラッグ & ドロップするか、 Issue 画面でステータスをクリックして変更してください。

また、 Issue を自分自身に assign してください。

## 作業する

`feature`ブランチを切り、作業を行います。

`feature`ブランチは`develop`ブランチから派生させます。
派生させる時には必ず`develop`ブランチを最新の状態に更新してください。
また、`feature`ブランチの名前は`feature/[Issue 番号]`としてください。

```
$ git switch develop
$ git pull
$ git switch -c feature/#999
```

ソースコードは[[ディレクトリ構成|Directory Structure]]に従って配置してください。

Storybook やテストは難しければ省略して構いません。

## Pull Request を発行する

作業が完了したら、`feature`ブランチを push します。

```
$ git push -u origin feature/#999
```

`feature`ブランチを push した後、`develop`ブランチへ Pull Request を発行します。

Pull Request を発行する際は [Closing Keyword](https://docs.github.com/ja/issues/tracking-your-work-with-issues/linking-a-pull-request-to-an-issue) で Issue を関連付けてください。
例：`close #999`

また、 review request も行い、指摘事項があれば対応してください。