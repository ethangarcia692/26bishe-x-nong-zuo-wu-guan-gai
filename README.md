# 农作物灌溉

> 毕业设计项目 · 26 毕设 · 编号 —

本文设计了一套基于STM32微控制器的农作物精准灌溉系统，旨在实现对盆栽环境的实时监测和智能控制。系统集成了多种传感器，包括环境温湿度、土壤温湿度、光照强度和二氧化碳浓度传感器，通过STM32的精确控制，实现对盆栽环境温湿度、土壤和光照等关键参数的高效调控。此外，系统具备远程监控功能，通过ESP8266WIFI模块与云平台连接，使用户能够随时远程查看和调整盆栽环境。

## 功能概览

| 模块 | 主要内容 |
| --- | --- |
| 服务端 | 业务接口、登录鉴权与数据持久化 |
| 配套资料 | 毕业论文、开题报告、答辩 PPT、源码、数据库脚本与演示视频（本地保存） |

## 技术栈

| 层次 | 技术 |
| --- | --- |
| 后端 / 数据处理 | Python |

## 界面截图

| 电路图 | DOWNLOAD | FAIL |
| :---: | :---: | :---: |
| ![电路图](screenshots/01.png) | ![DOWNLOAD](screenshots/02.bmp) | ![FAIL](screenshots/03.bmp) |

| FINISH | FINISH RESTART | IDLE |
| :---: | :---: | :---: |
| ![FINISH](screenshots/04.bmp) | ![FINISH RESTART](screenshots/05.bmp) | ![IDLE](screenshots/06.bmp) |

| STOP | SYNC |
| :---: | :---: |
| ![STOP](screenshots/07.bmp) | ![SYNC](screenshots/08.bmp) |

## 目录结构

```text
26bishe-x-nong-zuo-wu-guan-gai/
├── README.md                # 项目说明文档
└── screenshots/             # 系统运行截图（8 张）
    ├── 01.png               # 电路图
    ├── 02.bmp               # DOWNLOAD
    ├── 03.bmp               # FAIL
    ├── 04.bmp               # FINISH
    ├── 05.bmp               # FINISH RESTART
    ├── 06.bmp               # IDLE
    ├── 07.bmp               # STOP
    └── 08.bmp               # SYNC
```

## 联系与咨询

需要完整毕业设计资料（源码、论文、答辩 PPT、演示视频）或相关定制开发，欢迎联系微信：**ykw5771323**（添加请备注「毕设」）。

## 说明

- 本仓库仅用于展示项目说明与界面截图，完整的源码、论文、PPT 与演示视频保存在本地资料中，未在此公开。
- 项目资料包括：毕业论文、开题报告、答辩 PPT、项目源码、数据库脚本与演示视频。
