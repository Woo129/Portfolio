# 02. CISC Design Project

> Multi-cycle FSM 구조의 CISC를 RTL → DC 합성 → ICC2(L자형 Floorplan, MCMM) → starRC → PT까지 수행한 프로젝트입니다. 발표 자료(PPT) 페이지 순서대로 정리했습니다.

| 항목 | 내용 |
| --- | --- |
| 발표일 | 2026.10.29 |
| Design | CISC (memory, bidir_core, clk_gen, top_mc) |
| Flow | VCS → DC → Formality → ICC2 → starRC → PT |
| Library | Samsung 32nm (비교: TSMC 180nm / 130nm) |

![cover](images/slide01.png)

## Contents

| # | 단계 | 내용 |
| --- | --- | --- |
| 1 | CISC design RTL | RTL code · Testbench · VCS simulation wave |
| 2 | Logic Synthesis (DC) | Library/Constraints Setup · Compile Flow · Timing/DRC Result · Formality |
| 3 | Physical Design (ICC2) | Library(NDM) · Floorplan · Powerplan · Placement · CTS · Routing · Fillercell |
| 4 | Verification and Result | starRC · PT |

### Key Results

| 항목 | 결과 |
| --- | --- |
| VCS simulation | acc_out이 피보나치 수열대로 12번 계산, 12(144)까지 진행 후 SKIP-if-ZERO 조건이 실행되어 HALT |
| DC DRC | 초기 4건 (Total Slack -10.249469) → 최종 0건 (Total Slack 0) |
| Floorplan | boundary {{0 0} {0 84} {56 84} {56 42} {72 42} {72 0}} |

---

## 1. CISC design RTL

### 1-1. RTL code

![slide03](images/slide03.png)

> **Slide 3** · CISC module — memory module(mem1)과 bidir_core module(bid1) 인스턴스와 설명

![slide04](images/slide04.png)

> **Slide 4** · CISC module — clk_gen(clk_gen1)과 top_mc(top_mc1) 인스턴스와 설명

![slide05](images/slide05.png)

> **Slide 5** · CISC module — Control Unit(state, con_log, addr_mux), Datapath(if / mdr, alu, acc, flag / pc_logic), Bus Interface(bi_buf) 구성 모듈과 설명

### 1-2. Testbench / VCS simulation

| 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- |
| 1 | 1 | 2 | 3 | 5 | 8 |

| 7 | 8 | 9 | 10 | 11 | 12 |
| --- | --- | --- | --- | --- | --- |
| 13 | 21 | 34 | 55 | 89 | 144 |

![slide06](images/slide06.png)

> **Slide 6** · VCS simulation wave — Testbench 코드와 시뮬레이션 파형

![slide07](images/slide07.png)

> **Slide 7** · VCS simulation — acc_out 값이 피보나치 수열대로 12번 계산, 12(144)까지 진행 후 n XOR last_n = 0이 되어 SKIP-if-ZERO 조건 실행, HALT

## 2. Logic Synthesis (DC)

### 2-1. Library / Constraints Setup

![slide08](images/slide08.png)

> **Slide 8** · Library Setup — TARGET_LIBRARY_FILES, MW_REFERENCE_LIB_DIRS, TECH_FILE / MAP_FILE / TLUPLUS_FILE 설정과 설명

![slide09](images/slide09.png)

> **Slide 9** · Constraints Setup — create_clock -period 1.4 (주기 설정: 714MHz), set_max_fanout 40, set_max_capacitance 5 (DRC 값 설정)

### 2-2. Compile Flow

![slide10](images/slide10.png)

> **Slide 10** · Compile Flow — set_svf, check_design, check_timing, set_auto_disable_drc_nets, set_ideal_network, create_auto_path_groups, compile_ultra 옵션 설명

### 2-3. Timing Report

![slide11](images/slide11.png)

> **Slide 11** · Timing Report — 초기 compile 결과 리포트

![slide12](images/slide12.png)

> **Slide 12** · Timing Report — set_cost_priority -delay 및 compile_ultra -incremental 적용 전 → 후 리포트

![slide13](images/slide13.png)

> **Slide 13** · Timing Report — 초기 compile / set_cost_priority -delay 적용 후 비교 그래프 (clk, outputs, regs0)

### 2-4. DRC Report

| 단계 | 위반 건수 | Total Slack | 해결 방법 |
| --- | --- | --- | --- |
| 초기 | 4건 | -10.249469 | - |
| set_cost_priority -delay | 2건 | -3.060149 | set_cost_priority -delay |
| buffer 삽입 1 | 1건 (신규 net) | -3.202551 | insert_buffer NBUFFX2_LVT |
| buffer 삽입 2 | 1건 (eco_net_0) | -1.325874 | insert_buffer NBUFFX2_LVT |
| 최종 | 0건 | 0 | - |

