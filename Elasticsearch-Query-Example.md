> #### term, terms
- 형태소 분석이 적용된 컬럼의 값들은 형태소 분석기에 따라 토큰으로 분리되는데 이것을 term이라고 합니다.<br/>
  모든 대문자는 소문자로 변형되고 중복된 단어는 삭제됩니다.<br/>
  Term query는 주어진 질의문이 저장된 term과 완전히 일치한 내용만 찾습니다.
- 질의어에 형태소 분석이 적용되지 않습니다.
```java script
{
  "query": {
    "term": {
      "title": "piias"
    }
  }
}
// title이라는 field의 값이 piias인 도큐먼트를 모두 검색합니다.
```

- 2개 이상의 term을 검색할 때는 terms를 사용합니다. 필드의 값은 반드시 배열로 전달합니다.
```java script
{
  "query": {
    "terms": {
      "title": ["piias", "engenim", "engenscm"],
      "minimum_should_match": 2
    }
  }
}
// minium_should_match - 지정된 개수 이상의 term이 일치해야 검색 결과에 포함됩니다.
```

- prefix를 이용하면 term 전체가 아닌 일부만으로 검색할 수 있습니다.<br/>
- 질의어에 형태소 분석이 적용되지 않습니다.
```java script
{
  "query": {
    "refix": {
      "title": "pii"
    }
  }
}

```

- 전체 documents에서 원하는 field만 결과로 가져오거나 제외할 수 있습니다.
```java script
{
  "_source": {
    "includes": [ "field1", "field2" ],
    "excludes": [ "*.description" ]
  },
  "query": {
    "term": {
      "field": "content"
    }
  }
}
```
##### 계속 업데이트 됩니다.