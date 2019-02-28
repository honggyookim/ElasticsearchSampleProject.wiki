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
/request.do 30.30.10.153 0.027
```

이것을 Grok 패턴을 적용하면
```java script
%{URIPATHPARAM:request} %{IP:client} %{NUMBER:duration}
```