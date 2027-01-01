# 속초·고성 여행 동선 지도 (2027-01-22~24, 성인 4명)

GitHub Pages 정적 사이트(`docs/`, 빌드 없음). 사용자와는 한국어로 간결하게 대화한다.

## 구조
- `docs/data/trip.json`: 일정 원본. 일정 변경은 여기만 고친다.
- `docs/data/routes.json`: `build_routes.py`가 생성. 손으로 고치지 않는다.
- `docs/js/app.js`, `docs/css/`: 화면. 색상은 `latte.css`에서만 정의.

## trip.json
`days[]` = `day`, `date`, `start`, `items[]`. 각 항목 시작 = 이전 항목 끝.
- `stop`: `id`(전체에서 유일), `name`, `address`, `lat`, `lng`, `duration`(분), 선택 `desc`, `note`, `cost`(4인 합계), `durationNote`, `kakaoId`
- 숙소는 `"hotel": true`인 stop (번호 대신 H)
- `move`: `mode` = `car`|`walk`, `minutes` (`null`: 앞뒤 일정에 포함)
- `note`: 위치 없는 시간 행

## 명령
```zsh
uv sync
uv run python scripts/kakao_search.py "장소 이름"
uv run python scripts/build_routes.py
uv run python scripts/stamp_assets.py        # CSS/JS 수정 시 커밋 전 필수
uv run python -m http.server 8000 -d docs
```

## 규칙
- **출발지(귀가지)는 비공개.** 이름, 주소, 좌표, 지역명을 레포 어디에도 넣지 않는다. 숙소는 공개.
- REST API 키를 코드, 커밋, 채팅에 넣지 않는다. 키는 환경의 Network secret(또는 git 제외 `private/rest_key`). `index.html`의 JavaScript 키는 공개용이라 그대로 둔다.
- `build_routes.py --apply`는 시각이 밀리므로 사용자 확인 없이 쓰지 않는다.
- 시간은 10분 단위 올림. 운영시간·요금은 웹에서 확인한 것만 쓰고, 아니면 "확인 필요".
- 식당·관광지는 주차 여부를 확인한다. 저녁 후 21시까지 숙소 도착.
- 고정 조건: 22일 사우나, 23일 브런치 더 엠브로시아 오픈런, 24일 영금정 일출.
- 취향: 강원도 음식, 원격줄서기 또는 짧은 대기, 통상적 가격, 보통 강도. 물회·통일전망대는 뺐음.
- 차량: 전륜 하이브리드, 겨울용 타이어 아님. 눈 예상.

## 첫 작업 (끝나면 이 절 삭제)
1. `coordEstimated: true`인 장소를 `kakao_search.py`로 찾아 좌표, 주소, `kakaoId`를 채우고 플래그를 지운다.
2. `build_routes.py` 실행. 계획보다 긴 구간을 사용자에게 보고한다.
3. 차량 경로가 겨울 통제 구간(미시령옛길 상부)을 지나지 않는지 확인한다.
