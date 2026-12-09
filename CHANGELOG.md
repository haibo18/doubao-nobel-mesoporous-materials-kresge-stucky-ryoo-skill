# Changelog / 变更记录

## 0.1.0 — 2026-12-10 (Asia/Shanghai)

### Added / 新增

- 初始课题仓库：有序介孔材料的表面活性剂/嵌段共聚物模板合成与功能设计——MCM-41、SBA-15 与 CMK-n 介孔碳（化学，Kresge–Stucky–Ryoo）。
- README.md（中文摘要）与 README.en.md（英文摘要，章节逐条对齐）。
- Topic.lean：Lean 4 占位 stub，namespace NobelDaily；开放目标为模板自组装参数—介观有序度—孔径/壁厚的可预测映射，以及纳米浇铸对模板拓扑的保持条件；证明目标以 sorry 标记，无证明对象。
- lakefile.toml、lean-toolchain（leanprover/lean4:v4.37.0-rc1）、.gitignore。
- References 节列出 Kresge 等 1992 Nature（MCM-41，液晶模板机理）、Beck 等 1992 JACS（MCM-41 合成与表征）、Zhao 等 1998 Science（SBA-15 三嵌段共聚物软模板）、Ryoo–Joo–Jun 1999 JPCB（CMK-n 有序介孔碳纳米浇铸）、Ryoo 等 2011 Science（分级纳米孔沸石）、Clarivate 引文桂冠 2014 名单与 Stucky/UCSB、Ryoo/IBS 履历页。

### Notes / 说明

- 「有望获奖」为基于公开热度与影响力的选题判断，不构成获奖预测，不代表原创科研成果。
- 云端无 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过；sorry 不代表已完成证明。

### Added (English)

- Initial topic repository: Ordered mesoporous materials — surfactant / block-copolymer template synthesis and functional design: MCM-41, SBA-15 and CMK-n mesoporous carbons (Chemistry, Kresge–Stucky–Ryoo).
- README.md (Chinese summary) and README.en.md (English summary, section-aligned).
- Topic.lean: Lean 4 placeholder stub, namespace NobelDaily; open targets are the predictive mapping from template self-assembly parameters to mesoscale order, pore size and wall thickness, and the conditions under which nanocasting preserves the template topology; the proof goal is marked sorry, no proof object.
- lakefile.toml, lean-toolchain (leanprover/lean4:v4.37.0-rc1), .gitignore.
- References section lists Kresge et al. 1992 Nature (MCM-41, liquid-crystal template mechanism), Beck et al. 1992 JACS (MCM-41 synthesis and characterization), Zhao et al. 1998 Science (SBA-15 triblock-copolymer soft template), Ryoo–Joo–Jun 1999 JPCB (CMK-n ordered mesoporous carbon nanocasting), Ryoo et al. 2011 Science (hierarchically nanoporous zeolites), the Clarivate 2014 Citation Laureates list, and the Stucky/UCSB and Ryoo/IBS profile pages.

### Notes (English)

- "Likely to be awarded" is a selection judgment based on public visibility and impact; it is not a prize prediction and does not claim original research.
- The cloud runtime has no Lean toolchain or Mathlib cache; lake build passing is not guaranteed, and sorry does not mean a completed proof.
