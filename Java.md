# JAVA Study
* 자바 공부하면서 쌔롭게 배운 것들 정리
   
## 자바 플레이 그라운드   

### Github Wiki 작성법 및 Github commit의 필요성.
  * markdown 작성법, eclipse와 Github 연결 방법 등. 

### eclipse Java project.  
1. cmd + N 으로 new project 만들 수 있음.   
2. java project 검색하여 create.   
3. 다시 cmd + N, class 검색하여 class 생성.
4. cmd + F11 로 Debug.
   
### eclipse로 Git 사용하는 방법.   
1. Project 우클릭, team에서 share project 클릭.
2. Repository 위치 지정(create or use).
3. 다시 team에서 Add to index 클릭.
4. team -> commit눌러 commit할 파일 정하고, commit 메시지 작성.
5. team -> push main branch 해주면 됨.   

  * 참고) eclipse에서 Github 로그인 시 비밀번호는 Github 비밀번호가 아니라 Github에서 token 만들어 사용해야 함.
  * 참고2) Add to index란? Working tree에 있는 변경, 수정한 파일 중 commit할 파일을 선택하는 작업이 바로 Add to index or 스테이징이라 표현하는 작업임. (참고) https://backlog.com/git-tutorial/kr/intro/intro1_4.html)   
  * 참고3) eclipse에서 Git 사용하기: https://javafactory.tistory.com/1473.  
   
### 구구단 프로젝트 만들기
* 구구단 프로젝트 따라 or 힌트만 보고 만들면서 자바의 기본 문법과 이클립스 사용법을 익힘.
  * 변수, 기본 타입, 배열, 입출력, 조건문, 반복문, 메서드, 클래스 등.   
https://github.com/JinsuYeo/Java/commits/main/Java-Playground/Gugudan

### Java Project 만들어보면서 생각한 것들.
1. name hiding은 C, C++의 특징인 듯. Java는 블록 안에서 블록 밖에서 이미 선언된 동일한 변수 이름 사용 불가능함.
```
// ex)
int i = 0; // 이 있을 때.
int j = 0;
for(int i = 0; i < N; i++); // 처럼 사용 불가능 함.
{
  int j = 0;
}
```
2. 배열이름.length 로 배열 크기 가져올 수 있음. C++(vector.length())와 헷갈릴 듯.   
3. Java의 클래스는 대문자로 시작, 메서드는 소문자로 시작하는 것이 관례.   
4. cmd + shift + F 로 자동 정렬 가능.   


## 자바의 정석   
   
### 01. 자바를 시작하기 전에   
   
* 자바의 중요한 특징은 운영체제에 독립적이라는 것.   
  * 자바 응용프로그램은 운영체제나 하드웨어가 아닌 JVM하고만 통신.
  * JVM은 운영체제에 종속적.   
  * '한번 작성하면, 어디서나 실행된다.'   
* 서버 쪽 프로그래밍을 위한 Servlet과 JSP가 많이 사용되고 있음.   
* 가비지컬렉터가 자동으로 메모리 관리해줌.   
* 동적 로딩을 지원하여 실행 시 모든 클래스가 로딩되지 않고 필요한 시점에 클래스를 로딩하여 사용할 수 있다는 장점.  
    
* javac.exe: 자바 컴파일러, 자바 소스코드를 바이트 코드(.class)로 컴파일 함.   
* java.exe: 자바 인터프리터, 컴파일러가 생성한 바이트 코드를 해석하고 실행.   
  * 바이트코드: JVM이 이해할 수 있는 기계어, JVM은 바이트코드를 해당 OS의 기계어로 변환하여 OS에 전달.   
  * .java -> javac.exe(컴파일) -> .class -> java.exe(실행) -> 프로그램 실행   

### 02. 변수   

> 변수란, 단 하나의 값을 저장할 수 있는 '메모리 공간'.   
> 변수의 초기화란, 변수를 사용하기 전에 처음으로 값을 저장하는 것.   

* 기본형 변수는 실제 값(data) 저장(모두 8개).
  * boolean, char, byte, short, int, long, float, double.
  * boolean을 제외한 나머지 7개의 기본형은 서로 연산과 변환이 가능. 
  * int, double이 정수형, 실수형의 default data type임.
  * char은 자바에서 2byte(유니코드를 사용하므로).
  * float의 정밀도는 7자리, double은 정밀도가 15자리.

