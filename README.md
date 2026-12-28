<p align="center">
  <img src="assets/repo-logo.svg" alt="alert-deprecated-20261010 logo" width="100%">
</p>

# alert-deprecated-20261010

ALERT (deprecated 2026-10-10) — ACL 익명 투고 원고 소스: Supersession-Aware Retrieval for Product–Litigation Risk Entailment

> **상태: Deprecated (2026-10-10).** 보관용 저장소입니다. 새 작업은 이 저장소에서 진행하지 않습니다.

## 개요

**ALERT**는 제품–소송 리스크 함의(Product–Litigation Risk Entailment) 판단을 위한 *Supersession-Aware Retrieval* 연구의 투고 원고 소스입니다. 2026-10-10에 deprecated 처리된 버전으로, ACL Rolling Review용 익명 심사 원고(`acl_submission/`)와 리뷰 통계용 실험 출력 CSV를 담고 있습니다.

- **주요 언어**: TeX
- **주제**: `acl-submission`, `deprecated`, `legal-nlp`, `research-paper`, `retrieval-augmented-generation`

## 디렉터리 구조

```
acl_submission/
  main.tex                    원고 메인 파일 (001_title.tex … 088_appendix.tex를 \input)
  0*.tex                      섹션별 원고 (제목, 초록, 서론, 배경, 설계·구현, 사례 연구, 평가, 관련 연구, 논의, 결론, 한계, 윤리, 부록)
  acl.sty, acl_natbib.bst     ACL 스타일 파일
  reference-data.bib          참고문헌
  fig_tpg.png                 그림
  main.pdf                    빌드된 익명 심사본
  gen_pdf.sh                  PDF 빌드 스크립트 (review | preprint | final)
  README.md                   빌드 명령 안내
  CHANGELOG_ACL_UPDATE.md     2026-10-06 ACL 업데이트 변경 내역
  experiment_outputs/         리뷰 통계 입력 CSV와 통계 결과(stats_out/review_stats.{md,tex})
assets/repo-logo.svg          저장소 로고
```

`experiment_outputs/README.md`에 따르면 이 CSV들은 서버 장애로 잃어버린 원래 실험 로그를 대신하는 **재생성(reconstruction) 데이터**이며, 원래 실행과 비트 단위로 같지 않습니다. 자세한 내용은 해당 README와 `CHANGELOG_ACL_UPDATE.md`를 참고하십시오.

## 요구 사항

- TeX Live (`pdflatex`, `bibtex`) 또는 Overleaf
- LaTeX 패키지: `algorithm`/`algorithmic` 등 ACL 의존성
  (Debian/Ubuntu 예: `texlive-science`, `texlive-latex-extra`)

## 빌드

```bash
cd acl_submission
bash gen_pdf.sh             # 익명 심사본 -> main.pdf (review 모드, 기본값)
bash gen_pdf.sh preprint    # -> main-preprint.pdf (camera_ready.tex 필요)
bash gen_pdf.sh final       # -> main-final.pdf    (camera_ready.tex 필요)
```

스크립트 없이 빌드하는 방법은 `acl_submission/README.md`에 있습니다. Overleaf에서는 `main.tex`를 메인 문서로 지정하면 review 모드로 빌드됩니다.

`preprint`/`final` 모드가 읽는 `camera_ready.tex`(그리고 스크립트 메시지가 언급하는 `camera_ready.tex.example`)는 이 저장소에 포함되어 있지 않으므로 직접 만들어야 합니다.

## 통계 재현

`experiment_outputs/README.md`의 통계 재현 명령은 `analysis/compute_review_stats.py`를 사용하지만, 이 스크립트는 이 저장소에 포함되어 있지 않습니다 (이전 버전 저장소인 `alert-deprecated-20261006`의 `analysis/`에 있음).

## 테스트

이 저장소에는 자동화된 테스트가 없습니다. `bash gen_pdf.sh`로 원고가 오류 없이 빌드되는지 확인하는 것이 유일한 검증 방법입니다.

## 설정

- `.env`는 `.gitignore`에 포함되어 있으며 커밋하지 않습니다.
- 빌드 모드(`\aclmode`)는 `gen_pdf.sh`가 설정합니다. `main.tex`를 직접 수정할 필요는 없습니다.

## 라이선스

LICENSE 파일이 없습니다.
