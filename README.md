# Redis Study

클라우드 엔지니어 관점에서 Redis를 단계별로 학습한 내용입니다.
Kubernetes 환경(kubeadm + Cilium)에서 직접 구축하며 실습했습니다.

## 학습 환경

- Kubernetes v1.29.15 (1 master, 2 workers)
- CNI: Cilium v1.19.1
- Redis: alpine (standalone → replica → sentinel 구성)
- Monitoring: Prometheus + Grafana (kube-prometheus-stack)

## 목차

| 파일 | 주제 | 핵심 내용 |
|---|---|---|
| [00_Redis_총정리](./00_Redis_총정리.md) | 전체 요약 | 자료구조부터 모니터링까지 한 페이지 정리 |
| [01_기초_자료구조](./01_기초_자료구조.md) | 자료구조 5종 | String, Hash, List, Sorted Set, Set |
| [02_Persistence](./02_Persistence.md) | 영속성 | RDB, AOF, K8s PVC 구성 |
| [03_HA](./03_HA.md) | 고가용성 | Replication 원리, Sentinel 페일오버, Cluster 개념 |
| [04_캐싱전략_메모리관리](./04_캐싱전략_메모리관리.md) | 캐싱 전략 | Eviction Policy, Look-Aside/Write-Through, Cache Stampede |
| [05_모니터링_옵저버빌리티](./05_모니터링_옵저버빌리티.md) | 모니터링 | SLOWLOG, INFO 지표, redis_exporter + Grafana 구축 |

## Kubernetes 매니페스트

| 파일 | 설명 |
|---|---|
| [redis-replica.yaml](./redis-replica.yaml) | Master + Replica 구성 |
| [redis-sentinel.yaml](./redis-sentinel.yaml) | Sentinel 3대 구성 |
| [redis-cart-pv.yaml](./redis-cart-pv.yaml) | hostPath PV/PVC |
| [redis-exporter.yaml](./redis-exporter.yaml) | Prometheus용 redis_exporter |
| [redis-servicemonitor.yaml](./redis-servicemonitor.yaml) | ServiceMonitor (Prometheus 자동 수집) |

## 주요 실습 내용

- Online Boutique 클러스터의 `redis-cart`로 Hash 자료구조 직접 확인
- RDB + AOF 동시 적용, K8s startup args로 영속 설정
- Master → Replica 복제 상태 모니터링 (`INFO replication`)
- Sentinel 페일오버 이벤트 실시간 구독
- Eviction Policy 설정 및 캐시 히트율 측정
- SLOWLOG로 Sentinel PING 270ms 지연 원인 분석 (fork() 블로킹)
- redis_exporter + ServiceMonitor + Grafana 대시보드 구축 (ID: 763)

## 참고

- [Redis 공식 문서](https://redis.io/docs/)
- [redis_exporter](https://github.com/oliver006/redis_exporter)
- [kube-prometheus-stack](https://github.com/prometheus-community/helm-charts/tree/main/charts/kube-prometheus-stack)
