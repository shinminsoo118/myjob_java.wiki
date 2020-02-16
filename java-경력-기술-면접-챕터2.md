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

#### 3) WAS 이중화와 세션클러스터링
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


-------------------------------------------------------------------------------------------------------------

<Connector port="9006" maxHttpHeaderSize="8192" maxKeepAliveRequests="-1"
maxThreads="1000" minSpareThreads="500" maxSpareThreads="500"
enableLoopups="false" redirectPort="8443" acceptCount="500"
compression="on" compressionMinSize="2048" noCompressionUserAgents="gozilla.graviata"
compressableMimeType="text/html,text/xml,text/plain,text/javascript,text/css"
connectionTimeout="600000" disabledUploadTimeout="true" Server=""
protocol="AJP/1.3" />
<Engine jvmRoute="tomcat1" name="Catalina" defaultHost="localhost">

<Connector port="9007" maxHttpHeaderSize="8192" maxKeepAliveRequests="-1"
maxThreads="1000" minSpareThreads="500" maxSpareThreads="500"
enableLookups="false" redirectPort="8443" acceptCount="500"
compression="on" compressionMinSize="2048"
no CompressionUserAgents="gozilla.graviata"
compressableMimeType="text/html,text.xml,text/plain,text/javascript,text/css"
connectionTimeout="600000" disabledUploadTimeout="true" Server=""
protocol="AJP/1.3" />
<Engine jvmRoute="tomcat2" name="Catalina" defaultHost="localhost">

