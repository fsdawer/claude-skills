# 자주 쓰는 다이어그램 패턴

## 1. 컨테이너 / 인프라 패턴

볼륨 없을 때 vs 있을 때:
```
  [컨테이너]                  [컨테이너]    [볼륨]
  ┌───────────┐               ┌──────────┐  ┌──────────┐
  │ 데이터    │  ──사라짐──▶  │ 데이터   │──▶│ 파일     │
  └───────────┘               └──────────┘  └──────────┘
  컨테이너 종료 시 소실          컨테이너 종료 후에도 파일 유지
```

네트워크 포트 매핑:
```
  호스트(Mac)                컨테이너
  ┌──────────────────┐       ┌──────────────────┐
  │  포트 6380       │──────▶│  포트 6379        │
  │  (외부 접근용)   │       │  (Redis 내부 포트) │
  └──────────────────┘       └──────────────────┘
```

---

## 2. 캐시 / 저장소 패턴

Cache Hit vs Miss:
```
  요청
   │
   ▼
  [Redis 캐시]
   │         │
   │ HIT     │ MISS
   ▼         ▼
  즉시 반환  [DB 조회] ──▶ Redis에 저장 ──▶ 반환
```

데이터 소실 흐름:
```
  [App] ──write──▶ [Redis: key="abc", score=42]
  
  컨테이너 재시작
        ↓
  [Redis: 비어있음]  ← 인메모리라 소실
  
  [App] ──read──▶ null  ← 데이터 없음
```

---

## 3. 요청 흐름 패턴

API 요청 흐름:
```
  [앱]  ──POST /api/posts──▶  [Spring Controller]
                                      │
                                      ▼
                              [PostService.create()]
                                      │
                              ┌───────┴────────┐
                              │                │
                              ▼                ▼
                           [DB 저장]    [Kafka 이벤트 발행]
                                              │
                                              ▼
                                       [TagConsumer]
                                              │
                                         Redis score+1
```

인증 흐름:
```
  [앱]
   │ 1. 카카오 SDK → accessToken 획득
   │ 2. POST /api/auth/oauth/kakao { accessToken }
   ▼
  [서버]
   │ 3. 카카오 API로 유저 정보 조회
   │ 4. DB upsert
   │ 5. JWT 발급
   ▼
  [앱]  ← access + refresh token 저장
```

---

## 4. 이벤트 / 비동기 패턴

Kafka 비동기:
```
  [PostController]
       │ 게시물 저장 완료
       ▼
  [Kafka Topic: post.created]
       │
  ┌────┴────────────────────┐
  │                         │
  ▼                         ▼
[TagConsumer]          [다른 Consumer들...]
  │ tags 처리
  │ Redis score +1
  ▼
  완료
```

DLQ (Dead Letter Queue):
```
  정상 흐름:
  [Kafka] ──▶ [Consumer] ──▶ 처리 완료

  실패 시:
  [Kafka] ──▶ [Consumer] ──실패──▶ [DLQ]
                                     │
                                  재시도 큐
                                     │
                              3회 후 포기 → 알림
```

---

## 5. DB 관계 패턴

1:N 관계:
```
  [users]           [posts]
  ┌──────────┐      ┌──────────────┐
  │ id (PK)  │◀─────│ user_id (FK) │
  │ nickname │  1:N │ content      │
  └──────────┘      └──────────────┘
```

N:M 중간 테이블:
```
  [posts]         [post_tags]        [tags]
  ┌───────┐       ┌───────────┐      ┌───────────┐
  │ id    │◀──────│ post_id   │      │ id        │
  └───────┘  N:M  │ tag_id    │─────▶│ name      │
                  └───────────┘      └───────────┘
```

---

## 6. 상태 변화 패턴

TagStatus 흐름:
```
  게시물 생성
       │
       ▼
  PENDING ──Kafka 처리 성공──▶ DONE
       │
       └──Kafka 처리 실패──▶ FAILED ──배치 재처리──▶ DONE
```

JWT 만료:
```
  [앱]  ──API 요청──▶  [서버]
                         │
                    access token 만료
                         │
                         ▼
              [POST /api/auth/token/refresh]
                         │
                  refresh token 유효?
                  ┌──────┴──────┐
                 YES            NO
                  │              │
            새 access token   로그아웃
```

---

## 7. 비교 패턴 (Before / After)

```
  [수정 전]                        [수정 후]

  [A] ──────▶ [B]                 [A] ──────▶ [B]
  비용: O(N)                       비용: O(1)
  문제: N+1 쿼리                    해결: 배치 조회 1번
```

커서 vs 오프셋 페이지네이션:
```
  [오프셋 방식]                    [커서 방식]
  LIMIT 20 OFFSET 40              WHERE id < cursor
  │                               LIMIT 20
  └─ 느림: 앞 40개도 읽어야 함    │
                                  └─ 빠름: cursor 이후만 읽음
```
