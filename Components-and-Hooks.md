# 컴포넌트와 Hook: 개념과 차이

Running Log를 예로 컴포넌트와 Hook의 역할을 구분하는 학습·설명 자료입니다. 코드를 그대로 외우기보다 “이 부분은 화면을 구성하는가, 상태 로직을 제공하는가?”를 기준으로 읽어보세요.

## 1. 컴포넌트란?

컴포넌트는 React 화면을 구성하는 단위입니다. 이 프로젝트에서는 JavaScript 함수가 props를 받고 JSX를 반환하는 형태로 만들었습니다. 큰 화면을 작은 역할로 나누고 조합할 수 있게 합니다.

예를 들어 러닝 기록 입력 화면은 RunForm 안에 여러 FormField와 SubmitButton을 조합한 것입니다. 하나의 페이지도 컴포넌트이고, 페이지 안의 작은 버튼도 컴포넌트일 수 있습니다.

### 실제 예: SubmitButton

```jsx
function SubmitButton({ isSubmitting, label }) {
  return (
    <button type="submit" disabled={isSubmitting}>
      {isSubmitting ? '저장 중...' : label}
    </button>
  )
}
```

부모 폼에서는 이렇게 사용합니다.

```jsx
<SubmitButton
  isSubmitting={isSubmitting}
  label={isEdit ? '수정하기' : '기록하기'}
/>
```

- props로 제출 상태와 문구를 받습니다.
- 받은 값에 맞는 버튼 UI를 반환합니다.
- 저장 요청 자체는 부모 RunForm이 담당합니다.
- 부모 state가 바뀌면 버튼도 새 props를 받아 화면에 반영합니다.

**컴포넌트가 반드시 자기 state를 가져야 하는 것은 아닙니다.** SubmitButton은 별도 state 없이 props만으로 동작합니다. 반면 RunForm은 입력 state와 저장 동작을 함께 관리합니다.

컴포넌트 이름은 대문자로 시작하고 `<SubmitButton />`처럼 렌더링합니다. 소문자 `<button>`은 HTML 요소를 뜻합니다. 함수라는 이유로 `SubmitButton()`을 직접 호출하는 대신 JSX로 React가 렌더링하도록 합니다.

## 2. Hook이란?

Hook은 함수 컴포넌트나 Custom Hook에서 React 기능을 사용할 때 호출하는 함수입니다.

| Hook | 이 프로젝트에서의 역할 |
| --- | --- |
| useState | 입력값·조회 결과·로딩·오류처럼 렌더링 사이에 유지할 상태 관리 |
| useEffect | 렌더링 결과가 반영된 뒤 ID에 맞는 원격 데이터를 조회하는 동기화 처리 |
| useParams | React Router가 URL에서 해석한 id 읽기 |
| useNavigate | 저장·삭제 성공 후 앱 내부 경로 이동 |

useState와 useEffect는 React에서, useParams와 useNavigate는 React Router에서 제공합니다. 모든 Hook이 React 본체의 내장 함수인 것은 아닙니다.

### useState의 간단한 예

```jsx
const [isSubmitting, setIsSubmitting] = useState(false)
```

isSubmitting은 현재 렌더링의 상태값, setIsSubmitting은 다음 상태를 지정하는 함수입니다. 이를 true로 바꾸면 다음 렌더링에서 버튼이 저장 중 상태를 받습니다. Hook 자체를 화면에 태그처럼 배치하는 것은 아닙니다.

## 3. Custom Hook이란?

Custom Hook은 Hook을 사용하는 로직을 목적에 맞게 묶어 직접 만든 함수입니다. 이름은 use로 시작하고, 이 프로젝트의 useRun이 해당합니다.

상세 페이지와 수정 페이지는 서로 다른 화면이지만 “ID에 맞는 기록 한 개를 조회하고 로딩·오류를 관리한다”는 동작은 같습니다. 이 반복을 useRun으로 묶었습니다.

### 실제 useRun의 구성

