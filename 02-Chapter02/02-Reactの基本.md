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
npm run ejectコマンドは、Create React Appを構成するwebpack/Babelの設定をカスタマイズするためのコマンドです。     
/config,/scriptsフォルダーに標準の設定ファイルを出力するので、これを編集する。     
一般的には、標準の設定で事足りるので、あまり利用する機会はない上級者向けのコマンドです。     

## 2.2 サンプルアプリの内容を確認する
アプリを構成するコアとなるファイルを読み解いてみます。    
その過程で、Reactの基本的な構文を学ぶ。    

![サンプルアプリの起動](https://github.com/iruma-tea/react-practice/wiki/assets/02-Chapter02/sample_react_app.png)

複数のファイルが絡み合っているので難しいそうに見えるが、ほとんどファイルは定型的な記述ですむので、    
コンポーネントに相当するコード(図ではApp.js) + α程度です。     
ここで注目すべきは、index.html → index.js → App.jsのラインです。

### 2.2.1 メインページの準備 - index.html
index.htmlは、ブラウザーからアクセスする際の基点となるファイルです。    
/publicフォルダーに配置される。   

![index.html(抜粋)](https://github.com/iruma-tea/react-practice/wiki/assets/02-Chapter02/index.html.png)    

ここで注目する点は①のみ。   
①はあとで、Reactアプリ(コンポーネント)の実行結果を反映するための領域です。「id="root"」となっていることだけ覚えておくこと。     
一般的には、Reactアプリはこの要素を基点にとして開始されるので、**ルート要素**と呼ばれることもあります。    
そのほか、**特にライブラリをインポートするための\<script\>要素は存在しない点に注目。**   
\<script\>要素はバンドルによって生成された.jsファイルの名前に基づいて、webpackが後から.htmlファイルに反映してくれるからです。

### 2.2.2 アプリを起動するためのエントリーポイント - index.js
index.jsはReactアプリを実行する際に最初に呼び出されるファイル(エントリーポイント)です。    
/srcフォルダーの直下に配置されている。

![index.jsの前半](https://github.com/iruma-tea/react-practice/wiki/assets/02-Chapter02/index.js_1.png)
![index.jsの後半](https://github.com/iruma-tea/react-practice/wiki/assets/02-Chapter02/index.js_2.png)

①～③までは、アプリを動作するためのライブラリをインポートしている。    
①がReact本体を意味するライブラリ、②はアプリ固有のコードです。import命令は.jsファイルだけではなく、.cssファイルまでインポートされる点に注目。
③、⑤はパフォーマンス監視を有効にするコードです。既定ではなにもしませんが、⑤を以下のように書き換えると、     
開発者ツールのコンソールにパフォーマンス監視の情報をロギングできるようになる。    
```JavaScript
reportWebVitals(console.log);
```
そして、④がアプリの本体です。createRootメソッドでReactアプリを埋め込むべきルート要素を特定する。    

```JavaScript
[構文] createRootメソッド
createRoot(container [,options])

container: Reactアプリの埋め込み先(要素オブジェクト)
options: 動作オプション
```

Reactルートを取得できたら、そのrenderメソッドでコンポーネントを実行&ページに反映させる。    
この例であれば、     

**\<React.StrictMode\>(正しくは、その配下の\<App\>)コンポーネントを実行し、その結果を「id="root"」である要素に描画しなさい。**

## 2.3 JSXの基