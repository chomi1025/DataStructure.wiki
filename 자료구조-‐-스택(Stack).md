　

# 스택(Stack)
- 데이터를 **후입선출(Last In First Out)** 방식으로 처리하는 자료구조이다.
- 나중에 들어온 데이터가 먼저 나간다.
- 함수 호출 시스템, 웹 브라우저의 뒤로 가기 기능이 대표적인 스택을 활용한 방식이다.

　
## 📌 기본 개념
- Push : 스택에 데이터를 추가하는 동작.
- Pop : 스택에서 데이터를 제거하는 동작.
- Peek/Top : 스택의 맨 위에 있는 데이터를 확인하는 동작.
- isEmpty : 스택이 비어있는 확인하는 동작.

　
## 📌 스택의 동작 예시
- 스택에 1, 2 ,3을 순서대로 넣고 그 후에 꺼내면 3, 2, 1 순서로 꺼내지게 된다.

　
## 📌 스택 구현 예시(자바스크립트)
```js
class Stack {
  constructor() {
    this.items = [];  // 스택을 배열로 구현
  }

  // 스택에 데이터 추가
  push(element) {
    this.items.push(element);
  }

  // 스택에서 데이터 제거
  pop() {
    if (this.isEmpty()) {
      return "스택이 비어있어요!";
    }
    return this.items.pop();  // 배열에서 마지막 요소 제거
  }

  // 스택의 맨 위 데이터 확인
  peek() {
    if (this.isEmpty()) {
      return "스택이 비어있어요!";
    }
    return this.items[this.items.length - 1];
  }

  // 스택이 비었는지 확인
  isEmpty() {
    return this.items.length === 0;
  }

  // 스택의 크기 확인
  size() {
    return this.items.length;
  }

  // 스택 전체 출력
  printStack() {
    console.log(this.items.toString());
  }
}

// 사용 예시
const stack = new Stack();

stack.push(10);
stack.push(20);
stack.push(30);

console.log(stack.peek());  // 30, 맨 위에 있는 값
console.log(stack.pop());   // 30, 맨 위의 값을 제거하고 출력
console.log(stack.peek());  // 20, 이제 맨 위에 있는 값
console.log(stack.size());  // 2, 스택에 남은 요소 개수
stack.printStack();         // 10,20

```