* 참조형 변수는 주소를 값으로 가짐.
  * 참조 변수는 null 또는 객체의 주소를 값으로 가짐.
```
// ex) 참조형 변수의 초기화
Date today = new Date(); // Date 객체 생성, 그 주소를 today에 저장.
```
  * C, C++의 포인터처럼 생각하면 될 듯.
* 자바는 C와 달리 참조형 변수간의 연산 불가능.

* 상수는 변수 선언 방법에서 변수 앞에 키워드 final을 앞에 붙여 선언함. 
```
  final int MAX_SPEED = 10;
```
  * 상수는 선언과 동시에 초기화해야 함.
  * 상수의 이름은 모두 대문자로 하는 것이 관례. '_'로 구분.

* 리터럴: 그 자체로 값을 의미하는 것.
  * 상수는 리터럴에 의미있는 이름을 붙여 이해, 수정 쉽게 민들어줌.

* 리터럴에도 타입이 존재.
  * ex) long -> 100L, float -> 10.00f
  * 타입이 달라도 저장 범위가 넓은 타입에 좁은 타입의 값을 저장하는 것은 허용됨.
    * but 값의 크기에 상관없이 double 타입의 리터럴을 float 타입의 변수에 저장할 수 없음.

* 문자열 리터럴은 ""를 허용, 문자 리터럴은 '' 허용 X.
* 원래 문자열 리터럴(String)은 객체이므로 객체를 생성하는 new 연산자 사용해야하지만(String 변수이름 = new String(" ");), String 변수이름 = " "; 처럼도 사용 가능. 
* 덧셈으로 문자열 결합 가능.
  * 피연산자 중 어느 한쪽이 String이면 나머지 한쪽을 먼저 String으로 변환한 뒤 두 String을 결합함.   
    * 이를 이용해 기본형 타입의 값을 문자열로 변환할 때 ""를 더해주면 됨. ex) 7 + "", "" + 7 -> "7"

* printf를 이용해 형식화된 출력 가능.
  * C와 거의 동일(flag나 specifier 등).
  * 10진수를 2진수로 출력해주는 지시자는 없기 때문에, 정수를 이진 문자열로 변환해주는 'Integer.toBinaryString(int i)'를 사용해야 함. -> %s 사용.
```
 // ex
   System.out.printf("%s", Integer.toBinaryString(num));
```
  * C언어와 달리 char 타입을 %d 로 출력 불가능 (int)로 형변환 해서 출력해야 함.

* %f 는 소수점 이하 6자리 까지만 출력. 소수점 이하 7자리에서 반올림 됨.
* %.8s 는 문자열의 왼쪽에서 8글자를 출력하라는 뜻.

* Scanner 클래스의 nextLine() 메서드를 호출하면, 입력대기 상태에 있다가 Enter를 누르면 입력한 내용이 문자열로 반환됨.
  * Integer.parseInt() 메서드로 문자열을 int로 변환.
 
> byte는 데이터의 기본 단위.
> 워드는 CPU가 한번에 처리할 수 있는 데이터의 크기.
  * 32bit(4byte) or 64bit(8byte).  
  * 참고) nibble: 4bit(16진수의 한자리)를 저장할 수 있는 단위.

#### 실수의 진법 변환
##### 10진 소수점 수를 2진 소수점 수로 변환하는 방법.
1. 10진 소수에 2를 곱한다.
2. 위의 결과에서 소수부만 가져다가 다시 2를 곱한다. 
3. 1과 2의 과정을 소수부가 0이 될 때까지 반복한다.
4. 위의 결과에서 정수부만을 위에서 아래로 순서대로 적고 '0'을 앞에 붙이면 된다.

ex) 0.625(10) == 0.101(2).  
0.625 * 2 = 1.**25**   
0.**25** * 2 = 0.**5**  
0.**5** * 2 = 1.**0** (소수부가 0이 됨)   
-> **1**.25, **0**.5, **1**.0에서 순서대로 101을 적고 앞에 0을 붙이면 0.625(10) -> 0.101(2)가 됨.

##### 2진 소수점 수를 10진 소수점 수로 변환하는 방법.
  ex) 0.101(2) -> 0.625(10)  
``` 
0.101(2) = 1*2^-1 + 0*2^-2 + 1*2^-3   
         = 1*0.5 + 0*0.25 + 1*0.125
         = 0.625(10)
```



