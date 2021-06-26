# JavaScript 物件與類別

## 物件基本概念：認識物件導向
物件導向 (Object-oriented) 是程式開發設計的模式，顧名思義就是以物件為主的設計方法。
建立物件之前必須先定義物件的規格形式，稱為『類別 (class)』，也就是先定義好這個物件長什麼樣子以及要做哪些事情。類別定義的樣式，稱為 『屬性 (Properties)』，要做的事或提供的方法，稱為『類別 (Methods)』。『物件』則是由類別利用 new 關繫字建立的物件實體 (intance)，由類別建立物件實體的過程稱為『實體化 (Instantiation)』。
```HTML
<P>物件導向的三大特性，分別是『封裝 (Encapsulation)』、『繼承 (Inheritance)』與『多型 (Polymorphism)』</P>
<P>封裝：類別的內部成員封裝起來，他人不需要知道程式如何運作，只能透過類別所提供的介面來操作，達到『資料隱藏 』的效果</P>
<P>繼承：利用舊的類別建立出新的類別，舊類別稱為『父類別』，新的類別則稱為『子類別』。</P>
<P>多型：多行也稱為『同名異式』，簡單來說就是使用同一個介面，在不同的條件下執行不同的動作。</P>
```
## 物件基本概念：JavaScript 的物件導向
JavaScript 雖然是物件導向程式語言，不過它與其他物件導向程式 (例如 C++、Java) 有很大的差別。因為 JavaScript 沒有真正的類別 (class) ! JavaScript 是以原型 (prototype-based) 為基礎的物鍵導向，用函數來當作類別 (class) 的建構子 (Constructor)，稱為建構子函數，用複製建構子函數的方式來模擬繼承。
```js
function Person(name, age) {    //建構子函式建立類別
  this.neme = name;
  this.age = age;
}
Person.prototype.showInfo = function() {    //定義 Person 共享的 showInfo 方法
  return '(' + this.name + ', ' + this.age + ')';
};
var girl = new Person('eileen', '18');    //物件實體
console.log(girl)
```

from:https://www.runoob.com/