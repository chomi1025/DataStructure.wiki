　

# 힙(Heap)
- 완전 이진 트리의 일종으로, 특정 규칙을 만족하는 트리이다.
- 효율적으로 최대값/최소값을 빠르게 추출할 수 있는 자료구조이다.

　
## 📌 힙의 특징
- 완전 이진 트리 : 트리의 마지막 레벨을 제외한 모든 레벨은 완전히 채워져있고, 마지막 레벨은 왼쪽부터 채워진다.

![image](https://github.com/user-attachments/assets/5d15ae76-1547-4e77-b508-ea3008ef0b1c)
 - **최대 힙** : 부모 노드의 값이 자식 노드의 값보다 크거나 같다.(루트가 제일 큰 값)

![image](https://github.com/user-attachments/assets/4b157e15-7ae4-48ef-a427-e2ee2914801f)

 - **최소 힙** : 부모 노드의 값이 자식 노드의 값보다 작거나 같다.(루트가 제일 작은 값)

![image](https://github.com/user-attachments/assets/b0f0e564-f08b-4e80-80f4-8aec92ca83fa)
- 힙은 우선순위가 높은 작업을 먼저 처리할 때 사용된다.


　
## 📌 힙의 주요 연산
1.삽입(Insert) : 새로운 값을 힙에 삽입한다.
 - 삽입된 값은 먼저 트리의 마지막 노드에 추가된다.

2.삭제(Delete) : 루트 노드를 삭제한다.
- 루트 노드를 삭제 후 , 마지막 노드를 루트로 이동시킨다.

　
## 📌 힙의 시간 복잡도
- 삽입 : O(log n) (트리의 높이만큼 이동)
- 삭제: O(log n) (트리의 높이만큼 이동)
- 최댓값/최솟값 조회: O(1) (루트 노드에서 바로 조회)

　
## 📌 힙 구현 예시(최대 힙)
```js
class MaxHeap {
  constructor() {
    this.heap = [];
  }

  // 부모 노드 인덱스 구하기
  parent(index) {
    return Math.floor((index - 1) / 2);
  }

  // 왼쪽 자식 노드 인덱스 구하기
  leftChild(index) {
    return index * 2 + 1;
  }

  // 오른쪽 자식 노드 인덱스 구하기
  rightChild(index) {
    return index * 2 + 2;
  }

  // 힙의 성질을 유지하는 힙화 과정
  heapifyUp(index) {
    while (index > 0 && this.heap[this.parent(index)] < this.heap[index]) {
      // 부모 노드와 현재 노드의 값이 반대로 되면 교환
      [this.heap[this.parent(index)], this.heap[index]] = [this.heap[index], this.heap[this.parent(index)]];
      index = this.parent(index);
    }
  }

  // 삽입
  insert(value) {
    this.heap.push(value);  // 힙에 값 추가
    this.heapifyUp(this.heap.length - 1);  // 힙화
  }

  // 힙화 (내려가는 과정)
  heapifyDown(index) {
    let left = this.leftChild(index);
    let right = this.rightChild(index);
    let largest = index;

    // 왼쪽 자식이 더 클 경우
    if (left < this.heap.length && this.heap[left] > this.heap[largest]) {
      largest = left;
    }

    // 오른쪽 자식이 더 클 경우
    if (right < this.heap.length && this.heap[right] > this.heap[largest]) {
      largest = right;
    }

    // 현재 노드가 가장 크지 않으면 교환하고 재귀적으로 힙화
    if (largest !== index) {
      [this.heap[index], this.heap[largest]] = [this.heap[largest], this.heap[index]];
      this.heapifyDown(largest);
    }
  }

  // 루트 노드 삭제 (최대값 제거)
  extractMax() {
    if (this.heap.length === 0) {
      return null;
    }

    const max = this.heap[0];  // 루트 노드
    this.heap[0] = this.heap[this.heap.length - 1];  // 마지막 노드를 루트로 이동
    this.heap.pop();  // 마지막 노드 제거
    this.heapifyDown(0);  // 힙화
    return max;
  }

  // 힙의 상태 출력
  printHeap() {
    console.log(this.heap);
  }
}

// 사용 예시
const maxHeap = new MaxHeap();
maxHeap.insert(10);
maxHeap.insert(20);
maxHeap.insert(15);
maxHeap.insert(30);
maxHeap.insert(40);

maxHeap.printHeap();  // [40, 30, 15, 10, 20]

console.log(maxHeap.extractMax());  // 40 (최댓값 삭제)
maxHeap.printHeap();  // [30, 20, 15, 10]

```