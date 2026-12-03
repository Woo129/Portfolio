# 01. Error Detector Design Project

> 5단 Pipeline 구조의 Error Detector를 RTL → DC 합성 → ICC2 Physical Design(Floorplan ~ Fillercell)까지 직접 수행한 프로젝트입니다. 발표 자료(PPT) 페이지 순서대로 정리했습니다.

| 항목 | 내용 |
| --- | --- |
| 발표일 | 2026.10.12 |
| Design | Error Detector (TOP, Maximum, Minimum, error_detector) |
| Flow | VCS → DC → Formality → ICC2 |
| Library | Samsung 32nm (비교: TSMC 180nm) |

![cover](images/slide01.png)

## Contents

| # | 단계 | 내용 |
| --- | --- | --- |
| 1 | TOP design RTL | RTL 코드 해석 · Testbench 해석 · VCS 시뮬레이션 파형 분석 |
| 2 | Logic Synthesis (DC) | Library/Constraints Setup · Compile 적용 옵션 · Timing/DRC 결과 · Formality |
| 3 | Physical Design (ICC2) | Library(NDM) · Floorplan · Powerplan · Placement · CTS · Routing · Fillercell |

### Key Results (func_worst, Setup WNS / DRC / Cell Area)

| 단계 | Setup WNS | DRC | Cell Area |
| --- | --- | --- | --- |
| pre Place_opt | -0.09 | 240 | 1801.37 |
| post Refine_opt | 0.002 | 67 | 2413.61 |
| post clock_opt | 0.00 | 0 | 1912.18 |
| post route_opt | -0.0003 | 0 | 1910.15 |
| post filler cell insertion | -0.0003 | 0 | (netlist): 1910.15 |

---

## 1. TOP design RTL

### 1-1. RTL 코드 해석

| Stage | 역할 |
| --- | --- |
| Pipeline 1: Input registers | 외부 입력 신호 동기화 및 초기화 |
| Pipeline 2: Maximum and Minimum computation | Pipeline 1에서 저장된 reg의 값을 Maximum과 Minimum Module의 입출력단에 매칭 |
| Pipeline 3: Register max and min results | Max/Min Module에서 출력된 최댓값/최솟값을 TOP Module로 불러와 Register에 저장 |
| Pipeline 4: Error computation | 저장된 최댓값과 최솟값 데이터를 error_detector Module의 입출력에 매칭 |
| Pipeline 5: Output registers | 최종적으로 나온 결과값을 register에 저장 |
| Final outputs | 최종적으로 나온 값을 출력 |

![slide03](images/slide03.png)

> **Slide 3** · TOP module — Pipeline 1 (Input registers), Pipeline 2 (Maximum and Minimum computation) 코드와 설명

![slide04](images/slide04.png)

> **Slide 4** · TOP module — Pipeline 3 (Register max and min results), Pipeline 4 (Error computation), Pipeline 5 (Output registers), Final outputs 코드와 설명

![slide05](images/slide05.png)

> **Slide 5** · Maximum module / Minimum module 코드

![slide06](images/slide06.png)

> **Slide 6** · Error_detector 코드 — 큰 수에서 작은 수를 빼며 값이 같을 경우 0 출력

### 1-2. Testbench 해석

![slide07](images/slide07.png)

> **Slide 7** · Testbench 코드와 시나리오 설명 (기본 설정 0 ~ 20ns, Scenario 1: 20ns ~ 40ns, Scenario 2: 40ns ~ 60ns, Scenario 3: 60ns ~ 65ns)

### 1-3. VCS 시뮬레이션 파형 분석

| 검증 구간 | 입력 데이터 (Max/Min) | 이론 기댓값 | 실제 출력값 | 결과 |
| --- | --- | --- | --- | --- |
| 1 (20ns ~) | imax = F, D, B, 9 / imin = 7, 5, 3, 1 | Max: F / Min: 1 / Error: E | Max: F / Min: 1 / Error: E | MATCH |
| 2 (40ns ~) | imax = 4, 2, 6, 3 / imin = 8, E, C, A | Max: 6 / Min: 8 / Error: 2 | Max: 6 / Min: 8 / Error: 2 | MATCH |
| 3 (60ns ~) | Reset 구간 | Max: 0 / Min: 0 / Error: 0 | Max: 0 / Min: 0 / Error: 0 | MATCH |
| 4 (65ns ~) | imax = A, A, A, A / imin = A, A, A, A | Max: A / Min: A / Error: 0 | Max: A / Min: A / Error: 0 | MATCH |
| 5 (80ns ~) | imax = 7, 8, 5, C / imin = D, 9, F, 4 | Max: C / Min: 4 / Error: 8 | Max: C / Min: 4 / Error: 8 | MATCH |

