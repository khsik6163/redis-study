# Redis Persistence

## 개요

Redis는 인메모리라 기본적으로 재시작하면 데이터가 사라진다.
Persistence 설정으로 디스크에 저장해 복구 가능하게 만든다.

---

## RDB (Redis Database Snapshot)

지정한 조건 만족 시 메모리 전체를 `dump.rdb` 파일로 저장.

```bash
# 조건 설정 (셋 중 하나라도 만족하면 저장)
save 3600 1       # 1시간 내 키 변경 1개 이상
save 300 100      # 5분 내 키 변경 100개 이상
save 60 10000     # 1분 내 키 변경 10000개 이상

# 수동 저장
BGSAVE   # 백그라운드 저장 (서비스 중단 없음, 실무용)
SAVE     # 포그라운드 저장 (완료 전까지 Redis 멈춤, 운영 중 금지)
LASTSAVE # 마지막 저장 시각 (Unix timestamp)
```

- 장점: 파일 작음, 재시작 빠름
- 단점: 마지막 스냅샷 이후 데이터 손실 가능 (최대 수분)

---

## AOF (Append Only File)

모든 쓰기 명령어를 `appendonlydir/` 에 순서대로 기록.
재시작 시 명령어를 처음부터 재실행해서 복구.

```bash
appendonly yes

# 디스크 동기화 주기
appendfsync always   # 명령마다 즉시 — 손실 없음, 느림
appendfsync everysec # 1초마다 — 최대 1초 손실, 적당 (실무 기본값)
appendfsync no       # OS에 맡김 — 손실 클 수 있음, 빠름
```

- 장점: 데이터 손실 최소 (최대 1초)
- 단점: 파일 큼, 재시작 느림

---

## RDB vs AOF

| | RDB | AOF |
|---|---|---|
| 저장 방식 | 메모리 스냅샷 | 명령어 로그 |
| 파일 | `dump.rdb` | `appendonlydir/` |
| 데이터 손실 | 최대 수분 | 최대 1초 |
| 복구 속도 | 빠름 | 느림 |
| 파일 크기 | 작음 | 큼 |

재시작 시 AOF 파일이 있으면 AOF 우선으로 복구.

---

## 실무 선택 기준

| 상황 | 선택 |
|---|---|
| 순수 캐시 (원본 DB 따로 있음) | RDB만 or 끔 |
| 세션, 카운터 등 손실 민감 | AOF만 |
| 중요 데이터 + 복구 속도 필요 | RDB + AOF 동시 (Redis 공식 권장) |
| AWS ElastiCache 등 매니지드 | 알아서 해줌, 직접 설정 불필요 |

매니지드 환경(ElastiCache, GCP Memorystore 등)에서는 복제/페일오버를 서비스가 담당하므로, persistence보다 **복제 구성(HA)** 이 데이터 보호의 핵심.

---

## K8s에서 Persistence 구성 (간략)

기본 배포는 `emptyDir` — pod 삭제 시 데이터 소멸.
실제 운영 시 PVC 마운트 필수.

```yaml
# PV (StorageClass 없는 환경 → hostPath 직접 생성)
volumes:
  - name: redis-data
    persistentVolumeClaim:
      claimName: redis-cart-pvc

# Redis 시작 옵션으로 AOF + RDB 고정
args:
  - "--appendonly"
  - "yes"
  - "--appendfsync"
  - "everysec"
  - "--save"
  - "300 100"
```

`CONFIG SET`으로 런타임 변경은 가능하나 재시작 시 초기화되므로,
반드시 startup args 또는 ConfigMap으로 고정해야 함.
