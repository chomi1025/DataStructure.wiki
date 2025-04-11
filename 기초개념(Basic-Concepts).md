　
# 📕 자료형(Data Types)
<details>
 <summary></summary>

*자료형은 변수에 저장할 수 있는 데이터의 종류를 정의한 것이다.*

- 정수 (Integer) 예 : 1,2,3,4,5
- 실수 (Float) 예 : 3.14
- 문자열 (String) 예 : "Chomi"
- 불리언 (Boolean) 예 : true / false
- 배열 (Array) 예 : [1,2,3,4,5]
- 객체 (Object) 예 : {name:"Alice", age : 25}

</details>
　



# 📘 변수(Variables)
<details>
 <summary></summary>

*변수는 데이터를 저장하는 역할이다. 변수에 값을 할당하고, 그 값을 사용해서 계산 또는 출력의 작업을 한다.*
　
## 1️⃣ : Var
  - ES6가 나오기 이전에 쓰이던 변수 선언 방식이다.
  - 재선언 가능, 재할당 가능, 함수 스코프, 호이스팅 발생의 특징이 있다.
　
#### 예시코드
```js
//변수 선언
var a = 10; 

//재할당 가능
a = 20; 
console.log(a); //20

//재선언 가능
var a = 30; 
console.log(a); //30

if(true){
 var x = 10;
}
console.log(x); //10 (블록 밖에서도 접근 가능함)


//호이스팅
console.log(a); //undefined(let은 결과값으로 Error가 나옴)
var a=5;
console.log(a); //5

```
　

## 2️⃣ : let
  - ES6에서 새롭게 도입된 변수 선언 방식이다.
  - 재선언 불가능, 재할당 가능, 블록 스코프, 호이스팅이 발생하지만 TDZ(Temporal Dead Zone)존재 등의 특징이 있다.


#### 예시코드
```js
//변수 선언
let a = 10; 
console.log(a); //20

//❌ 재선언 불가능
a = 20; 
console.log(a); //20

//재할당 가능
let a = 30; //재선언 불가능 (SyntaxError 발생)
console.log(a); 

//블록 스코프(if,for,function 내부에서만 유효)
if(true){
 let x = 10;
 console.log(x); //10 (블록 내부에서는 접근 가능)
}

console.log(x) // ❌ ReferenceError: x is not defined (블록 밖에서는 접근 불가능)

//호이스팅 발생,TDZ(Temporal Dead Zone) 존재➡선언 이전에 접근 불가
console.log(b); // ❌ ReferenceError: Cannot access 'b' before initialization
let b = 5;
console.log(b) //5

```
　

## 3️⃣ : Const
  - ES6에서 새롭게 도입된 변수 선언 방식이다.
  - 재선언 불가능, 재할당 불가능, 블록 스코프, 호이스팅이 발생하지만 TDZ(Temporal Dead Zone)존재 등의 특징이 있다.
  - 상수를 선언할 때 주로 사용된다. 값을 변경할 수 없도록 보장하기 때문에 값이 변하지 않는 데이터를 다룰 때 적합하다.

#### 예시코드
```js
//변수 선언
const a = 10; 
console.log(a); //10

//❌ 재선언 불가능
a = 20; // TypeError: Assignment to constant variable.

//❌ 재할당 불가능
const a = 30; // SyntaxError: Identifier 'a' has already been declared

//블록 스코프(if,for,function 내부에서만 유효)
if(true){
 const y = 10;
 console.log(y); //10 (블록 내부에서는 접근 가능)
}

console.log(y) // ❌ ReferenceError: y is not defined (블록 밖에서는 접근 불가능)

//호이스팅 발생,TDZ(Temporal Dead Zone) 존재➡선언 이전에 접근 불가
console.log(c); // ❌ ReferenceError: Cannot access 'b' before initialization
let c = 5;
console.log(c) //5
```
</code>
</details>　

# 📗 연산자(Operators)
<details>
 <summary></summary>

*변수나 값을 다룰 때 중요한 역할을 한다.*

## 1️⃣산술 연산자 (Arithmetic Operators)
*수학적인 계산을 수행하는 데 사용된다.*

