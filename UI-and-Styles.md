# UI와 스타일

## 최근 적용 사항

- 배경은 옅은 회색·초록 계열, 주요 동작은 짙은 초록으로 구분했습니다.
- 카드·버튼·입력·폼 패널의 모서리는 border-radius: 0으로 통일했습니다.
- 영문 로고와 홈 안내 문구의 넓은 자간을 줄였습니다.
- 전체 폰트는 Noto Sans KR, 기본 두께는 400입니다. 제목과 버튼은 각 요소의 굵기를 사용합니다.
- 버튼과 input은 font: inherit로 앱 폰트를 따릅니다.
- 모바일 폭에서는 내비게이션 줄바꿈, 카드 글자 크기와 페이지 여백을 조정합니다.

## 파일별 역할

| 파일 | 역할 |
| --- | --- |
| [index.html](https://github.com/yhana972/B1-2/blob/f5fedd2/running-log/index.html) | lang=ko, Google Fonts 연결·preconnect |
| [src/index.css](https://github.com/yhana972/B1-2/blob/f5fedd2/running-log/src/index.css) | 폰트, 색상 변수, 기본 요소, 버튼, 포커스 표시 |
| [src/App.css](https://github.com/yhana972/B1-2/blob/f5fedd2/running-log/src/App.css) | 내비게이션·홈·카드·폼·BPM·상태 UI·모바일 배치 |

Google Fonts에서 가변 굵기 100~900을 불러오고 font-optical-sizing: auto, font-style: normal을 설정했습니다. 폰트를 불러오지 못하면 sans-serif 대체 폰트를 사용합니다.

## 상태 UI와 접근성

- Loading: role=status로 진행 안내, 차분한 글자색.
- ErrorState: role=alert로 실패 안내, 붉은 글자와 옅은 배경.
- EmptyState: 일반 p로 결과 없음 안내.
- 키보드 focus-visible 테두리와 disabled 버튼 스타일을 제공합니다.
- prefers-reduced-motion에서는 CSS 전환 효과를 제거합니다.

필드 오류의 aria-describedby 연결과 전용 재시도 버튼은 아직 구현하지 않았습니다. 디자인 적용과 모든 접근성 요건 검증을 동일하게 취급하지 않습니다.

## 변경 이력

| 커밋 | 변경 |
| --- | --- |
| c826778 | 기본 레이아웃·카드·폼 스타일 |
| a9b128f | README 상태 UI 스타일 설명 갱신 |
| f0ff5ba | 각진 모서리·영문 자간 축소 |
| f5fedd2 | Noto Sans KR 적용 |

기존 [CRUD 실행 캡처](Deployment-and-Evidence)는 CSS 변경 전 화면입니다. 기능 검증 자료는 보존하고, 현재 디자인 설명은 이 페이지에서 구분합니다.

[Wiki 홈](Home)
