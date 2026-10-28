# 항목 4 · 전체 흐름과 선택 이유

## 4-1. 라우팅 → 컴포넌트 → 상태 → 이벤트 → 렌더링을 한 기능으로 설명할 수 있는가?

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

## 4-2. Supabase를 선택한 이유와 연동의 어려움을 설명할 수 있는가?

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

---

[Wiki 홈](Home) · [전체 질문 모음](B1-2-Learning-Guide) · [실행 증거](Deployment-and-Evidence)