| 연산자 | 설명 | 예시 | 결과 |
|--------|------|------|------|
| `+` | 덧셈 | `5 + 3` | `8` |
| `-` | 뺄셈 | `5 - 3` | `2` |
| `*` | 곱셈 | `5 * 3` | `15` |
| `/` | 나눗셈 | `6 / 3` | `2` |
| `%` | 나머지 | `9 % 2` | `1` |
| `**` | 지수(거듭제곱) | `2 ** 3` | `8` |

　
## 2️⃣대입 연산자 (Assignment Operators)
*값을 변수에 할당하는 데 사용된다.*
| 연산자 | 설명 | 예시 | 결과 |
|--------|------|------|------|
| `=` | 할당 | `let x = 5 | `x에 5를 할당` |
| `+=` | 더한 값을 할당 | `x += 3` | `x = x+3(기존 값에 3 더하기)` |
| `-=` | 뺀 값을 할당 | `x -=2 ` | `x = x-2` |
| `*=` | 곱한 값을 할당 | `x *=2` | `x = x*2` |
| `/=` | 나눈 값을 할당 | `x /=2` | `x = x/2` |
| `%=` | 나머지 값을 할당 | `x %=2` | `x = x%2` |

　
## 3️⃣비교 연산자 (Comparison Operators)
*두 값을 비교하고, 그 결과로 true 또는 false를 반환한다*
| 연산자 | 설명 | 예시 | 결과 |
|--------|------|------|------|
| `==` | 값이 같으면 true(느슨한 비교) | 5 =='5' | true (형 변환 후 비교) |
| `===` | 값과 타입이 같으면 true(엄격한 비교) | 5 === '5' | false (타입까지 비교) |
| `!=` | 값이 다르면 true | 5 != 3 | true |
| `!==` | 값과 타입이 다르면 true | 5 !== '5' | true |
| `>` | 왼쪽 값이 더 크면 true | 5 > 3 | true |
| `<` | 오른쪽 값이 더 크면 true | 3 < 5 | true |
| `>=` | 왼쪽 값이 더 크거나 같으면 true | 5 >= 3 | true |
| `<=` | 오른쪽 값이 더 크거나 같으면 true | 3 <= 5 | true |

　
## 4️⃣논리 연산자 (Logical Operators)
*조건을 결합하거나 반전시킬 때 사용한다.*
| 연산자 | 설명 | 예시 | 결과 |
|--------|------|------|------|
| && | AND(두 조건 모두 참일 때 True) | true && false | false |
| \|\| | OR(둘 중 하나라도 true면 true 반환) | true \|\| false | true  |
| ! | NOT (조건이 거짓이면 true, 참이면 false) | !true | false |

　
## 5️⃣삼항 연산자 (Conditional Operator, Ternary Operator)
*if-else 구문을 간단하게 표현할 수 있는 연산자이다.*
| 연산자 | 설명 | 예시 | 결과 |
|--------|------|------|------|
| ? : | 조건문 | 1 > 10 ? 크다 : 작다 | 작다 |

</code>
</details>
</details>
　

# 📙 조건문(Conditionals)
<details>
 <summary></summary>

*변수나 값을 다룰 때 중요한 역할을 한다.*

## 1️⃣ if 문(if Statement)
*가장 기본적인 조건문으로, 특정 조건이 true일 때 실행됨*


```js
//예시코드
let age = 20 ;

if(age>=18){
  console.log("성인입니다.")
}
// 출력: 성인입니다.
```

### ✅else 추가
*조건이 false일 때 실행할 코드도 지정 가능하다.*

```js
//예시코드
let age = 16 ;

if(age>=18){
  console.log("성인입니다.")
}else{
  console.log("미성년자입니다.")
}
// 출력: 미성년자입니다.
```

### ✅else if 추가
*여러개의 조건을 순차적으로 검사할 때 사용한다.*

```js
//예시코드
let score= 85 ;

