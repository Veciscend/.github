<div align="center">

<img src="./org-icon.png" alt="Veciscend Logo" width="160" height="160" />

# Veciscend（矢量上行）

**嵌入式语音产品的工具链与云服务集合**

| | |
| --- | --- |
| 引擎 | [VeciscendEDK](https://github.com/Veciscend/VeciscendEDK) |
| 编辑器 | [VeciscendEDKStudio](https://github.com/Veciscend/VeciscendEDKStudio) |
| 中心仓库 | [VeciscendCenterRepository](https://github.com/Veciscend/VeciscendCenterRepository) |
| 云服务 | [VeyServer](https://github.com/Veciscend/VeyServer) |
| 训练平台 | [VeciscendWakeNetTrainer](https://github.com/Veciscend/VeciscendWakeNetTrainer) |
| 语言服务 | [vscode-veciscend-language-support](https://github.com/Veciscend/vscode-veciscend-language-support) |

</div>

---

## 目录

- [组织简介](#组织简介)
- [仓库分类](#仓库分类)
- [开源仓库与授权仓库](#开源仓库与授权仓库)
- [获取授权](#获取授权)
- [参与贡献](#参与贡献)
- [行为准则](#行为准则)
- [安全漏洞上报](#安全漏洞上报)
- [了解更多](#了解更多)

---

## 组织简介

Veciscend 是一套面向嵌入式语音产品的完整工具链，覆盖固件引擎、桌面编辑器、资产分发、
云端语音服务与唤醒词训练平台。

本组织托管上述仓库。仓库分为两类：

| 类型 | 说明 |
| --- | --- |
| 源码可见的商业授权仓库 | 完整源码可见，使用需接受对应的商业授权协议 |
| 开源仓库 | 公开可访问，按各自的开源许可证发布 |

若某个仓库的授权状态不明确，按授权受限处理，请先联系我们再使用。

## 仓库分类

### 引擎与工具链

| 仓库 | 技术栈 | 说明 |
| --- | --- | --- |
| `VeciscendEDK` | C++ / Rust / Go / Python | 嵌入式开发工具包。C++ 框架、ESP32-S3 平台适配、配置体系、构建期代码生成与 CLI 工具链 |
| `VeciscendEDKStudio` | TypeScript / Tauri / Rust | 桌面编辑器。Windows 桌面端工程视图、Monaco 编辑器适配、串口后端与项目管理 |
| `vscode-veciscend-language-support` | TypeScript | VS Code / Cursor 扩展。为 `.vconfig`、`.vproject`、`.vegroot`、`.vtree`、`.vlib` 提供高亮、补全、跳转、诊断与格式化 |

### 资产与基础设施

| 仓库 | 技术栈 | 说明 |
| --- | --- | --- |
| `VeciscendCenterRepository` | Go / Python | 中心仓库。第三方组件、插件、模板、示例、配置片段与信号定义的单一分发源 |
| `VeyServer` | Go / React | 云边端语音链路服务。`VeyConsole` 控制台、`VeyCloud` 云端 BFF、`VeyEdge` 边缘网关、`VeyProto` 协议包 |
| `VeciscendWakeNetTrainer` | Rust / Python | 唤醒词与命令词训练平台。WinUI 3 桌面客户端 + 训练流水线工具链 |

### 开发者文档

`VeciscendEDK-Dev` 承载 Veciscend 开发者门户站点，包含文档站点前端、后端服务与
文档内容源文件。该仓库以内部同步方式维护。

## 开源仓库与授权仓库

- 授权仓库在 GitHub 上以 `veciscend-license` 主题标注，仓库内含 `LICENSE` 文件，
  使用前需接受对应协议。
- 开源仓库以 `open-source` 主题标注，各自适用其目录或根目录下的开源许可证
  （MIT、Apache-2.0 等），不需要接受 Veciscend 商业授权协议。
- ESP-IDF、LVGL、ESP-ADF 等第三方组件继续适用其原始许可证，第三方目录下的
  `LICENSE` 优先于本组织的授权协议。

各仓库的具体授权条款以其 `LICENSE` 为准。

## 获取授权

授权仓库采用源码可见 + 商业授权的双轨模式：

| 授权类型 | 获取方式 | 权限范围 |
| --- | --- | --- |
| 评估授权 | 默认免费 | 克隆、阅读源码，非生产环境编译验证，限 2 台开发设备，90 天后需删除副本 |
| 商业授权 | 联系我们购买 | 源码使用权、修改权、产品集成与分发权、内部复制权、技术支持与升级 |

要点：

- 购买商业授权后获得完整源码与可复现的构建脚本，可自由修改并集成进自有产品。
- 授权源码不得作为独立产品对外销售，也不得公开到公开代码托管平台。
- 授权范围（产品线、部署规模、期限、是否可向最终客户转授权）以订单与合同为准。

## 参与贡献

- 开源仓库接受贡献。每个仓库的 `CONTRIBUTING.md` 说明具体的贡献方式与流程。
- 提交前请先阅读目标仓库的 `LICENSE`、贡献指南、行为准则与安全策略。
- 授权仓库的贡献同样受对应商业授权协议约束。
- 提交信息遵循 Conventional Commits 规范。

## 行为准则

本准则适用于本组织的全部仓库与社区空间。

### 期望的行为

- 以真实、主动的方式参与社区，这对社区的长期健康有益。
- 在言行中保持体谅、尊重与同理心，承认每个人所处的学习阶段不同。
- 不发表贬低、歧视或骚扰他人的言论与行为。
- 对事不对人的分歧可以存在，抬杠与挑衅不在此列。

### 禁止的行为

- 不对他人发出暴力威胁，不使用暴力语言。
- 不发表或传播带有性别、种族、性取向、残疾等歧视性质的内容与玩笑。
- 不发布或传播色情、暴力内容。
- 不发布或威胁发布他人的个人身份信息。
- 不进行人身攻击。
- 不进行性骚扰，包括性暗示的评论、玩笑与言语挑逗。
- 不宣扬或鼓励上述任何行为。

### 举报方式

如有人在社区中行为不当且不接受提醒，请联系我们。所有举报都会被审慎处理。

### 后果

社区中不容忍不当行为。被要求停止后应立即停止。视情节，组织可能采取任何必要措施，
包括但不限于警告、限时禁言与永久移除，且不另行通知。

## 安全漏洞上报

若你发现了安全漏洞，请按目标仓库 `SECURITY.md` 中的说明上报，或联系
`security@veciscend.com`。

请不要在公开 Issue 中披露漏洞细节。请尽量提供复现步骤、受影响版本与影响范围。

## 了解更多

| 主题 | 位置 |
| --- | --- |
| 引擎文档与示例 | `VeciscendEDK/README.md`、`VeciscendEDK/Example/` |
| 资产规范与消费协议 | `VeciscendCenterRepository/README.md` |
| 云服务部署 | `VeyServer/README.md` |
| 训练平台安装 | `VeciscendWakeNetTrainer/README.md` |
| 扩展开发 | `vscode-veciscend-language-support/README.md` |

---

<div align="center">

Copyright (c) 2026 Veciscend. 保留所有权利。

</div>