![slide14](images/slide14.png)

> **Slide 14** · DRC Report — set_cost_priority -delay 후 compile_ultra -incremental, insert_buffer {mem_data1[7] n26} NBUFFX2_LVT 적용

![slide15](images/slide15.png)

> **Slide 15** · DRC Report — insert_buffer mem_data1[2] NBUFFX2_LVT, insert_buffer eco_net_0 NBUFFX2_LVT 적용

![slide16](images/slide16.png)

> **Slide 16** · DRC Report — 단계별 위반 건수 / Total Slack / 해결 방법 표

### 2-5. Formality

![slide17](images/slide17.png)

> **Slide 17** · Formality — Compare points 매칭 결과와 Verification 결과

![slide18](images/slide18.png)

> **Slide 18** · RTL vs Netlist 비교 — RTL과 Netlist 파형

![slide19](images/slide19.png)

> **Slide 19** · RTL vs Netlist 비교 — RTL과 Netlist 파형

### 2-6. TSMC 공정과의 차이점

| | Critical Path | Cell Count | Cell Area | Total Number of Nets |
| --- | --- | --- | --- | --- |
| Samsung | 0.000409 | 728 | 2158.445028 | 753 |
| TSMC (180nm) | -2.114609 | 900 | 26062.042038 | 909 |
| TSMC (130nm) | -1.307526 | 753 | 9529.203597 | 770 |

![slide20](images/slide20.png)

> **Slide 20** · TSMC 180nm timing / TSMC 180nm DRC 리포트

![slide21](images/slide21.png)

> **Slide 21** · TSMC 130nm timing / TSMC 130nm DRC 리포트

![slide22](images/slide22.png)

> **Slide 22** · TSMC 130nm DRC 리포트

![slide23](images/slide23.png)

> **Slide 23** · Samsung 32nm와 TSMC 180/130nm 공정과 차이점 — 비교표

## 3. Physical Design (ICC2)

### 3-1. Library (NDM)

![slide24](images/slide24.png)

> **Slide 24** · Library (NDM) — ndm flow 스크립트, LEFR-011 / NAMESCASESENSITIVE / BUSBITCHARS / DIVIDERCHAR 설명

![slide25](images/slide25.png)

> **Slide 25** · Library (NDM) — check_workspace / commit_workspace 결과, NDM-032, LMUI-009, FRAM-066 설명

![slide26](images/slide26.png)

> **Slide 26** · Library (NDM) — tech_ndm flow 스크립트와 실행 결과

![slide27](images/slide27.png)

> **Slide 27** · Nlib flow — nlib flow 스크립트와 실행 결과

### 3-2. MCMM

| corner | process_number / Voltage / temperature |
| --- | --- |
| ss0p7v125c | process_number 0.99 / Voltage 0.7 / temperature 125 |
| ss0p95vn40c | process_number 0.99 / Voltage 0.95 / temperature -40 |
| tt0p78v125c | process_number 1 / Voltage 0.78 / temperature 125 |
| tt1p05vn40c | process_number 1 / Voltage 1.05 / temperature -40 |
| ff0p85v125c | process_number 1.01 / Voltage 0.85 / temperature 125 |
| ff1p16vn40c | process_number 1.01 / Voltage 1.16 / temperature -40 |

![slide28](images/slide28.png)

> **Slide 28** · MCMM — scenario 설정 스크립트, check_timing 결과(TCK-001/012), corner별 process_number / Voltage / temperature

![slide29](images/slide29.png)

> **Slide 29** · MCMM — corner 목록, report_corner -verbose, SS_corner를 PD 분석 대상에서 제외한 이유 설명

### 3-3. Floorplan

![slide30](images/slide30.png)

> **Slide 30** · Floorplan — Initialize_floorplan -core_offset 3 -control_type die -boundary {{0 0} {0 84} {56 84} {56 42} {72 42} {72 0}}, Top / Right가 3이 아닌 이유 설명

![slide31](images/slide31.png)

> **Slide 31** · Floorplan — Create_placement -floorplan, Set_block_pin_constraints -self -allowed_layers "M3 M4" -sides "1", place_pins -self

### 3-4. Powerplan

![slide32](images/slide32.png)

> **Slide 32** · Powerplan — powerplan.tcl 실행, legalize_placement, check_pg 계열 스크립트와 결과 레이아웃

![slide33](images/slide33.png)

> **Slide 33** · Powerplan — Pns tcl 분석: Ring setup (Width 1 / Spacing 1 / Offset 0.4), Core offset 3um 설명, Default setup VIA*SQ_C

![slide34](images/slide34.png)

> **Slide 34** · Powerplan — Rail setup, MESH setup (M3 / M4 Width, Pitch, Offset), VIA*SQ

![slide35](images/slide35.png)

> **Slide 35** · Powerplan — check_pg_connectivity, check_pg_drc, check_pg_missing_vias 결과, floating terminals 확인

