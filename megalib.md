# megalib

## usage

### 使用MegaCLI类
```
>>> from megalib import MegaCLI, MegaCLIError
>>> cli = MegaCLI()

```
### 获取 adapter 信息
```
>>> cli.adapters()
等同于
/opt/MegaRAID/MegaCli/MegaCli64  -AdpAllInfo -aALL
```
### 获取逻辑组信息
```
>>> cli.logicaldrives()
等同于
/opt/MegaRAID/MegaCli/MegaCli64 -LDInfo -LAll -aAll
```
### 获取物理磁盘信息
```
>>> cli.physicaldrives()
等同于
/opt/MegaRAID/MegaCli/MegaCli64 -PDList -aAll
```