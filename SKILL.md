---
name: gongo-fetch
description: 한국 정부 지원사업 공고 수집 전용 스킬 — 기업마당(bizinfo)·K-Startup·NIPA·KOCCA·SMTECH의 공고 목록을 크롤/API로 수집하고, 선택한 공고의 상세·첨부파일을 로컬에 저장한다. 적격성 판단·분류·추천은 하지 않는다(설계). 트리거 — "공고 수집", "지원사업 목록 가져와", "기업마당 긁어줘", "공고 상세/첨부 받아줘".
---

# gongo-fetch — 공고 수집 전용 스킬

**이 스킬은 검색하고 가져오는 것까지만 한다. 판단하지 않는다.**

- 하는 일: ① 공고 **목록 수집**(JSONL) ② 사용자가 고른 공고의 **상세 텍스트 + 첨부파일 다운로드**
- 하지 않는 일(설계 의도): 적격성 판단, A/B/C 분류, 추천, 보고서 작성. 사용자가 분류·판단을 요청하면 그것은 이 스킬 밖의 일반 작업이며, **판단 기준(회사 프로필 등)은 반드시 사용자에게서 받아라** — 스킬이 기준을 만들지 않는다.

> 원본: [djfksjd/ir-search](https://github.com/djfksjd/ir-search) (MIT)에서 수집부만 발췌. 조사 범위 계획·증분 비교·적격성 리포트 등 판단 계열 기능은 원본을 쓸 것.

## 준비

- Python 3.9+ 필요. `curl_cffi` 권장(차단 회피): `pip install "curl_cffi>=0.15"` — 없으면 urllib 폴백으로 동작하며, 차단 시 스크립트가 설치 힌트를 출력한다.
- 공개 공고 페이지만 접근한다. 로그인·비공개 영역 접근 금지, robots.txt 존중(불허 첨부는 링크만 기록), 요청 간 예의 지연 내장.

## 사용 절차

### 1. 목록 수집

```bash
# 기업마당 (기본 권장 — 부처·지자체 통합 포털)
python scripts/sources_crawl.py list bizinfo -o out/bizinfo.jsonl --max-pages 20

# 4개 소스 일괄 (bizinfo·nipa·kocca·smtech)
python scripts/sources_crawl.py list all -o out/sources.jsonl

# K-Startup — API 키(data.go.kr) 있으면 API 우선, 없으면 자동 크롤 폴백
python scripts/kstartup_crawl.py list -o out/kstartup.jsonl
```

- 출력 스키마(JSONL 공통): `{"source","id","title","field","org","apply_start","apply_end","reg_date","url"}`
- 수집 후 사용자에게는 **수집 통계만** 보고한다: 소스별 건수, 기간 범위, 출력 파일 경로. 내용 요약·선별·추천을 덧붙이지 마라.
- **exit code 2 = 부분 실패(fail-closed)**: 파일은 쓰였지만 커버리지가 불완전하다. 성공으로 취급하지 말고 "어느 소스가 얼마나 빠졌는지"를 `run_manifest.json` 기준으로 그대로 보고하라.
- 첫 페이지 0건 = 사이트 개편 가능성 신호다. 조용히 넘기지 말 것.

### 2. 상세 + 첨부 다운로드 (사용자가 공고를 고른 뒤)

```bash
# 기업마당 등 4소스: URL로
python scripts/sources_crawl.py detail <공고URL> -o out/details/ --download-dir out/attachments/

# K-Startup: 공고번호(pbancSn)로
python scripts/kstartup_crawl.py detail <pbancSn> -o out/details/ --download-dir out/attachments/
```

- 첨부는 공고별 하위 폴더에 저장되고 파일마다 sha256이 기록된다. 50MB 상한, 리다이렉트는 요청 전 검증(최대 5홉).
- robots 불허 경로는 다운로드하지 않고 링크만 남는다(`skipped_robots`) — **우회하지 마라.** 사용자에게 "이 첨부는 브라우저로 직접 받아야 한다"고 안내한다.
- 401/403(ManualEscalation)이 나면 재시도·우회하지 말고 수동 확인으로 전환하라고 안내한다.

### 3. 끝

수집 결과(JSONL·상세·첨부 경로)를 알려주고 멈춘다. 다음 단계(분류·적합성 판단·브리프 작성)는 사용자의 지시와 사용자의 기준으로 진행되는 별개 작업이다.

## 참고

- 소스별 수집 계약·첨부 다운로드 가능 여부 실측: [references/sources.md](references/sources.md)
- 사이트 개편으로 파서가 깨지면(0건·exit 2 지속) 원본 저장소의 최신 파서를 확인하라.
