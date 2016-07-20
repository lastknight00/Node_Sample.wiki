array의 모든 element를 순차적으로 접근하면서 callback 함수를 호출하고, 접근한 element를 callback이 반환한 값으로 변경된다.
callback 함수에 제공되는 파라미터는 element의 value와 index다.
var body = items.map(function(item, i) {
  return i + ') ' + item;
}).join('\n');