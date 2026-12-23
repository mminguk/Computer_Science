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

링크드 리스트의 테일 노드 뒤에 새로운 노드를 만들어 연결하는 연산이다.

1. SLL_Create() 함수를 통해 추가할 노드를 만들고
2. 새로 생성한 노드의 주소를 테일의 NextNode에 저장한다.

이를 구현한 함수 SLL_AppendNode()는 다음과 같다.

```c
void SLL_AppendNode(Node** Head, Node* NewNode) {
  if((*Head) == NULL) {
    *Head = NewNode;
  }
  else {
    Node* Tail = (*Head);
    while(Tail->NextNode!=NULL) {
      Tail = Tail->NextNode;
    }
    Tail->NextNode = NewNode;
  }
}
```
매개변수가 Node** 인 것도 있다. 그 이유는 Head가 List를 가리키는 주소이기 때문이다. 

### 노드 탐색 연산

링크드 리스트의 노드 탐색은 비효율적이다. 
배열과 비교해보면 이해가 쉽다. 배열에서는 어떤 요소에 접근하고 싶을 때, 해당 요소의 첨자를 입력하면 된다.
그러나 링크드 리스트는 헤드부터 시작해서 다음 노드에 대한 포인터를 징검다리 삼아 차근차근 노드의 개수만큼 거쳐야만 원하는 요소에 접근할 수 있다. 
노드 탐색 연산을 구현한 함수 SLL_GetNodeAt()은 다음과 같다.
```c
Node* SLL_GetNodeAt(Node* Head, int Location) {
  Node* Current = Head;
  while(Current!=NULL && (--Location)>=0) {
    Current = Current->NextNode;
  }
  return Current;
}
```

### 노드 삭제 연산

링크드 리스트 내 임의의 노드를 제거하는 연산이다.
노드가 삭제되는 과정은 두 단계로 이루어진다.
1. 삭제하고자 하는 노드를 찾고
2. 해당 노드의 다음 노드를 이전 노드의 NextNode 포인터에 연결하면 삭제된다.
이를 구현한 함수 SLL_RemoveNode()는 다음과 같다.
```c
void SLL_RemoveNode(Node** Head, Node* Remove) {
  if((*Head) == Remove) {
    *Head=Remove->NextNode;
  }
  else {
    Node* Current = *Head;
    while(Current!=NULL && Current->NextNode != Remove) {
      Current = Current->NextNode;
    }
    if(Current!=NULL) 
      Current->NextNode = Remove->NextNode;
  }
}
```
제거한 노드는 소멸시켜야 한다.
### 노드 삽입 연산

노드와 노드 사이에 새로운 노드를 끼워 넣는 연산이다.
이를 수행하는 함수 SLL_InsertAfter()는 다음과 같다.
```c
void SLL_InsertAfter(Node* Current, Node* NewNode) {
  NewNode->NextNode = Current->NextNode;
  Current->NextNode = NewNode;
}
```

### 노드 개수 세기 연산

링크드 리스트 내에 존재하는 노드의 개수를 세어 그 결과를 반환하는 연산이다.
이를 구현한 함수 SLL_GetNodeCount()는 다음과 같다.
```c
int SLL_GetNodeCount(Node* Head) {
  int Count = 0;
  Node* Current = *Head;
  while(Current!=NULL) {
    Current = Current->NextNode;
    Count++;
  }
  return Count;
}
```

## 링크드 리스트의 장단점

- 장점:
  - 새로운 노드의 추가, 삽입, 삭제가 쉽고 빠르다.
  - 현재 노드의 다음 노드를 얻어오는 연산에 대해서는 비용이 발생하지 않는다
- 단점:
  - 다음 노드를 가리키는 포인터때문에 각 노드마다 추가적인 메모리가 필요하다(32비트->4바이트, 64바이트->8바이트 추가 필요)
  - 특정 위치에 있는 노드에 접근하기 위한 비용이 크며 시간도 많이 걸린다.
  
정리하면 링크드 리스트는 레코드의 추가, 삽입, 삭제가 잦지만 조회는 드문 곳에서 사용하기 적합하다.

