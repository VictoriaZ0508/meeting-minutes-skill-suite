# Meeting Minutes Skill Suite｜会议纪要 Skill 工具集

**面向企业运营与客户管理的四个专业会议 Skill：不仅整理会议内容，更重视行动追踪、历史对比及业务闭环。**  
[English](README.md) · 版本 1.0.0

## 下载 V1.0.0

可下载包含完整目录、规则、Schema、模板、测试脚本和自动化配置的源码包，或单独下载任一 Skill 安装包。以下目录及命令以解压后的完整源码包为准。

- [Complete source bundle / 完整源码包](meeting-minutes-skill-suite-v1.0.0.zip)
- [Training Meeting](training-meeting-v1.0.0.zip)
- [AR Follow-up Meeting](ar-follow-up-meeting-v1.0.0.zip)
- [Delivery Meeting](delivery-meeting-v1.0.0.zip)
- [RMA Meeting](rma-meeting-v1.0.0.zip)

## 四个独立 Skill

| Skill | 适用场景 | 核心价值 |
|---|---|---|
| [Training Meeting](training-meeting-v1.0.0.zip) | 系统、SOP/WI、制度、入职、产品、AI/Excel、复盘 | Level 3 完整知识库、操作步骤、FAQ、规则变更 |
| [AR Follow-up Meeting](ar-follow-up-meeting-v1.0.0.zip) | AR 催收、发票、账龄、付款承诺、争议 | 承诺与付款分离、兑现率、延期、争议追踪 |
| [Delivery Meeting](delivery-meeting-v1.0.0.zip) | 客户/生产交期、Backlog、紧急订单、供需协调、订单变更 | CRD/承诺交期、交付缺口、改善、Recovery Plan |
| [RMA Meeting](rma-meeting-v1.0.0.zip) | 投诉、退换货、8D、CAPA、根因、质量风险 | 投诉生命周期跟踪、根因验证、措施有效性、结案证据 |

四个目录独立可安装；一场会议涉及多类内容时，也能复用其他业务模块。核心规则不绑定任何公司或内部系统。

## 输入与输出

- 输入：Teams 自动转录、会议音视频（平台有授权解析能力时）、历史会议纪要及待办事项。
- 输出：标准纪要、待办事项追踪表、Outlook 邮件草稿、历史进展对比、摘要、完整培训知识库。
- 文件：Markdown、Word、Excel、JSON、Outlook 可复制邮件正文。支持中英文/双语；邮件语言可单独指定。缺少平台能力时提供可用的替代结果并明确限制。

Excel 包含 Overview Dashboard、21 项标准字段与生命周期扩展字段、状态下拉、条件格式、日期及比率公式、冻结与筛选、Business Tracker、Progress Comparison、Change Log、Open Issues、Data Dictionary。

## 使用方法

1. 下载仓库，选择想要安装的完整 Skill 目录，例如 `delivery-meeting/`。
2. 将整个目录导入支持 Skill 的 AI 工具；不能只复制 SKILL.md，因为规则、脚本、Schema 和模板都是必要资源。
3. 提供已获授权的会议转录文本及历史文件，指定语言、受众和输出格式即可。
4. 如需本地运行验证、历史合并及原生 Word、Excel 导出，请在获授权的 Python 环境中安装可选依赖：
   ```sh
   cd delivery-meeting
   python -m pip install -r scripts/requirements.txt
   ```

调用示例：
- 「使用 Training Meeting Skill 整理这份系统操作培训转录，生成中文版完整知识库。」
- 「使用 AR Follow-up Meeting Skill，对比本次与上次会议付款承诺及实际到账，生成英文邮件草稿和历史追踪表。」
- 「使用 Delivery Meeting Skill 追踪本次会议及历史交期，识别 CRD 差异和 Recovery Plan，生成内部版。」
- 「使用 RMA Meeting Skill 跟进 8D/CAPA，保留未经验证的根因假设，生成审核后的客户版。」

## 工作流
AI 宿主基于会议原始内容提取信息及溯源 → JSON Schema 验证 → 对照历史快照 → 冲突人工审阅 → 统一数据导出。脚本不调用大模型或第三方转录服务，也不会自动接入企业系统。

```sh
python scripts/meeting_cli.py validate draft.json
python scripts/meeting_cli.py merge draft.json --previous last_snapshot.json --out snapshot.json
python scripts/meeting_cli.py export snapshot.json --out-dir exports/version-2
```

第一次运行无需 --previous。可添加 --config 指定企业配置；详见[结构化数据规范](shared-rules/data-contract.md)及[公共规则](shared-rules/shared-rules.md)。

## 核心机制

- 事实、决策、承诺、建议、待确认信息分离；关键结论保留发言人和时间戳（可用时），AI 建议独立展示。
- 稳定 Action ID，保留原始日期、责任人历史、变更日志、重新打开及事项关系；逾期属性独立；未提及事项不得自动关闭。
- 企业可按[配置示例](config.example.yaml)调整 19 类配置，包括术语、模板、视觉、业务时限、风险阈值、状态、关闭条件、披露权限等。
- 内部版与客户版隔离，客户版仅包含经明确授权的信息；敏感数据、公私目录分离、最小权限与三层执行权限。
- 所有导出从同一 JSON 快照生成。历史快照需要用户提供或授权读取，不依赖某一个 AI 的 Memory。
- 处理用户模板时优先维持布局、品牌和格式；脚本只支持明确插槽/空白标准工作表，其他复杂模板由宿主工具处理。
- 不自动发送邮件、修改 SAP/CRM、批准付款、承诺赔偿或未经证据关闭业务。实际风险判断与外部披露仍需人审。

## 项目说明

`training-meeting/`、`ar-follow-up-meeting/`、`delivery-meeting/`、`rma-meeting/` 为完整可安装目录；公共参考、模板、Schema、平台说明、测试与虚构示例单独维护。参见 [英文 README](README.md) 和 [平台适配](adapters/adapters.md)。

当前为 V1.0.0：已完成本地自动化回归和虚构会议工作流测试，非真实生产数据验收。Codex、Claude Code、WorkBuddy 等不同平台的音视频解析、脚本执行、模板处理能力不同；尚未逐一完成真实平台端到端认证。Word/Excel 文件结构和读取已测试，未验证所有原生 Excel/Outlook 版本的呈现/实时重算。复杂模板、独立邮件语言翻译、脱敏及客户外发须由宿主和人工复核；不保证零泄露。

测试：
```sh
python scripts/check_suite.py
python -m unittest discover -s training-meeting/scripts -p 'test_*.py' -v
```

**公开项目仅含程序、规则与虚构测试，不应上传任何真实业务会议数据。**
