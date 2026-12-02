# Grokking the Coding Interview 的免费替代方案：5 个已验证的免费资源、模式数量背后的营销真相，以及何时值得为 AlgoMonster 每年 $99 的 Pro Plan 付费

针对 coding interview 的模式方法现在已经可以免费学习了。Grokking 本身拆分为两个付费产品：DesignGurus 的课程列出了 40 多种模式、50 章， lifetime access 售价 $197；Educative 的版本则宣传了 6 种语言下的“28 种不可妥协的 Coding Patterns”。以下我将涵盖五种真实的免费替代方案，解释为什么你应该忽略 pattern count，确认没有官方 PDF，并说明 AlgoMonster 解决了哪些免费资源无法解决的具体问题。

**适合忙碌人群的快速选择**

> 你只是想要一份模式列表和一些可练习的题目吗？Sean Prashad 的列表加上 NeetCode 的免费路线图，一分钱都不用花。
> 你需要带有动画视觉演示的理论吗？Hello Interview 的 coding course 是免费的，且作者承诺永远不会设置付费墙。
> 你可以轻松看懂解决方案，但面对一道陌生的题目却无法确定该使用哪种模式吗？这正是 AlgoMonster 的付费层所要解决的问题。它有一个 free tier，而 Pro 的费用为 $99/年，或 $189 终身（2026 年 10 月在其定价页面核实）。👉 [在 AlgoMonster 上查看 free tier 和当前的 Pro 价格](https://algo.monster/subscribe?fpr=li69)

## Grokking 现在卖什么，价格是多少

2018 年的主流建议是刷 500 道 LeetCode 题目。Grokking 的见解——面试题会坍缩成一小部分可重复使用的形状，你应该学习这个形状而不是题目本身——是正确的，现在所有优质的备考资源都是基于此构建的。而今天，一个名字对应两个价格不同的产品：

- **DesignGurus 版** ("Grokking the Coding Interview: Patterns for Coding Questions")：40+ 种模式，50 章，$197 一次性 lifetime access，或者包含其系统设计 roadmap 的 $341 捆绑包。这两项数据均在 2026 年 8 月于 DesignGurus 自己的课程页面上进行了核对。
# 中有解决方案。其价格在第三方检查时无法显示，因此我无法引用一个确切的数字；请自行到该网站核实。

如果你想要原始资料从始至终的完整教学，且 $197 在你的预算范围内，买下它也没问题。但首先要带着这个数字，了解下一节的内容。

## 模式数量就是营销（同一个课程，四个不同的数字）

人们在购买 Grokking 之前问得最多的问题是“有多少种模式？”其所有者的回答没有一个是一致的：

- DesignGurus 课程页面：**40+ 种模式**
- Educative 同源课程：**28 种模式**
- DesignGurus 官方的 GitHub 伴侣仓库：**41 种模式**
- DesignGurus 自己的博客文章，作为课程营销内容，也是大多数访问者的着陆页：一篇文章列出了“20 种顶级 coding interview patterns”，另一篇列出了 **10 种**，最后指向“所有 **42 种** coding interview patterns 的完整指南”。第一篇文章将“multi-threaded”排在第 20 位，这根本算不上是一种有意义的 coding-interview 模式。

一个评价中提到“Grokking 有 20 种模式”，实际上并没有准确描述上述任何一项。有些所谓的“模式”只是披着标题外衣的单个题目记忆。当你发现自己在想“40+ 种模式对于 $197 来说一定很划算”时，请记住：这个数量本身就是推销说辞。

还有一点：**没有官方的 PDF 或印刷书籍。** DesignGurus 表示从未出版过。在线流传的 PDF 是非官方的旧版本副本，缺乏后续添加的模式、更新的题目以及随后的所有修正。如果你下载了一个，你练习的是废弃的课程。

## 五个确实有效的免费替代方案

### 1. DesignGurus 的免费 GitHub 伴侣仓库

官方所有者发布了一个免费的开放伴侣仓库，可以直接在浏览器中阅读，无需账号。它涵盖了 **41 种模式**，并配有识别指南：一种名为“60 秒内识别模式”的资源，包含约束表、特征查找器、决策树以及容易混淆的模式对；外加一份一页纸的复习卡、一份九步面试沟通脚本（重述题目 → 询问输入 → 大声朗读约束条件 → 说明暴力破解法 → 命名模式 → 手动演示一个示例 → 边写边说 → 边测试边说 → 报告复杂度），以及复杂度备忘单、BFS vs DFS、DP vs 贪心 vs 回溯、边界情况检查清单和 103 张闪卡。每个模式都有 Python、Java 和 JavaScript 的代码骨架模板，外加四种学习路线图（一周、四周、从零开始，以及多年未面试的有经验工程师）。

缺点是：题目索引列出了 302 道题，但在我检查时，只有大约 22 道题有完整的解析页面。你可以获得完整的骨架和识别训练，但没有每道题的详细讲解。

### 2. 社区构建的题目映射仓库

一个知名的社区仓库逐题映射了原始课程的题目列表，并链接到免费版的 LeetCode 和 LintCode。它按模式组织，并配有每模式的理论介绍页面：Two Pointers（题目如 Container With Most Water、3Sum、Trapping Rain Water、Sort Colors）、Sliding Window（Longest Substring Without Repeating Characters、Longest Repeating Character Replacement）、Subsets、Modified Binary Search（包括 Koko Eating Bananas 和 Median of Two Sorted Arrays，它们教授“在答案本身上进行搜索”的技巧）、Top K Elements、Greedy 以及 DP。如果你的目标是练习 Grokking 的原始题目列表而不支付订阅费用，这个仓库是目前最接近的。

### 3. Sean Prashad 的列表

179 道题按模式分组，免费且开源。没有理论，没有讲解，只有按模式精心整理的题目列表。将它与 LeetCode 结合进行刷题，你已经免费覆盖了“给你题目”的那一半。

### 4. NeetCode 的免费路线图

精选的路线图，包含几乎所有条目的视频讲解，免费。如果你想要付费的额外内容，Pro 的费用为 $119/年或 $297 lifetime。作为免费起点，它很难被超越：结构、顺序和讲解，全部无需付费。

### 5. Hello Interview 的免费 coding course

由 Hello Interview 团队的作者编写，其首次发布覆盖了四个模式（Two Pointers、Sliding Window、Intervals、Stack），并在 2024 年 3 月的更新中扩展到了 **40+ 种动画题目解析**，题目取自 NeetCode 150 和 Blind 75，例如 Flood Fill、Number of Islands、Counting Bits、Word Break 和 Rotate Image，并附带详细说明和 Python 代码。作者公开承诺所有内容免费，且永远不会设置付费墙。Reddit 对动画的反馈一直很强烈——一位用户写道，Container With Most Water 是让他们在面试中被拒的题目，而动画让它瞬间开窍，另一位用户则称递归调用栈的动画“太疯狂了”。请注意，Hello Interview 的付费产品属于系统设计方向；coding-patterns 课程本身是免费的。

## 并排对比

| 选项 | 内容 | 价格 | 免费层? | 适合人群 |
| --- | --- | --- | --- | --- |
| Grokking (DesignGurus) | 模式课程，40+ 种模式 / 50 章 | $197 lifetime; $341 捆绑 | 否 | 来自当前所有者的原始资料 |
| # 用户 |  |  |  |  |
| DesignGurus GitHub 伴侣 | 41 种模式识别指南 + 备忘单 | 免费 | 是 | 面试前一周识别训练 |
| 社区题目映射 | Grokking 的题目 → 免费的 LeetCode 链接 | 免费 | 是 | 在不付费的情况下练习原始题目列表 |
| Sean Prashad 的列表 | 179 道题按模式分组 | 免费 | 是 | 仅需要题目和分组 |
| NeetCode | 路线图 + 视频讲解 | 免费；Pro $119/年，$297 lifetime | 是 | 结构和视频 |
| Hello Interview coding course | 带有动画解析的模式理论 | 免费（其付费产品是系统设计） | 是 | 通过动画理解理论 |
| AlgoMonster | 关键词→技巧识别训练 + 练习 | 免费层；$99/年，$189 lifetime | 是 | 命名形状，而不仅仅是识别列表 |

## 免费资源在哪里失效，以及 AlgoMonster 填补了什么空白

这里存在一个真正的问题，而列表和题目映射无法解决它。你可以阅读十个滑动窗口（sliding window）的解决方案并点头表示理解，然后面对一道新题，消耗二十五分钟却未能说出“这是一个滑动窗口”。阅读模式列表是简单的一半；决定面试成败的一半是看着你从未见过的题目并命名其形状。

这就是 AlgoMonster 的定位差异。它主要专注于识别训练：一个从关键词到技巧的映射（“substring” → 滑动窗口，“next greater” → 单调栈，“all combinations” → 回溯），一个将任何新题目引导到模式的决策流程图，一个大约 48 个可重用代码模板库，以及旨在几分钟内证明模式已经内化于心的 Speedrun 练习。Pro 订阅还包含大约 300 道精选题目（旨在教授模式，而不是填充 3,000 道随机题目）、一个基础课程、Low-Level Design、AI coding interview 练习、一个 AI 助手以及一个 Discord 社区。

**定价，于 2026 年 10 月在其定价页面核实：**

| 计划 | 内容包含 | 价格 | 计费 | 链接 |
| --- | --- | --- | --- | --- |
| Free | 免费内容，有限的 AI 助手使用，社区支持 | $0 | 无 | 👈 [在 AlgoMonster 免费注册](https://algo.monster/subscribe?fpr=li69) |
| Pro Yearly | 完整的 Pro 内容 | $99/年（显示约合每月 $8.25） | 年付 | 👈 [以年付订阅 Pro](https://algo.monster/subscribe?fpr=li69) |
| Pro Lifetime | 完整的 Pro 内容，包含未来更新 | $189 一次性 | 无 | 👈 [获取 Pro Lifetime](https://algo.monster/subscribe?fpr=li69) |

在选择 Yearly 还是 Lifetime 时，计算很简单：按年付，Year 1 花 $99，Year 2 花费 $198，这已经超过了 $189 的终身版。如果你预计使用该平台两年或更长时间，Lifetime 更划算；如果是一次性为几个月后的面试循环做准备，Yearly 更便宜。

在付钱之前有两个注意事项。第一，没有月付计划：完全访问权限意味着预付至少一年。第二，计费流程是该产品最薄弱的部分。2026 年 10 月的一项第三方评论在其条款和条件中未发现退款或取消部分，论坛用户报告了意外的年度续订，且取消仅停止下一个计费周期；通过电子邮件联系支持退款的结果不一。如果你购买 Pro Yearly，请在续订日期前设置日历提醒。还要注意价格会波动：这两个付费计划都显示 50% 折扣，并带有“限时优惠”的措辞，且没有结束日期，AlgoMonster 自己的博客文章曾在同一时期引用 $119 的年度价格。👉 [在付款当天核对当前定价](https://algo.monster/subscribe?fpr=li69)

## 常见问题解答

**是否有官方的 Grokking PDF？**
没有。DesignGurus 表示从未出版过。流传的 PDF 是非官方的旧版本副本，缺少新的模式、更新的题目和修正。

**NeetCode 的免费层不够吗？**
如果你想要视频讲解和结构化的题目顺序，是的，这样就够了。免费资源在理解方面是有效的。当你的具体失败模式是，看着一道新题却无法命名要应用的模式时，基于练习的识别训练才有意义——而这正是 AlgoMonster 构建的内容。

**没有 AlgoMonster Pro 你可以使用多少内容？**
有一个 free tier，提供免费内容和有限的 AI 助手使用以及社区支持。完整的 Pro 内容，包括模式课程、流程图、模板、题目集、Speedrun、AI 面试练习和 LLD，需要付费计划。

**40+ 种模式或其他数字很重要吗？**
不。同一课程的品牌推广数量有 40+、28、41、20、10 和 42。请根据教学模式是否适合你来评估课程，而不是根据数字。

## 按你的情况选择

- **你只需要这些模式和题目：** Sean Prashad 的列表，加上 LeetCode 刷题。不要在此花钱。
- **你想要结构和视频讲解：** 从 NeetCode 的免费路线图开始。
- **你通过视觉学习效果最好：** Hello Interview 的免费动画课程。
- **你可以看懂解决方案，但独自面对新题时无法识别模式：** 这是识别差距，也是 AlgoMonster 的差异化所在。从 free tier 开始，只有在练习确实提高了你的识别速度时才升级为 Pro。👉 [在 AlgoMonster 上免费开始](https://algo.monster/special-offer?fpr=li69)
- **你想要原始资料端到端教学，且 $197 在你的预算范围内：** 在 DesignGurus 上购买 Grokking，但要清楚知道这个模式数量是营销手段。
# 或 C++ 中的解决方案：** Educative 版。
- **你了解这些模式，但在现场面试中仍然失败：** 这是关于如何进行逻辑推理的反馈，而非内容差距。模拟面试和反馈可以解决这个问题；再买一门模式课程解决不了。

付款前的最后检查：在你购买当天核实每种价格，因为此类别中的促销活动会变动，且第三方快照并不一致；根据两年法则决定 Yearly 还是 Lifetime；如果选择年付，请在续订前设置提醒。
