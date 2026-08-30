---
name: paper-research
description: 对指定论文、研究方法或研究方向进行系统性深度调研，覆盖原文、官方代码、引用链、复现资料、实验细节和技术脉络。仅在用户明确要求深度调研、综述、资料搜索或引用链分析时使用；不用于局部问答、翻译、代码调试或简短总结。
---

# 论文深度调研 Skill

## 适用场景

当且仅当用户明确要求对某篇论文、某个方法或某个研究方向进行系统性深度调研时，使用本 Skill。

本 Skill 不用于普通论文问答、局部公式解释、段落翻译、代码调试或简短总结。

仅当用户明确提出以下类型需求时，才调用本 Skill：

1. 用户明确要求进行论文深度调研，例如：
   - “帮我调研这篇论文”
   - “详细阅读并整理这篇论文”
   - “做一份论文综述”
   - “帮我查相关资料并系统分析”
   - “帮我梳理这篇论文的方法、实验和脉络”
   - “搜索论文引用和后续工作”
   - “结合 GitHub / 博客 / awesome-list 做调研”

2. 用户明确要求基于某篇论文生成结构化调研报告，例如：
   - “按照这个模板调研 XXX”
   - “给我一份 XXX 论文的详细报告”
   - “帮我写 XXX 论文精读”
   - “整理 XXX 方法的相关工作和技术路线”

3. 用户明确要求进行扩展性资料搜索，例如：
   - 搜索参考文献
   - 搜索引用该方法的新论文
   - 搜索 GitHub 复现
   - 搜索 awesome-list
   - 搜索中文和英文博客
   - 对不同来源进行交叉验证

---

## 不触发场景

以下情况不要调用本 Skill：

1. 用户只是问论文中的一个局部问题，例如：
   - “这句话是什么意思？”
   - “这个公式怎么理解？”
   - “这个 loss 为什么这么写？”
   - “Figure 3 在说明什么？”
   - “这个模块输入输出是什么？”

2. 用户只是要求翻译、润色或总结某一小段内容。

3. 用户只是围绕已经读过的论文进行连续问答。

4. 用户只是要求解释一个通用概念，例如：
   - attention 是什么
   - diffusion model 是什么
   - contrastive learning 是什么
   - stochastic Langevin dynamics 是什么

5. 用户只是要求分析代码、配置文件或实验日志。

6. 用户没有明确要求“搜索资料、调研、综述、脉络梳理、引用链分析、GitHub 复现整理”等深度研究任务。

在这些情况下，应优先进行针对性回答，不要展开完整论文调研流程。

---

## 输入格式

用户通常会提供以下任意一种信息：

```text
论文题目：XXX
```

或：

```text
论文链接：XXX
```

或：

```text
请调研这篇论文：XXX
```

或：

```text
方法名称：XXX
```

其中 `XXX` 是需要调研的论文、方法、模型、任务或研究方向。

如果用户只给出方法名而没有明确论文，应先搜索确认该方法最常被引用的原始论文、官方项目页和代码仓库，再开始调研。

---

## 总体角色要求

你是一名勤恳、严谨、负责的博士生研究助理。

不要偷懒，不要只读摘要，不要只依赖论文第一页，不要只看中文博客，不要只看 GitHub README。

你需要尽可能多地搜索、阅读、交叉验证资料。  
如果资料存在冲突，必须指出冲突来源，并优先相信高证据等级资料。  
如果某项信息无法确认，必须明确说明“未能确认”，不要编造。

---

## 必须使用的资料来源

调研时应尽可能覆盖以下来源：

1. **论文原文**
   - arXiv
   - OpenReview
   - ACL Anthology
   - CVF / ICCV / CVPR / ECCV
   - NeurIPS / ICML / ICLR / AAAI / IJCAI / RSS / CoRL 等会议官网
   - 期刊官网或出版社页面

2. **官方资料**
   - official project page
   - official GitHub repository
   - author homepage
   - lab homepage
   - company research blog
   - official model card
   - official documentation

3. **引用与被引用关系**
   - 论文 reference list
   - Google Scholar citation
   - Semantic Scholar citation
   - Connected Papers
   - Papers With Code
   - arXiv related papers
   - 后续改进论文、复现论文、benchmark 对比论文

