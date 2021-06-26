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
