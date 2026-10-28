# B1-2 학습 및 평가 설명 가이드

Running Log의 실제 구현을 바탕으로 미션 체크리스트 16개 질문에 답한 학습 자료입니다. 평가에서 사용할 짧은 답변과 그 답변을 설명할 코드·동작 근거를 함께 정리했습니다. 답변을 그대로 암기하기보다 연결된 코드를 열고 자신의 말로 설명하는 용도로 사용합니다.

- [실행 앱](https://b1-2-flame.vercel.app/)
- [소스 저장소](https://github.com/yhana972/B1-2)
- [README](https://github.com/yhana972/B1-2/blob/main/running-log/README.md)
- 코드 확인 기준: `f5fedd2` — Noto Sans KR 적용까지 반영
- 아래 코드 링크는 설명 당시 커밋에 고정했습니다. 배포 CRUD 증거의 기준 커밋은 별도로 4f4df67이며, 이후 CSS와 폰트가 변경되어 증거 캡처와 현재 화면의 디자인은 다릅니다.
- [주제별 목차](Home) · [배포 증거와 평가 보완](Deployment-and-Evidence) · [스타일과 폰트](UI-and-Styles)

## 항목 1 · 기능 동작

### 1-1. 최소 5개 라우트와 Not Found가 동작하는가?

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

### 1-2. 목록·상세·등록·수정·삭제가 모두 동작하는가?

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

### 1-3. 로딩·에러·빈 상태를 일관되게 표시하는가?

**짧은 답변**

목록·상세·수정 페이지에서 로딩, 오류, 빈 결과, 성공 순서로 분기합니다. 안내 UI는 Loading, ErrorState, EmptyState를 공통으로 사용하고 message prop으로 문구를 바꿉니다.

목록의 빈 상태는 `runs.length === 0`, 단건의 빈 상태는 `run === null`입니다. 조회 오류를 빈 데이터로 취급하지 않고 별도로 표시합니다. 저장과 삭제 실패도 ErrorState를 사용하지만, 조회 오류와 별도 state로 관리해서 기존 폼이나 기록을 유지합니다.

Loading은 `role="status"`, ErrorState는 `role="alert"`로 메시지의 성격을 전달합니다. CSS에서 로딩·빈 결과는 차분한 글자색, 오류는 붉은 글자와 옅은 배경으로 구분합니다. 필드별 입력 오류는 FormField에서 입력 근처에 표시합니다.

**보여줄 코드**: 각 페이지의 return 분기, [Loading.jsx](https://github.com/yhana972/B1-2/blob/f5fedd2/running-log/src/components/Loading.jsx), [ErrorState.jsx](https://github.com/yhana972/B1-2/blob/f5fedd2/running-log/src/components/ErrorState.jsx), [EmptyState.jsx](https://github.com/yhana972/B1-2/blob/f5fedd2/running-log/src/components/EmptyState.jsx)

### 1-4. 필수값 검증·에러 메시지·제출 중 상태가 동작하는가?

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

### 1-5. 배포 URL에서 전체 기능이 동작하는가?

**짧은 답변**

Vercel에 배포했고 환경변수를 별도로 등록했습니다. 배포 앱에서 소수점 거리 기록 작성·조회·수정과 새로고침 후 유지까지 확인했고, 마지막 테스트 기록 삭제는 사용자가 직접 확인했습니다.

- 앱 위치는 저장소의 running-log, 빌드 명령은 npm run build, 출력은 dist입니다.
- VITE_SUPABASE_URL과 VITE_SUPABASE_PUBLISHABLE_KEY를 배포 환경에 등록했습니다.
- vercel.json의 rewrites로 페이지 요청을 index.html에 연결합니다. 직접 접속·새로고침 시에도 React Router가 화면을 선택합니다.
- 3.21 km 기록을 생성하고 3.22 km 및 케이던스 174로 수정했습니다. 새로고침 후 값 유지와 169 ~ 179 BPM 표시를 확인했습니다.
- 테스트 기록 ID 7의 삭제는 사용자가 확인했습니다. 브라우저 자동화가 확인 창에서 멈춘 것은 도구 제약이었으므로 자동화가 DELETE까지 통과했다고 기록하지 않습니다.
- lint와 배포용 build도 통과했습니다.

**보여줄 코드**: [vercel.json](https://github.com/yhana972/B1-2/blob/f5fedd2/running-log/vercel.json), [배포 앱](https://b1-2-flame.vercel.app/)

## 항목 2 · 구조와 재사용

### 2-1. 데이터 흐름을 Custom Hook으로 분리했고 이유를 설명할 수 있는가?

**짧은 답변**

상세와 수정 페이지에서 동일한 단건 조회 state와 useEffect를 반복하고 있어서 useRun(id)으로 분리했습니다. 페이지는 무엇을 보여줄지 담당하고 Hook은 조회와 상태 관리를 담당하게 했습니다.

Hook은 id를 받아 `{ run, loading, error }`를 반환합니다. 두 페이지에서는 다음처럼 사용합니다.

```jsx
const { id } = useParams()
const { run, loading, error } = useRun(id)
```

이점은 중복 감소, 조회 오류 처리의 일관성, 한곳에서의 수정입니다. 단순 함수와 달리 useState와 useEffect를 사용하므로 Custom Hook으로 만들었고 이름을 use로 시작했습니다. Hook은 컴포넌트 최상위에서 호출합니다.

Hook 코드를 공유한다고 state까지 공유하는 것은 아닙니다. 상세 페이지와 수정 페이지의 호출은 각각 독립적인 state를 갖습니다. 전역 저장소나 조회 캐시를 구현한 것은 아닙니다.

**보여줄 코드**: useRun.js와 두 페이지의 useRun(id) 호출부

### 2-2. pages/components/hooks/lib로 분리한 이유는 무엇인가?

**짧은 답변**

주소에 해당하는 화면, 재사용 UI, 재사용 상태 로직, 외부 서비스 연결의 책임을 구분하려고 폴더를 나눴습니다.

| 폴더 | 담당 | 예시 |
| --- | --- | --- |
| pages | 라우트 단위 화면 조합과 페이지 동작 | RunDetailPage, RunEditPage |
| components | props로 내용·동작이 달라지는 UI 및 공통 구조 | FormField, RunForm, Layout |
| hooks | 재사용 state·Effect 로직 | useRun |
| lib | 외부 서비스 연결 | supabaseClient |

모든 로직을 App에 모으지 않고 변경 이유가 비슷한 것끼리 묶었습니다. 예를 들어 입력 UI 변경은 FormField, 단건 조회 변경은 useRun에서 찾을 수 있습니다. 다만 목록 조회는 아직 RunListPage 안에 있고 저장 요청은 RunForm, 삭제 요청은 상세 페이지에 있습니다. 모든 서버 요청을 Hook으로 옮긴 구조는 아닙니다.

### 2-3. 재사용 컴포넌트 8개와 분리 기준을 설명할 수 있는가?

**짧은 답변**

반복되는 UI, props로 달라지는 부분, 담당 역할을 기준으로 나눴습니다. 페이지 자체는 개수에 포함하지 않았고 props를 받는 컴포넌트 8개를 구분했습니다.

| 컴포넌트 | props 예시 | 분리 이유 |
| --- | --- | --- |
| Layout | children | 페이지마다 공통 헤더와 main 구조 적용 |
| RunCard | id, date, distance, duration, cadence | 각 기록을 같은 형식으로 표시 |
| RunForm | initialData, mode | 작성·수정에서 폼과 검증 재사용 |
| FormField | label, type, name, value, onChange, error, step | 5개 입력의 반복 UI 통일 |
| SubmitButton | isSubmitting, label | 제출 상태·문구 표시 분리 |
| Loading | message | 로딩 UI 통일 |
| ErrorState | message | 조회·저장·삭제 오류 UI 통일 |
| EmptyState | message | 빈 목록·없는 기록 UI 통일 |

children도 prop입니다. Header와 Navigation은 공통 구조로 사용하지만 현재 props를 받지 않으므로 위 8개에는 넣지 않았습니다. 재사용 가능하다는 것이 반드시 소스에 여러 번 직접 작성되어야 한다는 뜻은 아닙니다. RunForm 안의 SubmitButton도 작성·수정 화면에서 함께 사용됩니다.

**보여줄 코드**: [components 폴더](https://github.com/yhana972/B1-2/tree/f5fedd2/running-log/src/components)

### 2-4. 공통 상태 UI를 코드에서 보여줄 수 있는가?

**짧은 답변**

목록·상세·수정 페이지가 같은 Loading, ErrorState, EmptyState를 import합니다. 상태 판단은 페이지가 하고, 공통 컴포넌트는 message를 받아 표시합니다.

```jsx
<Loading message="러닝 기록을 불러오는 중..." />
<ErrorState message={error} />
<EmptyState message="러닝 기록을 찾을 수 없습니다." />
```

위 코드는 각 분기에서 사용하는 UI 예시입니다. 세 개를 동시에 렌더링하는 구조가 아닙니다. RunForm의 submitError와 상세 페이지의 deleteError도 ErrorState를 사용합니다.

문구만 다른 비슷한 p 태그를 페이지마다 유지하면 표시 방식이 달라질 수 있으므로 공통 컴포넌트로 묶었습니다.

### 2-5. 분리한 데이터 흐름과 Hook 분리 이유를 다시 설명할 수 있는가?

이 질문은 2-1과 겹치지만, 데이터가 오가는 순서에 초점을 맞춰 설명할 수 있습니다.

**짧은 답변**

URL의 id를 페이지가 useParams로 읽어 useRun에 전달합니다. Hook은 Supabase에서 기록을 조회하고 state를 갱신한 뒤 run·loading·error를 페이지에 반환합니다. 페이지는 그 결과에 맞춰 UI를 선택합니다.

```text
URL → useParams → useRun(id) → Supabase SELECT
    → setRun / setError / setLoading → 페이지 재렌더링
```

조회 로직은 상세와 수정에서 같지만 성공 화면은 다릅니다. 상세는 카드와 BPM, 수정은 RunForm을 보여줍니다. 따라서 조회 로직만 Hook으로 공유하고 화면은 페이지별로 유지했습니다.

## 항목 3 · React 동작 원리

### 3-1. props와 state의 차이와 상태 위치를 설명할 수 있는가?

**짧은 답변**

props는 부모가 자식에게 전달하는 값이고, state는 컴포넌트나 Hook이 관리하면서 변경할 수 있는 값입니다. 값이 필요한 범위에 맞춰 state를 두고 자식에게 값과 변경 함수를 props로 전달했습니다.

| 위치 | state | 이유 |
| --- | --- | --- |
| RunListPage | runs, loading, error | 목록 화면의 조회 상태 |
| useRun | run, loading, error | 상세·수정에서 같은 단건 조회 로직 사용 |
| RunForm | formData, errors, isSubmitting, submitError | 작성·수정 폼의 입력·검증·저장 상태 |
| RunDetailPage | isDeleting, deleteError | 상세 화면에서만 필요한 삭제 상태 |

예를 들어 RunForm이 formData를 관리하고 FormField에 value와 onChange를 전달합니다. 사용자가 입력하면 FormField의 이벤트가 전달받은 handleChange를 실행하고, RunForm의 state를 변경합니다. FormField가 props를 직접 수정하지는 않습니다.

```text
RunForm의 formData → FormField의 value
사용자 입력 → onChange → handleChange → setFormData
           → RunForm 재렌더링 → 새 value 전달
```

수정 페이지의 run은 initialData prop으로 폼에 전달됩니다. 폼의 useState 초기값은 처음 마운트할 때 사용됩니다. 현재는 조회가 끝난 뒤 폼을 렌더링해 초기 데이터를 받습니다. initialData가 바뀌면 useState 초기값이 자동으로 매번 덮어써진다고 설명하면 안 됩니다.

isEdit와 추천 BPM은 기존 값에서 계산할 수 있어 별도 state로 두지 않았습니다. key는 React가 목록 항목을 구분하는 특별한 값이므로 RunCard에서 쓸 id를 별도 prop으로 전달했습니다.

### 3-2. useEffect 실행 시점과 의존성 배열을 설명할 수 있는가?

**짧은 답변**

useEffect는 렌더링 결과가 반영된 뒤 외부 시스템과 동기화하는 로직을 실행할 때 사용했습니다. 목록은 처음 나타날 때 조회하고, 단건은 처음 나타날 때와 id가 바뀔 때 조회합니다.

- RunListPage의 `[]`: 해당 마운트에서 초기 조회를 실행합니다. 페이지가 다시 마운트되면 다시 조회합니다.
- useRun의 `[id]`: 최초 실행에 더해 이전 렌더링과 비교해 id가 달라지면 다시 실행합니다.
- formData가 바뀌는 것만으로 useRun의 조회 Effect가 다시 실행되지는 않습니다.
- id 변경으로 Effect를 다시 실행하기 전과 컴포넌트가 제거될 때 이전 cleanup이 실행됩니다.

useRun은 Effect 안에서 `let ignore = false`를 만들고 cleanup에서 true로 바꿉니다. 늦은 응답이 도착해도 ignore가 true면 state 갱신을 건너뜁니다. 각 Effect 실행은 자기 ignore 변수를 가지며 네트워크 요청 자체를 취소하는 처리는 아닙니다.

개발 환경에서는 main.jsx의 StrictMode 때문에 Effect의 setup과 cleanup을 추가 실행해 문제를 점검할 수 있습니다. 따라서 빈 의존성 배열이라고 개발 중에도 요청이 무조건 한 번뿐이라고 설명하지 않습니다.

Effect에 async 함수를 직접 전달하지 않고 내부 fetchRun을 async로 만든 이유는, Effect의 반환값을 Promise가 아닌 cleanup 함수로 유지하기 위해서입니다.

**보여줄 코드**: useRun.js의 `[id]`, ignore 조건, Effect에서 반환하는 cleanup

### 3-3. 비동기 요청의 로딩·성공·실패·빈 상태를 어떻게 처리했는가?

**짧은 답변**

요청을 시작할 때 로딩을 켜고 이전 오류·기록을 초기화합니다. 성공하면 data를 state에 넣고, 실패하면 오류 메시지를 저장합니다. finally에서 로딩을 끝낸 뒤 결과에 맞는 UI를 렌더링합니다.

```text
시작: loading=true, error='', run=null
성공: run=data
실패: error='조회 실패 안내'
종료: loading=false
화면 선택: loading → error → run 없음 → 성공 화면
```

try/catch/finally는 요청 결과별 흐름을 나눕니다. Supabase 응답의 error가 있으면 throw해서 catch로 보냅니다. await는 해당 async 함수의 다음 처리를 응답까지 기다리게 하며, 기다리는 동안 브라우저 전체가 멈추는 것은 아닙니다.

최초 run이 null이어도 loading이 true이므로 처음부터 기록 없음 문구가 나오지 않습니다. 조회 성공 후 data가 null이면 기록 없음입니다. 실패하면 기록 없음보다 오류 분기가 먼저 선택됩니다.

저장과 삭제는 isSubmitting·isDeleting으로 진행 중 UI를 처리합니다. 삭제 실패는 deleteError에 저장해 조회된 run을 유지하고 재시도할 수 있게 했습니다.

### 3-4. state 변경이 렌더링으로 이어지는 지점을 3곳 이상 설명할 수 있는가?

**짧은 답변**

입력, 검증 오류, 제출 중 버튼, 조회 결과, 삭제 상태에서 state가 화면에 반영되는 것을 보여줄 수 있습니다.

| 이벤트·결과 | state 변경 | 화면 변화 |
| --- | --- | --- |
| 입력 변경 | setFormData | controlled input의 value 변경 |
| 빈 필드 제출 | setErrors | 해당 필드 근처 오류 표시 |
| 오류 필드 재입력 | setErrors로 해당 오류 비움 | 해당 안내 사라짐 |
| 저장 시작·종료 | setIsSubmitting | 저장 중 문구 및 버튼 비활성화·복구 |
| 목록 조회 성공 | setRuns | runs.map으로 카드 목록 표시 |
| 단건 조회 완료 | setRun, setLoading | 로딩 대신 상세 또는 수정 폼 표시 |
| 삭제 시작·실패 | setDeleting, setDeleteError | 삭제 중 문구, 버튼 상태, 오류 표시 |

state setter는 다음 렌더링을 요청합니다. React는 여러 변경을 묶을 수 있으므로 setter 호출마다 별도 화면 갱신이 반드시 한 번씩 일어난다고 설명하지 않습니다. 현재 함수 실행에서 읽는 state는 그 렌더링의 값이며, setter 바로 다음 줄에서 무조건 새 값으로 바뀌는 것도 아닙니다.

BPM은 run.avg_cadence로 계산합니다. 수정 후 새 상세 데이터를 받아 run이 바뀌면 컴포넌트가 재렌더링되면서 계산 결과도 바뀝니다. BPM을 별도 state로 동기화할 필요가 없습니다.

## 항목 4 · 전체 흐름과 선택 이유

### 4-1. 라우팅 → 컴포넌트 → 상태 → 이벤트 → 렌더링을 한 기능으로 설명할 수 있는가?

**짧은 답변: 수정 기능 예시**

상세의 수정 Link를 누르면 `/runs/:id/edit`에 맞는 RunEditPage가 렌더링됩니다. 페이지가 id를 읽고 useRun으로 기존 기록을 가져옵니다. 성공하면 initialData와 mode를 RunForm에 전달합니다. 사용자가 입력하면 formData가 바뀌고, 제출하면 검증과 UPDATE를 수행합니다. 성공 후 상세로 이동해 다시 조회한 값을 표시합니다.

```text
상세의 기록 수정 Link
→ /runs/3/edit
→ App의 Route가 RunEditPage 선택
→ useParams로 '3' 읽기
→ useRun('3')에서 조회 상태 관리 및 SELECT
→ 로딩 UI → 기록이 있으면 RunForm 렌더링
→ initialData={run}, mode="edit"
→ 입력 이벤트 → setFormData → 입력값 재렌더링
→ 제출 이벤트 → 검증 → setIsSubmitting(true)
→ SubmitButton이 저장 중 상태 표시
→ recordData 생성 → ID 조건 UPDATE
→ 오류 및 수정 결과 0개 검사
→ 성공 시 navigate('/runs/3')
→ RunDetailPage와 useRun으로 다시 조회
→ 갱신된 기록과 추천 BPM 표시
```

formData에서는 avgPace·avgCadence를 사용하고 DB 요청에서는 avg_pace·avg_cadence로 변환합니다. formData는 현재 편집값, initialData는 최초에 받은 기존 기록입니다. 저장할 때 initialData를 그대로 보내면 사용자가 바꾼 값이 반영되지 않으므로 현재 formData로 recordData를 만듭니다.

성공 후 이전 화면의 state를 전역으로 공유해 갱신하는 방식이 아니라, 이동한 페이지가 원격 데이터를 재조회하는 방식입니다.

### 4-2. Supabase를 선택한 이유와 연동의 어려움을 설명할 수 있는가?

**선택 이유를 설명하는 답변 예시**

이 미션의 중심은 React의 컴포넌트·state·이벤트와 비동기 UI를 이해하는 것이어서, 서버를 직접 만드는 대신 원격 DB CRUD를 연결할 수 있는 Supabase를 사용했습니다. running_records라는 하나의 핵심 테이블로 범위를 제한하고 React 쪽 데이터 흐름에 집중했습니다.

Firebase와의 성능 비교나 실험을 한 것은 아니므로 그런 경험이 있었다고 주장하지 않습니다. 선택 이유는 프로젝트 목표와 실제 사용 범위로 설명합니다.

**실제로 겪은 문제와 해결**

| 문제 | 원인과 해결 | 배운 점 |
| --- | --- | --- |
| UPDATE 후 이동하지만 값은 그대로 | 응답이 data: [], error: null이었고 UPDATE 정책이 없었음. 공용 데모의 anon UPDATE 정책 추가 후 수정됨 | 오류가 없다는 것과 실제 행이 수정됐다는 것은 다름 |
| 권한·대상 문제를 성공 처리할 수 있음 | UPDATE·DELETE 뒤 select로 결과를 받고 길이가 0이면 오류 처리 | 성공 여부는 반환 결과까지 확인 |
| 단건이 없을 때 예외 | 객체 또는 null인 run에 length 접근. run === null로 변경 | 목록 배열과 단건 객체의 자료형 구분 |
| DB와 폼 이름 불일치 | avg_pace와 avgPace, avg_cadence와 avgCadence를 저장·초기값 단계에서 매핑 | 경계에서 데이터 형식을 변환 |
| 수정 폼에 시간이 비어 보임 | '45:10' 문자열을 number input에 표시하려 함. 시간은 text와 분:초 라벨로 변경 | input 타입과 저장값 형식을 맞추기 |
| 소수점 거리 제출이 막힐 수 있음 | number input의 기본 step이 1. FormField에 step prop을 추가하고 거리에서 0.01 전달 | 브라우저 기본 검증도 확인 |
| 상세 URL 새로고침 문제 예방 | Vercel rewrites로 index.html에 연결 | 서버 주소 처리와 클라이언트 라우팅은 역할이 다름 |

**공용 데모의 범위**

현재는 로그인과 소유자 구분이 없는 학습용 공용 데모입니다. RLS를 켠 상태에서 anon의 조회·작성·수정·삭제를 허용했으며, 누구나 테스트 기록을 바꿀 수 있습니다. 개인별 비공개 러닝 서비스의 권한 설계를 완성했다고 설명하지 않습니다. 향후 실제 개인 기록 서비스로 확장하려면 인증·소유자 컬럼과 소유자 기반 정책이 필요합니다.

환경변수 파일은 Git에서 제외하고 배포 환경에도 별도로 등록했습니다. VITE_ 환경변수와 publishable key는 브라우저에 포함될 수 있으므로, 환경변수 파일을 숨기는 것만으로 데이터 접근이 보호되는 것은 아닙니다. 접근 범위는 서버의 정책으로 제어합니다. secret·service role key는 프론트엔드에 넣지 않습니다.

## 평가 전 짧은 리허설

1. App.jsx에서 5개 라우트와 Not Found를 가리킨다.
2. RunEditPage → useRun → RunForm 순서로 데이터 흐름을 설명한다.
3. FormField의 value·onChange와 RunForm의 formData 관계를 보여준다.
4. 필수값 검증, 제출 중 버튼, 오류·빈 상태 분기를 보여준다.
5. useRun의 [id]와 cleanup을 설명한다.
6. Supabase UPDATE 정책 문제를 어떻게 data: []로 진단했는지 말한다.
7. 배포 앱에서 테스트 기록의 작성·수정·삭제를 시연한다.

선택 과제인 로그인, Context, 메모이제이션과 반응형 고도화는 필수 구현과 구분해서 설명합니다. 완성도 점검과 자신의 이해도 확인은 별개이므로, 답변 중 설명이 막히는 코드는 다시 실행하며 확인합니다.
