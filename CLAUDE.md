# 학습 컨텍스트 (Claude Code 자동 로드)

## 학습 주제
- 온톨로지 (Ontology) - 제조업 현장 적용이 목표
- Attention 모델 (Transformer 등)

## 현재 진도

### 온톨로지
- [x] 기초 개념 이해 (Class, Individual, Property, Axiom)
- [x] 제조업 적용 방향 설정
- [x] 보유 데이터 분석 완료 (MES/CMMS/ICS 테이블 구조 파악)
- [x] 온톨로지 클래스 설계 초안 완성
- [x] PRD 작성 완료 (동국산업 전달문서 기반)
- [ ] 다음: OWL 스키마 작성 (개념 설계) OR Python 변환 파이프라인 구현

### Attention 모델
- [ ] 아직 시작 전

## 다음 세션 시작 지점
PRD 작성 완료. 온톨로지 설계 2가지 경로 중 선택 후 진행:
- **A. 개념 설계**: OWL 스키마 파일 작성 + Protégé 시각화
- **B. 바로 구현**: Python(rdflib)으로 테이블→RDF 변환 파이프라인

PRD 보완 예정:
- 사용자 정의 및 사용 시나리오 추가 (추후)

## 프로젝트 개요
**도메인**: 철강 냉간압연 공정 (#2CRM - 2-stand Cold Rolling Mill)
**목표**: MES + CMMS + ICS 테이블 데이터 + 비정형 데이터 → 제조 온톨로지 구축

## 보유 데이터 (dk_table_layout 폴더)

### MES 테이블
| 테이블 | 설명 | 핵심 컬럼 |
|---|---|---|
| PM_COIL_MAST | 코일 마스터 | COIL_NO, LOT_NO, STL_CD(강종), THK/WDT(두께/폭), ORD_NO(주문) |
| OM_DATA_WK | 생산 공정작업실적 | COIL_NO, PRC_CD(공정), WRKSTA/END_DT(작업시간), 압연 파라미터 |
| OM_WIP_REJECT | 공정 부적합(불량) | COIL_NO, NACRSN_CD(부적합원인), NACDCS_CD(판정) |
| OM_LINEOFF_HIS | 조업 휴지실적 | PRC_CD, STA/END_DT, PAURSN(휴지원인) |
| ZM_CODE | 공통 코드 마스터 | MAJOR_ID, MINOR_ID, MINOR_NAM (코드 룩업) |

### CMMS 테이블
| 테이블 | 설명 | 핵심 컬럼 |
|---|---|---|
| FACTB92 | 기기마스터 (설비) | FACCODE, CLCODE1~10(10계층), ROUTING_CODE(공정) |
| FACTB05 | 고장등록 | FACCODE, OCCU/END_DATE, PHENOMENON(고장현상), CAUSE(원인) |
| FACTB03 | 작업실적 (유지보수) | FACCODE, WORK_S/E_DATE, MCODE_FACTB05(고장번호 연결) |
| FACTB03_3 | 작업실적-점검항목 | FACCODE, MEA_NAME(측정점), JUDGEMENT(판단기준) |

### ICS 테이블
| 테이블 | 설명 | 핵심 컬럼 |
|---|---|---|
| das_mach_2crm | #2CRM 센서 측정값 (159컬럼) | TIME, COIL_NO, 롤포스/장력/속도/온도/압력 등 |
| das_mach_data | 통합 테이블 (패스별 집계) | PRC_CD, COIL_NO, PASS_NO, 두께/속도/길이 MAX/AVG/MIN |

## 시스템 간 연결 키

```
COIL_NO ────── MES(PM_COIL_MAST, OM_DATA_WK, OM_WIP_REJECT)
                └── ICS(das_mach_2crm, das_mach_data)

FACCODE ─────── CMMS(FACTB92, FACTB05, FACTB03)
                └── MES(OM_DATA_WK.PRC_CD ↔ FACTB92.ROUTING_CODE)

PRC_CD ─────── MES ↔ ICS(das_mach_data)

CAL_YMD/TIME ── 시간 기준 전체 연결
```

## 온톨로지 클래스 설계 초안

```
Equipment (FACTB92)
  ├── 10계층 설비 계층구조 (hasSubEquipment)
  ├── hasFailure → FailureEvent (FACTB05)
  └── hasMaintenance → MaintenanceWork (FACTB03)
            └── hasInspectionItem → InspectionItem (FACTB03_3)

Coil (PM_COIL_MAST)
  ├── hasProductSpec (강종, 두께, 폭, 중량, 주문정보)
  ├── processedBy → WorkExecution (OM_DATA_WK)
  │       └── causedDowntime → DowntimeEvent (OM_LINEOFF_HIS)
  ├── hasDefect → QualityDefect (OM_WIP_REJECT)
  └── measuredBy → SensorData (das_mach_data)
            └── detailedSensor → RawSensorReading (das_mach_2crm)
```

## 이해한 개념
- 온톨로지 기본 구성요소: Class, Individual, Property, Axiom
- RDF/RDFS/OWL/SPARQL 기술 스택
- 테이블 데이터 → 온톨로지 변환 방식 (컬럼→Property, 행→Individual)
- 제조 온톨로지 표준: ISA-95/IEC 62264 (MES), SSN/SOSA (센서), ISO 13306 (유지보수)

## 아직 모르는 것 / 궁금한 것
- OWL 파일 실제 작성 방법 (Turtle 문법)
- rdflib으로 CSV→RDF 변환 구현
- SPARQL 질의 작성
- 비정형 데이터(점검일지 등) 연결 방법

## 참고자료
- Attention Is All You Need (2017) - Transformer 원논문
- ISA-95 / IEC 62264 - MES 온톨로지 표준
- SSN/SOSA (W3C) - 센서 데이터 온톨로지
- ISO 13306 - 유지보수 용어 정의

## 폴더 구조
```
Study/
├── CLAUDE.md                  ← 이 파일 (세션 컨텍스트)
├── dk_table_layout/           ← 원본 테이블 레이아웃 엑셀 파일
├── PRD/
│   ├── 260319_동국산업 전달문서.pdf  ← 원본 전달문서
│   └── PRD_온톨로지시스템.md         ← 작성된 PRD
├── ontology/
│   ├── notes/                 ← 개념 정리 노트
│   ├── papers/                ← 논문 요약
│   └── code/                  ← 실습 코드 (rdflib 등)
└── attention/
    ├── notes/
    ├── papers/
    └── code/
```

## 사용 가이드
- 세션 시작 시: "CLAUDE.md 읽고 지난 진도 이어서 도와줘"
- 세션 종료 전: "오늘 배운 내용 CLAUDE.md에 업데이트해줘"
