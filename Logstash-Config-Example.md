> #### Logstash의 환경 설정은 conf 파일에 구성합니다.
- 기본적인 구성은 `input{}`, `filter{}`, `output{}`으로 이루어집니다.
```java script
input {
  stdin {}
}
filter {
}
output {
  stdout {}
}
```

- `input{}`은 file을 사용하여 직접 수집하거나, Beats를 통해 전달받을 수도 있습니다.

```java script
input {
  file {
    path => '/files/apache/*.log'
    type => 'apache'
    start_position => 'beginning'
  }
  file {
    path => '/files/sample/syslog/*'
    type => 'syslog'
    start_position => 'beginning'
  }
  beats {
    port => '5044'
  }
}
```

- path에서는 *.log와 같이 확장자를 지정해도 되고, *로 처리함으로써 
  모든 파일을 대상으로 할 수도 있습니다.
- file이 아닌 Filebeat와 같은 Beats로부터 데이터를 전송받을 수도 있습니다.
- start_beginning은 Logstash가 파일을 읽어들일 때 어디서부터 읽어들일지를 정의합니다.
  beginning와 end를 지원하며 기본값은 end입니다.
  중요한 것은 이 설정은 파일을 **최초**로 읽을 때만 적용되는 것으로 start_beginning로
  하더라도 최초 실행 시에만 처음부터 읽어들입니다. 
  Logstash가 시작되면 sincedb에 내부적으로 offset을 저장하고 이후에 Logstash가 재시작되면 
  start_position에 상관없이 offset에 저장된 위치부터 읽어들입니다.
  
<br/>

- `filter{}`는 들어온 데이터를 가공하는 역할을 합니다. 
- 만약 어떤 데이터가 다음과 같이 들어왔다고 가정해봅시다.

```java script
...
  "message": "{
    \"date\": \"201709120590\",
    \"max\": \"1000\",
    \"locations\": 
      [{
        \"lat\": \"37.12611770687813\",
        \"lon\": \"126.77791213876573\"}
      ]}",
  },
  \"info\": \"GET /index.html 200 \"
...
```

- 해당 데이터의 message 필드로부터 우리는 데이터를 추출해낼 수 있습니다. <br/>
  그리고 message 필드의 데이터는 json 형식으로 되어있음을 알 수 있습니다.

```java script
filter {
  json {
    source => 'message'
  }
  grok {
    // grok 패턴은 Grok Pattern for Logstash 문서를 참고합니다.
    match => { 'info' => '{%WORD:Method} {%URIPATHPARAM:Request} {%NUMBER:ResponseCode}' }
  }
}
```

- `json{}` 필드는 json 형태의 데이터를 받게 되면 message 필드를 가공합니다.
- `grok{}` 패턴으로 비정형 데이터로부터 원하는 자료를 수집하거나 삭제할 수도 있습니다.

```java script
output {
  elasticsearch {
    hosts => 'elasticsearch ip:9200'
    index => 'index name'
    document_type => '_doc'
  }
}
```

- output에서는 elasticsearch로 받은 데이터를 가공하여 전송합니다. <br/>
  index는 정적 이름을 짓거나 또는 특정한 패턴을 가져와서 동적으로 작성할 수 있습니다. <br/>
  document_type은 7.0에서 제거되어 더이상 사용할 수 없습니다. <br/>
  그 이전 버전까지는 '_doc'로 통일해서 사용할 것을 권장합니다.

<br/>

- 구성이 완료되면 구성 파일을 적용시켜 Logstash를 시작합니다.
```java script
./logstash -f sample.conf
```