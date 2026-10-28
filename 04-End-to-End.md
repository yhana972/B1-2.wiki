# 항목 4 · 전체 흐름과 선택 이유 · 쉬운 설명

낯선 단어는 [기초 개념 페이지](Components-and-Hooks)에서 먼저 확인하세요.

## 4-1. 라우팅 → 컴포넌트 → 상태 → 이벤트 → 렌더링을 한 기능으로 설명할 수 있는가?

**쉽게 이해하기**

주소는 “어떤 화면인가”, 컴포넌트는 “화면을 무엇으로 만들까”, state는 “지금 어떤 정보를 기억하나”, 이벤트는 “사용자가 무엇을 했나”, 렌더링은 “그 결과 화면이 어떻게 보이나”에 해당합니다.

각 용어를 따로 외우기보다 기록 하나를 수정하는 과정을 따라가면 연결됩니다.

**내 프로젝트에서는: 기록 3번 수정**

```text
1. 상세의 기록 수정 링크 클릭
2. /runs/3/edit 주소에 맞는 RunEditPage 선택
3. 주소에서 기록 번호 '3' 읽기
4. useRun으로 3번 기록 요청, 로딩 표시
5. 응답을 받아 기록이 있으면 RunForm 표시
6. 기존 값과 수정 모드를 props로 전달
7. 사용자가 거리 변경 → formData 변경 → input 표시 변경
8. 수정하기 클릭 → 필수값 확인 → 저장 중 버튼 표시
9. 현재 입력값으로 DB의 3번 기록 UPDATE
10. 오류와 수정 결과 확인
11. 성공하면 /runs/3으로 이동
12. 상세가 다시 조회해 변경된 값과 BPM 표시
```

initialData는 처음 불러온 기록이고 formData는 사용자가 현재 편집하는 값입니다. 저장할 때는 변경된 formData를 보내야 합니다. DB의 avg_cadence와 폼의 avgCadence처럼 이름이 다른 값도 요청 전에 맞춥니다.

성공 후 전역으로 모든 화면의 데이터를 바꾸는 방식은 아닙니다. 이동한 페이지가 DB에서 다시 읽어서 최신 결과를 보여줍니다.

**평가에서 이렇게 설명하기**

> 수정 주소로 이동하면 페이지가 ID로 기존 기록을 가져와 폼에 전달합니다. 입력 이벤트가 formData를 바꾸고, 제출하면 검증과 UPDATE를 실행합니다. 성공 후 상세로 이동해 데이터를 다시 조회하면서 변경된 기록과 BPM이 표시됩니다.

**열어볼 코드**: [App.jsx](https://github.com/yhana972/B1-2/blob/0305b84/running-log/src/App.jsx) → [RunEditPage.jsx](https://github.com/yhana972/B1-2/blob/0305b84/running-log/src/pages/RunEditPage.jsx) → [useRun.js](https://github.com/yhana972/B1-2/blob/0305b84/running-log/src/hooks/useRun.js) → [RunForm.jsx](https://github.com/yhana972/B1-2/blob/0305b84/running-log/src/components/RunForm.jsx)

## 4-2. Supabase를 선택한 이유와 연동 중 어려움을 설명할 수 있는가?

**쉽게 이해하기**

DB는 기록을 보관하는 저장소입니다. 이 과제는 React 화면과 데이터 흐름을 배우는 것이 중심이므로 서버를 직접 만드는 대신 Supabase로 원격 저장소를 연결했습니다. 여러 저장소의 성능을 비교 실험했다고 말할 필요는 없습니다.

RLS는 “이 요청이 어떤 기록을 읽거나 바꿔도 되는가”를 정하는 DB 접근 규칙입니다. 클라이언트 코드가 맞아도 이 규칙에 허용되지 않으면 원하는 행이 바뀌지 않을 수 있습니다.

**내 프로젝트에서 실제로 겪은 문제**

| 증상 | 알아낸 원인 | 고친 방법 |
| --- | --- | --- |
| 수정 후 화면은 이동했지만 값은 그대로 | UPDATE 정책 없음. 응답은 data: [], error: null | 공용 데모 UPDATE 정책 추가, 수정 결과 0개도 실패 처리 |
| 없는 기록에서 오류 | 객체 또는 null인 run에 length 접근 | run === null로 확인 |
| 수정 폼의 시간이 비어 보임 | 45:10을 숫자 전용 input에 넣음 | 시간은 text input 사용 |
| 3.21 km 제출 제한 | 숫자 input 기본 간격이 1 | 거리 step을 0.01로 지정 |

이 경험에서 **오류가 없다는 말과 실제 기록이 바뀌었다는 말은 다르다**는 것을 배웠습니다. 그래서 수정·삭제 결과도 확인합니다.

현재는 로그인 없는 공용 테스트 앱입니다. 누구나 테스트 기록을 수정·삭제할 수 있으므로 개인별 비공개 서비스의 권한을 완성했다고 설명하지 않습니다. 개인 서비스로 확장하려면 로그인과 소유자 구분이 필요합니다.

실제 키 값은 .env.local에 두고 Git에서는 제외했습니다. VITE_ 설정은 브라우저 코드에 포함되므로 파일을 숨기는 것만으로 DB 접근을 보호하는 것은 아닙니다. 브라우저용 publishable key와 DB 정책을 사용하고 secret key는 넣지 않습니다.

**평가에서 이렇게 설명하기**

> React 학습에 집중하려고 서버를 직접 만들지 않고 Supabase로 원격 CRUD를 연결했습니다. UPDATE 정책이 없어 수정 결과가 0개인 문제를 겪었고, 응답을 확인해 원인을 찾았습니다. 정책 설정과 결과 검사로 고쳤으며 현재는 공용 테스트 앱이라는 범위를 명확히 했습니다.

**열어볼 자료**: [README의 Supabase 설명](https://github.com/yhana972/B1-2/blob/main/running-log/README.md), [쿼리 주석이 있는 RunForm.jsx](https://github.com/yhana972/B1-2/blob/0305b84/running-log/src/components/RunForm.jsx)

---

[Wiki 홈](Home) · [전체 질문 16개](B1-2-Learning-Guide) · [배포 증거](Deployment-and-Evidence)
