# Javascript 

## function 
這示範了基本函式的一切。一個 JavaScript 函式可以接受零或多個有名 (named) 參數。函式內文 (body) 要有多少陳述式就有多少陳述式，且可以宣告對於函式而言本地 (local) 的變數。return 陳述式可以在任何時候傳回一值並終止函式。如果沒有 return 陳述式（或者光是 return，沒有值），JavaScript 便會傳回。函數中"陣列"會直接被改變 例:

```js
function modify(num, array) {
  num = num + 1;
  array[0] = array[0] + 1;    
}

var n=3, a=[3,2,1];

modify(n, a);

console.log("n=", n, " a=", a);
```
結果:
```HTML
n= 3  a= [ 4, 2, 1 ]
```

## 字典
```js
var dic = {'蘋果' : 'apple','糖果' : 'candy'}

console.log(dic.蘋果)

console.log(dic['糖果'])
```
## deno.args()
將字串以" "為斷點，放入陣列