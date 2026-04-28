# MonBattle — Phase 1

포켓몬류 1:1 야생 조우 턴제 전투 엔진. Phase 1 구현 (SSOT 기준).

## 빠른 시작

```bash
npm install
npm run dev
```

브라우저에서 http://localhost:3000 열고 크리처 둘 골라서 전투 시작.

## 명령어

| 명령 | 설명 |
|------|------|
| `npm run dev` | 개발 서버 (Next.js) |
| `npm run build` | 프로덕션 빌드 |
| `npm test` | 엔진 단위 테스트 (Vitest, 50개) |
| `npm run typecheck` | TS 타입 체크 |

## 구조

```
src/
├── engine/              # 게임 룰. React 의존성 0%. 순수 TS.
│   ├── types.ts         # 모든 핵심 타입
│   ├── rng.ts           # DefaultRng / SeededRng / FixedRng
│   ├── typeChart.ts     # 18×18 타입 상성
│   ├── statStages.ts    # 능력치 랭크 ±6, 효과 스탯 계산
│   ├── damage.ts        # 본가 데미지 공식, 급소, 명중 판정
│   ├── statusEffects.ts # 6대 상태이상 + 혼란 + 플린치
│   ├── turnResolver.ts  # 턴 진행 6단계 (§7)
│   ├── battleEngine.ts  # 외부 인터페이스 (createBattleEngine)
│   └── hooks/
│       └── transformationHooks.ts  # Phase 4 변신 시스템 인터페이스
├── data/                # 시드 데이터
│   ├── creatures.ts     # 15종 (C001~C015, placeholder)
│   ├── moves.ts         # 40개 기술
│   └── types.ts         # 타입별 라벨/이모지/색상
├── store/
│   └── battleStore.ts   # Zustand. 게임 룰 0줄. engine 호출만.
├── ui/                  # React 컴포넌트
│   ├── BattleScreen.tsx
│   ├── CreatureSprite.tsx
│   ├── HpBar.tsx
│   ├── MoveMenu.tsx
│   └── BattleLog.tsx
└── app/                 # Next App Router
    ├── page.tsx         # 홈 (크리처 선택)
    └── battle/page.tsx
tests/
└── engine/              # Vitest 50개 테스트
```

## 의존 방향 (단방향)

```
data ──▶ engine ◀── store ◀── ui ◀── app
```

엔진은 `data`를 직접 import하지 않는다 (테스트 격리 위해 `moveLookup` 함수로 주입).

## 구현된 §15 결정사항

1. ✅ 레벨 Lv.50 고정
2. ✅ 크리처는 placeholder (C001~C015)
3. ✅ 스프라이트는 단색 실루엣 + 이모지
4. ✅ 도망 확률 100%
5. ✅ 로그 클릭 진행
6. ✅ 상대 AI 무작위 기술 선택

## 구현 결정 (스펙 모호 부분)

**명중률/회피율 랭크 공식.** Bulbapedia 6세대+ 표준 채택: `+n: (3+n)/3`, `-n: 3/(3+|n|)`. (§9의 능력치 랭크와 별도 표.)

**다중 타격 random/crit 판정.** 6세대+ 기준으로 매 타격마다 독립 판정 (5세대 이전은 첫 타격 판정 재사용).

**MoveEffect 단일 union.** 데미지 + 화상 같은 복합 효과는 시드 데이터 단계에서 회피. Phase 4 작업 시 배열 구조로 마이그레이션 검토.

**동시 기절 처리.** 양쪽 동시에 0이 되면 PLAYER_WIN으로 단순화 (본가는 마지막 행동자 승).

## Phase 4 확장 포인트

`/src/engine/hooks/transformationHooks.ts`의 `TransformationSystem` 인터페이스가 Dynamax/Mega/Tera/Z의 공통 추상화. Phase 1 기본값은 `noopTransformationSystem`. Phase 4 작업 시:

```ts
const dynamaxSystem: TransformationSystem = { /* 구현 */ };
createBattleEngine({ moveLookup: MOVE_LOOKUP, transformationSystem: dynamaxSystem });
```

엔진/UI/store 코드는 손대지 않고 변신 시스템 추가 가능.

## 테스트 커버리지

- typeChart: 11개 (단일/듀얼, 0배, STAB)
- damage: 10개 (STAB, 효과적, 듀얼 4배, 화상, 급소 1/24 ~ 5000회 시뮬)
- statStages: 12개 (±6 클램프, 마비 스피드)
- statusEffects: 11개 (타입 면역, 매 턴 데미지, 맹독 누적)
- turnResolver: 6개 (우선도, 스피드, 풀 50턴 시나리오, 도망)

총 50/50 통과.