![slide08](images/slide08.png)

> **Slide 8** · VCS 시뮬레이션 파형

![slide09](images/slide09.png)

> **Slide 9** · 검증 구간별 입력 데이터, 이론 기댓값, 실제 출력값 비교표 (전 구간 MATCH)

## 2. Logic Synthesis (DC)

### 2-1. Library / Constraints Setup

![slide11](images/slide11.png)

> **Slide 11** · Library Setup — TARGET_LIBRARY_FILES, MW_REFERENCE_LIB_DIRS, TECH_FILE / MAP_FILE / TLUPLUS_FILE 설정과 설명

![slide12](images/slide12.png)

> **Slide 12** · Constraints Setup — create_clock, set_multicycle_path, set_max_fanout / set_max_capacitance / set_max_transition 설정과 의미

### 2-2. Compile 적용 옵션

![slide13](images/slide13.png)

> **Slide 13** · Compile 적용 옵션 — set_svf, set_min_library / set_operating_conditions, set_cost_priority -delay, set_optimize_registers true

![slide14](images/slide14.png)

> **Slide 14** · Compile 적용 옵션 — no_autoungroup, no_boundary_optimization, -spg -retime, -incremental -only_design_rule 설명

### 2-3. Timing / DRC Report

![slide15](images/slide15.png)

> **Slide 15** · Timing Report — DRC 우선 적용 전 / 후 비교 그래프 (tt0p78v125c, tt1p05vn40c)

![slide16](images/slide16.png)

> **Slide 16** · DRC Report — set_cost_priority -design_rule, compile_ultra -only_design_rule로 DRC 우선 적용, insert_buffer ... NBUFFX2_RVT 적용

### 2-4. Formality

![slide17](images/slide17.png)

> **Slide 17** · RTL vs Netlist 비교 — RTL과 Netlist 파형

![slide18](images/slide18.png)

> **Slide 18** · Formality — Compare points 매칭 결과와 Verification 결과

### 2-5. SAM vs TSMC

| | Critical Path | Cell Count | Cell Area | Total Number of Nets |
| --- | --- | --- | --- | --- |
| Samsung | 0.017782 | 745 | 1801.372731 | 776 |
| TSMC (단위: pf) | -1.492819 | 284 | 12291.551857 | 317 |
| TSMC (단위: FF) | -0.661617 | 1016 | 22079.635433 | 1049 |

![slide19](images/slide19.png)

> **Slide 19** · SAM vs TSMC — TSMC 180nm 공정과 차이점: Critical Path, Cell Count, Cell Area, Total Number of Nets 비교표

## 3. Physical Design (ICC2)

### 3-1. Library (NDM)

![slide20](images/slide20.png)

> **Slide 20** · Library (NDM) — TOP_ndm workspace 생성, db 지정, Lef file 지정, LEFR-011 / NAMESCASESENSITIVE / BUSBITCHARS / DIVIDERCHAR 설명

![slide21](images/slide21.png)

> **Slide 21** · Library (NDM) — check_workspace / commit_workspace 결과, NDM-032, LMUI-009, FRAM-066, LMUI-050 메시지 설명

![slide22](images/slide22.png)

> **Slide 22** · Library (NDM) — Tech-only NDM: TOP_tech_ndm workspace 생성, Tluplus file 지정, Site Symmetry, Routing Track information

![slide23](images/slide23.png)

> **Slide 23** · Nlib flow — Lib 생성, Netlist 지정, Max_routing_layer 지정, TIE Cell 지정, connect_pg_net, check_mv_design

### 3-2. MCMM

![slide24](images/slide24.png)

> **Slide 24** · MCMM — func_worst / func_best scenario 생성, scenario PVT setting, set_timing_derate -late 1.05 / -early 0.92, UIC-061 Warning

### 3-3. Floorplan

![slide25](images/slide25.png)

> **Slide 25** · Floorplan — initial setup 스크립트와 결과 레이아웃

![slide26](images/slide26.png)

> **Slide 26** · Floorplan — Initialize_floorplan -core_offset 5 -control_type die -boundary {{0 0} {72 72}}, Top / Right가 5가 아닌 이유 설명

