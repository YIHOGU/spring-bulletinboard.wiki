# 급한대로 작성해놓고 정리는 추후에

# 1. TEST
기존 코드가 진행되는 그림을 파악하기 위해 임시로 삽입한 데이터 출력 시도.<br>
Controller와 Model을 하나씩 임시로 만든 테이블 Column으로 변경.<br>
### 에러1
**error: no suitable constructor found for **<br>
새롭게 Column명을 넣으면서 생긴 오류로 판단.<br>
기존 코드에 알맞은 값 삽입 후 해결.<br>
### 에러2
**error: cannot find symbol**<br>
새롭게 추가한 getNumber(),getContent(),getTitle(),getWrote_at()에서 나타나는 에러<br>
이러한 방식으로 추가하는 것이 틀린 것인지, jparepository를 확인해야하는 것인지 확인 중<br>
=>jparepository와는 상관없는 문제인것으로 판단. // 참고자료 : https://araikuma.tistory.com/329<br>
http.req 폴더의 SampleCreateRequest.java와 SampleUpdateRequest.java를 수정하여서 당장의 에러는 해결.<br>
### 에러3
실행 시 오류는 없는데 view에서 freemarker로 ${sample.title} 이런식으로 넣었을 때, 오류가 뜸.<br>
어떤 오류인지 파악을 위해 freemarker에 대한 심도깊은 학습을 진행해야 할 것으로 판단.<br>
<#List ~~~ > 으로 해야한다고 함.<br>
하지만 임시로 만든 Board 테이블의 자료를 읽어오질 못함.<br>
서버가 작동하는 것을 보면 Select 명령전달시 Sample0_.~~~~ 등으로 다른 테이블에서 불러옴<br>
이를 해결하기 위해 **밑에 사항**을 확인해봐야함.<br>

### 에러4
갑자기 MySQL 접속이 안됨<br>
ERROR 1045 (28000): Access denied for user 'root'@'localhost' (using password: YES)<br>
비밀번호를 변경한 적 없어서 흔히 인터넷에 있는 방법을 시도해봄<br>
1. mysqld --skip -grant 후 mysql 재가동<br>
ERROR 2003 (HY000): Can't connect to MySQL server on 'localhost' (10061) 라는 새로운 에러가 뜸
2. 관리도구-서비스를 통해 mysql 재가동<br>
역시 어림도 없음.<br>

=>어짜피 별 데이터 없어서 재설치하기로 함.<br>
재설치 중 기존 mysql과 겹쳐서 포트3306이 사용중이라는 에러가 떠서 resmon.exe 실행 후 mysqld.exe PID 알아냄<br>
cmd에서 taskkill /F /PID [PIDNUMBER] 을 통해서 삭제 후 재설치 및 접속 성공<br>

## 질문,확인해야할 것들
Sample 테이블이 아닌 임시로 만든 Board테이블에서 불러오려면<br>
새로운 Controller와 Model을 만들어서 사용해야 하는지?<br>
=> **Spring MVC 구조와 관련 코딩에 대해 제대로 이해하지 못한듯하다**
