# 03. RISC Design Project

> 16-bit RISC(SRAM1RW64x8 X2 사용)를 RTL → DC 합성 → ICC2 → starRC → PT → ICV까지 수행한 프로젝트입니다. 발표 자료(PPT) 페이지 순서대로 정리했습니다.

| 항목 | 내용 |
| --- | --- |
| 발표일 | 2026.11.27 |
| Design | RISC_16_bit (Control_Unit, Datapath, Data_Memory SRAM1RW64x8 X2) |
| Flow | VCS → DC → Formality → ICC2 → starRC → PT → ICV |
| Library | Samsung 32nm (비교: TSMC 180nm / 130nm) |
| Clock | 500Mhz |

![cover](images/slide01.png)

## Contents

| # | 단계 | 내용 |
| --- | --- | --- |
| 1 | RISC design RTL | RTL code · Testbench · VCS simulation wave |
| 2 | Logic Synthesis (DC) | Library/Constraints Setup · Compile Flow · Timing/DRC report · Formality · std cell comparison |
| 3 | Physical Design (ICC2) | Library(NDM) · Floorplan · Powerplan · Placement · CTS · Routing · Fillercell |
| 4 | Verification and Result | starRC · PT · ICV |

### Key Results

| 항목 | 결과 |
| --- | --- |
| DC DRC | 초기 13건 (Total Slack -0.176948)에서 only_design_rule → Insert_buffer → size_cell → Insert_buffer 순으로 해결 (Total Slack 0) |
| Formality | RTL에는 존재하였지만 결과값에 영향을 주지 않는 신호 64개가 unread |
| ICV | DRC 위반(M1.S.9, M1.W.2.1, NIMP.S.1/PIMP.S.1, VIA3.B.1) 원인 분석 및 조치, LVS Property Mismatch 확인 후 DFFASX2_HVT로 변경 |

---

## 1. RISC design RTL

### 1-1. RTL code

![slide04](images/slide04.png)

> **Slide 4** · RISC_16_bit design — Datapath_Unit(DU)과 Control_Unit(control) 인스턴스, Datapath / Control_unit 설명

![slide05](images/slide05.png)

> **Slide 5** · RISC module — Control Unit(Control_Unit, alu_control), Datapath, Memory Interface(Data_Memory, SRAM1RW64x8 X2) 구성 모듈과 설명

### 1-2. Testbench / VCS simulation

![slide06](images/slide06.png)

> **Slide 6** · Testbench — Testbench 코드와 preload data_memory 데이터

![slide08](images/slide08.png)

> **Slide 8** · VCS simulation — 시뮬레이션 파형과 명령어별 결과 표

## 2. Logic Synthesis (DC)

### 2-1. Library / Constraints Setup

![slide09](images/slide09.png)

> **Slide 9** · Library Setup — TARGET_LIBRARY_FILES, Link_library, MW_REFERENCE_LIB_DIRS, TECH_FILE / MAP_FILE / TLUPLUS_FILE 설정과 설명

![slide10](images/slide10.png)

> **Slide 10** · Constraints Setup — Create_clock: 500Mhz, Create_generated_clock SRAM_CLK, Set_ideal_network, Set_max_transition: 0.100, Set_max_fanout: 8, Set_multi_vth_constraint: lvth <= 25%

### 2-2. Compile Flow

| 코드 | 의미 | 위치 | 개수 |
| --- | --- | --- | --- |
| LINT-1 | Cell 출력이 어떤 net도 구동하지 않았다. | Datapath_Unit(I_19), ALU(B_8, 9, 10, 11, 12) | 6 |
| LINT-28 | Port가 어느 net에도 연결되지 않았다. | Instruction_Memory(pc[0], pc[5:15]), Data_Memory(mem_access_addr[3:15]) | 25 |
| LINT-31 | Output port가 곧바로 또 다른 output port와 연결됐다 | Control_Unit(mem_read), Instruction_Memory(Instruction[11] -> [1][2][3][5][8]) | 6 |
| LINK-52 | Output port가 곧바로 logic 0에 연결됐다. | Instruction_Memory(Instruction[11, 8, 5, 3, 2, 1]) | 6 |

![slide11](images/slide11.png)

> **Slide 11** · Compile Flow — FM setting, Read_design/Specification, Design set option, compile_ultra 옵션 설명

![slide12](images/slide12.png)

