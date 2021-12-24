# 인터페이스 선언과 구현
새로운 기능(```interface```)을 정의할 때는 반드시 [IRepository&lt;T&gt;](https://github.com/parkjunhong/open-commons-spring-jdbc/blob/0.3.0-SNAPSHOT/src/main/java/open/commons/spring/jdbc/repository/IGenericRepository.java)를 ```extends``` 해야 합니다.
```
...
public interface IUserDao<T> extends IRepoistory<T> {
  ...
  public T selectById(@NotEmpty String id);
  public List<T> selectByIds(@NotEmpty String ... ids);
  public List<T> selectByGroup(@NotEmpty String group);
  public List<T> update(@NotNull T data, @NotEmpty String id);
  ...
}
...
```
그리고, 위에서 정의한 ```IUserDao<T>```를 ```implements```하는 클래스는 반드시 [AbstractGenericRepository&lt;T&gt;](https://github.com/parkjunhong/open-commons-spring-jdbc/blob/0.3.0-SNAPSHOT/src/main/java/open/commons/spring/jdbc/repository/AbstractGenericRepository.java)를 ```extends```해야 합니다.
파라미터도 받은 ```String``` 데이터를 DB Table의 ```id``` 컬럼과 매칭하기 위해서 [@JdbcVariableBinder](https://github.com/parkjunhong/open-commons-spring-jdbc/blob/0.3.0-SNAPSHOT/src/main/java/open/commons/spring/jdbc/repository/annotation/JdbcVariableBinder.java)를 선언하고 ```name```값을 ___id___ 로 설정합니다.
```
...
public class UserDaoImpl extends AbstractGenericRepository<TableEntity> implements IUserDao<TableEntity> {
  ...
  public TableEntity selectById(@NotEmpty @JdbcVariableBinder(name = "id") String id) {
    ...
  }
  public List<TableEntity> selectById(@NotEmpty @JdbcVariableBinder(name = "id", operator = WhereCompare.IN ) String ... ids) {
    ...
  }
  public List<TableEntity> selectByGroup(@NotEmpty @JdbcVariableBinder(name = "group") String group) {
    ...
  }
  public List<T> update(@NotNull T data, @NotEmpty String id){
    ...
  }
  ...
}
...
```

# 데이터 추가하기
단일 데이터 추가(insert(T)), 여러 개 데이터 추가(insert(List<T>)) 기능은 
[AbstractGenericRepository&lt;T&gt;](https://github.com/parkjunhong/open-commons-spring-jdbc/blob/0.3.0-SNAPSHOT/src/main/java/open/commons/spring/jdbc/repository/AbstractGenericRepository.java)에서 기본적으로 제공합니다.

# 데이터 조회하기
다중 데이터 조회(전체, Pagination, 정렬) 기능은 [AbstractGenericRepository&lt;T&gt;](https://github.com/parkjunhong/open-commons-spring-jdbc/blob/0.3.0-SNAPSHOT/src/main/java/open/commons/spring/jdbc/repository/AbstractGenericRepository.java)에서 기본적으로 제공합니다.

__[Table 컬럼과 ```1대1``` 비교하는 경우]__
```
...
public class UserDaoImpl extends AbstractGenericRepository<TableEntity> implements IUserDao<TableEntity> {
  ...
  public TableEntity selectByIds(@NotEmpty @JdbcVariableBinder(name = "id") String id) {
    return selectSingleBy(id);
  }
  public List<TableEntity> selectByGroup(@NotEmpty @JdbcVariableBinder(name = "group") String group){
    return selectMultiBy(group);
  }
  ...
}
...
```

__[Table 컬럼과 ```IN``` 비교하는 경우]__
```
...
public class UserDaoImpl extends AbstractGenericRepository<TableEntity> implements IUserDao<TableEntity> {
  ...
  public List<TableEntity> selectById(@NotEmpty @JdbcVariableBinder(name = "id", operator = WhereCompare.IN ) String ... ids) {
    return selectMultiBy(getCurrentMethod(String[].class), ids);
  }
  ...
}
...
```

## Pagination


## 정렬OrderBy

