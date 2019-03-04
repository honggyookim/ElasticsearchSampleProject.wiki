## Grok Pattern
> #### 비정형 데이터를 파싱하여 정형데이터로 만드는 라이브러리.
Key/Value 형태로 적재되며 패턴 문법은 다음과 같습니다.
```java script
%{SYNTAX:SEMANTIC}
```
* SYNTAX는 텍스트와 일치하는 패턴의 이름
  SEMANTIC은 일치시킬 텍스트에 사용자가 부여할 식별자입니다.

* 예를 들면 1.5는 NUMBER 패턴에 대응하고, 168.192.0.1 은 IP 패턴에 대응합니다.<br/>
  이것을 Grok 패턴을 적용하면

```java script
%{NUMBER:duration} %{IP:client}
```

다음과 같은 HTTP 요청이 있다고 가정하고 필드를 추출해보겠습니다.
```java script
/request.do 1.1.1.2 0.027 POST
```

이것을 Grok 패턴을 적용하면 다음과 같습니다.
```java script
%{URIPATHPARAM:request} %{IP:client} %{NUMBER:duration} %{WORD:method}
```
그리고 결과는 다음과 같습니다.
```java script
"request"  => "/request.do"
"client"   => "1.1.1.2"
"duration" => "0.027"
"method"   => "POST"
```

<br/>

> #### Logstash의 Config에 설정해보기
* 서버에 매 시간마다 yyyy-MM-dd-HH 형식의 로그 파일이 생성된다고 가정하고<br/>
  index는 로그 파일이 생성되는 날짜로 Elasticsearch에 전송해보겠습니다.

```java script
input {
  file {
    path => "/test/sample/*"
    start_position => beginning
  }
}

filter {
  json {
    source => "index"
    remove_field => "index"
  }
  grok {
    match => { "path", "${GREEDYDATA}/%{YEAR:year}-%{MONTHNUM:month}-%{MONTHDAY:days}-%{HOUR}" }
  }
}

output {
  stdout {
    codec => rubydebug
  }
  elasticsearch {
    hosts => ["1.1.1.1:9200"]
    index => "%{year}-%{month}-%{days}"
    index_type => "_doc"
  }
}
```
* `input{}`에서 수집기의 형식은 파일로 지정하고, /test/sample/ 폴더의 모든 파일이 대상이 됩니다.
  
* 서버에 2019-03-01-00의 로그 파일이 생성된되고 <br/>
  Grok 필터가 수행된다면 2019-03-01의 인덱스가 생성됩니다.

<br/>

> #### Web Debuger
1. [https://grokdebug.herokuapp.com/](https://grokdebug.herokuapp.com/)
2. [http://grokconstructor.appspot.com/do/match](http://grokconstructor.appspot.com/do/match)

<br/>

> #### More Grok Patterns
1. [https://github.com/logstash-plugins/logstash-patterns-core/blob/master/patterns/grok-patterns](https://github.com/logstash-plugins/logstash-patterns-core/blob/master/patterns/grok-patterns)