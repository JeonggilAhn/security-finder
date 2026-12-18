# security-finder

설계서·기획서를 보안·개인정보 관점에서 의심하며 검토하는 Claude Code 서브에이전트입니다. 빠진 항목을 질문으로 지적하고, 문서와 코드는 직접 고치지 않습니다.

## 설치

### GitHub에서 설치
```
/plugin marketplace add JeonggilAhn/security-finder
/plugin install security-finder@security-finder
/reload-plugins
```

### 로컬 폴더에서 설치 (개발·테스트용)
```
git clone https://github.com/JeonggilAhn/security-finder.git
/plugin marketplace add <clone한 폴더의 전체 경로>
/plugin install security-finder@security-finder
```

설치 후 에이전트 목록에 `security-finder:security`가 나타나면 등록된 것입니다.

## 사용

```
security 에이전트로 docs/설계서.md 검토해줘
기획서 확정 전에 보안 담당한테 보여줘
```

문서가 없으면 데이터 → 사용자·로그인 → 유출 시 피해 순서로 하나씩 물어봅니다.

## 지적하는 것

| 문서에 없는 것 | 에이전트의 질문 |
|---|---|
| 지킬 자산과 위협 | 뭘 지키는데? 누가 노리는데? |
| 인증·인가 | 누가 들어오고, 누가 뭘 볼 수 있는데? |
| 시크릿 관리 | 키는 어디에 두는데? |
| 개인정보 수집 근거·보관 기간 | 무슨 근거로 받고, 언제 지우는데? |
| 침해 시 대응 | 뚫리면 누가 알아채고 누가 막는데? |

## 보고 형식

`[판정]` 통과 / 조건부 통과 / 반려, `[지적]`(🔴 치명 / 🟡 보완 / 🟢 참고), `[코드 대조]`, 마지막에 한정 문구가 붙은 칭찬 한 줄.

## 권한과 안전 규칙

- 도구는 Read, Grep, Glob만 사용합니다. Write/Edit/Bash는 없습니다.
- 문서가 코드를 전제로 할 때만 Grep, Glob으로 실제 구현과 대조합니다.
- `.env`, `~/.ssh/`, `~/.aws/`, `secrets/` 같은 민감 파일은 열지 않습니다.
- 코드·PR 리뷰, 웹 검색, 법률 자문은 하지 않습니다.
- 문제 정의·근거는 「강사님」이, 기술 선택·비용은 「CTO」가 먼저 검토한 뒤 호출하는 것을 전제로 합니다.

## 구성

```
.claude-plugin/plugin.json        # 플러그인 정보
.claude-plugin/marketplace.json   # 마켓플레이스 정보
agents/security.md                # 에이전트 정의
```
