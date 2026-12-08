# FACE WALL (내 버전)

참여자가 폰으로 QR을 찍어 얼굴을 그리면 큰 화면에 바로 나타나는 참여형 드로잉 월이에요.
원작: yeon51422777-maker/face-wall (원작자 사용 허락을 받아 만든 버전)

## 파일
- `index.html` 큰 화면 (TV·전자칠판에 띄우기)
- `draw.html` 참여자 폰 그림판 (큰 화면 QR이 여기로 연결)
- `play.html` 옛날 그림판 스타일의 다른 폰 화면
- `admin.html` 선생님 관리 화면 (비밀번호: `core.js`의 PASSWORD)
- `core.js` 공통 코드 — **Firebase 설정값과 비밀번호를 여기서 바꿔요**
- `database.rules.json` Firebase 데이터베이스 규칙 (콘솔에 붙여 넣기)

## 사용법
- 주소는 하나만: 큰 화면 QR 카드의 자물쇠 → 비밀번호 → 관리 대시보드 · 그림판 · 화면 모드(크리스마스 트리 / 크리스마스 트리(밤) / 눈꽃 / 일반) · 배경음악·효과음 켜기·끄기 · 방 바꾸기
- 새 화면 모드는 index.html의 THEMES 표에 한 줄 추가
- 반마다 다른 벽: 주소 끝에 `?room=반이름` (영문·숫자)
- 큰 화면 키보드: F 전체화면 · Q QR 숨기기 · T 제목 · D 예시 얼굴 · -/= 얼굴 크기 · M 배경음악 켜기·끄기 · N 효과음 켜기·끄기 · 1~4 화면 모드
- Firebase 설정 전에는 자동으로 연습 모드(한 브라우저 안에서만 동작)예요.

## 사진 출처
- `assets/night-tree.jpg` (크리스마스 트리(밤) 모드 배경): Max Kladitin, Pexels — https://www.pexels.com/photo/a-christmas-tree-at-night-19771046/
  Pexels 라이선스(https://www.pexels.com/license/): 상업적 사용 가능, 출처 표기 의무 없음. 사진을 그대로 판매하는 것만 금지돼요.
