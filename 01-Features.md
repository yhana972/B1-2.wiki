# 항목 1 · 기능 동작

## 1-1. 최소 5개 라우트와 Not Found가 동작하는가?

**짧은 답변**

홈, 목록, 작성, 상세, 수정으로 5개 경로를 만들었습니다. React Router로 주소와 페이지 컴포넌트를 연결했고, 맞는 경로가 없으면 NotFoundPage가 나오도록 `path="*"`를 추가했습니다.

| 경로 | 컴포넌트 | 역할 |
| --- | --- | --- |
| `/` | HomePage | 서비스 소개 |
| `/runs` | RunListPage | 목록 조회 |
| `/runs/new` | RunCreatePage | 기록 작성 |
| `/runs/:id` | RunDetailPage | 단건 조회, BPM 추천, 삭제 |
| `/runs/:id/edit` | RunEditPage | 기존 기록 수정 |
| `*` | NotFoundPage | 잘못된 페이지 주소 안내 |

`main.jsx`의 BrowserRouter가 라우팅 환경을 제공하고, `App.jsx`의 Routes와 Route가 페이지를 선택합니다. 공통 Layout은 라우트 바깥에서 헤더와 내비게이션을 유지합니다. Link는 앱 내부 이동을 처리하고 useNavigate는 저장·삭제 성공 후 이동을 처리합니다.

`/runs/999999`는 상세 경로에 맞지만 해당 데이터가 없는 경우이고, `/abc`는 경로 자체가 없는 경우입니다. 두 상황을 각각 EmptyState와 NotFoundPage로 구분했습니다. `:id`는 라우트 정의의 매개변수 표시이며 실제 주소는 `/runs/3`처럼 씁니다.

