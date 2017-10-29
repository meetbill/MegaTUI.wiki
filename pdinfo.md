1.查看所有物理磁盘信息
```
/opt/MegaRAID/MegaCli/MegaCli64 -PDList -aALL -nolog

#/opt/MegaRAID/MegaCli/MegaCli64 -PDList -aALL -nolog
Adapter #0
Enclosure Number: 1 
Slot Number: 5 
Device Id: 5 
Sequence Number: 2 
Media Error Count: 0  <<<<表示磁盘可能错误，可能是磁盘有坏道
Other Error Count: 0  <<<<表示磁盘可能存在松动，可能需要重新再插入
Predictive Failure Count: 0 
Last Predictive Failure Event Seq Number: 0 
Raw Size: 140014MB [0x11177328 Sectors] 
Non Coerced Size: 139502MB [0x11077328 Sectors] 
Coerced Size: 139392MB [0x11040000 Sectors] 
Firmware state: 
Hotspare SAS Address(0): 0x5000c50008e5cca9 
SAS Address(1): 0x0 
Inquiry Data: SEAGATE ST3146855SS     S5273LN4Y1X0 .....
```