> **Slide 12** · Compile Flow — Check_design, Check_timing 실행 로그

![slide13](images/slide13.png)

> **Slide 13** · Compile Flow — Check_design 결과 표 (LINT-1, LINT-28, LINT-31, LINK-52)

![slide14](images/slide14.png)

> **Slide 14** · Compile Flow — Check_timing 항목별 결과 표

### 2-3. Timing / DRC Report

| 단계 | 위반 건수 | Total Slack | 해결 방법 |
| --- | --- | --- | --- |
| 초기 | 13건 | -0.176948 | - |
| only_design_rule | 4건 | -0.017907 | only_design_rule (9개의 transition, 2개의 cap값 해결) |
| Insert_buffer | 3건 | -0.009929 | insert_buffer DU/n150 NBUFFX4_LVT (1개의 cap값 해결) |
| size_cell | 1건 | -0.003430 | size_cell DU/U150 AO222X2_LVT, size_cell DU/reg_file/U35 NOR2X4_LVT, size_cell DU/R_136 DFFASX2_LVT (size_cell을 한 후 추가 transition 발생) |
| Insert_buffer | 1건 | 0 | Insert_buffer DU/n151 NBUFFX4_LVT |

![slide15](images/slide15.png)

> **Slide 15** · Timing Report — DRC 해결 전

![slide16](images/slide16.png)

> **Slide 16** · Timing Report — DRC 해결 후

![slide17](images/slide17.png)

> **Slide 17** · DRC Report — Compile_ultra -incremental -only_design_rule 적용 (이미 최적화된 부분을 제외한 DRC 위반 부분만 최적화)

![slide18](images/slide18.png)

> **Slide 18** · DRC Report — Insert_buffer DU/n150 NBUFFX4_LVT, size_cell(DU/U150 AO222X2_LVT, DU/reg_file/U35 NOR2X4_LVT, DU/R_136 DFFASX2_LVT), insert_buffer DU/n151 NBUFFX4_LVT, DU/n47 max_transition 위반 해결 과정

![slide19](images/slide19.png)

> **Slide 19** · DRC Report — 단계별 위반 건수 / Total Slack / 해결 방법 표

### 2-4. Formality

![slide20](images/slide20.png)

> **Slide 20** · Formality — 결과와 RTL에는 존재하였지만 결과값에 영향을 주지 않는 신호 64개가 unread라는 설명

![slide21](images/slide21.png)

> **Slide 21** · RTL vs Gate-level — RTL과 Netlist 파형 비교

### 2-5. TSMC 180/130nm, SAM vs TSMC

| | Critical Path | Cell Count | Cell Area | Total Number of Nets |
| --- | --- | --- | --- | --- |
| Samsung | CLK: 0.015453 SRAM_CLK: 0.002572 | 1621 | 13316.206777 | 1924 |
| TSMC (180nm) | CLK: -3.514886 SRAM_CLK: -2.749187 | 2510 | 88614.566625 | 2855 |
| TSMC (130nm) | CLK: -1.543360 SRAM_CLK: -1.221387 | 1800 | 31709.513274 | 2114 |

![slide22](images/slide22.png)

> **Slide 22** · TSMC 180/130nm — TSMC 180nm qor / TSMC 130nm qor 리포트

![slide23](images/slide23.png)

> **Slide 23** · SAM vs TSMC — Samsung 32nm와 TSMC 180/130nm의 차이점 비교표

![slide24](images/slide24.png)

> **Slide 24** · SAM vs TSMC — AND / OR / INV의 Area, cell_leakage_power, Max_Capacitance, Max_transition 비교표

## 3. Physical Design (ICC2)

### 3-1. spec

| 항목 | 내용 |
| --- | --- |
| Floorplan: Die / Util / Offset | R / 0.6 / 10 |
| Routing: Signal Routing Layer | M1 ~ M6 |
| Port: VDD / VSS, CLK / RST, Signal | M8 / M4 / M3 |
| Power: Top Mesh | M8 (V) / M7 (H) |
| Power: Ring | Core: M7 / M6, SRAM: M5 / M6 |
| Power: Low Mesh / Rail | M2 / M1 |
| Placement: Guide Buffer | SRAM signal pin에 NBUFFX2_RVT |
| Placement: Opt / Hold Cell | NBUFF_RVT / INV_RVT |
| CTS: CTS Cell | INVX / NBUFFX 2, 4, 8, 16_RVT |
| CTS: Target Skew / Latency | 0.3 / 0.5 |
| CTS NDR: Clock Root | M4 ~ M6 2W |
| Scenario | tt0p78v125c / tt1p05vn40c / ff0p85v125c / ff1p16vn40c |