**보여줄 코드**: [App.jsx](https://github.com/yhana972/B1-2/blob/f5fedd2/running-log/src/App.jsx), [main.jsx](https://github.com/yhana972/B1-2/blob/f5fedd2/running-log/src/main.jsx)

## 1-2. 목록·상세·등록·수정·삭제가 모두 동작하는가?

**짧은 답변**

핵심 데이터는 Supabase의 running_records 테이블입니다. 목록과 상세는 SELECT, 작성은 INSERT, 수정은 UPDATE, 삭제는 DELETE로 구현했고 성공 후 화면 이동과 재조회를 통해 결과를 보여줍니다.

| 기능 | 처리 | 성공 후 동작 |
| --- | --- | --- |
| 목록 | select('*').order('date', { ascending: false }) | runs를 map으로 카드 렌더링 |
| 상세 | select('*').eq('id', id).maybeSingle() | run 객체와 추천 BPM 표시 |
| 작성 | insert([recordData]) | `/runs` 이동 후 목록 조회 |
| 수정 | update(recordData).eq('id', initialData.id).select() | 해당 상세 주소 이동 후 조회 |
| 삭제 | delete().eq('id', run.id).select('id') | `/runs` 이동 후 목록 조회 |

목록은 여러 개이므로 배열, 상세는 객체 또는 null로 관리합니다. maybeSingle()은 조건에 맞는 행이 없으면 data가 null이 될 수 있어서 `run === null`로 검사합니다. UPDATE와 DELETE는 ID 조건으로 대상을 한정하며, 반환된 배열이 비었으면 성공으로 이동하지 않고 오류로 처리합니다.

**보여줄 코드**: [RunListPage.jsx](https://github.com/yhana972/B1-2/blob/f5fedd2/running-log/src/pages/RunListPage.jsx), [useRun.js](https://github.com/yhana972/B1-2/blob/f5fedd2/running-log/src/hooks/useRun.js), [RunForm.jsx](https://github.com/yhana972/B1-2/blob/f5fedd2/running-log/src/components/RunForm.jsx), [RunDetailPage.jsx](https://github.com/yhana972/B1-2/blob/f5fedd2/running-log/src/pages/RunDetailPage.jsx)

## 1-3. 로딩·에러·빈 상태를 일관되게 표시하는가?

**짧은 답변**

목록·상세·수정 페이지에서 로딩, 오류, 빈 결과, 성공 순서로 분기합니다. 안내 UI는 Loading, ErrorState, EmptyState를 공통으로 사용하고 message prop으로 문구를 바꿉니다.

목록의 빈 상태는 `runs.length === 0`, 단건의 빈 상태는 `run === null`입니다. 조회 오류를 빈 데이터로 취급하지 않고 별도로 표시합니다. 저장과 삭제 실패도 ErrorState를 사용하지만, 조회 오류와 별도 state로 관리해서 기존 폼이나 기록을 유지합니다.

Loading은 `role="status"`, ErrorState는 `role="alert"`로 메시지의 성격을 전달합니다. CSS에서 로딩·빈 결과는 차분한 글자색, 오류는 붉은 글자와 옅은 배경으로 구분합니다. 필드별 입력 오류는 FormField에서 입력 근처에 표시합니다.

**보여줄 코드**: 각 페이지의 return 분기, [Loading.jsx](https://github.com/yhana972/B1-2/blob/f5fedd2/running-log/src/components/Loading.jsx), [ErrorState.jsx](https://github.com/yhana972/B1-2/blob/f5fedd2/running-log/src/components/ErrorState.jsx), [EmptyState.jsx](https://github.com/yhana972/B1-2/blob/f5fedd2/running-log/src/components/EmptyState.jsx)

## 1-4. 필수값 검증·에러 메시지·제출 중 상태가 동작하는가?

**짧은 답변**

handleSubmit에서 기본 폼 제출을 막고 다섯 필드의 필수값을 검사합니다. 오류가 있으면 errors state를 갱신하고 서버 요청 전에 종료합니다. 요청 중에는 isSubmitting으로 버튼을 비활성화하고 저장 중 문구를 표시합니다.

1. event.preventDefault()로 브라우저의 기본 폼 제출을 막습니다.
2. 날짜·거리·시간·평균 페이스·케이던스가 비어 있는지 검사합니다.
3. newErrors가 있으면 setErrors 후 return합니다.
4. 검증을 통과하면 이전 오류를 비우고 isSubmitting을 true로 바꿉니다.
5. 비동기 저장을 수행하고 실패 시 submitError를 표시합니다.
6. finally에서 isSubmitting을 false로 되돌립니다.

입력 변경 시 해당 필드의 errors[name]을 비웁니다. SubmitButton은 제출 상태와 label만 받아 표시합니다. `disabled`에는 boolean, 버튼 안에는 문자열을 넣도록 구분했습니다.

현재 검증은 필수값 중심입니다. 시간의 분:초 형식, 음수 거리, 공백만 있는 페이스 같은 모든 도메인 규칙까지 검증하는 것은 아닙니다. 거리 input은 `step="0.01"`을 전달해 소수점 두 자리 입력을 허용하고, 분:초 시간은 text input으로 받습니다.

**보여줄 코드**: RunForm의 handleChange·handleSubmit, [FormField.jsx](https://github.com/yhana972/B1-2/blob/f5fedd2/running-log/src/components/FormField.jsx), [SubmitButton.jsx](https://github.com/yhana972/B1-2/blob/f5fedd2/running-log/src/components/SubmitButton.jsx)

## 1-5. 배포 URL에서 전체 기능이 동작하는가?

**짧은 답변**

Vercel에 배포했고 환경변수를 별도로 등록했습니다. 배포 앱에서 소수점 거리 기록 작성·조회·수정과 새로고침 후 유지까지 확인했고, 마지막 테스트 기록 삭제는 사용자가 직접 확인했습니다.

- 앱 위치는 저장소의 running-log, 빌드 명령은 npm run build, 출력은 dist입니다.
- VITE_SUPABASE_URL과 VITE_SUPABASE_PUBLISHABLE_KEY를 배포 환경에 등록했습니다.
- vercel.json의 rewrites로 페이지 요청을 index.html에 연결합니다. 직접 접속·새로고침 시에도 React Router가 화면을 선택합니다.
- 3.21 km 기록을 생성하고 3.22 km 및 케이던스 174로 수정했습니다. 새로고침 후 값 유지와 169 ~ 179 BPM 표시를 확인했습니다.
- 테스트 기록 ID 7의 삭제는 사용자가 확인했습니다. 브라우저 자동화가 확인 창에서 멈춘 것은 도구 제약이었으므로 자동화가 DELETE까지 통과했다고 기록하지 않습니다.
- lint와 배포용 build도 통과했습니다.

**보여줄 코드**: [vercel.json](https://github.com/yhana972/B1-2/blob/f5fedd2/running-log/vercel.json), [배포 앱](https://b1-2-flame.vercel.app/)

---

[Wiki 홈](Home) · [전체 질문 모음](B1-2-Learning-Guide) · [실행 증거](Deployment-and-Evidence)
