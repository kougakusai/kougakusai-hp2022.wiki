本章では、開発中に使用する`npm scripts`について説明します。

## `yarn dev`

Next.js を development モードで起動します。簡単な動作確認に利用します。

## `yarn start`

Next.js を production モードで起動します。より本番環境に近い状態での動作確認に利用します。

## `yarn export`

アプリケーションを HTML などの静的ファイルに出力します。

成果物は`/out`ディレクトリに出力されます。

## `yarn fix`

ESLint と Prettier を実行します。

VSCode で拡張機能をインストールして開発している場合は自動実行されるため手動で実行する必要はありません。

## `yarn storybook`

Storybook を起動します。