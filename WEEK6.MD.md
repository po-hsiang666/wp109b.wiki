# Function
## Anonymous function
把function放到add變數中
```HTML
<!DOCTYPE html>
<html>
<head>
let add=function(a,b)
return a+b;
```

## Modify
From:http://programmermedia.org/root/%E9%99%B3%E9%8D%BE%E8%AA%A0/%E6%9B%B8%E7%B1%8D/JavaScript/%E5%9F%BA%E7%A4%8E/function.md

"Variable" change requires "return".

"Array" does not need "return".

## Point
```HTML
function sub(a,b) {         
  return a-b;
}
function f5(f, a) {
  return f(a, 5);
}
console.log("sub(8,5)="+sub(3, 5));
```
console.log("f5(sub,8)="+f5(sub,8));

The basic type is changed in the function, it is useless.

The object type has been changed to be useful in the function.
```HTML
<!DOCTYPE html>
<html>
<head>
function modify(num, array) {
  num = num + 1;
  array[0] = array[0] + 1;    }
var n=3, a=[3,2,1];
modify(n, a);
console.log("n=", n, " a=", a);
```