## 在线创建与删除 raid0

<!-- vim-markdown-toc GFM -->
* [1 创建前准备](#1-创建前准备)
* [2 创建 raid0](#2-创建-raid0)
    * [2.1 对外来配置进行处理](#21-对外来配置进行处理)
    * [2.1 创建 Raid0](#21-创建-raid0)
* [3 删除 raid0](#3-删除-raid0)
    * [3.1 删除阵列：](#31-删除阵列)

<!-- vim-markdown-toc -->

## 1 创建前准备

用 MegaCli 做阵列，最重要是就是这三个系数：
```
Adapter #0
Enclosure Device ID: 32
Slot Number: 0
```
分别代表了 -PhysDrv[E0:S0,E1:S1,...] -aN       #物理磁盘的 enclosure 号：slot 号  -a 是阵列卡号

这些参数可以通过下面的命令得到。

查看阵列卡信息
```
$/opt/MegaRAID/MegaCli/MegaCli64 -AdpAllInfo -aALL
```
查看所有物理硬盘状态
```
$/opt/MegaRAID/MegaCli/MegaCli64 -PDList -a0
```
查看逻辑盘详细信息
```
$/opt/MegaRAID/MegaCli/MegaCli64 -LdPdInfo -aALL
```
查看单个盘的详细信息
```
# /opt/MegaRAID/MegaCli/MegaCli64 -pdInfo -PhysDrv[32:3] -aALL
Adapter 0: Device at Enclosure - 32, Slot - 3 is not found.
```

像我新增加的硬盘就是 [32:2]

## 2 创建 raid0


### 2.1 对外来配置进行处理

新插入的磁盘之前做过 raid 的话，需要对外来配置进行处理

这里我的硬盘被标记为“Foreign”外来配置，要清除一下，不然会报下面这个错误：
```
The specified physical disk does not have the appropriate attributes to complete
the requested command.
Exit Code: 0x26
```

扫描外来配置的个数：
```
# /opt/MegaRAID/MegaCli/MegaCli64 -cfgforeign -scan -a0
There are 1 foreign configuration(s) on controller 0.
Exit Code: 0x00
```

清除外来配置：
```
# /opt/MegaRAID/MegaCli/MegaCli64 -cfgforeign -clear -a0
Foreign configuration 0 is cleared on controller 0.
Exit Code: 0x00
```
再次扫描外来配置的个数：
```
# /opt/MegaRAID/MegaCli/MegaCli64 -cfgforeign -scan -a0
There is no foreign configuration on controller 0.
Exit Code: 0x00
```

### 2.1 创建 Raid0
```
#/opt/MegaRAID/MegaCli/MegaCli64 -CfgLdAdd -r0[8:15] WB RA Direct CachedBadBBU -strpsz256 -a0 -Nolog
```
参数 [WT|WB] [NORA|RA|ADRA] [Direct|Cached] [CachedBadBBU|NoCachedBadBBU]

* [WT|WB]
  * WB---WriteBack：进行写操作时，将数据写入RAID卡缓存，并直接返回，RAID卡控制器将在系统负载低或者Cache满了的情况下把数据写 入 硬盘。该设置会大大提升RAID卡写性能，绝大多数的情况下会降低系统IO负载。 数据的可靠性由BBU(Battery Backup Unit)电池 进行保证
  * WT---WriteThrough: 数据写操作不使用缓存，数据直接写入磁盘。RAID卡写性能下降，在大多数情况下该设置会造成系统IO负载上升; 
//个别IBM机器会有此异常，需要注意,如果发现配置此参数，就为要么没电池，要么配置错误,作为异常参数

* [NORA|RA|ADRA] 
  * NORA---ReadAheadNone: 不开启预读。这是默认的设置
  * RA-----ReadAhead: 在读操作时，预先把后面顺序的数据加载入Cache，在顺序读取时，能提高性能，相反会降低随机读的性能。
  * ADRA---ReadAdaptive: 自适应预读，当Cache memory和IO空闲时，采取顺序预读，平衡了连续读性能及随机读的性能，需要消耗一定的计算能力。

## 3 删除 raid0

### 3.1 删除阵列：
```
# /opt/MegaRAID/MegaCli/MegaCli64  -cfglddel  -L0 -a0
```
删除指定的 raid 组 (Target Id: 0) 的 raid 组，可以通过上面的“查看逻辑盘详细信息”得到。

查看硬盘的重建情况：
```
# /opt/MegaRAID/MegaCli/MegaCli64 -PDRbld -ProgDsply -PhysDrv [12:7] -aALL
Device(Encl-12 Slot-7) is not in rebuild process
```
