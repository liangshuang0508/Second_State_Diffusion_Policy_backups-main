# 展示提纲（任务5）

## 1) 项目背景与目标（1页）

- 任务目标：在 ManiSkill3 中应用 Diffusion Policy，完成训练、评估、分析和展示。
- 任务拆分：任务2（训练基线）+ 任务3（数据规模）+ 任务4（扰动评估）+ 任务5（最终集成）。

## 2) 方法与流程（1页）

- 数据来源：官方 demo（motionplanning 为主）。
- 训练流程：`train_dp.py`。
- 评估流程：`evaluate_checkpoint.py` + `benchmark_policies.py`。
- 证据流程：曲线、CSV、视频、日志统一管理。

## 3) PickCube 结果（1页）

- 关键结论：已稳定收敛。
- 证据：`final_artifacts/figures/pickcube_training_curves.png`、`final_artifacts/videos/pickcube_baseline.mp4`。
- 建议口播：PickCube 作为稳定 benchmark，用于验证后续改动不会破坏基本能力。

## 4) Peg 结果（1页）

- 关键结论：已跑通且有成功样例，但未稳定收敛。
- 证据：`final_artifacts/figures/peg_training_curves.png`、`final_artifacts/videos/peg_baseline.mp4`、`final_artifacts/peg/eval_confirm.csv`。
- 建议口播：当前 Peg 是可复现 baseline，后续优化空间主要在数据规模与末端阶段稳定性。

## 5) 任务四结果与边界（1页）

- 展示 `benchmark_results/online_full/benchmark_summary.md`。
- 必须强调：当前 policy_input_type 主要是 `state`，视觉扰动结论是流程验证，不是视觉鲁棒性定论。

## 6) 总结与下一步（1页）

- 已完成：完整可复现资产与展示链路。
- 风险点：Peg 未稳定收敛、视觉鲁棒性尚待 image-based policy 验证。
- 下一步：训练 RGB/RGBD policy，补齐正式视觉扰动鲁棒性实验。