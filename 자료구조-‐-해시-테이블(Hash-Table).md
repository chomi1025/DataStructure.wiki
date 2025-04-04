　

# 해시테이블
- 데이터를 키(key) - 값(Value) 형태로 저장하는 자료구조이다.
- 빠르게 데이터를 넣고 , 빠르게 찾을 수 있는 장점이 있다.

　
## 📌 실행순서
1. 키가 들어오면
2. 해시함수가 그 키를 숫자로 바꾼다.
3. 그 숫자를 배열 인덱스로 써서, 값을 저장해둔다.

ex)
![image](https://github.com/user-attachments/assets/aa792033-8625-4419-ba1e-42162d7ac604)

　
## 📌 예시1 - 기본 객체({}) 사용하여 만들기
```js
const hashTable = {
  "apple": "사과",
  "banana": "바나나",
};
console.log(hashTable["apple"]); // 출력: 사과

```
- 장점 : 가장 간단하고, 자주 쓰인다. ㅎ
- 단점 : 키는 **문자열 or Symbol**만 가능하다. 해시 함수는 내부에서 자동으로 처리된다.

　
## 📌 예시2 - Map 객체 사용하기
```js
const map = new Map();
map.set("apple", "사과");
map.set(1, "숫자");
map.set({}, "객체");

console.log(map.get("apple")); // 사과
console.log(map.get(1)); // 숫자

```

- 장점 : 더 유연하고, 순서가 보장된다.
- 단점 : 문법이 좀 더 길다.

　
## 📌 예시3 - class로 제작하기
```js
class HashTable {
  constructor(size = 50) {
    this.table = new Array(size);
  }

  hash(key) {
    let hash = 0;
    for (let char of key) {
      hash += char.charCodeAt(0);
    }
    return hash % this.table.length;
  }

  set(key, value) {
    const index = this.hash(key);
    this.table[index] = value;
  }

  get(key) {
    const index = this.hash(key);
    return this.table[index];
  }
}

const ht = new HashTable();
ht.set("apple", "사과");
console.log(ht.get("apple")); // 사과


```

## 📌 비교정리
| 방식| 설명 | 키 타입 | 언제 사용? |
| --- | --- | --- | --- |
| {} | 기본 JS 객체 | 문자열/심볼만 가능 | 대부분의 기본 코드 |
| Map() | Map 객체 | 모든 타입 | 키에 숫자or 객체도 사용하고 싶을 때 |
| 직접 구현 | 클래스 + 해시 함수 | 직접 정의 | CS공부용 |

　
## 📌 해시 충돌(Collision)이란?
- 서로 다른 키인데, 해시 함수를 돌려서 같은 인덱스가 나오는 경우 

#### 예시
```js
hash("apple") → 42
hash("banana") → 42 ← 충돌 발생!

```
### 왜 이런일이 생겨요?
- 해시 함수가 반환할 수 있는 값의 범위는 제한적이다.(예: 배열크기 100)
- 하지만 키는 무한정으로 많을 수 있다.
- 즉, 언젠가는 다른 키끼리 같은 해시값이 나올 수 밖에 없다.(막을 수 없음)

　
## ✅ 해결방법(Class로 구현시)
### 1.Separate Chaining(분리 연결법)
같은 인덱스에 여러 값을 리스트(또는 배열)로 저장한다.
```js
table[42] = [
  { key: "apple", value: "사과" },
  { key: "banana", value: "바나나" }
];
```
- 장점 : 구현이 간단하고 유연하다.
- 단점 : 검색 성능이 떨어질 수 있다.

　
### 2.Open address(오픈 어드레싱)
해시 충돌이 발생 했을 때, 비어 있는 다른 인덱스에 저장하는 방식이다.

예시
- 해시 함수: hash(key) = key % 5
- 배열 크기: 5
- 저장할 값들: 5, 10, 15

```js
hash(5) = 0 → 0번 인덱스에 5 저장
hash(10) = 0 → 0 충돌!! → 1번 인덱스에 저장
hash(15) = 0 → 0 충돌!! → 1도 충돌!! → 2번 인덱스에 저장

//최종배열
[5, 10, 15, null, null]

```

　
### 📌 어디에 쓰이나?
- 중복체크
- 빠른 조회
- 캐시
- Map/Dictionary/Set 같은 구조 전부 해시 기반

　
## 📢 정리 !!
1. 해시테이블은 객체나 Map으로 쉽게 만들 수도 있고, Class로 직접 구현할 수도 있다.
2. Object와 Map은 자바스크립트 엔진이 내부적으로 해시 함수와 충돌 처리를 알아서 해주지만, 클래스로 구현할 경우 해시 함수와 충돌 예외 처리를 직접 구현해야 한다.
