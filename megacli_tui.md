## megacli_tui 工具 :+1: 
<!-- vim-markdown-toc GFM -->
* [1 说明](#1-说明)
    * [1.1 支持系统(已测试)](#11-支持系统已测试)
    * [1.2 支持 raid 卡(已测试)](#12-支持-raid-卡已测试)
* [2 使用](#2-使用)
    * [2.1 下载](#21-下载)
    * [2.2 使用](#22-使用)
        * [2.2.1 查询物理硬盘信息](#221-查询物理硬盘信息)
* [3 python 库](#3-python-库)

<!-- vim-markdown-toc -->

## 1 说明

需要在要是用此工具的机器上安装 megacli

### 1.1 支持系统(已测试)

> * centos6/7
> * suse
### 1.2 支持 raid 卡(已测试)
> * nytro megaraid 8100-4i
> * avago megaraid sas 9361-8i
> * perc h330 mini

## 2 使用
### 2.1 下载
```
#curl -o megatui.zip https://codeload.github.com/BillWang139967/megacli_tui/zip/master
#unzip megatui.zip
#cd megacli_tui-master
#cd tools
#rpm -ivh MegaCli-8.07.14-1.noarch.rpm
#cd ..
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
> * raidID ：raid 卡 ID，用于识别服务器的多张 raid 卡
> * VD ：raid 逻辑磁盘组 ID(热备盘时显示为 "-")
> * ED ：硬盘背板 ID
> * slotID ：硬盘槽位 ID
> * raw_size ：磁盘大小
> * firmware_state ：磁盘状态
## 3 python 库

* Megacli python 库-------------------[megalib](https://github.com/BillWang139967/megacli_tui/wiki/megalib)