![slide27](images/slide27.png)

> **Slide 27** · Floorplan — create_placement -floorplan, set_block_pin_constraints -self -allowed_layers "M3 M4" -sides "1 2 3 4", place_pins -self

### 3-4. Powerplan

![slide28](images/slide28.png)

> **Slide 28** · Powerplan — source ./tcl/TOP_pns.tcl, legalize_placement, 결과 레이아웃

![slide29](images/slide29.png)

> **Slide 29** · Powerplan — Pns tcl 분석: MESH setup (M4 / M3 Width, Pitch, Offset), Default setup VIA*SQ_C

![slide30](images/slide30.png)

> **Slide 30** · Powerplan — Ring setup (Width 1.5 / Spacing 0.5 / Offset 0.5), Rail setup, Core_offset 설명

![slide31](images/slide31.png)

> **Slide 31** · Powerplan — check_pg_connectivity, check_pg_drc, check_pg_missing_vias 결과

![slide32](images/slide32.png)

> **Slide 32** · Powerplan — rail via rule을 default가 아닌 rail 크기에 맞게 지정(VIA*SQ)하여 via가 생기게 해 floating Wire 수정

![slide33](images/slide33.png)

> **Slide 33** · Powerplan — 레이어 색 구분 (파란선: M1, 보라선: M3, 초록선: M4)과 확대 레이아웃

![slide34](images/slide34.png)

> **Slide 34** · Powerplan — legalize_placement를 진행함으로써 floating std cell 수정

![slide35](images/slide35.png)

> **Slide 35** · Powerplan — check_pg_connectivity, check_pg_drc, check_pg_missing_vias 결과

### 3-5. Placement

| | pre Place_opt | post Place_opt | post Refine_opt |
| --- | --- | --- | --- |
| Setup WNS/TNS/NVE | func_best: 0.48/0.00/0 func_worst: -0.09/-0.44/8 | func_best: 0.52/0.00/0 func_worst: -0.004/-0.01/7 | func_best: 0.52/0.00/0 func_worst: 0.002/0.00/0 |
| Hold WNS/TNS/NVE | func_best: 0.10/0.00/0 func_worst: 0.10/0.00/0 | func_best: 0.09/0.00/0 func_worst: 0.05/0.00/0 | func_best: 0.09/0.00/0 func_worst: 0.04/0.00/0 |
| Cell Area | 1801.37 | 2296.70 | 2413.61 |
| DRC | 240 | 77 | 67 |
| congestion | Both Dirs: 2 (0.05%) H routing: 2 (0.11%) | Both Dirs: 3 (0.08%) H routing: 3 (0.16%) | Both Dirs: 1 (0.03%) H routing: 1 (0.05%) |

![slide36](images/slide36.png)

> **Slide 36** · Placement — check_design -checks pre_placement_stage / physical_constraints, set_parasitic_parameters (Worst: TOPmax / Best: TOPmin)

![slide37](images/slide37.png)

> **Slide 37** · Placement — check_design 메시지 설명 (DFT-011, TCK-001/012, NDMUI-173, DCHK-104, DCHK-105)

![slide38](images/slide38.png)

> **Slide 38** · Placement — place_opt 하기 전 → place_opt + refine_opt 레이아웃 비교

![slide39](images/slide39.png)

> **Slide 39** · Placement — pre Place_opt / post Place_opt / post Refine_opt 비교표

### 3-6. CTS

| | pre clock_opt | Clock_opt -to route_clock | post clock_opt |
| --- | --- | --- | --- |
| Setup WNS/TNS/NVE | func_best: 0.52/0.00/0 func_worst: -0.09/-0.67/10 | func_best: 0.50/0.00/0 func_worst: -0.09/-0.64/11 | func_best: 0.49/0.00/0 func_worst: 0.00/0.00/0 |
| Hold WNS/TNS/NVE | func_best: 0.09/0.00/0 func_worst: 0.04/0.00/0 | func_best: 0.09/0.00/0 func_worst: 0.10/0.00/0 | func_best: 0.05/0.00/0 func_worst: 0.10/0.00/0 |
| Cell Area | 2413.61 | 2486.80 | 1912.18 |
| DRC | 0 | 0 | 0 |
| congestion | Both Dirs: 1 (0.03%) H routing: 1 (0.05%) | Both Dirs: 1 (0.03%) V routing: 1 (0.05%) | Both Dirs: 4 (0.11%) H routing: 4 (0.22%) |

