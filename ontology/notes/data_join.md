# 테이블 연결 키 정리

> 도메인: 철강 냉간압연 공정 (#2CRM)
> 시스템: MES / CMMS / ICS

---

## 연결 키 전체 맵

### 1. COIL_NO — 가장 중요한 핵심 키

MES와 ICS를 관통하는 **최상위 연결 키**입니다.

```
PM_COIL_MAST.COIL_NO
    ↕
OM_DATA_WK.COIL_NO
    ↕
OM_WIP_REJECT.COIL_NO
    ↕
das_mach_2crm.COIL_NO
    ↕
das_mach_data.COIL_NO
```

---

### 2. PRC_CD — 공정코드 (MES / ICS 내부 키)

**MES ↔ ICS** 내부를 연결하는 키입니다.

```
OM_DATA_WK.PRC_CD
      ↕
OM_WIP_REJECT.PRC_CD
      ↕
OM_LINEOFF_HIS.PRC_CD
      ↕
das_mach_data.PRC_CD
```

> ⚠️ **CMMS 연결 불가 확인**: `PRC_CD`와 `FACTB92.ROUTING_CODE`는 실제 값의 형식이 달라 직접 연결이 불가합니다. MES ↔ CMMS 연결은 아래 섹션 참고.

---

### 3. MES ↔ CMMS 연결 — 미확인 / 대안 경로

`PRC_CD ≠ ROUTING_CODE` 확인으로 인해 직접 연결 키가 없는 상태입니다. 아래 대안 경로를 검토 중입니다.

| 경로 | 설명 | 가능성 | 상태 |
|---|---|---|---|
| 롤 번호 경유 | `OM_DATA_WK.TOPBUR_NO` 등 ↔ `FACTB92.FACCODE` | **높음** | 실제 값 샘플 비교 필요 |
| 시간 범위 overlap | `OM_DATA_WK.WRKSTA_DT~WRKEND_DT` ↔ `FACTB05.OCCU_DATE~END_DATE` | 중간 | 관계 모호, 보조 수단 |
| 별도 매핑 테이블 존재 | 시스템 간 코드 변환 테이블이 있을 가능성 | 확인 필요 | 미팅에서 질문 필요 |

```
OM_DATA_WK.TOPBUR_NO  →?→  FACTB92.FACCODE (Backup Roll)
OM_DATA_WK.TOPIMR_NO  →?→  FACTB92.FACCODE (Intermediate Roll)
OM_DATA_WK.TOPWR_NO   →?→  FACTB92.FACCODE (Work Roll)
```

---

### 4. FACCODE — CMMS 내부 설비 연결 키

CMMS 4개 테이블을 이어주는 키입니다.

```
FACTB92.FACCODE (설비 마스터)
    ↕
FACTB05.FACCODE (고장 등록)
    ↕
FACTB03.FACCODE (작업 실적)
    ↕
FACTB03_3.FACCODE (점검 항목)
```

추가 참조 키 (CMMS 내부):


| 컬럼 | 위치 | 참조 대상 | 의미 |
|---|---|---|---|
| `MCODE_FACTB05` | FACTB03 | FACTB05 | 이 작업이 어떤 고장에서 파생됐는지 |
| `MCODE_FACTB03` | FACTB03_3 | FACTB03 | 이 점검항목이 어느 작업에 속하는지 |

---

### 5. 코일 계보 키 — 원소재 추적

한 코일이 여러 단계를 거치며 바뀌는 번호들입니다.

| 키 | 설명 | 있는 테이블 |
|---|---|---|
| `HOTCOI_NO` | 원소재(열연) 코일 번호 | PM_COIL_MAST, OM_DATA_WK, OM_WIP_REJECT |
| `MOCOIL_NO` | 분할 전 모(母)코일 번호 | PM_COIL_MAST, OM_DATA_WK, OM_WIP_REJECT |
| `BASCOI_NO` | BASIC 코일 번호 | PM_COIL_MAST, OM_DATA_WK |
| `LOT_NO` | LOT 번호 | PM_COIL_MAST, OM_DATA_WK, OM_WIP_REJECT |

```
HOTCOI_NO (열연 원소재)
    └→ MOCOIL_NO (모코일, 분할 전)
          └→ COIL_NO (현재 코일)
```

---

### 6. RSTPNT_ODN — 공정 차수 (복합키 구성 요소)

같은 `COIL_NO`라도 여러 번 같은 공정을 거칠 수 있어서, **차수(ODN)**가 복합키의 일부가 됩니다.

```
PM_COIL_MAST.(COIL_NO + RSTPNT_ODN)
    ↕
OM_DATA_WK.(COIL_NO + RSTPNT_ODN)
    ↕
OM_WIP_REJECT.(COIL_NO + RSTPNT_ODN)
```

---

### 7. 시간 기반 연결 — 날짜/시간

직접 FK는 없지만 **시간 범위로 연결**해야 하는 경우입니다.

| 키 | 연결 가능 테이블 | 용도 |
|---|---|---|
| `CAL_YMD` (계상일) | OM_DATA_WK, OM_LINEOFF_HIS, das_mach_data | 일별 집계 연결 |
| `WRKSTA_DT` ~ `WRKEND_DT` | OM_DATA_WK ↔ OM_LINEOFF_HIS.STA_DT~END_DT | 작업 중 발생한 휴지 파악 |
| `WRKSTA_DT` ~ `WRKEND_DT` | OM_DATA_WK ↔ FACTB05.OCCU_DATE~END_DATE | 작업 중 발생한 고장 파악 |
| `TIME` | das_mach_2crm ↔ OM_DATA_WK 시간 범위 | 센서값과 작업 실적 매칭 |

---

### 8. 코드 조회 키 — ZM_CODE 연결

`ZM_CODE`는 코드 룩업 테이블이므로 **모든 테이블의 코드 컬럼**과 연결됩니다.

```
ZM_CODE.(MAJOR_ID + MINOR_ID)
    ↕
PM_COIL_MAST : STL_CD, PRDKND_CD, GRD_CD, IND_CD ...
OM_DATA_WK   : STL_CD, WRK_CD, PRDKND_CD ...
OM_WIP_REJECT: NACRSN_CD1~3, NACDCS_CD ...
FACTB92      : FAC_STATUS, USE_SECTION ...
```

---

## 전체 요약 다이어그램

```
                    ZM_CODE (코드 룩업)
                        ↑ (코드값 전부)
                        |
PM_COIL_MAST ──COIL_NO──→ OM_DATA_WK ──PRC_CD──→ das_mach_data
      |               ↑  LOT_NO      |                |
   HOTCOI_NO    MOCOIL_NO  RSTPNT_ODN |             PASS_NO
      |                        |      |
      ↓                        ↓      ↓
das_mach_2crm ←─COIL_NO─→ OM_WIP_REJECT
                               |
                        OM_LINEOFF_HIS (PRC_CD, CAL_YMD)

[MES ↔ CMMS 연결: 미확인 — 대안 경로 검토 중]

OM_DATA_WK.TOPBUR_NO  →?→  FACTB92.FACCODE ──→ FACTB05
OM_DATA_WK.TOPWR_NO   →?→       |               ↓
OM_DATA_WK.TOPIMR_NO  →?→       |            FACTB03
                                 |               ↓
                            (ROUTING_CODE    FACTB03_3
                          ≠ MES.PRC_CD)
```

---

## 온톨로지 설계 시 주의점

| 상황 | 해결 방법 |
|---|---|
| `PRC_CD` vs `ROUTING_CODE` 값 형식 불일치 — 직접 연결 불가 확인 | 롤 번호 경유 또는 별도 매핑 테이블 확인 필요 |
| 시간 범위 조인 (직접 FK 없음) | `ssn:observedProperty` + 시간 구간 속성으로 표현 |
| 코일 계보 (`HOTCOI_NO → MOCOIL_NO → COIL_NO`) | `prov:wasDerivedFrom` 관계로 표현 가능 |
| ZM_CODE 코드값 | 개별 코드를 `skos:Concept`으로 모델링 |

---

## 온톨로지 구축 시작점

**`COIL_NO` + `PRC_CD` 조합**으로 MES-ICS 트리플을 먼저 구성하고, MES-CMMS 연결 경로는 미팅 후 확정합니다.

```sparql
# MES + ICS 연결 (확정)
SELECT ?coil ?work ?sensorData WHERE {
    ?coil       :hasWorkExecution  ?work .
    ?work       :processCode       ?process .
    ?sensorData :coilNo            ?coil .
    ?sensorData :processCode       ?process .
}

# MES + CMMS 연결 (롤 번호 경유 — 검증 필요)
SELECT ?coil ?work ?equipment WHERE {
    ?coil  :hasWorkExecution  ?work .
    ?work  :usedRoll          ?rollNo .       # TOPBUR_NO 등
    ?equip :facCode           ?rollNo .       # FACTB92.FACCODE
    ?equip :hasFailure        ?failure .
}
```

> ⚠️ CMMS 연결 쿼리는 롤 번호 ↔ FACCODE 매핑 확인 후 수정 필요