아래는 구조를 설명하기 위한 축약입니다. 실제 요청과 cleanup 코드는 [useRun.js](https://github.com/yhana972/B1-2/blob/b41d347/running-log/src/hooks/useRun.js)를 참고하세요.

```js
function useRun(id) {
  const [run, setRun] = useState(null)
  const [loading, setLoading] = useState(true)
  const [error, setError] = useState('')

  // 실제 코드의 useEffect에서 id에 맞는 기록을 조회하고
  // 위 state를 갱신하며, cleanup으로 이전 응답을 무시합니다.

  return { run, loading, error }
}
```

이 코드는 설명용 골격이며 단독으로 조회를 수행하는 완성 구현은 아닙니다.

페이지는 다음처럼 호출합니다.

```jsx
const { id } = useParams()
const { run, loading, error } = useRun(id)
```

useRun은 JSX 화면 대신 조회 상태를 반환합니다. 상세 페이지는 그 결과로 RunCard와 BPM을 보여주고, 수정 페이지는 RunForm을 보여줍니다.

## 4. 컴포넌트와 Hook의 차이

| 구분 | 컴포넌트 | Hook / Custom Hook |
| --- | --- | --- |
| 중심 역할 | UI 구성과 조합 | React 기능 사용 또는 상태 로직 제공 |
| 이름 | RunForm, SubmitButton | useState, useRun |
| 사용 방식 | `<RunForm />` | `useRun(id)` |
| 입력 | props 객체 | 함수 인자 |
| 반환 | 렌더링할 내용, 보통 JSX | 목적에 맞는 값·함수·객체 등 |
| Running Log 예 | FormField가 입력과 오류 문구 표시 | useRun이 단건 조회 결과와 진행 상태 제공 |
| 재사용 대상 | 화면 구성 | 상태를 사용하는 동작과 처리 흐름 |

이 표는 대표적인 역할 구분입니다. 컴포넌트도 Hook을 사용해 상태·이벤트·데이터 요청을 처리할 수 있으므로 “컴포넌트에는 UI 코드만 있어야 한다”는 뜻은 아닙니다. Hook도 반드시 서버 요청을 해야 하는 것은 아닙니다.

반환값이 JSX인지 여부만으로 무조건 판별하지도 않습니다. 컴포넌트는 null 등을 반환할 수 있고 Hook의 반환 형태도 자유롭습니다. 중요한 것은 역할과 호출 방식입니다.

## 5. 둘은 어떻게 함께 동작하나?

Running Log의 실제 연결 순서입니다.

```text
/runs/3 접속
→ RunDetailPage 컴포넌트 렌더링
→ useParams()로 '3' 읽기
→ useRun('3') 호출
→ Hook 안의 state와 Effect로 조회 상태 관리
→ 페이지가 loading/error/run에 맞는 UI 선택
→ 조회 응답으로 state 변경
→ 페이지가 다시 렌더링되어 기록과 BPM 표시
```

**데이터를 준비하는 공통 로직은 useRun, 그 결과를 화면으로 구성하는 것은 페이지 컴포넌트**가 담당합니다. useRun을 호출할 때마다 새 컴포넌트를 만드는 것은 아닙니다. 그 호출을 포함한 컴포넌트 렌더링에서 Hook의 state를 사용합니다.

## 6. 자주 헷갈리는 부분

### Hook을 공유하면 데이터도 공유하나?

아닙니다. 상세와 수정 페이지가 각각 useRun을 호출하면 독립적인 state를 갖습니다. 동일한 ID로 호출해도 자동으로 같은 state나 캐시를 공유하지 않습니다. 현재 useRun에는 전역 저장소나 요청 캐시가 없습니다.

### 함수 이름 앞에 use만 붙이면 Hook인가?

이름만 바꿔 상태 기능이 생기지는 않습니다. 일반 계산 함수는 일반 함수로 둘 수 있습니다. useRun은 실제로 useState와 useEffect를 사용하기 때문에 Custom Hook입니다. Hook이 필요한 동작을 이름만 바꿔 일반 함수에서 호출하는 것도 올바르지 않습니다.

### Hook은 어디서 호출하나?

이 프로젝트에서 사용하는 useState·useEffect·useRun은 컴포넌트 또는 Custom Hook의 최상위에서 호출합니다. 조건문·반복문·클릭 이벤트 함수 안에 넣지 않습니다. React가 렌더링마다 Hook을 같은 순서로 연결할 수 있어야 하기 때문입니다.

```jsx
// 올바른 위치: 컴포넌트 최상위
const { run, loading, error } = useRun(id)

// 이후 JSX에서 상태에 따라 표시할 화면을 선택
if (loading) return <Loading message="불러오는 중..." />
```

useEffect 안의 async 조회 함수는 일반 함수이며, 그 안에서 useState를 새로 호출하지 않습니다. 반면 이미 최상위에서 받은 setRun 같은 state setter는 응답 처리에서 호출할 수 있습니다.

### 언제 무엇을 분리하나?

- 같은 입력 UI가 반복된다면 FormField 같은 컴포넌트를 고려합니다.
- 서로 다른 화면에서 같은 조회·state 흐름이 반복된다면 useRun 같은 Custom Hook을 고려합니다.
- state 없이 케이던스에서 BPM을 계산하는 것이라면 일반 계산식이나 일반 함수로 충분합니다.
- 한 번만 쓰더라도 복잡한 동작을 이해하기 쉽게 나누기 위해 분리할 수 있습니다. 모든 짧은 코드를 억지로 분리할 필요는 없습니다.

## 7. 평가에서 말할 30초 답변

> 컴포넌트는 화면을 구성하는 단위이고, Hook은 함수 컴포넌트에서 state나 Effect 같은 기능을 사용하게 해주는 함수입니다. 저는 반복되는 화면은 FormField와 SubmitButton 같은 컴포넌트로 분리했고, 상세·수정 페이지의 중복 조회 로직은 useRun이라는 Custom Hook으로 분리했습니다. 페이지가 useRun으로 조회 상태를 받아 UI를 선택하는 구조입니다. Hook 코드를 재사용해도 각 호출의 state가 자동으로 공유되는 것은 아닙니다.

## 8. 이해도 확인 질문

1. SubmitButton이 컴포넌트인 이유와 useRun이 Custom Hook인 이유를 설명할 수 있나요?
2. 버튼 문구만 바꾸려면 어느 파일, 조회 실패 처리 방식을 바꾸려면 어느 파일을 보나요?
3. RunForm도 useState를 사용하는데 왜 컴포넌트라고 부르나요?
4. 상세와 수정에서 useRun을 호출하면 같은 run state를 공유하나요?
5. setRun을 응답 처리에서 호출하는 것과 useState를 이벤트 안에서 호출하는 것은 어떻게 다른가요?

직접 설명한 뒤 위 내용을 다시 읽어보세요. 2번은 SubmitButton / useRun, 3번은 UI를 반환하는 컴포넌트가 Hook을 사용하는 관계, 4번은 독립적인 state, 5번은 이미 만든 state의 갱신과 Hook 호출 위치의 차이입니다.

## 코드와 공식 학습 자료

- [SubmitButton.jsx](https://github.com/yhana972/B1-2/blob/b41d347/running-log/src/components/SubmitButton.jsx)
- [RunForm.jsx](https://github.com/yhana972/B1-2/blob/b41d347/running-log/src/components/RunForm.jsx)
- [useRun.js](https://github.com/yhana972/B1-2/blob/b41d347/running-log/src/hooks/useRun.js)
- [RunDetailPage.jsx](https://github.com/yhana972/B1-2/blob/b41d347/running-log/src/pages/RunDetailPage.jsx)
- [React 공식 문서: Your First Component](https://react.dev/learn/your-first-component)
- [React 공식 문서: Reusing Logic with Custom Hooks](https://react.dev/learn/reusing-logic-with-custom-hooks)

[Wiki 홈](Home) · [React 동작 원리](03-React-Concepts)
