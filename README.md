# 📚 study

매일 공부한 내용을 정리하고 있습니다.

그날그날 적은 공부 메모를 주제별로 나누고, 빠진 설명을 채워 하나의 글로 다듬어 올립니다.
같은 내용이 Notion 「Knowledge Hub」에도 같은 구조로 정리됩니다.

## 폴더 구조

`대분류 → 주제 → 글` 순서로 쌓입니다. 각 폴더의 `README.md`가 목차입니다.

<!-- tree:start -->
```
study
├─ 01.자료구조
│   ├─ 해시
│   │   └─ 해시 테이블의 동작 원리와 충돌 해결
│   ├─ 트리
│   │   ├─ 이진 트리의 종류와 배열 표현
│   │   ├─ 스레드 이진 트리와 Morris 순회 (O(1) 공간 순회)
│   │   ├─ 이진 트리 직렬화와 역직렬화
│   │   └─ LCA (최소 공통 조상) — 단순 방식과 Binary Lifting(희소 배열)
│   └─ 힙
│       └─ 우선순위 큐와 힙 · 삽입과 삭제 과정
├─ 02.Frontend
├─ 03.Backend
│   ├─ Java
│   │   └─ try-with-resources와 AutoCloseable · Closeable
│   └─ Spring
│       └─ RestTemplate과 WebClient
├─ 04.Database
│   ├─ 데이터베이스 아키텍처 노트
│   │   └─ 파티셔닝: 파티션 프루닝과 수평·수직·기능 파티셔닝
│   └─ 오라클 SQL 튜닝 노트
│       ├─ 인덱스로 찾았는데 왜 테이블 액세스가 비쌀까: ROWID와 버퍼캐시
│       ├─ NL 조인, 소트 머지 조인, 해시 조인은 무엇이 다르고 언제 고를까
│       ├─ 실행 계획의 SORT는 언제 정렬하고, 어떻게 줄일까
│       ├─ 디스크 소트는 Temp에서 정렬할까: 외부 병합 정렬로 따라가 보는 런과 병합
│       ├─ 같은 네 행, 다른 SORT: 실행 계획의 정렬 오퍼레이션 일곱 가지가 하는 일
│       ├─ 최근 주문 20건 API로 따라가는 SORT 튜닝: 인덱스, Top-N, 키셋 페이지네이션
│       ├─ 커밋 직후 전원이 꺼지면 변경은 살아남을까: 버퍼캐시, Redo, Log Force at Commit
│       ├─ 100만 건 배치는 어디서 느려질까: One SQL, Array Processing, Direct Path, 파티션
│       ├─ 같은 행인데 UPDATE는 기다리고 SELECT는 기다리지 않는 이유: 오라클 Lock과 동시성 제어
│       ├─ 오라클 아키텍처: SGA, PGA와 백그라운드 프로세스
│       ├─ SQL 처리 과정: 하드 파싱, 소프트 파싱, 바인드 변수와 커서
│       └─ 논리적 I/O와 물리적 I/O
├─ 05.Infra
│   └─ 쿠버네티스
│       ├─ 쿠버네티스 오브젝트와 매니페스트 기본 구조
│       ├─ Deployment 구성과 업데이트 전략
│       ├─ Deployment 밖의 주요 오브젝트: 노출 · 설정 · 상태 · 스토리지 · 자가 치유
│       └─ 쿠버네티스 네트워크: Namespace · CNI · Flannel · Service로 패킷 따라가기
├─ 06.트러블슈팅
├─ 07.자격증
│   └─ CKA
│       ├─ 쿠버네티스 클러스터 구조와 동작 원리
│       ├─ 기출: 삭제된 MariaDB Deployment를 기존 PV로 복구하기
│       └─ 기출: NetworkPolicy를 지원하는 CNI 설치하기 (Flannel vs Calico)
└─ 08.ETC
```
<!-- tree:end -->
