LDInfo

查看所有 RAID 卡的 Virtual Disk 信息

/opt/MegaRAID/MegaCli/ -LDInfo -Lall -aALL -nolog

-LALL 表示查看所有 Virtual Disk，-L0 表示下标为 0 的 Virtual Disk
-aALL 表示所有 RAID ,-a0 表示第一个 RAID 卡，-a1 表示第二个，
```
[root@ xxxx]# /opt/MegaRAID/MegaCli/ -LDInfo -Lall -aALL -nolog                                 

Adapter 0 -- Virtual Drive Information:
Virtual Drive: 0 (Target Id: 0)
Name                :
RAID Level          : Primary-6, Secondary-0, RAID Level Qualifier-3
Size                : 10.908 TB
Sector Size         : 512
Parity Size         : 3.635 TB
State               : Optimal   <<<< 这是正常的状态
Strip Size          : 64 KB
Number Of Drives    : 8         <<<< RAID组包含8块磁盘
Span Depth          : 1         <<<< 深度若是1，RAID 6
Default Cache Policy: WriteThrough, ReadAheadNone, Direct, No Write Cache if Bad BBU
Current Cache Policy: WriteThrough, ReadAheadNone, Direct, No Write Cache if Bad BBU
Default Access Policy: Read/Write
Current Access Policy: Read/Write
Disk Cache Policy   : Disabled
Encryption Type     : None
Is VD Cached: No
```
备注： RAID型号对应表信息如下：
```
RAID Level : Primary-1, Secondary-0, RAID Level Qualifier-0" #代表Raid 1
RAID Level : Primary-0, Secondary-0, RAID Level Qualifier-0" #代表Raid 0
RAID Level : Primary-5, Secondary-0, RAID Level Qualifier-3" #代表Raid 5
RAID Level : Primary-6, Secondary-0, RAID Level Qualifier-3" #代表Raid 6
RAID Level : Primary-1, Secondary-3, RAID Level Qualifier-0" #代表Raid10
```