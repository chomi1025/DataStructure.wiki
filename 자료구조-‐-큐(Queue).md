　

# 큐(Queue)
- 데이터를 **선입선출(First In First Out)** 방식으로 처리하는 자료구조이다.
- 먼저 들어간 데이터가 먼저 나가는 구조이다.
- 프린터 대기열 기능,브라우저의 웹 요청 처리 기능이 대표적인 스택을 활용한 방식이다.

　
## 📌 큐의 동작 예시
- 큐에 1, 2 ,3을 순서대로 넣고 그 후에 꺼내면 1, 2, 3순서로 꺼내지게 된다.

　
## 📌 스택 구현 예시(자바스크립트)
```js
class Queue {
  constructor() {
    this.items = [];  // 큐를 배열로 구현
  }

  // 큐에 데이터 추가
  enqueue(element) {
    this.items.push(element);
  }

  // 큐에서 데이터 제거
  dequeue() {
    if (this.isEmpty()) {
      return "큐가 비어있어요!";
    }
    return this.items.shift();  // 배열에서 첫 번째 요소 제거
  }

  // 큐의 맨 앞 데이터 확인
  front() {
    if (this.isEmpty()) {
      return "큐가 비어있어요!";
    }
    return this.items[0];  // 배열에서 첫 번째 요소 확인
  }

  // 큐가 비었는지 확인
  isEmpty() {
    return this.items.length === 0;
  }

  // 큐의 크기 확인
  size() {
    return this.items.length;
  }

  // 큐 전체 출력
  printQueue() {
    console.log(this.items.toString());
  }
}

// 사용 예시
const queue = new Queue();

queue.enqueue(10);
queue.enqueue(20);
queue.enqueue(30);

console.log(queue.front());  // 10, 맨 앞에 있는 값
console.log(queue.dequeue()); // 10, 맨 앞의 값을 제거하고 출력
console.log(queue.front());  // 20, 이제 맨 앞에 있는 값
console.log(queue.size());   // 2, 큐에 남은 요소 개수
queue.printQueue();          // 20,30


```