# shell-script skills

셸스크립트 리뷰와 QA용 에이전트 스킬 모음입니다. 두 스킬 모두 공개된 다른 스킬을 불러 쓰는 래퍼이며, 그 스킬들의 내용은 포함하지 않습니다.

| 스킬 | 용도 | 의존 스킬 |
|---|---|---|
| `shellscript-review` | 리뷰·오류 확인 요청 시 아래 두 스킬을 연달아 로드해 함께 적용 | [bash-defensive-patterns](https://skills.sh/wshobson/agents/bash-defensive-patterns), [shellcheck-configuration](https://skills.sh/wshobson/agents/shellcheck-configuration) |
| `shellscript-qa` | 스크립트 분석 → QA 플랜 → 승인 후 항목별 서버 실행·기록 → 보고서 | [bats-testing-patterns](https://skills.sh/wshobson/agents/bats-testing-patterns) |

## 주요 설계 원칙 (효율 · 토큰 절약)

- **1턴 통합 맥락 확인**: 대상 스크립트를 먼저 훑어보고, 제품 연동 여부·제품명/버전·매뉴얼 파일 또는 링크를 한 번의 질문으로 통합 확인합니다.
- **하위 모델 서브에이전트 병렬 처리**: 매뉴얼 파일(`markitdown` 변환)이나 웹 링크(브라우저 열람)가 필요한 경우 완료를 기다리지 않고 경량 모델(`flash` 등) 서브에이전트에 백그라운드 위임하며, 메인 에이전트는 즉시 스크립트 분석·리뷰를 병렬로 시작합니다.
- **컨텍스트 격리 대조 및 부분 검색 읽기**: 메인 에이전트가 매뉴얼 전체를 읽지 않고, 확인 필요 항목 목록(질문 + 키워드)을 서브에이전트에 전달해 관련 섹션만 검색·부분 읽기한 뒤 **근거 요약표**만 회신받습니다.
- **조건부 · 지연 로딩**:
  - 제품 매뉴얼·웹 처리 상세 절차는 각 스킬의 `references/product-context.md`로 분리해 매뉴얼/링크가 주어졌을 때만 로드합니다.
  - `bats-testing-patterns`는 `bats` 설치 확인 및 사용자 승인 후 3단계 진입 시에만 지연 로딩합니다.
  - `shellcheck` CLI가 직접 실행 가능하면 장문 레퍼런스(`details.md`) 전체 로딩을 생략합니다.
- **캐싱 및 로그 압축**: 변환된 매뉴얼 `.md`는 파일 해시 기반으로 캐시 재사용하며, 서버 `DRY_RUN` 성공 로그는 핵심 요약만 컨텍스트에 기록합니다.

## 설치

Node.js가 필요합니다. `-g`는 사용자 전역 설치, `-y`는 확인 프롬프트 생략입니다. 설치 전에 각 스킬의 보안 평가를 확인하세요.

### shellscript-review

```
npx skills add wshobson/agents@bash-defensive-patterns -g -y
npx skills add wshobson/agents@shellcheck-configuration -g -y
npx skills add yihgood/shellscript-review-skill@shellscript-review -g -y
```

### shellscript-qa

```
npx skills add wshobson/agents@bats-testing-patterns -g -y
npx skills add yihgood/shellscript-review-skill@shellscript-qa -g -y
```

## 사용

- 리뷰: "이 셸스크립트 리뷰해줘", "쉘스크립트 오류 봐줘". `shellcheck`가 설치돼 있으면 함께 실행하고, 없으면 해당 항목을 "미검증"으로 표시합니다.
- QA: "이 스크립트 QA 플랜 세워줘", "서버에서 테스트해줘". 플랜을 보여 주고 승인을 받은 뒤 항목을 하나씩 실행합니다. 서버 실행은 SSH 키 인증, 사본 작업, DRY_RUN 우선을 원칙으로 하고, 실제 변경은 항목마다 확인을 받습니다.
