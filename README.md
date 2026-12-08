# shellscript-review

셸스크립트 리뷰·오류 확인 요청 시 아래 두 스킬을 연달아 로드해 함께 적용하는 에이전트 스킬입니다.

- [bash-defensive-patterns](https://skills.sh/wshobson/agents/bash-defensive-patterns)
- [shellcheck-configuration](https://skills.sh/wshobson/agents/shellcheck-configuration)

이 저장소의 스킬은 위 두 스킬을 불러 쓰는 래퍼이며, 두 스킬의 내용은 포함하지 않습니다.

## 설치

Node.js가 필요합니다. 아래 세 줄을 순서대로 실행합니다. `<owner>/<repo>`는 이 저장소 경로로 바꿉니다.

```
npx skills add wshobson/agents@bash-defensive-patterns -g -y
npx skills add wshobson/agents@shellcheck-configuration -g -y
npx skills add <owner>/<repo>@shellscript-review -g -y
```

`-g`는 사용자 전역 설치, `-y`는 확인 프롬프트 생략입니다. 설치 전에 각 스킬의 보안 평가를 확인하세요.

## 사용

"이 셸스크립트 리뷰해줘", "쉘스크립트 오류 봐줘"처럼 요청하면 됩니다. `shellcheck`가 설치돼 있으면 함께 실행하고, 없으면 해당 항목을 "미검증"으로 표시합니다.