```
- Session Clustering 톰켓 환경설정
세션 클러스터링 설정은 톰켓에서 지정하는 것으로 Tomcat버전에 따라 설정 방법이 다릅니다. 각 버전에 따른 설정 방법은 tomcat레퍼런스 사이트에서 확인 가능합니다. 일단 sever.xml파일 내, Cluster라는 단어를 검색하고 주석으로 되어있는 Cluster엘리먼트에서 주석을 제거합니다.

- AJP(Apache Jserv Protocol)와 mod_jk
AJP는 웹서버 뒤에 있는 어플리케이션 서버로부터 웹서버로 들어오는 요청을 위임할 수 있는 바이너리 프로토콜입니다. 어플리케이션 서버로 핑을 할 수 있는 웹서버의 모니터링 기능을 지원합니다. <br />
웹개발자들은 대체로 AJP를 여러 웹서버로부터 여러개 어플리케이션 서버로의 로드밸런스 구현에 이용됩니다. 세션들의 각각의 애플리케이션 서버 인스턴스의 이름을 갖는 라우팅 매커니즘을 사용하는 현재 어플리케이션 서버로 리다이렉트 됩니다. 이 경우 어플리케이션 서버를 위한 리버스 프록시로 웹서버로 동작합니다. <br />
AJP는 mod_jk를 사용하는 Apache HTTP Server 1.x와 Proxy AJP를 사용하는 Apache 2.x와 mod_proxy와 proxy밸런서 모듈에서 같이 실행됩니다. 아직 릴리즈 되지 않은 lighthttpd 1.5버전과 nginx, grizzly2.1 그리고 iis에도 사용할 수 있습니다.또 AJP는 jetty서블릿 컨테이너로 동작하는 Apache Tomcat Servlet컨테이너에도 사용할 수 있습니다.<br />
아파치와 톰켓이 연동하기 위해선 AJP를 통해 서로 통신을 하여야 합니다. AJP란, 아파치가 웹서버와 외부서비스을 연동하기 위해 정한 규약입니다. 아파치는 이를 사용하여 포트 80으로 들어오는 요청은 자신이 받고, 이 요청 중 서블릿을 필요로 하는 요청은 톰켓에 넘겨 처리합니다.

#### 4) 내부 repository를 사용하는 이유
내부망 및 폐쇄망에서 Maven으로 설정하게 되면 라이브러리를 받을 수 없기때문에 개발이나 유지보수를 할 수 없다.
외부인터넷에 접속 할 수 없을 경우에는 자체 repository를 설치하여 해당 pc만 외부네트워크를 켜거나 필요한 해당 라이브러리를 저장매체를 이용해서 옮겨서 repository에 등록하여 사용하는 방법을 사용하여야 한다.

#### 5) Maven vs Gredle
- 어느 순간 gradle을 써야한다고 생각을 했다. Spring boot에서도 gradle을 쓰고 있는 시점에서 어느 정도는 익숙해야 한다고 생각한다. 그러나 왜 gradle인가

##### Maven
- Apache의 이름 아래 2004년 출시되었다.
- Ant를 사용하던 개발자들의 불편함을 해소+부가기능 추가
- Maven은 무엇인가?
1) 빌드를 쉽게 할 수 있도록 해준다.
2) pom.xml을 이용한 정형화된 빌드시스템
3) 뛰어난 프로젝트 정보제공
4) 개발가이드 라인제공
5) 테스트 소스코드를 별도의 병렬소스 트리에 보관
6) 테스트 케이스 명명규칙을 사용하여 테스트 위치 및 실행
7) 테스트 케이스에 환경을 설정하고 테스트 준비를 위해 빌드를 사용자 정의하지 않아도 된다.
8) 새로운 기능을 쉽게 설치할 수 있고 업데이트할 수 없음

##### Gradle
- Ant와 Maven의 장점을 모아모아 2012년 출시
- Android OS의 빌드 도구로 채택됨
- Gradle이란 무엇인가?
1) Ant처럼 유연한 범용 빌드도구
2) Maven을 사용할 수 있는 변환기능 컨벤션 프레임워크
3) 멀티 프로젝트에 사용하기 좋음
4) Apache lvy에 기반한 강력한 의존성관리
5) Maven과 lvy레파지토리 완전지원
6) 원격저장소나 pom, ivy파일 없이 연결되는 의존성 관리지원
7) 빌드를 설명하는 풍부한 도메인모델

##### Maven vs Gradle
- Gradle에는 비교문서가 존재합니다.
- Gradle이 시기적으로 늦게 나온만큼 사용성,성능등 비교적 뛰어난 스펙을 가지고 있다.

##### Gradle이 Maven보다 좋은점
- Build라는 동적인 요소를 XML로 정의하기에는 어려운 부분이 많다.
- Maven은 설정 내용이 길어지고 가독성 떨어지다.
- 의존관계가 복잡한 프로젝트 설정하기에 부적절하다.
- 상속구조를 이용한 멀티 모듈구현이 가능하다.
- 특정 설정을 소수의 모듈에서 공유하기 위해서는 부모 프로젝트를 생성하여 상속하게 해야함.
- Gradle은 Groovy를 사용하기 때문에, 동적인 빌드는 Groovy스크립트로 플러그인을 호출하거나 직접코드를 짜면 된다.
- Configuration Injection방식을 사용해서 공통 모듈을 상속해서 사용하는 단점을 커버했다. 설정 주입시 프로젝트의 조건을
체크할 수 있어서 프로젝트별로 주입되는 설정을 다르게 할 수 있다.

#### 6) O2O서비스에서 백엔드개발자의 역할은 무엇
- O2O서비스에 대한 정의는 명확하긴 하지만, 우후준순으로 정의되고 있다. O2O서비스는 일반적으로 온라인과 오프라인 소비채널을 융합한 마케팅을 통해 소비자의 매를 촉진하는 새로운 비즈니스를 말한다.
- O2O란 온라인 채널에 존재하는 잠재고객을 오프라인 매장으로 끌어오기 위한 서비스를 말한다. 즉, 유통채널 중심을 부각한 개념이였다.
- 최근의 O2O서비스의 개념은 기존에 활용되지 않았던 유휴자원, 즉 우버, 에어비앤비,쏘카등 사용자들간의 소비자가 중심의,소비자가 필요로 하는 서비스에 공유의 개념을 통해 연결시켜주는 보다 넓은 광의의 On-demand경제를 O2O서비스로 이야기하고 있다.
- 기존의 O2O서비스는 대부분 기존에 존재하던 서비스를 편리함 측면에서 즉시성, 바로연결 중심으로 재장초한 것이라면, 광의의 O2O서비스는 기존에 존재하지 않던 서비스에 공유, 소비자중심의 가치를 더해 창조된 새로운 서비스를 제공하는 것이다.
- 기존 공급자 중심시장에서 수요자 중심으로 바뀐 O2O서비스, 기존 O2O서비스는 유통 중심이며, 제품의 공급자가 수요자에게 제품을 전달해 주는데 초점이 맞춰 있었다. 때문에 On-demand경제라는 표현으로 압축된다.
<br />최근의 O2O서비스는 공유와 소비자 중심이라는 가치를 핵심으로 서비스를 제공하고 있다.<br />
즉, 쏘카는 소비자가 원하는 곳에 자동차를 공유하여 저렴하게 서비스를 제공하고,
여기어때는 소비자가 원하는 곳에 숙박업소를 공유하여 저렴하게 서비스를 제공하고 있다. 결국, 서비스의 핵심이 공급자에서 수요자로 넘어오며 소비자의 편리성을 기반하여 저렴하게 서비스가 제공되기 때문에 O2O서비스는 편리할 수 밖에 없는 것이다.

#### 7) Elasticsearch, Graph-QL

- Elasticsearch는 Apache Lucene기반의 Java오픈소스 분산 검색엔진이며, Elasticsearch를 통해 루씬 라이브러리를 단독으로 사용할 수 있게 되었으며, 방대한 양의 데이터를 신속하게,거의 실시간으로 저장,검색,분석할 수 있습니다.

#### 8) http1.1과 restfull-api에 대해 설명하세요.

##### HTTP 1.0 vs 1.1
- HTTP는 사용자에게 보다 좋은 Internet을 서비스하기 위해 제정이 되었다. 특히 사용자나 서버 모두에게 성능의 향상과 요구되는 최소화의 중점을 두고 있다.HTTP/1.0에서는 없거나 미약하여 HTTP/1.1에서 향상된 기능은 우선 지속적인 연결해 주는 persistent connection의 특징과 pipeline의 기능 및 전송하는 데이터의 양을 줄이는 데이터의 압축방식과 proxy server와 cache의 사용을 둘 수 있다.<br />
HTTP의 기본적으로 MIME형태로 이루어지며 request/response의 방식에 기바늘 두고 있다. HTTP 1.0의 구조 및 문제점을 살펴보면, HTTP 1.0은 단숞게 open/operation/close의 방식을 취하고 있어서 단순하다. TCP connection당 하나의 URL만 fetch하며 매번 request/response가 끝나면 연결이 끊기므로 매번 필요할 때마다 다시 연결을 해야 하므로 속도가 떨어진다. 그리고 한번에 얻어서 가져올 수 있는 데이터의 양이 제한되어 있다. 나아가 URL크기도 작다.<br />
HTTP/1.0에서는 connection은 TCP의 open/close을 위한 flow의 제한으로 인해서 bandwidth가 적게 할당되어 연결된다. 그래서 congestion information의 손실로 인해서 disconnect가 될 수 있다. 계속되는 disconnection현상으로 인해서 한 서버에 계속에서 접속을 시도하게 되어서 과부하가 걸리게 되고 결국에는 성능이 떨어지게 된다. 이러한 문제점을 해결하기 위해서 HTTP/1.1에서는 multiple request에 대한 처리를 가능하게 해준다. 즉, request가 많이 서버에 전달되면 서버에서는 serial하게 response을 해 주어 해결을 하고 있다. 즉, request/response가 pipeline의 방식으로 진행이 가능하다.
HTTP method는 우선 HTTP/1.0에서는 GET, HEAD, POST의 method가 사용되고 있는데 GET은 Request-URI에서 지정한 어떤 정보이든 Entity Body로 전달해 달라는 요청으로 이 Request-URI가 어떤 실행프로그램을 명시한 경우에는 이 프로그램의 실행결과를 전달하라는 의미이다. HAED의 경우는 Header의 정보만 요구하는 method이고 POST는 Request 메시지의 body에 포함된 자원을 Request-URI로 넘겨주는 경우 사용한다.

HTTP/1.1에서는 통신과 관련된 선택사항들에 대한 정보를 요구하는 경우 OPTION의 method를 지원하고 있으며, Request 메시에 포함되어 있는 data를 지정한 Request-URI로 저장하기 위한 PUT을 두고 있다. 또 특정한 resource를 지우기 위해 DELETE를 두고 있으며 최종 destination까지의 Loopback을 테스트하기 위한 TRACE method가 있다.

##### Restful
- REST란, 웹에 존재하는 모든 자원(이미지,동여앙,DB자원)에 고유한 URI를 부여해 활용하는 것으로, 자원을 정의하고 자원에 대한 주소를 지정하는 방법론을 의미한다.
1) 자원(RESOURCE) - URI
2) 행위 - HTTP METHOD
3) 표현(Representations)
HTTP의도에 맞게 활용한다는 것은,첫째 URI는 정보의 자원을 표현해야 하고,둘째 자원에 대한 행위는 HTTP method(GET,POST,PUT,DELETE)로 표현하는 것을 말한다.쉽게 말하여 URI로 주어나 목적어를 만들고, HTTP method로 동사를 만든다는 개념이다.
그러므로, URI를 불분명한 자원으로 표현하거나 혹은 동사처럼 사용하거나, HTTP Method중 GET을 쓰면서 그것을 활용하여 수정도하고 삭제를 하는 것은 RESTful하지 않다.

#### 9)동적스키마 설계시 고려사항

#### 10) 절차지향/객체지향 프로그래밍
- 절차지향 => 물이 위에서 아래로 흐르듯 순차적인 처리가 중요합니다. 프로그램 전체가 유기적으로 연결되도록 만드는 프로그래밍 기법입니다. 대표적인 절차지향 언어로는 C언어가 있습니다. 이는 컴퓨터의 작업 처리방식과 유사하기 때문에 객체지행 언어를 사용하는 것에 비해 더 빠른 처리시간을 가지게 되는 점에서 유리합니다. 그러나 기술이 발전되고 소프트웨어,하드웨어가 발전함에 따라 상황은 많이 달라졌습니다. 전에는 하드웨어나 소프트웨어의 개발 속도의 차가 크지 않았지만 소프트웨어 언어의 발달과 컴파일러의 발달로 하드웨어가 소프트웨어의 발달을 따라오지 못하는 상황이 발생했습니다. 이는 객체지향 언어가 등장하게 되는 계기로 작용했습니다. 객체지향 프로그램밍은 개발하려는 것을 기능별로 묶어 모듈화하며 하드웨어가 같은 기능을 중복으로 연산하지 않도록 하고 모듈을 재활용하여 하드웨어의 처리량을 획기적으로 줄일 수 있게 되었습니다.

- 객체지향 => 실제 세계를 모델링해 소프트웨어를 개발하는 방법입니다. 객체지향 프로그래밍에서는 데이터와 절차를 하나의 덩어리로 묶어서 생각합니다. 마치 컴퓨터 부품을 하나씩 구매해 컴퓨터를 조립하는 것과 같은 방식입니다.
1) 캡슐화 2) 상속 3)다형성

#### 11) interceptor와 filter
![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=http%3A%2F%2Fcfile22.uf.tistory.com%2Fimage%2F9983FB455BB4E5D30C7E10)
- Filter : 서블릿 필터는 dispatcherServlet 이전에 실행이 되는데 필터가 동작하도록 지정된 자원의 앞단에서 요청내용을 변경하거나, 여러가지 체크를 수행할 수 있다.
1) init : 필터 인스턴스 초기화
2) doFilter() : 전/후 처리
3) destory() : 필터 인스턴스 종료

- Interceptor
인터셉터는 스프링의 dispatcherServlet이 컨트롤러를 호출하기 전,후로 끼어들기 떄문에 스프링 컨텍스트내부에서 Controller(Handler)에 관한 요청과 응답에 대해 처리한다. 인터셉터는 여러 개를 사용할 수 있고 로그인 체크, 권한체크, 프로그램 실행시간 계산작업 로그화인 등의 업무처리
1) preHandler() : 컨트롤러 메서드가 실행되기전
2) postHandler() : 컨트롤러 메서드 실행직 후 view페이지 랜더링 되기전
3) afterCompletion() : view페이지가 렌더림 되고 난후

- AOP
객체 지향의 프로그래밍을 했을때 중복을 줄일 수 없는 부분을 줄이기 위해 종단면(관점)에서 바라보고 처리한다.
주로 로깅,트랜잭션,에러처리 등 비즈니스단의 메서드에서 조금 더 세밀하게 조정하고 싶을때 사용합니다.

#### 12) JTA
- 단일 데이터베이스나 데이터베이스 여러개를 이용할 경우 트랜잭션을 제어하기 위한 목적으로 사용한다.

#### 13) MD5, AES256, SHA256의 차이점과 각 암호화 방식

- MD5와 SHA-256은 단반향 암호화로 비밀번호 암호화하거나 데이터 전송등에서 무결성을 체크하는데 사용됩니다. MD5는 128bit로 서로 다른 값에 같은 해시가 발생하는 충돌이 확인되었고, 빠르게 해시가 가능하므로 비밀번호를 만드는데는 안전하지 않다고 합니다. 이제는 SHA-256을 사용하기는 권장하고 있습니다. (해시)
- AES256 양방향 암호화 C/Server 암호화/복호화