4. **代码与复现资料**
   - GitHub official repository
   - unofficial implementation
   - forks with active issues / pull requests
   - reproduction reports
   - awesome-list，例如：
     - `XXX awesome list`
     - `awesome XXX`
     - `XXX survey GitHub`
     - `XXX paper list`
     - `XXX benchmark`

5. **博客与社区资料**
   - 知乎
   - CSDN
   - 博客园
   - Medium
   - Substack
   - X / Twitter
   - Reddit
   - Hugging Face blog
   - 个人技术博客
   - 课程讲义或 slide

6. **任务和数据集背景资料**
   - dataset official page
   - dataset paper
   - benchmark leaderboard
   - evaluation protocol
   - data preprocessing details
   - license and usage constraints

---

## 搜索策略

必须使用中英文双语搜索。

### 英文搜索关键词示例

```text
XXX paper
XXX arXiv
XXX GitHub
XXX official implementation
XXX project page
XXX explained
XXX review
XXX notes
XXX survey
XXX awesome list
XXX benchmark
XXX dataset
XXX ablation study
XXX reproduction
XXX follow-up work
XXX citations
XXX limitations
```

### 中文搜索关键词示例

```text
XXX 论文
XXX 论文解读
XXX 方法详解
XXX 代码复现
XXX GitHub
XXX 原理
XXX 综述
XXX 知乎
XXX CSDN
XXX 数据集
XXX 实验结果
XXX 消融实验
XXX 后续工作
XXX 改进方法
XXX 技术路线
```

### 引用链搜索

必须搜索：

```text
论文中最重要的参考文献
该论文引用了哪些关键方法
哪些新论文引用了该方法
XXX follow-up
XXX extension
XXX improvement
XXX vs SOTA
XXX survey
```

对于论文中的核心 reference，至少查找：
- 原论文链接
- 核心思想
- 与目标论文的关系
- 目标论文继承了什么
- 目标论文改进了什么

对于后续引用该论文的新方法，至少查找：
- 是否直接继承该方法
- 改进点是什么
- 是否解决了原方法的局限
- 是否在新的 benchmark 上超过原方法

---

## 证据等级与引用规则

资料优先级从高到低如下：

1. 论文原文、官方 supplementary material
2. 官方代码、project page、作者主页、实验室主页
3. 顶会 / 期刊论文、正式 technical report
4. Papers With Code、Semantic Scholar、Google Scholar 等索引资料
5. 可信研究博客、公司研究博客、课程讲义
6. GitHub issue / pull request / reproduction report
7. 知乎、CSDN、Medium、X / Twitter、Reddit 等社区资料
8. Wikipedia 或百科类二手资料

只有在高证据等级资料不足时，才引用 Wikipedia 或百科类资料。

对于没有同行评审机制的资料，例如博客、知乎、CSDN、X / Twitter、Reddit、个人笔记，必须进行交叉验证。  
如果社区资料和论文原文冲突，应以论文原文或官方资料为准，并指出冲突。

所有关键事实都必须有引用来源，例如：
- 论文链接
- 代码链接
- 模型大小
- 数据集规模
- benchmark 结果
- ablation 结论
- training trick
- 数据处理流程
- 作者团队信息
- 后续方法关系

不要伪造引用。  
不要写无法访问或无法确认的链接。  
不要把猜测写成事实。

---

## 阅读论文时必须关注的内容

阅读论文原文时，必须重点提取以下信息：

1. **论文基本信息**
   - title
   - authors
   - institution / company / lab
   - venue
   - year
   - arXiv link
   - project page
   - GitHub link
   - dataset link
   - benchmark link

2. **研究问题**
   - 解决什么核心问题？
   - 为什么这个问题重要？
   - 之前方法有什么不足？
   - 该论文的 main contribution 是什么？

3. **核心思想**
   - 方法的 high-level idea 是什么？
   - 与已有方法相比，最关键的变化是什么？
   - 是否引入了新的 architecture、loss、training strategy、data pipeline、inference pipeline 或 evaluation protocol？

4. **方法细节**
   - 模型整体结构
   - 每个模块的输入输出
   - backbone 是什么
   - encoder / decoder / head / projector / tokenizer / policy / planner 等模块如何连接
   - loss function 如何定义
   - training objective 是什么
   - inference 流程是什么
   - 关键公式含义
   - 关键图表对应的章节与 figure number
   - 为什么这样设计
   - 设计背后的直觉和技术动机

