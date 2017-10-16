## RAID 卡策略更改

下面操作可以通过 `-L数字` 制定特定的虚拟磁盘组 

### 修改 WriteBack
```
#/opt/MegaRAID/MegaCli/MegaCli64 -LDSetProp WB -Lall -aAll
```
### 修改 WriteThrough
```
#/opt/MegaRAID/MegaCli/MegaCli64 -LDSetProp WT -Lall -aAll
```
### 修改 No Write Cache if Bad BBU
```
#/opt/MegaRAID/MegaCli/MegaCli64 -LDSetProp NoCachedBadBBU -Lall -aAll
```
### 修改 Write Cache OK if Bad BBU
```
#/opt/MegaRAID/MegaCli/MegaCli64 -LDSetProp CachedBadBBU -Lall -aAll
```