![slide25](images/slide25.png)

> **Slide 25** · spec — Floorplan, Routing, Port, Power, Placement, CTS, CTS NDR, Scenario 스펙 표

### 3-2. Library (NDM)

![slide26](images/slide26.png)

> **Slide 26** · Library (NDM) — ndm flow 스크립트, LEFR-011, LEFR-055 설명

![slide27](images/slide27.png)

> **Slide 27** · Library (NDM) — check_workspace / commit_workspace 결과, NDM-032, FRAM-066 설명

![slide28](images/slide28.png)

> **Slide 28** · Library (NDM) — tech_ndm flow 스크립트와 실행 결과

![slide29](images/slide29.png)

> **Slide 29** · Nlib flow — nlib flow 스크립트와 실행 결과

### 3-3. MCMM

| corner | process_number / Voltage / temperature |
| --- | --- |
| tt0p78v125c | process_number 1 / Voltage 0.78 / temperature 125 |
| tt1p05vn40c | process_number 1 / Voltage 1.05 / temperature -40 |
| ff0p85v125c | process_number 1.01 / Voltage 0.85 / temperature 125 |
| ff1p16vn40c | process_number 1.01 / Voltage 1.16 / temperature -40 |

![slide30](images/slide30.png)

> **Slide 30** · MCMM — scenario 설정 스크립트와 corner별 process_number / Voltage / temperature

### 3-4. Floorplan

![slide31](images/slide31.png)

> **Slide 31** · Floorplan — floorplan 스크립트와 pin constraints 리포트

![slide32](images/slide32.png)

> **Slide 32** · Floorplan — floorplan 스크립트와 결과 레이아웃

### 3-5. Powerplan

![slide33](images/slide33.png)

> **Slide 33** · Powerplan — powerplan.tcl 실행, legalize_placement, check_pg_connectivity / check_pg_drc / check_pg_missing_vias, 결과 레이아웃

![slide34](images/slide34.png)

> **Slide 34** · Powerplan — Default setup (VIA*SQ_C)와 Spec

![slide35](images/slide35.png)

> **Slide 35** · Powerplan — Ring setup: Core ring(상위 layer M6/M7, 3um)과 SRAM ring(0.8um) 설명

![slide36](images/slide36.png)

> **Slide 36** · Powerplan — mesh setup과 Spec

![slide37](images/slide37.png)

> **Slide 37** · Powerplan — M2 Mesh/rail setup: M2 Mesh, std cell Rail, Via rule 설명

![slide38](images/slide38.png)

> **Slide 38** · Powerplan — legalize_placement 전 check_pg_connectivity / check_pg_drc / check_pg_missing_vias

![slide39](images/slide39.png)

> **Slide 39** · Powerplan — legalize_placement 후 check_pg_connectivity / check_pg_drc / check_pg_missing_vias

![slide40](images/slide40.png)

> **Slide 40** · Powerplan — pns 과정 중 생긴 issue: M2-M7 간 VIA와 M1-M2 연결용 VIA의 배치 간섭으로 VIA 생성 X → M7 offset 1 조정하여 VIA 배치 성공

![slide41](images/slide41.png)

> **Slide 41** · Powerplan — pns 과정 중 생긴 issue: M7 offset 1 조정 후 SRAM pin 위로 M7 Mesh가 지나가 short 가능 → M7 offset 0.5로 조정하여 해결

### 3-6. Placement

![slide42](images/slide42.png)

> **Slide 42** · Placement — lvth percentage: less than 25% setup, set_app_options 설명

![slide43](images/slide43.png)

> **Slide 43** · Placement — SRAM의 Guide_buffer: sig_pins의 signal pin에 NBUFFX2_RVT 삽입

![slide44](images/slide44.png)

> **Slide 44** · Placement — check_design (pre_placement_stage / physical_constraints) 메시지 설명 (DCHK-085, DCHK-104, DCHK-105, DFT-011, MV-099, TCK-001/012, NDMUI-173)

![slide45](images/slide45.png)

