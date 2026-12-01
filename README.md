# Disaster Brawl

브라우저에서 즐기는 3인칭 3D 온라인 재난 생존 난투 게임. 방 코드 공유, 최대 8명(봇 포함), 서버 권위의 이동·충돌·공격·재난 판정. 외부 에셋이나 패키지가 필요하지 않습니다.

## 시작

Node.js 22 이상 권장. `npm install` 후 `npm start`. 브라우저에서 `http://localhost:3000` 접속. `npm test`로 게임 로직 테스트.

## GitHub / Render

ZIP을 풀고 그 안의 파일과 public 폴더를 새 GitHub 저장소의 최상위에 업로드합니다. 기존 게임 저장소에 덮어쓰지 마세요.

Render > New > Web Service > 새 저장소 연결:
- Name: disaster-brawl (중복 시 다른 이름)
- Language: Node
- Branch: main
- Region: Singapore
- Root Directory: 비움
- Build Command: npm install
- Start Command: npm start
- Instance Type: Free
- Health Check Path: /healthz
- Environment Variables: 없음

또는 render.yaml을 이용해 Blueprint로 배포할 수 있습니다. 방 코드가 같으면 같은 방에 접속합니다. 모든 방과 점수는 메모리에 저장되므로 서버 재시작 시 초기화됩니다. Render 인스턴스는 1개로 유지하세요.

## 조작
- WASD: 이동
- 마우스: 카메라 회전 (화면 클릭으로 마우스 잠금)
- Space: 점프
- Shift: 달리기
- 좌클릭: 맨손 공격
- 우클릭 또는 G: 상대 잡기 / 다시 누르면 던지기
- F: 잡은 상대 던지기
- 잡혔을 때 Space 또는 공격 반복: 잡힌 시간 단축
- ESC: 마우스 잠금 해제
- 마우스 휠: 카메라 거리 조절
- 모바일: 가상 조이스틱, 터치 카메라, 버튼

방장만 시작하거나 봇을 추가할 수 있습니다. 준비 9초, 생존 65초, 결과 10초 후 자동으로 다음 판을 시작합니다. 재난은 최대 3개까지 겹칩니다. 시간 종료 시 생존자 모두 승리합니다.

## 콘텐츠
맵 3종: 해안 연구소, 고층 공사장, 버려진 놀이공원.
재난 10종: 운석 폭우, 홍수, 지진, 토네이도, 번개, 용암, 돌풍, 지반 붕괴, 우박, 독성 안개.

## 구현 범위
WebGL이 필요합니다. 캐릭터는 절차적 저폴리 모델과 관절 모션으로 그리며, 실제 래그돌이나 완전한 강체 관절 물리 엔진은 아닙니다. 무기, 소품 잡기, 스킨 상점, 영구 데이터 저장은 이 버전에 포함되지 않았습니다. 서버 시뮬레이션 및 로컬 WebSocket 연결은 검사했습니다. 테스트 환경의 브라우저 접근 및 WebGL 제한 때문에 실제 그래픽과 Render 배포는 검증하지 못했습니다.
