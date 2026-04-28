# 方法流程图（1页）

```mermaid
flowchart TD
    A[官方数据与环境准备<br/>official_demos + ManiSkill3] --> B[数据读取与预处理<br/>collect_demos.py]
    B --> C[策略训练<br/>train_dp.py]
    C --> D[单模型评估<br/>evaluate_checkpoint.py]
    D --> E[视频录制<br/>record_policy_video.py]
    D --> F[批量评估与汇总<br/>benchmark_policies.py]
    F --> G[结果表与报告<br/>benchmark_results/online_full]
    E --> H[展示素材整理<br/>final_artifacts/videos + figures]
    G --> I[任务5最终整合<br/>final_artifacts/reports]
    H --> I

    C --> C1[PickCube 分支<br/>稳定 baseline]
    C --> C2[Peg 分支<br/>可运行 baseline 未稳定]
    C1 --> D
    C2 --> D
```



## 讲解要点（口播）

- 主链路是“训练 -> 评估 -> 视频 -> 汇总 -> 最终整合”。
- PickCube 与 Peg 共用同一流程，但结论等级不同。
- 任务四在当前 `state` policy 下主要验证流程可运行，不直接等价于视觉鲁棒性结论。

