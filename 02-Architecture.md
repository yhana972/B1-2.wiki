# 항목 2 · 구조와 재사용 · 쉬운 설명

낯선 단어는 [기초 개념 페이지](Components-and-Hooks)에서 먼저 확인하세요.

## 2-1. 데이터 흐름을 Custom Hook으로 분리했고 그 이유를 설명할 수 있는가?

**쉽게 이해하기**

상세 화면과 수정 화면은 보여주는 모습은 다르지만 둘 다 “기록 번호로 기존 기록을 불러오는 일”이 필요합니다. 같은 일을 두 곳에 복사하면 나중에 고칠 때 두 곳을 모두 찾아야 합니다.

그래서 조회에 필요한 state와 Effect를 useRun이라는 Custom Hook으로 묶었습니다. state는 변하는 정보를 기억하는 값, Effect는 화면이 나타나거나 조건이 바뀔 때 외부 데이터와 맞추는 처리라고 생각하면 됩니다.

**내 프로젝트에서는**

```jsx
const { run, loading, error } = useRun(id)
```

이 한 줄로 기록(run), 기다리는지(loading), 실패 안내(error)를 받습니다. 페이지는 받은 결과로 무엇을 보여줄지 정합니다.

Hook은 **일하는 방법을 재사용**합니다. 상세와 수정 화면이 useRun을 호출해도 하나의 state를 자동으로 공유하는 것은 아닙니다. 각 호출의 state는 독립적입니다.

**평가에서 이렇게 설명하기**

> 상세와 수정에서 같은 단건 조회 코드가 반복돼 useRun으로 분리했습니다. 조회 로직은 Hook에서 관리하고 각 페이지는 자기 화면을 구성하도록 역할을 나눴습니다.

