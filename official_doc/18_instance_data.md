# AutoDL帮助文档

# 概要[¶](https://www.autodl.com/docs/instance_data/#_1)

> 实例的系统盘与数据盘一般为本地SSD磁盘，少量为云盘，本地数据盘性能好但是无冗余副本，受限于本地磁盘的固有寿命，有概率出现故障，重要的数据请定期备份到[文件存储](https://www.autodl.com/docs/fs/)或本地，AutoDL对于此类本地存储产品不提供可靠性承诺与服务。

## 实例中的数据保留[¶](https://www.autodl.com/docs/instance_data/#_2)

实例中的数据保留规则： 

1. 实例在数据在，开关机以及包年包月到期均不影响数据。但是实例有释放周期，释放规则是**连续**关机15天释放实例，届时实例所有数据将被清空，释放后无法恢复。
2. 其次租用的主机有可租用的截止时间，一般主机上架租期时间为3个月至几年，**如果主机不再出租，主机下架时实例也会被释放**(系统至少提前7天在实例上放显示红色的下架倒计时，您可以在控制台首页开启实例到期/释放预警)。因此请留意主机的租用截止时间，推荐您在控制台首页开启订阅实例释放/到期通知。

![image_20250312144205](https://www.autodl.com/docs/instance_data.assets/image_20250312144205.png)

## ## 重置实例[¶](https://www.autodl.com/docs/instance_data/#_3)

容器实例在重置系统或者更换镜像时，只会清空系统盘数据，数据盘(/root/autodl-tmp)数据不受影响

## 上传下载数据[¶](https://www.autodl.com/docs/instance_data/#_4)

强烈推荐使用云盘进行数据传输，不受本地网络环境影响，传输稳定且快，参考[公网网盘](https://www.autodl.com/docs/netdisk/)

其他上传下载方法：

[上传数据](https://www.autodl.com/docs/scp/)

[下载数据](https://www.autodl.com/docs/down/)

## 公开数据[¶](https://www.autodl.com/docs/instance_data/#_5)

如果您使用了公网网盘传输数据（如上所说阿里云盘、夸克网盘，以及百度网盘），那么可以在网站「共享数据」搜索数据集，然后转存到自己的网盘后通过[AutoPanel](https://www.autodl.com/docs/netdisk/)下载到实例中。同时欢迎共享您的数据给其他用户～

![image_20250312145633](https://www.autodl.com/docs/instance_data.assets/image_20250312145633.png)
