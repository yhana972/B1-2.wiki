# 배포 실행 증거와 평가 보완

## 제출 링크

- [배포 앱](https://b1-2-flame.vercel.app/)
- [GitHub 저장소](https://github.com/yhana972/B1-2)
- [README](https://github.com/yhana972/B1-2/blob/main/running-log/README.md)
- **[배포 CRUD 수행 로그·화면 캡처 3장](https://github.com/yhana972/B1-2/blob/main/running-log/docs/deployment-verification.md)**
- **[평가 피드백 15개별 보완 대응표](https://github.com/yhana972/B1-2/blob/main/running-log/docs/evaluation-followup.md)**

## 실제 확인한 흐름

| 단계 | 수행 내용 | 확인 결과 |
| --- | --- | --- |
| 작성 | 2026-10-28 / 3.21 km / 20:15 / 6:18 / 172 spm 입력 | 배포 목록에 새 기록 ID 7 표시 |
| 조회 | 목록에서 ID 7 상세 진입 | 입력값과 추천 167 ~ 177 BPM 표시 |
| 수정 | 거리 3.22 km, 케이던스 174로 변경 | 상세 이동 후 새로고침해도 유지, 추천 169 ~ 179 BPM |
| 삭제 | 사용자가 테스트 기록 삭제 | 이후 같은 ID 재조회 시 기록 없음, 목록에서도 제외 |

작성·조회·수정·새로고침은 브라우저 도구로 확인했습니다. 삭제 확인 창에서 자동화가 멈춰 삭제는 사용자가 수행했고, 이후 기록 없음과 목록 제외 상태를 별도 재조회해 캡처했습니다. 자동화가 삭제 요청까지 끝냈다고 설명하지 않습니다.

## 화면 증거

### 수정 후 새로고침

촬영 URL: https://b1-2-flame.vercel.app/runs/7

![수정 후 새로고침한 기록](https://raw.githubusercontent.com/yhana972/B1-2/main/running-log/docs/evidence/01-updated-record-after-reload.png)

### 삭제된 기록 재조회

촬영 URL: https://b1-2-flame.vercel.app/runs/7

![삭제한 ID 재조회](https://raw.githubusercontent.com/yhana972/B1-2/main/running-log/docs/evidence/02-deleted-record.png)

### 삭제 후 목록

촬영 URL: https://b1-2-flame.vercel.app/runs

![삭제 후 목록](https://raw.githubusercontent.com/yhana972/B1-2/main/running-log/docs/evidence/03-list-after-delete.png)

캡처는 테스트 시점의 실제 화면이며 주소창은 포함되지 않아 촬영 URL을 따로 적었습니다. 삭제한 테스트 ID는 현재 기록 없음이 정상입니다. 이 캡처의 코드 기준은 4f4df67이고 이후 디자인은 [UI와 스타일](UI-and-Styles)에서 설명합니다.

## 평가 피드백 처리

평가 당시 15개 중 #5가 실행 증거 미제출로 FAIL, 나머지는 PASS였습니다. 기능 동작을 확인한 것과 그 증거를 제출 저장소에 넣는 것을 구분하지 못해 문서 보완이 필요했습니다.

- 1b4d5d3: 배포 로그와 화면 캡처 추가, README에서 연결.
- 77beb27: 갱신 흐름·컴포넌트 사용 기준·상태 UI·검증 범위·문제 해결을 README에 보완하고 15개 대응표 추가.
- 조회 전용 재시도 버튼은 고려 제안으로 남겼으며 구현한 것으로 기재하지 않았습니다.

재평가 시 README뿐 아니라 **실행 증거 문서 링크**도 함께 제출합니다. 피드백 문서의 FAIL을 임의로 PASS로 바꾸거나 재평가 점수를 확정하지 않습니다.

[Wiki 홈](Home) · [질문 전체 모음](B1-2-Learning-Guide)
