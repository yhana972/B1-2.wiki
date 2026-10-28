# 항목 3 · React 동작 원리

## 3-1. props와 state의 차이와 상태 위치를 설명할 수 있는가?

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

## 3-2. useEffect 실행 시점과 의존성 배열을 설명할 수 있는가?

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

## 3-3. 비동기 요청의 로딩·성공·실패·빈 상태를 어떻게 처리했는가?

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

## 3-4. state 변경이 렌더링으로 이어지는 지점을 3곳 이상 설명할 수 있는가?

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

---

[Wiki 홈](Home) · [전체 질문 모음](B1-2-Learning-Guide) · [실행 증거](Deployment-and-Evidence)
