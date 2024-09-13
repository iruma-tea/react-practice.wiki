# 2. Reactの基本

## 2.1 はじめてのReact

### 2.1.1 Reactアプリの作成
Create React Appによるアプリの作成～実行の手順
- [1] プロジェクトを作成する
  - 開発の土台となる**プロジェクト**を作成する  
    コマンド： npx create-react-app my-react
- [2] アプリを実行する
  - プロジェクトのカレントディレクトリで以下のコマンドを実行する
    コマンド: npm start
#### ◇ manifest.jsonについて
/publicフォルダー配下にある**manifest.json**は、Webページをネイティブアプリとして利用する際に、    
スマホのホーム画面などに表示するアイコンやタイトル、起動時の見た目などを指定するための設定ファイルである。     
詳細は以下のページを合わせて参照してみるとよいでしょう。

[ウェブアプリマニュフェスト](https://developer.mozilla.org/ja/docs/Web/Manifest)

### 2.1.2 補足：Npm Scripts
npm startコマンドの実体は、package.jsonで定義されたショートカットコマンドです。**Npm Scripts**とも呼びます。    

```JSON
// package.json(抜粋)
[
  "scripts": {
    "start": "react-scripts start",
    "build": "react-scripts build",
    "test": "react-scripts test",
    "eject": "react-scripts eject",
    "storybook": "storybook dev -p 6006",
    "build-storybook": "storybook build",
    "cy:open": "cypress open",
    "cy:run": "cypress run --browser chrome"
  },
]
```
Create React Appでは以下のようなコマンドが用意されている。    
![npmコマンド](https://github.com/iruma-tea/react-practice/wiki/assets/02-Chapter02/create_react_app_npm_cmd.png)   


#### ◇ npm run build コマンド
アプリをビルドし本番環境にデプロイ(配置)するためのファイル一式を作成するのが、npm run buildコマンドの役割です。    
コマンドを実行すると./buildフォルダーにビルド済みのファイルが生成されるので、その配下のファイルを丸ごと公開フォルダー    
(Apache HTTPサーバーであれば/htdocsフォルダー)に配置すれば、アプリを実行できる。    

#### ◇ npm run eject コマンド



## 2.2 サンプルアプリの内容を確認する

## 2.3 JSXの基本