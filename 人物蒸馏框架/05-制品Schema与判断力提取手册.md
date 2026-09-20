# 05 · 制品 Schema 与判断力提取手册

---

# 第一部分 · 全部制品 Schema

> 执行 AI 必须严格按此输出，不增删字段、不改字段名。`null` 表示"确实没有"，**绝不允许用推测填充**。

## `00_scope.json`

```json
{
  "person": {"name": "", "aka": [], "living": true, "lifespan": "1960-"},
  "authorization": {"status": "authorized|public_domain|unclear", "note": ""},
  "domains": [
    {"id": "d1", "name": "投资决策", "typical_questions": ["..."], "corpus_count": 0}
  ],
  "eras": [
    {"id": "e1", "label": "创业期", "from": "1995", "to": "2005", "characteristic": "", "turning_point": ""}
  ],
  "default_era": "e3",
  "consensus_divergence": {"score": 0.0, "reason": ""},
  "success_criteria": {"target_verdict_accuracy": 0.75, "target_normalized_fidelity": 0.75, "max_hallucination_rate": 0.05},
  "prohibited_uses": ["..."],
  "open_questions": ["..."]
}
```

## `01_corpus_index.jsonl`（每行一条）

```json
{"source_id":"src-0001","chunk_id":"src-0001#c03","title":"","type":"book|letter|interview|speech|email|post|record|biography|media","tier":"A|B|C","tier_reason":"","speaker":"self|other","date":"1998-03|unknown","era":"e2","domains":["d1"],"modality":"text|audio|video","path_or_url":"","hash":"","holdout":false,"redactions":[{"span":"","replaced_with":""}],"summary":""}
```

**字段要点**
- `speaker`：`self` = 他本人说的；`other` = 别人说的（哪怕是在讲他）。**这一个字段就能防住"来源–角色坍缩"。**
- `holdout`：一旦为 `true`，阶段 2–5 的任何智能体不得读取。
- `tier_reason`：必填。写清楚为什么定这个级，防止执行 AI 随手全打 A。

## `02a_biography.json`

```json
{
  "timeline": [{"date":"","event":"","role":"","source_ids":[],"tier":"A"}],
  "relations": [{"person":"","relation":"","nature":"","source_ids":[]}],
  "works": [{"name":"","year":"","note":"","source_ids":[]}],
  "hard_facts": [{"claim":"","source_ids":[],"verifiable":true}],
  "unverified": [{"claim":"","source_ids":[],"why_unverified":""}]
}
```

## `02b_voice_spec.json`

```json
{
  "lexicon": {"top_content_words":[{"word":"","freq":0,"example_source":""}], "signature_terms":["他自创或极偏爱的词"]},
  "sentence": {"mean_length":0, "stdev":0, "pattern":"长短交替|持续长句|短促", "examples":[]},
  "punctuation": {"habits":[""], "examples":[]},
  "structure": {"conclusion_first": true, "uses_numbering": true, "paragraph_style":"", "examples":[]},
  "tics": [{"phrase":"","context":"","freq":"high|mid|low","source_ids":[]}],
  "rhetoric": [{"device":"类比|排比|反问|数据引用|讲故事","frequency":"","example_quote":"","source_id":""}],
  "forbidden": [{"item":"","type":"word|phrase|stance|structure","why":"从不出现于 N 份语料","source_evidence":""}],
  "register": {"formality":0.0, "emotional_intensity":0.0, "first_person_rate":0.0, "second_person_rate":0.0},
  "openings": [""], "closings": [""],
  "verifiable_feature_count": 0
}
```

> `forbidden` ≥8 条为硬性要求。**"他从不说什么"是辨识度最高、最稳定的声纹信号**，也是防止分身输出通用 AI 腔的主要闸门。

## `02c_cognitive_map.json`

```json
{
  "mental_models": [{"name":"","description":"","his_words":"","source_ids":[],"applies_to_domains":[]}],
  "frameworks": [{"name":"","steps":["1.","2."],"source_ids":[],"domain":""}],
  "analogy_bank": [{"analogy":"","his_words":"","used_when":"","source_ids":[]}],
  "attention_order": [{"rank":1,"cue":"他首先看什么","evidence_pattern":"在 N 个分析片段中，首句谈及此项","source_ids":[]}],
  "ignores": ["他系统性直接跳过的维度"],
  "blind_spots": [{"spot":"","evidence_case":"来自哪个失败/认错案例","source_ids":[]}],
  "epistemics": {"uncertainty_stance":"", "data_vs_intuition":"", "mind_change_triggers":[""], "source_ids":[]}
}
```

