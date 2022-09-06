本章では、プロジェクトのディレクトリ構成について説明します。
なお、リポジトリの root ディレクトリを `/`と表記します。

## `/out`

`next export`でビルド成果物が吐き出されるディレクトリです。
本番環境にはこのディレクトリの内容物をデプロイします。

## `/public`

画像などの静的アセットを配置するディレクトリです。

## `/src`

ソースコードを配置するディレクトリです。

## `/src/components`

コンポーネントの実装を配置するディレクトリです。

## `/src/pages`

ブラウザで表示されるページに対応するコードが配置されるディレクトリです。

Next.js のルーティング規則に従いますので、詳細は Next.js のドキュメントをご覧ください。

## `/src/stories`

`/src/components`に配置できない`*.stories.tsx`ファイルを配置するディレクトリです。

## `/src/styles`

CSS を配置するディレクトリです。

## `/src/components`以下の構成

`/src/components`以下は、`/src/components/[コンポーネント名]`または`src/components/[グループ名]`になります。

そして、`/src/components/[コンポーネント名]`または`src/components/[グループ名]`以下には次のようなファイルを配置します。

* `index.ts`: `[コンポーネント名].tsx`から`export`されたものをそのまま`export`します。
* `[コンポーネント名].tsx`: コンポーネントを実装します。
* `[コンポーネント名].stories.tsx`: コンポーネントの story を記述します。

`/src/components/[コンポーネント名]`には上記のファイルをそれぞれ1つ配置します。
`src/components/[グループ名]`には、`index.ts`を1つ配置し、その他のファイルをコンポーネントごとに1つずつ配置します。

例えば、`Button`グループの`LargeButton`、`SmallButton`が存在する場合、ディレクトリ構成は以下のようになります。
```
/
└ src
   └ components
     └ Button
       ├ index.ts
       ├ LargeButton.tsx
       ├ LargeButton.stories.tsx
       ├ SmallButton.tsx
       └ SmallButton.stories.tsx
```