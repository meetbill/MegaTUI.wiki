## MegaTui 工具 :+1: 
<!-- vim-markdown-toc GFM -->
* [1 说明](#1-说明)
    * [1.1 支持系统(已测试)](#11-支持系统已测试)
    * [1.2 支持 RAID 卡(已测试)](#12-支持-raid-卡已测试)
* [2 使用](#2-使用)
    * [2.1 下载](#21-下载)
    * [2.2 使用](#22-使用)
        * [2.2.1 查询物理硬盘信息](#221-查询物理硬盘信息)
* [3 Python 库](#3-python-库)

<!-- vim-markdown-toc -->

## 1 说明

需要在机器上安装 MegaCli

### 1.1 支持系统(已测试)

> * CentOS6/7
> * SUSE

### 1.2 支持 RAID 卡(已测试)
> * Nytro megaraid 8100-4i
> * Avago megaraid sas 9361-8i
> * Perc h330 mini

## 2 使用
### 2.1 下载
```
#curl -o megatui.zip https://codeload.github.com/BillWang139967/megacli_tui/zip/master
#unzip megatui.zip
#cd megacli_tui-master
#bash start.sh
```
### 2.2 使用
```
#megatui
```

#### 2.2.1 查询物理硬盘信息

```
 ┌───────────────────────┤ status_raid ├───────────────────────┐
 │                                                             │ 
 │ raidID  VD    ED  slotID   raw_size       firmware_state    │ 
 │   1     1    252    0       1.819tb      online, spun up    │ 
 │   1     0    252    1       1.819tb      online, spun up    │ 
 │   1     0    252    2       1.819tb      online, spun up    │ 
 │   1     0    252    3       1.819tb      online, spun up    │ 
 │   1     0    252    4       1.819tb      online, spun up    │ 
 │   1     0    252    5       1.819tb      online, spun up    │ 
 │   1     -    252    6       1.819tb    hotspare, spun down  │ 
 │   1     -    252    7       1.819tb    hotspare, spun down  │ 
 │                          ┌──────┐                           │ 
 │                          │ 确定 │                           │ 
 │                          └──────┘                           │ 
 │                                                             │ 
 │                                                             │ 
 └─────────────────────────────────────────────────────────────┘ 
```
> * RAIDID ：raid 卡 ID，用于识别服务器的多张 raid 卡
> * VD ：raid 逻辑磁盘组 ID(热备盘时显示为 "-")
> * ED ：硬盘背板 ID
> * SlotID ：硬盘槽位 ID
> * Raw_size ：磁盘大小
> * Firmware_state ：磁盘状态
## 3 Python 库

* Megacli python 库-------------------[Megalib](https://github.com/BillWang139967/megacli_tui/wiki/megalib)
