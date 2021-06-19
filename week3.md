<h1>CSS Introduction(CSS介紹):</h1>
CSS 用於定義網頁的樣式，包括不同設備和屏幕尺寸的設計、佈局和顯示變化。

```html

<!DOCTYPE html>
<html>
<head>
<style>
body {
  background-color: lightblue;
}

h1 {
  color: white;
  text-align: center;
}

p {
  font-family: verdana;
  font-size: 20px;
}
</style>
</head>
<body>

<h1>My First CSS Example</h1>
<p>This is a paragraph.</p>

</body>
</html>

```
<h2>How To Add CSS(如何加入CSS):</h2>
External CSS(由外部加入CSS):

```html

<!DOCTYPE html>
<html>
<head>
<link rel="stylesheet" href="mystyle.css">
</head>
<body>

<h1>This is a heading</h1>
<p>This is a paragraph.</p>

</body>
</html>
Internal CSS(由內部加入CSS):
<!DOCTYPE html>
<html>
<head>
<style>
body {
  background-color: linen;
}

h1 {
  color: maroon;
  margin-left: 40px;
} 
</style>
</head>
<body>

<h1>This is a heading</h1>
<p>This is a paragraph.</p>

</body>
</html>
Inline CSS(行內加入CSS):
<!DOCTYPE html>
<html>
<body>

<h1 style="color:blue;text-align:center;">This is a heading</h1>
<p style="color:red;">This is a paragraph.</p>

</body>
</html>

```

<h2>CSS Comments(CSS註解):</h2>

```html

/* This is a single-line comment */
p {
  color: red;
}

```

<h2>CSS Margins:</h2>

```html

<!DOCTYPE html>
<html>
<head>
<style>
div {
  border: 1px solid black;
  margin-top: 100px;
  margin-bottom: 100px;
  margin-right: 150px;
  margin-left: 80px;
  background-color: lightblue;
}
</style>
</head>
<body>

<h2>Using individual margin properties</h2>

<div>This div element has a top margin of 100px, a right margin of 150px, a bottom margin of 100px, and a left margin of 80px.</div>

</body>
</html>

```

<h2>CSS Padding:</h2>

```html

<!DOCTYPE html>
<html>
<head>
<style>
div {
  border: 1px solid black;
  background-color: lightblue;
  padding-top: 50px;
  padding-right: 30px;
  padding-bottom: 50px;
  padding-left: 80px;
}
</style>
</head>
<body>

<h2>Using individual padding properties</h2>

<div>This div element has a top padding of 50px, a right padding of 30px, a bottom padding of 50px, and a left padding of 80px.</div>

</body>
</html>

```

<h2>CSS Lists:</h2>

```html

<!DOCTYPE html>
<html>
<head>
<style>
ul.a {
  list-style-type: circle;
}

ul.b {
  list-style-type: square;
}

ol.c {
  list-style-type: upper-roman;
}

ol.d {
  list-style-type: lower-alpha;
}
</style>
</head>
<body>

<h2>Lists</h2>
<p>Example of unordered lists:</p>
<ul class="a">
  <li>Coffee</li>
  <li>Tea</li>
  <li>Coca Cola</li>
</ul>

<ul class="b">
  <li>Coffee</li>
  <li>Tea</li>
  <li>Coca Cola</li>
</ul>

<p>Example of ordered lists:</p>
<ol class="c">
  <li>Coffee</li>
  <li>Tea</li>
  <li>Coca Cola</li>
</ol>

<ol class="d">
  <li>Coffee</li>
  <li>Tea</li>
  <li>Coca Cola</li>
</ol>

</body>
</html>

```

<h2>代表他的id</h2>

.代表他使用class

p1{ color:blue; font-size:30px; } /可以格式化他的輸出/

#可以多個一起套用 h1 h2 h3{ text-align:center; font-size:40px; }

這是html的註解
/* ....... */ 這是css的註解

background-repeat:no-repeat;設定背景圖案不自己重複

#用文字設定 段落顏色

```html

<h1 style="color:Tomato;">Hello World</h1>
<p style="color:DodgerBlue;">Sea...</p>
<p style="color:MediumSeaGreen;">Man...</p>

```

border有三種設定可以設置 分別是 1-框線粗細 線段性質 跟顏色

```html

<!DOCTYPE html>
<html>
<body>

<h1 style="border: 2px solid Tomato;">Hello World</h1>

<h1 style="border: 2px solid DodgerBlue;">Hello World</h1>

<h1 style="border: 2px solid Violet;">Hello World</h1>

</body>
</html>

```

#放置背景圖片

```html

body {
  background-image: url("paper.gif");
}
p1{ text-decoration : 設定文字樣式 }

```

---

[home](https://github.com/Sakura01210/wp109b/wiki)