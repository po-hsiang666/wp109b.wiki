# Javascript
## for
```js
var a=[1,3,5,7,9]

for(i in a)
{
    console.log(i)
}
/* 0,1,2,3,4 */

for(i of a)
{
    console.log(i)
}
/* 1,3,5,7,9 */
```
## 字串操作
```HTML
var a=[],d

a.substr(b,c) /* 傳回a[b]~a[b+c]，即自b起，傳回c個 */

a.substring(b,c) /* 傳回a[b]~a[c] */

a.toUpperCase() /* 將a轉為大寫回傳 */

a.toLowerCase() /* 將a轉回小寫回傳 */

a.trim() /* 去除空白(" ") */

a.concat(d) /* 傳回a連接d，即a+d */

a.charAt(d) /* 取出a[d] */

a.charCodeAt(d) /* 取出a[d]的unicode碼 */

a.slice(d) /* 傳回a[d]後內容，含a[d] */

a.slice(3,5) /* 傳回[a[3],a[4]] */

a.push(d) /* 在 a 最後一項後增加一項，值為"d"， a 會更新*/

a.pop() /* 拿走 a 的最後一項， a 會更新 */

a.shift() /* 拿走 a 的首項， a 會更新 */

a.join(":") /* 回傳 a 各項並以":"連接 */

a.reverse() /* 將 a 反轉， a 會更新 */

a.sort() /* 排序(預設小到大)， a 會更新 */
```
## 等號
```js
"3" == 3 /* true */
"3" === 3 /* false */
/* 三等號則型態也需相同 */
```