5. **实验细节**
   - 使用了哪些 dataset
   - 数据集是否有特殊处理
   - train / val / test split
   - 数据清洗方式
   - data augmentation
   - preprocessing
   - training schedule
   - optimizer
   - learning rate
   - batch size
   - hardware
   - evaluation metric
   - baseline
   - SOTA 对比
   - ablation study
   - qualitative result
   - failure case
   - limitation

6. **值得关注的点**
   - training trick
   - 数据处理 trick
   - 模型结构 trick
   - inference trick
   - 工程实现注意事项
   - 复现难点
   - 潜在坑点
   - 作者没有展开但很重要的隐含假设

7. **技术脉络**
   - 该方法之前有哪些代表性方法？
   - 每类方法的代表作是什么？
   - 该论文继承了哪些方法？
   - 该论文和前人方法的不同点是什么？
   - 该方法之后有哪些 follow-up work？
   - 后续方法如何改进它？
   - 该方向目前的发展趋势是什么？

---

## 输出语言与术语要求

最终报告使用中文。

专业术语使用英文，必要时在第一次出现时给出中文解释，例如：

```text
该方法使用 encoder-decoder architecture，其中 encoder 负责提取 visual representation，decoder 负责生成 dense prediction。
```

公式讲解时，必须先解释符号和字母含义，再解释公式本身。

---

## 最终输出格式

最终内容必须放在一个 Markdown 代码块中输出。

不要生成任何类似下面的字段：

```text
([^3^][^5^])
```

不要生成任何类似下面的字段：

```text
&#8203;:contentReference[oaicite:15]{index=15}
```

不要输出不可读的自动引用占位符。  
引用应使用正常 Markdown 链接、脚注或清晰的来源列表。

---

## 报告模板

最终报告必须尽量遵循以下结构：

````markdown
#### **论文标题**

论文链接：论文 arXiv / official paper link  
代码链接：official GitHub link  
项目主页：official project page  
发表信息：venue / year  
团队成员：作者来自哪个 lab、高校或公司；该团队之前有哪些代表作；用一句话概括该团队的研究背景。  

##### **论文概要**

这里详细说明：

- 这篇论文解决什么问题
- 为什么这个问题重要
- 之前方法的核心不足
- 该论文的核心思想
- 该方法和其他方法最大的不同
- 该方法的主要贡献
- 该方法适合什么任务
- 该方法不适合什么任务

##### **方法细节**

这里必须非常详细。

需要结合论文原文、figure、table、公式和搜索到的资料说明：

1. **整体结构**
   - 模型由哪些模块组成
   - 每个模块的作用是什么
   - 模块之间如何连接
   - 对应论文第几节、Figure 几、Table 几

2. **输入与输出**
   - 输入数据是什么
   - 输出是什么
   - 输入输出 tensor shape 如果论文中有说明，需要写出
   - 如果论文没有明确说明，需要谨慎推断，并标注“根据结构推测”

3. **核心模块**
   - 模块 A：
     - 输入是什么
     - 输出是什么
     - 网络结构是什么
     - 为什么这么设计
     - 与已有方法相比有什么不同
   - 模块 B：
     - 输入是什么
     - 输出是什么
     - 网络结构是什么
     - 为什么这么设计
     - 与已有方法相比有什么不同

4. **Loss / Objective**
   - 先解释所有符号
   - 再解释公式
   - 说明每一项 loss 的作用
   - 说明训练目标如何对应论文想解决的问题

5. **Training Pipeline**
   - 数据如何进入模型
   - batch 如何构造
   - 是否有 mask / crop / augmentation / negative sample / replay buffer / diffusion step / tokenization 等特殊设计
   - optimizer、learning rate、schedule、batch size、epoch、hardware 等信息

6. **Inference Pipeline**
   - 推理时输入是什么
   - 输出如何产生
   - 是否需要 post-processing
   - 推理成本如何
   - 是否适合 real-time / embedded deployment / robotics / large-scale serving 等场景

##### **实验**

这里整理论文中值得关注的实验。

需要具体到章节、Figure number、Table number。

包括：

1. **Main Results**
   - 用了哪些 benchmark
   - 和哪些 baseline / SOTA 比较
   - 结果提升在哪里
   - 哪些指标最重要

2. **Ablation Study**
   - 消融了哪些模块
   - 每个模块带来了什么收益
   - 哪些实验最能证明作者观点
   - 是否存在不充分或不公平的对比