![slide40](images/slide40.png)

> **Slide 40** · CTS Setup — enable_congestion_aware_ndr_promotion, remove_clock_trees, set_clock_tree_options, set_lib_purpose, create_routing_rule 설명

![slide41](images/slide41.png)

> **Slide 41** · CTS — Classic CTS 진행 설정 화면

![slide42](images/slide42.png)

> **Slide 42** · CTS — check_design -checks pre_clock_tree_stage 실행과 결과

![slide43](images/slide43.png)

> **Slide 43** · CTS — EMS / Non-EMS Message summary (CTS-101, CTS-107, CTS-973, PDC-003)

![slide44](images/slide44.png)

> **Slide 44** · CTS — check_design / Check_clock_trees, clock_opt.hold.effort, CRPR, scenario별 clock latency / uncertainty 설정 설명

![slide45](images/slide45.png)

> **Slide 45** · CTS — clock_opt 전 / 후 레이아웃 비교

![slide46](images/slide46.png)

> **Slide 46** · CTS — pre clock_opt / Clock_opt -to route_clock / post clock_opt 비교표

### 3-7. Routing

| | pre route_opt | post route_auto | post route_opt |
| --- | --- | --- | --- |
| Setup WNS/TNS/NVE | func_best: 0.49/0.00/0 func_worst: 0.00/0.00/0 | func_best: 0.49/0.00/0 func_worst: -0.002/-0.00/1 | func_best: 0.48/0.00/0 func_worst: -0.0003/-0.00/2 |
| Hold WNS/TNS/NVE | func_best: 0.05/0.00/0 func_worst: 0.10/0.00/0 | func_best: 0.05/0.00/0 func_worst: 0.09/0.00/0 | func_best: 0.05/0.00/0 func_worst: 0.05/0.00/0 |
| Cell Area | 1912.18 | 1912.18 | 1910.15 |
| DRC | 0 | 1 | 0 |
| Antenna Violation | 0 | 0 | 0 |
| Redundant Via 비율 | optimized via: 4.26% (122 / 2863 vias) double via: 4.16% (119 / 2863 vias) | optimized via: 99.86% (3520 / 3525 vias) double via: 38.41% (1354 / 3525 vias) | optimized via: 99.86% (3504 / 3509 vias) double via: 38.42% (1348 / 3509 vias) |

![slide47](images/slide47.png)

> **Slide 47** · Routing — check_design -checks pre_route_stage, set_app_options (timing_driven / crosstalk_driven 등), check_route 설명

![slide48](images/slide48.png)

> **Slide 48** · Routing — time.si_enable_analysis true, check_lvs 옵션 설명

![slide49](images/slide49.png)

> **Slide 49** · Routing — route_opt 전 / 후 레이아웃 비교

![slide50](images/slide50.png)

> **Slide 50** · Routing — pre route_opt / post route_auto / post route_opt 비교표

### 3-8. Fillercell

| | pre filler cell insertion | post filler cell insertion |
| --- | --- | --- |
| Setup WNS/TNS/NVE | func_best: 0.48/0.00/0 func_worst: -0.0003/-0.00/2 | func_best: 0.48/0.00/0 func_worst: -0.0003/-0.00/2 |
| Hold WNS/TNS/NVE | func_best: 0.05/0.00/0 func_worst: 0.05/0.00/0 | func_best: 0.05/0.00/0 func_worst: 0.05/0.00/0 |
| Cell Area | 1910.15 | (netlist): 1910.15 (netlist and physical only): 3827.15 |
| DRC | 0 | 0 |
| Antenna Violation | 0 | 0 |
| Redundant Via 비율 | optimized via: 99.86% (3504 / 3509 vias) double via: 38.42% (1348 / 3509 vias) | optimized via: 99.86% (3504 / 3509 vias) double via: 38.42% (1348 / 3509 vias) |

![slide51](images/slide51.png)

> **Slide 51** · Fillercell — create_stdcell_fillers -lib_cells $FILLERS, connect_pg_net 결과

![slide52](images/slide52.png)

> **Slide 52** · Fillercell — filler cell 삽입 후 레이아웃

![slide53](images/slide53.png)

> **Slide 53** · Fillercell — check_pg_connectivity, check_pg_drc, check_lvs, check_legality 결과

![slide54](images/slide54.png)

> **Slide 54** · Fillercell — pre / post filler cell insertion 비교표

---

[← 포트폴리오 메인으로](../README.md)
