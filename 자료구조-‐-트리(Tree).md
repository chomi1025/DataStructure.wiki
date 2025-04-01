　

# 🌳 트리(Tree)
- 계층적인 데이터를 표현할 때 사용되는 자료구조이다.
- 루트 노드를 기준으로 여러 자식 노드들이 분기되어 나가는 구조로 일종의 나무 모양을 생각하면 된다.

　
## 📌 트리 구조의 기본 용어
- **노드(Node)** : 트리에서 데이터를 담고 있는 요소
- **루트(Root)** : 트리의 가장 최상위 노드, 트리의 시작점.
- **자식(Child)** : 특정 노드에서 분기된 노드.
- **부모(Parent)** : 자식을 가진 노드.
- **형제(Sibling)** : 같은 부모를 가진 노드들.
- **리프(Leaf)** : 자식이 없는 노드, 트리의 끝에 위치한 노드.
- **깊이(Depth)** : 루트에서 해당 노드까지의 경로 길이.
- **높이(Height)** : 트리에서 가장 깊은 노드까지의 경로 길이.

　
## 📌 트리 구조의 특징
- 트리는 계층적인 관계를 표현하는데 적합하다
- 트리가 사용되는 다양한 분야 : 파일 시스템,HTML 문서 구조,게임 개발
- 트리 구조는 한 노드가 여러 자식을 가질 수 있고, 각 자식은 또 다른 자식을 가질 수 있다.

　
## 📌 트리 구현 예시(자바스크립트)
자바스크립트로 트리를 구현할 때는 노드 객체를 만들고, 그 객체에 자식 노드를 추가하는 방식으로 구성할 수 있다.

```js
class TreeNode {
  constructor(value) {
    this.value = value;  // 노드에 저장할 데이터
    this.children = [];  // 자식 노드들
  }

  // 자식 노드 추가
  addChild(childNode) {
    this.children.push(childNode);
  }

  // 자식 노드 출력
  printNode() {
    console.log(this.value);
    for (let child of this.children) {
      child.printNode();  // 자식 노드 재귀적으로 출력
    }
  }
}

// 트리 예시
const root = new TreeNode("엄마");
const dad = new TreeNode("아빠");
const me = new TreeNode("나");
const child1 = new TreeNode("동생1");
const child2 = new TreeNode("동생2");
const myChild = new TreeNode("나의 자녀");

// 트리 구조 구성
root.addChild(dad);
root.addChild(me);
dad.addChild(child1);
dad.addChild(child2);
me.addChild(myChild);

// 트리 출력
root.printNode();

// 트리 출력 예시
엄마
아빠
동생1
동생2
나
나의 자녀

```


### 🎉 트리구조 결과

![image](https://github.com/user-attachments/assets/b1ff9722-0bd8-4c5a-8d2b-f16d518ac9da)
