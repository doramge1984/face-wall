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
- 반마다 다른 벽: 주소 끝에 `?room=반이름` (영문·숫자)
- 큰 화면 키보드: F 전체화면 · Q QR 숨기기 · T 제목 · D 예시 얼굴 · -/= 얼굴 크기 · M 소리
- Firebase 설정 전에는 자동으로 연습 모드(한 브라우저 안에서만 동작)예요.
