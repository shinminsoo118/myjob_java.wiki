## java 경력 기술 면접 챕터2

#### 1) Nosql를 예를 들어 설명하세요.
- 우리가 익숙하게 사용하고 있는 RDBMS형태의 데이터베이스가 아닌 다른 형태의 데이터 저장 기술을 의미한다. 제품에 따라 각기 그 특성이 매우 달라서 Nosql을 하나의 제품군으로 정의할 수 없다.

- Nosql RDBMS와 다른점
1) 스키마가 없다. 즉, 데이터 관계와 정해진 규격이 없다.
2) 관계정의가 없으니 Join이 불가능하다.(하지만 reference와 같은 기능으로 비슷하게 구현은 가능하다.)
3) 트랜잭션을 지원하지 않는다.
4) 분산처리 (수평적 확장)을 쉽게 제공한다.

- Why
1) 초당 데이터가 수십만개씩 쌓이는 서비스가 많아지면서 Nosql을 사용하는 경우가 많아지고 있음
- MongDB 데이터구조
1) Database - Collection(table 개념) - Document(low대신에 column이라는 개념이 없다)
2) RDBMS의 table이 아니라 collection에 JSON형태의 Document를 넣습니다.
3) Document 하나의 하나의 로우임.
```sql
MongoDB Document 예)

{
    "_id": ObjectId("5099803df3f42312312391"),
    "username": "davelee",
    "name": { first: "Dave", last: "Lee" }
}
```
![](https://www.fun-coding.org/00_Images/nosqlstructure.png)
![](https://www.fun-coding.org/00_Images/mongodb_mysql.png)