

# 测试 Elixir

针对 Elixir 及其生态系统的高效与健壮测试

Andrea Leopardi 与 Jeffrey Matthias

由 Jacquelyn Carter 编辑

# 对 *Testing Elixir* 的早期赞誉

本书充满了卓越的测试建议！其涵盖的 Elixir 生态系统测试主题之广泛，使其成为任何 Elixir 开发者的绝佳资源！强烈推荐！

▶ **Benjamin Tan**
*The Little Elixir and OTP Guidebook* 作者

*Testing Elixir* 是各级别开发者的宝贵资源。无论你是刚开始 Elixir 之旅并设计第一个测试套件，还是经验丰富的 Elixir 开发者寻找参考资料，这里都有适合你的内容。本书将广泛的测试概念分解为模块化的部分，以便你可以按需获取，然后愉快地、充满信心地继续你的测试之旅。

▶ **Sundi Myint**
*Elixir Wizards* 播客联合主持人及 Smart Logic 开发者

这正是 Elixir 社区所缺失的那本书。它从 Elixir 的视角向读者介绍了各种测试方法论以及何时使用它们。书中充满了代码示例和详细解释。必读之作！

▶ **Adi Iyengar**
后端工程师

> 我会将这本书推荐给任何想要超越基础单元测试的人。它涵盖了 Elixir 应用程序的所有领域，并提供了示例以及关于在测试中可利用的库的信息。

▶ **Todd Resudek**
Hex 核心团队成员

# 测试 Elixir

针对 Elixir 及其生态系统的高效与健壮测试

Andrea Leopardi
Jeffrey Matthias

The Pragmatic Bookshelf
北卡罗来纳州罗利市

制造商和销售商用于区分其产品的许多名称被声称是商标。当这些名称出现在本书中，并且 The Pragmatic Programmers, LLC 知道商标声明时，这些名称已以首字母大写或全大写形式印刷。The Pragmatic Starter Kit、The Pragmatic Programmer、Pragmatic Programming、Pragmatic Bookshelf、PragProg 和链接 *g* 设备是 The Pragmatic Programmers, LLC 的商标。

在准备本书时已采取一切预防措施。但是，对于因使用本文所含信息（包括程序清单）而可能导致的任何错误或遗漏，或任何损害，出版商不承担任何责任。

有关我们为软件开发者提供的完整目录，包括动手实践、实用和 Pragmatic 内容，请访问 [https://pragprog.com](https://pragprog.com)。

制作本书的团队包括：

CEO：Dave Rankin
COO：Janet Furlow
执行编辑：Tammy Coron
系列编辑：Bruce A. Tate
开发编辑：Jacquelyn Carter
文字编辑：Molly McBeath
索引：Potomac Indexing, LLC
版面设计：Gilson Graphics
创始人：Andy Hunt 和 Dave Thomas

有关销售、批量许可和支持，请联系 [support@pragprog.com](mailto:support@pragprog.com)。

有关国际版权，请联系 [rights@pragprog.com](mailto:rights@pragprog.com)。

版权所有 © 2021 The Pragmatic Programmers, LLC。

保留所有权利。未经出版商事先同意，不得以任何形式或任何方式（电子、机械、影印、录音或其他方式）复制、存储在检索系统中或传播本出版物的任何部分。

ISBN-13：978-1-68050-782-9
使用最优质的无酸高熵二进制数字编码。
书籍版本：P1.0—2021年7月

# 目录

- 致谢 . . . . . . . . . . . ix
- 引言 . . . . . . . . . . . . xiii
- 1. 单元测试 . . . . . . . . . . . . 1
  - 定义单元测试中的单元 . . . . 2
  - 使用 ExUnit 进行测试 . . . . . . . . 4
  - 组织你的测试 . . . . . . . . 9
  - 创建全面的测试覆盖率 15
  - 测试纯函数 . . . . . . . . . . . 22
  - 重构为纯函数 . . . . . . . . 23
  - 隔离代码 . . . . . . . . . . 25
  - 总结 . . . . . . . . . . . 32
- 2. 集成测试与端到端测试 . . . . 35
  - 什么是集成测试？ . . . . . . . . 35
  - 针对真实外部依赖进行测试 37
  - 依赖替身 . . . . . . . . . 39
  - 通过行为与外部依赖交互 43
  - 测试替身：存根、模拟对象与伪造对象 44
  - 依赖替身的隐藏益处 53
  - 测试与服务的实际交互 54
  - 端到端测试 . . . . . . . . . 64
  - 总结 . . . . . . . . . . . 65
- 3. 测试 OTP . . . . . . . . . . . . 67
  - 测试 GenServer . . . . . . . . 67
  - 在测试中控制 OTP 进程的生命周期 77
  - 测试周期性操作 . . . . . . . . 81
  - 测试单例资源 . . . . . . . . . 89
  - 测试弹性 93
  - 总结 100

## 4. 测试 Ecto 模式

## A1. 何时随机化测试数据

何时随机化测试数据

## 致谢

书籍的出版离不开审阅者的辛勤工作。我们衷心感谢所有花费时间和精力仔细阅读并审阅本书的人。感谢 Amos King、Ayomide Aregbede、Devon Estes、Doyle Turner、Geoff Smith、Jonathan Carstens、Justin Smead、Pedro Medeiros、Solomon White、Todd Resudek 和 Zach Thomas。

特别感谢 Karl Matthias，他提供了详尽而深思熟虑的评论，这些评论挑战了我们的假设，并促使我们重新思考、重塑和重写全书的概念与句子。没有 Karl 的贡献，本书的质量将大打折扣。

同样特别感谢 Kim Shrier，他的评论如此详细且条理清晰，使得处理他的意见变得轻而易举。

最重要的是，没有我们的开发编辑 Jackie Carter 的指导（和耐心），这本书永远无法付印。谢谢你。

## Andrea Leopardi

最深切的感谢献给我生命中最重要的人——我的妻子 Kristina。我无法想象还有谁会如此充满支持与鼓励。你是我生命中的光。

感谢我的父母为我创造了这样的生活，让我有可能写一本关于某件事的书。这真是太不可思议了。感谢我的另一个家庭 Contrada Cavalli，为我的生活注入了足够的爱与乐趣，让我有能量去学习、工作、成长并写下这本书。

感谢 José Valim 创造了一门优美的编程语言，它的工作方式与我的思维方式如出一辙。José，你（可能甚至自己都不知道）在我的职业生涯中，无论是在编程还是在与人交往方面，都是一位不可思议的导师。

感谢 Community.com 的每一位支持我的人，他们给予我时间和精力空间来撰写这本书，同时一次又一次地给予我学习和专业成长的机会。

感谢 Jeffrey 将我拉入这场冒险。在写这本书之前，我们就是朋友，但现在我们共同拥有了一些东西——如果你仔细想想，它将比我们两人的生命更长久。这有点吓人，但也相当酷。

## Jeffrey Matthias

在我开始写这本书之前，有几个人帮助我为成功奠定了基础。Josh Kaiser 和 Ted Coleman 让我经受了烈火般的考验，在我职业生涯开始仅几个月时就让我成为团队的测试专家。这为我所知的一切奠定了基础。Bradley Smith 给了我第一次有偿使用 Elixir 工作的机会，并教会了我许多软件知识的基础，还容忍了我对测试一切的坚持。

感谢 Ben Tan 在 2014 年帮助我迷上了 Elixir，多年后又支持我完成这本书，从提案到最终反馈。Moxley Stratton 在我脑海中播下了一些种子，这些种子最终成为了本书的内容。丹佛 Erlang 和 Elixir 聚会忍受了比任何团体都多的测试演讲。John Unruh 值得特别一提，他作为 Beta 读者提供了大量有用的反馈。

在一家快速发展的初创公司工作的同时完成这本书，在很多方面都是一次团队合作。我感谢 Community.com 的每一个人。Matt Peltier 和 Josh Rosenheck 创造了一个很棒的工作场所，并从我入职的那天起就支持我。Tomas Koci 和 Barry Steinglass 总是为我腾出时间写作。Joe Merriweather-Webb 作为合作伙伴，帮助我开发了许多 Elixir 测试技巧。Roland Tritsch 帮助我走出倦怠，确定书籍的优先级，并最终完成它。我合作过的每个团队的每个成员都围绕我的日程安排工作。你们都是最酷的。

感谢我的合著者 Andrea，他说服我参与这个项目。我很高兴我们仍然是朋友。

我的父母支持我经历了如此多的职业转变，他们可能都感到晕头转向了。谢谢你们一直支持我，直到我找到一份能不断学习并回馈社会的工作。

我的哥哥 Karl 产生了巨大的影响。在最初引导我进入软件行业后，他在我整个职业生涯中一直支持我。他激励我写一本书，然后在整个过程中给予我大量的反馈和鼓励。

最重要的是，我要感谢我的妻子 Amy 和我的孩子 Noe 和 Brock，他们是最有耐心、最支持我的人。

## 引言

美国发明家、通用汽车公司长期研发主管 Charles Kettering 有一句名言，非常适用于我们对待软件测试的方法：

> 一个被清晰陈述的问题，等于解决了一半。

将你的测试视为陈述你的代码所解决的问题。一旦完成，编写代码就会变得更容易。此外，测试不仅陈述问题，还*验证*解决方案是否正确。它们几乎是软件工程中不可或缺的一部分，我们相信理解为何以及如何使用它们非常重要。

有些开发者为他们的软件编写测试。有些则不写。世界上运行着无数没有经过任何测试的代码。那么，我们为什么要测试？我们出于多种原因进行测试，但它们可以归结为几个类别。

首先，我们测试是为了增加对软件按预期工作的信心。测试给予我们*信心*，确信我们的代码能如预期般工作。这对所有类型的测试都适用，无论是机器执行的自动化测试，还是人工执行的手动测试。

测试的另一个主要原因是*防止破坏性更改*（也称为*回归*）。想象一下，你有一个现有的代码库，你需要在其中添加新功能。你如何确信添加新功能不会破坏任何现有功能？在大多数情况下，测试就是答案。如果现有代码库经过了良好的测试（自动化、手动或两者兼有），那么当测试套件显示没有问题时，你进行更改就会更安心。

在本书中，我们将专注于*自动化测试*。手动测试，如 QA（质量保证），在许多方面都是基础，但作为开发者，我们通常能从自动化测试中获得更多价值。一个好的自动化测试套件允许我们在开发过程中拥有快速的反馈循环，并让我们能够严格控制如何测试应用程序的特定部分。

## 为什么我们需要一本关于 Elixir 测试的书？

Elixir 是一门有趣且相当独特的编程语言。它提供了一些特性和概念，如果你从未接触过类似的东西，可能会觉得难以测试。其中一些特性在其他编程语言中也很常见，但在 Elixir（和 Erlang）中更为突出，例如并发性和不可变性。其他特性，如弹性或 OTP 框架，则更独特地属于 Erlang 和 Elixir，可能难以有效测试。

从更实际的角度来看，Elixir 是一本测试书籍的绝佳语言，因为我们在测试 Elixir 代码时使用的工具和模式在 Elixir 社区中已经相当成熟。原因之一是 Elixir 自带了自己的测试框架 *ExUnit*。我们将深入探索 ExUnit，并学习如何在许多不同情况下使用它，以便在不同层次上测试我们的应用程序。

Elixir 与其“母语” Erlang 紧密相连。正如你可能知道的，Elixir 编译成与 Erlang 相同的字节码，并在 Erlang 虚拟机（通常称为 *BEAM*）上运行。Elixir 代码通常可以无缝调用 Erlang 代码，Elixir 应用程序几乎总是依赖于一些 Erlang 库。然而，测试似乎是这两种语言共同点较少的一个领域。这两种语言使用的工具集和库集交集不多。因此，我们不会真正讨论 Erlang 中的测试，而将完全专注于 Elixir 中的测试。我们认为有必要澄清这一点，因为这两种语言彼此非常接近。

## 本书适合谁

本书是为具有基本 Elixir 背景、希望提高 Elixir 生态系统中测试工具和实践水平的人编写的。我们将略过大多数 Elixir 概念，如语言构造和数据类型、OTP、Ecto 和 Phoenix。我们不会涵盖这些内容，而是学习如何*测试*这些概念和工具。无论你是刚开始使用 Elixir 还是 Elixir 专家，我们相信你都会在本书中学到一些新东西。

## 如何阅读本书

本书的每一章都探讨了 Elixir 中测试的不同方面。

在第 1 章“单元测试”（第 1 页）中，我们将开始学习“最小”类型的测试：单元测试。我们将介绍如何以及何时编写单元测试、在 Elixir 中编写单元测试的工具，以及隔离被测代码的技术。

在第 2 章“集成测试与端到端测试”（第 35 页）中，我们将转向测试系统中相互交互的不同组件。我们将学习如何一起测试组件，以及如何隔离组件以运行更集中的集成测试。我们还将涉及端到端测试，即从外部实体的角度测试整个系统。

在第 3 章“测试 OTP”（第 67 页）中，我们将学习测试 Erlang 和 Elixir 最独特的特性之一：OTP。OTP 和进程在测试方面带来了相当多的挑战。我们将讨论这些挑战，并学习使测试这些抽象概念更容易的技术。

在第 4 章“测试 Ecto 模式”（第 101 页）和第 5 章“测试 Ecto 查询”（第 141 页）中，我们将讨论测试使用 Ecto 框架来验证数据和与数据库交互的代码。Ecto 是 Elixir 领域广泛使用的库，社区已经创建了如何测试使用它的代码的模式。

在第 6 章“测试 Phoenix”（第 155 页）中，我们将介绍 Elixir 最常用的 Web 框架 Phoenix。Phoenix 提供了多个组成部分。我们将学习如何单独测试这些部分，以及如何测试 Phoenix 应用程序的各个部分是否协同工作。

在最后一章，第 7 章“基于属性的测试”（第 187 页），我们将探索一种在测试套件中引入随机性的技术，以便覆盖代码的大量输入，并增加发现不一致性的机会。

注意：本书的章节不必按其排列顺序阅读。例如，如果你特别感兴趣的是测试使用 Ecto 框架的代码，你可以直接跳到第 4 章“测试 Ecto 模式”（第 101 页）。大多数章节都是自包含的。但是，我们建议你按顺序阅读第 1 章“单元测试”（第 1 页）和第 2 章“集成测试与端到端测试”（第 35 页）：这些章节为我们在整本书中使用的术语、工具和技术奠定了基础。

## 关于代码

测试书籍是一种奇特的存在。大多数编程书籍在讨论示例时展示“应用程序代码”，并且经常忽略或很少关注测试。在本书中，我们希望专注于测试，但我们需要应用程序代码，因为如果没有可测试的内容，测试就毫无意义。同时，我们不想专注于应用程序代码，因为这会分散我们想要讨论的内容，即测试。正如我们所说，这是一种奇特的存在。

在整本书中，我们将处理两个主要应用程序。在前三章，第 1 章“单元测试”（第 1 页）、第 2 章“集成测试与端到端测试”（第 35 页）和第 3 章“测试 OTP”（第 67 页）中，我们将处理 Soggy Waffle。Soggy Waffle 是一个从互联网读取给定区域天气预报的应用程序，如果预计未来几小时内有雨，可以发送短信提醒。它不是一个广泛有用的应用程序，但它有助于说明许多 Elixir 测试概念。

在接下来的两章，第 4 章“测试 Ecto 模式”（第 101 页）和第 5 章“测试 Ecto 查询”（第 141 页）中，我们将使用一个非常基础的应用程序，称为 Testing Ecto，来说明如何测试使用 Ecto 框架的应用程序。

第 6 章“测试 Phoenix”（第 155 页）将有一个单独的应用程序，其中的示例涵盖了标准 Phoenix 库提供的不同接口。

最后一章，第 7 章“基于属性的测试”（第 187 页），将不遵循特定的应用程序，以便专注于与基于属性的测试相关的不同概念。

我们将不得不反复“逃离”这些应用程序。我们做出这个选择是因为我们的重点是测试，很多时候我们不得不为这些应用程序编造人为和牵强的功能来讨论一些测试主题。在这些情况下，我们将使用自包含的示例，这些示例允许我们直接讨论一些测试主题，而不会使我们的主要应用程序变得一团糟。

## 在线资源

你可以从 Pragmatic Bookshelf 网站的本书页面获取代码。¹ 我们希望当你发现错误或想到建议时，你会通过本书的勘误页面报告它们。²

我们强烈推荐的一个在线资源是 Elixir 的优秀文档。你可以在 Elixir 的官方网站上找到它。³ 对于本书特别有趣的是 ExUnit 文档，因为我们将大量使用 ExUnit。⁴

如果你喜欢这本书，我们希望你能花时间让其他人知道它。评论很重要，你的一条推文或帖子比我们的十条更有价值！我们都在 Twitter 上，并且经常发推文。Jeffrey 的账号是 @idlehands，Andrea 的是 @whatyouhide。⁵ ⁶ 你也可以给 @pragprog 发消息。⁷

**Andrea Leopardi 和 Jeffrey Matthias**
2021 年 7 月

1. https://pragprog.com/book/lmelixir
2. https://pragprog.com/titles/lmelixir/errata
3. https://elixir-lang.org
4. https://hexdocs.pm/ex_unit/ExUnit.html
5. https://twitter.com/idlehands
6. https://twitter.com/whatyouhide
7. https://twitter.com/pragprog

# 第 1 章

## 单元测试

对于大多数工程师来说，测试体验始于单元测试。单元测试是最容易编写的，因为它们关注点有限，因此通常比涉及应用程序大部分内容的测试（如集成测试）处理更少的复杂性。虽然单元测试不那么复杂，但我们用于它们的测试工具和技能构成了所有测试的基础，使单元测试成为我们探索的完美起点。

许多来到 Elixir 的工程师在其他语言中使用各种测试框架进行单元测试的经验。这些经验大部分可以很好地转移到 Elixir 中，但在 Elixir 中实现某些概念可能有点不同。例如，存根（stubbing）是一种在解释型语言中常见的技术，在编译型的 Elixir 中则更为复杂。Elixir 的函数式特性允许我们扩展构成“单元”的定义，为我们的测试设计提供了新的灵活性。

我们在单元测试中使用的 ExUnit 工具是我们所有测试的基础。虽然集成测试可能会引入额外的工具，但我们所有的测试仍然会以类似于单元测试的结构进行，并使用相同的断言。在本章中，我们将学习如何定义测试的范围、为函数式代码编写测试、学习如何组织测试文件，然后探索一些隔离被测代码的方法。

在本章结束时，你将更好地了解如何在 Elixir 中编写单元测试，并理解如何组织你的应用程序和测试代码，使其更易于维护和编写有效的测试。你将更好地理解你的代码组织如何影响测试，并开始建立如何定义单元测试范围的意识。这些技能将转移到你为 Elixir 代码编写的所有测试中。

我们需要涵盖的第一件事是单元测试的范围。从软件测试开始以来，工程师们一直在讨论如何定义这些测试的范围。

> ### 为什么我们没有在本书中实践测试驱动开发
>
> 测试驱动开发，通常称为 TDD，是一种开发实践，建议你先编写测试，让它们失败（因为你还没有实现代码），然后在编写代码时持续运行它们，直到这些测试通过。这是一种我们经常喜欢使用的常见技术。然而，我们不会在本书中实践 TDD。由于本书的重点是测试，我们将不太关注应用程序代码，并且只使用应用程序代码来为测试概念提供上下文。TDD 与此冲突：如果我们想实践 TDD，我们将不得不从编写测试开始，然后编写应用程序代码以使它们通过。相反，我们将通常向你展示一些我们已经编写的应用程序代码，然后你将与我们一起为该代码编写测试。

### 定义单元测试中的“单元”

单元测试是一种专注于应用程序子集的软件测试，通常移除代码如何使用的整体上下文。常见的单元测试专注于单个函数以及该函数中的逻辑，可能封装其可用的私有函数。有时，将来自多个模块或进程的代码包含在单元测试的范围内更有意义，从而扩展“单元”的范围。保持狭窄的范围有助于更快地发现错误，但学习何时扩展范围可以大大降低代码库和测试的复杂性。如果你的单元测试的范围（即单元本身）可以稍微扩展以包含其他模块，你的测试有时最终会变得更简单、更易于维护，同时仍然提供传统、狭窄范围单元测试的所有好处。

在我们深入探讨何时以及如何扩展单元测试的范围之前，让我们先谈谈我们为什么测试。在设计测试时，我们需要牢记四个目标：

- 证明你的代码做了它应该做的事情。
- 防止破坏性更改（回归）。
- 使查找代码损坏的位置变得容易。
- 编写尽可能少的测试代码。

你可能已经认同前两个目标。然而，后两个目标将指导你选择你的代码应该有多少构成测试范围内的单元。你的测试应该在其范围内为代码画一个*黑盒*，我们称之为被测代码或应用代码。这个黑盒定义了你的测试代码与应用代码交互的位置。在单元测试的情况下，这个黑盒通常将单个函数视为单元。保持范围狭窄的优势在于，如果被测代码出现问题，较小的范围有助于你快速定位问题所在。范围狭窄的缺点是，通常为了隔离被测代码，你需要在测试中编写更多代码，这可能会让人难以理解发生了什么。允许你的测试范围（黑盒）包含一个经过充分测试的功能性依赖，可以帮助你利用狭窄范围的优势，同时避免隔离使用该依赖的代码的一些步骤。

你的测试需要以两种方式与被测代码交互。第一种是更明显的：你的测试将调用一个函数（或发送消息）并传递参数，然后获得一个返回值。第二种更复杂。如果你的代码依赖于代码库中的其他代码，你的测试可能需要拦截外部调用并返回响应，代替依赖执行操作。我们称之为“隔离你的被测代码”。我们将在本章后面介绍代码隔离，但首先我们来看看何时可以避免严格的隔离。下图展示了围绕被测代码绘制的黑盒。

![](img/3bf390407ac3b396ee2a5cff5577d705_19_0.png)

由于被测代码依赖于代码库中的其他代码，测试将不得不处理代码隔离的问题。有多种隔离代码的方法，但所有方法都有代价，通常体现在时间和测试复杂性上。*纯函数式*代码的存在会影响需要隔离的内容。如果一个函数每次使用相同参数调用时都返回完全相同的结果且没有副作用，那么这个函数就是“纯”的。我们将在本章后面详细阐述这一点。当你的依赖是纯函数式的并且本身经过充分测试时，你可以扩展你的黑盒以包含该依赖，如[第4页](#)所示的图表。

![](img/3bf390407ac3b396ee2a5cff5577d705_20_0.png)

测试范围

扩展黑盒使我们能够跳过隔离代码的额外工作，同时不放弃轻松定位故障代码的能力。你的测试仍然紧密聚焦于被测代码，并且——因为你的代码是纯函数式的——你测试代码的环境是完全受控的，防止了不一致的结果。当你能够以这种方式包含依赖时，你的测试更容易编写、理解和维护。因为你的依赖本身经过测试，你可以编写更少的测试代码，同时仍然能够在测试失败时识别代码故障的位置。如果你的依赖测试没有失败，但你在引入它的测试中出现了失败，你就知道故障出在新代码中，而不是你的依赖中。

挑战在于找到何时应该将纯函数式依赖包含在测试范围内的平衡点。培养这种感觉需要一些试错和从痛点中学习。首先扩展你的黑盒以包含这些依赖，然后如果你发现自己在调试代码时遇到问题，再收紧范围。练习将帮助你磨练这种判断力。

现在，让我们学习编写一些测试。

### 使用 ExUnit 进行测试

从一开始，Elixir 就将测试框架 ExUnit 作为核心库的一部分进行开发。因此，我们在生产应用中使用的大部分测试工具都直接来自 Elixir 核心。这意味着如果你有 Elixir 并且熟悉可用的工具，你可以编写有效的测试，而无需引入其他库。

为了学习如何使用 ExUnit，我们将从编写第一个测试开始，然后讨论一些测试理论，特别是测试的阶段。我们将看看如何组织测试文件，然后探索使用常见的 Elixir 习惯用法来最大化测试的有效性。最后，我们将介绍如何设计代码使其组织良好且易于测试。

### 我们的第一个测试

让我们在我们的天气警报应用 Soggy Waffle 中编写第一个测试。Soggy Waffle 调用一个 API 并从中获取数据。然后它将数据标准化为自己的术语和数据结构，供应用程序的其余部分使用。虽然那些对 API 的调用不是本章的重点（但会在[集成和端到端测试](Integration and End-to-End Tests)中介绍），但响应转换是一个很好的可以隔离测试的代码示例。让我们看看我们将要测试的代码。

我们随书提供了 Soggy Waffle 的一个副本。本章我们将展示的大部分应用文件都来自该代码。Soggy Waffle 中的示例测试文件扩展名为 .bak.exs，这样在运行测试时它们不会执行，但它们作为参考存在。如果你想跟着示例编码，你应该在提供的 Soggy Waffle 应用程序内进行，在示例之前在我们指定的位置添加测试文件。

理论上，Soggy Waffle 可以与任何天气 API 配合使用，只要它返回时间戳和该时间戳的天气状况。作为最佳实践，我们的应用程序将 API 响应转换为 SoggyWaffle.Weather 结构体列表，该结构体在 lib/soggy_waffle/weather.ex 中定义，包含两个字段：一个用于时间戳 datetime，另一个用于天气状况是否转化为降雨。

这意味着我们的 ResponseParser 模块将包含特定于我们选择的 API 的大量信息；在本例中，是 openweathermap.org。注意代码中的模块属性以及关于该信息来源的注释。

```
unit_tests/soggy_waffle/lib/soggy_waffle/weather_api/response_parser.ex
defmodule SoggyWaffle.WeatherAPI.ResponseParser do
  alias SoggyWaffle.Weather

  @thunderstorm_ids [200, 201, 202, 210, 211, 212, 221, 230, 231, 232]
  @drizzle_ids [300, 301, 302, 310, 311, 312, 313, 314, 321]
  @rain_ids [500, 501, 502, 503, 504, 511, 520, 521, 522, 531]
  @all_rain_ids @thunderstorm_ids ++ @drizzle_ids ++ @rain_ids

  @spec parse_response(Weather.t()) ::
          {:ok, list(Weather.t())} | {:error, atom()}
  def parse_response(response) do
    results = response["list"]

    Enum.reduce_while(results, {:ok, []}, fn
      %{"dt" => datetime, "weather" => [%{"id" => condition_id}]},
      {:ok, weather_list} ->
        # possible weather codes: https://openweathermap.org/weather-conditions
        new_weather = %Weather{
          datetime: DateTime.from_unix!(datetime),
          rain?: condition_id in @all_rain_ids
        }

        {:cont, {:ok, [new_weather | weather_list]}}
      _anything_else, _acc ->
        {:halt, {:error, :response_format_invalid}}
    end)
  end
end
```

我们的测试需要传入一个形状类似于 API 数据的响应，并且期望响应数据是它定义的 SoggyWaffle.Weather 结构体列表的形状。

现在让我们在提供的 Soggy Waffle 代码中打开一个新的测试文件 test/soggy_waffle/weather_api/response_parser_test.exs，开始编写我们的第一个测试！将下面的代码复制到你的文件中。

```
unit_tests/soggy_waffle_examples/weather_api/response_parser_test.exs
defmodule SoggyWaffle.WeatherAPI.ResponseParserTest do
  use ExUnit.Case
  alias SoggyWaffle.WeatherAPI.ResponseParser
  alias SoggyWaffle.Weather

  describe "parse_response/1" do
    test "success: accepts a valid payload, returns a list of structs" do
      api_response = %{
        "list" => [
          %{"dt" => 1_574_359_200, "weather" => [%{"id" => 600}]},
          %{"dt" => 1_574_359_900, "weather" => [%{"id" => 299}]}
        ]
      }

      assert {:ok, parsed_response} =
               ResponseParser.parse_response(api_response)

      for weather_record <- parsed_response do
        assert match?(
                 %Weather{datetime: %DateTime{}, rain?: _rain},
                 weather_record
               )

        assert is_boolean(weather_record.rain?)
      end
    end
  end
end
```

这是一个相当基础的测试，但已经涉及不少内容。第15行调用了一个断言宏，第18行的列表推导式中也包含了断言。让我们逐一分析每个部分。

> **函数与宏**

ExUnit工具是宏和函数的混合体。从你的角度来看，将它们都视为函数是安全的，但在描述任何特定代码时，我们力求准确。关于宏的更多信息，请查阅Elixir入门指南中关于宏的章节。¹

第15行的assert调用之所以有效，是因为如果函数求值为true或某种"真值"，断言就会通过。在我们的例子中，我们传递的是一个模式匹配。如果模式匹配成功，它会返回匹配该模式的数据，这是"真值"。ExUnit还提供了相反的refute，只有当其参数表达式求值为false或nil时才会通过。但要小心，refute处理模式匹配的方式可能与你预期的不同。如果模式不匹配，会引发MatchError。如果需要，我们很快会找到处理这个问题的方法。另外，不要犯一个常见错误，认为refute会通过空列表（refute []）。refute只有在表达式求值为false或nil时才会通过。[]是空的，但它仍然是一个列表。如果你想断言一个列表为空，请使用Enum.empty?/1。

我们最后要看的部分是第18行的列表推导式。这里有几个值得注意的地方。首先是推导式本身。这里使用列表推导式意味着我们想对多个数据应用相同的断言。使用Enum.each也能达到同样效果，在这种情况下选择列表推导式纯粹是风格选择。使用列表推导式暗示了对我们响应结构的断言——它是可枚举的。如果结果无法迭代，测试将引发Protocol.UndefinedError，揭示出错误的值。匿名函数中的单元素模式更具体地暗示了响应是一个列表。如果我们的代码返回了无法迭代的内容，测试将因Protocol.UndefinedError而失败。

现在让我们看看代码块内的断言。第一个是将match?(%Weather{datetime: %DateTime{}, rain?: _rain}, weather_record)传递给assert。match?/2是另一种进行模式匹配断言的方式。如果你想在模式匹配中使用refute，这就是方法。尽管match?不像使用=那样绑定值，但如果你在模式中的变量前不使用_，你仍然会收到编译警告。这个断言仅关注数据的结构，而不是提供的值。我们的解析器做了不止一件事，将不同职责的测试拆分为多个测试通常是最佳实践。如果你的测试失败，这种方法将引导你更快地找到失败的代码。

代码块中的第二个断言`assert is_boolean(weather_record.rain?)`仍然关注数据的结构，而不是特定值，因为转换天气ID是额外的功能。单元测试通常运行很快，让它们专注于代码的单一方面可以使查找错误更快更容易。这没关系，因为我们很快会添加其他测试，专注于响应中的特定值。

我们的下一步是运行测试看看会发生什么。在应用程序的根级别，运行`mix test`并查看响应。如果测试编写正确，它将通过，你会看到一个代表通过测试的可爱圆点。如果测试没有通过，可能是你某处有拼写错误。产生的错误应该能引导你找到错误。

我们之前提到过会添加更多测试。但在我们这样做之前，让我们深入一些术语，以便为本书其余部分的成功做好准备。

> **不使用Mix运行测试**

虽然ExUnit可以在不使用Mix的情况下工作，但你不太可能发现自己在Mix应用程序之外编写很多（如果有的话）测试。因此，我们将专注于使用Mix及其相关的测试流程。

### 测试剖析

当我们开始单元测试之旅时，让我们建立一些基本词汇和测试理论。软件测试，无论多么复杂，都不超过四个阶段。根据询问对象的不同，它们有不同的名称，因此在本书中，我们将使用*setup*、*exercise*、*verify*和*teardown*。简单的测试可能只有其中两个阶段；复杂的测试可能有重复阶段的循环。有时顺序并不直接，但每个测试都可以分解为这四个阶段。让我们按照它们"通常"发生的顺序逐一查看。

根据测试的范围，setup可以简单到准备数据作为参数传递给被测代码，也可以意味着在某种共享状态（如数据库）中暂存数据。这个阶段非常常见；但在测试纯函数代码时，通常不需要setup。

exercise阶段总是存在的。这是调用运行被测代码的阶段。没有它，就无事可做。

你的测试在verify阶段对代码的行为做出断言。虽然有时与exercise步骤内联，但verify阶段在测试中总是存在的。如果不验证你的代码以某种方式行为，那么，你的测试就毫无意义。

如果你的setup阶段涉及对共享状态的任何影响，你需要在teardown阶段将事物恢复到之前的状态。如果没有共享状态，比如数据库，那么这个阶段就不是必需的。通常使用工具自动处理这一步，比如Ecto的sandbox，但这并不意味着这一步不会发生。通常当出现"随机"测试失败时，是因为测试没有正确地清理设置的数据。

我们提到过阶段的顺序不保证是setup、exercise、verify和teardown。有时测试代码的编写顺序必须与执行顺序不同。最常见的情况是使用测试替身（我们稍后会介绍的概念）时。如果那个测试替身使用了断言，定义它的代码必须在exercise步骤*之前*编写，即使实际的断言直到exercise步骤*之后*才会执行。

早些时候，我们指出复杂的测试实际上可能重复其中一些阶段。当你在单元测试中工作时，如果你看到一个阶段第二次（或之后）出现，这表明你的测试可能做得太多了。然而，用户界面测试可能需要重复阶段，反映用户体验中的连续步骤。我们将在[第6章，测试Phoenix，第155页](https://example.com)中介绍那种测试。在本章和单元测试的背景下，你可以认为测试每个阶段只出现一次。

现在让我们看看如何组织你的测试，以及ExUnit提供了哪些工具来帮助组织测试、分组测试，并使你的测试套件更易于维护。

### 组织你的测试

除了确保我们的代码正常工作外，我们的测试套件还有一个次要目的。如果编写得当，它将成为我们代码的文档来源，包含我们期望代码如何工作的文本描述，以及如何执行代码的工作示例。这听起来像是一个崇高的目标，但稍加组织，这是完全可以实现的。想象一下*未来的你*回顾几个月未见的代码，试图回忆它如何工作以及如何使用它。你的测试套件组织得越好，*未来的你*就越会感激*过去的你*减少了这个挑战的复杂性。仅此一点就可以作为思考测试整体设计的动力。幸运的是，ExUnit附带了一些有用的函数（和宏），允许我们以可读和可维护的方式组织单个文件。

随着我们构建越来越复杂的测试，你会看到这些组织工具出现在我们的例子中。让我们从查看这些工具和代码示例开始，以及你如何使用它们来保持测试套件更易于阅读和维护。

### 描述你的测试

虽然使用扁平组织结构可以拥有可读的测试文件，但ExUnit为我们提供了一个很好的工具来在文件内将测试分组，describe。这个工具允许我们为分组传递描述，并且正如我们很快会发现的，可以将共享共同setup的测试分组。需要注意的是，与其他一些测试框架不同，ExUnit的创建者决定只允许一级分组，因此你不能嵌套describe块。虽然这起初可能看起来违反直觉，但它在组织测试和避免setup的嵌套噩梦之间取得了健康的平衡。

作为一般准则，按函数对测试进行分组是一个好的起点，如下例所示：

```
unit_tests/misc/describe.exs
defmodule YourApp.YourModuleTest do
  use ExUnit.Case

  describe "thing_to_do/1" do
    test "it returns :ok, calls the function if the key is correct"
    test "it does not call the function if the key is wrong"
  end
end
```

你可能已经注意到描述中包含/1来表示元数（函数接受的参数数量）。这是一种风格选择。你可以根据你认为最合乎逻辑的方式对测试进行分组。在本书后面，当我们处理集成测试时，你可能会按它们访问的端点之类的东西对测试进行分组。关键在于使你的测试更易于阅读，以便你（和你的协作者）可以决定什么最有意义。一

一个能帮助你进行设计的指导原则是：你的函数是否有一个共同的初始化设置。

### 初始化设置块

虽然单个测试可以包含自己的初始化代码，但有时你会发现自己一遍又一遍地编写相同的初始化代码。这种情况就是考虑使用初始化设置块的机会。初始化设置块中的代码将在其作用域内的每个测试之前执行。由于该代码与测试设计中的阶段同名，我们将可执行代码称为*初始化设置块*，而将测试阶段称为*初始化设置*。

初始化设置块需要返回一个对后续内容有意义的值。如果初始化设置是在其他地方设置状态，并且没有值在后续测试中有用，那么返回值可以简单如`:ok`。更常见的是，初始化设置块的返回值会传递给它之前的测试。随着 Elixir 和 ExUnit 的成熟，常见的做法是让你的初始化设置返回一个可以在后续测试中使用的值映射。在测试纯函数代码时，这通常是你唯一会使用初始化设置块的时候，因为没有共享状态需要设置。让我们看一个初始化设置块的例子，其中没有改变状态，但我们决定不想为每个测试重新定义相同的匿名函数。

```
unit_tests/misc/callbacks.exs
setup do
  function_to_not_call = fn ->
    flunk("this function should not have been called")
  end

  function_to_call = fn -> send(self(), :function_called) end

  %{bad_function: function_to_not_call, good_function: function_to_call}
end
```

请记住，当你将逻辑提取到初始化设置块中时，它会使单个测试的阅读变得稍微困难一些。并非初始化设置中的每个值都会在每个测试中使用，但如果你将一个值提取到初始化设置块中，它应该在多个测试中使用。在前面的例子中，坏函数和好函数不太可能在同一个测试中使用，因为一个用于成功情况，另一个用于失败情况，但由于每个函数都将被多个测试使用，它们都值得提取到公共初始化设置中。

在测试中接受来自初始化设置的值需要对你的测试定义进行轻微修改：

```
unit_tests/misc/callbacks.exs
test "does not call the function if the key is wrong",
      %{bad_function: bad_function} do
  assert {:error, _} =
    YourModule.thing_to_do(:bad_first_arg, bad_function)
end
```

在测试中添加一个模式作为第二个参数，允许你引入从初始化设置传递过来的任何内容。如果有太多东西被传递进来，以至于解构映射会使你的测试难以阅读，你总是可以只使用一个变量，并在需要时从中提取所需的内容。

```
unit_tests/misc/callbacks.exs
test "does not call the function if the key is wrong", context do
  assert {:error, _} =
    YourModule.thing_to_do(:bad_first_arg, context.bad_function)
end
```

> **选择要移入公共初始化设置的内容**

很容易过度扩展应该移入初始化设置的代码。如果你将太多代码移入公共块，单个测试的目的就很难理解。你可以通过选择能描述你从初始化设置块中接受的内容的名称来避免这种情况。例如，你的变量可以命名为`user_with_completed_profile`而不是`user`。有时，一个较长的名称可以为后续的开发者节省大量工作。

初始化设置的作用域由测试的逻辑分组决定。如果你的初始化设置在`describe`块内部，它将在该`describe`块内分组的测试之前运行。如果它在测试文件的顶部——在任何`describe`块之外——它将在该文件中的所有测试之前运行。

你的初始化设置可以相互叠加。如果你有一个对整个文件通用的初始化设置，但还需要一个针对你的`describe`块的初始化设置，那么`describe`中的初始化设置可以通过向测试参数添加模式来接受从更高层`describe`传递给它的值。

```
setup context do
  additional_value = "example value"
  Map.merge(context, %{additional_value: additional_value})
end
```

添加模式可能很有帮助，但要小心，你应该有选择地决定哪些内容应该移入更高层的初始化设置块，因为你开始将理解每个测试所需的逻辑分散到文件的几个不同区域。能够阅读和理解单个测试而无需查看文件或代码库中的不同位置，这具有很大的价值。

稍后我们将讨论测试用例，这是另一个帮助减少代码重复的构造。它们提供了一层额外的初始化设置，这次是跨多个测试文件的。因为该初始化设置定义在*当前测试文件之外*，所以绝对值得花时间考虑如何组织你的测试，以确保一切易于遵循。即使没有嵌套的`describe`块，如果我们不考虑组织测试时的平衡，我们也会接近可读性和维护的噩梦。

初始化设置的另一个特性可以帮助在减少单个测试或多个初始化设置中的重复的同时，保持测试的清晰度：初始化设置可以接受一个函数名或函数名列表，而不是一个代码块。这些函数应该遵循一个模式，该模式接受现有的上下文（由先前的初始化设置块或函数传递的数据）并返回更新后的上下文，以便它们可以被管道化。正如你在下面的例子中看到的，`with_authenticated_user/1`期望一个来自先前初始化设置函数的数据映射，向该映射添加更多数据，然后返回该映射。

```
unit_tests/misc/setup_with_helper_functions.exs
elixir
def with_authenticated_user(context) do
  user = User.create(%{name: "Bob Robertson"})
  authenticated_user = TestHelper.authenticate(user)
  Map.put(context, :authenticated_user, authenticated_user)
end
```

如果你已经定义了遵循该模式的函数，你可以向初始化设置传递一个要执行的函数列表：

```
unit_tests/misc/setup_with_helper_functions.exs
elixir
setup [:create_organization, :with_admin, :with_authenticated_user]
```

函数按列出的顺序执行。这允许你在不同的初始化设置作用域中重用相同的逻辑，并使你的初始化设置逻辑更接近（在文件中）其使用位置。此功能旨在消除对嵌套`describe`块的需求。当你使用它时，你会发现它是一个相当优雅的解决方案。

虽然初始化设置是大多数场景的正确解决方案，但一些额外的函数可以帮助组织你的测试。

### setup_all

通常你需要一个初始化设置步骤，但你不需要在每个测试之前重复它。如果你的测试在那些步骤只执行一次整个文件的情况下也能正常工作，你可以使用`setup_all`。除了运行频率不同外，`setup_all`的工作方式与`setup`完全相同，这意味着它可以与函数列表、代码块或上下文模式和代码块一起使用。返回值应与你为其他初始化设置函数设置的模式匹配。

```
unit_tests/misc/callbacks.exs
setup_all do
  function_to_not_call = fn ->
    flunk("this function should not have been called")
  end

  function_to_call = fn -> send(self(), :function_called) end

  %{bad_function: function_to_not_call, good_function: function_to_call}
end
```

我们的例子没有做任何需要为每次调用重复的事情。我们定义的函数在不同测试之间不会改变。因此，这个块是`setup_all`的一个很好的候选。`setup_all`不是正确解决方案的情况包括任何基于时间的情况，你需要为每个测试获取新的时间戳，或者需要共享状态然后更改该状态的测试的初始化设置，这将使其对下一个测试不可用。虽然我们不会在本章中介绍，但涉及数据存储的测试是后者的一个很好的例子。当你同时使用两者时，`setup_all`将首先被调用，它返回的上下文将在传递给测试之前传递给`setup`。有关顺序和测试生命周期的更多信息，请查看附录2，测试生命周期，第221页。

### on_exit

我们已经介绍了测试的初始化设置阶段以及允许我们减少初始化设置重复的工具。但 ExUnit 还为我们提供了一个`on_exit`回调，让我们可以以类似的方式组织拆卸阶段。这个回调可以在你的初始化设置块内或单个测试内定义。

```
unit_tests/misc/callbacks.exs
setup do
  file_name = "example.txt"
  :ok = File.write(file_name, "hello")

  on_exit(fn ->
    File.rm(file_name)
  end)

  %{file_name: file_name}
end
```

请注意，初始化设置的返回值仍然是块的最后一行。`on_exit`将返回`:ok`，这可能对你的初始化设置没有用。在这个例子中，

### 创建全面的测试覆盖率

我们已经介绍了一些测试的基础知识，并深入探讨了一些测试理论。为了对文件提供坚实的覆盖，我们需要在此基础上，利用 Elixir 本身的一些特性以及 ExUnit 断言的一些可选功能。这些技能将帮助你用最少的代码编写出最大测试覆盖率的测试，且无需权衡取舍。

### 使用 Setup 块

让我们回到之前留下的 Soggy Waffle 测试，`SoggyWaffle.WeatherApi.ResponseParserTest`。在向响应解析器添加更多测试之前，我们将对现有测试进行一些修改。我们测试中使用的数据是手工编码的。这是一个很好的起点，但我们并不拥有数据的原始来源——天气 API。虽然手工编码的数据易于阅读，但它实际上是来自天气 API 的真实数据的大幅简化版本。如果能使用尽可能真实的数据就好了。为此，我们可以使用一个 fixture 文件。一个简单的 curl 调用到 API 就可以提供一个实际的 JSON 响应负载。我们已将其保存到应用程序中的一个文件，`test/support/weather_api_response.json`。让我们修改测试以使用该数据，而不是我们之前使用的手工值：

```elixir
unit_tests/soggy_waffle_examples/test/soggy_waffle/weather_api/response_parser_test.exs
describe "parse_response/1" do
  setup_all do
    response_as_string =
      File.read!("test/support/weather_api_response.json")

    response_as_map = Jason.decode!(response_as_string)
    %{weather_data: response_as_map}
  end

  test "success: accepts a valid payload, returns a list of weather structs",
       %{weather_data: weather_data} do
    assert {:ok, parsed_response} =
             ResponseParser.parse_response(weather_data)

    for weather_record <- parsed_response do
      assert match?(
               %Weather{datetime: %DateTime{}, rain?: _rain},
               weather_record
             )

      assert is_boolean(weather_record.rain?)
    end
  end
end
```

让我们更新测试以使用一个 setup 块（第 2 行）。在 setup 代码中，你会看到我们正在读取一个 JSON 文件的内容（第 3 行），然后将其解码为一个 Elixir 映射（第 6 行）。这使我们得到的数据解析方式与应用程序的其他部分在传递给 `ResponseParser.parse_response/1` 之前的方式相同。我们现在有了真实数据，所以让我们在测试中使用它。

我们的测试在第 11 行被修改为接受一个测试上下文。这就是数据从 setup 块传递到测试的方式。注意我们解构了映射，以便可以直接访问变量 `weather_data`。之后，我们需要移除旧的数据设置，并将练习调用中的参数替换为新变量（第 12 行）。运行 `mix test`；因为我们的测试专注于数据的结构而不是特定值，所以它应该通过。

以这种方式编写测试是有取舍的。如前所述，我们受益于知道测试数据尽可能真实所带来的安心感。但为此，我们牺牲了测试的一些可读性。我们传入的数据隐藏在另一个 JSON 文件中，这种格式不如简化的 Elixir 映射易于阅读。此外，为了使 fixture 数据可供其他测试使用，我们将其移入了一个 setup 块。

Setup 块对于测试组织和防止测试套件中的重复非常有用，但它们将一些测试设置从测试中移出，并将其移动到文件的其他部分。每当测试的逻辑扩展到测试本身之外时，它就更难阅读和理解。话虽如此，像我们做的一切一样，我们需要决定走哪条路，以及哪种测试设计能给我们提供覆盖率和可读性/可维护性之间的最佳平衡。

### 在测试文件中设置模块属性

既然我们的第一个测试使用了 fixture，我们将添加专注于天气 API 响应中特定值的测试，这意味着我们将不使用 fixture 数据，因为我们不知道特定值。由于被测模块（`SoggyWaffle.WeatherAPI.ResponseParser`）专注于将特定于外部 API 的数据转换为内部数据，因此该模块必须拥有大量特定于该 API 的知识。这体现在模块顶部所有各种天气状况 ID 的形式中。

我们的测试必须具备相同水平的知识，以便能够彻底测试代码。这意味着要在我们的测试文件中添加所有 ID 的副本。将它们放在测试和被测代码都可以访问的地方似乎是个好主意，但这不被鼓励。对该列表的任何意外修改都可能导致我们的测试遗漏一个必要的案例，从而使我们的被测代码在存在缺陷的情况下进入生产环境。当实例分布在测试和被测代码之间时，你应该避免使用“不要重复自己”（DRY）原则。²

在我们的案例中，我们知道不止一个测试可能会使用这些 ID 列表，因此我们将它们作为模块属性添加到测试文件的顶部。

```elixir
unit_tests/soggy_waffle_examples/test/soggy_waffle/weather_api/response_parser_test.exs
@thunderstorm_ids {
  "thunderstorm",
  [200, 201, 202, 210, 211, 212, 221, 230, 231, 232]
}
@drizzle_ids {"drizzle", [300, 301, 302, 310, 311, 312, 313, 314, 321]}
@rain_ids {"rain", [500, 501, 502, 503, 504, 511, 520, 521, 522, 531]}
```

> 2. https://en.wikipedia.org/wiki/Don%27t_repeat_yourself

### 利用列表推导式

准备好迎接一些疯狂的东西了吗？我们将用一个列表推导式来包装我们的新测试。将以下代码添加到你的测试文件中，我们将逐步讲解。保持第一个 `for` 与前面的测试处于相同的缩进级别。

```elixir
unit_tests/soggy_waffle_examples/test/soggy_waffle/weather_api/response_parser_test.exs
for {condition, ids} <- [@thunderstorm_ids, @drizzle_ids, @rain_ids] do
  test "success: recognizes #{condition} as a rainy condition" do
    now_unix = DateTime.utc_now() |> DateTime.to_unix()

    for id <- unquote(ids) do
      record = %{"dt" => now_unix, "weather" => [%{"id" => id}]}

      assert {:ok, [weather_struct]} =
             ResponseParser.parse_response(%{"list" => [record]})

      assert weather_struct.rain? == true
    end
  end
end
```

一旦你添加了代码，运行 `mix test` 以确保你的测试通过。

在讨论列表推导式之前，让我们看看我们在练习步骤中传递给函数的数据。它是一个手工编码的映射。现在我们已经通过传递真实响应测试了我们的代码能正确处理结构化的数据，我们可以相信，如果我们传递结构正确的数据，代码就能正常工作。负载已被提炼为代码关心的部分：一个带有 `"dt"` 和 `"weather"` 键的映射，其中 ID 嵌套在 `"weather"` 键下的映射列表中。保持输入负载如此小将有助于我们保持测试更易于理解。此外，因为我们在测试文件内部（在这种情况下是在测试内部）定义值，所以我们可以安全地对特定值进行断言，而不用担心难以维护的测试。

列表推导式实际上添加了三个新测试，每个测试对应我们感兴趣的一种天气状况：雷暴、毛毛雨和降雨。当你有几乎相同的测试但希望错误分开时，列表推导式很有用。你会看到我们不得不使用 `unquote`，³ 一个元编程宏，以便访问测试内部的信息。这可能会特别令人困惑，因为它不在 `quote` 块内，但它有效，并且它是我们将在本书中介绍的唯一一个元编程片段。你需要

> 3. https://hexdocs.pm/elixir/Kernel.SpecialForms.html#unquote/1

---

**文档测试在哪里？**

Elixir 将文档视为一等公民，这是其他语言很少做到的。任何编写 Elixir 代码的人都被鼓励为其公共函数添加文档。该功能的一部分是文档测试。虽然它们的名字里有“测试”，但它们实际上是确保文档中的示例是最新的工具。我们衷心鼓励你了解更多关于文档测试的知识，但我们认为它们超出了本书的范围，因为文档测试不是测试套件的一部分，并且不专注于代码的行为，而是专注于文档的准确性。如果你想深入了解，Elixir 的入门指南对文档测试的解释非常出色。

> a. https://elixir-lang.org/getting-started/mix-otp/docs-tests-and-with.html#doctests

需要有一种方法为每次迭代提供唯一的测试名称，就像我们目前在测试名称中使用条件的方式一样。如果这些测试中有任何一个失败，ExUnit的输出会告诉你具体是哪个测试，从而更容易定位问题。

1) test parse_response/1 success: recognizes drizzle as a rainy condition
(SoggyWaffle.WeatherAPI.ResponseParserTest)
test/soggy_waffle/weather_api/response_parser_test.exs:32

### 编写自定义测试失败消息

虽然列表推导式让我们能用更少的测试代码覆盖更多测试用例，但它们也存在使错误信息模糊化的风险。如果你的测试失败了，却无法判断它是在对哪些值进行断言，你就得花时间调试失败原因。在我们刚编写的测试中，当雨的值错误时，我们如何知道当时测试的是哪个ID呢？让我们更新那个断言，使用自定义失败消息：

```
unit_tests/soggy_waffle_examples/test/soggy_waffle/weather_api/response_parser_test.exs
Line 1  for {condition, ids} <- [@thunderstorm_ids, @drizzle_ids, @rain_ids] do
2    test "success: recognizes #{condition} as a rainy condition" do
3      # <<test body>>
4
5      assert weather_struct.rain? == true,
6            "Expected weather id (#{id}) to be a rain condition"
7    end
8  end
```

通过添加带有字符串插值的自定义错误消息（第6行），现在如果测试失败，我们就能获得所需的所有信息。拥有这些信息非常重要，否则将无法看出是哪段具体代码导致了测试失败。在设计测试时，请花时间确保失败消息能直接指向问题所在。这不会花太多时间，你或你的队友以后会感谢你的。

1) test parse_response/1 success:
recognizes drizzle as a rainy condition
(SoggyWaffle.WeatherAPI.ResponseParserTest)
test/soggy_waffle/weather_api/response_parser_test.exs:32
Expected weather id (300) to be a rain condition
code: for id <- unquote(ids) do

### 覆盖所有用例

虽然我们将在后面的章节讨论基于属性的测试，但通常我们不需要ExUnit和Elixir之外的任何东西来覆盖其余的用例。我们已经为那些会返回true表示下雨的条件添加了测试，但现在我们需要一个测试来确保没有其他代码会生成true值。在你的文件中添加另一个测试，使用以下代码：

```
unit_tests/soggy_waffle_examples/test/soggy_waffle/weather_api/response_parser_test.exs
Line 1 test "success: returns rain?: false for any other id codes" do
-    {_, thunderstorm_ids} = @thunderstorm_ids
-    {_, drizzle_ids} = @drizzle_ids
-    {_, rain_ids} = @rain_ids
5    all_rain_ids = thunderstorm_ids ++ drizzle_ids ++ rain_ids
-    now_unix = DateTime.utc_now() |> DateTime.to_unix()
-
-    for id <- 100..900, id not in all_rain_ids do
-      record = %{"dt" => now_unix, "weather" => [%{"id" => id}]}
10
-      assert {:ok, [weather_struct]} =
-               ResponseParser.parse_response(%{"list" => [record]})
-
-      assert weather_struct.rain? == false,
15             "Expected weather id (#{id}) to NOT be a rain condition."
-    end
-  end
```

是时候再次运行测试（mix test）以确保你的测试是绿色的了。定期运行测试始终是一个好方法，可以避免在意识到有问题之前陷入太深的困境。

这些测试非常全面，因为它们测试了所有可能的正值。我们之所以能做到这一点，是因为我们有一个已知的、有限的雨天天气ID列表。我们没有同样全面的非雨天ID列表。因此，查看API文档后，我们将可能返回的代码范围缩小到了100到900之间。我们再次使用了列表推导式，但这次我们使用了列表推导式的过滤功能，动态构建一个包含100到900之间所有ID的列表，*除了*那些我们知道是雨天ID的（第8行）。尽管这意味着我们要测试很多值，但由于我们的代码是纯函数式的，测试仍然会运行得相当快。我们再次为自己提供了自定义错误消息，以确保如果此测试失败，我们知道是哪个ID导致了失败。

这个测试本可以使用我们讨论过的两种列表推导式方式中的任何一种（为每个值创建一个新测试或一个新断言），两者各有优缺点。生成新测试将消除对自定义错误消息的需求，但它会增加实际运行的测试数量。当你决定列表推导式是合适的工具时，由你来决定哪种方式对你最有意义。

### 测试错误情况

我们编写的每个测试都集中在成功情况上。我们在测试名称的开头添加“success”和“error”以帮助在心理上对它们进行排序，但这是对无法在测试中嵌套describe块的一种风格选择。现在让我们看看我们的代码可能不会返回成功响应的地方，在这种情况下是由于输入数据错误。由于我们想在不同的测试中测试不同的功能，让我们选择格式错误的天气数据。

我们的应用程序相当小，不打算用于面向客户的生产环境。如果是的话，我们将有更多的测试，并会利用Ecto Schema和Changeset函数。我们将在第4章“测试Ecto模式”（第101页）中介绍相关示例。现在，我们将添加一些基本的覆盖，理解一旦你完成本书，你将有更好的工具来为有效载荷编写更好的验证测试。在同一个describe块内添加一个新的测试；但这次，它是一个“error”测试：

```
unit_tests/soggy_waffle_examples/test/soggy_waffle/weather_api/response_parser_test.exs
test "error: returns error if weather data is malformed" do
  malformed_day = %{
    "dt" => 1_574_359_200,
    "weather" => [
      %{
        "wrong_key" => 1
      }
    ]
  }

  almost_correct_response = %{"list" => [malformed_day]}

  assert {:error, :response_format_invalid} =
         ResponseParser.parse_response(almost_correct_response)
end
```

再次使用mix test运行你的测试。

相比之下，这个测试几乎很无聊。它之所以简单，是因为我们已经有一个测试断言，如果我们向被测代码传递良好的数据，代码会正确解析它。因此，我们只需要关注一件小事，一个缺失的“id”键。值得注意的是，通过选择将错误键命名为“wrong_key”，我们使测试具有了自文档性。像这样的小机会在你的测试中随处可见。

我们将在文件中再添加一个测试，以覆盖有效载荷中缺失的日期时间。在同一个describe块中添加这最后一个测试：

```
unit_tests/soggy_waffle_examples/test/soggy_waffle/weather_api/response_parser_test.exs
test "error: returns error if timestamp is missing" do
  malformed_day = %{
    # wrong key
    "datetime" => 1_574_359_200,
    "weather" => [
      %{
        "main" => 1
      }
    ]
  }

  almost_correct_response = %{"list" => [malformed_day]}

  assert {:error, :response_format_invalid} =
         ResponseParser.parse_response(almost_correct_response)
end
```

这个测试与前一个测试几乎相同；但因为它测试的是被测代码功能的不同部分，所以我们将其保留为单独的测试，而不是想办法使用列表推导式来DRY（不要重复自己）它们。如果你将测试视为文档，那么你的测试名称就是顶层参考，合并那些不专注于同一事物的测试会移除你的一部分文档。

现在我们已经介绍了测试的结构并编写了一个全面的测试文件，是时候开始看看我们代码的设计如何影响测试的设计了。我们将从测试纯函数开始。

### 测试纯函数

最简单的测试代码是纯函数。⁴ 如果一个函数每次使用相同的参数调用时都返回完全相同的结果，并且没有副作用，那么这个函数就是“纯”的。如果一个依赖项可以改变结果，那么这个函数就不是纯的。在测试纯函数时，测试可以专注于输入的数据——函数参数——以及响应。仅此而已。

对于纯函数，我们唯一需要的设置是为参数准备数据。测试的执行步骤是函数调用，传递输入参数。验证阶段只是对响应进行断言，而且只针对响应。没有清理步骤，因为设置只是创建参数，这些参数在测试之外没有影响。让我们看一些纯函数测试的例子。

4. https://en.wikipedia.org/wiki/Pure_function

到目前为止，我们测试过的唯一一个函数 `SoggyWaffle.WeatherAPI.ResponseParser.parse_response/1` 是一个纯函数。我们的测试无需担心副作用，并且无论运行多少次，它们总能从被测代码中获得相同的响应。

虽然测试纯函数很简单，但大多数应用程序不可能完全由纯函数组成，因此我们必须研究两种测试有状态代码的策略：将逻辑移入纯函数，或设计函数以使用可用的依赖注入方法之一，从而隔离我们的代码。我们将首先探讨将逻辑移入纯函数，然后开始深入研究代码隔离。

### 重构为纯函数

当你有一个非常难以测试的模块时，如果可行的话，将尽可能多的逻辑重构为纯函数是简化测试的最简单方法。我们将在[第3章，测试OTP，第67页](#)的GenServer部分深入探讨一个这样的例子，但在继续之前，让我们确保理解基本思想。当代码有外部依赖时，它很少直接传递该依赖的值。大多数情况下，它会调用依赖，然后在返回函数调用结果之前对响应进行操作。你的代码对该数据的操作越多，它就越适合将逻辑重构为纯函数。

让我们看一个函数的可视化表示，该函数既调用依赖，又在返回响应之前操作该数据。

![](img/3bf390407ac3b396ee2a5cff5577d705_39_0.png)

我们图中标记为“操作数据”的部分是更改数据而没有任何外部依赖的代码。如果代码的结果差异很大，测试这个函数可能会相当痛苦，这取决于从依赖返回的数据。每个测试，对于逻辑可能表现的每种方式，都必须使用某种机制来保证依赖返回可预测的、已知的响应。我们将在下一节讨论一种实现方式，但另一种选择是重构你的代码，将特定部分的逻辑（“操作数据”）从函数中提取出来，放入一个新的纯函数中。这样，它就成为我们原始函数的一个新依赖，如下图所示。

![](img/3bf390407ac3b396ee2a5cff5577d705_40_0.png)

这看起来可能使事情变得更复杂，但事实并非如此。我们所做的只是将该代码提取到一个我们可以轻松测试的地方，进行多个测试，每个测试都有简单的设置或无需设置、一个执行阶段和一个验证阶段。当我们学习隔离代码时，你会更好地理解我们能够避免的复杂性。一旦那个单独的逻辑片段经过充分测试，它现在就可以被视为可以安全地放入我们原始函数的测试黑盒中。我们知道该代码有效，并且每次给定相同的输入时，它的行为都是一致的。我们不再需要弄清楚如何创建场景让原始依赖返回不同的值，并且可以减少测试原始函数所需的测试数量。

重构为纯函数适用于你想将逻辑提取到现有模块的新函数中，或者提取到新模块的新函数中。唯一需要记住的是，它必须是一个公共函数，并且需要经过充分测试。

在本章前面，我们测试了 `SoggyWaffle.WeatherAPI.ResponseParser`。然后我们讨论了纯函数，并以 `SoggyWaffle.WeatherAPI.ResponseParser.parse_response/1` 为例。该模块仅被另一个模块 `SoggyWaffle` 使用。我们本可以很容易地将所有响应解析逻辑保留在 `SoggyWaffle` 内部。那看起来会像这样：

```elixir
unit_tests/soggy_waffle_examples/overloaded_soggy_waffle.ex
defmodule SoggyWaffle do
  alias SoggyWaffle.Weather

  @thunderstorm_ids [200, 201, 202, 210, 211, 212, 221, 230, 231, 232]
  @drizzle_ids [300, 301, 302, 310, 311, 312, 313, 314, 321]
  @rain_ids [500, 501, 502, 503, 504, 511, 520, 521, 522, 531]
  @all_rain_ids @thunderstorm_ids ++ @drizzle_ids ++ @rain_ids

  def rain?(city) do
    with {:ok, response} <- SoggyWaffle.WeatherAPI.get_forecast(city) do
      weather_data = parse_response(response)
      SoggyWaffle.Weather.imminent_rain?(weather_data)
    end
  end

  defp parse_response(response) do
    # «解析逻辑»
  end
end
```

代码组织并不糟糕，模块也不是很大。由于预计这个应用程序不会增长太多，这很可能是可维护的。事实上，代码看起来几乎简单得具有欺骗性。它从API获取数据（非纯函数），解析数据（纯函数），然后检查是否下雨（纯函数）。

从代码设计的角度来看，这个函数协调了三种不同类型的工作。保持协调其他函数响应的函数内部逻辑尽可能轻量是一个好的实践。除了良好的软件设计之外，测试一个协调多种逻辑的函数即使在其自身逻辑不多时也是一个挑战。如果条件在内部逻辑之前可以变化，你将不得不编写测试来设置每个条件，以确保你的测试正确地执行了该代码。这个场景的所有方面都指向重构为纯函数，就像我们对 `SoggyWaffle.WeatherAPI.ResponseParser` 所做的那样。

唉，很多时候我们无法清楚地划分哪些可以提取到新函数中。在这种情况下，我们仍然有另一个工具可以用来创建一个受控环境来执行我们的代码。我们可以为依赖创建一个替代品，隔离我们的代码。让我们接下来探讨这个方法。

### 隔离代码

我们可以采用多种策略来测试我们的代码，以消除外部变量，控制被测代码必须执行的环境，并允许我们期望特定的结果。我们将介绍最简单的方法——注入依赖并创建基本的替代品（测试替身）——以便为你的测试工具箱增加另一个选项。

### 依赖注入

在我们利用依赖注入来隔离被测代码的行为之前，让我们先定义一下依赖注入。依赖是你的代码所依赖的任何代码。依赖注入（通常缩写为DI）是一个花哨的名称，指任何允许你的代码使用依赖而无需硬编码依赖名称的系统，允许任何满足契约的代码单元被使用。在Elixir中，我们有两种常见的注入依赖的方式：作为函数的参数和通过应用程序环境。在我们的测试中利用DI允许我们创建行为可预测的替代依赖，使测试能够专注于被测代码内部的逻辑。

将依赖作为参数传递是单元测试中注入依赖的更常见方式，这也是我们将首先关注的风格。在后面的章节中，我们将介绍通过应用程序环境进行依赖注入，以及Mox，一个帮助创建测试替身的工具。

> **测试替身术语**
>
> 在本章中，我们将用于测试目的的生产代码替代品称为“测试替身”。这包括可以返回规定结果甚至断言它被调用的代码，无论是否带有特定参数。我们将在下一章深入探讨不同类型的替身。

### 将依赖作为参数传递

将依赖作为参数传递就像听起来那样直接，通常是最简单的解决方案。我们可以选择传递一个函数或一个模块作为参数。当你像下面的代码那样注入一个模块时，它必须满足一个隐式契约。否则调用该代码将引发异常。`SoggyWaffle` 模块已被编写为允许传入一个天气预报函数：

```elixir
unit_tests/soggy_waffle/lib/soggy_waffle.ex
Line 1
defmodule SoggyWaffle do
  alias SoggyWaffle.WeatherAPI
  def rain?(city, datetime, weather_fn \ &WeatherAPI.get_forecast/1) do
    with {:ok, response} <- weather_fn.(city) do
      {:ok, weather_data} =
```

### 对依赖注入的更精细控制

注入整个函数的另一种替代方案是传入单个值。你可能在代码中看到的一个例子是，当外部依赖是系统时间时。如果你的被测代码需要对系统时间进行某些操作，除非你能控制系统时间，否则你的测试很难断言已知的响应或值。虽然在某些语言中控制代码的系统时间概念很容易，但在 Elixir 中并非如此。这使得这种场景成为注入单个值的完美候选。以下代码允许注入一个值，但如果未传递参数，则默认使用函数调用的结果：

```elixir
# unit_tests/soggy_waffle/lib/soggy_waffle/weather.ex
defmodule SoggyWaffle.Weather do
  @type t :: %__MODULE__{}

  defstruct [:datetime, :rain?]

  @spec imminent_rain?([t()], DateTime.t()) :: boolean()
  def imminent_rain?(weather_data, now \\ DateTime.utc_now()) do
    Enum.any?(weather_data, fn
      %__MODULE__{rain?: true} = weather ->
        in_next_4_hours?(now, weather.datetime)

      _ ->
        false
    end)
  end

  defp in_next_4_hours?(now, weather_datetime) do
    four_hours_from_now =
      DateTime.add(now, _4_hours_in_seconds = 4 * 60 * 60)

    DateTime.compare(weather_datetime, now) in [:gt, :eq] and
      DateTime.compare(weather_datetime, four_hours_from_now) in [:lt, :eq]
  end
end
```

查看第 7 行的函数签名，我们可以看到，如果没有传入值，`DateTime.utc_now/0` 的结果将绑定到变量 `datetime`。我们的测试将传入一个值，覆盖默认值，但代码在生产环境中运行时将使用当前时间。通过允许我们的函数接受一个已知的时间，我们可以消除不确定性。在生产环境中运行时，你的代码永远不会被传入另一个值，但测试它变得容易多了。我们的测试现在可以创建一个受控环境来测试我们的代码。

```elixir
# unit_tests/soggy_waffle_examples/test/soggy_waffle/weather_test.exs
defmodule SoggyWaffle.WeatherTest do
  use ExUnit.Case
  alias SoggyWaffle.Weather

  describe "imminent_rain?/2" do
    test "returns true when it will rain in the future" do
```

在这里，第 3 行，我们提供了一个函数引用作为注入依赖的默认参数。这种模式允许我们在执行期间不必传入真实的依赖，同时允许我们在测试期间传入一个替身。当你有一个复杂的依赖，即使在相同的测试设置中也可能返回不一致的结果时，注入函数是一个可以使用的工具。注入替身允许你消除未知因素，并为你的被测代码提供一个一致的测试环境。注入整个模块（我们将在下一章探讨）在你的代码将调用该模块的多个函数时可能很有用。

在我们的代码中，另外两个依赖 `SoggyWaffle.WeatherAPI.ResponseParser` 和 `SoggyWaffle.Weather` 是纯函数式的，并且分别经过了良好的测试。因此，我们可以通过不担心为这些依赖注入替身来节省额外的工作。它们永远不会产生不同的结果。我们需要从测试场景中移除的代码部分（这就是我们称之为代码隔离的原因）是第 4 行对天气 API 的调用。它很容易根据代码执行的时间返回不同的结果，从而阻止我们的测试能够期望精确的结果。

现在我们添加了注入依赖的机制，让我们编写一个可以利用该机制来创建结果应该始终相同的场景的测试。将以下测试文件（`test/soggy_waffle_test.exs`）添加到你的应用程序中。

```elixir
# unit_tests/soggy_waffle_examples/test/soggy_waffle_test.exs
defmodule SoggyWaffleTest do
  use ExUnit.Case

  describe "rain?/2" do
    test "success: gets forecasts, returns true for imminent rain" do
      now = DateTime.utc_now()
      future_unix = DateTime.to_unix(now) + 1
      expected_city = Enum.random(["Denver", "Los Angeles", "New York"])
      test_pid = self()

      weather_fn_double = fn city ->
        send(test_pid, {:get_forecast_called, city})

        data = [
          %{
            "dt" => future_unix,
            "weather" => [%{"id" => _drizzle_id = 300}]
          }
        ]

        {:ok, %{"list" => data}}
      end

      assert SoggyWaffle.rain?(expected_city, now, weather_fn_double)

      assert_received {:get_forecast_called, ^expected_city},
                      "get_forecast/1 was never called"
    end
  end
end
```

这个测试的主要特点是第 11 行定义和使用了函数风格的测试替身 `weather_fn_double`。它符合 `SoggyWaffle.WeatherAPI.get_forecast/1` 的契约，但与真实函数不同，它总是返回完全相同的响应。现在我们的测试可以断言特定的值，帮助我们了解被测模块 `SoggyWaffle` 的行为是否正确。

但请注意，测试替身不仅满足契约，它还有一个机制来报告函数被调用，并将传递给它的参数发送回测试，如第 12 行所示。当替身被调用时，模块将向测试进程发送 `{:get_forecast_called, city}` 消息。

第 26 行的测试代码确保函数被调用，但它也确保传递了正确的值。我们称这种测试风格为期望。这样，如果该依赖从未被调用，测试将失败。这种期望在你的代码有预期的副作用并且你的测试关心确保它发生时最为有用。诚然，我们的测试只是通过函数调用进行查询，因此在这种情况下期望并非完全必要，但它仍然很好地说明了如何向测试替身添加期望。

在继续之前，这个测试的其他一些特点值得注意。被测代码在其业务逻辑中使用了时间比较，实际上是在一个函数式依赖 `SoggyWaffle.Weather` 中。因为我们没有将 `SoggyWaffle` 与该依赖隔离，所以时间比较的知识现在已经渗透到了测试 `SoggyWaffle` 所需的知识中。这与我们之前关于定义测试单元或黑盒的讨论有关。因为 `SoggyWaffle.Weather` 经过了良好的测试，采用这种方法几乎没有缺点，因为从长远来看，它将更容易理解和维护，这是我们设计测试时的一个非常重要的优先事项。

匿名函数在第 11 行定义在测试内部，而不是在同一文件中定义一个命名函数，因为它需要访问绑定到 `future_unix` 的值。此外，我们必须在函数*外部*定义测试的进程 ID（或 PID），因为 `self()` 直到函数在被测代码的进程中执行时才会被求值，而该进程可能具有与我们测试不同的 PID。因为匿名函数在 Elixir 中是闭包，所以 `future_unix` 的值在函数执行时是函数的一部分。对 `self()` 的调用在匿名函数定义时求值，其值是该测试进程的 PID。利用闭包是函数风格依赖注入的优势之一。我们稍后将研究其他提供类似能力的 DI 工具。

这个测试最后一个值得注意的特点与依赖注入无关，是第 8 行使用随机数据。当测试数据是附带的，意味着它不应该改变你的代码的行为时，尽量避免使用硬编码值。

在第一次编写测试时不要担心这个问题。但在你认为测试完成之前，我们建议你寻找可以将硬编码值切换为随机数据的地方。虽然你并不想尝试用可能传递给它的每个可能值来测试你的代码（这更符合基于属性的测试，在[第 7 章，基于属性的测试，第 187 页](#)中介绍），但有可能意外地编写出仅对单个特定输入通过的代码。这显然不理想，因此最好选择容易实现的目标，为传入的内容添加一点变化。在这种情况下，测试所有城市选项没有好处，因为字符串本身的值不会改变任何事情：它只是被传递给天气函数。我们的测试关心的是正确的值被传递给我们注入的替身。虽然我们有一个硬编码的可能城市列表，但有一些库可以帮助生成随机数据，比如 Faker。⁵ 但即使像我们这里这样在本地处理，你也能获得好处，而无需引入新的依赖。

但要小心。追求这样的动态测试可能会走得太远，使你的测试难以理解和维护。此外，测试*必须*有一种方法来知道它使用的是什么数据，并且断言应该能够考虑到这一点。

> 5. https://hex.pm/packages/faker

```markdown
now = datetime_struct(hour: 0, minute: 0, second: 0)
one_second_from_now = datetime_struct(hour: 0, minute: 0, second: 1)

weather_data = [weather_struct(one_second_from_now, :rain)]

assert Weather.imminent_rain?(weather_data, now) == true
end
```

我们测试的代码完全基于时间，“未来”这个概念至关重要。通过传入一个值，我们能够严格控制代码执行的条件，将被测代码与其依赖项——系统时间（通过 `DateTime.utc_now/0`）——隔离开来。这一点尤其重要，因为我们需要确保代码执行时的“现在”与传入函数的天气数据中的时间保持一致。

请注意“现在”与天气数据之间那一秒的差异。这是一种称为边界测试的实践。我们的代码在寻找未来的值，而我们让未来尽可能地接近边界，这样我们就能确定任何比这更近的时间点也会通过测试。虽然从技术上讲，我们的数据可以是未来一微秒，但应用程序从天气 API 获取的数据粒度只到秒，因此我们将坚持使用大多数人更熟悉的时间单位——秒。每当为进行比较的代码编写测试时，你都应该努力在边界处进行测试。如果你处理任何基于时区的逻辑，这一点就更为重要，因为测试点离边界太远可能会隐藏错误的时区逻辑。

在我们的测试中，调用了两个辅助函数：`datetime_struct/1` 和 `weather_struct/2`。它们可以相当容易地解释：`datetime_struct/1` 返回一个 `%DateTime{}` 结构体，除了小时、分钟和秒的覆盖值外，所有值每次都相同；而 `weather_struct/2` 返回 `SoggyWaffle.Weather` 结构体，其定义与我们应用程序中同名模块中的定义一致。这些函数使我们能够以一种提高测试可读性的方式轻松构建测试数据。让我们看看这些辅助函数的定义：

```elixir
unit_tests/soggy_waffle_examples/test/soggy_waffle/weather_test.exs
defp weather_struct(datetime, condition) do
  %Weather{
    datetime: datetime,
    rain?: condition == :rain
  }
end

defp datetime_struct(options) do
  %DateTime{
    calendar: Calendar.ISO,
    day: 1,
    hour: Keyword.fetch!(options, :hour),
    microsecond: {0, 0},
    minute: Keyword.fetch!(options, :minute),
    month: 1,
    second: Keyword.fetch!(options, :second),
    std_offset: 0,
    time_zone: "Etc/UTC",
    utc_offset: 0,
    year: 2020,
    zone_abbr: "UTC"
  }
end
```

不过要小心，因为像这样的辅助函数可能会成为维护的噩梦。在为测试编写辅助函数时，尽量将它们定义在与使用它们的测试相同的文件中，并尽量保持功能简单，使用清晰、有解释性的名称。如果你设计辅助函数的签名是为了增强测试的可读性，那就更好了。以我们的 `datetime_struct/1` 为例，它接受一个关键字列表作为参数，让调用本身就能突出返回值的关键信息。

这些键并非必需，因为使用普通值也足够了，但它们使得理解第 30 页 `SoggyWaffle.WeatherTest` 代码示例中测试主体第 7 行和第 8 行返回值的差异变得相当容易。所有其他值都将相同。相比之下，`weather_struct/2` 只接受普通值；但通过有意为之的参数命名（包括变量名和原子值），仍然使调用易于理解。

对于单元测试，通过 API 注入依赖项将有助于保持代码整洁，并使测试易于编写和控制。当你转向处理集成测试时，你将需要探索其他依赖注入方法，因为你不一定能像单元测试那样从测试中传入依赖项。这两种注入依赖项的方法都简单易懂。最终，这是使用它们的最佳理由。

## 总结

在编写了我们的第一个测试之后，我们深入探讨了如何定义单元测试的范围。然后我们探索了 ExUnit 提供的用于组织测试的工具，并以设计代码使其更具可测试性的方式完成了我们的探索：重构为纯函数或利用依赖注入。我们创建的基础——组织测试文件、理解测试的各个阶段、将列表推导与断言相结合，以及设计可测试的代码——将作为本书所有后续概念的起点。

在下一章中，我们将通过集成测试来扩展测试黑盒的范围。你将看到在测试应用程序的大部分功能时，大多数模式是如何扩展的。

# 第 2 章

## 集成测试与端到端测试

在现实世界中，我们的应用程序很少仅由纯函数组成。更常见的是，一个生产应用程序由许多相互交互的组件构成，而且最重要的是，它们还与外部系统交互。我们希望确信所有组件都能协同工作，并且与外部系统的集成能够正确运行。然而，在这种情况下，测试变得更加复杂。例如，假设我们的应用程序使用 Twitter API 来发送状态更新作为推文。我们如何以自动化的方式测试这种行为，而不发布任何推文？我们如何避免超过 Twitter 施加的速率限制？这类问题要求我们重新思考当可移动部件数量增加时，如何编写可重现和自动化的测试。

在本章中，我们将学习如何为 Elixir 系统设计测试，这些系统的不同组件相互交互并与外部系统交互。这些知识，加上我们在前几章学到的内容，将使我们能够从简单函数和模块的角度，以及系统组件之间的交互角度来测试一个系统。

我们将首先快速了解覆盖同一应用程序内不同组件之间交互的集成测试。然后我们将转向更困难的部分，测试我们的应用程序与外部系统的交互。我们将讨论测试外部依赖项的不同技术，并了解 Elixir 及其生态系统提供的用于帮助完成此任务的工具。

### 什么是集成测试？

覆盖不同组件（无论是外部系统还是应用程序的不同部分）集成的测试通常被称为*集成测试*。在本书中，当我们使用术语“集成测试”时，我们指的是覆盖调用系统或外部系统两个或更多部分的代码的测试。集成测试对于测试系统至关重要。单元测试让你确信你的函数和模块行为正确；但你需要测试你的系统作为一个整体是否正常工作，为此你需要测试系统组件之间的粘合剂。让我们从一个集成测试的例子开始。

基于 HTTP 的 Web 应用程序中的一个常见场景是拥有一个路由器，它根据请求 URI 将请求路由到不同的函数。这些函数通常包含在称为*控制器*的模块中。控制器函数负责对请求数据进行任何必要的操作，制定输出，并将响应发送回客户端。路由器和控制器的代码可能如下所示：

```elixir
integration_tests/pseudocode_controller_and_router.ex
defmodule MyApp.Router do
  route("POST", "/perform_action", {MyApp.Controller, :perform_action})
end

defmodule MyApp.Controller do
  def perform_action(connection, params) do
    parsed_params = parse_params(params)
    action_result = perform_action(parsed_params)
    response = build_response(action_result)
    send_response(connection, response)
  end
end
```

我们知道如何编写单元测试。我们可以对单一功能进行单元测试，例如输入处理（`parse_params/1`）、控制器执行的独立操作（`perform_action/1`）以及构建响应（`build_response/1`）。这将使我们确信各个部分工作正常，但我们不能确信这些部分能很好地协同工作：我们需要测试这些部分的*集成*。为了进入正确的思维框架，想想一架飞机。你可以测试飞机外壳的金属是否抗弯曲，发动机是否正确启动，以及飞机的形状是否适合飞行。但如果飞机没有经过实际飞行测试，你会跳上去吗？

集成测试背后的理念是相同的。我们希望测试我们的组件是否能正确协同工作，即使我们确信组件本身能正常工作（这要归功于单元测试）。在我们的 Web 路由器和控制器示例中，我们希望有一个集成测试，模拟一个带有原始参数的 HTTP 请求到 `/perform_action` 端点，然后断言控制器返回的响应是正确的。

```elixir
integration_tests/pseudocode_controller_and_router_test.exs
defmodule IntegrationTest do
  use ExUnit.Case
```

test "POST /perform_action" do
  params = %{"some" => "params"}
  response = simulate_http_call("POST", "/perform_action", params)
  assert response.status == 200
  assert response.body == "OK"
end
end

处理同一系统内组件集成的集成测试，例如本例中的路由器和控制器，是最简单的集成测试类型。所有事情都发生在一个你可控的系统中，因此行为是可预测的。困难始于我们需要测试系统如何与*外部*组件交互时。接下来我们来看看这一点。

### 针对真实外部依赖进行测试

许多应用程序会与数据库、其他服务或第三方API进行交互。这使得集成测试变得更加困难，因为我们现在必须处理其他正在运行的系统，以便设计和运行我们的集成测试套件。处理测试中的外部依赖主要有两种方法：我们可以使用真实的依赖，或者我们可以用一个*替代*该依赖的东西来替换它。在本节中，我们将探讨如何通过在测试套件中使用实际依赖来测试外部依赖，然后在下一节中讨论依赖替代。我们还将提供一些关于何时适合使用每种解决方案的指导。

假设我们的应用程序由一个数据库支持。数据库是应用程序的外部依赖，因为它不是在应用程序内部运行的。就我们的目的而言，我们可以将其视为一个黑盒子，如果使用得当，我们可以假设它能正常工作。让我们想象一下，我们的应用程序使用这个数据库来存储博客文章，并提供一个HTTP API作为创建文章的接口。我们有一个表示文章的Article结构体：

```
integration_tests/real_external_dependencies/article.ex
defmodule Article do
  defstruct [:title, :body, :author_email]
end
```

然后我们有一个路由器和一个控制器来处理POST /create_article路由：

```
integration_tests/real_external_dependencies/router_and_controller.ex
defmodule MyApp.Router do
  route(
    "POST",
    "/create_article",
    {MyApp.ArticleController, :create_article}
  )
end

defmodule MyApp.ArticleController do
  def create_article(connection, params) do
    article = %Article{
      title: params["title"],
      body: params["body"],
      author_email: params["author_email"]
    }

    article_id = Database.create(article)

    send_response(connection, _status_code = 200, %{article_id: article_id})
  end
end
```

我们假设有一个与数据库交互并暴露Database模块的库。测试这个最简单的方法是在测试应用程序时启动数据库（在运行应用程序测试套件的机器上），并在执行测试时实际调用它。这样，我们也可以调用数据库来检查我们的代码是否在数据库中正确创建了文章。

```
elixir
integration_tests/real_external_dependencies/http_api_test.exs
defmodule HTTPAPITest do
  use ExUnit.Case

  test "articles are created correctly" do
    params = %{
      "title" => "My article",
      "body" => "The body of the article",
      "author_email" => "me@example.com"
    }

    response = simulate_http_call("POST", "/create_article", params)

    assert response.status == 200
    assert %{"article_id" => article_id} = response.body

    assert {:ok, article} = Database.fetch_by_id(Article, article_id)
    assert article.title == "My article"
    assert article.body == "The body of the article"
    assert article.author_email == "me@example.com"
  end
end
```

这个测试可以工作，但我们可能会遇到一个问题：每次执行测试时，我们都会在数据库中堆积相同的文章。一个好的做法是尝试在运行测试时始终从一个干净的状态开始。在这种情况下，这可能意味着在运行测试之前删除所有文章。

这个测试给了我们信心，证明我们的代码可以工作，因为它调用了真实的数据库，并像在生产环境中一样工作。然而，这些测试的一个缺点是，它们可能比不调用任何外部依赖的测试慢得多。

数据库是我们可以完全控制的系统外部依赖的一个例子。我们可以随时启动和停止它，也可以随意修改其中的数据。对于像第三方API这样的外部服务，情况并非如此。例如，如果你的应用程序使用Twitter API，那么我们不能随时创建推文并调用API，因为我们需要遵守API施加的规则。我们应用程序拥有的外部依赖（如数据库）和我们不拥有的外部依赖（如第三方API）之间的这种区别是根本性的。当我们拥有依赖时，通常最好针对运行中的依赖进行测试，以使我们的测试套件尽可能接近生产环境中运行的代码。在这些情况下，我们牺牲了测试套件的速度，以换取对代码正确工作的信心。

在下一节中，我们将探讨如何处理我们无法控制的外部服务。

### 依赖替代

在本节中，我们将看到如何创建一个充当我们无法控制的外部依赖的东西。这将使我们能够测试与外部依赖交互的代码，而完全不使用该依赖。

在深入探讨之前，需要做一个声明：关于依赖替代的术语并非“标准”：不同的人以不同的方式使用这些术语。我们将以我们认为最有意义的方式使用double、mock、stub等术语，并保持一致地使用它们，但你可能会在本书之外遇到相同概念的不同名称。我们将在本章后面定义这些术语。说完这些，让我们开始吧。

充当外部依赖的组件通常被称为该依赖的*替代*。这个名字来源于这样一个事实：对于依赖的调用者来说，依赖替代看起来与依赖完全一样。依赖替代的实现复杂度各不相同。有时，依赖替代只是*看起来*像外部依赖，但什么都不做。其他时候，依赖替代可用于深入了解依赖是如何被调用的，并可能用于测试交互。让我们深入探讨如何在我们的Soggy Waffle应用程序中使用依赖替代。

Soggy Waffle需要与天气API（通过HTTP）交互，以定期获取天气预报。对于我们的应用程序，天气API是一个外部组件，因此良好的设计是将我们与它的交互隔离到一个充当应用程序和API之间*接口*的模块中。

```
integration_tests/soggy_waffle/weather_api.ex
defmodule SoggyWaffle.WeatherAPI do
  @spec get_forecast(String.t()) ::
          {:ok, map()} | {:error, reason :: term()}
  def get_forecast(city) when is_binary(city) do
    app_id = SoggyWaffle.api_key()
    query_params = URI.encode_query(%{"q" => city, "APPID" => app_id})

    url =
      "https://api.openweathermap.org/data/2.5/forecast?" <> query_params

    case HTTPoison.get(url) do
      {:ok, %HTTPoison.Response{status_code: 200} = response} ->
        {:ok, Jason.decode!(response.body)}

      {:ok, %HTTPoison.Response{status_code: status_code}} ->
        {:error, {:status, status_code}}

      {:error, reason} ->
        {:error, reason}
    end
  end
end
```

此模块中的get_forecast/1函数由我们的主SoggyWaffle.rain?/2函数调用：

```
integration_tests/soggy_waffle/soggy_waffle.ex
defmodule SoggyWaffle do
  def rain?(city, datetime) do
    with {:ok, response} <- SoggyWaffle.WeatherAPI.get_forecast(city) do
      weather_data =
        SoggyWaffle.WeatherAPI.ResponseParser.parse_response(response)

      SoggyWaffle.Weather.imminent_rain?(weather_data, datetime)
    end
  end
end
```

我们想要测试rain?/2函数。然而，我们无法控制天气API，因此很难对其进行测试。如果该API宕机，我们的自动化测试（应该是可重现的）将会失败。我们必须找到一种方法来尊重该 API 的速率限制，以便我们的开发者可以按需频繁运行自动化测试。这些原因表明，我们需要采取措施避免在测试中直接调用天气 API。一种常见的方法是，在 `SoggyWaffle.WeatherAPI` 模块中，将我们使用的 HTTP 客户端替换为可在测试中控制的东西。然而，这暴露了 `SoggyWaffle.WeatherAPI` 模块实现的细节，而我们在测试 `rain?/2` 函数时可能并不关心这些细节。让我们提升一个层级，转而处理 `SoggyWaffle.WeatherAPI` 暴露的接口。

我们能做的最简单的事情是使用*依赖注入*，正如我们在[第 1 章，单元测试，第 1 页](#)中讨论的那样。我们之前使用依赖注入时，是向函数传递一个函数或一个值。然而，我们通常将接口封装在模块中，就像我们对 `SoggyWaffle.WeatherAPI` 所做的那样。在这些情况下，将模块作为我们注入的依赖传递是有意义的。让我们修改 `rain?/2` 函数，使其接受第三个参数，即“替身”模块。

```
integration_tests/soggy_waffle/soggy_waffle_module_di.ex
> def rain?(city, datetime, weather_api_module \ SoggyWaffle.WeatherAPI) do
>   with {:ok, response} <- weather_api_module.get_forecast(city) do
>     weather_data =
>       SoggyWaffle.WeatherAPI.ResponseParser.parse_response(response)
>
>     SoggyWaffle.Weather.imminent_rain?(weather_data, datetime)
>   end
> end
```

在生产环境中，接口模块将是 `SoggyWaffle.WeatherAPI`。在我们的测试中，它可以是 `SoggyWaffle.FakeWeatherAPI`。

```
integration_tests/soggy_waffle/fake_weather_api.ex
defmodule SoggyWaffle.FakeWeatherAPI do
  require Logger

  @spec get_forecast(String.t()) :: {:ok, map()}
  def get_forecast(city) do
    _ = Logger.info("Getting forecast for city: #{city}")

    response = %{
      "list" => [
        %{
          "dt" => DateTime.to_unix(DateTime.utc_now()),
          "weather" => [%{"id" => _thunderstorm = 231}]
        }
      ]
    }

    {:ok, response}
  end
end
```

在生产代码中，我们调用 `rain?/2` 时不带第三个参数，默认使用真实的天气 API。在测试期间，我们可以将其替换为假模块，并通过测试已记录的正确行来断言 `SoggyWaffle.FakeWeatherAPI.get_forecast/1` 已被正确调用。

这种依赖注入方法有效，但有一个缺点：每次我们在*测试中*调用 `rain?/2` 函数时，都需要记住使用 `SoggyWaffle.FakeWeatherAPI` 作为第二个参数。当我们在测试内部调用 `rain?/2` 的内容时，这会变得特别痛苦，因为我们需要传递额外的模块参数。幸运的是，Elixir 自带了一些在此情况下使事情变得更容易的东西：应用环境。应用环境是一个键值对的内存全局存储，通常用于配置等事项。我们可以在应用环境中存储我们正在使用的天气 API 模块，并在执行 `rain?/2` 时读取它。

```
integration_tests/soggy_waffle/soggy_waffle_module_from_app_env.ex
def rain?(city, datetime) do
  weather_api_module =
    Application.get_env(
      :soggy_waffle,
      :weather_api_module,
      SoggyWaffle.WeatherAPI
    )

  with {:ok, response} <- weather_api_module.get_forecast(city) do
    weather_data =
      SoggyWaffle.WeatherAPI.ResponseParser.parse_response(response)

    SoggyWaffle.Weather.imminent_rain?(weather_data, datetime)
  end
end
```

`Application.get_env/3` 的第三个参数是当应用环境中未设置 `:weather_api_module` 键时返回的默认值。这意味着默认情况下，行为再次是使用真实依赖。然后，我们可以在测试环境中配置 `:weather_api_module` 的值，以便仅在测试时使用假接口。配置应用环境的一种常见方式是通过 Mix 配置。

```
integration_tests/soggy_waffle/config/test.exs
import Mix.Config

config :soggy_waffle, :weather_api_module, SoggyWaffle.FakeWeatherAPI
```

由于我们在测试环境中使用 `SoggyWaffle.FakeWeatherAPI`，我们可以修改测试，以便断言 `SoggyWaffle.FakeWeatherAPI` 输出的日志：

```
integration_tests/soggy_waffle/test/soggy_waffle_test.exs
defmodule SoggyWaffleTest do
  use ExUnit.Case

  import ExUnit.CaptureLog

  describe "rain?/2" do
    test "success: gets forecasts, returns true for imminent rain" do
      log =
        capture_log(fn ->
          SoggyWaffle.rain?("Los Angeles", DateTime.utc_now())
        end)

      assert log =~ "Getting forecast for city: Los Angeles"
    end
  end
end
```

现在 `SoggyWaffle.WeatherAPI` 只实现了一个函数，这工作得很好。然而，在应用程序开发过程中，我们最终可能会向 `SoggyWaffle.WeatherAPI` 添加越来越多的函数。我们如何跟踪 `SoggyWaffle.FakeWeatherAPI` 必须实现的所有函数以镜像 `SoggyWaffle.WeatherAPI`？让我们在下一节中找出答案。

### 通过行为与外部依赖交互

`SoggyWaffle.WeatherAPI` 模块提供的接口很简单，因为它只由一个函数组成。然而，如果我们扩展 `SoggyWaffle.WeatherAPI` 模块的功能，将很难保持 `SoggyWaffle.FakeWeatherAPI` 与 `SoggyWaffle.WeatherAPI` 同步更新。这种情况是*行为*的一个绝佳用例，行为是定义一组函数（一个*接口*）的 Elixir 模块，其他模块可以同意实现这些函数。我们可以定义一个行为来指定我们希望如何与天气 API 交互，然后在真实的天气 API 接口和假接口中都实现该行为。

```
integration_tests/soggy_waffle/weather_api_behaviour.ex
defmodule SoggyWaffle.WeatherAPI.Behaviour do
  @callback get_forecast(city :: String.t()) ::
            {:ok, term()} | {:error, term()}
end
```

现在我们可以将 `@behaviour SoggyWaffle.WeatherAPI.Behaviour` 这一行添加到我们的 `SoggyWaffle.WeatherAPI` 模块和 `SoggyWaffle.FakeWeatherAPI` 模块中。为我们的接口拥有一个行为有两个好处。第一个是行为将在编译时被检查；因此，如果我们向 `SoggyWaffle.WeatherAPI.Behaviour` 添加一个函数，但忘记将其添加到所有实现该行为的模块中，那么我们将收到编译时警告。另一个好处是行为将明确定义外部系统的边界：行为代表我们用于与外部系统交互的接口。

行为是处理替身的好工具，但还有比手动创建“假”模块更简单的替身方法。在下一节中，我们将看到不同类型的测试替身以及如何使用它们。

### 测试替身：存根、模拟和伪对象

到目前为止，我们只是使用术语*外部依赖替身*来指代充当外部依赖的东西。然而，我们可以更精确一些，并定义三种替身：存根、模拟和伪对象。我们已经看到了一个*伪对象*的例子，即 `SoggyWaffle.FakeWeatherAPI`。伪对象只是充当外部依赖而不调用外部依赖的东西。*存根*是一种替身，其函数实现可以根据需要被替换，以在隔离环境中执行某些操作，例如，在一个测试中替换函数以执行某项操作，而在另一个测试中执行其他操作。存根可用于根据测试的需要提供给定函数的不同行为。存根与*模拟*结合使用时最有用。模拟本质上是一个存根，可用于断言替身被调用的方式和次数。

存根和模拟比伪对象需要更多的工作，因为我们必须能够处理接口的特定函数，而不是一次伪造整个接口。幸运的是，在 Elixir 中，我们可以使用一个名为 Mox 的库。¹ Mox 允许我们基于行为定义测试替身，并提供功能来为行为中的单个函数创建模拟或存根。该库通过按需定义动态模块来工作，这些模块具有实现你正在为其构建模拟的行为的函数接口。这非常酷。

我们要做的第一件事是将 Mox 添加到应用程序的依赖项中。我们只将依赖项添加到测试环境，因为我们不想将 Mox 引入生产应用程序：

```
integration_tests/soggy_waffle/mix_with_mox.exs
defp deps do
  [
    # <<other dependencies>>
    {:mox, ">= 0.0.0", only: :test}
  ]
end
```

1. https://github.com/plataformatec/mox

要开始使用 Mox，我们可以使用 `Mox.defmock/2` 函数。该函数接受一个模块名和一个 `:for` 选项作为第二个参数。模块名将是 Mox 将生成的测试替身的名称。在我们的天气 API 示例中，该模块名可以是 `SoggyWaffle.WeatherAPIMock`。`:for` 应该是一个模块（或模块列表），它将作为传递给函数的第一个模块的测试替身。传递给 `:for` 的模块应该是行为（behaviours），因为 Mox 将通过这种方式生成一个提供正确接口的模块。在我们的天气 API 示例中，我们可以为 `SoggyWaffle.WeatherAPI.Behaviour` 行为生成一个测试替身。使用 `Mox.defmock/2` 的一个绝佳位置是你的应用程序的 `test/test_helper.exs` 文件，该文件在 ExUnit 启动测试套件时执行。

```elixir
integration_tests/soggy_waffle/test/test_helper.exs
Mox.defmock(SoggyWaffle.WeatherAPIMock,
  for: SoggyWaffle.WeatherAPI.Behaviour
)
```

### 在哪里放置 Mock 定义？

要开始使用，请将 `Mox.defmock/2` 调用放在 `test/test_helper.exs` 中。Mix 会在运行测试套件之前让 Mox 动态定义这些 mock。

然而，你可能会发现，像这样*在运行时*定义 mock，如果使用了本书中的一些技巧（例如在应用程序代码中编译时读取依赖替身模块），可能会导致一些编译警告。如果是这种情况，你也可以选择在编译时通过 Mox 定义 mock 模块。这样，mock 模块将在运行任何测试套件之前，像应用程序中的其他模块一样被编译。

为此，我们建议你创建一个文件，例如 `test/support/mocks.ex`，并将所有 `Mox.defmock/2` 调用放在其中。这个文件不会被 Elixir 自动编译，因为它不在 `lib` 目录内，所以我们需要调整 `mix.exs`。你可以通过在 `mix.exs` 文件的 `project/0` 函数中的 `:elixirc_paths` 选项下列出“编译路径”来告诉 Elixir 你想要编译的文件在哪里。通常，你会根据 Mix 环境选择编译路径，以便 mock 仅在测试期间编译和加载，而不会包含在你的生产代码中。

```elixir
def project do
  [
    # <<other options>>,
    elixirc_paths: elixirc_paths(Mix.env())
  ]
end

defp elixirc_paths(:test), do: ["lib", "test/support"]
defp elixirc_paths(_env), do: ["lib"]
```

Mox 提供了两个主要函数来创建行为中函数的存根（stubs）和模拟（mocks）。第一个是 `Mox.stub/3`。该函数接受 mock 模块、要存根的函数名称，以及一个与要存根的函数具有相同元数的匿名函数。这个匿名函数将在 mock 模块上调用存根函数时执行。通常，`stub/3` 在单个测试内部使用。我们可以重写天气 API 示例的测试，使其不再使用 `SoggyWaffle.FakeWeatherAPI`，而是使用一个执行与 `SoggyWaffle.FakeWeatherAPI.get_forecast/1` 相同操作的匿名函数：

```elixir
integration_tests/soggy_waffle/test/soggy_waffle_test_with_mox_stub.exs
defmodule SoggyWaffleTest do
  use ExUnit.Case

  import ExUnit.CaptureLog
  import Mox

  require Logger

  describe "rain?/2" do
    test "success: gets forecasts, returns true for imminent rain" do
      stub(SoggyWaffle.WeatherAPIMock, :get_forecast, fn city ->
        Logger.info("Getting forecast for city: #{city}")

        response = %{
          "list" => [
            %{
              "dt" => DateTime.to_unix(DateTime.utc_now()) + _seconds = 60,
              "weather" => [%{"id" => _thunderstorm = 231}]
            }
          ]
        }

        {:ok, response}
      end)

      log =
        capture_log(fn ->
          assert SoggyWaffle.rain?("Los Angeles", DateTime.utc_now())
        end)

      assert log =~ "Getting forecast for city: Los Angeles"
    end
  end
end
```

当像 `get_forecast/1` 这样的函数被存根后，它可以在 mock 模块上被调用任意次数。存根通常在你不需要存根函数中的逻辑但想返回一个值时使用。例如，假设 `get_forecast/1` 在与天气 API 通信时可能返回 `{:error, reason}` 来表示错误。在那些并非严格测试天气 API 功能的测试中，我们可能希望将 `get_forecast/1` 存根为只返回 `:ok`，实际上不做任何事情。

在我们的情况下，我们*确实在*存根函数中执行了一个操作，以便稍后测试该操作的结果，此时比存根更好的工具是 mock。mock 的工作方式与存根相同，但它允许你断言被模拟的函数被调用了特定次数。在我们的例子中，我们想断言 `rain?/2` 只调用一次 `get_forecast/1`。从语义上讲，当你对 mock 模块的调用方式有一些一般性期望时，也会使用 mock。要创建 mock 函数，Mox 提供了 `Mox.expect/4`，它接受 mock 模块的名称、函数名称、被模拟函数可以被调用的次数，以及一个匿名函数（类似于 `stub/3`）。

```elixir
integration_tests/soggy_waffle/test/soggy_waffle_test_with_mox_expect.exs
describe "rain?/2" do
  test "success: gets forecasts, returns true for imminent rain" do
    expect(SoggyWaffle.WeatherAPIMock, :get_forecast, 1, fn city ->
      assert city == "Los Angeles"

      response = %{
        "list" => [
          %{
            "dt" => DateTime.to_unix(DateTime.utc_now()) + _seconds = 60,
            "weather" => [%{"id" => _thunderstorm = 231}]
          }
        ]
      }

      {:ok, response}
    end)

    assert SoggyWaffle.rain?("Los Angeles", DateTime.utc_now())

    verify!(SoggyWaffle.WeatherAPIMock)
  end
end
```

我们将对 `stub/3` 函数的调用改为对 `expect/4` 的调用。我们期望 `get_forecast/1` 只被调用一次，因此我们使用 `1` 作为预期的调用次数（这是默认值，但我们喜欢明确指定）。在传递给 `expect/4` 的匿名函数中，我们对 mock 的调用方式进行了断言。通过结合预期的调用次数和匿名函数中的断言，我们为 `rain?/2` 应如何使用天气 API 接口设定了明确的期望。

使用 `stub/3` 和 `expect/4` 还有一个区别。当我们使用 `expect/4` 时，需要在测试结束时调用 `Mox.verify!/1`。`verify!/1` 接受一个 mock 模块的名称（在本例中是 `SoggyWaffle.WeatherAPIMock`），并验证我们在 mock 函数上设置的期望。如果我们调用 mock 函数的次数少于或多于 `expect/4` 中指定的次数，除非我们调用 `verify!/1`，否则不会得到错误。

在这种情况下，mock 是测试 `rain?/2` 函数是否正确使用天气 API 接口的最简洁解决方案。当使用 fake 或 stub 时，我们不得不借助 Logger 调用（这是一个*全局副作用*）来测试天气 API 接口是否被正确调用了正确的次数和参数。然而，使用 mock，我们可以将断言直接放在 mock 函数中，然后就完成了。

让我们快速谈谈验证期望。在实际代码中，手动调用 `verify!/1` 并不常用，因为 Mox 提供了一些更少重复的替代方案。第一个替代方案并不简洁多少，但可以稍微简化事情：我们可以不带参数调用 `Mox.verify!/0`，而不是用 mock 模块名称调用 `verify!/1`。当我们这样做时，Mox 将验证调用它的测试中所有 mock 模块上的所有期望。另一个有用的函数是 `Mox.verify_on_exit!/1`。调用时，此函数为当前测试设置一个 `on_exit` 钩子，当测试进程退出时，它将验证测试中的所有期望（类似于 `verify!/0`）。`verify_on_exit!/1` 接受一个可选参数，即测试上下文。这样做是为了方便，因为使用 `verify_on_exit!/1` 的一个好方法是将其用作 setup 回调。

```elixir
integration_tests/soggy_waffle/test/soggy_waffle_test_verify_on_exit_setup.exs
import Mox

setup :verify_on_exit!
```

当在全局测试上下文中使用时，Mox 将在每个测试结束时验证期望。如果我们想要更多控制，我们总是可以使用 `describe` 块（如[描述你的测试，在第 10 页](#)中提到的），并且只在需要的块中使用 setup 回调。

### 允许从不同进程使用 Mock

我们还没有讨论 Mox 如何决定谁被允许调用 mock 或 stub 函数。当替身的一个函数被存根或模拟时，默认情况下，该存根或模拟仅在从定义存根或模拟的进程调用该函数时才有效。在我们的天气 API 示例中，这不会引起任何问题，因为天气 API 接口是从调用 `rain?/2` 的进程（即测试进程）直接使用的。然而，让我们稍微修改 `rain?/2` 函数的代码，使天气 API 接口在不同的进程中被调用。我们将使用 `Task.async/1` 来生成新进程，并使用 `Task.await/1`需要阻塞直到对天气 API 的调用完成。我们确实在强制代码使用另一个进程，因为在这个特定情况下异步调用 API 没有意义，但这将有助于展示 Mox 的这个功能，所以请稍等片刻：

```elixir
integration_tests/soggy_waffle/soggy_waffle_async_get_forecast.ex
def rain?(city, datetime) do
  weather_api_module =
    Application.get_env(
      :soggy_waffle,
      :weather_api_module,
      SoggyWaffle.WeatherAPI
    )

  weather_api_task =
    Task.async(fn ->
      weather_api_module.get_forecast(city)
    end)

  with {:ok, response} <- Task.await(weather_api_task) do
    weather_data =
      SoggyWaffle.WeatherAPI.ResponseParser.parse_response(response)

    SoggyWaffle.Weather.imminent_rain?(weather_data, datetime)
  end
end
```

如果我们尝试运行与之前相同的测试，Mox 将会失败，并提示 `SoggyWaffle.WeatherAPIMock` 无法从测试进程外部被调用。对于这种情况，Mox 提供了两个函数来解决这个问题。第一个是 `Mox.allow/3`：它接受模拟模块的名称、定义存根或模拟的进程的 PID，以及随后被允许使用由定义进程定义的相同存根和模拟的进程的 PID。实际上，这个函数并不常用，因为它要求你知道想要使用模拟模块的进程的 PID。在我们的例子中，我们无法从 `rain?/2` 函数外部知道天气 API 任务的 PID，因此我们不能使用 `allow/3`。幸运的是，Mox 还提供了 `Mox.set_mox_global/1` 函数。当 Mox 设置为全局模式时，模拟模块可以从任何进程调用。这正是我们示例中想要的。我们可以直接调用 `set_mox_global/1`，但这个函数可以像 `verify_on_exit!/1` 一样使用，即作为 setup 回调。

```elixir
integration_tests/soggy_waffle/test/soggy_waffle_test_set_mox_global_setup.exs
import Mox

setup :set_mox_global
setup :verify_on_exit!
```

与 `set_mox_global/1` 相对，Mox 还提供了 `Mox.set_mox_private/1`，它将 Mox 设置为私有模式（默认）。使用 Mox 的全局模式相比私有模式或 `allow/3` 调用有一个缺点：测试用例不能是异步的。这可能会使测试套件运行得稍慢一些，但在像 `rain?/2` 这样的情况下，我们别无选择。

### 桩接整个接口

通常我们并不愿意在所有测试中都使用模拟模块。想象一下，我们有一些测试覆盖了一段内部调用 `rain?/2` 的代码。在这种情况下，我们可能不想在 `SoggyWaffle.WeatherAPIMock` 模块的函数上设置期望，因为我们并不关心检查模拟模块是如何被调用的。我们想要桩接 `SoggyWaffle.WeatherAPIMock` 中的函数，使它们在与天气 API 交互时执行最低限度的操作，假装一切正常。

然而，在每个最终调用 `get_forecast/1` 的测试中都桩接所有函数很快就会变得很痛苦。因此，Mox 提供了 `Mox.stub_with/2` 函数，用于用另一个模块中的实现来桩接模拟模块中的所有函数。例如，我们可以定义一个 `NoOpWeatherAPI` 模块，它实现了 `SoggyWaffle.WeatherAPI.Behaviour` 行为，但在 `get_forecast/1` 函数中什么都不做。

```elixir
integration_tests/soggy_waffle/no_op_weather_api.ex
defmodule SoggyWaffle.NoOpWeatherAPI do
  @behaviour SoggyWaffle.WeatherAPI.Behaviour

  @spec get_forecast(String.t()) :: {:ok, map()}
  def get_forecast(city) do
    response = %{
      "list" => [
        %{
          "dt" => DateTime.to_unix(DateTime.utc_now()),
          "weather" => [%{"id" => _thunderstorm = 231}]
        }
      ]
    }

    {:ok, response}
  end
end
```

一旦我们有了 `SoggyWaffle.NoOpWeatherAPI`，我们就可以在每个不关心断言 `SoggyWaffle.WeatherAPIMock` 如何被调用的测试中，将其用作 `SoggyWaffle.WeatherAPIMock` 模块的桩。为此，只需在这些测试中调用 `stub_with/2` 即可：

```elixir
Mox.stub_with(SoggyWaffle.WeatherAPIMock, SoggyWaffle.NoOpWeatherAPI)
```

如果我们想默认在所有测试中使用空操作模块，只在少数几个断言接口使用方式的测试中使用模拟模块，我们可以直接使用应用环境。例如，我们可以在测试环境的配置中设置我们的应用使用空操作模块：

```elixir
import Mix.Config

config :soggy_waffle, :weather_api_module, SoggyWaffle.NoOpWeatherAPI
```

然后，在我们想要使用模拟来验证期望的测试中，我们可以将 `:weather_api_module` 的值设置为 `SoggyWaffle.WeatherAPIMock`：

```elixir
integration_tests/soggy_waffle/test/soggy_waffle_test_app_env_setup.exs
defmodule SoggyWaffleTest do
  use ExUnit.Case

  setup do
    current_weather_api_module =
      Application.fetch_env!(
        :soggy_waffle,
        :weather_api_module,
        SoggyWaffle.WeatherAPI
      )

    Application.put_env(
      :soggy_waffle,
      :weather_api_module,
      SoggyWaffle.WeatherAPIMock
    )

    on_exit(fn ->
      Application.put_env(
        :soggy_waffle,
        :weather_api_module,
        SoggyWaffle.NoOpWeatherAPI
      )
    end)
  end

  # <<tests>>
end
```

应用环境是一个全局存储；因此，如果我们采用这种方法，我们就不能使测试用例异步，并且必须记住在测试后将应用环境中 `:weather_api_module` 的值设置回原始值。

在退一步讨论依赖替身的一般好处之前，让我们看看最后一个模式，以修复我们引入代码中的一个小代码异味。

### 在编译时提高性能

我们讨论的模式强大而灵活，它们让我们能够对测试与外部服务的交互进行细粒度控制。然而，我们仍然违背了一个原则：我们在*生产代码*中引入了一个运行时调用来决定使用哪个替身。也就是说，每次我们调用 `rain?/2` 函数时，我们都会调用 `Application.get_env/3`（这本质上是从 ETS 表中读取）来获取我们想要使用的替身模块。为了适应测试而更改生产代码通常是一种必要的恶，但应尽可能限制，尤其是当它带来性能成本时。在这种情况下，与生产环境中运行时对 API 的 HTTP 调用成本相比，性能损失可以忽略不计。然而，你可以想象在某些情况下，你可能想要节省从 `Application.get_env/3` 中的 ETS 表读取所需的那几微秒。

为了解决这个问题，一个可能的初步方法是在编译时使用 `Application.compile_env/3` 读取模块。`compile_env/3` 的工作方式类似于 `get_env/3`，但此函数强制要求在编译时使用，并允许 Elixir 跟踪在运行时和编译时之间变化的配置值。我们不会特别关注这个功能，但在这种情况下使用 `compile_env/3` 是一个好习惯。

```elixir
integration_tests/soggy_waffle/soggy_waffle_compile_time_di.ex
defmodule SoggyWaffle do
  @weather_api_module Application.compile_env(
    :soggy_waffle,
    :weather_api_module,
    SoggyWaffle.WeatherAPI
  )

  def rain?(city, datetime) do
    with {:ok, response} <- @weather_api_module.get_forecast(city) do
      weather_data =
        SoggyWaffle.WeatherAPI.ResponseParser.parse_response(response)

      SoggyWaffle.Weather.imminent_rain?(weather_data, datetime)
    end
  end
end
```

这种方法在少数情况下效果很好，但它有一个关键的缺点：你只能在整个测试环境中使用一个替身模块。原因在于我们在*编译时*读取应用环境，因此我们的代码将使用特定的替身模块作为 `@weather_api_module` 的值进行编译。这一切意味着你将无法同时测试实际的 `SoggyWaffle.WeatherAPI` 模块*并*像我们在本章中讨论的那样使用替身来隔离测试。

为了解决这个问题，我们设计了一个利用 `Mox.stub_with/2` 的模式。这个想法可能听起来令人困惑，但它是这样的：在测试期间使用一个替身作为默认模块，当你需要测试与外部系统的实际交互时，用*真实模块*来桩接它。本质上，你是在使用一个替身，并用真实模块来桩接这个替身。真是疯狂。让我们看看它的实际应用。

我们将继续在编译时从应用环境读取，并将天气 API 模块存储在 `@weather_api_module` 中。在开发和生产环境中，这个模块将是 `SoggyWaffle.WeatherAPI`，即真实模块。在测试环境中，我们将模块设置为 `SoggyWaffle.WeatherAPIMock`。然而，当我们想要通过与 API 的真实交互来测试某些代码时，我们将调用 `stub_with/2`：

```elixir
integration_tests/soggy_waffle/test/soggy_waffle_test_stub_with.exs
describe "rain?/2" do
  test "success: using the real API" do
    Mox.stub_with(SoggyWaffle.WeatherAPIMock, SoggyWaffle.WeatherAPI)

    # <<rest of the test>>
  end
end
```

在这个测试中，天气 API 模拟将把函数调用“路由”到真实的 `SoggyWaffle.WeatherAPI` 模块，让我们可以测试它。

这种模式在开发和生产环境中具有*零运行时影响*，而这正是性能最重要的地方。通过使用这个技巧，你将有效地尽可能接近不更改生产代码以适应测试，同时仍然使用依赖注入并能够进行隔离测试。

现在我们已经了解了不同类型的依赖替身，让我们讨论替身为你的系统设计带来的好处。

### 依赖替身的隐藏好处

让我们退一步。我们从外部依赖的角度讨论了集成测试。正如我们在前面章节中看到的，通常一个好的经验法则是：如果我们拥有这些依赖，就在测试中直接使用它们；否则就使用依赖替身。

依赖替身是测试的绝佳工具，但它们的好处也延伸到我们应用程序的设计中。如果我们回顾一下我们所做的更改要能够为天气 API 接口使用一个替身（double），有两个关键点：使接口在调用点（在 `rain?/2` 中）可替换，以及为接口定义一个行为（behaviour）。这两件事最终都使我们的应用程序耦合度降低，架构更优。现在，我们的系统与外部系统之间有了一个清晰的分隔点。与外部系统的接口由行为明确定义，这迫使我们思考*如何*与依赖项进行交互。

最后，使外部系统的接口可替换意味着我们可以灵活地将其更改为适合特定环境的任何实现。例如，我们可能希望在测试中使用 `SoggyWaffle.WeatherAPIMock`，在本地开发和试用应用程序时使用 `SoggyWaffle.FakeWeatherAPI`，而在验收、预发布或生产环境中使用真正的 `SoggyWaffle.WeatherAPI` 模块。

### 测试与服务的实际交互

在使用像天气 API 这样的第三方 API 时，我们将与 API 集成的代码推送到应用程序外部的一个轻量级包装器中。当我们测试应用程序时，我们能够用替身替换那一小部分，以运行应用程序的其余部分。然而，在某些时候，我们也需要确保与 API 通信的代码能够正常工作。在本节中，我们将学习不同的方法来做到这一点。

在我们的天气 API 应用程序中，与天气 API 通信的代码如下：

```elixir
integration_tests/soggy_waffle/weather_api.ex
defmodule SoggyWaffle.WeatherAPI do
  @spec get_forecast(String.t()) ::
          {:ok, map()} | {:error, reason :: term()}
  def get_forecast(city) when is_binary(city) do
    app_id = SoggyWaffle.api_key()
    query_params = URI.encode_query(%{"q" => city, "APPID" => app_id})

    url =
      "https://api.openweathermap.org/data/2.5/forecast?" <> query_params

    case HTTPoison.get(url) do
      {:ok, %HTTPoison.Response{status_code: 200} = response} ->
        {:ok, Jason.decode!(response.body)}

      {:ok, %HTTPoison.Response{status_code: status_code}} ->
        {:error, {:status, status_code}}

      {:error, reason} ->
        {:error, reason}
    end
  end
end
```

我们使用 HTTPoison 作为我们的 HTTP 客户端。`get/1` 函数允许我们向传递给它的 URL 发送一个 GET HTTP 请求，并返回一个 `{:ok, response}` 元组。然而，我们仍然需要确保 URL 对于我们的请求是正确的，请求被正确执行，并且响应确实是一个状态码为 200 且包含我们能够解析的响应体。除了向天气 API 发送真实请求外，别无他法，但有一些方法可以可靠且可重复地做到这一点。

### 发送真实请求

最简单的方法是在测试中向天气 API 发送真实请求，并断言 API 返回的响应。这种方法的优点是我们直接测试真实的 API，因此如果 API 发生变化或与其交互的代码发生变化，测试可能会失败。然而，这有一些重要的缺点。首先，我们的测试现在依赖于一个我们无法控制的第三方系统的可用性。如果天气 API 宕机或我们无法访问互联网，即使代码是正确的，我们的测试也会失败，这意味着我们的测试是脆弱且不可重复的。另一个缺点是 API 可能会更改测试所依赖的一些返回数据，而不会破坏契约。在这种情况下，测试可能会开始失败，而没有指示真正的问题。这种方法的另一个主要缺点是，在许多用例中，发出真实的 HTTP 请求可能会导致问题。例如，我们使用的天气 API 是有速率限制的（大多数 API 在某种程度上都是如此），这意味着我们的测试可能会影响 API 的速率限制，而没有为用户提供服务。

在某些情况下，真实请求方法的缺点可以得到缓解。例如，一些第三方 API 提供一个“预发布”或“沙盒” API，它具有与真实 API 相同的接口，但行为不同。例如，对于像我们使用的天气 API，沙盒 API 可能总是返回相同的天气数据，而无需实际与任何预报服务通信。这将显著减少天气 API 本身的负载，使其开发者可能在此环境中解除速率限制。然而，许多第三方 API 并不提供这样的东西，因此我们必须想出方法来避免在测试中发出真实请求，同时仍然测试发出这些请求的代码。接下来让我们看看两种最常见的方法。

### 构建一个临时 HTTP 服务器

我们要研究的第一种方法是构建一个临时 HTTP 服务器，我们可以向其发送请求，该服务器与我们的测试套件并行运行。我们将能够控制服务器本身，因此我们能够控制其行为，并在测试期间向其发送任意数量的请求。

让我们回到天气 API 的用例。天气 API 暴露了一个 `GET /data/2.5/forecast` 端点，我们从应用程序中访问该端点。此端点在查询字符串中接受两个参数：`q`，即*查询*，以及 `APPID`，用于标识我们应用程序的凭证。该端点返回一个 200 OK HTTP 响应，其中包含有关天气预报信息的 JSON 响应体。让我们构建一个模拟此 API 的 HTTP 服务器。

Elixir 生态系统有成熟的库来构建 HTTP 服务器。目前，我们将使用 Plug。² Plug 是一个库，它为不同的 Erlang 和 Elixir Web 服务器提供了一个通用接口。一个常用的 Web 服务器是 Cowboy。³ 我们需要做的第一件事是将 Plug 和 Cowboy 添加到我们的依赖项中，这可以通过添加 `:plug_cowboy` 依赖项来完成。我们只会在 `:test` 环境中添加此依赖项，这样它就不会随我们的应用程序一起发布（假设我们的应用程序本身不使用 Plug 和 Cowboy）：

```elixir
integration_tests/soggy_waffle_actual_integrations/mix_with_plug_cowboy.exs
defp deps do
  [
    # «other dependencies»
    {:plug_cowboy, ">= 0.0.0", only: :test}
  ]
end
```

现在让我们定义一个暴露端点的 Plug。我们将使用 `Plug.Router`，它提供了一个直观的 DSL 来编写简单的 HTTP 端点：

```elixir
integration_tests/soggy_waffle_actual_integrations/test/support/weather_api_test_router.exs
defmodule SoggyWaffle.WeatherAPITestRouter do
  use Plug.Router

  # We need to manually import the assertions since we're not
  # inside an ExUnit test case.
  import ExUnit.Assertions

  plug :match
  plug :dispatch
  plug :fetch_query_params

  get "/data/2.5/forecast" do
    params = conn.query_params

    assert is_binary(params["q"])
    assert is_binary(params["APPID"])

    forecast_data = %{
      "list" => [
        %{
          "dt" => DateTime.to_unix(DateTime.utc_now()),
          "weather" => [%{"id" => _thunderstorm = 231}]
        }
      ]
    }

    conn
    |> put_resp_content_type("application/json")
    |> send_resp(200, Jason.encode!(forecast_data))
  end
end
```

² https://github.com/elixir-plug/plug
³ https://github.com/ninenines/cowboy

我们有了一个服务器，它暴露了一个行为与天气 API 完全相同的端点，但对传入的请求执行了一些断言。我们需要启动服务器。在 `SoggyWaffle.WeatherAPI` 测试用例的 setup 回调中执行此操作：

```elixir
integration_tests/soggy_waffle_actual_integrati...st/soggy_waffle/weather_api_test_plug_cowboy.exs
setup do
  options = [
    scheme: :http,
    plug: SoggyWaffle.WeatherAPITestRouter,
    options: [port: 4040]
  ]

  start_supervised!({Plug.Cowboy, options})
  :ok
end
```

我们在端口 4040 上启动了一个 HTTP 服务器，我们可以通过访问 `http://localhost:4040/data/2.5/forecast` 在整个测试过程中使用它。然而，真正的天气 API URL（`https://api.openweathermap.org/data/2.5/forecast`）在 `SoggyWaffle.WeatherAPI` 模块中是硬编码的。我们需要使其可配置。我们可以使用与处理替身时传递模块作为可选参数相同的方法。让我们更改 `SoggyWaffle.WeatherAPI`：

```elixir
integration_tests/soggy_waffle_actual_integrations/lib/soggy_waffle/weather_api.ex
defmodule SoggyWaffle.WeatherAPI do
  @default_base_url "https://api.openweathermap.org"

  @spec get_forecast(String.t(), String.t()) ::
          {:ok, map()} | {:error, reason :: term()}
  def get_forecast(city, base_url \\ @default_base_url)
      when is_binary(city) do
    app_id = SoggyWaffle.api_key()
    query_params = URI.encode_query(%{"q" => city, "APPID" => app_id})
    url = base_url <> "/data/2.5/forecast?" <> query_params
```

case HTTPPoison.get(url) do
  {:ok, %HTTPPoison.Response{status_code: 200} = response} ->
    {:ok, Jason.decode!(response.body)}

  {:ok, %HTTPPoison.Response{status_code: status_code}} ->
    {:error, {:status, status_code}}

  {:error, reason} ->
    {:error, reason}
end
end
end

现在我们可以为 SoggyWaffle.WeatherAPI 添加一个测试，该测试会访问一个临时的测试服务器：

```
integration_tests/soggy_waffle_actual_integrations/test/soggy_waffle/weather_api_test_plug_cowboy.exs
test "get_forecast/1 hits GET /data/2.5/forecast" do
  query = "losangeles"
  app_id = "MY_APP_ID"
  test_server_url = "http://localhost:4040"

  assert {:ok, body} =
           SoggyWaffle.WeatherAPI.get_forecast(
             "Los Angeles",
             test_server_url
           )

  assert %{"list" => [weather | _]} = body
  assert %{"dt" => _, "weather" => _} = weather
  # «可能对天气数据进行更多断言»
end
```

这个测试每次运行时都会访问测试服务器，并断言 Soggy-Waffle.WeatherAPI.get_forecast/1 函数访问了正确的端点。从头编写我们自己的服务器可以正常工作，但仍有改进空间。例如，在我们的测试服务器中，我们只断言了 "q" 和 "APPID" 参数是字符串，但没有检查它们是否与测试中指定的字符串相同。要做到这一点，我们必须在测试服务器代码中硬编码这些字符串，这反过来意味着我们需要为测试不同的场景构建新的测试服务器。有一个名为 Bypass 的工具可以帮助解决这种情况。

Bypass 是一个库，它允许你动态定义基于 Plug 的服务器，其 API 类似于我们在前面章节中看到的 Mox 提供的 API。让我们看看如何使用它来改进我们的测试。⁴ 首先，将该库添加到你的依赖项中，以替代 :plug_cowboy：

4. https://github.com/PSPDFKit-labs/bypass

```
integration_tests/soggy_waffle_actual_integrations/mix_with_bypass.exs
defp deps do
  [
    # <<其他依赖项>>
    {:bypass, ">= 0.0.0", only: :test}
  ]
end
```

Bypass 提供了 Bypass.expect_once/4 来为请求设置期望。要使用此函数，我们需要在测试中打开一个 Bypass 连接。

在 setup 回调中执行此操作：

```
integration_tests/soggy_waffle_actual_integrations/test/soggy_waffle/weather_api_test_bypass.exs
setup do
  bypass = Bypass.open()
  {:ok, bypass: bypass}
end
```

我们从测试中返回一个 bypass 数据结构，其中包含服务器启动端口等信息。我们将在测试中通过测试上下文传递这个数据结构，然后将其传递给我们在 Bypass 模块上调用的函数，以便它们知道如何与测试交互。

现在我们可以使用 Bypass 期望重写 get_forecast/1 的测试：

```
integration_tests/soggy_waffle_actual_integrations/test/soggy_waffle/weather_api_test_bypass.exs
test "get_forecast/1 hits GET /data/2.5/forecast", %{bypass: bypass} do
  query = "losangeles"
  app_id = "MY_APP_ID"
  test_server_url = "http://localhost:4040"

  forecast_data = %{
    "list" => [
      %{
        "dt" => DateTime.to_unix(DateTime.utc_now()) + _seconds = 60,
        "weather" => [%{"id" => _thunderstorm = 231}]
      }
    ]
  }

  Bypass.expect_once(bypass, "GET", "/data/2.5/forecast", fn conn ->
    conn = Plug.Conn.fetch_query_params(conn)

    assert conn.query_params["q"] == query
    assert conn.query_params["APPID"] == app_id

    conn
    |> Plug.Conn.put_resp_content_type("application/json")
    |> Plug.Conn.resp(200, Jason.encode!(forecast_data))
  end)
end
```

```
assert {:ok, body} =
    SoggyWaffle.WeatherAPI.get_forecast(
        "Los Angeles",
        test_server_url
    )

assert body == forecast_data
end
```

Bypass.expect_once/4 期望指定的请求恰好发出一次。传递给它的函数接收一个 conn 数据结构（一个 Plug.Conn 结构体），我们可以用它来进行断言和发送响应。如你所见，这个 API 类似于 Mox 提供的 API，允许我们对测试服务器进行细粒度控制，并在每个测试中设置不同的期望。

这种“真实请求”方法的优点在于，它允许我们在测试期间发送任意数量的真实 HTTP 请求，从而既能测试与真实 HTTP API 交互的代码，也能测试我们使用的 HTTP 客户端。然而，这种方法也有一个缺点。在构建测试服务器和设置请求期望时，我们实际上是在复制第三方 API 的行为，这样做就将我们自己绑定到了该 API 的特定行为上。如果天气 API 发生变化，而我们只依赖基于测试服务器的测试，那么在运行测试套件时我们就不会注意到这种变化。这一点很重要，因为对于这个问题没有明确而直接的解决方案。唯一的解决方法是定期检查天气 API 是否仍然表现得与测试服务器相同。我们可以手动操作，或者偶尔针对真实的天气 API 运行代码。

在下一节中，我们将看到针对同一问题的另一种方法，它为了更容易地保持测试更新而在某些方面做出了妥协。

### 使用 Cassettes 录制请求

到目前为止，我们已经探索了两种测试与第三方 API 交互的替代方案：向真实 API 发送请求，或在测试期间构建测试服务器来模拟第三方 API。在本节中，我们将探讨最后一种方法，它包括通过一个名为 ExVCR 的库来录制和重放请求。⁵

ExVCR 背后的思想是，第一次向真实的第三方 API 发送请求，并将响应录制到一个称为 *cassette* 的文件中。然后，当我们需要向该第三方 API 发出相同的请求时，ExVCR 会 *重放* 该请求，并从 cassette 中返回响应，而不会进行任何真实的 HTTP 调用。到现在你可能明白为什么它叫 ExVCR 了：cassettes（盒式磁带）、recording（录制）、replaying（重放）……这很合理。

ExVCR 的工作方式是为广泛使用的 Erlang 和 Elixir HTTP 客户端（如内置的 httpc 或 hackney）创建隐式模拟。⁶ ⁷ 这些模拟会拦截请求，如果没有对应的 cassette 就录制它们，或者从相应的 cassette 中重放请求。这种方法在你使用 ExVCR 不支持的 HTTP 客户端时会受到限制，因为 ExVCR 将无法工作。然而，许多应用程序确实使用 ExVCR 支持的客户端，因此它仍然值得探索。

让我们看看如何更改 SoggyWaffle.WeatherAPI 测试以使用 ExVCR。首先添加 :ex_vcr 作为依赖项：

```
integration_tests/soggy_waffle_actual_integrations/mix_with_ex_vcr.exs
defp deps do
  [
    # «其他依赖项»
    {:ex_vcr, ">= 0.0.0", only: :test}
  ]
end
```

get_forecast/1 函数使用 HTTPPoison 作为其 HTTP 客户端，而 HTTPPoison 底层使用 :hackney，因此 ExVCR 可以工作。现在我们需要调用 `use ExVCR.Mock` 以在测试中使用 ExVCR DSL，并且必须使用 ExVCR.Adapter.Hackney 适配器。

```
integration_tests/soggy_waffle_actual_integrations/test/soggy_waffle/weather_api_test_ex_vcr.exs
use ExVCR.Mock, adapter: ExVCR.Adapter.Hackney
```

ExVCR 提供了一个 `use_cassette/2` 宏，它接受一个 cassette 名称和一个代码块。在代码块中执行的请求会被录制到指定的 cassette 中，并从中重放。让我们重写 get_forecast/1 测试以使用 `use_cassette/2`。

```
integration_tests/soggy_waffle_actual_integrations/test/soggy_waffle/weather_api_test_ex_vcr.exs
test "get_forecast/1 hits GET /data/2.5/forecast" do
  query = "losangeles"
  app_id = "MY_APP_ID"

  use_cassette "weather_api_successful_request" do
    assert {:ok, body} =
           SoggyWaffle.WeatherAPI.get_forecast("Los Angeles")
  end
end
```

6. http://erlang.org/doc/man/httpc.html
7. https://github.com/benoitc/hackney

assert %{"list" => [weather | _]} = body
assert %{"dt" => _, "weather" => _} = weather
# <<potentially more assertions on the weather>>
end
```

首次运行此测试时，请求会针对真实的天气 API 发出。天气 API 返回响应后，该响应会被记录到一个名为 `weather_api_successful_request` 的录像带中。我们使用描述性且唯一的名称，以避免与其他录像带冲突。当再次运行相同的测试时，不会发出任何 HTTP 请求，而是将录像带中记录的响应返回给 HTTP 客户端。

这种方法与测试服务器的不同之处在于，它更少关注于断言请求是否正确发出。录像带的主要目标是完全像真实的第三方服务一样运行，而无需编写代码来模拟该第三方服务。事实上，其工作流程比测试服务器更简单：我们只需用 `use_cassette/2` 包装我们的代码，然后继续我们的工作。然而，录像带与测试服务器存在一个类似的问题，即它们可能与实际 API 不同步。不过，录像带的解决方案相对简单，因为我们只需删除过时的录像带并重新运行测试，即可重新创建最新的录像带。

为了进一步推动保持录像带更新的想法，我们可以在持续集成（CI）服务器上运行测试时，始终强制发出真实请求。这样，我们在本地机器上开发时可以避免发出真实的 HTTP 请求，但 CI 服务器（通常运行频率低得多）将确保录像带没有过时。这种方法在很大程度上取决于向真实 API 发出请求意味着什么。在天气 API 示例中，向 `/data/2.5/forecast` 发出真实请求是可行的：如果仅在 CI 中进行，那么我们不太可能对速率限制产生负面影响。在其他情况下，发出请求可能会花费金钱或导致问题，因此在每次 CI 运行时发出真实请求可能并不理想。此外，我们通常希望 CI 在运行之间可重现且一致，而依赖外部 API 的可用性可能并不可行。

我们最喜欢的录像带用例是允许你通过其 API 设置和拆除资源的外部服务。例如，天气 API 可以公开用于注册和删除命名查询的端点。现在，如果我们想测试是否可以通过命名查询来查询预报，我们可以在同一个测试中创建命名查询、测试相应的函数并删除命名查询。在这个用例中，录像带仅仅变成了 HTTP 请求的“缓存”。即使不使用录像带（例如在 CI 中），测试也会创建并销毁运行测试所需的所有资源，使外部服务的状态保持不变。

使用 ExVCR 时需要牢记的一个重要实践是 *切勿重复使用录像带*。如果你有两个测试发出相同的请求，你可能会倾向于使用相同的录像带，但很有可能在某个时刻，其中一个测试发出的请求会发生轻微变化，然后事情就不再正常工作了。如果你在每个测试中使用不同的录像带，你就能保证在这方面不会出问题。

让我们回顾一下本节讨论的内容，并看看哪种方法最适合不同的用例。

### 测试外部服务的最佳方法是什么？

我们看到了测试第三方 HTTP 服务的三种可能方法：发出真实请求、运行模拟服务的测试服务器，或者记录真实请求并重放它们。正如我们行业中常见的情况一样，这些方法中没有绝对的最佳方法。每种方法都更适合某些用例。

如果你可以对服务发出真实请求，那么这样做通常是个好主意。许多 HTTP 服务专门提供用于测试的沙盒环境，或者是幂等的，这意味着你可以发出请求而不影响服务的状态。即使在这些情况下，如果你不想在测试中依赖互联网连接，你可能也想避免真实请求的方法。如今，没有互联网连接的情况很少见，但有些情况（比如在飞机上）会让你失去互联网连接。如果连接不稳定，依赖互联网连接也可能导致各种奇怪的问题。就个人而言，我们喜欢一种能很好处理这种情况的变通方法：我们将使用互联网的测试标记为 `@tag :requires_internet`。这样，如果你没有可用的连接，你可以运行 `mix test --exclude requires_internet`，仍然运行所有不需要连接的测试。如果你很少没有连接，这是一个很好的变通方法。需要考虑的一点是，这种方法不一定能让你测试来自外部服务的不同类型的响应（例如临时错误），因此你可能需要将其与其他方法结合使用。

如果你想严格控制第三方 API 的行为方式，那么构建测试服务器是可行的方法。这让你可以测试 API 的不同响应，并给你灵活性。然而，权衡之处在于你必须构建测试服务器，然后使其与真实 API 保持同步。

如果你想完美地模拟 API 并使用受支持的 HTTP 客户端之一，那么 ExVCR 是一个不错的选择。权衡之处在于你必须保持录像带更新，但这是你只能通过采用真实请求方法才能避免的事情。

### 测试非 HTTP 服务

在前面的章节中，我们主要讨论了测试基于 HTTP 的第三方服务。我们探讨了如何为这些服务构建替身，然后如何测试与实际服务的交互。我们讨论的概念大多也适用于非 HTTP 服务。例如，如果你正在与一个公开二进制协议的服务通信，你可以构建一个接口（带有行为），指定如何与该服务交互。然后你可以使用依赖替身来测试通过该接口与服务通信的组件。然而，测试与不公开 HTTP 接口的服务的实际交互要复杂一些，因为可用的工具较少。如果你想构建测试服务器，你通常必须在 TCP 等底层协议之上自己实现。如果你想使用录像带，你必须自己实现所有必要的基础设施，因为除了 HTTP 之外，没有其他协议的 ExVCR 对应物。

幸运的是，大多数第三方服务都提供 HTTP API。通常，不提供 HTTP API 的外部系统是我们可以控制的，例如数据库或消息队列。

现在我们对如何测试外部服务有了很好的概念，让我们快速讨论一下端到端测试。

### 端到端测试

端到端测试是比集成测试高一级的测试。端到端测试不是测试系统组件之间或系统与外部依赖之间的集成，而是从端到端地测试整个系统，就像最终用户可能使用的那样。

让我们从更广阔的角度来看待天气 API 示例，并思考整个系统。端到端测试应该从用户的角度测试系统。在这种情况下，端到端测试将启动系统并对可观察的变化进行断言。例如，端到端测试可以启动系统，然后等待关于下雨的警报。

端到端测试背后的原则是测试真实系统，因此使用依赖替身很少有意义。然而，依赖替身所引入的架构仍然有用，因为我们在运行端到端测试时可以将替身替换为真实的外部依赖。

不幸的是，当涉及到与外部依赖的接口时，很难找到端到端测试的模式，因为找到模式通常取决于外部依赖的性质以及系统被允许如何使用它。

当涉及到端到端测试模拟被测系统的用户时，也很难找到模式。与与外部系统的交互一样，这在很大程度上取决于我们正在测试的系统的性质。例如，如果我们正在测试一个公开 HTTP API 的系统，那么我们可能想在端到端测试中使用 HTTP 客户端，并像 API 的客户端一样对系统执行实际请求。如果我们的系统是一个可以从浏览器访问的网站，我们将使用能够模拟人类浏览器交互的工具。我们将在 [第 6 章，测试 Phoenix，第 155 页](Chapter 6, Testing Phoenix, on page 155) 中更深入地探讨其中一些方法。

## 总结

我们了解了集成测试和端到端测试的实践。我们深入讨论了为与外部系统交互的系统部分编写集成测试的方法，并了解了一些用于此目的的 Elixir 特定工具。在下一章中，我们将探讨测试 Elixir 和 Erlang 领域中最独特的工具之一——OTP 抽象集。在那里，我们将看到本章中提到的一些内容在更实际的场景中被使用。

## 第三章

## 测试 OTP

在前两章中，我们建立了一个思维框架，用于思考和处理不同层级的测试。现在，我们拥有了通过单元测试来测试独立代码片段的工具，通过集成测试来测试系统中相互交互的部分，以及通过端到端测试来测试整个系统。我们涵盖了许多 Elixir 特有的模式，但也讨论了通用的测试实践。在本章中，我们将专注于 Elixir 特有的内容：OTP 抽象集。我们将更深入地探讨如何测试一些 OTP 抽象，例如 GenServers 和监督者，同时也会讨论测试异步代码时的一些模式和注意事项。

本章我们将从讨论如何测试 GenServers 开始，它们通常被认为是 OTP 中*基础*的抽象。

### 测试 GenServer

让我们回顾一下：GenServer 是一个持有状态的进程，并可选地提供一个接口来读取或更新该状态。OTP 抽象了 GenServer 的所有通用部分，例如生成进程、拥有接收循环和发送消息。留给用户的是实现*回调*，这些回调包含了特定于某个 GenServer 的代码。

我们将看到如何在 Soggy Waffle 应用程序中使用 GenServer，但我们希望从一个独立的示例开始。这将使说明一些概念变得更容易。我们将使用一个 GenServer，它提供一个简单的滚动平均值，计算最近 *N* 个数值测量值的平均值。我们可以从一个简单的实现开始，查看 GenServer 暴露的公共 API：

```elixir
testing_otp/rolling_average/overloaded_genserver.ex
def start_link(max_measurements) do
  GenServer.start_link(__MODULE__, max_measurements)
end

def add_element(pid, element) do
  GenServer.cast(pid, {:add_element, element})
end

def average(pid) do
  GenServer.call(pid, :average)
end
```

我们有一个启动 GenServer 的函数，一个将新元素存储到 GenServer 的函数，以及一个获取 GenServer 在给定时间存储的元素平均值的函数。从公共 API 中，我们知道这将是一个 GenServer（因为调用了 GenServer 函数），但我们不知道 GenServer 的内部状态或 `add_element/2` 和 `average/1` 功能的实现会是什么样子。

现在让我们来检查它们。

内部状态将是一个包含两个字段的结构体：GenServer 一次将存储的最大测量值数量，以及测量值本身。

```elixir
testing_otp/rolling_average/overloaded_genserver.ex
defmodule RollingAverage do
  use GenServer

  defstruct [:size, :measurements]
end
```

接下来，让我们看看 `init/1`、`handle_call/3` 和 `handle_cast/2` 回调的实现。

```elixir
testing_otp/rolling_average/overloaded_genserver.ex
@impl GenServer
def init(max_measurements) do
  {:ok, %__MODULE__{size: max_measurements, measurements: []}}
end

@impl GenServer
def handle_call(:average, _from, state) do
  {:reply, Enum.sum(state.measurements) / length(state.measurements), state}
end

@impl GenServer
def handle_cast({:add_element, new_element}, state) do
  measurements =
    if length(state.measurements) < state.size do
      [new_element | state.measurements]
    else
      without_oldest = Enum.drop(state.measurements, -1)
      [new_element | without_oldest]
    end

  {:noreply, %__MODULE__{state | measurements: measurements}}
end
```

很好。让我们继续进行测试。

#### 编写测试

我们该如何测试这个 GenServer？我们提到了三个不同的选项：初始化、向队列添加一个数字以及获取当前平均值。我们将测试这三个。我们的第一个测试专注于初始化：

```elixir
testing_otp/rolling_average/overloaded_genserver_test.exs
defmodule RollingAverageTest do
  use ExUnit.Case

  describe "start_link/1" do
    test "accepts a measurement count on start" do
      max_measurements = 3
      assert {:ok, _pid} = RollingAverage.start_link(max_measurements)
    end
  end
end
```

我们正在测试用整数列表大小初始化 GenServer 不会导致问题，并返回一个 `{:ok, pid}` 元组。从测试的角度来看，我们还不知道这个大小是否真的被 GenServer 使用（以及是否正确使用），但这个测试帮助我们了解 GenServer 至少可以启动而不会引起问题。

现在我们需要测试调用 `add_element/2` 是否会向队列添加一个元素。让我们先看看测试本身，然后解析发生了什么。

免责声明：我们即将展示的测试有点糟糕。我们稍后会解释原因。

```elixir
testing_otp/rolling_average/overloaded_genserver_test.exs
describe "add_element/2" do
  test "adding an element to a full list rolls a value" do
    max_measurements = Enum.random(3..10)
    {:ok, pid} = RollingAverage.start_link(max_measurements)

    # "Fill" the measurements with 4s.
    for _ <- 1..max_measurements do
      RollingAverage.add_element(pid, 4)
    end

    assert %{size: ^max_measurements, measurements: measurements} =
             :sys.get_state(pid)

    expected_measurements = List.duplicate(4, max_measurements)
    assert measurements == expected_measurements

    # We add an element that we know causes an "overflow".
    RollingAverage.add_element(pid, 1)

    assert %{size: ^max_measurements, measurements: measurements} =
             :sys.get_state(pid)

    expected_measurements = [1 | List.duplicate(4, max_measurements - 1)]
    assert measurements == expected_measurements
  end
end
```

首先请注意，该测试设置为使用动态大小的列表。当在测试中可以选择静态值与动态值时，始终倾向于使用动态值。这种选择使得你不太可能因为测试强制你的代码仅与特定值一起工作而错过边界情况。在这种情况下，我们从一个由 4 组成的列表开始，其长度等于我们传递给 `start_link/1` 的最大测量值数量（这个数字是动态的）。然后，我们用这个列表填充被测 GenServer 的状态，并查看 GenServer 的状态以断言预期状态。之后，我们向 GenServer 添加一个 5，这导致测量值列表“溢出”，删除了第一个添加的元素（一个 4）。最后，我们再次查看 GenServer 状态，并验证最旧的测量值确实已被丢弃，新的测量值已添加到状态中。

使用动态值时，重要的是确保它们在测试失败的反馈中显示出来。在这种情况下，你可以看到 `max_measurements` 被固定（pinned），并将成为失败反馈的一部分。这使得在调试时更容易重现相同的条件。

`add_element/2` 测试做了很多事情，但最大的问题是，如果不使用系统调用来查看 GenServer 并获取其状态（如第 12 行所示），它就无法测试任何东西。我们的测试必须知道 GenServer 将测量值存储为列表。这违反了代码周围黑盒的概念：测试代码必须知道代码的内部细节才能通过。然而，我们希望即使我们更改了代码的内部细节但保持公共 API 不变，我们的测试仍然能够通过。例如，如果我们从列表切换到 Erlang 队列（参见 :queue¹）作为内部状态表示，那么在这里就不会发生这种情况。我们警告过你这个测试会有点糟糕。

1. https://erlang.org/doc/man/queue.html

我们的第三个测试稍微简单一些。结合之前的测试，我们确信我们的“滚动”行为是有效的，因此这里我们只关注 cast 回调返回平均值。不过，再次强调，在 GenServer 中设置状态是测试的很大一部分。

```elixir
testing_otp/rolling_average/overloaded_genserver_test.exs
describe "average/1" do
  test "it returns the average for the elements" do
    max_measurements = 2
    {:ok, pid} = RollingAverage.start_link(max_measurements)

    RollingAverage.add_element(pid, 5)
    RollingAverage.add_element(pid, 6)
    assert RollingAverage.average(pid) == 5.5

    RollingAverage.add_element(pid, 7)
    assert RollingAverage.average(pid) == 6.5
  end
end
```

拥有健壮的测试需要一点动态设置，如前所述，我们使用了一个通常最好避免的调用（`:sys.get_state/1`），以允许测试分支行为，而无需尝试解释 `average/1` 函数的结果。违反黑盒模型是一种测试坏味道（test smell），但如果没有它，我们的测试将不得不非常多，因为它们必须设置各种不同的状态并解释从 `average/1` 返回的值。这种方法不仅创建了许多需要维护的测试；它还给任何试图理解测试内容的人带来了相当大的认知负担。

这个例子是基础的，但内部逻辑越复杂，理解测试就越困难。人们会非常倾向于越来越多地深入 GenServer 获取其状态。在下一节中，我们将探讨如何重新思考我们的代码，使其变得更健壮，同时更容易测试。

#### 隔离功能核心

解决这个问题的一个更简单的解决方案是将逻辑从 GenServer 的模块中移出，放入一个新的纯函数式模块中。这使你可以利用纯函数式代码易于测试的优势，同时让 GenServer 测试专注于 GenServer 最擅长的事情：维护状态和提供 API。

首先，让我们看看纯函数式模块的测试和代码，我们将称之为 `RollingAverageMeasurements`，因为它现在将处理我们大部分的代码逻辑。这个模块简洁且作用域清晰：

#### 测试纯函数代码

我们将所有纯数据结构逻辑移到了这个模块中。`new/1` 函数（第 2 行）返回一个全新的测量值集合。在这里，我们将测量值数据结构设计为一个二元元组，其中第一个元素是测量值列表，第二个元素是允许的最大测量值数量。我们将这两个值都存储在数据结构中，这样数据结构就包含了执行 GenServer 所需操作的所有必要信息。通过将这个数据结构“隐藏”在模块内部并提供一组函数来操作它，我们可以在不触及 GenServer 的情况下更改其内部表示。

`add_element/2`（第 6 行）和 `average/1`（第 16 行）函数包含了 GenServer 用于处理相应 `cast` 和 `call` 的基本相同逻辑，但它们通过接受我们的元组数据结构作为第一个参数，将数据结构的内部表示从 GenServer 本身隐藏起来。保持黑盒的边界完整，可以得到易于且安全重构的代码。

测试这种纯函数代码比测试整个 GenServer 容易得多。我们的第一个测试专注于在滚动平均数据结构中有空间时添加一个元素。

```elixir
# testing_otp/rolling_average/measurements_test.exs
defmodule RollingAverageMeasurementsTest do
  use ExUnit.Case

  describe "add_element/2" do
    test "adds an element when there are fewer elements than the size" do
      measurements = RollingAverageMeasurements.new(_max_measurements = 3)

      measurements =
        measurements
        |> RollingAverageMeasurements.add_element(1)
        |> RollingAverageMeasurements.add_element(2)

      assert RollingAverageMeasurements.add_element(
               measurements,
               3
             ) == {[3, 2, 1], 3}
    end
  end
end
```

因为我们测试的是无状态代码，所以测试只需要专注于传入参数并断言返回值。不需要复杂的状态设置。从阅读第一个测试中可以看出，我们现在能够只专注于测试的*执行*和*验证*阶段，这表明我们已经转向了纯函数代码的测试模式。你会看到这个测试检查了内部数据结构表示（元组）。这没问题，因为从某种意义上说，我们是在黑盒*内部*，而该数据结构的外部用户仍然不需要知道它的样子。

在我们之前的测试中，验证滚动平均的“滚动”部分是否工作很困难，因为它被隐藏在 GenServer 的接口后面，需要设置状态，并最终鼓励我们违反黑盒的边界以保持测试数量最少。相反，通过将所有部分显式化，我们也可以对代码的滚动行为进行功能测试：

```elixir
test "adding an element to a full list rolls a value" do
  initial_measurements =
    RollingAverageMeasurements.new(_max_measurements = 3)

  measurements =
    RollingAverageMeasurements.add_element(measurements, 1)

  measurements =
    RollingAverageMeasurements.add_element(measurements, 1)

  measurements =
    RollingAverageMeasurements.add_element(measurements, 1)

  assert RollingAverageMeasurements.add_element(measurements, 3) ==
         {_list = [3, 1, 1], _max_measurements = 3}
end
```

随着测试复杂性的降低，弄清楚如何使输入动态化几乎变得有趣起来。测试非常直接且易于阅读，即使使用了动态列表大小。这是使用函数代码进行*设置*的一个好例子。它不会影响任何东西的状态，因此不需要*拆卸*。但我们确实需要做一点工作来为测试创建正确的参数。

我们只需要在测量模块中再添加一个测试：计算列表的平均值。如果 Elixir（或 Erlang）自带一个平均值函数，我们可能可以跳过这个测试，但添加一个测试和一个函数很简单：

```elixir
describe "average/1" do
  test "it returns the average of the list" do
    max_measurements = Enum.random(1..100)
    measurements = RollingAverageMeasurements.new(max_measurements)

    input_list = Enum.take_random(1..1_000, max_measurements)

    measurements =
      Enum.reduce(input_list, measurements, fn input, acc ->
        RollingAverageMeasurements.add_element(acc, input)
      end)

    expected_average = Enum.sum(input_list) / length(input_list)

    assert RollingAverageMeasurements.average(input_list) ==
             expected_average
  end
end
```

在这种情况下，测试中构建预期返回值的代码看起来会与我们代码本身的逻辑非常相似。这并不理想，因为代码非常基础。那么为什么还要有测试呢？这个测试将有助于防止回归。被测试的代码很可能在某个时候会被修改，拥有这个测试将确保没有人意外地破坏该功能。

我们的 GenServer 仍然需要测试，但其目的已经大大减少。它只保持状态并调用测量模块。这是一个我们可能想要扩展测试黑盒以包含经过良好测试的纯函数 `RollingAverageMeasurements` 模块的例子，如[第 75 页的图](#)所示。

因为测量代码经过良好测试并且由真正的纯函数组成，所以允许 GenServer 调用它的风险非常小。（请回顾我们在[第 1 章 单元测试，第 1 页](#)中关于定义单元测试范围的讨论，以获取更多信息。）虽然风险很低，但回报是我们不需要以一种笨重的方式修改我们的代码或测试来确保 GenServer 正在调用该工具并验证其发送的数据是否符合预期。相反，我们可以编写一些轻量级的测试，只确保外部行为存在，知道逻辑是单独测试的。

```elixir
# testing_otp/rolling_average/thin_genserver_test.exs
defmodule RollingAverageServerTest do
  use ExUnit.Case

  describe "initialization" do
    test "accepts a measurement count on start" do
      assert {:ok, _pid} =
             RollingAverageServer.start_link(max_measurements: 3)
    end
  end

  describe "adding and averaging" do
    test "it returns the rolling average for the elements" do
      assert {:ok, _pid} =
             RollingAverageServer.start_link(max_measurements: 2)

      RollingAverageServer.add_element(pid, 5)
      RollingAverageServer.add_element(pid, 6)

      assert RollingAverageServer.average(pid) == 5.5

      RollingAverageServer.add_element(pid, 7)

      assert RollingAverageServer.average(pid) == 6.5
    end
  end
end
```

我们现在只剩下两个测试：一个确保初始化正确，一个确保基本操作按预期工作。我们的第一个测试（第 5 行）与之前相同，但它本来就很小且易于理解。通常，我们会将添加元素和计算列表平均值的两个行为的测试分开。然而，正如我们之前发现的，以不违反黑盒的方式测试元素的添加并不容易。不过，这没关系，因为我们已经通过测量模块测试了相关的逻辑。我们的第二个测试（第 12 行）运行了 GenServer 的基本用法，只做了足够的断言来验证它是否正常工作。

GenServer 的实现代码现在也更容易理解了：

```elixir
# testing_otp/rolling_average/thin_genserver.ex
defmodule RollingAverageServer do
  use GenServer

  defstruct [:measurements]

  def start_link(options) do
    max_measurements = Keyword.fetch!(options, :max_measurements)
    GenServer.start_link(__MODULE__, max_measurements)
  end

  def add_element(pid, element) do
    GenServer.cast(pid, {:add_element, element})
  end

  def average(pid) do
    GenServer.call(pid, :average)
  end

  @impl true
  def init(max_measurements) do
    measurements = RollingAverageMeasurements.new(max_measurements)
    {:ok, %__MODULE__{measurements: measurements}}
  end

  @impl true
  def handle_call(:average, _from, state) do
    average = RollingAverageMeasurements.average(state.measurements)
    {:reply, average, state}
  end

  @impl true
  def handle_cast({:add_element, new_element}, state) do
    measurements =
      RollingAverageMeasurements.add_element(
        state.measurements,
        new_element
      )

    {:noreply, %__MODULE__{state | measurements: measurements}}
  end
end
```

通过将代码设计为将逻辑抽取到一个纯函数模块中，我们将原本难以测试、难以理解的代码拆分成了两个测试文件和模块，使其更易于测试和理解。在可能的情况下，转向测试纯函数代码是一个巨大的胜利。有时这并不像我们的示例那样简单，有时你的代码会有非纯函数的依赖。在这些情况下，第2章“集成与端到端测试”（第35页）中讨论的想法就派上用场了。

现在，让我们快速看一下 ExUnit 工具箱中的一个实用工具，它可以帮助我们在测试中启动和停止 GenServer（以及其他“OTP 进程”）。

#### 在测试中控制 OTP 进程的生命周期

到目前为止，当我们在测试中需要启动一个 GenServer 时，我们总是直接调用 GenServer 的 `start_link/1` 函数。我们甚至对这个函数的返回值进行了断言。

```
assert {:ok, pid} = RollingAverageServer.start_link(max_measurements: n)
```

这种断言可能有助于测试 `start_link/1` 函数是否正常工作，但它有一些缺点。最重要的一点是，我们启动的进程与测试进程的生命周期绑定在一起，但绑定方式并不*干净*。这些进程只是*链接*在一起。当测试执行完毕时，测试进程将（平静地）终止；由于我们的 GenServer 进程与之链接，GenServer 也会随之终止。然而，测试进程并不知道它需要等待我们通过 `start_link/1` 启动的进程正常关闭。换句话说，我们启动的 GenServer 进程在下一个测试开始时可能仍在关闭过程中，这可能导致一些棘手的错误和竞态条件。

你可以想象为什么这种情况是有问题的：如果我们有两个测试启动同一个进程并使用相同的名称注册它，例如，如果第一个测试结束和下一个测试开始之间没有足够的时间，可能会发生名称冲突。让我们看一个例子，并假设我们的 RollingAverage 服务器在启动时接受一个 `:name` 选项，该选项会用一个名称注册它：

```
testing_otp/rolling_average/server_with_name_start_link_test.exs
test "some test" do
  assert {:ok, _pid} =
    RollingAverageServer.start_link(
      name: :my_server,
      max_measurements: 3
    )
```

```
# <<断言>>
end

test "some other test" do
  assert {:ok, _pid} =
    RollingAverageServer.start_link(
      name: :my_server,
      max_measurements: 3
    )

  # <<其他断言>>
end
```

在这两个测试中，服务器都是使用相同的名称 `:my_server` 选项启动的。当 ExUnit 完成运行其中一个测试并开始另一个测试时，无法保证在 `:my_server` 名称下注册的服务器（在上一个测试中启动的）已经终止。因此，第二个测试有可能失败，因为另一个使用相同 `:my_server` 名称注册的服务器无法启动。

幸运的是，ExUnit 提供了一个有用的变通方法：`ExUnit.Callbacks.start_supervised/1`。这个函数接受一个*子规范*，用于在它为你设置的临时监督者下启动你的进程。让我们先看看它的实际应用：

```
testing_otp/rolling_average/thin_genserver_test_with_start_supervised.exs
defmodule RollingAverageServerTest do
  use ExUnit.Case

  describe "initialization" do
    test "accepts a measurement count on start" do
      assert {:ok, _pid} =
        start_supervised(
          {RollingAverageServer, max_measurements: 3}
        )
    end
  end
end
```

`start_supervised/1` 在成功时仍然返回 `{:ok, pid}`，在失败时返回 `{:error, reason}`。在幕后，它设置了一个临时监督树，将给定的进程作为其子进程之一。就我们目前所见，它的行为几乎与我们手动的 `start_link/1` 断言完全相同。魔法发生在测试关闭时。由于 ExUnit 知道你是在它的临时监督者下启动了这个进程，它也知道当测试执行完毕且测试进程退出时，它必须关闭子进程。当测试执行完毕时，ExUnit 将使用正确的监督者关闭语义，优雅地关闭你通过 `start_supervised/1` 启动的所有进程。

这意味着它会在开始下一个测试之前等待进程关闭。

当你需要在许多测试中反复启动一个进程时，每次都写 `assert {:ok, pid}` 是没有意义的，因为你并没有有效地测试进程*每次*都正确启动。也就是说，它应该每次都正确启动，但这并不是你测试的*重点*。我们可以看到这正好发生在我们最初的 `RollingAverageServerTest` 的第14行，我们断言 `start_link/1` 返回 `{:ok, pid}`，尽管这不是测试的重点。在这些情况下，ExUnit 提供了另一个有用的工具 `start_supervised!/1`。它的作用与 `start_supervised/1` 相同，但如果进程启动失败，它会引发一个异常。我们可以在测试中使用它来确保我们启动了进程，而无需对 `{:ok, pid}` 元组进行断言：

```
elixir
testing_otp/rolling_average/thin_genserver_test_with_start_supervised.exs
describe "adding and averaging" do
  test "it returns the rolling average for the elements" do
    pid = start_supervised!({RollingAverageServer, max_measurements: 2})

    RollingAverageServer.add_element(pid, 5)
    RollingAverageServer.add_element(pid, 6)

    assert RollingAverageServer.average(pid) == 5.5

    RollingAverageServer.add_element(pid, 7)

    assert RollingAverageServer.average(pid) == 6.5
  end
end
```

虽然不那么常用，但 ExUnit 还提供了一个辅助函数，用于在测试执行完毕*之前*关闭通过 `start_supervised/1`（或 `start_supervised!/1`）启动的进程。这个辅助函数是 `ExUnit.Callbacks.stop_supervised/1`（以及镜像的 `stop_supervised!/1`）。接下来我们要展示的测试是人为设计的，并不是最有用的，但它将帮助我们展示 `stop_supervised/1` 的实际应用，请耐心看完。

```
elixir
testing_otp/rolling_average/thin_genserver_test_with_start_supervised.exs
describe "error cases" do
  test "asking for the average if the server has stopped crashes" do
    pid = start_supervised!({RollingAverageServer, max_measurements: 2})

    RollingAverageServer.add_element(pid, 5)
    RollingAverageServer.add_element(pid, 6)

    stop_supervised!(RollingAverageServer)

    assert {:noproc, _} = catch_exit(RollingAverageServer.average(pid))
  end
end
```

忽略对 `catch_exit/1` 的调用。我们将在关于 `catch_exit` 和 `catch_throw` 的侧边栏中讨论它。如你所见，在这个测试中，我们需要在测试结束前关闭我们的 GenServer。`stop_supervised!/1` 来救场了！`stop_supervised/1` 和 `stop_supervised!/1` 仍然会优雅地关闭启动的进程，所以我们实际上不必担心竞态条件。一个需要注意的特殊之处是，这些辅助函数接受要关闭的进程的*子 ID*，而不是它的 PID。这与 Supervisor 模块中关闭子进程的 API 一致，这些 API 倾向于使用子进程的 ID 而不是它们的 PID。在我们的例子中，`use GenServer` 的默认设置意味着我们的 GenServer 的子 ID 是它的模块名 `TestingElixirCodeSamples.RollingAverageServer`。

> ### catch_exit 和 catch_throw

在前面的测试中，我们使用了一个以前没有用过的宏：`catch_exit/1`。ExUnit 提供了两个类似的、不言自明的宏，分别叫做 `catch_exit/1` 和 `catch_throw/1`。它们运行你给它们的表达式，并断言该表达式分别*退出*或*抛出*某些东西。

我们不会在这里介绍这两个断言辅助工具。主要原因是，在 Elixir 中，强烈不鼓励拥有一个会退出或抛出某些东西的公共接口。我们绝对不希望你使用退出或抛出作为控制流机制暴露给你的代码用户（这可能包括你系统本身的其他部分）。抛出对于控制流可能很有用，尤其是在深度嵌套的循环和递归函数中，但你应该始终捕获它们，而不将抛出的项暴露给代码的用户。退出则不同：在你的进程不知道还能做什么的情况下，它们可能有意义。但大多数情况下，它们是 Erlang 的遗留物。在我们上面的测试中，如果对一个不活跃的服务器发出 `GenServer.call/3`，GenServer 模块会退出。如今，Elixir 开发者在这种情况下可能会使用 `raise`，你可以使用 `assert_raise` 来测试它。好吧，事实就是如此。有时，我们必须处理退出和抛出。在这些情况下，`catch_exit/1` 和 `catch_throw/1` 会为你服务。

最后一件事。你可能想知道为什么这些是宏。为什么它们不是接受一个匿名零参数函数的函数，比如 `catch_exit(fn -> ... end)`？嗯，事实证明，没有真正的理由。这些是在 Elixir 团队乐于到处使用宏的时候添加到 ExUnit 中的。现在改变已经太晚了！

在本节中，我们研究了如何测试一个与其客户端有“正常”交互的 GenServer，即同步或异步请求。然而，GenServer 也可以用作持有状态的后台进程。GenServer 的一个常见用途是作为根据其状态*周期性*执行某些操作的进程。测试这些是很棘手的。让我们一起来看看。

#### 测试周期性操作

终于可以回到我们心爱的 Soggy Waffle 应用了。我们已经了解了如何测试一个本质上是*保持某些状态*的 GenServer。GenServer 的另一个常见用途是在系统中创建一个*周期性*执行操作的进程。例如，你可以有一个每五分钟重置缓存的 GenServer，或者一个每隔几秒检查系统环境变量变化并在变化时更新系统其他部分的 GenServer。

对于 Soggy Waffle，我们需要类似刚才描述的功能。Soggy Waffle 的目的是在接下来几小时内可能下雨时提醒我们。为此，应用程序需要*周期性*地调用天气 API，检查给定地点的天气预报是否有雨。还记得我们在第 1 章“单元测试”（第 1 页）和第 2 章“集成与端到端测试”（第 35 页）中使用的天气 API 吗？我们终于可以将其付诸实用了。

仅仅周期性地调用天气 API 并在接下来几小时内有雨时发出警报，并不足以使应用正常工作。应用程序还需要避免在每次预报说两小时后会下雨时都提醒我们：如果我们每 30 分钟检查一次 API，而预报说两小时后会下雨，我们不能每三十分钟就提醒一次。在这个世界上，我们已经被太多东西提醒了。我们需要在某个地方存储一些数据，以帮助我们避免无用的警报。这听起来像是保持状态。

因此，我们的用例很明确：执行一些周期性操作并存储一些状态。看来解决这个问题的最佳工具正是 GenServer——真是意想不到的转折。

还有一个细节需要说明。我们希望 Soggy Waffle 通过短信提醒我们。为了发送短信，我们将使用像 Twilio 这样的第三方集成服务。² Soggy Waffle 将通过 HTTP 与 Twilio 通信，而 Twilio 将处理发送短信的繁琐细节。我们不会深入探讨与 Twilio 交互的代码细节，只会展示我们将使用的 Twilio *接口*。其理念与第 2 章“集成与端到端测试”（第 35 页）中讨论的相同：在隔离系统的各个部分时，我们主要关心这些隔离部分暴露的接口。内部实现则是另一个问题。以下是我们将可用的接口：

2. [https://www.twilio.com](https://www.twilio.com)

```elixir
defmodule SoggyWaffle.Twilio.Behaviour do
  @callback send_sms(phone_number :: String.t(), text :: String.t()) ::
            :ok | {:error, reason :: term()}
end

defmodule SoggyWaffle.Twilio do
  @behaviour SoggyWaffle.Twilio.Behaviour

  @impl true
  def send_sms(phone_number, text)
      when is_binary(phone_number) and is_binary(text) do
    # 在此处调用 Twilio API
  end
end
```

我们将再次使用 Mox 为这个接口创建一个替身。³ 这就是为什么我们添加了 SoggyWaffle.Twilio.Behaviour 行为。我们稍后将使用这个替身来确保天气检查器进程调用了 Twilio 接口（并且可能检查检查器*如何*以及*调用了多少次*，但让我们不要操之过急）。

```elixir
Mox.defmock(SoggyWaffle.TwilioMock, for: SoggyWaffle.Twilio.Behaviour)
```

既然我们有了发送警报的计划，让我们从一个满足我们需求的简单 GenServer 开始，以便我们了解测试此类内容的挑战。

##### 从简单开始：一个不保持状态的 GenServer

我们将编写我们能想到的最简单的 GenServer。在这个阶段，我们甚至不关心存储我们将要发送的警报：我们想专注于周期性操作部分。我们想要执行的操作本身包括调用天气 API 获取天气预报，检查接下来几小时内是否有雨，并在预计有雨时可能通过短信发出警报。我们将我们的周期性操作 GenServer 称为 SoggyWaffle.WeatherChecker：

```elixir
defmodule SoggyWaffle.WeatherChecker do
  use GenServer

  @twilio_module Application.fetch_env!(:soggy_waffle, :twilio_module)

  def start_link(opts) do
    GenServer.start_link(__MODULE__, opts)
  end

  @impl GenServer
  def init(opts) do
    interval = Keyword.fetch!(opts, :interval)

    state = %{
      city: Keyword.fetch!(opts, :city),
      phone_number: Keyword.fetch!(opts, :phone_number),
    }

    :timer.send_interval(interval, self(), :tick)

    {:ok, state}
  end

  @impl GenServer
  def handle_info(:tick, state) do
    # TODO: 搞清楚如何实际使用天气 API。
    if SoggyWaffle.rain?(state.city, DateTime.utc_now()) do
      @twilio_module.send_sms(state.phone_number, "It's going to rain")
    end

    {:noreply, state}
  end
end
```

3. https://github.com/plataformatec/mox

这个 GenServer 通过定期向自身发送“tick”（一个 Elixir 消息）来工作。我们在第 19 行使用 Erlang 函数 `:timer.send_interval/3`，每隔 interval 毫秒向 GenServer 自身（`self()`）发送 `:tick` 消息。⁴ 然后，我们在 `handle_info/2` 回调（第 25 行）中处理 `:tick` 消息。为了处理一个 tick，GenServer 会调用天气 API；如果天气 API 说会下雨，那么 GenServer 就会向提供的电话号码发送一条包含降雨警报的短信。

还有一点需要注意：在第 4 行，我们使用了第 2 章“集成与端到端测试”（第 35 页）中展示的模式来读取调用 Twilio 接口时要使用的模块。在测试中，这将允许我们将 SoggyWaffle.Twilio 替换为其替身 SoggyWaffle.TwilioMock。

##### :timer.send_interval/3 还是 Process.send_after/3？

对于需要*最多*在每个给定间隔内执行给定次数的周期性操作，不鼓励使用 `:timer.send_interval/3`。原因是计时器会以相同的间隔触发，但如果你的进程执行某些操作花费的时间异常长，或者被其他因素阻塞，那么它最终可能会“堆积” tick 消息，然后在没有足够间隔的情况下执行它们。在这些场景中，更常见的方法是使用 `Process.send_after/3` 一次发送一个 tick 消息。然后你可以在处理每个 tick 消息后调用 `Process.send_after/3`，以确保在处理后续 tick 消息之间至少会经过给定的间隔。对于我们的示例，间隔很长，所以我们选择不使代码复杂化，而是使用了 `:timer.send_interval/3`，但我们想强调 `:timer.send_interval/3` 并不总是最佳选择。

4. http://erlang.org/doc/man/timer.html#send_interval-3

我们该如何测试这个呢？事实证明，这并不那么简单。让我们看看代码，然后逐步分析：

```elixir
# testing_otp/periodic_actions/first_iteration_weather_checker_test.exs
defmodule SoggyWaffle.WeatherCheckerTest do
  use ExUnit.Case, async: true

  import Mox

  setup [:set_mox_from_context, :verify_on_exit!]

  test "when the process \"ticks\", the Twilio interface is called" do
    interval_in_ms = 5
    phone_number = "+1 111 11 1111"

    stub(SoggyWaffle.TwilioMock, :send_sms, fn to, text ->
      assert to == phone_number
      # TODO: 对 text 进行断言
      :ok
    end)

    start_options = [
      interval: interval_in_ms,
      city: "Los Angeles",
      phone_number: phone_number
    ]

    start_supervised!({SoggyWaffle.WeatherChecker, start_options})
    Process.sleep(interval_in_ms * 2)
  end
end
```

该测试以较低的间隔（五毫秒）启动 SoggyWaffle.WeatherChecker GenServer，以便 GenServer “足够快”地调用 Twilio 接口，然后检查 Twilio 接口是否被调用。正如我们在第 2 章“集成与端到端测试”（第 35 页）中学到的，我们可以使用 `Mox.stub/3` 来检查接口的 `send_sms/2` 函数是否被调用。请记住，`Mox.stub/3` 并不保证替身被调用；它只提供了一种在存根函数被调用时执行代码的方式。由于我们的 GenServer 在启动后会“tick”，我们还需要确保等待第一个 tick 发生。由于我们控制着 tick 间隔，我们可以在测试中使用 `Process.sleep/1` 来等待。测试并确保足够的睡眠（比如，间隔时间的两倍），以确信桩函数已被调用。

这种方法可行，但测试质量很差。依赖`Process.sleep/1`通常是一个危险信号，因为当超时设置过短时，测试会变得脆弱；而超时设置过长时，测试又会变得缓慢。相反，我们可以使用Elixir中一个相当常见的技巧来精确控制时机：在桩函数中，我们可以在返回`:ok`之前向测试进程发送一条消息。这样，测试进程就可以使用`assert_receive/1`来等待从桩函数发送的消息。这至少能保证桩函数被调用（至少一次）。它不能保证当我们收到消息时，桩函数已经返回。解决这个问题更为棘手，因为我们不想破坏黑盒模型去检查GenServer正在做什么。幸运的是，我们知道我们的GenServer在调用桩函数后没有做太多事情，所以我们可以接受这种微小的不一致。以下是使用消息传递的更新代码：

```elixir
defmodule SoggyWaffle.WeatherCheckerTest do
  use ExUnit.Case, async: true

  # «与之前相同的设置»,

  test "when the process \"ticks\", the Twilio interface is called" do
    interval_in_ms = 5
    phone_number = "+1 111 11 1111"
    test_pid = self()
    ref = make_ref()

    stub(SoggyWaffle.TwilioMock, :send_sms, fn to, text ->
      assert to == phone_number
      # TODO: assert on text
      send(test_pid, {:send_sms_called, ref})
      :ok
    end)

    start_options = [
      interval: interval_in_ms,
      city: "Los Angeles",
      phone_number: phone_number
    ]

    start_supervised!({SoggyWaffle.WeatherChecker, start_options})

    assert_receive {:send_sms_called, ^ref}
  end
end
```

在这种消息中包含一个引用（通过`make_ref/0`生成）是一个好习惯，这样我们就能*确定*我们断言的消息就是我们想要断言的那条。我们如此确定的原因是，引用在实际应用中是足够唯一的术语（每个引用在调用`make_ref/0`大约$2^{82}$次后才会重复出现）。我们要强调的是，上述消息发送技术在覆盖异步代码的Elixir测试中非常常见。并不总是有更好的替代方案，所以这是一个值得掌握的好工具。

这个GenServer及其测试都能正常工作。然而，测试存在一个问题：如果我们决定重构GenServer，使其在“滴答”时发送两条或更多消息，测试仍会顺利通过。这是因为我们使用了`Mox.stub/3`，它允许桩函数被调用任意多次，而不对调用次数进行断言。让我们在下一节中尝试解决这个缺陷。

##### 在黑盒模型与实际需求之间取得平衡

Mox提供了完美的函数来满足我们的需求：`Mox.expect/4`。我们可以使用`expect/4`来确保`send_sms/2`函数恰好被调用一次。然而，由于我们测试对象的特性，问题依然存在。由于GenServer周期性地执行其操作，我们实际上不知道它在测试中会“滴答”多少次。例如，如果我们使用像上一节那样的快速间隔，而我们的机器特别慢，那么GenServer在单个测试过程中可能会“滴答”几次。所以问题出在我们测试的基础之上。

事实证明，要摆脱我们所处的困境相当困难。稍后我们将看到，这种情况很好地总结了与周期性操作相关的一整类测试问题。在本书中，我们始终尝试严格遵循测试原则，例如将应用程序代码视为黑盒，以及避免仅仅为了使测试更容易而更改应用程序代码。然而，我们之前已经稍微偏离了规则：例如，在编译时读取`@twilio_module`属性以便在测试期间交换Twilio接口模拟对象，这肯定是为了有利于测试而对应用程序代码所做的更改。在这种情况下，我们将采取类似但稍微更具侵入性的方法，对`SoggyWaffle.WeatherChecker`进行逻辑更改以使测试更容易。我们正在*实用*且*有效*的清晰测试之间走钢丝。

我们遇到的根本问题是，我们的GenServer在后台执行一个周期性操作，一旦启动，就会持续重复，直到我们停止GenServer本身。那么，如果我们不周期性地执行操作，而是“按需”执行呢？我们当前的`SoggyWaffle.WeatherChecker`不支持这一点，但这是我们可以改变的。我们将在启动GenServer时添加对`:mode`选项的支持。此选项控制GenServer是像现在这样周期性地执行“滴答”（`:periodic`模式），还是由我们手动触发每次“滴答”（`:manual`模式）。

```elixir
# testing_otp/periodic_actions/weather_checker_with_mode.ex
defmodule SoggyWaffle.WeatherChecker do
  use GenServer

  # <<与之前相同的模块属性和start_link/1>>

  @impl GenServer
  def init(opts) do
    mode = Keyword.get(opts, :mode, :periodic)
    interval = Keyword.fetch!(opts, :interval)

    state = %{
      city: Keyword.fetch!(opts, :city),
      phone_number: Keyword.fetch!(opts, :phone_number)
    }

    case mode do
      :periodic ->
        :timer.send_interval(interval, self(), :tick)

      :manual ->
        :ok
    end

    {:ok, state}
  end

  @impl GenServer
  def handle_info(:tick, state) do
    # <<与之前完全相同的代码>>
  end
end
```

如你所见，我们所做的更改是最小的。现在，如果我们在启动GenServer时传递`mode: :manual`，GenServer将不会启动“滴答”循环。这意味着我们需要一种手动“滴答”的方式。这听起来可能很糟糕，但我们认为最好的方法是向GenServer发送一条`:tick`消息，以精确模拟`mode: :periodic`会执行的操作。这听起来不好，因为它依赖于我们GenServer的内部实现细节，从而破坏了黑盒模型。然而，我们相信这是一个简单而实用的解决方案，能够达到测试的目的：如果我们更改了内部实现，测试将会失败，这虽然不理想，但至少会发出信号表明有需要修复的问题，而不会悄无声息地溜走。我们可以想出更优雅的方式来隐藏这个实现细节，例如在GenServer中暴露一个`tick/0`函数，但我们相信，将对应用程序代码的更改保持在最小限度，比隐藏这个细节能带来更多的好处。

现在我们的测试可以以`:manual`模式启动GenServer，并使用`Mox.expect/4`来断言`send_sms/2`在测试期间恰好被调用一次：

```elixir
# testing_otp/periodic_actions/weather_checker_with_mode_test.exs
defmodule SoggyWaffle.WeatherCheckerTest do
  use ExUnit.Case, async: true

  # «与之前相同的设置»,
  test "when the process \"ticks\", the Twilio interface is called" do
    interval_in_ms = 5
    phone_number = "+1 111 11 1111"
    test_pid = self()
    ref = make_ref()

    start_options = [
      # The :mode option is set explicitly for testing.
      mode: :manual,
      interval: interval_in_ms,
      city: "Los Angeles",
      phone_number: phone_number
    ]

    pid = start_supervised!({SoggyWaffle.WeatherChecker, start_options})

    expect(SoggyWaffle.TwilioMock, :send_sms, fn to, text ->
      assert to == phone_number
      # TODO: assert on text
      send(test_pid, {:send_sms_called, ref})
      :ok
    end)

    send(pid, :tick)

    assert_receive {:send_sms_called, ^ref}
  end
end
```

我们还需要解决最后一个难题：如果我们想在应用程序的监督树中启动我们的GenServer怎么办？这很有可能发生，但这意味着我们的测试不能依赖于在测试中启动另一个`SoggyWaffle.WeatherChecker`，因为应用程序级别的GenServer和测试级别的GenServer都会调用相同的测试替身，这会使我们的`Mox.expect/4`断言变得不可靠。

这个问题更为普遍，与*单例资源*有关，这些是应用程序的组成部分，是单例并在应用程序启动时由应用程序启动。这些资源通常会在测试中引起不同类型的问题，因为通常你无法在测试中启动这些资源的其他实例（毕竟它们是单例），或者即使你可以在测试中启动其他实例，

#### 测试单例资源

在 Elixir 和 Erlang 应用中，拥有*单例资源*是很常见的。单例资源在你的应用中作为一个单一且唯一的单元存在。例如，一个具有全局注册名称的进程就是一个单例资源，因为系统中不可能同时存在另一个同名的进程。这个例子有点过于简化了。

一个更常见且现实的例子是，一个进程执行的操作应该最多由一个进程同时执行——例如，一个需要独占访问文件系统上某个文件的进程，或者一个定期通过短信通知用户即将下雨的进程。明白我们想说什么了吗？如果我们有多个这样的进程，那就会很糟糕，因为每个进程都会尝试发送短信，导致用户收到多次通知。解决方案可以是让这些进程共享一个已通知用户的列表，例如在 ETS 表中。然而，我们只是把问题转移了：单例资源现在变成了 ETS 表。哎呀。那么，我们如何测试这些场景呢？

我们真心认为单例资源通常是最难测试的东西之一。*编写*单例资源通常并不具有挑战性，因为在任何*给定*时间，你只会有一个资源实例在运行。然而，当你想要*测试*这些实例时，你通常需要启动额外的单例资源实例，以便在隔离环境中测试它们。我们将介绍一些测试单例资源的变通方法，但不要期望得到关于干净且成熟的测试模式的强力推荐。在这个领域，测试可能需要根据具体情况来考虑，而且 Elixir 社区似乎还没有找到一个被广泛接受的解决方案。

通常，在测试单例资源时，我们建议你首先识别*是什么让它成为单例资源*。是注册的名称吗？是它被允许操作某个特定文件的事实吗？也许它是与外部系统的唯一连接？让我们看看如何找出这一点以及如何*着手测试*。

##### 使单例资源的本质可定制

在前面的章节中，当我们向 `SoggyWaffle.WeatherChecker` 添加 `mode: :manual` 选项时，我们打破了我们的核心信念，即不应该仅仅为了让测试更容易而更改应用代码。好吧，我们将不得不再次打破这个信念。

测试单例资源最简单、最有效的方法之一是让使其成为单例资源的东西*可定制*。

由于我们在前面的章节中已经处理过一个单例资源（SoggyWaffle.WeatherChecker），我们将以此作为案例研究。在这个案例中，使 SoggyWaffle.WeatherChecker 成为单例资源的原因是，它是唯一被允许向用户发送短信的东西（以避免向同一用户发送多条消息）。在代码中，我们可以将这个想法转化为这个陈述：SoggyWaffle.WeatherChecker 是唯一被允许在任何给定时间使用 SoggyWaffle.Twilio.send_sms/2 的东西。

[第 2 章，集成和端到端测试，第 35 页](#) 的内容将在这里很好地应用。我们的天气检查器 GenServer 已经在编译时从应用环境中读取用于 Twilio 接口的模块。

正如我们在讨论集成测试时提到的，特别是在[存根整个接口，第 50 页](#)，一个有用且灵活的技术是，在组成测试套件的大多数测试中使用一个无操作的假对象，但在执行我们感兴趣的行为的特定测试中使用一个实际的模拟对象。

在这个案例中，我们可以在所有测试中使用一个不做任何事情的 Twilio 假对象，除了天气检查器 GenServer 的测试。假对象的代码简短而精炼：

```elixir
defmodule SoggyWaffle.NoOpTwilio do
  @behaviour SoggyWaffle.Twilio.Behaviour

  @impl true
  def send_sms(_phone_number, _text), do: :ok
end
```

然后，每当我们需要启动一个天气检查器进程而不让它与 Twilio 或模拟对象交互时，我们可以使用 Mox.stub_with/2：

```elixir
Mox.stub_with(SoggyWaffle.TwilioMock, SoggyWaffle.NoOpTwilio)
```

我们还需要在应用的监督树中启动天气检查器时使用 `mode: :manual`，以避免天气检查器在后台运行。

在测试我们的 GenServer 时，我们现在将能够切换到 SoggyWaffle.TwilioMock 模拟对象，并测试天气检查器是否对 Twilio 进行了正确的调用。

##### 单例问题的更“脏”解决方案

有时你可能会觉得你处于这样一种情况：你有一个单例资源，但你无法在测试环境中启动它。让我们想出一个疯狂的例子：你的应用需要每小时在第三十七分钟强制重启整个虚拟机，因为这是业务需求。你会用 cron 任务来做类似的事情，但我们说的是*疯狂的例子*，所以假设你实现了一个 GenServer，它每分钟检查一次当前分钟是否是该小时的第三十七分钟。如果是第三十七分钟，GenServer 就会重启虚拟机。你如何测试这样的东西？

一些人想出的解决方案是在测试环境中使用*不同的应用监督树*。例如，你的 `Application.start/2` 回调可能如下所示：

```elixir
# testing_otp/singleton_resources/different_sup_tree_for_testing/application.ex
@mix_env Mix.env()

def start(_type, _args) do
  Supervisor.start_link(children(@mix_env), strategy: :one_for_one)
end
```

如你所见，我们调用 `children(@mix_env)` 以根据 Mix 环境确定应用顶级监督器的子进程。这样，我们可以为测试环境设置与开发和生产环境不同的子进程集。你可能会问，为什么要在编译时读取 `Mix.env()` 并将其存储在 `@mix_env` 中？嗯，因为 Mix 模块（以及 `:mix` 应用）在 Elixir 发布中运行时不可用，^5 所以我们希望在编译代码时读取 Mix 环境。问得好！

现在回到我们的代码。`children/1` 函数可能如下所示：

```elixir
defp children(:test) do
  [
    MyApp.OtherChild
  ]
end

defp children(_env) do
  [
    MyApp.VMRestarter,
    MyApp.OtherChild
  ]
end
```

5. https://hexdocs.pm/mix/Mix.Tasks.Release.html

我们只在开发和生产环境中启动 MyApp.VMRestarter GenServer，而不在测试环境中启动。然而，如果我们在测试环境中不启动 GenServer，我们如何测试 GenServer 本身呢？嗯，在这种情况下，你不会测试。无法测试 GenServer 是我们强烈不建议这样做的主要原因。

根据我们的经验，没有哪种情况是精心放置的依赖模拟对象（假对象、模拟对象或存根）无法挽救的。然而，在像上面描述的情况下，你可能需要稍微偏离正轨，对“依赖模拟对象”的定义保持灵活。例如，在这个案例中，GenServer 可能需要调用类似 Erlang 函数 :init.reboot/0 的东西来重启虚拟机。⁶ 好吧，那么你可以围绕这个函数包装一个接口模块，并为其创建一个依赖模拟对象：

```elixir
# testing_otp/singleton_resources/different_sup_tree_for_testing/rebooter.ex
defmodule MyApp.RebooterBehaviour do
  @callback reboot() :: :ok
end

defmodule MyApp.Rebooter do
  @behaviour MyApp.RebooterBehaviour

  @impl true
  defdelegate reboot(), to: :init
end

Mox.defmock(RebooterFake, for: MyApp.Rebooter)
```

在这里，你会在测试中使用 RebooterFake 模块，在开发和生产环境中使用 MyApp.Rebooter，就像我们在前面章节中展示的那样。

我们理解这种做法可能感觉多么“不干净”。幸运的是，在我们的职业生涯中，我们没有遇到太多不得不诉诸于这种极端措施的情况。然而，在少数情况下，我们发现这种方法是“最不糟糕”的解决方案，而且我们比不同的监督树解决方案更喜欢它。“最不糟糕”远非最好，但它比“最糟糕”要好，对吧？

事实是，代码变得越交织、越复杂，它与世界复杂部分（如主机机器，或谈论周期性操作时的*时间本身*）的交互越多，就越难控制这些世界部分并使测试变得干净。好消息是，有一些变通方法可以解决这些问题。坏消息是，它们并不总是干净整洁的。

> 6. https://erlang.org/doc/man/init.html#reboot-0

既然我们已经介绍了如何测试 GenServer、周期性操作和单例资源，现在让我们继续探讨另一个对测试不太友好的 Elixir 和 Erlang 特性，*弹性*。

也就是说，让我们来谈谈当进程层面出现问题时，如何进行测试。

#### 测试弹性

让我们以一个大胆的声明开始本节：我们并不热衷于测试进程崩溃。我们将深入探讨其哲学。进程为什么会崩溃？大多数情况下，是因为*意外错误*。在某些情况下，对于已知可能发生的错误（*预期错误*），最好的做法可能是抛出异常或从进程退出。然而，我们发现这往往是例外而非常规，因为如果错误是预期的，你很可能希望优雅地处理它（想想 TCP 连接断开或用户输入错误）。在你故意抛出异常或退出的情况下，测试这种行为可能是有意义的。

尽管如此，OTP 架构最强大的特性之一是，如果一个进程遇到意外错误而崩溃，很可能会有一个监督者将其重新启动。这不是我们想要测试的行为；监督者已经通过自动化和现场测试技术经过了数十年的验证。同时，我们也不太想测试进程*能够崩溃*。但如果它们因为意外错误而崩溃，我们该如何测试呢？如果错误本身是意外的，我们如何测试它？如果你能测试一个意外错误，我们相信这个错误根据定义就不是意外的。这就是你的哲学所在。

所以，我们不想测试进程崩溃后是否会被重启，也不想测试进程是否能因为意外错误而崩溃。那么我们测试什么呢？嗯，关于进程崩溃，一个有趣的测试点是崩溃的*后果*：可以说是*崩溃恢复*。OTP 的大部分设计都旨在让进程崩溃时，大多数东西能自动清理，例如使用进程和端口之间的链接。例如，如果一个 GenServer 使用 `:gen_tcp` 启动一个 TCP 套接字，该套接字将与 GenServer 链接。如果 GenServer 崩溃，由于现有的链接，该套接字将被关闭。

然而，在某些情况下，你的进程启动或打开的资源在“父进程”死亡时不会自动停止或关闭。一个直接的例子可能是，一个 GenServer 进程在启动时创建并打开一个文件，并在其生命周期内使用它来转储一些内部状态。如果 GenServer 意外崩溃，你很可能希望这个文件被删除和清理。我们相信这是值得测试的，所以我们将在本节稍后探讨这一点。

当涉及到监督树时，我们认为*可能*值得测试的是你的监督树是否*布局正确*。然而，我们要坦率地说：这很难测试，也很混乱。我们将在本节末尾探讨一些解决方案和替代方案，但我们要把期望值设得相当低。

##### 测试崩溃后的清理

如果你想在进程崩溃后执行一些清理，以确保崩溃不会留下任何东西，你最好的选择通常是一个不同的、*非常直接*的进程，它监视第一个进程，并且其工作仅在第一个进程崩溃时执行必要的清理。让我们回到上一节末尾提到的例子：一个 GenServer 在其生命周期内将一些项转储到文件中，以避免在内存中保留这些状态：

```elixir
defmodule GenServerThatUsesFile do
  use GenServer

  def start_link(opts) do
    GenServer.start_link(__MODULE__, opts, name: __MODULE__)
  end

  def store(pid, term) do
    GenServer.cast(pid, {:store, term})
  end

  @impl true
  def init(opts) do
    path = Keyword.fetch!(opts, :path)

    File.touch!(path)

    pid = self()
    ref = make_ref()
    spawn_link(fn -> monitor_for_cleanup(pid, ref, path) end)
    # 等待清理进程准备就绪，这样如果这个进程在清理进程捕获退出之前崩溃，我们就不会留下一个僵尸进程。
    receive do
      {^ref, :ready} -> :ok
    end

    {:ok, path}
  end

  @impl true
  def handle_cast({:store, term}, path) do
    new_content = "\n" <> :erlang.term_to_binary(term)
    File.write!(path, new_content, [:binary, :append])
    {:noreply, path}
  end

  defp monitor_for_cleanup(pid, ref, path) do
    Process.flag(:trap_exit, true)
    send(pid, {ref, :ready})

    receive do
      {:EXIT, ^pid, _reason} ->
        File.rm_rf!(path)
    end
  end
end
```

这个 GenServer 没有做任何有用的事情，但你可以想象它如何可能有一个 API 来检索它添加到文件中的特定项。为了少写点代码，让我们在想象中保留这个可能的 API。

没有可靠的方法来确保如果这个 GenServer 崩溃，它会清理文件。所以，我们做的是编写一个小的“清理进程”。这个进程也可能崩溃，是的，但考虑到它的代码非常简单，它崩溃的可能性较小。我们直接从 GenServer 的 init/1 回调中生成这个进程。代码不是最直接的，但它只是处理可能的竞态条件并确保以下几点：

- 如果清理进程因为某些意外事故而死亡，那么 GenServer 进程也会死亡，并且
- 清理进程仅在 GenServer 进程死亡后才删除文件，然后平静地终止。

现在我们有了这个进程，测试它崩溃后的后果就很简单了。我们可以直接杀死 GenServer 进程，并确保文件不再存在：

```elixir
# testing_otp/cleanup_after_crashes/genserver_that_uses_file_test.exs
test "no file is left behind if the GenServer process crashes" do
  path =
    Path.join(
      System.tmp_dir!(),
      Integer.to_string(System.unique_integer([:positive]))
    )

  pid = start_supervised!({GenServerThatUsesFile, path: path})
  assert File.exists?(path)
  Process.exit(pid, :kill)
  wait_for_passing(_2_seconds = 2000, fn ->
    refute File.exists?(path)
  end)
end
```

该测试在系统临时目录中生成一个随机路径（使用 System.tmp_dir!/0），然后启动 GenServer 并断言文件存在，粗暴地杀死 GenServer（使用 Process.exit/2 和原因 :kill），最后断言文件不再存在。你会注意到使用了一个名为 wait_for_passing/2 的函数。这是我们在编写 Elixir 代码时经常发现自己编写的一个小函数。它的目的是避免复杂的消息传递，以便知道*何时*可以运行断言。

wait_for_passing/2 的工作是在给定的最大时间间隔内（本例中为两秒）重复运行一个断言，*允许它在该间隔内失败*。时间间隔过后，断言将最后一次运行，不再捕获任何异常，这样如果断言在给定时间间隔后失败，那么测试将失败。我们需要在这个测试中使用 wait_for_passing/2，因为如果我们*在杀死 GenServer 之后立即*断言文件不存在，我们将面临一个竞态条件，这可能导致在运行断言时文件尚未被删除。通过等待几秒钟并反复尝试断言，我们给了清理进程足够的时间来删除文件。如果两秒钟后文件仍然存在，那就意味着我们可能有问题。注意，如果我们觉得不舒服，我们可以将间隔增加到十秒、二十秒甚至更多：wait_for_passing/2 在断言通过后立即返回，因此我们的测试将保持快速，除非断言失败（这在我们正常的测试运行中不太可能发生，因为我们希望修复错误并使其再次通过！）。

让我们看看这个小辅助函数的代码：

```elixir
# testing_otp/cleanup_after_crashes/genserver_that_uses_file_test.exs
defp wait_for_passing(timeout, fun) when timeout > 0 do
  fun.()
rescue
  _ ->
    Process.sleep(100)
    wait_for_passing(timeout - 100, fun)
end

defp wait_for_passing(_timeout, fun), do: fun.()
```

实现方式很直接，使用了递归。它会递减给定的超时时间，直到其“耗尽”。在这个实现中，我们硬编码了 `Process.sleep(100)` 和 `timeout - 100`，这意味着断言在给定的时间间隔内每 100 毫秒运行一次，但我们可以更改这个值，或者将其作为 `wait_for_passing` 函数的参数，使其可定制。`wait_for_passing/2` 并不是最高效的函数，因为它会重复运行断言，并在运行之间“浪费”几百毫秒，但它是一个良好且有效的工具，在实际应用中我们最终在不少地方都用到了它。

本节最终更多地讨论了用于测试的代码，而非测试本身，但我们相信它达到了展示“测试崩溃后清理”意义的目的。在这个例子中，测试足够小而简单。如果情况变得更复杂，你将拥有我们在前面章节中学到的工具，例如依赖替身和消息传递，来帮助你构建测试。

现在，让我们转向 OTP 领域中轻松测试的最后一个敌人：监督者。

#### 测试监督树

监督者是 Erlang/Elixir 和 OTP 抽象集最强大的卖点之一。它们允许你以弹性的方式构建应用程序内部进程的生命周期，并使故障隔离变得轻而易举。然而，监督者是我们遇到过的最难测试的东西之一。原因在于，它们的主要工作是让你的应用程序能够从复杂且级联的故障中恢复，而这些故障在测试中很难有意触发。

想象一个复杂且“深层”的监督树（在树的根节点和叶进程之间有多个层级）。现在想象一下，树的一个角落里的子进程开始崩溃，并且仅靠自身重启无法恢复。OTP 运行得非常出色，它会将故障传播给该子进程的父监督者，父监督者开始崩溃并重启*其所有子进程*。如果这还不能解决问题，那么故障会继续向上传播，直到重启足够多的应用程序部分来解决问题（或者如果问题非常严重，整个应用都会崩溃）。那么，你如何测试这种行为？你甚至*想*对其进行广泛测试吗？

在测试中注入一个无法通过简单重启解决、但又不会导致整个应用程序崩溃的故障是很困难的。同时，我们知道监督者是有效的：也就是说，我们知道故障隔离和“向上冒泡”的重启行为是有效的。我们知道这一点，因为监督者已经经过了数十年的实战检验。正如已经讨论过的，这不是我们想要测试的内容，因为它属于“测试抽象”而非测试自身逻辑的反模式。

我们的建议是什么？在实践中，我们倾向于不对监督树进行自动化测试。我们测试应用程序的各个组件，有时这些组件是由一组组织在主应用程序监督树“子树”中的进程构成的。为了忠于黑盒测试模型，我们通常将组件作为一个整体进行测试，无论它是否由监督树内的多个进程组成。如果组件经过了单元测试和集成测试，那么我们很乐意依赖 OTP 来确保监督者以正确的方式运行。

然而，我们并非完全盲目行事。大多数时候，我们会时不时地花些时间手动启动应用程序，并进行一些手动测试。我们在运行的应用程序中杀死进程，并确保监督树能够隔离故障并按预期恢复。让我们再详细谈谈这种方法。

##### 探索性手动测试

事实证明，我们发现在实践中有一种测试监督树的方法，它能在增强你对应用程序弹性的信心与编写复杂、繁琐且脆弱的测试套件之间取得良好的平衡。我们指的是*探索性手动测试*。我们使用这个术语纯粹是为了听起来高级，因为我们真正的意思是：启动 observer，右键点击应用程序中的随机进程，毫不留情地杀死它们，然后看看会发生什么。

尽管听起来很粗糙，但这种方法相当高效和实用。我们做的是启动应用程序，并模拟其在正常条件下运行的情况。例如，如果我们构建的是一个带有 HTTP 接口的应用程序，我们可以生成持续的 Web 请求流。然后，我们杀死监督树中的随机进程并观察结果。当然，一个进程被杀死后的预期结果取决于该进程本身：如果我们杀死顶层监督者，我们肯定会看到应用程序停止响应 HTTP 请求。但是，如果我们杀死一个处理单个 Web 请求的进程呢？我们应该看到一个请求被丢弃，但没有其他影响。这不难观察。如果我们杀死整个数据库连接池呢？我们可能会开始看到大量请求返回 4xx 或 5xx HTTP 状态码。在大多数情况下，你应该知道监督树的某部分崩溃时会发生什么，因为正是这种知识应该驱动你最初如何设计监督树的结构。例如，如果你希望数据库连接在隔离状态下失败，而应用程序继续提供 HTTP 服务，那么你需要将数据库连接的监督树与 HTTP 请求处理程序的监督树隔离开来，并可能让它们在父监督树中成为兄弟节点。

让我们谈谈这种测试技术的缺点。主要缺点是这种测试不是自动化的。你需要一个人手动执行所有步骤：启动应用程序，为其生成一些工作负载，运行 observer，杀死进程，并观察行为。正如你所想象的，我们推崇自动化测试，所以我们并不太喜欢这种方法。然而，根据我们的经验，许多应用程序的监督树相对于其余代码来说，更改频率往往较低。因此，在应用程序的生命周期中，可能只需要进行几次这种手动测试。将运行此类手动测试所需的时间与构建故障行为自动化测试所需的时间进行比较，只运行几次手动测试可能在实践中更有意义。

我们从经验中得到的另一个观察是，许多 Elixir 和 Erlang 应用程序具有相对“扁平”的监督树，只有少数几个子节点。探索性手动测试技术在较小且简单的监督树上效果显著更好，因为，嗯，首先需要手动测试的故障情况就更少。测试扁平的监督树往往比测试嵌套树更容易。

##### 监督树的基于属性的测试

基于属性的测试是一种我们将在第 7 章“基于属性的测试”（第 187 页）中更广泛讨论的技术。简而言之，它围绕为你的代码生成随机输入数据，并确保你的代码无论（有效的）输入数据如何，都保持一组给定的属性。这听起来可能很陌生，但你将在该章节中有时间深入理解这些概念。不过，我们只是想稍微超前一点，提一下 Fred Hebert 开发的一个名为 `sups` 的库。⁷ 这个库是实验性的，但可以与几个不同的 Erlang 基于属性的测试框架一起使用，以编程方式运行你的应用程序，在监督树中注入随机故障，并监控你定义的应用程序的一些属性。

该库的 README 以最佳方式解释了这一点：

> 7. https://github.com/ferd/sups

在监督结构编码了程序预期故障语义的场景中，可以使用此库进行故障注入和故障模拟，以验证程序中发生的故障是否确实遵循监督树所暴露的模型。

我们自己从未在实际项目中使用过这个库，因为我们从未觉得有必要对我们的监督树进行复杂的自动化测试（原因如前几节所述）。然而，我们认识Fred并信任他的工作，因此我们在此引用这个库，以供那些想要或需要为其监督树建立一套万无一失的测试套件的读者参考。我们要强调的是，这个库是实验性的，因此使用风险自负。

我们认为，围绕测试监督者的工具缺乏更广泛使用或更突出的迹象，表明Erlang和Elixir社区对监督树的健壮自动化测试也并不那么热衷。也许有一天社区会找到一种简单有效的方法来测试监督树。但据我们所知，那一天尚未到来。

## 总结

这一章写起来很困难。OTP无疑是吸引开发者转向Erlang和Elixir的特性之一。然而，尽管OTP中的抽象通常简单而有效，但在测试领域，测试异步和“后台”代码仍然是最难的事情之一。

与本书其他章节相比，这一章的“说教”意味较轻，这直接源于测试使用OTP的代码通常涉及的复杂性。我们的目标是为您提供选项和思路，以解决测试OTP抽象和一般异步代码时的常见问题。例如，我们看到了如何隔离GenServer的功能核心，这通常是简化测试的好方法，但并非总是可行。我们讨论了测试异步代码、周期性操作和单例资源的技术。最后，我们讨论了围绕测试故障恢复、弹性和监督树的理念和想法。我们希望您能够运用其中的一些概念，并将其应用到您自己的测试套件中。

接下来，我们将探讨测试Elixir生态系统中最广泛使用的库和框架：Ecto和Phoenix。

# 第4章

## 测试Ecto模式

随着Elixir的成熟，社区正在将某些库确定为特定用例的*首选*库。由于José Valim的参与以及它被包含在事实上的Elixir Web框架Phoenix中，Ecto发现自己被定位为Elixir的*关系型数据库*库。由于Ecto由几个独立的部分组成，Ecto.Schema找到了第二个用途，即作为一个独立于数据库相关需求的类型转换和验证库。这给我们留下了Ecto的两个最常见的用例：验证和数据库交互。这两种用途都有各自的测试集，我们将在本章中涵盖两者。

“不要测试你的框架”这句常见的说法常常导致人们对其数据库代码测试不足。在我们开始测试Ecto代码之前，让我们审视一下这句话，并确定它带来的实际影响。Ecto是Elixir社区中使用最广泛的库之一，其背后有一个强大的团队，他们正在发布非常扎实的工作。这个库“就是能用”。如果有bug，它们会很快被发现。当我们编写测试时，我们*不应该*测试库的实际功能，但我们*应该*测试我们的代码是否正确使用了该库的功能。

这可能会令人困惑，但我们可以为您提供一个启发式方法，帮助您判断是否应该测试代码：它是否在您的代码库中？如果是，那么通常您应该测试它。如果不是，那么通常您不应该测试。这意味着您*不应该*测试Ecto中的函数是否正确工作，但您*应该*测试该函数是否从您的代码库正确调用了库代码。如果您考虑使用Ecto的代码，您的测试实际上应该专注于该代码呈现的接口。这意味着，理论上，您的测试不应该知道或关心您是否正在使用该库。它们应该只专注于输入、返回值和副作用（在这种情况下，是数据库中数据的更改）。

在我们测试Ecto的旅程中，我们将首先将其作为验证库和数据库模式进行测试。然后，我们将继续测试您的数据库交互。最后，我们将探讨可以显著加快编写测试速度的工具、工厂和测试用例。作为额外内容，我们还将介绍一些可用于其他测试的测试技巧和窍门。

> **Ecto的第二个用例**

从Ecto 3.0开始，Ecto团队已经承认了Ecto作为验证库的次要用途。他们实际上将库分成了两部分，允许在不需要数据库特定代码的情况下使用模式，而无需将这些代码引入您的应用程序。这种关注点分离是使用独立、可组合的部分构建灵活库的一个很好的例子。

## 通过Changeset测试您的模式

如前所述，Ecto不仅可用于数据库交互，最常见的用例是作为数据验证器。无论您如何使用它，模式文件中都有一个共同的核心代码，因此也有共同的测试。我们将首先测试这个共同的代码，然后进行一些重构，使我们的测试更易于维护。之后，我们将扩展并两次重构我们的代码和测试，每种用例一次。我们会在发生时指出这一点。这意味着我们将在非常相似的代码中工作，但通过切换文件名来保持概念分离。

我们基于Ecto的代码和测试将反映这样一个信念：模式文件应包含最少的逻辑，通常只是模式定义和专注于将数据转换为或从该模式定义转换的函数。如果您喜欢在模块中放入更多逻辑，那么您需要自己负责测试它。

Ecto提供了两个模块：Ecto.Schema和Ecto.Changeset，我们将使用它们来定义我们的基本模式和核心验证行为。Ecto.Schema允许我们使用领域特定语言（DSL）定义（Ecto）结构体及其类型。Ecto.Changeset是提供类型转换和验证逻辑等功能的代码。当您使用Ecto.Schema定义模式时，您是在定义一个数据容器，但代码测试专注于行为。在我们的第一遍中，我们将测试使用Ecto.Changeset函数的代码，以允许我们的测试探索和验证模式的定义以及单个函数的行为。

让我们从一个基本的模式开始，然后看看如何测试它。我们将为用户创建一个通用的Ecto模式，并在学习过程中逐步构建它。创建一个名为testing_ecto的新Mix项目，包含一个监督树（$ mix new --sup testing_ecto）。接下来，将{:ecto, "~> 3.0"}添加到mix.exs文件的deps部分。运行mix deps.get以确保您已为项目拉取了Ecto的本地副本。现在，让我们创建一个名为lib/schemas/user_basic_schema.ex的文件，并添加以下代码：

```
testing_ecto/lib/schemas/user_basic_schema.ex
defmodule TestingEcto.Schemas.UserBasicSchema do
  use Ecto.Schema
  import Ecto.Changeset

  @optional_fields [:favorite_number]

  @primary_key false
  embedded_schema do
    field(:date_of_birth, :date)
    field(:email, :string)
    field(:favorite_number, :float)
    field(:first_name, :string)
    field(:last_name, :string)
    field(:phone_number, :string)
  end

  defp all_fields do
    __MODULE__.__schema__(:fields)
  end

  def changeset(params) do
    %__MODULE__{}
    |> cast(params, all_fields())
    |> validate_required(all_fields() -- @optional_fields)
  end
end
```

如果您以前使用过Ecto，您可能会注意到我们做了一些有点特别的事情：我们使用了embedded_schema而不是schema。这意味着这个模式不能用于与数据库交互，因为它没有与表关联。别担心，我们稍后会介绍如何将其与数据库关联，但请记住，现在我们专注于模式的核心部分。

我们还有一个使用Ecto.Schema反射函数的私有函数。¹ 这个函数的优点是它总是返回最新的字段列表（作为原子），即使添加了新字段也是如此。由于目前我们在changeset中转换所有字段，这可能会有所帮助。

1. https://hexdocs.pm/ecto/Ecto.Schema.html#module-reflection

### 这不是我写 Schema 的方式！

这个 Schema 已经做出了一些选择，可能并不符合每个人的风格。有些人不喜欢在 Schema 中使用 changeset 函数。另一些人则在文件中放入更多逻辑。还有一些人以不同的方式跟踪必需的参数。当用于数据库交互时，通常建议为不同的操作（如插入和更新）使用不同的 changeset 函数。与 Elixir、Mix 和 Phoenix 一样，Ecto 的设计允许在使用方式上具有灵活性。我们将要展示的测试概念，无论你如何组织代码都能适用；你可能只需要稍微调整一下测试的组织方式来反映你的代码结构。不过，我们建议你按照书中的示例进行，因为这将帮助你专注于内容，而不必在阅读时进行自定义修改。

让我们检查一下我们已有的代码，并讨论哪些方面需要测试。我们的基本 Schema 定义了五个字段：`date_of_birth`、`favorite_number`、`first_name`、`last_name` 和 `phone_number`，其中 `favorite_number` 是唯一的可选字段。除了 Schema 的定义之外，我们还有一个函数 `changeset/1`，其中包含两行代码逻辑。我们的测试需要覆盖基本的 Schema 字段（及其类型）以及 `changeset/1` 中的两行逻辑：类型转换和验证必需字段的存在。我们可以通过 `changeset/1` 的接口来测试所有这些内容。

让我们开始编写一个成功测试。在你的项目中创建一个测试文件 `test/schemas/user_basic_schema_1_test.exs`。请注意，我们在文件名中附加了一个 1，因为为了向你提供包含代码的重构版本，我们必须对测试文件进行版本控制。这打破了测试文件名与被测代码名称匹配（但带有后缀 `_test.exs`）的惯例。

如果你计划在原地进行即将到来的重构，而不是在新文件中进行，你可以跳过这个测试文件。

```elixir
testing_ecto/test/schemas/user_basic_schema_1_test.exs
defmodule TestingEcto.Schemas.UserBasicSchema1Test do
  use ExUnit.Case
  alias Ecto.Changeset
  alias TestingEcto.Schemas.UserBasicSchema

  @schema_fields [
    :date_of_birth,
    :email,
    :favorite_number,
    :first_name,
    :last_name,
    :phone_number
  ]

  describe "changeset/1" do
    test "success: returns a valid changeset when given valid arguments" do
      params = %{
        "date_of_birth" => "1948-02-28",
        "email" => "example@example.com",
        "favorite_number" => 3.14,
        "first_name" => "Bob",
        "last_name" => "Matthews",
        "phone_number" => "555-555-5555"
      }

      changeset = UserBasicSchema.changeset(params)
      assert %Changeset{valid?: true, changes: changes} = changeset

      mutated = [:date_of_birth]

      for field <- @schema_fields, field not in mutated do
        actual = Map.get(changes, field)
        expected = params[Atom.to_string(field)]
        assert actual == expected,
               "Values did not match for field: #{field}\nexpected: #{inspect(expected)}\nactual: #{inspect(actual)}"
      end

      expected_dob = Date.from_iso8601!(params["date_of_birth"])
      assert changes.date_of_birth == expected_dob
    end
  end
end
```

我们有一个测试文件，其中包含一个列出 Schema 字段的模块属性和一个正常路径测试。我们选择在测试中使用一个本地字段列表，而不是以某种方式引用 Schema，因为它为我们提供了基本的回归保护。如果有人不小心删除了 Schema 中定义字段的一行，我们的一些测试会捕获到它。我们将在后面的测试中看到这一点，但现在我们可以先记住这一点。

我们的测试是一个正常路径测试。我们有一些硬编码的、已知正确的参数。值得注意的是，我们的参数使用字符串键，因为这很常见，Ecto 的类型转换和验证通常发生在外部输入（如反序列化的 JSON）上。我们在第 26 行执行测试，将这些参数传递给 `changeset/1`，并断言我们得到了一个有效的 changeset。我们本可以让那一行将响应绑定到一个变量，然后在后续行进行断言，但如果失败，产生的错误已经足够清晰——特别是如果你有彩色测试输出——我们不需要这样做。

以下测试失败输出向我们展示了两个 changeset 在 `:valid?` 的值上有所不同。如果你的 shell 有彩色输出，它会被高亮显示。

```
1) test changeset/1 success: returns a valid changeset when given valid arguments (TestingEcto.Schemas.UserBasicSchema1Test)
test/schemas/user_basic_schema_1_test.exs:16
match (=) failed
code:  assert %Changeset{valid?: true, changes: changes} = changeset
left:  %Ecto.Changeset{changes: changes, valid?: true}
right: %Ecto.Changeset{
         changes: %{date_of_birth: ~D[1948-02-28], first_name: "Bob",
                   last_name: "Matthews", phone_number: "555-555-5555"},
         valid?: false,
<<rest of test output>>
```

假设响应是一个有效的 changeset，我们希望确保预期的新值存在于返回的 changeset 的 `changes` 字段中。我们利用列表推导式，使用模块属性 `@schema_fields` 来提供要检查的字段。不过，我们必须排除出生日期，因为当数据被转换为 Ecto 的 `:date` 类型时，数据本身会发生变化。因此，我们需要一个额外的断言来验证正确的日期是否存在于 changes 中。

我们的测试是一个正常路径测试，但它告诉我们的不仅仅是当给定正确数据时事情能正常工作。正如我们之前提到的，由于测试只能关注行为（返回值和副作用），我们无法直接测试 Schema 的描述。但是这个测试以及后续的测试，只有在 Schema 定义正确时才会通过。虽然没有单个测试能提供这种保证，但所有针对 `changeset/1` 的测试将共同提供这种覆盖。我们将在进行重构时探讨另一种方法。

从理论上讲，我们的正常路径测试只有在值被正确转换时才会通过，因此这是对 `changeset/1` 函数中 `cast/3` 调用的成功测试。让我们通过为同一行添加一个错误测试来锁定我们的覆盖范围。我们将传递无法正确转换的值，然后查找 changeset 上的错误。在同一个 `describe` 块中，在你最后一个测试下面添加这个测试：

```elixir
test "error: returns an error changeset when given un-castable values" do
  not_a_string = DateTime.utc_now()

  params = %{
    "date_of_birth" => "not a date",
    "email" => not_a_string,
    "favorite_number" => "not a number",
    "first_name" => not_a_string,
    "last_name" => not_a_string,
    "phone_number" => not_a_string
  }

  changeset = UserBasicSchema.changeset(params)

  assert %Changeset{valid?: false, errors: errors} = changeset

  for field <- @schema_fields do
    assert errors[field], "expected an error for #{field}"
    {_, meta} = errors[field]

    assert meta[:validation] == :cast,
           "The validation type, #{meta[:validation]}, is incorrect."
  end
end
```

设置与成功测试类似，但你会看到我们找到了不同的数据类型，我们知道 Ecto 无法将它们转换为 Schema 中定义的类型。我们执行的行是相同的，接下来的模式匹配和断言只是期望 `valid?` 为 false。但随后我们遇到了一个不同的列表推导式。使用我们的预期字段列表 `@schema_fields`，我们对每个字段进行两部分断言。第一部分在第 18 行，是确保该字段有一个错误。第二部分（第 22 行）是确保它是一个转换错误。当你编写这样的断言时，确保你的自定义错误消息不同是有帮助的。即使测试输出告诉你错误发生的行，拥有相同的消息也会让你太容易意外地在错误的断言上调试失败。最终，我们只关心是否存在转换错误，但由于每个字段的错误略有不同，如下面的代码示例所示，我们必须绕几个弯。以下代码片段显示了我们 changeset 中的错误：

```elixir
[
  favorite_number: {"is invalid", [type: :float, validation: :cast]},
  date_of_birth: {"is invalid", [type: :date, validation: :cast]},
  last_name: {"is invalid", [type: :string, validation: :cast]},
  phone_number: {"is invalid", [type: :string, validation: :cast]}
]
```

每个错误都有不同的类型，这导致了需要多步断言。另一种方法是提前处理错误，并将列表重新映射为仅包含字段名和验证类型。Phoenix 提供了一个名为 `errors_on` 的函数，它将错误重新映射为仅包含字段名称和错误信息（字符串）。这是一个小函数，可以直接复制到你的非 Phoenix 代码库中，但我们并不喜欢在不必要时对字符串进行匹配。本章稍后我们将介绍一种替代方案。现在，我们先保留这个两步断言。

在成功测试和错误测试之间，我们已经涵盖了 `cast/3` 是否存在于 changeset 函数中，以及我们能否对字段定义中的数据类型进行断言。接下来，让我们测试必填字段。在编写下一个测试时，重要的是要知道 Ecto 将 `nil`、空字符串（`""`）和缺失的键视为违反 `validate_required/2`。让我们在同一个 `describe` 块中再添加一个测试，一个错误案例。

```
test "error: returns error changeset when required fields are missing" do
  params = %{}

  assert %Changeset{valid?: false, errors: errors} =
           UserBasicSchema.changeset(params)

  optional_params = [:favorite_number]
  expected_fields = @schema_fields -- optional_params

  for field <- expected_fields do
    assert errors[field], "Field #{inspect(field)} is missing from errors."
    {_, meta} = errors[field]

    assert meta[:validation] == :required,
           "The validation type, #{meta[:validation]}, is incorrect."
  end

  for field <- optional_params do
    refute errors[field],
           "The optional field #{field} is required when it shouldn't be."
  end
end
```

这个测试的格式现在应该很熟悉了。以下解释了前面代码中一些显著的变化：

- 我们传递一个空的参数映射来强制违反必填验证。
- 我们从列表推导中移除了可选参数字段（在本例中，只有 `:favorite_number`）。
- 我们期望的错误类型是 `:required`，而不是 `:cast`。

底部还有一个额外的断言，以确保 `:favorite_number` 没有错误。我们本可以添加断言来保证可选参数上没有错误，但由于我们传递的是空参数映射，对于未传递的参数，不应该出现错误。

在测试 Ecto 错误的存在时，尝试确定如何确保你的测试以最少的关于其检查数据的假设来覆盖其需要的内容。这个测试专注于必填错误的存在。我们没有假设我们知道错误列表的大小，这是一个你会经常遇到的做法。虽然表面上看这样的断言可能有所帮助，但它可能导致脆弱的测试。从我们的成功测试中我们知道，如果我们传入良好的数据，一切都会正常。这个测试确认了我们为缺失的必填数据得到了正确的错误。如果我们对 changeset 上的错误应该是什么样子做出任何其他假设，我们就有可能因为测试中不关注的错误的存在而导致测试失败。如果在 `changeset/1` 函数中编写了更多逻辑，在 `:favorite_number` 上插入了不同的错误，就可能发生这种情况。错误会存在，但它不是这个测试的关注点。所有单元测试（不仅仅是 Ecto 相关的测试）的一个好做法是确保失败是由被测试代码中的问题引起的，而不是由测试代码引起的。

我们现在编写了测试来覆盖 schema 定义和一个简单的 changeset 函数。我们的测试检查了返回值的各个方面，我们可以确信我们的代码按预期工作。如果你对 schema 进行更改，我们编写的测试将需要更新（如果添加了新字段）或补充新的测试（如果添加了新的验证）。本章稍后，我们将分支我们刚刚编写的代码和测试，为输入验证或数据库交互专门化我们的 schema。但在那之前，我们将再次审视我们刚刚编写的测试，以识别我们可以做出的模式和更改，从而专门化我们使用 `Ecto.Schema` 的代码的测试。

### 重构以提高测试可维护性

大多数使用 Ecto 的应用程序都有多个 schema，随着时间的推移，每个 schema 都会增长出更多的字段或 changeset 函数中更多的逻辑。我们将重构现有的测试文件，使我们的代码更易于维护，但这意味着我们将涉足一些让某些人感到不舒服的领域：我们将重构我们的测试，使其能够自我更新。我们将把安全性融入我们的测试方式中，以避免许多典型的陷阱，这些陷阱会让大多数编写自我更新测试的人感到挫败。

我们想明确表示，我们并不提倡在整个应用程序中完全采用这种测试风格。我们正在处理代码中一个相当可预测且范围有限的部分。我们的 schema 只包含定义和 changeset 函数。

我们将创建一个新的测试文件 `testing_ecto/test/schemas/user_basic_schema_2_test.exs`，但它将测试与我们之前测试文件相同的 schema 代码。我们之前提到过，我们在测试文件名中添加了数字，这将打破测试和应用程序文件名匹配的惯例。尽管我们称之为重构，但最好也创建第二个文件，因为这样做将更容易跟随本书。

### 在 Schema 测试中添加安全性

打开你的新测试文件并添加以下代码。你会看到我们正在测试与之前文件相同的模块 `TestingEcto.Schemas.UserBasicSchema`：

```
testing_ecto/test/schemas/user_basic_schema_2_test.exs
defmodule TestingEcto.Schemas.UserBasicSchema2Test do
  use ExUnit.Case
  alias Ecto.Changeset
  alias TestingEcto.Schemas.UserBasicSchema

  @expected_fields_with_types [
    {:date_of_birth, :date},
    {:email, :string},
    {:favorite_number, :float},
    {:first_name, :string},
    {:last_name, :string},
    {:phone_number, :string}
  ]

  describe "fields and types" do
    @tag :schema_definition
    test "it has the correct fields and types" do
      actual_fields_with_types =
        for field <- UserBasicSchema.__schema__(:fields) do
          type = UserBasicSchema.__schema__(:type, field)
          {field, type}
        end

      assert MapSet.new(actual_fields_with_types) ==
             MapSet.new(@expected_fields_with_types)
    end
  end
end
```

除了模块名称之外，第一个真正的变化是，我们不再使用模块属性 `@schema_fields`，而是使用了一个名为 `@expected_fields_with_types` 的属性。这个属性包含一个关键字列表，其中包含字段名称和我们 schema 的预期字段类型。我们之前的测试确实让我们确信 schema 为字段定义了正确的类型，但在测试文件中重复这些信息是我们承诺在这次重构中为你提供的安全性的主要组成部分。我们将在向文件添加更多内容后回来解释为什么它很重要。

第 14 行的 `describe` 块不遵循函数名的惯例，因为我们不是在测试公共函数。相反，我们的练习代码有点不寻常。我们不是调用一个函数，而是构建一个类似于 `@expected_fields_with_types` 模块属性中的字段名称和类型的关键字列表。为此，我们利用了 `Ecto.Schema` 的两个反射函数调用。如果你还记得，我们第一次看到反射是在 schema 文件本身中。我们已经熟悉 `__schema__/1`（第 18 行）。`__schema__/2`（第 19 行）返回一个表示字段类型的原子。我们的生成器只是调用 `UserBasicSchema.__schema__(:fields)`。每次迭代然后调用 `UserBasicSchema.__schema__(:type, field)`，它返回一个表示类型的原子，这将与 schema 文件本身中设置的完全相同。我们的列表推导返回一个来自 schema 定义本身的字段名称和类型的关键字列表，但它的格式与存储在 `@expected_fields_with_types` 中的数据相同。

然后这个测试检查测试对字段名称和类型的期望（`@expected_fields_with_types`）是否与文件中实际定义的匹配。同样，我们在第一次处理文件时没有这样做，因为我们不需要。我们的测试在没有我们如此明确的情况下提供了覆盖。需要注意的是，由于我们在断言中使用 `==` 进行比较，两个列表必须以相同的顺序排列才能使断言通过。为了解决这个问题，我们对两个列表都调用 `MapSet.new/1`。集合是无序的，比较两个集合只考虑元素，这使其非常适合这个用例。

这个测试的最后一个新特性是在第 15 行添加了一个测试标签 `:schema_definition`。此时，我们的测试还没有发展到足以使其有用。本章稍后，我们将利用这个标签仅运行这个测试。

我们说过这个测试为我们即将进行的其余重构工作增加了安全性。让我们玩一下这个。注释掉 schema 中的一个字段；假设是 `field(:first_name, :string)`。现在运行你的测试并检查输出。它应该看起来像下面这样。

```
1) test fields and types it has the correct fields and types
   (TestingEcto.Schemas.UserBasicSchema2Test)
   test/schemas/user_basic_schema_2_test.exs:16
   Assertion with == failed
   code:  assert MapSet.new(actual_fields_with_types) ==
          MapSet.new(@expected_fields_with_types)
   left:  #MapSet<[{:date_of_birth, :date}, {:favorite_number, :float},
          {:last_name, :string}, {:phone_number, :string}]>
```

### 创建自更新测试

在编写第一个测试之前，我们将在测试文件底部、所有 `describe` 块之后编写一个辅助函数。这个新函数将命名为 `valid_params/1`。请使用以下代码定义它：

```elixir
defp valid_params(fields_with_types) do
  valid_value_by_type = %{
    date: fn -> to_string(Faker.Date.date_of_birth()) end,
    float: fn -> :rand.uniform() * 10 end,
    string: fn -> Faker.Lorem.word() end
  }

  for {field, type} <- fields_with_types, into: %{} do
    {Atom.to_string(field), valid_value_by_type[type].()}
  end
end
```

我们稍后会介绍 Faker 库，但先来讨论一下这个函数的功能。该函数的返回值是一个映射，其功能与我们之前版本的成功测试中使用的 `params` 完全相同。它只是一个以字符串为键的有效参数映射，但它是根据传入的字段和类型列表动态构建的。我们将在后续完善这个概念。目前，我们有了一种可重复获取有效参数列表的方法。提供的值是随机的，因为值本身不应影响测试结果。我们使用匿名函数，以便为新字段获取不同的值。这并非严格必要，但能让我们的数据更真实一些。我们使用了一个新库 Faker 来提供部分数据。Faker 的唯一目的是提供格式逼真的数据。在我们的例子中，我们使用 `Lorem` 模块生成随机单词。为了确保代码能编译和运行，你需要将 Faker 添加到项目依赖中。在 `mix.exs` 文件的 `deps` 部分，你需要添加这一行：`{:faker, "~> 0.13.0", only: [:test, :dev]}`。我们将其限制在测试和开发环境，因为我们不打算在生产代码中使用 Faker。将其保留在 `:dev` 环境中，是因为这样可以方便地在 shell 会话（`iex -S mix`）中探索其功能。

现在我们有了辅助函数，就可以编写测试了。在你的测试文件中添加这个新的 `describe` 块和测试。你会注意到它几乎与之前相同，只是我们的列表推导式使用了 `@fields_and_types` 作为生成器（但去掉了类型），并且有效参数来自辅助函数，而不是硬编码。

```elixir
describe "changeset/1" do
  test "success: returns a valid changeset when given valid arguments" do
    valid_params = valid_params(@expected_fields_with_types)

    changeset = UserBasicSchema.changeset(valid_params)
    assert %Changeset{valid?: true, changes: changes} = changeset

    mutated = [:date_of_birth]

    for {field, _} <- @expected_fields_with_types, field not in mutated do
      actual = Map.get(changes, field)
      expected = valid_params[Atom.to_string(field)]
      assert actual == expected,
             "Values did not match for field: #{field}\nexpected: #{inspect(expected)}\nactual: #{inspect(actual)}"
    end

    expected_dob = Date.from_iso8601!(valid_params["date_of_birth"])
    assert changes.date_of_birth == expected_dob
  end
end
```

现在你已经添加了测试，请运行测试文件以确保其通过。一旦测试通过，让我们来探索这次重构的好处。将第一个测试（断言字段和类型）视为一个对照组。你对文件所做的任何更改都需要有意地更新该对照组。那么，假设我们的代码正在升级，我们将向模式中添加一个新字段。在模式定义中添加一个新的中间名字段（`field(:middle_name, :string)`）。现在再次运行测试，使用 `mix test test/schemas/user_basic_schema_2_test.exs`。你会看到不止一个测试失败。

虽然在一个相当新且小的测试文件中，很容易找出需要关注的测试失败，但随着模式的增长，在类似场景中可能会有更多的测试失败。还记得我们添加到测试中的那个标签吗？既然我们知道更改了模式上的字段，那么现在是隔离专注于模式定义的测试的好时机。重新运行测试，但这次我们同时传递标签：`mix test --only schema_definition test/schemas/user_basic_schema_2_test.exs`。你应该会看到一个类似以下的失败：

```
1) test fields and types it has the correct fields and types
   (TestingEcto.Schemas.UserBasicSchema2Test)
   test/schemas/user_basic_schema_2_test.exs:16
   Assertion with == failed
   code:  assert Enum.sort(actual_fields_with_types) ==
          Enum.sort(@expected_fields_with_types)
   left:  [{:date_of_birth, :date}, {:favorite_number, :float},
          {:first_name, :string}, {:last_name, :string},
          {:middle_name, :string}, {:phone_number, :string}]
   right: [date_of_birth: :date, favorite_number: :float,
          first_name: :string, last_name: :string, phone_number: :string]
   stacktrace:
          test/schemas/user_basic_schema_2_test.exs:23: (test)
```

我们之前在注释掉一个字段时见过类似的失败输出，但现在测试告诉我们，模式上的字段比测试预期的要多，而不是缺少字段。我们所要做的就是更新测试对定义的预期，以包含新字段：

```elixir
@expected_fields_with_types [
  {:date_of_birth, :date},
  {:favorite_number, :float},
  {:first_name, :string},
  {:last_name, :string},
  {:middle_name, :string},
  {:phone_number, :string}
]
```

添加了中间名字段后，重新运行整个测试文件。所有测试都应该通过。这给我们带来了什么？我们有意添加了一个新字段，而我们的测试立即通知我们它们已过时。根据它们的反馈，我们能够更新测试文件中的一个位置，现在字段和类型的测试通过了，让我们知道我们的测试和模式具有相同的定义。考虑到我们在文件的第一个版本中没有这个测试，这感觉并不像一个真正的胜利。其价值在于第二个测试（使用有效参数检查成功）会自动更新。通过更新 `@fields_and_types`，新字段被自动包含在测试覆盖范围中。

需要注意的是，如果像 `:date_of_birth` 一样，数据在变更集中的 `cast` 函数中被修改，你需要将其添加到修改值的列表中，并在变更集的 `changes` 中为该值添加显式断言。虽然在这种情况下并非完全自更新，但你仍然拥有测试确保你更新它们的优势，从而减少了维护工作量。

在编写更多代码之前，请将你的模式恢复到之前的状态，从模式定义和测试文件的 `@fields_and_types` 中移除中间名字段。

首先，我们将更新针对 `cast` 错误的测试。为此，我们将添加另一个辅助函数，类似于 `valid_params/1`，但这次命名为 `invalid_params/1`。它的工作方式类似，但会返回无法为字段类型进行转换的值。打开你的测试文件，在其他辅助函数下方添加此函数：

```elixir
defp invalid_params(fields_with_types) do
  invalid_value_by_type = %{
    date: fn -> Faker.Lorem.word() end,
    float: fn -> Faker.Lorem.word() end,
    string: fn -> DateTime.utc_now() end
  }

  for {field, type} <- fields_with_types, into: %{} do
    {Atom.to_string(field), invalid_value_by_type[type].()}
  end
end
```

该函数的构造显然旨在像 `valid_params/1` 一样工作，但返回无法转换为匹配类型的值。添加此函数后，我们现在可以编写针对 `cast` 错误的更新版本测试。你可以编写以下测试，或者从旧文件中复制测试并进行更新：

```elixir
test "error: returns an error changeset when given un-castable values" do
  invalid_params = invalid_params(@expected_fields_with_types)

  assert %Changeset{valid?: false, errors: errors} =
           UserBasicSchema.changeset(invalid_params)
end
```

对于 `@expected_fields_with_types` 中的每个 `{field, _}`，执行：
  断言 `errors[field]` 存在，信息为 "The field :#{field} is missing from errors."。
  获取 `{_, meta} = errors[field]`。

  断言 `meta[:validation] == :cast`，
  信息为 "The validation type, #{meta[:validation]}, is incorrect."。
结束

就像我们之前的测试一样，这个测试与之前的版本几乎完全相同，但现在它在第2行包含了一个调用辅助函数以获取错误数据的步骤。由于这个测试对模式的所有字段都进行了断言，就像我们已经编写的成功测试一样，我们的工作就完成了。欢迎你重复向模式添加新字段的过程，看看它是否会产生与之前相同的结果。如果你这样做，你会看到“字段和类型”测试以及成功测试都会失败。我们刚刚编写的测试不会失败，因为它还没有使用新字段，但一旦你更新了测试的 `@fields_and_types` 定义，所有测试都应该通过，并且会测试新字段。

我们最后一次重构将是针对必填字段的错误测试。让我们再次查看这个测试的先前版本代码：

```
test "error: returns error changeset when required fields are missing" do
  params = %{}

  assert %Changeset{valid?: false, errors: errors} =
         UserBasicSchema.changeset(params)

  optional_params = [:favorite_number]
  expected_fields = @schema_fields -- optional_params

  for field <- expected_fields do
    assert errors[field], "Field #{inspect(field)} is missing from errors."
    {_, meta} = errors[field]

    assert meta[:validation] == :required,
           "The validation type, #{meta[:validation]}, is incorrect."
  end

  for field <- optional_params do
    refute errors[field],
           "The optional field #{field} is required when it shouldn't be."
  end
end
```

这个测试通过维护一个内部列表来记录哪些参数是可选的，从而确保它只测试必填参数的错误。拥有这样的列表总是有取舍的。当你的测试文件很小且组织良好时，维护这个列表还不算太糟。当你添加一个新的可选字段时，你需要记住更新这个列表，但通常这是可控的。

在我们的重构中，我们可以继续像那样在测试中保留和维护这个列表。但是，让我们尝试将其移动到文件顶部，就在 `@fields_and_types` 属性之下。更新你的属性定义，现在添加一个 `@optional` 模块属性。

你的属性定义现在应该如下所示：

```
@expected_fields_with_types [
  {:date_of_birth, :date},
  {:email, :string},
  {:favorite_number, :float},
  {:first_name, :string},
  {:last_name, :string},
  {:phone_number, :string}
]
@optional [:favorite_number]
```

将测试文件的可选参数列表移动到顶部有两个目的。最重要的是，它就在字段和类型的定义之下。这使得当你向模式添加一个可选字段时，测试更有可能通知你它们与模式不匹配，你需要更新类型和字段。第二个目的，更像是一个额外的好处，是它为你的测试文件增加了一点文档。如果你有不同的变更集，具有不同的必填字段，你会保留多个这样的列表。只需确保给它们清晰的命名，以便它们提供帮助而不是造成混淆。

现在我们已经设置了那个模块属性，我们将在重构中利用它。同样，你可以从旧的测试文件中获取以下测试并进行修改，或者你可以全部输入。将以下测试添加到你的文件中：

```
test "error: returns error changeset when required fields are missing" do
  params = %{}

  assert %Changeset{valid?: false, errors: errors} =
         UserBasicSchema.changeset(params)

  for {field, _} <- @expected_fields_with_types, field not in @optional do
    assert errors[field], "The field :#{field} is missing from errors."
    {_, meta} = errors[field]

    assert meta[:validation] == :required,
           "The validation type, #{meta[:validation]}, is incorrect."
  end

  for {field, _} <- @optional do
    refute errors[field],
           "The optional field #{field} is required when it shouldn't be."
  end
end
```

由于测试设置仍然需要一个空的参数集，我们需要对测试进行的唯一更改是围绕过滤掉可选参数，以便我们只断言每个必填参数都有错误。我们已经更新了列表推导式，类似于之前的测试，其中类型被忽略了。测试的另一个主要更新是列表推导式现在过滤掉了可选字段，利用了列表推导式的过滤功能和新的 `@optional` 属性。

运行你的测试，它们应该全部通过。我们现在重构了测试文件，通过两种方式提高了文件的可维护性。第一种是，一些测试实际上会随着它们测试的文件的更改而更新，并且是以安全的方式进行的。大多数尝试编写自更新测试的尝试都未能提供保证其工作的机制，因此最终造成的麻烦比解决的还多。我们在这里这样做感到很放心，特别是因为我们的模式范围非常有限（Ecto 模式），并且因为我们已经反复编写了足够多的相同文件，对模式充满信心。如果你尝试在其他地方应用这种测试风格，请务必小心。

这种测试风格的第二个好处是，当事情发生变化时它会发出警报，而不是允许新代码未经测试。在模式上添加新字段后未被正确测试的情况非常常见。这些测试不会让这种情况发生。

现在我们已经重构了模式测试，让我们扩展并开始专门化我们的模式文件，并更新测试以匹配它。我们将从将模式用作数据验证代码开始。

### 创建用于共享测试代码的 SchemaCase

当我们识别出测试文件的模式并希望受益于共享代码时，Case 模板非常有用。我们对基本模式测试的重构创建了两个辅助函数 `valid_params/1` 和 `invalid_params/1`，将它们移动到一个公共位置以供所有模式测试重用会很好。我们将创建一个名为 `SchemaCase` 的 case 模板，并将辅助函数移动到那里。创建一个新文件 `testing_ecto/test/schema_case.ex` 并添加 case 模板的基本结构：

```
elixir
testing_ecto/test/schema_case.ex
defmodule TestingEcto.SchemaCase do
  use ExUnit.CaseTemplate

  using do
    quote do
      alias Ecto.Changeset
      import TestingEcto.SchemaCase
    end
  end
end
```

目前，它非常简单。我们可以将 `Ecto.Changeset` 别名引入 case 模板，因为所有未来的模式测试都需要它。我们包含了 `import TestingEcto.SchemaCase`；所以当我们添加辅助函数时，任何“使用”该模板的测试都会获得这些函数。我们的最后一步是将两个函数 `valid_params/1` 和 `invalid_params/1` 复制到文件中，位于 "using" 块下方。只需确保两个函数都是公共的（使用 `def` 而不是 `defp`），因为 `import` 只对公共函数有效。case 模板现在准备就绪，但我们需要确保在运行测试时它在我们的应用程序中被编译。我们还将对测试文件进行最后一次重构，确保它使用 case 模板，并且不再包含本地代码。

为了确保 case 模板在应用程序运行测试时可用，让我们修改我们的 `mix.exs` 文件。打开它并在 `project` 部分的列表中添加 `elixirc_paths: elixirc_paths(Mix.env())`：

```
elixir
testing_ecto/mix.exs
def project do
  [
    app: :testing_ecto,
    version: "0.1.0",
    elixir: "~> 1.10",
    start_permanent: Mix.env() == :prod,
    elixirc_paths: elixirc_paths(Mix.env()),
    deps: deps()
  ]
end
```

这调用了一个尚不存在的函数 `elixirc_paths/1`，所以我们需要添加该函数。在你的 mix 文件的 `deps` 部分上方，添加以下函数头：

```
elixir
testing_ecto/mix.exs
defp elixirc_paths(:test), do: ["lib", "test"]
defp elixirc_paths(_), do: ["lib"]
```

这里最重要的一行是第1行，我们在此指示应用程序在测试环境中编译时包含测试目录中的所有文件。这将使SchemaCase文件在`:test`环境中可用，同时将其排除在`:dev`和`:prod`环境之外，或任何后续添加的其他环境之外。

现在我们只需要重构测试文件。我们不会直接修改代码，而是复制`testing_ecto/test/schemas/user_basic_schema_2_test.exs`，将其命名为`testing_ecto/test/schemas/user_basic_schema_3_test.exs`。忽略测试内容，嵌套在`describe`块中的文件将如下所示：

```
testing_ecto/test/schemas/user_basic_schema_3_test.exs
defmodule TestingEcto.Schemas.UserBasicSchema3Test do
  use TestingEcto.SchemaCase
  alias TestingEcto.Schemas.UserBasicSchema

  @expected_fields_with_types [
    {:date_of_birth, :date},
    {:email, :string},
    {:favorite_number, :float},
    {:first_name, :string},
    {:last_name, :string},
    {:phone_number, :string}
  ]
  @optional [:favorite_number]

  describe "fields and types" do
  end

  describe "changeset/1" do
  end
end
```

与之前一样，确保重命名测试模块，将数字增加到3（第1行）以避免命名冲突。将包含`use ExUnit.Case`和`alias Ecto.Changeset`的两行替换为`use TestingEcto.SchemaCase`，如第2行所示。现在，由于`SchemaCase`具有`valid_params/1`和`invalid_params/1`函数，你可以从文件中删除它们。

运行`mix test test/schemas/user_basic_schema_3_test.exs`以验证所有测试是否像以前一样通过。我们现在已将认为会在所有测试中通用的代码移动到一个公共位置，这样我们只需维护一份函数的副本。我们将在本章后面向case模板添加更多通用代码。

## 将Ecto Schema作为数据验证器进行测试

在Web应用程序中，在控制器中对用户输入进行一些基本验证是非常常见的，这样如果存在易于检测的问题，应用程序就不会在无法成功的情况下浪费时间（或调用数据库）。我们已经编写的代码接收输入并将其转换为适当的值，对于任何无法转换的数据或任何缺失的必需参数返回错误。这正是我们正在讨论的那种基本验证。通过一些非常小的更改，我们将更新代码以充当验证器。之后，我们将更新重构后的测试以反映这些更改。

如前所述，我们的代码已经完成了我们想要的工作。我们现在唯一的问题是接口并不理想。当代码成功执行时，我们的应用程序代码不会希望接收到一个changeset。理想情况下，当输入有效时，我们的验证器将返回一个包含`:ok`和一个具有字段和值的结构体的元组。当出错时，我们仍然会返回带有错误的changeset，但将其放在一个错误元组中。我们还应该进行另一个接口更改：重命名函数。由于我们不再返回changeset，我们将重命名公共函数`changeset/1`，以反映代码的实际功能。在路径`lib/schemas/user_validator.ex`处复制schema文件。我们将展示更新后的文件，然后指出需要进行的更改：

```
elixir
testing_ecto/lib/schemas/user_validator.ex
defmodule TestingEcto.Schemas.UserValidator do
  use Ecto.Schema
  import Ecto.Changeset

  @optional_fields [:favorite_number]

  @primary_key false
  embedded_schema do
    field(:date_of_birth, :date)
    field(:email, :string)
    field(:favorite_number, :float)
    field(:first_name, :string)
    field(:last_name, :string)
    field(:phone_number, :string)
  end

  defp all_fields do
    __MODULE__.__schema__(:fields)
  end
end
```

```
elixir
def cast_and_validate(params) do
  %__MODULE__{}
  |> cast(params, all_fields())
  |> validate_required(all_fields() -- @optional_fields)
  |> apply_changes_if_valid()
end

defp apply_changes_if_valid(%Ecto.Changeset{valid?: true} = changeset) do
  {:ok, Ecto.Changeset.apply_changes(changeset)}
end

defp apply_changes_if_valid(%Ecto.Changeset{} = changeset) do
  {:error, changeset}
end
```

第一个要更改的是模块名称，将其更新为`TestingEcto.Schemas.UserValidator`，如第1行所示。希望这是不言而喻的，但只是提醒一下，我们的命名和文件结构与本书的示例代码相匹配。我们不推荐这种文件结构，也绝对不建议将验证器和“普通”schema放在同一个目录中，因为它们很可能在应用程序的非常不同的部分使用。

接下来，将文件中的公共函数名称更新为`cast_and_validate`，如第21行所示。剩下的就是更改函数以返回元组，可能是一个结构体，而不是changeset。添加以下两个私有函数头，如第28行和第34行之间所示。它们期望一个`Ecto.Changeset`结构体，并根据changeset中的`:valid?`字段进行模式匹配。你可以看到每个都将响应包装在一个带有正确状态（`:ok`或`:error`）的元组中，成功的情况调用`Ecto.Changeset.apply_changes/1`，³它将返回一个包含所有新值的`TestingEcto.Schemas.UserValidator`结构体。但要小心，因为`Ecto.Changeset.apply_changes/1`即使changeset无效也会工作，这就是为什么我们分支了代码。

现在剩下的就是将我们的本地`apply_changes_if_valid/1`添加到新重命名的`cast_and_validate/1`末尾的管道中。你可以在我们的代码第25行看到它。我们现在有了一个功能性的验证器。我们需要添加测试。

我们将复制更新后的测试文件`testing_ecto/test/schemas/user_basic_schema_3_test.exs`到一个新位置`testing_ecto/test/schemas/user_validator_test.exs`。我们将能够轻松更新文件。我们需要做的第一件事是更新被测试文件的名称。文件中每个`UserBasicSchema`的实例都需要替换为`UserValidator`。如果你能够进行批量查找和替换，你的测试文件顶部应该如下所示：

```
testing_ecto/test/schemas/user_validator_test.exs
defmodule TestingEcto.Schemas.UserValidatorTest do
  use TestingEcto.SchemaCase
  alias TestingEcto.Schemas.UserValidator
```

模块名称（第1行）和测试主题的别名（第3行）应与你的代码匹配。假设你能够轻松替换所有实例，测试应该能够编译，但运行`mix test`将产生三个失败的测试，因为虽然“fields and types”的测试通过反射函数执行代码，但“changeset/1”`describe`块中的三个测试都执行了一个不再存在的函数。让我们接下来更新测试以解决这个问题。更新`describe`块及其第一个测试，使其如下所示：

```
describe "cast_and_validate/1" do
  test "success: returns a valid changeset when given valid arguments" do
    valid_params = valid_params(@expected_fields_with_types)

    {:ok, result} = UserValidator.cast_and_validate(valid_params)
    assert %UserValidator{} = result
    mutated = [:date_of_birth]

    for {field, _} <- @expected_fields_with_types, field not in mutated do
      assert Map.get(result, field) == valid_params[Atom.to_string(field)]
    end

    expected_dob = Date.from_iso8601!(valid_params["date_of_birth"])
    assert result.date_of_birth == expected_dob
  end
```

将`describe`描述更改为`cast_and_validate/1`（第1行）。接下来，我们需要以两种方式更新执行代码的行（第5行）。它应该匹配到`{:ok, result}`，并且应该调用`UserValidator.cast_and_validate/1`来执行代码。下一行（第6行）应更新为断言结果是预期的类型`%UserValidator{}`。这两行本可以合并，但我们面临行长度限制。如果你喜欢这种风格，可以随意将它们合并。

还有两个地方需要更新测试代码。第10行和第14行的`changes`应替换为`result`。测试现在应该能够运行并通过。让我们通过运行`mix test test/schemas/user_validator_test.exs:39`（例如，`mix test test/schemas/user_validator_test.exs:39`）来尝试一下。这将只运行一个测试，跳过我们已知不起作用的测试。这不会影响我们。

使用测试中间行的行号而非测试起始行号的原因在于，随着文件的修改，你使用的行号更可能持续指向同一个测试。如果使用测试首行的行号，在文件上方添加一行代码就会破坏该引用。这在需要向文件添加调试代码时尤其有用，因为调试代码可能会将测试起始位置推移到后续行号。

测试应该通过，但你仍会看到一些警告，提示存在未使用的别名以及调用了私有或未定义的函数。让我们通过更新下一个测试来开始解决这些问题，该测试专注于处理无法转换的值的错误。

测试应更新为如下形式：

```
test "error: returns an error changeset when given un-castable values" do
  invalid_params = invalid_params(@expected_fields_with_types)

  assert {:error, %Changeset{errors: errors}} =
          UserValidator.cast_and_validate(invalid_params)

  for {field, _} <- @expected_fields_with_types do
    assert errors[field], "The field :#{field} is missing from errors."
    {_, meta} = errors[field]

    assert meta[:validation] == :cast,
           "The validation type, #{meta[:validation]}, is incorrect."
  end
end
```

实际的更改仅在于执行代码的那一行（第4行），但该行有几处不同。首先，我们需要更新等号左侧的模式，将变更集包装在一个元组中，其中 `:error` 作为第一个元素。我们的测试不再关心是否返回了无效的变更集；相反，它只关心如果返回一个错误元组，第二个元素是一个包含错误的变更集。因此，我们可以从模式中移除 `valid?: false`。最后，将调用的函数从 `changeset/1` 更新为 `cast_and_validate/1`。现在测试应该能顺利运行并通过。

最后一个测试应进行相同的更改，然后如下所示：

```
test "error: returns error changeset when required fields are missing" do
  params = %{}

  assert {:error, %Changeset{errors: errors}} =
          UserValidator.cast_and_validate(params)

  for {field, _} <- @expected_fields_with_types, field not in @optional do
    assert errors[field], "The field :#{field} is missing from errors."
    {_, meta} = errors[field]

    assert meta[:validation] == :required,
           "The validation type, #{meta[:validation]}, is incorrect."
  end
end
```

现在所有测试都应该通过了。你可以看到，我们测试的主要概念与测试基本模式时保持一致。测试只是需要更新以反映 `UserValidator` 接口的小幅变化。

接下来，我们将回到基本模式，并对其进行修改以与数据库交互。然后我们将讨论测试数据库模式的方法。

### 测试用于数据库交互的 Ecto 模式

Ecto 模式最常见的用例是实现与数据库的便捷交互。虽然我们将模式的逻辑保持在最低限度——仅包含模式定义和变更集函数——但我们仍需要进行一些更改才能将模式与数据库一起使用。我们将更新编写的基本模式（跳过将其用作验证器所做的更改），然后更新我们的测试。一旦涵盖了模式方面，我们将继续介绍使用该模式的查询测试。

#### 在我们的应用程序中添加数据库

在进行必要的更改之前，我们需要确保有一个本地运行的数据库。鉴于每位读者的本地环境设置不同，我们将利用 Docker 来减少因本地环境差异导致的问题。我们必须假设你已经拥有或能够在你的计算机上设置 Docker。⁴ 我们在 `testing_ecto` 应用程序代码中提供了两个文件，你应该将它们复制到你的应用程序目录中：`testing_ecto/docker-compose.yml` 和 `testing_ecto/Makefile`。将它们放在本地 `testing_ecto` 应用程序的根目录下。

`docker-compose.yml` 文件包含启动和运行一个 Postgres 容器的规范，该容器匹配本书中使用的用户名和密码。为了简化操作，我们提供了一个 `Makefile`，为你提供简单的命令来启动和运行。文件就位后，在同一目录中打开一个新的 shell 会话。这将使我们能够更轻松地在数据库交互和应用程序之间切换。运行 `make up` 下载镜像，然后创建并启动一个运行 Postgres 的容器。你应该会看到

4. https://docs.docker.com/get-started/

镜像被下载（首次运行时），然后确认它正在运行。Make 命令以守护进程模式运行它，这意味着它在后台运行，直到你明确关闭它。稍后，当你准备关闭它时，运行 `make down` 即可处理。唯一可能遇到问题的地方是如果你的计算机上运行着另一个 Postgres 实例。我们的容器将绑定到端口 5432，这是 Postgres 的默认端口。如果遇到端口冲突错误，你需要在学习本书示例时关闭其他正在运行的 Postgres。

#### 更新我们的应用程序以与数据库协作

现在我们有了数据库，我们需要设置应用程序以连接到它。首先，我们需要在 `mix.exs` 文件的 `deps` 部分添加两个新的依赖项：`{:ecto_sql, "~> 3.4"}` 和 `{:postgrex, "~> 0.15.0"}`。Ecto SQL 为你的应用程序提供连接数据库所需的额外代码，而 Postgrex 提供了 Ecto SQL 专门与 Postgres 数据库协作所需的适配器。在 `testing_ecto` 应用程序的根目录运行 `mix deps.get` 以拉取新的库。

在 `testing_ecto` 代码库中，你会发现我们包含了几个非常基础的配置文件（`testing_ecto/config/config.exs` 和 `testing_ecto/config/test.exs`）以及一个非常基础的仓库文件（`testing_ecto/lib/repo.ex`）。这些文件硬编码了与我们提供的 `docker-compose` 文件创建的 Postgres 实例兼容的值。唯一可能不是标准样板代码的是，我们在数据库配置中添加了选项 `migration_timestamps: [type: :utc_datetime_usec]`。这将使我们的时间戳默认为 UTC 时区（除非明确覆盖），并在定义中包含微秒。我们稍后需要记住这一点。将这些文件复制到你的项目中。

我们需要确保 `TestingEcto.Repo` 应用程序随我们的应用程序一起启动，以便我们可以在后续测试中与数据库交互。打开 `lib/testing_ecto/application.ex`，我们将把仓库添加到子进程中：

```elixir
defmodule TestingEcto.Application do
  # See https://hexdocs.pm/elixir/Application.html
  # for more information on OTP Applications
  @moduledoc false

  use Application

  def start(_type, _args) do
    children = [
      TestingEcto.Repo
    ]

    opts = [strategy: :one_for_one, name: TestingEcto.Supervisor]
    Supervisor.start_link(children, opts)
  end
end
```

由于这不是一个真正的应用程序，而只是专注于测试数据库，我们的子进程列表将只包含一个元素 `TestingEcto.Repo`。现在，当我们运行测试时，我们将有一个正在运行的仓库应用程序，允许我们与数据库交互。

数据库和仓库正在运行，加上新的库和配置文件（`config/config.exs` 和 `config/test.exs`），你的应用程序应该已准备好连接并与数据库交互。接下来，在任一 shell 会话中运行 `MIX_ENV=test mix ecto.create` 以创建名为 `testing_ecto_test` 的测试数据库实例。你应该会看到以下输出：

```
Generated testing_ecto app
The database for TestingEcto.Repo has been created
```

每当你的应用程序对数据库结构进行更改时，最好检查预期的更改是否已反映在数据库中。在第二个 shell 会话中，运行 `make cli` 连接到 Docker 容器内的 Postgres CLI 客户端。如果你能使用此命令连接，则验证了你的数据库已正确创建。由于我们只创建了数据库，现在除了运行 `\l` 列出可用数据库外，我们没有太多可做的。`testing_ecto_test` 应该在列表中。现在我们需要向数据库添加一个表，以与我们正在设置的模式相关联。回到应用程序目录的命令行，运行 `mix ecto.gen.migration add_users_table`。这将生成嵌套目录和一个名称中带有时间戳的文件，如下所示（你的时间戳会不同）：

```
Generated testing_ecto app
* creating priv/repo/migrations
* creating priv/repo/migrations/20200518212741_add_users_table.exs
```

打开文件，你应该会看到一个包含空 `change/0` 函数的迁移文件。让我们添加代码来创建一个与我们的模式匹配的表。在 `change/0` 函数内部，添加代码使你的文件与以下内容匹配：

```elixir
# testing_ecto/priv/repo/migrations/20200518212741_add_users_table.exs
defmodule TestingEcto.Repo.Migrations.AddUsersTable do
  use Ecto.Migration

  def change do
    create table(:users, primary_key: false) do
      add(:id, :uuid, primary_key: true)
```

elixir
add(:date_of_birth, :date, null: false)
add(:email, :string, null: false)
add(:favorite_number, :float)
add(:first_name, :string, null: false)
add(:last_name, :string, null: false)
add(:phone_number, :string, null: false)

timestamps()
end

create(unique_index(:users, [:email]))
end
end
```

这里有几个细节需要说明。首先，我们在第5行告诉迁移跳过为表创建自增主键，然后在第6行添加主键。我们的表将使用UUID作为主键。在稍后更新模式时，我们需要记住这一点。除了`favorite_number`（我们在模式中将其设为可选）之外，我们还在所有列上使用了`null: false`选项。在`change/0`中最后需要注意的是，通过添加`timestamps()`（第14行），我们将添加两个当前模式中不存在的字段：`inserted_at`和`updated_at`。这些字段也将在我们更新模式时被考虑进去。

在表定义下方，我们还在`email`列上创建了唯一约束（第17行）。我们将在测试中开始与数据库交互时处理这个问题。

现在我们需要运行迁移以确保其正常工作。我们将在此处关注测试数据库，因此请确保通过运行`MIX_ENV=test mix ecto.migrate`设置正确的mix环境。这应该会产生成功的反馈：

```
15:36:12.729 [info]  == Running 20200518212741 TestingEcto.Repo.Migrations.AddUsersTable.change/0 forward
15:36:12.730 [info]  create table users
15:36:12.738 [info]  == Migrated 20200518212741 in 0.0s
```

返回到你登录Docker容器的会话，其中Postgres cli是打开的。你现在应该能够运行`\dt`来查看表`users`和`schema_migrations`。运行`\d users`并验证你看到以下表定义：

表 "public.users"

| 列名 | 类型 | 排序规则 | 可空 | 默认值 |
|---|---|---|---|---|
| id | uuid | | not null | |
| date_of_birth | date | | not null | |
| email | character varying(255) | | not null | |
| favorite_number | double precision | | | |
| first_name | character varying(255) | | not null | |
| last_name | character varying(255) | | not null | |
| phone_number | character varying(255) | | not null | |
| inserted_at | timestamp without time zone | | not null | |
| updated_at | timestamp without time zone | | not null | |

索引:
    "users_pkey" PRIMARY KEY, btree (id)

假设你的表与我们的匹配，我们就可以继续了。

#### 更新我们的模式以与数据库配合使用

我们现在准备更新模式以匹配此表。从技术上讲，我们将更新模式的一个副本，以便我们可以在不破坏其他测试文件的情况下进行更改。将`testing_ecto/lib/schemas/user_basic_schema.ex`复制到一个新文件`testing_ecto/lib/schemas/user_database_schema.ex`。我们稍后将复制测试文件以匹配。

现在，我们将更新模式文件，使其如下所示：

```
elixir
testing_ecto/lib/schemas/user_database_schema.ex
第1行 defmodule TestingEcto.Schemas.UserDatabaseSchema do
-   use Ecto.Schema
-   import Ecto.Changeset
-
5   @timestamps_opts type: :utc_datetime_usec
-   @primary_key {:id, :binary_id, autogenerate: true}
-   @optional_fields [:id, :favorite_number]
-
    schema "users" do
10      field(:date_of_birth, :date)
-       field(:email, :string)
-       field(:favorite_number, :float)
-       field(:first_name, :string)
-       field(:last_name, :string)
15      field(:phone_number, :string)
-
        timestamps()
    end
-
20  defp all_fields do
-       __MODULE__.__schema__(:fields)
    end
```

```
elixir
def changeset(params) do
  %__MODULE__{}
  |> cast(params, all_fields())
  |> validate_required(all_fields() -- @optional_fields)
  |> unique_constraint(:email)
end
```

首先，将`user_database_schema.ex`中的模块名称更改为`TestingEcto.Schemas.UserDatabaseSchema`，如第1行所示。我们需要在文件中设置一些Ecto模式选项（使用模块属性），以使其与我们在迁移中设置的时间戳和主键选项兼容。在文件中添加两个选项`@timestamps_opts type: :utc_datetime_usec`（第5行）和`@primary_key {:id, :binary_id, autogenerate: true}`（第6行）。如果这是一个真实的应用程序，这些选项可以设置在通用模式模板中。如果你还记得，我们的基本模式在模式定义正上方设置了`@primary_key false`。现在它被更新以对应数据库表，我们需要移除该设置。通过移除该设置，并将主键选项设置为`:binary_id`，我们的模式现在有一个额外的字段`:id`，类型为`:binary_id`。

目前，我们的changeset函数仍然是一个通用的changeset函数，因此大概用于创建新用户。因此，虽然`:id`可能用于更新changeset，但我们需要在用于创建时将其设为可选字段。稍后我们将把这个函数分成两个更具体的changeset函数，但为了保持示例简洁，我们现在保留一个简单的函数。注意我们更新了模块属性中的可选字段以包含`:id`（第7行）。

此时，我们的模式并非设计为引用数据库表，因为它使用的是`embedded_schema`而不是`schema`。我们可以将该行定义更新为`schema "users" do`（第9行），这样模式现在将被设置为引用我们的"users"表。我们偏离了模块名称与表名匹配的惯例，因为我们正在处理同一文件的多个不同版本。通常，我们会将模式命名为"User"，表命名为"users"。在定义块的底部，添加`timestamps()`，如第17行所示，以将`:inserted_at`和`:updated_at`添加到模式中。

我们将email字段设为唯一，因此需要更新changeset以考虑这一点，在第28行添加对`unique_constraint/2`的调用。就是这样。我们的模式文件现在已设置为引用数据库表。接下来，我们将更新测试以考虑新字段。完成后，我们将研究如何测试`unique_constraint`代码。

#### 更新我们的测试以包含数据库字段

我们已经设置了模式`UserDatabaseSchema`以对应数据库表，但这意味着有三个新字段（`:id`、`:inserted_at`和`:updated_at`）。为了进行这些更改，我们将再次复制上一个迭代的基本模式测试文件`testing_ecto/test/schemas/user_basic_schema_3_test.exs`。制作一个副本，命名为`testing_ecto/test/schemas/user_database_schema_test.exs`。让我们将测试名称更新为`TestingEcto.Schemas.UserDatabaseSchemaTest`，并将所有对`UserBasicSchema`的引用替换为`UserDatabaseSchema`，包括别名。

使用正确的模块名称，你的测试文件应该能够运行。运行`mix test --only schema_definition test/schemas/user_database_schema_test.exs`，你应该会看到一些错误，因为我们添加了新字段，但测试中对字段和类型的定义（存储在`@expected_fields_with_types`中）尚未更新。我们应该查看的测试将有如下输出：

```
1) test fields and types it has the correct fields and types
   (TestingEcto.Schemas.UserDatabaseSchemaTest)
   test/schemas/user_database_schema_test.exs:23
   Assertion with == failed
   code:  assert Enum.sort(actual_fields_with_types) ==
                  Enum.sort(@expected_fields_with_types)
   left:  [{:date_of_birth, :date}, {:favorite_number, :float},
           {:first_name, :string}, {:id, :binary_id},
           {:inserted_at, :utc_datetime_usec}, {:last_name, :string},
           {:phone_number, :string}, {:updated_at, :utc_datetime_usec}]
   right: [date_of_birth: :date, favorite_number: :float,
           first_name: :string, last_name: :string, phone_number: :string]
   stacktrace:
     test/schemas/user_database_schema_test.exs:30: (test)
```

我们熟悉这个输出，知道该怎么做。我们需要将`:id`、`:inserted_at`和`:updated_at`添加到测试的模式定义中。更新你的`@expected_fields_with_types`以包含新字段：

```
testing_ecto/test/schemas/user_database_schema_test.exs
@expected_fields_with_types [
  {:id, :binary_id},
  {:date_of_birth, :date},
  {:email, :string},
  {:favorite_number, :float},
  {:first_name, :string},
  {:inserted_at, :utc_datetime_usec},
  {:last_name, :string},
  {:phone_number, :string},
  {:updated_at, :utc_datetime_usec}
]
```

之后，单个测试应该能通过，但如果我们运行整个文件会怎样呢？运行 `mix test test/schemas/user_database_schema_test.exs` 现在会产生一些我们之前没见过的错误。这些错误将出现在成功测试和类型转换错误测试中，两者的输出将类似于以下内容：

```
Line 1  1) test changeset/1 success: returns a valid changeset when given valid
      arguments (TestingEcto.Schemas.UserDatabaseSchemaTest)
      test/schemas/user_database_schema_test.exs:39
      ** (BadFunctionError) expected a function, got: nil
      code: valid_params = valid_params(@expected_fields_with_types)
      stacktrace:
        (testing_ecto 0.1.0) test/schema_case.ex:34:
                          anonymous fn/3 in TestingEcto.SchemaCase.valid_params/1
        (elixir 1.10.2) lib/enum.ex:2111:
                          Enum."-reduce/3-lists^foldl/2-0-"/3
      10  (testing_ecto 0.1.0) test/schema_case.ex:33:
                          TestingEcto.SchemaCase.valid_params/1
        test/schemas/user_database_schema_test.exs:40: (test)
```

理解这些错误的关键在于第4行，我们看到代码期望一个函数，但得到了 `nil`。结合堆栈跟踪的顶部（第7行），我们可以大致了解是什么地方出了问题以及它发生在代码的哪个位置。我们的辅助函数 `valid_params/1` 出错是因为它没有为新引入的数据类型 `:binary_id` 和 `:utc_datetime_usec` 定义函数。第二个测试失败的原因几乎相同：`invalid_params/1` 也缺少这些定义。

我们可以采取两种方法来解决这些失败：只添加我们需要的类型，或者遍历所有 Ecto 原始类型并为每种类型创建返回有效和无效数据的函数。⁵ 你很少会需要所有类型，并且最终可能会在你的应用程序中使用自定义的 Ecto 类型。⁶ 由于我们无法有一个确定的列表，更合理的做法是在需要时添加新的定义。好消息是，由于代码在 case 模板中，我们只需要添加一次，就可以让任何使用相同模板的测试使用它们。

打开 `SchemaCase` 文件 (`testing_ecto/test/schema_case.ex`) 并用以下新定义更新你的两个辅助函数：

```
testing_ecto/test/schema_case.ex
def valid_params(fields_with_types) do
  valid_value_by_type = %{
    date: fn -> to_string(Faker.Date.date_of_birth()) end,
    float: fn -> :rand.uniform() * 10 end,
    string: fn -> Faker.Lorem.word() end,
    utc_datetime_usec: fn -> DateTime.utc_now() end,
    binary_id: fn -> Ecto.UUID.generate() end
  }

  for {field, type} <- fields_with_types, into: %{} do
    {Atom.to_string(field), valid_value_by_type[type].()}
  end
end

def invalid_params(fields_with_types) do
  invalid_value_by_type = %{
    date: fn -> Faker.Lorem.word() end,
    float: fn -> Faker.Lorem.word() end,
    string: fn -> DateTime.utc_now() end,
    utc_datetime_usec: fn -> Faker.Lorem.word() end,
    binary_id: fn -> 1 end
  }

  for {field, type} <- fields_with_types, into: %{} do
    {Atom.to_string(field), invalid_value_by_type[type].()}
  end
end
```

现在我们已经更新了这些辅助函数，还有一个测试没有通过：关于必填字段的测试抱怨 `:id` 字段没有错误。由于它不应该是必填的，我们只需要在 `test/schemas/user_database_schema_test.exs` 中更新我们的模块属性 `@optional`，使其包含 `:id`：

```
@optional [:id, :favorite_number]
```

随着可选字段的更新，我们的 schema 现在已经设置好以反映我们的表，并且我们的测试也已更新以匹配。然而，我们有一个设计问题需要承认：我们的 changeset 函数要求传入一个 ID。这是因为我们只有一个 changeset 函数，而不是针对不同目的（如创建新用户和更新现有用户）的专用函数。我们很快会解决这个问题，但现在，让我们回顾一下我们已经完成的工作。我们有一个经过彻底测试的用户 schema，它被设置为与 "users" 表一起工作。我们添加了新字段，测试让我们知道在哪里进行更新。我们已经准备好在测试中开始针对数据库进行工作。

#### 通过数据库调用测试你的 Schema

虽然我们已经定义了一个不错的基础 schema，但我们还没有涵盖 changeset 函数中可能出现的一类逻辑——这些代码需要与数据库交互才能验证其工作。到目前为止，我们测试的验证为我们提供了一个模式，可以用于 `cast/3` 和 `validate_required/2` 之外的其他验证。你的代码可以调用并以类似方式测试的函数包括（但不限于）`validate_inclusion/4`、`validate_length/3` 和 `validate_subset/4`。一个非常常见的情况是，当数据库中某列有唯一约束时，使用数据库进行测试会更容易。在本节中，我们将向我们的 schema 和表添加一个新字段，包括这样的约束。我们将回顾为什么将数据库引入测试是有意义的，然后我们将更新测试以展示如何测试该约束。

你会记得，当我们创建迁移时，我们在 email 字段上添加了一个唯一约束。当我们添加 `unique_constraint/2` 时，我们也更新了 `changeset/1` 函数以包含此逻辑。`unique_constraint/2` 将是我们接下来的重点。在测试它之前，我们应该谈谈这个函数的作用。

唯一约束由数据库处理，而不是由我们的 changeset 函数处理。那么为什么我们在 changeset 函数中调用 `unique_constraint/2` 呢？该函数在 changeset 中添加了一个“备注”，让 Ecto 知道，如果数据库返回一个关于 email 字段唯一约束的错误，它不应该引发错误，而是应该将一个 Ecto 约束错误添加到 changeset 的错误列表中。如果你检查从 `changeset/1` 返回的 changeset，你不会看到它，因为 Ecto 对 `Inspect` 协议有一个自定义实现。⁷ 在 Changeset 结构体中有一个“隐藏”部分，键为 `:constraints`。如果你深入查看我们返回的 changeset 中该键的值，你会看到以下代码：

```
[
  %{
    constraint: "users_email_index",
    error_message: "has already been taken",
    error_type: :unique,
    field: :email,
    match: :exact,
    type: :unique
  }
]
```

这个映射就是我们在上一段中提到的“备注”。当 Ecto 从数据库收到一个 `unique_constraint` 错误时，它会检查正在执行的 changeset 是否有一个匹配的约束。如果有，它会使用该映射中的信息来生成一个错误。我们可以通过两种方式之一来测试这个逻辑是否存在于我们的函数中：测试 changeset 上的返回值，或者尝试插入 changeset 并测试预期的错误。虽然第一种选择对于保持测试简单和保持一切纯粹功能性很有吸引力，但除非维护该测试的每个人都理解为什么这是测试唯一约束代码的有效方式，否则它可能有点难以理解。

抛开之前测试的“哲学纯粹性”不谈，我们使用第二种选择——尝试将数据插入数据库——是相当容易的，测试最终看起来会与我们之前的测试非常相似。一致性使事情更容易维护和理解。

我们将在测试文件 `test/schemas/user_database_schema_test.exs` 中 `describe` 块 "changeset/1" 的底部添加另一个错误测试。打开文件并添加以下测试：

```
test "error: returns error changeset when an email address is reused" do
  {:ok, existing_user} =
    valid_params(@expected_fields_with_types)
    |> UserDatabaseSchema.changeset()
    |> TestingEcto.Repo.insert()

  changeset_with_repeated_email =
    valid_params(@expected_fields_with_types)
    |> Map.put("email", existing_user.email)
    |> UserDatabaseSchema.changeset()

  assert {:error, %Changeset{valid?: false, errors: errors}} =
           TestingEcto.Repo.insert(changeset_with_repeated_email)

  assert errors[:email], "The field :email is missing from errors."
  {_, meta} = errors[:email]

  assert meta[:constraint] == :unique,
         "The validation type, #{meta[:validation]}, is incorrect."
end
```

让我们检查一下这个测试，看看它与我们之前所有的测试有何不同。我们的设置是在数据库中创建一个现有用户，实际上在第5行调用了 `TestingEcto.Repo.insert/1`。我们需要这个插入，因为我们试图触发数据库中一个唯一约束违规的错误。

设置的第二部分是创建一个具有有效参数的 changeset，除了 email 地址，我们用现有用户的 email 地址覆盖它（第9行）。这个测试的执行步骤并不寻常。被测试的代码，即 `changeset/1` 函数，已经被调用过了。相反，我们使用第二次对数据库的插入调用来触发我们正在寻找的错误。你可以在第12行看到：模式反映的是 `Repo.insert/1` 的预期返回值，而不是我们的 `changeset/1` 的返回值。

---
⁵ https://hexdocs.pm/ecto/Ecto.Schema.html#module-primitive-types
⁶ https://hexdocs.pm/ecto/Ecto.Type.html
⁷ https://github.com/elixir-ecto/ecto/blob/87ce8e3223a1c8a92d40536cf56ac83c0270d711/lib/ecto/changeset.ex#L2935

我们将错误绑定到一个变量 `errors`，然后断言看起来就和我们之前的测试非常相似了。因为我们只有一个字段需要反映这个错误，所以断言部分没有使用列表推导式。另外，值得指出的是，我们错误上的元数据是 `:constraint`，而不是像我们之前测试中的 `:validation`。

这个测试的编写目的并非像我们之前的测试那样能够自动更新或捕获模式（schema）的变更。我们的测试无法通过反射（reflection）来知道哪些字段应该处理唯一约束（unique constraint）。该约束的实际定义存在于数据库本身，而不是我们模式定义的一部分。`Ecto.Schema` 中的反射函数仅对定义本身可用。这意味着，虽然我们模式的基本功能、定义以及 `cast` 和 `required` 验证可以相当动态，但当我们想要更新具有唯一约束的字段时，就需要确保将它们添加进去。如果需要，这个测试也可以更新为使用列表推导式。

关于这个测试，我们需要提及几个注意事项。首先，将用户插入数据库的代码利用了我们自己的应用代码 `UserDatabaseSchema.changeset/1`。通常来说，在测试的设置（setup）步骤中避免使用自己的应用代码是一个好习惯，因为与该特定测试无关的代码问题可能会导致大量且具有误导性的测试失败。我们将在下一章介绍一种替代方案，使用一个称为工厂（factory）的辅助模块。

这个测试的第二个问题是它缺少一个重要的测试阶段：清理（teardown）。幸运的是，每个测试不需要自己跟踪需要清理的内容。Ecto 为我们提供了一种方法。

#### 设置沙盒模式

我们的数据库会保持状态，目前这个测试会在数据库中留下新的行。短期内，这不太可能造成问题，因为我们每次运行测试时都使用了一个新的随机字符串。但从长远来看，测试运行之间保留持久数据会增加因不可预见的数据冲突而导致测试失败的可能性。如果相同的随机字符串在不同的测试运行中被选中，测试将在第一个插入的用户处失败，而该用户本应是设置的一部分。

在测试中操作数据库是遗留状态变更导致问题的最常见场景之一。我们通过使用随机化数据避免了唯一约束测试中的问题。但即便如此，每次连续的测试运行都会在数据库中留下一行新数据。

每个测试在已知良好的环境中运行效果最佳，因为这是它们能够保证自身设置完整且可靠的唯一方式。如果测试无法假设一个干净的工作环境，我们就需要编写更多的防御性代码来检查环境中的现有数据，而不是直接创建测试所需的数据然后继续。这种方法不仅会减慢编写测试的速度（因为需要更多代码），也会减慢测试本身的执行速度。虽然一两次额外的数据库检查从时间角度来看不是大问题，但如果你编写足够多的测试，它们会累积起来。在一个隔离的测试中，我们会专注于确保测试清理它所创建的内容。幸运的是，Ecto 为我们提供了一个非常好的解决方案，使得每个单独的测试不必自己跟踪和清理：Ecto Sandbox。⁸

Ecto Sandbox 为我们的测试提供了两个关键价值。首先是通过管理连接池：在正确配置的情况下，并发测试可以在不共享数据库状态的情况下运行。这意味着我们可以利用并发测试的速度优势，而无需进行我们试图避免的那种防御性编程。设置起来有点复杂，但它运行良好。Ecto Sandbox 提供的第二个价值是，每个数据库连接都在一个数据库事务中运行，当测试完成时，事务会被回滚。这意味着测试完成后数据库状态没有任何更改；换句话说，Ecto Sandbox 为我们提供了数据库更改的自动化清理。

我们将设置 Sandbox，选择一个适用于单元测试有限范围的模式。在关于测试 Phoenix 的章节中，我们将讨论其他模式，即同一个 Sandbox 需要被多个进程共享的情况。在你的案例模板文件 `testing_ecto/test/schema_case.ex` 中，我们将添加一个 `setup` 块，该块将被所有使用此案例模板的测试使用。在该文件中，在 `using` 块下方，`valid_params/1` 函数上方，添加如下所示的 `setup` 块：

```elixir
testing_ecto/test/schema_case.ex
setup _ do
  Ecto.Adapters.SQL.Sandbox.mode(TestingEcto.Repo, :manual)
end
```

现在，每个使用此案例模板的测试在执行前都会运行此代码，作为设置步骤的一部分。这也适用于那些不与数据库进行任何交互的测试。幸运的是，这是一个非常快速、轻量级的调用，它不应该显著影响你的测试套件的整体运行时间。

为了使 Sandbox 在我们的测试中可用，我们需要确保 `config/test.exs` 中的配置将 `TestingEcto.Repo` 设置为使用 Sandbox。如果你使用的是我们提供的应用程序副本中的文件，你应该已经设置好了，但我们会指出这个步骤以确保你知道如何设置它。在你的测试配置的 Ecto 部分，你需要告诉 Ecto 你的数据库连接池将使用 Sandbox。它应该至少包含以下几行：

```elixir
testing_ecto/config/test.exs
config :testing_ecto, TestingEcto.Repo,
  database: "testing_ecto_test",
  pool: Ecto.Adapters.SQL.Sandbox
```

将 Sandbox 设置为 `:manual` 会将每个测试设置为能够请求自己的沙盒连接。该连接在单个测试的整个生命周期内将是相同的连接。换句话说，如果我们的测试设置插入了一条记录，那么在后续的练习阶段调用数据库时，该记录仍然存在。这可能感觉是显而易见的，但实际上在其他沙盒模式中并不能保证。主要限制是每个沙盒实例只能在使用单个进程的测试中使用。在我们的案例中，我们的测试进程是唯一运行的进程，因为被测试的代码都在测试进程内执行。

我们需要更新我们的测试，在测试开始时显式地从 Sandbox 请求一个连接。这样，不使用数据库的测试将不需要任何额外的资源。在你的唯一约束错误测试中，更新你的测试，使你的第一行代码为 `Ecto.Adapters.SQL.Sandbox.checkout(TestingEcto.Repo)`。这告诉 Sandbox 提供一个与测试进程 ID (PID) 关联的隔离数据库连接。

这就是我们让测试不在数据库中留下数据所需要做的全部工作。任何未来的测试运行都不会留下数据，但请记住我们之前已经在没有 Sandbox 的情况下运行过至少一次测试。因此，在继续之前，我们应该重置我们的测试数据库。关闭 Docker 容器（运行 `make down`）是可行的，因为我们的 `docker-compose.yml` 没有挂载任何磁盘用于持久化。但是，重新启动它将需要你再次创建和迁移数据库。另一个选择是按顺序运行以下命令：`MIX_ENV=test mix ecto.drop`、`MIX_ENV=test mix ecto.create`，最后是 `MIX_ENV=test mix ecto.migrate`。我们已经在 Makefile 中包含了一个目标，可以通过从命令行运行 `make reset:test` 来完成所有这些操作。好消息是，既然我们现在使用了 Sandbox，我们应该不需要再进行这样的重置了。

## 总结

本章我们专注于测试 Ecto 模式。我们以此主题为切入点，探讨了案例模板和辅助函数，并介绍了 Ecto Sandbox。我们还深入研究了构建能够安全地自我更新或在测试文件与模式定义不同步时提醒你的测试，这两者都减少了维护测试文件的工作量。

在下一章中，我们将学习测试查询，并利用工厂模式来加速测试编写并使健壮的设置更容易。

---
⁸ https://hexdocs.pm/ecto_sql/Ecto.Adapters.SQL.Sandbox.html

## 第五章

## 测试 Ecto 查询

测试 Ecto 查询相当直接，特别是如果你有在其他语言中测试数据库代码的经验。一些基本规则将帮助你确保测试覆盖的有效性。在本章中，我们将探索一些额外的工具，这些工具有助于长期维护你的测试套件，然后我们将为 Ecto 查询编写测试。我们将基于上一章 [测试 Ecto Schema](https://pragprog.com/titles/ecto/programming-ecto/) 的概念进行构建。虽然严格来说并非必须阅读那一章，但如果没有它，你可能会错过一些对已涵盖代码或概念的引用。我们已随书提供了上一章代码的完整示例，因此在需要时，你可以将其作为参考。

对于本章，我们将使用一个名为 `testing_ecto/lib/schemas/user.ex` 的 schema，它包含在 `testing_ecto` 的副本中。它是我们在上一章结束时使用的 schema 的演进版本，有两个显著的变化：既然我们已经完成了对 schema 的修改，我们将其命名为 `User`，并且它现在拥有变更集函数 `create_changeset/1` 和 `update_changeset/2`，而不是一个单一的、多用途的函数。我们还包含了一个更新后的测试文件 `testing_ecto/test/schemas/user_test.exs`。将这两个文件都复制到你本地的 `testing_ecto` 项目中。该测试文件假设你也有一份 `testing_ecto/test/schema_case.ex` 的副本，因此如果你跳过了上一章的工作，你也需要将其复制过来。

接下来，我们将创建一个工厂文件，以使测试的设置阶段更简单、更一致。然后，我们将创建一个新的 case 模板，并使用工厂和 case 模板来测试基本的数据库查询代码。

### 创建工厂以辅助设置

在测试中，我们创建工厂是为了给自己提供一致、可重复的方式来为设置阶段提供数据。这种工具在与数据库交互时最为有用的领域之一。

当我们编写与数据库表交互的测试时，我们需要两组数据，它们相对于表的定义是有效的或无效的。随着我们的应用程序规模扩大，我们会发现拥有单一的设置数据源有助于我们保持测试套件的可维护性。如果我们更新了 schema 定义，这个单一来源通常是你的测试套件中唯一需要更新的地方（除了 schema 文件本身的测试之外）。

完全有可能从头开始为你的应用程序编写一个工厂。当我们测试 Ecto schema 时，我们通过创建一个名为 `valid_params` 的辅助函数开始这样做。它接受一组字段和类型，并返回一组满足 schema 定义最低要求的随机参数。然而，该函数有一些显著的局限性。它是为通用性而编写的，因此它返回的数据对于它正在生成数据的确切字段来说并不非常具体。一个例子是，由于 email 字段是字符串，该函数返回一个单词字符串，而不是电子邮件地址。这不一定会成为问题，但奇怪的数据可能会使调试失败的测试变得更困难一些。此外，当我们有一个需要将数据插入数据库的测试时，我们还必须编写插入代码。

我们可以通过创建处理插入的通用代码来解决这个问题。虽然你可以从头开始编写你的工厂，但我们不建议这样做。如果你选择那条路，你会不断发现边缘情况（比如值的覆盖或处理嵌套 schema），这些情况需要你持续更新和升级你的工厂。许多人已经致力于解决这些问题，我们可以基于他们的工作进行构建。虽然没有完美的解决方案，但我们已决定使用 Thoughtbot 的 ExMachina 库作为我们工厂的基础。¹

ExMachina 开箱即带来了很多功能，尽管它也有一些显著的怪癖。我们将通过将其集成到我们的 TestingEcto 应用程序中来介绍 ExMachina 的基本用例，然后我们将展示如何用额外的数据函数来补充你基于 ExMachina 的工厂。ExMachina 最初是为生成 Ecto schema 的数据而设计的。因此，它在为 schema 本身生成数据以及提供插入数据的机制方面表现良好，这样你就不必编写自己的代码。

¹ https://hex.pm/packages/ex_machina

首先，我们将在与上一章相同的项目中工作。我们需要将 ExMachina 添加为应用程序依赖项。打开你的 mix 文件 (`testing_ecto/mix.exs`)，并在 `deps/0` 私有函数的列表中插入 `{:ex_machina, "~> 2.4", only: :test},`。运行 `mix deps.get` 将库代码拉入你的项目。这足以让我们开始使用该库。

现在让我们添加我们自己的工厂文件。在 `testing_ecto/test/factory.ex` 为你的工厂创建一个新文件。插入以下代码，然后我们将介绍其中的重要部分：

```elixir
defmodule TestingEcto.Factory do
  use ExMachina.Ecto, repo: TestingEcto.Repo
  alias TestingEcto.Schemas.User

  def user_factory do
    %User{
      date_of_birth: to_string(Faker.Date.date_of_birth()),
      email: Faker.Internet.email(),
      favorite_number: :rand.uniform() * 10,
      first_name: Faker.Name.first_name(),
      last_name: Faker.Name.last_name(),
      phone_number: Faker.Phone.EnUs.phone(),
    }
  end
end
```

除非你需要多个工厂文件（随着应用程序的增长，这对于关注点分离可能有用），否则坚持使用名称 `Factory` 应该就可以了。在第 2 行，我们的模块正在“使用” `ExMachina.Ecto` 并传递我们应用程序仓库的名称 `TestingEcto.Repo`。这意味着这个工厂将专门用于该仓库。在连接到多个数据库的应用程序中，你会希望有多个工厂，每个工厂的名称更具体一些。

我们添加了一个工厂函数（第 5 行），遵循 ExMachina 的约定：schema 的名称后跟 "_factory"。ExMachina 在底层使用元编程；为了使其工作，这个约定是必须的。当你实际使用工厂函数时，这最终会导致轻微的脱节，我们稍后会指出这一点。现在，只需知道工厂文件中任何需要与 ExMachina 一起工作的函数都需要附加 "_factory"。

函数本身非常简单；它只是返回一个预填充了值的 schema 结构体。如果我们按名称调用这个函数，它将返回一个结构体。这本身很有用，但这不是我们需要另一个库来做的事情。只要你遵循命名约定，ExMachina 就提供了很多辅助函数，我们将在本章的其余部分使用这些函数。它提供的不同功能分两个阶段工作。首先，它根据工厂默认值和传入的任何覆盖值生成一个数据集。当数据准备好时，它执行函数调用中的操作，例如插入记录或创建字符串键映射。虽然初始数据集基于相同的结构体，但返回值和副作用由你调用的函数决定。随着我们在本章的进展，我们将使用不同的 ExMachina 函数，并在使用时进行解释。

在你开发测试套件时，工厂可能是添加额外辅助函数的好地方，比如上一章的 `invalid_data/1`。任何专注于数据且可在测试中重用的内容都是移入工厂的好候选。然后可以直接引入工厂，或者通过包含它的 case 模板引入。

### 添加 DataCase 以辅助设置

在测试我们的 Ecto schema 时，我们创建了一个名为 `SchemaCase` 的 case 模板。那非常针对一种特定类型的测试。虽然创建那个模板的练习很有用，但你可能会发现一个稍微高级一点的 case 模板可以满足你处理数据库交互所需数据的任何需求。我们将创建一个新的 case 模板，它看起来非常相似，如果你花时间的话，它可以替换我们在 schema 测试中使用的 `SchemaCase`。创建一个名为 `testing_ecto/test/data_case.ex` 的新文件，并添加以下代码：

```elixir
defmodule TestingEcto.DataCase do
  use ExUnit.CaseTemplate

  using do
    quote do
      alias Ecto.Changeset
      import TestingEcto.DataCase
      alias TestingEcto.{Factory, Repo}
    end
  end

  setup _tags? do
    Ecto.Adapters.SQL.Sandbox.mode(TestingEcto.Repo, :manual)
  end
end
```

目前，使用这个文件比使用 `ExUnit.Case` 只有两个优势。首先，它提供了通用的沙箱设置，就像我们的 `SchemaCase` 在

### 测试创建功能

我们将从查看包含查询逻辑的部分文件开始。这个名为 Users 的文件包含了基本的 CRUD 操作，在本例中称为 create/1、get/1、update/2 和 delete/1。我们已在随书附带的 testing_ecto 副本中提供了一个文件。您可以将其复制过来或自行输入。该文件和 create/1 函数如下所示：

```
testing_ecto/lib/users/users.ex
defmodule TestingEcto.Users do
  @moduledoc false
  alias TestingEcto.Repo
  alias TestingEcto.Schemas.User

  def create(params) do
    params
    |> User.create_changeset()
    |> Repo.insert()
  end
end
```

它非常基础，就像大多数 CRUD 查询一样。因此，测试它也不会太复杂。首先，我们将编写一个成功路径测试。在 testing_ecto/test/users/users_test.exs 中打开一个新文件。在其中，我们将设置一个基本的测试文件结构，然后为 create/1 添加一个 describe 块和我们的第一个测试：

```
testing_ecto/test/users/users_test.exs
defmodule TestingEcto.UsersTest do
  use TestingEcto.DataCase
  alias TestingEcto.Users
  alias TestingEcto.Schemas.User

  setup do
    Ecto.Adapters.SQL.Sandbox.checkout(TestingEcto.Repo)
  end

  describe "create/1" do
    test "success: it inserts a user in the db and returns the user" do
      params = Factory.string_params_for(:user)
      now = DateTime.utc_now()

      assert {:ok, %User{} = returned_user} = Users.create(params)

      user_from_db = Repo.get(User, returned_user.id)
      assert returned_user == user_from_db

      mutated = ["date_of_birth"]

      for {param_field, expected} <- params,
          param_field not in mutated do
        schema_field = String.to_existing_atom(param_field)
        actual = Map.get(user_from_db, schema_field)

        assert actual == expected,
               "Values did not match for field: #{param_field}\nexpected: #{inspect(expected)}\nactual: #{inspect(actual)}"
      end

      expected_dob = Date.from_iso8601!(params["date_of_birth"])
      assert user_from_db.date_of_birth == expected_dob

      assert user_from_db.inserted_at == user_from_db.updated_at
      assert DateTime.compare(now, user_from_db.inserted_at) == :lt
    end
  end
end
```

在这个测试文件中，首先要注意的是第 7 行的通用 setup 块。因为这个测试文件是针对我们的查询的，我们可以放心地假设每个测试都需要数据库连接。由于我们的 case 模板 DataCase 将 Ecto Sandbox 设置为 :manual，我们需要为每个测试检出一个连接。请记住，在测试结束时，连接将被释放，并且包含我们所有交互的数据库事务将被回滚。

我们在测试本身中第一次使用工厂函数是在第 12 行。我们调用了 string_params_for/2（尽管我们只传递了一个参数，但它有一个可选的第二个参数）。在底层，它接受传递给它的原子，在我们的例子中是 :user，并将调用我们工厂中的 user_factory/0。即使我们的函数 user_factory/0 返回一个 User schema，ExMachina 也会获取返回值并将其转换为字符串键映射，以提供 "string_params"。还有一个类似的函数 params_for/2，它返回一个原子键映射。我们请求字符串参数，因为这是大多数基于网络的输入所采用的形式。

在这个测试中开始出现一个通用模式。当测试执行写入数据库的代码时，测试本身需要在断言阶段从数据库读取，以验证副作用。如果测试执行从数据库读取的代码，测试需要在设置阶段直接写入数据库。不要使用您自己的应用程序代码来进行这些读写操作。在第 17 行，您会看到我们的测试直接调用了 `TestingEcto.Repo`。您不希望您的测试依赖于您的应用程序代码。如果您确实使用了应用程序代码，并且您的代码发生了变化，破坏了其功能，您的测试套件将因大量失败的测试而崩溃。其中大部分将是误导性的，因为它们不是专注于失败代码的测试。我们设计测试的目标之一是，如果出现故障，能够快速轻松地找到我们的代码行为不正确的地方。

在执行代码的行（第 15 行），我们断言返回值是一个 :ok 元组，并将返回的用户绑定到一个变量。我们通常力求让一个函数只做一件事，专注于返回值或副作用。不幸的是，像这样的查询代码通常两者兼有：一个重要的返回值（在我们的例子中是插入的用户）以及一个重要的副作用（数据被插入到数据库中）。在测试这样的函数时，常犯两个错误。

第一个错误是人们往往只关注返回值。如果您的代码在底层像这样简单明了，最终调用的是 `Repo.insert/1`，那也没问题。问题在于代码可能会随时间变化，而仅测试返回值并不能保证被测试函数最重要的职责：将数据插入数据库。我们的测试不仅绑定了返回值，而且还从数据库中获取了数据。我们可以相当安全地假设返回用户上的 ID 与数据库中行的 ID 相同。此时，我们既有执行行的返回值，也有直接来自数据库的数据。我们在第 18 行比较它们，以确保它们是相同的（它们确实应该是）。一旦我们知道它们相同，我们就可以选择其中一个继续我们的测试。这就引出了第二个常见错误。

看到这样的测试非常普遍：它们对一两个值进行断言，然后假设其余的都没问题。这是不幸的，因为测试的目的是确保插入代码是正确的。如果不检查所有值，它如何证明这一点呢？这就是列表推导式发挥作用的地方。我们遍历所有期望的值，并检查数据库中（以及返回的 User schema 中）是否存在相同的值。

在这个测试中，我们还有另一层彻底性需要讨论。我们检查两个时间戳 :inserted_at 和 :updated_at 是否相同，并且检查它们是否比测试开始的时间新。第 13 行在测试执行代码之前获取一个时间戳，然后第 37 行将时间戳与执行前的时间进行比较。更新时间戳的值是 Ecto 代码的默认行为。只要您的代码使用 Ecto.Repo 的函数，这就会自动发生。此外，唯一内置的比较日期时间的函数 API 相当笨拙。由您决定，但这可能是一个您可以放心跳过验证的地方。

除了对时间戳的断言外，这个测试中的断言可能感觉与我们在 schema 测试中所做的断言非常相似。虽然非常相似，但并不相同，所以不要跳过其中一个。schema 测试确保 schema 的 changeset 函数处理“正确”的数据，但它并不涵盖该“正确”数据是否符合数据库表定义本身，而成功插入则证明了这一点。那么为什么不跳过 schema 测试呢？一个 schema changeset 函数可以被多个查询使用，有时甚至在不同的文件中。拥有经过良好测试的 schema 的好处之一是，当我们测试使用该 schema 的代码时，我们不需要为所有错误情况编写详尽的测试。schema 的测试已经涵盖了这些。因此，对于测试像我们的 create/1 这样的函数，我们只需要一个成功测试和一个错误测试。接下来我们将编写那个错误测试。

在现有的 describe 块中添加一个新的失败测试：

```
test "error: returns an error tuple when user can't be created" do
  missing_params = %{}

  assert {:error, %Changeset{valid?: false}} =
    Users.create(missing_params)
end
```

这个测试可以如此简单，因为我们已经彻底测试了 schema 的错误情况。Ecto 已经标准化了 Repo 错误和 Changeset 错误的处理方式。我们测试所做的只是确保如果有错误，返回值的形状是正确的：一个元组，第一个元素是 :error，第二个元素是携带错误的 changeset。如果任何其他函数使用相同的底层 schema changeset 函数，它们可以做出相同的假设，除非函数本身需要改变行为。

这两个测试建立了一个模式，该模式将贯穿本文件中其余函数的测试：一个成功测试和一个错误测试。让我们测试下一个函数，看看它是如何运作的。

### 测试 Read

下一个测试非常简单。首先，让我们看看 Users 模块中的代码。我们在章节标题中使用了 "Read" 以保持与 CRUD 一致，但你会注意到我们更喜欢将函数称为 `get/1`。这完全是用户偏好。

```elixir
def get(user_id) do
  if user = Repo.get(User, user_id) do
    {:ok, user}
  else
    {:error, :not_found}
  end
end
```

我们的函数并非直接传递给 Ecto 代码。相反，如果查询返回结果，它会将结果包装在一个成功 (`:ok`) 元组中；如果用户不存在，则返回一个错误元组。我们的测试也将非常直接。对于成功情况，我们将在执行步骤之前将一个用户插入数据库。我们将断言返回值的结构，然后确保实际数据与之前插入数据库的数据匹配。错误测试将尝试为一个不存在的 ID "获取" 用户。打开你的测试文件 `testing_ecto/test/users/users_test.ex`，并添加以下 describe 块：

```elixir
describe "get/1" do
  test "success: it returns a user when given a valid UUID" do
    existing_user = Factory.insert(:user)

    assert {:ok, returned_user} = Users.get(existing_user.id)

    assert returned_user == existing_user
  end

  test "error: it returns an error tuple when a user doesn't exist" do
    assert {:error, :not_found} = Users.get(Ecto.UUID.generate())
  end
end
```

这些测试非常容易理解。因为被测试的函数是从数据库读取数据，所以我们的测试代码必须在执行步骤之前插入数据。我们在第 3 行使用工厂将数据插入数据库。使用工厂的众多好处之一是，它提供了一种简单且一致的方式将数据插入数据库，而无需依赖你自己的应用程序代码。

但需要特别注意的是，因为它没有使用你的应用程序代码，所以插入的数据不会经过你的 changeset 函数处理。如果数据规则存在于 changeset 逻辑中但未反映在数据库中，你需要确保你的工厂函数只返回有效数据。这就是测试读取函数的方法。

### 测试 Update

测试 update 是 create 和 read 函数测试的结合。让我们先看看我们要测试的函数：

```elixir
def update(%User{} = existing_user, update_params) do
  existing_user
  |> User.update_changeset(update_params)
  |> Repo.update()
end
```

你可以看到，与 `create/1` 类似，这个函数是对模式的 changeset 函数（在这种情况下是 `update_changeset/2`）和 `Repo.update/1` 调用的非常轻量级的包装。测试它将是类似的，但你需要插入一个现有的用户，以便由代码进行更新。让我们先编写成功测试：

```elixir
describe "update/2" do
  test "success: it updates database and returns the user" do
    existing_user = Factory.insert(:user)

    params =
      Factory.string_params_for(:user)
      |> Map.take(["first_name"])

    assert {:ok, returned_user} = Users.update(existing_user, params)

    user_from_db = Repo.get(User, returned_user.id)
    assert returned_user == user_from_db

    expected_user_data =
      existing_user
      |> Map.from_struct()
      |> Map.drop([:__meta__, :updated_at])
      |> Map.put(:first_name, params["first_name"])

    for {field, expected} <- expected_user_data do
      actual = Map.get(user_from_db, field)

      assert actual == expected,
             "Values did not match for field: #{field}\nexpected: #{inspect(expected)}\nactual: #{inspect(actual)}"
    end

    refute user_from_db.updated_at == existing_user.updated_at
    assert %DateTime{} = user_from_db.updated_at
  end
end
```

测试在第 3 行使用工厂插入一个用户。在第 5 行，测试创建一个参数映射以传入。它使用工厂提供数据以保持一致性，但随后使用 `Map.take/2` 只抓取一个键/值对。这是为了使测试尽可能简单且不太可能过时。如果测试更新模式上允许的每个字段，那么随着模式的任何更改，测试过时的可能性就更高。通过选择一个字段，且是一个不太可能更改的字段，这个测试将更容易保持最新。此外，对 `update_changeset/2` 的测试确实涵盖了哪些字段可以更新的逻辑，因此我们不需要在这个测试中做得非常全面。

我们的测试需要断言所有原始字段具有相同的值，除了 `:first_name`（已更新的字段）和 `:updated_at`（将单独处理）。为此，最简单的方法是构建一个包含预期键和值的映射，然后将其与从数据库中提取的值进行比较。有很多方法可以做到这一点，但我们选择从现有用户开始，因为它几乎包含了我们想要的所有数据。

在第 14 行，我们将该用户的数据转换为映射，然后更新更改的一个值。在第 17 行，测试丢弃了两个字段，这意味着它们不会被检查。`:updated_at` 被丢弃是因为它在两组数据之间不会相同，而且也不需要相同。`:__meta__` 被丢弃，尽管它在两组数据中是相同的，因为它是一个隐藏的 Ecto Schema 字段，不属于测试的关注点。测试专注于数据库中存在的数据。

在第 29 行，我们进行一个非常基本的断言，以确保 `:updated_at` 字段的值已更改，并且它仍然是正确形状的数据，一个 DateTime 结构体。这回到了我们在测试 `create/1` 时讨论的测试时间戳。我们在保持高覆盖率和减少断言的工作和维护之间取得平衡。

接下来让我们添加错误测试。在你的成功测试下方，在同一个 `update/2` describe 块中添加一个如下所示的测试：

```elixir
test "error: returns an error tuple when user can't be updated" do
  existing_user = Factory.insert(:user)
  bad_params = %{"first_name" => DateTime.utc_now()}

  assert {:error, %Changeset{}} = Users.update(existing_user, bad_params)

  assert existing_user == Repo.get(User, existing_user.id)
end
```

这个测试非常容易理解。在第 3 行，它创建了一个无法转换的参数。这与我们在辅助函数 `invalid_params/1` 中的逻辑相同，该函数通过我们的 SchemaCase 文件在模式测试中调用。这个测试没有使用相同的 case 模板。如果你发现自己经常在查询测试中做这种事情，它可能是 DataCase 或工厂中一个函数的合适候选者，因为它专注于数据。

测试失败的更新（如本测试所做的）时一个常见的错误是忘记检查数据库中的数据是否未更改。考虑到 `Users.update/2` 中的逻辑非常少，任何更改的可能性都非常小，但这对我们来说几乎不费吹灰之力，并且它内置了防止回归的安全性。第 7 行显示了一个单行断言和对数据库的调用，以增加这种安全性。

我们已经涵盖了测试更新函数的主要要点。让我们以测试删除用户的逻辑来结束。

### 测试 Delete

我们的最后一个函数 `delete/1` 很容易测试，因为代码是直接传递给 `Repo.delete/1` 的。让我们看看这个函数：

```elixir
def delete(%User{} = user) do
  Repo.delete(user)
end
```

我们将只测试这个函数的成功路径，因为错误极其不可能发生。此外，编写一个可以强制删除出错的测试很复杂，并且需要仅为测试而重构我们的代码。在这种情况下，回报并不值得。当情况如此时，我们通常让我们的应用程序

## 总结

在本章中，我们介绍了基本的 CRUD 功能及其测试方法。我们探讨了如何使用一个通用的设置源——工厂。我们还学习了如何对返回值和数据库中的数据进行彻底的断言。虽然没有两个应用程序的功能会完全相同，但这些示例为你奠定了基础，你可以在此基础上构建，以确保你的查询被测试所覆盖。

在[第 4 章，测试 Ecto 模式，第 101 页](#)和本章之间，我们讨论了在测试 Ecto 代码时应牢记的主要关注点。随着你构建更大、更复杂的查询代码，你只需记住，你的测试需要同时覆盖返回值和副作用。未能检查副作用（数据库中的变化）是我们最常见的错误之一，也是测试查询代码最重要的部分。

在下一章中，我们将转向测试 Phoenix 应用程序，基于我们在这里和前面章节中阐述的所有概念进行构建。

# 第 6 章
## 测试 Phoenix

虽然 Elixir 足够灵活，可以以无数种方式使用，但大多数编写 Elixir 的人最终都会在某个时候使用 Phoenix 框架编写应用程序。该框架提供了大量工具，可以相对轻松快速地构建 Web 服务器。然而，Phoenix 在 Web 框架中是罕见的，因为它对你的应用程序架构或文件结构没有强烈的意见。它提供了一种标准化的方式来定义各种 Web 接口并将其连接到应用程序代码。本章将介绍测试 Phoenix 应用程序的不同方法，重点是通过 Web 和 WebSocket 接口对应用程序进行整体测试。

虽然我们将介绍测试 Phoenix 特定的模式，但理解以下这一点非常重要：在很大程度上，测试 Phoenix 应用程序将使用我们在前面章节中已经涵盖的所有内容：单元测试、集成测试、OTP 测试和 Ecto 测试（它们实际上是单元测试和集成测试的特定变体）。我们不会在这里重复这些概念。因此，本章并非完全独立。如果你不熟悉测试的基础知识，本章不会有太大帮助。相反，我们强烈建议你先阅读前面的章节，以便熟悉单元测试、集成测试、OTP 测试和 Ecto 测试的基础知识。

### Phoenix 在你应用程序中的角色

我们通常认为的 Phoenix 框架实际上是多个库的组合：Ranch、¹ Cowboy、² Plug、³ Phoenix、⁴ 和 Ecto。⁵ 这种组合提供了大量工具，可以相当轻松地启动 Web 服务器应用程序，借鉴了许多其他框架的历史，但它非常努力地不去驱动你的应用程序设计。这最终意味着一个标准的 Phoenix 应用程序可以分为两个主要部分：传入的 Web 接口部分（包括 Ranch、Cowboy、Plug 和 Phoenix）和应用程序的其余部分（主要是 Elixir 和 Ecto 代码）。在 Phoenix 术语中，这就是 YourAppWeb 和 YourApp。虽然 Phoenix 的生成器和文档鼓励用户使用上下文的概念来组织他们的非 Web 代码，但事实是你可以按照自己的意愿编写和组织应用程序。因此，测试应用程序的业务逻辑与 Phoenix 没有任何特定关系。它看起来会像任何 Mix 应用程序中的单元测试和集成测试。

Phoenix 允许用户通过几种不同的方式与其交互：服务器渲染的 HTML、基于 JSON 的端点和 Phoenix Channels（Web 套接字）。一个新的库 Phoenix LiveView 结合了服务器渲染的 HTML 和 Web 套接字的元素，以提供交互式客户端。它不在 Phoenix 核心中，因此我们不会在本书中介绍它。如果你想了解更多关于它的信息以及如何测试它，请查看 [Programming Phoenix LiveView [TD21]](https://pragprog.com/titles/liveview/programming-phoenix-liveview/)。

作为测试这些接口的一部分，我们还将涉及测试路由、插件和视图。使用互联网调用其他服务的代码不包括在内。该主题在集成测试中涵盖，这些代码通常位于应用程序的非 Web 部分。

测试每种接口之间有很多重叠之处。为了避免非常重复的示例，如果没有其他注意事项，我们将跳过已经涵盖的内容。例如，如果我们在测试 JSON API 时涵盖了测试插件，那么在测试服务器渲染的 HTML 端点时，我们将不再涵盖插件。

### 插件

Phoenix 库对任何想要编写基于 Elixir 的 Web 应用程序的人来说都极大地提高了生产力，但了解它在很大程度上归功于另一个库 Plug 是有用的。Plug 是一个基本的规范和工具集，允许用户创建可组合的 Web 应用程序。在本章中，我们将提到“插件”作为你可能在应用程序中使用的中间件的参考。此外，Plug 库提供了一些我们将需要的测试工具。不过不用担心：因为 Plug 是 Phoenix 框架的依赖项，如果你在基于 Phoenix 的应用程序中工作，你已经可以使用 Plug 及其测试工具。我们将任何符合 Plug 定义的接口的模块（无论是 Phoenix 提供的还是自定义编写的）称为插件。

### 如何使用提供的应用程序

随本书一起，我们提供了一个名为 NotSkull 的应用程序，它将作为本章和下一章大部分内容的代码示例。NotSkull 是一个完整的应用程序，包含测试。

你在学习本章时编写的测试都将放在新文件中。如果你遇到困难，你会发现一个完整的测试文件，它与我们将让你创建的文件同名，但文件扩展名是 .bak.exs 而不是 .exs。

应用程序中的一些功能在接口类型之间是重复的。例如，有两个用户控制器：一个用于服务器渲染的 HTML，另一个用于基于 JSON 的 API。不过，功能并不完全相同，因为基于 JSON 的代码只是为了提供本书的示例而添加的。

与测试 Ecto 模式章节一样，示例代码提供了一个 Makefile 来帮助启动和运行你的数据库。需要注意的是，虽然应用程序代码和测试是好的，但数据库设置对于真实应用程序来说是不够的。使用比我们示例应用程序提供的更强大的安全实践非常重要。不要在真实应用程序中使用我们的数据库设置。

本章仅涵盖应用程序中编写的一小部分代码和测试，但该应用程序已使用本书中介绍的相同概念进行了测试。请随意将这些示例作为你自己测试的起点。

### 测试基于 JSON 的 API

我们将从测试基于 JSON 的 API 开始。这是 Phoenix 非常常见的用例，也是我们将测试的接口中最不复杂的。这将使我们能够专注于一些适用于我们将涵盖的所有接口类型的概念，而不会过于迷失在接口本身的细节中。

#### 控制器测试需要涵盖什么

我们努力使我们的控制器尽可能小，分支逻辑尽可能少。这实现了两个目标：它将我们的业务逻辑排除在应用程序的 Web 部分之外，并减少了测试用例的数量。

需要将控制器测试的数量控制在最低限度。控制器测试是我们最昂贵的测试之一（就运行时间而言），因为它们通常需要最多的设置。理想情况下，我们希望在保持应用程序覆盖范围的同时，尽可能减少这类测试的数量。

大多数控制器操作的逻辑可以通过两个测试来验证：一个正常路径测试和一个错误情况测试。虽然总会有例外，但这应该是你的初始目标。

除了测试操作本身的逻辑外，你可能还需要包含测试来验证某些插件是否包含在应用程序的调用栈中。在本节中，我们将测试一个基于 JSON 的端点，包括正常路径和错误情况，并测试某个插件的存在。

在我们开始编写测试之前，让我们先看看我们要测试的代码以及它如何融入应用程序。

#### 熟悉用户控制器

我们的应用程序是一个简单的游戏。它是经典游戏“骷髅与玫瑰”的简化版本。在我们的版本中，玩家轮流猜测其他玩家展示的是骷髅还是玫瑰。我们的重点从玩家在应用程序中注册为用户开始。用户随后可以创建新游戏或编辑自己的个人资料设置。虽然应用程序有用于用户注册和个人资料更新的 HTML 渲染控制器操作，但基于 JSON 的 API 提供了相同的功能。我们将重点测试编辑端点，这意味着我们的测试将从一个已注册的用户开始。让我们看看当用户访问更新端点以更改其个人资料时调用的控制器代码：

```
testing_phoenix/not_skull/lib/not_skull_web/controllers/json_api/user_controller.ex
Line 1
defmodule NotSkullWeb.JsonApi.UserController do
    @moduledoc false

    use NotSkullWeb, :controller

    alias NotSkull.Accounts

    def update(conn, params) do
      with {:ok, user} <- Accounts.get_user_by_id(params["id"]),
           {:ok, updated_user} <- Accounts.update_user(user, params) do
        conn
        |> put_status(200)
        |> json(user_map_from_struct(updated_user))
      else
        {:error, error_changeset} ->
          conn
          |> put_status(422)
          |> json(errors_from_changeset(error_changeset))
      end
    end

    defp user_map_from_struct(user) do
      user
      |> Map.from_struct()
      |> Map.drop([:__struct__, :__meta__])
    end

    defp errors_from_changeset(changeset) do
      serializable_errors =
        for {field, {message, _}} <- changeset.errors,
            do: %{"field" => to_string(field), "message" => message}

      %{errors: serializable_errors}
    end
```

文件的开头看起来像任何其他控制器文件。`update` 函数是一个标准的控制器操作，接受一个 `Plug.Conn` 和一个参数映射。第 9 行有一个双条件的 `with` 语句，如果成功，它将执行提供的代码块（第 11 行），如果出错，则执行错误处理（第 16 行）。

只有现有用户才能调用此端点。他们必须已登录，并且只能尝试编辑自己的信息。为了强制执行此操作，应用程序有一个最小化的 JSON Web Token (JWT) 实现。<sup>7</sup> 调用更新用户的端点将需要一个签名的 JWT，该 JWT 通过登录控制器登录获得。编码后的 JWT 包含用户的 ID，允许应用程序验证用户是否已登录。此解码和验证逻辑存在于一个自定义插件中（位于 `lib/not_skull_web/plugs/validate_jwt.ex`），这就是为什么在此文件中看不到它的原因。还有另一个插件确保 JWT 中的用户 ID 与路径中的用户 ID 匹配。

这两个插件都经过了单元测试，这是可能的，因为插件是纯函数式的。虽然我们不在本章中介绍插件的测试，但它们在应用程序中已经过测试。被测试的代码以及验证 JWT 的测试分别可以在 `lib/not_skull_web/plugs/validate_jwt.ex` 和 `test/not_skull_web/plugs/validate_jwt_test.exs` 中找到。被测试的代码可以在 `lib/not_skull_web/plugs/match_jwt_user_id.ex` 中找到，测试位于 `test/not_skull_web/plugs/match_jwt_user_id_test.exs`。除了需要符合插件回调的标准（插件必须有一个接受 `Plug.Conn` 和参数的 `call/2` 函数）之外，你可以看到测试的结构与任何纯函数式代码的测试一样，只关注返回值。

7. [https://jwt.io/](https://jwt.io/)

虽然我们不会花更多时间在插件的测试上，但我们需要编写测试以确保它们被用于此端点。在我们编写了一些围绕控制器本身逻辑的测试之后，我们可以学习如何测试插件的存在。

让我们开始编写测试。

#### 测试更新端点

在包含的仓库 `NotSkull` 中，在 `test/not_skull_web/controllers/json_api/user_controller_test.exs` 创建一个新的测试文件。我们在 `json_api` 下添加了嵌套，以避免与我们用于服务器渲染 HTML 端点的用户控制器测试冲突。

以下代码将为创建的文件添加基本结构和设置块：

```
testing_phoenix/not_skull/test/not_skull_web/controllers/json_api/user_controller_test.bak.exs
defmodule NotSkullWeb.JsonApi.UserControllerTest do
  use NotSkullWeb.ConnCase, async: false

  alias NotSkull.Accounts.User

  describe "PUT /api/users/:id" do
    setup context do
      {:ok, user} = Factory.insert(:user)

      conn_with_token =
        put_req_header(
          context.conn,
          "authorization",
          "Bearer " <> sign_jwt(user.id)
        )

      Map.merge(context, %{user: user, conn_with_token: conn_with_token})
    end
  end
end
```

当启动一个新的 Phoenix 项目时，生成器会创建几个不同的 ExUnit 测试用例。其中一个，`ConnCase`，或者在我们的应用中具体是 `NotSkull.ConnCase`，将被用作所有基于 HTTP 接口的测试用例。如第 2 行所示，它通过“使用”该模块被引入。这提供了许多辅助函数，使我们更容易构建和操作 `conn`，即 `Plug.Conn` 结构体。这些辅助函数是测试 Web 接口时的主要额外组件。此外，使用测试用例还会导入我们自己的自定义函数，这些函数定义在 `NotSkullWeb.ConnCase` 本身中。这允许我们创建在不同测试中需要多次使用的函数，并使它们在需要它们的测试中可用。

传递给 `describe` 的字符串打破了我们使用函数名和元数的模式，因为作为控制器测试，练习将命中一个端点而不是调用特定函数。因此，我们根据 HTTP 操作和路径命名了 `describe` 块："PUT /api/users/:id"。

#### 利用 ConnCase

我们的测试将使用一个通用的设置块，因为它们大多数需要两样东西：数据库中存在一个用户，以及该用户的签名 JWT。最好在每个测试中默认设置你的设置，这样测试读起来就不必去别处查看。如果你有多个测试需要相同的设置，那么将这些公共代码移动到一个地方（在这种情况下是设置块）会很有用。JWT 作为头部包含在 Conn 中，如第 10 行所示。实际的 JWT 是由 `NotSkullWeb.ConnCase` 中定义的函数创建的（在第 14 行调用），因为我们需要与另一个控制器测试文件（用于登录控制器）共享其部分逻辑。虽然深入了解 JWT 的创建过程不是特别有帮助，但在这些测试中使用 `put_req_header`（第 11 行）向请求头添加内容是非常常见的做法。该函数来自 `Plug.Conn`，并通过 `NotSkullWeb.ConnCase` 导入。

与我们在前面章节中编写的大多数测试不同，我们的设置块接受一个 `context`。这个上下文来自测试用例。生成的文件有一个如下所示的函数：

```
elixir
testing_phoenix/not_skull/test/support/conn_case.ex
Line 1 setup tags do
-   Mox.verify_on_exit!()
-   
-   :ok = Ecto.Adapters.SQL.Sandbox.checkout(NotSkull.Repo)
-   
5  unless tags[:async] do
-     Ecto.Adapters.SQL.Sandbox.mode(NotSkull.Repo, {:shared, self()})
-   end
-   
10 {:ok, conn: Phoenix.ConnTest.build_conn()}
- end
```

第一个值得注意的行为是它将沙箱模式设置为 `:shared`（第 7 行）。此设置很重要，因为它影响你的测试运行方式。共享模式允许任何进程访问相同的数据库事务，其行为类似于在生产环境中运行的数据库。我们的接口（API）测试属于集成测试类型，很可能多个进程会需要访问相同的数据，例如我们在数据库中预置的用户。你会注意到设置模式的代码行被一个条件（`unless`）包裹着。还记得测试文件中 `use` 行的 `async: false` 吗？这段代码会评估传给 `async` 的值。这个 `unless` 块使得任何使用 `NotSkullWeb.ConnCase` 的测试都会默认将沙箱模式设置为共享模式，除非被 `async: true` 覆盖。我们在测试文件中添加了 `async: false`，因为显式声明总是好的。

该函数中还调用了 Mox 库（第 2 行），我们在[第 2 章 集成与端到端测试，第 35 页](#)中讨论过。这是一个很好的提醒：测试用例中的 setup 块会被所有使用该文件的测试共享（除非被特别覆盖）。在这种情况下，将 Mox 设置为特定模式不会影响不使用 Mox 的测试，因此虽然它与我们正在查看的测试无关，但放在那里也没有问题。

setup 块返回一个新的 `Plug.Conn`，因为假定所有使用该文件的测试都需要它。

#### 定义错误测试

通常成功测试会放在错误测试之前，但这并不意味着你必须按那个顺序编写它们。在我们的例子中，我们将从这个端点最简单的测试开始：我们的错误测试。

在你已经创建的 `describe` 块内添加以下测试：

```elixir
testing_phoenix/not_skull/test/not_skull_web/controllers/json_api/user_controller_test.bak.exs
test "error: does not update, returns errors when given invalid attributes",
     %{
       conn_with_token: conn_with_token,
       user: existing_user
     } do
  conn =
    put(conn_with_token, "/api/users/#{existing_user.id}", %{name: ""})

  assert body = json_response(conn, 422)

  user_from_db = Repo.get(User, existing_user.id)
  assert user_from_db == existing_user

  actual_errors = body["errors"]
  refute Enum.empty?(actual_errors)

  expected_error_keys = ["field", "message"]

  for error <- actual_errors do
    assert_unordered_lists_are_equal(
      actual: Map.keys(error),
      expected: expected_error_keys
    )
  end
end
```

如前所述，测试从 setup 块接收一个上下文，在本例中，它提供了一个用户和一个包含该用户 JWT 头的 `Plug.Conn`（第 3 行）。因为 setup 在测试之前完成，所以测试主体的第一行就是调用执行操作（第 7 行）。它使用了 `put/3` 函数，该函数通过“使用” `NotSkullWeb.ConnCase` 从 `Phoenix.ConnTest` 导入。每种 HTTP 动作类型都有类似的函数可用，我们稍后会使用其中一些。在这个例子中，该函数接受一个 `Plug.Conn`（我们传递的是带有 JWT 的那个）、端点的路径和一个 PUT 请求体。所有这些函数的返回值都是一个更新后的 `Plug.Conn`，其中包含响应数据。

第 9 行使用 `json_response/2` 做了两件事：它检查返回的 `Plug.Conn` 上的 HTTP 状态码是否与作为第二个参数传递的代码匹配（我们期望这里是 422）。如果这些值匹配，它会将 `Plug.Conn` 的 body 字段从 JSON 解析为 Elixir 映射。虽然通常同时做两件事，尤其是像断言和转换这样不相关的两件事，并不是个好习惯，但这个函数已经存在多年，从未引起过任何问题。当它失败时，它提供的错误信息会清楚地表明是因为状态码失败，还是因为无法将 body 解析为 JSON。

测试的其余部分相当直接。它检查由于这是一个错误情况，数据库中的数据没有因为 HTTP 调用而改变（第 12 行）。这是一个在错误测试中经常被忽视但必须存在的断言。因为输入无效，所以数据库中不应该有任何更改。这是在返回值断言之上的额外检查。与大多数单元测试不同，端点测试本质上是集成测试，几乎总是包含对被测代码返回值的断言*以及*对其副作用的断言。

说到返回值，测试还验证了响应体包含具有 "field" 和 "message" 键的错误映射（第 19 行）。测试并不检查特定的错误，只检查它们的结构是否正确。我们已经编写了测试来确保从数据库代码返回正确的错误。这个测试只关注控制器，确保它调用了正确的代码并能正确处理错误。由于我们的应用程序标准化了错误处理方式，我们只需要一个相对通用的测试来确认我们的控制器能正确处理任何错误。

我们将再添加三个测试，但不会像刚才那样深入探讨每个测试中发生的事情，因为它们建立在我们刚刚编写的基本结构之上。

#### 测试正常路径

我们的下一个测试将是正常路径。在同一个 `describe` 块中，添加这个测试，最好放在我们刚刚回顾的错误测试之前：

```elixir
testing_phoenix/not_skull/test/not_skull_web/controllers/json_api/user_controller_test.bak.exs
test "success: updates db returns record with good params", %{
  conn_with_token: conn_with_token,
  user: existing_user
} do
  new_name = "#{existing_user.name}-updated"

  conn =
    put(conn_with_token, "/api/users/#{existing_user.id}", %{
      name: new_name
    })

  assert parsed_return = json_response(conn, 200)

  user_from_db = Repo.get(User, existing_user.id)

  assert_values_for(
    expected: %{existing_user | name: new_name},
    actual: user_from_db,
    fields: fields_for(User) -- [:updated_at]
  )

  assert DateTime.to_unix(user_from_db.updated_at, :microsecond) >
         DateTime.to_unix(existing_user.updated_at, :microsecond)

  # checking that the updated record is what is returned from endpoint
  assert_values_for(
    expected: user_from_db,
    actual: {parsed_return, :string_keys},
    fields: fields_for(User),
    opts: [convert_dates: true]
  )
end
```

这个测试的结构与我们之前编写的错误测试非常相似。共同点如下：

- 它接受一个包含有效 JWT 的 `Plug.Conn` 的上下文。
- 它使用 `put/3`（Phoenix 库的一个辅助函数）调用端点。
- 它使用 `json_response/2` 来断言 HTTP 响应码并反序列化 JSON 响应。
- 它对返回值进行断言。
- 它对副作用进行断言。

在这种情况下，它与错误情况的区别在于断言。因为这是一个正常路径测试，我们应该看到 HTTP 响应码是 200。返回值应该是更新后记录的序列化版本。

这里的返回值和副作用的断言是密切相关的。假设被测代码工作正常，返回值应该与数据库行中的信息相同：更新后的用户。我们还想断言返回值是原始记录更新了新参数后的结果，在本例中只是新名称。但重要的是要确定只有通过端点传递的值发生了变化。为了断言返回值和数据库中的数据（副作用）的值都正确，我们将使用一个名为 `assert_values_for/1` 的自定义辅助函数。

##### 我们的自定义测试辅助函数

辅助函数的所有代码都在 `code/testing_phoenix/not_skull/test/support/assertion_helpers.ex` 中提供，你可以通过 `use NotSkullWeb.ConnCase` 在你正在编写的测试中访问它。在这里讨论它*做什么*以及*为什么*这样做比讨论*如何*做更有用。该函数接受两个实现了 `Enumerable` 的数据。它还接受一个要检查的字段名列表。假设使用基于原子的键，但也允许使用字符串键的选项，它会迭代并检查每个命名的字段在*预期*数据和*实际*数据中是否具有相同的值。它还接受一个选项，用于在 Elixir `DateTime` 结构体和 ISO 8601 字符串之间转换。这个函数的*原因*很简单：大多数工程师不会在测试中显式测试所有可用的数据，因为对每个字段编写断言很繁琐。通过创建一个易于使用、易于理解、全面的辅助函数，我们试图消除这种坏习惯。

`assert_values_for/1` 的第一次使用是在第 16 行，我们将预期值定义为现有用户的值更新了新名称（来自执行调用中传递的参数）。第二个辅助函数 `fields_for/1` 在第 19 行使用。它返回你传递给它的任何内容的所有字段列表。在我们的例子中，我们传递的是 User 结构体。因为它是一个列表，我们可以使用 Elixir 底层列表减法 `Kernel.-/2` 轻松移除任何我们想跳过的字段。在我们的例子中，我们从要检查的值列表中移除了 `:updated_at`，因为它将会改变，而我们无法从测试内部得知新值。我们已经测试了足够多的字段，确信我们的代码在底层调用了正确的函数。然而，由于我们强调彻底性，我们在第22行添加了最后一个断言来覆盖`:updated_at`。我们的代码调用的是经过充分测试的代码，因此这个断言可以被视为可选的。

我们在第26行第二次使用了`assert_values_for/1`，用于检查响应中的数据。通过已经断言数据库中的数据是正确的，我们现在可以将其视为预期数据。由于返回的数据和数据库中的数据来源相同，除了因序列化为JSON而导致的格式变化（键和日期时间将是字符串）外，它们应该具有相同的值。`assert_values_for/1`提供了选项，这样我们就不需要在测试中进行任何转换——辅助函数可以处理它们。

我们的测试现在已经检查了与此场景相关的所有值。控制器代码将参数发送到正确的位置，引起正确的副作用，并且它按预期渲染了所有数据。我们已经完成了一个快乐路径测试，并测试了我们的控制器正确处理错误。这构成了您希望在应用程序的任何接口上实现的最低基本覆盖。不过，如前所述，当命中更新端点时，应该调用两个插件。让我们看看如何测试这些调用是否发生。

#### 测试插件的存在性

虽然您编写的任何基本插件都应该进行单元测试，但我们需要在测试套件中添加测试，以断言它们在包含它们的管道中的每个端点上都被调用。虽然每个插件都不同，但在我们的用例中，两者都在调用栈中控制器之前运行。我们编写的现有快乐路径测试涵盖了正确的情况。我们只需要测试不正确的情况。这意味着测试多个端点是否存在相同的插件将开始显得有些重复，因为设置（如果存在）和断言几乎相同。通常只有端点会改变。我们将添加两个测试来断言我们的两个插件的存在。

在路由器（`code/testing_phoenix/not_skull/lib/not_skull_web/router.ex`）中，我们的更新端点位于一个包含我们两个自定义插件的管道中：`ValidateJWT`和`MatchJWTUserId`。让我们逐一查看，了解它的作用，然后添加一个测试以确保它存在。

第一个插件`ValidateJWT`解码JWT并确保其有效。如果有效，插件从JWT中获取用户ID并将其添加到传入的参数中。如果插件未检测到有效的JWT，它会中断调用栈，返回HTTP状态码401（“未认证”）和一个包含描述性错误的简单JSON响应。

在同一个describe块“PUT /api/users/:id”中，在您的错误测试之后添加以下新测试：

```elixir
# testing_phoenix/not_skull/test/not_skull_web/controllers/json_api/user_controller_test.bak.exs
test "auth error: returns 401 when valid jwt isn't in headers", %{
  conn: conn,
  user: existing_user
} do
  conn =
    put(conn, "/api/users/#{existing_user.id}", %{
      name: "#{existing_user.name}-updated"
    })

  assert body = json_response(conn, 401)

  assert %{
    "errors" => [
      %{"message" => "Invalid token.", "field" => "token"}
    ]
  } == body

  user_from_db = Repo.get(User, existing_user.id)

  assert_values_for(
    expected: existing_user,
    actual: user_from_db,
    fields: fields_for(User)
  )
end
```

我们已经在setup中有代码确保我们有一个正确签名的JWT；但在这种情况下，我们不希望这样，因此我们的测试使用了NotSkullWeb.ConnCase中setup块提供的原始Plug.Conn。您可以看到它在第2行从上下文中获取了它。添加一个带有错误编码JWT的头部也是可以的。两者在我们的插件中解码时结果相同。我们选择了工作量稍少的选项。

这个练习看起来像本describe块中其余测试的练习步骤，如第6行所示。我们使用了一组有效的参数，因为即使这些数据不应该到达底层的更新和变更集功能，我们的测试将我们的代码视为黑盒。因此，实现可能会改变，但我们需要我们的测试锁定外部行为。在这种情况下，如果JWT无效，我们不仅应该得到错误响应（我们已经测试过），而且数据库中的数据也不应该被更改。我们稍后将处理那个断言。

我们的测试断言响应体是正确格式化的错误，如您在第12行所见。在之前测试错误时，我们特意不假设我们知道所有错误，而只是确保我们期望的错误存在。这需要列表推导式和一些关于匹配的工作。在这种情况下，我们测试的是一个插件，该插件应该只在它之前执行的所有代码成功时才运行。如果前面的代码失败，则不应运行其他代码。因此，错误是唯一应该存在的，所以我们可以通过与整个响应体进行比较来走捷径。

这个测试的最后一部分相当标准。由于调用未通过认证，因此不应该有任何副作用。正如我们在前几段提到的，我们需要确保数据库中的数据没有改变。在第18行，我们从数据库中获取行，然后使用`assert_values_for/1`确保它与调用前的记录（绑定到变量`existing_user`的数据）相同。

我们的插件测试调用预期具有该插件的端点。它故意使插件中的检查失败，中断调用栈并强制返回值。然后测试对返回值和数据库中的数据（检查副作用）进行断言。这与我们对同一端点的其他测试非常相似。

我们对该端点的最后一个测试是我们的第二个插件测试。这次，它是一个基本插件，用于确保发出请求的用户与正在更新其记录的用户相同。打开同一个测试文件（`test/not_skull_web/controllers/json_api/user_controller_test.exs`），在同一个describe块（“PUT /api/users/:id”）的底部添加这最后一个测试：

```elixir
# testing_phoenix/not_skull/test/not_skull_web/controllers/json_api/user_controller_test.bak.exs
test "auth error: returns 403 when path and jwt user ids don't match",
  %{conn_with_token: conn_with_token,
   user: existing_user
  } do
  conn =
    put(conn_with_token, "/api/users/#{Factory.uuid()}", %{
      name: "#{existing_user.name}-updated"
    })

  assert body = json_response(conn, 403)

  assert %{"errors" => [
    %{
      "message" => "You are not authorized for that action.",
      "field" => "token"
    }
  ]
  } == body

  user_from_db = Repo.get(User, existing_user.id)

  assert_values_for(
    expected: existing_user,
    actual: user_from_db,
    fields: fields_for(User)
  )
end
end
end
```

测试本身的结构与我们的其他插件测试类似。不同之处在于它使用了带有有效令牌（JWT）的Plug.Conn，并且URL中的用户ID与令牌中编码的不同。断言类似，检查状态码（这次是403），检查响应体中的错误，最后断言没有副作用。

通过运行这些测试，我们已经为其他类型的应用程序接口的测试奠定了基本结构，这些结构将被使用或构建。接下来让我们看看服务器渲染的HTML端点。

## 测试服务器渲染的HTML应用程序

测试服务器渲染的HTML端点与测试JSON端点非常相似，但响应是HTML文档而不是JSON。我们将为处理服务器渲染HTML端点的用户控制器编写测试。让我们首先看看我们将要测试的控制器代码：

```elixir
# testing_phoenix/not_skull/lib/not_skull_web/controllers/user_controller.ex
defmodule NotSkullWeb.UserController do
  use NotSkullWeb, :controller

  alias NotSkull.Accounts
  alias NotSkull.Accounts.User
  alias NotSkull.ExternalServices.Email

  def new(conn, _params) do
    user = User.create_changeset(%{})
    render(conn, "new.html", changeset: user)
  end

  def create(conn, %{"user" => user_params}) do
    case Accounts.create_user(user_params) do
      {:ok, user} ->
        Email.send_welcome(user)
```

#### 测试新功能

首先，在提供的应用程序中，创建一个新的测试文件 `test/not_skull_web/controllers/user_controller_test.exs`，并添加以下文件结构：

```elixir
defmodule NotSkullWeb.UserControllerTest do
  use NotSkullWeb.ConnCase, async: false

  alias NotSkull.Accounts.User
end
```

这段代码看起来应该与我们测试 JSON API 端点的版本非常相似。我们使用完全相同的测试用例 `NotSkullWeb.ConnCase`，并为 `NotSkull.Accounts.User` 设置别名。我们没有包含任何设置，因为我们要测试的第一个端点（用于渲染表单）不需要设置。此外，由于控制器或其调用的代码中没有分支逻辑，我们只需要一个正常路径测试。在你的文件中，添加这个 `describe` 块和测试：

```elixir
describe "GET /users/new" do
  test "success: it renders the form", %{conn: conn} do
    conn = get(conn, Routes.user_path(conn, :new))

    assert response = html_response(conn, 200)

    assert response =~ "Create a new account"
  end
end
```

这与我们的 JSON API 端点测试有很多共同点。第 1 行显示我们使用 HTTP 动作和 URL 路径来描述测试块。我们在第 2 行从测试上下文中接收 `Plug.Conn`。第 3 行有一个值得提及的不同之处。我们没有向控制器测试的辅助函数 `get/2` 传递一个路径，而是传递了 `Routes.user_path(conn, :new)` 的结果。这个辅助函数由 Phoenix 框架提供。你可以选择是否使用它而不是直接使用路径。当路径发生微小变化时，使用它可以使维护更容易一些，但它会在调用哪个端点方面留下一定程度的模糊性。如果你没有特别偏好，可以像我们在 JSON API 测试中那样使用路径，而不是使用辅助函数。

第 5 行显示我们使用了一个略有不同的辅助函数 `html_response/2`，它由 Phoenix 提供，就像 `json_response/2` 一样。它们的工作方式非常相似，首先断言 HTTP 状态码；但这个函数返回的是原始 HTML 字符串，而不是解码后的 Elixir 映射。这引出了我们最后的断言，在第 7 行，它使用模糊匹配操作符 `Kernel.=~/2` 来确保字符串 "Create a new account" 存在于 HTML 响应中。这个测试假设如果那个确切的字符串在 HTML 中，那么整个表单一定已经被返回了。考虑到我们在本书的大部分内容中都鼓励非常全面的测试覆盖，这可能感觉有点轻量。确实如此。Phoenix 开箱即用时，并没有提供验证整个 HTML 载荷的方法。

稍后，当我们介绍错误情况时，我们将提供一种更明确的方法，但现在是提醒你的好时机：即使你的测试设计良好且通过，你也应该在你的计算机上运行代码，并用自己的眼睛验证你的应用程序是否行为正确。在这种情况下，这意味着运行你的服务器 `mix phx.server`，并访问端点 `http://localhost:4000/users/new`。你应该能看到渲染的表单。即使我们已经在这个端点的各个方面都进行了测试，你也应该始终通过手动操作来确保你的代码按预期运行。

#### 测试创建的正常路径

现在我们已经介绍了测试新端点（渲染创建用户的表单），让我们来看看创建端点。这是由我们之前端点（new）渲染的表单所访问的端点。让我们再看一下代码，讨论我们需要测试什么：

```elixir
def create(conn, %{"user" => user_params}) do
  case Accounts.create_user(user_params) do
    {:ok, user} ->
      Email.send_welcome(user)

      conn
      |> put_session(:user_id, user.id)
      |> put_flash(:info, "Your account was created successfully!")
      |> redirect(to: Routes.user_path(conn, :show, user))

    {:error, %Ecto.Changeset{} = changeset} ->
      render(conn, "new.html", changeset: changeset)
  end
end
```

这个函数中存在分支逻辑，取决于 `Accounts.create_user(user_params)` 的成功与否。因此，我们知道我们至少需要两个测试：一个正常路径测试和一个错误测试。有四个我们之前没有测试过的新代码元素：发送电子邮件（作为副作用的外部调用）、在会话中设置值、设置 flash 消息以及重定向调用。让我们先编写正常路径测试，因为我们将在这里涵盖这些内容。打开你的测试文件，添加一个新的 `describe` 块和测试，如下所示：

```elixir
describe "POST /users" do
  test "success: creates user, redirects to show page when user is created",
       %{conn: conn} do
    params = Factory.atom_params(:user)

    expect_email_to(params.email)

    conn = post(conn, Routes.user_path(conn, :create), user: params)

    assert %{id: id} = redirected_params(conn)
    assert redirected_to(conn) == Routes.user_path(conn, :show, id)

    assert %{"user_id" => ^id} = get_session(conn)
    assert get_flash(conn, :info) =~ "success"

    user_from_db = Repo.get(User, id)

    fields_to_check = Map.keys(params) -- [:password]

    assert_values_for(
      expected: params,
      actual: user_from_db,
      fields: fields_to_check
    )

    assert user_from_db.password
  end
end
```

像我们之前的测试一样，这个测试从测试设置中继承了一个 `Plug.Conn`。在第 4 行，我们从工厂获取有效的参数。第 6 行调用了一个自定义辅助函数 `expect_email_to/1`，它设置了一个期望，即我们将尝试发送电子邮件。当我们完成这个测试的审查后，我们将回过头来查看该辅助函数的代码。目前，我们可以从名称中推断，它创建了一个期望，即一封电子邮件将被发送到我们参数中的地址。如果这没有发生，我们将期望测试失败。

在练习行之后，它使用了 Phoenix 提供的 `post/3` 与 `Routes.user_path/2` 结合，我们可以看到我们没有将响应解析为 HTML。这是因为，在用户创建成功时，控制器应该返回重定向而不是页面。我们需要新创建用户的 ID，以便我们可以确保重定向到预期的路径，并在数据库中找到该用户。Phoenix 提供了一个辅助函数 `redirected_params/1`，来给我们提供重定向中使用的参数。我们的测试在第 10 行使用该函数来获取该 ID。

现在我们知道新用户的 ID，我们可以断言服务器对成功创建的响应是重定向到 "show" 端点，如第 11 行所示。我们可以假设该端点本身也经过了测试，因此我们的测试可以仅限于控制器操作中创建用户的交互。

我们即将展示我们第一个，也可能是唯一一个违反我们在第 1 单元测试中讨论的测试黑盒原则的情况。应用程序中注册行为的一部分是在服务器会话中设置新用户的 ID，以便后续对 API 的调用无需每次调用都提供登录凭据即可使用该 ID。如果我们编写测试来演练通过多个 API 调用的整个流程，我们将利用会话，而后续调用在会话中没有设置该 ID 的情况下将会失败。但我们正在隔离地测试这个端点。我们仍然需要确保代码设置了该 ID。第 13 行确保我们从 `redirected_params/1` 获得的 ID 以键 "user_id" 设置在会话中。

因为响应是重定向，我们唯一需要检查的面向用户的元素是 flash 消息是否设置正确。第 14 行展示了如何使用 `get_flash/2` 从 flash 中检索特定键（在我们的例子中是 `:info`）的内容。然后我们断言该消息是我们预期的。

测试的最后一部分是验证副作用，即新用户的创建。我们使用 `assert_values_for/1` 来检查我们所有的参数（除了 `:password`）是否都进入了数据库。`:password` 的值不能直接检查，因为它不会是相同的值，而是哈希值。我们无法预测该值会是什么。但是，我们可以断言密码值已被设置。之后，我们可以确信我们的代码调用了预期的上下文函数，并且该上下文函数经过了充分的测试，我们不需要在控制器测试中编写更明确的断言。

#### 测试副作用——调用第三方服务

之前我们提到过，会查看一个用于断言邮件已发送的辅助函数。现在让我们来看看这段代码，它已经包含在示例应用中。该函数定义在 `NotSkullWeb.ConnCase` 中，名为 `expect_mail_to/1`。代码如下：

```elixir
def expect_email_to(expected_email_address) do
  Mox.expect(HttpClientMock, :request, fn method,
                                          url,
                                          _headers,
                                          json_body,
                                          _opts ->
    assert method == :post
    assert url == "https://api.sendgrid.com/v3/mail/send"
    decoded_body = Jason.decode!(json_body)
    assert %{
             "personalizations" => [
               %{
                 "to" => [
                   %{"email" => ^expected_email_address}
                 ]
               }
             ]
           } = decoded_body
  end)
end
```

如第2行所示，该函数是对一个预定义的 Mox 调用的封装。其名称足够具体，能让我们*知道*它在做什么，而无需关心*如何*实现。这很有用，因为在测试中使用一个描述性的函数调用，比在测试中直接放入整个 Mox 函数设置更具可读性。当然，这也使其可重用。

请注意，我们没有在传递给 `Mox.expect/3` 的匿名函数中固定参数。相反，我们在匿名函数内部进行断言。这是因为当需要匹配多个值时，固定值在失败时会抛出 `FunctionClauseError`，而该错误不会突出显示哪个值不匹配。将每个值放在单独的断言中，可以立即、清晰地反馈哪个值不正确。这并不意味着你不能在需要时固定值。你可以看到第16行，我们仍然可以在模式匹配中使用固定值，但这是在匿名函数内部进行的，而不是在函数头部。

我们的测试辅助函数确保了向客户发送邮件的细节都已具备，但它并未进一步断言邮件的具体内容。是否添加额外的断言，由你决定。发送邮件的模块需要单独进行单元测试。我们可以让辅助函数不那么通用，接收一个字符串参数并确保该字符串出现在邮件正文中。但我们选择不这样做，因为此测试只需确保邮件已发送，具体的测试留给单元测试。此外，你的应用发送的任何邮件都应进行手动测试，以确保其渲染正确。因此，在端点测试中进行更明确的断言是多余的。

#### 测试创建操作的错误场景

我们通过测试一个失败场景来完成对该端点和控制器动作的覆盖。在同一个 `describe` 块中，在我们之前的测试下方，添加以下内容：

```elixir
test "error: does not insert, redirects to 'new' page w/invalid attributes",
     %{
       conn: conn
     } do
  flunk_if_email_is_sent()

  expected_user_count = Repo.all(User) |> Enum.count()
  conn = post(conn, Routes.user_path(conn, :create), user: %{})

  assert html = html_response(conn, 200)

  parsed_html = Floki.parse_document!(html)
  for field <- ["name", "email", "password"] do
    # using <> so that the first #(indicating an id) is easy to read
    field_as_id = "#" <> "#{field}-error"
    span = Floki.find(parsed_html, field_as_id)
    assert Floki.text(span) == "can't be blank"
  end

  assert Repo.all(User) |> Enum.count() == expected_user_count,
         "There should have been no records inserted during this test."
end
```

该测试利用了一个新的自定义辅助函数 `flunk_if_email_is_sent/0`（第5行），该函数定义在 `NotSkull.ConnCase` 中，紧邻我们的其他辅助函数。和之前一样，我们将在讨论完这个测试的其余部分后再查看该代码。

由于我们的测试是一个失败场景，它需要确保没有新用户作为副作用被创建。在第7行，测试获取了执行前数据库中的用户数量。这使我们能够在测试结束时（第20行）断言数量没有变化。虽然这并非万无一失，但它让我们有相当高的信心认为没有任何变化。我们没有断言数量为零（由于沙箱环境，数量很可能为零），因为测试并不真正关心数据库中是否有数据，它只关心执行被测代码后没有*新*数据产生。这样，如果添加了新功能并更新了通用设置以包含为其他测试添加用户，我们的测试仍然会通过，并同样让我们确信没有添加新用户。这减少了测试套件所需的维护工作。寻找机会让你的测试易于维护总是值得的。

这个测试与我们的正常路径测试的一个很大区别是，我们使用了不同的方法来断言HTML中返回的值。在第13行，我们有一个列表推导，遍历注册表单中三个已知的字段名。因为我们的测试提交的是空参数，所以渲染的HTML应该包含关于每个字段为空的警告。在传递给列表推导的代码块中，我们使用了一个较新的库 Floki。⁸ Floki 让你能够搜索HTML中的特定选择器，在我们的三个例子中，分别是 `#name-error`、`#email-error` 和 `#password-error`。调用 `Floki.text/1` 并传递该元素将返回文本，如第17行所示，使我们能够对该值进行断言。

> **修改的样板代码**
>
> 当 Phoenix 生成一个新项目时，应用程序会生成一个 `ErrorHelpers` 模块，其中包含一个函数 `error_tag/2`，该函数间接创建表单错误的HTML。它通常不允许传入 CSS ID。我们的示例代码修改了该函数，允许传入一个可选的 ID。你可以在包含的应用程序文件 `not_skull/test/support/assertion_helpers.ex` 中看到修改后的函数 `error_tag/3`。这个函数是生成的，不属于 Phoenix 库的一部分，专门用于允许根据你的需求进行此类自定义。

使用 Floki，并确保我们的HTML结构良好且为页面的动态元素包含CSS ID，使我们能够非常具体地验证视图代码是否正常工作。我们现在可以确信，我们的应用程序不仅渲染了正确的视图，而且该视图中的信息也是正确的。我们有效地测试了端点的返回值。

让我们通过查看辅助函数 `flunk_if_email_is_sent/0` 来结束这次测试探索。与 `expect_mail_to/1` 类似，这个函数是对一些 Mox 功能的封装，如下所示：

```elixir
def flunk_if_email_is_sent do
  Mox.stub(HttpClientMock, :request, fn _, _, _, _, _ ->
    flunk("An email should not have been sent.")
  end)
end
```

如果在测试执行期间*任何*邮件因*任何*原因被发送，测试都将失败。我们选择使用 `Mox.stub/3` 而不是 `Mox.expect/4` 并设置零次调用的期望，因为这允许我们通过添加 ExUnit 的 `flunk/1` 来编写自定义的错误消息。这只是一个测试风格的偏好。使用另一种方式同样有效，但如果失败，错误消息会稍微模糊一些。

在这个测试中，我们通过使用 Floki 断言HTML中的动态信息，对端点的返回值进行了断言。我们的测试还覆盖了副作用，特别是没有创建新用户且没有发送邮件。我们可以确信我们的测试正在保护我们免受回归问题的影响。

通过这些例子，我们涵盖了针对服务器渲染HTML端点的控制器测试的特定关注点。你可能会遇到这里未涵盖的边缘情况。当遇到时，请记住将大部分分支逻辑移出控制器，放入可以单独测试的小文件中。这将使你能够将更大、更昂贵的测试（即控制器测试）的范围限制在必要的范围内。控制器测试应只专注于确保“你的线路没有接错”。换句话说，控制器测试确保你在单元测试中测试的所有代码作为一个整体应用程序能够正确交互。

Phoenix 库的核心还包含最后一个接口：Phoenix Channels。让我们看看如何测试它们。

### 测试 Phoenix Channels

Phoenix Channels 是对 Web 套接字的抽象，在某种程度上开放的传输协议之上添加了一定数量的框架代码。它们对如何使用 Web 套接字提供了足够的约定，使得入门更容易，并且有一个编写良好且支持充分的 Phoenix JavaScript 包，使得构建 JavaScript 客户端相对容易。⁹ 对我们来说幸运的是，Phoenix 还包含了大量的测试辅助工具（称为 `Phoenix.ChannelTest`，通过生成的 `ChannelCase` 模块引入），使得测试 Channels 代码也相当直接。

⁸ https://hex.pm/packages/floki
⁹ https://www.npmjs.com/package/phoenix

与基于 JSON 的 API 和服务器渲染的 HTML 不同，在这里多谈谈 Channels 的实际用例似乎很有用，这有助于为我们将要测试的代码设定背景。Phoenix Channels 通常与一个功能完备的前端 JavaScript 客户端结合使用。本书包含的应用程序使用了少量的 JavaScript 来修改服务器渲染的 HTML 视图。无论哪种场景，服务器端的 Channel 代码都是本书的关注点。我们不会专注于测试 JavaScript。

本节不会详尽展示测试 Phoenix Channel 代码的所有方法，但会涵盖足够内容，以清晰说明如何测试 Channels。同时，它还将深入探讨库中提供的、专门用于测试 Phoenix Channels 的测试工具的一些细微之处。

#### 测试 UserSocket

当生成一个 Phoenix 项目时，它会附带一个样板 UserSocket 模块。我们为 UserSocket 模块添加了一些认证代码，使其看起来像下面的代码：

```elixir
defmodule NotSkullWeb.UserSocket do
  use Phoenix.Socket
  alias NotSkull.{Accounts, JWTUtility}
  require Logger

  channel "lobby:*", NotSkullWeb.LobbyChannel

  @impl true
  def connect(%{"token" => token}, socket, _connect_info) do
    jwt = URI.decode_www_form(token)

    with {:ok, user_id} <- JWTUtility.user_id_from_jwt(jwt),
         {:ok, _valid_user} <- Accounts.get_user_by_id(user_id) do
      socket = assign(socket, :user_id, user_id)
      {:ok, socket}
    else
      something_else ->
        Logger.warn(inspect(something_else))
        :error
    end
  end

  def connect(_, _socket, _connect_info), do: :error

  @impl true
  def id(socket), do: "user_socket:#{socket.assigns.user_id}"
end
```

与样板代码相比，最大的变化在第 12、13 和 14 行。在第 12 行，我们验证 JWT 并获取关联的用户 ID。在第 13 行，我们确保该用户 ID 确实存在于我们系统的数据库中。你的认证选择可能不同，但重要的是确保你的用户套接字上有认证。如果这两个检查都成功，该函数将返回一个套接字，其中 JWT 中的用户 ID 已在 assigns 下的 :user_id 键中设置。

我们对正常路径的测试需要检查用户 ID 是否已添加到 assigns 以及套接字 ID 中，该 ID 由第 26 行的 id/1 函数确定。通常，我们不会在单个测试中涵盖两个公共函数的行为，但根据 Channels 的实现方式，我们必须在 connect/3 的测试中验证 ID 函数的行为，并且该函数在其他任何时间都不会被调用。由于此代码路径可能失败的两个地方，我们需要确保也为这两个代码路径编写了测试。

> **避免记录令牌**

这与测试无关，但如果你使用的是与我们示例代码中类似的模式，这一点很重要。JWT 认证令牌是作为查询参数传递的。即使你的应用程序使用加密协议，请求在服务器端被记录为未加密的情况也非常常见。确保你的日志不包含查询参数，因为记录未加密、未过期的 JWT 会在你的安全中打开一个漏洞。任何可以访问你的日志的人都可以冒充其 JWT 被记录的用户。

要开始测试此代码，请创建一个名为 test/not_skull_web/channels/user_socket_test.exs 的文件，包含以下测试结构：

```elixir
defmodule NotSkullWeb.UserSocketTest do
  use NotSkullWeb.ChannelCase
  alias NotSkullWeb.UserSocket

  describe "connect/3" do
    end
end
```

此文件的结构与我们所有其他测试类似。最值得注意的是第 2 行，我们使用了 NotSkullWeb.ChannelCase。这是一个新的测试用例，与我们的其他用例非常相似，但它导入了 Phoenix.ChannelTest，即我们之前提到的 Channel 特定工具。它还有一行 `@endpoint NotSkullWeb.Endpoint`，我们将在编写一些测试后讨论。添加你的第一个测试，一个正常路径，检查当使用有效 JWT 调用时是否返回套接字，方法是在 describe 块内添加以下代码：

```elixir
test "success: allows connection when passed a valid JWT for a real user" do
  {:ok, existing_user} = Factory.insert(:user)
  jwt = sign_jwt(existing_user.id)

  assert {:ok, socket} = connect(UserSocket, %{token: jwt})
  assert socket.assigns.user_id == existing_user.id
  assert socket.id == "user_socket:#{existing_user.id}"
end
```

此测试使用了 Phoenix.ChannelTest（通过我们的 ChannelCase 模块）提供的第一个测试辅助函数，即第 5 行的 Phoenix.ChannelTest.connect/3。重要的是要理解，这并不是直接调用我们被测模块上的 connect/3。调用该函数需要使用别名作为模块名，即 UserSocket.connect(UserSocket, %{token: jwt})。UserSocket.connect/3 没有任何可选参数，而 Phoenix.ChannelTest.connect/3 有，这就是我们的测试可以只传递两个参数调用它的原因。

这是测试 Channels 时一个值得注意的细微差别。应用程序生成时设置的样板代码在 ChannelCase 模块中包含一行 `@endpoint NotSkullWeb.Endpoint`。此行设置了一个模块属性，供 Phoenix.ChannelTest.connect/3 宏使用。你可以查看源代码以更好地理解其工作原理。¹⁰ 此宏接受套接字模块的名称（在我们的例子中是 NotSkullWeb.UserSocket）和参数。它调用 NotSkullWeb.UserSocket 中通过“使用” Phoenix.Socket 时由宏添加的函数，并最终调用我们在 NotSkullWeb.UserSocket 文件中定义的 connect/3 函数，传入测试中的参数和一个 Socket 结构体。主要要点是理解第 5 行对 connect/3 的调用实际上是对被测模块中 connect/3 函数的调用。

由于这是一个正常路径测试，代码的返回值将是一个包含 :ok 和 Socket 结构体的元组，我们将其称为 socket。被测代码没有副作用，所以现在需要做的是确保返回的套接字具有正确的信息。第一个断言是用户 ID 已放置在套接字的 assigns 中。这在第 6 行涵盖。正如我们之前提到的，我们的代码还会为套接字分配一个 ID。此 ID 是一个字符串，当用户需要发送定向消息而不是广播给订阅该频道的所有人时使用。

10. https://github.com/phoenixframework/phoenix/blob/c8883af5582a38496e4b7e45e05d3a4d759a6caa/lib/phoenix/test/channel_test.ex#L269

id/1 返回的字符串需要特定于 UserSocket，但也包含用户的 ID。我们在第 7 行的断言检查了这一点。这以一种迂回的方式检查了我们被测模块中的另一个公共函数 id/1，该函数与 connect/3 一样，是“使用” Phoenix.Socket 时所需实现的一部分。

我们的正常路径测试涵盖了传入有效参数时的返回值。现在我们需要为两种可能出错的方式编写错误测试。在同一个代码块内，添加以下测试：

```elixir
@tag capture_log: true
test "error: returns :error for an invalid JWT" do
  assert :error = connect(UserSocket, %{token: "bad_token"})
end
```

被测代码中的第一个检查是验证是否存在一个有效的 JWT。我们所有的测试需要做的就是为令牌传递一个已知的错误值。在我们的例子中，“bad_token”就足够了，并且从阅读测试中可以清楚地看出我们正在做什么导致失败。我们函数的契约是，在这种情况下，返回值应该只是原子 :error。我们的测试正在捕获日志，这样我们的测试输出就不会被代码中预期的日志所破坏。

对于包含无效用户 ID 的有效 JWT 的错误情况并不复杂多少。在同一个 describe 块内，添加这最后一个测试：

```elixir
@tag capture_log: true
test "error: returns :error if user doesn't exist" do
  jwt = sign_jwt(Factory.uuid())
  assert :error = connect(UserSocket, %{token: jwt})
end
```

此测试使用我们的 JWT 辅助函数创建一个有效的 JWT，其中包含一个错误的用户 ID。我们可以通过为此负载创建一个新的 UUID 来保证用户 ID 是错误的。它不可能存在于数据库中。就像之前的测试一样，我们能够在同一行中结合对 :error 返回的断言来执行被测代码。也像之前的测试一样，日志被捕获，因为我们预期代码会记录错误日志。

通过这三个测试，我们现在涵盖了调用 connect/3 时所有可能的代码路径。UserSocket 模块将用于连接到我们的服务器，用于我们确实拥有的 Channel（即 LobbyChannel），以及未来可能需要的任何其他 Channels。我们有了连接代码

#### 测试 Channel

我们在 NotSkull 示例应用中提供的 Phoenix Channel 示例 `LobbyChannel`，其功能相当有限。在测试它时，我们不会详尽展示如何使用 `Phoenix.ChannelTest` 中包含的所有测试宏，但我们会涵盖足够多的内容，以便你理解如何使用它们。让我们来看看这个文件：

```elixir
testing_phoenix/not_skull/lib/not_skull_web/channels/lobby_channel.ex

defmodule NotSkullWeb.LobbyChannel do
  use NotSkullWeb, :channel

  alias NotSkull.GameEngine.Game

  @impl true
  def join("lobby:lobby", _payload, socket) do
    {:ok, socket}
  end

  @spec broadcast_new_game(Game.t()) :: :ok | :error
  def broadcast_new_game(%Game{current_phase: :joining} = game) do
    NotSkullWeb.Endpoint.broadcast!("lobby:lobby", "new_game_created", %{
      game_id: game.id
    })
  end

  def broadcast_new_game(_) do
    :error
  end
end
```

这个文件只提供了两个函数：`join/3` 和 `broadcast_new_game/1`。`join/3` 位于第 7 行，是 Channel 框架要求的回调函数，它简单地返回一个 socket，前提是调用时传入了有效的参数。因此，我们将在测试的 setup 部分涵盖此功能。第 13 行是 `broadcast_new_game/1`，它会将一个包含新游戏 ID 的 map 广播给连接到该 Channel 的任何客户端。

`broadcast_new_game/1` 还有一个子句，如果传入的不是 `%Game{}` 结构体，或者游戏结构体的 `current_state` 值不是 `:joining`，则返回错误。我们需要一个正常路径测试，以及针对错误子句中每个状态的错误测试。在 `test/not_skull_web/channels/lobby_channel_test.exs` 创建一个新的测试文件，并填入以下测试代码：

```elixir
testing_phoenix/not_skull/test/not_skull_web/channels/lobby_channel_test.bak.exs
defmodule NotSkullWeb.LobbyChannelTest do
  use NotSkullWeb.ChannelCase
  alias NotSkullWeb.{LobbyChannel, UserSocket}

  describe "broadcast_new_game/1" do
    setup do
      user_id = Factory.uuid()

      {:ok, _, socket} =
        UserSocket
        |> socket("user_socket:#{user_id}", %{user_id: user_id})
        |> subscribe_and_join(LobbyChannel, "lobby:lobby")

      %{socket: socket}
    end
  end
end
```

典型的 Phoenix Channel 测试通常假设用户已经通过 `UserSocket` 中的代码连接到 websocket，并加入了被测试的 Phoenix Channel。`Phoenix.ChannelTest` 提供了两个测试函数，我们可以在 setup 块中使用它们来满足这些条件。

第一个测试函数是 `socket/3`，我们在第 11 行调用它。它接受三个参数：你想要连接的 socket 的模块名（在我们的例子中是 `UserSocket`）、单个 socket 应有的 ID，以及应在 assigns 中期望的值。后两个参数需要明确了解 `UserSocket` 代码的功能。传入的 ID 应与 `UserSocket.id/1` 生成的 ID 相同，而 assigns 需要与 `UserSocket.connect/3` 中放入的任何内容匹配。虽然这并不理想，但你会发现 `UserSocket` 代码通常变动很小。因此，在 setup 中设置这些值后，你很少需要再修改它们。

一旦 socket 创建完成，我们需要让该 socket 加入实际的 Phoenix Channel 本身，并订阅来自 Channel 的事件。第 12 行调用的 `subscribe_and_join/3` 函数正好提供了这种手段。它需要的参数是：由前一个函数 `socket/3` 创建的 socket、Phoenix Channel 的模块名（在我们的例子中是 `LobbyChannel`），以及被测试模块（`LobbyChannel`）的正确 `join/3` 函数的主题。我们之前提到过，我们不会直接测试 `join/3`，但它会在我们的 setup 中被覆盖。这是对测试函数构建方式的回应。如果你想在 `LobbyChannel.join/3` 中包含更多逻辑，最好为 `join/3` 创建一个 `describe` 块，并使用三个 `Phoenix.ChannelTest.join` 函数之一（根据需要选择不同的参数数量）作为你的执行步骤。在我们的例子中，该函数只有一种响应方式，因此专注于测试它会是过度测试。

理解调用此函数后“什么”被订阅到 Channel 很重要。当调用 `subscribe_and_join/3` 时，测试进程本身被订阅。这意味着来自 Channel 的消息将到达测试进程的邮箱。有一些测试辅助函数（我们即将描述）抽象了直接检查邮箱的需要，但了解幕后发生的事情很有用。

这引导我们为 Channel 中的另一个函数 `broadcast_new_game/1` 编写测试。在底层，此函数使用 `NotSkullWeb.Endpoint.broadcast!/3`，这是一个从 `Phoenix.Endpoint` 导入的函数。让我们在文件中的 setup 之后添加以下测试，并看看如何测试输出：

```elixir
test "success: returns :ok, sends broadcast when passed an open game" do
  open_game = Factory.struct_for(:game, %{current_phase: :joining})

  assert :ok = LobbyChannel.broadcast_new_game(open_game)

  assert_broadcast("new_game_created", broadcast_payload)
  assert broadcast_payload == %{game_id: open_game.id}

  assert Jason.encode!(broadcast_payload)
end
```

关于此测试，首先要注意的是第 1 行，它没有接受来自 setup 的测试上下文 `%{socket: socket}`。我们的测试实际上不需要 socket，因为测试进程本身已订阅到 Channel。setup 返回 socket 是为了在需要向应用程序添加更多功能（因此更多测试）时使用。

我们测试的函数从不访问数据库，因此我们传入的数据不需要存在于数据库中。在第 2 行，我们创建了一个新游戏，只传入了对测试函数重要的唯一覆盖项，即将游戏的 `current_phase` 设置为 `:joining`。然后我们在第 4 行执行该函数，断言返回值是 `:ok`，这恰好是 `NotSkullWeb.Endpoint.broadcast!/3` 的返回值。被测试的代码只是将该响应传递回测试代码。

被测试函数的主要行为不是返回值，而是一个副作用。然而，与我们需要测试替身来验证副作用发生的其他地方不同，这里的副作用是消息应该被发送到测试进程的邮箱。如果任何其他进程也订阅了相同的 Channel，它们也会收到广播。

在第 6 行，我们的测试调用了 `assert_broadcast/2`。该函数接受两个参数：预期的事件名称 `"new_game_created"` 和一个模式，我们传入了一个未绑定的变量。这里通常会固定一个模式，但我们想捕获整个 payload 以供后续断言。

我们在第 7 行确实断言了 payload 是我们所期望的。测试的最后一个断言需要一点理解。如你所知，测试进程直接订阅到 Channel。我们的测试旨在关注如果 JavaScript 客户端订阅到同一 Channel 时，客户端应用程序会进行的交互。该客户端的交互与我们的测试的交互之间存在功能差异。当调用 `socket/2` 辅助函数时，它创建了一个跳过真实连接过程的 socket，以提供便利。

如果你查看返回的 socket 中的数据，你会发现一个名为 `:serializer` 的键，其值为 `Phoenix.ChannelTest.NoopSerializer`。这个“无操作”序列化器不会以任何方式更改它发送给测试进程的值。如果我们的测试进程旨在表示在应用程序内运行的另一个 Elixir 进程，这将是很好的。但在我们的例子中，我们关注的是发送到 JavaScript 客户端的内容。JavaScript 客户端的 socket 会有不同的序列化器。在我们的应用程序中，它将是 JSON 序列化库 `jason`。测试工具不允许你覆盖此值，但测试中的一个额外步骤可以帮助我们确保在尝试运行应用程序时，这种差异不会给我们带来问题。

在第 9 行，我们试图找到最轻量级的方法来测试我们的应用程序不会出现问题，只需确保事件 payload *可以*被序列化。我们在序列化后停止测试值，因为我们应该对它们的外观有清晰的概念，并且我们不想测试 `jason` 库本身。当处理本身无法序列化为 JSON 的返回值（例如 Ecto schema 结构体）时，这个额外的步骤非常相关。这将有助于确保你的 Channel 中的代码在 Phoenix Channel 框架尝试序列化数据之前，处理了必要的数据转换。

从这个测试中得到的两个最重要的要点是：`assert_broadcast` 接受一个模式，以及你的 payload 不会被序列化。这些经验也适用于 `assert_push/3` 和 `assert_reply/4`，这是我们未涵盖的两个最常见的测试辅助函数。如果你记住这一点，它将有助于揭开 Phoenix Channel 测试的神秘面纱，并为健壮的测试覆盖奠定基础。

测试过程本身订阅了该通道，并且始终使用 `Phoenix.Channel-Test.NoopSerializer`。

## 总结

在本章中，我们介绍了如何测试控制器和 Phoenix 通道，它们是基于 Phoenix 的 Web 应用程序的接口。控制器测试用于提供基于 JSON 的 API 端点以及服务器渲染的 HTML 端点的应用程序。通道测试涵盖了通过 WebSocket 进行的交互。现在，你应该熟悉使用 Phoenix、Plug 和 ChannelTest 提供的最常用的测试辅助函数。你还应该理解确保测试覆盖返回值和副作用的方法及其原因。

在下一章中，我们将向你介绍基于属性的测试。我们将展示一些工具，这些工具将帮助你在代码输入最可能出现较大变化的地方锁定其行为。

# 第 7 章

## 基于属性的测试

即使是设计最完善的单元测试，也受限于你能想到并提供给代码的输入数量。你可以使用某种枚举包装器来测试，或者尝试找出边界情况，但你仍然受限于实际能输入的输入，通常会遗漏有问题的输入，因为，嗯，你从未想到过它们。

在本章中，你将学习一种新的测试技术，称为*基于属性的测试*。基于属性的测试通过生成随机输入来向代码提供数据，从而在测试中引入*随机性*。这增加了你对代码的信心，并可能通过生成奇怪的边界情况来发现恼人的错误。基于属性的测试还迫使你以不同的方式思考代码的可接受输入和属性，通常有助于设计和实现。

本章的目标是向你介绍基于属性的测试的基础知识，以及何时以及如何将其集成到你的测试套件中。你还将了解一个名为 `stream_data`¹ 的特定工具，这是一个相当常见的基于属性的测试框架，用于 Elixir，由本书的作者之一（Andrea）编写，但这里讨论的概念和想法适用于你在实践中能找到的大多数框架。

让我们以一个轶事开始本章，我们认为它捕捉到了基于属性的测试的力量和实用性。

1. https://github.com/whatyouhide/stream_data

### Elixir 标准库中的基于属性的测试实践

不久前，Elixir 语言仓库中有一个问题被提出，报告了 `String.replace/3`² 的一个问题。`String.replace/3` 是一个函数，它接受一个主题字符串、一个模式字符串和一个替换字符串。该函数的任务是在主题字符串中用替换字符串替换模式字符串。该问题报告说，当模式字符串（第二个参数）为空字符串 `""` 时，函数会失败。换句话说，在任何字符串中用其他内容替换空字符串都不起作用。很快有人指出，空字符串作为模式字符串的行为很难定义：一方面，你会认为空字符串不包含在任何字符串中，因此永远不应该替换它，下面的代码应该失败或返回未更改的主题字符串：

```
String.replace(any_string, "", "some other string")
```

另一方面，如果你尝试将空字符串用作模式字符串，同时也用作主题字符串呢？也就是说，如果你在空字符串中替换空字符串会怎样？

```
String.replace("", "", "x")
```

直观地说，你应该得到 `"x"`，对吧？为了结束这个讨论，Elixir 核心团队最终提出了 `String.replace/3` 的一个*属性*。一段代码的属性是无论给定什么输入都“成立”（保持为真）的东西。在这种情况下，`String.replace/3` 的一个属性可能是无论主题字符串和要替换的字符串是什么都为真的东西。忽略这里的 `check all` 语法，我们将在本章后面介绍，只关注语义。

```
check all subject <- string(:printable),
       replacement <- string(:printable) do
  assert String.replace(subject, subject, replacement) == replacement
end
```

该属性指出，*对于任何随机字符串*作为主题字符串，*对于任何随机字符串*作为替换字符串，如果你使用相同的字符串作为主题字符串和模式字符串，那么 `String.replace/3` 应该返回替换字符串。一旦运行测试来检查此属性，就发现空字符串使该属性不成立。由于 Elixir 团队确信 `String.replace/3` 应该具有此属性，这意味着 `String.replace/3` 的实现实际上是错误的。`String.replace/3` 被修复以处理空模式字符串的方式，使该属性成立。

```
iex> String.replace("ELIXIR", "", ".")
".E.L.I.X.I.R."

iex> String.replace("ELIXIR", "", "")
"ELIXIR"
```

这个关于替换字符串的故事只是现实世界中使用属性来驱动代码设计并验证其行为是否符合预期的一个例子。然而，它展示了在测试时从属性的角度思考代码并生成随机数据来验证这些属性的力量。在本章的其余部分，我们将学习更多关于基于属性的测试的技术和工具。我们将首先看看我们到目前为止编写的测试，以及从基于属性的测试的角度来看它们如何契合。

### 基于示例的测试

编写测试时，我们通常编写可以称为*基于示例*的测试。在本节中，我们将从提供给代码的输入的角度重新审视它们。我们将定义术语来识别基于示例的测试，这将有助于我们稍后将它们与基于属性的测试进行比较。

让我们从一个例子开始。假设我们想测试 `Enum.sort/1` 函数是否正确排序列表。我们可以将以下内容称为基于示例的测试，因为它通过给出几个它应该如何工作的示例来验证我们想要测试的代码（在这种情况下是 `Enum.sort/1`）是否有效：

```
property_based_testing/sorting/test/example_based_sort_test.exs
defmodule ExampleBasedSortTest do
  use ExUnit.Case

  test "Enum.sort/1 sorts lists" do
    assert Enum.sort([]) == []
    assert Enum.sort([1, 2, 3]) == [1, 2, 3]
    assert Enum.sort([2, 1, 3]) == [1, 2, 3]
  end
end
```

在这个例子中，我们验证了对空列表排序返回空列表，对有序列表排序保持不变，对无序列表排序返回该列表的排序版本。我们选择了三个我们认为能覆盖 `Enum.sort/1` 所有可能输入的代表性样本的示例。这很有效，但你可以看到还有很多其他输入我们可以测试，例如负数、包含重复项的列表等等。

有时，我们尝试测试更多输入，同时通过提取输入和相应的预期输出，然后在这些输入和输出上运行测试来简化测试：

```
property_based_testing/sorting/test/tabular_sort_test.exs
defmodule TabularSortTest do
  use ExUnit.Case

  test "Enum.sort/1 sorts lists" do
    inputs_and_outputs = [
      {[], []},
      {[1, 2, 3], [1, 2, 3]},
      {[2, 1, 3], [1, 2, 3]},
      {[2, 1, 2], [1, 2, 2]},
      {[0, -1, -2], [-2, -1, 0]}
    ]

    for {input, expected_output} <- inputs_and_outputs do
      assert Enum.sort(input) == expected_output
    end
  end
end
```

使用这种方法时，测试看起来像*断言表*。断言表是一个输入和输出的表格，测试断言在表格每一行的输入上运行代码会导致该行的输出。因此，基于示例的测试的另一个名称是*表格测试*。

这种测试有许多好处。首先，像这样的测试很容易编写，因为我们知道我们的代码是如何工作的，并且通常很容易为我们正在测试的代码想出输入。这些测试的另一个好处是，由于我们指定了所有输入，我们可以选择测试我们怀疑可能对代码有问题的边界情况。在我们简单的排序示例中，我们知道空列表是一个边界情况，因为它是一个特殊的列表，所以我们可以直接在每次运行测试时在它上面测试我们的代码。

然而，这些测试也有一些缺点。在每次测试运行时测试相同的已知输入意味着很难发现未知的边界情况，因为，嗯，它们是未知的。同时，很难发现我们的代码不支持或应该支持的输入，因为是我们自己在测试中编写示例。让我们看看如何改进这种情况。

### 引入随机性和基于属性的测试

我们可以通过在测试中引入一点混乱来解决基于示例的测试存在的一些问题。使用随机性生成输入将允许我们针对代码测试更广泛的输入，并可能创建触发边缘情况的输入。

在我们的排序示例中，我们真正想要测试的是 `Enum.sort/1` 的输出是输入的排序版本。对于任何随机输入，我们可以想到输出将始终保留的几个属性。例如，输出列表始终与输入列表具有相同的长度。另一个属性是输出列表始终是排序的，我们可以通过检查每个元素是否小于或等于后续元素来以相当直接的方式进行检查。既然我们已经想到了这些属性，我们可以改变我们的测试，生成随机列表并测试这些属性在代码输出上的表现，而不是检查输出*是什么*。让我们看看如何做到这一点：

```elixir
property_based_testing/sorting/test/randomized_sort_test.exs
defmodule RandomizedSortTest do
  use ExUnit.Case

  test "Enum.sort/1 sorts lists" do
    for _ <- 1..10 do
      random_list = random_list()
      sorted_list = Enum.sort(random_list)

      assert length(random_list) == length(sorted_list)
      assert sorted?(sorted_list)
    end
  end

  defp random_list do
    Stream.repeatedly(fn -> Enum.random(-100..100) end)
    |> Enum.take(_length = Enum.random(0..10))
  end

  defp sorted?([first, second | rest]),
    do: first <= second and sorted?([second | rest])

  defp sorted?(_other), do: true
end
```

`random_list/0` 函数创建一个包含 -100 到 100 之间随机数的无限流，然后使用 `Enum.take/2` 从流中选取随机数量的元素。我们从流中选取的元素数量就是随机列表的长度，我们将其保持在 0 到 10 个元素之间。`sorted?/1` 函数检查列表的前两个元素是否已排序，然后递归检查列表的其余部分，直到到达空列表或单元素列表，这些列表总是已排序的。在第 9 行，我们检查了第一个属性，即排序后的列表与输入列表具有相同数量的元素。在第 10 行，我们检查了第二个属性，即排序后的列表是已排序的。

这种测试方法有几个好处。最明显的一个是，它可能比基于示例的测试测试更多的输入。在我们的示例中，如果我们想将测试列表的数量更改为一百或一千，我们只需更改第 5 行范围的右端点即可。然而，除非输入是变化的，否则在许多输入上进行测试的有用性是有限的。

### 随机性的作用

这就是随机性发挥作用的地方。通过生成大量随机输入，我们希望能够覆盖代码可能输入的相当一部分，同时覆盖*各种多样*的输入。本质上，我们需要一个代表*输入空间*（即所有可能输入的集合）的良好输入样本。在我们的示例中，我们仍然只覆盖了输入空间（所有数字列表）的一小部分，但覆盖整个输入空间通常是不可行的。随机生成为我们提供了一个很好的折衷方案，特别是考虑到每次运行测试时，可能会生成不同的列表。生成随机元素也有助于我们发现未预料到的潜在边缘情况。

你可能会问自己，多少随机性是*足够的*，也就是说，你需要生成多少输入，或者需要运行这些测试多少次，才能确信它们覆盖了足够的输入空间。在许多情况下，输入空间是无限的或过于庞大而无法覆盖，但只有你自己知道根据具体用例应该推进到什么程度。

我们为 `Enum.sort/1` 编写的测试是一种称为*基于属性的测试*的示例。它们之所以这样称呼，是因为我们用来提出这种测试的方法：我们思考代码无论输入什么（只要输入有效）都保持的*属性*。

基于属性测试的好处不止于我们刚刚讨论的内容。提出有效的输入和属性是基于属性测试的重要组成部分，但它也是一个有用的设计工具。如果你必须清楚地写下代码的有效输入是什么，你最终可能会扩展或缩小有效输入的空间。相反，提出属性迫使你思考无论输入什么具体输入，代码应该做什么，这可能有助于代码的设计或实现。在列表排序示例中，功能很简单，因此很难看出基于属性测试的设计好处；但在更复杂的上下文中，思考这些事情可能是有用的。

基于属性测试很少像我们在示例中那样手工完成，因为有大量（适用于各种编程语言的）框架可以简化基于属性测试的实现。通常，基于属性测试框架提供强大的数据生成方式，以及一个用于验证属性与生成数据的基础设施。还有一个重要特性使得使用基于属性测试框架比自己编写基于随机性的测试具有明显优势：当发生故障时，框架会*简化*随机生成的输入，并且它们呈现的错误消息往往比你像我们那样手写带有随机数据的测试更容易理解和处理。

对于 Elixir，我们从现在开始将使用的基于属性测试框架叫做 stream_data。³

#### 为什么使用 stream_data？

Elixir 和 Erlang 生态系统通过成熟的库（如 Quviq 的 QuickCheck 和 PropEr 用于 Erlang，ᵃᵇ 以及 PropCheck、ᶜ Quixir、ᵈ 和 stream_data 用于 Elixir）对基于属性测试有良好的支持。

然而，我们倾向于 stream_data，因为 Andrea 编写了原始库，这意味着我们很了解它并且使用起来很顺手。无论如何，我们将要说明的基于属性测试概念适用于所有库。

我们觉得，即使其他基于属性测试框架已经可用，了解 stream_data 最初创建的背景也可能对读者有所帮助。一个原因是最初计划将 stream_data 包含在 Elixir 标准库中，这意味着必须从头开始编写一些东西以确保许可没有问题，并且 Elixir 核心团队能够维护代码。团队后来意识到 stream_data 作为一个库已经足够好，因此它最终没有进入 Elixir 本身。另一个原因是所有现有的基于属性测试框架只在基于属性测试的上下文中生成随机数据，而没有利用 Elixir 流使数据生成成为一个通用工具。

---

a. http://www.quviq.com/products/erlang-quickcheck/
b. https://github.com/proper-testing/proper
c. https://github.com/alfert/propcheck
d. https://github.com/pragdave/quixir

3. https://github.com/whatyouhide/stream_data

### 介绍 stream_data

stream_data 是一个用于 Elixir 的基于属性测试框架。它提供两个主要功能：数据生成和一个用于编写和运行属性的框架。该库的数据生成方面可以在基于属性测试之外作为独立功能使用，但它是整个框架的支柱，在编写属性时也被广泛使用。

要在接下来的几节中跟随操作，请使用 `$ mix new sorting` 创建一个新的 Mix 项目，然后在你的 `mix.exs` 文件中添加 `:stream_data` 作为依赖项：

```elixir
property_based_testing/sorting/mix.exs
defp deps do
  [{:stream_data, ">= 0.0.0", only: [:dev, :test]}]
end
```

现在，运行 `$ mix deps.get` 来获取依赖项。如你在代码中所见，我们只在 `:test` 环境中添加了 `:stream_data`，因为我们只会在测试时使用该库。

在深入框架之前，让我们使用 stream_data 提供的工具重写我们之前手工编写的 `RandomizedSortTest` 测试：

```elixir
property_based_testing/sorting/test/randomized_sort_stream_data_test.exs
defmodule FirstStreamDataPropertySortTest do
  use ExUnit.Case
  use ExUnitProperties

  property "Enum.sort/1 sorts lists" do
    check all list <- list_of(integer()) do
      sorted_list = Enum.sort(list)

      assert length(list) == length(sorted_list)
      assert sorted?(sorted_list)
    end
  end

  defp sorted?([first, second | rest]),
    do: first <= second and sorted?([second | rest])

  defp sorted?(_other), do: true
end
```

不要担心在这个测试中看到的新东西。我们将在本章中涵盖所有这些内容。这里的目标是向你展示 stream_data 的样子。现在，在你添加了此文件的项目中运行 `mix test`，看看那些漂亮的绿点。

事实证明，测试的底层结构与随机化排序测试（Randomized-SortTest）非常相似。我们不再使用测试宏来定义测试，而是在第5行使用了`property`。接着，我们在第6行使用了一个新的构造`check all`，这取代了我们之前使用的`for`推导式。在同一行，我们有`list <- list_of(integer())`。这正是基于属性的框架最重要的特性之一：*数据生成器*。在这里，`stream_data`负责为你生成具有我们稍后将看到的酷炫特性的随机数据。现在我们对`stream_data`测试的样子有了概念，让我们继续以更详细的方式剖析其组成部分。

在接下来的章节中，我们将从`stream_data`的数据生成方面开始探索，然后转向设计和运行属性。要跟随操作，请运行`iex -S mix`，从包含`stream_data`作为依赖项的项目根目录启动一个IEx会话。

你可能想知道为什么我们不在前面章节开发的应用程序（例如Soggy Waffle）上说明这些概念。嗯，原因是我们必须以奇怪的方式调整那些应用程序才能有效地展示这些想法。相反，我们决定使用简单、小型且自包含的示例，以便我们可以专注于基于属性的测试概念和工具。

#### 数据生成

`stream_data`的设计目标之一是提供一套数据生成工具，这些工具也可以在基于属性的测试之外使用。例如，生成随机数据在用假数据填充数据库时非常有用。

数据生成的核心是*生成器*。生成器是一种数据结构，包含`stream_data`用于生成数据的逻辑。本质上，生成器就像一个我们可以调用来生成随机项的函数。让我们从一个简单的生成器实例`StreamData.integer/0`开始。这个生成器产生随机整数。由于生成器实现了`Enumerable`协议，我们可以将所有`stream_data`生成器用作Elixir流。

```
iex> StreamData.integer() |> Enum.take(5)
[-1, 2, -3, 0, 2]
```

`stream_data`生成器是无限的随机数据流，因此在这个例子中，我们只需要使用`Enum.take/2`从流中取出几个元素。如果我们调用`Enum.to_list/1`并将生成器作为参数传递，我们将永远等待下去。

`stream_data`配备了一些用于简单数据类型的生成器，比如整数或布尔值的生成器，以及许多*组合*生成器的方法。例如，没有内置的非负整数（正整数加零）生成器，但我们可以轻松地使用`StreamData.map/2`将`abs/1`函数映射到`StreamData.integer/0`生成器上来构建一个。这类似于`Enum.map/2`将函数映射到可枚举对象上。

```
non_negative_integer = StreamData.map(StreamData.integer(), &abs/1)
```

等等，既然生成器是Elixir流，为什么我们使用`StreamData.map/2`而不是`Stream.map/2`？`Stream.map/2`在为基于属性的测试之外的目的生成数据时（例如用随机数据填充数据库）是有效的：

```
non_negative_integer = Stream.map(StreamData.integer(), &abs/1)
```

通常，所有操作流的函数（例如`Enum`和`Stream`标准库模块中的许多函数）都适用于`stream_data`生成器。但是，你应该只在数据生成的上下文中使用这些函数，而不是在基于属性的测试中。在基于属性的测试中使用生成器时，使用`Stream`函数而不是`StreamData`函数将使生成器无法使用。在上面的例子中，`Stream.map/2`将返回一个普通的非负整数流，而`StreamData.map/2`将返回一个非负整数流，该流还为基于属性的测试提供了特定功能。我们稍后在讨论*收缩*生成的数据时会了解更多。

映射只是组合生成器的一种方式。还有过滤以及一些基于更简单的生成器创建更复杂数据类型的方法。一个例子是`StreamData.list_of/1`，它接受一个生成器并返回一个新的生成器，该生成器产生由我们传递给它的生成器生成的元素列表。例如，要生成整数列表，我们可以使用`StreamData.list_of(StreamData.integer())`生成器。

```
iex> StreamData.list_of(StreamData.integer()) |> Enum.take(3)
[[1], [], [1, -2]]
```

#### 组合生成器的基本工具：绑定

虽然有几种组合生成器的方法，比如`StreamData.map/2`，但了解`StreamData.bind/2`很重要。`bind/2`是一个强大的函数，其他组合生成器的方法通常可以建立在它之上。当你需要将两个生成器组合在一起时，这是你可以使用的基本工具。`bind/2`接受一个生成器和一个函数：该函数将使用生成器产生的每个元素调用，并应返回一个新的生成器。

让我们用一个例子来简化这个过程。假设我们有一个生成随机电子邮件域名（如gmail.com或icloud.com）的生成器。我们想要生成随机电子邮件，这些电子邮件具有随机的字母数字用户名，后跟由我们的域名生成器生成的随机域名：

```
elixir
property_based_testing/misc/random_email_generator.exs
domains = ["gmail.com", "yahoo.com", "icloud.com"]
random_domain_generator = StreamData.member_of(domains)
username_generator = StreamData.string(:alphanumeric, min_length: 1)

random_email_generator =
  StreamData.bind(random_domain_generator, fn domain ->
    StreamData.map(username_generator, fn username ->
      "#{username}@#{domain}"
    end)
  end)
```

在前几行中，我们可以看到我们的随机域名生成器，它使用`StreamData.member_of/1`从给定列表中随机生成元素。在第3行，我们有我们的用户名生成器，它生成字母数字字符串。然后我们有`bind/2`调用。我们绑定到随机域名生成器产生的值，该值被传递给我们提供给`bind/2`的函数。该函数应返回一个新的生成器。在第9行，我们从用户名生成器开始，并映射一个函数，该函数将`@`加上域名连接到用户名生成器产生的值。`StreamData.map/2`调用的结果是一个生成器。当`random_email_generator`需要生成一个随机电子邮件时，它将首先创建一个随机域名，然后使用传递给`bind/2`的匿名函数返回的生成器来生成一个随机电子邮件。

`bind/2`很强大，因为它让我们通过组合更简单的生成器来创建复杂的生成器。我们将在基于属性的测试的上下文中看到它被大量使用。在这种情况下，`bind/2`也是必要的：否则我们将无法将两个生成器组合在一起。

接下来，让我们看看生成器如何通过生成大小来控制生成数据的复杂性。

#### 生成大小

如果你从像`StreamData.integer/0`这样的生成器中取出几个元素，你会注意到这些整数是*简单的*，也就是说，它们是围绕零的小整数。现在，尝试从`integer/0`中取出几个元素，但丢弃很多元素：

```
iex> StreamData.integer() |> Stream.drop(100) |> Enum.take(5)
[43, -96, 45, -17, 40]
```

如你所见，生成器产生的整数现在更复杂了——也就是说，它们更大了。这表明生成器生成的项越复杂，它们生成的项就越多。在从生成器中流式传输项的情况下，这正是发生的情况。然而，这背后的机制更为通用。为了让生成器生成一个项，我们需要向生成器传递一个我们称之为*生成大小*的大小。生成大小是一个正整数。生成器使用生成大小作为生成项复杂性的度量。一些生成器需要根据你的用例进行调整，以便它们生成“正确”的数据，因此要有效地使用大多数基于属性的测试框架（包括`stream_data`），值得花一点时间更好地理解生成大小。

让我们看看`integer/0`如何使用生成大小。当生成大小为n时，`integer/0`将生成一个介于-n和n之间的整数。其他生成器可能以不同的方式使用生成大小：例如，`binary/1`使用它来确定生成的二进制文件的长度。复合生成器（如`list_of/1`）会将生成大小传递给内部生成器。例如，`list_of(integer())`将使用生成大小来确定生成列表的长度以及该列表中整数的“复杂性”。

你可能想知道当我们想从生成器中生成一个元素时，生成大小是如何传递给生成器的。无法直接传递生成大小，因为生成对用户是隐藏的，要么是`stream_data`在基于属性的测试中使用生成器时隐藏，要么是`Enumerable`协议的实现隐藏。这是库本身的一个设计决策。

当将生成器用作流时，`Enumerable`协议的实现不允许在函数旁边传递额外信息（这将允许传递生成大小）。事实上，当生成器被用作流时，它们从大小为1开始生成，并且每次生成一个项时增加一。这意味着如果我们使用`Enum.take(generator, 5)`从生成器中取出五个元素，第五个元素将以生成大小5生成。虽然在生成元素时无法*直接*传递生成大小，但有一些间接方法可以操作它。这些有效地“包装”了生成器，使其能够携带生成大小信息。

`stream_data` 提供了一些函数，用于改变生成器处理传递给它的生成大小的方式。

这些函数中最简单的是 `StreamData.resize/2`。此函数接受一个生成器和一个表示新生成大小的整数，并返回一个新的生成器。新生成器将始终使用给定的生成大小，忽略我们传递给它的生成大小。当你想要一个具有固定复杂度的生成器时，这很有用。

```elixir
iex> StreamData.integer() |> StreamData.resize(50) |> Enum.take(5)
[28, 25, -44, 10, 41]
```

如果你想对生成大小应用一些修改，你需要的是 `StreamData.scale/2` 函数。它接受一个生成器和一个函数（该函数接受一个大小并返回一个新大小），然后返回一个新的生成器。新生成器使用传递的函数返回的生成大小。（这有点绕口。）本质上，它以动态方式修改生成器的生成大小，基于原始生成大小。

缩放在几个场景中特别有用。第一个场景是你想要增加或减少生成大小增长的*速度*。例如，对于一个复杂且深度嵌套的生成器，减少生成大小的增长可能是个好主意。为此，我们可以使用数学函数（如平方根）来缩放生成大小：

```elixir
iex> generator = StreamData.list_of(StreamData.string(:ascii))
iex> scaled_generator =
...>   StreamData.scale(generator, fn size ->
...>     round(:math.sqrt(size))
...>   end)
iex> scaled_generator |> Stream.drop(50) |> Enum.take(3)
[[""], ["#HdJ", "'x>", "3y](I", "D", "FFe?"], ["", "", "+,"]]
```

如你所见，即使丢弃了五十个元素，我们仍然在生成包含小字符串的小列表。

缩放的另一个用例是为生成大小设置一个*上限*。

```elixir
capped_integer =
  StreamData.scale(StreamData.integer(), fn size -> min(size, _cap = 20) end)
```

在这个例子中，`capped_integer` 生成器将使用给定的生成大小，直到上限（即 20），然后对于更大的生成大小，我们将继续使用 20。毕竟，`resize/2` 只是 `scale/2` 的一个特定版本，其中传递给 `scale/2` 的函数忽略给定的生成大小，并始终返回一个固定大小。

`stream_data` 提供的最后一个与大小相关的函数是 `StreamData.sized/1`。它构造一个仅从生成大小开始的生成器。如果我们想根据生成大小来确定使用哪个生成器，这个函数很有用。例如，我们可能想要一个生成器，它在给定的生成大小之前只生成整数，然后也开始生成浮点数：

```elixir
# property_based_testing/misc/sized_generator.exs
StreamData.sized(fn size ->
  if size < 20 do
    StreamData.integer()
  else
    StreamData.one_of([StreamData.integer(), StreamData.float()])
  end
end)
```

理解生成大小的目的以及我们提到的这些函数非常重要，这样我们才能为我们的用例生成更好的数据。生成大小在将生成器视为流时使用，也在基于属性的测试上下文中使用生成器时使用。

让我们最后举一个实际的例子，说明控制生成大小在现实世界中如何有用。我们将从之前讨论的 `random_email_generator` 生成器开始。在那个生成器中，我们为电子邮件使用了一个固定的域名列表（例如 "gmail.com"）：

```elixir
# property_based_testing/misc/random_email_generator.exs
domains = ["gmail.com", "yahoo.com", "icloud.com"]
random_domain_generator = StreamData.member_of(domains)
```

我们可以有一个“更智能”的域名生成器，它执行以下操作：

1.  对于小的生成大小，选择最常见的域名之一（实际上从这些已知域名开始生成），并且
2.  在某个生成大小之后，使用 `string/2` 生成器生成随机域名（通过缩放生成器保持它们较小）。

这个例子可能看起来有点复杂，但它与现实代码中一个好的电子邮件域名生成器可能的样子相去不远。请注意，我们强制域名以 `.com` 结尾：这只是为了保持生成器的封闭性，避免使用 `StreamData.bind/2` 将随机域名与随机顶级域名（如 `.com`、`.org`、`.net` 等）组合起来：

```elixir
# property_based_testing/misc/random_email_domain_generator.exs
common_domains = ["gmail.com", "yahoo.com", "icloud.com"]

random_email_domain_generator =
  StreamData.sized(fn
    size when size <= 5 ->
      StreamData.member_of(common_domains)

    _size ->
      StreamData.string([?a..?z], min_length: 1)
      |> StreamData.scale(fn size -> trunc(:math.log(size)) end)
      |> StreamData.map(fn string -> string <> ".com" end)
  end)
```

现在我们已经熟悉了生成器，让我们看看 `stream_data` 提供的用于编写属性的工具。在接下来的几节中，我们将首先使用 `stream_data` 库编写一些属性。然后我们将研究一些可以使编写属性更容易的设计模式。

### 编写属性

正如我们在最初的示例中看到的，基于属性的测试的一部分是生成数据，另一部分是提出属性。在本节和下一节中，我们将专注于后者。

提出属性的第一件事是弄清楚我们的代码处理的有效输入的*形状*是什么。“形状”不是一个技术术语或定义：我们用它来描述输入可能的值空间，例如所有字符串或所有整数列表。弄清楚有效输入的形状是生成器在基于属性的测试上下文中发挥作用的地方。如果我们的代码处理整数列表，因此有效输入的形状是“整数列表”，我们可以使用 `StreamData.list_of(StreamData.integer())` 生成器来生成该形状的可能值的样本。你创建并组合生成器，这些生成器输出符合你的代码接受的形状的有效数据。

在弄清楚我们的代码接受的有效输入之后，我们需要提出无论输入是什么（只要输入是有效的）都成立的属性。

一旦我们有了生成所需形状输入的生成器和对所有这些输入都成立的属性，基于属性的测试框架的工作就是提供生成数据和验证属性的基础设施。`stream_data` 附带了工具和 DSL，让你可以做到这一点。你现在了解了 `stream_data` 生成器，所以缺失的部分是使用这些生成器来生成输入并针对这些输入测试属性。让我们从使用 `stream_data` 提供的工具重写 `Enum.sort/1` 函数的属性开始，以便看看 `stream_data` 实际运行的样子。然后我们将更详细地检查这段代码。

```elixir
# property_based_testing/sorting/test/first_property_sort_test.exs
defmodule FirstPropertySortTest do
  use ExUnit.Case
  use ExUnitProperties

  property "Enum.sort/1 sorts lists" do
    check all list <- list_of(integer()) do
      sorted_list = Enum.sort(list)

      assert length(list) == length(sorted_list)
      assert sorted?(sorted_list)
    end
  end

  defp sorted?([first, second | rest]),
    do: first <= second and sorted?([second | rest])

  defp sorted?(_other), do: true
end
```

为了使用 `stream_data` 提供的基于属性的测试工具，我们需要的第一件事是第 3 行的 `use ExUnitProperties` 调用。这将导入所有生成器函数（如 `list_of/1` 或 `integer/0`）以及使 `stream_data` DSL 可用。该 DSL 由我们在第 6 行使用的 `StreamData.check/2` 宏组成。这个宏类似于 `for` 推导的语法，其中子句（`<-`）右侧有一个生成器，左侧有一个通用模式（在我们的例子中，该模式是一个简单的变量）。使用这种语法，`stream_data` 将负责从生成器中生成一个元素，在 `<-` 子句的左侧匹配它，然后运行 `do/end` 主体的内容。如果断言没有失败，那么 `stream_data` 将重复此过程。

默认情况下，`check all` 运行断言一百次，但这可以通过多种不同的方式进行配置。有时，你会遇到需要更多时间生成复杂值的生成器，或者你需要为单个属性使用多个生成器。在这些情况下，减少 `check all` 运行次数可能会有所帮助。

运行我们的 `SortTest` 用例与运行任何测试用例相同。如果我们在一个 Mix 项目中，我们会使用 `mix test`。输出的唯一区别是属性将被报告为属性而不是测试。

不用担心输出中的“1 test”部分。那是 mix new 在搭建项目时生成的虚拟测试所产生的。

理解 check all 宏对于充分利用 stream_data 的许多特性至关重要。让我们更仔细地看看它。

#### Check All 宏

check all 支持多个 <- 子句。它也支持简单的赋值（使用 =）以及用作过滤器的表达式，类似于 for 所支持的。为了展示 check all 更复杂的用法，让我们编写一个测试示例：该测试首先生成一个列表，过滤掉空列表，然后从该列表中取出一个元素，最后检查 in 操作符对于这两个生成的项是否总是返回 true：

```
property_based_testing/misc/check_all_clauses.exs
check all list <- list_of(term()),
        list != [],
        member <- member_of(list) do
  assert member in list
end
```

根据这里的示例，可能更容易理解为什么我们之前学过的 StreamData.bind/2 如此重要。生成一个列表，然后从该列表中生成一个随机元素，本质上就是对 bind/2 的一次调用。

check all 也支持在 <- 子句之后传递的选项。你可以在 check all 的文档中找到选项的完整列表，但一个需要了解的重要选项是 :max_runs。:max_runs 允许你配置 check all 应该生成所有输入并检查属性是否成立的最大次数。默认情况下，check all 运行一百次，但对于较慢的属性，减少运行次数可能很有用，或者增加运行次数以覆盖更多的输入空间。下面是一个如何为较慢的属性减少最大运行次数的示例：

```
# This is executed only 10 times.
check all value <- some_generator(), max_runs: 10 do
  slow_code(value)
end
```

#### “Check All”的由来

关于 `stream_data` 的一个常见问题是，为什么 `check all` 写成两个单词而不是一个（`check_all`）。原因是 `check all` 需要“欺骗”Elixir 编译器才能工作。Elixir 支持宏，宏是在编译时执行的函数，它们接受代码作为抽象语法树（AST，代码的数据表示形式）并返回 AST。Elixir 不允许参数数量可变的宏，因为函数和宏的元数必须是固定的。`<-` 子句的 AST 是将 `:<-` 操作符应用于左侧和右侧的应用的 AST。这意味着每个 `<-` 子句都将成为一个可能的 `check_all` 宏的一个参数。然而，我们希望子句的数量是可变的，所以这行不通。我们使用的技巧是，编译器将解析代码，然后使用对 `all(clause1, ...)` 调用的 AST 来调用 `check/2` 宏。`all` 函数并不存在，但在解析时还不知道这一点，因此 AST 被愉快地传递给了 `check/2`，然后它可以按需操作它。`for` 和 `with` 是 Elixir 中使用相同语法的两个内置构造，它们可以避免这种技巧，因为它们是*特殊形式*，在语言层面直接处理。通过这个技巧，我们可以拥有看起来像 `for` 和 `with` 的语法，而无需更改 Elixir 的编译器或运行时。很棒，对吧？

`stream_data` 还提供了一种类似于 `check all` 的语法来创建生成器。我们将在下一节中介绍。

#### Gen All 宏

通过使用 `bind/2` 等函数组合其他生成器来编写新的生成器效果很好，但对于复杂的生成器，语法可能会变得有点复杂。因此，`stream_data` 提供了一个 `gen all` 宏。这个宏看起来与 `check all` 完全一样，但它创建的是一个生成器。生成器产生的值是传递给 `gen all` 的代码块返回的任何内容。让我们看一个如何使用这个宏生成电子邮件的示例，从一个随机的字母数字用户名和一个从域名列表中随机选择的域名开始。

```
elixir
# property_based_testing/misc/email_generator_gen_all.exs
domains = ["gmail.com", "yahoo.com", "icloud.com", "hotmail.com"]

email_generator =
  gen all username <- string(:alphanumeric),
         domain <- member_of(domains) do
    username <> "@" <> domain
  end
```

如你所见，`<-` 子句用于从生成器中取出值，就像在 `check all` 中一样。生成的值是 `do/end` 代码块的内容，在我们的例子中是组成电子邮件的连接字符串。

gen all 支持 check all 支持的所有子句，例如过滤子句和赋值（=）子句。

现在我们已经编写了一些属性，让我们看看基于属性的测试框架如何处理属性中的失败。

### 缩减

在本节中，我们将探讨当基于属性的测试失败时会发生什么。正如我们在本章开头提到的，像 stream_data 这样的基于属性的测试框架通过*缩减*导致测试失败的输入，并找出一个仍然导致失败的更简单的输入来帮助你。缩减在基于属性的测试的实用性中起着根本性的作用，理解它的工作原理对于充分利用测试框架非常重要。

### 属性失败的样子

我们已经看到基于属性的测试如何帮助我们编写健壮的测试，部分原因是它覆盖了更大的输入空间来提供给我们的代码。然而，我们还没有讨论当测试在代码中发现错误时会发生什么。为了看看那种情况会发生什么，让我们想出一个我们知道不会正常工作的排序函数。最简单的想到的是恒等函数，它接受一个参数并原样返回该参数。这是一个糟糕的排序函数，因为，嗯，它对输入列表没有任何作用。然而，这个“排序”函数仍然至少满足我们一直在测试的两个属性之一：排序后列表的长度与输入列表的长度相同。这是有道理的，因为它是同一个列表。但是，恒等函数肯定不满足输出列表已排序的属性。让我们把这个写成一个属性，看看它失败时会发生什么：

```
property_based_testing/sorting/test/bad_sort_test.exs
Line 1
defmodule BadSortTest do
  use ExUnit.Case
  use ExUnitProperties

  property "bad_sort/1 sorts lists" do
    check all list <- list_of(integer()) do
      IO.inspect(list)
      sorted_list = bad_sort(list)

      assert length(list) == length(sorted_list)
      assert sorted?(sorted_list)
    end
  end
end
```

```
defp bad_sort(list), do: list

defp sorted?([first, second | rest]),
  do: first <= second and sorted?([second | rest])

defp sorted?(_other), do: true
end
```

当我们运行这个测试时，它如预期般失败了，这要归功于我们在第 15 行实现排序函数的方式（作为恒等函数）。让我们看看属性失败是什么样子的：

```
> mix test

1) property bad_sort/1 sorts lists (BadSortTest)
   test/bad_sort_test.exs:5
   Failed with generated values (after 3 successful runs):

       * Clause:    list <- list_of(integer())
         Generated: [1, 0]

   Expected truthy, got false
   code: assert sorted?(sorted_list)
   arguments:

       # 1
       [1, 0]

   stacktrace: «stacktrace»

Finished in 0.04 seconds
1 property, 1 failure
```

这看起来与我们通常的 ExUnit 测试有点不同。stream_data 在常规 ExUnit 错误中添加了高亮行中的信息。此部分包含有关生成数据的信息。第一行告诉我们 stream_data 在找到失败之前生成了多少项。在这种情况下，它在找到一个会失败的列表之前成功生成了三个列表。之后，stream_data 报告了为 check all 中每个子句生成的值（这里我们只有一个子句）。当有许多子句时，这更有用，因为它有助于追溯生成了哪些数据片段。

我们预期我们的坏排序函数对于任何未排序的列表都会失败。这正是发生的情况：一旦我们得到一个简单的未排序列表 [1, 0]，测试就失败了。再想想，导致失败的列表是导致此特定失败的最简单的可能列表，这难道不有点可疑吗？通过再次运行该属性可以证实这种怀疑。如果我们运行该属性几次，[1, 0] 将会是大多数时候，失败列表会显示出来。其他可能的结果看起来类似：例如，[0,-1] 或 [2, 1]。为了更好地理解发生了什么，我们可以在 `check all` 的 `do/end` 块的第一行打印生成的列表。

```
> mix test
[]
[-1]
[1, 2]
[1, 1, 0]
> [1, 0]
> [0]
> [1]
<<其余测试结果>>
```

让我们来理解这些生成的列表。第一个是 `[]`，这是一个已排序的列表，所以我们的测试通过了。`[-1]` 和 `[1, 2]` 也是如此。然后，我们的生成器输出了 `[1, 1, 0]`，这导致我们的测试失败。为什么测试失败时显示的不是这个列表呢？

原因是，像 `stream_data` 这样的基于属性的测试框架会对导致属性失败的项执行一个称为 *收缩* 的过程。收缩包括 *简化* 生成的项，使其继续导致测试失败，但更易于理解。在我们的例子中，我们可以在高亮行中看到收缩过程的实际应用。`[1, 1, 0]` 首先通过移除第一个元素被缩减为 `[1, 0]`。`[1, 0]` 仍然失败，因此 `stream_data` 尝试通过移除更多元素来进一步收缩它。它尝试了 `[0]` 和 `[1]`，但这些是已排序的列表，所以我们的属性成立，我们不得不退回到 `[1, 0]`。从 `stream_data` 的角度来看，0 和 1 是最简单的整数，因此框架不会尝试简化它们的值。这意味着找到了导致失败的最简单的列表。

在这样一个简单的例子中，可能很难看出收缩的价值。然而，想象一下你正在生成复杂的数据并将其输入到复杂的代码中。在这些情况下，收缩是至关重要的，因为它可以使你更容易理解生成数据的哪个方面导致了失败。然而，重要的是要理解收缩过程是启发式的，这意味着它并不总是能找到导致失败的 *最简单* 的项。探索许多更简单数据的可能性需要时间，因此 `stream_data` 会继续尝试几种收缩生成数据的方法。然而，过一段时间后（默认是一百次尝试），它会停止并报告它能想到的最简单的项。这就是为什么同一个测试可能得出结论，导致失败的最简单的列表是 `[0, -1]`、`[2, 1]` 或类似的，以及为什么你在运行测试时可能会看到略有不同的结果。

### 收缩与生成器

还记得我们在讨论数据生成器时说过，即使它们是 Elixir 流，你也应该使用 `StreamData` 函数来操作它们吗？嗯，原因就在于收缩——`stream_data` 生成器产生的项携带着它们自己的收缩逻辑。例如，`integer/0` 生成器生成的整数知道如何“收缩自己”。当你通过 `StreamData` 函数组合生成器时，这种组合也会延续到收缩逻辑。这是使用基于属性的测试框架而不是自己编写基于随机性的测试的最有价值的原因之一。让我们看一个快速的例子。让我们用我们的朋友 `bind/2` 来生成一个包含两个元素的元组：一个列表和该列表中的一个随机元素：

```
bind(list_of(term()), fn list ->
  tuple({constant(list), member_of(list)})
end)
```

我们使用 `constant/1` 将一个简单的项转换为生成器，并使用 `tuple/1` 返回一个元组生成器。在收缩时，内部元组生成器生成的项首先被收缩，然后由 `list_of(term())` 生成的初始列表被收缩，并用于在匿名函数中生成一个新的元组生成器。这种行为可能看起来很复杂，但大多数时候，用户不需要关心在组合生成器时这在幕后发生。即便如此，`stream_data` 文档记录了每个生成器如何收缩以及每个组合函数如何影响收缩。

### 设计属性的策略

到目前为止，我们只在简单场景中研究了基于属性的测试，在这些场景中，很容易提出好的属性，从而让我们对代码充满信心。然而，在不太直接的情况下，基于属性的测试最大的挑战之一就是提出好的属性。在本章的开头，我们看到了 Elixir 团队如何在现实场景中使用基于属性的测试，以及他们如何提出一个有助于测试代码 *并* 驱动其行为的属性。

在本节中，我们将讨论一些方法，使你更容易为自己的代码设计属性。我们将首先向你展示一些你可以识别并应用于代码的设计模式。然后，我们将快速介绍在提出属性时常见的一些陷阱。

#### 设计模式

让我们深入探讨一些有助于属性设计的模式。这些模式可以帮助你完成设计高效、准确和有用的属性来测试代码的艰巨任务。我们将要讨论的示例和想法并非特定于 `stream_data`，因为它们适用于一般的基于属性的测试，无论使用哪个框架。

##### 循环代码

这种模式适用于你有两段代码的情况，其中第一段代码执行某些操作，第二段代码“撤销”它。这就是 *循环代码* 名称的由来。这类代码的一个常见例子是编码和解码。以 JSON 协议为例。如果你编写一个 JSON 编码器/解码器，它很可能提供一个将项编码为 JSON 的函数和一个从 JSON 解码项的函数。当你发现循环代码时，通常很容易为它设计一个属性来验证代码确实是循环的。让我们看一个这个虚构的 JSON 库的例子：

```
property_based_testing/misc/circular_property.exs
property "encoding + decoding is circular" do
  check all term <- term() do
    assert term == (term |> JSON.encode() |> JSON.decode())
  end
end
```

这个属性可以检测到编码丢失信息的情况，导致解码结果与编码的内容不同。

##### 预言机模型

大多数时候，我们倾向于从头开始编写代码，但有时我们需要重写现有的功能。例如，有时我们需要用不同的语言重写某些内容，或者重写一些代码以提高性能。在这些场景中，我们可以将现有系统称为 *预言机*。当我们有一个预言机，并且我们正在编写一个与预言机具有相同功能的系统时，我们可以通过测试我们的系统行为是否像预言机一样来利用基于属性的测试。

让我们看一个具体的例子。想象一下，我们想编写整个章节中测试的列表排序函数。Erlang 已经提供了一个排序列表的函数 `:lists.sort/1`，但我们想用纯 Elixir 编写一个实现。我们选择使用快速排序算法。让我们将这个算法写在 `ListSort.quicksort/1` 函数中：

```
property_based_testing/sorting/lib/list_sort.ex
elixir
defmodule ListSort do
  def quicksort([head | rest]) do
    {smaller_elements, larger_elements} =
      Enum.split_with(rest, &(&1 <= head))

    quicksort(smaller_elements) ++ [head] ++ quicksort(larger_elements)
  end

  def quicksort([]), do: []
end
```

现在我们想检查我们的纯 Elixir 快速排序实现是否有效。还有什么比对照一个已经存在并且我们可以假设工作正确的实现（如 `:lists.sort/1`）进行检查更好的方法呢？这个属性很简单，因为只需要生成随机列表，并断言通过我们的快速排序实现对它们进行排序的结果与使用 `:lists.sort/1` 的结果相同。基本上，`:lists.sort/1` 是我们的预言机。让我们看看这个属性的实际应用。

```
property_based_testing/sorting/test/list_sort_test.exs
elixir
defmodule ListSortTest do
  use ExUnit.Case
  use ExUnitProperties

  property "quicksort/1 correctly sorts lists" do
    check all list <- list_of(term()) do
      assert ListSort.quicksort(list) == :lists.sort(list)
    end
  end
end
```

在我们简单的例子中，预言机只是一个小型的纯函数，但即使预言机是一个完整的系统，这种模式也很有用。

##### 冒烟测试

冒烟测试是指测试代码是否没有以意外的方式运行，而不是测试代码的确切行为。其思想是运行只验证没有主要部分严重损坏的测试。例如，我们的列表排序函数应该总是返回一个列表，或者在参数不是列表时抛出 `FunctionClauseError`，但它绝不应该抛出任何其他错误或返回列表以外的任何内容。如果出现这种情况，那就意味着出了大问题。列表排序的例子有点太简单，无法理解冒烟测试的好处。但是当被测试的系统很复杂时，那么冒烟测试可以显著加快编写和运行速度，从而提供很大的价值。当很难为你的代码生成精确的数据，并且很难找到准确的属性来确保即使代码能正确运行，基于属性的测试仍然有助于冒烟测试。让我们看看我们的列表排序示例：

```
property_based_testing/sorting/test/list_sort_smoke_test.exs
defmodule ListSortSmokeTest do
  use ExUnit.Case
  use ExUnitProperties

  property "quicksort/1 returns a list or fails with FunctionClauseError" do
    check all term <- term() do
      try do
        ListSort.quicksort(term)
      rescue
        FunctionClauseError ->
          :ok

        other ->
          raise "raised unexpected exception: #{inspect(other)}"
      else
        term ->
          assert is_list(term)
      end
    end
  end
end
```

正如我们提到的，这个例子是刻意设计的，因为我们发现为列表排序函数设计属性来测试很容易。然而，当被测系统变得更加复杂时，这种模式就会变得有用。例如，假设我们有一个 HTTP API。要编写覆盖与 API 交互的基于属性的测试，我们需要能够生成有效 API 调用的复杂生成器，这些调用需要包含有效的路径、头部和主体。我们还需要能够为这些调用的响应设计属性。这通常很难做到。然而，我们知道根据设计，我们的 API 在一切正常时可以返回状态码为 200 的响应，如果请求有误则返回 400，如果找不到 URL 则返回 404。

在不了解系统其他任何信息的情况下，我们可以编写一个属性，该属性生成随机的 HTTP 请求（包含随机的路径、头部和主体），将它们发送到我们的 API，然后断言 API 只返回预期的代码之一。我们不关心 API 返回的响应是否是对我们发送的请求的正确响应；我们只关心 API 不会因为某些意外情况而崩溃。我们只是断言没有出现重大故障。让我们看看这个属性用伪代码表示可能是什么样子：

```
elixir
property_based_testing/misc/api_smoke_test.exs
property "API only returns a response with status of 200, 400, or 404" do
  host = "myapi.example.com"

  check all method <- http_method_generator(),
            path <- path_generator(),
            headers <- headers_generator(),
            body <- binary() do
    response = send_http_request(host, method, path, headers, body)
    assert response.status in [200, 400, 404]
  end
end
```

这种模式很强大。它使用少量代码测试了系统广泛的输入，有机会发现系统崩溃的输入，并且不需要我们设计出好的属性。

#### 避免重新实现逻辑来测试它

基于属性的测试（可能也包括一般测试）的新手用户经常遇到的一个问题是，感觉必须重新实现一段代码的逻辑才能测试它。在我们的例子中，我们没有太多受到这个问题的影响，但当我们不得不实现一个 sorted?/1 函数来检查列表是否已排序时，我们能看到这个问题的苗头。那个函数比实际排序列表的函数更简单。但我们可以想象一些情况，为了检查我们的逻辑是否正确，我们不得不在属性中重新实现大量原始逻辑。

有时重写一个可工作的实现可能是一种有用的技巧。关键在于不要重写相同的实现，而是专注于编写一个让我们更有信心逻辑能工作的实现，即使牺牲其他东西，比如性能。如果我们编写一个效率低下但确信能正确工作的代码版本，我们可以将其作为我们试图测试的代码的预言机。

#### 属性足够吗？

属性足以确保你的代码工作并正确运行吗？有时是的。大多数时候不是。属性验证的是代码的*不变性*，即无论输入如何都保持不变的代码属性。有时，错误的代码可能保持与你正在测试的相同的不变性。让我们看一个例子。假设我们有一个属性，断言当我们连接两个字符串时，我们可以使用 String.contains?/2 来验证连接后的字符串包含两个原始字符串：

```
property_based_testing/misc/property_and_example_test.exs
property "concatenation of a and b contains both" do
  check all left <- string(),
          right <- string(),
          concatenated = left <> right do
    assert String.contains?(concatenated, left)
    assert String.contains?(concatenated, right)
  end
end
```

这是 String.contains?/2 应该保持的一个好属性。然而，如果这是我们对 String.contains?/2 进行的唯一测试，这意味着我们可以将 String.contains?/2 实现为一个总是返回 true 的函数。

```
def contains?(_string, _substring), do: true
```

这个明显错误的实现仍然通过了我们的属性。因此，重要的是我们仍然要有单元测试或集成测试，实际验证我们的代码对于某些给定的输入是否按预期工作。在属性旁边拥有测试对于测试代码的已知边界情况也很有用，因为那些有问题的输入可能并不总是由生成器产生。在 String.contains?/2 的例子中，我们可能会在属性旁边有一个如下所示的测试：

```
property_based_testing/misc/property_and_example_test.exs
test "String.contains?/2 works on known inputs" do
  assert String.contains?("foobar", "foo")
  assert String.contains?("foobar", "bar")
  assert String.contains?("foobar", "ob")
  refute String.contains?("foobar", "baz")
end
```

这个测试使得总是返回 true 的虚拟实现立即失败。属性和基于示例的测试的组合是强大的：属性断言我们的代码保持不变性，而基于示例的测试验证我们的代码对于一些已知（和边界）情况是否有效。这可以让我们对代码的正确性有很高的信心。

总的来说，基于属性的测试通常不是一种可以*替代*基于示例的测试的工具。相反，它是一种可以补充基于示例的测试的工具。当有意义且设计属性不太困难时，基于属性的测试可以轻松地以简洁的方式测试大量输入和边界情况。

### 有状态的基于属性的测试

到目前为止，我们主要在测试纯的、无状态的函数（接受输入并返回输出）的上下文中研究了基于属性的测试。然而，基于属性的测试对于测试有状态系统也很有用。*有状态系统*是一个携带状态的系统。例如，数据库就是一个有状态系统。

在我们目前的例子中，我们只使用基于属性的测试来生成一些数据，然后将其提供给一段代码并断言其结果。对于有状态系统，情况发生了变化：我们现在必须处理设置状态，并且只在系统处于给定状态时执行某些操作。让我们看看如何将基于属性的测试用于此类事情。

#### 建模有状态系统

我们知道如何通过基于属性的测试框架生成随机数据。我们可以利用这些知识来生成可以对有状态系统发出的随机*命令*。例如，如果我们的有状态系统是一个数据库，我们可以生成针对该系统的随机命令。然而，如果命令是随机的，我们如何断言它们对系统的影响呢？这就引入了*系统模型*。基于属性的测试有状态系统的核心思想围绕着用一个模型来建模真实系统，这个模型从我们感兴趣的角度代表该系统。一旦我们有了这个模型，我们就可以在真实系统和模型上执行我们生成的命令，然后验证命令的效果是否匹配。这听起来很复杂，所以让我们用一个例子来分解它。

假设我们编写了一个键值存储，我们可以在唯一键下存储值，并使用相应的键检索这些值。

```
iex> kv_store = KVStore.new()
iex> KVStore.set(kv_store, "key1", "some value")
iex> KVStore.get(kv_store, "key1")
"some value"
iex> KVStore.delete(kv_store, "key1")
iex> KVStore.get(kv_store, "key1")
nil
```

这是一个有状态系统，其状态是使用 KVStore.new/0 创建的键值存储中存储的键值对集合。我们可以测试这个系统的一件事是，检索一个现有的键总是返回为该键设置的最后一个值，或者如果最后一个操作是删除该值，则返回空值，无论我们设置或删除该键多少次。我们如何建模我们的

#### 有状态属性测试的优势

即使 `stream_data` 尚不支持有状态属性测试，我们仍想提及它并介绍其背后的基本概念，因为它是一个强大且有用的工具。本章讨论的所有属性测试优势同样适用于有状态属性测试。

有状态属性测试一个特别有用的行为是，我们生成的随机命令列表在失败时会被**收缩**。这意味着当属性测试失败时，框架会向我们展示一个包含小输入的小命令列表，这些输入会导致失败。这可能被证明是无价的。一个很好的例证是 Google 的 leveldb，正如 Joseph Wayne Norton 的幻灯片中提到的，^4 属性测试发现了一系列 17 个调用和 31 个调用，这些调用会在数据库中生成幽灵键。那些是被**收缩**过的命令序列！对人类来说，重现这些错误将是一场噩梦。

## 总结

我们了解了属性测试如何成为一个强大的工具，通过使用随机生成的输入进行测试，帮助加强你的测试套件并增加对代码的信心。你学会了使用 `stream_data` 库进行数据生成和属性测试。然后，我们探讨了一些在设计属性时可能有用的模式。最后，我们快速了解了有状态属性测试。需要记住的重要一点是，属性测试不是万能药，它不能替代其他类型的测试，但它可以成为你测试套件的绝佳补充。

这是本书的最后一章。你做到了！你现在是一名熟练的 Elixir 代码测试员。我们希望你能从所学知识中获得乐趣（或至少是富有成效的时光）。祝测试愉快！

4. http://htmlpreview.github.io/?https://raw.github.com/strangeloop/lambdajam2013/master/slides/Norton-QuickCheck.html

# 附录 1

## 何时随机化测试数据

本书中的许多测试示例都展示了随机化测试数据的使用。这是一个经验丰富的软件开发者持有不同意见的话题。我们添加这个附录是为了帮助你理解何时可以安全地使用随机化数据，并为你提供足够的背景信息，以帮助你决定是否采用这种方法。

在为测试设置数据时，值可以分为两类：**必要数据**和**偶然数据**。如果我们从偶然数据开始解释，区别会更容易理解。如果数据对被测代码的行为没有影响，那么它就是偶然数据。在[单元测试](https://pragprog.com/titles/mnee2/elixir-and-otp-in-action/)中，我们使用了这个例子：

```
when_to_randomize_data/soggy_waffle.ex
defmodule SoggyWaffle do
  alias SoggyWaffle.WeatherAPI

  def rain?(city, datetime, weather_fn \ &WeatherAPI.get_forecast/1) do
    with {:ok, response} <- weather_fn.(city) do
      {:ok, weather_data} =
        SoggyWaffle.WeatherAPI.ResponseParser.parse_response(response)

      SoggyWaffle.Weather.imminent_rain?(weather_data, datetime)
    end
  end
end
```

提醒一下，在这个例子中，我们的测试传入了一个测试替身。被测代码的行为主要是将它接收到的数据传递给其他函数。它第一次这样做是在第 5 行，它将提供的城市名称传递给同样提供的测试替身。在这种情况下，绑定到 `city` 变量的值不会以任何方式影响代码的行为。事实上，这里行为的重要部分是，无论该变量绑定什么值，它总是会将其传递给测试替身。

让我们看看测试，以更好地理解这一切是如何协同工作的。

```
when_to_randomize_data/soggy_waffle_test.exs
Line 1    test "success: gets forecasts, returns true for imminent rain" do
-         now = DateTime.utc_now()
-         future_unix = DateTime.to_unix(now) + 1
-         expected_city = Enum.random(["Denver", "Los Angeles", "New York"])
5         test_pid = self()
-
-         weather_fn_double = fn city ->
-           send(test_pid, {:get_forecast_called, city})
-           # <<build return data>>
10          {:ok, %{"list" => data}}
-         end
-
-         assert SoggyWaffle.rain?(expected_city, now, weather_fn_double)
-
15        assert_received(
-           {:get_forecast_called, ^expected_city},
-           "get_forecast was never called"
-         )
-       end
20    end
```

当测试替身被调用时，执行的第一行代码是 `send(test_pid, {:get_forecast_called, city})`（见第 8 行）。这段代码将绑定到该变量的值发送回测试进程本身。在测试结束时，在第 16 行，代码使用 `assert_received` 来验证被测代码传递给测试替身的值是否与测试最初在执行代码时发送的值相同。

我们的测试使用了一种简单的方法来随机化数据，使用 `Enum.random/1` 来选择传入的值，并期望该值被传递给替身。在一个具有更完整数据生成器（如 `Factory.city_name/0` 或类似的东西）的应用程序中，数据集可能更大，但效果是一样的：城市名称本身是偶然的，但被测代码必须传递相同的值。

随机化此测试中的偶然数据可确保被测代码不会更改该数据。我们的测试应专注于被测代码的外部契约（保持我们的黑盒），在这种情况下，这意味着输入数据和发送给另一个函数或进程的数据。

理解偶然测试数据将帮助我们定义必要测试数据。在我们之前的例子中，我们不需要测试所有可能的输入值。如果一组特定的城市名称有效而其他无效，那么这些数据将不再被视为偶然数据，而是必要数据。我们需要测试每个有效的城市名称都有效，而不在该列表中的名称则无效。

本书中的一个例子来自[第 1 章 单元测试，第 1 页](#)，我们使用列表推导式来断言我们从调用的天气 API 中知道的每个有效响应值：

```
elixir
when_to_randomize_data/response_parser_test.exs
defmodule SoggyWaffle.WeatherAPI.ResponseParserTest do
  use ExUnit.Case
  alias SoggyWaffle.WeatherAPI.ResponseParser

  # weather codes come from: https://openweathermap.org/weather-condition
  @thunderstorm_ids {
    "thunderstorm",
    [200, 201, 202, 210, 211, 212, 221, 230, 231, 232]
  }
  @drizzle_ids {"drizzle", [300, 301, 302, 310, 311, 312, 313, 314, 321]}
  @rain_ids {"rain", [500, 501, 502, 503, 504, 511, 520, 521, 522, 531]}

  for {condition, ids} <- [@thunderstorm_ids, @drizzle_ids, @rain_ids] do
    test "success: recognizes #{condition} as a rainy condition" do
      now_unix = DateTime.utc_now() |> DateTime.to_unix()

      for id <- unquote(ids) do
        record = %{"dt" => now_unix, "weather" => [%{"id" => id}]}

        assert {:ok, [weather_struct]} =
                 ResponseParser.parse_response(%{"list" => [record]})

        assert weather_struct.rain? == true
      end
    end
  end
end
```

被测代码 `ResponseParser.parse_response/1` 的行为会根据传递给它的响应而有所不同。如果我们要防止回归，每个有效的天气条件 ID 都必须经过测试。在测试中，这些 ID 是必要数据。

这一切可能感觉像是在为属性测试做铺垫，但理解其中的区别很重要。当你知道所有有效值时，你可以显式地测试它们，将它们视为必要数据。当你不知道所有值但可以定义关于它们的规则时，你可以考虑属性测试。

我们承诺让你能够决定是否应该随机化你的偶然测试数据。首先，我们将讨论这样做的理由，然后跟进经常提出的反对理由。

随机化你的偶然数据有几个好处。如果你正在阅读一个现有的测试，并且看到数据被随机化，这可能是一个非常快速指标表明数据是附带的。这将帮助你从测试本身推断被测代码的行为。

如果你在编写测试之前编写代码，完全有可能意外地存在硬编码的值。通常你的测试会帮助你发现这个错误；但如果你刚刚编写了代码，那个硬编码的值可能还清晰地留在你的记忆中，你可能会在测试中使用相同的值。这将导致一种虚假的安全感，认为被测代码行为正确，尽管它实际上已经严重损坏。这是随机化数据能提供帮助的另一个例子。

随机化你的附带测试数据也存在潜在风险。反对随机化的人经常引用随机值实际上导致难以复现的问题的例子。我们见过的一个例子是，一个测试为测试中的时间戳选择了一个随机时区，而被测代码在时区之间进行转换。结果证明，我们的测试偶尔会选择一个与UTC偏移半小时的时区。被测代码无法处理任何不是整小时偏移的情况。鉴于该应用程序只需要服务于整小时偏移的时区，可以认为随机失败是测试的问题，而不是代码的问题。

问题在于，需要一些调试时间来理解为什么测试一开始就会失败。幸运的是，ExUnit提供了将随机化种子传递给测试运行的功能。如果失败测试运行输出中报告的种子是654321，你可以通过在运行`mix test`时传递标志`--seed 654321`来复现测试运行。结合一些额外的测试输出（`IO.inspect/1`调用），我们能够识别出问题。但如果我们一开始就使用已知的有效值编写测试，我们就不会在这个问题上浪费时间，而我们的代码仍然会按预期运行。

请记住，如果你曾经有意尝试寻找会破坏代码的值，基于属性的测试是正确的解决方案。随机化测试输入可以发现代码中特定的值依赖关系，但它无法帮助你在单次测试运行中保证代码适用于各种输入。

从测试中获得良好的失败输出并能够传递随机种子有助于减少此类问题，但测试运行的异步性越高，你就越不可能完全复现之前的测试运行。

是否随机化你的附带数据取决于你。但无论如何，理解本质数据和附带数据之间的区别将帮助你以深思熟虑和有意的方式设计测试。

# 附录 2

## 测试生命周期

一旦你熟悉了ExUnit作为编写Elixir测试的工具，你可能希望更深入地了解测试以及整个测试套件的确切生命周期。在本附录中，我们将探讨ExUnit如何执行你的测试套件，包括设置、运行测试和拆卸。我们还将了解测试、设置回调和拆卸回调如何与*进程*相关联，即ExUnit测试套件的“进程架构”是什么。

这些知识不仅有助于提高你对ExUnit作为工具的理解。在某些时候，你可能需要提出非常规策略来测试特定的代码片段（出于多种可能的原因）。在这些情况下，了解你的测试代码在哪个进程上运行、测试套件中的哪些步骤是阻塞的、哪些是异步的，以及哪些测试进程相互链接，这一点很重要。

## ExUnit套件的生命周期

当你运行`mix test`时，Mix本质上是在编译你的项目，加载项目测试目录中所有以`_test.exs`结尾的文件，然后运行`test/test_helper.exs`。Mix正在为你*启动ExUnit套件*。然而，这并没有什么魔法。

Mix执行的是对`ExUnit.start/1`的单次调用，Mix本身将其包含在所有`test/test_helper.exs`文件中，这些文件通常如下所示：

```
ExUnit.start()
```

`ExUnit.start/1`的文档很好地总结了这个函数的作用：¹

> 启动ExUnit并在虚拟机终止前自动运行测试。

1. https://hexdocs.pm/ex_unit/ExUnit.html#start/1

`ExUnit.start/1`依赖于`System.at_exit/1`在关闭虚拟机之前实际运行整个测试套件。这让你有机会加载所需的一切，并在运行任何测试之前编译每个*测试用例模块*。当你运行`mix test`时，Mix所做的就是这些。

如果你想“按需”运行测试套件，而不是在关闭虚拟机之前运行，你可以使用`ExUnit.run/0`。毕竟，`ExUnit.start/1`在底层也是使用的这个。然而，你需要在运行`ExUnit.run/0`之前以某种方式启动`:ex_unit`应用程序。一种常见的方法是使用`autorun: false`选项调用`ExUnit.start/1`，这告诉ExUnit*不要*在关闭虚拟机之前运行测试套件。下面是一个手动运行测试套件的可能示例：

```
ExUnit.start(autorun: false)
IO.puts("About to run the test suite!")
result = ExUnit.run()
IO.puts("The test suite finished running.")
IO.puts("The result is: #{inspect(result)}")
```

要在ExUnit套件运行*之后*运行一些代码，你可以使用自Elixir 1.8起可用的`ExUnit.after_suite/1`回调。在Elixir 1.8之前，你会直接使用`System.at_exit/1`，但`ExUnit.after_suite/1`为你提供了关于套件本身结果的便捷附加信息。`ExUnit.after_suite/1`接受一个回调函数，并在套件执行完毕时运行该函数。回调函数必须接受一个参数，一个包含非负整数的映射，表示套件中不同类别测试的数量。

```
%{
  excluded: 2,
  failures: 1,
  skipped: 0,
  total: 84
}
```

你可以根据需要多次调用`ExUnit.after_suite/1`。你注册的所有回调都将在测试套件结束时执行，执行顺序与你注册的顺序相反。所有回调都在调用`ExUnit.run/0`的同一进程中*顺序*执行。如果你使用`ExUnit.start/1`，所有回调都将在`System.at_exit/1`创建的用于执行其回调的单独进程中执行。

`ExUnit.after_suite/1`对不同的事情很有用，但我们发现它对于任何类型的拆卸或通知最为有用。你可以使用一些物联网魔法，让家里的智能灯在套件出现任何故障时变红。你可以用它来删除你在测试中设置的所有临时目录。你的想象力是极限。

我们查看了与整个ExUnit套件相关的代码和回调。让我们继续学习*用例*是如何执行的。

### 测试用例

每个名称以`Test`结尾并包含调用`use ExUnit`的模块都被视为一个*测试用例*。测试用例本质上是设置回调和测试的集合。

这里需要知道的最重要的事情是，测试用例可以相对于其他测试用例并发或顺序执行。所有在`use ExUnit`中使用`async: true`选项的测试用例都是并发执行的。然后，其余的测试用例按顺序执行（按它们定义的顺序），默认情况下是随机顺序。

正如我们提到的，测试用例本身不包含任何逻辑。它只是设置回调和测试的容器。测试用例的执行过程如下：

1. 所有`setup_all`回调被执行。
2. 所有测试都使用其特定于测试的设置和拆卸回调执行。

让我们从`setup_all`开始。所有`setup_all`回调按它们在测试用例中定义的顺序执行，并且在*同一进程中*执行。本质上，在运行任何测试之前，测试用例会生成一个进程，在该进程中运行所有`setup_all`回调，然后开始运行测试。

在`setup_all`回调之后，测试用例运行测试。单个测试用例中的测试*总是顺序运行*，默认情况下是随机顺序（除非提供了套件种子）。如果你好奇为什么单个测试不是并行运行的，原因是性能：在大多数情况下，单个测试足够快，并行执行它们并在各自的进程中运行的开销大于运行测试所需的时间。

唯一需要理解的是单个测试的生命周期。

### 执行测试

在执行单个测试时，测试用例大致执行以下操作：

1. 按定义的顺序运行所有设置回调。
2. 运行测试主体。
3. 按注册的顺序运行所有`on_exit`回调。

让我们分别看看这些步骤。

测试用例在运行测试时做的第一件事是生成一个新进程来运行该测试。所有设置回调都在*该进程内*顺序运行。

设置回调执行后，测试用例在测试进程内运行测试本身的主体。

一旦测试主体退出（通过完成或显式退出，例如通过异常），就该运行`on_exit`回调了。生成一个新进程来运行所有`on_exit`回调。所有`on_exit`回调都在*该进程中*一个接一个地执行（即顺序执行）。`on_exit`回调不在测试进程中执行，因为毕竟测试进程刚刚退出，已经不再存活了。

### 一个例子和一张图

在这一简短部分中，我们将提供一个非常人为的测试用例示例，其中包含一些测试、设置回调和拆卸回调。我们还将提供运行此测试用例所涉及进程的可视化表示，以及运行测试用例的输出。你可以通过调用`elixir test_case_example.exs`自己运行此文件并查看结果。

test_lifecycle/test_case_example.exs
# 我们使用空的格式化程序列表，这样 ExUnit 就不会
# 在标准输出上输出任何内容。
ExUnit.start(autorun: false, formatters: [])

defmodule TestCaseExampleTest do
  use ExUnit.Case

  setup_all do
    IO.puts("setup_all #1 in process: #{inspect(self())}")
  end

  setup_all do
    IO.puts("setup_all callback #2 in process: #{inspect(self())}")
  end

  setup do
    IO.puts("setup callback #1 in process: #{inspect(self())}")
  end

  setup do
    IO.puts("setup callback #2 in process: #{inspect(self())}")
  end

  test "#1" do
    on_exit(fn ->
      IO.puts(
        "on_exit callback #1 (test #1) in process: #{inspect(self())}"
      )
    end)

    on_exit(fn ->
      IO.puts(
        "on_exit callback #2 (test #1) in process: #{inspect(self())}"
      )
    end)

    IO.puts("test #1 in process: #{inspect(self())}")
  end

  test "#2" do
    IO.puts("test #2 in process: #{inspect(self())}")
  end
end

result = ExUnit.run()

IO.puts("The return value of ExUnit.run/0 is:")
IO.inspect(result)

输出如下。

```
setup_all #1 in process: #PID<0.109.0>
setup_all callback #2 in process: #PID<0.109.0>
setup callback #1 in process: #PID<0.110.0>
setup callback #2 in process: #PID<0.110.0>
test #2 in process: #PID<0.110.0>
setup callback #1 in process: #PID<0.111.0>
setup callback #2 in process: #PID<0.111.0>
test #1 in process: #PID<0.111.0>
on_exit callback #2 (test #1) in process: #PID<0.112.0>
on_exit callback #1 (test #1) in process: #PID<0.112.0>
The return value of ExUnit.run/0 is:
%{excluded: 0, failures: 0, skipped: 0, total: 2}
```

也许下面的可视化表示也有帮助：

![](img/3bf390407ac3b396ee2a5cff5577d705_238_0.png)

我们希望这个附录在你处理更复杂的测试时，或者只是想理解整个 ExUnit 测试套件（精确到测试用例及其内部的单个测试）的确切生命周期时，能有所帮助。

# 附录 3

## 测试覆盖率

编写测试时，能够*衡量*测试的影响是很有用的。你想知道你编写的测试是否在执行你的代码。此外，你还希望代码库尽可能少地存在“盲点”，即在运行测试时从未执行过的代码。代码可以通过不同级别的测试来运行：单元测试、集成测试和端到端测试。通常，代码库的许多部分会被多个级别的测试所覆盖，因为更高级别的测试（如端到端测试）覆盖代码库的大部分是很常见的。

衡量测试执行了多少代码的最常用指标是*测试覆盖率*，这正是本附录的主题。它是一个*百分比*，衡量代码库中被测试运行的代码的相对量。例如，60% 的测试覆盖率意味着你的代码中每十行有六行在测试套件运行期间*至少执行一次*，但有四行完全没有执行。测试覆盖率支持通常是语言测试工具的一部分，要么作为内置功能，要么作为附加工具。衡量覆盖率是一个特定于语言的问题，正如你可以想象的那样，需要深度的语言集成才能找出在测试套件运行期间哪些源代码行被执行了。

Elixir 和 Erlang 提供了对测试覆盖率的内置支持。Mix 和 ExUnit 附带了测试覆盖率功能，提供了一个默认的内置测试覆盖率工具，以及对外部测试覆盖率工具的支持。在本附录中，我们将讨论默认的测试覆盖率工具，以及一个与 Coveralls 集成的第三方工具。¹ 我们将在本附录结束时探讨 Elixir 特有的测试覆盖率工具的缺点。

1. https://coveralls.io

### 内置测试覆盖率

ExUnit 提供了一个内置的测试覆盖率工具。你可以通过向 `mix test` 传递 `--cover` 标志，在 Mix 项目中立即使用它。

让我们使用我们在[第 1 章，单元测试，第 1 页](#)中编写的代码来尝试一下。在你的终端中打开 `unit_tests/soggy_waffle` 目录并运行 `mix test --cover`：

```
> mix test --cover
Cover compiling modules ...
............

Finished in 1.8 seconds
15 tests, 0 failures

Randomized with seed 384102

Generating cover results ...

| Percentage | Module |
|------------|----------------------------------------|
| 0.00%      | SoggyWaffle.SmsApi |
| 75.00%     | SoggyWaffle |
| 85.71%     | SoggyWaffle.Weather |
| 100.00%    | SoggyWaffle.WeatherAPI |
| 100.00%    | SoggyWaffle.WeatherAPI.ResponseParser |
|------------|----------------------------------------|
| 85.00%     | Total |

Generated HTML coverage results in "cover" directory
```

如上面的输出所示，我们得到了一个包含 Mix 项目中模块的列表。每个模块旁边都列出了一个百分比：那就是我们的代码覆盖率比率。100% 的结果意味着模块中的每一行代码在我们的测试运行期间都*至少执行一次*。0% 的结果意味着该模块中的代码在测试运行期间没有被执行。

内置的代码覆盖率工具还会生成一堆 HTML 报告文件（默认在 `cover` 目录中）。让我们打开 `SoggyWaffle.Weather` 模块的 HTML 文件，你可以在[第 229 页的图中](#)看到它的样子。

阅读这份报告很简单。在测试运行期间被执行的行以绿色高亮显示。每个绿色行的左侧都有一个数字，显示该行被执行的次数。在测试运行期间*未被执行*的行以红色高亮显示。所有其他行由于各种原因不计入覆盖率。例如，函数定义不计入代码覆盖率，包含多行表达式的行也不计入。

```
cover/Elixir.SoggyWaffle.Weather.html

1    defmodule SoggyWaffle.Weather do
2      @type t :: %__MODULE__{}
3
4    4  defstruct [:datetime, :rain?]
5
6      @spec imminent_rain?([t()], DateTime.t()) :: boolean()
7    :-  def imminent_rain?(weather_data, now \ DateTime.utc_now()) do
8    5    Enum.any?(weather_data, fn
9        %__MODULE__{rain?: true} = weather ->
10   6      in_next_4_hours?(now, weather.datetime)
11
12       _ ->
13         false
14     end)
15   end
16
17   defp in_next_4_hours?(now, weather_datetime) do
18   6    four_hours_from_now =
19       DateTime.add(now, _4_hours_in_seconds = 4 * 60 * 60)
20
21   6    DateTime.compare(weather_datetime, now) in [:gt, :eq] and
22   5    DateTime.compare(weather_datetime, four_hours_from_now) in [:lt, :eq]
23   end
24   end
```

像 `mix test --cover` 生成的 HTML 报告这样的代码覆盖率报告对于发现和解决潜在问题至关重要。只知道模块的覆盖率百分比有助于了解哪些模块可能需要更多关注，但详细的逐行报告可以让我们确切地知道我们可能缺少哪些测试来提高代码的覆盖率。

覆盖率的几个方面可以通过 `mix.exs` 文件的 `project/0` 函数返回的少量选项进行配置。一个经常有用的选项是 `:ignore_modules` 选项。在我们上面的例子中，`SoggyWaffle.SmsApi` 模块的覆盖率为 0%，因为它是访问外部系统的 HTTP API 的“真实”实现，而我们没有任何*集成测试*或*端到端测试*来执行它。假设我们不想编写这样的测试，并且我们不想将这个特定模块计入总覆盖率。我们可以在 `mix.exs` 中将其包含在忽略模块列表中：

```
defmodule SoggyWaffle.MixProject do
  use Mix.Project

  def project do
    [
      app: :soggy_waffle,
      elixir: "~> 1.9",
      version: "0.1.0",
      start_permanent: Mix.env() == :prod,
      deps: deps(),
      test_coverage: [ignore_modules: [SoggyWaffle.SmsApi]]
    ]
  end
```

«mix.exs 的其余内容»

我们可以通过再次运行 `mix test --cover` 来看到实际效果：

```
> mix test --cover
Cover compiling modules ...
............
Finished in 1.6 seconds
15 tests, 0 failures

Randomized with seed 969266
Generating cover results ...
| Percentage | Module                          |
|------------|----------------------------------|
| 75.00%     | SoggyWaffle                      |
| 85.71%     | SoggyWaffle.Weather              |
| 100.00%    | SoggyWaffle.WeatherAPI           |
| 100.00%    | SoggyWaffle.WeatherAPI.ResponseParser |
|------------|----------------------------------|
| 89.47%     | Total                            |
```

Generated HTML coverage results in "cover" directory

`SoggyWaffle.SmsApi` 模块不再出现在报告中，总代码覆盖率上升了几个百分点。

### Coveralls 和 Excovalls 库

内置的测试覆盖率工具开箱即提供了一套有用的功能：百分比摘要和逐行的 HTML 可视化报告。然而，我们许多人可能想要一个更“完整”的包，具有额外的功能，例如托管这些 HTML 报告、与 CI 友好的集成，以及查看给定项目的测试覆盖率历史记录。

提供此类功能的常见服务是 Coveralls。² 此服务允许你将测试覆盖率结果“发布”到他们的平台上，然后浏览项目、查看洞察、浏览逐文件和逐行的报告等。该服务对开源项目免费，对企业有付费选项。

2. [https://coveralls.io](https://coveralls.io)

Excoveralls 库将 Elixir 项目与 Coveralls 集成，并允许向 Coveralls 报告测试覆盖率。³ 要试用它，让我们将其作为依赖项添加到我们的 `mix.exs` 文件中，并通过 `:test_coverage` 下的 `:tool` 选项将其设置为测试覆盖率工具：

```elixir
defmodule SoggyWaffle.MixProject do
  use Mix.Project

  def project do
    [
      app: :soggy_waffle,
      version: "0.1.0",
      elixir: "~> 1.9",
      start_permanent: Mix.env() == :prod,
      deps: deps(),
      test_coverage: [tool: [ExCoveralls]],
    ]
  end

  defp deps do
    [
      {:excoveralls, "~> 0.13.0", only: :test}
      «其余依赖项»
    ]
  end
end

«mix.exs 的其余内容»
```

现在，运行 `mix test --cover` 将使用 Excoveralls 作为其“覆盖率工具”，而不是内置工具：

```
mix test --cover
Compiling 5 files (.ex)
Generated soggy_waffle app
..............

Finished in 1.5 seconds
15 tests, 0 failures

Randomized with seed 131302
------------------
COV     FILE                                        LINES RELEVANT   MISSED
100.0%  lib/soggy_waffle.ex                              11       3        0
100.0%  lib/soggy_waffle/weather.ex                      24       5        0
100.0%  lib/soggy_waffle/weather_api.ex                  20       4        0
100.0%  lib/soggy_waffle/weather_api/response_pa         30       4        0
[TOTAL]  100.0%
```

这看起来与我们使用内置工具时看到的非常相似。覆盖率百分比不同，因为此工具计算代码覆盖率的方式不同。

> 3. https://github.com/parroty/excoveralls

但报告风格是相似的。如果你也想要 HTML 报告，可以改为运行 `MIX_ENV=test mix coveralls.html`。Excoveralls 还提供其他输出格式，例如 JSON (`MIX_ENV=test mix coveralls.json`) 和 XML (`MIX_ENV=test mix coveralls.xml`)，这允许开发者以编程方式将测试覆盖率运行结果集成到不同的系统和平台中。

就集成而言，Excoveralls 提供了几种将覆盖率结果发布到 Coveralls 的方式。你可以从常见的 CI 平台发布到 Coveralls，例如 CircleCI⁴ (`mix coveralls.circle`) 或 Semaphore⁵ (`mix coveralls.semaphore`)。此外，Excoveralls 允许你通过 `mix coveralls.post` 发布到任何兼容 Coveralls 的主机。例如，OpenCov⁶ 是一个可靠的、自托管的、兼容 Coveralls API 的覆盖率平台。

我们简要地了解了什么是测试覆盖率、它为什么有用，以及如何将其用于 Elixir 项目。测试覆盖率只是增加对测试套件信心的一种可能工具，但它并不能保证你的测试套件是可靠且编写良好的。然而，它对于发现代码中未经过充分测试的区域，或者从另一个极端来看，发现代码中在测试期间被多次执行的“热点路径”区域，可能很有用。根据我们的经验，极高的测试覆盖率（大约在 95% 及以上）并不一定意味着拥有一个健康且功能正常的代码库。一旦代码覆盖率足够高，努力提高它可能会开始产生递减的回报。另一方面，低覆盖率（例如，大约在 40% 或 50%）可能表明代码库测试不足，可能需要一些工作。总的来说，测试覆盖率的有用性因项目而异，但它是我们测试工具箱中一个有用的工具。

> 4. https://circleci.com
> 5. https://semaphoreci.com
> 6. https://github.com/danhper/opencov

## 参考文献

[TD21] Bruce A. Tate and Sophie DeBenedetto. *Programming Phoenix LiveView*. The Pragmatic Bookshelf, Raleigh, NC, 2021.

## 索引

### A

- 匿名函数
  - 其中的断言，174
  - 在依赖注入中，29
  - 在 on_exit 块中，14
- API，第三方，*参见* 第三方 API 和服务
- 应用代码，2，*另见* 示例应用；测试覆盖率
  - 其文档，作为测试，9
  - 其测试范围（黑盒），2–4, 70–71, 74, 86–89, 173
- 应用环境，使用其进行依赖注入，26, 42–43, 52–53
- Application.compile_env/3 函数，52
- Application.get_env/3 函数，42, 52
- assert 宏，7
- assert_broadcast/2 函数，185
- assert_push/3 函数，185
- assert_reply/4 函数，185
- assert_values_for/1 函数，165, 168, 173
- 断言表，190
- 断言，7–8
  - 在匿名函数中，47, 174
  - 用于断言的 catch_exit 和 catch_throw 辅助函数，80
  - 带有自定义错误消息的断言，19
  - 与 Floki 一起使用，177
  - 与模糊匹配运算符一起使用，171
  - 在列表推导式中，7–8
  - 用于列表顺序，111
  - 在模拟函数中，48
  - 多步骤断言，107
  - 关于返回值和副作用的断言，163
  - 与模式匹配一起使用，7–8
  - 在间隔内多次运行，96
  - 与测试替身一起使用，9
- 自动化测试，xiii, 100
- check all 宏，202–204
- CI（持续集成）服务器，62
- 循环代码模式，209
- 被测代码，2
- ConnCase 测试用例，160–162
- 持续集成（CI）服务器，62
- 控制器，36–37, 157–161
- --cover 标志，228–230
- Coveralls 服务，230–232
- Cowboy 库，56, 155
- CRUD 操作
  - 创建，测试，145–149
  - 删除，测试，152–153
  - 读取（获取），测试，149–150
  - 更新，测试，150–152

### B

- .bak.exs 扩展名，5, 157
- BEAM（Erlang 虚拟机），xiv
- 行为，与外部依赖的接口，43
- 黑盒（测试范围），2–4, 70–71, 74, 86–89, 173
- Bypass 库，58
- Bypass.expect_once/4 函数，59–60

### C

- 回调，GenServer，67–69
- 用例模板，118–120, 144–145
- cast/3 函数，133
- catch_exit 宏，80
- catch_throw 宏，80
- 变更集，*参见* Ecto 变更集

### D

- 数据验证，Ecto，102, 121–125
- 数据库，Ecto，101
  - 添加到应用，125–129
  - 其用例模板，144–145
  - 创建，测试，145–149
  - 删除，测试，152–153
  - 其工厂，142–144
  - 迁移，127–129, 138
  - 读取（获取），测试，149–150
  - 与其一起使用的仓库，126–129
  - 其沙盒，136–139
  - 测试与其的交互，125–133
  - 测试使用其的模式，133–136
  - 更新，测试，150–152
  - 为数据库更新模式，129–130
- 数据库，外部，37–39
- 依赖项，*另见* 外部依赖项
  - 来自依赖项的数据，在返回前处理，23–24
  - 在黑盒中包含依赖项，3–4
  - 系统内的依赖项，36–37
- 依赖项替身（测试替身），26, 39–40
  - 其优点，53
  - 其伪造对象，44
  - 使用其的集成测试，39–53
  - 其模拟对象，44–50
  - 测试阶段的顺序，9
  - 使用其的性能，52–53
  - 其存根，44–48, 50–51
  - 其类型，44
  - 使用其的单元测试，26–32
- 依赖注入（DI）
  - 其方法，26
  - 传递函数或模块，26–29, 41
  - 传递值，29–32
  - 通过应用环境，26, 42–43, 52–53
- describe 块，10
- 设计模式，用于属性，208–212
- DI，*参见* 依赖注入
- Docker，125–129
- doctests，15
- 文档，作为测试，9
- 替身，*参见* 依赖项替身（测试替身）
- DRY（不要重复自己）原则，17

### E

- Ecto，101–102
  - 作为 Phoenix 的一部分，155
  - 其用例模板，118–120, 144–145
  - 其工厂，142–144
  - 其自更新测试，109–118
  - 使用其的测试覆盖率，101, 147
- Ecto 变更集
  - 使用其的用例模板，118–120, 144–145
  - 在 CRUD 测试中，148, 150
  - 在自更新测试中，115
  - 测试使用其的模式，102–109
  - 在带有数据库调用的测试中，133–136
- Ecto 查询，141
  - 创建，测试，145–149
  - 删除，测试，152–153
  - 读取（获取），测试，149–150
  - 更新，测试，150–152
- Ecto 沙盒，136–139
- Ecto 模式
  - 其用例模板，118–120, 144–145
  - 其内容的灵活性，104
  - 嵌入式模式，103
  - 反射函数，103, 111
  - 其自更新测试，109–118
  - 作为数据验证器进行测试，121–125
  - 测试与其的数据库交互，125–133
  - 通过数据库调用进行测试，133–136
  - 使用变更集进行测试，102–109
  - 为与数据库协同工作而更新，129–130
  - 使用其进行验证，102
- Ecto SQL，126
- Ecto.Adapters.SQL.Sandbox，*参见* Ecto 沙盒
- Elixir，测试工具，xiv，*另见* Ecto 查询；Ecto 模式；端到端测试；ExUnit；集成测试；OTP；Phoenix；进程；基于属性的测试；单元测试
- 嵌入式模式，Ecto，103
- 端到端测试，64–65
- Enum.random/1 函数，29, 191, 218
- Enum.take/2 函数，191
- Erlang，xiv
- Erlang 虚拟机（BEAM），xiv
- 错误消息，自定义，19
- 基本测试数据，218–219
- 示例应用，xvi–xvii
  - NotSkull，157–186
  - RollingAverage，67–80
  - SoggyWaffle，xvi, 5–8, 15–26–32, 40–51, 54–65, 81–89, 228–230
- 基于示例的测试（表格测试），189–190, 213
- Excoveralls 库，230–232
- 练习阶段，9, 224
- ExMachina 库，142–144
- 期望，28, 47, 59–60, 114, 172
- 探索性手动测试，98–99
- .exs 扩展名，6, 157
- 外部依赖项
  - 使用真实依赖项的端到端测试，64
  - 使用行为的集成测试，43–44
  - 使用依赖项替身的集成测试，39–43
  - 使用真实自有依赖项的集成测试，37–39
  - 使用真实第三方依赖项的集成测试，54–64
- 外部依赖项替身，*参见* 依赖项替身（测试替身）
- ExUnit，xiv, 4–9
  - 内置测试覆盖率，228–230
  - 启动受监督进程，78–79
  - 停止受监督进程，79
  - 测试用例，223–224
  - 测试生命周期，221–226
- ExUnit.after_suite/1 回调，222–223
- ExUnit.Callbacks.start_supervised!/1 函数，79
- ExUnit.Callbacks.start_supervised/1 函数，78
- ExUnit.Callbacks.stop_supervised!/1 函数，79

## 索引

ExUnit.Callbacks.stop_supervised/1 函数，79
ExUnit.run/0 函数，222
ExUnit.start/1 函数，221–222
ExUnitProperties 库，201
ExVCR 库，60–63

进程生命周期，控制，77–80
单例资源，测试，89–93
ticks，发送，83–88

接口，作为接口的模块，40–42
隔离代码，3，25，另见依赖替身；依赖注入；纯函数

### F

用于测试设置的工厂，142–144
失败消息，见错误消息
伪造对象，44
夹具文件，15–17
Floki 库，176
函数式核心，隔离，71–77
函数，另见特定函数
- 匿名函数，14，29
- 与宏的比较，7
- 辅助函数，31–32，112–113，115–116，118–119，144，165
- 用于依赖注入的传递，26–29，41
- 纯函数，3，22–25，71–77
- 用于 Ecto 模式的反射函数，103，111
模糊匹配操作符，171

### H

辅助函数
- 自定义，165
- 移至工厂，144
- 用于自更新测试，112–113，115–116
- 在共享测试代码中，118–119
- 在测试中，31–32
HTTP API
- 端到端测试，65
- 探索性手动测试，98
- 基于属性的测试，211
- 使用磁带记录请求，60–63
- 发送真实请求，55
- 测试实际交互，54–64
- 选择测试方法，63–64
- 使用临时 HTTP 服务器测试，55–60
- 使用依赖替身测试，39–53
HTTP 应用程序，36–37，另见 Phoenix
HTTPPoison，55，61

### J

JSON 文件，15–17
JSON Web Tokens (JWT)，159
基于 JSON 的端点，使用 Phoenix，156–160
- 控制器，测试，157–158
- 编辑端点，测试，158–160
- 错误测试，162–164
- 插件，存在性，166–169
- 成功测试，164–166
- 更新端点，测试，160–161
JWT (JSON Web Tokens)，159

### G

gen all 宏，204–205
生成器，195–201
- 绑定，196–197
- 过滤，196
- 映射，196
- 通过其进行收缩，208
- 大小，197–201
GenServer，67–69
- 添加元素，测试，69，72
- 计算平均值，测试，71，74
- 回调，67–69
- 初始化，测试，69，75
- 隔离函数式核心，71–77
- 周期性操作，测试，81–89
- 进程崩溃，测试，93–100

### I

附带测试数据
- 与必要测试数据的比较，217–218
- 是否随机化，219–220
输入空间，192
集成测试，35–37
- 针对系统内组件，36–37
- 针对外部依赖，使用行为，43–44
- 针对外部依赖，使用依赖替身，39–43
- 使用真实的自有外部依赖，37–39
- 使用真实的第三方外部依赖，54–64

### L

列表推导式，7–8，18–19

### M

宏，与函数的比较，7
手动测试，xiii，98–99
mix test 命令，8，221
模拟对象，44–50
模块属性，5，17
Mox 库，44–53，82–93，162，176–177
Mox.expect/4 函数，86，88
Mox.stub/3 函数，84
Mox.stub_with/2 函数，90

### N

NotSkull 应用程序示例，157
- 基于 JSON 的端点，测试，158–162
- Phoenix Channels，测试，178–186
- 服务器渲染的 HTML，测试，169–177

### O

on_exit 回调，14–15
在线资源
- doctests，15
- Elixir 和 ExUnit，xvii
- 示例代码，xvii
- 宏，7
- Phoenix 库，155
- stream_data 框架，193
- sups 库，99
预言机模型模式，209–210
OTP，见 GenServer；监督者

为其设计属性，208–212
为其编写属性，190–192，201–205
重新实现其逻辑，212
通过其进行收缩，205–208
针对有状态系统，214–216
用于其的 stream_data 框架，193–195
其充分性，212–213
针对监督树，99
何时使用，219–220
纯函数，22
- 包含在黑盒中，3
- 重构至，23–25，71–77
- 单元测试，22–23

创建端点成功案例，测试，171–173
新端点，测试，170–171
第三方调用，测试，174–175
服务，第三方，见第三方 API 和服务
setup 块，11–13
setup 阶段，8，11，223–224
setup_all 块，13–17
共享状态
- 其 setup 阶段，8
- 其 teardown 阶段，9
共享测试代码，用例模板，118–120
冒烟测试模式，210–212
SMS 警报，81–89
SoggyWaffle 应用程序示例，xvi
- 自定义错误消息，19
- 其中的依赖替身，40–44
- 端到端测试，64–65
- 覆盖错误案例，21–22
- 其中的列表推导式，18–19
- 其中的模拟对象，45–50
- 其中的模块属性，5，17
- 通过参数传递依赖，26–32
- 使用 GenServer 的周期性操作，81–89
- 进程崩溃，测试，93–100
- 与第三方服务的真实交互，54–63
- 其中的 setup_all 块，15–17
- 单例资源，测试，89–93
- SMS 警报，81–89
- 其中的存根，45–48，50–51
- 覆盖成功案例，19
- 测试覆盖率，228–230
- 单元测试，5–8
有状态系统，基于属性的测试，214–216

### P

模式匹配，与断言，7–8
性能
- 运行时选择测试替身，52–53
- 并行运行测试的性能，224
Phoenix，155–157
- 其 ConnCase 测试用例，160–162
- 基于 JSON 的端点，156–169
- 其中的库，155
- 其中的插件，156
- 服务器渲染的 HTML，156，169–177
- Web 套接字 (Phoenix Channels)，156，177–186
Phoenix Channels，156，177–178
- 频道，测试，182–186
- UserSocket，测试，178–182
Phoenix LiveView，156
Plug 库，56，155–156
插件，156
- 测试，159
- 测试其存在性，166–169
Postgres 数据库，125–129
Process.send_after/3 函数，83
Process.sleep/1 函数，85
基于属性的测试，187–189
- 其优点，192，215
- 与基于示例的测试的比较，189–190
- 其数据生成，195–201
- 其失败，205–207
- 其输入空间，192

### Q

QA (质量保证)，xiii

### R

Ranch 库，155
随机化测试数据，另见基于属性的测试
- 使用 Enum.random/1 函数，29，191，218
- 何时使用，217–220
redirected_params/1 函数，173
反射函数，Ecto 模式，103，111
refute 宏，7
回归，xiii，2
repo 应用程序，126–129
RollingAverage 应用程序示例，67–69
- 添加元素，测试，69，72
- 计算平均值，测试，71，74
- 初始化，测试，69，75
- 隔离函数式核心，71–77
路由器，36–37

### S

模式，见 Ecto 模式
自更新测试，109–118
服务器渲染的 HTML，使用 Phoenix，156，169–170
- 创建端点错误案例，测试，175–177
stream_data 框架，193–195
- 数据生成，195–201
- StreamData.bind/2 函数，196–197，208
- StreamData.check/2 宏，202
- StreamData.integer/0 函数，195，198
- StreamData.list_of/1 函数，196
- StreamData.listof/1 函数，198
- StreamData.map/2 函数，196
- StreamData.resize/2 函数，199
- StreamData.scale/2 函数，199
- StreamData.sized/1 函数，200
存根，1，44–48，50–51
监督树
- 在应用程序级别，测试，88，90
- 为测试环境单独设置，91
- 启动，78
- 测试，94，97–100
监督者
- 启动，78–79
- 停止，79
- 测试，93，97–100
sups 库，99
系统模型，214–215
System.at_exit/1 函数，222

### T

表格测试（基于示例的测试），189–190，213
TDD (测试驱动开发)，2
teardown 阶段，9
- ExUnit.after_suite/1 回调，222–223
- on_exit 回调，14–15，224
测试用例，223–224
测试覆盖率，15–22，101，147，166，227–232
测试数据
- 必要的，218–219
- 使用 stream_data 生成，195–201
- 附带的，217–220
- 何时随机化，217–220
测试替身，见依赖替身（测试替身）
测试范围（黑盒），2–4，70–71，74，173
测试驱动开发 (TDD)，2
测试，另见 Ecto 查询；Ecto 模式；端到端测试；ExUnit；集成测试；OTP；Phoenix；进程；基于属性的测试；单元测试
- 作为文档，9
- 自动化，xiii
- Elixir 工具，xiv
- 执行，223–226
- 其中的期望，28，47，59–60，114，172
- 其中的辅助函数，31–32
- 生命周期，221–226
- 手动，xiii
- 组织，9–17
- 其中的随机化数据，29
- 原因，xiii，2
- 按需运行，222
- 范围（黑盒），2–4，70–71，74，86–89，173
- 自更新，109–118
- 共享测试代码，118–120
- 阶段，8–9
第三方 API 和服务
- 端到端测试，65
- 探索性手动测试，98
- 非 HTTP 服务，测试，64
- 基于属性的测试，211
- 使用磁带记录请求，60–63
- 沙盒或暂存区，55
- 发送真实请求，55
- 测试实际交互，54–64
- 选择测试方法，63–64
- 使用临时 HTTP 服务器测试，55–60
- 使用依赖替身测试，39–53
:timer.send_interval/3 函数，83
Twilio，81–89

### U

unique_constraint/2 函数，130，134
单元测试，1–4
- 创建，6–8
- 其中的自定义错误消息，19
- 覆盖错误案例，21–22
- 其中的期望，28
- 其中的辅助函数，31–32
- 其中的列表推导式，18–19
- 其中的模块属性，17
- 组织，9–17
- 运行，8
- 范围（黑盒），2–4
- 阶段，9
- 覆盖成功案例，19
- 覆盖用例，19–22
用户界面测试，测试阶段，9

### V

validate_inclusion/4 函数，133
validate_length/3 函数，133
validate_required/2 函数，133
validate_subset/4 函数，133
验证，Ecto，102，121–125
验证阶段，9，另见断言

### W

Web 套接字，使用 Phoenix，156，177–178
- 频道，测试，182–186
- UserSocket，测试，178–182
Web 服务器应用程序，见 Phoenix

# 感谢您！

您觉得这本书怎么样？请告诉我们。请花点时间通过电子邮件将您的反馈发送至 support@pragprog.com。告诉我们您的故事，您就有机会赢得免费电子书。请使用主题行“Book Feedback”。

准备好阅读下一本精彩的 Pragmatic Bookshelf 书籍了吗？请访问 https://pragprog.com 并使用优惠券代码 BUYANOTHER2021，在购买下一本电子书时享受 30% 的折扣。

在禁止、限制或不受欢迎的地区无效。请勿在水边使用电子书。如果皮疹持续，请咨询医生。本条款不适用于 *The Pragmatic Programmer* 电子书，因为它比 Pragmatic Bookshelf 本身还要古老。副作用可能包括知识和技能的提升、市场竞争力的增强以及深深的满足感。请定期增加剂量。

感谢您一如既往的支持，
The Pragmatic Bookshelf

![](img/3bf390407ac3b396ee2a5cff5577d705_251_0.png)

# Kotlin 与 Android 开发：Jetpack 实战

使用 Kotlin 和 Jetpack 提供的丰富工具、库和最佳实践，以现代方式开始构建原生 Android 应用程序。学习如何使用 Fragments 创建高效、健壮的视图，并通过 ViewModels 在视图之间共享数据。使用 Room 快速持久化有价值的数据，并利用 Kotlin 避免 NullPointerExceptions 和 Java 冗长的表达式。您甚至可以使用 Kotlin 协程优雅地处理异步 Web 服务调用。在构建两个功能齐全的应用程序的过程中，遵循详细、分步的指导，实现所有这些以及更多功能。

![](img/3bf390407ac3b396ee2a5cff5577d705_252_0.png)

Michael Fazio
(444 页) ISBN: 9781680508154. $49.95
https://pragprog.com/book/mfjetpack

# 学习编程（第三版）

现在学习如何为计算机编程比以往任何时候都更容易。现在每个人都可以学习为自己编写程序——无需任何先前经验。Chris Pine 采用了一种全面但轻松愉快的方法，在最少的繁琐或困扰中教授您计算机编程的基础知识。无论您是对新爱好还是新职业感兴趣，这本书都是您通往编程世界的门户。

![](img/3bf390407ac3b396ee2a5cff5577d705_252_1.png)

Chris Pine
(230 页) ISBN: 9781680508178. $45.95
https://pragprog.com/book/ltp3

# 直觉式 Python

开发者使用 Python 来驱动他们的项目，因为它强调可读性、易用性以及对精心维护的包和工具集的访问。该语言本身随着每个版本的发布而不断改进：用 Python 编写代码充满了可能性。但要维护一个成功的 Python 项目，您需要了解的不仅仅是语言本身。您需要工具和直觉来帮助您充分利用可用的资源。将本书作为您的指南，帮助您磨练技能，打造一个经得起时间考验的 Python 项目。

![](img/3bf390407ac3b396ee2a5cff5577d705_253_0.png)

David Muller
(140 页) ISBN: 9781680508239. $26.95
https://pragprog.com/book/dmpython

# 现代 CSS 与 Tailwind

Tailwind CSS 是一个令人兴奋的新 CSS 框架，它允许您通过组合简单的实用程序类来设计您的网站，从而创建复杂的效果。使用 Tailwind，您可以设置文本样式、在页面上移动元素、设计复杂的页面布局，并使您的设计适应从手机到宽屏显示器的各种设备。通过本书，您将学习如何利用 Tailwind 的灵活性和一致性，从排版的最小细节到网站的整体设计。

![](img/3bf390407ac3b396ee2a5cff5577d705_253_1.png)

Noel Rappin
(90 页) ISBN: 9781680508185. $26.95
https://pragprog.com/book/tailwind

# 精通 555 IC

学习如何使用基于经典“555”的简单而巧妙的电路来创建功能性小工具。这些项目将为您提供有关有用、基础电路的实践经验，这些经验将有助于您完成其他项目。这些鼓舞人心的设计甚至可能引导您开发出下一个伟大的产品。555 定时器振荡器集成电路芯片是世界上最受欢迎的芯片之一。通过巧妙的项目，您将获得关于如何使用 555 定时器的永久知识，这将伴随您一生。

![](img/3bf390407ac3b396ee2a5cff5577d705_254_0.png)

Cabe Force Satalic Atwell
(104 页) ISBN: 9781680507836. $19.95
https://pragprog.com/book/catimers

# 资源丰富的代码重用

重用编写良好、调试良好且经过充分测试的代码可以提高生产力、代码质量和软件可配置性，并减轻软件开发人员的压力。当您将代码组织成独立的模块化单元时，您可以将它们用作未来项目的构建块，并在需要时与其他程序员共享。了解七种代码重用模型的优缺点，以便您可以在任何开发阶段自信地重用代码。在两种最流行的现代编程语言 C 和 Python 中创建静态和动态库。使您的代码适应现实世界：远程部署共享函数，并构建使用远程过程调用访问它们的软件。

![](img/3bf390407ac3b396ee2a5cff5577d705_254_1.png)

Dmitry Zinoviev
(64 页) ISBN: 9781680508208. $14.99
https://pragprog.com/book/dzreuse

# The Pragmatic Bookshelf

The Pragmatic Bookshelf 以专业开发者为专业开发者撰写的书籍为特色。这些书延续了著名的 Pragmatic Programmer 风格，并继续获得奖项和热烈好评。随着开发变得越来越困难，Pragmatic Programmers 将提供更多书籍和产品，帮助您保持领先。

# 在线访问

**本书主页**
https://pragprog.com/book/lmelixir
本书的源代码、勘误表和其他资源。也欢迎给我们反馈！

**保持更新**
https://pragprog.com
加入我们的公告邮件列表（低容量）或在 Twitter 上关注我们 @pragprog，获取新书、促销、优惠券、热门提示等信息。

**新书与精选**
https://pragprog.com/news
查看最新的 Pragmatic 动态、新书和其他产品。

# 购买本书

如果您喜欢这本电子书，也许您会想要一本纸质版。平装本可从您当地的独立书店以及所有销售优质书籍的地方购买。

# 联系我们

| 在线订购： | https://pragprog.com/catalog |
| 客户服务： | support@pragprog.com |
| 国际版权： | translations@pragprog.com |
| 学术用途： | academic@pragprog.com |
| 为我们撰稿： | http://write-for-us.pragprog.com |
| 或致电： | +1 800-699-7764 |