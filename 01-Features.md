# 항목 1 · 기능 동작 · 쉬운 설명

낯선 단어는 [기초 개념 페이지](Components-and-Hooks)에서 먼저 확인하세요.

## 1-1. 최소 5개 이상의 라우트가 동작하고, 잘못된 주소에서 Not Found가 표시되는가?

**쉽게 이해하기**

라우트는 “이 주소로 들어오면 어떤 화면을 보여줄지 정한 규칙”입니다. 건물의 방 번호와 비슷합니다. `/runs`는 기록 목록 방, `/runs/new`는 기록 작성 방입니다. 주소가 바뀌면 React Router가 알맞은 페이지를 선택합니다.

**내 프로젝트에서는**

| 주소 | 보여주는 화면 |
| --- | --- |
| `/` | 홈 |
| `/runs` | 기록 목록 |
| `/runs/new` | 새 기록 작성 |
| `/runs/:id` | 특정 기록 상세 |
| `/runs/:id/edit` | 특정 기록 수정 |
| 나머지 주소 | 페이지를 찾을 수 없다는 안내 |

`:id`는 실제 번호가 들어갈 자리입니다. 기록 3번의 상세 주소는 `/runs/3`입니다. App.jsx의 `path="*"`는 등록된 경로에 맞지 않는 주소를 처리합니다.

`/abc`는 방 자체가 없는 경우이고, `/runs/999999`는 상세 화면은 있지만 그 번호의 기록이 없는 경우입니다. 앞의 경우는 NotFoundPage, 뒤의 경우는 EmptyState로 안내합니다.

**평가에서 이렇게 설명하기**

> 주소에 따라 홈·목록·작성·상세·수정 화면을 선택하도록 5개 라우트를 만들었습니다. 잘못된 주소는 NotFoundPage로 안내하고, 내비게이션과 카드 링크로 화면 사이를 이동할 수 있습니다.

