# newapi-model-kb

模型知识库：为 new-api / newapi-rev 的**模型广场**提供「帮用户选模型」的策展数据——别名映射、质量/速度/价格档位、擅长标签、一句话点评。

## 这是什么

网关站上的模型动辄上百个，用户不知道该选哪个。本仓库维护一份模型知识数据，站点侧每日拉取一次，在模型广场卡片上展示徽标（质量档/速度档/擅长标签）与详情（适用场景、数据日期）。

2026-12-30 快照覆盖 [Artificial Analysis 公开模型目录](https://artificialanalysis.ai/models/releases)的 **570 个系列、834 个模型条目**。每个推理档位单独成条。

- 本次更新使用 [AA Data API](https://artificialanalysis.ai/data-api/docs/reference) 的 `/api/v2/language/models/free`，并按公开详情页核对型号、上下文、模态和开放权重。834 条记录的模型标识和名称均与 API 对应。
- 12 月 API 返回 118 条智力分、143 条至少含一项职业能力分的记录、442 条速度、511 条输入输出价格和 117 条每任务成本。**具体价格以站点自身定价为准**。
- 12 月智力分采用 AA Intelligence Index v5.1，10 月保留分采用 v4.3。比较时请只选同版本的分数。本次 API 的编码和 Agent 分全部为空，已有的 257 条编码分和 167 条 Agent 分保留 10 月日期。
- 每条模型记录均含中英文选用建议。选型前请结合实际任务测试效果。
- **定位**：只做展示参考，**不参与计费、不影响路由**。
- **分发**：GitHub raw / jsDelivr，站点侧无需注册任何外部 API key。

```
https://raw.githubusercontent.com/shirosoralumie648/newapi-model-kb/main/models.json
https://cdn.jsdelivr.net/gh/shirosoralumie648/newapi-model-kb@main/models.json
```

## 档位定义（按当前市场相对水平，非绝对分）

| 维度 | 取值 | 划线规则 |
| --- | --- | --- |
| 质量档 | S / A / B / C | AA 智力指数 ≥50 = S；40–49 = A；30–39 = B；<30 = C |
| 速度档 | fast / normal / slow | 输出速度 ≥200 tok/s 为 fast，≥60 且 <200 为 normal，<60 为 slow |
| 价格档 | budget / mid / premium | AA 每任务成本 ≤$0.5 = budget；$0.5–2 = mid；>$2 = premium |

同一发行版的不同推理档位可能有明显的质量、成本与延迟差异。例如 `claude-opus-5-6` 和 `claude-opus-5-6-low` 各有一条记录。匹配时优先使用完整 `id`，再查 `aliases` 中的系列名或历史名称。

## 数据结构

见 `schema.json`（JSON Schema 2020-12）。关键字段：

- `id`：规范 slug（kebab-case）
- `aliases`：站点上可能出现的各种模型名（点号/横杠变体、带 effort 后缀、带厂前缀），网关用它把自家模型名对上知识条目
- `quality` / `speed` / `price` 的 `as_of` 为快照月份。单项的 `<字段名>_as_of` 优先于所属区块的日期。
- `quality.unrated` 为真时显示「暂无评分」，不参与排名。为兼容 v2，未评分条目保留 C 占位。
- `strengths`：语言中立枚举标签（`coding` `agent` `chinese` `cheap`…），多语言文案由前端 i18n 负责
- `blurb`：一句话点评，`zh`/`en` 双语，其余语言回退 `en`
- `open_weights`：是否开源权重

## 六维能力评分（radar）

`capabilities` 存 AA 的六个**职业能力指数**：财务会计 / 战略运营 / 法律 / 医疗健康 / 工程 / 经济。

- 取值为 AA 原始值（当前量级约 0~65，随版本演进，**前端不要写死上限**）
- AA 约定：模型缺任一依赖评估时该维为 `null`（未测 ≠ 零分）；医疗健康维覆盖模型较少属正常
- 前端雷达图建议按数据集内各维最大值**相对归一化**；任一维缺失的模型不画雷达，显示「数据不全」
- 这六个指数与智力指数**分开版本化**。每条记录的职业能力分只取 `capabilities.as_of` 所示月份。若当月仅有部分维度，缺失项留空，避免同一张雷达图混用两个月份的分数。
- `quality.aa_coding_index` / `aa_agentic_index` 分别为编码分和 Agent 分。
- 新版 [Performance v3](https://artificialanalysis.ai/methodology/performance-benchmarking) 使用均值。`speed.mean_tokens_per_s` 为输出速度，`mean_ttft_seconds` 为首个 token 延迟，`mean_ttfa_seconds` 为首个答案 token 延迟。历史 `median_*` 字段保留原中位数，两种口径应分开展示。
- `price` 的缓存命中/写入与每百万 token 参考价

## 维护流程

1. 按 [AA Data API 文档](https://artificialanalysis.ai/data-api/docs/reference)分页读取 `/api/v2/language/models/free`，使用环境变量 `AA_API_KEY`。从公开目录和详情页核对发行版、变体、上下文、模态和开放权重。
2. 先在临时文件生成快照，核对改名和复用的 slug。保留仍有效的别名和双语点评，更新变动的分数、价格和延迟表述。
3. 验证各系列条目数、唯一 ID 和 `schema.json`，核对 `updated` 与各指标日期，再提交分发。

> 旧版 `scripts/build-aa-kb.py` 会覆盖当前目录下的 `models.json`，日期固定为 2026-10，且仅解析旧版速度字段。请避免用它直接覆盖这份快照。

## 归属与合规

- 本仓库数据整理自 Artificial Analysis 公开数据，使用时必须保留出处标注（AA 要求 attribution，前端展示一条来源链接即可）。
- 本仓库与 Artificial Analysis 无从属关系；如其条款变化导致不能再镜像分数，将降级为「链接引用 + 自整理档位」。
- 本仓库整理后的数据（档位、别名、点评、结构）以 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 发布。
