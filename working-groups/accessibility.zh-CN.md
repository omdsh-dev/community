# OMDSH 无障碍工作组

简体中文 | [English](accessibility.md)

- **名称：** OMDSH 无障碍工作组（`accessibility-working-group`）
- **问题与具体产物：** 残障开发者需要能够独立、有效、安全地完成 DSH 的核心任务；DSH 也应帮助所有开发者产出更无障碍的数字内容。工作组维护版本限定的核心修复线、增量式无障碍 companion、可重复测试体系、辅助技术证据矩阵和无障碍创作能力提案。
- **主持人：** `mattheliu`；主持人负责协调工作和记录决策，不因此获得其他控制者所辖仓库的权限。
- **参与项目：** `omdsh-dev/dsh-accessibility`、`omdsh-dev/dsh-accessibility-core`、`omdsh-dev/community`；只有在工作代码确实需要独立信任或发布边界后，才加入 testkit、辅助技术实验室或创作工具仓库。
- **公开任务和异步入口：** [`omdsh-dev/dsh-accessibility`](https://github.com/omdsh-dev/dsh-accessibility/issues) Issues；上游产品反馈使用 [deepseek-harness Discussion #4546](https://github.com/deepseek-ai/deepseek-harness/discussions/4546)。安全事件、行为准则报告、参与者数据、凭据、私人对话和未脱敏研究记录不得进入公开 Issue。
- **会议节奏：** 默认异步；活跃工作确有需要时每两周分诊一次；每月发布一次公开状态更新。除非仓库控制者提前委托决策权，会议结论均为提案。
- **成功指标：** 发布并维护版本化支持矩阵；针对当前上游版本重新审计核心候选；同时运行确定性浏览器门禁和有文档的辅助技术人工场景；收集经过同意和去标识化的真实辅助技术用户证据；默认产品缺陷进入核心修复，不用 DOM 覆盖层掩盖。
- **开始与失效日：** 2026-08-29 开始；依据社区治理试行规则，于 2026-09-28 做首次复审。复审时应明确继续、简化、暂停或续期，并记录新的负责人和日期。
- **所需权限及确认控制者：** `omdsh-dev/accessibility-working-group` Team 对 `dsh-accessibility` 有 `maintain`，对 DSH fork 有 `push`，对 `community` 有 `triage`；确认控制者为 `omdsh-dev`。npm 发布、组织管理、安全入口和私有研究档案继续由既有最小权限控制者负责。
- **冲突或依赖：** DSH 上游变化很快，且当前账号无法使用其公开 Pull Request 入口。任何支持声明都依赖精确的 DSH、浏览器、操作系统、辅助技术、语言和配置版本。自动检查不能认证实际朗读或可用性。
- **归档与交接：** 公开决策、脱敏证据、兼容台账和发布标准保存在 `dsh-accessibility`。确需保留的原始研究数据只能进入专用私有仓库，并受同意、保留期和删除规则控制。工作组失效时移除不再需要的权限，并记录状态和后续负责人。

工作组遵循社区的[治理规则](../GOVERNANCE.zh-CN.md)、[行为准则](../CODE_OF_CONDUCT.zh-CN.md)、[贡献指南](../CONTRIBUTING.zh-CN.md)，以及 `dsh-accessibility` 中项目级的隐私和证据规则。
