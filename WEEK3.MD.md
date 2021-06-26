# HTML CSS result

## 介紹CSS
選擇器（Selector）
在這個規則的最前頭為 HTML 的元素名。它將決定你 HTML 裡什麼元素將被你接下來的設定影響（在這個範例中,就是 段落元素 p）。若要改變欲影響的元素，只要更改選擇器就行了。
宣告（Declaration）
單一個規則，例如 color: red; 指定了這個元素的呈現樣貌。
屬性 (Properties)
修改屬性是改變你HTML元素的一種方法 . (在這範例中, color 是段落（p）元素的一種屬性.) 在CSS中, 你可以選擇哪些屬性用來影響 rule.
屬性值 (Property value)
屬性值 就是位於屬性右邊，在冒號（:）之後，從眾多的可能樣式選出一個給予屬性（範例中就是從眾多的 color 樣式中選出 red）
注意語法其他重要的部分：

每一個規則當中，除了選擇器名稱以外，其他都必須被大括號（{}）給包住.
在每一個宣告裡面，屬性跟屬性值之間必須用冒號(:) 做區分。
在每一個規則裡面可以包含有許多宣告，但不同的宣告之間必須使用分號 (;) 來區分。
下面是一個簡單的CSS規則範例。注意每個宣告都是以冒號(:)來指定屬性值，並且宣告之間都是以分號做區分 (;) 。
```HTML 
p {
  color: red;
  width: 500px;
  border: 1px solid black;
}
```

## 選擇多個元素
你可以選擇數種元素（elements）並同時用在同一個 rule set 上。可以用逗號（,）包含數個選擇器，如：


```HTML 
p,li,h1 {
  color: red;
}
```

## 選擇器不同的類型
選擇器有很多種類。到目前為止，我們只看到了元素選擇器（element selector），它選取了指定 HTML 檔案下的所有選定元素。不過，我們還有更多選擇器。以下有一些常見類型：


元素選擇器，有時也稱作標籤或類型選擇器（Element selector、tag or type selector):指定所有 HTML 元素中的特定元素
```HTML 
p
選取 <p>
```

ID 選擇器（ID selector）:指定頁面上的特定 ID 元素（單一 HTML 頁面中，每個 ID 只能綁定一個元素）
```HTML 
#my-id
控制 <p id="my-id"> 或 <a id="my-id">
```

Class 選擇器（Class selector）:指定頁面上的特定 class 元素（單一 HTML 頁面中，class 屬性可以被多個元素使用）
```HTML 
.my-class
控制 <p class="my-class"> 與 <a class="my-class">
```

屬性選擇器（Attribute selector）:指定頁面上的特定屬性元素
```HTML 
img[src]
控制 <img src="myimage.png"> 但不控制 <img>
```

虛擬 class 選擇器（Pseudo-class selector）:在特定的情況下，指定頁面的元素，例如懸停時。
```HTML 
a:hover
控制 <a>, 但只有在滑鼠游標停留在連結上時.
```

## 文字與字體
小心個平台之間的字型不一樣
<!DOCTYPE html>
```HTML 
<!DOCTYPE html>
<html>
<head>
<style>
.p1 {
  font-family: "Times New Roman", Times, serif;
}

.p2 {
  font-family: Arial, Helvetica, sans-serif;
}

.p3 {
  font-family: "Lucida Console", "Courier New", monospace;
}
</style>
</head>
<body>

<h1>CSS font-family</h1>
<p class="p1">This is a paragraph, shown in the Times New Roman font.</p>
<p class="p2">This is a paragraph, shown in the Arial font.</p>
<p class="p3">This is a paragraph, shown in the Lucida Console font.</p>

</body>
</html>
```
