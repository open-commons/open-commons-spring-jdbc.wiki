Database(이하 DB)의 특정 Table에 해당하는 객체(Entity)를 정의하고, 이를 이용하여 CRUD를 자동으로 제공하는 것을 목표로 합니다.

# 주요 클래스
## [IRepository&lt;T&gt;](https://github.com/parkjunhong/open-commons-spring-jdbc/blob/0.3.0-SNAPSHOT/src/main/java/open/commons/spring/jdbc/repository/IGenericRepository.java)

DBMS Table 모델에 기반하여 단순한 CRUD 기능을 정의한 인터페이스.

### [중요 메소드]
- ```getEntityType()```: Entity 타입 제공
- ```getTableName()```: 테이블 이름 제공
- ```insert(List<T>)```: [@ColumnValue](https://github.com/parkjunhong/open-commons-core/blob/1.8.0-SNAPSHOT/src/main/java/open/commons/annotation/ColumnValue.java) 어노테이션이 설정된 메소드를 이용하여 여러 개의 데이터 추가. (벌크 지원)
- ```insert(Lis<T>, int)```: [@ColumnValue](https://github.com/parkjunhong/open-commons-core/blob/1.8.0-SNAPSHOT/src/main/java/open/commons/annotation/ColumnValue.java) 어노테이션이 설정된 메소드를 이용하여 여러 개의 데이터 추가. (벌크 지원, 데이터 분할 크기 지원)
- ```insert(T)```: [@ColumnValue](https://github.com/parkjunhong/open-commons-core/blob/1.8.0-SNAPSHOT/src/main/java/open/commons/annotation/ColumnValue.java) 어노테이션이 설정된 메소드를 이용하여 여러 개의 데이터 추가.
- ```selectAll()```: ```IRepository<T>.getTableName()```을 이용하여 모든 데이터 제공. 
- ```selectAll(int, int)```: ```IRepository<T>.getTableName()```을 이용하여 지정된 개수만큼  데이터 제공. 
- ```selectAll(int, int, String...)```: ```IRepository<T>.getTableName()```을 이용하여 지정된 개수만큼의 데이터를 정렬하여 제공. 
- ```selectAll(String...)```: ```IRepository<T>.getTableName()```을 이용하여 정렬된 데이터 제공. 


## [AbstractGenericRepository&lt;T&gt;](https://github.com/parkjunhong/open-commons-spring-jdbc/blob/0.3.0-SNAPSHOT/src/main/java/open/commons/spring/jdbc/repository/AbstractGenericRepository.java)

[IRepository<T>](https://github.com/parkjunhong/open-commons-spring-jdbc/blob/0.3.0-SNAPSHOT/src/main/java/open/commons/spring/jdbc/repository/IGenericRepository.java)의 기본 기능을 구현한 최상위 추상 클래스로서, 데이터 생성, 조회, 삭제, 변경을 위한 다양한 기능을 제공하고 있습니다.

### [CRUD 지원 메소드]
```proected``` 접근자로 제공하고 있는 CRUD 지원 메소드들은 DAO 인터페이스에서 정의한 기능을 구현한 메소드에서 호출하는 함수들로써,\
파라미터 또는 메소드 정보를 전달받아 쿼리를 자동으로 생성하여 실행합니다.\
DAO 구현 클래스에서 정의한 메소드의 파라미터 중에 [@JdbcVariableBinder](https://github.com/parkjunhong/open-commons-spring-jdbc/blob/0.3.0-SNAPSHOT/src/main/java/open/commons/spring/jdbc/repository/annotation/JdbcVariableBinder.java)가 선언된 파라미터를 이용하여 쿼리의 ```Where```구문에 사용됩니다.

- ```selectMultiBy(Method, Object...)```: 주어진 메소드, 파라미터를 이용하여 여러 개의 데이터를 제공.
- ```selectMultiBy(Method, Object[], String...)```: 주어진 메소드, 파라미터를 이용하여 지정된 컬럼정보만을 포함한 여러 개의 데이터를 제공.
- ```selectMultiBy(Object...)```: 주어진 파라미터를 이용하여 여러 개의 데이터를 제공.
- ```selectMultiBy(Object[], String...)```: 주어진 파라미터를 이용하여 지정된 컬럼정보만을 포함한 여러 개의 데이터를 제공.
- ```selectMultiByForPagination(Method, int, int, Object...)```: 주어진 메소드를 이용하여 Pagination이 적용된 여러 개의 데이터를 제공.
- ```selectMultiByForPagination(Method, int, int, Object[], String...)```: 주어진 메소드를 이용하여 Pagination이 적용된 지정된 컬럼정보만을 포함한 여러 개의 데이터를 제공.
- ```selectMultiOrderBy(Method, Object[], String...)```: 주어진 메소드, 파라미터를 이용하여 정렬이 적용된 여러 개의 데이터를 제공.
- ```selectMultiOrderBy(Method, Object[], String[], String...)```: 주어진 메소드, 파라미터를 이용하여 정렬이 적용된 지정된 컬럼정보만을 포함한 여러 개의 데이터를 제공.
- ```selectMultiOrderBy(Object[], String...)```: 주어진 파라미터를 이용하여 정렬이 적용된 여러 개의 데이터를 제공.
- ```selectMultiOrderBy(Object[], String[], String...)```: 주어진 파라미터를 이용하여 정렬이 적용된 지정된 컬럼정보만을 포함한 여러 개의 데이터를 제공.
- ```selectMultiOrderByForPagination(Method, int, int, Object[], String...)```: 주어진 메소드, 파라미터를 이용하여 정렬, Pagination이 적용된 여러 개의 데이터를 제공.
- ```selectMultiOrderByForPagination(Method, int, int, Object[], String[], String...)```: 주어진 메소드, 파라미터를 이용하여 정렬, Pagination이 적용된 지정된 컬럼정보만을 포함한 여러 개의 데이터를 제공.
- ```selectSingleBy(boolean, Method, Object...)```: 주어진 메소드, 파라미터를 이용하여 1개의 데이터를 제공.
- ```selectSingleBy(boolean, Method, Object[], String...)```: 주어진 메소드, 파라미터를 이용하여 주어진 컬럼정보만을 포함한 1개의 데이터를 제공.
- ```selectSingleBy(boolean, Object...)```: 주어진 파라미터를 이용하여 1개의 데이터를 제공.
- ```selectSingleBy(boolean, Object[], String...)```: 주어진 파라미터를 이용하여 주어진 컬럼정보만을 포함한 1개의 데이터를 제공.
- ```updateBy(T, Method, Object...)```: 주어진 메소드, 파라미터를 이용하여 데이터를 변경.
- ```updateBy(T, Object...)```: 주어진 파라미터를 이용하여 데이터를 변경.

### [DAO 구현클래스의 Method 찾기]

```{DAO}.{method}(...)```의 파라미터만으로 해당 메소드를 찾지 못하는 경우 아래 기능을 이용하여 메소드를 찾을 수 있습니다.
- ```getCurrentMethod(Class<?>...)```: 파라미터의 ```Class<?>```를 이용하여 자신을 호출한 [Method](https://docs.oracle.com/javase/8/docs/api/java/lang/reflect/Method.html) 를 제공.
- ```getCurrentMethod(int, Class<?>...)```: 파라미터의 ```Class<?>```를 이용하여 자신을 호출한 [Method](https://docs.oracle.com/javase/8/docs/api/java/lang/reflect/Method.html)보다 ```int```만큼 먼저 호출한  [Method](https://docs.oracle.com/javase/8/docs/api/java/lang/reflect/Method.html) 를 제공.
- ```getCurrentMethod(int, Object...)```: 파라미터 인스터스를 이용하여 자신을 호출한 [Method](https://docs.oracle.com/javase/8/docs/api/java/lang/reflect/Method.html)보다 ```int```만큼 먼저 호출한  [Method](https://docs.oracle.com/javase/8/docs/api/java/lang/reflect/Method.html) 를 제공.
- ```getCurrentMethod(Object...)```: 파라미터 인스터스를 이용하여 자신을 호출한 [Method](https://docs.oracle.com/javase/8/docs/api/java/lang/reflect/Method.html) 를 제공.

### [bulk 데이터 생성 지원]

DBMS마다 ```bulk``` 데이터를 ```insert```하는 쿼리가 달라서 아래와 같은 메소드를 지원합니다.

- ```queryForPartitionHeader()```: ```bulk``` 데이터를 입력하기 위한 Header 쿼리.
- ```queryForPartitionValue()```: 데이터를 전달받는 Variable Binding 쿼리.
- ```queryForPartitionConcatValue()```: Variable Binding 퀴리를 연결하는 문자열.
- ```queryForPartitionTail()```: 마지막에 붙는 쿼리.

