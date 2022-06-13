# JavaScript
JavaScript是一種直譯式、基於原型(prototype based)的物件導向程式語言，但又具有函數式程式設計(Functional programming)的特性。
### JavaScript 程式撰寫
```
<script src=""檔名.js"></script>
<script>使用此標籤可以直接在 .html 檔案中撰寫 JavaScript 程式碼</script>
```
## 資料型態
### 規則
 1. 只能是英文、數字、$或_的組合
 1. 開頭不為數字
* 原始型態（primitive types）
```
 string（字串）：例如 "Hello World"
 number（數字）：例如 1、3.14159、NaN（無效的數字）
 boolean（真偽值）： ture 和 false
 null： no value（沒有值存在）
 undefined： absence（值不存在）
```
* 物件型態（object types）
```
array（陣列）：例如 [1, 2, 3]
function（函式）
```
### 陣列(Array)
* 建立陣列
```
var fruits = ['Apple', 'Banana'];
console.log(fruits.length);

輸出:
2
```
* 取得陣列項目
```
var first = fruits[0];
var last = fruits[fruits.length - 1];

輸出:
Apple
Banana
```
* 迭代陣列
```
fruits.forEach(function(item, index, array) 
{
  console.log(item, index);
});

輸出:
Apple 0
Banana 1
```
* 加入項目至陣列末端
```
var newLength = fruits.push('Orange');

輸出:
["Apple", "Banana", "Orange"]
```
* 拿掉陣列末端項目
```
var last = fruits.pop();

輸出:
["Apple", "Banana"];
```
* 拿掉陣列前端項目
```
var first = fruits.shift();

輸出:
["Banana"];
```
* 加入項目至陣列前端
```
var newLength = fruits.unshift('Strawberry');

輸出:
["Strawberry", "Banana"];
```
* 在陣列中尋找項目的索引
```
fruits.push('Mango');
var pos = fruits.indexOf('Banana');

輸出:
["Strawberry", "Banana", "Mango"]
1
```
* 移除指定索引位置的項目
```
var removedItem = fruits.splice(pos, 1);

輸出:
["Strawberry", "Mango"]
```
* 移除指定索引位置起的多個項目
```
var vegetables = ['Cabbage', 'Turnip', 'Radish', 'Carrot'];
console.log(vegetables);
var pos = 1, n = 2;
var removedItems = vegetables.splice(pos, n);
console.log(vegetables);
console.log(removedItems);

輸出:
["Cabbage", "Turnip", "Radish", "Carrot"]
["Cabbage", "Carrot"]
["Turnip", "Radish"]
```
* 複製陣列
```
var shallowCopy = fruits.slice();

輸出:
["Strawberry", "Mango"]
```
## 迴圈(Loop)
* 常見的迴圈
```
for for ([初始表達式]; [條件式]; [遞增表達式]) {陳述式}
while while (條件式) {陳述式}
do...while ``do {陳述式} while (條件式);
```
* for 迴圈
```
const cars = ["BMW", "Volvo", "Saab", "Ford", "Fiat", "Audi"];
let text = "";
for (let i = 0; i < cars.length; i++) 
{
  text += cars[i] + "<br>";
}
document.getElementById("demo").innerHTML = text;

輸出:
BMW
Volvo
Saab
Ford
Fiat
Audi
```
* while 迴圈
```
let text = "";
var i = 0;
while (i < 10) 
{
  text += "<br>The number is " + i;
  i++;
}
document.getElementById("demo").innerHTML = text;

輸出:
The number is 0
The number is 1
The number is 2
The number is 3
The number is 4
The number is 5
The number is 6
The number is 7
The number is 8
The number is 9
```
* do...while 迴圈
```
let text = ""
let i = 0;
do 
{
  text += "<br>The number is " + i;
  i++;
}
while (i < 10);  
document.getElementById("demo").innerHTML = text;

輸出:
The number is 0
The number is 1
The number is 2
The number is 3
The number is 4
The number is 5
The number is 6
The number is 7
The number is 8
The number is 9
```
## 函式(Function)
* 定義函式
```
函式的名稱。
在()中，並由逗號區隔的一個函式參數列表。
在{}中，用於定義函式功能的一些JavaScript語句。
```
* 呼叫函式 `square(5);`
* 範例
```
function myFunction(p1, p2) 
{
  return p1 * p2;
}
document.getElementById("demo").innerHTML = myFunction(4, 3);

輸出:
12
```

參考1—— https://www.w3schools.com/css/default.asp<br>
參考2—— https://www.runoob.com/css/css-tutorial.html