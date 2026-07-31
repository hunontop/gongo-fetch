# gongo-fetch

한국 정부 지원사업 공고 **수집 전용** 에이전트 스킬. 기업마당(bizinfo)·K-Startup·NIPA·KOCCA·SMTECH의 공고 목록을 수집하고, 선택한 공고의 상세·첨부(HWP/PDF)를 로컬에 저장합니다.

**판단하지 않습니다.** 적격성 평가·분류·추천 기능이 없는 것은 설계입니다 — 수집은 코드가, 판단은 사람이(또는 사람이 기준을 준 AI가) 합니다. 판단·리포트까지 필요하면 원본 [ir-search](https://github.com/djfksjd/ir-search)를 쓰세요.

## 설치 (Claude Code)

```bash
# 스킬 폴더를 프로젝트 또는 개인 스킬 경로에 복사
git clone https://github.com/<YOUR_ACCOUNT>/gongo-fetch ~/.claude/skills/gongo-fetch
pip install "curl_cffi>=0.15"   # 권장 (없으면 urllib 폴백)
```

이후 에이전트에게 "기업마당 공고 수집해줘"라고 말하면 됩니다.

## 직접 실행

```bash
python scripts/sources_crawl.py list bizinfo -o out/bizinfo.jsonl --max-pages 20
python scripts/sources_crawl.py detail <공고URL> -o out/details/ --download-dir out/attachments/
python scripts/kstartup_crawl.py list -o out/kstartup.jsonl
```

자세한 사용 계약은 [SKILL.md](SKILL.md), 소스별 실측 계약은 [references/sources.md](references/sources.md).

## 안전 계약 (원본에서 계승)

- 공개 공고 페이지만 접근, 로그인·비공개 영역 없음
- robots.txt 존중 — 불허 첨부는 다운로드하지 않고 링크만 기록
- 리다이렉트는 요청 전 https+허용 호스트 검증(최대 5홉), 첨부 50MB 상한, 요청 간 예의 지연
- 부분 실패는 exit 2로 정직하게 표면화(fail-closed)

## 출처·라이선스

[djfksjd/ir-search](https://github.com/djfksjd/ir-search) (MIT) 커밋 `9ef913a`(2026-07-30)에서 수집 스크립트(`sources_crawl.py`·`kstartup_crawl.py`·`kstartup_api.py`·`attach_download.py`·`run_manifest.py`)와 `references/sources.md`를 발췌했습니다. 원본 라이선스는 [LICENSE.upstream](LICENSE.upstream), 이 저장소도 MIT([LICENSE](LICENSE))입니다.

이 발췌본은 교육 과정("AI 기초부터 업무 자동화까지")의 실습용으로 만들어졌습니다.
