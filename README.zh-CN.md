# Awesome Insurance Broker（保险经纪公开资料索引与合规核对空白模板）

[English](README.md) · [中文](README.zh-CN.md) · [更多开源工具](https://tuyujia.com.cn/acan/tools.html#repos)

## 30 秒看懂痛点

保险经纪人做条款比对、内容科普或资料复核时，最容易在高犯错成本场景里踩中三个坑：

1. **只看二手转发不查原文**：引用自媒体截图或过时文章，忘了核对发文机关、文号、生效日期和最新修订版。
2. **不同口径硬做对比**：把示范条款、某版实际产品条款和宣传折页混在一起比较，甚至把“没查到限制”误当成“没有限制”。
3. **无留痕且难纠偏**：对外说明发出去后，一旦监管文件或条款换版，找不到哪些旧句子受影响、该如何留痕更正。

本仓是一套**零依赖、严格合规、零 PII 合成示范**的公开资料核查与客户自查工具箱：包含 1 份官方公开入口索引、1 份核保/理赔高频 20 问零 PII 合规卡与 9 张 Markdown 实用模板，把“查原文 → 建摘录卡 → 同口径对照 → 发布前核对 → 换版更正”固化为可追溯、可交接的标准工作流。

## 核对工作流

```mermaid
flowchart LR
    A["官方公开入口定位 (resources.md · 4 类权威源)"] --> B["逐条建立摘录卡 (templates/source-card.md · 10 字段)"]
    B --> C["多文本同口径对照 (templates/compare-terms.md · 7 维度)"]
    C --> D["发布前合规逐句核对 (templates/review.md · 6 项红线)"]
    D --> E["对外说明或内部归档 (零 PII · 零绝对承诺)"]
    E --> F["条款/政策换版追溯更正 (templates/correction.md · 8 字段)"]
    F --> D
```

## 1 行上手命令

> 零代码依赖：克隆后在**仓库外**新建独立工作目录并复制 4 份空白模板开始填写（切勿向本仓提交已填写记录）：

```sh
git clone https://github.com/lightcoloror/awesome-insurance-broker-oss.git && mkdir -p my-insurance-review && cp awesome-insurance-broker-oss/templates/*.md my-insurance-review/
```

> Windows PowerShell 写法：

```powershell
git clone https://github.com/lightcoloror/awesome-insurance-broker-oss.git; New-Item -ItemType Directory -Force my-insurance-review | Out-Null; Copy-Item awesome-insurance-broker-oss/templates/*.md my-insurance-review/
```

## 仓内资产清单（共 16 个文件）

| 任务目标 | 对应文件 | 结构实数与完成标准 |
| --- | --- | --- |
| 查找官方发布原文 | [resources.md](resources.md) | 收录 **4 个**权威公开入口（国务院政策文件库、国家金融监督管理总局政府信息公开、中国保险行业协会、人身险公开产品资料查询方法），只放官方入口不附正文副本 |
| 留存可回查依据 | [templates/source-card.md](templates/source-card.md) | **10 个**结构化字段 + **3 项**核验勾选（区分发布日期、生效日期、查阅日期与限制反例） |
| 核对两份公开条款 | [templates/compare-terms.md](templates/compare-terms.md) | **7 个**对照维度 + **3 项**防误判勾选（缺失写“未查到”，口径不同只述差异不排序） |
| 发布前逐句合规自查 | [templates/review.md](templates/review.md) | **6 项**发布前红线清单 + **4 列**缺口处置表（删绝对化承诺、分离原文与解释、查 PII） |
| 追踪旧文换版更正 | [templates/correction.md](templates/correction.md) | **8 个**变更字段 + **3 项**回查勾选（旧版/新版/推断分离，更正后重过 `review.md`） |
| 查阅核保理赔高频 20 问与合规红线 | [docs/underwriting-claims-20qa.md](docs/underwriting-claims-20qa.md) | **20 问**常见体况核保/健告/既往症/理赔留证（`SYN-QA-01`–`20`）+ **1 页**违禁词替换卡 |
| 盘点家庭保障需求 | [templates/01-family-protection-needs-inventory.md](templates/01-family-protection-needs-inventory.md) | 合成样本 `SYN-FAM-2027-01`：先授权不收原件，严格区分 `0` 与 `待核` |
| 梳理存量保单目录 | [templates/02-existing-policy-summary-card.md](templates/02-existing-policy-summary-card.md) | 合成样本 `SYN-POL-01`–`04`：三态分计、主附共用保额不重复相加 |
| 整理核保前置既往资料 | [templates/03-pre-underwriting-material-checklist.md](templates/03-pre-underwriting-material-checklist.md) | 合成样本 `SYN-UW-2027-01`：仅整理既有报告，严禁为投保自行补做检查 |
| 记录年度保单复核 | [templates/04-annual-policy-review-record.md](templates/04-annual-policy-review-record.md) | 8 项触发器 + 三路径平权（路径 A「保持原状」列为第一项）+ 5 项换单风险核对 |
| 打印/转发年度自检 1 页表 | [templates/family-annual-checkup-1page.md](templates/family-annual-checkup-1page.md) | 客户版 A4 单页 **12 项**红黄绿自查表（0 保司/产品/PII 栏位） |

## 适用场景与合规红线

- **适用**：保险经纪人、从业研究者及合规复核协作中，对公开政策、行业示范条款与公开产品资料进行可回查摘录、同口径比较与换版留痕。
- **严禁与不适用**：
  1. **零个案结论与产品背书**：本仓不推荐任何保司或产品，不提供核保/理赔个案结论，不做“必赔/稳过”等绝对化承诺。
  2. **零隐私与非公开数据**：严禁向本仓或 PR 提交客户个人信息（PII）、真实保单、体检/病历材料、填写后的表格、截图或内部业务附件。
  3. **原文优先**：检索结果仅用于定位，打不开原文时记为检索线索，暂不据此下结论。

## 许可与作者

本仓采用 [CC BY-SA 4.0](LICENSE) 许可协议；外部链接指向的官方与行业材料各自适用其原权利声明。

作者：[Bingcan (Lucas) Huang](https://tuyujia.com.cn/acan/)（中医背景的保险经纪人，业余用 AI 做工具）· [更多开源工具](https://tuyujia.com.cn/acan/tools.html) · [个人简历](https://tuyujia.com.cn/acan/cv/index.html)
