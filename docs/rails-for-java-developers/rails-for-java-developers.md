# Java 开发者的 Rails 入门指南




## 读者对《面向Java开发者的Rails》的评价

每位Java开发者都应该接触来自不同语言的思想，而Ruby/Rails正是优秀思想的源泉。阅读这本书——它将帮助你学习Ruby和Rails，并为你提供可应用于Java的新思路。

- **David Bock**
  FGM公司联邦与商业部门技术总监

Stuart和Justin完成了一项我曾认为不可能的壮举：将Java开发者理解Ruby on Rails所需的所有知识浓缩于一处。在此之前，你至少需要阅读三本书（数千页）才能获得与这本优秀著作中同等程度的理解。他们显然深谙等式两端（RoR与Java），因此能够剔除无关内容，聚焦于重要主题。这本书不应仅仅是学习Rails者的必读物：每位Java开发者都将从Rails传授的重要经验中受益。

- **Neal Ford**
  Thoughtworks应用架构师/开发者

如果你是一名Java开发者，并希望探索Ruby on Rails，那么*这*就是你需要的书。Justin和Stu以Java开发者的视角，巧妙地揭示了Ruby和Ruby on Rails的复杂之处。不仅如此，这本书文笔极佳，读起来令人愉悦。

- **David Geary**
  《Graphic Java Swing》作者，《Core JavaServer Faces》合著者

Stu和Justin为Java开发者提供了一个独特的机会，通过一个熟悉且舒适的视角来呈现Rails技术栈，从而真正“理解”Rails。他们证明了Rails和Java并非必然互斥。

- **Ted Neward**
  《Effective Enterprise Java》作者

如果你是一名尝试学习Rails的Java开发者，这本书就是起点。没有比这更好的资源能让你快速掌握Rails、Ruby、Rake和ActiveRecord。

- **Mark Richards**
  IBM高级IT架构师

听一些人说，Java和Rails Web开发阵营之间存在紧张和竞争关系，但在我所处的位置看来并非如此。我认识的大多数愉快的Rails开发者都有长期的Java程序员背景，虽然我们热爱Java擅长的方面，但Java的Web开发仍有许多不尽如人意之处。Rails是一股令人愉悦的新鲜空气，我坚信这本书将为许多正在寻找更优Web应用构建方式的Java开发者打开视野。

- **Glenn Vanderburg**
  独立Ruby和Java顾问

### 前言

几年前我第一次遇见斯图尔特时，他正在做一个关于 Java 类加载器内部原理的演讲。当时，我刚完成在 Sun 公司关于 Java Servlet 规范和 Tomcat 的工作。在那项工作中，我熟悉了类加载这个主题，并了解到它充满了微妙的交互。这些交互非常复杂，有时会导致令人惊讶的结果。甚至大多数 Java 专家也没有深入掌握类加载器核心的一些问题。事实上，在我观看斯图特的演讲之前，我从未听到过核心 Java 团队之外的人完全正确地解释所有这些交互。然而，斯图做到了，并在他的演讲中用现实的例子清晰易懂地展示了这个主题的深度。

那次演讲之后，我上前祝贺斯图成功地讲透了他的主题。从那以后，我确保参加他做的每一次演讲。每一次都既有见地又引人入胜。贾斯汀是很久以后我才认识的，他也是如此。他对自己涉足的主题充满热情和知识，然后以一种有时自发且总是幽默的方式让他的解释变得生动。

一百年前，贾斯汀和斯图尔特会是那种摆弄最新内燃机的人，试图在简化它们的同时榨取更多性能。他们会找出空气流入和流出发动机的最佳方式，并可能在此过程中发明燃油喷射。同时，他们会在《大众机械》杂志上发表题为“优化油气混合物以提高马力”的文章。在当今世界，他们把时间花在钻研当今的热门改装技术上：软件。他们深入钻研，将其拆解，看看是什么让它运转，然后眼中闪着光向你展示它是如何工作的。

五年前，这两个人全身心投入 Java，研究它的运作原理，然后确保自己知道它是如何工作的，以便能够向他人解释他们的发现，并在此基础上构建解决方案。他们将同样的方法带到了 Rails。他们深入研究代码，找出 Rails 的运作机制。当被问到一个难题时，他们知道该去哪里查看代码库来找到答案，然后给出一个典型的解决方案。

我必须说，每次我看贾斯汀和斯图尔特谈论 Rails 和 Java 时，总会让我发笑——有时是会心一笑——因为他们和我一样，也经历了从 Java 到 Rails 的相同历程。我在从 Java 到 Ruby 和 Rails 的旅程中所经历的一切，他们也都遇到过。

我想不出有谁比他们更适合成为你们的向导，来弥合 Java 和 Rails 之间的鸿沟。更重要的是，他们有能力帮助你们自己实现这个跨越，而且他们所采用的方式真正体现了第三章的标题：*Java 人眼中的 Ruby*。这是一个章节的愚蠢标题，但它恰恰体现了他们的工作方式。他们将为你提供成为一名胜任的 Rails 程序员所需的精髓，而无需改变你本身。换句话说，你交到了好运。

*詹姆斯·邓肯·戴维森*
*2006 年 12 月*
Apache Ant 和 Apache Tomcat 创始人

### 序言

Ruby on Rails 是一个用于开发 Web 应用程序的全栈框架。Rails 包含了许多在 Java 世界中熟悉的优秀思想：模型-视图-控制器模式、单元测试、敏捷开发、ActiveRecord 模式等等。同时，Rails 挑战了许多标准实践：Rails 不是使用成堆的 XML 配置文件，而是尽可能依赖约定。Rails 用动态语言 Ruby 构建，并作为源代码部署。

但让我们暂时抛开技术细节。这一切之所以重要，是因为 Rails 程序员正在*快速地完成任务*。Rails 程序员已经对开发者生产力做出了（并证实了）一些惊人的声明。他们也玩得很开心。

Java 程序员应该对这个暴发户感到警惕吗？绝对不应该。Java 程序员有独特的优势来利用 Ruby on Rails。本书将解释如何开始。

### 谁应该阅读本书？

本书面向所有 Java 程序员。好吧，让我们缩小一点范围。本书面向两类 Java 程序员：

-   那些想用 Ruby 和 Rails 编程的人
-   那些不想的人

对第一类人：我们写这本书是因为我们热爱 Java，也热爱 Rails。我们相信 Java 程序员有独特的优势来利用 Rails，因为 Java 程序员经历过 Rails 中许多好（有时是有争议的）想法背后的奋斗历程。

对第二类人：Rails 并非适用于一切，就像任何其他工具一样。然而，Rails 是一个如此有趣的工具，Ruby 与 Java 在如此多迷人的方面有所不同，以至于我们认为它是你能学习的、用以完善你技能组合的最佳补充。

对两类人：我们写这本书玩得很开心，因为我们与读者你们共享一种共同的语言。通过假设对 Java 语言和模式有共同的词汇，我们能够快速进入主题的核心。我们相信，逐页比较，这是一本比任何通用书籍都更适合 Java 开发者的书。是的，这是在吹牛，而且我们是在夸耀你们，我们 Java 开发者同行。感谢你们为建立行业知识基线所付出的所有努力，我们希望在此基础上有所建树。

### 为什么是这本 Rails 书？

市面上有很多 Rails 书。本书与众不同的一个方面是我们的 Java 背景。我们关注的是那些对 Java 开发者来说将会有所不同、新颖且有趣的部分。

第二个不同之处在于我们强调 Rails 是一个生态系统，而不仅仅是一个框架。作为 Java 开发者，你习惯于围绕你的编程语言有一个庞大的生态系统。你拥有出色的 IDE、监控工具以及适用于各种情况的组件。Rails 也有生态系统——虽然不如 Java 的大，但仍然重要。在本书中，我们不会花太多时间详细讨论 Rails 中每一个随意的 API 细节。相反，我们展示关键点，然后进入生态系统，展示这些关键点是如何被使用、扩展，有时甚至被替换的。

### 谁应该阅读其他书？

本书是为想学习 Ruby 和 Rails 的经验丰富的 Java 程序员准备的参考书。这不是一本每章都带你构建某个示例应用的教程。对于教程以及 Ruby 语言的通用介绍，我们推荐《Programming Ruby》[TFH05]。对于 Rails 的教程和介绍，我们推荐《Agile Web Development with Rails》[TH06]。

本书不是为考虑 Ruby 项目的管理者准备的 Java 和 Ruby 比较。对此，我们推荐《From Java to Ruby: Things Every Manager Should Know》[Tat06]。

本书不是给非程序员的入门读物；对于这种情况，我们推荐《Learn to Program》[Pin06]。

#### 为什么选择 Ruby on Rails？

Rails 让程序员高效且快乐。此外，我们发现使用 Ruby 比使用任何其他主流语言更能锻炼我们的思维。如果你想在饮水机旁开始一场关于 Ruby 和 Rails 优点的对话，这里有几个谈资：

-   *全栈 Web 框架。* Rails 包含了你需要的一切：模型-视图-控制器、ORM、单元测试以及构建和部署自动化。由于一切紧密集成，入门非常简单。
-   *固执己见的软件。* Rails 的设计目的不是让你做任何事。它的设计是帮助你做*正确的事*。
-   *约定优于配置。* 前两点的危险在于你可能无法自定义框架以满足你的需求。Rails 通过约定优于配置避免了这一点。Rails 的所有组件都通过约定联系在一起，但你可以在需要时随时覆盖这些约定。你可以按需付费，在必要时依赖约定，只覆盖你确切需要的部分。
-   *应用和配置使用同一种语言。* Rails 对配置和应用代码都使用 Ruby。Ruby 比 XML 更易于管理，并且当配置变得复杂时功能更强大。
-   *秘密武器是 Ruby。* Ruby 强大而优雅，它已成为我们大部分时间思考的语言。Ruby 包含了来自主流编程语言的优秀思想。作为 Java 程序员，你在理解 Ruby 对类、对象、继承和多态的处理方式方面具有先发优势。Ruby 还包含了 Smalltalk 和 Lisp 的许多特性，而这些是主流语言所缺少的。作为 Java 程序员，你会很高兴发现块、闭包、鸭子类型、元编程和函数式编程如何能使你的代码更具表现力和可维护性。Rails 是入门之径；Ruby 是让你上瘾之物。

#### 如何阅读本书

所有读者都应该完整阅读第 **1** 章，*Rails 入门*，位于第 **20** 页。本章包含快速设置环境的说明，以便你能够跟随所有的示例代码。



### Ruby 与 Rails 开发

接下来你需要做一个选择：先学 Ruby 还是先学 Rails？如果你是一个**自底向上**的学习者，看到一行代码非得完全弄懂才肯罢休，那就从 Ruby 章节开始（第 **2** 章，*Programming Ruby*，第 **38** 页；第 **3** 章，*Ruby Eye for the Java Guy*，第 **72** 页）。Ruby 与 Java 截然不同，甚至比语法层面所显示的差异更大。你的投入很快就会获得回报。

如果你是那种“先搞定事情”的类型，那就直接跳到 Rails 部分，它从第 **4** 章，*Accessing Data with ActiveRecord*，第 **96** 页开始，并贯穿全书的其余部分。当你看到感兴趣的 Ruby 惯用法时，总可以再回头查阅关于 Ruby 语言的章节。（如果你不知道某样东西的 Ruby 名称，只需查阅附录 **A**，第 **303** 页。该词典按照 Java 术语组织，并附有指向书中相关章节的指引。）

除此之外，你可以随意跳读。全书提供了大量的交叉参考，所以你不会迷失方向。

*请务必按照下一节的说明下载示例代码。* Ruby 和 Rails 能够实现交互式的开发体验，如果你跟着示例动手操作，将会学到更多东西。

### 如何获取示例代码

本书的示例代码使用 Rails 1.1.6 或更新版本<sup>1</sup> 以及 Ruby 1.8.4 或更新版本。书中所有的示例代码都可作为一个 zip 文件在线获取。<sup>2</sup>

示例代码包括两个 Rails 应用程序，分别名为 People 和 Rails XT。People 应用程序极其简单，演示了如何使用 Rails 为单个数据库表创建前端。我们将在本书中从头开始构建整个 People 应用程序。第 **1.2** 节，*Rails App in Fifteen Minutes*，第 **21** 页提供了设置 People 应用程序的说明。

Rails XT 代表 “Rails 探索性测试”。Rails XT 应用程序并没有一个统一的功能集来解决某个特定的问题域。相反，它是一个存放了数十个展示 Rails 能力的代码片段的“容器”。由于其异构的特性，Rails XT 需要多一些设置步骤。你不必为了入门而设置 Rails XT。当你需要设置时，可以参考第 98 页侧栏中的说明。以下是示例目录结构的快速概览：

-   **rails_xt**
    此目录包含 Rails 探索性测试（参见第 **1.6** 节，*Running the Unit Tests*，第 **32** 页）和 Quips 示例应用程序。除非另有说明，全书中的 Ruby 示例都应从此目录执行。

-   **java_xt**
    你将在全书中使用 Java 探索性测试。

-   **appfuse_people**
    你将在全书中使用 Java People 应用程序。

-   **junit4**
    任何需要 JUnit4 的测试都可以在此处找到。

-   **Rake**
    此目录包含第 **8** 章，*Automating the Development Process*，第 **233** 页中的 Rake 和 Ant 示例。

-   **hibernate_examples**
    此目录包含第 **4** 章，*Accessing Data with ActiveRecord*，第 **96** 页中的 Hibernate 示例。

Java 示例被分散到多个目录中以简化类路径管理。这样，你就可以只安装你需要的库。例如，要运行 java_xt 中的语言示例，你不需要安装 Struts、Hibernate 等等。

### 我们如何开发 Java 示例

这是一本关于两个世界的书：Java 编程的世界和 Rails 编程的世界。每当两个世界发生碰撞时，你都可以预期听到类似“Java 很烂，Rails 很棒……”（或反之）的言论。

在这里你不会听到这种论调。对我们来说，这就像一个木匠说“锤子很烂，锯子很棒。”木匠会使用很多工具，程序员也应该如此。更重要的是，这种对立的方式会限制一个重要的机会。当你有多种方法解决一个问题时，通过比较它们可以学到很多东西。

我们访问这个新世界（Rails）的目标是通过与我们共同的历史（Java）进行比较来学习。但我们共同的历史到底是什么？Ruby on Rails 是一个 Web 框架，这意味着你可以将它与 Java 世界中千千万万的事物进行比较。我们应该看 Java 吗？纯 Servlet？Servlet 加 JSP？像 Struts 这样老旧的 MVC 框架？像 Tapestry 这样丰富的组件框架？像 JSF 这样的 Java EE 标准架构？还是所有这些？

当我们需要一个与 Rails 比较的 Java 基线时，我们选择了 Struts、Hibernate 和 Axis。我们选择它们是因为我们仔细的统计研究表明，这些在 Java 开发者中最为知名。此外，我们将 Java 的使用限制在我们在实际项目中见到的典型技术。因此，本书中的代码对大多数 Java Web 开发者来说应该看起来很熟悉。

> （我们询问了很多人。）

这种方法的缺点是，“典型”和“熟悉”的 Java 代码不一定是最佳实践。所以，尽管这种方法对于教授 Rails 很有用，但它并不提供对 Java 最佳实践的全面回顾。（那是另一本书的主题。）由于篇幅限制，我们跳过了一些有趣的 Java 方法，但在章末包含了边注和参考文献。

许多 Java 示例都以 Matt Raible 出色的 AppFuse (http://www.appfuse.org) 为基础构建。AppFuse 是一个元框架，允许你使用所选的框架快速启动一个 Web 应用程序。如果你想将 Rails 与本书未涵盖的 Java 框架进行比较，AppFuse 是一个绝佳的起点。

### 致谢

我们要感谢我们的妻子 Joey 和 Lisa；没有你们，这一切都不会发生，或者不会如此有意义。我们还要感谢我们的大家庭。没有你们的爱与支持，这本书至少要拖到 2025 年才能完成。

感谢我们的审稿人：David Bock, Ed Burns, Scott Davis, Mark Richards, Ian Roughley, Brian Sletten, Venkat Subramaniam, Bruce Tate 和 Glenn Vanderburg。我们从未想过如此才华横溢、日程繁忙的一群人会为这个项目投入如此多的时间和精力。谢谢你们；这本书因此而更加出色。

感谢 Pragmatic Programmers：感谢你们建立了这样一家出版公司，能够按照这个时间表出版像这样的书。你们是完美的专业人士。

感谢 Relevance Gang：我们将开启一段激动人心的旅程。感谢你们的才智，感谢你们出色的工作，但最要感谢的是这有趣的氛围。

感谢 Pragmatic Studio：感谢你们引领潮流，将全国的 Ruby 和 Rails 人才聚集在一起。我们迫不及待地期待第一次 Rails Edge 会议。

感谢 No Fluff, Just Stuff Gang：感谢你们分享我们的“秘密生活”。我们对 Java（和 Ruby）的理解每个周末都在我们半地下的聚会中得到磨砺。

感谢 Jay Zimmerman：感谢你围绕优秀的人才和卓越的软件开发建立了一个社区。

感谢 James Duncan Davidson：感谢你传播 Mac 的理念。

感谢 Neal Ford：感谢你全方位的专业知识，从敏捷性和 DSL 一直延伸到美食和时尚。谁说我们必须专业化呢？

感谢 Bruce Tate：感谢你帮助启动我们的 Rails 咨询业务，并成为我们职业旅程中的伙伴。当乡村音乐还不酷的时候，你就很酷了。

感谢 Dave Thomas：你让你周围的每件事都变得更好，而且你在做这件事时充满乐趣。感谢你对 Ruby、Rails 以及我们工作的不可估量的贡献。

感谢 Jim Weirich：感谢你在 FlexMock 问题上的及时技术支持。

感谢 Al von Ruff：感谢你在互联网推测小说数据库（Internet Speculative Fiction Database）上的工作。<sup>3</sup> 作为读者，我们很享受它，我们特别感谢你让模式和数据可供本书中的一些示例使用。

感谢 Matt Raible：感谢 AppFuse。没有它，我们还会陷在 XML 配置文件的无底洞里。

感谢可口可乐、百事可乐、红牛、麦卡伦和乐加维林的伙计们：感谢为本书提供动力的饮品。我打赌你们猜不出哪些饮品对应哪些章节！

是的，我们既喝可口可乐也喝百事可乐。我们也既喜欢 Java 也喜欢 Ruby。

<sup>1</sup> 一些示例依赖 Rails 1.2 的功能，而截至本书写作时，该版本仍在开发中。这些示例在出现时会有标注。
<sup>2</sup> 参见 http://pragmaticprogrammer.com/titles/fr_rails4java/code.html
<sup>3</sup> http://www.isfdb.org



### 第一章

### Rails 入门

本章将展示如何安装 Rails 并快速构建一个小型 Web 应用程序。Rails 以其简单易用而闻名，请注意本章中你*不需要*做的事情。无需编写 XML 配置（实际上几乎不需要进行任何类型的配置）。对于简单的数据库应用程序，你甚至无需编写太多代码。

同时，“简单”并不意味着“不严肃”或“在质量上妥协”。请注意每个 Rails 项目从一开始就具有的质量导向。你会看到，即使是最简单的 Rails 应用程序，在启动时就已经具备了自动化测试、文档编写和其他产品自动化功能。当你的 Rails 应用程序开始变得复杂时，你将已经拥有所需的工具。

#### 1.1 设置 Ruby 和 Rails

在所有主流操作系统上设置 Ruby 和 Rails 都很简单。如果你喜欢从头开始构建自己的软件工具，当然可以使用 Ruby 和 Rails 来做。但你不必这样做。Rails 爱好者已经创建了预打包解决方案，安装你需要的所有入门工具。

**在 Windows 上**

在 Windows 上，Instant Rails[^1] 提供了一个自包含的 Rails 环境。Instant Rails 包括 Ruby、Rails、Apache 和 MySQL，全部在一个独立于机器上任何其他安装的沙箱中。Instant Rails 是试用本书中代码的完美、无风险环境。感谢 Curt Hibbs 和所有参与制作 Instant Rails 的人员。

[^1]: http://instantrails.rubyforge.org

**在 Mac 上**

在 Mac 上，Locomotive[^2] 是一个自包含的 Rails 环境。与 Windows 上的 Instant Rails 类似，Locomotive 包含了运行本书代码所需的一切，并将其与机器上的其他所有内容隔离开来。非常感谢 Ryan Raaum 提供了这个工具。

[^2]: http://locomotive.raaum.org

Rails 依赖于 Ruby，而当前版本的 Mac OS X 包含一个稍微过时的 Ruby 版本，即 1.8.2。大多数开发者迟早会安装更新的版本。当你决定升级你的 Ruby 安装时，MacPorts[^3] 提供了一种简单的方法来构建更新版本的 Ruby。

[^3]: http://www.macports.org/

下一个版本的 Mac OS X，10.5（Leopard），将已经预装了 Rails。太棒了！

**在 Linux 上**

如果你运行的是 Linux，你知道如何从网络上获取软件。从 Rails Wiki[^4] 开始，找到适用于你的 Linux 发行版的说明。

[^4]: http://wiki.rubyonrails.com/rails/pages/GettingStartedWithRails

本书中的所有示例都将假设使用 MySQL 作为数据库。Locomotive 和 Instant Rails 都会为你安装一个隔离的 MySQL 实例。如果你使用的是 Linux，Rails Wiki 上列出的说明将告诉你如何设置数据库。

#### 1.2 十五分钟创建 Rails 应用

使用 Rails，你可以通过脚手架代码生成器几乎瞬间构建一个简单的 Web 应用程序。本节将引导你在大约十五分钟内创建一个功能完整的 Web 应用。你将创建一个简单的、基于表单的应用程序，用于创建、读取、更新和删除人员信息。我们不会在这里详细解释步骤——本书的其余部分会做这件事——但你可以在本节末尾找到指向更详细讨论以下代码示例各方面的章节的提示。

在某个临时目录中开始，创建一个名为 people 的 Rails 应用程序：

```
$ cd ~/temp
$ rails people
        create  
        create  app/controllers
        create  app/helpers
        (...dozens more create lines...)
        create  log/development.log
        create  log/test.log
```

切换到 people 目录。所有 Rails 支持脚本都假定你位于 Rails 项目的顶层目录，因此所有后续步骤你都应该留在 people 目录中：

```
$ cd people
```

创建两个数据库，分别命名为 people_development 和 people_test。[^5]

[^5]: 警告：以下说明假设使用 MySQL，并且 root 账户没有密码。你可以将这些说明转换为其他数据库/账户/密码组合，但请不要这样做！设置数据库可能比开始使用 Rails 更难，因此严格按照脚本操作会更简单。

```
$ mysql -u root
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 1 to server version: 4.1.12-standard

Type 'help;' or '\h' for help. Type '\c' to clear the buffer.

mysql> create database people_development;
Query OK, 1 row affected (0.30 sec)
mysql> create database people_test;
Query OK, 1 row affected (0.30 sec)
mysql> exit
Bye
```

创建一个 ActiveRecord 模型对象。（注意在 Windows 上你需要显式指定 Ruby 解释器，例如使用 `ruby script/generate` 而不是简单的 `script/generate`。）

```
$ script/generate model Person
        exists  app/models/
        exists  test/unit/
        exists  test/fixtures/
        create  app/models/person.rb
        create  test/unit/person_test.rb
        create  test/fixtures/people.yml
        create  db/migrate
        create  db/migrate/001_create_people.rb
```

注意模型文件命名为 `person`，但测试夹具文件（可能包含多个人员记录）命名为 `people`。Rails 努力使语言听起来像人们日常的说话方式，并在适当时自动使用单词的单数或复数形式。

编辑 `db/migrate/001_create_people.rb` 文件，使 setup 部分如下所示：

```
def self.up
  create_table :people do |t|
    t.column :first_name, :string
    t.column :last_name, :string
  end
end
```

回到控制台，通过运行 `rake db:migrate` 任务来更新数据库。Rake 是一个自动化工具，类似于 Java 的 Ant：

```
$ rake db:migrate
(in /Users/stuart/temp/people)
== CreatePeople: migrating =================================
-- create_table(:people)
   -> 0.1449s
== CreatePeople: migrated (0.1462s) =======================
```

生成脚手架：

```
$ script/generate scaffold Person
exists app/controllers/
(...lots of output snipped...)
create public/stylesheets/scaffold.css
```

运行你的应用程序：

```
$ script/server
=> Booting lighttpd (use 'script/server webrick' to force WEBrick)
=> Rails application started on http://0.0.0.0:3000
=> Call with -d to detach
=> Ctrl-C to shutdown server (see config/lighttpd.conf for options)
```

现在浏览 http://localhost:3000/people。你应该能看到一个简单的、基于表单的应用程序，用于创建、读取、更新和删除人员信息，如下一页图 1.1 所示。

试用几分钟，确保一切正常工作。脚手架并不漂亮，但它用很少的工作提供了大量功能。如果你回顾一下刚才经历的步骤，只有两行代码，而这两行是用于创建模型对象的。如果你已经有一个数据库模式，那这两行也会消失，你将拥有一个零行手写代码就能运行起来的 Web 应用程序。

![](img/41556f46d2c2137e72c0ca35a2b6254a_23_0.png)

图 1.1：Rails 脚手架

现在，让我们为你的应用程序运行自动化测试：

```
$ rake
(in /Users/stuart/temp/people)
/bin/ruby -Ilib:test [snip] "test/unit/person_test.rb"
Loaded suite [snip]
Started
.
Finished in 0.093734 seconds.

1 tests, 1 assertions, 0 failures, 0 errors
/bin/ruby -Ilib:test [snip] "test/functional/people_controller_test.rb"
Loaded suite [snip]
Started
........
Finished in 0.337262 seconds.

8 tests, 28 assertions, 0 failures, 0 errors
```

这很有趣，因为我们还没有编写任何测试。当你运行 `script/generate scaffold` 时，Rails 为你生成了一些测试。更早之前，当你第一次运行 `rails people` 时，Rails 创建了一个构建脚本（Rakefile），该脚本会在运行 rake 时自动运行测试。Rails 通过从第一天就建立测试环境来帮助你测试项目。

我们不想过度推销脚手架，因为它只是 Rails 的一小部分。但“蛋糕上的糖霜”正是你最先品尝到的部分。本书的其余部分是关于蛋糕本身：优雅的模型-视图-控制器设计，对“约定优于配置”的巧妙运用，以及一系列使 Rails 效率惊人的设计选择和方法。



##### 乔问...

##### Rails 只是另一个代码生成器吗？

如果你看过任何简短的 Rails 演示，你可能已经见过有人生成 Rails 脚手架。由于脚手架很适合作为演示软件，人们很容易认为 Rails 主要是关于生成代码。没有什么比这更离谱的了。虽然脚手架可以帮助你快速搭建起应用的骨架，但到你的应用完成时，它很可能已经消失了。事实上，许多经验丰富的 Rails 开发者根本不会使用脚手架。

如果刚才我们快速浏览过的任何步骤让你特别感兴趣，下面是一份指南，告诉你可以在哪里找到更详细的介绍：

```
rails people
```

- 第 1.1 节，*设置 Ruby 和 Rails*，第 20 页

```
create database people_development
```

- 第 1.7 节，*Rails 环境*，第 32 页

```
script/generate model Person
```

- 第 4 章，*使用 ActiveRecord 访问数据*，第 96 页

```
editing db/migrate/001_create_people.rb
```

- 第 4.2 节，*使用迁移管理数据库模式版本*，第 100 页

```
rake db:migrate
```

- 第 4.2 节，*使用迁移管理数据库模式版本*，第 100 页

```
script/server
```

- 第 1.9 节，*Rails 支持脚本*，第 36 页

```
rake
```

- 第 8 章，*自动化开发流程*，第 233 页

##### 1.3 Rails 开发周期

在 Rails 中，开发周期经过精心设计，旨在最大限度地减少中断。你修改代码，然后刷新浏览器查看更改。仅此而已。无需编译、部署或重启服务器。这个简单的周期对生产力产生了两个巨大的影响。首先，工作进展更快。既然你不必等待查看更改的结果，你就会做更多的更改，等待更少。其次，也更为微妙的是，*你边做边学得更多*。在 Rails 中，很容易"尝试一下"，并在进行过程中做一些小实验。在那些开发周期更复杂的环境中，这些小实验根本不会发生。

让我们看看实践中的效果。我们将对 People 应用做一些改进。如果你的应用没有还在运行，请用 `script/server` 重新启动它。我们将在进行一系列更改时保持应用持续运行。

我们的 People 应用没有做任何数据验证。如果你创建一个名字和姓氏都为空的人，它会欣然在数据库中存储一条虚假的记录。验证对 Web 应用至关重要，而 Rails 让验证变得简单。要添加验证，请打开文件 `app/models/person.rb`。编辑文件使其如下所示：

```ruby
class Person < ActiveRecord::Base
  validates_presence_of :first_name, :last_name
end
```

`validates_presence_of` 部分要求名字和姓氏都必须存在；也就是说，它们不能是空值。现在，在浏览器中访问 `http://localhost:3000/people/new`，并尝试创建一个没有名字的人。当你点击创建时，你将看到一个类似下一页图 1.2 中的错误消息。

当你向模型添加验证时，它们的效果会自动传播到视图，无需额外的工作。验证在第 4.5 节，*验证数据值*，第 113 页有详细介绍。

接下来，让我们对人员列表视图做一个更改。如果你浏览到 `http://localhost:3000/people/list`，你应该能看到一个人员列表。我们可以通过添加一个搜索框使列表更有用。打开文件 `app/views/people/list.rhtml`，并在 `<h1>Listing people</h1>` 之后插入以下代码：

```erb
<%= start_form_tag('', :method=>'get') %>
  People named:
  <%= text_field_tag 'search', @search %>
  <%= submit_tag 'Find'%>
<%= end_form_tag %>
```

#### 新用户

![图 1.2：表单验证](img/41556f46d2c2137e72c0ca35a2b6254a_26_0.png)

`<%= %>` 内的代码是嵌入式 Ruby，我们将在第 6 章，*使用 ActionView 渲染输出*，第 167 页中介绍。目前，如果你刷新浏览器到 `http://localhost:3000/people/list`，你应该能看到一个类似下一页图 1.3 所示的搜索表单。当然，搜索表单并不会改变应用程序的行为。无论你搜索什么，列表都会显示所有人员（或者至少显示前十条）。要改变应用程序的行为，你需要修改控制器中的一个 action 方法。打开文件 `app/controllers/people_controller.rb`，并找到 `list` 方法：

```ruby
def list
  @person_pages, @people = paginate :people, :per_page => 10
end
```

如果用户没有指定搜索词，该方法应该继续按原样工作。如果有搜索词，我们将友好地同时比较名字和姓氏。用这个扩展版本替换 `list` 方法：

```ruby
Download code/people/app/controllers/people_controller.rb
def list
  @search = params[:search]
  if @search.blank?
    @person_pages, @people = paginate :people, :per_page => 10
  else
    query = ['first_name = :search or last_name = :search',
             {:search=>@search}]
    @person_pages, @people = paginate :people,
                      :per_page => 10, :conditions=>query
  end
end
```

![图 1.3：搜索表单](img/41556f46d2c2137e72c0ca35a2b6254a_27_0.png)

现在，刷新你的 `http://localhost:3000/people/list` 视图，如果还没有添加几个人，就添加几个。然后尝试一些搜索词。列表应该会自动收缩，只显示匹配的名称。控制器在第 5 章，*使用 ActionController 协调活动*，第 133 页有详细介绍。

正如 Rails 中常见的情况一样，重要的是这里*没有*的东西。我们除了刷新浏览器外，不需要做任何其他事情来测试我们的更改。我们的更改本身就很精简且切中要点。我们不需要告诉 Rails 如何将 URL 转换为控制器方法，如何将模型连接到视图，或者如何为控制器 action 找到正确的视图。Rails 中几乎所有东西都有默认值，你只需要在希望覆盖默认值时进行配置。

##### 1.4 在线文档中查找信息

- 所有 Rails 开发者都应该收藏这些文档网站：

  - http://api.rubyonrails.org
    整个 Rails API 的最新文档。
  - http://www.ruby-doc.org/
    Ruby 文档元站点。指向库文档、书籍、培训等的指针。
  - http://www.ruby-doc.org/core
    Ruby 核心文档（大致类似于 java.lang、java.io 和 java.util）。
  - http://www.ruby-doc.org/stdlib/
    Ruby 标准库文档。它大致类似于 JDK 中不在上述包中的所有内容。

Ruby API 文档通常以 RDoc 格式呈现。RDoc 类似于 Javadoc；两个工具都通过读取源代码和嵌入式注释来构建文档。

Rails 包含 Rake 任务，可在本地机器上构建文档文件。从任何 Rails 项目中，你可以通过运行 `rake doc:app` 来构建文档。这将在你项目的 `doc/app/index.html` 创建一个顶层文档文件。我们在第 8 章，*自动化开发流程*，第 233 页详细介绍了 Rake。

##### 1.5 编辑器和 IDE

用于 Ruby 和 Rails 的 GUI 工具（如 IDE）与 Java 的同类工具相比还很初级。但它们比记事本要好。以下是一些提示：

> 1997 年，Java IDE 与 C++ 的同类工具相比还很初级。

- **TextMate (仅限 Mac)**
  如果你愿意花钱，就买 TextMate。⁶ 它具有 Emacs 的大部分功能和可定制性，加上原生 Mac 应用的 GUI 知识。

- **Radrails (跨平台，开源)**
  Radrails (http://www.radrails.org/) 构建在 Eclipse 之上，⁷ 因此它几乎可以在任何地方运行。如果 Eclipse 已经是你 Java 开发的首选 IDE，它将是一个完美的选择。

- **IntelliJ IDEA (跨平台)**
  IntelliJ IDEA ⁸ 预计将通过一个 IDEA 6.0 插件支持 Rails。我们还没有用过它，但我们寄予厚望。IDEA 是我们 Java 开发的首选 IDE。

- **老派...**
  vim 有一个很好的 Rails 插件。⁹ Emacs 也有一个 Rails minor mode。¹⁰

---

⁶. http://macromates.com/
⁷. http://www.eclipse.org
⁸. http://www.jetbrains.com/idea/
⁹. http://www.vim.org/scripts/script.php?script_id=1567
¹⁰. http://rubyforge.org/projects/emacs-rails/



#### 1.6 运行示例

下载示例代码的说明在第16页。本书中的示例代码有三种形式：

-   可以直接在irb（Ruby交互式Shell）中运行的极简示例
-   可以使用`ruby`命令运行的独立Ruby程序
-   可以使用各种`script/*`命令启动的Rails应用程序和支持脚本，这些命令在每个Rails项目中都自动包含

运行每种示例的详细说明将在以下章节中出现。我们强烈建议你在手边有一个可操作的环境中阅读本书。Ruby最大的优点之一就是易于亲手尝试。

##### 运行irb示例

irb是交互式Ruby Shell。在已安装Ruby环境的情况下（参见第20页的1.1节“设置Ruby和Rails”），你可以通过输入`irb`来启动交互式Shell。你会看到一个提示符，在这里可以输入Ruby代码。这个提示符是可配置的，但在你的系统上默认可能看起来像这样：

```
$ irb
irb(main):001:0>
```

从irb提示符开始，你可以输入Ruby代码，例如`puts("hello")`：

```
Download code/rails_xt/sample_output/hello.rb
irb(main):001:0> puts("hello")
hello
=> nil
```

前面的Shell显示了以下内容：

-   你输入的Ruby代码（第1行）
-   控制台交互（第2行）
-   最后一条语句的返回值（第3行）

除非另有说明，本书中的所有irb示例都是自包含的，并展示了你需要输入的所有Ruby代码。为了简洁起见，我们经常省略与当前要点无关的控制台输出和返回值。

也可以输入更长的代码块，例如这个三行的`if...end`块：

```
irb(main):002:0> if true
irb(main):003:1>   puts "tautology"
irb(main):004:1> end
tautology
=> nil
```

如果你像我们一样经常打字出错，也可以将多行代码粘贴到irb中。当代码变得足够长，不方便在irb中输入时，你会想要切换到完整的Ruby程序。

##### 运行Ruby示例

除非文本中另有说明，本书的所有Ruby示例都来自`rails_xt/samples`目录。因此，如果你看到以下命令：

```
$ ruby foo.rb
```

你可以在解压示例代码后，在`rails_xt/samples`目录内执行相同的命令。

##### 运行Rails示例

示例包括一个位于`rails_xt`目录中的Rails应用程序。除非另有说明，所有Rails命令都应在此目录中运行。当你看到一个以`script`开头的命令，例如`script/console`或`script/server`时，请从`rails_xt`目录运行该命令。

`script/console`命令尤其重要。它为你提供了一个交互式Ruby Shell，Rails和你的应用程序环境已经加载完毕。尝试从示例代码中的`rails_xt`目录运行`script/console`。

```
$ script/console
Loading development environment.
>> puts "Hello"
Hello
```

这就像irb，但现在你也可以调用Rails API方法。例如，你可以询问Rails正在使用哪个数据库：

```
>> ActiveRecord::Base.connection.current_database
=> "rails4java_development"
```

`script/console`中的默认提示符是`>>`。当你在本书中看到此提示符时，你应该能够在`rails_xt`目录中使用`script/console`运行相同的代码。

##### 运行单元测试

我们将本书中的大部分代码编写为*探索性测试*。探索性测试是为了学习、教学和探索而编写的单元测试。示例代码应该被测试，原因与测试任何其他东西一样：我们（和你！）可以快速验证代码是否正确工作。

除了在测试章节外，你不需要运行单元测试来跟随本书，我们通常也不会在文本中引入它们使文章显得杂乱。例如，以下是第**4.8**节“防止N+1问题”（第**130**页）中的代码，展示了Hibernate中N+1问题的解决方案：

```
Download code/hibernate_examples/src/TransactionTest.java
Criteria c = sess.createCriteria(Person.class)
    .setFetchMode("quips", FetchMode.JOIN);
Set people = new HashSet(c.list());
```

这就是你在书中会看到的代码，它展示了正在讨论的要点。注意，代码清单以文件名开头。如果你在示例代码中找到该文件，你会发现代码后面紧跟着断言，证明代码按预期工作：

```
assertEquals(2, people.size());
sess.close();
for (Iterator iterator = people.iterator(); iterator.hasNext();){
  Person p = (Person) iterator.next();
  assertEquals(25, p.getQuips().size());
}
```

关于探索性测试（也称为*学习测试*）的更多信息，请参阅“我是如何学习Ruby的”\textsuperscript{11}和“测试驱动学习”\textsuperscript{12}。

#### 1.7 Rails环境

Web应用程序在三种截然不同的环境中运行：

-   在**开发环境**中，有开发人员在场。代码甚至数据架构往往会快速且交互式地更改。数据通常由开发人员临时创建，例如Foo街的John Smith。
-   在**测试环境**中，针对预封装的示例数据运行自动化测试。开发人员可能在场，也可能不在场。数据架构会定期被丢弃和重建，以保证测试具有一致的初始状态。
-   在**生产环境**中，代码和架构很少更改。数据库数据是真实且有价值的，开发人员很少在场。

在Java Web框架中，环境历来是临时性的：每个团队都使用一系列脚本和Ant任务来管理环境并在环境之间移动代码和数据，从而发展自己的环境。

在Rails中，环境是一等公民概念。每个应用程序从一开始就具备这三个环境。Rails环境用于选择数据库、日志文件目标、代码加载策略等。以下是Rails的一些环境默认设置：

##### 开发环境：

-   日志文件是`log/development.log`。
-   数据库是`{appname}_development`。
-   断点服务器已启用。
-   网页显示错误堆栈跟踪。
-   类在每次页面加载时重新加载。

##### 测试环境：

-   日志文件是`log/test.log`。
-   数据库是`{appname}_test`。
-   断点服务器已禁用。
-   网页显示通用错误消息。
-   类在启动时加载一次。

##### 生产环境：

-   日志文件是`log/production.log`。
-   数据库是`{appname}_production`。
-   断点服务器已禁用。
-   网页显示通用错误消息。
-   类在启动时加载一次。

你可以通过编辑相应的环境文件来更改环境默认值。环境文件以其控制的环境命名，例如用于开发环境的`config/environments/development.rb`。（你甚至可以通过将文件添加到`config/environments`目录来创建新的环境。）有一个顶级环境文件`config/environment.rb`，其中包含所有环境通用的设置。

值得浏览环境文件，以了解Rails提供的自动化功能。以下是一个片段：

```
Download code/people/config/environments/development.rb

###### 当你意外调用nil上的方法时记录错误消息。
config.whiny_nils = true

###### 启用script/breakpointer连接的断点服务器
config.breakpoint_server = true

###### 显示完整的错误报告并禁用缓存
config.action_controller.consider_all_requests_local = true
config.action_controller.perform_caching = false
```

最显著的一点是，配置本身就是Ruby。在Java Web应用程序中，代码是一种语言（Java），配置是另一种语言（XML）。在Rails应用程序中，Ruby常用于代码和配置两者。\textsuperscript{13}

让我们尝试修改Rails环境。尽管Rails对英语语法的理解相当好，但你可能认为它还不够好。为了试验Rails，你可以从任何Rails项目运行`script/console`，例如示例代码中`code/people`处的People应用程序。

```
$ script/console
Loading development environment.
>> "emphasize".pluralize
=> "emphases"
>> "focus".pluralize
=> "focus"
```

Rails环境包含一个足够聪明的复数化规则来处理"emphasize"，但对"focus"不行。我们可以向环境添加自己的复数化规则。我们将编辑`config/environment.rb`（这样我们的规则将在所有环境中可用）：

```
Download code/people/config/environment.rb

Inflector.inflections do |inflect|
  inflect.irregular 'focus', 'foci'
end
```

11. http://www.clarkware.com/cgi/blosxom/2005/03/18#RLT1
12. http://weblogs.java.net/blog/davidrupp/archive/2005/03/test_driven_lea.html
13. Rails配置的其他部分使用YAML（YAML不是标记语言），旨在比XML更易于阅读。我们在第9.3节“YAML与XML比较”（第261页）中介绍YAML。



现在你应该能够复数化()你的关注点了：

```
$ script/console
Loading development environment.
>> "focus".pluralize
=> "foci"
```

Rails 支持脚本和 Rake 任务会自动选择最合适的环境。例如，`script/console` 默认为开发环境，`rake test` 默认为测试环境。许多脚本会报告其运行的环境，以免你忘记：

```
$ script/console
Loading development environment.
```

可以轻松覆盖命令的环境。只需在前面加上 `RAILS_ENV=envname`。例如，你可能需要打开一个控制台连接到生产服务器以在那里排查问题：

```
$ RAILS_ENV=production script/console
Loading production environment.
```

#### 1.8 Rails 如何连接数据库

Rails 程序通过 ActiveRecord 库访问关系数据（参见第 4 章 *使用 ActiveRecord 访问数据*，第 96 页）。在 ActiveRecord 底层，有一个驱动程序层。你很少会自己直接调用驱动程序层，但可能需要为你的应用程序配置驱动程序。

数据库驱动程序配置位于文件 `config/database.yml` 中。此文件采用 YAML 格式。`database.yml` 中的顶层名称是 Rails 环境——默认情况下，它们是第 1.7 节 *Rails 环境*（第 32 页）中讨论的三个环境。每个顶层名称引入一组缩进的名称/值对，以配置特定环境的驱动程序。

Rails 根据你的应用程序名称加上环境名称来选择数据库名称。对于名为 Whizbang 的应用程序，初始的 `config/database.yml` 如下所示：

```
development:
  adapter: mysql
  database: whizbang_development
  # ...更多驱动程序设置...
```

14. 有关 YAML 的更多信息，请参见第 9.3 节 *YAML 与 XML 比较*（第 261 页）。

```
test:
  adapter: mysql
  database: whizbang_test
  # ...更多驱动程序设置...
production:
  adapter: mysql
  database: whizbang_production
  # ...更多驱动程序设置...
```

你可以根据需要通过编辑配置文件来覆盖数据库名称。一个常见的覆盖是去掉生产数据库名称中的 `_production` 部分。

在本书中，我们以 root 用户身份连接到 MySQL，且没有密码，因为这正是新 Rails 应用程序默认生成的确切设置。

#### 1.9 Rails 支持脚本

每个新的 Rails 应用程序都包含一个 `script` 目录，其中包含一组支持性 Ruby 脚本。`script` 类似于许多 Java 项目中的 `bin` 目录。这些脚本从 Rails 项目的顶层目录运行，如下所示：

```
stuthulhu:~/myproj stuart$ script/server
```

不要导航到 `script` 目录并在那里运行脚本。Rails 中的相对路径始终从项目顶层目录开始，在 Rails 中可通过 `RAILS_ROOT` 访问。

你在本章中已经看到了几个脚本：`script/console`、`script/server` 和 `script/generate`。所有脚本总结如下：

- **script/about**：描述 Rails 环境：Rails 库版本、`RAILS_ROOT` 和 `RAILS_ENV`
- **script/breakpointer**：是一个交互式 Ruby shell，当遇到 `breakpoint` 语句时会接管 Rails 应用程序
- **script/console**：是一个交互式 Ruby shell，可以访问你的 Rails 应用
- **script/destroy**：销毁由 `script/generate` 创建的代码（小心使用！）
- **script/generate**：从称为 *generator* 的模板创建起始代码
- **script/performance/benchmarker**：运行一行 Ruby 代码 *n* 次并报告执行时间
- **script/performance/profiler**：运行一行 Ruby 代码 *n* 次并报告在各种方法中花费的相对时间
- **script/plugin**：安装和管理插件（第三方扩展）
- **script/runner**：在你的应用程序环境中运行一行代码
- **script/server**：启动 Web 服务器和 Rails 应用程序

你现在知道了 Rails 应用程序的基本结构，以及一些可用于管理开发过程的工具。不过，你不会立即用到所有这些信息。相反，当你通读本书时，请将本章作为路线图。

在下一章，我们将带你深入探索 Ruby。现在花点时间学习一些 Ruby，本书的其余部分就会变得轻而易举。

## 第 2 章 编程 Ruby

对于 Java 程序员来说，Ruby 语法看起来相当陌生。本章的使命是解释 Ruby 语法及其支持的底层概念。你会很高兴地发现，许多底层概念与 Java 共享：Ruby 的字符串、对象、类、身份、异常和访问说明符可以轻松映射到 Java 中的对应部分。

### 2.1 基本类型

Java 将世界划分为基本类型和对象。基本类型表示各种范围和精度的数值（有时以非数值方式解释，例如作为文本字符或 `true/false`）。对象代表它们想表示的任何内容，由行为（方法）和状态（其他对象和/或基本类型）组成。本节介绍基本类型及其 Ruby 对应部分。

考虑 Java 基本类型 `int`：

```java
public void testIntOverflow() {
  int TWO_BILLION = 2000000000;
  assertEquals(2, 1+1);
  //天啊 -- 不是四十亿！
  assertEquals(-294967296 , TWO_BILLION + TWO_BILLION);
}
```

这个简单的例子中立即显现出三个因素：

- Java 变量是静态类型的。在第 2 行，关键字 `int` 表示 `TWO_BILLION` 必须是一个 int。编译器将强制执行此规定。
- Java 利用了我们都知道的一种语法：中缀数学运算。要计算一加一，你可以写显而易见的 `1+1`（第 3 行），而不是像 `1.plus(1)` 这样烦人的东西。
- 在第 5 行，二十亿加二十亿不等于四十亿。这是因为 Java 的基本类型被限制在内存中特定数量的位中，而四十亿需要太多的位来表示。

要表示任意大的整数，Java 使用 BigInteger 类：

```java
public void testBigInteger() {
  BigInteger twobil = new BigInteger("2000000000");
  BigInteger doubled = twobil.multiply(new BigInteger("2"));
  assertEquals(new BigInteger("4000000000"), doubled);
}
```

在这个例子中，BigInteger 与 `int` 有三个不同之处：

- 你不能用字面语法创建 BigInteger 实例。你不能写 `BigInteger b = 10;`，而是写 `BigInteger b = new BigInteger("10")`（第 2 行）。
- 你不能使用中缀数学符号。在第 3 行，你必须说 `a.multiply(b)` 而不是 `a*b`。
- 在第 4 行，二十亿乘以二*确实*等于四十亿。

Ruby 也知道如何操作整数。与 Java 一样，Ruby 需要做到以下几点：

- 强制类型安全
- 提供便捷的语法
- 在计算机（有限的）中流畅地处理人类对整数（无限的）的概念

Ruby 采用了截然不同的方法来实现这些目标：

```ruby
irb(main):010:0> 1+1
=> 2
irb(main):001:0> TWO_BILLION = 2*10**9
=> 2000000000
irb(main):002:0> TWO_BILLION + TWO_BILLION
=> 4000000000
```

- Ruby 中的一切都是对象，类型通常不需要在源代码中声明。所以，你不需要写 `int TWO_BILLION=...`，而是简单地说 `TWO_BILLION = ...`。没有编译器来确保 TWO_BILLION 真的是一个整数。
- Ruby 允许使用中缀数学语法（2+2）进行整数以及任何其他支持此语法的类型运算。
- 二十亿加二十亿*确实*等于四十亿，正如预期。

在幕后，Ruby 通过管理两种不同的类型来处理非常规大小的整数：用于具有便捷表示的小整数的 `Fixnum`，以及用于较大数字的 `Bignum`。可以找出实际使用的是哪种类型：

```ruby
irb(main):016:0> 1.class
=> Fixnum
irb(main):017:0> TWO_BILLION.class
=> Bignum
```

大多数时候你不会关心，因为 Ruby 会根据需要透明地使用合适的类型：

```ruby
irb(main):004:0> x = 10**9
=> 1000000000
irb(main):005:0> x.class
=> Fixnum
irb(main):006:0> x *= 100
=> 100000000000
irb(main):007:0> x.class
=> Bignum
```

注意 x 会根据需要平滑地从 Fixnum 转换到 Bignum。

我们可以为其他 Java 基本类型重复前面的比较，但这将是浪费空间，因为底层情况与 **int** 大致相同。以下是处理 Ruby 中数字类型时要记住的其他几个因素：

- 在 Ruby 中，数字类型始终是对象，即使它们有字面表示。像 Java 的 Float.isInfinite 这样的方法的等效方法是数字上的实例方法。例如：

```ruby
irb(main):018:0> 1.0.finite?
=> true
irb(main):019:0> (1.0/0.0).finite?
=> false
```

请注意，`finite?` 末尾的问号是方法名称的一部分。尾随的问号对 Ruby 没有特殊含义，但按照约定，它用于返回布尔值的方法。



### 2.1 数值类型

与 Java 类似，Ruby 会以各种合理的方式强制转换数值类型：

```ruby
irb(main):024:0> (1 + 1).class
=> Fixnum
irb(main):025:0> (1 + 1.0).class
=> Float
```

如果你尝试不合理操作，很快就会知道，因为 Ruby 会抛出异常：

```ruby
irb(main):027:0> (1.0/0)
=> Infinity
irb(main):028:0> (1/0)
ZeroDivisionError: divided by 0
```

关于字符类型的信息，请参阅下一节 2.2 *字符串*。关于布尔值，请参阅第 51 页的 2.5 节 *控制流*。

### 2.2 字符串

在 Java 中，字符串通常表示为双引号字面量。Java 的 `String` 实现为一个类，具有方法、字段和构造函数。

然而，由于字符串连接对于许多编程任务至关重要，`String` 也具有一些特殊能力。其中最重要的是使用 + 号进行连接：

![](img/41556f46d2c2137e72c0ca35a2b6254a_40_0.png)

```java
String name = "Reader";
print("Hello, " + name);
```

Ruby 的语法类似：

```ruby
irb(main):001:0> name = "Reader"
=> "Reader"
irb(main):002:0> "Hello, " + name
=> "Hello, Reader"
```

Java 字符串还有一个 format 方法，它使用类似 sprintf 的格式说明符：

```java
print(String.format("Hello, %s", name.toUpperCase()));
```

Ruby 提供了不同的格式化方法，使用一种称为*字符串插值*的字面语法。在双引号字符串内，`#{` 和 `}` 之间的文本会作为 Ruby 代码进行*求值*。

字符串插值

这类似于 Java Ant 中的 `${}` 属性展开。你可以使用字符串插值重写前面的示例：

```ruby
Download code/rails_xt/sample_output/interpolation.rb
irb(main):005:0> "Hello, #{name.upcase}"
=> "Hello, READER"
```

在 Java 中，你可以使用反斜杠转义来表示字符：

```java
print(String.format("Hello, \"%s\"\nWelcome to Java", name));
```

Ruby 也使用反斜杠转义：

```ruby
irb(main):008:0> puts "Hello, \"#{name}\"\nWelcome to Ruby"
Hello, "Reader"
Welcome to Ruby
```

在前面的 Ruby 和 Java 示例中，我们转义了字符串内的双引号字符（`\"`），以避免提前终止字符串。如果你转义很多字符，这种转义可能会让人阅读起来感到困惑：

```ruby
irb(main):009:0> puts "\"One\", \"two\", and \"three\" are all strings."
"One", "two", and "three" are all strings.
```

在 Ruby 中，你可以摆脱所有这些反斜杠转义。只需选择一个替代的字符串分隔符，例如 `{}`，方法是在字符串前加上 `%Q`：

```ruby
Download code/rails_xt/sample_output/quoting.rb
irb(main):011:0> puts %Q{"One", "Two", and "Three" are strings"}
"One", "Two", and "Three" are strings"
```

在 Java 中，单个字符用单引号表示。你可以通过 `charAt` 方法从字符串中提取单个字符：

```java
Download code/java_xt/src/TestStrings.java
public void testCharAt() {
    assertEquals('H', "Hello".charAt(0));
    assertEquals('o', "Hello".charAt(4));
}
```

Ruby 处理单个字符的方式不同。字符字面量以问号为前缀：

```ruby
irb(main):015:0> ?A
=> 65
irb(main):016:0> ?B
=> 66
```

Ruby 处理提取的方式也不同。例如，你可以调用名为 slice 的方法，但 Ruby 程序员通常更喜欢使用 `[]` 语法：

```ruby
irb(main):019:0> ?H == "Hello".slice(0)
=> true
irb(main):020:0> ?H == "Hello"[0]
=> true
```

使用 slice/[] 真正酷的地方在于，它能对各种参数执行合理的任务。你可以使用负偏移量从字符串末尾开始计数：

```ruby
irb(main):022:0> ?o == "Hello"[-1]
=> true
```

你可以通过传递两个参数来获取子字符串：

```ruby
irb(main):025:0> "Hello"[1,4]
=> "ello"
```

请求超出字符串末尾的字符会返回 nil：

```ruby
irb(main):026:0> "Hello"[1000]
=> nil
```

但是，尝试设置超出字符串末尾的字符会抛出异常：

```ruby
irb(main):009:0> "Hello"[1000] = ?Z
IndexError: index 1000 out of string
```

虽然插值很有用，但你不会在所有情况下都希望使用它。要关闭字符串插值，请使用单引号字符串代替双引号字符串：

```ruby
irb(main):028:0> "Hello, #{name.upcase}"
=> "Hello, READER"
irb(main):029:0> 'Hello, #{name.upcase}'
=> "Hello, \#{name.upcase}"
```

在 Java 中，你可以通过嵌入 `\n` 字符来创建多行字符串：

```java
print("one\ntwo\nthree");
```

嵌入的反斜杠在 Ruby 中也是合法的，但还有更简单的方法。Ruby 提供了一种称为 here document 或 *heredoc* 的显式多行字符串语法。

多行字符串以 `<<` 开头，后跟你选择的一个字符串。该字符串再次出现在行首以终止 heredoc：

```ruby
Download code/rails_xl/sample_output/heredoc.irb
irb(main):035:0> puts <<MY_DELIMITER
irb(main):036:0" one
irb(main):037:0" two
irb(main):038:0" three
irb(main):039:0" MY_DELIMITER
one
two
three
```

正则表达式提供了一种强大的语法，用于在字符串中查找和修改字符范围。例如，下面是一个 Java 方法，它使用正则表达式来屏蔽字符串中出现的任何四个字母的单词：

```java
Download code/java_xl/src/Bowdlerize.java
public static String bleep(String input) {
    return input.replaceAll("\\b\\w{4}\\b", "(bleep)");
}
```

Ruby 使用字面语法表示正则表达式，用 `//` 分隔。因此，Ruby 程序员可能会这样进行屏蔽：

```ruby
Download code/rails_xl/sample_output/regexp.irb
irb(main):041:0> 'Are four letter words mean?'.gsub(/\b\w{4}\b/, "(bleep)")
=> "Are (bleep) letter words (bleep)?"
```

gsub 方法用其第二个参数替换其第一个参数的所有匹配项。

注意，正则表达式本身在 Ruby 和 Java 版本中看起来略有不同。在 Ruby 版本中看到单个反斜杠的地方，Java 版本中有双反斜杠。Java 正则表达式是从 Java 字符串构建的，成对的反斜杠在字符串解析后转换为单个反斜杠。Ruby 正则表达式不经过临时的“字符串阶段”，因此单个反斜杠被直接表示。

### 2.3 对象和方法

在本节中，我们将展示如何通过调用对象的方法来使用对象。在第 57 页的 2.6 节 *定义类* 中，我们将展示如何定义你自己的对象类。

你已经在 2.2 节 *字符串*（第 41 页）中看到了一些对象和方法的例子。字符串只是对象的一种（类）：方法是由对象定义的代码，用于操作对象、返回结果值，或两者兼有。要在字符串或任何其他对象上调用方法，请附加一个点（`.`）、方法名称和括号，如 `()`。例如，要获取字符串的小写版本，在 Java 中，你可以使用以下代码：

```java
print("HELLO".toLowerCase());
```

Ruby 类似，只是括号是可选的：

```ruby
irb(main):047:0> "HELLO".downcase()
=> "hello"
irb(main):048:0> "HELLO".downcase
=> "hello"
```

方法通常有参数：对象使用的一个或多个额外信息片段。例如，Java 有一个 Math 对象，其中的 cos 方法接受一个参数，即以弧度为单位的角度：

```java
print(Math.cos(0));
```

在这种情况下，Ruby 版本可以完全匹配，因为 Ruby 也提供了 Math 对象。

```ruby
irb(main):051:0> Math.cos(0)
=> 1.0
```

在 Ruby 中，如果语法本身没有歧义，你可以省略参数周围的括号：

```ruby
irb(main):051:0> Math.cos 0
=> 1.0
```

在 Java 中，对象是*类型安全*的。对象知道它们能做什么，你不能要求它们执行它们没有的方法。以下代码在 Java 中会失败，因为字符串没有 cos 方法：

```java
print("hello".cos(0));
```

Ruby 对象也是类型安全的：

```ruby
irb(main):057:0> "hello".cos 0
NoMethodError: undefined method `cos' for "hello":String
	from (irb):57
```

#### 类型安全并不能确保正确性

类型安全是非常弱的保证，无法确保你的程序按预期工作。类型安全说你的部件是匹配的，而不是你选择了所有正确的部件。想象一下，你的汽车润滑系统里装满了橙汁。它在“类型安全”方面是符合的，因为润滑系统里装的是正确“类型”（液体），但我们不会建议你开着它。

回到我们的数学示例，如果你以为 Math.cos 期望的是度数而不是弧度呢？

```ruby
irb(main):067:0> Math.cos 180
=> -0.598460069057858
```

在前面的 Ruby 代码或其 Java 等效代码中，没有任何信息表明你的结果与预期大相径庭：

```ruby
irb(main):069:0> Math.cos Math::PI
=> -1.0
```

1999年9月，一个类似于这个问题的“小麻烦”摧毁了火星气候轨道器。一个基于英制单位而非公制单位的计算错误导致轨道器过于接近火星大气层而被摧毁。

解决这些类型安全问题的一种方法是添加更多的类型安全。与其使用原始类型，不如创建带有枚举中嵌入单位的值类型。没有一等语言支持，这会使代码更加笨拙。在 Ruby 中，更可能的方法是拥有良好的自动化测试。

虽然 Ruby 和 Java 都是类型安全的，但它们以不同的方式实现类型安全。Ruby 使用动态类型。对象携带类型信息，这些信息在运行时用于确定对象的合法方法集。Java 还提供静态类型：变量具有由 Java 编译器在*编译时*强制执行的类型。两种方法各有优点，这种差异将在本书中多次出现。

我们相信类型安全永远不可能完美。无论你多么严格地执行类型检查，类型错误仍然可能发生。请参阅当前页面侧边栏中的一些示例。



### 2.4 集合与迭代

计算机科学中充满了各种奇特的集合（数据结构）。作为通用语言，Java 和 Ruby 能够处理所有这些集合，但日常使用通常归结为三个核心关注点：

-   通过数字索引访问的有序集合，如数组
-   从键到值的快速映射，也称为 *字典* 或 *哈希表*
-   迭代，即对任何集合或数据流的通用遍历

接下来的章节将涵盖这些最常见的集合和迭代用法。

### 数组

Java 以两种方式处理集合：数组和集合类。数组是一种语言结构，用于存储某个基本类型或对象的固定大小集合。

集合类则处理对象，并实现了各种不同的数据结构。以下是一个简单的示例，它遍历程序参数数组，并将它们打印到控制台：

```
public class PrintArgs {
  public static void main(String[] args) {
    for (int n=0; n<args.length; n++) {
      System.out.println(args[n]);
    }
  }
}
```

以下是 Ruby 的等效代码：

```
ARGV.each {|x| puts x}
```

运行该程序会产生以下输出：

```
$ ruby samples/print_args.rb one two three
one
two
three
```

首先，我们来谈谈 Ruby 版本中 *没有* 什么：

-   Ruby 版本没有与 Java 的 PrintArgs 类等效的类。Ruby 程序以一个隐式的顶层对象开始，因此简单程序根本不需要定义任何类。
-   Ruby 版本没有 main 方法。Ruby 会执行遇到的任何代码，因此简单程序也不需要定义任何方法。
-   Ruby 的 `puts`（大致）等同于 Java 的 `System.out.println`。调用 `puts` 不需要显式的对象；它是在隐式的顶层对象上调用的。

现在，回到那一行代码。以下是 Ruby 的等效代码：

```
ARGV.each {|x| puts x}
```

Ruby 将 `ARGV` 作为一个命令行参数数组来填充。这行代码的其余部分执行以下操作：“从 `ARGV` 中依次取出每个元素。将其赋值给 `x`。然后执行花括号之间（以及 `|x|` 之后）的代码块。” 如果你想将一个代码块分布在多行，可以使用 `do...end`。以下是使用 `do...end` 的参数打印程序：

```
Download code/rails_xt/samples/print_args_long.rb
ARGV.each do |x|
  puts x
end
```

Ruby 数组有字面量语法，因此可以轻松地在行内创建：

```
irb(main):009:0> ['C', 'Java', 'Ruby'].each {|lang| puts "#{lang} is fun!"}
C is fun!
Java is fun!
Ruby is fun!
=> ["C", "Java", "Ruby"]
```

如果数组中的每个项都是一个单词，还有一种更简短的语法，即 `%w` 快捷方式：

```
irb(main):002:0> ['C', 'Java', 'Ruby'] == %w{C Java Ruby}
=> true
```

Ruby 数组对数学运算符有合理的响应方式：

```
Download code/rails_xt/sample_output/array_literals.irb
irb(main):002:0> [1,2] + [3]
=> [1, 2, 3]
irb(main):003:0> [1,2,3] * 2
=> [1, 2, 3, 1, 2, 3]
irb(main):004:0> [1,2,1] - [2]
=> [1, 1]
irb(main):005:0> [1,2] / 2
NoMethodError: undefined method '/' for [1, 2]:Array
	from (irb):5
```

Ruby 数组大小可调，并可以使用 `push` 和 `pop` 方法充当栈：

```
irb(main):006:0> skills = ['C', 'Java']
=> ["C", "Java"]
irb(main):007:0> skills.push 'Ruby'
=> ["C", "Java", "Ruby"]
irb(main):008:0> skills.pop
=> "Ruby"
```

### Java Map 与 Ruby Hash

Java 有几种 Map 的实现，Map 是管理键值对的集合。其中一种集合就是环境变量。那么，下面是一个枚举环境变量的简单程序：

```
import java.util.*;

public class PrintEnv {
  public static void main(String[] args) {
    Map map = System.getenv();
    for (Iterator it = map.entrySet().iterator(); it.hasNext();) {
      Map.Entry e = (Map.Entry) it.next();
      System.out.println(String.format("%s: %s", e.getKey(), e.getValue()));
    }
  }
}
```

以下是 Ruby 的等效代码：

```
irb(main):032:0> ENV.each {|k,v| puts "#{k}: #{v}"}
TERM_PROGRAM: Apple_Terminal
TERM: xterm-color
SHELL: /bin/bash
ANT_HOME: /users/stuart/java/apache-ant-1.6.2
...lots more...
```

Ruby 将 `ENV` 设置为环境变量。之后，通过 `each` 进行迭代。这次，代码块接受两个参数：`k`（键）和 `v`（值）。代码块是一种完全通用的机制，可以接受任意数量的参数。使用代码块进行迭代的函数通常会向代码块传递一个或两个参数，正如你所看到的。

大多数管理键值对的 Ruby 对象都是 Hash 的实例。像数组一样，哈希表也有字面量语法：

```
irb(main):037:0> dict = {:do => "a deer", :re => "a drop of golden sun"}
=> {:do=>"a deer", :re=>"a drop of golden sun"}
```

花括号引入一个哈希表。键和值由 `=>` 分隔，对之间用逗号分隔。你可以使用 `fetch` 和 `store` 方法来获取和设置哈希表中的值：

```
irb(main):013:0> dict.fetch(:do)
=> "a deer"
irb(main):014:0> dict.store(:so, "a needle pulling thread")
=> "a needle pulling thread"
```

但 Ruby 程序员更喜欢使用运算符 `[]` 和 `[]=`：

```
irb(main):015:0> dict[:so]
=> "a needle pulling thread"
irb(main):016:0> dict[:dos] = "a beer"
=> "a beer"
```

`[]` 和 `[]=` 运算符易于记忆，因为它们借鉴了数学符号。它们也比命名方法 `fetch` 和 `store` 更紧凑。

### 优于 For，多于 Each

Java 5.0 引入了更具表现力的迭代语法。以下示例使用 Java 5.0 的 For-Each 循环来枚举命令行参数，然后是环境变量：

```
Download code/java_xl/src/ForEach.java

import java.util.Map;

public class ForEach {
  public static void main(String[] args) {
    for (String arg: args) {
      System.out.println(arg);
    }
    for (Map.Entry entry: System.getenv().entrySet()) {
      System.out.println(
          String.format("%s : %s", entry.getKey(), entry.getValue()));
    }
  }
}
```

这很好！注意，Java 数组和集合现在都可以使用平行的语法来处理。

此外，Ruby 使用 `each` 和代码块来完成的功能远不止我们在此展示的内容。例如，你可以使用 `collect` 对集合中的每个项执行转换：

```
irb(main):017:0> [1,2,3,4,5].collect {|x| x**2}
=> [1, 4, 9, 16, 25]
```

或者，你可以通过传递 `find_all` 来查找所有符合某个条件的项，其代码块被解释为布尔值：

```
irb(main):021:0> [1,2,3,4,5].find_all {|x|  x%2==0}
=> [2, 4]
```

我们想从这些例子中强调两个要点：

-   语言是随时间演变和改进的。通常，改进并非凭空而来，而是来自已经在其他地方探索过的思想。Java 的 For-Each 语法受到了具有类似特性的其他语言的启发。促进这种跨语言交流的程序员是那些精通多种编程语言的人。
-   语言在多个层次上演进。运行时可以改变，语言语法可以改变，库也可以改变。在 Java 中，迭代方面的变化（如增加 For-Each）属于语言层面的变化。Ruby 中类似的变化则属于库层面的变化，因为 `each` 等是方法调用。库的变化比语言的变化更容易实现。（许多开发者编写库，而很少有开发者编写语言，且语言演进往往受到标准机构、向后兼容性等因素的拖累。）仅仅指出 Java 和 Ruby 支持不同的变化方式并非价值判断。然而，在特定情境下（你必须提供这种情境），这可能导致价值判断。你的系统的哪些部分需要改变？时间线是怎样的，由谁主导？相反，哪些部分需要保持绝对稳定，并保证在不同项目中、随时间推移以相同方式工作？

### 2.5 控制流

Ruby 的 `if` 和 `while` 与 Java 的类似，但在某些情况下有更简短的替代形式。Ruby 使用 `Range#each` 而非 `for` 循环。Java 中有 `switch`，而 Ruby 提供了更通用的 `case`。每个都在以下章节中描述。

### if

Java 的 `if` 语句（带有可选的 `else`）允许程序根据表达式的真值进行分支：



### while

Java 的 `while` 循环类似于 `if`，不同之处在于只要条件保持为 `true`，它就会重复执行。以下代码打印从一到五的数字的平方：

```java
int n=1;
while (n<=5) {
  print(n*n);
  n++;
}
```

Ruby 也有 `while`：

```ruby
i=1
while (i<5)
  puts i*i
  i+=1  # 没有 ++ 操作符
end
```

`while` 的反面是 `until`，它会在条件保持为 `false` 时重复执行：

```ruby
i=1
until (i>5)
  puts i*i
  i+=1
end
```

与 `if` 类似，你可以将 `while` 和 `unless` 用作语句修饰符。以下程序运行一个输入循环，将通过标准输入传递的所有内容大声喊出：

```ruby
line = ""
puts "Shouting back #{line.upcase}" while line=gets
```

### 范围

是否可以使用 `while` 的语句修饰符形式，在单行代码中实现我们的数字平方示例？是的，但这样写并不美观：

```ruby
irb(main):026:0> i=1; puts(i*i) || i+=1 while i<=5
1
4
9
16
25
```

这里的丑陋之处在于使用了布尔运算符 `||`，将两条语句强行塞入一条，以满足语句修饰符形式的要求。我们不会这样写代码，幸运的是，在 Ruby 中你也不必如此。首选的单行实现如下：

```ruby
irb(main):029:0> (1..5).each {|x| puts x*x}
1
4
9
16
25
```

表达式 `(1..5)` 是一个 Ruby 类型的字面量：Range（范围）。Range 使得表示重复数据变得很容易，例如本例中的“数字一到五”。

对 `each` 的调用以及块语法，与第 2.4 节“Java Map 和 Ruby Hash”（第 49 页）中对数组和哈希的工作方式完全相同。也就是说，对于范围中的每个元素，块都会被调用一次，其中 *x* 被赋值为该元素的值。

Range 包含其第一个元素。如果使用 `(1..10)`，则包含最后一个元素；但如果再加一个点，如 `(1...10)`，则排除最后一个元素：

```ruby
irb(main):014:0> (1..10).max
=> 10
irb(main):015:0> (1...10).max
=> 9
irb(main):016:0> (1..10).exclude_end?
=> false
irb(main):017:0> (1...10).exclude_end?
=> true
```

Range 不仅仅适用于数字：

```ruby
("A".."C").each {|x| puts x*5}
AAAAA
BBBBB
CCCCC
```

你可以方便地遍历 Range，并跳过一些元素：

```ruby
irb(main):003:0> ('A'..'I').step(2) {|x| print x}
ACEGI
```

### case

Java 提供了一个 **switch** 语句，它可以通过测试与不同值的相等性来分支到不同的操作。虽然你可以使用 **if** 来实现相同的逻辑，但如果有很多可能的分支，**switch** 会产生更简洁的代码。

这是一个从字母等级计算数字等级的示例：

```java
public static int numberGrade(char letter) {
  switch(letter) {
    case 'a':
      return 100;
    case 'b':
      return 90;
    case 'c':
      return 80;
    case 'd':
      return 70;
    case 'e':
    case 'f':
      return 0;
  }
  return 0;
}
```

Ruby 对 **switch** 的回应是 **case**：

```ruby
def number_grade(letter)
  case letter
    when 'A': 100
    when 'B': 90
    when 'C': 80
    when 'D': 70
    else 0
  end
end
```

现在让我们反转示例，编写一个函数，为数字或字母等级返回字母等级。这将展示 **case** 的强大之处：

```ruby
def letter_grade(x)
  case x
    when 90..100: 'A'
    when 80..90: 'B'
    when 70..80: 'C'
    when 60..70: 'D'
    when Integer: 'F'
    when /[A-F]/: x
    else raise "not a grade: #{x}"
  end
end
```

如本例所示，**case** 并不执行标准的相等性比较。它执行的是更强大的操作。Ruby 定义了一种称为 *case 相等性* 的操作。Case 相等性是在 **case** 语句中执行的一种特殊比较。这允许不同的类型定义它们自己在 **case** 语句中如何匹配的概念。`letter_grade` 示例展示了 case 相等性在几个不同类上的工作原理：

-   像 90..100 这样的 Range 定义 case 相等性为“匹配范围内的任何数字。”
-   像 Integer 这样的类定义 case 相等性为“匹配此类型的任何对象。”
-   像 /[A-F]/ 这样的正则表达式定义 case 相等性为“匹配此正则表达式。”

当遇到为 true 的 `when` 时，case 就会完成，因此你应该先列出更具体的匹配项：

```ruby
irb(main):018:0> case('John')
irb(main):019:1>   when('John'):  'a name'
irb(main):020:1>   when(String):  'a word'
irb(main):021:1> end
=> "a name"
```

你也可以直接调用 case 相等性运算符；它写作三个等号（===）：

```ruby
irb(main):002:0> (90..100) === 95
=> true
irb(main):003:0> (90..100) === 95.5
=> true
irb(main):004:0> (90..100) === 0
=> false
irb(main):005:0> Integer === 95
=> true
irb(main):006:0> Integer === 95.5
=> false
```

### 2.6 定义类

在 Java 和 Ruby 中，类封装了行为和状态。简单的类通常包含如图 2.1（第 59 页）所示的构造。为了演示这些构造，我们将构建一个 Person 类的 Java 和 Ruby 版本。这些 Person 具有简单的状态：一个名字和一个姓氏。他们也有简单的行为：他们可以与另一个 Person 结婚，导致两个人共享一个带连字符的姓氏。接下来的章节将一步步构建 Person；完整的代码清单，请参见图 2.2（第 62 页）和图 2.3（第 63 页）。

#### 声明字段

Java 的 Person 以类声明和一些字段开始：

```java
public class Person {
    private String firstName;
    private String lastName;
}
```

字段通常标记为 private，以便只能从类内部访问。这样，你可以稍后更改底层表示。例如，你可以将整个名字存储在一个 `fullName` 字段中，而唯一可能需要更改的其他代码将在类本身内部。
```



### 定义构造函数

Ruby 中的 `Person` 类首先从一个简单的类声明开始：

```
class Person
```

就是这样。无需声明实例变量（Ruby 中对应字段的术语），因为它们在被使用时会自动创建。

声明中的其他属性（类型和保护修饰符）在 Ruby 中无关紧要。Ruby 的实例变量不需要像 `String` 这样的类型，因为它们可以接受任何类型。Ruby 实例变量是隐式 `private` 的，因此这一声明也不需要。

Java 的定义继续使用一个构造函数来设置字段的初始值：

```
public Person(String firstName, String lastName) {
    this.firstName = firstName;
    this.lastName = lastName;
}
```

构造函数与其所属类同名，并且通常被标记为 public，以便所有其他类都可以使用它们。请注意，构造函数的参数与 `private` 字段 `firstName` 和 `lastName` 同名。为了消除歧义，你需要用 `this` 显式地为实例变量添加前缀。

> 让构造函数参数与字段同名的惯例虽然令人困惑，但已成为既定规范。大多数程序员使用 IDE 来自动生成构造函数，以减少出错的可能性。

Ruby 的声明同样继续使用一个构造函数来设置实例变量的初始值：

```
def initialize(first_name, last_name)
    @first_name = first_name
    @last_name = last_name
end
```

在 Ruby 中，"构造函数"只是一个名为 `initialize` 的方法。方法定义以 `def` 开头，以 `end` 结尾（这很明显）。在 Ruby 中，实例变量必须以 `@` 开头，因此不会与方法参数发生名称冲突的危险。<sup>1</sup>

1. Ruby 存在另一种名称冲突问题；它发生在局部变量和方法调用之间。参见下一页的第 2.6 节“定义访问器”。

| Java 名称 | Ruby 名称 | 含义 |
| :--- | :--- | :--- |
| 字段 | 实例变量 | 由类的实例拥有/管理的状态 |
| 方法 | 方法 | 在类的实例“上调用”并有权访问该实例状态的函数 |
| 构造函数 | 初始化器 | 每个新实例调用一次以设置和验证实例初始状态的特殊创建函数 |

### 定义访问器

Java 的定义继续添加*访问器方法*。访问器是允许调用者读写对象属性的方法：

```
public String getFirstName() {
    return firstName;
}
public void setFirstName(String firstName) {
    this.firstName = firstName;
}
public String getLastName() {
    return lastName;
}
public void setLastName(String lastName) {
    this.lastName = lastName;
}

public String getFullName() {
    return String.format("%s %s", firstName, lastName);
}
```

如你所见，方法分为*getter*（读取属性的方法）和*setter*（写入属性的方法）。一些 getter，比如 `getFirstName` 和 `getLastName` 的 getter，可能直接返回 **private** 字段。

其他“计算型”访问器，如 `getFullName`，可能会执行更多工作，基于一个或多个字段来计算值。Setter 也可能比这里展示的更复杂，并执行诸如验证其参数等任务。

Ruby 也有访问器方法：

```
attr_accessor :first_name, :last_name

def full_name
  "#{first_name} #{last_name}"
end
```

`attr_accessor` 方法为逗号分隔的名称列表创建 getter 和 setter 方法。这大大减少了代码行数，因为你不必手动输入（或使用 IDE 魔法来创建）样板 getter 和 setter。如果你想要只读或只写属性，Ruby 还提供了 `attr_reader` 和 `attr_writer`。实际上执行某些操作的访问器（如 `full_name` 的情况）仍然必须手动编码。

Ruby 的访问器命名惯例不使用 `get` 和 `set` 前缀。给定 `Person` 的定义，你会以这种方式访问属性：

```
p.first_name = 'Justin'
p.last_name = 'Gehtland'
puts "Hello from #{p.first_name}"
```

从 Java 的视角来看，这看起来像是直接访问字段 `first_name` 和 `last_name`，但在 Ruby 中，这些都是方法调用。甚至标点符号 (`=`) 也是方法名的一部分。为了更清楚，这里是一个手动编码的访问器版本：

```
#### don't do this--use attr_accessor!
def first_name
  @first_name
end
def first_name=(new_name)
  @first_name = new_name
end
```

### 创建行为方法

我们使用*行为方法*这个名称来描述那些确实让对象执行某些操作的方法，而不仅仅是管理属性。这是 `marry` 的 Java 实现：

```
public void marry(Person other) {
  String newLastName =
    String.format("%s-%s", getLastName(), other.getLastName());
  setLastName(newLastName);
  other.setLastName(newLastName);
}
```

请注意，一些访问器方法调用以对象引用 (other.) 为前缀，而另一些则没有。未以显式对象引用为前缀的方法是在 `this` 上调用的，即当前正在执行其方法的对象。

这是 Ruby 的 marry 实现：

```
def marry(other)
  other.last_name = self.last_name = "#{self.last_name}-#{other.last_name}"
end
```

由于 Ruby 方法总是返回最后计算的表达式，writer（setter）方法返回设置的新值。这意味着多个 setter 可以链式调用，如 `other.last_name = self.last_name = ...`。请注意，在 `marry` 中调用的 Ruby setter 方法都以对象为前缀，要么是 `other`，要么是 `self`。Ruby 的 `self` 相当于 Java 的 `this`。这里显式使用 `self` 很重要。在 Ruby 中，`last_name="X"` 是有歧义的。根据上下文，这可能意味着“创建一个名为 `last_name`、值为 `X` 的局部变量”或“调用方法 `last_name=`，传递参数 `X`”。使用 `self` 可以明确你想进行的是“方法”调用。

如果你忘记在 setter 前加上 `self`，你可能会创建难以发现的错误。Java 不会受到这种歧义的影响，所以请小心。

### 创建静态方法

有时方法适用于整个类，而不是类的任何特定实例。在 Java 中，这些称为*静态方法*：

```
public static String getSpecies() {
    return "Homo sapiens";
}
```

在 Ruby 中，这些方法称为*类方法*：

```
def self.species
  "Homo sapiens"
end
```

就本书而言，我们可以假设 Java 的静态方法和 Ruby 的类方法是类似的。²

2. Ruby 的情况实际上比这要复杂得多。与 Java 方法不同，Ruby 的类方法是多态的。至少有五种不同的语法可用于定义 Ruby 类方法。关于类方法，RubyGarden 上有一个很好的讨论：<http://www.rubygarden.org:3000/Ruby/page/show/ClassMethods>。此外，Ruby 也有类变量，但我们认为你应该避免使用它们。参见 <http://www.relevancellc.com/archives/2006/11>。

```
public class Person {
    private String firstName;
    private String lastName;

    public Person(String firstName, String lastName) {
        this.firstName = firstName;
        this.lastName = lastName;
    }

    public String getFirstName() {
        return firstName;
    }
    public void setFirstName(String firstName) {
        this.firstName = firstName;
    }
    public String getLastName() {
        return lastName;
    }
    public void setLastName(String lastName) {
        this.lastName = lastName;
    }

    public String getFullName() {
        return String.format("%s %s", firstName, lastName);
    }
    public void marry(Person other) {
        String newLastName =
            String.format("%s-%s", getLastName(), other.getLastName());
        setLastName(newLastName);
        other.setLastName(newLastName);
    }

    public static String getSpecies() {
        return "Homo sapiens";
    }
}
```

图 2.2：一个 Java 的 Person 类



### 图 2.3：一个 Ruby 人员

```ruby
Download code/rails_xt/samples/person.rb

class Person
  def initialize(first_name, last_name)
    @first_name = first_name
    @last_name = last_name
  end

  attr_accessor :first_name, :last_name

  def full_name
    "#{first_name} #{last_name}"
  end

  def marry(other)
    other.last_name = self.last_name = "#{self.last_name}-#{other.last_name}"
  end

  def self.species
    "Homo sapiens"
  end
end

rails_xt/samples/person.rb
```

### 2.7 标识与相等性

Java 区分对象标识和对象相等性。*对象标识* 询问的问题是“两个对象在内存中是否位于同一位置？”测试对象标识是管理内存的运行时的责任。*对象相等性* 询问的问题是“两个对象是否具有语义上等价的状态？”测试对象相等性是类实现者的责任。下面这个简短的 Java 示例阐明了这种区别：

```java
Download code/java_xt/src/TestEquals.java

public void testEquals() {
  String s1 = "Java rocks!";
  String s2 = s1;
  String s3 = new String("Java rocks!");
  assertTrue(s1 == s2);
  assertFalse(s1 == s3);
  assertTrue(s1.equals(s3));
}
```

`==` 运算符测试标识。字符串 s1 和 s2 是 `==`，因为它们指向同一个对象。字符串 s3 *不是* `==` 的。它包含相同的字符，但它在内存中的位置不同。

`equals` 方法测试相等性，Java 字符串将其定义为“包含相同字符”。因此，字符串 s3 `equals` 其他字符串。

Ruby 也区分标识和相等性。每个唯一的对象都有一个 object_id。如果两个对象具有相同的 object_id，则它们是相同的，`equal?` 方法测试此点：

```ruby
irb(main):001:0> s1 = s2 = "Ruby rocks!"
=> "Ruby rocks!"
irb(main):002:0> s1.object_id
=> 190400
irb(main):003:0> s2.object_id
=> 190400
irb(main):004:0> s2.equal? s1
=> true
```

要测试相等性，Ruby 提供了两个等效的方法：`==` 和 `.eql?`。[3]

像 Java 的 `equals` 一样，这些方法可以由类实现者重写以比较语义相等性。Ruby 的字符串将这些方法定义为：如果两个字符串具有相同的字符，则返回 true，无论标识如何：

```ruby
irb(main):006:0> s3 = "Ruby rocks!"
=> "Ruby rocks!"
irb(main):007:0> s4 = "Ruby rocks!"
=> "Ruby rocks!"
irb(main):008:0> s3==s4
=> true
irb(main):009:0> s3.eql? s4
=> true
irb(main):010:0> s3.equal? s4
=> false
```

尽管概念大致相同，但在 Java 和 Ruby 之间切换思维时需要小心。一些术语会发生逆转：Java 的 `==` 测试标识，而 Ruby 的 `==` 通常测试相等性。

[3] 为什么有两个方法？请参见下一页的旁注。

> **为什么 Ruby 有两个对象相等性测试方法？**
>
> Ruby 有两个不同的方法来测试对象相等性：`==`
> 和 `eql?`。事实上，Ruby 经常有两个（甚至更多）执行相同任务的方法。
> Ruby 的方法通常被称为
> “不止一种方法可做”（TMTOWDI，发音为
> “Tim Toady”）。这与 Java 形成对比，Java 更符合
> Bertrand Meyer 的信念，即“一种编程语言应该提供一种好的方法来执行任何感兴趣的操作；它应该避免提供两种。”
>
> Martin Fowler 使用术语“人性化接口”来描述
> 例如在 Ruby、Perl 和 Lisp 中采用的方法；他使用
> 术语“最小接口”来描述例如在
> Java、Python 和 Eiffel 中采用的方法。你可以在 Martin 的 Bliki 上找到大量支持双方的信息：
>
> http://www.martinfowler.com/bliki/HumaneInterface.html 以及
> http://www.martinfowler.com/bliki/MinimalInterface.html。

### 2.8 继承

Java 提供 *单实现继承*。（参见第 3.6 节 *多态与接口*，第 85 页。）这意味着一个类可以 *扩展* 单个其他类。

```java
public class Programmer extends Person {
```

在 Ruby 中，关键字 **extends** 被 `<` 替代：

```ruby
class Programmer < Person
```

在前面的两个示例中，Programmer 类扩展了 Person，即图 2.2（第 62 页）和图 2.3（第 63 页）中介绍的 Person。扩展类 Programmer 称为 *子类* 或 *派生类*。被扩展的类（Person）称为 *基类* 或 *超类*。派生类可以有自己的成员：

```java
private String favoriteLanguage;

public String getFavoriteLanguage() {
    return favoriteLanguage;
}
```

```java
public void setFavoriteLanguage(String favoriteLanguage) {
    this.favoriteLanguage = favoriteLanguage;
}
```

Ruby 版本如下：

```ruby
attr_accessor :favorite_language
```

派生类的方法和构造函数可以使用 `super` 关键字调用具有相同名称的基类成员。这通常用于构造函数：

```java
public Programmer(String firstName, String lastName, String favoriteLanguage) {
    super(firstName, lastName);
    this.favoriteLanguage = favoriteLanguage;
}
```

Ruby 版本如下：

```ruby
def initialize(first_name, last_name, favorite_language)
    super(first_name, last_name)
    @favorite_language = favorite_language
end
```

子类化的力量来自于派生类可以使用自己的成员 *加上其基类的成员*：

```java
Download code/java_xl/src/DemoProgrammer.java
Programmer p = new Programmer("David", "Gosling", "Java");
//do Person things:
System.out.println(p.getFirstName());
System.out.println(p.getLastName());
//do Programmer thing:
System.out.println(p.getFavoriteLanguage());
```

Ruby 版本类似：

```ruby
Download code/rails_xl/samples/programmer.rb
p = Programmer.new "James", "Hansson", "Ruby"
#### do Person things
puts p.first_name
puts p.last_name
#### do Programmer thing
puts p.favorite_language
```

Ruby 和 Java 都不支持多重实现继承。对于希望使用多重继承的情况，请参见第 3.5 节 委托（第 83 页）和第 3.8 节 混入（第 90 页）。

### 2.9 使用访问说明符控制访问

Java 有四种访问说明符，如图 2.4 所示。

| 说明符 | 访问级别 | 常用用途 |
| :--- | :--- | :--- |
| **private** | 仅由同一类访问 | 字段 |
| （未指定） | 同一包中的任何类都可以访问 | 紧密协作的类 |
| **protected** | 同一包中的任何类或任何子类都可以访问 | 基类方法 |
| **public** | 所有人 | 客户端接口 |

图 2.4：Java 访问说明符

“未指定”情况称为 *包私有*，但没有对应的关键词。访问说明符适用于每个方法、字段或构造函数。例如：

```java
Download code/java_xi/src/AccessMe.java

import java.util.*;

public class AccessMe {
  private String name;
  private List stuff;
  public AccessMe(String name) {
    this.name = name;
    stuff = new ArrayList();
  }
  public String getName() {
    return name;
  }
  protected List getStuff() {
    return stuff;
  }
  private void clear() {
    name = null;
    stuff = null;
  }
}
```

Ruby 没有等效的包私有，但支持 **public**、**protected** 和 **private**：

```ruby
Download code/rails_xt/test/examples/access_test.rb

class AccessMe
  def initialize(name)
    @name = name
    @stuff = []
  end
  attr_accessor :name

  protected

  attr_accessor :stuff

  private

  def clear
    @name = @stuff = nil
  end
end
```

单独出现在一行中的访问控制方法调用定义了后续方法的访问级别。初始默认值为 public。因此，AccessMe 的 name 访问器是 **public**，stuff 访问器是 **protected**，等等。

尽管访问控制说明符设置了关于如何使用类的一般规则，但在某些情况下，一般规则可能需要变通。例如，对象序列化器可能会绕过保护修饰符来访问对象的所有状态。在 Ruby 中，你可以使用 `send` 绕过访问控制说明符：

```ruby
Download code/rails_xt/test/examples/access_test.rb

a = AccessMe.new("test")
a.send :stuff=, 'some stuff'
puts a.send(:stuff)
```

`send` 的第一个参数是要调用的方法的符号，后续参数传递给该方法。以下两行执行相同的操作：

```ruby
Download code/rails_xt/test/examples/access_test.rb

a.send :stuff=, 'other stuff'
a.stuff = 'better not try this'
```

嗯，它们本应执行相同的操作，但第二行会失败，因为 `stuff=` 是 protected。

访问控制方法也可以接受参数。当使用参数调用时，访问控制方法期望符号参数。这些



### 2.10 异常的抛出与处理

Java 程序通常使用异常来指示错误。有些异常是*受检*异常。受检异常必须被显式处理，要么使用**catch**块，要么将异常添加到方法签名中，从而将问题抛给调用者。下面是一个可能因受检异常而失败的方法：

```ruby
#### Download code/java_xt/src/DemoException.java
static void methodThatOpensFile()
    throws FileNotFoundException {
    new FileInputStream("nonexistent.file");
}
```

`FileNotFoundException` 必须出现在 **throws** 子句中，以此向潜在的调用者指示可能的失败模式。调用者也可以使用 **throws** 关键字，但最终必须有某个调用者在 `catch` 块中负责处理问题：

```java
try {
    methodThatOpensFile();
} catch (FileNotFoundException fnfe) {
    System.out.println("File not found " + fnfe);
} catch (Exception e) {
    System.out.println("Caught " + e);
}
```

你可以提供多个 `catch` 块，在这种情况下，将调用第一个匹配的 `catch` 块。

Ruby 的异常处理实现了几乎相同的概念，但使用了不同的术语：

```ruby
#### Download code/rails_xt/samples/demo_exception.rb
begin
    File.read 'nonexistent'
    rescue SystemCallError => e
        puts 'system call failed'
    rescue Exception => e
        puts 'generic failure of some kind'
    else
        puts 'nothing failed'
    ensure
        puts 'this always executes'
    end
```

-   第 1 行：`begin` 替代 `try`
-   第 3 行：`rescue` 替代 `catch`
-   第 9 行：`ensure` 替代 `finally`

与 Java 一样，应该首先列出具体的异常，然后再列出更通用的异常，例如 `Exception`（第 5 行）。Ruby 还有一个很少使用的 `else` 子句（第 7 行），它在没有发生异常时执行。

最明显的区别是 Ruby 中没有受检异常，因此不使用 `throws` 子句。Ruby 异常更类似于 Java 的非受检异常，不需要声明。以下 Java 代码抛出了一个 `java.lang.ArithmeticException`，但没有声明这种可能性，因为 `ArithmeticException` 是非受检的：

```java
static void methodThatDividesByZero() {
    int z = 0;
    int ten = 10;
    int in = ten/z;
}
```

Java 异常包含错误消息和异常发生时的调用堆栈：

```java
try {
    methodThatDividesByZero();
} catch (Exception e) {
    System.out.println(e.getMessage());
    e.printStackTrace();
}
```

> **受检异常：特性还是缺陷？**
>
> 受检异常存在争议。支持者认为它们是 Java 的一大优势，而反对者则持相反观点。欲进一步阅读，请查看 Java 专家 Bruce Eckel 的观点。*
>
> *. [http://www.mindview.net/Etc/Discussions/CheckedExceptions](http://www.mindview.net/Etc/Discussions/CheckedExceptions)

Ruby 提供了相同的功能：

```ruby
begin
    1/0
rescue Exception => e
    puts "Message " + e.message
    puts "Backtrace " + e.backtrace.join("\n")
end
```

Ruby 还有一个 **throw/catch** 语法，用于在非错误条件下展开调用栈，作为一种控制流手段。这个特性很少使用，在 Java 中没有对应的概念，所以不要被术语搞混了。对于错误处理，请坚持使用 **begin...end**、**rescue** 和 **ensure**。

正如你在本章所看到的，Ruby 和 Java 有很多共同之处。一旦你克服了一些语法差异，你会发现你在 Java 中的面向对象编程知识对于在 Ruby 中编程也是直接相关的。但这只是故事的一半。Ruby 还支持许多与 Java 编程不同的惯用法。这些惯用法借鉴自许多地方，包括 Perl、Smalltalk 和 Lisp。在下一章中，你将学习如何使用这些惯用法以更少的代码完成更多工作，并学习如何编写富有表现力且优美的 Ruby 代码。

## 第 3 章
### Java 开发者的 Ruby 视角

上一章之后，你可以讲 Ruby 了，但带着一种通过死记硬背学习第二语言的生硬口音。在本章中，你将通过学习更特定于 Ruby 的惯用法来改善你的口音。

#### 3.1 扩展核心类

程序员经常需要向语言运行时本身的类添加方法。在这里，子类化通常不是一种选择，因为该方法需要对基类本身的实例可用。例如，Java 和 Ruby 都没有一个方法来判断一个 String 是否为空白，即 null、空字符串或仅包含空白字符。一个空白测试方法非常有用，因为许多应用程序希望以相同的方式处理所有空白输入。对于 Java 和 Ruby，开源社区都提供了测试空白的方法。以下是来自 Apache Commons Lang 的 isBlank() 的 Java 实现：

```java
##### Download code/Language/IsBlank.java
public class StringUtils {
    public static boolean isBlank(String str) {
        int strLen;
        if (str == null || (strLen = str.length()) == 0) {
            return true;
        }
        for (int i = 0; i < strLen; i++) {
            if ((Character.isWhitespace(str.charAt(i)) == false)) {
                return false;
            }
        }
        return true;
    }
}
```

由于方法不能添加到核心类中，Commons Lang 使用了标准的 Java 惯用法，将扩展方法收集为另一个类中的静态方法。isBlank() 的实现位于 StringUtils 类内部。

isBlank() 的调用者在每次调用时都要加上辅助类名 StringUtils 前缀：

```java
##### Download code/java_xl/src/TestStringUtils.java
import junit.framework.TestCase;
import org.apache.commons.lang.StringUtils;

public class TestStringUtils extends TestCase {
    public void testIsBlank() {
        assertTrue(StringUtils.isBlank(" "));
        assertTrue(StringUtils.isBlank(""));
        assertTrue(StringUtils.isBlank(null));
        assertFalse(StringUtils.isBlank("x"));
    }
}
```

Ruby 类是*开放的*——你可以在任何时候修改它们。因此，Ruby 的方法是将 `blank?` 添加到 String 中，就像 Rails 所做的那样：

```ruby
##### Download code/rails/activesupport/lib/active_support/core_ext/blank.rb
class String
    def blank?
        empty? || strip.empty?
    end
end
```

以下是一些对 `blank?` 的调用：

```ruby
##### Download code/rails_xl/test/examples/blank_test.rb
require File.dirname(__FILE__) + '/../test_helper'

class BlankTest < Test::Unit::TestCase
    def test_blank
        assert "".blank?
        assert " ".blank?
        assert nil.blank?
        assert !"x".blank?
    end
end
```

###### 那 null 怎么办？

Java 版的 isBlank() 使用辅助类 StringUtils 还有第二个原因。即使你可以把方法 isBlank() 挂在 String 上，在 Java 中你也不会想这样做。对 isBlank() 的调用需要为 **null** 的 String 返回 **false**。在 Java 中，对 **null** 调用任何方法都会导致 NullPointerException。通过测试静态 StringUtils 方法的第一个参数，你可以避免试图编写一个（无意义地）将 **this** 与 **null** 进行比较的 String 方法的陷阱。为什么 Ruby 的方法不这样工作呢？

###### Ruby 的 nil 是一个对象

Java 中 **null** 的等价物是 **nil**。然而，**nil** 是一个实际的对象。你可以像调用任何其他对象一样在 **nil** 上调用方法。对当前任务更重要的是，你可以像对任何其他对象一样向 **nil** *添加*方法：以下代码使 `nil.blank?` 返回 **true**。

```ruby
class NilClass #:nodoc:
    def blank?
        true
    end
end
```

Rails 也为其他几个对象提供了合理的 **blank?** 定义：**true**、**false**、空数组或哈希、数字类型，甚至 Object 类。

#### 3.2 可变对象与不可变对象

大多数程序员可能首先考虑的是*可变*对象（状态可以改变的对象）。然而，*不可变*对象（创建后状态永不改变的对象）有许多用途。不可变对象具有许多理想的属性：

-   不可变对象是线程安全的。线程无法更改它们无法改变的内容。
-   不可变对象使实现封装变得更容易。如果对象的部分状态存储在不可变对象中，那么访问器方法可以将该对象返回给外部调用者，而不必担心这些调用者可以改变该对象的状态。
-   不可变对象是好的哈希键，因为它们的哈希码不能改变。

Java 使用 **final** 关键字来支持不可变性。标记为 **final** 的字段永远不能更改。为了使整个对象不可变，其所有字段都必须标记为 **final**。



Ruby 采取了一种截然不同的方法。可变性是实例的属性，而不是整个类的属性。任何实例都可以通过调用 `freeze` 变为不可变对象：

```
irb(main):005:0> a = [1,2]
=> [1, 2]
irb(main):006:0> a.push 3
=> [1, 2, 3]
irb(main):007:0> a.freeze
=> [1, 2, 3]
irb(main):008:0> a.push 4
TypeError: can't modify frozen array
        from (irb):8:in `push'
        from (irb):8
```

一旦你决定让一个对象变得不可变，还有几个其他问题需要考虑：

-   对象在成为不可变之前需要被完全初始化。在 Java 中，这意味着对象必须在每个构造函数中初始化所有字段。在 Ruby 中，实现方式由你决定，因为 `freeze` 的时机由你把握。
-   不可变对象的 setter 方法是非法的。在 Java 中，这在编译时强制执行，因此不可变类不会有 setter 方法。在 Ruby 中，实现方式由你决定——但是，对不可变对象调用 writer 方法会抛出异常。

不可变对象也对其使用者提出了一个重要要求：“修改器”方法不能改变不可变对象，因此必须返回一个新对象。调用者必须记住捕获这个返回值。以下代码的行为不符合预期：

```
String s = "Go go Java String!";
s.toUpperCase();
System.out.println("Shouting: " + s);
```

对 `toUpperCase` 的调用没有修改 `s`。它不能——Java 字符串是不可变的。像 `toUpperCase` 这样的字符串方法会返回一个新对象，这个新对象必须被捕获，如下修正版本所示：

```
String s = "Go go Java String!";
s = s.toUpperCase();
System.out.println("Shouting: " + s);
```

Ruby 字符串不是自动不可变的，但同样的问题仍然可能发生：

```
irb(main):001:0> s = "Go Ruby String!"
=> "Go Ruby String!"
irb(main):002:0> s.upcase
=> "GO RUBY STRING!"
irb(main):003:0> p "Shouting: #{s}"
"Shouting: Go Ruby String!"
```

Ruby 方法通常通过方法名提供提示。除了 `upcase`，还有 `upcase!`。按照惯例，以感叹号结尾的方法名是修改器，而没有感叹号的同名方法则不会改变对象，而是返回一个新对象。因此，修复前面代码的一种可能方式是：

```
irb(main):004:0> s = "Go Ruby String!"
=> "Go Ruby String!"
irb(main):005:0> s.upcase!
=> "GO RUBY STRING!"
irb(main):006:0> p "Shouting: #{s}"
"Shouting: GO RUBY STRING!"
```

#### 3.3 包与命名空间

基于人类语言词汇的可能类名数量是庞大的。然而，名称冲突和歧义很可能发生，尤其是对于常用词。如果我们创建一个 `User` 类，而你也创建了一个，别人如何区分它们？

Java 用包来解决这个问题。包名是小写并以点分隔。它们通常以你的域名反转开头，然后可以包含在你的组织中有意义的其他部分。由于域名应该是全球唯一的，所以名称冲突不太可能。包名单独出现在类定义的顶部：

```
package com.codecite;

public class User {
  private String name;

  public User(String name) {
    this.name = name;
  }
}
```

这个看起来相似的类完全不同，因为它属于不同的包 `com.relevancellc`：

```
package com.relevancellc;

public class User {
    private String name;

    public User(String name) {
        this.name = name;
    }
}
```

当你使用这两个类中的一个时，必须指定其全名，包括包名加类名。例如：

```
public class UseBoth {
    public static void main(String[] args) {
        com.codecite.User u1 = new com.codecite.User("Stu");
        com.relevancellc.User u2 = new com.relevancellc.User("Justin");
    }
}
```

大多数时候你不会遇到两个同名类冲突的情况。如果是这种情况，你可以 **导入** 一个包。你可以用短形式（仅类名）书写导入的包，Java 使用 `import` 语句来确定你引用的类：

```
import com.codecite.User;

public class UseCodeciteUser {
    public static void main(String[] args) {
        User u = new User("Stu");
    }
}
```

Ruby 程序使用 *模块* 来创建命名空间。以下两个 `User` 类位于不同的模块中：

```
module Relevance
    class User
        def initialize(name); @name=name; end
        attr_accessor :name
    end
end
```

##### 为什么 Ruby 没有为模块指定命名方案？

Java 程序员被强烈建议以反转的域名开头包名。因此，例如，Apache Commons Lang 项目中的代码以 `org.apache.commons.lang` 开头。Ruby 没有这样的指导原则，因此模块倾向于以其功能或品牌命名。例如，Rails MVC 控制器代码位于 `ActionController` 模块中。Ruby 程序员较少担心名称冲突，原因有三：

-   类或模块级别的名称冲突很容易解决。Ruby 的类型安全依赖于鸭子类型（第 3.7 节，鸭子类型，第 89 页），它几乎不依赖于类或模块名称。
-   鸭子类型确实依赖于方法名，因此你可能会期望名称冲突在这个级别再次出现。然而，Ruby 使得重命名或取消定义方法变得容易，因此在实践中方法名冲突很少引起问题。
-   Ruby 的名称冲突更少，因为 Ruby 程序一开始使用的名称就更少。动态类型语言往往比静态类型语言更简洁，无论是在代码行数还是在使用的名称数量上。

同样值得注意的是，Java 和 Ruby 都不是对命名空间名称教条主义的。一些流行的 Java 包并没有遵循域名的规则（想想 `junit.framework`）。我们有时在 Ruby 程序中使用 `Relevance` 作为顶级命名空间。它并不完全是我们的域名，而是基于我们的组织名称。猜这是 Java 的影响....

```
module Codecite
  class User
    def initialize(name); @name=name; end
    attr_accessor :name
  end
end
```

与 Java 类似，你可以通过前缀指定你引用的模块。在 Ruby 中，前缀后面跟着作用域运算符 `::`，然后是类名。

```
u1 = Relevance::User.new("Justin")
u2 = Codecite::User.new("Stu")
```

也与 Java 类似，你可以使用名称的短形式，这样就不必一直输入模块前缀。Ruby 程序通常会包含一个模块：

```
include Relevance
u3 = User.new("Jared")
puts "u3 is a #{u3.class}"
```

虽然我们将 `include` 用作 Java **import** 的类比，但它们的本质完全不同。Java 的 **import** 是一个编译时概念，用于查找“真正的”包限定名。编译后的 Java 字节码从不使用名称的短形式。Ruby 的 `include` 在运行时改变对象模型，将模块插入到当前对象 `self` 的继承层次结构中。你可以通过在调用 `include` 前后调用 `ancestors` 方法来观察继承层次结构的变化：

```
puts "Before: #{self.class.ancestors.join(',') }"
include Codecite
puts "After: #{self.class.ancestors.join(',') }"
```

输出如下：

```
Before: Object,Kernel
After: Object,Codecite,Kernel
```

由于 `include` 改变了对象模型，它的用途远不止命名空间。有关 `include` 的更多可能性，请参见第 **3.8 节，Mixins**，第 **90** 页。

#### 3.4 代码部署

在 Java 中，你可以通过设置 **classpath** 直接管理部署：这是一个搜索编译类目录的本地列表。在更高层次上，你可以使用 Java 网络启动协议 (JNLP) 通过网络部署组件或应用程序。Ruby 部署通过 Ruby 加载路径和 RubyGems 提供了大致的类似功能。



### 加载路径

在Java中，源代码文件被编译成类。这些类通常（但并非总是）随后被聚合到JAR文件中。

当Java程序运行时，一个称为*类加载器*的对象会自动从相应的`.jar`或`.class`文件中加载程序所需的类。它通过搜索类路径来找到这些文件。考虑以下简单程序：

```
import com.relevancellc.User;

public class ImplicitLoading {
    public static void main(String[] args) {
        User u = new User("John");
    }
}
```

当`ImplicitLoading`类准备调用`new User`时，`User`类尚未被加载。Java的类加载器会在*类路径*中搜索一个名为`User`的类。在最简单的情况下，类路径是一个环境变量，包含JAR文件和目录的列表。以下命令行设置了类路径：

```
$ java -cp helpers.jar:classes ImplicitLoading
```

根据此命令，Java的类加载器将执行以下步骤，直到找到`User`类时停止：

1.  在`helpers.jar`内部查找路径名为`com/relevancellc/User.class`的文件。
2.  在`classes`目录内部查找相同的路径名，即`classes/com/relevancellc/User.class`。

如你所见，Java类加载依赖于一些约定。首先，类通常存在于同名的`.class`文件中。其次，包名被转换成目录和子目录；例如，名为`com.relevancellc`的包会变成名为`com/relevancellc`的目录。

在Ruby中，代码加载方式几乎完全不同。Ruby没有Java的类路径，而是有一个*加载路径*，其简洁的名字深受Perl程序员喜爱：`$:`。

以下是一个典型的irb会话中的加载路径，已格式化以适应页面：

```
irb(main):001:0> $:
=> ["/opt/local/lib/ruby/site_ruby/1.8", \
    "/opt/local/lib/ruby/site_ruby/1.8/powerpc-darwin8.2.0", \
    "/opt/local/lib/ruby/site_ruby", "/opt/local/lib/ruby/vendor_ruby/1.8", \
    "/opt/local/lib/ruby/vendor_ruby/1.8/powerpc-darwin8.2.0", \
    "/opt/local/lib/ruby/vendor_ruby", "/opt/local/lib/ruby/1.8", \
    "/opt/local/lib/ruby/1.8/powerpc-darwin8.2.0", "."]
```

与Java不同，Ruby不是以类为中心的。一个特定的源文件可能包含一个类，但同样也可能包含多个类或根本不包含任何类。因此，以类作为代码加载的单元是不合理的。相反，源文件是代码加载的单元。要加载一个源文件，你需要**require**它。`.rb`后缀不是必需的：

```
require 'super_widget'
w = new SuperWidget("phlange")
```

对`super_widget`的`require`调用会在加载路径中搜索文件`super_widget.rb`。在这个例子中，`super_widget.rb`确实包含了`SuperWidget`类的代码：

```
class SuperWidget
  attr_accessor :name
  def initialize(name); @name=name; end
end
```

上例中隐含的命名约定很常见：类名`LikeThis`和关联的源文件`like_this.rb`。但不要假设这总是成立；Ruby语言并没有要求这一点。

### RubyGems

使用**require**加载单个文件对于小型Ruby程序来说是可行的（就像`.class`文件对于小型Java程序一样）。大型程序则需要处理更大的代码块。在Ruby中，这些代码块被称为RubyGems。RubyGems提供了以下机制：

-   将相关的Ruby文件分组到一个gem中
-   构建文档文件
-   通过Web提供gem服务
-   随时间管理同一gem的多个版本

在Rails应用程序中，构建和提供gem服务通常不是必需的，并且超出了本书的范围。我们的重点将放在获取和使用gem上。要查看系统上有哪些gem，请使用以下参数运行gem命令：

```
$ gem list --local
*** LOCAL GEMS ***
(为节省纸张，省略了许多gem...)
pdf-writer (1.1.3)
一个纯Ruby的PDF文档创建库。
(更多gem被省略)
```

我们系统上的一个gem是pdf-writer。听起来相当实用；许多Web应用程序可能希望将PDF作为一种可能的下载格式提供。让我们加载这个gem并编写一个PDF。如果你的系统上还没有pdf-writer，没问题——只需运行以下命令。如果你使用的是*nix系统，可能需要在gem命令前加上sudo。

```
$ gem install pdf-writer
Attempting local installation of 'pdf-writer'
Local gem file not found: pdf-writer*.gem
Attempting remote installation of 'pdf-writer'
Updating Gem source index for: http://gems.rubyforge.org
Successfully installed pdf-writer-1.1.3
Installing RDoc documentation for pdf-writer-1.1.3...
```

现在你可以使用gem机制来加载pdf-writer并创建PDF文档：

```
require 'rubygems'
require_gem 'pdf-writer'

pdf = PDF::Writer.new
pdf.select_font "Times-Roman"
pdf.text "Hello, Ruby.", :font_size => 72, :justification => :center
pdf.save_as("hello.pdf")
```

对`require 'rubygems'`的调用加载了gem机制，然后对`require_gem 'pdf-writer'`的调用加载了pdf-writer gem。¹

> 1.  截至RubyGems 0.9.0.8，`require_gem`已被弃用，取而代之的是更准确的名字`gem`。由于大多数代码（包括Rails）仍然使用`require_gem`形式，因此我们在正文中展示的就是这个。

软件开发中最繁琐的方面之一就是处理同一库的多个版本。在Windows上这被称为*DLL地狱*，在Java中有时被称为*JAR地狱*。RubyGems为此问题提供了一些帮助。如果你需要一个特定版本的gem，你可以按名称请求它：

```
require 'rubygems'
require_gem 'pdf-writer', '= 2.0.0'
```

如果代码需要的特定版本不可用，RubyGems会抛出一个异常：

```
$ ruby write_pdf_frozen.rb
/lib/ruby/site_ruby/1.8/rubygems.rb:204:in `report_activate_error':
RubyGem version error: pdf-writer(1.1.3 not = 2.0.0) (Gem::LoadError)
```

你甚至可以使用gem来安装Rails，这样就很容易保证你的应用程序获得所需的特定Rails版本。你可以要求你的Rails应用程序使用特定版本的gem，甚至是Rails源代码仓库中的特定检出。将你的应用程序绑定到特定版本的Rails称为*冻结*。Rails包含了用于冻结和解冻应用程序的Rake任务；详情请参见第241页的8.4节，*控制你使用的Rails版本*。

#### 3.5 委托

继承并不是Java中唯一的重用机制。对象经常将工作委托给其他对象。例如，以下Manager将所有有趣的方法调用委托给Programmer或Tester的实例：

```
public class Manager {
  private Programmer programmer;
  private Tester tester;

  public void debug(int hours) {
    programmer.debug(hours);
  }

  public void code(int hours) {
    programmer.code(hours);
  }

  public void writeTestPlan(int hours) {
    tester.writeTestPlan(hours);
  }

  public void runTests(int hours) {
    tester.runTests(hours);
  }
  //后续是getter和setter方法...
}
```

调用者不需要知道幕后是程序员还是测试员。他们可以简单地与经理对话：

```
Manager m = getManager();
m.writeTestPlan(5);
m.code(3);
m.runTests(6);
m.debug(2);
```

## **require\_gem**是如何工作的？

当你调用**require\_gem**时，新的模块和类变得可用。在幕后，gem通过修改加载路径并使用**require**加载Ruby源文件来实现这一点。在irb中稍加反思就能捕捉到**require\_gem**的实际操作。以下是调用`require_gem 'pdf-writer'`之前的世界：

```
irb(main):001:0> require 'rubygems'
=> true
irb(main):002:0> $:.size
=> 9
irb(main):003:0> ObjectSpace.each_object(Class) {}
=> 429
```

现在，在require gem之后，代码如下：

```
irb(main):004:0> require_gem 'pdf-writer'
=> true
irb(main):005:0> $:.size
=> 15
irb(main):006:0> ObjectSpace.each_object(Class) {}
=> 539
```

如果你比较加载前后的`$:`大小，你会看到加载pdf-writer gem向加载路径中添加了六个目录。同样，对ObjectSpace的调用表明加载gem带来了110个新类。

顺便说一句，这个小例子展示了交互式探索Ruby是多么容易。irb和反射对象（如ObjectSpace）的组合功能强大，它鼓励了一种“试一试，看看效果”的Ruby学习方法。



Ruby对象也能进行委托。下面是一个等效的`Manager`：

```ruby
require_gem 'rails'
class Manager
  attr_accessor :programmer, :tester
  delegate :code, :debug, to: :programmer
  delegate :write_test_plans, :run_tests, to: :tester
end
```

请注意，`delegate`并非Ruby标准库的一部分；它是由Rails添加的。调用`require`会加载Rails，Rails扩展了Ruby的对象模型以包含委托功能[^1]。与Java类似，调用者只需要与经理交谈：

```ruby
m.write_test_plans 5
m.code 3
m.run_tests 6
m.debug 2
```

#### 3.6 多态与接口

当你编写程序时，你会通过名称指定要调用的某个方法。在运行时，实际选择的方法不仅取决于名称，还取决于调用发生的具体对象。方法调用会根据用于调用方法的对象类型，*动态分派*到特定的实现。下面是一个Java示例：

```java
Employer e1 = new Company("Hal");
Employer e2 = new BusinessPerson("Steve", "Startup");
Person stu = new BusinessPerson("Stu", "Halloway");
Employee stillStu = (Employee) stu;
e1.addEmployee(stillStu);
e2.addEmployee(stillStu);
```

在这个例子中，`e1`和`e2`的类型相同，都是`Employer`。然而，它们对`addEmployee()`的实现是不同的。当你调用`addEmployee()`时，Java会根据变量的实际类型（在此例中是`Company`或`BusinessPerson`）在运行时选择正确的实现。

> 2. Ruby标准库也包含一个`Delegator`类。哪个库提供委托支持并不重要。重要的是Ruby语言足够开放，使得委托可以是一个*库*特性，而不是一个*语言*特性。

这一点间接性带来了许多好的特性。你（或任何其他程序员）可以在不了解其工作原理的任何具体细节的情况下使用`Employer`类。你可以在未来创建`Employer`的新实现，而精心编写的程序可以利用这些新实现，*无需重新编译*。你可以将以前从未见过的部件（类）组装成新的应用程序，它们就能“直接工作”。当对象具有不同的类型，允许它们以不同的方式响应相同的方法时，这被称为*多态*。

多态与实现继承一起工作，这将在**2.8节**（*继承*，第**65**页）中介绍。但用接口实现多态更有趣，也更强大。在前面的例子中，`Employer`是一个接口：

```java
package poly;

public interface Employer {
    int employeeCount();
    Employee[] getEmployees();
    void addEmployee(Employee e);
    void removeEmployee(Employee e);
}
```

接口列出了没有实现的方法，然后类通过为每个方法提供方法体来*实现*接口：

```java
package poly;

import java.util.ArrayList;

public class EmployerImpl implements Employer {
    private ArrayList employees;
    public EmployerImpl() {
        employees = new ArrayList();
    }

    public int employeeCount() {
        return employees.size();
    }

    public Employee[] getEmployees() {
        return (Employee []) employees.toArray(new Employee[employees.size()]);
    }

    public void addEmployee(Employee e) {
        Employer previous = e.getEmployer();
        if (previous != null) {
            previous.removeEmployee(e);
        }
        employees.add(e);
        e.setEmployer(this);
    }

    public void removeEmployee(Employee e) {
        employees.remove(e);
        e.setEmployer(null);
    }
}
```

接口的强大之处在于可以实现多个。类只能继承一个其他类，但可以实现任意数量的接口。前面的例子中的`BusinessPerson`类实际上实现了三个接口：

```java
public class BusinessPerson
    implements Person, Employee, Employer {
```

以下是三个接口都在使用的情况：

```java
Employer e1 = new Company("Hal");
Employer e2 = new BusinessPerson("Steve", "Startup");
Person stu = new BusinessPerson("Stu", "Halloway");
Employee stillStu = (Employee) stu;
e1.addEmployee(stillStu);
e2.addEmployee(stillStu);
((Employer)stu).addEmployee(stillStu);
```

在最后一行，你不能通过`stu`变量调用`addEmployee()`。相反，你必须首先将`stu`转换为`Employer`。这一行代表一个两步过程。首先，你看到一个转换为`Employer`的操作，它进行运行时检查以确保`stu`确实是一个`Employer`。然后，你看到对`addEmployee()`方法的调用，该方法在编译时保证存在。如果`stu`不能执行`add_employee`，那么失败将在运行时发生，即第一步将`stu`转换为`Employee`时。

由于Ruby没有编译时，你可以预见Ruby对多态的处理方式会有所不同：

```ruby
e1 = Company.new("Hal")
e2 = BusinessPerson.new("Steve", "Startup")
me = BusinessPerson.new("Stu", "Halloway")
e1.add_employee(me)
e2.add_employee(me)
me.add_employee(me)
```

在Ruby版本中，`BusinessPerson`同样是一个`Person`、一个`Employee`和一个`Employer`。然而，Ruby没有任何`interface`关键字，也不需要强制转换。*Ruby在方法粒度上是类型安全的，而非接口粒度。* 在Ruby版本中，一个对象要么能`add_employee`，要么不能。如果你尝试向一个没有实现`add_employee`方法的对象执行`add_employee`操作，Ruby将抛出一个`NoMethodError`。<sup>3</sup> 例如，以下类似的程序使用非雇主的`Person`而不是`BusinessPerson`：

```ruby
require 'poly_demo'
e1 = Company.new("Hal")
me = Person.new("Stu", "Halloway")
me.add_employee(e1)
```

执行这段代码将产生以下结果：

```
$ ruby non_employer.rb
non_employer.rb:4: undefined method `add_employee' ... (NoMethodError)
```

Java和Ruby都是多态且类型安全的，但它们在优先级和实现方式上有所不同。由于Java程序通过转换为某个接口或类来强制类型安全，因此Java程序员倾向于在*你是谁*的粗粒度上讨论类型安全：“吉姆不能雇佣人，因为吉姆*不是雇主*。”Ruby程序在更细的*你能做什么*的粒度上强制类型安全：“吉姆不能雇佣人，因为吉姆*没有add_employee方法*。”

两种语言都可以模拟对方的方法。Java程序员经常只创建一个方法的接口来近似方法粒度（想想`Runnable`）。Ruby程序员可以通过调用`kind_of?`来做更多前置类型检查。例如：

```ruby
class Object
  def must_be(*types)
    types.each {|type| raise "Must be #{type}" unless self.kind_of?(type)}
  end
end
```

程序可以用对象必须支持的任意数量的类型（类或模块）调用`must_be`：

```ruby
me = BusinessPerson.new("Stu", "Halloway")
me.must_be(Person, Employer, Employee)
```

尽管Ruby程序员*可以*开发像`must_be`这样的习语，但他们很少这样做。相反，他们拥抱鸭子类型。

> 3. 我们在这里简化了一点。单个对象可以在运行时添加、更改或删除方法实现。对象也可以实现`method_missing`并选择处理任意方法。参见第110页的*Joe问答...*中关于`method_missing`的示例。

#### 3.7 鸭子类型

*鸭子类型*意味着对象类型是由它能做什么来定义的，而不是由它是什么来定义的。“如果它走起来像鸭子，叫起来也像鸭子，那么对解释器来说，它就是鸭子。”鸭子类型允许你插入新的实现而无需大量繁琐的工作。只需编写一个实现了你需要的方法的对象，然后将其放入系统中替换其他对象即可。实际上，这通过三种主要方式节省了时间（和代码）：

- 容易为单元测试编写桩对象。如果你在单元测试中需要某个对象的虚拟版本，鸭子类型使得这变得微不足道——只需精确实现测试所需的方法。
- 鸭子类型打破了导致重复代码的人为边界。
- 鸭子类型使得从特定关系重构到更通用的关系更容易。

鸭子类型也有一个显著的缺点：自动化工具更难（虽然并非不可能）猜测与变量关联的可能方法。因此（以及目前投资的缺乏），Ruby IDE提供的代码补全和重构功能远不如最好的Java IDE。

[^1]:



#### 3.8 Mixins

在 3.6 节《多态与接口》（第 85 页）中，你学习了 Java 中如何调用多态方法。通常，多个多态实现是相似的，它们委托给相同的底层代码。

对于 `Employer` 的实现，我们选择让 `Company` 和 `BusinessPerson` 都委托给一个辅助类 `EmployerImpl`。以下是 `Company` 的代码，`BusinessPerson` 中几乎相同的代码我们就不再展示了：

```java
package poly;

public class Company implements Employer {
    private String name;
    private EmployerImpl employerImpl;
    public Company(String name) {
        this.name = name;
        this.employerImpl = new EmployerImpl();
    }
    public int employeeCount() {
        return employerImpl.getEmployees().length;
    }
    public Employee[] getEmployees() {
        return employerImpl.getEmployees();
    }
    public void addEmployee(Employee e) {
        employerImpl.addEmployee(e);
    }
    public void removeEmployee(Employee e) {
        employerImpl.removeEmployee(e);
    }
}
```

这可以直接翻译成 Ruby，也可以像 3.5 节《委托》（第 83 页）中展示的那样进行改进。

Ruby 的 *mixins* 提供了另一种方法：代码只编写一次，可以根据需要混入任意数量的类或模块中。这里是 `Employer` 作为用于 mixin 的模块：

```ruby
module Employer
  def employees
    @employees ||= []
  end
  def add_employee(employee)
    employee.employer.remove_employee(employee) if employee.employer
    self.employees << employee
    employee.employer = self
  end
  def remove_employee(employee)
    self.employees.delete employee
    employee.employer = nil
  end
end
```

然后，像 BusinessPerson 这样的类可以通过调用 `include Employer` 来获得 Employer 的功能：

```ruby
class BusinessPerson < Person
  include Employer, Employee
end
```

现在 BusinessPerson 类可以调用任何 Employer 的方法了：

```
irb(main):001:0> require 'business_person'
=> true
irb(main):002:0> boss = BusinessPerson.new("Justin", "Gehtland")
=> #<BusinessPerson:0x54394 @first_name="Justin", @last_name="Gehtland">
irb(main):003:0> drone = BusinessPerson.new("Stu", "Halloway")
=> #<BusinessPerson:0x4f9d4 @first_name="Stu", @last_name="Halloway">
irb(main):004:0> boss.add_employee(drone)
=> etc.
```

`include` 是一个方法调用这一事实有着有趣的含义。对象模型不是静态的，你可以选择在某些情况下让 BusinessPerson 包含 Employer，而在其他情况下则不包含。实际上，你可以做出 *逐个实例* 而非逐个类的对象模型决策。`extend` 方法的工作方式类似于 `include`，但作用于特定实例。因此，一个特定的人可以在运行时成为 Employer：

```
irb(main):001:0> require 'business_person'
=> true
irb(main):002:0> p = Person.new("Stu", "Halloway")
=> #<Person:0x5490c @first_name="Stu", @last_name="Halloway">
irb(main):003:0> class <<p; ancestors; end
=> [Person, Object, Kernel]
irb(main):004:0> p.extend Employer
=> #<Person:0x5490c @first_name="Stu", @last_name="Halloway">
irb(main):005:0> class <<p; ancestors; end
=> [Employer, Person, Object, Kernel]
```

变量 `p` 开始时是一个“普通的老式 Person”，其类祖先为 `[Person, Object, Kernel]`。`extend Employer` 调用将 `p` 也变成了 Employer，祖先列表也相应地发生了变化。看起来很奇怪的语句 `class <<p` 访问的是 `p` 的 *单例类*。单例类也许更应该被称为特定于实例的类。你已经修改了 `p` 的继承层次结构，所以它不再“只是一个 Person”。它现在有了自己的特定于实例的类，该类跟踪其独特的祖先列表。

#### 3.9 Functions

严格来说，Java 和 Ruby 都没有函数。然而，谈论函数是合理的：有时函数会很方便，Java 和 Ruby 都有处理这些情况的重要惯用法。考虑这个简单的例子：一个程序从标准输入读取一些行，然后按排序后的顺序打印出来：

```java
import java.io.*;
import java.util.*;

public class SortWords {
  public static void main(String[] args)
      throws IOException {
    BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
    List al = new ArrayList();
    String line = null;
    while (null != (line = br.readLine())) {
      al.add(line);
    }
    Collections.sort(al);
    System.out.println("sorted:");
    for (Iterator it = al.iterator(); it.hasNext(); ) {
      System.out.println(it.next());
    }
  }
}
```

以下是用 Ruby 编写的等效程序：

```ruby
puts readlines.sort.unshift("sorted:\n").join
```

两个程序都会产生如下输出：

```
$ ruby samples/sort_words.rb
quick
brown
fox       (close stdin here with Ctrl-D or equivalent...)
sorted:
brown
fox
quick
```

目前一切正常。但如果你想按其他条件排序，比如单词长度或元音的出现频率呢？如果你能想象出很多不同的条件，或者新的条件可能在运行时出现，你很快就会想要一个通用的解决方案，它可能看起来像这样：

```
Collections.sort(al, sortByWordLength);
```

用英语读作“使用函数 `sortByWordLength()` 来比较单词，对集合 `al` 进行排序”。事实上，Java 的工作方式正是如此——只是没有使用那个“函数”。相反，你可以用已有的部分——接口和继承——来构建一个函数式的对象。Java 的集合 API 提供了一个 `Comparator` 接口：

```java
public interface Comparator {
    int compare(Object o, Object o1);
}
```

你可以编写自己的类来实现 `Comparator`，并按照你关心的条件比较字符串。如果第一个对象较小，则返回负数；如果对象相等，则返回 0；如果第二个对象较小，则返回正数。仅仅为了指定排序顺序而创建一个全新的类通常是一个很大的岔路，因此 Java 提供了一个名为 *匿名内部类* 的快捷方式。使用匿名内部类，你可以直接在 `sort` 调用中指定排序的“函数”：

```java
Collections.sort(al, new Comparator() {
    public int compare(Object o, Object o1) {
        return ((String)o).length() - ((String)o1).length();
    }
});
```

*Java 的匿名内部类，当以这种方式使用时，实际上是名不副实的函数。* 一个排序函数返回负数、0 或正数在 Java、Ruby（以及许多其他语言）中是很常见的。在 Ruby 中，你可以使用块来实现排序的“函数”：

```ruby
sorted = readlines.sort {|x,y| x.length-y.length}
puts "sorted:\n#{sorted.join}"
```

块语法（花括号 `{}` 或 `do...end`）与你在 2.4 节《集合与迭代》（第 47 页）中研究的语法相同。在 Ruby 中，当你想“将一个函数传递给一个方法”时，通常会使用块。函数传递在 Java 和 Ruby 中都是非常常见的惯用法。Java 中其他明显的例子包括 Swing 中的事件处理、使用并发 API 调度 Callable，以及在 PrivilegedAction 上强制执行安全约束。在 Ruby 和 Rails 中，这种惯用法甚至更为常见。

块可用于实现任务的包装器。例如，假设你想调用一个你*期望*会引发异常的函数。你可以像这样编写一个包装器：

```ruby
def expect_exception(type)
  begin
    yield
  rescue type => e
    return
  end
  raise "Expected exception: #{type}"
end
```

Ruby 的 **yield** 语句执行块中的代码（如果传递了块的话）。`expect_exception` 的工作原理如下：“调用传入的块，如果引发类型为 `type` 的异常则返回。否则，引发异常。” 给定这个 `expect_exception` 的定义，以下代码可以无故障地返回：

```ruby
expect_exception(ZeroDivisionError) {10/0}
```

当 `expect_exception` 遇到 **yield** 时，块中的代码（`10/0`）被执行。以下调用将失败并引发 `Expected exception: ZeroDivisionError`：

```ruby
expect_exception(ZeroDivisionError) {}
```

还有第二种调用块的语法。除了使用 **yield** 之外，你还可以用显式参数捕获块（如果有的话）。块参数必须列在最后，并以 `&` 符号为前缀：

```ruby
def expect_exception(type, &blk)
  begin
    blk.call if block_given?
  rescue type => e
    return
  end
  raise "Expected exception: #{type}"
end
```



无论选择哪种语法，你都可以调用`block_given?`来判断是否有代码块被传入方法。（对于`expect_exception`而言，不传入代码块将显得*极端多疑*——毕竟*什么都不做*是不会引发异常的！）

代码块在Ruby编程中极为常见，也是Java程序员最大的语法障碍之一。请记住，代码块提供了一种简洁的语法，其功能等同于Java中用于执行相同操作的接口加匿名内部类。

本章介绍的Ruby惯用法，加上一些更高级的技术，可以大大减轻重复代码给应用程序带来的负担。Web开发中最重复的任务之一就是在对象和其背后的（通常是）数据库行之间进行转换。在下一章中，你将看到ActiveRecord如何运用Ruby惯用法，创建出一个既简洁又优雅的数据访问API。

## 第4章

### 使用ActiveRecord访问数据

Martin Fowler在2006年RailsConf的主旨演讲中，将Rails的ActiveRecord描述为他所见过的“活动记录”模式最佳且最完整的实现。该模式及其库直接在数据建模对象上暴露持久化相关的行为。其他技术则选择将数据存储的感知能力转移给其他层（DAO、数据门面以及容器本身）。通过将这种知识嵌入领域对象，ActiveRecord在模型及其底层数据库之间建立了紧密的耦合。这种紧密耦合通过一系列关于模型如何映射到数据模式的假设而变得透明。当人们谈论Rails是“固执己见的软件”时，他们通常指的是ActiveRecord及其关于领域对象和数据表映射的特定理念。

虽然ActiveRecord是Rails的一部分，但你也可以将其作为一个独立的gem进行安装：

```
gem install activerecord
```

我们将把ActiveRecord与Hibernate (http://www.hibernate.org) 进行比较，后者是一个高质量的O/RM框架，很可能是Java世界中最受欢迎的选择。正如你将在本章中看到的，ActiveRecord和Hibernate在一个深刻、根本性的方面存在差异：Hibernate支持缓存，而ActiveRecord不支持。因此，对于一些常见的使用模式，Hibernate具有更好的性能特性，但ActiveRecord更易于使用。

当然，Ruby中也可以实现O/RM缓存，Java中也有更轻量级的解决方案。我们选择最流行的框架，是因为这很可能是你最熟悉的那个。

在本章的大部分内容中，我们将直接使用ActiveRecord gem。这对于与Hibernate（它也是一个独立的库）进行比较很有用。此外，你可能会发现Ruby是自动化数据库任务的好语言，并选择在Rails Web应用程序之外使用ActiveRecord。当然，我们也会展示ActiveRecord如何融入Rails。

本章（以及全书后续部分）的大部分示例代码都引用了Rails XT示例应用程序。请务必阅读下一页名为“配置Rails XT应用程序”的侧边栏；执行其中的步骤，以便你能跟随示例操作。

#### 4.1 建立连接

大多数Java应用程序与关系数据库交互，几乎总是通过JDBC。每个RDBMS都有不同的API；JDBC通过提供标准化的API来隐藏这些区别。JDBC提供者充当JDBC与你所针对的具体RDBMS之间的桥梁。作为Java开发者，你的工作就是安装合适的驱动程序，实例化它，并将其提供给JDBC库以供应用程序使用。

ActiveRecord同样使用提供者模型，但将提供者称为*适配器*。适配器可以是纯Ruby实现，也可以是Ruby/C混合扩展。在你的应用代码中，你只需指定要使用的适配器名称；ActiveRecord将提供Ruby桥接代码，并负责加载本地扩展（如果需要）。如果适配器未提供或无法加载，ActiveRecord将抛出一个详细描述问题的异常。

你可以通过编程方式配置ActiveRecord，也可以通过配置文件配置Ruby。要通过编程方式配置连接，请在ActiveRecord::Base上调用`establish_connection`方法：

```
require 'rubygems'
require_gem 'activerecord'

ActiveRecord::Base.establish_connection(
  :adapter=>:mysql,
  :database=>:rails4java_development
)
```

除了指定适配器和数据库，你还需要指定连接设置，如用户名和密码。然而，ActiveRecord会尽可能使用默认参数，因此之前的连接将使用root/无密码，这是MySQL的标准初始设置。在Rails应用程序中，你不必自己建立连接。Rails会自动从`config/database.yml`读取连接设置。默认情况下，database.yml包含开发、测试和生产环境的设置：

```
development:
  adapter: mysql
  database: rails4java_development
  username: root
  password:
  host: localhost
```

```
test:
  adapter: mysql
  database: rails4java_test
  username: root
  password:
  host: localhost
```

```
##### 生产环境配置类似
```

该文件是YAML格式（YAML不是标记语言）。如你所见，配置是重复的。如果愿意，你可以通过使用YAML的*别名*和*锚点*来DRY¹化。`&`引入一个别名，然后`*`创建一个引用该别名的锚点。

```
irb(main):004:0> YAML.load "[&foo 1, *foo, *foo]"
=> [1, 1, 1]
```

将别名应用于Rails数据库配置的通用部分，结果如下：

```
common: &shared
  adapter: mysql
  username: root
  password:
  host: localhost
```

```
development:
  database: rails4java_development
  <<: *shared
```

1. DRY代表“不要重复自己”。我们既用作名词也用作动词，因此“DRY化你的代码”就是消除重复。关于DRY为何如此重要的深入讨论，请参阅《程序员修炼之道》[HT00]。

> ### 关于多个数据库怎么办？

默认情况下，Rails假设所有模型来自同一个数据库。如果你需要从不同的数据库中获取不同的模型，你可以在特定的模型类上覆盖`establish_connection()`。此外，ActiveRecord在类型层次结构中尊重这些设置。每个模型类都使用在层次结构中与其最接近的连接设置；因此，如果模型本身有自定义设置，将被使用。接下来，将使用其直接父类的设置，依此类推，直到追溯回ActiveRecord::Base。

```
test:
  database: rails4java_test
  <<: *shared
production:
  database: rails4java_production
  <<: *shared
```

`<<`被称为*合并键*，它将一个映射插入另一个映射中。因此，所有三个数据库配置共享“common”中的所有值。

#### 4.2 使用迁移管理数据库模式版本

是什么让代码敏捷，即易于改变？大多数开发者的回答会是“自动化测试和版本控制”。不幸的是，数据模式没有得到代码那样的关爱。即使是代码适应敏捷的开发团队，也难以应对冻结的、不变的数据库模式。

这就引出了迁移。迁移是Rails创建、修改和版本化数据库模式的方式。通过迁移，你的数据库模式可以（几乎）像代码库一样敏捷。

单个迁移将模式更改与特定时间点关联起来，Rails提供脚本让你在模式上向前或向后“转动时钟”。我们不会将迁移与任何特定的Java方法进行比较，因为在Java领域并没有接近标准惯例的方法。



迁移是一段Ruby代码，可以执行两个任务：以某种方式修改数据库模式，以及在可能的情况下撤销该修改。现在我们将展示如何使用迁移来为示例应用程序创建数据模式。我们的第一个模型对象是Quip，即博客圈中的一句妙语。要创建这个quip，我们执行了以下操作：

> script/generate migration create_quips

这将创建一个名为`db/migrate/001_create_quips.rb`的新迁移文件。然后我们编辑该迁移文件，使其内容如下：

下载`code/rails_xt/db/migrate/001_create_quips.rb`

```
class CreateQuips < ActiveRecord::Migration
  def self.up
    create_table :quips do |t|
      t.column :text, :text
      t.column :author_id, :int
    end
  end

  def self.down
    drop_table :quips
  end
end
```

`self.up()`方法定义了如何创建quips表，而`self.down()`方法则定义了如何逆转该过程。请注意，表的创建是用Ruby代码完成的，而不是原始的SQL语句。这使得迁移能够在不同的数据库之间移植。当然，如果你需要使用数据库特定的功能，或者进行Migrations API当前不支持的操作，也可以使用原始SQL。

你可以通过运行`rake migrate`来执行迁移：

```
$ rake migrate
(in /Users/stuart/FR_RAILS4JAVA/Book/code/rails_xt)
== CreateQuips: migrating ======================
-- create_table(:quips)
   -> 0.3117s
== CreateQuips: migrated (0.3133s) ==============
```

现在你的数据库中就有了一个quips表。你也可以使用特定的版本号来运行迁移。所有迁移文件的文件名前缀都是一个版本号，例如`001_create_quips.rb`。当你迁移到某个特定版本时，Rails会检查当前模式的版本。如果你请求一个更新（版本号更高）的版本，Rails会调用相应的`up()`方法。如果你请求一个更旧（版本号更低）的版本，Rails会回溯调用`down()`方法。

### Java中的模式版本控制

对于许多Java应用程序来说，数据模式的维护常常被忽视。根据我们的经验，很少有数据模式由源代码控制系统管理，更不用说能够轻松跟踪模式的版本了。一些库提供了这方面的解决方案；例如，Hibernate和Kodo提供了从元数据生成模式或反向操作的工具，这为随时间跟踪数据库变更提供了自动化策略。

使用Hibernate时，如果你已经对业务对象进行了更改并希望管理模式更新，你可以在`.hbm.xml`文件中指定新的属性，然后运行Hibernate提供的SchemaUpdate工具。该工具会尝试检索当前模式，并将其与最新的`.hbm`文件中的值进行比较。任何可以被当前JDBC驱动程序处理的差异都将被写入数据库。这很方便，但有两个主要缺点：首先，如果驱动程序无法处理该更改，则更改不会生效；其次，没有自动化的方法来逆转该过程。同样，Kodo提供了Mapping Tool来确保数据模式与当前对象模型保持同步，但它不提供独立管理模式的自动化策略，仅关注单向转换。

由于`CreateQuips`是我们的第一个迁移，我们能回退到的唯一版本是0，即回到起点：

```
$ rake migrate VERSION=0
(in /Users/stuart/FR_RAILS4JAVA/Book/code/rails_xt)
== CreateQuips: reverting ====================
-- drop_table(:quips)
   -> 0.2387s
== CreateQuips: reverted (0.2401s) ===========
```

Rails在数据库中使用一个额外的表来跟踪迁移版本。如果你查看一个Rails应用程序，你会看到一个名为`schema_info`的表。该表有一列名为`version`，以及一行数据，其中包含模式的当前版本号。

像我们这里这样在单个迁移中前后回滚，几乎不值得大费周章。迁移的威力在于你需要随时间对数据库进行一系列修改的情况。例如，想象一下你需要更改一个已在生产环境中的应用程序的模式。你可以在开发和测试环境中构建和测试你的迁移，然后在确信一切正常后在生产环境中运行它们。如果犯了错误，你总是可以运行一个回滚迁移，将模式恢复到最后已知的良好状态。

因为这些迁移是用Ruby而不是SQL编写的，所以它们依赖数据库适配器来生成相应的SQL语句以进行所需的修改。只要坚持使用纯Ruby API，你可以像在MySQL上一样轻松地在Oracle上运行这个迁移。迁移的一个有趣特性是主键字段的自动生成。请注意，我们创建quips表时从未指定过`id`列。对于users和roles表，ActiveRecord会自动创建一个名为`id`的列，并使用当前数据库的默认方法来管理该列的值。

迁移可以在Rails之外使用。实际上，这种用于模式版本控制的迁移方法非常有用，以至于我们也将其用于所有的Java项目。如果你像我们一样处于多语言环境中，迁移可以提供一种很好的方式，让你通过使用它来支持现有的Java项目，从而实践Ruby。

我们已经以敏捷的方式构建了示例应用程序，根据需要增量扩展模式。浏览`db/migrate`目录中的迁移文件，感受一下迁移能提供什么。

#### 4.3 将数据映射到类

在Hibernate、JDO、EJB和其他Java持久化库中，映射历史上都是在单独的XML或属性文件中完成的。对于Hibernate，有`hibernate-configuration.xml`以及各种`.hbm.xml`文件。在Kodo中，有`persistence.xml`文件。使用EJB时，则有所有的描述符文件。最近，随着Java 5.0注解、Jakarta Commons Annotations项目以及Spring元数据支持的发布，内联配置正变得越来越普遍。

ActiveRecord依赖于约定优于配置。在可能的情况下，ActiveRecord通过对数据模式进行反射来猜测正确的配置。当你确实需要特定的覆盖时，只需在模型类中直接指定覆盖即可。

##### 约定

给定一个模式，创建Hibernate模型类的过程如下：首先，创建一个字段命名合理的普通Java对象（POJO）：

```
private long id;
private String firstName;
private String lastName;
private String middleName;
private String bio;
private String url;
```

为这些字段创建JavaBean访问器：

```
public String getFirstName() {
    return firstName;
}

public void setFirstName(String firstName) {
    this.firstName = firstName;
}
// 为每个字段重复此操作
```

然后创建一个映射，告诉Hibernate如何将数据库列与对象属性关联起来：

```
<?xml version="1.0"?>
<!DOCTYPE hibernate-mapping PUBLIC "-//Hibernate/Hibernate Mapping DTD 3.0//EN"
 "http://hibernate.sourceforge.net/hibernate-mapping-3.0.dtd">
<hibernate-mapping>
    <class name="Person" table="people">
        <id name="id" type="java.lang.Long">
            <generator class="native"/>
        </id>
        <version name="version" column='lock_version'/>
        <property name="firstName" type="string" column="first_name"/>
        <property name="lastName" type="string" column="last_name"/>
        <property name="middleName" type="string" column="middle_name"/>
        <property name="bio" type="string" column="bio"/>
        <property name="url" type="string" column="url"/>
        <set name="quips" inverse="true" cascade="all">
            <key column="author_id"/>
            <one-to-many class="Quip"/>
        </set>
    </class>
</hibernate-mapping>
```

ActiveRecord方法只需要一行Ruby代码，不需要YAML或XML。*只需创建一个名称正确的类：*

```
class Person < ActiveRecord::Base; end
```

就是这样。ActiveRecord会扫描数据库元数据，寻找名为`people`（类名`Person`的复数形式）的表。然后它会自动生成所有必要的构造函数、字段、访问器方法，甚至查找器方法。

##### 覆盖默认值

当约定优于配置猜测正确一切时，它看起来棒极了。真正的考验在于当你需要一些自定义时会发生什么。假设你的类名和表名不遵循Rails的约定。对于你的`people`表，你想要使用`Peeps`类。没问题：

```
$ script/console
>> class Peeps < ActiveRecord::Base
>>   set_table_name :people
>> ended<
```

`set_table_name()`类方法覆盖了Rails的常规命名规则。其他约定也有各自的覆盖方法，所以你永远不会被“Rails的方式”束缚住。还要注意，这个配置是Ruby代码，写在类定义内部。这与大多数Java配置（通常是位于单独文件中的XML）有着显著的不同。

我们是在`script/console`会话中执行了前面的Peeps示例。我们通常不会在交互式会话中编写模型代码，但这确实是一个令人满意的演示，展示了Rails在回应你的意图时是多么简单和动态。只需前面三行代码，你现在就可以完全访问`people`表了：

```
>> Peeps.create :first_name=>'Dave', :last_name=>'Thomas'
=> #<Peeps:0x2459e0c ...>
>> Peeps.count
=> 3
>> Peeps.find(:all, :order=>'first_name asc').map(&:first_name)
=> ["Dave", "Justin", "Stuart"]
```

我们将在下一节中看到这些以及其他CRUD（创建、读取、更新和删除）方法是如何工作的。



#### 4.4 创建、读取、更新和删除：访问模式

一旦你定义了数据库模式并创建了一些对象映射，就可以开始访问数据了。由于 ActiveRecord 是一个对象/关系映射（O/RM）框架，你通常通过面向对象的 API 来访问数据。

然而，与任何 O/RM 框架一样，这些方法并不总是适合手头的任务。必要时，你可以深入到面向对象的表象之下，直接使用 SQL 语句来对数据库执行所需的操作。

### 加载数据

在 Hibernate 中，加载数据的唯一机制是通过 Session 对象。要从数据库加载单个对象，你使用 `session.load`；要加载对象集合，你则使用 `session.find` 或 `session.criteria_query`。让我们来看最简单的形式：通过 ID 加载单个对象：

```java
Download code/hibernate_examples/src/AccessPatterns.java

Quip quip = null;
Session sess = null;
try {
  sess = factory.openSession();
  quip = (Quip)sess.get(Quip.class, new Long(1));
} finally {
  sess.close();
}
```

Hibernate 希望确保你的持久化类是 POJO（简单旧 Java 对象）。因此，持久化对象本身对 Hibernate 一无所知²。实际的持久化 API 是通过一个 Hibernate 对象——Session 来提供的。

持久化方法在 Session 上被调用，并传入请求的持久化类型。这段代码片段也展示了使用 Hibernate 的经典范式：始终在 finally 块中尽快关闭 session。³

+ 2. 纯粹主义者可能会说“几乎一无所知”，因为类仍然知道它们在数据库中的 ID。
+ 3. 不要把“关闭 session”变成一个可以复制粘贴复用的模式。相反，应该使用像 Spring 的 HibernateTemplate 这样的工具。

ActiveRecord 的侵入性更强，要求持久化类型继承一个公共祖先：`ActiveRecord::Base`。作为回报，模型直接提供持久化能力，而不需要 Session 这样的东西。以下是 ActiveRecord 的版本：

```ruby
q = Quip.find(1)
```

持久化行为是持久化类自身的一部分，而不是一个第三方实体。因此，你直接在 `Quip` 上调用 `find()`。连接管理是完全隐式的，所以你不需要关闭连接。以下是 Hibernate 可能加载所有 Quip 的一种方式。

> 既然我们已经提到了关闭 session 的必要性，我们将不再在正文中重复展示相关代码。

```java
quips = sess.createCriteria(Quip.class).list();
```

这是 ActiveRecord 的方式：

```ruby
quips = Quip.find(:all)
```

同样，Hibernate 是非侵入式的，将查找方法放在 Session 上，而 ActiveRecord 直接使用 Quip。这里还有另一个区别。Hibernate 的 session 有大量不同的方法，而 ActiveRecord 倾向于使用较少的方法集，但提供各种可选参数，例如前面的 `:all`。这种差异直接源于类型系统的不同。Java API 需要不同的方法来处理不同的返回类型。

接下来，我们添加一些条件来限制查询结果。Hibernate 暴露了一个面向对象的 Criteria API 来访问各种条件。例如，我们加载一些 Person，但只加载名字为 Justin 的那些。当然，按姓氏排序：

```java
people = sess.createCriteria(Person.class)
    .add( Expression.eq("firstName", "Justin"))
    .addOrder(Order.asc("lastName"))
    .list();
```

ActiveRecord 不使用方法链，而是采用 Ruby 的标准技术——允许传递一个选项哈希：

```ruby
p = Person.find(:all,
    :conditions => "first_name = 'Justin'",
    :order => "last_name ASC")
```

前面的两个代码示例都假设你正在使用硬编码的条件（"Justin" 是一个字面量，用户无法更改）。如果你需要基于用户输入进行查询，前面的方法是不安全的，因为存在 SQL 注入攻击的风险。

避免 SQL 注入攻击最简单的方法是使用显式的参数化查询，而不是通过字符串连接来创建 SQL 语句。假设 `name` 是来自用户输入的“不安全”变量，你会这样做：

```java
Criterion c = Restrictions.sqlRestriction("{alias}.first_name = ?",
                                    name,
                                    Hibernate.STRING);
p = sess.createCriteria(Person.class).add(c).list();
```

在 ActiveRecord 中，正如你现在所预期的，这是通过传递一个可选参数给 `find()` 来完成的：

```ruby
p = Person.find(:all,
               :conditions => ["first_name = :fname", {:fname=>name}])
```

`:conditions` 选项被设置为一个值数组。数组中的第一个值是参数化的 SQL 片段；它可以包含任意数量的形如 `:paramname` 的命名参数。数组的其余部分是一个 Ruby 哈希，包含用于设置参数的键/值对。

还有其他几个选项，我们不会详细讨论。例如，你可以指定 `:first` 而不是 `:all`，以仅返回第一个结果。如果你传递一个索引数组作为第一个参数，ActiveRecord 将找到主键在该列表中的所有类实例。

ActiveRecord 还允许你通过属性来搜索记录。例如，你可以这样写：

```ruby
p = Person.find_by_first_name('Justin')
ps = Person.find_all_by_first_name('Justin')
```

ActiveRecord 会自动创建一个查询，同时正确地转义条件值。这些 finder 方法可用于对象上的所有属性，以及属性的所有组合。它们也接受与常规 find 方法相同的所有选项。

所以你也可以这样写：

```ruby
Download code/rails_xt/samples/activerecord/access_patterns.rb
p = Person.find_by_first_name_and_last_name('Justin', 'Gehtland')
p = Person.find_by_first_name('Justin', :order=>'last_name ASC')
```

### 持久化数据

将更改保存到数据库涉及很多复杂性，其中大部分我们将在本章后面介绍。例如，你如何将更改包装在一个事务中（第 4.8 节，*事务、并发和性能*，第 125 页）？验证规则何时被应用（第 4.5 节，*验证数据值*，第 113 页）？更改如何在关系间级联（第 4.7 节，*传递性持久化*，第 121 页）？目前，我们将专注于将简单的更改传达给数据库行这一简单任务。

### 插入新记录

在 Hibernate 中，创建新记录的路径相当直接。只需创建所需类的一个实例。由于 Hibernate 使用 POJO，因此你如何创建对象并不重要。

你可以调用构造函数、调用工厂方法，或者从其他框架获取对象。重要的任务是最终将对象与一个 session 关联起来，例如调用 `save()`：

```java
Download code/hibernate_examples/src/AccessPatterns.java
Person p = new Person();
p.setFirstName("Dave");
p.setLastName("Thomas");
sess = factory.openSession();
sess.save(p);
sess.flush();
```

ActiveRecord 允许类似的方法，但你直接在模型对象上调用 `save()`：

```ruby
Download code/rails_xt/samples/activerecord/access_patterns.rb
p = Person.new
p.first_name = 'Dave'
p.last_name = 'Thomas'
p.save
```

`save()` 方法被配置为在无法保存记录时返回 false。如果你希望在失败时抛出异常，请改用 `save!()` 方法。（我们将在第 4.5 节，*验证数据值*，第 113 页，讨论如何获取关于失败的更具体信息。）

##### 乔问道...

##### 那些 Finder 方法都是从哪里来的？

一旦你考虑到所有可能的组合，ActiveRecord 的 finder 方法似乎拥有近乎无限的方法数量：

+ Person.find_by_first_name
+ Person.find_by_last_name
+ Person.find_by_middle_name
+ Person.find_by_first_name_and_middle_name
+ Person.find_by_first_name_and_last_name
+ 等等。

诀窍在于 `method_missing()`。如果一个 Ruby 类实现了 `method_missing()`，那么对于任何与特定方法不匹配的方法名，都会调用它。例如，这段代码：

```ruby
Download code/rails_xt/samples/activerecord/do_anything.rb

class DoAnything
  def method_missing(name, *args)
    puts "I can do anything, even #{name}"
  end
end

d = DoAnything.new
d.jump
d.dance
d.find_by_first_name_and_last_name
```

将输出以下内容：

```
I can do anything, even jump
I can do anything, even dance
I can do anything, even find_by_first_name_and_last_name
```

`method_missing` 的方式类似于在 Java 中编写一个 InvocationHandler 并使用该 handler 来创建动态代理。与 InvocationHandlers 一样，`method_missing` 应该谨慎使用。严重依赖 `method_missing()` 的程序很容易让开发者和开发工具都感到困惑。



##### 乔问...
##### 为什么 ActiveRecord 不必重新附加到会话？

你无法“重新附加到会话”，因为，呃，根本就没有会话。

为什么 Hibernate 不能同样简单呢？Hibernate 的会话不仅仅是与数据库的连接；它也是一个缓存作用域。Hibernate 会话的复杂性为你换来了一些东西：缓存的功能，包括我们之前提到的延迟写入更新。这是一个直接的权衡：你想要简单，还是想要缓存？

Hibernate 使用延迟写入来处理 SQL 插入。它不会立即写入数据库，而是累积待处理的更新，并在可能的情况下通过一次网络往返完成所有操作。ActiveRecord 没有提供这种级别的抽象；像 `save()` 这样的调用会立即执行它们所说的操作。

你永远不需要为 ActiveRecord 对象编写初始化程序。ActiveRecord 对象总是接受一个属性哈希，因此你可以在一行代码中创建和初始化对象：

```ruby
p = Person.new :first_name=> 'Dave', :last_name=> 'Thomas'
p.save
```

如果这看起来仍然代码太多，你可以通过调用 `create()` 或 `create!()` 将 `new()` 和 `save()` 结合成一步：

```ruby
p = Person.create :first_name=> 'Dave', :last_name=> 'Thomas'
```

你甚至可以将 `find()` 和 `create()` 结合成一步。以 `find_or_create` 开头的方法会尝试查找现有记录（如果可能），否则就创建一个：

```ruby
p = Person.find_or_create_by_first_name_and_last_name 'Dave', 'Thomas'
```

### 更新现有记录

Hibernate 风格的数据修改最常见的模式很简单。从数据库中检索一条记录，将其从会话中分离，允许用户进行修改，然后持久化这些修改：

```java
//p 是从先前会话中分离出来的 Person
sess = factory.openSession();
sess.saveOrUpdate(p);
p.setMiddleName("Brian");
sess.flush();
```

这里稍微棘手的部分是记住要将其附加到会话。有几种方法可以做到这一点；`saveOrUpdate()` 是最容易使用的，因为你不需要知道对象是否已存在于数据库中。

ActiveRecord 对于简单更新重用了 `save()` 方法。就像 Hibernate 的 `saveOrUpdate()` 一样，ActiveRecord 的 `save()` 会“做正确的事情”，根据对象是否已存在于数据库中来选择插入或更新：

```ruby
##### p 是来自某个地方的 person 对象
p.middle_name = 'Brian'
p.save!
```

当你没有现成的实例时，ActiveRecord 提供了一种快捷方法来更新特定记录。你无需加载实体、更新其值然后保存，而是可以调用 `update()`，它接受一个 ID 和一个包含要保存的属性和值的哈希：

```ruby
Person.update(2, :middle_name=> 'Brian')
```

一个类似的方法是调用 `update_attributes()`。给定一个实例，此方法会设置多个属性并将更改提交到数据库。这在 Rails 控制器方法中非常方便：

```ruby
@person = Person.find(params[:id])
if @person.update_attributes(params[:person])
  # 更新成功...
```

在这里，你可以看到端到端命名约定带来的简洁性。在一行代码中，参数从 Web 表单中提取出来，分配给一个对象，并提交到数据库。

> 4. 从表单参数直接转换到模型属性会引发安全问题。我们在第 10.4 节《1. 未验证的输入》（第 293 页）中展示了 Rails 如何解决此问题。

### 删除记录

Hibernate 提供了一种简单机制来删除对象。调用 `session.delete()`，并传入你要删除的持久化对象：

```java
// 下载代码/hibernate_examples/src/AccessPatterns.java
sess = factory.openSession();
Person p = (Person) sess.get(Person.class, new Long(2));
sess.delete(p);
sess.flush();
```

Hibernate 将在会话刷新时，发出删除语句以从数据库中移除该记录。如果不发出自定义查询，这就是 Hibernate 中删除记录的所有可用选项。

另一方面，ActiveRecord 提供了许多不同的策略来删除记录。最明显的是在要删除的实例上调用 `destroy()`。这会导致 ActiveRecord 立即发出移除该记录所需的删除语句：

```ruby
##### 下载代码/rails_xl/samples/activerecord/access_patterns.rb
p = Person.find(2)
p.destroy
```

这会删除底层记录，但内存中的实例 `p` 仍然存在，如果你需要引用原始值的话。内存中的实例被冻结（frozen），这样你就不会意外地将其误认为是一个活动对象。（关于 Ruby 冻结的描述，请参见第 **3.2** 节 *可变与不可变对象*，第 **74** 页。）

还有一个并行的类级别 `destroy()` 方法，它接受一个 ID 或一个 ID 数组作为参数。

对于传入的每个 ID，`destroy()` 首先加载给定的对象，然后调用其 `destroy()` 方法。这似乎有些小题大做，但这为生命周期回调提供了运行的机会。例如，你可能有一个过滤器出于某种安全约束而阻止删除。（参见第 **4.6** 节 *生命周期回调*，第 **116** 页。）

#### 4.5 验证数据值

声明式验证是对对象模型的强大补充。你无需编写代码，只需声明约束，然后可以在对象生命周期的不同点强制执行这些约束。例如，以下是使用 Hibernate 验证器声明的一些模型约束：

```java
// 下载代码/hibernate_examples/src/User.java
@NotNull
@Length(min=3, max=40)
public String getLogin() {
    return login;
}
```

即使你从未使用过 Java 5 注解，也很明显这些验证规则的作用。登录名（login）属性不能为空，且长度必须在 3 到 40 个字符之间。

以下是 ActiveRecord 中的一个类似验证：

```ruby
##### 下载代码/rails_xl/app/models/user.rb
validates_presence_of :login, :email
validates_length_of :login, :within => 3..40
```

同样，登录名不能为空，且长度必须在 3 到 40 个字符之间。

Hibernate 验证直接声明在它们所引用的属性之前。ActiveRecord 验证则明确命名它们所引用的属性，因此前面的代码可以在同一行中约束登录名和电子邮件。ActiveRecord 验证可以在模型类中的任何位置声明，但通常声明在顶部。

一旦你声明了一些验证，你可以显式地验证一个对象。在 Hibernate 中，`ClassValidator.getInvalidValues()` 将返回对象上所有无效值的数组：

```java
// 下载代码/hibernate_examples/src/Validations.java
User u = new User();
ClassValidator v = new ClassValidator(User.class);
InvalidValue[] errors = v.getInvalidValues(u);
```

在 ActiveRecord 中，验证方法如 `errors` 是在模型对象本身上调用的：

```ruby
>> script/console
Loading development environment.
>> u = User.new
>> u.valid?
=> false
>> u.errors[:login]
=> ["is too short (minimum is 3 characters)", "can't be blank"]
```

调用 `valid?()` 会填充 errors 哈希。键是属性名，值是验证错误。

### 在哪一层进行验证？

在用 Java 编写 Web 应用程序时，你可以通过以下两种方式之一处理验证：

-   你可以在客户端输入表单时验证表单输入。
-   你可以验证持久化属性。

表单验证的例子包括 Spring 验证器。在持久层，你可能会使用 Hibernate 的验证器。不幸的是，这些层之间没有连接。如果你需要在两层中做类似的验证，你将不得不显式地调用验证器。例如，Hibernate 的验证器可以在数据对象层自动应用，但在 Web 层必须手动调用。（这很容易通过 AOP 改进，我们希望在未来的版本中移除此段落。）

Rails 作为一个统一的开发栈，为你提供了一个单一、标准的地方来表达你的验证规则。这些规则在模型类中描述，在持久化时应用，并一直反馈到 Web 视图层。

除了显式验证之外，O/RM 框架应在保存记录之前进行隐式验证。在 Hibernate 中，尝试保存无效对象会抛出异常：

```java
assertThrows(PropertyValueException.class, new Callable() {
  public Object call()
    throws Exception {
    User u = new User();
    return sess.save(u);
  }
});
```

在 ActiveRecord 中，`save()` 对于无效对象将返回 `false`，而 `save!()` 将抛出异常：

```ruby
>> u.save
=> false
>> u.save!
ActiveRecord::RecordInvalid: Validation failed: ...
```

在撰写本文时，ActiveRecord 验证有一个显著的限制。错误消息以英文报告，并且没有

Rails 中的国际化设施。采用 Rails 的团队要么引入第三方国际化库，要么接受自行实现国际化的成本。

有关入门建议，请参阅 http://wiki.rubyonrails.org/rails/pages/Internationalization。

#### 4.6 生命周期回调

在大多数情况下，模型类的使用方式与其他类相同。特别是，模型实例不需要持续感知 O/RM 层。然而，在某些情况下，对象可能确实需要知道 O/RM 层正在做什么。例如，Rails XT 应用程序的 User 类需要对其与密码相关的属性特别注意。用户会编辑他们的密码，但数据库并不存储密码。为了提高安全性，数据库只存储密码的哈希值。

在某个时刻，User 需要将其密码转换为哈希值并丢弃密码。这应该在什么时候发生？这应该在保存 User 之前立即发生。但 User 本身并不知道它们何时将被保存——那是 O/RM 框架的工作。

这就引出了生命周期接口。O/RM 框架提供了各种各样的生命周期接口，以便对象可以接收容器事件的通知。Hibernate 提供了几种不同的生命周期技术。例如，Hibernate 的事件系统可以钩接到 Hibernate 的任何会话方法中。以下是使用事件来管理 User 的密码和哈希值的方法：

```
Download code/hibernate_examples/src/UserEventListener.java

public class UserEventListener extends DefaultSaveOrUpdateEventListener {
    public void onSaveOrUpdate(SaveOrUpdateEvent event)
            throws HibernateException {
        Object o = event.getObject();
        if (o instanceof User) {
            try {
                ((User) o).hashPassword();
            } catch (NoSuchAlgorithmException e) {
                throw new HibernateException(e);
            }
        }
        super.onSaveOrUpdate(event);
    }
}
```

与 Hibernate 的理念一致，生命周期回调并不在 User 模型本身上。相反，一个 SaveOrUpdateEventListener 接口充当会话上所有保存或加载事件的钩子。（对于其他会话方法，也存在类似命名的接口。）由于该钩子将看到所有模型类型的加载和保存事件，我们使用一个 if 语句来缩小范围到 User（第 5 行）。事件监听器的实际业务只是要求模型对象对其密码进行哈希处理（第 7 行），其余代码都是样板代码。Hibernate 事件监听器必须被注册。有一个 API 用于此目的，但更常见的是使用 XML 配置文件。例如：

```
Download code/hibernate_examples/config/hibernate.cfg.xml
<event type="save-update">
    <listener class="UserEventListener"/>
</event>
```

在 ActiveRecord 中，生命周期方法通常被添加到模型类本身：

```
Download code/rails_xl/app/models/user.rb
before_save :encrypt_password
```

`before_save` 方法直接在 User 类上被调用，并接受一个在保存之前要调用的方法名。（对于持久化生命周期中所有其他重要的方法，也存在类似命名的方法。）事实上，`before_save` 还有其他几种形式。你也可以传递一个代码块：

```
before_save do
  #encrypt here
end
```

你也可以不调用类方法 `before_save`，而是实现一个同样命名为 `before_save` 的实例方法：

```
def before_save
  #encrypt here
end
```

使用以上任何一种技术，保存用户都将自动哈希密码。你可以在 script/console 中轻松验证这一点：

```
>> u = User.new
>> u.login = 'Tom'
>> u.password = u.password_confirmation = 'wombat'
>> u.email = 'contact@relevancellc.com'
>> u.crypted_password        => nil
>> u.save
>> u.password                => nil
>> u.crypted_password        => "81f8a1a1c0f9b92d74c5f65c8d0d5164772fc60a"
```

ActiveRecord 还允许你解耦生命周期方法，将生命周期方法移到与模型类分开的单独类中。我们认为 User 类不需要这样做，因此在 Rails XT 应用程序中没有做这个更改。

但是，很容易在 script/console 中进行临时更改，看看外部生命周期方法是如何工作的。只需任意选择一个类，并让它定义 `before_save()`。由于我们在模型类外部，该方法将接受一个模型参数：

```
>> class SomeLifecycleCallback
>>   def before_save(model)
>>     puts "about to save instance of #{model.class}"
>>   end
>> end
```

现在，我们可以使用 `before_save()` 的另一个变体将 SomeLifecycleCallback 与 User 关联起来：

```
>> class User; before_save SomeLifecycleCallback.new; end
```

要验证 SomeLifecycleCallback 被调用，只需保存一个（有效的！）User：

```
>> u = User.find(:first)
>> u.save
about to save instance of User
```

如果你想为所有模型注册一个回调，更像 Hibernate 的事件系统？很简单。只需将 SomeLifecycleCallback 添加到 ActiveRecord::Base：

```
>> class ActiveRecord::Base; before_save SomeLifecycleCallback.new; end
```

现在所有类型的模型对象都会获得 SomeLifecycleCallback：

```
>> p = Person.find(:first)
>> q = Quip.find(:first)
>> p.save
about to save instance of Person
>> q.save
about to save instance of Quip
```

ActiveRecord 的生命周期回调使用起来令人愉悦。它们就是 Ruby 代码，不需要单独的配置。

生命周期回调本质上是松散类型和松散耦合的。因此，在像 Ruby 这样的动态语言中，生命周期回调感觉很自然。

#### 4.7 关联与继承

到目前为止，在本章中，我们建立了一个简单的关联：一个表中的一行对应一个类的一个实例。非平凡的系统更为复杂。在数据库端，数据库是规范化的，不同的表通过外键链接。在对象端，类通过继承和聚合相关联。

任何 O/RM 框架的一项主要任务是使数据模型中的关系对对象模型可访问，即使隐喻和术语不同。以下部分描述了一些最常见的数据库关系以及它们在 Hibernate 和 ActiveRecord 对象中如何体现。

##### 一对多关系

在一对多关系中，一个表中的单行与第二个表中的任意数量的行相关联。第二个表有一个外键列，该列引用第一个表的主键。

Rails XT 应用程序中，person 和 quip 之间存在一对多关系。`quips` 表有一个 `author_id` 列，该列引用 `people` 表中的 `id` 列。

要在 Hibernate 的对象层面暴露这种关系，我们首先创建将 Quip 与 Person 关联起来的 JavaBeans 属性：

```
Download code/hibernate_examples/src/Quip.java
private Person author;
public Person getAuthor() {
    return author;
}
public void setAuthor(Person author) {
    this.author = author;
}
```

以及反向关系，从 Person 到 Quip：

```
Download code/hibernate_examples/src/Person.java
private Set quips;
public Set getQuips() {
    return quips;
}
public void setQuips(Set quips) {
    this.quips = quips;
}
```

接下来，我们告诉 Hibernate 这些关系。在“一”端，我们在 person.hbm.xml 中添加行：

```
Download code/hibernate_examples/config/person.hbm.xml

<set name="quips" inverse="true" cascade="all">
    <key column="author_id"/>
    <one-to-many class="Quip"/>
</set>
```

对于“多”端，我们更新 quip.hbm.xml：

```
Download code/hibernate_examples/config/quip.hbm.xml

<many-to-one name="author" column="author_id" class="Person"/>
```

在 ActiveRecord 中，Quip 和 Person 之间的关系直接在模型源代码中声明。一个 Person 有多个 Quip：

```
Download code/rails_xl/app/models/person.rb

has_many :quips, :foreign_key=> 'author_id'
```

ActiveRecord 代码读起来几乎像文档。`foreign_key` 键指定了连接的外键是 `author_id`。遵循 Rails 对约定的偏好，`foreign_key` 有一个合理的默认值：表名的单数形式加上 `_id`。如果我们将数据库列命名为 `person_id` 而不是 `author_id`，那么 `foreign_key` 选项就可以省略。在 Hibernate 实现中，我们编写了 bean 访问器来遍历关系。在 ActiveRecord 中，这些方法是根据 `has_many` 声明动态生成的。在运行时，我们可以这样写：

```
Download code/rails_xl/sample_output/has_many.irb

>> p = Person.create :first_name=>'Justin', :last_name=>'Gehtland'
=> (...description of p...)
>> p.quips
=> []
>> q = p.quips.create :text=>'Have fun storming the castle!'
=> (...description of q...)
>> p.quips.empty?
=> false
>> p.quips
=> [(...description of q...)]
>> p.quips.find(:first)
=> (...description of q...)
```

我们没有为 `quips`、`create`、`empty?` 或 `find` 方法编写任何代码。这些便利方法，以及其他一些方法，都是由 `has_many` 自动创建的。



在Quip端，我们使用`belongs_to`来反向声明关系：

```
belongs_to :author, :class_name=> 'Person', :foreign_key=> 'author_id'
```

同样，需要`foreign_key`来覆盖默认设置。此外，在此情况下还需要第二个覆盖。ActiveRecord会从外键猜测拥有实例的类名，这会导致类名为`Author`。`class_name`会覆盖此设置并选择正确的类`Person`。

正如`has_many`一样，ActiveRecord会为`belongs_to`关系自动创建一组访问方法。在前面的示例中，对`author`、`nil?`和`create_author`方法的调用演示了`belongs_to`添加到Quip的一些方法。

### 传递性持久化

以下是一些使用Person和Quip之间一对多关系的代码。

```
sess.beginTransaction();
Person person = new Person();
person.setFirstName("John");
Quip q = new Quip();
q.setText("A stitch in time...");
q.setAuthor(person);
HashSet hs = new HashSet();
hs.add(q);
person.setQuips(hs);
sess.save(person);
sess.getTransaction().commit();
```

Person和Quip类的用法很直接。注意，我们确实需要在两个方向设置关联：第6行的`setAuthor`和第9行的`setQuips`。由于对象是POJO，我们有责任在两个方向建立关系。

调用`save(person)`提出了一个有趣的问题。实际上应该保存什么？字面理解的O/RM会简单地保存person，而隐式地忘记关联的quips。另一种选择是传递性持久化：当你保存一个对象时，框架会保存所有相关的对象。

在Hibernate中，两种选择都是可能的——但你无法通过查看代码来判断。在我们的示例项目中，保存person也会保存任何quips，这得益于`person.hbm.xml`中的以下配置行：

```
<set name="quips" inverse="true" cascade="all">
```

`cascade`属性可以接受不同的值，以便不同的操作以不同的方式级联。此外，`cascade`可以为不同的关系设置不同的值。对于双向关系，`cascade`在一个方向可能与另一个方向不同。最后，如果你不想担心`cascade`设置，你总可以为每个对象显式调用`session.save`。

ActiveRecord对传递性持久化的处理更简单但灵活性较低。每种关系类型都有一个级联规则，这些规则是固定的。保存操作会从一到多级联：

```
>> p = Person.new :first_name=>'Lewis'
>> p.add_quips Quip.new(:text=>'Twas brillig...')
>> p.save
>> p.quips[0].new_record? => false
```

保存Person会自动保存Quip。但是保存不会从多到一级联：

```
>> p = Person.new :first_name=>'Mr.'
>> p.add_quips Quip.new(:text=>'I pity the fool...')
>> p.quips[0].save
>> p.new_record? => true
```

Hibernate对传递性持久化的支持更优越，尽管其用法可能令人困惑。

### 一对一、多对多、多态和间接关联

上一节中的一对多讨论代表了Hibernate和ActiveRecord中关联的一般处理方法。与其继续深入，我们总结一下并提供一些实用的观察：

- 在Hibernate中，关联在XML中描述，然后在POJO中编写相应的getter和setter方法。
- 在ActiveRecord中，关联在模型类本身的Ruby代码中描述。你只需这样做；ActiveRecord会为你创建访问方法。
- 使用Hibernate时，你必须做很多重复性工作。最终你在三个地方描述关联：数据模式、模型类和Hibernate配置。Hibernate开发人员通常使用代码生成来减少涉及的重复工作，或者使用Java 5的开发人员可能会选择使用注解。
- 使用ActiveRecord时，重复工作较少：你只需创建数据模式和模型类。“配置”使用了一种更吸引人的语言：Ruby而不是XML。然而，仍然可以进行更多的整合。ActiveRecord可以从模式中推断出更多信息。我们希望ActiveRecord和Hibernate的未来版本都能从数据库模式中推断出更多信息。

除了一对多，ActiveRecord还支持其他常见的关联：一对一和多对多。ActiveRecord还支持通过中间连接表的*间接关联*。ActiveRecord还支持*多态关联*，其中关联的至少一方允许多个具体类。有关这些关系类型的更多信息，请参阅《Agile Web Development with Rails》[TH06]。

### 在数据层建模继承

在前面的章节中，我们讨论了关联——O/RM工具从数据世界传播到对象世界的关系。我们也可以反其道而行之。继承是O/RM框架可以映射到数据世界的对象世界概念。

由于继承用于建模层次结构，我们将使用一个你可能从小学就记得的层次结构：天体。在基类`CelestialBody`下，可能会发现`Star`和`Planet`等。这是一个简化的表定义：

```
create_table :celestial_bodies do |t|
  # 共享属性
  t.column :name, :string
  t.column :type, :string
  # 恒星属性
  t.column :magnitude, :decimal
  t.column :classification, :char
  # 行星属性
  t.column :gas_giant, :boolean
  t.column :moons, :int
end
```

模式只定义了一个表，但我们的关联对象模型有三个类。O/RM层如何知道要创建哪种类型？

最简单的解决方案是在表模式中添加一个*鉴别器列*。鉴别器列只是告诉O/RM为特定数据行实例化哪个具体类。在Hibernate中，你在配置文件中声明鉴别器：

```
<discriminator column="type" type="string"/>
```

然后，鉴别器的某些值与特定子类及其属性相关联：

```
<subclass name="Planet" discriminator-value="Planet">
    <property name="moons" type="integer"/>
    <property name="gasGiant" column="gas_giant" type="boolean"/>
</subclass>
```

你像定义任何其他持久类一样定义`Planet`和`Star`。（你不必为鉴别器声明属性。）唯一的新颖之处在于，对`CelestialBody`的查询可能返回各种不同的具体类：

```
//列表可能包含Stars或Planets
List list = sess.createQuery("from CelestialBody").list();
```

如果存在`type`列，ActiveRecord会将对象的类名存储在`type`列中。从数据库检索对象时，ActiveRecord使用`type`创建正确的类：

```
>> s = Star.new :name=>'Sol', :classification=>'G'
>> s.save
>> o = CelestialBody.find_by_classification 'G'
>> o.name          => "Sol"
>> o.class         => Star
```

由于ActiveRecord使用零配置、零代码的方法，它无法知道哪些列适用于哪些类。因此，你可以为任何子类设置任何属性。你可以给行星一个分类：

```
>> p = Planet.create :name=>'Jupiter', :gas_giant=>true
>> p.classification = 'a very big planet!'
```

或者你可以让恒星有卫星：

```
>> s = Star.create :name=>'Antares', :classification=>'M', :magnitude=>0.9
>> s.moons = 250
```

动态语言支持者认为这种灵活性是一个特性，而不是缺陷。但是，如果你想保证行星永远不会获得恒星属性，只需添加一个验证：

```
class Planet < CelestialBody
  validates_each :magnitude, :classification do |obj, att, value|
    obj.errors.add att, 'must be nil' if value
  end
end
```

`validates_each`方法注册了一个块，该块将为属性`classification`和`magnitude`各调用一次。现在，行星的行为更规范了：

```
>> p = Planet.create!(:name=>'Saturn', :classification=>'A ringed planet')
ActiveRecord::RecordInvalid: Validation failed: Classification must be nil
```

使用一个表支持多个模型类的技术称为*单表继承*，或*每类层次结构表*。Hibernate支持其他一些方法，例如每子类表。使用每子类表时，继承分布在多个表中，Hibernate负责将各部分连接在一起。

ActiveRecord*不*支持每子类表。在实践中，这并不重要。O/RM为继承提供强大支持在Java中很重要，因为继承本身很重要。在Java中，继承层次结构通常是应用程序设计的核心。另一方面，惯用的Ruby程序是鸭子类型的，继承层次结构的"is-a"关系相对不那么重要。事实上，类层次结构通常是完全扁平的。在我们投入生产环境的数百个ActiveRecord类中，我们很少感到需要单表继承，更不用说任何更奇特的技术了。

*单表继承*

#### 4.8 事务、并发和性能

在许多应用程序中，数据库拥有数据，因此数据库的性能和正确性至关重要。O/RM框架的目标之一是将程序员与数据库的复杂性隔离开来。确实，使用良好的O/RM设计可以专注于业务逻辑，而将“困难的部分”留给O/RM。

但这只是*大部分*编程，而不是全部。程序员仍然必须担心至少三个与数据相关的任务：



### 本地事务

Hibernate 包含一个事务 API，它映射到底层数据库的事务功能。下面是一个示例，将多个操作组合成单个事务：

```java
public void saveUsersInTx(User... users) {
  Session sess = HibernateUtil.sf.getCurrentSession();
  Transaction tx = sess.beginTransaction();
  try {
    for (User user: users) {
      sess.save(user);
    }
    tx.commit();
  } catch (HibernateException e) {
    tx.rollback();
    throw e;
  }
}
```

`saveUsersInTx` 方法遍历一个用户对象数组，并尝试保存每个用户。这些用户具有第 4.5 节（验证数据值，第 113 页）中描述的声明式验证。如果所有用户都有效，每个保存操作都会成功，`tx.commit` 会将所有用户写入数据库。但如果任何单个用户无效，`Validator` 将抛出 `HibernateException`。如果发生这种情况，调用 `tx.rollback` 将撤销事务内之前的所有保存操作。实际上，“撤销”这个词并不完全准确，其他保存操作根本不会发生。

这是 ActiveRecord 的版本：

```ruby
def User.save(*users)
  User.transaction do
    users.each {|user| user.save!}
  end
end
```

任何 ActiveRecord 类（如 `User`）都有一个 `transaction` 方法，该方法在底层连接上启动一个事务。提交和回滚是隐式的。退出代码块的异常会导致回滚。正常退出代码块则会导致提交。规则简单且易于记忆。

ActiveRecord 还支持对象本身的事务语义。当你向 `transaction` 传递参数时，这些参数也受事务保护。如果数据库回滚，模型对象上的各个属性值也会回滚。这个实现是 Ruby 的巧妙演示，但在实践中，这个功能很少被使用。在 Web 应用程序中，ActiveRecord 实例通常绑定到表单。因此，我们希望它们保留任何错误的值，以便用户有机会进行更正。

### 所有其他事务

Hibernate 的事务支持远不止前面描述的本地事务。最重要的两种是容器管理事务和分布式事务。

对于容器管理（也称为声明式）事务，程序员不编写显式的事务代码。相反，应用程序代码在容器内运行，容器在适当的时间启动、提交和中止事务。“适当的时间”在配置文件（通常是 XML）中指定。ActiveRecord 不提供对容器管理事务的支持，我们也几乎不怀念它。（任何可以使用容器管理事务完成的事情，也可以使用编程式事务完成。）

分布式事务管理跨不同数据库的数据，甚至管理跨数据库、消息队列和文件系统的数据。ActiveRecord 不提供对分布式事务的支持，当我们需要它时，我们会非常想念它。*Rails 目前不适合需要在不同数据库间强制执行事务语义的系统。* 但别灰心！JRuby 团队（http://www.jruby.org）正在努力使 JRuby on Rails 变得可行。一旦实现，我们就可以访问 Java 的事务 API。

### 乐观锁

想象一个没有乐观锁的世界。

> **Jane：** 我想查看罗利-达勒姆和芝加哥之间的可用航班。
> **计算机：** 给你！
> **John：** 你能帮我规划从芝加哥到波士顿的行程吗？
> **计算机：** 对不起，Jane 正在制定旅行计划。请稍后再试。

许多应用场景是“读后更新”：查看可用航班和座位列表，然后购买一些机票。问题在于平衡数据完整性和吞吐量。如果只有 Jane 可以使用系统（或特定的表或表中的特定行），那么数据完整性得到保证，但 John 只能等待。如果让 John 和 Jane 都使用系统，你就有他们进行冲突更新的风险。

你可以使用许多技巧来平衡数据完整性和吞吐量。最简单有效的技巧之一是在数据库中使用带版本列的乐观锁。每个数据行都有一个版本号列。当用户读取一行时，他们也会读取版本号。当他们尝试更新该行时，会递增版本号。更新是有条件的：只有在版本号未更改时，他们才会更新该行。现在 John 和 Jane 都可以使用系统了。偶尔，John 会尝试更新 Jane 刚刚更改过的行。为了防止 Jane 的更改丢失，我们要求 John 使用新数据重新开始。乐观锁效果很好，因为在大多数系统中更新冲突很少发生——通常 John 和 Jane 都可以进行更改。

在 Hibernate 中，乐观锁很简单。在数据库中定义一个列，并在你的模型对象中关联一个 JavaBean 属性。通常 JavaBean 属性称为 `version`：

```java
private int version;
public int getVersion() { return version;}
public void setVersion(int version) {
  this.version = version;
}
```

在 `Person` 的 Hibernate 配置文件中，将 `version` 属性与数据库中的 `version` 列关联。如果数据库列名为 `lock_version`，如下所示：

```xml
<version name="version" column="lock_version"/>
```

那么 Hibernate 将在读取 `Person` 时填充 `version` 列，并在更新 `Person` 时尝试递增该列。如果版本列已更改，Hibernate 将抛出 `StaleObjectStateException`。ActiveRecord 以同样的方式处理锁，但有一个额外的特点。如果你将列命名为 `lock_version`，ActiveRecord 会自动进行乐观锁。无需在应用程序中添加任何代码或配置。

Rails XT 应用程序中的所有表都使用 `lock_version`。以下是当 John 和 Jane 同时尝试重置同一用户密码时发生的情况。首先，Jane 开始如下操作：

```ruby
aaron = User.find_by_email('aaron@example.com')
aaron.password = aaron.password_confirmation = 'setme'
```

在另一个地方，John 做着几乎相同的事情：

```ruby
u = User.find_by_email('aaron@example.com')
u.password = u.password_confirmation = 'newpass'
```

Jane 先保存她的更改：

```ruby
aaron.save
```

然后 John 尝试保存：

```ruby
u.save
```

由于 Jane 的更改先保存成功，John 的更新将失败并抛出 `ActiveRecord::StaleObjectError`。

如果你的命名约定与 ActiveRecord 不匹配，你可以覆盖它。要告诉 ActiveRecord `User` 类使用名为 `version` 的列，你可以这样说：

```ruby
class User < ActiveRecord::Base
  set_locking_column :version
end
```

你可以通过以下方式完全关闭乐观锁：

```ruby
ActiveRecord::Base.lock_optimistically = false
```

有时现有数据架构无法修改以包含版本列。如果你设置 `optimistic-lock="all"`，Hibernate 可以基于整条记录进行版本检查。ActiveRecord 不支持此功能。

### 防止 N+1 问题

N+1 问题很容易演示。假设你想打印每个人的名字，然后是每个作者的妙语。首先，获取所有人：

```ruby
$ script/console
>> people = Person.find(:all)
```

现在，遍历这些人，打印他们的名字和妙语：

```ruby
>> people.each do |p|
?>   puts p.full_name
?>   p.quips do |q|
?>     puts q.text
>>   end
>> end
```

这段代码运行良好且易于理解。问题出在数据库端。尝试上述代码后，请参考 `log/development.log` 中的最新条目。你会看到类似这样的内容：

```
Person Load (0.004605)    SELECT * FROM people
Person Columns (0.003437) SHOW FIELDS FROM people
Quip Load (0.005988)      SELECT * FROM quips WHERE (quips.author_id = 1)
Quip Load (0.009707)      SELECT * FROM quips WHERE (quips.author_id = 2)
```

我们调用 `Person.find` 触发了 `Person Load`……然后，对于数据库中的每个人，你会看到一个 `Quip Load`……如果你数据库中有 N 个人，那么这段简单的代码需要 N+1 次数据库访问：一次获取所有人，然后 N 次更多访问（每个人对应的妙语各一次）。

数据库往返访问代价高昂。我们事先知道我们想要每个人的妙语。因此，我们可以通过一次数据库访问获取所有人及其关联的妙语来提高性能。性能提升可能是巨大的。随着数据量增加或表间关系变得更复杂，N+1 问题会迅速恶化。

SQL（结构化查询语言）擅长指定你想要的确切行集。但我们使用 ORM（对象关系映射）框架（如 Hibernate 和 ActiveRecord）来避免（大量）处理 SQL。由于 N+1 问题如此重要，ORM 框架通常提供方法来



#### 4.9 使用连接池节约资源

Hibernate 和其他 Java ORM 框架都以某种方式管理连接池。Hibernate 自带一个默认的连接池机制，并可以轻松配置为使用第三方连接池管理器。Hibernate 需要这种灵活性，因为它可以应用于各种类型的应用程序。另一方面，ActiveRecord 是为单一应用类型设计的：Web 应用。任何像样的 Web 服务器都已提供内置的连接池，通常以线程池的形式存在；ActiveRecord 通过将连接管理任务卸载给 Web 服务器的线程池来简化连接池问题。

这意味着，尽管 Hibernate 将连接分配到一个（假设是线程安全的）外部连接池中，ActiveRecord 却是将打开的连接分配到线程本地存储中。所有对服务器的请求都被分派给这些工作线程之一，而绑定到这些线程的 ActiveRecord 类将共享在那里找到的打开的连接。只要 ActiveRecord 在生产级的 Web 服务器中使用，这种模式就能正常工作。

然而，如果你尝试在另一个环境中使用 ActiveRecord，例如一个手工搭建的分布式应用程序或在 RubyQT 前端之后，那么每个线程一个连接的策略很可能会失败。根据线程的创建、池化或回收方式，数据库连接可能无法被及时回收，甚至完全不被回收。如果线程被丢弃，而连接保持打开但不可访问的状态，那么最终数据库将耗尽可用的连接资源，从而导致应用程序关闭。

这些情况很少见；ActiveRecord 是为 Rails 构建的，而 Rails 是为 Web 构建的。然而，为了安抚其他领域的用户，一个提供更健壮的连接池策略的补丁正在开发中。

对许多人来说，ActiveRecord 是 Rails 的最高成就。它没有提供大而全的 ORM 服务，但它以干净、简洁、优美的 API 实现了“Active Record”设计模式。既然你已经可以访问数据，现在是时候将注意力转移到如何通过 Web 界面操作这些数据上了。

#### 4.10 资源

**Ruby on Rails 的复合主键。. . .** . . . http://compositekeys.rubyforge.org/
`composite_primary_keys` 插件让你可以在 Rails 应用中处理复合主键。

**跨越边界：探索 ActiveRecord。. . .** . . . http://www-128.ibm.com/developerworks/java/library/j-cb03076/index.html
Bruce Tate 很好地介绍了 ActiveRecord，并将其与 Java 中的各种选项进行了比较。

**iBatis 。 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .** http://ibatis.apache.org/
iBatis 是一个数据映射框架。如果你需要在 SQL 层面进行更多控制，数据映射可能比“Active Record”设计模式更好。iBatis 已被移植到 Ruby，因此如果你需要编写一个访问遗留数据模式的 Rails 应用程序，它是一个可选方案。

## 第 5 章：使用 ActionController 协调活动

控制器在 MVC 范式中协调视图和模型的活动。控制器负责以下工作：

-   收集用户输入
-   创建模型对象以处理用户的请求
-   选择适当的视图代码进行渲染

在此过程中，控制器还负责与用户请求（而非特定模型对象）相关的逻辑。此类逻辑包括：

-   身份验证和授权
-   涉及多个模型对象的业务规则
-   审计
-   错误处理

除了这些职责外，大多数 Web 应用框架还赋予控制器特定于 Web 的职责。Web 控制器为 Web 的惯用模式提供对象模型包装：URL、HTTP 请求、头信息、Cookie 等。在控制器层面，Web 应用是显式的 Web 编程。（相比之下，模型层的代码更有可能在 Web 应用之外被重用。）在 Rails 中，ActionController 库实现了控制器层。在本章中，我们将通过将 ActionController 与一个 Struts 应用进行比较来介绍它。我们将从基本的 CRUD 开始，然后深入探讨更高级的问题，如会话管理、过滤器和缓存。

### 5.1 路由基础：从 URL 到 控制器+方法

要访问一个 Web 应用，你需要一个 URL。在我们的 Struts 示例应用中，人员列表视图位于 `/appfuse_people/editPerson.html?method=Search`。这个 URL 是如何路由到 Java Web 应用中运行的代码的？通常，名称的第一部分（`appfuse_people`）标识服务器上的一个 `.war` 文件或目录，该文件或目录对应一个特定的 Web 应用。Java 应用通常包含一个 Ant 任务，用于将应用程序代码和资源复制到服务器上的适当目录。

```xml
Download code/appfuse_people/build.xml
<target name="deploy-web" depends="compile-jsp" if="tomcat.home"
    description="deploy only web classes to servlet container's deploy directory">
    <echo message="Deploying web application to ${tomcat.home}/webapps"/>
    <copy todir="${tomcat.home}/webapps/${webapp.name}">
        <fileset dir="${webapp.target}"
            excludes="**/web-test.xml,**/web.xml,**/*-resources.xml"/>
    </copy>
</target>
```

对于 Struts 应用，名称的下一部分（`editPerson.html`）通过 `web.xml` 中的 `servlet` 和 `servlet-mapping` 元素与 Struts 的 `ActionServlet` 进行模式匹配。许多 Struts 应用使用独特的 `.do` 后缀；在我们的示例中，我们遵循 AppFuse 的做法，简单地使用 `.html`：

```xml
Download code/appfuse_people/web/WEB-INF/web.xml
<servlet>
    <servlet-name>action</servlet-name>
    <servlet-class>org.apache.struts.action.ActionServlet</servlet-class>
    <load-on-startup>2</load-on-startup>
</servlet>
<servlet-mapping>
    <servlet-name>action</servlet-name>
    <url-pattern>*.html</url-pattern>
</servlet-mapping>
```

这两个步骤在 Rails 开发中并不存在。Rails 不在一个进程中运行多个 Web 应用——如果你想运行多个 Web 应用，你需要在独立的进程中运行它们。由于*所有* Rails 代码都路由到 `ActionController` 层，你不需要单独配置步骤来指定“我想使用 `ActionController`”。Rails 应用在开发期间也不会将文件复制到 Web 服务器。在开发期间，Rails 代码在同一个目录树中编写和执行。这是 Rails 应用开发如此具有交互性的部分原因：更改立即生效，无需部署步骤。

大多数 Java 开发者都会想办法简化这两个步骤。像 AppFuse 这样的框架会为你创建适当的 `build.xml` 和 `web.xml` 设置。受 Rails 启发，许多 Java 开发者现在也从同一个目录运行他们的开发代码，避免了部分编译/部署周期的开销。

路由中更重要的部分发生在 Struts ActionServlet 和 Rails ActionController 内部。Struts 使用 `struts-config.xml` 中的设置将 `editPerson.html?method=Search` 转换为方法调用：

```xml
<action
  path="/editPerson"
  type="com.relevancellc.people.webapp.action.PersonAction" ...
```

`path` 属性将 `editPerson` 匹配到 `type` 属性指定的类：`PersonAction`。最后，查询字符串 `?method=Search` 引导我们调用 `PersonAction` 上的 `search` 方法。

Rails 中人员列表视图的 URL 是 `/people/list`。与 Struts 一样，Rails 使用路由将此 URL 转换为对象上的方法。在 Rails 中，路由不是用 XML 描述的，而是用 Ruby 代码描述的。这是一个简单的路由文件：

```ruby
ActionController::Routing::Routes.draw do |map|
  map.connect ':controller/:action/:id'
end
```

路由中的 `:controller` 部分将 URL 的第一部分映射到一个控制器类。使用大写和类命名的标准约定，因此 `people` 变成了 `PeopleController`。这个机制是通用的，因此这个路由条目也意味着一个以 `foo` 开头的 URL 将尝试查找（在此例中不存在的）`FooController`。路由中的 `:action` 部分将第二个位置部分映射到一个方法。因此，`list` 调用 `list` 方法。同样，这个机制是通用的，因此 `/people/foo` 将尝试在 `PeopleController` 上查找一个不存在的 `foo` 方法。最后，`:id` 映射到一个 `id` 参数，这是可选的。在诸如 `create` 和 `update` 这样需要操作对象的方法中，`id` 按惯例是一个主键。



许多 Rails 的反对者都批评其默认路由，因为他们不喜欢这种隐含的命名规则。这完全误解了重点。Rails 的默认路由让*琐碎的事情变得简单*。使用一组采用此默认路由的控制器，很容易就能启动一个 Rails 服务器。其设计哲学是“按需付费”。默认路由为你提供了简单、通用且免费的东西。如果你想要更多控制，你也可以实现，但你必须编写一些路由配置，就像你在 Struts 中所做的那样。你将在第 151 页的 5.6 节“深入路由”中看到更高级的路由。

#### 5.2 列表与显示操作：CRUD 中的 R

既然我们可以从 URL 路由到代码，让我们来看看代码。在我们的 Struts 应用程序中，/appfuse_people/editPerson.html?method=Search 会将我们带到 PersonAction 的 search 方法：

```java
public ActionForward search(ActionMapping mapping, ActionForm form,
    HttpServletRequest request, HttpServletResponse response)
    throws Exception {
    PersonManager mgr = (PersonManager) getBean("personManager");
    List people = mgr.getPeople(null);
    request.setAttribute(Constants.PERSON_LIST, people);
    return mapping.findForward("list");
}
```

该方法的签名包含了用于访问 Web 对象模型（request 和 response）以及 Struts 对象模型（mapping 和 form）的特定参数。然后，通过以下步骤使用该对象模型加载人员并转发到视图：

1. 在第 5 行，我们查找将实际执行工作的 manager 对象。
2. 在第 6 行，我们获取将在视图中渲染的 people 对象。
3. 在第 7 行，我们将 people 添加到 request 中，这使得视图可以访问这些人员数据。
4. 最后，在第 8 行，我们选择用于渲染列表的视图。

其背后是大量的分层。manager 进而委托给 DAO，DAO 实际进行数据访问。manager 和 DAO 层各需要两个 Java 源文件：一个层的接口和至少一个实现。此外，层与层之间的连接使用 Spring 依赖注入进行配置。在链的末端，是实际执行工作的代码：

```java
// Download code/appluse_people/src/dao/com/relevancilic/people/dao/hibernate/PersonDaoHibernate.java

public List getPeople(Person person) {
  return getHibernateTemplate().find("from Person");
}
```

如果你理解这一切在 Struts 中是如何工作的，那么过渡到 Rails 就很直接了。一个典型的 Rails 控制器执行相同的步骤。这起初并不明显，因为在每一步，Rails 的方式都做出了不同的风格选择。以下是代码：

```ruby
##### Download code/people/app/controllers/people_controller.rb

def list
  @search = params[:search]
  if @search.blank?
    @person_pages, @people = paginate :people, :per_page => 10
  else
    query = ['first_name = :search or last_name = :search',
             {:search=>@search}]
    @person_pages, @people = paginate :people,
                                     :per_page => 10, :conditions=>query
  end
end
```

Rails 的 list 没有参数！当然，同样类型的信息是可用的。区别在于 request 和 response 对象是控制器上的成员变量（带有访问器方法）。Java 的哲学是“显式优于隐式。阅读 Struts action 很容易就能看到你应该与哪些对象一起工作。”Rails 的哲学是“隐式优于显式，至少对于常见事物而言。这是一个 Web 应用，所以请求和响应非常常见！学习一次，就永远不必再输入或阅读它们了。”

Rails 的 list 没有委托给中间层。没有 manager 或 DAO 层，只是调用了 paginate，而 paginate 又直接访问 ActiveRecord。这无疑是一个重要的区别，我们想要仔细阐述为什么我们认为 Java 和 Rails 的策略都是合理的。想象一下 Rails 开发者 Rita 和 Java 开发者 Jim 之间的以下对话：

**Rita:** *你为什么要费心搞所有这些层？*

**Jim:** *这些层使得测试代码以及在不同上下文中重用代码更容易。例如，manager 层没有 Web 依赖性，因此该代码可以在 Swing 应用程序中或通过 RMI 连接重用。*

**Rita:** 尽管如此，编写所有那些额外代码一定很花时间。

**Jim:** 没那么糟。我们在 Java 世界中有更精细的 IDE 支持。此外，AppFuse 或 Maven 之类的工具可以用来完成大量样板工作。你不担心你的 Rails 应用是一条死胡同，你的代码缺乏灵活性且不可测试吗？

**Rita:** 完全不。我正在构建我当前需要的层。如果我以后需要更多层，添加它们要容易得多。动态类型使得插入新代码或在新的上下文中执行现有代码容易得多。

**Jim:** 但使用动态类型，你如何确保你的代码工作正常？我习惯让编译器确保变量是正确的类型。

**Rita:** 我们通过单元测试、功能测试、集成测试、黑盒测试、代码审查和代码覆盖率来验证我们的代码。你做同样的事情吗？

**Jim:** 当然！

简而言之，Java 的方法（大量分层、依赖注入、良好的工具支持）是对 Java 以类为中心、静态类型对象模型的合理回应。Ruby 的方法（按需分层、较少的工具支持）是对 Ruby 以对象为中心、动态类型对象模型的合理回应。

Rails 的 `list` 方法创建了 `person_pages` 和 `people` 变量，但它没有做任何事情使这些变量在视图中可用。同样，区别在于 Rails 的工作方式是*隐式*的。当你在控制器方法中创建实例变量时，它们会通过反射自动复制到视图中。这种方法利用了 Ruby 类是开放的这一事实，并且这种方法可以在任何时候获取任意变量。

最后，Rails 代码似乎没有选择视图来渲染。同样，这是因为 Rails 提供了隐式默认行为。当你退出控制器方法时，默认行为是渲染一个名为 `app/views/{controllername}/{methodname}.rhtml` 的视图模板文件。正如你接下来将看到的，Rails 提供了一个 `render` 方法，你可以用它来覆盖此行为。

现在你已经看到了 list 操作，接下来将查看显示单个人员编辑表单的代码。我们的 Struts 实现使用一个名为 edit 的单一操作来处理“新建”和“更新”两种情况：

```java
// Download code/appfuse_people/src/web/com/relevancellc/people/webapp/action/PersonAction.java

public ActionForward edit(ActionMapping mapping, ActionForm form,
                        HttpServletRequest request,
                        HttpServletResponse response)
                throws Exception {
    PersonForm personForm = (PersonForm) form;
    if (personForm.getId() != null) {
        PersonManager mgr = (PersonManager) getBean("personManager");
        Person person = mgr.getPerson(personForm.getId());
        personForm = (PersonForm) convert(person);
        updateFormBean(mapping, request, personForm);
    }
    return mapping.findForward("edit");
}
```

这段代码经历了与你之前看到的相同的一系列步骤：调用另一层来获取对象，将对象放入请求作用域，并选择映射到视图。新颖之处在于与 form bean 的交互。表单是 PersonForm 的一个实例。form bean 表示与人员关联的 Web 表单数据。由于表单在功能上是 Person 模型的一个子集，因此 form bean 类可以自动生成。你可以在 Person 类的顶部使用 XDoclet 标签来完成此操作：

```java
@struts.form include-all="true" extends="BaseForm"
```

为了显示编辑表单，edit 操作需要将数据从 model Person 复制到其表单表示中。convert 方法执行此操作。你可以为应用程序中的每对 model/form 编写单独的 convert 方法。一种简单得多的方法是使用 JavaBean 内省来编写通用的 convert 方法。我们的方法使用了 AppFuse 中包含的一个通用 convert 方法。

Rails 的等效实现使用两个操作：new 和 edit：

```ruby
##### Download code/people/app/controllers/people_controller.rb

def edit
  @person = Person.find(params[:id])
end

def new
  @person = Person.new
end
```



Rails 版本实现了相同的功能，但采用了不同的方式。在 Rails 应用中，模型对象与表单 Bean 之间没有区别；ActiveRecord 对象同时承担这两种职责。因此，不需要表单参数或转换步骤。Rails 版本有两个方法，是因为 Rails 应用通常使用两个不同的模板来渲染 "new" 和 "edit" 页面。（这并不像听起来那样冗余；这两个模板都委托给一个实际绘制表单的局部模板。）

#### 5.3 创建、更新和删除操作

创建、更新和删除操作通常包含更有趣的代码，因为它们会改变状态。因此，它们必须处理验证、状态消息和重定向。下面是一个保存或更新人员信息的 Struts Action 方法：

```java
public ActionForward save(ActionMapping mapping, ActionForm form,
                                HttpServletRequest request,
                                HttpServletResponse response)
    throws Exception {
    ActionMessages messages = new ActionMessages();
    PersonForm personForm = (PersonForm) form;
    boolean isNew = ("".equals(personForm.getId()));
    PersonManager mgr = (PersonManager) getBean("personManager");
    Person person = (Person) convert(personForm);
    mgr.savePerson(person);
    if (isNew) {
        messages.add(ActionMessages.GLOBAL_MESSAGE,
            new ActionMessage("person.added"));
        saveMessages(request.getSession(), messages);
        return mapping.findForward("mainMenu");
    } else {
        messages.add(ActionMessages.GLOBAL_MESSAGE,
            new ActionMessage("person.updated"));
        saveMessages(request, messages);
        return mapping.findForward("viewPeople");
    }
}
```

让我们首先考虑用户编辑成功的情况。这段代码的大部分与前面的示例相似；新增的部分是添加了一个状态消息。在第 5 行，我们创建了一个 ActionMessages 实例来保存状态消息，在第 12-14 行和第 17-19 行，我们将 ActionMessages 保存到 request 中，以便在视图中渲染。

以下是 Rails 版本的更新操作：

```ruby
##### Download code/people/app/controllers/people_controller.rb
def update
  @person = Person.find(params[:id])
  if @person.update_attributes(params[:person])
    flash[:notice] = 'Person was successfully updated.'
    redirect_to :action => 'show', :id => @person
  else
    render :action => 'edit'
  end
end
```

实际的更新发生在第 3 行。`update_attributes` 是一个 ActiveRecord 方法，用于一次性设置多个属性。与其相关的 `create` 和 `save` 方法类似，`update_attributes` 会自动执行验证。由于 `params[:person]` 哈希包含来自输入表单的所有名称/值对，因此一次调用 `update_attributes` 就能完成更新 `@person` 实例所需的所有操作。

与 Struts 更新类似，Rails 版本的更新也设置了一个状态消息。在第 4 行，消息 "Person was successfully updated." 被添加到一个名为 flash 的特殊对象中。Flash 旨在处理更新操作通常紧跟着重定向这一事实。

因此，将状态保存到成员变量中是无效的——重定向之后，状态变量将会丢失。将其保存到会话中可以奏效，但随后你必须记得从会话中移除状态消息。而这正是 flash 所做的：将一个对象保存到会话中，然后在下一次重定向后自动移除该状态消息。

Flash 是一个巧妙的技巧。不幸的是，通常放入 flash 的数据本身并不巧妙。开箱即用的 Rails 不支持国际化，状态消息直接以字符串（通常是英语）形式存储。

相比之下，Struts 应用存储的是像 "person.added" 这样的键。视图可以稍后使用这些键来查找适当本地化的字符串。缺乏国际化支持是 Rails 的一个主要缺失部分。如果你的应用需要国际化，你将不得不自己实现或使用第三方库。

在成功的更新操作之后，控制器应该重定向到一个执行读取操作的 URL。这使得用户不太可能收藏一个执行更新的 URL，从而避免后续出现奇怪的结果。一些可能的选择包括刚刚编辑过的对象的展示视图、类似对象的列表视图或顶级视图。Struts 版本通过调用 `findForward` 来进行重定向：

```java
return mapping.findForward("mainMenu");
```

要验证这个转发是否执行了重定向，你可以查阅 `struts.xml` 配置文件。一切看起来都很好：

```xml
<global-forwards>
    <forward name="mainMenu" path="/mainMenu.html" redirect="true"/>
    <!-- etc. -->
</global-forwards>
```

Struts 对渲染和重定向都使用 `findForward`，而 Rails 则有两个独立的方法。在保存之后，控制器发出一个显式重定向：

```ruby
redirect_to :action => 'show', :id => @person
```

注意，重定向是根据操作和参数来命名的。Rails 反向运行其路由表，将操作和参数转换回 URL。使用默认路由时，该 URL 将是 `/people/show/(some_int)`。

既然你已经看到了成功的更新，接下来我们将展示更新失败的情况。Struts 和 Rails 都提供了验证用户输入的机制。

在 Struts 中，Validator 对象根据 XML 文件中的声明性设置自动验证表单 Bean。验证与表单相关联。要指定名字是必填项，你可以使用如下的 XML：

```xml
<form name="personForm">
    <field property="firstName" depends="required">
        <arg0 key="personForm.firstName"/>
    </field>
    <!-- other fields -->
</form>
```

这种独立验证语言的初衷是关注点分离。有时将相关的关注点保持在一起会更方便。我们不是手动编写 `validation.xml` 文件，而是使用 XDoclet 注解在 `Person` 模型类中生成验证，方式如下：

```java
// Download code/appfuse_people/src/dao/com/relevancellc/people/model/Person.java
/**
 * @hibernate.property column="first_name" length="50"
 * @struts.validator type="required"
 */
public String getFirstName() {
    return firstName;
}
```

在 Ant 构建步骤期间，`struts.validator` 注解会在 `validation.xml` 文件中生成相应的行。（在 Java 5 及更高版本中，注解提供了一种更简单、更集成的注解机制。）在 Rails 中，没有独立的表单 Bean，验证直接在 `Person` 模型类上声明。你已经在 **第 4.5 节“验证数据值”**（第 **113** 页）中看到了这一点：

```ruby
##### Download code/people/app/models/person.rb
class Person < ActiveRecord::Base
  validates_presence_of :first_name, :last_name
end
```

Struts 版本和 Rails 版本处理验证错误的方式相同：重新渲染页面，并用错误消息标记需要修正的表单字段。在 Struts 中，这种重定向由 Validator 处理。像 `PersonForm` 这样的表单 Bean 扩展了 Struts 类 `org.apache.struts.validator.ValidatorForm`。`ValidatorForm` 类提供了一个 `validate` 方法。Struts 框架会自动调用 `validate`，如果任何项目验证失败，则会重新渲染表单页面。Rails 的方法则更为明确。当你在 ActiveRecord 模型上调用 `save` 或 `update_attributes` 时，布尔值 `false` 可能表示验证失败。如果发生这种情况，你可以使用 `render` 再次渲染编辑操作：

```ruby
##### Download code/people/snippets/update_fails.rb
if @person.update_attributes(params[:person])
    # ...success case elided...
else
    render :action => 'edit'
end
```

验证错误存储在 `@person` 对象的 `errors` 属性中，因此你不需要做其他任何事情就能将错误传递给表单视图。**第 6.5 节“构建 HTML 表单”**（第 **174** 页）描述了如何在视图中渲染验证。



#### 5.4 使用会话跟踪用户状态

Rails 中的标准创建和更新操作并未展示任何额外的平台特性，因此我们不再赘述。

Web 大部分是无状态的。换句话说，HTTP 请求包含了定位/生成响应所需的所有信息。无状态简化了客户端与服务器之间的交互模型，并有助于 Web 应用的扩展。可以轻松地添加“哑”缓存、代理和负载均衡器。这些中间件无需了解对话的先前状态，因为根本不存在先前状态。

程序员可以通过添加服务器端会话来使 Web 具备状态。对话不再完全“暴露”在请求和响应流量中，客户端会在服务器上逐步建立状态。服务器将此状态与一个唯一标识符关联，并将其传递给客户端（通常通过 HTTP Cookie）。这种 Web 的有状态视图要复杂得多。像缓存这样的中间件无法为有状态的 URL 返回缓存值，因为一个 URL 不再唯一标识一个资源。要生成正确的响应，你现在需要 URL、客户端的 Cookie 以及服务器上相关的（特定于应用程序的）状态。

这听起来像是一个支持会话的无懈可击的论点，如果可扩展性是唯一目标的话，确实如此。但问题在于，会话可能非常有用。会话常用于各种目的：

- 会话维护用户身份信息，用于认证和授权。
- 会话存储进行中的状态，即用户已做出中间决定但尚未最终承诺的状态。无处不在的“购物车”就是一个很好的例子。
- 会话有时用于存储用户界面偏好设置，包括语言环境。

你已经看到了会话的一个用途。在第 5.3 节 *创建、更新和删除操作*（第 140 页）中描述的更新场景中，Struts 和 Rails 应用程序都使用了会话，以使状态信息保持足够长的时间，从而在客户端重定向过程中得以保留。在本节中，我们将更详细地了解会话 API。但请记住可扩展性问题，并在可行的情况下避免使用会话数据。

在 Java 中，会话是 `request` 对象的一个属性：

```
Download code/appfuse_people/src/web/com/relevancelic/people/webapp/filter/LocaleFilter.java
HttpSession session = request.getSession(false);
```

会话对象提供了一个简单的 API 来管理名/值对。以下代码正在将一个 `Locale` 实例存储在用户的会话中：

```
Download code/appfuse_people/src/web/com/relevancelic/people/webapp/filter/LocaleFilter.java
session.setAttribute(Constants.PREFERRED_LOCALE_KEY, preferredLocale);
```

在 Rails 中，会话是 `controller` 实例的一个属性。与其 Java 对应物类似，Rails 会话提供了一个简单的 API 来管理名/值对。以下代码来自 `acts_as_authenticated` 插件：

```
Download code/rails_xt/lib/authenticated_system.rb
def store_location
  session[:return_to] = request.request_uri
end
```

当我们重定向用户到 `login` 页面时，会调用 `store_location` 方法。当前 URL 存储在会话的 `:return_to` 键下。然后，在成功登录后，我们可以将用户重定向回她之前要访问的地方，并清除会话值：

```
Download code/rails_xt/lib/authenticated_system.rb
def redirect_back_or_default(default)
  session[:return_to] ? redirect_to_url(session[:return_to]) \
                     : redirect_to(default)
  session[:return_to] = nil
end
```

Java 和 Rails 的会话 API 有一个共同的恼人之处：两者都管理名/值集合，却没有使用已适合此目的的编程语言习惯用法。在 Java Servlet 中，会话没有实现 `HashMap`，而在 Rails 中，会话没有实现 `Hash` 的所有方法。但除了这个小问题，这两个 API 都易于学习和使用。会话的有趣之处不在于 API，而在于其底层的并发性和可扩展性问题，接下来我们将讨论这些。

在 Java 中，一个 Servlet 进程中可以同时有多个用户操作处于活动状态。因此，必须使用线程同步原语来保护对会话对象的访问。这比大多数人想象的要棘手，即使使用了同步也可能不够。*Java Concurrency in Practice* [Goe06] 的主要作者 Brian Goetz 指出，无论添加何种并发原语，以下简单的代码示例都是有问题的：

```
Foo foo = session.getAttribute("foo");
foo.setBar(newBar);
```

问题在于会话机制不知道会话已更改，因为它不知道 foo 已更改。为避免此问题，你需要重置已在会话中的属性：

```
Foo foo = session.getAttribute("foo");
foo.setBar(newBar);
//make sure that session knows something changed!
session.setAttribute("foo", foo);
```

Rails 不存在这个问题，因为 *无论会话是否更改，Rails 总是会重新保存会话*。这消除了一个微妙的错误来源，但也使得会话更加昂贵。每次使用 Rails 会话都意味着对会话存储的一次读取和一次写入。当你进行性能调优时，你会希望在不需要会话的地方禁用会话。你可以在控制器中使用以下方式关闭会话：

```
session :off
```

或者，你可以按操作粒度这样做：

```
session :off, :only => %w[index list rss]
```

会话的性能和可扩展性在很大程度上取决于会话的存储方式。在 Rails 中，就像在 Java Web 框架中一样，你可以使用多种不同的会话存储选项。以下是一些入门规则：

- 默认的会话存储使用文件系统上的文件。这适用于开发环境，但对于大多数部署场景来说并不理想。
- 你可以使用 ActiveRecord 将会话存储在数据库中。要为项目启用此功能，请创建并运行一个迁移来添加 sessions 表：

```
rake db:sessions:create
rake db:migrate
```

然后，在你的 environment.rb 中取消注释以下行：

```
Download code/rails_xl/config/environment.rb
```

```
config.action_controller.session_store = :active_record_store
```

使用 ActiveRecord 会话存储，直到性能分析显示存在性能问题，然后参阅本章末尾的资源。

#### 5.5 使用过滤器和验证管理横切关注点

仅使用前面各节描述的基本 CRUD 操作来构建复杂的 Web 应用程序是可能的。虽然可能，但这样做是浪费的。

通常，程序逻辑需要应用于多个操作甚至多个控制器。这些元素被称为横切关注点。对横切关注点的描述常引用安全性、日志记录和事务。除此之外，验证和重定向规则有时也足够通用，适合采用横切方式。

##### 横切关注点

让我们从日志记录开始。如果你想记录某个特定操作被调用，你可以简单地在该方法内部添加一个调用。在 Struts 应用程序中，你可以这样做：

```
Download code/applfuse_people/src/web/com/relevancellc/people/webapp/action/PersonAction.java

public ActionForward delete(ActionMapping mapping, ActionForm form,
    HttpServletRequest request,
    HttpServletResponse response)
    throws Exception {
    if (log.isDebugEnabled()) {
        log.debug("Entering delete method");
    }
```

在 Rails 中你也可以做同样的事情：

```
Download code/people/app/controllers/people_controller.rb

def destroy
  logger.debug('Entering delete method')
```

如果你想记录所有操作方法，这种方法会很繁琐。相反，你可以选择使用 Servlet 过滤器来添加日志记录。要定义一个 Servlet 过滤器，你需要创建一个 `javax.servlet.Filter` 实例，其 `doFilter` 方法有机会在请求被路由到 Servlet 之前和之后进行处理。

这是一个在转发请求前记录请求 URI 的过滤器：

```java
Download code/appfuse_people/src/web/com/relevancellc/people/webapp/filter/LoggingFilter.java

public void
doFilter(ServletRequest req, ServletResponse resp, FilterChain filterChain)
    throws IOException, ServletException {
    if (log.isDebugEnabled()) {
        HttpServletRequest r = (HttpServletRequest)req;
        log.debug("Entering " + r.getRequestURI());
    }
    filterChain.doFilter(req, resp);
}
```

要将此过滤器与一组 URL 关联起来，你还需要在 `web.xml` 中为过滤器指定一个名称：

```xml
Download code/appfuse_people/web/WEB-INF/web.xml

<filter>
    <filter-name>loggingFilter</filter-name>
    <filter-class>com.relevancellc.people.webapp.filter.LoggingFilter</filter-class>
</filter>
```

有了这个名称，你就可以将 `loggingFilter` 与一些特定的 URL 关联起来。要记录任何与“人员”相关的调用，你需要在 `web.xml` 中添加以下内容：

```xml
Download code/appfuse_people/web/WEB-INF/web.xml

<filter-mapping>
    <filter-name>loggingFilter</filter-name>
    <url-pattern>/appfuse_people/*</url-pattern>
</filter-mapping>
```

在 Rails 中，你可以在控制器本身内部创建过滤器方法。要为 `PeopleController` 的每个操作添加日志记录，请将以下代码行添加到 `PeopleController` 中：

```ruby
Download code/people/app/controllers/people_controller.rb

before_filter do |controller|
    logger.debug "About to handle #{controller.action_name}"
end
```

`before_filter` 代码块会在每个操作方法执行前被调用。让我们看看这与 Servlet 过滤器方式的不同之处。首先，Servlet 过滤器有明确的请求和响应参数。而 Rails 的 `before_filter` 有一个控制器代码块参数。请求和响应对象可以通过控制器上的方法来获取。

Servlet 过滤器的 `doFilter` 方法还有第三个参数 `filterChain`。`filterChain` 会将处理转发给链中的下一个过滤器（如果这是链中的最后一个过滤器，则转发给 Servlet）。在 Rails 中，将控制权传递给链中的下一个过滤器是隐式的，这取决于 `before_filter` 的返回值。如果一个 Rails 的 `before_filter` 返回 `true`，控制权会传递给下一个过滤器。如果 `before_filter` 返回 `false`，则处理完成。

Servlet 过滤器方式为每个过滤器提供了一个明确的名称，而之前的 `before_filter` 使用的是匿名代码块。作为替代，你可以传递一个符号（symbol）给 `before_filter`，指定一个方法作为前置过滤器来调用。这是一个使用命名方法 `log_action` 的 `before_filter` 示例：

```ruby
Download code/people/app/controllers/people_controller.rb

before_filter :log_action
def log_action
    logger.debug "About to handle #{self.action_name}"
end
```

Servlet 过滤器可以根据 `web.xml` 中的 `filter-mapping` 配置应用于 URL 的子集。在 Rails 中，你可以通过使用 `:only` 和 `:except` 选项将 `before_filter` 应用于操作的子集。这个 `before_filter` 只记录 `index` 和 `show` 操作：

```ruby
Download code/people/app/controllers/people_controller.rb

before_filter :log_action, :only => [:index, :show]
```

这个 `before_filter` 使用 `except` 来记录除 `index` 之外的所有操作：

```ruby
Download code/people/app/controllers/people_controller.rb

before_filter :log_action, :except => [:index]
```

除了 `before_filter`，Rails 控制器还可以使用 `around_filter` 和 `after_filter`。顾名思义，这些方法分别在控制器操作的“周围”和“之后”执行。

因为 Servlet 过滤器应用于 URL 层面，所以可以过滤多个 Servlet。如果你将 `filter-mapping` 的 `url-pattern` 从 `/appfuse_people/*` 改为 `/*`，那么 `loggingFilter` 将应用于所有 URL。在 Rails 中，你可以通过将代码移动到位于 `app/controllers/application.rb` 的 `ApplicationController` 类中来影响多个控制器。`ApplicationController` 是所有控制器的基类，因此在那里声明的方法对所有控制器都可用。同样地，应用于 `ApplicationController` 类的过滤器也适用于所有控制器。

值得一提的是，Servlet 过滤器和 Rails 过滤器并非在完全相同的时间点被应用。Servlet 过滤器在传入的 URL 被转换为控制器上的操作之前，就会根据该 URL 进行评估。（事实上，这个 URL 可能永远不会被转换为控制器上的操作，因为并非所有 Servlet 都使用 MVC。）在 Rails 中，过滤器是在 URL 根据路由表评估之后，在控制器/操作层面应用的。根据我们的经验，这种区别在实际应用中影响不大。Servlet 过滤器和 Rails 过滤器往往用于同类任务。例如，Spring ACEGI 中的安全约束由 Servlet 过滤器执行，而 Rails 的 `acts_as_authenticated` 插件则由 `before_filter` 来执行。详情请参见第 10 章，安全。

过滤器最常见的用途之一是将请求重定向到更合适的端点。Rails 通过 `verify` 方法对此用例提供了特定支持。`verify` 接受一个哈希参数，其中包含一组用于建立操作前提条件的选项：

- `:except` 包含此 `verify` 不适用的操作。
- `:flash` 包含 flash 中必须存在的键。
- `:method` 包含允许的 HTTP 方法（例如 `:get`）。
- `:only` 包含此 `verify` 适用的操作。
- `:params` 包含参数中必须存在的键。
- `:session` 包含会话中必须存在的键。
- `:xhr` 可设置为 `true` 以要求 Ajax 请求，或设置为 `false` 以禁止 Ajax 请求。

同一个参数哈希指定了当条件不满足时应采取的操作：

- `:render` 指定要渲染的模板。
- `:redirect_to` 指定要重定向到的 URL，使用与 `url_for` 相同的参数。
- `:add_flash` 向 flash 中添加名/值对。

Rails 的 scaffold 为 `verify` 提供了一个很好的示例。Rails scaffold 定义了一组通用操作：`show`、`edit`、`create`、`new`、`list`、`update` 和 `destroy`。其中一些操作会更改应用状态，因此应该要求使用 HTTP POST。以下是 `verify` 示例：

```ruby
Download code/people/app/controllers/people_controller.rb

verify :method => :post, :only => [ :destroy, :create, :update ],
       :redirect_to => { :action => :list }
```

如果用户尝试使用 POST 以外的任何 HTTP 方法访问 `create`、`update` 或 `delete`，他将被重定向到 GET 请求的 `list` 操作。

#### 5.6 路由详解

如第 5.1 节 *路由基础：从 URL 到控制器+方法* 所述，默认的 Rails 路由做了相当多的工作。从 `:controller/:action/:id` 模式，你可以处理无限数量的控制器、方法和 ID，而无需再添加任何路由。但是，你的应用结构直接暴露在每个 URL 中。在本节中，我们将展示几个示例，说明设计要求如何在 URL 和控制器代码之间引入更多的间接性。

首先，我们将介绍一个术语。就路由而言，URL 由分隔符分隔的*组件*组成。默认路由有三个组件，由斜杠分隔。路由将这些组件转换为一个控制器、一个操作，并可能传递一些参数给该操作。

让我们从 Rails XT 应用中的登录和注销 URL 开始。这些 URL 指向 `AccountController` 的 `login` 和 `logout` 方法。你将在第 10.1 节 *使用 acts_as_authenticated 插件进行身份验证* 中看到这些方法是如何工作的；目前，我们只关心 URL 本身。用户认为 `/account/login` 过于冗长，希望简单地使用 `/login` 来代替。注销也一样。我们在 `routes.rb` 中添加以下几行：

```ruby
map.connect 'login', :controller => 'account', :action => 'login'
map.connect 'logout', :controller => 'account', :action => 'logout'
```

`connect` 的第一个参数是一个*静态组件*：'login'。该组件与 URL 中出现的相同组件精确匹配。第二个参数是一个哈希，指定了要调用的控制器和操作。

为什么默认路由不指定控制器和操作？默认路由由冒号前缀的组件组成，例如 `:controller`。这些*动态组件*可以匹配任何组件，并根据匹配结果分配一个命名的值。因此，`:controller` 匹配 `foo` 并选择 `foo` 控制器。让我们添加一个路由来显示最近编辑的趣言（quips）。要查看最近修改的二十条，使用 `/quips/recent/20`。如果没有指定数字，默认应为十条。

```ruby
map.connect 'quips/recent/:count',
    :defaults => {:count => '10'},
    :requirements => {:count => /\d+/},
    :controller => 'quips', :action => 'recent'
```



##### Joe 提问...

### 如何测试路由？

Rails 内置了用于测试路由的断言。`assert_recognizes` 断言一个 URL 被正确识别为预期的结果，而 `assert_generates` 断言一组参数能生成指定的 URL。你可以使用 `assert_routing` 同时测试两个方向。以下是本节所涵盖路由的测试代码：

```ruby
require File.dirname(__FILE__) + '/../test_helper'

class RoutingTest < Test::Unit::TestCase
  def test_default_route
    assert_routing '/quips/show/1',
      :controller=>'quips', :action=>'show', :id=>'1'
  end

  def test_account_routes
    assert_routing 'login',
      :controller=>'account', :action=>'login'
    assert_routing 'logout',
      :controller=>'account', :action=>'logout'
  end

  def test_recent_routes
    assert_routing '/quips/recent/20',
      :controller=>'quips', :action=>'recent', :count=>'20'
    assert_routing '/quips/recent',
      :controller=>'quips', :action=>'recent', :count=>'10'
  end

  def test_conditional_routes
    assert_routing '/quips/edit/1',
      :controller=>'quips', :action=>'edit', :id=>'1'
  end
end
```

这些是功能测试。功能测试在第 7.2 节“功能测试”（第 210 页）中有详细讲解。任何使用 URL 访问功能的测试，包括集成测试（第 7.4 节“集成测试”，第 216 页）和 Selenium 测试（第 6.10 节“使用 Selenium 进行黑盒测试”，第 192 页），也都会隐式地测试路由。

此路由演示了两个新选项：`requirements` 和 `defaults`。`requirements` 选项限制了动态组件的可能值。`:count` 如果指定，必须是一个或多个数字。`defaults` 选项在 URL 中未包含该动态组件时为其填充默认值。如果省略 `:count`，`params[:count]` 将被设置为 '10'。我们孜孜不倦的用户还有最后一个请求。同一个 URL 应同时服务于编辑和更新操作：`/quips/edit`。以下是路由代码：

```ruby
##### Download code/rails_xt/config/routes.rb
map.edit 'quips/edit/:id',
         :conditions => {:method => 'get'},
         :controller=>'quips', :action=>'edit'
map.edit 'quips/edit/:id',
         :conditions => {:method => 'post'},
         :controller=>'quips', :action=>'update'
```

此路由演示了路由的另外两个特性：条件和命名路由。`:conditions` 子句允许你根据 URL 之外的条件进行路由。（此功能需要 Rails 1.2。）这里我们检查 HTTP 动词，并将 GET 请求路由到一个路径，POST 请求路由到另一个路径。

我们没有使用 `map.connect`，而是通过调用任意名称 `map.edit` 创建了一个*命名路由*。命名路由会生成具有特殊名称的方法，这有助于将路由组织成相关的组。例如，`map.edit` 会创建 `edit_url` 方法。你可以使用 `edit_url` 代替 `url_for`，以使代码更易于阅读。

在此我们展示了路由识别——Rails 如何将 URL 转换为控制器、动作和参数。相反的方向，路由生成，则处理 Rails 如何将控制器、动作和参数转换为 URL。路由生成在第 **6.2** 节*使用视图助手最小化视图代码*（第 **169** 页）中介绍。

#### 5.7 日志、调试和性能分析

Web 应用程序框架倾向于大量使用日志进行诊断和故障排除。一个好的日志文件可以帮助你在问题发生时重构发生了什么，甚至在问题显现之前检测到即将发生的问题。Web 应用程序较少使用 GUI 调试器；然而，一个优秀的 GUI 调试器在跟踪棘手问题时非常宝贵。最后，性能调优是应用程序开发的最后步骤之一。简单的性能分析技术对于消除性能问题大有帮助。

本节讨论的技术并非控制器层独有。事实上，所有这些技术都涉及整个应用程序。我们选择在这里介绍它们，是因为控制器层将所有部分连接在一起。一个设计良好的系统的各个部分通常相当简单。但当这些部分被控制器整合在一起时，棘手且意想不到的交互就会发生。日志、调试和性能分析将帮助你理解这些交互。

##### 日志

在 Java 中，事实上的日志标准是一个名为 log4j 的开源项目。要理解 log4j，你需要处理四个基本概念：日志级别、附加器、布局和日志记录器。*日志级别*指定了日志消息的紧急程度。消息范围从极其紧急到信息性。通常，消息数量与其紧急程度成反比：紧急消息很少，而信息性消息可能多如潮水。大多数 Java 开发人员使用一组预定义的日志级别：

- **FATAL**：致命消息是应用程序在以某种灾难性方式结束前的最后喘息。不应有太多 `FATAL` 日志条目。
- **ERROR**：错误消息表明出现了严重情况，可能需要人工干预（重启进程、修复错误、修复损坏的数据等）。
- **WARNING**：警告消息表示存在潜在问题，但没有立即错误。
- **INFO**：信息性消息报告健康应用程序中的正常事件。
- **DEBUG**：调试消息提供在调试系统时有用的额外信息。调试消息类似于信息性消息，但其数量可能多得多，并且通常在生产系统中禁用。
- **TRACE**：跟踪消息用于非常细粒度的故障排除，类似于 DEBUG 但更详细。我们很少使用 TRACE。

*附加器*是消息被追加到的目的地。在开发环境中，附加器通常是控制台窗口、本地文件或两者兼有。在生产环境中，附加器可能更强大，写入套接字或数据库。*布局*决定消息的格式，指定消息包含哪些字段以及字段如何分隔。日志条目通常包括时间戳和关于消息来源的一些信息，以及消息本身。

附加器和布局为一个或多个*日志记录器*配置。日志记录器提供用于在各个日志级别记录消息的命名方法，并将这些消息路由到一定数量的附加器和布局。日志记录器有名称，通常与 Java 包名相关联。名称是分层的，并具有一套合理的继承规则。这让你可以这样说：“我希望所有日志记录器记录严重性为 WARNING（或更高）的消息，并将它们发送到一个文件。我当前正在调试 com.foo 包，所以将 com.foo 日志记录器的级别设置为 DEBUG，将消息发送到控制台。”

Log4j 可以通过属性文件或 XML 配置。我们更喜欢属性文件，因为它更易于阅读。以下是 Struts People 应用程序的基本附加器和布局配置：

```properties
log4j.appender.stdout=org.apache.log4j.ConsoleAppender
log4j.appender.stdout.layout=org.apache.log4j.PatternLayout
```

这些行请求控制台输出，使用标准格式。整个文件有几十行，包含一些对这些基本设置的扩展和改进。最重要的是针对特定包的日志级别设置：

```properties
log4j.logger.com.relevancellc.people=DEBUG
log4j.logger.com.relevancellc.people.webapp.filter=ERROR
log4j.logger.com.relevancellc.people.webapp.listener.UserCounterListener=WARN
log4j.logger.com.relevancellc.people.util=WARN
```

`com.relevancellc.people` 包包含我们的代码。我们将级别设置为 DEBUG，因为我们希望在开发应用程序时看到相当多的信息。`com.relevancellc.people` 下的三个子包包含生成的代码，这些代码应该是无错误的。我们不希望被这些代码的详细日志消息淹没，因此将日志级别大幅降低到 WARN 或 ERROR。我们如何在 WARN 和 ERROR 之间做出选择？在这个例子中，我们并没有选择。当 AppFuse 创建应用程序的骨架时，这些设置就已经存在了。



### Joe 提问…

那 JDK 1.4 的日志记录呢？

除了 log4j 包之外，Java 程序员还可以使用一个官方的日志 API，该 API 在 JDK 1.4 中被添加到 Java SDK 中。这是一个罕见且令人尴尬的例子，社区选择了一个东西（log4j），而 Java 社区进程（JCP）却选择了另一个不同的东西。更糟糕的是，有一个名为 Commons Logging 的元框架，它允许你针对一个通用 API 编写代码，然后插入 log4j 或 JDK 1.4 日志记录。日志记录并没有复杂到需要这么多间接层！

Java 日志记录的故事是一个关于如何不编写软件的趣闻轶事，但它对于学习 Ruby 和 Rails 这项任务没有任何帮助，因此我们不再谈论它。

这些设置的效果是，我们永远看不到来自这些包的消息。没有消息就是好消息，因此我们接受这些设置并继续前进。

要记录一条消息，你需要一个 logger 对象。在 Java 中，你通常将 logger 实例化为类的静态成员：

```java
protected final Log log = LogFactory.getLog(getClass());
```

然后简单地调用 logger 上的方法。Logger 有用于不同日志级别方法名，因此要记录一条调试消息，请使用以下内容：

```java
if (log.isDebugEnabled()) {
    log.debug("Entering delete method");
}
```

调用 `log.isDebugEnabled` 是一个性能优化。如果禁用了 DEBUG 级别的日志记录，那么调用 `log.debug` 将不执行任何操作并返回。我们仍然需要支付方法调用的开销，这个开销很小，以及创建 `debug` 参数的开销，这可能不小。通过检查 `isDebugEnabled`，我们避免了不必要的 `debug` 调用。

Rails 对日志记录的支持比 log4j 更简单、更易用，但灵活性较差。在 Rails 中，你不需要配置 logger。ActiveRecord 和 ActionController 的实例提供了一个 `logger` 方法，其中包含一个预配置的 logger。`logger` 有用于不同日志级别的命名方法，就像在 Java 中一样。要记录一条 INFO 消息，请执行以下操作：

```ruby
def destroy
  logger.info "Entering destroy method"
end
```

这很容易，但你不会经常在 Rails 应用程序中看到这种日志记录。Rails 在其自身的日志语句中包含大量信息，这些信息通常足以让你不需要对 `logger` 进行任何额外调用。以下是创建新人的日志输出：

```
Processing PeopleController#create (for 127.0.0.1 at 2006-10-30 11:58:17) [POST]
  Session ID: 08ecf4526b2d1b38406396d58a538e02
  Parameters: {"commit"=>"Create", "action"=>"create", "controller"=>"people", "person"=>{"first_name"=>"Jean", "last_name"=>"Dough"}}
Person Columns (0.001395)  SHOW FIELDS FROM people
SQL (0.000290)  BEGIN
SQL (0.273139)  INSERT INTO people (`first_name`, `last_name`) VALUES('Jean', 'Dough')
SQL (0.186078)  COMMIT
Redirected to http://localhost:3000/people/list
Completed in 0.47041 (2 reqs/sec) | DB: 0.46090 (97%) | 302 Found [http://localhost/people/create]
```

Rails 日志为每个请求提供以下信息：

- URL、主机、时间和 HTTP 动词（第 1 行）
- 用户的会话 ID（第 2 行）
- 请求参数，包括控制器和操作（第 3 行）
- 执行的 SQL 语句及其计时信息（第 5 行）
- 渲染的模板或发出的重定向（第 10 行）
- HTTP 响应代码和处理请求的总时间（第 11 行）

默认情况下，Rails 日志发出 ANSI 控制序列，这些序列在支持的终端中为日志行着色。对于所有其他查看器，这些控制序列只是乱码，因此我们通常在 `environment.rb` 中关闭它们：

```ruby
ActiveRecord::Base.colorize_logging = false
```

Rails 日志级别名称与 log4j 默认值几乎相同：`DEBUG`、`INFO`、`WARN`、`ERROR` 和 `FATAL`。（没有 `TRACE`。）这些级别来自 Ruby 标准库中的 `Logger` 类，Rails 默认使用它。开发和测试环境将日志级别设置为 `DEBUG`，生产环境使用 `INFO`。你可以在特定于环境的 `.rb` 文件中覆盖这些设置。例如，此行将生产日志级别设置为 `WARN`：

```ruby
config.log_level = :warn
```

默认情况下，Rails 日志是“干净的”——它只显示消息，没有你可能习惯的任何其他上下文。但是，`Logger` 类提供了一个 `format_message`，你可以覆盖它以包含额外的信息。Rails 在 `Logger` 本身重新定义了 `format_message`。我们将通过子类化 `Logger` 并提供我们自己的 `format_message` 来克服这个问题：

```ruby
class BetterLogger < Logger
  Format = "[%s#%d] %5s -- %s: %s\n"
  def format_message(severity, timestamp, msg, progname)
    Format % [timestamp, $$, severity, progname, msg]
  end
end
```

这是基本的 sprintf 风格的格式化。唯一令人困惑的是变量 `$$`。这是 Ruby 中表示当前进程 ID 的方式。要使 `BetterLogger` 成为应用程序的默认 logger，我们必须在 `environment.rb` 中添加一行。在那里，我们将设置将在日志输出中出现的 `progname`：

> 非常感谢，Perl。

```ruby
config.logger = BetterLogger.new "#{RAILS_ROOT}/log/#{RAILS_ENV}.log"
config.logger.progname = 'rails_xt'
```

Rails 日志记录有几个很好的特性，它们利用了 Ruby 代码块。你可以传递一个代码块，而不是将字符串传递给日志方法。运行代码块的结果将是要记录的消息。而不是使用以下内容：

```ruby
##### 不好的 Ruby 风格！
if logger.info?
  logger.info expensive_message
end
```

你可以简单地这样说：

```ruby
logger.info {expensive_message}
```

代码块语义保证 `expensive_message` 仅在启用 INFO 级别时才会被求值。例如，此 logger 调用避免了对 `inspect` 的调用，除非启用了 DEBUG 日志记录：

```ruby
def edit
  @person = Person.find(params[:id])
  logger.debug {"Found person #{@person.inspect}"}
end
```

在几个地方，Rails 使用 `silence` 习惯用法来调整代码块持续时间内的日志级别。当调用 `silence` 时，日志级别被提升（通常提升到 ERROR），从而抑制日志消息。Rails 使用此方法在日志中隐藏无关的详细信息。例如，会话存储的 ActiveRecord 实现会静默日志记录，因此你的日志将显示领域对象的 ActiveRecord 消息，但不会显示会话对象的消息：

```ruby
def update
  if @session
    ActiveRecord::Base.silence { @session.save }
  end
end
```

Rails 默认日志记录远不及 log4j 的地方在于支持各种 appender（日志消息目标）。幸运的是，有一个受 log4j 启发的 log4r 项目¹。如果你需要比我们在此处展示的功能更强大的日志记录，你可以轻松切换到 log4r。由于 Ruby 的鸭子类型，你不需要像 Java 的 Commons Logging 那样的适配器层。

### 性能基准测试

Rails 包含三个工具来帮助对应用程序性能进行基准测试：`script/performance/benchmarker`、`script/performance/profiler` 和控制器方法 `benchmark`。为了对它们进行测试，考虑以下问题：能否使 Rails XT 应用程序每秒处理 5,000 次登录？

`benchmarker` 命令测量某些 Ruby 代码在你的应用程序环境中运行的耗时。我们不知道示例应用程序中存在任何主要的性能问题，但我们知道安全功能通常很慢。让我们尝试在 Rails XT 应用程序中对用户²进行身份验证：

```bash
$ script/performance/benchmarker 'User.authenticate("quentin","test")'
     user     system      total        real
#1     0.010000   0.000000   0.010000 (  0.000836)
```

数字（以秒为单位）相当小，因此让我们尝试连续运行基准测试五十次：

```bash
$ script/performance/benchmarker 50 'User.authenticate("quentin","test")'
     user     system      total        real
#1     0.020000   0.010000   0.030000 (  0.090123)
```

看来我们的系统将能够毫无问题地在一秒钟内对超过五十个用户进行身份验证。对于许多应用程序来说，这已经足够好了。

但我们提出的目标要高得多：我们希望在一秒内对 5,000 个用户进行身份验证。此外，基准测试只测量了 API 调用，而不是关键方法调用前后的 Web 堆栈的进展。我们应该增加更多的 Web 服务器，尝试优化 authenticate 方法，使用一些本机代码，还是放弃基于 Ruby 的方法？

要回答这些问题，我们需要知道 `User.authenticate` 在哪些地方花费了时间。这里用到分析器。分析器对代码进行检测，以告诉我们 authenticate 调用了哪些方法以及每个方法花费的相对时间：

```bash
$ script/performance/profiler 'User.authenticate("quentin","test")' 50
Loading Rails....
Using the standard Ruby profiler.
  % cumulative  self            self    total
time  seconds seconds  calls ms/call ms/call name
 5.78    0.10    0.10    51   1.96    29.41  ActiveRecord::Base#method_missing
 5.20    0.19    0.09  1229   0.07     0.10  Hash#[]
 5.20    0.28    0.09   354   0.25     0.25  Kernel.==
 4.62    0.36    0.08    50   1.60    12.00  ActiveRecord::Base#find_every
 4.62    0.44    0.08    21   3.81     4.29  Gem::GemPathSearcher#matching_file
 4.62    0.52    0.08    50   1.60     4.00  Enumerable.each_with_index
 4.62    0.60    0.08    50   1.60    14.00  ActiveSupport::Deprecation.silence
 4.62    0.68    0.08    77   1.04     2.21  Class#new
 4.05    0.75    0.07    50   1.40     5.40  ActiveRecord::Base#construct_condi...
 4.05    0.82    0.07   200   0.35     0.35  ActiveRecord::Base#current_scoped_...
 ... 大约 100 行更多重要性递减的行 ...
```

---
¹ [http://log4r.sourceforge.net/](http://log4r.sourceforge.net/)
² 我们在此处使用的安全 API 在第 10 章“安全”（第 282 页）中有详细讨论。quentin/test 组合来自我们的 fixture 数据。



### 请注意以下几点：

- 在分析器下，所有操作都比在基准测试工具下耗时更长。这并非问题；它仅表明了分析操作本身的开销。（根据经验，基准测试工具能提供有用的绝对数值，而分析器则提供有用的相对数值。）
- 没有某个“致命”的方法主导了总耗时。如果我们开始优化Ruby代码，甚至将某些方法切换为原生代码实现，我们预期的将是百分比级别的提升，而非数量级的改进。
- 我们看到`Class.new`和`Gem::GemPathSearcher#matching_file`，这让我们怀疑我们观察到的是启动成本，而它并不代表应用程序的长期运行行为。

鉴于最后一点，让我们再次运行分析器，但这次迭代500次而非仅仅50次：

```
$ script/performance/profiler 'User.authenticate("quentin","test")' 500
Loading Rails...
Using the standard Ruby profiler.
 %  cumulative   self               self     total
time   seconds   seconds    calls  ms/call  ms/call  name
 5.46      0.73      0.73   11129     0.07     0.08  Hash#[]
 4.57      1.34      0.61      501     1.22    24.35  ActiveRecord::Base#method_missing
 3.97      1.87      0.53      501     1.06     2.14  Benchmark.measure
 3.29      2.31      0.44     2501     0.18     0.32  ActiveRecord::Base#connection
 2.47      2.64      0.33      500     0.66     6.82  ActiveRecord::Base#construct_find...
 2.32      2.95      0.31     2000     0.15     0.19  ActiveRecord::Base#current_scoped_...
 2.02      3.22      0.27      500     0.54     1.84  User#authenticated?
 2.02      3.49      0.27      500     0.54     3.08  ActiveRecord::Base#add_conditions!
 1.95      3.75      0.26     1000     0.26     0.48  User#encrypt
 1.95      4.01      0.26      500     0.52     1.86  ActiveRecord::Base#construct_condi...
```

这样看起来更真实。所有主导方法都与我们试图评估的操作直接相关。进一步观察如下：

- 加密不是问题。即使`User#encrypt`能*瞬间*计算出SHA1哈希值，我们也只能看到整体速度提升约2%。
- 用自定义SQL实现替换ActiveRecord可能会带来收益。
- `calls`列表示每次调用`User.authenticate`都会触发五次获取连接的调用。值得检查代码路径，看看是否能减少这个数字。

我们应该稍作停顿。尽管分析器结果显示了一些可能的优化点，*但我们不会费心尝试其中任何一项*。这些优化很可能使代码更复杂、更易出错且更难维护。此外，分析器结果中没有任何信息让我们确信代码无法扩展到第二台Web服务器。在许多场景下，那第二台服务器的成本远低于让代码在单台服务器上达到高性能所需的开发工作。

这里的关键问题是认证是否具有可扩展性。我们能否仅通过增加硬件来提高吞吐量并降低响应时间？我们可以从`ActionController`的`benchmark`方法中得到部分答案。

`benchmark`接受三个参数和一个代码块。代码块被执行，计时信息会根据三个参数的控制写入日志：日志中要包含的消息、日志级别以及一个静默参数（它会禁用被基准测试代码块内的任何日志记录）。你可以自己调用`benchmark`：

```
Download code/rails_xi/app/controllers/examples_controller.rb

def benchmark_demo
  self.class.benchmark "log message here" do
    # 添加一些你想测试的耗时操作
    :render :text=> '<h1>Hello world</h1>'
  end
end
```

实际上，这很少是必要的。Rails已经对各种有趣的活动进行了基准测试。最重要的是，Rails既对处理请求的总时间进行基准测试，也对数据库耗时进行基准测试。

如果我们相信应用程序可以完美线性扩展（一个不太可能的理想情况），那么我们有这个公式：

```
M = 5000 / R
```

在这个方程中，`R`是单台机器每秒的请求数，`M`是我们将需要的Web层机器数量。

让我们切换到生产模式，并运行一个生产质量的服务器（Mongrel）。我们将用示例数据填充生产数据库。<sup>3</sup>

```
RAILS_ENV=production rake db:migrate
RAILS_ENV=production rake db:fixtures:load
RAILS_ENV=production mongrel_rails
```

> 3. 在实际项目中执行此操作时请小心，因为生产数据库数据非常重要！

现在，我们可以通过Web界面登录，然后查看Rails日志中的性能数据。以下是我们看到的开发笔记本电脑上的数据（2.16GHz MacBook Pro，2GB RAM，后台运行着各种开发工具）：

```
Processing AccountController#login (for 127.0.0.1 at 2006-10-31 13:05:04) [POST]
  Session ID: 80dcc7858d5fcef6385f50a0e90e9f94
  Parameters: {"commit"=>"Log in", "action"=>"login",\
    "controller"=>"account", "login"=>"quentin", "password"=>"[FILTERED]"}
Redirected to http://localhost:3000/quips
Completed in 0.00262 (381 reqs/sec) | DB: 0.00038 (14%)\
| 302 Found [http://localhost/login]
```

有两个数字很突出。首先是每秒381个请求。如果这是我们能达到的最佳性能，那么为了支持每秒5,000次登录，我们将需要5000/381，大约14台Web服务器。其次，数据库（DB）所占时间比例很低，只有14%。请注意，这14%并未告诉我们MySQL进程本身的负载情况，只告诉我们等待它的时间。这表明我们至少可以有五到六台Web服务器同时访问数据库而不会损失吞吐量，甚至可能更多。

我们从未见过有十四台Web服务器部署在前面的Rails应用，因此我们不会轻率地假设那里没有潜伏问题。但是我们见过使用四台甚至八台Web服务器的Rails部署。鉴于我们在这里展示的数据，你愿意打赌说八台Web服务器就能处理每秒5,000次登录吗？这个简单的练习让我们接近了这个数量级，而且我们还没有做任何优化。我们相信这是可能的。

那么，这与Java的分析工具相比如何呢？如果分析是你的主要关注点，Java无疑胜过Ruby。Java拥有更多、更好的分析工具。商业和开源选项都存在。因为Java平台包含一个带有文档化分析钩子的虚拟机规范，它在分析方面不仅在实践上，而且在概念上都胜过Ruby。

话虽如此，在编写Ruby和Rails应用程序时，我们并没有错过Java那些酷炫的分析器。我们在Java中很少使用它们，在Ruby中也很少使用它们那些功能较弱的同类工具。根据我们的经验，*大多数经过良好测试和重构的应用程序已经足够快了*。当它们不够快时，解决方案通常只需要两个工具：观察应用程序和日志文件，以及一点纸笔计算。在总计超过三十年的软件开发生涯中，我们在几乎每一个开发过的应用程序上都做过某种形式的性能调优。其中95%的情况下，我们从未想要或需要过分析器。

### 调试

作为Java开发者，我们习惯了为应用程序使用功能强大的GUI调试器。在Ruby中，调试支持还很原始。我们尝试过一些开源和商业调试器。它们都太慢了，以至于我们从不费心启动它们。

我们很少怀念调试器，因为我们的开发方法使用各种不同的测试来捕获程序错误。“很少”并不等同于“从不”，一个功能良好的Ruby GUI调试器会很受欢迎。

在这个传说中的GUI调试器出现之前，你可以使用一个基于控制台的替代方案。Rails包含一个基于`ruby-breakpoint`<sup>4</sup>库的控制台调试器。要使用这个调试器，只需在代码中的任何地方添加一个`breakpoint`语句。为了看看`breakpoint`的实际效果，考虑以下有缺陷的代码：

```
class Widget
  attr_accessor :name
  def initialize(value)
    name = value
  end
end
w = Widget.new('zipper')
puts w.name
```

你可能期望这段代码打印“zipper”；然而，它打印了“nil”——要找出原因，让我们在`initialize`的末尾添加一个`breakpoint`：

```
def initialize(value)
  name = value
  breakpoint
end
```

当程序执行到`breakpoint`时，它将启动一个`irb`会话。你可以使用这个会话来检查或修改程序值。我们将展示当前的`instance_variables`，这样你就能看到我们的`name`发生了什么：

4. http://ruby-breakpoint.rubyforge.org/



#### 5.8 资源

**探究 Rails 常见性能问题...** http://www.infoq.com/articles/Rails-Performance
Stefan Kaes 讲述如何发现与修复 Rails 性能问题。

**重新掌控 Rails 日志记录...** http://dazuma.blogspot.com/2006/10/regaining-control-of-rails-logging.html
关于如何记录更结构化信息，以及如何过滤与搜索 Rails 日志的建议。

**打造你自己的 SQL 会话存储...** http://railsexpress.de/blog/articles/2005/12/19/roll-your-own-sql-session-store
Stefan Kaes 的自定义 SQL 会话存储方案，其性能优于基于 ActiveRecord 的会话。

**会话之类** http://errtheblog.com/post/24
Chris Wanstrath 解释如何在 Rails 中禁用会话。

**深入底层：Rails 的路由 DSL...** http://weblog.jamisbuck.org/2006/10/2/under-the-hood-rails-routing-dsl
这是从实现角度描述 Rails 路由的系列文章的第一篇。路由本身已极其灵活；掌握这些信息后，你便可以随心所欲地扩展它。

**使用 memcached 作为 Ruby on Rails 会话存储...** http://railsexpress.de/blog/articles/2006/01/24/using-memcached-for-ruby-on-rails-session-storage
Stefan Kaes 使用 memcached 的测试结果。Stefan 定期在博客上更新新的测试结果，因此除了本文，请务必阅读他最近的条目。

关于使用断点进行调试的额外说明可在 Rails Wiki 上找到。勇敢的 Rubyists 也使用 gdb 来调试 Ruby 应用程序；关于几种不同方法的总结，请参见 _why 的博客文章。

- http://wiki.rubyonrails.org/rails/pages/HowtoDebugWithBreakpoint
- http://redhanded.hobix.com/inspect/theRubyGdbArmsRaceNowAtAStandoff.html

```
$ ruby samples/debug_me.rb
Executing break point at samples/debug_me.rb:19 in 'initialize'
irb(<Widget:0x2a8c2d8>):001:0> instance_variables
=> ["@__bp_file", "@__bp_line"]
```

以 `@__bp` 为前缀的变量是断点库内部使用的，我们无需关心。更重要的是，没有 `@name` 变量。接下来要查看的是 `local_variables`：

```
irb(<Widget:0x2a8c2d8>):002:0> local_variables
=> ["value", "name", "_"]
irb(<Widget:0x2a8c2d8>):003:0> value
=> "zipper"
```

原来如此！Ruby 将 `name` 视为一个局部变量。Ruby 将我们的 `name=` 解释为“设置 `name` 局部变量”，而我们却错误地期望它“调用 `name=` 方法”。现在我们理解了问题所在，可以通过输入 `exit`（所有平台）、`Ctrl-D`（Unix）或 `Ctrl-Z`（Windows）来越过断点继续执行。然后，我们将修正代码，使用 `self.name=` 以避免歧义：

```
def initialize(value)
  self.name = value
end
```

值得一提的是，`instance_variables` 和 `local_variables` 并非特殊的调试命令。它们是普通的 Ruby 方法，在任何 Ruby 程序中随时可用。

Java GUI 调试器允许你调试本地程序，但也能让你连接到服务器进程。这对于追踪仅在系统整体层面才显现的问题很有帮助。断点库也能做到这一点。如果你在 Rails 服务器进程中设置一个断点，断点库将会调用一个远程调试器。你可以使用每个 Rails 应用程序中都包含的 `script/breakpointer` 脚本来启动远程调试器。切记要从生产代码中移除断点！

## 第 6 章
### 使用 ActionView 渲染输出

ActionView 是 Rails MVC 模式中的视图。ActionView 获取控制器创建的对象并渲染输出，通常是 HTML 或 XML。ActionView 与 ActionController 一起打包在一个名为 ActionPack 的 Ruby gem 中，该 gem 包含在 Rails 中。连同 ActiveRecord，ActionView 和 ActionController 构成了 Rails 的核心。

虽然可以直接从控制器渲染内容，但几乎 100% 的 Rails 应用程序都使用 ActionView。ActionView 通过一个可插拔的模板机制支持多种不同的渲染方法。ActionView 自带三种模板风格。嵌入式 Ruby（ERb）模板存储在 `.rhtml` 文件中，使用标记与嵌入式 Ruby 的混合来构建动态内容。Builder 模板存储为 `.xml` 文件，使用纯 Ruby 构建 XML 输出。JavaScript 模板存储在 `.js` 文件中，使用 Ruby API 构建 JavaScript 输出。

添加新的模板类型——无论是自己的还是第三方的——都很容易。为了演示这一点，我们还将介绍 Markaby，这是一个使用纯 Ruby 渲染 HTML 的第三方 gem。

Java Web 应用程序采用了多种技术来编写动态视图代码：内联 Java、标签库、JSTL 表达式语言和对象图表示法语言。在 ActionView 中，这些角色大多由以 helper 形式存在的普通 Ruby 代码承担。如同标签库，Rails helper 减少了视图中的代码量。然而，Rails helper 并不试图隐藏它们的 Ruby 本质。

Rails 因其 Ajax 支持而闻名。在如此有限的篇幅内，我们只能初步介绍 Ajax API，并使用部分 API 来演示关键概念。我们还将介绍使用 Selenium 进行验收测试。Selenium 不是 Rails 的一部分，甚至不是 Rails 特有的，但它在保证质量方面扮演着重要角色。Selenium 允许你在浏览器中编写、录制、单步执行和回放测试，从而演练你的整个应用程序。

#### 6.1 创建基本的 .rhtml 文件

在 Java Web 应用程序中，JavaServer Pages（JSP）是基本页面渲染的标准。JSP 包含静态内容，以及代码块。要在 JSP 中执行代码，请将其放在 `<% %>` 中。要执行 Java 代码并将结果写入页面，请改用 `<%= %>`。这是一个包含你名字的“Hello, World”页面（如果查询字符串中有你的名字）：

```
<h1>Hello</h1>
<% if request.getParameter('name') %>
Welcome, <%= request.getParameter('name') %>
<% end %>
```

在 ActionView 中，JSP 的角色由 `.rhtml` 文件承担。Rails 使用嵌入式 Ruby（ERb）——Ruby 标准库的一部分——来评估 `.rhtml` 文件。如果你了解 JSP 语法，ERb 应该看起来很熟悉：

```
<h1>Hello</h1>
<% unless request.params['name'].blank? %>
Welcome, <%= request.params['name'] %>
<% end %>
```

在 JSP 和 ActionView 中，视图代码都可以访问控制器所看到的相同的 Web 对象模型：request（如前面的示例所示）、response、session 等等。因此，完全有可能在视图模板内部构建整个应用程序。但不要这样做。在 JSP 和 Rails 中，在视图中编写大量代码都是糟糕的做法。HTML 标记与模板代码的混合难以阅读、测试和维护。视图层中唯一的代码应该是专门用于格式化输出的代码。

JSP 和 ActionView 都有机制来减少视图模板的“代码密集度”。在 JSP 中，有声明和标签库。ActionView 则提供了 helper、布局和 partial。

#### 6.2 使用视图 Helper 最小化视图代码

许多 Java 程序员倾向于使用*标签库*，而不是在 JSP 中直接编写 Java 代码。标签库是由 Java 代码支持的自定义标记。创建标签库需要多一些工作：你必须用 Java 实现代码，创建标签库描述符，然后配置页面（或 Web 应用程序）以使标签库可用。其优点是视图语法整洁。你可以拥有纯标记，而不是混合的标记和 Java 代码。

最常见的标签库之一是 JSTL 核心库，它包括用于控制流和输出的标签。使用这些标签，JSP 的“Hello, World”示例如下所示：

```
<%@ taglib uri="http://java.sun.com/jstl/core" prefix="c" %>
<h1>Hello</h1>
<c:if test="not empty request.name">
    Welcome, <c:out value="request.name"/>
</c:if>
```

所有的 Java 代码都已被标签替换。`c:if` 标签替代了 `if` 语句，而 `c:out` 标签替代了 JSP 输出表达式。这有两个目的。首先，标签旨在比 Java 代码更具可读性，特别是对于可能编辑视图代码的页面设计者。其次，标签允许一定程度的验证，而无需解析 Java 代码（或理解 Java 堆栈跟踪）。缺点是需要学习两种新语法：自定义标签词汇表，以及用于创建 `c:if` 的 `test` 属性中布尔表达式的*表达式语言*。

JSP 世界包含大量可以添加到项目中的标签库：格式化标签、帮助创建 HTML 标记的标签、从会话中访问用户凭证的标签等等。ActionView 没有与标签库直接对应的机制。相反，ActionView 提供了内置的*视图 helper*。ActionView 包含数十个 helper 方法，它们会自动对所有 `.html.erb` 页面可用。此外，Rails 还为字符串、数字和日期等 Ruby 类添加了格式化 helper。



#### 6.3 编写自定义辅助方法

内置的ActionView辅助方法非常有用，但无法涵盖所有可能的情况。因此，Rails为编写你自己的辅助方法提供了一个标准位置。`app/helpers`目录包含你应用程序中每个控制器对应的辅助文件。当你使用`script/generate`创建控制器`FooController`时，Rails也会创建一个辅助文件`app/helpers/foo_helper.rb`。这段代码会自动包含在`FooController`的所有视图中。

由于Rails内置了如此多的辅助方法，简单的Web应用程序可能不需要很多（或任何）自定义辅助方法。你自然会知道何时以及是否需要它们。当你看到相同的代码在视图中多处重复出现时，就是编写辅助方法的时候了。

举个简单的例子，假设Rails XT应用程序的用户希望为俏皮话添加一个礼貌过滤器。他们的具体要求是，当礼貌过滤器开启时，四个字母的单词应显示为`!@#$`。我们将在`QuipsHelper`中添加此功能作为辅助方法：

```
Download code/rails_xt/app/helpers/quips_helper.rb
module QuipsHelper
  # See http://en.wikipedia.org/wiki/Bowler
  def bowllderize_four_lettered(str)
    h(str.to_s.gsub(/\b\w{4}\b/, '!@#$'))
  end
  alias_method :bfl, :bowllderize_four_lettered
end
```

这个实现可能比预期的更字面化一些，但我们喜欢按规范编码。我们自动进行HTML转义（`h`方法），因为我们很懒，不想在整个视图中反复调用`h`和`bfl`。我们为这个方法起了一个有意义的名字，并提供了一个短别名。这在我们希望方法名自文档化与这个特定方法可能被频繁使用之间取得了良好的平衡。有了这个辅助方法后，俏皮话的展示视图可以非常简单：

```
Download code/rails_xt/app/views/quips/filtered_show.rhtml
<% for column in Quip.content_columns %>
<p>
  <b><%= column.human_name %>:</b> <%=bfl @quip.send(column.name) %>
</p>
<% end %>
<%= link_to 'Edit', :action => 'edit', :id => @quip %> |
<%= link_to 'Back', :action => 'list' %>
```

### Joe提问道...
##### 如何测试自定义辅助方法？

Rails会自动为模型代码创建test/unit测试，并为控制器代码创建test/functional测试。但没有对应的test/helper用于辅助代码。别让这困扰你；自己创建即可。以下是一个Rake任务，你可以将其添加到lib/tasks中来管理你的辅助方法测试：

```
namespace :test do
  desc "Run the helper tests in test/helpers"
  Rake::TestTask.new(:helpers => [ :prepare_test_database ]) do |t|
    t.libs << "test"
    t.pattern = 'test/helpers/**/*_test.rb'
    t.verbose = true
  end
end
task :default => [ 'test:helpers' ]
```

以下是正文中bfl方法的一个测试示例。注意，我们模拟（stub）了任何必需的Rails辅助方法（如h），以使测试与Rails解耦。

```
require File.dirname(__FILE__) + '/../test_helper'
require 'quips_helper'

class QuipsHelperTest < Test::Unit::TestCase
  include QuipsHelper

  # handmade stub method
  def h(s); s; end

  def test_bfl
    assert_equal 'safely sized words', bfl('safely sized words')
    assert_equal '!@#$ and !@#$', bfl('darn and drat')
  end
end
```

#### 6.4 通过布局和部分模板实现复用

视图模板常常需要共享代码。在JSP中，你可以将公共代码移到一个单独的.jsp文件中，然后使用*包含指令*。包含指令常用于组合页面的关键元素，如页眉、页脚、菜单、状态消息和内容。例如，这里有一个来自Struts示例应用程序的JSP页面，经过编辑仅显示基本页面结构：

```
<div id="page">
  <div id="header" class="clearfix">
    <jsp:include page="/common/header.jsp"/>
  </div>
  <div id="content" class="clearfix">
    <div id="main">
      <jsp:include page="/common/messages.jsp" %>
      <!-- main content here! -->
    </div>
    <div id="nav">
      <div class="wrapper">
        <jsp:include page="/WEB-INF/pages/menu.jsp"/>
      </div>
    </div>
  </div>
  <div id="footer" class="clearfix">
    <jsp:include page="/common/footer.jsp"/>
  </div>
</div>
```

jsp:include标签引入了页眉、消息、导航和页脚。然后你可以在多个页面中重用这些JSP片段。ActionView做了类似的事情。实际上有两种方式：*布局（layouts）*和*部分模板（partials）*。布局是一个自动围绕页面主要内容进行渲染的模板。部分模板是从另一个模板显式调用的模板。页面会自动使用布局（如果存在的话）。

默认情况下，名为Foo的控制器的布局模板是`app/views/layouts/foo.html`。如果特定于控制器的布局不存在，ActionView将自动使用`app/views/layouts/application.html`（如果它存在的话）。Rails XT应用程序中的PeopleController展示了布局和部分模板的实际应用：

```
<html>
<head>
  <title>People: <%= controller.action_name %></title>
  <%= stylesheet_link_tag 'scaffold' %>
</head>
<body>
<%= render :partial=>'header' %>
<p style="color: green"><%= flash[:notice] %></p>
<%= @content_for_layout %>
<%= render :partial=>'/shared/footer' %>
</body>
</html>
```

如你所见，布局通常负责渲染文档的head部分。在body内部，`@content_for_layout`变量包含某个操作（action）的主要内容。例如，当渲染`/people/list`时，`@content_for_layout`通常包含来自`app/views/people/list.rhtml`的渲染输出。

对`render :partial`的调用使我们能够重用页面页眉和页脚的公共模板。为了将部分模板与完整页面区分开来，它们的文件名以一个下划线开头。因此，header部分模板指向`app/views/people/_header.rhtml`。像页眉和页脚这样的部分模板通常在所有控制器间共享。`app/views/shared`目录存放此类共享的部分模板，可以通过像`'/shared/footer'`这样的名称访问。注意，在`render`调用中省略了下划线，但在文件系统中下划线是存在的。

每个部分模板都有一个与部分模板同名的局部变量。你可以通过`:object`选项向部分模板传递这个局部变量。你也可以通过`:locals`选项设置局部变量：

```
Download code/rails_xt/app/views/examples/call_partials.rhtml
<%= render :partial=> 'listmaker',
         :object=> 'My Todo List',
         :locals => {:items => ['climb Everest', 'swim Channel']} %>
```

在部分模板内部，`listmaker`将是'My Todo List'，`items`将是['climb Everest', 'swim Channel']。该部分模板可能如下所示：

```
Download code/rails_xt/app/views/examples/_listmaker.rhtml
<h1><%= listmaker %></h1>
<ol>
  <% items.each do |item| %>
  <li><%= item %></li>
  <% end %>
</ol>
```

部分模板中的do...end循环是渲染集合的一种方式。它看起来比较笨拙，而且大多数Web应用程序都需要渲染很多集合。ActionView提供了一种更好的方式。在调用部分模板时，指定`:collection`选项。部分模板将为集合中的每个项目执行一次，依次将模板变量设置为每个项目。使用集合部分模板，你可以改进前面的两个例子如下：

```
Download code/rails_xt/app/views/examples/call_collection_partials.rhtml
```

```
<h1>My Todo List</h1>
<ol>
<%= render :partial=> 'listmaker2',
           :collection => ['climb Everest', 'swim Channel'] %>
</ol>
```

现在部分模板可以简化为：

```
Download code/rails_xt/app/views/examples/_listmaker2.rhtml
```

```
<li><%= listmaker2 %></li>
```

#### 6.5 构建HTML表单

Struts包含一个用于构建HTML表单的页面构建标签库。在我们的示例应用程序中，页面构建标签以前缀html开头。以下是Struts代码，用于渲染一个人的名字和姓氏的输入元素：

```
Download code/appluse_people/web/pages/personForm.jsp
```

```
<li>
    <label for="firstName" class="desc">First Name </label>
    <html:errors property="firstName"/>
    <html:text property="firstName" styleId="firstName"
               styleClass="text medium"/>
</li>
<li>
    <label for="lastName" class="desc">Last Name </label>
    <html:errors property="lastName"/>
    <html:text property="lastName" styleId="lastName"
               styleClass="text medium"/>
</li>
```

你应该注意到几个要点。首先，自定义标签和纯HTML之间可以无缝切换。label标签是HTML，但带html前缀的标签调用的是自定义代码。`html:errors`标签查找命名表单属性的错误消息。`html:text`标签生成一个HTML `input type="text"`。`styleId`和`styleClass`属性将成为生成输入元素上的`id`和`class`属性。

Rails用于编辑人员属性的脚手架代码位于`app/views/people/_form.rhtml`：



#### 6.6 使用 Markaby 构建 HTML

下载代码/people/app/views/people/_form.rhtml
```
<p><label for="person_first_name">First name</label><br/>
<%= text_field 'person', 'first_name' %><%= error_message_on 'person',
    'first_name' %></p>

<p><label for="person_last_name">Last name</label><br/>
<%= text_field 'person', 'last_name' %><%= error_message_on 'person',
    'last_name' %></p>
```

Struts 版本使用页面构建标签，而 Rails 版本则使用内置的表单辅助方法。`error_message_on` 方法用于显示验证错误信息。这里的 `text_field` 方法接受两个参数。Rails 会将这两个参数组合起来创建一个参数名，因此 `text_field 'person', 'first_name'` 会生成一个名为 `person[first_name]` 的参数。当参数提交到服务器时，Rails 会自动将这种命名方式的参数转换成一个哈希。这很方便，因为 ActiveRecord 构造函数接受一个哈希参数。

Struts 表单验证有两个 Rails 缺乏的功能：
- 可以使用客户端 JavaScript 进行验证。
- 错误信息支持国际化。

如果你的 Rails 应用需要这些功能，你就必须寻找插件或者自己实现。我们发现 Rails 在其他领域的优势可以弥补这些不足，但在评估项目开发工作量时，意识到这些差异是很重要的。Rails 为每种 HTML 表单输入都包含了表单辅助方法。以下是一些表单辅助方法的示例：

下载代码/rails_xt/app/views/examples/forms.rhtml
```
<h2>绑定到查询参数的表单字段</h2>
<%= start_form_tag %>
<table>
<tr>
  <td><label for="sample_text">Text</label></td>
  <td><%= text_field :sample, :text %></td>
</tr>
<tr>
  <td><label for="sample_password">Password</label></td>
  <td><%= password_field :sample, :password, {:style=>'color:blue;'} %></td>
</tr>
<tr>
  <td><label for="sample_area">Text Area</label></td>
  <td><%= text_area :sample, :area, {:size=>'10x10'} %></td>
</tr>
</table>
<%= end_form_tag %>
```

在第 6 行，你看到了双参数版本的表单标签辅助方法。第一个参数是一个实例变量名，第二个参数是该实例上的一个访问器方法名。Rails 会用实例变量的值填充初始值，并将查询字符串参数转换成一个以该实例变量命名的哈希。在第 10 行，你看到了三参数版本。第三个参数是一个哈希，它会被转换成标签上的属性。这里我们设置了一个 CSS 样式。

在第 14 行，你看到了另一个三参数辅助方法。但这次第三个参数不是 HTML 属性。参数是 size=>'10x10'，但一个合适的文本区域需要行数和列数。Rails 在这里提供了一个快捷方式。如果你想，可以分别指定行数和列数，但 Rails 对 `text_area_tag` 的选项处理进行了特殊处理，将 size 参数转换成了行数和列数。在编写视图代码时，请留意这类可以简化常见任务的辅助方法。

Rails 表单辅助方法具有验证感知能力。如果一个模型对象有验证错误，Rails 表单辅助方法会将无效数据的表单标签放在一个 `<div class="fieldWithErrors">` 容器内。然后你可以使用 CSS 样式来突出显示错误（Rails 的 scaffold 会添加红色边框）。还有几个其他表单辅助方法值得一提，我们稍后会介绍。首先，我们必须处理刚才展示给你的所有那些难看的 HTML 代码。每个表单字段看起来都一样：每个都被包裹在 `<tr>` 和 `<td>` 中，并且每个前面都有一个 `<label>`。每个字段周围的 HTML 代码极其重复。肯定有更好的办法！

Rails 提供了 `form_for` 辅助方法来减少表单代码的重复性。如果使用 `form_for`，之前的表单看起来是这样的：`下载代码/rails_xi/app/views/examples/form_for.rhtml`

```
<h2>绑定到查询参数的表单字段</h2>
<% form_for :sample do |f| %>
<table>
<tr><td><label for="sample_text">Text</label></td>
<td><%= f.text_field :text %></td></tr>
<tr><td><label for="sample_password">Password</label></td>
<td><%= f.password_field :password, {:style=>'color:blue;'} %></td></tr>
<tr><td><label for="sample_area">Text Area</label></td>
<td><%= f.text_area :area, {:size=>'10x10'} %></td></tr>
</table>
<% end %>
```

注意 `form_for` 使用的是 ERb 求值块（`<% %>`）而不是 ERb 输出块（`<%= %>`）。`form_for` 接受一个块参数，即表单对象。在块中，你可以使用这个块参数，并省略每个字段辅助方法的第一个参数；例如，你会使用 `f.text_field` 而不是 `text_field :sample`。

到目前为止，这改进不大。`form_for` 的真正威力在于与表单构建器结合使用。表单构建器可以覆盖每个表单元素的构建方式。这里是一个自定义表单构建器，它自动为我们的 HTML 字段生成所有的 `tr`、`td` 和 `label` 代码：

```
class TabularFormBuilder < ActionView::Helpers::FormBuilder
  (field_helpers - %w(hidden_field)).each do |selector|
    src = <<-END_SRC
      def #{selector}(field, *args, &proc)
        "<tr>" +
          "<td><label for='\#{field}'>\#{field.to_s.humanize}:</label></td>" +
          "<td>" + super + "</td>" +
          "</tr>"
      end
    END_SRC
    class_eval src, __FILE__, __LINE__
  end
  def submit_tag(value)
    "<tr>"+
      "<td>&nbsp;</td>"+
      "<td><input name='commit' type='submit' value='#{value}'/></td>"+
      "</tr>"
  end
end
```

这段代码看起来有点复杂，但它所做的事情并不那么复杂。`field_helpers` 的调用返回所有字段辅助方法的名称。然后，`src` 字符串为每个方法创建一个包含我们想要的格式的新定义。最后，`submit_tag` 被特殊处理，因为我们不想为提交按钮添加标签。

要使用我们的自定义表单构建器，我们需要向 `form_for` 的第三个参数传递一个命名选项。我们将在一个新的辅助方法 `tabular_form_for` 中捕获这个：

```
require 'tabular_form_builder'
module ApplicationHelper
  def tabular_form_for(name, object, options, &proc)
    concat("<table>", proc.binding)
    form_for(name, object, options.merge(:builder => TabularFormBuilder), &proc)
    concat("</table>", proc.binding)
  end
end
```

`concat` 调用是 ERb 版本的 `puts`，而 `form_for` 调用将 `:builder` 设置为我们的 `TabularFormBuilder`。

使用 TabularFormBuilder 后，我们的表单代码简化为：

下载代码/rails_xl/app/views/examples/tabular_form_for.rhtml
```
<h2>表格形式表单</h2>
<% form_for :sample, @sample do |f| %>
<%= f.text_field :text %>
<%= f.password_field :password, {:style=>'color:blue;'} %>
<%= f.text_area :area, {:size=>'10x10'} %>
<% end %>
```

这在可读性上有了巨大的提升。虽然 FormBuilder 代码看起来很复杂，但你不必从零开始。我们从 FormBuilder 基类中粘贴了 src 块，然后进行微调直到满意为止。

有时你想要一个与模型对象不关联的表单。像 `text_field` 这样的方法假定有关联的模型对象，但 Rails 提供了另一套方法，它们不将查询参数限定于特定对象。你使用 `text_field_for` 代替 `text_field`。其他所有表单输入类型也有类似命名的方法。

#### 6.6 使用 Markaby 构建 HTML

在 Java 世界里，JSP 是 MVC Web 栈中最具争议的部分。JSP 常常被鄙视，有时甚至被完全替换。我们可以用整整一本书来讨论其背后的原因并比较各种替代方案。

但其根源在于一个简单的事实：视图层是程序员、交互设计师和图形设计师必须协同工作的地方。这些群体有不同的目标、不同的技能和不同的工具。JSP 语法之所以存在，部分原因是 Java 语法对设计师来说很陌生，无法被纯 HTML 工具处理。但从那里开始，你会感觉像是在剥洋葱。JSP 标签库的存在是因为 JSP 太像 Java 了。像 Velocity² 这样的模板引擎之所以存在，是因为 JSP 标签库太晦涩难懂，而且它们需要新的 Java 代码来支持最简单的动态任务。Tapestry³ 组件隐藏在常规 HTML 标签的属性中，并且应该能够“很好地配合”HTML 工具。

许多人对这种创造性的混乱感到沮丧——为什么就没有一种正确的方式来创建动态视图呢？我们认为这种多样性是健康的。
- 2. http://jakarta.apache.org/velocity/
- 3. http://tapestry.apache.org/



这出于两个原因：首先，它验证了模型、视图和控制器的分离。分离的意义在于让每一层都能独立于其他层而变化，而在实践中，这一目标在视图层比其他任何地方都更容易实现。其次，多样化的视图选择构成了竞争，并催生了新的创新。你可以通过视图技术的多样性和持续发展来判断Java Web领域的繁荣程度。

Rails亦然。当然，大多数Rails程序使用内置的`.rhtml`模板。但越来越多的开发者开始使用第三方模板库。在这里，我们将向你展示其中之一：Markaby。⁴ Markaby拥有纯Ruby语法，比`.rhtml`文件更清晰易读。如果你的视图代码由Ruby程序员开发和维护，Markaby可能非常适合你。要将Markaby作为Rails插件安装，请使用：

```
script/plugin install http://code.whytheluckystiff.net/svn/markaby/trunk
```

你也可以将Markaby作为gem安装：`gem install markaby`。如果将Markaby作为gem安装，你必须手动将其注册为`.mab`扩展名文件的模板处理器：

```
require 'markaby'
require 'markaby/rails'
ActionView::Base::register_template_handler('mab',
  Markaby::ActionViewTemplateHandler)
```

以下是用Markaby编写的Rails脚手架布局：

```
html do
  head do
    title action_name
    stylesheet_link_tag 'scaffold'
  end
  body do
    p flash[:notice], :style=>"color: green"
    self << @content_for_layout
  end
end
```

- 第1行演示了生成一个元素。只需按名称调用该元素，并传递一个代码块来定义嵌套在其中的任何内容。

> 4. http://code.whytheluckystiff.net/markaby/

- 第3行展示了如何设置元素的内容，只需将其作为字符串传递即可。
- 第4行演示了调用Rails辅助方法。Rails辅助方法被假定为生成输出，并自动编写。
- 第7行展示了创建HTML属性，通过将它们作为Ruby哈希传递。
- 第8行演示了直接编写内容，通过连接到`self`上。

为了展示更多Markaby的功能，这里是一个简单的`show`模板：

```
Download code/rails_xi/app/views/astro/show.mab
div.planet! do
  for column in Planet.content_columns
    p do
      span.emphasis column.human_name
      h(@planet.send(column.name))
    end
  end
end
link_to 'Edit', :action => 'edit', :id => @planet
link_to 'Back', :action => 'list'
```

- 第1行展示了生成一个元素ID。任何带感叹号的方法都会成为其元素的ID，因此`div.planet!`变成了`<div id="planet">`。
- 第4行展示了如何添加CSS类。任何没有其他明显含义的方法都会成为CSS类，因此`span.emphasis`变成了`<span class="emphasis">`。

正如Markaby所展示的，替代视图模板在Rails世界中依然蓬勃发展。参见参考文献以获取其他一些模板的指引。

#### 6.7 缓存页面、动作和片段

冒着过度概括的风险，你可以说Java世界缓存模型，而Rails世界缓存视图。由于Java中没有广泛使用的视图缓存机制，本节将仅讨论Rails，不与Java进行比较。

缓存是一种性能优化，Rails使得在开发过程的适当时刻应用缓存变得容易。缓存应仅在应用程序正常运行且存在性能测量表明需要时才进行。（我们构建的超过一半的Rails应用程序从未使用过缓存。是的，它很容易添加，在许多情况下应用程序会运行得更快。但在有明确需求之前，我们从不构建它。）

ActionView提供了三个级别的缓存：页面缓存、动作缓存和片段缓存。页面缓存会导致整个页面被缓存。开启页面缓存很简单。在控制器中，列出要缓存的动作，如下所示：

```
caches_page :show, :edit
```

当Rails首次渲染一个启用了页面缓存的动作时，它会将结果复制到公共目录中。随后对该页面的请求*完全不会遇到Rails*。由于页面现在位于公共目录中，它会像任何其他静态资源一样被返回。缓存页面的性能是最佳的。不幸的是，缓存页面通常是不合适的。任何具有用户特定行为（如安全检查）、具有用户特定状态（会话）或随时间变化的页面都不能被缓存。

如果你的应用程序需要用户特定行为，例如安全检查，你可以使用动作缓存而不是页面缓存。语法几乎相同：

```
caches_action :show, :edit
```

当Rails首次渲染一个启用了动作缓存的动作时，它会保存结果。Rails不会将页面保存在公共目录中，而是将页面缓存在Web服务器未知的位置（默认情况下为`tmp/cache`）。随后的请求进入控制器层，所有前置过滤器（如安全检查）都会执行。如果前置过滤器成功返回，Rails会从缓存中渲染页面，而不会执行动作代码。动作缓存的性能提升远不如页面缓存，但它们保持了访问控制的完整性。

如果你的Web应用程序为不同用户生成不同的内容，那么即使动作缓存也不是一个选项。即使是像“已以‘Stu’身份登录2小时”这样简单的状态行，也意味着每个用户的页面都是不同的，动作缓存无法使用。这就引入了片段缓存。如果你能确定页面中一部分是通用的且渲染缓慢的，那么它就是片段缓存的候选对象。

假设我们想要缓存一个控制器的`show`动作。这一次，我们的页面布局包含了用户特定的数据，因此我们不能缓存整个动作。相反，在`show.rhtml`中，我们可以将输出包装在`cache do...end`中：

```
Download code/rails_xt/app/views/people/show.rhtml
<% cache :fragment=>'show' do %>
<% for column in Person.content_columns %>
<p>
  <b><%= column.human_name %>:</b> <%=h @person.send(column.name) %>
</p>
<% end %>
<%= link_to 'Edit', :action => 'edit', :id => @person %> |
<%= link_to 'Back', :action => 'list' %>
<% end %>
```

片段缓存与动作缓存位于同一位置，并使用相同的命名约定。这意味着可能发生命名冲突。更重要的是，单个视图可能有多个需要缓存的片段。因此，你应该始终通过向`cache do`传递一个名称/值对来给片段一个唯一的名称。Rails解释这些名称/值对的方式类似于`url_for`的参数。我们倾向于使用一个在应用程序路由中其他任何地方都未使用，并且清楚表明是片段的键名。因此，“fragment”是一个不错的名字，如前所述。

当Rails首次遇到`cache`方法时，它会渲染代码块内的内容并将其保存在缓存中。随后的请求不会执行代码块，因为`cache`会首先检查缓存，如果存在则使用缓存的内容。

你已经看到了如何开启页面、动作和片段缓存。这是简单的部分。困难的部分是确保当数据变化时，缓存的项目会被失效。有几种可能的方法：

- 不要担心它，让应用程序显示过时的信息。在大多数应用程序中，这可能是个坏主意。
- 从Rails外部清理缓存，使用后台进程删除缓存文件，可能在计时器上。
- 手动使缓存项目失效。每当控制器保存使缓存失效的修改时，显式调用`expire_page`、`expire_action`或`expire_fragment`。
- 使用Rails清扫器（观察者设计模式的一种形式）根据模型变更使页面失效。

我们推荐清扫器方法，因为它干净地将缓存与程序的其余逻辑分离。以下是如何使用清扫器来管理我们本节前面创建的各种缓存示例。首先，我们将处理People应用程序的PeopleController上的页面缓存。在模型目录中，我们创建一个`PersonSweeper`：

```
Download code/people/app/models/person_sweeper.rb

class PersonSweeper < ActionController::Caching::Sweeper
  CACHED_ACTIONS = ['show', 'edit']
  observe Person
  def expire_cache_for_instance(inst)
    CACHED_ACTIONS.each do |action|
      expire_page(:controller=>'people', :action=>action, :id=>inst)
    end
  end
  alias_method :after_save, :expire_cache_for_instance
  alias_method :after_destroy, :expire_cache_for_instance
end
```

其工作原理如下：

1. 在第1行，该类继承自`ActionController::Caching::Sweeper`，告诉Rails这是一个缓存清扫器。
2. 在第3行，`observe`调用告诉Rails要观察哪个模型类。
3. 在第1行，我们使与已更改的`Person`关联的`show`和`edit`视图失效。
4. 从第9行开始，我们确保`expire_cache_for_instance`在`after_save`和`after_destroy`之后都被调用。由于签名完全匹配，我们使用`alias_method`。

掌握了渲染和页面缓存，你就准备好构建一个美丽的Web应用程序了。等一下，市场部要求我们把上一句改成以“美丽的Web 1.0应用程序”结尾。

原则上，我们拒绝使用“Web #.#”这样的流行词。尽管如此，Web开发正在慢慢变得更好。现在用户对Web的期望不仅仅是静态的页面。现代Web应用程序应该能够动态更新单个页面的多个部分，发起多个后台请求，使用视觉效果来突出显示变化的信息，并提供传统表单之外的输入选项。简而言之，他们现在希望Web应用程序提供与传统桌面应用程序一样丰富多样的界面。这就是Ajax的承诺。



### 你如何测试缓存？

由于 Rails 没有附带任何测试缓存的断言，许多 Rails 开发人员可能会跳过这一步。请不要这样做。损坏的缓存实现可能会返回错误数据并违反安全策略。Rails Cache Test Plugin* 使得测试缓存变得简单。以下是 People 示例应用中页面缓存的一个简单测试：

```ruby
Download code/people/test/integration/person_caching_test.rb

require "#{File.dirname(__FILE__)}/../test_helper"

class PersonCachingTest < ActionController::IntegrationTest
  fixtures :people
  def test_caching
    assert_cache_pages('/people/show/1', '/people/edit/1')
  end
  def test_expiry
    assert_expire_pages('/people/show/1', '/people/edit/1') do
      post '/people/destroy/1'
    end
  end
end
```

第 6 行，`assert_cache_pages` 接收一个页面列表，并验证 GET 每个页面会导致该页面被缓存。第 9 行，`assert_expire_pages` 运行一段代码块，然后验证其参数中的每个页面都已从缓存中移除。

Rails Cache Test Plugin 还包含对其他 HTTP 动词的支持，以及对 action 和 fragment 缓存的测试。

> *. http://blog.cosinux.org/pages/page-cache-test

#### 6.8 使用 Ajax 创建动态页面

Ajax（异步 JavaScript 和 XML）已经席卷了整个网络。这个术语由 Jesse James Garrett 在 2005 年 2 月提出，到 2006 年 9 月，一项调查⁵ 报告称，近 70% 的受访者⁶ 已经使用或计划使用 Ajax 技术。

这种成功部分原因在于 Ajax 一词的定义模糊。Ajax 已经成为一个流行词，可以扩展为几乎任何你在网络上所做的事情。在本书中，我们将使用 Ajax 这个术语来指代任何打破网络页面隐喻，并在现代浏览器上无需任何额外软件即可运行的 Web 应用程序技术。

这个定义扩展了原始的 XML，以包括各种不同的数据格式：XML、HTML、JavaScript 对象表示法（JSON）以及至少纯文本。此外，任何引入异步性的技术都符合这个定义：典型的 `XMLHttpRequest` 对象以及使用 frame、script 标签和 image 标签的各种技巧。

> 5. http://www.ajaxon.com/by/topic/survey/
> 6. http://www.surveymonkey.com/DisplaySummary.asp?SID=2402465&U=240246533425

### JavaScript 库：Prototype 和 Scriptaculous

任何 Ajax 架构的核心都是一个或多个 JavaScript 库。这些库在客户端浏览器中运行，响应用户输入，提交异步请求，处理服务器响应，并更新用户界面。

理论上，这些库与服务器端框架是解耦的。由于 Ajax 中的所有实际通信都是通过 HTTP 进行的，因此任何 Ajax 客户端代码都应该可以与任何编写良好的服务器代码共存。实际上，这是部分正确的。最受欢迎的 Ajax 库确实与不同的服务器端技术栈一起使用。根据最近的一项调查，Prototype 是最受欢迎的 Ajax 框架。我们已经看到 Prototype 被用于 Rails、.NET、Java 和 PHP 后端项目。

尽管 Ajax 和服务器端框架在逻辑上是分离的，但集成解决方案的压力仍然存在。如果一个服务器端框架包含生成特定 Ajax 框架代码的自定义标签或辅助方法，那么使用该框架将更容易。

Rails 就是这种情况。Rails 包含专门针对两个 JavaScript 框架的辅助方法：Prototype 和 Scriptaculous。因为这些辅助方法在 Rails 中非常容易使用，大多数 Rails 项目会选择这些库，而无需进一步考虑。

要在 Rails 应用程序中包含 Ajax，第一步是为 Prototype 和 Scriptaculous 库包含 script 标签。由于 script 标签通常包含在 HTML 文档的 head 中，因此包含这些标签的最佳位置是控制器的 layout：

```erb
<%= javascript_include_tag :defaults %>
```

`:defaults` 符号是特殊处理的，用于包含 Rails 的所有默认 JavaScript 库，因此上面的代码行等同于以下内容：

```html
<script src="/javascripts/prototype.js?1149008954" type="text/javascript"></script>
<script src="/javascripts/effects.js?1149008954" type="text/javascript"></script>
<script src="/javascripts/dragdrop.js?1149008954" type="text/javascript"></script>
<script src="/javascripts/controls.js?1149008954" type="text/javascript"></script>
<script src="/javascripts/application.js?1149008954" type="text/javascript"></script>
```

文件 `application.js` 用于你编写的任何自定义 JavaScript。如果你需要更多 JavaScript 文件，可以向 `javascript_include_tag` 传递一个字符串：

```erb
<%= javascript_include_tag 'mylibrary' %>
```

这会渲染出以下内容：

```html
<script src="/javascripts/mylibrary.js?" type="text/javascript"></script>
```

### Rails Ajax 辅助方法

现在我们有了客户端的 JavaScript 库，就可以让我们的应用程序页面更易用。让我们从脚手架的 show 和 edit 动作开始。与其让用户切换页面来从 show 模式切换到 edit 模式，为什么不让他在一个页面上完成这两个目的呢？一种可能的方法是：当鼠标悬停在 show 动作中的一个属性值上时，文本会变“热”并改变颜色。点击文本会动态打开一个用于该单个字段的小型编辑表单，然后使用 Ajax 将更新发送到服务器。

我们选择这个具体设计有一个原因：Scriptaculous 支持它，并且 Rails 包含一个使它变得非常简单的辅助方法。我们已将 InPlaceEditor 添加到 Quips 的 show 动作中：

```erb
<% for column in Quip.content_columns %>
<p>
  <b><%= column.human_name %>:</b>
  <%= in_place_editor_field "quip", column.name %>
</p>
<% end %>
```

就这样。与非 Ajax 视图的唯一区别是调用了 `in_place_editor_field`，它显示特定列的当前值，然后添加 JavaScript 来完成所有其他工作：鼠标悬停时高亮显示字段、显示编辑表单、通过 Ajax 提交编辑、以及根据服务器响应更新字段。以下是为一列生成的 HTML，为了可读性重新格式化：

```html
Download code/rails_xt/sample_output/in_place.html
<span class="in_place_editor_field"
              id="quip_text_1_in_place_editor">This is quip 1</span>
<script type="text/javascript">
//<![CDATA[
new Ajax.InPlaceEditor('quip_text_1_in_place_editor',
                               '/quips/set_quip_text/1')
//]]>
</script>
```

`Ajax.InPlaceEditor` 是一个 Scriptaculous 对象。正如你从 HTML 中可能猜到的，Scriptaculous 有自己的命名约定集，用于控制 HTML 的 class 和 id 属性，以及你传递给 `Ajax.InPlaceEditor` 的参数。如果你使用 Rails 辅助方法，你不需要学习或担心这些命名约定。

`Ajax.InPlaceEditor` 的第二个参数是要调用的服务器 URL，`/quips/set_quip_text/1`。在标准的 Rails 路由中，这暗示着 `QuipsController` 上有一个 `set_quip_text` 动作。更一般地说，我们将为每一列需要动作，命名为 `set_quip_[colname]`。这些名字从哪里来？同样，单行辅助方法完成所有工作。在控制器中：

```ruby
Download code/rails_xt/app/controllers/quips_controller.rb
in_place_edit_for :quip, :text
```

`in_place_edit_for` 的参数是应允许就地编辑的模型和列名。这里我们允许编辑 quip 的 `:text`。

作为一个稍微复杂一点的例子，让我们为 quips 添加一个搜索视图。当用户在搜索表单中输入字符时，结果会自动更新，类似于 GoogleSuggest。首先，我们需要在控制器上创建一个 search 动作：

```ruby
Download code/rails_xt/app/controllers/quips_controller.rb
def search
    @quips = Quip.find_text_like(params[:search])
    render :partial=>'search_results' if request.xhr?
end
```

`find_text_like` 的调用假设 Quip 上有一个类方法，可以找到类似某个值的文本：

```ruby
def self.find_text_like(value)
  find(:all, :conditions=> "text LIKE " +
       ActiveRecord::Base.connection.quote("%#{value}%"))
end
```

`render :partial` 的调用让单个 search 动作可以同时处理 Ajax 和非 Ajax 请求。如果 `request.xhr?` 返回 true，则请求是通过 Ajax 发出的。我们不想渲染整个页面，只渲染更改的部分，我们计划将其放在名为 `_search_results.rhtml` 的 partial 中。否则，我们退出该方法，Rails 会自动渲染 `search.rhtml`。

现在我们需要创建一个 `search.rhtml`，它将显示一个 quips 集合，以及一个提交搜索字符串的表单：

```erb
<h1>Search quips</h1>
<%= image_tag 'loading.gif', :id=>'spinner',
              :style=>"display:none; float:right;" %>

<% form_tag do %>
  <%= text_field_tag 'search', @search %>
  <%= observe_field :search,
        :frequency => 0.5,
        :update => 'search-results',
        :complete=>"Element.hide('spinner')",
        :before=>"Element.show('spinner')",
        :with=>"'search=' + encodeURIComponent(value)",
        :url=>{:action=>'search'} %>
<% end %>
<div id="search-results">
  <%= render :partial=>'search_results' %>
</div>
<%= link_to 'List', :action => 'list' %>
```

我们最初通过复制和粘贴 show 动作的模板 `show.rhtml` 创建了这个文件。然后我们做了以下更改：

- `image_tag` 显示一个动画 GIF 作为进度指示器，以便用户可以知道我们正在进行异步调用。由于最初没有 Ajax 调用，此图像被设置为 `:style=>"display:none"`。
- 有一个用于搜索操作的表单，包含一个搜索字段。



#### 6.8 Ajax 与 Rails（续）

在表单内部，有一个调用 `observe_field` 辅助方法的语句。这就是 Ajax 发生的地方，稍后将详细描述。

实际的表格并非在此渲染，而是在一个名为 `search_results` 的局部模板（partial）中渲染。该局部模板被包裹在一个 ID 为 `search-results` 的 div 中。

`observe_field` 的调用需要一个必需参数，以及许多可选参数。我们在此使用的参数如下：

- `:search` 是要观察的字段的 ID。它引用的是 `text_field_tag`。
- `:frequency` 是检查字段变化的频率（以秒为单位）。值越小，响应越快，但对服务器的负载也越大。（零是一个特殊情况，表示在退出控件时才检查字段。）
- `:update` 是要用 Ajax 调用结果更新的 DOM ID。这就是为什么我们需要用一个已知的 DOM ID 包裹局部模板。
- `:complete` 和 `:before` 指定了在 Ajax 调用前后要执行的 JavaScript 代码。这用于显示和隐藏进度指示器。
- `:with` 指定了 Ajax 请求的查询字符串。对 `encodeURIComponent` 的调用是 JavaScript 代码。
- `:url` 指定了要调用的服务器 URL，使用标准的 Rails `url_for` 参数。

### 规划 Ajax

这两个示例仅仅触及了 Rails Ajax 支持的皮毛。除了 `in_place_editor_field`，还有用于其他用户界面增强的辅助方法，包括拖放。除了 `observe_field`，还有辅助方法来处理浏览器界面中几乎所有可能发生的操作：链接、表单、按钮点击、计时器等。

全面介绍这些功能（及其众多的可选参数）大概需要半本书的篇幅。与其那样，我们将重新审视这两个示例，就 Ajax 设计和在 Rails 中实现 Ajax 提出一些普遍性观点。

首先，我们将讨论设计方面。我们展示的这两个示例演示了在某些情况下可能有用，但肯定不是在所有情况下都有用的功能。添加一个 `InPlaceEditor` 假设你希望允许逐字段编辑。虽然这很方便，但在以下几种情况下应避免使用：

- 许多用户可能甚至没意识到存在就地编辑器。你可能需要添加更多的视觉指示，或者以某种方式培训用户。
- 一些模型对象具有跨多个字段或多个行的验证约束。允许逐字段编辑可能会使这些对象处于无效状态，或使某些有效状态无法达到。
- 就地编辑对服务器的要求更高。

一个巨大的设计顾虑是那些没有启用 Ajax 的浏览器的用户。在我们的示例中，即使禁用 Ajax，一切仍然有效——你可以通过在浏览器中禁用 JavaScript 来验证这一点。但这种可降级的 Ajax 需要一些我们首次展示示例时未提及的预先思考。就地编辑示例在没有 Ajax 的情况下仍然可用，因为 Edit 链接都还在。如果 Ajax 不可用，只需通过传统的页面转换从 Show 模式进入 Edit 模式即可。

搜索示例之所以能在没有 Ajax 的情况下工作，是因为我们编码控制器的方式。如果 JavaScript 被关闭，那么表单观察器当然不会工作。但是，用户仍然可以通过按 Enter 键以传统方式提交表单。表单将提交到与 Ajax 调用相同的 URL，即 `/quips/search`。然而，`request.xhr?` 的调用将返回 false，Rails 将以 `search.rhtml` 进行响应。我们可以通过在搜索表单中包含一个提交按钮，然后使用 JavaScript 在支持 Ajax 的环境中隐藏该按钮，来使非 Ajax 的情况更加清晰。只要小心处理，Rails 使得可降级的 Ajax 成为可能。

我们展示的这两个示例演示了 Rails Ajax 开发的一些最重要的主题：

- Rails 辅助方法隐藏了 Prototype 和 Scriptaculous 的细节。只要你在辅助方法的能力范围内操作，你实际上不必理解 JavaScript。（但我们认为你应该了解。）
- 如果小心处理，Ajax 可以降级。一种简单的方法是让相同的控制器方法身兼二职，并根据 `request.xhr?` 进行分支。
- Ajax 辅助方法通常接受一些必需参数和一个包含许多可选参数的最终 `Hash` 参数。许多选项名称在多个方法中共享，减少了你需要学习的内容。

许多 Rails Ajax 辅助方法鼓励一种依赖于返回 HTML 片段（而不是 AJAX 缩写所暗示的 XML）的 Ajax 风格。这种风格简化了向现有 Web 应用程序增量添加 Ajax 功能的过程，但如果你正在构建一个更彻底 Ajax 化的应用程序，它可能就不太有用了。

另一种 Ajax 开发方法是在响应 Ajax 请求时发送 JavaScript 代码。虽然这听起来像是一种不太可能的方法，但 Rails 包含了一个巧妙的 JavaScript 生成机制，允许你用 Ruby 代码编写页面更新。下一节将向你展示如何操作。

#### 6.9 使用 RJS 渲染 JavaScript

RJS（Rails JavaScript）让你通过对服务器上的 page 对象进行编程来更新页面。这个 page 对象是用 Ruby 编写的，实际上是一个代码生成器，它将 Ruby 代码转换为 JavaScript，然后 Rails 将其返回给客户端执行。这听起来很复杂，但用法出奇地简单。作为一个例子，我们将创建一个更好的搜索操作，名为 `better_search`。

`better_search` 操作的工作方式将与 search 相同，但还会报告返回的项目数量。这个报告将位于一个单独的局部模板中。从主视图文件 `better_search.rhtml`，我们将引用这个局部模板：

```
Download code/rails_xt/app/views/quips/better_search.rhtml
<div id="search-count">
<%= render :partial=>'search_count'%>
</div>
```

局部模板本身很简单：

```
Download code/rails_xt/app/views/quips/_search_count.rhtml
Found <%= @quips.size %> matching your request.
```

现在的挑战是：在用户触发搜索后，应该更新两个不同的 div：包含表格的 `search-results` div 和包含结果计数的 `search-count` div。如果你试图使用带有 `:update` 选项的 `observe_field`，你将有两个选择：

- 将这两个 div 包裹在一个更高级的 HTML 元素中，然后 `:update` 那个元素。
- 发出两个独立的 Ajax 请求，每个元素一个。

这两个选择都不好。在我们的简单示例中，将元素组合在一起可能很容易，但通常你可能需要更新远不止两个元素。等到你把它们都组合在一起时，你实际上是在更新整个页面，这反而违背了 Ajax 的初衷。第二个选择更糟。这两个 Ajax 请求将一个用户操作分解成了两个服务器操作。由于 Ajax 是异步的，这些操作可能成功或失败，彼此独立。或者它们可能都成功，但其中一个响应可能丢失。无论哪种方式，用户界面最终都会处于不正确的状态。更糟糕的是，由于大多数调用都成功了，这些症状将很难重现。（也就是说：它会在你的机器上工作，而在你最重要的用户的机器上失败。）

RJS 可以拯救你。使用 RJS，进行多个更新轻而易举。以下是 `better_search` 操作使用的 RJS 模板：

```
page.replace_html 'search-results', :partial=>'search_results'
page.replace_html 'search-count', :partial=>'search_count'
page.visual_effect :highlight, 'search-count'
```

之前的 `replace_html` 方法接受一个 DOM ID 和一个局部模板。Rails 然后生成 JavaScript 来将每个 DOM ID 的内容替换为渲染局部模板的结果。对 `visual_effect` 的调用会高亮显示搜索计数，以便用户知道某些内容已更改。

从控制器访问 RJS 模板的方式与任何其他模板相同。事实上，你无法从控制器代码分辨正在使用哪种模板：

```
def better_search
  @quips = Quip.find_text_like(params[:search])
  render :partial=>'search_update' if request.xhr?
end
```

除了基本的 DOM 更新，RJS 还包括用于警报、计时器、重定向和 Scriptaculous 拖放的方法。

#### 6.10 使用 Selenium 进行黑盒测试

在 Rails 应用程序中，`test/functional` 中的测试用于测试控制器。它们也在一定程度上测试视图代码，因为当调用控制器操作时会渲染视图模板。这些测试是 *白盒* 测试，因为它们可以访问（并可以测试）内部代码。



控制器和视图的工作细节。这些测试在第7章“测试”（第198页）中有详细介绍。

白盒测试的反面是黑盒测试。在黑盒测试中，测试不知道被测试程序的内部工作原理。黑盒测试通常由系统的开发人员和消费者共同进行。当以这种方式使用时，黑盒测试就是*验收测试*。验收测试，顾名思义，是衡量系统是否成功的标准。

> 验收测试

由于验收测试对实现细节一无所知，因此验收测试工具并不特定于任何语言或库。我们使用开源工具 Selenium⁷ 为 Web 应用程序构建验收测试。

使用 Selenium 测试 Rails 应用程序通常涉及三个独立的库：

- Selenium Core 是底层的 Selenium 引擎。Selenium Core 可以在大约十几个不同的浏览器平台上运行测试。
- Selenium IDE 是一个 Firefox 扩展，用于录制测试。在 Selenium IDE 中录制的测试随后可以使用 Selenium Core 在其他浏览器上运行。
- Selenium on Rails 是一个 Rails 插件，提供了一个基于 Ruby 的库来调用 Selenium。对于大规模测试，这个库比 Selenium IDE 生成的测试格式更易于使用。

要了解这些库的实际应用，请按照 Selenium 主页上的说明安装 Selenium Core 和 Selenium IDE。我们将使用 Selenium IDE 为 People 应用程序录制一个测试。

1.  安装 Selenium IDE 后，重启 Firefox。
2.  针对测试环境运行 People 应用程序：
   `RAILS_ENV=test script/server`
3.  打开 Firefox，并导航到 People 索引页面，/people。
4.  从 Firefox 的工具菜单中，选择 Selenium Recorder 以启用 Selenium 录制器。调整浏览器窗口和录制器的大小，以便两者都能看到。
5.  点击 New Person 链接以创建一个新的人。注意录制器正在录制你的操作。
6.  点击 Create 按钮以创建一个新的人。由于该人没有名字，此操作应该会失败。
7.  在浏览器窗口中选择错误消息“can't be blank”。右键单击该选择，并选择 Append Selenium Command | verifyTextPresent。
8.  输入名字和姓氏，然后再次点击 Create。
9.  选择状态消息“Person was successfully created”并附加另一个 Selenium 命令以验证此文本是否存在。
10. 切换到 Selenium Recorder，并将测试保存为 `test/selenium/people/create_person.html`。

使用 Selenium IDE 运行你的测试。IDE 顶部的 Play 按钮将开始一个测试，你可以以三种不同的速度运行：Run、Walk 或 Step。Selenium IDE 还有其他一些功能，我们在此不会明确介绍：

- 命令字段是一个弹出窗口，列出了所有（大量的）可能的 Selenium 命令。
- 日志选项卡保存来自过去测试的日志消息。
- 参考选项卡记录当前命令，并自动与你选择的任何命令同步。

在 Rails 应用程序中，运行整个测试套件的最简单方法是安装 Selenium on Rails 插件：⁸

`script/plugin install http://svn.openqa.org/svn/selenium-on-rails/selenium-on-rails/`

导航到你的 People 应用程序中的 `/selenium` URL。Selenium on Rails 插件（仅在测试模式下！）实现了这个 URL，提供了一个四面板的 UI 用于运行 Selenium 测试。你可以在下一页的图 6.1 中看到这个 UI。左上角面板显示你的测试，中间显示当前测试，右侧面板提供单步执行或运行测试的接口。底部的大面板包含你的应用程序，以便你可以在测试运行时观察它们。尝试在 Run 模式和 Step 模式下运行你的测试。在 Step 模式下，你需要点击 Continue 来执行每一步。

> 8. 我们发现破折号分隔符在 Rails 1.2 RC1 中运行不佳。将插件重命名为使用下划线（`selenium_on_rails`）可以解决此问题。

![](img/41556f46d2c2137e72c0ca35a2b6254a_194_0.png)

![](img/41556f46d2c2137e72c0ca35a2b6254a_194_1.png)

图 6.1：使用 Selenium 运行测试

如果你打开一个保存的 Selenium IDE 测试的源代码，你会看到一个带有表格的 HTML 文件。各个测试步骤被格式化为表格行，就像这个导航到 /people URL 的步骤：

```
<tr>
  <td>open</td>
  <td>/people</td>
  <td></td>
</tr>
```

Selenium on Rails 提供了一种使用 Ruby 语法的替代测试格式。如果你正在编写更复杂的测试，这会很方便。要创建一个 Selenium on Rails 测试，请使用以下生成器：

```
./script/generate selenium your_test.rsel
```

这将创建一个名为 test/selenium/your_test.rsel 的测试文件。使用 RSelenese 命令填写测试。（RSelenese 命令在 Selenium on Rails 的 RDoc 中有记录。你可以通过进入 vendor/plugins/selenium-on-rails 并执行 rake rdoc 来生成此文档。）

这是一个登录 Rails XT 应用程序的 RSelenese 测试：

```
Download code/rails_xt/test/selenium/_login.rsel

setup :fixtures=>:all
open '/account/login'
type 'login', 'quentin'
type 'password', 'test'
click 'commit'
wait_for_page_to_load 2000
```

此测试首先加载所有测试夹具，然后导航到登录页面。登录后，测试等待最多 2000 毫秒以重定向到登录后的页面。注意此测试的文件名以下划线开头。借鉴 Rails 视图的命名约定，这是一个部分测试。由于所有测试都需要登录，因此可以使用 RSelenese 命令 `include_partial` 从其他测试中调用此测试。

Selenium on Rails 还包含一个 `test:acceptance` Rake 任务。你可以使用此任务运行所有 Selenium 测试。

#### 6.11 结论

视图层是程序员、交互设计师和图形设计师交汇的地方。在 Java 世界中，视图层的构建通常基于程序员懂 Java、设计师懂 HTML 的假设。然后投入大量精力创建一个介于 Java 和 HTML/脚本世界之间的动态环境。标签库、JSTL 表达式语言和 OGNL 都渴望提供动态内容，*而无需* Java 语法的复杂性。

如果我们必须用一个短语来总结 Rails 方法的不同之处，那就是“以 Ruby 为中心的简洁性”。其愿景是每个人（包括页面设计师）都需要知道一点 Ruby，但不需要知道其他东西。由于 Ruby 是一种脚本语言，它对设计师和程序员来说都足够友好。因此，不需要标签库和自定义表达式语言这样的中介。一切都是简单的 Ruby。

两种方法都不完美。在投入大量精力将 Java “简化”为标签和表达式语言之后，我们看到程序员和设计师都在努力理解动态页面上发生了什么。如果你在动态语言与静态语言的辩论中选择了一方，那么无论你站在哪一边，这都是令人沮丧的。Java Web 层将静态的、编译的代码（Java）与动态评估的代码（标签库调用、表达式语言）混合在一起。要调试一个 Java Web 应用程序，你需要透彻理解这两个世界。

调试 Rails 应用程序也不是一件乐事。事情更简单，因为只有一种语言，但仍然存在问题。目前工具支持很少，尽管我们预计 Ruby 日益普及将推动重大工具改进。视图中的堆栈跟踪很深且难以阅读，在 Ruby 和 Java 中都是如此。

既然追踪一直渗透到视图的问题如此痛苦，我们最好确保此类问题很少发生。幸运的是，Rails 为测试提供了出色的支持，这是下一章的主题。

#### 6.12 资源

**HAML：HTML 抽象标记语言** . . . [http://unspace.ca/discover/haml/](http://unspace.ca/discover/haml/)
HAML 是 Rails 的替代模板引擎。

**Markaby Is Markup As Ruby** . . . . . . . [http://code.whytheluckystiff.net/markaby/](http://code.whytheluckystiff.net/markaby/)
Markaby 是一种纯 Ruby 方法来生成 HTML 标记。专注于便利性，并愿意使用尽可能多的惯用 Ruby 来实现。

**Rails Cache Test Plugin** . . . . . . . [http://blog.cosinux.org/pages/page-cache-test](http://blog.cosinux.org/pages/page-cache-test)
Rails Cache Test Plugin 提供断言来测试内容的缓存和缓存内容的过期。即使缓存关闭（通常在测试环境中如此），测试也能工作，因为该插件存根了与缓存相关的方法。

**Selenium** . . . . . . . . . . . . . . . . . . . . . . . . . . . [http://www.openqa.org/selenium/](http://www.openqa.org/selenium/)
Selenium 是一个 Web 应用程序的测试工具。Selenium 直接在浏览器中运行，因此适用于功能和验收测试以及浏览器兼容性测试。

**Selenium IDE** . . . . . . . . . . . . . . . . . . . . . . . [http://wiki.openqa.org/display/SIDE/Home](http://wiki.openqa.org/display/SIDE/Home)
Selenium IDE 是一个 Firefox 扩展，你可以用它来录制、执行和调试 Selenium 测试。

**Selenium on Rails** . . . . . . . . . . . . . . . . . [http://www.openqa.org/selenium-on-rails/](http://www.openqa.org/selenium-on-rails/)
Selenium on Rails 是一个 Rails 插件，为 Rails 项目提供标准的 Selenium 目录、用于调用 Selenium 测试的 Ruby 语法，以及用于验收测试的 Rake 任务。



## 第7章：测试

测试从小处着手，始于*单元测试*。单元测试是针对小代码片段（单元）的自动化测试。通过测试最小粒度的单元，你可以确保系统的基本构建模块正常工作。当然，你不必止步于此！你也可以在测试系统的更高层次时应用单元测试的许多技术。

单元测试并不能直接确保良好或有用的设计。单元测试真正确保的是*事情按预期进行*。这最终会对设计产生*间接*的积极影响。拥有良好的单元测试，你可以轻松地在后期改进代码。当你想到一个改进时，直接实施即可。单元测试会很快告诉你，你的“向前两步”是否在其他地方导致了倒退一步（或更多）。

Test::Unit 框架是 Ruby 标准库的一部分。对于熟悉 Java 的 JUnit 的人来说，Test::Unit 会看起来非常熟悉——这些框架以及其他类似的框架，通常被统称为 *XUnit 框架*。与 JUnit 类似，Test::Unit 提供了以下功能：

-   一个用于单元测试的基类，以及一组用于轻松调用特定测试或一组相关测试的命名约定
-   一组*断言*，如果遇到意外结果，它们会使测试失败（通过抛出异常）
-   生命周期方法（setup() 和 teardown()），为需要一致系统状态的测试提供保障

在本章中，我们将介绍 Test::Unit 以及 Rails 的约定、生成器和 Rake 任务如何使编写和运行测试变得轻松。我们还将介绍 Rails 添加到 Test::Unit 的自定义断言，以及 Rails 生成的三种测试类型。最后，我们将探索一些其他常用于改进 Rails 测试的工具：用于模拟对象的 FlexMock 和用于代码覆盖率的 rcov。

### 7.1 Test::Unit 入门

理解 Test::Unit 最简单的方法就是实际测试点东西，所以让我们开始吧。想象一个创建 HTML 标签的简单方法。该方法将接受两个参数：标签名称和（可选的）标签体。以下是一个快速而粗糙的 Java 实现：

```
Download code/java_xt/src/unit/Simple.java

package unit;

public class Simple {
  public static String tag(String name) {
    return tag(name, "");
  }
  public static String tag(String name, String body) {
    return "<" + name + ">" + body + "</" + name + ">";
  }
}
```

以下是 Ruby 中的类似代码：

```
Download code/rails_xt/samples/unit/simple_tag_1.rb

module Simple
  def tag(name, body='')
    "<#{name}>#{body}</#{name}>"
  end
end
```

测试这种代码的一种方法是启动 irb，使用 require() 加载文件，然后尝试一些输入：

```
irb(main):001:0> require 'simple_tag_1'
=> true
irb(main):004:0> include Simple
=> Object
irb(main):006:0> tag 'h1'
=> "<h1></h1>"
irb(main):007:0> tag 'h1', 'hello'
=> "<h1>hello</h1>"
irb(main):008:0> tag nil
=> "<>"
```

这种交互式测试很有用，它可以让你快速探索边界情况（注意 `tag nil` 的结果可能是不理想的）。

这种交互式测试的缺点是，你，程序员，必须亲自进行交互。第一次这样没问题，但我们希望能够自动化这种测试。这就是单元测试和断言的用武之地。

大多数 Java 开发人员使用 JUnit 编写单元测试。虽然 JUnit 不是 Java 本身的一部分，但它的使用非常广泛。你可以在 http://www.junit.org 下载它，或者它包含在大多数 Java IDE 和各种其他项目中。这是一个简单的 JUnit TestCase：

```
package unit;

import junit.framework.TestCase;

public class SimpleTest extends TestCase {
  public void testTag() {
    assertEquals("<h1></h1>", Simple.tag("h1"));
    assertEquals("<h1>hello</h1>", Simple.tag("h1", "hello"));
  }
}
```

JUnit 依赖于一些约定来最小化你编写测试的工作。JUnit 将 TestCase 的任何子类识别为单元测试的容器，并将任何以 test 开头的方法作为测试调用。像 assertEquals() 这样接受两个值的断言，将预期值列在前面，实际值列在后面。JUnit 测试可以在各种测试运行器中运行，包括图形界面和基于控制台的运行器（详情请查阅你的 IDE 文档或 http://www.junit.org）。

等效的 Ruby TestCase 非常相似：

```
require 'test/unit'
require 'simple_tag_1'

class SimpleTest < Test::Unit::TestCase
  include Simple
  def test_tag
    assert_equal("<h1></h1>", tag("h1"))
    assert_equal("<h1>hello</h1>", tag("h1", "hello"))
  end
end
```

Test::Unit 将 Test::Unit::TestCase 的任何子类识别为单元测试的容器，并将任何以 test 开头的方法作为测试调用。与 JUnit 类似，像 assert_equal() 这样接受两个值的断言，将预期值列在前面，实际值列在后面。你可以通过简单地将 Ruby 指向文件来运行 .rb 文件中的测试：

```
$ ruby simple_tag_1_test.rb
Loaded suite simple_tag_1_test
Started
.
Finished in 0.001918 seconds.

1 tests, 2 assertions, 0 failures, 0 errors
```

当测试失败时，你应该会得到一条描述性消息和堆栈跟踪。对于我们的 Simple 示例，期望标签名称自动转换为小写的测试应该会失败：

```
public void testTag() {
    assertEquals("<h1></h1>", Simple.tag("H1"));
}
```

以下是 JUnit 控制台的错误报告：

```
junit.framework.ComparisonFailure:
Expected:<h1>
Actual  :<H1></H1>
           at unit.FailingTest.testTag(FailingTest.java:6)
           at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
           (...more stack...)
```

以下是 Ruby 版本的失败测试：

```
require 'test/unit'
require 'simple_tag_1'

class FailingTest < Test::Unit::TestCase
  include Simple
  def test_tag
    assert_equal("<h1></h1>", tag("H1"))
  end
end
```

与 JUnit 类似，控制台输出将报告失败的方法名称、问题原因以及一些堆栈跟踪信息：

```
$ ruby failing_test.rb
(...snip...)
  1) Failure:
test_tag(FailingTest) [failing_test.rb:8]:
"<h1></h1>" expected but was
"<H1></H1>".

1 tests, 1 assertions, 1 failures, 0 errors
```

当你在当下编写测试时，你对问题的整个上下文都了然于胸。在未来某个时候，重构可能会破坏你的测试。请体谅一下可怜的 Howard，那个在不幸的一天运行测试的程序员。在此之前，他从未看过你的代码，他的脑袋里没有任何有用的上下文。你可以通过提供明确的错误消息来增加你的福报。在 JUnit 中，使用 `assertEquals()` 的另一种形式，将错误消息作为第一个参数：如果你不相信利他主义，请记住*Howard 可能就是你自己！*

```
public void testTag() {
  assertEquals("tag should lowercase element names",
              "<h1></h1>", Simple.tag("H1"));
}
```

现在，失败测试的控制台报告将包含你的错误消息。

```
junit.framework.ComparisonFailure: tag should lowercase element names
Expected:<h1>
Actual  :<H1></H1>
  at unit.SelfDocumentingTest.testTag(SelfDocumentingTest.java:7)
  (...more stack...)
```

小心！这次，Ruby 版本有个惊喜。你可以添加一个可选的错误消息，但它是*最后一个*参数，而不是第一个。这与 JUnit 不一致，但与 Ruby 风格一致：*将可选参数放在最后。*

```
class SelfDocumentingTest < Test::Unit::TestCase
  include Simple
  def test_tag
    assert_equal("<h1></h1>", tag("H1"),
                 "tag should lowercase element names")
  end
end
```

控制台输出现在将包含你明确的错误消息：

```
$ ruby self_documenting_test.rb
(...snip...)
  1) Failure:
test_tag(SelfDocumentingTest) [self_documenting_test.rb:8]:
tag should lowercase element names.
"<h1></h1>" expected but was
"<H1></H1>".
```



接下来，让我们测试当用户向 tag 传递一个 null/nil 名称时会发生什么。我们希望这会引发一个异常。Java 和 JUnit 的早期版本并未以优雅的方式处理“测试异常”，但 JUnit 4.x 使用了一个 Java 5 注解来标记预期会抛出异常的测试。以下是一个检查 `IllegalArgumentException` 的测试：

JUnit 4 与此处展示的许多示例在几个方面有所不同。我们尽可能使用旧的 JUnit 惯用法，因为我们认为它们对大多数读者来说更为熟悉。

```
@Test(expected=IllegalArgumentException.class)
public void nullTag() {
  Simple.tag(null);
}
```

在 JUnit 使用自定义注解的地方，Test::Unit 则利用了 Ruby 的块语法：

```
def test_nil_tag
  assert_raises (ArgumentError) {tag(nil)}
end
```

这个测试应该会失败，因为我们尚未按预期处理 `nil` 情况：

```
$ ruby simple_tag_1_test_2.rb
Loaded suite simple_tag_1_test_2
Started
F.
Finished in 0.025861 seconds.

   1) Failure:
test_nil_tag(SimpleTest) [simple_tag_1_test_2.rb:11]:
<ArgumentError> exception expected but none was thrown.

2 tests, 3 assertions, 1 failures, 0 errors
```

现在我们可以修复 tag 实现以拒绝 `nil`：

```
module Simple
  def tag(name, body='')
    raise ArgumentError, "Must specify tag" unless name
    "<#{name}>#{body}</#{name}>"
  end
end
```

编写了这些单元测试后，tag 方法可能看起来仍然不太好。也许你会想看到一个能处理属性、进行更多参数验证，或巧妙利用块以允许嵌套调用 `tag()` 的 `tag()` 方法。有了好的单元测试，进行试探性的改进就很容易了。如果你的“改进”破坏了其他地方的代码，你会立即知道，并且能够撤销回一个良好的状态：

### 断言

断言是单元测试的支柱。断言声称某个条件应该成立。这个条件可能是两个对象应该相等，也可能是两个对象应该*不*相等，或者可能是各种更复杂的条件之一。当断言按预期工作时，什么也不会发生。当断言未能工作时，关于失败的信息会被大声报告出来。如果你在图形用户界面环境中，预期会看到一个红色条或一个弹出窗口，并可访问更详细的信息。如果你在控制台环境中，预期会看到一个错误消息和一个堆栈跟踪。

JUnit 和 Test::Unit 都提供了多种类型的断言。以下是几个需要记住的关键点：

- 相等（Equality）不等同于相同（identity）。使用 `assert_equal()` 测试相等，使用 `assert_same()` 测试相同。
- **false** 不等同于 **nil**（尽管在布尔上下文中 **nil** 的行为与 **false** 相同）。使用 `assert_nil()` 和 `assert_not_nil()` 来处理 **nil**。
- 零（0）在布尔上下文中评估为 **true**。不要编写强迫任何人记住这一点的代码。
- Ruby 使用 `raise` 抛出异常，因此你需要使用 `assert_raises` 来测试异常。不要错误地调用 `assert_throws` 方法！`assert_throws` 用于测试 Ruby 的 `throw`/`catch`，后者（尽管名称如此）并不用于异常。

你可以编写自己的断言，因为它们只是方法调用。通常，你的断言会通过调用一个或多个内置断言来断言更复杂的、特定领域的条件。

### 生命周期方法

通常，多个测试依赖于一个共同的设置。例如，如果你在测试数据对象，那么你所有的测试可能都依赖于一个共同的数据库连接。在每个测试中重复这段代码是浪费的，因此单元测试框架提供了生命周期回调方法。

JUnit 定义了 `setUp()` 和 `tearDown()` 方法，它们在每个测试之前和之后自动调用。类似地，Test::Unit 定义了 `setup()` 和 `teardown()` 方法。要看到它们的实际应用，请考虑这个来自 Rails 代码库的真实示例：ActiveRecord 的单元测试需要测试线程数据库连接。

ActiveRecord 连接的“线程特性”涉及一些全局的设置和清理。因此，任何对线程连接的测试都必须在将 ActiveRecord 置于线程状态的代码之后进行。

```
Download code/rails/activerecord/test/threaded_connections_test.rb
```

```
def setup
  @connection = ActiveRecord::Base.remove_connection
  @connections = []
  @allow_concurrency = ActiveRecord::Base.allow_concurrency
end
```

请注意，一些原始的、测试前的全局变量被保存到了变量中（@connection 和 @allow_concurrency）。这些值在测试完成后被重置：

```
Download code/rails/activerecord/test/threaded_connections_test.rb
```

```
def teardown
  # clear the connection cache
  ActiveRecord::Base.send(:clear_all_cached_connections!)
  # set allow_concurrency to saved value
  ActiveRecord::Base.allow_concurrency = @allow_concurrency
  # reestablish old connection
  ActiveRecord::Base.establish_connection(@connection)
end
```

你可能会发现 `setup()` 对于避免类似启动状态的重复代码非常有用。由于 Ruby 是垃圾回收的，`teardown()` 使用较少，通常用于清理应用程序范围的设置。

为了说明它们的相对使用频率，以下是来自 Rails 的一些简单统计数据：

```
$ ruby rails_stats.rb
631 .rb files
212 test classes
126 test setup methods
20 test teardown methods
```

生成这些统计数据的程序相当简单。它使用 Ruby 的 `Dir.glob` 循环遍历文件，并使用正则表达式匹配来“估算” `setup()` 和 `teardown()` 的相对使用情况：

```
Download code/rails_xt/samples/rails_stats.rb

base ||= "../../rails" # set for your own ends
files = tests = setups = teardowns = 0
Dir.glob("#{base}/**/*.rb").each do |f|
  files += 1
  File.open(f) do |file|
    file.each do |line|
      tests += 1 if /< Test::Unit::TestCase/=~line
      teardowns += 1 if /def teardown/=~line
      setups += 1 if /def setup/=~line
    end
  end
end

puts "#{files} .rb files"
puts "#{tests} test classes"
puts "#{setups} test setup methods"
puts "#{teardowns} test teardown methods"
```

#### 7.2 Rails 测试惯例

历史上，Java 框架并未对测试强加目录结构或命名约定。这种灵活性意味着每个项目往往都略有不同。在接触一个新项目时，你通常需要查阅 Ant 的 `build.xml` 文件来了解项目结构。一些程序员发现这种灵活性弊大于利，现在使用 Apache Maven ([http://maven.apache.org/](http://maven.apache.org/)) 来在项目间强加一个通用结构。

Rails 项目具有标准的布局和命名约定。因此，大多数 Rails 项目看起来与大多数其他 Rails 项目非常相似。例如，应用程序代码位于 `app` 目录中，而相应的测试代码位于 `test` 目录中。这种约定使得阅读和理解不熟悉的项目变得容易。

Rails 的命名约定通过各种生成器来实例化。当你调用 `script/generate` 时，Rails 会创建测试类的存根版本，以及它们运行所需的环境。Rails 最初支持两种测试：用于模型类的单元测试和用于控制器类的功能测试。从 Rails 1.1 开始，你还可以生成第三种称为*集成测试*的测试，它可以测试跨多个控制器和模型类的扩展用户交互。

以下各节将更详细地描述这三种测试。与本书的大部分内容不同，本章不包括用于比较的 Java 代码，因为目前没有广泛使用的等效 Java 框架。

### 单元测试

让我们从测试一个 Rails 模型类开始。我们已经清理了以下 `script/generate` 的输出，仅显示为 Person 模型创建的新文件：

```
script/generate model Person
    create  app/models/person.rb
    create  test/unit/person_test.rb
    create  test/fixtures/people.yml
    create  db/migrate/002_create_people.rb
```

文件 `app/models/person.rb` 和 `db/migrate/002_create_people.rb` 涉及 ActiveRecord 模型类本身，在第 4 章 *使用 ActiveRecord 访问数据*（第 96 页）中有详细介绍。这里我们关注的是 test 目录中的文件。Person 类的单元测试是文件 `test/unit/person_test.rb`，它最初看起来像这样：

```
require File.dirname(__FILE__) + '/../test_helper'

class PersonTest < Test::Unit::TestCase
  fixtures :people

  # Replace this with your real tests.
  def test_truth
    assert true
  end
end
```

第一行（在路径处理之后）引入了文件 `test/test_helper.rb`。文件 `test/test_helper.rb` 会随任何新的 Rails 应用程序自动创建，并提供三个有用的东西：

- 一个为你测试准备好的现成环境，包括你可能需要的一切：环境设置、一个活动的数据库连接、对模型类的访问、Test::Unit，以及 Rails 自己对 Test::Unit 的扩展。
- 访问夹具（fixtures），即你的测试的样本数据。我们稍后会更多地讨论这个。
- 你可能选择编写的任何应用程序范围的测试辅助方法或断言。

PersonTest 的其余部分是一个空的单元测试，等待并希望你的良知能引导你编写一些测试，除了



##### 乔问...

##### Rails中的夹具配置容易吗？

我们不会骗你。配置夹具是个麻烦事，无论你使用什么语言或工具。但在Rails中，这件事倒也有一线希望。YAML比XML更简单易用，也更简洁。引入ERb模板步骤后，当配置任务变得繁琐时，我们可以跳出来使用一门真正的编程语言（Ruby）。

有一个小细节——那行`fixtures :people`。这行代码使得夹具数据可供你的测试使用。其工作原理如下...

Rails的夹具系统会查找与`:people`对应但位于`test/fixtures`目录下的夹具文件。这导致了一个名为`test/fixtures/people.yml`的文件，也就是`script/generate`最初创建的另一个文件。`people.yml`的初始版本如下所示：

```
##### Read about fixtures at http://ar.rubyonrails.org/classes/Fixtures.html
first:
  id: 1
another:
  id: 2
```

此文件采用YAML格式，其详细内容在第9.3节 *YAML与XML比较*（第261页）中有所介绍。Rails使用最左侧（无缩进）的项来命名Person对象：`first`和`another`。Rails使用每个项下缩进的名称/值对来初始化可供你测试使用的模型对象。你可以（并且应该）根据需要添加名称/值对，为你的测试创建合理的对象。这是一个更完整的`people`夹具版本：

```
first:
  id: 1
  first_name: Stuart
  last_name: Halloway
another:
  id: 2
  first_name: Justin
  last_name: Gehtland
```

要在测试中使用夹具，请调用一个以模型类复数形式命名的方法。因此，`:first`这个人物可以通过`people(:first)`来获取。然后你可以在测试期间根据需要使用这个对象：

```
Download code/rails_xf/test/unit/person_test.rb

def test_find_by_first_name
    assert_equal people(:first),
                 Person.find_by_first_name('Stuart')
end
```

Rails在将夹具对象注入数据库方面非常聪明。在测试期间，Rails使用一个专门的测试数据库，因此单元测试不会破坏你的开发（或生产！）数据。由于夹具提供了可靠的初始设置，你会发现你的模型测试很少需要实现`setup()`方法。

### 管理你的夹具数据

不幸的是，夹具编辑通常会变得更加复杂、重复且容易出错。这是一个即将崩溃的quip夹具示例：

```
quip_1:
    id: 1
    author_id: 1
    text: This is quip 1
quip_2:
    id: 2
    author_id: 1
    text: This is quip 1
##### 48 more...
```

幸运的是，Rails为这种重复提供了一个优雅的解决方案。在将夹具交给YAML解析器之前，Rails会将文件作为嵌入式Ruby（ERb）模板进行处理。ERb是Ruby的模板语言，这意味着你可以在模板中穿插Ruby代码。¹ 借助ERb，`quips`夹具变成了这样：

```
Download code/rails_xf/test/fixtures/quips.yml

<% (1..50).each do |i| %>
quip_<%= i %>:
    id: <%= i %>
    author_id: <%= 1+(i%2) %>
    text: This is quip <%= i %>
<% end %>
```

> 1. ERb也在Rails视图中使用；更多ERb示例请参见第6章 *使用ActionView渲染输出*（第167页）。

验证quips是否正确加载非常容易。你可以使用Rake任务加载所有夹具，然后使用`script/console`进行查看：

```
$ rake db:fixtures:load
(in /Users/stuart/FR_RAILS4JAVA/Book/code/rails_xt)
$ script/console
Loading development environment.
>> Quip.count
=> 50
```

### 功能测试

既然你已经看到了模型测试的实际应用，让我们来看看如何测试Rails控制器。

```
$ script/generate controller People
      create  app/views/people
      create  app/controllers/people_controller.rb
      create  test/functional/people_controller_test.rb
      create  app/helpers/people_helper.rb
```

文件`app/controllers/people_controller.rb`就是控制器本身，其详细内容在第5章 *使用ActionController协调活动*（第133页）中有所介绍。`app/views/people`和`app/helpers/people_helper.rb`都是视图代码，在第6章 *使用ActionView渲染输出*（第167页）中有所涵盖。那么剩下的就是功能测试文件`test/functional/people_controller_test.rb`，它最初看起来是这样的：

```
require File.dirname(__FILE__) + '/../test_helper'
require 'people_controller'

##### Re-raise errors caught by the controller.
class PeopleController; def rescue_action(e) raise e end; end

class PeopleControllerTest < Test::Unit::TestCase
  def setup
    @controller = PeopleController.new
    @request    = ActionController::TestRequest.new
    @response   = ActionController::TestResponse.new
  end

  # Replace this with your real tests.
  def test_truth
    assert true
  end
end
```

如你所见，Rails中的功能测试不过是针对控制器的单元测试。这里的大部分代码与模型测试用例相似，但有两个值得注意的区别：

-   控制器测试会重新打开控制器以重新定义`rescue_action()`。在生产代码中，`rescue_action()`处理未处理异常的报告和日志记录。但在测试代码中，我们只希望异常能够冒泡并触发测试失败。这是开放类有用性的一个好例子，在第3.1节 *扩展核心类*（第72页）中有所讨论。
-   控制器测试有一个`setup()`方法，用于建立一个`@controller`，以及一个`@request`和一个`@response`，可用于模拟与HTTP请求的交互。

### 使用Rake进行测试自动化

在本节前面的例子中，我们从单个`.rb`文件运行测试。Rails应用程序还包含Rake任务，用于自动化运行一组测试。（Rake是一个类似于Ant的自动化工具，在第8章 *自动化开发过程*（第233页）中有全面介绍。）以下是你如何使用`test:units` Rake任务运行所有模型测试的方法：

```
$ rake test:units
(in /Users/stuart/FR_RAILS4JAVA/Book/code/rails_xt)
/opt/local/bin/ruby -Ilib:test \
"/opt/local/lib/ruby/gems/1.8/gems/rake-0.7.1/lib/rake/rake_test_loader.rb" \
"test/unit/person_test.rb" "test/unit/quip_test.rb"
Started
..
Finished in 0.315247 seconds.

2 tests, 2 assertions, 0 failures, 0 errors
```

`test:units`任务是几个标准测试任务之一，所有这些任务在下页的图7.1中进行了总结。

此时，可能会有人争辩说你已经拥有了测试Rails应用程序所需的一切。你有一个测试框架（Test::Unit）、一个自动化工具（rake）以及一个建立简单、易记命名约定的代码生成器（`script/generate`）。大多数Web应用程序框架甚至做不到这么多，但Rails走得更远。在第7.3节 *Rails对Test::Unit的扩展*中，你将看到Rails提供了对Test::Unit的扩展以及一个生成器（`script/generate scaffold`）来向你展示如何使用它们。

> 2. 像`TestRequest`和`TestResponse`这样的“桩”类是鸭子类型益处的一个好例子，在第3.7节 *鸭子类型*（第89页）中有所讨论。

##### 图7.1：Rails测试任务

| 测试任务 | 用法 |
|---|---|
| default | 运行单元测试和功能测试 |
| test | 运行单元测试和功能测试 |
| test:functionals | 运行所有功能（控制器）测试 |
| test:integration | 运行所有集成测试（可以跨多个控制器进行多个会话的控制器测试） |
| test:plugins | 测试此Rails应用程序使用的第三方插件 |
| test:recent | 运行过去十分钟内更改文件的测试 |
| test:uncommitted | 运行尚未提交到源代码控制的文件的测试 |
| test:units | 运行所有单元测试 |

#### 7.3 Rails对Test::Unit的扩展

开始使用Rails对Test::Unit的扩展最简单的方法是查看Rails脚手架附带的免费测试：

```
$ script/generate scaffold Person
```

大部分脚手架代码在第1.2节 *十五分钟Rails应用*（第21页）中进行了探讨。这里，我们将重点关注一个生成的文件，即功能测试`test/functional/people_controller_test.rb`。我们将逐行拆解`PeopleControllerTest`类。首先，测试包含了夹具：

```
Download code/rails_xt/test/functional/people_controller_test.rb
```

```
fixtures :people, :users
```

脚手架生成器假设`PeopleController`处理people，并相应地设置了夹具。除了最微不足道的应用程序外，所有应用程序都会发现控制器有时会与多个模型类交互。当这种情况发生时，只需在fixtures行中添加更多其他模型即可。例如：

```
fixtures :people, :widgets, :thingamabobs, :sheep
```



接下来是setup方法：

```ruby
def setup
  @controller = PeopleController.new
  @request    = ActionController::TestRequest.new
  @response   = ActionController::TestResponse.new
end
```

几乎所有功能测试都模拟一个（或多个）HTTP请求/响应周期。因此，每次测试都会实例化`@request`和`@response`变量。

现在进行一个真实的测试。脚手架生成了一个索引页面，它只是渲染模型内容的列表视图。这是索引页面的测试代码：

```ruby
def test_index
  get :index
  assert_response :success
  assert_template 'list'
end
```

首先，`get()`方法模拟对控制器发起的HTTP GET请求。这里看到的单参数版本指定了一个Rails动作名。然后，Rails断言`assert_response :success`断言响应是成功的，即HTTP状态码200。Rails断言`assert_template 'list'`断言响应是从`list`模板渲染的。

作为Java程序员，我们很自然地会问：“对象在哪里？”也许`test_index()`应该更像下面的代码，使用显式对象：

```ruby
##### 假设的，使用显式对象的版本
@controller.get :index
assert_equal :success, @response.status
assert_equal 'list', @response.template
```

前面两个示例在功能上是等效的。区别在于风格。在Java中，我们倾向于让对象显式化。在Ruby中，尤其是在Rails中，我们倾向于在可能的情况下让“显而易见”的事情保持隐含。试着大声朗读两个版本，以更好地感受它们的区别。接下来，脚手架测试`list`动作：

```ruby
def test_list
  get :list
  assert_response :success
  assert_template 'list'
  assert_not_nil assigns(:people)
end
```

大部分代码从`test_index()`中已经熟悉。新颖的部分在下面：

```ruby
assert_not_nil assigns(:people)
```

`assigns`变量是特殊的。如果你在控制器中创建了一个实例变量，那个变量会神奇地在视图模板中可用。这个魔法其实很简单：Rails使用反射将控制器变量复制到一个集合中，然后将该集合复制回视图实例。这个集合被命名为`assigns`，所以前面的断言可以理解为“断言控制器创建了一个名为`people`的非空变量”。

接下来，脚手架测试`show`动作：

```ruby
def test_show
  get :show, :id => 1
  assert_response :success
  assert_template 'show'
  assert_not_nil assigns(:person)
  assert assigns(:person).valid?
end
```

这个测试看起来有点不同，因为`show`方法期望显示一个特定的人。Rails的默认行为是通过向URL添加`id`来标识特定的模型实例，所以对`get()`的调用包含第二个参数来传递一个人的`id`：

```ruby
get :show, :id => 1
```

`get()`的一般形式可以处理请求的任何可能上下文：

```ruby
get(action=nil, parameters=nil, session=nil, flash=nil)
```

我们如何确定存在一个ID为1的人？查看测试固件文件`test/fixtures/people.yml`：

```
first:
  id: 1
  first_name: Stuart
  last_name: Halloway
```

`test_show()`中的另一个新奇之处是`valid?()`测试：

```ruby
assert assigns(:person).valid?
```

这仅仅是ActiveRecord的标准验证支持，在第113页的4.5节“验证数据值”中讨论过。当你向`Person`类添加验证方法时，`valid?()`的调用会自动变得更智能。

脚手架的`test_new()`没有引入任何新概念，所以我们跳过它。接下来是`test_create()`：

```ruby
def test_create
  num_people = Person.count
  post :create, :person => {}
  assert_response :redirect
  assert_redirected_to :action => 'list'
  assert_equal num_people + 1, Person.count
end
```

这引入了几个新思想。与到目前为止讨论的方法不同，create操作实际上会改变数据库。这对我们测试有几个影响。首先，测试调用`post()`而不是`get()`，因为`create()`操作不是幂等的。<sup>3</sup> 其次，我们想测试数据库以适当的方式发生了变化。以下代码行：

```ruby
num_people = Person.count
```

在`create()`操作之前捕获人数，以下代码行：

```ruby
assert_equal num_people + 1, Person.count
```

验证正好创建了一个人。（如果需要，你可以在这里执行更严格的测试，确保新人与传入的参数匹配。）

像`create()`这样的可变操作的第三个影响是，我们不应该期望得到`:success`响应。相反，成功的更新会重定向到show动作。以下几行：

```ruby
assert_response :redirect
assert_redirected_to :action => 'list'
```

验证`create()`正确重定向了。

剩余的脚手架方法（`test_edit()`、`test_update()`和`test_destroy()`）没有引入新的测试概念，不过你可能想要阅读它们以巩固你对脚手架的理解。

3. 幂等操作可以执行任意次数，除了执行一次的效果外，没有其他效果。幂等操作对代理和缓存非常友好，因为偶尔多次执行这些操作没有害处（除了浪费带宽）。幂等操作有自己的HTTP动词（GET）。

### 为什么脚手架在POST后会重定向

在POST之后重定向，使用户难以意外地提交相同的更新两次。（你可能在编写不佳的Web应用程序中看到过双重更新问题。一个症状是浏览器警告“你即将重新提交包含POST数据的URL。你确定要继续吗？”）

Rails应用程序通常不会遭受双重更新问题，因为一个相当好的解决方案（重定向）被内置到脚手架中。

#### 7.4 集成测试

集成测试在Rails 1.1中添加。你可以使用`integration_test`生成器创建一个集成测试：

```
script/generate integration_test QuipsSample
```

集成测试开始时与其他测试类似，包含TestHelper和任何必要的固件。唯一的区别是它们扩展了`ActionController::IntegrationTest`：

```ruby
require "#{File.dirname(__FILE__)}/../test_helper"

class QuipsSampleTest < ActionController::IntegrationTest
  fixtures :quips, :users, :roles, :roles_users
end
```

最简单的集成测试看起来像功能测试的替代语法：

```ruby
def test_index_redirects_to_login
  get '/quips/index'
  assert_response :redirect
  follow_redirect!
  assert_response :success
  assert_template 'account/login'
end
```

在`test_index_redirects_to_login`中，对`get`的调用接受实际的URL，而不是路由参数的哈希。这也隐式地测试了路由代码。如果你不想要那样，你总是可以传递标准的`url_for`参数。

集成测试的优势在于将低级测试原语分组为可识别的用户动作。为了演示这一点，让我们编写一个测试，演示一个假想的用户（Quentin）登录并删除一条语录。首先，我们编写测试本身：

```ruby
def test_quentin_deletes_post
  user_session(:login=>:quentin, :password=>:test) do |quentin|
    quentin.logs_in
    quentin.destroys_quip(1)
  end
end
```

这种语法的优点是它与英语非常相似：“使用凭证quentin/test，Quentin登录并删除Quip 1。”现在我们只需要让这个语法工作起来。

集成测试提供了一个`open_session`方法，它创建一个会话来表示单个用户与应用程序的交互。我们可以用`open_session`来实现我们的`user_session`：

```ruby
def user_session(credentials)
  open_session do |sess|
    sess.extend UserActions
    sess.credentials = credentials
    yield sess
  end
end
```

由`open_session`返回的`sess`对象实现了所有集成测试方法：`get`、`post`、`assert_response`、`follow_redirect!`等等。当然，它没有实现我们特定领域的`logs_in`和`deletes_quip`方法。不用担心。在`user_session`中，我们只需让`sess`扩展一个名为`UserActions`的模块，该模块提供了这些方法。

最后，我们创建私有模块`UserActions`来定义我们的特定领域方法：

```ruby
private

module UserActions
  attr_accessor :credentials
  def logs_in
    post '/account/login', credentials
    assert_response :redirect
    follow_redirect!
    assert_response :success
    assert_template 'account/index'
  end
end
```



#### 7.5 Rails 测试示例

本节展示了来自真实世界的几个单元测试：Rails 自身的测试套件。我们选择这些测试，是为了突出 Ruby 库或语言在哪些特定方面引导了那些在 Java 中显得不寻常甚至不可行的方法。

##### 测试 Inflector

`Inflector` 模块实现了 Rails 中所有巧妙的名字管理，例如单数和复数之间的转换：

```
$ script/console
Loading development environment.
>> Inflector.pluralize "robot"
=> "robots"
>> Inflector.pluralize "pony"
=> "ponies"
>> Inflector.pluralize "sheep"
=> "sheep"
```

正如你从这个例子中可以想象的那样，`Inflector` 的单元测试需要覆盖正常的复数形式，以及各种特殊规则。你可能预期单元测试会是这样的：

下载代码 /rails_xt/samples/unit/inflector_test.rb

```ruby
###### 假设的
def test_pluralize
  assert_equal "searches", Inflector.pluralize("search")
  assert_equal "switches", Inflector.pluralize("switch")
  # 等等
end
```

实际的测试代码看起来是这样的：

下载代码 /rails/activesupport/test/inflector_test.rb

```ruby
SingularToPlural.each do |singular, plural|
  define_method "test_pluralize_#{singular}" do
    assert_equal(plural, Inflector.pluralize(singular))
    assert_equal(plural.capitalize,
                Inflector.pluralize(singular.capitalize))
  end
end

SingularToPlural.each do |singular, plural|
  define_method "test_singularize_#{plural}" do
    assert_equal(singular, Inflector.singularize(plural))
    assert_equal(singular.capitalize,
                Inflector.singularize(plural.capitalize))
  end
end
```

这里的诀窍是从代码中提取数据。`Inflector` 测试并非将单数及其复数列表嵌入到代码中，而是将数据提取到 `SingularToPlural` 中。你应该能猜出 `SingularToPlural` 的类型，它是一个哈希表（Hash）：

```ruby
SingularToPlural = {
  "search"    => "searches",
  "switch"    => "switches",
  "fix"       => "fixes",
  # 还有数十个...
}
```

`SingularToPlural.each` 块调用 `define_method()` 来为 `SingularToPlural` 中的每一对值创建一个新的测试方法。`define_method()` 的工作方式几乎和 `def` 相同，不同之处在于你可以使用一个运行时的字符串值作为方法名。这种方法相比直接编码每个断言有两个优点：

-   代码是 DRY（Don't Repeat Yourself，不重复）的。如果每个断言的形式需要更改，你只需更改一行代码，而不是几十行。事实上，我们已经利用这一点，让测试在两个方向上运行：从复数到单数，以及从单数到复数。
-   `SingularToPlural` 易于阅读，因为它将意图（“这是一个单数到复数的映射表...”）与实现细节（“...我们可以用 `Test::Unit` 和 `Inflector` 来测试它”）分离开来。

使 Rails 方法成为可能的关键 Ruby 特性如下：

-   关键数据类型（如 `Hash`）的字面量语法。如果你必须通过方法调用来填充 `SingularToPlural` 对象，那么代码的可读性和 DRY 程度都会受损。
-   使用 `define_method()` 动态定义方法的能力。如果没有这个能力，你就必须在循环中*调用*测试，而不是在循环中*创建*测试。创建命名的测试更好，因为像 JUnit 和 `Test::Unit` 这样的 XUnit 框架会报告失败测试的名称。

你会如何在 Java 中测试一个 `Inflector`？会有什么不同？

##### 屏蔽警告

单元测试框架通常将输出发送到控制台。即使你使用图形化包装器（JUnit 著名的绿条/红条），你的测试在无人值守、自动化或持续集成构建中运行时也会使用控制台。

这种对控制台的使用带来了一个小问题。如果程序本身也使用控制台怎么办？你的测试输出将与程序输出混在一起。这特别烦人，因为单元测试应该能够在“没有消息就是好消息”的模式下运行——除非发生失败，否则绝对静默。你如何让你的程序闭嘴，使其输出不会干扰你那干净、绿色、无输出的测试？

在 Rails 中，当测试的设置和拆卸需要做一点“作弊”时，这个问题偶尔会出现。Rails 代码库中最常见的例子似乎是重置常量。通常，重置常量是个坏主意，并会产生警告。但在为特定测试创建沙盒时，重置常量可能正是你想要做的事情。许多 Rails 测试使用（不同版本的）名为 `Post` 的示例结构体。这不会导致任何警告，因为冲突版本的 `Post` 是在 `silence_warnings` 块内创建的：

```ruby
silence_warnings do
  Post = Struct.new("Post", :written_on, :updated_at)
end
```

`silence_warnings()` 方法在块的执行期间关闭警告。这里的块语法特别好，因为通过缩进，即使你不懂 Ruby，也能猜出 `silence` 做了什么。以下是其工作原理：

```ruby
def silence_warnings
  old_verbose, $VERBOSE = $VERBOSE, nil
  yield
ensure
  $VERBOSE = old_verbose
end
```

`silence_warnings()` 保存当前的 `$VERBOSE` 级别，将 `$VERBOSE` 设置为 nil，执行其块，然后恢复原始的 `$VERBOSE` 级别。你会发现，任何需要这种“包装器”行为的时候，块都很有用。

Java 中存在同样的惯用方法吗？某种程度上是的。另一个“包装器”行为有用的地方是在打开和关闭数据库连接时。在 Java 中，Spring 框架包装了 JDBC 调用，因此你不必管理 `finally` 块并自己显式地调用 `close()` 来关闭 JDBC 连接：

```java
//t 是一个 Spring JdbcTemplate
List l = t.query("SELECT title FROM events", new RowMapper() {
  public Object mapRow(ResultSet rs, int i) throws SQLException {
    return rs.getString("title");
  }
});
```

在 Ruby 中你会使用块的地方，在 Java 中你会看到一个单方法接口（例如，`RowMapper`），加上一个匿名内部类来实现该单一方法（例如，`mapRow()`）。语法很重要。匿名内部类的惯用法相当冗长，以至于即使在它能极大提高代码 DRY 程度的地方，也常常不被使用。Ruby 的块适用于大多数在 Java 中会使用匿名内部类的场景。

#### 7.6 使用 rcov 测量代码覆盖率

代码覆盖率衡量了代码被测试覆盖的程度。代码覆盖率自 1960 年代就已存在。在 Java 世界中，代码覆盖率由开源工具（如 Cobertura⁵）和商业产品（包括 Clover）⁶ 提供。在 Ruby 世界中，你可以使用开源的 rcov⁷ 进行代码覆盖率分析。rcov 可以作为 gem 获取，你可以通过以下方式安装：

```
gem install rcov
```

测量代码覆盖率所需的插桩可能使你的测试运行变慢——变得非常慢。为了抵消这一点，rcov 包含一个本机扩展，使 rcov 运行速度提高 100 倍以上。你绝对应该构建这些扩展。安装 rcov 后，进入你的 gems 目录中 rcov 安装的位置，并运行以下命令：

```
ruby setup.rb
```

安装后，rcov 可以作为 Rake 任务和命令行工具 `rcov` 使用。我们将演示 Rake 任务版本。在 People 示例应用程序中，有一个覆盖率任务：

下载代码 /people/lib/tasks/rcov.rake

```ruby
namespace 'rcov' do
  begin
    require 'rcov/rcovtask'
    Rcov::RcovTask.new do |t|
      t.name = 'test'
      t.libs << "test"
      t.test_files = FileList['test/**/*test.rb']
      t.verbose = true
      t.rcov_opts = ['-x', '^lib,^config/boot']
    end
  rescue LoadError
    # 忽略缺失的 rcov
  end
end
```



### 7.7 使用模拟对象测试交互

到目前为止，本章中的示例都集中在测试对象状态上。大多数测试都是这样编写的：

1.  创建要测试的对象。
2.  调用该对象的方法。
3.  断言该对象的状态是有效的。

当你想要测试的对象与其他对象存在复杂关系时，这种测试方法可能会导致问题。想象以下场景：

1.  创建你想要测试的对象 A。
2.  调用 A 的一些方法。这些方法会调用对象 B 和 C 上的其他方法。
3.  断言 A、B 和 C 都处于有效状态。

糟糕。现在我们对 A 的测试依赖于 B 和 C 的实现细节。理想情况下，我们希望独立测试 A。这个困境的解决方案是*模拟对象*。模拟对象执行两项任务。首先，它替换了一个我们不感兴趣测试的对象。其次，它记录了对该对象的调用。之后，我们可以验证是否进行了正确的调用以及顺序是否正确。我们不是在测试状态，而是在测试交互。之前的场景变成了这样：

1.  创建你想要测试的对象 A。
2.  为 B 和 C 创建模拟对象。
3.  设置你对 B 和 C 应如何被使用的*期望*。
4.  调用 A 的一些方法。这些方法会调用（模拟的！）对象 B 和 C 上的其他方法。
5.  断言 A 处于有效状态。
6.  *验证*模拟对象。验证会将你的期望与对 B 和 C 实际进行的调用进行比较，如果它们不匹配，则测试失败。

模拟对象

期望

验证

为了了解模拟对象在实践中的用处，考虑一下你将如何为 Struts 示例应用程序中的管理器层编写测试。诸如 `PersonManager` 之类的类将其大部分工作委托给 DAO 层的实例，例如 `PersonDao`。要测试 `PersonManager`，我们需要创建一个 `PersonDao` 的模拟实例。然后我们可以对该模拟设置期望，调用 `PersonManager` 的一些方法，并验证 `PersonDao` 是否按预期使用。

由于 Java SDK 不包含模拟对象支持，第一步是选择一个第三方框架。我们将使用 jMock，一个流行的开源库：

```
Download code/appfuse_people/test/service/com/relevancellc/people/service/PersonManagerTest.java

import org.jmock.Mock;
```

我们在测试设置中实例化对象：

```
protected void setUp()
    throws Exception {
    super.setUp();
    personDao = new Mock(PersonDao.class);
    personManager.setPersonDao((PersonDao) personDao.proxy());
}
```

接下来，我们编写测试：

```
public void testGetPeople()
    throws Exception {
    List results = new ArrayList();
    person = new Person();
    results.add(person);
    personDao.expects(once()).method("getPeople")
        .will(returnValue(results));
    List people = personManager.getPeople(null);
    assertTrue(people.size() == 1);
    personDao.verify();
}
```

在第 6 行，我们为 `personDao` 设置了期望。`getPeople` 方法应被调用一次，返回一个 `Person` 对象列表。注意 API 调用读起来几乎像英语。接下来，我们调用 `personManager`。最后，在第 10 行，我们验证 `personManager` 按预期行为。在这种情况下，我们根本没有测试任何状态；我们只是测试 `personManager` 是否按预期与 `personDao` 交互。

⁸ [http://www.jmock.org/](http://www.jmock.org/)

与 Java 一样，Ruby 也不附带模拟对象库。我们将使用 FlexMock。你可以通过 RubyGems 安装 FlexMock：

```
gem install flexmock
```

为了使 FlexMock 对 Rails 应用程序中的所有测试可用，需要在 `test_helper.rb` 中引入它：

```
require 'flexmock'
```

现在来看一个测试。Rails XT 示例应用程序没有管理器层，因此我们将在控制器层引入一个新功能。用户应该能够根据自己的偏好过滤名言，而不仅仅是访问所有名言。我们的应用程序将在会话中存储用户偏好，并使用第三方 API 来过滤内容。第三方 API 将通过控制器上的 `@filter_service` 实例实现。

可以通过独立的类调用 FlexMock API。然而，更简单的方法是直接开始我们的测试用例，包含 `FlexMock::TestCase`：

```
include FlexMock::TestCase
```

添加 `FlexMock::TestCase` 为我们提供了创建模拟的辅助方法，并在拆卸过程中自动验证模拟。

`QuipsController` 应该提供一个新方法 `list_with_user_filter`。此方法应返回所有名言，减去被 `FilterService` 拒绝的任何名言。以下是测试：

```
def test_list_with_user_filter
  filter = flexmock("filter")
  filter.should_expect do |m|
    m.filter(Array,nil).returns([quips(:quip_1)])
  end
  @controller.instance_variable_set('@filter_service', filter)
  get :list_with_user_filter
  assert_equal [quips(:quip_1)], assigns(:quips)
  assert_response :success
  assert_template 'list_with_user_filter'
end
```

> ⁹ http://onestepback.org/software/flexmock/

### C0 代码覆盖率信息

生成于 2006年10月22日 星期日 18:50:24 PDT，使用 [rcov 0.7.0](http://eigenclass.org/wiki/rcov)

| 名称 | 总行数 | 代码行数 | 总覆盖率 | 代码覆盖率 |
|---|---|---|---|---|
| 总计 | 418 | 243 | 98.6% | 97.5% |
| app/controllers/account_controller.rb | 45 | 37 | 100.0% | 100.0% |
| app/controllers/application.rb | 11 | 5 | 100.0% | 100.0% |
| app/controllers/people_controller.rb | 58 | 43 | 100.0% | 100.0% |
| app/controllers/quips_controller.rb | 83 | 56 | 92.8% | 89.3% |
| app/helpers/account_helper.rb | 2 | 2 | 100.0% | 100.0% |
| app/helpers/application_helper.rb | 3 | 2 | 100.0% | 100.0% |
| app/helpers/people_helper.rb | 2 | 2 | 100.0% | 100.0% |
| app/helpers/quips_helper.rb | 2 | 2 | 100.0% | 100.0% |
| app/models/celestial_body.rb | 2 | 2 | 100.0% | 100.0% |
| app/models/person.rb | 38 | 19 | 100.0% | 100.0% |
| app/models/quip.rb | 13 | 9 | 100.0% | 100.0% |
| app/models/role.rb | 8 | 4 | 100.0% | 100.0% |
| app/models/user.rb | 73 | 50 | 100.0% | 100.0% |
| config/environment.rb | 56 | 6 | 100.0% | 100.0% |
| config/routes.rb | 22 | 4 | 100.0% | 100.0% |

图 7.2：一份 rcov 报告表明需要编写测试

在第 7 行，`test_files` 访问器指定了要运行的测试。运行测试时，rcov 将生成一份报告，显示哪些行被覆盖。rcov 会自动从报告中排除某些文件（大概你对 Ruby 标准库或测试本身的代码覆盖率不感兴趣）。我们希望排除更多文件，因此在第 9 行，`rcov_opts` 访问器排除了 `lib` 和 `config/boot`。`rescue LoadError` 保护了没有安装 rcov 的用户（Rails 的默认行为是在读取任务时遇到未捕获的异常会导致 Rake 崩溃）。

任务就位后，`rake rcov:test` 将生成一组 HTML 报告，索引页位于 `coverage/index.html`。在开发 Rails XT 应用程序期间，覆盖率索引页曾如图 7.2 所示。

这些数字看起来相当不错——似乎大部分行都被测试了。但 `QuipsController` 有一些未覆盖的行。点击文件名会显示覆盖的行（暗绿色）和未覆盖的行（红色）。有问题的行如图 7.3 所示，在下一页。啊哈！有人编写了 Ajax 示例（`search` 和 `better_search`）却

![一份带有颜色编码的 rcov 文件报告](img/41556f46d2c2137e72c0ca35a2b6254a_223_0.png)

图 7.3：一份带有颜色编码的 rcov 文件报告

没有编写任何测试。添加了适当的测试后，另一次 rcov 运行显示所有行都已覆盖。

我们发现代码覆盖率是整体测试策略的重要组成部分，但脱离上下文，原始百分比毫无意义。几个因素可能会人为地产生高（或低）的覆盖率百分比：

-   编写方法的方法（如 `attr_accessor`）会生成没有任何相应源代码行的代码。由于 rcov 是面向行的，这些方法是不可见的。
-   面向行的覆盖率也会遗漏其他内容。如果一个方法组合了多个布尔表达式然后进行分支，简单的行覆盖率并不能保证所有表达式都被测试。
-   选择包含（和排除）在报告中的文件可能会用无关的噪音淹没重要数据。

与其执着于绝对数字，比较跨库或跨时间的覆盖率数字更有用。如果某些模块的覆盖率始终低于其他模块，这是为什么？可能有充分的理由，并且最好记录下来。如果某个特定模块的覆盖率随时间推移而上升或下降，这是否表明测试质量发生了实际变化，还是其他因素的产物？覆盖特别好的用途是估算与变更请求相关的风险。如果代码覆盖率非常高，那么该代码的工作估算可能会更可靠。

我们还发现代码覆盖率测试有附带好处。rcov 倾向于以不同于 Rake 的顺序运行测试。由于测试应该是独立的，以不同的顺序运行应该无关紧要。但我们的经验是，无意的依赖往往会悄悄产生，rcov 通常能发现这些依赖。我们认识的一个团队将此发挥到了极致，向 Rake 添加了一个随机化器，使每次运行测试的顺序都不同。



在第2行，`flexmock` 方法创建了一个模拟对象。其参数是一个名称，将用于错误消息中。在Java版本中，模拟对象必须具有特定的接口，这样jMock才能知道该模拟哪些方法。由于Ruby是动态类型的，我们无需为模拟对象指定任何特定的模块或类。

在第3行，我们为模拟对象设置了期望行为。FlexMock利用Ruby的代码块，通过一个记录器对象来设置期望。在第4行，代码块参数`m`是一个记录器。我们不必写成`m.should_expect.filter`，而可以直接写成`m.filter`；`should_expect`是隐式的。FlexMock的参数匹配利用了Ruby的case相等操作符（`===`）。因此，传递给`filter`的第一个参数必须是`Array`的一个实例。这个数组将是`Quip.find(:all)`的结果，我们也可以选择通过在测试中实例化整个集合来精确匹配它。第二个参数`nil`匹配用户的过滤偏好，初始值为`nil`。

在第6行，我们将控制器的`@filter_service`设置为我们模拟的过滤器。通过调用`instance_variable_set`，我们避免了要求控制器为`@filter_service`提供setter方法。方法末尾没有调用`verify`；FlexMock模拟对象会在测试结束时自动进行验证。

Ruby的代码块和case相等使得定义灵活的参数匹配变得容易。假设我们想要验证传递给`@filter_service`的所有quip都没有非空的`text`。FlexMock可以通过`FlexMock.on`来处理这种情况：

```
matcher = FlexMock.on {|args| Array === args && args.all? {|a| a.text}}
filter.should_expect do |m|
  m.filter(matcher, nil).returns([quips(:quip_1)])
end
```

前面的测试展示了模拟对象的另一个优势。模拟对象允许你测试与尚不存在的代码进行交互。在测试`QuipsController`时，我们从未创建真正的过滤服务。在撰写本文时，*确实没有真正的过滤服务*。这种解耦使得开发团队可以在不等待每个对象完成实现的情况下，同时开发相关的子系统。

本节中的模拟对象替换了非被测试对象，并验证这些对象是否以适当的方式被调用。有时你想替换非被测试对象，但并不关心它们如何被调用。模拟对象的这个子功能由存根对象提供。

#### 7.8 使用存根对象减少依赖

编写依赖于其他类的脆弱测试实在太容易了。想想你将如何测试这个简单的控制器方法：

```
Download code/people/app/controllers/people_controller.rb
def create
  @person = Person.new(params[:person])
  if @person.save
    flash[:notice] = 'Person was successfully created.'
    redirect_to :action => 'list'
  else
    render :action => 'new'
  end
end
```

要测试代码的两个分支，你需要一个有效的`Person`和一个无效的`Person`。问题在于，你本应该测试`PersonController`，而不是`Person`。如果你为真实的`Person`类选择有效和无效的参数，你就引入了对`Person`的依赖。这是一个维护上的麻烦。当你更改`Person`时，你会破坏`PersonTest`（这没问题），但你也会破坏`PersonControllerTest`（这可糟了）。

为了避免这个问题，我们可以测试一个`Person`的存根版本。存根用我们本地定义的行为替换了`Person`，打破了外部依赖。这听起来可能与前面的模拟对象类似，确实如此。事实上，我们将使用相同的库（FlexMock）来实现存根。下面是一个基于存根的测试，用于创建`Person`：

```
Download code/people/test/functional/people_controller_test.rb
def test_create_succeeds
  flexstub(Person).should_receive(:new).and_return {
    flexmock('person') do |m|
      m.should_receive(:save).and_return(true)
    end
  }
  post :create
  assert_response :redirect
  assert_redirected_to :action => 'list'
end
```

在第2行，`flexstub`临时修改了`Person`的行为。在此测试的剩余部分中，对`Person.new`的调用将执行这段代码块，而不是原来的行为。在第3行，我们模拟了一个`Person`实例，在第4行我们让`save`总是返回成功。无论真实的`Person`类如何工作，这个测试方法都将测试控制器如何处理成功的`Person`创建。

测试失败的情况要复杂一些，因为失败的情况会将`Person`实例传递给`new.rhtml`。模板期望`Person`实现各种访问器，并返回一个可用的`errors`属性。这需要另一个模拟对象来处理`errors`集合，加上`should_ignore_missing`调用使模拟对象更宽容：

```
Download code/people/test/functional/people_controller_test.rb
def test_create_fails
  flexstub(Person).should_receive(:new).and_return {
    errs = flexmock('errs') do |m|
      m.should_ignore_missing
    end
    inst = flexmock('person') do |m|
      m.should_ignore_missing
      m.should_receive(:errors).and_return(errs)
      m.should_receive(:save).and_return(false)
    end
  }
  post :create
  assert_response :success
  assert_template 'new'
end
```

对于小项目来说，设置存根可能看起来有些小题大做，但随着项目的增长，它可能会成为救命稻草。当第一次重构引发一连串依赖问题并破坏了500个测试时，你就会希望自己当初使用了存根。

#### 7.9 高级考量

既然你已经了解了Rails中单元测试的基础知识，以下是一些更高级的问题需要考虑：

##### 命名约定被认为是有害的？

使用命名约定——比如为所有单元测试添加“test”前缀——让一些人感到困扰。较新版本的JUnit允许使用Java 5的注解来标记测试。例如，允许这样写：

```
@Test public void tag()
```

而不是这样：

```
public void testTag()
```

相比之下，Ruby没有注解。由于其对象模型非常灵活，通常可以通过类方法实现类似注解的结果。但Ruby社区中没人在意。据我们所知，目前还没有人觉得有必要提供一种避免使用命名约定的自动化测试解决方案。

##### 一种方案并非普适

并非所有Java世界的人都使用JUnit。TestNG¹⁰也很流行。TestNG针对JUnit在测试设置、拆卸以及与自动化集成方面的一系列限制提出了改进。Test::Unit中的类似限制并未/不会促使任何人去编写一个新的库。Ruby足够灵活，Test::Unit的问题很可能会以临时的方式解决。

##### 行为驱动开发

在Ruby世界中，Test::Unit的一个可能的竞争者是RSpec。¹¹ RSpec是一个用于编写可执行程序行为规范的框架。在实现上，可执行规范可能与单元测试没有太大区别。但相关的心态是不同的，并且RSpec中使用的术语可能会促进更好的项目自动化。Java在这方面先行一步；RSpec受到了JBehave¹²的启发。

本章讨论的自动化测试功能提供了一种动态且积极的方式来验证你的应用代码是否正常工作。像Ruby这样的动态语言特别适合编写自动化测试，因为创建各种不同的测试环境很容易。这是幸运的，因为Rails应用需要良好的测试——没有编译器来捕获简单的错误。

一旦你编写了好的测试，下一个明显的步骤就是将其自动化调用纳入定期循环。下一章，第8章，*自动化开发过程*（第233页），将解释如何使用Rake来自动化你的测试以及与软件开发和部署相关的所有其他重复性任务。

#### 7.10 资源

- **Rails测试指南 . . . . http://manuals.rubyonrails.com/read/book/5** Ruby on Rails的测试手册相当全面，包含了一些此处未涵盖的内容，如ActionMailer的测试。
- 10. http://testng.org
- 11. http://rspec.rubyforge.org/
- 12. http://jbehave.codehaus.org/



### 注解锤

[http://www.infoq.com/articles/Annotation-Hammer](http://www.infoq.com/articles/Annotation-Hammer)

Venkat Subramaniam 解释了 Java 注解。特别是，他探讨了在 Java 1.4 中使用注解标记测试方法的决策，并权衡了命名约定与注解元数据之间的利弊。

### 追求代码质量：莫要被覆盖率报告所迷惑

[http://www-128.ibm.com/developerworks/java/library/j-cq01316/index.html?ca=drs](http://www-128.ibm.com/developerworks/java/library/j-cq01316/index.html?ca=drs)

Andrew Glover 分析了覆盖率报告可能被误用的方式，并建议如何利用覆盖率历史来引导（而非决定！）开发工作。

### 在1秒内完成 Ruby/Rails 单元测试

[http://jayfields.blogspot.com/2006/09/rubyrails-unit-testing-in-less-than-1.html](http://jayfields.blogspot.com/2006/09/rubyrails-unit-testing-in-less-than-1.html)

Jay Fields 展示了如何减少测试依赖，特别是对数据库的依赖，并解释了他的团队如何使用 Stubba 和 Mocha ([http://rubyforge.org/projects/mocha/](http://rubyforge.org/projects/mocha/)) 来创建模拟对象和桩对象。

### ZenTest

[http://rubyforge.org/forum/forum.php?forum_id=8885](http://rubyforge.org/forum/forum.php?forum_id=8885)

ZenTest 是一套用于通过 Test::Unit 更快地进行极限编程（XP）的工具集。ZenTest 包含生成缺失方法、解释断言差异、持续运行测试以及在多个 Ruby 版本上自动测试的工具。

## 第8章

### 自动化开发过程

软件开发过程极其需要自动化。给定构成项目的源代码和其他文件，你可能想要触发流程来执行以下操作：

- 编译代码
- 从一个环境部署到另一个环境
- 为开发、测试和生产环境调整设置
- 运行自动化测试
- 启动和停止服务器进程
- 收集分析数据
- 管理日志文件
- 处理对其他库的依赖
- 配置数据库和数据
- 诸如此类，不一而足……

你可以断定，规模适中的项目将会有大量这样的任务。大多数这类任务，在其最纯粹、最原始的形式下，都可以通过某个命令行工具（带有适当的设置）单独触发。*记住*所有正确的设置以及调用工具的正确顺序，是件乏味且容易出错的事情。大多数编程环境都包含用于此类自动化的基础工具。在经典的 Unix 开发中，基础工具是 `make`。¹ 在 Java 中，该工具是 `ant`。在 Ruby 中，该工具是 `rake`。本章通过将 `rake` 与 `ant` 进行比较来解释 `rake`，然后演示我们如何使用 `rake` 管理 Rails 应用程序的一些方式。

> 1. 我们觉得极其有趣的是，我们编写这一章时是输入 `make Rake.pdf` 而不是 `rake Rake.pdf`。不知道这条注释是否能通过审查流程……

#### 8.1 Rake 基础

在 Java 世界里，`rake` 被称为 `ant`。让我们从一个简单的 Ant 构建脚本开始，它管理一个 Java 程序的编译：

```
Download code/Rake/simple_ant/build.xml
<project name="simple-ant" default="compile">
  <target name="clean">
    <delete dir="classes"/>
  </target>
  <target name="prepare">
    <mkdir dir="classes"/>
  </target>
  <target name="compile" depends="prepare">
    <javac srcdir="src" destdir="classes"/>
  </target>
</project>
```

Ant 构建脚本是用 XML 编写的。在这个例子中，顶层的 project 元素声明了一个 name，即项目的名称，并声明了当 `ant` 命令行工具运行时要调用的默认 `target` 的名称。我们的默认目标是 compile，因此你可能期望这个脚本的默认行为是编译 Java 源代码。以下是 `ant` 的输出：

```
$ ant
Buildfile: build.xml

prepare:
     [mkdir] Created dir: /Book/code/Rake/simple_ant/classes

compile:
     [javac] Compiling 1 source file to /Book/code/Rake/simple_ant/classes

BUILD SUCCESSFUL
Total time: 3 seconds
```

三件好事刚刚发生。首先，注意 `ant` 不需要被告知使用 build.xml；除非另有指示，它就是假定使用这个文件。这是“约定优于配置”的一个例子。其次，尽管这个脚本的默认目标是 compile，但 `ant` 知道要先执行 prepare 目标。如果你参考 XML 配置文件，你会看到 compile 依赖于 prepare：

```
<target name="compile" depends="prepare">
  <javac srcdir="src" destdir="classes"/>
</target>
```

这个 depends 声明是基于依赖关系的编程的一个例子。你不必以某种顺序显式调用函数。相反，你只需声明依赖关系，工具就会找出正确的顺序。当你只有几个任务时，这可能看起来没什么特别的；然而，当你有数十个或数百个任务时，基于依赖关系的编程可以实现更清晰、更易读的代码。

要看到发生的第三件好事，你需要再次运行 ant：

```
$ ant
Buildfile: build.xml

prepare:

compile:

BUILD SUCCESSFUL
Total time: 2 seconds
```

这一次，Ant 查看了 prepare 和 compile 任务，但实际上*没有做*任何事情。Ant 评估依赖关系，并看到 prepare 和 compile 已经是最新的。prepare 目标的主体调用了 mkdir *任务*来创建一个目录：

```
<target name="prepare">
    <mkdir dir="classes"/>
</target>
```

任务只是一段要执行的代码。许多 Ant 的内置任务，例如 mkdir，都很智能，如果它们的工作已经完成，就不会再做任何事情。这对于像 compile 主体中的 javac 任务这样的耗时任务变得很重要：

```
<target name="compile" depends="prepare">
    <javac srcdir="src" destdir="classes"/>
</target>
```

现在让我们构建一个简单的 rake 文件。由于 Ruby 程序不是编译的，我们将使用一个稍微不同的例子。下面的 rakefile 使用 Rails 内置的 CodeStatistics 对象来计算一些 Ruby 代码的代码行数和其他一些统计数据：

```
Download code/Rake/simple_rake/rakefile

require 'rake/rdoctask'
require '../code_statistics.rb'
task :default => :stats
task :clean do
    rm_rf 'stats'
end
task :prepare do
  mkdir_p 'stats'
end
task :stats => [:prepare] do
  require 'code_statistics'
  File.open("stats/main.stat", "w") do |f|
    f << CodeStatistics.new(['App Main', 'src']).to_s
  end
end
```

尽管这看起来与 Ant 的 `build.xml` 文件大相径庭，但它们实际上有很多共同之处。Rake，像 Ant 一样，定义了一组任务。而且，任务可以通过依赖关系相互关联。`=>` 应该读作“依赖于”。当你运行 `rake` 时，更多的相似之处就显现出来了：

```
$ rake
(in /Users/stuart/FR_RAILS4JAVA/Book/code/Rake/simple_rake)
mkdir -p stats
+-------------+-------+-----+---------+---------+-----+-------+
| Name        | Lines | LOC | Classes | Methods | M/C | LOC/M |
+-------------+-------+-----+---------+---------+-----+-------+
| App Main    |     1 |   1 |       0 |       0 |   0 |     0 |
+-------------+-------+-----+---------+---------+-----+-------+
  Code LOC: 1   Test LOC: 0   Code to Test Ratio: 1:0.0
```

Rake 自动知道该使用哪个文件——`rakefile` 是默认的，就像 `build.xml` 是 `ant` 的默认文件一样。

尽管 `ant` 有一个顶层的 `project` 元素来指定默认任务，但 `rake` 没有等价物。相反，`rake` 假定一个名为 `default` 的任务。要让其他任务默认运行，只需让 `default` 依赖于你想要运行的其他任务：

```
task :default => :stats
```

迄今为止最大的区别是语言语法。Ant 使用 XML 的地方，Rake 使用 Ruby。`rakefile` 中的所有语法“只是”Ruby。任务名称是符号，依赖关系是 Ruby 哈希，任务主体是 Ruby 代码块。如果你了解 Ruby，你就已经了解了相当多的 Rake。

#### 8.2 设置 Rake 选项：它只是 Ruby

选择编程语言（Ruby）而非文本标记语言（XML）的影响是深远的，并且随着构建文件变得越来越复杂，其重要性也越来越大。为了看清这一点，让我们重构

两个示例都更好地处理了输入和输出目录。Ant 文件三次指定了输出目录 classes。如果我们将该值设为*构建属性*，那么将来需要输出到不同目录时，修改起来会很容易。

```xml
Download code/Rake/better_ant/build.xml

<project name="simple-ant" default="compile">
    <property name="srcdir" value="src"/>
    <property name="destdir" value="classes"/>
    <target name="clean">
        <delete dir="${destdir}"/>
    </target>
    <target name="prepare">
        <mkdir dir="${destdir}"/>
    </target>
    <target name="compile" depends="prepare">
        <javac srcdir="${srcdir}" destdir="${destdir}"/>
    </target>
</project>
```

`property` 元素让我们可以一次性定义一个值，并方便地在后续替换或覆盖它。一旦属性被定义，脚本就可以通过 `${属性名}` 的语法来引用它。这里是 rakefile 的一个类似改进：

```ruby
Download code/Rake/better_rake/rakefile

STATS_DIR = "stats"

require 'rake/rdoctask'
require '../code_statistics.rb'

task :default => :stats

task :clean do
  rm_rf STATS_DIR
end

task :prepare do
  mkdir_p STATS_DIR
end

task :stats => [:prepare] do
  require 'code_statistics'
  File.open("#{STATS_DIR}/main.stat", "w") do |f|
    f << CodeStatistics.count(['App Main', 'src'])
  end
end
```

由于 Rake 本身就是 Ruby，因此没有专门的“构建属性”概念。在第 1 行，`STATS_DIR` 是一个 Ruby 常量，它可以像任何其他 Ruby 对象一样，传递给方法（第 6 行）或插值到字符串中（第 13 行）。

#### 8.3 自定义 Rake 任务：它就是 Ruby

Ant 拥有超过 100 个内置任务（包括核心任务和可选任务）。然而，你可能还是会发现需要更多功能。别担心，Ant 提供了许多扩展点：你可以在 Java 中定义自己的自定义任务，可以定义宏，或者可以调用各种脚本语言。例如，以下是 Apache Commons Lang 构建文件中的一个片段：

```xml
Download code/commons-lang-2.1/build.xml
<target name="test.lang" depends="compile.tests">
  <runTestCase classname="org.apache.commons.lang.LangTestSuite"/>
</target>
<target name="test.builder" depends="compile.tests">
  <runTestCase classname="org.apache.commons.lang.builder.BuilderTestSuite"/>
</target>
```

你可能会猜测 `runTestCase` 是一个运行 JUnit 测试的 Ant 任务。关于 JUnit 部分你猜对了，但 `runTestCase` *不是* Ant 任务。它是在构建文件前面定义的一个宏：

```xml
<macrodef name="runTestCase">
  <attribute name="classname"/>
  <sequential>
    <junit printsummary="true" showoutput="true"
           fork="${junit.fork}" haltonerror="${test.failonerror}">
      <classpath refid="test.classpath"/>
      <test name="@{classname}"/>
    </junit>
  </sequential>
</macrodef>
```

`macrodef` 定义了一个新的任务名称、它允许的属性以及这些属性的使用方式。为了将属性传递给其他任务，引入了一种新的插值语法 `@{varname}`：

```xml
<test name="@{classname}"/>
```

我们本可以展示 `script` 任务和 Java 中定义的自定义任务的示例，但可以简单地说，它们为“如何在 Ant 中编写函数？”这个问题提供了替代答案。

至此，你已经看到 Ant 拥有变量/常量（属性）、函数（自定义任务等）和标准库（内置任务）。*你越是研究 Ant，它就越像一门通用编程语言。* 但它不是。Ant 是领域特定语言的一个例子。它的领域是基于依赖关系的项目自动化。由于它使用自己的自定义词汇表（一种 XML 方言）编写，Ant 被恰当地称为*外部* DSL。也就是说，XML 对于 Ant 通常管理的语言（Java）来说是外部的。

Rakefile 也是用 DSL 编写的。但因为它们是在编程语言（Ruby）内部编写的，所以 rakefile 语法是一种*内部* DSL。换句话说，rakefile 语言存在于 Ruby 语言“内部”。因此，rakefile 作者使用 Ruby 来提供所需的任何扩展点。为了演示这一点，这里有一个更复杂的例子，取自所有 Rails 项目内置的测试自动化。`recent` 任务测试你过去十分钟内编写的代码。（这个想法是通过方便地运行测试子集来支持敏捷风格。）

```ruby
Download code/rails/railties/lib/tasks/testing.rake

desc 'Test recent changes'
Rake::TestTask.new(:recent => "db:test:prepare") do |t|
  since = TEST_CHANGES_SINCE
  touched = FileList['test/**/*_test.rb'].select \
              { |path| File.mtime(path) > since } +
    recent_tests('app/models/**/*.rb', 'test/unit', since) +
    recent_tests('app/controllers/**/*.rb', 'test/functional', since)

  t.libs << 'test'
  t.verbose = true
  t.test_files = touched.uniq
end
```

这段小小的代码做了不少事情。`Rake::TestTask` 是 Rake 内置的一个任务。它通过调用 Ruby 方法进行配置：

```ruby
t.libs << 'test'
t.verbose = true
t.test_files = touched.uniq
```

计算运行哪些测试的代码必须执行两个任务：查找最近更改的测试，以及查找其模型或控制器最近更改的测试。第一部分（最近更改的测试）很直接，通过 Ruby 的 `select` 内联完成：

```ruby
FileList['test/**/*_test.rb'].select { |path| File.mtime(path) > since }
```

`FileList` 和 `File` 是 Ruby 类。用英语说，这行代码的意思是：“在 test 目录下的任何位置，查找所有以 _test.rb 结尾的文件，且其修改时间比 since（十分钟前）更新。”

查找更改的模型或控制器稍微复杂一些。目标是找到这些类，然后应用名称转换来预测它们相关的测试类名称。这段代码足够复杂，因此被移到了一个名为 `recent_tests()` 的单独方法中（此处未显示）。

这里的重点是 Rake 很容易扩展。你无需使用特殊的扩展机制，整个 Ruby 标准库都可供你使用。你可以就地使用 Ruby 代码扩展 Rake 任务，或者使用你定义的任何类和方法。

#### 8.4 在 Rails 应用程序中使用 Rake

现在说点好消息/坏消息。先说坏消息：构建脚本往往是任何软件项目中丑陋、不讨人喜欢的部分。（如果你想指责我们有偏见，那就指责吧，但我们花了二十年时间发现，对于 shell 脚本、Make、Ant 和 Rake 来说，这是事实。）现在说好消息：Rails 应用程序一开始就有了一个很棒的 rakefile。就是这个，没有注释：

```ruby
require(File.join(File.dirname(__FILE__), 'config', 'boot'))
require 'rake'
require 'rake/testtask'
require 'rake/rdoctask'
require 'tasks/rails'
``

惊讶于这里内容如此之少？所有好东西都被通过 `require` 引入了。由于 rakefile 构建在通用语言之上，它们会积累相关的好处——在这种情况下，是可重用的任务库。以 `rake` 开头的路径来自 Rake 本身，而 `config` 和 `task` 部分则来自 Rails。

运气好的话，你可以发布你的第一个 Rails 应用而无需编写一行 rakefile。你只需要知道如何使用已经提供的工具。第一课：`--tasks` 标志会告诉你有哪些任务可用：

```
$ rake --tasks
(in /Users/stuart/website)
rake db:schema:load       # Load a schema.rb file into the database
rake db:sessions:clear     # Clear the sessions table
... 39 more omitted for brevity
```

注意冒号分隔的名称。Rake 使用命名空间将任务组织成组。例如，`db:migrate` 的定义以：

```ruby
Download code/rails/railties/lib/tasks/databases.rake
namespace :db do
  desc "Migrate the database through scripts in db/migrate. Target..."
  task :migrate => :environment do
```

注意 `namespace` 没有引入任何新的语法。它只是一个接受 Ruby 代码块的方法。任务前的 `desc` 方法接受一个描述，该描述将出现在 `rake --tasks` 的输出中。

`--help` 选项列出了 Rake 的各种选项。我们已截断以下输出，只显示一些最重要的选项：

```
$ rake --help
rake [-f rakefile] {options} targets...

Options are ...

    --dry-run             (-n)
        Do a dry run without executing actions.
    --quiet               (-q)
        Do not log messages to standard output.
    --require=MODULE      (-r)
        Require MODULE before executing rakefile.
    --trace               (-t)
        Turn on invoke/exec tracing, enable full backtrace.
    --verbose             (-v)
        Log message to standard output (default).
```

dry-run 选项在你探索 rakefile 并想三思而后行时很有用。对于持续集成构建，最好保持安静：“没有消息就是好消息。”当 rake 中出问题时，症状通常是 Ruby 异常。默认情况下不显示堆栈跟踪（这是一个我们不同意的设计决定），但你可以用 `--verbose` 打开它。`--trace` 选项对于开发和调试 rakefile 很有用。最后，`--require` 选项是改变 rakefile 行为的众多方式之一。由于 rakefile 是 Ruby 代码，你可以 `require` 进覆盖任何你需要更改的常量、变量、类或方法。

##### 控制你使用的 Rails 版本

你的 Rails 应用程序依赖于 Rails 框架，但依赖哪个版本？Rails 提供了几个 Rake 任务来控制你的应用程序将使用哪个版本的 Rails。默认情况下，你的 Rails 应用程序将使用你机器上最新的 gem。如果你控制机器上 gem 的安装时间和方式，并且只有一个 Rails 应用程序，这可能没问题。你可以通过多种方式更保守地请求特定版本的 Rails。接下来列表中的任务通过将 Rails 复制到你项目的 `vendor/rails` 目录来工作，该目录在 Ruby 加载路径中靠前。



#### 8.5 使用 Cerberus 进行持续集成

Rake 是一个出色的工具，非常适合执行基于依赖的任务，例如构建和测试软件项目。为了补充 Rake，我们需要用于源代码管理和持续集成的工具。

源代码管理工具允许你跟踪软件项目的历史，并在多个不同的开发者之间管理代码库。源代码管理与特定语言关系不大。Ruby 程序员倾向于使用与 Java 程序员相同的工具：Subversion 和 CVS。

持续集成是一种开发实践，团队成员频繁地集成他们的工作。每次集成都会通过自动构建进行验证，这样开发者可以立即知道应用程序代码的某些部分是否正在走向错误的方向。

从实际角度来看，持续集成构建器是一个执行以下操作的工具：

-   监控源代码管理中的新更改
-   使用 rake 等工具自动调用构建
-   当构建失败时，通过电子邮件、聊天、装饰灯、熔岩灯、警报器或任何其他能引起团队成员注意的方式大声抱怨

Java 程序员通常使用 CruiseControl² 进行持续集成。CruiseControl 是一个开源项目，具有良好的基本持续集成功能，以及许多附加功能。

Ruby 领域没有像 CruiseControl 那样全面的工具。然而，我们确实有一些简单的库，为持续集成提供了一个良好的开端。我们目前最喜欢的工具是一个名为 Cerberus³ 的开源项目。Cerberus 提供了一种简单的方法，可以按计划构建一个或多个项目，并将构建结果报告给相关方。Cerberus 作为一个 gem 安装：

```
gem install -y cerberus-0.3.0
```

cerberus 命令行工具允许你为项目设置自动构建。我们使用以下命令为本书附带的 People 应用程序创建了一个 Cerberus 构建：

```
cerberus add https://somewhere.pragprog.com/code/people\
APPLICATION_NAME=R4JD_People RECIPIENTS=contact@relevancellc.com
```

https URL 是项目仓库的 URL。当构建失败时，主题行中包含 APPLICATION_NAME 的电子邮件将被发送到 RECIPIENTS。

由于 Cerberus 发送电子邮件，我们需要配置一个有效的电子邮件账户。Cerberus 使用 ActionMailer（Rails 的一部分）来发送电子邮件，配置文件位于 `.cerberus/config.yml`。这里是一个简单的示例：

```yaml
publisher:
  active: mail
  mail:
    address: www.relevancellc.com
    port: 25
    domain: relevancellc.com
    authentication: login
    user_name: some_real_user
    password: some_real_password
builder:
  rake:
    task: migrate test
```

Cerberus 支持此处未显示的其他发布者：Jabber、Internet Relay Chat (IRC)、Campfire 和 RSS。添加“LavaLamp”是留给读者的练习。

现在我们已经配置了邮件传输，我们可以构建我们的项目了：

```
cerberus R4JD_People
```

或所有项目：

```
cerberus buildall
```

Cerberus 在命令行上不报告任何内容。但是，People 应用程序的构建失败会导致一封如图 8.1 所示的电子邮件。该电子邮件包含项目名称、最后一次源代码控制签入的提交日志以及运行测试的日志。重要的是，提交日志包含了破坏应用程序的人员身份，在本例中是那个可恶的 stuart.halloway。

```
From: Cerberus <cerberus@example.com>
Subject: [R4JD_People] Build broken by stuart.halloway (#12940)
Date: November 8, 2006 4:26:02 PM EST
To: Stuart Halloway

r12651 | stuart.halloway | 2006-11-01 18:08:23 -0500 (Wed, 01 Nov 2006) | 1 line
Changed paths:
   A /titles/FR_RAILS4JAVA/Book/code/people/snippets/person_soap_client.txt

oops

/opt/local/bin/ruby -Ilib:test "/opt/local/lib/ruby/gems/1.8/gems/rake-0.7.1/lib/rake/rake" (in /Users/stuart/cerberus/work/R4JD_People/sources)
Loaded suite /opt/local/lib/ruby/gems/1.8/gems/rake-0.7.1/lib/rake/rake_test_loader
Started
...
Finished in 0.128789 seconds.

3 tests, 1 assertions, 0 failures, 0 errors
/opt/local/bin/ruby -Ilib:test "/opt/local/lib/ruby/gems/1.8/gems/rake-0.7.1/lib/rake/rake" 
Loaded suite /opt/local/lib/ruby/gems/1.8/gems/rake-0.7.1/lib/rake/rake_test_loader
Started
........E.E
Finished in 0.577015 seconds.
```

图 8.1：Cerberus 报告构建失败

一旦你有了满意的 Cerberus 配置，你可以使用操作系统级的服务，如 cron 或 Windows 任务计划程序，定期自动运行 `cerberus buildall`，也许每十分钟一次。只有当仓库发生更改时，构建才会运行。

现在你已经熟悉了 Rake 和 Cerberus，你准备好使用整个 Rails 技术栈进行网站开发了。接下来的章节将在此基础上扩展到 Web 应用程序：这些 Web 程序提供浏览器内容之外的数据和服务。

#### 8.6 资源

**Apache Maven 简化了 Java 构建过程...** . . . http://www.devx.com/java/Article/17204

一篇关于 Maven 的优秀介绍文章。Maven 是一个 Java 构建工具，它比传统的 Ant 构建更依赖约定。这对于与 Rake 进行比较很有用。

**Capistrano：自动化应用程序部署...** . . . <http://manuals.rubyonrails.com/read/book/17>

Capistrano 是一个基于 Ruby 的部署自动化工具。虽然它是为 Ruby 和 Rails 开发的，但它也可以部署其他语言平台的应用程序。Capistrano 超出了本书的范围，但非常值得学习。

**The Onion Truck Strikes Again...Announcing Rake...** . . . <http://blade.nagaokaut.ac.jp/cgi-bin/scat.rb/ruby/ruby-talk/66974>

Jim Weirich 描述了 Rake 的原始开发过程。阅读这篇文章，并阅读（链接的）原始 Rake 代码。它是 Ruby 中迭代开发简便性的一个令人难以置信的强大演示。

**使用 Rake 构建语言...** . . . <http://www.martinfowler.com/articles/rake.html>

Martin Fowler 解释了为什么 Rake 如此强大，并介绍了 DSL。

## 第 9 章

### 创建和调用 Web 服务

我们没有时间进行“什么是 Web 服务？”的辩论，所以我们选择一个简单的定义：Web 服务通过 Web 提供服务，其形式可以被其他应用程序轻松消费。这个广泛的定义包括了所有各种关于“正确做 Web 服务”的候选者：

-   使用“官方”Web 服务栈（XML、XSD、SOAP、WSDL 和 WS-* 规范）的服务
-   提供 RESTful 接口的服务
-   以脚本友好的格式（如 YAML 和 JSON）提供数据的服务

Ruby 和 Java 都为所有这些方法及其各种组合提供了支持。（如果它们没有提供支持，那将是对 Web 服务的谴责，而不是对语言的谴责。Web 服务应该使互操作变得容易，无论使用哪种编程语言。它只是数据。）

尽管 Ruby 和 Java 都支持 Web 服务，但支持的水平和风格却大不相同。Java 有一些显著的优势：

-   在 Java 领域投入了更多资源。有更多的解析器、更好的文档、更多的工具、更多的商业产品以及更好的性能。
-   Java 与其他平台的互操作性经过了更多测试。



但 Ruby 也有一些潜在优势：

- Ruby 与 XML 的匹配更为自然。XML 是动态类型的，Ruby 亦然。
- Ruby 与 JSON 和 YAML 的匹配尤为出色。

所有这些的要点在于，在撰写本文时，我们倾向于将 Java 用于对性能敏感或需要专门库的问题。我们倾向于将 Ruby 用于开发者生产力是主导因素或需要构建新库的问题。

在本章中，我们将演示如何以 SOAP 和 RESTful 两种风格构建和使用 Web 服务。我们还将讨论 XML 解析器选项，以防您需要自己构建解决方案。在 Java 和 Ruby 中，我们本可以采取数十种可能的方法。我们已尽力选择简单且常见的方法。

#### 9.1 RESTful Web 服务

表征状态转移（REST）由 Roy Fielding 在其博士论文中提出。¹ 值得阅读原始论文，特别是如果您打算在当地酒吧挑起一场 REST 与 SOAP 的争论。以下是几个关键点：

- 在 REST 中，Web 上的端点代表资源。相同的资源可能以不同的格式暴露，您可以使用元数据（HTTP 头）来请求所需的格式。例如，我们可能希望用 HTML 浏览器阅读新闻，而您可能希望以 XML 订阅源获取相同的新闻。
- 用于修改资源的“接口”限于一组简单的操作：创建、读取、更新和删除（CRUD）。为了制造混淆，这些操作以假名 POST、GET、PUT 和 DELETE 旅行。

REST 倡导者指出，REST 具有良好的可伸缩性。标准化的 CRUD 接口对缓存和分层系统友好。这最重要的原因是，任何都可以轻松识别只读操作并进行缓存。另一方面，基于简单 SOAP 的 Web 服务将其接口隐藏在特定于应用程序的 XML 消息体中。这些消息体对互联网上的中间节点是不透明的，无法被缓存。

¹ http://www.ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm

可伸缩性论点意味着 REST 是您应该做的事情，就像吃蔬菜一样。在我们看来，REST 的成功更多地取决于实用性：对于简单任务，REST 接口比 SOAP 编程容易得多。因此，REST 是您*想*做的事情，就像吃巧克力蛋糕一样。

SOAP 是一种用于访问 Web 服务的 XML 协议。SOAP 服务的“接口”可以是任何您想要的内容。SOAP XML 体可以包含方法名和参数，也可以只是任意 XML 文档。SOAP 的一个关键组件是 SOAP 头，它可以携带各种元数据。SOAP 头用于搭载各种附加服务。

许多其他规范依赖于 SOAP。综合来看，这些规范规定了进行错误处理、事务、端到端安全等工作的标准方式。REST 对解决这些问题几乎无话可说。

当然，这一切都过于简化了。我们故意在 SOAP 和 REST 之间画出了一条鲜明的界限。在实践中，各种中间策略同时利用这两种风格。在可预见的将来，您将需要知道如何针对 SOAP 和 REST 进行编程。

反映 REST 的面向资源的方法，Rails 1.2 包含一个新的生成器 `scaffold/resource`。在 Rails 上学习 REST 的最简单方法是运行此生成器，并探索生成的代码与本书其余部分中我们看到的 Rails 代码有何不同。

##### 使用 ActiveResource 创建 RESTful 服务

对于我们的 REST 示例，我们将为一个作者和出版物数据库创建一个 RESTful 接口：²

```
script/generate scaffold_resource author canonical:string\
legalname:string birthplace:string birthdate:date deathdate:date
```

第一个参数 `author` 是模型名称。正如您在 Rails 中所预期的那样，这将创建 `Author` 模型、`AuthorsController` 以及相关的测试。其余参数是名称/类型对，用于创建初始迁移和视图代码。

当您运行生成器时，它会向您的 `routes.rb` 添加以下行：

```
map.resources :authors
```

> ² 该示例是 Internet 推测小说数据库（http://www.isfdb.org）的简化版本。

对 `resource` 的调用实现了 Rails 的 RESTful 路由。我们将在几个示例之后详细解释此行。

脚手架生成一组文件，其名称和位置与原始 Rails 脚手架相似。这些文件中的代码看起来相当不同。以下是 `index` 方法：

```
Download code/rails_xl/app/controllers/authors_controller.rb

def index
  @authors = Author.find(:all)
  respond_to do |format|
    format.html
    format.xml { render :xml => @authors.to_xml }
  end
end
```

`respond_to` 方法允许同一端点根据客户端响应不同的内容。`respond_to` 将执行不同的代码块，具体取决于客户端指定的 HTTP Accept 头的值。

`format.html` 没有代码块，这意味着“对 HTML 请求正常响应”——在本例中渲染 `index.rhtml`。`format.xml` 代码块渲染 XML 响应，使用简单的、Rails 提供的 `to_xml` 转换。

为了查看其实际操作，我们可以启动带有一些示例数据的服务器，然后使用控制台中的 Ruby 来请求 `/authors` URL。首先，启动 Rails XT 服务器：

```
rake db:fixtures:load
script/server
```

然后，从另一个控制台，运行这个简单的 Ruby 脚本来 GET `/authors` URL：

```
Download code/rails_xl/samples/rest/get_authors_html.rb

require 'net/http'
r = Net::HTTP.get_response(URI.parse("http://localhost:3000/authors"))
puts r['content-type']
puts r.body
```

服务器返回默认的 MIME 类型 `text/html`：

```
Download code/rails_xl/sample_output/get_authors_html.txt

$ ruby samples/rest/get_authors_accept_xml.rb
text/html; charset=utf-8
<h1>Listing authors</h1>
<table>
<tr>
  <th>Canonical</th>
  <th>Legalname</th>
  <th>Birthplace</th>
  <th>Birthdate</th>
  <th>Deathdate</th>
</tr>
<!-- 为简洁起见，省略了更多行 -->
```

要获取作者的 XML 版本，请指定显式的 Accept 头为 text/xml：

```
###### Download code/rails_xi/samples/rest/get_authors_accept_xml.rb
require 'net/http'
res = Net::HTTP.start('localhost', 3000) {|http|
  http.get '/authors', {"Accept"=>'text/xml'}
}
puts res['content-type']
puts res.body
```

现在服务器返回数据的 XML 版本，MIME 类型为 text/xml：

```
###### Download code/rails_xi/sample_output/get_authors_accept_xml.txt
$ ruby samples/rest/get_authors_accept_xml.rb
application/xml; charset=utf-8
<?xml version="1.0" encoding="UTF-8"?>
<authors>
  <author>
    <birthdate type="date">2006-11-01</birthdate>
    <birthplace>MyString</birthplace>
    <canonical>MyString</canonical>
    <deathdate type="date">2006-11-01</deathdate>
    <id type="integer">1</id>
    <legalname>MyString</legalname>
  </author>
  <!-- 为简洁起见，省略了剩余部分 -->
```

这很酷，但是客户端（包括浏览器）如果不会生成 Accept 头怎么办？这些客户端可以通过请求 /authors.xml 来获取 XML 版本。当 Rails 看到 .xml 扩展名时，RESTful 路由会将 :format=>'xml' 添加到 params 哈希中。以下 Ruby 客户端将返回 XML，就像请求头已被设置一样：

```
###### Download code/rails_xi/samples/rest/get_authors_xml.rb
require 'net/http'
Net::HTTP.get_print(URI.parse("http://localhost:3000/authors.xml"))
```

| CRUD | HTTP | URL | MIME | 动作 |
|---|---|---|---|---|
| 读取 | GET | /authors | (Accept) | index |
| 读取 | GET | /authors.xml | text/xml | index |
| 读取 | GET | /authors/1 | (Accept) | show |
| 读取 | GET | /authors/1.xml | text/xml | show |
| 读取 | GET | /authors/new | HTML | new |
| 读取 | GET | /authors/1;edit | HTML | edit |
| 创建 | POST | /authors | (Accept) | create |
| 创建 | POST | /authors.xml | text/xml | create |
| 更新 | PUT | /authors/1 | (Accept) | update |
| 更新 | PUT | /authors/1.xml | text/xml | update |
| 删除 | DELETE | /authors/1 | (Accept) | destroy |
| 删除 | DELETE | /authors/1.xml | text/xml | destroy |

图 9.1：RESTful 路由示例

前面的三个示例说明了 Rails 中 REST 方法的关键概念：

- 端点可以基于 Accept 头返回不同的 MIME 类型。
- 作为后备，端点可以从 URL 中提取 MIME 类型提示。
- `respond_to` 方法创建了一个统一的编程模型，抽象了如何发现 MIME 类型的细节。

牢记这些概念，图 9.1 显示了由 `map.resources :authors` 生成的各种 URL 的示例。

请注意，相同的 URL `/authors/1` 如何用于读取、更新和删除。HTTP 动词决定了调用哪个动作。这与 REST 理念一致，但这又有一个问题。正如不能信任浏览器设置 Accept 头一样，也不能信任它们使用除 GET 和 POST 之外的 HTTP 动词。同样，Rails 在幕后进行了一些技巧，使世界看起来比实际更具 RESTful。



查看作者编辑视图中的表单辅助方法：

```ruby
Download code/rails_xt/app/views/authors/edit.rhtml
<h1>Editing author</h1>

<% form_for(:author, :url => author_path(@author),
            :html => { :method => :put }) do |f| %>
  <p>
    <b>Canonical</b><br />
    <%= f.text_field :canonical %>
  </p>

  <p>
    <b>Legalname</b><br />
    <%= f.text_field :legalname %>
  </p>

  <p>
    <b>Birthplace</b><br />
    <%= f.text_field :birthplace %>
  </p>

  <p>
    <b>Birthdate</b><br />
    <%= f.date_select :birthdate %>
  </p>

  <p>
    <b>Deathdate</b><br />
    <%= f.date_select :deathdate %>
  </p>

  <p>
    <%= submit_tag "Update" %>
  </p>
<% end %>

<%= link_to 'Show', author_path(@author) %> |
<%= link_to 'Back', authors_path %>
```

看起来 Rails 要求表单使用 PUT 动词，但生成的代码却显示了不同的情况：

```html
Download code/rails_xt/samples/rest/simulated_put.html
<form action="/authors/1" method="post">
  <input name="_method" type="hidden" value="put" />
  <!-- truncated for brevity -->
```

Rails 将预期的操作存储在一个隐藏的 `_method` 字段中。如果 HTTP 方法是 POST，Rails 会检查 `_method`，如果存在就使用它。

Rails 中 RESTful 资源的内容远比我们在这里介绍的要多。更多信息请参阅本章末尾的参考文献。

本章采用的 RESTful 方法是对 Rails 路由先前方法的重大改进。REST 路由更简单、更统一，生成的 `routes.rb` 文件往往更小、更易于阅读。此外，我们现在已将应用程序同时暴露为 Web 应用程序（HTML）和 Web 服务（XML），且代码重复非常少。

当然，Web 服务只有在存在可以利用它的编程客户端时才有用。ActiveResource 是 Rails 1.2 新增的功能，它允许 Rails 应用程序将其他应用程序用作资源。

### 使用 ActiveResource 消费 RESTful 服务

ActiveResource 是一个将 Web 服务作为模型对象来访问的 API。正如 ActiveRecord 隐藏了数据访问的细节一样，ActiveResource 隐藏了 Web 服务调用的细节。

ActiveResource 仍处于开发的早期阶段，因此以下部分内容在 Rails 公开发布前可能会有所变动。在撰写本文时，你无法通过简单地冻结到 Edge Rails 来获取它。相反，你必须将最新版本的 Rails 检出到应用程序的 `vendor/rails` 目录中：

```bash
svn co http://dev.rubyonrails.org/svn/rails/trunk vendor/rails
```

然后，编辑你的 `environment.rb` 文件，将 ActiveResource 包含在加载路径中：

```ruby
Download code/rails_xi/config/environment.rb
Rails::Initializer.run do |config|
  config.load_paths += %W( #{RAILS_ROOT}/vendor/rails/activeresource/lib )
end
```

现在你已准备好创建一个 ActiveResource。只需扩展 `ActiveResource::Base`，并告诉你的类该服务的基础 URL：

```ruby
Download code/rails_xi/test/resource/author_resource_test.rb
class Author < ActiveResource::Base; end
Author.site = 'http://localhost:3000'
```

就像 ActiveRecord 一样，Rails 使用命名约定来保持简单性。对于所示的 `Author.site`，Rails 将期望 RESTful 服务器端点 `localhost:3000/authors` 和 `localhost:3000/authors/1`。如有必要，你可以使用 `element_name` 和 `collection_name` 类属性来覆盖这些命名约定。

查找 `ActiveResource` 与查找 `ActiveRecord` 类似：

```ruby
a = Author.find(1)
```

创建实例看起来也非常类似于 ActiveRecord 的对应方法：

```ruby
a = Author.new :canonical=> 'David Brin'
a.save
```

不值得比这更深入地探究，因为当前的实现是初步的。然而，其愿景是清晰的：ActiveResource 应该使 Web 服务像 ActiveRecord 使数据库变得简单那样简单。

当你关注简单性和可扩展性，并且你的服务暗示一个简单的对象模型（或根本没有对象模型）时，RESTful 方法非常有效。另一种方法是构建“更重”的 Web 服务，以支持更复杂的 XML、更复杂的对象模型以及除了简单的客户端/服务器之外的交互。在下一节中，我们将探讨 Java 和 Rails SOAP 服务器。

#### 9.2 SOAP Web 服务

SOAP³ 是一个 W3C 推荐标准，用于在成对实体之间交换结构化和类型化信息。其核心是一个 SOAP 消息，它只是一个以 XML 表示的 header+body。SOAP 头部充当一个扩展点，允许应用程序叠加诸如端到端安全性、事务和可靠消息传递等功能。

##### 使用 ActionWebService 创建 SOAP 服务

对于我们的 Java SOAP 实现，我们将使用最流行的开源工具包 Apache Axis (http://ws.apache.org/axis)，以及 AppFuse (http://www.appfuse.org) 来减少繁琐的工作。

> 3. http://www.w3.org/TR/soap

我们将从声明我们要提供的服务的 Java 接口开始：

```java
package com.relevancellc.people.service;

import com.relevancellc.people.model.Person;
import com.relevancellc.people.dao.PersonDao;

import java.util.List;

public interface PersonManager {
  public void setPersonDao(PersonDao dao);

  public Person getPerson(String id);

  public void savePerson(Person person);

  public void removePerson(String id);

  List getPeople(Person o);
}
```

在 Rails 中，我们将使用 ActionWebService，这是一个用于通过 SOAP 或 XML-RPC 创建 Web 服务的库。我们从运行一个生成器开始：

```bash
$ script/generate web_service PersonService get_person save_person \
                                        delete_person get_people
      create  app/apis/
      exists  app/controllers/
      exists  test/functional/
      create  app/apis/person_service_api.rb
      create  app/controllers/person_service_controller.rb
      create  test/functional/person_service_api_test.rb
```

生成器创建了一个我们以前未见过的目录：`app/apis`。`person_service_api.rb` 文件包含 Web 服务接口的 Ruby 描述。生成的版本只是一个框架，我们已将其编辑如下：

```ruby
class PersonServiceApi < ActionWebService::API::Base
  api_method :get_person, :expects=>[:int], :returns=>[Person]
  api_method :save_person, :expects=>[Person], :returns=>[:int]
  api_method :delete_person, :expects=>[:int], :returns=>[:bool]
  api_method :get_people, :expects=>[], :returns => [[Person]]
end
```

由于 Ruby 没有接口，ActionWebService 定义了 `api_method` 来描述 Web 服务方法。对于每个方法，`expects` 数组包含参数列表，`returns` 数组包含返回值。基本类型用符号命名，例如 `:int`。复杂类型如 ActiveRecord 模型则由其类名指定，例如 `Person`。

`PersonManager` 的 Java 实现被命名为 `PersonManagerImpl`。我们的实现由 AppFuse 生成，它只是委托给 DAO 层：

```java
Download code/appluse_people/src/service/com/relevancellc/people/service/impl/PersonManagerImpl.java
package com.relevancellc.people.service.impl;

import com.relevancellc.people.dao.PersonDao;
import com.relevancellc.people.model.Person;
import com.relevancellc.people.service.PersonManager;

import java.util.List;

public class PersonManagerImpl extends BaseManager implements PersonManager {

    private PersonDao dao;

    public void setPersonDao(PersonDao dao) {
        this.dao = dao;
    }

    public Person getPerson(String id) {
        return dao.getPerson(Long.valueOf(id));
    }

    public void savePerson(Person person) {
        dao.savePerson(person);
    }

    public void removePerson(String id) {
        dao.removePerson(Long.valueOf(id));
    }

    public List getPeople(Person person) {
        return dao.getPeople(person);
    }

}
```

`PersonServiceApi` 的 Ruby 实现被命名为 `PersonServiceController`，它只是委托给 ActiveRecord：

```ruby
Download code/people/app/controllers/person_service_controller.rb
class PersonServiceController < ApplicationController
  wsdl_service_name 'PersonService'
  web_service_scaffold :invoke

  def get_person(id)
    Person.find(id)
  end

  def save_person(p)
    p.save!
    p.id
  end

  def delete_person(id)
    Person.destroy(id)
    true
  end

  def get_people
    Person.find(:all)
  end
end
```

这就是你需要的所有代码。如你所见，Axis 和 ActionWebService 在处理代码时采用了类似的方法。你在一个文件中声明接口，在另一个文件中声明实现。

现在实现已经就位，工具包的任务是在 Web 上的一个 URL 端点暴露该服务。对于 Axis 版本，我们遵循位于 [http://www.appfuse.org](http://www.appfuse.org) 的 Axis 教程中概述的方法。此过程包括以下步骤：

1.  注册 Axis servlet（十三行 XML）。
2.  注册 MIME 映射（八行 XML）。
3.  创建一个 XDoclet 任务来构建 Axis 的 WSDD 文件（大约一百行 XML）。
4.  为要转换为 XML Schema 的复杂类型添加注解（`Person` 需要两行注解）。
5.  创建一个委托给 `PersonManagerImpl` 的 `PersonEndpoint` 类（大约三十到四十行 Java 代码和注解）。

这听起来需要大量的代码和 XML，但实际部署起来工作量并不大。大部分代码是样板代码，所以一旦你做了一次，就可以在其他项目中重用。像 AppFuse 这样的工具可以自动化这个过程，这样你可能就不需要实际编写任何这些代码了。



在 Rails 中，等效的代码是来自 PersonManagerImpl 的这一行代码：
`wsdl_service_name 'PersonService'`

调用 `wsdl_service_name` 告诉 ActionWebService，PersonServiceController 实现与 PersonServiceApi 相关联。其他一切都是通过约定自动发现的。Servlet 连接、转换为 WSDL 以及将 Person 映射到 XML Schema 的过程都是自动完成的。

这个例子很好地展示了许多 Java 框架与 Rails 之间视角的差异。Java 框架倾向于在 XML 中*显式*指定大量的配置选项，而 Rails 则尝试使用*隐式*的默认设置，在最常见的情况下能够“开箱即用”。

### 使用 soap4r 消费 SOAP 服务

在 Ruby 中，你可以使用作为标准库一部分的 soap4r 创建 SOAP 客户端。首先，需要引入该库：

```
require 'soap/wsdlDriver'
```

接下来，创建一个远程过程调用 (RPC) 驱动程序来调用你的 SOAP 方法。要创建驱动程序，你需要能够访问一个 Web 服务定义语言 (WSDL) 文件，该文件描述了你计划调用的服务。WSDL 文件使用大量 XML 以通用方式描述服务。对于简单服务，这些 XML 完全是样板代码，工具包会自动生成它。当你运行 People 示例应用程序时，PersonService 的 WSDL 位于 `localhost:3000/person_service/wsdl`。以下是创建 RPC 驱动程序的代码：

```
url = "http://localhost:3000/person_service/wsdl"
soap = SOAP::WSDLDriverFactory.new(url).create_rpc_driver
```

现在，你可以使用 soap 对象调用 WSDL 文件中描述的方法。在我们的示例中，这些方法的原始描述是上一节中的 PersonServiceAPI。调用 SOAP 消息就像这样简单：

```
puts soap.getPerson(1).inspect
```

运行此代码将返回一个 SOAP::Mapping::Object，这是一个简单的集合，包含从服务器返回的值：

```
$ ruby samples/person_soap_client.rb
#<SOAP::Mapping::Object:0x81c768 \
   {}id=1 {}first_name="Stuart" {}last_name="Halloway">
```

如果你想查看实际的 SOAP 消息，可以设置 wire-dump_file_base 属性：

```
soap.wiredump_file_base = File.join(File.dirname(__FILE__), "../tmp")
```

soap4r 会将 SOAP 调用记录到 wire-dump_file_base 指定目录中的文件。之前请求 getPerson 的日志如下所示：

```xml
<?xml version="1.0" encoding="utf-8" ?>
<env:Envelope xmlns:xsd="http://www.w3.org/2001/XMLSchema"
    xmlns:env="http://schemas.xmlsoap.org/soap/envelope/"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  <env:Body>
    <n1:GetPerson xmlns:n1="urn:ActionWebService"
        env:encodingStyle="http://schemas.xmlsoap.org/soap/encoding/">
      <param0 xsi:type="xsd:int">1</param0>
    </n1:GetPerson>
  </env:Body>
</env:Envelope>
```

以下是响应：

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<env:Envelope xmlns:xsd="http://www.w3.org/2001/XMLSchema"
    xmlns:env="http://schemas.xmlsoap.org/soap/envelope/"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  <env:Body>
    <n1:GetPersonResponse xmlns:n1="urn:ActionWebService"
        env:encodingStyle="http://schemas.xmlsoap.org/soap/encoding/">
      <return xsi:type="n1:Person">
        <id xsi:type="xsd:int">1</id>
        <first_name xsi:type="xsd:string">Stuart</first_name>
        <last_name xsi:type="xsd:string">Halloway</last_name>
      </return>
    </n1:GetPersonResponse>
  </env:Body>
</env:Envelope>
```

对于一个简单的服务调用来说，这涉及大量的 XML。当你在简单示例的层面上比较 REST 和 SOAP 时，就像本章中所做的，很容易得出 REST 是可行之道的结论。通常情况确实如此；许多服务 API 从简单开始，永远不会变得更复杂。然而，为了公平对待 SOAP，我们应该指出在更复杂的应用中可能变得有价值的扩展点：

- `env:Envelope` 元素上的命名空间定义指定了三个不同的命名空间和相关的*模式*。XML Schema 规定了 XML 文档中合法的结构和数据类型。通过使用多个模式和命名空间，你可以构建复杂的文档，而无需一个单一、不灵活的顶层模式。
- `env:encodingStyle` 属性指定了 SOAP 消息内部采用的序列化规则。理论上，这允许 SOAP 与各种不同的模式语言一起使用。在实践中，大多数开发者最终使用了他们开发工具的默认设置。

在 Web 服务的早期，XML 似乎是唯一的选项。随着时间的推移，这种情况不再那么绝对。RESTful 架构更侧重于通过 HTTP 头部进行 HTTP 动词和内容协商，使 XML 成为众多选项之一。在过去的几年里，许多开发者重新发现了 JavaScript、PHP、Python 和 Ruby 等动态语言，作为 Java 和 C# 开发中感知到的复杂性的替代方案。这种对简单性的追求也发生在数据格式领域，YAML 作为 XML 的替代方案而兴起。

#### 9.3 YAML 与 XML 的比较

XML 是 Web 服务开发的主流数据格式。这有一些充分的理由。XML 有着悠久的历史。XML 从标准通用标记语言 (SGML) 演变而来，SGML 是一种用于定义文档标记的元语言。

XML 变得如此流行，以至于它被用于所有与数据相关的事务。在 Java 世界中，XML 已成为应用程序配置文件的标准机制。许多 Java 程序员认为 XML 用于此目的有些大材小用。要明白为什么，可以想象一个存储用户信息的假设配置文件：

```xml
<user>
  <username>stu</username>
  <homepage>http://blogs.relevancellc.com</homepage>
</user>
```

XML 旨在具有人类可读性和自我描述性。XML 是人类可读的，因为它是一种文本格式；它是自我描述的，因为数据由*元素*描述，例如前面的示例中的 `<user>`、`<username>` 和 `<homepage>`。表示用户名和主页的另一种选择是 XML 属性：

```xml
<user username="stu" homepage="http://blogs.relevancellc.com"></user>
```

属性语法显然更简洁。它还暗示了语义上的差异。属性是无序的，而元素是有序的。属性在可包含的值方面也有限制：某些字符是非法的，并且属性不能包含嵌套数据（而元素可以任意深度嵌套）。

对于这个简单的 XML 文档，还有一个细节需要考虑。当它在广阔的网络世界中传播并遇到其他名为 `<user>` 的元素时会发生什么？为了防止混淆，XML 允许*命名空间*。它们的作用类似于 Java 包或 Ruby 模块，但语法不同：

```xml
<rel:user xmlns:rel="http://www.relevancellc.com/sample"
         username="stu"
         homepage="http://blogs.relevancellc.com">
</rel:user>
```

命名空间是 `http://www.relevancellc.com/sample`。在元素名称前输入这么多内容会很繁琐，因此 `xmlns:rel` 将 `rel` 建立为前缀。阅读前面的文档时，XML 专家会说 `<user>` 属于 `http://www.relevancellc.com/sample` 命名空间。

YAML 是对 XML 复杂性的回应（YAML 代表 YAML Ain't Markup Language，即 YAML 不是标记语言）。YAML 与 XML 有许多共同点。最重要的是，YAML 和 XML 都可用于表示和序列化复杂的嵌套数据结构。YAML 提供了哪些特殊优势？

YAML 对 XML 的批评可以归结为一句话：*XML 有两个多余的概念：*

- 不需要两种不同形式的嵌套数据。元素就足够了。
- 不需要一个独立的命名空间概念；作用域足以进行命名空间管理。

要了解为什么属性和命名空间在 YAML 中是多余的，这里是同一个配置文件的三种 YAML 变体：

```
Download code/rails_xf/samples/why_yaml.rb
user:
  username: stu
  homepage: http://blogs.relevancellc.com
```

如你所见，YAML 使用缩进表示嵌套。这比 XML 的方法更简洁，XML 需要一个闭合标签。

第二个 XML 示例使用属性将文档缩短为单行。这是单行的 YAML 版本：

```
Download code/rails_xf/samples/why_yaml.rb
user: {username: stu, homepage: http://blogs.relevancellc.com}
```

单行语法引入了 {} 作为分隔符，但实际数据中没有语义区别。名称/值数据在 YAML 中称为*简单映射*，在多行文档和单行文档中是相同的。

![](img/41556f46d2c2137e72c0ca35a2b6254a_262_0.png)

这是一个 YAML 的“命名空间”：

```
Download code/rails_xf/samples/why_yaml.rb
http://www.relevancellc.com/sample:
  user: {username: stu, homepage: http://blogs.relevancellc.com}
```

YAML 中没有特殊的命名空间构造，因为作用域提供了足够的机制。在前面的文档中，*user* 属于 http://www.relevancellc.com/sample。将“belongs to”（属于）替换为“is in the namespace”（在命名空间中）只是一个措辞问题。

从 YAML 转换为 Ruby 对象很容易：

```
irb(main):001:0> require 'yaml'
=> true
irb(main):002:0> YAML.load("{username: stu}")
=> {"username"=>"stu"}
```

或者从 Ruby 对象转换为 YAML：

```
irb(main):003:0> YAML.dump 'username'=>'stu'
=> "--- \nusername: stu"
```

开头的 `-- \n` 是 YAML 文档分隔符。这是可选的，我们不会在 Rails 配置文件中使用它。有关此处未涵盖的 YAML 构造，请参阅下一页的旁注。

YAML 序列中的项目以 `-` 为前缀：

-   one
-   two
-   three



### 数据格式：更多复杂性

对于 Rails 的配置，你可能在本章之外永远不需要 YAML 知识。但是，如果你深入钻研 YAML 作为一种通用数据语言，你会发现相当多的复杂性。以下是几个复杂性领域，同时也包含了 XML 对相同问题的处理方式以供比较：

| 复杂性 | YAML 方式 | XML 方式 |
| :--- | :--- | :--- |
| 空白符 | 恼人的规则 | 恼人的规则 |
| 重复数据 | 别名和锚点 | 实体，SOAP 第5节 |
| 映射到编程语言类型 | 类型家族 | XML Schema，各种数据绑定 |

如果你正在对数据格式做出架构决策，你需要理解这些问题。对于 YAML，一个不错的起点是 YAML Cookbook（*YAML 速查手册*）。
http://yaml4r.sourceforge.net/cookbook/

还有一种序列的一行语法，从 Ruby 的角度来看，简直方便到了极点。单行 YAML 序列也是一个合法的 Ruby 数组：

```
irb(main):015:0> YAML.load("[1, 2, 3]")
=> [1, 2, 3]
irb(main):016:0> YAML.dump [1,2,3]
=> "--- \n- 1\n- 2\n- 3"
```

不过，要小心有意义的空白符！如果你省略了它，你会大吃一惊：

```
irb(main):018:0> YAML.load("[1,2,3]")
=> [123]
```

由于缺少了每个逗号后的空格，所有元素都被压缩在了一起。YAML 对空白符很挑剔，这是出于对一种传统的尊重，即标记语言必须有反直觉的空白符规则。使用 YAML，有两件事要记住：

-   任何时候你看到一个使格式更美观的单个空格字符，这个空白符对 YAML 很可能就是有意义的。这是 YAML 鼓励世界变得更美的方式。
-   制表符是非法的。在你的编辑器中禁用它们。

如果你在 Rails 环境中运行，YAML 会更容易。YAML 库会被自动导入，并且所有对象都会获得一个 `to_yaml()` 方法：

```
$ script/console
Loading development environment.
>> [1,2,3].to_yaml
=> "--- \n- 1\n- 2\n- 3"
>> {'hello'=>'world'}.to_yaml
=> "--- \nhello: world"
```

在许多情况下，YAML 的序列化语法看起来非常像某种（假想的）脚本语言中用于创建哈希或数组的字面语法。这不是偶然的。YAML 与脚本语法的相似性使得 YAML 更易于阅读、编写和解析。为什么不将这种相似性推向逻辑极限，创建一种也是某种语言的有效源代码的数据格式呢？JSON 正是这样做的。

#### 9.4 JSON 和 Rails

JavaScript 对象表示法（JSON）是一种轻量级的数据交换格式，由 Douglas Crockford 开发。JSON 对 Web 程序员有几个相关的优势。JSON 是合法 JavaScript 代码的一个子集，这意味着 JSON 可以在任何支持 JavaScript 的 Web 浏览器中被求值。以下是几个 JSON 的示例。首先，一个数组：

```
authors = ['Stu', 'Justin']
```

这里是一个名称/值对的集合：

```
prices = {lemonade: 0.50, cookie: 0.75}
```

除非你严重睡眠不足，你可能会说：“这看起来几乎和 YAML 一模一样。”没错。JSON 是 JavaScript 的一个合法子集，也是 YAML 的一个合法子集（几乎）。JSON 比 YAML 简单得多——不要指望能找到类似 YAML 的锚点和别名那样的东西。事实上，整个 JSON 格式在 http://www.json.org 的一个简短网页中就有记录。

JSON 作为数据格式，对于将被支持 JavaScript 的客户端消费的 Web 服务非常有用，并且在 Ajax 应用程序中特别流行。

Rails 扩展了 Ruby 的核心类，提供了一个 `to_json` 方法：

```
$ script/console
Loading development environment.
>> "hello".to_json
=> "\"hello\""
>> [1,2,3].to_json
=> "[1, 2, 3]"
>> {:lemonade => 0.50}.to_json
=> "{\"lemonade\": 0.5}"
```

如果你需要从 JSON 转换回 Ruby 对象，你可以按照第 9.3 节“YAML 与 XML 比较”（第 261 页）中描述的那样，将它们作为 YAML 来解析。在某些边界情况下，你需要确保你的 YAML 是合法的 JSON；详情请参阅 _why 的博客文章⁴。

JSON 和 YAML 对于全新项目来说非常棒，但许多开发者已经致力于现有的 XML 架构。由于 XML *看起来*不像程序源代码，因此在 XML 和编程语言结构之间转换是一个有趣的挑战。

接下来，我们将转向这个挑战，即 XML 解析。

#### 9.5 XML 解析

要从应用程序中使用 XML，你需要处理 XML 文档，将其转换为某种运行时对象模型。这个过程称为 *XML 解析*。Java 和 Ruby 都提供了几种不同的解析 API。

Ruby 的标准库包括 REXML，这是一个最初基于名为 Electric XML 的 Java 实现的 XML 解析器。REXML 功能丰富，包括 XPath 1.0 支持，以及树、流、SAX2、拉取式（pull）和轻量级 API。本节将展示几个使用 REXML 读写 XML 的示例。

Rails 程序在编写 XML 时还有另一个选择。Builder 是一个用于编写 XML 的专用库，将在第 9.7 节“使用 Builder 创建 XML”（第 276 页）中介绍。

4. http://redhanded.hobix.com/inspect/jsonCloserToYamlButNoCigarThanksAlotWhitespace.html

接下来的几个示例将解析这个简单的 Ant 构建文件：

```
<project name="simple-ant" default="compile">
  <target name="clean">
    <delete dir="classes"/>
  </target>
  <target name="prepare">
    <mkdir dir="classes"/>
  </target>
  <target name="compile" depends="prepare">
    <javac srcdir="src" destdir="classes"/>
  </target>
</project>
```

每个示例都将演示一种不同的方法来完成一个简单的任务：提取具有 `name` 和 `depends` 属性的 `Target` 对象。

##### 推送式解析

首先，我们来看一个 Java SAX（简单 API for XML）实现。SAX 解析器是“推送式”解析器；你提供一个回调对象，解析器通过该对象的各种回调方法推送数据：

```java
public Target[] getTargets(File file)
        throws ParserConfigurationException, SAXException, IOException {
    final ArrayList al = new ArrayList();
    SAXParserFactory f = SAXParserFactory.newInstance();
    SAXParser sp = f.newSAXParser();
    sp.parse(file, new DefaultHandler() {
        public void startElement(String uri, String lname,
                                 String qname, Attributes attributes)
                                 throws SAXException {
            if (qname.equals("target")) {
                Target t = new Target();
                t.setDepends(attributes.getValue("depends"));
                t.setName(attributes.getValue("name"));
                al.add(t);
            }
        }
    });
    return (Target[]) al.toArray(new Target[al.size()]);
}
```

这个 Java 示例依赖于一个 `Target` 类，这是一个简单的 JavaBean（未展示）。

一个 REXML SAX 方式的示例如下：

```ruby
def get_targets(file)
  targets = []
  parser = SAX2Parser.new(file)
  parser.listen(:start_element, %w{target}) do |u,l,q,atts|
    targets << {:name=>atts['name'], :depends=>atts['depends']}
  end
  parser.parse
  targets
end
```

尽管它们实现了相同的 API，但 Ruby 和 Java 的方法有两个显著的区别。Java 实现使用工厂模式，而 Ruby 实现直接实例化解析器。Java 版本使用匿名内部类，而 Ruby 版本使用代码块。

这些语言问题分别在第 272 页的 *Joe 问...* 和第 92 页的第 3.9 节“函数”中讨论。这些差异在其他 XML 解析器中也会重现，但我们不会再提及。

还有一个较小的区别。Ruby 版本利用了 Ruby 许多*快捷符号*之一。`%w` 快捷符号提供了一种创建单词数组的简单语法。例如：

快捷符号

```
irb(main):001:0> %w{these are words}
=> ["these", "are", "words"]
```

`%w` 语法使得 Ruby 的 `start_element` 能够方便地接受第二个参数，即我们感兴趣的元素。Ruby 版本没有监听所有元素，而是只查找我们关心的 `<target>` 元素：

```ruby
parser.listen(:start_element, %w{target}) do |u,l,q,atts|
```

##### 拉取式解析

拉取式解析器与推送式解析器相反。你不是实现一个回调 API，而是显式地向前遍历 XML 文档。当你访问每个节点时，你可以调用访问器方法来获取有关该节点的更多信息。



在Java中，拉解析器被称为XML流式API（StAX）。StAX并非J2SE的一部分，但你可以从Java社区进程网站上下载。⁵ 以下是getTargets()的StAX实现：

```java
public Target[] getTargets(File f)
        throws XMLStreamException, FileNotFoundException {
    XMLInputFactory xif = XMLInputFactory.newInstance();
    XMLStreamReader xsr = xif.createXMLStreamReader(new FileInputStream(f));
    final ArrayList al = new ArrayList();
    for (int event = xsr.next();
         event != XMLStreamConstants.END_DOCUMENT;
         event = xsr.next()) {
        if (event == XMLStreamConstants.START_ELEMENT) {
            if (xsr.getLocalName().equals("target")) {
                Target t = new Target();
                t.setDepends(xsr.getAttributeValue("", "depends"));
                t.setName(xsr.getAttributeValue("", "name"));
                al.add(t);
            }
        }
    }
    return (Target[]) al.toArray(new Target[al.size()]);
}
```

与SAX示例不同，StAX版本通过调用`next()`（第6行）显式地遍历文档。然后，我们通过将事件值与一个或多个已知常量进行比较（第9行），来检测我们是否关心当前的解析器事件。

以下是get_targets()的REXML拉解析版本：

```ruby
def get_targets(file)
    targets = []
    parser = PullParser.new(file)
    parser.each do |event|
        if event.start_element? and event[0] == 'target'
            targets << {:name => event[1]['name'], :depends => event[1]['depends']}
        end
    end
    targets
end
```

与StAX示例一样，REXML版本也显式地遍历文档节点。当然，REXML版本利用了Ruby的`each()`（第4行）。StAX提供了事件编号和用于比较的已知常量，而REXML版本则提供了一个实际的事件对象，该对象具有布尔访问器，例如用于不同事件类型的`start_element?`（第5行）。

尽管它们的API不同，推送解析器和拉解析器有很多共同之处。它们都朝一个方向移动，即向前遍历文档。如果你可以逐个处理节点，而不需要文档其他地方的内容或状态，那么这可能是高效的。如果你需要随机访问文档节点，你可能会想要使用树解析器，接下来我们将讨论这个。

### 树解析

树解析器将XML文档表示为内存中的树结构，通常会加载整个文档。树解析器允许比推送解析器更强大的导航，因为你可以随机访问整个文档。另一方面，树解析器的开销往往更大，并且对于简单的操作来说可能有些大材小用。

树解析器的API有两种风格：DOM和其他所有。文档对象模型（DOM）是W3C规范，旨在与编程语言无关。许多编程语言也提供树解析API，以更好地利用特定语言的特性。以下是使用Java内置DOM支持实现的build.xml示例：

```java
public Target[] getTargets(File file) throws Exception {
    DocumentBuilderFactory dbf = DocumentBuilderFactory.newInstance();
    DocumentBuilder db = dbf.newDocumentBuilder();
    Document doc = db.parse(file);
    NodeList nl = doc.getElementsByTagName("target");
    Target[] targets = new Target[nl.getLength()];
    for (int n = 0; n < nl.getLength(); n++) {
        Target t = new Target();
        Element e = (Element) nl.item(n);
        t.setDepends(e.getAttribute("depends"));
        t.setName(e.getAttribute("name"));
        targets[n] = t;
    }
    return targets;
}
```

Java版本在第5行使用`getElementsByTagName()`查找节点。返回的值是一个`NodeList`，这是DOM特有的类。由于DOM与语言无关，它不支持Java的迭代器，遍历节点需要一个**for**循环（第7行）。

接下来，使用REXML的树API，代码如下：

```ruby
def get_targets(file)
    targets = []
    Document.new(file).elements.each("//target") do |e|
        targets << {:name => e.attributes["name"],
                    :depends => e.attributes["depends"]}
    end
    targets
end
```

REXML并不遵循DOM标准。相反，`elements()`方法返回一个支持XPath的对象。在XPath中，表达式`//target`匹配所有名为`target`的元素。建立在XPath之上，迭代可以像普通的Ruby风格那样使用`each()`（第3行）执行。

当然，Java也支持XPath，正如你将在下一节中看到的。

### XPath

XML文档具有层次结构，类似于计算机上的文件系统。文件系统有标准的表示法来寻址特定文件。例如，`path/to/foo`指的是`path`目录下`to`目录中的`foo`文件。更好的是，shell程序使用通配符一次寻址多个文件：`path/*`指的是`path`目录下包含的所有文件。

XML路径语言（XPath）为XML带来了路径寻址。XPath是W3C推荐的用于寻址XML文档部分的标准（参见http://www.w3.org/TR/xpath.html）。

上一节展示了一个简单的XPath示例，使用`//target`选择所有`<target>`元素。我们在这里的目的是展示如何使用Java和Ruby访问XPath API，而不是学习XPath语言本身。尽管如此，我们还是觉得有必要选择一个稍微有趣一点的例子。

##### 乔问...
**为什么Java XML示例这么冗长？**

Ruby的XML示例如此简洁，你不得不怀疑其中是否有玄机。Ruby的XML API是不是缺少了什么重要的东西？

Java版本有而Ruby版本完全缺失的，是抽象工厂。许多Java API通过抽象工厂来暴露其关键对象。我们不是说`new Document`，而是说`DocumentBuilderFactory.someFactoryMethod()`。在这种上下文中，工厂方法的目的是保持我们的选择余地。如果我们以后想切换实现，换成不同的解析器，我们可以重新配置工厂而不需要更改一行代码。另一方面，调用`new`会限制你的选择。说`new Foo()`会给你一个Foo，就是这样。你不能改变主意，去获得Foo的子类或用于测试的模拟对象。

Ruby语言的设计使得抽象工厂通常是不必要的，原因有三：

- 在Ruby中，`new`方法可以返回你想要的任何东西。最重要的是，`new`可以返回不同类的实例，所以现在选择`new`不会限制你的选择。
- Ruby对象是鸭子类型的（参见第3.7节，鸭子类型，第89页）。由于对象是由它们能做什么定义的，而不是由它们叫什么名字定义的，所以更容易改变主意，让一种对象代替另一种。
- Ruby类是开放的。现在选择Foo不会限制你以后的选择，因为你总是可以重新打开Foo并调整它的行为。

在Java中，必须在抽象工厂和`new`之间做出选择，这损害了敏捷性。敏捷的一个核心主题是“构建你现在需要的，并且能够轻松地演进到你下周发现需要的东西。”对于每一个新类，我们都必须做出一个重大的前期决策（BUFD，通常也称为BFUD）。“它以后需要可插拔的实现吗？”如果需要，就使用工厂。如果不需要，就调用`new`。一门语言避免的BUFD越多，就越容易实现敏捷。在Java的辩护方面，你可以通过几种方式避免抽象工厂带来的困境。你可以跳过工厂，在幕后使用委托来选择替代实现。一个很好的例子是JDOM（http://www.jdom.org），它比J2SE API更容易使用。使用面向切面编程（AOP），你可以通过编织新的决策来撤销过去的决策。使用依赖注入（DI），你可以将配置选择完全从代码中提取出来。更多关于这方面的阅读指针在本章末尾的参考文献部分。

⁵ http://jcp.org/aboutJava/communityprocess/final/jsr173/index.html



#### 9.6 Ruby XML 输出

以下 Java 程序用于查找所有 `depends` 属性为 `prepare` 的 `<target>` 元素的名称：

Download code/java_xl/src/xml/XPathDemo.java

```java
public String[] getTargetNamesDependingOnPrepare(File file)
     throws Exception
{
    DocumentBuilderFactory dbf = DocumentBuilderFactory.newInstance();
    DocumentBuilder db = dbf.newDocumentBuilder();
    Document doc = db.parse(file);
    XPathFactory xpf = XPathFactory.newInstance();
    XPath xp = xpf.newXPath();

    NodeList nl = (NodeList) xp.evaluate("//target[@depends='prepare']/@name",
        doc, XPathConstants.NODESET);

    String[] results = new String[nl.getLength()];
    for (int n=0; n<nl.getLength(); n++) {
        results[n] = nl.item(n).getNodeValue();
    }
    return results;
}
```

Java 的 XPath 支持建立在其 DOM 支持之上，因此大部分代码应该看起来很熟悉。从第 4 行开始，你会看到几行工厂代码用于创建相关的 DOM 和 XPath 对象。方法的实际业务逻辑在第 10 行执行 XPath 表达式时进行。结果以 NodeList 的形式返回，因此第 13 行开始的迭代也没有什么新意。

Ruby 的 XPath 代码也建立在你已经见过的树 API 之上：

Download code/rails_xl/samples/xml/xpath_demo.rb

```ruby
def get_target_names_depending_on_prepare(file)
    XPath.match(Document.new(file),
                "//target[@depends='prepare']/@name").map do |x|
        x.value
    end
end
```

就是这样。只有一行代码。Ruby 中的 XPath API 非常实用，没有样板代码。事实上，语法可以更紧凑，如下一页的侧边栏所示。

##### Symbol#to_proc 技巧

你可能会觉得这个 Ruby XPath 示例有点冗长：

```ruby
def get_target_names_depending_on_prepare(file)
  XPath.match(Document.new(file),
              "//target[@depends='prepare']/@name").map do |x|
    x.value
  end
end
```

Rails 团队也这么认为，并提供了另一种调用代码块时使用的语法：

```ruby
XPath.match(Document.new(file),
            "//target[@depends='prepare']/@name").map(&:value)
```

新语法 `&:value` 利用了 Ruby 的另一种传递代码块的语法，通过传递一个显式的 Proc 对象。（Proc 是一个作为类实例化的代码块，因此你可以用普通的 Ruby 方式操作它。）当然，`:value` 不是一个 Proc；它是一个 Symbol！Rails 通过定义一个从 Symbol 到 Proc 的隐式转换来巧妙处理这一点：

```ruby
class Symbol
  def to_proc
    Proc.new { |*args| args.shift.__send__(self, *args) }
  end
end
```

Symbol#to_proc 技巧很有趣，因为它展示了 Ruby 的一个重要方面。Ruby 语言鼓励修改其语法。像 Rails 团队这样的框架设计者不必接受 Ruby 的“原样”。他们可以调整语言以满足自己的需求。

配置通常是只读的，但如果你将 XML 用于用户可编辑的数据，你将需要修改 XML 文档并将其序列化回文本。Java 和 Ruby 都在它们的树 API 中内置了修改功能。这是一个使用 DOM 从头开始构建 XML 文档的 Java 程序：

Download code/java_xl/src/xml/DOMOutput.java

```java
DocumentBuilderFactory dbf = DocumentBuilderFactory.newInstance();
DocumentBuilder db = dbf.newDocumentBuilder();
Document doc = db.newDocument();
Element root = doc.createElement("project");
root.setAttribute("name", "simple-ant");
doc.appendChild(root);
Element target = doc.createElement("target");
target.setAttribute("name", "compile");
root.appendChild(target);
return doc;
```

在样板工厂代码之后，使用 DOM 创建文档简化为三个步骤：

1.  使用第 4 行的 `createElement()` 等方法创建元素。
2.  使用第 5 行的 `setAttribute()` 等方法添加属性。
3.  使用第 6 行的 `appendChild()` 等方法将创建的元素附加到文档中的特定节点。

REXML 方法类似：

Download code/rails_xl/samples/xml/dom_output.rb

```ruby
root = Element.new("project", Document.new)
root.add_attribute("name", "simple-ant")
Element.new("target", root).add_attribute("name", "compile")
```

REXML API 提供了相同的三个步骤：创建、添加属性和附加到文档。然而，你可以结合创建和附加，如第 1 行所示。如果你真的大胆，你甚至可以结合所有三个步骤，如第 3 行所示。

内存中的 XML 文档通常被序列化为文本形式以进行存储或传输。在序列化 XML 时，你可能希望配置多个方面，例如使用空白使文档更易于人类阅读。

在 Java 中，你可以通过设置 Transformer 属性来控制 XML 输出：

Download code/java_xl/src/xml/DOMOutput.java

```java
TransformerFactory tf = TransformerFactory.newInstance();
Transformer tform = tf.newTransformer();
tform.setOutputProperty(OutputKeys.INDENT, "yes");
tform.transform(new DOMSource(doc), new StreamResult(System.out));
```

在第 2 行，对 `newTransformer()` 的无参调用请求一个“无操作”转换器。（我们仅将转换器用于格式化，而不是用于执行更令人兴奋的操作，如 XSLT 转换。）第 3 行对 `setOutputProperty()` 的调用指定我们希望在输出中获得人类可读的缩进。

REXML 版本直接在文档本身上公开输出选项：

Download code/rails_xl/samples/xml/dom_output.rb

```ruby
root.document.write STDOUT, 2
```

`write()` 调用接受一个可选的第二个参数，用于设置缩进级别。

DOM 和 REXML 都是通用的、低级的 API。对于重要的 XML 应用程序，例如调用或实现 Web 服务，通常最好不直接使用这些 API。相反，你应该使用本章开头讨论的用于 REST 和 SOAP 的更高级 API。对于快速简便地输出序列化 XML 数据，Rails 程序员还有另一个选择，根本不使用底层树 API：Builder，接下来我们将讨论它。

#### 9.7 使用 Builder 创建 XML

Jim Weirich 的 Builder 库与 Rails 捆绑，或可通过以下方式单独安装：

```
gem install builder
```

Builder 利用 Ruby 和 XML 之间的两种对称性，使构建 XML 文档变得轻而易举：

*   Ruby 类可以响应事先未知的任意方法，就像 XML 文档可能有事先未知的元素一样。
*   Ruby 和 XML 都有自然的嵌套结构：XML 的元素/子元素关系和 Ruby 的代码块语法。

要理解第一种对称性，让我们考虑“Hello World”的 Builder 风格。我们将使用 `script/console`，因为 Rails 预加载了 Builder，而 `irb` 没有：

```
$ script/console
Loading development environment.
>> b = Builder::XmlMarkup.new(:target=>STDOUT, :indent=>1)
<inspect/>
>> b.h1 "Hello, world"
<h1>Hello, world</h1>
```

从第 5 行可以推断出，XmlMarkup 的实例使用方法名作为元素名，并将字符串参数转换为元素内的文本内容。当然，所有方法的集合是有限的：

```
>> Builder::XmlMarkup.instance_methods.size
=> 17
```

显然，这 17 个方法中必须有一个是 `h1()`，其他方法必须对应其他常用标签名。让我们通过查找 Builder *不*支持的标签名来测试这个假设：

```
>> b.foo "Hello, World!"
<foo>Hello, World!</foo>
>> b.qwijibo "Hello, World!"
<qwijibo>Hello, World!</qwijibo>
>> b.surely_this_will_not_work "Hello, World"
<surely_this_will_not_work>Hello, World</surely_this_will_not_work>
```

这是怎么回事？XmlMarkup 使用 Ruby 的 `method_missing()` 钩子来动态响应任何合法的 Ruby 方法名。因此，XmlMarkup 可以处理你可能想创建的几乎所有 XML 元素名。

让我们创建本章一直使用的 `build.xml` 示例。首先，我们需要为元素添加属性。Builder 允许你通过传递一个可选的哈希参数来做到这一点：

```
>> b.project "", :name=>'simple-ant', :default=>'compile'
<project default="compile" name="simple-ant"></project>
```

接下来，我们需要某种方式将一个元素嵌套在另一个元素中。Ruby 的代码块语法非常适合这项任务。不要为元素内容传递初始字符串参数，而是传递一个代码块来生成元素内容：

```
>> b.project :name=>'simple-ant', :default=>'compile' do
?>   b.target :name=>'clean'
>> end
<project default="compile" name="simple-ant">
  <target name="clean"></target>
</project>
```

在 `script/console` 输出中，为了清晰起见，我们省略了返回值行（`=> ...`），除非它们直接相关。



### Ruby 的块赋予程序一种嵌套结构，这种结构恰好映射了（格式良好）XML 输出的嵌套层次。当我们编写一个程序来生成完整的 build.xml 示例时，这一点会变得更加明显：

```ruby
require 'rubygems'
require_gem 'builder'
b = Builder::XmlMarkup.new :target=>STDOUT, :indent=>1
b.project :name=>"simple-ant", :default=>"compile" do
  b.target :name=>"clean" do
    b.delete :dir=>"classes"
  end
  b.target :name=>"prepare" do
    b.mkdir :dir=>"classes"
  end
  b.target :name=>"compile", :depends=>"prepare" do
    b.javac :srcdir=>'src', :destdir=>'classes'
  end
end
```

这会输出：

```xml
<project name="simple-ant" default="compile">
  <target name="clean">
    <delete dir="classes"/>
  </target>
  <target name="prepare">
    <mkdir dir="classes"/>
  </target>
  <target name="compile" depends="prepare">
    <javac srcdir="src" destdir="classes"/>
  </target>
</project>
```

Builder 已完全集成到 Rails 中。要在 Rails 视图中使用 Builder，只需将模板文件扩展名从 `.rhtml` 改为 `.rxml` 即可。

#### 9.8 治愈你的数据难题

在本章中，我们回顾了三种替代数据格式：YAML、JSON 和 XML。选择是件好事，但有时过多的选择会让人应接不暇。将这三种替代格式与两种不同的语言选择（对于本书读者而言，即 Java 和 Ruby）结合起来，再加上几十个开源和商业项目，你可能会头疼不已。现在，我们将提供五片“阿司匹林”——五条具体建议来缓解这种痛苦。

##### 阿司匹林 #1：对于大型 XML 问题，优先选择 Java

在撰写本文时，Java 对 XML 的支持远比 Ruby 全面。本书不涵盖模式验证、XSLT 或 XQuery，因为 Ruby 对它们的支持微乎其微。（你可以通过调用原生库的开源项目来使用它们，但我们总得划定一个界限）。

理解 *为什么* Ruby 对 XML 的支持不如 Java 也很重要。原因有二：

- Java 和 XML 同步发展成熟。在 XML 的整个生命周期中，许多创新工作都是在 Java 中完成的。
- 另一方面，Ruby 程序员长期以来更偏爱 YAML（以及最近的 JSON）。

请注意，这两个因素与语言或运行时特性无关，更多是关于程序员文化。我们相信动态语言与任何可扩展数据格式的契合度更自然，未来最好的 XML 支持将会出现在动态语言中。

但那是未来的事。目前，对于大型 XML 问题，优先选择 Java。如何识别一个“大型问题”？如果你认为遇到了性能问题，编写一个基准测试来评估 *你代表性的数据*，你很快就能知道。如果你需要特定的 API，用搜索引擎查找它。也许你会走运，找到一些自本文撰写以来已经演化出的新选择。

##### 阿司匹林 #2：避免使用 DOM

DOM 很丑陋。我们在本章中引用 DOM，是因为它是 Java 程序员应该了解的一个常见基线。把 DOM 放在“学了挺好但永远用不上”的清单上吧。如果你必须在 Java 中使用树形 API，至少使用 JDOM ([www.jdom.org](http://www.jdom.org))。

> 我们其实并不真的认为 DOM 学了挺好，但假装这么想能让我们对浪费的时光感觉好受些。

##### 阿司匹林 #3：对于配置，优先选择 YAML 而非 XML

正如我们在第 9.3 节“YAML 与 XML 比较”（第 261 页）中所讨论的，XML 给配置文件带来了不必要的文档包袱，例如元素与属性之间的区别。命名空间让事情变得更糟。

当然，我们并不要求你在已有 XML 方案可行的情况下，放弃当前项目去编写一个 YAML 配置解析器。我们倾向于在 XML 已经根深蒂固的地方容忍它。

##### 阿司匹林 #4：尽可能保持 RESTful 风格

REST 和 SOAP 并非完全不兼容。REST 处理 HTTP 头、动词和格式协商。SOAP 使用 HTTP 是因为 HTTP 就在那里，但它将自身的语义保留在 SOAP 特有的头信息中。这种分离意味着，一个精心设计的服务可以同时使用 SOAP 并且保持 RESTful 风格。不幸的是，鉴于当今工具的状态，你需要对 SOAP 和 REST 都有相当详细的了解才能做到这一点。

另一个选择是为你的服务提供两个接口：一个基于 SOAP，一个遵循 RESTful 风格。

##### 阿司匹林 #5：尽可能在最高可行的抽象层次上工作

XML API，无论是基于树的、推送式还是拉取式，都是 XML 编程的汇编语言。大多数时候，你应该能够在更高的层次上工作。如果你想要的高层次抽象还不存在，那就创建它。即使你只使用它一次，高层次的方法也可能比继续直接处理数据更快、更容易实现。

XML、JSON 和 YAML 共享共同的目标：标准化数据格式，使应用开发者无需浪费时间在读写专有格式上。由于这些数据格式是通用的，它们不施加任何固定类型。（这就是人们说 XML 是一种元格式的意思）。开发者随后可以开发特定领域的格式，例如用于网页的 XML 方言 XHTML。

Web 服务将极大地扩展计算机之间的通信量。因此，我们对 Web 的思维模式正在改变。一个网站不再是一个整体性的实体，从某个地方的单个服务器（或一排服务器）提供服务。Web 应用程序将越来越多地把其部分工作委托给其他 Web 应用程序，将这些附属应用程序作为 Web 服务来调用。这主要是一件好事，但它将给开发者带来更大的压力，要求他们确保 Web 应用程序的安全性。在下一章，我们将探讨如何保护 Rails 应用程序的安全。

#### 9.9 资源

**Builder 对象**.........one stepback.org/index.cgi/Tech/Ruby/BuilderObjects.rdoc
Jim Weirich 的原始博客文章，解释了他创建 Builder 的原因和方式。说明了如何使用 `instance_eval()` 技巧让构建器方法在正确的上下文中执行。

**使用 Ruby 和 Builder 创建 XML**... ... http://www.xml.com/pub/a/2006/01/04/creating-xml-with-ruby-and-builder.html
Michael Fitzgerald 对 Builder 的快速介绍。

**AOP 中的设计模式**....................http://www.cs.ubc.ca/~jan/AODPs
Jan Hannemann 认为设计模式依赖于语言。使用 AspectJ，许多 Java 设计模式可以变成库调用：“对于 [GoF 模式中的] 12 个，我们开发了可重复使用的实现，可以作为库模式方面集成到软件系统中。” 包含方面的源代码。

**JSON 简介**........................................http://www.json.org/
JSON 的官方网站。JSON 非常简单，没有太多可说的，但这里说尽了。包括 JSON 解析器 (www.json.org/js.html) 以及关于为什么你可能更喜欢使用它而不是依赖 JavaScript eval() 的讨论。

**控制反转与依赖注入模式**... ... http://www.martinfowler.com/articles/injection.html
Martin Fowler 对 IoC 和 DI 的精彩介绍。

**JDOM：使命**.............................http://www.jdom.org/mission/index.html
阐述了为何要摆脱抽象工厂，以及如何用 JDOM 完成工作：“没有令人信服的理由让操作 XML 的 Java API 变得复杂、棘手、不直观或令人头疼。”

**Rails、SOAP4R 和 Java**... ... http://ola-bini.blogspot.com/2006/08/rails-soap4r-and-java.html
Ola Bini 描述了如何让 SOAP4R 调用 Apache Axis Web 服务。他必须经历的曲折过程令人沮丧，但他还是很快就实现了互操作。

**REXML**.........................http://www.germane-software.com/software/rexml/
REXML 的官方网站。包含一个教程，你可以在其中通过示例学习 REXML 的许多功能。

**YAML 不是标记语言**........................http://www.yaml.org
YAML 的官方网站。YAML 包含的复杂性远超本章所讨论的内容，本网站是你的向导。我们发现参考卡片 (http://www.yaml.org/refcard.html) 特别有用。



## 第10章

安全性

Web应用程序管理着海量的重要数据。保护这些数据的安全是一个复杂且多层面的问题。Web应用程序必须确保私人数据保持私密，并且只有经过授权的人员才能执行事务。

谈到安全性，Java和Ruby on Rails这两个Web框架有一个很大的共同点：*各家的实现方式各不相同*。在应用架构的各个方面中，恐怕没有哪个部分会像安全方案那样存在如此大的差异。我们甚至无法开始涵盖所有不同的方法，因此在本章中，我们选择了我们认为具有代表性的、高质量的方法。对于Java方面，我们将介绍如何使用流行的开源框架Acegi来保护Struts应用程序的安全。为了减少手工编码量，我们再次使用AppFuse来生成样板配置。对于Ruby和Rails，我们将介绍两个插件：acts_as_authenticated和Authorization。

我们将首先关注传统的认证（authn）和授权（authz）。认证步骤是询问“你是谁？”，而授权步骤是询问“你能做什么？”。在这个基础之上，我们将从攻击者的视角来看待安全问题。对于攻击者可能利用的潜在漏洞列表，我们将使用开放式Web应用程序安全项目（OWASP）的Top 10项目。对于十大Web安全漏洞中的每一个，我们将在Ruby on Rails中介绍你可以采取的预防措施。

### 10.1 使用acts_as_authenticated插件进行认证

Ruby on Rails应用程序通常使用一个或多个开源*插件*来保障安全。Rails插件是可重用的代码，安装在Rails应用程序的vendor/plugins目录中。可能最受欢迎的安全插件是acts_as_authenticated，它提供以下功能：

- 基于表单的HTTP基本认证
- 一个会话范围内的用户对象
- 使用哈希Cookie实现跨会话的“记住我”功能
- 入门级RHTML表单

配置认证的步骤很简单：

1. 安装认证库。
2. 指定哪些资源需要认证。
3. 指定登录、注销和重定向的导航流程。
4. 配置用户名和密码数据库。

安装Acegi就是将JAR文件放到正确位置，AppFuse会自动完成这一点。安装acts_as_authenticated将在下一页的侧边栏中描述。

Acegi安全最常用的形式是使用一个Servlet过滤器来保护任何需要认证的资源。要配置这个过滤器，你需要将过滤器添加到web.xml中：

```
Download code/appfuse_people/web/WEB-INF/web.xml

<filter>
  <filter-name>securityFilter</filter-name>
  <filter-class>org.acegisecurity.util.FilterToBeanProxy</filter-class>
  <init-param>
    <param-name>targetClass</param-name>
    <param-value>org.acegisecurity.util.FilterChainProxy</param-value>
  </init-param>
</filter>
```

接下来，让web.xml引入Spring上下文文件security.xml，以便在运行时可以使用filterChainProxy bean：

```
Download code/appfuse_people/web/WEB-INF/web.xml

<context-param>
  <param-name>contextConfigLocation</param-name>
  <param-value>/WEB-INF/applicationContext-*.xml,/WEB-INF/security.xml</param-value>
</context-param>
```

### 安装acts_as_authenticated插件

Rails插件安装到vendor/plugins目录中。只要你把文件放到那里，任何方式都可以。你可以从插件主页下载插件并解压到vendor/plugins目录。如果插件有公共的Subversion访问权限，你可以使用svn:external来始终保持最新版本。

为了使过程更简单，许多插件被部署到Web上，因此可以通过script/plugin命令进行安装。acts_as_authenticated就是这样一个插件，因此你只需输入以下两个命令即可：

```
script/plugin source http://svn.techno-weenie.net/projects/plugins/plugins
script/plugin install acts_as_authenticated
```

安装插件后，你需要为用户名、密码等创建数据表。以下两个命令将创建必要的ActiveRecord类以及将它们添加到数据库的迁移：

```
script/generate authenticated user account
rake migrate
```

在security.xml内部，指定哪些资源应该被过滤：

```
<bean id="filterChainProxy" class="org.acegisecurity.util.FilterChainProxy">
    <property name="filterInvocationDefinitionSource">
        <value>
            CONVERT_URL_TO_LOWERCASE_BEFORE_COMPARISON
            PATTERN_TYPE_APACHE_ANT
            /**=httpSessionContextIntegrationFilter, ... 7 more filter names
        </value>
    </property>
</bean>
```

其中/**是一个通配符，会过滤所有资源。

用户名和密码数据库是可配置的，涉及一些此处未显示的更多XML配置。

在使用Ruby的acts_as_authenticated时，你可以通过在控制器类中添加以下行来要求认证：

```
before_filter :login_required
```

如果你想只为某些操作要求认证，可以使用before_filter的标准选项。

例如，也许读取操作不需要认证，但更新操作需要：

```
Download code/rails_xt/app/controllers/people_controller.rb
before_filter :login_required, :except=>['index', 'list', 'show']
```

使用:except是一个很好的设计，因为你无需学习特定于安全的过滤器词汇。你可以使用已经熟悉的before_filter通用选项。

Acegi和acts_as_authenticated都支持“记住我”功能。启用此功能后，应用程序将生成一个Cookie，可用于自动登录用户。这营造了一种保持登录状态的错觉，即使在关闭和重新打开浏览器应用程序后也是如此。在两个框架中激活此类支持都非常简单。在Acegi中，“记住我”过滤器只是添加到filterChainProxy的过滤器列表中的另一个过滤器：

```
/**=...rememberMeProcessingFilter...
```

对于acts_as_authenticated，你在ApplicationController中添加一个过滤器：

```
before_filter :login_from_cookie
```

就是这样。AppFuse和acts_as_authenticated都自动安装了一些用于创建和管理登录的最基本表单。根据你的新账户创建策略，你可能需要修改或删除其中一些表单。现在认证已经就位，我们可以将用户信息附加到特定角色，并使用这些角色进行授权检查。

#### 10.2 使用Authorization插件进行授权

要进行授权，我们需要做以下事情：

1. 将授权与我们的认证策略关联起来。
2. 建立一些命名角色。
3. 将一些用户映射到角色。
4. 将某些操作或对象限制为特定角色。

对于Java方面，我们将继续使用Acegi来完成这些任务。对于Ruby on Rails，我们将使用另一个插件——Authorization插件。Acegi和Authorization都允许使用可插拔的认证策略。我们将为Java和Rails应用程序都使用基于数据库的方法。

##### Joe提问... 单点登录呢？

Ruby和Rails对SSO的支持不如Java世界。然而，也有一些亮点。如果你习惯在Java中使用中央认证服务（CAS），那么你很幸运。Ruby世界为Rails†提供了一个CAS过滤器和RubyCAS-Client。‡

如果你要与其他SSO提供商集成，可以将CAS实现作为起点。

- *. http://www.ja-sig.org/products/cas/
- †. http://opensource.ki.se/casauth.html
- ‡. http://rubyforge.org/projects/rubycas-client/

### 安装Authorization插件

按照在线说明*下载插件，然后将插件解压到你想要保护安全的Rails应用程序的vendor/plugins目录中。

由于我们使用数据库来存储角色，因此你需要生成并运行一个迁移：

```
script/generate role_model Role
rake db:migrate
```

完整的安装说明值得在线阅读；它们描述了本示例不需要的一些其他选项。

- *. http://www.writertopia.com/developers/authorization



#### 10.3 测试身份验证和授权

当您向 Rails 应用程序添加身份验证和授权支持时，通常会破坏已有的任何功能测试。这是因为功能测试会执行所有控制器代码，包括用于实现安全性的过滤器。

例如，当我们在前两节中为 People 和 Quips 添加身份验证和授权时，我们破坏了每一个调用安全操作的测试，总共破坏了十五个测试。

我们这里有两个问题。首先，我们希望能够独立于安全约束来测试控制器的逻辑。因此，我们希望有一组不包含任何安全过滤器的功能测试。其次，我们希望能够测试安全约束本身。此外，这两组测试都必须易于编写。否则，忙碌的开发者不会编写它们。如果一个应用程序除了安全性之外其他所有部分都是可测试的，那将是一种遗憾。

`acts_as_authenticated` 插件包含一个 `AuthenticatedTestHelper` 模块以简化安全测试。您可以通过将该模块混入 `test/test_helper.rb` 中的 `TestCase`，使 `AuthenticatedTestHelper` 对所有测试可用：

```ruby
class Test::Unit::TestCase
  include AuthenticatedTestHelper
end
```

`AuthenticatedTestHelper` 添加了几个新的测试方法。其中最有用的方法之一是 `login_as`。为了让我们的测试再次通过，我们只需 `login_as` 一个具有所有必要角色的账户。测试用例的 `setup` 方法是执行此操作的完美位置，因为它在每个测试之前运行：

```ruby
def setup
  @controller = PeopleController.new
  @request    = ActionController::TestRequest.new
  @response   = ActionController::TestResponse.new
  login_as(:quentin)
end
```

由于我们的身份验证和授权方法将用户和角色存储在数据库中，我们还需要将安全相关的表添加到测试夹具中。

例如，我们已经在 `QuipsController` 中使用了基于角色的安全性，因此功能测试将需要访问 `users`、`roles` 和 `roles_users`：

```ruby
class QuipsControllerTest < Test::Unit::TestCase
  fixtures :quips, :users, :roles, :roles_users
```

我们使用了先前的方法来修复 `QuipsController` 和 `PeopleController` 的十五个损坏的功能测试。修复总共需要五行更改的代码：

-   包含 `AuthenticatedTestHelper`（一行）
-   在两个测试类中添加 `login_as(:quentin)`（两行）
-   编辑同一两个测试类的夹具行（两行）

现在功能测试再次工作了，我们可以将注意力转向测试安全约束本身。`AuthenticatedTestHelper` 包含一个 `assert_requires_login` 方法，该方法检查特定的控制器调用是否被重定向到登录页面：

```ruby
assert_requires_login do |c|
  c.post :create, :quip => {}
end
```

请注意，此代码位于不同的测试类 `QuipsSecurityTest` 中，而不是 `QuipsControllerTest`。我们使用单独的测试类是因为 `QuipsControllerTest` 始终以 Quentin 的身份登录，而现在我们正在测试没有登录时会发生什么。您也可以使用 `assert_requires_login` 来测试 Aaron（一个普通人）缺乏允许创建 quip 的角色：

```ruby
assert_requires_login(:aaron) do |c|
  c.post :create, :quip => {}
end
```

这里的语法有点绕，`assert_requires_login(:aaron)` 实际上意味着“断言以 Aaron 的身份登录是不够的，您会被重定向回登录页面。”

与其测试重定向，您可能希望测试登录失败不会更改数据库。`AuthenticatedTestHelper` 提供了一个巧妙的 `assert_difference` 方法用于此类测试。`assert_difference` 接受三个参数：一个对象、一个方法名和一个差值（默认为 +1）。它还期望一个代码块。`assert_difference` 调用该方法，并在块执行后验证其值是否按指定的差值变化。

Acegi 和 Authorization 插件都比我们在此处展示的功能强大得多。两者都提供了将角色与特定对象关联的能力。Acegi 还有一个我们在其他地方未曾见过的不可思议的特性。因为它与 Web 层集成，使用简单的方法拦截以及 AspectJ 的切入点，Acegi 可以保护*几乎所有东西*。更好的是，您可以在应用程序中从头到尾使用相同的配置和角色。您可以使用相同的角色来保护 Web 端点、方法、对象以及您可以在 AspectJ 切入点中捕获的任何内容。对于最大、最棘手的问题，我们不会使用其他任何工具。

`acts_as_authenticated/Authorization` 插件组合也有其卓越之处：涉及的极少量的配置和代码。所需的配置数量比 Acegi 少一个数量级，并且没有分散在多个文件和语言中。这种简洁性也延伸到实现中。两个插件组合在一起的整个运行时代码量不到 1,000 行 Ruby 代码。安全相关的代码开发和维护成本很高，因此用少量代码实现大量功能是一个巨大的优势。

使用 Acegi，授权和认证组件通过 Spring 依赖注入连接：

```xml
Download code/appfuse_people/web/WEB-INF/security.xml

<bean id="filterInvocationInterceptor"
      class="org.acegisecurity.intercept.web.FilterSecurityInterceptor">
    <property name="authenticationManager" ref="authenticationManager"/>
```

使用 Authorization 插件，您为认证类添加注解以表明其用于授权：

```ruby
Download code/rails_xt/app/models/user.rb

class User < ActiveRecord::Base
  acts_as_authorized_user
```

由于我们将用户和角色存储在数据库中，角色的设置步骤可能看起来只是数据录入。然而，我们的自动化测试将需要示例数据，因此我们将介绍如何填充这些数据。AppFuse 会创建一个包含示例数据的 XML 文件：

```xml
Download code/appfuse_people/metadata/sql/sample-data.xml

<row>
    <value>1</value>
    <value>tomcat</value>
    <value>536c0b339345616c1b33caf454454d8b8a190d6c</value>
    <value>Tomcat</value>
    <value>User</value>
    <value></value>
    <value>Denver</value>
    <value>US</value>
```

此文件继续指定了几个用户和角色。然后 AppFuse 使用 dbunit Ant 任务来填充数据库。

当您在项目中安装 Authorization 时，它会自动创建一个角色夹具文件，我们可以编辑该文件以创建几个角色：

```yaml
Download code/rails_xt/test/fixtures/roles.yml

admin:
  id: 1
  name: admin
mortal:
  id: 2
  name: mortal
```

我们已经有名为 Quentin 和 Aaron 的示例用户，由 `acts_as_authenticated` 安装。

这是 Quentin：

```yaml
quentin:
  id: 1
  login: quentin
  email: quentin@example.com
  salt: 7e3041ebc2fc05a40c60028e2c4901a81035d3cd
  crypted_password: 00742970dc9e6319f8019fd54864d3ea740f04b1 # test
  created_at: <%= 5.days.ago.to_s :db %>
```

我们必须手动创建 `roles_users.yml` 夹具来填充关联用户和角色的连接表。我们将让 Quentin 成为管理员，Aaron 成为普通人：

```yaml
first:
  role_id: 1
  user_id: 1
second:
  role_id: 2
  user_id: 2
```

无需自定义 Rake 任务来加载这些安全对象。它们是简单的 ActiveRecord 模型，因此由 Rails 内置的标准 Rake 任务自动管理。

现在我们将进入核心问题：按角色保护资源。使用 Acegi，这是在一个 XML 文件中完成的。然而，其语法不是 XML，而是一种受 Apache Ant 启发的嵌入式模式语言：

```xml
<property name="objectDefinitionSource">
    <value>
        PATTERN_TYPE_APACHE_ANT
        /clickstreams.jsp*=admin
        /flushCache.*=admin
        /passwordHint.html*=ROLE_ANONYMOUS,admin,user
        /reload.*=admin
        /signup.html*=ROLE_ANONYMOUS,admin,user
        /users.html*=admin
        /*/*.html*=admin,user
    </value>
</property>
```

这些模式将 URL 限制为特定角色。我们相信这种语言在实现其自解释的目标方面是成功的。

使用 Authorization 插件，角色权限直接在控制器中分配。`permit` 代码没有使用纯 Ruby 代码，而是解析了一种旨在读起来像人类语言的小型语言。例如，控制器中的以下行将指定只有管理员可以编辑 Quips，而普通人只能查看它们：

```ruby
Download code/rails_xt/app/controllers/quips_controller.rb
READ_ACTIONS = %w(index list show)
permit 'admin or mortal', :only=>READ_ACTIONS
permit 'admin', :except=>READ_ACTIONS
```

与 Acegi 的模式语言一样，我们发现 Authorization 插件的小型语言也是自解释的。

您可以通过将测试夹具数据加载到开发数据库来测试授权保护是否有效。Rails 有一个专门用于此目的的内置任务。从 `rails_xt` 目录执行 `rake db:fixtures:load` 将清除开发数据库并用测试夹具替换其内容。加载夹具后，您可以运行 `script/server` 并导航到 `/quips`。如果您是 Quentin，您将拥有读/写权限，但作为 Aaron，您将只有只读权限。



方法作用于该对象，运行代码块，然后再次调用该对象上的方法，并检查与原始值的差异。你可以这样写：

```
assert_difference(Quip, :count, 0) do
  post :create, :quip => {}
end
```

换句话说，当你发布一条新的 `Quip` 时，`Quip.count` 保持不变（差异为0）。这是预期的行为，因为如果你未先登录，发布新 `Quip` 将会失败。虽然该方法随 `acts_as_authenticated` 一起打包提供，但 `assert_difference` 实际上是一个通用方法，你可能会在其他地方发现它同样有用。例如，Rails 的脚手架测试会验证 `create` 操作是否向数据库中插入了一行新记录：

```
def test_create
  num_people = Person.count
  post :create, :person => {}
  assert_response :redirect
  assert_redirected_to :action => 'list'
  assert_equal num_people + 1, Person.count
end
```

使用 `assert_difference`，这可以重构如下：

```
def test_create
  assert_difference(Quip, :count) do
    post :create, :quip => {:text=>'Test Quip'}
    assert_response :redirect
    assert_redirected_to :action => 'list'
  end
end
```

人们有时将安全性等同于我们刚刚描述的步骤，即为应用程序启用认证和授权。我们希望做得更远。与其仅仅在应用程序边缘附加安全性，不如将安全性作为一个贯穿设计、开发、部署和维护整个生命周期的普遍关注点。这是一个艰巨的任务，没有任何应用程序能够做到绝对安全。一个合理的正确方向是审视常见的 Web 安全漏洞，并探究在我们的应用程序中，哪里可以最有效地防止这些漏洞的发生。

#### 10.4 防范十大 Web 安全漏洞

开放式 Web 应用程序安全项目（OWASP）是一个非营利组织，提供免费的开源资源以寻找和对抗不安全的软件。其中一个资源是“十大项目”，它代表了一组安全专业人员对最关键的 Web 应用程序安全漏洞达成的共识。我们将依次介绍每一个漏洞，并展示如何将你对 Java 编码实践的理解转化为成功的 Ruby 防御措施。向大卫·莱特曼致歉，我们将从第一位开始，以打破悬念。

##### #1. 未验证的输入

攻击者可以篡改 HTTP 请求的任何部分：URL、查询字符串、请求头、请求体、Cookie 和表单数据。请求的所有部分都是用户输入，不能简单地信任。不验证输入的程序可能受到注入攻击，并可能泄露（或损坏）用户本不应访问的数据。

Java Web 框架和 Rails 都提供了声明式的验证机制来防范未验证的输入。例如，在我们的示例 Struts 应用程序中，`validation.xml` 包含了表单验证的规则。在 Rails 中，验证直接声明在模型类本身。无论哪种方式，只有当开发人员系统地确保验证正确应用于每一块输入时，验证才能发挥其作用。

Rails 应用程序中的一个关注点是许多“魔法”会自动发生。例如，类似下面的代码常用于直接从表单数据创建 ActiveRecord 实例：

```
Download code/rails_xt/app/controllers/quips_controller.rb
@quip = Quip.new(params[:quip])
```

这里发生了一些好的魔法。因为验证在 ActiveRecord 层面进行，如果验证失败，对这个新对象调用 `save` 将会失败（甚至不会访问数据库！）。由于 `Quip` 验证了 `text` 字段的存在，因此这行代码不会创建一个文本为 `NULL` 的无效 `Quip`。

但也许魔法有点太多了。想象一下，你创建新 `Quip` 的表单只提供了两个字段：`text` 和 `commit`。如果用户提交了以下 POST 请求体会发生什么？

```
quip%5Btext%5D=Hello%2C+world&quip%5Bauthor_id%5D=15&commit=Create
```

哎呀。那个 `author_id` 参数是怎么回事？即使你没有在表单中包含该值，也无法阻止好奇的（或恶意的）用户将其添加到 POST 请求体中。现在这条 `Quip` 看起来就像是 ID 为 15 的用户发布的。如果你的数据库包含不打算让用户直接访问的列，那么 Rails 默认的批量赋值（mass assignment）就会成为问题。一个（非常糟糕的）解决方法是回到手动分配每个值：

```
@quip = Quip.new
@quip.some_attr = params[:quip][:some_attr]
@quip.other_attr = params[:quip][:other_attr]
@quip.another_attr = params[:quip][:another_attr]
###### 等等。
```

ActiveRecord 提供了一个更好的解决方案。我们可以使用 `attr_accessible` 方法来声明可以进行批量赋值的属性的确切列表。或者，我们可以使用 `attr_protected` 方法来声明*不能*进行批量赋值的属性列表。在这两种选择中，`attr_accessible` 被认为更安全，因此我们将使用 `attr_accessible` 来确保只赋值预期的值：

```
Download code/rails_xi/app/models/quip.rb
attr_accessible :text
```

你可以使用验证来验证你预期的字段，并使用 `attr_accessible` 来确保只有预期的字段被赋值。

##### #2. 授权失效

我们已经在第 [10.2](#) 节（*使用授权插件进行授权*），第 [285](#) 页中详细介绍了访问控制。即使存在授权机制，你也必须小心避免绕过授权的技巧。一些危险情况如下：

- 路径遍历攻击，通过构造相对路径（`../../../etc.`）回溯到本应不可访问的位置。
- 包含敏感信息（在某些情况下包括密码）的可读配置文件。
- 直接浏览到深度 URL，而这些 URL 仅因假定用户会先通过其他受保护的 URL 而受保护。
- 绕过安全机制的缓存。

大多数问题在 Java 和 Rails 中的表现类似，但你应该特别注意其中一项。Java 程序员习惯于在数据层面进行缓存。在 Rails 中，缓存主要在视图层面进行。当你在 Rails 中缓存页面时，它们会直接从 Web 服务器发送给用户，而 Rails 完全不参与。

页面缓存速度很快，但要小心。任何缓存的页面都会绕过 Rails 的所有安全机制。Rails 提供了*动作缓存*来处理这个问题。当用户访问缓存的动作时，Rails 会在返回缓存结果之前执行你的控制器的 `before_filters`。由于安全检查通常在 `before_filters` 中执行，缓存的动作可以变得安全。有关页面和动作缓存的详细信息，请参见第 **180** 页的 **6.7 节 *缓存页面、动作和片段***。

当然，动作缓存比页面缓存慢。你付出什么，就得到什么。对公共资源使用页面缓存，对安全资源使用动作缓存。

##### #3. 身份验证和会话管理失效

即使访问控制实施正确，身份验证或会话管理不善也可能危及安全。以下是一些例子：

- 身份验证通常会将某些信息放在会话中，以便后续请求能知道用户已通过身份验证。用于标识会话的 Cookie 必须受到保护。使用安全套接字层（SSL）来保护登录步骤，然后继续基于一个通过 HTTP 明文提交的 Cookie 来信任同一个登录状态，这几乎没有什么好处。
- 密码应该是强密码（不易被猜到）。密码不应以明文形式存储在任何地方。（这就是为什么系统管理员可以重置你的密码，但不能告诉你原来是什么密码。）
- 在 Java 和 Rails Web 应用程序中，开启 SSL 是一个 Web 服务器设置，与应用程序代码本身分开。然而，应用程序代码可以（并且应该）再次检查应该加密的请求是否确实加密了。在 Rails 应用程序中，请求实现了 `ssl?` 方法，如果请求是通过 SSL 发出的，则返回 `true`。



### 4. 跨站脚本攻击（XSS）

当Web应用程序向用户发送恶意代码时，就会发生跨站脚本攻击。这做起来出奇地容易。当我们在某个网站填写用户信息时，我们把姓氏设置成这样：

```
"Halloway <script type='text/javascript'>(malicious code)</script>"
```

如果Web应用程序接受了这个输入，那么任何在启用JavaScript的浏览器中查看"用户列表"屏幕的人都会执行恶意代码。预防这种攻击的最佳方法是进行严格的正向验证。与其猜测有人可能偷偷塞进坏代码的所有方式，不如使用第113页4.5节"验证数据值"中的技术，只验证合法值的正向集合。

对于那些正向验证过于宽泛而无法消除所有可能XSS技巧的数据字段怎么办？猜测所有坏值可能是不可能的。XSS漏洞通常使用Unicode转义和其他类型的字符集技巧，这样就没有明显的`<script>`标签可以搜寻。尽管如此，剥离最明显的XSS攻击还是值得的。ERb模板库包含一个`html_escape`方法，用于转义渲染输出中的HTML标签。这个方法非常常见，有短别名h，如下面这个脚手架列表视图的代码片段所示：

```
Download code/rails_xt/app/views/quiips/list.rhtml

<% for column in Quip.content_columns %>
  <td><%=h quip.send(column.name) %></td>
<% end %>
```

### 5. 缓冲区溢出

缓冲区溢出攻击利用了某些运行时环境中程序变量和栈帧共享相同内存地址空间的事实。如果攻击者能够破坏一个程序变量，他们可能破坏的远不止那个值。如果破坏延伸到栈帧，攻击者就可以执行任意代码，通常会完全控制整个机器。

Java和Ruby程序对缓冲区溢出免疫，因为它们的内存模型不允许那种必要的栈破坏。你的程序不会直接违反这个问题。但是，Java虚拟机或Ruby解释器本身可能受到缓冲区溢出的影响，所以要保持你的安全补丁是最新的。

### 6. 注入缺陷

当攻击者能够将恶意代码注入Web应用程序，然后由某个后端进程执行时，就会发生注入缺陷。在Java世界中，最著名的注入缺陷是SQL注入。当编写不当的程序通过字符串连接动态构建SQL命令时，攻击者可以使用分隔符和注释来偷偷插入在数据库上执行任意命令的语句或子句。

SQL注入可能发生在任何支持字符串和SQL的语言中，也就是几乎每种用于Web应用程序开发的语言，包括Ruby。这是经典的SQL注入错误，翻译成ActiveRecord代码：

```
##### This method demonstrates a SQL injection attack
##### DO NOT WRITE CODE LIKE THIS
def self.find_by_any_name_UNSAFE(search)
  find(:all, \
:conditions=>"first_name = '#{search}' OR last_name = '#{search}'"
end
```

这里的问题是使用字符串插值来插入搜索项。如果用户输入Fred这个项，一切正常。但是搜索foo\' OR true OR id=\'将返回表中的每一行。（你可以通过运行test/unit/person_test.rb看到实际效果。是的，我们编写了单元测试来证明我们损坏的示例确实损坏了。）

返回意外的行很容易违反安全约束，而且有更糟糕的可能性。攻击字符串可以被构造成，嗯，任何SQL数据库能做的事情：创建、读取、更新、删除，甚至运行存储过程。在Ruby中解决这个问题的方法与Java的JDBC大致相同：不要使用原始字符串连接构建SQL命令。而是使用自动引用用户输入的API。在ActiveRecord中，:conditions子句会自动引用参数，所以前面的例子应该重写如下：

```
Download code/rails_xt/app/models/person.rb

def self.find_by_any_name(search)
  find(:all, \
  :conditions=>['first_name = :search or last_name = :search', {:search=>search}])
end
```

### 7. 不当的错误处理

Web应用程序错误会发生，处理它们是一个挑战。问题在于平衡不同的受众。用户应该得到帮助，管理员应该得到详细的诊断信息，而攻击者应该什么也得不到。一个例子可以说明这个问题。Ned登录到一个网站并做了一些导致服务器上某些Ruby代码抛出异常的事情。日志文件应该包含关于该问题的详细信息，以便开发人员和管理员稍后可以进行故障排除。我们不能确定Ned不是攻击者，所以Ned会得到一个通用的错误消息。特别是，我们不想提供详细和多样化的错误消息，这些消息会鼓励攻击者通过使系统以不同方式失败来分析我们的系统。

Rails的默认错误处理很好。在开发环境中，详细的错误信息会自动写入浏览器窗口和log/development.log。为了方便查看，我们在AccountController中添加了一个故意损坏的名为fail的方法：

```
Download code/rails_xt/app/controllers/account_controller.rb

##### Demonstrates some of the possible dangers in error handling code
def fail
  raise "Failed"
end
```

如果你运行Quips应用程序并导航到/account/fail/1，你将看到类似于图10.1所示的错误消息。你可以点击链接查看完整的堆栈跟踪。log/development.log中的消息类似。

在生产环境中，你不会想在错误消息中提供这种程度的内部细节。相反，Rails将错误消息路由到public/500.html的静态HTML页面，然后你可以根据需要进行编辑。

默认行为是一个很好的开始，但这还不是全部。默认情况下，Rails会将HTTP参数转储到日志文件中。其中一些表单参数，如密码，是敏感的，不应该以明文形式存储在日志文件或任何其他地方。为此，Rails控制器提供了`filter_parameter_logging`方法。这个类方法可以接受正则表达式，用于不应包含在日志文件中的参数名。例如，Quips应用程序有以下行：

```
filter_parameter_logging 'password'
```

结果是，任何匹配`/password/i`的参数都将在日志文件中被过滤。例如，导航到`/account/fail?password=supersecret`将在日志文件中留下以下内容：

```
Processing AccountController#fail (for 127.0.0.1 at 2006-09-25 14:07:41) [GET]
  Session ID: b2745e2f7ce5fb0201c030aa4a31986c
  Parameters: {"action"=>"fail", "controller"=>"account", "password"=>"[FILTERED]"}
```

这就处理了Rails的默认日志记录。如果你自己记录敏感数据，你需要小心确保数据被适当清理。

### 8. 不安全的存储

应用程序需要存储敏感信息，如密码和信用卡号。Java和Ruby都有提供加密和哈希函数的库，可以正确完成这项工作。也就是说，存储安全数据是困难的。即使你使用最好的库，你也必须仔细考虑如何安全地使用它们。此外，存储安全数据通常意味着法律责任。因此，我们强烈建议对安全数据存储采取以下方法：

- 不要存储安全数据。
- 如果设计绝对需要安全数据，那么使用已知的现有系统，而不是自己创建。
- 在继续坚持使用前两种方法之一的同时，提出抗议和抱怨。
- 只有在最后不得已时才自己创建，并请安全专家进行审查。

acts_as_authenticated插件演示了使用哈希和盐来存储密码的合理用法；有关详细信息，请查看user.rb。

### 9. 应用程序拒绝服务

Web应用程序特别容易受到拒绝服务攻击，攻击者消耗应用程序的处理资源，合法用户无法获得服务。在大多数情况下，这些攻击并不针对特定于语言的实现细节，因此大多数预防措施对于Java、Ruby或任何其他语言都是相同的。

你应该意识到一个特定于Ruby的问题。Java应用程序使用多个线程来处理并发请求，并使用数据库级缓存来提高性能。（较大的Java应用程序还使用多进程和其他类型的缓存，但许多应用程序在单进程下运行良好。）Rails应用程序使用多个进程来处理并发请求，并使用视图级缓存来提高性能。这意味着即使是少量的高开销用户请求也可能拖慢标准Rails配置。解决这个问题的方法是让缓存尽可能多地处理，理想情况下处理*所有*未认证的请求。要处理认证用户的"实际"工作，你需要添加更多的进程，并最终添加更多的服务器。



### 10. 不安全的配置管理

借用理查德·道金斯的话来改述：无论正确配置服务器的方法有多少，错误配置服务器的方法肯定要多得多。OWASP 网站列出了多个可能削弱安全性的配置问题，包括：

- 默认账户和密码
- 启用了不必要的服务（尤其是管理服务）
- 未修补的缺陷
- 不当的文件权限
- 错误的 SSL 配置

这些问题并非特定于某种语言，因此在很大程度上，并不存在截然不同的“Ruby”或“Java”处理方法。Rails 确实有一个显著特点。由于 Rails 是一个具有标准化目录结构的全栈框架，大多数 Rails 应用程序看起来相似。这对于确保应用程序配置安全大多是有益的，因为好的做法可以轻松地（有时是自动地）应用于所有 Rails 应用程序。其缺点是，Rails 配置安全中的一个缺陷可能会影响整个 Rails 社区。

这引出了迄今为止最重要的 Rails 安全漏洞。2006 年 8 月 9 日，Rails 团队宣布了一个安全漏洞和一个立即强制性的补丁。一天后，2006 年 8 月 10 日，他们披露了问题的完整细节，并提供了更多关于修补该漏洞的文档。该漏洞存在于 Rails 路由代码中，它允许意外的 Ruby 代码执行。例如，`/script/*` URL 实际上会调用 Rails `script` 目录中的支持脚本。这个漏洞是 OWASP 十大安全风险中多个项目的例证：至少包括拒绝服务、不安全的配置管理以及访问控制失效。解决方案也位列十大风险之中：为防止不安全配置，你必须始终及时应用补丁。

本章仅提供了 Web 应用程序安全的简要概述。由于本书是关于 Ruby 和 Rails 编程的，我们仅强调了一些与代码和语言相关的特定问题。保护应用程序安全远不止编码实践。特别是，仅靠代码无法抵御坚定的攻击者。攻击是动态的、主动的，并受人类智能指导。防御也必须包含这些要素。关于这些问题的优秀且不太技术性的介绍，我们推荐 [Sch04]。

#### 10.5 资源

**Acts as Authenticated...** ... http://technoweenie.stikipad.com/plugins/show/Acts+as+Authenticated

Acts as Authenticated 插件在第 10.1 节 *使用 acts_as_authenticated 插件进行身份验证*（第 283 页）中使用。

**Authorization Plugin...** ... http://www.writertopia.com/developers/authorization

Authorization 插件在第 10.2 节 *使用 Authorization 插件进行授权*（第 285 页）中使用。

**Open Web Application Security Project...** ... http://www.owasp.org

开放式 Web 应用程序安全项目（OWASP）致力于发现和对抗不安全软件的根源。该网站上的所有内容都是免费和开源的。

**Rails 1.1, backports, and full disclosure...** ... http://weblog.rubyonrails.org/2006/8/10/rails-1-1-6-backports-and-full-disclosure

关于 Rails 1.1.0 至 1.1.5 中一个严重安全漏洞的解释。请停用这些版本，并在此处阅读以了解 Rails 团队如何处理该问题。

**Spring Acegi...** ... http://www.acegisecurity.org/

Acegi Security 为 Java 应用程序提供全面的身份验证、授权、基于实例的访问控制和通道安全。由于其与面向切面编程和 servlet 过滤器的集成，我们倾向于在 Java 项目中使用 Acegi。

## 附录 A

### Java 到 Ruby 词典

本词典将 Java 概念映射到 Ruby 和 Rails 概念。这种映射并非总是精确或一一对应的；更多细节请参阅参考资料。

**AOP**
面向切面编程。AOP 是一种提高代码模块化（以及 DRY 程度）的方法。传统上分散在应用程序中的代码被收集到一个切面中，然后根据需要编织回应用程序。因为切面可用于规避语言限制，所以在 Java 中至关重要。Java 通过 AspectJ¹ 提供了出色的 AOP 支持。切面在 Ruby 中不太重要，这得益于语言特性，如 `method_missing` 和在运行时重写方法的能力。我们使用一个名为 AspectR² 的简单 Ruby 切面库。

**block（代码块）**
代码块是可以传递给方法的一段代码。Java 没有等效物。在 Ruby 程序使用代码块的地方，Java 程序使用单方法接口和匿名内部类的组合。代码块在本书中随处可见，并在第 2.4 节 *集合与迭代*（第 47 页）中介绍。

**class（类）**
Ruby 也有类；参见第 2.6 节 *定义类*（第 57 页）。

1. http://www.eclipse.org/aspectj/
2. http://aspectr.sourceforge.net/

**cobertura**
Cobertura³ 是一个测量测试覆盖率的开源工具。在 Ruby 领域的大致等效物是 rcov。⁴ 参见第 7.6 节 *使用 rcov 测量代码覆盖率*（第 222 页）。

**constructor（构造函数）**
Ruby 中与构造函数等效的方法是名为 `initialize()` 的方法；参见第 2.6 节 *定义类*（第 57 页）。

**CruiseControl**
CruiseControl⁵ 是一个流行的、开源的 Java 持续集成框架。*目前还没有针对 Ruby 的全面等效工具。* 我们目前使用 Cerberus，相关内容在第 8.5 节 *使用 Cerberus 进行持续集成*（第 243 页）。我们参与的其他项目选择编写适配器，将 Ruby 构建集成到 CruiseControl 中。远离 DamageControl，⁶ 除非你想成为英雄并开始维护它。

**JavaServer Pages**
JavaServer Pages (JSP) 的大致等效物是 ActionView 中的 `.rhtml` 文件。参见第 6.1 节 *创建基本 .rhtml 文件*（第 168 页）。

**field（字段）**
Ruby 有实例变量，其命名类似于 `@my_var`。参见第 2.6 节 *定义类*（第 57 页）。

**hibernate.cfg.xml**
Hibernate 配置文件包含数据库连接设置以及模型对象的配置。在 Rails 中，数据库连接设置位于 `database.yml` 中（第 4.1 节 *建立连接*，第 97 页）。Rails 应用程序依赖约定来处理大多数模型设置，但此类配置存在于模型类本身中。参见第 4.6 节 *生命周期回调*（第 116 页）和第 4.7 节 *关联与继承*（第 119 页）。

**method（方法）**
Ruby 也有方法，但其命名类似于 `my_method`。参见第 2.3 节 *对象与方法*（第 44 页）。

3. http://cobertura.sourceforge.net/
4. http://eigenclass.org/hiki.rb?rcov
5. http://cruisecontrol.sourceforge.net/
6. http://damagecontrol.codehaus.org/

**servlet filters（servlet 过滤器）**

Rails 中与 servlet 过滤器等效的是控制器过滤器和 verify。参见第 5.5 节 *使用过滤器和 Verify 管理横切关注点*（第 147 页）。

**soap4r**

这是用于调用 SOAP 服务器的 Ruby API。它类似于 JAX-RPC 的轻量级、易于使用的版本。它是 Ruby 标准库的一部分。参见第 9.2 节 *使用 soap4r 调用 SOAP 服务*（第 259 页）。

**static method（静态方法）**

Ruby 提供了几种声明类级别方法的方式。参见第 2.6 节 *创建静态方法*（第 61 页）。

**tag libraries（标签库）**

Rails 没有与标签库直接等效的概念。相反，Rails 应用程序使用视图辅助方法和集合局部视图。参见第 6.2 节 *使用视图辅助方法最小化视图代码*（第 169 页）。

## 附录 B

### 参考文献

[Goe06] Brian Goetz. *Java Concurrency in Practice*. Addison-Wesley, Reading, MA, 2006.

[HT00] Andrew Hunt and David Thomas. *The Pragmatic Programmer: From Journeyman to Master*. Addison-Wesley, Reading, MA, 2000.

[Pin06] Chris Pine. *Learn to Program*. The Pragmatic Programmers, LLC, Raleigh, NC, and Dallas, TX, 2006.

[Sch04] Bruce Schneier. *Secrets and Lies: Digital Security in a Networked World*. John Wiley & Sons, New York, NY, 2004.

[Tat06] Bruce Tate. *From Java to Ruby: Things Every Manager Should Know*. The Pragmatic Programmers, LLC, Raleigh, NC, and Dallas, TX, 2006.

[TFH05] David Thomas, Chad Fowler, and Andrew Hunt. *Programming Ruby: The Pragmatic Programmers' Guide*. The Pragmatic Programmers, LLC, Raleigh, NC, and Dallas, TX, second edition, 2005.

[TH06] David Thomas and David Heinemeier Hansson. *Agile Web Development with Rails*. The Pragmatic Programmers, LLC, Raleigh, NC, and Dallas, TX, second edition, 2006.



## 附录 C

### Rails 项目的结构

使 Rails 易于学习的一个因素是 Rails 项目的标准化目录布局。以下列表重点介绍了 Rails 项目的目录结构，并引用了本书中涵盖每个目录的章节：

- **app/controllers**：MVC 控制器位于此处。名为 `people_controller.rb` 的文件将包含一个单独的 Ruby 类 `PeopleController`。参见第 **5** 章，*使用 ActionController 协调活动*，第 **133** 页。
- **app/helpers**：每个控制器都有一个关联的视图辅助程序，例如 `people_helper.rb`。视图辅助程序通常包含用于格式化输出的实用方法。参见第 **6.2** 节，*使用视图辅助程序最小化视图代码*，第 **169** 页。
- **app/models**：模型类以单数形式命名；例如，`person.rb` 包含 `Person` 类。参见第 **4** 章，*使用 ActiveRecord 访问数据*，第 **96** 页。
- **app/views**：视图代码位于每个控制器对应的目录中。命名约定是 `PeopleController` 在这里将有一个对应的 `people` 目录。参见第 **6** 章，*使用 ActionView 渲染输出*，第 **167** 页。
- **components**：Rails 组件提供了一种模块化 Rails 代码的方式。组件并未广泛使用，本书不作介绍。参见 http://manuals.rubyonrails.com/read/book/14。
- **config**：config 目录包含数据库连接设置、Web 服务器设置以及与 Rails 项目关联的不同环境的设置。参见第 [1.7 节，*Rails 环境*](第 32 页)。
- **db**：这包含应用程序的数据模式，以及以迁移形式存在的过去版本的模式。参见第 [4.2 节，*使用迁移管理模式版本*](第 100 页)。
- **doc**：这包含为应用程序生成的文档，类似于 javadoc 创建的内容。
- **lib**：这包含第三方库代码。
- **log**：这包含不同环境的日志文件。参见第 [1.7 节，*Rails 环境*](第 32 页)。
- **public**：这包含在 Consult Rails 路由之前自动渲染的静态 Web 内容。
- **Rakefile**：这是项目自动化文件。参见第 [8 章，*自动化开发过程*](第 233 页)。
- **script**：这包含各种支持脚本，包括在开发期间用于启动和停止应用程序的脚本。参见第 [1.9 节，*Rails 支持脚本*](第 36 页)。
- **test**：这包含自动化测试：`unit` 目录中的测试用于测试模型，`functional` 目录中的测试用于测试控制器。参见第 [7 章，*测试*](第 198 页)。
- **vendor**：这包含第三方代码和插件。插件在第 284 页的侧边栏中进行了简要介绍。

### 索引

### 符号

- `#{}` (在 Ruby 中), **42**
- `$$` (在 Ruby 中), **158**
- `%w` 快捷方式 (在 Ruby 中), **268**
- `+` 号 (在 Java 中), **41**
- `/*`, **284**
- `::` (在 Ruby 中), **78**
- `<` (在 Ruby 中), **65**
- `<% %>`, **168**, **176**
- `<%= %>`, **168**, **176**
- `==` (在 Java 中), **64**
- `==` (在 Ruby 中), **64**, **65**
- `===` (在 Ruby 中), **57**, **228**
- `=>` (在 Rake 中), **236**
- `[]` (在 Ruby 中), **43**, **50**
- `[]=` (在 Ruby 中), **50**
- `$:` (在 Ruby 中), **81**
- `<<` (在 Ruby 中), **43**

### A

- 抽象工厂, **272**
- Accept 头, **251**
- 验收测试, **193**
- 访问说明符, 67f, **67–69**
- 访问器, **59–60**
- Acegi, **302**
  - 用于授权, **285**
  - 优点, **289**
  - 组件, **287**
  - 功能特性, **285**
  - 安装, **283**
  - 按角色保护资源, **288**
- Action 缓存, **295**
- ActionController, **133–166**
  - 动作, 列表和显示, **136–140**
  - 基准测试, **159–164**
  - 创建、更新和删除动作, **140–144**
  - 横切关注点, **147–150**
  - 调试, **164–165**
  - 分层, **137**, **138**
  - 日志记录, **154–159**
  - 逻辑, **133**
  - 命名约定, **135**
  - 资源, **166**
  - 职责, **133**
  - 路由基础, **134–136**
  - 路由, **151–153**
  - 会话, 跟踪用户状态, **144–147**
- ActionPack, 参见 ActionController; ActiveRecord; ActionView
- ActionView, **167–197**
  - 使用 Selenium 进行黑盒测试, **195f**, **193–196**
  - 缓存, **180–183**
  - 创建 .rhtml 文件, **168–169**
  - 自定义辅助程序, **170–171**
  - 动态页面 (Ajax), **184–191**
  - HTML 表单, 构建, **174–178**
  - HTML 表单, 使用 Markaby 构建, **178–180**
  - JavaScript, 使用 RJS 渲染, **191–192**
  - 布局和局部视图, **172–174**
  - 概述, **167–168**, **196–197**
  - 资源, **197**
  - 视图辅助程序, **169**
- ActionWebService, **256–259**
  - 与 Axis 对比, **258**
- ActiveRecord, **96–132**
  - 作为 gem, **96**
  - 关联和继承, **119–125**
    - 一对多关系, **119**
    - 关联, **122**
  - 提交和回滚, **127**
  - 条件选项, **108**
  - 配置, **97**
  - 连接到数据库, **35–36**
  - 节省资源/连接池, **131–132**
  - 和 CRUD, 访问模式, **106–113**
  - 删除记录, **113**
  - 查找器, **110**
  - 建立连接, **97–100**
  - 与 Hibernate 对比, **107**
  - 数据层中的继承建模, **123–125**
  - 生命周期回调, **116–118**
  - 将数据映射到类, **103–105**
  - 模型对象和表单 Bean, **140**
  - 多数据库, **100**
  - N+1 问题, 预防, **130–131**
  - 插入新记录, **109–111**
  - 乐观锁, **128–130**
  - 持久化数据, **109**
  - 多态关联, **123**
  - 主键字段, **103**
  - 资源, **132**
  - save(), **109**
  - 使用迁移管理模式版本, **100–103**
  - 通过属性进行搜索, **108**
  - 和会话, **111**, **146**
  - 和 SQL, **101**
  - 通过关联, **123**
  - 事务, **125–128**
  - 和未验证的输入, **294**
  - 更新记录, **112**
  - 验证数据值, **113–116**
  - 验证限制, **116**
  - 和 YAML, **99**
  - 另请参见 Hibernate
- ActiveResource 和 REST
  - 访问, **254**
  - 消费服务, **254–255**
  - 创建服务, **249–254**
  - 定义, **254**
- after_filter, **149**
- Thomas 等人的《使用 Rails 进行敏捷 Web 开发》, **14**
- Ajax
  - 在 ActiveSupport 中, **184–191**
  - 定义, **185**
  - 可降级, **190**
  - 在 Rails 应用程序中, **185**
  - InPlaceEditor, **186**, **187**, **190**
  - JavaScript 库, **185–186**
  - 规划, **189–191**
  - Rails Ajax 辅助程序, **186–189**
  - 和 RJS, **191**
  - search.html, **188**
  - 搜索, **188**
  - 关于它的调查, **184**
- alias_method, **183**
- YAML 中的别名, **99**
- YAML 中的锚点, **99**
- 注解, **230**
- 匿名内部类, **93**
- Ant, **206** (另见 Rake)
- ant, **23**, **234**
  - 和基于依赖关系的编程, **234**
  - 作为外部 DSL, **239**
  - 输出, **234**
  - 任务, **235**
- Apache Axis, **256**
  - 教程, **258**
- Apache Commons Lang, **72**, **238**
- Apache Maven, **206**, **245**
- api_method, **257**
- appendChild(), **275**
- Appender, **155**
- AppFuse, **139**, **256**, **287**
- 应用程序拒绝服务, **300**
- 参数, **45**
  - 用于访问控制方法, **68**
- ARGV, **48**
- around_filter, **149**
- 数组, **47–49**
  - 数学运算符, **48**
  - 语法, **48**
- assert_difference, **292**
- assert_equal(), **201**
- assert_nil(), **204**
- assert_raises, **204**
- assert_requires_login, **291**
- assert_routing, **152**
- assert_same(), **204**
- assert_throws, **204**
- assertEquals(), **200**, **202**
- 断言, **198**, **204**
- 异步 JavaScript 和 XML, 参见 Ajax
- attr_accessor, **60**
- attr_accessible, **294**
- attr_protected, **294**
- authenticate, **160**
- **认证插件**, **283–286**
  - "记住我"功能, **285**
  - acts_as_authenticated 配置, **283**
  - 功能特性, **283**
  - 安装, **284**
  - 过滤资源, **284**
  - 和功能测试, **290**
  - 要求认证, **285**
  - 和安全约束, 测试, **291**
  - 和安全相关表, **291**
  - 测试方法, **290**
  - 测试, **290–292**
  - 网站, **302**
- **授权插件**, **285–289**
  - 优点, **289**
  - fixture 文件, **287**
  - 创建 fixture, **288**
  - 和功能测试, **290**
  - 安装, **286**
  - 按角色保护资源, **288**
  - 和安全约束, 测试, **291**
  - 和安全相关表, **291**
  - 步骤, **285**
  - 测试, **289–292**
  - 网站, **302**
- **作者和出版物数据库示例**, **249–253**
- **自动化开发**, **233–246**
  - 使用 Cerberus 进行持续集成, **245f**, **243–245**
  - 概述, **233**
  - Rake 基础, **234–236**
  - Rake 自定义任务, **238–240**
  - Rails 应用程序中的 Rake, **240–242**
  - Rake 选项, **237**
  - 资源, **245–246**

### B

- **反斜杠转义**, **42**
- **Ruby 与 Java 中的反斜杠**, **44**
- before_filter, **148**, **149**, **284**
- before_filters, **295**
- before_save(), **117**, **118**
- 行为方法, **60–61**
- benchmark, **162**
- ActionController 中的基准测试, **159–164**
  - 对用户进行认证, **160**
  - benchmarker, **160**, **162**
  - 和加密, **161**
  - 优化, **162**
  - profiler, **160**, **162**, **163**
  - profiler 与 benchmarker 对比, **161**
  - Web 服务器, **163**
- **better_search**, **191**, **192**
- **bfl**, **170**, **171**
- **Bignum**, **40**
- Bini, Ola, **281**
- **使用 Selenium 进行黑盒测试**, **193–196**
  - 作为验收测试, **193**
  - 与白盒测试对比, **193**
- **空白字符**, 测试, **72–74**
- **代码块**, **48**
  - 和符号 &, **94**
  - 在 benchmarker 中, **162**
  - 和 Builder, **277**
  - catch, **69**
  - 用于迭代, **49**
  - 和键/值, **49**
  - Ruby 中的日志记录, **158**
  - 通过代码块将函数传递给方法, **94**
  - 和范围, **54**
  - Ruby 与 Java 中的对比, **222**
- **breakpoint**, **164**
- **损坏的访问控制**, **294–295**
- **损坏的认证和会话管理**, **295**
- **缓冲区溢出**, **296**
- **构建属性**, **237**
- **Builder**, **281**
  - 使用 Builder 创建 XML, **276–278**
- **Builder, 使用 Builder 创建 XML**
  - 优点, **276**
  - Hello World 示例, **277**
  - 安装, **276**
  - 嵌套, **277**
  - 用于 Rails 视图, **278**

### C

- **cache**, **181**
- **缓存**
  - action, **295**
- **ActionView 中的缓存**, **180–183**
  - 动作与页面, **181**
  - 和代码块, **182**
  - 与数据更改, **182**
  - 片段, **181**, **182**



## D

数据库
- 作者与出版物示例，249–253
- 连接，35–36
- 在 Rails 中使用多个数据库，100
- 防止 N+1 问题，130–131
- 数据库中的密码，116
- 性能，125
- 与版本列，128

道金斯，理查德，301

在 ActionController 中调试，164–165
- 断点，164
- 变量，164

默认任务（Rake 中），236
define_method()，220
可降级的 Ajax，190
委托，83–85
在 ActiveRecord 中删除记录，113
拒绝服务攻击，应用程序，300
基于依赖的编程，234

部署，79–83
- 与加载路径，80–81
- 与类路径，79
- 与 RubyGems，81–83

desc，241
destroy()，113
Rails 中的开发周期，27f，28f，25–28
开发环境，32，33
- 与 ActiveRecord，99
鉴别器列，124
分布式事务，127
文档对象模型（DOM），279
doFilter，148
DOM，270，279
域名，76
down()，102

鸭子类型，78，89
- 定义，89
- 缺点，89
动态组件，151
数据中的动态语言与继承，125
ActionView 中的动态页面，184–191
动态类型，138
动态类型与静态类型，46

## E

each()，50，270，271

埃克尔，布鲁斯，71
Ruby 和 Rails 的编辑器，29
XML 中的元素，262
elements()，271
Emacs，29
嵌入式 Ruby（ERB），168
嵌入式 Ruby（ERb），209
基准测试示例中的加密，161
端点，252
ENV，49
环境变量，49
环境
- 与 ActiveRecord，99
- 覆盖，35
- Web 应用程序的环境，32–35
eql，64，65
相等性，63–65
错误处理不当，298–299
error_message_on，175
转义，42
异常，41
- 受检异常，69–71
- 抛出和处理，69–71
探索性测试，32
- 相关网站，32n
表达式语言，169
表达式与 case 相等性，56
extends，65
Ruby 中的提取，43

## F

fail，298
fetch，50
field_helpers，177
菲尔丁，罗伊，248
字段，57–58
菲尔兹，杰伊，232
filter_parameter_logging，299
filterChain，149
过滤器
- 用于日志记录，148
- 在 Rails 中，148
- 请求重定向，150
- Servlet 与 Rails 的过滤器，149
final，74
find()，107
ActiveRecord 中的查找器，110
findForward，142
菲茨杰拉德，迈克尔，281
Fixnum，40
夹具，207，209
- 配置，208
- 管理数据，208，209
flash，141
FlexMock
- 优势，228
- 期望，228
- 使用 FlexMock 过滤俏皮话，227
- 辅助方法，227
- 包含，227
- 安装，227
- 与存根对象，229
- 验证，228
- 网站，227n
flexmock，228
foo，146
表单 Bean，139
表单构建器，177
表单辅助方法，175，176
form_for 辅助方法，176
format_message，157
福勒，马丁，65
- 关于 ActiveRecord，96
- 关于依赖注入，281
- 关于 Rake，246
freeze，75，242
冻结，83
功能测试，210–211
功能测试，290，291
- 路由测试，152
函数，92–95
- 排序示例，92
- 更改排序条件，93

## G

加勒特，杰西·詹姆斯，184
get()，213–215
get_targets()，269
获取器，59
格洛弗，安德鲁，232
戈茨，布莱恩，146
GUI 调试器，153，164，165

## H

HAML，197
汉尼曼，扬，281
has_many，120
哈希键，74
哈希，49–50
- 密码与哈希，116
- 语法，49
help，241
帮助选项（Rake 中），241
编写自定义辅助方法，170–171
heredoc，43
Hibernate，96，102
- 与 ActiveRecord 比较，107
- 关联，122
- 缓存和会话，111
- 连接池，131
- 容器管理事务，127
- 删除记录，113
- 分布式事务，127
- 事件监听器，117
- 生命周期接口，116
- 加载数据，106
- 本地事务，126
- 模型类，在 ActiveRecord 中，104
- 与乐观锁，128
- POJO，106
- 验证器，113，115
- 另见 ActiveRecord
ActionView 中的 HTML 表单，174–178
- 表单辅助方法，175
- Struts 与 Rails 的比较，175
- Struts 的优势，175
- 标签，174
使用 Markaby 生成 HTML，178–180
html_escape，296
人性化接口与最小化接口，65

## I

iBatis，132
id，135
身份，63–65
if，51–53
不可变对象，74–76
- 定义，74
- 与修改器方法，75
- 属性，74
- 与 setter 方法，75
import 与 include，79
不当的错误处理，298–299
include，79
Include 指令，172
索引，250
测试 Inflector，219–220
继承，65–66
- 在 ActiveRecord 中，119–125
- 与祖先，79
- 在数据层，123–125

## J

JAR 文件，80

## Java
- 访问说明符，67f
- 匿名内部类，93
- ant，23
- 与缓冲区溢出，297
- 环境，33
- 迭代语法，50–51
- 与 JDK 1.4，156
- JSP，168
- log4j，154
- 映射，49–50
- 多行字符串，43
- null，74
- 人物对象，62f
- 基本类型，38–41
- 分析器，163
- 与 Rails 和控制器，137
- 正则表达式，44
- 架构版本管理，102
- SOAP 实现，256
- 字符串，41–45
- 验证，115
- Web 服务支持，247
- XML，272
- 处理 XML 问题，278

## K

凯斯，斯特凡，166
键/值对，49
Kodo，102

## L

语言
- 演进，51
- 表达式，169
ActionController 中的层次，137–138
布局，155
ActionController 中的布局，172–174
- 默认模板，172
- 定义，172
- 示例，173
学习测试，*参见* 探索性测试
库
- 与 JavaScript，185
- Prototype，185
- 与 RubyGems，83
- Scriptaculous，185，186
- 用于 Selenium 和 Rails，193
- 用于 soap4r，259
- 用于 Struts，174
- 标签库，169
ActiveRecord 中的生命周期回调，116–118
生命周期方法，204
Linux，与 Rails 设置，21
list，135，137，138
加载路径，80–81
本地事务，126–127
local_variables，165
lock_version，129
Locomotive，网站，21n
日志级别，154
- 包特定的设置，155
- 在 Rails 中，158
log4j，154，155
log_action，149
在 ActionController 中记录日志，154–159
- 附加器，155
- 调试消息，156
- 与 JDK 1.4，156
- 布局，155
- 日志级别，154
- 在 Rails 中，157，159
在 Struts 中记录日志，147
login，151
login_as，290
logout，151

映射
- 在 ActiveRecord 中，103–105
  - 约定，104–105
  - 覆盖默认值，105
Markaby，178–180，197
- 功能，在 show 模板中，180
- 安装，179
- Rails scaffold 布局，179
marry，60
memcached，网站，166
_method，253
method_missing()，110，277
方法，44–46，59f
- 参数，45
- 行为方法，60–61
- 定义，45
- 动态分派，85
- 另见具体方法
ActiveRecord 中的迁移，100–103
- 定义，101
- 执行，101
- 在 Ruby 中跟踪，102
最小化接口与人性化接口，65
混入，90–92
mkdir 任务，235
使用模拟对象测试交互，225–228
- 期望，225，226，228
- 使用 FlexMock，227
- 目的，225
- 在 Struts 示例应用中，226
- 验证，225，228
模型类，*参见* ActiveRecord
模块，77
- Ruby 中的命名，78
可变对象，74–76
- 定义，74

## M

Mac
- 与 Rails 设置，21
- TextMate，29
macrodef（Rake 中），238
main，48
Manager，83–84

## N

N+1 问题，防止，130–131
name=，165
命名路由，153
namespace，241
命名空间，76–79，262，263
- 异常，78
- 模块，77
next()，269
nil，74
null，52，74
Ruby 中的数值类型，40



## O

对象/关系映射框架，106
与数据库，125
object_id，64

对象
与鸭子类型，89
检查，52
与委托，83–85
身份与相等性，63–65
初始化，75
Math 示例，45
与方法，44–46
可变与不可变，74–76
nil 作为对象，74
与 O/RM 层，116
设置器方法，75
测试，在 Rails 与 Java 中，213
类型安全，45, 46

一对多关系，119
在 ActiveRecord 中，120
在 Hibernate 中，119

开放 Web 应用安全项目 (OWASP)，293, 301, 302

open_session()，217

乐观锁，128–130
与数据完整性，128
与版本列，128
在 Ruby 中，63f

Person 类示例，57

插件
acts_as_authenticated，283, 284, 290
用于认证插件，302
用于授权插件，302

pluralize，35

多态关联，123

多态与接口，85–89
定义，86
与实现继承，86
在 Ruby 中，88

pop，49
post()，215

原始类型，38–41
PrintArgs，47

生产环境，33
与 ActiveRecord，99

生产力
与鸭子类型，89
与 Rails 开发周期，26

《Programming Ruby, Second Edition》，作者 Thomas, Fowler, and Hunt，14

project（在 Ant 中），236
property（在 Rake 中），237

Prototype，185
public，69

拉取解析，268, 270
push，49
推送解析，267, 268
puts，48

## P

p（单例类），92
与删除记录，113

包私有，67

包，76–79
导入的，77

ActionView 中的部分视图，172–174
定义，172
命名，173
变量，173

部分视图与 RJS，191

密码，295

PDF-writer，82

People 应用程序
搜索表单，28f
验证，27f

性能
在 ActiveRecord 中，125
与缓存，180
与 N+1 问题，130

Person
在 Java 中，62f

## Q

表示字符字面量的问号，42

Quips
与 Rails Ajax 辅助方法，187

Quips，107
示例，101
一对多示例，119

## R

Rails
与动作缓存，295
优势，15
Ajax 辅助方法，186
Ajax，包含在，185
缓存测试插件，197
代码与配置语言，34
连接数据库，35–36
与可降级 Ajax，190
开发周期，27f, 28f, 25–28
与分布式事务，128
编辑器与 IDE，29
环境，32–35
默认值，33
flash，214
表单构建器，177
表单辅助方法，175, 176
内置辅助方法，170
隐藏方法，253
隐式默认行为，138
作为 gem 安装，83
国际化与，141
与 Java 对比，17–18
与 JSON，265–266
多数据库，100
覆盖默认值，105
插件，283, 284
复数化规则，34
Rake 与，240–242
与 REST，252
示例代码，16–17, 31
安全漏洞，301, 302
与 Selenium，193
安装，20–21
与单点登录，286
单数与复数词汇，23
支持脚本，36–37
测试约定，206–212
测试示例，218–222
inflector，219–220
静默警告，220–222
测试路由，152
测试任务，212f
顶级目录，22
故障排除，197
使用脚手架，25
验证，26
变量，214
Web 应用程序（脚手架代码生成器），24f, 21–25
测试，24
XT App 配置，98

Rails JavaScript，参见 RJS
Rails Wiki 网站，21n

Rake
基础，234–236
构建文件，235
与 Ant 对比，236
与 Cerberus 进行持续集成，245f, 243–245
自定义任务，238–240
最近，239
使用 Ruby 标准库扩展，239
选项，设置，237
构建属性，237
在 Rails 应用程序中，240–242
在 Rails 应用程序中
与 Rails 版本，241
在 Rails 应用程序中
文件清理任务，242
在 Rails 应用程序中
帮助选项，241
在 Rails 应用程序中
tasks 标志与，240
资源，245–246

rake，23

Rake 测试自动化，211–212

范围，54–55
与 case 相等性，56

rcov，224f, 222–225
安装，222
报告，223f

recent（在 Rake 中），239

Redrails，29

正则表达式，44
与 case 相等性，56

记住我功能，285

render，138, 143
replace_html，192

表述性状态转移，参见 RESTful

request，137, 148
require_gem，84
require，81
require()，199
required（在 Rake 中），240
rescue_action()，211

资源
ActionController 资源，166
ActionView 资源，197
ActiveRecord 资源，132
自动化开发资源，245–246
安全资源，302
测试资源，231–232
Web 服务资源，281

respond_to，250, 252
response，137, 148

RESTful，248–255
使用 ActiveResource
消费服务，254–255
创建服务，249–254
专题论述，248n
与端点，252
要点，248
实用性，249
路由示例，252f
可伸缩性，248
与 SOAP 对比，249, 261, 280

Rails 手册，231
与 Rails 安装，20–25
范围，54–55
简写表示法，268
与单点登录，286

soap4r 库，259
语句修饰符，53
字符串插值，42
字符串，41–44
类型安全，46
Web 服务支持，247, 248
网站，28
XML，272
XML 输出，275–276

REXML，266, 281
DOM 解析器，270

.rhtml 文件，168–169
嵌入式 Ruby (ERB) 与，168
search.rhtml，188
与 JSP 对比，168

RJS，191–192
与 div，191
与部分视图，191
与 Scriptaculous，192

ActionController 中的路由，151–153
条件与命名路由，153
动态组件，151
命名路由，153
要求与默认值，153
静态组件，151
测试，152

ActiveController 中的路由
基础，134–136

RSelenium 命令，196

RSpec，231

Ruby
与注解，230
数组，47–49
与缓冲区溢出，297
集合，47–51
文档，28
编辑器与 IDE，29
异常，41
提取，43
与 GUI 调试器，164
哈希，49–50
here-doc（用于多行字符串），43
整数，39
迭代语法，50–51
nil，74
数值类型，40
对象相等性方法，65
对象与方法，44–46
person，63f
与 Java 中的原始类型对比，38–41

ruby，30

ruby-breakpoint，164n

RubyGems，81–83
ActiveRecord 作为，96
Cerberus，243
与 FlexMock，227
与冻结，83
安装 Rails，83
列出，82
Markaby，179
与多个库，83
rcov，222
require_gem，84

## S

示例代码，16–17
运行，30–32
irb，30
irb，30
Rails，31
Ruby，31
ruby，30
script/*，30
单元测试，32

save()，112
save，143

SAX 解析器，267

脚手架代码生成器
在 Rails 中，24f, 21–25
与 Test::Unit，212
测试，24
使用，25

模式版本管理
使用迁移，100–103
在 Rails 中，102

Java 中的模式版本，102

模式，261

脚本标签，185
script/*，30
script/console，31, 34, 117
script/generate，206

Scriptaculous，185–187, 192

脚本，36–37

search，135, 136

安全，282–302
与 Acegi，283
动作缓存与，295
使用插件进行认证，283–286
使用插件进行授权，285–289
Rails 版本的漏洞，302
概述，282
与密码，295
预防 Web 漏洞，299f, 293–301
应用程序拒绝服务，300
访问控制失效，294–295
认证与会话管理失效，295
缓冲区溢出，296
跨站脚本攻击 (XSS)，296
不当错误处理，298–299
注入，297
不安全配置管理，301
不安全存储，300
未验证输入，293–294
Rails 的漏洞，301
资源，302
与单点登录，286
测试，290–292

select，239

Selenium，218
黑盒测试，193–196
Core，193
IDE，193
插件，194
与 Rails 应用程序，193
RSelenese 命令，196
测试，195f
网站，197

self.down()，101
self.up()，101

send，68

ActionController 示例的服务器，163

Servlet 过滤器，149

会话
在 ActionController 中，144–147
缺点，145
在 Java 中，145
管理与安全，295
性能，146
目的，144
在 Rails 中，145, 146
服务器端，144
存储，146
开启与关闭，146

setAttribute()，275
setOutputProperty()，276

设置器，59

setup()，205, 209, 211

简写表示法，268

show action，186, 188

silence，159
silence_warnings()，221

简单映射，263

单实现继承，65

单点登录 (SSO)，286

单表继承，125

单例类，92

SingularToPlural，219, 220

slice/[]，43

SOAP Web 服务，255–261
使用 ActionWebService，256–259
优势，261
定义，249, 255
使用 soap4r，259–261
与 REST 对比，261, 280

soap4r，259–261
记录 SOAP 调用，260
RPC 驱动程序，259
Ruby 库，259

SQL 注入攻击，108, 297

start_element()，270

有状态与无状态，144

无状态，144

语句修饰符，53

静态组件，151

StAX，269, 270

store，50

store_location()，145

XML 流式 API (StAX)，269, 270

字符串插值，42, 43

字符串，41–44
不可变性，76

Struts 应用程序
与 HTML 表单，174
登录，147
命名，134



路由输入，135
人员列表视图示例，134
保存或更新人员，140
*另见* 使用模拟对象测试，225
验证，142
*另见* ActionController
Stub对象与测试，229-230
失败案例，230
与FlexMock，229
简介，229
有效与无效参数，229
子类化，65
submit_tag，373
Subramaniam，Venkat，232
支持脚本，36-37
缓存中的Sweepers，182
switch，55-57
Symbol#to_proc，274
tabular_form_for，177
标签库，169
tag()，204
Tapestry，178
Target，234
Tasks标志，240
Ant中的任务，235
Tate，Bruce，132
teardown()，205
三元运算符，52
测试环境，33
与ActiveRecord，99
Test::Unit
    断言，198，204
    优势，198
    入门，199-205
    交互式测试，199
    生命周期方法，205
    Rails的扩展，212-216
    Ruby的块语法，203
    脚手架代码，212
    标签方法，204
    与单元测试，201
test_create()，215
test_index()，213
test_new()，215
测试，198-232
    验收测试，193
    与rcov，223f，224f，222-225
    与行为驱动开发，231
    黑盒测试，193-196
    缓存测试，184
    自定义辅助方法，171
    示例，218-222
        词形变化器，219-220
        静默警告，220-222
    测试数据管理，208，209
    功能测试，210-211
    集成测试，216-218
    与生命周期方法，204
    使用模拟对象，225-228
    与名称/值对，208
    命名约定，230-231
    概述，198-199
    Rails约定，212f，206-212
    Rails对Test::Unit的扩展，212-216
    Rake自动化，211-212
    相关资源，231-232
    ActionController中的路由测试，152
    使用Selenium，195f
    与stub对象，229-230
    Test::Unit基础，199-205
    单元测试，32，207-210
valid()，214
白盒测试，193
TestNG，231
text_field，175，178
TextMate，29
Through关联，123
throws，69
to_json，266
to_xml，250
to_yaml，265
Top Ten项目，293
ActiveRecord中的事务，125-128
    容器管理，127
    分布式，127
    本地，126-127
    其他，127-128
传递性持久化，121-122
树解析，270，272
Rails故障排除，197
true，53
类型安全，45，46，78
    Ruby与Java对比，88
单元测试，207-210
    断言，204
    定义，198
单元测试，32
unless，53
until，53
未验证输入，293–294
up()，102
upcase，76
upcase!，76
update()，112
update_attributes，141，143
ActiveRecord中更新记录，112
URL
    与控制器代码，151
    编辑与更新，153
    登录与登出，151
    RESTful路由中，252f，253
user_session，217

## V

valid()，214
validate，143
validates_each，125
验证，26，27f
    ActiveRecord中，113–116
        局限性，116
    错误，143
    Rails中，143
    Rails与Java对比，115
    与Struts，142，175
    与未验证输入，293，294
环境变量，49
Velocity，178
verify，150
ActionView中的视图辅助方法，169
vim，29

## W

Wanstrath，Chris，166
警告静默，220–222
Web应用，*见* ActionController；ActiveRecord
防范Web漏洞，299f，293–301
    应用拒绝服务，300
    访问控制失效，294–295
    身份验证与会话管理失效，295
    缓冲区溢出，296
    跨站脚本，296
    错误处理不当，298–299
    注入漏洞，297
    不安全的配置管理，301
    不安全的存储，300
    未验证输入，293–294
Web服务，247–281
    与DOM，279
    配置，279
    定义，247
    与Java，279
    JSON与Rails，265–266
    概述，247–248
    相关资源，281
    RESTful，252f，248–255
    选择合适的数据格式，278–280
    SOAP，255–261
    支持，247
    与Ruby中的XML输出，275–276
    与XML解析，266–274
        拉取，268–270
        推送，267–268
        树形，270–272
        与XPath，271–273
    与Builder构建XML，276–278
    YAML与XML对比，261–265
Web服务定义语言（WSDL），259
网站
    Acegi，302
    ActionController，166
    ActionView，197
    ActiveRecord介绍，132
    Ajax调查，184
    注解元数据，232
    AOP设计模式，281
    Apache Axis，256
    Apache Maven，206，245
    AppFuse，256
    认证插件，302
    授权插件，302
    Builder，281
    Capistrano，246
    中心认证服务，286
    Cerberus，243
    受检异常（Bruce Eckel），71
    Clover，222
    Cobertura，222
    覆盖率报告，232
    CruiseControl，243
    依赖注入与控制反转容器，281
    编辑器与IDE，29n
    探索性测试，32n
    FlexMock，227n
    HAML，197
    Hibernate，96
    iBatis，132
    Instant Rails，20n
    Rails国际化，116
    Internet Speculative Fiction Database，249
    JBehave，231
    JDOM，272，281
    jMock，226
    JRuby，128
    JSON，265，281
    JUnit，200
    Locomotive，21n
    Markaby，179，197
    Martin Fowler论接口，65
    memcached，166
    OWASP，302
    Rails主键，132
    Rails缓存测试插件，197
    Rails日志，166
    Rails路由DSL，166
    Rake，246
    Rake开发，246
    rcov，222
    REXML，281
    RSpec，231
    Ruby断点，164n
    Ruby文档，28
    Ruby on Rails手册，231
    Rails各版本安全漏洞，302
    Selenium，197
    SOAP4R，281
    SQL会话存储，166
    Stubba与Mocha使用，232
    Tapestry，178
    TestNG，231
    Velocity，178
    Wiki，21n
    YAML，281
    YAML Cookbook，264
    ZenTest，232
Weirich，Jim，246，281
while，53-54
白盒测试，193
空白字符，264
Wiki网站，21n
Windows
    Ruby解释器命名，22
    与Rails安装，20
write()，276
WSDL，259

## X

XML
    优势，261
    使用Builder，276-278
    元素，262
    Java处理，278
    命名空间，262
    Ruby中输出，275-276
    解析，266-274
        与XPath，271-273
        拉取，268-270
        推送，267-268
        树形，270-272
    流式API，269，270
    与YAML对比，261-265
XPath，271，273
    访问，273
    Ruby中的语法，274
XSS攻击，*见* 跨站脚本（XSS）
XT App Rails设置，98
XUnit框架，198

## Y

YAML
    与ActiveRecord设置，99
    与别名，99
    与锚点，99
    优势，262
    复杂性，264
    用于配置，279
    Cookbook，264
    缩进，263
    与JSON对比，265
    命名空间，263
    转换为Ruby对象，263
    简单映射，263
    与XML对比，262，264
    网站，281
    空白字符，264
    与XML对比，261-265
yield，94

## Z

Zendtest，232