**열어볼 코드**: [useRun.js](https://github.com/yhana972/B1-2/blob/0305b84/running-log/src/hooks/useRun.js)

## 2-2. pages/components/hooks/lib로 폴더를 나눈 이유는 무엇인가?

**쉽게 이해하기**

옷을 한 서랍에 모두 넣는 대신 종류별로 나누면 찾기 쉽듯, 코드도 역할별로 모았습니다. 기능을 고칠 때 어디를 열어야 할지 알기 위한 구조입니다.

**내 프로젝트에서는**

| 폴더 | 쉬운 역할 설명 | 예시 |
| --- | --- | --- |
| pages | 주소에 맞춰 보여줄 한 화면 | RunDetailPage, RunEditPage |
| components | 화면을 조립하는 부품 | FormField, RunCard |
| hooks | 반복되는 상태·조회 처리 | useRun |
| lib | 외부 서비스 연결 준비 | supabaseClient |

버튼 표시를 고치면 SubmitButton, 단건 조회를 고치면 useRun, 경로 연결을 고치면 App을 봅니다. 모든 서버 요청을 Hook으로 옮긴 것은 아닙니다. 저장은 RunForm, 삭제는 상세 페이지가 담당합니다.

**평가에서 이렇게 설명하기**

> 화면 전체, 재사용 UI, 재사용 상태 로직, 외부 서비스 연결을 구분했습니다. 관련 코드를 찾고 고치기 쉽게 하려는 구조입니다.

**열어볼 코드**: [src 폴더](https://github.com/yhana972/B1-2/tree/0305b84/running-log/src)

## 2-3. 재사용 컴포넌트 8개와 나눈 기준을 설명할 수 있는가?

**쉽게 이해하기**

컴포넌트는 화면 부품입니다. 모양이 비슷한 입력칸을 다섯 번 따로 만들기보다 하나를 만들고 이름과 값을 바꿔 쓰는 방식입니다. 전달받는 정보인 props에 따라 내용이나 동작이 달라집니다.

**내 프로젝트에서는**

| 부품 | 하는 일 | 바꿔 전달하는 정보 |
| --- | --- | --- |
| Layout | 공통 헤더 아래 페이지 표시 | children: 넣을 화면 |
| RunCard | 러닝 기록 한 개 표시 | 날짜·거리·시간·ID 등 |
| RunForm | 작성·수정 입력 화면 | 기존 기록과 작성/수정 모드 |
| FormField | 입력칸과 오류 표시 | label, value, onChange 등 |
| SubmitButton | 제출 버튼 | 저장 중인지, 문구 |
| Loading | 기다리는 중 안내 | message |
| ErrorState | 실패 안내 | message |
| EmptyState | 기록 없음 안내 | message |

children도 prop입니다. Header와 Navigation은 현재 props가 없어 이 8개에 넣지 않았습니다. 여러 곳에서 반복되는 UI인지, 혼자 맡길 명확한 역할이 있는지, props로 달라질 부분이 있는지를 기준으로 나눴습니다.

**평가에서 이렇게 설명하기**

> 입력, 버튼, 기록 카드와 상태 안내처럼 반복되거나 역할이 분명한 UI를 분리했습니다. props를 바꿔 작성·수정이나 여러 기록에 재사용합니다. 페이지 컴포넌트는 8개 계산에 넣지 않았습니다.

**열어볼 코드**: [components 폴더](https://github.com/yhana972/B1-2/tree/0305b84/running-log/src/components)

## 2-4. 공통 상태 UI를 코드에서 보여줄 수 있는가?

**쉽게 이해하기**

같은 종류의 안내판은 같은 양식을 쓰고 문구만 바꾸는 것입니다. 요청이 끝났는지 판단하는 곳과 안내판을 그리는 곳을 나눴습니다.

**내 프로젝트에서는**

```jsx
<Loading message="러닝 기록을 불러오는 중..." />
<ErrorState message={error} />
<EmptyState message="러닝 기록을 찾을 수 없습니다." />
```

위는 각 상황에서 쓰는 예시이며 세 개를 동시에 띄운다는 뜻이 아닙니다. 목록·상세·수정 페이지가 상황에 맞는 하나를 선택합니다. 저장·삭제 실패에도 ErrorState를 사용합니다.

예를 들어 목록이 비면 “아직 러닝 기록이 없습니다”, 상세 기록이 없으면 “러닝 기록을 찾을 수 없습니다”를 같은 EmptyState에 전달합니다.

**평가에서 이렇게 설명하기**

> 상태 판단은 페이지가 하고 안내 표시는 공통 컴포넌트가 합니다. 같은 부품을 import해서 message만 바꾸기 때문에 페이지마다 안내 UI가 제각각 되지 않습니다.

**열어볼 코드**: [RunListPage.jsx](https://github.com/yhana972/B1-2/blob/0305b84/running-log/src/pages/RunListPage.jsx)의 return 부분과 상태 컴포넌트 3개

## 2-5. Hook으로 분리한 데이터 흐름과 그 이유를 설명할 수 있는가?

**쉽게 이해하기**

2-1은 왜 분리했는지 묻는 질문이고, 여기서는 기록이 어디서 와서 어디로 가는지 순서대로 설명하면 됩니다. ID는 기록을 찾는 번호표입니다.

**내 프로젝트에서는**

```text
주소 /runs/3
→ 페이지가 useParams로 '3' 읽기
→ useRun에 '3' 전달
→ Supabase에 3번 기록 요청
→ 결과를 run에 저장
→ 페이지가 기록을 화면에 표시
```

useParams는 주소에서 번호를 읽는 함수입니다. useRun은 해당 번호의 기록을 가져오는 Hook입니다. 결과가 같아도 상세 페이지는 카드·BPM, 수정 페이지는 입력 폼으로 표시합니다.

**평가에서 이렇게 설명하기**

> URL의 id를 useRun에 전달하면 Hook이 DB를 조회해 기록과 로딩·오류 상태를 돌려줍니다. 조회 과정은 두 화면에서 같아서 공유하고, 결과를 표시하는 방식은 페이지마다 다르게 유지했습니다.

**열어볼 코드**: [RunEditPage.jsx](https://github.com/yhana972/B1-2/blob/0305b84/running-log/src/pages/RunEditPage.jsx), [useRun.js](https://github.com/yhana972/B1-2/blob/0305b84/running-log/src/hooks/useRun.js)

---

[Wiki 홈](Home) · [전체 질문 16개](B1-2-Learning-Guide) · [배포 증거](Deployment-and-Evidence)
