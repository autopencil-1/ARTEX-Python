# ARTEX-Python

ARTEX(Go)를 Python으로 옮기는 저장소입니다. 라이선스는 AGPL-3.0입니다([NOTICE](NOTICE)).

목표를 나누고, planner가 intent를 만들고, worker가 실행합니다. 증적 저장, identity, verify, report 단계는 아직 없습니다.

## 준비

```bash
docker compose up -d --wait   # 개발·시험용 PostgreSQL 16, 127.0.0.1:55433
uv sync
```

## 실행

planner와 worker는 셸 명령을 **이 컴퓨터에서 바로** 실행합니다. 버려도 되는 컨테이너나 VM 안에서 돌리세요.

```bash
export ARTEX_PG_DSN=postgresql://artex:artex@127.0.0.1:55433/scan
uv run artex model https://모델-주소/v1 모델-이름        # API 키를 물어보고 DB에 암호화 없이 저장합니다
uv run artex task "점검 대상 http://127.0.0.1:8080/" "관리자 권한 획득" 60   # 60분 제한, 생략하면 제한 없음
uv run artex run 1                                      # 중간에 꺼도 다시 실행하면 이어서 합니다
uv run artex intent 1 "로그인 화면의 SQL 인젝션 여부를 확인한다"   # 손으로 intent 넣기. 끝난 작업에는 넣을 수 없습니다
uv run artex show 1                                     # 목표, intent, 사실, 취약점
```

작업 파일과 대화 기록은 `ARTEX_DATA`(기본값: 지금 폴더의 `data`)에 남습니다. DB를 바꾸거나 새로 만들면 `ARTEX_DATA`도 새 폴더로
바꾸세요. 파일 이름에 쓰는 번호가 DB마다 1부터 시작합니다.

## 시험

```bash
uv run pytest -n 4                       # 전체. Go와 비교하는 시험은 Go와 ../artex-global이 있을 때만 돕니다
uv run python -m golden.run assets       # 저장 함수와 도구를 Go와 비교
uv run python -m golden.worker_run tools # Go 프로그램과 Python 엔진을 같은 모의 모델로 돌려 비교
```

## 문서

- [docs/baseline.md](docs/baseline.md): 스캔 결과를 견줄 Go판의 기록
- [docs/decisions.md](docs/decisions.md): 정한 것, 옮기지 않은 것, Go와 다르게 한 것
- [docs/porting.md](docs/porting.md): 옮기는 규칙과 비교하는 방법