![slide36](images/slide36.png)

> **Slide 36** · Powerplan — remove_terminals [get_terminals -of_objects [get_ports {VDD VSS}]] → connect_pg_net 전 / 후

![slide37](images/slide37.png)

> **Slide 37** · Powerplan — check_pg_connectivity, Floating terminals 사라진 것을 확인

### 3-5. Placement

![slide38](images/slide38.png)

> **Slide 38** · Placement — lvth percentage: less than 25% setup

![slide39](images/slide39.png)

> **Slide 39** · Placement — check_design (pre_placement_stage / physical_constraints) 메시지 설명 (DCHK-051, DCHK-104, DCHK-105, DFT-011, TCK-001/012, NDMUI-173)

![slide40](images/slide40.png)

> **Slide 40** · Placement — place_opt 하기 전 → place_opt + refine_opt 레이아웃 비교

![slide41](images/slide41.png)

> **Slide 41** · Placement — place_opt 하기 전 → place_opt + refine_opt 리포트 비교

### 3-6. CTS

![slide42](images/slide42.png)

> **Slide 42** · CTS Setup — clock_opt 옵션, remove_clock_trees, set_clock_tree_options, set_lib_purpose, create_routing_rule 설명

![slide43](images/slide43.png)

> **Slide 43** · CTS — check_design / check_clock_trees, clock_opt.hold.effort, CRPR, scenario별 clock 설정 설명

![slide44](images/slide44.png)

> **Slide 44** · CTS — check_design -checks pre_clock_tree_stage, EMS / Non-EMS Message summary (CTS-903/904, CTS-101, CTS-107, CTS-973, PDC-003)

![slide45](images/slide45.png)

> **Slide 45** · CTS — clock_opt 전 / 후 레이아웃 비교

![slide46](images/slide46.png)

> **Slide 46** · CTS — clock_opt 전 / 후 리포트 비교

### 3-7. Routing

![slide47](images/slide47.png)

> **Slide 47** · Routing — check_design -checks pre_route_stage, set_app_options, antenna 규칙 source, check_route 설명

![slide48](images/slide48.png)

> **Slide 48** · Routing — EMS / Non-EMS Message summary (PVT-032, ZRT-022 ~ ZRT-740) 설명

![slide49](images/slide49.png)

> **Slide 49** · Routing — time.si_enable_analysis true, check_lvs 옵션 설명

![slide50](images/slide50.png)

> **Slide 50** · Routing — route_opt 전 / 후 레이아웃 비교

![slide51](images/slide51.png)

> **Slide 51** · Routing — QoR / Congestion, route_opt 전 / 후 리포트 비교

![slide52](images/slide52.png)

> **Slide 52** · Routing — Redundant via / threshold_voltage, route_opt 전 / 후 리포트 비교

![slide53](images/slide53.png)

> **Slide 53** · Routing — check_lvs: 유효한 terminal이 없는 port가 routing에서 제외되는 문제 → PG port로 GUI에서 직접 추가하여 문제 해결

### 3-8. Fillercell

![slide54](images/slide54.png)

> **Slide 54** · Fillercell — create_stdcell_fillers, connect_pg_net

![slide55](images/slide55.png)

> **Slide 55** · Fillercell — filler cell 삽입 후 레이아웃

![slide56](images/slide56.png)

> **Slide 56** · Fillercell — check_pg_connectivity, check_lvs, check_legality, check_pg_drc 결과

![slide57](images/slide57.png)

> **Slide 57** · Fillercell — Redundant via, QoR, threshold_voltage_groups, check_routes 결과

## 4. Verification and Result

### 4-1. starRC

![slide58](images/slide58.png)

> **Slide 58** · starRC — BLOCK, NDM_DATABASE, MAPPING_FILE, CORNERS_FILE, SELECTED_CORNERS, SIMULTANEOUS_MULTI_CORNER, NETLIST_FORMAT / FILE, SUMMARY_FILE, STAR_DIRECTORY 설정 항목

### 4-2. PT

![slide59](images/slide59.png)

> **Slide 59** · PT — multi-scenario 실행 명령어 (-num_processes: 4, -max_cores: 2), common_data / specific_data, report_multi_scenario_design

![slide60](images/slide60.png)

> **Slide 60** · PT — update_timing, check_timing, report_analysis_coverage, report_timing, fix_eco_timing -type setup, write_changes 흐름 설명

![slide61](images/slide61.png)

> **Slide 61** · PT — pre fix_eco_timing / fix_eco_drc: report_qor -summary, report_timing, report_constraints -all_violators

![slide62](images/slide62.png)

> **Slide 62** · PT — post fix_eco_timing / fix_eco_drc: report_qor -summary, report_timing, report_constraints -all_violators

---

[← 포트폴리오 메인으로](../README.md)