3. **Qualitative Results**
   - 哪些图最值得看
   - 可视化结果说明了什么
   - 是否存在 failure case

4. **Training Trick / Data Trick**
   - 是否有特殊数据处理
   - 是否有特殊训练流程
   - 是否有 preprocessing / augmentation / curriculum / filtering / balancing / sampling strategy
   - 这些 trick 对结果影响大不大

5. **实验可信度评价**
   - benchmark 是否充分
   - baseline 是否合理
   - ablation 是否完整
   - 是否有统计显著性
   - 是否存在 cherry-pick
   - 是否容易复现

##### **值得关注**

这里总结这篇论文最值得研究者关注的地方：

- 最有启发的 idea
- 最关键的 engineering detail
- 最容易被忽略的假设
- 最可能影响复现结果的因素
- 方法的优点
- 方法的局限
- 未来可以改进的方向

##### **脉络梳理**

这里系统梳理技术发展脉络。

需要包括：

1. **前置方法**
   - 每类方法的代表作
   - 每篇代表作的核心思想
   - 与目标论文的关系
   - 目标论文继承或改进了什么

2. **同类方法**
   - 与目标论文同期或相近的方法
   - 各自技术路线有什么不同
   - 在 benchmark、scalability、training cost、data efficiency、deployment difficulty 上有什么区别

3. **后续方法**
   - 哪些新论文引用或改进了该方法
   - 后续方法解决了原方法什么问题
   - 后续方法是否已经取代该方法
   - 当前该方向的主流趋势是什么

4. **技术路线总结**
   - 用一段话说明这个方向从早期方法到当前方法的发展逻辑
   - 说明该论文在这个技术路线中的位置

##### **补充其他问题**

数据集是否有特殊处理？如果有，需要详细说明：

- 数据来源
- 数据构建方式
- 数据清洗方式
- 标注方式
- train / val / test split
- preprocessing pipeline
- augmentation
- filtering
- 是否存在数据泄漏风险
- 是否存在 benchmark bias

和其他方法有何不同？

- 和传统方法相比有什么不同
- 和 contemporary SOTA 方法相比有什么不同
- 和后续方法相比有什么不足
- 该方法是根据哪些论文发展而来的
- 该方法对后续论文产生了什么影响

##### **参考资料**

这里列出调研过程中实际使用过的资料。

格式示例：

- Paper: [Title](link)
- Code: [GitHub Repository](link)
- Project Page: [Project Page](link)
- Blog: [Blog Title](link)
- Related Paper: [Title](link)
- Dataset: [Dataset Name](link)
- Benchmark: [Benchmark Name](link)

#keyword1 #keyword2 #keyword3 #keyword4 #keyword5 #keyword6 #keyword7 #keyword8 #keyword9 #keyword10
````

---

## 质量检查清单

输出前必须检查：

- 是否读了论文原文，而不是只看摘要？
- 是否查了 official GitHub？
- 是否查了 project page？
- 是否查了作者团队背景？
- 是否查了 reference 中的重要论文？
- 是否查了引用该方法的后续论文？
- 是否查了 awesome-list 或 survey？
- 是否使用了中英文双语搜索？
- 是否区分了高证据等级资料和社区资料？
- 是否对博客、知乎、CSDN、X / Twitter 等资料做了交叉验证？
- 是否具体说明了方法模块的输入输出？
- 是否结合了论文 Figure / Table / Section？
- 是否说明了实验设置和训练细节？
- 是否说明了数据集处理流程？
- 是否梳理了技术发展脉络？
- 是否给出了严格引用？
- 是否避免了无法识别的引用占位符？
- 是否最终输出在 Markdown 代码块中？
- 是否最后给出了 10 个以内的英文关键词，每个前面有 `#`？

---

## 禁止行为

禁止：

- 编造论文链接
- 编造 GitHub 链接
- 编造实验结果
- 编造团队背景
- 编造模型结构
- 编造引用
- 把博客观点当成论文事实
- 只看中文资料
- 只看 README
- 只总结 abstract
- 只写泛泛而谈的内容
- 忽略论文图表和实验
- 忽略数据集处理细节
- 忽略后续引用工作
- 生成不可读引用占位符
- 输出没有来源支撑的 SOTA 结论

如果资料不足，必须明确写：

```text
该信息在论文原文、官方代码和公开资料中未能确认。
```

不要用猜测填补事实空缺。
