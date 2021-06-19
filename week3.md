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
