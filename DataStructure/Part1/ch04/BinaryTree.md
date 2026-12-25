# 이진 트리
앞에서는 왼쪽 자식 - 오른쪽 형제 표현법을 이용해서 트리를 구현했다.
이번에는 하나의 노드가 자식 노드를 2개까지만 가질 수 있는 이진 트리이다. 
이진 트리를 이용한 훌륭한 알고리즘들이 개발되어 있으며, 수식을 트리 형태로 표현하여 계산하게 하는 수식 이진 트리와
아주 빠른 데이터 검색을 가능하게 하는 이진 탐색 트리가 예시이다.

## 이진 트리의 종류
- 포화 이진 트리
- 완전 이진 트리

모든 이진 트리 노드의 자식 수는 0, 1, 2 중 하나이며 잎 노드를 제외한 모든 노드가 자식을 둘씩 가진 이진 트리는 포화 이진 트리이며
포화 이진 트리로 진화하기 전 단계의 트리는 완전 이진 트리라고 부른다.
완전 이진 트리는 잎 노드들이 트리 왼쪽부터 차곡차곡 채워진 것이 특징이다.

이진 트리는 나무 모양의 자료를 담기 위한 자료구조가 아니라 컴파일러나 검색과 같은 알고리즘의 뼈대가 되는 특별한 자료구조이며 
특히 이진 트리를 이용한 검색에서는 트리의 노드를 완벽한 모습으로 유지해야 높은 성능이 나온다. 따라서 구조를 잘 아는 것이 중요하다

이외에도 높이 균형 트리와 완전 높이 균형 트리도 있다. 높이 균형 트리는 뿌리 노드를 기준으로 왼쪽 하위 트리와 오른쪽 하위 트리의 높이가 2 이상 차이 나지 않는 이진 트리이고
완전 높이 균형 트리는 뿌리 노드를 기준으로 왼쪽 하위 트리와 오른쪽 하위 트리의 높이가 같은 이진 트리를 가리킨다.

## 이진 트리의 순회

### 전위 순회

### 중위 순회

### 후위 순회

## 이진 트리의 기본 연산

### 노드 선언 연산

### 노드 생성/소멸 연산

### 전위 순회를 응용한 이진 트리 출력

### 중위 순회를 응용한 이진 트리 출력

### 후위 순회를 응용한 이진 트리 출력

### 전위 순회를 이용한 트리 소멸

## 이진 트리 예제
```c
//BinaryTree.h
#ifndef BINARY_TREE_H
#define BINARY_TREE_H
#include <stdio.h>
#include <stdlib.h>

typedef char ElementType;

typedef struct tagSBTNode {
    struct tagSBTNode* Left;
    struct tagSBTNode* Right;

    ElementType Data;
}SBTNode;

SBTNode* SBT_CreateNode(ElementType NewData);
void SBT_DestroyNode(SBTNode* Node);
void  SBT_DestroyTree(SBTNode* Node);

void SBT_PreorderPrintTree(SBTNode* Node);
void SBT_InorderPrintTree(SBTNode* Node);
void SBT_PostorderPrintTree(SBTNode* Node);

#endif
//--------------------
//BinaryTree.c

#include "BinaryTree.h"

SBTNode* SBT_CreateNode(ElementType NewData) {
    SBTNode* NewNode = (SBTNode*)malloc(sizeof(SBTNode));
    NewNode->Left=NULL;
    NewNode->Right=NULL;
    NewNode->Data=NewData;

    return NewNode;
}
void SBT_DestroyNode(SBTNode* Node) {
    free(Node);
}
void  SBT_DestroyTree(SBTNode* Node) {
    if(Node == NULL) 
        return;
    SBT_DestroyNode(Node->Left);

    SBT_DestroyNode(Node->Right);

    SBT_DestroyNode(Node);
}

void SBT_PreorderPrintTree(SBTNode* Node) {
    if(Node == NULL)
        return;

    printf(" %c", Node->Data);

    SBT_PreorderPrintTree(Node->Left);

    SBT_PreorderPrintTree(Node->Right);
}

void SBT_InorderPrintTree(SBTNode* Node) {
    if(Node == NULL)
        return;

    SBT_InorderPrintTree(Node->Left);

    printf(" %c", Node->Data);

    SBT_InorderPrintTree(Node->Right);
}
void SBT_PostorderPrintTree(SBTNode* Node) {
    if(Node == NULL) 
        return;

    SBT_PostorderPrintTree(Node->Left);

    SBT_PostorderPrintTree(Node->Right);

    printf(" %c", Node->Data);
}
//---------------
// Test_BinaryTree.c

#include "BinaryTree.h"

int main() {
    SBTNode* A = SBT_CreateNode('A');
    SBTNode* B = SBT_CreateNode('B');
    SBTNode* C = SBT_CreateNode('C');
    SBTNode* D = SBT_CreateNode('D');
    SBTNode* E = SBT_CreateNode('E');
    SBTNode* F = SBT_CreateNode('F');
    SBTNode* G = SBT_CreateNode('G');

    A->Left = B;
    B->Left = C;
    B->Right = D;

    A->Right = E;
    E->Left = F;
    E->Right = G;

    printf("Preorder ...\n");
    SBT_PreorderPrintTree(A);
    printf("\n\n");

    printf("Inorder ...\n");
    SBT_InorderPrintTree(A);
    printf("\n\n");

    printf("Postorder ...\n");
    SBT_PostorderPrintTree(A);
    printf("\n");

    SBT_DestroyTree(A);
    return 0;
}
```

실행 결과
```terminal
Preorder ...
 A B C D E F G

Inorder ...
 C B D A F E G

Postorder ...
 C D B F G E A
```
