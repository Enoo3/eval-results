# eval-results

## Terminal-Bench 2.0 · Harbor 评测结果

本仓库收录两个批次，各含 10 道题的一次尝试。点击批次可按题查看逐步轨迹和评分。

| Agent | 批次 | 通过任务 | 通过测试项 |
|---|---|---:|---:|
| Codex | [external-ten-03](runs/codex/external-ten-03/README.md) | 5/10 | 23/34 |
| DFCode | [baseline](runs/dfcode/baseline/README.md) | 4/10 | 22/34 |

**轨迹如何阅读**：`trajectory.jsonl` 是公开事件视图，不是原始对话。`line` 是原日志的行号，同一次尝试内相同的 `item` 标识相同事件项。保留事件顺序、工具类型、执行状态、可识别的首个命令名、退出码和输出长度。未公开消息正文、命令参数、补丁、工具输出正文或环境配置；非 JSON 文本只保留其位置和字节数。原始日志留在服务器。

**评分口径**：任务通过按 verifier 的 `reward=1` 统计；通过测试项按 CTRF 的逐项状态统计。每道题的 `result.json` 是评分摘要，包含原始轨迹的 SHA-256 以便核对。