**열어볼 코드**: [App.jsx](https://github.com/yhana972/B1-2/blob/0305b84/running-log/src/App.jsx), [Navigation.jsx](https://github.com/yhana972/B1-2/blob/0305b84/running-log/src/components/Navigation.jsx)

## 1-2. 목록 조회·상세 조회·등록·수정·삭제가 모두 동작하는가?

**쉽게 이해하기**

CRUD는 기록장을 관리하는 네 가지 행동의 영어 첫 글자입니다. 만들기(Create), 읽기(Read), 고치기(Update), 지우기(Delete)를 뜻합니다. 목록과 상세 조회는 모두 읽기에 해당합니다.

**내 프로젝트에서는**

| 사용자가 하는 일 | Supabase 요청 | 화면의 결과 |
| --- | --- | --- |
| 기록 목록 열기 | SELECT: 기록 읽기 | 여러 기록 카드 표시 |
| 카드 하나 누르기 | ID로 SELECT | 그 기록만 표시 |
| 새 기록 제출 | INSERT: 기록 추가 | 목록으로 이동 |
| 기록 수정 후 제출 | ID로 UPDATE | 수정한 상세로 이동 |
| 삭제 확인 | ID로 DELETE | 목록으로 이동 |

Supabase는 인터넷으로 접근하는 데이터 저장소입니다. 브라우저에만 잠시 기억하는 것이 아니라 원격 DB에 저장하므로 새로고침 후에도 결과를 확인할 수 있습니다.

저장·삭제 후에는 이동한 페이지가 DB에서 다시 읽습니다. 그래서 새 기록이 나타나거나 삭제한 기록이 사라집니다. 수정·삭제는 `id`로 대상을 정해 다른 기록을 건드리지 않습니다.

**평가에서 이렇게 설명하기**

> Supabase의 running_records 테이블에서 기록을 추가·조회·수정·삭제합니다. 성공 후 이동한 화면이 데이터를 다시 조회해 결과를 보여주고, 새로고침해도 저장·수정·삭제 결과가 유지되는지 확인했습니다.

**열어볼 코드**: [RunListPage.jsx](https://github.com/yhana972/B1-2/blob/0305b84/running-log/src/pages/RunListPage.jsx), [RunForm.jsx](https://github.com/yhana972/B1-2/blob/0305b84/running-log/src/components/RunForm.jsx), [RunDetailPage.jsx](https://github.com/yhana972/B1-2/blob/0305b84/running-log/src/pages/RunDetailPage.jsx)

## 1-3. 로딩·에러·빈 상태가 핵심 화면에서 일관되게 표시되는가?

**쉽게 이해하기**

기록을 요청한 뒤에는 바로 결과가 오지 않을 수 있습니다. 화면이 조용히 비어 있으면 기다리는 중인지 고장인지 알 수 없기 때문에 상황별 안내가 필요합니다.

- 로딩: 아직 답변을 기다리는 중입니다.
- 오류: 요청에 문제가 생겼습니다.
- 빈 상태: 요청은 성공했지만 보여줄 기록이 없습니다.
- 성공: 받은 기록을 보여줍니다.

**내 프로젝트에서는**

Loading, ErrorState, EmptyState라는 공통 안내 컴포넌트를 사용합니다. 목록·상세·수정 페이지가 같은 부품을 사용하되 문구만 다르게 전달합니다. 오류와 기록 없음을 같은 상황으로 취급하지 않습니다.

Loading은 `role="status"`, ErrorState는 `role="alert"`로 안내의 성격을 전달합니다. role은 화면 읽기 도구 등에게 이 요소가 어떤 역할인지 알려주는 속성입니다. 색상은 CSS에서 통일합니다.

**평가에서 이렇게 설명하기**

> 기다리는 중, 실패, 결과 없음, 성공을 구분했습니다. 페이지마다 안내 모양을 새로 만들지 않고 공통 상태 컴포넌트에 message를 전달해 일관되게 표시했습니다.

**열어볼 코드**: [Loading.jsx](https://github.com/yhana972/B1-2/blob/0305b84/running-log/src/components/Loading.jsx), [ErrorState.jsx](https://github.com/yhana972/B1-2/blob/0305b84/running-log/src/components/ErrorState.jsx), [EmptyState.jsx](https://github.com/yhana972/B1-2/blob/0305b84/running-log/src/components/EmptyState.jsx)

## 1-4. 필수값 검증·에러 메시지·제출 중 상태가 동작하는가?

**쉽게 이해하기**

기록하기 버튼을 누른다고 무조건 저장하면 안 됩니다. 필요한 항목을 먼저 확인하고, 빠졌으면 알려줘야 합니다. 서버에 보내는 동안에는 사용자가 같은 버튼을 여러 번 누르지 않도록 진행 중임을 표시합니다.

**내 프로젝트에서는**

```text
제출 클릭
→ 날짜·거리·시간·페이스·케이던스가 비었는지 확인
→ 빠진 값이 있으면 입력 근처에 안내하고 중단
→ 모두 있으면 “저장 중...” 표시 및 버튼 비활성화
→ 서버에 저장
→ 성공하면 이동 / 실패하면 안내
```

errors는 필드별 안내, submitError는 서버 저장 실패 안내입니다. 수정할 때 입력값을 바꾸면 해당 필드의 오류를 지웁니다. `finally`는 성공·실패 뒤 공통으로 실행하는 자리라서 저장 중 상태를 해제하는 데 사용했습니다.

현재는 필수값 중심 검증입니다. 시간 `45:10`의 초 범위나 모든 잘못된 형식까지 검사하지는 않습니다. 거리는 `step="0.01"`로 소수점 두 자리 입력을 허용합니다.

**평가에서 이렇게 설명하기**

> 빈 필드는 저장 전에 막고 각 입력 근처에 오류를 표시합니다. 저장 중에는 버튼을 잠그고 문구를 바꾸며, 저장 실패 시 입력값을 유지하고 실패 메시지를 보여줘 다시 시도할 수 있게 했습니다.

**열어볼 코드**: [RunForm.jsx](https://github.com/yhana972/B1-2/blob/0305b84/running-log/src/components/RunForm.jsx)의 handleSubmit, [SubmitButton.jsx](https://github.com/yhana972/B1-2/blob/0305b84/running-log/src/components/SubmitButton.jsx)

## 1-5. 배포된 URL에서 CRUD를 포함한 기능이 동작하는가?

**쉽게 이해하기**

내 컴퓨터에서만 열리는 앱과 다른 사람도 인터넷 주소로 열 수 있는 앱은 다릅니다. 배포는 만든 앱을 인터넷에서 접속할 수 있게 올리는 과정입니다. 배포 주소가 있다는 것과 기능이 실제로 된다는 것도 구분해야 합니다.

**내 프로젝트에서는**

Vercel에 앱을 올리고 Supabase 연결 설정을 별도로 등록했습니다. 배포 앱에서 3.21 km 기록을 만들고, 상세를 연 뒤 3.22 km와 케이던스 174로 바꿨습니다. 새로고침해도 값이 유지되고 추천 BPM이 169 ~ 179로 바뀌는 것을 확인했습니다.

테스트 기록 삭제는 사용자가 직접 수행했습니다. 이후 같은 ID의 기록 없음 화면과 목록에서 사라진 상태를 다시 조회해 캡처했습니다. [실행 기록과 캡처](Deployment-and-Evidence)에 실제 확인 범위를 구분해 적었습니다.

`vercel.json`은 상세 주소를 직접 열거나 새로고침했을 때 앱이 먼저 열리게 합니다. 그다음 React Router가 맞는 화면을 고릅니다.

**평가에서 이렇게 설명하기**

> Vercel 배포 주소에서 원격 CRUD를 확인했고, 실행 로그와 화면 캡처를 저장소에 제출했습니다. 배포 환경에도 Supabase 환경변수를 등록했고 상세 주소 직접 접속도 확인했습니다.

**보여줄 자료**: [배포 앱](https://b1-2-flame.vercel.app/), [배포 실행 증거](Deployment-and-Evidence)

---

[Wiki 홈](Home) · [전체 질문 16개](B1-2-Learning-Guide) · [배포 증거](Deployment-and-Evidence)
