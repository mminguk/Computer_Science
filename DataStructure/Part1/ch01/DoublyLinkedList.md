# 더블 링크드 리스트
더블 링크드 리스트(Doubly Linked List)는 링크드 리스트의 탐색 기능을 개선한 자료구조이다.
더블 링크드 리스트의 노드는 자신의 앞에 있는 노드를 가리키는 포인터도 가지고 있어서 
뒤로는 물론 앞으로도 이동할 수 있기 때문에 링크드 리스트와는 다르게 양방향으로 탐색 가능하다. 

더블 링크드 리스트의 구조체는 다음과 같다.
```c
typedef int ElementType;

typedef struct tagNode{
    ElementType Data;
    struct tagNode* PrevNode;
    struct tagNode* NextNode;
}Node;
```

## 더블 링크드 리스트의 주요 연산

링크드 리스트의 연산과 다른 것이 없다. 이전 노드를 처리하는 기능이 더 추가되는 것 말고는 다를 것이  없다.

### 노드 생성/소멸 연산

기존 링크드 리스트의 생성/소멸 연산과 유사하다. 하나 차이가 있다면 생성한 노드의 PrevNode에 NULL을 대입하여 초기화하는 부분만 추가된 것이다.
다음은 노드를 생성하는 함수인 DLL_CreateNode이다
```c
Node* DLL_CreateNode(ElementType NewData) {
    Node* NewNode = (Node*)malloc(sizeof(Node));

    NewNode->Data = NewData;
    NewNode->PrevNode = NULL;
    NewNode->NextNode = NULL;

    return NewNode;
}
```

노드를 소멸시키는 연산은 링크드 리스트와 똑같다. 이를 처리하는 함수 DLL_DestroyNode는 다음과 같다
```c
void DLL_DestroyNode(Node* Node) {
    free(Node);
}
```

### 노드 추가 연산

링크드 리스트에서는 기존 테일의 NextNode 포인터가 새로 추가된 테일을 가리키도록 하면 끝이지만
더블 링크드 리스트에서는 새로운 테일의 PrevNode 포인터도 기존 테일의 주소를 가리키도록 해야 한다.
더블 링크드 리스트에서 노드를 추가하는 연산인 함수 DLL_AppendNode는 다음과 같다.
```c
void DLL_AppendNode(Node** Head, Node* NewNode) {
    if((*Head) == NULL) {
        *Head = NewNode;
    }
    else {
        Node* Tail = (*Head);
        while(Tail->NextNode!=NULL) {
            Tail = Tail->NextNode;
        }
        Tail->NextNode = NewNode;
        NewNode->PrevNode = Tail;
    }
}
```
### 노드 탐색 연산

노드 탐색을 하는 DLL_GetNodeAt() 함수도 링크드 리스트 버전을 그대로 사용한다.

```c
Node* DLL_GetNodeAt(Node* Head, int Location) {
    Node* Current = Head;
    while(Current!=NULL && (--Location)>=0) {
        Current = Current->NextNode;
    }
    return Current;
}
```

### 노드 삭제 연산

더블 링크드 리스트에서 삭제 연산은 4개의 포인터를 다뤄야 한다.

1. 삭제할 노드의 NextNode 포인터가 가리키던 노드를,
2. 이전 노드의 NextNode 포인터가 가리키게 바꾸고,
3. 삭제할 노드의 PrevNode 포인터가 가리키는 노드를,
4. 다음 노드의 PrevNode 포인터가 가리키게 한다.
5. 삭제할 노드의 NextNode와 PrevNode는 NULL로 초기화한다.

이를 구현한 DLL_RemoveNode() 함수는 다음과 같다.
```c
void DLL_RemoveNode(Node** Head, Node* Remove) {
    if((*Head) == Remove) {
        *Head = Remove->NextNode;
        if(((*Head)!=NULL))
            (*Head)->PrevNode = NULL;
        Remove->PrevNode = NULL;
        Remove->NextNode = NULL;
    }
    else {
        Node* Temp = Remove;
        if(Remove->PrevNode!=NULL) {
            Remove->PrevNode->NextNode = Temp->NextNode;
        }
        if(Remove->NextNode!=NULL) {
            Remove->NextNode->PrevNode = Temp->PrevNode;
        }

        Remove->PrevNode=NULL;
        Remove->NextNode=NULL;
    }
}
```

### 노드 삽입 연산

이 연산 역시도 삭제 연산보단 아니지만 복잡하다.

새로운 노드를 삽입할 때 PrevNode 포인터로는 이전 노드를, NextNode 포인터로는 다음 노드를 가리키게 한다. 
그리고 이전 노드의 NextNode 포인터와 다음 노드의 PrevNode 포인터는 새 노드를 가리키게 한다.

