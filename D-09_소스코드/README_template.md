# {프로젝트명} ({팀명})

> 처음 받는 사람이 30분 안에 실행할 수 있게 작성합니다. 비밀번호·API 키는 쓰지 않습니다(.env.example에 이름만).

## 1. 저장소·버전
- 저장소: {github.com/팀/저장소}
- 최종 브랜치 / 태그: main / v1.0.0

## 2. 개발 환경
| 구분 | 버전 |
|---|---|
| Java / Spring Boot | |
| Node / React | |
| DB | |
| 실행 환경 | (Docker Compose 등) |

## 3. 디렉터리 구성
```
backend/    # API
frontend/   # 화면
infra/      # compose·nginx 등
docs/       # 산출물·캡처·리포트
```

## 4. 실행 방법
```bash
cp .env.example .env   # 값 채우기 (값은 커밋 금지)
docker compose up -d --build
# 접속: http://localhost
```

## 5. 테스트 실행
```bash
./gradlew test          # 리포트: build/reports/tests
```

## 6. 협업 규칙 · API 문서
- 브랜치: feature/* → develop → main (PR 리뷰 1인 이상 승인)
- 커밋: feat / fix / docs / refactor / test
- API 문서: {Swagger URL}

## 7. AI 기능 연계 (해당 팀만)
- 사용 API / 적용 기능 / 키 관리 방법 (미적용 시 '해당 없음')

## 8. 팀원·역할
| 이름 | 역할 |
|---|---|
