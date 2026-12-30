# Traceformer V2 — MoE Master / Aero Apsis V1

> 大版本 V2 独立仓库（规则：大版本 V2/V3 单独开仓，不并入 V1 `traceformer` 主仓）。
> V2 standalone repository (rule: major versions get their own repo, never merged into V1 `traceformer`).

## 中文

**Traceformer V2** = MoE Master（混合专家：4 专家 top-2，30M 档 72.25M 参数）+ 蓄水池（ParamReservoir / TeachableCore: teach / plan / think / solve）+ 分点堆权重（ProgressiveStacker）+ API/MCP。

- 主仓 / Main repo: https://github.com/Ansel-official/traceformer （V1）
- 论文 / Papers: `docs/42-paper-v1.0.md`（V1）、`59-paper-v1.2.docx`（v1.2）— 见主仓 `docs/`
- 模块：`traceformer/moe_master.py`、`models/moe_master_lm.py`、`reservoir.py`、`progressive.py`、`api.py`、`mcp_bridge.py`、`anti_anthropic.py`
- 文档：`docs/65-aero-apsis-v1.md`、`68-aero-api-mcp.md`、`69-progressive-stacking.md`、`70-anti-anthropic.md`、`62-capability-proof.md`、`71-publish.md`
- 数据：MoeMasterLM 30M（seq1024 60k）bpc **6.662**；大号 Aero Apsis V1（d512）跑到 10–11k 步 · best 7.400（**未完成，不公开结论**）

## English

**Traceformer V2** = MoE Master (4 experts, top-2; 72.25M params at 30M scale) + Param Reservoir (ParamReservoir / TeachableCore: teach / plan / think / solve) + Progressive Stacking (ProgressiveStacker) + HTTP API / MCP.

- Main repo (V1): https://github.com/Ansel-official/traceformer
- Papers: `docs/42-paper-v1.0` (V1), `59-paper-v1.2.docx` (v1.2)
- Modules: `traceformer/moe_master.py`, `models/moe_master_lm.py`, `reservoir.py`, `progressive.py`, `api.py`, `mcp_bridge.py`, `anti_anthropic.py`

## License & Statement

- License: **LTMIT-1.1** (Learn-Trace MIT Anti-Anthropic) — see `LICENSE`
- Copyright: All Rights Reserved © Ansel (Ansel-official)
- Special thanks: DeepSeek and the DeepSeek team
- 声明：全部研发由 Ansel 监督、规划；全部架构与解决方案由 Ansel；训练由 Ansel & DeepSeek；代码由 DeepSeek。
- 仓库规则：大版本（V2/V3）独立开仓；小更新（V1.1/V1.6）并入原仓；PRO/Work 新建仓；模型每个版本/权重全部新开仓；必须填简介（中英文资料 + 非空壳代码 + 主仓/论文链接）。

## 数据 / Data

- 数据汇总（权威）: [docs/60-data-summary.md](docs/60-data-summary.md)
- 总表（数据+论文+仓库）: [docs/72-summary-table.md](docs/72-summary-table.md)
- 能力证明: [docs/62-capability-proof.md](docs/62-capability-proof.md)
- 感知: [docs/48-perception.md](docs/48-perception.md)；记忆 v3 方案: [docs/46-v2-v2pro-memory-v3-plan.md](docs/46-v2-v2pro-memory-v3-plan.md)
- 图表: [docs/board.png](docs/board.png)、[docs/compare.svg](docs/compare.svg)

## 论文 / Papers

- V2 最终版：`docs/59-paper-v1.2.docx`（v1.2）
- V1: [docs/42-paper-v1.0.md](docs/42-paper-v1.0.md)（另有 .pdf / .docx）
