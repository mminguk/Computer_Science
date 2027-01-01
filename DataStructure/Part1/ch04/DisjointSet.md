# 분리 집합

집합의 정의는 특정 조건에 맞는 원소의 모임이다. 분리 집합은 서로 공통된 원소를 갖지 않는, 즉 교집합을 갖지 않는 복수의 집합을 의미한다.
2개 이상의 집합을 일컬을 때만 사용할 수 있다. 분리 집합에는 교집합은 있을 수 없고 오로지 합집합만 있다. 

이러한 분리 집합을 활용할 수 있는 예시가 있다. 

도서 판매 관리 프로그램이 있다. 책의 가격 정보는 다음과 같은 자료구조로 정의했다.
```c
typedef struct tagBookPrice {
  unsigned long ISBN; // 책의 나타내는 고유 식별 번호
  unsigned long Price; // 가격 정보
}
```

어느 날 가게 홍보를 위해 베스트셀러 책에 한정하여 할인 행사를 진행하기로 했다. 한가지 문제가 있는데 할인 행사는 임시적인것이기 때문에 BookPrice 구조체의 Price값을 바꿔서는 안된다. 
이러한 상황에서 분리 집합을 이용하면 쉽게 해결할 수 있다.

이처럼 분리집합은 "원소 또는 개체가 어느 집합에 소속되어 있는가?"라는 정보를 바탕으로 무언가를 하는 알고리즘에 응용될 수 있다.

## 분리 집합 표현
보통의 트리와 이진 트리는 부모가 자식을 가리키는 포인터를 가지고 있는 것과 달리 분리 집합은 자식이 부모를 가리킨다.
쉽게 생각하면 뿌리 노드는 집합 그 자체이고, 뿌리 노드 자신을 포함한 트리 내의 모든 노드는 그 집합에 소속된다. 

다음은 분리 집합 노드의 구조체이다.
```c
typedef struct tagDisjointSet {
  struct tagDisjointSet* Parent;
  void* Data;
}
```

## 분리 집합의 기본 연산
분리 집합의 연산은 두 가지만 기억하면 된다. 바로 합집합과 집합 탐색 연산이다. 분리 집합의 목적은 원소가 어느 집합에 귀속되어 있는지 쉽게 알아내는 데 있다. 그래서 다른 연산이 필요하지 않다.

### 합집합 연산
합집합은 두 집합을 더하는 연산이다.

분리 집합을 이루는 트리 내의 모든 노드는 뿌리 노드가 나타내는 집합 안에 있다는 것을 이용하면 쉽게 해결할 수 있다.
```c
void DS_UnionSet(DisjointSet* Set1, DisjointSet* Set2) {
    Set2 = DS_FindSet(Set2);
    Set2->Parent = Set1;
}
```

### 집합 탐색 연산
분리 집합의 탐색은 집합에서 원소를 찾는 것이 아니라 원소가 속한 집합을 찾는 연산이다. 찾고자 하는 원소가 어떤 집합에 속해 있는 지 알려면 이 원소가 속한 트리의 뿌리 노드를 찾으면 된다.
```c
DisjointSet* DS_FindSet(DisjointSet* Set) {
    while(Set->Parent!=NULL) {
        Set = Set->Parent;
    }

    return Set;
}
```
## 분리 집합 예제 프로그램
```c
#include <stdio.h>
#include <stdlib.h>

typedef struct tagDisjointSet{
    struct tagDisjointSet* Parent;
    void* Data;
} DisjointSet;

void DS_UnionSet(DisjointSet* Set1, DisjointSet* Set2);
DisjointSet* DS_FindSet(DisjointSet* Set);
DisjointSet* DS_MakeSet(void* NewData);
void DS_DestroySet(DisjointSet* Set);

void DS_UnionSet(DisjointSet* Set1, DisjointSet* Set2) {
    Set2 = DS_FindSet(Set2);
    Set2->Parent = Set1;
}

DisjointSet* DS_FindSet(DisjointSet* Set) {
    while(Set->Parent!=NULL) {
        Set = Set->Parent;
    }

    return Set;
}

DisjointSet* DS_MakeSet(void* NewData) {
    DisjointSet* NewNode = (DisjointSet*)malloc(sizeof(DisjointSet));
    NewNode->Data = NewData;
    NewNode->Parent = NULL;

    return NewNode;
}
void DS_DestroySet(DisjointSet* Set) {
    free(Set);
}

int main() {
    int a=1, b=2, c=3, d=4;
    DisjointSet* Set1 = DS_MakeSet(&a);
    DisjointSet* Set2 = DS_MakeSet(&b);
    DisjointSet* Set3 = DS_MakeSet(&c);
    DisjointSet* Set4 = DS_MakeSet(&d);

    printf("Set1 == Set2 : %d\n", DS_FindSet(Set1) == DS_FindSet(Set2));

    DS_UnionSet(Set1, Set3);
    printf("Set1 == Set3 : %d\n", DS_FindSet(Set1) == DS_FindSet(Set3));

    DS_UnionSet(Set3, Set4);
    printf("Set3 == Set4 : %d\n", DS_FindSet(Set3) == DS_FindSet(Set4));

    return 0;

}
```
실행 결과
```terminal
Set1 == Set2 : 0
Set1 == Set3 : 1
Set3 == Set4 : 1
```
