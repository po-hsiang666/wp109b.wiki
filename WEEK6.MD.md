# Function
## Anonymous function
把function放到add變數中
```HTML
let add=function(a,b)
return a+b;
```

## Modify
From:Teacher's web source

"Variable" change requires "return".

"Array" does not need "return".

The basic type is changed in the function, it is useless.

The object type has been changed to be useful in the function.
```HTML
function modify(num, array) {
  num = num + 1;
  array[0] = array[0] + 1;    }
var n=3, a=[3,2,1];
modify(n, a);
console.log("n=", n, " a=", a);
```