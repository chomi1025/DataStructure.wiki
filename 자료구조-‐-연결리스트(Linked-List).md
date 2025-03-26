
　
# 연결 리스트(Linked List)
- 연결리스트(Linked List)는 연속적인 메모리 공간에 데이터를 저장하는 배열과 다르게, 각 데이터(노드)가 포인터로 연결된 형태의 자료구조이다. 
- 배열처럼 연속된 공간을 할당하지 않기 때문에 메모리 공간에 제약이 적다. 할당에 유리하며, 삽입과 삭제가 용이하다. 대신 순차적 접근이 필요하다.

　
## 1️⃣ 단일 연결 리스트(Singly Linked List)
단일 연결 리스트는 각 노드가 데이터와 다음 노드를 가리키는 포인터(혹은 레퍼런스)를 가진다. 마지막 노드는 null을 가리키며, 이로써 리스트의 끝을 표시한다.

### 📍 구조
- 노드(Node) : 데이터와 다음 노드를 가리키는 포인터를 포함한 객체
- 헤드(Head) : 연결 리스트의 첫 번째 노드를 가리키는 포인터
- 끝(End) : 마지막 노드는 null을 가리킨다.

#### 예시
```js
// 각 친구(Node)는 데이터와 다음 친구를 가리키는 화살표를 가짐
class Node {
  constructor(value) {
    this.value = value; // 데이터(친구의 이름)
    this.next = null;    // 다음 친구(화살표)는 아직 없어요
  }
}

// 연결 리스트(친구들이 연결된 리스트)
class LinkedList {
  constructor() {
    this.head = null; // 리스트의 첫 번째 친구는 없어요
  }

  // 새로운 친구 추가하기
  addFriend(value) {
    const newNode = new Node(value);  // 새 친구 만들기
    if (!this.head) {
      // 첫 번째 친구일 때
      this.head = newNode;
    } else {
      // 친구가 이미 있을 때, 끝에 추가하기
      let current = this.head;
      while (current.next) {
        current = current.next; // 마지막 친구 찾기
      }
      current.next = newNode; // 마지막 친구의 화살표를 새 친구로 연결
    }
  }

  // 리스트에 있는 모든 친구 출력하기
  showFriends() {
    let current = this.head;  // 첫 번째 친구부터 시작
    const friends = [];
    while (current) {
      friends.push(current.value); // 친구 이름 저장
      current = current.next;      // 다음 친구로 이동
    }
    console.log(friends.join(" -> ")); // 친구들 이름 출력
  }
}

// 사용 예시
const myFriends = new LinkedList();
myFriends.addFriend("친구1");
myFriends.addFriend("친구2");
myFriends.addFriend("친구3");
myFriends.showFriends();  // 출력: 친구1 -> 친구2 -> 친구3

```

　
## 2️⃣ 이중 연결 리스트(Doubly Linked List)
### 📍 구조
- value : 노드에 저장된 데이터
- next : 다음 노드를 가리키는 포인터
- prev : 이전 노드를 가리키는 포인터

이렇게 양쪽 연결을 할 수 있기 때문에,데이터를 삭제하거나 삽입할 때 더 유리할 수 있다.

