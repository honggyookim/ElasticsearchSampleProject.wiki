- Default endpoint is '/_cat' <br/>
  If call cat api without any parameter, it show all kind of endpoints that can use in cat api.

- Example
```java script
/_cat/allocation
/_cat/shards                      // 샤드 정보
/_cat/shards/{index}              // 샤드 정보 - 특정 인덱스로 제한 
/_cat/master                      // 마스터 정보(선출된 마스터 표시 포함)
/_cat/nodes                       // 마스터 노드 정보
/_cat/tasks                       // 실행 대기 중인 작업
/_cat/indices                     // 색인 통계
/_cat/indices/{index}             // 색인 통계 - 특정 인덱스로 제한
/_cat/segments                    // 세그먼트 통계
/_cat/sements/{index}             // 세그먼트 통계 - 특정 인덱스로 제한
/_cat/count                       // 전체 또는 특정 인덱스의 도큐먼트 개수
/_cat/count/{index}
/_cat/recovery                    // 복구 정보
/_cat/recovery/{index}            // 복구 정보 - 특정 인덱스로 제한
/_cat/health                      // 클러스터 상태 정보
/_cat/pending_tasks               // 실행 대기 중인 작업
/_cat/aliases                     
/_cat/aliases/{alias}
/_cat/thread_pool                  // 클러스터당 노드별 쓰레드풀 정보
/_cat/thread_pool/{thread_pools}   // 단일 또는 다중 쓰레드풀에 속한 쓰레드풀 정보
/_cat/plugins                      // 각 노드에 설치된 플러그인
/_cat/fielddata                    // 필드 데이터 캐시 크기
/_cat/fielddata/{fields}           // 개별 필드의 필드 데이터 캐시 크기
/_cat/nodeattrs                    // 사용자 정의 노드의 속성 정보
/_cat/repositories                 // 클러스터에 등록된 스냅샷 저장소 정보
/_cat/snapshots/{repository}       // 특정 저장소에 속한 모든 스냅샷에 대한 정보
/_cat/templates
```

- 그 외 기타 옵션
```java script
?v                  // 컬럼 내용을 출력
?help               // 헤더 내용을 출력
?h=cluster,status   // 특정 헤더만 보고 싶을 때 실행
```

- health의 상태
  - green : 모든 샤드가 정상적으로 동작
  - yellow : 모든 또는 일부 인덱스의 replica 샤드가 정상적으로 동작하고 있지 않은 상태 <br/>
             모든 인덱스에 쓰기/읽기가 정상적으로 동작하지만, 일부 인덱스의 경우 replicas가<br/> 
             없어서 primary 샤드에 문제가 생기면 데이터 유실이 발생할 수 있음
  - red : 일부 혹은 모든 인덱스의 primary/replicas 샤드가 정상적으로 동작하고 있지 않은 상태<br/>
          쓰기/읽기가 정상적으로 동작하지 않으며, 데이터의 유실이 발생할 수 있음

- indices
```java script
localhost:9200/_cat/indices                 // 모든 인덱스 정보
localhost:9200/_cat/indices?v               // 모든 인덱스 정보 - 컬럼 포함
localhost:9200/_cat/indices?v&s=index       // index 이름으로 정렬
localhost:9200/_cat/indices?v&s=index:desc  // index 이름으로 역순 정렬
```