> **Slide 45** · Placement — place_opt 전 → place_opt + refine_opt 레이아웃 비교

![slide46](images/slide46.png)

> **Slide 46** · Placement — place_opt 전 → place_opt + refine_opt 리포트 비교

### 3-7. CTS

![slide47](images/slide47.png)

> **Slide 47** · CTS setup — set_app_options (ccd, local_skew, CRPR), target_skew: 0.3 / target_latency: 0.5, max_fanout 8 / max_transition: 0.1

![slide48](images/slide48.png)

> **Slide 48** · CTS setup — SRAM clock pin balance point, CTS Cell / CTS Hold Cell / CTS Optimization Cell 지정, */FADD* 설명

![slide49](images/slide49.png)

> **Slide 49** · CTS — clock_opt 스크립트와 실행 결과

![slide50](images/slide50.png)

> **Slide 50** · CTS — check_design -checks pre_clock_tree_stage, Non-EMS / EMS Message summary (CTS-101, CTS-107, CTS-973, PDC-003, CTS-903, CTS-904)

![slide51](images/slide51.png)

> **Slide 51** · CTS — check_clock_trees, CTS-903 / CTS-904 설명 (DU/dm/U22 (INVX1_HVT)를 INVX4_RVT로 교체)

![slide52](images/slide52.png)

> **Slide 52** · CTS — clock_opt 전 → clock_opt 후 레이아웃 비교

![slide53](images/slide53.png)

> **Slide 53** · CTS — SRAM macro(DU/dm/u_sram_high, DU/dm/u_sram_low)와 노란색으로 표시된 net이 있는 레이아웃

![slide54](images/slide54.png)

> **Slide 54** · CTS — clock_opt 전 → clock_opt 후 리포트 비교

### 3-8. Routing

![slide55](images/slide55.png)

> **Slide 55** · Routing — EMS / Non-EMS Message summary (ZRT-022, ZRT-044, ZRT-619, ZRT-626, ZRT-703, ZRT-706, ZRT-707/718) 설명

![slide56](images/slide56.png)

> **Slide 56** · Routing — route 스크립트, antenna 규칙 설정, route 실행

![slide57](images/slide57.png)

> **Slide 57** · Routing — set_app_options: Timing / Crosstalk 고려 배선, SI analysis enable, off grid track, Routability 최적화, stream_place 설명

![slide58](images/slide58.png)

> **Slide 58** · Routing — route_opt 전 → route_opt 후 레이아웃 비교

![slide59](images/slide59.png)

> **Slide 59** · Routing — QoR / Congestion, route_opt 전 → route_opt 후 리포트 비교

![slide60](images/slide60.png)

> **Slide 60** · Routing — Redundant via / threshold_voltage, route_opt 전 → route_opt 후 리포트 비교

![slide61](images/slide61.png)

> **Slide 61** · Routing — DRCs 1개 발생 (M2의 net가 너무 가까워서 생긴 문제, spec에 M2: 1.16으로 선언) → route_detail -incremental true

![slide62](images/slide62.png)

> **Slide 62** · Routing — check_lvs, RT-204 설명 (DU/bne_control net에 연결된 유효한 pin이 1개뿐)

### 3-9. Fillercell

![slide63](images/slide63.png)

> **Slide 63** · Fillercell — create_stdcell_fillers -lib_cells $FILLERS, connect_pg_net 결과

![slide64](images/slide64.png)

> **Slide 64** · Fillercell — filler cell 삽입 스크립트와 결과 레이아웃

![slide65](images/slide65.png)

> **Slide 65** · Fillercell — check_pg_connectivity, check_lvs, check_legality, check_pg_drc 결과

![slide66](images/slide66.png)

> **Slide 66** · Fillercell — Redundant via, QoR, threshold_voltage_groups, check_routes 결과

## 4. Verification and Result

### 4-1. starRC

![slide67](images/slide67.png)

> **Slide 67** · starRC — BLOCK, NDM_DATABASE, MAPPING_FILE, CORNERS_FILE, SELECTED_CORNERS, SIMULTANEOUS_MULTI_CORNER, NETLIST_FORMAT / FILE, SUMMARY_FILE, STAR_DIRECTORY 설정 항목

### 4-2. PT

![slide68](images/slide68.png)

