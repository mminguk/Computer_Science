# 링크드 리스트
링크드 리스트는 리스트를 구현하는 여러 가지 기법 중에서도 가장 간단한 방법으로 꼽히는 자료구조이다.

데이터를 보관하는 필드, 다음 노드와 연결 고리 역할을 하는 포인터로 이루어진다.
## 링크드 리스트의 노드 표현
링크드 리스트의 노드를 C언어로 표현하면 다음과 같은 구조체로 나타낼 수 있음
```c
typedef int ElementType;

struct Node {
  ElementType Data;
  struct Node* NextNode;
};
```
이렇게 정의된 구조체의 인스턴스를 만들려면 항상 struct 키워드를 앞에 붙여야하기 때문에

다음과 같이 별칭을 사용하여 구현할 것이다.
```c
typedef int ElementType;

typedef struct tagNode {
  ElementType Data;
  struct Node* NextNode;
}Node;
```
이렇게 선언한 Node 구조체의 인스턴스는 다음과 같이 선언한다.
```c
Node MyNode;
```
## 링크드 리스트의 주요 연산
링크드 리스트에는 다음 두 가지 연산이 필요하다
- 자료구조를 구축하기 위한 연산
  - 노드 생성/소멸(CreateNode/DestroyNode)
  - 노드 추가(AppendNode)
  - 노드 삭제(RemoveNode)
  - 노드 삽입(InsertAfter, InsertNewHead)
- 자료구조에 저장된 데이터를 활용하기 위한 연산
  - 노드 탐색(GetNodeAt)
### 노드 생성/소멸 연산
링크드 리스트의 노드를 생성하기 위해서는 자유 저장소에 생성해야 한다.

자유 저장소를 활용하려면 메모리를 할당하는 malloc()함수가 필요하다.

```c
void* malloc(size_t size);
```
malloc()의 매개변수 size는 malloc()이 할당해야 하는 메모리의 크기이다.

```c
Node* NewNode = (Node*)malloc(sizeof(Node));
```
이를 활용해서 노드를 생성하는 함수인 SSL_CreateNode()를 구현할 것이다.
```c
Node* SLL_CreateNode(ElementType NewData) {
  Node* NewNode = (Node*)malloc(sizeof(Node));

  NewNode -> Data = NewData;
  NewNode -> NextNode = NULL;

  return NewNode; 
}
```
노드의 소멸을 구현하기 위해서는 free()함수를 사용하면 된다.

이를 활용하여 노드를 소멸시키는 함수인 SSL_DestroyNode()를 구현할 것이다.
```c
void SLL_DestroyNode(Node* Node) {
  free(Node);
}
```
### 노드 추가 연산

### 노드 탐색 연산

### 노드 삭제 연산

### 노드 삽입 연산

### 노드 개수 세기 연산

## 링크드 리스트의 장단점


