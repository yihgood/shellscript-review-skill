# shell-script skills

셸스크립트 리뷰와 QA용 에이전트 스킬 모음입니다. 두 스킬 모두 공개된 다른 스킬을 불러 쓰는 래퍼이며, 그 스킬들의 내용은 포함하지 않습니다.

| 스킬 | 용도 | 의존 스킬 |
|---|---|---|
| `shellscript-review` | 리뷰·오류 확인 요청 시 아래 두 스킬을 연달아 로드해 함께 적용 | [bash-defensive-patterns](https://skills.sh/wshobson/agents/bash-defensive-patterns), [shellcheck-configuration](https://skills.sh/wshobson/agents/shellcheck-configuration) |
| `shellscript-qa` | 스크립트 분석 → QA 플랜 → 승인 후 항목별 서버 실행·기록 → 보고서 | [bats-testing-patterns](https://skills.sh/wshobson/agents/bats-testing-patterns) |

## 설치

Node.js가 필요합니다. `<owner>/<repo>`는 이 저장소 경로로 바꿉니다. `-g`는 사용자 전역 설치, `-y`는 확인 프롬프트 생략입니다. 설치 전에 각 스킬의 보안 평가를 확인하세요.

### shellscript-review

```
npx skills add wshobson/agents@bash-defensive-patterns -g -y
npx skills add wshobson/agents@shellcheck-configuration -g -y
npx skills add <owner>/<repo>@shellscript-review -g -y
```

### shellscript-qa

```
npx skills add wshobson/agents@bats-testing-patterns -g -y
npx skills add <owner>/<repo>@shellscript-qa -g -y
```

## 사용

- 리뷰: "이 셸스크립트 리뷰해줘", "쉘스크립트 오류 봐줘". `shellcheck`가 설치돼 있으면 함께 실행하고, 없으면 해당 항목을 "미검증"으로 표시합니다.
- QA: "이 스크립트 QA 플랜 세워줘", "서버에서 테스트해줘". 플랜을 보여 주고 승인을 받은 뒤 항목을 하나씩 실행합니다. 서버 실행은 SSH 키 인증, 사본 작업, DRY_RUN 우선을 원칙으로 하고, 실제 변경은 항목마다 확인을 받습니다.
