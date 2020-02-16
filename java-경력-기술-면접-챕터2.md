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

#### 2) thread와 process의 차이를 설명
##### process
- 컴퓨터에서 연속적으로 실행되고 있는 컴퓨터프로그래밍
1) 메모리에 올라와 실행되고 있는 프로그램의 인스턴스 (독립적인 개체)
2) 운영체제로부터 시스템 자원을 할당받는 작업의 단위
3) 동적인 개념으로는 실행된 프로그램을 의미
- 프로세스는 실행될때 운영체제로부터 각각 독립된 메모리영역을 할당 받습니다. 기본적으로 하나의 프로세스가 생성되면 하나의 쓰레드가 같이 생성됩니다. 이를 메인 쓰레드라고 부르며, 쓰레드를 추가로 생성하지 않는 한 모든 프로그램 코드는 메인쓰레드에서 실행됩니다. 각 프로세스는 별도의 주소 공간에서 실행되며 실행되며 한 프로세스는 다른 프로세스의 변수나 자료구조에 접근할 수 없습니다. 한 프로세스가 다른 프로세스의 자원에 접근하려면 프로세스간 통신을 사용해야 합니다. 예를 들어 파이프, 파일,소켓등이 이에 해당합니다.
##### thread
1) 프로세스내에서 실행되는 여러 흐름의 단위
2) 프로세스의 특정한 수행경로
3) 프로세스가 할당받은 자원을 이용하는 실행의 단위

- 쓰레드는 한 프로세스 내에서 동작되는 여러 실행의 흐름으로 프로세스 내에서 각각 stack만 따로 할당받고 Code,Data,Heap영역은 공유합니다. 쓰레드는 한 프로세스 내에서 동작되는 여러 실행의 흐름으로 프로세스내의 주소 공간이나 자원들을 프로세스 내의 쓰레드끼리 공유하면서 실행됩니다. 따라서 한 쓰레드가 프로세스 자원을 변경하면 다른 이웃 쓰레드도 그 변경 결과를 즉시 볼 수 있습니다.

#### WAS 이중화와 세션클러스터링
- 로드밸런싱 방법에는 크게 두가지가 있습니다. 하나는 L4를 이용한 로드밸런싱,그리고 나머지는 WAS 로드밸런싱입니다.L4를 이용한 로드 밸런싱은 하드웨어 영역에서 컨트롤해야 하기 때문에 상당히 난이도 있는 기술이라고 할 수 있지만,WAS 로드밸런싱은 아파치에서 제공하는 모듈을 이용하여 조금 더 간단하게 설정할 수 있습니다. 일단 여기서 말하는 아파치 WEB서버이며, 톰켓에서 로드밸런싱을 지원하지는 않습니다. AJP를 통해 로드밸런싱은 Tomcat의 부하증가나 이중화시에 이용할 수 있습니다.
<br />
아파치 모듈중에는 mod_jk,mod_proxy을 이용해서 이중화를 해주는 것이 가능합니다. L4로드밸런싱 방법은 HAProxy같은 소프트웨어 혹은 L4하드웨어 등으로 이중화가 가능하기도 합니다. 만약 한 session time동안 한 WAS에 지속적으로 접속하고 싶게하려면 stucky session기능을 활성화 시키면 됩니다.
<br />
sticky session을 이용하면 한 클라이언트의 세션 트랜잭션 작업은 한 서버에서만 일어나기때문에 이중화된 다른 서버에 해당 사용자의 세션이 없더라도 이용에 문제가 생기지 않습니다. 하지만 이때 서버 한대에 장애가 발생하면 도중에 다른 서버로 접속을 하게 되기때문에 세션정보가 없어 문제가 발생할 수 있습니다. 그래서 Tomcat의 기능중에는 세션 복제기능을 켜두면 이중화된 톰캣간에 multicast방식으로 공유하고 싶은 정보의 전파가 가능하게 됩니다. 하지만 이 기능이 서로 다른 톰켓에 반영되는데에는 생각보다 시간이 오래 걸립니다. 어쨋든 결론적으로 한쪽 톰켓에 세션이 없더라도 세션을 갖고있는 다른 톰켓과 공유를 할 수 있게 됩니다.

```sql

LoadModule jk_module modules/mod_jk.so
JkWorkersFile "conf/workers.properties"
JkLogFile logs/mod_jk.log
JkLogLevel error
JkMount /- loadbllance

------------------------------------------------------------------------------------------

worker.list=tomcat1,tomcat2,loadballance
worker.tomcat1.type=ajp13
worker.tomcat1.host=localhost
worekr.tomcat1.port=9006
worker.tomcat1.lbfactor=100             # 반드시 '0'보다 커야하며, 이것은 job에 대한 비율
worker.tomcat1.socket_timeout=1800  # 30분
worker.tomcat1.recycle_timeout=1800
worker.tomcat1.cache_timeout=1800
worker.tomcat1.socket_keepalive=1     # 사용:1, 미사용:0

worker.tomcat1.connection_pool_timeout=600
worker.tomcat2.type=ajp13
worker.tomcat2.host=localhost
worker.tomcat2.port=9007
worker.tomcat2.lbfactor=100
worker.tomcat2.socket_timeout=1800  # 30분
worker.tomcat2.recycle_timeout=1800
worker.tomcat2.cache_timeout=1800
worker.tomcat2.socket_keepalive=1     # 사용:1, 미사용:0
worker.tomcat2.connection_pool_timeout=600

 

# tomcat timeout에 따른 중복 발생 방지
worker.loadballance.retries=0
worker.tomcat1.retries=0
worker.tomcat2.retries=0
worker.tomcat1.socket_timeout=60
worker.tomcat2.socket_timeout=60 

worker.loadballance.type=lb
# sticky방식은 일정 시간(session time)동안 한 WAS에 지속적으로 접속하는 설정임
# 사용: true OR 1, 미사용: false OR 0

worker.loadballance.sticky_session=1
worker.loadballance.balanced_workers=tomcat1, tomcat2

```