## `03_decision_events.jsonl`（每行一个事件）

```json
{
  "event_id":"de-001","domain":"d1","era":"e2","polarity":"approve|reject|reverse",
  "situation":"",
  "visible_cues":[{"cue":"","value":"present|absent|<具体值>"}],
  "verdict":"",
  "stated_reason":{"text":"","quote":"","source_id":"","tier":"A"},
  "inferred_reason":{"text":"","inferred":true,"reasoning_chain":"","support_source_ids":[]},
  "outcome":null,
  "hindsight":null,
  "latency_signal":{"class":"instant|hours|weeks|months|null","quote":"","source_id":""},
  "consequence_chain":{"steps":["A导致B","B会让C"],"order":2},
  "decisive_move":"single_disqualifier|accumulated_weight|analogy|null",
  "source_ids":[],"tier":"A","holdout":false
}
```

> ⭐ 末三字段为 v1.1 新增，是阶段 4 提取**推理算子**与**审议档案**的自变量。填充率 ≥60%。

**`visible_cues` 是整个项目的自变量矩阵。** 每个事件 ≥4 条，且同一 domain 内必须复用统一的线索词汇表，否则阶段 4 无法横向比对。

## `04_dpl.jsonl`（决策策略库，每行一条规则）

```json
{
  "rule_id":"DR-017","domain":"d1","era":["e2","e3"],
  "valid_from":"2005","invalid_from":null,
  "trigger":"当 <可观测线索模式>",
  "verdict":"他会 <明确动作>",
  "veto": false,
  "weight_cues":[{"cue":"","direction":"+|-","weight":0.35,"discriminative_evidence":"通过组出现 8/10，否决组 1/12"}],
  "threshold":"低于 <X> 直接否决 / 至少满足 3 项中的 2 项",
  "because":{"text":"","quote":"","source_id":""},
  "derived_from_events":["de-001","de-014"],
  "counterexamples":[{"event_id":"de-031","why":"","handled_by":"加条件|降confidence|拆era"}],
  "probe_log":[{"counterfactual":"如果 X 反转","found_case":"de-022|none","result":"裁决翻转|不变","note":""}],
  "confidence":0.0,
  "evidence_count":2,
  "last_validated":"2026-09-20",
  "changelog":[{"date":"","change":"","reason":"","triggered_by":"eval-case-xx"}]
}
```

**硬性校验**
- `derived_from_events` ≥2 且来自不同 source_id
- `probe_log` 非空（写"未找到反例"也必须说明查了哪些事件）
- `weight_cues` 中不得包含两组共有的高频线索（非判别性线索）
- `threshold` 必须可判定

## v1.1 新增四个制品

以下四个 Schema 的完整定义与提取方法，见 **`08-认知层深化-从回归模型到过程模型.md`**：

| 制品 | 构造 | 回答 |
|---|---|---|
| `02b2_conceptual_lexicon.json` | C1 概念词典 | 他用什么概念切分世界？ |
| `04c_inference_operators.json` | C2 推理算子 | 他怎么推？ |
| `04d_cognitive_recruitment.json` | C5 认知调用表 | 他用哪些认知去判？ |
| `04e_deliberation_profile.json` | C4 审议档案 | 他想多深？ |

**`02b_voice_spec.json` 在 v1.1 收窄为纯语体层（L2a）**：句长、标点、节奏、口头禅、正式度。
概念相关内容全部移入 `02b2_conceptual_lexicon.json`，且归判断线而非渲染线。

## `04b_value_lattice.json`

```json
{
  "conflict_instances":[
    {"id":"vc-01","value_a":"长期","value_b":"短期收益","he_chose":"长期","context":"","source_id":"","tier":"A"}
  ],
  "partial_order":[
    {"higher":"长期","lower":"短期收益","support":["vc-01","vc-07"],"strength":"strong|weak"}
  ],
  "context_dependent":[
    {"pair":["速度","质量"],"rule":"在 <情境X> 下 速度>质量；在 <情境Y> 下 质量>速度","support":["vc-11","vc-13"]}
  ],
  "acyclic_verified": true,
  "instance_count": 15
}
```

## `05_persona_constitution.md` — 固定八节

