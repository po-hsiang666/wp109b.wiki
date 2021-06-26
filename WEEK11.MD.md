# JS
## Time 建立特定時間點的 Date 物件 - 傳入一個數字 (Timestamp)
語法：

```js
new Date(milliseconds);
```
用法:
```js
// Sat Dec 10 2016 17:16:06 GMT+0800 (CST)
var date = new Date(1481361366000);
```
## 建立特定時間點的 Date 物件 - 傳入多個數字，指定年、月、日、時、分、秒、毫秒
語法:
```js
new Date(year, month[, date[, hours[, minutes[, seconds[, milliseconds]]]]]);
<P>參數 "時" 採 24 小時制。</p>
```
用法:
```js
var birthday = new Date(1995, 11, 17, 23, 30, 15);
```
## 日期時間比較 (Compare Dates)
你可以用 >, <, <=, >=, <== 或 >== 運算子來比較兩個 Date 物件的時間前後關係：
```js
var today = new Date();
var someday = new Date(2022, 10, 1);

if (someday > today) {
    alert('Today is before 2022/10/1.');
} else {
    alert('Today is after 2022/10/1.');
}
```
但如果你要比較兩個日期是否相等 - 運算子 ==, !=, === 或 !==，你沒辦法直接比較，而是要先將 Date 物件用 date.getTime() 轉換為數值型態才能比較：
```js
var d1 = new Date(2016, 1, 1);
var d2 = new Date(2016, 1, 1);

var same = d1.getTime() === d2.getTime();    // true
var notSame = d1.getTime() !== d2.getTime(); // false
```
from:https://www.fooish.com/javascript/date/
