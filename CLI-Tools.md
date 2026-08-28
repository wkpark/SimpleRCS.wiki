# CLI 도구

`tools/` 아래에 있는 명령줄 스크립트들이다. 전부 저장소 루트에서
`uv run tools/<이름>.py`로 실행한다. 라이브러리를 직접 코드로 쓰지
않고 터미널에서 빠르게 시험해보고 싶을 때 쓰면 된다.

## `srcs_commit.py` — 파일 커밋

```bash
uv run tools/srcs_commit.py my_doc.txt -m "initial commit"
```

- `content_file` (필수) — 커밋할 원본 파일
- `rcs_file` (선택) — `.srcs` 파일 경로. 생략하면 `.srcs/<파일명>.srcs`로
  자동 배치
- `-m/--message` (필수) — 커밋 로그 메시지
- `-a/--author` — 기본값은 `$USER`
- `--no-sign` — GPG 서명 끄기
- `--binary` — 텍스트로 디코딩 가능해도 강제로 바이너리 커밋
- `--encoding` — 바이너리 페이로드 인코딩. `base64`(기본) / `raw` / `base85`.
  `raw`는 RCS식으로 바이트를 그대로 두고 블록 이스케이프에 맡긴다
  (base64의 33% 대비 ~0.4% 오버헤드, 디코딩도 빠름). `base85`는 git의
  알파벳을 쓴다. **`base64` 스트림만 이전 릴리스와 바이트 동일하다** —
  `raw`/`base85` 블록은 simple-rcs 0.2.0이 읽지 못한다
- `--srcs-dir` — 자동 배치 시 사용할 디렉토리 (기본 `.srcs`)

파일을 먼저 바이트로 읽은 뒤, 첫 8KB 안에 NUL 바이트가 없고 UTF-8로
디코딩되면 텍스트로 커밋한다 (git이 텍스트/바이너리를 구분하는 방식과
같음). 그 판단은 라이브러리가 아니라 이 스크립트가 한다 —
`SimpleRCS.commit()` 자체는 `bytes`를 넘기면 무조건 바이너리 경로로
간다.

## `srcs_log.py` — 히스토리 조회

```bash
uv run tools/srcs_log.py my_doc.txt.srcs
uv run tools/srcs_log.py my_doc.txt.srcs -n 5 --reverse --show-signature
```

- `-n/--limit` — 최근 N개만
- `-r/--reverse` — 오래된 것부터
- `--show-signature` — GPG 서명 검증까지 같이

## `srcs_diff.py` — 버전 간 diff

```bash
uv run tools/srcs_diff.py my_doc.txt -r 1.1:1.3
uv run tools/srcs_diff.py my_doc.txt --engine ses
```

- `content_file` (필수) — **추적 대상 원본 파일**이지 `.srcs` 파일이 아니다.
  `<이름>.srcs`를 현재 디렉토리에서 찾고, 없으면 `.srcs/<이름>.srcs`를 쓴다.
  `.srcs` 경로를 직접 주려면 두 번째 위치 인자로 넘긴다
  (`srcs_log`/`srcs_verify`/`srcs_sign_head`는 반대로 `.srcs` 경로를 받고,
  `srcs_blame`은 둘 다 받는다 — 통일돼 있지 않다)
- `-r/--revision` — `'1.1'`(HEAD와 비교) 또는 `'1.1:1.2'`(두 버전 간)
- `--engine` — `difflib`(기본) / `pydifflib` / `myers` / `ses` / `dmp`.
  `ses`/`dmp`는 Cython 확장을 빌드해뒀을 때만 동작
- `--binary` — 바이너리 버전 쌍에 대해 `Binary files ... differ` 대신
  **`git apply`가 읽을 수 있는 패치**를 출력한다 (`simple_rcs/gitpatch.py`).
  `literal` 블록이라 변경분이 아니라 대상 파일 전체를 싣는다 — 우리 내부
  BSDIFF 델타는 git의 pack-delta와 호환되지 않기 때문이다

```bash
uv run tools/srcs_diff.py logo.png -r 1.0:1.1 --binary > p.diff
git apply p.diff      # git apply -R p.diff 로 되돌린다
```

엔진별 비교가 필요할 때, 즉 [[Diff Engines]]에서 설명한 여러 diff
알고리즘을 실제로 눈으로 비교해보고 싶을 때 쓰는 도구다.

## `srcs_blame.py` — 라인별 저자 추적

```bash
uv run tools/srcs_blame.py my_doc.txt
uv run tools/srcs_blame.py my_doc.txt --depth 10
```

- `content_file` — 원본 파일 (또는 `.srcs` 파일 자체를 직접 지정 가능)
- `rcs_file` (선택) — 명시적 `.srcs` 경로
- `--srcs-dir` — 자동 탐색 디렉토리 (기본 `.srcs`)
- `--depth` — 이 개수만큼만 뒤로 거슬러 올라가고, 그 이전 라인은
  가장 오래된 도달 버전에 귀속시킴

HEAD가 바이너리면 blame을 지원하지 않는다(라인이라는 개념이 없으니까).

## `srcs_verify.py` — 무결성 검증

```bash
uv run tools/srcs_verify.py my_doc.txt.srcs
```

해시체인 전체와 GPG 서명을 검증한다. 실패하면 exit code 1과 함께
`❌ VERIFICATION FAILED`를 출력한다.

## `srcs_sign_head.py` — HEAD 서명

```bash
uv run tools/srcs_sign_head.py my_doc.txt.srcs -s <GPG_KEY_ID>
```

- `-s/--signer` — 서명자 GPG 키 ID. 여러 번 지정하면 다중 서명
- 지정하지 않으면 `SRCS_SIGNING_KEY` 환경변수를 본다
- v1 파일에는 쓸 수 없다 (서명은 v2 전용 기능)

## `bench_diff.py` — diff 엔진 벤치마크

```bash
uv run tools/bench_diff.py
uv run tools/bench_diff.py --size 500 --diff-ratio 0.1 --runs 5
```

- `--size` (KB) — 합성 테스트 데이터 크기
- `--diff-ratio` — 두 입력 사이 변경 비율
- `--file-a`/`--file-b` — 합성 데이터 대신 실제 파일로 비교
- `--runs` — 반복 횟수 (평균/최솟값 계산용)
- `--skip` — 특정 엔진 제외

시간과 peak 메모리(`tracemalloc`)를 함께 보여준다. 순수 파이썬 Myers,
Cython SES/DMP, `StreamSequenceMatcher`, `StreamTextSequenceMatcher`,
표준 `difflib`까지 전부 한 번에 비교된다.

## `compare_memory_usage.py`

메모리 사용량만 따로 비교하는 보조 유틸리티. `bench_diff.py`가 이미
메모리까지 측정하기 때문에 지금은 거의 쓸 일이 없다.
