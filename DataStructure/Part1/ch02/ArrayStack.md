# 배열로 구현하는 스택
배열 기반 스택은 스택 생성 초기에 사용자가 부여한 용량만큼 노드를 한꺼번에 생성한다. 
최상위 노드의 위치를 나타내는 변수를 두고 삽입과 제거 연산을 수행한다.

## 배열 기반 스택과 스택의 노드 표현

스택의 노드는 다음과 같이 데이터만 담는 구조체로 표현된다.
```c
typedef int ElementType;

typedef struct tagNode {
  ElementType Data;
}Node;
```
다음은 스택 구조체이다. 배열 기반 스택은 용량, 최상위 노드 위치, 노드 배열 이 세 가지의 필드를 가지고 있어야 한다.

용량은 스택이 얼마만큼의 노드를 가질 수 있는 지 알기 위해 사용된다. 

최상위 노드의 위치는 삽입/제거 연산을 할 때 최상위 노드에 접근할 수 있게 도와준다.

노드 배열은 스택에 쌓이는 노드를 보관하는 데 사용된다.

이러한 필드의 요구 사항을 반영한 구조체는 다음과 같다.
```c
typedef struct tagArrayStack {
  int Capacity;
  int Top;
  Node* Nodes
}ArrayStack;
```

Nodes 포인터는 자유 저장소에 할당된 배열을 가리키는 용도로 사용할 것이다.

## 배열 기반 스택의 기본 연산
삽입과 제거 연산 이외에 스택을 구축하고 유지하는 데 도움을 주는 연산들도 존재한다.

### 스택 및 노드 생성/소멸 연산

스택을 생성하고 노드를 받아들일 공간을 준비하는 AS_CreateStack() 함수는 다음과 같이 구현된다.
```c
void AS_CreateStack(ArrayStack** Stack, int Capacity) {
  (*Stack) = (ArrayStack*)malloc(sizeof(ArrayStack));

  (*Stack)->Nodes = (Node*)malloc(sizeof(Node)*Capacity);

  (*Stack)->Capacity = Capacity;
  (*Stack)->Top = -1;
}
```
ArrayStack 구조체와 스택의 용량을 나타내는 노드 개수 두 가지 매개변수로 이루어져 있다.
여기서 Top을 -1로 초기화한 이유는 첫 번째 배열 요소를 가리키는 첨자가 0이므로 비어 있는 최상위 위치가 이것보다 작아야 하기 때문이다.

스택 내의 노드와 스택의 삭제를 수행하는 As_DestroyStack()함수는 다음과 같다
```c
void AS_DestroyStack(ArrayStack* Stack) {
  free(Stack->Nodes);

  free(Stack);
}
```

### 노드 삽입 연산

최상위 노드의 인덱스에서 1을 더한 곳에 새 노드를 입력하도록 구현한다.

삽입 연산을 수행하는 AS_Push() 함수는 다음과 같다.
```c
void AS_Push(ArrayStack* Stack, ElementType Data) {
  Stack->Top++;
  Stack->Nodes[Stack->Top].Data = Data;
}
```

### 노드 제거 연산

삽입 연산에서는 최상위 노드의 인덱스 값을 1만큼 올렸다면 제거 연산에서는 이 값을 1만큼 낮추도록 구현하면 된다.
또한 최상위 노드에 있던 데이터는 호출자에 반환되어야 한다.

제거 연산을 수행하는 AS_Pop() 함수는 다음과 같다.
```c
ElementType AS_Pop(ArrayStack* Stack) {
  int Position = Stack->Top--;
  return Stack->Nodes[Position].Data;
}
```

## 배열 기반 스택 예제

이 예제에는 앞서 언급했던 스택을 구축하고 유지하는 데 도움을 주는 함수들도 포함되어 있다.
```c
#include <stdio.h>
#include <stdlib.h>

typedef int ElementType;

typedef struct tagNode {
    ElementType Data;
}Node;

typedef struct tagArrayStack {
    int Capacity;
    int Top;
    Node* Nodes;
}ArrayStack;

void AS_CreateStack(ArrayStack** Stack, int Capacity);
void AS_DestroyStack(ArrayStack* Stack);
void AS_Push(ArrayStack* Stack, ElementType Data);
ElementType AS_Pop(ArrayStack* Stack);
ElementType AS_Top(ArrayStack* Stack);
int AS_GetSize(ArrayStack* Stack);
int AS_IsEmpty(ArrayStack* Stack);

void AS_CreateStack(ArrayStack** Stack, int Capacity) {
    (*Stack) = (ArrayStack*)malloc(sizeof(ArrayStack));
    (*Stack)->Nodes = (Node*)malloc(sizeof(Node)*Capacity);
    
    (*Stack)->Capacity = Capacity;
    (*Stack)->Top= -1;
}
void AS_DestroyStack(ArrayStack* Stack) {
    free(Stack->Nodes);
    free(Stack);
}
void AS_Push(ArrayStack* Stack, ElementType Data) {
    Stack->Top++;
    Stack->Nodes[Stack->Top].Data=Data;
}
ElementType AS_Pop(ArrayStack* Stack) {
    int Postion = Stack->Top--;
    return Stack->Nodes[Postion].Data;
}
ElementType AS_Top(ArrayStack* Stack) {
    return Stack->Nodes[Stack->Top].Data;
}
int AS_GetSize(ArrayStack* Stack) {
    return Stack->Top + 1;
}
int AS_IsEmpty(ArrayStack* Stack) {
    return (Stack->Top == -1);
}

int main()
{
    int i=0;
    ArrayStack* Stack = NULL;
    AS_CreateStack(&Stack, 10);
    
    AS_Push(Stack, 3);
    AS_Push(Stack, 37);
    AS_Push(Stack, 11);
    AS_Push(Stack, 12);
    
    printf("Capacity: %d, Size: %d, Top:%d\n\n", Stack->Capacity, AS_GetSize(Stack), AS_Top(Stack));
    
    for(i=0;i<4;i++) {
        if(AS_IsEmpty(Stack)) 
            break;
        
        printf("Popped: %d, ", AS_Pop(Stack));
        
        if(!AS_IsEmpty(Stack)) {
            printf("Current Top: %d\n", AS_Top(Stack));
        }
        else {
            printf("Stack is Empty!\n");
        }
    }

    AS_DestroyStack(Stack);
    return 0;
}
```