if(score>=90){
  console.log("A 학점")
}else if(score>=80){
  console.log("B 학점")
}else if(score>=70){
  console.log("C 학점")
}else{
  console.log("F 학점")
}
// 출력: B학점
```

## 2️⃣ swith 문(switch Statement)
*조건이 여러 경우를 처리할때 사용한다.
break를 써서 해당 case를 실행 한 후 빠져나와야한다.*

```js
let fruit = "apple";

switch (fruit) {
  case "apple":
    console.log("사과입니다.");
    break;
  case "banana":
    console.log("바나나입니다.");
    break;
  case "grape":
    console.log("포도입니다.");
    break;
  default:
    console.log("알 수 없는 과일입니다.");
}

// 출력: 사과입니다.
// ✅ default 문은 모든 case에 해당하지 않을 경우 실행된다.
// ✅ break를 안 쓰면 다음 case까지 실행된다.
```

## 3️⃣ 삼항 연산자 (Ternary Operator)
*if-else문을 간단하게 한줄로 표현할 때 사용한다.*

```js
let age = 20;
let message = age >= 18 ? "성인" : 미성년자 ;
console.log(message);

//출력 : 성인
```
</details>

　
# 📒 반복문(Loops)

<details>
 <summary></summary>

*같은 작업을 여러번 실행할 때 사용된다.*

## 1️⃣ for 문 (for Loop)
*가장 기본적인 반복문이며, 반복 횟수가 정해져 있을 때 사용하면 좋다.*
```js
//코드예시
//for(초기값 ; 조건식 ; 증감식){수행할 명령}으로 작성한다.

for(let i = 1 ; i<=5 ; i++){
   console.log(i)
};

//출력
//1
//2
//3
//4
//5
```

## 2️⃣ while 문 (while Loop)
*조건이 true인 동안 반복하는 문법이다.*
```js
let i = 1;
while(i <= 5){
  console.log(i)
  i++;
};

//출력
//1
//2
//3
//4
//5

//✅while 문은 조건이 false가 될 때까지 반복되기 때문에 탈출 조건을 꼭 만들어야 한다.
```

## 3️⃣ Do..while 문 
*while문과 비슷하지만 최소 한번은 실행되는게 특징이다.*
```js
let i = 1;

do{
  console.log(i);
  i++;
}while(i<=5);

//출력
//1
//2
//3
//4
//5

//✅while 문은 조건이 false가 될 때까지 반복되기 때문에 탈출 조건을 꼭 만들어야 한다.
```

## 4️⃣ for...of 문 
*배열,문자열 같은 데이터를 순회할 때 사용한다.*
```js
let fruits = ["🍎", "🍌", "🍇"];

for (let fruit of fruits) {
  console.log(fruit);
}

// 출력:
// 🍎
// 🍌
// 🍇

```

## 5️⃣ for...in 문
*객체(Object)의 키(key)를 순회할 때 사용한다.*
```js
let user = { name: "Chomi", age: 29, job: "developer" };

for (let key in user) {
  console.log(`${key}: ${user[key]}`);
}

// 출력:
// name: Alice
// age: 25
// job: developer

```
</details>
　

# 📕 배열(Array)
<details>
 <summary></summary>
*여러 개의 데이터를 하나의 변수에 저장할 수 있는 자료형이다.*

### 1️⃣ 배열 선언 및 초기화
```js
//배열 리터럴 방식
let fruits = ["🍎", "🍌", "🍇"];

//배열 생성자 방식
let fruits = new Array("🍎", "🍌", "🍇");
```
- 배열 리터럴 방식이 더 일반적이고 많이 사용된다.
- 배열 생성자 방식은 가독성이 떨어지고, 배열의 길이를 명시하지 않거나 빈 배열로 선언할 경우 예기치 않은 동작을 할 수 있다.

### 2️⃣ 배열의 특징
```js
//1.순서가 있다.(index)
let fruits = ["🍎", "🍌", "🍇"];
console.log(fruits[0]); // 🍎

