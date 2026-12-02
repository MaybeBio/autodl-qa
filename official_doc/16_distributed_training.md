# AutoDL帮助文档

# 多机多卡并行[¶](https://www.autodl.com/docs/distributed_training/#_1)

> 考虑到除了A100等以外的GPU没有IB网络和NVLink硬件支持，多机并行不如单机并行效率，**因此不再支持开通内网IP进行多机多卡并行**

如果您的计算需求在单机多卡的情况下可以满足，那么首推单机多卡并行（多机并行网络开销大，并行效率远低于单机多卡），单机多卡在同一实例中租用多卡即可，已经开机的实例关机后升降配置即可更改GPU数量，参考[升降配置](https://www.autodl.com/docs/update_config/)。
