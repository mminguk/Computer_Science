# 자바 환경 설정 및 시작
자바를 공부하는 데 필요한 환경을 설정하고 프로젝트 생성을 해볼 것이다.
## JDK 설치하기
homebrew를 통해 jdk를 설치해볼 것이다.

먼저 brew update라는 명령어를 작성해서 업데이트 기능이 정상적으로 동작하는 지 살펴본다.
```
brew update
```
확인했다면 다음에는 jdk를 검색해야 한다. 

```
brew search jdk
```
다양한 jdk 버전이 나오는 데 나의 경우에는 openjdk@17을 사용할 것이다.
다음과 같이 명령어를 작성하면 된다.
```
brew install openjdk@17
```
여기까지 하면 jdk 설치가 완료된다. 그렇지만 아직 끝나지 않았다. 환경 변수를 설정해줘야한다.
```
echo 'export PATH="/opt/homebrew/opt/openjdk@17/bin:$PATH"' >> ~/.zshrc
echo 'export JAVA_HOME="/opt/homebrew/opt/openjdk@17"' >> ~/.zshrc
source ~/.zshrc
java -version
```
자바 버전이 뜨면 성공이다. 
## intellij 설치하기
앞에서 했던거보다 간단하다. intellij 사이트에 들어가서 그냥 설치를 하면 된다.
https://www.jetbrains.com/ko-kr/idea/download
## HelloWorld 출력하기
먼저 새 프로젝트를 만들어야 한다.
<img width="460" height="235" alt="스크린샷 2026-12-19 오후 5 02 53" src="https://github.com/user-attachments/assets/78e13d03-975e-4774-9aa5-9b548724fb6f" />

여기서 프로젝트 버튼을 누르면 된다. 

누르면 다음과 같은 창이 뜬다. 
<img width="815" height="698" alt="스크린샷 2026-12-19 오후 5 05 33" src="https://github.com/user-attachments/assets/de58e666-5711-499c-9923-9183b0f32169" />

원하는 프로젝트 이름을 작성하고 생성하면 된다.

다음으로 처음 생성할때 있던 파일 삭제하고 같은 위치에 ch01이라는 패키지를 생성한다. 

그 안에 _01_HelloWorld 클래스를 생성한다.

다음과 같이 코드를 작성하여 HelloWorld가 잘 나오는지 확인한다.
```
public static void main(String[] args) {
        System.out.println("HelloWorld");
    }
```
