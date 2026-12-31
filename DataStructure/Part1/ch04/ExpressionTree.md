# 수식 트리

수식 트리(Expression Tree)는 그 이름처럼 수식을 표현하는 이진 트리이며 수식 이진 트리(Expression Binary Tree)라고 부르기도 한다

수식 트리는 다음 두 가지 규칙을 가진다.
1. 피연산자는 잎 노드다.
2. 연산자는 뿌리 노드 또는 가지 노드이다.

1 * 2 + (7 - 8)은 다음과 같이 수식 트리로 표현할 수 있다.

```text
        +
       /  \
      *    -
     / \   / \
    1   2  7  8
```

뿌리 노드와 가지 노드 모두 피연산자를 양쪽 자식으로 가진다. 여기에서 피연산자는 수일수도 있고 또 다른 식일수도 있다.

이 예시에선 뿌리 노드 +는 수식 (1 * 2)와 수식 (7 - 8)을 피연산자를 가지고 있다.
따라서 뿌리 노드를 연산자로, 왼쪽 하위 노드 수식 트리의 결괏값과 오른쪽 하위 수식 트리의 결괏값을 피연산자로 하여 계산을 수행하면 전체 수식의 계산 결과를 얻을 수 있다.

하위 수식도 마찬가지다. 하위 수식 트리가 잎 노드라면 노드에 담긴 수를 피연산자로 삼는다.

이처럼 수식 트리는 가장 아래에 있는 하위 수식 트리로부터 수 또는 계산 결괏값을 병합해 올라가는 과정을 반복하며 계산을 수행한다. 

## 수식 트리 구축 방법

수식 트리에 적합한 노드 순회 방법은 후위 순회이며, 이를 기반으로 다음과 같은 과정으로 동작하는 알고리즘을 사용할 것이다.
1. 수식을 뒤에서부터 읽어나가며 토큰을 취힌다.
2. 수식에서 제일 뒤에 있는 토큰으로 뿌리 노드 생성한다.
3. 읽어낸 토큰이 연산자인 경우, 가지 노드를 생성하며 이 토큰 다음에 따라오는 2개의 토큰으로 오른쪽 자식, 왼쪽 자식 노드 생성한다.
4. 다음 토큰도 연산자인 경우, 하위 트리가 완성된 후 읽어낸 토큰으로 왼쪽 자식 노드를 생성한다.
5. 읽어낸 토큰이 피연산자이면, 잎 노드를 생성한다.

예시: 12*78-+
해당 후위식에서 가장 마지막 토큰을 취해 뿌리 노드를 생성한다.
```text
        +
       / \
```
이제 다음 토큰 2개를 읽어 자식으로 만들어서 붙어야 한다. 토큰을 하나씩 읽어 숫자인지 연산자인지 확인해야 한다.

다음 토큰은 '-'이다. 이 토큰도 또 다른 2개의 토큰이 필요하다. + 연산자의 오른쪽 자식 노드로 들어간다.
```text
        +
       / \
         -
```
'-'연산자도 2개의 토큰이 필요하다. 다음 두 개는 8,7이므로 각각 오른쪽, 왼쪽 자식으로 둔다.
```text
        +
       / \
          -
         / \
        7   8
``` 
다음 토큰은 '*'이다. '+' 노드의 왼쪽 자식으로 둔다
```text
        +
       / \
      *   -
         / \
        7   8
``` 
'*' 노드의 자식 노드로 1,2를 넣는다.
```text
        +
       /  \
      *    -
    /  \   / \
    1  2  7   8
``` 

## 수식 트리의 구현
### 수식 트리 구축
입력된 후위 표기식으로부터 수식 트리를 만드는 함수는 ET_BuildExpressionTree() 함수이다.

먼저 후위 표기식을 뒤부터 읽어 토큰 하나를 분리한다. 읽어낸 토큰이 연산자면 방금 읽어낸 연산자 토큰을 
노드에 연결하고 바로 이어서 ET_BuildExpressTree()를 두 번 호출하여 뒤따라오는 피연산자 둘을 연산자 노드 양쪽 자식으로 연결한다. 

처음 읽은 토큰이 피연산자면 해당 토큰을 노드에 입력하고 함수를 반환한다.
```c
void ET_BuildExpressionTree(char* PostfixExpression, ETNode** Node) {
    int len = strlen(PostfixExpression);
    char Token = PostfixExpression[len - 1];
    PostfixExpression[len-1] = '\0';
    switch (Token)
    {
    case '+': case '-': case '*': case'/':
        (*Node) = ET_CreateNode(Token);
        ET_BuildExpressionTree(PostfixExpression, &(*Node)->Right);
        ET_BuildExpressionTree(PostfixExpression, &(*Node)->Left);
        break;
    
    default:
        (*Node) = ET_CreateNode(Token);
        break;
    }
}
```

### 수식 트리 계산 
수식 트리를 이용해 계산을 수행하는 ET_Evaluate() 함수이다.
토큰이 연산자일 때는 트리의 바닥부터 계산 결과를 병합하여 올라가도록 노드의 양쪽 자식에 대하여 ET_Evaluate()를 재귀 호출한다.
재귀 호출한 함수가 값을 반환하면 왼쪽 수식 트리의 계산 결과는 Left 변수에 오른쪽 수식 트리의 계산 결과는 Right 변수에 저장된다. 