#### 예시
```js
// 각 친구(Node)는 데이터, 이전 친구(화살표), 다음 친구(화살표)를 가짐
class Node {
  constructor(value) {
    this.value = value; // 데이터(친구의 이름)
    this.next = null;    // 다음 친구(화살표)
    this.prev = null;    // 이전 친구(화살표)
  }
}

// 이중 연결 리스트(친구들이 양방향으로 연결된 리스트)
class DoublyLinkedList {
  constructor() {
    this.head = null; // 리스트의 첫 번째 친구는 없어요
    this.tail = null; // 리스트의 마지막 친구는 없어요
  }

  // 새로운 친구 추가하기 (리스트의 끝에 추가)
  addFriend(value) {
    const newNode = new Node(value);  // 새 친구 만들기
    if (!this.head) {
      // 첫 번째 친구일 때
      this.head = newNode;
      this.tail = newNode; // 첫 번째 친구가 마지막 친구이기도 함
    } else {
      // 친구가 이미 있을 때, 끝에 추가하기
      this.tail.next = newNode;  // 마지막 친구의 다음 친구로 새 친구 연결
      newNode.prev = this.tail;  // 새 친구의 이전 친구로 마지막 친구 연결
      this.tail = newNode;       // 새 친구가 이제 마지막 친구
    }
  }

  // 리스트에 있는 모든 친구 출력하기 (앞에서부터)
  showFriendsFromStart() {
    let current = this.head;  // 첫 번째 친구부터 시작
    const friends = [];
    while (current) {
      friends.push(current.value); // 친구 이름 저장
      current = current.next;      // 다음 친구로 이동
    }
    console.log(friends.join(" <-> ")); // 친구들 이름 출력 (양방향)
  }

  // 리스트에 있는 모든 친구 출력하기 (뒤에서부터)
  showFriendsFromEnd() {
    let current = this.tail;  // 마지막 친구부터 시작
    const friends = [];
    while (current) {
      friends.push(current.value); // 친구 이름 저장
      current = current.prev;      // 이전 친구로 이동
    }
    console.log(friends.join(" <-> ")); // 친구들 이름 출력 (양방향)
  }
}

// 사용 예시
const myFriends = new DoublyLinkedList();
myFriends.addFriend("친구1");
myFriends.addFriend("친구2");
myFriends.addFriend("친구3");

// 친구 목록을 앞에서부터 출력
myFriends.showFriendsFromStart();  // 출력: 친구1 <-> 친구2 <-> 친구3

// 친구 목록을 뒤에서부터 출력
myFriends.showFriendsFromEnd();    // 출력: 친구3 <-> 친구2 <-> 친구1

```

　
## 🔹 단일 연결 리스트와 이중 연결 리스트의 차이점 정리
| 특징 | 단일 연결 리스트 | 이중 연결 리스트 |
| --- | --- | --- |
| 노드 구조 | 데이터 + 다음 노드 주소 | 데이터 + 다음 노드 주소 + 이전 노드 주소|
| 탐색방향 | 한 방향(앞 -> 뒤) | 양방향(앞<-뒤) |
| 메모리 사용 | 적음(하나의 포인터만 필요) | 많음(두 개의 포인터 필요) |
| 시간 복잡도( 삭제/추가 )| O(n)(이전 노드 정보 부족) | O(1)(이전 노드 정보가 있어서 효율적) |
| 주요 특징 | 간단하고 메모리 효율적 | 양방향 탐색 가능,삭제/추가가 더 효율적 |

　
## 📌 요소 접근 방식(배열과 비교)
### 배열(Array)
- 배열은 인덱스를 사용해 입의 접근(Random Access)이 가능하다.
- 원하는 요소의 인덱스를 알면 **O(1)** 의 시간복잡도로 빠르게 접근할 수 있다.
- 예 : arr[2]는 **O(1)** 에 3번 인덱스에 접근가능하다
### 연결리스트
- 연결 리스트는 순차 접근만 가능하다.
- 첫 번째 노드부터 차례대로 하나씩 이동하면서 원하는 노드에 접근해야 하기 때문에 **O(n)** 의 시간 복잡도가 걸린다.
- 예 : head -> node1 -> node2 -> node3에서 node3에 접근하려면 처음부터 차례대로 거쳐야 한다.

　
## 📌 삽입 및 삭제 성능(배열과 비교)
### 배열(Array)
- 배열의 중간에 삽입하거나 삭제하는 경우, 뒤에 있는 요소들을 shift 해야 하므로 **O(n)** 의 시간이 걸린다.
- 배열의 끝에 삽입하거나 삭제하는 것은 **O(1)** 로 빠르지만,중간 삽입/삭제는 비효율적이다.

### 연결 리스트(Linked List)
- 연결 리스트는 중간 삽입이나 삭제가 매우 효율적이다.
- **O(1)** 로 삽입/삭제가 가능하지만, 해당 노드에 접근하기 위해서는 O(n) 시간이 걸린다.
- 예 : node1 -> node2 -> node3에서 node2를 삭제하려면, O(1) 시간에 삭제할 수 있지만, node2에 접근하려면 먼저 O(n) 시간이 걸린다.

　
## 📌 메모리 사용 (배열과 비교)
### 배열(Array)
- 배열은 메모리가 연속적으로 할당되기 때문에, 배열의 크기가 고정되면 메모리 낭비가 생길 수 있다.
- 배열이 커지면 새로운 배열을 만들어야 하므로, 메모리 할당이 비효율적일 수 있다.

### 연결 리스트(Linked List)
- 연결 리스트는 각 노드가 독립적으로 메모리를 할당하므로, 메모리의 낭비가 적고 크기를 동적으로 변경할 수 있다.

　
## 📌 사용하기 좋은 상황
### 배열
- 데이터에 빠르게 접근하고자 할때 사용한다.
- 데이터의 크기가 고정적이거나, 끝에만 삽입/삭제가 자주 일어날 때 좋다.

### 연결리스트
- 데이터의 크기가 자주 변경되거나,빈번한 삽입/삭제가 요구될 때 사용한다.
- 특정 인덱스의 데이터에 자주 접근하지 않고 순차적으로 처리할 때 좋다.

