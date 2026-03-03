# ⚡ AiData Charging Crawler - 充电桩全自动智能采集系统

[![Python Version](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/)
[![Doris](https://img.shields.io/badge/database-Doris-orange.svg)](https://doris.apache.org/)
[![License](https://img.shields.io/badge/license-Commercial-red.svg)](LICENSE)

**数据就是生产力。本系统为你提供充电桩行业的实时、深度、全维度数据采集方案。**

`AiData` 是一个基于计算机视觉（CV）和安卓自动化技术的充电桩数据抓取引擎。它能够模拟真人操作，在多个主流充电桩 App 中自动完成搜索、详情查看、价格解析及状态监控，并将数据结构化存储至高性能数据库。

---

## 📺 视频展示

[点击观看项目演示视频](https://dsideal.obs.cn-north-1.myhuaweicloud.com/HuangHai/WeiXin/Crawler.mp4)

---

## 🌟 为什么这个项目值 168 元？

在数据即财富的今天，一套成熟的、经过实战检验的垂直行业采集系统，其商业价值远超 168 元。

### 1. 🎓 深度学习价值
通过本项目，你将掌握：
- **工业级爬虫架构**：学习如何构建支持多运营商、异步并发的任务调度系统。
- **视觉驱动数据采集**：掌握在没有 API 的情况下，如何利用 `OpenCV` 与 `OCR` 从 UI 界面精准提取动态电价、桩状态等关键数据。
- **大数据存储实战**：学习如何对接 `Apache Doris` 实现海量行数据的实时写入与多维分析。

### 2. ⚡ 节约大量开发时间
- **现成的适配逻辑**：内置特来电、新电途、艾特吉、驿来特等主流平台的采集适配器，无需重复抓包调试。
- **拿来即用**：完善的日志系统、数据库驱动及任务异常处理机制，稍加修改即可应用于其他行业的数据抓取。

### 3. 🤖 AI 时代的落地先锋
- **高质量语料库**：充电桩实时电价、地理分布数据是 AI 进行能源调度、路径规划分析的一手核心材料。
- **数据驱动决策**：本项目为你提供了从底层采集到顶层分析的完整链路，助你在 AI 能源赛道抢占先机。

---

## 🛠️ 技术栈图谱

| 维度 | 技术实现 | 功能描述 |
| :--- | :--- | :--- |
| **自动化驱动** | UIAutomator2 | 模拟真人点击、滑动、输入、截图 |
| **视觉处理** | OpenCV + EasyOCR | 图标匹配、电价文字精准识别 |
| **后端语言** | Python 3.10+ (Asyncio) | 异步流程控制，提升单机采集效率 |
| **数据存储** | Apache Doris / MySQL | 结构化数据存储，支持多维分析 |
| **大模型集成** | LLM API | 辅助解析复杂文本与逻辑判断 |

---

## 📂 核心代码目录

- [T0_Full.py](file:///d:/dsWork/AiBase/AiData/T0_Full.py) : **全流程启动器**。一键开启四大运营商统一抓取任务。
- [Task/](file:///d:/dsWork/AiBase/AiData/Task) : **任务适配层**。包含各运营商独立的采集逻辑实现（如 `T1_TeLaiDian.py`）。
- [DbKit/Db.py](file:///d:/dsWork/AiBase/AiData/DbKit/Db.py) : **持久化层**。基于 `aiomysql` 封装的异步 Doris/MySQL 驱动。
- [Util/EasyOcrKit.py](file:///d:/dsWork/AiBase/AiData/Util/EasyOcrKit.py) : **视觉识别工具**。优化后的文字识别逻辑，专门针对电价数字进行微调。

---

## 💰 获取方式

**仅需 168 元，即可获得这套工业级数据采集系统的全套源码！**

> ☕ **码农碎碎念：拒绝白嫖**
> 兄弟，这一套系统下来，作者掉的头发能织件毛衣了。为了适配各家 App 的反爬和 UI 变动，那是多少个通宵的伏案苦干。大家都是靠手艺吃饭的，**拒绝白嫖**，是对这份工匠精神最大的认可。168 元，也就是几杯奶茶钱，换来的是一套能直接跑起来生产数据的系统。

1. **购买价值**：
   - 获得充电桩行业全自动采集的整套解决方案。
   - 拥有高性能、可扩展的视觉驱动爬虫框架。
   - 包含异步数据库存储的实战代码。
2. **联系方式**：
   - 👤 联系人：糖豆爸爸
   - 📞 微信：superhuanghai
   - 📧 备注：购买 AiData 项目
   - 🖼️ **扫码添加微信**：
     <img src="https://video.edusoa.com/HuangHai/superhuanghai.jpg" width="200" />

---

## 🚀 快速开始

1. **设备连接**：通过 ADB 连接安卓手机或模拟器。
2. **环境搭建**：安装依赖 `pip install uiautomator2 opencv-python easyocr motor aiomysql`。
3. **一键运行**：直接执行 `python T0_Full.py`。

---

## 📜 免责声明
本项目仅供科研与学习使用。使用者应遵守相关法律法规及运营商的服务条款，严禁用于任何非法用途。

---

**🔥 掌握数据，引领充电行业未来！立即联系购买。**
