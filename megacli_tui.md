## megacli_tui 工具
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
                                                                                                                                                                                                                                                                              
┌────┤ manager ├─────┐ ┌───┤ 请选择 ├───┐ ┌───────────────────────┤ status_raid ├────────────────────────┐                                                                                                                                                                    
│                    │ │               │ │                                                              │                                                                                                                                                                    
│ a)查看状态          │ │ raid 状态      │ │   ED  slot_number   raw_size       firmware_state            │                                                                                                                                                                    
│ b)功能分类2         │ │ 物理磁盘信息    │ │   6       1         3.638tb    unconfigured(good), spun down │                                                                                                                                                                    
│ c)功能分类3         │ │ 虚拟磁盘信息    │ │   6       5         3.638tb    unconfigured(good), spun down │                                                                                                                                                                    
│                    │ │                │ │   6       9         3.638tb    unconfigured(good), spun down │                                                                                                                                                                    
│                    │ │                │ │  252      4        46.565gb      online, spun up             │                                                                                                                                                                    
│                    │ │                │ │  252      6        46.565gb      online, spun up             │                                                                                                                                                                    
│                    │ │                │ │                          ┌──────┐                            │                                                                                                                                                                    
│                    │ │                │ │                          │ 确定 │                            │                                                                                                                                                                    
│                    │ │                │ │                          └──────┘                            │                                                                                                                                                                    
│                    │ │                │ │                                                              │                                                                                                                                                                    
│                    │ │                │ │                                                              │                                                                                                                                                                    
│                    │ │                │ └──────────────────────────────────────────────────────────────┘                                                                                                                                                                    
│                    │ │                │                                                                                                                                                                                                                                     
│                    │ │                │                                                                                                                                                                                                                                     
│                    │ │                │                                                                                                                                                                                                                                     
│    <|->退出<-|>    │ │     <返回>     │                                                                                                                                                                                                                                     
│                    │ │                │                                                                                                                                                                                                                                     
│     [管理利器]      │ └────────────────┘                                                                                                                                                                                                                                     
│                    │                                                                                                                                                                                                                                                        
└────────────────────┘                                                                                                                                                                                                                                                        
                                
```
## 3 python 库

* Megacli python 库-------------------[megalib](https://github.com/BillWang139967/megacli_tui/wiki/megalib)