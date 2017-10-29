## 1 查看所有物理磁盘信息
以下输出的是单块硬盘的信息

/opt/MegaRAID/MegaCli/MegaCli64 -PDList -aALL -nolog
```
#/opt/MegaRAID/MegaCli/MegaCli64 -PDList -aALL -nolog
Enclosure Device ID: 252    <<<<背板 ID
Slot Number: 5              <<<<槽位 ID
Drive's position: DiskGroup: 0, Span: 0, Arm: 4 <<<对应逻辑磁盘 ID
Enclosure position: N/A
Device Id: 13
WWN: 50000397cb7029d0
Sequence Number: 2
Media Error Count: 0        <<<<表示磁盘可能错误，可能是磁盘有坏道
Other Error Count: 0        <<<<表示磁盘可能存在松动，可能需要重新再插入
Predictive Failure Count: 0
Last Predictive Failure Event Seq Number: 0
PD Type: SATA

Raw Size: 1.819 TB [0xe8e088b0 Sectors]
Non Coerced Size: 1.818 TB [0xe8d088b0 Sectors]
Coerced Size: 1.818 TB [0xe8d00000 Sectors]
Sector Size:  512
Logical Sector Size:  512
Physical Sector Size:  512
Firmware state: Online, Spun Up <<<<在线
Commissioned Spare : No
Emergency Spare : No
Device Firmware Level: FJ2D
Shield Counter: 0
Successful diagnostics completion on :  N/A
SAS Address(0): 0x4433221105000000
Connected Port Number: 5(path0) 
Inquiry Data:         57D1K63RFVMCTOSHIBA MG04ACA200N                         FJ2D
FDE Capable: Not Capable
FDE Enable: Disable
Secured: Unsecured
Locked: Unlocked
Needs EKM Attention: No
Foreign State: None 
Device Speed: 6.0Gb/s 
Link Speed: 6.0Gb/s 
Media Type: Hard Disk Device
Drive:  Not Certified
Drive Temperature :28C (82.40 F)
PI Eligibility:  No 
Drive is formatted for PI information:  No
PI: No PI
Drive's NCQ setting : Enabled
Port-0 :
Port status: Active
Port's Linkspeed: 6.0Gb/s 
Drive has flagged a S.M.A.R.T alert : No
```