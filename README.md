# Supermimic-MotrixLab

我们把 Uni-SuperMimic 的 G1 预训练策略迁移到 MotrixLab，用同一批 32 段 BONES-SEED 动作测试了两种足底。

- 七胶囊跑完 **28/32 段（87.5%）**，换成四球后跑完 **29/32 段（90.6%）**。
- 四球让一段后踢跑跑完全程，整体骨盆位置误差（RMSE）从 **37.1 cm** 降到 **33.8 cm**。仍有 3 段提前停下。
- UniLab 用同一份 12k 权重在完整动作库上报告了 **99.73%** 的完成率。要判断迁移影响，还需在 UniLab 上跑同一批 32 段。 [UniLab 历史结果](https://github.com/Motphys/Uni-SuperMimic/blob/main/docs/results_history.md)
