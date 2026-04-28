# 结果总表（任务5展示用）


| 任务               | 方法                     | 数据             | checkpoint                                                          | episodes | success     | mean reward | mean steps | 视频                                                                                        |
| ---------------- | ---------------------- | -------------- | ------------------------------------------------------------------- | -------- | ----------- | ----------- | ---------- | ----------------------------------------------------------------------------------------- |
| PickCube         | DP baseline            | motionplanning | `final_artifacts/pickcube/policy_best.pt`                           | 10       | 100%（任务2确认） | 20.41       | 66.2       | `final_artifacts/videos/pickcube_baseline.mp4`                                            |
| PickCube         | Task4 online baseline  | motionplanning | `output_pickcube_state_final/checkpoints/policy_best.pt`            | 10       | 70.0%       | 23.38       | 72.8       | `output_pickcube_analysis/videos/success_seed_0_pickcube_none.mp4`                        |
| PegInsertionSide | DP baseline            | motionplanning | `final_artifacts/peg/policy_best.pt`                                | 30       | 30.0%       | 99.19       | 290.4      | `final_artifacts/videos/peg_baseline.mp4`                                                 |
| PegInsertionSide | Task4 online preview   | motionplanning | `output_peg_state_motionplanning_resume/checkpoints/policy_best.pt` | 30       | 30.0%       | 106.01      | 291.53     | `output_peg_analysis/videos/success_seed_9_peginsertionside_none.mp4`                     |
| PegInsertionSide | Task4 lighting preview | motionplanning | `output_peg_state_motionplanning_resume/checkpoints/policy_best.pt` | 30       | 43.33%      | 98.41       | 265.37     | `output_peg_analysis/videos/success_seed_9_peginsertionside_peg_lighting_low_preview.mp4` |


## 说明

- PickCube 的“100%”来自任务2固定口径确认评估。
- Task4 online 的数值来自 `benchmark_results/online_full/benchmark_summary.csv`，用于在线流程验证，不替代任务2最终结论。
- Peg 当前表述应统一为“可运行 baseline，未稳定收敛”。
- 视觉扰动条目在当前 `state` policy 下属于流程预实验，不应写成正式视觉鲁棒性结论。