이를 구현한 DLL_InsertAfter() 함수는 다음과 같다.
```c
void DLL_InsertAfter(Node* Current, Node* NewNode) {
    NewNode->NextNode = Current->NextNode;
    NewNode->PrevNode = Current;

    if(Current->NextNode!=NULL) {
        Current->NextNode->PrevNode = NewNode;
        Current->NextNode = NewNode;
    }
}
```

### 노드 개수 세기 연산

더블 링크드 리스트의 노드 개수를 세는 DLL_GetNodeCount() 함수는 링크드 리스트의 SLL_GetNodeCount()와 이름만 빼고 동일하다. 
```c
int DLL_GetNodeCount(Node* Head) {
    unsigned int Count = 0;
    Node* Current = Head;
    while(Current!=NULL) {
        Current = Current->NextNode;
        Count++;
    }

    return Count;
}
```

### 더블 링크드 리스트 예제

```c
#include <stdio.h>
#include <stdlib.h>

typedef int ElementType;

typedef struct tagNode{
    ElementType Data;
    struct tagNode* PrevNode;
    struct tagNode* NextNode;
}Node;

Node* DLL_CreateNode(ElementType NewData);
void DLL_DestroyNode(Node* Node);
void DLL_AppendNode(Node** Head, Node* NewNode);
void DLL_InsertAfter(Node* Current, Node* NewNode);
void DLL_RemoveNode(Node** Head, Node* Remove);
Node* DLL_GetNodeAt(Node* Head, int Location);
int DLL_GetNodeCount(Node* Head);

Node* DLL_CreateNode(ElementType NewData) {
    Node* NewNode = (Node*)malloc(sizeof(Node));

    NewNode->Data = NewData;
    NewNode->PrevNode = NULL;
    NewNode->NextNode = NULL;

    return NewNode;
}

void DLL_DestroyNode(Node* Node) {
    free(Node);
}

void DLL_AppendNode(Node** Head, Node* NewNode) {
    if((*Head) == NULL) {
        *Head = NewNode;
    }
    else {
        Node* Tail = (*Head);
        while(Tail->NextNode!=NULL) {
            Tail = Tail->NextNode;
        }
        Tail->NextNode = NewNode;
        NewNode->PrevNode = Tail;
    }
}

void DLL_InsertAfter(Node* Current, Node* NewNode) {
    NewNode->NextNode = Current->NextNode;
    NewNode->PrevNode = Current;

    if(Current->NextNode!=NULL) {
        Current->NextNode->PrevNode = NewNode;
        Current->NextNode = NewNode;
    }
}

void DLL_RemoveNode(Node** Head, Node* Remove) {
    if((*Head) == Remove) {
        *Head = Remove->NextNode;
        if(((*Head)!=NULL))
        (*Head)->PrevNode = NULL;
        Remove->PrevNode = NULL;
        Remove->NextNode = NULL;
    }
    else {
        Node* Temp = Remove;
        if(Remove->PrevNode!=NULL) {
            Remove->PrevNode->NextNode = Temp->NextNode;
        }
        if(Remove->NextNode!=NULL) {
            Remove->NextNode->PrevNode = Temp->PrevNode;
        }
        
        Remove->PrevNode=NULL;
        Remove->NextNode=NULL;
    }
}

Node* DLL_GetNodeAt(Node* Head, int Location) {
    Node* Current = Head;
    while(Current!=NULL && (--Location)>=0) {
        Current = Current->NextNode;
    }
    return Current;
}


int DLL_GetNodeCount(Node* Head) {
    unsigned int Count = 0;
    Node* Current = Head;
    while(Current!=NULL) {
        Current = Current->NextNode;
        Count++;
    }

    return Count;
}

int main() {
    int i=0;
    int Count=0;
    Node* List=NULL;
    Node* NewNode=NULL;
    Node* Current=NULL;

    for(i=0;i<5;i++) {
        NewNode = DLL_CreateNode(i);
        DLL_AppendNode(&List, NewNode);
    }

    Count = DLL_GetNodeCount(List);
    for(i=0;i<Count;i++) {
        Current = DLL_GetNodeAt(List, i);
        printf("List[%d] : %d\n", i, Current->Data);
    }

    printf("\nInserting 3000 After [2]...\n");

    Current = DLL_GetNodeAt(List, 2);
    NewNode = DLL_CreateNode(3000);
    DLL_InsertAfter(Current, NewNode);

    Count = DLL_GetNodeCount(List);
    for(i=0;i<Count;i++) {
        Current = DLL_GetNodeAt(List, i);
        printf("List[%d] : %d\n", i, Current->Data);
    }

    printf("\nDestroying List...\n");

    Count = DLL_GetNodeCount(List);
    for(i=0;i<Count;i++) {
        Current = DLL_GetNodeAt(List, 0);
        if(Current!=NULL) {
            DLL_RemoveNode(&List, Current);
            DLL_DestroyNode(Current);
        }
    }
    return 0;
}
```
