#A
##Array.foreach(function(item,i))
array의 모든 element를 순차적으로 접근하면서 callback 함수를 호출하여 처리한다.
```javascript
items.forEach(function(item, i) {
    res.write(i + ') ' + item + '\n');
});
```
##Array.map(function(item,i));
array의 모든 element를 순차적으로 접근하면서 callback 함수를 호출하고, 접근한 element를 callback이 반환한 값으로 변경된다. <br>callback 함수에 제공되는 파라미터는 element의 value와 index다.<br>
```javascript
var body = items.map(function(item, i) {
    return i + ') ' + item;
}).join('\n');
```
#B
##Buffer.byteLength(str);
Response를 빠르게 보내기 위해 Content-Length를 세팅해주는데 body.length()를 사용하면 String의 길이가 나오게 되어 Byte 길이를 넘겨주지 못하게 된다. 따라서 아래처럼 사용해야 한다.<br>
```javascript
res.setHeader('Content-Length', Buffer.byteLength(body));`
```

#F
##Function.apply(obj, arr)
Function 함수를 호출하는데, Function 함수 내에서 this로 사용될 객체를 obj에, Function 함수의 파라미터를 arr 배열에 넣어서 호출한다.
```javascript
function fn(a, b, c) {
    console.log(a + ', ' + b + ', ' + c);
}
var args = ['abc','cde','fgh'];
fn.apply(null, args);
```