# Running Log · 학습 및 평가 Wiki

러닝 기록을 작성·조회·수정·삭제하고 케이던스 기반 음악 BPM을 안내하는 React SPA입니다. 미션 질문에 답할 때 실제 코드와 실행 결과를 함께 확인할 수 있도록 구성했습니다.

## 바로가기

- [배포 앱](https://b1-2-flame.vercel.app/)
- [GitHub 저장소](https://github.com/yhana972/B1-2)
- [README: 실행 방법·환경변수·기술 스택](https://github.com/yhana972/B1-2/blob/main/running-log/README.md)
- **[배포 CRUD 실행 증거와 평가 보완](Deployment-and-Evidence)**

## 학습 순서

기초 개념부터 확인하려면 **[컴포넌트와 Hook: 개념과 차이](Components-and-Hooks)**를 먼저 읽으세요. 실제 코드 예시, 비교표, 30초 설명과 이해도 질문을 담았습니다.

| 페이지 | 다루는 질문 | 핵심 내용 |
| --- | --- | --- |
| [1. 기능 동작](01-Features) | 1-1 ~ 1-5 | 라우팅, CRUD, 상태 UI, 폼 UX, 배포 |
| [2. 구조와 재사용](02-Architecture) | 2-1 ~ 2-5 | 폴더 구조, 재사용 컴포넌트 8개, useRun |
| [3. React 동작 원리](03-React-Concepts) | 3-1 ~ 3-4 | props/state, Effect, 비동기 처리, 렌더링 |
| [4. 전체 흐름과 선택 이유](04-End-to-End) | 4-1 ~ 4-2 | 수정 기능 전체 흐름, Supabase 선택과 문제 해결 |
| [UI와 스타일](UI-and-Styles) | 최근 변경 | 각진 카드·버튼, Noto Sans KR, 반응형·접근성 |

질문 16개를 비전공자용으로 다시 정리했습니다. 각 질문은 **쉬운 설명 → Running Log 예시 → 평가용 짧은 답변 → 코드 근거** 순서입니다. 원래 링크로 읽던 [전체 질문 16개 모음](B1-2-Learning-Guide)도 유지했습니다.

## 평가 직전 확인 순서

1. App.jsx에서 5개 라우트와 Not Found를 설명합니다.
2. RunEditPage → useRun → RunForm으로 데이터 흐름을 따라갑니다.
3. 입력·검증·제출 중 상태가 화면을 바꾸는 예를 듭니다.
4. [배포 실행 증거](Deployment-and-Evidence)를 열어 원격 CRUD 확인 결과를 보여줍니다.
5. UPDATE 정책 누락과 소수점 입력 문제의 원인·해결을 설명합니다.

## 현재 범위와 확인 기준

- 학습 설명·코드 링크 기준: 소스 커밋 0305b84 (쿼리 설명 주석 포함)
- 배포 CRUD 캡처 기준: 소스 커밋 4f4df67
- 로그인과 기록 소유자 구분이 없는 공용 학습 데모입니다.
- 필수값 검증은 구현했고, 시간 형식·양수 범위 검사와 전용 조회 재시도 버튼은 향후 개선입니다.
- 보너스인 로그인·Context·메모이제이션은 구현 완료 항목에 포함하지 않습니다.

평가 통과 여부와 점수는 평가자의 재검토로 결정됩니다. 이 Wiki는 구현 설명과 증거를 찾기 위한 자료입니다.
