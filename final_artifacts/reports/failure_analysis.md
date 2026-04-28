# 失败分析（1页）

## 1. 主要失败点

### A. Peg 未稳定收敛（核心风险）

- 现状：`PegInsertionSide-v1` 已有成功 rollout，但 30 episode 口径仍处于 baseline 水平。
- 影响：不能按“稳定收敛模型”对外表述，只能作为可运行基线。

### B. 数据混合后性能下降

- 现状：motionplanning 与 RL replay 直接混合（combined）后，结果未优于 motionplanning-only 基线。
- 影响：说明“更多但分布混杂的数据”不一定带来收益，数据质量与分布一致性更关键。

### C. 视觉扰动结论边界

- 现状：当前主策略输入类型为 `state`，视觉扰动主要作用于渲染/视频侧。
- 影响：任务四结果应作为流程验证，不应直接上升为视觉鲁棒性结论。

## 2. 证据位置

- Peg baseline 评估：`final_artifacts/peg/eval_confirm.csv`
- Peg baseline 视频：`final_artifacts/videos/peg_baseline.mp4`
- Peg combined 尝试：`output_peg_state_combined/`
- 任务四在线评估：`benchmark_results/online_full/benchmark_summary.csv`

## 3. 下一步改进优先级

1. 扩充高质量、同分布的 Peg motionplanning 成功数据并做多 seed 评估。
2. 在不改评估口径前提下对 Peg 做阶段性稳定化（末端动作策略、推理参数）。
3. 训练 `rgb/rgbd` 输入策略，再做正式视觉扰动鲁棒性结论。