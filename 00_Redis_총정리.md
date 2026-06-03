# Redis 총정리

## 1. Redis란

- **인메모리 Key-Value 스토어** — 모든 데이터를 RAM에 저장, 디스크 I/O 없으므로 빠름
- **싱글 스레드** — 명령어를 하나씩 순서대로 처리 → 원자성 보장, 느린 명령 하나가 전체 블로킹
- **스키마 없음** — 미리 구조 정의 불필요

---

## 2. 자료구조 5종

| 자료구조 | 핵심 명령 | 용도 |
|---|---|---|
| **String** | SET/GET/INCR/EX | 캐시, 카운터, 세션, Rate Limiting |
| **Hash** | HSET/HGET/HGETALL | 유저 프로필, 객체 저장 (장바구니) |
| **List** | RPUSH/LPOP/LRANGE | 큐(FIFO), 스택(LIFO), 작업 대기열 |
| **Sorted Set** | ZADD/ZREVRANGE/ZSCORE | 게임 랭킹, 리더보드 |
| **Set** | SADD/SMEMBERS/SINTER | 중복 제거, 태그, 공통 친구 |

```bash
SET user:session "abc" EX 1800   # TTL 포함 저장
INCR counter                     # 원자적 증가
HSET user:1 name "hansik"        # 객체 저장
ZADD rank 3200 "userA"           # 점수 기반 정렬
SINTER setA setB                 # 교집합
```

---

## 3. Persistence (영속성)

| | RDB | AOF |
|---|---|---|
| 방식 | 메모리 스냅샷 | 쓰기 명령 로그 |
| 데이터 손실 | 최대 수분 | 최대 1초 |
| 복구 속도 | 빠름 | 느림 |
| 파일 | dump.rdb | appendonlydir/ |

```bash
BGSAVE                    # 수동 RDB 저장 (백그라운드)
CONFIG SET appendonly yes # AOF 활성화
```

**실무**: RDB + AOF 동시 사용 권장 (Redis 공식). 재시작 시 AOF 우선 복구.

**K8s 주의**: 설정은 startup args로 고정 (`CONFIG SET`은 재시작 시 초기화).
```yaml
args: ["--appendonly", "yes", "--appendfsync", "everysec"]
```

---

## 4. HA (고가용성)

### Replication
```
Master ──복제──▶ Replica1
       ──복제──▶ Replica2
```
- 쓰기: Master만 / 읽기: Replica 가능 (읽기 부하 분산)
- Full Sync: 최초 연결 시 RDB 전체 전송
- Partial Sync: 재연결 시 backlog 범위 내 차분만 전송

```bash
redis-cli INFO replication   # 복제 상태 확인
# master_link_status: up/down
# slave_repl_offset  ← 마스터와 같으면 동기화 완료
```

### Sentinel
- 최소 3대 필요 (quorum 과반수 판정)
- 마스터 장애 시 자동 페일오버
- 페일오버 후 원래 마스터는 자동 복귀 안 함 → 새 마스터의 Replica로 편입

```bash
redis-cli -p 26379 SENTINEL masters          # 마스터 상태
redis-cli -p 26379 SENTINEL failover mymaster # 수동 페일오버
```

페일오버 이벤트 순서:
```
+sdown → +odown → +elected-leader → +failover-triggered → +promoted-slave → +switch-master
```

### Sentinel vs Cluster

| | Sentinel | Cluster |
|---|---|---|
| 용도 | 단순 HA | 대용량 + 수평 확장 |
| 최소 구성 | Master 1 + Replica N + Sentinel 3 | Master 3 + Replica 3 |
| 데이터 샤딩 | 없음 | 16384 슬롯 분산 |

---

## 5. 캐싱 전략 & 메모리 관리

### Eviction Policy (메모리 한도 초과 시)

| 정책 | 설명 | 선택 기준 |
|---|---|---|
| `allkeys-lru` | 전체 키 중 가장 오래 안 쓴 것 삭제 | **캐시 용도 기본값** |
| `volatile-lru` | TTL 있는 키 중 LRU | DB 겸용 (영구 키 보호) |
| `allkeys-lfu` | 전체 키 중 사용 빈도 낮은 것 | 핫 데이터 유지 |
| `noeviction` | 삭제 안 함, 쓰기 에러 반환 | **캐시 용도 사용 금지** |

