新規に記事を作成するときは以下の手順で作成してください。

## html ファイルの作成
以下の内容で articles/xxx.html を作成してください。ファイル名は既存の記事と重複していなければ何でもよいです。title タグだけ ```<title>記事名 - Cookipedia</title>``` にしてください（こうしなくても記事の表示に支障はありませんが、記事をブラウザで閲覧したときのタイトルバーに影響します）。
```html
<!DOCTYPE HTML>
<html>
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>コレスキー分解 - Cookipedia</title>
<link rel="stylesheet" type="text/css" href="../style.css">
<script src="../funcs.js"></script>
</head>
<body onload="init()">
<!--
body 要素内容
-->
</body>
</html>
```
また、記事内で数式を記述する場合は title タグの直下に以下の行も挿入してください。
```html
<script src="../mathjax-config.js" defer></script>
<script type="text/javascript" id="MathJax-script" defer
  src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-svg.js">
</script>
```

## 記事本文の記述
作成したファイルの body 要素に以下の形式で記事本文を記述してください。
```html
<div class="container">
<div id="sidebar"></div>
<main class="main">
<div id="smartphone-header"></div>
<div class="item">
<h1>コレスキー分解</h1>
<p>コレスキー分解とは、</p>
<br/>
<!--
ここに記事本文を記述してください。
-->
</div>
</main>
</div>
```
- div.container： フレックスコンテナです。この中にサイドバーとメインコンテンツを並べます。
- div#sidebar： サイドバーです。内容は自動生成するので自分で記述する必要はありません。
- main.main： メインコンテンツの外枠です。
  - div#smartphone-header： スマートフォンではサイドバーを表示しない代わりにこちらを表示します。内容は自動生成するので自分で記述する必要はありません。
  - div.item： <u>必ず h1 要素を一つだけ記述し</u> ```<h1>記事名</h1>``` としてください（記事一覧及びカテゴリページにこの記事名が参照されます）。それに続けて記事本文を記述してください。後述の記述ルールにしたがってください。

## 記事一覧及びカテゴリページへの反映
記事を完成しコミットする前に以下のスクリプトを実行してください。作成した記事が記事一覧及びカテゴリページに反映されます。記事名を変更して再実行するなどしても構いません。
```sh
./create_index.sh
```

## 記述ルール
基本的に HTML で適当に記述すればよいですが以下の機能があります。  
数式についてだけは必ずページ幅を広げない措置を取ってください。

### 参考文献
```<ol class="ref">``` を使用してください。角括弧付きの番号がふられます。
```html
<h2>参考文献</h2>
<ol class="ref">
    <li>Start Locally | PyTorch. https://pytorch.org/get-started/locally/（2022年3月26日参照）.</li>
    <li>[PyTorch] Windows10 + Pipenv で PyTorch(GPU)を導入する - Qiita.
        https://qiita.com/Haaamaaaaa/items/69b30d1dbbfcea834a9d（2022年3月26日参照）.</li>
</ol>
<br/>
```

### カテゴリ
その記事を何かしらのカテゴリに所属させたいときは、記事本文の最下部に以下のように記述してください。複数のカテゴリに所属させても構いません。新規カテゴリを作成したいときは記事の方でカテゴリ名とカテゴリページファイル名を指定すれば、スクリプト実行時にカテゴリページファイルが自動生成されます（カテゴリページファイル名は既存カテゴリと重複しないようにしてください）。
```html
<div class="categories">
<a href="../categories/category_transformer.html">Transformer</a> |
<a href="../categories/category_neurips_2021.html">NeurIPS&nbsp;2021</a>
</div>
```

### 注釈
適当な id をふって以下のように記述してください。
```html
ほげほげの公式<a class="note" href="#note1">[注釈]</a>により、

<h2>注釈</h2>
<ol class="note">
    <li id="note1">ほげほげの公式とは、</li>
</ol>
<br/>
```

### ソースコード
pre 要素に記述してください。```<pre class="python">``` でシンタクスハイライトしますが現在 python のみの対応です。
```html
<pre class="python">
import numpy as np

A = np.array([
    [  4,  12, -16],
    [ 12,  37, -43],
    [-16, -43,  98]
])
R = np.linalg.cholesky(A)
print(R)
</pre>
```

### 数式
MathJax の記法にしたがってください。必ず ```<div style="overflow: auto">``` で囲んでください（そうしないとレイアウトが崩れます）。
```html
<div style="overflow: auto">
$$
\begin{align}
&
\begin{pmatrix}
a_{1,1} & a_{1,2} & \cdots & a_{1, n} \\
a_{2,1} & a_{2,2} & \cdots & a_{2, n} \\
\vdots  &\vdots   & \ddots & \vdots \\
a_{n,1} & a_{n,2} & \cdots  & a_{n, n} \\
\end{pmatrix}
\xrightarrow[\text{Gram–Schmidt process}]{}
\begin{pmatrix}
q_{1,1} & q_{1,2} & \cdots & q_{1, n} \\
q_{2,1} & q_{2,2} & \cdots & q_{2, n} \\
\vdots  &\vdots   & \ddots & \vdots \\
q_{n,1} & q_{n,2} & \cdots  & q_{n, n} \\
\end{pmatrix}
\end{align}
$$
</div>
```