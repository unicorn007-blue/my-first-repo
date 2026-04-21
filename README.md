# 产线能耗数据管道 (Energy Data Pipeline)

本项目主要用于处理和聚合自动化产线设备的底层能耗数据，并向上层控制系统提供支撑。

## 🛠️ 技术栈
* **SQL:** Trino, Spark SQL (v3.0.3)
* **后端:** Python
* **仿真辅助:** Siemens Plant Simulation (SimTalk)

## ✨ 核心功能
1. 自动读取 `ods_f3_enercon_prod` 等原始数据表。
2. 清洗并聚合为1小时粒度的能源成本快照。
3. 提供防错验证（防错验证）的监控追溯。

## 🚀 如何运行
请确保本地已配置好相关环境，执行主脚本即可开始处理数据。

