## 查看 BBU 状态

查看RAID卡电池情况
```
#/opt/MegaRAID/MegaCli/MegaCli64 -AdpBbuCmd -GetBbuStatus -aAll
```
如果返回如下错误那么可能是RAID卡BUU电池有问题或者没有电池保护功能：
```
Adapter 0: Get BBU Status Failed.

FW error description:

  The required hardware component is not present. 

Exit Code: 0x22
```