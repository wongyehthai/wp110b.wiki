#CSS
## CSS 是什麽？
階層式樣式表（英語：Cascading Style Sheets，缩写：CSS；又称串樣式列表、级联样式表、串接样式表、阶层式样式表）是一种用来为结构化文档（如HTML文档或XML应用）添加样式（字体、间距和颜色等）的计算机语言，由W3C定义和维护，可以寫在style裏面，也可以另外寫在css檔裏后再link過來。

## 背景的屬性設置
```
* background-color - background-color: #ffffff，rgb（255，255，255），red……
* background-image - background-image: url("img_tree.png")……
* background-repeat - no-repeat，repeat，x-repeat……
* background-attachment - background-attachment: local, local, scroll, scroll;
* background-position - background-position: bottom 10px right 20px;
```
## 在HTML中引入CSS的方式
### 直接在HTML標籤中的style屬性中添加CSS。
```
<!DOCTYPE html>
<html>
<head>
<title>網頁標題</title>
</head>
<body>

<h1>標題<h1>

<div style="background-color:red">
<p>文字</p>
</div>

</body>
</html>
```
[內聯方式網頁範例](https://dallas145.github.io/wp110b/homework/example/ex2.html)
### 在HTML頭部中的<style>標籤下寫CSS代碼。
```
<!DOCTYPE html>
<html>
<head>
<style>
body {
background-color:black;
}

h1 {
text-align: center;
color:white;
}

p {
text-align: left;
color:white;
}
</style>
<title>網頁標題</title>
</head>
<body>

<h1>標題<h1>
<p>文字</p>

</body>
</html>
```
[嵌入方式網頁範例](https://dallas145.github.io/wp110b/homework/example/ex1.html)
### 使用HTML頭部的<head>標籤引入外部的CSS檔案。
```
<!DOCTYPE html>
<html>
<head>
<link rel="stylesheet" type="text/css" href="ex.css">
<title>網頁標題</title>
</head>
<body>

<h1>標題<h1>

<p>文字</p>

</body>
</html>
```
[外部連結CSS網頁範例](https://dallas145.github.io/wp110b/homework/example/ex3.html)
### 使用CSS規則引入外部CSS檔案
```
<!DOCTYPE html>
<html>
<head>
<style>
@import url(ex.css);
</style>>
<title>網頁標題</title>
</head>
<body>

<h1>標題<h1>

<p>文字</p>

</body>
</html>
```
[導入CSS網頁範例](https://dallas145.github.io/wp110b/homework/example/ex4.html)<hr>




參考1—— https://www.w3schools.com/css/default.asp<br>
參考2—— https://www.runoob.com/css/css-tutorial.html