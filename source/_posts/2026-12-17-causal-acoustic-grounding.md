---
title: "论文发布 | Causal Acoustic Grounding：让长音频评测真正听见声音"
date: 2026-12-17 22:05:36
categories:
  - 研究记录
  - 论文发布
tags:
  - 长音频
  - 音频语言模型
  - LLM-as-a-Judge
  - 因果评测
  - AAAI 2027
---

> Our paper “Are the Judges Really Listening? Causal Acoustic Grounding for Reliable Long-Audio Evaluation” has been accepted to AAAI 2027, Main Technical Track, and is now available on arXiv as arXiv:2612.28509（https://arxiv.org/abs/2612.28509）.

## TL;DR

- 长音频评测中，生成模型和评测模型可能共同依赖语言先验，输出因此变得流畅，却逐渐脱离真实音频证据。
- 我们把这种生成端和评测端共同脱离音频的现象概括为 Text-Prior Domination，并提出 Causal Acoustic Grounding（CAG）Loop。
- CAG 包含 Text-Prior Suppression Decoding（TPSD）、Counterfactual Causal Perturbation Confidence（CCPC）和可靠性加权的 leaderboard 聚合。
- 实验显示，CAG 能够提高生成结果的音频依赖性，筛出真正响应音频证据的 judge，并在受控污染测试中保持更稳定的系统排序。

## 一、问题从哪里开始

长音频任务通常采用 generator、judge 和 leaderboard 组成的评测流程。生成模型读取音频并给出开放式回答，judge 根据音频和回答进行评分，最终 leaderboard 汇总多个 judge 的结果。

这种流程扩大了评测规模，却带来一个容易被忽略的耦合问题。生成模型可能凭借语言模型的先验补全一个听起来合理的答案，judge 也可能根据答案的流畅度和常识性进行评分。两者都没有充分使用音频，最终的 leaderboard 仍然可能保持稳定。

稳定并不代表可靠。一个没有真正听到关键证据的系统，如果碰巧生成了风格自然的文本，可能得到比真实利用音频的系统更高的分数。

## 二、CAG Loop

CAG 的基本原则很简单。音频中的语义证据发生变化时，决策应该变化。只改变不影响语义的波形细节时，决策应该保持稳定。

```mermaid
flowchart LR
    A[长音频] --> B[TPSD<br/>约束生成端保持声学依赖]
    A --> C[CCPC<br/>审计 judge 的反事实响应]
    B --> D[更有依据的回答]
    D --> C
    C --> E[可靠性加权 leaderboard]
```

### 生成端的 TPSD

TPSD 同时运行完整音频路径和音频消融路径。完整路径看到音频，消融路径只看到上下文和已有文本前缀。两条路径的 next-token 分布越接近，说明当前生成越来越可能依赖文本先验。

我们用 Jensen-Shannon divergence 记录两条路径的差异，同时监控局部重复风险。当声学区分度开始下降时，TPSD 才逐步抑制消融路径中的文本先验。这个门控机制让方法保留了正常生成状态，在检测到可能的先验接管时再进行干预。

TPSD 的定位是一个有条件的稳定器。它针对的是可观测的声学依赖下降，不能被理解成对所有幻觉现象都有效的通用解法。

### 评测端的 CCPC

CCPC 对同一段音频施加两类干预。

- **Segment mask** 会移除选定的音频片段，应该让依赖这些片段的 judge 降低评分。
- **20 dB noise control** 改变波形，却尽量保持语义不变。可靠的 judge 不应该对这类扰动产生同等幅度的响应。

我们比较 judge 在两类干预下的响应方差，并加入方向性检查。只有同时表现出正的声学选择性、正确的评分方向以及统计上支持的 segment-mask 响应，judge 才会获得正权重。

## 三、实验结果

在生成端诊断中，17 个保留的 model-setting trace 都显示出随生成位置增加而下降的声学区分度，平均下降幅度为 92%。这说明随着输出变长，完整音频路径和音频消融路径确实会逐渐接近。

在 64 个留出 AudioMC 项目上，TPSD 相较 Vanilla 的 ACG 提升为 0.070，95% bootstrap 区间为 [0.033, 0.111]。相较 DoLa，TPSD 在重复率、Distinct-3 和 temporal coverage 上取得了区间不包含零的改进。TPSD 和 CAD 的差异没有达到同样的统计分辨率，因此我们没有把它写成对所有 decoding baseline 的普遍优势。

评测端审计了 10 个 judge。最终只有 Gemini-3.1-Pro 和 ASR+GPT-4.1 同时满足正的声学选择性与方向性条件，权重分别为 0.755 和 0.245。文本 judge 即使拥有较高的部分指标，也不会因为名义上的音频访问权限而自动获得权重。

在 20 个系统和 50 个留出项目组成的干净面板上，CCPC 加权的 Kendall tau 为 0.926。随后我们加入音频截断、ASR word dropout 和短文本提示，构造更容易混淆的系统对。最后再加入奖励无依据细节的 anti-grounded judge，模拟评测面板被不可靠成员污染的情况。

在四个污染 judge 的设置下，CCPC 的 Kendall tau 保持在 0.927，Access、Equal 和 Confidence 等规则则出现更明显的下降。这个实验的目的，是检验“有音频访问权限”与“真正使用音频证据”之间的差异。

## 四、这项工作想说明什么

我们想强调的并不是某一个 decoding 公式或某一个 judge 指标，而是一条完整的评测链路。

生成端需要保持对音频的依赖，评测端需要证明自己会随着音频证据变化，leaderboard 还需要把这份可靠性传递到最终聚合中。只检查其中一个环节，无法排除生成模型和 judge 共同走文本捷径的情况。

因此，CAG 把 diagnosis、intervention 和 aggregation 放在同一个框架中。模型生成的答案是否依赖音频，judge 是否对音频语义敏感，最终排名是否受到可靠性控制，都可以在同一条证据链上观察。

## 意义与局限

这项工作的意义，在于把「模型有没有听见」从一个直觉判断转化成可干预、可审计和可用于排序的信号。对于长音频、开放式回答和模型评测，这种信号可能比单纯的流畅度或一致性更接近任务真正关心的内容。

局限同样需要明确。TPSD 的证据集中在声学依赖下降和长程重复风险，不能覆盖所有事实性错误。CCPC 假设 segment mask 比 20 dB noise 更可能改变任务语义，这个假设需要针对说话人身份、韵律和局部事件进一步检验。leaderboard 的参考排序使用模型共识，污染实验属于受控构造，未来还需要更多人类、多语言和真实部署数据。

> 论文信息：Zekai Sun, Huanjie Wang, Yuhua Wen, Keqi Chen, Huijun Lian, Yingming Gao, and Ya Li, “Are the Judges Really Listening? Causal Acoustic Grounding for Reliable Long-Audio Evaluation”, arXiv:2612.28509. Accepted at AAAI 2027, Main Technical Track.
