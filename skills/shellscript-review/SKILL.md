---
name: shellscript-review
description: 셸스크립트(쉘스크립트, bash, sh) 리뷰·오류 확인·검토·점검 요청 시 사용. bash-defensive-patterns와 shellcheck-configuration 두 스킬을 연달아 로드해 함께 적용한다. "셸스크립트 리뷰", "쉘스크립트 검토", "스크립트 오류 봐줘", "shellcheck", "bash 점검" 등에 트리거.
---

# 셸스크립트 리뷰

이 스킬은 아래 두 스킬을 불러 쓰는 래퍼다. 두 스킬이 설치돼 있어야 한다.

## 사전 조건

두 스킬 중 하나라도 스킬 목록에 없으면 리뷰를 시작하지 말고 사용자에게 아래 설치 명령을 안내한다.

```
npx skills add wshobson/agents@bash-defensive-patterns -g -y
npx skills add wshobson/agents@shellcheck-configuration -g -y
```

## 절차

1. 대상 스크립트를 먼저 읽는다. 경로가 없으면 사용자에게 묻는다.
2. Skill 도구로 아래 두 스킬을 **연달아** 로드한다. 한 응답에서 순서대로 호출한다.
   - `bash-defensive-patterns`: 방어적 작성 기준(에러 처리, 따옴표, 안전한 종료 등)
   - `shellcheck-configuration`: ShellCheck 정적 분석 활용
3. 로드한 두 스킬의 지침을 함께 적용해 리뷰한다. 규칙이 충돌하면 대상 프로젝트의 자체 규칙(CLAUDE.md 등)을 우선한다.
4. 검증 명령을 실제로 실행한다.
   - `bash -n <파일>` 문법 검사
   - `shellcheck`가 설치돼 있으면 실행한다. 없으면 없다고 밝히고, 실행하지 못한 항목은 "미검증"으로 표시한다.
   - 줄바꿈이 CRLF인지 확인한다 (Windows 체크아웃).
5. 파일은 수정하지 않는다. 사용자가 요청할 때만 고친다.

## 결과 형식

- 사용자의 언어로 짧게 쓴다.
- 심각도 순(오류 > 경고 > 개선)으로 `파일:줄` 형식으로 나열하고, 각 항목에 이유와 수정안을 한 줄씩 붙인다.
- 실행한 검증과 실행하지 못한 검증을 구분해 마지막에 적는다.
