　

# 그래프
- 노드(정점)와 간선(엣지)로 이루어진 자료구조
- 정점끼리의 연결 관계를 표현할 수 있다.
- 예시: 지도, 소셜 네트워크 , 게임 맵

　
## 📌 기본용어
| 용어 | 설명 |
|--|--|
| 정점 | 데이터 하나(ex: 도시,사람 등) |
| 간선 | 정점과 정점을 연결하는 선(ex: 친구 관계, 도로 등) |
| 인접 | 두 정점이 간선으로 직접 연결되어 있음 |
| 무방향 그래프 | 간선에 방향 없음(양방향 관계) |
| 방향 그래프 | 간선에 방향이 있음(일방향 관계) |
| 가중치 그래프 | 간선에 비용/거리 등의 숫자가 있음|

　
## ✅ 그래프 구현 방법
### 1. 인접 행렬
- 2차원 배열로 저장한다.
- 정점이 몇번이랑 연결되어 있는지 0/1로 표기

```js
// 0-1-2 연결된 그래프
const graph = [
  [0, 1, 0], // 0번 정점: 1번과 연결
  [1, 0, 1], // 1번 정점: 0,2번과 연결
  [0, 1, 0], // 2번 정점: 1번과 연결
];

```
📌 특징
- 빠른 연결 여부 확인 O(1)
- 공간 낭비 있다.(정점이 많고 간선이 적으면 비효율적이다.)

　
### 2. 인접 리스트
- 각 정점이 연결된 정점을 배열에 저장한다.
```js
// 0-1-2 연결된 그래프
const graph = {
  0: [1],
  1: [0, 2],
  2: [1]
};

```
📌 특징
- 공간 효율 좋음 (간선이 적을 때 유리하다.)
- 연결 여부 확인 : O(정점의 연결 수)

　
## ✅ 그래프 탐색 알고리즘
### 1.DFS(깊이 우선 탐색)
- 한방향으로 쭉~ 파고 들어간다 (Stack 방식)
```js
function dfs(graph, start, visited = new Set()) {
  if (visited.has(start)) return;
  console.log(start);
  visited.add(start);
  for (const neighbor of graph[start]) {
    dfs(graph, neighbor, visited);
  }
}
```

### 2.BFS(너비 우선 탐색)
- 옆으로 옆으로 퍼져나감(Queue 방식)
```js
function bfs(graph, start) {
  const visited = new Set();
  const queue = [start];

  while (queue.length > 0) {
    const node = queue.shift();
    if (visited.has(node)) continue;
    console.log(node);
    visited.add(node);
    queue.push(...graph[node]);
  }
}

```

## ✅ 사용 예시
- 지도 경로 탐색(최단거리 : BFS)
- 추천 알고리즘 (친구의 친구 찾기)
- 순환 구조 찾기
- 웹 크롤링
- 게임에서 맵 이동 경로

　
## ✅정리
|항목|내용|
|--|--|
|그래프란?|정점 + 간선으로 이루어진 관계형 자료구조|
|구현 방법| 인접행렬/ 인접리스트|
|탐색 알고리즘|DFS/BFS|
|주요 사용처 | 지도,소셜네트워크,게임맵 등등|

