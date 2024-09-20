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

![コンポーネントはタグとして呼び出す](https://github.com/iruma-tea/react-practice/wiki/assets/02-Chapter02/component_tag_called.png)   

この際、タグ文字列がクォートで括られていない点にも注目です。つまり、引数に渡されているのは、文字列ではありません。     
これが、Reactアプリの特徴的な構文であるJSXです。    
JSXは、Meta(旧Facebook)が開発したJavaScriptの拡張構文で、JavaScriptのコードにタグ構造を埋め込むためのしくみです。    

**Reactではテンプレートを表すためにJSXを利用する**とだけ覚える。    
ちなみに、見た目はタグ文字列ですが、あくまで実態はreact.element型のオブジェクト---**React要素です。**    

### 2.2.3 補足: Strictモード
renderメソッドは以下のように表しても、ほとんど同じ意味です。    
```JavaScript
root.render(<App />);
```

\<React.StrictMode\>要素で\<App\>要素を括っているのは、Reactアプリを**Strictモード(厳密モード)**で実行しなさいという意味です。   
Strictモードでは、配下のアプリが「べからず」なコードを用いている場合に警告を発してくれます。    
具体的には、以下のような問題の特定に役立ちます。     
- 安全でないライフサイクルの利用
- レガシーなref API、context APIの利用
- 非推奨なfindDOMNodeメソッドの利用 など

ちなみに、Strictモードは開発モードでのみ動作する。本番ビルドには影響を与えないので、まずは、Reactアプリの最上位で、    
無条件に有効にしておくことをお勧めする。     

### 2.2.4 ページを構成するUI部品 - App.js
Reactアプリは一つ以上のコンポーネントの集合体です。当面はひとつのページでひとつのコンポーネントが含まれるシンプルなアプリを    
扱っていきますが、実際には複数のコンポーネントを組み合わせて、ページを構成していくのが一般的です。    

![Reactアプリはコンポーネントの集合体](https://github.com/iruma-tea/react-practice/wiki/assets/02-Chapter02/ACollectionOfComponents.png)

初期状態で用意されているサンプルは、Appコンポーネントひとつだけで構成されるアプリです。    

![App.js](https://github.com/iruma-tea/react-practice/wiki/assets/02-Chapter02/App.js_1.png)    
![App.js](https://github.com/iruma-tea/react-practice/wiki/assets/02-Chapter02/App.js_2.png)   

コンポーネントを定義すると言っても特別なことはなく、標準的なJavaScriptの関数を準備するだけである。     
ただし、以下の条件に従うこと。

- ① 関数名はパスカルケース(PascalCase=単語の頭文字は大文字)であること
  - 関数名はAppとなっているが、例えばappのようなキャメルケース(camelCase=先頭小文字、単語の区切りだけが大文字)の名前は、HTMLの標準のタグと区別できないため、正しく解釈されない。
- ② ～ ④ の戻り値はReact要素であること
  - 関数の戻り値は、コンポーネントによる出力(React要素)です(②)です。コンポーネントで利用するスタイルシート/画像は、あらかじめインポートしておく(③)。例えば静的にインポートされた画像であれば、そのまま、{logo}のように埋め込みます。
- ⑤ 関数をエクスポートすること
  - 当然ながら、定義したコンポーネント関数はindex.jsなど他のモジュール(ファイル)から呼び出せなければならないので、最後はexport命令でエクスポート宣言しておきましょう。
  - 関数定義とは別にエクスポート宣言していますが、もちろん以下のように定義時にまとめてエクスポート宣言しても構わない。
  ```JavaScript
  export default function App() { ... }
  ```

### 2.2.5 補足：アプリを再描画する
アプリからの描画は(当然)起動時に一度行って終わり、というものではありません。ユーザーからの入力をはじめ、    
何かしらの状態変化に応じて、何度も再描画を繰り返すのが一般的である。    
コンポーネントの再描画について、ここではsetInterval関数で、root.renderメソッドを繰り返し呼び出すようにしてみましょう。     
初期状態で用意されているサンプルのindex.jsを以下のように書き返る。    

```JavaScript
// index.js
setInterval(() => {
  root.render(
    <p>現在時刻：{(new Date()).toLocaleString()}</p>
  );
}, 1000);
```

#### 仮想DOM
Reactでは、アプリの状態が何かしら変化したときに、実際のDOMではなく、まず、仮想DOMを操作する。**仮想DOM(Virtual DOM)**   
とは、言うならばメモリ上に置かれたDOMのコピーです。そして、真に変更された最終的な結果(差分)だけを、適切なタイミングで実際のDOMに書き換える分けです。       

![仮想DOM](https://github.com/iruma-tea/react-practice/wiki/assets/02-Chapter02/VirtualDom.png)

DOMの操作は一般的にオーバーヘッドの大きな処理ですが、これによって更新の範囲も頻度も最小限に抑えられるので、    
パフォーマンスを改善できる。仮想DOMは、Reactに限らず代表的なJavaScriptフレームワークで導入されている概念なので、    
ぜひキーワードだけでも覚えておくと良いでしょう。

### 2.2.6 関数コンポーネントとクラスコンポーネント
Reactでコンポーネントを定義する場合、大きく以下の2つのアプローチがある。    
- 関数コンポーネント(Functional component): 関数として定義
- クラスコンポーネント(Class component): class構文で定義

◇ 関数コンポーネント    
![関数コンポーネント](https://github.com/iruma-tea/react-practice/wiki/assets/02-Chapter02/app_function_component.png)    
◇ クラスコンポーネント   
![クラスコンポーネント1](https://github.com/iruma-tea/react-practice/wiki/assets/02-Chapter02/app_class_component_1.png)    
![クラスコンポーネント2](https://github.com/iruma-tea/react-practice/wiki/assets/02-Chapter02/app_class_component_2.png)    

クラスコンポーネントを定義するための条件は、以下の通りです。
- ① React.Componentクラスを継承する
- ② renderメソッドで出力(React要素)を返す。

#### ◇ 関数構文かクラス構文か
現在はよりシンプルに記述できる関数構文を利用すべきです。    
以前のReactでは、関数コンポーネントは以下のような機能を利用できませんでした。     
- Stateの管理
- ライフサイクルメソッドの定義

React16.8で**フック(Hooks)**と呼ばれるしくみが追加されたことで、制約の大部分が解消された。    
公式ドキュメントでも     
[クラスは人間と機械の両方を混乱させる](https://ja.legacy.reactjs.org/docs/hooks-intro.html#classes-confuse-both-people-and-machines)
とクラス構文のデメリットが列挙されており、React本家としても、リソースの主軸を関数構文に傾けている。    
周辺のドキュメントを見渡しても、すでに関数構文が主流となっており、関数構文を利用したほうが情報も得やすいはずです。    


## 2.3 JSXの基本
Reactアプリからの出力はJSX式で表すのが基本です。コンポーネント開発を学ぶことがReactアプリを学ぶことだとするならば、    
コンポーネント開発の第一歩はJSXを学ぶことといえるでしょう。

### 2.3.1 JSXのルール
JSXとは、**JavaScriptのコード内にHTMLさながらのタグを埋め込む** ための仕組みです。   
ただし、「さながら」とあるように、JSXで書かれたタグは、厳密にHTMLのそれと対価ではない。    
JSX文法の中でもHTMLとは異なる点をまとめておきます。

#### 唯一のルート要素を持つ
複数の要素を列挙することはできません。よって、例えば以下のようなコードは不可です。   
```JavaScript
// index.js
root.render(
  <p>こんにちは、世界！</p>
  <p>はじめまして、React!!</p>
);
```
このような場合には、テンプレート全体を\<div\>などの要素で括ってください。
```JavaScript
root.render(
  <div>
    <p>こんにちは、世界！</p>
    <p>はじめまして、React!!</p>
  </div>
);
```
アプリ側の都合でタグの階層を増やすことにためらいがあるならば、ダミーの要素として、    
\<React.Fragment\>要素を利用しても構わない。\<React.Fragment\>要素は、あくまで複数の要素を束ねるだけの要素なので、    
最終的には出力には含まれない。    
```JavaScript
root.render(
  <React.Fragment>
    <p>こんにちは、世界!</p>
    <p>はじめまして、React!!</p>
  </React.Fragment>
);
```
\<React.Fragment\>要素の省略形として\<\>～\</\>を利用しても構わない。よく見かける書き方のため、     
以降の記述は省略系を優先して利用していきます。
```JavaScript
root.render(
  <>
    <p>こんにちは、世界！</p>
    <p>はじめまして、React!!</p>
  </>
);
```

#### ◇ 空要素は「～ />」で終える
XML/XHTMLに馴染んだ人であれば、お馴染みの記法です。子要素を持たない空要素は、末尾を「～ />」で表す。    

```JavaScript
×   const tag = <img src="{image}">
〇  const tag = <img src="{image}" />
```

#### ◇ 名前の異なる属性がある
JSXはあくまでもJavaScriptの拡張構文です。よって、JavaScriptの予約語であるfor/classなどは利用できない。     
変わりに、htmlFor/classNameを使用する。また、HTMLでtabindexなどの複数の単語で構成される属性は、     
JSXでは、tabIndexのようにキャメルケース(camelCase)で表す。

```JavaScript
const input = (
  <div className="field">
    <label htmlFor="title">書名</label>
    <input id="title" tabIndex="2" />
  </div>
);
```

Reactで利用できる属性については、以下にまとめる。標準的な属性はほぼ完全にサポートされていることが、     
見て取れるでしょう。

![属性1](https://github.com/iruma-tea/react-practice/wiki/assets/02-Chapter02/attributes_1.png) 
![属性2](https://github.com/iruma-tea/react-practice/wiki/assets/02-Chapter02/attributes_2.png)

その値、value, checked/selected, styleなどの利用にあたってJSXの固有のルールを持つものもある。     

#### ◇ JSXのコメント構文は3種類
JSXで利用できるコメントは、「//」「/* ～ */」「{/* */}」の3種類です。

```JavaScript
const tag = (
  // コメントです。(JSX式内でないのでOK)
  <ul>
    {/* コメントです。 */}
    <li // タグ内はOK
    >React</li>
    <li /*　
    これも大丈夫
    */>Vue.js</li>
    // 子要素での「//」「/*～*/」はダメ
    <li>Angular</li>
  </ul>
);
```

#### (Note)　コンバーターの活用
JSXの文法は難しいものではないが、それでも既存のマークアップをJSX化するのは面倒ですし、    
なにより間違いの元です。対象となるマークアップが大量にあるときは、以下のようなコンバーターのお世話になるのも手です。    
左のペインにHTMLを入力することで、リアルタイムに変換済みのJSXが表示される。

- [Transform](https://transform.tools/html-to-jsx)

### 2.3.2 JSXにJavaScript式を埋め込む - {...} 構文
JSX式には、{...}の形式で任意のJavaScript式を埋め込むことも可能です。

```JavaScript
const name = "鈴木";
root.render = (
  <p>こんにちは、{name}です！</p>
);
```

任意の、ということは、例えば演算子、関数/メソッド呼び出しを伴う式も可能。    
ただし、テンプレートとしての見た目は悪化するので、複雑な式を{...}で埋め込むのは極力避けるべきです。    
(ユーザー定義関数、または、別コンポーネントとして切り出してください。)

#### ◇ {...}構文では式はエスケープ処理される     
テンプレートでの文字列埋め込みは、初歩的な脆弱性の一因となる可能性があります。    
例えば、ユーザーが入力した文字列をそのまま表示するようなアプリがあったとします。そのアプリに対して、     
ユーザーがスクリプトを混入させたら、アプリ上では任意のコードを実行できることになってしまう。    

![XSS](https://github.com/iruma-tea/react-practice/wiki/assets/02-Chapter02/XSS.png)    

これは、クロスサイトスクリプティング(XSS)と呼ばれる脆弱性の、ごく簡単な例です。     
しかし、React(JSX)では式によるテキストの埋め込みにも、セキュリティ的な配慮がなされている。     

```JavaScript
// JSX式ではなく、ただの文字列リテラル
const content = `<h3>WINGSプロジェクト</h3>
<img src="https://wings.msn.to/image/wings.jpg" />`;
root.render = (
  <p>{content}</p>
);
```

![エスケープ](https://github.com/iruma-tea/react-practice/wiki/assets/02-Chapter02/escape.png)

文字列を埋め込む際に内部的にエスケープ処理されて、(タグではなく)単なる文字列としてページに反映されるのです。    
これによって、意図しないコードの混入を未然に防ぐ。     
もっとも、時として動的にHTML文字列を生成し、ページに反映させたいというケースもあるかもしれない。    
これは以下のように書き換えることで、HTML文字列として処理される。

```JavaScript
<p dangerouslySetInnerHTML={{__html: content}}></p>
```

#### ◇ 実体参照の埋め込みに注意
文字リテラルに含まれる実体参照(&...)もJSX式上では意図したように解釈されない。

```JavaScript
root.render(
  <div>{`Tom &amp; Jerry`}</div>
);
```
{...}配下は式はエスケープ処理されるので、「&amp;」は暗黙的に「&amp; amp;」となり、ブラウザ上では「&amp;」となるわけです。    
以下のように{...}配下の式にしなければ、意図したとおり「&」が表示されます。    

```HTML
<div>Tom &amp; Jerry</div>
```

どうしても{...}で実体参照に相当する文字を表したい場合は、以下のような方法がある。

```JavaScript
<div>{`Tom \u0026 Jerry`}</div>
<div>{`Tom ${String.fromCodePoint(38) Jerry}`}</div>
<div dangerouslySetInnerHTML={{__html: 'Tom &amp; Jerry'}}></div>
```

#### 注意：ブール値、undefined/nullは無視される
{...}構文でのtrue/false、undefined/null値はすべて無視される(=出力されない)点に注意してください。     
例えば、以下の例では、①を除いてなにも表示されない。

```JavaScript
root.render(
  <ul>
    <li>{true}</li>
    <li>{false}</li>
    <li>{undefined}</li>
    <li>{null}</li>
    <li>{0}</li> --- ①
  </ul>
);

// 非表示の型を表示するならば、以下のようにString関数で文字列化してください。
<li>{String(true)}</li>
```

### 2.3.3 {...}構文で属性値を設定する
{...}構文は、属性値に対しても指定できる。例えば以下の通りです。

```JavaScript
const dest = 'https://ja.react.dev';

root.render(
  <a href={dest}>React本家サイト</a>
);
```
記述そのものはすごくシンプルですが、注意すべき点もあります。    

#### (1) 属性値はクォートで括らない
```JavaScript
<a href="{dest}">React本家サイト</a>
↓ 結果
<a href="{dest}">React本家サイト</a>

<a href="{dest}/docs">React本家サイト</a>
↓ 結果
<a href="{dest}/docs">React本家サイト</a>

root.render(
  <a href="{dest + '/docs'}">React本家サイト</a>
);
```

#### (2) 複数の属性をまとめて設定する
あらかじめ「属性名：値,....」形式のオブジェクトが用意されている場合、これを個々の属性に割り当てるのは面倒。    

```JavaScript
// あまりよくない例
const attrs = {
  href: 'https://wings.msn.to/',
  download: false,
  target: '_brank',
  rel: 'help'
};

root.render(
  <a href={attrs.href} donwload={attrs.download} target={attrs.target} rel={attrs.rel}>サポートサイトへ</a>
);

// 上記のような状況では、スプレッド構文を用いることで、オブジェクトを個々の属性に展開できます。
root.render(
  <a {...attrs}>サポートサイトへ</a>
);
```

#### (3) 属性値の規定値はtrue
属性値の値部分が省略された場合、その値はtrueとみなされる。    
以下のコードはいずれも、等価です。    

```JavaScript
<a href="index.html" download>トップへ</a>
<a href="index.html" download={true}>トップへ</a>
```

### 2.3.4 スタイルシートを設定する - style属性
{...}構文では式の値は文字列として渡すのが一般的ですが、style属性だけは例外です。    
例えば以下のような文字列での指定は不可です。    

```JavaScript
const props = 'color: White; background-color: Blue; padding: 3px';

root.render(
  <p style={props}>WINGSプロジェクト</p>
);
```
代わりに、「プロパティ名: 値, ...」のオブジェクト形式で指定する。    
```JavaScript
const props = {
  color: 'white',
  backgroundColor: 'Blue',
  padding: 3
};
```
オブジェクトリテラルとする際に、留意すべき点は以下の通りです。   

#### ① 名前はキャメルケース(camelCase)
オブジェクトリテラルでは、ハイフン形式の名前はキャメルケース(camelCase)記法とします。    
(ここではbackground-colorをbackgroundColorとしています。)　あるいはハイフン形式のままとしたいならば、     
以下のように名前をクォートで括っても構いません。

```JavaScript
const props = {
  color: 'white',
  'background-color': 'Blue',
  padding: 3
};
```

#### ② 数値の単位はpxが規定
Reactでは、数値を受け取るプロパティに対して、暗黙的に単位「px」を付与します。    
なお、「px」で補完される対象は限定されています。具体的には以下の数値プロパティは補完の**対象外**です。   

![単位補完の対象とならないスタイルプロパティ](https://github.com/iruma-tea/react-practice/wiki/assets/02-Chapter02/properties_not_included_ in_completion.png)

#### 注意：スタイルの指定はclassName属性が基本
スタイルを指定するためにstyle属性を用いるのは望ましくありません。    
JavaScriptのコード(テンプレート)の中にスタイル情報が混在してしまうからです。    
スタイルを修正するために、スタイルとコードを双方を見なければならないのは、望ましい状態ではありません。    

![style属性の問題点](https://github.com/iruma-tea/react-practice/wiki/assets/02-Chapter02/style_problem.png)

style属性はあくまで手軽なスタイル操作の手段と割り切り、一般的には以下のコードのようにclassName属性を利用してください。    

```JavaScript
// index.js

import './chap02/class.css';
...中略...

root.redner(
  <p className="hoge">WINGSプロジェクト</p>
);
```
```CSS
/* class.css */
hoge {
  color: white;
  background-color: Blue;
  padding: 3px;
}
```

### 2.3.5 JSX式の実体を理解する
JSXはJavaScriptの拡張構文です。実行に際しては、JavaScript本来のコード - React.createElementメソッドに変換される。

```JavaScript
[構文] createElementメソッド
createElement(tag[,props[, ...children]])

tag: タグ名
props: 属性([名前:値,...]形式)
children: 子要素群(可変長配列)
```

![createElementメソッド](https://github.com/iruma-tea/react-practice/wiki/assets/02-Chapter02/createElement.png)