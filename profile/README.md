<p align="center">
  <img src="https://raw.githubusercontent.com/Veciscend/.github/main/profile/org-icon.png" alt="Veciscend" width="200">
</p>

本仓库为 Veciscend（矢量上行）在 GitHub 上的官方组织主页，汇总公司维护的开发工具、技术组件与开源项目。

组织下的仓库分为两类：

- **源码可见的授权仓库**，源码完整公开，使用前需接受对应的 Veciscend 授权协议。
- **开源仓库**，公开可访问，按各自的开源许可证发布。

若某个仓库的授权状态不明确，请按授权受限处理，并在使用前联系我们。

---

# 授权源码仓库

Veciscend 的授权仓库覆盖从固件开发到云端服务的完整工程链路，包含嵌入式开发工具包、桌面工程环境、模型训练平台与云边端服务。

获取授权仓库访问权限需先联系我们签订授权协议。完成后可在以下位置找到对应仓库：

- [VeciscendEDK](https://github.com/Veciscend/VeciscendEDK) — 开发工具包，C++ 框架 / 平台适配 / Rust CLI / Go 与 Python 构建期工具
- [VeciscendEDKStudio](https://github.com/Veciscend/VeciscendEDKStudio) — 桌面工程环境，Tauri + TypeScript + Rust，工程视图与编辑器适配
- [VeciscendWakeNetTrainer](https://github.com/Veciscend/VeciscendWakeNetTrainer) — 模型训练平台，WinUI 3 桌面客户端 + Rust / Python 训练流水线
- [VeyServer](https://github.com/Veciscend/VeyServer) — 云边端服务，VeyConsole / VeyCloud / VeyEdge / VeyProto

请注意：

- 授权仓库在 GitHub 上以 `veciscend-license` 主题标注，仓库内含 `LICENSE` 文件。
- 对授权仓库的贡献同样受对应的 Veciscend 授权协议约束。
- 第三方组件继续适用其原始许可证，第三方目录下的 `LICENSE` 优先。

### 授权类型

| 授权类型 | 获取方式 | 权限范围 |
| --- | --- | --- |
| 评估授权 | 默认免费 | 克隆、阅读源码，非生产环境编译验证，限 2 台开发设备，90 天后需删除副本 |
| 商业授权 | 联系我们购买 | 源码使用权、修改权、产品集成与分发权、内部复制权、技术支持与升级 |

授权范围（产品线、部署规模、期限、是否可向最终客户转授权）以订单与合同为准。

---

# 开源仓库

本组织下的开源仓库以 `open-source` 主题标注，各自适用其开源许可证（MIT、Apache 2.0 等）。

这些仓库**不需要**接受 Veciscend 授权协议，也不需要加入 `Veciscend` GitHub 组织。

| 仓库 | 技术栈 | 说明 |
| --- | --- | --- |
| [VeciscendCenterRepository](https://github.com/Veciscend/VeciscendCenterRepository) | Go / Python | 中心仓库：第三方组件、插件、模板、示例、配置片段与信号定义的单一分发源 |
| [vscode-veciscend-language-support](https://github.com/Veciscend/vscode-veciscend-language-support) | TypeScript | VS Code / Cursor 扩展，为 `.vconfig`、`.vproject`、`.vegroot`、`.vtree`、`.vlib` 提供高亮、补全、跳转、诊断与格式化 |

**我们欢迎向开源仓库提交贡献。** 每个仓库的 CONTRIBUTING.md 说明贡献的具体方式与流程。

提交前请先阅读目标仓库的许可证、贡献指南、行为准则与安全策略。

---

# 业务方向

Veciscend 的产品与技术服务面向智能终端设备的技术栈，当前展开的业务方向包括：

| 方向 | 对应仓库 |
| --- | --- |
| 终端固件与设备开发工具链 | `VeciscendEDK`、`VeciscendEDKStudio` |
| 语音与音频模型的训练与部署 | `VeciscendWakeNetTrainer` |
| 云边端协同的语音链路服务 | `VeyServer` |
| 工程资产分发与开发者工具 | `VeciscendCenterRepository`、`vscode-veciscend-language-support` |

业务方向随产品规划持续调整，以各仓库自身文档为准。

---

# 支持开源

除维护上述仓库外，Veciscend 也参与更广泛的开源生态。引擎内置的 ESP-IDF、LVGL、ESP-ADF 与 ESP-SR 组件保留原始许可证，并由[中心仓库](https://github.com/Veciscend/VeciscendCenterRepository)同步分发。

---

# 行为准则

本准则说明我们对参与本组织开源项目与社区的成员的行为预期，以及违反准则时对应的处理方式。

### 应当遵守的行为

- 以真实、主动的方式参与社区，这对社区的长期健康有益。
- 在言行中保持体谅、尊重与同理心，承认每个人所处的学习阶段不同。
- 不发表贬低、歧视或骚扰他人的言论与行为。
- 对事不对人的分歧可以存在，抬杠与挑衅不在此列。

### 不应出现的行为

- 不对他人发出暴力威胁，不使用暴力语言。
- 不发表带有性别、种族、性取向、残疾等歧视性质的玩笑，也不使用这类语言。
- 不发布或展示色情、暴力内容。
- 不发布或威胁发布他人的个人身份信息。
- 不进行人身攻击。
- 不进行性骚扰，包括性暗示的评论、玩笑与言语挑逗。
- 不宣扬或鼓励上述任何行为。

### 举报方式

如有人在社区中行为不当，且不接受提醒或你不便当面指出，请通过 codeofconduct@veciscend.com 联系我们。

### 违反准则的后果

社区不容忍任何不当行为。被要求停止后应立即停止。视情节，我们可采取认为必要的处理措施，包括但不限于警告、限时禁言与永久移出社区，且不另行通知。

---

# 安全漏洞上报

若你发现了安全漏洞，请按目标仓库 `SECURITY.md` 中的说明上报，或联系 [security@veciscend.com](mailto:security@veciscend.com)。

---

# 了解更多

- [Veciscend EDK](https://github.com/Veciscend/VeciscendEDK)
- [Veciscend EDK Studio](https://github.com/Veciscend/VeciscendEDKStudio)
- [中心仓库](https://github.com/Veciscend/VeciscendCenterRepository)
- [Vey Server](https://github.com/Veciscend/VeyServer)
- [WakeNet Trainer](https://github.com/Veciscend/VeciscendWakeNetTrainer)
- [语言服务扩展](https://github.com/Veciscend/vscode-veciscend-language-support)
