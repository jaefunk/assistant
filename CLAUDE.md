# assistant

GitHub Actions 로 정기 실행되는 관심사 정보 리포트 서비스. Python 3.13, uv 로 관리.

## 명령

- 설치: `uv sync --all-groups`
- 린트/포맷: `uv run ruff check .` / `uv run ruff format .`
- 테스트: `uv run pytest`
- 실행: `uv run assistant report --stdout`
- KOPIS 장부만 동기화: `uv run assistant sync-kopis --budget-minutes 120`

## 구조

- `config/interests.yaml` : 관심사와 소스 정의
- `src/assistant/config.py` : 설정 로딩
- `src/assistant/sources/` : 수집기. `REGISTRY` 에 type 이름으로 등록. `rss`(url, 선택 keywords. 실은 글은 `data/rss_seen.json` 에 기록해 중복 제외), `kopis`(names, 공연전산망. `KOPIS_API_KEY` 필요. `data/kopis_performances.json` 장부를 증분 동기화)
- `src/assistant/collector.py` : 관심사별 수집 (소스 하나가 실패해도 계속 진행)
- `src/assistant/report.py` : Markdown 렌더링 및 `reports/` 저장
- `src/assistant/mailer.py` : SMTP 메일 발송. `SMTP_USER`/`SMTP_PASSWORD`/`MAIL_TO` 환경변수 필요
- `src/assistant/notifier.py` : ntfy 휴대폰 푸시. `NTFY_TOPIC` 있고 새 소식이 있을 때만 발송. 실패는 경고만
- `.github/workflows/report.yml` : 매일 07:30 KST(22:30 UTC) 리포트 생성 → 커밋 → `--email` 발송 → `--push` 알림. 실제 단계는 `_report-job.yml`(재사용 워크플로). KOPIS 접속이 안 되는 러너면 메일 전에 실패시키고 다른 러너에서 2회까지 재시도, 그래도 안 되면 KOPIS 없이 발송. GitHub 예약이 몇 시간씩 밀리거나 빠져서 예비 예약(00:30, 02:30 UTC)을 두고, 최근 20시간 안에 `report:` 커밋이 있으면 건너뜀
- `.github/workflows/kopis-sync.yml` : 매일 01:30 KST 메일 없이 KOPIS 장부만 동기화. 실제 단계는 `_kopis-sync-job.yml`, 같은 방식으로 3회까지 러너를 바꿔 시도. 예비 예약(18:30 UTC)과 20시간 중복 방지 동일
- `Item.standing` 은 새 소식이 아닌 '현재 상태' 항목(예정 공연 전체). 리포트에 날짜순 D-day 로 표시
- 외부 LLM(Claude API 등) 은 쓰지 않는다. 수집은 KOPIS·RSS 같은 정형 소스만

## 규칙

- 네트워크를 타는 테스트는 쓰지 않는다. 파서 단위로 테스트하거나 `httpx.MockTransport` 를 쓴다 (`tests/test_rss.py`, `tests/test_kopis.py` 참고).
- 새 의존성은 `uv add` 로 추가하고 `uv.lock` 을 함께 커밋한다.
- 커밋 전 `ruff check`, `ruff format --check`, `pytest` 가 통과해야 한다 (CI 와 동일).
