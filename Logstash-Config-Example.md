> **** Logstash의 환경 설정은 conf 파일에 구성합니다.
- 기본적인 구성은 `input{}`, `filter{}`, `output{}`으로 이루어집니다.
```java script
input {
  stdin {}
  // ...
}
filter {
  // ...
}
output {
  stdout {}
  // ...
}```
