# claude-skills

개인 Claude Code 스킬 모음.

## 설치

```
/plugin add fsdawer/claude-skills
```

Claude Code에서 위 명령어 한 줄로 설치된다.

---

## 스킬 목록

### diagram-explainer

기술 개념을 ASCII 다이어그램으로 시각화해서 설명하는 스킬.

"왜 이게 사라져?", "이게 어떻게 동작해?", "A랑 B 차이가 뭐야?" 같은 질문을 하면 박스·화살표·레이블로 구조를 그려서 보여준다.

**트리거 예시:**
- "Redis 볼륨이 뭐야?"
- "Kafka가 어떻게 동작해?"
- "N+1 문제가 왜 생기는 거야?"
- "커서 페이지네이션이 오프셋이랑 뭐가 달라?"

**출력 예시:**

```
지금 상황 (볼륨 없음):

  [Redis 컨테이너]
  ┌─────────────────────┐
  │ tags:trending       │  ← 메모리에만 존재
  │   #갓생  score: 42  │
  │   #공부  score: 38  │
  └─────────────────────┘

  docker-compose down 하는 순간 → 박스 통째로 날아감
  docker-compose up 하면 → 새 박스, 데이터 없음


볼륨 추가 후:

  [Redis 컨테이너]          [redis_data 볼륨]
  ┌─────────────────────┐   ┌──────────────────┐
  │ tags:trending       │──▶│ dump.rdb (파일)  │
  │   #갓생  score: 42  │   │ appendonly.aof   │
  └─────────────────────┘   └──────────────────┘

  docker-compose down → 컨테이너는 삭제되지만 볼륨 파일은 디스크에 남음
  docker-compose up → 새 컨테이너가 볼륨 파일 읽어서 데이터 복구
```

자세한 사용법 → [`skills/diagram-explainer/`](skills/diagram-explainer/)

---

## 구조

```
claude-skills/
├── .claude-plugin/
│   ├── plugin.json       ← 플러그인 설정
│   └── marketplace.json  ← 마켓플레이스 메타데이터
└── skills/
    └── diagram-explainer/
        ├── SKILL.md               ← 스킬 본체
        └── references/
            └── diagram-patterns.md  ← 7가지 다이어그램 패턴
```