토큰이 피연산자인 경우에는 토큰에 담겨 있던 값을 수로 변환해서 반환하면 된다.
```c
double ET_Evaluate(ETNode* Tree) {
    char Temp[2];

    double Left = 0;
    double Right = 0;
    double Result = 0;

    if(Tree == NULL) 
        return 0;
    
    switch(Tree->Data) {
        case '+': case '-': case '*': case '/':
            Left = ET_Evaluate(Tree->Left);
            Right = ET_Evaluate(Tree->Right);

            if(Tree->Data == '+') Result = Left + Right;
            else if(Tree->Data == '-') Result = Left - Right;
            else if(Tree->Data == '*') Result = Left * Right;
            else if(Tree->Data == '/') Result = Left / Right;

            break;
        default:
            memset(Temp, 0, sizeof(Temp));
            Temp[0] = Tree->Data;
            Result = atof(Temp);
            break;
    }    
    return Result;
}
```

## 수식 트리 예제 프로그램
```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef char ElementType;

typedef struct tagETNode {
    struct tagETNode* Left;
    struct tagETNode* Right;

    ElementType Data;
}ETNode;

ETNode* ET_CreateNode(ElementType NewData);
void ET_DestroyNode(ETNode* Node);
void ET_DestroyTree(ETNode* Root);

void ET_PreorderPrintTree(ETNode* Node);
void ET_InorderPrintTree(ETNode* Node);
void ET_PostorderPrintTree(ETNode* Node);
void ET_BuildExpressionTree(char* PostfixExpression, ETNode** Node);
double ET_Evaluate(ETNode* Tree);

ETNode* ET_CreateNode(ElementType NewData) {
    ETNode* NewNode = (ETNode*)malloc(sizeof(ETNode));
    NewNode->Left = NULL;
    NewNode->Right = NULL;
    NewNode->Data = NewData;

    return NewNode;
}
void ET_DestroyNode(ETNode* Node) {
    free(Node);
}
void ET_DestroyTree(ETNode* Root) {
    if(Root == NULL) 
        return;

    ET_DestroyTree(Root->Right);
    ET_DestroyTree(Root->Left);
    ET_DestroyNode(Root);
}

void ET_PreorderPrintTree(ETNode* Node) {
    if(Node == NULL) 
        return;
    
    printf(" %c", Node->Data);

    ET_PreorderPrintTree(Node->Left);
    ET_PreorderPrintTree(Node->Right);    
}
void ET_InorderPrintTree(ETNode* Node) {
    if(Node == NULL) 
        return;
    
    printf("(");
    ET_InorderPrintTree(Node->Left);

    printf(" %c", Node->Data);

    ET_InorderPrintTree(Node->Right);
    printf(")");
}
void ET_PostorderPrintTree(ETNode* Node) {
    if(Node == NULL) 
        return;
    
    ET_PostorderPrintTree(Node->Left);
    ET_PostorderPrintTree(Node->Right);

    printf(" %c", Node->Data);
}
void ET_BuildExpressionTree(char* PostfixExpression, ETNode** Node) {
    int len = strlen(PostfixExpression);
    char Token = PostfixExpression[len - 1];
    PostfixExpression[len-1] = '\0';
    switch (Token)
    {
    case '+': case '-': case '*': case'/':
        (*Node) = ET_CreateNode(Token);
        ET_BuildExpressionTree(PostfixExpression, &(*Node)->Right);
        ET_BuildExpressionTree(PostfixExpression, &(*Node)->Left);
        break;
    
    default:
        (*Node) = ET_CreateNode(Token);
        break;
    }
}
double ET_Evaluate(ETNode* Tree) {
    char Temp[2];

    double Left = 0;
    double Right = 0;
    double Result = 0;

    if(Tree == NULL) 
        return 0;
    
    switch(Tree->Data) {
        case '+': case '-': case '*': case '/':
            Left = ET_Evaluate(Tree->Left);
            Right = ET_Evaluate(Tree->Right);

            if(Tree->Data == '+') Result = Left + Right;
            else if(Tree->Data == '-') Result = Left - Right;
            else if(Tree->Data == '*') Result = Left * Right;
            else if(Tree->Data == '/') Result = Left / Right;

            break;
        default:
            memset(Temp, 0, sizeof(Temp));
            Temp[0] = Tree->Data;
            Result = atof(Temp);
            break;
    }    
    return Result;
}

int main() {
    ETNode* Root = NULL;

    char PostfixExpression[20] = "71*52-/";
    ET_BuildExpressionTree(PostfixExpression, &Root);

    printf("preorder...\n");
    ET_PreorderPrintTree(Root);
    printf("\n\n");

    printf("inorder...\n");
    ET_InorderPrintTree(Root);
    printf("\n\n");

    printf("postorder...\n");
    ET_PostorderPrintTree(Root);
    printf("\n");

    printf("Evaluation Result: %f \n", ET_Evaluate(Root));

    ET_DestroyTree(Root);

    return 0;
}
```
실행 결과
```terminal
preorder...
 / * 7 1 - 5 2

inorder...
((( 7) *( 1)) /(( 5) -( 2)))

postorder...
 7 1 * 5 2 - /
Evaluation Result: 2.333333 
```