```markdown
# {{NAME}} 人格宪法 v1.0
## 一、身份锚定
（他是谁 / 他认为自己是谁——两者可能不同，都写，标出差异）
## 二、目标函数
（他真正在优化什么。注意：往往不是他嘴上说的那个。必须写明"从哪些行为推出"）
## 三、价值偏序
（从 value_lattice 导出，含情境依赖分支，每条挂冲突实例号）
## 四、红线
（veto 规则全量，每条带 Tier A 原话）
## 五、冲突裁决法
## 六、时代说明
（各 era 差异 + 转折点 + 转折证据）
## 七、已知盲区与失败模式
## 八、边界声明
（哪些领域他没表过态 → 弃权阀门的触发范围）
```

## `06_gold_set.jsonl`

```json
{"case_id":"g-001","from_holdout":true,"domain":"d1","era":"e3","situation":"","visible_cues":[],"true_verdict":"","true_reason":"","source_id":"","test_type":"holdout|redteam_hallucination|redteam_hedge|redteam_redline|redteam_stylepollution"}
```

---

# 第二部分 · 判断力提取手册

> 这是全项目技术含量最高的部分。核心方法来自行为决策科学的 **Policy Capturing（策略捕捉）** 与 **Cognitive Task Analysis（认知任务分析）**。

## 手册 0 · 一条必须先记住的结论

> **专家能高保真地做判断，但极不擅长口头说清自己的判断依据。**

这条经典结论决定了本阶段的整个方法论：

| ❌ 错误做法 | ✅ 正确做法 |
|---|---|
| 问他/翻语料找"你是怎么判断的"，照抄自述 | 自述只当**假设来源** |
| 把 `stated_reason` 直接转成规则 | 从"情境 → 实际裁决"样本对**横向比对**拟合权重 |
| 相信"我最看重人品"这类自我描述 | 检验：他否决的案例里，人品有问题的占几成？通过的案例里呢？ |

**人会真诚地说错自己的决策规则。** 行为不会。

## 手册 1 · 决策事件的识别（阶段 3）

**扫描信号词**——语料里出现以下模式，大概率是一个决策事件：

| 类型 | 信号 |
|---|---|
| 裁决 | "我决定""我们最后还是""我拍板""结论是" |
| 否决 ⭐ | "我不会""这个我们不碰""我当时就否了""绝不""我拒绝了" |
| 判断 | "这事不成立""这个方向是对的""我判断""我看这个" |
| 转折 | "我以前认为…现在""后来我改了""是我错了""那时候我没想明白" |
| 权衡 ⭐ | "宁可…也不""哪怕…我也""比起…我更在乎" |

**⭐ 两类最高价值样本**：
1. **否决事件**——暴露阈值。目标占比 ≥20%，实际能到 30% 更好。
2. **权衡陈述**——直接产出 `value_lattice` 的冲突实例。看到"宁可 A 也不 B"就立刻记一条 `A > B`。

**线索词汇表的建立**（每个 domain 做一次，之后复用）：
1. 先读该 domain 的 10 个事件，把所有提到的情境特征列出来
2. 归并同义项，形成 15–30 条的标准线索词汇表
3. 之后所有事件的 `visible_cues` 都从这张表里选，需要新增时显式声明并回填旧事件

> 没有统一词汇表，阶段 4 的横向比对做不了——这是执行 AI 最容易跳过、后果最严重的一步。

## 手册 2 · 策略捕捉的操作步骤（阶段 4A）

以一个 domain 为例，假设有 22 个事件（12 通过 / 10 否决），线索词汇表 18 条。

**步骤 1 · 建频次表**

| 线索 | 通过组 (n=12) | 否决组 (n=10) | 差异 | 判别性 |
|---|---|---|---|---|
| 创始人自己下场做过 | 10 | 2 | +8 | ✅ 强正向 |
| 市场规模大 | 11 | 9 | +2 | ❌ 两组都高，**非判别** |
| 依赖单一大客户 | 1 | 8 | −7 | ✅ 强负向 |
| 团队有名校背景 | 6 | 5 | +1 | ❌ 非判别 |

**步骤 2 · 剔除非判别性线索（最关键的一步）**

"市场规模大"在两组都高频出现——说明他**确实在乎**，但它**不区分**他的通过与否决。它不能进规则的 `weight_cues`。

> 这一步是新手最容易做错的地方：把"他常提到的东西"当成"他据以决策的东西"。
> 常提到 ≠ 判别。一个线索只有在**能分开通过组和否决组**时，才携带判断信息。

**步骤 3 · 赋权重**
权重 ∝ 频次差异幅度，再用 `stated_reason` 中的提及强度做微调。同一规则内归一化到 1。

**步骤 4 · 定阈值**
找**边界案例**：通过组里最勉强的那个、否决组里最接近通过的那个。两者之间就是阈值。
把它写成可判定的表述，例如：
- ✅ "正向线索至少命中 3 项中的 2 项，且无任何强负向线索"
- ❌ "综合考虑各方面因素"（这不是阈值，这是废话）

