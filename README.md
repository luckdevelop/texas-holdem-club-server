<div align="center">

# ♠️ 德州扑克俱乐部平台 | Texas Hold'em Club Platform|德州源码|H5德州

**面向中文地区为主、兼顾国际化的多俱乐部与联盟架构系统（支持 H5 / iOS / Android / 管理后台）**  
*A modular multi-club and league architecture for Texas Hold'em, designed primarily for Chinese-speaking markets with full English & multi-language support.*

[![Platform](https://img.shields.io/badge/Platform-Club%20System-blue)]()
[![Languages](https://img.shields.io/badge/Languages-15%2B-green)]()
[![Client](https://img.shields.io/badge/Client-H5%20%7C%20iOS%20%7C%20Android-orange)]()
[![Status](https://img.shields.io/badge/Mode-Architecture%20%26%20Cooperation-brightgreen)]()

</div>

> **⚠️ 声明 / Disclaimer**：  
> 本项目介绍仅用于游戏架构学习、系统能力展示及合规技术交流，不包含任何违法违规或资金结算服务，请勿用于任何违反当地法律法规的用途。  
> *This overview is for technical architecture presentation and compliant collaboration inquiries only.*

---

## 🎯 产品定位 / Product Positioning

本系统是一套采用**俱乐部 + 联盟模式**设计的德州扑克平台架构，涵盖客户端（Web/H5、iOS、Android）、游戏核心引擎、业务后台与运营管理后台。重点贴合中文地区社群化、多俱乐部协同与跨区域联盟管理需求，同时内置多语言支持，便于拓展海外市场。

- **核心能力 / Core Highlights**：
  - 俱乐部创建、成员管理与多级权限体系
  - 俱乐部牌桌（6–9 人桌）、SNG / MTT 赛事与跨俱乐部联盟
  - 代理层级统计与分润规则配置
  - 多端覆盖：H5（移动端浏览器/WebView）、iOS、Android 与 Web 管理后台

---

## 🎮 核心功能与玩法 / Features & Game Modes

### 1. 系统功能 / System Features

| 中文功能 | English Feature | 说明 |
| :--- | :--- | :--- |
| 俱乐部创建与品牌配置 | Club creation & branding | 支持独立俱乐部信息与视觉配置 |
| 成员邀请与权限管理 | Member invitation & management | 成员审核、角色分工与状态管理 |
| 多级代理分润统计 | Multi-tier agent commission | 支持多层级关系与比例规则配置 |
| 俱乐部牌桌与赛事 | Club tables & tournaments (SNG/MTT) | 常规桌与多桌/单桌锦标赛模式 |
| 跨俱乐部联盟 | Cross-club leagues | 多俱乐部联合管理与赛事联动 |
| 实时结算与牌谱记录 | Real-time settlement & hand history | 牌局记录查询与数据统计 |
| 防作弊与风控机制 | Anti-cheat & risk control | 异常行为监测与对局安全校验 |
| 多语言与全天候运维 | Multi-language (15+) & 24/7 support | 支持多语种切换与技术支持 |

### 2. 支持玩法 / Supported Game Modes

- **主流与特色玩法**：经典德州扑克、奥马哈、短牌、AOF、大菠萝、SNG、德州牛仔、大厅官方赛事及联盟玩法。
- **多语言支持（15+ 种）**：简体中文 · English · ไทย · Tiếng Việt · Bahasa Indonesia · 日本語 · 한국어 · Bahasa Melayu · Русский · Français · Deutsch · العربية · Español · Português。

---

## 🏗️ 技术架构 / Tech Stack

| 模块 / Module | 技术选型 / Technology |
| :--- | :--- |
| 后端核心（牌局与房间引擎） | C++ |
| 业务与管理服务 | Java Spring Boot |
| 实时通信协议 | WebSocket / TCP |
| 数据存储与缓存 | MySQL + Redis |
| 客户端（H5 / iOS / Android） | Unity |
| 管理后台 | Vue.js + Element UI |

---

## 🎁 交付内容与合作模式 / Deliverables & Cooperation

### 交付范围 / What Is Included
- 完整后端源码 + 运营管理后台 + 俱乐部管理后台
- 客户端工程（H5 / iOS / Android）与分润统计模块
- 部署文档、运维手册及 **1个月**免费技术支持



---

## 📸 产品界面展示 / UI Showcase

<img width="994" height="1648" alt="001" src="https://github.com/user-attachments/assets/dcaebd7f-17cc-4293-a26e-2e106d1838f2" />

<img width="976" height="1646" alt="55555" src="https://github.com/user-attachments/assets/5e17dbb0-82df-4245-ac3f-4380f1c6b605" />

<img width="632" height="1068" alt="004" src="https://github.com/user-attachments/assets/af151831-6432-4df4-95ab-7e24ba004021" />
<img width="621" height="1071" alt="006" src="https://github.com/user-attachments/assets/dcf7fdfd-aa7c-46bb-8515-afbccb2f48a9" />
<img width="607" height="1068" alt="005" src="https://github.com/user-attachments/assets/84119379-7a28-4b19-8ebb-e5f59e503bf9" />
<img width="625" height="1080" alt="003" src="https://github.com/user-attachments/assets/f8769c3c-6c9a-4e9e-9d1f-7befe1b02d34" />



---

## 🤝 沟通



- **Telegram**: `@zengyue94`
邮箱：zengyu072309@gmail.com

---

## ❓ 常见问题 / FAQ

**Q：俱乐部模式与普通房间模式有什么区别？**  
A：俱乐部模式支持独立俱乐部创建、成员管理、内部榜单、代理分润及跨俱乐部联盟，更适合社群化与多组织协同场景。

**Q：单俱乐部会员规模上限是多少？**  
A：无硬性上限，主要取决于服务器配置与并发承载；常规建议单俱乐部控制在 5000 活跃会员以内以获得更佳体验。

**Q：代理分润比例是否支持自定义？**  
A：支持。后台可灵活配置多层级结构与对应比例规则。

**Q：是否支持接入自定义结算或积分体系？**  
A：系统已内置基础积分与账目体系，可根据业务需求对接对应的结算与币种配置。

**Q：交付后提供多久技术支持？**  
A：包含 **1 个月**免费技术支持，期满后可根据需要选择年度技术服务（）。

---

## 📄 版权说明 / License

本项目相关软件与素材受版权保护，**未经书面授权不得擅自复制、商用或分发**。源码、部署资料及测试环境均在签署相应协议后提供。
