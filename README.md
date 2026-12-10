# ICAM Policy Simulator

ICAM(Identity, Credential, and Access Management) 정책 컨셉을 잡기 위한 시뮬레이터입니다.
사람과 AI Agent가 함께 리소스에 접근하는 환경에서 RBAC · Agent · Delegation · Approval · ABAC 정책이 어떻게 조합되어 판단되는지, 설계 단계에서 직접 눌러 보며 검증하는 것이 목적입니다.

> 로컬 모의 환경입니다. 실제 인증/인가 서버와 연동하지 않으며, 토큰 · 결재 · 리소스 실행은 모두 브라우저 안에서 흉내 낸 것입니다.

## 실행

`ICAM_Admin_Simulator_v0.2.html` 파일 하나로 동작합니다. 빌드나 서버, 외부 라이브러리가 필요 없습니다.

- 로컬: 파일을 브라우저로 열기
- 온라인: 아래 [GitHub Pages로 게시](#github-pages로-게시) 참고

## ICAM_Admin_Simulator_v0.2.html 요약

"ICAM Admin | Policy & Runtime Lab" 이라는 관리자 콘솔 형태의 단일 페이지입니다.

### 접근 유형 3가지

| 유형 | 설명 | 평가되는 정책 |
| --- | --- | --- |
| 사용자 직접 (`HUMAN`) | 사용자가 직접 리소스 접근 | RBAC → 속성 조건 → 결재 |
| 사용자 대리 Agent (`DELEGATED_AGENT`) | Agent가 사용자 권한을 위임받아 접근 | RBAC → Agent → Delegation → 속성 조건 → 위임 토큰 → 결재 |
| 독립 Agent (`AUTONOMOUS_AGENT`) | Agent가 자체 권한으로 접근 | Agent → 속성 조건 |

### 화면 구성

| 영역 | 메뉴 | 내용 |
| --- | --- | --- |
| Runtime Lab | 액션 시뮬레이션 | 사용자 · Agent · 리소스 · Action · 인증 수준을 골라 접근 요청을 만들고, PDP 판단 결과(`PERMIT` / `DENY` / `APPROVAL_REQUIRED`)와 단계별 판단 근거를 확인 |
| | 결재 요청 / 현황 | 결재자 역할(USER · MANAGER · SECURITY)을 바꿔 가며 승인 · 반려 · 회수. 다단계 결재는 순서대로 진행 |
| | 위임 및 토큰 현황 | 발급된 위임 인스턴스와 모의 토큰 조회, 위임 회수 |
| Policy Management | RBAC / Agent / Delegation / Approval / ABAC 통합 정책 | 정책 등록 · 편집 · 활성/비활성, JSON 내보내기, 초기화 |
| Operations | 감사 로그 | PDP · AS · Approval · Resource Server · Admin 이벤트 기록 |

### 정책 모델

- **RBAC**: 사용자 역할별로 리소스 유형과 허용 행위 지정
- **Agent**: Agent별 허용 행위와 최소 신뢰 수준
- **Delegation**: 어떤 역할이 어떤 Agent에게 무엇을 위임할 수 있는지, 유효 시간, 위임 결재자
- **Approval**: 특정 행위에 대한 결재 단계(단일/다단계)와 유효 시간
- **ABAC 통합**: 위 네 정책을 참조로 묶고 속성 조건(`sameDepartment`, `authLevel`, `trust`, `classification`, `department`)을 AND로 추가하는 최상위 정책

### 시뮬레이션 흐름 (대리 Agent 기준)

1. **위임 승인 요청** — 기본 정책 검사를 통과하면 위임 결재 등록
2. **결재함에서 승인** — 지정된 결재자 역할로 승인
3. **Token Exchange** — 승인된 위임을 소비해 위임 인스턴스와 모의 토큰 발급 (RFC 8693 컨셉)
4. **API 접근** — 행위에 결재 정책이 걸려 있으면 실행이 차단되고 결재 대기, 승인 후 재요청하면 1회성 결재를 소비하고 실행

그 외 동작:

- 가상 시계(`+1분`, `+10분`)로 결재와 위임의 만료를 확인
- 정책을 수정하면 수정 전에 받은 승인과 위임은 무효가 되어 다시 받아야 함
- 프리셋 4종: 대리 문서 수정 / 독립 로그 조회 / 관리자 반출 / 사용자 직접
- 샘플 데이터: 사용자 3명, Agent 2개, 리소스 3개(개발 설계서, 인사 기밀문서, 서버 로그)

### 데이터 저장

- 정책: 브라우저 `localStorage`에 저장되어 새로고침 후에도 유지 (브라우저 · 주소별로 따로 저장)
- 실행 상태(결재, 위임, 로그, 시계): 세션 전용이며 새로고침하면 사라짐

## GitHub Pages로 게시

GitHub 저장소 화면에서 HTML 파일을 클릭하면 소스 코드만 보입니다. 브라우저에서 바로 실행되게 하려면 GitHub Pages를 켭니다.

1. 저장소의 **Settings → Pages** 이동
2. **Build and deployment → Source** 를 `Deploy from a branch` 로 선택
3. **Branch** 를 `main`, 폴더를 `/ (root)` 로 선택하고 **Save**
4. 1~2분 뒤 같은 화면 상단에 게시 주소가 표시됨

접속 주소:

```
https://aquawitch.github.io/icam-policy-simulator/ICAM_Admin_Simulator_v0.2.html
```

참고:

- 무료 계정은 저장소가 **Public** 이어야 Pages를 쓸 수 있습니다. Private 저장소의 Pages는 유료 플랜(Pro, Team, Enterprise)에서만 지원됩니다.
- 게시된 페이지는 저장소가 Private이어도 주소를 아는 누구나 볼 수 있습니다.
- 파일명 없이 `https://aquawitch.github.io/icam-policy-simulator/` 로 접속하게 하려면 저장소 루트에 `index.html` 이 있어야 합니다. 시뮬레이터 파일을 `index.html` 로 복사하거나, 시뮬레이터로 이동시키는 `index.html` 을 추가하면 됩니다.
- `main` 브랜치에 push 할 때마다 자동으로 다시 게시됩니다.