//2.길이를 알 수 있다.(length)
let fruits = new Array("🍎", "🍌", "🍇");
console.log(fruis.length); // 3
```

### 3️⃣ 배열 메소드
*push=배열의 끝에 요소를 추가하는 메소드*

```js
let fruits = ["🍎", "🍌"];
fruits.push("🍇");
console.log(fruits); // ["🍎", "🍌", "🍇"]
```

*pop=배열의  마지막 요소를 제거하는 메소드*

```js
let fruits = ["🍎", "🍌", "🍇"];
fruits.pop();
console.log(fruits); // ["🍎", "🍌"]
```

*shift=배열의 첫 번째 요소를 제거하는 메소드*

```js
let fruits = ["🍎", "🍌", "🍇"];
fruits.shift();
console.log(fruits); // ["🍌", "🍇"]
```

*unshift=배열의 첫 번째 위치에 요소를 추가하는 메소드*

```js
let fruits = ["🍌", "🍇"];
fruits.unshift("🍎");
console.log(fruits); // ["🍎", "🍌", "🍇"]
```

*concat=배열을 합치는 메소드*

```js
let fruits1 = ["🍎", "🍌"];
let fruits2 = ["🍇", "🍓"];
let allFruits = fruits1.concat(fruits2);
console.log(allFruits); // ["🍎", "🍌", "🍇", "🍓"]
```

*indexOf=배열에서 특정 값이 처음 나오는 인덱스를 반환하는 메소드*

```js
let fruits1 = ["🍎", "🍌"];
let fruits2 = ["🍇", "🍓"];
let allFruits = fruits1.concat(fruits2);
console.log(allFruits); // ["🍎", "🍌", "🍇", "🍓"]
```

*forEach=배열의 각 요소에 대해 지정된 함수를 실행하는 메소드*
```js
let fruits1 = ["🍎", "🍌"];
let fruits2 = ["🍇", "🍓"];
let allFruits = fruits1.concat(fruits2);
console.log(allFruits); // ["🍎", "🍌", "🍇", "🍓"]
```

*map=배열의 각 요소를 변형하여 새로운 배열을 생성하는 메소드*
```js
let fruits = ["🍎", "🍌", "🍇"];
let upperFruits = fruits.map(fruit => fruit.toUpperCase());
console.log(upperFruits); // ["🍎", "🍌", "🍇"]
```

*filter=배열에서 조건에 맞는 요소만 추출하여 새로운 배열을 생성하는 메소드*
```js
let fruits = ["🍎", "🍌", "🍇", "🍉"];
let filteredFruits = fruits.filter(fruit => fruit !== "🍌");
console.log(filteredFruits); // ["🍎", "🍇", "🍉"]
```

*reduce=배열의 모든 요소를 하나의 값으로 합치는 메소드*
```js
let numbers = [1, 2, 3, 4];
let sum = numbers.reduce((accumulator, currentValue) => accumulator + currentValue, 0);
console.log(sum); // 10

```
　
### 4️⃣ 배열 복사하기
*배열의 복사에는 얕은복사,깊은 복사가 있다.*

✅얕은복사(Shallow Copy)
```js
//1️⃣할당방식
let arr1 = [1,2,3];
let arr2 = arr1; //얕은 복사 시도!
arr2.push(4); //arr2에 요소 추가

console.log(arr1);//[1,2,3,4](원본이 변하니 주의 !)
console.log(arr2);//[1,2,3,4]


//2️⃣slice() 방식
let arr1 = [1, 2, 3];
let arr2 = arr1.slice(); // 새로운 배열 생성

arr2.push(4);
console.log(arr1); // [1, 2, 3] (원본 유지)
console.log(arr2); // [1, 2, 3, 4]
// ❗slice를 사용하면 원본배열 유지 가능하다!


//3️⃣concat()방식
let arr1 = [1, 2, 3];
let arr2 = [].concat(arr1); // 새로운 배열 생성

arr2.push(4);
console.log(arr1); // [1, 2, 3]
console.log(arr2); // [1, 2, 3, 4]


//4️⃣스프레드 연산자 방식
let arr1 = [1, 2, 3];
let arr2 = [...arr1]; // 새로운 배열 생성

arr2.push(4);
console.log(arr1); // [1, 2, 3]
console.log(arr2); // [1, 2, 3, 4]

