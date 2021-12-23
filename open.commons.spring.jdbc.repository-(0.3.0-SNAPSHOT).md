Database(이하 DB)의 특정 Table에 해당하는 객체(Entity)를 정의하고, 이를 이용하여 CRUD를 자동으로 제공하는 것을 목표로 합니다.

# [IRepository<T>](https://github.com/parkjunhong/open-commons-spring-jdbc/blob/0.3.0-SNAPSHOT/src/main/java/open/commons/spring/jdbc/repository/IGenericRepository.java)

DBMS Table 모델에 기반하여 단순한 CRUD 기능을 정의한 인터페이스.

- getEntityType(): Entity 타입 제공
- getTableName(): 테이블 이름 제공
- insert(List&lt;T&gt;): [@ColumnValue](https://github.com/parkjunhong/open-commons-core/blob/1.8.0-SNAPSHOT/src/main/java/open/commons/annotation/ColumnValue.java) 어노테이션이 설정된 메소드를 이용하여 여러 개의 데이터 추가. (벌크 지원)
- insert(List&lt;T&gt;, int): [@ColumnValue](https://github.com/parkjunhong/open-commons-core/blob/1.8.0-SNAPSHOT/src/main/java/open/commons/annotation/ColumnValue.java) 어노테이션이 설정된 메소드를 이용하여 여러 개의 데이터 추가. (벌크 지원, 데이터 분할 크기 지원)
- insert(T): [@ColumnValue](https://github.com/parkjunhong/open-commons-core/blob/1.8.0-SNAPSHOT/src/main/java/open/commons/annotation/ColumnValue.java) 어노테이션이 설정된 메소드를 이용하여 여러 개의 데이터 추가.
- selectAll(): [IRepository.getTableName()](https://github.com/parkjunhong/open-commons-spring-jdbc/blob/0.3.0-SNAPSHOT/src/main/java/open/commons/spring/jdbc/repository/IGenericRepository.java)을 이용하여 모든 데이터 제공. 
- selectAll(int, int): [IRepository.getTableName()](https://github.com/parkjunhong/open-commons-spring-jdbc/blob/0.3.0-SNAPSHOT/src/main/java/open/commons/spring/jdbc/repository/IGenericRepository.java)을 이용하여 지정된 개수만큼  데이터 제공. 
- selectAll(int, int, String...): [IRepository.getTableName()](https://github.com/parkjunhong/open-commons-spring-jdbc/blob/0.3.0-SNAPSHOT/src/main/java/open/commons/spring/jdbc/repository/IGenericRepository.java)을 이용하여 지정된 개수만큼의 데이터를 정렬하여 제공. 
- selectAll(String...): [IRepository.getTableName()](https://github.com/parkjunhong/open-commons-spring-jdbc/blob/0.3.0-SNAPSHOT/src/main/java/open/commons/spring/jdbc/repository/IGenericRepository.java)을 이용하여 정렬된 데이터 제공. 


# [AbstractGenericRepository<T>](https://github.com/parkjunhong/open-commons-spring-jdbc/blob/0.3.0-SNAPSHOT/src/main/java/open/commons/spring/jdbc/repository/AbstractGenericRepository.java)

[IRepository<T>](https://github.com/parkjunhong/open-commons-spring-jdbc/blob/0.3.0-SNAPSHOT/src/main/java/open/commons/spring/jdbc/repository/IGenericRepository.java)의 기본 기능을 구현한 최상위 추상 클래스이다.

또한, 데이터 생성, 조회, 삭제, 변경을 위한 다양한 기능을 제공하고 있다.