> **Slide 68** · PT — multi-scenario 실행 명령어 (-num_processes: 4, -max_cores: 2), common_data / specific_data, report_multi_scenario_design

![slide69](images/slide69.png)

> **Slide 69** · PT — update_timing, check_timing, report_analysis_coverage, report_timing, fix_eco_timing/drc -type setup, write_changes 흐름 설명

![slide70](images/slide70.png)

> **Slide 70** · PT — UITE-305, PTE-003 설명

![slide71](images/slide71.png)

> **Slide 71** · PT — (1.16V) report_analysis_coverage, report_timing

![slide72](images/slide72.png)

> **Slide 72** · PT — pre (0.78V) fix_eco_timing / fix_eco_drc: report_analysis_coverage, report_timing, report_constraints -all_violators / pba_mode

![slide73](images/slide73.png)

> **Slide 73** · PT — post (0.78V) fix_eco_timing / fix_eco_drc: report_analysis_coverage, report_timing, report_constraints -all_violators / pba_mode

![slide74](images/slide74.png)

> **Slide 74** · PT — (0.78V) size_cell DU/DP_OP_16_127_9689/R_133 DFFASX1_LVT: report_analysis_coverage, report_timing, report_constraints -all_violators / pba_mode

### 4-3. ICV

| Rule | 내용 | 조치 |
| --- | --- | --- |
| M1.S.9 | VIA와 Pin 거리 최소 spacing (0.055µm) 미확보 | VIA12BAR_C에서 VIA12SQ로 변경 |
| M1.W.2.1 | Pin의 모양의 문제 | LIB을 고쳐야 해결할 수 있는 문제 waiver 분류 / Route Type - Detailed은 spacing (0.06 µm) 미확보 |
| NIMP.S.1 / PIMP.S.1 | Filler cell이 없이 spacing 발생 | Filler cell을 다시 깔아도 해결 X → Cell을 옮김 |
| VIA3.B.1 | Redundant via 조건 만족해야 함 (M3와 M4 Spacing이 0.2 µm보다 넓은 곳은 VIA를 단독으로 사용 X) | SRAM 내부 error이기에 waiver 분류 |

![slide75](images/slide75.png)

> **Slide 75** · ICV — set_app_options (signoff.check_drc.*), signoff_check_drc, check_all_runset_layers, error_data 설명

![slide76](images/slide76.png)

> **Slide 76** · ICV_DRC — M1.S.9, M1.W.2.1, NIMP.S.1/PIMP.S.1, VIA3.B.1 위반 원인과 조치

![slide77](images/slide77.png)

> **Slide 77** · ICV — M1.S.9, M1.W.2.1 위반 위치 레이아웃

![slide78](images/slide78.png)

> **Slide 78** · ICV — NIMP.S.1/PIMP.S.1, VIA3.B.1 위반 위치 레이아웃

![slide79](images/slide79.png)

> **Slide 79** · ICV — check_legality failed, route_eco, Cell Overlap error 발생

![slide80](images/slide80.png)

> **Slide 80** · ICV — legalize_placement -incremental 후 check_legality succeeded

![slide81](images/slide81.png)

> **Slide 81** · ICV — write_gds, write_verilog, icv_nettran 설정 설명

![slide82](images/slide82.png)

> **Slide 82** · ICV — sp-autoDetectBusdelimiter를 안 했을 시 생기는 warning

![slide83](images/slide83.png)

> **Slide 83** · ICV — LVS 설정: DECK_TYPE, CROSS_REFERENCE, ICV_RUN_FILE_DIR, openaccess_options, library, schematic, error_options 설명

![slide84](images/slide84.png)

> **Slide 84** · ICV LVS 확인 — DFFASX1_HVT 내부 NMOS Transistor Instance (MN2/3)의 Property Mismatch 확인 → lib 문제, Cell을 DFFASX1_HVT에서 DFFASX2_HVT로 변경

![slide85](images/slide85.png)

> **Slide 85** · ICV — size_cell DU/R_78 DFFASX2_HVT

![slide86](images/slide86.png)

> **Slide 86** · ICV LVS 확인 — 결과

![slide87](images/slide87.png)

> **Slide 87** · ICV — report_timing -significant_digits 5 -through DU/R_78: DFFASX1_HVT / DFFASX2_HVT 비교, slack (MET) 0.65258 → 0.68614

---

[← 포트폴리오 메인으로](../README.md)