```

✅깊은복사(Deep Copy)

*깊은 복사는 배열 안에 객체나 배열이 중첩되어 있는 경우 원본과 완전히 독립적인 복사본을 만드는 방식이다.*

```js
//1️⃣ JSON.parse(JSON.stringify())방식
let arr1 = [[1, 2, 3], [4, 5, 6]];
let arr2 = JSON.parse(JSON.stringify(arr1));

arr2[0].push(100);

console.log(arr1); // [[1, 2, 3], [4, 5, 6]] (원본 유지)
console.log(arr2); // [[1, 2, 3, 100], [4, 5, 6]]


//2️⃣ lodash의 cloneDeep사용
import _ from 'lodash';

const arr = [{ a: 1 }, { b: 2 }];

const deepCopy = _.cloneDeep(arr);
deepCopy[0].a = 99;

console.log(arr);      // [{ a: 1 }, { b: 2 }]
console.log(deepCopy); // [{ a: 99 }, { b: 2 }]

```

⛔ 얕은 복사는 상대적으로 간단하게 가능하지만 중첩된 객체는 복사되지 않는다 !

⛔ 객체가 포함된 배열을 완전히 복사하려면 깊은 복사 방식을 사용해야 한다.
</details>

　
# 📘 함수(Functions)
<details>
 <summary></summary>
*특정 작업을 수행하는 코드 블록이다.*

## 1️⃣ 함수 선언 방식
### 함수 선언문(Function Declaration)
- function 키워드를 사용해 선언하는 방식
- 호이스팅(hoistiong) 발생 (선언 전에 호출 가능)

```js
// 호출이 선언보다 앞에 있어도 동작함
console.log(sum(2, 3)); // 5 (정상 실행)

function sum(a, b) {
  return a + b;
}
```

### 함수 표현식(Function Expression)
- 함수를 변수에 저장하는 방식
- 호이스팅(hoistiong) 발생, TDZ 존재 (선언 전에 호출하면 에러 발생)

```js
const sayHello = function(){
  console.log("Hello")
}

sayHello(); //Hello!
```


### 화살표 함수(Arrow Function)
- 화살표 문법을 사용하는 함수
- this 바인딩이 없음 (일반 함수와의 차이점)

```js
const sayHello = () => {
  console.log("Hello")
}

sayHello(); //Hello!
```

## 2️⃣ 매개변수,반환값
### 매개변수(Parameters)
```js
function greet(name){
  console.log("hello, ${name}!");
}

greet("Chomi")
```

### 반환값(Return)
```js
function add(a,b){
  return a+b;
}

const result = add(3,7);
console.log(result;) //10

```



## 3️⃣ 콜백 함수(Callback Function)
*함수를 다른 함수의 인수로 전달하는 방식*
*비동기 처리,이벤트 처리 등에 많이 사용된다.*

```js
function greet(name, callback) {
  console.log(`Hello, ${name}!`);
  callback();
}

function afterGreet() {
  console.log("Nice to meet you!");
}

greet("Chomi", afterGreet);
// Hello, Chomi!
// Nice to meet you!

```

## 4️⃣ 함수와 this
### 일반 함수에서 this
this는 전역 객체(브라우저에선 window)를 가리킨다
```js
function showThis(){
  console.log(this);
}

showThis(); //window(브라우저 환경)
```

### 객체의 메서드에서 this
메서드 내부의 this는 해당 객체를 가리킨다
```js
const obj = {
  name : Chomi,
  sayName:function(){
    console.log(this.name)
  }
}

obj.sayName(); //Chomi
```
### 화살표 함수에서 this
화살표 함수는 자신만의 this를 가지지 않는다.
상위 스코프의 this를 그대로 사용한다.
```js
const obj = {
  name: "Chomi",
  sayName: () => {
    console.log(this.name);  // `this`는 전역 객체를 가리킴
  }
};

obj.sayName();  // undefined (전역에 name 없음)

