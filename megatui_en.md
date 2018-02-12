## MegaTui :+1: 
<!-- vim-markdown-toc GFM -->
* [1 Description](#1-description)
    * [1.1 Support system](#11-support-system)
    * [1.2 Support RAID card](#12-support-raid-card)
* [2 Usage](#2-usage)
    * [2.1 Deploy](#21-deploy)
    * [2.2 use](#22-use)
        * [2.2.1 Query physical hard disk information](#221-query-physical-hard-disk-information)
* [3 Other](#3-other)

<!-- vim-markdown-toc -->

## 1 Description

MegaCli needs to be installed on the machine

### 1.1 Support system

> * CentOS6/7
> * SUSE

### 1.2 Support RAID card

> * Nytro megaraid 8100-4i
> * Avago megaraid sas 9361-8i
> * Perc h330 mini

## 2 Usage
### 2.1 Deploy
```
#curl -o megatui.zip https://codeload.github.com/BillWang139967/megacli_tui/zip/master
#unzip megatui.zip
#cd megacli_tui-master
#bash start.sh
```
### 2.2 use
```
#megatui
```

#### 2.2.1 Query physical hard disk information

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
> * RAIDID ：RAID card ID, used to identify multiple RAID card.
> * VD ：RAID logical disk group ID(Hot spare disk shows as "-")
> * ED ：Enclosure_id
> * SlotID ：Slot_number 
> * Raw_size ：Disk size
> * Firmware_state ：Disk status
## 3 Other

* Megacli python lib-------------------[Megalib](https://github.com/BillWang139967/megacli_tui/wiki/megalib)