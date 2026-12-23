# AI DATA ETL PIPELINE | DAY 04
## 데이터셋 인수인계서
> **Dataset Handover · 수강생용 기본 양식**

| 구분 | 내용 |
| :--- | :--- |
| **프로젝트** | AI Data ETL Pipeline |
| **작성자 / 일자** | Cristiano Ronaldo Dos Santos Aveiro / 2026-12-23 |
| **문서 버전** | `v1.0` |
| **작성 시점** | 8교시 · 최종 검증 후 |
| **목적** | 입력 위치·구조·버전·활용 범위·남은 조치 전달 |

---

### Ⅰ. 업무 기준 및 결과

| 항목 | 작성 내용 |
| :--- | :--- |
| **정형 전달** | • **Iris (`etl_cwb70ci7`)**: `iris_candidate.csv` 150행(6 수치 Feature + target), `split_groups.csv` 150행<br>• **Dry Bean (`etl_oj18ongk`)**: `mapped_records.jsonl` 13,611행(원본 보존), `day28/dry_bean.csv` 13,543행 × 17열(target 포함, SHA-256: `af60566fc5a311f15a3367484232f60efae463cff688e25faf7f3a99a3b14f89`), `duplicate_pairs.csv` 68쌍 |
| **문서 전달** | • `document_records` 59건, `document_chunks` 427건, `pdf_table_rows` 41건, `excel_records` 150건<br>• E5 모델(`intfloat/multilingual-e5-small`, `model_key`: `3fc200aa...`) 기반 384차원 정규화 벡터 427건 pgvector 적재 및 검색 검증 완료 |
| **이미지 전달** | • `image_assets` 1건 원본 PNG 및 SHA-256 해시 보존 (`dataset_manifest.json` 대조 완료) |
| **저장 위치** | • **DB**: PostgreSQL `day04_etl` (`day04_lab` 스키마)<br>• **로컬 전달 묶음**: `08_etl_pipeline/outputs/etl_cwb70ci7/export_review/` (Iris), `08_etl_pipeline/outputs/etl_oj18ongk/export_review/` 및 `export_review/day28/` (Dry Bean) |
| **주의사항** | • Dry Bean 동일 측정값·동일 품종(HOROZ) 68쌍은 `duplicate_pairs.csv`로 분리 보관 (정책: `same 16 features and same Class, keep lowest sample_id`)<br>• 분할 누출 방지를 위해 동일 측정값 그룹은 함께 분할하고 전처리는 Train 데이터에만 `fit` 적용 |
| **인수인계 판정** | • `quality_status`: `review_required`, `training_approved`: `false` (`verified_review_only`)<br>• 기술적 무결성(`ETL-001`~`ETL-008`, `BEAN-001`) 전 항목 `pass` 완료, 최종 학습 투입 전 도메인 검토 승인 필요 |

---

### Ⅱ. 변경·검토 및 후속 조치

| 실행 ID, 관련 파일/SQL/그래프, 미검증 사항, 담당자 및 후속 조치 기록 |
| :--- |
| • **통합 실행 ID**: Iris `etl_cwb70ci7`, Dry Bean `etl_oj18ongk` (DB `run_id`: `2f80d783bd964ef0b6856b09cfa72312`)<br>• **생성 증빙**: `etl_report.json`, `quality_report.json`, `validation_results.csv`, `transaction_test.json`, `export_review/dataset_manifest.json`, `export_review/day28/day28_manifest.json`<br>• **후속 조치**: 12/28 학습 단계 인계 전 `review_required` 항목 최종 승인 검토 진행 |