```
</details>

　
# 📗 객체(Objects)
<details>
 <summary></summary>
*키(key)와 값(value)으로 이루어진 데이터 구조.*


## 1️⃣ 객체 생성 방법
### 1) 객체 리터럴()
가장 일반적인 객체 생성 방식.
```js
const person = {
  name : "Chomi",
  age : 30,
  greet:function(){
    console.log(`Hello, my name is ${this.name}`);
  }
};

console.log(person.name);  // "Chomi"
person.greet();  // "Hello, my name is Chomi"
```
### 2) new Object() 생성자
```js
const person = new Object();
person.name = "Chomi";
person.age = 25;
person.greet = function () {
  console.log(`Hello, my name is ${this.name}`);
};

console.log(person.name);  // "Chomi"
person.greet();  // "Hello, my name is Chomi"

```

### 3) 생성자 함수(Constructor Function)
비슷한 구조의 객체를 여러 개 만들 때 사용한다.
```js
function Person(name, age) {
  this.name = name;
  this.age = age;
  this.greet = function () {
    console.log(`Hello, my name is ${this.name}`);
  };
}

const person1 = new Person("Chomi", 30);
const person2 = new Person("Ppo", 28);

person1.greet(); // "Hello, my name is Chomi"
person2.greet(); // "Hello, my name is Ppo"

```

### 4) 클래스(Class)
ES6문법으로 class 키워드를 사용한 객체 생성 방식이다.
```js
class Person {
  constructor(name, age) {
    this.name = name;
    this.age = age;
  }

  greet() {
    console.log(`Hello, my name is ${this.name}`);
  }
}

const person1 = new Person("Chomi", 25);
person1.greet(); // "Hello, my name is Chomi"


```

## 2️⃣ 객체 프로퍼티(Property) 조작
### 📍 프로퍼티 접근
```js
console.log(person.name);  // 점 표기법
console.log(person["name"]); // 대괄호 표기법

```

### 📍 프로퍼티 접근
```js
person.job = "Developer"; // 추가
person.age = 26; // 수정

```

### 📍 프로퍼티 삭제
```js
delete person.age;

```


## 3️⃣ 객체 메서드(Object Methods)
객체 안에서 함수를 만들면 "메서드(method)" 라고 부른다.
```js
const cat = {
  name: "Ppo",
  sound: function () {
    console.log("Meow!");
  }
};

cat.sound(); // "Meow!"

//💡 또한메서드는 this를 이용해 객체 내부 속성에 접근 가능!

const dog = {
  name: "Mong",
  bark: function () {
    console.log(`${this.name} says woof!`);
  }
};

dog.bark(); // "Mong says woof!"

```

　
## 4️⃣ 객체 반복(iteration)
객체는 배열처럼 for 문으로 직접 순회할 수 없다.
대신 for...in 문을 사용하면 객체의 모든 키를 순회 할수 있다.
```js
const person = {
  name: "Chomi",
  age: 25,
  job: "Developer"
};

for (let key in person) {
  console.log(`${key}: ${person[key]}`);
}

// 출력:
// name: Chomi
// age: 25
// job: Developer

```

## 5️⃣ 객체의 this 바인딩
this는 호출 방식에 따라 가리키는 대상이 달라진다.
### 📌 일반 함수에서 this
- 전역 객체(window 또는 globalThis)를 가리킴
```js
function showThis() {
  console.log(this);
}
showThis(); // window (브라우저 환경)
```

### 📌 메서드에서 this
- 해당 객체를 가리킨다.
```js
const obj = {
  name: "Chomi",
  showThis: function () {
    console.log(this);
  }
};

obj.showThis(); // obj 객체 자체를 가리킴
```

### 📌 화살표 함수에서 this
- 화살표 함수는 this를 자체적으로 가지지 않고, 상위 스코프의 this를 그대로 사용한다.
```js
const obj = {
  name: "Chomi",
  showThis: () => {
    console.log(this); // 전역 객체 (window)
  }
};