```bash
CONFIG SET maxmemory 512mb
CONFIG SET maxmemory-policy allkeys-lru
INFO memory   # mem_fragmentation_ratio: 1.5 이상이면 파편화 심각
```

### 캐시 갱신 전략

| 전략 | 동작 | 장단점 |
|---|---|---|
| **Look-Aside** | Miss 시 DB 조회 후 캐시 저장 | 가장 일반적, 초기 Miss 불가피 |
| **Write-Through** | 쓰기 시 캐시 + DB 동시 갱신 | 정합성 보장, 쓰기 느림 |
| **Write-Behind** | 캐시만 쓰고 DB는 비동기 반영 | 쓰기 빠름, 장애 시 유실 위험 |

### Cache Stampede 방어

TTL 만료 순간 대량 요청이 DB에 몰리는 현상.

```bash
# 분산 락으로 방어
SET lock:key "1" NX EX 5   # NX: 없을 때만 저장

# TTL 지터 (만료 시각 분산)
SET product:1 "..." EX 270  # 기본 300초 ± 랜덤
SET product:2 "..." EX 340
```

---

## 6. 모니터링

### SLOWLOG (설치 불필요)

Redis 싱글 스레드 특성상 느린 명령 하나가 전체 블로킹 → 추적 필수.

```bash
CONFIG SET slowlog-log-slower-than 10000  # 10ms 이상 기록
SLOWLOG GET                               # 조회
SLOWLOG LEN                               # 누적 수
SLOWLOG RESET                             # 초기화
```

위험 명령어: `KEYS *`, `SMEMBERS`, `FLUSHALL` → `SCAN`으로 대체.

### INFO 핵심 지표

```bash
INFO memory   → used_memory_human, mem_fragmentation_ratio (정상: 1.0~1.5)
INFO stats    → keyspace_hits, keyspace_misses (히트율 = hits/(hits+misses), 목표 90% 이상)
INFO clients  → connected_clients (지속 증가 시 커넥션 누수 의심)
INFO replication → role, master_link_status, slave_repl_offset
```

### Prometheus + Grafana

```
Redis → redis_exporter(:9121) → ServiceMonitor → Prometheus → Grafana (대시보드 ID: 763)
```

ServiceMonitor 주의: Service port에 **name** 필수 (번호가 아닌 이름으로 매칭).

```yaml
ports:
  - name: metrics   # ← 없으면 ServiceMonitor 매칭 실패
    port: 9121
```

---

## 7. K8s 운영 체크리스트

| 항목 | 확인 명령 |
|---|---|
| Pod 상태 | `kubectl get pods -n online-boutique -o wide` |
| 복제 상태 | `kubectl exec <redis-pod> -- redis-cli INFO replication` |
| 메모리 현황 | `kubectl exec <redis-pod> -- redis-cli INFO memory` |
| 느린 명령 | `kubectl exec <redis-pod> -- redis-cli SLOWLOG GET` |
| Sentinel 상태 | `kubectl exec <sentinel-pod> -- redis-cli -p 26379 SENTINEL masters` |
| 히트율 | `kubectl exec <redis-pod> -- redis-cli INFO stats \| grep keyspace` |

### 접속

```bash
# redis-cart
kubectl exec -it <redis-cart-pod> -n online-boutique -- redis-cli

# sentinel
kubectl exec -it <sentinel-pod> -n online-boutique -- redis-cli -p 26379
```

---

## 8. 자주 나오는 면접 질문

**Q. Redis가 빠른 이유?**
인메모리 + 싱글 스레드(컨텍스트 스위칭 없음) + 단순한 자료구조.

**Q. 싱글 스레드인데 왜 안전한가?**
모든 명령이 순서대로 처리되므로 원자성 자동 보장. 단, 느린 명령이 뒤를 블로킹.

**Q. noeviction이 왜 위험한가?**
메모리 한도 도달 시 쓰기 요청에 에러 반환 → 앱 처리 불가 → 서비스 장애.

**Q. Sentinel이 왜 3대 이상인가?**
quorum(과반수) 판정 필요. 2대면 1대 죽을 때 판정 불가. 최소 3대로 2/3 동의.

**Q. RDB와 AOF 중 무엇을 써야 하나?**
중요 데이터면 둘 다. 순수 캐시면 RDB만 또는 끔. 재시작 시 AOF 우선 복구.

**Q. Cache Stampede란?**
캐시 TTL 만료 순간 대량 요청이 동시에 DB로 몰리는 현상. 분산 락 + TTL 지터로 방어.
