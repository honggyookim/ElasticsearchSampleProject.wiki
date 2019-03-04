> **** Logstash의 환경 설정은 conf 파일에 구성합니다.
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
    path => '/files/sample/syslog/*.log'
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