obj.showThis();
```

## 6️⃣ 객체의 주요 메서드(Object Methods)
### 1) Object.keys(obj)
객체의 모든 키를 배열로 반환한다.
```js
const person = { name: "Chomi", age: 25 };
console.log(Object.keys(person)); // ["name", "age"]
```

### 2) Object.values(obj)
객체의 모든 값을 배열로 반환한다.
```js
console.log(Object.values(person)); // ["Chomi", 25]
```

### 3) Object.entries(obj)
[키,값] 쌍을 배열 형태로 반환
```js
console.log(Object.entries(person)); 
// [["name", "Chomi"], ["age", 25]]
```

### 4) Object.assign(target,source)
#### 객체 복사(얕은복사)
```js
const obj1 = { a: 1, b: 2 };
const obj2 = Object.assign({}, obj1);

console.log(obj2); // { a: 1, b: 2 }

//💡 ... 스프레드 연산자로도 가능

const obj3 = { ...obj1 };
console.log(obj3); // { a: 1, b: 2 }

```

## 7️⃣ 객체 복사 (얕은 복사 vs 깊은 복사)
### 📌얕은 복사(Shallow Copy)
- 객체 내부에 중첩된 객체가 있으면,참조값(주소)만 복사된다.
```js
const obj1 = { a: 1, b: { c: 2 } };
const obj2 = { ...obj1 };

obj2.b.c = 100;
console.log(obj1.b.c); // 100 (원본도 변경됨!)
```

### 📌깊은 복사(Deep Copy)
- 객체 내부의 모든 값까지 완전히 복사한다.
```js
const obj1 = { a: 1, b: { c: 2 } };
const obj2 = JSON.parse(JSON.stringify(obj1));

obj2.b.c = 100;
console.log(obj1.b.c); // 2 (원본 유지됨!)
```
</details>
　

# 📙 호이스팅(Hoisting)
<details>
 <summary></summary>

*호이스팅이란 JS에서 변수와 함수선언이 해당 코드가 실행되기 전에 메모리에 미리 할당되어 끌어올려지는 현상*

## 1️⃣ 변수의 호이스팅
### 📌 var 의 호이스팅
var로 선언된 변수는 "선언만" 호이스팅되고, 초기값은 호이스팅되지 않는다.
```js
console.log(name); // undefined
var name = "Chomi";
console.log(name); // "Chomi"

//💡 어떻게 동작하는가?
//실제로 실행될 때 다음과 같이 동작함

var name;   // 선언이 먼저 호이스팅됨 (값은 undefined)
console.log(name); // undefined
name = "Chomi";   // 값 할당
console.log(name); // "Chomi"
```

　
### 📌 let과 const의 호이스팅
let과 const도 호이스팅 되지만,TDZ(Temporal Dead zone,일시적 사각지대)가 존재하기 때문에 선언 전에 접근하면 오류가 발생한다.
```js
console.log(age); // ❌ ReferenceError: Cannot access 'age' before initialization
let age = 25;
console.log(age); // 25

//✅ 즉, let과 const도 선언은 끌어올려지지만, 초기화 전에는 접근 불가능하다
let age;
console.log(age); // ✅ undefined (선언 후 접근하면 문제없음)
```

　
## 2️⃣ 함수의 호이스팅
### 📌 함수 선언문(Function Declaration)
```js
greet(); // ✅ "Hello!"

function greet() {
  console.log("Hello!");
}
```
✅ 함수 선언문은 완전히 호이스팅되어, 선언 전에도 호출이 가능하다.

　
### 📌 함수 표현식(Function Expression)
```js
greet(); // ❌ TypeError: greet is not a function

var greet = function () {
  console.log("Hello!");
};

//✅ 변수처럼 선언만 호이스팅되므로, 선언 전에 호출하면 오류가 발생한다.
//💡 실제 실행 방식

var greet; // 선언만 호이스팅됨 (undefined)
greet(); // ❌ undefined() → TypeError 발생!
greet = function () {
  console.log("Hello!");
};

```

## 3️⃣ 클래스(Class) 호이스팅
```js
const person = new Person("Chomi"); // ❌ ReferenceError: Cannot access 'Person' before initialization

class Person {
  constructor(name) {
    this.name = name;
  }
}

```

- 클래스 선언은 let, const와 동일하게 TDZ 영향을 받는다.
- 즉, 선언 전에 접근 불가능하다