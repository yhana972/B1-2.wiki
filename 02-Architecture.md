# 항목 2 · 구조와 재사용

## 2-1. 데이터 흐름을 Custom Hook으로 분리했고 이유를 설명할 수 있는가?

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

## 2-2. pages/components/hooks/lib로 분리한 이유는 무엇인가?

**짧은 답변**

주소에 해당하는 화면, 재사용 UI, 재사용 상태 로직, 외부 서비스 연결의 책임을 구분하려고 폴더를 나눴습니다.

| 폴더 | 담당 | 예시 |
| --- | --- | --- |
| pages | 라우트 단위 화면 조합과 페이지 동작 | RunDetailPage, RunEditPage |
| components | props로 내용·동작이 달라지는 UI 및 공통 구조 | FormField, RunForm, Layout |
| hooks | 재사용 state·Effect 로직 | useRun |
| lib | 외부 서비스 연결 | supabaseClient |

모든 로직을 App에 모으지 않고 변경 이유가 비슷한 것끼리 묶었습니다. 예를 들어 입력 UI 변경은 FormField, 단건 조회 변경은 useRun에서 찾을 수 있습니다. 다만 목록 조회는 아직 RunListPage 안에 있고 저장 요청은 RunForm, 삭제 요청은 상세 페이지에 있습니다. 모든 서버 요청을 Hook으로 옮긴 구조는 아닙니다.

## 2-3. 재사용 컴포넌트 8개와 분리 기준을 설명할 수 있는가?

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

## 2-4. 공통 상태 UI를 코드에서 보여줄 수 있는가?

**짧은 답변**

목록·상세·수정 페이지가 같은 Loading, ErrorState, EmptyState를 import합니다. 상태 판단은 페이지가 하고, 공통 컴포넌트는 message를 받아 표시합니다.

```jsx
<Loading message="러닝 기록을 불러오는 중..." />
<ErrorState message={error} />
<EmptyState message="러닝 기록을 찾을 수 없습니다." />
```

위 코드는 각 분기에서 사용하는 UI 예시입니다. 세 개를 동시에 렌더링하는 구조가 아닙니다. RunForm의 submitError와 상세 페이지의 deleteError도 ErrorState를 사용합니다.

문구만 다른 비슷한 p 태그를 페이지마다 유지하면 표시 방식이 달라질 수 있으므로 공통 컴포넌트로 묶었습니다.

## 2-5. 분리한 데이터 흐름과 Hook 분리 이유를 다시 설명할 수 있는가?

이 질문은 2-1과 겹치지만, 데이터가 오가는 순서에 초점을 맞춰 설명할 수 있습니다.

**짧은 답변**

URL의 id를 페이지가 useParams로 읽어 useRun에 전달합니다. Hook은 Supabase에서 기록을 조회하고 state를 갱신한 뒤 run·loading·error를 페이지에 반환합니다. 페이지는 그 결과에 맞춰 UI를 선택합니다.

```text
URL → useParams → useRun(id) → Supabase SELECT
    → setRun / setError / setLoading → 페이지 재렌더링
```

조회 로직은 상세와 수정에서 같지만 성공 화면은 다릅니다. 상세는 카드와 BPM, 수정은 RunForm을 보여줍니다. 따라서 조회 로직만 Hook으로 공유하고 화면은 페이지별로 유지했습니다.

---

[Wiki 홈](Home) · [전체 질문 모음](B1-2-Learning-Guide) · [실행 증거](Deployment-and-Evidence)
