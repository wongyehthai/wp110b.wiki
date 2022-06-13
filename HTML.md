# HTML
## 標題
```
<h1>標題lv1</h1>
<h2>標題lv2</h2>
<h3>標題lv3</h3>
```
### EX:
<h1>標題lv1</h1>
<h2>標題lv2</h2>
<h3>標題lv3</h3>

## 植入鏈接

```
<a href="https://www.youtube.com/watch?v=dQw4w9WgXcQ">Youtube</a>
```
### EX:
<a href="https://www.youtube.com/watch?v=dQw4w9WgXcQ">Youtube</a>

## 圖片

```
<img src="圖片.jpg" alt="該圖片連結" width="100" height="200">
```
**<img>為圖片標籤，其中源文件 ( src)、替代文本 ( alt)、 width和height作為屬性來使用。**<br>

## 換行 水平綫 注釋

```
我<br><!-- 換行 -->
是<hr>誰<br><!--水平綫也能達到分行的效果-->
<!-- 註釋 -->
```
### Ex:
我<br><!-- 換行 -->
是<hr>誰？<br><!-- 水平綫也能達到分行的效果 -->
<!-- 註釋 -->

## 字體
```
<b>加粗</b>
<i>斜体</i>
<code>電腦自動輸出</code>
<sup>上標</sup>
<sub>下標</sub>
<del>刪除的文字(在字上畫線)</del>
```
### Ex:
<b>加粗</b>
<i>斜体</i>
<code>電腦自動輸出</code>
<sup>上標</sup>
<sub>下標</sub>
<del>刪除的文字(在字上畫線)</del>

## html頭部區域標簽`<head></head>`
## html標題區域標簽`<title>也就是網頁的名稱</title>`
## <style></style>
定義單個HTML頁面的樣式信息同時也是css在html中的家<br>
`background-color背景顏色`
`color文本顏色`
`font-family文本字體`
`font-size文本大小`
`text-align對齊`
## `<meta>`
```
搜尋引擎定義關鍵詞
<meta name="keywords" content="關鍵詞,關鍵詞,關鍵詞,...">

網頁定義描述內容
<meta name="description" content="內容">

定義網頁作者
<meta name="author" content="作者名稱">

刷新目前頁面
<meta http-equiv="refresh" content="時間(秒)">

控制頁面尺寸和縮放
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```
## `<link>`
```
鏈接到外部樣式表,讓你擁有更多好用的資源
<link rel="stylesheet" href="外部樣式">
```
## <script></script>
**JavaScript 在html的家。**
## `<base>`
```
文檔中所有的鏈接標籤的默認鏈接
<base href="連結">

指定頁面中所有相對URL的基本URL或目標
必須具有href或target屬性，或兩者兼有
文檔中只能有一個<base>元素
```
## 無序項目（圖案）
```
ul標籤開頭，每個列表項都以li標記開頭

<ul>
  <li>我</li>
  <li>是</li>
  <li>誰？</li>
</ul>
```
### Ex：
ul標籤開頭，每個列表項都以li標記開頭

<ul>
  <li>我</li>
  <li>是</li>
  <li>誰？</li>
</ul>

## 有序項目（數字）

```
以ol標籤開頭,每個列表項都以li標記開頭

<ol>
  <li>我</li>
  <li>是</li>
  <li>誰？</li>
</ol>
```
### EX:
以ol標籤開頭,每個列表項都以li標記開頭

<ol>
  <li>我</li>
  <li>是</li>
  <li>誰？</li>
</ol>

## 佈局
![](https://camo.githubusercontent.com/db281d3a46045dbac92cd9e767b5cd0b4507b228fad116da5d9ef68226aeac18/68747470733a2f2f7777772e77337363686f6f6c732e636f6d2f68746d6c2f696d675f73656d5f656c656d656e74732e676966)
```
<header>文檔或部分的標題
<header>文檔或部分的標題
<nav>一組導航鏈接
<section>文檔中的一個部分
<article>一個獨立的內容
<aside>內容之外的內容（如側邊欄）
<footer>文檔或部分的頁腳
<details>用戶可以按需打開和關閉的其他詳細信息
<summary><details>元素的標題
```
## 表格
```
<table> 表格
<th> 表格的表頭 
<tr> 表格的行 
<td> 表格單元 
<caption> 表格標題 
<colgroup> 表格列的組 
<col> 用於表格列的屬性 
<thead> 表格的頁眉 
<tbody> 表格的主體 
<tfoot> 表格的頁腳
```
## Computercode
```
<kbd>鍵盤輸入
<samp>電腦程式的範例輸出
<code>一段計算機代碼
<var>程式設計或數學表達式中定義變數
<pre>預先設置格式的文字
```
## 語義元素
```
<article> 獨立的內容
<aside> 頁面內容以外的內容
<details> 使用者可以查看或隱藏的其他詳細資訊
<figcaption> <figure>元素的標題
<figure> 指定獨立的內容，如插圖、圖表、照片、代碼清單等。
<footer> 文件或節的頁腳
<header> 指定文件或節的頁眉
<main> 指定文件的主要內容
<mark> 標記/突出顯示的文字
<nav> 導航連結
<section> 文件中的節
<summary> 元素的可見標題<details>
<time> 日期/時間
```
## 表單
```
<form> 給使用者輸入的表單
<input> 輸入域
<textarea> 文字域 （一個多行的輸入控制項）
<label> <input> 元素的標籤，一般為輸入標題
<fieldset> 一組相關的表單元素，並使用外框包含起來
<legend>  <fieldset> 元素的標題
<select> 下拉選項清單
<optgroup> 選項組
<option> 下拉清單中的選項
<button> 一個點擊按鈕
<datalist>New 指定一個預先定義的輸入控制項選項清單
<keygen>New 表單的金鑰對生成器欄位
<output>New 一個計算結果
```
***
參考—— https://www.w3schools.com/html/default.asp
