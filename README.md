# Skypass · 마일 항로 (Mile Route)

대한항공 보너스 좌석 및 마일리지 여행 계획용 웹앱입니다.

## 상태

- v0.1 프로토타입: 좌석 달력, 복수 등급 선택, 왕복 매칭, 스캐너, 제휴 항공권, 핫픽, 기종 비교, 마일리지 계산.
- 좌석 정보는 **예시 데이터**입니다. 실제 항공사 좌석 수집 및 자동 갱신은 연결되지 않았습니다. JSON/CSV를 수동으로 가져올 수 있습니다.
- 기존 Mac의 Skypass/MCP 소스를 확보할 때까지 개발과 배포를 보류합니다.

## 실행

`mile-route-offline.html`을 브라우저에서 열거나, 다음 명령으로 정적 웹앱을 실행합니다.

```sh
python -m http.server 8769 --directory dist
```

그 후 `http://localhost:8769`로 접속합니다.

## 테스트

```sh
node --check dist/app.js
node test.cjs
node test-filter.cjs
```

## 다음 작업 (보류)

- 기존 좌석 조회 MCP 소스 검토 및 재사용
- 실제 좌석 데이터 수집·검증, 갱신 이력 및 자동화
- NAS 배포 및 동기화
