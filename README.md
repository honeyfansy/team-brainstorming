# Team Brainstorming

> 多 Agent 并行的头脑风暴工作坊。六个思维风格各说各的，先发散到饱和，再互相挑刺，最后收成一份带行动项的结论——而不是一堆没人认领的"想法"。

中文 | [English](README.en.md) · 工作坊规则（给 AI 读）见 [SKILL.md](SKILL.md)

## 它和"让 AI 帮我想几个点子"的区别

一次问 AI 要十个点子，拿到的大概率是同一类思路的十个变体，因为只有一个脑子在想。这个工作坊把"想"这件事拆成两种维度：

- **怎么想**（思维风格）：发散者只管多，批判者只管找漏洞，整合者只管把碎片连起来
- **知道什么**（专业视角）：市场、技术、财务、运营、用户，由你定义

两者交叉，还能让**同一种风格出多个实例**，比如两个批判者，一个挑技术可行性，一个挑市场假设。这样讨论才真的会打架。

## 六种思维风格

| 风格 | 代码 | 职责 | 推荐温度 |
|---|---|---|---|
| 发散者 | `divergent` | 天马行空出主意，数量优先，不批判 | 0.8 |
| 批判者 | `critical` | 找漏洞、挑战假设、评估风险 | 0.5 |
| 整合者 | `synthesizer` | 连接不同想法、提炼共识 | 0.5 |
| 实干者 | `practical` | 落地可行性、成本、资源、时间 | 0.4 |
| 用户代言 | `user_advocate` | 站在最终用户/客户那边说话 | 0.6 |
| 中立观察 | `neutral` | 客观陈述事实和数据 | 0.3 |

## 五个阶段

| 阶段 | 目标 | 轮次上限 |
|---|---|---|
| 1. 暖场与主题引入 | 把"聊聊增长"逼成一个可讨论的题目和边界 | 4 |
| 2. 发散 | 只加不减，鼓励荒谬的、半成品的想法 | 20 |
| 3. 收敛 | 逐条评估优缺点，允许枪毙 | 16 |
| 4. 聚类 | 归纳分组，找出真正的主题 | 10 |
| 5. 行动计划 | 每条能落地的都配上优先级和来源 | 10 |

发散阶段**禁止否定**，这是硬规则：批判者的输出会被缓冲到收敛阶段才放出来，否则发散会提前坍缩成安全答案。

## 快速开始

```bash
git clone https://github.com/honeyfansy/team-brainstorming.git ~/workspace/claude-code/skills/team-brainstorming
```

然后在会话里：

> 用 team-brainstorming 讨论一下：小程序复购率卡在 18%，一年没动，怎么破？

它会问你开哪些思维风格和视角、要不要每轮都确认，然后按阶段推进。

### 可选：本地 Web 画布

```bash
npm install
cp packages/backend/.env.example packages/backend/.env   # 填 LLM_API_KEY / LLM_BASE_URL
npm run dev                                              # 后端 :3002，前端 :5174
```

打开 http://localhost:5174，看卡片一张张铺上图板。

## 跑一遍是什么样

题目（虚构）：小程序复购率卡在 18%。

| 阶段 | 典型产出 |
|---|---|
| 1 | 把题目收窄成"首单后 30 天内没有第二单的用户，卡在哪一步"，明确不算价格敏感型流失 |
| 2 | 发散：订阅制、拼团返券、品类扩充、会员等级、私域社群、把复购做成游戏化任务……（20 轮约 40+ 条，含明显不靠谱的） |
| 3 | 批判者逐条打：拼团返券会拉来羊毛党；品类扩充是三个月量级的事；会员等级在低频品类里没感知 |
| 4 | 归成四组：触达时机、激励结构、品类宽度、履约体验 |
| 5 | 行动项：第二单券改成"首单完成后第 7 天推"（高）、按品类拆复购基线（中）、社群试点（低） |

最终产出结构固定：

```
讨论主题 / 参与者配置 / 介入模式 / 阶段推进记录 /
创意总表（创意·提出者·优点·缺点·分组）/ 主题分组 / 行动项 / 决策记录 / 开放问题
```

## 目录结构

```
SKILL.md              工作坊规则：思维风格、5 阶段、卡片、prompt 模板（给 AI 读）
configs.json          角色组合预设，可手改提前固化
packages/shared       卡片 / 会话 / 画布类型定义
packages/backend      Web 版编排：多 Agent 并发 + WebSocket + LLM 调用
packages/frontend     画布 UI（React + Vite）
```

## 配置

- **角色组合**：本 skill 目录下的 `configs.json`，可以提前写死几套（如"纯发散 3 人组""完整 7 人组"）
- **介入模式**：`smart_pause`（推荐）/ `automatic` / `manual`
- **API Key**：Web 版读 `packages/backend/.env`

## 常见问题

**会不会聊成一团和气的废话？** 这是最需要防的。批判者是独立角色且只在收敛阶段发力，加上发散阶段禁止否定，两个方向都被约束住了。

**开几个角色合适？** 3–5 个起步（1 发散 + 1 批判 + 1 实干 + 1 用户代言 + 可选整合者）。超过 7 个收益递减，token 涨得比信息快。

**和 team-product-workshop 有什么区别？** 这个不产出需求文档，只产出"值得做哪些方向"和行动项；确认方向后再进产品工作坊细化。

**能接着做架构或复盘吗？** 能，行动项可以直接作为下一个工作坊的输入。

## 相关工作坊

- [team-product-workshop](https://github.com/honeyfansy/team-product-workshop) — 需求探索与 PRD 评审
- [team-architecture-kata](https://github.com/honeyfansy/team-architecture-kata) — 系统架构设计
- [team-root-cause](https://github.com/honeyfansy/team-root-cause) — 故障根因分析
- [agent-timeline](https://github.com/honeyfansy/agent-timeline) — 跨 AI 工具的会话溯源