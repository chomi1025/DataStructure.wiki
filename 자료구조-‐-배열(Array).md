# 배열(Array)
- 여러 개의 값을 하나의 변수에 저장할 수 있는 자료구조이다.

## 📌 배열 생성 방법
### 1) 리터럴 방식
배열을 만들 때 가장 흔히 사용되는 방식이다.
```js
let arr = [1,2,3,4,5];
console.log(arr); //[1,2,3,4,5]
```

### 2) Array 생성자 함수 사용
new Array()를 이용해 배열을 생성할 수 있다. 
```js
let arr1 = new Array(5); //크기 5의 배열 생성, 값은 모두 'undefined'
console.log(arr1) // [undefined,undefined,undefined,undefined,undefined]
let arr2 = new Array(1,2,3); //값으로 배열 생성
console.log(arr2) // [1,2,3]
```

### 3) Array.of() 사용
배열을 생성할 때 인자를 그대로 배열로 반환한다.
```js
let arr = Array.of(1,2,3,4)
console.log(arr)//[1,2,3,4]
```

### 4) Array.from() 사용
반복 가능한 객체를 배열로 변환한다.
```js
let str = "hello";
let arr = Array.from(str);
console.log(arr); // ['h', 'e', 'l', 'l', 'o']
```

　
## 📌 배열의 주요 특징
### 1) 인덱스(0부터 시작)
```js
let arr = [10, 20, 30];
console.log(arr[0]); // 10
console.log(arr[1]); // 20
```

### 2) 배열의 크기(length)
```js
let arr = [1, 2, 3];
console.log(arr.length); // 3
```

### 3) 배열의 동적 크기
자바스크립트 배열은 동적으로 크기가 변경된다.
```js
let arr = [1, 2];
arr.push(3); // 배열 끝에 값 추가
console.log(arr) // [1, 2, 3]
```

### 4) 배열의 혼합된 데이터 타입
다양한 데이터 타입을 혼합하여 저장할 수 있다.
```js
let arr = [1, "Hello", true , { name : "Chomi" }]
console.log(arr) //[1, "Hello", true , { name : "Chomi" }]
```

　
## 📌 배열의 주요 메서드
배열은 매우 다양한 메서드를 제공한다.
### 1) push() : 배열의 끝에 요소를 추가
```js
let arr = [1, 2];
arr.push(3);
console.log(arr); // [1, 2, 3]
```

### 2) pop() : 배열의 마지막 요소를 제거
```js
let arr = [1, 2, 3];
arr.pop();
console.log(arr); // [1, 2]
```

### 3) shift() : 배열의 첫번째 요소를 제거
```js
let arr = [1, 2, 3];
arr.shift();
console.log(arr); // [2, 3]
```

### 4) unshift() : 배열의 첫번째에 요소를 추가
```js
let arr = [2, 3];
arr.unshift(1);
console.log(arr); // [1,2,3]
```

### 5) concat() : 두 배열을 합쳐 새로운 배열 생성
```js
let arr1 = [1, 2];
let arr2 = [3, 4];
let result = arr1.concat(arr2);
console.log(result); //[1,2,3,4]
```

### 6) slice() : 배열의 일부분을 잘라내어 새로운 배열 반환
```js
let arr = [1,2,3,4];
let sliceArr = arr.slice(1,3); //index1부터 3이전까지
console.log(sliceArr); //[2, 3]
```

### 7) splice() : 배열의 특정 위치에 요소를 추가하거나 삭제
```js
let arr = [1, 2, 3, 4];
arr.splice(2, 1, 5); // index2부터 1개 삭제 후 5 추가
console.log(arr); //[1, 2, 5, 4]
```

### 8) forEach() : 배열의 각 요소에 대해 함수를 실행
```js
let arr = [1, 2, 3];
arr.forEach( item => console.log(item))
//1
//2
//3
```

### 9) map() : 배열의 각 요소를 변환하여 새로운 배열 생성
```js
let arr = [1, 2, 3];
let doubledArr = arr.map( item => item * 2);
console.log(doubledArr); //[2, 4, 6]
```

### 10) filter() : 조건에 맞는 요소들만 뽑아서 새로운 배열 생성
```js
let arr = [1, 2, 3, 4, 5];
let evenArr = arr.filter( item => item%2 ===0 );
console.log(evenArr); //[2, 4]
```

### 11) reduce() : 배열의 각 요소를 누적해서 하나의 값으로 변환
```js
let arr = [1, 2, 3, 4];
let sum = arr.reduce(( acc.curr ) => acc + curr , 0);
console.log(sum); // 10
```

### 12) find() : 조건에 맞는 첫 번째 요소 반환
```js
let arr = [1, 2, 3, 4];
let found = arr.find( item => item > 2 );
console.log(found); //[3, 4] 
```

### 13) includes() : 배열에 특정 요소가 포함되어 있는지 확인
```js
let arr = [1, 2, 3];
console.log(arr.includes(1)) //true
```

　
## 📌 배열의 고급 사용
### 다차원 배열(Multidimensional Array)
배열 안에 배열을 저장하여 다차원 배열을 만들 수 있다.
```js
let matrix = [
  [1, 2, 3],
  [4, 5, 6],
  [7, 8, 9]
];
console.log(matrix[1][2]); // 6
```

### 배열의 비구조화 할당(Destructuring)
```js
let arr = [1, 2, 3];
let [first, second] = arr;
console.log(first); //1
console.log(second); //2
```