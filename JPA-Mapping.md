# JPA Mapping 관계
방향 - 단방향/양방향  
다중성 - 다대일, 일대다, 일대일, 다대다  
연관관계의 주인 - 양방향으로 방향성을 가질 때 누가 주인인가?  

# 주요 연관 관계
**@ManyToOne** - 다대일 관계 Mapping  
**@OneToMany(mappedBy="")** - 일대다 관계 매핑, mappedBy 속성으로 주인 지정  
**@OneToOne** - 일대일 관계 Mapping  
**@ManyToMany** - 다대다 관계 Mapping  
@JoinColumn(name="") - 외래키 Mapping 시 사용  
@JoinTable - 다대다 관계를 풀기 위한 연결테이블 사용시 별로 Entity 생성 없이 Mapping  

# FetchType
연관 관계에 있는 Entity들을 모두 가지고 온다. EAGER 전략  
연관 관계에 있는 Entity를 가져오기 않고, getter로 접근할 때 가져온다. LAZY 전략  
Ex) 만약 Board와 Reply라는 Entity가 있고, 이들은 1:N관계이다.  
Board Entity를 조회했을경우 Reply Entity를 같이 로딩할 수 있지만 진짜 Board Entity만 조회할 목적으로 하면 불필요한 작업이 생겨서 성능이 떨어질 수 있다.  
이 때, LAZY를 사용한다면 Board Entity만 가져올 수 있다.

# Cascading 방식
영속성(전이)이라고도 한다.  
객체와 연관된 또 다른 객체 사이의 관계에 대한 것으로 이해함. (DB Cascade 옵션과 동일 개념으로)  
ㄴ> Entity의 상태 변화를 전파?전이? 시키는 옵션.  
@OneToMany나 @ManyToOne에 옵션으로 줄 수 있다.  
TYPE 종류로는 PERSIST, MERGE, REFRESH, REMOVE, DETACH, ALL이 있다.  
CascadeType.PERSIST - 저장 시에만 전이  
CascadeType.MERGE - 병합 시에만 전이  
CascadeType.REFRESH - refresh() 호출 시 전이  
CascadeType.REMOVE - 삭제 시에만 전이  
CascadeType.DETACH - 부모 Entity가 detach() 수행 시, 연관된 Entity도 detach()상태가 되어 변경사항 적용 안 됨    
CascadeType.ALL - 모든 Cascade 적용함    

## 현재 프로젝트 User, Board, Reply 관점에서 매핑 관계
디테일한 속성은 생략 후 표현  
![image](https://user-images.githubusercontent.com/45706618/84982403-9d7f2e00-b171-11ea-9e03-95f79a7d83c9.png)

User [1 : N] Board  
User [1 : N] Reply  
Board [1 : N] Reply  
@ManyToOne과 @OneToMany 사용  
mappedBy속성을 ERD 화살표대로 설계  
게시글을 읽을 경우 댓글도 함께 표시되어야 함 (Eager 타입)  
User가 삭제될 때, Board와 Reply도 함께 삭제되어야 함 [실제로 삭제가 아닌 비활성화 플래그 사용] (REMOVE 타입)  
Board가 삭제될 때,Reply도 함께 삭제되어야 함 [ " ] (REMOVE 타입)    
