# Supermimic-MotrixLab

## 第一阶段 · 策略迁移

我们把 Uni-SuperMimic 的 G1 预训练策略迁移到 MotrixLab，用同一批 32 段 BONES-SEED 动作测试了两种足底。

- 七胶囊跑完 **28/32 段（87.5%）**，换成四球后跑完 **29/32 段（90.6%）**。
- 四球让一段后踢跑跑完全程，整体骨盆位置误差（RMSE）从 **37.1 cm** 降到 **33.8 cm**。仍有 3 段提前停下。
- UniLab 用同一份 12k 权重在完整动作库上报告了 **99.73%** 的完成率。要判断迁移影响，还需在 UniLab 上跑同一批 32 段。 [UniLab 历史结果](https://github.com/Motphys/Uni-SuperMimic/blob/main/docs/results_history.md)

## 第二阶段 · 网球挥拍和触球

用同一份 G1 权重和 MotrixLab 四球模型，测试了 12 段由真实网球视频转换的动作，正手和反手各 6 段。

- **动作跟踪**　12 段都跑完了。全身关节角平均偏约 7°，骨盆位置误差约 29 cm（RMSE）。挥拍时，手腕相对身体的典型偏差是正手 7 cm、反手 12 cm。
- **仿真触球**　选一段正手和一段反手，各试 3 次来球。相同来球下，参考动作 6 次都触球，策略 6 次都没触球。挥拍时拍心偏了约 43–49 cm。

动作来源为 Jin Cheng 的 [FiveHundredShot-G1（CC BY-NC 4.0）](https://huggingface.co/datasets/catachiii/FiveHundredShot-G1)，原视频来自 [CalTennis](https://huggingface.co/datasets/demalenk/caltennis)。
