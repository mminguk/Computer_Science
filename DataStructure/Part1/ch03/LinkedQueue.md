# 링크드 큐(LinkedQueue)

큐 ADT에는 순환 큐 말고도 링크드 큐도 있다.

링크드 큐는 순환 큐보다 직관적으로 구현할 수 있다. 
링크드 큐의 각 노드는 이전 노드에 대한 포인터를 이용해 연결하기 때문에 삽입 연산과 제거 연산 구현이 쉽다.
또한 링크드 큐는 순환 큐와 다르게 용량 제한이 없기 때문에 큐의 포화상태를 확인할 필요가 없다.
그러나 순환 큐보다는 느리다. malloc()과 free()를 사용하기 때문이다. 따라서 큐의 크기를 미리 정할수 있고 고성능이 요구되는 상황에는 순환 큐가 유리하다.

## 링크드 큐의 기본 연산

링크드 큐는 비교적으로 직관적인 설계와 구현이 가능하다.

### 링크드 큐와 노드 선언

링크드 큐의 노드는 다음과 같이 데이터 필드와 다음 노드를 가리키는 포인터로 구성된다.
```c
typedef struct tagNode{
    char* Data;
    struct tagNode* NextNode;
}Node;
```

링크드 큐 구조체는 큐의 전단을 가리키는 Front, 큐의 후단을 가리키는 Rear, 노드의 개수를 나타내는 Count로 이루어 진다.
```c
typedef struct tagLinkedQueue{
  Node* Front;
  Node* Rear;
  int Count;
}LinkedQueue;
```

### 링크드 큐 생성/소멸 연산

링크드 큐 생성 함수는 LQ_CreateQueue()이며 소멸 함수는 LQ_DestroyQueue()이다.

LinkedQueue 구조체를 자유 저장소에 저장하고 이 구조체의 각 필드를 초기화한다.
링크드 큐 생성 함수는 다음과 같다.
```c
void LQ_CreateQueue(LinkedQueue** Queue) {
  (*Queue) = (LinkedQueue*)malloc(sizeof(LinkedQueue));

  (*Queue)->Front=NULL;
  (*Queue)->Rear =NULL;
  (*Queue)->Count=0;
}
```

다음은 링크드 큐의 소멸을 담당하는 LQ_DestroyQueue() 함수는 
큐 내부에 있는 모든 노드를 자유 저장소에서 제거하고 큐를 자유 저장소에서 제거한다.
```c
void LQ_DestroyQueue(LinkedQueue* Queue) {
  while(!LQ_IsEmpty(Queue)) {
    Node* Popped = LQ_Dequeue(Queue);
    LQ_DestroyNode(Popped);
  }
  free(Queue);
}
```

### 노드 삽입 연산

후단에 새로운 노드를 붙이는 것만으로 간단히 구현할 수 있다.
링크드 큐의 삽입 연산을 담당하는 LQ_Enqueue()는 다음과 같다.
```c
void LQ_Enqueue(LinkedQueue* Queue, Node* NewNode) {
  if(Queue->Front == NULL) {
    Queue->Front = NewNode;
    Queue->Rear = NewNode;
    Queue->Count++;
  }
  else {
    Queue->Rear->NextNode = NewNode;
    Queue->Rear = NewNode;
    Queue->Count++;
  }
}
```

### 노드 제거 연산

전단 뒤에 있는 노드를 새로운 전단으로 만들고 전단이었던 노드의 포인터를 호출자에게 반환하면 된다.
제거 연산을 수행하는 LQ_Dequeue()는 다음과 같다.
```c
Node* LQ_Dequeue(LinkedQueue* Queue) {
  Node* Front = Queue->Front;
  if(Queue->Front->NextNode == NULL) {
    Queue->Front=NULL;
    Queue->Rear=NULL;
  }
  else {
    Queue->Front = Queue->Front->NextNode;
  }
  Queue->Count--;

  return Front;
}
```

## 링크드 큐 예제

```c
//LinkedQueue.h
#ifndef LINKED_QUEUE_H
#define LINKED_QUEUE_H

#include<stdio.h>
#include<string.h>
#include<stdlib.h>

typedef struct tagNode{
  char* Data;
  struct tagNode* NextNode;
}Node;

typedef struct tagLinkedQueue{
  Node* Front;
  Node* Rear;
  int Count;
}LinkedQueue;

//함수 원형

void LQ_CreateQueue(LinkedQueue** Queue);
void LQ_DestroyQueue(LinkedQueue* Queue);

Node* LQ_CreateNode(char* Data);
void LQ_DestroyNode(Node* _Node);

void LQ_Enqueue(LinkedQueue* Queue, Node* NewNode);
void LQ_Dequeue(LinkedQueue* Queue);

int LQ_IsEmpty(LinkedQueue* Queue);
#endif
```

```c
//LinkedQueue.c 
#include "LinkedQueue.h"
//위에 글 참고
```
```c
//Test_LinkedQueue.c
#include "LinkedQueue.h"

int main() {
  Node* Popped;
  LinkedQueue* Queue;

  LQ_CreateQueue(&Queue);

  LQ_Enqueue(Queue, LQ_CreateNode("abc"));
  LQ_Enqueue(Queue, LQ_CreateNode("def"));
  LQ_Enqueue(Queue, LQ_CreateNode("efg"));
  LQ_Enqueue(Queue, LQ_CreateNode("hij"));

  printf("Queue Size:%d\n", Queue->Count);

  while(LQ_IsEmpty(Queue) == 0) {
    Popped = LQ_Dequeue(Queue);

    printf("Dequeue: %s \n", Popped->Data);
    LQ_DestroyNode(Popped);
  }

  LQ_DestroyQueue(Queue);

  return 0;
}

```