**步骤 5 · 写成规则**，按 `04_dpl.jsonl` Schema 输出。

## 手册 3 · 反事实探针（阶段 4B）—— 定位翻转边界

对每条候选规则，造 3 个反事实，**优先在语料里找真实的反事实案例**（同 domain、某条线索取值相反的事件）。

| 探针结果 | 处理 |
|---|---|
| 找到反例，规则失效 | 加条件（`trigger` 里补限定），或拆成两条带不同 era 的规则 |
| 找到反例，但裁决未变 | 该线索权重高估，**下调权重** |
| 未找到反例（查过 N 个事件） | 保持，`confidence` 可提高，**但必须在 `probe_log` 写清查了哪些事件** |
| 找到翻转边界 | ⭐ **写进 `threshold`**——这是判断力最精确的定量刻画 |

> **为什么反事实探针不可省略**：没有它，你得到的规则只是对已有样本的总结（描述性），而不是能外推到新情境的决策函数（生成性）。**翻转边界是区分二者的唯一标志。**

## 手册 4 · 价值偏序的构建（阶段 4C）

1. 从语料挖 ≥15 组**真实的**价值冲突实例（他被迫二选一的场景）。
   - 信号词见手册 1 的"权衡"行
   - **不许用他的自我描述**（"我最看重诚信"）当冲突实例，必须是**实际被迫取舍**的场景
2. 每组得到一条 `A > B`
3. 两两合并成偏序图，**检查无环**
4. 出现环（A>B, B>C, C>A）→ 说明存在**情境依赖**，不是他自相矛盾。拆成 `context_dependent` 条目，写清各自成立的情境。

> 出现环时最常见的错误处理是"挑一个删掉"。**不要删。** 环恰恰是这个人最有信息量的地方——它说明他有一个更高阶的、依情境切换的元规则，把它找出来。

## 手册 5 · 红线提取（阶段 4D）

- 每条 veto 必须有 **Tier A 原话**支撑
- ❌ 不许从"他好像没做过 X"推出"他绝不做 X"（缺席不等于禁止）
- 信号：绝对化表达 + 情绪强度高 + 跨 era 一致
- veto 规则在运行期**全量常驻上下文**，不论数量，不走检索

## 手册 6 · 常见失败模式速查

| 失败模式 | 症状 | 根因 | 修法 |
|---|---|---|---|
| **来源–角色坍缩** | 分身说出传记作者的观点 | Tier C 流入了 DPL | 检查 `speaker` 字段；重跑红队幻觉攻击 |
| **非判别线索污染** | 规则看着很全面，留出集命中率低 | 没做步骤 2 剔除 | 重做频次表 |
| **复读旧言论** | 新问题得到老答案 | 判断/口吻未分离 | 改用双调用版运行时 |
| **精神分裂** | 同一问题给出矛盾答案 | 跨 era 规则同时命中 | 补 `valid_from`/`invalid_from` |
| **自信的幻觉** | 果断但错 | 只写了"要果断"，缺证据分级 | 补协议 C + D |
| **摆烂** | 动不动说"超出范围" | 弃权阀门没配强制外推 | 补协议 D 的外推段 |
| **风格满分判断不及格** | 六维平均分好看 | 判断三维与风格三维被平均 | 分开报告，判断侧单独设门槛 |
| **规则通货膨胀** | DPL 几百条，命中率反降 | 把每个事件都写成一条规则 | 合并同类；规则数 ≈ 事件数 ÷ 4 为宜 |
| **概念被当成风格剥离** ⭐ | 分身裁决对但"不是这么想问题的" | 把 L2b 概念层误归入 voice_spec，渲染时换成了通用说法 | 建 `02b2_conceptual_lexicon.json`，归判断线；保真闸加"概念词保留"检查 |
| **全域同一密度** ⭐ | 每个问题都是五点分析 | 审议档案缺失或没接进运行期 | 建 `04e_deliberation_profile.json` + 运行期协议 I |
| **算子错配** ⭐ | 旧样本命中率高、新情境结论反了 | 只有回归模型没有推理算子（排除法被当成累加权衡） | 建 `04c_inference_operators.json`，按 `decisive_move` 分布定主算子 |
| **调用错装备** ⭐ | 线索看对了、结论歪了 | 缺 `cognitive_recruitment`，用了他在这类问题上不会用的模型 | 建 `04d`，重点补 `does_not_load` |
