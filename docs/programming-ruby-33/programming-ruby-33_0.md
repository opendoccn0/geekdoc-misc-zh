
![](img/cover.jpg)

![Pragmatic Bookshelf](img/cover.jpg "Pragmatic Bookshelf")

# Programming Ruby 3.3

### 务实程序员指南

### 作者：Noel Rappin，与 Dave Thomas 合著

版本：P1.0（2024 年 1 月）

版权所有 © 2024 The Pragmatic Programmers, LLC。本书授权给购买者个人使用。我们未设置版权保护，因为这会限制您将其用于自身目的的能力。请不要辜负这份信任——您可以在所有设备上使用本书，但请不要与团队其他成员、朋友或通过文件共享服务分享此副本。谢谢。

制造商和销售商用于区分其产品的许多名称已被声明为商标。当这些名称出现在本书中，并且 The Pragmatic Programmers, LLC 已知存在商标声明时，这些名称已以首字母大写或全大写形式印刷。The Pragmatic Starter Kit、The Pragmatic Programmer、Pragmatic Programming、Pragmatic Bookshelf 以及链接 *g* 设备是 The Pragmatic Programmers, LLC 的商标。

本书的编写已采取一切预防措施。但是，出版商对错误或遗漏，或因使用本书所含信息（包括程序清单）可能导致的任何损害不承担责任。

## 关于 Pragmatic Bookshelf

Pragmatic Bookshelf 是一家敏捷出版公司。我们在这里是因为我们希望改善开发者的生活。我们通过创建及时、实用的书籍来实现这一目标，这些书籍由程序员为程序员编写。

我们的 Pragmatic 课程、研讨会和其他产品可以帮助您和您的团队创建更好的软件并获得更多乐趣。有关更多信息以及最新的 Pragmatic 书籍，请访问 [`pragprog.com`](http://pragprog.com)。

我们的电子书不包含任何数字版权管理，并且始终无 DRM。我们开创了 beta 书概念，您可以在书籍仍在编写时购买和阅读，并向作者提供反馈，以帮助为每个人制作更好的书籍。所有购买者均可获得的免费资源包括源代码下载（如适用）、勘误和讨论论坛，所有这些都可在 pragprog.com 的书籍主页上找到。我们在这里是为了让您的生活更轻松。

### 新书公告

想了解我们的最新书籍和公告，以及偶尔的特别优惠吗？只需在 [pragprog.com](https://pragprog.com) 上创建一个帐户（只需一个电子邮件地址和密码），然后选择复选框以接收新闻通讯。您也可以在 Twitter 上关注我们，账号为 @pragprog。

### 关于电子书格式

如果您直接从 [pragprog.com](https://pragprog.com) 购买，您将获得所有可用格式的电子书，价格统一。您可以通过 Dropbox 在所有设备（包括 iPhone/iPad、Android、笔记本电脑等）之间同步电子书。您可以在版本有效期内免费获得更新。当然，您也可以随时返回并重新下载您的书籍。从 Amazon Kindle 商店购买的电子书受 Amazon 政策的约束。Amazon 文件格式的限制可能导致电子书在不同设备上显示不同。有关更多信息，请参阅我们的常见问题解答 [pragprog.com/#about-ebooks](https://pragprog.com/support/#about-ebooks)。要了解有关本书的更多信息并访问免费资源，请访问本书主页 [`pragprog.com/book/ruby5`](https://pragprog.com/book/ruby5)。

感谢您持续的支持，

Pragmatic Bookshelf

本书制作团队包括：Dave Thomas（出版人）Janet Furlow（首席运营官）Tammy Coron（执行编辑）Katharine Dvorak（开发编辑）Corina Lebegioara（文字编辑）Potomac Indexing, LLC（索引）Gilson Graphics（排版）

如需客户支持，请联系 support@pragprog.com。

如需国际版权事宜，请联系 rights@pragprog.com。

版权所有 © 2024, The Pragmatic Bookshelf。

# *Programming Ruby 3.3: The Pragmatic Programmers’ Guide* 早期赞誉

这本书内容广博且深入，使其成为一本有用的长期伴侣。我要说这对 Ruby 社区来说是一个巨大的胜利。

| → | Stefan Magnuson |

|  | 软件开发者 |

*Programming Ruby 3.3: The Pragmatic Programmers’ Guide* 对于任何希望开始使用 Ruby 开发软件工具和系统的人来说，都是一份宝贵的资源。得益于详尽的技术解释和示范性代码示例，本书将使您掌握 Ruby 的所有构建模块，并帮助您释放其全部潜力。

| → | Nishant Roy |

|  | 工程经理 |

我很高兴看到这本启发了一整代 Rubyist 的书得以复兴。我很兴奋地看到——并使用——下一代读者受此启发而构建的东西。

| → | Kevin Murphy |

|  | 软件开发者 |

# 前言

这是《Programming Ruby》的第五版，许多 Ruby 开发者称之为“镐头书”。它涵盖了 Ruby 3.3 及之前的所有版本。

自本书上一版以来，Ruby 持续发展和演进。新的语法被添加；旧的语法被完善。主要的新特性，如模式匹配和类型签名，现在已成为语言的一部分。当时不存在或处于早期开发阶段的工具，现在已被全球 Ruby 开发者广泛使用。整个生态系统蓬勃发展。

镐头书将继续作为您的指南，帮助您学习 Ruby 语言，理解 Ruby 各部分如何协同工作，以及如何使用最受欢迎和最重要的 Ruby 工具。

## 为什么选择 Ruby？

当 Dave Thomas 和 Andy Hunt 撰写第一版时，他们解释了 Ruby 的吸引力。他们写道：“当我们发现 Ruby 时，我们意识到我们找到了一直在寻找的东西。与我们使用过的任何其他语言相比，Ruby 更不会妨碍您。您可以专注于解决手头的问题，而不是与编译器和语言问题作斗争。这就是它如何帮助您成为更好的程序员：通过让您有机会将时间花在为用户创造解决方案上，而不是为编译器创造解决方案。”

这种信念在今天更加强烈。在 1993 年 2 月 24 日首次发布三十多年后，Ruby 仍然使开发者能够专注于他们的解决方案——从最小的实用脚本到拥有数十亿美元收入的公司的服务。Ruby 可以支持这一切。

## 关于 Ruby 版本的说明

镐头书的这一版记录了 Ruby 3.3 及之前的所有版本。新的 Ruby 版本每年在 12 月 25 日发布。本书的代码是针对 Ruby 3.3 预览版 2 开发的，但我们预计 Ruby 3.3 正式版不会有重大变化。

在本书中，我们通常不注明哪个 Ruby 版本引入了新功能，但您可以在附录 5 ​*Ruby Changes*​ 中找到主要变更的简要列表。我们建议参考 Victor Shepelev 的 Ruby Evolution 页面 [`rubyreferences.github.io/rubychanges/evolution.html`](https://rubyreferences.github.io/rubychanges/evolution.html)，以获取自 Ruby 2.0 以来实现的所有变更的完整列表。

我们究竟使用哪个版本的 Ruby 来编写本书？让我们问问 Ruby：

```
$ ruby -v
ruby 3.3.0dev (2023-11-01T17:47:26Z master 909afcb4fc) [arm64-darwin23]
```

这说明了一个重要观点。本书中的大多数代码示例在每次格式化书籍时都会执行。当您看到程序的输出时，该输出是通过运行代码并将结果插入书中产生的。

## 符号约定

字面代码示例使用无衬线字体显示：

```
class SampleCode
  def run
    #...
  end
end
```



在本书中，类名后跟一个井号再跟方法名，例如 `Fred#do_something`，表示对实例方法的引用（此处指 `Fred` 类的 `do_something` 方法）。类方法使用点号书写，如 `Fred.new`，而 `Fred.EOF` 是一个类常量。在其他 Ruby 文档中，你可能会看到类方法写作 `Fred::new`。这是完全有效的 Ruby 语法；我们只是认为 `Fred.new` 读起来更不易分心，而且在实践中更为常见。

使用井号字符来表示实例方法是一个艰难的决定。它并非有效的 Ruby 语法，但我们认为区分特定类的实例方法和类方法很重要。当你看到我们使用 `File.read` 时，你知道我们指的是类方法 `read`。而当我们使用 `File#read` 时，我们指的是实例方法 `read`。这一约定在大多数 Ruby 讨论和文档中是标准的。

在讨论各种命令或 Ruby 代码片段时，我们会将命令的可变部分放在尖括号中。因此，如果我们说 `rbenv global <VERSION>`，这意味着括号内的部分不是命令的字面部分，你需要将其替换为你想要使用的实际值，例如 `rbenv global 3.3.0`。

本书包含许多 Ruby 代码片段。在可能的情况下，我们尝试展示它们运行时会发生什么。在某些情况下，我们在表达式所在行显示表达式的值。这里有一个例子：

| ​ | `a = 1` |
| --- | --- |
| ​ | `b = 2` |
| ​ | `a + b` *# => 3* |

在这里，你可以看到计算 `a + b` 的结果是值 `3`，显示在行尾的注释中，`# => 3`。如果你将这段代码片段输入文件并使用 Ruby 执行，你不会看到值 `3` 输出——你需要使用像 `puts` 这样的方法才能将值写入程序的输出。

| ​ | `a = 1` *# => 1* |
| --- | --- |
| ​ | `a + 2` *# => 3* |

如果程序产生更复杂的输出，我们会在程序代码后显示：

| ​ | `3.times { puts "Hello!" }` |
| --- | --- |
| *输出：* | |
| ​ | `Hello!` |
| ​ | `Hello!` |
| ​ | `Hello!` |

在一些库文档中，我们想展示输出中空格出现的位置。你会看到这些空格显示为 ␣ 字符。

除非我们试图强调某个观点或突出特定的语言特性，否则 Ruby 代码示例已按照 Standard gem^([[1]](#f_0009.xhtml_FOOTNOTE-1)) 的规则进行格式化。

命令行调用以常规字体显示文字，你提供的参数以斜体字体显示。可选元素显示在方括号中。

`ruby <flags>` *progname* `<arguments>`

为了与本书前几版的风格保持一致，我们在正文中指代作者集体时使用“我们”一词。许多内容来自前四版，我（Noel）不想将任何功劳归于 Dave Thomas、Andy Hunt 和 Chad Fowler 之前的工作。也就是说，即使以“我们”为前缀，关于最新 Ruby 特性的观点也只是我（Noel）的观点，并非试图替前几任作者代言。

## 路线图

本书正文分为五个部分，每个部分都有其独特的风格，并涉及 Ruby 语言的不同方面。

第一部分，Ruby 的方方面面，是一个 Ruby 教程。它从关于在你的系统上运行 Ruby 的说明开始，接着是一个关于 Ruby 独有的术语和概念的简短章节。初始章节还包括足够的基本语法，以便其他章节能够理解。教程的其余部分是对 Ruby 的自上而下的审视。在那里，我们讨论类和对象、类型、表达式以及构成语言的所有其他内容。我们以关于单元测试的章节结束。

第二部分，Ruby 在其环境中，探讨了 Ruby 的一个伟大之处，即它与其环境的集成程度。在这里，你将找到关于使用 Ruby 的实用信息：使用解释器选项、使用 `irb`、记录你的 Ruby 代码、类型检查以及打包你的 Ruby gems 以便其他人可以使用它们。

第三部分，Ruby 精粹，包含更高级的材料。在这里，你将找到关于将 Ruby 用于 Web、Ruby 风格、鸭子类型概念、对象模型、元编程、反射和对象空间的所有细节。你第一次阅读时可能可以快速浏览，但我们认为当你开始认真使用 Ruby 时，你会回过头来参考它。

第四部分，Ruby 语言参考，包含关于语法的更完整说明以及对前三个部分讨论的语言特性的更完整文档。

第五部分，Ruby 库参考，并非整个 Ruby 库的完整参考——那在 [`docs.ruby-lang.org/en`](https://docs.ruby-lang.org/en) 上更容易获得——但它是库中最常用和最有用功能的指南。

你应该如何阅读这本书？嗯，根据你对编程（尤其是面向对象编程）的专业水平，你最初可能只想阅读本书的几个部分。以下是我们的一些建议。

如果你是初学者，你可能想从第一部分的教程材料开始。在开始编写程序时，请将库参考放在手边。熟悉基本类，如 `Array`、`Hash` 和 `String`。随着你对环境越来越熟悉，你可能想研究第三部分中的一些更高级的主题。

如果你已经熟悉 JavaScript、Python 或 Java，那么我们建议你阅读第 1 章，入门，它讨论了安装和运行 Ruby，然后是第 2 章的介绍，Ruby.new。从那里，你可能想采取更慢的方法，继续阅读后续的教程，或者你可以跳到第三部分开始的详细内容，然后是第四部分的语言参考和第五部分的库参考。

专家、大师和“我不需要什么该死的教程”类型可以直接跳到第 24 章的语言参考，语言参考：字面类型和表达式，浏览库参考，然后将这本书用作（相当有吸引力的）咖啡杯垫。

当然，从头开始逐页阅读也没有错。

别忘了：如果你遇到无法解决的问题，可以获得帮助。更多信息，请参见附录 1，Ruby 故障排除。

## 资源

访问 Ruby 网站 [`www.ruby-lang.org`](http://www.ruby-lang.org) 查看最新消息。你可以在 [`www.ruby-lang.org/en/community`](https://www.ruby-lang.org/en/community) 找到社区资源列表，包括官方邮件列表和 Discord 服务器。

我们当然很乐意收到你的来信。欢迎提出评论、建议、文本中的错误以及示例中的问题。请通过 rubybook@pragprog.com 给我们发邮件。

如果你在书中发现错误，可以将它们添加到勘误页面 [`devtalk.com/books/programming-ruby-3-2-5th-edition/errata`](https://devtalk.com/books/programming-ruby-3-2-5th-edition/errata)。如果你阅读的是本书的 PDF 版本，也可以通过点击页面页脚中的链接来报告勘误。

你可以在 [`www.pragprog.com/titles/ruby5`](https://www.pragprog.com/titles/ruby5) 找到本书几乎所有代码示例的源代码链接。

所有这些都已说明，让我们开始学习 Ruby 吧。

#### 脚注

[[1]](#f_0007.xhtml_FNPTR-1)

[`github.com/testdouble/standard`](https://github.com/testdouble/standard)

版权所有 © 2024, The Pragmatic Bookshelf.

# 致谢



2001 年 1 月，我为自己买了一本编程书作为生日礼物。封面上有一把镐，作者是《程序员修炼之道》的两位作者。这本书讲的是我从极限编程邮件列表上听说的一个来自日本的新编程语言，听起来非常有趣。

我无法用言语充分感谢戴夫·托马斯和安迪·亨特。我几乎无法开始列举从购买那本最初的书以及与 The Pragmatic Bookshelf 的交往中获得了多少。也感谢查德·福勒在本书后续版本中的工作。我从你们三位那里继承了一本伟大的书，我希望这个版本能继续将人们带入 Ruby 语言和 Ruby 社区。

从一时兴起买一本书，到二十多年后成为更新这本书的人，这条路没有大量的帮助是不可能走出来的。

尽管我热爱 Ruby 这门语言，但我也热爱 Ruby 社区以及通过 Ruby 认识的许多许多人。开始列名单的风险在于，我肯定会无意中遗漏某个人，但我想特别感谢格雷格·波拉克、杰森·塞弗、阿维迪·格林、詹姆斯·爱德华·格雷二世、贝琪·海贝尔、贾斯汀·瑟尔斯、马蒂·豪格、凯莉·米勒、布莱恩·霍根、雷·海托尔、Fable Tales、马特·波利托、埃文·莱特、艾莉森·麦克米伦和吉姆·雷姆西克。我还可以列出更多人——感谢你们所有人。

马克·古兹迪亚尔是我的研究生导师，也是鼓励我写作和教授编程的人。

不知何故，这已经是我与编辑凯瑟琳·德沃夏克合作的第七本书了。一如既往，她让编写这本书变得更容易，并帮助将这本书组织成最连贯的形式。The Pragmatic Bookshelf 的戴夫·兰金是同意让我参与这本书的人。非常感谢这个机会和信任票。

以下人员审阅了全部或部分书稿，他们的反馈和知识使这本书变得更好、更准确：让·布西耶、阿维迪·格林、克里斯·霍乌利斯、加比·杰克、伯纳德·凯夫林、布莱恩·莱斯佩兰斯、斯特凡·马格努森、凯文·墨菲、瑞安·普林茨、尼尚特·罗伊、维克多·谢佩列夫和布兰登·韦弗。

我生命中的一切都因为我的家人而变得更好。感谢我的孩子们，阿米特和埃利奥特，他们以多种方式丰富了我的生活。而对我的妻子艾琳，这些简短的句子无法表达我有多爱你，以及你的爱和支持对我意味着什么。

版权所有 © 2024, The Pragmatic Bookshelf.

# 第一部分

Ruby 的方方面面

> 欢迎来到 Ruby！第一部分是一个教程，涵盖了理解一个相当规模的 Ruby 应用程序所需的所有 Ruby 知识。我们将探索语法和标准库中最重要的部分，并在 Ruby 拥有特别有趣或强大工具的地方超越基础知识。

# 第 1 章

入门

我们将在本书中花大量时间讨论 Ruby 语言。在此之前，我们希望确保你能在你的计算机上安装并运行 Ruby。这样，你就可以在阅读时尝试示例代码并自行实验。如果你想学习 Ruby，你应该养成边阅读边写代码的习惯。

如果你不习惯使用命令行，我们可以提供帮助。请翻到附录 3，命令行基础，我们将为你提供入门所需的所有信息。

## 安装 Ruby

你的操作系统很可能已经安装了 Ruby。尝试在命令提示符下输入`ruby --version`——你可能会惊喜地发现。但你可能会发现 Ruby 版本已经过时。例如，在撰写本文时，MacOS 自带 Ruby 2.6.10，这比当前的 Ruby 版本落后了好几个版本。

本书中的示例是针对 Ruby 3.3 编写的。虽然大多数代码在旧版本的 Ruby 中也能运行，但出于性能和安全原因，你应该尝试使用最新版本。有关每个迭代版本中添加的功能和对 Ruby 所做的更改，请参阅附录 5，Ruby 变更。

你可以通过多种不同的方式安装 Ruby，因此提供通用的安装说明有点像选择你自己的冒险故事。本书中的大多数示例假设你使用的是响应 Linux 风格命令的 Linux 或 Unix 风格系统。这包括所有 Linux 发行版、macOS、运行 Windows 子系统 Linux（WSL）的 Windows 系统^([[2]](#f_0018.xhtml_FOOTNOTE-2))，以及大多数 Docker^([[3]](#f_0018.xhtml_FOOTNOTE-3))容器和基于云的开发环境，如 Replit。^([[4]](#f_0018.xhtml_FOOTNOTE-4))

也就是说，Ruby 确实可以在 Windows 上运行。在 Windows 上管理 Ruby 安装的过程有所不同，我们将在本章后面详细介绍。

请注意，Ruby 安装的工具确实经常变化，一些具体的说明可能已经过时或被更新的工具取代。

| 选择不安装 |

| --- |

| ![images/aside-icons/info.png](img/info.png) | 如果你出于某种原因不想在计算机上安装任何东西，你可以利用基于云的开发环境，如 Replit 或 GitHub Codespaces。这些环境使你能够在浏览器中编写代码，并在基于云的虚拟机上运行它。 |

### 使用 rbenv 版本管理器安装 Ruby

为了方便我们安装 Ruby，我们将使用一个版本管理器，这是一个允许你在同一台机器上安装和切换多个 Ruby 版本的工具。使用版本管理器来处理 Ruby 安装有很多原因。能够轻松地在多个 Ruby 版本之间切换，使你能够灵活地处理可能在不同时间编写的多个项目。此外，版本管理器是为了易于安装而创建的，因此使用版本管理器安装多个 Ruby 版本比单独安装一个版本更容易。更强大且更易于使用是一个难以击败的组合。如果你只对下载一个 Ruby 版本感兴趣，可以在[`www.ruby-lang.org/en/documentation/installation`](https://www.ruby-lang.org/en/documentation/installation)找到按系统分类的说明。

我们将在本书中使用的工具叫做`rbenv`。^([[5]](#f_0018.xhtml_FOOTNOTE-5)) `Rbenv`并不是唯一的 Ruby 版本管理器，但它可能是目前最常用的。其他常用的版本管理器是`RVM`^([[6]](#f_0018.xhtml_FOOTNOTE-6))和`chruby`。^([[7]](#f_0018.xhtml_FOOTNOTE-7))（是的，拥有名为“`RVM`”和“`rbenv`”的竞争工具确实令人困惑。）如果你使用版本管理器来管理多种语言，你可能想看看一个名为`asdf`的项目，它统一了不同语言的版本管理器，^([[8]](#f_0018.xhtml_FOOTNOTE-8))并且在 Ruby 社区中正迅速普及。

我们将通过方便提供的`rbenv-installer`程序来安装`rbenv`。如果执行别人的 shell 脚本让你感到紧张，你可以在运行之前检查该脚本：[`github.com/rbenv/rbenv-installer/blob/main/bin/rbenv-installer`](https://github.com/rbenv/rbenv-installer/blob/main/bin/rbenv-installer)。

从命令终端，输入以下命令（为适应页面宽度，此处分行显示）：

| ​  | ​$ ​​**curl**​​ ​​**-fsSL**​ |

| ​  | https://github.com/rbenv/rbenv-installer/raw/HEAD/bin/rbenv-installer &#124; bash |

`Curl`是一个用于访问 URL 并对返回值执行有用操作的命令行工具——在这种情况下，它从`rbenv` GitHub 仓库检索一个 shell 脚本，并将其传递给`bash` shell 执行。



此脚本将使用适合您系统的包管理器安装 `rbenv`，同时还会安装一个名为 `ruby-build` 的辅助程序，用于管理不同 Ruby 版本的下载和安装。

安装命令可能会产生大量输出——尤其是在使用 Homebrew 包管理器的 MacOS 系统上。在 Mac 上，它应该以以下内容结束（WSL 下的 Windows 用户可能会看到不同的内容）：

```
All done! Note that this installer does NOT edit your shell configuration files:
1. Run 'rbenv init' to view instructions on how to configure rbenv for your shell.
2. Launch a new terminal window after editing shell configuration files.
```

按照说明，运行 `rbenv init`。这是在运行 zshell 的 Mac 上的输出（您的说明可能有所不同）：

```
$ rbenv init
# Load rbenv automatically by appending
# the following to ~/.zshrc:

eval "$(rbenv init - zsh)"
```

无论您的设置如何，您在此说明中应该获得的是：

*   包含您需要更新的 shell 配置的文件
*   需要添加到文件末尾的文本

您需要将建议的文本行添加到配置文件的末尾，并打开一个新的终端窗口。更改仅在窗口加载时生效，因此启动 `rbenv` 最简单的方法是打开一个新的终端窗口。如果您对如何使用终端有任何疑问，请参阅附录 3，命令行基础。

现在，让我们安装一个特定的 Ruby 版本。

### 使用 rbenv 安装 Ruby

`Rbenv` 允许您使用命令 `rbenv install -l` 查看您最可能想要安装的 Ruby 版本列表。以下是当前列表（在我撰写本文时，3.3.0 尚未完全发布）：

```
$ rbenv install -l
2.7.8
3.0.6
3.1.4
3.2.2
jruby-9.4.2.0
mruby-3.2.0
picoruby-3.0.0
truffleruby-22.3.1
truffleruby+graalvm-22.3.1

Only latest stable releases for each Ruby implementation are shown.
Use 'rbenv install --list-all / -L' to show all local versions.
```

此列表包含各种 Ruby 实现的最新补丁版本。您可以看到主要 Ruby 版本 2.7、3.0、3.1、3.2 和 3.3 的当前次版本。（在谈论不同的 Ruby 实现时，主要的一个有时被称为 CRuby，有时被称为 MRI，即“Matz's Ruby Interpreter”。）还有一些我们这里不会多谈的其他版本。JRuby^([[9]](#f_0018.xhtml_FOOTNOTE-9)) 是一个在 Java 虚拟机上运行的 Ruby 版本。Mruby 是一个用于在嵌入式硬件上运行的特殊精简版 Ruby。TruffleRuby^([[10]](#f_0018.xhtml_FOOTNOTE-10)) 是一个专注于高性能的语言实现。

我们现在的兴趣是 Ruby 3.3.0，我们可以使用命令 `rbenv install 3.3.0` 来安装它。（如果您阅读时 Ruby 3.3.0 尚未发布，您可以使用 3.2.2 或 3.3.0-dev。）如果您在列表中看不到最新版本的 Ruby，并且您之前安装过 `rbenv`，您可能会收到关于如何更新 `ruby-build` 以在列表中获取更新 Ruby 版本的说明。请注意，没有任何 `rbenv` 命令要求我们拥有超级用户权限或使用 `sudo`。Ruby 版本管理器（包括 `rbenv`）的乐趣之一是它们在您的主目录内完成所有操作——您不需要任何特殊的系统权限来安装或使用新的 Ruby 版本。

```
$ rbenv install 3.3.0
To follow progress, use
'tail -f <REDACTED>'
or pass --verbose
Installing openssl-3.1.0...
Installed openssl-3.1.0 to /Users/noel/.rbenv/versions/3.3.0

Installing ruby-3.3.0...
ruby-build: using readline from homebrew
ruby-build: using gmp from homebrew
Installed ruby-3.3.0 to /Users/noel/.rbenv/versions/3.3.0
```

您的输出可能会略有不同，具体取决于确切的版本号以及您是否正在重新安装 Ruby 版本。

我们可以使用 `rbenv versions` 来验证 Ruby 版本是否已安装，例如：

```
$ rbenv versions
* system
  3.3.0
```

这里的 `system` 是操作系统预定义的 Ruby（如果存在的话），星号显示当前活动的版本。

目前，系统 Ruby 仍然处于活动状态。让我们改变这一点。

### 使用 rbenv 切换 Ruby

这就是我们开始看到回报的地方。一旦安装了不同的 Ruby 版本，`rbenv` 允许我们使用多种方式来切换正在使用的 Ruby 版本。

命令 `rbenv local <version>` 会更改您当前所在目录的 Ruby 版本：

```
$ ruby --version
ruby 2.6.10p210 (2022-04-12 revision 67958) [universal.arm64e-darwin22]

$ rbenv local 3.3.0

$ ruby --version
ruby 3.3.0 (2023-11-02T22:34:58Z master ac8ec004e5) [arm64-darwin23]
```

如果您认为已安装的新 Ruby 似乎不可用，您可能需要运行命令 `rbenv rehash`。此命令不产生输出，但它确实使 `rbenv` 能够使用新安装的 Ruby。

此目录设置即使您离开目录并返回也会持续存在。（如果您不希望更改超出当前会话持续存在，您可以使用 `rbenv shell <VERSION>` 代替 `rbenv local`。）

```
$ cd ..

$ cd test

$ ruby --version
ruby 3.3.0 (2023-11-02T22:34:58Z master ac8ec004e5) [arm64-darwin23]
```

`Rbenv` 通过在目录中放置一个名为 `.ruby-version` 的文件来实现这一点，该文件仅包含您为该目录设置的 Ruby 版本号。

```
% cat .ruby-version
3.3.0
```

此文件也反向工作。如果您安装了 `rbenv` 并且切换到包含 `.ruby-version` 文件的目录，将会发生以下两种情况之一。如果已安装，`Rbenv` 将自动切换到该 Ruby 版本；如果未安装，它将警告您该目录需要一个未安装的 Ruby。许多 Ruby 项目使用 `.ruby-version` 文件来指定其 Ruby 版本，并且所有 Ruby 版本管理器都尊重这一点。

如果您想为未指定自身版本的目录设置默认 Ruby 版本，可以使用 `rbenv global <version>` 来完成。

这可能比您预期的安装 Ruby 工作量更大。如果您只想使用单个 Ruby 版本，我们会同意。但您在这里所做的，是为自己提供了极大的灵活性。也许将来会出现一个项目，根据其 `.ruby-version` 文件使用 Ruby 2.7.5。这不是问题——使用 `rbenv install 2.7.5`，`rbenv` 将自动从 `.ruby-version` 文件中获取版本。

### rbenv 实际在做什么？

`Rbenv` 试图以尽可能少地改变您常规终端环境的方式提供其动态行为。

Unix 终端使用一个名为 `PATH` 的全局环境变量来确定在您输入命令时查找可执行程序的目录。如果您查看终端的配置文件，您可能会看到 `PATH` 变量被修改。



当 `rbenv init` 命令作为终端设置的一部分执行时，它会在你的 `PATH` 环境变量最前面插入一个目录，这样操作系统在查找其他任何位置之前，会先在 rbenv 目录中查找。该目录包含一组 rbenv 称为“垫片”的小程序，它们匹配你所有 Ruby 版本中的所有可执行命令。（这就是为什么在安装新 Ruby 版本后可能需要运行 `rbenv rehash` 来刷新此目录的原因。）当你调用像 `ruby` 或（稍后你会看到的）`irb` 这样的 Ruby 命令时，rbenv 垫片会首先被遇到，它会动态选择哪个 Ruby 版本处于活动状态，通常基于是否存在 `.ruby-version` 文件。然后，该命令会被移交给当前版本中的实际可执行程序。你可以看到这些实际的版本，它们位于你的主目录 `~/.rbenv/versions` 中。

## 为 Windows 安装 Ruby

Ruby 在 Windows 上不像在 Unix 发行版或 MacOS 中那样是默认选项，但它可以被安装和使用，并且可以与底层环境交互以自动化特定于 Windows 的资源。

我们将重点介绍在 Windows 上安装 Ruby 的两种方式：使用 Windows Subsystem for Linux (WSL)^([[11]](#f_0018.xhtml_FOOTNOTE-11))，它允许你在 Windows 系统中运行 Linux 命令行终端；以及使用 RubyInstaller^([[12]](#f_0018.xhtml_FOOTNOTE-12)) 安装一个 Windows 应用程序，让你能够执行 Ruby 程序。

这两种不同类型的 Ruby 可以安装在同一台机器上，并且有不同的用途。使用 WSL 为你提供了一个实际上是一个 Linux 发行版的命令 shell，允许你无缝地使用本书中的任何其他 Ruby 工具。使用 RubyInstaller 让你可以从常规的 Windows PowerShell 提示符中访问 Ruby，允许你从文件资源管理器执行 Ruby 程序，并让你访问特定于 Windows 的库。

无论你想以哪种方式运行 Ruby，你还应该安装 Windows Terminal，以便拥有一个功能齐全的终端程序。你可以在 [`docs.microsoft.com/en-us/windows/terminal/install`](https://docs.microsoft.com/en-us/windows/terminal/install) 下载 Windows Terminal，那里也会有关于如何将其设置为默认终端程序的说明。从 Windows Terminal 中，你可以使用 Microsoft 的 PowerShell 或 WSL shell 设置新的命令行会话。（你也可以使用 Visual Studio Code 的终端来运行任一种命令行。）

另外，如果你需要关于 Unix 命令行如何工作的简要教程，请参阅附录 3，命令行基础。

### 使用 Windows Subsystem for Linux

Windows Subsystem for Linux (WSL) 允许你在 Windows 设置中运行 Linux 发行版二进制文件，而不会产生使用虚拟机或 Docker 容器的性能损失。WSL 定义了 Linux 操作系统命令和 Windows 操作系统之间的连接，允许你从命令行透明地运行你喜欢的 Linux 发行版，而完全不必处理 Windows 部分。你还可以让像 Visual Studio Code 或 RubyMine 这样的编辑工具与 WSL 交互，同时运行你的 Ruby 代码。

我们将在这里介绍如何使用 WSL 的基础知识，但如果你需要更多信息，可以从 Microsoft 获取官方文档。^([[13]](#f_0018.xhtml_FOOTNOTE-13))

#### 安装 WSL

使用 Ruby 与 WSL 的第一步是安装 WSL 本身。根据 WSL 网站，你需要运行 Windows 10 版本 2004 或更高版本（内部版本 19041 或更高版本）或 Windows 11 才能使其工作。我们在这里安装的是 WSL 版本 2。

你需要打开一个管理员 Windows 命令终端——无论是 PowerShell 还是常规终端都可以，但它必须是一个管理员 shell。在 Windows 11 中，获取管理员 shell 最简单的方法是右键单击开始菜单并选择“Windows Terminal (管理员)”选项，这将以管理员 shell 打开 Windows Terminal。根据你的 Windows 版本，你可能会被提示是否允许该程序对你的系统进行更改。选择是。

在管理员 shell 中，输入命令 `wsl --install`。这将为我们提供默认的 Linux 安装，即 Ubuntu。完成后的会话看起来像这样，但下载和安装过程可能需要一些时间。

```
PS C: \Users\noelr> wsl --install
Installing: Virtual Machine Platform
Virtual Machine Platform has been installed.
Installing: Windows Subsystem for Linux
Windows Subsystem for Linux has been installed.
Downloading: WSL Kernel
Installing: WSL Kernel
WSL Kernel has been installed.
Downloading: GUI App Support
Installing: GUI App Support
GUI App Support has been installed.
Downloading: Ubuntu
The requested operation is successful.
Changes will not be effective until the system is rebooted
```

重新启动系统。这可能需要一些时间。

当系统重新启动后，打开 Windows Terminal。选项卡栏中的下拉菜单现在应该会给你一个 Ubuntu 提示符的选项。你可能会被提示执行 `sudo apt-get update` 来更新 Ubuntu 发行版中的程序。

然后你会被提示为 WSL 创建一个 Unix 帐户：

```
Installing, this may take a few minutes.
Please create a default UNIX user account.
The username does not need to match your Windows username
For more information visit: httos://aka.ms/wslusers
Enter new UNIX username:
```

该用户名与你的 Windows 帐户没有任何关联——它是一个全新的帐户，用于你使用 WSL 安装的 Linux 发行版。输入用户名后，系统会提示你输入密码。你不会每次打开 WSL 终端时都被要求输入密码，但你应该把它记下来以防万一，因为有一天你可能需要 `sudo` 执行某些操作，而在获得超级用户权限之前，你会被要求输入密码。（问问我们是怎么知道的。）话虽如此，不要依赖这个密码默认就是超级安全的；root WSL 用户没有密码。

此时，你可以通过单击选项卡栏中 + 号旁边的向下箭头并从菜单中选择 Ubuntu，使用 Windows Terminal 打开 WSL 终端。

#### 在 WSL 下安装 Ruby

我们已经完成了一部分，但默认的 Ubuntu 安装不包含 Ruby 或版本管理器。这些说明改编自 [`gorails.com/setup/windows/10#linux-subsystem`](https://gorails.com/setup/windows/10#linux-subsystem)。

Ubuntu 发行版使用一个名为 `apt-get` 的包管理器来分发其应用程序。我们需要安装一些依赖项：

```
$ sudo apt-get update
$ sudo apt-get install git-core curl
$ sudo apt-get install zlib1g-dev build-essential libssl-dev
$ sudo apt-get install libreadline-dev libyaml-dev libsqlite3-dev sqlite3
$ sudo apt-get install libxml2-dev libxslt1-dev libcurl4-openssl-dev
$ sudo apt-get install software-properties-common libffi-dev
```

第一行更新 `apt-get` 本身，以便你可以获得所有内容的最新版本，接下来的几行安装 Ruby 所需的包。请注意，你可以在一行中完成所有这些安装（我们在这里为了页面宽度而将其拆分）。




此时，你应该能够按照使用 rbenv 版本管理器安装 Ruby 中的说明来安装 rbenv 版本管理器了。前面提到的 GoRails 网站上的 rbenv 说明略有不同，但两者都应该有效。

#### 使用 WSL 和 Ruby

你应该已经准备就绪，可以通过打开一个新的 WSL 终端并输入 `irb` 来确认。在 WSL 中，你可以使用本书其他地方描述的任何 Unix 工具。

Ruby 程序可以从 WSL 命令行使用 `ruby` 命令调用，我们将在第 14 章 命令行中的 Ruby 中讨论这一点。有点棘手的地方在于文件共享。WSL 实际上设置了其自己的文件系统。出于性能原因，建议你将 WSL 代码中使用的所有文件都保存在 WSL 文件系统中（因为显然两个系统之间的文件读写开销很大）。

话虽如此，共享文件是可能的。Windows 文件在 WSL 中位于 `mnt` 目录下（“mount point”的缩写）。你的 C: 盘是 `/mnt/c`。你可以使用该路径作为前缀来访问 Windows 文件。其他驱动器，如网络驱动器，也可以连接到挂载点，但这并非默认设置。

从 Windows 端看，WSL 文件在文件资源管理器中显示在它们自己的“Linux”标题下。你可以右键单击这些文件并在 Windows 编辑器中打开它们，但不能直接从 Windows 文件系统在 WSL 中调用它们。（理论上，你可以创建一个快捷方式，该快捷方式调用一个终端和一个 bash 命令来运行 WSL 文件。）

Visual Studio Code 有一个 WSL 扩展，你可以安装它，允许你从常规的 Windows 版本的 Visual Studio Code 加载 WSL 目录。使用 WSL 的 `ruby` 运行该目录，并使用 WSL 终端作为提示符。类似地，RubyMine 允许你将 WSL 连接为远程解释器，打开一个 WSL 项目，并使用 WSL Ruby 运行它。

### 使用 RubyInstaller

尽管 WSL 很好，并且能够与现有的 Ruby 工具无缝集成，但从 Windows 用户的角度来看，它确实有一些缺点。WSL 有一些性能开销，包括占用大量内存。它也不能直接与 Windows 系统集成，这意味着你无法执行特定于 Windows 的操作。

Windows 有一个原生的 Ruby 安装程序，它就叫做 RubyInstaller。^([[14]](#f_0018.xhtml_FOOTNOTE-14)) RubyInstaller 是一个常规的 Windows 安装程序，它为你提供一个常规的 Windows 可执行 Ruby 解释器，你可以用它来运行 Ruby 代码。

#### 使用 RubyInstaller 安装 Ruby

你可以从 [`rubyinstaller.org`](https://rubyinstaller.org) 下载 RubyInstaller，在那里你可以找到对应于每个 Ruby 补丁版本的 x64 和 x86 机器的版本。有带 Devkit 和不带 Devkit 的版本，Devkit 是一个附加组件，允许编译具有原生 C 语言扩展的 Ruby gems。一些著名的 Ruby gems 有扩展，所以我们推荐使用 Devkit 版本。

安装程序下载完成后，运行它，你将得到一个标准的 Windows 安装程序。你将有“将 Ruby 可执行文件添加到 PATH”和“将 .rb 和 .rbw 文件与此 Ruby 安装关联”的选项，我们建议你选择这两个选项。然后你将有安装“Ruby RI 和 HTML 文档”以及“MSYS2 开发工具链”的选项，我们同样建议你安装。最后，你将被要求运行 `ridk install` 来设置开发工具链。这样做会弹出一个窗口，询问你要安装哪些 MSYS2 组件，并确认默认选项是否是你想要的（它们确实是，所以保留它们）。按 ENTER 开始 MSYS2 安装。安装完该阶段后，它会再次提示你。如果提示中的括号为空，按 ENTER 将完成安装。

#### 使用 RubyInstaller 使用 Ruby

此时，从常规的 Windows 终端，你可以运行 `ruby` 和 `irb`，其选项与我们将在第 14 章 命令行中的 Ruby 和第 16 章 交互式 Ruby 中讨论的相同。

你会在 RubyInstaller 发行版中找到两个版本的 Ruby 解释器。`ruby` 版本旨在命令提示符（DOS shell 或 PowerShell）下使用，就像 Unix 版本一样。对于读写标准输入和输出的应用程序，这没问题。这意味着每次你运行 `ruby` 时，即使你不需要，你也会得到一个 DOS shell——Windows 会在 Ruby 运行时创建一个新的命令提示符窗口并显示它。

如果，例如，你双击一个使用图形界面的 Ruby 脚本，或者你正在作为后台任务或从另一个程序内部运行 Ruby 脚本，这可能不是合适的行为。在这些情况下，你会想使用 `rubyw`。这与 `ruby` 相同，只是它不提供标准输入、标准输出或标准错误，并且在运行时不启动 DOS shell。

在 Windows 11 上，你还可以通过在文件资源管理器中右键单击 Ruby 文件来运行 Ruby 代码。

## 运行 Ruby

既然 Ruby 已经安装好了，你可能想运行一些程序。与编译语言不同，你有两种方式运行 Ruby：你可以交互式地输入代码，或者你可以创建程序文件并运行它们。交互式输入代码是试验该语言的好方法，但对于更复杂的代码或你想要运行多次的代码，你需要创建程序文件并运行它们。但是，在我们进一步讨论之前，让我们测试一下 Ruby 是否已安装。打开一个新的命令提示符，输入以下内容：

```
$ ruby --version
ruby 3.3.0dev (2023-11-01T17:47:26Z master 909afcb4fc) [arm64-darwin23]
```

从技术上讲，你可以通过在 shell 提示符下输入 `ruby` 来交互式地运行 Ruby。你会得到一个空行作为响应，你可以在那里输入你的 Ruby 代码。

```
$ ruby
puts "Hello, world!"
^D
Hello, world!
```

在这个例子中，我们输入了一行 Ruby 代码。这一行由两部分组成。第一部分 `puts` 是一个方法的名称。方法是一段预定义的代码块。在这种情况下，`puts` 方法是 Ruby 为我们定义的几个方法之一。第二部分 `"Hello, world!"` 是被双引号包围的文本，称为字符串。将两者结合起来，Ruby 代码 `puts "Hello, world!"` 调用了 `puts` 方法，并传递了参数 `"Hello, world!"`。然后 `puts` 方法将该参数输出回终端——`puts` 是“outPUT String”的缩写。

在下一行，我们输入了一个文件结束字符（在我们的系统上是 Ctrl+D），这退出了程序并导致我们输入的内容被求值。像这样使用 Ruby 是可行的，但它只在你明确打印出响应时才显示响应。此外，如果你打错了字，这会很痛苦，而且你在输入时看不到发生了什么。

幸运的是，有一种更好的方式与 Ruby 交互。

交互式 Ruby，或 `irb`，是交互式执行 Ruby 的首选工具。`Irb` 是一个完整的 Ruby shell，具有命令行历史记录、行编辑功能和作业控制。（事实上，它在本书中有自己的章节：第 16 章 交互式 Ruby。）你从命令行运行 `irb`。启动后，输入 Ruby 代码。它会在求值每个表达式时向你显示其值。通过输入 `exit` 或 Ctrl+D 退出 `irb` 会话。

这是一个示例会话：

```
$ irb
irb(main):001:1* def sum(n1, n2)
irb(main):002:1* n1 + n2
irb(main):003:0> end
=> :sum
irb(main):004:0> sum(3, 4)
=> 7
irb(main):005:0> sum("cat", "dog")
=> "catdog"
irb(main):006:0> exit
```




在本节的前三行中，我们定义了一个名为 `sum` 的方法。定义该方法的行为会返回一个名为 `:sum` 的值，这是一个与方法名匹配的 Ruby 符号。我们稍后会更详细地讨论符号和方法名。在输入的第 4 行，我们调用了该方法，首先传入参数 3 和 4，返回 7，然后在第 5 行传入参数 "cat" 和 "dog"。在 Ruby 中，字符串相加会将它们连接起来，因此该行返回字符串 "catdog"。然后我们在第 6 行退出。

如果你在 Ruby 3.1 或更高版本中尝试此操作，你会注意到 `irb` 会尝试提供变量名或命令的自动补全功能，以及颜色编码，这两者在书中都不容易展示。

我们建议你熟悉 `irb`——它是探索 Ruby 概念和调试代码的好方法，它会让你的 Ruby 体验更有趣。

## 那 Docker 呢？

如果你在较大的项目或团队中使用 Ruby，Docker 很可能是你开发环境的一部分。Docker 是一个允许你定义和运行容器的工具。容器是一种打包运行代码所需所有依赖项的方式——它是你计算机内部的一个虚拟操作系统。使用 Docker，无论你运行什么操作系统，你都可以模拟 Linux 环境。

Docker 的完整描述超出了本书的范围。但是，如果你已经大致熟悉 Docker，值得一提的是 Docker 维护着预装了不同 Ruby 版本的镜像。你总是可以通过 `ruby:latest` 获取最新发布的版本，并且可以通过 `docker run -it ruby irb` 直接进入 Docker 化的 `irb` 提示符。在 Docker 容器中运行外部 Ruby 文件也是可行的，但需要更多的 Docker 知识。

## 创建 Ruby 程序

编写 Ruby 程序最常见的方法是将 Ruby 代码放在一个或多个文本文件中。你将使用文本编辑器或集成开发环境（IDE）来创建和维护这些文件——许多流行的编辑器，包括 Visual Studio Code、vim、Sublime Text 和 RubyMine，都支持 Ruby。然后你将从编辑器内部或从命令行运行这些文件。这两种技术都很有用。你可能会从编辑器内部运行单文件程序，而从命令行运行更复杂的程序。

让我们创建一个简短的 Ruby 程序并运行它。打开一个终端窗口，在某个地方创建一个空目录，也许可以称之为 `pickaxe`。

然后，使用你选择的编辑器，创建文件 `myprog.rb`，包含以下文本：

[pickaxe/myprog.rb](http://media.pragprog.com/titles/ruby5/code/pickaxe/myprog.rb)

```ruby
puts "Hello, Ruby Programmer"
puts "It is now #{Time.now}"
```

请注意，第二个字符串在花括号之间包含文本 `Time.now`，而不是圆括号。

你可以像运行任何其他 shell 脚本或另一种脚本语言（如 Python）中的程序一样，从文件运行 Ruby 程序。运行 Ruby 解释器，并将脚本名称作为参数传递：

```
$ ruby myprog.rb
Hello, Ruby Programmer
It is now 2023-11-02 17:15:44 -0500
```

在 Unix 系统上，你可以使用 "shebang" 表示法作为程序文件的第一行。如果你的系统支持它，你可以通过使用 `#!/usr/bin/env ruby` 来避免在 "shebang" 行中硬编码 Ruby 的路径，这将搜索你的路径以找到 `ruby`，然后执行它。

```ruby
#!/usr/bin/env ruby
puts "Hello, Ruby Programmer"
puts "It is now #{Time.now}"
```

如果你使此源文件可执行（例如，使用 `chmod +x myprog.rb`），Unix 允许你将该文件作为程序运行：

```
$ ./myprog.rb
Hello, Ruby Programmer
It is now 2023-11-02 17:15:44 -0500
```

在 Microsoft Windows 下，你可以使用文件关联做类似的事情，并且你可以通过在 Windows 资源管理器中双击其名称来运行 Ruby GUI 应用程序。

## 获取更多关于 Ruby 的信息

随着 Ruby 库数量的增长，不可能在一本书中记录所有内容；Ruby 附带的标准库现在包含超过 9,000 个方法。官方 Ruby 文档位于 [`docs.ruby-lang.org`](https://docs.ruby-lang.org)，核心和标准库不同版本的官方页面也位于那里。`irb` 也会在你输入时提供标准方法名的文档。

这些文档大部分是使用名为 RubyDoc 的工具从源代码中的注释生成的，我们将在第 19 章 Documenting Ruby 中介绍。位于 [`www.rubydoc.info`](https://www.rubydoc.info) 的 RubyDoc 网站包含使用 RubyDoc 的 Ruby 项目的文档。Ruby 世界中的第三方库被称为 gems，Ruby gems 的官方列表位于 [`rubygems.org`](https://rubygems.org)。我们将在第 15 章 Ruby Gems 中更详细地讨论 gems。

还有一个用于 Ruby 核心文档的命令行工具，名为 `ri`。要查找某个类的文档，请输入 `ri <classname>`。例如，以下是 `String` 类摘要信息的开头。如果你输入不带参数的 `ri`，你会得到一个提示，要求你输入一个类。

```
= String < Object

------------------------------------------------------------------------
= Includes:
Comparable (from ruby core)

(from ruby core)
------------------------------------------------------------------------

A String object has an arbitrary sequence of bytes, typically
representing text or binary data. A String object may be created using
String::new or as literals.

String objects differ from Symbol objects in that Symbol objects are
designed to be used as identifiers, instead of text or data.
```

它继续列出了 `String` 的所有方法。

你也可以尝试一个方法名：

```
$ ri strip

= .strip

(from ruby core)
=== Implementation from String
------------------------------------------------------------------------
str.strip -> new_str

------------------------------------------------------------------------

Returns a copy of the receiver with leading and trailing whitespace
removed.
Whitespace is defined as any of the following characters: null,
horizontal tab, line feed, vertical tab, form feed, carriage return,
space.

" hello ".strip #=> "hello"
"\tgoodbye\r\n".strip #=> "goodbye"
"\x00\t\n\v\f\r ".strip #=> ""
"hello".strip #=> "hello"
```

然后你可以通过输入 `q` 退出列表。

## 下一步

既然你已经启动并运行了，是时候学习 Ruby 的工作原理了。首先，我们将快速概述该语言的主要特性。

#### 脚注

[[2]](#f_0013.xhtml_FNPTR-2)

[`docs.microsoft.com/en-us/windows/wsl/install`](https://docs.microsoft.com/en-us/windows/wsl/install)

[[3]](#f_0013.xhtml_FNPTR-3)

[`www.docker.com`](https://www.docker.com)

[[4]](#f_0013.xhtml_FNPTR-4)

[`replit.com`](https://replit.com)

[[5]](#f_0013.xhtml_FNPTR-5)

[`github.com/rbenv/rbenv`](https://github.com/rbenv/rbenv)

[[6]](#f_0013.xhtml_FNPTR-6)

[`rvm.io`](https://rvm.io)

[[7]](#f_0013.xhtml_FNPTR-7)

[`github.com/postmodern/chruby`](https://github.com/postmodern/chruby)

[[8]](#f_0013.xhtml_FNPTR-8)

[`asdf-vm.com`](https://asdf-vm.com)

[[9]](#f_0013.xhtml_FNPTR-9)

[`www.jruby.org`](https://www.jruby.org)

[[10]](#f_0013.xhtml_FNPTR-10)

[`github.com/oracle/truffleruby`](https://github.com/oracle/truffleruby)

[[11]](#f_0014.xhtml_FNPTR-11)




[`docs.microsoft.com/en-us/windows/wsl`](https://docs.microsoft.com/en-us/windows/wsl)

[[12]](#f_0014.xhtml_FNPTR-12)

[`rubyinstaller.org`](https://rubyinstaller.org)

[[13]](#f_0014.xhtml_FNPTR-13)

[`docs.microsoft.com/en-us/windows/wsl`](https://docs.microsoft.com/en-us/windows/wsl)

[[14]](#f_0014.xhtml_FNPTR-14)

[`rubyinstaller.org`](https://rubyinstaller.org)

版权所有 © 2024, The Pragmatic Bookshelf.

# 第 2 章

## Ruby.new

许多关于编程语言的书籍看起来都大同小异。它们通常从基本类型开始：整数、字符串等等。然后介绍像 `2 + 3` 这样的表达式，接着是 `if` 和 `while` 语句以及循环。然后，大概在第 7 或 8 章，才会开始提及类。我们觉得这有点乏味。

相反，在设计本书时，我们有一个宏大的计划。我们希望从上到下地介绍这门语言，从类和对象开始，最后讲解具体的语法细节。这在当时似乎是个好主意。毕竟，Ruby 中几乎一切都是对象，所以先谈论对象是合理的。

或者我们是这么想的。

不幸的是，事实证明自上而下地描述一门语言是困难的。如果你还没有涵盖字符串、`if` 语句、赋值和其他细节，就很难编写类的示例。在我们自上而下的描述过程中，我们不断遇到需要讲解的底层细节，以便示例代码能够被理解。

于是我们又想出了另一个宏大的计划（他们称我们为务实派不是没有道理的）。我们仍然会从顶层开始描述 Ruby。但在那之前，我们会增加一个简短的章节，描述示例中使用的所有常见语言特性以及 Ruby 中使用的特殊词汇——一个迷你教程，作为本书其余部分的引导。而这个迷你教程就是本章。

## Ruby 是一门面向对象的语言

让我们再说一遍。Ruby 是一门面向对象的语言。在编程术语中，对象是将数据与操作该数据的逻辑结合在一起的东西，如果一门语言提供了使创建对象变得容易的语言结构，那么它就是“面向对象的”。通常，面向对象的语言允许它们的对象定义其数据是什么，定义其功能，并提供一种通用语法来允许其他对象访问该功能。

许多语言声称是面向对象的，而这些语言对面向对象的含义往往有不同的解释，并且对它们所使用的概念有不同的术语。与 Java、JavaScript 和 Python 等其他面向对象语言不同，Ruby 的所有类型都是对象，没有行为不同的非对象基本类型。

在我们深入细节之前，让我们简要看看我们将用来讨论 Ruby 的术语和符号。

当你编写面向对象的程序时，你是在尝试为外部世界或你的逻辑领域中的概念建模。在这个建模过程中，你会发现在代码中需要表示的相关数据和行为的类别。在一个代表点唱机的系统中，“歌曲”这个概念可能就是这样一个类别。一首歌可能结合了状态（例如，歌曲的名称）和使用该状态的方法（也许是播放歌曲的方法）。在 Ruby 中，你会定义一个名为 `Song` 的类来表示歌曲的一般情况。

一旦你有了这些类，你通常会想要为每个类创建多个独立的实例。对于包含名为 `Song` 类的点唱机系统，你会为不同的热门歌曲创建独立的实例，例如 “Ruby Tuesday”、“Enveloped in Python”、“String of Pearls”、“Small Talk” 等等。这些实例中的每一个都有自己的状态，但共享类的共同行为。单词 object 经常与 instance 互换使用。

在 Ruby 中，实例是通过调用构造函数创建的，构造函数是与类关联的特殊方法。标准构造函数名为 `new`。正如我们将在第 3 章 ​*类、对象和变量*​ 中看到的，`new` 方法由 Ruby 为你定义，你不需要自己定义它。你可以这样创建实例：

```ruby
song1 = Song.new("Ruby Tuesday")
song2 = Song.new("Enveloped in Python")
# 以此类推
```

这些实例都源自同一个类，但它们各自具有独特的特征。每个对象都有一个唯一的对象标识符（缩写为 object id），可以通过属性 `object_id` 访问。在这个例子中，如果你检查 `song1.object_id` 和 `song2.object_id`，你会发现它们的值不同。

对于每个实例，你可以定义实例变量，这些变量的值对该实例是唯一的。这些实例变量保存对象的状态。例如，我们的每首歌都会有一个实例变量来保存该歌曲的标题。

在每个类中，你可以定义实例方法。每个方法都是一块功能，可以在类的上下文中被调用，通常是从类外部调用，尽管你可以设置约束来限制哪些方法可以被外部使用。这些实例方法可以访问对象的实例变量，从而访问对象的状态。例如，`Song` 类可能会定义一个名为 `play` 的实例方法。如果一个变量引用了一个特定的 `Song` 实例，你就可以调用该实例的 `play` 方法来播放那首歌。

在语法上，方法是使用点语法调用的，这里有一些例子：

[intro/puts_examples.rb](http://media.pragprog.com/titles/ruby5/code/intro/puts_examples.rb)

```ruby
"gin joint".length # => 9
"Rick".index("c") # => 2
42.even? # => true
sam.play(song) # => "duh dum, da dum de dum ..."
```

每一行都显示了一个被调用的方法。点前面的项被称为方法的接收者，点后面是要调用的方法的名称。第一个例子询问字符串 `"gin joint"` 的长度。第二个例子询问另一个字符串在其内部找到字母 `c` 的索引。第三行询问数字 `42` 是否是偶数（问号是方法名 `even?` 的一部分）。最后，我们要求一个名为 `sam` 的对象为我们播放一首歌（假设存在一个名为 `sam` 的现有变量，它引用了我们在其他地方定义的一个合适的对象）。

当我们谈论发送方法时，我们常说我们向对象发送一条消息。消息包含方法的名称以及方法可能期望的任何参数。对象通过调用该名称的方法来响应消息。这种以向对象发送消息的形式来表达方法调用的思想来自编程语言 Smalltalk。当一个对象接收到一条消息时，它会在自己的类中查找相应的方法。如果找到，该方法就会被执行。如果找不到该方法，Ruby 会去其他地方查找——我们将在 ​*方法查找*​ 中讨论这一点。

这里值得注意的是 Ruby 与其他面向对象语言的一个主要区别。例如，在 Java 中，你需要通过调用一个单独的函数并传入该数字来求某个数的绝对值。你可以这样写：

```java
num = Math.abs(num); // Java 代码
```

在 Ruby 中，确定绝对值的能力内置于数字类中，该类在内部处理细节。你向一个数字对象发送 `abs` 消息，让它来完成工作：

```ruby
num = -1234 # => -1234
positive = num.abs # => 1234
```

同样的原则适用于所有 Ruby 对象。在 Python 中，你会写 `len(name)`，但在 Ruby 中，它是 `name.length`，以此类推。这种行为的一致性就是我们所说的 Ruby 是一门纯粹的面向对象语言，没有基本类型。

## 一些基础的 Ruby




并非每个人都喜欢在学习一门新语言时阅读大量枯燥的语法规则，所以我们要“走捷径”。在本节中，我们将介绍一些重点内容——这些是你编写 Ruby 程序所必须了解的知识。稍后，在第 4 部分 Ruby 语言参考 中，我们将深入探讨所有细节。

让我们从一个简短的 Ruby 程序开始。我们将编写一个返回个性化问候语的方法，然后多次调用该方法：

[intro/hello1.rb](http://media.pragprog.com/titles/ruby5/code/intro/hello1.rb)

```ruby
def say_hello_goodbye(name)
  result = "I don't know why you say goodbye, " + name + ", I say hello"
  return result
end

# call the method
puts say_hello_goodbye("John")
puts say_hello_goodbye("Paul")
```

*输出：*

```
I don't know why you say goodbye, John, I say hello
I don't know why you say goodbye, Paul, I say hello
```

如示例所示，Ruby 语法简洁明了。只要每条语句单独占一行，就不需要在语句末尾加分号。Ruby 注释以 `#` 字符开头，一直延续到行尾。代码布局由你决定；缩进并不重要。不过，使用两个空格（而非制表符）进行缩进是 Ruby 社区的普遍选择。

方法使用关键字 `def` 定义，后跟方法名——本例中是 `say_hello_goodbye`——然后是括号中的方法参数。（实际上，括号是可选的，但我们建议你使用它们。）Ruby 不使用花括号来界定复合语句和定义的主体，而是使用关键字 `end` 来结束主体。我们的方法主体很短。第一行将字符串字面量 `"I don't know why you say goodbye, "`、参数 `name` 和字符串字面量 `", I say hello"` 连接起来，并将结果赋值给局部变量 `result`。下一行将该结果返回给调用者。注意，我们无需声明变量 `result`；它在赋值时自动创建。

定义方法后，我们调用了它两次。在这两种情况下，我们都将结果传递给 `puts` 方法，该方法只是输出其参数并换行（移动到下一行输出）：

```
I don't know why you say goodbye, John, I say hello
I don't know why you say goodbye, Paul, I say hello
```

`puts say_hello_goodbye("John")` 这一行实际上包含两个方法调用：一个是调用 `say_hello_goodbye` 方法，参数为 `"John"`；另一个是调用 `puts` 方法，其参数是 `say_hello_goodbye` 的调用结果。为什么一个调用使用了括号，而另一个没有？在这种情况下，这纯粹是个人喜好——`puts` 方法对所有对象都可用，通常在其参数周围不写括号。Ruby 并不要求使用括号，除非解释器需要它们来按你期望的方式解析语句。以下两行是等效的：

```ruby
puts say_hello_goodbye("John")
puts(say_hello_goodbye("John"))
```

生活并非总是那么简单，优先级规则可能使我们难以确定哪个参数对应哪个方法调用。因此，我们建议在除最简单情况外的所有情况下都使用括号。你会看到，当方法没有显式接收者且只有一个参数时，Ruby 程序通常会省略括号。

这个示例还展示了 Ruby 字符串对象。Ruby 有多种创建字符串对象的方式，但最常见的是使用字符串字面量，即用单引号或双引号括起来的字符序列。这两种形式在 Ruby 构造字面量时对字符串的处理程度不同。在单引号情况下，Ruby 处理很少。除少数例外，你在字符串字面量中输入的内容就是字符串的值。

在双引号情况下，Ruby 会做更多工作。首先，它会查找以反斜杠字符开头的替换序列，并将其替换为某些二进制值。最常见的替换是 `\n`，它被替换为换行符。当输出包含换行符的字符串时，该换行符会变成换行：

```ruby
puts "Hello and goodbye to you,\nGeorge"
```

*输出：*

```
Hello and goodbye to you,
George
```

Ruby 对双引号字符串做的第二件事是表达式插值。在字符串中，序列 `#{EXPRESSION}` 会被替换为 `EXPRESSION` 的值。我们可以用它来重写之前的方法：

```ruby
def say_hello_goodbye(name)
  result = "I don't know why you say goodbye, #{name}, I say hello"
  return result
end
puts say_hello_goodbye("Ringo")
```

*输出：*

```
I don't know why you say goodbye, Ringo, I say hello
```

当 Ruby 构造这个字符串对象时，它会查看 `name` 的当前值并将其替换到字符串中。`#{...}` 结构中允许使用任意复杂的表达式。在下面的示例中，我们调用所有字符串都定义的 `capitalize` 方法，以首字母大写的形式输出我们的参数：

```ruby
def say_hello_goodbye(name)
  result = "I don't know why you say goodbye, #{name.capitalize}, I say hello"
  return result
end
puts say_hello_goodbye("john")
```

*输出：*

```
I don't know why you say goodbye, John, I say hello
```

有关字符串和其他 Ruby 标准类型的更多信息，请参见第 7 章 基本类型：数字、字符串和范围。

我们可以进一步简化 `say_hello_goodbye` 方法。在没有显式 `return` 语句的情况下，Ruby 方法返回的值是最后一个被求值的表达式的值，因此我们可以完全去掉临时变量和 `return` 语句。

```ruby
def say_hello_goodbye(name)
  "I don't know why you say goodbye, #{name}, I say hello"
end
puts say_hello_goodbye("Paul")
```

*输出：*

```
I don't know why you say goodbye, Paul, I say hello
```

这个版本被认为更符合 Ruby 的惯用写法，也就是说，它更符合 Ruby 专家程序员编写程序的方式。惯用的 Ruby 倾向于利用 Ruby 的快捷方式和特定语法。关于惯用 Ruby 风格的指南，可以在 Standard gem 的文档中找到，地址是 [`github.com/testdouble/standard`](https://github.com/testdouble/standard)，本书中的代码（除了我们故意打破其规则以说明要点的情况外）都使用了该 gem。

我们承诺本节会很简短。我们还有一个主题要介绍：Ruby 名称。为了简洁起见，我们将使用一些术语（例如类变量），但不会在这里定义它们。但是，现在讨论这些规则，将使我们在后面实际讨论类变量等内容时领先一步。

Ruby 使用一种起初可能看起来奇怪的约定：名称的首字符表示变量的可见范围。局部变量、方法参数和方法名都应以小写字母或下划线开头（Ruby 本身有几个以大写字母开头的方法，但通常在你自己的代码中不应这样做）。



全局变量以美元符号 `$` 为前缀，实例变量以“at”符号 `@` 开头。类变量则以两个“at”符号 `@@` 开头。虽然我们在此为了完整性讨论了全局变量和类变量，但你会发现它们在 Ruby 程序中很少使用。大量证据表明，全局变量会使程序更难维护。类变量虽然不像全局变量那样危险，但安全使用起来仍然很棘手——人们倾向于不常使用它们，因为他们通常使用更简单的方法来获得类似的功能。最后，类名、模块名和其他常量必须以大写字母开头。不同的名称示例见表 1，​*变量、类和常量名称示例*​。

* * *

表 1\. 变量、类和常量名称示例

| 局部变量： | name   fish_and_chips   x_axis   thx1138   _x   _26 |

| 实例变量： | @name   @point_1   @X   @_   @plan9 |

| 类变量： | @@total   @@symtab   @@N   @@x_pos   @@SINGLE |

| 全局变量： | $debug   $CUSTOMER   $_   $plan9   $Global |

| 类名： | String   ActiveRecord   MyClass |

| 常量名： | FEET_PER_MILE   DEBUG |

* * *

在初始字符之后，名称可以包含字母、数字和下划线的任意组合，但 `@` 符号后的字符不能是数字。不过，按照惯例，多单词的实例变量用下划线分隔单词书写，如 `first_name` 或 `zip_code`，而多单词的类名则用混合大小写（有时称为驼峰式命名法）书写，每个单词首字母大写，如 `FirstName` 或 `ZipCode`。常量名全部大写，单词之间用下划线分隔，如 `FIRST_NAME` 或 `ZIP_CODE`。方法名可以以字符 `?`、`!` 和 `=` 结尾。

## 数组和哈希

Ruby 提供了几种不同的方式将对象组合成集合。大多数时候，你会使用其中两种：数组和哈希。数组是对象的线性列表，你通过索引（即对象在数组中的位置编号，第一个位置从零开始）来检索它们。哈希是一种关联结构，意味着它是一个键/值存储，每个值都有一个任意的键，你通过该键来检索值。数组和哈希都会根据需要增长以容纳新元素。任何特定的数组或哈希都可以容纳不同类型的对象；你可以有一个数组，其中包含一个整数，然后是一个字符串，然后是一个浮点数，我们稍后会看到。

你可以使用数组字面量——方括号之间的一组元素——来创建和初始化一个新的数组对象。给定一个数组对象，你可以通过在方括号中提供索引来访问单个元素，如下一个示例所示。请注意，Ruby 数组索引从零开始。

```ruby
a = [1, 'cat', 3.14] # 包含三个元素的数组
puts "第一个元素是 #{a[0]}"
# 设置第三个元素
a[2] = nil
puts "数组现在是 #{a.inspect}"
```

*输出：*

```
第一个元素是 1
数组现在是 [1, "cat", nil]
```

你可能已经注意到，我们在这个例子中使用了特殊值 `nil`。在许多语言中，`nil`（或 null）的概念意味着“没有对象”。在 Ruby 中，情况并非如此；`nil` 是一个对象，就像任何其他对象一样。它是一个代表“无”概念的对象。无论如何，让我们回到数组和哈希。

Ruby 哈希语法类似于数组语法。哈希字面量使用花括号而不是方括号。字面量必须为每个条目提供两个对象：一个用于键，另一个用于值。最通用的形式是，键和值由 `=>` 分隔，但我们会看到一种简写语法被普遍使用。

例如，你可以使用哈希将乐器映射到它们的管弦乐部分。

```ruby
instrument_section = {
  "cello" => "string",
  "clarinet" => "woodwind",
  "drum" => "percussion",
  "oboe" => "woodwind",
  "trumpet" => "brass",
  "violin" => "string"
}
```

`=>` 左边的是键，右边的是对应的值。特定哈希中的键必须是唯一的；你不能有两个“drum”的条目。哈希中的键和值可以是任意对象。你可以有值是数组、其他哈希等的哈希。哈希中键的顺序是稳定的，并且总是与键被添加到哈希中的顺序一致。如果你为一个键分配一个新值，旧值就会被擦除。

哈希使用与数组相同的方括号表示法进行索引。

```ruby
instrument_section["oboe"] # => "woodwind"
instrument_section["cello"] # => "string"
instrument_section["bassoon"] # => nil
```

当哈希被一个它不包含的键索引时，默认行为是返回 `nil`，表示值不存在。

有时你会想改变这种默认行为。例如，如果你使用哈希来计算文件中每个不同单词出现的次数，让默认值为零会很方便。然后你可以使用单词作为键，并增加相应的哈希值，而不用担心你以前是否见过这个单词。这可以通过在创建新的空哈希时指定默认值来实现：

```ruby
histogram = Hash.new(0) # 默认值为零
histogram["ruby"] # => 0
histogram["ruby"] = histogram["ruby"] + 1
histogram["ruby"] # => 1
```

## 符号

在编程中，你经常需要反复使用相同的字符串。也许这个字符串是哈希中的一个键，或者这个字符串是方法的名称。在这种情况下，你可能希望对该字符串的访问是不可变的，这样它的值就不会改变，并且你还希望访问字符串尽可能快且使用尽可能少的内存。

这就引出了 Ruby 的符号。符号并非完全优化的字符串，但在大多数情况下，你可以将它们视为特殊的字符串，它们是不可变的、只创建一次，并且查找速度快。符号旨在用作键和标识符，而字符串则用于数据。

符号字面量以冒号开头，后跟某种名称：

```ruby
walk(:north)
look(:east)
```

在这个例子中，我们使用符号 `:north` 和 `:east` 来表示代码中的常量值。我们不需要声明符号或为它们赋值——Ruby 会为你处理这些。符号的值等同于它的名称。

Ruby 还保证，无论它们出现在程序中的哪个位置，同名的符号都将具有相同的值——实际上，它们将是同一个内部对象。因此，你可以安全地编写以下代码：

```ruby
def walk(direction)
  if direction == :north
    # ...
  end
end
```

因为它们的值不会改变，符号经常用作哈希中的键。我们可以使用符号作为键来编写之前的哈希示例：

[intro/hash_with_symbol_keys.rb](http://media.pragprog.com/titles/ruby5/code/intro/hash_with_symbol_keys.rb)

```ruby
instrument_section = {
  :cello => "string",
  :clarinet => "woodwind",
  :drum => "percussion",
  :oboe => "woodwind",
  :trumpet => "brass",
  :violin => "string"
}
instrument_section[:oboe] # => "woodwind"
instrument_section[:cello] # => "string"
# 注意字符串和符号不是一回事...
instrument_section["cello"] # => nil
```




请注意上一行，符号键与字符串键是不同的，通过一种键访问不会得到与另一种键关联的值。

符号如此频繁地用作哈希键，以至于 Ruby 提供了一种快捷语法。如果键是符号，你可以使用 `name: value` 对来创建哈希，而不是 `name => value`：

[intro/hash_with_symbol_keys_19.rb](http://media.pragprog.com/titles/ruby5/code/intro/hash_with_symbol_keys_19.rb)

```ruby
instrument_section = {
  cello: "string",
  clarinet: "woodwind",
  drum: "percussion",
  oboe: "woodwind",
  trumpet: "brass",
  violin: "string"
}
puts "An oboe is a #{instrument_section[:oboe]} instrument"
```

*输出：*

```
An oboe is a woodwind instrument
```

引入这种语法，部分原因是为了让熟悉 JavaScript 和 Python 的程序员感到方便，这两种语言都在键/值对中使用冒号作为分隔符。

## 控制结构

Ruby 拥有所有常见的控制结构，例如 `if` 语句和 `while` 循环。Java 或 JavaScript 程序员可能会对这些语句体周围缺少花括号感到惊讶。相反，Ruby 使用关键字 `end` 来表示控制结构体的结束：

[intro/weekdays.rb](http://media.pragprog.com/titles/ruby5/code/intro/weekdays.rb)

```ruby
today = Time.now

if today.saturday?
  puts "Do chores around the house"
elsif today.sunday?
  puts "Relax"
else
  puts "Go to work"
end
```

*输出：*

```
Go to work
```

你可能觉得不寻常的一点是，在第二个子句中，Ruby 使用了关键字 `elsif`——一个单词，少了一个“e”——来表示“else if”。将这个关键字拆分成 `else if` 会导致语法错误。

类似地，`while` 语句以 `end` 结束，并且只要 `while` 所在行的条件为真，就会持续循环：

```ruby
num_pallets = 0
weight = 0
while weight < 100 && num_pallets <= 5
  pallet = next_pallet()
  weight += pallet.weight
  num_pallets += 1
end
```

Ruby 中大多数看起来像语句的行实际上是返回值的表达式，这意味着你可以将这些表达式用作条件。例如，`Kernel` 方法 `gets` 从标准输入流返回下一行，或者在到达文件末尾时返回 `nil`。因为 Ruby 在条件中将 `nil` 视为假值，所以你可以编写以下代码来处理文件中的行：

```ruby
while (line = gets)
  puts line.downcase
end
```

赋值语句将变量 `line` 设置为调用 `gets` 的结果，该结果要么是下一行文本，要么是 `nil`。然后 `while` 语句测试赋值语句返回的值，即被赋的值。当值为 `nil` 时，意味着输出没有更多行，`while` 循环终止。

如果 `if` 或 `while` 语句的主体是单个表达式，Ruby 语句修饰符是一个有用的快捷方式。先写表达式，然后跟上 `if` 或 `while` 以及条件。例如，这是一个单行 `if` 语句：

```ruby
if radiation > 3000
  puts "Danger, Will Robinson"
end
```

这是使用语句修饰符重写的版本：

```ruby
puts "Danger, Will Robinson" if radiation > 3000
```

类似地，这个 `while` 循环：

```ruby
square = 4
while square < 1000
  square = square * square
end
```

变成了这个更简洁的版本：

```ruby
square = 4
square = square * square while square < 1000
```

这些修饰符的 `if` 版本最常用于方法开头的保护子句，例如 `return nil if user.nil?`。`while` 版本则使用得少得多。

## 正则表达式

Ruby 的大多数内置类型对所有程序员来说都很熟悉。大多数语言都有字符串、整数、浮点数、数组等等。但并非所有语言都像 Ruby 或 JavaScript 那样内置支持正则表达式。这很遗憾，因为正则表达式虽然晦涩，却是处理文本的强大工具。将它们内置而非通过库接口附加，会产生很大的不同。

关于正则表达式的书籍已经出版了很多（例如 Jeffrey Friedl 的《精通正则表达式》），所以我们不会在这个简短的章节中试图涵盖所有内容。相反，我们将看一些正则表达式实际应用的例子。你将在第 8 章 正则表达式 中找到更多关于正则表达式的内容。

正则表达式是一种指定要在字符串中匹配的字符模式的方法。在 Ruby 中，你通常通过在斜杠字符之间编写模式（`/pattern/`）来创建正则表达式。而且，Ruby 就是 Ruby，正则表达式是对象，可以像对象一样操作。

例如，你可以编写一个模式来匹配包含文本 `Ruby` 或文本 `Rust` 的字符串，使用以下正则表达式：

```ruby
/Ruby|Rust/
```

斜杠分隔了模式，该模式由我们要匹配的两个部分组成，用管道字符（`|`）分隔。在正则表达式中，管道字符表示“右边的东西或左边的东西”，在这种情况下是 `Ruby` 或 `Rust`。你可以在模式中使用括号，就像在算术表达式中一样，所以这个模式匹配相同的字符串集合：

```ruby
/Ru(by|st)/
```

你还可以在模式中指定重复。`/ab+c/` 匹配包含一个 `a` 后跟一个或多个 `b`，再后跟一个 `c` 的字符串。将加号改为星号，`/ab*c/` 创建一个匹配一个 `a`、零个或多个 `b` 和一个 `c` 的正则表达式。

你还可以在模式中匹配一组字符中的一个。一些常见的例子是字符类，例如 `\s` 匹配空白字符（空格、制表符、换行符等）；`\d` 匹配任何数字；`\w` 匹配可能出现在典型单词中的任何字符。点（`.`）匹配（几乎）任何字符。这些字符类的表格出现在表 2 字符类缩写 中。

我们可以将所有这些组合起来，生成一些有用的正则表达式：

```ruby
/\d\d:\d\d:\d\d/ # 一个时间，如 12:34:56
/Ruby.*Rust/     # Ruby，零个或多个其他字符，然后是 Rust
/Ruby Rust/      # Ruby，恰好一个空格，然后是 Rust
/Ruby *Rust/     # Ruby，零个或多个空格，然后是 Rust
/Ruby +Rust/     # Ruby，一个或多个空格，然后是 Rust
/Ruby\s+Rust/    # Ruby，一个或多个空白字符，然后是 Rust
/Java (Ruby|Rust)/ # Java，一个空格，然后是 Ruby 或 Rust
```

一旦你创建了一个模式，不使用它似乎很可惜。匹配运算符 `=~` 可以用来将字符串与正则表达式进行匹配。如果在字符串中找到该模式，`=~` 返回其起始位置；否则，它返回 `nil`。这意味着你可以在 `if` 和 `while` 语句中使用正则表达式作为条件。例如，以下代码片段在字符串包含文本 `Ruby` 或 `Rust` 时写入一条消息：

```ruby
line = gets
if line =~ /Ruby|Rust/
  puts "Programming language mentioned: #{line}"
end
```

字符串和正则表达式都有一个 `match?` 方法，它与 `=~` 运算符同义：

```ruby
line = gets
if line.match?(/Ruby|Rust/)
  puts "Scripting language mentioned: #{line}"
end
```

`match?` 形式在现代 Ruby 中可能更常见。




正则表达式匹配到的字符串部分，可以使用 Ruby 的替换方法替换为不同的文本：

| ​ | line = gets |

| ​ | newline = line.`sub`(`/Python/`, `'Ruby'`) `# 将第一个 'Python' 替换为 'Ruby'` |

| ​ | newerline = line.`gsub`(`/Python/`, `'Ruby'`) `# 将所有 'Python' 替换为 'Ruby'` |

你可以使用以下方法将所有的 JavaScript 和 Python 替换为 Ruby：

| ​ | line = gets |

| ​ | newline = line.`gsub`(`/JavaScript&#124;Python/`, `'Ruby'`) |

在本书后续内容中，我们将对正则表达式进行更详细的探讨。

### 代码块

本节简要介绍 Ruby 的一个独特优势——代码块。代码块是一段可以传递给方法的代码，就像它是另一个参数一样。这是一个极其强大的特性，使得 Ruby 方法具有极高的灵活性。本书的一位早期审阅者在此处评论道：“这非常有趣且重要，所以如果你之前没有注意，现在应该开始关注了。”我们仍然同意这一点。

从语法上讲，代码块是可以通过两种方式界定的代码段：在花括号之间，或在`do`和`end`之间。这是一个位于消息调用末尾的代码块：

| ​ | foo.`each` { puts `"Hello"` } |

这也是一个位于消息调用末尾的代码块：

| ​ | foo.`each` `do` |

| ​ | club.`enroll`(person) |

| ​ | person.`socialize` |

| ​ | `end` |

两种代码块界定符具有不同的优先级：花括号的绑定比`do`/`end`对更紧密，这一事实在你的代码中几乎不会产生影响。实际上，你最常看到的标准是：单行代码块使用花括号，多行代码块使用`do`/`end`。

你可以将代码块作为参数传递给任何方法调用，即使该方法不使用该代码块。你只需在方法调用末尾、任何其他参数之后开始代码块即可。例如，在以下代码中，包含`puts "Hi"`的代码块与对方法`greet`（此处未显示）的调用相关联：

| ​ | greet { puts `"Hi"` } |

如果方法有参数，它们会出现在代码块之前，并且每次方法调用只能传递一个代码块。在代码块与枚举中，我们将看到管理代码块和任意代码段的其他方式。

| ​ | verbose_greet(`"Dave"`, `"loyal customer"`) { puts `"Hi"` } |

然后，方法可以使用 Ruby 的`yield`语句调用关联的代码块一次或多次。`yield`语句调用传递给该方法的代码块，将控制权移交给代码块内的代码。

以下示例展示了代码块调用的实际应用。我们定义一个调用`yield`两次的方法。然后我们调用此方法，在调用之后、任何方法参数之后的同一行放置一个代码块。你可以将代码块与方法的关联视为一种参数传递。这在某种程度上是有效的，但这并非全部。代码块实际上是一个完整的方法，可以被调用或作为参数传递给另一个方法。例如：

[intro/block_example.rb](http://media.pragprog.com/titles/ruby5/code/intro/block_example.rb)

| ​ | `def` `call_block` |

| ​ | puts `"Start of method"` |

| ​ | `yield` |

| ​ | `yield` |

| ​ | puts `"End of method"` |

| ​ | `end` |

| ​ | |

| ​ | call_block { puts `"In the block"` } |

*输出：*

| ​ | Start of method |

| ​ | In the block |

| ​ | In the block |

| ​ | End of method |

在此示例中，代码块中的代码（`puts "In the block"`）被执行两次，每次调用`yield`时都将控制权传递给代码块。

你可以向`yield`提供参数，它们将被传递给代码块。在代码块内部，你在竖线（`|params...|`）之间列出接收这些参数的参数名。以下示例展示了一个方法调用其关联的代码块两次，每次传递两个参数给代码块：

[intro/block_example2.rb](http://media.pragprog.com/titles/ruby5/code/intro/block_example2.rb)

| ​ | `def` `who_says_what` |

| ​ | `yield`(`"Dave"`, `"hello"`) |

| ​ | `yield`(`"Andy"`, `"goodbye"`) |

| ​ | `end` |

| ​ | |

| ​ | who_says_what { &#124;person, phrase&#124; puts `"#{person} says #{phrase}"` } |

*输出：*

| ​ | Dave says hello |

| ​ | Andy says goodbye |

你可以使用代码块来封装代码以实现后续的回调。代码块可用于传递代码段。它们在 Ruby 标准库中被广泛使用，允许方法对集合（如数组）中的连续元素执行操作。对集合中所有对象执行类似操作的行为在 Ruby 中称为枚举；其他语言称之为迭代。

| ​ | animals = `["ant", "bee", "cat", "dog"]` `# 创建一个数组` |

| ​ | animals.`each` { &#124;animal&#124; puts animal } `# 遍历内容` |

*输出：*

| ​ | ant |

| ​ | bee |

| ​ | cat |

| ​ | dog |

许多内置于 Java 和 JavaScript 等语言中的循环结构在 Ruby 中是方法调用，这些方法调用关联的代码块零次或多次：

| ​ | `["cat", "dog", "horse"].each` { &#124;name&#124; print name, `" "` } |

| ​ | 5.`times` { print `"*"` } |

| ​ | 3.`upto`(6) { &#124;i&#124; print i } |

| ​ | `("a".."e").each` { &#124;char&#124; print char } |

| ​ | `("a".."e").each` { print _1 } |

*输出：*

| ​ | cat dog horse *****3456abcdeabcde |

在第一行，我们要求一个数组为其每个元素调用一次代码块。接下来，对象`5`调用代码块五次，每次打印`*`。第三个示例没有使用`for`循环，而是展示了在 Ruby 中我们可以要求数字`3`调用一个代码块，传递连续的值直到达到`6`。最后，我们使用 Ruby 的字面量语法表示值范围，让从`a`到`e`的字符范围使用`each`方法调用一个代码块。我们展示了两次该示例：一次使用 Ruby 的常规代码块参数语法，一次使用 Ruby 的代码块参数快捷方式，我们将在代码块中看到。

## 读写

Ruby 附带了一个全面的库来管理输入和输出（I/O）。但是，在本书的大多数示例中，我们将坚持使用一些简单的方法。我们已经遇到过写入输出的方法：`puts`将其参数写入并在每个参数后添加换行符；`p`也写入其参数，但会产生更易于调试的输出。两者都可以用于写入任何 I/O 对象，但默认情况下，它们写入标准输出流。

你可以通过多种方式将输入读入程序。最传统的方法可能是使用`gets`方法——“get string”的缩写——它从程序的标准输入流返回下一行：

| ​ | line = gets |

| ​ | print line |

因为`gets`在到达输入末尾时返回`nil`，所以你可以在循环条件中使用其返回值。请注意，在以下代码中，`while`的条件是一个赋值。我们将`gets`返回的任何内容存储到变量`line`中，然后在继续之前测试该返回值是否为`nil`或`false`：

| ​ | `while` (line = gets) |

| ​ | print line |

| ​ | `end` |

在第 11 章基本输入和输出中，我们将更详细地讨论如何从文件或其他数据源读写。

## 命令行参数

当你从命令行运行 Ruby 程序时，可以传递参数。这些参数可以通过两种不同的方式从 Ruby 代码中访问。

首先，全局数组`ARGV`包含传递给运行程序的每个参数。创建一个名为`cmd_line.rb`的文件，包含以下内容：




| ​ | puts ​*"你提供了* ​​*#{*​ARGV.​**size**​​*}*​​ *个参数"*​ |

| ​ | p ARGV |

当我们带参数运行它时，可以看到参数被传入了：

| ​ | ​$ ​​**ruby**​​ ​​**cmd_line.rb**​​ ​​**ant**​​ ​​**bee**​​ ​​**cat**​​ ​​**dog**​ |

| ​ | 你提供了 4 个参数 |

| ​ | ["ant", "bee", "cat", "dog"] |

通常，程序的参数是你想要处理的文件名。在这种情况下，你可以使用第二种技巧：变量 `ARGF` 是一种特殊的 I/O 对象，它的行为就像命令行上传递的所有文件名对应的所有文件内容（如果没有传递任何文件名，则是标准输入）。我们将在 ​*ARGF*​ 中进一步探讨这一点。

## 为 Ruby 添加注释

Ruby 有两种为源代码添加注释的方式，其中一种你会用到，而另一种你几乎肯定不会用到。常用的是 `#` 符号——该符号之后直到行尾的所有内容都是注释，会被解释器忽略。如果下一行继续是注释，它需要自己的 `#` 符号。

Ruby 还有一种很少使用的多行注释，第一行以 `=begin` 开始，直到代码遇到 `=end` 之前的所有内容都是注释。`=begin` 和 `=end` 都必须位于行的最开头，不能缩进。

虽然我们刚才说 Ruby 会忽略注释，但 Ruby 会使用少量的“魔法注释”来为每个文件设置配置选项。这些注释的形式是 `# 指令: 值`，并且必须出现在文件中实际 Ruby 代码的第一行之前。

最常用的魔法注释是 `# frozen_string_literal: true`。如果此指令为 true，那么每个内部没有插值的字符串字面量都会自动冻结，就像在它上面调用了 `freeze` 一样。

你可能还会看到 `# encoding: VALUE` 指令，它指定了该特定文件中字符串和正则表达式字面量的编码。Ruby 还有一个 `# warn_indent: 布尔值` 标志，如果文件的缩进不匹配，它会抛出代码警告。还有一个实验性指令 `# sharable_constant_value:`，它影响使用 `Ractor` 多线程工具时值的共享方式。

## 下一步

我们已经快速完成了 Ruby 一些基本功能的概览。我们了解了对象、方法、字符串、容器和正则表达式。我们看到了一些简单的控制结构，并研究了一些相当巧妙的迭代器。我们希望本章已经为你提供了足够的“弹药”，让你能够开始学习本书的其余部分。

是时候继续前进并提升到更高层次了。接下来，我们将探讨类和对象，这些在 Ruby 中既是最高级的构造，也是整个语言的基本支柱。

版权所有 © 2024, The Pragmatic Bookshelf.

# 第 3 章

类、对象和变量

从我们目前展示的示例中，你可能对我们之前关于 Ruby 是面向对象语言的断言感到疑惑。那么，现在就是我们证明这一主张的时候了。我们将探讨如何在 Ruby 中创建类和对象，以及 Ruby 比其他面向对象语言更灵活的一些方式。

在 ​*Ruby 是一种面向对象语言*​ 中，我们指出在 Ruby 中我们操作的一切都是对象。而 Ruby 中的每个对象都是直接或间接从类实例化而来的。在本章中，我们将更深入地探讨如何创建和操作这些类。

## 定义类

让我们给自己设定一个简单的问题来解决。假设我们经营一家二手书店。每周，我们都要进行库存盘点。一群店员使用便携式条形码扫描仪记录我们书架上的每一本书。每台扫描仪生成一个逗号分隔值（CSV）文件，其中包含每本扫描书籍的一行数据。该行包含（除其他信息外）书籍的 ISBN 和价格。其中一个文件的摘录如下所示：

[tut_classes/stock_stats/data.csv](http://media.pragprog.com/titles/ruby5/code/tut_classes/stock_stats/data.csv)

| ​ | "Date","ISBN","Price" |

| ​ | "2013-04-12","978-1-9343561-0-4",39.45 |

| ​ | "2013-04-13","978-1-9343561-6-6",45.67 |

| ​ | "2013-04-14","978-1-9343560-7-4",36.95 |

我们的任务是处理所有 CSV 文件，计算出每种书的数量，以及库存书籍的总定价。

每当设计一个面向对象系统时，一个好的第一步是识别你正在处理的领域概念。通常，领域概念——可能代表一个物理对象、一个过程或其他某种实体——会成为你最终程序中的类，而这些概念的单个示例就是这些类的实例。

很明显，我们需要某种东西来表示扫描仪捕获的每个数据读数。这个类的每个实例将表示特定的一行数据，而所有这些对象的集合将表示我们捕获的所有数据。

让我们将这个类命名为 `BookInStock`。（记住，类名以大写字母开头，方法名通常以小写字母开头。）以下是我们使用关键字 `class` 在 Ruby 中声明该类的方式：

| ​ | ​**class**​ `BookInStock` |

| ​ | ​**end**​ |

正如我们在上一章看到的，我们可以使用 `new` 方法创建这个类的新实例：

| ​ | `a_book` = `BookInStock`.​**new**​ |

| ​ | `another_book` = `BookInStock`.​**new**​ |

这段代码运行后，我们将得到两个不同的对象，它们都是 `BookInStock` 类的实例。但除了它们具有不同的内部对象 ID 之外，没有任何东西可以区分一个实例与另一个实例。更糟的是，这些对象还没有保存我们需要它们保存的任何信息。

解决这个问题的最佳方法是为类提供一个 `initialize` 方法。这个方法让我们在构造每个对象时设置其状态。我们将这个状态存储在对象内部的实例变量中。（还记得实例变量吗？它们是以 `@` 符号开头的变量。）因为 Ruby 中的每个对象都有自己独特的实例变量集，所以每个对象都可以有自己独特的状态。

这是我们更新后的类定义：

| ​ | ​**class**​ `BookInStock` |

| ​ | ​**def**​ ​**initialize**​(`isbn`, `price`) |

| ​ | `@isbn` = `isbn` |

| ​ | `@price` = `Float`(`price`) |

| ​ | ​**end**​ |

| ​ | ​**end**​ |

`initialize` 方法在 Ruby 程序中很特殊。当你调用 `BookInStock.new` 创建一个新对象时，Ruby 会分配一些内存来保存一个未初始化的对象，然后调用该对象的 `initialize` 方法，并将传递给 `new` 的所有参数传递过去。这让你有机会编写代码来设置对象的状态。

对于 `BookInStock` 类，`initialize` 方法接受两个参数。这些参数在方法内部的行为类似于局部变量，因此它们遵循以小写字母开头的局部变量命名约定。但是，作为局部变量，一旦 `initialize` 方法返回，它们就会消失，所以我们需要将它们转移到实例变量中。这是 `initialize` 方法中的常见行为——目的是让我们的对象在 `initialize` 返回时已经设置好并可用。

这个方法还说明了 Ruby 新手经常遇到的一个问题。注意我们如何写 `@isbn = isbn`。很容易想象这里的两个变量 `@isbn` 和 `isbn` 以某种方式相关。看起来它们有相同的名称，但它们并不相同。前者是一个实例变量，“at” 符号实际上是其名称的一部分。




最后，这段代码展示了一个基本的验证过程。`Float` 方法接收其参数并将其转换为浮点数，如果转换失败则终止程序并报错。在本书后续部分，我们将看到处理这些异常情况的其他更稳健的方法。（我们知道不应该用不精确的旧式浮点数来存储价格。Ruby 有能精确存储定点值的类，但本节我们关注的是类，而非算术运算。）

我们在这里做的是声明：对于 `price` 参数，我们希望接受任何对象，只要该参数能被转换为浮点数即可。我们可以传入浮点数、整数，甚至是包含浮点数表示的字符串，它都能正常工作。现在让我们来试试。我们将创建三个对象，每个对象具有不同的初始状态。`p` 方法会打印出对象的内部表示。通过它，我们可以看到在每种情况下，我们的参数都被传递到了对象的状态中，最终成为实例变量：

```ruby
class BookInStock
  def initialize(isbn, price)
    @isbn = isbn
    @price = Float(price)
  end
end

b1 = BookInStock.new("isbn1", 3)
p b1

b2 = BookInStock.new("isbn2", 3.14)
p b2

b3 = BookInStock.new("isbn3", "5.67")
p b3
```

*输出：*

```
#<BookInStock:0x0000000102f99720 @isbn="isbn1", @price=3.0>
#<BookInStock:0x0000000102f99180 @isbn="isbn2", @price=3.14>
#<BookInStock:0x0000000102f98fa0 @isbn="isbn3", @price=5.67>
```

为什么我们使用 `p` 方法来打印对象，而不是 `puts` 呢？好吧，让我们用 `puts` 重复一下代码：

```ruby
class BookInStock
  def initialize(isbn, price)
    @isbn = isbn
    @price = Float(price)
  end
end

b1 = BookInStock.new("isbn1", 3)
puts b1

b2 = BookInStock.new("isbn2", 3.14)
puts b2

b3 = BookInStock.new("isbn3", "5.67")
puts b3
```

*输出：*

```
#<BookInStock:0x0000000104739628>
#<BookInStock:0x0000000104739150>
#<BookInStock:0x0000000104738fe8>
```

记住，`puts` 是将字符串写入程序的标准输出。当你向它传递一个基于你编写的类的对象时，它还不知道如何处理这个对象，所以它采用了一个简单的权宜之计：它写出对象的类名，后跟一个冒号和对象的唯一标识符（一个十六进制数）。它将所有这些内容放在 `#<...>` 中。

我们的经验告诉我们，在开发过程中，我们会多次打印 `BookInStock` 对象的内容，而默认的格式化效果不尽如人意。幸运的是，Ruby 有一个标准消息 `to_s`，它会发送给任何想要渲染为字符串的对象。`to_s` 的默认行为（在 `Object` 类中定义）就是我们刚才描述的 `ClassName`，然后是冒号，接着是对象 ID。因此，当我们把一个 `BookInStock` 对象传递给 `puts` 时，`puts` 方法会调用该对象的 `to_s` 方法来获取其字符串表示。

如果我们想要不同的行为，可以重写 `to_s` 的默认实现，以更好地呈现我们的对象（我们将在第 6 章 *共享功能：继承、模块和混入* 中更详细地讨论其工作原理）：

```ruby
class BookInStock
  def initialize(isbn, price)
    @isbn = isbn
    @price = Float(price)
  end

  def to_s
    "ISBN: #{@isbn}, price: #{@price}"
  end
end

b1 = BookInStock.new("isbn1", 3)
puts b1
b2 = BookInStock.new("isbn2", 3.14)
puts b2
b3 = BookInStock.new("isbn3", "5.67")
puts b3
```

*输出：*

```
ISBN: isbn1, price: 3.0
ISBN: isbn2, price: 3.14
ISBN: isbn3, price: 5.67
```

`p` 方法实际上调用的是对象上的另一个方法，名为 `inspect`。区别在于，`inspect` 旨在生成对开发者调试时有用的表示，而 `to_s` 则应该生成更通用的、人类可读的表示。

这里发生了一些既微小又深刻的事情。看看我们在 `initialize` 方法中设置到实例变量 `@isbn` 和 `@price` 的值，如何在 `to_s` 方法中变得可用？这展示了实例变量的工作方式——它们随每个对象存储，并且对该对象的所有实例方法都可用。

## 对象与属性

到目前为止，我们创建的 `BookInStock` 对象具有内部状态（ISBN 和价格）。该状态对这些对象是私有的——没有其他对象可以访问一个对象的实例变量。通常，这是一件好事。这意味着对象完全负责维护自身的一致性。（我们觉得有必要在此指出，Ruby 中没有完美的隐私，你不应该依赖 Ruby 的语言隐私来达到安全目的。）

一个完全保密的对象是相当无用的——你可以创建它，但之后你无法对它做任何事情。通常，你会定义一些方法，允许你访问和操作对象的状态，让外部世界能够与对象交互。这些对象外部可见的方面被称为其属性。

对于我们的 `BookInStock` 对象，我们可能首先需要的是能够获取 ISBN 和价格的能力（这样我们就可以统计每本不同的书并进行价格计算）。一种方法是编写访问器方法：

```ruby
class BookInStock
  def initialize(isbn, price)
    @isbn = isbn
    @price = Float(price)
  end

  def isbn
    @isbn
  end

  def price
    @price
  end
  # ..
end

book = BookInStock.new("isbn1", 12.34)
puts "ISBN = #{book.isbn}"
puts "Price = #{book.price}"
```

*输出：*

```
ISBN = isbn1
Price = 12.34
```

这里我们定义了两个访问器方法来返回两个实例变量的值。例如，方法 `isbn` 返回实例变量 `@isbn` 的值，因为方法中最后（也是唯一）执行的是计算 `@isbn` 变量的表达式。稍后，在 *方法体* 部分，我们将看到声明单行方法的更简短语法。

就其他对象而言，调用这些属性访问器方法与调用任何其他方法没有区别。这很棒，因为这意味着对象的内部实现可以更改，而其他对象无需感知这种更改。

因为编写访问器方法是如此常见的惯用法，Ruby 提供了便捷的快捷方式。

`attr_reader` 方法为你创建这些属性读取器方法：



[tut_classes/stock_stats/book_in_stock_4.rb](http://media.pragprog.com/titles/ruby5/code/tut_classes/stock_stats/book_in_stock_4.rb)

```ruby
class BookInStock
  attr_reader :isbn, :price

  def initialize(isbn, price)
    @isbn = isbn
    @price = Float(price)
  end

  # ..
end

book = BookInStock.new("isbn1", 12.34)
puts "ISBN = #{book.isbn}"
puts "Price = #{book.price}"
```

*输出结果：*

```
ISBN = isbn1
Price = 12.34
```

这是我们本章第一次使用符号。正如我们在符号一节中讨论的，符号是引用名称的一种便捷方式。在这段代码中，你可以将 `:isbn` 理解为名称 `isbn`，而将普通的 `isbn` 理解为变量的值。在这个例子中，我们将访问器方法命名为 `isbn` 和 `price`。对应的实例变量是 `@isbn` 和 `@price`。这些访问器方法与我们之前手写的方法完全相同——它们会返回与访问器方法同名的实例变量的值。这些方法只允许你读取属性，但不能修改它。

一个常见的误解是 `attr_reader` 声明实际上声明了实例变量。它并没有。它创建了访问器方法，但变量本身不需要被声明。当你给一个实例变量赋值时，它就会出现，而任何未被赋值的实例变量在访问时都会返回 `nil`。Ruby 完全将实例变量和访问器方法解耦，正如我们将在属性只是没有参数的方法一节中看到的。

### 写入属性

有时你需要能够从对象外部设置属性。例如，假设我们读取原始扫描数据后，需要对某些书目的价格进行折扣。

在像 C# 和 Java 这样限制访问实例变量的语言中，你会使用 setter 函数来实现：

```java
// Java code
class JavaBookInStock {
  private double _price;
  public double getPrice() {
    return _price;
  }
  public void setPrice(double newPrice) {
    _price = newPrice;
  }
}
b = new JavaBookInStock(....);
b.setPrice(calculate_discount(b.getPrice()));
```

在 Ruby 中，对象的属性可以通过 getter 方法访问，这种访问方式看起来与任何其他方法一样。我们之前在 `book.isbn` 这样的短语中已经看到了这一点。因此，设置属性值看起来像正常的变量赋值，例如 `book.isbn = "new isbn"`，这似乎是自然的。你可以通过创建一个名称以等号结尾的 Ruby 方法来启用这种赋值。这样命名的方法可以用作赋值的目标：

[tut_classes/stock_stats/book_in_stock_5.rb](http://media.pragprog.com/titles/ruby5/code/tut_classes/stock_stats/book_in_stock_5.rb)

```ruby
class BookInStock
  attr_reader :isbn, :price

  def initialize(isbn, price)
    @isbn = isbn
    @price = Float(price)
  end

  def price=(new_price)
    @price = new_price
  end

  # ...
end

book = BookInStock.new("isbn1", 33.80)
puts "ISBN = #{book.isbn}"
puts "Price = #{book.price}"
book.price = book.price * 0.75 # discount price
puts "New price = #{book.price}"
```

*输出结果：*

```
ISBN = isbn1
Price = 33.8
New price = 25.349999999999998
```

赋值 `book.price = book.price * 0.75` 会调用 `book` 对象中的 `price=` 方法，并将折扣后的价格作为参数传递给它。如果你创建一个名称以等号结尾的方法，该名称就可以出现在赋值的左侧。（Ruby 解析器会忽略名称末尾和等号之间的空白，这就是 `book.price =` 被解析为名为 `price=` 的方法的原因。）如果你愿意，你甚至可以像调用普通方法一样调用 setter 方法——`book.price = 1.50` 与看起来有些奇怪的 `book.price=(1.50)` 是完全相同的。

同样，Ruby 提供了一种快捷方式来创建这些简单的属性设置方法。如果你想要一个只写访问器，可以使用 `attr_writer` 形式，但这相当少见。你更可能想要一个属性同时具有读取器和写入器，因此你会使用方便的 `attr_accessor` 方法：

[tut_classes/stock_stats/book_in_stock_6.rb](http://media.pragprog.com/titles/ruby5/code/tut_classes/stock_stats/book_in_stock_6.rb)

```ruby
class BookInStock
  attr_reader :isbn
  attr_accessor :price

  def initialize(isbn, price)
    @isbn = isbn
    @price = Float(price)
  end
  # ...
end

book = BookInStock.new("isbn1", 33.80)
puts "ISBN = #{book.isbn}"
puts "Price = #{book.price}"
book.price = book.price * 0.75 # discount price
puts "New price = #{book.price}"
```

*输出结果：*

```
ISBN = isbn1
Price = 33.8
New price = 25.349999999999998
```

在这个例子中，`attr_accessor :price` 这一行同时创建了允许你编写 `puts book.price` 的 getter 方法和允许你编写 `book.price = book.price * 0.75` 的 setter 方法。

### 属性只是没有参数的方法

这些属性访问方法不必仅仅是对象实例变量的简单包装器。例如，你可能希望以精确的美分数而不是浮点美元数来访问价格。

[tut_classes/stock_stats/book_in_stock_7.rb](http://media.pragprog.com/titles/ruby5/code/tut_classes/stock_stats/book_in_stock_7.rb)

```ruby
class BookInStock
  attr_reader :isbn
  attr_accessor :price

  def initialize(isbn, price)
    @isbn = isbn
    @price = Float(price)
  end

  def price_in_cents
    (price * 100).round
  end
  # ...
end

book = BookInStock.new("isbn1", 33.80)
puts "Price = #{book.price}"
puts "Price in cents = #{book.price_in_cents}"
```

*输出结果：*

```
Price = 33.8
Price in cents = 3380
```

我们将浮点价格乘以 100 以获得以美分为单位的价格，然后使用 `round` 方法将其转换为整数。为什么？因为浮点数并不总是有精确的内部表示。当我们用 33.8 乘以 100 时，得到的是 3379.99999999999954525265。`Integer` 方法会将其截断为 3379。调用 `round` 确保我们得到最佳的整数表示。这是一个很好的例子，说明了为什么在金融计算中你应该使用 `BigDecimal` 而不是 `Float`。有关 `BigDecimal` 的更多信息，请参见第 26 章 库参考：核心数据类型。

我们可以更进一步，创建一个与读取器方法平行的写入方法，在内部将值映射到实例变量：

[tut_classes/stock_stats/book_in_stock_8.rb](http://media.pragprog.com/titles/ruby5/code/tut_classes/stock_stats/book_in_stock_8.rb)

```ruby
class BookInStock
  attr_reader :isbn
  attr_accessor :price
```




### 属性、实例变量与方法

上一节对属性的描述可能会让你觉得它们不过是方法——我们为什么要给它们起个花哨的名字呢？在某种程度上，这完全正确。属性就是一种方法。有时，属性只是返回一个实例变量的值。有时，属性返回的是计算的结果。而有时，那些名字末尾带有等号的奇特方法，是用来更新对象状态的。那么，问题来了：属性在哪里结束，普通方法又从哪里开始？是什么让某样东西成为属性，而不是一个普通的方法？归根结底，这有点像“一个针尖上能站几个天使”那样的问题。下面是我的个人看法。

当你设计一个类时，你需要决定它拥有什么样的内部状态，以及这个状态如何在外部呈现给类的使用者。内部状态保存在实例变量中。外部状态则通过我们称之为属性的方法来暴露。而你的类能执行的其他操作，就是普通方法。这并非一个至关重要的区别，但通过将对象的外部状态称为属性，你是在帮助人们理解他们应该如何看待你编写的类。

## 类与其他类的协作

我们最初的挑战是从多个 CSV 文件中读取数据并生成各种简单的报告。到目前为止，我们只有一个 `BookInStock` 类，它代表一本书的数据。

在面向对象设计中，你会识别外部事物并将它们变成代码中的类。但你的设计中还有另一个类的来源——那些对应于代码内部事物的类。例如，我们知道我们正在编写的程序需要整合和汇总 CSV 数据流。但这是一个被动的陈述。让我们通过问自己“是谁在进行汇总和整合？”来将其转化为一个设计。而答案（在我们的例子中）是一个 CSV 读取器。让我们将其创建为一个类，如下所示：

```ruby
class CsvReader
  def initialize
    # ...
  end

  def read_in_csv_data(csv_file_name)
    # ...
  end

  def total_value_in_stock
    # ...
  end

  def number_of_each_isbn
    # ...
  end
end
```

我们可以这样调用它：

```ruby
reader = CsvReader.new
reader.read_in_csv_data("file1.csv")
reader.read_in_csv_data("file2.csv")
# ...
puts "Total value in stock = #{reader.total_value_in_stock}"
```

我们需要能够处理多个 CSV 文件，因此我们的读取器对象需要累积从每个传入的 CSV 文件中获取的值。我们将通过在一个实例变量中保存一个值数组来实现这一点。那么，我们该如何表示每本书的数据呢？嗯，我们刚刚完成了 `BookInStock` 类的编写，所以这个问题已经解决了。唯一剩下的问题是如何解析 CSV 文件中的数据。幸运的是，Ruby 自带了一个很好的 CSV 库，我们将在第 29 章 库参考：输入、输出、文件与格式 中详细介绍。给定一个带有标题行的 CSV 文件，我们可以遍历剩余的行并按名称提取值：

[tut_classes/stock_stats/csv_reader.rb](http://media.pragprog.com/titles/ruby5/code/tut_classes/stock_stats/csv_reader.rb)

```ruby
class CsvReader
  def initialize
    @books_in_stock = []
  end

  def read_in_csv_data(csv_file_name)
    CSV.foreach(csv_file_name, headers: true) do |row|
      @books_in_stock << BookInStock.new(row["ISBN"], row["Price"])
    end
  end
end
```

因为你可能想知道发生了什么，让我们来剖析一下这个 `read_in_csv_data` 方法。在第一行，我们告诉 CSV 库打开给定名称的文件。`headers: true` 选项告诉库做两件事。一是将文件的第一行解析为列名。二是将每一行解析为一个哈希，其中列名作为键，行值作为值。

然后，库读取文件的其余部分，依次将每一行传递给代码块（`do` 和 `end` 之间的代码）。在代码块内部，我们从 ISBN 和 Price 列中提取数据，并使用这些数据创建一个新的 `BookInStock` 对象。然后，我们将该对象追加到一个名为 `@books_in_stock` 的实例变量中（`<<` 运算符在 Ruby 中有不同的含义，在这里它表示“追加到数组”）。那么这个变量从何而来？它是在 `initialize` 方法中创建的一个数组。

再次强调，这是你应该追求的模式。你的 `initialize` 方法为对象设置环境，使其处于可用状态。其他方法随后使用该状态。

如果你在运行此代码时遇到类似“‘Float’: can’t convert nil into Float (TypeError)”的错误，很可能是你的 CSV 数据文件标题行末尾有多余的空格。CSV 库对其接受的格式相当严格。

让我们把这个代码片段变成一个可运行的程序。我们将把源代码组织成三个文件。第一个文件 `book_in_stock.rb` 将包含 `BookInStock` 类的定义。第二个文件 `csv_reader.rb` 是 `CsvReader` 类的源代码。最后，第三个文件 `stock_stats.rb` 是主驱动程序。我们从 `book_in_stock.rb` 开始：

[tut_classes/stock_stats/book_in_stock.rb](http://media.pragprog.com/titles/ruby5/code/tut_classes/stock_stats/book_in_stock.rb)

```ruby
class BookInStock
  attr_reader :isbn, :price

  def initialize(isbn, price)
    @isbn = isbn
    @price = Float(price)
  end

  def price_in_cents
    (price * 100).round
  end
end
```

在这里，我们使用属性方法创建了一个虚拟的实例变量。对外界来说，`price_in_cents` 似乎和其他属性一样。然而，在内部，它没有对应的实例变量。

这不仅仅是一个有趣的特性。在其里程碑式的著作《面向对象软件构造》中，伯特兰·梅耶将其称为统一访问原则。通过隐藏实例变量和计算值之间的差异，你将类的实现细节与外部世界隔离开来。你可以自由地更改未来的工作方式，而不会影响使用你类的数百万行代码——例如，你可以从浮点数切换到 `BigDecimal`，而该类的用户永远不需要知道。这是一个巨大的胜利。




我们保留了 `price_in_cents` 方法，这样我们就能进行货币运算，而不会累积浮点数误差。

这是 `csv_reader.rb` 文件。`CsvReader` 类有两个外部依赖：标准的 `CSV` 库和位于 `book_in_stock.rb` 文件中的 `BookInStock` 类。Ruby 提供了一些辅助方法，让我们能够加载外部文件。

[tut_classes/stock_stats/csv_reader.rb](http://media.pragprog.com/titles/ruby5/code/tut_classes/stock_stats/csv_reader.rb)

```ruby
require "csv"

require_relative "book_in_stock"

class CsvReader
  def initialize
    @books_in_stock = []
  end

  def read_in_csv_data(csv_file_name)
    CSV.foreach(csv_file_name, headers: true) do |row|
      @books_in_stock << BookInStock.new(row["ISBN"], row["Price"])
    end
  end

  def total_value_in_stock
    # later we'll see easier ways to sum a collection
    sum = 0.0
    @books_in_stock.each { |book| sum += book.price_in_cents }
    sum / 100.0
  end

  def number_of_each_isbn
    # ...
  end
end
```

在这个文件中，我们使用 `require` 方法从 Ruby 标准库加载 `CSV` 库。我们还使用 `require_relative` 来加载我们编写的 `book_in_stock` 文件。我们使用 `require_relative` 是因为要加载的文件的位置最容易相对于加载它的文件来定义——它们都在同一个目录中。

我们使用 `price_in_cents` 来计算总价值。

最后，这是我们的主程序，位于 `stock_stats.rb` 文件中：

[tut_classes/stock_stats/stock_stats.rb](http://media.pragprog.com/titles/ruby5/code/tut_classes/stock_stats/stock_stats.rb)

```ruby
require_relative "csv_reader"

reader = CsvReader.new

ARGV.each do |csv_file_name|
  $stderr.puts "Processing #{csv_file_name}"
  reader.read_in_csv_data(csv_file_name)
end

puts "Total value = #{reader.total_value_in_stock}"
```

同样，这个文件使用 `require_relative` 来引入它所需的库（在这种情况下是 `csv_reader.rb` 文件）。它使用 `ARGV` 变量来访问程序的命令行参数，为命令行上指定的每个文件加载 CSV 数据。

我们可以使用之前在 code 中使用的 CSV 数据来运行这个程序：

```
$ ruby stock_stats.rb data.csv
Processing data.csv
Total value = 122.07
```

我们真的需要三个源文件吗？不一定。但随着你的程序增长（几乎所有程序都会随时间增长），你会发现大文件开始变得笨重。你还会发现，如果代码是一个巨大的整体，编写自动化测试会更加困难。最后，如果所有类都捆绑在最终程序中，你就无法重用它们。因此，每个文件只包含一个 Ruby 类是相当常见的做法。

让我们回到关于类的讨论。

## 指定访问控制

在设计类的接口时，考虑将类的多少部分暴露给外部世界是很重要的。允许过多地访问你的类，会增加不同类之间相互依赖内部实现的风险，这被称为耦合。你的类的用户会倾向于依赖类的实现细节，而不是其逻辑接口。好消息是，在 Ruby 中改变对象状态的唯一简单方法是调用其方法之一。如果你控制了对方法的访问，你就控制了对对象的访问。一个经验法则是，永远不要暴露可能使对象处于无效状态的方法。

Ruby 提供了三个级别的访问控制：

*   公共方法可以被任何人调用——不强制执行访问控制。方法默认是公共的（除了 `initialize`，它总是私有的）。

*   受保护的方法只能由定义类及其子类的对象调用。访问被限制在家族内部。我们将在第 6 章 共享功能：继承、模块和混入 中更详细地讨论子类。

*   私有方法不能通过显式接收者调用——接收者始终是当前对象，也称为 `self`。这意味着私有方法只能在当前对象的上下文中调用，并且以 `self` 作为显式接收者或使用隐式接收者。你不能使用普通的点语法调用另一个对象的私有方法。（但有一些方法可以使用元编程工具来绕过这一点，我们将在第 22 章 Ruby 对象模型和元编程 中讨论）

“受保护”和“私有”之间的区别相当微妙，并且在 Ruby 中与其他常见的面向对象语言不同。如果一个方法是受保护的，它可以被定义类或其子类的任何实例调用。如果一个方法是私有的，它只能在调用对象的上下文中调用——即使对象与调用者属于同一类，也永远不可能直接访问另一个对象的私有方法。在实践中，很少看到“受保护”的使用。

Ruby 中的访问控制是动态确定的，即在程序运行时确定，而不是在程序编译或解释时静态确定。只有当代码尝试执行受限方法时，你才会收到访问违规错误。

你在类或模块定义内使用三个访问方法之一或多个来指定方法的访问级别：`public`、`protected` 和 `private`。你可以以三种不同的方式使用每个函数。

如果调用时不带参数，这三个函数将设置后续定义方法的默认访问控制。如果你是 C# 或 Java 程序员，这可能是熟悉的行为，你会使用 `public` 等关键字来实现相同的效果。虽然这种用法看起来像关键字，但在 Ruby 中，访问控制实际上是一个方法。

```ruby
class MyClass
  # default is "public"
  def method1
    # This method is public
  end

  protected
  # subsequent methods will be "protected"
  def method2
    # This method is protected
  end

  private
  # subsequent methods will be private"
  def method3
    # This method is private
  end

  public
  # subsequent methods will be "public"
  def method4
    # this method is public
  end
end
```

由于方法的默认访问级别是 `public`，所以很少显式使用 `public` 来表示访问控制。

按照惯例，在调用 `public` 等访问方法之后的方法通常不缩进——你不是在定义一个块，只是在设置后续方法的访问状态。

或者，你可以通过将命名方法列为访问控制函数的参数来设置它们的访问级别：

```ruby
class MyClass
  def method1
  end

  def method2
  end
  # ... and so on

  public :method1, :method4
  protected :method2
  private :method3
end
```



这种机制在实践中有些少见，但它确实提供了在 Ruby 中声明访问权限的第三种方式。

我们已经提到过，Ruby 中的大多数语句都会返回一个值。特别是，使用 `def` 定义方法会返回一个值——新方法的名称作为一个符号。因此，你可以直接在方法定义之前声明访问权限。

```ruby
class MyClass
  def method1
    # 这个方法是公共的
  end

  protected def method2
    # 这个方法是受保护的
  end

  private def method3
    # 这个方法是私有的
  end

  public def method4
    # 这个方法是公共的
  end
end
```

这里发生的情况是，`def method2` 语句返回了值 `:method2`，这个值立即作为参数传递给 `protected`，结果就是 `protected :method2`，使得该方法（且仅此方法）成为受保护的。以这种方式声明的访问权限不会向下传播到整个文件，它只适用于访问修饰符直接位于其前面的那个方法。

我们更喜欢最后这种形式，因为它对每个方法的访问级别描述得更加明确。话虽如此，第一种形式更古老，并且在你可能看到的代码中目前更为常见。

是时候看一些例子了。也许我们正在建模一个会计系统，其中每笔借方都有一笔对应的贷方。因为我们想确保没有人能破坏这个规则，所以我们将执行借方和贷方的方法设为私有，并且我们将根据交易来定义我们的外部接口。

```ruby
class Account
  attr_accessor :balance

  def initialize(balance)
    @balance = balance
  end
end

class Transaction
  def initialize(account_a, account_b)
    @account_a = account_a
    @account_b = account_b
  end

  def transfer(amount)
    debit(@account_a, amount)
    credit(@account_b, amount)
  end

  private def debit(account, amount)
    account.balance -= amount
  end

  private def credit(account, amount)
    account.balance += amount
  end
end

savings = Account.new(100)
checking = Account.new(200)

transaction = Transaction.new(checking, savings)
transaction.transfer(50)
```

当对象需要访问同类其他对象的内部状态时，会使用受保护访问。例如，我们可能希望允许两个独立的 `Account` 对象直接比较它们的余额，但将这些余额对其他对象隐藏起来（也许是因为我们以不同的形式展示它们）：

```ruby
class Account
  protected attr_reader :balance # 访问器方法 'balance'，但将其设为受保护

  def greater_balance_than?(other)
    @balance > other.balance
  end
end
```

因为 `balance` 是受保护的，所以它只能在 `Account` 对象内部使用。

## 变量

既然我们已经费心创建了所有这些对象，让我们确保不会丢失它们。变量用于跟踪对象；每个变量都持有一个对象的引用。让我们用一些代码来确认这一点：

```ruby
person = "Tim"
puts "The object in 'person' is a #{person.class}"
puts "The object has an id of #{person.object_id}"
puts "and a value of '#{person}'"
```

*输出：*

```
The object in 'person' is a String
The object has an id of 60
and a value of 'Tim'
```

在第一行，Ruby 创建了一个值为 `Tim` 的新字符串对象。这个对象的引用被放置在局部变量 `person` 中。快速检查表明，该变量确实具有了字符串的特性，拥有类、对象 ID 和值。

那么，变量是对象吗？在 Ruby 中，答案是“不是”。变量只是对对象的引用。对象漂浮在某个大池子（通常是操作系统的堆）中，并由变量指向。让我们把例子稍微复杂化一点：

```ruby
person1 = "Tim"
person2 = person1
person1[0] = 'J'

puts "person1 is #{person1}"
puts "person2 is #{person2}"
```

*输出：*

```
person1 is Jim
person2 is Jim
```

这里发生了什么？我们更改了 `person1` 的第一个字符（Ruby 字符串是可变的，不像 Java 的），但 `person1` 和 `person2` 都从 `Tim` 变成了 `Jim`。

这一切都归结于变量持有对象的引用，而不是对象本身。将 `person1` 赋值给 `person2` 并不会创建任何新对象；它只是将 `person1` 的对象引用复制到 `person2`，这样 `person1` 和 `person2` 都指向同一个对象，如插图所示。

![images/tut_classes/variable_references.png](img/variable_references.png)

赋值会为对象创建别名，可能给你多个引用同一对象的变量。

这难道不会在你的代码中引起问题吗？可能会，但不像你想象的那么频繁（例如，Java 中的对象工作方式完全相同）。例如，在前面的例子中，你可以通过使用 `String` 的 `dup` 方法来避免别名，该方法创建一个具有相同内容的新字符串对象：

```ruby
person1 = "Tim"
person2 = person1.dup
person1[0] = "J"
puts "person1 is #{person1}"
puts "person2 is #{person2}"
```

*输出：*

```
person1 is Jim
person2 is Tim
```

你也可以通过冻结对象来防止任何人更改它。尝试更改一个冻结的对象，Ruby 会抛出一个 `RuntimeError` 异常：

```ruby
person1 = "Tim"
person2 = person1
person1.freeze # 防止修改对象
person2[0] = "J"
```

*输出：*

```
from prog.rb:4:in `<main>'
prog.rb:4:in `[]=': can't modify frozen String: "Tim" (FrozenError)
```

在 Ruby 中，数字和符号总是冻结的，所以这些值总是不可变的。

## 重新打开类

当我们谈论 Ruby 中的类时，我们觉得至少应该提一下 Ruby 类结构最独特的特性之一：能够随时重新打开一个类定义，并向其添加新的方法或变量，即使是第三方工具或标准库中的类也是如此。

换句话说，如果你在 Ruby 中有类似这样的代码：

```ruby
class Book
  attr_accessor :title

  # 以及其他一堆东西
end
```

稍后，你可以这样做：

```ruby
class Book
  def uppercase_title
    title.upcase
  end
end
```

如果你声明 `class Book` 并且 `Book` 类已经存在，Ruby 不会报错，并且第二个声明中的新定义将被添加到现有的类中。即使现有类是 Ruby 本身的一部分也是如此。这种重新打开类以添加或更改方法的过程在口语中被称为猴子补丁（monkey-patching）。

通常，只有当原始类不是你的代码的一部分时，你才会像这样扩展类，但在 Ruby 中，使用这种方法向核心类或标准库添加实用函数是相当常见的。例如，Ruby on Rails 就经常这样做。



举个例子，Ruby on Rails 定义了一个名为 `squish` 的方法，用于清除字符串中多余的空白字符。因此，如果你有这个：

| ​ | ​*"This string has whitespace"*​ |

它会变成 "This string has whitespace."。通过猴子补丁（monkey-patching），Rails 可以这样定义该方法：

| ​ | `class` String |
| ​ | `def` `squish` |
| ​ | *# 实现细节* |
| ​ | `end` |
| ​ | `end` |

然后像调用任何其他方法一样，使用 `str.squish` 来调用它。

另一种方式（许多其他语言采用的方式）是定义一个或多个工具类，并在这些类上定义类方法，看起来像这样：

| ​ | `class` StringUtilities |
| ​ | `def` self.`squish`(str) |
| ​ | *# 实现细节* |
| ​ | `end` |
| ​ | `end` |

然后你需要使用 `StringUtilities.squish(str)` 来调用它。

这个例子展示了允许类重新打开的优势——能够添加并轻松使用工具方法非常方便。不必知道哪些方法是由 Rails 定义的，也不必知道某个方法可能属于众多可能的工具类中的哪一个，这很好。

话虽如此，这需要谨慎操作——许多团队在没有明确理由的情况下不允许在自己的代码中使用它。而且你应该警惕使用猴子补丁来改变现有方法的行为，而不是像我们这里所做的那样添加新方法。猴子补丁会使代码的行为变得不可预测。很难判断行为是在哪里定义的，而且这些更改是全局的，这意味着如果两个文件定义了同一个方法，最后定义的那个将生效，从而可能导致难以发现的错误。

在后面的第 22 章 ​*Ruby 对象模型与元编程*​ 中，我们将讨论 refinements，这是 Ruby 的一个特性，它让你既能享受重新打开类的好处，又能限制更改的范围。

## 接下来是什么

关于 Ruby 中的类和对象，还有很多要讲。我们还需要看看类方法以及诸如 mixins 和继承之类的概念。我们将在第 6 章 ​*共享功能：继承、模块和 Mixins*​ 中讨论这些。但是，现在要知道，在 Ruby 中你操作的一切都是对象，而对象一开始都是作为类的实例存在的。我们最常对对象做的事情之一就是创建它们的集合。但这正是我们下一章的主题。

版权所有 © 2024, The Pragmatic Bookshelf.

# 第 4 章：集合、代码块和迭代器

大多数实际程序都必须管理数据集合：课程中的人员、播放列表中的歌曲、商店中的书籍等等。Ruby 提供了两个常用于处理这些集合的类：数组和哈希。Ruby 数组是数据的有序集合。Ruby 哈希是键/值对，等同于 Python 的字典、Java 的 Map 或 JavaScript 的对象。掌握这两个类及其庞大的接口，是成为一名高效 Ruby 程序员的重要部分。

但 Ruby 在处理集合方面的强大之处并不仅仅在于这两个类。Ruby 还有一种代码块语法，让你可以封装代码块。当与集合结合使用时，这些代码块可以构建强大的迭代器结构。在本章中，我们将探讨这两个集合类以及代码块和迭代器。

## 数组

`Array` 类持有一组对象引用。每个对象引用占据数组中的一个位置，由一个整数索引标识。你可以通过字面量或显式创建 `Array` 对象来创建数组。字面量数组是用方括号括起来的、用逗号分隔的对象列表：

```ruby
a = [3.14159, "pie", 99]
a.class # => Array
a.length # => 3
a[0] # => 3.14159
a[1] # => "pie"
a[2] # => 99
a[3] # => nil
```

你可以使用 `[]` 或直接调用 `Array.new` 来创建一个空数组：

```ruby
b = Array.new
b.class # => Array
b.length # => 0
b[0] = "second"
b[1] = "array"
b # => ["second", "array"]
```

如示例所示，数组索引从零开始。用非负整数索引数组，它会返回该位置的对象，如果该位置没有内容，则返回 `nil`。用负整数索引数组，它会从末尾开始计数，其中 `-1` 是数组的最后一个元素。

```ruby
a = [1, 3, 5, 7, 9]
a[-1] # => 9
a[-2] # => 7
a[-99] # => nil
```

下图以另一种方式展示了数组的访问方式：

![images/tut_containers/how_arrays_are_indexed.png](img/how_arrays_are_indexed.png)

数组使用 `[]` 运算符进行访问。与大多数 Ruby 运算符一样，这个运算符是作为一个方法实现的，具体来说，是 `Array` 类的一个实例方法。本示例的最后两行是等效的：

```ruby
a = [3.14159, "pie", 99]
a[0] # => 3.14159
a.[](0) # => 3.14159
```

最后一行代码将 `[]` 视为一个普通方法。在实践中，你不会像最后一行那样写代码，我们只是想展示 Ruby 的灵活性。

你可以用一对数字 `[start, count]` 来索引数组。这会返回一个新数组，其中包含从位置 `start` 开始的 `count` 个对象的引用：

```ruby
a = [1, 3, 5, 7, 9]
a[1, 3] # => [3, 5, 7]
a[3, 1] # => [7]
a[-3, 2] # => [5, 7]
```

你也可以使用范围（ranges）来索引数组，其中起始和结束位置由两个或三个点分隔。双点形式包含结束位置；三点形式不包含。我们将在第 7 章 ​*基本类型：数字、字符串和范围*​ 中更详细地讨论范围。

```ruby
a = [1, 3, 5, 7, 9]
a[1..3] # => [3, 5, 7]
a[1...3] # => [3, 5]
a[3..3] # => [7]
a[-3..-1] # => [5, 7, 9]
```

`[]` 运算符有一个对应的 `[]=` 运算符，它允许你设置数组中的元素。如果与单个整数索引一起使用，该位置的元素将被赋值号右侧的任何内容替换。由此产生的任何间隙将用 `nil` 填充：

```ruby
a = [1, 3, 5, 7, 9] #=> [1, 3, 5, 7, 9]
a[1] = 'bat' #=> [1, "bat", 5, 7, 9]
a[-3] = 'cat' #=> [1, "bat", "cat", 7, 9]
a[3] = [9, 8] #=> [1, "bat", "cat", [9, 8], 9]
a[6] = 99 #=> [1, "bat", "cat", [9, 8], 9, nil, 99]
```

同样，`[]=` 是一个常规方法，你可以将其写为 `a.[]=(index, new_value)`。

如果 `[]=` 的索引是两个数字（一个起始位置和一个长度）或一个范围，那么原始数组中的这些元素将被赋值号右侧的任何内容替换。如果左侧选定的元素长度为零，则右侧内容将插入到数组中起始位置之前；不会移除任何元素。如果右侧本身是一个数组，则其元素将用于替换。如果索引选择的元素数量与赋值号右侧可用的元素数量不同，数组大小会自动调整。

```ruby
a = [1, 3, 5, 7, 9] #=> [1, 3, 5, 7, 9]
a[2, 2] = "cat" #=> [1, 3, "cat", 9]
a[2, 0] = "dog" #=> [1, 3, "dog", "cat", 9]
a[1, 1] = [9, 8, 7] #=> [1, 9, 8, 7, "dog", "cat", 9]
a[0..3] = [] #=> ["dog", "cat", 9]
a[5..6] = 99, 98 #=> ["dog", "cat", 9, nil, nil, 99, 98]
```



在行 `a[2, 2] = "cat"` 中，从索引 2 开始、长度为 2 的子数组 `[5, 7]` 被替换为 `cat`。下一行中，子数组 `[2, 0]` 的长度为 0，因此 `dog` 被插入到索引 2 处。接着，由 `[1, 1]` 表示的子数组 `[3]` 被替换为 `[9, 8, 7]`，这些元素被插入到数组中。请注意，右侧的整个数组并非作为一个元素插入，而是右侧的每个元素被单独插入。最后两行类似，但它们使用范围而非起始索引和长度。

创建短单词数组很常见，但引号和逗号可能会带来麻烦。幸运的是，Ruby 提供了一个快捷方式 `%w`，它正是我们想要的：

与其这样写：

```ruby
a = ["ant", "bee", "cat", "dog", "elk"]
a[0] # => "ant"
a[3] # => "dog"
```

你可以使用 `%w` 后跟一个分隔符，然后是空格分隔的单词。

```ruby
a = %w[ant bee cat dog elk]
a[0] # => "ant"
a[3] # => "dog"
```

你可以使用 `%w` 后的任何字符作为分隔符。如果它是成对的字符，如括号或圆括号，那么数组将持续到配对的另一端。如果不使用成对字符，数组将持续到再次遇到相同字符为止。

如果你想创建符号数组而非字符串数组，Ruby 有一个类似的 `%i` 快捷方式：

```ruby
a = %i[ant bee cat dog elk]
a[0] # => :ant
a[3] # => :dog
```

数组还有许多其他有用的方法。使用它们，你可以将数组视为栈、集合、队列、双端队列和先进先出（FIFO）队列。（Ruby 还有一个专用的 `Set` 类，我们将在第 28 章 库参考：枚举器和容器 中介绍。）

例如，`push` 和 `pop` 从数组末尾添加和移除元素，因此你可以将数组用作栈：

```ruby
stack = []
stack.push "red"
stack.push "green"
stack.push "blue"
stack # => ["red", "green", "blue"]

stack.pop # => "blue"
stack.pop # => "green"
stack.pop # => "red"
stack # => []
```

类似地，`unshift` 和 `shift` 从数组开头添加和移除元素。结合 `shift` 和 `push`，你就有了一个先进先出（FIFO）队列。

```ruby
queue = []
queue.push "red"
queue.push "green"
queue.shift # => "red"
queue.shift # => "green"
```

`first` 和 `last` 方法返回（但不移除）数组头部或尾部的 n 个条目。如果不传递参数，默认数量为 1。

```ruby
array = [1, 2, 3, 4, 5, 6, 7]
array.first # => 1
array.first(4) # => [1, 2, 3, 4]
array.last # => 7
array.last(4) # => [4, 5, 6, 7]
```

我们将在 数组 中查看更多数组方法。

## 哈希

哈希（有时称为关联数组、映射或字典）与数组类似，因为它们都是对象引用的索引集合。但是，虽然你用整数索引数组，但你可以用任何类型的对象索引哈希，最常见的是符号和字符串，但也可以是正则表达式或 Ruby 中的任何其他对象。当你在哈希中存储一个值时，你实际上提供了两个对象：索引（称为键）和要与该键一起存储的值或条目。随后，你可以通过使用存储时相同的键值索引哈希来检索该条目。

> **为什么它们被称为哈希？**
>
> Ruby 称为 `Hash` 的数据结构——其中任意键是任意值的索引——在不同的编程语言中有不同的名称。最通用的术语可能是键值存储。你还会看到它们被称为字典（因为值是基于键查找的）、映射（因为单个键映射到单个值）或关联数组（因为它们将键与值关联起来）。“哈希”（或相关的 Java 术语 “HashMap”）的名称源于一个实现细节。键在内存中基于一个函数存储，该函数为每个对象返回一个（希望是）唯一的值。因为每个键的位置可以在不引用整个对象的情况下找到，所以查找很快。返回唯一值的函数称为哈希函数，因此该数据结构称为 `Hash`。

下面的示例使用哈希字面量（大括号之间的键/值对列表），然后使用方括号语法访问每个键的值，用于检索和设置值：

```ruby
h = {"dog" => "canine", "cat" => "feline", "bear" => "ursine"}

h.length # => 3
h["dog"] # => "canine"
h["cow"] = "bovine"
h[12] = "dodecine"
h["cat"] = 99
h # => {"dog"=>"canine", "cat"=>99, "bear"=>"ursine", "cow"=>"bovine",
      # .. 12=>"dodecine"}
```

在前面的示例中，哈希键是字符串，哈希字面量使用 `=>` 分隔键和值。（`=>` 有时称为哈希箭头。）如果键是符号，那么你可以使用快捷方式。你仍然可以使用 `=>` 分隔符号键和值：

```ruby
h = {:dog => "canine", :cat => "feline", :bear => "ursine"}
```

你也可以通过将冒号移到符号末尾并省略 `=>` 来编写字面量。

```ruby
h = { dog: "canine", cat: "feline", bear: "ursine" }
```

因为符号的值不会改变，所以符号经常用作哈希键，因此这种快捷方式非常常见。

你可以使用更短的快捷方式。通常在创建新哈希时，你使用存储在变量中的现有数据，这些变量与哈希中将被索引的键同名。类似这样：

```ruby
firstname = "Fred"
lastname = "Flintstone"
user = {firstname: firstname, lastname: lastname}
puts user
```

*输出：*

```ruby
{:firstname=>"Fred", :lastname=>"Flintstone"}
```

如果键和值同名，你不需要重复键和值：

```ruby
firstname = "Fred"
lastname = "Flintstone"
user = {firstname:, lastname:}
puts user
```

*输出：*

```ruby
{:firstname=>"Fred", :lastname=>"Flintstone"}
```

Ruby 会推断值应该来自与键同名的变量。如果你尝试使用键快捷方式但不存在这样的局部变量，Ruby 将抛出错误。

与数组相比，哈希有一个显著优势：它们可以使用任何对象作为索引。你可能会发现一件令人惊讶的事情：Ruby 记住了你向哈希添加项目的顺序。当你随后遍历条目时，Ruby 将按该顺序返回它们。

你会发现哈希是 Ruby 中最常用的数据结构之一。稍后，第 5 章 更多关于方法 列出了 `Hash` 类实现的更多方法。

## 挖掘

通常数据不是简单的单个哈希或数组，而是以结合哈希和数组的复杂包形式出现。访问复杂结构中的数据可能很麻烦，但 Ruby 提供了 `dig` 方法的快捷方式。

`dig` 方法为 `Array`、`Hash` 和 `Struct` 定义，允许你通过单个命令“挖掘”复杂的数据结构。

```ruby
data = {
  mcu: [
    {name: "Iron Man", year: 2010, actors: ["Robert Downey Jr.", "Gwyneth Paltrow"]}
  ],
  starwars: [
```




| ​  | `{*name:* ​​*"A New Hope"*​, ​*year:* ​1977, ​*actors:* ​[​*"Mark Hamill"*​, ​*"Carrie Fisher"*​]}` |

| ​  | `]` |

| ​  | `}` |

| ​  | `data[*:mcu*][0][*:actors*][1] *# => "Gwyneth Paltrow"*` |

| ​  | `data.dig(*:mcu*, 0, *:actors*, 1) *# => "Gwyneth Paltrow"*` |

使用 `dig` 的最大优势在于，如果某个元素不在数据结构中，该方法会返回 `nil` 而不会引发异常。

## 词频统计：使用哈希和数组

让我们通过一个计算文本中每个单词出现次数的程序，来结束对哈希和数组的讨论。（例如，在这个句子中，单词 the 出现了两次。）

这个问题可以分解为两个部分。首先，给定一个字符串形式的文本，返回一个单词列表。这听起来像是一个数组。然后，为每个不同的单词建立一个计数。这听起来像是哈希的一个用途——我们可以用单词作为索引，并使用相应的条目来保存计数。

让我们从将字符串分割成单词的方法开始：

[tut_containers/word_freq/words_from_string.rb](http://media.pragprog.com/titles/ruby5/code/tut_containers/word_freq/words_from_string.rb)

```ruby
def words_from_string(string)
  string.downcase.scan(/[\w']+/)
end
```

这个方法使用了两个有用的字符串方法：`downcase`，它返回字符串的小写版本；以及 `scan`，它返回一个与给定模式匹配的子字符串数组。在这个例子中，模式是 `[\w’]+`，它匹配包含“单词字符”和单引号的序列。

我们可以试用一下这个方法。注意结果是一个数组，并且单词都是小写，标点符号已经去除了：

```ruby
p words_from_string("I like Ruby, it is (usually) optimized for programmer happiness")
```

*输出：*

```ruby
["i", "like", "ruby", "it", "is", "usually", "optimized", "for", "programmer",
 "happiness"]
```

我们的下一个任务是计算词频。为此，我们将创建一个以单词列表中的单词为索引的哈希对象。这个哈希中的每个条目存储该单词出现的次数。假设我们已经读取了部分列表，并且已经见过单词 the。那么我们会有一个包含以下数据的哈希：

```ruby
{..., "the" => 1, ...}
```

如果变量 `next_word` 包含单词 the，那么增加计数就像设置哈希以增加该键对应的值一样简单：

```ruby
counts[next_word] += 1
```

然后我们会得到一个包含以下内容的哈希：

```ruby
{..., "the" => 2, ...}
```

我们唯一的问题是当第一次遇到一个单词时该怎么办。如果我们尝试增加该单词的条目，但该条目不存在，我们的程序就会失败。这个问题有几种解决方案。一种是在增加之前检查条目是否存在：

```ruby
if counts.key?(next_word)
  counts[next_word] += 1
else
  counts[next_word] = 1
end
```

但有一种更简洁的方法。如果我们使用 `Hash.new(0)` 创建一个哈希对象，参数（本例中为 `0`）将用作哈希的默认值——当你查找一个尚未在哈希中的键时，它将返回该值。使用这种方法，我们可以编写 `count_frequency` 方法：

[tut_containers/word_freq/count_frequency.rb](http://media.pragprog.com/titles/ruby5/code/tut_containers/word_freq/count_frequency.rb)

```ruby
def count_frequency(word_list)
  counts = Hash.new(0)
  word_list.each do |word|
    counts[word] += 1
  end
  counts
end

p count_frequency(["sparky", "the", "cat", "sat", "on", "the", "mat"])
```

*输出：*

```ruby
{"sparky"=>1, "the"=>2, "cat"=>1, "sat"=>1, "on"=>1, "mat"=>1}
```

我们还没有讨论循环或代码块，但 `each` 接受一个代码块参数，并为数组中的每个元素执行一次代码块内的代码，在本例中，就是检查哈希中每个单词并增加与该单词关联的计数。

我们还剩一个小任务。包含词频的哈希是根据它第一次看到每个单词的顺序来排序的。最好根据单词的频率来显示结果。我们可以使用哈希的 `sort_by` 方法来实现。当你使用 `sort_by` 时，你给它一个代码块，告诉排序在进行比较时使用什么。在我们的例子中，我们将使用计数。排序的结果是一个包含一组二元素数组的数组，每个子数组对应原始哈希中的一个键/条目对。这使我们的整个程序看起来像这样：

[tut_containers/word_freq/ugly_word_count.rb](http://media.pragprog.com/titles/ruby5/code/tut_containers/word_freq/ugly_word_count.rb)

```ruby
require_relative "words_from_string"
require_relative "count_frequency"

raw_text = "The problem breaks down into two parts. First, given some text
as a string, return a list of words. That sounds like an array. Then, build
a count for each distinct word. That sounds like a use for a hash---we can
index it with the word and use the corresponding entry to keep a count."

word_list = words_from_string(raw_text)
counts = count_frequency(word_list)
sorted = counts.sort_by { |word, count| count }
top_five = sorted.last(5)

top_five.reverse_each do |word, count|
  puts "#{word}: #{count}"
end
```

*输出：*

```ruby
a: 6
the: 3
that: 2
sounds: 2
like: 2
```

请注意，排序后的数组是从低到高的，所以我们使用 `last` 来获取数组的最后五个元素，即计数最高的元素，然后我们使用 `reverse_each` 从高到低迭代它们。

此时，进行快速测试以验证我们的代码可能是必要的。这些测试在稍后会很有价值，因为我们将把这段代码改成更常用的 Ruby 写法，并且我们希望确保行为不会改变。

为此，我们将使用一个名为 Minitest 的测试框架，它随 Ruby 标准发行版一起提供。我们暂时不会完整描述它（我们将在第 13 章 测试 Ruby 代码 中进行）。现在，我们可以说 `MiniTest::Test` 类引入了测试功能，包括 `assert_equal` 方法，该方法检查其两个参数是否相等，如果不相等则会报错。我们将使用断言来测试我们的两个方法，一次测试一个方法。（这就是为什么我们将它们编写为单独方法的原因之一——这使得它们可以独立测试。）

以下是一些针对 `word_from_string` 方法的测试：

[tut_containers/word_freq/test_words_from_string.rb](http://media.pragprog.com/titles/ruby5/code/tut_containers/word_freq/test_words_from_string.rb)

```ruby
require_relative "words_from_string"
require "minitest/autorun"

class TestWordsFromString < Minitest::Test
  def test_empty_string
    assert_equal([], words_from_string(""))
    assert_equal([], words_from_string(" "))
  end

  def test_single_word
    assert_equal(["cat"], words_from_string("cat"))
    assert_equal(["cat"], words_from_string(" cat "))
  end

  def test_many_words
    assert_equal(
      ["the", "cat", "sat", "on", "the", "mat"],
      words_from_string("the cat sat on the mat")
    )
  end

  def test_ignores_punctuation
    assert_equal(
      ["the", "cat's", "mat"],
      words_from_string("<the!> cat's, -mat-")
    )
  end
end
```





## 测试结果

| ​  | ) |

| ​  | **结束** |

| ​  | **结束** |

*输出：*

| ​  | 运行选项：--seed 39197 |

| ​  | # 运行中： |

| ​  |  |

| ​  | .... |

| ​  | 完成于 0.000420 秒，9523.8109 次运行/秒，14285.7164 次断言/秒。 |

| ​  |  |

| ​  | 4 次运行，6 次断言，0 次失败，0 次错误，0 次跳过 |

测试首先引入包含 `words_from_string` 方法的源文件以及单元测试框架本身。然后定义一个测试类。在该类中，任何以 `test` 开头的方法都会被测试框架自动运行。结果显示，四个测试方法运行成功，执行了六个断言。

我们还可以测试词频统计功能：

[tut_containers/word_freq/test_count_frequency.rb](http://media.pragprog.com/titles/ruby5/code/tut_containers/word_freq/test_count_frequency.rb)

```ruby
require_relative "count_frequency"
require "minitest/autorun"

class TestCountFrequency < Minitest::Test
  def test_empty_list
    assert_equal({}, count_frequency([]))
  end

  def test_single_word
    assert_equal({"cat" => 1}, count_frequency(["cat"]))
  end

  def test_two_different_words
    assert_equal({"cat" => 1, "sat" => 1}, count_frequency(["cat", "sat"]))
  end

  def test_two_words_with_adjacent_repeat
    assert_equal({"cat" => 2, "sat" => 1}, count_frequency(["cat", "cat", "sat"]))
  end

  def test_two_words_with_non_adjacent_repeat
    assert_equal({"cat" => 2, "sat" => 1}, count_frequency(["cat", "sat", "cat"]))
  end
end
```

*输出：*

| ​  | 运行选项：--seed 56174 |

| ​  | # 运行中： |

| ​  |  |

| ​  | ..... |

| ​  | 完成于 0.000503 秒，9940.3581 次运行/秒，9940.3581 次断言/秒。 |

| ​  |  |

| ​  | 5 次运行，5 次断言，0 次失败，0 次错误，0 次跳过 |

在本书的早期版本中，我们到此为止。但自那时起，Ruby 标准库已经发展，`Array` 类现在有一个 `tally` 方法，它所做的与我们的 `count_frequency` 方法完全相同。我们可以使用 `tally` 代替：

[tut_containers/word_freq/better_word_count.rb](http://media.pragprog.com/titles/ruby5/code/tut_containers/word_freq/better_word_count.rb)

```ruby
require_relative "words_from_string"

raw_text = "The problem breaks down into two parts. First, given some text
as a string, return a list of words. That sounds like an array. Then, build
a count for each distinct word. That sounds like a use for a hash---we can
index it with the word and use the corresponding entry to keep a count."

word_list = words_from_string(raw_text)
counts = word_list.tally
sorted = counts.sort_by { |word, count| count }
top_five = sorted.last(5)

top_five.reverse_each do |word, count|
  puts "#{word}: #{count}"
end
```

*输出：*

| ​  | a: 6 |

| ​  | the: 3 |

| ​  | that: 2 |

| ​  | sounds: 2 |

| ​  | like: 2 |

我们得到了相同的答案。

## 块与枚举

在我们输出词频分析结果的程序中，有以下循环：

```ruby
top_five.reverse_each do |word, count|
  puts "#{word}: #{count}"
end
```

`reverse_each` 方法是迭代器的一个例子——迭代器是一个通用术语，指一种重复调用代码块的方法。Ruby 也使用术语枚举器来指代这样的方法。

Ruby 中最通用的迭代器是 `each`，它接受一个块，并为集合中的每个元素调用一次该块。在这里，我们使用的是 `reverse_each`，这是一个快捷方法，它为列表中的每个元素调用一次块，但顺序是相反的。

枚举器方法的行为可以超越仅仅执行代码块。Ruby 程序员可能会使用一个名为 `map` 的不同枚举器方法来更紧凑地编写代码。例如：

```ruby
puts top_five.reverse.map { |word, count| "#{word}: #{count}" }
```

`map` 将其块依次应用于数组的每个元素，返回一个由每次调用块的结果组成的新数组。

现在整个示例如下：

[tut_containers/word_freq/best_word_count.rb](http://media.pragprog.com/titles/ruby5/code/tut_containers/word_freq/best_word_count.rb)

```ruby
require_relative "words_from_string"

raw_text = "The problem breaks down into two parts. First, given some text
as a string, return a list of words. That sounds like an array. Then, build
a count for each distinct word. That sounds like a use for a hash---we can
index it with the word and use the corresponding entry to keep a count."

word_list = words_from_string(raw_text)
counts = word_list.tally
sorted = counts.sort_by { |word, count| count }
top_five = sorted.last(5)
puts top_five.reverse.map { |word, count| "#{word}: #{count}" }
```

*输出：*

| ​  | a: 6 |

| ​  | the: 3 |

| ​  | that: 2 |

| ​  | sounds: 2 |

| ​  | like: 2 |

`map` 方法现在获取 `top_five` 数组的每个元素，并将其转换为一个新数组，该数组由执行块后得到的字符串组成。

因为每个局部变量只用作下一个消息的接收者，你可以将所有值链接在一起，得到类似这样的东西：

[tut_containers/word_freq/bester_word_count.rb](http://media.pragprog.com/titles/ruby5/code/tut_containers/word_freq/bester_word_count.rb)

```ruby
require_relative "words_from_string"

raw_text = "The problem breaks down into two parts. First, given some text
as a string, return a list of words. That sounds like an array. Then, build
a count for each distinct word. That sounds like a use for a hash---we can
index it with the word and use the corresponding entry to keep a count."

puts words_from_string(raw_text)
  .tally
  .sort_by { |word, count| count }
  .last(5)
  .reverse
  .map { |word, count| "#{word}: #{count}" }
```

*输出：*

| ​  | a: 6 |

| ​  | the: 3 |

| ​  | that: 2 |

| ​  | sounds: 2 |

| ​  | like: 2 |

在这个例子中，每条消息都返回一个新的数据集合，该集合由下一条消息处理，直到我们最终返回发送给 `puts` 的字符串列表。

你可能想知道，如果某些东西不工作，你想确定每个单独步骤是什么，如何调试那个长的方法链。Ruby 提供了一个名为 `tap` 的方法，旨在允许你“接入”这种类型的方法管道。`tap` 所做的就是接受一个块，将接收者传递给该块，然后返回该方法的原始接收者。（从方法管道的角度来看，这什么也没做——接收者调用 `tap`，然后同一个对象被返回以接收链中的下一个方法。）所以 `tap` 是一个空操作，除了它确实调用了一个块。

该块可以有副作用，例如为了调试目的将值打印到控制台：

[tut_containers/word_freq/bester_word_count_with_tap.rb](http://media.pragprog.com/titles/ruby5/code/tut_containers/word_freq/bester_word_count_with_tap.rb)

```ruby
require_relative "words_from_string"
```





### 代码块

代码块是用花括号或关键字 `do` 和 `end` 括起来的一段代码。这两种形式除了优先级外完全相同，但在实践中优先级很少成为问题。Ruby 风格倾向于对能放在一行内的代码块使用花括号，而对跨多行的代码块使用 `do/end`。Ruby 风格还在花括号和代码之间留有空格，以区分代码块和哈希字面量。

```ruby
some_array.each { |value| puts value * 3 }

sum = 0
other_array.each do |value|
  sum += value
  puts value / sum
end
```

你可以将代码块想象成类似于匿名方法的方法体。像方法一样，代码块可以接受参数（但与方法不同，这些参数出现在代码块开头的竖线之间）。前面示例中的两个代码块都接受一个参数 `value`。而且，像方法一样，代码块的主体在 Ruby 首次看到它时并不会执行。相反，代码块会被保存起来以便稍后调用。

代码块只能在 Ruby 源代码中紧跟在方法调用之后出现。如果方法接受参数，代码块则出现在这些参数之后。你可以将代码块视为传递给该方法的一个额外参数。让我们看一个计算数组中数字平方和的示例：

```ruby
sum = 0
[1, 2, 3, 4].each do |value|
  square = value * value
  sum += square
end
puts sum
```

*输出：*

```
30
```

`each` 方法为数组中的每个元素调用一次代码块，每个元素依次作为 `value` 参数传递给代码块。但还有其他事情发生。看看 `sum` 变量。它在代码块外部声明，在代码块内部更新，然后在 `each` 方法返回后传递给 `puts`。

这个示例说明了一个重要规则：代码块可以访问代码块外部的变量作用域，并且默认情况下不会用现有名称创建新变量。在前面的程序中只有一个 `sum` 变量。（你可以覆盖此行为，我们稍后会看到。）

如果一个变量只出现在代码块内部，那么该变量就是代码块的局部变量。在前面的程序中，我们不能在代码末尾的 `puts` 语句中打印 `square` 的值，因为 `square` 在那个点上已经不再定义了。它只在代码块内部定义。

这种作用域行为可能导致意外问题。例如，假设我们的程序正在处理绘制不同的形状。我们可能有如下代码：

```ruby
# 假设 Shape 在其他地方定义
square = Shape.new(sides: 4)
# ... 大量代码
sum = 0

[1, 2, 3, 4].each do |value|
  square = value * value
  sum += square
end
puts sum

square.draw # 错误！Square 现在是一个数字了...
```

这段代码会失败，因为原本持有 `Shape` 对象的变量 `square` 在代码块内部被覆盖，当 `each` 方法返回时，它将持有一个数字。这个问题并不经常发生，但一旦发生，可能会令人困惑。

幸运的是，Ruby 有几个解决方案。

代码块的参数始终是该代码块的局部变量，即使它们与周围作用域中的变量同名。（如果你使用 `-w` 选项运行 Ruby，当你这样做时会收到警告消息。）

在这个示例中，将 `thing` 声明为代码块的参数意味着代码块拥有自己的 `thing` 版本，而代码块外部的值不受代码块其余部分的影响：

```ruby
thing = "some shape"
[1, 2].each { |thing| puts thing }
puts thing
```

*输出：*

```
1
2
some shape
```

其次，你可以通过在代码块的参数列表中将它们放在分号后面来定义代码块局部变量。因此，在我们的平方和示例中，我们应该通过如下方式编写来表明 `square` 变量是代码块局部的：

```ruby
square = "some shape"

sum = 0
[1, 2, 3, 4].each do |value; square|
  square = value * value # 这是一个不同的变量
  sum += square
end
puts sum
puts square
```

*输出：*

```
30
some shape
```

公平地说，这种语法在实际的 Ruby 代码中相当罕见。

通过将 `square` 设为代码块局部变量，在代码块内部赋值的值不会影响外部作用域中同名变量的值。

Ruby 还提供了一种快捷方式，可以根据参数的数值位置来访问代码块的参数。之前我们将代码块写成这样：

```ruby
[1, 2].each { |thing| puts thing }
```

你可以改用特殊变量 `_1` 来表示代码块的第一个位置参数，这意味着你可以这样写：

```ruby
[1, 2].each { puts _1 }
```

如果代码块有更多参数，你可以将它们引用为 `_2`、`_3` 等。我们认为，如果参数超过 `_1`，你最好还是给代码块变量起自己的名字。




这个版本更简短，但如果参数名本身承载了重要信息，可能会更难阅读。稍后，我们将看到另一种用于简单块调用的常见快捷方式。

### 迭代器

一个可以对一个或多个元素重复调用代码块的方法，有时被称为迭代器或枚举器。我们之前提到过，块只能出现在源代码中紧邻方法调用的地方，并且块中的代码在遇到时并不会立即执行。相反，Ruby 会记住块出现时的上下文（局部变量、当前对象等等——Ruby 将所有这些信息称为绑定），然后进入被调用的方法。这就是魔法开始的地方。

在方法内部，可以使用 `yield` 语句来调用块，就好像它本身就是一个方法一样。每当执行 `yield` 时，它就会调用传递给该方法的块中的代码。如果没有块，Ruby 会抛出一个错误。当块退出时，控制权会立即回到 `yield` 语句之后。让我们从一个简单的例子开始：

| 为什么叫 "yield"？ |
| --- |
| ![images/aside-icons/info.png](img/info.png) | 编程语言爱好者会很高兴地知道，关键字 `yield` 的选择是为了呼应 Liskov 的语言 CLU 中的 `yield` 函数。CLU 是一种已有四十多年历史的语言，其特性至今仍未被非 CLU 语言广泛利用。 |
| ​ | `def` `two_times` |
| ​ | `yield` |
| ​ | `yield` |
| ​ | `end` |
| ​ | `two_times` { puts `"Hello"` } |

*输出：*

| ​ | Hello |
| ​ | Hello |

块（花括号之间的代码）是调用 `two_times` 方法的一部分。在这个方法内部，`yield` 被调用了两次。每次调用都会执行块中的代码，并打印出愉快的问候语。

块之所以有趣，是因为你可以向它们传递参数并从中接收值。例如，我们可以编写一个简单的函数来计算斐波那契数列中不超过某个值的成员。（基本的斐波那契数列是一个整数序列，以两个 1 开始，其中每个后续项是前两项之和。该数列有时用于排序算法和分析自然现象。）

继续这个例子，假设我们希望该方法能够对每个新的斐波那契数执行任意操作。我们可以通过向该方法传递一个块，然后在每次识别出新的斐波那契数时向该块进行 yield 来实现这一点。

[tut_containers/fibonacci_up_to.rb](http://media.pragprog.com/titles/ruby5/code/tut_containers/fibonacci_up_to.rb)

| ​ | `def` `fibonacci_up_to`(max) |
| ​ | `# 并行赋值 (i1 = 1 且 i2 = 1)` |
| ​ | `i1`, `i2` = 1, 1 |
| ​ | `while` `i1` <= max |
| ​ | `yield` `i1` |
| ​ | `i1`, `i2` = `i2`, `i1` + `i2` |
| ​ | `end` |
| ​ | `end` |
| ​ | |
| ​ | `fibonacci_up_to`(1000) { &#124;f&#124; `print` f, `" "` } |
| ​ | `puts` |

*输出：*

| ​ | 1 1 2 3 5 8 13 21 34 55 89 144 233 377 610 987 |

在这个例子中，`yield` 语句有一个参数。这个值被传递给关联的块，块告诉方法如何处理每个连续的元素。

在块的定义中，参数列表出现在竖线之间。在这个例子中，变量 `f` 接收在 `yield i1` 语句中传递给 `yield` 的值，然后从 `yield` 语句传递给块，因此块会打印出数列的连续成员。（这个例子也展示了并行赋值的实际应用。我们将在后面​*并行赋值*​部分再讨论这个。）使用我们之前看到的快捷语法，这个块也可以写成 `{ print _1, " " }`。

虽然通常只向块传递一个值，但这并不是必须的；块可以有任意数量的参数。块可以使用方法使用的任何参数模式，包括关键字参数、`*` 和 `**` 展开参数以及 `&` 参数。这些模式将在第 5 章​*关于方法的更多信息*​中进一步讨论。

Ruby 提供了许多迭代器，可用于所有 Ruby 集合。让我们看看其中三个：`each`、`find` 和 `map`。

`each` 方法可能是最简单的迭代器——它所做的就是 yield 其集合的连续元素：

| ​ | [1, 3, 5, 7, 9].`each` { &#124;i&#124; `puts` i } |

*输出：*

| ​ | 1 |
| ​ | 3 |
| ​ | 5 |
| ​ | 7 |
| ​ | 9 |

`each` 迭代器在 Ruby 中占有特殊地位。我们将在​*for … in*​部分描述它如何作为语言 `for` 循环的基础，并在​*迭代器和 Enumerable 模块*​部分看到所有其他可枚举方法是如何基于 `each` 定义的。仅仅定义一个 `each` 方法就能为你的类增添大量功能。

块会向调用它的方法返回一个值。块中最后一个表达式求值的结果会作为 `yield` 表达式的值传递回方法。这就是 `Array` 类使用的 `find` 方法的工作原理。（`find` 方法实际上定义在 `Enumerable` 模块中，该模块被混入 `Array` 类。）它的实现大致如下：

| ​ | `class` `Array` |
| ​ | `def` `find` |
| ​ | `each` `do` &#124;value&#124; |
| ​ | `return` value `if` `yield`(value) |
| ​ | `end` |
| ​ | `nil` |
| ​ | `end` |
| ​ | `end` |
| ​ | |
| ​ | [1, 3, 5, 7, 9].`find` { &#124;number&#124; number * number > 30 } `# => 7` |

让我们分解一下。`find` 方法在这里被定义为 `Array` 的一个实例方法。最后一行代码创建了一个字面量数组 `[1, 3, 5, 7, 9]`，并向它发送 `find` 方法。

`find` 方法使用 `each` 将数组的连续元素传递给关联的块。你可以假设这里的 `each` 方法是在同一个数组实例上调用的（就像 `[1, 3, 5, 7, 9].each` 一样）。我们将在​*方法接收者*​部分讨论为什么是这样。

所以，`each` 接收自己的块，并将值连续传递给该块。在第一次迭代中，这将是数组的第一个元素，即 1。然后我们到达 `return value if yield(value)` 这一行。首先求值的是 `yield(value)`，它将块参数的控制权交给 `find`，即 `{ |number| number * number > 30 }`。以 1 作为参数，这就是 `1 * 1 > 30`，结果为假。因为 `if` 子句的值为假，所以该行的 `return value` 部分不会被执行，`each` 方法继续处理数组中的下一个值，在这个例子中是 3。

如果块返回 `true`（即非 `nil` 或 `false` 的值），方法就会退出，并返回相应的元素，即 `return value` 部分。在这个例子中，当块处理到元素 7 时，就会发生返回。如果方法遍历整个数组都没有匹配的元素，那么方法会执行 `each` 之后的表达式并返回 `nil`——方法和块都返回其最后一个表达式的值。

这里有一个不太明显的控制流：当你从块内部返回时，`return` 也会作为关联方法的返回。所以当 `return value` 最终在 `each` 块内执行时，该值也会从整个 `find` 方法中返回。

这个例子展示了 Ruby 迭代器方法的好处。`Array` 类做它最擅长的事情——访问数组元素，而让应用代码专注于其特定需求（在这个例子中，是找到满足某些条件的条目）。

另一个常见的迭代器是 `map`（有时也称为 `collect`），它从集合中获取每个元素并将其传递给块。块返回的结果用于构建一个新的数组。以下示例使用了 `String#succ` 方法，该方法会递增字符串值：




`["H", "A", "L"].map { |x| x.succ } # => ["I", "B", "M"]`

`map` 的实现大致如下：

```ruby
class Array
  def map
    result = []
    each do |value|
      result << yield(value)
    end
    result
  end
end
```

我们从一个空的结果数组开始。对于数组中的每个元素，`yield` 会被调用以执行块，并将返回的值追加到数组中。在方法结束时，包含了所有由块返回的单个值的 `result` 本身被返回。

迭代器不仅限于访问数组和哈希中的现有数据。正如我们在斐波那契示例中看到的，迭代器可以返回派生值。Ruby 的输入和输出类使用了这种能力，它们实现了一个迭代器接口，该接口返回 I/O 流中的连续行（或字节）。换句话说，它们实现了一个 `each` 方法，该方法为文件中的每一行调用一次其块，因此你可以像这样遍历文件：

```ruby
f = File.open("testfile")
f.each do |line|
  puts "The line is: #{line}"
end
f.close
```

*输出：*

```
The line is: This is line one
The line is: This is line two
The line is: This is line three
The line is: And so on...
```

有时你想跟踪已经执行了多少次块。`with_index` 方法就是你的朋友。你可以在迭代器之后使用 `with_index` 作为方法调用，它会为该迭代器返回的每个值添加一个序列号。原始值和该序列号随后被传递给块：

```ruby
f = File.open("testfile")
f.each.with_index do |line, index|
  puts "Line #{index} is: #{line}"
end
f.close
```

*输出：*

```
Line 0 is: This is line one
Line 1 is: This is line two
Line 2 is: This is line three
Line 3 is: And so on...
```

`with_index` 的妙处在于，如果接收对象正确定义了 `each`，那么 `with_index` 可以链接到任何迭代器方法，你可以使用 `map.with_index` 或 `find.with_index` 等等。

让我们再看一个有用的迭代器。`reduce` 方法（由于历史原因也可以称为 `inject`）允许你跨集合的成员累积一个值。它允许你将数组归约为单个标量值。例如，你可以使用如下代码对数组中的所有元素求和或求积：

```ruby
[1,3,5,7].reduce(0) { |sum, element| sum + element } # => 16
[1,3,5,7].reduce(1) { |product, element| product * element } # => 105
```

`reduce` 的工作原理如下：第一次调用关联块时，块的第一个参数被设置为传递给 `reduce` 的第一个参数，块的第二个参数被设置为集合中的第一个元素。在这个例子中，对于求和，第一次执行块时，`sum` 是 `0`（参数），`element` 是 `1`（来自集合）。块执行 `sum + element`，返回 `1`。

第二次及以后调用块时，块的第一个参数被设置为上一次调用块时返回的值，而第二个参数继续从集合中传递连续的项。因此，下一次执行块时，`sum` 是 `1`，`element` 是 `3`，所以块返回 `4`。下一次，`sum` 是 `4`，`element` 是 `5`，返回 `9`，再下一次，`9` 和 `7` 返回 `16`。`reduce` 的最终值是最后一次调用块时返回的值。

如果 `reduce` 被调用时没有参数，它使用集合的第一个元素作为初始值，并从第二个值开始迭代。这意味着我们可以像这样编写前面的例子：

```ruby
[1,3,5,7].reduce { |sum, element| sum + element } # => 16
[1,3,5,7].reduce { |product, element| product * element } # => 105
```

为了更简洁，你可以传递一个方法名，而不是一个块，该方法将应用于集合的连续元素。这些例子之所以有效，是因为在 Ruby 中，加法和乘法只是定义在表示数字的类上的方法，而 `:+` 是对应于方法 `+` 的符号：

```ruby
[1,3,5,7].reduce(:+) # => 16
[1,3,5,7].reduce(:*) # => 105
```

但对于其中一个例子，有一个快捷方式：

```ruby
[1,3,5,7].sum # => 16
```

（`Array#product` 也是一个方法，但它做的是不同的事情，它返回两个数组的叉积……）

```ruby
[1,3,5,7].product([2, 4, 6]) # => [[1, 2], [1, 4], [1, 6], [3, 2], [3, 4], [3,
# .. 6], [5, 2], [5, 4], [5, 6], [7, 2], [7, 4], [7,
# .. 6]]
```

### 使用块进行事务处理

虽然块经常用作迭代器的目标，但它们还有其他用途。让我们看几个例子。

你可以使用块来定义一段必须作为某种事务的一部分运行的代码。例如，你经常会打开一个文件，对其内容进行一些操作，然后需要确保在完成时关闭该文件。打开和关闭文件是你希望一起发生的事务，无论你对内容做什么。虽然你可以使用传统的线性代码来管理事务，但使用块的版本更简单，并且结果证明更不容易出错。一个简单的实现（忽略错误处理）可能如下所示：

```ruby
class File
  def self.open_and_process(*args)
    f = File.open(*args)
    yield f
    f.close()
  end
end

File.open_and_process("testfile", "r") do |file|
  while line = file.gets
    puts line
  end
end
```

*输出：*

```
This is line one
This is line two
This is line three
And so on...
```

方法 `open_and_process` 是一个类方法——它的接收者是类本身，它可以独立于任何特定的文件对象被调用。我们将在第 5 章更多关于方法中更详细地讨论类方法。我们希望 `open_and_process` 接受与常规 `File.open` 方法相同的参数，但我们希望无论参数是什么都传递它们。因此，我们将参数列表指定为 `*args`，意思是“将传递给方法的位置参数收集到一个名为 `args` 的数组中”。然后我们调用 `File.open`，将 `*args` 作为参数传递。这会将数组展开回单个参数。最终结果是 `open_and_process` 透明地将其非块参数传递给 `File.open`。

一旦文件被打开，`open_and_process` 调用 `yield`，将打开的文件对象传递给块。当块返回时，文件被关闭。通过这种方式，关闭打开文件的责任从文件对象的使用者转移到了文件对象本身。




让文件自行管理其生命周期的技术非常有用，以至于 Ruby 自带的 `File` 类直接支持了这一特性。如果 `File.open` 带有一个代码块，那么该代码块将接收一个文件对象作为参数，并在代码块执行完毕后自动关闭文件。这很有趣，因为它意味着 `File.open` 有两种不同的行为：当带代码块调用时，它会执行代码块并关闭文件；当不带代码块调用时，它只返回文件对象。这得益于 `block_given?` 方法，该方法在当前方法关联了代码块时返回 true。利用这个方法，你可以实现类似于标准 `File.open` 的功能（同样，忽略错误处理），如下所示：

```ruby
class File
  def self.my_open(*args)
    file = File.new(*args)
    return file unless block_given?
    result = yield file
    file.close
    result
  end
end
```

在这个版本中，我们使用了保护子句 `return file unless block_given?`，以便在 `block_given?` 为 false 时提前退出方法。否则，我们将继续执行与之前代码相同的 `yield` 和 `close` 操作。

这段代码还缺少最后一部分：在前面使用代码块控制资源的示例中，我们没有涉及错误处理。如果我们想正确实现这些方法，就需要确保即使处理文件的代码意外中止，我们也能关闭文件。我们通过异常处理来实现这一点，这将在第 10 章 异常 中讨论。

### 将代码块用作对象

代码块类似于匿名方法，但不仅如此。你还可以将代码块存储在变量中，将其作为参数传递给函数，然后在之后调用它的代码。

还记得我们说过可以将代码块视为传递给方法的额外隐式参数吗？实际上，你可以让这个参数显式化。如果方法定义中的最后一个参数以 `&` 开头（例如 `&action`），Ruby 就会在调用该方法时寻找一个代码块。该代码块会被转换为 `Proc` 类的对象并赋值给该参数。然后，你可以像处理任何其他变量一样处理该参数。

下面是一个示例，我们在一个实例方法中创建一个 `Proc` 对象并将其存储在实例变量中，然后在第二个实例方法中调用该 proc。

```ruby
class ProcExample
  def pass_in_block(&action)
    @stored_proc = action
  end

  def use_proc(parameter)
    @stored_proc.call(parameter)
  end
end

eg = ProcExample.new
eg.pass_in_block { |param| puts "The parameter is #{param}" }
eg.use_proc(99)
```

*输出：*

```
The parameter is 99
```

你看到 proc 对象上的 `call` 方法如何调用原始代码块中的代码了吗？

许多 Ruby 程序以这种方式存储并稍后调用代码块——这是实现回调、分发表等的好方法。但你可以更进一步。如果通过向方法添加 `&` 参数可以将代码块转换为对象，那么如果该方法随后将 `Proc` 对象返回给调用者会怎样？你可以用那个 `Proc` 对象做什么？

嗯，首先你可以调用它……

```ruby
def create_block_object(&block)
  block
end

bo = create_block_object { |param| puts "You called me with #{param}" }

bo.call(99)
bo.call("cat")
```

*输出：*

```
You called me with 99
You called me with cat
```

`create_block_object` 方法将其代码块参数转换为名为 `block` 的变量，然后返回它。返回值是一个 `Proc` 对象，可以使用 `call` 方法调用。

创建具有代码块值的变量非常有用，因此 Ruby 提供了多种方式来实现。在较新的代码中，你可能最常见到的是“stabby lambda”语法，其中 `->` 运算符声明一个代码块即将到来：

```ruby
bo = ->(param) { puts "You called me with #{param}" }
bo.call(99)
bo.call("cat")
```

*输出：*

```
You called me with 99
You called me with cat
```

Stabby lambda 是 Ruby `Kernel` 方法 `lambda` 的简写：

```ruby
bo = lambda { |param| puts "You called me with #{param}" }
bo.call 99
bo.call "cat"
```

*输出：*

```
You called me with 99
You called me with cat
```

还有一个相关的 `Kernel` 方法叫做 `proc`：

```ruby
bo = proc { |param| puts "You called me with #{param}" }
bo.call 99
bo.call "cat"
```

*输出：*

```
You called me with 99
You called me with cat
```

`proc` 和 `lambda` 都调用 `Proc` 类的 `new` 方法，尽管当前的风格更倾向于使用前面的机制之一，而不是直接使用 `Proc.new`：

```ruby
bo = Proc.new { |param| puts "You called me with #{param}" }
bo.call 99
bo.call "cat"
```

*输出：*

```
You called me with 99
You called me with cat
```

基于 lambda 调用与 proc 调用，生成对象的行为存在细微差别。具体来说，lambda 值在调用时参数数量错误会返回错误，而 proc 会允许调用，并截断额外的参数或将 `nil` 赋值给未指定的参数。此外，在 proc 内部使用 `return` 会从 proc 所在的方法返回，而在 lambda 内部使用 `return` 则不会。

### 代码块是闭包

我们之前说过，代码块可以使用周围作用域的局部变量。让我们看一个稍微不同的例子，展示代码块如何做到这一点：

```ruby
def n_times(thing)
  ->(n) { thing * n }
end

p1 = n_times(23)
p1.call(3) # => 69
p1.call(4) # => 92
p2 = n_times("Hello ")
p2.call(3) # => "Hello Hello Hello "
```

方法 `n_times` 使用 stabby lambda 语法返回一个 `Proc` 对象，该对象引用了方法的参数 `thing`。即使该参数在方法外部调用代码块时已超出作用域，该参数对代码块仍然可访问。这被称为闭包——在代码块中引用的周围作用域中的变量，在该代码块的生命周期内以及从该代码块创建的任何 `Proc` 对象的生命周期内都保持可访问。

这是另一个例子——一个返回 `Proc` 对象的方法，该对象在被调用时返回连续的 2 的幂：

```ruby
def power_proc_generator
  value = 1
  -> { value += value }
end

power_proc = power_proc_generator

puts power_proc.call
puts power_proc.call
puts power_proc.call
```

*输出：*

```
2
4
8
```

### Stabby Lambdas

让我们更详细地看看 lambda 语法。你可以写：

```ruby
-> (params) { ... }
```

作为以下内容的简写：

```ruby
lambda { |params| ... }
```

> **为什么是 `->`？**
>
> 让我们先澄清一点。为什么是 `->`？为了兼容所有不同的源文件编码，Matz 限制 Ruby 运算符只能使用纯 7 位 ASCII，而 Ruby 语法固有的歧义性严重限制了可用字符的选择。他觉得 `->`（某种程度上）让人想起希腊字母 lambda λ。



参数周围的括号是可选的。以下是一些示例：

|   | `proc1 = -> arg { puts "In proc1 with #{arg}" }` |
|---|---|
|   | `proc2 = -> arg1, arg2 { puts "In proc2 with #{arg1} and #{arg2}" }` |
|   | `proc3 = ->(arg1, arg2) { puts "In proc3 with #{arg1} and #{arg2}" }` |
|   |  |
|   | `proc1.call "ant"` |
|   | `proc2.call "bee", "cat"` |
|   | `proc3.call "dog", "elk"` |

*输出结果：*

|   | In proc1 with ant |
|---|---|
|   | In proc2 with bee and cat |
|   | In proc3 with dog and elk |

`->` 形式比使用 `lambda` 更紧凑，当你想将一个或多个 `Proc` 对象传递给方法时尤其有用：

```ruby
def my_if(condition, then_clause, else_clause)
  if condition
    then_clause.call
  else
    else_clause.call
  end
end

5.times do |val|
  my_if(
    val < 2,
    -> { puts "#{val} is small" },
    -> { puts "#{val} is big" }
  )
end
```

*输出结果：*

|   | 0 is small |
|---|---|
|   | 1 is small |
|   | 2 is big |
|   | 3 is big |
|   | 4 is big |

将代码块传递给方法的一个好理由是，你可以随时重新执行这些代码块中的代码。

这是一个使用方法重新实现 `while` 循环的示例。因为条件是作为代码块传递的，所以可以在每次循环时进行求值：

```ruby
def my_while(cond, &body)
  while cond.call
    body.call
  end
end

a = 0
my_while(-> { a < 3 }) do
  puts a
  a += 1
end
```

*输出结果：*

|   | 0 |
|---|---|
|   | 1 |
|   | 2 |

### 代码块参数列表

当你使用 `->` 语法时，你在代码块主体之前的一个单独列表中声明参数，类似于方法定义。使用其他语法形式编写的代码块在竖线之间声明其参数列表。在这两种情况下，参数列表看起来都像你可以传递给方法的列表。它可以接受默认值、可变参数（稍后在可变长度参数列表中描述）、关键字参数以及它自己的代码块参数（一个以 `&` 开头的尾随参数）。你可以编写像方法一样通用的代码块。实际上，它们更通用，因为这些代码块也是闭包，而方法则不是。这是一个使用 `lambda` 表示法的代码块：

```ruby
proc1 = lambda do |a, *b, &block|
  puts "a = #{a.inspect}"
  puts "b = #{b.inspect}"
  block.call
end

proc1.call(1, 2, 3, 4) { puts "in block1" }
```

*输出结果：*

|   | a = 1 |
|---|---|
|   | b = [2, 3, 4] |
|   | in block1 |

这是一个使用 `->` 表示法的代码块：

```ruby
proc2 = -> (a, *b, &block) do
  puts "a = #{a.inspect}"
  puts "b = #{b.inspect}"
  block.call
end

proc2.call(1, 2, 3, 4) { puts "in block2" }
```

*输出结果：*

|   | a = 1 |
|---|---|
|   | b = [2, 3, 4] |
|   | in block2 |

## 枚举器

尽管 Ruby 的枚举方法强大而灵活，但我们见过的所有方法都具有相同的结构。一个代码块被传递给一个对象，该对象控制它如何与代码块交互并遍历集合。

尽管这种结构很有用，但它并不能涵盖所有迭代有用的情况。有时，你希望外部对象或方法控制如何遍历集合。你可能需要一种更复杂的访问代码块方法的方式。例如，你可能想要并行迭代两个集合，这使用 Ruby 的内部迭代器方案很难实现。

幸运的是，Ruby 内置了一个 `Enumerator` 类，它在 Ruby 中实现了外部迭代器，正是为了应对这种情况。外部迭代器是一种迭代器，你在迭代器本身之外控制迭代行为，这意味着我们有一种特定的方式来显式触发迭代器何时应移动到集合中的下一个元素。

`Enumerator` 类不要与 `Enumerable` 模块混淆，我们将在第 6 章共享功能：继承、模块和混入中讨论 `Enumerable` 模块。`Enumerable` 模块是一个为各种类提供功能的混入。`Enumerator` 类是一个允许外部迭代器的类。

你可以通过在集合（如数组或哈希）上调用 `to_enum` 方法（或其同义词 `enum_for`）来创建一个 `Enumerator` 对象。一旦你有了一个 `Enumerator`，你就可以使用 `next` 方法访问集合中的下一个元素：

```ruby
a = [1, 3, "cat"]
enum_a = a.to_enum
enum_a.next # => 1
enum_a.next # => 3

h = {dog: "canine", fox: "vulpine"}
enum_h = h.to_enum
enum_h.next # => [:dog, "canine"]
enum_h.next # => [:fox, "vulpine"]
```

默认情况下，新的枚举器使用 `each` 方法作为遍历底层枚举的方式，但你可以使用任何连续向代码块产生值的方法：

```ruby
a = [1, 3, "cat"]
enum_a = a.to_enum(:reverse_each)
enum_a.next # => "cat"
enum_a.next # => 3
```

大多数 Ruby 的内部迭代器方法——那些通常向代码块连续产生值的方法——如果在没有代码块的情况下调用，将返回一个 `Enumerator` 对象：

```ruby
a = [1, 3, "cat"]

enum_a = a.each

enum_a.next # => 1
enum_a.next # => 3
```

Ruby 的 `Kernel` 模块有一个名为 `loop` 的方法，它除了重复调用其代码块外什么都不做。通常，你的代码块中的代码会寻找结束条件，并在该条件发生时跳出循环。但当你使用 `Enumerator` 时，`loop` 也很智能——当枚举器对象在循环内耗尽值时，循环将干净地终止。

以下示例展示了这一点——循环并行迭代两个数组，并在三元素枚举器耗尽值时结束。你也可以通过捕获 `StopIteration` 异常在自己的迭代器方法中处理此情况，但由于我们还没有讨论异常，这里就不详细说明了。

```ruby
short_enum = [1, 2, 3].to_enum
long_enum = ('a'..'z').to_enum

loop do
  puts "#{short_enum.next} - #{long_enum.next}"
end
```

*输出结果：*

|   | 1 - a |
|---|---|
|   | 2 - b |
|   | 3 - c |

#### 枚举器是对象

枚举器将通常是可执行代码的东西（迭代的行为——默认情况下，调用 `each`）变成一个对象。这意味着你可以用枚举器以编程方式做一些用常规循环不容易做到的事情。

例如，`Enumerable` 模块定义了 `each_with_index` 方法。它调用其宿主类的 `each` 方法，返回连续的值以及一个索引：

```ruby
result = []
['a', 'b', 'c'].each_with_index { |item, index| result << [item, index] }
result # => [["a", 0], ["b", 1], ["c", 2]]
```

如果你想迭代并接收索引，但使用与 `each` 不同的方法来控制该迭代怎么办？例如，你可能想要迭代字符串中的字符。`String` 类中没有名为 `each_char_with_index` 的内置方法。



枚举器来救场。字符串的 `each_char` 方法在不传入代码块时会返回一个枚举器，然后你可以在这个枚举器上调用 `each_with_index`：

```ruby
result = []
*"cat"*.**each_char**.**each_with_index** { |item, index| result << [item, index] }
result *# => [["c", 0], ["a", 1], ["t", 2]]*
```

事实上，这是枚举器非常常见的用法，以至于 Matz 为我们提供了 `with_index`，这使得代码更易读：

```ruby
result = []
*"cat"*.**each_char**.**with_index** { |item, index| result << [item, index] }
result *# => [["c", 0], ["a", 1], ["t", 2]]*
```

通过将 `with_index` 与 `each_char` 分离，我们甚至可以链式调用 `map`，进一步简化代码：

```ruby
*"cat"*.**each_char**.**with_index**.**map** { |item, index| [item, index] }
```

你也可以显式地创建 `Enumerator` 对象——在这种情况下，我们将创建一个调用字符串 `each_char` 方法的枚举器。我们可以在这个枚举器上调用 `to_a` 来遍历它：

```ruby
enum = *"cat"*.**each_char**
enum.**to_a** *# => ["c", "a", "t"]*
```

如果作为枚举器基础的方法接受参数，我们可以将它们传递给 `enum_for`：

```ruby
enum_in_threes = (1..10).**enum_for**(*:each_slice*, 3)
enum_in_threes.**to_a** *# => [[1, 2, 3], [4, 5, 6], [7, 8, 9], [10]]*
```

#### 枚举器用作生成器和过滤器

除了从现有集合创建枚举器外，你还可以使用 `Enumerator.new` 显式创建一个枚举器，并向其传递一个接受单个参数的代码块。当在枚举器对象上调用 `next` 时，代码块中的代码将被执行，它需要向你的程序提供一个新值。但代码块并非简单地从上到下执行。首次调用时，执行从代码块顶部开始，并在代码块对其参数调用 `yield` 时暂停，该操作会向调用代码产生一个值。当再次调用 `next` 时，执行从 `yield` 之后的语句恢复。

这使你能够编写生成无限序列的枚举器：

```ruby
triangular_numbers = Enumerator.**new** **do** |yielder|
  number = 0
  count = 1
  **loop** **do**
    number += count
    count += 1
    yielder.**yield**(number)
  **end**
**end**

5.**times** { print triangular_numbers.**next**, *" "* }
puts
```

*输出：*

```
1 3 6 10 15
```

我们首先使用 `Enumerator.new` 创建一个迭代器，并将该值赋给变量 `triangular_numbers`。之后，我们循环 `5.times`，每次调用 `triangular_numbers.next`。第一次调用 `next` 时，我们从代码块顶部开始，在进入循环之前设置 `number` 和 `count`。在循环中，`number` 被设置为 1，`count` 递增到 2，然后调用 `yielder.yield`，将 `number` 传回给调用者。

下次调用 `next` 时，我们从 `yield` 的位置继续执行，这意味着我们停留在循环中，而不是再次从头开始。代码将 `number` 更新为 3，将 `count` 递增到 3，然后产生值。如此往复……

不过，这种无限序列的语法有些令人困惑。因此，添加了一个更简单的机制来创建无限序列。`produce` 方法接受一个初始值和一个代码块。每次通过 `next` 调用代码块时，结果值都会被存储并用作下一次调用的输入。这意味着你只需要定义递推函数，而无需担心管理 yielder 等问题：

```ruby
triangular_numbers = Enumerator.**produce**([1, 2]) **do** |number, count|
  [number + count, count + 1]
**end**

5.**times** { print triangular_numbers.**next**.**first**, *" "* }
puts
```

*输出：*

```
1 3 6 10 15
```

注意，我们返回一个包含两个元素的数组以同时保留两个值，因此我们需要在结果上调用 `first` 来获取实际的数字。我们稍后会看到一个解决方法。

`Enumerator` 对象也是可枚举的（也就是说，可用于可枚举对象的方法也可用于它们）。因此，我们可以在它们上使用 `Enumerable` 的方法（例如 `first`）：

```ruby
triangular_numbers = Enumerator.**produce**([1, 2]) **do** |number, count|
  [number + count, count + 1]
**end**

p triangular_numbers.**first**(5).**map** { _1.**first** }
```

*输出：*

```
[1, 3, 6, 10, 15]
```

对于可能生成无限序列的枚举器，你必须小心。一些常规的 `Enumerable` 方法，如 `count` 和 `select`，会很乐意地尝试读取整个枚举，然后才返回结果。如果你想使用一个适用于无限序列的 `select` 版本，你需要使用 `Enumerable` 的 `lazy` 方法。

如果你在任何 Ruby 可枚举对象上调用 `lazy`，你会得到一个 `Enumerator::Lazy` 类的实例。这个枚举器的行为类似于原始枚举器，但它重新实现了 `select` 和 `map` 等方法，使它们能够处理无限序列。换句话说，这些惰性版本的方法在数据被请求之前，实际上不会从集合中消耗任何数据，而且它们只消耗足以满足该请求的数据。换句话说，它们是“惰性”的。

为了实现这种魔法，各种方法的惰性版本不会返回数据数组。相反，每个方法都返回一个新的枚举器，其中包含其自身的特殊处理——`select` 方法返回一个知道如何将 `select` 逻辑应用于其输入集合的枚举器，`map` 枚举器知道如何处理 `map` 逻辑，依此类推。结果是，如果你链式调用一堆惰性枚举器方法，最终得到的是一个枚举器链——链中的最后一个枚举器从它前面的枚举器获取值，依此类推。

让我们稍微玩一下这个。首先，让我们创建一个生成整数流的类……

```ruby
**class** InfiniteStream
  **def** **all**
    Enumerator.**produce**(0) **do** |number|
      number += 1
    **end**.**lazy**
  **end**
**end**

p InfiniteStream.**new**.**all**.**first**(10)
```

*输出：*

```
[0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
```

看看我们如何通过在代码块结束后调用 `lazy` 将基本生成器转换为惰性枚举器。

用参数 10 调用此对象的 `first` 方法会返回数字 1 到 10，但这并没有体现该方法的惰性特性。让我们改为获取前 10 个 3 的倍数。

```ruby
p InfiniteStream.**new**.**all**
  .**select** { (_1 % 3).**zero?** }
  .**first**(10)
```

*输出：*

```
[0, 3, 6, 9, 12, 15, 18, 21, 24, 27]
```

如果没有惰性枚举器，对 `select` 的调用实际上将永远不会返回，因为 `select` 会尝试从生成器读取所有值。但 `select` 的惰性版本只按需消耗值，在这种情况下，后续的 `first` 调用只请求 10 个值。

让我们让这个稍微复杂一点——如何处理那些字符串表示是回文的 3 的倍数？

```ruby
**def** **palindrome?**(n)
  n = n.**to_s**
  n == n.**reverse**
**end**

p InfiniteStream.**new**.**all**
  .**select** { (_1 % 3).**zero?** }
  .**select** { palindrome?(_1) }
  .**first**(10)
```

*输出：*

```
[0, 3, 6, 9, 33, 66, 99, 111, 141, 171]
```

记住我们的惰性过滤方法只是返回新的 `Enumerator` 对象吗？这意味着我们可以拆分前面的代码：

```ruby
multiple_of_three = InfiniteStream.**new**.**all**.**select** { (_1 % 3).**zero?** }

p multiple_of_three.**first**(10)
```




| ​  | `m3_palindrome = multiple_of_three.select { palindrome?(_1) }` |

| ​  |  |

| ​  | `p m3_palindrome.first(10)` |

*输出：*

| ​  | `[0, 3, 6, 9, 12, 15, 18, 21, 24, 27]` |

| ​  | `[0, 3, 6, 9, 33, 66, 99, 111, 141, 171]` |

如果你觉得这样能提高代码的可读性或可复用性，也可以将各种谓词定义为独立的 proc。

| ​  | `multiple_of_three = -> n { (n % 3).zero? }` |

| ​  | `palindrome = -> n { n = n.to_s; n == n.reverse }` |

| ​  |  |

| ​  |  |

| ​  | `p InfiniteStream.new` |

| ​  | `.all` |

| ​  | `.select(&multiple_of_three)` |

| ​  | `.select(&palindrome)` |

| ​  | `.first(10)` |

*输出：*

| ​  | `[0, 3, 6, 9, 33, 66, 99, 111, 141, 171]` |

这也为我们提供了一种方法来修正三角数的定义，使得该方法的使用者无需了解那个包含两个元素的数组。我们使用惰性求值和 `map` 来只返回我们关心的数字：

| ​  | `triangular_numbers = Enumerator.produce([1, 2]) do |number, count|` |

| ​  | `[number + count, count + 1]` |

| ​  | `end.lazy.map { _1.first }` |

| ​  |  |

| ​  | `p triangular_numbers.first(5)` |

*输出：*

| ​  | `[1, 3, 6, 10, 15]` |

## 下一步

集合、代码块和迭代器是 Ruby 的核心概念。你用 Ruby 写的代码越多，就越会发现自己逐渐远离传统的循环结构。相反，你会编写支持对其内容进行迭代的类。你会发现这样的代码紧凑、易读且易于维护。如果这一切看起来太奇怪，别担心。过一段时间，它就会变得自然而然。当你使用 Ruby 库和框架时，你将有大量的时间来练习。现在，让我们进一步探讨 Ruby 如何让你定义和调用方法。

版权所有 © 2024, The Pragmatic Bookshelf.

# 第五章：深入探讨方法

到目前为止，在本书中，我们一直在定义和使用方法，而没有过多思考。现在是时候深入了解细节了。

## 定义方法

正如我们所见，方法是使用关键字 `def` 定义的。

关键字 `def` 创建一个方法，并将方法名作为符号返回。正如我们在指定访问控制中看到的，这允许我们在声明前放置像 `private` 这样的装饰器方法。

方法体包含普通的 Ruby 表达式。方法的返回值是最后执行的表达式的值，或者是显式 `return` 表达式的参数。

关于 `def` 的一个重要事实是，如果你第二次定义一个方法，Ruby 不会报错，它会打印一个警告，然后使用第二个定义重新定义该方法：

```ruby
class Batman
  def who_is_robin
    puts "Dick Grayson"
  end

  def who_is_robin
    puts "Damian Wayne"
  end
end

Batman.new.who_is_robin
```

*输出：*

```
Damian Wayne
```

结合我们在重新打开类中看到的重新打开类的能力，重新定义方法的能力是类工作方式的一个重要但可能危险的特性。

### 方法体

在“常规”方法定义中，方法体从方法声明后的下一行开始，一直持续到匹配的 `end`。Ruby 不要求方法体缩进，但标准代码风格会将方法体缩进两个字符：

```ruby
def a_method_name(arg)
  puts arg
end
```

从 Ruby 3.0 开始，你可以使用不同的语法创建单行方法，有时称为“无尽方法”，因为你不需要 `end` 语句。

它是方法名、任何参数、一个可选的空格、一个 `=` 和方法体：

```ruby
def a_method_name(arg) = puts arg
```

等号的右边是一个表达式。如果方法接受参数，参数列表必须用括号括起来（在常规定义中括号是可选的）。方法名和等号之间必须有一个括号或一个空格，否则解析器会将等号视为方法名的一部分。

有时你会想定义一个没有方法体的方法，通常是因为它是一个将由子类完全定义的方法。虽然你可以用两行来做到这一点，但有时你会看到这种惯用法：

```ruby
def a_method_name; end
```

分号在 Ruby 代码中很少见，这里用作同一行上多个表达式之间的分隔符。如果调用该方法，它返回 `nil`。

### 方法名

方法名应以小写字母或下划线开头，后跟字母、数字和下划线的组合。如果你以大写字母开头，不会出错，但当 Ruby 看到你调用该方法时，它可能会猜测这是一个常量，而不是方法调用，因此可能会错误地解析该调用。按照惯例，以大写字母开头的方法名位于 `Kernel` 模块中，用于类型转换。例如，`Integer` 方法将其参数转换为整数。

除了字母、数字和下划线，方法名还可以以 `?`、`!` 或 `=` 结尾。

返回布尔结果的方法（所谓的谓词方法）通常以 `?` 结尾：

```ruby
1.even? # => false
2.even? # => true
1.instance_of?(Integer) # => true
```

“危险”或修改其接收者的方法，可以以感叹号 `!` 结尾。这些有时被称为 bang 方法，通常与一个不以感叹号结尾的“安全”版本配对。例如，`String` 类提供了 `chop` 和 `chop!` 方法。前者返回一个修改后的字符串；后者就地修改接收者。

```ruby
sample = "this is my code"
sample.chop # => "this is my cod"
sample # => "this is my code"

sample.chop! # => "this is my cod"
sample # => "this is my cod"
```

可以出现在赋值左侧的方法（我们在写入属性中讨论过的一个特性）以等号（`=`）结尾。

`?`、`!` 和 `=` 是唯一允许作为方法名后缀的特殊字符。这些字符只允许出现在方法名的末尾。

此外，你可以通过将运算符定义为方法来覆盖有限的一组运算符。例如：

```ruby
class Matrix
  attr_reader :x, :y

  def initialize(x, y)
    @x = x
    @y = y
  end

  def to_s = "(#{x}, #{y})"

  def +(other)
    Matrix.new(x + other.x, y + other.y)
  end
end

first = Matrix.new(1, 2)
second = Matrix.new(3, 4)
puts first + second
```

*输出：*

```
(4, 6)
```

这里我们定义了 `+` 运算符来实现矩阵加法并返回一个新的矩阵对象。即使 `+` 被定义为一个方法，它仍然被写成一个二元运算符。你可以在第 25 章语言参考：对象和类中找到可以定义为方法的完整运算符名称列表。

### 方法接收者

实例方法定义，就像我们刚刚看到的那些，将方法添加到它定义所在的类中，并使该方法对该类的实例可用。（在第 25 章语言参考：对象和类中，我们将讨论 Ruby 对于不在类内部的方法定义会做什么。）




Ruby 还允许你为某个特定对象定义方法，而不是为当前类定义。这个特性最常见的用法是将方法分配给类本身，而不是类的实例。

其语法是在方法名之前放置对象名，后跟一个点号：

```ruby
class Computer
  def self.function
    "I'm afraid I can't do that"
  end
end

puts Computer.function
```

*输出：*

```
I'm afraid I can't do that
```

在这个例子中，对象名是 `self`，在方法声明的点上，`self` 意味着“声明此方法的类”，在本例中是 `Computer`，因此该方法可以作为 `Computer.function` 来访问。（实际上，你可以将方法定义为 `def Computer.function`，你可能会在较旧的 Ruby 代码中看到这种语法。）我们将在第 22 章 *Ruby 对象模型与元编程* 中更详细地讨论 `self`。

虽然类方法是这个特性最常见的用法，但方法也可以附加到任何对象上：

```ruby
class Computer
end

mac = Computer.new
pc = Computer.new

def mac.introduction = "I'm a Mac"

def pc.introduction = "I'm a PC"

puts mac.introduction
puts pc.introduction
```

*输出：*

```
I'm a Mac
I'm a PC
```

在这个例子中，我们为两个实例分别附加了不同的方法，因此在每个实例上调用 `introduction` 的行为会有所不同。

你会经常看到这种类方法的语法，而单独对象的版本则很少见。我们将在第 25 章 *语言参考：对象与类* 中更详细地讨论为什么这能工作以及类方法在 Ruby 中的行为。

### 方法参数

既然我们已经定义了新方法，我们可能需要为该方法声明一些参数。参数使用局部变量名列表来定义。在方法定义中，围绕参数的括号是可选的。标准惯例是当方法有参数时使用括号，没有参数时省略它们。请注意，如果方法使用“无尽方法”语法定义，则参数列表必须用括号括起来，但你不需要包含空括号。

```ruby
def my_new_method(arg1, arg2, arg3) # 3 parameters
  # Code for the method would go here
end

def my_other_new_method # No parameters
  # Code for the method would go here
end
```

Ruby 允许你为方法的参数指定默认值——如果调用者没有显式传递这些值，则使用这些默认值。你可以使用等号 (`=`) 后跟一个 Ruby 表达式来实现这一点。该表达式可以包含对列表中先前参数的引用：

```ruby
def cool_dude(arg1="Miles", arg2="Coltrane", arg3="Roach")
  "#{arg1}, #{arg2}, #{arg3}."
end

cool_dude # => "Miles, Coltrane, Roach."
cool_dude("Bart") # => "Bart, Coltrane, Roach."
cool_dude("Bart", "Elwood") # => "Bart, Elwood, Roach."
cool_dude("Bart", "Elwood", "Linus") # => "Bart, Elwood, Linus."
```

这是一个默认参数引用先前参数的例子：

```ruby
def surround(word, pad_width=word.length/2)
  "[" * pad_width + word + "]" * pad_width
end

surround("elephant") # => "[[[[elephant]]]]"
surround("fox") # => "[fox]"
surround("fox", 10) # => "[[[[[[[[[[fox]]]]]]]]]]"
```

默认参数值在每次调用方法时都会重新计算，并且在方法内部可见的任何变量都可用于默认值表达式。

### 可变长度参数列表

但如果你想传递可变数量的参数，或者想将多个参数捕获到单个参数中怎么办？在参数名称前放置一个星号就可以做到这一点。这有时被称为“splat”（可能是因为星号看起来有点像撞在快速行驶的汽车挡风玻璃上的虫子）。

```ruby
def variable_args(arg1, *rest)
  "arg1=#{arg1} -- rest=#{rest.inspect}"
end

variable_args("one") # => arg1=one -- rest=[]
variable_args("one", "two") # => arg1=one -- rest=["two"]
variable_args("one", "two", "three") # => arg1=one -- rest=["two", "three"]
```

在这个例子中，第一个参数像往常一样分配给第一个方法参数。但下一个参数前缀有一个星号，因此所有剩余的参数都被打包到一个新的 `Array` 中，然后分配给该参数。

人们有时使用 splat 来指定方法未使用但可能在超类的相应方法中使用的参数。（请注意，在这个例子中，我们调用 `super` 时没有参数。这是一个特殊情况，意思是“在超类中调用此方法，传递给原始方法的所有参数”。更多内容请参见 *Super 查找*。）

```ruby
class Child < Parent
  def do_something(*not_used)
    # our processing
    super
  end
end
```

如果参数未使用，你也可以省略参数名称，只写一个星号：

```ruby
class Child < Parent
  def do_something(*)
    # our processing
    super
  end
end
```

你可以将匿名的 splat 参数传递给另一个方法，而无需给它命名。

```ruby
class Example
  def method_1(*)
    method_2(*)
  end

  def method_2(*array_args)
    puts array_args.join(", ")
  end
end

puts Example.new.method_1("a", "b", "c")
```

*输出：*

```
a, b, c
```

但是，如果你想使用它，就必须给 splat 一个名称，所以你不能写 `*.join` 或类似的东西。

你可以将 splat 参数放在方法参数列表中的任何位置，允许你这样写：

```ruby
def split_apart(first, *splat, last)
  puts "First: #{first.inspect}, splat: #{splat.inspect}, " +
       "last: #{last.inspect}"
end

split_apart(1,2)
split_apart(1,2,3)
split_apart(1,2,3,4)
```

*输出：*

```
First: 1, splat: [], last: 2
First: 1, splat: [2], last: 3
First: 1, splat: [2, 3], last: 4
```

实际上，许多开发者会觉得这很令人困惑。

如果你只关心第一个和最后一个参数，你可以使用裸星号语法来定义这个方法：

```ruby
def split_apart(first, *, last)
```

一个方法中只能有一个数组 splat 参数——如果有两个，参数赋值将是不明确的。你也不能在 splat 参数之后放置带有默认值的参数。在所有情况下，splat 参数接收在位置变量被赋值后剩余的所有值。

### 哈希和关键字参数



Ruby 允许你使用关键字为方法定义参数，但要求调用时也必须使用相同的关键字传递参数。在调用方法部分，我们将更详细地讨论这些参数的传递方式。

方法定义中位置参数与关键字参数的区别在于，关键字参数名后需要跟一个冒号：

```ruby
def method_with_keywords(city:, state:, zip:)
end

method_with_keywords(city: "Chicago", state: "IL", zip: "60606")
```

与位置参数一样，你可以为未调用的关键字参数指定默认值。对于关键字参数，这需要将默认值放在冒号之后。带有默认值的关键字参数不需要在每次调用时都包含：

```ruby
def method_with_keywords(city:, state: "IL", zip:)
end

method_with_keywords(city: "Chicago", zip: "60606")
```

当调用带有关键字参数的方法时，每个关键字参数要么必须在调用中提供，要么必须有默认值，否则 Ruby 会引发 `ArgumentError`。

如果一个方法同时具有位置参数和关键字参数，那么关键字参数必须放在位置参数之后。

你可以使用双星号（`**`）将任意关键字参数收集到一个 `Hash` 中：

```ruby
def varargs(arg1, **rest)
  "arg1=#{arg1}. rest=#{rest.inspect}"
end

varargs("one") # => arg1=one. rest={}
varargs("one", color: "red") # => arg1=one. rest={:color=>"red"}
varargs "one", color: "red", size: "xl" # => arg1=one. rest={:color=>"red",
# .. :size=>"xl"}
```

与单星号类似，你可以使用裸双星号（`**`）来忽略关键字参数，或者将整个哈希传递给另一个方法。裸单星号会捕获位置参数，裸双星号会捕获关键字参数。

```ruby
class Child < Parent
  def do_something(**)
    do_something_else(**)
  end
end
```

Ruby 还允许你使用 `**nil` 来显式表示该方法不接受任何关键字参数。否则，使用单星号的方法定义会将关键字参数作为哈希捕获。如果你不希望这种行为，`**nil` 会引发异常。

### Ruby 3.0 之前的关键字

我们通常不会在本书中提及已弃用或已移除的 Ruby 特性，但这种模式在旧版 Ruby 代码中极其常见。

在 Ruby 拥有真正的关键字参数之前，它使用了一种模拟关键字参数的语法。在位置参数之后传递给方法的任何任意键值对都会被自动打包并转换为一个 `Hash`。换句话说，你可以这样做：

```ruby
class SongList
  def search(field, options = {})
    # 实现
  end
end

Songlist.new.search(:titles, genre: "jazz", duration_less_than: 270)
```

在这里，`genre` 和 `duration_less_than` 参数会被打包在一起，放入方法的最后一个参数中。在本例中，即 `options`（默认的空哈希是为了在未传递额外参数时使用）。然后由方法负责确定哈希中的键值对列表是否有效。

Ruby 在 2.0 版本中添加了真正的关键字参数，真正的关键字参数和哈希参数在 Ruby 3.0 之前一直尴尬地共存，直到 Ruby 3.0 移除了任意哈希参数，完全用关键字参数和双星号替代。

### 方法与块参数

正如我们在块与枚举中讨论的，当调用一个方法时，它可能与一个块关联。通常，你在方法内部使用 `yield` 来调用该块：

```ruby
def double(p1)
  yield(p1 * 2)
end

double(3) { |val| "I got #{val}" } # => "I got 6"
double("tom") { |val| "Then I got #{val}" } # => "Then I got tomtom"
```

但是，如果方法定义列表中的最后一个参数以 `&` 为前缀，那么任何关联的块都会被转换为一个 `Proc` 对象，并且该对象会被赋值给该参数。这允许你存储该块以供后续使用。

[tut_methods/tax_calculator.rb](http://media.pragprog.com/titles/ruby5/code/tut_methods/tax_calculator.rb)

```ruby
class TaxCalculator
  def initialize(name, &block)
    @name, @block = name, block
  end

  def get_tax(amount)
    "#{@name} on #{amount} = #{@block.call(amount)}"
  end
end

tc = TaxCalculator.new("Sales tax") { |amt| amt * 0.075 }

tc.get_tax(100) # => "Sales tax on 100 = 7.5"
tc.get_tax(250) # => "Sales tax on 250 = 18.75"
```

如果你只是打算传递块参数，而不打算给它命名，你可以只使用一个裸 `&` 字符。

```ruby
class Child < Parent
  def do_something(&)
    do_something_else(&)
  end
end
```

结合所有这些机制，如果你想将一个方法的所有参数传递给另一个方法，那么 `def(*args, **kwargs, &block)` 是一种笨拙的方式来收集所有参数。Ruby 有一种更简单的方式：

```ruby
class Thing
  def do_something(...)
    do_something_else(...)
  end
end
```

三点语法是一种匿名方式，用于将一个方法的所有参数传递给另一个不同的方法。

## 调用方法

你可以通过可选地指定接收者、给出方法名称，以及可选地传递一些参数和一个可选的块来调用一个方法。下面的代码片段展示了我们如何调用一个带有接收者、一个位置参数、一个关键字参数和一个块的方法：

```ruby
connection.download_mp3("jitterbug", speed: :slow) { |p| show_progress(p) }
```

在这个例子中，对象 `connection` 是接收者，`download_mp3` 是方法名，字符串 `"jitterbug"` 是位置参数，键值对 `speed: :slow` 是一个关键字参数，花括号之间的代码是关联的块参数。当方法被调用时，Ruby 会在该对象中调用该方法，并且在该方法内部，`self` 被设置为该接收者对象。对于类和模块方法，接收者将是类或模块对象。

```ruby
File.size("testfile") # => 66
Math.sin(Math::PI/4) # => 0.7071067811865475
```

Ruby 允许你省略接收者，在这种情况下，默认的接收者是 `self`，即当前对象。在这个例子中，`write_on` 中的所有方法都以当前对象作为隐式接收者被调用。

```ruby
class InvoiceWriter
  def initialize(order)
    @order = order
  end

  def write_on(output)
    # 在当前对象上调用，因为没有接收者
    write_header_on(output)
    write_body_on(output)
    write_totals_on(output)
  end

  def write_header_on(output)
    # ...
  end

  def write_body_on(output)
    # ...
  end

  def write_totals_on(output)
    # ...
  end
end
```



这种默认机制正是 Ruby 处理私有方法的方式。私有方法不能通过除`self`以外的接收者调用，因此它们必须是当前对象中可用的方法。在前面的例子中，我们可能希望将辅助方法设为私有，因为它们不应该从`InvoiceWriter`类外部被调用：

```ruby
class InvoiceWriter
  def initialize(order)
    @order = order
  end

  def write_on(output)
    write_header_on(output)
    write_body_on(output)
    write_totals_on(output)
  end

  private def write_header_on(output)
    # ...
  end

  private def write_body_on(output)
    # ...
  end

  private def write_totals_on(output)
    # ...
  end
end
```

如果方法名以`=`结尾，并且仅当方法名以`=`结尾时，Ruby 允许你将该方法作为赋值语句的左侧来调用。Ruby 允许你在方法名的其余部分和结尾的`=`之间放置空格。本例中的最后两行是等效的：

```ruby
class Person
  def name=(new_name)
    @name = new_name
  end
end

p = Person.new
p.name = "Brandi Carlile"
p.name=("Elton John")
```

这种在赋值左侧使用方法的方式，会导致局部变量赋值和方法调用之间存在潜在的歧义：

```ruby
class Person
  def name=(new_name)
    @name = new_name
  end

  def change_things(new_name, address)
    name = new_name
  end
end
```

在这个例子中，`name = new_name`这一行是创建一个名为`name`的局部变量并将`new_name`赋值给它，还是使用隐式接收者语法以`new_name`为参数调用`self.name=`方法，存在潜在的歧义。

Ruby 以一致的方式处理这个潜在问题，并且总是倾向于创建局部变量。当在赋值左侧调用方法时，你必须显式指定接收者。在这种情况下，高亮显示的行必须改为`self.name = new_name`。不这样做可能会导致一些难以追踪的错误。（问问我们是怎么知道的。）

### 向方法传递参数

任何参数都跟在方法名后面。如果不存在歧义，你可以在调用方法时省略参数列表周围的圆括号。Ruby 文档有时将不带圆括号的方法调用描述为命令。正如你所见，看起来像命令或宏的方法调用（如`puts`）通常不带圆括号编写。许多 Ruby 工具（如 RSpec）会省略圆括号，以使其领域特定语言的流程更自然。

但是，除了最简单的情况，我们不建议省略圆括号——一些微妙的问题可能会让你措手不及。特别是，你必须在作为另一个方法调用参数的方法调用上使用圆括号（除非它是最后一个参数）。我们的规则很简单：如果有任何疑问，就使用圆括号。

```ruby
# 假设 obj 中有一个合适的值：
a = obj.hash # 等同于
a = obj.hash() # 这个。

obj.some_method "Arg1", arg2, arg3 # 等同于
obj.some_method("Arg1", arg2, arg3) # 带圆括号的版本。
```

位置参数根据其位置传递给方法，而关键字参数则根据关键字传递，并且可以按任意顺序列出：

```ruby
def method_with_keywords(city:, state:, zip:)
  "I live in #{city}, #{state} #{zip}"
end

puts method_with_keywords(city: "Chicago", state: "IL", zip: "60606")
puts method_with_keywords(zip: "02134", city: "Boston", state: "MA")
```

输出：

```
I live in Chicago, IL 60606
I live in Boston, MA 02134
```

### 方法返回值

你调用的每个方法都会返回一个值（尽管没有规则说你必须使用这个值）。方法的值是该方法执行的最后一个表达式的值：

```ruby
def method_one
  "one"
end

method_one # => "one"

def method_two(arg)
  case
  when arg > 0 then "positive"
  when arg < 0 then "negative"
  else
    "zero"
  end
end

method_two(23) # => "positive"
method_two(0) # => "zero"
```

Ruby 有一个`return`语句，它会从当前执行的方法中退出。`return`的值是其参数的值。一种地道的 Ruby 实践是在方法的最后一个表达式中省略`return`，因为它是多余的，正如前面两个例子所示。

下一个例子使用`return`从方法内部的循环中退出：

```ruby
def method_three
  100.times do |num|
    square = num * num
    return num, square if square > 1000
  end
end

method_three # => [32, 1024]
```

如这个例子所示，如果你给`return`多个参数，方法会将它们作为数组返回。你可以使用并行赋值来收集这个返回值：

```ruby
num, square = method_three
num # => 32
square # => 1024
```

### Splat! 在方法调用中展开集合

我们已经看到，如果在方法参数名前加上星号，方法调用中的多个参数将作为数组传递。嗯，同样的事情反过来也适用。

当你调用一个方法时，你可以将任何集合、可枚举对象或实现了`to_a`的对象转换为其组成元素，并将这些元素作为单独的参数传递给方法。通过在数组参数前加上星号来实现这一点：

```ruby
def five(a, b, c, d, e)
  "I was passed #{a} #{b} #{c} #{d} #{e}"
end

five(1, 2, 3, 4, 5 ) # => "I was passed 1 2 3 4 5"
five(1, 2, 3, *['a', 'b']) # => "I was passed 1 2 3 a b"
five(*['a', 'b'], 1, 2, 3) # => "I was passed a b 1 2 3"
five(*(10..14)) # => "I was passed 10 11 12 13 14"
five(*[1,2], 3, *(4..5)) # => "I was passed 1 2 3 4 5"
```

Splat 参数可以出现在参数列表中的任何位置，并且你可以混合使用 splat 参数和常规参数。

类似地，你可以通过在参数前加上双星号，将哈希或任何实现了`to_h`的对象展开为关键字参数：

```ruby
def method_with_keywords(city:, state:, zip:)
  "I live in #{city}, #{state} #{zip}"
end

data = {city: "Chicago", state: "IL", zip: "60606"}
puts method_with_keywords(**data)
```

输出：

```
I live in Chicago, IL 60606
```

如果关键字的名称与本地上下文中变量的名称相同，你也可以使用快捷访问语法，类似于我们在哈希中看到的哈希快捷方式。

```ruby
def method_with_keywords(city:, state:, zip:)
  "I live in #{city}, #{state} #{zip}"
end

city = "Chicago"
state = "IL"
zip = "60606"
```



### 传递块参数

之前我们看到，参数列表中的 `&` 如何将块参数转换为 `Proc` 对象。你也可以反向操作：传递一个 `Proc` 对象，或任何实现了 `to_proc` 方法的对象，并在其前面加上 `&`，将其转换为块参数。

使用实现了 `to_proc` 的对象的一个常见例子是 `Symbol`。以下两行代码的行为完全相同：

```ruby
["a", "b", "c"].map { |s| s.upcase } # => ["A", "B", "C"]
```

```ruby
["a", "b", "c"].map(&:upcase) # => ["A", "B", "C"]
```

之所以能这样工作，是因为 `Symbol` 类实现了 `to_proc` 方法，该方法返回一个 `Proc` 对象，其含义是“接受传递给此 proc 的参数，并调用名称与此符号匹配的方法”。返回的 `Proc` 对象被用作块参数，其行为与第一行中的显式块相同。你经常会看到这种语法作为接受简单块（如 `map` 或 `sort_by`）的方法的快捷方式。

我们已经看到如何将块与方法调用关联起来：

```ruby
collection.each do |member|
  # ...
end
```

通常，这完全足够了——你以与在 `if` 或 `while` 语句后放置代码块相同的方式，将一个固定的代码块与一个方法关联起来。

但有时你希望更灵活一些。在这个例子中，我们正在教授数学技能。学生可能会要求一个 n 加法表或一个 n 乘法表。如果学生要求一个 2 的乘法表，我们将输出 2, 4, 6, 8，依此类推。（此代码未检查输入错误。）

```ruby
print "(t)imes or (p)lus: "
operator = gets
print "number: "
number = Integer(gets)

if operator.start_with?("t")
  puts((1..10).collect { |n| n*number }.join(", "))
else
  puts((1..10).collect { |n| n+number }.join(", "))
end
```

*输出：*

```
(t)imes or (p)lus: t
number: 2
2, 4, 6, 8, 10, 12, 14, 16, 18, 20
```

这可以工作，但代码很丑陋，`if` 语句的每个分支中都有几乎相同的代码。如果我们能提取出执行计算的块就好了：

```ruby
print "(t)imes or (p)lus: "
operator = gets
print "number: "
number = Integer(gets)
if operator.start_with?("t")
  calc = -> (n) { n * number }
else
  calc = -> (n) { n + number }
end
puts((1..10).map(&calc).join(", "))
```

*输出：*

```
(t)imes or (p)lus: t
number: 2
2, 4, 6, 8, 10, 12, 14, 16, 18, 20
```

在这个版本中，我们将正确的块赋值给一个名为 `calc` 的变量，然后在高亮行中，我们将 `calc` 传递给标准方法 `map`，并在其前面加上 `&`（`&calc`）。

如果方法的最后一个参数前面有一个 `&`，Ruby 会调用该对象的 `to_proc`。它会将其从参数列表中移除，将 `Proc` 对象转换为一个块，并将其与该方法关联。在这个例子中，该对象已经是一个 `Proc`，这意味着 `map` 被调用时，lambda 作为其块参数，并使用该块来转换方法接收者的元素。

还有一种更简短的写法。Ruby 对象有一个名为 `method` 的方法，它接受一个符号并返回对象的同名方法。我们可以使用符号所具有的相同的 `to_proc` 特性：

```ruby
print "(t)imes or (p)lus: "
operator = gets
print "number: "
number = Integer(gets)
method = number.method(operator.start_with?("t") ? :* : :+)
puts((1..10).map(&method).join(", "))
```

*输出：*

```
(t)imes or (p)lus: t
number: 2
2, 4, 6, 8, 10, 12, 14, 16, 18, 20
```

在这个例子中，我们使用 `method` 根据输入获取名为 `:+` 或 `:*` 的方法，并利用 `&` 的 `to_proc` 能力创建一个调用该方法的 proc。

## 下一步

一个编写良好的 Ruby 程序通常包含许多方法，每个方法都很小，因此值得熟悉定义和使用方法时可用的选项。在某个时候，你可能需要阅读第 25 章，语言参考：对象与类，以确切了解当方法调用中同时存在默认参数和可变参数时，参数如何映射到方法的形式参数。

既然我们有了方法，就需要讨论不同的类如何共享由其方法定义的功能，因此是时候讨论继承和模块了。

版权所有 © 2024, The Pragmatic Bookshelf.

# 第 6 章

共享功能：继承、模块和混入

良好软件设计的原则之一是消除不必要的重复。我们努力确保应用程序中的每个概念在代码中只表达一次。为什么？因为世界在变化。当你使应用程序适应每一次变化时，你希望知道你只更改了需要更改的代码。如果每个现实世界的概念都在代码中的单一点实现，这将变得容易得多。

我们已经看到类如何帮助减少重复。类中的所有方法都自动对该类的实例可用。但我们希望进行其他更通用的共享类型。也许我们正在处理一个运送货物的应用程序。有多种形式的运输方式可用，但所有形式都共享一些基本功能，例如重量计算。我们不想在每种运输方式的实现中重复实现此功能的代码。

或者，也许我们有一个更通用的功能，我们希望注入到许多不同的类中。例如，在线商店可能需要为购物车、订单、报价等计算销售税的能力。同样，我们不想在每个地方重复销售税代码。

在本章中，我们将研究 Ruby 中用于此类共享的两种不同但相关的机制。第一种是类级继承，在面向对象语言中很常见。然后我们将研究混入，这是一种通常优于继承的技术。最后，我们将讨论何时使用每种机制。

## 继承与消息

在前面的章节中，我们看到当 `puts` 方法需要将对象转换为字符串时，它会调用该对象的 `to_s` 方法。但我们也编写了自己的类，这些类没有显式实现 `to_s`。尽管如此，当我们对这些类的实例调用 `to_s` 时，它们仍然能成功响应。这之所以能工作，与继承以及 Ruby 如何使用它来确定向对象发送消息时运行哪个方法有关。

继承允许你创建一个作为另一个类特化的类。这个特化的类称为原始类的子类，而原始类是子类的超类。人们也称这种关系为子类和父类。

子类化的基本机制是子类继承其父类的所有功能。父类的所有实例方法都可用于子类的实例。

让我们看一个最小的例子，然后在此基础上构建。这是一个父类及其继承的子类的定义：

```ruby
class Parent
  def say_hello
    puts "Hello from #{self}"
  end
end

p = Parent.new
p.say_hello

class Child < Parent
end

c = Child.new
c.say_hello
```

*输出：*




| ​  | 来自 #<Parent:0x0000000100937780> 的问候 |

| ​  | 来自 #<Child:0x0000000100936f60> 的问候 |

父类定义了一个实例方法 `say_hello`。我们通过创建该类的一个新实例来调用该方法，将该实例的引用存储在变量 `p` 中，然后使用点语法 `p.say_hello`。

接着，我们使用 `class Child < Parent` 创建一个子类。`<` 符号表示我们正在创建右侧类的子类。使用小于号是为了表明子类应该是父类的特化。

请注意，子类没有定义任何方法，但当我们创建它的一个实例时，可以调用 `say_hello`。这是因为子类继承了其父类的所有方法。还要注意，当我们输出 `self`（当前对象）的值时，它显示我们处于 `Child` 类的一个实例中，即使我们运行的方法是在父类中定义的。

超类方法返回特定类的父类：

| ​  | ​**class**​ `Parent` |

| ​  | ​**end**​ |

| ​  |  |

| ​  | ​**class**​ `Child` < `Parent` |

| ​  | ​**end**​ |

| ​  |  |

| ​  | `Child`.​**superclass**​ ​*# => Parent*​ |

但 `Parent` 的超类是什么？

| ​  | ​**class**​ `Parent` |

| ​  | ​**end**​ |

| ​  | `Parent`.​**superclass**​ ​*# => Object*​ |

如果在定义类时没有显式指定超类，Ruby 会自动使用内置类 `Object` 作为该类的父类。让我们进一步探索：

| ​  | `Object`.​**superclass**​ ​*# => BasicObject*​ |

`BasicObject` 类是一个非常、非常基础的对象，用于某些元编程场景，充当一块空白画布。它的父类是什么？

| ​  | `BasicObject`.​**superclass**​ ​*# => nil*​ |

所以，我们终于到达了终点。`BasicObject` 是我们类层次结构的根类。对于任何 Ruby 应用程序中的任何类，你都可以询问它的超类，然后是该类的超类，依此类推，最终都会回到 `BasicObject`。

我们已经看到，如果你在 `Child` 类的一个实例中调用一个方法，而该方法不在 `Child` 的类定义中，Ruby 会在父类中查找。它查找得更深，因为如果该方法没有在父类中定义，Ruby 会继续在父类的父类、父类的父类的父类中查找，如此类推，遍历祖先链直到没有更多类。Ruby 中的方法查找实际上稍微复杂一些，我们将在 ​*方法查找*​ 中详细讨论。

这就解释了我们最初关于 `to_s` 的问题。我们可以弄清楚为什么 `to_s` 几乎在每个 Ruby 对象中都可用。事实证明，`to_s` 是在 `Object` 类中定义的。因为 `Object` 是除 `BasicObject` 外每个 Ruby 类的祖先，所以每个 Ruby 类的实例都有一个定义的 `to_s` 方法：

| ​  | ​**class**​ `Person` |

| ​  | ​**def**​ ​**initialize**​(name) |

| ​  | @name = name |

| ​  | ​**end**​ |

| ​  | ​**end**​ |

| ​  |  |

| ​  | `p` = `Person`.​**new**​(​*"Michael"*​) |

| ​  | puts `p` |

*输出：*

| ​  | #<Person:0x0000000100e781b8> |

我们在上一章看到，我们可以重写 `to_s` 方法：

| ​  | ​**class**​ `Person` |

| ​  | ​**def**​ ​**initialize**​(name) |

| ​  | @name = name |

| ​  | ​**end**​ |

| ​  |  |

| ​  | ​**def**​ ​**to_s**​ |

| ​  | ​*"Person named* ​​*#{*​@name​*}*​​*"*​ |

| ​  | ​**end**​ |

| ​  | ​**end**​ |

| ​  |  |

| ​  | `p` = `Person`.​**new**​(​*"Michael"*​) |

| ​  | puts `p` |

*输出：*

| ​  | Person named Michael |

掌握了子类化的知识，我们现在知道这段代码没有什么特别之处。`puts` 方法对其参数调用 `to_s`。在这个例子中，参数是一个 `Person` 对象。因为 `Person` 类定义了一个 `to_s` 方法，所以该方法被调用。如果它没有定义 `to_s` 方法，那么 Ruby 会在 `Person` 的父类 `Object` 中查找（并找到）`to_s`。

使用子类化为标准库或框架类添加特定于应用程序的行为是很常见的。如果你使用过 Ruby on Rails，^([[15]](#f_0054.xhtml_FOOTNOTE-15)) 你在编写自己的控制器类时，会子类化 `ActionController::Base`。你的控制器获得了基础控制器的所有行为，并为各个用户操作添加了自己的特定处理程序。

让我们看一个继承可以为我们节省大量重复工作的例子。想象你正在开发一个任务跟踪应用程序。一个任务可能处于几种状态之一——它可能已完成，可能已开始但未完成，或者可能已定义但未开始。可能还有其他状态，但仅这三个就足以说明问题。

如果你正在编写与该系统中的任务交互的代码，你很可能需要在代码中考虑任务的状态。换句话说，你可能永远在编写这样的代码：

| ​  | ​**def**​ ​**chatty_string**​(task) |

| ​  | ​**case**​ task.​**status**​ |

| ​  | ​**when**​ ​*"done"*​ ​**then**​ ​*"I'm done"*​ |

| ​  | ​**when**​ ​*"started"*​ ​**then**​ ​*"I'm not done"*​ |

| ​  | ​**when**​ ​*"unstarted"*​ ​**then**​ ​*"I haven't even started"*​ |

| ​  | ​**end**​ |

| ​  | ​**end**​ |

你将不断地根据任务的状态进行切换。这是一种重复的形式。如果状态列表发生变化，每一个这样的 `if` 语句或 `case` 语句都需要更新。因此，似乎值得尝试减少我们使用该切换逻辑的次数。

我们可以使用继承来创建一个状态类的层次结构，然后只做一次切换逻辑：

[tut_modules/status.rb](http://media.pragprog.com/titles/ruby5/code/tut_modules/status.rb)

| ​  | ​**class**​ `Status` |

| ​  | ​**def**​ self.​**for**​(status_string) |

| ​  | ​**case**​ status_string |

| ​  | ​**when**​ ​*"done"*​ ​**then**​ `DoneStatus`.​**new**​ |

| ​  | ​**when**​ ​*"started"*​ ​**then**​ `StartedStatus`.​**new**​ |

| ​  | ​**when**​ ​*"defined"*​ ​**then**​ `DefinedStatus`.​**new**​ |

| ​  | ​**end**​ |

| ​  | ​**end**​ |

| ​  |  |

| ​  | ​**def**​ ​**done?**​ = ​**false**​ |

| ​  |  |

| ​  | ​**def**​ ​**chatty_string**​ = ​**raise**​ `NotImplementedError` |

| ​  | ​**end**​ |

| ​  |  |

| ​  | ​**class**​ `DoneStatus` < `Status` |

| ​  | ​**def**​ ​**to_s**​ = ​*"done"*​ |

| ​  |  |

| ​  | ​**def**​ ​**done?**​ = ​**true**​ |

| ​  |  |

| ​  | ​**def**​ ​**chatty_string**​ = ​*"I'm done"*​ |

| ​  | ​**end**​ |

| ​  | ​**class**​ `StartedStatus` < `Status` |

| ​  | ​**def**​ ​**to_s**​ = ​*"started"*​ |

| ​  |  |

| ​  | ​**def**​ ​**chatty_string**​ = ​*"I'm not done"*​ |

| ​  | ​**end**​ |

| ​  |  |

| ​  | ​**class**​ `DefinedStatus` < `Status` |

| ​  | ​**def**​ ​**to_s**​ = ​*"defined"*​ |

| ​  |  |

| ​  | ​**def**​ ​**chatty_string**​ = ​*"I'm not even started"*​ |

| ​  | ​**end**​ |

现在，如果我们想获取那个特定的 `chatty_string`，而不是必须显式地进行 `case` 表达式，我们可以这样写：

| ​  | `Status`.​**for**​(task.​**status**​).​**chatty_string**​ |

`case` 逻辑现在隐藏在幕后，在我们的 `Status.for` 方法中。一旦我们调用它，我们就知道我们拥有的是什么类型的状态，每种状态都知道自己的行为，所以我们可以直接在状态上调用 `chatty_string`。更重要的是，一旦我们调用了 `Status.for`，我们就不需要再有那个 `case` 逻辑了；我们已经消除了潜在的重复。

`done?` 方法在父类中被定义为 `false`，这对 `StartedStatus` 和 `DefinedStatus` 类来说没问题，但对 `DoneStatus` 类来说是不正确的，因此该类将 `done?` 重写为正确的值——`true`。`chatty_string` 方法没有默认值，所以如果它以某种方式被调用，父类会抛出一个异常。这是一个信号，表明所有子类都必须定义此方法。




这是使用子类化时常见的一个惯用法。父类假定自己会被子类化，并调用一个它期望子类实现的方法。父类承担了主要的处理工作，但也会调用子类中实际的钩子方法来添加应用级功能。正如我们将在本章末尾看到的，仅仅因为这种惯用法很常见，并不总是意味着它是一个好的设计。

相反，让我们来看看混入（mixins），这是在 Ruby 代码中共享功能的另一种方式。但是，在我们探讨混入之前，我们需要先熟悉 Ruby 模块。

在 Ruby 中，模块可以做类能做的一切，除了创建实例。事实证明，即使不创建实例，将相关的方法和数据分组在一起仍然很有用。让我们来探索一下如何实现。

## 模块

模块是一种将方法、类和常量分组在一起的方式。模块为你提供了两个主要好处：

*   模块提供了一个命名空间，可以防止名称冲突。

*   模块可以被包含在其他类中，这种机制被称为混入。

### 命名空间

随着你开始编写更大的 Ruby 程序，你会发现自己正在生成可重用的代码块——适用于许多不同上下文的相关例程库。你会希望将这些代码分解成单独的文件，以便内容可以在不同的 Ruby 程序之间共享。

通常，这些代码会被组织成类，所以你可能会将每个类放入一个文件中。但有时你想将一些不自然形成类的东西分组在一起——例如，你想分组的方法可能是一些不管理自身状态的实用方法。

一种初步的方法可能是将所有这些东西放入一个文件中，然后简单地将该文件加载到任何需要它的程序中。这就是 C 语言的工作方式。但这种方法存在一个潜在的问题——名称冲突。举一个虽然刻意但能说明问题的例子，假设你编写了一组三角函数，`sin`、`cos` 等等。你把它们全部塞进一个文件 `trig.rb` 中，供后人使用。与此同时，另一个开发者正在开发一个角色扮演游戏，其中的角色可能选择善良或邪恶，她编写了一组自己的有用例程，包括 `be_good` 和 `sin`，并将它们放入一个名为 `morality.rb` 的文件中。现在你想为这个游戏添加一些物理计算，因此你需要将 `trig.rb` 和 `morality.rb` 都加载到你的程序中。但两者都定义了一个名为 `sin` 的方法。这可不妙。

答案就是模块机制。模块定义了一个命名空间，一个沙盒，你的方法和常量可以在其中运行，而不必担心被其他方法和常量干扰。三角函数可以放入一个模块中：

```ruby
# tut_modules/trig.rb
module Trig
  PI = 3.141592654

  def self.sin(x)
    # ..
  end

  def self.cos(x)
    # ..
  end
end
```

而“道德”上的善恶方法可以放入另一个模块：

```ruby
# tut_modules/morals.rb
module Morals
  VERY_BAD = 0
  BAD = 1

  def self.sin(badness)
    # ...
  end
end
```

模块名称类似于类名，两者都是首字母大写的全局常量。它们的方法定义看起来也很相似：模块方法的定义方式与类方法相同，使用 `def self.method_name` 语法。

如果第三个程序想使用这些模块，它可以简单地加载这两个文件（使用 Ruby 的 `require` 或 `require_relative` 方法）。为了明确无误地引用名称 `sin`，我们的代码可以使用包含我们想要实现的模块名称来限定该名称：

```ruby
# tut_modules/pin_head.rb
require_relative "trig"
require_relative "morals"

y = Trig.sin(Trig::PI / 4)
wrongdoing = Morals.sin(Morals::VERY_BAD)
```

与类方法一样，你通过在模块名称后跟一个点来调用模块方法。因此，一个方法现在可以作为 `Trig.sin` 访问，另一个是 `Morals.sin`，名称不再冲突。模块常量使用模块名称后跟两个冒号来引用，这被称为作用域解析运算符，所以在本例中，是 `Trig::PI` 和 `Morals::VERY_BAD`。

### 混入

模块还有另一个绝妙的用途。它们可以提供一种替代继承的方式来扩展类。这种机制有时被称为混入。混入使得实现类似于其他语言中的多重继承成为可能。

在上一节的例子中，我们定义了模块方法，即名称以 `self` 为前缀的方法。如果这让你想到了类方法，那么你的下一个想法很可能是“如果我在模块内定义实例方法会发生什么？”问得好。模块不能有实例，因为模块不是类。但你可以在类定义中包含一个模块。当这种情况发生时，模块的所有实例方法突然也可以作为该类的实例方法使用。它们被混入了。实际上，对于方法查找，混入的模块实际上充当了超类的角色。

```ruby
# tut_modules/who_am_i.rb
module Debug
  def who_am_i?
    "#{self.class.name} (id: #{self.object_id}): #{self.name}"
  end
end

class Phonograph
  include Debug

  attr_reader :name

  def initialize(name)
    @name = name
  end
  # ...
end

class EightTrack
  include Debug

  attr_reader :name

  def initialize(name)
    @name = name
  end
  # ...
end

phonograph = Phonograph.new("West End Blues")
eight_track = EightTrack.new("Surrealistic Pillow")

phonograph.who_am_i? # => "Phonograph (id: 60): West End Blues"
eight_track.who_am_i? # => "EightTrack (id: 80): Surrealistic Pillow"
```

通过包含 `Debug` 模块，`Phonograph` 和 `EightTrack` 类都获得了对 `who_am_i?` 实例方法的访问权限。

在继续之前，关于 `include` 语句，我们要说明几点。

首先，尽管 `include` 看起来像一个语句，但它实际上是 `Module` 类的一个方法。`include` 方法与文件无关。Ruby 的 `include` 方法只是对模块的一个引用。如果该模块在单独的文件中，你必须在使用 `include` 之前使用 `require` 或 `require_relative` 将该文件拖入。`require` 调用是在文件级别，将模块作为整体加载到 Ruby 应用程序中。`include` 调用是在类级别，将模块的行为添加到包含它的类中。

其次，Ruby 的 `include` 不会将模块的实例方法复制粘贴到类中。相反，它建立了一个从类到被包含模块的引用。如果多个类包含该模块，它们都将指向同一个东西。如果你更改了模块中方法的定义，即使在程序运行时，所有包含该模块的类都将表现出新的行为。当然，我们这里只讨论方法。实例变量对于每个对象总是不同的。



混入（Mixin）为你提供了一种极佳的可控方式，为类添加功能。但其真正的威力在于，混入中的代码可以对使用它的类中的代码做出假设，并与之交互。

Ruby 在标准库中广泛使用了混入行为。我们之前看到的许多对所有对象都可用的行为，实际上是在一个名为 `Kernel` 的模块中定义的，该模块被包含在 `Object` 中，因此也存在于所有对象中。像 `puts`、`p`、`lambda`、`proc` 等许多方法，都是通过混入行为添加到对象中的。

标准 Ruby 模块 `Comparable` 是混入的另一个绝佳示例，但它对使用它的类做出了假设。将 `Comparable` 作为混入包含进来，会为类添加比较运算符（`<`、`<=`、`==`、`>=` 和 `>`）以及 `between?` 方法。为了使这些方法能够工作，`Comparable` 假设任何使用它的类都定义了 `<=>` 方法，也称为“太空船运算符”。太空船运算符比较两个值，并根据第一个值是小于、等于还是大于第二个值，分别返回 `-1`、`0` 或 `+1`。作为类的编写者，你可以定义一个方法 `<=>`；包含 `Comparable`；然后免费获得六个比较函数。

让我们以一个 `Person` 类为例。我们将使人们基于他们的名字进行比较：

[tut_modules/comparable.rb](http://media.pragprog.com/titles/ruby5/code/tut_modules/comparable.rb)

```ruby
class Person
  include Comparable
  attr_reader :name

  def initialize(name)
    @name = name
  end

  def to_s
    @name.to_s
  end

  def <=>(other)
    name <=> other.name
  end
end

p1 = Person.new("Matz")
p2 = Person.new("Guido")
p3 = Person.new("Larry")

if p1 > p2
  puts "#{p1.name}'s name > #{p2.name}'s name"
end

puts "Sorted list:"
puts [p1, p2, p3].sort
```

*输出：*

```
Matz's name > Guido's name
Sorted list:
Guido
Larry
Matz
```

我们在 `Person` 类中包含了 `Comparable`，然后定义了一个 `<=>` 方法。之后我们就能执行比较（例如 `p1 > p2`），甚至对 `Person` 对象的数组进行排序。

## 继承与混入

一些面向对象的语言（如 C++ 或 Python）支持多重继承，即一个类可以有多个直接父类，从每个父类继承功能。虽然强大，但这种技术可能很危险，因为继承层次结构可能变得模糊不清。

其他语言，如 Java、JavaScript 和 C#，支持单继承。这里，一个类只能有一个直接父类。虽然更清晰（且更容易实现），但单继承也有缺点——在现实世界中，对象通常从多个来源继承属性（例如，一个球既是弹跳的东西，也是球形的东西）。

Ruby 提供了一个有趣而强大的折衷方案，既给你单继承的简洁性，又给你多重继承的强大功能。一个 Ruby 类只有一个直接父类，所以 Ruby 是一种单继承语言。但是 Ruby 类可以包含任意数量的混入的功能（混入就像一个部分类定义）。这提供了一种受控的、类似多重继承的能力，同时具有清晰的继承层次结构和方法查找路径。

Ruby 提供了两种混合模块行为的机制，它们与 `include` 相关，但以不同的方式组合模块和类。`include` 的行为是将模块的方法作为实例方法添加到包含该模块的类中，并且在查找方法时，会在检查类本身之后再查找这些模块方法。

Ruby 还提供了 `extend` 方法。`extend` 的行为是将方法直接添加到 `extend` 的接收者，而不是作为类的实例方法。在最常用的用法中，`extend` 的效果是将模块方法作为类方法添加：

[tut_modules/extend.rb](http://media.pragprog.com/titles/ruby5/code/tut_modules/extend.rb)

```ruby
module ExtendedNew
  def new_from_string(string, delimiter = ",")
    new(*string.split(delimiter))
  end
end

class Person
  extend ExtendedNew

  def initialize(first_name, last_name)
    @first_name = first_name
    @last_name = last_name
  end

  def full_name = "#{@first_name} #{@last_name}"
end

superman = Person.new_from_string("Clark,Kent")
batman = Person.new_from_string("Bruce|Wayne", "|")
puts superman.full_name
puts batman.full_name
```

*输出：*

```
Clark Kent
Bruce Wayne
```

在这个例子中，`ExtendedNew` 模块被扩展到 `Person` 类中，因此 `Person.new_from_string` 可用。

Ruby 还提供了 `prepend`。`prepend` 的行为与 `include` 相同，只是被 prepend 的模块中的方法会在类中同名方法之前执行。通常，被 prepend 的模块中的方法会调用 `super`，这样类中的方法也会被调用。prepend 常用于向类添加日志记录或其他后勤信息。

### 迭代器与 Enumerable 模块

Ruby 集合类（`Array`、`Hash` 等）支持大量操作，可以对集合执行各种操作：遍历它、排序它等等。你可能会想，“哎呀，如果我的类也能支持所有这些超棒的功能就好了！”

嗯，你的类可以支持所有这些超棒的功能，这要归功于混入和 `Enumerable` 模块的魔力。你所要做的就是编写一个名为 `each` 的迭代器，它依次返回集合中的元素。混入 `Enumerable`，突然间你的类就支持 `map`、`include?` 和 `find_all?` 等方法了。如果你集合中的对象使用太空船运算符 `<=>` 方法实现了有意义的排序语义，你还将获得 `min`、`max` 和 `sort` 等方法。

### 组合模块

`Enumerable` 是 Ruby 标准库中的一个混入，它根据宿主类的 `each` 方法实现了一堆方法。`Enumerable` 定义的方法之一是 `reduce`，我们之前在 ​​ 中见过。此方法将一个函数或操作应用于集合中的前两个元素，然后将该操作应用于此计算的结果和第三个元素，依此类推，直到集合中的所有元素都被使用。

因为 `reduce` 是由 `Enumerable` 提供的，所以我们可以在任何包含 `Enumerable` 模块并定义了 `each` 方法的类中使用它。许多内置类都这样做。

```ruby
[1, 2, 3, 4, 5].reduce(:+) # => 15
("a".."m").reduce(:+) # => "abcdefghijklm"
```

我们也可以定义自己的类，混入 `Enumerable`，从而获得 `reduce` 支持：

[tut_modules/vowel_finder.rb](http://media.pragprog.com/titles/ruby5/code/tut_modules/vowel_finder.rb)

```ruby
class VowelFinder
  include Enumerable

  def initialize(string)
    @string = string
  end

  def each
    @string.scan(/[aeiou]/) do |vowel|
      yield vowel
    end
  end
end
```



[tut_modules/vowel_finder_eg.rb](http://media.pragprog.com/titles/ruby5/code/tut_modules/vowel_finder_eg.rb)

```ruby
require_relative "vowel_finder"

vf = VowelFinder.new("the quick brown fox jumped")
puts vf.reduce(:+)
```

*输出：*

```
euiooue
```

请注意，在这些示例中，我们在调用 `reduce` 时使用了相同的模式——我们用它来执行求和操作。当应用于数字时，它返回算术和；当应用于字符串时，它将它们连接起来。我们也可以使用模块来封装此功能：

[tut_modules/vowel_finder_sum.rb](http://media.pragprog.com/titles/ruby5/code/tut_modules/vowel_finder_sum.rb)

```ruby
require_relative "vowel_finder"

module Summable
  def sum
    reduce(:+)
  end
end

class Array
  include Summable
end

class Range
  include Summable
end

class VowelFinder
  include Summable
end

puts [1, 2, 3, 4, 5].sum
puts ("a".."m").sum

vf = VowelFinder.new("the quick brown fox jumped")
puts vf.sum
```

*输出：*

```
15
abcdefghijklm
euiooue
```

请注意，在 Ruby 中你不需要定义这个特定的例子，因为 `sum` 已经作为 `Enumerable` 模块的一部分被定义了。

### 混入中的实例变量

学习 Ruby 的人经常会问：“在用作混入的模块中，实例变量会发生什么？”

请记住 Ruby 中实例变量的工作方式：首次提及一个以 `@` 为前缀的变量会在当前对象 `self` 中创建该实例变量。

对于混入，这意味着你混入客户端类的模块可能会在客户端对象中创建实例变量，并且可能会使用 `attr_reader` 及其相关方法来为这些实例变量定义访问器。例如，以下示例中的 `Observable` 模块会向任何包含它的类添加一个实例变量 `@observer_list`：

[tut_modules/observer_impl.rb](http://media.pragprog.com/titles/ruby5/code/tut_modules/observer_impl.rb)

```ruby
module Observable
  def observers
    @observer_list ||= []
  end

  def add_observer(obj)
    observers << obj
  end

  def notify_observers
    observers.each { |o| o.update }
  end
end
```

但这种行为使我们面临风险。混入的实例变量可能与宿主类的实例变量或其他混入的实例变量发生冲突。接下来的示例展示了一个使用我们的 `Observable` 模块但不幸也使用了一个名为 `@observer_list` 的实例变量的类。在运行时，这个程序会以一些难以诊断的方式出错：

[tut_modules/observer_impl_eg.rb](http://media.pragprog.com/titles/ruby5/code/tut_modules/observer_impl_eg.rb)

```ruby
require_relative "observer_impl"

class TelescopeScheduler
  # 其他类可以注册以在日程更改时获得通知
  include Observable

  def initialize
    @observer_list = [] # 拥有望远镜使用时间的人
  end

  def add_viewer(viewer)
    @observer_list << viewer
  end

  # ...
end
```

在大多数情况下，混入模块不直接使用实例变量——它们使用访问器从客户端对象检索数据。但是，如果你需要创建一个必须拥有自己状态的混入，请确保实例变量具有唯一的名称，以将其与系统中的任何其他混入区分开来（也许可以使用模块名作为变量名的一部分）。或者，该模块可以使用一个模块级的哈希表，以当前对象 ID 为索引，来存储特定于实例的数据，而不使用 Ruby 实例变量：

[tut_modules/state_eg.rb](http://media.pragprog.com/titles/ruby5/code/tut_modules/state_eg.rb)

```ruby
module Test
  def self.states
    @states ||= {}
  end

  def state=(value)
    Test.states[object_id] = value
  end

  def state
    Test.states[object_id]
  end
end

class Client
  include Test
end

c1 = Client.new
c2 = Client.new
c1.state = "cat"
c2.state = "dog"
c1.state # => "cat"
c2.state # => "dog"
```

这种方法的一个缺点是，如果对象被删除，与该特定对象关联的数据不会自动删除。通常，需要自己状态的混入不是混入——它应该被编写为一个类。

### 方法查找

由于模块被混入，Ruby 的方法查找机制变得更加复杂。特别是，如果在一个类、该类的父类以及一个被包含到该类中的模块中都定义了同名的方法，会发生什么？

当调用一个方法时，Ruby 会查找该方法的定义。通常，这个搜索从接收者的类开始。如果在那里找到了该方法，很好！Ruby 执行该方法。如果没有找到，Ruby 会继续向上搜索树，查找已包含的模块和超类。

Ruby 查找实例方法的确切顺序如下：

1.  使用我们见过的 `def foo.bar` 或我们尚未讨论的 `class << foo` 语法专门添加到该实例的方法。
2.  使用 `prepend` 添加到接收者类的任何模块，最后添加的模块会首先被检查。
3.  实际在接收者类中定义的方法。
4.  使用 `include` 添加到接收者类的任何模块，最后添加的模块会首先被检查。
5.  如果此时仍未找到该方法，则从接收者类的超类开始，重新开始整个循环。

这个过程会持续进行，直到找到匹配项或到达继承结构的顶部且未找到匹配项。

可以通过调用 `ancestors` 方法（如 `String.ancestors`）来访问此查找路径中的整个类和模块列表。使用 `prepend` 添加的模块会显示在接收者之前，而超类和使用 `append` 添加的模块会显示在之后。

如果未找到匹配项，则会从接收者类重新尝试整个循环，这次是寻找一个名为 `method_missing` 的特殊方法。如果未找到处理该消息的 `method_missing`，则会抛出一个 `NameError`。

类或模块方法的查找路径略有不同：

*   通过 `def self.foo` 或 `class << self` 语法直接添加到类或模块的方法
*   通过 `extend` 添加到接收类或模块的模块中的方法

然后通过超类向上继续查找。

### 超类查找



当执行一个方法时，如果 Ruby 遇到关键字`super`，它会表现得好像调用了一个与当前执行方法同名的方法，但搜索起点会更靠后。具体来说，`super`的方法查找从当前执行方法所在位置的下一步开始。如果当前执行的方法是在类中定义的普通实例方法（在方法查找中描述的方法查找步骤的第 3 步），那么 Ruby 会从第 4 步开始查找，即包含的模块，然后查找超类。相反，如果该方法是在预包含模块中定义的（在方法查找中描述的步骤的第 1 步），那么 Ruby 会从第 2 步和第 3 步开始查找常规实例方法。

如果`super`没有参数列表，则会传递原始方法调用的相同方法参数（如果有的话）；如果指定了任何参数列表（即使是带空括号的空列表），则会传递这些参数。

方法查找的简短示例有点刻意，但我们还是来试一个：

[tut_modules/lookup.rb](http://media.pragprog.com/titles/ruby5/code/tut_modules/lookup.rb)

```ruby
module Log
  def execute
    puts "logging"
    super
  end
end

module Caller
  def execute
    puts "calling"
    super
  end
end

class Parent
  def execute
    puts "parenting"
  end
end

class Child < Parent
  prepend Log
  include Caller

  def execute
    puts "childing"
    super
  end
end

puts Child.new.execute
```

*输出：*

```
logging
childing
calling
parenting
```

当调用`execute`方法时，Ruby 首先查看预包含模块`Log`并在那里执行。该方法调用`super`，这会继续向上查找链，到达实际的`Child`类。该方法中的`super`会向上移动查找链到包含的模块`Caller`，而该方法中的`super`会向上移动查找链到`Parent`。

## 继承、混入与设计

继承和混入模块都允许你在一处编写代码，并在多个类中使用该代码。那么，何时使用哪种方式呢？

与大多数设计问题一样，答案是，嗯……这取决于具体情况。但多年来，开发者们提出了一些通用准则来帮助我们做出决定。

首先，让我们看看子类化。Ruby 中的类与类型的概念相关。说“cat”是一个字符串而`[1, 2]`是一个数组是很自然的。这也就意味着“cat”的类是`String`，而`[1, 2]`的类是`Array`。当我们创建自己的类时，可以将其视为向语言添加新类型。而当我们对内置类或自己的类进行子类化时，我们就是在创建一个子类型。

现在，关于类型理论已经进行了大量研究。其中更有用的概念之一是里氏替换原则。里氏替换原则指出，在任何使用父类对象的地方，都应该能够用子类对象来替代——子类应该遵守父类的契约。看待这种关系的另一种方式是：我们应该能够说子对象是父类的一种。我们习惯于用英语这样说：汽车是一种交通工具，猫是一种动物，等等。这意味着猫至少应该能够做到我们所说的一般动物能做的一切。

因此，当在设计应用程序时寻找子类化关系时，要留意这些“是一种”的关系。

但坏消息是，在现实世界中，并没有那么多真正的“是一种”关系。相反，事物之间更常见的是“有一个”或“使用一个”的关系。现实世界是通过组合构建的，而不是严格的层次结构。

过去，在编程时我们往往忽略了这一事实。当继承是共享代码的唯一可用方案时，很容易说出这样的话：“我的`Person`类是我的`DatabaseWrapper`类的一个子类。”（事实上，Ruby on Rails 框架就做出了这样的设计选择。）但一个人对象并不是一种数据库包装器对象。一个人对象使用数据库包装器来提供持久化服务。

这只是一个理论问题吗？不！继承代表了两个组件之间极其紧密的耦合。更改父类，你就有破坏子类的风险。但更糟糕的是，如果使用子类对象的代码依赖于这些对象也拥有在父类中定义的方法，那么所有这些代码也会中断。父类的实现会通过子类泄漏到代码的其余部分。对于一个规模适中的程序来说，这会成为变更的严重阻碍。

这就是为什么我们在设计中倾向于远离继承。相反，当我们看到“A 使用 B”或“A 有一个 B”的情况时，我们需要使用组合。我们持久化的`Person`对象不会子类化`DataWrapper`。相反，它会构造一个对数据库包装器对象的引用，并使用该对象引用来保存和恢复自身。

但这也会使代码变得混乱。这就是混入组合发挥作用的地方，因为我们可以这样写：

```ruby
class Person
  include Persistable
  # ...
end
```

而不是这样：

```ruby
class Person < DataWrapper
  # ...
end
```

如果你是面向对象编程的新手，这个讨论可能感觉遥远而抽象。但随着你开始编写越来越大的程序，我们敦促你思考这里讨论的问题。尝试将继承保留到有正当理由的时候。并尝试探索混入让你编写解耦、灵活代码的所有酷炫方式。

## 下一步

在本章中，我们探讨了使用 Ruby 模块将代码封装到命名空间中，以及通过使用`include`方法将模块混入类来共享代码。我们还讨论了模块包含如何影响方法查找，以及何时使用混入与继承。

既然我们已经了解了 Ruby 的一些类和对象结构，让我们来看看 Ruby 用于标准类型的一些类。

#### 脚注

[[15]](#f_0051.xhtml_FNPTR-15)

[`www.rubyonrails.org`](http://www.rubyonrails.org)

版权所有 © 2024, The Pragmatic Bookshelf.

# 第 7 章

基本类型：数字、字符串和范围

我们一直在使用数组、哈希和过程来实现程序，但我们还没有涵盖 Ruby 中最基本的类型：数字、字符串和范围。现在让我们花几页篇幅来介绍这些基本构建块。

## 数字

Ruby 支持整数、浮点数、有理数和复数。整数可以是任意长度（最大长度由系统上的可用内存决定），类型为`Integer`。

整数默认为十进制，但你可以使用前导符号作为可选的基数指示符来编写整数——`0`表示八进制，`0x`表示十六进制，`0b`表示二进制（`0d`表示十进制）——后跟相应基数的数字字符串。

数字字符串中的下划线字符会被忽略，你会看到它们在较大的数字中用作逗号的替代。

```ruby
123456 => 123456 # base 10
0d123456 => 123456 # base 10
123_456 => 123456 # underscore ignored
-543 => -543 # negative number
0xaabb => 43707 # hexadecimal
0377 => 255 # octal
-0b10_1010 => -42 # binary (negated)
123_456_789_123_456_789 => 123456789123456789
```



带有小数点和/或指数的数字字面量会被转换为对应于底层系统中双精度浮点数的 `Float`。你必须在小数点前后都放置数字——如果你将 `1.0e3` 写成 `1.e3`，Ruby 会尝试在对象 `1` 上调用方法 `e3`。

标准 Ruby 库包含 `BigDecimal` 类，这是 Ruby 的高精度十进制类。当你 `require "bigdecimal"` 时，除了类本身，`Kernel` 模块还会获得一个 `BigDecimal` 方法，用于将字符串或数字转换为 `BigDecimal` 实例。

```ruby
require "bigdecimal"

x = BigDecimal("3.14")
y = BigDecimal("4.13")
x + y # => 0.727e1
```

Ruby 包含对有理数和复数的支持。有理数是两个整数的比值——它们是分数——因此具有精确表示（不像浮点数）。复数表示复平面上的点。它们有两个组成部分：实部和虚部。

Ruby 为 `Rational` 和 `Complex` 数字都提供了字面量语法，但它可能不是你所期望的。先说有理数。如果你尝试直接表示一个分数，如 `3/4`，Ruby 会将其解释为整数除法并返回 `0`。要使该分数成为 Ruby 的 `Rational` 实例，你需要添加字母 `r`，如 `3/4r`。你也可以使用此语法将小数转换为有理数，例如，`0.75r` 也会转换为四分之三（但请注意，`.75r` 仍然是语法错误，因为小数数字需要在小数点两边都有数字）。字符串可以使用 `to_r` 方法转换为有理数。最后，Ruby 提供了一个转换方法 `Rational`，它接受一个字符串或两个参数并创建一个 `Rational` 实例。

```ruby
3/4 # => 0
3/4r # => (3/4)
0.75r # => (3/4)
"3/4".to_r # => (3/4)
Rational(3, 4) # => (3/4)
Rational("3/4") # => (3/4)
```

`Complex` 数字的字面量语法使用 `i` 作为后缀。或者，你可以通过 `to_c` 方法转换字符串。还有一个 `Complex` 转换方法。

```ruby
1+2i # => (1+2i)
"1+2i".to_c # => (1+2i)
Complex(1, 2) # => (1+2i)
Complex("1+2i") # => (1+2i)
```

如果你想知道，一个数字可以同时是有理数和虚数，如 `5.7ri`，但 `r` 需要在 `i` 之前，否则你会得到语法错误。

所有数字都是对象，并响应各种消息。与 Python 不同，例如，你通过编写 `num.abs` 来找到数字的绝对值，而不是 `abs(num)`。

最后，我们将为其他语言的用户提供一个警告。仅包含数字的字符串在用于表达式时不会自动转换为数字。这在从文件读取数字或尝试使用 Web 请求中的参数时往往会出错。

例如，我们可能想要找到以下文件中每行两个数字的和：

```
3 4
5 6
7 8
```

以下代码不起作用：

```ruby
some_file.each do |line|
  v1, v2 = line.split # 按空格分割行
  print v1 + v2, " "
end
```

*输出：*

```
34 56 78
```

问题在于输入被读取为字符串，而不是数字。字符串的加号运算符会连接它们，这就是我们在输出中看到的。要解决这个问题，请使用 `Integer` 方法将字符串转换为整数：

```ruby
some_file.each do |line|
  v1, v2 = line.split
  print Integer(v1) + Integer(v2), " "
end
```

*输出：*

```
7 11 15
```

### 数字如何交互

大多数情况下，数字的工作方式如你所料。如果你在两个相同类别的数字之间执行某些操作，答案通常将是相同类别的数字。如果两个数字属于不同类别，结果将具有更通用类别的类别。如果你混合整数和浮点数，结果将是浮点数；如果你混合浮点数和复数，结果将是复数。

```ruby
1 + 2 # => 3
1 + 2.0 # => 3.0
1.0 + 2 # => 3.0
1.0 + 1+2i # => (2.0+2i)
1 + 2/3r # => (5/3)
1.0 + 2/3r # => 1.6666666666666665
```

返回类型规则在除法时仍然适用。但这经常让人困惑，因为两个整数之间的除法产生整数结果。如果你希望整数除法产生浮点数，你可以使用 `to_f` 方法转换除法的一侧，或者将一侧乘以 `1.0`（这是一样的），或者你可以使用 `fdiv` 方法。

```ruby
1.0 / 2 # => 0.5
1 / 2.0 # => 0.5
1 / 2 # => 0
1.to_f / 2 # => 0.5
1 * 1.0 / 2 # => 0.5
1.fdiv(2) # => 0.5
```

### 使用数字进行循环

整数支持多个迭代器。我们已经见过一个：`5.times`。其他包括 `upto` 和 `downto`，用于在两个整数之间向上和向下迭代。`Numeric` 类还提供了更通用的方法 `step`，它更像传统的 for 循环。

```ruby
3.times { print "X " }
1.upto(5) { |i| print i, " " }
99.downto(95) { |i| print i, " " }
50.step(80, 5) { |i| print i, " " }
```

*输出：*

```
X X X 1 2 3 4 5 99 98 97 96 95 50 55 60 65 70 75 80
```

与其他迭代器一样，如果你省略代码块，调用将返回一个 `Enumerator`。

```ruby
10.downto(7).with_index { |num, index| puts "#{index}: #{num}" }
```

*输出：*

```
0: 10
1: 9
2: 8
3: 7
```

## 字符串

Ruby 字符串是字符序列。它们通常包含可打印字符，但这不是必需的；字符串也可以包含二进制数据。字符串是 `String` 类的实例，通常使用字符串字面量创建——分隔符之间的字符序列。

Ruby 有很多不同的方式来创建字符串字面量，它们在字符串中字符的处理量上有所不同。一种处理是转义序列。转义序列允许你表示在字符串中否则无法表示的数据。Ruby 中的转义序列以反斜杠 (`\`) 开头。

Ruby 中最简单的字面量是单引号字符串。在单引号字符串内，只识别两个转义序列。两个连续的反斜杠 (`\\`) 被替换为单个反斜杠，反斜杠后跟单引号 (`\'`) 变成单引号。在这些情况下，转义序列允许你表示一个否则会导致问题的字符，因为该字符对 Ruby 解析器具有意义。

```ruby
'escape using "\\"' # => escape using "\"
'That\'s right' # => That's right
```

请注意，顶部字符串中的双引号被正常处理。

双引号字符串支持大量的转义序列。最常见的可能是 `\n`，换行符。完整列表请参见表 11，双引号字符串中的替换。

双引号字符串还支持字符串插值。通过字符串插值，你可以使用序列 `#{ expr }` 将任何 Ruby 代码的值替换到字符串中。如果被求值的表达式是全局变量、类变量或实例变量，你可以省略花括号，如 `#@foo`、`#@@foo` 或 `#$foo`。

```ruby
"Seconds/day: #{24 * 60 * 60}" # => Seconds/day: 86400
"#{'Ho! ' * 3}Merry Christmas!" # => Ho! Ho! Ho! Merry Christmas!
"The input file name is #$FILENAME" # => The input file name is -
```



插值代码可以是一条或多条语句，而不仅仅是一个表达式——我们不推荐这样做，但这里有一个示例：

```ruby
puts "now is #{the('time')} for all bad coders..."

def the(a)
  'the ' + a
end
```

*输出：*

```
now is the time for all bad coders...
```

一些风格指南倾向于在不使用插值时使用单引号，因为它们更快。据我们所知，两者之间没有显著的速度差异，因此如果你想偏好这种风格特点，需要不同的理由。

如果两个字符串字面量之间没有运算符，Ruby 会将它们连接起来：

```ruby
"This" "is" "just" "one" "string" # => "Thisisjustonestring"
```

Ruby 提供了单引号和双引号分隔符的替代方案，当你要引用的字符串包含所需的分隔符时，这有时会派上用场。语法是 `%q` 或 `%Q` 后跟一个分隔符字符。`%q` 分隔符等同于单引号，`%Q` 等同于双引号。实际上，`Q` 是可选的，`%` 后跟分隔符等同于双引号：

```ruby
%q/general single-quoted string/ # => general single-quoted string
%Q!general double-quoted string! # => general double-quoted string
%Q{Seconds/day: #{24*60*60}} # => Seconds/day: 86400
%!general double-quoted string! # => general double-quoted string
%{Seconds/day: #{24*60*60}} # => Seconds/day: 86400
```

注意分隔符在每一行都不同。初始 `q` 或 `Q` 之后的任何字符都是分隔符——这也适用于我们将看到的灵活分隔符语法的其他变体。如果字符是开括号 `[`、花括号 `{`、圆括号 `(` 或小于号 `<`，则字符串会一直读取到找到匹配的闭合符号为止。否则，字符串会一直读取到下一个相同的分隔符出现。分隔符可以是任何非字母数字或多字节字符。当前的代码风格指南通常建议你坚持使用圆括号作为字符串分隔符，`%q()`。

最后，你可以使用 here document（或 heredoc）来构造字符串。heredoc 允许你构建多行字符串。

```ruby
string = <<END_OF_STRING
The body of the string is the input lines up to
one starting with the same text that followed the '<<'
END_OF_STRING
```

here document 由源代码中的行组成，直到但不包括你在 `<<` 字符后指定的终止字符串。通常，此终止符必须从第一列开始。但是，如果你在 `<<` 字符后放置一个减号，你可以缩进终止符：

```ruby
string = <<-END_OF_STRING
The body of the string is the input lines up to
one starting with the same text that followed the '<<'
END_OF_STRING
```

如果你在 `<<` 字符后放置一个波浪号，你可以缩进文本。嗯，你总是可以缩进文本，但如果你使用 `~`，Ruby 会从每行的开头删除缩进空格，从而更容易布局长字符串：

```ruby
def a_long_string
  <<~END_OF_STRING
    Faster than a speeding bullet, more powerful than
    a locomotive, able to leap tall buildings in a single
    bound—look, up there in the sky, it's a bird, it's a
    plane, it's Superman!

  END_OF_STRING
end
puts a_long_string
```

*输出：*

```
Faster than a speeding bullet, more powerful than
a locomotive, able to leap tall buildings in a single
bound—look, up there in the sky, it's a bird, it's a
plane, it's Superman!
```

你也可以在单行上拥有多个 here document。每个都作为一个单独的字符串。here document 的主体从后续的源代码行中顺序获取：

```ruby
print <<-STRING1, <<-STRING2
Concat
STRING1
enate
STRING2
```

*输出：*

```
Concat
enate
```

这通常被认为非常令人困惑。

请注意，Ruby 在这些情况下不会去除字符串内容中的前导空格。如果你想这样做，可以在初始分隔符上调用一个方法，`x = <<EOL.strip`。

### 字符串与编码

编码是一种将比特转换为字符的机制。多年来，大多数使用英语的开发者使用 ASCII，这是一种 7 位的英语字符编码，例如二进制 `101` 对应大写字母 `A`——过去编程书籍在附录中包含 ASCII 值表是非常普遍的。稍后，一种称为 Latin-1 的 8 位表示法变得普遍，它包含了大多数欧洲语言的字符。

所有这些最终都被 Unicode 取代，Unicode 是用于所有语言中所有文本字符的全球标准。Unicode 字符是两个字节长，这使得 Unicode 字符串在内部长度是 Latin-1 字符串的两倍。因此，绝大多数网页使用一种称为 UTF-8 的编码，它可以表示任何 Unicode 字符，但对 ASCII 或 Latin-1 字符使用更少的字节。UTF-8 不是你将遇到的唯一编码，但它是 Ruby 的默认编码，也是你最可能经常遇到的编码。

Ruby 中的每个字符串都有一个关联的编码。字符串字面量的默认编码取决于包含它的源文件的编码。如果没有指定显式编码，源文件（及其字符串）使用 UTF-8 编码：

```ruby
plain_string = "dog"
puts "Encoding of #{plain_string.inspect} is #{plain_string.encoding}"
```

*输出：*

```
Encoding of "dog" is UTF-8
```

如果你出于某种原因想使用自己的编码（老实说，很难想到一个好理由），你可以在文件顶部使用魔术注释来更改该文件的编码。如果你覆盖了编码，你将为文件中的所有字符串执行此操作：

```ruby
#encoding: utf-8
plain_string = "dog"
puts "Encoding of #{plain_string.inspect} is #{plain_string.encoding}"
utf_string = "δog"
puts "Encoding of #{utf_string.inspect} is #{utf_string.encoding}"
```

*输出：*

```
Encoding of "dog" is UTF-8
Encoding of "δog" is UTF-8
```

如果有 shebang 行，编码注释必须在 shebang 之后，但在任何实际的 Ruby 代码之前：

```ruby
#! /usr/local/rubybook/bin/ruby
# encoding: utf-16
```

特殊常量 `__ENCODING__` 返回当前源文件的编码。

### 处理字符串

`String` 可能是 Ruby 中最大的内置类，有超过一百个标准方法。我们不会在这里全部介绍；在线 API 文档有完整的列表。相反，我们将看一些常见的字符串惯用法——那些在日常编程中可能出现的东西。

也许我们得到了一个包含歌曲播放列表信息的文件。由于历史原因（还有其他类型吗？），歌曲列表存储为文件中的行。每行包含歌曲文件的名称、歌曲的时长、艺术家和标题，所有字段都用竖线分隔。一个典型的文件可能这样开始：

[tut_stdtypes/songdata](http://media.pragprog.com/titles/ruby5/code/tut_stdtypes/songdata)

```
/jazz/j00132.mp3 | 3:45 | Fats Waller | Ain't Misbehavin'
/jazz/j00319.mp3 | 2:58 | Louis Armstrong | Wonderful World
/bgrass/bg0732.mp3| 4:09 | Strength in Numbers | Texas Red
```



观察数据，很明显我们将使用`String`类的许多方法来提取和清理字段，然后再使用它们。至少，我们需要做以下几件事：

*   将每一行拆分成字段

*   将播放时间从 mm:ss 格式转换为秒数

*   移除艺术家姓名中多余的空格

我们的第一个任务是将每一行拆分成字段，而`String#split`方法可以很好地完成这项工作。在这种情况下，我们将向`split`传递一个正则表达式`/\s*\|\s*/`，该表达式会在`split`找到竖线（`|`）的地方将行拆分成标记，竖线两侧可以有可选的空格（关于正则表达式的更多信息，请参见第 8 章​*正则表达式*​）。此外，由于从文件读取的行带有尾随换行符，我们将在读取每一行时使用`chomp`将其去除。

我们将把每首歌曲的详细信息存储在一个`Struct`中，该结构包含对应三个字段的属性。（`Struct`是一个简单的数据结构，包含一组给定的属性——在本例中是标题、名称和长度。它是声明一个只有实例变量但几乎没有逻辑的类的快捷方式。更多关于此主题的内容，请参见​*Struct*​。）

[tut_stdtypes/read_songdata_1.rb](http://media.pragprog.com/titles/ruby5/code/tut_stdtypes/read_songdata_1.rb)

```ruby
Song = Struct.new(:title, :name, :length)

songs = File.readlines("code/tut_stdtypes/songdata", chomp: true).map do |line|
  _file, length, name, title = line.chomp.split(/\s*\|\s*/)
  Song.new(title, name, length)
end
puts songs[1]
```

*输出：*

```
#<struct Song title="Wonderful World", name="Louis Armstrong", length="2:58">
```

我们在这里使用`readlines`和`map`将输入文件的每一行转换为各自的`Song`对象。

不幸的是，创建原始文件的人将艺术家姓名按列输入，因此其中一些包含多余的空格，我们最好在进一步处理之前将其移除。我们有很多方法可以做到这一点，但最简单的可能是`String#squeeze`，它可以修剪重复的字符序列。

[tut_stdtypes/read_songdata_2.rb](http://media.pragprog.com/titles/ruby5/code/tut_stdtypes/read_songdata_2.rb)

```ruby
Song = Struct.new(:title, :name, :length)

songs = File.readlines("code/tut_stdtypes/songdata", chomp: true).map do |line|
  _file, length, name, title = line.chomp.split(/\s*\|\s*/)
  Song.new(title, name.squeeze(" "), length)
end
puts songs[1]
```

*输出：*

```
#<struct Song title="Wonderful World", name="Louis Armstrong", length="2:58">
```

最后，我们还有一个关于时间格式的小问题。文件中是 2:58，但我们希望它显示为秒数，即 178。我们可以再次使用`split`，这次围绕冒号字符拆分时间字段：

```ruby
"2:58".split(":") # => ["2", "58"]
```

不过，我们将使用一个相关的方法。`String#scan`类似于`split`，它根据模式将字符串分解成块。但是，与`split`不同，使用`scan`时，你指定的是希望块匹配的模式。在这种情况下，我们希望匹配分钟和秒数部分的一个或多个数字。匹配一个或多个数字的模式是`/\d+/`。然后我们将得到的分钟和秒数转换为秒数长度。

[tut_stdtypes/read_songdata_3.rb](http://media.pragprog.com/titles/ruby5/code/tut_stdtypes/read_songdata_3.rb)

```ruby
Song = Struct.new(:title, :name, :length)

songs = File.readlines("code/tut_stdtypes/songdata", chomp: true).map do |line|
  _file, length, name, title = line.chomp.split(/\s*\|\s*/)
  minutes, secs = length.scan(/\d+/)
  Song.new(title, name.squeeze(" "), minutes.to_i * 60 + secs.to_i)
end
puts songs[1]
```

*输出：*

```
#<struct Song title="Wonderful World", name="Louis Armstrong", length=178>
```

我们本可以花接下来的五十页来探讨`String`类中的所有方法（更完整的列表请参见​*字符串*​）。但现在，让我们转而看看一个更简单的数据类型：范围。

### 范围

范围无处不在：从一月到十二月，从 0 到 9，从三分熟到全熟，从第 50 行到第 67 行，等等。如果 Ruby 要帮助我们建模现实世界，那么支持这些范围似乎是自然而然的。事实上，Ruby 更进一步：它使用范围来实现序列和区间。

### 作为序列的范围

范围的第一个，也许是最自然的用途是表达一个值的序列。序列有一个起点、一个终点，以及一种在序列中生成连续值的方法。在 Ruby 中，这些序列是使用`..`和`...`范围运算符创建的。双点形式创建一个包含端点的范围，而三点形式创建一个排除指定高值的范围：

```ruby
1..10
"a".."z"
0...3
```

如果你在寻找一种方法来记住哪个是哪个，你可以想象第三个点替换了高端值。双点形式在实际代码中更常见，我们建议不要在两者之间切换——这是一个微妙的区别，而且难以阅读。

你可以使用`to_a`方法将范围转换为数组，使用`to_enum`将其转换为`Enumerator`。

```ruby
(1..10).to_a # => [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
('bar'..'bat').to_a # => ["bar", "bas", "bat"]
enum = ('bar'..'bat').to_enum
enum.next # => "bar"
enum.next # => "bas"
```

有时人们担心范围会占用大量内存。这不是问题：范围`1..100000`被存储为一个`Range`对象，其中包含对两个`Fixnum`对象的引用。但是，将范围转换为数组，所有这些内存就会被使用。

Ruby 还允许你指定没有起点或没有终点的范围。虽然这对于生成无限序列很有用，但它对于定义数组或字符串的子范围也非常有用。以`[..x]`开头的范围从序列的开头到索引`x`，而`[x..]`从`x`到序列的末尾：

```ruby
arr = [1, 2, 3, 4, 5, 6]
arr[..2] # => [1, 2, 3]
arr[2..] # => [3, 4, 5, 6]
```

范围有方法可以让你遍历它们并以各种方式测试它们的内容：

```ruby
digits = 0..9
digits.include?(5) # => true
digits.max # => 9
digits.reject { |i| i < 5 } # => [5, 6, 7, 8, 9]
digits.reduce(:+) # => 45
```

到目前为止，我们已经展示了数字和字符串的范围。但是，正如你对面向对象语言的预期一样，Ruby 范围可以基于你定义的对象。唯一的约束是对象必须通过返回序列中的下一个对象来响应`succ`，并且必须可以使用`<=>`进行比较（如​*混入*​中所述）。

实际上，这不是你经常做的事情，所以例子往往有点牵强。这里有一个——一个表示 2 的幂的数字的类。因为它定义了`<=>`和`succ`，所以我们可以在范围中使用这个类的对象：

```ruby
class PowerOfTwo
  attr_reader :value

  def initialize(value)
    @value = value
  end

  def <=>(other)
    @value <=> other.value
  end

  def succ
    PowerOfTwo.new(@value + @value)
  end

  def to_s
    @value.to_s
  end
end
```



### 范围作为区间

范围的最后一个用途是作为区间测试：查看某个值是否落在范围所表示的区间内。我们使用 `===`（大小写相等运算符）来实现这一点，它等同于用于布尔测试的 `include?` 方法。范围还提供了 `cover?` 方法，该方法对于数字与 `include?` 相同，但对于非数字序列，其行为有所不同。`cover?` 方法包含范围起始和结束之间的任何项，即使该项本身不在范围内。

```ruby
(1..10) === 5 # => true
(1..10) === 15 # => false
(1..10) === 3.14159 # => true
('a'..'j') === 'c' # => true
('a'..'j') === 'z' # => false
('a'..'j').include?('c') # => true
('a'..'j').include?('bb') # => false
('a'..'j').cover?('bb') # => true
```

由于 case 语句使用三等号进行比较，范围常被用作分支条件的便捷快捷方式。

[tut_stdtypes/range_case.rb](http://media.pragprog.com/titles/ruby5/code/tut_stdtypes/range_case.rb)

```ruby
car_age = gets.to_f # let's assume it's 9.5
case car_age
when 0...1
puts "Mmm.. new car smell"
when 1...3
puts "Nice and new"
when 3...10
puts "Reliable but slightly dinged"
when 10...30
puts "Clunker"
else
puts "Vintage gem"
end
```

*输出：*

```
Reliable but slightly dinged
```

请注意上例中排他范围的使用。在 case 语句中，这通常是正确的选择。如果我们改为编写以下代码，将会得到错误的答案，因为 9.5 不属于任何范围，因此会触发 else 子句：

[tut_stdtypes/range_case_2.rb](http://media.pragprog.com/titles/ruby5/code/tut_stdtypes/range_case_2.rb)

```ruby
car_age = gets.to_f # let's assume it's 9.5
case car_age
when 0..0
puts "Mmm.. new car smell"
when 1..2
puts "Nice and new"
when 3..9
puts "Reliable but slightly dinged"
when 10..29
puts "Clunker"
else
puts "Vintage gem"
end
```

*输出：*

```
Vintage gem
```

## 下一步

在本章中，我们介绍了一些 Ruby 最常用的类型：数字、字符串和范围。我们展示了如何创建字面量以及如何使用这些类型的功能。现在，让我们来看看 Ruby 最强大的标准类型之一——正则表达式。

#### 脚注

[[16]](#f_0057.xhtml_FNPTR-16)

[`home.unicode.org`](https://home.unicode.org)

版权所有 © 2024, The Pragmatic Bookshelf.

# 第 8 章

正则表达式

我们在 Ruby 中花费大量时间处理字符串，因此 Ruby 拥有强大的字符串处理工具似乎是合理的。正如我们所见，`String` 类本身并不逊色——它有超过 100 个方法。但它仍然无法独自完成所有事情。例如，我们可能想查看一个字符串是否包含两个或更多重复字符，或者我们可能想将每个超过十五个字符的单词替换为它的前五个字符加省略号。这时我们就需要借助正则表达式的强大功能。

正则表达式功能强大，不仅在 Ruby 中使用，在许多其他语言中也有应用。在本章中，我们将介绍 Ruby 中正则表达式的基础知识；稍后，在​*正则表达式*​一章中，我们将向您展示所有细节和更复杂的技术。

## 正则表达式能做什么

正则表达式是一种可以与字符串匹配的模式。它可以是一个简单的模式，例如字符串必须包含字母序列“cat”，或者模式可以很复杂，例如字符串必须以协议标识符开头，后跟两个字面正斜杠，然后是……等等。这在理论上很酷。但正则表达式如此强大的原因在于你在实践中可以用它们做什么：

*   你可以测试一个字符串是否匹配某个模式。

*   你可以从字符串中提取匹配全部或部分模式的部分。

*   你可以更改字符串，替换匹配模式的部分。

Ruby 提供了内置支持，使模式匹配、提取和替换变得方便而简洁。在本节中，我们将介绍正则表达式模式的基础知识，并了解 Ruby 如何支持基于这些模式的匹配和替换。在接下来的章节中，我们将深入探讨模式本身以及 Ruby 对它们的支持。

## 创建和使用正则表达式

Ruby 有多种创建正则表达式模式的方法。迄今为止，最常见的是在正斜杠之间编写模式。因此，模式 `/cat/` 是一个正则表达式字面量，就像 `"cat"` 是一个字符串字面量一样。

`/cat/` 是一个简单模式的例子。它匹配任何包含子字符串 `cat` 的字符串。事实上，在正则表达式模式内部，除 `.`, `|`, `(`, `)`, `[`, `]`, `{`, `}`, `+`, `\`, `^`, `$`, `*` 和 `?` 之外的所有字符都匹配自身。因此，冒着创建听起来像逻辑谜题的风险，这里有一些模式以及它们匹配和不匹配的字符串示例：

| 模式 | 匹配 | 不匹配 |
| :--- | :--- | :--- |
| `/cat/` | "dog and cat", "catch" | "Cat", "c.a.t." |
| `/123/` | "86512312", "abc123" | "1.23" |
| `/t a b/` | "hit a ball" | "table" |

如果你想在模式中匹配其中一个特殊字符的字面值，请在其前面加上反斜杠，因此 `/\*/` 是匹配单个星号的模式，`/\//` 是匹配正斜杠的模式。这些反斜杠可能会令人困惑，因此 Ruby 为正则表达式提供了 `%r` 分隔符，类似于字符串的 `%q`。推荐的分隔符是花括号，因此你可以将正则表达式字面量写为 `%r{cat}` 或 `%r{\/}`。

正则表达式字面量的处理方式类似于双引号字符串。特别是，你可以在模式中使用 `#{...}` 表达式插值。

### 使用模式匹配字符串

Ruby 运算符 `=~` 将字符串与模式进行匹配。它返回匹配开始处的字符串字符偏移量：

```ruby
/cat/ =~ "dog and cat" # => 8
/cat/ =~ "catch" # => 0
/cat/ =~ "Cat" # => nil
```

如果你只想要匹配是否发生的布尔值 `true` 或 `false` 结果，而不需要字符偏移量，可以使用 `match?` 方法。在当前的 Ruby 风格中，`match?` 的使用比运算符更常见。

```ruby
/cat/.match?("dog and cat") # => true
/cat/.match?("catch") # => true
/cat/.match?("Cat") # => false
```

如果你愿意，也可以将字符串放在 `=~` 运算符或 `match?` 方法的左侧。

```ruby
"dog and cat" =~ /cat/ # => 8
"catch" =~ /cat/ # => 0
"catch".match?(/cat/) # => true
"Cat" =~ /cat/ # => nil
```

因为模式匹配失败时返回 `nil`，并且 `nil` 在布尔上下文中等同于 `false`，所以你可以将模式匹配的结果用作 `if` 和 `while` 等语句中的条件。

```ruby
str = "cat and dog"

if str.match?(/cat/)
puts "There's a cat here somewhere"
end
```

*输出：*

```
There's a cat here somewhere
```




以下代码打印 `testfile` 中包含字符串 `on` 的行：

```ruby
File.foreach("testfile").with_index do |line, index|
  puts "#{index}: #{line}" if line.match?(/on/)
end
```

*输出：*

```
0: This is line one
3: And so on...
```

你可以使用否定匹配运算符 `!~` 来测试模式是否不匹配字符串：

```ruby
File.foreach("testfile").with_index do |line, index|
  puts "#{index}: #{line}" if line !~ /on/
end
```

*输出：*

```
1: This is line two
2: This is line three
```

### 使用模式修改字符串

`String` 方法 `sub` 接受一个模式和一些替换文本。（实际上，它的功能不止于此，但我们稍后才会介绍。）如果在字符串中找到匹配该模式的子串，它会将匹配的子串替换为替换文本。

```ruby
str = "Dog and Cat"
new_str = str.sub(/Cat/, "Gerbil")
puts "Let's go to the #{new_str} for a pint."
```

*输出：*

```
Let's go to the Dog and Gerbil for a pint.
```

`sub` 方法只替换它找到的第一个匹配项。要替换所有匹配项，请使用 `gsub`。（`g` 代表全局。）

```ruby
str = "Dog and Cat"
new_str1 = str.sub(/a/, "")
new_str2 = str.gsub(/a/, "")
puts "Using sub: #{new_str1}"
puts "Using gsub: #{new_str2}"
```

*输出：*

```
Using sub: Dog nd Cat
Using gsub: Dog nd C t
```

`sub` 和 `gsub` 都返回一个新字符串。（如果没有进行替换，这个新字符串就只是原始字符串的副本。）

如果你想修改原始字符串，请使用 `sub!` 和 `gsub!` 形式——在 Ruby 库中，方法名末尾的 `!` 通常意味着该方法会就地修改接收者，而不是复制它。

```ruby
str = "now is the time"
str.sub!(/i/, "")
str.gsub!(/t/, "T")
puts str
```

*输出：*

```
now s The Time
```

与 `sub` 和 `gsub` 不同，`sub!` 和 `gsub!` 仅在模式匹配成功时才返回字符串。如果在字符串中未找到匹配的模式，它们将返回 `nil`。这意味着根据你的需要，在条件语句中使用带 `!` 的形式可能是有意义的。

## 正则表达式模式

与 Ruby 中的大多数事物一样，正则表达式只是对象——它们是 `Regexp` 类的实例。这意味着你可以将它们赋值给变量、传递给方法等：

```ruby
str = "dog and cat"
pattern = /nd/
pattern.match?(str) # => true
str.match?(pattern) # => true
```

你也可以通过调用 `Regexp` 类的 `new` 方法或使用任意分隔符 `%r{...}` 语法来创建正则表达式对象。当创建包含正斜杠的模式时，`%r` 语法特别有用：

```ruby
/mm\/dd/ # => /mm\/dd/
Regexp.new("mm/dd") # => /mm\/dd/
%r{mm/dd} # => /mm\/dd/
```

### 玩转正则表达式

如果你和我们一样，有时会对正则表达式感到困惑。你创建了一个应该能工作的东西，但它似乎不匹配。这时我们就会求助于 `irb`。我们会将正则表达式剪切并粘贴到 `irb` 中，然后尝试将其与字符串匹配。我们会慢慢移除部分，直到它匹配目标字符串，然后再添加内容直到它失败。那时，我们就会知道我们哪里做错了。

另一个选择是使用网站 Rubular，地址是 [`rubular.com`](https://rubular.com)。Rubular 允许你输入一个正则表达式和一个测试字符串，并显示匹配结果。该网站还允许你为你特定的正则表达式和测试字符串创建一个永久链接，这对于在代码中定义正则表达式的地方用作注释非常有用。

### 正则表达式选项

正则表达式可以包含一个或多个选项，这些选项会修改模式匹配字符串的方式。如果你使用字面量来创建 `Regexp` 对象，那么选项是一个或多个紧跟在终止符后面的字符。如果你使用 `Regexp.new`，选项是作为构造函数第二个参数使用的常量。

| 选项 | 描述 | 效果 |
| :--- | :--- | :--- |
| `i` | 不区分大小写。 | 模式匹配将忽略模式和字符串中字母的大小写。 |
| `o` | 替换一次。 | 特定正则表达式字面量中的任何 `#{...}` 替换将只在第一次求值时执行一次。否则，每次字面量生成 `Regexp` 对象时都会执行替换。 |
| `m` | 多行模式。 | 通常，`.` 匹配除换行符以外的任何字符。使用 `/m` 选项时，`.` 匹配任何字符。 |
| `x` | 扩展模式。 | 复杂的正则表达式可能难以阅读。`x` 选项允许你在模式中插入空格和换行符，使其更具可读性。你也可以使用 `#` 来添加注释。 |

值得花点时间探索扩展模式，它允许你在正则表达式定义中添加空格和注释。如果模式中确实需要空格，你需要显式使用字符类来表示空格。这可以使正则表达式更具可读性。我们稍后会看到所有这些语法的含义：

```ruby
city_state_zip = %r{
  (\w.*), # 城市名称后跟一个逗号
  \s*     # 一个空格
  ([A-Z][A-Z]) # 两个字符的州缩写
  \s*     # 一个空格
  (\d{5}) # 美国简单邮政编码的 5 位数字
}x

"Chicago, IL 60601".match?(city_state_zip) # => true
```

另一组选项允许你设置正则表达式的语言编码。如果未指定这些选项中的任何一个，正则表达式将具有 US-ASCII 编码（如果它只包含 7 位字符）。否则，它将使用包含该字面量的源文件的默认编码。这些选项是：

*   `n`：无编码（ASCII）
*   `e`：EUC
*   `s`：SJIS
*   `u`：UTF-8

### 匹配模式

一旦你有了一个正则表达式对象，你可以使用 `Regexp#match` 方法、布尔 `match?` 方法或匹配运算符 `=~`（正匹配）和 `!~`（负匹配）来将其与字符串匹配。这些方法和匹配运算符在 `String` 和 `Regexp` 对象上都有定义。匹配运算符的一个操作数必须是正则表达式。

```ruby
name = "Fats Waller"
name =~ /a/ # => 1
name =~ /z/ # => nil
/a/ =~ name # => 1
/a/.match(name) # => #<MatchData "a">
Regexp.new("all").match(name) # => #<MatchData "all">
```

不同的版本返回不同的结果：

| 方法或运算符 | 匹配时返回 | 不匹配时返回 |
| :--- | :--- | :--- |
| `=~` | 字符串中第一个匹配项的起始索引 | `nil` |
| `!~` | `false` | `true` |
| `match` | `MatchData` 对象 | `nil` |
| `match?` | `true` | `false` |

在使用 `=~` 或 `match`（但不使用 `match?`）成功匹配后，Ruby 会设置一堆带有数据的魔法全局变量：

*   全局变量 `$~` 接收整个 `MatchData` 对象。
*   同一个 `MatchData` 对象也可以通过 `Regexp.last_match` 访问。
*   `$&` 接收完整的匹配文本。
*   `` $` `` 接收匹配之前的字符串部分。
*   `$'` 接收匹配之后的字符串部分。
*   `$1` 接收第一个捕获组，`$2` 接收第二个，依此类推。更多关于捕获组的内容请参见分组。




但这些特定变量被认为相当不雅，因此大多数 Ruby 程序员会改用 `match` 方法返回的 `MatchData` 对象，因为它封装了 Ruby 所知的关于匹配的所有信息。给定一个 `MatchData` 对象，你可以调用 `pre_match` 来返回匹配之前的字符串部分，`post_match` 来返回匹配之后的字符串部分，并使用 `[0]` 索引来获取匹配的部分。

| | `"Faster than a speeding bullet"` =~ `/speed/` `# => 14` |
| --- | --- |
| | `$~` `# => #<MatchData "speed">` |
| | `$&` `# => "speed"` |
| | `` $` `` `# => "Faster than a "` |
| | `$'` `# => "ing bullet"` |
| | |
| | `match_data = "Faster than a speeding bullet".match(/speed/)` |
| | `match_data` `# => #<MatchData "speed">` |
| | `match_data[0]` `# => "speed"` |
| | `match_data.pre_match` `# => "Faster than a "` |
| | `match_data.post_match` `# => "ing bullet"` |

我们可以使用这些来编写 `show_regexp`，一个展示模式匹配位置的方法：

[tut_regexp/show_match.rb](http://media.pragprog.com/titles/ruby5/code/tut_regexp/show_match.rb)

```ruby
def show_regexp(string, pattern)
  match = pattern.match(string)
  if match
    "#{match.pre_match}->#{match[0]}<-#{match.post_match}"
  else
    "no match"
  end
end
```

我们可以这样使用这个方法：

| | `show_regexp('very interesting', /t/)` `# => very in->t<-eresting` |
| --- | --- |
| | `show_regexp('Fats Waller', /lle/)` `# => Fats Wa->lle<-r` |
| | `show_regexp('Fats Waller', /z/)` `# => no match` |

## 正则表达式语法

我们之前说过，在模式中，除了 `.` `|` `(` `)` `[` `]` `{` `}` `+` `\` `^` `$` `*` 和 `?` 之外，所有字符都匹配自身。这些字符在正则表达式模式中都有特殊含义。首先，请始终记住，如果你想让这些字符作为普通字符进行匹配，你需要用反斜杠对它们进行转义：

| | `show_regexp('yes \| no', /\|/)` `# => yes ->|<- no` |
| --- | --- |
| | `show_regexp('yes (no)', /\(no\)/)` `# => yes ->(no)<-` |
| | `show_regexp('are you sure?', /e\?/)` `# => are you sur->e?<-` |

现在让我们看看，如果你不转义这些字符，它们意味着什么。

### 锚点

默认情况下，正则表达式会尝试在字符串中找到模式的第一个匹配。将 `/iss/` 与字符串 "Mississippi" 匹配，它会找到从位置 1（字符串中的第二个字符）开始的子字符串 "iss"。但如果你想强制模式只匹配字符串的开头或结尾呢？

模式 `^` 和 `$` 分别匹配行的开头和结尾。这些通常用于锚定模式匹配；例如，`/^option/` 只有在 `option` 出现在行首时才匹配该单词。类似地，序列 `\A` 匹配字符串的开头，并且只匹配字符串的开头，而 `^` 即使不在字符串开头，也会匹配换行符后的第一个字符。类似地，你有 `\z` 和 `\Z`，它们匹配整个字符串的结尾而不是行的结尾。区别在于，`\Z` 匹配字符串的结尾，除非字符串以 `\n` 结尾，在这种情况下，它匹配 `\n` 之前的位置。

| | `str = "this is\nthe time"` |
| --- | --- |
| | `show_regexp(str, /^the/)` `# => this is\n->the<- time` |
| | `show_regexp(str, /is$/)` `# => this ->is<-\nthe time` |
| | `show_regexp(str, /\Athis/)` `# => ->this<- is\nthe time` |
| | `show_regexp(str, /\Athe/)` `# => no match` |

模式 `\b` 是一个锚点，匹配单词边界。单词边界是单词字符（ASCII 字母、数字或下划线）与非单词字符之间的分隔。字符串 "six o'clock" 有六个单词边界：

*   在 `s` 之前——字符串的开头被视为非单词字符
*   在 `x` 之后——在 ASCII 字母 `x` 和空格之间
*   在 `o` 之前——在空格和字母 `o` 之间
*   在 `'` 之前和之后——因为撇号不是单词字符
*   在 `k` 之后——字符串的结尾也被视为非单词字符

你可以通过使用 `gsub` 将每个单词边界替换为 `*` 来查看单词边界出现的位置：

| | `"six o'clock".gsub(/\b/, "*")` `# => "*six* *o*'*clock*"` |
| --- | --- |

模式 `\B` 是相反的，它匹配任何两个字符之间不是单词边界的边界。字符串 "six o'clock" 也有六个这样的边界。

| | `"six o'clock".gsub(/\B/, "*")` `# => "s*i*x o'c*l*o*c*k"` |
| --- | --- |

你使用这些锚点来将匹配限制在单词的开头或结尾（`\b`），或防止匹配发生在单词的开头或结尾（`\B`）。

| | `show_regexp("this is\nthe time", /\bis/)` `# => this ->is<-\nthe time` |
| --- | --- |
| | `show_regexp("this is\nthe time", /\Bis/)` `# => th->is<- is\nthe time` |

### 字符类

字符类是方括号内的一组字符：`[characters]`。字符类模式匹配方括号内的任何单个字符，没有分隔符，因此 `[aeiou]` 匹配五个元音中的任何一个，`[,.:;!?]` 匹配一些标点符号，依此类推。特殊正则表达式字符——`.` `|` `(` `)` `{` `+` `^` `$` `*` `?`——在方括号内的意义被关闭。但正常的字符串替换仍然会发生。所以，例如，`\b` 代表退格字符，`\n` 代表换行符。

| | `show_regexp('Price $ 12.', /[aeiou]/)` `# => Pr->i<-ce $ 12.` |
| --- | --- |
| | `show_regexp('Price $ 12.', /[0123456789]/)` `# => Price $ ->1<-2.` |
| | `show_regexp('Price $ 12.', /[$.]/)` `# => Price ->$<- 12.` |

在方括号内，像 `c[1]-c[2]` 这样的序列代表当前字符串编码中从 `c[1]` 到 `c[2]` 的所有字符：

| | `a = 'see [The PickAxe-page 123]'` |
| --- | --- |
| | `show_regexp(a, /[A-F]/)` `# => see [The Pick->A<-xe-page 123]` |
| | `show_regexp(a, /[A-Fa-f]/)` `# => s->e<-e [The PickAxe-page 123]` |
| | `show_regexp(a, /[0-9]/)` `# => see [The PickAxe-page ->1<-23]` |
| | `show_regexp(a, /[0-9][0-9]/)` `# => see [The PickAxe-page ->12<-3]` |

常见的是看到 `[a-zA-Z]` 代表所有英文字母，或 `[0-9]` 代表所有数字。

你可以通过在左方括号后立即放置一个上箭头（`^`，有时称为脱字符）来否定一个字符类：

| | `show_regexp('Price $12.', /[^A-Z]/)` `# => P->r<-ice $12.` |
| --- | --- |
| | `show_regexp('Price $12.', /[^\w]/)` `# => Price-> <-$12.` |
| | `show_regexp('Price $12.', /[a-z][^a-z]/)` `# => Pric->e <-$12.` |

> 有些字符类使用得非常频繁，以至于 Ruby 为它们提供了缩写。这些缩写列在表 2，字符类缩写 中。它们可以在方括号内和模式主体中使用。

| | `show_regexp('It costs $12.', /\s/)` `# => It-> <-costs $12.` |
| --- | --- |
| | `show_regexp('It costs $12.', /\d/)` `# => It costs $->1<-2.` |

如果你想在字符类中包含字面字符 `]` 和 `-`，请用反斜杠转义它们：

| | `a = 'see [The PickAxe-page 123]'` |
| --- | --- |
| | `show_regexp(a, /[\]]/)` `# => see [The PickAxe-page 123->]<-` |
| | `show_regexp(a, /[0-9\]]/)` `# => see [The PickAxe-page ->1<-23]` |
| | `show_regexp(a, /[\d\-]/)` `# => see [The PickAxe->-<-page 123]` |

最后，出现在方括号外的句点（`.`）代表除换行符之外的任何字符（尽管在多行模式下它也匹配换行符）：

| | `a = 'It costs $12.'` |
| --- | --- |
| | `show_regexp(a, /c.s/)` `# => It ->cos<-ts $12.` |




| ​  | `show_regexp(a, ​*/./*​)` ​*# => ->I<-t costs $12.*​ |

| ​  | `show_regexp(a, ​*/\./*​)` ​*# => It costs $12->.<-*​ |

* * *

## 表 2\. 字符类缩写

对于其中一些字符类，其含义取决于为模式选择的字符集模式。在这些情况下，不同的选项显示如下：

`(?a)`, `(?d)` → `[a-zA-Z0-9_]`

`(?u)` → Letter, Mark, Number, Connector_Punctuation

在这种情况下，第一行适用于 ASCII 和默认模式，第二行适用于 Unicode。每行的第二部分中，`[…]` 是一个常规字符类。斜体文字是 Unicode 字符类。

| 序列 | 逻辑意图 | 匹配的字符 |
| --- | --- | --- |
| `\d` | 十进制数字 | `(?a)`, `(?d)` → `[0-9]` `(?u)` → Decimal_Number |
| `\D` | 除十进制数字外的任何字符 | 所有未被 `\d` 匹配的字符 |
| `\h` | 十六进制数字字符 | `[0-9a-fA-F]` |
| `\H` | 除十六进制数字外的任何字符 | 所有未被 `\h` 匹配的字符 |
| `\R` | 通用换行序列 | 匹配任何 ASCII 或 Unicode 换行符，也可能匹配两个字符 `\r\n` |
| `\s` | 空白字符 | `(?a)`, `(?d)` → `[␣\t\r\n\f\v]` `(?u)` → `[\t\n\r\x{000B}\x{000C}\x{0085}]` 加上 Line_Separator, Paragraph_Separator, Space_Separator |
| `\S` | 除空白字符外的任何字符 | 任何未被 `\s` 匹配的字符 |
| `\w` | “单词”字符（实际上是编程语言标识符） | `(?a)`, `(?d)` → `[a-zA-Z0-9_]` `(?u)` → Letter, Mark, Number ,Connector_Punctuation |
| `\W` | 除单词字符外的任何字符 | 任何未被 `\w` 匹配的字符 |
| `\X` | 扩展的 Unicode 字素（两个或多个组合形成单个视觉字符的字符） |  |

* * *

### 重复

回到​*处理字符串*​，我们指定了分割歌曲列表行的模式 `/\s*\|\s*/`，并说我们想要匹配一个被任意数量空白字符包围的竖线。我们现在知道 `\s` 序列匹配单个空白字符，`\|` 表示字面竖线，所以星号很可能意味着“任意数量”。事实上，星号是许多允许你匹配模式多次出现的修饰符之一。

如果 `r` 代表模式中紧接在前面的正则表达式，那么：

| `r*` | 匹配 `r` 的零次或多次出现 |
| `r+` | 匹配 `r` 的一次或多次出现 |
| `r?` | 匹配 `r` 的零次或一次出现 |
| `r{m,n}` | 匹配 `r` 至少 `m` 次且至多 `n` 次出现 |
| `r{m,}` | 匹配 `r` 至少 `m` 次出现 |
| `r{,n}` | 匹配 `r` 至多 `n` 次出现 |
| `r{m}` | 精确匹配 `r` 的 `m` 次出现 |

这些重复构造具有高优先级——它们只绑定到模式中紧接在前面的匹配构造。`/ab+/` 匹配一个“a”后跟一个或多个“b”，而不是“ab”序列。如果你想匹配“ab”序列，你需要对模式进行分组，`/(ab)+/`。

这些模式被称为贪婪模式，因为默认情况下它们会匹配尽可能多的字符串。你可以通过添加问号后缀来改变这种行为，让它们匹配最小值。这种重复被称为惰性模式——一旦完成所需的最小工作量，它就会停止。

| ​  | `a = ​*"The moon is made of cheese"*​` |
| ​  | `show_regexp(a, ​*/\w+/*​)` ​*# => ->The<- moon is made of cheese*​ |
| ​  | `show_regexp(a, ​*/\s.*\s/*​)` ​*# => The-> moon is made of <-cheese*​ |
| ​  | `show_regexp(a, ​*/\s.*?\s/*​)` ​*# => The-> moon <-is made of cheese*​ |
| ​  | `show_regexp(a, ​*/[aeiou]{2,99}/*​)` ​*# => The m->oo<-n is made of cheese*​ |
| ​  | `show_regexp(a, ​*/mo?o/*​)` ​*# => The ->moo<-n is made of cheese*​ |
| ​  | `show_regexp(a, ​*/mo??o/*​)` ​*# => The ->mo<-on is made of cheese*​ |

第三行和第六行的惰性版本的行为与第二行和第五行的匹配贪婪版本不同。

使用 `*` 修饰符时要小心。它匹配零次或多次出现。我们常常忘记零次的部分。特别是，只包含 `*` 重复的模式将始终匹配，无论你传入什么字符串。例如，模式 `/a*/` 将始终匹配，因为每个字符串都包含零个或多个“a”。

以下两个示例都匹配字符串开头的空子字符串：

| ​  | `a = ​*"The moon is made of cheese"*​` |
| ​  | `show_regexp(a, ​*/m*/*​)` ​*# => -><-The moon is made of cheese*​ |
| ​  | `show_regexp(a, ​*/Z*/*​)` ​*# => -><-The moon is made of cheese*​ |

### 交替

我们知道竖线是特殊的，因为我们的行分割模式必须用反斜杠转义它。这是因为未转义的竖线，如 `|`，匹配其前面的构造或其后面的构造：

| ​  | `a = ​*"red ball blue sky"*​` |
| ​  | `show_regexp(a, ​*/d&#124;e/*​)` ​*# => r->e<-d ball blue sky*​ |
| ​  | `show_regexp(a, ​*/al&#124;lu/*​)` ​*# => red b->al<-l blue sky*​ |
| ​  | `show_regexp(a, ​*/red ball&#124;angry sky/*​)` ​*# => ->red ball<- blue sky*​ |

这里有一个粗心者容易掉入的陷阱，因为 `|` 的优先级非常低。前面几行中的最后一个示例匹配 `red ball` 或 `angry sky`，而不是 `red ball sky` 或 `red angry sky`。要匹配 `red ball sky` 或 `red angry sky`，你需要使用分组来覆盖默认优先级，`/red (ball|angry) sky/`。

### 分组

你可以使用括号对正则表达式中的项进行分组。组内的所有内容都被视为单个正则表达式。

这里的第一个示例没有分组，匹配一个‘a’后跟一个或多个‘n’。第二个示例使用分组，匹配序列‘an’一次或多次。

| ​  | `show_regexp(​*'banana'*​, ​*/an+/*​)` ​*# => b->an<-ana*​ |
| ​  | `show_regexp(​*'banana'*​, ​*/(an)+/*​)` ​*# => b->anan<-a*​ |
| ​  | `a = ​*'red ball blue sky'*​` |
| ​  | `show_regexp(a, ​*/blue&#124;red/*​)` ​*# => ->red<- ball blue sky*​ |
| ​  | `show_regexp(a, ​*/(blue&#124;red) \w+/*​)` ​*# => ->red ball<- blue sky*​ |
| ​  | `show_regexp(a, ​*/(red&#124;blue) \w+/*​)` ​*# => ->red ball<- blue sky*​ |
| ​  | `show_regexp(a, ​*/red&#124;blue \w+/*​)` ​*# => ->red<- ball blue sky*​ |
| ​  | `show_regexp(a, ​*/red (ball&#124;angry) sky/*​)` ​*# => no match*​ |
| ​  | `a = ​*'the red angry sky'*​` |
| ​  | `show_regexp(a, ​*/red (ball&#124;angry) sky/*​)` ​*# => the ->red angry sky<-*​ |

括号在正则表达式中身兼数职。它们还收集模式匹配的结果。Ruby 计算左括号的数量，并存储每个左括号与其对应的右括号之间部分匹配的结果。你可以在模式的其余部分以及你的 Ruby 程序中使用这个部分匹配。在模式内，序列 `\1` 指代第一个组的匹配，`\2` 指代第二个组，依此类推。在模式外，特殊全局变量 `$1`、`$2` 等具有相同的用途，并且在每次正则表达式匹配时重置，就像 `$~` 一样。

| ​  | `​*/(\d\d):(\d\d)(..)/*​ =~ ​*"12:50am"*​` ​*# => 0*​ |
| ​  | `​*"Hour is #$1, minute #$2"*​` ​*# => "Hour is 12, minute 50"*​ |
| ​  | `​*/((\d\d):(\d\d))(..)/*​ =~ ​*"12:50am"*​` ​*# => 0*​ |
| ​  | `​*"Time is #$1"*​` ​*# => "Time is 12:50"*​ |
| ​  | `​*"Hour is #$2, minute #$3"*​` ​*# => "Hour is 12, minute 50"*​ |
| ​  | `​*"AM/PM is #$4"*​` ​*# => "AM/PM is am"*​ |

如果你使用 `match` 方法返回的 `MatchData` 对象，你可以通过索引获取相应的子模式。这比使用全局魔术变量更常见。

| ​  | `md = ​*/(\d\d):(\d\d)(..)/*​.​**match**​(​*"12:50am"*​)` |
| ​  | `​*"Hour is* ​​*#{*​md[1]​*}*​​*, minute* ​​*#{*​md[2]​*}*​​*"*​` ​*# => "Hour is 12, minute 50"*​ |
| ​  | `md = ​*/((\d\d):(\d\d))(..)/*​.​**match**​(​*"12:50am"*​)` |
| ​  | `​*"Time is* ​​*#{*​md[1]​*}*​​*"*​` ​*# => "Time is 12:50"*​ |
| ​  | `​*"Hour is* ​​*#{*​md[2]​*}*​​*, minute* ​​*#{*​md[3]​*}*​​*"*​` ​*# => "Hour is 12, minute 50"*​ |
| ​  | `​*"AM/PM is* ​​*#{*​md[4]​*}*​​*"*​` ​*# => "AM/PM is am"*​ |




能够在当前匹配的后续部分使用已匹配内容，让你可以查找各种形式的重复：

| | *# 匹配重复字母* |
| --- | --- |
| | `show_regexp('He said "Hello"', /(\w)\1/) # => He said "He->ll<-o"` |

| | *# 匹配重复子串* |
| --- | --- |
| | `show_regexp('Mississippi', /(\w+)\1/) # => M->ississ<-ippi` |

除了使用数字，你还可以使用名称来引用先前匹配的内容。通过在左括号后立即放置 `?<name>` 来为分组命名。随后可以使用 `\k<name>`（或 `\k'name'`）来引用这个命名分组。

`tut_regexp/named_regex_groups_1.rb`

| | *# 匹配重复字母* |
| --- | --- |
| | `str = 'He said "Hello"'` |
| | `show_regexp(str, /(?<char>\w)\k<char>/) # => He said "He->ll<-o"` |

| | *# 匹配重复的相邻子串* |
| --- | --- |
| | `str = "Mississippi"` |
| | `show_regexp(str, /(?<seq>\w+)\k<seq>/) # => M->ississ<-ippi` |

正则表达式中的命名匹配也可以作为局部变量使用，但前提是使用字面量正则表达式，并且该字面量出现在 `=~` 运算符的左侧。（因此，你不能将正则表达式对象赋值给变量，然后将该变量的内容与字符串匹配，并期望局部变量被设置。）

`tut_regexp/named_regex_groups_2.rb`

| | `/(?<hour>\d\d):(?<min>\d\d)(..)/ =~ "12:50am" # => 0` |
| --- | --- |
| | `"Hour is #{hour}, minute #{min}" # => "Hour is 12, minute 50"` |

| | *# 你可以混合使用命名和基于位置的引用* |
| --- | --- |
| | `"Hour is #{hour}, minute #{$2}" # => "Hour is 12, minute 50"` |

最后，命名匹配也可以用作 `MatchData` 实例的索引。

`tut_regexp/named_regex_groups_3.rb`

| | `md = /(?<hour>\d\d):(?<min>\d\d)(..)/.match("12:50am")` |
| --- | --- |
| | `"Hour is #{md[:hour]}, minute #{md[:min]}" # => "Hour is 12, minute 50"` |

正如你在这些示例中看到的，命名分组是一把双刃剑。它们可能使实际的正则表达式看起来更复杂，但也能使使用匹配结果的表达式更清晰。

### 基于模式的替换

我们已经了解了 `sub` 和 `gsub` 如何将字符串的匹配部分替换为其他文本。在之前的示例中，模式总是固定文本，但如果模式包含重复、交替和分组，替换方法同样有效。

| | `a = "quick brown fox"` |
| --- | --- |
| | `a.sub(/[aeiou]/, "*") # => "q*ick brown fox"` |
| | `a.gsub(/[aeiou]/, "*") # => "q**ck br*wn f*x"` |
| | `a.sub(/\s\S+/, "") # => "quick fox"` |
| | `a.gsub(/\s\S+/, "") # => "quick"` |

替换方法可以接受字符串或代码块。如果使用代码块，每个匹配的子串都会传递给代码块，代码块的返回值将被替换到原始字符串中。

| | `a = "quick brown fox"` |
| --- | --- |
| | `a.sub(/^./) { \|match\| match.upcase } # => "Quick brown fox"` |
| | `a.gsub(/[aeiou]/) { \|vowel\| vowel.upcase } # => "qUIck brOwn fOx"` |

也许我们希望将用户输入到 Web 应用程序中的城市名称标准化，即使城市名称包含多个单词。用户可能输入 `NEW YORK`、`new york` 或 `nEw yORk`，而我们希望将其存储为 `New York`。以下方法是一个简单的初步迭代。匹配单词首字符的模式是 `\b\w`——查找一个单词边界后跟一个单词字符。将其与 `gsub` 结合使用，我们就可以处理这些名称：

| | `def mixed_case(name)` |
| --- | --- |
| | `name.downcase.gsub(/\b\w/) { \|first\| first.upcase }` |
| | `end` |
| | `mixed_case("NEW YORK") # => "New York"` |
| | `mixed_case("new york") # => "New York"` |
| | `mixed_case("nEw yORk") # => "New York"` |

正如我们之前看到的，该替换代码块也可以写成 `{ _1.upcase }` 或作为第二个参数写成 `&:upcase`。

| | `def mixed_case(name)` |
| --- | --- |
| | `name.downcase.gsub(/\b\w/, &:upcase)` |
| | `end` |
| | `mixed_case("nEw yORk") # => "New York"` |

你也可以给 `sub` 和 `gsub` 一个哈希作为替换参数，这样它们会查找匹配的分组并使用相应的值作为替换文本：

| | `replacement = { "cat" => "feline", "dog" => "canine" }` |
| --- | --- |
| | `replacement.default = "unknown"` |
| | `"cat and dog".gsub(/\w+/, replacement) # => "feline unknown canine"` |

### 替换中的反斜杠序列

早些时候我们注意到，序列 `\1`、`\2` 等在模式中可用，代表迄今为止匹配的第 _n_ 个分组。相同的序列可以在 `sub` 和 `gsub` 的第二个参数中使用。

| | `puts "fred:smith".sub(/(\w+):(\w+)/, '\2, \1')` |
| --- | --- |
| | `puts "nercpyitno".gsub(/(.)(.)/, '\2\1')` |

*输出：*

| | `smith, fred` |
| --- | --- |
| | `encryption` |

你也可以引用命名分组：

`tut_regexp/named_regex_groups_4.rb`

| | `puts "fred:smith".sub(/(?<first>\w+):(?<last>\w+)/, '\k<last>, \k<first>')` |
| --- | --- |
| | `puts "nercpyitno".gsub(/(?<c1>.)(?<c2>.)/, '\k<c2>\k<c1>')` |

*输出：*

| | `smith, fred` |
| --- | --- |
| | `encryption` |

其他反斜杠序列在替换字符串中也有效：`\&`（上次匹配）、`\+`（上次匹配的分组）、`` \` ``（匹配前的字符串）、`\'`（匹配后的字符串）和 `\\`（字面反斜杠）。

如果你想在替换中包含字面反斜杠，这会变得令人困惑。你的第一次尝试可能是 `str.gsub(/\\/, '\\\\')`。

显然，这段代码试图将 `str` 中的每个反斜杠替换为两个。程序员在替换文本中加倍了反斜杠，知道它们在语法分析中会被转换为 `\\`。但当替换发生时，正则表达式引擎会对字符串进行另一次处理，将 `\\` 转换为 `\`，因此净效果是将每个单反斜杠替换为另一个单反斜杠。你需要写 `gsub(/\\/, '\\\\\\\\')`！

| | `str = 'a\b\c' # => "a\b\c"` |
| --- | --- |
| | `str.gsub(/\\/, '\\\\\\\\') # => "a\\b\\c"` |

但是，利用 `\&` 会被替换为匹配字符串这一事实，你也可以这样写：

| | `str = 'a\b\c' # => "a\b\c"` |
| --- | --- |
| | `str.gsub(/\\/, '\&\&') # => "a\\b\\c"` |

如果你使用 `gsub` 的代码块形式，替换字符串只分析一次（在语法分析阶段），结果就是你想要的：

| | `str = 'a\b\c' # => "a\b\c"` |
| --- | --- |
| | `str.gsub(/\\/) { '\\\\' } # => "a\\b\\c"` |

## 下一步

就是这样！如果你已经读到这里，可以认为自己是正则表达式忍者了。去匹配一些字符串吧。现在我们将更全面地探讨 Ruby 表达式。

版权所有 © 2024, The Pragmatic Bookshelf.

# 第 9 章

表达式

到目前为止，我们在 Ruby 中使用表达式时一直相当随意。毕竟，`a = b + c` 是相当标准的东西。话虽如此，Ruby 表达式与你在 JavaScript、Python 或 Java 中看到的有所不同，其中蕴含着强大的功能和灵活性。即使不阅读本章的任何内容，你也可以编写大量的 Ruby 代码，但那样就不会那么有趣了。



Ruby 的一个首要区别在于，任何能合理返回值的东西都会返回值：几乎所有东西都是表达式。这在实践中意味着什么？

嗯，首先，我们能够将语句链接在一起：

```ruby
a = b = c = 0
[3, 1, 7, 0].sort.reverse # => [7, 3, 1, 0]
```

在 JavaScript 或 Java 等语言中作为语句的代码结构，在 Ruby 中是表达式。例如，`if` 和 `case` 语句都返回最后执行的表达式的值：

```ruby
song_type = if song.mp3_type == MP3::Jazz
             if song.written < Date.new(1935, 1, 1)
               Song::TradJazz
             else
               Song::Jazz
             end
           else
             Song::Other
           end

rating = case votes_cast
         when 0...10 then Rating::SkipThisOne
         when 10...50 then Rating::CouldDoBetter
         else
           Rating::Rave
         end
```

我们将在*if 和 unless 表达式*中更详细地讨论 `if` 和 `case`。

### 运算符表达式

Ruby 拥有基本的运算符集（`+`、`-`、`*`、`/` 等），也有一些令人惊喜的运算符。完整的运算符列表及其优先级在表 19 *Ruby 运算符（从高到低优先级）*中给出。

在 Ruby 中，许多二元运算符是作为方法调用实现的。例如，当你写 `a * b + c` 时，你实际上是在请求 `a` 引用的对象执行 `*` 方法，并传入参数 `b`。然后，你请求该计算结果的对象执行 `+` 方法，并将 `c` 作为参数传入。这与编写以下完全有效的 Ruby 代码相同：

```ruby
a, b, c = 1, 2, 3
a * b + c # => 5
(a.*(b)).+(c) # => 5
```

因为所有东西都是对象，并且因为你可以重新定义实例方法，所以如果你不喜欢得到的答案，你总是可以重新定义基本算术：

```ruby
class Integer
  alias old_plus +

  # 重新定义整数的加法。这是个坏主意！
  def +(other)
    old_plus(other).succ
  end
end

1 + 2 # => 4
a = 3
a += 4 # => 8
a + a + a # => 26
```

这里发生了什么？首先，我们重新打开了 `Integer` 类，以允许在其中进行新的定义，这是我们在*重新打开类*中讨论过的 Ruby 对象模型的一个特性。在类内部，关键字 `alias` 允许你为现有方法赋予一个新名称；在这里，我们将 `+` 方法重命名为 `old_plus`。这里的语法可能看起来很奇怪，因为新名称和旧名称之间只有一个空格。通常，你会使用 `alias`，因为你计划覆盖现有方法，但你希望新方法仍然能够访问原始方法，就像本例中，我们重写了 `+` 以使用 `old_plus`，但添加了 1。

更有用的是，你编写的类可以像内置对象一样参与运算符表达式。例如，左移运算符 `<<` 通常用于表示追加到接收者。

数组支持这一点：

```ruby
a = [1, 2, 3]
a << 4 # => [1, 2, 3, 4]
```

你可以为你的类添加类似的支持：

```ruby
class ScoreKeeper
  def initialize
    @total_score = @count = 0
  end

  def <<(score)
    @total_score += score
    @count += 1
    self
  end

  def average
    fail "No scores" if @count.zero?
    Float(@total_score) / @count
  end
end

scores = ScoreKeeper.new
scores << 10 << 20 << 40
puts "Average = #{scores.average}"
```

*输出：*

```
Average = 23.333333333333332
```

请注意，这段代码中有一个微妙之处——`<<` 方法显式地返回 `self`。它这样做是为了允许在 `scores << 10 << 20 << 40` 这一行中进行方法链式调用。因为每次调用 `<<` 都返回 `scores` 对象，所以你可以再次调用 `<<`，并传入一个新的分数。（数组也以相同的方式实现 `<<`，原因相同。）

除了 `+`、`*` 和 `<<` 等运算符外，使用方括号进行索引也是作为方法调用实现的：

```ruby
some_obj[1, 2, 3]
```

这里你实际上是在 `some_obj` 上调用一个名为 `[]` 的方法，并传入三个参数，等同于 `some_obj.[](1, 2, 3)`。你可以使用以下方式定义此方法：

```ruby
class SomeClass
  def [](p1, p2, p3)
    # ...
  end
end
```

类似地，对元素的赋值是使用 `[]=` 方法实现的。此方法将作为索引传递的每个对象作为其前 n 个参数，将赋值的值作为其最后一个参数：

```ruby
class SomeClass
  def []=(*params)
    value = params.pop
    puts "Indexed with #{params.join(', ')}"
    puts "value = #{value.inspect}"
  end
end

s = SomeClass.new
s[1] = 2
s['cat', 'dog'] = 'enemies'
```

*输出：*

```
Indexed with 1
value = 2
Indexed with cat, dog
value = "enemies"
```

## 命令表达式

如果你将字符串括在反引号（有时称为反勾号）中，或使用分隔形式 `%x{…}`，该字符串将（默认情况下）由底层操作系统作为命令执行。返回的值是该命令的标准输出。换行符不会被剥离，因此你得到的值可能带有尾随的回车或换行符。

```ruby
`date` # => "Thu Nov 2 17:16:02 CDT 2023\n"
`ls`.split[34] # => "irb.md"
%x{echo "hello there"} # => "hello there\n"
```

你可以在命令字符串中使用表达式扩展和所有常用的转义序列：

```ruby
0..3.each do |i|
  status = `dbmanager status id=#{i}`
  # ...
end
```

命令的退出状态在全局变量 `$?` 中可用，也别名为 `Process.last_status`。

在命令表达式的描述中，我们说过反引号中的字符串将“默认情况下”作为命令执行。实际上，该字符串被传递给名为 `` ` ``（单个反引号）的 `Kernel` 方法。如果你愿意，你可以覆盖此方法。此示例使用 `Process.last_status`，其中包含最后运行的外部进程的状态：

```ruby
alias old_backquote `

def `(cmd)
  result = old_backquote(cmd)
  unless Process.last_status.success?
    puts "*** Command #{cmd} failed: status = #{Process.last_status.exitstatus}"
  end
  result
end

print `ls -l /etc/passwd`
print `ls -l /etc/wibble`
```

*输出：*

```
-rw-r--r-- 1 root wheel 8460 Oct 20 02:35 /etc/passwd
ls: /etc/wibble: No such file or directory
*** Command ls -l /etc/wibble failed: status = 1
```

## 赋值

到目前为止，我们在本书中给出的几乎每个示例都涉及赋值。是时候我们对此说点什么了。

赋值语句将其左侧的变量或属性（左值）设置为引用右侧的值（右值）。然后，它将该右值作为赋值表达式的结果返回。这意味着你可以链接赋值，并且可以在一些意想不到的地方执行赋值：

```ruby
a = b = 1 + 2 + 3
a # => 6
```




| ​  | b ​*# => 6*​ |

| ​  | a = (b = 1 + 2) + 3 |

| ​  | a ​*# => 6*​ |

| ​  | b ​*# => 3*​ |

| ​  |  |

| ​  | `File.open(name = gets.chomp)` |

Ruby 有两种基本的赋值形式。第一种是将对象引用赋值给变量或常量。这种赋值形式是语言内置的：

| ​  | instrument = ​*"piano"*​ |

| ​  | MIDDLE_A = 440 |

第二种赋值形式涉及在左侧放置对象属性或元素引用。这些形式很特殊，因为它们是通过调用左值中的方法来实现的，这意味着你可以重写它们。

我们已经了解了如何定义一个可写的对象属性。只需定义一个以等号结尾的方法名。该方法接收赋值的右值作为其参数。我们还看到你可以将 `[]` 定义为一个方法：

[tut_expressions/assignment.rb](http://media.pragprog.com/titles/ruby5/code/tut_expressions/assignment.rb)

| ​  | `class ProjectList` |

| ​  | `def initialize` |

| ​  | @projects = [] |

| ​  | `end` |

| ​  |  |

| ​  | `def projects=(list)` |

| ​  | @projects = list.map(&:upcase) ​*# 将名称列表存储为大写*​ |

| ​  | `end` |

| ​  |  |

| ​  | `def [](offset)` |

| ​  | @projects[offset] |

| ​  | `end` |

| ​  | `end` |

| ​  |  |

| ​  | list = ProjectList.new |

| ​  | list.projects = ​*%w[strip sand prime sand paint sand paint rub paint]*​ |

| ​  | list[3] ​*# => "SAND"*​ |

| ​  | list[4] ​*# => "PAINT"*​ |

如本例所示，这些属性设置方法不必与内部实例变量对应，并且你不需要为每个属性写入器都定义一个属性读取器（反之亦然）。

赋值的值始终是参数的值；方法的返回值会被丢弃。在下面的代码中，`result` 将被设置为 2，即使属性设置器实际返回的是 99。

[tut_expressions/assignment_setter.rb](http://media.pragprog.com/titles/ruby5/code/tut_expressions/assignment_setter.rb)

| ​  | `class Test` |

| ​  | `def val=(val)` |

| ​  | @val = val |

| ​  | `return` 99 |

| ​  | `end` |

| ​  | `end` |

| ​  |  |

| ​  |  |

| ​  |  |

| ​  | t = Test.new |

| ​  | result = (t.val = 2) |

| ​  | result ​*# => 2*​ |

你也可以在 Ruby 中使用 `=>` 运算符翻转赋值的顺序，这有时被称为“向右赋值”，是 Ruby 通用​*模式匹配*​的一个特例。

| ​  | 2 => x |

| ​  | puts x |

*输出：*

| ​  | 2 |

请注意，向右赋值本身的返回值是 `nil`，而不是赋值的值。

### 并行赋值

你可能曾需要编写代码来交换两个变量的值，并通过创建一个临时变量来实现：

| ​  | ​*# C, 或 Java, 或 ...*​ |

| ​  | `int a = 1;` |

| ​  | `int b = 2;` |

| ​  | `int temp;` |

| ​  |  |

| ​  | temp = a; |

| ​  | a = b; |

| ​  | b = temp; |

在 Ruby 中，你可以使用并行赋值更简洁地完成这种交换：

| ​  | a, b = 1, 2 ​*# a=1, b=2*​ |

| ​  | a, b = b, a ​*# b=2, a=1*​ |

Ruby 允许你在赋值右侧有一个逗号分隔的右值列表。一旦 Ruby 在赋值中看到多个右值，并行赋值的规则就会生效。以下是在逻辑层面的描述：解释器内部发生的事情要复杂一些。

当 Ruby 解释并行赋值时，左侧的值会在右侧的值之前被求值。

然后所有右值从左到右被求值，并收集到一个数组中（除非它们本身已经是数组）。这个数组将是整个赋值最终返回的值。

接下来，检查左侧的结果。如果它包含单个元素，则将该数组赋值给该元素。

| a = 1, 2, 3, 4 | #  a=[1, 2, 3, 4] |

| b = [1, 2, 3, 4] | #  b=[1, 2, 3, 4] |

如果左侧包含逗号，Ruby 会将右侧的值与左侧的连续元素进行匹配。多余的元素将被丢弃。

| a, b = 1, 2, 3, 4 | #  a=1,  b=2 |

| c, = 1, 2, 3, 4 | #  c=1 |

### 星号展开与赋值

如果 Ruby 在赋值右侧看到任何星号展开（即，以星号开头的右值），每个星号展开将在求值右值期间、开始向左值赋值之前，被内联展开为其组成值：

| a, b, c, d, e = *(1..2), 3, *[4, 5] | #  a=1,  b=2,  c=3,  d=4,  e=5 |

恰好一个左值可以是星号展开。这使其具有贪婪性——它最终会成为一个数组，该数组将包含尽可能多的对应右值。因此，如果星号展开是最后一个左值，它将吸收在将右值赋值给前面的左值后剩余的所有右值：

| a, *b = 1, 2, 3 | #  a=1,  b=[2, 3] |

| a, *b = 1 | #  a=1,  b=[] |

如果星号展开不是最后一个左值，那么 Ruby 会确保其后的左值都将从赋值右侧的末尾接收右值。星号展开的左值将只吸收足够的右值，以便为每个剩余的左值留下一个。

| *a, b = 1, 2, 3, 4 | #  a=[1, 2, 3],  b=4 |

| c, *d, e = 1, 2, 3, 4 | #  c=1,  d=[2, 3],  e=4 |

| f, *g, h, i, j = 1, 2, 3, 4 | #  f=1,  g=[],  h=2,  i=3,  j=4 |

与方法参数一样，你可以使用原始星号来忽略一些右值：

| first, *, last = 1,2,3,4,5,6 | #  first=1,  last=6 |

### 嵌套赋值

赋值的左侧可以包含一个括号括起来的项列表。Ruby 将这些项视为嵌套赋值语句。它在继续进行更高层次的赋值之前，提取相应的右值并将其赋值给括号中的项。

| a, (b, c), d = 1,2,3,4 | #  a=1,  b=2,  c=nil,  d=3 |

| a, (b, c), d = [1,2,3,4] | #  a=1,  b=2,  c=nil,  d=3 |

| a, (b, c), d = 1,[2,3],4 | #  a=1,  b=2,  c=3,  d=4 |

| a, (b, c), d = 1,[2,3,4],5 | #  a=1,  b=2,  c=3,  d=5 |

| a, (b,*c), d = 1,[2,3,4],5 | #  a=1,  b=2,  c=[3, 4],  d=5 |

### 运算符加赋值

Ruby 提供了一种语法快捷方式，用于对一个值应用操作并立即将该值赋值为新结果：`a = a + 2` 可以写成 `a += 2`。第二种形式在内部被转换为第一种形式。这意味着你在自己的类中定义为方法的运算符会按预期工作：

| ​  | `class List` |

| ​  | `def initialize(*values)` |

| ​  | @list = values |

| ​  | `end` |

| ​  |  |

| ​  | `def +(other)` |

| ​  | @list.push(other) |

| ​  | `end` |

| ​  |  |

| ​  | `end` |

| ​  |  |

| ​  | a = List.new(1, 2) ​*# => [1, 2]*​ |

| ​  | a += 3 ​*# => [1, 2, 3]*​ |

Ruby 没有 C、Java 和 JavaScript 中的自增（`++`）和自减（`–`）运算符。请改用 `+=` 和 `-=` 形式。

## 条件执行

Ruby 有几种不同的机制来实现代码的条件执行；它们应该与其他编程语言类似，但许多都有巧妙的变体。在深入探讨之前，我们需要花一点时间看看布尔表达式。

### 布尔表达式

Ruby 对真值有简单的定义。任何不是 `nil` 或常量 `false` 的值都是真——"cat"、99、0 和 `:a_song`——都被认为是真。空字符串 `""`、空数组 `[]` 和空哈希 `{}` 在 Ruby 中都是真。（你有时会看到 Ruby 程序员将所有假值的集合称为“假值”，将所有真值的集合称为“真值”。）

在本书中，当我们想谈论一般的真或假值时，我们使用常规罗马字体：`true` 和 `false`。当我们想指代实际的常量时，我们写 `true` 和 `false`。




`nil` 被视为假值这一特性非常方便。例如，从文件中读取下一行的 `gets` 方法会在文件末尾返回 `nil`，从而让你能够编写如下循环：

```ruby
while (line = gets)
  # process line
end
```

#### And、Or 和 Not

Ruby 支持所有标准的布尔运算符。关键字 `and` 和运算符 `&&`（逻辑与）在第一个参数为假值时返回该参数；否则，它们会计算并返回第二个参数（这有时被称为短路求值）。

```ruby
nil && 99       # => nil
false && 99     # => false
"cat" && 99     # => 99
```

这两种形式的唯一区别在于优先级——`&&` 运算符的优先级高于 `and`，这意味着在需要选择运算符进行计算时，`&&` 会先被计算，而 `and` 会最后被计算。

```ruby
result = "a" && "b"
result          # => "b"

result = "a" and "b"
result          # => "a"
```

在第一行中，运算符 `&&` 的优先级高于赋值运算，因此它先被计算，返回 `"b"`，结果被设置为 `"b"`，就好像这行代码写成了 `result = ("a" && "b")`。

在第二行中，赋值运算的优先级高于 `and`，因此结果先被设置为 `"a"`，然后 `and` 才被计算，就好像写成了 `(result = "a") and "b"`。整个序列仍然返回 `"b"`，但在第二行中，结果被设置为 `"a"`。我们强烈建议在执行顺序可能模糊或令人困惑时使用括号。

`&&` 和 `and` 运算符仅在两个参数都为真值时才返回真值。

类似地，`or` 和 `||` 除非第一个参数为假值，否则返回第一个参数；如果第一个参数为假值，则计算并返回第二个参数。

```ruby
nil || 99       # => 99
false || 99     # => 99
"cat" || 99     # => "cat"
```

与 `and` 一样，`or` 和 `||` 之间的唯一区别是它们的优先级。有趣的是，`and` 和 `or` 具有相同的优先级，但 `&&` 的优先级高于 `||`。

`and` 和 `or` 的拼写形式可用作一种控制流。`EXPRESSION or exit` 会执行该表达式，无论它有多复杂，并在表达式为真值时返回该值，仅在整个表达式为假时才退出。

一个常见的惯用法是使用 `||=` 仅在变量尚未设置时为其赋值：

```ruby
var ||= "default value"
```

这几乎，但不完全等同于 `var = var || "default value"`。区别在于，如果变量已经设置，则根本不会进行赋值。用伪代码表示，可以写成 `var = "default value" unless var` 或 `var || var = "default value"`。

`not` 和 `!`（逻辑非）返回其操作数的相反值（如果操作数是任何真值则返回假，如果操作数是任何假值则返回真）。而且，是的，`not` 和 `!` 仅在优先级上有所不同。你有时会看到 `!!` 被用作隐式转换为布尔值，因为第一个 `!` 将任何值转换为真或假，第二个 `!` 则反转该值以匹配原始值的布尔状态。团队对于 `!!` 是否是好的风格会有不同的看法，因此请留意这一点。

所有这些优先级规则总结在表 19 Ruby 运算符（从高到低优先级） 中。

#### `defined?` 关键字

`defined?` 关键字在其参数（可以是任意表达式）在当前作用域中未定义时返回 `nil`；否则，它返回该参数的描述。如果参数是 `yield`，并且当前上下文关联了一个代码块，则 `defined?` 返回字符串 `"yield"`。

```ruby
defined? 1           # => "expression"
defined? dummy       # => nil
defined? printf      # => "method"
defined? String      # => "constant"
defined? $_          # => "global-variable"
defined? Math::PI    # => "constant"
defined? a = 1       # => "assignment"
defined? 42.abs      # => "method"
defined? nil         # => "nil"
```

### 比较对象

除了布尔运算符外，Ruby 对象还支持使用 `==`、`===`、`<=>`、`=~`、`eql?` 和 `equal?` 方法进行比较（参见表 3 常用比较运算符）。除了 `<=>` 之外，所有这些方法都在 `Object` 类中定义，但经常被子类重写以提供适当的语义。例如，`Array` 类重写了 `==`，使得两个数组对象在具有相同数量的元素且对应元素相等时才相等。

在 Ruby 代码中看到 `eql?` 或 `equal?` 相对较少。另外，如果你熟悉 JavaScript，请注意三等号 `===` 在 Ruby 中的含义与在 JavaScript 中非常不同。

`==` 和 `=~` 都有否定形式 `!=` 和 `!~`。在计算否定版本时，Ruby 首先查找名为 `!=` 或 `!~` 的方法，如果找到则调用它们。如果未找到，则会调用 `==` 或 `=~`，并对结果取反。

在下面的示例中，Ruby 调用 `==` 方法执行两次比较：

[tut_expressions/equality.rb](http://media.pragprog.com/titles/ruby5/code/tut_expressions/equality.rb)

```ruby
class Type
  def ==(other)
    puts "Comparing self == #{other}"
    other == "value"
  end
end

t = Type.new
p(t == "value")
p(t != "value")
```

*输出：*

```
Comparing self == value
true
Comparing self == value
false
```

如果我们显式定义 `!=`，Ruby 会调用它：

[tut_expressions/negated_equality.rb](http://media.pragprog.com/titles/ruby5/code/tut_expressions/negated_equality.rb)

```ruby
class Type
  def ==(other)
    puts "Comparing self == #{other}"
    other == "value"
  end

  def !=(other)
    puts "Comparing self != #{other}"
    other != "value"
  end
end

t = Type.new
p(t == "value")
p(t != "value")
```

*输出：*

```
Comparing self == value
true
Comparing self != value
false
```

你可以将 Ruby 范围用作布尔表达式。像 `exp1..exp2` 这样的范围在 `exp1` 变为真之前将计算为假。然后范围将计算为真，直到 `exp2` 变为真。

一旦发生这种情况，范围将重置，准备再次触发。

* * *

表 3. 常用比较运算符

| 运算符 | 含义 |
| --- | --- |
| `==` | 测试值是否相等。 |
| `===` | 测试由操作数类型定义的“匹配”。最常用于在 `case` 语句的 `when` 子句中将每个项目与目标进行比较。 |
| `<=>` | 通用比较运算符。根据其接收者小于、等于或大于其参数，返回 -1、0 或 +1。 |
| `<`, `<=`, `>=`, `>` | 小于、小于或等于、大于或等于和大于的比较运算符。 |
| `=~` | 正则表达式模式匹配。 |
| `eql?` | 如果接收者和参数具有相同的类型和相等的值，则返回真。`1 == 1.0` 返回真，但 `1.eql?(1.0)` 为假。 |
| `equal?` | 如果接收者和参数具有相同的对象 ID，则返回真。 |

* * *

### `if` 和 `unless` 表达式

Ruby 中的 `if` 表达式与其他语言中的 `if` 语句非常相似：

```ruby
if artist == "Gillespie" then
  handle = "Dizzy"
elsif artist == "Parker" then
  handle = "Bird"
else
  handle = "unknown"
end
```

如果你将语句写在多行上，`then` 关键字是可选的：

```ruby
if artist == "Gillespie"
```



| ​  | handle = ​*"Dizzy"*​ |

| ​  | ​**elsif**​ artist == ​*"Parker"*​ |

| ​  | handle = ​*"Bird"*​ |

| ​  | ​**else**​ |

| ​  | handle = ​*"unknown"*​ |

| ​  | ​**end**​ |

但是，如果你想让代码布局更紧凑，必须用 `then` 关键字将布尔表达式与后续语句分隔开：

| ​  | ​**if**​ artist == ​*"Gillespie"*​ ​**then**​ handle = ​*"Dizzy"*​ |

| ​  | ​**elsif**​ artist == ​*"Parker"*​ ​**then**​ handle = ​*"Bird"*​ |

| ​  | ​**else**​ handle = ​*"unknown"*​ |

| ​  | ​**end**​ |

你可以有零个或多个 `elsif` 子句，以及一个可选的 `else` 子句。请注意，`elsif` 中间没有字母 `e`。

正如我们之前所说，`if` 语句是一个表达式——它会返回一个值。你不必使用 `if` 语句的返回值，但它有时会派上用场：

| ​  | handle = ​**if**​ artist == ​*"Gillespie"*​ |

| ​  | ​*"Dizzy"*​ |

| ​  | ​**elsif**​ artist == ​*"Parker"*​ |

| ​  | ​*"Bird"*​ |

| ​  | ​**else**​ |

| ​  | ​*"unknown"*​ |

| ​  | ​**end**​ |

Ruby 还提供了 `if` 语句的否定形式：

| ​  | ​**unless**​ volume.​**nil?**​ |

| ​  | play_the_song |

| ​  | ​**end**​ |

`unless` 语句确实支持 `else`，但在这些情况下，切换到 `if` 语句总是更清晰。

最后，Ruby 也支持三元运算符条件表达式，就像在 C、JavaScript 和 Java 中一样：

| ​  | cost = duration > 180 ? 0.35 : 0.25 |

三元表达式会根据问号前的布尔表达式是真还是假，返回冒号前或冒号后表达式的值。在前面的例子中，如果 `duration` 大于三分钟，表达式返回 `0.35`。对于较短的时长，它返回 `0.25`。然后将结果赋值给 `cost`。

### `if` 和 `unless` 修饰符

语句修饰符允许你将条件语句附加到普通语句的末尾：

| ​  | mon, day, year = $1, $2, $3 ​**if**​ date =~ ​*/(\d\d)-(\d\d)-(\d\d)/*​ |

| ​  | puts ​*"a =* ​​*#{*​a​*}*​​*"*​ ​**if**​ $DEBUG |

| ​  | print total ​**unless**​ total.​**zero?**​ |

对于 `if` 修饰符，只有当条件为真时，才会对前面的表达式求值。`unless` 修饰符的工作方式则相反：

| ​  | File.​**foreach**​(​*"/etc/passwd"*​) ​**do**​ &#124;line&#124; |

| ​  | ​**next**​ ​**if**​ line =~ ​*/^#/*​ ​*# 跳过注释*​ |

| ​  | parse(line) ​**unless**​ line =~ ​*/^$/*​ ​*# 不解析空行*​ |

| ​  | ​**end**​ |

### `case` 表达式

Ruby 的 `case` 表达式是一个强大的工具：一个功能增强的多路 `if`。

Ruby 的 `case` 表达式基本上可以写成一系列 `if` 语句。它允许你列出一系列条件，并执行第一个为真的条件对应的语句：

| ​  | ​**case**​ |

| ​  | ​**when**​ song.​**name**​ == ​*"Misty"*​ |

| ​  | puts ​*"Not again!"*​ |

| ​  | ​**when**​ song.​**duration**​ > 120 |

| ​  | puts ​*"Too long!"*​ |

| ​  | ​**when**​ Time.​**now**​.​**hour**​ > 21 |

| ​  | puts ​*"It's too late"*​ |

| ​  | ​**else**​ |

| ​  | song.​**play**​ |

| ​  | ​**end**​ |

末尾的 `else` 子句是可选的，如果前面的表达式都不为真，则执行它。

请注意，标准的 Ruby 风格是将 `when` 语句与父级 `case` 保持在同一级别，而不是缩进。

更常见的是，你可以在 `case` 语句的顶部指定一个目标，每个 `when` 子句列出一个或多个要与该目标进行比较的表达式：

| ​  | ​**case**​ command |

| ​  | ​**when**​ ​*"debug"*​ |

| ​  | dump_debug_info |

| ​  | dump_symbols |

| ​  | ​**when**​ ​*/p\s+(\w+)/*​ |

| ​  | dump_variable($1) |

| ​  | ​**when**​ ​*"quit"*​, ​*"exit"*​ |

| ​  | exit |

| ​  | ​**else**​ |

| ​  | print ​*"Illegal command:* ​​*#{*​command​*}*​​*"*​ |

| ​  | ​**end**​ |

第一个与目标匹配的比较表达式会被求值。同样，`else` 子句是可选的，如果其他子句都不匹配，则执行它。

与 JavaScript 不同，你不需要在每个 `when` 子句中显式地 `break`，Ruby 只会求值第一个匹配的子句的表达式。

与 `if` 一样，`case` 返回最后执行的表达式的值，你可以使用 `then` 关键字将表达式放在与条件同一行：

| ​  | kind = ​**case**​ year |

| ​  | ​**when**​ 1850..1889 ​**then**​ ​*"Blues"*​ |

| ​  | ​**when**​ 1890..1909 ​**then**​ ​*"Ragtime"*​ |

| ​  | ​**when**​ 1910..1929 ​**then**​ ​*"New Orleans Jazz"*​ |

| ​  | ​**when**​ 1930..1939 ​**then**​ ​*"Swing"*​ |

| ​  | ​**else**​ ​*"Jazz"*​ |

| ​  | ​**end**​ |

`case` 表达式通过将目标（`case` 关键字后的表达式）与 `when` 关键字后的每个比较表达式进行比较来工作。这个测试有点特殊，因为它使用了 Ruby 独有的运算符 `===`。请注意，Ruby 的 `===` 与 JavaScript 的不同。Ruby 的意思是“匹配，由左操作数的类型定义”，这与 JavaScript 的“相等且类型相同”运算符不同。

_ 比较 _ `===` _ 目标 _ 是什么意思？这取决于类如何定义它。不同的类为 `===` 定义了不同的有意义的语义。

例如，正则表达式将 `===` 定义为模式匹配：

| ​  | ​**case**​ line |

| ​  | ​**when**​ ​*/title=(.*)/*​ |

| ​  | puts ​*"Title is #$1"*​ |

| ​  | ​**when**​ ​*/track=(.*)/*​ |

| ​  | puts ​*"Track is #$1"*​ |

| ​  | ​**end**​ |

Ruby 类是 `Class` 类的实例。（试着快速说三遍。）`===` 运算符在 `Class` 中定义，用于测试参数是否是接收者或其超类的实例。因此（放弃多态的好处，并让重构之神降临到你身边），你可以测试对象的类：

| ​  | ​**case**​ shape |

| ​  | ​**when**​ Square, Rectangle |

| ​  | ​*# ...*​ |

| ​  | ​**when**​ Circle |

| ​  | ​*# ...*​ |

| ​  | ​**when**​ Triangle |

| ​  | ​*# ...*​ |

| ​  | ​**else**​ |

| ​  | ​*# ...*​ |

| ​  | ​**end**​ |

这个例子展示了 Ruby `case` 语句的另一个语法特性，即如果你有多个比较对应同一个结果，可以将它们放在同一个 `when` 语句中，并用逗号分隔，就像这个例子中对 `Square` 和 `Rectangle` 所做的那样。

`===` 还有一些其他有趣的用法。对于 `Range`，`===` 表示目标在范围内。如果目标在集合中，则 `Set` 是 `===`。`Proc` 通过将目标作为参数调用该过程，并使用该过程返回的任何值的真值来检查 `===`。

### 安全导航

在一系列对象上进行方法调用链是很常见的。例如，你可能想从哈希中检索一个字符串并对其进行其他处理：

| ​  | data[​*:name*​].​**upcase**​ |

只有一个问题：你可能无法知道 `data[:name]` 是返回一个值还是返回 `nil`。如果返回一个值，很好！这行代码按预期工作。如果返回 `nil`，就有问题了，因为 `nil.upcase` 未定义，会引发异常。

因此，检查 `nil` 是一种常见的模式：

| ​  | name = data[​*:name*​] |

| ​  | ​**if**​ name ​**then**​ name.​**upcase**​ ​**else**​ ​**nil**​ ​**end**​ |

这通常用 `&&` 作为快捷方式来写：

| ​  | data[​*:name*​] && data[​*:name*​].​**upcase**​ |

但这个版本有点笨拙，并且需要执行两次获取操作。

为了让这个模式更优雅一些，Ruby 提供了安全导航运算符 `&.`（& 后跟一个点）。你有时会看到这被称为孤独运算符，因为 Matz 认为 & 点组合看起来像一个人孤独地坐着凝视远方。它的工作原理如下：

| ​  | data[​*:name*​]&.​**upcase**​ |




`&.`运算符的工作原理是：如果左侧消息的接收者（本例中为`data[:name]`）为`nil`，则不会发送消息，直接返回`nil`值而不引发异常。如果接收者不是`nil`，则正常处理消息。

这正是我们想要的效果——无论`data[:name]`是`nil`还是非`nil`值，代码都能按预期工作。

安全导航运算符的作用仅限于单条消息。若需继续传递后续消息，则需要使用更多安全导航运算符。

| ​ | `data[:name]&.upcase&.strip&.split` |

安全导航运算符是便捷的语法糖，但不能替代软件设计。当存在大量不确定是否为`nil`的值时，值得思考是否有更优的代码结构方式。

## 循环与迭代器

我们在第 4 章《集合、代码块与迭代器》中已讨论过 Ruby 代码块与迭代器。本节将更深入地探讨 Ruby 的所有循环结构。

### 循环

Ruby 提供了一些基础的内置循环结构，与我们已接触的迭代器结构有所区别。

Ruby 提供的最基本循环是名为`loop`的内置迭代器方法：

```ruby
loop do
  # 代码块 ...
end
```

`loop`迭代器会无限循环执行关联代码块（或至少持续到执行`break`跳出循环，具体方法将在后文说明）。

`while`循环在条件为真时执行循环体零次或多次。例如，以下惯用写法会持续读取输入直至耗尽，并将每行赋值给局部变量`line`：

```ruby
while (line = gets)
  # ...
end
```

`until`循环则相反：它会执行循环体直到条件变为真：

```ruby
until play_list.duration > 60
  play_list.add(song_list.pop)
end
```

与`if`和`unless`类似，这两种循环都可作为语句修饰符使用：

```ruby
a = 1
a *= 2 while a < 100
a # => 128
a -= 10 until a < 100
a # => 98
```

前文提到，范围（range）可作为某种触发器使用：当某事件发生时返回真值，并保持真值直到第二个事件发生。这种特性通常用于循环中。以下示例读取包含前十个序数词（"first"、"second"等）的文本文件，但仅打印从匹配"third"的行开始到匹配"fifth"的行结束的内容：

```ruby
file = File.open("ordinal")
while line = file.gets
  puts(line) if line =~ /third/ .. line =~ /fifth/
end
```

*输出结果：*

```
third
fourth
fifth
```

布尔表达式中范围的起止点本身也可以是表达式。这些表达式会在每次计算整体布尔表达式时被求值。例如，以下代码利用变量`$.`存储当前输入行号的特性，显示前三行以及匹配`/eig/`和`/nin/`之间的行：

```ruby
File.foreach("ordinal") do |line|
  if (($. == 1) || line =~ /eig/) .. (($. == 3) || line =~ /nin/)
    print line
  end
end
```

*输出结果：*

```
first
second
third
eighth
ninth
```

当使用`while`和`until`作为语句修饰符时需注意特殊情况：若被修饰的语句是`begin…end`代码块，无论布尔表达式值如何，代码块内容至少会执行一次：

```ruby
print "Hello\n" while false
begin
  print "Goodbye\n"
end while false
```

*输出结果：*

```
Goodbye
```

### 迭代器

若阅读了前一节开头，您可能会感到沮丧："Ruby 提供基础的内置循环结构"。请勿灰心，亲爱的读者，因为我们有好消息：Ruby 无需复杂的内置循环，因为所有精妙功能都通过 Ruby 迭代器实现。

正如我们将看到的，甚至 Ruby 的`for`循环也是基于 Ruby 迭代器定义的。

Ruby 通过各种内置类中定义的方法，提供与其他语言原始`for`循环等效但更不易出错的功能。

让我们看几个示例：

```ruby
3.times do
  print "Ho! "
end
```

*输出结果：*

```
Ho! Ho! Ho!
```

这种写法能轻松避免栅栏柱错误和差一错误：此循环将精确执行三次。除`times`外，整数可通过调用`downto`和`upto`遍历特定范围，所有数字都可使用`step`进行循环。例如，一个从 0 到 9 的简单"for"循环（在 JavaScript 中写作`for(let i = 0; i < 10; i++)`）可这样实现：

```ruby
0.upto(9) do |x|
  print x, " "
end
```

*输出结果：*

```
0 1 2 3 4 5 6 7 8 9
```

从 0 到 12 步长为 3 的循环可写作：

```ruby
0.step(12, 3) { |x| print x, " " }
```

*输出结果：*

```
0 3 6 9 12
```

类似地，使用`each`方法可轻松遍历数组及其他容器：

```ruby
[ 1, 1, 2, 3, 5 ].each { |val| print val, " " }
```

*输出结果：*

```
1 1 2 3 5
```

一旦类支持`each`方法，即可包含`Enumerable`模块，从而使用该模块提供的附加方法（相关内容在第 6 章《功能共享：继承、模块与混入》中已讨论）。例如，`File`类提供`each`方法，可依次返回文件的每一行。结合`Enumerable`中的`grep`方法，我们可仅遍历以`d`结尾的行：

```ruby
File.open("ordinal").grep(/d$/) do |line|
  puts line
end
```

*输出结果：*

```
second
third
```

### for … in

前文提到 Ruby 唯一的内置循环原语是`while`和`until`。严格来说这并不准确，Ruby 确实有`for`关键字。那么`for`究竟是什么？实际上，`for`是编写`each`循环的另一种方式。

当你编写：

```ruby
for song in playlist
  song.play
end
```

Ruby 会将其转换为类似：

```ruby
playlist.each do |song|
  song.play
end
```

`for`循环与`each`形式的唯一区别在于循环体内定义的局部变量作用域。

`for`可遍历任何响应`each`方法的对象，例如`Array`或`Range`：

```ruby
for i in ['fee', 'fi', 'fo', 'fum']
  print i, " "
end

for i in 1..3
  print i, " "
end

for i in File.open("ordinal").find_all { |line| line =~ /d$/ }
  print i.chomp, " "
end
```

*输出结果：*

```
fee fi fo fum 1 2 3 second third
```

只要类定义了合理的`each`方法，即可使用`for`循环遍历其对象：

```ruby
class Periods
  def each
    yield "Classical"
    yield "Jazz"
    yield "Rock"
  end
end

periods = Periods.new
for genre in periods
  print genre, " "
end
```

*输出结果：*

```
Classical Jazz Rock
```

### break、redo 与 next



循环控制结构 `break`、`redo` 和 `next` 允许你改变循环或迭代器的正常流程。

`break` 会终止紧邻的当前循环；控制权将恢复到代码块之后的语句。`redo` 会从头开始重复当前循环的迭代，但不会重新评估条件或获取迭代器中的下一个元素。`next` 则会跳到循环的末尾，实际上就是开始下一次迭代：

```ruby
while (line = gets)
  next if line.matches?(/^\s*#/) # 跳过注释
  break if line.matches?(/^END/) # 遇到 END 则停止

  # 替换反引号中的内容并重试
  redo if line.gsub!(/`(.*?)`/) { eval($1) }

  # 处理该行 ...
end
```

这些关键字也可以在代码块内使用。虽然你可以将它们与任何代码块一起使用，但当代码块用于迭代时，它们最有意义：

```ruby
i=0
loop do
  i += 1
  next if i < 3
  print i
  break if i > 4
end
```

*输出：*

```
345
```

可以向 `break` 或 `next` 传递一个值。传递给 `break` 的值会在触发 `break` 时作为循环的返回值。传递给 `next` 的值实际上会丢失，虽然你可以向 `next` 传递值，但没有理由这样做。如果一个常规循环没有执行 `break`，其值为 `nil`。

这是一个刻意构造的例子：

```ruby
result = while (line = gets)
  break(line) if line =~ /answer/
end

process_answer(result) if result
```

### 变量作用域、循环与代码块

`while`、`until` 和 `for` 循环是语言内置的，不会引入新的作用域。之前存在的局部变量可以在循环中使用，而循环中创建的任何新局部变量在循环结束后也可用。根据你可能习惯的语言，这看起来可能很正常（Python）、非常奇怪（Java），或者实际上是一个相对清晰的模型（JavaScript）。

代码块（例如 `loop` 和 `each` 使用的代码块）的作用域规则则不同。通常，在这些代码块中创建的局部变量在代码块外部是不可访问的：

```ruby
[1, 2, 3].each do |x|
  y = x + 1
end
[x, y]
```

*输出：*

```
[x, y]
      ^
prog.rb:4:in `<main>': undefined local variable or method `x' for main
(NameError)
```

但是，如果在代码块执行时，已经存在一个与代码块内变量同名的局部变量，那么代码块内将使用这个已存在的局部变量。因此，其值在代码块执行完毕后仍然可用。如下例所示，这适用于代码块中的普通变量，但不适用于代码块的参数：

```ruby
x = "initial value"
y = "another value"
[1, 2, 3].each do |x|
  y = x + 1
end
[x, y] # => ["initial value", 4]
```

请注意，对外部变量的赋值不一定需要被执行。Ruby 解释器只需要看到该变量出现在赋值语句的左侧即可：

```ruby
a = "never used" if false
[99].each do |i|
  a = i
end
a # => 99
```

代码块中的 `a = i` 语句设置了外部变量 `a` 的值，即使 `a = "never used"` 从未执行。

你可以在代码块的参数列表中列出代码块局部变量，并用分号分隔。以下代码没有使用代码块局部变量：

```ruby
square = "yes"
total = 0

[1, 2, 3].each do |val|
  square = val * val
  total += square
end

puts "Total = #{total}, square = #{square}"
```

*输出：*

```
Total = 14, square = 9
```

相比之下，以下代码使用了代码块局部变量，外部作用域中的 `square` 不会受到代码块内同名变量的影响：

```ruby
square = "yes"
total = 0

[1, 2, 3].each do |val; square|
  square = val * val
  total += square
end

puts "Total = #{total}, square = #{square}"
```

*输出：*

```
Total = 14, square = yes
```

如果你担心代码块中变量的作用域问题，可以开启 Ruby 警告，并显式声明你的代码块局部变量。

## 模式匹配

当你处理复杂的数据结构，但只需要使用其中一部分时，通过常规的 `[]` 方法访问结构可能会很笨拙，比如 `movies[:mcu][1][:actors][1][:first_name]`。这种访问方式不仅复杂，而且验证数据是否具有你期望的结构也可能很困难。

在 Ruby 中，模式匹配旨在让这两项任务都变得更容易，它允许你将数据的结构指定为一个模式，并将值赋给与模式匹配的数据部分。请注意，许多编程语言都有称为“模式匹配”的特性，但 Ruby 的实现与其中许多语言有所不同。最相似的似乎是在 Python 中。

Ruby 中的模式匹配将一个目标（可以是任何 Ruby 对象）与一个模式进行比较。模式也是一个 Ruby 对象，但模式还可以包含尚未定义的局部变量的名称。如果目标与模式匹配，则目标会被解构到模式中，并设置这些变量的值。

### 单行模式匹配

Ruby 使用关键字 `in` 将目标与模式匹配。以这种方式使用时，如果目标匹配，表达式返回 `true`，如果不匹配，则返回 `false`。

最简单的模式匹配是值与自身匹配：

```ruby
"banana" in "banana" # => true
"banana" in "apple" # => false
3 in 3 # => true
3 in 5 # => false
2i in 2i # => true
```

在底层，值的模式匹配使用与 `case` 语句相同的 `===` 三等号运算符。这意味着实现了 `===` 的类可以进行更通用的匹配。正如我们之前看到的，一个类与其自身的实例是 `===` 的，正则表达式与其匹配的字符串是 `===` 的，范围与其覆盖的元素是 `===` 的。

因此，我们可以编写以下模式：

```ruby
"banana" in String # => true
"banana" in Integer # => false
"banana" in /b(an+)/ # => true
3 in 1..10 # => true
```

这开始变得有点意思了。

下一步是，你不仅可以匹配标量值，还可以匹配数组和哈希。数组或哈希的每个子元素都可以是一个模式，用于匹配目标中的关联元素。对于数组，数组中的每个元素都必须匹配关联的模式元素。对于哈希，只有模式中的键必须匹配。目标中其他键的存在不会导致匹配失败。如果你想要精确匹配哈希，需要在模式中包含 `nil`。

```ruby
[1, 2, 3] in [Integer, Integer, Integer] # => true
[3, "banana", "apple"] in [1..10, String, /p{2}/] # => true
{name: "Fred", city: "Bedrock"} in {city: String} # => true
{name: "Fred", city: "Bedrock"} in {} # => false
```

最后一行显示空哈希的处理方式不同——空哈希只匹配另一个空哈希。

你可以在数组模式的末尾使用 `*` 来表示剩余部分，也可以在开头使用一个 `*` 来表示“查找模式”，即你在寻找中间的某个元素。



### 变量绑定

模式匹配真正强大的地方在于，你还可以将目标中的值赋给模式中的变量，然后使用这些值。你可以在模式的任何部分添加一个哈希火箭 `=>` 和一个局部变量名，从而在模式中包含一个裸变量：

| | `"value"` **in** `String => a` |
| | `puts a` |

*输出：*

| | `value` |

请注意，`in` 表达式仍然返回 `true`，而变量赋值是一个副作用。

如果你只想要变量赋值，而不关心真值，你可以将 `in` 运算符替换为 `=>`，我们已经看到 `=>` 可以用于向右赋值：

| | `"value" => String => a` |
| | `puts a` |

*输出：*

| | `value` |

如果被赋值的模式部分没有其他模式匹配语法，有一个快捷方式。你可以省略哈希火箭，只放入局部变量名：

| | `"value" in a` |
| | `puts a` |
| | |
| | `"Another value" => b` |
| | `puts b` |

*输出：*

| | `value` |
| | `Another value` |

这里的第二种形式是我们已经见过的向右赋值。这可以用于更复杂的模式：

| | `[1, "potato", 2, "potato"] => [first, String, second, String]` |
| | |
| | `puts "the numbers are #{first} and #{second}"` |

*输出：*

| | `the numbers are 1 and 2` |

对于哈希模式，如果你只是断言键存在，包括将键名赋值给同名的局部变量，有一个更短的快捷方式。

| | `{rank: "Ace", suit: "Hearts"} => {rank:, suit:}` |
| | |
| | `puts "Your card is the #{rank} of #{suit}."` |

*输出：*

| | `Your card is the Ace of Hearts.` |

如果模式不匹配，变量赋值行为在技术上是“未定义的”，以便将来可能进行性能优化。看起来变量会被赋值直到第一个不匹配点，但我们不建议依赖这一点。这个模式赋值了 `first` 但没有赋值 `second`：

| | `[1, "potato", 2, "potato"] in [Integer => first, Integer, Integer => second, String]` |
| | |
| | `puts "the numbers are #{first} and #{second}"` |

*输出：*

| | `the numbers are 1 and` |

如果你在这里使用 `=>` 而不是 `in`，行为会更明确地定义：你会得到一个 `NoMatchingPatternError` 错误，并且两个变量都不会被赋值。

在模式匹配中赋值变量有两个限制。首先，你只能将值赋给局部变量。具体来说，你不能在模式匹配中将值赋给 `@` 实例变量。这似乎与性能和线程安全考虑有关（实际上与前面提到的失败匹配的未定义性能有关），并且很有可能在未来会改变。

其次，你不能在使用 `|` 提供替代模式的模式中进行变量赋值，因为你会得到语法错误。老实说，我们不确定为什么会这样，但我们怀疑这与性能考虑有关。（从技术上讲，如果变量名以 `_` 开头，你可以这样做，但官方文档建议不要依赖这种行为，因为下划线应该表示一个被丢弃的变量。）

### Case 模式匹配

提到模式匹配使用 Ruby 的 `===` 运算符，并且它将目标值与另一个值进行比较，这可能会让你想起 Ruby 的 `case` 语句，见 *case 表达式*，它也使用 `===` 运算符并比较目标值。

事实上，Ruby 确实支持 `case/in` 语句，该语句将目标与一个或多个连续的模式进行模式匹配：

[tut_expressions/pick_a_card_1.rb](http://media.pragprog.com/titles/ruby5/code/tut_expressions/pick_a_card_1.rb)

```ruby
def pick_a_card(cards)
  case cards
  in [*, {rank: "Ace", suit: String => s}, *]
    "You have an Ace! Its suit is #{s}."
  in [*, {rank: r, suit: "Diamonds"}, *]
    "You have a Diamond! Its rank is #{r}."
  in [*, {rank: "Queen", suit:}, *]
    "You have a Queen! Its suit is #{suit}."
  else
    "You have no interesting cards,"
  end
end

puts pick_a_card([
  {rank: "Ace", suit: "Hearts"},
  {rank: "King", suit: "Diamonds"},
  {rank: "Queen", suit: "Clubs"}
])
```

*输出：*

| | `You have an Ace! Its suit is Hearts.` |

`case/in` 语句的工作方式就像我们已经看到的模式匹配一样，是一系列连续的模式匹配。目标变量，在本例中是传递给 `cards` 的卡牌哈希列表，与第一个模式进行匹配。第一个模式是一个查找模式，与第一个键为 `rank`、值为 `"Ace"` 的哈希匹配。模式的其余部分将 `suit` 键中的变量赋值给 `s`，然后该变量在该模式内的所有代码中都是局部的。

如果该模式不匹配，则尝试下一个。在本例中，第二个模式查找 `suit` 为 `"Diamonds"`，我们不期望匹配的 `rank` 有任何特定值，所以我们可以直接将其绑定到 `r`。如果不匹配，第三行展示了变量赋值的另一个快捷方式，这里使用了哈希键快捷方式将 `suit` 赋值给匹配 `rank` 为 `"queen"` 的卡牌的 `suit`。

最终，我们用完了模式。如果有 `else` 子句，则执行 `else` 子句。如果没有，该语句会引发 `NoMatchingPatternError`。期望是 `case` 语句是完整的，并且总是有一个子句可以执行，即使该子句是 `else` 子句。

`case` 语句要么有 `in` 子句，要么有 `when` 子句；你不能在单个语句中混合使用两者。

### 固定值

模式匹配是将数据验证与变量赋值相结合的好方法，但我们仍然缺少拼图的重要一块。在我们之前的卡牌示例中，`pick_a_card` 示例硬编码了它要查找的卡牌等级。但如果你想使用一个现有的值，例如，如果你想传递一个要查找的值，该怎么办？

[tut_expressions/pick_a_card_2.rb](http://media.pragprog.com/titles/ruby5/code/tut_expressions/pick_a_card_2.rb)

```ruby
def pick_a_card(rank_to_look_for, suit_to_look_for, cards)
  case cards
  in [*, {rank: ^rank_to_look_for, suit:}, *]
    "You have a #{rank_to_look_for}! Its suit is #{suit}."
  in [*, {rank:, suit: ^suit_to_look_for}, *]
    "You have a {rank}! Its suit is #{suit_to_look_for}."
  else
```



# Ruby 模式匹配：`^` 操作符与守卫子句

## 基础示例

```ruby
puts pick_a_card("King", "Clubs", [
  {rank: "Ace", suit: "Hearts"},
  {rank: "King", suit: "Diamonds"},
  {rank: "Queen", suit: "Clubs"}
])
```

*输出：*

```
You have a King! Its suit is Diamonds.
```

## `^` 操作符（固定操作符）

上述示例中的新语法是 `^` 操作符，它被称为固定操作符，因为它将一个值“固定”到模式的一部分。没有 `^` 操作符时，Ruby 会将 `rank_to_look_for` 和 `suit_to_look_for` 的使用解释为需要由模式匹配绑定的变量。使用 `^` 操作符时，Ruby 将它们解释为模式中存在的现有值。

与变量赋值不同，你可以固定任何值，包括实例变量 `^@foo` 或全局变量 `^$global`。

你甚至可以固定在模式匹配中较早赋值的局部变量，这使得模式匹配更加强大：

[tut_expressions/pick_a_card_3.rb](http://media.pragprog.com/titles/ruby5/code/tut_expressions/pick_a_card_3.rb)

```ruby
def pick_a_card(cards)
  case cards
  in [*, {rank: }, {rank: ^rank}, *]
    "You have a pair of #{rank}s."
  else
    "You have no interesting cards,"
  end
end

puts pick_a_card([
  {rank: "Ace", suit: "Hearts"},
  {rank: "Ace", suit: "Diamonds"},
  {rank: "Queen", suit: "Clubs"}
])
```

*输出：*

```
You have a pair of Aces.
```

在此示例中，模式 `[*, {rank: }, {rank: ^rank}, *]` 查找匹配项，其中第一个匹配对象使用哈希快捷语法设置 `rank` 局部变量，第二个匹配对象通过使用 `^rank` 固定值来匹配其 `rank` 是否等于现有的 `rank`。

## 固定表达式

你还可以固定一个表达式而不仅仅是简单的值，允许类似这样的操作（我们将 `rank` 属性转换为整数以使其更容易编写，并且我们还按 `rank` 对卡片进行了排序）：

[tut_expressions/pick_a_card_4.rb](http://media.pragprog.com/titles/ruby5/code/tut_expressions/pick_a_card_4.rb)

```ruby
def pick_a_card(cards)
  cards = cards.sort_by { _1[:rank] }
  case cards
  in [{rank:}, {rank: ^(rank + 1)}, {rank: ^(rank + 2)}]
    "You have three consecutive cards"
  else
    "You have no interesting cards,"
  end
end

puts pick_a_card([
  {rank: 7, suit: "Hearts"},
  {rank: 8, suit: "Diamonds"},
  {rank: 9, suit: "Clubs"}
])
```

*输出：*

```
You have three consecutive cards
```

在此示例中，如果第一张卡片有一个 `rank`，第二张卡片的 `rank` 是 `rank + 1`，第三张卡片的 `rank` 是 `rank + 2`，则模式匹配。

固定也适用于单行模式，不限于 `case` 语句中的模式。

## 守卫子句

关于模式，你还可以做另一件事。你可以在模式末尾使用布尔语句添加守卫子句，只有当子句为真时，模式才匹配。

[tut_expressions/pick_a_card_5.rb](http://media.pragprog.com/titles/ruby5/code/tut_expressions/pick_a_card_5.rb)

```ruby
def pick_a_card(cards)
  cards = cards.sort_by { _1[:rank] }
  case cards
  in [{rank:}, {rank: ^(rank + 1)}, {rank: ^(rank+ 2)}] if rank > 6
    "You have three consecutive high cards"
  else
    "You have no interesting cards,"
  end
end

puts pick_a_card([
  {rank: 7, suit: "Hearts"},
  {rank: 8, suit: "Diamonds"},
  {rank: 9, suit: "Clubs"}
])
```

*输出：*

```
You have three consecutive high cards
```

在前面的示例中，子句 `if rank > 6` 将模式限制为仅匹配三张卡片中最低 `rank` 大于 6 的情况。如你所见，作为模式一部分赋值的变量可以在子句中使用。你可以在这里使用 `unless` 代替 `if`，在这种情况下，当 `unless` 子句为假时，模式匹配。

## 自定义模式匹配

到目前为止，我们的“抽一张卡”示例都将卡片数据存储在 Ruby 哈希中，但更可能的是我们希望将它们存储在自己的类中。

此时，我们无法再对我们的卡片类进行模式匹配，因为哈希匹配不再有效：

[tut_expressions/pick_a_card_6.rb](http://media.pragprog.com/titles/ruby5/code/tut_expressions/pick_a_card_6.rb)

```ruby
class Card
  attr_accessor :rank, :suit

  def initialize(rank, suit)
    @rank = rank
    @suit = suit
  end
end

def pick_a_card(cards)
  cards = cards.sort_by(&:rank)
  case cards
  in [{rank:}, {rank: ^(rank + 1)}, {rank: ^(rank+ 2)}] if rank > 6
    "You have three consecutive high cards"
  else
    "You have no interesting cards,"
  end
end

puts pick_a_card([
  Card.new(7, "Hearts"),
  Card.new(8, "Diamonds"),
  Card.new(9, "Clubs")
])
```

*输出：*

```
You have no interesting cards,
```

问题在于 `{rank:}` 不再匹配任何内容，因为 `Card` 不是哈希。

幸运的是，Ruby 提供了一种方法来解决这个问题，`Card` 类可以实现一个名为 `deconstruct_keys` 的方法，该方法返回一个适合模式匹配的哈希版本。

这里我们使用哈希快捷语法来定义我们的 `deconstruct_keys` 方法：

[tut_expressions/pick_a_card_7.rb](http://media.pragprog.com/titles/ruby5/code/tut_expressions/pick_a_card_7.rb)

```ruby
class Card
  attr_accessor :rank, :suit

  def initialize(rank, suit)
    @rank = rank
    @suit = suit
  end

  def deconstruct_keys(keys)
    {rank:, suit:}
  end
end

def pick_a_card(cards)
  cards = cards.sort_by(&:rank)
  case cards
  in [{rank:}, {rank: ^(rank + 1)}, {rank: ^(rank+ 2)}] if rank > 6
    "You have three consecutive high cards"
  else
    "You have no interesting cards,"
  end
end

puts pick_a_card([
  Card.new(7, "Hearts"),
  Card.new(8, "Diamonds"),
  Card.new(9, "Clubs")
])
```

*输出：*

```
You have three consecutive high cards
```

这之所以有效，是因为现在模式匹配是针对 `deconstruct_keys` 返回的哈希运行的。

`deconstruct_keys` 方法接受一个参数，在许多情况下你可以忽略它。该参数的值是模式实际询问的键集，此信息的目的是允许你出于性能原因发送对象的子集。对于简单情况，子集操作可能比创建哈希更昂贵。如果参数为 `nil`，则模式使用 `**` 来请求整个哈希。`deconstruct_keys` 的返回值是任意的，但通常它是对象中数据的哈希表示。



一种类似的方法叫做 `deconstruct`，它允许你的类匹配数组模式。它不接受参数，期望你返回一个表示你实例的数组。我们怀疑使用 `deconstruct` 的类会比使用 `deconstruct_keys` 的类少，因为许多类似乎没有一个具有清晰顺序的数组表示。但如果你确实有一个数据具有清晰有序表示的类，比如日期或笛卡尔点，那么 `deconstruct` 就会很有用。如果一个类同时拥有有用的数组和哈希表示，它可以同时实现 `deconstruct_keys` 和 `deconstruct`。

## 接下来

在本章中，我们介绍了许多不同的 Ruby 表达式，从赋值到数学运算，再到逻辑、循环和模式匹配。接下来，我们将探讨 Ruby 的异常处理，看看当事情出错时该怎么办。

版权所有 © 2024, The Pragmatic Bookshelf.

# 第 10 章

异常

到目前为止，我们一直在“快乐镇”开发代码，这是一个美妙的地方，任何事情都永远不会出错。每个库调用都成功，用户从不输入错误的数据，资源丰富且廉价。嗯，这种情况即将改变。

在现实世界中，错误会发生。好的程序（和程序员）会预见它们并安排优雅地处理它们。这并不总是像听起来那么容易。通常，检测到错误的代码没有上下文来知道该怎么做。例如，在某些情况下尝试打开一个不存在的文件是可以接受的，但在其他时候则是一个致命错误。你的文件处理模块该怎么办？

一种方法是使用返回码来指示错误（例如，Go 语言使用这种模式）。在这种方法中，Ruby 的 `File.open` 方法可以返回某个特定值来表示失败。然后这个值会通过调用例程的层次结构传播回去，直到有人愿意负责处理它。

这种方法的问题在于管理所有这些错误码可能很痛苦。如果一个函数调用 `open`，然后 `read`，最后 `close`，并且每个都可能返回错误指示，那么该函数如何在其返回给调用者的值中区分这些错误码呢？

Ruby 使用异常来帮助解决响应错误的问题。异常允许你将有关错误的信息打包到一个对象中。然后该异常对象会自动沿调用栈向上传播，直到运行时系统找到明确声明知道如何处理该类型异常的代码。

## Exception 类

有关异常的信息封装在 `Exception` 类或其子类的对象中。Ruby 预定义了一个整洁的异常层次结构，完整列表请参见 [`docs.ruby-lang.org/en/master/Exception.html`](https://docs.ruby-lang.org/en/master/Exception.html)。正如我们稍后将看到的，这个层次结构使处理异常变得相当容易。

`Exception` 最重要的子类是 `StandardError`。`StandardError` 异常及其子类代表了你希望在代码中捕获的异常情况。`Exception` 的其他子类由 Ruby 内部或系统级问题引发。几乎所有时候，如果你想捕获异常，你会捕获 `StandardError` 或其子类之一。

当你需要引发异常时，你可以使用内置的 `Exception` 类之一，或者创建自己的异常类。你自己的异常类应该是 `StandardError` 或其子类之一，原因与我们刚才给出的相同。让你的异常成为 `StandardError` 的子类可确保常规 Ruby 进程会适当地捕获它们。

通常，与自定义异常相关的唯一新数据就是它是一个自定义异常，所以你可以用一行代码声明它：

```ruby
class MissingUserError < StandardError; end
```

分号在 Ruby 中很少见，当你在一行中放置多个表达式时，用于分隔它们。这种语法通常用于表示一个除了父类之外没有特定新数据的类。按照惯例，自定义异常类名以 `Error` 结尾。

每个 `Exception` 都关联一个消息字符串和一个堆栈回溯。如果你定义自己的异常，你可以添加额外的信息，请参阅向异常添加信息。

### 处理异常

这是一些简单的代码，使用 `open-uri` 库下载网页内容并逐行写入文件：

[tut_exceptions/fetch_web_page/fetch1.rb](http://media.pragprog.com/titles/ruby5/code/tut_exceptions/fetch_web_page/fetch1.rb)

```ruby
require "open-uri"

URI.open("https://pragprog.com/news/index.html") do |web_page|
  output = File.open("index.html", "w")
  while (line = web_page.gets)
    output.puts line
  end
  output.close
end
```

如果我们在中途遇到致命错误会怎样？我们当然不想将不完整的页面存储到输出文件中。

让我们添加一些异常处理代码，看看它如何提供帮助。要开始异常处理，我们将可能引发异常的代码放在一个 `begin`/`end` 块中，并使用一个或多个 `rescue` 子句来告诉 Ruby 我们想要处理的异常类型。如果我们的代码已经在方法或现有的 Ruby 块中，我们就不需要单独的 `begin`/`end` 块来触发异常处理——该方法或块本身就被视为一个 `begin`/`end` 块。这段代码不在方法中，所以我们需要创建一个显式的 `begin`/`end` 块。

[tut_exceptions/fetch_web_page/fetch2.rb](http://media.pragprog.com/titles/ruby5/code/tut_exceptions/fetch_web_page/fetch2.rb)

```ruby
require "open-uri"

file_name = "index.html"
URI.open("https://pragprog.com/news/#{file_name}") do |web_page|
  output = File.open(file_name, "w")
  begin
    while (line = web_page.gets)
      output.puts line
    end
    output.close
  rescue StandardError
    $stderr.warn "Failed to download #{file_name}: #{$!}"
    output.close
    File.delete(file_name)
    raise
  end
end
```

因为我们在 `rescue` 行中指定了 `StandardError`，所以该子句将处理 `StandardError` 类及其所有子类的异常，这意味着我们不会捕获 Ruby 的内部错误，这是可以的。在错误处理块中，我们报告错误，关闭并删除输出文件，然后重新引发异常。同样值得注意的是，`close` 和 `delete` 调用也可能引发异常，而这些异常在此代码示例中未被捕获。我们稍后会看到一个部分解决方案。

按照惯例，`rescue` 语句的缩进级别与 `begin`/`end` 块相同。

当引发异常时，无论后续的异常处理如何，Ruby 都会将对相关异常对象的引用放入全局变量 `$!` 中。（感叹号可能反映了我们对任何代码都可能导致错误的惊讶。）在前面的示例中，我们使用了 `$!` 变量来格式化错误消息。

在关闭并删除文件之后，我们调用不带参数的 `raise`，这会重新引发当前存储在 `$!` 中的异常。这是一个有用的技术，因为它允许你编写过滤异常的代码，将你无法处理的异常传递给更高层次。这几乎就像为错误处理实现了一个继承层次结构。



你可以在一个方法或 `begin` 块中包含多个 `rescue` 子句，并且每个 `rescue` 子句可以指定要捕获的多个异常。在每个 `rescue` 子句的末尾，你可以给 Ruby 一个局部变量名来接收匹配的异常。大多数人觉得这比到处使用 `$!` 更具可读性：

```ruby
begin
  eval string
rescue SyntaxError, NameError => e
  print "String doesn't compile: " + e
rescue StandardError => e
  print "Error running script: " + e
end
```

Ruby 如何决定执行哪个 `rescue` 子句呢？事实证明，其处理方式类似于 `case` 语句。对于 `begin` 块中的每个 `rescue` 子句，Ruby 会依次将引发的异常与每个参数进行比较。如果引发的异常与某个参数匹配，Ruby 就会执行该 `rescue` 子句的主体并停止查找。匹配是使用 `_parameter_ === $!` 进行的。

这意味着，如果 `rescue` 子句中指定的异常与当前抛出的异常类型相同或是其超类，匹配就会成功。这种比较之所以发生，是因为异常是类，而类本身又是 `Module` 的一种。`===` 方法是为模块定义的，如果操作数的类与接收者相同或是其后代，则返回 `true`。如果你编写一个没有参数列表的 `rescue` 子句，参数默认为 `StandardError`，因此从技术上讲，我们在前面代码中声明 `StandardError` 是多余的。

如果没有 `rescue` 子句匹配，或者异常是在 `begin`/`end` 块之外引发的，Ruby 会沿着调用栈向上移动，在调用者中寻找异常处理程序，然后在调用者的调用者中寻找，依此类推。如果没有任何地方捕获该异常，程序通常会终止。

虽然 `rescue` 子句的参数通常是异常类的名称，但它们也可以是返回 `Exception` 类的任意表达式（包括方法调用）。

### 清理工作

有时你需要保证在代码块结束时执行特定的处理，无论是否引发了异常。例如，你可能在进入块时打开了一个文件，你需要确保在块退出时它总是被关闭。

`ensure` 子句正是做这个的。`ensure` 子句放在最后一个 `rescue` 子句之后，包含一段代码，无论块如何终止，这段代码都会被执行。无论块是正常退出、引发并捕获了异常，还是被未捕获的异常终止，`ensure` 块都会运行：

```ruby
f = File.open("testfile")
begin
  # .. process
rescue
  # .. handle error
ensure
  f.close
end
```

你可能认为 `File.open` 调用应该放在 `begin` 块内部。在这种情况下，将 `File.open` 放在这个 `begin` 块内部会有问题，因为 `open` 本身也可能引发异常。如果异常发生在 `open` 时，你就不想运行 `ensure` 块中的代码，因为那时没有文件可以关闭。

在 `File.open` 的特定情况下，你可以传递一个块参数给该调用，该参数使用异常处理技术来确保文件在块结束时被关闭，如下一个示例所示。（我们在使用块进行事务处理中讨论过这一点。）

```ruby
File.open("testfile") do |f|
  # .. process
end
```

`else` 子句是一个类似的、但不太有用的构造。如果存在，它放在 `rescue` 子句之后、任何 `ensure` 之前。只有当代码主体没有引发任何异常时，才会执行 `else` 子句的主体。

```ruby
f = File.open("testfile")
begin
  # .. process
rescue
  # .. handle error
else
  puts "Congratulations-- no errors!"
ensure
  f.close
end
```

### 重试

有时你可能能够纠正异常的原因。在这些情况下，你可以在 `rescue` 子句中使用 `retry` 语句来重复整个 `begin`/`end` 块。显然，这里存在无限循环的巨大可能性，因此这是一个需要谨慎使用的特性（并且手指要轻轻放在中断键上）。

作为在异常时重试的代码示例，看看下面这个简化的代码，你可能会在网络连接中看到它。

```ruby
attempts = 0
begin
  attempts += 1
  @connection = @remote_server.read_data
rescue TimeOutError
  if @remote_server && attempts < 10 then
    sleep(attempts ** 2)
    retry
  else
    raise
  end
end
```

这段代码尝试从 `@remote_server` 读取数据。如果代码返回 `TimeOutError` 并且 `@remote_server` 存在，代码会休眠一段时间然后重试。它会跟踪尝试次数，延长超时时间，直到最终如果尝试次数过多，它就停止尝试连接并直接引发错误。

## 引发异常

到目前为止，我们一直处于防御状态，处理他人引发的异常。现在是时候扭转局面，主动出击了。是时候引发一些……异常了。

你可以使用 `raise` 方法（或其带有判断意味且较少使用的同义词 `fail`）在代码中引发异常：

```ruby
raise
raise "bad mp3 encoding"
raise InterfaceException, "Keyboard failure"
```

第一种形式只是重新引发当前异常（如果当前不存在异常，则引发 `RuntimeError`）。这用于在将异常传递给调用者之前拦截它的异常处理程序中。

第二种形式创建一个新的 `RuntimeError` 异常，将其消息设置为给定的字符串。然后这个异常会沿着调用栈向上传播。

第三种形式使用第一个参数创建一个异常，然后将关联的消息设置为第二个参数。通常，第一个参数将是 `Exception` 层次结构中的类名，或者是对这些类之一的实例的引用。如果参数是类名，那么 Ruby 将使用不带参数的 `new` 调用来创建一个实例。从技术上讲，这个参数可以是任何响应 `exception` 消息的对象，该消息返回一个对象，使得 `object.kind_of?(Exception)` 为 `true`。

以下是一些典型的 `raise` 使用示例：

```ruby
raise

raise "Missing name" if name.nil?

if i >= names.size
  raise IndexError, "#{i} >= size (#{names.size})"
end

raise ArgumentError, "Name too big", caller
```

在这个例子中，我们展示了可以将堆栈跟踪作为可选的第三个参数添加到 `raise` 方法中。这种用法的效果是从堆栈回溯中移除当前例程，这在库模块中通常很有用。我们使用 `Kernel#caller` 方法来实现这一点，该方法返回当前的堆栈跟踪。能够编辑发送给异常的堆栈跟踪以获得更集中的信息，这就是为什么你有可选的第三个参数。

`Kernel#caller` 方法返回一个包含有关调用栈信息的字符串数组。我们可以通过操作该数组来进一步处理。以下代码通过只传递调用栈的一个子集给新异常，从回溯中移除了两个例程：

```ruby
raise ArgumentError, "Name too big", caller[1..]
```

### 向异常添加信息



你可以定义自己的异常，以携带任何需要从错误发生处传递出去的信息。例如，某些类型的网络错误可能是暂时性的，具体取决于环境。如果发生此类错误且环境合适，你可以在异常中设置一个标志，告诉处理程序可能值得重试该操作。

以下是前一个示例中远程服务器部分可能的样子：

[tut_exceptions/retry_exception.rb](http://media.pragprog.com/titles/ruby5/code/tut_exceptions/retry_exception.rb)

```ruby
class RetryException < RuntimeError
  attr_reader :ok_to_retry

  def initialize(ok_to_retry)
    @ok_to_retry = ok_to_retry
  end
end
```

在代码深处的某个地方，发生了一个暂时性错误：

[tut_exceptions/read_data.rb](http://media.pragprog.com/titles/ruby5/code/tut_exceptions/read_data.rb)

```ruby
def read_data(attempt_count)
  data = @socket.read(512)
  if data.nil?
    raise RetryException.new(attempt_count < 10), "transient read error"
  end
  # .. 正常处理
end
```

我们可能会在调用中这样使用它：

```ruby
attempts = 0
begin
  attempts += 1
  @connection = @remote_server.read_data(attempts)

rescue RetryException => e
  retry if e.okay_to_retry
  raise
end
```

## 使用 Catch 和 Throw

尽管 `raise` 和 `rescue` 的异常机制在事情出错时放弃执行非常有用，但有时在正常处理过程中能够跳出一些深度嵌套的结构也很不错。这就是很少使用的 `catch` 和 `throw` 派上用场的地方。

这是一个简单的例子。以下代码逐个读取单词列表，并将它们添加到一个数组中。完成后，它会以相反的顺序打印数组。但是，如果文件中的任何行不包含有效的单词，我们希望它放弃整个过程。

[tut_exceptions/catch_1.rb](http://media.pragprog.com/titles/ruby5/code/tut_exceptions/catch_1.rb)

```ruby
word_list = File.open("wordlist")
catch(:done) do
  result = []
  while (line = word_list.gets)
    word = line.chomp
    throw :done unless /^\w+$/.match?(word)
    result << word
  end
  puts result.reverse
end
```

`catch` 定义了一个用给定名称（可以是 Symbol 或 String）标记的代码块。该代码块会正常执行，直到遇到 `throw`。

当 Ruby 遇到 `throw` 时，它会沿着调用栈向上回溯，寻找具有匹配符号的 `catch` 代码块。当找到时，Ruby 会将栈展开到该点并终止该代码块。因此，在前面的示例中，如果输入不包含格式正确的行，`throw` 将跳转到相应 `catch` 的末尾，不仅终止 `while` 循环，还会跳过写入反转列表的代码。如果 `throw` 带有可选的第二个参数调用，则该值将作为 `catch` 的返回值。在下一个示例中，我们的单词列表错误地包含了行 *wow*。由于 `throw` 没有第二个参数，相应的 `catch` 返回 `nil`。

[tut_exceptions/catch_2.rb](http://media.pragprog.com/titles/ruby5/code/tut_exceptions/catch_2.rb)

```ruby
word_list = File.open("wordlist")
word_in_error = catch(:done) do
  result = []
  while (line = word_list.gets)
    word = line.chomp
    throw(:done, word) unless /^\w+$/.match?(word)
    result << word
  end
  puts result.reverse
end

if word_in_error
  puts "Failed: '#{word_in_error}' found, but a word was expected"
end
```

*输出：*

```
Failed: 'wow' found, but a word was expected
```

以下示例使用 `throw` 在用户对任何提示输入 `!` 时终止交互：

[tut_exceptions/catchthrow.rb](http://media.pragprog.com/titles/ruby5/code/tut_exceptions/catchthrow.rb)

```ruby
def prompt_and_get(prompt)
  print prompt
  res = readline.chomp
  throw :quit_requested if res == "!"
  res
end

catch :quit_requested do
  name = prompt_and_get("Name: ")
  age = prompt_and_get("Age: ")
  sex = prompt_and_get("Sex: ")
  # ..
  # 处理信息
end
```

如本例所示，`throw` 不必出现在 `catch` 的静态作用域内。

## 下一步

在本章中，我们探讨了如何通过捕获和抛出异常使我们的 Ruby 代码更健壮，你还看到了如何创建可能拥有自己数据的自定义异常类。接下来，我们将讨论代码中异常的一个主要原因：管理输入和输出。

版权所有 © 2024, The Pragmatic Bookshelf.

# 第 11 章：基本输入和输出

Ruby 提供了乍看之下像是两套独立的输入和输出（I/O）例程。第一套是我们迄今为止经常使用的简单接口：

```ruby
print "Enter your name: "
name = gets
```

这整套与 I/O 相关的方法都在 `Kernel` 模块中实现，包括 `gets`、`open`、`print`、`printf`、`putc`、`puts`、`readline`、`readlines` 和 `test`。I/O 方法对所有对象都可用，它们使得编写直接的 Ruby 程序变得简单方便。这些方法通常对标准输入和标准输出进行 I/O，这使得它们对于编写简单任务非常有用。

另一种进行 I/O 的方式，能给你更多控制权，是使用 Ruby 专用的 `IO` 类。

## 什么是 I/O 对象？

Ruby 定义了一个单一的基类 `IO` 来处理输入和输出。这个基类被 `File` 和 `BasicSocket` 类继承，以提供更专门的行为，但原理是相同的。`IO` 对象是 Ruby 程序与某些外部资源之间的双向通道。

在本章中，我们将重点介绍 `IO` 类及其最常用的子类 `File` 类。

## 打开和关闭文件

你可以使用 `File.new` 创建一个新的文件对象：

```ruby
file = File.new("testfile", "r")
# ... 处理文件
file.close
```

该方法的第一个参数是文件名。第二个参数称为模式字符串，它允许你声明是以读取、写入还是两者兼有的方式打开文件。这里我们用 `"r"` 打开了 `testfile` 进行读取。我们也可以使用 `"w"` 表示写入，或 `"r+"` 表示读写。允许的模式的完整列表见表 28，模式值。

你还可以在创建文件时选择性地指定文件权限。打开文件后，我们可以根据需要以及模式字符串的指定来写入和/或读取数据。完成后，作为负责任的软件公民，我们关闭文件，确保所有缓冲数据被写入，并且所有相关资源被释放。

但 Ruby 可以让你的生活稍微轻松一点。`File.open` 方法也可以打开文件。在常规使用中，它的行为类似于 `File.new`。但是，如果你将一个代码块与调用关联起来，`open` 的行为会有所不同（参见使用代码块进行事务处理）。它不是返回一个新的 `File` 对象，而是调用代码块，并将新打开的 `File` 作为参数传递。当代码块退出时，文件会自动关闭。

```ruby
File.open("testfile", "r") do |file|
  # ... 处理文件
end
```



## 读写文件

我们之前用于从标准输入输出进行“简单”I/O 的方法，同样适用于 `File` 对象。因此，`Kernel#gets` 从标准输入（或脚本调用时命令行指定的任何文件）读取一行，而 `File#gets` 则从文件对象读取一行。

例如，我们可以创建一个名为 `copy.rb` 的程序：

[tut_io/copy.rb](http://media.pragprog.com/titles/ruby5/code/tut_io/copy.rb)

```ruby
while (line = gets)
  puts line
end
```

如果我们不带参数运行此程序，它将从控制台读取行并将其复制回控制台。请注意，按下回车键后，每一行都会被回显。（在本例及后续示例中，我们用粗体显示用户输入。）`^D` 是 Unix 系统上的文件结束字符。

```
$ ruby copy.rb
These are lines
These are lines
that I am typing
that I am typing
^D
```

我们也可以在命令行上传递一个或多个文件名。在这种情况下，文件名被传递给标准输入，`Kernel#gets` 将依次从每个文件读取，就像命令行中的所有文件被连接成一个文件一样。从示例代码的顶层目录运行，我们得到：

```
$ ruby code/tut_io/copy.rb code/tut_io/testfile
This is line one
This is line two
This is line three
And so on...
```

我们还有另一种选择。我们可以显式打开文件并使用 `File#gets` 从中读取：

```ruby
File.open("testfile") do |file|
  while line = (file.gets)
    puts line
  end
end
```

*输出：*

```
This is line one
This is line two
This is line three
And so on...
```

除了 `gets`，I/O 对象还定义了一组额外的访问方法，所有这些方法都旨在让我们的生活更轻松。

### 用于读取的迭代器

虽然通常的循环允许你从 IO 流读取数据，但 Ruby 也定义了一些特定任务的迭代器。`each_byte` 方法从 IO 对象（本例中是 `File` 类型的对象）调用一个代码块，并传入下一个 8 位字节。`Integer#chr` 方法将整数转换为对应的 ASCII 字符：

```ruby
File.open("testfile") do |file|
  file.each_byte.with_index do |ch, index|
    print "#{ch.chr}:#{ch} "
    break if index > 10
  end
end
```

*输出：*

```
T:84 h:104 i:105 s:115 :32 i:105 s:115 :32 l:108 i:105 n:110 e:101
```

`IO#each_line` 方法用文件中的每一行调用代码块。在下一个示例中，我们将使用 `String#dump` 使原始换行符可见，该方法返回带转义字符的双引号字符串，这样你就可以看到我们没有作弊：

```ruby
File.open("testfile") do |file|
  file.each_line { |line| puts "Got #{line.dump}" }
end
```

*输出：*

```
Got "This is line one\n"
Got "This is line two\n"
Got "This is line three\n"
Got "And so on...\n"
```

`each_line` 方法在每行数据的末尾包含行结束符。这就是为什么你在上一个示例的输出中看到 `\n` 字符。不过，你不必使用 `\n` 作为分隔符。你可以向 `each_line` 传递一个参数，即任何字符序列。该方法将使用该参数作为行分隔符，并相应地分割输入，在每行数据的末尾返回分隔符。在下一个示例中，我们将使用字符 `e` 作为行分隔符：

```ruby
File.open("testfile") do |file|
  file.each_line("e") { |line| puts "Got #{ line.dump }" }
end
```

*输出：*

```
Got "This is line"
Got " one"
Got "\nThis is line"
Got " two\nThis is line"
Got " thre"
Got "e"
Got "\nAnd so on...\n"
```

如果你将迭代器的概念与自动关闭代码块的特性结合起来，你就得到了 `IO.foreach`，或者子类方法 `File.foreach`。此方法接受 I/O 源的名称，打开它进行读取，为文件中的每一行调用一次迭代器，然后自动关闭文件：

```ruby
File.foreach("testfile") { |line| puts line }
```

*输出：*

```
This is line one
This is line two
This is line three
And so on...
```

或者，如果你愿意，你可以将整个文件检索到一个字符串中：

```ruby
str = IO.read("testfile")
str.length # => 66
str[0, 30] # => "This is line one\nThis is line "
```

或者检索到一个行数组中：

```ruby
arr = IO.readlines("testfile")
arr.length # => 4
arr[0] # => "This is line one\n"
```

不要忘记，在不确定的世界里，I/O 永远不是确定的——大多数错误都会引发异常，你应该准备好捕获它们并采取适当的措施。

### 写入文件

到目前为止，我们一直在愉快地调用 `puts` 和 `print`，传递任何对象并相信 Ruby 会做正确的事情（当然，它确实做到了）。但它到底在做什么呢？

除了少数例外，你传递给 `puts` 或 `print` 的每个对象都会通过调用该对象的 `to_s` 方法转换为字符串。如果由于某种原因 `to_s` 方法没有返回有效的字符串，则会创建一个包含对象类名和 ID 的字符串，类似于 `<ClassName:0x123456>`。此示例打开一个文件进行写入（注意模式字符串是 `"w"`），然后读取文件并将其内容打印到 `STDOUT`。与其他 Kernel 方法一样，有一个等效的 `IO#puts` 可以使用。

```ruby
File.open("output.txt", "w") do |file|
  file.puts "Hello"
  file.puts "1 + 2 = #{1+2}"
end

puts File.read("output.txt")
```

*输出：*

```
Hello
1 + 2 = 3
```

`puts` 和 `print` 之间有一个细微的区别。`puts` 方法在输出后插入换行符，除非输出已经以换行符结尾，但 `print` 不会。

“每个对象调用其 `to_s` 方法”的规则有两个例外。`nil` 对象将打印为空字符串，传递给 `puts` 的数组将被写入，就好像其每个元素依次单独传递给 `puts` 一样。

更一般地说，我们有 `File#write`，它将其参数写入文件，使用 `to_s` 将非字符串转换为字符串。区别在于 `write` 返回写入文件的字节数，而 `puts` 返回 `nil`。

```ruby
File.open("output.txt", "w") do |file|
```




| ​  | `file.write "Hello"` |

| ​  | `file.write "1 + 2 = #{1+2}"` |

| ​  | `end` |

| ​  |  |

| ​  | `puts File.read("output.txt")` |

*输出结果：*

| ​  | Hello1 + 2 = 3 |

如果你想写入二进制数据，并且不希望 Ruby 对其进行处理怎么办？通常，你可以直接使用 `print` 并传入一个包含要写入字节的字符串。如果你确实需要底层 I/O 例程，也可以使用它们（请参阅 [`docs.ruby-lang.org/en/master/IO.html#method-i-sysread`](https://docs.ruby-lang.org/en/master/IO.html#method-i-sysread) 中关于 `sysread` 和 `syswrite` 的文档）。

那么，如何将二进制数据放入字符串中呢？三种常见方法是使用字面量、逐字节添加，或者使用 `Array#pack`，后者接受一个数据数组并将其打包成字符串。

| ​  | `str1 = "\001\002\003" # => "\u0001\u0002\u0003"` |

| ​  | `str2 = ""` |

| ​  | `str2 << 1 << 2 << 3 # => "\u0001\u0002\u0003"` |

| ​  | `[1, 2, 3].pack("c*") # => "\x01\x02\x03"` |

第一个示例使用转义序列将原始字节放入字符串，第二个示例使用铲子运算符逐个添加数字，第三个示例使用 `Array#pack`。参数 `c*` 表示数组的所有元素都应作为 8 位无符号值进行转换。

#### 查找文件

Ruby 提供了一些实用方法来帮助你查找文件。通常，当你搜索文件时，路径名是相对于调用脚本的目录的，但在大型代码库中，这不太可能是你正在编写代码的文件。

为了帮助你定位，Ruby 提供了 `__FILE__`，它始终包含其所在文件的相对名称，以及 `__dir__`，它包含该文件的绝对路径名。`File.realpath` 返回文件的绝对路径，因此 `File.realpath(__FILE__)` 会给你当前文件的绝对路径。这意味着 `__dir__` 等同于 `File.dirname(File.realpath(__FILE__))`。

你可能想知道为什么 `__FILE__` 是大写的，而 `__dir__` 不是。从技术上讲，`__FILE__` 是一个保留字（不完全是常量，但很接近），而 `__dir__` 是 `Kernel` 的一个方法。这算不上什么解释，但这是我们所知道的。

使用 `realpath` 的一种方式是弄清楚 Ruby 将什么视为基础路径。你可能尝试执行类似 `File.open("local.txt")` 的操作，结果 Ruby 告诉你 `local.txt` 不存在。在这种情况下，添加一个调试语句，如 `puts File.realpath("local.txt")`，将大大帮助你了解 Ruby 认为它正在查找的位置。

#### 使用流进行 I/O

> 就像你可以使用 `<<` 运算符将对象追加到数组一样，你也可以将对象追加到输出 IO 流：

| ​  | `endl = "\n"` |

| ​  | `$stdout << 99 << " red balloons" << endl` |

*输出结果：*

| ​  | 99 red balloons |

同样，`<<` 方法在打印参数之前使用 `to_s` 将其转换为字符串。

使用 `<<` 运算符确实有一些很好的理由。因为其他类（如 `String` 和 `Array`）也实现了具有类似语义的 `<<` 运算符，所以你通常可以编写使用 `<<` 追加内容的代码，而无需关心它是添加到数组、文件还是字符串。这种灵活性也使得单元测试变得容易。我们将在第 21 章 Ruby 风格 中更详细地讨论这个想法。

#### 使用字符串进行 I/O

有时你需要处理假设正在从一个或多个文件读取或写入的代码。但你有一个问题：数据不在文件中。也许它可以通过远程网络调用获得，或者它已作为命令行参数传递给你。或者你可能正在运行单元测试，并且不想更改真实的文件系统。

`StringIO` 对象应运而生。它们的行为类似于其他 I/O 对象，但它们读写的是字符串，而不是文件。如果你打开一个 `StringIO` 对象进行读取，你需要提供一个字符串。`StringIO` 对象上的所有读取操作随后都从该字符串读取。同样，当你想写入 `StringIO` 对象时，你需要传递一个要填充的字符串。

| ​  | `require "stringio"` |

| ​  |  |

| ​  | `ip = StringIO.new("now is\nthe time\nto learn\nRuby!")` |

| ​  | `op = StringIO.new("", "w")` |

| ​  |  |

| ​  | `ip.each_line do |line|` |

| ​  | `op.puts line.reverse` |

| ​  | `end` |

| ​  | `op.string # => "\nsi won\n\nemit eht\n\nnrael ot\n!ybuR\n"` |

## 与网络通信

Ruby 精通大多数互联网协议，无论是底层还是高层。

对于那些喜欢在网络层面深入探索的人来说，Ruby 在 `socket` 库（[`docs.ruby-lang.org/en/master/Socket.html`](https://docs.ruby-lang.org/en/master/Socket.html)）中提供了一组类。这些类让你能够访问 TCP、UDP、SOCKS 和 Unix 域套接字，以及你的架构支持的任何其他套接字类型。该库还提供了辅助类，使编写服务器变得更容易。这是一个简单的程序，它使用 HTTP OPTIONS 请求从本地 Web 服务器获取关于我们用户网站的信息：

[tut_io/socket.rb](http://media.pragprog.com/titles/ruby5/code/tut_io/socket.rb)

| ​  | `require "socket"` |

| ​  |  |

| ​  | `client = TCPSocket.open("127.0.0.1", "www")` |

| ​  | `client.send("OPTIONS /~dave/ HTTP/1.0\n\n", 0) # 0 表示标准数据包` |

| ​  | `puts client.readlines` |

| ​  | `client.close` |

在更高层次上，“lib/net”库模块集提供了一组应用层协议（目前包括 FTP、HTTP、HTTPS、IMAP、POP 和 SMTP）的处理器。例如，以下程序列出了本书主页上显示的图片。（为节省空间，我们只显示前三张。）

[tut_io/networking.rb](http://media.pragprog.com/titles/ruby5/code/tut_io/networking.rb)

| ​  | `require "net/http"` |

| ​  |  |

| ​  | `uri = URI("https://pragprog.com/titles/ruby5/programming-ruby-3-2-5th-edition/")` |

| ​  | `Net::HTTP.start(` |

| ​  | `"pragprog.com",` |

| ​  | `Net::HTTP.https_default_port,` |

| ​  | `use_ssl: true` |

| ​  | `) do |http|` |

| ​  | `request = Net::HTTP::Get.new(uri)` |

| ​  | `response = http.request(request)` |

| ​  | `if response.code == "200"` |

| ​  | `puts response.body.scan(/<img class=".*?" src="(.*?)"/m).uniq[0, 3]` |

| ​  | `end` |

| ​  | `end` |

*输出结果：*

| ​  | /titles/ruby5/programming-ruby-3-2-5th-edition/ruby5-beta-250.jpg |

| ​  | /img/pdf_icon.png |

| ​  | /titles/rails7/agile-web-development-with-rails-7/rails7-125.jpg |

这个例子可以显著改进。特别是，它在错误处理方面做得不多。它应该报告“未找到”错误（臭名昭著的 404），并且应该处理重定向（当 Web 服务器为客户端提供所请求页面的替代地址时会发生这种情况）。

我们可以将其提升到更高的层次。通过将 `open-uri` 库引入程序，`URI.open` 方法可以识别文件名中的 `http://` 和 `ftp://` URL。不仅如此——它还会自动处理重定向。

[tut_io/networking_2.rb](http://media.pragprog.com/titles/ruby5/code/tut_io/networking_2.rb)

| ​  | `require "open-uri"` |

| ​  |  |

| ​  | `url = "https://pragprog.com/titles/ruby5/programming-ruby-3-3-5th-edition/"` |

| ​  | `URI.open(url) do |f|` |

| ​  | `puts f.read.scan(/<img class=".*?" src="(.*?)"/m).uniq[0,3]` |

| ​  | `end` |

*输出结果：*

| ​  | /titles/ruby5/programming-ruby-3-3-5th-edition/ruby5-beta-250.jpg |

| ​  | /img/pdf_icon.png |

| ​  | /titles/rails7/agile-web-development-with-rails-7/rails7-125.jpg |

## 下一步




在本章中，我们既了解了 Ruby 简单的 I/O 库——它作为 Kernel 模块中的一系列方法实现，也了解了`IO`类及其子类中更复杂的 I/O 方法。我们还学习了如何读写数据。

I/O 的一个常见问题是它速度慢且会阻塞程序。一个常见的解决方法是使用线程，让程序能够同时执行多项任务。接下来，让我们看看 Ruby 提供的一些线程选项。

版权所有 © 2024, The Pragmatic Bookshelf.

# 第 12 章：线程、纤程与 Ractor

能够同时处理多件事非常有用。当计算机程序需要等待某个任务完成时（例如向一个响应缓慢的服务器发起 API 调用），多任务处理允许它将控制权交给另一个任务，在等待期间执行其他有用的工作。当计算机拥有多个 CPU 时——如今，这几乎意味着所有计算机——程序可以将任务分配到多个 CPU 上执行。通过这种方式，你可以获得巨大的速度提升。

能够进行多任务处理也相当复杂。当程序执行多任务时，一个任务可能会改变另一个任务正在使用的数据状态，从而导致另一个任务对数据的理解可能不再正确。当程序执行多任务时，其任务可能会争夺对有限资源（如文件系统）的访问权，甚至可能覆盖彼此的更改。人们在预测即使是稍微复杂的线程场景的影响方面也出了名的不擅长，因此意外的错误情况确实是一个问题。

在编写同时执行多项任务的程序时，每个“任务”被称为一个线程，目标是实现线程安全，这意味着无论线程以何种顺序执行，代码都能正确运行。在某些情况下，操作顺序很重要。例如，如果两个线程正在写入一个日志文件，而最后一个线程不是追加到日志文件，而是覆盖了第一个线程的内容，那么日志文件的最终内容将取决于哪个线程先执行。这被称为竞态条件，它是有害的，因为它可能导致难以诊断的错误。

实现线程安全的关键是避免在线程之间共享数据或状态信息，尤其是当这些数据可以被一个线程在另一个线程不知情的情况下修改时。但有时你必须共享信息，例如访问公共数据库。在这种情况下，你需要使用一些机制来限制对共享资源的访问，确保一次只有一个线程可以访问它们。

历史上，Ruby 程序有一个全局解释器锁（GIL），它确保在任何时间点 Ruby 实际上只执行一个线程。GIL 是 Ruby 保护线程安全的一种方式。由于一次只能运行一个线程，Ruby 内部的共享全局资源会自动受到保护，不会在你的线程背后被更改。你仍然可以获得让一个线程在其他线程被阻塞时接管执行的优势。但是，你无法利用（例如）单个 Ruby 解释器的多个并行 CPU（Ractor 库除外）。希望利用多个 CPU 的 Ruby 安装通常会运行多个 Ruby 解释器，这些解释器通过外部数据源或消息系统进行通信。（有一个相对较新的 Ruby 构造可以绕过这个问题——称为 Ractor——我们将在本章末尾讨论。）

在本章中，我们将探讨 Ruby 不同的线程抽象，这些抽象允许你组织程序，使其不同部分可以明显“同时”运行。`Thread`类是 Ruby 中多线程行为的基本单元。Ruby 还允许你将进程生成到底层操作系统，并对这些进程进行多线程处理。纤程是一种额外的抽象，它允许你挂起程序的一部分执行，然后运行其他部分。最后，Ractor 库允许你绕过 GIL，使用 Ruby 实现真正的多线程。

让我们从`Thread`类开始，它是 Ruby 多线程行为的基础。

## 使用 Thread 进行多线程

Ruby 中用于同时执行两项任务的最低级机制是使用`Thread`类。虽然线程理论上可以利用单个处理器中的多个处理器或多个核心，但有一个主要问题。许多 Ruby 扩展库不是线程安全的，因为它们期望受到 GIL 的保护。因此，Ruby 使用原生操作系统线程，但一次只操作一个线程。除非你使用 Ractor 库，否则你永远不会看到同一应用程序中的两个线程真正并发地运行 Ruby 代码。相反，你会看到一个线程在忙于执行 Ruby 代码，而另一个线程在等待 I/O 操作。

### 创建 Ruby 线程

下面的代码是一个简单的例子。它并行下载一组网页。对于代码被要求下载的每个 URL，它都会创建一个单独的线程来处理 HTTP 事务：

[tut_threads/fetcher.rb](http://media.pragprog.com/titles/ruby5/code/tut_threads/fetcher.rb)

```ruby
require "net/http"

pages = %w[www.rubycentral.org www.pragprog.com www.google.com]

threads = pages.map do |page_to_fetch|
  Thread.new(page_to_fetch) do |url|
    http = Net::HTTP.new(url, 80)
    print "Fetching: #{url}\n"
    response = http.get("/")
    print "Got #{url}: #{response.message}\n"
  end
end
threads.each { |thread| thread.join }
print "We're done here!\n"
```

结果大致如下：

```
Fetching: www.rubycentral.org
Fetching: www.pragprog.com
Fetching: www.google.com
Got www.google.com: OK
Got www.pragprog.com: Moved Permanently
Got www.rubycentral.org: OK
We're done here!
```

让我们更详细地看看这段代码，因为这里发生了一些微妙的事情。

新线程是通过`Thread.new`调用创建的。`Thread.new`调用接收一个代码块，该代码块包含要在新线程中运行的代码。在我们的例子中，该代码块使用`net/http`库从传递给线程的 URL 获取页面。一旦线程被创建，它就可以被操作系统调度执行，至少在这段代码中，我们无法直接控制线程何时运行。

这段代码使用`map`调用从要访问的站点列表中创建三个新线程，并将这些线程存储在一个数组中。线程与 Ruby 中的其他所有东西一样，是可以赋值给变量、从代码块或方法返回以及作为参数传递的对象。

我们的输出跟踪显示这些获取操作是并行进行的，因为所有三个“Fetching”语句都发生在任何“Got”语句之前。大致上，发生的情况是：第一个线程被创建，被调度获得控制权，发出 HTTP 请求，然后在等待响应时被阻塞。控制权返回给主程序，主程序立即创建第二个线程，依此类推。线程的创建比 HTTP 请求快得多，因此即使考虑到创建线程的开销，通常所有三个线程都会在任何一个线程返回之前创建完成。

需要明确的是，我们的讨论在两种意义上使用了“block”这个词：一种意思是“一段 Ruby 代码”，另一种意思是“因等待响应而停滞”。

当我们创建线程时，我们将所需的 URL 作为参数传递给代码块，作为`url`，即使相同的值已经作为`page_to_fetch`在代码块外部可用。我们为什么要这样做？答案与线程安全以及线程如何共享值有关。



一个线程会共享所有在它启动时已存在且可用的全局变量、实例变量和局部变量。尽管罗杰斯先生说过分享总是好的，但情况并非总是如此。在这个例子中，所有三个线程都共享在 `Thread.new` 块外部定义的变量 `page_to_fetch`。第一个线程启动时，`page_to_fetch` 被设置为 `"www.rubycentral.org"`。与此同时，创建线程的循环仍在继续运行。第二次循环时，`page_to_fetch` 被设置为 `"pragprog.com"`。如果第一个线程尚未完成使用 `page_to_fetch` 变量，它会突然开始使用这个新值。在我们的例子中，这很可能表现为：在实际的 `http.get` 命令中使用了一个值，然后在线程被阻塞时值发生了变化，接着在下一行的 `print` 语句中又使用了另一个不同的值。这至少会让人感到困惑。这类错误很难追踪。

然而，在线程块内创建的局部变量才是真正属于该线程的局部变量——每个线程都会有这些变量的独立副本。在我们的例子中，变量 `url` 会在创建线程时被设置，每个线程都会有自己独立的页面地址副本。你可以通过 `Thread.new` 向块传递任意数量的参数，这些方法的参数会成为块的参数。

这段代码也说明了一个陷阱。在循环内部，线程使用 `print` 而不是 `puts` 来输出消息。为什么？因为 `puts` 在幕后将其工作分为两部分：它先写入其参数，然后写入一个换行符。在这两步之间，一个线程可能会被调度执行，导致输出交错。而使用 `print` 并传入一个已经包含换行符的字符串，就可以避免这个问题。

### 操作线程

在我们程序的倒数第二行，我们对每个线程调用了 `join`，这里还涉及另一个微妙之处。

当一个 Ruby 程序终止时，所有线程都会被杀死，无论它们处于什么状态。由于我们无法控制任何内部创建的线程的调度，这个程序很容易在到达末尾时，一个或多个线程仍在等待响应。程序会终止，而我们永远无法得到那些响应。

你可以通过调用特定线程的 `Thread#join` 方法来等待该线程完成。调用 `join` 方法的线程——在我们的例子中，就是原始程序——会阻塞，直到接收到 `join` 调用的线程完成。子线程已经独立运行，但通过 `join` 重新加入父线程，以便父线程可以继续前进。

通过在每个请求的线程上调用 `join`，你可以确保在终止主程序之前，所有三个请求都已完成。我们可以在代码中看到这一点，因为“我们完成了”的 `print` 语句总是在所有三个线程完成之后才执行。即使 `join` 方法是一个接一个调用的，子线程执行的顺序和速度最终并不重要，因为主线程会等待所有它们完成。

`join` 方法通常返回线程本身。如果你不想永远阻塞，可以给 `join` 一个超时参数——如果超时在进程终止前到期，`join` 调用会返回 `nil`。超时到期实际上并不会终止线程，但它允许调用线程继续执行，这可能意味着程序会在进程完成之前结束。`join` 的另一个变体方法 `Thread#value`，返回线程执行的最后一条语句的值。`value` 方法没有超时参数。

除了 `join`，还有一些其他便捷的例程用于操作线程。当前线程始终可以通过 `Thread.current` 访问。你可以使用 `Thread.list` 获取所有线程的列表，它返回一个包含所有可运行或已停止的 `Thread` 对象的列表。你可以使用 `Thread#exit`（别名为 `kill` 和 `terminate`）来停止一个线程。

要确定特定线程的状态，你可以使用 `Thread#status` 和 `Thread#alive?`。`status` 方法在线程正常执行时返回 `"run"`，在它被暂停或阻塞时返回 `"sleep"`，在它正在被终止的过程中返回 `"aborting"`。如果线程正常结束，它返回 `false`；如果线程异常终止，它返回 `nil`。`alive?` 方法在状态为 `"run"` 或 `"sleep"` 时返回 `true`。

你可以使用 `Thread#priority=` 来调整线程的优先级。高优先级的线程会在低优先级的线程之前运行，尽管操作系统可以自由忽略此设置。

### 线程变量

一个线程通常可以访问在其创建时作用域内的任何变量。包含线程代码的块内的局部变量是线程的局部变量，不会被共享。但如果你需要可以被其他线程（包括主线程）访问的每线程变量怎么办？`Thread` 类提供了一种机制，允许按名称创建和访问线程局部变量。你可以将线程对象视为一个 `Hash`，使用 `[]=` 写入元素，使用 `[]` 读取它们。真正的线程局部变量可以使用 `Thread.thread_variable_get` 和 `Thread.thread_variable_set` 访问。

在下面的示例中，每个线程将变量 `count` 的当前值记录在一个键为 `mycount` 的线程局部变量中。为此，代码在索引线程对象时使用了符号 `:mycount`：

[tut_threads/thread_variables.rb](http://media.pragprog.com/titles/ruby5/code/tut_threads/thread_variables.rb)

```ruby
count = 0
threads = 10.times.map do
  Thread.new do
    sleep(rand(0.1))
    Thread.current[:mycount] = count
    count += 1
  end
end

threads.each do |t|
  t.join
  print t[:mycount], ", "
end
puts "count = #{count}"
```

*输出：*

```
7, 0, 8, 6, 5, 4, 1, 9, 3, 2, count = 10
```

主线程等待子线程完成，然后打印该线程的 `count` 值。为了增加趣味性，我们使用 `rand(0.1)` 让每个线程在记录值之前等待一个随机的时间，这样我们就无法预测线程完成的顺序。

这段代码中存在一个微妙的竞争条件。当两个或多个代码片段（或硬件）试图访问某个共享资源，并且结果取决于它们执行的顺序时，就会发生竞争条件。在这个例子中，一个线程可能将其 `mycount` 变量的值设置为 `count`，但在它有机会增加 `count` 之前，该线程被调度出去，另一个线程重用了相同的 `count` 值。这些问题可以通过同步对共享资源（如 `count` 变量）的访问来解决（参见通过互斥进行同步）。

### 线程与异常

如果一个线程引发了一个未处理的异常，接下来会发生什么取决于 `Thread.abort_on_exception` 标志的设置以及解释器的 `$DEBUG` 标志的设置。

如果 `abort_on_exception` 为 `false` 且调试标志未启用（默认情况），未处理的异常只会杀死当前线程——所有其他线程继续运行。事实上，直到你对引发异常的线程调用 `join`，你才会知道这个异常。在下面的例子中，线程 1 崩溃并失败，没有产生任何输出。但你仍然可以看到其他线程的跟踪信息：

[tut_threads/exception_01.rb](http://media.pragprog.com/titles/ruby5/code/tut_threads/exception_01.rb)

```ruby
4.times.map do |number|
  Thread.new(number) do |i|
    raise "Boom!" if i == 1
    print "#{i}\n"
  end
end
puts "Waiting"
sleep 0.1
```




| ​  | puts ​*"Done"*​ |

*输出结果：*

| ​  | #<Thread:0x0000000104bb97e8 code/tut_threads/exception_01.rb:2 run> terminated |

| ​  | with exception (report_on_exception is true): |

| ​  | code/tut_threads/exception_01.rb:3:in `block (2 levels) in <main>': Boom! |

| ​  | (RuntimeError) |

| ​  | Waiting |

| ​  | 0 |

| ​  | 2 |

| ​  | 3 |

| ​  | Done |

通常你不会通过睡眠来等待线程终止；你会使用 `join`。如果你对一个已经引发异常的线程调用 `join`，那么该异常将在执行 `join` 的线程中被重新引发：

[tut_threads/exception_02.rb](http://media.pragprog.com/titles/ruby5/code/tut_threads/exception_02.rb)

```ruby
threads = 4.times.map do |number|
  Thread.new(number) do |i|
    raise "Boom!" if i == 1
    print "#{i}\n"
  end
end

puts "Waiting"
threads.each do |t|
  t.join
rescue RuntimeError => e
  puts "Failed: #{e.message}"
end
puts "Done"
```

*输出结果：*

| ​  | #<Thread:0x0000000103166d00 code/tut_threads/exception_02.rb:2 run> terminated |

| ​  | with exception (report_on_exception is true): |

| ​  | code/tut_threads/exception_02.rb:3:in `block (2 levels) in <main>': Boom! |

| ​  | (RuntimeError) |

| ​  | Waiting |

| ​  | 0 |

| ​  | 2 |

| ​  | 3 |

| ​  | Failed: Boom! |

| ​  | Done |

如果你将 `abort_on_exception` 设置为 `true`，或者使用 `-d` 标志开启调试模式，那么当发生未处理的异常时，它会终止主线程。以下代码展示了这种情况，其中 `Done` 消息永远不会出现。

[tut_threads/exception_03.rb](http://media.pragprog.com/titles/ruby5/code/tut_threads/exception_03.rb)

```ruby
Thread.abort_on_exception = true
threads = 4.times.map do |number|
  Thread.new(number) do |i|
    raise "Boom!" if i == 1
    print "#{i}\n"
  end
end

puts "Waiting"
threads.each { |t| t.join }
puts "Done"
```

*输出结果：*

| ​  | #<Thread:0x00000001047c95c0 code/tut_threads/exception_03.rb:3 run> terminated |

| ​  | with exception (report_on_exception is true): |

| ​  | code/tut_threads/exception_03.rb:4:in `block (2 levels) in <main>': Boom! |

| ​  | (RuntimeError) |

| ​  | code/tut_threads/exception_03.rb:4:in `block (2 levels) in <main>': Boom! |

| ​  | (RuntimeError) |

| ​  | Waiting |

| ​  | 0 |

| ​  | 2 |

| ​  | 3 |

### 控制线程调度器

在一个设计良好的应用程序中，你通常会让线程自行运行。在多线程应用程序中构建时间依赖关系通常被认为是不良实践，因为它会使代码变得复杂得多，并且会阻止线程调度器优化程序的执行。

话虽如此，`Thread` 类提供了许多方法来控制或向调度器提供提示。调用 `Thread.stop` 会停止当前线程，而调用 `Thread#run` 会安排特定线程运行。`Thread.pass` 方法会使当前线程暂停调度，允许其他线程运行，而 `Thread#join` 和 `Thread#value` 会阻塞调用线程，直到给定线程完成。最后这两个是普通程序应该使用的仅有的底层线程控制方法。事实上，我们认为底层线程控制方法过于复杂和危险，无法在我们编写的程序中正确使用。幸运的是，Ruby 支持更高级别的线程同步。

### 通过互斥进行同步

让我们从一个简单的竞态条件示例开始——多个线程更新一个共享变量：

[tut_threads/race_condition.rb](http://media.pragprog.com/titles/ruby5/code/tut_threads/race_condition.rb)

```ruby
sum = 0
threads = 10.times.map do
  Thread.new do
    100_000.times do
      new_value = sum + 1
      print "#{new_value} " if new_value % 250_000 == 0
      sum = new_value
    end
  end
end
threads.each(&:join)
puts "\nsum = #{sum}"
```

*输出结果：*

| ​  | 250000 250000 250000 250000 250000 250000 250000 250000 |

| ​  | sum = 349999 |

我们创建了十个线程，每个线程将共享的 `sum` 变量递增 100,000 次。但是当所有线程完成时，`sum` 的最终值远小于 1,000,000。我们遇到了竞态条件。原因是 `print` 调用位于计算新值的代码和将其存回 `sum` 的代码之间。在一个线程中，计算出了更新后的值。假设 `sum` 的值是 99,999，那么 `new_value` 将是 100,000。在将新值存回 `sum` 之前，我们调用了 `print`，这导致另一个线程被调度（因为第一个线程因等待 I/O 完成而阻塞）。因此，第二个线程也获取了 99,999 的值并将其递增。它将 100,000 存入 `sum`。然后它再次循环，存入 100,001、100,002，依此类推。最终，原始线程继续运行，因为它完成了消息的写入。它立即将其值 100,000 存入 `sum`，覆盖（并丢失）了其他线程存储的所有值。我们丢失了数据。

幸运的是，这很容易修复。我们使用内置的 `Mutex` 类（“互斥锁”的缩写）来创建同步区域——一次只能由一个线程进入的代码区域。

一些小学使用通行证系统来协调学生在上课期间的走廊通行。通行证的数量是有限的，要离开教室，你需要随身携带一张通行证。如果其他人已经持有那张通行证，你必须等待那个人返回。通行证控制着对共享资源的访问——你必须拥有通行证才能使用该资源，并且一次只能有一个人拥有它。

互斥锁就像那个走廊通行证。你创建一个互斥锁来控制对资源的访问，然后在你想使用该资源时锁定它。如果没有其他人锁定它，你的线程将继续运行。如果其他人已经锁定了那个特定的互斥锁，你的线程将挂起，直到他们解锁它。

这是我们计数代码的一个版本，它使用互斥锁来确保一次只有一个线程更新计数：

[tut_threads/mutex_1.rb](http://media.pragprog.com/titles/ruby5/code/tut_threads/mutex_1.rb)

```ruby
sum = 0
mutex = Thread::Mutex.new
threads = 10.times.map do
  Thread.new do
    100_000.times do
      # 一次一个，拜托
      mutex.lock
      new_value = sum + 1
      print "#{new_value} " if new_value % 250_000 == 0
      sum = new_value
      mutex.unlock
    end
  end
end
threads.each(&:join)
puts "\nsum = #{sum}"
```

*输出结果：*

| ​  | 250000 500000 750000 1000000 |

| ​  | sum = 1000000 |

这种模式——锁定互斥锁、执行操作、然后解锁——非常常见，因此 `Mutex` 类提供了 `Mutex#synchronize`，它会锁定互斥锁、运行块中的代码，然后解锁互斥锁。这还确保了即使在锁定期间抛出异常，互斥锁也会被解锁。否则，异常可能导致互斥锁永远无法解锁，从而永久阻止其他线程访问共享资源。

[tut_threads/mutex_2.rb](http://media.pragprog.com/titles/ruby5/code/tut_threads/mutex_2.rb)

```ruby
sum = 0
mutex = Thread::Mutex.new
```




# 多线程与外部进程

## 互斥锁与线程同步

```ruby
threads = 10.times.map do
  Thread.new do
    100_000.times do
      mutex.synchronize do
        new_value = sum + 1
        print "#{new_value}" if new_value % 250_000 == 0
        sum = new_value
      end
    end
  end
end

threads.each(&:join)
puts "\nsum = #{sum}"
```

*输出：*

```
250000 500000 750000 1000000
sum = 1000000
```

有时你想在互斥锁当前未被锁定时获取锁，但又不想在互斥锁被锁定时挂起当前线程。`Mutex#try_lock` 方法会在可以获取锁时获取锁，但如果锁已被占用则返回 `false`。以下代码演示了一个假设的货币转换器。`ExchangeRates` 类从在线数据源缓存汇率，后台线程每小时更新一次缓存。这个更新大约需要一分钟。在主线程中，我们与用户交互。但与其在无法获取保护汇率对象的互斥锁时完全阻塞，我们使用 `try_lock`，并在更新进行时打印状态消息。

[tut_threads/mutex_3.rb](http://media.pragprog.com/titles/ruby5/code/tut_threads/mutex_3.rb)

```ruby
rate_mutex = Thread::Mutex.new
exchange_rates = ExchangeRates.new
exchange_rates.update_from_online_feed

Thread.new do
  loop do
    sleep(3600)
    rate_mutex.synchronize do
      exchange_rates.update_from_online_feed
    end
  end
end

loop do
  print "Enter currency code and amount: "
  line = gets
  if rate_mutex.try_lock
    begin
      puts(exchange_rates.convert(line))
    ensure
      puts "Ensuring unlock"
      rate_mutex.unlock
    end
  else
    puts "Sorry, rates being updated. Try again in a minute"
  end
end
```

通过使用 `ensure`，即使 `puts` 抛出异常，`unlock` 命令也保证会运行。

如果你持有互斥锁并想临时解锁它，允许其他人使用，可以调用 `Mutex#sleep`。

我们可以用这个来重写前面的例子：

[tut_threads/mutex_4.rb](http://media.pragprog.com/titles/ruby5/code/tut_threads/mutex_4.rb)

```ruby
rate_mutex = Thread::Mutex.new
exchange_rates = ExchangeRates.new
exchange_rates.update_from_online_feed

Thread.new do
  rate_mutex.lock
  loop do
    rate_mutex.sleep(3600)
    exchange_rates.update_from_online_feed
  end
end

loop do
  print "Enter currency code and amount: "
  line = gets
  if rate_mutex.try_lock
    begin
      puts(exchange_rates.convert(line))
    ensure
      puts "Ensuring unlock"
      rate_mutex.unlock
    end
  else
    puts "Sorry, rates being updated. Try again in a minute"
  end
end
```

## 运行多个外部进程

有时你可能想将任务分成几个进程大小的块——也许是为了利用你闪亮新处理器中的所有核心。或者你可能需要运行一个不是用 Ruby 编写的单独进程。没问题：Ruby 有多种方法可以生成和管理单独的进程。

### 生成新进程

你有几种方法可以生成一个单独的进程。最简单的是运行某个命令并等待它完成。你可能会发现自己这样做是为了运行系统命令或从主机系统检索数据。Ruby 允许你使用 `system` 或使用反引号（或反引号）方法生成进程：

```ruby
system("tar xzf test.tgz") # => true
spawn("date") # => 38483\nThu Nov 2 17:16:10 CDT 2023
`date` # => "Thu Nov 2 17:16:10 CDT 2023\n"
```

`Kernel#system` 方法在子进程中执行给定的命令；如果命令被找到并正确执行，它返回 `true`。如果找不到命令，它会引发异常。如果命令运行但返回错误，它返回 `false`。在错误的情况下，你会在全局变量 `$?` 中找到子进程的退出代码。`spawn` 方法与 `system` 相同，只是它返回生成进程的进程 ID，并且不等待进程完成就继续前进。

`system` 的一个问题是命令的输出将直接发送到与程序输出相同的目的地，这可能不是你想要的。要捕获子进程的标准输出，你可以使用反引号字符，如前面示例中的 `date`。注意你可能需要使用 `String#chomp` 来从结果中删除行尾字符。

对于简单的情况这很好——我们可以运行一个外部进程并获取返回状态。但很多时候我们需要比这更多的控制。我们想与子进程进行对话，可能向它发送数据并可能获取一些返回。`IO.popen` 方法正是这样做的。`popen` 方法将命令作为子进程运行，并将该子进程的标准输入和标准输出连接到 Ruby IO 对象。写入 IO 对象，子进程就可以在标准输入上读取它。子进程写入的任何内容都可以通过从 IO 对象读取在 Ruby 程序中获得。

例如，在我们的系统中，更有用的实用程序之一是 `pig`，一个从标准输入读取单词并以猪拉丁语（或 igpay atinlay）打印它们的程序。当我们的 Ruby 程序需要向我们发送我们五岁的孩子不应该能够理解的输出时，我们可以使用这个：

```ruby
pig = IO.popen("local/util/pig", "w+")
pig.puts "ice cream after they go to bed"
pig.close_write
puts pig.gets
```

*输出：*

```
iceway eamcray afterway eythay ogay otay edbay
```

这个例子说明了通过管道驱动子进程所涉及的表面简单性和更微妙的现实世界复杂性。代码看起来确实足够简单：打开管道，写入一个短语，然后读回响应。但事实证明 `pig` 程序不会刷新它写入的输出。我们最初尝试的这个例子，其中 `pig.puts` 后面立即跟着 `pig.gets`，永远挂起了。`pig` 程序处理了我们的输入，但它的响应从未写入管道。我们不得不插入 `pig.close_write` 行。这向 `pig` 的标准输入发送一个文件结束符，我们正在寻找的输出在 `pig` 终止时被刷新。

`popen` 方法还有一个转折。如果你传递的命令是单个减号（`-`），`popen` 将分叉一个新的 Ruby 解释器。这个和原始解释器都将通过从 `popen` 返回继续运行。原始进程将收到一个 IO 对象，子进程将收到 `nil`。这仅在支持 `fork` 调用^([[17]](#f_0091.xhtml_FOOTNOTE-17)) 的操作系统上有效（目前，这不包括 Windows，除非你使用 WDSL）。

[tut_threads/fork.rb](http://media.pragprog.com/titles/ruby5/code/tut_threads/fork.rb)

```ruby
new_pipe = IO.popen("-", "w+")
if new_pipe
  new_pipe.puts "Get a job!"
  $stderr.puts "I'm the parent, the child said to me '#{new_pipe.gets.chomp}'"
else
  $stderr.puts "I'm the child, the parent said to me '#{gets.chomp}'"
  puts "OK"
end
```




| ​  | ​**结束**​ |

*输出结果：*

| ​  | 我是子进程，父进程对我说‘找份工作吧！’ |

| ​  | 我是父进程，子进程对我说‘好的’ |

让我们逐步分析这个过程。原始的、即将成为父进程的解释器使用减号参数调用 `IO.popen`。现在我们有了两个 Ruby 解释器，它们都从这个点开始执行。原始解释器作为 `new_pipe` 获得一个 IO 管道，而新的子解释器获得 `nil`。此时，父进程可以使用 `new_pipe.puts` 向子进程发送文本，并使用 `new_pipe.gets` 监听来自子进程的文本。从子进程的角度看，`new_pipe` 是 `nil`，但它可以使用常规的 `Kernel` 方法与父进程通信，即用 `gets` 监听输入，用 `puts` 向父进程发送输出。

代码在 `if new_pipe` 表达式处分支。对于子进程，管道是 `nil`，该表达式为假，子进程进入 `else` 分支。对于父进程，管道存在，表达式为真，父进程进入主分支。

在父分支中，父进程立即使用 `new_pipe.puts` 向子分支发送一个字符串，然后调用 `$stderr.puts` 将某些内容写入全局标准错误输出。该字符串包含 `new_pipe.gets`，这意味着它将阻塞，等待从子进程发送的内容。

在子分支中，发生类似的事情。`$stderr.puts` 调用包含一个 `gets` 调用，该调用监听来自父进程的文本，然后子进程 `puts` 文本供父进程读取。

我们这里使用标准错误端口而不是标准输出，因为标准错误在调用后会自动刷新其文本。如果我们使用标准输出，当等待来自另一个进程的文本时，我们很可能会看到每个输出语句的第一部分交错出现。

除了 `popen` 方法外，一些平台还支持 `Kernel#fork`、`Kernel#exec` 和 `Kernel#pipe` 方法。许多 IO 方法和 `Kernel#open` 的文件命名约定也会在文件名以管道字符 `|` 开头时生成子进程。请注意，你不能使用 `File.new` 创建管道；该方法仅用于文件。

### 独立的子进程

有时我们不需要如此亲力亲为；我们希望给子进程分配任务，然后继续处理我们自己的事情。稍后，我们会检查它是否已完成。例如，我们可能想要启动一个长时间运行的外部排序：

| ​  | pid = spawn(*"sort testfile > output.txt"*) |

| ​  | *# 排序现在正在子进程中运行* |

| ​  | *# 在主程序中继续处理* |

| ​  |  |

| ​  | *# ... 哒哒哒哒 ...* |

| ​  |  |

| ​  | *# 然后等待排序完成* |

| ​  | Process.**wait**(pid) |

这里对 `Kernel#spawn` 的调用执行一个系统级命令并返回其进程 ID。但它不会等待命令完成，因此 Ruby 处理继续快速进行。稍后，我们使用进程 ID 发出 `Process.wait` 调用，这会导致父进程等待运行排序的子进程完成，并返回子进程 ID。

如果你更愿意在子进程退出时得到通知（而不是只是干等着），你可以使用 `Kernel#trap` 设置一个信号处理器。这里我们在 `SIGCLD` 上设置了一个陷阱，这是在“子进程死亡”时发送的信号：

[tut_threads/trap.rb](http://media.pragprog.com/titles/ruby5/code/tut_threads/trap.rb)

| ​  | trap(*"CLD"*) **do** |

| ​  | pid = Process.**wait** |

| ​  | puts *"子进程 PID #{pid}：已终止"* |

| ​  | **end** |

| ​  |  |

| ​  | spawn(*"sort testfile > output.txt"*) |

| ​  |  |

| ​  | *# 做其他事情...* |

*输出结果：*

| ​  | 子进程 PID 38545：已终止 |

### 代码块与子进程

`IO.popen` 方法接受一个命令作为参数和一个可选的代码块。它运行该命令并返回一个附加到该命令的 IO 对象。然后该方法将 IO 对象传递给代码块，你可以在其中读取它或（更少见地）写入它。

| ​  | IO.**popen**(*"date"*) { |f| puts *"日期是 #{f.**gets**}"* } |

*输出结果：*

| ​  | 日期是 Thu Nov 2 17:16:10 CDT 2023 |

当代码块退出时，IO 对象将自动关闭，就像使用 `IO.open` 一样。

如果你将一个代码块与 `Kernel#fork` 关联，代码块中的代码将在一个 Ruby 子进程中运行，父进程将在代码块之后继续执行：

[tut_threads/fork_02.rb](http://media.pragprog.com/titles/ruby5/code/tut_threads/fork_02.rb)

| ​  | fork **do** |

| ​  | puts *"在子进程中，PID = #{$$}"* |

| ​  | exit 99 |

| ​  | **end** |

| ​  | pid = Process.**wait** |

| ​  | puts *"子进程已终止，PID = #{pid}，状态 = #{$?.**exitstatus**}"* |

*输出结果：*

| ​  | 在子进程中，PID = 38576 |

| ​  | 子进程已终止，PID = 38576，状态 = 99 |

这里的 `$$` 是一个全局变量，它是正在运行的进程的进程 ID。

`wait` 方法默认情况下会等待任何子进程完成，但如果你想等待特定进程，可以传递一个进程 ID (`pid`) 作为参数。

`$?` 是一个全局变量，包含有关子进程终止的信息。

尽管 Ruby 的线程工具功能强大，但它们有点底层，并且有一些常见的使用模式。Ruby 为我们提供了两个内置的高级模式来支持常见用法：纤程和 Ractor。我们将首先讨论纤程。

## 创建纤程

尽管“纤程”这个名字暗示了某种轻量级线程，但 Ruby 的纤程是一种用于表示可以停止和重启的代码块的机制，这有时被称为协程。Ruby 中的纤程是协作式多任务的，这意味着让出控制权的责任在于各个纤程，而不是操作系统。纤程可以显式地让出控制权，或者设置为在操作被阻塞时自动让出控制权。

纤程让你编写共享控制权的程序，而不会带来底层线程固有的所有复杂性。让我们看一个简单的例子。我们想要分析一个文本文件，计算每个单词出现的次数。我们可以（不使用纤程）在一个简单的循环中完成：

[tut_threads/loop_word_count.rb](http://media.pragprog.com/titles/ruby5/code/tut_threads/loop_word_count.rb)

| ​  | counts = Hash.**new**(0) |

| ​  | File.**foreach**(*"./testfile"*) **do** |line| |

| ​  | line.**scan**(*/\w+/*) **do** |word| |

| ​  | word = word.**downcase** |

| ​  | counts[word] += 1 |

| ​  | **end** |

| ​  | **end** |

| ​  | counts.**keys**.**sort**.**each** { |k| print *"#{k}:#{counts[k]} "* } |

*输出结果：*

| ​  | and:1 is:3 line:3 on:1 one:1 so:1 this:3 three:1 two:1 |

但这段代码很混乱——它将查找单词与计算单词混合在一起。我们可以通过编写一个读取文件并逐个产出单词的方法来解决这个问题。但纤程为我们提供了一个更简单的解决方案：

[tut_threads/fiber_word_count.rb](http://media.pragprog.com/titles/ruby5/code/tut_threads/fiber_word_count.rb)

| ​  | words = Fiber.**new** **do** |

| ​  | File.**foreach**(*"./testfile"*) **do** |line| |

| ​  | line.**scan**(*/\w+/*) **do** |word| |

| ​  | Fiber.**yield** word.**downcase** |

| ​  | **end** |

| ​  | **end** |

| ​  | **nil** |

| ​  | **end** |

| ​  |  |

| ​  | counts = Hash.**new**(0) |

| ​  | **while** (word = words.**resume**) |

| ​  | counts[word] += 1 |

| ​  | **end** |

| ​  | counts.**keys**.**sort**.**each** { |k| print *"#{k}:#{counts[k]} "* } |

*输出结果：*

| ​  | and:1 is:3 line:3 on:1 one:1 so:1 this:3 three:1 two:1 |

`Fiber` 类的构造函数接受一个代码块并返回一个纤程对象。与线程不同，`Fiber` 代码块中的代码不会立即执行。




在创建 `Fiber` 之后，我们可以对纤程对象调用 `resume`。首次调用 `resume` 会导致代码块开始执行。在此例中，文件被打开，`scan` 方法开始提取单个单词，并将每个单词传递给传递给 `scan` 的代码块。在该代码块内部，调用了 `Fiber.yield`。调用 `Fiber.yield` 会暂停纤程的执行——我们调用以运行代码块的 `resume` 方法会返回任何传递给 `Fiber.yield` 的值。

当主程序接收到作为 `resume` 返回值的 yield 值后，它进入循环体，并为纤程返回的第一个单词增加计数。然后它循环回到 `while` 循环的顶部，在评估条件时再次调用 `words.resume`。`resume` 调用返回到代码块中，从 `Fiber.yield` 调用之后的行继续执行。

当纤程用完文件中的单词时，`foreach` 代码块退出，纤程中的代码终止。就像方法调用一样，纤程的返回值将是最后计算的表达式的值（此代码将其设置为 `nil`）。在这种情况下，`nil` 并非严格必需，因为 `foreach` 终止时会返回 `nil`。但这里的 `nil` 只是使其显式化。下次调用 `resume` 时，它将返回此值 `nil`。如果在纤程终止后尝试再次调用 `resume`，你将得到一个 `FiberError`。

纤程可用于按需从无限序列中生成值。这是一个返回连续的可被 2 整除但不能被 3 整除的整数的纤程：

[tut_threads/infinite_fiber.rb](http://media.pragprog.com/titles/ruby5/code/tut_threads/infinite_fiber.rb)

```ruby
twos = Fiber.new do
  num = 2
  loop do
    Fiber.yield(num) unless num % 3 == 0
    num += 2
  end
end
10.times { print twos.resume, " " }
```

*输出：*

```
2 4 8 10 14 16 20 22 26 28
```

但你可以更轻松地使用惰性枚举器来优雅地创建无限列表。这在 用作生成器和过滤器的枚举器 中有描述。

因为纤程只是对象，所以你可以传递它们，将它们存储在变量中，等等。纤程只能在创建它们的线程中恢复。

纤程也可以使用 `transfer` 方法在特定纤程之间显式地转移控制权。这里棘手的部分是，`transfer` 的接收者是要被恢复的线程——换句话说，调用是 `fiber_that_gets_control.transfer(args)` 而不是 `calling_fiber.transfer(fiber_that_gets_control)`。`transfer` 调用的返回值与 `yield` 相同——纤程再次暂停控制权之前的最后一个表达式。

用于切换控制权的 `yield`/`resume` 机制与 `transfer` 方法不能很好地协同工作。具体来说，如果一个纤程是通过 `resume` 启动的，然后让出控制权，它只能使用相同的机制接收控制权。如果它使用 `yield`，则只能通过 `resume` 返回。如果它转移出去，则只能转移回来。如果一个纤程是通过 `transfer` 启动的，它只能使用 `transfer` 返回控制权，而不能使用 `yield`。使用错误的机制将导致异常。

纤程可以是非阻塞的，这意味着当纤程原本会因为 I/O 或等待另一个进程而阻塞时，它会自动将控制权让给纤程调度器，由调度器选择另一个纤程唤醒，并在原始纤程获得继续执行所需的资源时控制其恢复。

要创建一个非阻塞纤程，你需要做两件事：

*   调用 `Fiber.set_scheduler` 来设置一个调度器

*   使用 `Fiber.new(blocking: false)` 创建纤程

调度器是棘手的部分，因为 Ruby 没有提供标准调度器，而是提供了一个期望调度器实现的接口。Bruno Sutic 的网站 [`github.com/bruno-/fiber_scheduler_list`](https://github.com/bruno-/fiber_scheduler_list) 维护了一个可用调度器的列表，并建议在 Ruby 3.1 及更高版本中使用 `FiberScheduler`^([[18]](#f_0091.xhtml_FOOTNOTE-18))。

## 理解 Ractor

Ruby 3.0 引入了 ractor，这是 Actor 模式在多线程行为中的 Ruby 实现。（该功能的实验性支持最初是在“Guilds”名称下开发的。）

### Ractor 如何工作

Ractor 允许在单个 Ruby 解释器内实现真正的并行：每个 ractor 维护自己的 GIL，从而可能带来更好的性能。为了实现这一点，ractor 访问其作用域外变量的能力有限，并且只能以特定的、预定义的方式相互通信。（此外，如果由于某种原因你在单个 ractor 内运行多个线程——你可能不应该这样做——这些线程将受到 ractor 上等效的全局锁的约束，不会并行运行。）

我们认为展示 ractor 代码的简单示例往往会混淆其工作原理，因此我们将首先从概念上解释 ractor 如何工作并讨论 API，然后展示一些实际能完成任务的代码。

你可以将 ractor 视为一个具有单个输入端口和单个输出端口的代码块。比喻来说，你可以想象一个房间，有一扇标有“入口”的门和一扇标有“出口”的门。入口门有一个潜在的排队队伍。

你使用 `Ractor.new` 创建一个 ractor，它总是接受一个代码块。该代码块成为我们比喻房间的内部。`new` 方法可选地接受任意数量的位置参数，还有一个可选的关键字参数 `name:`，你应该用它来给 ractor 一个唯一的名称。我们发现，认识到在许多有用的情况下，代码块将包含某种循环，有助于理解 ractor。一旦创建了 ractor，线程中预先存在的部分称为主 ractor，可以通过 `Ractor.main` 访问。

Ractor 主要通过以下四种方式之一相互交互：

*   一个 ractor（包括主线程）可以向已知的另一个 ractor 发送参数。在我们的比喻房间中，这是要求某人在另一个 ractor 的入口门排队。入口队列是无限的，并且发送调用保证不会阻塞（“保证”是指“如果这出错了，你就有更大的麻烦了”）。API 调用是 `send`，消息的接收者是消息被发送到的 ractor，`other_ractor.send(my_args)`。这与纤程的 API 类似。

*   一个 ractor（或主线程）可以从另一个已知的 ractor 获取输出。比喻来说，我们在出口门旁等待下一个值出现并抓住它。这里的 API 调用是 `take`，如 `new_value = other_ractor.take`，`take` 调用将阻塞，等待另一个 ractor 发送的值。

*   在 ractor 内部，ractor 可以阻塞等待传入的消息。比喻来说，ractor 正在等待某人出现在入口门。这里的 API 调用是 `Ractor.receive`，是的，这是 `Ractor` 类的类方法。

*   在 ractor 内部，ractor 可以阻塞等待另一个 ractor 请求一个值。比喻来说，ractor 正在等待某人敲击出口门，然后会为他们发送一个值。API 调用是 `Ractor.yield(obj)`，参数是发送出去的值。这里的模式是，外部调用是发送给 ractor 的消息，内部调用是发送给 `Ractor` 的类消息，这些消息知道它们发生在特定的 ractor 内部。这里的 API 受到限制，以便在值通过 `send` 传递给 ractor 或通过 `yield` 或 `take` 从 ractor 传递时，允许一些自动的线程安全。

让我们更仔细地看看 ractor 的生命周期。



首先，使用 `Ractor.new` 创建 ractor。代码块会立即开始执行，任何传递给 `new` 的参数都会像通过 `send` 消息发送一样传递给代码块——我们将在如何传递变量部分解释其含义。

新创建的 ractor 是隔离的。这个概念源自其他语言，但对 Ruby 来说是为 ractor 新增的特性。隔离意味着代码块内部无法访问未在该块内定义的任何变量——没有全局变量，也没有外部局部变量。让一个值对 ractor 可见的唯一方式是通过 `send`。

传递给 ractor 的代码块会执行，直到发生以下情况之一：

*   代码块遇到 `Ractor.yield` 调用。此时，它会等待另一个 ractor 以该 ractor 为接收者调用 `ractor.take`。当这种情况发生时，它会传递 `yield` 的参数并继续执行。

*   代码块遇到 `Ractor.receive` 调用。此时，ractor 会等待接收另一个 `send` 调用（传递给 `send` 的参数将成为 `receive` 调用返回的结果），然后继续执行。

*   代码块结束。最后一个表达式的值可供另一个 ractor 使用 `take` 获取。

让我们看看如何使用 ractor 来完成我们之前用纤维（fibers）实现的单词计数示例：

[tut_threads/ractor_word_count.rb](http://media.pragprog.com/titles/ruby5/code/tut_threads/ractor_word_count.rb)

```ruby
reader = Ractor.new(name: "reader") do
  File.foreach("testfile") do |line|
    line.scan(/\w+/) do |word|
      Ractor.yield(word.downcase)
    end
  end
  nil
end

counter = Ractor.new(reader, name: "counter") do |source|
  result = Hash.new(0)
  while(word = source.take)
    result[word] += 1
  end
  result
end

counts = counter.take
counts.keys.sort.each { |k| print "#{k}:#{counts[k]} " }
```

*输出：*

```
and:1 is:3 line:3 on:1 one:1 so:1 this:3 three:1 two:1
```

我们保持了相同的代码结构。一个 ractor 负责读取文件，另一个 ractor 实际执行单词计数。

以下是大致的执行过程，需要理解的是，由于这是并行代码，具体顺序可能略有不同。

首先，我们创建 reader ractor。代码块立即开始（或被调度立即开始），打开文件并扫描第一行，此时它在 `Ractor.yield` 处阻塞，传递扫描到的第一个单词。

继续处理文件，创建 counter ractor，并将 reader 作为参数传递——这一点很重要。counter 代码块现在以 reader 作为 `source` 执行。我们必须将 ractor 传递给代码块，因为 ractor 是隔离的。ractor 内部的代码块无法访问局部变量 `reader`。

在 counter ractor 代码块内部，我们构建一个空哈希表，然后在 `source.take` 上执行 `while` 循环。每次调用 `source.take` 时，我们获取 reader 产生的最新值，reader 继续向前执行，直到在下一个 `yield` 调用处阻塞。

最终，reader 用完文件中的单词，在代码块末尾遇到 `nil`。随后，最后一次 `source.take` 返回 `nil` 并结束 `while` 循环，counter 返回结果。

在这两个代码块之后是 `counter.take` 调用，它将阻塞主 ractor，直到 counter ractor 准备好返回值。由于 counter ractor 没有在任何地方 yield，该调用会等待它退出，然后最终值可供 `take` 获取。幸好我们有这个 `take` 调用进行阻塞，因为如果主 ractor 不阻塞在某处，代码就会终止，所有内部 ractor 都会被停止。

获取到最后一个值后，我们打印结果。

它运行成功了。两个 ractor 并行运行。但我不喜欢 reader 在每个单词上都阻塞；似乎更应该让 reader 尽可能提前处理，让 counter 追上来。

你可以通过反转交互方向来实现，如下所示：

[tut_threads/ractor_word_count_flipped.rb](http://media.pragprog.com/titles/ruby5/code/tut_threads/ractor_word_count_flipped.rb)

```ruby
counter = Ractor.new(name: "counter") do
  result = Hash.new(0)
  while (word = Ractor.receive)
    result[word] += 1
  end
  result
end

Ractor.new(counter, name: "reader") do |worker|
  File.foreach("./testfile") do |line|
    line.scan(/\w+/) do |word|
      worker.send(word.downcase)
    end
  end
  worker.send(nil)
end

counts = counter.take
counts.keys.sort.each { |k| print "#{k}:#{counts[k]} " }
```

*输出：*

```
and:1 is:3 line:3 on:1 one:1 so:1 this:3 three:1 two:1
```

逻辑相同，结果相同。但这次，我们先启动 counter，它创建哈希表，然后在 `Ractor.receive` 处阻塞。接着我们创建 reader ractor，将 counter 作为参数传递，同样是因为否则 ractor 代码块将是隔离的。在代码块内部，reader 像之前一样打开文件并扫描，但这次它使用 `send` 将每个单词传回 counter 而不阻塞。注意，在这种情况下，我们需要在最后显式发送 `nil` 来终止循环。

最后两行相同，等待 counter 完成，但总体而言，这个版本的代码应该阻塞更少，并允许 reader 在可能的情况下领先于 worker。

### 如何传递变量

我们已经暗示过，传递给和来自 ractor 的变量行为与 Ruby 中常规变量传递不同。ractor 实现的目标是防止 ractor 更改其他 ractor 依赖的值。一种实现方式是防止 ractor 访问存在于 ractor 作用域之外的可变变量。

正如我们已经提到的，ractor 与其绑定环境的其余部分是隔离的。通常在代码块作用域内的变量在 ractor 内部不可用。

此外，ractor 对使用 `send` 或 `yield` 传递给 ractor 的值应用特殊语义。ractor 世界将 Ruby 对象分为“可共享”或“不可共享”。

广义上，可共享对象是其值无法更改的对象——不可变对象和已被冻结的对象。具体来说，以下都被视为可共享：

*   特殊值 `true`、`false` 和 `nil`。

*   符号（Symbols）。

*   “小整数”。什么是小整数？如果你熟悉 2.4 之前的 Ruby，它是指小到足以表示为 `Fixnum` 的整数。对于其他人来说，它是指小到足以放入一个内存位置的整数，因此在 64 位机器上，它是 2^⁶² - 1。（一位用于符号，一位用于标记为整数。）

*   `Float`、`Complex`、`Rational`、`String` 或 `Regexp` 类型的实例，或者如果已被冻结的较大整数。

*   `Class` 或 `Module` 的实例——不是单个类的实例，而是 `Class` 本身的实例。

*   单个 ractor。

*   其所有实例变量都可共享的对象实例。



Ruby 提供了 `Ractor.make_sharable(obj)` 方法，该方法会尝试通过遍历对象的所有属性并将其全部冻结，使任意对象变得可共享。使用关键字参数 `copy: true` 时，它会创建对象的副本并返回该副本。

可共享对象在传递给 ractor 时会被共享，这意味着传递的是对它们的引用，发送方和接收方仍然可以访问该对象。不可共享对象会被复制，除非你向 `Ractor.send` 或 `Ractor.yield` 传递 `move: true`。如果你移动不可共享对象，那么它将对新的 ractor 可用，但对发送它的 ractor 不再可用，尝试在移动后访问该变量将引发异常。

### 条件接收

通过使用 `Ractor.receive_if` 方法（该方法接受一个块参数），可以让 ractor 对允许进入的对象进行筛选。如果另一个 ractor 尝试向正在等待 `receive_if` 的 ractor 发送数据，接收方 ractor 将对发送的对象调用该块参数。如果块返回真值，则 `receive_if` 会像普通的 `receive` 方法一样返回该对象。如果块返回假值，ractor 将继续等待。但失败的对象会留在队列头部，因此如果该 ractor 最终收到一个通过块检查的对象，所有之前失败的对象仍然在入口队列中，并且能够被 ractor 未来的 `receive` 调用获取。

### 等待多个 Ractor

如果你有多个可能正在等待的 ractor，并且希望响应其中最先在出站端口上产生值的那个，可以使用 `Ractor.select`。`Ractor.select` 的参数是任意数量的 ractor，例如 `Ractor.select(r1, r2, r3)`。返回值是一个包含两个对象的数组；第一个对象是将值放入端口的 ractor，第二个是值本身，因此可以这样写：`r, val = Ractor.select(r1, r2, r3)`。

这里有几个奇怪的地方。首先，参数中的某个 ractor 可能是发起调用的 ractor 本身，例如 `Ractor.select(r1, Ractor.current)`。如果当前 ractor 恰好是发出值的那个，`select` 调用仍然会返回该值，但不会返回 ractor，而是返回 `:receive`。

此外，你可以使用 `Ractor.select` 来处理多个你期望进行 `take` 操作而非 `yield` 的其他 ractor。在这种情况下，我们的调用需要为 `take` 调用提供值，这可以通过 `yield_value` 关键字参数实现：`Ractor.select(r1, r2, yield_value: 37)`。在 yield 的情况下，返回值是 `:yield` 和 `nil`。坦率地说，不清楚为什么这些不是两个不同的方法。

你可以使用 `close_incoming` 和 `close_outgoing` 方法关闭入口或出口。尝试访问已关闭的 ractor 端口会返回异常，尝试访问已结束并返回最后一个值的 ractor 的出站端口也会返回异常。

## 下一步

以上涵盖了 Ruby 中线程的基础知识。我们讨论了基本线程、使用系统进程、纤维和 ractor。现在让我们看看如何使用测试来帮助确保我们的代码按预期工作。

#### 脚注

[[17]](#f_0088.xhtml_FNPTR-17)

[`www.freebsd.org/cgi/man.cgi?query=fork`](https://www.freebsd.org/cgi/man.cgi?query=fork)

[[18]](#f_0089.xhtml_FNPTR-18)

[`github.com/bruno-/fiber_scheduler`](https://github.com/bruno-/fiber_scheduler)

版权所有 © 2024, The Pragmatic Bookshelf.

# 第 13 章

测试 Ruby 代码

自动化测试长期以来一直是 Ruby 开发者验证代码的重要方式。测试不仅确保代码按预期运行，编写测试的过程还能暴露代码结构中的弱点。Ruby 提供了一个名为 `minitest` 的核心库，使编写自动化测试变得简单。另一个更复杂且功能齐全的库 `RSpec` 也常被使用。这两个工具有不同的术语和略微不同的侧重点。在本章中，我们将探讨如何使用这些工具进行单元测试，即专注于小块代码（通常是单个方法或方法内的分支）的测试。

## 为什么要进行单元测试？

能够测试单个单元很重要，原因有很多，其中之一是能够将代码隔离成可测试的单元，这对于持续的变更和维护非常有用。一个单元中的代码通常依赖于其他单元中代码的正确运行。如果一个单元被发现包含错误，那么所有依赖于该单元的代码都可能受到影响。这是一个大问题。

当你在编写代码时进行单元测试，可能会发生两件事。首先，当代码在你脑海中还很新鲜时，你更有可能发现错误。其次，因为单元测试只与你刚编写的代码交互，当错误出现时，你只需要查看少量代码行就能找到它，而不是在代码库的其余部分进行考古。

单元测试帮助开发者编写更好的代码。它在代码实际编写之前就有帮助，因为思考测试自然会引导你创建更好、更解耦的设计。它在编写代码时也有帮助，因为它能即时反馈你代码的准确性。它在编写代码后也有帮助，因为它既能让你检查代码是否仍然有效，又能帮助他人理解如何使用你的代码。

单元测试是一件好事。

单元测试与 Ruby 等动态语言相辅相成。Ruby 的灵活性使编写测试变得容易，而测试使验证代码工作变得更容易。一旦你掌握了节奏，你会发现自己写一点代码，写一两个测试，验证一切正常，然后再写更多代码。你甚至可能发现自己在写一点代码之前就先写测试。

## 使用 Minitest 进行测试

如果以上内容显得有点抽象，让我们看一个如何使用 `minitest` 库编写自动化测试的例子。我们将从一个罗马数字类开始。我们第一版的代码相当简单；它允许我们创建一个表示特定数字的对象，并以罗马数字显示该对象：

[unittesting/romanbug.rb](http://media.pragprog.com/titles/ruby5/code/unittesting/romanbug.rb)

```ruby
# This code has bugs
class Roman
  MAX_ROMAN = 4999

  def initialize(value)
    if value <= 0 || value > MAX_ROMAN
      fail "Roman values must be > 0 and <= #{MAX_ROMAN}"
    end
    @value = value
  end

  FACTORS = [
    ["m", 1000], ["cm", 900], ["d", 500], ["cd", 400],
    ["c", 100], ["xc", 90], ["l", 50], ["xl", 40],
    ["x", 10], ["ix", 9], ["v", 5], ["iv", 4],
    ["i", 1]
  ]

  def to_s
    value = @value
    roman = ""
    FACTORS.each do |code, factor|
      count, value = value.divmod(factor)
      roman << code unless count.zero?
    end
    roman
  end
end
```

我们可以通过编写另一个普通的 Ruby 脚本来测试它，而无需使用框架代码，如下所示：

[unittesting/manual_romanbug.rb](http://media.pragprog.com/titles/ruby5/code/unittesting/manual_romanbug.rb)

```ruby
require_relative "romanbug"

r = Roman.new(1)
fail "'i' expected" unless r.to_s == "i"

r = Roman.new(9)
fail "'ix' expected" unless r.to_s == "ix"
```



随着项目中测试数量的增加，这种临时性的方法可能会变得难以管理。Ruby 标准库自带了`minitest`——一个最初由 Ryan Davis 和 seattle.rb 用户组编写的框架，它使得测试更易于编写、运行和管理。

`minitest`测试框架将三个功能整合在一个简洁的包中：

*   它提供了一种表达单个测试的方式。

*   它提供了一个用于组织测试的框架。

*   它提供了灵活的方式来调用测试。

### 断言 == 预期结果

测试框架允许你定义断言来实现相同的功能，而不是在测试中编写一系列单独的`if`或`unless`语句。尽管存在多种不同风格的断言，但它们都遵循相同的模式。每种断言都提供了一种指定预期结果和传入实际结果的方式。如果实际值与预期值不匹配，断言会输出一条清晰的消息并记录失败。

例如，我们可以使用`minitest`重写之前对`Roman`类的测试。现在，忽略开头和结尾的样板代码，只看`assert_equal`方法：

[unittesting/test_romanbug1.rb](http://media.pragprog.com/titles/ruby5/code/unittesting/test_romanbug1.rb)

```ruby
require_relative "romanbug"
require "minitest/autorun"

class TestRoman < Minitest::Test
  def test_simple
    assert_equal("i", Roman.new(1).to_s)
    assert_equal("ix", Roman.new(9).to_s)
  end
end
```

*输出：*

```
Run options: --seed 38570
# Running:

.

Finished in 0.000223s, 4484.3059 runs/s, 8968.6118 assertions/s.

1 runs, 2 assertions, 0 failures, 0 errors, 0 skips
```

第一个断言表示我们期望 1 的罗马数字字符串表示是"i"，第二个测试表示我们期望 9 是"ix"。

我们可以通过将文件作为 Ruby 文件来运行测试——`minitest/autorun`模块会自动加载并运行我们的测试（稍后会详细介绍）。幸运的是，两个期望都满足了，跟踪报告表明我们的测试通过了。让我们添加一些更多的测试：

[unittesting/test_romanbug2.rb](http://media.pragprog.com/titles/ruby5/code/unittesting/test_romanbug2.rb)

```ruby
require_relative "romanbug"
require "minitest/autorun"

class TestRoman < Minitest::Test
  def test_simple
    assert_equal("i", Roman.new(1).to_s)
    assert_equal("ii", Roman.new(2).to_s)
    assert_equal("iii", Roman.new(3).to_s)
    assert_equal("iv", Roman.new(4).to_s)
    assert_equal("ix", Roman.new(9).to_s)
  end
end
```

*输出：*

```
Run options: --seed 32554
# Running:

F

Finished in 0.000392s, 2551.0207 runs/s, 5102.0414 assertions/s.

1) Failure:
TestRoman#test_simple [code/unittesting/test_romanbug2.rb:7]:
Expected: "ii"
Actual: "i"

1 runs, 2 assertions, 1 failures, 0 errors, 0 skips
```

哎呀！第二个断言失败了。错误信息利用了断言同时知道预期值和实际值这一事实：它期望得到"ii"，但实际得到了"i"。查看我们的代码，你可以看到`to_s`中有一个明显的 bug。如果除以因子后的计数大于零，那么我们应该输出那么多罗马数字。现有代码只输出一个。修复很简单，将`roman << code unless count.zero?`这一行改为`roman << (code * count)`：

[unittesting/roman3.rb](http://media.pragprog.com/titles/ruby5/code/unittesting/roman3.rb)

```ruby
def to_s
  value = @value
  roman = ""
  FACTORS.each do |code, factor|
    count, value = value.divmod(factor)
    roman << (code * count)
  end
  roman
end
```

现在让我们再次运行测试：

[unittesting/test_roman3.rb](http://media.pragprog.com/titles/ruby5/code/unittesting/test_roman3.rb)

```ruby
require_relative "roman3"
require "minitest/autorun"
class TestRoman < Minitest::Test
  def test_simple
    assert_equal("i", Roman.new(1).to_s)
    assert_equal("ii", Roman.new(2).to_s)
    assert_equal("iii", Roman.new(3).to_s)
    assert_equal("iv", Roman.new(4).to_s)
    assert_equal("ix", Roman.new(9).to_s)
  end
end
```

*输出：*

```
Run options: --seed 59738
# Running:

.

Finished in 0.000451s, 2217.2952 runs/s, 11086.4759 assertions/s.

1 runs, 5 assertions, 0 failures, 0 errors, 0 skips
```

看起来不错。你可以看到测试中有一些重复，你可能会想通过循环运行每对预期值和实际值来解决这个问题。我们建议避免在测试中使用循环，因为如果测试失败，它们通常难以阅读和调试。相反，我们建议让断言尽可能清晰，因此我们可以这样重写测试：

[unittesting/test_roman4.rb](http://media.pragprog.com/titles/ruby5/code/unittesting/test_roman4.rb)

```ruby
require_relative "roman3"
require "minitest/autorun"

class TestRoman < Minitest::Test
  def assert_roman_value(roman_numeral, arabic_numeral)
    assert_equal(roman_numeral, Roman.new(arabic_numeral).to_s)
  end

  def test_simple
    assert_roman_value("i", 1)
    assert_roman_value("ii", 2)
    assert_roman_value("iii", 3)
    assert_roman_value("iv", 4)
    assert_roman_value("ix", 9)
  end
end
```

*输出：*

```
Run options: --seed 44317
# Running:

.

Finished in 0.000279s, 3584.2290 runs/s, 17921.1451 assertions/s.

1 runs, 5 assertions, 0 failures, 0 errors, 0 skips
```

我们认为这很好地将比较的样板操作与我们试图比较的数据值分离开来。

我们还能测试什么？嗯，我们的`Roman`类的构造函数检查传入的数字是否可以表示为罗马数字，如果不能则抛出一个异常。让我们测试这个异常：

[unittesting/test_roman5.rb](http://media.pragprog.com/titles/ruby5/code/unittesting/test_roman5.rb)

```ruby
require_relative "roman3"
require "minitest/autorun"

class TestRoman < Minitest::Test
  def assert_roman_value(roman_numeral, arabic_numeral)
    assert_equal(roman_numeral, Roman.new(arabic_numeral).to_s)
  end

  def test_simple
    assert_roman_value("i", 1)
    assert_roman_value("ii", 2)
    assert_roman_value("iii", 3)
    assert_roman_value("iv", 4)
    assert_roman_value("ix", 9)
  end

  def test_range
    # no exception for these two...
    Roman.new(1)
    Roman.new(4999)
    # but an exception for these
    assert_raises(RuntimeError) { Roman.new(0) }
    assert_raises(RuntimeError) { Roman.new(5000) }
  end
end
```

*输出：*

```
Run options: --seed 4358
# Running:

..
```



### 构建测试结构

之前我们要求你忽略测试周围的脚手架代码。现在是时候来审视它了。

你在单元测试中引入测试框架功能，是通过包含 `minitest/autorun` 来实现的。

```ruby
require "minitest/autorun"
```

`minitest/autorun` 模块包含了 `minitest` 本身，它拥有我们目前讨论过的大部分功能。它还包含了一个更类似 RSpec 的替代语法 `minitest/spec`，以及 `minitest/mock` 模拟对象包。（本书不会讨论 `minitest/spec` 语法。如果你想要那种风格的语法，我们建议你直接使用 RSpec。）最后，它会调用 `Minitest.autorun`，这会启动测试运行器。这就是为什么我们的测试文件在作为普通 Ruby 文件执行时，能够运行测试。

单元测试通常被组合成高层级的分组，称为测试用例。测试用例通常包含与特定功能或特性相关的所有测试——在 Ruby 中，通常每个应用类都会有一个相关的测试用例。在测试用例内部，你通常会希望将你的断言组织成单独的测试方法，每个方法包含一种测试的断言；一个方法可以检查常规的数字转换，另一个可以测试错误处理，等等。（我们稍后会看到，RSpec 允许你以稍微不同的方式来组织测试。）

代表测试用例的类必须是 `Minitest::Test` 的子类。包含断言的方法必须以 `test_` 开头命名。这一点很重要：测试框架会动态搜索测试方法来查找要运行的测试，只有名称以 `test_` 开头的方法才有资格被选中。

你经常会发现，一个测试用例中的所有测试方法都以设置一个特定场景开始。然后每个测试方法探测该场景的某个方面。最后，每个方法可能会在完成后进行清理。例如，我们可能正在测试一个从数据库中提取点唱机播放列表的类。（`playlist_builder` 文件包含一个 `DBI` 类，用于模拟此处的数据库连接。）

[unittesting/test_playlist_builder1.rb](http://media.pragprog.com/titles/ruby5/code/unittesting/test_playlist_builder1.rb)

```ruby
require "minitest/autorun"
require_relative "playlist_builder"

class TestPlaylistBuilder < Minitest::Test
  def test_empty_playlist
    database = DBI.new("DBI:mysql:playlists")
    playlist_builder = PlaylistBuilder.new(database)
    assert_empty(playlist_builder.playlist)
    playlist_builder.close
  end

  def test_artist_playlist
    database = DBI.new("DBI:mysql:playlists")
    playlist_builder = PlaylistBuilder.new(database)
    playlist_builder.include_artist("krauss")
    refute_empty(playlist_builder.playlist, "Playlist shouldn't be empty")
    playlist_builder.playlist.each do |entry|
      assert_match(/krauss/i, entry.artist)
    end
    playlist_builder.close
  end

  def test_title_playlist
    database = DBI.new("DBI:mysql:playlists")
    playlist_builder = PlaylistBuilder.new(database)
    playlist_builder.include_title("midnight")
    refute_empty(playlist_builder.playlist, "Playlist shouldn't be empty")
    playlist_builder.playlist.each do |entry|
      assert_match(/midnight/i, entry.title)
    end
    playlist_builder.close
  end

  # ...
end
```

*输出结果：*

```
Run options: --seed 19023

# Running:

...

Finished in 0.000397s, 7556.6751 runs/s, 115869.0188 assertions/s.

3 runs, 46 assertions, 0 failures, 0 errors, 0 skips
```

每个测试都以连接数据库并创建一个新的播放列表构建器开始。每个测试都以断开数据库连接结束。在单元测试中使用真实数据库的做法是值得商榷的，因为单元测试应该是快速运行、与上下文无关且易于设置的，但这说明了一个观点。（话虽如此，Ruby on Rails 在其单元测试中一直都在进行数据库调用。）

我们可以将所有这些公共代码提取到 `setup` 和 `teardown` 方法中。在 `Minitest::Test` 类中，如果存在一个名为 `setup` 的方法，它会在每个测试方法之前运行；如果存在一个名为 `teardown` 的方法，它会在每个测试方法完成后运行。`setup` 和 `teardown` 方法包裹着每个测试，而不是只为整个测试用例运行一次。接下来的代码展示了这一点：

[unittesting/test_playlist_builder2.rb](http://media.pragprog.com/titles/ruby5/code/unittesting/test_playlist_builder2.rb)

```ruby
require "minitest/autorun"
require_relative "playlist_builder"

class TestPlaylistBuilder < Minitest::Test
  def setup
    @database = DBI.new("DBI:mysql:playlists")
    @playlist_builder = PlaylistBuilder.new(@database)
  end

  def teardown
    @playlist_builder.close
  end

  def test_empty_playlist
    assert_empty(@playlist_builder.playlist)
  end

  def test_artist_playlist
    @playlist_builder.include_artist("krauss")
    refute_empty(@playlist_builder.playlist, "Playlist shouldn't be empty")
    @playlist_builder.playlist.each do |entry|
      assert_match(/krauss/i, entry.artist)
    end
  end

  def test_title_playlist
    @playlist_builder.include_title("midnight")
    refute_empty(@playlist_builder.playlist, "Playlist shouldn't be empty")
    @playlist_builder.playlist.each do |entry|
      assert_match(/midnight/i, entry.title)
    end
  end

  # ...
end
```



*输出结果：*

| ​  | 运行选项：--seed 17223 |

| ​  | # 运行中： |

| ​  |  |

| ​  | ... |

| ​  | 完成于 0.000437 秒，6864.9875 次运行/秒，105263.1415 次断言/秒。 |

| ​  |  |

| ​  | 3 次运行，46 次断言，0 次失败，0 次错误，0 次跳过 |

在 `teardown` 方法中，你可以使用 `passed?` 方法来检测前一个测试是否成功。

## 在 Minitest 中创建模拟对象

Minitest 允许你创建模拟对象，这些对象模拟系统中现有对象的 API，通常提供一个预设的响应，而不是更昂贵或更脆弱的真实响应。Minitest 的模拟对象可以被验证，这意味着如果你期望被调用的方法在测试期间没有被调用，它会引发一个失败。

使用这些模拟对象期望，可以实现一种测试风格：不是通过验证方法的输出来测试其结果，而是通过验证它是否对其他方法进行了预期的调用来测试该方法的行为。

在 Minitest 中，模拟对象的创建方式与任何其他 Ruby 对象相同。然后，你可以通过 `expect` 方法添加你希望模拟对象响应的方法。最后，你可以选择使用 `verify` 来测试所有预期的方法是否都被调用。

例如，我们可以重写我们的播放列表构建器测试，这样我们就不需要创建一个“真实”的 `DBI` 实例。（“真实”一词加引号是因为，在这个人为设计的例子中，即使是之前代码中的 `DBI` 实例也是伪造的……）。在幕后，我们的播放列表构建器会在 `DBI` 实例上调用 `connect` 和 `disconnect`。

我们可以改为创建一个模拟对象：

[unittesting/test_playlist_builder_mock.rb](http://media.pragprog.com/titles/ruby5/code/unittesting/test_playlist_builder_mock.rb)

```ruby
require "minitest/autorun"
require_relative "playlist_builder"

class TestPlaylistBuilder < Minitest::Test
  def setup
    @database = Minitest::Mock.new
    @database.expect(:connect, true)
    @database.expect(:disconnect, false)
    @playlist_builder = PlaylistBuilder.new(@database)
  end

  def teardown
    @database.disconnect
    @database.verify
  end

  def test_empty_playlist
    assert_empty(@playlist_builder.playlist)
  end

  def test_artist_playlist
    @playlist_builder.include_artist("krauss")
    refute_empty(@playlist_builder.playlist, "Playlist shouldn't be empty")
    @playlist_builder.playlist.each do |entry|
      assert_match(/krauss/i, entry.artist)
    end
  end

  def test_title_playlist
    @playlist_builder.include_title("midnight")
    refute_empty(@playlist_builder.playlist, "Playlist shouldn't be empty")
    @playlist_builder.playlist.each do |entry|
      assert_match(/midnight/i, entry.title)
    end
  end

  # ...
end
```

*输出结果：*

| ​  | 运行选项：--seed 61004 |

| ​  | # 运行中： |

| ​  |  |

| ​  | ... |

| ​  | 完成于 0.000585 秒，5128.2049 次运行/秒，78632.4745 次断言/秒。 |

| ​  |  |

| ​  | 3 次运行，46 次断言，0 次失败，0 次错误，0 次跳过 |

现在，`setup` 方法将 `@database` 创建为一个 `Minitest::Mock`，然后设置期望，即测试将对该对象调用 `connect` 和 `disconnect`（这是由 `PlaylistBuilder` 在幕后完成的）。每个方法的第二个参数是模拟方法被调用时返回的值。在每个测试结束时，在 `teardown` 方法中，我们验证模拟对象，如果两个期望都未满足，则会引发失败。

Minitest 的模拟对象可以变得更复杂。模拟对象可以接受一个可选的第三个参数（一个参数数组）和一个可选的块参数。如果使用了这些参数，那么模拟对象只有在参数匹配时才接受方法调用。如果不匹配，当使用不匹配的参数调用时，它会引发一个 `MockExpectationError`。如果你想多次调用模拟对象，你需要有多个 `expect` 调用，它们按定义的顺序使用。

通常，我们希望覆盖现有对象上的一个方法，而不是创建一个完整的模拟对象（这不一定是推荐的做法，但很常见）。在 Minitest 中，你可以使用 `stub` 方法来实现这一点，该方法被添加到 `Object` 中，因此所有对象都可以使用。

`stub` 的第一个参数是你想要拦截的方法的名称，作为一个符号。第二个参数是你想要返回的值，或者你可以传递一个块参数。`stub` 的返回值是以下之一：

*   如果有块，则返回块的值。

*   如果第二个参数响应 `call`，则返回 `second_arg.call` 的结果，通常意味着它是一个 `Proc` 或 lambda。

*   如果前两个选项都不成立，则返回第二个参数本身。

因此，我们可以使用 `stub` 重写该测试的 setup，如下所示：

```ruby
def setup
  @database = DBI.new("DBI:mysql:playlists")
  @database.stub(:connect, true)
  @database.stub(:disconnect, true)
  @playlist_builder = PlaylistBuilder.new(@database)
end
```

这个版本调用 `stub`，使得对 `connect` 或 `disconnect` 的调用由 stubbing 功能处理，返回 `true`，而不是进行实际的方法调用。

Stubs 不会被验证，因此它们最适合用于将昂贵或不稳定的方法调用替换为预设值，作为某些更大逻辑的一部分。

如果你想要更复杂的模拟对象行为，长期存在的 Ruby 库 Mocha^([[19]](#f_0099.xhtml_FOOTNOTE-19)) 是在 Minitest 中使用模拟对象的下一步选择。

## 组织和运行测试

到目前为止，我们看到的测试用例都是可运行的 Ruby 程序。例如，如果 `Roman` 类的测试用例在一个名为 `test_roman.rb` 的文件中，我们可以使用以下命令从命令行运行测试：

```
$ ruby test_roman.rb
Run options: --seed 29842
# Running:
..
Finished in 0.000407s, 4914.0040 runs/s, 17199.0141 assertions/s.
2 runs, 7 assertions, 0 failures, 0 errors, 0 skips
```

Minitest 足够聪明，即使没有主程序也能运行测试。它收集所有测试用例类并依次运行每一个。

如果我们愿意，我们可以要求它根据命名模式运行特定的测试方法集：

```
$ ruby test_roman.rb -n test_range
Run options: -n test_range --seed 26287
# Running:
.
Finished in 0.000276s, 3623.1883 runs/s, 7246.3767 assertions/s.
1 runs, 2 assertions, 0 failures, 0 errors, 0 skips
```

在这种情况下，Minitest 将运行名称与传递给 `-n` 的文本完全匹配的测试方法。这相当严格。因此，如果你想根据命名模式运行多个测试，并在参数中包含任何正则表达式标点符号，Minitest 将根据正则表达式匹配测试名称：

```
$ ruby test_roman.rb -n /range/
Run options: -n /range/ --seed 52301
# Running:
.
Finished in 0.000321s, 3115.2648 runs/s, 6230.5296 assertions/s.
1 runs, 2 assertions, 0 failures, 0 errors, 0 skips
```

最后这个功能是分组测试的好方法。使用有意义的名称，你将能够运行（例如）所有与购物车相关的测试，只需运行 `-n /cart/` 的测试。

### 测试放在哪里



一旦你开始进行单元测试，很可能会发现自己生成的测试代码与生产代码一样多。所有这些测试都必须存放在某个地方。但如果你将它们与常规的生产代码源文件放在一起，你的目录会开始变得臃肿，最终每个生产源文件都会对应两个文件。

一个常见的解决方案是创建一个 `test/` 目录，将所有测试源文件都放在其中。然后将这个目录与包含你正在开发的代码的目录并列放置。例如，对于我们的罗马数字类，目录结构可能如下：

```
roman/
  lib/
    roman.rb
    OTHER FILES
  test/
    test_roman.rb
    OTHER TESTS
  OTHER STUFF
```

这种组织文件的方式效果很好，但会留下一个小问题：你如何告诉 Ruby 在哪里找到正在被测试的库文件？例如，如果我们的 `TestRoman` 测试代码位于 `test/` 子目录中，Ruby 如何知道在哪里找到我们试图测试的 `roman.rb` 源文件？

一个不可靠的选项是在测试代码的 `require` 语句中构建路径，并从 `test/` 子目录运行测试：

```ruby
require 'test/unit'
require '../lib/roman'

class TestRoman < Minitest::Test
  # ...
end
```

这通常行不通，因为我们的 `roman.rb` 文件本身可能需要我们正在编写的库中的其他源文件。`roman.rb` 文件将使用 `require`（不带前导 `../lib/`）加载它们，并且由于它们不在 Ruby 的 `$LOAD_PATH` 中，所以不会被找到。我们的测试根本无法运行。第二个不那么直接的问题是，一旦安装到目标系统上，我们将无法使用这些相同的测试来测试我们的类，因为那时它们将简单地通过 `require "roman"` 来引用。

你可以使用 `require_relative '../lib/roman'` 来实现这一点，这会更稳定，并且不假设任何关于加载路径的信息。一个更好的解决方案是假设你的 Ruby 程序是按照我们将在第 15 章 *Ruby Gems* 中讨论的惯例打包的。在这种安排下，你的应用程序的顶级 `lib` 目录被应用程序的所有其他组件假定在 Ruby 的加载路径中。那么你的测试代码将如下所示：

```ruby
require 'minitest/autorun'
require 'roman'

class TestRoman < Minitest::Test
  # ...
end
```

你可以使用以下命令运行它：

```
$ ruby -I path/to/app/lib path/to/app/test/test_roman.rb
```

通常情况下，你已经在应用程序的目录中，命令如下：

```
$ ruby -I lib test/test_roman.rb
```

现在是研究使用 Rake 来自动化测试的好时机（参见 *使用 Rake 构建工具*）。

### 测试套件

一段时间后，你会为你的应用程序积累相当数量的测试用例。你很可能会发现这些用例倾向于聚集：一组用例测试一组特定的功能，另一组测试另一组不同的功能。如果是这样，你可以将这些测试用例分组到测试套件中，让你可以将它们作为一个整体来运行。

这很容易做到。你创建一个 Ruby 文件，该文件要求 `minitest/autorun`，然后要求包含你想要分组的测试用例的每个文件。这样，你就构建了一个有用的测试材料层次结构。

*   你可以按名称运行单个测试。

*   你可以通过运行文件来运行该文件中的所有测试。

*   你可以将多个文件分组到一个测试套件中，并将它们作为一个单元运行。

*   你可以将测试套件分组到其他测试套件中。

这使你能够以可控的粒度级别运行单元测试，测试单个方法或整个应用程序。

大多数人似乎使用 `test_` 作为测试用例文件名的前缀。一个示例测试套件文件可能如下所示：

```ruby
require 'minitest/autorun'
require_relative 'test_connect'
require_relative 'test_query'
require_relative 'test_update'
require_relative 'test_delete'
```

现在，如果你在这个文件上运行 Ruby，你将执行你要求的四个文件中的测试用例。

## 使用 RSpec 进行测试

minitest 框架有很多优点。它很简单，并且在风格上与其他语言的框架（如 Java 的 JUnit 和 Python 的 pytest）兼容。

RSpec 有其不同的优势。它功能丰富（或者有些人会说“复杂”），并且它有一套不同的词汇来讨论测试。它还有不同的语法。即便如此，这种语法也影响了其他测试工具的设计，包括 Jasmine 和 Jest JavaScript 测试框架。

在 RSpec 中，重点不在于断言。相反，你编写期望。RSpec 非常关注驱动设计方面。因此，RSpec 的词汇（期望和规范）与你可能在编写代码之前推理代码的方式相关联。“规范”是你在编码之前会写的东西；“断言”是你用来描述已经存在的代码的东西。

需要明确的是，你可以在编写代码之后编写 RSpec，就像你可以在编写代码之前编写 minitest 一样。RSpec 的设计目标是鼓励将测试视为影响尚未编写的代码设计的一种方式，并以更接近自然语言的方式表达这些测试。然后，当你填充代码时，规范可以继续充当测试，验证你的代码是否符合你的期望。

让我们从一个简单的 RSpec 实际应用示例开始。

### 开始为网球比赛计分

草地网球使用的计分系统起源于中世纪。随着球员连续得分，他们的分数显示为 15、30 和 40。下一分就是胜利，除非你的对手也有 40。如果你们都打成 40 平，则适用不同的规则。第一个取得明显两分优势的球员获胜。有人说 0、15、30、40 系统是计分曾经使用钟面四分之一的扭曲。我们只是认为那些中世纪的人喜欢开个好玩笑。

我们想编写一个处理这种计分系统的类。让我们使用 RSpec 规范来驱动这个过程。我们使用 `gem install rspec` 安装 RSpec，或者将其放在我们的 `Gemfile` 中（参见第 15 章 *Ruby Gems*）。然后我们将创建我们的第一个规范文件：

[unittesting/bdd/1/ts_spec.rb](http://media.pragprog.com/titles/ruby5/code/unittesting/bdd/1/ts_spec.rb)

```ruby
RSpec.describe "TennisScorer" do
  describe "basic scoring" do
    it "starts with a score of 0-0"
    it "makes the score 15-0 if the server wins a point"
    it "makes the score 0-15 if the receiver wins a point"
    it "makes the score 15-15 after they both win a point"
  end
end
```

这个文件除了描述一个我们尚未编写的网球计分类应该如何开始行为之外，什么也没有。在类的声明内部是一个分组（`describe "basic scoring"`），其中包含一组四个期望，所有这些期望都以 `it` 开头。我们可以使用 `rspec` 命令运行这个规范。

```
$ rspec ts_spec.rb
****

Pending: (Failures listed here are expected and do not affect your suite's status)

  1) TennisScorer basic scoring starts with a score of 0-0
     # Not yet implemented
     # ./ts_spec.rb:3

  2) TennisScorer basic scoring makes the score 15-0 if the server wins a point
     # Not yet implemented
     # ./ts_spec.rb:4
```




这相当酷。执行测试会将我们的预期反馈回来，告诉我们每个测试都尚未实现。修复问题只需敲几下键盘。让我们从满足第一个期望开始——当游戏开始时，比分应为 0 比 0。我们将从完善规范开始：

[unittesting/bdd/2/ts_spec.rb](http://media.pragprog.com/titles/ruby5/code/unittesting/bdd/2/ts_spec.rb)

```ruby
require_relative "tennis_scorer"

RSpec.describe TennisScorer do
  describe "basic scoring" do
    it "starts with a score of 0-0" do
      ts = TennisScorer.new
      expect(ts.score).to eq("0-0")
    end

    it "makes the score 15-0 if the server wins a point"
    it "makes the score 0-15 if the receiver wins a point"
    it "makes the score 15-15 after they both win a point"
  end
end
```

我们的测试假设存在一个`TennisScorer`类，这体现在创建实例的代码行以及顶部的`RSpec.describe TennisScorer`代码行中。在其中，我们有第二个`describe`调用，它将我们的期望分组。我们的第一个期望现在关联了一个代码块。在该块内，我们创建一个`TennisScorer`，然后使用 RSpec 的期望语法来验证比分是否以“0-0”开始。RSpec 语法的这个特定方面可能引发最多争议——有些人喜欢它，有些人觉得它很别扭。无论如何，`expect(ts.score).to eq("0-0")`等同于`assert_equal("0-0", ts.score)`。

我们现在可以用同样的命令运行测试，但会看到测试失败，因为`TennisScorer`类不存在。

在我们创建该类并通过测试之前，让我们花点时间解释一下 RSpec 在这里做了什么。RSpec 是领域特定语言（DSL）的一个例子，这是一种建立在 Ruby 之上的替代语法，旨在更容易地表达测试的意图。像许多 Ruby DSL 一样，RSpec 利用 Ruby 的灵活性，生成的代码看起来并不完全像普通的 Ruby。

在尝试理解 RSpec 时，恢复完整的括号和隐式的 self 消息接收器作为实际发生情况的指南会很有帮助。以下是我们当前规范的完整括号版本：

[unittesting/bdd/2/ts_spec_paren.rb](http://media.pragprog.com/titles/ruby5/code/unittesting/bdd/2/ts_spec_paren.rb)

```ruby
require_relative "tennis_scorer"

RSpec.describe(TennisScorer) do
  self.describe("basic scoring") do
    self.it("starts with a score of 0-0") do
      ts = TennisScorer.new
      self.expect(ts.score).to(self.eq("0-0"))
    end

    self.it("makes the score 15-0 if the server wins a point")
    self.it("makes the score 0-15 if the receiver wins a point")
    self.it("makes the score 15-15 after they both win a point")
  end
end
```

加上所有括号后，代码结构变得更加熟悉。顶行显示`describe`是一个名为`RSpec`对象的方法，内部的`describe`和`it`行也是带有块参数的方法。实际上，我们还没有讨论这个结构如何组合在一起的一个重要部分（这是一个名为`instance_eval`的方法，在第 22 章 Ruby 对象模型与元编程中讨论），但基本思想是 RSpec 获取作为`describe`和`it`参数的块，保存它们，然后稍后调用它们以运行规范。

你可以看到实际的期望也只是一组方法调用。`expect`方法被调用，传入一个对象作为参数。该方法的结果被传递给`to`方法，而`to`方法本身接受一个由调用`eq`生成的参数。调用`eq`的结果是一个匹配器，RSpec 定义了一系列匹配器，它们与`to`方法（或其姊妹方法`not_to`）交互以确定期望是否被满足。

我们将设置我们的`TennisScorer`类，但只设置到足以满足这个断言的程度：

[unittesting/bdd/2/tennis_scorer.rb](http://media.pragprog.com/titles/ruby5/code/unittesting/bdd/2/tennis_scorer.rb)

```ruby
class TennisScorer
  def score
    "0-0"
  end
end
```

现在我们可以再次运行规范：

```
$ rspec ts_spec.rb
.***

Pending: (Failures listed here are expected and do not affect your suite's status)
  1) TennisScorer basic scoring makes the score 15-0 if the server wins a point
     # Not yet implemented
     # ./ts_spec.rb:10
  2) TennisScorer basic scoring makes the score 0-15 if the receiver wins a point
     # Not yet implemented
     # ./ts_spec.rb:11
  3) TennisScorer basic scoring makes the score 15-15 after they both win a point
     # Not yet implemented
     # ./ts_spec.rb:12

Finished in 0.0016 seconds (files took 0.04504 seconds to load)
4 examples, 0 failures, 3 pending
```

现在我们只有三个待定的规范；第一个已经满足了。

让我们编写接下来的几个规范（我为一个错误情况添加了一个新的）：

[unittesting/bdd/3/ts_spec.rb](http://media.pragprog.com/titles/ruby5/code/unittesting/bdd/3/ts_spec.rb)

```ruby
require_relative "tennis_scorer"

RSpec.describe TennisScorer do
  describe "basic scoring" do
    it "starts with a score of 0-0" do
      ts = TennisScorer.new
      expect(ts.score).to eq("0-0")
    end

    it "makes the score 15-0 if the server wins a point" do
      ts = TennisScorer.new
      ts.give_point_to(:server)
      expect(ts.score).to eq("15-0")
    end

    it "raises an error if it doesn't know the player" do
      ts = TennisScorer.new
      expect { ts.give_point_to(:referee) }.to raise_error(RuntimeError)
    end

    it "makes the score 0-15 if the receiver wins a point"
    it "makes the score 15-15 after they both win a point"
  end
end
```

这还不会通过，因为我们的`TennisScorer`类没有实现`give_point_to`方法。让我们修正这一点。我们的代码还没有完成，但现有的规范现在会通过：

[unittesting/bdd/3/tennis_scorer.rb](http://media.pragprog.com/titles/ruby5/code/unittesting/bdd/3/tennis_scorer.rb)

```ruby
class TennisScorer
  PLAYERS = %i[server receiver]

  def initialize
    @score = {server: 0, receiver: 0}
  end

  def score
    "#{@score[:server] * 15}-#{@score[:receiver] * 15}"
  end

  def give_point_to(player)
    raise "Unknown player #{player}" unless PLAYERS.include?(player)
    @score[player] += 1
  end
end
```

同样，我们将运行文件：



# RSpec 测试与匹配器

## 测试输出与重构

运行 `rspec ts_spec.rb` 命令后，我们得到了如下输出：

```
$ rspec ts_spec.rb
...
Pending: (Failures listed here are expected and do not affect your suite's status)
  1) TennisScorer basic scoring makes the score 0-15 if the receiver wins a point
     # Not yet implemented
     # ./ts_spec.rb:21
  2) TennisScorer basic scoring makes the score 15-15 after they both win a point
     # Not yet implemented
     # ./ts_spec.rb:22
Finished in 0.0031 seconds (files took 0.04484 seconds to load)
5 examples, 0 failures, 2 pending
```

我们现在已经满足了四个初始期望中的两个。但是，在继续之前，请注意规范中存在一些重复：我们所有的期望都创建了一个新的 `TennisScorer` 对象。我们可以通过在规范中使用 `before` 方法来修复这个问题。这有点像 `minitest` 中的 `setup` 方法，允许我们在执行期望之前运行代码。让我们使用这个特性，同时构建最后两个期望：

[unittesting/bdd/4/ts_spec.rb](http://media.pragprog.com/titles/ruby5/code/unittesting/bdd/4/ts_spec.rb)

```ruby
require_relative "tennis_scorer"

RSpec.describe TennisScorer do
  describe "basic scoring" do
    before(:example) do
      @ts = TennisScorer.new
    end

    it "starts with a score of 0-0" do
      expect(@ts.score).to eq("0-0")
    end

    it "makes the score 15-0 if the server wins a point" do
      @ts.give_point_to(:server)
      expect(@ts.score).to eq("15-0")
    end

    it "raises an error if it doesn't know the player" do
      expect { @ts.give_point_to(:referee) }.to raise_error(RuntimeError)
    end

    it "makes the score 0-15 if the receiver wins a point" do
      @ts.give_point_to(:receiver)
      expect(@ts.score).to eq("0-15")
    end

    it "makes the score 15-15 after they both win a point" do
      @ts.give_point_to(:receiver)
      @ts.give_point_to(:server)
      expect(@ts.score).to eq("15-15")
    end
  end
end
```

运行它：

```
$ rspec ts_spec.rb
.....
Finished in 0.00193 seconds (files took 0.04763 seconds to load)
5 examples, 0 failures
```

## 使用 `let` 方法

RSpec 为我们提供了一种替代的、首选的方式来设置作为测试条件的变量。`let` 方法创建了一个看起来像变量的东西，其值由计算一个代码块给出。这让我们可以编写以下内容：

[unittesting/bdd/5/ts_spec.rb](http://media.pragprog.com/titles/ruby5/code/unittesting/bdd/5/ts_spec.rb)

```ruby
require_relative "tennis_scorer"

RSpec.describe TennisScorer do
  describe "basic scoring" do
    let(:ts) { TennisScorer.new }

    it "starts with a score of 0-0" do
      expect(ts.score).to eq("0-0")
    end

    it "makes the score 15-0 if the server wins a point" do
      ts.give_point_to(:server)
      expect(ts.score).to eq("15-0")
    end

    it "raises an error if it doesn't know the player" do
      expect { ts.give_point_to(:referee) }.to raise_error(RuntimeError)
    end

    it "makes the score 0-15 if the receiver wins a point" do
      ts.give_point_to(:receiver)
      expect(ts.score).to eq("0-15")
    end

    it "makes the score 15-15 after they both win a point" do
      ts.give_point_to(:receiver)
      ts.give_point_to(:server)
      expect(ts.score).to eq("15-15")
    end
  end
end
```

`let` 代码块仅在关联的变量被使用时才进行计算，然后该代码块只计算一次，对该变量的后续使用将使用第一次计算时存储的值。

我们将在此停止，但我建议你获取此代码并继续开发它。编写如下期望：

```ruby
it "is 40-0 after the server wins three points"
it "is W-L after the server wins four points"
it "is L-W after the receiver wins four points"
it "is Deuce after each wins three points"
it "is Advantage-server after each wins three points and the server gets one more"
```

## RSpec 与匹配器

在前面的代码中，我们有点忽略了 RSpec 的匹配器——像 `expect(@ts.score).to eq("15-0")` 这样的行。RSpec 有丰富的匹配器语法，涵盖了 `minitest` 用不同断言所覆盖的相同领域。

我们已经见过 `eq`，但这个匹配器有点不寻常。RSpec 的许多匹配器以 `be` 开头，例如这组覆盖基本逻辑的匹配器：

```ruby
expect(value).to be_truthy
expect(value).to be_falsey
expect(value).to be_an_instance_of(Product)
expect(value.price).to be > 10
expect(value.price).to be_between(5, 15)
```

你可以在 `be >` 中用任何 Ruby 比较运算符替换大于符号。

RSpec 还为结构化数据提供了匹配器，例如对象、数组、哈希和字符串：

```ruby
expect(array).to contain_exactly(:a, :b, :c)

expect(hash).to include(key: value)

expect(string).to start_with("abc")
expect(string).to end_with("xyz")

expect(instance).to have_attributes(color: "blue")

expect(array_string_or_hash).to include("value")
```

此外，RSpec 有一个通用的匹配器 `match`，它可以应用于数组、字符串或哈希。通常，`match` 的参数是一个模式，如果期望值符合该模式，则期望通过。你可以使用其他 RSpec 匹配器来填充模式的一部分。

一些例子：

```ruby
expect(string).to match(/regex/)
expect(array).to match([3, 5])
expect(hash).to match(color: a_string_starting_with("b"))
```

最后一个例子表明，RSpec 为其大多数匹配器提供了别名，以便在内部使用时读起来更像自然语言，因此 `a_string_starting_with` 是 `starts_with` 的别名。这就是人们对 RSpec 的看法开始分歧的地方——有些人觉得这种语言上的文字游戏既优雅又聪明，而另一些人则觉得它令人困惑且过于复杂。

这很好地引出了 RSpec 的动态匹配器语法。

## 动态匹配器语法

通常，对象具有你想要测试的布尔方法。在 Ruby 中，社区标准是以 `?` 结尾的布尔方法，例如：`paperback?`。

```ruby
class Book
  def paperback?
    type == :paper
  end
end
```

你可以使用普通的 RSpec 语法在 RSpec 中测试此方法，它看起来像这样：

```ruby
expect(book.paperback?).to be_truthy
```

这很好，而且它有效。但如果你大声读出来，听起来很奇怪——更像是计算机在说话，而不是人在说话。你可能希望能够这样写：

```ruby
expect(book).to be_a_paperback
```

大声读出来，它听起来就像自然语言。

那么，为了让它在 RSpec 中工作，你需要做……什么都不用做。它已经可以工作了。



当 RSpec 遇到以 `be`、`be_a` 或 `be_an` 开头的匹配器时，它会对匹配器的名称进行一些解析，并在被测试的对象中查找相应的方法。如果匹配器没有参数，它会查找以问号结尾的谓词方法，因此 `expect(book).to be_a_paperback` 会查找 `book.paperback?`，如果找不到，则查找 `book.paperbacks?`。如果匹配器有参数，它会查找常规方法，因此 `expect(book).to be_published_at(Date.today)` 会查找 `book.published_at(Date.today)`。RSpec 对 `have` 和 `has` 也会做同样的处理。匹配器 `expect(book).to have_cover` 会查找 `book.has_cover?`，而 `expect(book).to have_author("Dave")` 会查找 `book.has_author("Dave")`。

还有一组接受代码块的匹配器。其通用结构是 `expect { SOMETHING }.to MATCHER`。最常用的可能是 `expect { }.to raise_error(arg)`，其中参数通常是一个 Ruby 异常类，如果代码块抛出了预期的错误，匹配器就会通过。参数也可以是匹配错误消息的字符串或正则表达式。

还有一系列基于 `expect { BLOCK 1 }.to change { BLOCK 2 }` 的匹配器。其工作原理如下：RSpec 运行代码块 2 并存储其值，然后运行代码块 1，接着再次检查代码块 2，如果代码块 2 的值发生了变化，匹配器就会通过。如果你想指定细节，可以在末尾链接额外的方法，例如 `expect { book.publish! }.to change { book.publication_date }.from(nil).to(Date.today)`。

RSpec 匹配器还有更多内容，包括创建自定义匹配器的能力。更多信息，请参阅 Myron Marston 和 Erin Dees 所著的 *Effective Testing with RSpec 3*。

### RSpec 与 Mocks

除了 minitest，RSpec 还允许你创建模拟对象和存根对象，并且默认提供了许多功能。以下是最常见功能的概述。

在 RSpec 中，假对象的通用术语是 `test double`（测试替身），即代表另一个对象的对象，类似于“特技替身”。创建它的最简单方法是使用 `double` 方法。你可以创建替身，并使用 RSpec 的 `allow` 方法为其分配要响应的方法：

```ruby
obj = double
allow(obj).to receive(:cost).and_return("cheap")
allow(obj).to receive(:name).and_return("banana")
obj.cost
obj.name
```

如果你向 `and_return` 传递多个参数，你就是在指定方法被多次调用时的响应。你可以通过链接 `.with` 来限制调用替身的参数，例如 `allow(obj).to receive(:availability).with("January").and_return(true)`。

你可以使用 `receive_messages` 方法一次性定义多个响应，该方法接受一个哈希。键成为要响应的方法，值是返回的假值：

```ruby
obj = double
allow(obj).to receive_messages(cost: "cheap", name: "banana")
obj.cost
obj.banana
```

或者，你可以通过直接向 `double` 传递关键字参数来使用快捷方式：

```ruby
obj = double(cost: "cheap", name: "banana")
obj.cost
obj.banana
```

在 minitest 中，我们讨论过通过在测试期间如果被模拟的方法未被调用则使测试失败来验证模拟对象。在 RSpec 中，你通过 `expect` 方法来管理这一点。

你可以在 spec 的主要操作之前对替身调用 `expect`。在这种情况下，`expect` 是 `allow` 的直接替代：

```ruby
obj = double
expect(obj).to receive(:cost).and_return("cheap")
expect(obj).to receive(:name).and_return("banana")
obj.cost
obj.banana
```

`expect` 方法的行为与 `allow` 相同，不同之处在于，在 spec 结束时，RSpec 会额外自动验证预期的方法是否已被调用。如果没有，它会使 spec 失败。

这种机制的一个缺点是，期望发生在 spec 的开头，但验证发生在结尾，并且是隐式的。这可能使 spec 难以阅读。另一种选择是在 spec 结尾使用稍有不同的 `expect` 形式：

```ruby
obj = double
allow(obj).to receive(:cost).and_return("cheap")
obj.cost
expect(obj).to have_received(:cost)
```

RSpec 中的 `allow` 和 `expect` 结构功能强大。你甚至可以将它们用于非测试替身的对象，以在现有对象上存根特定方法：

```ruby
kermit = Muppet.new
allow(kermit).to receive(:greeting).and_return("Hi ho")
```

测试替身的一个潜在问题是底层对象的 API 可能会更改，但测试及其存根方法却会继续通过。RSpec 通过 `instance_double` 变体提供了一些保护。`instance_double` 调用接受一个类作为参数：

```ruby
fake_product = instance_double(Product)
allow(fake_product).to receive(:name).and_return("pretzel")
```

现在，当你使用替身作为参数调用 `allow` 或 `expect` 时，RSpec 会检查相关类是否确实定义了你正在存根的方法。（还有一个类似的 RSpec 创建器 `class_double`，用于类方法而非实例方法。）如果该方法不存在，RSpec 会在声明点引发错误。

这仅仅是 RSpec mock 包的冰山一角。

## 下一步

在本章中，我们介绍了 Ruby 最常用的两个测试框架：minitest 和 RSpec。你应该使用哪一个？嗯，如果你正在处理一个已经使用了其中一个的项目，我们建议坚持使用那个。两者之间的差异并不大，不值得重写所有测试。

如果你正在开始一个新项目，请考虑你是否喜欢 RSpec 的语法。RSpec 可能使用更广泛，但一些著名的 Ruby 项目仍然使用 minitest，包括 Ruby on Rails。RSpec 初始复杂度更高，但也更灵活，并且开箱即用的功能更多。然而，归根结底，这是一个关于你更喜欢哪种语法以及哪种语法能让你编写更多测试的问题。

我们已经完成了 Ruby 语言的教程，现在是时候拓宽我们的视野，看看更大的 Ruby 工具生态系统了。

#### 脚注

[[19]](#f_0096.xhtml_FNPTR-19)

[`mocha.jamesmead.org`](https://mocha.jamesmead.org)

版权所有 © 2024, The Pragmatic Bookshelf.

# 第二部分

Ruby 及其环境

> Ruby 不仅仅是一种编程语言。它是一个完整的工具生态系统，使你能够利用该语言，并使其在各种不同环境中的各种任务中变得有价值。这些工具包括 Ruby 命令行程序本身、用于包含库的 Ruby gems 工具，以及用于与 Ruby 交互和调试的工具。Ruby 还支持自动文档，可以在各种编辑器和不同操作系统中使用，并且有针对不同环境性能优化的运行时版本。

# 第 14 章

从命令行使用 Ruby

如果你将 Ruby 用作脚本语言，你将从命令行启动它。在本章中，我们将探讨如何将 Ruby 用作命令行工具以及如何与操作系统环境交互。Ruby 程序从命令行启动的两种最常见方式是使用 Ruby 解释器本身和使用 Rake（一个使定义一系列相互关联的任务变得容易的实用程序）。你可能还想创建自己的命令行程序，Ruby 也可以提供帮助。

请注意，本章的一些细节仅适用于基于 Unix 的系统，如 Linux、MacOS 和 WSL。

## 调用 Ruby 命令




启动 Ruby 解释器并运行 Ruby 程序最直接的方式是从命令行调用 `ruby` 命令。无论 Ruby 部署在何种系统上，你都必须以某种方式启动 Ruby 解释器，而这样做使我们有机会向 Ruby 本身以及正在运行的脚本传递命令行参数。

Ruby 命令行调用由三部分组成，且三者均非必需：Ruby 解释器本身的选项、要运行的程序名称以及该程序的参数。

```
ruby <options> <--> <programfile> <arguments>^*
```

只有当你需要将传递给 Ruby 本身的选项与传递给正在运行的程序的选项分开时，才需要使用双破折号。最简单的 Ruby 命令是 `ruby` 后跟一个文件名：

```
$ ruby my_code.rb
```

此命令将导致 Ruby 解释器加载 `my_code.rb` 文件，解析它，然后执行它。

如果文件存在语法错误，Ruby 将尝试定位错误并指出问题所在。

以下是一个示例：

[rubyworld/syntax_error.rb](http://media.pragprog.com/titles/ruby5/code/rubyworld/syntax_error.rb)

```ruby
class HasAnError
  def this_method_ends
    p "it sure does"
  end

  def this_doesnt_end
    return "a thing"

  def this_one_is_also_right
    p "fine"
  end
end
```

```
sh: code/rubyworld/syntax_error.rb:12: syntax error, unexpected end-of-input,
    expecting 'end' or dummy end (SyntaxError)
```

Ruby 注意到了错误——一个缺失的 `end`——并尝试找到缺少 `end` 的项的实际位置。在这种情况下，它找对了。

命令 `ruby` 之后的任何选项都会发送给 Ruby 解释器。Ruby 解释器选项在命令行中第一个不以连字符开头的单词处结束，或者在特殊标志 `--`（两个连字符）处结束。

有几种方法可以在不传递文件名的情况下调用 Ruby 解释器。一种方法是使用 `-e` 命令行选项，它执行一行脚本。

这让我们可以将 Ruby 用作一个强大的命令行计算器。这是一个返回前五个平方数的单行命令：

```
ruby -e "p (1..5).map { _1 ** 2 }"
[1, 4, 9, 16, 25]
```

当你这样做时，请记住你运行的命令需要是一个字符串，并且你必须打印它，否则你将看不到结果。

你也可以使用 Unix 标准输入将文件通过管道传递给命令，然后使用 `Kernel#gets` 访问该文件：

```
ruby -e 'puts "line: #{gets}"' < testfile
```

这运行得很好，但它只处理文件的第一行。然而，我们可以使用 Ruby 的 `while` 表达式子句在单行中循环处理文件：

```
$ ruby -ne 'puts "line: #{$_}" while gets' < testfile
line: This is line one
line: This is line two
line: This is line three
line: And so on...
```

在这个代码片段中，我们不仅利用了 `while` 子句，还使用了 Ruby 全局变量 `$_`，它包含 `gets` 调用读取的最新文本。因此，`while gets` 读取该行并将其放入 `$_`，而语句体则打印出该行。

不过，对于你可能经常做的事情来说，末尾的那个 `while` 看起来有点笨拙。要是有什么快捷方式就好了：

```
$ ruby -ne 'puts "line: #{$_}"' < testfile
line: This is line one
line: This is line two
line: This is line three
line: And so on...
```

`-n` 命令行选项将发送给 Ruby 解释器的任何其他内容包装在一个 `while gets; <INPUT>; end` 循环中。这通常是一个使用 `-e` 传递的单行命令，但并非必须如此。你可以有一个处理单行输入的脚本文件，并使用 `-n` 将该脚本应用于整个输入。

现在，看起来，那个 `puts` 语句似乎是样板代码，结果发现也有一个快捷方式……算是吧：

```
ruby -pe '"line: #{$_}"' < testfile
This is line one
This is line two
This is line three
And so on...
```

`-p` 选项的行为类似于 `-n`，但它也会在输入时打印该行，而不是我们正在处理的行，这有时很有帮助。

循环输入还有一个变体，即 `-a` 自动分割模式。设置 `-a` 后，传入的 `gets` 行会自动使用 `String#split` 进行分割，结果存入全局变量 `$F`。默认分隔符是空格，但你可以使用命令行选项 `-F` 设置分隔符，例如 `-F"\n"`。因此，此代码使用 `-a` 来分割输入中的行：

```
$ ruby -nae 'puts "line: #{$F}"' < testfile
line: ["This", "is", "line", "one"]
line: ["This", "is", "line", "two"]
line: ["This", "is", "line", "three"]
line: ["And", "so", "on..."]
```

而此代码使用 `-F` 来设置自定义分隔符：

```
$ ruby -F"i" -nae 'puts "line: #{$F}"' < testfile
line: ["Th", "s ", "s l", "ne one\n"]
line: ["Th", "s ", "s l", "ne two\n"]
line: ["Th", "s ", "s l", "ne three\n"]
line: ["And so on...\n"]
```

最后澄清一点——如果选项没有任何参数，它们可以堆叠在一起，因此 `-nae` 等同于 `-n -a -e`。

如果命令行上没有文件名，或者文件名是单个连字符，Ruby 将从标准输入读取程序源代码。

程序本身的参数跟在程序名称之后：

```
$ ruby -w - "Hello World"
```

在这个代码片段中，`-w` 将启用警告，然后 Ruby 将从标准输入读取一个程序，并将字符串 `"Hello World"` 作为参数传递给该程序。我们稍后将讨论如何处理传入的命令行参数。

## Ruby 命令行选项

以下是 Ruby 命令行选项的完整列表，大致按功能组织。

### 决定 Ruby 运行内容的选项

`-0[octal]`

`0` 标志（数字零）指定记录分隔符字符（如果没有数字跟在后面，则为 `\0`）。`-00` 表示段落模式：记录由两个连续的默认记录分隔符字符分隔。`0777` 一次读取整个文件（因为它是非法字符）。设置 `$/`。

`-a`

与 `-n` 或 `-p` 一起使用时启用自动分割模式；相当于在每次循环迭代顶部执行 `$F = $_.split`。

`-c`

仅检查语法；不执行程序。

`--copyright`

打印版权声明并退出。

`-e 'command'`

将 `command` 作为一行 Ruby 源代码执行。允许使用多个 `-e`，这些命令被视为同一程序中的多行。如果存在 `-e` 时省略了 `programfile`，则在 `-e` 命令运行后停止执行。使用 `-e` 运行的程序可以在条件中使用范围和正则表达式——整数范围与当前输入行号进行比较，正则表达式与 `$_` 进行匹配。

`-F pattern`

指定用作 `split` 默认值的输入字段分隔符（`$;`）（影响 `-a` 选项）。

`-h`, `--help`

显示简短的帮助屏幕。

`-l`

启用自动行尾处理；将 `$\` 设置为 `$/` 的值，并自动修剪每个输入行。

`-n`

假设你的程序被包裹在 `while gets; ...; end` 循环中。例如，一个简单的 `grep` 命令可以如下实现：

```
$ ruby -n -e "print if /wombat/" *.txt
```

`-p`

将你的程序代码置于循环 `while gets; ...; print; end` 中。

```
$ ruby -p -e "$_.downcase!" *.txt
```

`--version`

显示 Ruby 版本号并退出。

### 改变解释器工作方式的选项

`--backtrace-limit=num`



设置当程序发送回溯信息（例如程序意外终止时）时，发送到标准错误的回溯行数限制。默认值为 `-1`，表示无限制回溯。

`-C directory`

在执行前将工作目录更改为 `directory`。

`-d`, `--debug`

将 `$DEBUG` 和 `$VERBOSE` 设置为 true。你的程序可以利用此选项启用额外的跟踪。

`--disable={FEATURE}`

禁用 *可启用或禁用的功能* 中描述的某项功能。

`-Eex[:in]`, `--encoding=ex[:in]`, `external-encoding=encoding`, `internal-encoding=encoding`

指定从外部读取和写入数据的默认字符编码。此选项可用于设置外部编码（假定的文件内容编码）以及可选的默认内部编码（读取时文件内容会转码为此编码，写入时从此编码转码）。单个 `encoding` 参数的格式为 `-E external`、`-E external:internal` 或 `-E :internal`。

`-I directories`

指定要添加到 `$LOAD_PATH` (`$:`) 开头的目录。可以使用多个 `-I` 选项。每个 `-I` 后面可以跟多个目录，在类 Unix 系统上用冒号分隔，在 DOS/Windows 系统上用分号分隔。

`-i [extension]`

就地编辑 `ARGV` 中的文件。对于 `ARGV` 中命名的每个文件，你写入标准输出的任何内容都将作为该文件的内容保存回去。如果提供了扩展名，则会创建文件的备份副本，如以下代码示例所示：

```
$ ruby -pi.bak -e "gsub(/Perl/, 'Ruby')" *.txt
```

`--jit`, `--rjit`, `--yjit`

启用 Ruby 中两种即时编译器之一。基于 Rust 的编译器可以使用 `--jit` 或 `--yjit` 启用，而实验性的基于 Ruby 的版本可以使用 `--rjit` 启用。3.3 之前的 Ruby 版本还有 `-mjit`。JIT 编译器旨在提高长时间运行的 Ruby 应用程序的性能。两种编译器都有各自的一些命令行选项。

`-r library`

在执行前加载指定的库或 gem。

`-S`

使用 `RUBYPATH` 或 `PATH` 环境变量查找程序文件。

`-s`

在程序文件名之后、任何文件名参数或 `--` 之前发现的任何命令行开关，将从 `ARGV` 中移除，并设置为以该开关命名的全局变量。在以下示例中，此操作的效果是将变量 `$opt` 设置为 `"electric"`：

```
$ ruby -s prog -opt=electric ./mydata
```

`-v`, `--verbose`

将 `$VERBOSE` 设置为 true，这会启用详细模式。同时打印版本号。在详细模式下，会打印编译警告。如果命令行上没有出现程序文件名，Ruby 将退出。

`-w`

启用警告模式，这类似于详细模式，不同之处在于，如果命令行上没有程序文件，它会从标准输入读取程序。我们建议使用 `-w` 运行你的 Ruby 程序。

`-W level`

设置发出的警告级别。`level` 为 2（或未指定级别）时，等同于 `-w`，会给出额外的警告。如果 `level` 为 1，则以标准（默认）警告级别运行。使用 `-W0` 时，绝对不给出任何警告（包括使用 `Object.warn` 发出的警告）。

`-x [directory]`

剥离 `#!ruby` 行之前的文本，如果提供了 `directory`，则将工作目录更改为该目录。

### 其他选项

`--dump option…`

告诉 Ruby 转储各种内部状态项。`options…` 是一个逗号或空格分隔的列表，包含 `insns`、`insns_without_opt`、`parsetree`、`parsetree_with_comment` 和 `yydebug` 中的一个或多个。此选项面向 Ruby 核心开发者。

### 可启用或禁用的功能

所有这些功能都可以使用 `--enable=gems` 或 `--disable=did_you_mean` 等选项从命令行显式启用或禁用。

`did_you_mean`

启用后，`NameError` 还会显示在接收对象上搜索到的、可能为预期消息的类似命名消息的结果。当你记不清想要的消息名称时很有用。默认启用。

`error_highlight`

启用后，错误消息将带有箭头，突出显示触发错误的确切行部分。在跟踪长行代码中链接多个方法调用的错误时很有用。默认启用。

`frozen-string-literal`

启用后，其作用相当于在所有 Ruby 文件开头放置了魔术注释 `# frozen_string_literal: true`。此注释会导致所有字符串字面量在未调用 `freeze` 的情况下被隐式冻结。默认禁用。

`gems`

阻止 Ruby 从 `require` 自动加载 RubyGems。默认启用。

`rjit`

启用 `rjit` 编译器。默认禁用。

`rubyopt`

阻止 Ruby 检查 `RUBYOPT` 环境变量。在你想要保护的环境中，你可能应该禁用此功能。默认启用。

`syntax_suggest`

启用 `syntax_suggest` 工具，该工具在加载代码时提供更好的语法错误处理。

`yjit`

启用 `yjit` 编译器。默认禁用。

## 将你的代码变成可执行程序

当你想运行代码时，必须调用 `ruby my_code.rb` 有点笨拙；如果你能直接使用 `my_code.rb` 会更容易。这更像是一个操作系统技巧而不是 Ruby 技巧，但在 Unix 系统上，只需几个步骤即可实现。

首先，你需要通过更改文件模式使文件可执行。简单来说，文件模式是决定当前用户是否可以读取、写入或执行给定文件的元数据。通常，在基于 Unix 的系统上，使文件可执行的命令是 `chmod +x <FILENAME>`。`chmod` 命令是 Unix 中“更改文件模式”的说法，`+x` 表示“使其可执行”，`FILENAME` 是文件名。有关 Unix 命令行的更多信息，请参见附录 3 *命令行基础*。

使文件可执行后，我们还需要告诉 Unix 文件可执行意味着什么。对于 Ruby 脚本，我们的意思是“通过 Ruby 运行时运行此文件”。我们通过文件第一行的一个特殊注释来告诉 Unix 系统，该注释以 `#!` 开头，并包含应使用的解释器程序的名称。（此注释通常被称为“shebang”，因为它由两个字符组成：`#`（音乐中的升号）和 `!`（程序员通常称之为“bang”））。

在大多数情况下，用于调用 Ruby 的 shebang 命令可以这样写：

```
#!/usr/bin/env ruby

# Ruby code goes here
```

出于奇怪的 Unix 原因，路径 `/usr/bin/env` 是确保你运行正确 shell 的常见跨平台方式，而 `ruby` 是 Ruby 解释器。（你可以使用其他方式指定 Ruby 解释器，但这是在大多数常见 Unix 设置中运行脚本最推荐的方式。）

总之，一旦你完成了这两个步骤，你就可以直接调用你的脚本：

```
$ my_code.rb
```

如果出于某种原因你想将命令行选项传递给 Ruby 本身（例如，你可能想以警告模式运行），你可以通过设置一个名为 `RUBYOPTS` 的环境变量来实现：

```
RUBYOPTS="-w" my_code.rb
```

Ruby 解释器默认会在启动前查看该环境变量中的选项。

文件名之后的任何参数都会传递给 Ruby 代码本身，所以现在是展示如何访问这些参数的好时机……

## 处理传递给你代码的命令行参数

就像你可以将参数传递给 Ruby 代码中的方法一样，你也可以将参数从命令行传递给 Ruby 脚本本身。Ruby 提供了捕获传递给脚本的参数并允许你将其作为脚本的一部分进行读取和解析的机制。

### ARGV



程序文件名之后的所有命令行参数，都会以全局数组 `ARGV` 的形式供你的 Ruby 程序使用。例如，假设 `test.rb` 包含以下程序：

```ruby
ARGV.each { |arg| p arg }
```

如果你使用以下命令行调用它：

```bash
ruby -w test.rb "Hello World" a1 1.6180
```

它将生成以下输出：

```
"Hello World"
"a1"
"1.6180"
```

这里有一个针对所有 C 程序员的注意事项。在 Ruby 中，`ARGV[0]` 是程序的第一个参数，而不是程序名。当前程序的名称可通过全局变量 `$0` 获取，它被别名为 `$PROGRAM_NAME`。`ARGV` 中的所有值都是字符串。

如果你的程序从标准输入读取（或使用下一节将描述的特殊对象 `ARGF`），`ARGV` 中的参数将被视为文件名，Ruby 将从这些文件中读取。如果你的程序同时接受参数和文件名，请确保在从文件读取之前，将非文件名的参数从 `ARGV` 数组中清空。

### ARGF

命令行程序通常接受零个或多个要处理的文件名列表，然后依次读取这些文件并执行相应操作。想象一个命令，它接受一系列日志文件并逐行处理，例如 `process.rb log1 log2 log3`。能够将所有日志文件参数视为单个逻辑文件对象会非常方便。

Ruby 提供了一个便捷对象，通过名称 `ARGF` 引用，用于处理对这些文件的访问，允许你将这些文件视为单个数据流。`ARGF` 对象的数据取自 `ARGV` 中的值。其假设是，当你使用 `ARGF` 时，`ARGV` 数组中的所有元素都是文件名。这意味着在使用 `ARGF` 开始读取之前，任何非文件名的参数都需要从 `ARGV` 数组中移除。相反，你在代码中添加到 `ARGV` 的任何文件名，都将像通过命令行提供一样，可供 `ARGF` 使用。我们建议你在开始从 `ARGF` 读取之前完成所有 `ARGV` 操作。

`ARGF` 对象定义了与 `IO` 相同的大部分读取方法，包括 `gets`、`read` 和 `readline`。如果你从 `ARGF` 读取，Ruby 将打开名称为 `ARGV` 第一个元素的文件，并对其进行 I/O 操作。如果你在继续读取时到达该文件的末尾，Ruby 会关闭它，将其从 `ARGV` 数组中移出，然后打开列表中的下一个文件。在某个时刻，当你读完最后一个文件后，`ARGF` 将返回文件结束条件（例如，`gets` 将返回 `nil`）。如果 `ARGV` 初始为空，`ARGF` 将从标准输入读取。

你可以使用 `ARGF.filename` 获取当前正在读取的文件名，使用 `ARGF.file` 获取当前的 `File` 对象。`ARGF` 在 `ARGF.lineno` 中跟踪已读取的总行数——如果你需要当前文件中的行号，请使用 `ARGV.file.lineno`。这是一个使用此信息的程序：

```ruby
while (line = gets)
  printf "%d: %10s[%d] %s", ARGF.lineno, ARGF.filename, ARGF.file.lineno, line
end
```

如果我们运行它，并传递几个文件名，它将复制这些文件的内容。

```bash
$ ruby copy.rb testfile otherfile
1: testfile[1] This is line one
2: testfile[2] This is line two
3: testfile[3] This is line three
4: testfile[4] And so on...
5: otherfile[1] ANOTHER LINE ONE
6: otherfile[2] AND ANOTHER LINE TWO
7: otherfile[3] AND FINALLY THE LAST LINE
```

### ARGF 文件的就地编辑

就地编辑是从 Perl 继承而来的一种技巧。它允许你修改通过命令行传入的文件内容，同时保留原始内容的备份副本。

要启用就地编辑，请通过 `-i [_ext_]` 命令行选项或在代码中调用 `ARGF.inplace_mode=_ext_`，为 Ruby 指定用于备份文件的扩展名。

现在，当你的代码读取命令行给出的每个文件时，Ruby 将通过附加备份扩展名来重命名原始文件。然后，它将创建一个与原始文件同名的新文件，并将其打开以写入标准输出。例如，你可能会编写如下程序：

```ruby
while (line = gets)
  puts line.chomp.reverse
end
```

你可以这样调用它：

```bash
$ ruby -i.bak reverse.rb testfile otherfile
```

结果是 `testfile` 和 `otherfile` 现在将包含反转的行，而原始文件将保存在 `testfile.bak` 和 `otherfile.bak` 中。

为了更精细地控制对这些文件的 I/O，你可以使用 `ARGF` 提供的方法。它们很少使用，因此我们不在这里记录它们，而是建议你参考在线文档。

### 选项解析

Ruby 将所有选项打包到 `ARGV` 数组中，这非常方便。如果你有一个复杂的脚本，并且希望你的脚本使用传统的选项模式，例如类似 `-a true --database sqlite` 的形式，那么 `ARGV` 数组就不够用了。你还希望能够根据这些选项在脚本中运行相应的代码来响应它们。Ruby 提供了方便命名的 `OptionParser` 类，允许你根据命令行选项运行代码，或将这些选项转换为更方便的数据对象。

这里的 API 有点棘手，但基本上，你需要做以下几件事：

*   创建 `OptionParser` 的一个新实例。

*   告诉该实例它应该响应的各种选项，以及对每个选项应该做什么。

*   告诉该实例进行解析，并在解析时对选项执行某些操作。

在此过程中，`OptionParser` 实例还会为你做一些事情，包括根据选项自动生成 `--help` 响应。我们还要在这里指出，`OptionParser` 类有几种不同的方式来完成我们在本节讨论的内容。我们只讨论主要的一种，但官方 API 参考中有其他选项。

要创建解析器，你可以使用 `parser = OptionParser.new`。然后你可以使用 `on` 方法定义要匹配的选项。对于选项解析器来说，选项是以下两种之一：

*   短选项：一个短横线和一个字符，例如 `-x`

*   长选项：两个短横线和多个字符，例如 `--database`

基本思想是一样的，`on` 方法被调用时传入选项、一个可选的描述字符串，以及一个在选项出现在 `ARGV` 中时被调用的代码块。你还可以为同一个选项定义短版本和长版本。

[rubyworld/option_1.rb](http://media.pragprog.com/titles/ruby5/code/rubyworld/option_1.rb)

```ruby
require "optparse"

parser = OptionParser.new

sort_type = nil
parser.on("-a", "Alphabetical") do
  sort_type = :alphabetical
end

parser.on("--recent", "Most Recent") do
  sort_type = :recency
end

parser.on("-s", "--size", "Size") do
  sort_type = :size
end

parser.parse!

p "we are sorting by #{sort_type}"
```

在这个例子中，每个选项都在设置一个 `sort_type` 局部变量。使用 `on` 创建的选项按照它们定义的顺序被调用，因此如果多个选项被调用，最后一个定义的选项将生效。末尾的 `parse!` 是实际触发选项解析的地方，它也表明你已经完成了选项的定义。

此时，如果你使用 `--help` 选项调用你的脚本（无论是通过 `ruby` 还是将其作为独立的可执行脚本），你将获得一个有用的帮助信息：



# Ruby 命令行选项与环境变量

## 使用 `OptionParser`

运行以下命令查看帮助信息：

```
$ ruby code/rubyworld/option_1.rb --help
Usage: option_1 [options]
    -a Alphabetical
    --recent Most Recent
    -s, --size Size
```

你可以使用 `banner` 方法在帮助列表顶部添加一条消息，例如：`parser.banner = "Usage: option_1.rb [options]"`。

如果你调用时指定了某个选项，相应的值就会被设置：

```
$ ruby code/rubyworld/option_1.rb -a
"we are sorting by alphabetical"
```

通常，你希望命令行选项能接受一个参数，例如 `-xSort` 或 `--database postgres`。你也可以使用 `OptionParser` 来指定这些参数。一般来说，做法是在选项后面添加全大写的文本，例如 `SORT`。实际文本并不重要，只要在那里放一个标记即可。如果文本标记被方括号包围，则参数是可选的；否则，选项是必需的。这里有一个小怪癖：必需的参数与长选项之间用空格分隔，但可以紧贴短选项，所以 `-x THING` 或 `-xTHING` 都可以，但长选项只能是 `--example THING`。可选参数在两种情况下都用空格分隔。如果你在同一个调用中指定了多个选项——例如同时指定长选项和短选项——那么参数只需要指定一次，它将应用于该调用中的所有选项。

无论如何，选项的参数随后会作为参数传递给代码块：

```ruby
# rubyworld/option_2.rb
require "optparse"

parser = OptionParser.new

sort_type = nil

parser.on("-sSORT", "Sort Type") do |value|
  sort_type = value
end

parser.on("-a [DIR]", "Alphabetical") do |value|
  sort_type = :alphabetical
end

parser.on("--recent DATE", "Most Recent") do
  sort_type = :recency
end

parser.on("-h", "--height [METRIC]", "Height") do
  sort_type = :size
end

parser.parse!

p "we are sorting by #{sort_type}"
```

你还可以对选项进行更多操作，例如限制值或强制类型转换——请务必查阅官方 API 文档。

定义完所有选项后，你需要告诉 `OptionParser` 执行操作。同样，`OptionParser` 类提供了几种不同的机制，但大多数时候，我们认为你会想要调用 `parse!`。

调用 `parse!` 会触发对 `ARGV` 数组的遍历，调用遇到的任何选项的代码块，并破坏性地从 `ARGV` 中移除这些选项及其参数。移除选项可以让你轻松地混合选项和非选项，例如执行 `my_code.rb -x --database postgres other_file other_thing`。然后 `parse!` 会移除选项开关，最终 `ARGV` 等于 `["other_file", "other_thing"]`。

你还可以指定一个关键字参数 `into:`，它接受一个现有对象（通常是一个哈希），并导致所有解析后的选项被放入该参数中。键是选项本身。值是代码块的返回值，如果没有代码块则是参数值，如果既没有代码块也没有参数，则为 `true`：

```ruby
# rubyworld/option_3.rb
require "optparse"

parser = OptionParser.new

parser.on("-x") do
  puts "yep, do the x thing"
  true
end

parser.on("-yTYPE", "--y") do |value|
  puts "There's a y with #{value}"
  value
end

options = {}
parser.parse!(into: options)

p ARGV
p options
```

如果你想要一个更强大的框架来构建 CLI 界面，你应该看看 `Thor`，它使用不同的 API 将子命令和选项附加到代码的不同部分。

### 程序终止

`exit` 方法会终止你的程序，并向操作系统返回一个状态值。然而，与某些语言不同，`exit` 不会立即终止程序——`exit` 首先会引发一个 `SystemExit` 异常，你可以捕获它，然后执行一些清理操作，包括运行任何注册的 `at_exit` 方法和对象终结器。

## 访问环境变量

你可以使用预定义的变量 `ENV` 来访问操作系统环境变量。它响应与 `Hash` 相同的方法。从技术上讲，`ENV` 实际上不是一个哈希——它是一个单独的类——但如果需要，你可以使用 `ENV#to_h` 将其转换为 `Hash`。

```ruby
ENV['SHELL']
ENV['HOME']
ENV['USER']
ENV.keys.size
ENV.keys[0, 4]
```

### 标准环境变量

Ruby 在首次启动时会读取一些环境变量的值。这些变量会修改解释器的行为。Ruby 使用的一些环境变量列在下表中。

* * *

**表 4. Ruby 环境变量**

| 变量名 | 描述 |
| --- | --- |
| `DLN_LIBRARY_PATH` | 指定动态加载模块的搜索路径。 |
| `HOME` | 指向用户的主目录。用于展开文件和目录名中的 `~`。 |
| `LOGDIR` | 如果未设置 `$HOME`，则指定指向用户主目录的备用指针。仅由 `Dir.chdir` 使用。 |
| `OPENSSL_CONF` | 指定 OpenSSL 配置文件的位置。 |
| `PATH` | Unix 的文件搜索路径列表，Ruby 在调用 `Kernel#system` 时使用它。 |
| `RUBY_YJIT_ENABLE` | 启用 YJIT 即时编译器。 |
| `RUBYLIB` | 指定 Ruby 程序的附加搜索路径（`$SAFE` 必须为 0）。 |
| `RUBYLIB_PREFIX` | （仅限 Windows）通过向每个组件添加此前缀来修改 `RUBYLIB` 搜索路径。 |
| `RUBYOPT` | 指定 Ruby 的附加命令行选项；在解析实际命令行选项后检查（`$SAFE` 必须为 0）。 |
| `RUBYPATH` | 使用 `-S` 选项时，指定 Ruby 程序的搜索路径（默认为 `PATH`）。 |
| `RUBYSHELL` | 指定在 Windows 下生成进程时使用的 shell；如果未设置，也会检查 `SHELL` 或 `COMSPEC`。 |

* * *

其他 Ruby 工具，如 `Bundler` 或你的 Ruby 版本管理器，也会添加环境变量。

Ruby 使用几个环境变量来管理其运行时的垃圾收集器。这些变量都以 `RUBY_GC` 开头，你可以通过输入 `man ruby` 在 Ruby 的手册页中找到它们。类似地，一些以 `RUBY_THREAD` 或 `RUBY_FIBER` 开头的变量控制线程和纤程分配的内存量。这些变量通常用于调整长时间运行的 Ruby 程序的性能。

### 写入环境变量

Ruby 程序可以写入 `ENV` 对象。在大多数系统上，这会更改相应环境变量的值。但是，此更改仅对进行更改的进程及其后续生成的子进程可见。环境变量的这种继承在下面的代码中进行了说明。一个子进程更改了一个环境变量，此更改被它随后启动的进程继承。但是，此更改对原始父进程不可见。（这证明了父母永远不知道他们的孩子在做什么。）

```ruby
# rubyworld/envvar.rb
```



# Ruby 库的查找与 Rake 构建工具

## Ruby 如何查找其库

你使用 `require` 将库引入你的 Ruby 程序。其中一些库随 Ruby 一起提供，一些可能已打包为 RubyGems，还有一些可能是你自己编写的。Ruby 是如何找到它们的？

让我们从基础开始。当 Ruby 为你的特定机器构建时，它会预定义一组标准目录来存放库文件。这些目录的位置取决于具体的机器。你可以通过命令行使用类似以下命令来确定：

```bash
$ ruby -e 'puts $LOAD_PATH'
```

在我们的 MacOs 机器上，安装了 rbenv，这会产生以下列表：

```
/opt/homebrew/Cellar/rbenv/1.2.0/rbenv.d/exec/gem-rehash
/Users/noel/.rbenv/versions/3.3.0-dev/lib/ruby/site_ruby/3.3.0+0
/Users/noel/.rbenv/versions/3.3.0-dev/lib/ruby/site_ruby/3.3.0+0/arm64-darwin23
/Users/noel/.rbenv/versions/3.3.0-dev/lib/ruby/site_ruby
/Users/noel/.rbenv/versions/3.3.0-dev/lib/ruby/vendor_ruby/3.3.0+0
/Users/noel/.rbenv/versions/3.3.0-dev/lib/ruby/vendor_ruby/3.3.0+0/arm64-darwin23
/Users/noel/.rbenv/versions/3.3.0-dev/lib/ruby/vendor_ruby
/Users/noel/.rbenv/versions/3.3.0-dev/lib/ruby/3.3.0+0
/Users/noel/.rbenv/versions/3.3.0-dev/lib/ruby/3.3.0+0/arm64-darwin23
```

`site_ruby` 目录用于存放你添加的模块和扩展。架构相关的目录（本例中为 `arm64-darwin21`）存放特定于该机器的可执行文件和其他内容。所有这些目录都会自动包含在 Ruby 的库搜索路径中。

有时这还不够。也许你正在开发一个用 Ruby 编写的大型项目，你和你的同事已经构建了一个庞大的 Ruby 代码库。你希望团队中的每个人都能访问所有这些代码。而且，出于某些原因，你不想将其打包为 Ruby gem，你只希望它位于文件树中的一个已知位置。

你有几个选项可以实现这一点。你可以将环境变量 `RUBYLIB` 设置为一个或多个要搜索的目录列表。（条目之间的分隔符在 Windows 上是分号；在 Unix 上是冒号。）如果你的程序不是 setuid，你可以使用命令行参数 `-I` 来做同样的事情。

Ruby 变量 `$:` 是一个用于搜索已加载文件的位置数组。正如我们所看到的，这个变量被初始化为标准目录列表，加上你使用 `RUBYLIB` 和 `-I` 指定的任何额外目录。你总是可以从运行中的程序内部向这个数组添加目录。在 Ruby 1.9 之前，这是一个常见的惯用法：

```ruby
$: << File.dirname(__FILE__)
require 'other_file'
```

这会将运行文件的目录添加到搜索路径中，以便后续的 `require` 可以在那里找到 `other_file.rb`。现在我们使用 `require_relative` 代替。

```ruby
require_relative 'other_file'
```

## 使用 Rake 构建工具

另一种组织代码以便从命令行轻松调用的方法是使用一个名为 Rake 的实用工具程序。Rake 由 Jim Weirich 编写，最初是作为 Unix 构建实用程序 Make 的 Ruby 版本实现的。然而，将 Rake 称为构建实用程序会忽略其真正的威力。实际上，Rake 是一个自动化工具——它是一种将你在项目中执行的所有任务放入一个整洁地方的方式。

Rake 为你提供了一种定义小任务和任务依赖关系的便捷方式，允许你说明一个特定任务需要先运行另一个任务。Rake 还允许你根据文件扩展名自动执行文件之间的转换，例如，将所有 `.csv` 文件转换为 `.json`。

让我们从一个例子开始。当你编辑文件时，你可能会在工作目录中积累备份文件。在 Unix 系统上，这些文件通常与原始文件同名，但附加了一个波浪号字符。在 Windows 机器上，文件通常具有 `.bak` 扩展名。

我们可以编写一个 Ruby 程序来删除这些文件。对于 Unix 机器，它可能看起来像这样：

```ruby
require "fileutils"
files = Dir["*~"]
FileUtils.rm(files, verbose: true)
```

`FileUtils` 模块定义了用于操作文件和目录的方法（参见库部分中的描述）。我们的代码使用了它的 `rm` 方法。我们使用 `Dir` 类返回当前目录中与给定模式匹配的文件名列表，并将该列表传递给 `rm`。

让我们将此代码打包为一个 Rake 任务——一个 Rake 可以为我们执行的代码块。

默认情况下，Rake 在当前目录（及其父目录）中搜索名为 `Rakefile` 的文件。此文件包含 Rake 可以运行的任务定义。

因此，将以下代码放入名为 `Rakefile` 的文件中：

```ruby
desc "Remove files whose names end with a tilde"
task :delete_unix_backups do
  files = Dir["*~"]
  rm(files, verbose: true) unless files.empty?
end
```

尽管它没有 `.rb` 扩展名，但 `Rakefile` 实际上只是一个 Ruby 代码文件。Rake 定义了一个环境和方法，包括 `desc` 和 `task`，然后执行 `Rakefile`。

`desc` 方法为紧随其后的任务提供单行文档。`task` 方法定义了一个可以从命令行执行的 Rake 任务。参数是任务的名称（一个符号），后面的块是要执行的代码。在这里我们可以直接使用 `rm`——`FileUtils` 中的所有方法在 Rake 文件中都自动可用。

我们可以从命令行调用此任务：

```bash
$ rake delete_unix_backups
```

一个快速说明：如果你使用 Ruby on Rails，`rails` 命令也会搜索可用的 Rake 任务，因此在 Rails 应用程序中，你可以将其作为 `rails delete_unix_backups` 执行。

好的，现在让我们在同一个 `Rakefile` 中编写第二个任务。这个任务删除 Windows 备份文件。

```ruby
desc "Remove files with a .bak extension"
task :delete_windows_backups do
  files = Dir["*.bak"]
  rm(files, verbose: true) unless files.empty?
end
```

我们可以使用 `rake delete_windows_backups` 运行此任务。

但假设我们的应用程序可以在两个平台上使用，我们希望让用户在任一平台上删除备份文件。我们可以编写一个组合任务，但 Rake 给了我们一个更好的方法——它允许我们组合任务。例如，这是一个新任务：

```ruby
desc "Remove Unix and Windows backup files"
task delete_backups: [:delete_unix_backups, :delete_windows_backups] do
  puts "All backups deleted"
end
```



任务名为 `delete_backups`，它依赖于另外两个任务。这并非某种特殊的 Rake 语法。我们只是向任务方法传递了一个 Ruby 哈希，其中包含一个条目，键是任务名，值是前置任务列表。Rake 会解析这个哈希来创建任务依赖列表。在这种情况下，Rake 将在执行 `delete_backups` 任务之前，按照列出的顺序执行这两个特定于平台的任务：

```
$ rake delete_backups
rm entry~
rm index.bak list.bak
All backups deleted
```

如果这些依赖任务本身还有自己的依赖任务，那么那些任务会先执行。因此，可以构建复杂的任务执行树，同时保持每个单独的任务相对较小。

我们当前的 Rakefile 在 Unix 和 Windows 删除任务之间存在一些重复。由于它只是 Ruby 代码，我们可以定义一个 Ruby 方法来消除这种重复：

```ruby
def delete(pattern)
  files = Dir[pattern]
  rm(files, verbose: true) unless files.empty?
end

desc "Remove files whose names end with a tilde"
task :delete_unix_backups do
  delete("*~")
end

desc "Remove files with a .bak extension"
task :delete_windows_backups do
  delete("*.bak")
end

desc "Remove Unix and Windows backup files"
task delete_backups: [:delete_unix_backups, :delete_windows_backups] do
  puts "All backups deleted"
end
```

这里编写的所有任务都使用当前目录，但你可能希望在通过命令行传递的任意目录上运行任务（类似 `rake delete_unix_backups subdir`）。但这里有个问题：

```
$ rake delete_unix_backups subdir
Don't know how to build task 'subdir'
(See the list of available tasks with `rake --tasks`)
```

Rake 将命令行参数解释为另一个要运行的任务。（Rake 不会将 `-d` 这样的标志参数解释为任务，但这对我们这里没有帮助。）

如果你确实想向 Rake 传递命令行参数，有几个选择。Rake 有一种机制允许命令行参数，但有点复杂。

首先，你需要在任务中定义参数，语法是在任务定义中将它们设置为额外的参数：

```ruby
def delete(dir, pattern)
  files = Dir["#{dir}/#{pattern}"]
  rm(files, verbose: true) unless files.empty?
end

desc "Remove files with a .bak extension"
task :delete_windows_backups, [:dir] do
  delete(args[:dir], "*.bak")
end

desc "Remove files whose names end with a tilde"
task :delete_unix_backups, [:dir] do |t, args|
  delete(args[:dir], "*~")
end

task :delete_backups, [:dir]: [:delete_unix_backups, :delete_windows_backups]
```

因此，任务的第二个参数是所有预期命令行参数名称的数组。如果任务既有依赖项又有预期的命令行参数，那么哈希将以命令行参数为键，如 `task :delete_backups, [:dir]: [:delete_unix_backups, :delete_windows_backups]`。定义任务的块接受一个新参数，这段代码称之为 `args`。该参数是一个哈希，键是在任务定义中指定的名称（本例中为 `:dir`），值是从命令行传递的值。

命令行调用有点奇怪：

```
$ rake delete_backups[code]
```

参数放在方括号内，如果有多个参数，用逗号分隔，如 `$ rake delete_backups[code,verbose]`。作为额外的语法陷阱，方括号前或逗号两侧不能有空格。所以这有点别扭。

更别扭的是，如果你使用 Z shell，这根本行不通，因为 Z shell 将方括号用于自己的目的。你可以通过定义别名 `alias rake="noglob rake"` 来绕过这个问题，这将关闭 Z shell 对命令使用方括号的功能。（如果你不使用 Z shell 或者这段话没有意义，可以安全地忽略它。）

所以，虽然你可以使用 Rake 传递命令行参数，但语法并不简单。一个值得考虑的替代方案是直接使用 `OptionParser`。使用 `OptionParser`，你可以在 `--` 之后传递参数，它们将被传递给任务并解析。这有点棘手，因为你想确保不获取 `--`，所以你需要添加一个 `OptionParser` 调用来澄清这一点：

```ruby
def delete(dir, pattern)
  files = Dir["#{dir}/#{pattern}"]
  rm(files, verbose: true) unless files.empty?
end

desc "Remove files whose names end with a tilde"
task :delete_unix_backups do
  dir = "."
  parser = OptionParser.new
  parser.on("-d DIR") { |opt| dir = opt }
  args = parser.order!(ARGV) {}
  parser.parse!(args)
  delete(dir, "*~")
end
```

然后你可以用 `rake delete_unix_backups -- -d code` 调用它。`parse!` 命令从 `ARGV` 中移除选项，防止 Rake 将它们视为自己的任务。

如果一个 Rake 任务名为 `default`，那么当你不带参数调用 Rake 时（只需 `$ rake`），它将被执行。大多数 Ruby 应用程序和 gem 将默认任务设置为运行测试。Rake 还允许你设置两个特殊变量 `CLEAN` 和 `CLOBBER`，它们最初是一个空文件列表，你可以向其中添加，如 `CLEAN << Dir["*.bak"]`。如果这些列表不为空，Rake 会自动定义两个名为 `clean` 和 `clobber` 的任务，分别删除各自文件列表中的所有文件。术语“clean”和“clobber”继承自 Make。通常，“clean”删除中间文件但保留最终文件，而“clobber”删除中间和最终文件。

你可以使用以下命令找到 Rake 文件实现的任务列表（或者更准确地说，有描述的任务）：

```
$ rake -T
(in /Users/dave/BS2/titles/ruby4/Book/code/rake)
rake delete_backups  # Remove Unix and Windows backup files
rake delete_unix_backups  # Remove files whose names end with a tilde
rake delete_windows_backups  # Remove files with a .bak extension
```

本节仅涉及 Rake 的全部功能。它可以处理文件之间的依赖关系（例如，如果源文件之一发生更改，则重新构建可执行文件），它知道运行测试和生成文档，甚至可以为你打包 gem。Martin Fowler 写了一篇关于 Rake 的很好的概述^([[21]](#f_0111.xhtml_FOOTNOTE-21))，如果你有兴趣深入了解的话。

## 构建环境

当 Ruby 为特定架构编译时，用于构建它的所有相关设置（包括编译它的机器架构、编译器选项、源代码目录等）都会写入库文件 `rbconfig.rb` 中的 `RbConfig` 模块。安装后，任何 Ruby 程序都可以使用此模块获取 Ruby 编译方式的详细信息：

```ruby
require "rbconfig"
include RbConfig
CONFIG["host"]  # => "arm64-apple-darwin23"
CONFIG["libdir"]  # => "/Users/noel/.rbenv/versions/3.3.0-dev/lib"
```



扩展库使用此配置文件在任意给定架构上正确编译和链接。

## 下一步

既然我们已经了解了如何从命令行运行 Ruby 文件以及在 Ruby 中使用命令行和环境选项，接下来我们将深入探讨整个 Ruby gems 系统，用于打包工具、管理依赖和组织代码。

#### 脚注

[[20]](#f_0106.xhtml_FNPTR-20)

[`whatisthor.com`](http://whatisthor.com)

[[21]](#f_0109.xhtml_FNPTR-21)

[`martinfowler.com/articles/rake.html`](http://martinfowler.com/articles/rake.html)

版权所有 © 2024, The Pragmatic Bookshelf.

# 第 15 章

## Ruby Gems

作为 Ruby 开发者的一大巨大优势，是能够利用其他 Ruby 开发者编写的、并与社区共享的整个生态系统中的有用工具。这些工具被称为 gems，这个术语既可以指代单个工具，也可以指代管理工具打包和分发的代码库。Ruby 标准附带了 RubyGems，一个用于安装和管理 Ruby gems 的命令行工具，以及 Bundler，一个用于创建 gem 版本清单的工具，以确保所有开发者使用相同的依赖集。

你不仅可以使用现有的 gems，还可以编写自己的 gem。即使你不打算分享你的 gem，Ruby gem 的基本结构也是你应用程序的一个良好骨架。如果你确实想分享你的 gem，你可以通过中央仓库 [`www.rubygems.org`](http://www.rubygems.org) 来实现。

## 安装和管理 Gems

所有 RubyGems 工具都是 Ruby 的标准组成部分，包括命令行应用程序 `gem`，你可以用它来处理许多与 RubyGems 相关的需求。Ruby gems 遵循标准化格式，提供关于 gem 的元数据，最重要的是关于该 gem 可能依赖的任何其他 gem 的元数据。`gem` 命令行工具知道在中央仓库中查找 gems，但你也可以将其指向其他来源。使用其他来源允许你维护一个私有 gem 仓库，例如，作为存放你不希望公开的内部工具的地方。

在本节中，我们将讨论直接从命令行管理 gems，这很有用，但请记住，在任何稍微复杂的应用程序中，大部分安装和 gem 管理将由 Bundler 处理，我们将在 ​*使用 Bundler 管理 Gems 组*​ 中探讨。

### 搜索 Gems

让我们从查找一个要安装的 gem 开始。到目前为止，我们讨论过的唯一 gem 是 RSpec，它将是一个适合我们目的的例子。要下载一个 gem，我们需要知道该 gem 在中央 gems 仓库中存储的确切名称。在这种情况下，这是相当典型的，gem 的内部名称 `rspec` 是其通俗名称 RSpec 的小写版本。

Gem 命名可能很复杂，特别是如果 gem 名称包含多个单词。你可以通过几种不同的方式找到 gem 的官方名称。

如果你访问 RubyGems 网站 `rubygems.org`，你会看到一个非常显眼的搜索功能。在搜索栏中输入“RSpec”会给我们一个搜索结果列表，告诉我们 `rspec` 是该 gem 的官方名称，并且有很多 gem 的名称以 `rspec-` 开头。（RSpec 被拆分成几个较小的 gems，并且还有一些使用相同命名约定的 RSpec 扩展。）点击 RSpec 会带我们到 RSpec 的 RubyGems 页面。

这个页面包含很多有用的信息，包括 gem 的名称、其自我描述（“BDD for Ruby”）、当前版本（截至撰写本文时为 3.12.0）、以前版本的列表以及 gem 所有者的列表。右栏包括 gem 的下载次数、在 Gemfile 中包含该 gem 或从命令行安装它的语法（我们稍后会讲到）、主页链接、源代码仓库链接（通常与主页链接相同），以及一些其他链接，对于大多数 gem 来说，这些链接都会指向同一个 GitHub 页面。

你可以从命令行获取其中一些信息：

```
$ gem search rspec -erd
rspec (3.12.0)
Authors: Steven Baker, David Chelimsky, Myron Marston
Homepage: http://github.com/rspec

rspec-3.12.0
```

`gem search` 命令在本地和远程 gem 仓库中搜索文本参数。这里使用的选项是 `-e` 表示“精确”，即搜索精确匹配而不是部分匹配（部分匹配会给我们一两页包含“rspec”这个词的 gems），`-r` 表示“仅远程”，`-d` 表示“详细信息”（没有这个我们只会得到 gem 的名称）。

如果我们想列出本地的 gems，命令是 `gem list`。你可以在 [`guides.rubygems.org/command-reference`](https://guides.rubygems.org/command-reference) 找到所有 `gem` 命令行命令的完整描述。

### 安装 Gem

确定 gem 后，下一步是在本地安装它，你可以使用 `gem install` 来完成：

```
$ gem install rspec
Successfully installed rspec-3.12.0
Parsing documentation for rspec-3.12.0
Installing ri documentation for rspec-3.12.0
Done installing documentation for rspec after 0 seconds
1 gem installed
```

生成的文本告诉我们 RSpec 的最新版本已经安装，以及通过 `ri` 工具（我们将在第 19 章 ​*记录 Ruby*​ 中讨论）安装的 RSpec 文档。如果有未安装的依赖 gems，此时也会被安装。（运行此命令的机器已经安装了 RSpec 的依赖项。）

安装 gem 意味着什么？首先，`gem` 工具与你当前的 Ruby 运行时交互，将 gem 放置在一个已知位置。

我们可以找出那个位置：

```
$ gem which rspec
/Users/noel/.rbenv/versions/3.3.0/lib/ruby/gems/3.3.0/gems/rspec-3.12.0/lib/rspec.rb
```

如果你在 Unix 平台上运行 `gem install` 并且没有使用 Ruby 版本管理器，你需要在命令前加上 `sudo`，因为默认情况下本地 gems 会安装到共享系统目录中。

确切位置将取决于你使用的操作系统和 Ruby 版本管理器。在这种情况下，Ruby 版本管理器在我的主目录中维护一个隐藏目录，用于它管理的所有 Ruby 版本（`/Users/noel/.rbenv/versions`），以及当前运行版本的特定子目录（`/3.3.0`）。在该目录内，其余结构由 Ruby gems 管理。有一个用于该版本的通用目录集（`/lib/ruby/gems/3.3.0/gems`），一个用于此 gem 的特定目录（`/rspec-3.12.0`），然后是 gem 实际主脚本的路径，该脚本通常会安装使用该 gem 所需的一切（`lib/rspec.rb`）。

| Gem 版本号 |
| --- |
| ![images/aside-icons/info.png](img/info.png) | 你可能想知道为什么 gem 文件的路径包含两个基于版本的、看似冗余的文件夹名称，在我们的例子中是 3.3.0 和 3.3.0。这两个目录由系统的不同部分管理。外部的 3.3.0 由 Ruby 版本管理器管理，如果你安装了多个 Ruby 版本，你会看到它们各自有不同的目录。这意味着每个 Ruby 版本都有自己的每个 gem 的独立副本。（这也意味着你可以通过删除不再使用的 Ruby 版本来回收一些磁盘空间。）内部的 3.3.0 由 Ruby 本身管理，是 Ruby 用于查找 gems 的目录名称。每个 Ruby 版本在这里应该只有一个目录。 |



现在 gem 已经安装完毕，这意味着任何 Ruby 程序都可以通过 `require "rspec"` 来使用 RSpec 库，就像它是 Ruby 标准库的一部分一样。你需要查阅每个 gem 的文档来了解如何使用它。通常，这些文档可以从 gem 的主页上找到。

`gem` 命令有很多选项，但你最可能使用的是 `-v` 或 `--version`。当我们安装 RSpec 时，RubyGems 安装了该 gem 的最新版本。有时，你实际上需要的 gem 版本并非最新，通常是为了与特定版本的 Ruby 兼容。你可以在命令行中使用 `-v "3.0.0"` 或任何你需要的实际版本字符串来指定版本。你可以在本地安装同一个 gem 的多个版本，但普通的 `require` 语句会加载版本号最高的那个。如果你需要使用不同的版本号，我们推荐使用 Bundler。

安装 gem 后，你可以使用 `gem open <GEMNAME>` 在本地浏览源代码，这会在你当前的系统编辑器中打开该 gem 的目录。你可以编辑 gem 中的文件，由于 Ruby 是解释型语言，这些编辑会立即生效，解释器会加载你的更改。最常见的用例是添加日志语句以辅助调试。如果你被自己的编辑搞得太混乱，命令 `gem pristine <GEMNAME>` 会重新安装原始 gem，而 `gem uninstall <GEMNAME>` 会移除该 gem。

## 使用 Bundler 管理 gem 组

gem 非常棒，任何规模合理的 Ruby 程序都可能依赖许多 gem，而每个 gem 又可能有自己的 gem 依赖。这本身很容易成为一个管理问题。如何在同一台机器上运行多个可能使用不同版本 gem 的程序？或者，由于 gem 不断变化，如何保证参与应用开发的每个人都使用相同的一组 gem？

这两个问题以及更多问题的答案都是 Bundler。^([[22]](#f_0118.xhtml_FOOTNOTE-22)) Bundler 本身就是一个 Ruby gem，它管理一个清单文件，记录项目中使用的 gem 及其版本。Bundler 允许你指定使用的版本，并将你的 Ruby 程序限制为只能找到 Bundler 认可的特定版本的 gem。

要使用 Bundler，你首先必须安装它。它是一个 Ruby gem，所以 `gem install bundler` 就能为你完成安装。安装后你会得到 `bundler` 命令行程序，然后用它来管理你的 gem。

### 构建 Gemfile

要有效使用 Bundler，你需要在一个名为 `Gemfile` 的文件中列出应用程序中所有的 gem。`Gemfile` 应该位于应用程序的根目录中。

这是一个小示例，它恰好是本书代码示例和代码管理（至少目前是）所使用的 `Gemfile`（稍作编辑）：

```ruby
source "https://rubygems.org"

ruby "3.3.0"

gem "debug"
gem "i18n"
gem "nokogiri"
gem "pry"
gem "pry-byebug"
gem "rack"
gem "rackup"
gem "rspec"
gem "solargraph"
gem "standard"
gem "yard"
```

`Gemfile` 由一系列不同的语句组成，描述了项目使用的所有 gem 的集合。`Gemfile` 实际上是 Ruby 代码，这意味着每一行实际上都是一个 Ruby 方法调用（不带括号），并且如果 `Gemfile` 变得更复杂，可以使用 Ruby 语法。

第一行声明了一个源，我们使用的是 `"https://rubygems.org"`，这是 RubyGems 的中央仓库，但你也可以创建自己的服务器并将其用作源。许多公司使用内部 gem 服务器来分发不公开的通用内部代码。你可以声明多个源，但建议只设置一个顶级源，并限制次要源的范围。（稍后你会看到如何操作。）

下一行指定了此应用程序期望的 Ruby 版本。正如我们在上一节所看到的，Ruby gem 与特定版本的 Ruby 匹配，并为不同版本分别存储。这行代码指定了一个精确的 Ruby 版本——与 gem 声明不同，Ruby 版本必须是精确的。

之后，我们声明 gem。每个 gem 声明以单词 `gem` 开头，后跟 gem 的官方名称。gem 列表的顺序无关紧要，但按字母顺序排列被认为是礼貌的。

这是一个相当基础的 `Gemfile`，你很快就会看到，但它可以变得更复杂。

### 使用 Gemfile

现在我们有了 `Gemfile`，我们最可能做以下三件重要的事情：

*   安装列出的 gem。

*   运行一个能够访问这些 gem（且仅限这些 gem）的程序。

*   当新版本发布时更新 gem。

#### Bundle Install

要安装一组 gem，你使用命令 `bundle install`，它会对 `Gemfile` 中列出的所有 gem 执行 `gem install`。如果你运行该命令，你会看到类似下面的示例。（确切的输出取决于已安装的内容。）

```
$ bundle install
Fetching gem metadata from https://rubygems.org/.........
Fetching ast 2.4.2
Installing ast 2.4.2
... MORE GEMS ...
Bundle complete! 6 Gemfile dependencies, 40 gems now installed.
Use `bundle info [gemname]` to see where a bundled gem is installed.
```

如果你将该输出与前面列出的本书的 `Gemfile` 进行比较，你会看到 Bundler 安装的第一个 gem 是 `ast`，这很有趣，因为我们的 `Gemfile` 并没有引用 `ast`。

Bundler 不仅安装我们 `Gemfile` 中列出的 gem，还安装它们的依赖项以及传递依赖项，一路向下。Bundler 将这些文件下载到与常规 `gem install` 完全相同的位置，这意味着它取决于你的操作系统和 Ruby 版本管理器。除非另有指定，Bundler 会安装 gem 的最新版本。

当你使用 Bundler 安装你的 `Gemfile` 时，Bundler 会创建一个新文件 `Gemfile.lock`。这个锁文件很重要，因为它是 Bundler 存储已安装 gem 实际版本的地方。

```
GEM
  remote: https://rubygems.org/
  specs:
    ast (2.4.2)
    backport (1.2.0)
    benchmark (0.2.0)
    concurrent-ruby (1.1.10)
    debug (1.5.0)
      irb (>= 1.3.6)
      reline (>= 0.2.7)

    ... THERE'S MORE, LOCK FILES CAN GET LONG ...

  PLATFORMS
    arm64-darwin-21

  DEPENDENCIES
    debug
    i18n
    nokogiri
    rspec
    solargraph
    standardrb

  RUBY VERSION
    ruby 3.3.0p0

  BUNDLED WITH
    2.4.20
```

这显示了每个 gem 加载的实际版本，对于 `debug`，它显示了依赖的 gem（`irb` 和 `reline`）以及每个依赖项的可接受版本范围。最后列出了 bundle 构建所针对的平台（此信息用于包含本机组件的 gem，因此需要由操作系统在本地编译）、Ruby 版本和 Bundler 版本。

锁文件的存在是为了精确快照应用程序使用的所有 gem 的版本。当再次调用 `bundle install` 时，如果存在 `Gemfile.lock` 文件，Bundler 会使用锁文件中的信息来确定安装每个 gem 的哪个版本。锁文件（如果存在）是确定应安装哪个版本 gem 的最可信来源。



如果在我安装这个 bundle 之后，RSpec 发布了新版本，我的 bundle 将继续使用锁文件中列出的旧版本，直到我显式地更新 RSpec 的版本。

这很棒，因为将来任何在这个代码库上工作的开发者都会自动使用 Bundler 来安装与其他所有开发者完全相同的 gem 版本集合。（当然，“任何开发者”不仅指其他人，也指六个月后的你。）

### Bundle Exec 和 Bundle.require

能够加载特定版本的 gem 是个好的开始，但你还需要在运行代码时能够找到这些特定版本。你可能有多个不同的应用程序使用不同版本的 RSpec。RubyGems 会为你存储所有这些不同的版本，但每个单独的应用程序都需要根据其锁文件匹配到它期望的版本。我们如何确保在使用 `require` 时得到预期的 gem 版本？

Bundler 提供了一个名为 `bundle exec` 的命令来为你管理这些簿记工作。你通过在要运行的任何命令前加上 `bundle exec` 来使用它，例如 `bundle exec rspec spec/my_spec.rb`。

`bundle exec` 命令会对你的环境进行一些操作。基本上，它修改了 RubyGems 本身，将 RubyGems 限制为仅加载 bundle 中的 gem，同时它也管理命令行环境，使普通的命令行操作能够正常进行而不会出现意外。例如，调用 `rspec`（这是一个由 gem 创建的可执行脚本）需要一些后台环境管理来确保调用正确版本的 RSpec。

或者，在你的代码内部，在使用任何 gem 之前，你可以使用 `require "bundler/setup"`，这将执行相同的 RubyGems 操作来管理对 gem 的引用，并会自动加载 gem，这样你就不必单独 `require` 它们。许多框架，如 Ruby on Rails，会将 Bundler 设置作为其常规启动过程的一部分。也就是说，如果你 `bundle exec` 的代码中也包含了 `require "bundler/setup"`，那也没问题，管理工作只会执行一次。

如果你厌倦了输入 `bundle exec`，并且你使用的 gem 在运行时不会自动加载（比如 RSpec），Bundler 提供了 binstubs，这是一种让 Bundler 在特定的可执行 Ruby 程序（由你的 gem 定义）周围创建包装程序的方式，该程序在启动前会调用 Bundler。

正如你将在编写和打包你自己的代码为 Gems 中看到的，gem 可以向其用户表明存在作为 gem 一部分的顶级可执行命令。RSpec 这个 gem 提供了 `rspec` 命令作为其测试运行器。但如果我们不想一直输入 `bundle exec rspec`，我们可以要求 Bundler 为我们创建一个 binstub。

```
$ bundle binstubs rspec
rspec has no executables, but you may want one from a gem it depends on.
rspec-core has: rspec
```

哎呀。原来 `rspec` gem 本身几乎没有代码。它只是将 RSpec 的所有依赖部分汇集到一处的一种方式。让我们再试一次：

```
$ bundle binstubs rspec-core
```

这里没有输出，但我们现在在 `bin/rspec` 有一个文件了。（如果你调用 `bundle binstubs` 而不指定一个 gem，它会遍历你 bundle 中的所有 gem 并为它们创建所有的 binstubs。）

生成的二进制文件包含一些样板代码以确保环境正确，但主要部分在最后：

```ruby
require "rubygems"
require "bundler/setup"

load Gem.bin_path("rspec-core", "rspec")
```

它要求 `bundler/setup`，然后通过 RubyGems 加载 `rspec` 脚本。结果，你现在有了一个 `bin/rspec`，其行为与 `bundle exec rspec` 相同。

如果你觉得这并没有好多少，那么你可以设置你的 Unix shell 的 `$PATH` 变量，例如 `export PATH="./bin:$PATH"`，然后你就可以像以前一样使用 `$ rspec`，并且 `./bin` 中的版本将被首先找到并执行。如果这一段话不清楚，请查看附录 3 命令行基础以获取背景信息。

默认情况下，当你通过 `Bundler.require` 或 `require "bundler/setup"` 使用 Bundler 时，每个 gem 将以其 gem 名称自动加载。换句话说，`gem rspec` 意味着 `require "rspec"`。在某些情况下，这种行为没有帮助。有时 gem 实际上有一个与 gem 名称不同的 require 文件（这在过去更常见，但 gem 已经倾向于采用使 Bundler 更易于使用的约定）。有时 gem 在程序顶部加载时具有不良行为，而你只想在特定点 `require` 它——也许它会执行额外的日志记录或其他操作。

你可以通过在 `gem` 代码行中添加 `require:` 关键字选项来控制 require 行为。如果选项是 `false`，则 gem 不会被自动 require：

```ruby
gem "rspec", require: false
```

如果选项是一个字符串，那么 gem 会被自动 require，但使用的是 `require` 选项的名称而不是 gem 的名称。更少见的情况是，如果 gem 是一个字符串数组，当 Bundler 自动加载时，这些名称中的每一个都会被 require。

### Bundle Update

现在我们已经加载了 gem 并确保使用了正确的版本，一切都很棒。持续了一段时间。但后来，时间流逝，gem 的新版本发布了。尽管 Bundler 让我们的 gem 保持稳定很棒，但我们还是想升级。

升级的命令是 `bundle update`。如果在没有参数的情况下调用，它会将 `Gemfile` 中的所有 gem 更新到最新版本（或版本说明符允许的最新版本，我们稍后会看到），然后会相应地更新整个 `Gemfile.lock`。通常，Bundler 会在更新之前尝试解决现有的版本依赖关系。但你可以用 `bundle update --all` 强制它重新考虑整个文件。你可以通过删除 `Gemfile.lock` 并重新运行 `bundle install` 来获得相同的功能，这个事实你可能想记在心里，以备 Bundler 的依赖管理似乎停滞不前的那一天使用。

你可以通过在命令后列出这些 gem 来更新 `Gemfile` 的子集，例如 `bundle update rspec`。你列出的 gem 可以是 `Gemfile` 本身中明确列出的 gem，也可以是锁文件中的任何依赖项。Bundler 将把列出的 gem 更新到它们的最新版本（同样受版本说明符限制），并会更新这些 gem 的所有依赖项。可能有一些原因让你不想更新下游依赖项，在这种情况下，你可以在 `bundle update` 命令末尾附加 `--conservative` 选项。

### Gemfile 选项

你在构建 Gemfile 中看到的 `Gemfile` 是一个最小化的文件。特别是，每个 gem 列表可以有选项，用于指定有关从何处获取相关 gem 的更多信息。

#### 版本控制

关于 gem 要列出的最重要的信息是是否限制其版本。如果你不指定版本，Bundler 将加载最新版本。但你可能不希望 Bundler 加载最新版本。如果你依赖于 gem 在过程中添加的某个功能，你可能想指定一个最低版本。如果你知道 gem 的未来版本会破坏兼容性，你会想添加一个最高版本。或者，你可能想说“除非我明确说明，否则不要更新这个 gem”。

当你将 gem 添加到 `Gemfile` 时，你可以添加一个或多个可选的版本说明符。（我们将在编写和打包你自己的代码为 Gems 中看到，单个 gem 也使用版本说明符来管理它们的依赖列表。）

最简单的版本说明符只是一个精确的版本号：

```ruby
gem rspec, "3.11.0"
```




指定精确的版本号意味着 Bundler 不会擅自更改版本，但也意味着你失去了响应版本变化或需求的灵活性。如果你想将该版本设为最低要求，可以使用大于或大于等于符号。

| ​  | `gem rspec, ">= 3.11.0"`​ |

类似地，`<` 或 `<=` 运算符将版本设为上限。如果你设定了版本上限，通常是有原因的，我们建议在 Gemfile 中添加注释，说明原因以及如何解除上限。否则，随着时间的推移，你会在 Gemfile 中积累多个想要升级但又担心负面副作用的 gem。问问我们是怎么知道的。

你可以使用完整的 Ruby 运算符集来指定版本——下表概述了它们在上下文中的含义。

* * *

表 5. 版本运算符

| 运算符 | 描述 |
| --- | --- |
| `=` | 精确版本匹配。主版本号、次版本号和修订号必须完全相同。 |
| `!=` | 任何不是指定版本的版本。 |
| `>` | 任何大于（即使在修订级别）指定版本的版本。 |
| `<` | 任何小于指定版本的版本。 |
| `>=` | 任何大于或等于指定版本的版本。 |
| `<=` | 任何小于或等于指定版本的版本。 |
| `~>` | 悲观版本约束运算符，官方名称。有时被称为 "twiddle-wakka" 或 "squiggle rocket"，因为 Ruby 社区包罗万象。此运算符允许在新版本与当前版本仅在最后指定的数字不同时进行更新。 |

* * *

表中的最后一个运算符（`~>`）需要稍作解释。其理念是允许可能为错误修复的补丁更新，但不允许可能包含破坏性更改的较大更新。因此，你可能想指定 `gem "rspec", "~> 3.11.0"`，当 RSpec 发布补丁版本 3.11.1 时，你会通过 `bundle update` 获得该版本，但当他们将次版本更新到 3.12.0 时，你不会获得该版本。`~>` 运算符通常与指定的主版本、次版本和修订版本一起使用，但你不必这样做。你可以指定 `gem "rspec", "~> 3.11"`，在这种情况下，你会获得 3.11.1 和 3.12.0，但不会获得 4.0.0。

这里还有一个转折：有时你想使用一个已发布 beta 版本的 gem。Gem 版本控制假设如果版本号包含字母字符，则该版本是预发布版本。你可以通过在版本说明符中包含字母来获取 gem 的预发布版本：`gem "rspec", ">= 3.11.0.beta.1"`。

如果你指定了预发布版本，Bundler 在解析安装或更新时会查看所有预发布版本，因此 `>= 3.11.0.beta.1` 在 3.11.0.beta.2 发布时仍会收到更新版本，因为运算符是大于且 beta.2 高于 beta.1。

排序对于包含字母的部分是按字母顺序，对于不包含字母的部分是按数字顺序。有时这可能会令人困惑。例如，RubyGems 认为 7.0.0.pre.1 大于 7.0.0.beta.1，但 Ruby on Rails 在 beta 之前发布 pre，所以如果你不小心，可能会得到错误的版本。（务必检查锁文件以查看你实际使用的版本。）

有时你需要使用一个 gem，它处于预发布阶段，尚未作为 gem 正式发布，只存在于 git 仓库中，甚至存在于你计算机上的本地目录中。通常，你需要这样做来测试你当前正在开发的 gem，或在正式发布前帮助测试其他人的工作。

你可以通过 Gemfile 中的不同选项使用 Bundler 访问未发布的 gem。通常，我可以使用 `git:` 选项访问任何远程 git 服务器：

| ​  | `gem "rspec", git: "git@github.com:rspec/rspec-metagem.git"`​ |

任何 Git 访问版本都可以在这里使用，假设你对远程 Git 服务器有适当的访问权限。

如果 gem 托管在 GitHub 上，有一个快捷方式：

| ​  | `gem "rspec", github: "rspec/rspec"`​ |

Bundler 将使用你的 GitHub 访问权限来安装 gem。（BitBucket 也有类似的选项。）在这两种情况下，你可以进一步使用 `branch:`、`tag:` 或 `ref:` 选项指定要使用的仓库部分。

使用 git 源时，你必须运行 `bundle update` 来更改你指向的 git 提交。

如果你在本地开发 gem，你可以指定一个 `path` 选项，指向 gem 的顶级目录（具体来说，是 `.gemspec` 文件的位置），相对于 Gemfile 的位置：

| ​  | `gem "rspec", path: "../development/rspec"`​ |

与 git 源不同，当你使用 `path` 时，Bundler 每次都会直接执行本地源，因此你不需要运行 `bundle update` 来获取你本地正在开发的 gem 的最新版本。

#### Gemfile 分组

指定 gem 更多信息的另一种方式是使用分组功能。分组是 Gemfile 中 gem 的集合，在使用 Bundler 时可以一起包含或不包含。通常，此功能用于根据环境或上下文限制加载哪些 gem。你可能有某些 gem 仅在生产中有用，或仅在运行测试时需要。

你可以通过两种方式将 gem 附加到分组。

你可以通过在 gemfile 中使用 `group:` 选项为 gem 指定一个或多个分组。参数可以是单个符号或符号数组，表示该 gem 所属的分组：

| ​  | `gem "rspec", group: [:development, :test]`​ |

我们将 RSpec 分配给 `:development` 和 `:test` 分组。分组名称是任意的，但尽可能与环境名称匹配是惯例。

另一种将 gem 附加到分组的方法是使用 `group` 的块形式。这在多个 gem 属于同一分组或多个分组的常见情况下更短。

| ​  | `group :development do`​ |
| ​  | `gem "standardrb"`​ |
| ​  | `gem "debug"`​ |
| ​  | `end`​ |
| ​  |  |
| ​  | `group :development, :test do`​ |
| ​  | `gem "rspec"`​ |
| ​  | `end`​ |

如果你有多个具有相同分组名称的分组块，该分组会添加所有块的内容。在此示例中，`:development` 分组包含 Standard、debug 和 RSpec，而 `:test` 分组仅包含 RSpec。

要使用分组，你需要修改 Bundle 设置，而不是使用 `require "bundle/setup"`。你只需使用 `require "bundler"`，然后显式调用 `Bundler.setup` 并传入一个或多个分组名称。

| ​  | `require "bundler"`​ |
| ​  | `Bundler.setup(:development, :test)`​ |

不属于任何分组的 gem 将始终被安装，使用参数调用 `setup` 会额外添加指定分组中的 gem。

如果你使用 `bundle exec` 加载程序，默认行为是安装所有分组中的所有 gem，但你可以通过环境变量 `BUNDLE_WITH` 或 `BUNDLE_WITHOUT` 来修改此行为。`BUNDLE_WITH` 创建要包含的分组列表并忽略其他分组，`BUNDLE_WITHOUT` 创建要排除的分组列表并包含所有其他分组。

| ​  | `$ BUNDLE_WITH=test bundle exec rspec`​ |

如果设置了其中一个环境变量，则只有符合环境变量逻辑的分组才会被加载。

## 编写和打包你自己的代码为 Gems

RubyGems 不仅用于下载 gem；你也可以编写和分发自己的 gem。即使你不打算分发 gem，RubyGems 的默认打包也可以帮助你规划 Ruby 代码的基本结构。过去有多种关于如何构建 Ruby gem 的来源，但 Bundler 也提供了一个已成为基本标准的默认模板。




随着你的程序不断增长（它们似乎都会随时间增长），你会发现需要开始组织代码。将所有内容都放在一个巨大的文件中会变得难以管理，也使得在其他项目中重用代码块变得困难。因此，我们需要找到一种方法将项目拆分成多个文件，然后在程序运行时将它们组合起来。

这种组织有两个主要方面。第一个是代码内部的问题：如何防止同名的不同事物发生冲突？第二个相关领域是：如何方便地组织项目中的源文件？

### 单文件项目

小型、自包含的脚本可以放在单个文件中。但如果你这样做，你将无法轻松地为程序编写自动化测试，因为测试代码将无法在不运行程序本身的情况下加载包含源代码的文件。因此，如果你想编写一个同时具有自动化测试的小型程序，请将该程序拆分为一个提供外部接口（代码的命令行部分）的简单驱动程序，以及一个或多个包含其余部分的文件。然后，你的测试可以单独测试这些文件，而无需实际运行程序的主体部分。

让我们实际尝试一下。这是一个在字典中查找变位词的简单程序。给它输入一个或多个单词，它会给你每个单词的变位词。这是一个例子：

| ​ | ​$ ​​**ruby**​​ ​​**anagram.rb**​​ ​​**teaching**​​ ​​**ruby**​ |
| --- | --- |
| ​ | teaching 的变位词：cheating, teaching |
| ​ | ruby 的变位词：bury, ruby |

如果我们只是为了临时使用而输入这个程序，我们可能会将其输入到单个文件中（可能是 `anagram.rb`）。

[gems/anagram.rb](http://media.pragprog.com/titles/ruby5/code/gems/anagram.rb)

```ruby
#!/usr/bin/env ruby

require 'optparse'

dictionary = "/usr/share/dict/words"

OptionParser.new do |opts|
  opts.banner = "Usage: anagram [ options ] word..."

  opts.on("-d", "--dict path", String, "Path to dictionary") do |dict|
    dictionary = dict
  end

  opts.on("-h", "--help", "Show this message") do
    puts opts
    exit
  end

  begin
    ARGV << "-h" if ARGV.empty?
    opts.parse!(ARGV)
  rescue OptionParser::ParseError => e
    STDERR.puts e.message, "\n", opts
    exit(-1)
  end
end

# convert "wombat" into "abmotw". All anagrams share a signature
def signature_of(word)
  word.unpack("c*").sort.pack("c*")
end

signatures = Hash.new
File.foreach(dictionary) do |line|
  word = line.chomp
  signature = signature_of(word)
  (signatures[signature] ||= []) << word
end

ARGV.each do |word|
  signature = signature_of(word)
  if signatures[signature]
    puts "Anagrams of #{word}: #{signatures[signature].join(', ')}"
  else
    puts "No anagrams of #{word} in #{dictionary}"
  end
end
```

你可能想知道 `word.unpack("c*").sort.pack("c*")` 这一行。它使用 `unpack` 函数将字符串分解为字符数组，然后对这些字符进行排序，再打包回字符串。

无论如何，就目前而言，这已经很好了。这是一小段代码，完成了一小部分功能。我们有些受限，因为在同一文件中测试代码很麻烦（并非不可能，但通常 Ruby 测试库假设它们会在自己的文件中）。我们将一堆变量放在全局命名空间中，这并不理想，而且通常这段代码不适合管理复杂性。

你可能认为因为 `Bundler` 需要一个单独的 `Gemfile`，所以你不能在独立的单文件 Ruby 脚本中使用它。实际上，你可以通过 `bundler/inline` 的魔力来实现。

这是一个有点刻意的例子，我们想打印请求变位词报告的日期，并且我们想使用 `date_by_example` gem 来显示日期。通过引入 `bundler/inline`，我们可以使用一个名为 `gemfile` 的方法，该方法接受一个代码块，如下所示：

[gems/anagram_inline.rb](http://media.pragprog.com/titles/ruby5/code/gems/anagram_inline.rb)

```ruby
#!/usr/bin/env ruby

require "optparse"

require "bundler/inline"

gemfile do
  source "https://rubygems.org"
  gem "date_by_example"
end

dictionary = "/usr/share/dict/words"

OptionParser.new do |opts|
  opts.banner = "Usage: anagram [ options ] word..."

  opts.on("-d", "--dict path", String, "Path to dictionary") do |dict|
    dictionary = dict
  end

  opts.on("-h", "--help", "Show this message") do
    puts opts
    exit
  end

  begin
    ARGV << "-h" if ARGV.empty?
    opts.parse!(ARGV)
  rescue OptionParser::ParseError => e
    warn e.message, "\n", opts
    exit(-1)
  end
end

# convert "wombat" into "abmotw". All anagrams share a signature
def signature_of(word)
  word.unpack("c*").sort.pack("c*")
end

signatures = {}

File.foreach(dictionary) do |line|
  word = line.chomp
  signature = signature_of(word)
  (signatures[signature] ||= []) << word
end

puts "Anagram Report for #{Date.today.by_example("Jan 02, 2006")}"

ARGV.each do |word|
  signature = signature_of(word)
  if signatures[signature]
    puts "Anagrams of #{word}: #{signatures[signature].join(", ")}"
  else
    puts "No anagrams of #{word} in #{dictionary}"
  end
end
```

在 `gemfile` 代码块内部，我们可以做与在 `Gemfile` 中完全相同的事情，这里我们列出了一个源和一个依赖的 gem。当我们正常运行该文件时，`Bundler` 会确保 gem 被下载并自动引入，这样我们就可以在脚本的后面直接使用这些 gem——在这个例子中，后面的 `by_example` 调用就来自该 gem。

使用 `bundle/inline` 的主要限制是，因为它旨在处理单个文件，所以它不会创建锁文件。除此之外，这是一个很好的方法，可以在简单脚本发展成成熟应用程序之前为其增加一些深度。

### 命名空间

我们现有的变位词脚本目前存在的一个问题是，它将变量名放在了全局作用域中。我们没有在脚本中声明一个类（至少目前还没有），但我们确实创建了 `dictionary` 和 `signatures`，如果我们创建了一个类，该类也会在全局命名空间中，这意味着脚本中的任何其他代码都可能轻易地与之冲突并覆盖它。委婉地说，这不是一个有利于长期发展的特性。我们需要能够将代码的不同部分分离到不同的区域，使它们不会相互干扰。



# Ruby 中的命名空间与代码组织

我们已经了解了 Ruby 如何帮助你管理程序中事物的名称。如果你在类中定义方法或常量，Ruby 会确保它们的名称只能在该类（或其对象，对于实例方法而言）的上下文中使用：

```ruby
class Triangle
  SIDES = 3

  def area
    # ..
  end
end

class Square
  SIDES = 4

  def initialize(side_length)
    @side_length = side_length
  end

  def area
    @side_length * @side_length
  end
end

puts "A triangle has #{Triangle::SIDES} sides"

sq = Square.new(3)
puts "Area of square = #{sq.area}"
```

*输出：*

```
A triangle has 3 sides
Area of square = 9
```

两个类都定义了一个名为 `SIDES` 的常量和一个实例方法 `area`，但这些名称不会混淆。你通过从类创建的对象来访问实例方法，通过在常量前加上类名和双冒号来访问常量。双冒号（`::`）是 Ruby 的命名空间解析运算符。左边必须是类或模块，右边是在该类或模块中定义的常量。

因此，将代码放在模块或类中是将其与其他代码分离的好方法。Ruby 的 `Math` 模块就是一个很好的例子——它定义了诸如 `Math::PI` 和 `Math::E` 之类的常量，以及诸如 `Math.sin` 和 `Math.cos` 之类的方法。你可以通过 `Math` 模块对象访问这些常量和方法：

```ruby
Math::E # => 2.718281828459045
Math.sin(Math::PI/6.0) # => 0.49999999999999994
```

（模块还有另一个重要用途——它们实现了 Ruby 的 mixin 功能，我们在 Mixins 中讨论过。）

Ruby 有一个有趣的小秘密。类和模块的名称本身就是常量。记住我们说过 Ruby 中几乎一切都是对象。嗯，类和模块也是。你用于类的名称，例如 `String`，实际上是一个包含代表该类的对象的 Ruby 常量。这意味着，如果你在其他类或模块内部定义类或模块，这些内部类的名称是遵循与其他常量相同命名空间规则的常量：

```ruby
module Formatters
  class Html
    MEDIA_TYPE = "text/html"
    # ...
  end

  class Pdf
    # ...
  end
end

html_writer = Formatters::Html.new
html_media_type = Formatters::Html::MEDIA_TYPE
```

你可以根据需要将类和模块嵌套在其他类或模块中任意深度（尽管很少看到它们嵌套超过三层）。

所以，现在我们知道我们可以使用类和模块来划分程序使用的名称。

## 组织你的源代码

我们有两个相关的问题需要解决：如何将源代码拆分成单独的文件，以及在文件系统的哪个位置放置这些文件？一些语言，如 Java，使这变得容易。它们规定每个顶级类应该在自己的文件中，并且该文件应该根据类的名称来命名。其他语言，如 Ruby，没有将源文件与其内容相关联的规则。在 Ruby 中，你可以自由地按照自己的方式组织代码。

话虽如此，你会发现某种一致性会有所帮助。它将使你更容易导航自己的项目，并且在你阅读（或整合）其他人的代码时也会有所帮助。

Ruby 社区在很大程度上采用了一个事实上的标准。在许多方面，它遵循 Java 模型的精神——每个文件旨在包含一个顶级模块或类，并且该类的名称基于文件的名称。（如果你使用 Rails，Zeitwerk^([[23]](#f_0118.xhtml_FOOTNOTE-23)) 自动加载器会强制执行此模式。你也可以使用 Zeitwerk 为自己的 gem 添加自动加载。）

查看变位词代码，似乎有三个部分。前二十五行左右进行选项解析，接下来的十行左右读取并转换字典，最后几行查找每个命令行参数并报告结果。让我们将文件拆分为四个部分：

*   一个选项解析器
*   一个用于保存变位词查找表的类
*   一个用于查找命令行上给出的单词的类
*   一个小型命令行接口

前三个实际上是库文件，被第四个使用。我们可以将其转换为一个 gem，允许任何程序访问变位词功能，以及命令行接口。标准的 gem 结构由 Bundler 提供，它不与 Bundler 的其他功能一起使用，但它是你极有可能拥有的标准工具。

我们需要做的就是命名 gem。碰巧的是，“anagrams” 和 “anagram” 都已经被占用了。让我们使用 “aaagmnr”，这是根据代码对签名的实现得出的变位词的 “签名”，并且在我撰写本文时，它在 RubyGems 中央列表中尚未被占用（关于更改初始 git 分支的说明我们已从输出中省略）：

```
$ bundle gem aaagmnr
Creating gem 'aaagmnr'...
MIT License enabled in config
Code of conduct enabled in config
Changelog enabled in config
Standard enabled in config
Initializing git repo in /Users/noel/projects/pragmatic/ruby5/Book/code/gems/aaagmnr
create aaagmnr/Gemfile
create aaagmnr/lib/aaagmnr.rb
create aaagmnr/lib/aaagmnr/version.rb
create aaagmnr/sig/aaagmnr.rbs
create aaagmnr/aaagmnr.gemspec
create aaagmnr/Rakefile
create aaagmnr/README.md
create aaagmnr/bin/console
create aaagmnr/bin/setup
create aaagmnr/.gitignore
create aaagmnr/.rspec
create aaagmnr/spec/spec_helper.rb
create aaagmnr/spec/aaagmnr_spec.rb
create aaagmnr/.github/workflows/main.yml
create aaagmnr/LICENSE.txt
create aaagmnr/CODE_OF_CONDUCT.md
create aaagmnr/CHANGELOG.md
create aaagmnr/.standard.yml
Gem 'aaagmnr' was successfully created.
For more information on making a RubyGem visit
https://bundler.io/guides/creating_gem.html
```

这里提到的 “config” 是指 bundle config，它包含一些 bundler 的全局选项，你可以使用 `bundle config set ci github` 或任何你想要的配置变量和设置来更新它。配置中的任何内容也可以使用 `bundle gem` 命令本身的命令行选项来设置。

Bundler 为我们创建了什么？

*   一个 `aaagmnr.gemspec` 文件。`.gemspec` 文件包含 RubyGems 用于管理此 gem 的所有元数据。我们将在 分发和安装你的代码 中稍后讨论这一点。我们还有一个常规的 `Gemfile`。
*   一系列后勤文件。这些包括一个开源许可证、一个基本的变更日志、一个行为准则文件、一个自述文件和一个 `Rakefile`。其中一些由配置管理（例如许可证类型以及是否包含行为准则）。
*   `lib` 目录。这是我们的代码将放置的地方。
*   `sig` 目录。如果我们使用 Ruby 类型，Ruby 类型信息将放在这里。参见第 7 章 基本类型：数字、字符串和范围。
*   `bin` 目录。这里有一些有用的预创建设置脚本。
*   我们已被设置为一个 Git 仓库。你可以在配置中选择其他源代码控制仓库。




## 项目结构与配置

我们已经配置好了`spec`目录和`RSpec`。你可以在配置中选择不同的测试工具。

还有一个用于强制执行编码风格的`linter`文件；我们使用`Standard` gem。[[24]](#f_0118.xhtml_FOOTNOTE-24) 这个选择是可配置的。

这已经为我们完成了大量工作。现在我们可以将代码放入这个结构中。

## 源代码目录

让我们看看`lib`目录。这是我们放置源代码的地方。目前里面有两个文件：`aaagmnr.rb`，它将是我们访问代码的顶层入口；以及`aaagmnr/version.rb`，它包含一个`VERSION`常量。我们稍后会看到更多相关内容。

我们的实际逻辑将放在`lib/aaagnmr`目录中与`version.rb`并列的位置。为什么是这样？

我们知道将要定义（至少）三个类。目前，这些类仅由我们的命令行程序使用，但其他人可能希望在自己的代码中包含一个或多个我们的库。这意味着我们应该礼貌行事，不要用所有类的名称等污染顶层 Ruby 命名空间。我们将创建一个顶层模块`Aaagnmr`，然后将所有类放在这个模块内。这意味着我们的选项解析类的完整名称将是`Aaagnmr::Options`。

这个选择决定了我们将相应的源文件放在哪里。因为`class Options`在`module Aaagnmr`内部，所以将相应的文件`options.rb`放在`lib/aaagnmr/`目录中是合理的。这有助于将来阅读你代码的人；当他们看到像`A::B::C`这样的名称时，他们知道要在库的`a/`目录下的`b/`目录中寻找`c.rb`。它也有助于自动加载器找到文件。当自动加载器看到对`Aaagnmr::Options`的引用时，它知道对应的文件是`lib/aaagnmr/options.rb`。

## 添加选项解析器

让我们添加选项解析器。它的任务是接收一个命令行选项数组，并返回给我们字典文件的路径和要查找变位词的单词列表。源代码在`lib/aaagnmr/options.rb`中，如下所示：

```ruby
module Aaagmnr
  class Options
    DEFAULT_DICTIONARY = "/usr/share/dict/words"
    attr_reader :dictionary, :words_to_find

    def initialize(argv)
      @dictionary = DEFAULT_DICTIONARY
      parse(argv)
      @words_to_find = argv
    end

    private def parse(argv)
      OptionParser.new do |opts|
        opts.banner = "Usage: anagram [ options ] word..."

        opts.on("-d", "--dict path", String, "Path to dictionary") do |dict|
          @dictionary = dict
        end

        opts.on("-h", "--help", "Show this message") do
          puts opts
          exit
        end

        begin
          argv = ["-h"] if argv.empty?
          opts.parse!(argv)
        rescue OptionParser::ParseError => e
          warn e.message, "\n", opts
          exit(-1)
        end
      end
    end
  end
end
```

注意我们如何在顶层`Aaagnmr`模块内定义`Options`类。

## 编写单元测试

让我们编写一些单元测试。这应该相当容易，因为`options.rb`是自包含的——唯一的依赖是标准的 Ruby `OptionParser`。（注意它没有在这个文件中显式要求，因为我们已经将`require`移到了顶层的`aaagnmr.rb`中，我们稍后会展示。）

我们将在这里使用`RSpec`，因为 gem 库已经加载了它。

```ruby
module Aaagmnr
  RSpec.describe Options do
    describe "without specifiying a dictionary" do
      it "returns the default dictionary" do
        opts = Options.new(["someword"])
        expect(opts.dictionary).to eq(Options::DEFAULT_DICTIONARY)
      end

      it "should retain specified words" do
        opts = Options.new(["word1", "word2"])
        expect(opts.words_to_find).to eq(["word1", "word2"])
      end
    end

    describe "when specifying a dictionary" do
      it "should be able to reference the specified dictionary" do
        opts = Options.new(["-d", "mydict", "someword"])
        expect(opts.dictionary).to eq("mydict")
      end

      it "should retain specified words" do
        opts = Options.new(["-d", "mydict", "word1", "word2"])
        expect(opts.words_to_find).to eq(["word1", "word2"])
      end
    end
  end
end
```

你应该注意这个文件中的几点：

*   如果不同时更新`.gemspec`文件（如后面的分发和安装你的代码所示），你将无法运行此测试。gem 系统会阻止你运行不完整的`.gemspec`。

*   我们不需要在这个文件中使用`require`来加载任何东西——既不需要我们的代码，也不需要选项解析器 gem。这是因为`RSpec`的`spec_helper.rb`要求了我们的主文件`lib/aaagmnr.rb`（我们稍后会看到这段代码），它完成了所有这些事情。

*   我们将`RSpec`文件放在我们的模块`Aaagmnr`内，这意味着我们可以直接引用我们的`Options`类，而不是用`Aaagmnr::Options`来限定它。或者，我们也可以在文件开头写`RSpec.describe Aaagmnr::Options`，但这可能不可靠，因为它依赖于`Aaagmnr`模块已经存在。

这些测试通过后（在你更新了`.gemspec`文件之后），你可以从 gem 的根目录运行它们：

```
$ rspec spec/aaagmnr/options_spec.rb
Aaagmnr::Options
  without specifiying a dictionary
    returns the default dictionary
    should retain specified words
  when specifying a dictionary
    should be able to reference the specified dictionary
    should retain specified words

Finished in 0.00104 seconds (files took 0.0532 seconds to load)
4 examples, 0 failures
```

## 查找器代码

查找器代码（在`lib/aaagmnr/finder.rb`中）与原始版本相比有轻微修改。为了更容易测试，我们将默认构造函数改为接受一个单词列表，而不是文件名。然后我们将提供一个额外的工厂方法`from_file`，它接受一个文件名并从该文件的内容构造一个新的`Finder`：

```ruby
module Aaagmnr
  class Finder
    def self.from_file(file_name)
      new(File.readlines(file_name))
    end

    def initialize(dictionary_words)
      @signatures = {}
      dictionary_words.each do |line|
        word = line.chomp
        signature = signature_of(word)
        (@signatures[signature] ||= []) << word
      end
    end

    def lookup(word)
      signature = signature_of(word)
      @signatures[signature]
    end

    def signature_of(word)
      word.unpack("c*").sort.pack("c*")
    end
  end
end
```




同样，我们将 `Finder` 类嵌入到顶层 `Aaagmnr` 模块中。而且，这段代码是自包含的，允许我们编写一些简单的单元测试：

[gems/aaagmnr/spec/aaagmnr/finder_spec.rb](http://media.pragprog.com/titles/ruby5/code/gems/aaagmnr/spec/aaagmnr/finder_spec.rb)

```ruby
module Aaagmnr
  RSpec.describe Finder do
    describe "signature" do
      subject(:finder) { Finder.new([]) }

      specify { expect(finder.signature_of("cat")).to eq("act") }
      specify { expect(finder.signature_of("act")).to eq("act") }
      specify { expect(finder.signature_of("wombat")).to eq("abmotw") }
    end

    describe "lookup" do
      subject(:finder) { Finder.new(["cat", "wombat"]) }

      it "returns the word if the word is given" do
        expect(finder.lookup("cat")).to eq(["cat"])
      end

      it "returns the word if an anagram is given" do
        expect(finder.lookup("act")).to eq(["cat"])
        expect(finder.lookup("tca")).to eq(["cat"])
      end

      it "returns nil if no word matches the anagram" do
        expect(finder.lookup("wibble")).to be_nil
      end
    end
  end
end
```

```
$ rspec spec/aaagmnr/finder_spec.rb
Aaagmnr::Finder
  signature
    is expected to eq "act"
    is expected to eq "act"
    is expected to eq "abmotw"
  lookup
    returns the word if the word is given
    returns the word if an anagram is given
    returns nil if no word matches the anagram

Finished in 0.00176 seconds (files took 0.04836 seconds to load)
6 examples, 0 failures
```

现在我们已经准备好了所有的支持代码。我们只需要运行它。我们将使命令行界面（最终用户实际执行的部分）非常精简。它位于 `exe/` 目录中，文件名为 `aaagmnr`，没有 `.rb` 扩展名，因为在命令中这样做是不寻常的。（如果你使用的是 Windows，你可能需要将此调用包装在一个 `cmd` 文件中。）

[gems/aaagmnr/exe/aaagmnr](http://media.pragprog.com/titles/ruby5/code/gems/aaagmnr/exe/aaagmnr)

```ruby
#!/usr/bin/env ruby
require_relative "../lib/aaagmnr"

runner = Aaagmnr::Runner.new(ARGV)
runner.run
```

此脚本调用的代码（`lib/anagram/runner.rb`）将我们的其他库整合在一起：

[gems/aaagmnr/lib/aaagmnr/runner.rb](http://media.pragprog.com/titles/ruby5/code/gems/aaagmnr/lib/aaagmnr/runner.rb)

```ruby
module Aaagmnr
  class Runner
    def initialize(argv)
      @options = Options.new(argv)
    end

    def run
      finder = Finder.from_file(@options.dictionary)
      @options.words_to_find.each do |word|
        anagrams = finder.lookup(word)
        if anagrams
          puts "Anagrams of #{word}: #{anagrams.join(", ")}"
        else
          puts "No anagrams of #{word} in #{@options.dictionary}"
        end
      end
    end
  end
end
```

随着我们所有类的创建完成，我们终于可以看到这个 gem 用户所需的整个顶层文件：

[gems/aaagmnr/lib/aaagmnr.rb](http://media.pragprog.com/titles/ruby5/code/gems/aaagmnr/lib/aaagmnr.rb)

```ruby
# frozen_string_literal: true

require_relative "aaagmnr/finder"
require_relative "aaagmnr/options"
require_relative "aaagmnr/runner"
require_relative "aaagmnr/version"
require "optparse"

module Aaagmnr
  class Error < StandardError; end
  # Your code goes here...
end
```

它引入了我们所有的文件、版本信息和 `optparse`。自定义错误是由 gem 样板代码创建的；我们目前还没有真正使用它的理由。

现在我们所有的文件都已就位，我们可以从命令行运行我们的程序（使用 `chmod` 使程序可执行）。

```
$ exe/aaagmnr teaching ruby
Anagrams of teaching: cheating, teaching
Anagrams of ruby: bury, ruby
```

## 分发和安装你的代码

关于使用 RubyGems，我们还有几个部分没有讨论。我们需要考虑允许 RubyGems 生态系统了解我们 gem 信息的元数据。特别是，我们想看看如何将可执行文件注入到使用我们 gem 的代码中，以及我们的 gem 如何声明其依赖项。

RubyGems 需要了解你的项目中不包含在目录结构中的信息。相反，你必须编写一个简短的 RubyGems 规范。我们的 gem 创建工具已经在 `aaagmnr.gemspec` 中创建了一个包含大部分样板代码的规范。其中包含一些标记为 `TODO` 的行，在 gem 可用之前必须更改。这是更改 `TODO` 行之后的完整文件：

[gems/aaagmnr/aaagmnr.gemspec](http://media.pragprog.com/titles/ruby5/code/gems/aaagmnr/aaagmnr.gemspec)

```ruby
# frozen_string_literal: true

require_relative "lib/aaagmnr/version"

Gem::Specification.new do |spec|
  spec.name = "aaagmnr"
  spec.version = Aaagmnr::VERSION
  spec.authors = ["Noel Rappin"]
  spec.email = ["noel.rappin@pragprog.com"]

  spec.summary = "A simple anagrams tool"
  spec.homepage = "http://pragprog.com"
  spec.license = "MIT"
  spec.required_ruby_version = ">= 2.6.0"

  spec.metadata["homepage_uri"] = spec.homepage
  spec.metadata["source_code_uri"] = "http://pragprog.com"
  spec.metadata["changelog_uri"] = "http://pragprog.com"

  # Specify which files should be added to the gem when it is released.
  # The `git ls-files -z` loads the files in the RubyGem that have been added
  # into git.
  spec.files = Dir.chdir(File.expand_path(__dir__)) do
    `git ls-files -z`.split("\x0").reject do |f|
      (f == __FILE__) ||
        f.match(%r{\A(?:(?:test|spec|features)/|\.(?:git|travis|circleci)|appveyor)})
    end
  end
  spec.bindir = "exe"
  spec.executables = spec.files.grep(%r{\Aexe/}) { |f| File.basename(f) }
  spec.require_paths = ["lib"]

  spec.add_dependency "date_by_example", '~> 0.1'
end
```

规范本身发生在 `Gem::Specification.new` 块内，其中 `spec` 参数是规范对象，我们正在其上设置各种属性。这些属性中的大多数基本上就是它们声称的那样，并且用于（除其他外）填充我们提交到 `rubygems.org` 时 gem 的页面。



规范的第一行定义了我们的 gem 名称。这很重要，因为它将作为包名的一部分，并在安装时显示为 gem 的名称。惯例是 gem 名称全部使用小写字母，并用下划线分隔单词，例如 `date_by_example`，但使用连字符来表示对另一个 gem 的扩展，例如 `rspec-mocks`。连字符表示代码结构中的子模块，`rspec-mocks` 的主文件将是 `rspec/mocks`。

我们从 gem 内部的文件中提取版本字符串。版本字符串很重要，因为 RubyGems 将同时使用它进行包命名和依赖管理。`required_ruby_version` 告诉 RubyGems 该 gem 预期运行的 Ruby 版本。

最终，我们得到 `spec.files`，它列出了我们希望在下载 gem 时分发的所有文件。那段样板代码基本上表示“git 仓库中除测试、源代码控制或 CI 之外的所有内容”。你可以根据需要更改它；你只需要一个文件列表。

`spec.executables` 行告诉 RubyGems 在哪里查找暴露给任何使用此 gem 的其他代码的命令行脚本。默认是包含 `exe` 目录中的所有文件（因为 `bin` 用于开发者脚本）。

最后，我们使用了 `add_dependency` 来包含 `date_by_example` gem。这告诉 RubyGems，任何使用此 gem 的用户也必须安装 `date_by_example`。第二个参数是版本说明符，使用与我们在 `Gemfile` 中相同的语法。如果我们想要一个仅用于开发的依赖项，我们会使用 `add_dev_dependency`，但实际上，开发依赖项也经常被添加到 `Gemfile` 中。

说到 `Gemfile`，它在这里：

[gems/aaagmnr/Gemfile](http://media.pragprog.com/titles/ruby5/code/gems/aaagmnr/Gemfile)

```ruby
# frozen_string_literal: true

source "https://rubygems.org"

# Specify your gem's dependencies in aaagmnr.gemspec
gemspec
gem "rake", "~> 13.0"
gem "rspec", "~> 3.0"
gem "standard", "~> 1.3"
```

这里重要的部分是 `gemspec` 方法，它引入了在 `.gemspec` 中指定的所有依赖项和开发依赖项，并将它们添加到 `Gemfile` 中，就像它们是 `Gemfile` 的一部分一样。

### 打包你的 RubyGem

一旦 gem 规范完成，你就可以创建一个打包的 gem 文件用于分发。这很简单，只需导航到项目的顶层并输入以下内容：

```
$ gem build aaagmnr.gemspec
Successfully built RubyGem
Name: aaagmnr
Version: 0.1.0
File: aaagmnr-0.1.0.gem
```

你会发现现在有一个名为 `anagram-0.0.1.gem` 的文件。

你可以安装它：

```
$ gem install aaagmnr-0.1.0.gem
Successfully installed aaagmnr-0.1.0
Parsing documentation for aaagmnr-0.1.0
Installing ri documentation for aaagmnr-0.1.0
Done installing documentation for aaagmnr after 0 seconds
1 gem installed
```

你可以检查它是否存在：

```
$ gem list aaagmnr -d

*** LOCAL GEMS ***

aaagmnr (0.1.0)
Author: Noel Rappin
Homepage: http://pragprog.com
License: MIT
Installed at: /Users/noel/.rbenv/versions/3.1.2/lib/ruby/gems/3.1.0

A simple anagrams tool
```

现在你可以将你的 gem 文件发送给朋友和同事，或者从服务器共享——许多公司环境使用 gem 服务器来共享代码。或者，你可以更进一步，将其发布到中央 RubyGems 服务器。

### 提供公共 RubyGems 服务

RubyGems.org^([[25]](#f_0118.xhtml_FOOTNOTE-25)) 是公共 Ruby 库和项目的主要仓库。如果你创建一个 RubyGems.org 账户，你可以将你的 gem 文件推送到他们的公共服务器。我们实际上不会在这里这样做，但命令是 `gem push`。

然后，世界上任何 Ruby 用户都可以使用 `gem install aaagmnr` 来使用它。

## 下一步

在本章中，我们了解了如何构建 Ruby 程序并将其打包为 gem。现在是时候更深入地了解如何使用 Ruby 本身了。在下一章中，我们将讨论使用 `irb`（交互式 Ruby shell）与 Ruby 进行交互。

#### 脚注

[[22]](#f_0114.xhtml_FNPTR-22)

[`bundler.io`](http://bundler.io)

[[23]](#f_0116.xhtml_FNPTR-23)

[`github.com/fxn/zeitwerk`](https://github.com/fxn/zeitwerk)

[[24]](#f_0116.xhtml_FNPTR-24)

[`github.com/testdouble/standard`](https://github.com/testdouble/standard)

[[25]](#f_0117.xhtml_FNPTR-25)

[`rubygems.org`](http://rubygems.org)

版权所有 © 2024, The Pragmatic Bookshelf.

# 第 16 章

交互式 Ruby

如果你想玩转 Ruby，我们推荐交互式 Ruby——简称 `irb`。`irb` 是一个 Ruby 命令行“shell”，在概念上类似于操作系统 shell（包含作业控制）。它有时被称为 REPL（是“读取、求值、打印循环”的缩写），提供了一个你可以实时尝试该语言的环境。

你在命令提示符下启动 `irb`：

```
$ irb
```

`irb` 会在你完成每个表达式时显示其值。

```
$ irb
irb(main):001:0* a = 1 +
irb(main):002:0* 2 * 3 /
irb(main):003:0> 4 % 5
=> 2
irb(main):004:0> 2 + 2
=> 4
irb(main):005:0> x = _
=> 4
irb(main):006:0> x
=> 4
irb(main):007:1* def test
irb(main):008:1* puts "Hello, world!"
irb(main):009:0> end
=> :test
irb(main):010:0> test
Hello, world!
=> nil
irb(main):011:0>
```

你应该注意关于此会话的几点。如果你在 Ruby 3.1 或更高版本中跟着输入，你可能已经注意到 `irb` 在你输入时尝试自动补全文本。你可能还注意到它在你输入时对文本进行了颜色编码，甚至将 `end` 行反向缩进以对齐。此外，`irb` 总是将最后一个表达式的结果存储在一个特殊变量（`_`）中，正如你在第 5 行看到的，我们在赋值语句 `x = _` 中使用了它，这可以是捕获数据并在将来使用的有用方式。

`irb` 是一个很棒的学习工具。如果你想快速尝试一个想法并看看它是否有效，它非常方便。

## 使用 irb

`irb` 使用以下命令运行：

```
irb <irb-options> <ruby_script> <program arguments>
```

`irb` 的命令行选项列在下表中。通常，你会在没有选项的情况下运行 `irb`，但如果你想运行一个脚本并观察其运行时的逐步描述，你可以提供 Ruby 脚本的名称以及该脚本的任何选项。

* * *

表 6. `irb` 命令行选项

| 选项 | 描述 |
| --- | --- |
| `--autocomplete`, `--noautocomplete` | 使用或不使用自动补全功能。默认是 `--autocomplete`。 |
| `--back-trace-limit` *n* | 使用前 *n* 条和最后 *n* 条条目显示回溯信息。默认值是 16。 |
| `--colorize`, `--nocolorize` | 使用或不使用颜色语法高亮。默认是 `--colorize`。 |
| `--context-mode` n | 指定新工作区使用的绑定。0 是顶层的 proc，1 是加载的文件，2 是加载文件中的每线程绑定，3 是顶层函数中的绑定。4（默认）是顶层绑定。 |
| `-d` | 将 `$DEBUG` 和 `$VERBOSE` 设置为 true（与 `ruby -d` 相同）。 |
| `-E enc` | 与 Ruby 的 `-E` 选项相同；使用 `in` 或 `ex` 设置内部或外部编码。 |
| `--echo`, `--noecho` | 回显或不回显每一行的结果。默认是 `--echo`。 |
| `--echo-on-assignment`, `--noecho-on-assignment`, `truncate-echo-on-assignment` | 回显、不回显或部分回显赋值语句的结果。默认是截断。 |




# IRB 命令行选项

| `--extra-doc-dir` | 指定文档的额外目录。 |
| `-f` | 禁止读取 `~/.irbrc`。 |
| `-h`, `--help` | 显示用法信息。 |
| `-I directories` | 与 Ruby 的 `-I` 选项相同。设置加载路径上的目录。 |
| `--inf-ruby-mode` | 设置 irb 在 Emacs 下以 `inf-ruby-mode` 运行。等同于 `--prompt inf-ruby --nomultiline`。 |
| `--inspect`, `--noinspect` | 使用或不使用 `Kernel#inspect` 来格式化输出（默认为 `--inspect`）。 |
| `--multiline`, `--nomultiline` | 使用或不使用多行编辑器模式。默认为多行。你也可以使用 `--singleline` 或 `--nosingleline` 来指定模式。 |
| `--noprompt` | 不显示提示符。等同于 `--prompt null`。 |
| `--prompt prompt-mode` | 切换提示符。预定义的提示符模式有 `null`、`default`、`classic`、`simple`、`xmp` 和 `inf-ruby`。 |
| `--prompt-mode prompt-mode` | 与 `--prompt` 相同。 |
| `-r module` | 加载模块。等同于 `ruby -r`。 |
| `--sample-book-mode` | 等同于 `--prompt simple`。 |
| `--single-irb` | 嵌套的 irb 会话将共享同一个上下文。 |
| `--tracer` | 显示命令执行的跟踪信息。 |
| `-U` | 与 Ruby 的 `-U` 选项相同。将编码设置为 UTF-8。 |
| `-v`, `--version` | 打印 irb 的版本。 |
| `--verbose`, `--noverbose` | 显示或不显示详细信息。默认为 `--noverbose`。 |
| `-W[level]` | 设置警告级别：0 表示无警告，2 表示详细，1 介于两者之间。 |
| `-w` | 禁止警告模式，类似于 Ruby 的 `-w`。 |

---

启动后，irb 会显示一个提示符并等待你输入 Ruby 代码。irb 理解 Ruby，因此它知道语句何时不完整。当这种情况发生时，irb 会在提示符中指示该状态。

```
irb(main):001:0> 1 + 2
=> 3
irb(main):002:0* 3 +
irb(main):003:0> 4
=> 7
```

第二行的 `*` 号是在输入 `+` 号后出现的，表示语句不完整。如果你输入一个左括号，也会得到相同的 `*`。冒号之间的第一个数字是行号，冒号和最终提示符之间的第二个数字是缩进级别——你会看到，如果你添加一个左括号，这个数字会增加。

你可以通过输入 `exit` 或 `quit`，或者输入一个文件结束符（通常是 `command-d`）来离开 irb。后一种行为可以通过设置 `IGNORE_EOF` 模式来阻止。我们将在下一节讨论配置选项。

在 irb 会话期间，你所做的工作会累积在 irb 的工作区中。你设置的变量、定义的方法和创建的类都会被记住，并可以在该会话中后续使用。

```
irb(main):001:1* def fib_up_to(n)
irb(main):002:1*   f1, f2 = 1, 1
irb(main):003:2*   while f1 <= n
irb(main):004:2*     puts f1
irb(main):005:2*     f1, f2 = f2, f1 + f2
irb(main):006:1*   end
irb(main):007:0> end
=> :fib_up_to
irb(main):008:0> fib_up_to(4)
1
1
2
3
=> nil
irb(main):009:0>
```

在这个会话中，我们在 irb 会话中定义了一个方法，然后使用了它。请注意，irb 会话会自动处理缩进和反缩进。此外，方法定义返回方法的符号名称，但方法调用会打印项目并返回 `nil`。

这个方法定义和算术表达式的内部结构都跨越了多行。当在编辑多行内容时，按上箭头和下箭头会移动你通过该表达式，允许你跨行编辑，直到表达式完成。如果你不在多行表达式的中间，按上箭头或下箭头会移动你通过命令历史记录。

irb 的一个很棒的用途是实验你已经编写的代码。也许你想追踪一个错误，或者只是想玩玩。如果你将你的程序加载到 irb 中，你就可以创建它定义的类的实例并调用它的方法。例如，文件 `code/irb/fibbonacci_sequence.rb` 包含以下方法定义：

[irb/fibonacci_sequence.rb](http://media.pragprog.com/titles/ruby5/code/irb/fibonacci_sequence.rb)

```ruby
def fibonacci_sequence
  Enumerator.new do |generator|
    i1, i2 = 1, 1
    loop do
      generator.yield i1
      i1, i2 = i2, i1 + i2
    end
  end
end
```

我们可以将其加载到 irb 中并使用该方法：

```
irb(main):001:0> load("code/irb/fibonacci_sequence.rb")
=> true
irb(main):002:0> fibonacci_sequence.first(10)
=> [1, 1, 2, 3, 5, 8, 13, 21, 34, 55]
```

在这个例子中，我们使用 `load` 而不是 `require` 来将文件包含在我们的会话中。我们这样做是出于实践考虑。使用 `load` 允许我们多次加载同一个文件，因此如果我们发现错误并编辑了文件，我们可以将其重新加载到我们的 irb 会话中。

## 导航 irb

从 irb 提示符开始，如果你不在输入多行表达式的中间，按上箭头会移动你通过命令历史记录，显示上一个命令，然后是再上一个，依此类推。一旦你开始向后移动，下箭头会将你向前移动到历史记录中。命令历史记录在会话之间是持久化的。

与你的 shell 可能的设置方式不同，上箭头不会充当部分搜索。如果你输入一个字符然后按上箭头，无论你输入的字符是否是上一个命令的开头，你的输入都会被整个上一个命令替换。默认情况下，irb 在其历史记录中存储 1000 个命令，但这个数量可以配置。

如果你在表达式的中间，按箭头键会移动你通过该表达式，允许你在表达式被求值之前编辑它。这在静态书籍中相对难以演示，但让我们试一试。例如，你可以打开 irb，输入 `def foo`，按回车，输入 `1 + 1`，然后按回车。然后按上箭头将允许你导航到更改 `1 + 1` 表达式，直到你最终回到开始的地方并输入 `end` 来完成方法表达式。

irb 有其自己的原生自动补全功能。当你在一个单词的中间按 `Tab` 键时，irb 会查找在该点有意义的可能补全。如果只有一个补全存在，irb 会自动填充它并显示该补全的文档开头（如果存在任何文档）。

如果存在多个补全，irb 会将它们显示在列表中。再次按 `Tab` 键会移动你通过补全列表，每个补全被选中时都会显示其文档，然后按 `Return` 键将完成所选条目。

例如，以下图片显示了 irb 会话的中间部分：

![images/irb/autocomplete.png](img/autocomplete.png)

在这个会话中，我们将一个字符串对象赋值给变量 `a`。现在我们想在这个对象上尝试 `String#reverse` 方法。这里的截图来自输入 `a.re` 并按两次 `Tab` 键。

你可以看到 irb 列出了对象 `a` 支持的所有以 `re` 开头的方法，并且 `reverse` 现在被选中，irb 已经用 `reverse` 填充了我们的输入行——我们只输入了 `a.re<tab><tab>`。该方法的文档现在也显示出来了。

irb 通过尽可能扩展名称来响应 `Return` 键，在本例中是完成单词 `reverse`。如果我们此时按两次 `Tab` 键，它会显示当前选项 `reverse` 和 `reverse!`。因为 `reverse` 是我们想要的，所以我们再次按 `Return` 键，代码行被执行。

`Tab` 补全不限于内置名称。如果我们在 irb 中定义一个类，那么当我们尝试调用其方法时，`Tab` 补全也有效：

![images/irb/autocomplete2.png](img/autocomplete2.png)




在此示例中，`my_method` 被包含在已定义类中新对象的自动补全列表中。

### 子会话

`irb` 支持多个并发会话。其中一个始终是当前会话，其他会话则处于休眠状态，直到被激活。在 `irb` 中输入 `irb` 命令会创建一个子会话，输入 `jobs` 命令会列出所有会话，输入 `fg` 命令则会激活特定的休眠会话。此示例还说明了 `-r` 命令行选项，该选项会在 `irb` 启动前加载指定的文件：

```
$ irb -r ./code/irb/fibonacci_sequence.rb
irb(main):001:0> result = fibonacci_sequence.first(5)
=> [1, 1, 2, 3, 5]
irb(main):002:0> # Creating nested irb session
=> nil
irb(main):003:0> irb
irb#1(main):001:0> result = %w[cat dog elk]
=> ["cat", "dog", "elk"]
irb#1(main):002:0> result.map(&:upcase)
=> ["CAT", "DOG", "ELK"]
irb#1(main):003:0> jobs
=> 
#0->irb on main (#<Thread:0x00000001025e4d60 sleep_forever>: stop)
#1->irb#1 on main (#<Thread:0x000000010656caf0
/Users/noel/.rbenv/versions/3.1.2/lib/ruby/3.1.0/irb/ext/multi-irb.rb:192
run>: running)
irb#1(main):004:0> fg 0
=> #<IRB::Irb: @context=#<IRB::Context:0x00000001064ed9d0>,
@signal_status=:IN_EVAL, @scanner=#<RubyLex:0x000000010659e370>>
irb(main):004:0> result
=> [1, 1, 2, 3, 5]
irb(main):005:0> fg 1
=> #<IRB::Irb: @context=#<IRB::Context:0x000000010656c960>,
@signal_status=:IN_EVAL, @scanner=#<RubyLex:0x0000000106567258>>
irb#1(main):005:0> result
=> ["cat", "dog", "elk"]
irb#1(main):006:0> 
```

在此示例中，我们启动了一个作业，并将 `result` 设置为前五个斐波那契数的列表，然后我们使用内部的 `irb` 命令启动第二个作业，将 `result` 设置为其他内容。接着我们来回切换，以展示命名空间是相互独立的。

### 绑定

如果你在创建子会话时指定了一个对象，那么该对象将成为该绑定中 `self` 的值。这是实验对象的一种便捷方式。在下面的示例中，我们创建了一个子会话，并将字符串 "wombat" 作为默认对象。没有接收者的方法将由该对象执行。

```
irb
irb(main):001:0> self
=> main
irb(main):002:0> irb "wombat"
irb#1(wombat):001:0> self
=> "wombat"
irb#1(wombat):002:0> upcase
=> "WOMBAT"
irb#1(wombat):003:0> size
=> 6
irb#1(wombat):004:0> gsub(/[aeiou]/, '*')
=> "w*mb*t"
irb#1(wombat):005:0> irb_exit
=> #<IRB::Irb: @context=#<IRB::Context:0x0000000108fa9e80>,
@signal_status=:IN_EVAL, @scanner=#<RubyLex:0x00000001090be8e8>>
irb(main):003:0> self
=> main
irb(main):004:0> upcase
(irb):4:in `<main>': undefined local variable
or method `upcase' for main:Object (NameError)
Did you mean? case
from /[elided]/gems/irb-1.4.1/exe/irb:11:in `<top (required)>'
```

## 配置 irb

`irb` 具有极强的可配置性。你可以通过命令行选项、初始化文件以及在 `irb` 内部来设置配置选项。

`irb` 使用一个初始化文件，你可以在其中设置常用选项或执行任何所需的 Ruby 语句。当 `irb` 运行时，它会尝试按以下顺序从其中一个来源加载初始化文件：`~/.irbrc`、`.irbrc`、`irb.rc`、`_irbrc` 和 `$irbrc`。

在初始化文件中，你可以运行任何任意的 Ruby 代码。例如，你可以使用 `require` 来引入任何你希望在 `irb` 会话中包含的 gem（例如 `irbtools`^([[26]](#f_0123.xhtml_FOOTNOTE-26)) 或 `awesome-print`^([[27]](#f_0123.xhtml_FOOTNOTE-27))）。

你也可以设置配置值。配置变量列表在 *irb 配置选项* 中给出。可在初始化文件中使用的值是符号（以冒号开头）。你使用这些符号将值设置到 `IRB.conf` 哈希中。例如，要使 `SIMPLE` 成为所有 `irb` 会话的默认提示模式，你可以在初始化文件中包含以下内容：

```
IRB.conf[:PROMPT_MODE] = :SIMPLE
```

为了动态配置 `irb`，你可以将 `IRB.conf[:IRB_RC]` 设置为一个 `Proc` 对象。每当 `irb` 上下文更改时，此 proc 将被调用，并接收该上下文的配置作为参数。你可以使用此功能根据上下文动态更改配置。例如，以下 `.irbrc` 文件设置提示，使得只有主提示显示 `irb` 级别，但续行提示和结果仍然对齐：

```
IRB.conf[:IRB_RC] = lambda do |conf|
  leader = " " * conf.irb_name.length
  conf.prompt_i = "#{conf.irb_name} --> "
  conf.prompt_s = leader + ' \-" '
  conf.prompt_c = leader + ' \-+ '
  conf.return_format = leader + " ==> %s\n\n"
  puts "Welcome!"
end
```

使用此 `.irbrc` 文件的 `irb` 会话如下所示：

```
irb
Welcome!
irb --> 1 + 2
==> 3

\-+ 2 + 
irb --> 6
==> 8
```

此代码清单的静态性质无法完全捕捉到输入时提示发生变化的一些动态行为。

### 扩展 irb

因为你输入到 `irb` 中的内容被解释为 Ruby 代码，所以你可以通过定义新的顶层方法来有效地扩展 `irb`。例如，你可能想要计时某些操作需要多长时间。你可以使用 `Benchmark` 库中的 `measure` 方法来完成此操作，但如果将其包装在一个辅助方法中使用会更方便。

将以下内容添加到你的 `.irbrc` 文件中：

```
def time(&block)
  require 'benchmark'
  result = nil
  timing = Benchmark.measure do
    result = block.()
  end
  puts "It took: #{timing}"
  result
end
```

下次启动 `irb` 时，你将能够使用此方法来获取计时：

```
irb(main):001:0> time { 1_000_000.times { "cat".upcase } }
It took: 0.106198 0.000795 0.106993 ( 0.106986)
=> 1000000
```

另一个常见的做法是重新打开 `Object` 类并添加一些诊断方法。这是一个查找方法源位置的方法（通过 [`medium.com/simply-dev/do-more-with-rails-console-by-configuring-irbrc-e5c25284305d`](https://medium.com/simply-dev/do-more-with-rails-console-by-configuring-irbrc-e5c25284305d)）。

```
class Object
  def sl(method_name)
    self.method(method_name).source_location rescue "#{method_name} not found"
  end
end
```

我们将在第 17 章 *调试 Ruby* 中看到，内置调试器和 Pry 工具也提供了强大的源位置查找支持。

你可以配置 `irb` 以在会话之间记住你输入的命令。只需将以下内容添加到你的 `.irbrc` 文件中，其中的数字表示你想要保存的命令数量：

```
IRB.conf[:SAVE_HISTORY] = 50
```

### 交互式配置




大多数配置值在运行 `irb` 时也可用。irb 配置选项中的列表将这些值显示为 `conf._xxx_`。例如，要将提示符改回 `SIMPLE`，你可以使用以下命令：

| | irb(main):001:0`*****` 1 + |
| --- | --- |
| | irb(main):002:0> 2 |
| | => 3 |
| | irb(main):003:0> `conf.prompt_mode` = `:SIMPLE` |
| | => `:SIMPLE` |
| | ?> 1 + |
| | >> 2 |
| | => 3 |
| | >> |

### irb 配置选项

在以下描述中，形如 `:XXX` 的标签表示初始化文件中 `IRB.conf` 哈希中使用的键，而 `conf.xxx` 表示可以交互式设置的值。

`:AUTO_INDENT` / `auto_indent_mode`

如果为 true，`irb` 会在你输入时自动缩进嵌套结构。默认值为 true。

`:BACK_TRACE_LIMIT` / `back_trace_limit`

显示回溯信息的前 *n* 行和后 *n* 行。默认值为 16。

`:CONTEXT_MODE`

指定新工作区使用的绑定方式。0 是顶层过程，1 是已加载的文件，2 是加载文件中每个线程的绑定，3 是顶层函数中的绑定。4（默认值）是顶层绑定。

`:EVAL_HISTORY` / `save_history`

存储所有 ERB 命令的结果，你可以使用 `__` 来检索，或使用 `__[line_no]` 来获取特定行的结果。默认值为 nil。

`:IGNORE_EOF` / `ignore_eof`

指定在输入时收到文件结束符的行为。如果为 true，则忽略；否则，`irb` 将退出。默认值为 false。

`:IGNORE_SIGINT` / `ignore_sigint`

如果为 false，`^C` (Ctrl+C) 将退出 `irb`。如果为 true，在输入期间 `^C` 将取消输入并返回顶层；在执行期间，`^C` 将中止当前操作。默认值为 true。

`:INSPECT_MODE` / `inspect_mode`

指定值的显示方式：true 或 nil 表示使用 `inspect`，false 表示使用 `to_s`。默认值为 nil。

`:IRB_NAME` / `irb_name`

`irb` 会话的名称，默认为 `irb`。

`:IRB_RC`

可以设置为一个过程对象，该对象将在 `irb` 会话（或子会话）启动时被调用。默认值为 nil。

`prompt_c`

用于继续语句的提示符（例如，在 `if` 语句之后）。

`prompt_i`

标准的顶层提示符。（默认值取决于提示符模式。）

`:PROMPT_MODE` / `prompt_mode`

要显示的提示符样式。默认值为 `:DEFAULT`。

`prompt_s`

用于继续字符串的提示符。（默认值取决于提示符模式。）

`:PROMPT`

参见配置提示符。

`:SAVE_HISTORY` / `save_history`

在 `irb` 会话之间保存的命令数量。默认值为 nil。

`:USE_AUTOCOMPLETE`

如果为 true 或 nil，使用自动补全功能。默认值为 true。

`:USE_COLORIZE`

如果为 true 或 nil，为 `irb` 输出着色。默认值为 true。

`:USE_LOADER` / `use_loader`

指定是否在 `load`/`require` 时使用 `irb` 自己的文件读取方法。默认值为 false。

`:USE_MULTILINE`

如果为 true 或 nil，使用多行编辑模式。默认值为 nil。

`:USE_SINGLELINE`

如果为 true 或 nil，使用单行编辑模式。默认值为 nil。

`:USE_TRACER` / `use_tracer`

如果为 true，跟踪语句的执行。默认值为 false。

### 命令

在 `irb` 提示符下，你可以输入任何有效的 Ruby 表达式并查看结果。你也可以使用以下任何命令来控制 `irb` 会话。（出于某些难以理解的原因，这些命令中有许多有多达九个不同的别名。我们不打算全部列出。）

`bindings`

列出当前绑定。

`cb`, `irb_change_binding <obj>`

创建并进入一个新的绑定（有时称为工作区），该绑定具有自己的局部变量作用域。如果给出了 *obj*，它将在新绑定中用作 `self`。

`conf`, `context`, `irb_context`

显示当前配置。修改配置是通过调用 `conf` 的方法来实现的。irb 配置选项中的列表显示了可用的 `conf` 设置。

例如，要设置默认提示符，你可以使用以下命令：

| | irb(main):001:0> `conf.prompt_i` = `"Yes, Master? "` |
| --- | --- |
| | => `"Yes, Master? "` |
| | Yes, Master? 1 + 2 |

`exit`, `quit`, `irb_exit`, `irb_quit`

退出此 `irb` 会话或子会话。如果你使用 `cb` 更改了绑定（如本列表中 `cb` 条目下所述），它将退出此绑定模式。

`fg *n*`, `irb_fg *n*`

切换到指定的 `irb` 子会话。*n* 可以是以下任何值：`irb` 子会话编号、线程 ID、`irb` 对象，或在启动子会话时作为 *self* 值的对象。

`help *ClassName*`, *string*, or *symbol*

显示给定内容的 `ri` 帮助。

`irb <obj>`

启动一个 `irb` 子会话。如果给出了 *obj*，它将用作 `self`。

`irb_cwws`

打印作为当前工作区绑定的对象。

`jobs`, `irb_jobs`

列出 `irb` 子会话。

`kill *n*`, `irb_kill *n*`

终止一个 `irb` 子会话。*n* 可以是 `irb_fg` 中描述的任何值。

`pushb *obj*`, `popb`

压入和弹出当前绑定。

`source *filename*`

加载并执行给定的文件，显示源代码行。

### 配置提示符

在配置 `irb` 使用的提示符方面，你有很大的灵活性。提示符集存储在提示符哈希 `IRB.conf[:PROMPT]` 中。

例如，要建立一个名为 `MY_PROMPT` 的新提示符模式，你可以输入以下内容（直接在 `irb` 提示符下或在 `.irbrc` 文件中）：

```ruby
IRB.conf[:PROMPT][:MY_PROMPT] = { # 提示符模式的名称
  :PROMPT_I => '-->', # 普通提示符
  :PROMPT_S => '--"', # 用于继续字符串的提示符
  :PROMPT_C => '--+', # 用于继续语句的提示符
  :RETURN => " ==>%s\n" # 返回值的格式
}
```

一旦你定义了提示符，你就必须告诉 `irb` 使用它。从命令行，你可以使用 `--prompt` 选项。（注意命令行上的提示符名称如何自动转换为大写，连字符变为下划线。）

```bash
$ irb --prompt my-prompt
```

如果你想在所有未来的 `irb` 会话中使用此提示符，你可以在 `.irbrc` 文件中将其设置为配置值：

```ruby
IRB.conf[:PROMPT_MODE] = :MY_PROMPT
```

符号 `:PROMPT_I`、`:PROMPT_N`、`:PROMPT_S` 和 `:PROMPT_C` 指定了每个提示符字符串的格式。在格式字符串中，某些 `%` 序列会被展开，如下表所示：

* * *

表 7. irb 提示符字符串替换

| 标志 | 描述 |
| --- | --- |
| `%N` | 当前命令。 |
| `%m` | 主对象 (`self`) 的 `to_s`。 |
| `%M` | 主对象 (`self`) 的 `inspect`。 |
| `%l` | 分隔符类型。在跨行继续的字符串中，`%l` 将显示用于开始字符串的分隔符类型，以便你知道如何结束它。分隔符可以是 `"`、`'`、`/`、`]` 或 `` ` ``。 |
| `%NNi` | 缩进级别。可选的数字 *n* 用作 `printf` 的宽度规范，如 `printf("%*NN*d")`。 |
| `%*NN*n` | 当前行号（*n* 的用法与缩进级别相同）。 |
| `%%` | 字面百分号。 |

* * *

默认提示符模式定义为：

```ruby
IRB.conf[:PROMPT][:DEFAULT] = {
  :PROMPT_I => "%N(%m):%03n:%i> ",
  :PROMPT_N => "%N(%m):%03n:%i> ",
  :PROMPT_S => "%N(%m):%03n:%i%l ",
  :PROMPT_C => "%N(%m):%03n:%i* ",
  :RETURN => "=> %s\n"
}
```

## 下一步

在本章中，我们了解了如何使用 `irb` 与 Ruby 进行交互。调试是 `irb` 的一个常见用例。在下一章中，我们将深入探讨官方的 Ruby 调试工具。

#### 脚注

[[26]](#f_0122.xhtml_FNPTR-26)

[`irb.tools`](https://irb.tools)

[[27]](#f_0122.xhtml_FNPTR-27)

[`github.com/awesome-print/awesome_print`](https://github.com/awesome-print/awesome_print)

版权所有 © 2024, The Pragmatic Bookshelf.

# 第 17 章

调试 Ruby




有时代码的运行结果可能与预期不符。Ruby 提供了多种方式让你在执行代码时观察其运行过程，这能更好地帮助你理解和调试代码。从简单的打印语句到复杂的内联调试工具，你都可以获得所需的代码可见性。

## 打印输出

如果你想调试代码又不想使用任何花哨的工具，那么将内容打印到控制台就是可行的方法。我们并非在开玩笑——我们广泛使用这种方法。它速度快，比使用调试器单步执行代码能更快地完成调试循环。

我们已经见过几种这样的选项，比如 `puts`，它使用 `to_s` 将其参数转换为字符串；还有 `p`，它做同样的事情但使用 `inspect`。Ruby 还提供了 `print` 和通过 `pp` 方法实现的漂亮打印。下表展示了它们对 `nil`、字符串、符号、数组、哈希以及包含哈希元素的数组的输出效果：

* * *

表 8\. print 方法

| print | p | puts | pp |

| --- | --- | --- | --- |

|  | nil |  | nil |

| test | "test" | test | "test" |

| test | :test | test | :test |

| [1, 2, 3] | [1, 2, 3] | 123 | [1, 2, 3] |

| {:a=>1, :b=>2} | {:a=>1, :b=>2} | {:a=>1, :b=>2} | {:a=>1, :b=>2} |

| [1, 2, {:a=>1, :b=>2}] | [1, 2, {:a=>1, :b=>2}] | 12{:a=>1, :b=>2} | [1, 2, {:a=>1, :b=>2}] |

* * *

你可以看到这里有一些差异，但它们很微妙。（顺便说一句，这正是作者在书中放的那种表格，因为作者永远记不住这些差异。现在它成了作者查阅的便捷之处。）

Ruby 还有一些其他打印工具，能更好地处理更复杂的结构化数据。其中一种工具是 `jj` 方法，它能创建格式化的 JSON 输出。你需要使用 `require "json"` 才能访问此方法。另一种工具是 `y`，当你使用 `require "yaml"` 时可用，它以 YAML 语法输出参数。我们还推荐 `awesome-print` gem，加载并引入后，它会提供 `ap` 方法，能清晰地展示复杂数据的结构。

在编写输出时，你应该会发现这些工具中至少有一个很有用。例如，将这些语句之一放入测试中，运行测试并检查输出，通常比使用单步调试器更快。

你可以利用 Ruby 强大的反射能力将信息打印到控制台。`caller` 方法是 `Kernel` 的一部分，它总是会显示当前的调用栈。Aaron Patterson 在 [`tenderlovemaking.com/2016/02/05/i-am-a-puts-debuggerer.html`](https://tenderlovemaking.com/2016/02/05/i-am-a-puts-debuggerer.html) 提供了许多有用的输出技巧。

## Ruby 调试器

调试器也可能非常强大，Ruby 3.1 对 Ruby 的标准调试器进行了重大改进。新的调试器作为独立的 Ruby gem 分发，而不是标准库的一部分：

```
$ gem install debug
```

请注意，这个 gem 的名字是 `debug` 而不是 `debugger`。`debugger` gem 是一个独立的工具，自 2015 年以来就没有维护了。同样，如果你使用 Bundler，请指定版本约束 `">= 1.0.0"`，否则你会得到一个不同的、更旧的 gem。全局、永久的命名空间很有趣！

安装调试器 gem 后，有几种不同的方式可以启动调试器。

你可以使用 `rdbg` 命令而不是 `ruby` 来启动脚本：

```
rdbg code/trouble/profileeg.rb
```

脚本将以调试模式启动，我们稍后会讨论这一点。

如果你想在通过 `rake` 等单独命令调用的 Ruby 进程上运行调试器，那么使用 `rdbg -c --`：

```
rdbg -c -- rake test:load.
```

更常见的是，你会通过在代码中插入 `binding.break` 行来使用调试器。（为此，你必须在代码路径的某处执行了 `require "debug"`。）调试器会在该行被调用。

Visual Studio Code 也有一个插件^([[28]](#f_0129.xhtml_FOOTNOTE-28))，允许你使用 VS Code 现有的调试界面来调用新的 Ruby 调试器。（需要明确的是，许多编辑器支持 Ruby 调试，但可能通过不同的工具实现。）

你还可以远程使用调试器来调试未在你的终端中运行的应用程序（通常是因为它在 Docker 容器中运行，是后台进程，或者没有使用标准输入输出端口）。要连接到远程进程，首先使用 `rdbg --open SCRIPT_NAME`，这会将你的脚本作为后台进程启动。然后在另一个终端中，运行 `rdbg --attach` 以在调试器会话中连接到正在运行的进程。

或者，你可以在后台进程中使用 `require "debug/open"`，这允许你跳过 `rdbg --open` 步骤，直接进入附加步骤。这样做会在第一行停止程序；如果你想让程序正常运行，请使用 `require "debug/open_nonstop"`。但不要在生产环境中这样做——它会保持调试套接字打开，等待调试器连接。

下面是一个简短的示例程序，我们将用它来演示 Ruby 调试器：

[debugging/debugger_test.rb](http://media.pragprog.com/titles/ruby5/code/debugging/debugger_test.rb)

```ruby
require "debug"

class CashRegister
  attr_accessor :tax_rate

  def initialize(tax_rate)
    @tax_rate = tax_rate
    @items = []
  end

  def add_item(item, quantity, price_in_cents)
    @items << {item:, quantity:, price_in_cents:}
  end

  def subtotals
    @items.map {_1[:quantity] * _1[:price_in_cents]}
  end

  def pre_tax_total = subtotals.sum

  def tax = pre_tax_total * tax_rate

  def total = pre_tax_total + tax

  def sale_price(price_in_cents, discount)
    price_in_cents * (1.0 - discount)
  end
end

register = CashRegister.new(0.05)
register.add_item("pen", 3, 499)
binding.break
register.add_item("paper", 2, register.sale_price(799, 25))
p register.total
```

我们不认为这里存在 bug，但让我们通过调试器来跟踪它。

当你通过 `rdbg` 或 `binding.break` 进入调试工具时，你会进入该工具的命令行界面，它看起来像这样：

```
[27, 34] in code/debugger/debugger_test.rb
27| end
28| end
29|
30| register = CashRegister.new(0.05)
31| register.add_item("pen", 3, 499)
=> 32| binding.break
33| register.add_item("paper", 2, register.sale_price(799, 25))
34| p register.total
=>#0 <main> at code/debugger/debugger_test.rb:32
```

第一行显示正在执行的文件以及正在显示的行。然后你会看到大约十行代码（这里因为到了文件末尾所以更少），并有一个指针指向当前即将执行的行。最后一行 `<main> at` 显示了行首的当前 `self` 对象以及你所在的行。

在那下面是一个提示符，你可以在其中输入命令。完整列表在 [`github.com/ruby/debug`](https://github.com/ruby/debug)。

#### 控制流

你想要做的大部分事情是遍历程序。调试器会贴心地为你提供关于命令作用的注释，所以当我在下一个提示符输入 `s` 时，我也看到了 `# step command`。最常见的命令是：




### step 或 s

`step` 命令会移动到代码可以停止的下一个位置，即使该位置与当前调用行不在同一行。如果在命令后添加数字，例如 `s 5`，命令将移动指定的步数后再停止。如果我在提示符下输入 `s`，我将停在下一行的开头。如果再次输入 `s`，我将跳转到 `sale_price` 方法，因为那是下一个被调用的内容。

### next 或 n

`next` 命令单步执行或移动到下一行。它执行整行代码然后停止。同样，如果需要一次执行多行，可以添加数字参数。如果我在提示符下输入 `n`，我将停在下一行的开头。如果再次输入 `n`，我将停在再下一行的开头；`sale_price` 方法已经执行完毕。

### continue 或 c

`continue` 命令向前移动，直到脚本结束或遇到断点或 `binding.debug` 行。如果我在提示符下输入 `c`，程序将运行到结束，因为没有其他停止点。

`step` 和 `next` 之间的区别值得一提。例如，你有这样一行代码：

```ruby
register.add_item("paper", 2, register.sale_price(799, 25))
```

输入 `s` 将带你进入 `sale_price` 方法，你可以逐步执行该方法。输入 `n` 将执行整行代码并带你到下一行。

要退出调试器，命令是 `q`。`Ctrl+D` 也可以。如果你在远程调试并希望在不退出调试器的情况下结束远程进程，命令是 `kill`。这两个命令都会提示确认。如果想跳过该提示，可以使用 `q!` 或 `kill!` 直接退出。

### 断点

断点是代码中的一个位置，调试器在此停止执行，并在调试器提示符下给你控制权以检查或浏览代码。正如我们所见，`binding.break` 会创建断点，但调试器提供了其他方式来标记断点，而无需在代码中添加行。

你可以在调试器的命令提示符下使用 `break n` 或 `b n` 设置断点，其中 `n` 是当前显示文件的行号。你还有许多其他选项，包括 `break FILENAME:n`（允许在不同文件上设置断点）和 `break CLASSNAME#METHOD` 或 `break EXPRESSION.METHOD`（两者都在给定方法的开头设置断点）。所有这些选项都可以添加 `if EXPRESSION`，使得断点仅在表达式为真时停止代码。你还可以使用后缀 `pre: COMMAND` 和 `do: COMMAND`，它们在断点处运行命令——区别在于 `pre` 会停止调试器，而 `do` 运行命令后继续执行。

单独输入 `b` 而不带其他参数将给你一个编号的断点列表，这很有用，因为 `del NUM` 允许你删除特定断点，而 `del` 不带数字会删除所有断点。

在调试器中一个合理的操作是查找错误，Ruby 调试器允许你捕获错误，例如 `catch ArgumentError`，当引发该类型的异常时停止执行，此时你可以使用下一节中的方法继续浏览或查询系统。`catch` 命令也接受 `if`、`pre` 和 `do` 后缀，就像 `break` 一样。

你还可以让调试器在值更改时停止——以一种有限的方式。`watch` 命令接受一个实例变量名，例如 `watch @name`，如果当前作用域中对象的该实例变量发生变化，则停止执行。官方文档确实指出这是“超级慢”。`watch` 命令也接受 `if`、`pre` 和 `do` 后缀。

### 查询系统

当你因断点而停止时，这是环顾四周并尝试了解代码正在做什么的好时机。

最一般地，你可以输入 `eval EXPRESSION` 并在当前活动变量集的上下文中评估任意表达式。你甚至可以使用它来更改变量的值，这意味着你可以轻松地破坏事物，或者你可以显式设置难以创建的边缘情况。你还可以使用 `p EXPRESSION` 或 `pp EXPRESSION` 来打印或漂亮打印表达式的结果。你可以输入 `irb`，这将带你进入一个具有当前变量值集的 `irb` 会话。

你可以专门使用 `bt` 或 `backtrace` 查看当前调用栈。如果在命令后添加数字，调试器将只显示该行数。如果在命令后添加正则表达式，它将只显示匹配该表达式的行。`i` 命令将显示当前点的所有活动值，`i i` 和 `i l` 将分别显示实例值和局部值。

调试器具有“跟踪器”的概念，你可以在运行代码触发事件时从调试器获取消息。命令 `trace call` 将显示所有方法调用（我指的是所有方法调用）。你可以在命令末尾添加正则表达式以过滤你看到的调用。你可以使用 `trace exception` 查看引发的异常，使用 `trace line` 跟踪脚本运行时的代码行。

调试器还有更多功能。请参阅完整命令列表：[`github.com/ruby/debug`](https://github.com/ruby/debug)。

## Pry

除了官方 Ruby 调试器和官方 `irb` 客户端外，还有一个名为 Pry 的第三方替代品。Pry 早于 Ruby 3.1 调试器，并包含许多重叠的功能，但命令行界面略有不同。

要安装 Pry，你需要 Pry gem。Pry 还有一个允许扩展的插件系统，我们将添加 `pry-byebug` gem，它为 Pry 提供逐步调试控制。你可以将它们添加到 `Gemfile`：

```ruby
gem "pry"
gem "pry-byebug"
```

使用 Pry 的主要方式是在代码库中添加方法调用 `binding.pry`。如果我们使用与之前调试器相同的代码，只需将 `require "debug"` 替换为 `require "pry"`，并将 `binding.break` 调用替换为 `binding.pry`，我们得到：

```
From: /Users/noel/projects/pragmatic/ruby5/Book/code/debugging/pry_test.rb:32 :

27: end
28: end
29:
30: register = CashRegister.new(0.05)
31: register.add_item("pen", 3, 499)
=> 32: binding.pry
33: register.add_item("paper", 2, register.sale_price(799, 25))
34: p register.total

[1] pry(main)>
```

这看起来很熟悉。我们有被阻塞的代码行以及周围几行上下文，然后下面是命令提示符。

这个命令提示符是一个完整的 REPL，类似于 `irb`，你可以在其中输入任意 Ruby 表达式，包括创建新方法或类。你也可以输入命令。一个重要的开始命令是 `exit`，它将你带出当前帧。如果你在顶层，你将退出程序。你也可以随时输入 `!!!` 退出程序。

对于所有 Pry 输出，如果输出超过当前屏幕，它将像分页阅读器（具体来说是 Unix `less` 程序）一样工作，也就是说它会在屏幕底部暂停输出，显示 `:` 提示符并等待导航。空格键将向前移动一个屏幕；字母 `b` 将向后移动一页。`Enter` 键或 `j` 向前移动一行，`k` 向后移动一行。你需要输入 `q` 退出并返回常规输入。

像 `irb` 一样，Pry 认为自己在特定作用域内运行，对于你在命令提示符下输入的任何内容，该作用域是 `self`，也是其他 Pry 命令的目标。Pry 命令结构基于 Unix 命令 shell 语法，因此你可以使用 `cd OBJECT` 将作用域更改为不同的对象。该对象必须对 Pry 可见。




与 Unix 类似，`cd ..` 返回上一个作用域，`cd /` 将你带回会话最初的顶层作用域，而 `cd -` 则在最近两个作用域之间切换。

这在会话中是什么样子呢？让我们继续一个正在进行的 Pry 会话：

| ​ | [1] pry(main)> self |
| --- | --- |
| ​ | => main |
| ​ | [2] pry(main)> `cd register` |
| ​ | [3] pry(`*#<CashRegister>`):1> `self`*​ |
| ​ | => ​*#<CashRegister:0x000000010277ecc0*​ |
| ​ | @items=[{:item=>"pen", :quantity=>3, :price_in_cents=>499}], |
| ​ | @tax_rate=0.05> |
| ​ | [4] pry(`*#<CashRegister>`):1> `cd @items`*​ |
| ​ | [5] pry(`*#<Array>`):2> `size`*​ |
| ​ | => 1 |
| ​ | [6] pry(`*#<Array>`):2> `cd first`*​ |
| ​ | [7] pry(`*#<Hash>`):3> `keys`*​ |
| ​ | => [:item, :quantity, :price_in_cents] |
| ​ | [8] pry(`*#<Hash>`):3> `cd ..`*​ |
| ​ | [9] pry(`*#<Array>`):2>*​ |

会话开始时，作用域指向 `main`。在第 2 行，我们切换到 `register`，这是当前作用域中的一个局部变量。我们可以在第 3 行通过检查 `self` 的值来证明这一点。注意提示符中冒号后的数字，它告诉我们当前处于第几层。在第 4 行，我们再次切换作用域，这次切换到 `@items`，它是 `register` 的一部分实例变量。然后在第 5 行，我们展示 `size` 被发送给当前作用域中的对象，实际上是 `@items.size`，结果为 1。接着我们再次使用 `cd`，这次切换到 `first`，即该数组的第一个元素，并展示 `keys` 被发送给该哈希。然后在第 9 行，我们使用 `cd ..` 返回上一层，回到数组作用域。

你可以随时使用 `nesting` 命令查看当前上下文堆栈的列表，或者使用 `jump-to n` 命令立即返回到堆栈中的特定点。中间的上下文会被退出。

Pry 提供了一些方法来探索它当前嵌入的上下文。主要方法是使用 `ls` 方法。`ls` 方法让你能够访问 Ruby 提供的所有了解对象信息的方式。你可以查看对象的实例变量列表，以及该对象可用的方法。

如果你输入不带参数的 `ls`，它会给出当前上下文的列表；但如果你给它一个对象参数，比如 `ls items`，Pry 将显示该对象的信息。你有多种选项来限制信息的输出量（完整列表请参见 [`github.com/pry/pry/wiki/State-navigation#Ls`](https://github.com/pry/pry/wiki/State-navigation#Ls)）。

Pry 还提供了许多方法来了解你正在查看的代码。你可以输入 `find-method` 加上方法名，Pry 会搜索 Ruby 库，显示哪些类定义了包含该字符串的方法。在下面的代码中，我们看到 `String` 和 `Symbol` 都定义了 `upcase` 方法：

| ​ | [2] pry(main)> `find-method upcase` |
| --- | --- |
| ​ | String |
| ​ | ​String#​​`upcase`​ |
| ​ | ​String#​​`upcase!`​ |
| ​ | Symbol |
| ​ | ​Symbol#​​`upcase`​ |

Pry 最独特的功能是它能够显示你可能正在查看的方法的源代码。`show-source` 命令接受一个方法或类名，如果该名称在当前上下文中已定义，它会显示源代码：

| ​ | ​>​​ ​​`cd`​​ ​​`register`​ |
| --- | --- |
| ​ | [2] pry(`*#<CashRegister>`):1> `show-source add_item`*​ |
| ​ |  |
| ​ | From: code/debugging/pry_test.rb:11: |
| ​ | Owner: CashRegister |
| ​ | Visibility: public |
| ​ | Signature: `add_item(item, quantity, price_in_cents)` |
| ​ | Number of lines: 3 |
| ​ |  |
| ​ | ```ruby |
| ​ | def add_item(item, quantity, price_in_cents) |
| ​ | @items << {item:, quantity:, price_in_cents:} |
| ​ | end |
| ​ | ``` |

如果你输入不带参数的 `show-source`，它将显示当前上下文类的源代码，或者如果你在顶层，它将显示你调用 Pry 时正在执行的方法的源代码。

类似的命令 `show-doc` 将显示作为参数使用的方法或类的文档。

Pry 的另一个有用特性是你可以轻松地将其视为常规的 Unix 命令行。任何以点（`.`）开头的命令都会被发送到下层的终端 shell。通过使用这一点，你可以直接与操作系统交互，而无需使用 Pry。Pry 还覆盖了常见的文件读取程序 `cat`。你可以不使用 `.` 来调用 `cat FILENAME`，Pry 将分页显示输出并高亮语法。

Pry 是一个大型程序，拥有自己的插件生态系统，其功能远不止我们在此所能涵盖的。详情请查看 [`pry.github.io`](http://pry.github.io)。

## 使用 Benchmark 调试性能问题

Ruby 是一种解释型的高级语言，因此其性能可能不如 C 等低级语言。在接下来的章节中，我们将列出一些你可以用来检查其性能的基本方法。

通常，运行缓慢的程序有一两个性能瓶颈——执行时间消耗最多的地方。找到并改进它们，你的整个程序就会突然恢复活力。关键在于找到它们——开发者在猜测性能瓶颈实际位置方面出了名的差。`Benchmark` 模块可以提供帮助。

你可以使用 `Benchmark` 模块来计时代码段。例如，我们可能想知道方法调用的开销。你可以使用 `Benchmark.bm` 或 `Benchmark.bmbm` 来找出答案。

```ruby
require "benchmark"

LOOP_COUNT = 1_000_000

Benchmark.bmbm(12) do |test|
  test.report("inline:") do
    LOOP_COUNT.times do |x|
      # nothing
    end
  end

  test.report("method:") do
    def method
      # nothing
    end

    LOOP_COUNT.times do |x|
      method
    end
  end
end
```

*输出：*

```
Rehearsal ------------------------------------------------
inline: 0.019779 0.000008 0.019787 ( 0.019800)
method: 0.035100 0.000015 0.035115 ( 0.035148)
--------------------------------------- total: 0.054902sec

                  user system     total      real
inline:   0.020352 0.000009 0.020361 ( 0.020378)
method:   0.034613 0.000005 0.034618 ( 0.034648)
```

`bm` 或 `bmbm` 方法接受一个代码块，在执行代码块的同时计算其耗时，并将结果以四列形式报告：

*   CPU 执行用户进程所用的时间（秒）。

*   CPU 在代码块期间进行系统调用所用的时间（秒）。

*   前两列的总和。

*   代码块期间实际经过的时间，有时称为“时钟时间”或“挂钟时间”。

因为结果值以秒为单位，所以数值越小表示越快，我们之所以提及这一点，是因为一些计时工具给出的是“每秒执行次数”的度量，这可能会引起混淆。

`bm` 或 `bmbm` 的参数是输出列的宽度。

你可能想知道 `bm` 和 `bmbm` 之间的区别。这与尝试使基准测试的输出更一致有关。

Ruby 程序可能因为垃圾回收的开销而运行缓慢。因为这种垃圾回收可能在程序执行期间的任何时候发生，你可能会发现基准测试给出了误导性的结果，显示某段代码运行缓慢，而实际上减速是因为垃圾回收恰好在该代码执行时触发。因此，`bmbm` 方法会运行测试两次——一次作为预演，一次用于实际测量性能——以尽量减少垃圾回收引入的失真。事实上，官方文档甚至说“`bmbm` 能做的有限，结果无法保证不受垃圾回收和其他影响。”



基准测试过程本身相对温和——它不会显著拖慢你的程序。

## 下一步

在本章中，我们探讨了调试 Ruby 的不同方法，包括向控制台打印信息、使用官方 Ruby 调试器以及流行的第三方程序 Pry。我们还了解了如何使用 Ruby 的基准测试工具来识别代码中的性能瓶颈。

类型错误是 Ruby 中常见的 bug 来源，目前有一些尝试允许开发者在 Ruby 代码中添加类型信息，以便工具能在类型问题演变成 bug 之前识别它们。让我们来看看这一点。

#### 脚注

[[28]](#f_0126.xhtml_FNPTR-28)

[`marketplace.visualstudio.com/items?itemName=KoichiSasada.vscode-rdbg`](https://marketplace.visualstudio.com/items?itemName=KoichiSasada.vscode-rdbg)

[[29]](#f_0127.xhtml_FNPTR-29)

[`pry.github.io`](http://pry.github.io)

版权所有 © 2024, The Pragmatic Bookshelf.

# 第 18 章

类型化 Ruby

当你在代码中看到一个变量时，了解哪些值可以赋给该变量而不会导致代码崩溃是很有用的。例如，你可能有以下 Ruby 方法：

```ruby
def mystery_method(x)
  x * 3
end
```

你很可能期望 `x` 应该是一个数字。但 `x` 是一个字符串（`"a" * 3` 的结果是 `"aaa"`）或一个数组（`[:a] * 3` 的结果是 `[:a, :a, :a]`）在 Ruby 中也是完全有效的。

假设这个方法存在于你的代码中，随着时间的推移，人们用字符串、整数、浮点数等调用 `mystery_method`，直到有人更改了该方法并无意中改变了它能接受的变量类型。这里有一个例子：

```ruby
def mystery_method(x)
  x.abs * 3
end
```

现在所有那些字符串和数组的用法都会出错，因为 `abs` 没有为字符串和数组定义。如果最初的开发者能够指定 `x` 必须是数字类型，那么字符串和数组的用法就会去找其他地方乘以三，并且在方法更改时不会中断。

历史上，Ruby 在不要求也不允许开发者用这种关于变量预期值（通常称为变量的类型）的信息来增强代码的情况下，一直运行得很好。

在大型 Ruby 项目日益复杂以及性能可能提升的推动下，Ruby 3.0 添加了 `RBS`，这是一种允许开发者指定类和方法类型信息的机制。此外，一个名为 `Sorbet` 的第三方工具提供了另一种在 Ruby 中进行类型控制的机制。在本章中，我们将探讨 `RBS` 和 `Sorbet`。

## 什么是类型？

编程语言中关于类型的术语可能令人困惑，因为每个语言社区对这些术语的使用略有不同。

最普遍地说，设置变量、属性或方法参数的类型限制了可以赋给该变量、属性或方法参数的值的集合。类型还决定了变量在程序中的行为。例如，`x / y` 的结果取决于 `x` 和 `y` 的类型。在许多语言中，如果数字是整数，结果将与它们是浮点类型时不同。

许多编程语言都有一套可用的“基本类型”，通常包括字符串、布尔值、不同类型的数值等。Ruby 没有基本类型。Ruby 中的每个变量都是一个类的实例，该类决定了变量的行为。在 Ruby 中，`x / y` 等同于方法调用 `x./(y)`，其行为取决于 `x` 属于哪个类。

在许多静态类型语言中，你必须在使用变量之前声明其类型。这称为显式类型。一些编程语言可以从变量的首次使用中推断其类型，所以如果我在 TypeScript 中说 `let x = 3`，TypeScript 就知道 `x` 是一个数字。这称为类型推断。

无论哪种情况，通常都有一个工具（通常是编译器的一部分）来评估每个变量交互，以查看是否遵循了类型信息。如果在 TypeScript 代码的后面，我尝试说 `x = "foo"`，TypeScript 会给出一个编译错误，因为 `"foo"` 是一个字符串。这称为静态类型。

没有类型信息，Ruby 不会这样做。在 Ruby 中，变量的类型是在代码运行时由赋给它的值决定的，并且 Ruby 只在运行时确定变量是否可以接收某个方法。这称为动态类型，而在最后一刻确定方法行为的过程称为后期绑定。

这里还有另一个区别，对我们来说不太有用。在某些语言中，类型屏障更具渗透性，如果你输入 `3 + "3"`，语言会自动将字符串强制转换为整数并允许加法继续。这称为弱类型，而不这样做的语言具有强类型。你有时会看到“强类型”被错误地用作“静态类型”的同义词，但这是两个不同的概念，将它们区分开来是有用的。

以下是静态类型和验证所有赋值的编译步骤的一些好处：

*   如果编译器和运行时知道期望的类型信息，它们通常可以优化内部行为并提高性能。

*   如果有类型信息，阅读代码的人可以获得更多关于代码意图和行为的信息。

*   像 IDE 或编辑器这样的开发者工具可以在编写代码时使用类型信息向开发者提供信息。

以下是一些缺点：

*   静态类型代码通常比动态代码更冗长。尽管类型推断已经改善了这种情况。

*   有时开发者必须花时间说服类型系统，证明编写的代码是正确的。

*   静态类型代码通常不如动态代码灵活，也更难更改。（公平地说，很多人会认为这是一个优势。）

Ruby 中类型系统的目标是，在不放弃使 Ruby 成为 Ruby 的灵活性的前提下，尽可能多地获得类型化语言的好处。

## 使用 RBS 的官方 Ruby 类型化

官方的 Ruby 类型系统称为 `RBS`（Ruby Signature 的缩写）。使用 `RBS`，你创建一个单独的文件，其中包含全部或部分代码的类型签名信息。

### 编写 RBS

为了了解 `RBS` 的工作原理，我们将使用我们在​*编写和打包你自己的代码为 Gems*​中创建的 gem，并用 `RBS` 类型对其进行增强。如果你查看 `Aaagmnr` gem 的代码，你会看到它包含一个名为 `sig` 的目录，我们之前没有多谈。那个目录就是你应该放置类型信息的地方，目前它包含一个文件：

[gems/aaagmnr/sig/aaagmnr.rbs](http://media.pragprog.com/titles/ruby5/code/gems/aaagmnr/sig/aaagmnr.rbs)

```ruby
module Aaagmnr
  VERSION: String
  # See the writing guide of rbs: https://github.com/ruby/rbs#guides
end
```

这个文件唯一告诉我们的信息是模块 `Aaagmnr` 有一个 `VERSION` 常量，它是一个 `String`。确实如此，但没什么用。

以下是整个 gem 的 `RBS` 文件的样子：

[typed_ruby/aaagmnr/sig/aaagmnr.rbs](http://media.pragprog.com/titles/ruby5/code/typed_ruby/aaagmnr/sig/aaagmnr.rbs)

```ruby
module Aaagmnr
  class Finder
    @signatures: Hash[String, Array[String]]
    def self.from_file: (String file_name) -> Finder
    def initialize: (Array[String] dictionary_words) -> void
    def lookup: (String word) -> Array[String]
    def signature_of: (String word) -> String
  end

  class Options
    attr_reader dictionary: Array[String]
    attr_reader words_to_find: Array[String]
  end
end
```




| ​  | def initialize: (Array[String] argv) -> void |

| ​  | private def parse: (Array[String] argv) -> void |

| ​  | end |

| ​  |  |

| ​  | class Runner |

| ​  | @options: Array[String] |

| ​  | def initialize: (Array[String] argv) -> void |

| ​  | def run: () -> void |

| ​  | end |

| ​  |  |

| ​  | VERSION: String |

| ​  | end |

这里的目标是描述 gem 中所有模块、常量和方法的预期类型。其语法设计得与 Ruby 足够相似，以便于阅读，同时仍能提供类型信息。

完整的语法描述可以在 [`github.com/ruby/rbs/blob/master/docs/syntax.md`](https://github.com/ruby/rbs/blob/master/docs/syntax.md) 找到。我们将在此讨论最常见的用法。

`.rbs` 文件通常将一个或多个完整的模块组合到一个文件中，但与典型的 Ruby 一样，你完全可以根据需要拆分文件。

模块和类声明的基本结构与常规 Ruby 语法相同，其副作用是允许这些常量名称用作类型名称。换句话说，就像我们使用 `String` 作为类型名称一样，在声明 `class Finder` 之后，我们也可以在方法参数、返回值或任何地方将 `Finder` 用作类型。

在这个 gem 的每个类内部，有两种不同的声明。

我们声明属性和常量，包括 `VERSION: String`。`Finder` 类声明了 `@signatures: Hash[String, Array[String]]`，这意味着它期望有一个名为 `@signatures` 的实例变量，该变量的类型是一个 `Hash`，其键的类型为 `String`，值的类型为 `Array[String]`。通用语法是实例变量的名称，后跟一个冒号，然后是类型。这里的方括号语法称为泛型（更多内容请参见 ​*高级 RBS 语法*​），它允许我们定义容器的类型以及容器中对象的类型，因此 `Array[String]` 是一个 `Array` 容器，其中每个元素都是一个 `String`。

通常，在 RBS 中看到任何类型时，你都可以在末尾添加 `?` 来表示该值可以是 nil。所以，`@name: String` 表示 name 必须是一个字符串，但 `@name: String?` 表示 name 可以是一个字符串，也可以是 nil。

`attr_reader dictionary: Array[String]` 和 `attr_reader words_to_find: Array[String]` 这些行也是属性声明。类似于 Ruby 代码的工作方式，`attr_reader` 既是声明实例变量类型的快捷方式，也是 getter 方法。相关的声明 `attr_writer` 声明实例变量的类型和 setter 方法，而 `attr_accessor` 则声明所有三者。语法是：声明类型、属性名称、冒号和类型。

文件中的其余行是方法的类型签名。例如，`def lookup: (String word) -> Array[String]` 告诉我们 `lookup` 方法接受一个名为 `word` 的位置参数，类型为 `String`，并返回一个字符串数组。

这里的通用语法是 `def` 后跟方法名称、冒号、括号内的属性、`->` 箭头和返回类型。

属性列表有一些变体。如该声明所示，位置参数的类型在前，变量名在后——变量名实际上是可选的，并且不会与实际代码中的名称进行核对。关键字参数的顺序不同：名称、冒号，然后是类型。因此 `def lookup: (word: String) -> Array[String]` 表示 `word` 是一个关键字参数。关键字参数会与实际的 Ruby 方法签名进行核对。

可选参数用 `?` 前缀表示，所以 `def lookup: (?String)` 是一个带有可选位置参数的方法，但如果指定了该参数，则不能为 nil。两种可选可以组合：`def lookup: (?String?)` 是一个接受既可选又可为 nil 值的参数的方法。

在讨论更复杂的 RBS 语法之前，让我们看看如何使用 RBS。

### 使用 RBS

费心创建了这些类型注解后，我们能用它们做什么呢？嗯，有两个答案：

*   有一些命令行工具可以对你的 Ruby 代码进行静态分析。例如，基于 RBS 文件，工具可能会发现代码与类型信息不匹配的情况，这表明可能存在潜在的 bug。

*   根据你使用的编辑器或开发环境，该工具可能能够使用 RBS 文件在你输入时提供提示或实时错误分析。RubyMine 对 RBS 文件提供了显著的支持。

Ruby 解释器也可以使用 RBS 信息来优化代码生成，不过这方面的工作似乎还有更多有待完成。

你可能需要 `gem install rbs` 才能使用 RBS 命令行工具。

RBS 提供了自己的命令行工具。这些通常是概念验证工具。`rbs list` 工具会给你列出应用程序使用的类和模块。`rbs ancestors` 和 `rbs methods` 工具都接受一个类名，并提供 RBS 所知的关于该类的祖先或方法的信息：

| ​  | ​$ ​​**rbs**​​ ​​**ancestors**​​ ​​**String**​ |

| ​  | ::String |

| ​  | ::Comparable |

| ​  | ::Object |

| ​  | ::Kernel |

| ​  | ::BasicObject |

而 `rbs method` 调用接受一个类和一个方法名，并提供 RBS 所知的关于该方法的信息：

| ​  | rbs method String gsub |

| ​  | ​::String#​​**gsub**​ |

| ​  | defined_in: ::String |

| ​  | implementation: ::String |

| ​  | accessibility: public |

| ​  | types: |

| ​  | (::Regexp &#124; ::string pattern, ::string replacement) -> ::String |

| ​  | &#124; (::Regexp &#124; ::string pattern, ::Hash[::String, ::String] hash) -> ::String |

| ​  | &#124; (::Regexp &#124; ::string pattern) { (::String match) -> ::_ToS } -> ::String |

| ​  | &#124; (::Regexp &#124; ::string pattern) -> ::Enumerator[::String, self] |

还有其他未记录的 RBS 命令，它们可能要么不打算使用，要么尚未完成。

整个 Ruby 标准库都有 RBS 文件，因此你可以获取该库中任何方法的类型信息。

Ruby 还提供了一个名为 `TypeProf` 的工具，可以帮助你生成 RBS 文件。要使用此工具，首先在你正在开发的应用程序的 gemfile 中添加 `gem "typeprof"`，然后运行 `bundle install`。

`TypeProf` 接受一个 Ruby 文件（应该是你的 gem 或应用程序的顶层文件），并可选地接受一个 RBS 文件，然后它会输出一个 RBS 文件。以下是在没有现有 RBS 文件的情况下为我们的 gem 运行 `TypeProf` 的结果：

| ​  | ​$ ​​**typeprof**​​ ​​**lib/aaagmnr.rb**​ |

| ​  | ​*# TypeProf 0.21.3*​ |

| ​  |  |

| ​  | ​*# Classes*​ |

| ​  | module Aaagmnr |

| ​  | VERSION: String |

| ​  |  |

| ​  | class Finder |

| ​  | @signatures: Hash[String, Array[String]] |

| ​  |  |

| ​  | def self.from_file: (untyped file_name) -> Finder |

| ​  | def initialize: (Array[String] dictionary_words) -> void |

| ​  | def lookup: (untyped word) -> Array[String]? |

| ​  | def signature_of: (String word) -> String |

| ​  | end |

| ​  |  |

| ​  | class Options |

| ​  | DEFAULT_DICTIONARY: String |

| ​  |  |

| ​  | attr_reader dictionary: String? |

| ​  | attr_reader words_to_find: untyped |

| ​  | def initialize: (untyped argv) -> void |

| ​  |  |

| ​  | private |

| ​  | def parse: (untyped argv) -> bot |

| ​  | end |

| ​  |  |

| ​  | class Runner |

| ​  | @options: bot |

| ​  |  |

| ​  | def initialize: (untyped argv) -> void |

| ​  | def run: -> untyped |

| ​  | end |

| ​  |  |

| ​  | class Error < StandardError |

| ​  | end |

| ​  | end |

这与我们手动创建的 RBS 文件类似，但有一些变化：

*   我们忘记了一些常量，比如 `DEFAULT_DICTIONARY` 和 `Error`。





在很多情况下，TypeProf 无法确定类型并会放入 `untyped`。我们知道 `Finder#lookup` 接受一个字符串并返回一个字符串数组，但 TypeProf 返回 `def lookup: (untyped word) -> Array[String]?`，这意味着它无法推断参数的类型，并且它还假设 `nil` 是一个潜在的输出（从代码来看，这是正确的——如果查找的单词不在字典中，该方法可以返回 `nil`）。

因此，你从 TypeProf 得到的是我们已知但 TypeProf 无法弄清楚的代码信息，以及 TypeProf 能弄清楚但我们开发者不一定看到的信息的混合。这使得 TypeProf 成为开始使用 RBS 的有用方式，但不一定是最终目标。

作为从命令行运行 TypeProf 的替代方案，Visual Studio Code 的一个实验性插件（[`marketplace.visualstudio.com/items?itemName=mame.ruby-typeprof`](https://marketplace.visualstudio.com/items?itemName=mame.ruby-typeprof)）会在你编写代码时生成方法类型签名。

为了生成这些类型签名，TypeProf 会执行你的 Ruby 代码……某种程度上。文档使用的短语是“抽象地执行”，这意味着它会遍历代码路径，知道变量的类型但不知道它们的值。

换句话说，TypeProf 通过代码跟踪类型信息，使用变量赋值和它对方法调用的了解。

例如，将以下代码通过 TypeProf 运行：

```ruby
def approximate_word_count(sentence)
  sentence.split(/\W+/).size
end

approximate_word_count("This is a sample word count")
```

TypeProf 将从字面量赋值中推断 `sentence` 是一个字符串，然后它将遍历方法中已知的类型签名。`split` 方法接受一个字符串并返回一个字符串数组，`size` 方法接受一个数组并返回一个整数。因此 TypeProf 推断 `approximate_word_count` 接受一个字符串参数并返回一个整数。

TypeProf 有一些局限性。如果代码中没有方法调用或赋值，那么 TypeProf 可用的信息有限，只会提供有限且可能过于笼统的结果。元编程通常会使 TypeProf 困惑，尤其是在加载时许多数据未知的情况下。例如，TypeProf 可能能够处理已知数组上的 `define_method`，但使用参数为变量的 `send` 会使其困惑。

TypeProf 仍在积极开发中。可以在 [`github.com/ruby/typeprof/blob/master/doc/doc.md`](https://github.com/ruby/typeprof/blob/master/doc/doc.md) 找到最新的变更描述。

### 高级 RBS 语法

RBS 语法在大多数情况下，在方法名、参数名和属性名后使用 `: CLASS`，并使用 `-> CLASS` 语法表示方法的返回值。在某些情况下，这不足以捕获 Ruby 程序的复杂性。你需要了解一些额外的语法。我们无法在这里涵盖所有细节，而且 Ruby 语法可能会改变。因此，请务必查看当前文档 [`github.com/ruby/rbs/blob/master/docs/syntax.md`](https://github.com/ruby/rbs/blob/master/docs/syntax.md)。

通常，对象的类型是其类名，但也有一些特殊情况。你可以在类内部使用 `self` 反射地引用接收者的类型，使用 `singleton` 引用类的单例对象。类本身可以通过 `class` 访问，类的实例可以通过 `instance` 访问。

有时过程或方法用作返回值或参数。语法是 `^(ARGLIST) -> RETURN_TYPE`，例如：

```ruby
def apply_a_function: (^(String, Integer) -> String) -> String
```

在这种情况下，`apply_a_function` 的参数是一个接受字符串和整数参数并返回字符串的函数。

你可以使用 `alias` 为现有名称或模式赋予新名称，因此你可以简化前面的代码如下：

```ruby
alias func ^(String, Integer) -> String
def apply_a_function: (func) -> String
```

在某些情况下，你可能有一个变量是多种类型。例如，我们有时编写接受指向数据库中对象的 ID 或对象本身的方法。RBS 允许你使用 `|` 字符创建联合类型，即一种类型或另一种类型。因此，接受 ID 或对象的方法可能具有签名 `def name: (Integer | User) -> String`。

任何 Ruby 字面量（包括 `nil`）都可以用作 RBS 类型，例如在你希望将变量限制为单个值的罕见示例中。这很少见，但你可以用它来构建联合类型，例如内置类型 `bool`，它定义为 `true | false`。在 Ruby 中，任何对象都有真值，而不仅仅是布尔字面量。在 RBS 中，如果你想标记你接受一个任意对象来使用其真值，RBS 提供了 `boolish` 类型，例如 `def name: (use_full: boolish) -> String`。

因为任何 Ruby 对象都可以有真值，所以任何 Ruby 对象都可以是 `boolish` 类型，它更像是给开发者的标记，表示该值仅用于其真值。RBS 还有其他几种定义方式来引用可以是任何类型的值。通常，如果你想指定一个对象已知具有任何类型，你使用 `top`，它是所有类型的超类型。如果你允许任何对象，但只是因为你对类型系统了解不多，你应该使用 `untyped` 而不是 `top`。如果你表示一个值不应该被使用，例如方法的返回值不重要，你应该使用 `void`。

你可以使用类似数组的语法指定固定长度数组每个元素的类型：`[String, String]`。类似地，你可以按键指定哈希的类型：`{name: String, age: Integer}`。请注意，Ruby 在运行时不强制执行这些；它们目前仅用于静态分析和开发时的提示。

对于方法，如果返回值是重载的，你可以使用联合语法一次定义方法的多个版本：

```ruby
def name: (Integer) -> String
       | (User) -> String
```

对于 Ruby 来说有些不寻常的是，RBS 允许你定义接口，这意味着可能由多个类实现的方法子集。按照惯例，接口名称以下划线开头：

```ruby
interface _Loggable
  def log: (?String) -> String
end
```

然后你可以将 `_Loggable` 用作 RBS 类型，它将假设底层对象没有其他信息，除了它定义了一个 `log` 方法。

```ruby
class LogManager
  def generate_log: (_Loggable) -> String
end
```

RBS 提供 `&` 运算符作为交集运算符，因此你可以定义多个接口的交集。

如果你使用过其他类型系统，如 TypeScript 或 Java，你可能熟悉泛型类型的概念。例如，在 Ruby 中，数组的工作方式无论它是字符串数组、数字数组还是任意用户对象数组都相同。对于许多目的，数组由哪种类型组成并不重要（例如，`size` 方法的行为无论什么类型都相同）。但对于其他目的，它确实重要（`find` 方法的行为相同，但返回值的类型是数组元素的类型）。

我们已经看到声明变量为 `Array[String]` 类型的语法，这是 RBS 泛型语法，它是一个具有 `String` 元素的泛型数组。

你可以声明自己的类具有泛型参数：

```ruby
class MyArray[T]
  def first () -> T
end

class Classroom
  attr_attribute *students: MyArray[Student]
end
```




`MyArray` 拥有一个泛型类型 `T`（按照跨语言惯例，泛型类型通常用单个大写字母表示），其第一个方法不接受任何参数，并返回一个类型为 `T` 的值，无论 `T` 最终是什么类型。

之后，我们可以利用该定义来声明 `Students` 是一个 `MyArray[Student]`，这意味着数组中的每个元素都是 `Student` 类型。

## 使用 Sorbet 进行 Ruby 类型检查

你可能已经注意到，虽然 RBS 是为应用程序添加类型提示的一种有趣方式，但其实际使用仍然相对较少。一个由 Stripe 团队管理的第三方工具 Sorbet 也提供了类型检查功能。目前，Sorbet 拥有更强大的分析工具。

与其他一些第三方工具一样，我们在此介绍 Sorbet 是因为你很有可能在实际项目中遇到它，但第三方工具通常变化很快，因此我们建议你访问 [`sorbet.org/docs`](https://sorbet.org/docs) 以获取关于 Sorbet 的完整信息。

Sorbet 与 RBS 的不同之处在于，类型注解通常直接写在 Ruby 文件中，尽管也支持外部文件格式。这些类型注解是普通的 Ruby 代码，类型分析工具会解析它们以检查代码。Sorbet 既可以进行静态分析，也可以在运行时进行类型检查。

### 安装 Sorbet

要设置 Sorbet，我们将从一个全新的 `Aaagmnr` gem 副本开始。第一步是在我们的 `Gemfile` 中添加几个 gem：

[sorbet/aaagmnr/Gemfile](http://media.pragprog.com/titles/ruby5/code/sorbet/aaagmnr/Gemfile)

```ruby
# frozen_string_literal: true

source "https://rubygems.org"

gemspec
gem "rake", "~> 13.0"
gem "rspec", "~> 3.0"
gem "standard", "~> 1.3"

gem "sorbet", group: :development
gem "sorbet-runtime"
gem "tapioca", require: false, group: :development
```

我们添加了 `sorbet` 和 `sorbet-runtime` gem，它们分别管理静态和运行时检查，以及 `tapioca` gem，它管理 Sorbet 放置在 `.rbi` 文件中的外部类型信息。`sorbet` gem 提供了一个名为 `srb` 的运行时命令，我们稍后将用它进行类型检查。

要初始化 Sorbet，我们需要运行 `tapioca init`。这可能需要一些时间，并且会产生大量输出：

```
$ bundle exec tapioca init
```

这应该会生成一个名为 `sorbet` 的文件夹。它包含一个顶层的 `sorbet/config` 文件，一个名为 `rbi` 的子目录（其中包含项目中所有 gem 的 RBI 类型定义），以及一个名为 `tapioca` 的子目录（其中包含 `tapioca` 工具的配置和设置）。

下一步是运行静态类型检查分析，命令是 `bundle exec srb tc`。理论上，由于我们尚未添加任何类型检查，这应该会通过，但实践中，如果我们做了任何 Sorbet 不喜欢的事情，它就会在这里被标记出来。这可能包括对常量或包含模块的动态引用，这些会使静态分析变得困难。

让我们看看结果如何：

```
bundle exec srb tc
No errors! Great job.
```

这很令人鼓舞，也证明了 `Aaagmnr` gem 相对简单。

现在让我们添加类型检查。

### 添加类型检查

Sorbet 中的类型检查写在 Ruby 文件中，嗯，说它们是用普通 Ruby 编写的可能不太准确，但 Sorbet 类型检查是以有效的 Ruby 语法作为 Ruby 方法调用编写的。它们确实需要一点时间来适应。

以下是添加了 Sorbet 注解的 `Finder` 类：

[sorbet/aaagmnr/lib/aaagmnr/finder.rb](http://media.pragprog.com/titles/ruby5/code/sorbet/aaagmnr/lib/aaagmnr/finder.rb)

```ruby
# typed: true

require "sorbet-runtime"

module Aaagmnr
  class Finder
    extend T::Sig

    sig { params(file_name: String).returns(Aaagmnr::Finder) }
    def self.from_file(file_name)
      new(File.readlines(file_name))
    end

    sig { params(dictionary_words: T::Array[String]).void }
    def initialize(dictionary_words)
      @signatures = T.let({}, T::Hash[String, T::Array[String]])
      dictionary_words.each do |line|
        word = line.chomp
        signature = signature_of(word)
        (@signatures[signature] ||= []) << word
      end
    end

    sig { params(word: String).returns(T.nilable(T::Array[String])) }
    def lookup(word)
      signature = signature_of(word)
      @signatures[signature]
    end

    sig { params(word: String).returns(String) }
    def signature_of(word)
      word.unpack("c*").sort.pack("c*")
    end
  end
end
```

这里有很多内容需要查看，但值得强调的是，其基本思想与 RBS 相同——我们试图明确表示方法参数、返回值和类属性的类型。

文件本身以两段样板代码开头：魔法注释 `# typed: true`，它告诉 Sorbet 关注此文件；然后 `Finder` 类有 `extend T::Sig`，它将 Sorbet 的类型签名方法引入类中。

每个单独的方法通过在方法前添加对 `sig` 的调用来指定其类型签名。`sig` 方法由 Sorbet 提供，它接受一个代码块。在该代码块内，你可以选择性地指定方法的参数，并且必须指定方法的返回值。

参数通过 `params` 方法指定。`params` 方法接受关键字参数，其键是实际方法每个参数的名称，其值是方法的类型。

例如，`from_file` 方法的 `sig` 调用是 `sig { params(file_name: String).returns(Aaagmnr::Finder) }`。`params(file_name: String)` 部分表示该方法有一个名为 `file_name` 的参数，其预期类型是 `String`。就 Sorbet 而言，`params` 方法具有相同的结构——参数名和类型——无论实际方法中的参数是位置参数还是关键字参数，以及参数是必需的还是可选的。（Sorbet 可以从 Ruby 代码中推断参数是否可选。）

一个需要注意的地方是，splat 和 double-splat 类型是用结果数据结构中单个元素的类型来注解的，而不是整个数据结构：

```ruby
sig { params(args: String, kwargs: String) }
def i_have_splats(*args, **kwargs)
end
```

在此代码片段中，`args` 的类型是 `String`，而不是字符串数组；`kwargs` 的类型也是 `String`，而不是一个具有符号键和字符串值的数组。Sorbet 可以从代码中推断出数据结构。

方法的返回值通过链式调用 `returns` 来处理。`returns` 的参数是方法返回的类型。如果方法的返回值不被使用，则调用 `void` 而不是 `returns`——在示例中，`initialize` 方法使用了 `void`。

Sorbet 可以从变量的初始赋值推断局部变量的类型。对于常量以及初始赋值信息不足的情况，Sorbet 希望你将属性或常量初始赋值的右侧替换为对 Sorbet 方法 `T.let` 的调用。你可以在 `initialize` 方法中看到一个例子：`@signatures = T.let({}, T::Hash[String, T::Array[String]])`。`T.let` 方法接受两个参数：第一个是被赋值的实际值，第二个是变量未来的类型。在这种情况下，仅赋值一个空哈希不足以告诉 Sorbet 该哈希实际上具有字符串键和字符串值数组。




Sorbet 将 `attr_reader` 和 `attr_writer` 视为任何其他方法，因此它们需要有 `sig` 注解。对于同时定义了读取器和写入器的 `attr_accessor`，`sig` 注解应针对读取器，Sorbet 会推断写入器。

类型值通常只是 Ruby 类型名称，但有几个例外。如你在此文件中所见，数组和哈希通过 Sorbet 的 `T` 模块中定义的类型进行特殊处理。数组指定为 `T::Array[TYPE]`，哈希为 `T::Hash[KEY TYPE, VALUE TYPE]`。还有一个特殊的 `T::Boolean` 用于 `true` 或 `false` 值。

如果你想指定一个值可以是 `nil`，就像 `lookup` 的返回值那样，那么你需要将该值包装在 `T.nilable` 调用中。联合类型使用 `T.any` 指定，例如 `T.any(String, Integer)`。

Sorbet 类型系统还有更多内容；完整文档请参见 [`sorbet.org/docs`](https://sorbet.org/docs)。

### 使用 Sorbet

Sorbet 支持静态类型检查和运行时类型检查。静态检查来自命令行：

```
$ bundle exec srb tc FILES
```

通常你会想运行整个项目，可以这样做：

```
$ srb tc .
```

```
No errors! Great job.
```

在第一次运行时，缺少了 `T.nilable`，Sorbet 肯定注意到了。输出包含如下错误：`aaagmnr/lib/aaagmnr/finder.rb:25: Expected T::Array[String] but found T.nilable(T::Array[String])` 和 `aaagmnr/lib/aaagmnr/runner.rb:20: This code is unreachable`。

或者，你可以列出一个或多个特定路径（`tc` 后的 `.rb` 或 `.rbi` 文件）来限制检查范围，或者使用 `--ignore=PATTERN` 标志将特定文件排除在外。`--autocorrect` 选项会提供有限的自动更正功能。Sorbet 生成的默认 `sorbet/config` 文件包含 `--dir=.` 选项。

Sorbet 还会在运行时检查代码，我们可以通过进入 gem 的控制台并尝试向运行器传递一个非字符串数组来验证这一点：

```
$ bin/console
```

```
irb(main):001:0> Aaagmnr::Runner.new(3)
```

```
/Users/noel/.rbenv/versions/3.1.2/lib/ruby/gems/3.1.0/gems/sorbet-runtime-0.5.10346/
lib/types/configuration.rb:296:in `call_validation_error_handler_default': \
Parameter 'argv':
Expected type T::Array[String], got type Integer with value 3 (TypeError)
```

这里 Sorbet 告诉我们，如果我们向 `Runner` 传递一个 `3` 而不是字符串数组，就违反了运行器的类型签名。这里的优势，至少在理论上，是错误能尽早被检测到，甚至在调用可能触发不同错误的某些消息之前。如果没有类型检查，在某个时候我们会尝试对期望字符串的 `Integer` 进行某些操作。在这种情况下，让代码执行到那一步不会造成损害，但在复杂系统中，不让代码超出必要范围是有一定优势的。Sorbet 的运行时检查还能捕获静态类型检查器难以分析的动态方法调用。

## 下一步

老实说，我们对 Ruby 中的类型有点矛盾。我们喜欢其潜在的性能优势，工具支持也很有前景。使用类型进行明确表达肯定有沟通上的好处。但我们担心 Ruby 的一些动态能力和灵活性正在被静态类型所取代，对于那些为了这种灵活性而选择 Ruby 的开发者来说，这可能是一个艰难的权衡。

其中一些沟通上的好处也可以通过文档来实现。在下一章中，我们将讨论 `RDoc`，这是 Ruby 官方的文档解决方案，以及 `YARD`，一个常用的第三方扩展。

版权所有 © 2024, The Pragmatic Bookshelf。

# 第 19 章

## 编写 Ruby 文档

文档是跨团队沟通的关键部分。代码注释有助于分享开发者的意图，或者可以解释代码中可能仅从阅读代码无法明确的约束。仅仅在代码中添加注释是不够的；能够将这些注释发布到网上，并使其可被编辑器或命令行工具（如 `ri` 或 `irb`）使用也很有用。

Ruby 生态系统中用于将代码注释转换为外部文档的两个工具是：`RDoc` 和 `YARD`。Ruby 自带 `RDoc`，Ruby 本身使用它来记录内置的 Ruby 类和模块。那些喜欢更正式、基于标签方案的人可能想看看 `YARD` ([`yardoc.org`](http://yardoc.org))。我们将在本章中介绍两者。由于 `YARD` 基本上是 `RDoc` 的超集，我们将先介绍 `RDoc`，然后再讨论 `YARD` 的扩展。

### 使用 RDoc 编写文档

`RDoc` 做两项工作。它的第一项工作是分析源文件。当然是 Ruby 文件，但它也会分析 C 文件和 Markdown 文件。在这些文件中，`RDoc` 寻找要记录的信息。它的第二项工作是将这些信息转换成可读的内容——通常是 HTML 或 Ruby 的 `ri` 文档格式。

让我们看一个例子。

[rdoc/example/counter.rb](http://media.pragprog.com/titles/ruby5/code/rdoc/example/counter.rb)

```ruby
class Counter
  attr_reader :counter

  def initialize(initial_value = 0)
    @counter = initial_value
  end

  def inc
    @counter += 1
  end
end
```

进入该目录并运行 `rdoc` 将创建一个完整的 `doc` 目录，其中包含 HTML 文件。

以下是其中一个文件的样子：

![images/rdoc/counter.png](img/counter.png)

尽管源代码不包含内部文档，`RDoc` 仍设法从中提取了有趣的信息。屏幕顶部有三个窗格，显示了我们有文档的文件、类和方法。对于 `Counter` 类，`RDoc` 向我们展示了属性和方法（包括方法签名）。如果我们点击一个方法签名，`RDoc` 会弹出一个包含相应方法源代码的窗口。

如果我们的源代码包含注释，`RDoc` 可以利用它们来丰富其生成的文档。

例如，以下源代码：

[rdoc/example_with_comments/counter.rb](http://media.pragprog.com/titles/ruby5/code/rdoc/example_with_comments/counter.rb)

```ruby
# Implements a simple accumulator, whose
# value is accessed via the attribute
# _counter_. Calling the method Counter#inc
# increments this value.
class Counter
  # The current value of the count
  attr_reader :counter

  # create a new Counter with the given
  # initial value
  def initialize(initial_value = 0)
    @counter = initial_value
  end

  # increment the current value of the count
  def inc
    @counter += 1
  end
end
```

这会产生一个类似的 `RDoc` 页面。

![images/rdoc/counter_with_comments.png](img/counter_with_comments.png)

注意每个元素之前的注释现在如何出现在 `RDoc` 输出中，并被重新格式化为 HTML。不太明显的是，`RDoc` 在我们的注释中检测到了超链接机会。在类级别的注释中，对 `Counter#inc` 的引用是指向方法描述的超链接，而在新方法的注释中，对 `Counter` 类的引用则链接回类文档。这是 `RDoc` 设计的一个关键特性。`RDoc` 不是在 Ruby 源文件中强行插入，而是在生成输出时试图变得聪明。

`RDoc` 也可用于生成可被 `ri` 命令行实用程序读取的文档。例如，如果我们要求 `RDoc` 将上一个示例中的代码记录为 `ri` 格式（使用 `$ rdoc -r .`），我们可以从命令行访问文档：




### RDoc 文档编写指南

## RDoc 简介

RDoc 是一个用于生成 Ruby 代码文档的工具。它会解析 Ruby 源文件，提取主要元素（如类、模块、方法、属性等），并生成格式化的文档。

### 示例：Counter 类

```
$ ri Counter

= Counter < Object

(from /Users/noel/.local/share/rdoc)
------------------------------------------------------------------------
Implements a simple accumulator, whose value is accessed via the
attribute counter. Calling the method Counter#inc
increments this value.
------------------------------------------------------------------------
= Class methods:

new

= Instance methods:

counter, inc

= Attributes:

attr_reader counter
```

文档甚至会被 `irb` 识别，如图所示。

![images/rdoc/counter_irb.png](img/counter_irb.png)

Ruby 发行版使用这种方式记录内置类和模块。你可以在 [`docs.ruby-lang.org/en/master`](https://docs.ruby-lang.org/en/master) 看到这些文档。

## 为 Ruby 代码添加 RDoc

RDoc 解析 Ruby 源文件以提取主要元素（如类、模块、方法、属性等）。你可以通过在文件中元素前添加注释块来关联额外的文档。

RDoc 的设计目标之一是让源代码看起来完全自然。在大多数情况下，你不需要在代码中使用任何特殊标记就能让 RDoc 生成美观的文档。例如，注释块可以相当自然地编写：

```ruby
# Calculate the minimal-cost path though the graph using Debrinkski's algorithm,
# with optimized inverse pruning of isolated leaf nodes.
def calculate_path
  . . .
end
```

你也可以使用 Ruby 的块注释，将文档包含在 `=begin...=end` 块中。如果使用这种方式（通常不这样做），`=begin` 行必须用 `rdoc` 标记来区分该块与其他文档样式：

```ruby
=begin rdoc
Calculate the minimal-cost path though the graph using Debrinkski's algorithm,
with optimized inverse pruning of isolated leaf nodes.
=end
def calculate_path
  . . .
end
```

在文档注释中，共享左边距的行构成段落。缩进超过此边距的文本将被格式化为原样文本。

非原样文本可以被标记。要设置单个单词为斜体、粗体或等宽字体，可以分别使用 `_word_`、`*word*` 和 `+word+`。如果要对多个单词或包含非单词字符的文本进行此操作，可以使用 `<em>multiple words</em>`、`<b>more words</b>` 和 `<tt>yet more words</tt>`。在行内标记前加反斜杠会阻止其被解释。

如果 RDoc 发现以 `#--` 开头的注释行，它会停止处理注释。这可用于将外部注释与内部注释分开，或阻止注释与方法、类、属性或模块关联。可以通过以 `#++` 开头的行重新启用文档记录：

```ruby
# Extract the age and calculate the
# date of birth.
#--
# FIXME: fails if the birthday falls on February 29th, or if the person
# was born before epoch and the installed Ruby doesn't support negative time_t
#++
# The DOB is returned as a Time object.
#--
# But should probably change to use Date.

def get_dob(person)
  ...
end
```

### 超链接

类名、源文件名以及任何包含下划线或以井号开头的方法名会自动从注释文本超链接到其描述。

此外，以 `http:`、`mailto:`、`ftp:` 和 `www:` 开头的超链接会被识别。引用外部图像文件的 HTTP URL 会被转换为内联 `img` 标签。以 `link:` 开头的超链接假定引用相对于 `--op` 目录（输出文件存储位置）的本地文件。

超链接也可以采用 `label[url]` 的形式，其中 `label` 用于显示文本，`url` 用作目标。如果标签包含多个单词，请用花括号将其括起来：`{two words}[url]`。

### 列表

列表以缩进段落的形式输入，遵循以下规则：

*   使用星号 (`*`) 或连字符 (`-`) 表示项目符号列表
*   数字后跟句点表示编号列表
*   大写或小写字母后跟句点表示字母列表

例如，你可以使用以下方式生成类似前面文本的内容：

```ruby
# Lists are typed as indented paragraphs with
# * a * or - (for bullet lists),
# * a digit followed by a period for
# numbered lists,
# * an uppercase or lowercase letter followed
# by a period for alpha lists.
```

请注意，列表项中的后续行如何缩进以与元素第一行的文本对齐。

标签列表（有时称为描述列表）使用方括号输入标签：

```ruby
# [cat] Small domestic animal
# [+cat+] Command to copy standard input
# to standard output
```

标签列表也可以通过在标签后放置双冒号来生成。这会将结果设置为表格形式，以便所有描述在输出中对齐：

```ruby
# cat:: Small domestic animal
# +cat+:: Command to copy standard input
# to standard output
```

对于这两种标签列表，如果正文文本与标签在同一行开始，则该文本的起始位置决定了其余正文的块缩进。文本也可以从标签后的行开始，从标签的起始位置缩进。如果标签较长，这通常更可取。以下两个都是有效的标签列表条目：

```ruby
# <tt>--output</tt> <i>name [, name]</i>::
# specify the name of one or more output files. If multiple
# files are present, the first is used as the index.
#
# <tt>--quiet:</tt>:: do not output the names, sizes, byte counts,
# index areas, or bit ratios of units as
# they are processed.
```

### 标题

标题在以等号开头的行上输入。等号越多，标题级别越高：

```ruby
# = Level One Heading
# == Level Two Heading
# and so on...
```

规则（水平线）使用三个或更多连字符输入：

```ruby
# and so it goes...
# ----
# The next section...
```

### 文档修饰符

方法参数列表会被提取并与方法描述一起显示。如果方法调用 `yield`，则传递给 `yield` 的参数也会被显示。例如：

```ruby
def fred
  # ...
  yield line, address
```

这将被记录如下：

```
fred() { |line, address| ... }
```

你可以使用包含 `:yields: ...` 的注释来覆盖此行为，该注释与方法定义在同一行：

```ruby
def fred # :yields: index, position
  # ...
  yield line, address
```

这将被记录如下：

```
fred() { |index, position| ... }
```

`:yields:` 是文档修饰符的一个例子。它们出现在它们所修饰的文档元素的开始之后。其他修饰符包括：

`:nodoc: <all>`



不要在文档中包含此元素。对于类和模块，受影响类或模块内直接包含的方法、别名、常量和属性也将从文档中省略。但默认情况下，该类或模块内的模块和类会被记录文档。通过添加 `all` 修饰符可以关闭此功能。例如，在以下代码中，只有类 `SM::Input` 会被记录文档：

```ruby
module SM #:nodoc:
  class Input
  end
end

module Markup #:nodoc: all
  class Output
  end
end
```

`:doc:`

这会强制记录方法或属性的文档，即使它原本不会被记录。例如，如果你想包含某个特定私有方法的文档，这会很有用。

`:notnew:`

这仅适用于 `initialize` 实例方法。通常，RDoc 会假设 `#initialize` 的文档和参数实际上是为对应类的 `new` 方法准备的，因此它会为该类伪造一个 `new` 方法。`:notnew:` 修饰符会阻止此行为。请记住，`#initialize` 是受保护的，因此除非你使用 `-a` 命令行选项，否则你将看不到其文档。

### 其他指令

注释块可以包含其他指令：

`:call-seq:` 行...

在生成文档时，直到下一个空注释行的文本将用作调用序列（覆盖方法参数列表的解析）。即使一行以 `#` 开头，它也被视为空行。对于此指令，前导冒号是可选的。

`:include:` 文件名

这会在当前位置包含指定文件的内容。文件将在 `--include` 选项列出的目录中搜索，或默认在当前目录中搜索。文件内容将被调整，使其缩进与 `:include:` 指令开头的 `:` 相同。

`:title:` 文本

这会设置文档的标题。它等同于 `--title` 命令行参数。（命令行参数会覆盖源代码中的任何 `:title:` 指令。）

`:main:` 名称

这等同于 `--main` 命令行参数，设置此文档显示的初始页面。

`:stopdoc:` / `:startdoc:`

这会停止和开始向当前容器添加新的文档元素。例如，如果一个类有许多你不想记录文档的常量，可以在第一个常量前放置 `:stopdoc:`，在最后一个常量后放置 `:startdoc:`。如果在容器结束时未指定 `:startdoc:`，这将禁用整个类或模块的文档。

`:enddoc:`

这会在当前词法级别不再记录任何内容。

## 运行 RDoc

RDoc 可以从命令行运行，如下所示：

```
$ rdoc OPTIONS FILENAMES
```

输入 `rdoc --help` 可获取最新的选项摘要。

文件在生成任何输出之前会被解析，其包含的信息会被收集。这允许解析所有文件之间的交叉引用。如果名称是目录，则会遍历该目录。如果未指定名称，则会处理当前目录（及子目录）中的所有 Ruby 文件。

一个典型的用法可能是为 Ruby 源代码包（例如 RDoc 本身）生成文档：

```
$ rdoc
```

此命令为当前目录及其子目录中的文件生成 HTML 文档。这些文档将存储在以子目录 `doc/` 开头的文档树中。

RDoc 使用文件扩展名来确定如何处理每个文件。扩展名为 `rb` 和 `rbw` 的文件被视为 Ruby 源代码。扩展名为 `c`、`h` 或 `cpp` 的文件被解析为 C 文件。扩展名为 `md` 和 `markdown` 的文件被解析为 Markdown。名为 `ChangeLog` 的文件将被解析为变更日志。所有其他文件都被假定只包含标记（无论是否有前导 `#` 注释标记）。如果将目录名传递给 RDoc，它会递归扫描源文件。要将非源文件（如 `README`）包含在文档过程中，必须在命令行上明确给出它们的名称。

编写 Ruby 库时，你通常有一些实现公共接口的源文件，但大多数是内部文件，对文档读者没有兴趣。在这些情况下，请在项目的每个目录中构建一个 `.document` 文件。如果 RDoc 进入包含 `.document` 文件的目录，它将仅处理该目录中名称与该文件中某行匹配的文件。文件中的每一行可以是文件名、目录名或通配符（文件系统“glob”模式）。例如，要包含所有名称以 `main` 开头的 Ruby 文件以及文件 `constants.rb`，你可以使用包含以下内容的 `.document` 文件：

```
main*.rb
constants.rb
```

一些项目标准要求在顶层 `README` 文件中提供文档。你可能会发现用 RDoc 格式编写此文件，然后使用 `:include:` 指令将 `README` 合并到主类的文档中会很方便。

RDoc 有许多用于控制输出生成和样式的命令行选项，你可能几乎不会用到，使用命令 `rdoc --help` 获取完整说明。

### 使用 RDoc 为 ri 创建文档

RDoc 也用于创建稍后将使用 `ri` 或 `irb` 内联文档显示的文档。

当你运行 `ri` 时，它默认在三个位置查找文档：

*   系统文档目录，其中包含随 Ruby 分发的文档，由 Ruby 安装过程创建

*   站点目录，其中包含本地添加的站点范围文档

*   用户文档目录，存储在用户自己的主目录下

你可以使用 `ri --list-doc-dirs` 找到这三个目录。

你可以使用 RDoc 的 `--op` 选项覆盖目录位置，然后使用 `ri` 的 `--doc-dir` 选项。

要将文档添加到 `ri`，你需要告诉 RDoc 使用哪个输出目录。对于你自己的使用，使用 `--ri` 选项更容易，它会将文档安装到 `~/.rdoc`：

```
$ rdoc --ri file1.rb file2.rb
```

如果你想安装站点范围的文档，请使用 `--ri-site` 选项：

```
$ rdoc --ri-site file1.rb file2.rb
```

`--ri-system` 选项通常仅用于安装 Ruby 内置类和标准库的文档。你可以从 Ruby 源代码分发版（而不是从已安装的库本身）重新生成此文档：

```
$ cd ruby source base/lib
$ rdoc --ri-system
```

## 使用 YARD 记录文档

YARD ([`yardoc.org`](http://yardoc.org)) 是 RDoc 的扩展，它使用标签允许你向注释添加元数据。然后它使用元数据创建更有趣的文档。

> **又一个旁注**
>
> 虽然 YARD 声称是 “Yay! A Ruby Documentation Tool” 的缩写，但它很可能是指以 YA 开头表示 “yet another” 的长期开源传统。我们认为第一个这样的工具是 Yacc 解析器生成器（代表 "Yet Another Compiler Compiler"），但也有 YAML（最初是 "Yet Another Markup Language"，现在被定义为 "YAML Ain’t Markup Language"，这是另一个递归缩写的开源传统），一些快速的互联网搜索揭示了 YaST、YAF、YAPM、YAPP，以及不知还有多少其他工具。

这是我们添加了一些 YARD 标签的最小反例：

[rdoc/example_with_yardoc/counter.rb](http://media.pragprog.com/titles/ruby5/code/rdoc/example_with_yardoc/counter.rb)

```ruby
# Implements a simple accumulator, whose
# value is accessed via the attribute
# _counter_. Calling the method Counter#inc
```



# 第三部分：Ruby 精髓

> Ruby 是一门精妙且灵活的面向对象语言，有效运用它意味着要探索反射、元编程以及其他相关概念。

# 第 20 章：Ruby 与 Web

如果你正在阅读本书，很可能打算在某种 Web 应用程序的背景下使用 Ruby。Ruby 被用作众多 Web 工具的语言，不仅包括 Ruby on Rails，^([[30]](#f_0148.xhtml_FOOTNOTE-30)) 还包括许多其他 Web 框架和第三方工具。

尽管 Ruby 生态系统中充满了 Web 工具，但其中大部分是第三方 gem，并非 Ruby 核心发行版的一部分。Ruby 核心确实提供了通用网关接口（CGI）的实现，这是最初的动态 Web 标准，但就我们撰写本书时的情况来看，你不太可能直接编写 CGI 脚本，因此本书不会花时间讨论 CGI 脚本。话虽如此，由于历史原因，许多 Ruby 的 Web 相关行为都包含在一个名为 `CGI` 的类中，因此我们将在全书中引用该类。

使用 Ruby 实现 Web 应用程序有许多选择，单个章节无法全面涵盖。相反，我们将介绍一些重点内容，并为你指向能够提供帮助的库和资源。具体来说，我们将重点关注以下内容：

*   Ruby 的 Web 工具——Ruby 标准库的一部分

*   ERB——最常用的第三方模板工具

*   Rack——一个第三方标准，涵盖了 Ruby Web 框架的所有通用行为

*   Sinatra——可能是功能强大的 Ruby Web 框架中最简单的一个

*   Wasm（Web Assembly）——一种在浏览器中运行 Ruby 的工具

## Ruby 的 Web 工具

Ruby 标准发行版包含一些核心工具，作为 `CGI` 类和 `CGI::Util` 模块的一部分。

### CGI 编码

处理 URL 和 HTML 代码时，必须小心引用某些字符。例如，斜杠字符（ `/` ）在 URL 中具有特殊含义，因此如果它不是路径名的一部分，则必须对其进行“转义”。也就是说，URL 查询部分中的任何 `/` 都会被转换为字符串 `%2F`，然后你必须将其转换回 `/` 才能使用它。空格和与号也是特殊字符。

为了处理这个问题，`CGI` 提供了 `escape` 和 `unescape` 方法：

```ruby
require "cgi"
puts CGI.escape("Nicholas Payton/Trumpet & Flugel Horn")
```

*输出：*

```
Nicholas+Payton%2FTrumpet+%26+Flugel+Horn
```

更常见的情况是，你可能需要转义 HTML 特殊字符：

```ruby
# [web/escape_01.rb](http://media.pragprog.com/titles/ruby5/code/web/escape_01.rb)
require "cgi"
puts CGI.escapeHTML("a < 100 && b > 200")
```

*输出：*

```
a &lt; 100 &amp;&amp; b &gt; 200
```

为了实现更精细的控制，你可以选择只转义字符串中的某些 HTML 元素：

```ruby
# [web/escape_02.rb](http://media.pragprog.com/titles/ruby5/code/web/escape_02.rb)
require "cgi"
puts CGI.escapeElement("<hr><a href='/mp3'>Click Here</a><br>", "A")
```

*输出：*

```
<hr>&lt;a href=&#39;/mp3&#39;&gt;Click Here&lt;/a&gt;<br>
```

这里，只有 `<a...>` 元素被转义；其他元素保持不变。每个方法都有一个 `unescape` 版本，用于恢复原始字符串：

```ruby
# [web/escape_03.rb](http://media.pragprog.com/titles/ruby5/code/web/escape_03.rb)
require "cgi"
puts CGI.unescapeHTML("a &lt; 100 &amp;&amp; b &gt; 200")
```

*输出：*

```
a < 100 && b > 200
```

### 使用 CGI 类处理 Cookie

Cookie 是一种让 Web 应用程序在用户机器上存储其状态的方式。尽管受到一些人的反对，Cookie 仍然是记住会话信息的一种便捷（尽管不可靠）方式。



Ruby 的 `CGI` 类会为你处理 cookie 的加载和保存，前提是你的工作环境是一个能接收 cookie 的 Web 框架。你可以通过 `cookies` 方法访问与当前请求关联的 cookie，也可以通过设置 `out` 的 `cookie` 参数来将 cookie 设置回浏览器，该参数可以引用单个 cookie 或一个 cookie 数组：

[web/cookies.rb](http://media.pragprog.com/titles/ruby5/code/web/cookies.rb)

```ruby
#!/usr/bin/ruby

require "cgi"

COOKIE_NAME = "chocolate chip"

cgi = CGI.new
values = cgi.cookies[COOKIE_NAME]
msg = if values.empty?
  "It looks as if you haven't visited recently"
else
  "You last visited #{values[0]}"
end

cookie = CGI::Cookie.new(COOKIE_NAME, Time.now.to_s)
cookie.expires = Time.now + 30 * 24 * 3600 # 30 days
cgi.out("cookie" => cookie) { msg }
```

### 使用 CGI 类生成 HTML

`CGI` 包含大量可用于创建 HTML 的方法——每个元素对应一个方法。要启用这些方法，你必须通过调用 `new` 并传入所需版本的 HTML 来创建一个 `CGI` 对象。在本例中，我们将使用 `html5`。

为了使元素嵌套更简单，这些方法将其内容作为代码块接收。代码块应返回一个 `String`，该字符串将用作元素的内容。

```ruby
require 'cgi'
cgi = CGI.new("html5")
cgi.out do
  cgi.html do
    cgi.head { cgi.title { "This Is a Test"} } +
    cgi.body do
      cgi.form do
        cgi.hr +
        cgi.h1 { "A Form: " } +
        cgi.textarea("get_text") +
        cgi.br +
        cgi.submit
      end
    end
  end
end
```

尽管这种方法很有趣，但生成 HTML 的过程相当繁琐，在实践中可能并不常用。大多数人直接编写 HTML，并使用模板系统或像 Rails 这样的应用框架。遗憾的是，我们在此没有篇幅讨论 Rails——请查看在线文档 [`rubyonrails.org`](http://rubyonrails.org)——因此让我们来看看模板。

## 使用 ERB 进行模板化

模板系统允许你将应用程序的表示层和逻辑层分离。

到目前为止，我们已经了解了如何使用 Ruby 创建 HTML 输出，但我们可以换个角度思考：实际上我们可以将 Ruby 嵌入到 HTML 文档中。嵌入式 Ruby（或 ERB）库包含在 Ruby 的标准发行版中。

将 Ruby 嵌入 HTML 是一个强大的概念——它为我们提供了等同于 PHP 等脚本工具的功能，同时拥有 Ruby 的全部能力。

### 使用 ERB

ERB 是一个过滤器。输入文本会原样传递，但有以下例外：

| 表达式 | 描述 |
| --- | --- |
| `<% ruby code %>` | 执行分隔符之间的 Ruby 代码。任何结果值都不会发送到输出。 |
| `<%= ruby expression %>` | 计算 Ruby 表达式，并将表达式的结果值放入输出中。 |
| `<%# ruby code %>` | 忽略分隔符之间的 Ruby 代码（对测试很有用）。 |
| `% line of ruby code` | 以百分号开头的行被假定只包含 Ruby 代码。 |

你可以从命令行运行 ERB：

```
erb <options> <document>
```

如果省略 `document`，ERB 将从标准输入读取。ERB 的命令行选项列在下表中：

| 选项 | 描述 |
| --- | --- |
| `-d` | 将 `$DEBUG` 设置为 `true` |
| `-E ext[:int]` | 设置默认的外部/内部编码 |
| `-n` | 显示生成的 Ruby 脚本（带行号） |
| `-r library` | 加载指定的库 |
| `-P` | 不对以 `%` 开头的行进行 erb 处理 |
| `-S level` | 设置安全级别 |
| `-T mode` | 设置修剪模式 |
| `-U` | 将默认编码设置为 UTF-8 |
| `-v` | 启用详细模式 |
| `-x` | 显示生成的 Ruby 脚本 |

让我们看一些简单的例子。我们将在以下输入上运行 ERB 可执行文件：

[web/f1.erb](http://media.pragprog.com/titles/ruby5/code/web/f1.erb)

```
<% 99.downto(96) do |number| %>
<%= number %> bottles of beer...
<% end %>
```

以百分号开头的行只是执行给定的 Ruby 代码。在本例中，这是一个循环，用于迭代它们之间的行。中间行的序列 `<%= number %>` 计算 `number` 的值并将结果插入到输出中：

```
$ erb f1.erb

99 bottles of beer...

98 bottles of beer...

97 bottles of beer...

96 bottles of beer...
```

ERB 的工作原理是将其输入重写为 Ruby 脚本，然后执行该脚本。你可以使用 `-n` 或 `-x` 选项查看 ERB 生成的 Ruby 代码——此处的输出为了间距稍作编辑：

```
$ erb -x f1.erb
#coding:UTF-8
_erbout = +''; 99.downto(96) do |number| ;
_erbout.<< "\n".freeze;
_erbout.<< " ".freeze;
_erbout.<<(( number ).to_s);
_erbout.<< " bottles of beer...\n".freeze;
end;
_erbout.<< "\n".freeze;
_erbout
```

注意 ERB 如何构建一个字符串 `_erbout`，其中包含模板中的静态字符串和执行表达式的结果（在本例中是 `number` 的值）。

### 在你的代码中嵌入 ERB

到目前为止，我们已经看到 ERB 作为命令行过滤器运行。但最常见的用法是作为你自己代码中的库。许多 Ruby Web 框架会自动使用 ERB 模板进行输出。

[web/erb.rb](http://media.pragprog.com/titles/ruby5/code/web/erb.rb)

```ruby
require "erb"

source = <<~SOURCE
  <% (min..max).each do |number| %>
  The number is <%= number %>
  <% end %>
SOURCE

erb = ERB.new(source)

min = 4
max = 6
puts erb.result(binding)
```

*输出：*

```
The number is 4

The number is 5

The number is 6
```

注意我们如何在 ERB 模板中使用局部变量。这之所以可行，是因为我们将当前的 `binding` 传递给了 `result` 方法。ERB 可以使用这个 `binding`，使得模板看起来像是在调用代码的上下文中被求值的。使用 binding 有时会很麻烦，特别是当你想限制模板可用的值时。ERB 还提供了 `result_with_hash`，顾名思义，它接受一个哈希参数，在模板内，变量名被解析为哈希的键。

请注意，在 ERB 的默认版本中，你不能使用 `-%>` 技巧来抑制空行。（这就是为什么在前面的例子中输出有额外的空行。）你可以通过向 `ERB.new` 传递 `trim_mode:` 关键字参数来指定 ERB 处理空白的方式。

以下是 `trim_mode` 可以取的值：

*   `%` — 允许你将以 `%` 开头的行作为 Ruby 代码处理。

*   `>` — 以 `%>` 结尾的行不会在结果中添加换行符。

*   `<>` — 与上面相同，但适用于以 `<%` 开头并以 `%>` 结尾的行。

*   `-` — 以 `-%>` 结尾的空行将被省略。（这是 Rails 中使用的设置。）

ERB 附带了优秀的文档。^([[31]](#f_0148.xhtml_FOOTNOTE-31))

### 发送 JSON



网络工具使用 JSON 格式发送响应也相当常见。Ruby 的 JSON 库可通过 `require "json"` 引入，并提供 `JSON.generate(object)` 方法，将 Ruby 对象转换为 JSON 表示。许多 Ruby 类也定义了 `to_json` 方法。此外，还有许多第三方库可用于处理更复杂的 JSON 序列化模式。

有关管理 JSON 的 Ruby 库的更多详情，请参阅 JSON。

## 向 Web 提供 Ruby 代码

Ruby 常被用作 Web 应用程序的后端。在这种模式下，向 Web 服务器发出请求，服务器执行 Ruby 代码。Ruby 代码返回 HTML（通常是），然后作为响应发送回 Web 浏览器。

虽然你可以自己用纯 Ruby 编写所有这些，但没有必要做所有这些工作。Ruby 生态系统拥有多个 Web 服务器，包括 Puma、^([[32]](#f_0148.xhtml_FOOTNOTE-32)) Unicorn、^([[33]](#f_0148.xhtml_FOOTNOTE-33)) Thin、^([[34]](#f_0148.xhtml_FOOTNOTE-34)) 和 Falcon。^([[35]](#f_0148.xhtml_FOOTNOTE-35)) 你还可以使用多个 Web 框架，包括 Ruby on Rails、^([[36]](#f_0148.xhtml_FOOTNOTE-36)) Sinatra、^([[37]](#f_0148.xhtml_FOOTNOTE-37)) Roda、^([[38]](#f_0148.xhtml_FOOTNOTE-38)) 和 Hanami。^([[39]](#f_0148.xhtml_FOOTNOTE-39))

你可能会看着这个不完整的 Web 服务器和框架列表，认为这两组之间的兼容性可能是一场噩梦，需要不断根据你使用的服务器调整框架代码，反之亦然。事实上，这并非噩梦，甚至可以编写一次行为并在多个 Web 服务器之间共享。这种兼容性之所以不是问题，是因为有一个名为 Rack 的库。^([[40]](#f_0148.xhtml_FOOTNOTE-40))

### Rack 与 Web 服务器

Rack 是 Web 服务器与 Web 应用程序框架之间关系的最小接口。想象一下，你正在编写一个希望与应用程序框架协同工作的 Web 服务器。无论两个工具的内部结构细节如何，服务器与框架之间的某些后勤细节都是存在的。

用户请求以文本形式到达，其结构由 HTTP 规范定义。Web 服务器的工作是将该文本转换为 Ruby 对象并传递给框架。框架的工作是获取该对象，对其进行处理，并将 Ruby 对象返回给 Web 服务器，服务器再将其转换回 HTTP 文本或数据发送给浏览器。

Rack 提供了以下内容：

*   通过用户请求进入 Web 服务器的环境数据的标准结构——具体来说，是一个具有预定义键集的哈希。

*   从框架返回到 Web 服务器的响应数据的标准结构。响应是一个包含三个元素的数组：返回状态、头部和主体。

*   两者之间接口的机制。一个 Rack 应用是一个方法或代码块，它以环境作为输入，并返回响应作为输出。Rack 提供了 `run` 方法，该方法接受 Rack 应用，向它们发送环境，并返回结果。

Rack 还提供了一种将 Rack 应用程序链接在一起的结构。例如，你可能有一系列小型 Rack 应用程序，其中一个负责身份验证，另一个清理输入，还有一个处理图像尺寸调整。Rack 使得创建这些中间件应用程序的管道变得容易，从而可以将它们集成到任何 Ruby Web 框架中。

以下是 Rack 实际运行的最小示例（rack-tion？）：

[web/rack_01/config.ru](http://media.pragprog.com/titles/ruby5/code/web/rack_01/config.ru)

```ruby
require "bundler/inline"

gemfile do
  source "https://rubygems.org"
  gem "rack"
  gem "rackup"
end

run do |env|
  [200, {"content-type" => "text/plain"}, ["Welcome to Rack"]]
end
```

这是一个 Rack 配置文件，通常称为“rackup 文件”。这个特定的 rackup 文件做了两件事。

首先，它使用 Bundler 的内联函数（参见单文件项目）来确保安装了 `rack` 和 `rackup` 这两个 gem。`rack` gem 管理大部分 Rack 功能。`rackup` 是用于提供使用 Rack 定义的应用程序的默认命令行应用程序。

其次，它创建了一个 Rack 应用并使用 Rack 命令 `run` 运行它。

要使其工作，请在包含代码的目录中运行以下命令：

```bash
$ bundle install
$ rackup
[2022-09-25 10:04:10] INFO WEBrick 1.7.0
[2022-09-25 10:04:10] INFO ruby 3.2.2 (2023-03-30) [arm64-darwin23]
[2022-09-25 10:04:10] INFO WEBrick::HTTPServer#start: pid=31252 port=9292
```

这启动了一个名为 `WEBrick` 的 Web 服务器，它在端口 9292 上提供服务，你可以通过进入浏览器并访问 `http://localhost:9292` 来确认。你将收到“Welcome to Rack”作为响应。

> **Rack 版本**
> 如果你熟悉 Rack，这个示例可能看起来有点奇怪。此示例使用 Rack 3.0，在撰写本文时相对较新。`rackup` gem 是从 Rack 3.0 中提取出来的，部分原因是 `WEBrick` 现在是一个独立的项目，不再是标准 Ruby 发行版的一部分。此外，`run` 方法接受代码块参数是 3.0 中的新功能。

这表明它有效，但 Rack 在做什么？

`run` 方法是 Rack 的一部分。通常，在 rackup 文件中定义的 Rack 应用程序会有一个 `run` 方法（尽管，正如我们将看到的，如果每个 `run` 方法匹配不同的 URL 路径，你可以指定多个 `run` 方法）。`run` 方法接受一个代码块或任何可以响应 `call` 方法的 Ruby 对象作为其参数。因为 lambda 和 Proc 都定义了 `call`，所以它们中的任何一个都可以作为 `run` 的参数。

以下是我们使用 stabby lambda 的应用示例：

```ruby
run -> (env) { [200, {"content-type" => "text/plain"}, ["Welcome to Rack"]] }
```

以下是使用自定义对象的应用示例：

```ruby
class SmallRackApp
  def call(env)
    [200, {"content-type" => "text/plain"}, ["Welcome to Rack"]]
  end
end

run SmallRackApp.new
```

在所有这些情况下，可调用对象接受一个参数——环境——并返回一个三元素数组作为响应。环境和响应的结构都由 Rack 规范定义。^([[41]](#f_0148.xhtml_FOOTNOTE-41))

环境是一个普通的 Ruby 哈希。因为哈希对象是可变的，Rack 应用可以修改它，通常是添加新的键。环境必须包含几个特定的键，即使有时这些键为空。

这些键包括请求的 URL，它被拆分为 `SERVER_NAME`、`SCRIPT_NAME`、`PATH_INFO`、`QUERY_STRING` 和 `SERVER_PORT` 键。请求的 HTTP 动词在 `REQUEST_METHOD` 键中。任何 HTTP 请求头都放在以 `HTTP_` 开头的相应键中。Rack 将请求使用 HTTP 还是 HTTPS 的信息放在 `rack.url_scheme` 键中，并在 `rack.input` 添加原始输入流，在 `rack.errors` 添加错误流。

响应是一个未冻结的三元素数组，由以下部分组成：

*   HTTP 状态，必须是大于或等于 100 的整数。

*   作为响应一部分发送的头部，是一个未冻结的哈希。此哈希中以 `rack.` 开头的键不会发送回客户端浏览器。

*   响应的主体。最常见的是，主体是一个字符串数组。

响应的主体元素可能更复杂。主体可以是任何响应 `each` 方法并产生一系列字符串的 Ruby 可枚举对象，而不仅仅是一个数组。



较少见的情况是，响应体可以作为流式内容返回，而非一次性全部返回。在这种情况下，响应体是`Proc`或任何响应`call`方法的对象，且`call`方法的返回值应表现得像一个 I/O 流，从流中读取时会返回数据。

当这些 Rack 应用程序能够相互链接时，其功能变得更加强大，允许一个应用程序对另一个应用程序的环境或响应进行操作。这被称为 Rack 中间件。虽然中间件使用相同的环境和响应对象，但其结构更为清晰。

以下是一个示例：

[web/rack_02/config.ru](http://media.pragprog.com/titles/ruby5/code/web/rack_02/config.ru)

```ruby
require "bundler/inline"

gemfile do
  source "https://rubygems.org"
  gem "rack"
  gem "rackup"
end

class PrefixingMiddleware
  def initialize(app)
    @app = app
  end

  def call(env)
    status, headers, body = @app.call(env)
    new_body = ["<h2>This is a prefix</h2>"] + body
    [status, headers, new_body]
  end
end

class PostfixingMiddleware
  def initialize(app)
    @app = app
  end

  def call(env)
    status, headers, body = @app.call(env)
    new_body = body + ["<h2>This is a postfix</h2>"]
    [status, headers, new_body]
  end
end

class RackApplication
  def call(env)
    [
      200,
      {"content-type" => "text/html"},
      ["<h1>Welcome to Rack</h1>"]
    ]
  end
end

use PrefixingMiddleware
use PostfixingMiddleware
run RackApplication.new
```

这个 Rack 应用程序由三个更小的应用程序构建而成：`PrefixingMiddleware`、`PostfixingMiddleware`和`RackApplication`。在我们之前的示例中使用了`run`命令，而这个示例则为每个中间件类使用了一次`use`命令。`use`命令接受中间件类的名称作为参数，这与`run`方法不同，后者接受一个 Rack 应用程序的实例作为其参数。

当你使用`rackup`执行此文件时，会发生以下事情：

*   Rack 将传递给`run`的实例作为第一个应用程序。

*   然后从最底部的`use`调用开始向上处理，Rack 为每个中间件类创建一个实例，并将前一个实例作为参数传递给它。在我们的例子中，首先使用`RackApplication`实例作为参数创建一个`PostfixingMiddleware`实例，然后使用该前一个实例作为参数创建一个`PrefixingMiddleware`实例。

*   此时，我们拥有一个 Rack 应用程序链，其中每个应用程序都知道链中下一个元素的身份。我们通过调用链中最顶层元素的`call`方法来触发整个链。作为良好的 Rack 公民，每个中间件应用程序都应在其`app`参数上调用`call`方法。通过这种方式，每个 Rack 应用程序都会被调用。

让我们通过示例 Rack 应用程序来追踪这个过程。我们从`run RackApplication.new`开始，这给了我们一个`RackApplication`实例。然后代码向上一行到`use PostfixingMiddleware`，它创建一个`PostfixingMiddleware`实例，并将已创建的`RackApplication`实例传递给它。我们重复这个过程向上进行，创建一个`PrefixingMiddleware`实例，它与`PostfixingMiddleware`实例建立了关联。

现在我们拥有了一整条符合 Rack 标准并响应`call`的对象链，我们调用链末尾对象的`call`方法，因此我们的`PrefixingMiddleware`实例直接从 Web 请求接收`env`环境。在该`call`方法中发生的第一件事是`status, headers, body = @app.call(env)`——这意味着我们立即调用链中的下一个应用程序，即`PostfixingMiddleware`。在`PostfixingMiddleware#call`方法中发生的第一件事是相同的`status, headers, body = @app.call(env)`，这将我们带到最底层的 Rack 应用程序，它响应`call`并返回三元素数组`[200, {"content-type" => "text/html"}, ["<h1>Welcome to Rack</h1>"]]`。

此时，我们沿着链向上回溯。该返回值被`PostfixingMiddleware`中的`call`方法提取，它立即获取这三个值，在响应体后附加一些文本，并返回一个包含新响应体的新三元素数组。该返回值又依次被`PrefixingMiddleware`提取，它获取这些值，在新响应体前添加一些文本，并返回新的三元素数组，这就是`call`的最终结果。

而且，如果你对此文件运行`rackup`，然后访问`http://localhost:9292`，你将在浏览器中看到所有三行文本，并且它们被正确格式化为 HTML。

尽管我们的 Rack 中间件类都做着类似的事情——获取前一个`call`并调整响应体文本——但 Rack 中间件可以做更多的事情。你可以完全自由地调整环境、状态、响应头和响应体。你可以完全忽略其他中间件的工作，并将响应更改为`["Never gonna give you up"]`。更有用的是，你可以向环境中添加 API 令牌，执行日志记录等外部服务，或者以某种方式过滤响应体。这里蕴含着强大的能力。

尽管我们一直在使用`rackup`，但 Rack 应用程序可以与各种兼容的 Ruby Web 服务器一起工作。要使用流行的 Puma 服务器，可以这样做：

```bash
$ gem install puma
$ puma
```

Puma 默认会在当前目录中查找`config.ru`文件并运行它。

每个主要的 Ruby Web 框架都被构建为一个 Rack 应用程序，可以通过 Rack 的`run`触发。你的中间件不仅可以与任何 Web 服务器一起运行，还可以集成到任何 Web 框架中。任何可以通过 Rack 中间件解决的问题都可以应用于任何兼容的框架。

### Sinatra 与 Web 框架

虽然 Rack 功能强大，但它也有些底层，使用它编写更复杂的 Web 交互会比较复杂。对于更复杂的 Web 应用程序，Ruby 有许多不同的 Web 框架。最流行的是 Ruby on Rails，它提供了 Web 功能以及数据库连接，以及构建功能齐全的 Web 应用程序所需的一切。

Rails 很棒，但学习起来也很多。在本书中，我们将展示一个更简单的框架，称为 Sinatra^([[42]](#f_0148.xhtml_FOOTNOTE-42))，这是在 Ruby 中快速启动和运行基本 Web 应用程序的最快方法之一。

这是一个最小的 Sinatra 文件：

[web/sinatra_01/sinatra.rb](http://media.pragprog.com/titles/ruby5/code/web/sinatra_01/sinatra.rb)

```ruby
require "bundler/inline"

gemfile do
  source "https://rubygems.org"
  gem "sinatra", require: false
  gem "thin"
end

require "sinatra"

get "/" do
  "<h1>Fly me to the moon!</h1>"
end
```

要启动 Web 服务器，你只需像运行普通 Ruby 程序一样运行此文件。

```bash
$ ruby sinatra.rb
== Sinatra (v3.1.0) has taken the stage on 4567
for development with backup from Thin
2022-10-15 08:48:20 -0500 Thin web server (v1.8.2 codename Infinite Smoothie)
2022-10-15 08:48:20 -0500 Maximum connections set to 1024
2022-10-15 08:48:20 -0500 Listening on localhost:4567, CTRL+C to stop
```

之后，将 Web 浏览器指向`http://localhost:4567`，你将看到一个网页，其中显示“Fly me to the moon”，正如代码末尾所指定的那样。



这是如何工作的？从逻辑上讲，这个示例的前大约十行代码使用了 `bundler/inline` 来将 gem 作为脚本的一部分进行安装，这对于简单的 Sinatra 脚本来说是一个有用的技巧。我们同时引入了 Sinatra 本身和 Thin Web 服务器；当它运行时，如果 Thin 可用，Sinatra 会自动使用它。（你可以使用其他服务器，但你需要为此创建一个 rackup 文件。）由于 Sinatra 决定何时运行的方式，我们需要显式地使用 `require "sinatra"`，这意味着我们需要 Bundler 不要 require Sinatra，因此 gemfile 部分中 Sinatra 对应的行需要包含 `require: false`。

实际的 Web 服务部分是最后三行。通常，一个 Sinatra 应用程序是一组路由的集合。一个路由由一个 HTTP 动词、一个路径、一些可选选项和一个代码块组成。HTTP 动词、路径和选项告诉 Sinatra 如何将请求匹配到路由，而代码块告诉 Sinatra 当请求匹配到路由时如何响应。

在这个例子中，我们定义了一个路由，HTTP 动词是 `GET`，它匹配根路径 `/`，并且没有其他选项。代码块的返回值是字符串 `"<h1>Fly me to the moon!</h1>"`。因此，如果我们访问根路由，就会得到这个响应。访问该服务器内的任何其他 URL 都会触发 404 错误页面，因为 Sinatra 没有匹配该 URL 的路由。

正如你可能想象的那样，你可以在此基础上构建更高级的逻辑。完整的描述可以在 [`sinatrarb.com/intro.html`](https://sinatrarb.com/intro.html) 找到，但我们将在这里介绍一些最重要的部分。

我们可以从代码块的返回值开始。在我们的例子中，它是一个普通字符串。对于更复杂的输出，你可能需要使用 ERB 或其他模板语言。在 Sinatra 中，你可以使用 `erb` 方法来做到这一点：

[web/sinatra_01/sinatra_with_erb.rb](http://media.pragprog.com/titles/ruby5/code/web/sinatra_01/sinatra_with_erb.rb)

```ruby
get "/" do
  erb(:root)
end
```

`erb` 的第一个参数是一个符号，它匹配一个文件名，默认情况下该文件位于 `views` 子目录中。因此，前面的代码片段将渲染 `views/root.erb` 中的 ERB 模板。不太常见的是，第一个参数可以是一个字符串，在这种情况下，该字符串本身应该是一个 ERB 模板，并按原样渲染。

在模板名称之后，你可以将键/值对作为选项传递给 `erb`。默认情况下，ERB 模板可以访问在路由中设置的实例变量，但如果你希望局部变量可见，可以通过 `locals:` 选项来设置它们。你还可以通过 `layout:` 选项设置一个布局。布局是一个 ERB 模板，其中某处包含对 `<%= yield %>` 的调用，此时路由的实际模板将被插入。`erb` 的一些其他选项可以在官方文档中找到，同时还有一系列其他模板工具，它们通过各自类似的辅助方法得到支持。

`erb` 方法也返回一个字符串。你也可以返回一个响应 `each` 方法并返回一系列字符串的对象，在这种情况下，你是在向浏览器流式传输输出。你还可以返回一个完整的 Rack 响应，即整个三元素数组，或者你可以返回一个整数，这被假定为一个 HTTP 状态码，其响应体为空。

路由选择器可以变得更灵活和复杂。你可以匹配 `delete`、`get`、`link`、`options`、`patch`、`post`、`put` 和 `unlink`。默认情况下，你不能将多个 HTTP 动词连接到同一个路由，尽管有一些解决方法，包括一个名为 `sinatra/multi_route` 的扩展。

在路由名称中，你可以包含参数或通配符。参数可以在一个名为 `params` 的哈希中使用，也可以作为参数传递给与路由关联的代码块。

[web/sinatra_01/sinatra_with_param.rb](http://media.pragprog.com/titles/ruby5/code/web/sinatra_01/sinatra_with_param.rb)

```ruby
get "/user/:username" do |block_un|
  [
    "<p>Hello, #{params["username"]}</p>",
    "<p>#{block_un} has the same value</p>"
  ]
end
```

对此路由的请求可能类似于 `http://webhost.com/user/noelrap`，生成的输出将是 `<p>Hello, noelrap</p><p>noelrap has the same value</p>`。代码块按位置顺序接收来自 URL 的所有参数，而不是作为哈希——我们怀疑使用哈希通常更具可读性和灵活性。在这个例子中，我们还利用了 Sinatra 返回一个响应 `each` 的对象（一个数组）的能力，以及它返回一系列字符串的能力。我们比在代码块中将字符串连接在一起更喜欢这种方式。

参数按照它们在 URL 中的顺序传递给代码块，代码块参数可以任意命名，但 `params` 哈希将获取路径描述中使用的名称。如果参数名称以问号结尾，例如 `:username?`，则该参数是可选的。Sinatra 将尾部斜杠视为完整元素，因此 `user` 和 `user/` 是不同的字符串，但你可以使用问号使尾部斜杠可选，例如 `user/?`。

你还可以包含一个 `*`，它将匹配路径中的任意数量的段，未命名的变量将是一个代码块参数或可通过 `params["splat"]` 访问。

如果多个路由匹配请求，则采用第一个定义并匹配的路由。你可以使用 `pass`，它告诉 Sinatra 移动到下一个匹配的路由。

路径匹配器的第一个参数可以是正则表达式而不是字符串，在这种情况下，任何匹配该正则表达式的路径字符串都会触发路由。如果你使用括号捕获正则表达式的部分，则捕获组可作为代码块的参数或 `params["captures"]` 使用，因此我们的带变量的路由示例可以写成：

[web/sinatra_01/sinatra_with_regex.rb](http://media.pragprog.com/titles/ruby5/code/web/sinatra_01/sinatra_with_regex.rb)

```ruby
get %r{/user/(\w+)} do |capture|
  [
    "<p>Hello, #{params["captures"].first}</p>",
    "<p>#{capture} has the same value</p>"
  ]
end
```

注意使用 `%r` 表示正则表达式字面量，因为要匹配的字符串包含斜杠。

在字符串或正则表达式之后，你还可以向路由定义传递一些可选的关键字参数。这些关键字参数充当请求必须满足才能触发路由的条件。其中最有用的可能是 `provides:`，它与 `Accept` 头进行比较，根据浏览器期望的媒体类型来匹配路由。

我们到目前为止看到的 Sinatra 代码非常强大，因为它非常简短，但当你构建更复杂的 Sinatra 脚本时，你可能希望超越顶层脚本并添加一些类或模块化。

Sinatra 允许你导入一个 `sinatra/base` 模块，该模块为你提供了一个 `Sinatra::Application` 类，你可以在其中使用相同的 Sinatra DSL，如下所示：

[web/sinatra_01/sinatra_class.rb](http://media.pragprog.com/titles/ruby5/code/web/sinatra_01/sinatra_class.rb)

```ruby
require "sinatra/base"

class SinatraApp < Sinatra::Application
  get "/" do
    "<h1>Fly me to the moon!</h1>"
  end
end
```

还有一个 `Sinatra::Base`，它设置的默认值较少，允许你对 Sinatra 设置有更多控制。

一旦 Sinatra 代码被设置为一个类，它就不会作为脚本运行。你有几种方法让它运行，其中之一是使用 Rack。我们可以在 `config.ru` rackup 文件中运行该文件，就像运行另一个 Rack 应用一样：

[web/sinatra_01/config.ru](http://media.pragprog.com/titles/ruby5/code/web/sinatra_01/config.ru)

```ruby
require_relative "./sinatra_class"
run SinatraApp
```



现在我们有了多个文件，已将所有 gem 依赖项从内联代码移至 `Gemfile` 中：

[web/sinatra_01/Gemfile](http://media.pragprog.com/titles/ruby5/code/web/sinatra_01/Gemfile)

```ruby
source "https://rubygems.org"

gem "rack", "~> 2.2"
gem "puma"
gem "sinatra", "> 3.0"
```

Sinatra 目前不支持 Rack 3.0，因此我们使用 `Gemfile` 来确保安装最新的 2.2.x 版本的 Rack。

此时，我们可以运行 `bundle install`，Puma gem 将被安装。然后，在命令行中运行 `puma`，Puma 会找到 `config.ru` 文件并运行 Sinatra 应用。将浏览器指向 `http://localhost:9292` 即可看到应用正常运行。

Sinatra 还有更多功能，请访问 [`sinatrarb.com`](https://sinatrarb.com) 获取更多信息。如果 Sinatra 不能满足你的需求，许多其他 Ruby Web 框架或许可以。

## 通过 Web Assembly 在浏览器中运行 Ruby

Web Assembly（Wasm）是一种在 Web 浏览器中运行的虚拟机运行时引擎，允许任何符合 Wasm 规范的编程语言在该浏览器中用作脚本语言。

Ruby 3.2 新增了对 Wasm 作为编译目标的支持。你可以在 [`github.com/ruby/ruby/blob/master/wasm/README.md`](https://github.com/ruby/ruby/blob/master/wasm/README.md) 查看创建自己的 Wasm 构建的完整说明，但在大多数情况下，你可能会通过 Node Package Manager（NPM）将 Wasm 构建作为模块引入，或者在网页中指向 Wasm 构建的源地址。

因此，你可以在 HTML 文件中这样做：

[web/wasm.html](http://media.pragprog.com/titles/ruby5/code/web/wasm.html)

```html
<html>
<script
  src="https://cdn.jsdelivr.net/npm/ruby-head-wasm-wasi@0.5.0/dist/browser.script.iife.js"
></script>
<script type="text/ruby">
puts "Welcome To Ruby!"
</script>
</html>
```

第一个 script 标签从已知的 CDN 位置下载符合 Wasm 规范的 Ruby 构建。首次下载时这可能需要一些时间，因此在撰写本文时，它可能还不完全适合生产环境。第一个 script 标签将 Ruby 构建注册为 Ruby 脚本的解释器，因此后续的 `text/ruby` 脚本将由 Ruby 解释，其输出将发送到浏览器。

在这个例子中，后续脚本会向浏览器控制台打印 "Welcome to Ruby!"。

你可以做更复杂的事情：

[web/wasm_2.html](http://media.pragprog.com/titles/ruby5/code/web/wasm_2.html)

```html
<html>
<head>
<script
  src="https://cdn.jsdelivr.net/npm/ruby-head-wasm-wasi@0.5.0/dist/browser.script.iife.js"
></script>
<script type="text/ruby">
require "js"
document = JS.global[:document]
button = document.getElementById("button")
response = document.getElementById("response")
guess = document.getElementById("guess")
button.addEventListener("click") do |e|
  real_number = (1..10).to_a.sample
  result_text = "The number was #{real_number}. "
  if guess[:value].to_i == real_number
    result_text << "You were right!!"
  else
    result_text << "You were incorrect"
  end
  response[:innerText] = result_text
end
</script>
</head>
<body>
<p>Pick a number 1 through 10</p>
<input id="guess" />
<button id="button">Am I right?</button>
<div id="response"></div>
</body>
</html>
```

此脚本末尾的 HTML 包含一个按钮、一个文本字段和一个用于显示响应的占位符。在脚本中，我们 `require` 一个名为 `js` 的模块后，就可以通过 `JS.global[:document]` 访问 JavaScript 的 `document` 对象。从那里，我们可以使用 DOM 方法 `getElementById` 来获取 DOM 元素，并像访问哈希（而非属性）一样访问它们的值。我们甚至可以调用它们的方法，例如 `addEventListener`。

这一切最终实现了一个按钮，点击后会生成一个随机数并与文本字段中的值进行比较，如下所示：

![images/web/wasm.png](img/wasm.png)

你不必在 HTML 脚本中这样做。你可以直接获取 NPM 包并执行 Ruby 代码，但必须将 Ruby 代码作为字符串传递。目前这有点笨拙，但你可以在 [`github.com/ruby/ruby.wasm/blob/main/packages/npm-packages/ruby-wasm-wasi/example/index.node.js`](https://github.com/ruby/ruby.wasm/blob/main/packages/npm-packages/ruby-wasm-wasi/example/index.node.js) 看到一个示例。

这是一个非常新的项目，我们期待在此方面的编码体验能有进一步的发展。

## 下一步

我们已经介绍了 Ruby 与 Web 交互的多种方式。我们了解了 Ruby 自身的工具、用于 Web 服务器和应用框架交互的 Rack 框架，以及用于构建基本 Web 应用的 Sinatra 框架。接下来我们将探讨 Ruby 风格。

#### 脚注

[[30]](#f_0143.xhtml_FNPTR-30) [`www.rubyonrails.org`](http://www.rubyonrails.org)

[[31]](#f_0145.xhtml_FNPTR-31) [`docs.ruby-lang.org/en/master/ERB.html`](https://docs.ruby-lang.org/en/master/ERB.html)

[[32]](#f_0146.xhtml_FNPTR-32) [`puma.io`](https://puma.io)

[[33]](#f_0146.xhtml_FNPTR-33) [`yhbt.net/unicorn`](https://yhbt.net/unicorn)

[[34]](#f_0146.xhtml_FNPTR-34) [`github.com/macournoyer/thin`](https://github.com/macournoyer/thin)

[[35]](#f_0146.xhtml_FNPTR-35) [`github.com/socketry/falcon`](https://github.com/socketry/falcon)

[[36]](#f_0146.xhtml_FNPTR-36) [`rubyonrails.org`](https://rubyonrails.org)

[[37]](#f_0146.xhtml_FNPTR-37) [`sinatrarb.com`](https://sinatrarb.com)

[[38]](#f_0146.xhtml_FNPTR-38) [`github.com/jeremyevans/roda`](https://github.com/jeremyevans/roda)

[[39]](#f_0146.xhtml_FNPTR-39) [`hanamirb.org`](https://hanamirb.org)

[[40]](#f_0146.xhtml_FNPTR-40) [`github.com/rack/rack`](https://github.com/rack/rack)

[[41]](#f_0146.xhtml_FNPTR-41) [`github.com/rack/rack/blob/main/SPEC.rdoc`](https://github.com/rack/rack/blob/main/SPEC.rdoc)

[[42]](#f_0146.xhtml_FNPTR-42) [`sinatrarb.com`](https://sinatrarb.com)

版权所有 © 2024, The Pragmatic Bookshelf.

# 第 21 章：Ruby 风格

当你熟悉 Ruby 和 Ruby 社区时，你会看到对“Ruby 风格”或“地道 Ruby”的引用。这些术语指的是热爱 Ruby 的开发者倾向于编写 Ruby 代码的方式。Ruby 提供了广泛的允许语法和执行类似任务、与现有代码交互的不同方式。Ruby 是一种如此灵活的语言，以至于风格和社区实践标准对于保持不同项目间 Ruby 代码的可读性大有帮助。

Ruby 风格有两种不同的类型。第一种是基于语法的风格，它规定了你如何编写单行代码和小代码块，并且（在某种程度上）可以通过代码检查程序进行评估。在本章中，我们将讨论两个可以检查你的代码是否符合风格规则的工具：`RuboCop` 和 `Standard`。通常，这些工具可以自动重新格式化你的代码以符合风格指南。

第二种 Ruby 风格更为模糊，它涉及比单行代码更大的决策，并且更多地与如何将 Ruby 用作工具相关。我们将讨论如何利用 Ruby 的动态性和对动态类型（有时称为“鸭子类型”）的支持，作为使你的代码意图更清晰、并减少未来需要维护和更改的代码量的一种方式。




在本章讨论代码风格之前，重要的是要记住风格是主观的，几乎所有这些指南都取决于你和你的团队认为什么清晰易读。团队风格是那种一致性比完美更重要的场景——任何花在争论方括号放在哪里的时间都是浪费的时间。你要避免“自行车棚效应”——在琐碎的表面问题上花费过多时间，比如给自行车棚涂什么颜色，而不是项目的重要问题。我们会提供一些建议，但我们的总体建议是选择工具来支持一套共同的实践，然后将你的时间花在更大、更有趣的代码问题上。

## 书面 Ruby 风格

拥有书面编码风格的目标是使代码的意图和功能清晰且易于维护。当文件的物理布局与其逻辑布局匹配，并且结构以一致的方式呈现时，代码的读者更容易理解代码在做什么。

编程语言在代码实际如何布局在文件中方面往往提供灵活性。有些语言在安排其语法的物理布局方面更严格。例如，Python 以强制使用缩进来表示代码的逻辑块而闻名。Ruby，无论好坏，不是那样的。Ruby 为开发者提供了巨大的灵活性。

面对这种灵活性，各种常见的实践已经出现。在某些情况下，发现某种特定风格具有真正的清晰性或修改益处。在其他情况下，社区从同样好的选择中挑选，但坚持只选择一种选择的一致性本身就有其益处。

目前，两个最常用的 Ruby 风格指南可以在 [`rubystyle.guide`](https://rubystyle.guide) 找到，该指南由 Bozhidar Batsov 和维护 RuboCop 工具的团队维护，以及在 [`ruby-style-guide.shopify.dev`](https://ruby-style-guide.shopify.dev) 找到，这是由 Shopify 的 Ruby 开发者团队维护的略有不同的版本。

我们的意图不是对这些指南中的每个元素进行争论，但我们确实想提及一些最重要或最广泛观察到的特征。（你会注意到我们强调的特征与 Standard 工具使用的特征有很强的相关性。）

### 缩进和间距

Ruby 代码几乎无一例外地使用两个空格进行缩进——不是制表符，也不是四个空格：

```ruby
module Game
  class Team
    def initialize
    end
  end
end
```

我们可以继续讨论为什么这是最优的，但老实说，这在很大程度上是一个一致性的问题（并且在某种程度上，更喜欢更紧凑的代码）。

需要注意的是，在 Ruby 中有些东西不像在其他语言中那样缩进。例如，在 `case` 语句中，`when` 子句相对于 `case` 不缩进：

```ruby
case name
when :superman
  "Clark Kent"
when :batman
  "Bruce Wayne"
end
```

类似地，像 `rescue` 和 `ensure` 这样的异常关键字相对于它们所在的块不缩进：

```ruby
def a_sample_method(name)
  a_dangerous_call
rescue StandardError
  return "Oops"
ensure
  something_else
end
```

这种间距的理由是，如果你眯起眼睛看，`when` 和 `rescue` 不是下级块，不应该缩进。实际上，就像两个空格缩进一样，这种缺乏缩进往往使 Ruby 代码在屏幕上比其他语言的代码更紧凑。

如果你使用 `private` 作为关键字，通常它下面的方法不缩进，同样因为 `private` 是一个方法调用，不创建逻辑块：

```ruby
class Sample
  def public_method
  end

  private

  def private_method
  end
end
```

正如你在本书到目前为止的代码示例中看到的，Ruby 代码使用行尾来结束语句，所以你通常不在行尾使用分号。

Ruby 代码风格在运算符周围、等号周围和逗号后使用空格，但在方括号或圆括号内部不使用空格。例如：

```ruby
def do_some_things(x, y = "default")
  a = x + y
  b = [1, 2, 3]
end
```

这里有几个例外：

*   范围字面量通常没有空格，如 `1..10`。
*   当 `!` 用作否定运算符时，它没有空格，如 `!foo`。
*   `&.` 安全导航运算符没有空格，这样它在视觉上只是方法链的一部分，如 `user&.name&.first`。
*   指数运算符没有空格，如 `x**2`。
*   有理数和复数字面量标记没有空格，如 `3/5r`。

花括号有点更复杂。最常见的风格是在块字面量中在花括号内部放空格，但在哈希字面量或字符串插值中不放，因为间距提供了立即的视觉线索，表明花括号是包含一个块还是一个哈希：

```ruby
def sample
  data = {a: 1, b: 2}
  data.each { |key, value| p "#{key}/#{value}" }
end
```

也就是说，你会看到一些风格也在哈希字面量内部放空格。

至于块字面量，最常见的 Ruby 风格是使用花括号表示单行块，使用 `do/end` 表示多行块：

```ruby
def another_sample
  [1, 2, 3].map { |x| x**2 }
  [1, 2, 3].map do |x|
    print "working on #{x}"
    x**2
  end
end
```

还有另一个约定，与 Jim Weirich（Rake 的创建者）相关，其中花括号用于多行块，如果方法的返回值立即在方法链中使用，就像这样：

```ruby
def another_sample
  [1, 2, 3].map { |x|
    do_something_with(x)
  }.sort.first
end
```

在这个例子中，`map` 调用的结果直接传递给 `sort`，所以 Weirich 约定使用花括号，因为感觉 `end.sort.first` 看起来很奇怪。

通常，我们在方法和类定义之间放空行，很少在方法内部放。Ruby 方法往往很短，需要内部空间可能是一个迹象，表明该方法应该被拆分。

圆括号，特别是对于方法调用，也有几种流行的风格。最常见的风格是对所有方法调用使用圆括号，除非方法调用是以下之一：

*   像 `puts` 或 `p` 这样的内核方法，旨在看起来像命令。
*   作为类定义一部分调用的类方法，如 `include` 或 `private`。
*   在不使用圆括号的 Ruby 领域特定语言中使用，如 RSpec 的 `it` 或 `describe`。

无论如何，Ruby 中没有参数的方法调用不应该有空圆括号（除了 `super()` 与 `super` 含义不同的那一种情况）。

你有时可能会看到对“西雅图风格”Ruby 代码的引用，其中圆括号仅在需要解决歧义时才包含。

### 命名和调用

Ruby 中的局部变量、符号、方法名和文件名使用下划线分隔单词，如 `a_multi_word_name`。以大写字母开头的模块和类使用首字母大写来分隔单词，如 `AMultiWordName`。我们的偏好是在首字母大写的名称中将首字母缩写小写——如 `HttpReceiver`，而不是 `HTTPReceiver`——理由是更容易分隔单词，但这是一个人们意见肯定会有所不同的例子。





# 常量

常量通常使用全大写字母书写，并使用下划线分隔名称，例如 `A_MULTI_WORD_NAME`。

# 方法命名

Ruby 倾向于不为 getter、setter 和谓词方法添加前缀。getter 通常是属性的名称，setter 是属性名称加上 `=` 后缀，而谓词方法通常不以 `is` 或类似前缀开头。相反，Ruby 中的谓词方法以 `?` 结尾，例如 `empty?`。

方法名后的 `!` 后缀表示该方法是“危险的”。在 Ruby 术语中，这意味着该方法执行以下操作之一：

*   修改消息的接收者

*   抛出异常或错误

通常存在一个“安全”版本的相同方法，它不以 `!` 结尾，不会修改接收者或抛出异常。

# 方法调用和风格

Ruby 风格倾向于避免显式使用 `self` 作为方法的接收者，除非为了避免歧义（例如在赋值的左侧）。Ruby 风格也避免在方法最后一行显式且冗余地使用 `return`，因为返回值已经指定。仅在提前退出方法时显式使用 `return`。

单行方法调用应仅在方法体是单个表达式且没有副作用时使用。理想情况下，它也没有参数。以下是一个示例：

```ruby
def price_in_dollars = price_in_cents * 1.0 / 100.
```

此外，应在适当时使用 `attr_reader`、`attr_writer` 和 `attr_accessor`，而不是显式定义简单的 setter 和 getter。

### 并行赋值

Ruby 允许在多个左右参数之间进行并行赋值。通常，使用并行赋值执行以下操作之一：

*   交换值：`first, second = second, first`

*   捕获方法的多个返回值：`user, count = post.user_with_most_comments`

## 逻辑流程

Ruby 有许多不同的循环和条件流程构造，用于通过代码控制程序的逻辑流程。由于这些流程语句通常是最复杂的单个逻辑部分，因此使用一致的风格以保持清晰度对于保持代码的可读性和可维护性非常重要。以下是一些建议。

尽管 Ruby 有一个 `for` 关键字，但最好使用 `each` 来遍历枚举——因为 `for` 是根据 `each` 定义的，所以使用 `for` 不会提高速度，反而会降低清晰度。

在 `if` 和 `when` 语句中，仅在条件和结果位于同一行时使用 `then`。仅在行尾使用像 `foo if x.nil?` 这样的保护子句，如果子句很简单。如果子句很复杂，考虑将其分解为具有有意义名称的独立方法。

可以使用 `unless` 代替 `if !`，但请不要使用 `unless` 后跟 `else`，因为这往往会令人困惑。

`if` 和 `case` 语句会返回一个值，你应该利用这一点使代码更清晰，像这样：

```ruby
result = if a_thing
           x
         else
           y
         end
```

注意缩进（你也可以相对于行首缩进）。另外，请注意 Ruby 风格不会在 `if` 或 `while` 语句中的布尔条件周围加括号。

对于单行条件赋值，以下两种风格都是正确的：`result = if a_thing then x else y end` 和 `result = a_thing ? x : y`。它们各有其支持者。

关于相等性，Ruby 有几个不同的版本，但你几乎总是想要 `==`。它是根据对象的值而不是对象的标识进行比较的版本。

最后，避免在条件中使用赋值，例如 `if x = gets`（尽管本书中的一些示例为了简洁而这样做）。如果你这样做，最好在条件周围加上括号，像这样：`if (x = gets)`，以引起对不寻常代码的注意。

## 数据

创建数组或哈希时，最好使用字面语法 `[]` 或 `{}`，而不是 `Array.new` 或 `Hash.new`。如果适用，对于短字符串数组使用 `%w`，对于符号数组使用 `%i`。

通常，优先使用符号作为哈希键，或者至少使用其他不可变对象。当使用符号作为键时，你应该使用较新的 `{foo: bar}` 语法，而不是 `{:foo => :bar}`。（这是对我们自己品味的声明；我们个人喜欢哈希火箭的样子，但客观上，更多人发现较短的语法更容易。）

Ruby 有一些预先存在的方法，它们组合了迭代函数，例如 `flat_map` 和 `reverse_each`。这些方法通常比链接两个方法更快，因此你应该在适当时使用它们。

对于字符串，使用插值语法，而不是将字符串与部分内容连接起来，因此使用 `"#{last_name}, #{first_name}"` 而不是 `last_name + ", " + first_name`。我们倾向于在所有情况下使用双引号字符串，因为如果以后向字符串添加插值，这样更容易修改。双引号字符串并不比单引号字符串慢多少。如果字符串本身包含双引号，请使用 `%Q` 语法。对于长字符串，使用 heredocs，特别是 `<<~SQUIGGLE` 语法，它可以管理缩进。

类似地，对于包含 `/` 字符的正则表达式，使用 `%r`。考虑使用 `x` 作为复杂正则表达式的修饰符，以允许更具表现力的间距。在正则表达式字面上使用注释，指向 Rubular 或类似的地方，读者可以在那里尝试正则表达式。

Ruby 风格指南提供了许多其他建议；这只是一个完整风格指南可能包含的一部分。

## 使用 RuboCop

当你编写 Ruby 代码时，你通常不想考虑风格。你想做的是编写代码并解决问题。但通常发生的情况是，一旦你的团队审查你的代码，团队成员就开始对你的小风格选择吹毛求疵，有时甚至相互矛盾。这至少可以说与高昂的团队士气不相容。

RuboCop 应运而生。^([[43]](#f_0155.xhtml_FOOTNOTE-43)) RuboCop 是一个 linter，这意味着它会自动检查你的代码风格，然后标记差异或选择性地自动纠正它们。（“linter”这个名字来自第一个这样的程序 `lint`，由 Stephen C. Johnson 于 1978 年为 C 代码编写，并类比于 lint trap（捕获小问题的东西）而命名。）

RuboCop 高度可定制。它附带了数十个单独的风格规则，它称之为“cops”，此外还有一个插件系统来添加规则集，以及一个编写自己规则的机制。添加 RuboCop 后，理论上，你只需要在团队中进行一次讨论来设置 RuboCop 的偏好，然后让 RuboCop 处理风格检查，而不是在代码审查中不断争论。

RuboCop 的文档^([[44]](#f_0155.xhtml_FOOTNOTE-44)) 非常详尽。它包括每个单独规则的描述，以及通过和未通过每个规则的代码示例。

### RuboCop 入门

让我们看看如何开始在你的代码中使用 RuboCop。为了演示目的，我们将经历将 RuboCop 添加到我们第 15 章 ​*Ruby Gems*​ 中的 `Aaagmnr` gem 的过程。RuboCop 是一个 Ruby gem，因此你首先需要将其添加到 `Gemfile` 中，作为 `gem "rubocop"`。（如果你真的按照 `Aaagmnr` 的副本操作，请注意之前的版本安装了 Standard。在这里，为了演示，我们将其替换为 RuboCop。）

接下来，运行 `bundle install` 来安装 RuboCop gem 并启用一个名为 `rubocop` 的命令行程序，你可以从命令行运行它：

```bash
$ rubocop
Inspecting 14 files
CCCCCCCCCCCCCC

Offenses:

Gemfile:3:8: C: [Correctable] Style/StringLiterals:
                       Prefer single-quoted strings when you don't need
                       string interpolation or special symbols.
source "https://rubygems.org"
       ^^^^^^^^^^^^^^^^^^^^^^
<LOTS OF THOSE>
```





| ​  | 已检查 14 个文件，检测到 108 个违规行为，其中 102 个可自动修正 |

| ​  |  |

| ​  | 提示：根据检测到的 gem，以下 RuboCop 扩展库 |

| ​  | 可能会有所帮助： |

| ​  | * rubocop-rake (https://rubygems.org/gems/rubocop-rake) |

| ​  | * rubocop-rspec (https://rubygems.org/gems/rubocop-rspec) |

| ​  |  |

| ​  | 你可以通过在配置中添加以下内容来选择退出此消息 |

| ​  | （更多选项请参见 https://docs.rubocop.org/rubocop/extensions.html​*#extension-suggestions*​ |

| ​  | ）： |

| ​  | AllCops: |

| ​  | SuggestExtensions: false |

如果你使用的是本书附带的示例代码，只有在移除或重命名本章后面描述的配置文件 `.rubocop.yml` 和 `.rubocop_todo.yml` 后，你才会得到这些结果。此外，较新版本的 RuboCop 可能会改变此输出。

让我们来解析一下。RuboCop 首先告诉我们它找到了多少个 Ruby 文件进行检查——本例中是 14 个。然后它会给出一个运行进度条。如果这是一个实时视频而不是一本书，你会看到那些 C 一个接一个地出现。

| RuboCop 与编辑器 |

| --- |

| ![images/aside-icons/info.png](img/info.png) | 如果你使用的是集成开发环境（IDE）或代码编辑器，很可能有一个扩展会读取你的 RuboCop 配置，并在你输入时将 RuboCop 问题显示在编辑器中。你甚至可能能够直接在编辑器中自动修正，而无需运行命令行工具。（Standard 也是如此。） |

每个文件对应一个字符。如果文件没有问题，则用一个点表示。显然，我们每个文件都有问题，所以没有点。如果 RuboCop 确实标记了某些内容，则该文件由最严重的问题表示。每个单独的 cop 指定其自己的严重级别。以下是 RuboCop 的严重级别，按从最不严重到最严重的顺序排列：

*   `I` 用于“信息”。很少会报告“信息”级别的失败。通常，“信息”级别的失败不会被计为整个运行的失败。

*   `R` 用于“重构”，即“你可能想要重构的内容”。

*   `C` 用于“约定”，意味着这是一个风格问题，属于你团队约定的一部分，而不是可能对所有团队都客观存在的问题。名称不以 `Lint` 开头的 cop 默认为此严重级别。

*   `W` 用于“警告”，意味着文件是合法的 Ruby 代码，但存在你可能认为是“客观”问题的内容。缩进不平衡、存在歧义或类似情况。名称以 `Lint` 开头的 cop 默认为此严重级别。

*   `E` 用于“错误”，意味着文件不是合法的 Ruby 代码。

*   `F` 用于“致命错误”，意味着文件存在语法错误，导致无法解析。

文件之后是所有违规行为的列表。示例代码中有许多相同的违规行为；我们选择只显示其中一个。布局如下：

*   问题的位置，`Gemfile:3:8` 给出了文件名、行号和问题开始的字符位置。

*   问题的严重级别，本例中为 `C` 级别。

*   如果 RuboCop 可以自动修正该问题，它会用 `[Correctable]` 表示。

*   cop 的名称，本例中为 `Style/StringLiterals`，以及 cop 显示内容的描述。

*   带有问题文本下划线的代码行。

在所有违规行为列表之后是一行摘要：`已检查 14 个文件，检测到 108 个违规行为，其中 102 个可自动修正`。此外，RuboCop 还贴心地告诉我们，我们可以为 `rubocop-rake` 和 `rubocop-rspec` 安装插件。

违规行为真多。我们可以通过使用命令行中的不同格式化程序来了解情况：

```
rubocop --format offenses
14/14 files |=====| Time: 00:00:00

90 Style/StringLiterals
6 Style/FrozenStringLiteralComment
4 Style/WordArray
3 Style/Documentation
1 Gemspec/RequiredRubyVersion
1 Metrics/MethodLength
1 Style/AccessModifierDeclarations
1 Style/MutableConstant
1 Style/StringLiteralsInInterpolation
--
108 Total
```

这些问题中的大多数是因为 RuboCop 的默认设置出于某种原因更倾向于使用单引号字符串。其余大部分是 gem 作者与 RuboCop 默认设置之间的其他意见分歧。（老实说，`RequiredRubyVersion` 和 `MutableConstant` 这两个 cop 可能值得修复。）

总之，目前我们有几个选项可以仅通过命令行对 RuboCop 进行操作。与许多其他命令行程序一样，我们可以将目录名、文件名或文件名模式传递给 CLI，以将 RuboCop 限制在列出的文件中（例如 `rubocop lib`）。

我们可以自动修正所有可修正的 cop。这将把所有双引号字符串更改为单引号字符串，以及 RuboCop 目前正在抱怨的各种其他内容。

为此，我们将使用 `-a` 选项，`rubocop -a`，RuboCop 将对其识别的所有问题应用自动修正逻辑。在本例中，它会将所有双引号字符串替换为单引号字符串。我们现在不想这样做，但自动修正是一种快速修复许多简单 RuboCop 问题的方法。RuboCop 在选择自动修正的内容时通常很谨慎，大多数修正都很简单。但“谨慎”并不意味着“完美”，“大多数”并不意味着“全部”，因此当你进行自动修正时，你需要检查结果以确保新代码在功能上与旧代码等效。

另一方面，我们可能认为代码库太混乱，不想修复旧问题；我们只想从头开始，不产生新问题。RuboCop 允许我们创建一个现有问题的待办事项列表，这些列表在未来的运行中将被排除在标记之外：

```
$ rubocop --auto-gen-config
```

这将产生大量输出，最终它将创建一个最小的 `.rubocop.yml` 配置文件和一个 `.rubocop_todo.yml` 文件。`.rubocop_todo.yml` 是 RuboCop 配置的扩展。它列出了发现现有问题的文件，而我们目前不想修复这些问题。未来的 RuboCop 运行将忽略这些问题。运行自动配置后，我们得到：

```
$ rubocop
# 关于特定 cop 和我们的配置过于简化的大量输出

Inspecting 14 files
..............

14 files inspected, no offenses detected
```

需要明确的是，违规行为仍然存在，只是被待办事项文件抑制了。

### 配置 RuboCop

RuboCop 中的几乎所有内容都可以配置，进行这些更改的文件是 `.rubocop.yml`。这是一个示例配置，将 RuboCop 配置为更符合现有代码的风格。它移除了 RuboCop 在我们之前的代码示例中识别的大部分问题：

[ruby_style/aaagmnr/.rubocop.yml](http://media.pragprog.com/titles/ruby5/code/ruby_style/aaagmnr/.rubocop.yml)

```yaml
#inherit_from: .rubocop_todo.yml

AllCops:
  TargetRubyVersion: 3.3
  NewCops: enable
  SuggestExtensions: false
  Exclude:
    - "bin/**/*"

Metrics/MethodLength:
  Enabled: false

Style/AccessModifierDeclarations:
  EnforcedStyle: inline

Style/Documentation:
  Enabled: false

Style/FrozenStringLiteralComment:
  Enabled: false

Style/StringLiterals:
  EnforcedStyle: double_quotes

Style/StringLiteralsInInterpolation:
  EnforcedStyle: double_quotes

Style/WordArray:
  MinSize: 3
```




在顶部，我们注释掉了 `inherit_from: .rubocop_todo.yml` 这一行。该行是在上一节运行 `--auto-gen-config` 命令时生成的。通常，RuboCop 允许你从其他配置继承，以实现配置的模块化。如果我们想包含像 RuboCop 的 Rails 或 RSpec cops 这样的独立项目，我们会使用 `inherit_from:`。`inherit_from` 机制常用于组织指定一套通用标准，然后各个项目使用自己的配置来扩展或覆盖这些标准。

其下是一个使用 `AllCops` 名称设置默认值的部分。在这种情况下，我们告诉 RuboCop 将代码视为针对 Ruby 3.3 编写的，并排除 `bin` 目录中的任何文件。我们还明确选择启用新的 cops，并告诉 RuboCop 不要建议扩展，因为如果我们不这样做，每次运行命令时，RuboCop 都会在输出中抱怨这两件事。

单个 cops 的设置可以直接更改，正如这个配置所做的那样。我们不需要 RuboCop 告诉我们方法长度的问题——我们相信我们的团队只在必要时才编写长方法——因此我们为该 cop 设置了 `Enabled: false`。任何 cop 都可以将其 `Enabled` 设置为 `true` 或 `false`。大多数 cops 默认为 `true`。

如果你查看 `.rubocop_todo.yml` 文件，会注意到每个 cop 也有一个 `Exclude` 设置，它接受不应应用该 cop 的文件或文件模式列表。这在将代码库迁移到 RuboCop 时很有帮助，因为它允许你有选择地切换单个文件，但通常，你不会在主配置中使用它。

一些 cops 有自己的参数需要设置——我们将 `Style/StringLiterals` cop 设置为 `double_quotes`。我们仍然希望这个 cop 工作，只是希望它接受双引号作为理想形式，并标记单引号。类似地，`Style/WordArray` cop 希望我们将所有 `["cat", "dog"]` 测试更改为 `%w[cat dog]` 的单词数组语法，它有一个参数设置其关心的最小数组大小。我们不介意两个元素数组的数组语法，因此我们将最小值设置为 3。

有了这个配置（并且关闭了 todo），我们的 RuboCop 告诉我们有四个问题：

*   它希望我们在 `.gemspec` 中为 `rubygems_mfa_required` 设置一个配置参数，该参数为 gem 本身设置多因素安全。

*   RuboCop 中的目标 Ruby 与 `.gemspec` 中指定的 Ruby 版本不同。

*   `.gemspec` 中有一个单引号字符串。

*   它希望我们冻结常量 `DEFAULT_DICTIONARY = "/usr/share/dict/words"`。

大多数问题都在 `.gemspec` 中。我们现在可以通过更新配置、运行 `rubocop -a` 进行自动更正，或运行 `rubocop -A` 进行自动更正并包含一些可能不安全自动更正的 cops 来修复这些问题。使用 `rubocop -A` 将纠正除第一个问题之外的所有问题。

你也可以在文件中使用魔法注释禁用一个 cop：`# rubocop:disable Style/WordArray` 或任何你想禁用的 cop 的名称。如果注释在行尾，它仅禁用该行。如果它单独成行，则禁用直到文件末尾或匹配的 `# rubocop:enable` 注释，以先到者为准。这有时很有用，但同样需要谨慎使用。频繁使用禁用 RuboCop 表明你的设置不太合适。

RuboCop 还有更多内容，包括许多扩展，你可以编写自己的 cops 来识别任何你想要的 Ruby 风格选项。更多信息请参阅 RuboCop 文档^([[45]](#f_0155.xhtml_FOOTNOTE-45))。

## 使用 Standard

RuboCop 功能强大，但也复杂。老实说，我们并不喜欢所有默认设置。因此，我们典型的项目最终会有一个冗长且有点笨重的配置文件，并且不断受到争议。要是有人能提出一个基于共识的 Ruby 风格检查器就好了。

于是 Standard 出现了，^([[46]](#f_0155.xhtml_FOOTNOTE-46)) 这是由 Justin Searls 创建的 RuboCop 默认配置，它配置最少，并遵循一套小而常用的规则。

什么规则？你可以在 Standard RuboCop 的设置中看到整个列表，但要点类似于我们在本章第一部分中列出的常见规则：

*   两空格缩进

*   双引号字符串

*   符号哈希键不使用哈希火箭

*   块使用花括号内的空格，哈希则不使用

*   单行块使用花括号（Standard 未指定如何处理多行块）

安装 Standard 只需在 `Gemfile` 中添加 `gem "standard"`。你不需要配置。

要运行 Standard，只需在命令行输入 `standardrb`，你将获得 RuboCop 输出。使用 `standardrb --fix` 将自动更正错误，使用 `standardrb --generate-todo` 将创建一个 `.standard_todo.yml` 文件，就像 RuboCop 生成的 todo 文件一样。

你只能对 `.standard.yml` 文件进行少量配置。以下是可用的键：

*   `default_ignores`：默认为 `true`。如果设置为 `false`，Standard 将不会忽略它通常会忽略的文件。

*   `extend_config`：接受额外的 RuboCop yaml 文件的名称，这些文件本身可以配置 RuboCop。其理念是允许你运行 Standard 和 RuboCop 扩展。默认为空列表。

*   `fix`：如果为 `true`，Standard 将在常规运行时自动更正，你可以使用 `standard --no-fix` 关闭。默认为 `false`。

*   `format`：设置输出的格式化程序。默认为标准格式化程序。

*   `ignore`：接受要忽略的文件模式列表。默认为空列表。

*   `parallel`：如果为 `true`，Standard 将并行运行。默认为 `false`。

*   `ruby_version`：设置目标 Ruby 版本；默认为运行中的 Ruby 版本。默认为 `RUBY_VERSION` 的值。

你可以将 Standard 作为 RuboCop 配置的基础，如果你想使用额外的 RuboCop 扩展（如 Rails 或 RSpec cops），你可能需要这样做。在你的 `.standard.yml` 中：

```yaml
extend_config:
  - test_cops.yml
  - rails_cops.yml
```

这些额外的文件是常规的 RuboCop 文件，可以执行 RuboCop 配置能做的任何事情，但该功能的理念是你需要并配置一个 Standard 未涵盖的 RuboCop 扩展。

## 大型项目中的 Ruby 风格

Ruby 风格不仅关乎你如何逐行编码，还体现在你如何处理问题以及如何构建解决方案。所有这些风格建议的目标都是让代码清晰地反映程序员的意图。利用 Ruby 最擅长和最简单的方式将使你的代码在将来更容易阅读和修改。

Ruby 代码通常比更严格类型的语言编写更短的方法和更小的类。较小的方法不仅给你更多机会为代码块提供有意义的名称，而且将小功能片段制成方法使得使用 Ruby 语法（如块）通过组合方法来构建功能变得更容易。

例如，假设我们向用户发送一封电子邮件以确认用户是否有资格获得促销，并且资格有几个不同的方面：

```ruby
def send_promotion_email
  if last_active_date <= 1.year.ago ||
     %w[TX AZ FL].includes?(state) ||
     opted_out?
    return false
  end
  send_the_email
end
```



在这个例子中，`if` 条件的意图被三个布尔选择的语法杂乱所模糊。为组合布尔值赋予一个具有有意义名称的独立方法可以澄清这一点。虽然许多编程语言会建议提取方法，但在 Ruby 中，你还能额外获得在分离的方法中轻松使用守卫子句语法的好处：

```ruby
def gets_promotion_email?
  return false if last_active_date <= 1.year.ago
  return false if %w[IL GA MA].includes?(state)
  return false if opted_out?
  true
end

def send_promotion_email
  return false unless gets_promotion_email?
  send_the_email
end
```

关于此，你应该注意几点：

*   你可以像第一个代码片段那样，将 `gets_promotion_email` 写成单个布尔表达式。我们只是发现，分别推理每个原因更容易，而将它们拆分成一个方法使这变得更容易。

*   同样，其中一些子句使用自己的方法可能会更清晰。例如，中间子句可以使用一个方法名来说明为什么这些州被阻止。

*   `send_promotion_email` 方法现在更短了，初始 `if` 子句的含义也更清晰了。行尾语法的使用——得益于现在只需调用一个方法——表明第一行是作为保护方法其余部分的守卫子句。

代码块有类似的机制。许多常用的 Ruby 方法使用代码块，将代码块的主体封装在一个方法中，可以让你使用 Ruby 更简洁的语法之一，像这样：

```ruby
users.map { |user| user.convert_to_json }
users.map { _1.convert_to_json }
users.map(&:convert_to_json)
```

这三种写法都是等价的，但它们都依赖于转换主体被拆分成自己的方法。

## 鸭子类型

你可能已经注意到，在 Ruby 中，你不需要显式声明变量或方法的类型。变量的特定值是否适合传递给它的消息，是在消息发送时在运行时评估的。

人们对此的反应通常有两种方式。有些人喜欢这种灵活性，并且习惯于编写具有动态类型变量和方法的代码。另一些人则在想到所有那些不受约束的对象四处漂浮时感到紧张。如果你是从 C#、Java 或 TypeScript 等语言转向 Ruby 的，你可能已经习惯了为所有变量和方法提供显式类型，你可能会觉得 Ruby 对于编写“真正的”应用程序来说太宽松了。

事实并非如此。

我们想花几段文字试图说服你，在编写可靠应用程序时，缺乏静态类型并不是一个问题。事实上，Ruby 风格的一个重要部分是信任 Ruby 的动态类型会帮助你，而不是伤害你。我们在这里并不是要批评其他语言。相反，我们只是想对比一下不同的方法。

现实情况是，大多数主流语言中的静态类型系统在程序正确性方面并没有太大帮助。例如，如果 Java 的类型系统是完全可靠的，它就不需要实现 `ClassCastException`。但这个异常是必要的，因为在 Java 中存在运行时类型不确定性（TypeScript、C# 等也是如此）。静态类型对于优化代码、传达意图以及帮助 IDE 提供工具提示等智能功能可能很有用，但我们还没有看到太多证据表明它能促进更可靠的代码。

静态类型也有代价。静态类型语言通常比动态类型语言更冗长，这可能导致业务逻辑被类型声明的杂乱所掩盖。花时间说服类型检查系统你认为正确的东西实际上也是合法的，这并非闻所未闻。

另一方面，一旦你使用 Ruby 一段时间，你就会意识到动态类型变量在许多方面提高了你的生产力。你也会惊讶地发现，你对类型混乱的最坏恐惧是毫无根据的。大型、长期运行的 Ruby 程序运行着重要的应用程序，并且几乎不会抛出很多与类型相关的错误。为什么呢？

部分原因是程序结构的问题。在许多情况下，即使语言没有显式检查类型错误，程序结构也使得类型错误不太可能发生。你放入 `Person` 对象，几行代码后，代码输出 `Person` 对象。再加上一些有意义的变量名，你已经在最大限度地减少类型错误的可能性。

良好的风格技巧限制了 Ruby 中类型错误的可能性。如果你将一个变量用于某个目的，那么当你在三行之后再次访问它时，很可能你仍然会将其用于相同的目的。面向对象设计和多态性让你能够利用动态类型来限制类型错误。那种可能发生的混乱根本不会发生。

除此之外，经常编写 Ruby 代码的人倾向于采用某种编码风格。他们编写许多短方法，并且倾向于边写边测试。短方法意味着大多数变量的作用域有限；根本没有太多时间让它们的类型出错。测试在错误发生时就能捕捉到它们；拼写错误之类的东西根本没有机会在代码中传播。作为额外的好处，短小、可测试的方法除了限制类型错误的可能性外，往往还能带来其他代码质量上的好处。

结果是，“类型安全”中的“安全”往往是虚幻的，而在像 Ruby 这样更动态的语言中编码既是安全的，也是高效的。所以，如果你对 Ruby 缺乏静态类型感到紧张，我们建议你试着把这些顾虑暂时搁置一下，尝试一下 Ruby。我们认为你会惊讶于你很少看到因类型问题而产生的错误，以及一旦你开始利用动态类型的力量，你会感到效率高得多。

### 类不是类型

如果你在强类型语言中编写过代码，你可能被教导对象的类型与其类相同——所有对象都是某个类的实例，而该类就是对象的类型。类定义了对象可以支持的操作（方法），以及这些方法操作的状态（实例变量）。让我们看一些 Java 代码：

```java
Customer c;
c = database.findCustomer("dave"); /* Java */
```

这段代码声明变量 `c` 的类型为 `Customer`，并将其设置为引用我们从某个数据库记录创建的 Dave 的客户对象。所以，`c` 中对象的类型是 `Customer`，对吧？

也许吧。然而，即使在 Java 中，这个问题也稍微深入一些。Java 支持接口的概念。接口是实现该接口的类共同支持的方法列表。一个 Java 类可以声明为实现多个接口。更重要的是，一个变量可以声明为接口类型，而不是类类型。使用这个功能，你可能已经像这样定义了你的类：

```java
public interface Customer {
  long getID();
  Calendar getDateOfLastContact();
  // ...
}

public class Person implements Customer {
  public long getID() { ... }
  public Calendar getDateOfLastContact() { ... }
  // ...
}
```

所以，即使在显式类型的语言中，类也并不总是类型——有时类型是类的一个子集，有时对象实现多种类型。



在 Ruby 中，类从来不是（好吧，几乎从不是）类型。相反，对象的类型是由它响应的消息来定义的。这种类型隐式地基于所定义的消息，而非显式声明的理念，被称为鸭子类型。如果一个对象走路像鸭子，叫声也像鸭子，那么解释器就会很乐意地把它当作鸭子来对待，即使它只是一个鸭子形状的木偶。

在本书前面，我们说过类型既定义了可以赋给变量的值，也定义了这些值的预期行为。在 Ruby 中（当不使用 RBS 或 Sorbet 时），这些值和行为都仅在程序运行时通过传递给该值的消息集来强制执行。

让我们看一个例子，看看利用 Ruby 的动态特性为何会有所帮助。也许我们编写了一个方法，用于将客户姓名写入一个已打开文件的末尾：

[ducktyping/add_customer.rb](http://media.pragprog.com/titles/ruby5/code/ducktyping/add_customer.rb)

```ruby
class Customer
  def initialize(first_name, last_name)
    @first_name = first_name
    @last_name = last_name
  end

  def append_name_to_file(file)
    file << @first_name << " " << @last_name
  end
end
```

作为优秀的程序员，我们会为此编写一个单元测试。不过要提醒一下——这有点麻烦（我们很快会改进它）：

[ducktyping/test_add_customer_1.rb](http://media.pragprog.com/titles/ruby5/code/ducktyping/test_add_customer_1.rb)

```ruby
require "minitest/autorun"
require_relative "add_customer"

class TestAddCustomer < Minitest::Test
  def test_add
    customer = Customer.new("Ima", "Customer")
    File.open("tmpfile", "w") do |f|
      customer.append_name_to_file(f)
    end
    File.open("tmpfile") do |f|
      assert_equal("Ima Customer", f.gets)
    end
  ensure
    File.delete("tmpfile") if File.exist?("tmpfile")
  end
end
```

*输出：*

```
Run options: --seed 3880

# Running:

.

Finished in 0.000537s, 1862.1973 runs/s, 1862.1973 assertions/s.

1 runs, 1 assertions, 0 failures, 0 errors, 0 skips
```

在测试中，我们必须完成所有这些工作来创建一个要写入的文件。然后我们重新打开它并读取内容，以验证是否写入了正确的字符串。我们还必须在完成后删除该文件（但仅在其存在时）。

因为 Ruby 是动态的，我们实际上不必在真实文件上完成所有这些工作来让测试运行。相反，我们可以依赖鸭子类型。我们只需要一个走路像文件、叫声也像文件的东西，就可以将其传递给被测试的方法。在这种情况下，这意味着我们需要一个对象，它通过追加内容来响应 `<<` 方法。我们有能做到这一点的东西吗？一个普通的 `String` 怎么样？

[ducktyping/test_add_customer_2.rb](http://media.pragprog.com/titles/ruby5/code/ducktyping/test_add_customer_2.rb)

```ruby
require "minitest/autorun"
require_relative "add_customer"

class TestAddCustomer < Minitest::Test
  def test_add
    customer = Customer.new("Ima", "Customer")
    fake_file = ""
    customer.append_name_to_file(fake_file)
    assert_equal("Ima Customer", fake_file)
  end
end
```

*输出：*

```
Run options: --seed 29322

# Running:

.

Finished in 0.000279s, 3584.2290 runs/s, 3584.2290 assertions/s.

1 runs, 1 assertions, 0 failures, 0 errors, 0 skips
```

被测试的方法认为它正在写入一个文件，但实际上，它只是在向一个字符串追加内容。实际上，即使这个说法也有点绝对——被测试的方法认为它正在向一个会接收 `<<` 消息并执行某些操作的对象发送 `<<` 消息。即使该方法可能是为文件而编写的，任何响应 `<<` 的对象都可以工作。最后，我们可以根据接收者对 `<<` 消息的处理来测试内容是否正确。

我们不必使用字符串；数组同样可以用于测试目的：

[ducktyping/test_add_customer_3.rb](http://media.pragprog.com/titles/ruby5/code/ducktyping/test_add_customer_3.rb)

```ruby
require "minitest/autorun"
require_relative "add_customer"

class TestAddCustomer < Minitest::Test
  def test_add
    customer = Customer.new("Ima", "Customer")
    fake_file = []
    customer.append_name_to_file(fake_file)
    assert_equal(["Ima", " ", "Customer"], fake_file)
  end
end
```

*输出：*

```
Run options: --seed 31340

# Running:

.

Finished in 0.000239s, 4184.1012 runs/s, 4184.1012 assertions/s.

1 runs, 1 assertions, 0 failures, 0 errors, 0 skips
```

确实，如果我们想检查是否插入了正确的单个元素，这种形式可能更方便。

此时，你可能会认为原始方法 `append_name_to_file` 命名不当，该方法应该只是 `append_name`——特别是因为参数也命名为 `file`。我们可以看到双方对此都有理由。一方面，`file` 只是该方法实际操作对象的一个有限子集；另一方面，在方法名中包含 `file` 向方法的使用者表明了预期。这里的重点是让你的意图清晰，以便未来的更改不会令人意外。在消息名中包含 `file` 明确传达了未来可能会使用 `<<` 之外的其他文件功能的意图。（当然，使用其他文件功能意味着我们可能必须重写测试。）

所以，鸭子类型对于测试很方便，那么在应用程序本身的主体中呢？嗯，事实证明，使前一个示例中的测试变得简单的特性，也使得编写灵活的应用程序代码变得容易。

事实上，Dave 曾有过一次有趣的经历，鸭子类型将他（和一个客户）从困境中解救出来。他编写了一个大型的基于 Ruby 的 Web 应用程序，该程序（除其他功能外）维护了一个包含竞赛参与者详细信息的数据库表。系统提供了一个逗号分隔值（CSV）下载功能，以便管理员可以将此信息导入到他们的本地电子表格中。

就在比赛开始前，电话开始响个不停。下载功能在此之前一直运行良好，现在却耗时过长，导致请求超时。压力巨大，因为管理员必须使用此信息来制定日程安排并发送邮件。

稍加测试发现，问题出在获取数据库查询结果并生成 CSV 下载的例程中。代码大致如下：

[ruby_style/csv_from_row.rb](http://media.pragprog.com/titles/ruby5/code/ruby_style/csv_from_row.rb)

```ruby
def csv_from_row(accumulator, row)
  result = ""
  until row.empty?
    entry = row.shift.to_s
    if /[,"]/.match?(entry)
      entry = entry.gsub(/"/, '""')
      result << '"' << entry << '"'
    else
      result << entry
    end
    result << "," unless row.empty?
  end
  accumulator << result << CRLF
end

result = ""
```




| ​  | `query.each_row` { &#124;row&#124; `csv_from_row(result, row)` } |

| ​  |  |

| ​  | `http.write(result)` |

当这段代码在中等规模的数据集上运行时，表现良好。但在某个输入规模下，它突然变得非常缓慢。罪魁祸首是什么？是垃圾回收。这种方法生成了成千上万的中间字符串，并逐行构建一个大的结果字符串。随着大字符串的增长，它需要更多空间，从而触发了垃圾回收，这需要扫描并移除所有中间字符串。

答案很简单，而且效果出奇地好。代码被修改为将每个 CSV 行存储为数组中的一个元素，而不是在运行过程中构建结果字符串。这意味着中间行仍然被引用，因此不再是垃圾。这也意味着我们不再构建一个不断增长的字符串，从而避免了强制垃圾回收。得益于鸭子类型，这个改动微不足道：

| ​  | `def csv_from_row(accumulator, row)` |

| ​  | `# 与之前相同` |

| ​  | `end` |

| ​  |  |

| ​  | `result = []` |

| ​  | `query.each_row` { &#124;row&#124; `csv_from_row(result, row)` } |

| ​  |  |

| ​  | `http.write(result.join)` |

唯一的变化是我们将一个数组传递给了 `csv_from_row` 方法。因为它（隐式地）使用了鸭子类型，并且传递给累加器的唯一消息是 `<<`，所以 `csv_from_row` 方法本身没有被修改。它继续将生成的数据追加到其累加器参数上，而不关心该参数的类型。在方法返回结果后，我们将所有这些单独的行连接成一个大字符串。仅仅这一个改动，就将运行时间从超过三分钟减少到了几秒钟。

### 像鸭子一样编程

如果你想用鸭子类型的哲学来编写程序，你只需要记住一件事：一个对象的类型由它能做什么决定，而不是由它的类决定。

这在实践中意味着什么？在一个层面上，它仅仅意味着显式检查对象的类通常没什么价值。

例如，你可能正在编写一个将歌曲信息添加到字符串的例程。如果你来自 C#或 Java 背景，你可能会倾向于这样写：

| ​  | `def append_song(result, song)` |

| ​  | `unless result.kind_of?(String)` |

| ​  | `fail TypeError.new("String expected")` |

| ​  | `end` |

| ​  | `unless song.kind_of?(Song)` |

| ​  | `fail TypeError.new("Song expected")` |

| ​  | `end` |

| ​  |  |

| ​  | `result << song.title << " (" << song.artist << ")"` |

| ​  | `end` |

| ​  |  |

| ​  | `result = ""` |

| ​  | `append_song(result, song)` |

拥抱 Ruby 的鸭子类型，你会写出简单得多的代码：

| ​  | `def append_song(result, song)` |

| ​  | `result << song.title << " (" << song.artist << ")"` |

| ​  | `end` |

| ​  |  |

| ​  | `result = ""` |

| ​  | `append_song(result, song)` |

你不需要检查参数的类型。如果它们支持 `<<`（对于 `result`）或 `title` 和 `artist`（对于 `song`），一切都会正常工作。如果不支持，你的方法无论如何都会抛出异常（就像你检查了类型一样）。但没有了检查，你的方法突然变得灵活得多。你可以传递一个数组、一个字符串、一个文件，或任何其他使用 `<<` 进行追加的对象，它都能正常工作。

现在，有时你可能想要的不仅仅是这种放任自流的编程风格。你可能有充分的理由检查一个参数是否能做你需要的事情。如果你根据类检查参数，会被踢出鸭子类型俱乐部吗？不，你不会。鸭子类型俱乐部反正也不检查你是否是成员……但你可能想考虑根据对象的能力而不是它的类来进行检查：

| ​  | `def append_song(result, song)` |

| ​  | `unless result.respond_to?(:<<)` |

| ​  | `raise TypeError.new("'result' needs `<<' capability")` |

| ​  | `end` |

| ​  | `unless song.respond_to?(:artist) && song.respond_to?(:title)` |

| ​  | `raise TypeError.new("'song' needs 'artist' and 'title'")` |

| ​  | `end` |

| ​  | `result << song.title << " (" << song.artist << ")"` |

| ​  | `end` |

| ​  |  |

| ​  | `result = ""` |

| ​  | `append_song(result, song)` |

但在走这条路之前，确保你能获得真正的好处——这需要编写和维护大量额外的代码。

### 标准协议和强制转换

虽然严格来说不属于语言语法的一部分，但 Ruby 解释器和标准库使用各种协议来处理类型转换问题，而其他语言会使用类型系统来处理这些问题。也就是说，Ruby 解释器会查找某些标准方法名，如果这些方法存在，就使用它们将任意类转换为标准类型。

有些对象有不止一种自然的表示方式。例如，你可能正在编写一个表示罗马数字（I, II, III, IV, V 等）的类。这个类不会被实现为 `Integer` 的子类，因为它的对象是数字的表示，而不是数字本身。同时，它们确实具有类似整数的特性。如果能在 Ruby 期望看到整数的任何地方使用我们的罗马数字类对象，那将是很方便的。

为此，Ruby 有转换协议的概念——一个对象可以选择将自己转换为另一个类的对象。Ruby 有两种不同的方式来看待这种转换。

显式转换是在代码中故意调用转换方法来触发的。这里的意图是说原始类型与转换后的类型不同，但该方法在新类型中提供了数据的合理表示。按照惯例，显式转换方法有简短的名称，比如字符串的 `to_s`、哈希的 `to_h` 和整数的 `to_i`。

这些转换方法不是特别严格。例如，如果一个对象有任何像样的字符串表示，它很可能有一个 `to_s` 方法。我们的 `RomanNumeral` 类可能会实现 `to_s` 以返回数字的字符串表示（例如 "VII"）。

隐式转换是由 Ruby 解释器在将新对象用于期望标准类型的同一上下文中时触发的。这种形式的转换函数使用较长名称的方法，如 `to_str` 和 `to_int`（尽管由于历史原因，有些情况下隐式转换使用较短的名称）。

隐式转换更严格。只有当你的对象可以自然地在任何可以使用字符串或整数（或任何原始类型）的地方使用时，你才实现它们。例如，我们的罗马数字对象有清晰的整数表示，因此应该实现 `to_int`。但当涉及到字符串特性时，我们需要更仔细地思考。

罗马数字显然有字符串表示，但它们是字符串吗？我们应该能在任何可以使用字符串的地方使用它们吗？不，可能不行。从逻辑上讲，它们是数字的表示。你可以将它们表示为字符串，但它们与字符串不是即插即用兼容的。因此，罗马数字不会实现 `to_str`，因为它不是真正的字符串。为了强调这一点，罗马数字可以使用 `to_s` 转换为字符串，但它们本质上不是字符串，所以它们不实现 `to_str`。




为了理解其实际工作原理，让我们以打开文件为例。`File.new` 的第一个参数可以是现有的文件描述符（以整数表示）或要打开的文件名。但 Ruby 并非简单地检查第一个参数的类型是 `Fixnum` 还是 `String`。相反，它会给予传入对象机会，让其自行表示为数字或字符串。如果用 Ruby 来实现，可能类似这样：

```ruby
class File
  def self.new(file, *args)
    if file.respond_to?(:to_int)
      IO.new(file.to_int, *args)
    else
      name = file.to_str
      # 调用操作系统打开文件 'name'
    end
  end
end
```

那么，如果我们想将一个以罗马数字形式存储的文件描述符整数传递给 `File.new`，会发生什么呢？由于我们的类实现了 `to_int`，第一个 `respond_to?` 测试将会成功。我们将数字的整数表示形式传递给 `IO.new`，文件描述符将被返回，并封装在一个新的 `IO` 对象中。

标准库中内置了少量严格的转换函数：

`to_ary` → `Array`

当解释器需要方法的参数为数组，以及在方法定义侧展开包含 `*xyz` 语法的参数和赋值时使用。在此情况下，`puts` 在其方法定义中执行此转换。

```ruby
class OneTwo
  def to_ary
    [1, 2]
  end
end

ot = OneTwo.new
puts ot
```

*输出：*

```
1
2
```

`to_a` → `Array`

当解释器需要在方法调用的调用方侧或并行赋值期间将对象转换为数组以进行参数传递时使用。

```ruby
class OneTwo
  def to_a
    [1, 2]
  end
end

ot = OneTwo.new
a, b = *ot
puts "a = #{a}, b = #{b}"
printf("%d -- %d\n", *ot)
```

*输出：*

```
a = 1, b = 2
1 -- 2
```

`to_enum` → `Enumerator`

将对象（推测为集合）转换为枚举器。解释器内部从不调用此方法。

`to_hash` → `Hash`

当解释器期望看到 `Hash` 时使用，例如在转换方法调用中的 `**` 时。

`to_int` → `Integer`

当解释器期望看到整数值（例如文件描述符或作为 `Integer` 的参数）时使用。

`to_io` → `IO`

当解释器期望 I/O 对象时使用（例如，作为 `IO.reopen` 或 `IO.select` 方法的参数）。

`to_open` → `IO`

在 `IO.open` 的第一个参数上调用（如果已定义）。

`to_path` → `String`

当解释器查找文件名时调用（例如，由 `File.open` 调用）。

`to_proc` → `Proc`

用于转换方法调用中以 `&` 为前缀的对象。

```ruby
class OneTwo
  def to_proc
    proc { "one-two" }
  end
end

def silly
  yield
end

ot = OneTwo.new
silly(&ot) # => "one-two"
```

`to_regexp` → `Regexp`

由 `Regexp#try_convert` 调用，以将其参数转换为正则表达式。

`to_str` → `String`

几乎在解释器查找 `String` 值的任何地方使用。除了字符串插值，它使用 `to_s`。

```ruby
class OneTwo
  def to_str
    "one-two"
  end
end

ot = OneTwo.new
puts("count: " + ot)
File.open(ot) rescue puts $!.message
```

*输出：*

```
count: one-two
No such file or directory @ rb_sysopen - one-two
```

`to_sym` → `Symbol`

将接收者表示为符号。解释器在编译指令序列时使用此方法。在用户代码中很少需要，因为最常见的情况，`String` 到 `Symbol`，通常在语法中处理为 `:"a weird symbol"`。

请注意，`Integer` 实现了 `to_int` 方法，而 `String` 实现了 `to_str`。这样，你可以多态地调用严格的转换函数：

```ruby
# 无论 obj 是 Fixnum 还是罗马数字，转换都会成功
num = obj.to_int
```

另外，`Kernel` 模块定义了一些在任何地方都可用的方法，作为通用转换方法，如表 所示。这些方法在 Ruby 中很独特，因为它们以大写字母开头。这些方法通常是你在仅使用转换而非定义它们时，应该使用的确定性转换。

* * *

表 9\. Kernel 模块转换方法

| 方法 | 描述 |
| --- | --- |
| `Array(obj)` | 尝试在参数上调用 `to_ary`（这意味着如果参数已经是数组，则原样返回）。如果参数不响应 `to_ary`，则调用 `to_a`。如果参数两者都不响应，则参数作为单元素数组中的元素返回。 |
| `Complex(real, imag, ex: true)` | 如果参数是字符串，则在字符串上调用 `to_c`。否则，创建一个复数 `real + imag * i`。如果任一参数为 `nil` 且 `ex` 为 `true`，则引发 `TypeError`；如果 `ex` 为 `false`，则返回 `nil`。 |
| `Float(obj, ex: true)` | 如果 `obj` 是数值，则执行 Ruby 的数值转换。否则，在对象上调用 `to_f`。无效字符串将导致 `ArgumentError`，而 `nil` 对象将生成 `TypeError`。同样，如果 `ex` 为 `false`，则返回 `nil` 而不是抛出异常。 |
| `Hash(obj)` | 调用 `obj.to_hash`。 |
| `Integer(obj, base=0, ex: true)` | 如果 `obj` 是数值，则执行 Ruby 的数值转换。其他对象尝试 `to_int` 然后 `to_i`。`String` 的行为与 `String#to_i` 略有不同，因为如果 `base` 为 `0`，则使用基数前缀（如 `0x`）来确定基数。异常行为与 `Float` 相同。 |
| `Rational(num, den=1, ex: true)` | 如果只有一个字符串参数，则在字符串上调用 `to_r`。否则，返回 `num/den` 作为有理数。异常行为与 `Float` 相同。 |
| `String(obj)` | 如果存在 `obj.to_str` 则调用它，然后尝试 `obj.to_s`。 |

* * *

#### `Symbol#to_proc` 技巧

Ruby 为 `Symbol` 类的对象实现了 `to_proc` 方法。假设你想将一个字符串数组转换为大写。你可以这样写：

```ruby
names = %w[ant bee cat]
result = names.map { |name| name.upcase }
```

这相当简洁，对吧？返回一个新数组，其中每个元素都是原始数组中对应元素转换为大写后的结果。但你也可以这样写：

```ruby
names = %w[ant bee cat]
result = names.map(&:upcase)
```

现在这很简洁，将 `upcase` 方法应用于 `names` 的每个元素。

它是如何工作的？它依赖于 Ruby 的类型强制转换。让我们从头开始。

当你写 `names.map(&xxx)` 时，你是在告诉 Ruby 将 `Proc` 对象 `xxx` 作为块传递给 `map` 方法。如果 `xxx` 还不是 `Proc` 对象，Ruby 会尝试通过向其发送 `to_proc` 消息来将其强制转换为 `Proc`。

现在 `:upcase` 不是 `Proc` 对象——它是一个符号。所以当 Ruby 看到 `names.map(&:upcase)` 时，它做的第一件事就是尝试通过调用 `to_proc` 将符号 `:upcase` 转换为 `Proc`。而且，令人难以置信的巧合是，Ruby 确实实现了这样一个方法。如果用 Ruby 来实现，它可能类似这样：

```ruby
def to_proc
  proc { |obj, *args| obj.send(self, *args) }
end
```



此方法会创建一个 `Proc`，当它在对象上调用时，会将符号本身发送给该对象。因此，当 `names.map(&:upcase)` 开始遍历 `names` 中的字符串时，它会调用该代码块，传入第一个名称并调用其 `upcase` 方法。

这是对强制转换和闭包的一种极其优雅的运用。

### 数值强制转换

除了隐式和显式对象转换外，Ruby 还有针对数值类型的特定强制转换逻辑。

问题在于：当你写 `1 + 2` 时，Ruby 知道要在对象 `1`（一个 `Integer`）上调用 `+`，并将 `Integer` `2` 作为参数传递给它。但当你写 `1 + 2.3` 时，同一个 `+` 方法现在接收的是一个 `Float` 参数。它如何知道该做什么（特别是因为检查参数的类型违背了鸭子类型的精神）？

答案在于 Ruby 的强制转换协议，它基于 `coerce` 方法。`coerce` 的基本操作很简单。它接受一个参数，并返回一个包含两个元素的数组，其中参数在前，`coerce` 的原始接收者在后。`coerce` 方法保证数组中的两个数字具有相同的类，并且可以相加、相乘、比较等等。

| ​ | `1.coerce(2)` *# => [2, 1]* |
| --- | --- |
| ​ | `1.coerce(2.3)` *# => [2.3, 1.0]* |
| ​ | `(4.5).coerce(2.3)` *# => [2.3, 4.5]* |
| ​ | `(4.5).coerce(2)` *# => [2.0, 4.5]* |

技巧在于，`coerce` 调用发生在原始算术方法的反向操作中——算术操作的右侧会调用 `coerce`，并将操作的左侧作为参数传递给它，以生成这个数组。

换句话说，`1 + 2` 等同于方法调用 `1.+(2)`，而 Ruby 会调用 `2.coerce(1)` 来生成数组 `[1, 2]` 并执行操作。这种在参数上调用方法的技术被称为双重分派，它允许一个方法不仅根据其自身的类，还根据其参数的类来改变其行为。在这种情况下，我们让参数来决定哪些类的对象应该被相加、比较等等。

假设我们正在编写一个旨在参与算术运算的新类。要参与强制转换，我们需要实现一个 `coerce` 方法。该方法接受某种其他类型的数字作为参数，并返回一个包含两个相同类对象的数组，其值等同于其参数和自身。

对于我们的罗马数字类来说，这相当容易。在内部，每个罗马数字对象都在一个实例变量 `@value` 中以 `Integer` 形式保存其真实值。`coerce` 方法会检查其参数的类是否也是 `Integer`。如果是，它返回其参数和其内部值。如果不是，它首先将两者都转换为浮点数。

```ruby
class Roman
  def initialize(value)
    @value = value
  end

  def coerce(other)
    if Integer === other
      [other, @value]
    else
      [Float(other), Float(@value)]
    end
  end

  # .. other Roman stuff
end

iv = Roman.new(4)
xi = Roman.new(11)

3 * iv   # => 12
1.2 * xi # => 13.2
```

在最后两行中，参数的数值左侧在罗马数字上调用 `coerce`，接收到强制转换后的值数组，然后将它们相乘。

如上实现的 `Roman` 类不知道如何进行加法。在前面的例子中，你不能写 `xi + 3`，因为 `Roman` 没有 `+` 方法。让我们放开手脚，为罗马数字实现加法。

整个类可能看起来像这样：

[ducktyping/roman3.rb](http://media.pragprog.com/titles/ruby5/code/ducktyping/roman3.rb)

```ruby
class Roman
  MAX_ROMAN = 4999

  attr_reader :value
  protected :value

  def initialize(value)
    if value <= 0 || value > MAX_ROMAN
      fail "Roman values must be > 0 and <= #{MAX_ROMAN}"
    end
    @value = value
  end

  def coerce(other)
    if Integer === other
      [other, @value]
    else
      [Float(other), Float(@value)]
    end
  end

  def +(other)
    if Roman === other
      other = other.value
    end
    if Integer === other && (other + @value) < MAX_ROMAN
      Roman.new(@value + other)
    else
      x, y = other.coerce(@value)
      x + y
    end
  end

  FACTORS = [["m", 1000], ["cm", 900], ["d", 500], ["cd", 400],
             ["c", 100], ["xc", 90], ["l", 50], ["xl", 40],
             ["x", 10], ["ix", 9], ["v", 5], ["iv", 4],
             ["i", 1]]

  def to_s
    value = @value
    roman = ""
    FACTORS.each do |code, factor|
      count, value = value.divmod(factor)
      roman << (code * count)
    end
    roman
  end
end

iv = Roman.new(4)
xi = Roman.new(11)

iv + 3           # => vii
iv + 3 + 4       # => xi
iv + 3.14159     # => 7.14159
xi + 4900        # => mmmmcmxi
xi + 4990        # => 5001
```

最后，要小心使用 `coerce`——始终尝试将某些东西强制转换为更通用的类型，否则你可能会陷入强制转换循环。这种情况是 `A` 试图将某些东西强制转换为 `B`，而 `B` 又试图将其强制转换回 `A`。

### 言行一致

鸭子类型可能会引发争议。时不时地，社交媒体上会出现相关讨论，或者有人会写博客支持或反对这个概念。许多参与这些讨论的人都持有相当极端的立场。

然而，归根结底，鸭子类型不是一套规则；它只是一种编程风格。设计你的程序时，要在偏执和灵活性之间取得平衡。如果你觉得有必要限制方法用户传入的对象类型，问问自己为什么。试着确定，如果你期望一个 `String` 却得到了一个 `Array`，可能会出什么问题。有时，这种差异至关重要。但通常情况下，它并非如此。试着在一段时间内偏向更宽松的一方，看看是否会发生不好的事情。如果没有，也许鸭子类型并非只是徒有其名。

## 下一步

在本章中，我们从编写单行代码以及编写方法和类时所做的决策角度，讨论了 Ruby 风格。

但我们只讨论了 Ruby 动态工具包的一部分。Ruby 拥有丰富的选项，使元编程更容易。这些通常被称为“魔法”，所以让我们看看幕后，看看魔法是如何实现的。

#### 脚注

[[43]](#f_0151.xhtml_FNPTR-43)

[`rubocop.org`](https://rubocop.org)

[[44]](#f_0151.xhtml_FNPTR-44)

[`docs.rubocop.org/rubocop/1.38/index.html`](https://docs.rubocop.org/rubocop/1.38/index.html)

[[45]](#f_0151.xhtml_FNPTR-45)

[`docs.rubocop.org`](https://docs.rubocop.org)

[[46]](#f_0152.xhtml_FNPTR-46)

[`github.com/testdouble/standard`](https://github.com/testdouble/standard)

版权所有 © 2024, The Pragmatic Bookshelf.

# 第 22 章

Ruby 对象模型与元编程



两百多年前发明的提花织机是第一台由穿孔卡片控制的设备——每张卡片上的一排孔洞用于控制织入布料的图案。但试想一下，如果织机不仅能生产布料，还能打出更多卡片，并将这些卡片反馈给机械装置会怎样？这台机器就能用来创建新的程序，然后执行这些程序。这就是元编程——编写能编写代码的代码。

编程的核心在于构建层层抽象。当你解决问题时，你正在从硅片那严苛而机械的世界，通往我们所处的更模糊、更流动的世界之间架起桥梁。有些编程语言——比如 C——更接近机器层面。从 C 代码到应用领域之间可能存在巨大鸿沟。而其他语言——比如 Ruby——提供了更高层次的抽象，因此让你能更贴近目标领域开始编码。正因如此，大多数人认为高级语言是应用开发的更好起点（尽管他们会为语言选择争论不休）。

但当你进行元编程时，你就不再局限于编程语言内置的抽象集合。相反，你创建新的抽象并将其集成到宿主语言中。实际上，你正在创建一种新的、特定领域的编程语言——一种能让你表达解决特定问题所需概念的语言。元编程是管理复杂问题的绝佳方式，尤其当底层数据结构驱动代码结构时。

Ruby 让元编程变得简单。因此，Ruby 程序员经常使用元编程技术来简化代码。本章将展示他们如何做到这一点。本章并非旨在全面介绍元编程技术。相反，我们将探讨使元编程成为可能的 Ruby 底层对象模型和结构。在此基础上，你将能够发明自己的元编程惯用法。

## 理解对象与类

类和对象是 Ruby 的核心，但初看之下可能令人困惑。似乎有很多概念：类、对象、类对象、实例方法、类方法、单例类和虚拟类。实际上，所有这些 Ruby 构造都是同一底层类和对象结构的一部分。

在内部，Ruby 对象有三个组成部分：一组标志、一些实例变量和一个关联的类。Ruby 类包含对象拥有的所有东西，加上一组方法定义和对超类的引用（超类本身也是一个类）。Ruby 类本身是`Class`类的一个实例。让我们看看这种结构如何使 Ruby 中的元编程成为可能。

### 方法调用与 self

Ruby 有一个当前对象的概念。当前对象由内置的只读变量`self`引用。当 Noel 第一次听 Dave Thomas 公开演讲时，主题是 Ruby 元编程，他说“理解`self`是 Ruby 的关键，也是人生的关键。”这是值得铭记的话语。

在运行的 Ruby 程序中，`self`的值有两个重要作用。首先，`self`控制 Ruby 如何查找实例变量。我们已经说过每个对象都带有一组实例变量。当你使用`@<varname>`语法访问实例变量时，Ruby 会在当前上下文定义的`self`对象中查找该变量。在本节和下一节中，我们将展示当你调用方法或定义类和模块时，`self`的值如何变化。

其次，`self`在方法调用中起着至关重要的作用。在 Ruby 中，每次方法调用都是传递给某个对象的消息。这个对象被称为调用的接收者。当你进行像`items.size`这样的调用时，点号左侧的对象——这里由变量`items`引用——是接收者，而`size`是要调用的方法。

通常，你会看到没有显式接收者的方法调用，比如`puts "hi"`。在这种情况下，Ruby 使用当前对象`self`作为接收者。它前往`self`的类并查找该方法（本例中是`puts`）。如果在类中找不到该方法，它会在类的超类中查找，然后在该超类的超类中查找，直到没有更多超类为止（这将在查找`BasicObject`之后发生）。如果在对象的类层次结构中找不到该方法，Ruby 会在原始接收者上查找名为`method_missing`的方法，从`self`的类开始，然后沿着超类链向上查找。（对于`puts`，Ruby 会找到定义在`Object`中包含的`Kernel`模块中的方法。）

当你进行带有显式接收者的调用时（例如调用`items.size`），过程类似。唯一的变化——但至关重要——是`self`的值在调用期间会改变。在开始方法查找过程之前，Ruby 将`self`设置为显式接收者（本例中是`items`引用的对象）。然后，在调用返回后，Ruby 将`self`恢复为调用前的值。

让我们看看这在实践中如何工作。这是一个简单的程序：

```ruby
class Test
  def one
    @var = 99
    two
  end

  def two
    puts @var
  end
end

t = Test.new
t.one
```

*输出：*

```
99
```

倒数第二行的`Test.new`调用创建了一个新的`Test`类对象，并将该对象赋值给变量`t`。然后，在下一行，我们调用方法`t.one`。为了执行这个调用，Ruby 将`self`设置为`t`，然后在`t`的类中查找方法`one`。Ruby 找到类中定义的方法并调用它。

在方法内部，我们将实例变量`@var`设置为`99`。这个实例变量将与当前对象关联。那个对象是什么？由于调用`t.one`将`self`设置为`t`，在`one`方法的这次调用中，`self`将是`Test`类的那个特定实例。

在下一行，方法`one`调用方法`two`。因为没有显式接收者，`self`没有改变。当 Ruby 查找方法`two`时，它在`t`的类`Test`中查找。

方法`two`引用了一个实例变量`@var`。同样，Ruby 在当前对象中查找这个变量，并找到由方法`one`设置的同一个变量。

`two`方法内部的`puts`调用以相同方式工作。同样，因为没有显式接收者，`self`不会改变。Ruby 在当前对象的类中查找`puts`方法但找不到。然后它在`Test`的超类`Object`类中查找。同样，它没有找到`puts`。但`Object`混入了`Kernel`模块。我们稍后会详细讨论这一点。现在，我们可以说混入的模块就像超类一样。`Kernel`模块确实定义了`puts`，所以该方法被找到并执行。

在`two`和`one`返回后，Ruby 将`self`重置为原始调用`t.one`之前的值。代码位于顶层。顶层的`self`是一个名为`main`的对象，由 Ruby 运行时放置在那里。

这个解释可能显得有些费力，但理解它是掌握 Ruby 元编程的重要部分。

### 类定义与 self

我们已经看到，使用显式接收者调用方法会改变`self`。也许令人惊讶的是，在类或模块定义内部，但在所有方法定义之外，`self`也会改变。这是 Ruby 中类定义实际上是可执行代码这一事实的结果——如果我们能执行代码，就需要有一个当前对象。一个简单的测试可以显示这个对象是什么：

```ruby
puts "Before the class definition, self = #{self}\n"
class Test
  puts "In the definition of class Test, self = #{self}"
  puts "Class of self = #{self.class}\n"
end
```




| ​ | puts ​*"在类定义之后，self =* ​​*#{*​self​*}*​​*"*​ |

*输出：*

| ​ | 在类定义之前，self = main |

| ​ | 在 Test 类的定义中，self = Test |

| ​ | self 的类是 Class |

| ​ | 在类定义之后，self = main |

在类定义之外，`self` 被设置为一个名为 `main` 的对象，这是 Ruby 用作隐式顶层对象的对象。它也是保存在类定义之外发生的方法定义的对象。

在类或模块定义内部，`self` 被设置为正在定义的类或模块的对象。这意味着在类或模块定义内部设置的实例变量将对类或模块方法可用（因为当变量被定义和当方法执行时，`self` 将是相同的）：

| ​ | ​**class**​ Test |

| ​ | @var = 99 |

| ​ | ​**def**​ self.​**value_of_var**​ |

| ​ | @var |

| ​ | ​**end**​ |

| ​ | ​**end**​ |

| ​ |  |

| ​ | Test.​**value_of_var**​ ​*# => 99*​ |

`self` 在类定义期间被设置为类这一事实，结果证明是一个极其优雅的决定，但要理解原因，我们首先需要看看单例方法。

## 定义单例方法

Ruby 允许你定义特定于特定对象的方法。这些被称为单例方法。

这是一个简单的字符串对象和一个常规的、非单例方法调用：

| ​ | animal = ​*"cat"*​ |

| ​ | puts animal.​**upcase**​ |

*输出：*

| ​ | CAT |

此调用导致对象结构如下图所示：

![images/classes/basic_class.png](img/basic_class.png)

`animal` 变量指向一个对象，该对象包含（除其他外）字符串的值（`"cat"`）和指向对象类 `String` 的指针。

当我们调用 `animal.upcase` 时，Ruby 检查 `animal` 变量引用的对象，然后在从 `animal` 对象引用的类对象中查找方法 `upcase`。我们的 `animal` 是一个字符串，因此类 `String` 的所有方法都可用。

现在让我们让它更有趣一些。我们将在 `animal` 引用的字符串上定义一个单例方法。我们以前见过这种语法，我们使用一个包含对特定对象引用的方法名：

| ​ | animal = ​*"cat"*​ |

| ​ | ​**def**​ animal.​**speak**​ |

| ​ | puts ​*"The* ​​*#{*​self​*}*​​ *says miaow"*​ |

| ​ | ​**end**​ |

| ​ |  |

| ​ | animal.​**speak**​ |

| ​ | puts animal.​**upcase**​ |

*输出：*

| ​ | The cat says miaow |

| ​ | CAT |

对 `animal.speak` 的调用处理方式类似于之前调用 `animal.upcase` 的方式。Ruby 将 `self` 设置为字符串对象 `"cat"`（由 `animal` 引用），然后在该对象的类中查找名为 `speak` 的方法。令人惊讶的是，它找到了。这最初令人惊讶，因为 `"cat"` 的类是 `String`，而 `String` 没有 `speak` 方法。但是名为 `animal` 的特定对象有一个我们为该对象且仅为该对象定义的 `speak` 方法。

那么，Ruby 是否对这些定义在单个对象上的方法有某种特殊处理的魔法呢？

并不完全是。

当我们定义 `animal.speak`（`"cat"` 对象的单例方法）时，Ruby 创建了一个新的匿名类，并将 `speak` 方法放在该类中。这个匿名类有几个不同的名称，但你最有可能看到它被称为单例类（有时称为 eigenclass）。我们更喜欢前者，因为它与单例方法的概念相关联。

Ruby 中的每个对象都有可能拥有自己的单例类。当你定义一个单例类时，Ruby 会创建该匿名类并使其成为该对象的单例类。

你可以通过 `singleton_class` 方法访问该单例类，并且可以使用 `singleton_methods` 获取在那里定义的方法列表。

| ​ | animal = ​*"cat"*​ |

| ​ | ​**def**​ animal.​**speak**​ |

| ​ | puts ​*"The* ​​*#{*​self​*}*​​ *says miaow"*​ |

| ​ | ​**end**​ |

| ​ |  |

| ​ | animal.​**speak**​ |

| ​ | puts animal.​**class**​ |

| ​ | puts animal.​**singleton_class**​ |

| ​ | puts animal.​**singleton_methods**​ |

*输出：*

| ​ | The cat says miaow |

| ​ | String |

| ​ | #<Class:#<String:0x0000000103209258>> |

| ​ | speak |

如果一个对象有单例类，那是 Ruby 查找对象查找的第一个地方。就好像 Ruby 使 `String`（`"cat"` 的原始类）成为单例类的超类。图片如下所示：

![images/classes/basic_singleton_class.png](img/basic_singleton_class.png)

现在让我们跟踪对 `animal.speak` 的调用。Ruby 转到 `animal` 引用的对象，然后在其单例类中查找方法 `speak`。`animal` 对象的单例类是新创建的单例类，它包含我们需要的方法。

如果我们改为调用 `animal.upcase` 会发生什么？处理开始方式相同：Ruby 在单例类中查找方法 `upcase`，但未能找到。然后它遵循正常的处理规则并开始沿超类链向上查找。单例的超类是 `String`，Ruby 在那里找到了 `upcase` 方法。注意这里没有特殊处理——Ruby 方法调用总是以相同的方式沿对象链向上工作。

### 单例与类

早些时候，我们说过在类定义内部，`self` 被设置为正在定义的类对象。事实证明，这是 Ruby 对象模型中更优雅方面之一的基础。

回想一下，我们可以在 Ruby 中使用 `def self.xxx` 或（更少见）`def ClassName.xxx` 形式定义类方法：

| ​ | ​**class**​ Dave |

| ​ | ​**def**​ self.​**class_method_one**​ |

| ​ | puts ​*"Class method one"*​ |

| ​ | ​**end**​ |

| ​ | ​**def**​ Dave.​**class_method_two**​ |

| ​ | puts ​*"Class method two"*​ |

| ​ | ​**end**​ |

| ​ | ​**end**​ |

| ​ |  |

| ​ | Dave.​**class_method_one**​ |

| ​ | Dave.​**class_method_two**​ |

*输出：*

| ​ | Class method one |

| ​ | Class method two |

现在我们可以解释为什么这两种形式是相同的：在类定义内部，`self` 被设置为类对象 `Dave`。

但既然我们已经研究了单例方法，我们也知道，在 Ruby 中实际上不存在类方法这样的东西。前面的两个定义都在类对象上定义了单例方法。与所有其他单例方法一样，我们可以通过对象（在这种情况下，是类 `Dave`）来调用它们。

在我们在类 `Dave` 中创建两个单例方法之前，类对象中的类指针指向类 `Class`。（这是一个令人困惑的句子。另一种说法是“`Dave` 是一个类，所以 `Dave` 的类是类 `Class`”，但这也很令人困惑。）情况如下所示：

![images/classes/class_singleton.png](img/class_singleton.png)

定义方法后，类 `Dave` 的对象图如下所示：

![images/classes/class_singleton_after.png](img/class_singleton_after.png)

你看到单例类是如何创建的，就像 `animal` 示例一样吗？该类被插入为类 `Dave` 的单例类，而 `Dave` 的原始类成为这个新单例类的父类。

我们现在可以将 `self`（当前对象）的两种用法联系起来。我们讨论了如何在 `self` 中查找实例变量，我们讨论了如何在 `self` 上定义的单例方法成为类方法。让我们利用这些事实来访问类对象的实例变量：

| ​ | ​**class**​ Test |

| ​ | @var = 99 |

| ​ |  |

| ​ | ​**def**​ self.​**var**​ |

| ​ | @var |

| ​ | ​**end**​ |

| ​ |  |

| ​ | ​**def**​ self.​**var**​=(value) |

| ​ | @var = value |

| ​ | ​**end**​ |

| ​ | ​**end**​ |

| ​ |  |

| ​ | puts ​*"原始值 =* ​​*#{*​Test.​**var**​​*}*​​*"*​ |

| ​ | Test.​**var**​ = ​*"cat"*​ |

| ​ | puts ​*"新值 =* ​​*#{*​Test.​**var**​​*}*​​*"*​ |




*输出结果：*

| ​  | 原始值 = 99 |

| ​  | 新值 = cat |

Ruby 新手通常会尝试在类定义中直接设置实例变量（就像我们在前面代码中对 `@var` 所做的那样），然后试图从实例方法中访问这些变量。正如代码所示，这样做是行不通的，因为实例变量与其当前上下文中的 `self` 相关联。在类主体中定义的实例变量的上下文里，`self` 是类本身，因此在类主体中、方法之外定义的实例变量与类对象相关联，而不是与类的实例相关联。

### 访问单例类的另一种方式

我们已经了解了如何通过在方法定义中添加对象引用（例如使用 `def animal.speak` 这样的方式）在对象的单例类中创建方法。

你也可以使用 Ruby 的 `class << an_object` 表示法来访问单例类：

| ​  | `animal = "dog"` |
| ​  | `class << animal` |
| ​  | `def speak` |
| ​  | `puts "The #{self} says WOOF!"` |
| ​  | `end` |
| ​  | `end` |
| ​  |  |
| ​  | `animal.speak` |

*输出结果：*

| ​  | The dog says WOOF! |

在这种类定义内部，`self` 被设置为给定对象（本例中是 `animal`）的单例类。因为类定义返回的是类主体中最后执行的语句的值，我们可以利用这个事实来获取单例类对象：

| ​  | `animal = "dog"` |
| ​  | `def animal.speak` |
| ​  | `puts "The #{self} says WOOF!"` |
| ​  | `end` |
| ​  |  |
| ​  | `singleton = class << animal` |
| ​  | `def lie` |
| ​  | `puts "The #{self} lies down"` |
| ​  | `end` |
| ​  | `self # << return singleton class object` |
| ​  | `end` |
| ​  |  |
| ​  | `animal.speak` |
| ​  | `animal.lie` |
| ​  | `puts "Singleton class object is #{singleton}"` |
| ​  | `puts "It defines methods #{singleton.instance_methods - animal.methods}"` |
| ​  | `puts "You can also access it as #{animal.singleton_class}"` |
| ​  | `puts "And the list of methods as #{animal.singleton_methods}"` |

*输出结果：*

| ​  | The dog says WOOF! |
| ​  | The dog lies down |
| ​  | Singleton class object is #<Class:#<String:0x0000000100337628>> |
| ​  | It defines methods [] |
| ​  | You can also access it as #<Class:#<String:0x0000000100337628>> |
| ​  | And the list of methods as [:lie, :speak] |

请注意 Ruby 用来表示单例类的符号：`#<Class:#<String:...>>`。

Ruby 会采取一些措施来阻止你在其原始对象的上下文之外使用单例类。例如，你无法创建单例类的新实例：

| ​  | `singleton = class << "cat"; self; end` |
| ​  | `singleton.new` |

*输出结果：*

| ​  | from prog.rb:2:in `<main>' |
| ​  | prog.rb:2:in `new': can't create instance of singleton class (TypeError) |

让我们将关于实例变量、`self` 和单例类的知识结合起来。我们可以编写类级别的访问器方法，以便获取和设置在类对象中定义的实例变量的值。Ruby 已经提供了 `attr_accessor`，它为实例定义了 getter 和 setter 方法。通常，这些方法被定义为实例方法，因此会访问存储在类实例中的值。为了使它们能够与类级别的实例变量一起工作，我们必须在单例类中调用 `attr_accessor`：

| ​  | `class Test` |
| ​  | `@var = 99` |
| ​  |  |
| ​  | `class << self` |
| ​  | `attr_accessor :var` |
| ​  | `end` |
| ​  | `end` |
| ​  |  |
| ​  | `puts "Original value = #{Test.var}"` |
| ​  | `Test.var = "cat"` |
| ​  | `puts "New value = #{Test.var}"` |

*输出结果：*

| ​  | Original value = 99 |
| ​  | New value = cat |

## 继承与可见性

方法定义和类继承有一个小技巧，但它相当隐蔽。在类定义内部，你可以更改祖先类中方法的可见性。例如，你可以这样做：

| ​  | `class Base` |
| ​  | `def a_method` |
| ​  | `puts "Got here"` |
| ​  | `end` |
| ​  | `private :a_method` |
| ​  | `end` |
| ​  |  |
| ​  | `class MakeItPublic < Base` |
| ​  | `public :a_method` |
| ​  | `end` |
| ​  |  |
| ​  | `class KeepItPrivate < Base` |
| ​  | `end` |

在这个例子中，你可以在 `MakeItPublic` 类的实例中调用 `a_method`，但不能通过 `Base` 或 `KeepItPrivate` 的实例来调用。

那么，Ruby 是如何实现让一个方法具有两种不同可见性的壮举的呢？简单来说，它使用了“作弊”手段。

如果子类更改了父类中方法的可见性，Ruby 实际上会在子类中插入一个隐藏的代理方法，该方法使用 `super` 调用原始方法。然后，它将该代理方法的可见性设置为你请求的任何值。

例如，你可能有这段代码：

| ​  | `class MakeItPublic < Base` |
| ​  | `public :a_method` |
| ​  | `end` |

这实际上等同于：

| ​  | `class MakeItPublic < Base` |
| ​  | `def a_method(*)` |
| ​  | `super` |
| ​  | `end` |
| ​  | `public :a_method` |
| ​  | `end` |

对 `super` 的调用可以访问父类的方法，无论其可见性如何，因此这种重写允许子类覆盖其父类的可见性规则。

## 模块与混入

正如我们在混入中看到的，当你将一个模块包含到 Ruby 类中时，该模块中的实例方法将作为该类的实例方法可用，如下所示：

| ​  | `module Logger` |
| ​  | `def log(msg)` |
| ​  | `STDERR.puts Time.now.strftime("%H:%M:%S: ") + "#{self} (#{msg})"` |
| ​  | `end` |
| ​  | `end` |
| ​  |  |
| ​  | `class Song` |
| ​  | `include Logger` |
| ​  | `end` |
| ​  |  |
| ​  | `s = Song.new` |
| ​  | `s.log("created")` |

*输出结果：*

| ​  | 17:16:19: #<Song:0x0000000104717708> (created) |

Ruby 实现 `include` 的方式非常简单。你包含的模块被添加为正在定义的类的祖先。就好像该模块是它被混入的类的父类。描述到此本应结束，但有一个小问题。因为模块被注入到超类链中，它本身必须持有对原始父类的引用。否则，就无法遍历超类链来查找方法。但是，你可以将同一个模块混入许多不同的类中，而这些类可能具有完全不同的超类链。如果只有一个模块对象被混入所有这些类，就无法为每个类跟踪不同的超类。

为了解决这个问题，Ruby 使用了一个巧妙的技巧。当你在 `Example` 类中包含一个模块时，Ruby 会构造一个新的类对象，使其成为 `Example` 的超类，然后将新类的超类设置为 `Example` 的原始超类。然后，它以某种方式从这个新类对象引用模块的方法，使得当你在这个类中查找方法时，实际上是在模块中查找，如下图所示：

![images/classes/include_module.png](img/include_module.png)

这种安排的一个很好的副作用是，如果你在将模块包含到类中之后更改了该模块，这些更改会反映在该类（以及该类的对象）中。通过这种方式，模块的行为与类完全一样：

| ​  | `module Mod` |
| ​  | `def greeting` |
| ​  | `"Hello"` |
| ​  | `end` |
| ​  | `end` |
| ​  |  |
| ​  | `class Example` |
| ​  | `include Mod` |
| ​  | `end` |




| ​  |  |

| ​  | `ex = Example.new` |

| ​  | `puts "Before change, greeting is #{ex.greeting}"` |

| ​  |  |

| ​  | `module Mod` |

| ​  | `def greeting` |

| ​  | `"Hi"` |

| ​  | `end` |

| ​  | `end` |

| ​  |  |

| ​  | `puts "After change, greeting is #{ex.greeting}"` |

*输出结果：*

| ​  | Before change, greeting is Hello |

| ​  | After change, greeting is Hi |

如果一个模块本身包含了其他模块，那么任何包含该模块的类都会被添加一个代理类链——每个直接或间接包含的模块对应一个代理类。

最后，Ruby 在继承链中只会包含一个特定的模块一次。包含一个已被你的某个超类包含的模块不会产生任何效果。

### 使用 prepend

Ruby 允许你使用 `prepend` 方法将模块放置在方法查找链的不同位置。从逻辑上讲，`prepend` 的行为与 `include` 类似，但被 prepend 的模块中的方法优先于宿主类中的方法。Ruby 通过插入一个虚拟类来替代原始宿主类，从而实现了这一魔法。实际上，它在原始类之上插入了虚拟类，将方法从原始类移动到副本中，然后在两者之间插入被 prepend 的模块。

如果被 prepend 的模块中的方法与原始类中的方法同名，它将被调用，而不是原始方法。被 prepend 的方法随后可以使用 `super` 调用原始方法：

| ​  | `module VanityPuts` |

| ​  | `def puts(*args)` |

| ​  | `args.each do |arg|` |

| ​  | `super("Dave says: #{arg}")` |

| ​  | `end` |

| ​  | `end` |

| ​  | `end` |

| ​  |  |

| ​  | `class Object` |

| ​  | `prepend VanityPuts` |

| ​  | `end` |

| ​  |  |

| ​  | `puts "Hello and", "goodbye"` |

*输出结果：*

| ​  | Dave says: Hello and |

| ​  | Dave says: goodbye |

但这里有个问题——我们刚刚对 `Object` 类所做的更改是全局性的。我们稍后在讨论 refinements 时会看到如何管理这一点。

### 使用 extend

`include` 方法实际上是将一个模块添加为 `self` 的超类。此方法在类定义中使用，以使模块中的实例方法对该类的实例可用。

然而，有时将实例方法直接添加到特定对象而不是其类会很有用。例如，你可能希望将方法直接添加到一个你希望被视为类方法的类对象上。你可以使用 `Module#extend` 来实现这一点。以下是一个示例：

| ​  | `module Humor` |

| ​  | `def tickle` |

| ​  | `"#{self} says hee, hee!"` |

| ​  | `end` |

| ​  | `end` |

| ​  |  |

| ​  | `obj = "Grouchy"` |

| ​  | `obj.extend(Humor)` |

| ​  | `obj.tickle # => "Grouchy says hee, hee!"` |

停下来思考一下这可能是如何实现的。

当 Ruby 在此代码示例中执行 `obj.tickle` 时，它会执行通常的技巧，在 `obj` 的类中查找名为 `tickle` 的方法。为了使 `extend` 工作，它必须将 `Humor` 模块的实例方法添加到 `obj` 类的超类链中。就像单例方法定义一样，Ruby 为 `obj` 创建一个单例类，然后在该类中包含 `Humor` 模块。为了证明这就是全部发生的事情，以下是当前 Ruby 解释器中 `extend` 的 C 实现：

```c
void
rb_extend_object(VALUE obj, VALUE module)
{
    rb_include_module(rb_singleton_class(obj), module);
}
```

`extend` 有一个有趣的技巧。如果你在类定义中使用它，模块的方法将成为类方法。这是因为调用 `extend` 等同于 `self.extend`，因此方法被添加到 `self`，而在类定义中 `self` 就是类本身。

以下是在类级别添加模块方法的示例：

| ​  | `module Humor` |

| ​  | `def tickle` |

| ​  | `"#{self} says hee, hee!"` |

| ​  | `end` |

| ​  | `end` |

| ​  |  |

| ​  | `class Grouchy` |

| ​  | `extend Humor` |

| ​  | `end` |

| ​  |  |

| ​  | `Grouchy.tickle # => "Grouchy says hee, hee!"` |

稍后，在*类方法和模块*中，我们将看到如何使用 `extend` 向类添加宏风格的方法。

### 使用 Refinements

我们之前研究了通过在模块中定义方法的修改版本，然后在类中 prepend 该模块来对内置类进行更改。当我们随后在类的实例上调用该方法时，它会首先找到模块中的版本。我们还看到 Ruby 允许你重新打开现有的类或模块并向其添加新方法。当我们随后使用该类的实例时，新方法与之前定义的方法并存。

这些技术历史悠久，像 Ruby on Rails 这样的框架也依赖它们。但它们是有代价的。我们使用 `prepend` 和猴子补丁所做的任何更改对我们运行的应用程序都是全局性的。它们不仅适用于我们为应用程序编写的代码，也适用于应用程序运行时我们使用的所有库和 gem 中的代码。

有可能一个使我们的代码更容易编写的更改会破坏我们依赖的其他人的库代码。这在理论上显然是个问题。它在实践中会发生吗？实际上，令人惊讶的是很少发生。但你永远无法确定事情会完全按你预期的方式运作。即使你自己没有覆盖这些类，也有可能你使用的两个独立库对第三方类的补丁发生了冲突。

Ruby 有一个称为 refinements 的特性。它们允许你进行这些局部更改，而不会影响你正在编写的文件之外的代码。使用 refinements 的目标是继续允许你对现有类进行更改，但只允许这些更改在你明确表示它们生效时才生效。这些更改不再是全局性的，而且当在文件中使用添加的方法时，一个明确的语句会说明添加的方法来自哪里。这意味着代码的读者更容易找到来源。

现在，在继续之前，这里有一个强制性的警告。Refinements 自 Ruby 2.0 以来一直是其一部分，但其实际采用率很低。在野外很少看到 refinements。尽管它们在理论上似乎解决了问题，但似乎没有多少团队发现它们在事实上解决了问题。

Refinement 是一种打包对一个或多个类进行一组更改的方式。这些 refinements 在模块内定义。然后你可以选择在源文件中使用带有 refinements 的模块，在这种情况下，更改将应用于该模块中 refinement 使用点之后的源代码。但是，此文件之外的代码不受影响。或者，你可以选择在模块或类内部使用带有 refinements 的模块，在这种情况下，refinement 适用于该模块或类内部，但不适用于其外部。

让我们具体化一下。以下是使用 refinements 重写的 `puts` 的一个自定义版本：

[metaprogramming/vanity_puts.rb](http://media.pragprog.com/titles/ruby5/code/metaprogramming/vanity_puts.rb)

```ruby
module VanityPuts
  refine Object do
    private def puts(*args)
      args.each do |arg|
        Kernel.puts("Dave says: #{arg}")
      end
    end
  end
end
```




精炼（refinement）被包含在模块 `VanityPuts` 中。`refine Object do` 这一行开始了定义。这里发生的是，我们调用了 `Module#refine` 方法，其接收者是 `VanityPuts` 模块。`refine` 方法接受一个参数（一个类或模块）和一个代码块。在代码块内，你可以定义希望在该类中更新的方法。此时，对底层类并未做任何更改。你定义了一个方法，但尚未告诉 Ruby 去使用它。

这正是 `using` 方法的作用：

```ruby
# [metaprogramming/use_in_class.rb](http://media.pragprog.com/titles/ruby5/code/metaprogramming/use_in_class.rb)
require_relative "vanity_puts"

class DavesStuff
  using VanityPuts

  def greet(msg)
    puts msg
  end
end

DavesStuff.new.greet("in DavesStuff")
```

*输出：*

```
Dave says: in DavesStuff
```

你向它提供一个包含一个或多个精炼的模块，它会标记被精炼的对象，并表示“在此方法作用域的剩余部分，当你调用 `Object` 的实例时，首先检查该方法是否能在精炼中找到。如果可以，则调用它；否则，调用原始方法。”

基本的作用域规则是，精炼通过调用 `using` 在源文件中被激活。如果 `using` 在模块或类内部被调用，那么该精炼在该定义的持续期间内有效。

你也可以在文件的顶层调用 `using`，在这种情况下，对于该源文件的剩余部分，该精炼中定义的方法将在该源文件中尚未定义的任何类或方法内部生效：

```ruby
# [metaprogramming/use_in_file.rb](http://media.pragprog.com/titles/ruby5/code/metaprogramming/use_in_file.rb)
require_relative "vanity_puts"
using VanityPuts
puts "Hello", "world"
```

*输出：*

```
Dave says: Hello
Dave says: world
```

让我们更进一步。我们将定义三个源文件。

这是一个包含精炼定义的文件：

```ruby
# [metaprogramming/ref1/vanity_refinement.rb](http://media.pragprog.com/titles/ruby5/code/metaprogramming/ref1/vanity_refinement.rb)
module VanityPuts
  refine Object do
    private def puts(*args)
      args.each do |arg|
        Kernel.puts("Dave says: #{arg}")
      end
    end
  end
end
```

这是一个使用此精炼的文件：

```ruby
# [metaprogramming/ref1/file_using_refinement.rb](http://media.pragprog.com/titles/ruby5/code/metaprogramming/ref1/file_using_refinement.rb)
class VanityShouter
  using VanityPuts

  def shout(msg)
    puts(msg.upcase)
  end
end

VanityShouter.new.shout("I'm here!")
```

最后，让我们从第三个文件运行它们：

```ruby
# [metaprogramming/ref1/main_program.rb](http://media.pragprog.com/titles/ruby5/code/metaprogramming/ref1/main_program.rb)
require_relative "vanity_refinement"

puts "About to require file using refinement"
require_relative "file_using_refinement"
puts "Back from require"

VanityShouter.new.shout("finished")
```

*输出：*

```
About to require file using refinement
Dave says: I'M HERE!
Back from require
Dave says: FINISHED
```

请注意主程序中的 `puts` 调用是普通的，但使用精炼的文件中的调用带有 vanity 前缀。

### 使用精炼进行设计

通常，精炼可以在任何你想要扩展或猴子补丁第三方工具的地方使用。主要有两种用例。

第一种情况是，开发者希望为自己的使用而修改第三方类。例如，Rake 经常使用 `system` 方法调用外部程序，它可能希望修改内置的 `system` 版本，以便以不同的方式记录错误。但它不希望这种日志记录应用于 Rake 之外的其他 `system` 调用。在这种情况下，代码可以在其自身的源文件中局部使用精炼。精炼将是一个实现细节，对代码的用户隐藏。

第二种用例是，库作者将精炼作为外部接口的一部分提供。例如，Rails Active Support gem 在数字上定义了诸如 `hours`、`minutes` 和 `ago` 等方法，允许你编写 `3.days.ago`。目前，这些对数字的更改是全局的。但是，使用精炼，Rails 团队可以编写新方法，但不将它们添加到任何系统类中。相反，他们的 API 会记录如何仅在那些使用它们的源文件中自行添加它们。他们可能会告诉你在任何需要使用它们的源文件中这样写：

```ruby
using Rails::Extensions::Durations
```

还有更多潜在的用例。而且我们提到的两种用例并非互斥。例如，Rails 框架可能希望自身使用这些与持续时间相关的方法，同时也通过文档化的精炼提供它们。

## 元编程：类级别宏

如果你使用 Ruby 有一段时间了，你很可能用过 `attr_accessor`，这个方法为实例变量定义读取器和写入器方法：

```ruby
class Song
  attr_accessor :duration
end
```

如果你写过 Ruby on Rails 应用程序，你可能用过 `has_many`：

```ruby
class Album < ActiveRecord::Base
  has_many :tracks
end
```

这些都是在幕后生成代码的类级别方法的例子。由于它们会展开成更大的东西，人们有时称这类方法为宏。

让我们创建一个简单的例子，然后将其扩展成更实际的东西。我们将从实现一个简单的方法开始，该方法为类的实例添加日志功能。我们之前使用模块做过这件事。这次我们将使用类级别方法来做。这是第一次迭代：

```ruby
# [metaprogramming/logging_0.rb](http://media.pragprog.com/titles/ruby5/code/metaprogramming/logging_0.rb)
class Example
  def self.add_logging
    def log(msg)
      $stderr.puts("#{Time.now.strftime("%H:%M:%S: ")} #{self} (#{msg})")
    end
  end

  add_logging
end

ex = Example.new
ex.log("hello")
```

*输出：*

```
17:16:20: #<Example:0x0000000104e77610> (hello)
```

这是一段有点傻的代码，因为它在一个非常具体的类中包含了一个非常通用的关注点——日志记录。但请耐心等待——它会变得更好。而且我们仍然可以从中学习。首先，请注意 `add_logging` 是一个类方法——它在类对象的单例类中定义。这意味着我们可以在类定义中稍后调用它，而无需显式接收者，因为在类定义内部 `self` 被设置为类对象。

然后，请注意 `add_logging` 方法包含一个嵌套的方法定义。这个内部定义只有在我们调用 `add_logging` 方法时才会被执行。结果是，`log` 将被定义为类 `Example` 的一个实例方法。

让我们再进一步。我们可以在一个类中定义 `add_logging` 方法，然后在子类中使用它。这之所以可行，是因为单例类层次结构与常规类层次结构是平行的。因此，父类中的类方法在子类中也可用，如下例所示：




[metaprogramming/logging_1.rb](http://media.pragprog.com/titles/ruby5/code/metaprogramming/logging_1.rb)

```ruby
class Logger
  def self.add_logging
    def log(msg)
      $stderr.puts("#{Time.now.strftime("%H:%M:%S: ")} #{self} (#{msg})")
    end
  end
end

class Example < Logger
  add_logging
end

ex = Example.new
puts ex.log("hello")
```

*输出结果：*

```
17:16:20: #<Example:0x00000001049b9718> (hello)
```

回想一下本节开头的两个例子。它们的工作方式与我们的 `add_logging` 示例相同。`attr_accessor` 是在 `Module` 类中定义的实例方法，因此在所有模块和类定义中都可用。`has_many` 是在 Rails `ActiveRecord` 模块的 `Base` 类中定义的类方法，因此对所有继承自 `ActiveRecord::Base` 的类都可用。

这个例子仍然不是特别有说服力。直接将 `log` 方法作为 `Logger` 类的实例方法添加进去仍然会更容易。但是，如果我们想为每个使用它的类构造一个不同版本的 `log` 方法，会发生什么呢？例如，让我们添加一个功能，在每条日志消息的开头添加一个简短的、特定于类的标识字符串。我们希望能够这样写：

```ruby
class Song < Logger
  add_logging "Song"
end

class Album < Logger
  add_logging "CD"
end
```

为了做到这一点，让我们动态地定义 `log` 方法。我们不能再使用直接的 `def…end` 风格定义——这样做不允许我们动态地确定方法的行为。相反，我们将使用 Ruby 元编程的基石之一：`define_method`。它接受一个方法名和一个代码块，定义一个具有给定名称的方法，并将代码块作为方法体。代码块定义中的任何参数都将成为被定义方法的参数：

[metaprogramming/logging_2.rb](http://media.pragprog.com/titles/ruby5/code/metaprogramming/logging_2.rb)

```ruby
class Logger
  def self.add_logging(id_string)
    define_method(:log) do |msg|
      now = Time.now.strftime("%H:%M:%S")
      $stderr.puts("#{now}-#{id_string}: #{self} (#{msg})")
    end
  end
end

class Song < Logger
  add_logging "Tune"
end

class Album < Logger
  add_logging "CD"
end

song = Song.new
puts song.log("rock on")
```

*输出结果：*

```
17:16:20-Tune: #<Song:0x00000001006f8e88> (rock on)
```

这段代码中有一个重要的细微之处。`log` 方法的主体包含这一行：

```ruby
$stderr.puts("#{now}-#{id_string}: #{self} (#{msg})")
```

`now` 的值是一个局部变量，`msg` 是代码块的参数。但 `id_string` 是外层 `add_logging` 方法的参数。它在代码块内部可以访问，因为代码块定义会创建闭包，允许代码块定义时的上下文被携带并在使用代码块时使用。在这种情况下，我们从一个类级方法中获取一个值，并在我们定义的实例方法中使用它。这是创建这类类级宏时的常见模式。

除了将参数从类方法传递到被定义方法的主体中，我们还可以使用参数来动态确定要创建的方法的名称。下面是一个例子，它创建了一种新型的 `attr_accessor`，可以记录对给定实例变量的所有赋值：

[metaprogramming/accessor_1.rb](http://media.pragprog.com/titles/ruby5/code/metaprogramming/accessor_1.rb)

```ruby
class AttrLogger
  def self.attr_logger(name)
    attr_reader name

    define_method(:"#{name}=") do |val|
      puts "Assigning #{val.inspect} to #{name}"
      instance_variable_set("@#{name}", val)
    end
  end
end

class Example < AttrLogger
  attr_logger :value
end

ex = Example.new
ex.value = 123
puts "Value is #{ex.value}"
ex.value = "cat"
puts "Value is now #{ex.value}"
```

*输出结果：*

```
Assigning 123 to value
Value is 123
Assigning "cat" to value
Value is now cat
```

同样，我们利用了定义方法体的代码块是一个闭包这一事实，在日志消息字符串中访问属性的名称。请注意，我们还利用了 `attr_reader` 只是一个类方法这一事实——我们可以在类方法内部调用它来为我们的属性定义读取器方法。这里还有另一处元编程——我们使用 `instance_variable_set` 来设置实例变量的值。`instance_variable_set` 的参数可能出乎意料——它是一个以 `@` 开头的字符串，包含你要设置的变量的名称。还有一个对应的 `instance_variable_get` 方法，用于获取命名实例变量的值。

### 类方法与模块

你可以在一个类中定义类方法，然后在该类的子类中使用它们。但是，对于我们一直在展示的这类元编程，使用子类化通常是不合适的，因为我们要么已经需要继承某个其他类，要么我们的设计美学反对让 `Song` 成为 `Logger` 的子类。

在这些情况下，你可以使用一个模块来容纳你的元编程实现。正如我们所看到的，在类定义内部使用 `extend` 会将模块中的方法作为类方法添加到正在定义的类中：

[metaprogramming/accessor_2.rb](http://media.pragprog.com/titles/ruby5/code/metaprogramming/accessor_2.rb)

```ruby
module AttrLogger
  def attr_logger(name)
    attr_reader name

    define_method(:"#{name}=") do |val|
      puts "Assigning #{val.inspect} to #{name}"
      instance_variable_set("@#{name}", val)
    end
  end
end

class Example
  extend AttrLogger
  attr_logger :value
end

ex = Example.new
ex.value = 123
puts "Value is #{ex.value}"
ex.value = "cat"
puts "Value is now #{ex.value}"
```

*输出结果：*

```
Assigning 123 to value
Value is 123
Assigning "cat" to value
Value is now cat
```

如果你想同时向正在定义的类添加类方法和实例方法，事情会变得有点棘手。这里有一种在 Rails 实现中广泛使用的技术。这种技术利用了一个 Ruby 钩子方法 `included`，当你将一个模块包含到一个类中时，Ruby 会自动调用它。它接收正在定义的类的类对象：

[metaprogramming/accessor_3.rb](http://media.pragprog.com/titles/ruby5/code/metaprogramming/accessor_3.rb)

```ruby
module GeneralLogger
  # 要添加到任何包含我们的类中的实例方法
  def log(msg)
```




# 结构体与子类表达式

在 Ruby 中，我们已经了解可以使用 `<` 来创建超类关系：

```ruby
class Parent
  ...
end

class Child < Parent
  ...
end
```

你可能不知道的是，`<` 右侧的内容不必仅仅是一个类名；它可以是任何返回类对象的表达式。在这个代码示例中，我们使用了常量 `Parent`。常量是表达式的一种简单形式，在这种情况下，常量 `Person` 持有我们定义的第一个类的类对象。

Ruby 自带一个名为 `Struct` 的类，它允许你定义包含简单数据属性的类。例如，你可以这样写：

```ruby
Person = Struct.new(:name, :address, :likes)

dave = Person.new('Dave', 'TX')
dave.likes = "Programming Languages"
puts dave
```

输出结果：

```
#<struct Person name="Dave", address="TX", likes="Programming Languages">
```

`Struct.new(...)` 的返回值是一个类对象。通过将其赋值给常量 `Person`，我们之后就可以像使用任何其他类一样使用 `Person`。

但假设我们想要更改结构体的 `to_s` 方法。我们可以通过打开类并编写以下方法来实现：

```ruby
Person = Struct.new(:name, :address, :likes)
class Person
  def to_s
    "#{self.name} lives in #{self.address} and likes #{self.likes}"
  end
end
```

我们可以通过编写以下代码更优雅地实现这一点（尽管需要额外创建一个类对象）：

```ruby
class Person < Struct.new(:name, :address, :likes)
  def to_s
    "#{self.name} lives in #{self.address} and likes #{self.likes}"
  end
end

dave = Person.new('Dave', 'Texas')
dave.likes = "Programming Languages"
puts dave
```

输出结果：

```
Dave lives in Texas and likes Programming Languages
```

这个机制非常有用，因此 `Struct` 提供了一个快捷方式，通过接受一个代码块，你可以在其中为 `Struct` 定义自己的方法，如下所示：

```ruby
Person = Struct.new(:name, :address, :likes) do
  def to_s
    "#{self.name} lives in #{self.address} and likes #{self.likes}"
  end
end

dave = Person.new('Dave', 'Texas')
dave.likes = "Programming Languages"
puts dave
```

输出结果：

```
Dave lives in Texas and likes Programming Languages
```

## 使用 Data 创建不可变结构体

结构体通常用于创建小型类，这些类表示具有最小行为的受限、封装的值，但将值视为一个整体（例如具有 `x` 和 `y` 坐标的点）很有用。有时让这些值不可变也很有用，这意味着它们的值不能被更改。不可变对象在跨线程共享对象时更容易推理和管理。

在 Ruby 中实现真正的不可变性很困难，但你可以使用 `Data` 类来实现。你使用 `Data.define` 来创建一个具有特定属性集的新类。创建新类后，你可以使用位置参数或关键字参数来构造实例。

```ruby
LineItem = Data.define(:name, :price_in_cents, :count)
li_1 = LineItem.new("Apple", 105, 3)
li_2 = LineItem.new(name: "Orange", count: 2, price_in_cents: 75)

li_1.name # => "Apple"
li_2.price_in_cents # => 75
```

一旦你有了一个 `Data` 实例，你可以使用 `to_h` 将其转换为哈希。

由于实例是不可变的，你不能直接设置属性，但你可以使用 `with` 创建一个新实例：

```ruby
LineItem = Data.define(:name, :price_in_cents, :count)
li_1 = LineItem.new("Apple", 105, 3)
li_2 = li_1.with(name: "Orange")
```

新实例是使用传递给 `with` 的任何关键字参数以及原始实例中未包含的属性的值创建的。包含与属性不匹配的关键字参数会引发错误。

## 动态创建类

让我们看一些 Ruby 代码：

```ruby
class Example
end

ex = Example.new
```

当我们调用 `Example.new` 时，我们是在类对象 `Example` 上调用 `new` 方法。这是一个常规的方法调用——Ruby 在对象的类中查找 `new` 方法（而 `Example` 的类是 `Class`）并调用它。因此，我们也可以直接调用 `Class#new` 在运行时动态创建一个新类：

```ruby
some_class = Class.new
puts some_class.class
```

如果你向 `Class.new` 传递一个代码块，该代码块将用作类的主体：

```ruby
some_class = Class.new do
  def self.class_method
    puts "In class method"
  end

  def instance_method
    puts "In instance method"
  end
end

some_class.class_method
obj = some_class.new
obj.instance_method
```

输出结果：

```
In class method
In instance method
```

默认情况下，这些类将是 `Object` 的直接子类。你可以通过将父类作为参数传递来为它们指定不同的父类。





## 类如何获得名称

你可能已经注意到，通过 `Class.new` 创建的类没有名称。然而，如果你将一个无名类的类对象赋值给一个常量，Ruby 会自动以该常量的名称为类命名：

```ruby
some_class = Class.new
obj = some_class.new
puts "Initial name is #{some_class.name}"
SomeClass = some_class
puts "Then the name is #{some_class.name}"
puts "also works via the object: #{obj.class.name}"
```

*输出：*

```
Initial name is
Then the name is SomeClass
also works via the object: SomeClass
```

我们可以利用这些动态构建的类，以有趣的方式扩展 Ruby。例如，下面是对 Ruby `Struct` 类的一个简单重新实现：

```ruby
def MyStruct(*keys)
  Class.new do
    attr_accessor *keys

    def initialize(hash)
      hash.each do |key, value|
        instance_variable_set("@#{key}", value)
      end
    end
  end
end

Person = MyStruct :name, :address, :likes
dave = Person.new(name: "dave", address: "TX", likes: "Stilton")
chad = Person.new(name: "chad", likes: "Jazz")
chad.address = "Berlin"

puts "Dave's name is #{dave.name}"
puts "Chad lives in #{chad.address}"
```

*输出：*

```
Dave's name is dave
Chad lives in Berlin
```

## 使用 `instance_eval` 和 `class_eval`

无论你在 Ruby 程序的哪个位置，`self` 的值始终由你在代码中的位置决定。有时，能够管理这种关系并暂时改变 `self` 的值会很有用。

`Module#instance_eval`、`Module#class_eval` 和 `Module#module_eval` 方法允许你将 `self` 设置为任意对象，在一个代码块中以该对象作为 `self` 来执行代码，然后重置 `self`：

```ruby
"cat".instance_eval do
  puts "Upper case = #{upcase}"
  puts "Length is #{self.length}"
end
```

*输出：*

```
Upper case = CAT
Length is 3
```

在 `instance_eval` 代码块内部，变量 `self` 被临时赋予接收 `instance_eval` 消息的对象的值。

所有 `_eval` 方法都接受一个字符串而不是代码块参数，该字符串由 Ruby 以接收者作为 `self` 来执行。但字符串版本被认为是危险的，你不应该使用它。首先，它很慢——调用 `eval` 实际上是在执行字符串中的代码之前先对其进行编译。但更糟糕的是，来自字符串的 `eval` 可能很危险。如果有任何可能，外部数据——来自你应用程序外部的东西——最终会出现在 `eval` 的字符串参数中，那么你就存在一个安全漏洞，因为这些外部数据可能最终包含任意代码，而你的应用程序会盲目地执行这些代码。

`class_eval` 和 `instance_eval` 都在代码块执行期间设置 `self`。但它们在为方法定义设置环境的方式上有所不同。当接收者是一个类时，这可能会产生很大的差异。`class_eval` 方法设置环境的方式就像你在类定义的主体中一样，因此当接收者是一个类时，方法定义将在该类中定义实例方法：

```ruby
class MyClass
end

MyClass.class_eval do
  def instance_method
    puts "In an instance method"
  end
end

obj = MyClass.new
obj.instance_method
```

*输出：*

```
In an instance method
```

相比之下，调用 `instance_eval` 的作用就像你在 `self` 的单例类内部工作一样。

因此，如果接收者是一个类，你定义的任何方法都将成为该类的单例方法，也就是说，它们将成为类方法：

```ruby
class MyClass
end

MyClass.instance_eval do
  def class_method
    puts "In a class method"
  end
end

MyClass.class_method
```

*输出：*

```
In a class method
```

记住 `class_eval` 和 `instance_eval` 指的是 `self` 被替换的上下文——而不是在代码块内部定义的方法的类型，这可能会有所帮助。对于方法定义，`class_eval` 定义实例方法，而 `instance_eval` 定义类方法。

Ruby 有这些方法的变体。`instance_exec`、`class_exec` 和 `module_exec` 的行为与其 `_eval` 对应方法完全相同，但只有代码块版本（也就是说，它们不接受字符串）。传递给这些方法的任何参数都将作为代码块参数传递给代码块。这是一个重要的特性。使用 `_eval`，无法将实例变量传递给传递给 `_eval` 方法的代码块——因为 `self` 被调用改变了，这些变量超出了作用域。使用 `_exec` 形式，你可以将它们传递进去：

```ruby
@animal = "cat"
"dog".instance_exec(@animal) do |other|
  puts "#{other} and #{self}"
end
```

*输出：*

```
cat and dog
```

### `instance_eval` 和常量

使用 `instance_eval` 时，常量在其被引用的词法作用域中查找。这个（人为的）示例展示了这种行为：

```ruby
module One
  CONST = "Defined in One"
  def self.eval_block(&block)
    instance_eval(&block)
  end
end

module Two
  CONST = "Defined in Two"
  def self.call_eval_block
    One.eval_block do
      CONST
    end
  end
end

Two.call_eval_block # => "Defined in Two"
```

### `instance_eval` 和领域特定语言

事实证明，`instance_eval` 在某一类领域特定语言（DSL）中扮演着关键角色。例如，我们可能正在为海龟图形编写一个简单的 DSL。在海龟图形系统中，你想象有一只海龟，你可以命令它向前移动 `n` 个方格、向左转和向右转。你还可以让海龟抬起和放下画笔。如果画笔放下，将会绘制一条线来追踪海龟随后的移动。现实中很少有这种海龟，所以我们倾向于在计算机中模拟它们。要绘制三个 5x5 的正方形，我们可能会编写以下代码：

```ruby
3.times do
  forward(8)
  pen_down
  4.times do
    forward(4)
    left
  end
  pen_up
end
```

是的，这段代码中的 `forward(4)` 是正确的。初始点总是会被绘制。

显然，`pen_down`、`forward`、`left` 和 `pen_up` 可以作为 Ruby 方法来实现。但这个 API 的所有方法都是在没有接收者的情况下调用的。为了使其工作，我们必须要么在一个定义了这些方法（或是此类方法的子类）的类内部，要么必须将这些方法设为全局方法。这两种方式都无法使 API 像我们这里定义的这样简单。




# `instance_eval` 与 Hook 方法

`instance_eval` 来拯救了。我们可以定义一个 `Turtle` 类，将所需的各种方法定义为实例方法。我们还将定义一个 `walk` 方法来执行我们的 turtle DSL，以及一个 `draw` 方法来绘制最终的图片：

```ruby
class Turtle
  def left; ... end
  def right; ... end
  def forward(n); ... end
  def pen_up; .. end
  def pen_down; ... end
  def walk(...); end
  def draw; ... end
end
```

如果我们正确实现了 `walk`，我们就可以这样编写代码：

```ruby
turtle = Turtle.new
turtle.walk do
  3.times do
    forward(8)
    pen_down
    4.times do
      forward(4)
      left
    end
    pen_up
  end
end
turtle.draw
```

在 `walk` 块内部，我们希望所有方法都以 `turtle` 作为接收者，但它们的隐式接收者是 `self`。而如上所述，`self` 是基于定义整个块的类或位置，而不是名为 `turtle` 的对象。

那么，`walk` 的正确实现是什么？显然，我们必须使用 `instance_eval`，因为我们希望块中的 DSL 命令调用 `turtle` 对象中的方法。我们还必须安排将传递给 `walk` 方法的块传递给 `instance_eval` 调用进行求值。我们的实现如下：

```ruby
def walk(&)
  instance_eval(&)
end
```

注意我们如何使用 Ruby 的匿名块语法来捕获传递给 `walk` 的块，并将其原样作为块传递给 `instance_eval`。

这是 `instance_eval` 的一个好用法吗？这取决于具体情况。好处是块内的代码看起来很简单——你不必显式指定接收者：

```ruby
4.times do
  turtle.forward(4)
  turtle.left
end
```

然而，有一个缺点。在块内部，作用域可能不是你想象的那样，所以这段代码不会工作：

```ruby
@size = 4
turtle.walk do
  4.times do
    turtle.forward(@size)
    turtle.left
  end
end
```

实例变量是在 `self` 中查找的，而块中的 `self` 与设置实例变量 `@size` 的代码中的 `self` 不是同一个。由于这种混淆，你可能想要避免使用这种风格的 `instance_eval` 块。

## 使用 Hook 方法

在 *类方法与模块* 中，我们在 `GeneralLogger` 模块中定义了一个名为 `included` 的方法。当这个模块被包含在一个类中时，Ruby 会自动调用这个 `included` 方法，允许我们的模块向宿主类添加类方法。

`included` 是一个 hook 方法（有时称为回调）的示例。Hook 方法是你编写的方法，但 Ruby 在解释器内部当某个特定事件发生时会调用它。解释器通过名称查找这些方法。如果你在正确的上下文中定义了一个具有适当名称的方法，Ruby 将在相应事件发生时调用它。

可以从解释器内部调用的方法有：

**与方法相关的 hook**

`method_added`、`method_missing`、`method_removed`、`method_undefined`、`singleton_method_added`、`singleton_method_removed`、`singleton_method_undefined`

**与类和模块相关的 hook**

`append_features`、`const_missing`、`extend_object`、`extended`、`included`、`inherited`、`initialize_clone`、`initialize_copy`、`initialize_dup`

**对象序列化 hook**

`marshal_dump`、`marshal_load`

**强制转换 hook**

`coerce`、`induced_from`、各种 `to_xxx` 方法

我们不会在本章讨论所有这些方法——相反，我们只会展示几个使用示例。

### `inherited` Hook

如果一个类定义了一个名为 `inherited` 的类方法，Ruby 将在该类被子类化时（即任何类继承自原始类时）调用该方法。

这个 hook 经常用于基类需要跟踪其子类的情况。例如，在线商店可能提供多种运输选项。每个选项可能由一个单独的类表示，这些类中的每一个都可能是单个 `Shipping` 类的子类。这个父类可以通过记录每个子类化它的类来跟踪所有不同的运输选项。当需要向用户显示运输选项时，应用程序可以调用基类，要求它提供其子类的列表：

[metaprogramming/shipping.rb](http://media.pragprog.com/titles/ruby5/code/metaprogramming/shipping.rb)

```ruby
class Shipping # Base class
  @children = [] # this variable is in the class, not instances

  def self.inherited(child)
    @children << child
  end

  def self.shipping_options(weight, international)
    @children.select { |child| child.can_ship(weight, international) }
  end
end

class MediaMail < Shipping
  def self.can_ship(_weight, international)
    !international
  end
end

class FlatRatePriorityEnvelope < Shipping
  def self.can_ship(weight, international)
    weight < 64 && !international
  end
end

class InternationalFlatRateBox < Shipping
  def self.can_ship(weight, international)
    weight < 9*16 && international
  end
end

puts "Shipping 16oz domestic"
puts Shipping.shipping_options(16, false)

puts "\nShipping 90oz domestic"
puts Shipping.shipping_options(90, false)

puts "\nShipping 16oz international"
puts Shipping.shipping_options(16, true)
```

*输出：*

```
Shipping 16oz domestic
MediaMail
FlatRatePriorityEnvelope

Shipping 90oz domestic
MediaMail

Shipping 16oz international
InternationalFlatRateBox
```

命令解释器经常使用这种模式：基类跟踪可用的命令，每个命令都在一个子类中实现。

### `method_missing` Hook

早些时候，我们看到了 Ruby 如何通过首先在对象的类中查找方法，然后在其超类中查找，然后在该类的超类中查找，以此类推来执行方法调用。如果方法调用有一个显式接收者，那么在此搜索中将跳过私有方法。如果在用完超类（因为 `BasicObject` 没有超类）之前没有找到该方法，Ruby 将尝试在原始对象上调用 hook 方法 `method_missing`。同样，遵循相同的过程——Ruby 首先在对象的类中查找，然后在其超类中查找，以此类推。Ruby 在 `BasicObject` 类中预定义了自己的 `method_missing` 版本，因此通常搜索在那里停止。内置的 `method_missing` 基本上会引发异常（根据情况可能是 `NoMethodError` 或 `NameError`）。

关键在于 `method_missing` 只是一个 Ruby 方法。我们可以在自己的类中覆盖它，以以特定于应用程序的方式处理对其他未定义方法的调用。

`method_missing` 方法的签名包括正在查找的方法的名称和参数：

```ruby
def method_missing(name, *args, &block)
```



`name` 参数接收未找到的方法名称，它以符号形式传递。`args` 参数是一个数组，包含原始调用中传入的参数。而常被遗忘的 `block` 参数则会接收传递给原始方法的任何代码块。

```ruby
def method_missing(name, *args, &block)
  puts "Called #{name} with #{args.inspect} and #{block}"
end

wibble
wobble 1, 2
wurble(3, 4) { stuff }
```

*输出结果：*

```
Called wibble with [] and
Called wobble with [1, 2] and
Called wurble with [3, 4] and #<Proc:0x00000001026f73d8 prog.rb:7>
```

在深入细节之前，我们先提供一条关于使用礼仪的建议。人们使用 `method_missing` 主要有两种方式。第一种是拦截所有对未定义方法的调用并进行处理。第二种则更为微妙；它拦截所有调用，但只处理其中一部分。在后一种情况下，如果你决定在 `method_missing` 实现中不处理某个调用，务必将该调用转发给父类，这一点非常重要。

在这个代码片段中，假设存在一个名为 `name_handled_by_method_missing?` 的方法，用于判断方法名是否符合我们为动态方法设定的任何标准：

```ruby
class MyClass < OtherClass
  def method_missing(name, *args, &block)
    if name_handled_by_method_missing?(name)
      # 处理调用
    else
      super # 否则传递给父类
    end
  end

  def respond_to_missing?(name)
    name_handled_by_method_missing?(name)
  end
end
```

如果你未能将未处理的调用传递下去，你的应用程序将静默地忽略对类中未知方法的调用。

同样重要的是，要保持 `respond_to_missing?` 方法与 `method_missing` 的一致性。正如我们在*鸭子类型*中提到的，`respond_to?` 用于查询实例期望接收哪些消息。使用 `method_missing` 会改变期望的消息列表，因此存在一个与 `respond_to?` 平行的方法 `respond_to_missing?`，当 `respond_to?` 返回 false 时，它会被类似地调用，作为对类是否确实响应此消息的最终检查。

#### 使用 `method_missing` 模拟访问器

`OpenStruct` 类随 Ruby 分发。它允许你编写具有通过赋值动态创建属性的对象。

例如，你可以这样写：

```ruby
require 'ostruct'
obj = OpenStruct.new(name: "Dave")
obj.address = "Texas"
obj.likes = "Programming"

puts "#{obj.name} lives in #{obj.address} and likes #{obj.likes}"
```

*输出结果：*

```
Dave lives in Texas and likes Programming
```

让我们使用 `method_missing` 来编写我们自己的 `OpenStruct` 版本：

[metaprogramming/open_struct.rb](http://media.pragprog.com/titles/ruby5/code/metaprogramming/open_struct.rb)

```ruby
class MyOpenStruct < BasicObject
  def initialize(initial_values = {})
    @values = initial_values
  end

  def _singleton_class
    class << self
      self
    end
  end

  def method_missing(name, *args, &block)
    if name[-1] == "="
      base_name = name[0..-2].intern
      _singleton_class.instance_exec(name) do |name|
        define_method(name) do |value|
          @values[base_name] = value
        end
      end
      @values[base_name] = args[0]
    else
      _singleton_class.instance_exec(name) do |name|
        define_method(name) do
          @values[name]
        end
      end
      @values[name]
    end
  end

  def respond_to_missing?(_)
    true
  end
end

obj = MyOpenStruct.new(name: "Dave")
obj.address = "Texas"
obj.likes = "Programming"

puts "#{obj.name} lives in #{obj.address} and likes #{obj.likes}"
```

*输出结果：*

```
Dave lives in Texas and likes Programming
```

注意我们如何将类基于 `BasicObject`。`BasicObject` 是 Ruby 对象层次结构的根，只包含极少量的方法：

```ruby
p BasicObject.instance_methods
```

*输出结果：*

```
[:equal?, :!, :__send__, :==, :!=, :instance_eval, :instance_exec, :__id__]
```

这很好，因为这意味着我们的 `MyOpenStruct` 类将能够拥有诸如 `display` 或 `class` 之类的属性。相反，如果我们基于 `Object` 类来构建 `MyOpenStruct`，那么这些名称，连同其他四十九个，将被预定义，因此不会触发 `method_missing`。

还要注意 `method_missing` 内部的另一个常见模式。当我们第一次引用或为对象的属性赋值时，我们会相应地访问或更新 `@values` 哈希。但我们也会使用 `define_method` 来定义调用者试图访问的方法。这意味着下次使用此属性时，它将使用该方法，而不会调用 `method_missing`。理论上，这将使后续对同一访问器的调用执行得更快。这可能值得，也可能不值得，具体取决于你对象的访问模式。

还要注意我们不得不费些周折来定义该方法。我们只想为当前对象定义该方法。这意味着我们必须将方法放入对象的单例类中。通常，我们可以通过一个名为 `define_singleton_method` 的 Ruby 方法来实现，但该方法定义在 `Object` 中，而不是 `BasicObject` 中，因此在这里我们无法使用。

所以我们自己动手实现。我们可以使用 `instance_exec` 和 `define_method` 来做到这一点。但这意味着我们必须使用 `class << self` 技巧来获取对象的单例类。通过一个有趣的实现细节，`define_method` 无论通过 `instance_exec` 还是 `class_exec` 调用，都将始终定义一个实例方法。

但这段代码揭示了使用 `method_missing` 和 `BasicObject` 的一个阴暗面：

[metaprogramming/open_struct_flaw.rb](http://media.pragprog.com/titles/ruby5/code/metaprogramming/open_struct_flaw.rb)

```ruby
obj = MyOpenStruct.new(name: "Dave")
obj.address = "Texas"

o1 = obj.dup
o1.name = "Mike"
o1.address = "Colorado"
```

*输出结果：*

```
code/metaprogramming/open_struct_flaw.rb:41:in `<main>': undefined method `name='
for nil (NoMethodError)

o1.name = "Mike"
^^^^^^^
```

`dup` 方法不是由 `BasicObject` 定义的；它出现在 `Object` 类中。所以当我们调用 `dup` 时，它被我们的 `method_missing` 处理器捕获，而我们只是返回了 `nil`（因为我们还没有一个名为 `dup` 的属性）。我们可以修复这个问题，使其至少报告一个错误：

```ruby
def method_missing(name, *args, &block)
  if name[-1] == "="
    # 如前所述...
  else
    super unless @values.has_key? name
    # 如前所述...
  end
end
```

现在，如果我们对这个类调用 `dup`（或任何其他方法），它会报告一个错误。但我们仍然无法 `dup` 或 `clone` 它（或 `inspect`、转换为字符串等）。尽管 `BasicObject` 似乎是 `method_missing` 的天然选择，但你可能会发现它带来的麻烦比价值更大。

#### 使用 `method_missing` 作为过滤器



正如前面的例子所示，如果你用 `method_missing` 来拦截所有调用，它会有一些缺点。更好的做法是用它来识别特定的调用模式，将那些无法识别的调用传递给父类处理。

一个例子是 Ruby on Rails 的 `ActiveRecord` 模块中曾经使用的动态查找器功能。`ActiveRecord` 是 Rails 中的对象关系库——它允许你像访问对象存储一样访问关系数据库。其中一个特定功能允许你查找在特定列中具有给定值的行。例如，如果一个名为 `Book` 的 `ActiveRecord` 类映射了一个名为 `books` 的关系表，并且 `books` 表包含名为 `title` 和 `author` 的列，你过去可以这样写（这已被弃用，但我们有点怀念它）：

```ruby
pickaxe = Book.find_by_title("Programming Ruby")
daves_books = Book.find_all_by_author("Dave Thomas")
```

`ActiveRecord` 并没有预先定义所有这些潜在的查找器方法。相反，它使用了我们的老朋友 `method_missing`。在该方法内部，它查找与模式 `/^find_(all_)?by_(.*)/` 匹配的未定义方法调用。它还查找 `/^find_or_(initialize|create)_by_(.*)/`。如果被调用的方法不匹配此模式，或者方法名中的字段与数据库表中的列不对应，`ActiveRecord` 会调用 `super`，从而生成一个真正的 `method_missing` 异常。

## 一个元编程示例

让我们通过编写一个模块来综合我们讨论过的所有元编程主题，该模块允许我们跟踪任何混入该模块的类中方法的执行。这将使我们能够编写以下代码：

```ruby
require_relative "trace_calls"

class Example
  def one(arg)
    puts "One called with #{arg}"
  end
end

ex1 = Example.new
ex1.one("Hello") # no tracing from this call

class Example
  include TraceCalls
  def two(arg1, arg2)
    arg1 + arg2
  end
end

ex1.one("Goodbye") # but we see tracing from these two
puts ex1.two(4, 5)
```

*输出：*

```
One called with Hello
==> calling one with ["Goodbye"]
One called with Goodbye
<== one returned nil
==> calling two with [4, 5]
<== two returned 9
9
```

我们立刻可以看出这里有一个微妙之处。当我们把 `TraceCalls` 模块混入一个类时，它必须为该类中任何现有的实例方法添加跟踪。它还必须安排为后续添加的任何方法添加跟踪。

让我们从 `TraceCalls` 模块的完整代码开始：

```ruby
module TraceCalls
  def self.included(klass)
    klass.instance_methods(false).each do |existing_method|
      wrap(klass, existing_method)
    end

    def klass.method_added(method) # note: nested definition
      unless @trace_calls_internal
        @trace_calls_internal = true
        TraceCalls.wrap(self, method)
        @trace_calls_internal = false
      end
    end
  end

  def self.wrap(klass, method)
    klass.instance_eval do
      method_object = instance_method(method)

      define_method(method) do |*args, &block|
        puts "==> calling #{method} with #{args.inspect}"
        result = method_object.bind_call(self, *args, &block)
        puts "<== #{method} returned #{result.inspect}"
        result
      end
    end
  end
end
```

当我们将此模块包含在一个类中时，`included` 钩子方法会被调用。它首先使用 `instance_methods` 反射方法来查找宿主类中所有现有的实例方法（`false` 参数将列表限制为类本身的方法，而不包括其超类的方法）。对于每个现有方法，模块调用一个辅助方法 `wrap` 来为其添加一些跟踪代码。我们稍后会讨论 `wrap`。

接下来，`included` 方法使用另一个钩子 `method_added`。每当在接收者中定义一个方法时，Ruby 都会调用此方法。注意，我们在传递给 `included` 方法的类中定义了这个方法。这意味着当方法被添加到这个宿主类而不是模块时，该方法将被调用。这就是为什么我们可以在类的顶部包含 `TraceCalls`，然后向该类添加方法——所有这些方法定义都将由 `method_added` 处理。

现在看看 `method_added` 方法内部的代码。我们必须处理一个潜在的问题。正如我们在查看 `wrap` 方法时将看到的，我们通过创建一个调用旧方法的新版本方法来为方法添加跟踪。在 `method_added` 内部，我们调用 `wrap` 函数来添加此跟踪。但在 `wrap` 内部，我们将定义一个新方法来处理此包装，而该定义将再次调用 `method_added`，然后我们将再次调用 `wrap`，如此循环，直到栈耗尽。为了防止这种情况，我们使用一个实例变量，仅在尚未进行包装时才执行包装。

`wrap` 方法接受一个类对象和要包装的方法名称。它找到该方法的原始定义（使用 `instance_method`）并保存它。然后它重新定义此方法。这个新方法输出一些跟踪信息，然后调用原始方法，将包装器中的参数和块传递进去。注意我们如何通过将方法对象绑定到当前实例，然后调用该绑定方法来调用该方法。

理解这段代码以及大多数元编程代码的关键在于遵循我们在本章开头制定的原则——随着方法的调用和类的定义，`self` 如何变化，以及方法如何通过在接收者的类中查找来调用。如果你卡住了，就像我们一样画小方框和箭头。我们发现坚持使用本章中的约定很有用：类链接向右，超类链接向上。给定一个对象，方法调用就是找到接收者对象，向右走一次，然后根据需要沿超类链向上走。

## 顶层执行环境

最后，为了完成元编程环境，我们还有一个小细节需要介绍。在本书中，我们多次声称 Ruby 中的一切都是对象。但我们一次又一次地使用了一件似乎与此矛盾的东西——顶层 Ruby 执行环境：

```ruby
puts "Hello, World"
```

看不到任何对象。我们可能是在写某种 Fortran 或 Basic 的变体。但深入挖掘，你会发现即使在最简单的代码中也潜藏着对象和类。

我们知道字面量 `"Hello, World"` 生成一个 Ruby `String`，所以这是一个对象。我们也知道对 `puts` 的裸方法调用实际上等同于 `self.puts`。但 `self` 是什么？

```ruby
self # => main
self.class # => Object
```



在顶层，我们是在一个名为 `main` 的预定义对象上下文中执行代码。当我们在顶层使用 `def method_name` 定义方法时，Ruby 会将这些方法定义为 `Object` 类的（私有）实例方法。这就是为什么在顶层定义的方法在所有对象内部都可用。在下面的示例中，顶层的 `be_polite` 方法可以从 `Person` 类的 `introduce` 方法内部访问：

[metaprogramming/top_level.rb](http://media.pragprog.com/titles/ruby5/code/metaprogramming/top_level.rb)

```ruby
def be_polite
  "Why, if it isn't #{self.to_s}? So glad to see you."
end

class Person
  attr_accessor :first_name, :last_name

  def initialize(first_name, last_name)
    @first_name = first_name
    @last_name = last_name
  end

  def to_s = "#{first_name} #{last_name}"

  def introduce
    be_polite
  end
end

clark = Person.new("Clark", "Kent")
p clark.introduce
```

*输出：*

```
"Why, if it isn't Clark Kent? So glad to see you."
```

这相当微妙——由于它们是在 `Object` 类中定义的，这些方法在任何地方都可用。并且因为我们处于 `Object` 的上下文中，我们可以以函数形式使用 `Object` 的所有方法（包括从 `Kernel` 混入的方法）。这解释了为什么我们可以在顶层（实际上在整个 Ruby 中）调用 `puts` 等 `Kernel` 方法；因为这些方法是每个对象的一部分。顶层实例变量也属于这个 `main` 顶层对象。

## 接下来是什么

元编程是 Ruby 最强大的工具之一。不要害怕使用它来提升你的编程水平。但是，同时，只在必要时使用它——过度元编程的应用程序可能很快就会变得相当晦涩难懂。

Ruby 元编程拼图还有一块：反射，即 Ruby 如何了解运行时环境。让我们来看看。

版权所有 © 2024, The Pragmatic Bookshelf.

# 第 23 章

反射与对象空间

像 Ruby 这样的动态语言的优势之一是能够内省——从程序内部检查程序的各个方面。这也被称为反射。

当人们内省时，他们会思考自己的思想和感受。这很有趣，因为我们正在用思想来分析思想。当程序使用内省时也是如此——程序可以发现关于自身的以下信息：

*   它包含哪些对象

*   它的类层次结构

*   对象的属性和方法

*   方法的信息

掌握了这些信息，我们就可以查看特定对象，并在运行时决定调用它们的哪些方法——即使该对象的类在我们最初编写代码时还不存在。我们还可以开始做一些聪明的事情，也许在程序运行时修改它。我们将研究 Ruby 的 `ObjectSpace`，它允许我们反思 Ruby 的内部机制。在本章后面，我们将研究分布式 Ruby 和编组，这两种基于反射的技术使我们能够将对象发送到世界各地并穿越时间。

## 查看对象

你是否曾渴望能够遍历程序中所有存活的对象？我们渴望过！Ruby 有一个名为 `ObjectSpace` 的全局对象，它允许你对 Ruby 正在跟踪的对象集合（这意味着所有已创建且尚未被垃圾回收销毁的对象）进行一些有趣的技巧。

| 什么是垃圾回收？ |
| --- |
| ![images/aside-icons/info.png](img/info.png) | Ruby 是一种动态语言，它不需要程序员管理程序在运行时使用的内存。相反，Ruby 使用一个称为垃圾回收的过程。垃圾回收会查找已分配到内存中但不再在作用域内或以其他方式无法访问的对象。这些对象被释放回内存堆，以便空间可以被重用。本书不会深入探讨 Ruby 如何处理垃圾回收的细节。一方面，随着识别废弃对象的更新、更好的算法的开发，细节会随版本而变化。 |

要遍历存活对象，Ruby 提供了 `ObjectSpace.each_object` 方法，它接受一个代码块并将其应用于 `ObjectSpace` 知道的每个对象。该方法接受一个可选参数，该参数是一个类或模块，并将结果过滤为仅属于该类、模块或子类的对象。

例如，要遍历所有 `Complex` 类型的对象，你可以编写以下代码：

```ruby
a = Complex(1, 2)
b = Complex(99, -100)
ObjectSpace.each_object(Complex) { |x| puts x }
```

*输出：*

```
0+1i
99-100i
1+2i
```

那个额外的数字（`0+1i`）是从哪里来的？我们在程序中没有定义它。嗯，`Complex` 类为 `I` 定义了一个常量，它是 -1 的平方根。因为我们正在检查系统中所有存活的对象，所以这个对象也出现了。

让我们用不同的值尝试相同的例子。这次，它们是 `Integer` 类型的对象：

```ruby
a = 102
b = 95
ObjectSpace.each_object(Integer) { |x| p x }
```

*输出：*

```
9223372036854775807
```

我们创建的两个 `Integer` 对象都没有出现，尽管另一个整数出现了。这是因为 `ObjectSpace` 不知道具有立即值的对象。立即值是指值足够小，可以作为内部芯片指令的一部分存储，而不是单独存储在内存中的情况。在 Ruby 中，`Symbol`、`true`、`false` 和 `nil` 是立即值，如果 `Integer` 和 `Float` 的值足够接近零（对于机器特定的“足够接近”值），它们也是立即值。（`Symbol` 很奇怪，因为如果你用 `Symbol` 做这个练习，你会看到很多看起来像是内部名称的符号，但你创建的新符号不会出现。）

值得一提的是，`9223372036854775807 = 2 ** 63 - 1`（我们确实查了一下），这表明它是一个在内部某处生成的内存特定数字，可能用作整数值的边界。

### 查看对象内部

一旦你找到了一个有趣的对象，你可能会忍不住想了解它能做什么。与静态语言不同，静态语言中变量的类型决定了它的类，从而决定了它支持的方法，Ruby 支持动态对象。在查看其内部（或者对于在大西洋东岸创建的对象，查看其引擎盖下）之前，你无法确切知道对象能做什么。我们在鸭子类型中讨论过这一点。

例如，我们可以用以下方法获取对象将响应的所有方法列表（这些方法包括对象类及其祖先类中的方法）：

```ruby
r = 1..10
list = r.methods
list.length # => 123
list[0..3] # => [:last, :exclude_end?, :step, :cover?]
```

我们可以检查对象是否响应特定方法：

```ruby
r = 1..10
r.respond_to?("frozen?") # => true
r.respond_to?(:key?) # => false
"me".respond_to?("==") # => true
```

我们可以获取特定方法的方法对象：

```ruby
r = 1..10
method = r.method(:frozen?)
method.call # => true
```

我们可以询问对象的类和唯一对象 ID，并测试它与其他类的关系：

```ruby
num = 1
num.object_id # => 3
num.class # => Integer
num.kind_of? Integer # => true
num.kind_of? Numeric # => true
```



## 查看类

了解对象是反射的一个方面，但要获得完整的图景，你还需要能够查看类——以及它们包含的方法和常量。

查看类层次结构很容易。你可以使用 `Class#superclass` 获取任何特定类的父类，使用 `Class#subclasses` 获取其子类。对于类和模块，`Module#ancestors` 方法会列出所有超类和混入的模块：

[ospace/relatives.rb](http://media.pragprog.com/titles/ruby5/code/ospace/relatives.rb)

```ruby
klass = Integer
print "Inheritance chain: "
begin
  print klass
  klass = klass.superclass
  print " < " if klass
end while klass
puts
p "Ancestors: #{Integer.ancestors}"
p "Subclasses: #{Integer.subclasses}"
```

*输出：*

```
Inheritance chain: Integer < Numeric < Object < BasicObject
"Ancestors: [Integer, Numeric, Comparable, Object, Kernel, BasicObject]"
"Subclasses: []"
```

如果你想构建一个完整的类层次结构，只需对系统中的每个类运行该代码。我们可以使用 `ObjectSpace` 来遍历所有 `Class` 对象，如下所示：

```ruby
ObjectSpace.each_object(Class) do |klass|
  # ...
end
```

### 查看类内部

我们可以进一步了解特定对象中的方法和常量。我们可以按访问级别请求方法，也可以只请求单例方法。我们还可以查看对象的常量、局部变量和实例变量：

```ruby
class Demo
  @@var = 99
  CONST = 1.23

  private def private_method
  end

  protected def protected_method
  end

  public def public_method
    @inst = 1
    i = 1
    j = 2
    local_variables
  end

  def Demo.class_method
  end
end

Demo.private_instance_methods(false) # => [:private_method]
Demo.protected_instance_methods(false) # => [:protected_method]
Demo.public_instance_methods(false) # => [:public_method]
Demo.singleton_methods(false) # => [:class_method]
Demo.class_variables # => [:@@var]
Demo.constants(false) # => [:CONST]

demo = Demo.new
demo.instance_variables # => []
# 让 'public_method' 返回其局部变量
# 并设置一个实例变量
demo.public_method # => [:i, :j]
demo.instance_variables # => [:@inst]
```

你可能想知道前面代码中所有 `false` 参数的作用。这些反射方法默认会递归地进入父类、父类的父类，以此类推，沿着祖先链向上查找。传入 `false` 可以阻止这种深入探查。

给定一个方法名列表，我们现在可能很想尝试调用它们。幸运的是，在 Ruby 中这很容易。

## 动态调用方法

`Object#send` 方法允许你告诉任何对象按名称调用一个方法。第一个参数是表示方法名的符号或字符串，其余参数会传递给该名称的方法。让我们看看以下代码：

```ruby
"John Coltrane".send(:length) # => 13
"Miles Davis".send("sub", /iles/, '.') # => "M. Davis"
```

`send` 有两个要点。首先，如果你的类想要发送某些东西到某处，它可能会定义自己的 `send` 方法。Ruby 提供了 `__send__` 方法，定义在 `BasicObject` 中，它与 `send` 相同，旨在用于 `send` 可能被覆盖的情况。

其次，`send` 方法不强制执行方法访问控制，这意味着它会愉快地调用私有或受保护的方法。你可能会合理地认为这破坏了访问控制存在的意义。Ruby 提供了相关方法 `public_send`，它只会调用公共方法。对于大多数用法，`public_send` 是首选。

另一种动态调用方法的方式是使用 `Method` 对象。`Method` 对象类似于 `Proc` 对象：它代表一段代码及其执行的上下文。在这种情况下，代码是方法体，上下文是创建该方法的对象。一旦我们有了 `Method` 对象，我们可以在稍后通过向其发送 `call` 消息来执行它：

```ruby
trane = "John Coltrane".method(:length)
miles = "Miles Davis".method("sub")

trane.call # => 13
miles.call(/iles/, '.') # => "M. Davis"
```

你可以像传递任何其他对象一样传递 `Method` 对象，当你调用 `Method#call` 时，该方法会运行，就像你在原始对象上调用它一样。这就像拥有一个 C 风格的函数指针，但完全是面向对象的风格。

在 JavaScript 和 Python 等语言中，不带参数提及一个方法会返回方法本身，而在 Ruby 中，不带参数提及方法会调用该方法（不带参数），如果你想获取方法本身，需要调用 `method`。

你可以在使用 `proc` 对象的任何地方使用 `Method` 对象。例如，它们可以与迭代器一起工作：

```ruby
def double(a)
  2 * a
end

method_object = method(:double)
[ 1, 3, 5, 7 ].map(&method_object) # => [2, 6, 10, 14]
```

`Method` 对象绑定到一个特定的对象，该对象在方法对象被调用时充当接收者。你可以通过调用类上的 `instance_method` 并传入方法名来创建未绑定的方法（`UnboundMethod` 类）。随后，你可以使用 `bind` 将方法绑定到一个或多个对象。绑定会创建一个新的 `Method` 对象，该对象绑定到 `bind` 的参数。与别名一样，未绑定的方法是对创建时方法定义的引用，不会反映后续的更改：

```ruby
unbound_length = String.instance_method(:length)
class String
  def length
    99
  end
end

str = "cat"
str.length # => 99

bound_length = unbound_length.bind(str)
bound_length.call # => 3
```

绑定方法并立即调用的模式非常常见，因此 Ruby 提供了一个快捷方式 `bind_call`。我们可以用单行 `unbound_length.bind_call(str)` 替换前面代码片段的最后两行。`bind_call` 的第一个参数是要绑定的对象，任何后续参数都会传递给 `call`。

因为好事成三，这里还有另一种动态调用方法的方式。`eval` 方法（及其变体，如 `class_eval`、`module_eval` 和 `instance_eval`）将解析并执行任意合法的 Ruby 源代码字符串：

```ruby
trane = %q{"John Coltrane".length}
miles = %q{"Miles Davis".sub(/iles/, '.')}

eval(trane) # => 13
eval(miles) # => "M. Davis"
```

使用 `eval` 时，明确指定表达式应在其中求值的上下文（而不是使用当前上下文）会很有帮助。你可以在所需点使用 `Kernel#binding` 获取上下文：

```ruby
def get_a_binding
  val = 123
  binding
end
```




| ​  | `val = "cat"` |

| ​  |  |

| ​  | `the_binding = get_a_binding` |

| ​  | `eval("val", the_binding) # => 123` |

| ​  | `eval("val") # => "cat"` |

第一个 `eval` 在 `get_a_binding` 方法执行时的绑定上下文中对 `val` 进行求值。在这个绑定中，变量 `val` 的值为 123。第二个 `eval` 在顶层绑定中对 `val` 进行求值，此时它的值为 "cat"。

### 性能考量

正如我们在本节中所见，Ruby 为我们提供了多种方式来调用某个对象的任意方法：`Object#send`、`Method#call` 以及各种形式的 `eval`。

你可能根据需要偏好使用其中任何一种技术，但请注意，正如以下基准测试所示，`eval` 比其他方法明显慢得多（或者，对于乐观的读者来说，`send` 和 `call` 比 `eval` 快得多）。

```ruby
require "benchmark"

include Benchmark

test = "Stormy Weather"
m = test.method(:length)
n = 100000

bm(12) do |x|
  x.report("call") { n.times { m.call } }
  x.report("send") { n.times { test.send(:length) } }
  x.report("eval") { n.times { eval "test.length" } }
end
```

*输出：*

```
user system total real
call 0.004716 0.000001 0.004717 ( 0.004719)
send 0.004930 0.000001 0.004931 ( 0.004934)
eval 0.203683 0.001516 0.205199 ( 0.205515)
```

## 系统钩子

钩子是一种让你能够捕获某些 Ruby 事件（例如对象创建）的技术。让我们来看一些常见的 Ruby 钩子技术。

### 拦截方法调用

Ruby 中最简单的钩子技术是拦截对核心类方法的调用。也许你想记录程序执行的所有操作系统命令。你可以简单地使用 `alias_method` 来重命名 `system` 方法，并用你自己的 `system` 方法替换它，该方法既记录命令又调用原始的 `Kernel#system` 方法。

例如：

```ruby
class Object
  alias_method :old_system, :system

  def system(*args)
    old_system(*args).tap do |result|
      puts "system(#{args.join(', ')}) returned #{result.inspect}"
    end
  end
end

system("date")
system("kangaroo", "-hop 10", "skippy")
```

*输出：*

```
Thu Nov 2 17:16:24 CDT 2023
system(date) returned true
system(kangaroo, -hop 10, skippy) returned nil
```

但这种技术的问题在于，你依赖于不存在名为 `old_system` 的现有方法。

一个更好的替代方案是利用方法对象，它们实际上是匿名的：

```ruby
class Object
  old_system_method = instance_method(:system)

  define_method(:system) do |*args|
    old_system_method.bind_call(self, *args).tap do |result|
      puts "system(#{args.join(', ')}) returned #{result.inspect}"
    end
  end
end

system("date")
system("kangaroo", "-hop 10", "skippy")
```

*输出：*

```
Thu Nov 2 17:16:24 CDT 2023
system(date) returned true
system(kangaroo, -hop 10, skippy) returned nil
```

你也可以通过使用 `prepend` 将一个具有同名方法的模块插入到调用链的更早位置来实现类似的行为。在模块的方法中，调用 `super` 会调用宿主类的同名方法。这给我们带来了：

```ruby
module SystemHook
  private def system(*args)
    super.tap do |result|
      puts "system(#{args.join(', ')}) returned #{result.inspect}"
    end
  end
end

class Object
  prepend SystemHook
end

system("date")
system("kangaroo", "-hop 10", "skippy")
```

*输出：*

```
Thu Nov 2 17:16:24 CDT 2023
system(date) returned true
system(kangaroo, -hop 10, skippy) returned nil
```

### 对象创建钩子

Ruby 允许你在对象创建时介入。如果你能在每个对象诞生时在场，你就可以对它们做各种有趣的事情：你可以包装它们、为它们添加方法、从它们身上移除方法，并将它们添加到容器中以实现持久化——你能想到的都可以。我们将在这里展示一个简单的例子。我们将在每个对象创建时为其添加一个时间戳。首先，我们为系统中的每个对象添加一个时间戳属性。我们可以通过修改 `Object` 类本身来实现这一点：

```ruby
class Object
  attr_accessor :timestamp
end
```

然后，我们需要钩住对象创建以添加这个时间戳。一种方法是对 `Class#new`（用于为新对象分配空间的方法）使用我们的方法重命名技巧。这种技术并不完美——一些内置对象，例如字面量字符串，是在不调用 `new` 的情况下构造的——但它对于我们要编写的对象来说效果很好：

```ruby
class Class
  old_new = instance_method(:new)

  define_method(:new) do |*args, **kwargs, &block|
    result = old_new.bind_call(self, *args, **kwargs, &block)
    result.timestamp = Time.now unless result.is_a?(Time)
    result
  end
end
```

最后，我们可以运行一个测试。我们将创建两个相隔几毫秒的对象，并检查它们的时间戳：

```ruby
class Test
end

obj1 = Test.new
sleep(0.002)
obj2 = Test.new
obj1.timestamp.to_f # => 1698963384.31296
obj2.timestamp.to_f # => 1698963384.315474
```

## 追踪程序的执行

当我们正饶有兴致地反思程序中的所有对象和类时，别忘了那些让我们的代码真正执行操作的朴素表达式。事实证明，Ruby 也允许我们查看这些表达式。

首先，你可以使用 `TracePoint` 类在解释器执行代码时观察它。`TracePoint` 用于在执行一个 proc 的同时，在每当执行新的源代码行、调用方法、创建对象等时，添加各种丰富的调试信息。

以下是 `TracePoint` 能做的一小部分（在你自己的 irb 窗口中运行此代码，但请注意它会产生大量输出）：

```ruby
class Test
  def test
    a = 1
  end
end

TracePoint.trace(:line) do |trace_point|
  p trace_point
end

t = Test.new
t.test
```

### 我们是怎么到这里的？

这是一个合理的问题……我们经常问自己这个问题。除了精神恍惚的情况，在 Ruby 中你可以使用 `Kernel#caller` 方法来找出“你是怎么到这里的”，该方法返回一个表示当前调用栈的字符串数组：

```ruby
def cat_a
  puts caller[0..2]
end

def cat_b
  cat_a
end

def cat_c
  cat_b
end

cat_c
```

*输出：*

```
prog.rb:6:in `cat_b'
prog.rb:10:in `cat_c'
prog.rb:13:in `<main>'
```




在这种情况下，我们限制只打印调用栈的前三个元素，因为再往后就会深入到`irb`的内部，这对于调试目的来说不太可能有用。

Ruby 还提供了`__callee__`方法，它返回当前方法的名称。

### 源代码

Ruby 从普通的文件执行程序。你可以使用多种技术查看这些文件，以检查构成你程序的源代码。

特殊变量`__FILE__`包含当前源文件的名称。这引出了一个相当简短（虽然有点取巧）的 quine——一个输出自身源代码的程序：

```ruby
print File.read(__FILE__)
```

*输出：*

```
print File.read(__FILE__)
```

正如我们在上一节看到的，`Kernel#caller`方法以列表形式返回调用栈。此列表中的每个条目都以文件名、冒号和该文件中的行号开头。你可以解析此信息以显示方法调用的源代码。在下面的示例中，我们有一个主程序`main.rb`，它调用一个单独文件`sub.rb`中的方法。该方法又调用一个代码块，我们在其中遍历调用栈并写出涉及的源代码行。注意使用了以文件名为索引的文件内容哈希表。

以下是一些转储调用栈（包括源代码信息）的代码：

[`ospace/caller/stack_dumper.rb`](http://media.pragprog.com/titles/ruby5/code/ospace/caller/stack_dumper.rb)

```ruby
def dump_call_stack
  file_contents = {}
  puts "File Line Source Line"
  puts "---------------+----+------------"
  caller.each do |position|
    match_data = position.match(/\A(.*?):(\d+)/)
    next if match_data.nil?
    file = match_data[1]
    line = Integer(match_data[2])
    file_contents[file] ||= File.readlines(file)
    printf("%-15s:%3d - %s",
           File.basename(file),
           line,
           file_contents[file][line - 1].lstrip)
  end
end
```

文件`sub.rb`包含一个单独的方法：

[`ospace/caller/sub.rb`](http://media.pragprog.com/titles/ruby5/code/ospace/caller/sub.rb)

```ruby
def sub_method(v1, v2)
  main_method(v1 * 3, v2 * 6)
end
```

以下是主程序，它在被子方法回调后调用栈转储器：

[`ospace/caller/main.rb`](http://media.pragprog.com/titles/ruby5/code/ospace/caller/main.rb)

```ruby
require_relative "sub"
require_relative "stack_dumper"

def main_method(arg1, arg2)
  dump_call_stack
end

sub_method(123, "cat")
```

*输出：*

```
File Line Source Line
---------------+----+------------
main.rb : 5 - dump_call_stack
sub.rb : 2 - main_method(v1 * 3, v2 * 6)
main.rb : 8 - sub_method(123, "cat")
```

`SCRIPT_LINES__`常量与此技术密切相关。如果一个程序用一个哈希表初始化名为`SCRIPT_LINES__`的常量，那么随后使用`require`或`load`加载到解释器中的每个文件都会在该哈希表中接收一个新条目。条目的键是文件名，值是文件的源代码（作为字符串数组）。

## 幕后：Ruby 虚拟机

如果你想知道 Ruby 对你编写的代码做了什么，你可以让 Ruby 解释器向你展示它正在执行的中间代码。

你可以让它编译字符串或文件中的 Ruby 代码，然后反汇编它，甚至运行它。你可能想知道它是否可以转储操作码，然后重新加载它们。答案是否定的——解释器有执行此操作的代码，但它被禁用了，因为目前还没有用于 Ruby 解释器的中间代码验证器。

这是一个简单的反汇编示例：

```ruby
code = RubyVM::InstructionSequence.compile('a = 1; puts 1 + a')
puts code.disassemble
```

*输出：*

```
== disasm: #<ISeq:<compiled>@<compiled>:1 (1,0)-(1,17)>
local table (size: 1, argc: 0 [opts: 0, rest: -1, post: 0, block: -1, kw: -1@-1,
kwrest: -1])
[ 1] a@0
0000 putobject_INT2FIX_1_ ( 1)[Li]
0001 setlocal_WC_0 a@0
0003 putself
0004 putobject_INT2FIX_1_
0005 getlocal_WC_0 a@0
0007 opt_plus <calldata!mid:+, argc:1,
ARGS_SIMPLE>[CcCr]
0009 opt_send_without_block <calldata!mid:puts, argc:1,
FCALL|ARGS_SIMPLE>
0011 leave
```

也许你想知道 Ruby 如何处理字符串中的`#{...}`替换。问问虚拟机：

```ruby
code = RubyVM::InstructionSequence.compile('a = 1; puts "a = #{a}."')
puts code.disassemble
```

*输出：*

```
== disasm: #<ISeq:<compiled>@<compiled>:1 (1,0)-(1,23)>
local table (size: 1, argc: 0 [opts: 0, rest: -1, post: 0, block: -1, kw: -1@-1,
kwrest: -1])
[ 1] a@0
0000 putobject_INT2FIX_1_ ( 1)[Li]
0001 setlocal_WC_0 a@0
0003 putself
0004 putobject "a = "
0006 getlocal_WC_0 a@0
0008 dup
0009 objtostring <calldata!mid:to_s, argc:0,
FCALL|ARGS_SIMPLE>
0011 anytostring
0012 putobject "."
0014 concatstrings 3
0016 opt_send_without_block <calldata!mid:puts, argc:1,
FCALL|ARGS_SIMPLE>
0018 leave
```

要获取操作码的完整列表，请打印`RubyVM::INSTRUCTION_NAMES`。

## 编组与分布式 Ruby

Ruby 具有序列化对象的能力，允许你将它们存储在某处，并在需要时重新构造它们。例如，你可以使用此功能保存代表应用程序状态某部分的对象树——文档、CAD 图纸、一段音乐等等。

Ruby 将这种序列化称为编组（想想铁路编组场，单个车厢按顺序组装成一列完整的火车，然后被派往某处）。保存对象及其部分或全部组件是使用`dump`方法完成的。通常，你会从某个给定的对象开始转储整个对象树。之后，你可以使用`load`重新构造对象。

这是一个简短的示例。我们有一个`Chord`类，它保存一组音符。我们想保存一个特别美妙的和弦，以便通过电子邮件发送给我们最亲密的几百个朋友，这样他们就可以将其加载到他们的 Ruby 副本中并品味它。让我们从`Note`和`Chord`类开始：

[`ospace/chord.rb`](http://media.pragprog.com/titles/ruby5/code/ospace/chord.rb)

```ruby
Note = Struct.new(:value) do
  def to_s
    value.to_s
  end
end

class Chord
  def initialize(arr)
    @arr = arr
  end

  def play
    @arr.join("-")
  end
end
```

现在我们将创建我们的杰作，并使用`dump`将序列化版本保存到磁盘：

[`ospace/chord.rb`](http://media.pragprog.com/titles/ruby5/code/ospace/chord.rb)

```ruby
c = Chord.new(
  [
    Note.new("G"),
    Note.new("Bb"),
    Note.new("Db"),
    Note.new("E")
  ]
)

File.open("posterity", "w+") do |f|
  Marshal.dump(c, f)
end
```

最后，我们的朋友读取它，并被我们创作的美所打动：

```ruby
chord = Marshal.load(File.open("posterity"))
chord.play # => "G-Bb-Db-E"
```

### 自定义序列化策略



并非所有对象都可以被转储。绑定、过程对象、`IO`类的实例以及单例对象无法保存在运行中的 Ruby 环境之外（如果你尝试这样做，将会引发`TypeError`）。即使你的对象不包含这些有问题的对象，你可能仍希望自行控制对象序列化。

`Marshal`模块提供了你需要的钩子。在需要自定义序列化的对象中，只需实现两个实例方法：一个名为`marshal_dump`，用于将对象写入字符串；另一个名为`marshal_load`，用于读取你先前创建的字符串，并用它来初始化一个新分配的对象。

实例方法`marshal_dump`应返回一个表示要转储状态的对象。当对象随后使用`load`重新构建时，`marshal_load`方法将被调用，并使用该对象来设置其接收者的状态——它将在被加载类的已分配但未初始化的对象上下文中运行。

例如，这里有一个定义了自己序列方式的示例类。出于某种原因，`Special`类不想保存其内部数据成员之一`@volatile`。作者决定将另外两个实例变量序列化到一个数组中：

[ospace/marshal_load.rb](http://media.pragprog.com/titles/ruby5/code/ospace/marshal_load.rb)

```ruby
class Special
  def initialize(valuable, volatile, precious)
    @valuable = valuable
    @volatile = volatile
    @precious = precious
  end

  def marshal_dump
    [@valuable, @precious]
  end

  def marshal_load(variables)
    @valuable = variables[0]
    @precious = variables[1]
    @volatile = "unknown"
  end

  def to_s
    "#{@valuable} #{@volatile} #{@precious}"
  end
end

obj = Special.new("Hello", "there", "World")
puts "Before: obj = #{obj}"
data = Marshal.dump(obj)

obj = Marshal.load(data)
puts "After: obj = #{obj}"
```

*输出结果：*

```
Before: obj = Hello there World
After: obj = Hello unknown World
```

### 使用 YAML 和 JSON 进行编组

`Marshal`模块内置于解释器中，使用二进制格式将对象存储到外部。尽管速度快，但这种二进制格式有几个缺点。如果解释器发生重大变化，编组二进制格式也可能随之改变，旧的转储文件可能将无法加载。此外，使用`Marshal`意味着加载对象的另一端代码也必须是 Ruby 程序。你可能通过网络远程调用将对象发送到另一个可能不是 Ruby 编写的服务器，在这种情况下，你需要一种更通用的转换格式。

一个替代方案是使用一种不那么挑剔的外部格式，最好是使用文本而非二进制文件。一个作为标准库提供的选项是 YAML。^([[47]](#f_0175.xhtml_FOOTNOTE-47)) YAML 代表“YAML Ain’t Markup Language”（YAML 不是标记语言），但这似乎并不重要。标准库中另一个常见选项是 JavaScript 对象表示法，即 JSON。^([[48]](#f_0175.xhtml_FOOTNOTE-48)) 在 Ruby 中，`YAML`模块是`Psych`的别名，`Psych`是 Ruby YAML 解析器的名称。

我们可以调整之前的编组示例来使用 YAML。我们无需实现特定的加载和转储方法来控制编组过程，而是定义`encode_with`方法，该方法显式地将要保存的值设置到其参数中：

[ospace/yaml_load.rb](http://media.pragprog.com/titles/ruby5/code/ospace/yaml_load.rb)

```ruby
require "yaml"

class Special
  def initialize(valuable, volatile, precious)
    @valuable = valuable
    @volatile = volatile
    @precious = precious
  end

  def encode_with(properties)
    properties["precious"] = @precious
    properties["valuable"] = @valuable
  end

  def to_s
    "#{@valuable} #{@volatile} #{@precious}"
  end
end

obj = Special.new("Hello", "there", "World")

puts "Before: obj = #{obj}"
data = YAML.dump(obj)
obj = YAML.load(data, permitted_classes: [Special])
puts "After: obj = #{obj}"
```

*输出结果：*

```
Before: obj = Hello there World
After: obj = Hello World
```

出于安全考虑，`YAML.load`接受一个类列表，这些类是你期望在传入的 YAML 文本中找到的。其预期是你愿意根据 YAML 文本中包含的数据创建这些类的任何实例。

我们可以看看 YAML 创建的对象序列化形式——它非常简单：

```ruby
obj = Special.new("Hello", "there", "World")
puts YAML.dump(obj)
```

*输出结果：*

```
--- !ruby/object:Special
precious: World
valuable: Hello
```

JSON 是另一种常用的交换格式，Ruby 也有一个`JSON`模块提供 JSON 加载和转储功能。但 Ruby 的`JSON`模块本身并不将 Ruby 对象解析为 Ruby 对象；它将 Ruby 对象转换为哈希数据。如果我们想限制属性或与实际对象相互转换，我们需要自己完成：

[ospace/json_load.rb](http://media.pragprog.com/titles/ruby5/code/ospace/json_load.rb)

```ruby
require "json"

class Special
  def initialize(valuable, volatile, precious)
    @valuable = valuable
    @volatile = volatile
    @precious = precious
  end

  def self.from_json(json_string)
    result = JSON.parse(json_string)
    Special.new(result["valuable"], nil, result["precious"])
  end

  def to_json
    JSON.dump(
      {
        precious: @precious,
        valuable: @valuable
      }
    )
  end

  def to_s
    "#{@valuable} #{@volatile} #{@precious}"
  end
end

obj = Special.new("Hello", "there", "World")

puts "Before: obj = #{obj}"
data = obj.to_json
new_obj = Special.from_json(data)
puts "After: obj = #{new_obj}"
```

*输出结果：*

```
Before: obj = Hello there World
After: obj = Hello World
```

请注意，新对象不再具有`volatile`属性，因为它没有被编组。

### 分布式 Ruby

由于我们可以将一个或一组对象序列化为适合进程外存储的形式，我们可以将对象从一个进程传输到另一个进程。将此功能与网络的力量结合起来，瞧——你就拥有了一个分布式对象系统。为了省去你编写代码的麻烦，我们建议使用关正俊（Masatoshi Seki）的 Distributed Ruby 库，通常缩写为`drb`或`dRuby`，它作为标准 Ruby 库可在[`github.com/ruby/drb`](https://github.com/ruby/drb)获取。



使用 `drb`，一个 Ruby 进程可以充当服务器、客户端或两者兼而有之。`drb` 服务器充当对象的来源，而客户端则是这些对象的使用者。对客户端而言，这些对象看起来像是本地的，但实际上代码仍在远程执行。

服务器通过将一个对象与特定端口关联来启动服务。内部会创建线程来处理该端口上的传入请求：

[ospace/drb/drb_server.rb](http://media.pragprog.com/titles/ruby5/code/ospace/drb/drb_server.rb)

```ruby
require "drb"

class TestServer
  def add(*args)
    args.inject { |n, v| n + v }
  end
end

server = TestServer.new
DRb.start_service("druby://localhost:9000", server)
```

一个简单的 `drb` 客户端只需创建一个本地 `drb` 对象，并将其与远程服务器上的对象关联；本地对象是一个代理：

[ospace/drb/drb_client.rb](http://media.pragprog.com/titles/ruby5/code/ospace/drb/drb_client.rb)

```ruby
require "drb"
DRb.start_service
obj = DRbObject.new(nil, "druby://localhost:9000")

puts "Sum is: #{obj.add(1, 2, 3)}"
```

客户端连接到服务器并调用 `add` 方法，该方法利用 `inject` 的魔力对其参数求和。它返回结果，客户端将其打印出来。你可以通过编写一个加载服务器然后加载客户端的脚本来查看这一点。

[ospace/drb/drb_integration.rb](http://media.pragprog.com/titles/ruby5/code/ospace/drb/drb_integration.rb)

```ruby
require_relative "drb_server"
require_relative "drb_client"
#sleep 1
```

*输出：*

```
Sum is: 6
```

传递给 `DRbObject` 的初始 `nil` 参数表示我们希望连接到一个新的分布式对象。我们也可以使用一个现有的对象。

是的，这是一个功能性的分布式对象机制，但它仅用几百行 Ruby 代码编写——没有 C，没有花哨的东西，就是纯粹的 Ruby 代码。当然，它没有命名服务、交易服务或任何你在成熟的分布式系统中会看到的东西，但它很简单，而且比你想象的要快。

## 接下来

关于 Ruby，需要记住的重要一点是，“编译时”和“运行时”之间没有太大的区别。它们都是一样的。你可以向正在运行的进程添加代码。你可以随时重新定义方法，将它们的范围从公共更改为私有，等等。你甚至可以改变基本类型，例如 `Class` 和 `Object`。一旦你习惯了这种灵活性，就很难再回到像 `C++` 这样的静态语言，甚至是像 `Java` 这样的半静态语言。

但是，你为什么会想那样做呢？

现在是时候以更结构化的方式审视 Ruby 的语法了。

#### 脚注

[[47]](#f_0174.xhtml_FNPTR-47)

[`www.yaml.org`](http://www.yaml.org)

[[48]](#f_0174.xhtml_FNPTR-48)

[`www.json.org/json-en.html`](https://www.json.org/json-en.html)

版权所有 © 2024, The Pragmatic Bookshelf.

# 第 4 部分

Ruby 语言参考

> 本部分从底层向上审视 Ruby 语言。这里出现的大部分内容是 Ruby 语言的语法和语义。广泛的类和库模块将在第 V 部分中介绍。然而，Ruby 的语法和库是紧密交织的——字面值是语法的一部分，但它们在库中创建对象，因此我们将根据需要介绍库的部分内容以解释语法。

# 第 24 章

语言参考：字面类型和表达式

到目前为止，我们已经以叙述性的方式介绍了 Ruby 的工作原理。在本章中，我们将更多地采用参考结构来讨论与字面类型和表达式相关的 Ruby 语法。在下一章中，我们将介绍与对象和类相关的语法。

## 源代码布局

Ruby 是一种面向行的语言。Ruby 表达式和语句在行尾结束，除非解析器可以确定该语句不完整。一些例子是当一行中的最后一个标记是运算符或逗号时，或者当一个未关闭的分隔符（如圆括号、方括号或花括号）尚未关闭时。行尾的反斜杠也告诉 Ruby 将表达式延续到下一行：

```ruby
# 不需要反斜杠 '\' -- 以运算符结尾
d = 4 + 5 +
    6 + 7

# 不需要反斜杠 '\' -- 有未关闭的圆括号
e = (4 + 5
    + 6 + 7)

# 需要反斜杠 '\' -- 以数字结尾
f = 8 + 9 \
    + 10
```

分号可用于分隔一行中的多个表达式：

```ruby
a = 1
b = 2; c = 3
```

注释以 `#` 开头，一直延续到物理行的末尾。注释在语法分析期间被忽略。

多行注释的第一行以 `=begin` 开头，最后一行以 `=end` 开头。中间的行被 Ruby 忽略，可用于注释掉代码段或嵌入文档。`=begin` 和 `=end` 标记不能缩进；它们必须从行的第一列开始，如下所示：

```ruby
=begin
this is
all a
multiline comment
=end
```

Ruby 在文件顶部使用注释语法来指定影响文件解析方式的指令。这些通常被称为“魔法注释”，它们必须出现在文件中第一行未注释的 Ruby 代码之前。这些魔法注释的语法是 `# 指令: 值`。

如果你有多个魔法注释，你可以将它们放在单独的行上，只要它们都在第一行 Ruby 代码之前：

```ruby
# frozen_string_literal: true
# encoding: big5
```

你也可以将它们放在一行上，用分号分隔，并用 `-*-` 包围，如下所示：

```ruby
# -*- frozen_string_literal: true; encoding: big5 -*-
```

此语法基于 Emacs 编辑器使用的文件配置语法。

下表列出了 Ruby 支持的魔法注释指令：

* * *

表 10\. 魔法注释指令

| 注释 | 定义 |
| --- | --- |
| `coding` | `encoding` 的同义词。 |
| `encoding` | 文件中字符串字面值的默认编码，以及整个源代码的编码。默认值为 `utf-8`。 |
| `frozen_string_literal` | 如果为 `true`，则在解析期间加载字符串字面值时，它们会自动冻结以使其不可变。带插值的字符串字面值永远不会被冻结。默认值为 `false`。 |
| `sharable_constant_value` | 此指令更改不可变常量的行为，以允许它们被 ractors 共享。默认值为 `none`，在这种情况下，常量不会被冻结，也不能与 ractors 共享。值为 `literal` 时，被赋予字面值的常量会被冻结并可以共享。值为 `experimental_copy` 时，常量在与 ractors 共享时会自动复制，值为 `experimental_everything` 时，所有常量值都是可共享的。此指令是实验性的，可能会发生变化。与其他魔法注释不同，此指令可以在文件中多次使用，并且适用直到下一个此指令实例或其声明范围结束。 |
| `warn_indent` | 如果为 `true`，则在加载文件时，源代码中不匹配的缩进会触发警告。默认值为 `false`，除非 Ruby 使用 `-w` 开关运行，此时默认值为 `true`。 |

* * *

Ruby 源文件默认假定使用 `UTF-8` 编码编写，但可以通过 `encoding` 魔法注释进行更改。

你可以将程序通过管道传输到 Ruby 解释器的标准输入流：

```bash
$ echo 'puts "Hello"' | ruby
```



如果 Ruby 在源代码中任何位置遇到一行仅包含 `__END__`（前后均无空白字符）的内容，它会将该行视为程序的结束，之后的所有行都不会被当作程序代码处理。这些后续行被视为数据，可以通过全局 IO 对象 `DATA` 读入运行中的程序。`DATA` 对象仅包含主程序文件中 `__END__` 之后的行，其他文件中 `__END__` 之后的行将被忽略。

```ruby
DATA.each_line do |line|
  p line
end

__END__
line one
line two
```

*输出：*

```
"line one\n"
"line two\n"
```

### BEGIN 和 END 块

每个 Ruby 源文件都可以声明在文件加载时运行的代码块（`BEGIN` 块）和在程序执行完毕后运行的代码块（`END` 块）：

```ruby
BEGIN {    begin code } END {    end code }
```

一个程序可以包含多个 `BEGIN` 和 `END` 块。`BEGIN` 块按它们出现的顺序执行。`END` 块则按相反的顺序执行。

这些块确实有点晦涩。它们似乎主要用于命令行中的一行命令，以便在实际的一行命令前后进行初始化或清理。

```bash
$ ruby -ne "BEGIN {result = ""}; END {p result}; result += gets.upcase" testfile
```

借助 `-n` 作为 while 循环以及这些块，这段代码等同于以下内容：

```ruby
result = ""
while gets
  result << gets.upcase
end
p result
```

由于 `gets` 被用作 while 条件，这段代码会打印文件中的每隔一行。

### 语法中的 Unicode

Ruby 允许你使用 Unicode 字符作为变量和方法名，如下例所示：

```ruby
def ∑(*args)
  args.sum
end

puts ∑(1, 3, 5, 9)
```

*输出：*

```
18
```

这可能导致一些非常晦涩且难以使用的代码。（例如，前面代码中的求和字符是真正的求和符号 `\u2211`，还是希腊字母 sigma `\u03a3`？）仅仅因为我们能做某事，并不意味着我们一定应该这样做。

## Ruby 字面量

Ruby 对于布尔值、数字、lambda、范围、正则表达式、字符串、符号以及数组和哈希集合等标量值有特殊的语法。尽管 Ruby 中的所有类型都是作为类实现的，但这些类型有创建其字面值的特殊语法。Lambda 字面量将在 Proc 对象 中介绍；我们将在本文讨论其余部分。

### 布尔字面量

Ruby 提供了字面值 `true` 和 `false`。`true` 值是单例类 `TrueClass` 的实例，在逻辑表达式中表示真值。`false` 值是单例类 `FalseClass` 的实例，在逻辑表达式中表示假值。字面值 `nil` 是单例类 `NilClass` 的唯一实例，在逻辑表达式中也表示假值。

Ruby 中唯一逻辑上为假的值是 `false` 和 `nil`。你有时会看到术语“假值”用来涵盖这两个值。所有其他值，包括空字符串和数组，在逻辑上都为真。这些有时被称为“真值”。目前，Ruby 没有办法创建一个在逻辑上表现为假的新值。

### 整数和浮点数

Ruby 整数是 `Integer` 类的对象。`Integer` 对象保存适合本机机器字长减去 1 位的整数。整数的内部存储会根据数字的大小而变化，但在 Ruby 中几乎所有的用途中，这个内部细节都被抽象掉了。

整数使用可选的前导符号和可选的基数指示符（`0` 或 `0o` 表示八进制，`0d` 表示十进制，`0x` 表示十六进制，或 `0b` 表示二进制）编写，后跟相应基数的数字字符串。数字字符串中的下划线字符会被忽略。

```ruby
123456 => 123456
0d123456 => 123456
123_456 => 123456 # - 下划线被忽略
-543 => -543 # - 负数
0xaabb => 43707 # - 十六进制
0377 => 255 # - 八进制
0o377 => 255 # - 八进制
-0b10_1010 => -42 # - 二进制（取反）
123_456_789_123_456_789 => 123456789123456789 # 大数字的内部存储
```

带有小数点和/或指数的数字字面量会被转换为 `Float` 对象，对应于本机架构的双精度数据类型。你必须在小数点后跟一个数字；如果你写 `1.e3`，Ruby 会尝试在 `Fixnum` `1` 上调用方法 `e3`。你必须在小数点前至少放置一个数字。

```ruby
12.34 # => 12.34
-0.1234e2 # => -12.34
1234e-2 # => 12.34
```

### 有理数和复数

支持有理数（整数的比率）和复数的类内置于 Ruby 解释器中。有理数有一种字面语法，由一个表达式后跟字母 `r` 组成：

```ruby
2r # => (2/1)
3/4r # => (3/4)
-2/5r # => (-2/5)
2/-5r # => (-2/5)
1.4r # => (7/5)
3/9r # => (1/3)
```

复数是带有 `i` 后缀表示虚部的整数：

```ruby
2i # => (0+2i)
4 + 3i # => (4+3i)
```

一个数可以同时是有理数和虚数，但 `r` 需要在后缀列表中位于 `i` 之前。

## 字符串

Ruby 提供了多种创建字面字符串的机制。每种机制都生成 `String` 类型的对象。不同的机制在字符串的定界方式和对字面内容进行替换的程度上有所不同。字面字符串使用包含它们的文件的源编码进行编码。

单引号字符串字面量（`'_stuff_'` 和 `%q/_stuff_/`）经历的替换最少。它们将序列 `\\` 转换为单个反斜杠，并且反斜杠可用于转义单引号或字符串定界符。所有其他反斜杠在字符串中按字面意思出现。

```ruby
'hello' # => hello
'a backslash \'\\\'' # => a backslash '\'
%q/simple string/ # => simple string
%q(nesting (really) works) # => nesting (really) works
%q(escape a\) with backslash) # => escape a) with backslash
%q no_blanks_here ; # => no_blanks_here
```

双引号字符串（`"_stuff_"`、`%Q/_stuff_/` 和 `%/_stuff_/`）会经历额外的替换。请参考此处显示的表格。

* * *

表 11. 双引号字符串中的替换

| `#{code}` | `code` 的值 | `\b` | 退格 (0x08) | `\t` | 制表符 (0x09) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `\nnn` | 八进制 `nnn` | `\cx` | Ctrl+x | `\uxxxx` | Unicode 字符 |
| `\x` | x | `\e` | 转义 (0x1b) | `\u{xx xx xx}` | Unicode 字符 |
| `\C-x` | Ctrl+x | `\f` | 换页 (0x0c) | `\v` | 垂直制表符 (0x0b) |
| `\M-x` | Meta+x | `\n` | 换行 (0x0a) | `\xnn` | 十六进制 `nn` |
| `\M-\C-x` | Meta+Ctrl+x | `\r` | 回车 (0x0d) |  |  |
| `\a` | 响铃/警报 (0x07) | `\s` | 空格 (0x20) |  |  |

* * *

以下是一些示例：

```ruby
a = 123
"\123mile" # => Smile
"Greek pi: \u03c0" # => Greek pi: π
"Greek \u{70 69 3a 20 3c0}" # => Greek pi: π
"Say \"Hello\"" # => Say "Hello"
%Q!"I said 'nuts'\!," I said! # => "I said 'nuts'!," I said
%Q{Try #{a + 1}, not #{a - 1}} # => Try 124, not 122
%<Try #{a + 1}, not #{a - 1}> # => Try 124, not 122
"Try #{a + 1}, not #{a - 1}" # => Try 124, not 122
%{ #{ a = 1; b = 2; a + b } } # => 3
```



最后，可能也是最不常用的功能，你可以通过在字符前加上问号来获取对应 ASCII 字符的字符串，其中"a"可以代表任何 ASCII 字符。请参考下表：

* * *

表 12\. ASCII 字符表达式

| `?a` | `a` | ASCII 字符 |
| --- | --- | --- |
| `?\n` | `\n` | 换行符 (0x0a) |
| `?\C-a` | `\u0001` | 控制字符 a (0x65 & 0x9f) == 0x01 |
| `?\M-a` | `\xE1` | 元字符设置第 7 位 |
| `?\M-\C-a` | `\x81` | 元字符与控制字符 a |
| `?\C-?` | `\u007F` | 删除字符 |

* * *

在双引号字符串中，序列 `#{EXPR}` 会导致花括号内的表达式被求值、转换为字符串，并插入到字符串中。如果你想插入实例变量、类变量或全局变量，可以不使用花括号；直接使用 `#@var`、`#@@var` 或 `#$var` 即可。但为了保持一致性，建议使用花括号。

字符串可以跨越多个输入行继续，这种情况下它们将包含换行符。

你可以使用 here 文档来表示长字符串字面量。当 Ruby 解析序列 `<<IDENTIFIER` 或 `<<QUOTED_STRING` 时，它会将其替换为由连续逻辑输入行构建的字符串字面量。当它找到以标识符或带引号字符串开头的行时，就会停止构建字符串。你可以在 `<<` 字符后立即放置一个减号，这样终止符就可以从边距缩进。如果使用带引号的字符串来指定终止符，则其引号规则将应用于 here 文档；否则，应用双引号规则。

[reference/quoting.rb](http://media.pragprog.com/titles/ruby5/code/reference/quoting.rb)

```ruby
print <<HERE
*Double quoted*
here document.
It is #{Time.now}
HERE

print <<-'THERE'
 *This is single quoted.*
 *The above used #{Time.now}*
THERE
```

*输出：*

```
Double quoted
here document.
It is 2023-11-02 17:16:26 -0500
This is single quoted.
The above used #{Time.now}
```

在标识符前放置波浪号 (`~`) 会移除 here 文档每一行的所有前导空格，允许 heredoc 为了可读性而缩进：

[reference/heredoc.rb](http://media.pragprog.com/titles/ruby5/code/reference/heredoc.rb)

```ruby
print <<~HERE
 *This is indented.*
 *But the result will not have*
 *the indentation.*
HERE
```

*输出：*

```
This is indented.
But the result will not have
the indentation.
```

heredoc 语法的一个奇特之处在于，如果你想在结果字符串上调用方法，你需要在开头的标识符后链接该方法，就像这个调用 `upcase` 的例子。

[reference/heredoc_2.rb](http://media.pragprog.com/titles/ruby5/code/reference/heredoc_2.rb)

```ruby
print <<~HERE.upcase
 *This is indented.*
 *But the result will not have*
 *the indentation.*
HERE
```

*输出：*

```
THIS IS INDENTED.
BUT THE RESULT WILL NOT HAVE
THE INDENTATION.
```

相邻的单引号和双引号字符串会被连接起来形成一个 `String` 对象——实际上，解析器将它们视为一个字符串：

```ruby
*'Con'* *"cat"* *"en"* *"ate"* # => "Concatenate"
```

每次字符串字面量被赋值或作为参数传递时，都会创建一个新的 `String` 对象。

```ruby
3.times do
print *"hello"*.object_id, *" "*
end
```

*输出：*

```
60 80 100
```

为了避免这种行为，Ruby 引入了冻结字符串的概念。冻结字符串不可变，并且只分配一次。有一个例外，带插值的字符串永远不会被冻结。未来尝试分配冻结字符串将导致相同的对象。你可以通过在字符串上调用 `freeze` 来创建冻结字符串。

```ruby
3.times do
print *"hello"*.freeze.object_id, *" "*
end
```

*输出：*

```
60 60 60
```

你可以使用 `frozen_string_literal` 魔术注释自动冻结文件中所有非插值的字面字符串。

字符串字面量始终使用包含它们的源文件的编码进行编码，无论字符串的内容如何：

```ruby
# encoding: utf-8
def show_encoding(str)
puts *"'*#{str}*' (size* #{str.size}*) is* #{str.encoding.name}*"*"
end

show_encoding *"cat"* # latin 'c', 'a', 't'
show_encoding *"∂og"* # greek delta, latin 'o', 'g'
```

*输出：*

```
'cat' (size 3) is UTF-8
'∂og' (size 3) is UTF-8
```

仅包含 7 位字符的符号和正则表达式字面量使用 US-ASCII 编码。否则，它们将具有包含它们的文件的编码。

```ruby
# encoding: utf-8
def show_encoding(str)
puts *"*#{str.inspect}* is* #{str.encoding.name}*"*"
end
show_encoding *:cat*
show_encoding :∂og

show_encoding */cat/*
show_encoding */∂og/*
```

*输出：*

```
:cat is US-ASCII
:∂og is UTF-8
/cat/ is US-ASCII
/∂og/ is UTF-8
```

你可以使用 `\u` 转义在字符串和正则表达式中创建任意 Unicode 字符。这有两种形式：`\uxxxx` 允许你使用四个十六进制数字编码一个字符，而分隔形式 `\u{x... x... x...}` 允许你指定可变数量的字符，每个字符具有可变数量的十六进制数字：

```ruby
# encoding: utf-8
*"Greek pi:* *\u*03c0"* # => "Greek pi: π"
*"Greek pi:* *\u*{3c0}"* # => "Greek pi: π"
*"Greek* *\u*{70 69 3a 20 3c0}"* # => "Greek pi: π"
```

包含 `\u` 的字面量将始终以 UTF-8 编码，无论源文件编码如何。

`bytes` 方法是检查字符串对象中字节的一种便捷方式。请注意，在以下代码中，16 位码点被转换为两字节的 UTF-8 编码：

```ruby
# encoding: utf-8
*"pi:* *\u*03c0"*.bytes # => [112, 105, 58, 32, 207, 128]
```

### 范围

*表达式* .. *表达式* *表达式* ... *表达式*

在条件表达式的上下文之外，`EXPR..EXPR` 和 `EXPRESSION...EXPRESSION` 构造 `Range` 对象。两点形式是包含范围；三点形式是排除其最后一个元素的范围。

如果范围用于比较目的以识别范围内的对象，则定义范围的对象只需要实现 `<=>` 比较运算符。如果范围用于迭代范围内的值，则范围两侧的元素可以是任何实现了名为 `succ` 的方法的对象，该方法返回序列中的下一个对象，例如整数和字符串。

可以构造没有起始值的范围，如 `..5`，或没有结束值的范围，如 `5...`。在这些情况下，范围在无界端是一个无限序列。无界范围在匹配一组值时很有用（例如使用 `...today` 表示过去的日期）。无界范围也可以在获取数组或字符串的子元素时使用，其中无限端代表数组的边缘：

```ruby
[*"a"*, *"b"*, *"c"*, *"d"*, *"e"*][..2] # => ["a", "b", "c"]
[*"a"*, *"b"*, *"c"*, *"d"*, *"e"*][2..] # => ["c", "d", "e"]
```

## 数组

[*表达式*, *表达式*, ...]

`Array` 类的字面量通过在方括号之间放置逗号分隔的对象引用来创建。对象可以是任何类型，彼此不必是相同类型。尾随逗号会被忽略。




| ​ | `arr = [fred, 10, 3.14, "This is a string", barney("pebbles")]` |

字符串数组可以使用快捷记法 `%w` 和 `%W` 构建。小写形式将空格分隔的标记提取到数组的连续元素中。不会对各个字符串执行替换。大写版本也将单词转换为数组，但会对每个单词执行所有正常的双引号字符串替换。单词之间的空格可以用反斜杠转义。快捷记法 `%i` 创建一个符号数组，例如 `%i[a b c]`。这些是通用分隔输入的形式，在 通用分隔输入 中有描述。

| ​ | `arr = %w(fred wilma barney betty great\ gazoo)` |

| ​ | `arr # => ["fred", "wilma", "barney", "betty", "great gazoo"]` |

| ​ | `arr = %w(Hey!\tIt is now -#{Time.now}-)` |

| ​ | `arr # => ["Hey!\tIt", "is", "now", "-#{Time.now}-"]` |

| ​ | `arr = %W(Hey!\tIt is now -#{Time.now}-)` |

| ​ | `arr # => ["Hey! It", "is", "now", "-2023-11-02 17:16:26 -0500-"]` |

## 哈希

`{key_expression => value_expression, ...}` `{key_expression: value_expression, ...}` `{key_and_value_expression:, ...}`

通过将键/值对列表放在花括号之间来创建一个字面量 Ruby 哈希。键和值可以用序列 `=>` 分隔。每个键/值对之间用逗号分隔：

| ​ | `colors = {"red" => 0xf00, "green" => 0x0f0, "blue" => 0x00f}` |

如果键是符号，你可以使用这种替代记法：

| ​ | `colors = {red: 0xf00, green: 0x0f0, blue: 0x00f}` |

这里的键语法与符号字面量语法完全匹配，只是冒号在末尾而不是开头，允许使用语法上有挑战性的名称作为符号，例如 `{"do-this": 3, "do that": 4}`。生成的键将是符号，而不是字符串。

特定哈希中的键和/或值不必具有相同的类型。键和值将按照它们被添加到哈希中的顺序依次访问。

#### 哈希键的要求

哈希键必须是响应 `hash` 消息并返回哈希码的对象，并且给定键的哈希码不得更改。哈希中使用的键还必须能够使用 `eql?` 进行比较。如果 `eql?` 对两个键返回 true，那么这些键也必须具有相同的哈希码。这意味着在使用某些类（如 `Array` 和 `Hash`）作为键时需要小心，因为它们的哈希值可能会根据其内容而改变。

如果你保留一个用作键的对象的外部引用，并使用该引用来更改对象，从而更改其哈希码，那么基于该键的哈希查找可能无法工作。你可以通过调用其 `rehash` 方法来强制哈希重新索引。

| ​ | `arr = [1, 2, 3]` |

| ​ | `hash = {arr => "value"}` |

| ​ | `hash[arr] # => "value"` |

| ​ | `arr[1] = 99` |

| ​ | `hash # => {[1, 99, 3]=>"value"}` |

| ​ | `hash[arr] # => nil` |

| ​ | `hash.rehash` |

| ​ | `hash[arr] # => "value"` |

因为字符串经常用作哈希键，并且字符串内容经常被更改，所以 Ruby 将字符串键视为特殊情况。如果你使用 `String` 对象作为哈希键，哈希将在内部复制该字符串，并使用该副本作为其键。副本将被冻结。对原始字符串所做的任何更改都不会影响哈希。

如果你编写自己的类并使用它们的实例作为哈希键，你需要确保要么 (a) 键对象的哈希值在对象创建后不会改变，要么 (b) 你记得在键哈希值更改时调用 `rehash` 方法来重新索引哈希。

#### 哈希快捷方式

通常，哈希键与当前上下文中的值具有相同的名称，并且你希望将该值分配给该键，例如 `{red: red, green: green, blue: blue}`。如果该值在创建哈希的上下文中已经存在，那么你可以省略该值，而使用现有的局部值：

| ​ | `red = 0xf00` |

| ​ | `green = 0x0f0` |

| ​ | `blue = 0x00f` |

| ​ | `colors = {red:, green:, blue:}` |

键可以是局部变量或不带参数的方法。

## 符号

Ruby 符号是类似于字符串的标识符，但针对快速查找进行了优化。如果你想要的符号是一个标识符——没有空格和特殊字符——你可以通过在名称前加上冒号来构造该名称的符号。你可以通过在字符串字面量前加上冒号来构造任何其他任意字符串的符号。双引号字符串中会发生替换。你也可以使用 `%s` 分隔记法来创建符号。

特定的名称或字符串将始终生成相同的符号和相同的内部对象，无论该名称在程序中如何使用。

| ​ | `:Object` |

| ​ | `:my_variable` |

| ​ | `:"Ruby rules"` |

| ​ | `a = "cat"` |

| ​ | `:'catsup' # => :catsup` |

| ​ | `:"#{a}sup" # => :catsup` |

| ​ | `:'#{a}sup' # => :"#{a}sup"` |

| ​ | `%s{"symbol with quotes"} # => :"\"symbol with quotes\""` |

其他语言可能使用术语“驻留”来指代为所有具有相同值的对象拥有单一内部表示的过程。这些语言可能将符号称为驻留字符串或原子。

## 正则表达式

正则表达式字面量是 `Regexp` 类型的对象。它们通过显式调用 `Regexp.new` 或隐式使用字面量形式 `/_pattern_/` 和 `%r{_pattern_}` 来创建。`%r` 构造是通用分隔输入的一种形式，如 通用分隔输入 中所述。

`/pattern/` `/pattern/options` `%r{pattern}` `%r{pattern}options` `Regexp.new("pattern" <, options>)`

`options` 是 `i`（不区分大小写）、`o`（替换一次）、`m`（匹配换行符）和 `x`（允许空格和注释）中的一个或多个。你还可以使用 `n`（无编码-ASCII）、`e`（EUC）、`s`（Shift_JIS）或 `u`（UTF-8）来覆盖模式的默认编码。

在正则表达式中，下表中的每个条目都匹配其描述中描述的字符。大多数字符匹配自身，但几个特殊字符或模式具有定义的匹配项。

* * *

表 13\. 正则表达式特殊字符

| 字符 | 除了 `.` `|` `(` `)` `` `\` `^` `{` `+` `$` `*` 和 `?` 之外的所有字符都匹配自身。要匹配这些字符中的任何一个，请在其前面加上反斜杠。 |

| `\a` `\cx` `\e` `\f` `\r` `\t` `\unnnn` `\v` `\xnn` `\nnn` `\C-\M-x` `\C-x` `\M-x` | 匹配根据表 11 [双引号字符串中的替换 派生的字符。 |

| `^` | 匹配行的开头。 |

| `$` | 匹配行的结尾。 |

| `\A` | 匹配整个字符串的开头。 |

| `\z`, `\Z` | 匹配整个字符串的结尾。`\Z` 忽略尾随的 `\n`。 |

| `\d`, `\h` | 匹配任何十进制数字或十六进制数字（`[0-9a-fA-F]`）。如果设置了 Unicode，则匹配 Unicode 十进制数字。 |

| `\s` | 匹配任何空白字符：制表符、换行符、垂直制表符、换页符、回车符和空格。如果设置了 Unicode，还匹配 `[\t\n\r\x{000B}\x{000C}\x{0085}]` 加上 `Line_Separator`、`Paragraph_Separator`、`Space_Separator`。 |

| `\w` | 匹配任何单词字符：字母数字字符和下划线。如果设置了 Unicode，则匹配 `Letter`、`Mark`、`Number`、`Connector_Punctuation`。 |

| `\D`, `\H`, `\S`, `\W` | `\d`、`\h`、`\s` 和 `\w` 的否定形式，匹配不是数字、十六进制数字、空白或单词字符的字符，具体取决于指定的编码。 |

| `\b`, `\B` | 匹配单词/非单词边界。 |

| `\G` | 上一次重复搜索完成的位置。 |

| `\K` | 丢弃匹配中 `\K` 左侧的部分。 |

| `\R` | 通用的行尾序列。如果设置了 Unicode，还匹配 Unicode 行尾字符。 |

| `\X` | Unicode 字素。通常仅在 Unicode 编码中有用。 |




| `\p{property}`, `\P{property}`, `\p{!property}` | 匹配在/不在给定属性中的字符。 |

| `.`（句点） | 出现在方括号外时，匹配除换行符外的任何字符。（使用 `/m` 选项时，它也匹配换行符）。 |

| `[characters]` | 匹配指定集合中的单个字符。 |

| `re*` | 匹配 `re` 的零次或多次出现。 |

| `re+` | 匹配 `re` 的一次或多次出现。 |

| `re{m,n}` | 匹配 `re` 至少 `m` 次且至多 `n` 次出现。 |

| `re{m,}` | 匹配 `re` 至少 `m` 次出现。 |

| `re{,n}` | 匹配 `re` 至多 `n` 次出现。 |

| `re{m}` | 精确匹配 `re` 的 `m` 次出现。 |

| `re?` | 匹配 `re` 的零次或一次出现。修饰符 `?`、`*`、`+` 和 `{m,n}` 默认是贪婪的。附加问号使其变为最小匹配，附加加号使其变为占有式匹配（即它们是贪婪的且不会回溯）。 |

| `re1 | re2` | 匹配 `re1` 或 `re2`。 |

| `(...)` | 圆括号对正则表达式进行分组并引入扩展。 |

| `#{...}` | 在模式中替换表达式，类似于字符串。默认情况下，每次计算正则表达式字面量时都会执行替换。使用 `/o` 选项时，仅在第一次执行。 |

| `\1`, `\2`, ... `\n` | 匹配第 n 个分组子表达式匹配的值。 |

| `(?# comment)` | 在模式中插入注释。 |

| `(?:re)` | 将 `re` 变成分组但不生成反向引用。 |

| `(?=re)`, `(?!re)` | 如果 `re` 在此位置存在/不存在则匹配，但不消耗它。 |

| `(?<=re)`, `(?<!re)` | 如果 `re` 在此位置之前存在/不存在则匹配，但不消耗它。 |

| `(?>re)` | 匹配 `re` 但禁止后续回溯。 |

| `(?adimux)`, `(?-imx)` | 打开/关闭相应的 `a`、`d`、`i`、`m`、`u` 或 `x` 选项。如果在分组内使用，效果仅限于该分组。 |

| `(?adimux:re)`, `(?-imx:re)` | 为 `re` 打开/关闭 `i`、`m` 或 `x` 选项。 |

| `\n`、`\k’n’` 和 `\k<n>` | 第 n 个捕获的子模式。 |

| `(?<name>...)` 或 `(?’name’...)` | 为分组捕获的字符串命名。 |

| `\k<name>` 或 `\k’name’` | 命名分组的内容。 |

| `\k<name>+/-n` 或 `\k’name’+/-n` | 给定相对嵌套级别处的命名分组内容。 |

| `\g<name>` 或 `\g<number>` | 调用命名或编号分组。 |

* * *

### 正则表达式匹配变量

Ruby 在成功匹配正则表达式后设置多个变量。虽然这些变量以 `$` 开头，但它们的作用域是当前线程，而非真正的全局变量。在正则表达式匹配失败后，这些变量被设置为 `nil`。请参考下表。

* * *

表 14\. 正则表达式匹配变量

在这些描述中，符号 `[r/o]` 表示变量是只读的；如果程序尝试修改只读变量，将引发错误。标记为 `[thread]` 的条目是线程局部的。

| `$&` → `String` | 匹配的字符串（在成功模式匹配之后）。此变量在当前作用域内是局部的。`[r/o, thread]` |

| `$+` → `String` | 成功模式匹配后匹配的最高编号分组的内容。因此，在 `"cat" =~ /(c|a)(t|z)/` 中，`$+` 将被设置为 "t"。此变量在当前作用域内是局部的。`[r/o, thread]` |

| `$‘` → `String` | 成功模式匹配中匹配之前的字符串。此变量在当前作用域内是局部的。`[r/o, thread]` |

| `$’` → `String` | 成功模式匹配中匹配之后的字符串。此变量在当前作用域内是局部的。`[r/o, thread]` |

| `$1...$n` → `String` | 模式匹配中连续分组的内容。在 `"cat" =~ /(c|a)(t|z)/` 中，`$1` 将被设置为 "a"，`$2` 被设置为 "t"。此变量在当前作用域内是局部的。`[r/o, thread]` |

| `$~` → `MatchData` | 封装成功模式匹配结果的对象。变量 `$&`、`$‘`、`$’` 和 `$1` 到 `$9` 都派生自 `$~`。对 `$~` 赋值会更改这些派生变量的值。此变量在当前作用域内是局部的。`[thread]` |

* * *

### 字符类

如果你查看表格，会发现一些字符类的解释取决于为正则表达式定义的字符集选项。这些选项告诉正则表达式引擎（例如）单词字符是否仅为 ASCII 字母数字，或者是否应扩展以包含 Unicode 字母、标记、数字和连接标点。选项使用序列 `(?_option_)` 设置，其中选项 `d` 表示默认模式，`a` 表示仅 ASCII 支持，`u` 表示完整的 Unicode 支持。如果未指定选项，则默认为 `(?d)`。`d` 和 `a` 之间似乎没有太大区别。

| ​ | `show_regexp(*'über.'*, */\w+/*) *# => ü->ber<-.*` |

| ​ | `show_regexp(*'über.'*, */(?a)\w+/*) *# => ü->ber<-.*` |

| ​ | `show_regexp(*'über.'*, */(?d)\w+/*) *# => ü->ber<-.*` |

| ​ | `show_regexp(*'über.'*, */(?u)\w+/*) *# => ->über<-.*` |

| ​ |  |

| ​ | `show_regexp(*'über.'*, */\W+/*) *# => ->ü<-ber.*` |

| ​ | `show_regexp(*'über.'*, */(?a)\W+/*) *# => ->ü<-ber.*` |

| ​ | `show_regexp(*'über.'*, */(?d)\W+/*) *# => ->ü<-ber.*` |

| ​ | `show_regexp(*'über.'*, */(?u)\W+/*) *# => über->.<-*` |

POSIX 字符类，如表 15 ​*POSIX 字符类*​ 所示，对应于同名的 [ctype(3)](http://www.freebsd.org/cgi/man.cgi?query=ctype&sektion=3) 宏。它们也可以通过在第一个冒号后插入向上箭头（或脱字符）来取反：

| ​ | `show_regexp(*'Price $12.'*, */[aeiou]/*) *# => Pr->i<-ce $12.*` |

| ​ | `show_regexp(*'Price $12.'*, */[[:digit:]]/*) *# => Price $->1<-2.*` |

| ​ | `show_regexp(*'Price $12.'*, */[[:space:]]/*) *# => Price-> <-$12.*` |

| ​ | `show_regexp(*'Price $12.'*, */[[:^alpha:]]/*) *# => Price-> <-$12.*` |

| ​ | `show_regexp(*'Price $12.'*, */[[:punct:]aeiou]/*) *# => Pr->i<-ce $12.*` |

根据我们的经验，这些版本在实际 Ruby 代码中要少见得多。但 POSIX 类确实匹配非 ASCII 字符。

你可以使用 `&&` 创建字符类的交集。因此，要匹配所有不是元音的 ASCII 小写字母，你可以使用这个：

| ​ | `str = *"now is the time"*` |

| ​ | `str.**gsub**(*[/[a-z&&[^aeiou]]/*, *'*'*) *# => "*o* i* **e *i*e"*` |

`\p` 结构为你提供了一种编码感知的方式来匹配具有特定 Unicode 属性的字符（如表 16 ​*Unicode 字符属性*​ 所示）：

| ​ | `*# encoding: utf-8*` |

| ​ | `string = *"∂y/∂x = 2πx"*` |

| ​ | `show_regexp(string, */\p{Alnum}/*) *# => ∂->y<-/∂x = 2πx*` |

| ​ | `show_regexp(string, */\p{Digit}/*) *# => ∂y/∂x = ->2<-πx*` |

| ​ | `show_regexp(string, */\p{Space}/*) *# => ∂y/∂x-> <-= 2πx*` |

| ​ | `show_regexp(string, */\p{Greek}/*) *# => ∂y/∂x = 2->π<-x*` |

| ​ | `show_regexp(string, */\p{Graph}/*) *# => ->∂<-y/∂x = 2πx*` |

* * *

表 15\. POSIX 字符类

|  | POSIX 字符类（Unicode） |

| --- | --- |

|  | 括号中的文本表示 Unicode 类。如果正则表达式的编码是 Unicode 编码之一，则适用这些类。 |

| `[:alnum:]` | 字母数字（Letter | Mark | Decimal_Number） |

| `[:alpha:]` | 大写或小写字母（Letter | Mark） |

| `[:ascii:]` | 7 位字符，包括非打印字符。这是 Ruby 支持的非标准类。 |

| `[:blank:]` | 空格和制表符（+ Space_Separator） |

| `[:cntrl:]` | 控制字符——至少 0x00--0x1f、0x7f（Control | Format | Unassigned | Private_Use | Surrogate） |

| `[:digit:]` | 数字（Decimal_Number） |

| `[:graph:]` | 除空格外的可打印字符（Unicode 还排除 Control、Unassigned 和 Surrogate） |

| `[:lower:]` | 小写字母（Lowercase_Letter） |

| `[:print:]` | 任何可打印字符（包括空格） |




| `[:punct:]` | 可打印字符，不包括空格和字母数字（`Connector_Punctuation` &#124; `Dash_Punctuation` &#124; `Close_Punctuation` &#124; `Final_Punctuation` &#124; `Initial_Punctuation` &#124; `Other_Punctuation` &#124; `Open_Punctuation`） |

| `[:space:]` | 空白字符（与 `\s` 相同） |

| `[:upper:]` | 大写字母（`Uppercase_Letter`） |

| `[:xdigit:]` | 十六进制数字（`0--9`、`a--f`、`A--F`） |

| `[:word:]` | 字母数字、下划线和多字节字符（`Letter` &#124; `Mark` &#124; `Decimal_Number` &#124; `Connector_Punctuation`）。这是 Ruby 支持的一个非标准类。 |

* * *

* * *

表 16\. Unicode 字符属性

| 字符属性 |

| --- |

| `\p{name}` | 匹配具有命名属性的字符 |

| `\p{^name}` | 匹配除命名属性外的任何字符 |

| `\P{name}` | 匹配除命名属性外的任何字符 |

| 属性名称。 |

| 属性名称中的空格、下划线和大小写会被忽略。 |

| 所有编码 | `Alnum`、`Alpha`、`Blank`、`Cntrl`、`Digit`、`Graph`、`Lower`、`Print`、`Punct`、`Space`、`Upper`、`XDigit`、`Word`、`ASCII` |

| EUC 和 SJIS | `Hiragana`、`Katakana` |

| UTF-n | `Any`、`Assigned`、`C`、`Cc`、`Cf`、`Cn`、`Co`、`Cs`、`L`、`Ll`、`Lm`、`Lo`、`Lt`、`Lu`、`M`、`Mc`、`Me`、`Mn`、`N`、`Nd`、`Nl`、`No`、`P`、`Pc`、`Pd`、`Pe`、`Pf`、`Pi`、`Po`、`Ps`、`S`、`Sc`、`Sk`、`Sm`、`So`、`Z`、`Zl`、`Zp`、`Zs`、`Arabic`、`Armenian`、`Bengali`、`Bopomofo`、`Braille`、`Buginese`、`Buhid`、`Canadian_Aboriginal`、`Cherokee`、`Common`、`Coptic`、`Cypriot`、`Cyrillic`、`Deseret`、`Devanagari`、`Ethiopic`、`Georgian`、`Glagolitic`、`Gothic`、`Greek`、`Gujarati`、`Gurmukhi`、`Han`、`Hangul`、`Hanunoo`、`Hebrew`、`Hiragana`、`Inherited`、`Kannada`、`Katakana`、`Kharoshthi`、`Khmer`、`Lao`、`Latin`、`Limbu`、`Linear_B`、`Malayalam`、`Mongolian`、`Myanmar`、`New_Tai_Lue`、`Ogham`、`Old_Italic`、`Old_Persian`、`Oriya`、`Osmanya`、`Runic`、`Shavian`、`Sinhala`、`Syloti_Nagri`、`Syriac`、`Tagalog`、`Tagbanwa`、`Tai_Le`、`Tamil`、`Telugu`、`Thaana`、`Thai`、`Tibetan`、`Tifinagh`、`Ugaritic`、`Yi` |

* * *

### 通用分隔符输入

除了正常的引用机制外，Ruby 还支持一种通用的分隔符序列，允许你编写字面量字符串、字符串和符号数组、正则表达式以及 shell 命令的替代形式。所有这些字面量都以一个百分号字符开头，后跟一个标识字面量类型的单个字符。这些字符在下表中进行了总结（实际的字面量值将在本章后面描述）：

* * *

表 17\. 字面量输入分隔符

| 类型 | 含义 | 示例 |

| --- | --- | --- |

| `%q` | 单引号字符串 | `%q{\a and #{1+2} are literal}` |

| `%Q`、`%` | 双引号字符串 | `%Q{\a and #{1+2} are expanded}` |

| `%w`、`%W` | 字符串数组 | `%w[one two three]` |

| `%i`、`%I` | 符号数组 | `%i[one two three]` |

| `%r` | 正则表达式模式 | `%r{cat&#124;dog}` |

| `%s` | 一个符号 | `%s!a symbol!` |

| `%x` | Shell 命令 | `%x(df -h)` |

* * *

与它们的小写对应项不同，`%I`、`%Q` 和 `%W` 会执行插值：

| ​  | ​*%i{one digit#{1+1} three}*​ ​*# => [:one, :"digit\#{1+1}", :three]*​ |

| ​  | ​*%I{one digit*​​*#{*​1+1​*}*​​ *three}*​ ​*# => [:one, :digit2, :three]*​ |

| ​  | ​*%q{one digit#{1+1} three}*​ ​*# => "one digit\#{1+1} three"*​ |

| ​  | ​*%Q{one digit*​​*#{*​1+1​*}*​​ *three}*​ ​*# => "one digit2 three"*​ |

| ​  | ​*%w{one digit#{1+1} three}*​ ​*# => ["one", "digit\#{1+1}", "three"]*​ |

| ​  | ​*%W{one digit*​​*#{*​1+1​*}*​​ *three}*​ ​*# => ["one", "digit2", "three"]*​ |

类型字符之后是一个分隔符，可以是任何非字母数字或多字节字符。如果分隔符是 `(`、``、`{` 或 `<` 字符，则字面量由直到匹配的闭合分隔符的字符组成，并考虑嵌套的分隔符对。对于所有其他分隔符，字面量由直到下一个出现的分隔符字符的字符组成。

| ​  | ​*%q/this is a string/*​ |

| ​  | ​*%q-string-*​ |

| ​  | ​*%q(a (nested) string)*​ |

分隔字符串可以跨多行；行尾和续行开头的所有空格都将包含在字符串中：

| ​  | `meth = %q{def fred(a)` |

| ​  | ` a.each {|i| puts i }` |

| ​  | `end}` |

## 名称

Ruby 名称用于引用常量、变量、方法、类和模块。名称的第一个字符有助于 Ruby 确定其预期用途。某些名称（在下表中列出）是关键字，不应用作变量、方法、类或模块名称。（从技术上讲，其中许多名称是合法的方法或变量名称；只是以这种方式使用会非常令人困惑。）方法名称在 [​*方法定义*​ 中有描述。

* * *

表 18\. 保留字

| `__ENCODING__` | `__FILE__` | `__LINE__` | `BEGIN` | `END` | `alias` | `and` | `begin` |

| `break` | `case` | `class` | `def` | `defined?` | `do` | `else` | `elsif` | `end` |

| `ensure` | `false` | `for` | `if` | `in` | `module` | `next` | `nil` | `not` |

| `or` | `redo` | `rescue` | `retry` | `return` | `self` | `super` | `then` | `true` |

| `undef` | `unless` | `until` | `when` | `while` | `yield` |  |  |  |

* * *

在这些描述中，大写字母是来自任何 Unicode 字母表的大写字母，数字表示 0 到 9。小写字母表示在当前编码中有效的任何非 7 位字符，特别包括下划线（`_`）。使用非 7 位字符的名称将无法从具有不同编码的其他源文件中使用。

名称是一个大写字母、一个小写字母或一个下划线，后跟名称字符，名称字符是大小写字母、下划线和数字的任意组合。

局部变量名由一个小写字母后跟名称字符组成。按照惯例，使用下划线而不是驼峰命名法来编写多单词名称，但解释器并不强制执行这一点。

| ​  | `fred` `anObject` `_x` `three_two_one` |

如果源文件编码是 UTF-8，`∂elta` 和 `été` 都是有效的局部变量名。

实例变量名以“at”符号（`@`）开头，后跟名称字符。通常的做法是在 `@` 之后使用小写字母。`@` 符号是实例变量名的一部分。

| ​  | `@name` `@_` `@size` |

类变量名以两个“at”符号（`@@`）开头，后跟名称字符。

| ​  | `@@name` `@@_` `@@Size` |

常量名以大写字母开头，后跟名称字符。类名和模块名是常量，并遵循常量命名约定。

按照惯例，常量对象引用通常全部使用大写字母和下划线拼写，而类和模块名使用混合大小写：

| ​  | `module Math` |

| ​  | `ALMOST_PI = 22.0/7.0` |

| ​  | `end` |

| ​  | `class BigBlob` |

| ​  | `end` |

全局变量和一些特殊的系统值以美元符号（`$`）开头，后跟名称字符。此外，Ruby 定义了一组两个字符的全局变量名，其中第二个字符是标点符号。这些预定义变量列在 ​*预定义值*​ 中。最后，全局变量名可以使用 `$-` 后跟单个字母或下划线来形成。后一种变量通常反映相应命令行选项的设置（有关详细信息，请参阅 ​*执行环境值*​）：

| ​  | `$params` `$PROGRAM` `$!` `$_` `$-a` `$-K` |

### 变量/方法歧义

当 Ruby 在表达式中看到像 `a` 这样的名称时，它需要确定它是局部变量引用还是对无参数方法的调用。为了决定是哪种情况，Ruby 使用一种启发式方法。当 Ruby 解析源文件时，它会跟踪已被赋值的符号。Ruby 假设这些符号是变量。当它随后遇到一个可能是变量或方法调用的符号时，它会检查是否之前见过对该符号的赋值。如果是，它将该符号视为变量；否则，它将其视为方法调用。




作为一个有点病态的案例，考虑以下由 Clemens Hintze 提交的代码片段：

```ruby
def a
  puts "Function 'a' called"
  99
end

(1..2).each do |i|
  if i == 2
    puts "i==2, a=#{a}"
  else
    a = 1
    puts "i==1, a=#{a}"
  end
end
```

*输出：*

```
i==1, a=1
Function 'a' called
i==2, a=99
```

在解析文件时，Ruby 在`if`语句的主分支中看到了`puts`语句中对`a`的使用，并且由于它尚未看到任何对`a`的赋值，因此假设`a`是一个方法调用。但当它到达`else`分支中的`puts`语句时，它已经看到了一个赋值，因此将`a`视为一个变量。

请注意，赋值不必被执行——Ruby 只需要看到它即可。这个程序不会引发错误。

```ruby
a = 1 if false # => nil
a # => nil
```

## 值、变量和常量

Ruby 变量和常量持有对对象的引用。变量本身没有内在类型。相反，变量的类型完全由该变量所引用的对象响应的消息来定义。（当我们说一个变量没有类型时，我们的意思是任何给定的变量在不同时间可以持有对不同类型对象的引用。）

Ruby 常量也是对对象的引用。常量在首次被赋值时创建（通常在类或模块定义中）。Ruby 不像其他不够灵活的语言，它允许你更改常量的值，尽管这将生成一条警告消息，该消息会发送到`$stderr`：

```ruby
MY_CONST = 1
puts "First MY_CONST = #{MY_CONST}"

MY_CONST = 2 # generates a warning but sets MY_CONST to 2
puts "Then MY_CONST = #{MY_CONST}"
```

*输出：*

```
First MY_CONST = 1
Then MY_CONST = 2
```

请注意，尽管常量不应该被更改，但你可以更改它们所引用对象的内部状态（你可以冻结对象以防止这种情况）。这是因为赋值可能会为对象创建别名，从而创建两个对同一对象的引用。

```ruby
MY_CONST = "Tim"
MY_CONST[0] = "J" # alter string referenced by constant
MY_CONST # => "Jim"
```

### 常量和变量的作用域

在类或模块内部定义的常量可以在该类或模块内的任何地方访问，而无需引用封闭的类或模块。在类或模块外部，可以使用作用域运算符（`::`）加上一个返回相应类或模块对象的表达式作为前缀来访问该常量。

在任何类或模块外部定义的常量可以直接访问，或者使用不带前缀的作用域运算符访问。常量不能在方法中定义。可以通过在常量名称前使用类或模块名称和作用域运算符，从外部将常量添加到现有的类和模块中。

```ruby
OUTER_CONST = 99
class Const
  def get_const
    CONST
  end
  CONST = OUTER_CONST + 1
end

Const.new.get_const # => 100
Const::CONST # => 100
::OUTER_CONST # => 99
Const::NEW_CONST = 123
```

全局变量在整个程序中都可用。对特定全局名称的每次引用都返回相同的对象。引用未初始化的全局变量返回`nil`。

类变量在整个类或模块主体中都可用。类变量必须在使用前初始化。类变量在类的所有实例及其子类之间共享，并且在类本身内部可用：

```ruby
class Song
  @@count = 0

  def initialize
    @@count += 1
  end

  def Song.get_count
    @@count
  end
end
```

类变量属于定义它们时最内层的封闭类或模块。你不能在顶层使用类变量，否则会收到`RuntimeError`。

类变量会被子类继承，但如果首先在子类中定义，它们会向上传播：

```ruby
class Top
  @@A = "top A"
  @@B = "top B"
  def dump
    puts values
  end
  def values
    "#{self.class.name}: @@A = #@@A, @@B = #@@B"
  end
end

class MiddleOne < Top
  @@B = "One B"
  @@C = "One C"
  def values
    super + ", C = #@@C"
  end
end

class MiddleTwo < Top
  @@B = "Two B"
  @@C = "Two C"
  def values
    super + ", C = #@@C"
  end
end

class BottomOne < MiddleOne; end

class BottomTwo < MiddleTwo; end

Top.new.dump
MiddleOne.new.dump
MiddleTwo.new.dump
BottomOne.new.dump
BottomTwo.new.dump
```

*输出：*

```
Top: @@A = top A, @@B = Two B
MiddleOne: @@A = top A, @@B = Two B, C = One C
MiddleTwo: @@A = top A, @@B = Two B, C = Two C
BottomOne: @@A = top A, @@B = Two B, C = One C
BottomTwo: @@A = top A, @@B = Two B, C = Two C
```

由于这种行为，类变量往往令人困惑、难以调试且难以推理，因此我们建议避免使用它们。

实例变量在整个类主体的实例方法中都可用。引用未初始化的实例变量返回`nil`。每个对象（类的实例）都有一组唯一的实例变量。

局部变量的独特之处在于它们的作用域是静态确定的，但它们的存在是动态建立的。当局部变量在程序执行期间首次被赋值时，它会被动态创建。但局部变量的作用域被静态确定为紧邻的封闭块、方法定义、类定义、模块定义或顶层程序。如果同名的局部变量出现在不相交的作用域中，它们就是不同的变量。

方法参数被视为该方法的局部变量。

块参数在块被调用时被赋值。如果一个局部变量首次在块中被赋值，它就是该块的局部变量。如果一个块使用了在其定义所在作用域中先前定义的变量，该块将与该作用域共享该变量。

此规则有两个例外。块参数始终是块的局部变量。此外，在块参数列表末尾的分号后列出的变量也始终是块的局部变量：

```ruby
a = 1
b = 2
c = 3

some_method do |b; c|
  a = b + 1
  c = a + 1
  d = c + 1
end
```

在这个例子中，块内的变量`a`与周围作用域共享。变量`b`和`c`不共享，因为它们列在块的参数列表中，而变量`d`不共享，因为它只出现在块内部。



一个代码块会捕获其创建时存在的局部变量集合。这构成了其绑定的一部分。请注意，尽管变量的绑定在此时就已固定，但代码块在执行时仍能访问这些变量的当前值。即使原始的封闭作用域被销毁，绑定也会保留这些变量。

`while`、`until` 和 `for` 循环的主体并不充当代码块。它们是包含它们的作用域的一部分；之前存在的局部变量可以在循环中使用，并且在循环体之后创建的任何新局部变量在循环体外也可用。

### 预定义值

以下值在 Ruby 解释器中是预定义的。在这些描述中，符号 `[r/o]` 表示变量是只读的。如果程序试图修改只读变量，将会引发错误。毕竟，你大概不希望在程序执行中途改变 `true` 的含义（除非你是个政客）。标记为 `[thread]` 的条目是线程局部的。

许多全局变量看起来像漫画书里的脏话（`$_`、`$!`、`$&` 等）。这是出于“历史”原因——大多数这些变量名来自 Perl。如果你觉得记住所有这些标点符号很困难，你可能想看看 `English` 库，它为常用的全局变量提供了更具描述性的名称。

在接下来的变量和常量表格中，我们列出了变量名、引用对象的类型以及描述。

#### 异常信息

| `$!` → `Exception` | 传递给 `raise` 的异常对象。`[thread]` |
| `$@` → `Array` | 由最后一个异常生成的堆栈回溯。`[thread]` |

#### 输入/输出值

| `$/` → `String` | 输入记录分隔符（默认为换行符）。这是 `Kernel#gets` 等例程用来确定记录边界的值。如果设置为 `nil`，`gets` 将读取整个文件。 |
| `$-0` → `String` | `$/` 的同义词。 |
| `$\` → `String` | 在每次调用 `Kernel#print` 和 `IO#write` 等方法时，附加到输出末尾的字符串。默认值为 `nil`。 |
| `$,` → `String` | 在 `print` 和 `join` 等方法的参数之间输出的分隔符字符串。默认为 `nil`，即不添加任何文本。 |
| `$.` → `Fixnum` | 从当前输入文件读取的最后一行的行号。 |
| `$;` → `String` | `String#split` 使用的默认分隔符模式。可以使用 `-F` 命令行选项进行设置。 |
| `$<` → `ARGF.class` | `ARGF` 的同义词。参见 `ARGF`。 |
| `$>` → `IO` | `print` 和 `printf` 的目标流。默认值为 `STDOUT`。 |
| `$_` → `String` | `gets` 或 `readline` 读取的最后一行。`Kernel` 模块中的许多字符串相关函数默认操作 `$_`。该变量在当前作用域内是局部的。`[thread]` |
| `$-F` → `String` | `$;` 的同义词。 |
| `$stderr`, `$stdout`, `$stdin` → `IO` | 当前的标准错误、标准输出和标准输入流。 |

#### 执行环境值

| `$0` → `String` | 正在执行的顶级 Ruby 程序的名称。通常这是程序的文件名。在某些操作系统上，给这个变量赋值会改变进程报告的名称（例如，通过 `ps(1)` 命令）。 |
| `$*` → `Array` | 一个字符串数组，包含程序调用时的命令行选项。Ruby 解释器使用的选项已被移除。`[r/o]` |
| `$"` → `Array` | 一个数组，包含通过 `require` 加载的模块的文件名。`[r/o]` |
| `$$` → `Fixnum` | 正在执行的程序的进程号。`[r/o]` |
| `$?` → `Process::Status` | 最后一个终止的子进程的退出状态。`[r/o, thread]` |
| `$:` → `Array` | 一个字符串数组，其中每个字符串指定一个目录，用于搜索 `load` 和 `require` 方法使用的 Ruby 脚本和二进制扩展。初始值是通过 `-I` 命令行选项传递的参数值，后跟一个安装定义的标准库位置。可以从程序内部更新此变量以更改默认搜索路径；通常，程序使用 `$: << dir` 将 `dir` 追加到路径中。`[r/o]` |
| `$-a` → `Object` | 如果在命令行上指定了 `-a` 选项，则为 `true`。`[r/o]` |
| `__callee__` → `Symbol` | 词法封闭方法的名称。 |
| `$-d` → `Object` | `$DEBUG` 的同义词。 |
| `$DEBUG` → `Object` | 如果指定了 `-d` 命令行选项，则设置为 `true`。 |
| `__ENCODING__` → `String` | 当前源文件的编码。`[r/o]` |
| `__FILE__` → `String` | 当前源文件的名称。`[r/o]` |
| `$F` → `Array` | 如果使用了 `-a` 命令行选项，用于接收分割后的输入行的数组。 |
| `$FILENAME` → `String` | 当前输入文件的名称。等同于 `$<.filename`。`[r/o]` |
| `$-i` → `String` | 如果启用了就地编辑模式（可能使用了 `-i` 命令行选项），`$-i` 保存创建备份文件时使用的扩展名。如果你给 `$-i` 设置一个值，就会启用就地编辑模式，如 选项描述 中所述。 |
| `$-I` → `Array` | `$:` 的同义词。`[r/o]` |
| `$-l` → `Object` | 如果命令行上存在 `-l` 选项（启用行尾处理），则设置为 `true`。参见 选项描述。`[r/o]` |
| `__LINE__` → `String` | 源文件中的当前行号。`[r/o]` |
| `$LOAD_PATH` → `Array` | `$:` 的同义词。`[r/o]` |
| `$LOADED_FEATURES` → `Array` | `$"` 的同义词。`[r/o]` |
| `__method__` → `Symbol` | 词法封闭方法的名称。 |
| `$PROGRAM_NAME` → `String` | `$0` 的别名。 |
| `$-p` → `Object` | 如果命令行上存在 `-p` 选项（它会在你的程序周围放置一个隐式的 `while gets...end` 循环），则设置为 `true`。参见 选项描述。`[r/o]` |
| `$VERBOSE` → `Object` | 如果在命令行上指定了 `-v`、`--version`、`-W` 或 `-w` 选项，则设置为 `true`。如果没有选项，或者给出了 `-W1`，则设置为 `false`。如果指定了 `-W0`，则设置为 `nil`。将此选项设置为 `true` 会导致解释器和一些库例程报告额外信息。设置为 `nil` 会抑制所有警告（包括 `Object#warn` 的输出）。 |
| `$-v`, `$-w` → `Object` | `$VERBOSE` 的同义词。 |
| `$-W` → `Object` | 返回由 `-W` 命令行选项设置的值。 |

#### 标准对象

| `ARGF` → `Object` | 提供对文件列表的访问。由命令行处理使用。参见 `ARGF`。 |
| `ARGV` → `Array` | `$*` 的同义词。 |
| `ENV` → `Object` | 一个类似哈希的对象，包含程序的环境变量。作为 `Object` 类的一个实例，`ENV` 实现了完整的 `Hash` 方法集。用于查询和设置环境变量的值，例如 `ENV["PATH"]` 和 `ENV["term"]="ansi"`。 |
| `false` → `FalseClass` | `FalseClass` 类的单例实例。`[r/o]` |
| `nil` → `NilClass` | `NilClass` 类的单例实例。未初始化的实例变量和全局变量的值。`[r/o]` |
| `self` → `Object` | 当前方法的接收者（对象）。`[r/o]` |
| `true` → `TrueClass` | `TrueClass` 类的单例实例。`[r/o]` |

#### 全局常量

| `DATA` → `IO` | 如果主程序文件包含指令 `__END__`，那么常量 `DATA` 将被初始化，以便从中读取将返回源文件中 `__END__` 之后的行。 |
| `RUBY_COPYRIGHT` → `String` | 解释器版权。 |
| `RUBY_DESCRIPTION` → `String` | 解释器的版本号和架构。 |
| `RUBY_ENGINE` → `String` | Ruby 解释器的名称。对于 Matz 的版本返回 `"ruby"`。其他活跃的解释器包括 `jruby`、`ruby`、`opal` 和 `truffleruby`。 |
| `RUBY_PATCHLEVEL` → `String` | 解释器的补丁级别。 |
| `RUBY_PLATFORM` → `String` | 运行此程序的平台的标识符。此字符串与 GNU configure 工具使用的平台标识符形式相同（这并非巧合）。 |
| `RUBY_RELEASE_DATE` → `String` | 此版本的发布日期。 |




| `RUBY_REVISION` → String | 解释器的修订版本。 |
| `RUBY_VERSION` → String | 解释器的版本号。 |
| `STDERR` → IO | 程序实际的标准错误流。`$stderr` 的初始值。 |
| `STDIN` → IO | 程序实际的标准输入流。`$stdin` 的初始值。 |
| `STDOUT` → IO | 程序实际的标准输出流。`$stdout` 的初始值。 |
| `SCRIPT_LINES__` → Hash | 如果定义了常量 `SCRIPT_LINES__` 并且它引用一个哈希，Ruby 将存储一个条目，包含其解析的每个文件的内容，以文件名为键，字符串数组为值。 |
| `TOPLEVEL_BINDING` → Binding | 一个表示 Ruby 顶层作用域（程序最初执行的层级）绑定的 Binding 对象。 |

常量 `__FILE__` 和变量 `$0` 可以一起使用，以便仅在代码出现在用户直接运行的文件中时才执行。例如，库作者经常使用此方法在其库中包含测试，这些测试将在直接运行库源代码时运行，但如果源代码是通过 `require` 加载到另一个程序中则不会运行。

```ruby
# library code ...

if __FILE__ == $0
  # tests...
end
```

## 表达式、条件语句和循环

表达式中的单个项可以是以下任何一种：

*   字面量。Ruby 字面量包括布尔值、数字、字符串、数组、哈希、范围、符号和正则表达式。这些在 Ruby 字面量 中有描述。

*   Shell 命令。Shell 命令是用反引号或以 `%x` 开头的通用分隔字符串括起来的字符串。该字符串使用主机操作系统的标准 shell 执行，生成的标准输出流作为表达式的值返回。执行还会将 `$?` 变量设置为命令的退出状态：

```ruby
filter = "*.c"
files = `ls #{filter}`
files = %x{ls #{filter}}
```

*   变量引用或常量引用。通过引用其名称来引用变量。根据作用域（参见 常量和变量的作用域），您可以通过引用其名称或使用包含常量的类或模块的名称以及作用域运算符 (`::`) 来限定名称来引用常量：

```ruby
barney # variable reference
APP_NAMR # constant reference
Math::PI # qualified constant reference
```

*   方法调用。调用方法的各种方式在 调用方法 中有描述。

### 运算符表达式

表达式可以使用运算符组合。Ruby 运算符按优先级顺序列在下表中。方法列中带有 ✓ 的运算符是作为方法实现的，并且可以被重载。

* * *

表 19. Ruby 运算符（从高到低优先级）

| 方法 | 运算符 | 描述 |
| --- | --- | --- |
| ✓ | `!` `~` `+` `-` | 非、按位取反、一元正号（一元正号的方法名为 `+@`） |
| ✓ | `**` | 求幂 |
| ✓ | `-` | 一元负号（方法名为 `-@`） |
| ✓ | `*` `/` `%` | 乘、除和取模 |
| ✓ | `+` `-` | 加和减 |
| ✓ | `>>` `<<` | 右移和左移（`<<` 也是追加运算符） |
| ✓ | `&` | “与”（对整数是按位与） |
| ✓ | `^` `\|` | 异或和按位或（对整数是按位或） |
| ✓ | `<=` `<` `>` `>=` | 比较运算符 |
| ✓ | `<=>` `==` `===` `!=` `=~` `!~` | 相等和模式匹配运算符 |
| | `&&` | 逻辑“与” |
| | `\|\|` | 逻辑“或” |
| | `..` `...` | 范围（包含和排除） |
| | `? :` | 三元 if-then-else |
| | `rescue` | 用作行尾修饰符时 |
| | `=` `%=` `/=` `-=` `+=` `\|=` `&=` `>>=` `<<=` `*=` `&&=` `\|\|=` `**=` `^=` | 赋值 |
| | `defined?` | 测试值是否在当前绑定中定义 |
| | `not` | 逻辑非 |
| | `or` `and` | 逻辑组合 |
| | `if` `unless` `while` `until` | 行尾的表达式修饰符 |
| | `{ }` | 块表达式 |
| | `do end` | 块表达式 |

* * *

### 关于赋值的更多信息

赋值运算符将一个或多个右值（r 代表“右”，因为右值倾向于出现在赋值的右侧）赋给一个或多个左值（“左”值）。赋值的含义取决于每个单独的左值。

如下所示，如果左值是变量或常量名，则该变量或常量接收对相应右值的引用。如果左侧的嵌套值与右侧的值匹配，Ruby 将处理它们：

```ruby
a = /regexp/
b, c, d = 1, "cat", [3, 4, 5]
e, (f, g), h = [6, [7, 8], 9]
```

如果左值是对象属性，则将在接收者中调用相应的属性设置方法，并将右值作为参数传递：

```ruby
class A
  attr_writer :value
end

obj = A.new
obj.value = "hello" # equivalent to obj.value=("hello")
```

如果左值是数组或字符串元素引用，Ruby 将在接收者中调用元素赋值运算符 (`[]=`)，并将方括号之间出现的任何索引后跟右值作为参数传递。下表对此进行了说明。

* * *

表 20. 元素赋值方法调用

| 元素引用 | 实际方法调用 |
| --- | --- |
| `var[] = "one"` | `var.[]=("one")` |
| `var[1] = "two"` | `var.[]=(1, "two")` |
| `var["a", /^cat/ ] = "three"` | `var.[]=("a", /^cat/, "three")` |

* * *

如果您正在编写一个接受可变数量索引的 `[]=` 方法，使用以下方式定义它可能更方便：

```ruby
def []=(*indices, value)
  # ...
end
```

赋值表达式的值是其右值。即使赋值给返回不同内容的属性方法，也是如此。

此外，赋值表达式可以有一个或多个左值和一个或多个右值。以下解释了 Ruby 如何处理不同参数组合的赋值：

*   如果任何右值以星号为前缀并实现了 `to_a`，则该右值将被 `to_a` 返回的元素替换，每个元素形成自己的右值。

*   如果赋值包含一个左值和多个右值，则右值将被转换为一个数组并赋给该左值。

*   如果赋值包含多个左值和一个右值，则右值将尽可能扩展为如第一个要点所述的右值数组。

*   连续的右值被赋给左值。此赋值实际上是并行发生的，因此（例如）`a,b=b,a` 会交换 `a` 和 `b` 中的值。

*   如果左值多于右值，多余的左值将被赋值为 `nil`。

*   如果右值多于左值，多余的右值将被忽略。

*   最多一个左值可以以星号为前缀。该左值最终将是一个数组，并将包含尽可能多的右值。如果星号左值的右侧有左值，这些左值将从尾随的右值中分配，任何剩余的右值将被分配给 splat 左值。

*   如果左值包含一个带括号的列表，则该列表被视为嵌套赋值语句，然后根据这些规则从相应的右值进行赋值。

有关并行赋值的示例，请参见 并行赋值。并行赋值的值是其右值数组。

### 右向赋值，或单模式匹配

*expression* => *pattern* *expression* in *pattern*




Ruby 的模式匹配支持一种单行形式，可有效地实现“向右”赋值，即现有值位于左侧，待赋值的变量位于右侧。请注意，右侧的分隔符可以省略：

| ​ | 3 => x |

| ​ | puts x |

| ​ |  |

| ​ | {​*a:* ​1, ​*b:* ​2} ​**in**​ {a:, b:} |

| ​ | puts a |

| ​ | puts b |

| ​ |  |

| ​ | {​*a:* ​1, ​*b:* ​2} ​**in**​ a:, ​*b:*​ |

| ​ | puts a |

| ​ | puts b |

*输出结果：*

| ​ | 3 |

| ​ | 1 |

| ​ | 2 |

| ​ | 1 |

| ​ | 2 |

这两种形式的区别在于，当模式与表达式不匹配时会发生什么。

`=>` 形式在成功匹配时返回 `nil`，如果无法匹配模式则抛出 `NoMatchingPatternKeyError`。`in` 形式在模式匹配时返回 `true`，不匹配时返回 `false`。在不匹配的情况下，本应被匹配的变量的行为是未定义的——如果匹配返回 `false`，你不能依赖这些值是已匹配、未匹配还是其他任何状态。

关于模式的精确语法，请参阅 ​*Case 模式匹配*​。模式的定义是相同的，我们将在那里更详细地讨论模式的语义。

### 块表达式

```
begin     body end
```

表达式可以在 `begin` 和 `end` 之间分组。块表达式的值是最后执行的表达式的值。

块表达式在异常处理中也扮演着角色（参见 ​*异常*​）。

### 布尔表达式

Ruby 预定义了值 `false` 和 `nil`。这两个值在布尔上下文中都被视为假。所有其他值都被视为真。常量 `true` 可用于需要显式“真”值的情况。

#### And, Or, Not

`and` 和 `&&` 运算符会对其第一个操作数求值。如果为假，表达式返回第一个操作数的值；否则，表达式返回第二个操作数的值：

```
expr1 && expr2
expr1 and expr2
```

`or` 和 `||` 运算符会对其第一个操作数求值。如果为真，表达式返回第一个操作数的值；否则，表达式返回第二个操作数的值：

```
expr1 || expr2
expr1 or expr2
```

`not` 和 `!` 运算符会对其操作数求值。如果为真，表达式返回 `false`。如果为假，表达式返回 `true`。

这些运算符的单词形式（`and`、`or` 和 `not`）的优先级低于相应的符号形式（`&&`、`||` 和 `!`）。详情请参见表 19，​*Ruby 运算符（从高到低优先级）*​。使用时，这些版本更多地用于控制流而非逻辑运算。

#### defined?

`defined?` 关键字在其参数（可以是任意表达式）未定义时返回 `nil`。否则，它返回该参数的描述。示例请参阅 ​*defined? 关键字*​。

#### 比较运算符

Ruby 定义了通用比较运算符 `<=>`。如果左操作数较小，此运算符应返回 `-1`；如果右操作数较小，返回 `1`；如果两个操作数相等，返回 `0`。尽管这些运算符具有直观的含义，但产生有意义的比较语义取决于实现它们的类。模块 `Comparable` 允许一个类使用 `<=>` 的定义来实现运算符 `==`、`<`、`<=`、`>` 和 `>=`，以及方法 `between?` 和 `clamp`。所有这些运算符都作为方法实现（参见表 3，​*常用比较运算符*​）。

按照惯例，该语言还使用标准方法 `eql?` 和 `equal?` 来测试相等性，使用方法 `=~` 来测试正则表达式匹配。运算符 `===` 用于 `case` 表达式中，如 ​*case 表达式*​ 中所述。

`==` 和 `=~` 都有否定形式 `!=` 和 `!~`。如果一个对象定义了这些方法，Ruby 将调用它们。否则，`a != b` 被映射为 `!(a == b)`，`a !~ b` 被映射为 `!(a =~ b)`。

#### 布尔表达式中的范围

```
if expr1 .. expr2
while expr1 .. expr2
```

在布尔表达式中使用的范围充当触发器：`..`（两个点）或 `...`（三个点）。它有两个状态——设置和未设置——初始状态为未设置。

1.  对于三个点形式的范围，如果触发器未设置且 `expr1` 为真，则触发器变为设置状态，并且触发器返回真。

2.  如果触发器已设置，它将返回真。但是，如果 `expr2` 不为真，触发器变为未设置状态。

3.  如果触发器未设置，它返回假。

第一步对于两个点形式的范围有所不同。如果触发器未设置且 `expr1` 为真，那么 Ruby 仅在 `expr2` 也不为真时才设置触发器。

以下代码说明了这种差异：

| ​ | a = (11..20).​**collect**​ { &#124;i&#124; (i % 4 == 0)..(i % 3 == 0) ? i : ​**nil**​ } |

| ​ | a ​*# => [nil, 12, nil, nil, nil, 16, 17, 18, nil, 20]*​ |

| ​ |  |

| ​ | a = (11..20).​**collect**​ { &#124;i&#124; (i % 4 == 0)...(i % 3 == 0) ? i : ​**nil**​ } |

| ​ | a ​*# => [nil, 12, 13, 14, 15, 16, 17, 18, nil, 20]*​ |

#### 布尔表达式中的正则表达式

如果 Ruby 是通过命令行中的 `-e` 参数调用的，并且仅在此情况下，布尔表达式中没有任何其他运算符的正则表达式会与变量 `$_` 的当前值（由 `gets` 或 `readline` 输入的最近一行）进行匹配：

| ​ | ​$ ​​**ruby**​​ ​​**-ne**​​ ​​*'print if /one/'*​​ ​​**testfile**​ |

| ​ | This is line one |

在常规代码中，隐式操作数和 `$_` 的使用已基本被淘汰，因此最好使用对变量的显式匹配。

### if 和 unless 表达式

```
if boolean-expression <then>     body <elsif boolean-expression then     body >^* < else     body > end
unless boolean-expression <then>     body <else     body > end
```

`then` 关键字将主体与条件分开，如果主体从新行开始则不需要。`if` 或 `unless` 表达式的值是执行的主体中最后计算的表达式的值。

#### if 和 unless 修饰符

```
expression if boolean-expression
expression unless boolean-expression
```

这仅在 `boolean-expression` 为真（对于 `if`）或假（对于 `unless`）时计算 `expression`。

### 三元运算符

```
boolean-expression ? expr1 : expr2
```

如果 `boolean-expression` 为真，这将返回 `expr1`，否则返回 `expr2`。

### case 表达式

Ruby 有两种形式的条件 `case` 表达式（以及另一种模式匹配的 `case` 表达式）。第一种允许评估一系列条件，执行与第一个为真的条件对应的代码：

```
case
when <boolean-expression>^+ <then>     body
when <boolean-expression>^+ <then>     body
            ...
<else     body >
end
```

第二种形式的 `case` 表达式在 `case` 关键字后接受一个目标表达式。它从第一个（左上角）比较开始搜索匹配，使用三等号运算符：`_comparison_ === _target_`（作为性能优化，字面字符串之间和数字之间的比较不使用 `===`）：

```
case target
when <comparison>^+ <then>     body
when <comparison>^+ <then>     body
            ...
<else     body >
end
```

比较可以是前面带有星号的数组引用，在这种情况下，它会在对每个元素执行测试之前扩展为该数组的元素。当比较返回真时，搜索停止，并执行与该比较关联的主体（不需要像 `break` 语句这样的东西）。然后 `case` 语句返回最后执行的表达式的值。如果没有比较匹配并且存在 `else` 子句，则将执行该子句的主体；否则，`case` 语句返回 `nil`。

`then` 关键字将 `when` 比较与主体分开，如果主体从新行开始则不需要。



### Case 模式匹配

`case expression in pattern body in pattern body else body end`

模式匹配是一种强大的构造，用于从复杂数据结构中提取值。

表达式是已存在的数据片段，通常具有嵌套的哈希和数组。`case` 语句会选择第一个模式与表达式匹配的分支，将模式中包含的任何变量赋值，执行与该分支关联的主体，然后退出 `case` 表达式。如果没有模式匹配，则执行 `else` 分支。如果没有模式匹配且不存在 `else` 分支，Ruby 会抛出 `NoMatchingPatternError`。

#### 定义模式

最简单的模式是一个 Ruby 对象。如果两个值是 `===`，则模式与表达式匹配。这对于定义 `===` 以进行扩展匹配的类（如 `Class` 和 `String`）很有用，尽管有时你也可能只是匹配一个普通的字面值。

即便如此，它可能在与数据结构匹配时更有用：

`[*pattern*, *pattern*, ...] [**variable*, *pattern*, *pattern*, ..., **variable*]`

数组模式在数组表达式的每个元素都匹配时匹配，因此 `[Integer, Integer]` 匹配 `[1, 2]`，但不匹配 `[1]`。但你可以使用星号字符作为通配符，在数组模式的开头或结尾匹配多个元素。如果在开头和结尾都使用星号，则称为查找模式：

```
case [1, 2, 3]
in [Integer, Integer, Integer]
  puts "all integers"
in [*, Integer, *]
  puts "contains an integer"
else
  puts "no integers"
end
```

如果模式不是查找模式，则可以省略 `in` 子句中数组模式周围的方括号。

`{*key*: *pattern*, *key*: *pattern*, ..., <**nil>^+}`

哈希模式的行为与数组模式不同。如果模式中的所有键都与目标表达式匹配，即使目标表达式中有额外的键，哈希模式也会匹配。在模式末尾附加 `**nil` 会改变此行为；然后只有当模式中的键是目标表达式中唯一的键时，模式才会匹配。

```
case {first_name: "Ron", last_name: "Lithgow"}
in {first_name: String}
  puts "this person has a first name"
else
  puts "this data does not have a first name"
end
```

*输出：*

```
this person has a first name
```

模式中哈希周围的花括号可以省略。

空哈希是一个例外。它只匹配其他空哈希。

`pattern | pattern`

管道字符（`|`）可用于指定多个可能匹配的替代模式。Ruby 将绑定到匹配的多个模式中的第一个。

#### 在模式中绑定变量

`pattern => variable`

在模式中的任何位置，你都可以通过将 `=> VAR_NAME` 附加到子模式来将子模式绑定到局部变量：

```
case [1, 2, 3]
in [Integer, Integer => middle, Integer]
  puts "all integers, the middle one is #{middle}"
in [*, Integer, *]
  puts "contains an integer"
else
  puts "no integers"
end
```

*输出：*

```
all integers, the middle one is 2
```

有一些快捷方式。如果你不需要对模式中带有局部变量的部分进行模式匹配，你可以只使用变量名而不使用哈希箭头：

```
case [1, 2, 3]
in [Integer, middle, Integer]
  puts "The middle one is #{middle}"
in [*, Integer, *]
  puts "contains an integer"
else
  puts "no integers"
end
```

*输出：*

```
The middle one is 2
```

在哈希中，你可以通过只包含键来将变量绑定到与哈希键同名的变量：

```
case {first_name: "Ron", last_name: "Lithgow"}
in {first_name:}
  puts "this person's name is #{first_name}"
else
  puts "this data does not have a first name"
end
```

*输出：*

```
this person's name is Ron
```

数组或哈希的星号部分可以通过将变量名放在星号后面来绑定到局部变量，例如 `[Integer, Integer, *rest]`。

这有一个限制。如果你使用 `|` 字符来匹配多个模式，你不能在任何多个模式内绑定变量。这是模式匹配解析器的限制。

如果你想重用现有变量（局部、全局、表达式或实例）作为模式的一部分，或者你想在模式开头设置一个变量并在模式后面使用它，变量名或表达式前面的 `^`（脱字符）表示“使用此变量的现有值。”

```
count = 2

case [1, 2, 3]
in [Integer, ^count, last]
  puts "The middle one 2, the last one is #{last}"
in [*, Integer, *]
  puts "contains an integer"
else
  puts "no integers"
end
```

*输出：*

```
The middle one 2, the last one is 3
```

```
case [1, 2, 2]
in [*, value, ^value]
  puts "This has a pair of the same value, #{value}"
else
  puts "no pairs"
end
```

*输出：*

```
This has a pair of the same value, 2
```

#### 模式中的守卫子句

`pattern if boolean_expression`

你可以通过在模式后面放置守卫子句来限制模式的匹配能力。只有当模式与目标表达式匹配且守卫子句中的布尔表达式为真时，匹配才会发生。守卫子句可以使用模式中绑定的值。

### 循环

`while boolean-expression <do> body end`

只要 `boolean-expression` 为真，这就会执行主体零次或多次。

`until boolean-expression <do> body end`

只要 `boolean-expression` 为假，这就会执行主体零次或多次。

在这两种形式中，`do` 将 `boolean-expression` 与主体分开，当主体从新行开始时可以省略：

`for <name>^+ in expression <do> body end`

`for` 循环的执行方式类似于以下 `each` 循环，但 `for` 循环主体中定义的局部变量在循环外可用，而在迭代器块内定义的则不可用。

`expression.each do | <name>^+ | body end`

`loop` 迭代其关联的块，不是语言构造——它是 `Kernel` 模块中的一个方法。

```
loop do
  print "Input: "
  break unless line = gets
  process(line)
end
```

#### while 和 until 修饰符

`expression while boolean-expression`
`expression until boolean-expression`

如果 `expression` 不是 `begin/end` 块，那么当 `boolean-expression` 为真（对于 `while`）或假（对于 `until`）时，它会执行 `expression` 零次或多次。

如果 `expression` 是 `begin/end` 块，则该块将始终至少执行一次。

### break、redo 和 next

`break`、`redo` 和 `next` 改变了通过 `while`、`until`、`for` 或迭代器控制循环的正常流程。

`break` 关键字终止紧邻的封闭循环——控制权恢复到块后面的语句。`redo` 从循环的开头重复循环，但不重新评估条件或获取下一个元素（在迭代器中）。`next` 关键字跳到循环的末尾，有效地开始下一次迭代。




`break` 和 `next` 可以选择性地接受一个或多个参数。如果在代码块内使用，给定的参数将作为 `yield` 的返回值。如果在 `while`、`until` 或 `for` 循环内使用，传递给 `break` 的值将作为该语句的返回值。如果从未调用 `break` 或调用时未提供值，则循环返回 `nil`。

```ruby
match = for line in ARGF.readlines
  next if line =~ /^#/
  break line if line =~ /ruby/
end
```

版权所有 © 2024, The Pragmatic Bookshelf.

# 第 25 章

语言参考：对象与类

在语言参考的第二章中，我们将介绍 Ruby 对象和类的语法。

## 方法定义

```ruby
def defname (param)
  body
end

def defname (param) = expression

defname ← methodname | expr.methodname
```

`defname` 包含方法的名称，以及一个可选的表达式，用于定义该方法有效的上下文。这里最常见的表达式是 `self`，例如 `def self.method_name`，但该表达式可以是任何 Ruby 对象。

`methodname` 要么是一个可重定义的运算符（参见表 19，*Ruby 运算符（从高到低优先级）*），要么是一个名称。如果 `methodname` 是一个名称，它以字母或下划线开头，后面可选地跟有大写和小写字母、下划线和数字。方法可以以大写字母开头，但这通常只用于 `Kernel` 中的转换方法。`methodname` 可以选择性地以问号（`?`）、感叹号（`!`）或等号（`=`）结尾。问号和感叹号只是名称的一部分。等号也是名称的一部分，但它还表示该方法可以用作左值（参见 *写入属性* 中关于可写属性的描述）。

大多数方法写在多行中，这种情况下方法以匹配的 `end` 关键字结束。

单表达式方法可以写成方法名后跟可选的参数列表，然后是一个空格，接着是一个 `=`，最后是单表达式的方法体。注意等号前的空格很重要，用于区分以 `=` 结尾的方法名。因为这种形式的方法不需要匹配的 `end`，有时被称为“无尽方法”。

创建方法的语句会将方法名作为符号返回。这对于与接受符号（期望它是方法名）的 Ruby 方法交互很有用（例如，访问控制方法，如 `private def foo = 1 + 1`）。

在类或模块定义内部，方法名前没有表达式的方法定义会创建一个实例方法。在类中定义的实例方法只能通过向定义它的类的实例或其子类的实例发送其名称来调用。在模块中定义的实例方法可以通过向已在其祖先列表中包含或前置该模块的类的实例发送其名称来调用。

在类或模块定义外部，方法名前没有表达式的定义会作为私有实例方法添加到 `Object` 类中。它可以在任何上下文中被调用，无需显式接收者。

方法名前有表达式（形式为 `expr.methodname`）的定义会创建一个与表达式值所对应的对象关联的方法；该方法只能通过将表达式引用的对象作为接收者来调用。这种定义风格创建的是单对象或单例方法。你最常在类或模块定义内部看到它，其中 `expr` 要么是 `self`，要么是类/模块的名称。这实际上创建了一个类方法或模块方法（与实例方法相对）。

```ruby
class MyClass
  def MyClass.method # 定义
  end
end

MyClass.method # 调用

obj = Object.new

def obj.method # 定义
end

obj.method # 调用

def (1.class).fred # 接收者可以是一个表达式
end

Integer.fred # 调用
```

方法定义不能包含类或模块定义。它们可以包含嵌套的实例或单例方法定义。内部方法在外部方法执行时被定义。内部方法在嵌套方法的上下文中不充当闭包——它是自包含的。

```ruby
def toggle
  def toggle
    "subsequent times"
  end
  "first time"
end

toggle # => "first time"
toggle # => "subsequent times"
toggle # => "subsequent times"
```

方法体的作用类似于 `begin`/`end` 块，因为它可以包含异常处理语句（`rescue`、`else` 和 `ensure`）。

### 方法参数

方法定义可以列出零个或多个位置参数、零个或多个关键字参数、一个可选的星号参数、一个可选的双星号参数和一个可选的块参数。参数之间用逗号分隔，参数列表可以（并且通常是）用括号括起来。如 *通过参数传递* 中所述，参数列表可以被一个或多个转发标记替换。在讨论方法定义时，方法的元素称为参数；在讨论调用方法时，则称为实参。

位置参数是一个局部变量名，后面可选地跟一个等号和一个定义默认值的表达式。该表达式在方法被调用时求值。如果有多个带默认表达式的参数，表达式从左到右求值。表达式可以引用参数列表中位于其前面的参数。

```ruby
def options(a = 99, b = a + 1)
  [a, b]
end
options # => [99, 100]
options(1) # => [1, 2]
options(2, 4) # => [2, 4]
```

没有默认值的参数可以出现在有默认值的参数之后。当调用此类方法时，只有当传递给方法调用的实参数量少于参数总数时，Ruby 才会使用默认值。

```ruby
def mixed(a, b = 50, c = b + 10, d)
  [a, b, c, d]
end
mixed(1, 2) # => [1, 50, 60, 2]
mixed(1, 2, 3) # => [1, 2, 12, 3]
mixed(1, 2, 3, 4) # => [1, 2, 3, 4]
```

与并行赋值一样，其中一个参数可以以星号开头。如果方法调用指定了超过常规参数数量的任何实参，所有这些额外的实参都将被收集到这个新创建的数组中。

```ruby
def varargs(a, *b)
  [a, b]
end
varargs(1) # => [1, []]
varargs(1, 2) # => [1, [2]]
varargs(1, 2, 3) # => [1, [2, 3]]
```

此参数不必是参数列表中的最后一个。有关如何将值分配给此参数，请参阅并行赋值的描述。

```ruby
def splat(first, *middle, last)
  [first, middle, last]
end
splat(1, 2) # => [1, [], 2]
splat(1, 2, 3) # => [1, [2], 3]
splat(1, 2, 3, 4) # => [1, [2, 3], 4]
```

如果数组参数跟在带默认值的参数之后，参数将首先用于覆盖默认值。剩余的参数将用于填充数组。

```ruby
def mixed(a, b = 99, *c)
  [a, b, c]
end
mixed(1) # => [1, 99, []]
```




#### 关键字参数

Ruby 方法可以使用 `<名称>: <默认值>` 的语法来声明关键字参数。这些参数必须位于参数列表中任何位置参数之后。默认值是可选的，如果省略默认值，你只需输入 `<名称>:` 即可。

[reference/kwargs.rb](http://media.pragprog.com/titles/ruby5/code/reference/kwargs.rb)

```ruby
def header(name, level:, upper: false)
  name = name.upcase if upper
  "<h#{level}>#{name}</h#{level}>"
end

header("Introduction", level: 1) # => "<h1>Introduction</h1>"
header("Getting started", level: 2) # => "<h2>Getting started</h2>"
header("Conclusion", upper: true, level: 1) # => "<h1>CONCLUSION</h1>"
```

调用带有关键字参数的方法时，关键字参数在调用时的顺序不必与方法定义中的顺序相同。如果你调用一个具有关键字参数的方法，必须为每个没有默认值的关键字提供值。如果某个关键字有默认值而你未提供值，则会使用默认值。

如果你传递了未定义为参数的关键字参数，除非你同时定义了双星号参数 `**<参数名>`，否则会引发错误。双星号参数将被定义为一个哈希，包含传递给方法的所有未声明的关键字参数。

[reference/kwargs_2.rb](http://media.pragprog.com/titles/ruby5/code/reference/kwargs_2.rb)

```ruby
def header(name, level: 1, upper: false, **attrs)
  name = name.upcase if upper
  attr_string = attrs.map { |k, v| %(#{k}="#{v}") }.join(" ")
  "<h#{level} #{attr_string}>#{name}</h#{level}>"
end

puts header("TOC", class: "nav", level: 2, id: 123)
```

输出：

```
<h2 class="nav" id="123">TOC</h2>
```

#### 块参数

可选的块参数必须是参数列表中的最后一个。每当方法被调用时，Ruby 会检查是否存在关联的块。如果存在块，它会被转换为 `Proc` 类的对象并赋值给块参数。如果不存在块，则该参数被设置为 `nil`。

```ruby
def example(&block)
  p block
end

example
example { "a block" }
```

输出：

```
nil
#<Proc:0x0000000104ee8180 prog.rb:6>
```

#### 传递参数

在 Ruby 中，我们经常希望将一个方法的所有参数作为参数传递给另一个方法。因为 Ruby 方法可以接受三种不同类型的参数，简单的传递可能会显得有些繁琐：

```ruby
def outer(*args, **kwargs, &block)
  other(*args, **kwargs, &block)
end
```

如果你实际上没有在方法中使用这些参数，Ruby 提供了一些快捷方式。对于所有三种类型，你可以通过使用星号、双星号或 `&` 符号（不带变量名）来传递该特定类型的参数：

```ruby
def outer(*)
  other(*)
end

def outer(**)
  other(**)
end

def outer(&)
  other(&)
end
```

这些星号不能直接赋值给变量，但可以在其他可能使用星号的赋值中使用。所以你不能写 `x = *`，但可以写 `x = [*]`。

如果你要传递多种类型的变量，可以使用 `...`（三个点）将它们全部转发。

```ruby
def outer(...)
  other(...)
end
```

你甚至可以在转发快捷方式之前包含前导的位置参数：

```ruby
def outer(first, ...)
  other(first, ...)
end
```

### 取消方法定义

关键字 `undef` 允许你取消一个方法的定义。

`undef 名称 | 符号 ...`

被取消定义的方法仍然存在；它只是被标记为未定义。如果你在子类中取消定义一个方法，然后在该子类的实例上调用该方法，Ruby 会立即引发 `NoMethodError`，并且不会在子类的父类中查找该方法。

## 调用方法

`<接收者.>名称 < 参数 > < {块} >`
`<接收者::>名称 < 参数 > < {块} >`
`参数` ← ( `<参数>`^* <, 哈希列表> <*数组> <&一个过程> )
`块` ← { `块体` } 或 do `块体` end

调用方法时，如果表达式本身没有歧义，可以省略参数周围的括号。因此，单独一行 `foo 3, 4` 是一个合法的对 `foo` 的调用，传递两个参数。通常，歧义发生在参数中包含方法调用时。如果你同时有 `foo` 和 `bar` 两个方法，那么 `foo 3, bar 4, 5` 会引发错误，因为解析器会尝试将 `bar 4` 解析为 `foo` 的第二个参数。完全括号化为 `foo(3, bar(4, 5))` 是首选，但 `foo 3, (bar 4, 5)` 也是合法的。

位置参数被分配给方法的匹配参数。在这些参数之后，可以是一个 `_ 键 _: _ 值 _` 对的列表，它们对应于方法的关键字参数。

任何参数都可以以星号为前缀。如果带星号的参数响应 `to_a` 方法，则会调用该方法，生成的数组将被内联展开，为方法调用提供参数。如果带星号的参数不响应 `to_a`，则该参数将原样传递。

```ruby
def regular(a, b, *c)
  "a = #{a}, b = #{b}, c = #{c}"
end

regular 1, 2, 3, 4 # => a = 1, b = 2, c = [3, 4]
regular(1, 2, 3, 4) # => a = 1, b = 2, c = [3, 4]
regular(1, *2, *3, 4) # => a = 1, b = 2, c = [3, 4]
regular(1, *[2, 3, 4]) # => a = 1, b = 2, c = [3, 4]
regular(1, *[2, 3], 4) # => a = 1, b = 2, c = [3, 4]
regular(1, *[2, 3], *4) # => a = 1, b = 2, c = [3, 4]
regular(*[], 1, *[], *[2, 3], *[], 4) # => a = 1, b = 2, c = [3, 4]
```

当调用一个定义了关键字参数的方法时，Ruby 会将传递的哈希中的键与每个参数匹配，找到匹配时分配值。

```ruby
def keywords(a, b: 2, c: 3)
  "a = #{a}, b = #{b}, c = #{c}"
end

keywords(99) # => a = 99, b = 2, c = 3
keywords(99, c: 98) # => a = 99, b = 2, c = 98

args = {b: 22, c: 33}
keywords(99, **args) # => "a = 99, b = 22, c = 33"
keywords(99, **args, b: "override") # => "a = 99, b = override, c = 33"
```

如果传递的哈希包含任何未定义为参数的键，除非方法也声明了双星号参数，否则 Ruby 会引发运行时错误。在这种情况下，双星号参数将接收传递的哈希中多余的键值对。如果传递的哈希缺少定义为必需参数（没有默认值）的键，Ruby 会引发运行时错误。

```ruby
def keywords1(a, b: 2, c: 3)
  "a = #{a}, b = #{b}, c = #{c}"
end

keywords1(99, d: 22, e: 33)
```

输出：

```
from prog.rb:5:in `<main>'
prog.rb:1:in `keywords1': unknown keywords: :d, :e (ArgumentError)
```

```ruby
def keywords2(a, b: 2, c: 3, **rest)
  "a = #{a}, b = #{b}, c = #{c}, rest = #{rest}"
end
```




任何参数都可以用两个星号（双星号）作为前缀。这类参数会被视为哈希值，如果参数本身不是哈希，则会使用 `to_hash` 进行转换，其键值对将作为额外的关键字参数添加到方法调用中。

```ruby
def regular(a, b)
  "a = #{a}, b = #{b}"
end

regular(99, a: 1, b: 2) # => a = 99, b = {:a=>1, :b=>2}

others = { c: 3, d: 4 }
regular(99, a: 1, b: 2, **others) # => a = 99, b = {:a=>1, :b=>2,
# .. :c=>3, :d=>4}
regular(99, **others, a: 1, b: 2) # => a = 99, b = {:c=>3, :d=>4,
# .. :a=>1, :b=>2}

rest = { e: 5 }

regular(99, **others, a: 1, b: 2) # => a = 99, b = {:c=>3, :d=>4,
# .. :a=>1, :b=>2}
regular(99, **others, a: 1, b: 2, **rest) # => a = 99, b = {:c=>3, :d=>4,
# .. :a=>1, :b=>2, :e=>5}
```

与哈希字面量类似，如果一个已存在的局部变量与关键字参数同名，你可以不带值地传递该参数，系统会自动查找并使用该局部变量的值：

```ruby
x = 10
y = 5
foo(x:, y:)
```

一个代码块可以通过字面量代码块（必须与方法调用的最后一行在同一源代码行上）或一个包含对 lambda、`Proc` 或 `Method` 对象引用的参数（以 `&` 字符为前缀）与方法调用关联。如果以 `&` 为前缀的对象响应 `to_proc`，则会调用 `to_proc`，并将生成的 proc 传递给该方法。

```ruby
def some_method
  yield
end

some_method { }
some_method do
end

a_proc = lambda { 99 }
some_method(&a_proc)
```

Ruby 提供了 `Kernel#block_given?` 方法，该方法始终可用，它反映了与调用关联的代码块是否可用，无论是否存在代码块参数。如果在方法调用时未指定代码块，则显式的代码块参数将被设置为 `nil`。

```ruby
def other_method(&block)
  puts "block_given = #{block_given?}, block = #{block.inspect}"
end

other_method { }
other_method
```

输出：

```
block_given = true, block = #<Proc:0x00000001043d9280 prog.rb:4>
block_given = false, block = nil
```

方法通过使用 `receiver.method` 语法将方法名传递给接收者来调用。如果未指定接收者，则假定为 `self`。接收者首先在其自身类中查找方法定义，然后在其祖先类中依次查找。包含模块的实例方法就像它们位于包含它们的类的匿名超类中一样。如果未找到该方法，Ruby 会在接收者中调用 `method_missing`。`method_missing` 中定义的默认行为是报告错误并终止程序。

在方法调用中显式指定接收者时，可以使用句点（`.`）或更少见的两个冒号（`::`）将其与方法名分隔开。这两种形式的唯一区别在于方法名是否以大写字母开头。在这种情况下，除非方法调用在括号之间有参数列表，否则 Ruby 会假定 `receiver::Thing` 是尝试访问接收者中名为 `Thing` 的常量。使用 `::` 表示方法调用已被软性弃用，因为它可能与常量访问混淆。

```ruby
Foo.Bar() # 方法调用
Foo.Bar # 方法调用
Foo::Bar() # 方法调用
Foo::Bar # 常量访问
```

### 安全导航

Ruby 定义了安全导航运算符 `&.`，如 `receiver&.method`。如果接收者为 `nil`，则不会调用该方法，整个表达式返回 `nil`。如果接收者不为 `nil`，则表达式正常执行。因此，安全导航大致等同于 `receiver.nil? ? nil : receiver.method`，或者更简洁地写为 `receiver.nil? && receiver.method`。

安全导航运算符仅适用于单个方法调用，如果你想安全地链式调用多个方法，每个方法都需要使用安全导航运算符。

```ruby
post&.writer&.address&.country
```

你有时可能会看到这被称为“孤独”运算符，因为 Matz 说他认为 `&.` 看起来像“一个人坐在地板上看着一个点……独自一人。”

### 返回值

方法的返回值是最后执行的表达式的值。以下示例中的方法返回其包含的 `if` 语句的值，而该 `if` 语句返回其某个分支的值：

```ruby
def odd_or_even(val)
  if val.odd?
    "odd"
  else
    "even"
  end
end

odd_or_even(26) # => "even"
odd_or_even(27) # => "odd"
```

`return` 表达式会立即退出方法，并返回传递给 `return` 的表达式的值：

```
return <expr>
```

`return` 表达式的值取决于其参数。如果 `return` 不带参数调用，其值为 `nil`。如果带一个参数调用，其值为该参数的值。如果带多个参数调用，其值为所有参数组成的数组。

`return` 表达式可以在顶层、方法调用之外使用，在这种情况下，它会停止当前正在加载的文件的执行。如果加载来自 `require` 语句，则调用 `require` 的文件将继续加载。

### super

```
super <(param *array)> <block>
```

在方法体内，调用 `super` 就像调用原始方法，只是对方法体的查找从原始方法的下一步开始。在没有包含模块的继承层次结构中，这意味着查找将从父类开始。使用 `super` 可以让你访问父类中的同名方法。

如果混入了模块，查找仍然从原始方法的下一步开始，因此通过 `include` 添加的模块中定义的方法将被 `super` 调用找到。类似地，如果 `super` 从已 prepend 到原始类的方法中调用，那么 `super` 将从其下一步，即原始类中开始查找。

`super` 的参数有点特殊。如果 `super` 带参数调用，那么这些参数将传递给调用链中的下一个方法。这允许你在原始方法与父方法具有不同参数列表时指定不同的参数集。如果未向 `super` 传递参数，则原始方法的参数将被传递。

这是 Ruby 中唯一一个不带括号的方法调用与带空括号的方法调用行为不同的功能。调用 `super()`（带空括号）会显式地向查找路径中的下一个方法传递一个空的参数列表，而不带参数或括号调用 `super` 则会传递原始方法的参数列表。

### 运算符方法

```
expr operator
operator expr
expr1 operator expr2
```

如果运算符表达式中的运算符被标记为“方法”（参见表 19，Ruby 运算符（从高到低优先级）），那么该运算符可以像方法一样对待，Ruby 将执行该运算符表达式，就好像它是这样写的：

```
(expr1).operator() 或 (expr1).operator(expr2)
```




你可以在自己的代码中使用点语法来调用运算符，例如：`1.+(2)` 是完全合法的 Ruby 代码。使用点语法可以让你使用其他 Ruby 特有的方法调用特性，例如安全导航运算符 `1&.+(2)`，以及链式方法调用。未被标记为方法的运算符不能以这种方式调用。

### 属性赋值

`receiver.attrname = rvalue`

当 `receiver.attrname` 形式作为左值出现在赋值语句中时，Ruby 会在接收者上调用名为 `attrname=` 的方法，并将 `rvalue` 作为单个参数传递。此赋值返回的值始终是 `rvalue`——方法的返回值会被丢弃。如果你想访问返回值（在极少数情况下它不是 `rvalue`），请向该方法发送显式消息。

[object_ref/attribute.rb](http://media.pragprog.com/titles/ruby5/code/object_ref/attribute.rb)

```ruby
class Demo
  attr_reader :attr

  def attr=(val)
    @attr = val
    "return value"
  end
end

d = Demo.new

# In all these cases, @attr is set to 99
d.attr = 99 # => 99
d.attr=(99) # => 99
d.send(:attr=, 99) # => "return value"
```

### 元素引用运算符

`receiver[<expr>^+]`
`receiver[<expr>^+] = rvalue`

当用作右值时，元素引用会调用接收者上的 `[]` 方法，并将方括号之间的表达式作为参数传递。

当用作左值时，元素引用会调用接收者上的 `[]=` 方法，并将方括号之间的表达式作为参数传递，后跟被赋值的 `rvalue`。在最常见的情况下，例如在数组中，表达式 `foo[3] = 5` 等同于 `foo.[]=(3, 5)`。但如果类允许，方括号内的逗号分隔表达式会传递给方法，因此数组切片访问 `foo[3, 2] = 5` 等同于 `foo.[]=(3, 2, 5)`。接收类决定如何处理这些参数，甚至是否接受它们（例如，向数组传递额外参数，如 `foo.[]=(3, 2, 4, 5).` 会引发 `ArgumentError`）。

## 别名

`alias new_name old_name`

这会创建一个新名称，该名称引用现有的方法、运算符、全局变量或正则表达式反向引用（`$&`、`$“`、`$'` 和 `$+`）。局部变量、实例变量、类变量和常量不能被别名化。`alias` 的参数可以是名称或符号。

[object_ref/alias_1.rb](http://media.pragprog.com/titles/ruby5/code/object_ref/alias_1.rb)

```ruby
class Integer
  alias plus +
end
1.plus(3) # => 4

alias $prematch $`
"string" =~ /i/ # => 3
$prematch # => "str"

alias :cmd `:
cmd "date" # => "Thu Nov 2 17:16:30 CDT 2023\n"
```

当方法被别名化时，新名称引用的是原始方法体的副本。如果原始方法随后被重新定义，别名化的名称仍将调用原始实现。

[object_ref/alias_2.rb](http://media.pragprog.com/titles/ruby5/code/object_ref/alias_2.rb)

```ruby
def meth
  "original method"
end

alias original meth

def meth
  "#{original} is now new and improved"
end

original # => "original method"

meth # => "original method is now new and improved"
```

请注意，新版本可以调用旧版本。

你也可以在模块或类内部使用 `Module.alias_method(new_name, old_name)` 方法进行别名化，其行为与 `alias` 相同，但它是作为方法而非关键字使用的。

## 定义类

```ruby
class <scope::> classname << superexpr>
    body
end

class << obj
    body
end
```

Ruby 类定义通过执行 `body` 中的代码来创建或扩展 `Class` 类的对象。在第一种形式中，创建或扩展一个命名类。生成的 `Class` 对象被赋值给名为 `classname` 的常量（继续阅读以了解作用域规则）。此名称应以大写字母开头。在第二种形式中，一个匿名（单例）类与特定对象关联。

如果存在，`superexpr` 应是一个表达式，其求值结果为一个 `Class` 对象，该对象将成为正在定义的类的超类。如果省略，超类默认为 `Object` 类。

在 `body` 内部，大多数 Ruby 表达式在定义被读取时执行。少数例外情况：

*   方法定义将在类对象中的表中注册这些方法。

*   嵌套的类和模块定义将存储在类内的常量中，而不是作为全局常量。这些嵌套的类和模块可以从定义类的外部使用 `::` 限定其名称来访问：

```ruby
module NameSpace
  class Example
    CONST = 123
  end
end

obj = NameSpace::Example.new

a = NameSpace::Example::CONST
```

*   使用模块作为参数调用 `Module#include` 方法会将这些模块添加为正在定义的类的匿名超类。

类定义中的 `classname` 可以使用作用域运算符（`::`）前缀现有类或模块的名称。此语法将新定义插入到前缀模块和/或类的命名空间中，但不会在这些外部类的作用域中解释定义。带有前导作用域运算符的 `classname` 将该类或模块置于顶层作用域中。

在以下示例中，类 `C` 被插入到模块 `A` 的命名空间中，但不会在 `A` 的上下文中解释。因此，对 `CONST` 的引用解析为该名称的顶层常量，而不是 `A` 的版本。我们还必须完全限定单例方法的名称，因为 `C` 本身在 `A::C` 的上下文中不是一个已知的常量。

```ruby
CONST = "outer"

module A
  CONST = "inner" # This is A::CONST
end

module A
  class B
    def self.get_const
      CONST
    end
  end
end

A::B.get_const # => "inner"

class A::C
  def self.get_const
    CONST
  end
end

A::C.get_const # => "outer"
```

请记住，类定义是可执行代码。类定义中使用的许多指令（如 `attr` 和 `include`）实际上是 `Module` 类的私有实例方法。类定义的值是最后执行的语句的值。

第 22 章，*Ruby 对象模型与元编程*，更详细地描述了 `Class` 对象如何与环境的其余部分交互，以及 `class << obj` 语法如何工作。

### 从类创建对象

`obj = classexpr.new <( args )>`

`Class` 类定义了实例方法 `new`，该方法创建其接收者（`classexpr`）类的实例。这是通过调用 `classexpr.allocate` 方法完成的。你可以覆盖 `allocate` 方法，但你的实现必须返回正确类的对象。然后 `new` 方法在新创建的对象上调用 `initialize`，并将最初传递给 `new` 的任何参数传递给它。



你可以在自己的类中重写 `new`，不过我们不建议在没有充分理由的情况下这样做。如果你希望重写的 `new` 具有相同的实例创建行为，通常需要在 `new` 的重写中调用 `super`。如果出于某种原因需要手动执行此行为，可以在 `new` 方法内显式调用 `Class.allocate` 方法，然后对结果调用 `initialize`。

与其他任何方法一样，`initialize` 如果希望确保父类已被正确初始化，就应该调用 `super`。当父类是 `Object` 时则无需如此，因为 `Object` 类不进行任何特定于实例的初始化。

### 类属性声明

类属性声明并非 Ruby 语法的一部分；它们只是 `Module` 类中定义的方法，用于自动生成访问器方法。

```
class name
    attr attribute <, writable>
    attr_reader <attribute>^+
    attr_writer <attribute>^+
    attr_accessor <attribute>^+
end
```

所有这些方法都返回一个已定义符号的数组，因此你可以对它们应用访问控制，例如 `private attr_accessor :attribute, :other_attribute`。

## 定义模块

```
module name
    body
end
```

模块是行为的集合，这些行为被组合在一起。这种组合可以用于将所有行为作为一个单元包含到另一个模块或类中，也可以用于命名空间。与类类似，模块主体在定义时执行，生成的 `Module` 对象存储在一个常量中。模块可以包含类方法和实例方法，并且可以定义常量和类变量。（模块也可以引用实例变量，但这取决于模块是否被添加到类中；请参阅下一节。）

与类一样，模块自身的方法（称为模块方法）使用 `Module` 对象作为接收者来调用，常量则使用 `::` 作用域解析运算符来访问。模块定义中的名称可以选择性地以封闭类和/或模块的名称为前缀。

```
CONST = "outer"

module Mod
  CONST = 1

  def self.method1 # 模块方法
    CONST + 1
  end
end

module Mod::Inner
  def self.method2
    CONST + " scope"
  end
end

Mod::CONST # => 1
Mod.method1 # => 2
Mod::Inner::method2 # => "outer scope"
```

### Mixins：包含模块

```
class|module name
    include expr
end
```

模块可以使用 `include` 方法包含在另一个模块或类的定义中。包含 `include` 的模块或类定义可以访问其包含模块的常量、类变量和实例方法。

如果模块包含在类定义中，该模块的常量、类变量和实例方法将变得可用，就好像该模块是该类的另一个超类一样。该类的对象将响应发送给模块实例方法的消息。对类中未定义的方法的调用将传递给混入该类的模块，然后再传递给任何父类。模块可以定义 `initialize` 方法，当创建混入该模块的类的对象时，如果该类未定义自己的 `initialize` 方法，或者该类的 `initialize` 方法调用了 `super`，则该方法将被调用。

模块也可以在顶层包含，此时模块的常量、类变量和实例方法将在顶层可用。

```
class|module name
    prepend expr
end
```

`prepend` 方法的行为类似于 `include`，不同之处在于被前置的模块的方法被放置在查找链中，位于封闭类或模块的方法之前。

```
class|module name
    extend expr
end
```

`extend` 方法将模块的方法直接添加到 `self` 的单例类中。在典型用法中，`extend` 位于类的顶层，因此新方法充当封闭类或模块的类方法或模块方法。但 `foo.extend Module` 也有效，并将模块的方法添加到 `foo` 的单例类中。

### 模块函数

在模块中定义的实例方法可以使用 `include` 混入到类中。但如果你想直接调用模块中的实例方法呢？

```
module Math
  def sin(x)
    #
  end
end

include Math # 访问 Math.sin 的唯一方式
sin(1)
```

`module_function` 方法通过获取模块实例方法并将其定义复制到相应的模块方法中来解决此问题：

```
module Math
  def sin(x)
    #
  end
  module_function :sin
end

Math.sin(1)
include Math
sin(1)
```

实例方法和模块方法是两个不同的方法：方法定义是通过 `module_function` 复制的，而不是别名。

你也可以在没有参数的情况下使用 `module_function`，此时所有后续方法都将成为模块方法。

## 访问控制

```
private <symbol>^*
protected <symbol>^*
public <symbol>^*
```

Ruby 为模块和类的常量及方法定义了三个级别的访问保护：

*   公开（Public）— 任何人都可以访问。

*   受保护（Protected）— 只能由定义类及其子类的对象调用。

*   私有（Private）— 只能以 `self` 作为接收者调用，包括隐式和显式使用 `self`。因此，私有方法可以在定义类中以及该类的后代和祖先中调用，但只能在同一个对象内。（有关示例，请参阅指定访问控制。）

这些级别通过 `public`、`protected` 和 `private` 方法调用，这些方法在 `Module` 类中定义。每个访问控制函数可以以三种不同的方式使用：

*   如果不带参数使用，这三个函数将设置后续定义方法的默认访问控制。

*   如果方法调用带有参数，如 `private :secret_method, :other_method`，则这些函数将设置参数中指定的方法和常量的访问控制。

*   由于 `def` 返回方法名作为符号，因此这些函数可用于修饰方法声明，例如 `private def foo = 1 + 1`。

访问控制在方法被调用时强制执行。

## 代码块、闭包和 Proc 对象

代码块是一组位于花括号或 `do/end` 对内的 Ruby 语句和表达式。块可以以竖线之间的参数列表开始。代码块只能出现在方法调用之后。块的开始（花括号或 `do`）必须与调用的结束位于同一逻辑源代码行：

```
invocation do | a1, a2, ... | end
invocation { | a1, a2, ... | }
```

花括号具有高优先级；`do` 具有低优先级。如果方法调用带有未包含在括号中的参数，块的花括号形式将绑定到最后一个参数，而不是整个调用。`do` 形式将绑定到整个调用。

在被调用方法的主体内，可以使用 `yield` 关键字调用代码块。传递给 `yield` 的参数将被分配给块中的参数。`yield` 的返回值是块中计算的最后一个表达式的值，或传递给块中执行的 `next` 语句的值。

块是一个闭包；它记住其定义时的上下文，并在每次调用时使用该上下文。上下文包括 `self` 的值、常量、类变量、局部变量以及任何捕获的块：

```
class BlockExample
  CONST = 0
  @@a = 3

  def return_closure
    a = 1
    @a = 2
```



此处，`return_closure` 方法返回一个 lambda，该 lambda 封装了对局部变量 `a`、实例变量 `@a`、类变量 `@@a` 和常量 `CONST` 的访问。我们在包含这些值的对象作用域之外调用该代码块，但它们仍然通过闭包可用。如果我们调用该对象来更改某些值，通过闭包访问的值也会随之改变。

### 代码块参数

代码块参数列表与方法参数列表类似：

*   你可以指定默认值。
*   你可以指定可变（星号）参数。
*   你可以指定关键字参数。
*   你可以指定双星号参数。
*   最后一个参数可以用 `&` 前缀，这样它会收集在调用原始代码块时传递的任何代码块。
*   代码块局部变量在参数列表中用分号声明。
*   你不能使用这些匿名转发语法：`*`、`**`、`&` 或 `...`（三个点）。

在代码块内部，你可以避免为位置参数命名，而是使用 `_1`、`_2` 等按其数字位置引用它们。

```ruby
[1, 2, 3].map { _1.sqrt }
```

同时使用命名位置参数和数字参数是语法错误。使用 `_1` 模式命名局部变量也是语法错误。

在 Ruby 3.4 中，关键字 `it` 预计将作为 `_1` 的同义词启用。在 Ruby 3.3 中，使用可能与此未来用法冲突的 `it` 会导致警告。

### Proc 对象

Ruby 的代码块是附加到方法的代码块。代码块不是对象，但它们可以转换为 `Proc` 类的对象。将代码块转换为 `Proc` 对象有多种方式：

*   你可以将代码块传递给最后一个参数以 `&` 为前缀的方法。该参数将接收代码块作为 `Proc` 对象：

```ruby
def meth1(p1, p2, &block)
  puts block.inspect
end

meth1(1,2) { "a block" }
meth1(3,4)
```

*输出：*

```
#<Proc:0x0000000105188868 prog.rb:5>
nil
```

*   你可以调用 `Proc.new`，同样将其与代码块关联。还有一个内置的 `Kernel#proc` 方法，它与 `Proc.new` 相同：

```ruby
block = Proc.new { "a block" }
block # => #<Proc:0x0000000104418bb0 prog.rb:1>
```

*   你可以调用 `Kernel#lambda` 方法并将代码块与调用关联：

```ruby
block = lambda { "a block" }
block # => #<Proc:0x00000001024f8c08 prog.rb:1 (lambda)>
```

*   你可以使用 `->` 语法：

```ruby
lam = -> (p1, p2) { p1 + p2 }
lam.call(4, 3) # => 7
```

前两种 `Proc` 对象的样式在使用上是相同的。我们将这些对象称为原始过程（raw procs）。第三种和第四种样式，由 `lambda` 和 `->` 生成，为 `Proc` 对象添加了一些功能，我们稍后会看到。我们将这些对象称为 lambda。

这里需要记住的关键点是：原始过程被设计为用作控制结构（如循环）的主体。Lambda 则旨在像方法一样工作。因此，lambda 在检查传递给它们的参数时更严格，并且 lambda 中的 `return` 退出方式与从方法中退出非常相似。

#### 调用 Proc

你可以通过调用其 `call`、`yield` 或 `[]` 方法来调用过程。这三种形式是相同的。每个都接受传递给过程的参数，就像它是一个常规方法一样。如果过程是 lambda，Ruby 将检查提供的参数数量是否与预期的参数匹配。你也可以使用语法 `name.(_args..._)` 来调用过程。这在内部被映射为 `name.call(args...)`。

#### Procs、break 和 next

在原始过程和 lambda 中，执行 `next` 会导致代码块退出并返回到代码块的调用者。返回值是传递给 `next` 的值（或多个值），如果没有传递值，则为 `nil`。

```ruby
def ten_times
  10.times do |i|
    if yield(i)
      puts "Caller likes #{i}"
    end
  end
end

ten_times do |number|
  next(true) if number ==7
end
```

*输出：*

```
Caller likes 7
```

在原始过程中，`break` 会终止调用该代码块的方法。该方法的返回值是传递给 `break` 的任何参数。

### Return 和代码块

在作用域内的原始代码块中执行 `return` 会从该作用域返回。从原始上下文不再有效的代码块中执行 `return` 会引发异常（`LocalJumpError` 或 `ThreadError`，具体取决于上下文）。以下示例说明了第一种情况：

```ruby
def meth1
  (1..10).each do |val|
    return val # 从 meth1 返回
  end
end

meth1 # => 1
```

以下示例显示了一个 `return` 失败的情况，因为其代码块的上下文不再存在：

[reference/local_jump_error.rb](http://media.pragprog.com/titles/ruby5/code/reference/local_jump_error.rb)

```ruby
def meth2
  proc { return }
end
res = meth2
res.call
```

*输出：*

```
code/reference/local_jump_error.rb:2:in `block in meth2': unexpected return
(LocalJumpError)
from code/reference/local_jump_error.rb:5:in `<main>'
```

这是一个 `return` 失败的例子，因为代码块在一个线程中创建，而在另一个线程中调用：

[reference/local_jump_error_2.rb](http://media.pragprog.com/titles/ruby5/code/reference/local_jump_error_2.rb)

```ruby
def meth3
  yield
end

t = Thread.new do
  meth3 { return }
end

t.join
```

*输出：*

```
#<Thread:0x00000001047f9bf8 code/reference/local_jump_error_2.rb:5 run>
terminated with exception (report_on_exception is true):
code/reference/local_jump_error_2.rb:6:in `block (2 levels) in <main>':
unexpected return (LocalJumpError)
from code/reference/local_jump_error_2.rb:2:in `meth3'
from code/reference/local_jump_error_2.rb:6:in `block in <main>'
code/reference/local_jump_error_2.rb:6:in `block (2 levels) in <main>':
unexpected return (LocalJumpError)
from code/reference/local_jump_error_2.rb:2:in `meth3'
from code/reference/local_jump_error_2.rb:6:in `block in <main>'
```

即使你使用 `Proc.new` 创建原始过程，过程的行为仍然成立：

[reference/proc_new.rb](http://media.pragprog.com/titles/ruby5/code/reference/proc_new.rb)

```ruby
def meth4
  p = Proc.new { return 99 }
  p.call
  puts "Never get here"
end

meth4 # => 99
```

Lambda 的行为更像一个独立的方法体——`return` 只是从代码块返回到代码块的调用者：

[reference/lambda.rb](http://media.pragprog.com/titles/ruby5/code/reference/lambda.rb)

```ruby
def meth5
  p = lambda { return 99 }
  res = p.call
  "The block returned #{res}"
end

meth5 # => "The block returned 99"
```



因此，如果你将`define_method`与一个预先存在的`proc`一起使用，并且使用了显式的`return`，你可能更希望传递一个使用`lambda`创建的`proc`，而不是`Proc.new`。在`lambda`版本中，`return`会按预期工作并从方法中返回，而`proc`版本在遇到`return`时会生成一个`LocalJumpError`。

## 异常

Ruby 异常是`Exception`类及其子类的对象。

### 抛出异常

`raise`方法用于抛出异常：

```
raise
raise *string cause: $!
raise *thing* <, string stack tracecause: $!>
```

当异常被抛出时，Ruby 会将对`Exception`对象的引用放入全局变量`$!`中。第一种形式会重新抛出`$!`中的异常，或者如果`$!`为`nil`，则创建一个新的`RuntimeError`。第二种形式创建一个新的`RuntimeError`异常，并将其消息设置为给定的字符串。第三种形式通过对其第一个参数调用`exception`方法来创建一个异常对象，并将此异常的消息和回溯信息分别设置为其第二个和第三个参数。`Exception`类和`Exception`类的对象包含一个名为`exception`的工厂方法，因此异常类名或实例可以用作`raise`的第一个参数。

### 处理异常

异常可以通过以下方式处理：

*   在`begin`/`end`块的作用域内：

```
begin
    *code...
    *code...
<rescue parm => var then
    error handling code... >^*
<else
    no exception code...>
<ensure
    always executed code...>
end
```

*   在方法或块的主体内：

```
def *method name and args*
    *code...
    *code...
<rescue parm => var then
        error handling code... >^*
<else
        no exception code...>
<ensure
        always executed code...>
end
```

*   在单条语句执行之后：

```
*statement* <rescue statement>^*
```

一个块或方法可以有多个`rescue`子句，并且每个`rescue`子句可以指定零个或多个异常参数。没有参数的`rescue`子句被视为具有`StandardError`参数。一些低级异常不会被无参数的`rescue`类捕获。如果你需要捕获这些低级异常，请使用以下方式显式地将`rescue`的目标设置为`Exception`：

```
rescue Exception
```

当异常被抛出时，Ruby 会扫描调用栈，直到找到一个包含`begin`/`end`块、方法体或带有`rescue`修饰符的语句。对于该块中的每个`rescue`子句，Ruby 会依次将抛出的异常与每个`rescue`子句的参数进行比较；每个参数都使用`_parameter_ === $!`进行测试。如果抛出的异常与某个`rescue`参数匹配，Ruby 会执行该`rescue`的主体并停止查找。如果匹配的`rescue`子句以`=>`和变量名结尾，则该变量会被设置为`$!`。

虽然`rescue`子句的参数通常是异常类（而不是表达式类的实例），但它们可以是返回适当类或模块的任意表达式（包括方法调用）。

如果没有`rescue`子句与抛出的异常匹配，Ruby 会沿着调用栈向上查找更高层次的`begin`/`end`块。如果异常传播到主线程的顶层而未被捕获，程序将终止并显示一条消息。

如果存在`else`子句，当代码执行到其末尾而没有返回且没有抛出异常时，其主体将被执行。在`else`子句执行期间抛出的异常不会被同一块中与`else`关联的`rescue`子句捕获。

如果存在`ensure`子句，其主体在块退出时总是会被执行（即使未捕获的异常正在传播过程中）。如果存在`ensure`子句，方法的返回值仍然是主块的返回值——`ensure`块的最后一个表达式永远不会是方法的返回值。

在`rescue`子句中，不带参数的`raise`会重新抛出`$!`中的异常。

#### Rescue 语句修饰符

一条语句可以有一个可选的`rescue`修饰符，后跟另一条语句（并可扩展为另一个`rescue`修饰符，依此类推）。`rescue`修饰符不接受异常参数，并捕获`StandardError`及其子类。

如果在`rescue`修饰符的左侧抛出了异常，则左侧的表达式将被丢弃，整个行的值就是右侧语句的值：

```
values = ["1", "2.3", /pattern/]
result = values.map { |v| Integer(v) rescue Float(v) rescue String(v) }
result # => [1, 2.3, "(?-mix:pattern)"]
```

#### 重试块

`retry`语句可以在`rescue`子句中使用，以从头开始重新执行包含的`begin`/`end`块。

## Catch 和 Throw

`catch`方法执行其关联的块：

```
catch ( *object* ) do
    *code...
end
```

`throw`方法中断语句的正常处理：

```
throw( *object* <, obj> )
```

当执行`throw`时，Ruby 会沿着调用栈向上搜索第一个具有匹配对象的`catch`块。如果找到，搜索停止，执行将恢复到`catch`块的末尾之后。如果`throw`传递了第二个参数，该值将作为`catch`的值返回。Ruby 在查找对应的`catch`时，会遵守其遍历的任何块表达式的`ensure`子句。

如果没有`catch`块与`throw`匹配，Ruby 会在`throw`的位置抛出一个`ArgumentError`异常。

## 类型化 Ruby

RBS 有其自己的语法来定义 Ruby 类型。语法参考的权威来源可以在[`github.com/ruby/rbs/blob/master/docs/syntax.md`](https://github.com/ruby/rbs/blob/master/docs/syntax.md)找到。我们将在此概述其结构。

### RBS 声明和文件结构

RBS 语法有几个主要部分（我们采用官方语法文件中的命名约定）：

*   声明是`class`、`module`和`interface`结构，可以在文件的其他部分用作类型。

*   成员是声明内部可能具有类型信息的内容，包括实例变量、属性和方法。

*   类型是 RBS 用于指定实际类型信息的内容，包括类名、类名的联合或字面量类型，以及一些 RBS 特定的关键字。

RBS 文件看起来像 Ruby 文件的骨架。它声明类和方法，但不包含方法的主体。通常一个 RBS 文件中会有多个类（每个文件一个命名空间是常见的），而且我认为使用 RBS 的应用程序很少会在 RBS 文件中包含顶层方法。

### RBS 声明

你可以在 RBS 中声明一个类：

```
class <namespace::> *classname* *module_types* << superclass superclass_types>
    *body*
end
```

RBS 类定义看起来像 Ruby 类定义，只是类名和超类名都可以用类型参数进行增强。这些类型参数用于泛型，我们将在*RBS 泛型*中讨论它们的作用和语法。

带有类型修饰符的类定义如下所示：

```
class LinkedList[I] < List[I]
    # body
end
```

模块定义类似，但模块有一个额外的类型定义，如下所示：

```
module <namespace::> *module_name* *module_types* << superclass superclass_types> < : module-self-types>
    *body*
end
```

模块自身类型是关于可以包含该模块的类种类的类型信息。因此，你可能有一个完整的类层次结构位于名为`AbstractPolicy`的类之下，以及一个你只想在`AbstractPolicy`或其子类中包含的模块：

```
module PolicyPrinter : AbstractPolicy
end
```



这里引入接口的概念后，情况变得更加有趣。RBS 允许你定义一个包含一组方法的接口，任何实现了这些方法的类都符合该接口。（我们将在 RBS 成员中介绍方法语法。）示例如下：

```ruby
interface Postish
  def title: () -> String
  def description: () -> String
end

module Htmlable : Postish
end
```

在此例中，`Htmlable`模块只能被实现了`Postish`接口的类包含，这意味着这些类必须包含名为`title`和`description`的方法。

接口声明在语法上与模块类似：

```
interface <namespace::> module_name module_types << superclass superclass_types
    body
end
```

你也可以使用`type`关键字声明别名，从而定义简写形式：

```
type alias type-parameters = type
```

类型参数与模块和类使用的泛型相同，末尾的类型可以是 RBS 类型中定义的任意 RBS 类型。

在 RBS 文档中，常量和全局变量被视为声明，它们的处理方式相同：名称后跟冒号，然后是类型：

```
constant: type
$global: type
```

例如：

```ruby
class Post
  DEFAULT_TITLE: String
end

$ADMIN_EMAIL: String
```

### RBS 成员

RBS 成员本质上是你期望存在于类内部的内容，例如方法定义或实例变量。与常规 Ruby 不同，RBS 要求你声明实例变量的类型。未声明的实例变量在 RBS 工具看来会导致类型错误：

```
@instance_variable: type
```

如果使用`attr_accessor`及其相关方法，你可以声明内部变量的类型。默认情况下，这也会声明同名的实例变量，但你可以通过在括号中指定不同变量名来覆盖此行为，或者通过包含空括号（可能因为变量名已声明过）来省略变量名声明。

```
attr_attribute_type name : type
attr_attribute_type name (ivar) : type
attr_attribute_type name () : type
```

任何`attr`方法都可在此使用：

```ruby
class Person
  @id_number: String
  attr_accessor name: String
  attr_reader height (@height_in_inches): Integer
  attr_writer id_number (): String
end
```

RBS 类的大部分内容将是方法名，你需要指定参数类型和返回值类型。由于 Ruby 定义方法参数的方式多种多样，这里会有些复杂，但基本思想是方法定义的每个元素都可以添加类型修饰。

最简单的语法形式是：方法名后跟冒号，然后是所有参数、箭头和返回类型：

```
def method_name: (params) -> type
def method_name: (params) -> type | (params) -> type
```

如果方法名以`self`开头，表示这是一个单例方法——在常规用法中即类方法或模块方法。如果方法名以`self?`开头，则它既是公共单例方法又是私有实例方法。

如果方法有多个类型签名，可以用管道符分隔。通常会在多行中书写：

```ruby
def add_money: (Integer) -> Integer
             | (RomanNumeral) -> RomanNumeral
```

你可以定义任意数量的重载。

参数列表可以为空，此时需要包含空括号：

```ruby
def price_in_cents: () -> Integer
```

深呼吸，接下来我们将介绍所有指定参数的方式……

必需的位置参数用类型表示，可选择性地后跟参数名：

```ruby
def add(Integer)
def add(Integer other)
```

可选位置参数——即具有默认值的参数——使用相同语法，但在类型前添加`?`前缀：

```ruby
def expand(?String)
def expand(?String delimeter)
```

可变参数用类型名前的星号表示，变量名可有可无：

```ruby
def join_all(*String)
```

关键字参数语法略有不同。关键字后跟冒号和类型。可选关键字——即具有默认值的关键字——添加`?`前缀，双星号`**`用于类型双星号参数（我们将在下一节介绍如何指定哈希类型）：

```ruby
def lots_of_args(arg1: String, ?arg2: Integer, **HashType)
```

块参数有其专用语法：

```
{parameters <[self: self_type]> -> return_type}
?{parameters <[self: self_type]> -> return_type}
```

如果块是可选的，则使用`?`前缀。块中的参数语法与我们刚介绍的方法参数相同，返回类型可以是任意类型：

```ruby
def each_users_posts { User -> Array[Post] }
```

可选的“self 类型”用于当你期望块成为`instance_eval`调用的目标时，它限制了可以对该块调用`instance_eval`的对象类型：

```ruby
def each_users_posts { (User) [self: Document] -> Array[Post] }
```

`Proc`对象的语法与块基本相同，只是以`^`开头而非使用花括号：

```
^parameters <[self: self_type]> <block> -> return_type
```

在 RBS 类或模块定义中，你还可以进行以下操作：

*   你可以像在 Ruby 中一样使用`include`、`extend`或`prepend`模块，含义相同。

*   `private`、`protected`和`public`修饰符可用于方法或属性，指定成员在实际类中的访问权限。它们可以直接修饰单个方法，也可以像在 Ruby 中那样单独使用。

*   你可以使用`alias`声明两个方法是相同的。

### RBS 类型

至此，我们大致介绍了 RBS 中“类型”位置可以填写的内容。在 RBS 中，类型可以是多种形式。

类型可以是字面值，此时该类型的对象只能取这一个字面值。这似乎实用价值不大，但你可以这样做。

类型可以是类、模块或接口名称（或这些内容的声明别名），它声明成员必须是该类的实例或该类的子类：

```ruby
def height: () -> Integer
```

如果你想指定类型是单例类，则使用`singleton(type)`，例如`singleton(User)`表示你的类型是与`User`关联的单例类。

在某些情况下，类型是其他对象的容器，你可以使用方括号指定所包含对象的类型，如`Array[String]`或`Hash[Symbol, Integer]`。我们将在 RBS 泛型中介绍如何实现这一点。

你可以使用`key: type`语法指定具有固定键的哈希对象，如`{name: String, height: Integer}`。你可以使用`Array`语法指定具有固定长度的数组类型，如`[Integer, String, Integer]`。

默认情况下，用 RBS 声明的类型不能包含`nil`值。要指定`nil`是潜在值，可以在类型后附加`?`，如`String?`。这称为可选类型。注意，如果你有一个可选参数同时也是可选类型，可以同时使用前导和尾随问号，如`?String?`。



你可以组合类型。管道字符表示联合类型，意味着该值可以是分组类型中的一个或多个成员。一个常见的用例是方法接受记录或该记录的 ID，你可以将其标注为 `(id_or_record: User | Integer)`。相对少见一些的是，`&` 表示交集类型，意味着该值必须匹配组中的所有类型，这通常用于一组接口：`(admin: Customer & Employee)`。

RBS 定义了一些关键字来代表各种类型，通常在定义类或方法的上下文中使用：

*   `bool` — `true | false` 的别名。

*   `boolish` — `top` 的别名，表示你期望一个任意值，但将其视为布尔值。对于方法参数和返回值，建议使用 `boolish` 而不是 `bool`，除非你严格将值限制为 `true` 和 `false`。

*   `bot` — 所有 RBS 类型的子类型。

*   `class` — 等同于被定义类的单例类。

*   `instance` — 被定义类的实例类型。

*   `nil` — 表示 `nil`。

*   `self` — 表示方法接收者的类型。

*   `top` — 所有 RBS 类型的超类型，类似于 `untyped`。

*   `untyped` — RBS 不关心这个变量是什么类型。等同于 TypeScript 的 `any`。

*   `void` — 等同于 `top`。用于方法返回值不会被使用的情况。

### RBS 泛型

类型系统中的一个常见问题是容器无论内部对象类型如何，其行为都相似。因此，`String` 数组有许多返回 `String` 的方法，而 `Integer` 数组也有所有相同的方法，但它们返回 `Integer`。容器不关心值的类型，但它关心对于任何特定容器，值的类型是一致的。

在类型化语言中，这被称为泛型。通常，容器类、模块或接口定义一个或多个泛型类型作为容器的一部分，然后该容器中的方法使用这些泛型来表示参数或返回类型。

在 RBS 中，类、接口或模块可以在定义顶部的方括号中定义一个或多个泛型类型。类型名称首字母大写，按照惯例，通常是一个字母。

在这个例子中，`Scheduler` 类定义了一个泛型，`next` 方法返回该类型的一个元素，`perform` 方法接受该类型的一个元素作为参数：

```
class Scheduler[T]
  def next: () -> T
  def perform: (T) -> void
end
```

当你在其他 RBS 定义中使用 `Scheduler` 时，你需要用作泛型的类型来扩展它。因此，`Scheduler[RedisJob]` 意味着 `next` 将返回一个 `RedisJob` 类型的对象，而 `perform` 将接受一个 `RedisJob` 类型的对象。

你可能想要限制传递给泛型的输入类型。你可以为泛型指定一个限制性的父类：

```
class Scheduler[T < Job]
  def next: () -> T
  def perform: (T) -> void
end
```

这样，当声明 `Scheduler[RedisJob]` 时，RBS 会确保 `RedisJob` 是 `Job` 的子类。

默认情况下，包含的类必须与其用法匹配。如果你声明某个东西是 `Scheduler[RedisJob]` 类型，然后尝试将该变量传递给期望 `Scheduler[Job]` 的东西，RBS 会认为类型不匹配，即使 `Job` 是 `RedisJob` 的超类。

为了实现这一点，你可以将调度器泛型描述为 `[out T]`。如果这样描述，那么 `Scheduler` 实例将与泛型的超类进行类型匹配。技术术语是协变。声明也可以是 `[unchecked out T]`，这意味着 RBS 类型系统不会尝试匹配泛型类的类型。

如果你想反过来，让类与子类进行类型匹配，那么术语是逆变，你可以用 `[in T]` 来表示。

版权所有 © 2024, The Pragmatic Bookshelf.

# 第 5 部分

Ruby 库参考

> Ruby 的大部分功能来自其丰富的库。该库有时被描述为有两个部分：“核心库”，它是 Ruby 的一部分，包含在每个 Ruby 程序中；以及“标准库”，它随 Ruby 一起提供，但必须在代码中显式 require 才能使用。

> 在本部分中，我们涵盖了核心库和标准库中最重要的类及其最有用的方法的精选列表。我们没有将两者分开。如果此列表中的某个类需要显式 require，我们会在该类的描述中注明。请注意，我们试图将相关功能放在一起，因此当你浏览一个方法时，你可能会发现另一个更符合你需求的方法。

# 第 26 章

库参考：核心数据类型

在本章中，我们将更仔细地研究 Ruby 的核心数据类型。目标是为你提供关于这些类可以做什么的更多信息，并一起讨论相关函数，以便你可以浏览并可能找到可能对你有帮助的新功能。为了便于浏览，我们按字母顺序呈现主题，并在需要时在主题之间交叉引用。

这并非旨在成为每个类、方法或选项的完整列表。有关完整列表，请参阅官方 Ruby 文档 [`docs.ruby-lang.org`](https://docs.ruby-lang.org)。

在本章中，当首次提到一个方法时，我们会提供其完整名称和签名。表示法 `Foo.bar` 表示类或模块方法，而 `Foo#bar` 表示实例方法。可选参数使用 Ruby 语法及其默认值表示，如 `Foo#bar(name, size = 0)`。动态大小的参数使用 splat 语法表示，如 `Foo#bar(*files, **options)`。块参数使用花括号语法表示，并说明块的参数是什么，如 `Foo#bar { |object| block }`。可选的块参数将用方括号括起来，`Foo#bar [{block}]`。请注意，此描述语法与官方文档略有不同，并且在某些情况下，官方文档显示为多个方法签名，我们选择将其显示为一个带有默认值的签名。此外，参数名称有时与官方文档不同，以使命名更清晰。

## 日期和时间

Ruby 有三个独立的类来表示日期和时间数据：`Time`、`Date` 和 `DateTime`。

*   `Time` 表示一个特定的时间点，你可以基于此检索日期和时间信息。`Time` 类基于一个在 Unix 系统中常见的库，并被许多编程语言使用。

*   `Date` 仅表示日期，不附加时间信息。它对于不依赖于一天中的时间的日历计算很有用。你需要 `require "date"` 来使用 `Date` 类。

*   `DateTime` 也表示一个特定的时间点，但使用与 `Time` 不同的内部表示。`DateTime` 现在被认为是已弃用的——它曾经比 `Time` 有更完整的 API，但情况已不再如此。目前，唯一推荐使用 `DateTime` 的情况是处理遥远过去的日期。你需要 `require "datetime"` 来使用 `DateTime` 类。

### 创建 Time 实例

有几种方法可以创建新的 `Time` 实例。你最可能看到的方法是 `Time.new(in: nil)`，没有参数，它也被别名为 `Time.now`，返回当前时间。此示例显示了在构建本书时此部分最近执行的时间：

```
Time.new # => 2023-11-02 17:16:31.356058 -0500
```

默认情况下，生成的时间位于当前时区。要更改时区，你可以使用可选的关键字参数 `in`，该参数接受时区，如 `Time.now(in: nil)`。



你会看到一些允许你指定时区的时间方法。对于这些方法，Ruby 允许通过以下方式指定时区：

*   一个字符串，表示与 UTC 的时差（以小时和分钟为单位），格式为 `"+HH:MM"` 或 `"-HH:MM"`。

*   一个整数，表示与 UTC 的时差（以秒为单位）。

*   一个字母，代表军用时区，具体规定见此处。^([[49]](#f_0205.xhtml_FOOTNOTE-49))

*   一个自定义对象，该对象需响应 `local_to_utc` 和 `utc_to_local` 方法，并包含执行相应转换的逻辑。（`Time.new` 和 `Time.now` 不能接受这样的对象，但其他时间方法可以。）

`Time.new(string, precision: 9, in: nil)` 的另一种形式接受一个 `YYYY-MM-DD HH:MM:SS` 格式的字符串，并返回该精确时间。此版本接受一个关键字参数 `precision`，用于限制秒数保留的小数位数，还接受一个可选的时区，通过 `in:` 关键字参数指定。

从字符串创建新的 `Time` 实例的一种更灵活的方式是 `Time.parse(time_string, now = Time.now) [{year}]`。`parse` 方法默认不可用。`parse` 方法不是 `Time` 核心库的一部分，要使用 `Time.parse`，你必须在代码中使用前调用 `require "time"`。

`Time.parse` 方法接受一个字符串，并根据 Ruby 对底层格式的最佳猜测将其转换为时间对象。时间中缺失的部分设置为 0，日期中缺失的部分将根据当前日期填充。如果你想使用不同的日期作为基准，可以传递一个日期作为可选的第二个位置参数。

在传递字符串的方式上你有一定的灵活性，Ruby 会尝试做出正确的处理。以下是一些示例：

```ruby
require "time"

Time.parse("2023-2-10") # => 2023-02-10 00:00:00 -0600
Time.parse("2023-10-2") # => 2023-10-02 00:00:00 -0500
Time.parse("2023-2-28") # => 2023-02-28 00:00:00 -0600
Time.parse("1:00") # => 2023-11-02 01:00:00 -0500
Time.parse("February 26, 2023, 3:00 America/Chicago") # => 2023-02-26 03:00:00 -0600
```

`Time.parse` 接受一个可选的代码块，该代码块接收解析时间的年份，并允许你返回一个不同的年份。此功能专门用于让你管理两位数的年份格式。

如果你使用的是 HTTP 协议指定的日期字符串，你可以使用 `Time.httpdate(time)` 来获取给定日期和时间，其格式与 HTTP 请求中使用的格式相同。输出格式为：星期几，DD 月名 CCYY hh:mm:ss GMT。在我撰写本文时，这对应于 Sun, 26 Feb 2023 20:26:12 GMT。类似地，你可以使用 `Time.rfc2822(time)` 来解析该 RFC 指定的非常相似的日期格式。

如果 `Time.parse` 的非指定性让你感到困扰，你可以使用 `Time.strptime(time, format, now = Time.now)`，它是“string parse time”的缩写。`strptime` 的第一个参数是时间的字符串表示。第二个参数是格式字符串，第三个参数是可选的日期，用于填充任何缺失的日期信息。与 `parse` 一样，可以使用可选的代码块来管理两位数的年份。

格式字符串使用与 `strftime` 相同的格式字符，这些字符在表 21 Time#strftime 指令 中显示。`strptime` 方法使用格式字符串来解释字符串并将其转换为 `Time`。要使用 `Time.strptime`，你必须调用 `require "time"`，因为 `strptime` 方法默认不可用。以下是一些示例：

```ruby
require "time"

Time.strptime("2023-2-10", "%Y-%m-%d") # => 2023-02-10 00:00:00 -0600
Time.strptime("2023-2-10", "%Y-%d-%m") # => 2023-10-02 00:00:00 -0500
```

创建 `Time` 实例的另一种方式是使用 `Time.new` 的多参数形式：

```ruby
Time.new(year, month = 1, day_of_month = 1, hour = 0, minute = 0, second = 0, time_zone = local, in: nil)
```

除年份外的所有位置参数都是可选的，所有值都可以是 `Integer`、`Float`、`Rational` 或可以转换为整数的 `String` 实例类型。参数接受不同的有效值：

*   月份值范围是 1 到 12，或者可以是月份的三字母英文缩写（不区分大小写）。

*   月份中的日期范围是 1 到 31。如果相关月份少于 31 天，Ruby 将向前推到下个月，因此 `Time.new(2023, 2, 31)` 返回 `2023-03-03 00:00:00 -0600`。

*   小时范围是 0 到 23，但你可以使用 24，当且仅当分钟和秒为零时。

*   分钟范围是 0 到 59。

*   秒范围是 0 到 60，其中 60 表示闰秒。秒也可以是浮点数或有理数。

如果任何值超出范围，Ruby 会抛出 `ArgumentError`。

时区可以通过最后一个位置参数或 `in:` 关键字参数指定，使用与之前在 `Time.now` 中看到的相同时区说明符。

`Time.new` 的几个变体根据时区返回输出：

*   `Time.gm` 或 `Time.utc`，返回 UTC 时间。

*   `Time.local` 或 `Time.mktime`，返回本地时区的时间。

所有这些方法最多接受七个位置参数，这些参数与 `Time.now` 的参数匹配，但额外增加了一个用于微秒的参数。或者，这些方法的设置使得如果它们被恰好十个参数调用，它们会假设参数的顺序与 `Time#to_a` 生成的顺序相同。因此，`x = Time.now; Time.gm(*x.to_a)` 将按预期工作，即使 `to_a` 的结果顺序与 `Time.now` 中的位置参数顺序不匹配。

方法 `Time.at(time, subseconds = false, unit = :microseconds, in: nil)` 返回一个新的时间对象，该对象给出自 1970 年 1 月 1 日 Unix 纪元开始以来的秒数。它接受一个可选的 `in:` 关键字参数，使用前面讨论的时区说明符来指定结果的时区。一个可选的第二个位置参数可以指定亚秒，一个可选的第三个参数指定亚秒的单位。单位可以是 `:millisecond`、`:microsecond` 或 `:nanosecond`。默认是 `:microsecond`。

* * *

表 21. `Time#strftime` 指令

| 格式 | 含义 |
| --- | --- |
|   | 除非另有说明，数值字段如果数字太小无法填满字段宽度，则用零填充。在任何格式代码前加上 `%0`（如 `%0Y`）用零填充，加上 `%_`（如 `%_Y`）用空格填充，加上 `%-`（如 `%-Y`）则不填充。 |
| `%%` | 字面量 `%` |
| `%a` | 缩写的星期几名称（“Sun”） |
| `%A` | 完整的星期几名称（“Sunday”） |
| `%b` | 缩写的月份名称（“Jan”） |
| `%B` | 完整的月份名称（“January”） |
| `%c` | 首选的本地日期和时间表示 |
| `%C` | 四位数年份的前两位数字（当前为 20） |
| `%d` | 月份中的日期（01..31） |
| `%D` | 日期（`%m/%d/%y`） |
| `%e` | 月份中的日期，空格填充（␣1..31） |
| `%F` | ISO8601 日期（`%Y-%m-%d`） |
| `%g` | ISO8601 周基准年份的最后两位数字 |
| `%G` | ISO8601 周基准年份 |
| `%h` | 缩写的月份名称（“Jan”） |
| `%H` | 一天中的小时，24 小时制（00..23） |
| `%I` | 一天中的小时，12 小时制（01..12） |
| `%j` | 一年中的天数（001..366） |
| `%k` | 一天中的小时，24 小时制，空格填充（␣0..23） |
| `%l` | 一天中的小时，12 小时制，空格填充（␣1..12） |
| `%L` | 秒的毫秒部分 |
| `%m` | 一年中的月份（01..12） |
| `%M` | 一小时中的分钟（00..59） |
| `%n` | 换行符 |
| `%N` | 秒的小数部分，宽度为 9 位，可选的宽度说明符可更改宽度，如 `%3N` |
| `%p` | 上午/下午指示符，大写（“AM”或“PM”） |
| `%P` | 上午/下午指示符，小写（“am”或“pm”） |
| `%r` | 12 小时制时间（`%I:%M:%S %p`） |



| %R | 24 小时制时间（`%H:%M`） |

| %s | 自 1970-01-01 00:00:00 UTC 以来的秒数 |

| %S | 分钟中的秒数（00..60） |

| %t | 制表符 |

| %T | 24 小时制时间（`%H:%M:%S`） |

| %u | 星期几（星期一为 1，1..7） |

| %U | 当前年份的周数，以第一个星期日作为第一周的第一天（00..53） |

| %w | 星期几（星期日为 0，0..6） |

| %v | VMS 日期（`%e-%^b-%4Y`） |

| %V | ISO8601 周数（01..53） |

| %W | 当前年份的周数，以第一个星期一作为第一周的第一天（00..53） |

| %x | 仅日期的首选表示，不含时间 |

| %X | 仅时间的首选表示，不含日期 |

| %y | 不含世纪的年份（00..99） |

| %Y | 含世纪的年份，四位数字。 |

| %z | 时区偏移量（+/-hhmm）。使用 `%:z` 或 `%::z` 以冒号格式显示 |

| %Z | 时区名称 |

| %+ | 日期和时间，`Time` 类不支持。 |

* * *

### 使用时间实例

一旦你有了一个 `Time` 实例，你就可以提取所有各种属性。每个可能作为构造函数调用一部分传入的属性都有一个关联的获取方法：`Time#year`、`Time#month`（别名为 `Time#mon`）、`Time#day`（别名为 `Time#mday`）、`Time#hour`、`Time#min`、`Time#sec` 和 `Time#subsec`。所有这些方法都返回该属性的整数值，除了 `subsec`，它返回一个 `Rational` 或整数零。

一个 `Time` 实例包含一些计算属性：

*   `Time#dst?` 如果时区是夏令时时区则返回 true。

*   `Time#nsec` 以纳秒为单位返回亚秒部分。

*   `Time#usec` 以微秒为单位返回亚秒部分。

*   `Time#wday` 以整数形式返回星期几，星期日为 0，星期一为 1，依此类推。

*   还有一系列名为 `sunday?`、`Time#monday?` 等的方法，如果星期几匹配该天则返回 true。

*   `Time#yday` 返回一年中的整数天数，所以 1 月 1 日是 1，2 月 12 日是 33，依此类推。

*   `Time#zone` 返回时区的名称。

一个 `Time` 实例可以作为加法运算的左侧，并加上一个数字。返回一个新的时间对象，其时间增加了相应的秒数。

```
t = Time.now
t # => 2023-11-02 17:16:31.572387 -0500
t + 100 # => 2023-11-02 17:18:11.572387 -0500
```

一个 `Time` 实例可以作为减法运算的左侧。右侧可以是一个数字，此时返回一个新实例，其时间减去了相应的秒数。或者，第二个 `Time` 实例可以作为右侧操作数，此时结果是两个时间之间的秒数差，以浮点数表示：

```
t = Time.now
t # => 2023-11-02 17:16:31.643105 -0500
t2 = t - 100
t2 # => 2023-11-02 17:14:51.643105 -0500
t - t2 # => 100.0
```

`Time` 实现了 `Time#<=>` 运算符并包含了 `Comparable` 模块，因此 `Time` 实例可以使用所有逻辑比较运算符进行排序和比较。

### 转换时间

你可以使用 `Time#to_f`、`Time#to_i` 和 `Time#to_r` 方法将 `Time` 实例转换为数字。它们分别返回自 Unix 纪元日期以来经过的秒数，作为浮点数、整数或有理数。

一个 `Time` 实例可以使用 `Time#getutc` 或 `Time#getlocal` 转换为不同时区的 `Time` 实例，两者都有对应的方法 `Time#utc` 和 `Time#localtime`，它们会就地更改接收者。你可以使用 `Time#to_date` 或 `Time#to_datetime` 将 `Time` 实例转换为 `Date` 或 `DateTime`。

你可以使用 `Time#to_a` 将 `Time` 实例转换为数组，该数组返回一个由属性 `[sec, min, hour, day, month, year, wday, yday, dst?, zone]` 组成的 10 元素数组。这个数组可以传递回一些 `Time` 构造函数以创建新的 `Time` 实例。虽然你不能直接将 `Time` 转换为哈希，但 `Time` 确实实现了 `Time#deconstruct_keys`，因此你可以在模式匹配中使用 `Time` 实例。以下是一个示例：

```
require "time"
x = Time.parse("April 12, 2023")
case x
in {month: 3|4|5, day:}
  puts "Spring is here and it's the #{day}th"
else
  puts "It's not winter"
end
```

*输出：*

```
Spring is here and it's the 12th
```

你可以通过多种方式将 `Time` 实例转换为字符串。最通用的是 `Time#strftime(format_string)`，它接受一个格式字符串作为参数。格式字符串使用表 21 Time#strftime 指令 中显示的字符，在字符串中插入实际时间的各个部分。以下是字符串格式化方法的示例：

*   `Time#asctime`（也称为 `ctime`）格式化为 `%a %b %e %T %Y`，其快捷方式为 `%c`。

*   `Time#httpdate` 格式化为 `%a, %d %b %Y %T GMT`。

*   `Time#inspect` 格式化为 `%Y-%m-%d %H:%M:%S %N %z`。

*   `Time#rfc2822` 格式化为 `%a, %-d %b %Y %T %z`。

*   `Time#to_s` 格式化为 `%Y-%m-%d %H:%M:%S %z`，与 `inspect` 相同，只是不含亚秒部分。

以下是这些方法的实际应用：

```
require "time"
t = Time.now
t.strftime("%m/%d/%y") # => "11/02/23"
t.strftime("%a %b %e %H:%M:%S %Z %Y") # => "Thu Nov 2 17:16:31 CDT 2023"
t.ctime # => "Thu Nov 2 17:16:31 2023"
t.httpdate # => "Thu, 02 Nov 2023 22:16:31 GMT"
t.inspect # => "2023-11-02 17:16:31.78857 -0500"
t.rfc2822 # => "Thu, 02 Nov 2023 17:16:31 -0500"
t.to_s # => "2023-11-02 17:16:31 -0500"
```

### 创建 Date 和 DateTime 实例

日期库实现了 `Date` 和 `DateTime` 类，它们提供了一套全面的设施，用于存储、操作和转换带或不带时间组件的日期。这些类可以表示和操作从公元前 4713 年 1 月 1 日开始的民用日期、序数日期、商业日期、儒略日期和标准日期。`DateTime` 类扩展了 `Date`，增加了小时、分钟、秒和分数秒，并提供了一些时区支持。这些类还提供了解析和格式化日期和日期时间字符串的支持。要使用它们，你需要 `require "date"`。

`DateTime` 是 `Date` 的子类，通常被认为已弃用，建议使用普通的 `Time`，除非你特别需要其日历计算功能。在本节中，我们将主要讨论 `Date`，因为 `DateTime` 是其子类，所以你可以假设关于 `Date` 的任何内容也适用于 `DateTime`。

许多创建或比较日期的 `Date` 方法在末尾接受一个可选的位置参数 `start = Date::ITALY`。这是用于格里高利历与儒略历的，你在日常工作中不太可能需要这个，因此我们在所有使用它的方法中都省略了它。

创建 `Date` 的主要方法是使用 `Date.today`，它返回当前日期作为 `Date` 实例。你也经常会看到 `Date.new(year, month day)` 或 `Date.parse(string, current_century = true, limit: 128)`——`parse` 方法使用与 `Time.parse` 类似的逻辑。如果 `current_centry` 参数为 true，则两位数年份会加上当前世纪，否则，它被视为指代两位数年份。还有一个 `Date.strptime(string, format = "%F")`，它接受一个格式字符串，同样，就像 `Time.strptime` 一样。`DateTime` 类有 `DateTime.now`，还有一个 `DateTime.new`，它接受类似于 `Time.new` 多参数格式的参数。

`Date` 可以作为加法运算的左侧。第二个操作数是要添加到 `Date` 的天数。

```
require "date"
d = Date.new(2023, 2, 12)
d # => #<Date: 2023-02-12 ((2459988j,0s,0n),+0s,2299161j)>
d + 25 # => #<Date: 2023-03-09 ((2460013j,0s,0n),+0s,2299161j)>
```




## 日期

`Date` 可以作为减法运算的左操作数。减法操作可以接受一个数值，返回一个比当前日期早该数值天数的新 `Date`；也可以接受另一个 `Date`，返回两者之间的天数差。

`Date` 还支持 `Date#<<`，用于在日期上增加指定的月份数，例如 `Date.today << 3`。

`Date` 同样支持 `<=>` 运算符和 `Comparable` 模块。

你可以使用 `Date#next`、`Date#next_day(n = 1)`、`Date#next_month(n = 1)`、`Date#next_year(n = 1)` 来获取后续的日期。后三个方法接受一个可选参数，用于指定向前移动的步数。你也可以使用 `Date#prev_day(n = 1)`、`Date#prev_month(n = 1)` 和 `Date#prev_year(n = 1)`。

一旦你有了一个 `Date` 对象，就可以通过 `Date#year`、`Date#month`（别名为 `Date#mon`）和 `Date#day`（别名为 `Date#mday`）来访问其组成部分。所有星期谓词方法（如 `Date#sunday?`）也都存在，还有 `Date#wday`（星期几）和 `Date#yday`（一年中的第几天）。`DateTime` 类还额外提供了 `DateTime#hour`、`DateTime#minute`（别名为 `DateTime#min`）、`DateTime#second`（别名为 `DateTime#sec`）、`DateTime#second_fraction`（别名为 `DateTime#sec_fraction`）和 `DateTime#zone`。

`Date` 拥有与 `Time` 类似的大部分字符串方法，包括 `Date#ctime` 和 `Date#strftime(format = "%F")`，并且还实现了用于模式匹配的 `Date#deconstruct_keys`。此外还有 `Date#to_datetime` 和 `Date#to_time`。

## 数学

`Numeric` 类及其子类处理了 Ruby 中大部分的基础算术运算。（更多内容请参阅数字。）但有时你需要进行更高级的数学运算。`Math` 模块提供了几十个数学函数，主要是三角函数，但也涵盖了其他高等数学分支。`BigMath` 模块为 `BigDecimal` 参数和值重新实现了这些方法的一个子集。

所有这些方法都是模块方法，因此都使用模块语法调用，例如 `Math.cos(value)`。

`Math` 模块内容丰富，尤其如果你喜欢三角函数的话。具体来说，它包含：

*   常量值 `Math::Pi` 和 `Math::E`。

*   `Math.sqrt(x)` 和 `Math.cbrt(x)`，分别返回参数的平方根和立方根。

*   对数函数，因此 `Math.log(x, base = Math::E)` 返回该值的对数，并有一个逆方法 `Math.exp(x)`，返回 `e` 的该值次幂。相关的对数方法 `Math.log10(x)` 和 `Math.log2(x)` 也可用，分别返回以方法名中指定的底数为底的参数对数。

*   一个相关方法 `Math.frexp(x)`，返回一个包含两个元素的数组，分别是该数字的分数部分和以 2 为底的指数，因此返回值为 `[y, z]`，其中 `x = y * 2**z`。其逆方法 `Math.ldexp(y, z)` 返回该等式中的 `x` 值。

*   一个方法 `Math.hypot(x, y)`，接受两个参数并返回 `sqrt(x**2, y**2)`——换句话说，就是边长为 `x` 和 `y` 的直角三角形的斜边长度。

*   误差函数和伽马函数 `Math.erf(x)`、`Math.erfc(x)`、`Math.gamma(x)` 和 `Math.gammac(x)`。我们假设如果你知道这些是什么，你就会知道它们的作用。

*   大量三角函数，包括基础的 `Math.sin(x)`、`Math.cos(x)` 和 `Math.tan(x)`。输入值以弧度为单位，对于 `sin` 和 `cos`，其值必须在 -1 和 1 之间。还有反三角函数 `Math.acos`、`Math.asin(x)`、`Math.atan(x)` 和 `Math.atan2(x)`。最后，双曲函数和反双曲函数 `Math.cosh(x)`、`Math.sinh(x)`、`Math.tanh(x)`、`Math.acosh(x)`、`Math.asinh(x)` 和 `Math.atanh(x)` 也都存在，并且所有参数也以弧度为单位。其中一些方法有其自身的取值范围限制。

## 数字

我们在整数和浮点数中讨论了数字字面量。这里，我们来谈谈数字的库方法。

### Numeric 类

所有数字类都继承自 `Numeric` 类。如果你想定义自己的数字子类，建议你也继承自 `Numeric`，因为 `Numeric` 在内存中存储数字方面做了一些内部处理，这些处理很有用。

不言而喻——但这是我们的职责——`Numeric` 实现了 `Numeric#<=>` 并包含了 `Comparable` 模块。与其他 `<=>` 一样，如果左侧较小，返回值为 -1；如果左侧较大，返回值为 1；如果两者相等，返回值为 0。相等性测试也别名为 `eql?`。

同样，我们的职责是说明实际的算术运算符——`Numeric#+(other)`、`Numeric#-(other)`、`Numeric#*(other)`、`Numeric#/(other)` 和 `Numeric#**(other)`——并非由 `Numeric` 定义，而是由各个子类单独定义，可能是出于性能原因。`Numeric` 类确实定义了用于取负的一元运算符 `Numeric#@-` 和一元运算符 `Numeric#@+`（这是一个空操作）。`Numeric` 还定义了 `Numeric#%(other)`，用于执行模运算，但这在大多数子类中也被重写了。`Numeric` 还定义了 `Numeric#abs` 用于获取数字的绝对值。

在算术运算中，用于在数字类型之间进行转换的基本机制是 `Numeric#coerce(other)`。`coerce` 方法接受另一个数字参数，并返回一个包含两个元素的数组，其中参数作为第一个元素，原始接收者作为第二个元素。这两个数字被转换为一种通用类型——大致来说，一个整数和一个非整数参数都会被转换为浮点数。一个浮点数接收者和几乎任何参数都会被转换为浮点数。一个有理数或复数接收者会转换整数参数，但会被浮点数参数转换为浮点数，更多示例请参阅数字强制转换。

`Numeric` 定义了 `Numeric#ceil(digits = 0)`、`Numeric#floor(digits = 0)`、`Numeric#round(digits = 0)` 和 `Numeric#truncate(digits = 0)`，用于常见的数学定义。所有这些方法都接受一个可选参数，用于指定小数点后保留的位数；默认值为 0。因此，`ceil` 返回在该精度下大于接收者的最小数字，`floor` 返回小于接收者的最大数字，`round` 返回 `floor` 或 `ceil` 中更接近的那个（中间值向上舍入），而 `truncate` 则直接截断数字。

有些反直觉的是，`Numeric` 确实定义了一些除法方法。它定义了 `Numeric#div(x)` 作为整数除法 `self / x`，使用 `self` 对象定义的 `/`。如果你想要浮点结果，那么 `Numeric#fdiv(x)` 执行相同的除法但返回浮点数。方法 `Numeric#quo(x)` 执行相同的除法，但如果参数是整数或有理数则返回有理数，如果参数是浮点数则返回浮点数。方法 `Numeric#divmod(x)` 返回一个包含两个元素的数组，使得 `self.divmod(x) = [(self / x).floor, self % x]`。模值也可以通过 `Numeric#remainder(other)` 获得。

任何数字都可以通过 `Numeric#to_int` 转换为整数，但更推荐使用内核方法 `Integer`，并且你可以通过 `Numeric#to_c` 转换为复数。虽然它们对有理数最有意义，但 `Numeric#numerator` 和 `Numeric#denominator` 是在 `Numeric` 中定义的。

`Numeric` 定义了一组对所有数字类型都有效的查询方法。集合 `Numeric#positive?`、`Numeric#negative?`、`Numeric#nonzero?` 和 `Numeric#zero?` 都根据方法名称中的检查返回 true 或 false。通常看到 `x.zero?` 而不是 `x == 0` 作为条件。`Numeric#infinite?` 方法检查 `-Infinity` 或 `+Infinity` 特殊值；其逆方法是 `Numeric#finite?`。如果数字是 `Integer`，那么 `Numeric#integer?` 返回 true，类似地 `Numeric#real?`。请注意，检查是基于数字的类型，而不是值；`1.0.integer?` 为 false。




你可以使用 `Numeric#step(to = nil, by = 1) [{ |n| block }]` 或 `Numeric#step(to: nil, by: 1) [{ |n| block }]` 方法将任何数字转换为一个集合，该方法接受多种参数和一个代码块。它可以接受两个位置参数（`to` 和 `by`），在这种情况下，代码块会以 `self` 作为参数被调用。`by` 的值会被加到 `self` 上，然后代码块再次被调用，直到超过 `to` 参数的值。如果 `by` 为正数，则通过增加来超过；如果 `by` 为负数，则通过减少来超过。因此，它大致等同于以下实现：

```ruby
def step(to = nil, by = 1, &block)
  counter = self
  start_relationship = self <=> to
  while (counter <=> to) == start_relationship
    block.call(counter)
    counter += by
  end
end
```

如你所见，`to` 默认为 `nil`，表示一个无限序列，而 `by` 默认为 `1`。你也可以将 `to:` 和 `by:` 指定为关键字参数。如果没有提供代码块，与我们之前的简单实现不同，真正的该方法会返回一个 `Enumerator`，它将依次返回本应传递给代码块的值。

### Integer 类

`Integer` 类继承自 `Numeric` 类，并出于内存或速度性能考虑，自行实现了前面描述的一些方法。它还添加了一些自己的额外功能。

`Integer` 实现了这些常规算术运算符：`Integer#+`、`Integer#-`、`Integer#*`、`Integer#/`（这是整数除法，会截断结果）、`Integer#%`（也可用作 `Integer#modulo`）和 `Integer#**`（也可用作 `Integer#pow`）。`Integer` 还实现了位运算。

按位与（`Integer#&`）运算符返回一个新数字，其二进制表示中在两个操作数中均为 1 的位上为 1。按位或（`Integer#|`）运算符返回一个新数字，其二进制表示中在任一操作数中为 1 的位上为 1。按位异或（`Integer#^`）运算符返回一个新数字，其二进制表示中在其中一个操作数中为 1 但不在两个操作数中都为 1 的位上为 1。`Integer#<<` 将左操作数的位向左移动右操作数指定的位数，而 `Integer#~` 是按位取反——它翻转所有位。`Integer#[]` 运算符可用于读取（但不能写入）整数二进制表示中给定偏移量处的位。

Ruby 还提供了 `Integer#allbits?(mask)`，如果掩码中设置为 1 的每个位在接收者中也设置为 1，则返回 `true`。（换句话说，它等同于 `self & mask == mask`）。方法 `Integer#anybits?(mask)` 如果掩码中设置为 1 的任何位在接收者中也设置为 1，则返回 `true`，即 `self & mask != 0`。方法 `Integer#nobits?(mask)` 如果掩码中设置为 1 的任何位在接收者中都没有设置为 1，则返回 `true`，即 `self & mask == 0`。

```ruby
0b0111 & 0b0100 # => 4
0b0111.allbits?(0b0100) # => true
0b0111.anybits?(0b0100) # => true
0b0111.nobits?(0b0100) # => false
0b0111 | 0b0100 # => 7
0b0111 ^ 0b0100 # => 3
~0b0110 # => -7
1.even? # => false
2.odd? # => false
```

方法 `Integer#gcd(other)` 接受一个整数参数，并返回两个整数的最大公约数。`Integer#lcm(other)` 方法返回两个整数的最小公倍数。`Integer#gcdlcm(other)` 方法返回一个包含两个元素的数组，分别返回两个整数的最大公约数和最小公倍数。

```ruby
10.gcd(15) # => 5
10.lcm(15) # => 30
10.gcdlcm(15) # => [5, 30]
```

整数可用于在范围内迭代，这意味着整数实现了 `Integer#next` 以返回向上的下一个整数，以及 `Integer#pred` 以返回向下的前一个整数。

整数定义了查询方法 `Integer#even?` 和 `Integer#odd?`，它们根据整数值返回 `true` 或 `false`。

`Integer#chr(encoding = Encoding::UTF_8)` 方法将整数转换为在特定编码中由该整数表示的单个字符字符串。默认是 UTF-8，但你可以传递任何编码作为可选参数。

`Integer` 类还定义了一些进制转换方法。`Integer#digits(base = 10)` 方法返回一个数组，包含整数中所有单独的数字，但是反转的（“个位”数字是数组的第一个元素）。一个可选的 `base` 参数可以将数字转换为你想要的任何进制，只要该进制大于二。默认是十进制。

你可以使用整数来驱动循环，使用 `Integer#times [{ |n| block }]` 方法，它接受一个代码块，并对从 0 到接收值减一的每个整数值调用该代码块。如果你想从该整数开始而不是结束于它，`Integer#upto [{ |n| block }]` 方法接受一个必须更高的限制参数，并对从接收者到限制值（包含）的每个整数调用代码块。要向相反方向迭代，你可以使用 `Integer#downto [{ |n| block }]` 方法，它接受一个必须更低的限制参数，并对从接收值到限制值（包含）的每个整数值调用代码块。如果没有提供代码块，所有这些方法都返回一个 `Enumerator`。

整数可以通过 `Integer#to_d` 转换为 `BigDecimal`，通过 `Integer#to_f` 转换为 `Float`，通过 `Integer#to_i` 和 `Integer#to_int`（两者都返回整数本身）转换为整数，通过 `Integer#to_r` 转换为 `Rational`，以及通过 `Integer#to_s` 转换为 `String`。

### Float 类

`Float` 类出于性能目的实现了几种方法，但并未给 `Numeric` 的功能增加太多。

`Float` 定义了常量，以下是一些：

*   `Float::DIG`—机器相关；双精度浮点数中的有效位数。（DIG 代表 digits，即数字，而非挖掘。）在大多数当前 Ruby 实现中通常为 15。

*   `Float::EPSILON`—机器相关：两个可表示数字之间的最小差值。文档说它通常默认为 `2.2204460492503131e-16`。

*   `Float::INFINITY`—无穷大的表示。

*   `Float::MAX`—双精度浮点数中可能的最大值。

*   `Float::MAX_EXP`—双精度浮点数中的最大指数；应为 1024。

*   `Float::MIN`—双精度浮点数中可能的最小值。

*   `Float::MIN_EXP`—双精度浮点数中的最小指数；应为 1021。

*   `Float::NAN`—表示非数字，通常是零除以零的结果。

浮点数实现了基本算术运算符：`Float#+`、`Float#-`、`Float#*`、`Float#/`、`Float#%` 和 `Float#**`，并有一个查询运算符 `Float#nan?`。

浮点数不能在可迭代范围内，但它们确实有 `Float#next_float` 和 `Float#prev_float` 方法，返回相邻的可表示浮点值。

浮点数可以通过 `Float#rationalize` 方法近似转换为有理数，并有 `Float#to_d`、`Float#to_f`、`Float#to_i` 和 `Float#to_int`（两者都将浮点数截断为整数）、`Float#to_r` 和 `Float#to_s`。

除此之外，`Float` 类具有与通用 `Numeric` 对象相同的功能。

### Rational 类

`Rational` 类是 `Numeric` 的子类。有理数可以使用字面量语法创建（参见 有理数和复数），也可以使用 `Kernel` 方法 `Rational` 创建，该方法接受分子和分母作为参数。

`Rational` 的几乎所有方法都是对 `Numeric` 中已有方法的性能改进。定义了算术方法 `Rational#+`、`Rational#-`、`Rational#*`、`Rational#/` 和 `Rational#**`。定义了转换方法 `Rational#to_d`、`Rational#to_f`、`Rational#to_i`、`Rational#to_r` 和 `Rational#to_s`。



如果已包含 JSON 附加库，那么 `Rational#to_json` 将返回哈希 `{"json_class" => "Rational", "n" => self.numerator, "d" => self.denominator}` 的 JSON 表示。（更多信息请参阅 JSON。）该 JSON 字符串可以通过类方法 `Rational.json_create(json_string)` 进行反序列化。

### Complex 类

`Complex` 类是 `Numeric` 的子类。复数可以通过字面量语法（参见 Rational 和 Complex 数字）或通过 `Kernel` 方法 `Complex(real, imaginary = 0)` 创建，该方法接受实部和虚部作为参数。`Complex` 类还定义了 `Complex.polar(magnitude, phase = 0)` 和 `Complex.rectangular(real, imaginary = 0)` 方法，用于以不同格式创建复数对象。

实部有一个获取方法 `Complex#real`；虚部有一个获取方法 `Complex#imaginary`，其别名为 `Complex#imag`。方法 `Complex#rectangular` 或 `Complex#rect` 返回一个包含两个元素的数组 `[real, imaginary]`。对于复数，查询方法 `Complex#real?` 始终返回 `false`，无论虚部的值如何。

在极坐标形式下，获取方法是 `Complex#magnitude`（别名为 `Complex#abs`）和 `Complex#phase`（别名为 `Complex#arg`）。获取方法 `Complex#polar` 将两个极坐标值作为包含两个元素的数组 `[magnitude, phase]` 返回。

`Complex#infinite?` 布尔值将在数字的实部或虚部为无穷大时返回 `true`。

`Complex` 的几乎所有方法都是对 `Numeric` 中已有方法的性能改进。定义了算术方法 `Complex#+`、`Complex#-`、`Complex#*`、`Complex#/` 和 `Complex#**`。

`Complex` 有其自身的 `Complex#<=>` 运算符特性。涉及虚部不为零的复数的比较将返回 `nil`。在其他情况下，它将比较复数的实部与另一个操作数。`Complex#==` 方法将比较复数的相等性，包括其虚部维度。

定义了转换方法 `Complex#to_c`、`Complex#to_d`、`Complex#to_f`、`Complex#to_i`、`Complex#to_json`、`Complex#to_r` 和 `Complex#to_s`。如果虚部不是整数 0，数值方法将返回 `RangeError`。

如果包含了 JSON 附加库，`Complex#to_json` 方法将返回哈希 `{"json_class" => "Complex", "r" => self.real, "i" => self.imaginary}` 的 JSON 表示。（更多信息请参阅 JSON。）该 JSON 字符串可以通过类方法 `Complex.json_create(json_string)` 进行反序列化。

### BigDecimal

Ruby 有许多字面量数值类型：整数、浮点数、有理数和复数。有一个常见需求是 Ruby 的字面量无法满足的，你需要使用标准库：十进制值的精确表示。

我们所说的精度是什么意思？嗯，这里有一个你可以在自己的 IRB 会话中复制的示例：

| | `1.1 - 0.8` *# => 0.30000000000000004* |

这看起来……不对？你的四年级数学老师可能会感到震惊。

重要的是你要熟悉两个重要的事实：

*   浮点数本质上是不精确的——这不仅仅是 Ruby 的问题——不应用于需要精确精度的值，例如金钱。（使用浮点数是因为它们在内存中占用空间更小，计算速度更快。）

*   当你确实需要在 Ruby 中使用精确数字时，请使用 `BigDecimal`。

浮点数不精确是因为它们试图以二进制格式表示十进制小数，而两者之间并没有一一对应的关系。

在内部，浮点数表示为一组字节（在你使用的大多数机器上是 64 位），其中一些用于基数，其余用于指数，因此 `24.68` 可能表示为 `2468 x 10**-2`。在不深入探讨表示的具体细节的情况下，这也意味着，随着浮点数离零越来越远，浮点标准在将浮点数与实际数字匹配方面变得越来越差。一个含义是，如果一个运算的两个操作数在数量级上差异很大，浮点数误差会更严重。

当你需要精确的十进制值时，Ruby 提供了 `BigDecimal` 类。在内部，`BigDecimal` 使用一种十进制格式，允许你指定使用的位数，然后在你可能执行的任何未来数学运算中精确表示该值。

要使用 `BigDecimal`，你必须在应用程序中使用 `require "bigdecimal"`。完成此操作后，创建 `BigDecimal` 的新实例有点奇怪。`BigDecimal` 类没有构造函数。相反，你使用一个 `Kernel` 方法，也称为 `BigDecimal(value, number_of_digits = 0, exception: true)`，这使得它看起来像是在使用转换方法之一：

| | `require "bigdecimal"` |

| | `BigDecimal("3.14")` *# => 0.314e1* |

| | `BigDecimal(4.2, 2)` *# => 0.42e1* |

`BigDecimal` 的第一个参数是你正在转换的值，第二个参数是你想要的精度位数。根据 `BigDecimal` 的第一个参数是什么，你可能需要也可能不需要指定第二个参数。

精度位数是使用的位数，无论数字在小数点的哪一侧。在这些示例中，你可以看到精度位数如何改变 `BigDecimal` 的值，因为它通过 `BigDecimal#to_f` 转换为浮点数：

| | `require "bigdecimal"` |

| | `BigDecimal(31.419, 5).to_f` *# => 31.419* |

| | `BigDecimal(31.419, 4).to_f` *# => 31.42* |

| | `BigDecimal(31.419, 3).to_f` *# => 31.4* |

| | `BigDecimal(31.419, 2).to_f` *# => 31.0* |

| | `BigDecimal(31.419, 1).to_f` *# => 30.0* |

如果第一个参数是 `Complex`、`Integer`、`String` 或另一个 `BigDecimal`，则转换不需要知道精度位数。如果第一个参数是 `Float` 或 `Rational`，则必须包含精度位数。

字符串被解析并假定使用与字符串中字符数等效的位数：

| | `require "bigdecimal"` |

| | `BigDecimal("31.419").to_f` *# => 31.419* |

如果你有另一个类型作为第一个值，Ruby 会尝试使用 `to_str` 将其转换为字符串并解析该字符串。（根据文档，Ruby 似乎不会尝试将其转换为数字。）如果转换失败，该方法返回 `nil`。一个可选的关键字参数 `exception: true` 将导致 `BigDecimal` 在这种情况下引发异常。

一旦你有了 `BigDecimal`，你就可以像使用任何其他数值一样使用它。如果它是运算的左侧，结果也将是 `BigDecimal`：

| | `require "bigdecimal"` |

| | `x = BigDecimal("31.419") + 5.3` |

| | `x.class` *# => BigDecimal* |

`BigDecimal` 定义了完整的数值运算符范围：`BigDecimal#+`、`BigDecimal#-`、`BigDecimal#*`、`BigDecimal#/`、`BigDecimal#**`、`BigDecimal#%`、`BigDecimal#@-` 和 `BigDecimal#@+`，以及 `BigDecimal#<=>` 和 `Comparable` 模块。

你可以使用常用的方法从 `BigDecimal` 转换出来：`BigDecimal#to_i`、`BigDecimal#to_f`、`BigDecimal#to_s` 和用于 `Rational` 的 `BigDecimal#to_r`。还有一个名为 `bigdecimal/util` 的模块——引入它会给你一个 `to_d` 方法，该方法在 `Integer`、`Float`、`Rational` 和 `String` 上，用于转换为 `BigDecimal`。

一些特殊值——`Infinity`、`+Infinity`、`-Infinity` 和 `NaN`——都是有效的值，通常通过除以零来触发：

| | `require "bigdecimal"` |

| | `BigDecimal("1.0") / BigDecimal("0.0")` *# => Infinity* |

| | `BigDecimal("0.0") / BigDecimal("0.0")` *# => NaN* |



BigDecimal 还允许你控制数值舍入到有效数字的方式。如果你和我们一样，在学校里被教导要舍入到最接近的数字，并且中间值 5 向上舍入。事实证明，这只是一种惯例，其他惯例同样有价值。你可以通过 `BigDecimal.mode(BigDecimal::ROUND_MODE, [value])` 全局更改舍入模式，其中 `value` 可以是以下之一：

*   `BigDecimal:ROUND_CEILING` — 始终向较大的数字方向舍入。

*   `BigDecimal:ROUND_DOWN` — 始终向零的方向舍入，因此 8.2 舍入为 8。

*   `BigDecimal:ROUND_FLOOR` — 始终向较小的数字方向舍入。

*   `BigDecimal::ROUND_HALF_DOWN` — 舍入到最接近的值；中间值向下舍入。因此 8.5 舍入为 8，这与通常的默认值不同。

*   `BigDecimal::ROUND_HALF_EVEN` — 舍入到最接近的值；中间值舍入到相邻的偶数。因此 8.5 舍入为 8，但 9.5 舍入为 10。这有时被称为“银行家舍入法”。

*   `BigDecimal::ROUND_HALF_UP` — 舍入到最接近的值；中间值向上舍入。这可能是你在学校里学到的默认值。

*   `BigDecimal:ROUND_UP` — 始终远离零的方向舍入，因此 8.2 舍入为 9。

| 为什么银行家采用不同的舍入方式？ |
| --- |
| ![images/aside-icons/info.png](img/info.png) | 如果你正在将一个非常大的数字集合相加，你希望无论在哪里舍入数值，总和都基本相同。使用传统舍入，中间值向上舍入的事实往往会导致舍入后的数字总和高于仅截断值的相同数字集合的总和，使得舍入后的总和不够精确。使用银行家舍入法，中间值数字倾向于大致相等地向上或向下舍入，因此舍入后的数字相对于截断总和没有偏差。 |

## Random 和 SecureRandom

随机数是游戏和密码学安全的重要组成部分，Ruby 提供了几种不同的获取随机数的方法。最简单的方法是 `Kernel#rand(max = 0)`。因为它在 `Kernel` 中，所以你可以随时调用 `rand`。如果你不带参数调用 `rand`，你会得到一个大于或等于零且小于一的伪随机浮点数。如果你带一个参数调用 `rand`，并且该参数是一个大于或等于一的整数，那么你会得到一个大于或等于零且小于该参数的伪随机整数。请注意，这意味着 `rand(1)` 将始终等于 0。

非整数参数使用 `to_i.abs` 进行转换，这意味着负参数将返回正值，浮点参数将被截断。如果 `arg.to_i.abs` 等于零，则 `rand` 恢复到其无参数行为。

如果参数是一个范围，`rand` 返回该范围内的一个值。如果范围的两端都是整数，结果将是一个整数。如果任一端是浮点数，结果也将是浮点数。

通常你可能希望有一个可重复的随机数序列。在测试或调试时，知道随机数在每次运行时都是一致的会很有用。你可以在 Ruby 中使用 `Kernel` 方法 `Kernel#srand(number = Random.new_seed)` 来实现这一点。如果你不带参数调用 `srand`，它会基于操作系统的随机数生成器生成一个种子，但如果你带一个整数参数调用它，它会使用该数字作为种子，然后它将提供一个可复制的随机数流。稍后使用相同的种子将产生相同的数字集合。

Ruby 还为随机数生成器提供了一个面向对象的接口。`Random` 类提供了与 `rand` 相同的功能，但允许你拥有多个流。通过 `require "random/formatter"` 混入的格式化模块，为你提供了一组在 `Random` 上生成结构化随机输出的方法。

你可以通过使用 `Random.new(seed = Random.new_seed)` 创建一个新实例来使用 `Random`，它接受一个可选参数作为种子，正如在 `srand` 中描述的那样。然后你可以使用 `rand` 获取新的随机数（并使用 `seed` 恢复种子）：

| ​ | generator = `Random.new(1234)` |
| --- | --- |
| ​ | generator.`rand` *# => 0.1915194503788923* |
| ​ |  |
| ​ | another_generator = `Random.new(generator.seed)` |
| ​ | another_generator.`rand` *# => 0.1915194503788923* |

`Random#rand(max_or_range = 0)` 方法接受与 `Kernel#rand` 完全相同的参数。如果参数是一个范围，那么你会得到一个值在该范围内的随机数。你还可以使用 `Random#bytes(size)` 方法获取一串随机字节，该方法接受一个参数：字符串的长度。

通过 `require "random/formatter"` 这行代码，你可以将许多有用的方法混入 `Random`。所有这些方法都可以作为类方法使用，例如 `Random.alphanumeric`，或者作为实例方法使用，例如 `x.alphanumeric`。

*   `Random#alphanumeric(length = nil)` — 返回一个仅包含字符 A-Z、a-z 和 0-9 的随机生成字符串。参数是长度，如果省略，默认为 16。

*   `Random#base64(length = nil)` — 返回一个使用 alphanumeric 中的字符以及 +、/ 和 = 生成的随机 base-64 字符串。长度是以字节为单位，而不是字符，因此生成的字符串将比 n 长约 ⅓，因为某些字符少于一个字节。该方法的一个版本，称为 `urlsafe_base64`，使用 - 和 _ 代替 + 和 /。如果传递第二个参数且值为 true，该方法还使用 = 作为填充。

*   `Random#hex(length = nil)` — 返回一个随机十六进制字符串，因此字符是 0-9 和 a-f。生成的字符串长度是参数的两倍（因为长度以字节为单位，每个字符是半字节），默认值仍然是 16（意味着一个 32 字符的字符串）。

*   `Random#random_bytes(length = nil)` — 返回一个随机二进制字符串。长度以字节为单位，默认值为 16。

*   `Random#uuid` — 生成一个 UUID，包含 122 个随机位。它对应于 UUID 规范的第 4 版。

主要 `Random` 类的一个缺点是它被认为不够强大，无法用于真正的密码学用途。密码学安全的随机数生成器稍慢一些，因此 Ruby 将它们放在一个单独的类中，称为 `SecureRandom`，你必须通过 `require "securerandom"` 将其添加到你的应用中。`SecureRandom` 唯一的默认方法是 `SecureRandom#bytes(size)`，但 `SecureRandom` 自动包含格式化器中的方法，因此上一列表中介绍的所有方法都可在 `SecureRandom` 实例上使用。无法指定 `SecureRandom` 实例的种子——大概，这将是不安全的。

## Regexp

`Regexp` 类是 Ruby 中正则表达式的表示。我们在第 8 章 *正则表达式* 中详细讨论了正则表达式的基本语法。这里我们专注于 `Regexp` 类本身的 API，然后介绍一些高级正则表达式语法。

你可以使用字面量语法创建正则表达式，即两个正斜杠，中间是正则表达式，例如 `/.*rb/`。（斜杠内的所有转义序列等都在第 8 章 *正则表达式* 中讨论。）替代分隔符 `%r{...}` 也会创建正则表达式。

方法 `Regexp.new(string, options = 0, timeout: nil)` 使用字符串参数作为模式创建一个新的正则表达式。`options` 参数等同于正则表达式字面量末尾的 i、m、n 或 x 选项，它可以作为包含一个或多个这四个字母的字符串传递。或者，每个字母都有一个常量。按顺序它们是：`Regexp::IGNORECASE`、`Regexp::MULTILINE`、`Regexp::NOENCODING` 和 `Regexp::EXTENDED`。



常量被编码为整数，你可以使用按位或运算符将它们组合起来，例如 `Regexp.new("*.foo", "im")` 或 `Regexp.new("*.foo", Regexp::IGNORECASE | Regexp::MULTILINE)`。实际上，我们认为这可能是 Ruby 中少数几种更紧凑的形式也可能更易读的情况之一。可选的 `timeout:` 参数允许你覆盖类级别的超时设置。如果设置了该参数，当匹配在超时前未完成时，正则表达式引擎会抛出错误。稍后会详细介绍。

你可以使用 `Regexp.new(regexp, timeout: nil)` 复制现有的正则表达式。（你可以传递 `options` 参数，但它会被忽略。）这会创建一个与旧正则表达式相同的新正则表达式，但允许你设置不同的超时值。`Regexp.new` 也有别名 `Regexp.compile`。

你可以使用 `Regexp.union(*patterns)` 组合多个正则表达式——模式可以是模式数组，也可以是位置参数列表。每个模式可以是现有的 `Regexp` 对象或字符串，如果是字符串，则使用 `Regexp.new` 将其转换为 `Regexp`。生成的模式在任一子模式匹配字符串时匹配该字符串。如果 `patterns` 参数为空，`union` 会生成一个无法匹配任何字符串的正则表达式（具体来说，它返回 `/?!/`）。根据官方文档，联合字符串中带括号的捕获组的行为是未定义的，因此你只能使用联合字符串来确定匹配或不匹配，而不能捕获部分匹配。

我们提到了 `timeout` 关键字参数。超时的目的是防止正则表达式匹配导致应用程序停滞。这可能是拒绝服务攻击的一种手段，迫使你的应用程序对长字符串进行复杂的正则表达式匹配。你可以使用 `Regexp.timeout` 和 `Regexp.timeout=(seconds)` 获取和设置以秒为单位的全局超时值。对于单个正则表达式，你可以在创建时使用 `Regexp.new` 的 `timeout:` 键覆盖此值。目前没有单独的设置器（至少还没有）；如果你想更改现有正则表达式的超时，你需要使用 `Regexp.new` 的正则表达式形式进行转换。默认超时为 `nil`，表示没有超时，但如果设置了超时，当匹配正则表达式到字符串的时间超过超时值时，Ruby 会抛出异常。

`Regexp` 类提供了几种不同的方法来将正则表达式与字符串匹配。最推荐的是 `Regexp#match(string, offset = 0) [{|matchdata|}]` 和 `Regexp#match?(string, offset = 0)`。在这两种情况下，主要参数是要匹配的字符串，可选的 `offset` 是匹配算法应开始的字符串索引。这两个方法的一个区别是返回值——`match?` 在匹配时返回布尔值 `true`，否则返回 `false`，而 `match` 在匹配时返回 `MatchData` 对象（参见 ​*MatchData*​），否则返回 `nil`。如果向 `match` 传递一个块，则会使用 `MatchData` 对象调用该块，并返回块的结果。注意，由于 `match` 在负结果时返回 `nil`，因此它可以用作布尔子句，因为 `nil` 会被评估为假值。

`=~` 运算符实现为 `Regex#=~(string)`，如果匹配则返回匹配开始的整数索引，否则返回 `nil`。相反的运算符 `!~` 没有单独的方法定义；Ruby 只是反转 `=~` 的布尔结果。注意 `=~` 和 `match` 都会更新存储最后匹配的正则表达式值的 Ruby 全局变量集，但 `match?` 不会。你也可以使用类方法 `Regexp.last_match` 获取最后匹配的正则表达式的值。

`Regexp#===` 案例相等运算符的行为本质上类似于 `match?`。如果字符串匹配正则表达式，则返回 `true`，否则返回 `false`。区别在于，如果参数不是字符串，`match?` 会抛出错误，而 `===` 在这种情况下只返回 `false`。

正则表达式有一个相等运算符 `Regexp#==` 或 `Regexp#eql?`，如果两个表达式具有相同的源、可选标志和编码，则返回 `true`。

`Regexp` 的一些方法允许你读取有关正则表达式的一些信息。你可以使用 `Regexp#source` 恢复表达式的源字符串，该字符串返回带有正则表达式转义字符的字符串，但排版转义字符已被评估。方法 `Regexp#to_s` 和 `Regexp#inspect` 都返回源字符串的略有不同的版本。`to_s` 版本专门设计为传递回 `Regexp.new`。类方法 `Regexp#escape(string)`（别名 `Regexp#quote`）返回一个转义正则表达式中具有意义的字符的字符串：

| ​  | r = ​*/ru+by\x10\//ix*​ |

| ​  | r.​**source**​ ​*# => "ru+by\\x10/"*​ |

| ​  | r.​**inspect**​ ​*# => "/ru+by\\x10\\//ix"*​ |

| ​  | r.​**to_s**​ ​*# => "(?ix-m:ru+by\\x10\\/)"*​ |

| ​  | Regexp.​**escape**​(​*"+*?"*​) ​*# => "\\+\\*\\?"*​ |

如果你的正则表达式使用命名捕获，`Regexp#names` 返回捕获名称的数组，然后可以用作任何结果 `MatchData` 对象的键。方法 `Regexp#named_captures` 返回一个哈希，其中键是命名捕获的名称，值是正则表达式中映射到该名称的所有整数索引的数组。因此，表达式中的第一个命名捕获获得值 `[1]`，依此类推，如果命名捕获在正则表达式中重复，则数组会获得多个元素。在这两种方法中，如果没有命名捕获，结果是空数据对象。

你可以使用 `Regexp#options` 从正则表达式获取选项标志，该方法返回选项标志常量的组合位整数。这里最重要的三个常量是 `i`、`m` 和 `x`，还有几个其他常量匹配编码或组行为。将这三个选项转换为有用字符串的部分方法可能如下所示：

[built_in_data/options.rb](http://media.pragprog.com/titles/ruby5/code/built_in_data/options.rb)

```ruby
class Regexp
  OPTION_MAP = {IGNORECASE => "i", EXTENDED => "x", MULTILINE => "m"}

  def option_string
    option_bits = options
    OPTION_MAP.map do |bit, string|
      ((option_bits & bit) > 0) ? string : nil
    end.compact.join
  end
end
```

### MatchData

`MatchData` 类是使用 `match` 将正则表达式与字符串进行比较时返回的类，该类包含有关结果匹配的所有数据。`MatchData` 最常用的方法可能是通过 `MatchData[]` 进行方括号访问。方括号内的参数是以下之一：

*   一个整数。索引 `0` 对应于字符串的整个匹配部分，索引 `1` 对应于字符串的第一个捕获部分，更高的数字匹配后续捕获。如果索引高于匹配数，则返回 `nil`。负索引从最后一个捕获向零索引工作。

*   一个字符串或符号名称。返回的值是结果匹配中的匹配命名捕获，如果不存在这样的命名捕获，则为 `nil`。

*   两个用逗号分隔的整数。在这种情况下，你获得与字符串和数组相同的起始索引和长度行为。起始索引可以是 `0`，结果值不超过实际数据（它不会用 `nil` 或类似内容填充）。

*   一个整数范围。在这种情况下，你获得对应于范围内整数索引的索引子集，同样，结果在实际数据的长度处截断。



你也可以通过 `MatchData#match(value)` 来获取整数或名称行为，但负索引、整数对和范围在 `match` 方法中不起作用。`MatchData#match_length(value)` 方法接受一个整数、字符串或符号参数，并返回匹配数据中对应于该参数的部分的长度；如果不存在这样的匹配，则返回 `nil`。

`MatchData#values_at(*indexes)` 方法则更为灵活。它接受任意数量的索引，并返回每个索引处匹配值的数组。参数可以是字符串、符号、整数（包括负整数）和范围。最终结果会被扁平化，这意味着范围参数不会在输出中产生子数组。

还有其他方式可以获取数据。`MatchData#matches` 以数组形式返回所有位置匹配，这意味着它等同于 `match[1..]`。该方法有一个别名 `MatchData#deconstruct`，这意味着你可以在模式匹配表达式中将 `MatchData` 对象用作模式。另一个模式匹配 API 方法 `MatchData#deconstruct_keys` 也存在，它返回一个哈希，其中所有命名捕获组的名称作为符号键，其匹配内容作为值。`MatchData#to_a` 方法以数组形式返回所有匹配，包括位于索引 0 的整个匹配。`MatchData#size` 方法（别名为 `MatchData#length`）给出捕获数组的长度。`MatchData#to_s` 方法给出整个匹配，这意味着它等同于 `match[0]`。你可以通过 `MatchData#named_captures` 获取所有命名捕获组的哈希——键是每个捕获组的符号名称，值是匹配的相关部分。如果你只想要捕获组的名称，`MatchData#names` 会提供该列表。

你可以通过 `MatchData#regexp` 重新创建原始匹配，它返回用于创建匹配数据的正则表达式；以及 `MatchData#string`，它返回匹配中的整个原始字符串，包括未匹配的部分。原始字符串的这些部分可以通过 `MatchData#pre_match`（返回匹配之前的部分）和 `MatchData#post_match`（返回匹配之后的部分）来检索。如果匹配到达原始字符串的边界，这两个方法都返回空字符串。因此，对于给定的匹配数据对象，`match.string = match.pre_match + match[0] + match.post_match`。

`MatchData#begin(value = 0)` 方法返回匹配在原始字符串中起始位置的整数索引。如果未传递参数，则使用索引 0 的整个匹配；否则，使用与参数对应的子匹配。`MatchData#end(value = 0)` 方法返回匹配在原始字符串中结束位置的整数索引。

匹配数据对象将 `==` 和 `eql?` 定义为别名，如果两个匹配数据具有相同的正则表达式和字符串，因此推测具有相同的匹配集，则返回 true。

### 正则表达式扩展

Ruby 使用 Onigmo 正则表达式库，这是 Oniguruma 正则表达式引擎的扩展。^([[50]](#f_0205.xhtml_FOOTNOTE-50)[[51]](#f_0205.xhtml_FOOTNOTE-51)) Onigmo 提供了许多超出传统 Unix 正则表达式的扩展。这些扩展大多写在起始字符 `(?` 和结束字符 `)` 之间。括起这些扩展的括号是分组，但它们不一定生成反向引用——这意味着它们不一定设置 `\1`、`$1` 等的值。

序列 `(?#COMMENT)` 在模式中插入注释。在模式匹配期间，内容会被忽略。为复杂的正则表达式添加注释，就像为其他复杂代码添加注释一样有用。

符号 `(?:EXPRESSION)` 将括号内的子表达式变成一个不生成反向引用的分组。当你需要对一组构造进行分组，但又不想让该分组设置 `$1` 或其他变量的值时，这可能很有用。在下面的示例中，两种模式都匹配一个日期，其中月、日、年之间用冒号或斜杠分隔。第一种形式将分隔符字符（可以是斜杠或冒号）存储在 `$2` 和 `$4` 中，但第二种模式使用 `(?:` 来避免将分隔符存储在外部变量中：

| ​ | `date = "12/25/2022"` |
| --- | --- |
| ​ |  |
| ​ | `date =~ %r{(\d+)(/|:)(\d+)(/|:)(\d+)}` |
| ​ | `[$1,$2,$3,$4,$5] # => ["12", "/", "25", "/", "2022"]` |
| ​ |  |
| ​ | `date =~ %r{(\d+)(?:/|:)(\d+)(?:/|:)(\d+)}` |
| ​ | `[$1,$2,$3] # => ["12", "25", "2022"]` |

### 使用动态正则表达式

有时你可能只想在匹配的子字符串之前或之后跟有其他模式时才匹配该模式。也就是说，你想为匹配设置一些上下文，但又不想将该上下文作为匹配的一部分捕获。

例如，你可能想匹配字符串中每个后面跟着逗号的单词，但又不想让逗号成为匹配的一部分。这里你可以使用一个名称巧妙的零宽度正向先行断言扩展，即 `(?=EXPRESSION)`。此扩展在此处匹配 `EXPRESSION` 但不消耗它——你可以前瞻匹配的上下文，而不会影响像 `$&` 这样的神奇匹配变量。在这个例子中，我们将使用 `String#scan` 来挑选出后面跟着逗号的单词：

| ​ | `str = "red, white, and blue"` |
| --- | --- |
| ​ | `str.scan(/[a-z]+(?=,)/) # => ["red", "white"]` |

你也可以使用零宽度正向后行断言 `(?<=EXPRESSION)` 在模式之前进行匹配。这让你可以在不影响 `$&` 的情况下查找匹配上下文之前的字符。以下示例匹配字母 `dog`，但仅当它们前面是字母 `hot` 时才匹配：

| ​ | `show_regexp("seadog hotdog", /(?<=hot)dog/) # => seadog hot->dog<-` |
| --- | --- |

值得注意的是，虽然这些复杂的正则表达式功能强大，但它们可能难以阅读，而且你通常可以通过将更简单的正则表达式与过滤代码结合使用来获得类似的效果。

对于后行断言扩展，`EXPRESSION` 必须是固定长度，或者由一组固定长度的备选项组成。因此 `(?<=aa)` 和 `(?<=aa|bbb)` 是有效的，但 `(?<=a+b)` 无效。

这两种形式都有否定版本，`(?!EXPRESSION)` 和 `(?<!EXPRESSION)`，当目标字符串中不存在上下文时，它们为真。

`\K` 序列与回溯有关。如果包含在模式中，它不会影响匹配过程。但是，当 Ruby 将整个匹配字符串存储到 `$&` 时，它只存储 `\K` 右侧的文本：

| ​ | `show_regexp("thx1138", /[a-z]+\K\d+/) # => thx->1138<-` |
| --- | --- |

### 控制回溯

假设你被要求解决这样一个问题：在字符串中搜索一个 `X` 字符序列，且该序列后面不直接跟有 `O`。你知道一串 `X` 可以表示为 `X+`，并且你可以使用先行断言来检查它后面是否没有 `O`，于是你编写了模式 `/(X+)(?!O)/`。让我们试试看。

这匹配了：

| ​ | `re = /(X+)(?!O)/` |
| --- | --- |
| ​ | `re.match("test XXXY")[0] # => "XXX"` |

但是，不幸的是，这个也匹配了，尽管匹配结果略有不同：

| ​ | `re = /(X+)(?!O)/` |
| --- | --- |
| ​ | `re.match("test XXXO")[0] # => "XX"` |



为什么第二次匹配成功了？嗯，正则表达式引擎在模式中看到了`X+`，于是愉快地吞掉了字符串中所有的`X`。接着它看到了模式`(?!O)`，表示现在不应该看到`O`。不幸的是，它看到的正是`O`，所以匹配没有成功。但引擎并没有放弃。不，先生！相反，它说：“也许我吞掉字符串中每一个`X`是错的。让我们试试少吞一个，看看会发生什么。”这被称为回溯——当匹配失败时，引擎会回退并尝试另一种匹配方式。在这种情况下，通过回溯一个字符，它现在发现自己正看着字符串中的最后一个`X`（即最后一个`O`之前的那个）。而那个`X`不是`O`，所以负向前瞻成功了，模式匹配上了。看看上一个程序的输出：第一次匹配中有三个`X`，但第二次只有两个。

但这并不是我们正则表达式的本意。一旦它找到一串`X`，这些`X`就应该被视为一个整体。我们不希望这个序列被拆分，只留下最后一个`X`作为模式的终止符。我们可以通过告诉 Ruby 在找到一串`X`后不要回溯来实现这种行为。有几种方法可以做到这一点。

序列`(?>EXPRESSION)`在第一个正则表达式内嵌套了一个独立的正则表达式。当遇到该表达式时，它会锚定在当前的匹配位置。如果它消耗了字符，这些字符将不再对更高级别的正则表达式可用。这种被称为原子分组的结构因此抑制了回溯。

让我们用之前的代码试试，将`X`集合设为原子分组。

这个仍然有效：

```ruby
re = /((?>X+))(?!O)/
re.match("test XXXY")[0] # => "XXX"
```

但现在这个不行了：

```ruby
re = /((?>X+))(?!O)/
re.match?("test XXXO") # => false
```

而这个会找到第二串`X`：

```ruby
re = /((?>X+))(?!O)/
re.match("test XXXO XXXXY")[0] # => "XXXX"
```

你也可以通过使用第三种重复形式来控制回溯。我们已经见过贪婪重复，如`EXPRESSION+`，以及懒惰重复，如`EXPRESSION+?`。第三种形式被称为占有式。你通过在重复字符后加一个加号来编码它，如`EXPRESSION++`。它的行为就像贪婪重复一样，尽可能多地消耗字符串。但一旦消耗了，字符串的那部分就永远不能被模式重新检查——正则表达式引擎无法回溯过占有式限定符。这意味着我们也可以将代码写成这样：

```ruby
re = /(X++)(?!O)/
re.match("test XXXY")[0] # => "XXX"
re.match?("test XXXO") # => false
re.match("test XXXO XXXXY")[0] # => "XXXX"
```

### 反向引用和命名匹配

在模式中，序列`\n`（其中`n`是数字）、`\k’n'`和`\k<n>`都引用第`n`个捕获的子模式。这些引用可以在模式的后面使用。因此，表达式`/(...)\1/`匹配六个字符，其中`(...)`捕获的前三个字符与`\1`引用的后三个字符相同。

你不必通过编号来引用匹配，而是可以给它们命名，然后引用这些名称。子模式使用以下语法之一进行命名：`(?<name>...)`或`(?’name’...)`。然后你可以使用`\k<name>`或`\k’name’`来引用这些命名的捕获。

例如，以下展示了匹配时间范围（格式为`hh:mm-hh:mm`）的不同方式，其中范围两侧的小时相同：

```ruby
# [tut_regexp/named_backreference_1.rb](http://media.pragprog.com/titles/ruby5/code/tut_regexp/named_backreference_1.rb)
same = "12:15-12:45"
differ = "12:45-13:15"

# 使用编号反向引用
same =~ /(\d\d):\d\d-\1:\d\d/ # => 0
differ =~ /(\d\d):\d\d-\1:\d\d/ # => nil

# 使用命名反向引用
same =~ /(?<hour>\d\d):\d\d-\k<hour>:\d\d/ # => 0
differ =~ /(?<hour>\d\d):\d\d-\k<hour>:\d\d/ # => nil
```

负的反向引用编号从它们使用的位置开始向后计数，因此它们是相对的，而不是绝对的编号。

以下模式匹配四个字母的回文（正读反读都一样的单词）：

```ruby
# [tut_regexp/named_backreference_2.rb](http://media.pragprog.com/titles/ruby5/code/tut_regexp/named_backreference_2.rb)
"abab" =~ /(.)(.)\k<-1>\k<-2>/ # => nil
"abba" =~ /(.)(.)\k<-1>\k<-2>/ # => 0
```

你可以使用`\g<name>`或`\g<number>`来调用命名的子模式。请注意，这会重新执行子模式中的匹配，这与`\k<name>`不同，后者匹配子模式所匹配的内容：

```ruby
# [tut_regexp/named_backreference_3.rb](http://media.pragprog.com/titles/ruby5/code/tut_regexp/named_backreference_3.rb)
re = /(?<color>red|green|blue) \w+ \g<color> \w+/
re =~ "red sun blue moon" # => 0
re =~ "red sun white moon" # => nil
```

你可以递归地使用`\g`，在模式内部调用自身。以下代码匹配花括号正确嵌套的字符串：

```ruby
re = /
  \A
  (?<brace_expression>
    {
    (
    [^{}] # 除花括号外的任何字符
    | # ...或...
    \g<brace_expression> # 嵌套的花括号表达式
    )*
    }
  )
  \Z
/x
```

我们使用`x`选项来允许我们用大量空格编写表达式，这使其更容易理解。我们还像缩进 Ruby 代码一样缩进它。我们还可以使用 Ruby 风格的注释来记录棘手的部分。你可以这样理解这个正则表达式：一个花括号表达式由一个左花括号、零个或多个字符或花括号表达式的序列，以及一个右花括号组成。

#### 嵌套组

能够递归调用子模式意味着反向引用可能会变得棘手。Ruby 通过让你引用特定递归层级的命名或编号组来解决这个问题——添加`+n`或`-n`来表示相对于当前层级的给定层级的捕获。

以下是来自 Oniguruma 速查表的一个匹配回文的例子：

```ruby
/\A(?<a>|.|(?:(?<b>.)\g<a>\k<b+0>))\z/
```

这很难阅读，所以让我们展开它：

```ruby
# [tut_regexp/palindrome_re.rb](http://media.pragprog.com/titles/ruby5/code/tut_regexp/palindrome_re.rb)
palindrome_matcher = /
  \A
  (?<palindrome>
    # 空，或
    | . # 单个字符，或
    | (?: # x <palindrome> x
    (?<some_letter>.)
    \g<palindrome>
    \k<some_letter+0>
    )
  )
  \z
/x
palindrome_matcher.match "madam" # => madam
palindrome_matcher.match "m" # => m
palindrome_matcher.match "adam" # =>
```

回文是一个空字符串、一个包含单个字符的字符串，或者一个字符后跟一个回文，然后是同一个字符。符号`\k<some_letter+0>`表示在内部回文末尾匹配的字母将与开头的字母相同。但在嵌套内部，不同的字母可能包裹内部的回文。

#### 条件组

假设你正在验证一份宴会参与者名单：

```ruby
"Mr Jones and Sally",
"Mr Bond and Ms Moneypenny",
"Samson and Delilah",
"Dr Jekyll and himself",
"Ms Hinky Smith and Ms Jones",
"Dr Wood and Mrs Wood",
"Thelma and Louise"
```



规则是，如果列表中的第一个人有头衔，那么第二个人也应该有。这意味着此列表中的第一行和第四行是无效的。

我们可以从一个模式开始，匹配一个带有可选头衔和姓名的行。当我们找到两边都有空格的单词 `and` 时，就知道姓名结束了。由于我们使用了 `x` 修饰符，正则表达式引擎会忽略空格以允许我们改变正则表达式的布局，因此我们需要明确标识出我们正在匹配的空格。

| ​ | `re = %r{ (?:(Mrs &#124; Mr &#124; Ms &#124; Dr )*​​*\s*​​*)? (.*?)* ​​*\s*​​ *and* ​​*\s*​​ }x` |
| --- | --- |
| ​ | `"Mr Bond and Ms Monneypenny"`.**match**(`re`).**captures** `# => ["Mr", "Bond"]` |
| ​ | `"Samson and Delilah"`.**match**(`re`).**captures** `# => [nil, "Samson"]` |

让我们再试一次。我们使用了 `x`（扩展）选项来定义正则表达式，这样我们就可以包含空格。我们还在定义可选头衔后跟空格的组上使用了 `?:` 修饰符。这可以防止该组被捕获到 `$1` 中。然而，我们使用了一个嵌套组来仅捕获头衔部分。

所以现在我们需要匹配第二个姓名。我们可以从与第一个相同的代码开始：

| ​ | `re = %r{` |
| --- | --- |
| ​ | `(?:(Mrs &#124; Mr &#124; Ms &#124; Dr )*​​*\s*​​*)? (.*?)*` |
| ​ | `​​*\s*​​ *and* ​​*\s*` |
| ​ | `(?:(Mrs &#124; Mr &#124; Ms &#124; Dr )*​​*\s*​​*)? (.+)*` |
| ​ | `}x` |
| ​ | `"Mr Bond and Ms Monneypenny"`.**match**(`re`).**captures** `# => ["Mr", "Bond", "Ms",` |
| ​ | `# .. "Monneypenny"]` |
| ​ | `"Samson and Delilah"`.**match**(`re`).**captures** `# => [nil, "Samson", nil,` |
| ​ | `# .. "Delilah"]` |

在继续之前，让我们使用命名组来清理重复部分：

[tut_regexp/attendee_validator_1.rb](http://media.pragprog.com/titles/ruby5/code/tut_regexp/attendee_validator_1.rb)

| ​ | `re = %r{` |
| --- | --- |
| ​ | `(?:(?<title>Mrs &#124; Mr &#124; Ms &#124; Dr )*​​*\s*​​*)? (.*?)*` |
| ​ | `​​*\s*​​ *and* ​​*\s*` |
| ​ | `(*​​*\g*​​*<title>*​​*\s*​​*)? (.+)*` |
| ​ | `}x` |
| ​ | `match_data = re.`**match**`("Mr Bond and Ms Monneypenny")` |
| ​ | `match_data[0]` `# => "Mr Bond and Ms Monneypenny"` |
| ​ | `match_data[`:title`]` `# => "Ms"` |
| ​ | |
| ​ | `second_match = re.`**match**`("Samson and Delilah")` |
| ​ | `second_match[0]` `# => "Samson and Delilah"` |
| ​ | `second_match[`:title`]` `# => nil` |

但这段代码也会匹配第一个姓名有头衔而第二个没有的行：

[tut_regexp/attendee_validator_2.rb](http://media.pragprog.com/titles/ruby5/code/tut_regexp/attendee_validator_2.rb)

| ​ | `re = %r{` |
| --- | --- |
| ​ | `(?:(?<title>Mrs &#124; Mr &#124; Ms &#124; Dr )*​​*\s*​​*)? (.*?)*` |
| ​ | `​​*\s*​​ *and* ​​*\s*` |
| ​ | `(*​​*\g*​​*<title>*​​*\s*​​*)? (.+)*` |
| ​ | `}x` |
| ​ | `match_data = re.`**match**`("Mr Smith and Sally")` |
| ​ | `match_data[0]` `# => "Mr Smith and Sally"` |
| ​ | `match_data[`:title`]` `# => "Mr"` |

我们需要在第一个测试匹配时，使第二个头衔测试成为强制性的。这就是条件子模式的用武之地。

语法 `(?(n)subpattern)` 仅在先前的组号 `n` 也匹配时才应用子模式匹配。你也可以使用以下任一语法测试命名组：`(?(<name>)subpattern)` 或 `(?('name')subpattern)`。

在我们的例子中，我们希望在第一个头衔存在时应用第二个头衔的测试。第一个头衔由名为 `title` 的组匹配，因此条件组看起来像 `(?<title>…)`：

[tut_regexp/attendee_validator_3.rb](http://media.pragprog.com/titles/ruby5/code/tut_regexp/attendee_validator_3.rb)

| ​ | `re = %r{` |
| --- | --- |
| ​ | `(?:(?<title>Mrs &#124; Mr &#124; Ms &#124; Dr )*​​*\s*​​*)? (.*?)*` |
| ​ | `​​*\s*​​ *and* ​​*\s*` |
| ​ | `(?(<title>)*​​*\g*​​*<title>*​​*\s*​​*) (.+)*` |
| ​ | `}x` |
| ​ | `match_data = re.`**match**`("Mr Smith and Sally")` |
| ​ | `match_data[0]` `# => "Mr Smith and Sally"` |
| ​ | `match_data[`:title`]` `# => nil` |

这没有成功——匹配在我们预期失败时却成功了。这是因为正则表达式应用了回溯。它匹配了可选的第一个姓名、`and`，然后被告知要匹配第二个头衔（因为组 1 匹配了第一个）。没有第二个头衔，所以匹配失败了。但引擎没有停止，而是回溯去探索其他可能性。

它注意到第一个头衔是可选的，于是尝试再次匹配整个模式，这次跳过了头衔。它成功地使用 `(.*?)` 组匹配了 `Mr Smith`，并使用第二个姓名组匹配了 `Sally`。所以我们想告诉它永远不要回溯第一个姓名——一旦在那里找到了头衔，就必须使用它。`(?>…)` 来救援了：

[tut_regexp/attendee_validator_4.rb](http://media.pragprog.com/titles/ruby5/code/tut_regexp/attendee_validator_4.rb)

| ​ | `re = %r{` |
| --- | --- |
| ​ | `^(?>` |
| ​ | `(?:(?<title>Mrs &#124; Mr &#124; Ms &#124; Dr )*​​*\s*​​*)? (.*?)*` |
| ​ | `​​*\s*​​ *and* ​​*\s*` |
| ​ | `)*` |
| ​ | `(?(<title>)*​​*\g*​​*<title>*​​*\s*​​*) (.+)*` |
| ​ | `}x` |
| ​ | `match_data = re.`**match**`("Mr Smith and Sally")` |
| ​ | `match_data` `# => nil` |
| ​ | |
| ​ | `successful_match = re.`**match**`("Mr Smith and Ms Sally")` |
| ​ | `successful_match[0]` `# => "Mr Smith and Ms Sally"` |
| ​ | `successful_match[`:title`]` `# => "Ms"` |

匹配如预期失败了，但当我们给 Sally 添加一个头衔时，它就成功了。请注意，头衔命名组只获取两个值中的最后一个，对于我们的目的来说，这没什么大问题，但在其他情况下可能会引起问题。

让我们在我们的列表上试试这个：

[tut_regexp/validate_attendees.rb](http://media.pragprog.com/titles/ruby5/code/tut_regexp/validate_attendees.rb)

| ​ | `NAMES = [` |
| --- | --- |
| ​ | `"Mr Jones and Sally",` |
| ​ | `"Mr Bond and Ms Moneypenny",` |
| ​ | `"Samson and Delilah",` |
| ​ | `"Dr Jekyll and himself",` |
| ​ | `"Ms Hinky Smith and Ms Jones",` |
| ​ | `"Dr Wood and Mrs Wood",` |
| ​ | `"Thelma and Louise"` |
| ​ | `]` |
| ​ | |
| ​ | `NAMES.`**each**` `**do**` &#124;line&#124;` |
| ​ | `re = %r{ ^(?>` |
| ​ | `(?:(?<title>Mrs &#124; Mr &#124; Ms &#124; Dr )*​​*\s*​​*)? (.*?)* ​​*\s*​​ *and* ​​*\s*` |
| ​ | `)*` |
| ​ | `(?(<title>)*​​*\g*​​*<title>*​​*\s*​​*) (.+)*` |
| ​ | `}x` |
| ​ | `if` `line.`**match?**`(`re`)` |
| ​ | `puts("VALID: #{line}")` |
| ​ | `else` |
| ​ | `puts("INVALID: #{line}")` |
| ​ | `end` |
| ​ | `end` |

*输出：*

| ​ | INVALID: Mr Jones and Sally |
| --- | --- |
| ​ | VALID: Mr Bond and Ms Moneypenny |
| ​ | VALID: Samson and Delilah |
| ​ | INVALID: Dr Jekyll and himself |
| ​ | VALID: Ms Hinky Smith and Ms Jones |
| ​ | VALID: Dr Wood and Mrs Wood |
| ​ | VALID: Thelma and Louise |

#### 条件中的备选项

正如电视购物广告所说，“但是等等！还有更多！”条件子模式也可以有一个 else 子句。

| ​ | `(?(group_id) `**true**`-pattern &#124; fail-pattern )` |
| --- | --- |

如果指定的组之前匹配成功，则应用 true 模式。如果失败，则应用 fail 模式。

这是一个处理红球和蓝球或红桶和蓝桶的正则表达式。规则是球和桶的颜色必须不同。

| ​ | `re = %r{(?:(red)&#124;blue) ball and (?(1)blue&#124;red) bucket}` |
| --- | --- |
| ​ | |
| ​ | `re.`**match?**`("red ball and blue bucket")` `# => true` |
| ​ | `re.`**match?**`("blue ball and red bucket")` `# => true` |
| ​ | `re.`**match?**`("blue ball and blue bucket")` `# => false` |

如果第一个组（`red` 备选项）匹配，则条件子模式为 `blue`，否则为 `red`。

### 命名子程序



有一种技巧允许我们在正则表达式内部编写子程序。回顾一下，我们可以使用 `\g<name>` 调用命名组，并使用 `(?<name>...)` 定义该组。通常，组的定义本身会在执行模式时作为匹配的一部分。但是，如果你在组后添加后缀 `{0}`，它表示“该组匹配零次”，因此该组在首次遇到时不会被执行。

在这个例子中，我们使用这个技巧预先命名所有子组，然后使用命名版本来构建最终的匹配：

[tut_regexp/named_subroutines.rb](http://media.pragprog.com/titles/ruby5/code/tut_regexp/named_subroutines.rb)

```ruby
sentence = %r{
  (?<subject> cat | dog | gerbil ){0}
  (?<verb> eats | drinks| generates ){0}
  (?<object> water | bones | PDFs ){0}
  (?<adjective> big | small | smelly ){0}
  (?<opt_adj> (\g<adjective>\s*)? ){0}

  The\s\g<opt_adj>\g<subject>\s\g<verb>\s\g<opt_adj>\g<object>
}x

md = sentence.match("The cat drinks water")
puts "The subject is #{md[:subject]} and the verb is #{md[:verb]}"

md = sentence.match("The big dog eats smelly bones")
puts "The last adjective in the second sentence is #{md[:adjective]}"

sentence =~ "The gerbil generates big PDFs"
puts "And the object in the last sentence is #{$~[:object]}"
```

*输出：*

```
The subject is cat and the verb is drinks
The last adjective in the second sentence is smelly
And the object in the last sentence is PDFs
```

### 设置选项

我们之前看到，你可以控制 `\b`、`\d`、`\s` 和 `\w`（以及它们的否定形式）匹配的字符。为此，我们在模式中嵌入了像 `(?u)` 这样的序列。该序列在正则表达式引擎内部设置一个选项。

我们还在本章开头看到，你可以在正则表达式字面量的末尾添加一个或多个选项 `i`（不区分大小写）、`m`（多行）和 `x`（允许空格）。你也可以在模式本身内设置这些选项。它们使用 `(?i)`、`(?m)` 和 `(?x)` 来设置。你也可以在这三个选项前加上减号来禁用它们。

以下是可用选项的完整列表：

| 选项 | 描述 |
| --- | --- |
| `(?adimux)` | 开启相应的选项。如果在组内使用，效果仅限于该组。 |
| `(?-imx)` | 关闭 `i`、`m` 或 `x` 选项。 |
| `(?adimux:re)` | 为 _re_ 开启该选项。 |
| `(?-imx:re)` | 为 `re` 关闭该选项。 |

## 字符串

字符串可能是 Ruby 中最常用的数据类型，其强大而广泛的 API 证明了这一点。以下是一些最有用和最有趣的字符串方法。

### 查找字符串信息

字符串的长度可以通过 `String#length` 或 `String#size` 方法访问，它们是彼此的别名。长度以字符为单位，由当前编码决定。你可以使用 `String#bytesize` 方法获取以字节为单位的长度。如果字符串长度为零，`String#empty?` 方法返回 true。

如果你想知道一个给定字符在字符串中使用了多少次，可以使用 `String#count(*selectors)`。如果你传递单个字符，它的工作方式如你所料，但如果你传递一个更长的字符串或多个字符串，它会变得有点令人困惑，如下例所示：

```ruby
"Banana bread".count("b") # => 1
"Banana bread".count("ba") # => 5
"Banana bread".count("bad", "a") # => 4
```

`count` 的参数称为字符选择器。多字符字符串选择器匹配其中包含的任何字符。例如，参数 `ba` 会查找所有是 `b` 或 `a` 的字符的计数。字符选择器可以使用连字符表示字符范围，使用脱字符来反转选择：

```ruby
"Banana bread".count("a-d") # => 6
"Banana bread".count("^ba") # => 7
```

`count` 方法可以接受多个这样的选择器作为参数，在这种情况下，一个字符需要是所有选择器的一部分才能被计数。在我们的 `"Banana bread".count("bad", "a")` 示例中，`bad` 和 `a` 只与 `a` 重叠，所以我们得到 `a` 的计数。

### 测试字符串内容

确定字符串是否包含特定内容的最通用方法是使用 `String#index(substring_or_regex, offset = 0)` 方法。`index` 方法接受一个参数，该参数可以是字符串或正则表达式。它返回接收者中与参数匹配的第一个位置的索引，如果不存在匹配则返回 `nil`：

```ruby
"The pickaxe book".index("ck") # => 6
"The pickaxe book".index(/\s/) # => 3
"The pickaxe book".index("z") # => nil
```

可选的第二个参数是一个索引。如果索引是正整数，它返回该索引之后的第一个匹配项。如果索引是负整数，`index` 仍然返回索引之后的第一个匹配项，但它从字符串末尾开始计算索引：

```ruby
"The pickaxe book".index("e") # => 2
"The pickaxe book".index("e", 4) # => 10
"The pickaxe book".index("e", -7) # => 10
```

在最后一行中，搜索从索引 `-7` 开始，即距离字符串末尾七个字符，但随后它移动到字符串末尾并返回第二个 `e` 的索引。

如果你想获取字符串中最后一个匹配元素的索引，请使用 `String#rindex(substring_or_regex, offset = self.length)` 方法。`rindex` 的第一个参数行为完全相同，只是返回值基于最后一个匹配项。对于正则表达式，最后一个匹配项意味着“在字符串中尽可能晚地开始”，而不是“在字符串中尽可能晚地结束”。

```ruby
"The pickaxe book".index("e") # => 2
"The pickaxe book".rindex("e") # => 10
"The pickaxe book".rindex(/o.*/) # => 14
```

`rindex` 的索引参数行为略有不同。它们界定了搜索的结束点，也就是说，它们指示了结果在返回 `nil` 之前可以拥有的最大索引。正参数直接指示最大索引，而负参数则基于将负偏移量添加到字符串长度来暗示最大索引：

```ruby
"The pickaxe book".rindex("e") # => 10
"The pickaxe book".rindex("e", 2) # => 2
"The pickaxe book".rindex("e", 4) # => 2
"The pickaxe book".rindex("e", 8) # => 2
"The pickaxe book".rindex("e", -7) # => 2
```

如果你只想要一个关于子字符串是否存在的布尔值是/否，可以使用 `String#include?(substring)`，它只接受一个字符串参数，如果参数在字符串中则返回 true，否则返回 false。对于正则表达式，你可以使用 `String#match?(regex)` 来获得相同的行为：

```ruby
"The pickaxe book".include?("e") # => true
"The pickaxe book".include?("z") # => false
"The pickaxe book".match?(/o{2}/) # => true
```




如果你特别想测试字符串的开头或结尾，可以使用 `String#start_with?(*string_or_regex)` 或 `String#end_with?(*string)`。有点奇怪的是，这两个方法接受的参数集不同。`start_with?` 方法接受一个或多个字符串或正则表达式，如果字符串的开头与任何一个参数匹配，则返回 true。`end_with?` 方法类似，但不接受正则表达式参数：

| ​ | ​`"The pickaxe book"`.**start_with?**(`"e"`) ​*# => false*​ |
| ​ | ​`"The pickaxe book"`.**start_with?**(`"T"`) ​*# => true*​ |
| ​ | ​`"The pickaxe book"`.**start_with?**(`/[A-Z]/`) ​*# => true*​ |
| ​ | ​`"The pickaxe book"`.**end_with?**(`"k"`) ​*# => true*​ |
| ​ | ​`"The pickaxe book"`.**end_with?**(`"k"`, `"q"`) ​*# => true*​ |

### 获取子字符串

在 Ruby 的库中，字符串的子字符串有时被称为切片。从字符串中获取切片最常用的方法是使用方括号。方括号内可以使用五种类型的参数：

*   单个整数索引，如 `"abcdefg"[3]` 或 `"abcdefg"[-3]`。索引为零将返回字符串的第一个字符，正数将返回从左边开始该索引处的字符串，因此 `"abcdefg"[3]` 是 `d`。负数将返回从右边开始的索引，`-1` 是字符串的最后一个字符，因此 `"abcdefg"[-3]` 是 `e`。

*   范围，如 `"abcdefg"[1..3]`。这返回从范围的起始索引开始到范围的结束索引结束的子字符串。如果范围的两部分都是正数，则与范围中数字对应的索引相同。但负数对应于字符串末尾的索引，因此 `"abcdefg"[4..-1]` 返回 `"efg"`，因为 `e` 是索引 `4` 处的字符，`g` 是索引 `-1` 处的字符，即最后一个字符。半开范围也有效，因此 `"abcdefg"[..-2]` 返回除最后一个字符外的所有内容，而 `"abcdefg"[3..]` 返回从索引 `3` 开始的所有内容。如果范围的两端都在字符串之外，结果是空字符串。如果范围的两端相对于字符串的顺序错误（如 `4..2`），你也会得到一个空字符串。

*   两个参数表示索引和长度，如 `"abcdefg"[1, 3]`。这给你从给定索引开始、给定长度的子字符串，在这种情况下是 `bcd`。有几个特殊情况。如果长度超出字符串的末尾，你只会得到直到字符串末尾的字符——你不会得到一堆空白填充之类的东西。如果长度为零或索引正好匹配字符串的末尾，你会得到一个空字符串。如果长度为负数或索引大于字符串的长度，你会得到 `nil`。

*   参数可以是正则表达式，如 `"abcdefg"[/d.*/]`。在这种情况下，你得到第一个匹配项，因此方括号语法等同于 `"abcedfg".match(/d.*/)`，但这里的方括号更令人困惑。如果没有匹配项，返回值是 `nil`。第二个参数是可选的，它使表达式返回与参数关联的捕获组，就像你返回了一个匹配对象并查找该值一样。如果第二个参数是一个没有对应捕获组的数字，你会得到 `nil`；如果是一个没有对应命名捕获组的名称，你会得到一个 `IndexError`。

*   参数可以是字符串，如 `"abcdefg"["def"]`。在这种情况下，如果该子字符串存在于接收字符串中，你会得到方括号中的字符串，否则你会得到 `nil`，这等同于 `"abcdefg".include?("def") ? "def" : nil`。

如果你不喜欢方括号语法，该方法被别名为 `String#slice()`，并接受相同的参数，例如 `slice(1..3)` 或其他。有一个破坏性版本——`String#slice!(args)`——它返回子字符串并通过删除该子字符串来修改原始字符串：

| ​ | sample = `"abcdefg"` |
| ​ | sample.**slice!**(`1..3`) ​*# => "bcd"*​ |
| ​ | sample ​*# => "aefg"*​ |

#### 其他子字符串检索方法

一些额外的提取子字符串的模式非常常见，因此有专门的方法。`String#strip` 方法返回一个新版本的字符串，其中前导和尾随空白被移除。变体 `String#lstrip` 仅移除前导空白，而变体 `String#rstrip` 仅移除尾随空白。所有三个方法都有 `!` 变体，可以像这样就地修改字符串：`String#strip!`、`String#lstrip!` 和 `String#rstrip!`。所有三个修改方法的返回值都是新修改的字符串（如果字符串已更改）或 `nil`（如果字符串未更改）。这是 Ruby 中修改原始对象的方法的常见模式。但是，如果你使用 `!` 变体，通常不会使用返回值；你只是在代码中稍后使用接收对象。

对于 `strip` 系列方法，Ruby 将空白定义为：

*   空格字符，Unicode `\x20` 或 `" "`

*   制表符，转义为 `\t` 或 Unicode `\x09`

*   换行符或行馈送，`\n` 或 Unicode `\x0a`

*   回车符，`\r` 或 Unicode `\x0d`

*   换页符，`\f` 或 Unicode `\x0c`

*   垂直制表符，`\v` 或 Unicode `\x0b`

*   Unicode 空字符，`x00` 或 `\u0000`

#### 从字符串中移除最后一个字符

在进行文本处理时，特别是从文件或命令行输入中，一个常见的任务是如果字符串的最后一个字符是行结束标记，则将其移除。Ruby 从 Perl 中借鉴了几个版本的此功能。

`String#chop` 方法总是移除字符串的最后一个字符，但如果字符串的最后两个字符是 `\r\n`（Windows 行结束标记），`chop` 会同时移除它们。

类似命名但在实践中更有用的方法 `String#chomp(line_separator = $/)` 如果最后一个字符是行分隔符，则将其移除。默认情况下，这意味着 `\r`、`\n` 或 `\r\n`，但文档特别提到，不包括 `\n\r`。

你可以向 `chomp` 传递一个参数。如果该参数是空字符串，`chomp` 将移除字符串末尾的一系列 `\n` 或 `\r\n` 字符。如果字符串包含任何其他字符，`chomp` 将移除该字符（如果它是字符串的最后一个字符）。

所有这些带参数的版本似乎都可能令人困惑。如果你需要此功能，我们建议使用不带参数的 `chomp`，也许为你需要的任何更复杂的内容编写一个更明确的版本。`chop` 和 `chomp` 都有修改器版本，`String#chop!` 和 `String#chomp!`。与我们见过的其他版本一样，它们在字符串更改时返回字符串，否则返回 `nil`。

### 在字符串中迭代

如果你想迭代字符串的不同部分，你有几个选项可以让你分割字符串或在不实际分割字符串的情况下执行迭代。

`String#chars` 方法将字符串分割成字符数组。Ruby 实际上没有字符类，因此 `chars` 将字符串分割成单长度字符串的数组。`String#each_char [{ |c| block }]` 方法接受一个块，并依次用每个字符调用它。与其他枚举方法一样，如果没有块被调用，该方法返回一个 Ruby 枚举器，可以稍后调用或链接到其他枚举器。

类似的方法以稍微不同的方式分解字符串。`String#bytes` 方法返回组成每个字符的数字字节数组，其中一些字符可能超过一个字节长。`String#codepoints` 方法返回当前编码中每个字符的码位。该数组为每个字符生成一个条目。迭代器 `String#each_byte [{ |byte| block }]` 和 `String#each_codepoint [{ |codepoint| block }]` 接受块或返回枚举器，允许你枚举字节或码点。而 `String#each_grapheme_cluster [{ |cluster| block}]` 方法允许你循环 Unicode 字素簇。




方法 `String#lines(line_separator = $/, chomp: false)` 根据行分隔符将字符串分割成字符串数组。默认情况下，分隔符是 `$/`，即全局行分隔符，但你可以传递任何你想要的字符作为自定义行分隔符。如果参数是空字符串，即 `lines("")`，那么该方法将充当段落分割器，在连续出现两个或更多行分隔符时进行分割。一个可选的第二个参数 `chomp: true` 会从数组中的每个元素移除最后一个行分隔符。相关方法 `String#each_line(line_separator = $/, chomp: false) [{ |substring| block }]` 接受相同的参数并返回一个枚举器，或者接受一个块参数，并为每个分割后的行调用一次该块。

`String#scan(string_or_regex)` 方法接受一个字符串或正则表达式参数，并返回一个数组，包含字符串与正则表达式匹配的所有结果。如果正则表达式没有分组，则返回包含整个匹配字符串的数组。如果正则表达式有分组，则返回一个包含匹配项的数组的数组：

| | `"The pickaxe book"`.**scan**(`/w+/`) *# => []* |
| | `"The pickaxe book"`.**scan**(`/\s.{1}/`) *# => [" p", " b"]* |
| | `"The pickaxe book"`.**scan**(`/(\s)(.{1})/`) *# => [[" ", "p"], [" ", "b"]]* |

最通用的方法是 `String#split(separator = $; limit = nil) [{ |substring| block }]`，它允许你在任意值处分割字符串。不带参数调用时，它基于空格进行分割。但你可以传递任何字符串或正则表达式参数。如果最后的子字符串为空，则它们不会包含在输出中：

| | `"The pickaxe book"`.**split** *# => ["The", "pickaxe", "book"]* |
| | `"The pickaxe book"`.**split**(`"e"`) *# => ["Th", " pickax", " book"]* |
| | `"The pickaxe book"`.**split**(`/\b/`) *# => ["The", " ", "pickaxe", " ", "book"]* |
| | `"The pickaxe book"`.**split**(`"k"`) *# => ["The pic", "axe boo"]* |

一个可选的第二个参数是限制数量。如果限制大于零，则结果数组中的元素数量将被限制为该数字，字符串的其余部分将合并到末尾。如果限制为负数，则没有效果，除了尾部的空子字符串会成为返回值的一部分：

| | `"The pickaxe book"`.**split**(`"e"`, 2) *# => ["Th", " pickaxe book"]* |
| | `"The pickaxe book"`.**split**(`"k"`, -1) *# => ["The pic", "axe boo", ""]* |

`split` 方法可以接受一个可选的块，在这种情况下，块将被调用一次，每个子字符串作为参数传递，并返回块调用的返回值。

分割的一个特殊情况是你想恰好分割字符串一次。`String#partition(string_or_regex)` 方法接受一个字符串或正则表达式作为参数，并返回一个包含三个元素的数组：匹配之前的部分、匹配部分和字符串的剩余部分。如果参数未出现在字符串中，则结果为 `[string, "", ""]`。方法 `String#rpartition(string_or_regex)` 执行相同的操作，但它查找字符串中的最后一个匹配项，而不是第一个：

| | `"The pickaxe book"`.**partition**(`"e"`) *# => ["Th", "e", " pickaxe book"]* |
| | `"The pickaxe book"`.**rpartition**(`"e"`) *# => ["The pickax", "e", " book"]* |

### 替换字符串中的文本

Ruby 字符串是可变的，这意味着字符串的值可以随时间改变。

#### 部分字符串赋值

替换字符串任意部分的最通用方法是使用方括号语法 `[]=`。如果字符串在赋值语句的左侧通过方括号访问，则语句的右侧将替换字符串的引用部分，即使新字符串部分与子字符串的长度不同。赋值的返回值是赋值的右侧，但字符串本身会改变：

| | `x = "the pickaxe book"` |
| | `x[12..] = "podcast"` |
| | `x` *# => "the pickaxe podcast"* |

无论你在方括号内使用哪种形式，此赋值都有效。

#### 字符串插入

其他几种方法会更改字符串中的文本，要么就地更改，要么返回一个新字符串。`String#insert(index, other_string)` 方法接受一个索引和另一个字符串，并在该索引处插入新字符串。这既返回原始字符串，又对其进行修改：

| | `x = "the pickaxe book"` |
| | `x.**insert**(4, "new ")` *# => "the new pickaxe book"* |
| | `x` *# => "the new pickaxe book"* |

#### 字符串删除

如果你只想从较大的字符串中删除一个已知的字符串，请使用 `String#delete(*selectors)` 方法。基础方法接受一个或多个字符选择器，如 *查找字符串信息* 中所示，并返回一个删除了匹配字符的字符串副本。方法 `String#delete!(*selectors)` 执行相同的操作，但会修改接收字符串并返回修改后的字符串。与其他修改字符串的方法一样，如果字符串未更改，则返回 `nil`：

| | `"The pickaxe book"`.**delete**(`"k"`) *# => "The picaxe boo"* |

你还可以使用 `String#delete_prefix(prefix)` 和 `String#delete_suffix(suffix)` 删除字符串中的前缀和后缀。这些方法接受实际的子字符串（不是选择器），如果字符串的相应端匹配，则将其从该端移除。它们返回一个更改后的字符串副本：

| | `"The pickaxe book"`.**delete_prefix**(`"The"`) *# => " pickaxe book"* |
| | `"The pickaxe book"`.**delete_prefix**(`"Banana"`) *# => "The pickaxe book"* |
| | `"The pickaxe book"`.**delete_suffix**(`"book"`) *# => "The pickaxe "* |
| | `"The pickaxe book"`.**delete_suffix**(`"podcast"`) *# => "The pickaxe book"* |

这些方法的修改器版本 `String#delete_suffix!(suffix)` 和 `String#delete_prefix!(prefix)` 返回修改后的原始字符串或 `nil`。

#### 字符串替换

通过将特定字符或模式更改为不同的字符或模式来更改字符串是很常见的。Ruby 有几种不同的方法可以实现这一点。

一组方法包括 `String#sub(pattern, replacement)`、`String#sub!(pattern, replacement)`、`String#gsub(pattern, replacement)` 和 `String#gsub!(pattern, replacement)`。`gsub` 方法是最通用的，接受两个参数：一个模式和一个替换值。模式可以是 `String` 或正则表达式；替换值可以是 `String`、`Hash` 或一个块，在这种情况下，所有四个方法的方法签名都类似于 `String#sub(pattern) { |substring| block }`。

`gsub` 方法返回接收字符串的一个副本，其中所有出现的模式都使用替换值进行替换。

模式通常是 `Regexp`。如果是 `String`，则不会解释正则表达式元字符（即，`/\d/` 将匹配一个数字，但 `"\d"` 将匹配一个反斜杠后跟一个 `d`）。

替换值的创建方式取决于其他参数。如果替换值是一个字符串，则该字符串将放在模式的位置：

| | `"The pickaxe book"`.**gsub**(`"e"`, `"!"`) *# => "Th! pickax! book"* |
| | `"The pickaxe book"`.**gsub**(`/[aeiou]/`, `"y"`) *# => "Thy pyckyxy byyk"* |



如果使用字符串作为替换内容，匹配中的特殊变量（如 `$&` 和 `$1`）无法被替换进去，因为字符串替换发生在模式匹配开始之前。但是，可以使用序列 `\1`、`\2` 等来插入匹配中的连续编号分组，而 `\k<_name_>` 将替换对应的命名捕获组。替换字符串中还可以包含一些其他的正则表达式片段（详情请参阅完整的 Ruby 文档）。

如果替换是一个代码块，该代码块会使用匹配的字符串部分进行调用，其返回值即为替换内容：

```ruby
"The pickaxe book".gsub(/[aeiou]/) { |str| str.upcase } # => "ThE pIckAxE bOOk"
```

如果替换是一个哈希，其键应为字符串，每个匹配的文本将被替换为哈希中与该键关联的值，如果没有匹配的键则被移除。请注意，键必须是字符串，因此这里需要使用哈希火箭语法。

```ruby
"The pickaxe book".gsub(/[aeiou]/, {"a" => "b", "e" => "f"}) # => "Thf pckbxf"
```

`gsub!` 方法的行为与 `gsub` 相同，但它会修改其接收者。

`sub` 方法类似于 `gsub`，但它只替换字符串中的第一个匹配项——`gsub` 中的 "g" 代表 "全局"。`sub!` 方法类似于 `sub`，但它会修改其接收者。

当你想用一个特定字符替换另一个特定字符时，Ruby 提供了 `String#tr(selector, replacements)` 方法，对于适用的情况，它应该比 `gsub` 更快。`tr` 方法最常使用两个单字符字符串作为参数，它将第一个字符串的所有实例转换为第二个字符串。

但该方法实际上更强大。第一个参数可以是任何字符选择器（如查找字符串信息中所述），第二个参数是替换字符串。它返回接收字符串的一个副本，其中第一个参数中的字符被第二个参数中的相应字符替换。如果第二个参数比第一个参数短，则用其最后一个字符填充。两个字符串都可以使用完整的字符选择器语法。以下是一些示例：

```ruby
"hello".tr("l", "$") # => "he$$o"
"hello".tr("aeiou", "*") # => "h*ll*"
"hello".tr("^aeiou", "*") # => "*e**o"
"hello".tr("el", "ip") # => "hippo"
"hello".tr("a-y", "b-z") # => "ifmmp"
```

相关的 `String#tr!(selector, replacements)` 方法行为相同，但会就地修改接收字符串。

`String#squeeze(*selectors)` 方法接受一个字符选择器列表（如查找字符串信息中所述），并将任何连续出现多个相同字符的情况替换为单个实例。它最常用于 `squeeze(" ")` 以清理多余空格。`String#squeeze!(*selectors)` 方法会就地修改接收者。

### 格式化字符串

一组三个方法可以在更大的字符串内填充字符串：`String#ljust(size, padding_string = " ")`，左对齐字符串；`String#rjust(size, padding_string = " ")`，右对齐字符串；以及 `String#center(size, padding_string = " ")`，将接收字符串放置在更大的字符串中。所有这三个方法都接受两个参数：更大字符串的大小和一个可选的填充字符串。默认为空格字符。

```ruby
"book".center(15) # => "     book      "
"book".ljust(15) # => "book           "
"book".rjust(15) # => "           book"
"book".center(15, "0") # => "00000book000000"
```

如果你想改变字符串的大小写，Ruby 提供了以下方法：

*   `String#upcase(*options)`，将所有字符转换为大写。
*   `String#downcase(*options)`，将所有字符转换为小写。
*   `String#capitalize(*options)`，将每个单词的首字母大写。
*   `String#swapcase(*options)`，交换字符串中每个字符的大小写。

默认情况下，这些方法都使用 Unicode 大小写映射，但所有三个方法都接受可选参数 `:ascii`（将大小写行为限制为仅 ASCII a-z 字符）或 `:turkic`（适应突厥语系语言独特的大小写映射）。`downcase`，且仅 `downcase`，接受 `:fold`（使用 Unix 大小写折叠而非大小写映射）。

### 使用字符串和二元运算符

字符串确实响应一些其他的二元运算符。字符串加字符串是一个连接两个字符串的新字符串。Ruby 也会使用 `String#<<` 连接字符串。如果你将两个字符串放在一起而中间没有运算符，Ruby 甚至会连接它们：

```ruby
"ab" + "cd" # => "abcd"
"ab" << "cd" # => "abcd"
"ab" "cd" # => "abcd"
```

连接的逆操作是前置。如果出于某种原因你需要使用前置，Ruby 提供了 `String#prepend(other)`，例如 `"ab".prepend("cd")`。

字符串可以乘以一个非负整数，产生一个重复原始字符串多次的新字符串：

```ruby
"ab" * 10 # => "abababababababababab"
```

字符串响应 `String#<=>` 并使用 `Comparable`，因此你所有的比较运算符都有效。`<=>` 比较是区分大小写的。不区分大小写的版本是 `String#casecmp(other)`。表达式 `a.casecmp(b)` 等同于 `a.downcase <=> b.downcase`。方法 `casecmp?` 在每个字符串的小写版本相等时返回 true。字符串还定义了 `String#===` 作为 `==` 的别名。

我们已经见过用于正则表达式匹配的 `String#=~` 和用于非正则表达式匹配的 `String#!~`。

最后，你可以使用 `String#reverse` 反转字符串，它返回一个新字符串，或者使用 `String#reverse!`，它会就地修改接收字符串。

字符串还定义了一元 `+` 和一元 `-`。一元 `+` 如 `+"foo"`，如果字符串未冻结，则返回字符串本身；如果字符串已冻结，则返回字符串的一个未冻结副本。一元 `-` 如 `-"foo"` 则相反。如果字符串已冻结，则返回字符串本身；否则返回字符串的一个冻结副本。在 `-` 的情况下，字符串还会被“去重”（也称为“驻留”），这意味着如果字符串被多次创建，所有实例都将指向相同的内存位置，从而可能节省内存。一元 `-` 也别名为 `String#dedup`。

### 解包数据

方法 `String#unpack(template, offset: 0)` 是 `Array#pack` 的逆操作（参见打包数据）。该方法接受一个模板字符串，并根据格式字符串解码字符串（可能包含二进制数据），并返回提取值的数组。模板中的指令与打包数据相同，可以在表 26 打包数据的模板字符中找到。

```ruby
"abc \0\0abc \0\0".unpack('A6Z6') # => ["abc", "abc "]
"abc \0\0".unpack('a3a3') # => ["abc", " \x00\x00"]
"aa".unpack('b8B8') # => ["10000110", "01100001"]
"aaa".unpack('h2H2c') # => ["16", "61", 97]
"\xfe\xff\xfe\xff".unpack('sS') # => [-2, 65534]
"now=20is".unpack('M*') # => ["now is"]
"whole".unpack('xax2aX2aX1aX2a') # => ["h", "e", "l", "l", "o"]
```

### 编码

编码决定了 Ruby 如何将构成字符串的字节转换为单个字符。我们可以验证 Ruby 正确地将 π 解释为单个字符：

```ruby
# encoding: utf-8
pi = "π"
```



### 转换编码

字符串、符号和正则表达式都带有其编码标签。你可以使用 `encode` 方法将字符串从一种编码转换为另一种编码。例如，我们可以将单词 `olé` 从 UTF-8 转换为 ISO-8859-1：

```ruby
ole_in_utf = "olé"
ole_in_utf.encoding # => #<Encoding:UTF-8>
ole_in_utf.bytes.to_a # => [111, 108, 195, 169]

ole_in_8859 = ole_in_utf.encode("iso-8859-1")
ole_in_8859.encoding # => #<Encoding:ISO-8859-1>
ole_in_8859.bytes.to_a # => [111, 108, 233]
```

使用 `encode` 时必须小心——如果目标编码不包含源字符串中出现的字符，Ruby 会抛出一个异常。例如，字符 `π` 在 UTF-8 中可用，但在 ISO-8859-1 中不可用：

```ruby
pi = "pi = π"
pi.encode("iso-8859-1")
```

产生：

```
from prog.rb:2:in `<main>'
prog.rb:2:in `encode': U+03C0 from UTF-8 to ISO-8859-1
(Encoding::UndefinedConversionError)
```

你可以覆盖这种异常行为，例如提供一个占位符字符，以便在无法直接转换时使用。

```ruby
pi = "pi = π"
puts pi.encode("iso-8859-1", undef: :replace, replace: "??")
```

产生：

```
pi = ??
```

`String#encode(destination_encoding, source_encoding = nil, **encoding_options)` 方法接受一组关键字选项来指定编码行为（参见下表）。这些选项在打开文件或 I/O 流时也可用。

* * *

表 22. `encode` 和 `encode!` 的选项

| 选项 | 含义 |
| --- | --- |
| `cr_newline: true` | 如果为 true，则将 `lf` 转换为 `cr`。`cr_newline`、`crlf_newline` 和 `universal_newline` 中只能有一个为 true。 |
| `crlf_newline: true` | 如果为 true，则将 `lf` 转换为 `crlf`。`cr_newline`、`crlf_newline` 和 `universal_newline` 中只能有一个为 true。 |
| `fallback: nil \| *hash* \| *method* \| proc` | 如果未设置替换值，则使用回退值。这允许根据缺失值设置动态值。如果缺失值是 `foo`，则替换值是 `hash[foo]` 或 `method(foo)` 或 `proc.call(foo)`。 |
| `invalid: nil \| :replace` | 用替换字符串替换源字符串中的无效字符。如果未指定 `:invalid` 或设置为 `nil`，则引发异常。默认值为 `nil`。 |
| `undef: nil \| :replace` | 用替换字符串替换目标编码中不可用的字符。如果未指定 `:undef` 或为 `nil`，则引发异常。默认值为 `nil`。 |
| `replace: nil \| *string*` | 指定在存在 `:invalid` 或 `:undef` 选项时使用的字符串。如果未指定或设置为 `nil`，则 Unicode 编码使用 `uFFFD`，其他编码使用 `?`。默认值为 `nil`。 |
| `universal_newline: true` | 如果为 true，则将 `crlf` 和 `cr` 行尾转换为 `lf`。`cr_newline`、`crlf_newline` 和 `universal_newline` 中只能有一个为 true。 |
| `xml: nil \| :text \| :attr` | 如果值为 `nil`（默认值），则不进行特殊处理。否则，编码后，转义在 XML PCDATA 或属性中具有特殊含义的字符。在这两种情况下，都将 `&` 转换为 `&amp;`，`<` 转换为 `&lt;`，`>` 转换为 `&gt;`，未定义字符转换为十六进制实体（`&#xhh;`）。对于 `:attr`，还会将 `"` 转换为 `&quot;`，并在整个字符串周围加上双引号。 |

* * *

有时你会有一个包含二进制数据的字符串，并且你希望该数据被解释为具有特定编码。你不能为此使用 `encode` 方法，因为你不想更改字符串的字节内容——你只是想更改与这些字节关联的编码。使用 `String#force_encoding(encoding)` 方法来完成此操作：

```ruby
# encoding: ascii-8bit
str = "\xc3\xa9" # e-acute in UTF-8
str.encoding # => #<Encoding:ASCII-8BIT>
str.force_encoding("utf-8")
str.bytes.to_a # => [195, 169]
str.encoding # => #<Encoding:UTF-8>
```

最后，如果你的源字符串是 `ASCII-8BIT`，你可以使用 `encode`（带两个参数）在两种编码之间进行转换。这可能发生在例如你以二进制模式从文件读取数据，并选择在读取时不对其进行编码的情况下。这里我们通过创建一个包含 ISO-8859-1 序列（我们的老朋友 `olé`）的 `ASCII-8BIT` 字符串来模拟这种情况。然后我们将字符串转换为 UTF-8。为此，我们必须通过传递第二个参数告诉 `encode` 字节的实际编码：

```ruby
# encoding: ascii-8bit
original = "ol\xe9" # e-acute in ISO-8859-1
original.bytes.to_a # => [111, 108, 233]
original.encoding # => #<Encoding:ASCII-8BIT>
new = original.encode("utf-8", "iso-8859-1")
new.bytes.to_a # => [111, 108, 195, 169]
new.encoding # => #<Encoding:UTF-8>
```

## 符号

符号在 Ruby 中没有很多方法。我们已经见过 `Symbol#to_proc` 作为创建代码块的快捷方式。`to_proc` 方法创建的代码块实际上等同于 `{ |receiver, ...| receiver.send(symbol, ...)}`。你通常看到它与 `&` 一起隐式使用，但它也可以显式使用：

```ruby
proc = :split.to_proc
proc.call("The pickaxe book") # => ["The", "pickaxe", "book"]
proc.call("The pickaxe book", "e") # => ["Th", " pickax", " book"]
```

你也可以使用 `Symbol#to_s` 将符号转换为字符串；`Symbol#name` 和 `Symbol#inspect` 方法执行基本相同的转换。



符号（Symbol）支持以下类似字符串的方法，这些方法实际上是调用 `to_s` 的快捷方式，因此你无需显式地将符号转换为字符串再转换回符号。

*   `Symbol#<=>` 及所有 `Comparable` 方法

*   `Symbol#[]`

*   `Symbol#===` 和 `Symbol#==`

*   `Symbol#=~`

*   `Symbol#casecmp` 和 `Symbol#casecmp?`

*   `Symbol#empty?`

*   `Symbol#encoding`

*   `Symbol#end_with?`

*   `Symbol#length` 和 `Symbol#size`

*   `Symbol#match` 和 `Symbol#match?`

*   `Symbol#start_with?`

以下类似字符串的方法是先转换为字符串再转换回符号的快捷方式，例如 `:foo.to_s.METHOD.to_sym`。

*   `Symbol#capitalize`

*   `Symbol#downcase`

*   `Symbol#swapcase`

*   `Symbol#upcase`

Ruby 还提供了 `Symbol::all_symbols`，它返回一个包含调用时 Ruby 已知的所有符号的数组。

#### 脚注

[[49]](#f_0199.xhtml_FNPTR-49)

[`en.wikipedia.org/wiki/List_of_military_time_zones`](https://en.wikipedia.org/wiki/List_of_military_time_zones)

[[50]](#f_0203.xhtml_FNPTR-50)

[`github.com/k-takata/Onigmo`](https://github.com/k-takata/Onigmo)

[[51]](#f_0203.xhtml_FNPTR-51)

[`github.com/kkos/oniguruma`](https://github.com/kkos/oniguruma)

版权所有 © 2024, The Pragmatic Bookshelf.

# 第 27 章

库参考：Ruby 的对象模型

在本章中，我们将更深入地探讨构成 Ruby 对象模型的类。目标是为你提供更多关于这些类能做什么的信息，并一起讨论相关功能，以便你浏览并可能发现可能对你有帮助的新特性。

本章并非旨在完整列出每个类、方法或选项。如需完整信息，请参阅官方 Ruby 文档 [`docs.ruby-lang.org`](https://docs.ruby-lang.org)。

在本章中，当首次提到一个方法时，我们会提供其完整名称和签名。符号 `Foo.bar` 表示类或模块方法，而 `Foo#bar` 表示实例方法。可选参数使用 Ruby 语法及其默认值表示，例如 `Foo#bar(name, size = 0)`。动态大小的参数使用 splat 语法表示，例如 `Foo#bar(*files, **options)`。块参数使用花括号语法表示，并指明块的参数是什么，例如 `Foo#bar { |object| block }`。可选的块参数将用方括号括起来，`Foo#bar [{block}]`。请注意，此描述语法与官方文档略有不同，并且在某些情况下，官方文档显示为多个方法签名的地方，我们选择将其显示为一个带有默认值的签名。此外，参数名称有时与官方文档不同，以使命名更清晰。

## BasicObject

在 Ruby 中，大多数情况下，你可以将 `Object` 类视为 Ruby 类层次结构的根，将 `Kernel` 模块视为混入所有对象。但在一些专门的类中，你可能想要一个不包含 `Object` 和 `Kernel` 中基本功能的 Ruby 对象。例如，你可能想要一个非常精简的数据对象，或者你可能想尝试自己的元编程工具或对象语义。

对于这些情况，你需要 `BasicObject` 类，它是 Ruby 类层次结构的真正根。`BasicObject` 故意只包含少数方法，使其可以方便地用作许多元编程技术的基础。

如果你在 `BasicObject` 的直接子类中编写代码，你将无法直接访问 `Kernel` 中的方法，这些方法通常混入 `Object`。此示例说明了如何显式调用 `Kernel` 方法作为模块级方法：

[ref_meta_ruby/basic_object.rb](http://media.pragprog.com/titles/ruby5/code/ref_meta_ruby/basic_object.rb)

```ruby
class SimpleBuilder < BasicObject
  def initialize
    @indent = 0
  end

  def __indented_puts__(string)
    ::Kernel.puts "*#{' ' * @indent}* #{string}"
  end

  def respond_to_missing?
    true
  end

  def method_missing(name, *args)
    __indented_puts__("<#{name}>")
    @indent += 2
    __indented_puts__(args.join) unless args.empty?
    yield if ::Kernel.block_given?
    @indent -= 2
    __indented_puts__("</#{name}>")
  end
end

r = SimpleBuilder.new
r.person do
  r.name("Dave")
  r.address do
    r.street("123 Main")
    r.city("Pleasantville")
  end
end
```

*输出：*

```
<person>
  <name>
    Dave
  </name>
  <address>
    <street>
      123 Main
    </street>
    <city>
      Pleasantville
    </city>
  </address>
</person>
```

因为这个类使用了 `BasicObject`，所以 `method_missing` 方法可以响应所有在 `Object` 中定义的方法，从而允许它们在此用作数据。

以下是 `BasicObject` 定义的方法的完整列表，适合记在便签卡上：

*   `BasicObject::new` 返回一个新的 `BasicObject`。请注意，如果你在 `irb` 中输入 `BasicObject.new`，你会得到一条消息，提示 `BasicObject` 不支持 `inspect`。

*   `BasicObject#!` 是布尔取反，除非 `obj` 是 `false`，否则返回 `false`。因为它在 `BasicObject` 中，所以 `!` 在 Ruby 的所有对象中都有定义。

*   `BasicObject#!=(other)` 是相等的反面。

*   `BasicObject#==(other)` 是相等。在 `BasicObject` 层级，`==` 仅在 `obj` 和 `other_obj` 是同一个对象时返回 `true`。通常，此方法在子类中被重写以提供特定于类的含义。

*   `BasicObject#__id__` 返回一个特定于每个对象的整数 ID。

*   `BasicObject#__send__(method_name[, args])` 将方法名和参数作为消息发送给实例。

*   `BasicObject#equal?(other)` 对于 `BasicObject` 等同于 `==`。

*   `BasicObject#instance_eval {block}` 在 `self` 设置为接收 `instance_eval` 的对象的情况下执行块。它有一个更罕见的形式，其中参数是 Ruby 代码字符串而不是块。

*   `BasicObject#instance_exec(args) {block}` 类似于 `instance_eval`，不同之处在于方法的参数作为参数传递给块。

*   `BasicObject#method_missing(method_name[, args])` 在找不到方法时被调用。它允许基于方法名进行额外处理。

*   `BasicObject#singleton_method_added(method_name)`、`BasicObject#singleton_method_removed(method_name)` 和 `BasicObject#singleton_method_undefined(method_name)` 都是在接收者的单例对象中添加、删除或未定义方法时调用的回调方法。

其中一些方法反映了非常常用的功能。

方法 `BasicObject#instance_eval(string, filename = nil, line_number = nil)` 或 `BasicObject#instance_eval { |object| block }` 在接收者的上下文中计算包含 Ruby 源代码的字符串或给定的块。为了设置上下文，在代码执行期间，变量 `self` 被设置为接收者对象，使代码可以访问接收者对象的实例变量。在接受 `String` 的 `instance_eval` 版本中，可选的第二个和第三个参数提供文件名和起始行号，用于报告编译错误：

[ref_meta_ruby/instance_eval.rb](http://media.pragprog.com/titles/ruby5/code/ref_meta_ruby/instance_eval.rb)

```ruby
class Klass
  def initialize
    @secret = 99
  end
end

k = Klass.new
```



# 类

Ruby 中的类是一等对象——每个类都是 `Class` 类的实例。由于 `Class` 是 `Module` 的子类，`Class` 的大部分行为实际上是在 `Module` 类中定义的（参见 `Module`）。`Class` 类本身只添加了少量新方法。

你可以使用 `Class.new` 创建一个匿名类，将其赋值给一个变量，然后像使用常规定义的类一样使用它。如果将其赋值给一个以大写字母开头的变量，它会被视为常量，其行为与常规定义的类完全相同。

当定义一个新类时（通常使用 `class SomeName ... end`），会创建一个 `Class` 类型的对象并将其赋值给一个常量（本例中为 `SomeName`）。当调用 `SomeName.new` 创建新对象时，默认会运行 `Class` 中的 `new` 实例方法，该方法继而调用 `Class.allocate` 为对象分配内存，最后调用新对象的 `initialize` 方法。

`Class` 类有一个名为 `Class#inherited(subclass)` 的私有实例方法，你可以在自己的类中重写它。如果定义了该方法，当创建该类的子类时，Ruby 会自动调用它。新的子类会作为参数传递。以下是一个示例：

```ruby
class Top
  def self.inherited(sub)
    puts "New subclass: #{sub}"
  end
end

class Middle < Top
end

class Bottom < Middle
end
```

*输出：*

```
New subclass: Middle
New subclass: Bottom
```

`Class` 类还定义了一个名为 `Class#subclasses` 的方法，它以任意顺序返回已知子类对象的列表，以及一个名为 `Class#superclass` 的方法，它返回给定 `Class` 的超类，或者如果你碰巧对 `BasicObject.superclass` 执行此操作，它会返回 `nil`。

# Comparable

如果你想能够比较同一类的两个对象，你需要做的就是实现 `<=>` 运算符并包含 `Comparable` 模块：

```ruby
class Team
  include Comparable
  attr_accessor :wins, :losses, :name

  def initialize(name, wins, losses)
    @name = name
    @wins = wins
    @losses = losses
  end

  def percentage = (wins * 1.0) / (wins + losses)

  def <=>(other)
    raise ArgumentError unless other.is_a?(Team)
    percentage <=> other.percentage
  end

  def to_s = name
end

brewers = Team.new("Brewers", 73, 89)
cardinals = Team.new("Cardinals", 86, 76)
cubs = Team.new("Cubs", 103, 58)
pirates = Team.new("Pirates", 78, 83)
reds = Team.new("Reds", 68, 94)

puts cubs > cardinals
puts "\n"
puts cardinals.between?(cubs, reds)
puts "\n"
puts [brewers, cardinals, cubs, pirates, reds].sort
```

*输出：*

```
true

false

Reds
Brewers
Pirates
Cardinals
Cubs
```

在这个例子中，我们使用 `<=>` 运算符根据胜率对球队进行排序，因此对球队数组使用 `sort` 会得到从低到高的排名。

`Comparable` 模块定义了 `<`、`<=`、`>`、`>=` 和 `==` 作为可用作运算符的方法。它还定义了 `Comparable#between?(low, high)` 作为布尔值，以及一个名为 `Comparable#clamp(low, high)` 或 `Comparable#clamp(range)` 的方法。调用 `obj.clamp(low, high)` 会接受两个值或一个范围，如果对象在低值和高值之间则返回该对象，但如果 clamp 值不在两个值之间，则返回边界值。范围版本对范围的端点执行相同操作，但也允许无限范围。

```ruby
7.clamp(5..10) # => 7
3.clamp(5..10) # => 5
3.clamp(5..) # => 5
12.clamp(..10) # => 10
7.clamp(5, 10) # => 7
3.clamp(5, 10) # => 5
12.clamp(5, 10) # => 10
```

# Kernel

`Kernel` 模块被 `Object` 类包含，因此其方法在每个 Ruby 对象中都可用。`Kernel` 模块存在的原因之一是允许像 `puts` 和 `gets` 这样的方法在任何地方可用，甚至看起来像全局命令。`Kernel` 方法允许 Ruby 仍然保持“一切皆对象”的语义。`Kernel` 方法实际上使用隐式接收者，可以写成 `self.puts` 和 `self.gets`。因此，`Kernel` 方法既在任何地方可用，又像任何其他方法一样解析。

由于 `Kernel` 被混入 `Object`，在 `Kernel` 中定义的方法和在 `Object` 中定义的方法之间没有实际区别。逻辑上的区别在于，`Object` 中的方法管理 Ruby 的面向对象语义，而 `Kernel` 中的方法是 Ruby 希望在代码中任何地方都可用的通用功能。你可以在 `Object` 中找到更多关于这种区别的信息。

在大多数情况下，你的代码将位于包含 `Kernel` 的对象内部，这些方法可以像任何其他实例方法一样被调用。`Kernel` 方法通常在没有显式接收者的情况下调用，这使它们看起来像命令，例如 `require`，而不是 `self.require`。

不引用 `self` 对象的 `Kernel` 方法也通过调用 `module_method`（参见 `Module`）成为模块方法。这是为了支持使用语法 `Kernel.puts` 调用 `Kernel` 方法，并且是为了支持在不包含 `Kernel` 的 `BasicObject` 实例内部调用 `Kernel` 方法。你可以在 `BasicObject` 中看到模块方法用法的示例。

以下是 `Kernel` 最有用或最有趣的方法的指南。

## 转换

在*标准协议和强制转换*中，我们列出了 `Kernel` 定义的用于将值转换为基本 Ruby 类型（即具有字面量语法的类型）的转换方法。`Kernel` 还定义了其他一些转换，如下表所示：

* * *

表 23\. 更多内核模块转换方法

| 方法 | 描述 |
| --- | --- |



| `BigDecimal(value, digits = 0, exception: true)` | 在执行 `require "bigdecimal"` 后可用。如果 `value` 是一个数值对象，它会被转换为 `BigDecimal`。如果 `value` 是一个字符串，它会被解析为整数或浮点数，然后进行转换。其他实现了 `to_str` 的对象会调用该方法，并转换生成的字符串。任何其他对象，如果 `exception` 参数为 `true`，则会引发异常，否则返回 `nil`。如果 `digits` 参数不为 `0` 且小于 `value` 中有效数字的位数，则生成的 `BigDecimal` 会四舍五入到该位数。 |

| `JSON(object, *args)` | 如果 `object` 是一个字符串或响应 `to_str`，则假定你想要将 JSON 字符串转换为 Ruby 对象，它会调用 `JSON.parse` 并返回结果对象。否则，假定你有一个 Ruby 对象并想要 JSON，因此它会调用 `JSON.generate` 并传入该对象。无论哪种情况，`args` 都会传递给被调用的方法。 |

| `Pathname(path)` | 在调用 `require "pathname"` 后可用。它从给定的路径名创建一个新的 `Pathname` 对象。 |

| `URI(uri)` | 从参数（一个字符串或现有的 URI）创建一个 `URI` 对象。 |

* * *

#### 控制流

`Kernel` 模块有许多影响 Ruby 程序控制流的方法。

#### 退出程序

影响程序控制流的一种方式是结束它。方法 `Kernel#abort(message = nil)` 会立即终止执行，退出码为 1。可选的 `message` 参数（如果存在）会在程序终止前写入标准错误流。

方法 `Kernel#at_exit {block}` 接受一个块对象，将其转换为 `Proc` 对象并持有该对象。该块在程序结束时执行。如果声明了多个 `at_exit` 块，它们会按相反的顺序执行——最后声明的最先执行。

你也可以使用 `exit` 和 `exit!` 方法来终止 Ruby 进程。`Kernel#exit(status = true)` 结束一个 Ruby 程序并引发一个 `SystemExit` 异常，你可以在代码中捕获并处理它。如果异常未被处理，程序会运行任何 `at_exit` 处理程序然后终止。`true` 状态会报告给操作系统为成功（通常意味着 0），`false` 状态报告为不成功（通常意味着 1），任何整数状态都会直接返回给底层操作系统解释。`Kernel#exit!(status = false)` 行为类似，但不会调用 `at_exit` 处理程序，并且默认状态为失败。

这里的区别在于，`abort` 允许你发送一条文本消息，但总是发送退出码 1，而 `exit` 允许你更改退出码，但不允许你发送消息。

如果你不想永久结束程序，只想让它暂停一会儿，`Kernel#sleep(seconds = nil)` 会挂起当前线程指定的秒数。参数可以是任何数值对象，包括带有部分秒数的浮点数或有理数。它返回实际休眠的秒数，如果线程被 `SIGALRM` 中断或另一个线程调用了 `Thread#run`，则可能少于请求的秒数。参数为零会导致 `sleep` 立即返回。参数为 `nil` 会导致线程无限期休眠，除非被另一个线程中断。

#### 异常处理

`Kernel` 的几个方法控制异常行为。引发异常的主要方式是方法 `Kernel#raise(*args)`，它被别名为 `Kernel#fail`。可以传递几种不同的参数模式给 `raise`。不带参数时，`raise` 会引发 `$!` 中的异常，或者如果 `$!` 为 `nil`，则引发一个 `RuntimeError`。如果参数是一个 `String`（或响应 `to_str` 的对象），`raise` 会引发一个 `RuntimeError`，并将该字符串作为消息。

如果参数不是字符串，第一个参数应该是 `Exception` 类的名称（或一个对象，当其 `exception` 方法被调用时返回一个 `Exception`）。可选的第二个参数是与异常关联的消息，第三个参数是回调信息的数组，默认值是 `Exception#backtrace` 方法的结果。一个可选的关键字参数 `cause:` 是异常的原因；它默认为 `$!`，但你可以将其设置为任意的 `Exception` 对象或 `nil`。有关 Ruby 中如何管理异常的更多细节，请参见第 10 章 异常。

#### 控制流

`Kernel#loop {block}` 方法接受一个块并重复调用该块，不带参数，直到块通过 `break`、`return` 或引发 `StopIteration` 错误退出。如果 `loop` 在没有块参数的情况下被调用，则返回一个 `Enumerator`。

`Kernel#tap { |x| block}` 方法接受一个块，只是将 `self` 传递给块并返回 `self`。我们花了一点时间才明白这有什么用。`tap` 方法允许你“介入”一个方法调用链而不干扰它。

例如，如果你有 `dog.reverse.capitalize` 但想查看中间对象以进行调试，你可以在中间使用 `tap`：

```ruby
puts "dog"
.reverse
.tap { |o| puts "Reversed: #{o}" }
.capitalize
```

*输出：*

```
Reversed: god
God
```

类似的方法 `Kernel#then { |x| block }`（别名为 `yield_self`）也将接收者传递给块，但返回块的结果，而不是原始接收者。这允许在方法链中对对象进行管道操作。这里有一个稍微刻意的例子：

```ruby
result = "testfile"
.then { |filename| File.readlines(filename) }
.then { |lines| lines.count }
puts result
```

*输出：*

```
4
```

方法对 `Kernel#catch(tag) { |tag| block }` 和 `Kernel#throw(throw_tag, value)` 也允许你操作控制流。

`catch` 方法立即执行其块，将 `tag` 参数作为参数传递。如果遇到 `throw` 方法，Ruby 会向上搜索其堆栈，寻找一个 `tag` 参数与 `throw` 方法的 `tag` 参数相同的 `catch` 块。如果找到，该块将被终止，`catch` 返回作为 `throw` 第二个参数给出的值。如果没有匹配的 `catch` 块，则 Ruby 会引发一个 `NameError`。

如果未调用 `throw`，块会正常终止，`catch` 的值是最后一个表达式求值的结果。`catch` 表达式可以嵌套，并且 `throw` 调用不需要在词法作用域内。

[ref_meta_ruby/catch_throw.rb](http://media.pragprog.com/titles/ruby5/code/ref_meta_ruby/catch_throw.rb)

```ruby
def routine(n)
  print n, " "
  throw :done if n <= 0
  routine(n - 1)
end

catch(:done) { routine(4) }
```

*输出：*

```
4 3 2 1 0
```

如果你想发送警告而不是引发异常，方法 `Kernel#warn(*messages, uplevel: nil, category: nil)` 会将其第一个参数中的每条消息发送给 `Warning.warn`。如果警告被禁用，这不会做任何事情，但如果警告被启用，它的行为将类似于弃用警告。如果 `uplevel` 参数不为 `nil`，警告字符串将包含文件和行位置。`category` 是 `:deprecated` 或 `:experimental`，如果包含，允许警告系统在选择是否显示警告时将该警告视为该类型。

#### 求值和加载代码

方法 `Kernel#eval(string, binding = nil, filename = nil, line_number = nil)` 接受一个 Ruby 表达式作为其第一个参数并对其进行求值。默认情况下，表达式在当前上下文中求值，但如果传递一个 `Binding` 对象作为第二个参数，则表达式在该上下文中求值。如果传递了 `filename` 和 `line_number` 参数，它们将用于在报告错误时标识代码。



在`eval`内部赋值的局部变量，只有在`eval`执行前已在外部作用域中定义，才能在`eval`之后使用。这样，`eval`的作用域规则与代码块相同。

| | a = 1 |
| --- | --- |
| | `eval("a = 98; b = 99")` |
| | puts a |
| | puts b |

*输出结果：*

| | puts b |
| --- | --- |
| | ^ |
| | 98 |
| | prog.rb:4:in `<main>': undefined local variable or method `b' for main |
| | (NameError) |

我们在本书中多次见过的`Kernel#require(path)`方法，用于加载给定路径的 Ruby 文件。

Ruby 会尝试加载指定路径的文件，成功则返回`true`。如果路径不是绝对路径，它会在`$:`列出的目录中搜索。如果文件扩展名是`.rb`，它将作为源文件加载。如果扩展名是`.so`、`.o`、`.dll`或当前平台默认的共享库扩展名，Ruby 会将共享库作为 Ruby 扩展加载。否则，Ruby 会尝试在文件名后添加`.rb`、`.so`等，直到找到文件。加载的文件名会被添加到`$"`数组中。如果文件名已存在于`$"`中，则不会再次加载。

如果引入了 RubyGems（大多数 Ruby 程序都会如此），当在绝对路径中找不到文件时，也会在已安装的 gem 中搜索匹配的文件，并将匹配的 gem 添加到加载路径中。

`Kernel#require_relative(path)`方法的工作方式类似，不同之处在于路径是相对于包含它的文件解析的，而不是相对于程序的根目录。这也意味着 gem 不能通过`require_relative`安装。

Ruby 还提供了`Kernel#load(path, wrap = false)`，它加载并执行`path`文件中的 Ruby 程序。如果文件名无法解析为绝对路径，则会在`$:`列出的库目录中搜索该文件。如果可选的`wrap`参数为`true`，加载的脚本将在匿名模块下执行，以保护调用程序的全局命名空间。在任何情况下，加载文件中的局部变量都不会传播到加载环境中。`load`方法与`require`的不同之处在于，如果再次引用同一文件，`load`会重新加载它，而`require`会记录它已加载过，不会重新加载文件。

### 快捷方法

一些`Kernel`方法是其他类中完整方法的快捷方式。以下是汇总：

*   `Kernel#chomp(string)`等同于`String#chomp`。如果未提供参数，则使用`$_`（最近一次作为输入接收的行的结果）。这仅在使用`-n`或`-p`循环命令行标志调用 Ruby 时可用。

*   `Kernel#chop`不接受参数，等同于`$_.dup.chop()`，不同之处在于如果`chop`没有执行任何操作，`$_`保持不变且不返回`nil`。这仅在使用`-n`或`-p`循环命令行标志调用 Ruby 时可用。

*   `Kernel#gsub(pattern, replacement)`或`Kernel#gsub(pattern) { |...| block }`仅在使用`-n`或`-p`循环命令行标志调用 Ruby 时可用。这等同于`$_.gsub`。

*   `Kernel#j(*objects)`和`Kernel#jj(*objects)`都是`puts JSON.generate`的快捷方式，用于将对象输出到控制台。`j`版本在单行打印，等同于对每个对象参数调用`JSON::generate(obj, :allow_nan => true, :max_nesting => false)`。`jj`版本在多行打印，等同于调用`JSON::pretty_generate(obj, :allow_nan => true, :max_nesting => false)`。

*   `Kernel#lambda { block }`将其代码块转换为具有 lambda 语义的`Proc`对象，如将代码块用作对象中所述。

*   `Kernel#p(*objects)`是`$stdout.write(object.inspect, "\n")`的快捷方式，用于每个作为参数传递的对象。

*   `Kernel.pretty_inspect`等同于`PP.pp(self, "".dup)`，仅在调用`require "pp"`后有效。

*   `Kernel#print(*objects)`是`$stdout.print(*objects)`的快捷方式。

*   `Kernel#proc { block }`将其代码块转换为具有 proc 语义的`Proc`对象，如将代码块用作对象中所述。

*   `Kernel#pp(*objects)`是`PP.pp(obj)`的快捷方式，返回对象的格式化打印形式。

*   `Kernel#puts(*objects)`是`$stdout.puts(*objects)`的快捷方式。

*   `Kernel#rand(max = 0)`是`Random.rand(max)`的快捷方式。

*   `Kernel#srand(number = Random.new_seed)`为未来的`rand`使用设置随机数生成器的种子。

*   `Kernel#sub(pattern, replacement)`或`Kernel#sub(pattern) { |...| block }`仅在使用`-n`或`-p`循环命令行标志调用 Ruby 时可用。这等同于`$_.sub`。

*   `Kernel#y(*objects)`等同于`YAML.dump_stream(*objects)`，用于格式化输出，常在`irb`中使用。

### 格式化

`Kernel#printf(format_string, *objects)`方法（别名为`sprintf`，以及`IO#printf`和`ARGF.printf`方法）都返回将`format_string`应用于任何附加参数后得到的字符串。在格式字符串中，除格式序列外的任何字符都会被复制到结果中。

格式序列由一个百分号组成；后跟可选的标志、宽度、精度指示符、一个可选的名称，然后以字段类型字符结束。字段类型控制如何解释相应的`sprintf`参数，而标志会修改这种解释。

标志字符列在下表中：

* * *

表 24. 格式字符串标志字符

| 标志 | 适用对象 | 含义 |
| --- | --- | --- |
| ␣ (空格) | bdEefGgiouXx | 在正数开头留一个空格。 |
| *digit*$ | 所有 | 指定此字段的绝对参数编号。绝对和相对参数编号不能在`sprintf`字符串中混合使用。 |
| # | beEfgGoxX | 使用替代格式。对于转换`b`、`o`、`X`和`x`，分别在结果前添加`b`、`0`、`0X`、`0x`。对于`E`、`e`、`f`、`G`和`g`，即使后面没有数字，也强制添加小数点。对于`G`和`g`，不移除尾随零。 |
| + | bdEefGgiouXx | 在正数前添加加号。 |
| - | 所有 | 左对齐此转换的结果。 |
| 0 (零) | bdEefGgiouXx | 用零填充，而不是空格。 |
| * | 所有 | 使用下一个参数作为字段宽度。如果为负数，则左对齐结果。如果星号后跟数字和美元符号，则使用指定的参数作为宽度。 |

* * *

字段宽度是一个可选的整数，后面可选地跟一个句点和精度。宽度指定将为该字段写入结果的最小字符数。对于数值字段，精度控制显示的小数位数。如果精度为 0，则数字零将转换为零长度字符串。对于字符串字段，精度决定从字符串复制的最大字符数。因此，格式序列`%10.10s`将始终为结果贡献恰好十个字符。

字段类型字符列在下表中：

* * *

表 25. 格式字符串字段字符

| 字段 | 转换 |
| --- | --- |
| A | 与`%a`相同，但使用大写`X`和`P`。 |
| a | 将浮点数转换为十六进制表示`0xsignificandp*decimal-exp*`。 |
| B | 将参数作为二进制数转换（如果使用`#`修饰符，则为`0B0101`）。 |
| b | 将参数作为二进制数转换（如果使用`#`修饰符，则为`0b0101`）。 |
| c | 参数是单个字符的数字代码。 |
| d | 将参数作为十进制数转换。 |
| E | 等同于`e`，但使用大写`E`表示指数。 |
| e | 将浮点参数转换为指数表示法，小数点前有一位数字。精度决定小数位数（默认为六位）。 |
| f | 将浮点参数转换为`[␣&#124;-]ddd.ddd`格式，其中精度决定小数点后的位数。 |



| G | 等同于 `g`，但在指数形式中使用大写 `E`。 |

| g | 如果指数小于 -4 或大于等于精度，则使用指数形式转换浮点数；否则使用 `d.dddd` 形式。 |

| i | 与 `d` 相同。 |

| o | 将参数转换为八进制数。 |

| p | 参数的 `inspect` 值。 |

| s | 参数是要替换的字符串。如果格式序列包含精度，则最多复制该数量的字符。 |

| u | 将参数视为无符号十进制数。 |

| X | 将参数转换为大写字母的十六进制。负数将显示两个前导句点（表示无限多个前导 `FF`）。 |

| x | 将参数转换为十六进制。负数将显示两个前导句点（表示无限多个前导 `FF`）。 |

* * *

以下是一些 `sprintf` 的使用示例：

[ref_meta_ruby/sprintf_1.rb](http://media.pragprog.com/titles/ruby5/code/ref_meta_ruby/sprintf_1.rb)

| ​  | `sprintf("%d %04x", 123, 123)` ​*# => "123␣007b"*​ |

| ​  | `sprintf("%08b '%4s'", 123, 123)` ​*# => "01111011␣'␣123'"*​ |

| ​  | `sprintf("%1$*2$s %2$d %1$s", "hello", 8)` ​*# => "␣␣␣hello␣8␣hello"*​ |

| ​  | `sprintf("%1$*2$s %2$d", "hello", -8)` ​*# => "hello␣␣␣␣-8"*​ |

| ​  | `sprintf("%+g:% g:%-g", 1.23, 1.23, 1.23)` ​*# => "+1.23:␣1.23:1.23"*​ |

你可以将哈希作为第二个参数传递，并将此哈希中的值插入字符串。在百分号和字段类型字符之间可以使用 `<name>` 表示法，此时将使用该名称在哈希中查找值，并根据字段规范格式化该值。`{name}` 表示法等同于 `<name>s`，将相应的值作为字符串替换。你可以在开头的百分号和 `{` 之间使用宽度和其他标志字符。以下是一个示例：

[ref_meta_ruby/sprintf_2.rb](http://media.pragprog.com/titles/ruby5/code/ref_meta_ruby/sprintf_2.rb)

| ​  | `sprintf("%<number>d %04<number>x", number: 123)` ​*# => "123␣007b"*​ |

| ​  | `sprintf("%08<number>b '%5{number}'", number: 123)` ​*# => "01111011␣'␣␣123'"*​ |

| ​  | `sprintf("%6<k>s: %<v>s", k: "Dave", v: "Ruby")` ​*# => "␣␣Dave:␣Ruby"*​ |

| ​  | `sprintf("%6{k}: %{v}", k: "Dave", v: "Ruby")` ​*# => "␣␣Dave:␣Ruby"*​ |

### Ruby 运行时信息

`Kernel` 模块包含许多返回内部 Ruby 信息各个部分的方法。`Kernel` 中的一些方法可以告诉你当前在系统中的位置以及可用的内容。

一个常用的方法是 `Kernel#block_given?`，如果当前方法被传递了一个块，则返回 `true`，因此如果调用 `yield`，它将执行该块。

当使用显式接收者调用 `class` 方法时，返回该对象所属类的 `Class` 对象。

`Kernel#__dir__` 返回调用它的文件所在目录的路径。它与 `__FILE__` 相关，后者是一个全局可用的值，而不是 `Kernel` 的方法。`__dir__` 的值等同于 `File.dirname(File.realpath(__FILE__))`。

`Kernel#__callee__` 返回当前方法的名称，如果在方法上下文之外则返回 `nil`。如果方法通过别名调用，则返回该别名，而不是原始名称。`Kernel#__method__` 返回当前方法，如果方法通过别名调用，则返回原始名称。

`__callee__` 的反面是 `Kernel#caller(start = 1, length = nil)`，也可以调用为 `Kernel#caller(range)`。`caller` 方法返回当前执行栈或回溯。它返回格式为 `file:line: in method` 的字符串（相关方法 `Kernel#caller_location` 接受相同的参数，但返回一个 Ruby 对象数组）。如果它接受 `start` 和 `length` 参数，则 `start` 参数是返回数组开始的索引（你可以将其视为栈顶被丢弃的条目数）。`length` 参数限制返回的条目数；否则，返回整个调用栈。`range` 参数表示应返回的调用栈子集。

你可以使用 `Kernel#binding` 方法获取整个绑定。`binding` 返回一个 `Binding` 类的对象，其中包含当前点的所有局部变量信息。

`Binding` 类的对象封装了代码中某个特定位置的执行上下文，并保留此上下文以供将来使用。在此上下文中可访问的变量、方法、`self` 的值以及可能的迭代器块都被保留。`binding` 对象响应 `local_variables` 方法，并返回绑定中已定义的局部变量的符号列表。`local_variable_get(symbol)` 方法返回绑定中局部变量的值，而 `local_variable_set(symbol, obj)` 方法设置绑定中局部变量的值。局部变量列表可直接通过 `Kernel#local_variables` 获取，全局变量列表也可通过 `Kernel#global_variables` 获取。

### 系统信息

`Kernel` 中的几个方法允许你与底层操作系统交互。

#### 执行系统命令

几个方法允许你执行操作系统命令。

如 ​*Command Expressions*​ 中所示，使用反引号发送系统命令被定义为 `Kernel#` 方法，该方法执行命令并返回一个包含原本会输出到 `$stdout` 的任何输出的字符串。它还将全局变量 `$?` 设置为命令的返回状态。

`Kernel#exec(command, *options)` 方法通过运行给定的外部命令替换当前进程，结束当前进程。命令的行为取决于参数。有几种可能性：

*   唯一的参数是一个命令字符串，它不包含换行符或任何元字符 `?*?{}[]<>()~&amp;|$;'"`。在这种情况下，Ruby 在不加载操作系统 shell 的情况下调用命令。

*   如果单个命令字符串确实包含换行符或元字符，则在默认 shell 中执行，并在执行前受 shell 扩展影响。在 Unix 系统上，Ruby 通过在前面加上 `sh -c` 来实现这一点。在 Windows 下，它使用 `RUBYSHELL` 或 `COMSPEC` 中的 shell 名称。

*   如果给出多个参数，则第一个参数是命令，第二个及后续参数作为参数传递给命令，不进行 shell 扩展。

*   如果第一个参数是两个元素的数组而不是字符串，则第一个元素是要执行的命令，第二个参数用作 `argv[0]` 值，该值可能出现在进程列表中。

这些版本中的任何一个都可以有一个前置参数，该参数是一个哈希（因此签名是 `Kernel#exec(hash, command, *options)`），并添加到子 shell 中的环境变量。键必须是字符串。值为 `nil` 的条目会清除相应的环境变量。任何版本都可以有一个最终参数 `options`，如果存在的话。它是一个控制子 shell 设置的哈希。

`Kernel#fork [{ block }]` 方法接受一个可选的块。如果给出了块，它会派生一个子进程，并在该子进程中执行块。如果没有给出块，`fork` 会在操作系统中运行两次，父进程获得返回值 `nil`，子进程获得进程 ID。有关更多用法，请参见 ​*Blocks and Subprocesses*​。



方法 `Kernel#spawn(command, options = "")` 或 `Kernel#spawn(environment, command, options = "")` 用于执行给定的命令并返回其进程 ID。`spawn` 方法不会阻塞 Ruby 程序。如果你使用它，并且需要等待命令完成，你应该调用 `Process.wait(pid)`。`environment` 参数（如果提供）用于设置环境变量。有许多可能影响执行的边缘情况选项，请查阅官方文档。

类似的 `Kernel#system` 方法具有相同的参数模式，它在子 shell 中执行命令并等待命令完成，如果命令执行成功则返回 `true`，如果报告非成功退出状态则返回 `false`，如果命令失败且未报告状态则返回 `nil`。

### I/O

方法 `Kernel#gets(sep = $/, limit = nil)` 或 `Kernel#gets(limit)`，在不带参数调用时，从标准输入返回下一行文本，即直到遇到行结束符的所有文本。在指定了命令行文件并放置在 `ARGV` 中（或以其他方式为 `ARGV` 赋值）的程序中，`gets` 将从 `ARGV` 读取下一行。可选参数指定非标准的行分隔符。与其他 I/O 方法一样，如果参数是 `nil`，它将读取流的全部内容（或当前 `ARGV` 文件的全部内容），空字符串参数会读取直到遇到两个连续的行分隔符。如果参数是整数，则限制读取的字节数。具有相同参数签名的方法 `Kernel#readline` 与之相同，不同之处在于如果流已结束，它会引发异常，并且它接受一个关键字参数 `chomp:`，用于确定是否移除分隔符字符。方法 `Kernel#readlines`（同样是相同的参数签名）返回一个行数组，读取直到输入流结束。它具有与 `readline` 相同的参数，此外它还接受与第 29 章 库参考：输入、输出、文件和格式 中描述的其他方法相同的编码选项。

`gets` 的对应方法是 `Kernel#puts(*objects)`，它将其对象打印到标准输出。它与调用 `$stdout.puts(objects)` 相同，后者等同于 `$stdout.print(*objects)`。`print` 和 `puts` 之间的区别在 打印内容 中介绍。

```ruby
ARGV << "testfile"
print while gets
```

*输出：*

```
This is line one
This is line two
This is line three
And so on...
```

方法 `Kernel.open(path, mode = "r", permissions = 0666, **options) [{ |io| ... }]` 执行很多操作。它有三种模式：

*   如果 `path` 是一个普通字符串，则该字符串被视为文件路径，其行为本质上与调用 `File.open(path, mode, permissions, options)` 相同。

*   如果 `path` 参数是一个管道字符后跟一个 shell 命令，则该 shell 命令将在新的子进程中运行，并返回一个连接到该子进程的流。如果有块参数，则流将传递给块，并在块结束时关闭流。

*   如果 `path` 参数恰好是 `|-`，则进程会分叉，返回给父进程的值是一个连接到子进程的流，返回给子进程的值是 `nil`，因此你可以区分两者。同样，块参数会接收到流，并且流在块结束时自动关闭。

`Kernel` 模块功能很多，一些不太常用的方法已被省略。特别是，如果你正在进行特定于 Unix 的操作系统交互，你应该查阅官方文档。

## Method

Ruby 的 `Method` 对象表示一个附加（技术术语是“绑定”）到特定接收者的方法。你通过 `Object#method(name)` 创建 `Method` 对象，它返回给定名称的方法对象。

一旦你有了方法对象，你可以使用 `call(*, **, &)` 调用该方法，它将参数转发给方法，并使用方法对象的接收者调用它。`call` 方法有别名 `[]` 和 `===`。

你可以使用 `Method#<<(other_proc)` 以函数式编程风格组合 Ruby 方法，它接受一个 proc 或可调用对象作为右侧，并返回一个新的 proc。新的 proc 接受参数，调用 `other_proc`，然后使用调用 `other_proc` 的结果调用给定的方法。`Method#<<(other_proc)` 的对应方法是 `Method#>>(other_proc)`，它返回一个新的 proc，该 proc 调用此方法，然后将结果传递给 `other_proc`。这里有一个例子：

[ref_meta_ruby/compose_methods.rb](http://media.pragprog.com/titles/ruby5/code/ref_meta_ruby/compose_methods.rb)

```ruby
class Foo
  def triple(x)
    x + x + x
  end
end

squarer = proc { |x| x * x }
foo_instance = Foo.new
method = foo_instance.method(:triple)

pointing_left = (method << squarer)
pointing_right = (method >> squarer)

pointing_left.call(5) # => 75
pointing_right.call(5) # => 225
```

方法接受的参数数量称为方法的元数（arity），`Method#arity` 返回该方法的元数值。如果方法具有可变数量的参数，`arity` 返回必需参数的数量 * -1 - 1，因此签名为 `(a, b, *c)` 的方法返回的元数为 -3。所有关键字参数被统视为一个参数，如果任何单个关键字参数是必需的，则该参数就是必需的。用 C 编写的接受可变参数的内部方法返回 -1。

你可以用方法做的另一件函数式编程的事情是使用 `Method#curry(arity = nil)`。柯里化（Currying）是创建具有较低元数的新方法的术语。`curry` 方法返回一个新的 proc。用少于原始方法所需参数数量的参数调用该 proc，会返回一个新的 proc，该 proc 保存这些参数。你可以用更多参数再次调用新的 proc，直到最终有足够的参数匹配原始方法，此时将调用原始方法。如果原始方法接受可变数量的参数，则 `arity` 参数用于指定你希望整个过程在调用原始方法之前接受多少参数：

[ref_meta_ruby/curry.rb](http://media.pragprog.com/titles/ruby5/code/ref_meta_ruby/curry.rb)

```ruby
class Currier
  def add_four_things(a, b, c, d)
    a + b + c + d
  end
end

currier = Currier.new
add_two_things = currier.method(:add_four_things).curry.call(1, 2)
add_two_things.call(3, 4) # => 10

add_one_thing = add_two_things.call(5)
add_one_thing.call(7) # => 15
```

`Method` 类在调试或研究代码时很有用。在 `irb` 或代码中，你可以获取一个 `Method` 对象并了解它的定义位置以及如何调用它。你可以使用 `Method#name` 获取方法的名称，使用 `Method#original_name` 获取别名方法的原始名称。`Method#receiver` 返回方法绑定到的对象，`Method#owner` 是定义该方法的类或模块。`Method#source_location` 返回一个包含方法定义位置的文件名和行号的数组。`Method#inspect` 在一个字符串中显示许多这些细节。

你可以使用 `Method#unbind` 解绑方法，它返回一个 `UnboundMethod`，参见 Unbound Method。

## Module

`Module` 类是你使用 `module` 关键字声明的任何模块的类。每个模块都是 `Module` 类的一个实例。`Class` 类是 `Module` 类的子类，因此它继承了此处描述的所有功能。



你可以使用 `Module.new [{block}]` 创建一个匿名模块，代码块的主体就是模块的内容。你可以将模块赋值给一个变量。如果该变量名以大写字母开头，那么它就是一个常量，你可以像对待以更常见方式创建的模块一样对待它。

### 关于模块的信息

`Module` 类提供了许多方法，允许你动态访问关于模块或类的信息。

#### 模块（和类）的层次结构

你可以比较两个模块以确定它们之间的关系。模块通过包含（inclusion）定义了“宇宙飞船操作符”（spaceship operator），因此 `module <=> other_module` 在 `module` 包含 `other_module` 时返回 `-1`，在 `module` 与 `other_module` 是同一个模块时返回 `0`，在 `module` 被 `other_module` 包含时返回 `+1`，或者在 `module` 与 `other_module` 没有关系时返回 `nil`。

至于其他比较运算符 `<`、`<=`、`==`、`>` 和 `>=`，它们的行为类似于层次结构查询。如果一个模块被包含在（或是另一个模块的父类）另一个模块中，则认为它大于另一个模块。其他运算符也相应地定义。如果模块之间没有关系，所有运算符都返回 `nil`。

[ref_meta_ruby/module_comp.rb](http://media.pragprog.com/titles/ruby5/code/ref_meta_ruby/module_comp.rb)

```ruby
module Mixin
end

module Parent
  include Mixin
end

module Unrelated
end

Parent > Mixin  # => false
Parent < Mixin  # => true
Parent <= Parent  # => true
Parent < Unrelated  # => nil
Parent > Unrelated  # => nil

Parent <=> Mixin  # => -1
Parent <=> Parent  # => 0
Parent <=> Unrelated  # => nil
```

三等号（triple-equal）相等运算符 `===`，例如 `User === u`，如果右侧的对象是该模块或其后代模块的实例，则返回 `true`。当左侧是 `Class` 而不是 `Module` 时，这也很有用。

`ancestors` 方法返回一个数组，包含此模块中所有被包含（included）或前置（prepended）的模块。对于类，`ancestors` 还包括超类，因此结果是当调用此模块或类时的方法查找顺序。

#### 模块（和类）的属性

许多 `Module` 方法允许你访问模块的组成部分。例如，名称可以通过 `Module#name` 访问。`Module#singleton_class?` 方法在模块是单例类时返回 `true`，在它是普通模块时返回 `false`。

类变量使用 `@@` 定义，你可以使用 `Module#class_variables` 方法获取所有已知类变量的列表。返回值是一个符号名称列表，带有 `@@` 前缀。你可以使用 `Module#class_variable_get(name)` 获取特定类变量的值，该方法接受变量名作为符号或字符串（带 `@@` 前缀），并返回当前值。`Module#class_variable_set(name, value)` 方法接受相同的名称参数，并将其值设置为值参数。`Module#class_variable_defined?(name)` 方法接受相同的名称参数，如果变量已定义则返回 `true`，而 `Module#remove_class_variable(name)` 方法接受相同的名称参数，并取消定义该名称的变量。

对于在模块或类中定义的常量，也有类似的模式。`Module#constants(inherit = true)` 方法返回一个数组，包含模块中定义的所有常量的符号名称。常量也有 getter 和 setter。`Module#const_get(name, inherit=true)` 方法接受常量名作为符号或字符串，返回其当前值，如果常量未定义则引发 `NameError`。在这两个方法中，如果 `inherit` 参数为 `true`，则对常量的搜索也包括在当前模块中已包含的模块中定义的常量。

`Module#const_set(name, value)` 方法接受常量名作为字符串或符号，并将其值设置为新值。如果常量不存在，则创建它；如果名称不以大写字母开头或以其他方式无效，则引发 `NameError`。如果常量已有值，该值将被更改，但会引发警告。

常量还有两个其他有趣的方法。`Module#const_source_location(name, inherit=true)` 方法接受一个常量名，并返回一个两元素数组 `[filename, line_number]`，表示常量在源代码中定义的位置。如果常量不存在，它返回 `nil`，但如果常量存在但没有源位置，它返回一个空数组。如果常量是在 Ruby 的内部 C 库中定义的而不是在 Ruby 代码中，可能会发生这种情况。`inherit` 参数的含义与前面描述的相同。

`Module#const_missing(name)` 方法类似于 `method_missing`。它是一个钩子（hook），在查找常量但未找到时调用。常量的名称作为符号传递给 `const_missing`，该方法的返回值作为常量的值返回。

你也可以用方法来追踪方法。`Module#instance_methods(include_super = true)` 返回一个数组，包含所有非私有实例方法的符号名称。如果 `include_super` 为 `false`，则不包括来自超类或其他已包含模块的方法。`Module#instance_method(method_name)` 接受方法名作为符号，并将该方法作为 `UnboundMethod` 对象返回，如果方法不存在则引发 `NameError`。`Module#method_defined?(method_name, inherit=true)` 如果方法在模块中作为公共或受保护方法存在，则返回 `true`。如果 `inherit` 为 `false`，则只在模块本身中查找。

有类似的方法明确只返回特定安全级别的方法：

*   `private_instance_methods`、`protected_instance_methods` 和 `public_instance_methods` 都接受一个可选参数 `include_super=true`，其行为与 `instance_method` 相同，只是它们只返回该给定安全级别的方法。

*   `private_method_defined?`、`protected_method_defined?` 和 `public_method_defined?` 都接受 `(method_name, inherit=true)`，其行为与 `method_defined` 相同，只是它们只在方法属于该安全级别时才返回 `true`。

### 修改模块

`Module` 的许多方法实际上会在模块加载时改变其行为。我们之前已经见过很多这样的方法。它们看起来像命令，但实际上是 `Module` 的方法，通常在模块定义内部以隐式接收者调用。

`Module#alias_method(new_name, old_name)` 方法使新名称成为旧名称所引用方法的副本。即使旧名称处的方法被重新定义，新名称也指向现有方法。

我们在第 3 章 类、对象和变量 中见过 `attr` 系列方法。`Module#attr_reader(*names)` 接受一个名称列表（作为符号或字符串），并为每个名称创建一个 getter 方法（别名为 `attr`），而 `Module#attr_writer(*names)` 接受名称列表并为每个名称创建一个 setter 方法，`Module#attr_accessor(*names)` 为每个名称同时创建 getter 和 setter 方法。



我们之前在第 6 章​*共享功能：继承、模块与混入*​中已经见过`include`和`prepend`。它们被实现为`Module`类的方法，接受一个或多个模块作为参数。在内部，`include`调用名为`Module#append_features(module)`的方法，该方法实际将模块的元素添加到调用链中。类似地，`prepend`调用名为`Module#prepend_features(module)`的方法。还有`Module#included_modules`，它返回一个数组，包含在接收模块或其某个祖先模块中包含或前置的所有模块；以及`Module#included?(module)`，如果参数模块已被包含或前置在接收模块或其某个祖先模块中，则返回`true`。`Module#extend_object(obj)`方法在内部被`Object#extend`用于处理扩展。

细化方法`refine`和`using`，如​*使用细化*​中所见并有更详细描述，也被定义为`Module`方法。`Module#refine(module) {block}`接受一个类或模块作为参数，以及一个在其中为该类或模块定义新方法的代码块。`Module#using(module)`接受一个执行此类细化的模块作为参数，并在当前上下文中应用该细化。

我们还介绍了方法访问控制，你可以在​*指定访问控制*​中看到各种级别的定义。这些控制特性被实现为`Module`的方法：`Module#private(*method_names)`、`Module#protected(*method_names)`和`Module#public(*method_names)`。所有这三个方法的工作方式相同。当不带参数调用时，它们会更改在方法调用之后定义的方法的默认访问级别。当带有一个或多个符号，或一个符号数组调用时，这些符号被视为模块中的方法名，并且这些方法的访问级别会相应更改。由于`def`返回一个符号，你可以像`private def foo`或`protected def bar`这样内联设置访问权限。

`Module`的几个附加方法接受一个或多个方法或常量名称，并对该方法或常量执行某些操作。名称可以是字符串或符号：

*   `Module#module_function(*names)`将已定义为实例方法的现有方法变为模块方法，这意味着可以使用`Module.method`语法调用它。模块方法是一个副本，因此原始方法可以更改而不影响它。实例版本变为私有。与访问控制方法一样，如果`module_function`不带参数调用，它将成为代码中稍后定义的任何方法的默认设置。

*   `Module#private_class_method(*names)`使现有的类方法变为私有。

*   `Module#private_constant(*symbols)`使现有的常量变为私有。

*   `Module#public_class_method(*names)`使现有的类方法变为公共。

*   `Module#public_constant(*symbols)`使现有的常量变为公共。

*   `Module#remove_method(symbol)`从模块或类中移除该方法（仅一个参数）。

*   `Module#remove_const(symbol)`从模块或类中移除该常量（仅一个参数）。

*   `Module#ruby2_keywords(*names)`使给定的方法使用 Ruby 2 语义而非 Ruby 3 来处理位置参数和关键字参数。这有时对于与旧代码的兼容性很有用。

*   `Module#undef_method(name)`从模块或类中移除该方法，但与`remove_method`不同，后续对该方法的调用不会在超类或包含的模块中查找该方法。

### 执行动态代码

`Module`的几个方法允许你在模块上下文中在运行时执行任意代码。

方法`Module#class_eval`（别名为`module_eval`）有两种不同的形式。第一种形式是`Module#class_eval(string, filename = nil, line_number = nil)`。这种形式在模块上下文中求值字符串。如果提供了文件名和行号，这些将在求值文本时发生任何错误时使用，并且也作为字符串中定义的任何方法的源位置。你可以使用 heredoc 作为字符串：

[ref_meta_ruby/class_eval.rb](http://media.pragprog.com/titles/ruby5/code/ref_meta_ruby/class_eval.rb)

```ruby
class EmptyClass
end
EmptyClass.module_eval <<-STRING, __FILE__, __LINE__ + 1
  def greeting()
    "Hi There!"
  end
STRING

puts EmptyClass.new.greeting
```

*输出：*

```
Hi There!
```

第二种形式接受一个块参数`Module#class_eval {|module|}`，并在字符串的上下文中求值该块，将模块作为参数传递给块。在两种情况下，执行代码的返回值都是执行方法的返回值。

类似的方法`Module#class_exec(...)`（别名为`module_exec`）接受一个块。与`class_eval`不同，传递给`class_exec`的参数将传递给块。然后该块将在类上下文中执行，并且与`class_eval`一样，可用于添加类或模块方法。

要添加实例方法，你可以使用`Module#define_method(symbol) {block}`。此方法在接收类或模块中动态创建一个实例方法。块是方法的主体，块接受的任何参数都预期是调用时新方法的参数。除了块之外，还可以传递第二个参数，该参数是`Proc`、`Method`或`UnboundMethod`。

### 事件钩子

Ruby 在`Module`中有几个回调方法，如果定义了，当事件发生时会自动调用，通常但不一定是在代码加载时：

*   `Module#const_added(constant_name)`在新常量添加到模块后调用。参数是新常量的名称。

*   `Module#extended(other_module)`在模块用于通过`extend`扩展另一个模块或类后，以扩展模块作为参数调用。因此，给定`module Foo; extend Bar; end`，方法`Bar#extended`将以`Foo`作为参数被调用。

*   `Module#included(other_module)`在模块通过`include`包含到另一个模块后，以包含模块作为参数调用。因此，给定`module Foo; include Bar; end`，方法`Bar#included`将以`Foo`作为参数被调用。

*   `Module#method_added(method_name)`在方法添加到模块或类后调用，以新方法的名称作为参数。

*   `Module#method_removed(method_name)`在方法从模块或类中移除后调用，以要移除的方法的名称作为参数。

*   `Module#method_undefined(method_name)`在方法从模块或类中未定义后调用，以要未定义的方法的名称作为参数。

*   `Module#prepended(other_module)`在模块通过`prepend`前置到另一个模块后，以前置模块作为参数调用。因此，给定`module Foo; prepend Bar; end`，方法`Bar#prepended`将以`Foo`作为参数被调用。

## Object

`Object`是 Ruby 中（几乎）所有类的父类，除非一个类显式继承自`BasicObject`。因此，它的方法对所有对象都可用，除非被显式覆盖。

`Object`混入了`Kernel`模块，使得内置的内核函数全局可访问（参见​*Kernel*​）。这里讨论的`Object`类的方法主要与 Ruby 的面向对象语义有关。



关于 Ruby 实际实现的一个有趣事实是，即使这些在此处（以及 Ruby 官方文档中）被记录为 `Object` 一部分的方法，实际上都在内部定义于 `Kernel` 中。你可以通过调用 `Object` 中任何 `Method` 对象的 `owner` 来证明这一点，例如 `Object.instance_method(:itself).owner`。官方文档有一个特殊情况，其中某些方法的文档被放在 `Object` 文档中而非 `Kernel` 文档中，我们在此处也保留了这种区分。但当你读到这些时，文档可能已经更改。

### 比较

`Object` 类默认不包含 `Comparable`，但它确实定义了 `<=>` 运算符，如果两个对象相同则返回 `0`，如果不同则返回 `nil`。这对于排序或比较没有用处，因此如果你需要这种行为，你的子类应该重新定义 `<=>` 并包含 `Comparable`。

`Object` 中有四种不同的相等性方法：`==`、`===`、`eql?` 和 `equal?`。它们的行为略有不同。

*   对于 `Object`，`==` 在比较的两个对象是内存中的同一个对象时返回 `true`。此方法经常被子类重写，以具有更类似于 `eql?` 的行为。

*   `===` 在 `Object` 中被定义为与 `==` 相同，但预计它会被子类重写，以便在 case 语句中提供匹配行为。

*   `eql?` 对于 `Object` 的实例等同于 `==`。重写 `eql?` 的子类也应该使用相同的值语义重写 `hash`。

*   `equal?` 在比较的两个对象是内存中的同一个对象时返回 `true`。这不应该被子类重写。

Ruby 提供了 `Object#object_id` 或 `Object#__id__`，用于确定两个对象在内存中是否相同。

### 方法和变量

`Object` 类允许你访问实例变量和实例方法。

你可以使用 `Object#instance_variable_get(name)` 检索任何实例变量的值，其中 name 是一个符号或字符串，并且必须以 `@` 符号开头。如果变量尚未定义，它返回 `nil`；如果名称不是有效名称，它将引发 `NameError`。否则，它将返回该实例变量的当前值。你可以使用 `Object#instance_variable_set(name, object)` 设置值，其中 name 与 getter 方法中相同，并且如果实例变量不存在，它将被创建。你可以使用 `Object#instance_variables` 获取所有当前定义的实例变量的数组，并且你可以使用 `Object#instance_variable_defined?(name)` 获取一个布尔值 `true`/`false`，表示是否定义了值，同样，名称必须以 `@` 符号开头。请注意，这意味着即使实例变量方法在技术上是私有的，如果外部对象足够强烈地想要访问它们，它们对外部对象也是可访问的。

对于方法，你可以使用 `Object#methods(regular = true)` 获取对象可用的公共和受保护实例方法的列表。如果 `regular` 参数为 `false`，你将获得单例方法的列表，而不是，我想你会说，常规方法。你可以使用 `Object#method(name)` 搜索特定方法，该方法将方法作为 `Method` 对象返回，参数可以是字符串或符号。

你可以通过访问类型限制方法：`Object#public_methods(all = true)`、`Object#protected_methods(all = true)`、`Object#private_methods(all = true)` 和 `Object#singleton_methods(all = true)`。在每种情况下，如果 `all` 参数为 `false`，则仅返回接收对象本身的方法，而不是接收对象及其所有超类的方法。如果出于某种原因你有一个私有单例方法，`singleton_methods` 列表将排除私有单例方法。

你可以使用 `Object#public_method(name)`、`Object#protected_method(name)` 和 `Object#singleton_method(name)` 搜索单个方法。似乎没有类似的方法只返回私有方法。

当我们谈论单例时，还有 `Object#singleton_class`，它返回对象的单例类作为 `Class` 类型的实例。你可以使用 `Object#define_singleton_method(symbol) {block}` 或 `Object#define_singleton_method(symbol, proc)` 以编程方式向单例类添加方法，其语义类似于 `Module#define_method`，`proc` 或 block 是方法体，`symbol` 是名称，该方法被添加到对象的单例类中。

你可以使用 `Object#send(name, ...)` 以编程方式向对象发送消息。名称可以是符号或字符串，并且与该名称对应的方法将被调用，`send` 的任何剩余参数将被传递。`send` 方法被别名为 `__send__`，这更安全，因为某些对象可能有自己的名为 `send` 的方法。`send` 方法可用于调用私有方法，如果你想将此功能限制为公共方法，则可以使用 `Object#public_send(name, ...)`。

你可以通过调用 `Object.freeze` 防止对象被修改。后续尝试修改对象将引发 `FrozenError`。你可以使用 `Object.frozen?` 判断对象是否被冻结。

你可以使用 `Object#dup` 创建对象的浅拷贝——浅拷贝意味着创建一个新对象，但任何引用的对象不会被复制。

### 查询

一些方法允许你以各种方式查询对象。例如，`Object#hash` 返回用于哈希比较的整数值。实际的 `Hash` 对象使用此值来确定两个对象在作为哈希键时是否相同。

你需要在子类中重写此方法，使得两个 `eql?` 的对象在调用 `hash` 时也具有相同的结果。通常，如果你的子类具有与“每个对象的所有实例值都相同”不同的相等性定义，则需要这样做。（例如，你可能有一个与相等性无关的实例值）。建议如果你重写该方法，请使用类本身和你组合的所有值的 `hash`，而不是自己编写函数，例如 `[self.class, first_name, last_date, birth_date].hash`。

你可以使用 `Object#inspect` 获取对象的内部字符串表示，使用 `Object#to_s` 获取对象的外部字符串表示。

有几种略有不同的机制用于布尔测试对象是否与类相关：

*   `Object#instance_of?(class)` 在对象恰好是类的实例时返回 `true`。

*   `Object#is_a?(other_class)`，别名为 `Object#kind_of?(other_class)`，在对象是 `other_class` 的实例、`other_class` 子类的实例，或者 `other_class` 是类中包含的模块时返回 `true`——换句话说，如果 `other_class` 在对象的祖先列表中。

*   `Object#respond_to?(name, include_all = false)`，其中 name 是表示方法的字符串或符号，如果对象将实际响应此方法，`respond_to?` 返回 `true`。除非 `include_all` 参数设置为 `true`，否则仅包含公共方法。在返回 `false` 结果之前，Ruby 将调用 `respond_to_missing?(name, include_all = false)`（如果存在）。此方法应与对象的 `method_missing` 行为匹配，以便具有 `method_missing` 的对象的 `respond_to?` 行为与其实际行为一致。

Ruby 还提供了 `Object#nil?`，如果对象是 `nil` 则返回 `true`，以及 `Object#itself`，它返回接收者。`itself` 方法在方法链或块内部可能很有用。

### 复制



你可以使用 `Object#dup` 或 `Kernel#clone(freeze: nil)` 来创建对象的浅拷贝。所谓“浅拷贝”，是指创建了一个新对象。新对象的实例变量是原始对象实例变量的新副本。但这些实例变量所引用的任何对象都不会被复制；新的副本将继续指向现有的对象。例如，如果你的对象有一个实例数组，数组会被复制，但数组中的实例不会被复制。Ruby 没有深拷贝机制，不过 Ruby on Rails 确实添加了一个。

这两种方法的行为略有不同。`dup` 方法复制表示对象状态的实例变量，而 `clone` 则复制实例变量加上对象的单例类，以及原始对象的冻结状态（不过如果设置了 `freeze` 参数，它会设置克隆体的冻结状态）。这种差异的一个影响是，使用 `dup` 创建的新对象不会获得使用 `extend` 添加到原始对象的任何模块，因为这些模块会位于单例类中。如果新对象是使用 `clone` 创建的，这些模块扩展也会被复制。

版权所有 © 2024, The Pragmatic Bookshelf.

# 第 28 章

库参考：枚举器与容器

在本章中，我们将更深入地探讨 Ruby 的集合类，特别是那些基于 `Enumerable` 模块的功能，该模块是 Ruby 中所有容器类功能的基础。目标是为你提供更多关于如何使用这些类的信息，并将相关功能放在一起讨论，以便你浏览并可能发现可能对你有帮助的新功能。

本章并非旨在完整列出每个类、方法或选项。如需完整信息，请参阅官方 Ruby 文档 [`docs.ruby-lang.org`](https://docs.ruby-lang.org)。

在本章中，当首次提到一个方法时，我们会提供其完整名称和签名。表示法 `Foo.bar` 表示类或模块方法，而 `Foo#bar` 表示实例方法。可选参数使用 Ruby 语法及其默认值表示，如 `Foo#bar(name, size = 0)`。动态大小的参数使用 splat 语法表示，如 `Foo#bar(*files, **options)`。块参数使用花括号语法表示，并指明块的参数是什么，如 `Foo#bar { |object| block }`。可选的块参数将用方括号括起来，`Foo#bar [{block}]`。请注意，此描述语法与官方文档略有不同，并且在某些情况下，官方文档显示为多个方法签名的地方，我们选择将其显示为一个带有默认值的签名。此外，参数名称有时与官方文档不同，以使命名更清晰。

## 数组

数组是有序的、整数索引的集合，可以包含任何 Ruby 对象。数组中的对象不需要是相同类型。它们可以使用第 4 章 ​*集合、块与迭代器*​ 中讨论的字面量方括号语法创建。使用 `%w` 分隔符和空格分隔的列表可以创建字符串数组，`%i` 同样可以创建符号数组。`Array.new(size, default = nil)` 方法创建一个给定大小并填充默认对象的新数组。`Kernel#Array(object)` 方法将其参数转换为数组（如果参数还不是数组的话）。

数组实现了 `Array#each [{ |element| block}]` 并混入了 `Enumerable` 模块，因此 ​*Enumerable*​ 中描述的所有 `Enumerable` 方法都可以应用于数组。在本节中，我们将重点介绍 `Array` 在 `Enumerable` 基础之上所做的额外工作。

### 访问数组值

数组使用方括号进行访问，方括号中可以包含以下四种内容之一：

*   单个整数，如 `array[3]`。零返回数组的第一个元素，正整数向前计数，因此 `array[1]` 是第二个元素。负索引从末尾开始计数，`-1` 是最后一个元素，`-2` 是倒数第二个，依此类推。如果索引超出实际数组范围，则返回 `nil`。

*   两个用逗号分隔的整数，如 `array[2, 3]`。在这种情况下，你将获得从第一个整数表示的索引开始、长度为第二个整数表示的子数组。第一个整数的解释方式与其单独传递时相同，这意味着负数从数组末尾开始计数。如果长度超出数组末尾，你只会得到数组的末尾，而不会得到空白元素之类的内容。如果长度为负数，你会得到 `nil`；如果第一个元素恰好等于数组长度，你会得到一个空数组。

*   一个范围。在这种情况下，你将获得从范围第一个元素表示的索引开始、到范围最后一个元素表示的索引结束的子数组。同样，负数从数组末尾开始计数，这意味着你可能会得到奇怪的结果，例如 `[0, 1, 2, 3][-3..2]`，它返回 `[1, 2]`，因为 `-3` 是从末尾数第三个元素，而 `2` 在数组中比它更靠前。如果范围的起点在数组之外，你会得到 `nil`。如果范围的终点在数组之外，你会得到直到数组末尾的元素。无限范围也适用，因此 `[...-1]` 将给你除数组最后一个元素之外的所有元素。

*   一个算术序列，由 `Range#step` 和 `Numeric#step` 返回。在这种情况下，返回值基于序列中的条目。

所有方括号行为都作为方法 `Array#slice` 的别名。单参数行为也作为方法 `Array#at(index)` 工作。这两个方法的行为是，如果你完全超出数组边界，则返回 `nil`。

如果你想要不同的行为，`Array#fetch(index, default_value = nil)` 或 `Array#fetch(index) { |index| block }` 方法的行为类似于 `at`，接受单个索引参数，但 `fetch` 接受一个可选的第二个参数，该参数可以是位置参数或块。如果索引超出范围，`fetch` 的行为取决于使用哪个参数：要么返回位置参数，要么使用索引参数调用块并返回块的值。

常见用例有快捷方式：`Array#first(n = 1)` 和 `Array#last(n = 1)` 分别返回数组的第一个或最后一个元素。可选参数允许你指定多个返回值。如果可选参数为 `0`，你将得到一个空数组作为响应。方法 `Array#values_at(*indexes)` 接受任意数量的索引参数，并返回一个包含这些索引处值的新数组。

方法 `Array#dig(index, *more_indexes)` 接受任意数量的参数，获取数组在第一个索引处的值，然后向该结果发送 `dig` 消息并传递剩余参数，依此类推，直到参数用完。以下是一个示例：

```ruby
array = [1, 2, 3, 4, [5, 6], 7]
array[2] # => 3
array[-3] # => 4
array[1, 3] # => [2, 3, 4]
array[2..4] # => [3, 4, [5, 6]]
array.fetch(10, 100) # => 100
array.fetch(10) { |i| "No value at #{i}" } # => "No value at 10"
array.first # => 1
array.first(3) # => [1, 2, 3]
array.last # => 7
array.last(2) # => [[5, 6], 7]
array.values_at(2, 4, 6) # => [3, [5, 6], nil]
array.dig(-2, 1) # => 6
```



Ruby 还允许你按值搜索数组。`Array#index(object)` 或 `Array#index { |element| block }` 方法接受一个参数或一个代码块。使用参数时，它返回第一个等于该参数的元素的索引，如果没有找到则返回 `nil`。使用代码块时，`index` 返回第一个使代码块返回真值的元素的索引。如果你想查找最后一个元素，`Array#rindex` 方法执行相同的操作，但从数组末尾开始查找。

### 修改数组

Ruby 数组提供了多种赋值新值或修改数组的选项。与字符串类似，`Array#[]=` 方法会用赋值号右侧的值替换方括号查找返回的子数组，即使两部分长度不同。`Array#[]=` 方法有三种形式：`Array#[]=(index)`、`Array#[]=(range)` 和 `Array#[]=(start, length)`。

Ruby 提供了多种向数组添加和删除元素的方法，这些方法根据在数组中进行更改的位置而有所区别：

*   数组开头——可以使用 `Array#prepend(*objects)` 方法（别名为 `unshift`）将项目添加到数组开头，该方法接受多个参数并将它们添加到数组前端。`Array#shift(n = 1)` 方法返回数组的第一个元素并将其从数组中移除。可选参数允许你返回并移除任意数量的元素。

*   数组末尾——可以使用 `Array#<<(object)` 运算符（接受一个参数）或 `Array#append(*objects)` 方法（别名为 `push`，接受多个参数并将它们逐一添加到数组末尾）将项目添加到数组末尾。要检索数组的最后一个元素，`Array#pop(n = 1)` 方法返回最后一个元素并将其从数组中移除。可选参数允许你返回并移除任意数量的元素。

*   数组中的任意位置——可以使用 `Array#insert(index, *objects)` 在任意位置添加项目。`insert` 的第一个参数是索引，然后任何额外的参数都会在该位置逐一添加到数组中。要删除特定索引处的元素，`Array#delete_at(index)` 接受索引，返回该索引处的元素并将其从数组中移除。`Array#delete(object) [{ |object| block }]` 方法接受一个对象参数，并在该对象出现时将其从数组中移除。可选的代码块参数是当对象在数组中未找到时的返回值；如果没有代码块，则返回 `nil`。

`push` 和 `pop` 的组合允许你将数组视为后进先出的栈，而 `push` 和 `shift` 的组合则提供了先进先出的队列。

`Array#rotate(count = 1)` 方法在不带参数调用时，返回一个新数组，其中原数组的第一个元素现在是新数组的最后一个元素。使用正整数参数时，它执行指定次数的旋转。如果参数大于数组大小，则实际旋转的最终元素数量为 `参数 % 数组大小`。如果参数为负数，则旋转方向反转——末尾移动到开头：

| ​ | `x = [1, 2, 3, 4, 5]` |
| --- | --- |
| ​ | `x.rotate` *# => [2, 3, 4, 5, 1]* |
| ​ | `x.rotate(2)` *# => [3, 4, 5, 1, 2]* |
| ​ | `x.rotate(-1)` *# => [5, 1, 2, 3, 4]* |
| ​ | `x.rotate(-2)` *# => [4, 5, 1, 2, 3]* |

`Array#flatten(level = nil)` 方法返回一个新数组，将原数组转换为一维数组。也就是说，任何子数组都会被其原始元素替换。可选的 `level` 参数决定展平的层级数。如果参数为 `nil` 或负数，则展平所有层级：

| ​ | `[1, [2, 3], 4, [5, 6, [7, 8]]].flatten` *# => [1, 2, 3, 4, 5, 6, 7, 8]* |
| --- | --- |
| ​ | `[1, [2, 3], 4, [5, 6, [7, 8]]].flatten(1)` *# => [1, 2, 3, 4, 5, 6, [7, 8]]* |

将数组转换为字符串的一种便捷方法是 `Array#join(delimiter = $,)`，它接受一个字符串分隔符，并通过使用 `to_s` 转换数组的每个元素（如果元素本身是数组，则递归展平）来返回一个字符串。如果没有为分隔符提供参数，默认值是空字符串（嗯，技术上默认值是全局字段分隔符 `$，` 的值）：

| ​ | `[1, [2, 3], 4, [5, 6, [7, 8]]].join("\|")` *# => "1\|2\|3\|4\|5\|6\|7\|8"* |
| --- | --- |

Ruby 提供了两种访问数组随机元素的方法：`Array#sample(n = 1, random: Random)` 方法和 `Array#shuffle(random: Random)` 方法。`sample` 方法返回数组的一个随机成员，可选参数指定要返回的元素数量。无论可选参数多大，`sample` 都不会返回相同的元素两次，因此参数的有效限制是数组的大小。重复限制是基于索引而非值，这意味着如果数组包含重复值，`sample` 也会以相同比例返回重复值。

`shuffle` 方法返回一个新数组，其中元素按随机顺序排列；`x.shuffle` 实际上等同于 `x.sample(x.size)`。这两个方法都接受一个可选的关键字参数 `random:`，该参数应包含一个 `Random` 实例或响应 `rand` 的对象，用作随机排序的生成器。

与 `Enumerable` 不同但与 `String` 类似，`Array` 实现了许多方法的版本，这些版本添加了 `!` 后缀。在这些情况下，原始方法返回一个新数组，而 `!` 版本具有相同的逻辑但就地修改原始数组。在大多数情况下，如果原始数组被修改，则返回值是原始数组，否则返回 `nil`。

通常，`!` 版本是出于性能原因而使用的。它们不创建新数组，因此可能更快或使用更少的内存。它们往往更令人困惑，因此我们建议仅在需要时使用它们。

以下与我们在本节或 *Enumerable* 中讨论的方法相关的 `!` 方法均已定义：

*   `Array#compact!`

*   `Array#filter!`（以及 `Array#select!`）

*   `Array#flatten!`

*   `Array#map!`（以及 `Array#collect!`）

*   `Array#reject!`

*   `Array#reverse!`

*   `Array#rotate!`

*   `Array#shuffle!`

*   `Array#slice!`

*   `Array#sort!`

*   `Array#sort_by!`

*   `Array#uniq!`

### 数组运算

除了 `count` 方法外，数组还定义了 `Array#length` 和 `Array#size`，它们是彼此的别名，不接受参数，只返回原始元素计数。`Array#empty?` 方法在数组大小为零时返回 `true`。

数组是 `Comparable` 的，并定义了 `Array#<=>` 运算符。Ruby 中的数组比较是逐个元素进行的。因此，如果 `a[0] <=> b[0]` 不为 0，则返回该值，否则测试 `a[1] <=> b[1]`，依此类推，直到一个数组结束或出现不相等的对。第一个不相等的对是比较的结果。如果所有对都相等，则较短的数组“小于”较大的数组。因此，两个数组相等意味着它们大小相同且所有元素都相等。以下是一些示例：

| ​ | `[1, 2, 3] <=> [2, 2, 3]` *# => -1* |
| --- | --- |
| ​ | `[1, 2, 3] <=> [1, 1, 3]` *# => 1* |
| ​ | `[1, 2, 3] <=> [1, 2, 3, 4]` *# => -1* |
| ​ | `[1, 2, 3, 4] <=> [1, 2, 3]` *# => 1* |
| ​ | `[1, 2, 3] <=> [1, 2, 3]` *# => 0* |

数组定义了一些数学运算符。将两个数组相加返回一个新数组，连接两个操作数：

| ​ | `[1, 2, 3] + [4, 5, 6]` *# => [1, 2, 3, 4, 5, 6]* |
| --- | --- |

将两个数组相减返回一个新数组，包含第一个数组中不在第二个数组中的所有元素。这被别名为 `Array#difference(*other_arrays)`：

| ​ | `[1, 2, 3, 4, 5, 4, 3, 2] - [2, 4]` *# => [1, 3, 5, 3]* |
| --- | --- |



你可以将数组与整数或字符串相乘。整数版本会返回该数组的多个副本连接在一起。字符串版本则返回数组的每个元素，元素之间用该字符串分隔——这与 `join` 方法相同。要将两个数组相乘以获得其所有元素组合的笛卡尔积，请使用 `Array#product(*other_arrays)` 方法：

| | `[2, 4, 6] * 3` # => `[2, 4, 6, 2, 4, 6, 2, 4, 6]` |
| | `[2, 4, 6] * ", "` # => `"2, 4, 6"` |
| | |
| | |
| | `[2, 4, 6].product(["a", "b"])` # => `[[2, "a"], [2, "b"], [4, "a"], [4, "b"], [6,` |
| | `# .. "a"], [6, "b"]]` |

数组也可以执行集合操作。`Array#intersection(*other_arrays)` 方法接受任意数量的其他数组作为参数，并返回一个新数组，其中包含原始数组和所有参数数组中都存在的元素。结果数组将不包含重复项，并保持元素的原始顺序。如果只与一个其他数组进行比较，可以使用 `Array#&` 运算符作为快捷方式：

| | `[1, 2, 3, 4, 5].intersection([1, 2, 3, 6], [-2, 2, 4])` # => `[2]` |
| | `[1, 2, 3, 4, 5] & [1, 2, 3, 6]` # => `[1, 2, 3]` |

类似地，`Array#union(*other_arrays)` 方法接受任意数量的数组参数，并返回存在于任何一个数组中的所有元素。重复项会被移除，元素的顺序保持不变。如果只与一个其他数组进行比较，可以使用 `Array#|` 作为快捷方式：

| | `[1, 2].union([3, 5, 1], [12, -3, 2])` # => `[1, 2, 3, 5, 12, -3]` |
| | `[1, 2] | [3, 5, 1]` # => `[1, 2, 3, 5]` |

Ruby 也支持组合数学！`Array#combination(n) [{ |element| block }]` 方法接受一个整数参数，并返回一个枚举器，该枚举器将返回数组中大小为该参数值的所有元素组合。如果传入一个代码块，它会将每个组合传递给该代码块。`Array#permutation(n) [{ |element| block }]` 方法对每个排列执行相同的操作——区别在于每个排列中顺序是重要的，而在每个组合中顺序则不重要：

| | `[1, 2, 3].combination(2).to_a` # => `[[1, 2], [1, 3], [2, 3]]` |
| | `[1, 2, 3].permutation(2).to_a` # => `[[1, 2], [1, 3], [2, 1], [2, 3], [3, 1], [3,` |
| | `# .. 2]]` |

这两种方法都有一种形式——`Array#repeated_combination(n) [{ |element| block }]` 和 `Array#repeated_permutation(n) [{ |element| block }]`——允许数组中的元素在结果数组中重复出现。

| | `[1, 2, 3].repeated_combination(2).to_a` # => `[[1, 1], [1, 2], [1, 3], [2, 2], [2,` |
| | `# .. 3], [3, 3]]` |
| | `[1, 2, 3].repeated_permutation(2).to_a` # => `[[1, 1], [1, 2], [1, 3], [2, 1], [2,` |
| | `# .. 2], [2, 3], [3, 1], [3, 2], [3, 3]]` |

### 数组与二分查找

Ruby 在数组中内置了二分查找功能。它虽然不完全是数学，但属于算法范畴，而且总有一天它会为你节省大量时间。Ruby 二分查找功能的优点在于它速度快，并且能处理那些使编写二分查找变得困难的边界情况。棘手的是，其设置可能与你预期的不同。

为了使此功能正常工作，数组必须是已排序的，但 Ruby 对此的确切含义与简单的数值排序略有不同。

`Array#bsearch { |element| block }` 方法接受一个代码块。该代码块接收一个元素并返回一个值。对于该代码块和数组，以下两种情况之一必须为真：

*   代码块返回 true 或 false。对于数组中所有代码块返回 false 的元素，必须出现在任何代码块返回 true 的元素之前。在这种情况下，`bsearch` 返回数组中第一个代码块返回 true 的元素，如果没有这样的元素，则返回 `nil`。

*   代码块返回一个数值。这些数值不必按顺序排列，但所有代码块返回正值的元素必须排在最前面，然后是所有代码块返回零的元素，最后是所有代码块返回负值的元素。在这种情况下，`bsearch` 将返回一个代码块返回零的元素，但不保证是第一个这样的元素。同样，如果没有代码块返回零的元素，它将返回 `nil`。

请注意，为了速度，`bsearch` 不会检查排序是否符合所述约束（因为执行此检查的时间会违背 `bsearch` 方法的目的）。你需要自己保证前提条件。

相关方法 `Array#bsearch_index { |element| block }` 执行相同的逻辑，但返回结果的索引而不是值：

| | `sample = (1 .. 10000).to_a` |
| | `sample.bsearch { |i| i >= 512 }` # => `512` |
| | `sample.bsearch { |i| 512 <=> i }` # => `512` |

第一个搜索是第一种条件的示例；第二个搜索是第二种条件的示例。

### 数据打包

Ruby 提供了一种将数组转换为二进制字符串以及反向转换的机制，这对于数据的紧凑自定义编码或解码已知二进制数据非常有用。

在数组方面，`Array#pack(template, buffer: nil)` 方法接受一个模板字符串作为参数，并根据模板中的指令将接收者的内容打包成二进制序列（参见表 26，打包数据的模板字符）。指令 `A`、`a` 和 `Z` 后面可以跟一个计数，该计数指定结果字段的宽度。其余指令也可以接受一个计数，表示要转换的数组元素数量。如果计数是星号（`*`），则所有剩余的数组元素都将被转换。整数指令 `i`、`I`、`l`、`L`、`q`、`Q`、`s` 和 `S` 后面可以跟一个下划线（`_`）或感叹号（`!`），以使用底层平台指定类型的原生大小；否则，它们使用与平台无关的大小。整数指令 `i`、`I`、`l`、`L`、`q`、`Q`、`s` 和 `S` 后面可以跟一个小于号表示小端序，或一个大于号表示大端序。模板字符串中的空格会被忽略。以 `#` 开头直到下一个换行符或字符串末尾的注释也会被忽略。

| | `a = [ "a", "b", "c" ]` |
| | `n = [ 65, 66, 67 ]` |
| | `a.pack("A3A3A3")` # => `"a␣␣b␣␣c␣␣"` |
| | `a.pack("a3a3a3")` # => `"a\x00\x00b\x00\x00c\x00\x00"` |
| | `n.pack("ccc")` # => `"ABC"` |

有关反向操作 `String#unpack`，请参阅数据解包。

* * *

表 26\. 打包数据的模板字符

| 指令 | 含义 |
| --- | --- |
| `@` | 移动到绝对位置 |
| `A` | 字节序列，等同于二进制字符串（空格填充，计数为宽度），`nil` 表示空字符串 |
| `a` | 字节序列，等同于二进制字符串（空字符填充，计数为宽度） |
| `B` | 位字符串（最高有效位优先） |
| `b` | 位字符串（最低有效位优先） |
| `C` | 无符号字节整数 |
| `c` | 有符号字节整数 |
| `D`, `d` | 双精度浮点数，原生格式 |
| `E` | 双精度浮点数，小端字节序 |
| `e` | 单精度浮点数，小端字节序 |
| `F`, `f` | 单精度浮点数，原生格式 |
| `G` | 双精度浮点数，网络（大端）字节序 |
| `g` | 单精度浮点数，网络（大端）字节序 |
| `H` | 十六进制字符串（高半字节优先，或两个字节优先） |
| `h` | 十六进制字符串（低半字节优先，或两个字节优先） |
| `I` | 平台默认大小的无符号整数，原生字节序° |
| `i` | 平台默认大小的有符号整数，原生字节序° |
| `J` | 64 位指针宽度无符号整数，原生字节序° |
| `j` | 64 位指针宽度有符号整数，原生字节序° |
| `L` | 32 位无符号长整数，原生字节序° |
| `l` | 32 位有符号整数，原生字节序° |




| M | 引用可打印编码，MIME 编码（参见 RFC2045） |
| m | Base64 编码字符串；计数指定换行符之间的字节数，取最接近三的倍数；"m0"抑制换行符 |
| N | 32 位长整数，网络（大端）字节序 |
| n | 16 位短整数，网络（大端）字节序 |
| P | 指向结构体的指针（固定长度字符串） |
| p | 指向以空字符结尾的字符串的指针 |
| Q | 64 位无符号整数，本机字节序° |
| q | 64 位有符号整数，本机字节序° |
| S | 无符号 16 位短整数 |
| s | 有符号 16 位短整数° |
| U | UTF-8 字符 |
| u | UU 编码字符串 |
| V | 32 位长整数，小端字节序 |
| v | 16 位短整数，小端字节序 |
| w | BER 压缩整数。BER 压缩整数的八位字节组表示一个以 128 为基数的无符号整数，最高有效位在前，使用尽可能少的数字。除最后一个字节外，每个字节的第八位（高位）都被设置（自描述二进制数据表示，MacLeod）。 |
| X | 后退一个字节 |
| x | 空字节 |
| Z | 与"a"相同，但如果给出了`*`修饰符，则附加一个空字节 |
| | ° 指令可以通过在指令后附加`_`或`!`来修改，以使用平台的本机整数大小，或者使用`>`表示大端整数，`<`表示小端整数。 |

---

## Enumerable

Ruby 的`Enumerable`模块是 Ruby 中所有容器类功能的基础。最常用的容器类是`Array`、`Hash`，有时还有`Set`，但此功能适用于任何定义了`each`方法并包含`Enumerable`模块的其他类。

在本节中，我们将讨论所有`Enumerable`共有的功能。本章的其他部分将讨论`Array`、`Hash`和`Set`的核心实现如何添加它们自己的功能。

### 迭代

`Enumerable`模块寻找一个名为`each`的方法，作为其所有功能的基本构建块。`Enumerable`模块不定义`each`；相反，它依赖于任何包含`Enumerable`的类来定义`each`。`each`的基本约定是它接受一个块，并依次将容器的每个元素传递给该块。对于大多数`Enumerable`客户端来说，这很简单——`Array`或`Set`按顺序传递容器中的每个元素。`Hash#each`略有不同——它按顺序将每个键/值对作为两元素数组传递。

除非另有说明，本节中每个接受块的方法都有一个不接受块并返回`Enumerator`的替代形式。（我们将在 Enumerator 中讨论这种形式。）

有少数方法只是`each`的结构略有不同，首先是`Enumerable#reverse_each [{ |element| block }]`，其中`foo.reverse_each`等同于`foo.to_a.reverse.each`，但单方法版本稍快一些，因为它只创建一个中间结构，而不是两个。

如果你想通过数组多次调用每个元素，可以使用`Enumerable#cycle(n = nil) [{ |element| block }]`，它接受一个参数，并执行该参数指定的连续调用`each`的次数：

```ruby
result = []
arr = ["a", "b", "c"]
arr.cycle(3) { |x| result << x } # => nil
result # => ["a", "b", "c", "a", "b", "c", "a", "b",
# .. "c"]
```

如果你想用数据结构的多个连续元素调用一个块，可以使用`Enumerable#each_slice(n) [{ |slice| block }]`或`Enumerable#each_cons(n) [{ |cons| block }]`。这两个方法都接受一个参数，该参数是每次块调用获得的元素数量。这些方法在生成连续元素列表的方式上有所不同。

`each_slice`方法传递不重叠的列表。第二次调用从第一次调用结束后的元素开始。`each_cons`方法传递重叠的列表。第二次调用从列表的第二个元素开始，依此类推：

```ruby
elements = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

puts "each_slice"
elements.each_slice(3) { |x, y, z| puts "#{x} #{y} #{z}" }

puts
puts "each_cons"
elements.each_cons(3) { |x, y, z| puts "#{x} #{y} #{z}" }
```

*输出：*

```
each_slice
1 2 3
4 5 6
7 8 9
10

each_cons
1 2 3
2 3 4
3 4 5
4 5 6
5 6 7
6 7 8
7 8 9
8 9 10
```

在块中保留每个连续元素的索引是很常见的。你可以使用`Enumerable#each_with_index [{ |element, index| block }]`来实现这一点，它接受一个两元素块，其中第二个元素是索引，从零开始：

```ruby
elements = ["a", "b", "c", "d"]
elements.each_with_index { |x, i| puts "#{x} is at index #{i}" }
```

*输出：*

```
a is at index 0
b is at index 1
c is at index 2
d is at index 3
```

### 访问

通常，`Enumerable`接口不用于任意访问——像`Array`和`Hash`这样的子类通常会重写方括号运算符来实现这一点。但有几个`Enumerable`方法确实允许访问。最简单的是`Enumerable#to_a`（别名为`Enumerable#entries`），它返回一个包含容器中连续元素的数组，然后你可以像处理任何其他数组一样处理它。

你可以使用`Enumerable#take(n)`获取`Enumerable`的前几个元素，它接受一个参数并返回从数组开头开始的那么多元素。还有`Enumerable#first(n = 1)`，行为相同，只是你可以不带参数调用`first`来获取单个第一个元素。

另一方面，`Enumerable#drop(n)`方法接受一个参数，并返回从数组开头开始跳过那么多参数后的所有元素：

```ruby
ex = ["a", "b", "c", "d", "e", "f", "g"]
ex.first # => "a"
ex.take(2) # => ["a", "b"]
ex.drop(2) # => ["c", "d", "e", "f", "g"]
```

`Enumerable#drop_while [{ |element| block }]`。每个方法都接受一个块，并将该块应用于数组的连续元素，直到块返回一个假值。此时，`take_while`返回所有先前处理过的元素，而`drop_while`返回失败的元素及所有后续元素。这里有一个例子：

```ruby
ex = [2, 4, 8, 16, 32, 64]
ex.take_while { |x| x < 10 } # => [2, 4, 8]
ex.drop_while { |x| x < 10 } # => [16, 32, 64]
```

### 映射和归约

处理容器中的数据时，一个常见的模式是分两步处理数据：映射步骤，其中容器的每个元素都被转换；以及归约步骤，其中整个容器被组合成一个值。在大规模上，map-reduce 模式是一种构建大数据操作的方式，使其易于并行化。在较小规模上，map-reduce 是一种清晰、可管理的数据管理结构方式。Ruby 的`Enumerable`模块为该模式的两个部分都提供了支持。

`Enumerable#map [{ |element| block }]`方法（由于历史原因别名为`collect`，即 Smalltalk 将此函数称为`collect`）接受一个块并依次应用于每个元素，返回一个新数组，其中包含每个元素的块返回值：

```ruby
x = [1, 2, 3, 4]
x.map { |element| element * 11 } # => [11, 22, 33, 44]
```





`Enumerable#reduce(initial = nil, symbol = nil) [{ |accumulator, element| block }]` 方法（其别名为 `inject`，同样是出于与 Smalltalk 相关的历史原因）是一种将值集合转换为单个值的方法。`reduce` 方法以几种不同的方式工作。最通用的方式接受一个可选的初始值作为参数和一个代码块。

该代码块接受两个参数：第一个是累加器，第二个是列表中的每个元素。如果 `reduce` 方法将初始值作为参数传递，那么该值将在第一次调用代码块时用作累加器的值。如果没有，则第一次调用代码块时使用列表的第一个元素作为累加器，列表的第二个元素作为元素参数。

在代码块内部，其思想是执行某些操作以用新值更新累加器，并返回新的累加值，然后将其传递给代码块的下一次迭代：

```ruby
x = [2, 5, 9, 12]
x.reduce { |sum, element| sum + element } # => 28

words = %w(major league baseball)
words.reduce("") { |acronym, element| acronym << element[0].upcase } # => "MLB"
```

在第一个示例中，没有起始值，因此代码块使用数组中的参数 2 和 5 调用，结果为 7。然后代码块使用该 7 作为第一个参数，列表的第三个元素 9 作为下一个参数调用。结果为 16，下一次调用代码块时是 16 和 12，因此最终结果为 28。

在第二个示例中，有一个起始值，因此第一次代码块使用 `""` 和 `"major"` 调用。该代码块的结果是 `"M"`，因此下一次调用是 `"M"` 和 `league`，依此类推，直到最终结果为 `"MLB"`。

`reduce` 方法还有一种在 Ruby 库中有些不寻常的形式。它接受第二个参数，该参数是一个符号，其中该符号是一个接受两个参数的方法。然后它使用该方法，就好像它是代码块的主体一样。换句话说，以下几行是等效的：

```ruby
x = [2, 5, 9, 12]
x.reduce { |sum, element| sum + element } # => 28
x.reduce(0, :+) # => 28
x.sum # => 28
```

这里，`+` 是一个接受两个参数的方法，因此 `reduce` 方法将其视为代码块的主体。所以，`reduce(0, :+)` 是一种较旧且 reduce 特定的写法，等同于 `reduce(0, &:+)`——使用 `to_proc` 技巧的新版本在当前代码中更常见。

事实上，`sum` 模式非常常见，以至于 Ruby 最终添加了 `Enumerable#sum(initial_value = 0) [{ |element| block }]` 方法，正如你在最后一行看到的那样。`sum` 方法接受自己的可选代码块，在这种情况下，它对代码块的返回值求和。换句话说，以下几行是等效的：

```ruby
x = %w[these are all words]
x.sum { |word| word.length } # => 16
x.map { |word| word.length }.sum # => 16
```

`reduce` 行为的另一个常见模式是从现有容器的数据构建一个新容器，例如，基于数组数据的哈希。Ruby 提供了 `Enumerable#each_with_object(object) [{ |*args, accumulator| block }]` 作为此模式的快捷方式：

```ruby
x = %w[bananas are the funniest fruit]
result = x.each_with_object({}) do |word, result|
  initial = word[0]
  result[initial] ||= []
  result[initial] << word
end
puts result
```

输出：

```ruby
{"b"=>["bananas"], "a"=>["are"], "t"=>["the"], "f"=>["funniest", "fruit"]}
```

`each_with_object` 的基本思想与 `reduce` 相同，但有两个区别：代码块参数的顺序是 `[element, accumulator]` 而不是 `[accumulator, element]`，并且从迭代传递到迭代的是累加器本身，而不是代码块的返回值。在这种情况下，两者是不同的，因为代码块的返回值是 `result[initial] << word` 的返回值。

有几种对象创建技术非常常见，以至于它们有自己的方法。`Enumerable#group_by [{ |element| block }]` 方法是我们刚刚所做事情的泛化：将列表转换为基于某个代码块值的哈希。因此，我们可以这样编写初始化器：

```ruby
x = %w[bananas are the funniest fruit]
result = x.group_by { |word| word[0] }
puts result
```

输出：

```ruby
{"b"=>["bananas"], "a"=>["are"], "t"=>["the"], "f"=>["funniest", "fruit"]}
```

在这种情况下，结果哈希的存在和值的累加由 `group_by` 处理。

`Enumerable#partition [{ |element| block }]` 方法接受一个代码块并返回一个包含两个数组的数组。结果的第一个元素是初始列表中所有代码块返回真值的条目的数组。第二个是代码块返回假值的条目：

```ruby
x = [1, 2, 3, 4, 5]
x.partition { |z| z.even? } # => [[2, 4], [1, 3, 5]]
```

`Enumerable#zip(*other_enums) [{ |element| block }]` 方法将一个列表与一个或多个其他列表组合以创建一个新的数组的数组，其中结果中的每个元素由原始列表和所有参数的相应元素组成，如下所示：

```ruby
foo = [1, 2, 3, 4, 5]
bar = ["a", "b", "c", "d", "e"]
foo.zip(bar) # => [[1, "a"], [2, "b"], [3, "c"], [4, "d"], [5, "e"]]
```

### 过滤

Ruby 提供了多种方式来在集合中查找特定对象或对象，以及基于某些任意标准过滤集合的相关任务。

最基本的方法是 `Enumerable#find(proc = nil) [{ |element| block }]`，别名为 `detect`。`find` 方法接受一个代码块，并返回代码块返回真值的第一个对象，或者如果没有这样的对象则返回 `nil`。`find` 方法接受一个可选的 proc 参数，该 proc 被调用并返回其值，以替代在未找到匹配对象时返回 `nil`。

如果你更愿意获取对象的索引，可以调用 `Enumerable#find_index(object = nil)`，它也可以是 `Enumerable#find_index() { |element| block }`，具有相同的行为。对象版本返回列表中第一个与参数 `==` 的对象的索引。代码块版本返回代码块返回真值的第一个对象的索引。在这两种情况下，如果没有这样的对象，方法返回 `nil`。

通常你可能希望返回列表中与给定代码块匹配的所有对象，`Enumerator` 在三个不同的别名下提供了此行为：`Enumerator#select [{ |element| block }]`，别名为 `filter` 和 `find_all`。这些都是相同行为的名称，即接受一个代码块并返回列表中该代码块返回真值的每个元素。其反向操作是 `Enumerator#reject [{ |element| block }]`，它返回代码块返回假值的每个元素。

类似的方法 `Enumerable#grep(pattern) [{ |element| block }]` 接受一个模式参数，而不是一个代码块，并返回数组中与参数 `===` 的每个元素。其反向操作 `Enumerable#grep_v(pattern) [{ |element| block }]` 返回数组中不与参数 `===` 的每个元素。如果存在代码块，那么方法将返回的每个匹配元素传递给代码块，并使用代码块的返回值代替。

```ruby
list = [1, 1, 2, 3, 5, 8, 13, 21]
list.find { |i| i.even? } # => 2
list.find(proc { "nope" }) { |i| i.zero? } # => "nope"

list.find_index { |i| i.even? } # => 2
list.find_index(5) # => 4
```





### 过滤

| | `list.select { |i| i.even? }` *# => [2, 8]* |
| --- | --- |
| | `list.reject { |i| i.even? }` *# => [1, 1, 3, 5, 13, 21]* |
| | |
| | `list.grep(4..10)` *# => [5, 8]* |
| | `list.grep_v(4..10)` *# => [1, 1, 2, 3, 13, 21]* |
| | |
| | `list.grep(4..10) { |x| 10 ** x }` *# => [100000, 100000000]* |

两种常见的过滤模式有其专属方法：`Enumerable#compact` 和 `Enumerable#uniq`。`compact` 方法会移除数组中所有 `nil` 元素，在将数组传递给 `map`、`sum` 或其他可能因传入 `nil` 而中断的操作之前，清理数组时特别有用。

`uniq` 方法会移除重复元素（基于 `eql?` 判断）。通常 `uniq` 基于集合的实际元素进行判断，但如果传入一个代码块，它将根据代码块对每个元素的返回值来比较值：

| | `[1, 2, nil, 3, nil, 4, 5].compact` *# => [1, 2, 3, 4, 5]* |
| --- | --- |
| | `[1, 2, 3, 2, 3, 1].uniq` *# => [1, 2, 3]* |

你可能需要根据某些条件将一个可枚举对象拆分成子列表，类似于字符串的 `split` 工作方式。对于 `Enumerable`，你可以使用 `Enumerable#slice_after(pattern = nil) [{ |element| block }]`、`Enumerable#slice_before(pattern = nil) [{ |element| block }]` 和 `Enumerable#slice_when(pattern = nil) [{ |element| block }]` 来实现。这三个方法都返回 `Enumerator` 实例，而不是数组。

`slice_after` 方法接受一个模式或一个代码块。它依次测试集合中的每个元素。如果元素与参数 `===` 相等，或者导致代码块返回真值，那么该元素就是一个切片的结束，并且下一个元素开始一个新的切片。

`slice_before` 方法执行相同的测试，但如果一个元素匹配，那么它会在该元素之前结束切片，而该元素成为下一个切片的第一个元素。

如果这些方法不够灵活，`slice_when` 方法接受一个带有两个参数的代码块，将其依次应用于列表中重叠的元素对，如果代码块返回 true，则在两个元素之间分割切片。例如：

| | `list = [1, 1, 2, 3, 5, 8, 13, 21]` |
| --- | --- |
| | `list.slice_after { |i| i.even? }.to_a` *# => [[1, 1, 2], [3, 5, 8], [13, 21]]* |
| | `list.slice_before { |i| i.even? }.to_a` *# => [[1, 1], [2, 3, 5], [8, 13, 21]]* |
| | |
| | `list = [18, 17, 3, 11, 3, 10]` |
| | `list.slice_when { |a, b| a > b }.to_a` *# => [[18], [17], [3, 11], [3, 10]]* |

### 查询

关于集合最基本的问题是“它有多大？”。Ruby 中对应的方法是 `Enumerable#count [{ |element| block }]`，不带代码块时返回集合的大小。带代码块参数时，返回集合中使代码块返回真值的元素数量。带位置参数时，返回等于该参数的元素数量。

`Enumerable#tally(hash = nil)` 方法是 `count` 的泛化。它返回一个 `Hash`，其键是列表中的元素，值是该元素在列表中出现的次数。如果传入了可选参数，那么该参数就是计数的起始点，新项目会被添加到其中。

| | `sample = [1, 2, 3, 2, 3, 1, 3, 5]` |
| --- | --- |
| | `sample.count` *# => 8* |
| | `sample.count(2)` *# => 2* |
| | `sample.count { |x| x.even? }` *# => 2* |
| | `sample.tally` *# => {1=>2, 2=>2, 3=>3, 5=>1}* |

`Enumerable#include?(object)` 方法（别名为 `member?`）接受一个参数，如果集合中存在与该参数相等的元素，则返回 true。

一系列方法根据集合匹配代码块或模式的次数返回 true 或 false。所有这些方法的行为方式相同：它们接受一个代码块或一个位置参数。带位置参数时，方法计算列表中有多少元素与该参数 `===` 相等。带代码块时，方法计算列表中有多少元素使代码块返回 true。根据这个计数，结果如下：

*   `Enumerable#none?` 当且仅当计数为零时返回 true。

*   `Enumerable#one?` 当且仅当计数为一时返回 true。

*   `Enumerable#any?` 当计数为一或更多时返回 true。

*   `Enumerable#all?` 当计数等于列表大小（列表的所有元素都匹配）时返回 true。

### 排序与比较

当你创建一个新对象时，通常希望能够对这些对象的列表进行排序，或者根据某些默认标准比较两个对象。

Ruby 中用于排序的最通用特性是 `Enumerable#sort [{ |x, y| block }]` 方法。`sort` 的接收者是要排序的项目，可以是任何包含 `Enumerable` 模块的对象。就我们的目的而言，能够响应 `sort` 的最重要的类是 `Array`。

如果 `sort` 在没有代码块的情况下被调用，它会对每个元素调用 `<=>`，这意味着以下两行是等效的：

| | `list_of_users.sort { |a, b| a <=> b }` |
| --- | --- |
| | `list_of_users.sort` |

`sort` 方法也可以接受一个代码块。代码块接受两个元素并返回以下内容：

*   如果第一个参数在排序目的上大于第二个参数，则返回一个正整数。

*   如果第一个参数小于第二个参数，则返回一个负整数。

*   如果两个元素相等，则返回零。

假设对象有一个数字类型的 `height` 元素，以下两行将返回相同的排序结果：

| | `list_of_users.sort { |a, b| a.height <=> b.height }` |
| --- | --- |
| | `list_of_users.sort { |a, b| a.height - b.height }` |

第一行利用了 `<=>` 运算符的行为，符合代码块的预期行为，而第二行则利用了简单减法也能得到相同结果。（在大多数情况下，我们认为第一行更清晰。）

根据每个元素的属性对数组中的元素进行排序非常常见，因此 Ruby 提供了 `Enumerable#sort_by [{ |element| block }]` 作为快捷方式。`sort_by` 方法接受一个带单个参数的代码块，并使用该参数对列表进行排序。

考虑到 Ruby 中编写单表达式代码块的所有方式，以下都是等效的：

| | `list_of_users.sort { |a, b| a.height <=> b.height }` |
| --- | --- |
| | `list_of_users.sort_by { |x| x.height }` |
| | `list_of_users.sort_by { _1.height }` |
| | `list_of_users.sort_by(&:height)` |

对于像这样的简单情况，你可能会最常看到最后一种形式，但我们有点希望倒数第二种形式能流行起来。

如果你只对最上层或最下层的元素感兴趣，而不是整个排序列表，Ruby 通过 `Enumerable#min(n = 1) [{ |a, b| block }]` 和 `Enumerable#max(n = 1) [{ |a, b| block }]` 及其相关方法 `Enumerable#min_by(n = 1) [{ |element| block }]` 和 `Enumerable#max_by(n = 1) [{ |element| block }]` 为你提供了支持。

在不带参数调用时，这些方法处理数组的方式与 `sort` 和 `sort_by` 完全相同，也就是说 `min` 和 `max` 使用 `<=>` 或接受一个双参数代码块，而 `min_by` 和 `max_by` 接受一个单参数代码块。区别在于返回值。`min` 方法返回列表中的最低元素，而 `max` 方法返回列表中的最高元素。

如果你想返回多个元素，可以将想要的元素数量传递给该方法，你将收到一个结果数组，而不是单个标量结果。方法 `Enumerable#minmax [{ |a, b| block }]` 返回一个包含列表最低和最高元素的两元素数组，使用与 `sort` 相同的逻辑。相关的 `Enumerable#minmax_by [{ |element| block }]` 使用与 `sort_by` 相同的逻辑。以下是一些示例：

| | `[4, 11, 2, 7]` *# => [4, 11, 2, 7]* |
| --- | --- |





| ​  | `[4, 11, 2, 7].min` *# => 2* |

| ​  | `[4, 11, 2, 7].max` *# => 11* |

| ​  | `[4, 11, 2, 7].min(2)` *# => [2, 4]* |

| ​  | `[4, 11, 2, 7].max(2)` *# => [11, 7]* |

| ​  | `[4, 11, 2, 7].minmax` *# => [2, 11]* |

| ​  | `["one", "three", "eleven", "four"].min_by(&:length)` *# => "one"* |

| ​  | `["one", "three", "eleven", "four"].max_by(&:length)` *# => "eleven"* |

| ​  | `["one", "three", "eleven", "four"].min_by(2, &:length)` *# => ["one", "four"]* |

| ​  | `["one", "three", "eleven", "four"].max_by(2, &:length)` *# => ["eleven", "three"]* |

| ​  | `["one", "three", "eleven", "four"].minmax_by(&:length)` *# => ["one", "eleven"]* |

### 其他可枚举对象

Ruby 核心库或 Ruby 标准库中的其他几个类也响应 `each` 方法，并以有用的方式包含了 `Enumerable` 模块。下面是一个快速概览：

*   `ARGF` 是传递给命令行工具的所有文件的组合。`ARGF#each` 遍历连接后的文件集中的每一行——不是每个文件，而是文件中的每一行。

*   `CSV` 实现了 `each` 方法，用于遍历 CSV 文件中的每个已解析行。

*   `Dir` 为目录中的文件实现了 `each` 方法，将每个文件名逐一传递给代码块。

*   `ENV` 是运行时环境变量的存储库，其行为类似于哈希表，`each` 方法会将每个连续的环境变量名和值作为一对传递。

*   `IO` 是通用的输入/输出类，实现了 `each` 方法，用于逐行读取被读取的项目。它的子类，包括 `File` 和 `StringIO`，行为类似。

*   `Net::HTTPHeader` 包含 HTTP 请求头中的值，`each` 方法会为头信息中的每个条目传递一个键/值对给代码块。

*   `Range` 响应 `each` 方法的方式与数组类似，为范围内的每个元素调用一次。

*   `Struct` 响应 `each` 方法的方式与哈希表类似，为结构体中的每个属性调用一次代码块，传递一个键/值对。

## 枚举器

几乎所有接受代码块参数的 `Enumerable` 方法也可以在不带代码块的情况下调用，此时该方法会返回一个 `Enumerator`。（有一些 `Enumerator` 的子类你不会手动创建，但它们实现了一些特殊逻辑。）除了这些 `Enumerable` 方法，你还可以通过其他几种方式创建枚举器。

### 创建枚举器

任何对象都可以通过 `Object#to_enum(method = :each, *args)` 方法（别名为 `enum_for`）转换为 `Enumerator`。`to_enum` 的第一个参数是一个符号，表示将对象转换为可枚举对象的方法名。`to_enum` 的任何其他参数都会传递给第一个参数指定的方法。然后你可以像处理任何其他枚举器一样处理该枚举器。下面是一个示例：

| ​  | `x = "a string with lots of words"` |

| ​  | `enum = x.to_enum(:split)` |

| ​  | `enum.with_index.map { |word, index| [word.upcase, index] }` *# => [["A", 0],* |

| ​  | *# .. ["STRING", 1],* |

| ​  | *# .. ["WITH", 2],* |

| ​  | *# .. ["LOTS", 3],* |

| ​  | *# .. ["OF", 4],* |

| ​  | *# .. ["WORDS", 5]]* |

你可以使用 `Enumerator#produce(initial_value = nil) [{ |previous_value| block}]` 方法创建一个无限枚举器，该方法接受一个可选的初始值作为参数和一个代码块。代码块接受一个参数，每次调用枚举器时，上一次代码块的返回值会传递给代码块，并返回一个新值。这在与 `Enumerable#lazy` 或某种查找方法结合使用时最为有用。以下示例使用 `map`、`select` 和 `take` 返回前五个偶数三角数：

| ​  | `triangular_numbers = Enumerator.produce([1, 2]) do |number, count|` |

| ​  | `[number + count, count + 1]` |

| ​  | `end` |

| ​  |  |

| ​  | `triangular_numbers.lazy.map { _1.first }.select(&:even?).take(5).to_a` *# => [6,* |

| ​  | *# .. 10,* |

| ​  | *# .. 28,* |

| ​  | *# .. 36,* |

| ​  | *# .. 66]*​ |

可以使用 `Enumerator#product(*enumerables)` 方法为一系列可枚举对象创建一个枚举器，该方法接受一个或多个可枚举对象作为参数，并返回一个新的 `Enumerator`，该枚举器由所有参数的笛卡尔积组成：

| ​  | `product = Enumerator.product("a".."c", -1..1, [:x, :y])` |

| ​  | `product.to_a` *# => [["a", -1, :x], ["a", -1, :y], ["a", 0, :x], ["a", 0, :y],* |

| ​  | *# .. ["a", 1, :x], ["a", 1, :y], ["b", -1, :x], ["b", -1, :y], ["b",* |

| ​  | *# .. 0, :x], ["b", 0, :y], ["b", 1, :x], ["b", 1, :y], ["c", -1,* |

| ​  | *# .. :x], ["c", -1, :y], ["c", 0, :x], ["c", 0, :y], ["c", 1, :x],* |

| ​  | *# .. ["c", 1, :y]]* |

### 使用枚举器

你可以对枚举器进行一些操作。你可以通过调用 `Enumerator#next` 使其在外部遍历其值。这将遍历任何链式逻辑，但不会与代码块关联，因此不会调用代码块。`Enumerator#rewind` 方法将枚举器重置回序列的开头。

你还可以使用 `Enumerator#peek` 查看枚举器中的下一个值，而不会将迭代器向前移动——连续调用 `peek` 将返回相同的对象：

| ​  | `x = [1, 2, 3].to_enum.with_index` |

| ​  | `x.next` *# => [1, 0]* |

| ​  | `x.next` *# => [2, 1]* |

| ​  | `x.peek` *# => [3, 2]* |

| ​  | `x.peek` *# => [3, 2]* |

| ​  | `x.rewind` *# => #<Enumerator: #<Enumerator: [1, 2, 3]:each>:with_index>* |

| ​  | `x.next` *# => [1, 0]* |

如本例所示，枚举器可以链式调用。`Enumerator#with_index(offset = 0) [{ |*arguments, index| block}]` 方法将迭代器链接到一个新的迭代器，该迭代器将每个对象的索引作为第二个参数传递给代码块。相关方法 `Enumerator#with_object(object) [{ |*arguments| block}]` 接受一个对象（通常是像数组或哈希表这样的容器），并创建一个新的枚举器，将该对象作为第二个参数传递。

你还可以使用 `Enumerator#+` 将另一个可枚举对象添加到当前枚举器的末尾，将这些值追加到已有的值之后。

使用 `Enumerator#each(*appending_args) [{ |element| block}]` 并带代码块会调用整个枚举器。`each` 方法还接受可能需要传递给枚举器早期部分的参数。在这种情况下，字符串被转换为基于 `split` 方法的枚举器，但 `each` 调用传递了决定字符串如何分割的参数：

| ​  | `x = "a string of words".to_enum(:split)` |

| ​  | `x.each("o").to_a` *# => ["a string ", "f w", "rds"]* |

### 惰性枚举器

惰性枚举器是通过调用 `Enumerable#lazy` 方法形成的。通常，它是枚举器方法链的起点，如前面的 `produce` 示例所示。一旦 `lazy` 成为方法链的一部分，它就会改变整个链的行为，使值一次一个地通过链传递，而不是一次性全部传递。

例如，如果你有一个像 `x.map(&:foo).select(&:bar).map(&:baz).take(5)` 这样的调用链，整个数组会被映射，然后过滤，然后再映射，最后检索前五个元素。如果原始对象 `x` 很长或者是无限的，这个链可能会非常慢，特别是因为我们只想要五个元素。通过使其惰性化，如 `x.lazy.map(&:foo).select(&:bar).map(&:baz).take(5)`，行为就改变了。`x` 的第一个元素被映射，然后通过 `select` 过滤，如果通过，则通过 `baz` 映射并添加到 `take` 的列表中。这个过程一个接一个地继续，直到 `take(5)` 完成，这意味着如果 `x` 很长，处理的元素会少得多。




你可以通过调用 `eager` 来解除枚举器链的惰性求值，这允许你将惰性枚举器转换为可以从方法返回或用作期望枚举器参数的方法的参数。

## 哈希

`Hash` 将任意索引与任意值关联起来，是 Ruby 中最灵活的基础类。虽然 `Hash` 确实实现了 `each` 和 `Enumerable`，但哈希的行为与数组和集合略有不同。

### 创建哈希

哈希有一种使用花括号将键与值关联的字面量语法。将键与值分开的原始形式使用 `=>` 符号，通常称为哈希火箭：

```ruby
hash = {"a" => 1, "b" => 2, "c" => 3}
```

通常，你希望哈希的键是不可变的值，符号是常用的选择。如果键是符号，那么你可以使用冒号将键与值分开。冒号也会将字符串转换为符号。此字面量中的键是 `:a`、`:b` 和 `:c`，都是符号：

```ruby
hash = {a: 1, "b": 2, c: 3}
```

你可以在单个哈希字面量中使用两种风格，但如果你使用冒号风格，键必须是字符串或裸词。其他任何内容都会导致语法错误。

如果键是符号，并且该符号在当前上下文中有意义，那么你可以只使用键，值将被假定为局部值。因此，以下两个哈希是等效的：

```ruby
a = 1
b = 2
c = 3
{a: a, b: b, c: c}
{a:, b:, c:}
```

`Hash` 类也响应 `[]` 来创建新哈希，这是字面量语法 `Hash[a: 1, b: 2]` 的一种较少使用的替代方法。参数可以是键/值对、另一个哈希、两个元素数组的列表，或者只是一个参数列表，在这种情况下，Ruby 假定键和值交替出现。

方法 `Hash.new(default_value = nil) [{ |hash, key| block}]` 将创建一个空哈希。此方法接受一个可选参数，该参数用作哈希中不存在的键的默认值。在此用法中，默认值在每次使用时不会被复制，因此你应该使用不可变值，如标量，而不是可变值，如空数组。因此，这不会达到你想要的效果：

```ruby
sample = Hash.new([])
sample[:a] << "alpha" # => ["alpha"]
sample[:b] << "beta" # => ["alpha", "beta"]
sample[:a] # => ["alpha", "beta"]
sample[:b] # => ["alpha", "beta"]
```

这里的想法是绕过为每个新键创建数组，只使用一个默认值，但在这个版本中，只有一个数组用作默认值，因此向不同键添加值只会更新单个默认值。

或者，你可以传递一个代码块，当请求哈希中不存在的键时调用该代码块。代码块接受两个参数——哈希和新键——并返回该键的默认值。这使你能够为每个键创建一个新的默认对象：

```ruby
sample = Hash.new { |hash, key| hash[key] = [] }
sample[:a] << "alpha" # => ["alpha"]
sample[:b] << "beta" # => ["beta"]
sample[:a] # => ["alpha"]
sample[:b] # => ["beta"]
```

### 哈希值

使用 `Hash#[]` 方法访问哈希值：

```ruby
hash = {a: 1, "b": 2, c: 3}
hash[:a] # => 1
```

返回与键关联的值。Ruby 使用 `eql?`（或 `==`）来确定键。符号键不与字符串值匹配（尽管你可能在 Ruby on Rails 中看到这一点，它有一个流行的扩展允许字符串和符号键重叠）。

如果没有匹配的键并且哈希有默认值，Ruby 将返回默认值。如果没有匹配的键并且哈希有默认代码块，Ruby 将调用该代码块并返回结果值。如果哈希没有默认值，Ruby 将返回 `nil`。

Ruby 确实有一种以不同语义检索值的方法。`Hash#fetch(key, default_value = nil) [{ |key| block }]` 方法接受一个键和一个可选的默认值。默认值可以是第二个位置参数，也可以是接受单个参数（键）的代码块。如果使用哈希中不存在的键调用 `fetch`，它将返回默认值。如果没有默认值，`fetch` 会引发 `KeyError`。

因此，我们可以使用 `fetch` 编写我们之前的示例，如下所示：

```ruby
sample = {}
sample[:a] = sample.fetch(:a, []) << "alpha"
sample[:b] = sample.fetch(:b, []) << "beta"
sample[:a] # => ["alpha"]
sample[:b] # => ["beta"]
```

你可以使用 setter 方法 `Hash#default=(value)` 更改默认值，该方法接受右侧的任何任意值并将其作为缺失键的新默认值。类似地，`Hash#default_proc=(proc)` 方法接受一个 proc 并将其作为新的默认值。与 `Hash.new` 一样，proc 接受两个参数：接收哈希和正在查找的键。有 getter 方法 `Hash#default` 和 `Hash#default_proc`，它们返回默认值的当前值。

如果你想同时从多个键检索值，`Hash#values_at(*keys)` 方法接受多个键并按顺序返回这些键的值的数组，对于不存在的键返回 `nil` 或默认值。`Hash#fetch_values(*keys) [{ |key| block }]` 方法执行相同的操作，只是它接受一个代码块，该代码块在缺失键时被调用，如果没有代码块，它会引发 `KeyError`：

```ruby
hash = {a: 1, b: 2, c: 3, d: 4}
hash.values_at(:b, :g, :d) # => [2, nil, 4]
hash.fetch_values(:b, :g, :d) { |key| key.to_s } # => [2, "g", 4]
```

哈希也响应 `Hash#dig(key, *identifiers)`，通过在哈希中查找第一个参数，然后向该结果发送带有其余参数的 `dig` 消息，依此类推，直到用完参数。

如果出于某种原因你想要键值对，`Hash#assoc(key)` 方法接受一个键并返回匹配的键/值对作为两个元素的数组。

如果你有值并想要匹配的键，`Hash#key(value)` 方法返回哈希中具有该值的第一个键。`Hash#rassoc(value)` 方法以数组形式给你整个键/值对（我们将在 *迭代哈希* 中介绍哈希排序，并在 *查询哈希* 中介绍一些哈希的布尔查询）：

```ruby
hash = {a: 1, b: 2, c: 3, d: 4}
hash.assoc(:b) # => [:b, 2]
hash.key(2) # => :b
hash.rassoc(2) # => [:b, 2]
```

### 设置值

你使用 `Hash#[]=` 方法在哈希中设置一个值，该方法别名为 `Hash#store(key, value)` 方法。当你调用 `[]=` 时，如果方括号中的键存在于哈希中，则与该键关联的值将被更新。如果键不存在于哈希中，则会添加该键及其值，并将其附加到哈希的末尾以用于排序目的。

要从哈希中完全删除一个键，`Hash#delete(key) [{ |key| block }]` 方法接受该键。如果键在哈希中，它会删除该键并返回关联的值，否则返回 `nil`。如果键不在哈希中，可选的代码块将使用该键调用，并返回该值：

```ruby
hash = {a: 1, b: 2, c: 3, d: 4}
hash[:b] = 700
hash[:e] = 5
hash.delete(:c) # => 3
hash # => {:a=>1, :b=>700, :d=>4, :e=>5}
```

一个相关的方法 `Hash#delete_if [{ |key, value| block }]` 接受一个带有键和值的代码块，并从哈希中删除代码块返回 true 的每个元素：

```ruby
hash = {a: 1, b: 2, c: 3, d: 4}
hash.delete_if { |key, value| value.even? } # => {:a=>1, :c=>3}
```



## 哈希

| ​ | hash ​*# => {:a=>1, :c=>3}*​ |

如果你想合并两个或多个哈希，`Hash#merge(*other_hashes) [{key, old_value, new_value}]` 方法可能正是你所需要的。`merge` 接受一个或多个哈希作为参数，以及一个可选的代码块。它返回一个新的哈希，以原始接收哈希为起点，并逐个添加参数中的每个键值对。如果遇到哈希中已存在的键且没有代码块参数，新值会覆盖旧值。如果有代码块参数，则代码块接受三个参数——键、现有值和新值——代码块的结果会被添加到哈希中。

`Hash#merge!(*other_hashes) [{key, old_value, new_value}]`（也别名为 `update`）的行为相同，但它会就地修改接收哈希，并返回该哈希：

| ​ | hash_1 = {​*a:* ​1, ​*b:* ​2, ​*c:* ​3} |

| ​ | hash_2 = {​*c:* ​5, ​*d:* ​4, ​*e:* ​6} |

| ​ | hash_1.​**merge**​(hash_2) ​*# => {:a=>1, :b=>2, :c=>5,*​ |

| ​ | ​*# .. :d=>4, :e=>6}*​ |

| ​ | hash_1.​**merge**​(hash_2) { &#124;key, old, new&#124; old + new } ​*# => {:a=>1, :b=>2, :c=>8,*​ |

| ​ | ​*# .. :d=>4, :e=>6}*​ |

## 查询哈希

有几种方法可以查询哈希中的信息。`Hash#length` 方法（别名为 `size`）返回哈希中键值对的数量。`Hash#empty?` 方法在哈希中没有键值对时返回 `true`。

如果你想找出某个特定的键是否在哈希中，你会使用 `Hash#key?(key)`，它别名为 `has_key?`、`include?` 或 `member?`，但 `key?` 最常用。它接受一个参数，如果该参数在键列表中，则返回 `true`。

反过来，如果你想知道哈希是否具有某个特定的值（无论键是什么），你会使用 `Hash#value?(value)` 方法，它别名为 `has_value?`。

哈希还有一个单独版本的 `Hash#any?(key_value-array) [{ |key, value| block }]`。不带代码块的版本接受一个两元素数组（即一个键和一个值），如果该键值对在哈希中，则返回 `true`。

## 遍历哈希

在 Ruby 中遍历哈希时，重要的是要记住哈希的顺序是一致的，并且基于键值对添加到哈希的顺序。因此，使用任何哈希遍历方法遍历哈希时，第一个添加的元素总是第一个，第二个添加的元素是第二个，依此类推。

哈希实现 `Hash#each [{ |key, value| block }]` 的方式与数组略有不同，因为 `each` 的代码块参数接受一个两元素数组作为参数：键和值。如方法签名所示，你可以解引用数组，使其看起来像是传递了两个参数给代码块。然后代码块会依次在每个键值对上调用。此方法也别名为 `Hash#each_pair`。

你可以使用 `Hash#each_key [{ |key| block }]`（按顺序遍历所有键）或 `Hash#each_value [{ |value| block}]`（按顺序遍历所有值）进行单参数代码块遍历。或者，你可以使用 `Hash#keys` 按顺序获取所有键的数组，或使用 `Hash#values` 按顺序获取所有值的数组。

哈希响应与其他包含 `Enumerable` 的类相同的 `select` 和 `reject` 方法，但与 `each` 一样，代码块接受一个包含两个元素的数组：键和值。此外，哈希版本返回一个新的哈希。哈希还定义了 `select!` 和 `reject!`，它们就地修改原始参数，而不是返回一个新的哈希。

## 比较哈希

如果两个哈希具有相同的键，并且每个键的值相等，则它们相等（`Hash#==`）。键的顺序无关紧要；重要的是值匹配。

比较两个哈希与比较集合有些相似。`Hash` 类定义 `Hash#<` 为 `true`，如果左侧是右侧的真子集，这意味着左侧的每个键值对都必须在右侧，并且右侧有更多的键值对。`Hash#<=` 方法是常规子集方法，因此两个哈希可以相等。`Hash#>` 和 `Hash#>=` 方法适用于真超集和超集。

哈希没有实现自己的 `<=>` 实现。相反，它们采用父类（`Object`）的实现。这似乎在哈希相等时返回 `true`，否则返回 `nil`，也就是说，这可能不是比较哈希的有用方法。

## 修改哈希

有几种方法可以修改哈希。`Hash#clear` 方法从哈希中移除所有键值对。`Hash#compact` 方法返回一个新哈希，移除所有值为 `nil` 的键值对。`Hash#compact!` 方法具有相同的行为，但就地修改原始参数。

哈希还响应 `Hash#shift`，它移除并返回第一个键值对。

如果你想获取哈希的子集，可以使用 `Hash#slice(*keys)` 方法，它接受任意数量的参数，并返回一个新哈希，仅包含键在参数列表中的键值对。相反的是 `Hash#except(*keys)`，它返回一个新哈希，包含所有键不在参数列表中的键值对。

## 转换哈希

哈希可以通过多种方式进行转换或变换。`Hash#to_a` 方法将哈希转换为两元素 `[key, value]` 数组的数组。如果你想得到一个一维数组，可以使用 `Hash#flatten(level = 1)`，它等同于 `hash.to_a.flatten(level)`。默认情况下，`Hash#flatten` 不会递归地展平碰巧是数组的值——你可以通过一个可选参数来指定展平多少层的子数组值。默认是展平 1 层，负参数会展平所有值，无论它们嵌套多深。

`Hash#to_s` 方法转换为字符串，这里提到它的唯一原因是，无论使用哪种语法创建哈希，字符串都使用 `key => value` 语法。

`Hash#invert` 方法创建一个新哈希，其中所有值成为键，所有键成为值。如果多个键共享相同的值，哈希序列中较后的键将替换较早的键。

一个有趣的转换是 `to_proc`。`Hash#to_proc` 方法返回一个 `Proc`，它接受参数并将这些参数用作哈希的键，返回关联的值。`to_proc` 存在的一个副作用是，我们经常用于符号的相同 `&` 技巧也可以用于哈希：

| ​ | hash = {​*a:* ​1, ​*b:* ​2, ​*c:* ​3} |

| ​ | hash.​**to_a**​ ​*# => [[:a, 1], [:b, 2], [:c, 3]]*​ |

| ​ | hash.​**flatten**​ ​*# => [:a, 1, :b, 2, :c, 3]*​ |

| ​ | hash.​**to_s**​ ​*# => "{:a=>1, :b=>2, :c=>3}"*​ |

| ​ | hash.​**invert**​ ​*# => {1=>:a, 2=>:b, 3=>:c}*​ |

| ​ | hash_proc = hash.​**to_proc**​ |

| ​ | hash_proc.​**call**​(​*:a*​) ​*# => 1*​ |

| ​ | [​*:a*​, ​*:b*​, ​*:c*​].​**map**​(&hash) ​*# => [1, 2, 3]*​ |

`Hash#transform_keys(hash = nil) [{ |key| block}]` 和 `Hash#transform_values [{ |value| block }]` 方法是 `map` 的良好替代品，如果你只想更改哈希的一部分。每个方法都接受一个代码块，`transform_keys` 返回一个新哈希，其中每个键值对的值与原始相同，但键是代码块的结果。如果传递了可选的哈希参数，键会先在那里查找，然后再尝试代码块。`transform_values` 方法类似，但每个结果对具有相同的键，值是代码块的结果。这两个方法都有 `!` 形式，`transform_keys!` 和 `transform_values!`，它们就地修改原始哈希，而不是返回一个新哈希：

| ​ | hash = {​*a:* ​1, ​*b:* ​2, ​*c:* ​3} |

| ​ | hash.​**transform_keys**​ { &#124;key&#124; key.​**upcase**​ } ​*# => {:A=>1, :B=>2, :C=>3}*​ |

| ​ | hash.​**transform_values**​ { &#124;value&#124; value ** 3 } ​*# => {:a=>1, :b=>8, :c=>27}*​ |

## 集合



# Ruby Set

Ruby 的 `Set` 介于 `Array` 和 `Hash` 之间——它是一个包含唯一元素的集合。`Set` 类是 `Object` 的子类，它定义了 `each` 方法并包含了 `Enumerable` 模块，因此本章描述的所有 `Enumerable` 方法都适用于集合。`Set` 的元素排序方式与 `Hash` 的键排序方式相同——它们保留元素被添加到集合中的顺序。换句话说，多次迭代一个集合总是会得到相同的顺序，但你不能通过索引访问集合中的任意元素。

要在 Ruby 3.2 之前的版本中使用 `Set`，你需要显式调用 `require "set"`。

## 创建集合

有几种方法可以创建 `Set`。`Enumerable` 类定义了 `Enumerable#to_set`，它将集合转换为 Set，并在此过程中移除重复项。`Set` 类有一个独特的 API，其中 `Set.new(enumerable = nil) [{ |element| block }]` 接受一个 `Enumerable` 并将其转换为 Set。如果你只有一堆对象并想用它们创建一个 Set，`Set` 类实现了 `[]` 方法：

| | `Set.new([1, 2, 3])` `# => #<Set: {1, 2, 3}>` |
| | `Set[1, 2, 3]` `# => #<Set: {1, 2, 3}>` |

如果你传递给 `Set.new` 的值不是 `Enumerable`，你会得到一个 `ArgumentError`。老实说，第二种形式需要一点时间来适应。

Set 的元素是唯一的，唯一性基于 `Object#hash`，在正常情况下，这与 `eql?` 相同。（这与 `Hash` 用于唯一键的逻辑相同。）你可以使用 `compare_by_identity` 方法为单个集合更改此行为，该方法将集合更改为基于元素的内部对象 ID 进行比较。

## 修改集合

你可以使用 `Set#add(object)` 方法向 `Set` 添加单个对象，该方法也别名为 `<<`。如果你想添加多个项目，可以使用 `Set#merge(*enumerables)`，它接受一个或多个 `Enumerable` 对象作为参数，并将它们的元素逐一添加到 `Set` 中。`Set#add?(object)` 方法接受一个参数。如果该参数不在集合中，则添加该参数并返回集合。如果该参数已在集合中，则不执行任何操作，方法返回 `nil`。这偏离了 Ruby 的惯用做法，即问号方法通常返回字面量 `true` 或 `false`。

要从集合中移除对象，`Set#delete(object)` 方法从集合中移除该对象并返回更新后的集合。类似的方法 `Set#delete?(object)` 如果对象在集合中，则移除该对象并返回集合，否则不执行任何操作并返回 `nil`。如果你想从集合中移除可枚举对象中的每个元素，可以使用 `subtract` 方法。这个方法与我们稍后会看到的算术方法不同，因为它会就地修改集合。`clear` 方法会完全清空集合。

对于条件删除，集合定义了 `Set#delete_if { |object| block }`，它接受一个代码块，并删除代码块返回真值的项目；以及其反向方法 `Set#keep_if { |object| block }`，它接受一个代码块，并删除代码块返回假值的项目。（集合还定义了 `Set#select! { |object| block }`，它等同于 `keep_if`，以及 `Set#reject! { |object| block }`，它等同于 `delete_if`，但 bang 方法在集合未更改时返回 `nil`。）

## 比较集合

集合的比较与其他可枚举类型的比较略有不同。如果两个集合包含相同的元素且顺序无关紧要，则它们是 `Set#eql?(other)` 或 `Set#==(other)`。如果对象在集合中，则集合与该对象是 `Set#===(other)`，这使得集合在 case 语句中很有用。`===` 运算符别名为 `member?` 和 `include?`。集合还定义了 `Set#length` 为集合中的元素数量，以及 `Set#empty?` 在集合有 0 个元素时为 `true`。

集合实现了 `Comparable` 和 `Set#<=>` 运算符，但其实现可能与你预期的不太一样。`<=>` 运算符模拟了 `eql?` 的行为，这意味着如果两个集合具有相同的元素，则返回 0。大于/小于的行为仅基于两个集合之间的逻辑关系，而不是元素的值。如果左侧集合是右侧集合的真子集，则 `<=>` 返回 -1。如果右侧集合是左侧集合的真子集，则 `<=>` 返回 1。如果两个集合没有子集/超集关系，即每个集合都有不在另一个集合中的元素，则 `<=>` 返回 `nil`。

基本上，`<` 别名为 `proper_subset?`，`<=` 别名为 `subset?`，`>` 是 `proper_superset?`，`>=` 是 `superset?`。集合还定义了 `Set#disjoint?(other_set)`，如果集合没有共同元素则返回 `true`，以及 `Set#intersect?(other)`，如果集合至少有一个共同元素则返回 `true`。

| | `a = Set[1, 2, 3]` |
| | `b = Set[3, 2, 1]` |
| | `c = Set[2, 1]` |
| | `d = Set[1, 2, 3, 4]` |
| | `e = Set[2, 3, 4, 5]` |
| | |
| | `a == b` `# => true` |
| | `b === 3` `# => true` |
| | `b === "3"` `# => false` |
| | `c <=> b` `# => -1` |
| | `d <=> c` `# => 1` |
| | `d < c` `# => false` |
| | `d > c` `# => true` |
| | `d <=> e` `# => nil` |
| | `d.disjoint?(e)` `# => false` |
| | `d.intersect?(e)` `# => true` |

## 集合操作

集合对算术运算符的响应方式与数组类似：

*   集合并集返回一个新集合，包含两个操作数中的所有元素，没有重复项。该方法是 `Set#union(other)`，别名为 `+` 和 `|`。

*   集合交集返回一个新集合，包含同时存在于两个操作数中的所有元素。该方法是 `Set#intersection(other)`，别名为 `&`。

*   集合差集返回一个新集合，包含在左侧操作数中但不在右侧操作数中的元素。该方法是 `Set#difference(other)`，别名为 `-`。

*   集合对称差集返回一个新集合，包含恰好存在于两个操作数之一中的所有元素，运算符是 `Set#^`。

*   你可以使用 `Set#classify { |element| block }` 方法根据各种标准将集合拆分为子集，该方法接受一个代码块并返回一个哈希。哈希的键是代码块的唯一值，哈希的值是集合中返回相同值的每个元素。

| | `require "set"` |
| | `d = Set[1, 2, 3, 4]` |
| | `e = Set[2, 3, 4, 5]` |
| | `d \| e` `# => #<Set: {1, 2, 3, 4, 5}>` |
| | `d.union(e)` `# => #<Set: {1, 2, 3, 4, 5}>` |
| | `d & e` `# => #<Set: {2, 3, 4}>` |
| | `d.intersection(e)` `# => #<Set: {2, 3, 4}>` |
| | `d.difference(e)` `# => #<Set: {1}>` |
| | `d - e` `# => #<Set: {1}>` |
| | `d ^ e` `# => #<Set: {5, 1}>` |
| | `d.classify { \|x\| x.even? }` `# => {false=>#<Set: {1, 3}>, true=>#<Set: {2, 4}>}` |

版权所有 © 2024, The Pragmatic Bookshelf。

# 第 29 章

库参考：输入、输出、文件和格式

在本章中，我们将更仔细地研究 Ruby 的输入和输出（I/O）类，包括从文件读取和写入、操作文件以及管理文件格式。我们将比本书第一部分更详细地研究它们的 API 和功能。本章的目标是为你提供更多关于这些类可以做什么的信息，并一起讨论相关功能，以便你可以浏览并可能找到可能对你有帮助的新功能。

这并非旨在完整列出每个类、方法或选项。有关完整信息，请参阅官方 Ruby 文档 [`docs.ruby-lang.org`](https://docs.ruby-lang.org)。



在本章中，当首次提及某个方法时，我们会提供其完整名称和签名。符号 `Foo.bar` 表示类或模块方法，而 `Foo#bar` 表示实例方法。可选参数使用 Ruby 语法及其默认值表示，如 `Foo#bar(name, size = 0)`。动态大小的参数使用星号语法表示，如 `Foo#bar(*files, **options)`。块参数使用花括号语法表示，并说明块的参数是什么，如 `Foo#bar { |object| block }`。可选的块参数会用方括号括起来，`Foo#bar [{block}]`。请注意，此描述语法与官方文档略有不同，并且在某些情况下，官方文档显示为多个方法签名的地方，我们选择将其显示为一个带有默认值的签名。此外，参数名称有时与官方文档不同，以使命名更清晰。

## CSV

逗号分隔值数据文件通常用于传输表格信息，特别是用于导入和导出电子表格和数据库信息。Ruby 当前的 CSV 库基于 James Edward Gray II 的 FasterCSV gem。`CSV` 对象可能拥有整个 Ruby 库中最好的官方文档，其内容超出了此处讨论的范围。

Ruby 的 CSV 库处理数组（对应 CSV 文件中的行）和字符串（对应行中的元素）。如果一行中的某个元素缺失，它在 Ruby 中将表示为 `nil`。

通用的 CSV 解析方法是 `CSV.parse(string_or_io, headers: nil, **options) [{|row|}]`，并接受一个可选的块。主要参数是一个字符串或一个 IO 对象，可能是一个 `File`，但不是文件名。字符串对象会被转换为 `StringIO`（参见 ​*StringIO*​）。

如果没有块且没有 `headers` 选项，CSV 文件将被转换为一个数组的数组并返回。如果有块但没有 `headers` 选项，则块将被调用一次，每次调用时，每行的数据被解析为一个数组。

如果 `headers` 选项设置为一个字符串数组且没有块，则该方法将数据作为 `CSV::Table` 返回，这是一个你可以视为数组的数组或哈希数组的数据结构。因此，你可以通过其标题名称或其在行中的位置来引用一个项目。如果 `headers` 选项设置为 `true`，则标题名称将从 CSV 数据的第一行推断出来。如果有块，每行将被转换为一个 `CSV::Row` 对象并传递给块。

其余选项允许你控制解析，包括 `row_sep`、`col_sep` 和 `quote_char`。

通常你会有一个文件名用于你的对象，而不需要创建一个 `File` 对象。方法 `CSV.read(source, headers: nil, **options)` 打开 `source` 参数以创建一个 IO 对象，并将其传递给 `CSV.parse`，一步完成并返回一个数组的数组或一个 `CSV::Table`。方法 `CSV.foreach(source, mode = "r", **options) {block}` 接受一个块，并将每行作为数组或 `CSV::Row` 返回给块，具体取决于 `headers:` 选项是否设置。

这些示例中使用的文件如下：

[sl_csv/csvfile.csv](http://media.pragprog.com/titles/ruby5/code/sl_csv/csvfile.csv)

| ​  | 12,eggs,2.89, |

| ​  | 2,"shirt, blue",21.45,special |

| ​  | 1,"""Hello Kitty"" bag",13.99 |

[sl_csv/csvfile_with_header.csv](http://media.pragprog.com/titles/ruby5/code/sl_csv/csvfile_with_header.csv)

| ​  | Count,Description,Price |

| ​  | 12,eggs,2.89, |

| ​  | 2,"shirt, blue",21.45,special |

| ​  | 1,"""Hello Kitty"" bag",13.99 |

此示例读取一个包含 CSV 数据的文件并逐行处理：

[sl_csv/sample_0.rb](http://media.pragprog.com/titles/ruby5/code/sl_csv/sample_0.rb)

```ruby
require "csv"
CSV.foreach("#{__dir__}/csvfile.csv") do |row|
  qty = row[0].to_i
  price = row[2].to_f
  printf "%20s: $%5.2f %s\n", row[1], qty * price, row[3] || " ---"
end
```

*输出：*

| ​  | eggs: $34.68 --- |

| ​  | shirt, blue: $42.90 special |

| ​  | "Hello Kitty" bag: $13.99 --- |

在这种情况下，我们处理一个包含标题行的 CSV 文件。请注意，CSV 会自动转换看起来像数字的字段：

[sl_csv/sample_1.rb](http://media.pragprog.com/titles/ruby5/code/sl_csv/sample_1.rb)

```ruby
require "csv"
total_cost = 0
CSV.foreach(
  "#{__dir__}/csvfile_with_header.csv",
  headers: true, converters: :numeric
) do |data|
  total_cost += data["Count"] * data["Price"]
end
puts "Total cost is #{total_cost}"
```

*输出：*

| ​  | Total cost is 91.57 |

你可以通过使用 `CSV.new(string_or_io, **options)` 或 `CSV.open(path, mode = "rb", options) [{ |csv| block }]` 创建一个新的 CSV 来写入 CSV 文件。`open` 方法将新的 CSV 对象传递给一个块。然后你可以通过使用 `<<` 运算符（别名为 `add_row` 方法）将数组传递给 CSV 对象来向文件添加行。

此示例使用 `|` 作为列分隔符，将 CSV 数据写入现有的打开流（标准输出）：

[sl_csv/sample_2.rb](http://media.pragprog.com/titles/ruby5/code/sl_csv/sample_2.rb)

```ruby
require "csv"
csv = CSV.new($stdout, col_sep: "|")
csv << [1, "line 1", 27]
csv << [2, nil, 123]
csv << [3, "|bar|", 32.5]
csv.close
```

*输出：*

| ​  | 1|line 1|27 |

| ​  | 2||123 |

| ​  | 3|"|bar|"|32.5 |

此示例从被视为二维表的 CSV 文件中读取和写入：

[sl_csv/sample_3.rb](http://media.pragprog.com/titles/ruby5/code/sl_csv/sample_3.rb)

```ruby
require "csv"

table = CSV.read(
  "#{__dir__}/csvfile_with_header.csv",
  headers: true, header_converters: :symbol
)
puts "Row count = #{table.count}"
puts "First row = #{table[0].fields}"
puts "Count of eggs = #{table[0][:count]}"
table << [99, "red balloons", 1.23]
table[:in_stock] = [10, 5, 10, 10]
puts "\nAfter adding a row and a column, the new table is:"
puts table
```

*输出：*

| ​  | Row count = 3 |

| ​  | First row = ["12", "eggs", "2.89", nil] |

| ​  | Count of eggs = 12 |

| ​  |  |

| ​  | After adding a row and a column, the new table is: |

| ​  | count,description,price,,in_stock |

| ​  | 12,eggs,2.89,,10 |

| ​  | 2,"shirt, blue",21.45,special,5 |

| ​  | 1,"""Hello Kitty"" bag",13.99,10 |

| ​  | 99,red balloons,1.23,,10 |

## Dir

`Dir` 类用于与文件系统中的目录进行交互。像 Ruby 的许多文件操作类一样，它既有大量的类方法，也有实例方法，在某些情况下功能重复。

你可以使用 `Dir.new(path)` 创建一个 `Dir` 实例，其中 `path` 是一个字符串或可以隐式转换为字符串的东西，因为它实现了 `to_str`（所以 `Pathname` 对象可以在这里使用）。路径是相对于当前系统工作目录的。有一个可选的关键字参数 `encoding:`，它指定了你查看目录时的编码。

从技术上讲，目录可以在 Ruby 中打开和关闭；当打开时，它们会流式传输其子文件列表。类方法 `Dir.open(path) {|dir|}` 接受一个路径和一个块。它将新目录作为参数传递给块，并在块完成后关闭目录。



目录实例实现了每个文件，为目录中的每个文件（包括特殊文件`.`和`..`）生成一次。它们还包含`Enumerable`，因此可以在`Dir`实例上使用 Enumerable 中讨论的所有方法。

### 处理文件

在 Ruby 中，你对目录对象的大部分操作是搜索其文件。在 Ruby 中，最灵活且可能最常用的方法是`Dir.glob(pattern, *flags, base: nil, sort: true) [{block}]`。`glob`方法接受一个必需参数：用于匹配文件的模式。它返回当前目录中与模式匹配的文件数组。模式可以是字符串或字符串数组。如果是数组，则当文件匹配数组中的任何元素时，该文件将被返回。

可选地，`glob`可以接受一个块参数，在这种情况下，每个匹配的文件名都会传递给块，方法返回`nil`。

`glob`有三个可选参数。`flags`是一个位置参数，可以影响匹配（有关列表，请参见表 30，文件模式匹配标志）。一个可选的关键字参数`base:`允许你更改要搜索的目录，并传递一个相对于当前目录的字符串。一个可选的`sort:`关键字参数默认为`true`；如果为`false`，则结果匹配项不会被排序。

模式匹配是你通常使用`glob`的原因。它不是正则表达式模式，它更接近（但不完全相同于）Unix shell 使用的 glob 模式。像文件 glob 一样，普通字符匹配自身，特殊字符匹配特定模式。下表所示描述了特殊字符。

* * *

表 27. Glob 模式

| 模式 | 含义 |
| --- | --- |
| `*` | 文件名中的任何字符序列：`*`将匹配所有文件，`c*`将匹配所有以`c`开头的文件，`*c`将匹配所有以`c`结尾的文件，`*c*`将匹配所有名称中包含`c`的文件。 |
| `**` | 匹配零个或多个目录（因此`**/fred`匹配当前目录或其下名为`fred`的文件）。 |
| `?` | 匹配文件名中的任意一个字符。 |
| `[chars]` | 匹配`chars`中的任意一个字符。如果`chars`中的第一个字符是`^`，则匹配不在剩余集合中的任何字符。 |
| `{patt,...}` | 匹配大括号中指定的模式之一。这些模式可能包含其他元字符。 |
| `\` | 移除下一个字符的任何特殊含义。 |

* * *

`glob`方法也以`[]`作为别名。主要区别在于方括号方法可以接受多个参数，因此`Dir["*.x", "*.y"]`等同于向`glob`传递一个数组：`Dir.glob(["*.x", "*.y"])`。

以下示例中使用的目录包含两个常规文件（`config.json`和`pickaxe.rb`）、父目录（`..`）和目录本身（`.`）：

[ref_io/dir.rb](http://media.pragprog.com/titles/ruby5/code/ref_io/dir.rb)

```ruby
Dir.chdir("testdir") # => 0

Dir.glob("config.?") # => []
Dir.glob("*.[a-z][a-z]") # => ["pickaxe.rb"]
Dir.glob("*.[^r]*") # => ["config.json"]
Dir.glob("*.{rb,json}") # => ["pickaxe.rb", "config.json"]
Dir.glob("*") # => ["config.json", "pickaxe.rb"]
Dir.glob(%w[*.rb *.json]) # => ["pickaxe.rb", "config.json"]
Dir.glob("*", File::FNM_DOTMATCH) # => [".", "config.json", "pickaxe.rb"]

Dir.chdir("..") # => 0
Dir.glob("code/**/fib*.rb") # => ["code/irb/fibonacci_sequence.rb",
# .. "code/rdoc/fib_example.rb",
# .. "code/tut_containers/fibonacci_up_to.rb",
# .. "code/tut_threads/fiber_word_count.rb"]
Dir.glob("**/rdoc/fib*.rb") # => ["code/rdoc/fib_example.rb"]

Dir["config.?"] # => []
Dir["*.json"] # => ["data.json"]
Dir["*.rb"] # => []
Dir["*.rb", "*.json"] # => ["data.json"]
```

没有与`Dir.glob`等效的实例方法，但你可以主要使用`Dir#filter`来管理。

如果你只想获取目录中所有文件的列表，类方法`Dir.children(path)`接受一个路径并返回该目录中所有文件的数组，不包括特殊文件标记`.`和`..`。`Dir.entries(path)`方法执行相同的操作，但包括特殊文件标记。`children`方法在实例上可用，但`entries`不可用。

要遍历目录，类方法`Dir.each_child(path) {block}`接受一个块，并为目录中由`children`返回的每个条目执行一次块，因此它实际上等同于`Dir.children("foo").each`。迭代方法`Dir.foreach(path) {block}`执行相同的操作，但针对`entries`的结果，因此它实际上是`Dir.entries("foo").each`。`dir`的实例也有`Dir#each_child {block}`，它跳过特殊的点文件描述符，以及`Dir#each {block}`，它不跳过。以下是一个示例：

[ref_io/dir_2.rb](http://media.pragprog.com/titles/ruby5/code/ref_io/dir_2.rb)

```ruby
Dir.children("testdir") # => ["pickaxe.rb",
# .. "config.json"]
Dir.entries("testdir") # => [".", "..",
# .. "pickaxe.rb",
# .. "config.json"]

result = []
Dir.each_child("testdir") { |name| result << name } # => nil
result # => ["pickaxe.rb",
# .. "config.json"]

instance = Dir.new("testdir")
instance.children # => ["pickaxe.rb",
# .. "config.json"]
instance_result = []
instance.each { |name| instance_result << name } # => #<Dir:testdir>
instance_result # => [".", "..",
# .. "pickaxe.rb",
# .. "config.json"]
```

如果目录没有子项，类方法`Dir.empty?`返回`true`；如果目录有子项，该方法返回`false`。

你也可以使用`Dir#read`外部遍历目录。以下是一个示例：

[ref_io/dir_3.rb](http://media.pragprog.com/titles/ruby5/code/ref_io/dir_3.rb)

```ruby
instance = Dir.new("testdir")
instance.read # => "."
instance.read # => ".."
```

### 使用 Dir 管理文件系统

你可以使用 Ruby 的`Dir`类来操作外部环境。

方法`Dir.exist?(pathname)`在路径相对于 Ruby 代码执行位置已存在于文件系统中时返回`true`。

类方法`Dir.chdir(path) [{block}]`接受一个字符串和一个可选的块。该方法的无块版本更改运行 Ruby 代码的进程的当前目录。块版本更改当前目录，运行块，然后将目录更改回其原始设置。实例方法`chdir`将进程的目录更改为由实例表示的目录。它只有无块形式。

可以使用类方法`Dir.delete(path)`从当前系统的文件结构中删除目录，该方法也别名为`Dir.rmdir(path)`和`Dir.unlink(path)`。（我们还将看到一个`FileUtils`版本。）可以使用类方法`Dir.mkdir(path)`创建目录。有一个可选的第二个选项，它是一个整数，用于设置新目录的 Unix 权限。如果由于某种原因无法创建目录，该方法会引发`SystemCallError`。



方法 `Dir.tmpdir` 返回系统的临时文件路径，你可以使用 `Dir.mktmpdir(prefix_suffix = nil, *rest, **options) [{ |dir| }]` 在其中创建一个临时目录。此方法无需必选参数，并返回临时目录的路径。如果传入一个代码块，新目录将作为参数传递给该块，块被执行，并在块结束时删除临时目录。

类方法 `Dir.pwd` 和 `Dir.getwd` 返回当前进程的工作目录，而 `Dir.home(username = nil)` 返回给定用户的当前主目录（如果未提供参数，则返回当前用户的主目录）。实例将通过 `path` 方法返回其路径——这将返回构造函数中给出的路径；它不会以任何方式规范化路径名。

## File

Ruby 中的 `File` 类有两大功能。首先，它是 `IO` 的子类，这意味着它处理从文件读取数据和向文件写入数据。其次，它添加了许多用于将文件作为对象进行操作的方法，类似于 `Dir` 类。由于读写行为主要由 `IO` 中定义的方法管理，我们将在 IO 中讨论 `IO` 时再探讨它。这里，我们将看看文件特定的操作。

大多数 `File` 操作方法是类方法，而大多数读写方法是实例方法。

### 打开文件

你可以使用 `File.new(filename, mode = "r", permissions = 0666, *options)` 或 `File.open(filename, mode = "r", permissions = 0666, *options) [{block}]` 来创建一个 `File` 实例。（注意，这不一定在底层系统中创建文件。）

`File.new` 和 `File.open` 接受相同的参数：一个文件名、一个可选的模式（默认为 `r`）、一个可选的 Unix 权限（默认为 `0666`）以及一些关键字选项。

两种方法都根据 `mode`（默认为 `"r"`）打开由 `filename` 指定的文件，并返回一个新的 `File` 对象。模式字符串包含有关文件打开方式的信息，以及可选的与文件数据关联的编码信息。模式字符串的形式为 `"file-mode[:external-encoding[:internal-encoding]]"`。`file-mode` 部分是下表中列出的选项之一。两个编码是你的解释器支持的编码的名称（或别名）。有关编码的更多信息，请参阅 Encoding。

* * *

表 28. 模式值

| 字符串 | 描述 |
| --- | --- |
| `r` | 只读，从文件开头开始（默认模式）。 |
| `r+` | 读写，从文件开头开始。 |
| `w` | 只写，将现有文件截断为零长度或创建一个新文件用于写入。 |
| `w+` | 读写，将现有文件截断为零长度或创建一个新文件用于读写。 |
| `a` | 只写，如果文件存在则从文件末尾开始；否则，创建一个新文件用于写入。 |
| `a+` | 读写，如果文件存在则从文件末尾开始；否则，创建一个新文件用于读写。 |
| `b` | 二进制文件模式（可以与前面列出的任何关键字母一起使用）。从 Ruby 1.9 开始，所有以二进制模式打开的端口（在 Unix 以及 DOS/Windows 上）都应提供此修饰符。要以二进制模式读取文件并接收字节流数据，请使用模式字符串 `"rb:ascii-8bit"`。 |

* * *

`new` 方法返回一个 `File` 实例，你可以从中读取或写入。文件保持打开状态，直到在该实例上调用 `close`。

`open` 方法接受一个代码块，并将新的文件实例传递给该块。在块内，你可以按需读取、写入或管理文件。文件在块结束时自动关闭。

你将与 `File` 一起使用的 `read` 和 `write` 方法是父类 `IO` 的方法，将在 IO 中讨论。

`options` 参数接受下表中列出的任何关键字选项：

* * *

表 29. 文件和 I/O 打开选项

| 选项 | 描述 |
| --- | --- |
| `autoclose:` | 如果为 `false`，则当此 I/O 对象被终结时，底层文件不会被关闭。 |
| `binmode:` | 如果为 `true`，则以二进制模式打开 I/O 对象（与 `mode: "b"` 相同）。 |
| `encoding:` | 将外部和内部编码指定为 `"external:internal"`（与 `mode` 参数中使用的格式相同）。 |
| `external_encoding:` | 指定外部编码。 |
| `flags` | 指定文件打开标志。如果同时使用了 `mode:`，则两个值将使用按位或组合。 |
| `internal_encoding:` | 指定内部编码。 |
| `mode:` | 指定本应是 `mode` 参数的内容。例如，`File.open("xx", "r:utf-8")` 与 `File.open("xx", mode: "r:utf-8")` 相同。 |
| `path:` | 字符串值用于 `inspect` 和一个名为 `path` 的 getter 方法。 |
| `textmode:` | 以文本模式打开文件（默认）。 |

* * *

此外，`options` 参数可以使用这些键/值对来控制编码。编码对也与 `String#encode` 中使用的相同。有关更多信息，请参见表 22，encode 和 encode! 的选项。

如果你想更改文件的操作系统模式，可以使用类方法或实例方法来完成，分别称为 `File.chmod(mode_integer, *filenames)` 或 `File#chmod(mode_integer)`。类方法将新模式作为整数（通常是八进制整数，例如 `0644`）以及一个或多个文件名（相对于 Ruby 程序启动的位置）作为其余参数。实例方法只接受模式整数作为参数。在这两种情况下，都会调用底层系统来更改文件的执行模式。

类似地，你可以使用类方法 `File.chown(owner_int, group_int, *file_names)` 或实例方法 `File#chown(owner_int, group_int)` 来更改文件的所有者。类方法 `chown` 的参数是新所有者的整数 ID、新组的整数 ID 以及文件名列表。实例方法由于已经附加到文件，因此只接受所有者和组 ID。

你可以使用 `File.delete(*filenames)`（别名为 `unlink`）删除一个或多个文件，该方法接受一系列文件名并从底层文件系统中删除它们。

你可以使用 `File.symlink(old_name, new_name)` 在底层操作系统中创建一个符号链接。如果底层操作系统没有符号链接，你将得到一个 `NotImplementedError`。

### 文件名

`File` 类提供了允许你将文件名分解为组成部分的方法。这些都是 `File` 的类方法。但是，如果你对文件进行更复杂的名称逻辑处理，你应该查看 `Pathname` 类，它提供了更多功能。（有关更多信息，请参阅 Pathname。）

`File.basename(file_name, suffix = nil)` 方法返回你通常所说的“文件名”。它是整个路径加上扩展名的最后一个组件。可选的第二个参数是一个后缀。如果使用了该参数并且它与文件名的末尾匹配，则后缀将从结果中移除——后缀不需要与扩展名长度相同，只需匹配字符串的末尾即可。特殊值 `.*` 匹配任何扩展名。

`File.dirname(file_name, level = 1)` 方法返回文件名中除基本名之外的所有内容——即路径中的目录名。可选的第二个参数是一个 `level`，表示从文件末尾要省略的子目录名称数量。默认值为 `1`，这会导致文件名被省略。使用 `0` 则返回整个路径名。

在这两种情况下，组件之间的分隔符是常量 `File::SEPARATOR` 和 `File::ALT_SEPARATOR`，它们依赖于操作系统。（并非所有系统都有备用分隔符。）



`File.extname(file_name)` 方法仅返回文件名的扩展名部分，包含点号。如果存在多个扩展名（如 `.rb.old`），则只返回最后一个。如果文件名以点号开头（如 `.gitignore`），则该文件名不被视为扩展名；你需要有另一个点号（如 `.my.zsh`）。如果文件名仅以点号结尾，在 Windows 平台上会返回一个点号，而在非 Windows 平台上则返回空字符串。

所有这些文件名操作都只是字符串处理。它们并不依赖于被操作的文件名是否实际存在于文件系统中：

[ref_io/filenames.rb](http://media.pragprog.com/titles/ruby5/code/ref_io/filenames.rb)

| | `File.basename("/usr/pickaxe/ruby/code.rb")` # => "code.rb" |
| | `File.basename("/usr/pickaxe/ruby/code.rb", ".rb")` # => "code" |
| | `File.basename("/usr/pickaxe/ruby/code.rb", "e.rb")` # => "cod" |
| | `File.basename("/usr/pickaxe/ruby/code.rb", ".*")` # => "code" |
| | |
| | `File.dirname("/usr/pickaxe/ruby/code.rb")` # => "/usr/pickaxe/ruby" |
| | `File.dirname("/usr/pickaxe/ruby/code.rb", 2)` # => "/usr/pickaxe" |
| | `File.dirname("/usr/pickaxe/ruby/code.rb", 3)` # => "/usr" |
| | |
| | `File.extname("/usr/pickaxe/ruby/code.rb")` # => ".rb" |

反过来，如果你有一系列路径名并希望得到一个完整的字符串，`File.join(*partial_path)` 方法会使用 `/` 连接这些路径名。请注意，无论你使用什么操作系统，`join` 都会使用正斜杠，即使在 Windows 系统上也能正常工作。有些人在动态构建文件名时，觉得 `join` 比字符串插值更具可读性：

| | `File.join("usr", "pickaxe", "ruby", "code.rb")` # => "usr/pickaxe/ruby/code.rb" |

### 路径

`File` 类还可以根据文件的完整路径名进行一些操作。

类方法 `File.absolute_path(file_name, directory_string = nil)` 接受一个可能是相对路径的文件名，并返回绝对路径。默认情况下，文件名被假定为相对于当前工作目录，但可以使用可选的第二个参数作为基准点。相关方法 `File.absolute_path?(file_name)` 在参数是绝对路径时返回 true。

方法 `File.expand_path(file_name, directory_string = nil)` 与 `absolute_path` 功能相同，但当文件名参数以波浪号 `~` 开头时除外，例如 `~noel`，这在 Unix 系统中表示主目录。在波浪号的情况下，`expand_path` 会使用 Unix 的 `HOME` 环境变量来展开 `~`，而 `absolute_path` 则将其视为一个恰好以波浪号开头的普通目录。

`File.path(path)` 方法会将参数转换为字符串返回，这仅在参数不是字符串时才有意义（例如，它是一个 `Pathname` 或其他类型）。

`File.realpath(pathname, directory_string = nil)` 和 `File.realdirpath(pathname, directory_string = nil)` 将返回绝对路径名——如果文件不存在，`realpath` 会抛出错误，而 `realdirpath` 允许路径的最后一个组件不存在，但路径名的任何其他组件必须存在。

换句话说，给定一个虚构的文件名 `nope.rb`，`absolute_path` 和 `expand_path` 方法会很乐意地给你一个指向不存在文件的完整路径，但 `realpath` 会抛出错误。`realdirpath` 可以正常工作，但如果参数添加了一个虚构的子目录，例如 `File.realdirpath("fake/nope.rb")`，那么该方法也会抛出错误。

方法 `File.identical?(file_one, file_two)` 接受两个不同的路径名或 I/O 对象，如果它们指向同一个文件，则返回 true。

### 时间

文件有许多与时间相关的统计信息。所有这些方法都可以作为类方法或实例方法使用：

*   `File.atime(file_name)`, `File#atime`：文件最后被访问的时间。
*   `File.birthtime(file_name)`, `File#birthtime`：文件被创建的时间。
*   `File.ctime(file_name)`, `File#ctime`：文件或目录最后被更改的时间（在 Windows 上返回创建时间）。
*   `File.mtime(file_name)`, `File#mtime`：文件最后被修改的时间。

类方法 `File.stat(file_name)` 或实例方法 `File#stat` 返回一个名为 `File::Stat` 的类的实例。`File::Stat` 实例也拥有所有这些时间属性的实例方法，以及其他几个属性，如 `size`。值得一提的是，`File::Stat` 基于文件的修改时间定义了 `<=>`，因此可以用于根据最近更改的时间对文件进行排序。

### 布尔值

`File` 类有许多布尔谓词方法。这些都是类方法：

*   `File.exist?(file_name)` 在文件名参数是或解析为底层文件系统中实际存在的路径时返回 true。
*   `File.directory?(file_name)` 在参数是或解析为目录的路径或指向目录的符号链接时返回 true。如果路径不是目录或不存在，则返回 false。
*   `File.file?(file_name)` 在参数是或解析为文件的路径或指向现有文件的符号链接时返回 true。如果路径不存在或不是文件，则返回 false。
*   `File.symlink?(file_name)` 在文件路径指向底层操作系统中现有的符号链接时返回 true。
*   `File.executable?(file_name)` 在有效用户有权限执行参数中指定的文件时返回 true。`File.executable_real?(file_name)` 相同，但针对真实用户。请注意，Windows 系统不使用权限来确定文件是否可执行。
*   类似地，`File.readable?(file_name)`, `File.readable_real?(file_name)`, `File.world_readable?(file_name)`, `File.writeable?(file_name)`, `File.writeable_real?(file_name)`, 和 `File.world_writable?(file_name)` 在文件存在且方法名描述的权限可用时都返回 true。方法 `File.owned?(file_name)` 在文件存在且由调用进程的用户 ID 拥有时返回 true。

文件的大小可通过类方法 `File.size` 和实例方法 `size` 获取。布尔类方法 `File.empty?`（别名为 `zero?`）在文件存在且大小为零时返回 true。

类方法 `File.fnmatch?(pattern, path, *flags)`（别名为 `fnmatch`）接受一个模式、一个路径和可选的标志。模式是使用我们在表 27 Glob 模式 中看到的规则的 glob 模式。路径是被匹配的文件名，可选的标志控制模式匹配，并在下表中列出。

* * *

表 30. 文件模式匹配标志

| `File::FNM_EXTGLOB` | 展开模式中的花括号。 |
| `File::FNM_NOESCAPE` | 反斜杠不会转义 glob 中的特殊字符，模式中的反斜杠必须与文件名中的反斜杠匹配。 |
| `File::FNM_PATHNAME` | 文件名中的正斜杠被视为路径分隔符，因此必须在模式中显式匹配。 |
| `File::FNM_DOTMATCH` | 如果未指定此选项，包含前导点的文件名必须通过模式中的显式点来匹配。前导点是文件名开头的点，或（如果指定了 `FNM_PATHNAME`）斜杠后的点。 |
| `File::FNM_CASEFOLD` | 文件名匹配不区分大小写。 |

* * *

## FileUtils

除了 `File` 中的功能外，Ruby 还有一个名为 `FileUtils` 的完整模块，它定义了许多模块级方法，这些方法基本上是操作系统功能或 `Dir` 和 `File` 功能的包装器。

要使用这些方法，你需要使用 `require "fileutils"`。这里的所有方法都定义为模块方法和实例方法，但你通常会将它们用作模块方法，例如 `FileUtils.mkdir`。




`FileUtils` 中接受路径的方法期望参数为字符串、具有 `to_path` 方法的对象，或具有 `to_str` 方法的对象。`FileUtils` 中被描述为递归工作的方法可以接受目录作为参数，并对目录中的所有文件进行操作。

让我们快速浏览一下 `FileUtils`。

### 通用参数

`FileUtils` 中的几个方法具有相同含义的参数。我们不在每个使用它们的方法中重复描述，而是在此统一定义。这些描述适用于任何具有匹配这些名称参数的方法：

*   `dereference_root`，如果为 `true`，则允许 `source` 参数是一个符号链接。
*   `force` 控制方法在必须覆盖现有文件系统行为时的行为。如果 `force` 为 `true`，则方法的更改会生效。如果 `force` 不为 `true`，则通常会引发异常。
*   `noop`，如果为 `true`，则导致方法实际上不执行任何操作，这在测试中很有用。例如，你可以使用 `verbose: true, noop: true` 进行测试，查看命令在做什么而不修改文件系统。
*   `preserve`，如果为 `true`，则在移动或更改文件时保留其时间戳。
*   `remove_destination`，如果为 `true`，则在执行移动或复制之前删除 `destination` 参数。
*   `secure` 用于文件删除，如果为 `true`，则通过确保在删除过程中权限不会更改来安全地删除文件（更多信息请参阅官方 Ruby 文档）。
*   `verbose`，如果为 `true`，则向标准输出输出更多信息。

### 目录管理

*   `FileUtils.mkdir(list, mode: nil, noop: nil, verbose: nil)` 为 `list` 中的每个路径创建一个新条目。如果 `mode` 不为 `nil`，则设置每个新目录的权限。如果需要创建多个子目录或目录已存在，则会引发错误。
*   `FileUtils.mkdir_p(list, mode: nil, noop: nil, verbose: nil)` 与前者相同，但如果列表中的元素需要创建多个子目录，它将创建所有子目录。它被别名为 `FileUtils.makedirs` 和 `FileUtils.mkpath`。
*   `FileUtils.remove_dir(path, force = false)` 递归删除 `path` 处的目录条目。
*   `FileUtils.rmdir(list, parents: nil, noop: nil, verbose: nil)` 删除 `list` 中的所有目录。如果 `parents` 为 `true`，则会删除因删除操作而变为空的父目录。

### 文件管理

*   `FileUtils.copy(source, destination, preserve: nil, noop: nil, verbose: nil)` 如果 `source` 和 `destination` 都是文件，则将 `source` 处的文件复制到 `destination`。如果 `source` 是文件而 `destination` 是目录，则将 `source` 复制到 `destination/source`。如果 `destination` 是目录，`source` 可以是文件列表，在这种情况下，所有文件都将复制到 `destination`。如果 `source` 是目录，则会抛出异常。别名为 `FileUtils.cp`。相关方法 `FileUtils.copy_file(source, destination, preserve = false, dereference = false)` 允许 `source` 在 `dereference` 为 `true` 时是一个符号链接。
*   `FileUtils.cp_r(source, destination, preserve: nil, noop: nil, verbose: nil, dereference_root: nil, remove_destination: nil)` 是 `copy` 的递归版本，意味着 `source` 可以是一个目录，在这种情况下，`source` 中的条目将被递归复制到 `destination`。`FileUtils.copy_entry(source, destination, preserve = false, dereference_root.= false, remove_destination = false)` 行为类似，但参数模式略有不同。`FileUtils.cp_lr` 行为类似，但使用 `FileUtils.link_entry` 创建 Unix 硬链接而不是副本。
*   `FileUtils.install(source, destination, mode: nil, owner: nil, group: nil, preserve: nil, noop: nil, verbose: nil)` 行为类似于 `copy`，但允许你设置目标文件的权限和所有权。如果目标已存在，它会覆盖目标。
*   `FileUtils.copy_stream(source, destination)` 将 `source` 流复制到 `destination`。
*   `FileUtils.mv(source, destination, force: nil, noop: nil, verbose: nil, secure: nil)` 如果两个路径都是文件，则将 `source` 路径处的文件移动到 `destination` 路径。如果 `destination` 是目录，`source` 是一个或多个路径，则它们都将移动到 `destination/source`。别名为 `FileUtils.move`。
*   `FileUtils.rm(list, force: nil, noop: nil, verbose: nil)` 删除 `list` 中的所有文件。别名为 `FileUtils.remove`。还有 `FileUtils.remove_file(path, force = false)` 和 `remove_entry_secure(path, force = false)`，当 `secure` 为 `true` 时，`mv` 会使用后者。`FileUtils.rm_f(list, noop: nil, verbose: nil)` 类似于 `rm`，但 `force: true`。
*   `FileUtils.rm_r(list, force: nil, noop: nil, verbose: nil, secure: nil)` 是 `rm` 的递归版本，意味着列表中的元素可以是目录。`FileUtils.rm_rf(list, noop: nil, verbose: nil)` 相同，但 `force: true`。
*   `FileUtils.touch(list, noop: nil, verbose: nil, mtime: nil, nocreate: nil)` 触及列表中的每个文件，更新其修改时间。如果 `mtime` 为 `nil`，则使用当前时间；否则，使用 `mtime` 的值。如果 `nocreate` 为 `true`，则当路径不存在时会引发异常。
*   `FileUtils.uptodate?(new, old)` 如果 `new` 处的元素比 `old` 中路径列表中的所有文件都新，则返回 `true`。

### 符号链接

*   `FileUtils.ln(source, destination, force: nil, noop: nil, verbose: nil)` 如果 `source` 和 `destination` 都是文件，则在 `destination` 处创建一个指向 `source` 的 Unix 硬链接。如果 `destination` 是目录，则在 `destination/source` 处创建链接。如果 `source` 是路径列表，则在 `destination` 中为所有路径创建链接。别名为 `FileUtils.link`。
*   `FileUtils.link_entry(source, destination, dereference_root = false, remove_destination = false)` 行为类似于 `FileUtils.ln`，但参数不同。
*   `FileUtils.ln_s(source, destination, force: nil, relative: false, target_directory: true, noop: nil, verbose: nil)` 创建一个 Unix 符号链接。与其他复制方法一样，如果 `source` 和 `destination` 都是文件，则在 `destination` 处创建指向 `source` 的链接。如果 `destination` 是目录，则在 `destination.source` 处创建链接；如果 `source` 是列表，则在 `destination` 内为所有条目创建链接。如果 `relative` 为 `true`，则链接相对于 `destination`。`target_directory` 参数似乎未使用。别名为 `FileUtils.symlink`。`FileUtils.ln_sf` 是相同的方法，但 `force: true`；`FileUtils.ln_sr` 是相同的方法，但 `relative: true`。

### 更改设置

*   `FileUtils.cd(dir, verbose: nil)` 将当前目录更改为 `dir`。别名为 `FileUtils.chdir`。
*   `FileUtils.chmod(permissions, list, noop: nil, verbose: nil)` 将所有路径的权限更改为新权限。`permissions` 是一个整数 Unix 权限数字或字符串 Unix 权限字符串，`list` 是一个或多个路径。方法 `FileUtils.chmod_R` 执行相同的操作，但递归工作，并有一个 `force:` 参数。
*   `FileUtils.chown(user, group, list, noop: nil, verbose: nil)` 将 `list` 中每个路径的所有者更改为给定的 `user` 和 `group`。如果 `user` 或 `group` 为 `nil`，则路径不会被更改。`FileUtils.chown_R` 是递归版本，也接受一个 `force:` 参数。

### 查询

*   `FileUtils.compare_file(a, b)` 如果 `a` 和 `b` 处的两个文件的内容相同，则返回 `true`。别名为 `FileUtils.identical?` 和 `FileUtils.cmp`。相关方法 `FileUtils.compare_streams(a, b)` 适用于流。
*   `FileUtils.pwd` 或 `FileUtils.getwd` 返回当前工作目录。

## IO

`IO` 类是 Ruby 中所有输入和输出的基础。I/O 流可以是双工的（即双向的），因此可能使用多个本机操作系统流。本节中的许多示例使用 `File` 类，它是 `IO` 的唯一标准子类。这两个类密切相关。

在本节中，`portname` 可以采用以下任何形式：




# I/O 流与文件描述符

普通字符串表示适用于底层操作系统的文件名。

以 `|` 开头的字符串表示子进程。`|` 之后的字符串剩余部分将作为进程被调用，并连接适当的输入/输出通道。

等于 `|-` 的字符串将创建另一个 Ruby 实例作为子进程。

`IO` 类使用了 Unix 的文件描述符（fd）抽象概念，fd 是表示已打开文件的小整数。按照惯例，标准输入的 fd 为 0，标准输出的 fd 为 1，标准错误的 fd 为 2。

Ruby 会在可能的情况下转换不同操作系统约定之间的路径名。例如，在 Windows（非 WSDL）上，文件名 `/gumby/ruby/test.rb` 将被打开为 `\gumby\ruby\test.rb`。在双引号 Ruby 字符串中指定 Windows 风格的文件名时，请记住转义反斜杠，如 `"c:\\gumby\\ruby\\test.rb"`。

请注意，我们这里的示例使用的是 Unix 风格的正斜杠；要获取特定平台的分隔符，请使用 `File::SEPARATOR`。

I/O 端口可以以多种不同模式之一打开，本节中将其显示为 `mode`。此模式字符串必须是表 28 模式值 中列出的值之一。模式还可以包含与端口关联数据的外部和内部编码信息。如果指定了外部编码，Ruby 会假设它从操作系统接收的数据使用该编码。如果未给出内部编码，从端口读取的字符串将具有此编码。如果给出了内部编码，数据将从外部编码转码为内部编码，字符串将具有该编码。输出时则相反。

## 创建、打开和关闭流

你可以使用 `new` 或 `open` 创建 I/O 流。与 `File` 对象不同，`IO.new(fd, mode="r", **opts)` 或 `IO.open(fd, mode="r", **opts)` 的第一个参数是整数文件描述符，而不是文件名。与 `File` 方法类似，第二个参数是模式字符串，定义在表 28 模式值 中，后跟表 29 文件和 I/O 打开选项 和表 22 encode 和 encode! 的选项 中定义的选项。与 `File` 类似，`open` 方法接受一个代码块，将新的 `IO` 对象传递给代码块，并在代码块持续期间打开流。`new` 方法要求你显式地使用 `close` 方法关闭流。

你可以使用 `File.sysopen(path, mode = "r", permissions = 0666)` 将文件名或路径转换为文件描述符，该方法接受一个文件名、一个可选的模式字符串和一个可选的 Unix 权限，然后打开文件并返回整数文件描述符。如果文件不存在，如果模式是用于写入，则会创建该文件；如果模式是用于读取，则会抛出错误。

方法 `IO.pipe(external_encoding = nil, internal_encoding = nil, **options) [ { |read_io, write_io} block]` 创建一对相互连接的管道端点，并将它们作为 `IO` 对象的两元素数组返回，如 `[read_io, write_io]`。`write_io` 端点会自动置于同步模式。它并非在所有平台上都可用。

管道的编码可以指定为字符串（`"external"` 或 `"external:internal"`）或两个参数，分别指定外部和内部编码名称（或编码对象）。如果同时存在外部和内部编码，关键字参数指定转换选项（参见表 22 encode 和 encode! 的选项）。

该方法接受一个可选的代码块，在这种情况下，两个 I/O 流会被打开并发送到代码块。然后在代码块结束时关闭这两个流，方法返回代码块的返回值。

`IO` 类还允许你通过方法 `IO.popen(environment = {}, command, mode = "r", **opts)` 运行任意命令行命令并管理 I/O，该方法有一个可选的代码块参数。

`popen` 方法将指定的命令字符串作为子进程运行。在该方法的非代码块版本中，子进程的标准输入和输出将连接到返回的 `IO` 对象。

参数 `command` 可以是字符串或字符串数组。在后一种情况下，数组用作新进程的 `argv` 参数，并且不会对字符串执行特殊的 shell 处理。此外，如果数组以哈希开头，它将用于在子进程中设置环境变量。如果它以哈希结尾，该哈希将用于设置子进程的执行选项。

更多选项请参见 `Kernel#spawn`。如果 `command` 是字符串，它将接受 shell 扩展。如果命令字符串以减号（`-`）开头且操作系统支持 `fork`，则会 fork 当前 Ruby 进程。新文件对象的默认模式是 `r`，但 `mode` 可以设置为表 28 模式值 中列出的任何模式。

如果提供了代码块，Ruby 将运行命令作为通过管道连接到 Ruby 的子进程。Ruby 端的管道将作为参数传递给代码块。在这种情况下，`popen` 返回代码块的值。

如果为仅包含 `"-"` 的命令提供了代码块，该代码块将在两个独立的进程中运行：一次在父进程中，一次在子进程中。父进程将管道对象作为参数传递给代码块，子进程版本的代码块将接收到 `nil`，并且子进程的标准输入和标准输出将通过管道连接到父进程。它并非在所有平台上都可用。以下是一个示例：

[ref_io/io_popen.rb](http://media.pragprog.com/titles/ruby5/code/ref_io/io_popen.rb)

```ruby
pipe = IO.popen("uname")
p(pipe.readlines)
puts "Parent is #{Process.pid}"
IO.popen("date") { |pipe| puts pipe.gets }
IO.popen("-") { |pipe| $stderr.puts("#{Process.pid} is here, pipe=#{pipe}") }
Process.waitall
```

*输出：*

```
["Darwin\n"]
Parent is 43752
Thu Nov 2 17:16:42 CDT 2023
43752 is here, pipe=#<IO:0x0000000100528f40>
43767 is here, pipe=
```

这是另一个将标准错误和标准输出合并到单个流中的示例（请注意，缓冲意味着错误输出会先于标准输出返回）：

[ref_io/io_popen_2.rb](http://media.pragprog.com/titles/ruby5/code/ref_io/io_popen_2.rb)

```ruby
pipe = IO.popen(["bc", {$stderr => $stdout}], "r+")
pipe.puts "1 + 3; bad_function()"
pipe.close_write
puts pipe.readlines
```

*输出：*

```
Runtime error: undefined function: bad_function()
Function: (main)

4
```

## 读写流

`IO` 类在类级别和实例级别都有读写方法。

### 类方法读写

你可以使用类方法 `IO.read(command_or_path, length = nil, offset = 0, **opts)` 读取整个 I/O 流。如果第一个参数是路径字符串，它会读取该路径的文件并以字符串形式返回整个文件。如果第一个参数以管道字符（`|`）开头，则该参数被解释为命令。在这种情况下，命令将在子进程中执行，命令发送到标准输出的任何内容都将作为单个字符串返回。如果设置了 `length` 参数，则仅从字符串开头读取该数量的字节，除非也设置了 `offset`，在这种情况下，读取从字符串中该偏移量处开始。关键字选项与 `File.open` 可用的文件打开和编码选项相同（参见打开文件）。



方法 `IO.binread` 接受相同的选项，但将结果视为使用 Ruby 的 ASCII-8BIT 二进制编码的二进制字符串。

方法 `IO.readlines(command_or_path, separator = $/, limit = nil, **opts)` 接受类似的参数，外加一个可选的行分隔符，并返回按行分割的字符串。默认的行分隔符是 `\n`——Ruby 的全局行分隔符。在此方法中，`limit` 参数是返回的最大行数。关键字选项与 `File.open` 中使用的相同。如果分隔符为 `nil`，则不执行分割。如果分隔符是空字符串，则分隔符是段落分隔符，即两个连续的行分隔符。

你可以使用 `IO.write` 从类方法写入，它有两种形式：`IO.write(path, data, offset = 0, **opts)` 和 `IO.write(command, data, **opts)`。与读取方法一样，命令以管道字符 (`|`) 开头。可选参数与 `File.new` 相同。

默认情况下，路径版本会用数据替换路径处文件的内容。如果 `offset` 参数不为零，则从开头偏移指定字节数开始写入数据，这会导致文件的后部分被覆盖。如果偏移量大于文件大小，则使用 Unicode 空字符作为填充。

命令版本在 shell 中执行命令，并将 `data` 参数写入标准输入。在这两种情况下，返回值都是数据字符串的字节长度。

`binwrite` 命令具有相同的参数，但使用 Ruby 的 ASCII-8BIT 编码以二进制模式打开流。

#### 实例方法读写

一旦你有了一个实例（通过使用 `IO.new` 或在 `IO.open` 的块参数内），你就可以对该实例进行读写。这些方法也适用于文件。

要从 I/O 流或文件读取，文件必须以读取模式打开（参见表 28，​*模式值*​）。

最通用的方法是 `IO#read(max_length = nil, out_string = nil)`。如果 `max_length` 参数为 `nil`，它会读取流中所有剩余数据。否则，你将获得流中的下一个 `max_length` 字节，并且流会记住下一次读取的位置。如果指定了 `out_string` 参数，则该变量也会被设置为与读取方法返回值相同的值。

以下读取方法只返回流中下一个可用的内容。如果流已结束，这些方法都会引发 `EOFError`：

*   `IO#readbyte` 返回流中下一个字节的整数。`IO#getbyte` 方法类似，但在流结束时返回 `nil` 而不是引发错误。

*   `IO#readchar` 以单字符字符串的形式返回文本流中的下一个字符。`IO#getc` 方法类似，但在流结束时返回 `nil` 而不是引发错误。

*   `IO#readline(separator = $/, limit = 1, chomp: false)`，别名为 `IO#gets`，返回下一行。如果指定了 `separator`，则使用该值作为分隔符（包括特殊值 `nil` 和空字符串）。如果指定了 `limit`，则该数字是行中返回的最大字节数（不是行数），如果 `chomp` 为 `true`，则从返回值中移除行分隔符。`IO#readlines` 使用相同的参数返回流中所有剩余行的数组。

*   `IO#readpartial(max_length, out_string = nil)` 返回下一个 `max_length` 字节，既作为返回值，也作为传入的 `out_string` 变量的值。如果未指定 `out_string`，编码为二进制 ASCII-8BIT，如果指定了，则为 `out_string` 的编码。此方法仅在流当前为空但未到达流末尾时阻塞。相关方法 `IO#read_nonblock` 接受相同的选项，但为非阻塞。

*   `IO#pread(max_length, offset = 0, out_string = nil)` 的行为类似于 `IO#readpartial`，但不会移动流的读取位置。它从字符串的 `offset` 位置开始读取 `max_length` 字节。此方法是线程安全的，因为它不会改变流的读取位置。写入以写入模式打开的流的主要实例方法是 `IO#write(*objects)`，它接受一个项目数组，然后通过 `to_s` 方法将它们转换为字符串并逐个写入流。

如果你只想写入单个字符串，可以使用推入运算符 `<<`，如 `stream << "write this!"`。这也会使用 `to_s` 转换参数。

相关方法 `IO#print(*objects)` 也将每个对象写入字符串，但使用全局字段分隔符分隔对象，该分隔符位于全局变量 `$,` 或 `$OUTPUT_FIELD_SEPARATOR` 中。在最后一个对象之后，该方法添加全局记录分隔符的值，即全局变量 `$/` 或 `$OUTPUT_RECORD_SEPARATOR`。如果没有参数，它会写入全局变量 `$_` 的值，即最后赋值的变量，如下例所示：

```ruby
File.open("foo.txt", "w+") do |f|
  gets
  f.print
end
```

当你完成对实例的读写时，调用 `close` 来关闭流。如果你一直在写入文件，关闭文件可能需要刷新操作系统的 I/O 缓冲区并通过流发送任何剩余数据。

`IO` 类还有一个 `printf` 方法，其行为与 `Kernel#printf` 方法相同。

### 迭代

I/O 流实现了 `each` 并导入了 `Enumerable`。`each` 方法一次读取一行，并将其传递给块参数。如果没有传递参数，则行由全局行分隔符 `$/` 分隔，通常是 `\n`。`each` 方法接受的参数类似于其他基于行的方法。你可以传递一个分隔符作为参数来代替 `$/`。整数参数限制每行返回的字节数，关键字参数 `chomp:` 如果为 `true` 则移除行分隔符。此方法别名为 `each_line`。

你可以从类方法 `IO.foreach(command, separator = $/, limit = nil, **options) [{ |line| block}]` 获得类似的行为，它接受一个初始字符串参数，该参数可以是路径名或以管道字符开头的命令。其余参数与 `IO#each` 相同。如果使用路径调用类方法，它会从该路径读取并将每一行依次发送给块参数。如果使用命令调用，它会执行该命令并将结果输出的每一行传递给块。

你可以使用实例方法 `File#each_byte [{byte}]`、`File#each_char [{char}]` 和 `File#each_codepoint [{codepoint}]` 在不同级别上迭代流，所有这些方法都一次将一个元素传递给它们关联的块。

### 外部文件编码

在程序中处理编码固然很好，但在大多数代码中，我们希望从外部文件读取数据并向外部文件写入数据。而且这些数据通常采用特定的编码。

Ruby 的 I/O 对象支持数据的编码和转码。这是什么意思？

每个 I/O 对象都有一个关联的外部编码。这是从外部世界读取或写入外部世界的数据的编码。通过一点魔法，我们将在 ​*默认外部编码*​ 中描述，所有 Ruby 程序都运行在默认外部编码的概念上。这是 I/O 对象将使用的外部编码，除非你在创建对象时覆盖它（例如，通过打开文件）。

现在，你的程序可能希望在内部使用不同的编码操作。例如，我的一些文件可能使用 ISO-8859-1 编码，但我们希望我们的 Ruby 程序在内部使用 UTF-8。Ruby I/O 对象通过具有可选的关联内部编码来管理这一点。如果设置了内部编码，那么在读取操作时，输入将从外部编码转码为内部编码，在写入操作时，输出将从内部编码转码为外部编码。



让我们从简单的情况开始。在我们的 MacOS 系统上，默认的外部编码是 UTF-8。如果我们不覆盖它，我们所有的文件 I/O 操作也将使用 UTF-8。我们可以使用 `external_encoding` 方法查询 I/O 对象的外部编码：

[ref_io/encoding_simple.rb](http://media.pragprog.com/titles/ruby5/code/ref_io/encoding_simple.rb)

```ruby
f = File.open("/etc/passwd")
puts "File encoding is #{f.external_encoding}"
line = f.gets
puts "Data encoding is #{line.encoding}"
```

*输出：*

```
File encoding is UTF-8
Data encoding is UTF-8
```

请注意，即使数据（大概）只包含 7 位 ASCII 字符，它也被标记为 UTF-8 编码。只有 Ruby 源文件中的字面量才有“如果包含 8 位数据则更改编码”的规则。

你可以在打开 I/O 对象时强制指定其关联的外部编码——只需在模式字符串中添加编码名称，并在前面加上冒号即可。请注意，这并不会改变读取的数据；它只是用你指定的编码来标记数据：

[ref_io/encoding_external.rb](http://media.pragprog.com/titles/ruby5/code/ref_io/encoding_external.rb)

```ruby
f = File.open("/etc/passwd", "r:ascii")
puts "File encoding is #{f.external_encoding}"
line = f.gets
puts "Data encoding is #{line.encoding}"
```

*输出：*

```
File encoding is US-ASCII
Data encoding is US-ASCII
```

你可以通过在模式字符串中放入两个编码名称（同样，每个前面加一个冒号）来强制 Ruby 转码——即更改其读写数据的编码。例如，文件 `iso-8859-1.txt` 包含以 ISO-8859-1 编码的单词 `olé`，因此重音 e 字符（`é`）由单个字节 `\xe9` 编码。我可以使用 `od` 命令行工具以十六进制查看此文件的内容。（Windows 用户可以使用调试器中的 `d` 命令执行相同操作。）

```
0000000 6f 6c e9 0a
0000004
```

如果我们尝试使用默认的外部编码 UTF-8 来读取它，我们会遇到问题：

[ref_io/encoding_transcode_problem.rb](http://media.pragprog.com/titles/ruby5/code/ref_io/encoding_transcode_problem.rb)

```ruby
f = File.open("#{__dir__}/iso-8859-1.txt")
puts f.external_encoding.name
line = f.gets
puts line.encoding
puts line
```

*输出：*

```
UTF-8
UTF-8
ol?
```

问题在于，重音 e 的二进制序列在 ISO-8859-1 和 UTF-8 中并不相同。Ruby 只是假设文件包含 UTF-8 字符，并相应地标记了它读取的字符串。

我们可以告诉程序该文件包含 ISO-8859-1：

[ref_io/encoding_transcode_problem_2.rb](http://media.pragprog.com/titles/ruby5/code/ref_io/encoding_transcode_problem_2.rb)

```ruby
f = File.open("#{__dir__}/iso-8859-1.txt", "r:iso-8859-1")
puts f.external_encoding.name
line = f.gets
puts line.encoding
puts line
```

*输出：*

```
ISO-8859-1
ISO-8859-1
ol?
```

这对我们帮助不大。字符串现在被标记了正确的编码，但我们的操作系统仍然期望 UTF-8 输出。

解决方案是在输入时将 ISO-8859-1 映射到 UTF-8：

[ref_io/encoding_transcode.rb](http://media.pragprog.com/titles/ruby5/code/ref_io/encoding_transcode.rb)

```ruby
f = File.open("#{__dir__}/iso-8859-1.txt", "r:iso-8859-1:utf-8")
puts f.external_encoding.name
line = f.gets
puts line.encoding
puts line
```

*输出：*

```
ISO-8859-1
UTF-8
olé
```

如果你在打开 I/O 对象时指定了两个编码名称，第一个是外部编码，第二个是内部编码。数据在读取时从前者转码为后者，在写入时则相反。

### 二进制文件

如果你想在 Ruby 中打开包含二进制数据的文件，现在必须指定二进制标志，这将自动选择 8 位干净的 `ASCII-8BIT` 编码。为了明确起见，你可以使用 `"binary"` 作为编码的别名：

[ref_io/encoding_binary.rb](http://media.pragprog.com/titles/ruby5/code/ref_io/encoding_binary.rb)

```ruby
f = File.open("#{__dir__}/iso-8859-1.txt", "rb")
puts "Implicit encoding is #{f.external_encoding.name}"
f = File.open("#{__dir__}/iso-8859-1.txt", "rb:binary")
puts "Explicit encoding is #{f.external_encoding.name}"
line = f.gets
puts "String encoding is #{line.encoding.name}"
```

*输出：*

```
Implicit encoding is ASCII-8BIT
Explicit encoding is ASCII-8BIT
String encoding is ASCII-8BIT
```

### 默认外部编码

如果你查看计算机上的文本文件，很可能它们都使用相同的编码，可能是 UTF-8。但无论你使用什么编码，你很可能在大部分工作中都会坚持使用它。事实上，你可能并没有多想。

在类 Unix 系统（包括 MacOS）上，你可能会发现设置了 `LANG` 环境变量。如今 MacOS 默认值为 `en_US.UTF-8`，这表示我们使用美国地区的英语，默认字符集是 UTF-8。启动时，Ruby 会查找此环境变量，如果存在，则从该值的最后一部分设置默认外部编码。

相反，如果我们身处日本，并且 `LANG` 变量设置为 `ja_JP.sjis`，则编码将设置为 Shift JIS。我们可以通过查询 `Encoding` 类来查看默认外部编码。同时，我们将尝试 `LANG` 环境变量的不同值：

```bash
$ echo $LANG
en_US.UTF-8
$ ruby -e 'p Encoding.default_external.name'
"UTF-8"
$ LANG=ja_JP.sjis ruby -e 'p Encoding.default_external.name'
"Windows-31J"
$ LANG= ruby -e 'p Encoding.default_external.name'
"US-ASCII"
```

从环境设置的编码不会影响 Ruby 用于源文件的编码——它只影响程序读写数据的编码。

最后，你可以使用 `-E` 命令行选项（或长格式 `--encoding`）来设置 I/O 对象的默认外部编码，如下列命令所示：

```bash
$ ruby -E utf-8 -e 'p Encoding.default_external.name'
"UTF-8"
$ ruby -E sjis -e 'p Encoding.default_external.name'
"Windows-31J"
$ ruby -E sjis:iso-8859-1 -e 'p Encoding.default_internal.name'
"ISO-8859-1"
```

### 编码兼容性

在 Ruby 执行涉及字符串或正则表达式的操作之前，它首先必须检查该操作是否有意义。例如，在两个具有不同编码的字符串之间执行相等性测试是有效的，但将一个字符串追加到另一个字符串则无效。此检查的基本步骤如下：

1.  如果两个对象具有相同的编码，则操作有效。
2.  如果两个对象都只包含 7 位字符，则无论编码如何，都允许执行该操作。
3.  如果两个对象中的编码是兼容的（我们接下来将讨论），则允许执行该操作。
4.  否则，将引发异常。



假设你有一组包含标记的文本文件。在某些文件中，作者使用了序列 `&hellip;` 来表示省略号。在其他使用 UTF-8 编码的文件中，作者使用了实际的省略号字符（`\u2026`）。我们希望将这两种形式都转换为三个句点。

我们可以从一个简单的解决方案开始：

```ruby
while (line = gets)
  result = line.gsub(/&hellip;/, "...")
    .gsub(/\u2026/, "...") # unicode ellipsis
  puts result
end
```

在我的环境中，文件内容默认被假定为 UTF-8。向我们的代码提供 ASCII 文件和 UTF 编码的文件，它都能正常工作。但是，当我们向它提供一个包含 ISO-8859-1 字符的文件时会发生什么？

```
dots.rb:4:in `gsub': broken UTF-8 string (ArgumentError)
```

Ruby 尝试将输入文本（ISO-8859-1 编码）解释为 UTF-8。由于文件中的字节序列不是有效的 UTF，因此失败了。

这个问题有三种解决方案。第一种是说，在没有某种区分方式的情况下，将 ISO-8859 和 UTF-8 编码的文件都提供给同一个程序是没有意义的。这完全正确。这种方法意味着我们需要一些命令行选项、大量使用 `force_encoding`，以及根据每个文件的编码将模式匹配委托给不同模式集的代码。

第二种方法是简单地将数据和程序都视为 `ASCII-8BIT`，并基于底层字节执行所有比较。这并不可靠，但在某些情况下可能有效。

第三种解决方案是选择一个主编码，并在进行匹配之前将字符串转码到该编码。Ruby 通过 `default_internal` 编码机制对此提供了内置支持。

### 默认内部编码

默认情况下，Ruby 在读写数据时不执行自动转码。但有两个命令行选项允许你更改此行为。

我们已经见过 `-E` 选项，它设置应用于外部文件内容的默认编码。当你指定 `-E xxx` 时，默认外部编码被设置为 `xxx`。但 `-E` 接受第二个选项。就像你可以为 `open` 指定外部和内部编码一样，你也可以使用选项 `-E external:internal` 设置默认内部编码。

因此，如果你的所有文件都是用 ISO-8859-1 编码编写的，但你希望你的程序像处理 UTF-8 一样处理它们的内容，你可以使用：

```bash
$ ruby -E iso-8859-1:utf-8
```

你可以通过省略外部选项但保留冒号来仅指定内部编码：

```bash
$ ruby -E :utf-8
```

因为 UTF-8 可能是可用的转码目标中最好的，所以 Ruby 有 `-U` 命令行选项，它将内部编码设置为 UTF-8。

你可以在代码中使用 `default_internal` 方法查询默认内部编码。如果未设置默认内部编码，此方法返回 `nil`。

在结束本节之前，最后一点说明：如果你比较两个具有不同编码的字符串，Ruby 不会规范化它们。因此，标记为 UTF-8 编码的 `"é"` 不会与标记为 ISO-8859-1 的 `"é"` 比较相等，因为底层字节不同。

## JSON

JSON^([[52]](#f_0231.xhtml_FOOTNOTE-52)) 是一种与语言无关的数据交换格式，基于键/值对（Ruby 中的哈希）和值序列（Ruby 中的数组）。JSON 经常用于在浏览器中运行的 JavaScript 和基于服务器的应用程序之间交换数据。JSON 不是一种通用的对象编组格式。

Ruby 通过 `require "json"` 提供 JSON 方法。

### 解析 JSON

解析 JSON 的通用 Ruby 方法是 `JSON.parse(source, options = {})`。`source` 是一个 JSON 字符串。输出是一个 Ruby 对象。如果 JSON 是一个对象，你会得到一个 Ruby 哈希。如果 JSON 字符串是一个数组，你会得到一个 Ruby 数组。如果 JSON 是一个标量，你会得到一个匹配类型的 Ruby 对象，这对于子对象也是递归成立的。常用选项 `symbolize_names: true` 确保返回的哈希中的键是符号而不是字符串；其他选项不太常用。

如果你有一个文件名，那么 `JSON.load_file(path, options={})` 是 `JSON.parse(File.read(path), options)` 的快捷方式。更一般地说，如果你有一个文件或其他 JSON 源而不是 JSON 数据，你可以使用 `JSON.load(source, proc = nil, options = {})` 来节省一步。基于 `source` 参数的值被传递给 `parse`。如果 `source` 响应 `to_str`，则解析该值。如果 `source` 响应 `to_io`，则解析 `source.to_io.read`。如果 `source` 响应 `open`——意味着文件或 URI——则解析 `source.read`。

### 生成 JSON

如果你有一个 Ruby 对象并想将其转换为 JSON，你可以使用默认的 Ruby 库。我们注意到这里有许多第三方替代方案，可能为你提供更大的灵活性或更简单的 API。

方法 `JSON.generate(object, options = nil)` 将对象转换为 JSON。相关方法 `fast_generate` 执行相同的操作，但不检查循环引用。方法 `pretty_generate` 返回一个格式化为更易于人类阅读的字符串。Ruby 中的大多数对象都有一个 `to_json` 方法，执行相同的操作。

在所有这些情况下，生成的 JSON 字符串取决于对象：

*   如果对象是 Hash，它会创建一个 JSON 对象，递归地为所有键和值生成 JSON。

*   如果对象是数组，它会创建一个 JSON 数组，同样递归地为所有值生成 JSON。

*   Ruby 字符串被转换为 JSON 字符串。

*   整数或浮点数结果为表示该数字的字符串。

*   布尔值或 nil 结果为相应的 JSON 标记：`true`、`false` 或 `null`。

*   任何其他对象都可以通过定义 `to_json` 方法来拥有自定义表示。

请注意，Ruby 中的许多类都有必须显式要求的 JSON 扩展。文件模式是 `json/add/bigdecimal`，可用的扩展用于 "bigdecimal"、"complex"、"date"、"date_time"、"exception"、"ostruct"、"range"、"rational"、"regexp"、"set"、"struct"、"symbol" 和 "time"。

此示例将 JSON 数据写入文件：

[ref_io/write_json.rb](http://media.pragprog.com/titles/ruby5/code/ref_io/write_json.rb)

```ruby
require "json"
data = {name: "dave", address: %w[tx usa], age: 17}
serialized = data.to_json
serialized # => {"name":"dave","address":["tx","usa"],"age":17}
File.open("data.json", "w") { |f| f.puts serialized }
```

此示例从文件中读取序列化数据并重新构建它：

[ref_io/read_json.rb](http://media.pragprog.com/titles/ruby5/code/ref_io/read_json.rb)

```ruby
require "json"
data = JSON.load_file("data.json")
data # => {"name"=>"dave", "address"=>["tx", "usa"], "age"=>17}
```

## Pathname

`Pathname` 表示文件的绝对或相对名称。它有两个不同的用途。首先，它允许操作文件路径的各个部分（提取组件、构建新路径等）。其次，它充当 `Dir` 和 `File` 类以及 `FileTest` 模块中某些方法的门面，将调用转发给 `Pathname` 对象指定的文件。

`Pathname` 类是 Ruby 标准库的一部分，这意味着它随 Ruby 一起提供，但仅对使用 `require "pathname"` 显式要求它的代码可用。

你使用 `Pathname.new(path)` 创建一个路径名，它接受一个字符串参数。方法 `Pathname.pwd` 以路径形式返回当前工作目录，方法 `Pathname.glob` 本质上是 `Dir.glob` 的包装器。



`Pathname` 实例在一定程度上可以像字符串、文件、I/O 流或目录一样被处理。你可以使用 `+` 运算符向路径名追加内容（右侧参数在相加前会被转换为 `Pathname`）。该加法运算符还有一个别名 `/`，这看起来可能有些奇怪，但它允许你编写类似这样的代码（看起来有点像文件操作）：

[ref_io/pathname_concat.rb](http://media.pragprog.com/titles/ruby5/code/ref_io/pathname_concat.rb)

```ruby
require "pathname"

dir_name = Pathname.new("/usr/bin")
dir_name / "ruby" # => #<Pathname:/usr/bin/ruby>
```

`Pathname` 中的大多数方法只是对 `File`、`Dir` 或 `IO` 的封装。（完整的列表请查阅 Ruby 文档。）以下是一些示例：

[ref_io/pathname_1.rb](http://media.pragprog.com/titles/ruby5/code/ref_io/pathname_1.rb)

```ruby
require "pathname"

p1 = Pathname.new("/usr/bin")
p2 = Pathname.new("ruby")
p3 = p1 + p2
p4 = p2 + p1
p3.parent # => #<Pathname:/usr/bin>
p3.parent.parent # => #<Pathname:/usr>
p1.absolute? # => true
p2.absolute? # => false
p3.split # => [#<Pathname:/usr/bin>, #<Pathname:ruby>]
```

[ref_io/pathname_2.rb](http://media.pragprog.com/titles/ruby5/code/ref_io/pathname_2.rb)

```ruby
require "pathname"

p5 = Pathname.new("testdir")
puts p5.realpath
puts p5.children
```

*输出：*

```
/Users/noel/projects/pragmatic/ruby5/Book/testdir
testdir/pickaxe.rb
testdir/config.json
```

[ref_io/pathname_3.rb](http://media.pragprog.com/titles/ruby5/code/ref_io/pathname_3.rb)

```ruby
require "pathname"

p1 = Pathname.new("/usr/bin/ruby")
p1.file? # => true
p1.directory? # => false
p1.executable? # => true
p1.size # => 167952

p2 = Pathname.new("testfile") # => #<Pathname:testfile>

p2.read # => "This is line one\nThis is line two\nThis is
# .. line three\nAnd so on...\n"
p2.readlines # => ["This is line one\n", "This is line two\n",
# .. "This is line three\n", "And so on...\n"]
```

## StringIO

在某些方面，字符串和文件内容之间的区别是人为的：文件内容本质上是一个恰好存储在磁盘上而非内存中的字符串。`StringIO` 类（通过 `require "stringio"` 引入）旨在统一这两个概念，使字符串表现得像已打开的 `IO` 对象。一旦字符串被包装在 `StringIO` 对象中，就可以像读写已打开的文件一样对其进行读写。这可以使单元测试变得容易得多。

`StringIO` 类并非 `IO` 的子类，它只是实现了许多相同的读写方法。使用 `StringIO` 可以将字符串传递给原本为处理文件而编写的类和方法。`StringIO` 对象的编码来自你传入的字符串——如果没有传入字符串，则使用默认的外部编码。

你可以使用 `StringIO.new(string = "", mode = "r+")` 方法或 `StringIO.open(string = "", mode = "r+")` 方法来创建 `StringIO`。在这两种情况下，字符串参数都是 `StringIO` 的初始值，模式仍然控制着你是否可以读取或写入该值，其方式与文件相同（参见表 28，​*模式值*​）。`open` 方法接受一个代码块，并将新的 `StringIO` 传递给该代码块。`new` 方法返回新的 `StringIO`。然后你可以在新对象上执行大多数文件或 I/O 处理。以下是一个示例：

[ref_io/string_io.rb](http://media.pragprog.com/titles/ruby5/code/ref_io/string_io.rb)

```ruby
require "stringio"

sio = StringIO.new("time flies like an arrow")
sio.read(5) # => "time "
sio.read(5) # => "flies"
sio.pos = 19
sio.read(5) # => "arrow"
sio.rewind # => 0
sio.write("fruit") # => 5
sio.pos = 16
sio.write("a banana") # => 8
sio.rewind # => 0
sio.read # => "fruitflies like a banana"
```

这是一个使用 `StringIO` 测试 CSV 处理的示例：

[ref_io/string_io_test.rb](http://media.pragprog.com/titles/ruby5/code/ref_io/string_io_test.rb)

```ruby
require "stringio"
require "csv"
require "minitest/autorun"

class TestCSV < Minitest::Test
  def test_simple
    StringIO.open do |op|
      CSV(op) do |csv|
        csv << [1, "line 1", 27]
        csv << [2, nil, 123]
      end
      assert_equal("1,line 1,27\n2,,123\n", op.string)
    end
  end
end
```

*输出：*

```
Run options: --seed 40457
# Running:
.
Finished in 0.000287s, 3484.3209 runs/s, 3484.3209 assertions/s.
1 runs, 1 assertions, 0 failures, 0 errors, 0 skips
```

## Tempfile

`Tempfile` 类创建受管理的临时文件。虽然它们的行为与其他任何 `IO` 对象相同，但临时文件会在 Ruby 程序终止时自动删除。一旦创建了 `Tempfile` 对象，底层文件可能会被连续打开和关闭多次。

`Tempfile` 并不直接继承自 `IO`。相反，它将调用委托给一个 `File` 对象。从程序员的角度来看，除了不寻常的 `new`、`open` 和 `close` 语义外，`Tempfile` 对象的行为就像一个 `IO` 对象。

如果你在创建临时文件时没有指定存放目录，`Dir.tmpdir` 位置将用于查找一个依赖于系统的路径。以下是一个示例：

[ref_io/tempfile.rb](http://media.pragprog.com/titles/ruby5/code/ref_io/tempfile.rb)

```ruby
require "tempfile"

tf = Tempfile.new("afile")
tf.path # => "/var/folders/lw/ybl1dt397hn5t38r2f70_bv00000gn/T/afile20231102-4
# .. 3981-pxovuj"
tf.puts("Cosi Fan Tutte")
tf.close
tf.open
tf.gets # => "Cosi Fan Tutte\n"
tf.close(true)
tf.unlink # => nil
```

如果你创建了一个 `Tempfile`，它会在应用程序结束时被删除。但显式地使用 `close` 关闭它并使用 `unlink` 删除它是很有用的，特别是当你创建大量 `Tempfile` 对象时，以避免占用额外的空间。

`Tempfile.create` 方法接受一个代码块，将临时文件传递给该代码块，并在代码块结束时关闭并删除该文件。

[ref_io/tempfile_block.rb](http://media.pragprog.com/titles/ruby5/code/ref_io/tempfile_block.rb)

```ruby
require "tempfile"

Tempfile.create("afile") do |tf|
  tf.path
  tf.puts("Cosi Fan Tutte")
  tf.gets
end
```

## URI

`URI` 封装了统一资源标识符（URI）的概念，这是一种指定某种（可能是网络）资源的方式。URI 是 URL 的超集。URL（例如网页地址）允许通过位置指定地址，而 URI 也允许通过名称指定。`URI` 类可通过 `require "uri"` 使用。

`URI` 类可用于执行以下操作：

*   将 URI 解析为组成部分。

*   打开一个指向 URI 所指网络位置的流。

*   管理字符串的编码和解码，使其在 URL 中安全使用。



URI 由一个方案（如 `http`、`mailto`、`ftp` 等）组成，后跟用于标识该方案内资源的结构化数据。

解析通过方法 `URI.parse(string)` 管理，该方法接受一个字符串 URI 并返回一个特定于该方案的 URI 子类的解析对象。该库明确支持 `file`、`ftp`、`http`、`https`、`ldap`、`mailto`、`ws` 和 `wss` 方案；其他方案将被视为通用 URI。

`Net::HTTP` 类接受 URI 对象，用于需要 URL 参数的地方。

[ref_io/uri.rb](http://media.pragprog.com/titles/ruby5/code/ref_io/uri.rb)

```ruby
require "uri"

uri = URI.parse("http://pragprog.com:1234/mypage.cgi?q=ruby")
uri.class # => URI::HTTP
uri.scheme # => "http"
uri.host # => "pragprog.com"
uri.port # => 1234
uri.path # => "/mypage.cgi"
uri.query # => "q=ruby"

uri = URI.parse("mailto:ruby@pragprog.com?Subject=help&body=info")
uri.class # => URI::MailTo
uri.scheme # => "mailto"
uri.to # => "ruby@pragprog.com"
uri.headers # => [["Subject", "help"], ["body", "info"]]

uri = URI.parse("ftp://dave@anon.com:/pub/ruby;type=i")
uri.class # => URI::FTP
uri.scheme # => "ftp"
uri.host # => "anon.com"
uri.port # => 21
uri.path # => "pub/ruby"
uri.typecode # => "i"
```

该模块还提供了用于转义和反转义 URI 的便捷方法。

方法 `URI.open(uri, *args, &block)` 打开一个通用 URI。第一个参数要么是一个响应 `open` 的对象，要么是一个可以被 `URI.parse` 解析并转换为响应 `open` 的对象的字符串——所有 URI 子类都如此。该对象会收到一个 `open` 消息，并附带任何剩余的参数。生成的 I/O 流会传递给代码块，并可以像任何 I/O 流一样处理。流在代码块结束时关闭。

该模块还提供了用于转义和反转义 URI 的便捷方法。有三对方法，它们是相似的。`URI.encode_www_form_component(string, encoding = nil)` 和 `URI.decode_www_form_component(string, encoding = nil)` 将字符串转换为 URL 格式。范围 "a".."z"、"A".."Z"、"0".."9" 内的字符以及字符 "*"、"."、"-" 和 "_" 会原样保留。空格被转换为 `+`。所有其他字符被转换为 "%" 后跟字符序数值的十六进制数格式。除非指定编码，否则结果字符串采用 UTF-8 编码。`decode_www_form_component` 执行相反操作：它接受一个编码字符串，将空格还原，并将 "%" 转换回常规字符。

`URI.encode_uri_component(string, encoding = nil)` 和 `URI.decode_uri_component(string, encoding = nil)` 这对方法完全相同，只是空格被转换为 "%20"。

方法 `URI.encode_www_form(enumerable, encoding = nil)` 将项目列表转换为可在查询字符串中用作 HTTP 表单数据的格式。通常情况下，可枚举对象是一个哈希，每个元素被转换为字符串 `key=value`。如果值是一个包含多个元素的数组，则每个元素会单独与键匹配。各个元素用与号 (`&`) 连接。以下是一个示例：

[ref_io/uri_encode_1.rb](http://media.pragprog.com/titles/ruby5/code/ref_io/uri_encode_1.rb)

```ruby
require "uri"
URI.encode_www_form({first: "not", homes: ["earth", "other earth"]}) # => "first=not&homes=earth&homes=other+earth"
```

或者，参数的每个元素可以是一个两元素数组 `[name, value]`，该元素会被转换为字符串 `name=value`：

[ref_io/uri_encode_2.rb](http://media.pragprog.com/titles/ruby5/code/ref_io/uri_encode_2.rb)

```ruby
require "uri"
URI.encode_www_form([%w[first jennifer], %w[last weaver]]) # => "first=jennifer&last=weaver"
```

如果单个元素是一个单元素数组或只是一个单元素，则直接使用该名称：

[ref_io/uri_encode_3.rb](http://media.pragprog.com/titles/ruby5/code/ref_io/uri_encode_3.rb)

```ruby
require "uri"
URI.encode_www_form([%w[first jennifer], ["admin"]]) # => "first=jennifer&admin"
```

关联方法 `URI.decode_www_form(string, encoding = UTF-8, separator: "&", use__charset_: false, isindex: false)` 接受一个字符串并将其转换回键/值对集合：

[ref_io/uri_decode.rb](http://media.pragprog.com/titles/ruby5/code/ref_io/uri_decode.rb)

```ruby
require "uri"
URI.decode_www_form("first=not&homes=earth&homes=other+earth") # => [["first", "not"], ["homes", "earth"], ["homes", "other earth"]]
```

`CGI` 模块提供了类似的编码和解码功能。`CGI.escape(string)` 和 `CGI.escapeURIComponent(sting)` 使用与 `URI.encode_www_form_component` 和 `URI.encode_uri_component` 相同的规则对任意字符串进行编码，而 `CGI.escapeHTML(string)` 转义特殊的 HTML 字符 `&`、`<` 和 `>`。这些编码可以通过 `CGI.unescape`、`CGI.unescapeURIComponent` 和 `CGI.unescapeHTML` 进行反转。

## YAML

YAML 库通过 `require "yaml"` 引入，用于将 Ruby 对象树序列化和反序列化为外部可读的纯文本格式。YAML 可用作可移植的对象编组方案，允许在独立的 Ruby 进程之间以纯文本形式传递对象。在某些情况下，对象也可以在 Ruby 程序和其他支持 YAML 的语言程序之间交换。

Ruby 中的 YAML 模块是 Psych 的别名，Psych 是正在使用的 YAML 解析器的名称。我们提到这一点是因为搜索 Psych 而不是 YAML 可能更容易找到进一步的文档。

### 写入 YAML

YAML 可用于将对象树存储在字符串中。API 调用是 `YAML.dump(object, io = nil, options = {})`。`object` 是要转换为 YAML 的对象。`io` 参数是一个可选的 IO 参数，可能是 `File` 或 `StringIO`。`options` 参数是一个哈希，包含以下键：

*   `:cannonical`，默认 `false`。如果为 true，则打印更详细和正式的 YAML 结构。

*   `:header`，默认 `false`。如果为 true，则在文档顶部添加 `%YAML <version>`。

*   `:indentation`，默认 `2`。用于行缩进的空格数。只能使用 0 到 9 之间的值。

*   `:line_width`，默认 `0`。最大行宽。如果超过，库将拆分行。默认值 0 相当于 80。

如果未提供 `io` 参数，则生成的 YAML 作为字符串返回。如果提供了 `io` 参数，则返回 IO 对象。此代码使用 `io` 形式将 YAML 直接写入打开的文件。

[ref_io/yaml_store.rb](http://media.pragprog.com/titles/ruby5/code/ref_io/yaml_store.rb)

```ruby
require "yaml"
tree = {
  name: "ruby",
  uses: %w[scripting web testing etc]
}

File.open("tree.yml", "w") { |f| YAML.dump(tree, f) }
```

`Object` 类定义了 `Object#to_yaml(options = {})`，这是 `YAML.dump(self, options)` 的快捷方式。

类似的方法 `YAML.safe_dump(object, io = nil, options = {})` 行为几乎相同，但限制了可以转储的类集。



默认情况下，安全类集合包括：`Array`、`Integer`、`FalseClass`、`Float`、`Hash`、`NilClass`、`String` 和 `TrueClass`。你可以通过 `permitted_classes:` 选项将其他类添加到安全列表中。该列表中的任何类都将被添加到安全类列表中，例如 `permitted_classes: [Symbol, Time]`。如果要转储的数据包含不在安全列表中的类实例，则会抛出 `Psych::DisallowedClass` 异常。

### 读取 YAML

`YAML` 模块提供了从字符串或文件读取的方法，以及安全和不安全的读取方式。

加载涉及两个步骤：解析 YAML 文件，然后将 YAML 数据结构转换为 Ruby 对象。最通用的方法是 `load`，它有一个包含关键字选项的长方法签名：`YAML.load(yaml, permitted_classes: [Symbol], permitted_symbols: [], aliases: false, filename: false, fallback: nil, symbolize_names: false, freeze: false, strict_integer: false)`。返回值是从 YAML 数据加载的 Ruby 对象。

`yaml` 是一个 YAML 字符串或包含 YAML 的 I/O 对象。各种关键字参数按字母顺序排列如下：

*   `aliases:`：如果为 true，则允许使用 YAML 别名语法。如果为 false，并且 YAML 包含别名，则会引发 `Psych::AliasesNotEnabled` 错误。

*   `fallback:`：如果源 yaml 为空，则返回回退值。

*   `filename:`：不是字符串的源，仅用作文件名，以便在发生解析错误时报告错误。

*   `freeze:`：如果为 true，则在返回结果 Ruby 对象之前会对其调用 `freeze`。

*   `permitted_classes:`：与 `dump` 的此选项类似，允许加载的类列表。默认列表与 `dump` 相同，只是 `load` 会将 `Symbol` 添加到该列表中。

*   `permitted_symbols:`：如果此列表不为空，则加载的任何符号都会与此列表进行比较。如果符号不在列表中，则会抛出 `Psych::DisallowedClass` 异常。

*   `strict_integer:`：如果为 true，YAML 解析器在解析时会使用更严格的整数定义。

*   `symbolize_names:`：如果为 true，YAML 中的任何哈希对象都将解析为以符号作为键，而不是字符串。

如果 YAML 中存在语法错误，则会引发 `Psych::SyntaxError` 异常。

[ref_io/yaml_read.rb](http://media.pragprog.com/titles/ruby5/code/ref_io/yaml_read.rb)

```ruby
require "yaml"

tree = YAML.load_file("tree.yml")
tree[:uses][1] # => "web"
```

此方法有几个变体。`YAML.load_file(filename, **kwargs)` 是一个便捷方法，它打开 `filename` 处的文件，然后调用 `YAML.load`，将打开的文件作为 `yaml` 参数（将 `filename` 作为 `filename:` 参数），并传递任何其他关键字参数。`YAML.safe_load` 方法与 `YAML.load` 具有完全相同的参数，只是它不包括 `Symbol` 作为允许的类。

如果你不想限制类的安全性（需要明确的是，这是为了防止恶意 YAML 文档），可以使用 `YAML.unsafe_load(yaml, filename: nil, fallback: false, symbolize_names: false, freeze: false, strict_integer: false)`，其中所有参数的含义与 `load` 和 `safe_load` 相同，但没有类型检查。还有 `YAML.unsafe_load_file(filename, **kwargs)`，其行为与 `load_file` 相同，只是没有类型检查。

### 使用 YAML

YAML 格式也是存储程序配置信息的便捷方式。因为它可读，所以可以使用普通编辑器手动维护，然后由程序作为对象读取。例如，一个配置文件可能包含以下内容：

[ref_io/config.yml](http://media.pragprog.com/titles/r5/code/ref_io/config.yml)

```yaml
---
username: dave
prefs:
  background: dark
  foreground: cyan
  timeout: 30
```

我们可以在程序中使用它：

[ref_io/yaml_config.rb](http://media.pragprog.com/titles/ruby5/code/ref_io/yaml_config.rb)

```ruby
require "yaml"

config = YAML.load_file("#{__dir__}/config.yml")
puts config["username"]
puts config["prefs"]["timeout"] * 10
```

*输出：*

```
dave
300
```

#### 脚注

[[52]](#f_0226.xhtml_FNPTR-52)

[`www.json.org`](https://www.json.org)

版权所有 © 2024, The Pragmatic Bookshelf.

# 第 30 章

库参考：Ruby 中的 Ruby

在本章中，我们将更仔细地研究 Ruby 中一些有用的类，你可能会在元编程或观察中使用它们。我们将比本书第一部分更详细地研究它们的 API 和功能。本章的目标是为你提供关于这些类可以做什么的更多信息，并一起讨论相关功能，以便你可以浏览并可能找到可能有帮助的新功能。

这并非旨在完整列出每个类、方法或选项。有关完整信息，请参阅官方 Ruby 文档 [`docs.ruby-lang.org`](https://docs.ruby-lang.org)。

在本章中，当首次提到某个方法时，我们会提供其完整名称和签名。表示法 `Foo.bar` 表示类或模块方法，而 `Foo#bar` 表示实例方法。可选参数使用 Ruby 语法及其默认值表示，如 `Foo#bar(name, size = 0)`。动态大小的参数使用 splat 语法表示，如 `Foo#bar(*files, **options)`。块参数使用花括号语法表示，并指明块的参数将是什么，如 `Foo#bar { |object| block }`。可选的块参数将用方括号括起来，`Foo#bar [{block}]`。请注意，此描述语法与官方文档略有不同，并且在某些情况下，官方文档显示为多个方法签名，我们选择将其显示为一个带有默认值的签名。此外，参数名称有时与官方文档不同，以使命名更清晰。

## Benchmark

`Benchmark` 模块允许对代码执行进行计时并汇总结果。如果你将其包含在顶层环境中，`Benchmark` 会更容易使用。

`Benchmark` 最有用的方法是 `Benchmark.bm(label_width = 0, *labels) { |report| ...}`。`bm` 方法将一个 `report` 对象传递给块。在块内部，你可以在该对象上调用 `report(caption)` 一次或多次，每次传递一个块。Ruby 将执行每个块并输出一个表格，其中包含每个块的条目，列出 CPU 执行代码所花费的时间（用户时间）、系统在块期间花费的 CPU 时间（系统时间）、这两者的总和（总计）以及块期间经过的时钟时间。

此示例比较了四种方法分派的成本：

[ref_meta_ruby/benchmark_1.rb](http://media.pragprog.com/titles/ruby5/code/ref_meta_ruby/benchmark_1.rb)

```ruby
require "benchmark"

string = "Stormy Weather"
m = string.method(:length)

Benchmark.bm(6) do |x|
  x.report("direct") { 100_000.times { string.length } }
  x.report("call") { 100_000.times { m.call } }
  x.report("send") { 100_000.times { string.send(:length) } }
  x.report("eval") { 100_000.times { eval("string.length") } }
end
```

*输出：*

```
      user system     total      real
direct 0.002317 0.000000 0.002317 ( 0.002337)
  call 0.004806 0.000000 0.004806 ( 0.004806)
  send 0.005009 0.000000 0.005009 ( 0.005008)
  eval 0.205992 0.002032 0.208024 ( 0.210398)
```



# 基准测试

`Benchmark` 模块提供了 `Benchmark#bmbm(width = 0)` 方法，该方法在执行实际基准测试之前，会先对所有待测试的代码块进行一次预运行。这是为了确保在基准测试开始前内存垃圾回收器已处于稳定状态，从而使测试结果更加一致和准确。

是读取整个字典文件再分割好，还是逐行分割更好？此示例使用 `bmbm` 在计时前进行一次预演：

[ref_meta_ruby/benchmark_2.rb](http://media.pragprog.com/titles/ruby5/code/ref_meta_ruby/benchmark_2.rb)

```ruby
require "benchmark"

Benchmark.bmbm(6) do |x|
  x.report("all") do
    str = File.read("/usr/share/dict/words")
    words = str.scan(/[-\w']+/)
  end
  x.report("lines") do
    words = []
    File.foreach("/usr/share/dict/words") do |line|
      words << line.chomp
    end
  end
end
```

*输出结果：*

```
Rehearsal ------------------------------------------
all    0.076054   0.006898   0.082952 (  0.083685)
lines  0.048711   0.003024   0.051735 (  0.068264)
--------------------------------- total: 0.134687sec

                  user     system      total        real
all    0.067480   0.003470   0.070950 (  0.071092)
lines  0.040801   0.001468   0.042269 (  0.042386)
```

## Data

Ruby 提供了 `Data` 类，用作不可变的数据对象。`Data` 的设计意图是创建一个类似于 `Struct` 的对象，但其属性不可更改（参见 Struct）。

你可以使用 `define` 方法创建新的 `Data` 类。与 `Struct` 类似，之后你可以使用位置参数或关键字参数创建新的实例，并读取这些参数：

[ref_meta_ruby/data_1.rb](http://media.pragprog.com/titles/ruby5/code/ref_meta_ruby/data_1.rb)

```ruby
Classroom = Data.define(:name, :capacity)
auditorium = Classroom.new("auditorium", 1000)
math = Classroom.new(name: "X 206", capacity: 30)

auditorium.capacity # => 1000
```

与 `Struct` 不同，你不能直接修改 `Data` 对象的属性，但可以使用 `with` 方法创建新的实例。`with` 方法接受关键字参数，并返回一个新的数据对象。该数据对象是原始对象的副本，但作为参数传递给 `with` 的任何属性都会被设置为新的值。原始实例保持不变。

[ref_meta_ruby/data_2.rb](http://media.pragprog.com/titles/ruby5/code/ref_meta_ruby/data_2.rb)

```ruby
LightBulb = Data.define(:brightness, :watts, :color)
cool_bulb = LightBulb.new(1600, 15, 4000)
warmer_bulb = cool_bulb.with(color: 2700)

cool_bulb.to_h # => {:brightness=>1600, :watts=>15, :color=>4000}
warmer_bulb.to_h # => {:brightness=>1600, :watts=>15, :color=>2700}
```

通过 `Data` 创建的对象响应一组最小的方法集，包括用于相等性判断的 `==` 和转换为哈希的 `to_h`。值得注意的是，`Data` 对象不响应 `each` 或 `dig`，但它们响应 `deconstruct` 和 `deconstruct_keys`，因此可以在模式匹配中使用：

[ref_meta_ruby/data_3.rb](http://media.pragprog.com/titles/ruby5/code/ref_meta_ruby/data_3.rb)

```ruby
LightBulb = Data.define(:brightness, :watts, :color)
bulb = LightBulb.new(1600, 15, 5000)

case bulb
in {brightness:, color: 5000}
  puts "a daylight bulb with #{brightness} lumens"
in {brightness:, color: 2700}
  puts "a warm bulb with #{brightness} lumens"
else
  puts "a different bulb"
end
```

*输出结果：*

```
a daylight bulb with 1600 lumens
```

可以通过代码块创建 Data 对象，这允许为数据对象定义实例方法：

[ref_meta_ruby/data_4.rb](http://media.pragprog.com/titles/ruby5/code/ref_meta_ruby/data_4.rb)

```ruby
LightBulb = Data.define(:brightness, :watts, :color) do
  def warmth
    (color < 4500) ? "cool" : "warm"
  end
end

bulb = LightBulb.new(1600, 15, 5000)
puts bulb.warmth
```

*输出结果：*

```
warm
```

## Delegator 和 SimpleDelegator

对象委托是一种在运行时组合对象的方式——用另一个对象的能力来扩展一个对象。Ruby 的 `Delegator` 类实现了一个简单但强大的委托方案，其中请求会自动从主类转发给委托对象或其祖先，并且可以通过单个方法调用在运行时更改委托对象。`SimpleDelegator` 类是 `Delegator` 的一个实现，对于大多数用途来说已经足够好。

`SimpleDelegator` 的典型用法是作为装饰器。你创建一个作为 `SimpleDelegator` 子类的类。通过传递另一个类的现有实例来创建简单委托器类的新实例。当你在委托器上调用一个方法时，它会自动将委托器未定义的方法传递给原始对象。以下是一个示例：

[ref_meta_ruby/simple_delegator.rb](http://media.pragprog.com/titles/ruby5/code/ref_meta_ruby/simple_delegator.rb)

```ruby
require 'delegate'

class User
  attr_accessor :first_name, :last_name

  def initialize(first_name, last_name)
    @first_name = first_name
    @last_name = last_name
  end
end

class SortableUser < SimpleDelegator
  def sort_name
    "#{last_name}, #{first_name}"
  end
end

fozzie = User.new("Fozzie", "Bear")
sortable_user = SortableUser.new(fozzie)

p sortable_user.first_name
p sortable_user.sort_name
```

*输出结果：*

```
"Fozzie"
"Bear, Fozzie"
```

在这个例子中，`SortableUser` 定义了 `sort_name`，但在 `SortableUser` 实例上调用的任何其他方法都将被委托给原始对象。

你可以通过 `SimpleDelegator#__getobj__` 从 `SimpleDelegator` 获取底层对象，并通过 `SimpleDelegator#__setobj__(new_object)` 更改它。

对于委托类固定的简单情况，可以将新类设为 `DelegateClass` 的子类，并在类声明中传递要委托的类的名称作为参数。在新类的 `initialize` 方法中，使用被委托的对象调用 `super`，该对象必须是类定义中传递的类型。以下是一个示例：

[ref_meta_ruby/delegate_class.rb](http://media.pragprog.com/titles/ruby5/code/ref_meta_ruby/delegate_class.rb)

```ruby
require "delegate"

class Words < DelegateClass(Array)
  def initialize(list = "/usr/share/dict/words")
    words = File.read(list).split
    super(words)
  end
end

words = Words.new
words[9999] # => "anticonscience"
words.size # => 235976
words.grep(/matz/) # => ["matzo", "matzoon", "matzos", "matzoth"]
```

在这个例子中，`Words` 类会将任何它不知道的实例变量委托给 `Array`。这与直接从 `Array` 派生子类非常接近。



`Delegator` 类让你能更精细地控制委托（`SimpleDelegator` 和 `DelegateClass` 都是基于 `Delegator` 定义的）。要使用 `Delegator`，你需要创建一个继承自它的类，并实现 `__getobj__` 和 `__setobj__` 方法来确定要委托给哪个对象。

## Logger

Ruby 有一个 `Logger` 类，可通过 `require "logger"` 访问。它将日志消息写入文件或流，并支持基于时间或大小的自动日志文件轮转。消息可以被分配严重性级别，只有那些级别等于或高于日志器当前报告级别的消息才会被记录。

使用 `Logger.new(location, shift_age = 0, shift_size = 1048576, **options)` 创建一个新的日志器。

`location` 是以下之一：

*   一个字符串，被解释为文件名；日志条目将被追加到该文件。

*   一个 IO 流，在这种情况下，日志条目将被写入该流。该流可以是一个打开的 `File` 对象或 Ruby 的任何全局流，如 `$stdout`，但任何流都可以工作。

*   `nil`（或 `File::NULL`），在这种情况下，日志条目将被忽略。

`options` 哈希的有效关键字参数包括 `level`（用于设置日志的严重性级别）和 `progname`（用于设置默认程序名）。严重性低于 `level` 的条目将被忽略。默认值是 `Logger::DEBUG`，这是最低级别。

级别可以使用提供的常量或相应的字符串来定义。按严重性从低到高排序，定义的日志器严重性级别为：

*   `Logger::DEBUG`，即 `debug`

*   `Logger::INFO`，即 `info`

*   `Logger::WARN`，即 `warn`

*   `Logger::ERROR`，即 `error`

*   `Logger::FATAL`，即 `fatal`

*   `Logger::UNKNOWN`，即 `unknown`

你可以使用 `Logger#add(severity, message = nil, progname = nil)`（别名为 `log`）向日志添加新条目。`severity` 是上面列出的七个常量或字符串之一，`message` 是发送给日志器的内容，程序名是一个可选的前缀。`message` 可以是一个字符串（按原样使用）、一个 `Exception`（在这种情况下使用异常的 `.message` 属性），或者其他任何东西（在这种情况下调用 `inspect` 将其转换为字符串）。

对于每个严重性级别，有三个便捷函数：

*   级别名称（`debug`、`info`、`warn` 等），它接受一个消息参数并添加一个该严重性的日志条目。

*   一个谓词方法（`debug?`、`info?` 等），如果日志器的级别与方法名匹配，则返回 `true`。你也可以使用 `Logger#level` 获取级别。

*   一个 bang 方法（`debug!`、`info!` 等），它根据方法名设置日志器未来的级别。你也可以使用 `Logger#level=` 设置级别。

你可以在以下代码中看到默认的消息模式：

[ref_meta_ruby/logger.rb](http://media.pragprog.com/titles/ruby5/code/ref_meta_ruby/logger.rb)

```ruby
require "logger"

log = Logger.new($stdout, level: Logger::DEBUG)
log.info("Application starting")
3.times do |i|
  log.debug("Executing loop, i = #{i}")
  temperature = some_calculation(i) # defined externally
  if temperature > 50
    log.warn("Possible overheat. i = #{i}")
  end
end

log.info("Application terminating")
```

*输出：*

```
I, [2023-11-02T17:16:45.716996 #44233] INFO -- : Application starting
D, [2023-11-02T17:16:45.717020 #44233] DEBUG -- : Executing loop, i = 0
D, [2023-11-02T17:16:45.717025 #44233] DEBUG -- : Executing loop, i = 1
D, [2023-11-02T17:16:45.717028 #44233] DEBUG -- : Executing loop, i = 2
W, [2023-11-02T17:16:45.717030 #44233] WARN -- : Possible overheat. i = 2
I, [2023-11-02T17:16:45.717033 #44233] INFO -- : Application terminating
```

Ruby 会根据 `shift_size` 和 `shift_age` 参数自动轮转日志文件。如果两个参数都是正整数，则轮转基于文件大小。当日志首次达到 `shift_size` 时，文件被关闭并重命名为带 `.0` 扩展名的文件，同时打开一个新的日志文件。如果已存在带 `.0` 扩展名的日志文件，则将其移动到 `.1`，依此类推。`shift_age` 参数是要保留的最大文件数；超过该数量的文件将被删除。如果 `shift_age` 是一个字符串，则轮转基于时间，该参数可以具有 `daily`、`weekly`、`monthly`、`everytime` 或 `now` 的值。当时间段结束时，现有文件根据时间戳重命名，并打开一个新文件。如果参数是 `everytime` 或 `now`，则在每个新的日志条目时创建一个新文件。

## ObjectSpace

`ObjectSpace` 模块包含许多与垃圾回收设施交互的例程，并允许你使用迭代器遍历所有活动对象。

`ObjectSpace` 还提供对对象终结器的支持。这些是在特定对象即将被垃圾回收销毁时将被调用的 proc。通常，你要么像 `ObjectSpace.count_objects` 那样将 `ObjectSpace` 方法作为模块方法调用，要么在另一个类中包含 `ObjectSpace` 模块并直接调用这些方法。

这仅仅是 `ObjectSpace` 能力的一瞥；官方文档中有更多内容。

方法 `ObjectSpace.define_finalizer(object, proc = proc())` 将 `proc` 添加为终结器，当 `object` 即将被销毁时自动调用。如果你使用 `lambda` 创建 `proc` 对象，你必须记住在块中包含一个参数。如果不这样做，当终结器被调用时，由于预期和实际参数数量不匹配，`lambda` 的调用将静默失败。对象的终结永远无法保证，可能直到程序退出才会发生。

方法 `ObjectSpace.each_object(module = nil) [{block}]` 对此 Ruby 进程中每个不是“立即”对象的活动对象调用一次块。立即对象是直接存储为其值的对象，而不是内存中指向其值的指针。在 Ruby 中，足够小的 `Integer` 对象、符号、`true`、`false` 和 `nil` 被认为是立即对象，尽管确切的定义取决于实现。如果指定了 `module`，`each_object` 仅为那些匹配（或为 `module` 的子类）的类或模块调用块。返回值是找到的对象数量。在下面的示例中，`each_object` 返回我们定义的大整数和 Ruby 中其他地方定义的几个数值常量。如果你不提供块，则返回一个 `Enumerator`。以下是一个示例：

```ruby
a = 98.6
b = "banana"
c = 123456789876543216723123412412341234124
d = 12
count = ObjectSpace.each_object(Numeric) {|x| p x }
puts "Total count: #{count}"
```

*输出：*

```
NaN
Infinity
1.7976931348623157e+308
2.2250738585072014e-308
(0+1i)
9223372036854775807
123456789876543216723123412412341234124
Total count: 7
```

## Observable

观察者模式，也称为发布/订阅，提供了一种简单的机制，让一个对象（源）在状态改变时通知一组感兴趣的第三方对象。在 Ruby 实现中，通知类混入了 `Observable` 模块，该模块提供了管理关联观察者对象的方法。观察者必须实现 `update` 方法以接收通知。

其工作方式是，发送通知的类添加 `include Observable`。要向通知添加订阅者，你需要调用 `Observable#add_observer(observer, method = :update)`。`observer` 是接收通知的对象，`method` 是在通知触发时自动调用的方法。



要发送通知，发布对象会调用 `Observable#changed(state=true)` 来标记对象已发生更改，然后调用 `Observable#notify_observers(*args)`，该方法会遍历每个订阅者并调用在调用 `add_observer` 时注册的方法。在再次调用 `notify_observers` 之前，你需要再次调用 `changed`。你可以通过 `Observable#changed?` 查看该状态。传递给 `notify_observers` 的任何参数都会被传递给 `update` 方法。以下是一个示例：

[ref_meta_ruby/observable.rb](http://media.pragprog.com/titles/ruby5/code/ref_meta_ruby/observable.rb)

```ruby
class Temperature
  @p = [83, 75, 90, 134, 134, 112, 79]

  def self.fetch
    exit if @p.empty?
    @p.shift
  end
end

require "observer"

class CheckWaterTemperature # Periodically check the water
  include Observable

  def run
    last_temp = nil
    loop do
      temp = Temperature.fetch # external class...
      puts "Current temperature: #{temp}"
      if temp != last_temp
        changed # notify observers
        notify_observers(Time.now, temp)
        last_temp = temp
      end
    end
  end
end

class Warner
  def initialize(&limit)
    @limit = limit
  end

  def update(time, temp) # callback for observer
    if @limit.call(temp)
      puts "--- #{time}: Temperature outside range: #{temp}"
    end
  end
end

checker = CheckWaterTemperature.new
checker.add_observer(Warner.new { |t| t < 80 })
checker.add_observer(Warner.new { |t| t > 120 })
checker.run
```

*输出：*

```
Current temperature: 83
Current temperature: 75
--- 2023-11-02 17:16:45 -0500: Temperature outside range: 75
Current temperature: 90
Current temperature: 134
--- 2023-11-02 17:16:45 -0500: Temperature outside range: 134
Current temperature: 134
Current temperature: 112
Current temperature: 79
--- 2023-11-02 17:16:45 -0500: Temperature outside range: 79
```

发布对象可以访问 `Observable#count_observers`，该方法返回当前观察者的数量，以及 `Observable.delete_observer(object)`，该方法移除特定的观察者。你可以使用 `Observable.delete_observers` 移除所有观察者。

## OpenStruct

如果 `Data` 是获取小型对象最不可变的方式，那么 `OpenStruct` 就是最灵活的方式。`OpenStruct` 不是一个类生成器，更像是一种允许你拥有类似哈希数据但使用类似属性语法的方式。

你可以使用 `new` 方法创建一个 `OpenStruct`，传入一个哈希参数或任意一组关键字参数。之后，你可以通过直接使用来读取、写入和创建属性，也可以使用哈希语法：

```ruby
require "ostruct"

bulb = OpenStruct.new(brightness: 1600, watts: 15, color: 2500)
bulb.color # => 2500
bulb[:watts] # => 15
bulb.shape = "A19"
bulb.to_h # => {:brightness=>1600, :watts=>15, :color=>2500, :shape=>"A19"}
```

在内部，`OpenStruct` 使用 `method_missing`，这意味着它非常灵活，但也相当慢。我们建议在生产代码中尝试使用 `Struct` 或 `Data`，尽管 `OpenStruct` 对于测试数据来说很好用。你可能会用你的属性覆盖现有的 `Object` 或 `Kernel` 方法，在这种情况下，你可以通过在方法名后附加 `!` 来访问底层方法。

`OpenStruct` 类定义了 `==` 用于相等性测试，`each_pair` 用于循环，它还实现了 `dig`，但没有实现模式匹配方法。

## PP

`PP` 使用 `PrettyPrint` 库来格式化 Ruby 对象检查的结果。除了类中的方法外，它还定义了一个全局函数 `pp`，其工作方式类似于现有的 `p` 方法，但会格式化其输出。

`PP` 对所有 Ruby 对象都有默认的布局。但你可以通过定义 `pretty_print` 方法来覆盖它处理类的方式，该方法接受一个 `PP` 对象作为参数。它应该使用该 `PP` 对象的方法（`text`、`breakable`、`nest`、`group` 和 `pp`）来格式化其输出：

[ref_meta_ruby/pretty_print.rb](http://media.pragprog.com/titles/ruby5/code/ref_meta_ruby/pretty_print.rb)

```ruby
require 'pp'

Customer = Struct.new(:first_name, :last_name, :dob, :country)
cust = Customer.new("Walter", "Wall", "12/25/1960", "Niue")

puts "Regular print"
p cust

puts "\nPretty print"
pp cust
```

*输出：*

```
Regular print
#<struct Customer first_name="Walter", last_name="Wall", dob="12/25/1960", country="Niue">

Pretty print
#<struct Customer
 first_name="Walter",
 last_name="Wall",
 dob="12/25/1960",
 country="Niue">
```

## Prism

`Prism` 是 Ruby 3.3 中一个新的解析 gem，它很可能成为 Ruby 和 Ruby 工具未来的解析库。`Prism` 可以作为独立的 gem 使用；它也包含在 Ruby 标准库中。你可以通过 `require "prism"` 来使用它。

`Prism` 被设计为跨 Ruby 实现的通用解析器，截至撰写本文时，它也已集成到 Ruby 和 TruffleRuby 等中。它也被 `ruby-lsp` 语言服务器使用。

`Prism` 被设计为对错误具有容忍性。例如，如果你在编辑器中输入文件，`Prism` 会尽量不让文件一部分的语法错误影响文件其余部分的解析，从而在输入时提供更好的开发体验。

`Prism` 包含一个你可以直接使用的 API：

[ref_meta_ruby/prism_1.rb](http://media.pragprog.com/titles/ruby5/code/ref_meta_ruby/prism_1.rb)

```ruby
require "prism"

content = "a=1;b=2;puts a+b"

puts
p "Lexical analysis"
pp Prism.lex(content)
puts
p "Parsing"
pp Prism.parse(content)
```

*输出：*

```
"Lexical analysis"
#<Prism::ParseResult:0x00000001031c8d98
 @comments=[],
 @errors=[],
 @magic_comments=[],
 @source=
  #<Prism::Source:0x00000001030cbaf8 @offsets=[0], @source="a=1;b=2;puts a+b">,
 @value=
  [[IDENTIFIER(1,0)-(1,1)("a"), 32],
   [EQUAL(1,1)-(1,2)("="), 1],
   [INTEGER(1,2)-(1,3)("1"), 2],
   [SEMICOLON(1,3)-(1,4)(";"), 1],
   [IDENTIFIER(1,4)-(1,5)("b"), 32],
   [EQUAL(1,5)-(1,6)("="), 1],
   [INTEGER(1,6)-(1,7)("2"), 2],
   [SEMICOLON(1,7)-(1,8)(";"), 1],
   [IDENTIFIER(1,8)-(1,12)("puts"), 32],
   [IDENTIFIER(1,13)-(1,14)("a"), 1026],
   [PLUS(1,14)-(1,15)("+"), 1],
   [IDENTIFIER(1,15)-(1,16)("b"), 1026],
   [EOF(1,16)-(1,16)(""), 1026]],
 @warnings=[]>

"Parsing"
#<Prism::ParseResult:0x0000000103165568
 @comments=[],
 @errors=[],
 @magic_comments=[],
 @source=
  #<Prism::Source:0x00000001034a18f8 @offsets=[0], @source="a=1;b=2;puts a+b">,
 @value=
  @ ProgramNode (location: (1,0)-(1,16))
  ├── locals: [:a, :b]
  └── statements:
      @ StatementsNode (location: (1,0)-(1,16))
      └── body: (length: 3)
          ├── @ LocalVariableWriteNode (location: (1,0)-(1,3))
```




## Prism

除了 `Prism.lex(source, filepath=nil)`（接受一个源字符串）之外，还有 `Prism.lex_file(filepath)`，它直接接受文件路径。类似地，`Prism.parse(source, filepath=nil)` 也有一个相关的 `Prism.parse_file(filepath)`。还有其他更专门的方法，包括与 `Ripper` 的兼容性。

## Ripper

`ripper` 库通过 `require "ripper"` 引入，它提供了对 Ruby 解析器的访问。它可以对输入进行词法分析，这意味着它可以将一段 Ruby 代码字符串转换为一系列称为标记的语义元素。它可以返回这些标记的词法分析及其对 Ruby 的意义。它还可以返回一个嵌套的 S 表达式，这是一个树状结构，表示代码中标记之间的关系。`Ripper` 还支持基于事件的解析。

下面是一个示例，展示了对单个 Ruby 代码字符串的各种可能性：

[ref_meta_ruby/ripper_1.rb](http://media.pragprog.com/titles/ruby5/code/ref_meta_ruby/ripper_1.rb)

```ruby
require "ripper"

content = "a=1;b=2;puts a+b"

p "Tokens"
p Ripper.tokenize(content)
puts
p "Lexical analysis"
pp Ripper.lex(content)[0,5]
puts
p "S-Expressions"
pp Ripper.sexp(content)
```

*输出：*

```
"Tokens"
["a", "=", "1", ";", "b", "=", "2", ";", "puts", " ", "a", "+", "b"]

"Lexical analysis"
[[[1, 0], :on_ident, "a", CMDARG],
 [[1, 1], :on_op, "=", BEG],
 [[1, 2], :on_int, "1", END],
 [[1, 3], :on_semicolon, ";", BEG],
 [[1, 4], :on_ident, "b", CMDARG]]

"S-Expressions"
[:program,
 [[:assign, [:var_field, [:@ident, "a", [1, 0]]], [:@int, "1", [1, 2]]],
  [:assign, [:var_field, [:@ident, "b", [1, 4]]], [:@int, "2", [1, 6]]],
  [:command,
   [:@ident, "puts", [1, 8]],
   [:args_add_block,
    [[:binary,
      [:var_ref, [:@ident, "a", [1, 13]]],
      :+,
      [:var_ref, [:@ident, "b", [1, 15]]]]],
    false]]]]
```

`tokenize`、`lex` 和 `sexp` 的方法签名都是相同的：`(source, filename = "-", line_number = "1", **kwargs)`。它们基本上都会忽略 `filename`，但 `line_number` 会用于输出，而 `sexp` 有一个关键字参数 `raise_errors: false`，如果设置为 `true`，则在源代码有错误时会引发 `SyntaxError`。

作为基于事件的词法分析的一个示例，下面是一个查找类定义及其关联注释块的程序。对于每个类，它输出类名和注释。这可以被视为一个类似 RDoc 程序的初始版本。

`parse` 的参数是一个累加器——它在事件处理程序之间传递，可用于构建结果：

[ref_meta_ruby/rdoc.rb](http://media.pragprog.com/titles/ruby5/code/ref_meta_ruby/rdoc.rb)

```ruby
require "ripper"

# This class handles parser events, extracting
# comments and attaching them to class definitions
class BabyRDoc < Ripper::Filter
  def initialize(*)
    super
    reset_state
  end

  def on_default(event, token, output)
    reset_state
    output
  end

  def on_sp(_token, output)
    output
  end
  alias_method :on_nil, :on_sp

  def on_comment(comment, output)
    @comment << comment.sub(/^\s*#\s*/, " ")
    output
  end

  def on_kw(name, output)
    @expecting_class_name = (name == "class")
    output
  end

  def on_const(name, output)
    if @expecting_class_name
      output << "#{name}:\n"
      output << @comment
    end
    reset_state
    output
  end

  private

  def reset_state
    @comment = ""
    @expecting_class_name = false
  end
end

BabyRDoc.new(File.read(__FILE__)).parse($stdout)
```

*输出：*

```
BabyRDoc:
This class handles parser events, extracting
comments and attaching them to class definitions
```

## Singleton

单例设计模式确保在程序的生命周期内，只能创建特定类的一个实例。

`Singleton` 模块使这变得简单易行。将 `Singleton` 模块混入每个需要成为单例的类中，该类的 `new` 方法将被设为私有。取而代之的是，类的用户调用 `instance` 方法，该方法返回该类的一个单例实例。

当 `Singleton` 被混入时，Ruby 会覆盖类的几个其他方法：`inherited`、`clone`、`_load` 和 `dup`，所有这些方法都被更改以防止类的多个实例存在。

在这个示例中，`MyClass` 的两个实例是同一个对象：

[ref_meta_ruby/singleton.rb](http://media.pragprog.com/titles/ruby5/code/ref_meta_ruby/singleton.rb)

```ruby
require "singleton"

class MyClass
  attr_accessor :data
  include Singleton
end

a = MyClass.instance # => #<MyClass:0x00000001011e0300>
b = MyClass.instance # => #<MyClass:0x00000001011e0300>
a.data = 123 # => 123
b.data # => 123
a.object_id # => 60
b.object_id # => 60
```

## Struct

有时你想创建一个小型对象来保存数据，而这个对象本身几乎没有行为，使用一个 Ruby 类似乎结构过于复杂。

Ruby 提供了一些轻量级的方式来创建几乎没有行为的类。




最常用的可能是 `Struct`。你可以使用 `Struct` 来创建类似实例的对象，这些对象具有属性，并能响应你定义的消息。

使用 `Struct` 会创建一个类，然后你可以创建该类的实例。假设你想表示一个教室，它有一个名称和一个容量。你可以使用 `Struct.new` 来创建一个 `Classroom` 类，并将所需的属性名作为参数传入。然后，你可以使用 `Classroom.new` 来创建新的教室。`new` 中的位置参数与原始 `Struct` 调用的参数顺序相匹配，或者你也可以使用关键字参数。如果你在原始 `Struct` 调用中传入参数 `keyword_init: true`，那么生成的类在其构造函数中必须使用关键字参数。

一旦构建了结构体实例，你就可以访问这些属性进行读写，既可以作为属性访问，也可以作为哈希访问：

```ruby
Classroom = Struct.new(:name, :capacity)

small = Classroom.new("Room 203", 25)
small.name # => "Room 203"
small.name = "Room 205"

large = Classroom.new(name: "Auditorium", capacity: 1000)
large[:capacity] # => 1000
```

换句话说，`Struct` 这一行代码或多或少等同于下面的代码，不同之处在于生成的 `Struct` 版本既可以接受位置参数，也可以接受关键字参数：

```ruby
class Classroom
  attr_accessor :name, :capacity

  def initialize(name:, capacity:)
    @name = name
    @capacity = capacity
  end
end
```

`Struct` 甚至可以拥有实例方法。向 `Struct.new` 传递一个代码块，可以让你定义可在结构体创建的实例上调用的方法。从技术上讲，新的结构体类会作为参数传递给代码块，因此在其中定义的方法会被添加为实例方法：

```ruby
Classroom = Struct.new(:name, :capacity) do
  def full_name
    "Classroom: #{name}, capacity: #{capacity}"
  end
end

small = Classroom.new("Room 203", 25)
small.full_name # => "Classroom: Room 203, capacity: 25"
```

主要不能做的是建立 `Struct` 的继承层次结构，或者在代码块内包含其他模块。`Struct` 类还会为你创建的结构体提供一些免费的默认行为。以下是一些最有用的行为：

*   `==` 在所有属性相等时返回 true。
*   `to_a`、`to_h` 和 `to_s`。
*   `deconstruct` 和 `deconstruct_keys`，这样你就可以像使用 `Hash` 一样对 `Struct` 进行模式匹配。
*   `each_pair`，它接受一个包含每个属性名称和值的代码块，并依次应用该代码块。还有 `each`，它只是将每个值传递给代码块。

此外，`Struct` 对象响应 `dig`，因此你可以在 `dig` 调用中像处理哈希或数组一样处理它们。

如果你只有一些数据和该数据上的一些方法，`Struct` 可以是定义该数据的一种简洁方式。

`Struct` 的一个潜在缺点是结构体内部的数据可以被更改。在某些情况下，你希望明确对象的值不会改变。这对于在多个线程间共享数据的应用程序来说尤其重要。

## 未绑定方法

`UnboundMethod` 是一个当前未附加到实例的方法，这意味着它还不能被调用。`UnboundMethod` 实例由 `Module` 方法（如 `instance_method`）创建，也可以通过调用 `Method` 对象的 `unbind` 来创建。

要使用 `UnboundMethod`，你必须使用 `UnboundMethod#bind(object)` 将其绑定到一个对象，这会返回一个可调用的 `Method`。该对象必须是未绑定方法所属类的成员，或者是该类的子类。你可以通过 `UnboundMethod#owner` 获取该类。通常会立即调用该方法，因此快捷方法 `UnboundMethod#bind_call(object, ...)` 等同于 `bind(object).call(...)`，但性能有所提升，因为它不会创建中间的 `Method` 对象。

否则，`UnboundMethod` 具有与 `Method`（参见 `Method`）大致相同的属性，包括 `arity`、`name`、`original_name` 和 `parameters`。

版权所有 © 2024, The Pragmatic Bookshelf.

# 第 6 部分

附录

> 附录中包含有关故障排除 Ruby 代码问题的信息、一组可能难以查找的 Ruby 符号及其含义、更详细的命令行使用介绍、关于 Ruby 运行时的信息，以及自 2.0 版本以来每个版本中 Ruby 所做的重大更改列表。

# 附录 1

故障排除 Ruby

你已经通读了整本书，开始编写你自己的 Ruby 程序，然后……它不工作了。这里列出了一些常见的陷阱和其他提示，帮助你重新开始运行。

## 常见问题

*   在 Ruby 中，与 JavaScript 和 Python 不同，一个没有括号的方法名会调用该方法且不传递参数。它不会将方法作为对象返回以供以后使用。要获取方法对象，请使用名为 `method` 的方法。
*   在 Ruby 中，像调用方法一样调用一个类，例如 `Classname()`，是一个错误。要创建一个新实例，你需要调用 `Classname.new()`。
*   如果你碰巧在参数列表中忘记了一个逗号（`,`）——尤其是在 `print` 中——可能会产生一些非常奇怪的错误消息。
*   Ruby 允许你在数组或哈希字面量、方法调用或块方法列表的末尾使用尾随逗号，但不允许在方法定义的参数列表末尾使用。
*   如果 Ruby 告诉你传递给方法的参数数量不正确，这通常是由于哪些参数应该是关键字参数，哪些应该是位置参数不匹配造成的。
*   如果属性设置器没有被调用，可能是因为在类定义中，Ruby 会将 `setter =` 解析为对局部变量的赋值，而不是方法调用。使用 `self.setter=` 形式来表示方法调用。这里有一个例子：

```ruby
class Incorrect
  attr_accessor :one, :two

  def initialize
    one = 1 # incorrect - sets local variable
    self.two = 2
  end
end

obj = Incorrect.new
obj.one # => nil
obj.two # => 2
```

*   看起来没有正确设置的对象可能是拼写错误的 `initialize` 方法的受害者：

```ruby
class Incorrect
  attr_reader :answer

  def initialise # <-- spelling error
    @answer = 42
  end
end

ultimate = Incorrect.new
ultimate.answer # => nil
```

*   如果你拼错了实例变量名，你不会得到运行时错误；相反，未初始化的变量的值为 `nil`：

```ruby
class Incorrect
  attr_reader :answer

  def initialize
    @anwser = 42 #<-- spelling error
  end
end

ultimate = Incorrect.new
ultimate.answer # => nil
```

*   源代码最后一行的解析错误通常表示缺少 `end` 关键字，有时缺少的关键字可能在更早的位置。Ruby 解释器会尝试对实际问题所在位置做出良好的猜测。
*   这条消息——`syntax error, unexpected $end, expecting keyword_end`——意味着你的代码中某处缺少一个 `end`。（消息中的 `$end` 表示文件结束，因此该消息意味着 Ruby 在找到所有预期的 `end` 关键字之前就到达了代码末尾。）尝试使用 `-w` 选项运行文件，当它发现 `end` 与其开头的 `if`/`while`/`class` 不对齐时，会发出警告。



# 注意事项与调试技巧

*   注意优先级问题，尤其是在使用 `{...}` 而不是 `do…end` 时。使用括号来消除潜在的解析器歧义。

| ​  | ​`def`​ ​`one`​(arg) |

| ​  | ​`if`​ `block_given?` |

| ​  | ​*"block given to 'one' returns* ​​*#{*​​`yield`​​*}*​​*"*​ |

| ​  | ​`else`​ |

| ​  | arg |

| ​  | ​`end`​ |

| ​  | ​`end`​ |

| ​  |  |

| ​  | ​`def`​ ​`two`​ |

| ​  | ​`if`​ `block_given?` |

| ​  | ​*"block given to 'two' returns* ​​*#{*​​`yield`​​*}*​​*"*​ |

| ​  | ​`end`​ |

| ​  | ​`end`​ |

| ​  |  |

| ​  | result1 = one two { |

| ​  | ​*"three"*​ |

| ​  | } |

| ​  |  |

| ​  | result2 = one two ​`do`​ |

| ​  | ​*"three"*​ |

| ​  | ​`end`​ |

| ​  |  |

| ​  | result3 = one(two) { ​*"three"*​ } |

| ​  |  |

| ​  | result4 = one(two) ​`do`​ ​*"three"*​ ​`end`​ |

| ​  |  |

| ​  | puts ​*"With braces, result =* ​​*#{*​result1​*}*​​*"*​ |

| ​  | puts ​*"With do/end, result =* ​​*#{*​result2​*}*​​*"*​ |

| ​  | puts ​*"With braces and parens, result =* ​​*#{*​result3​*}*​​*"*​ |

| ​  | puts ​*"With do/end and parens, result =* ​​*#{*​result4​*}*​​*"*​ |

*输出结果：*

| ​  | With braces, result = block given to 'two' returns three |

| ​  | With do/end, result = block given to 'one' returns three |

| ​  | With braces and parens, result = block given to 'one' returns three |

| ​  | With do/end and parens, result = block given to 'one' returns three |

这里的区别在于，如果没有括号，哪个方法会被调用。在 `result1` 行中，花括号绑定紧密，被视为方法 `two` 的一个参数。在 `do/end` 行中，花括号在方法调用之后绑定，因此解析器将其解释为调用方法 `one`，并将 `two` 和代码块作为参数。

*   如果数字结果不正确，它们可能是字符串。从文件读取的文本将是一个 `String`，不会被 Ruby 自动转换为数字。调用 `Integer` 会创造奇迹（如果输入不是格式良好的整数，它将抛出一个异常）。以下是该问题的一个示例：

| ​  | ​`while`​ line = gets |

| ​  | num1, num2 = line.​`split`​(​*/,/*​) |

| ​  | ​*# ...*​ |

| ​  | ​`end`​ |

`num1` 和 `num2` 是字符串。你可以使用 `map` 来重写：

| ​  | ​`while`​ line = gets |

| ​  | num1, num2 = line.​`split`​(​*/,/*​).​`map`​ { &#124;val&#124; Integer(val) } |

| ​  | ​*# ...*​ |

| ​  | ​`end`​ |

*   意想不到的别名可能是一个问题。如果你使用一个对象作为哈希的键，请确保它不会改变其哈希值（或者如果它改变了，安排调用 `rehash`）：

| ​  | arr = [1, 2] |

| ​  | hash = {arr => ​*"value"*​} |

| ​  | hash[arr] ​*# => "value"*​ |

| ​  | arr[0] = 99 |

| ​  | hash[arr] ​*# => nil*​ |

| ​  | hash.​`rehash`​ ​*# => {[99, 2]=>"value"}*​ |

| ​  | hash[arr] ​*# => "value"*​ |

*   确保你的方法名以小写字母开头，类名和常量名以大写字母开头。

*   确保方法参数列表的左括号紧贴方法名的末尾，中间没有空格。否则，解析器不会将括号内的列表解释为方法的参数。

## 调试技巧

*   阅读错误信息！Ruby 错误信息包含大量信息，包括错误类型、错误位置以及导致错误的整个方法调用序列。如果错误是因为找不到方法名，Ruby 会建议实际存在的类似命名的方法。如果错误可能发生在一行中的多个位置，Ruby 会尝试向你显示错误发生在该行的哪个位置。

*   使用警告运行脚本（`-w` 命令行选项）可以让你深入了解潜在问题。

*   如果你无法弄清楚方法在哪里定义，你可以通过 `obj.method(:method_name).source_location` 访问源位置。这将返回一个包含方法定义所在文件名和行号的两元素数组。即使方法是通过 `define_method` 动态定义的，或者通过 `method_missing` 隐式定义的，这也适用。

*   写入终端的输出可能是缓冲的。这意味着你可能不会立即看到你写的消息。此外，如果你同时向 `STDOUT` 和 `STDERR` 写入消息，输出可能不会按你预期的顺序出现。始终使用非缓冲 I/O（设置 `sync=true`）来输出调试消息。

*   确保你使用的对象的类是你认为的那样。如有疑问，请用 `puts my_obj.class` 检查。

*   使用 `irb` 和调试器。

*   使用 `freeze`。如果你怀疑某些未知代码部分将变量设置为虚假值，请尝试冻结该变量。然后，罪魁祸首将在尝试修改变量时通过引发异常被捕获。

*   现代编辑器拥有越来越强大的工具来识别编辑器中的 Ruby 错误。使用 YARD 或 RBS 可以增强这些编辑器从你的代码中推断问题的能力。

*   一个主要技术使编写 Ruby 代码变得更容易、更有趣。增量开发你的应用程序。写几行代码，然后编写测试。再写几行代码，然后运行它们。动态类型语言的主要好处之一是，在你使用它们之前，事情不必是完整的。

Copyright © 2024, The Pragmatic Bookshelf.

# 附录 2

我查不到！

Ruby 有很多符号和排版，它们被一个不一定明显的名称调用，使得很难搜索特定代码行的含义。以下是一些特别重要的符号：

| 符号 | 名称 | 功能 |

| --- | --- | --- |

| &#124;&#124;= | 或等于 | 类似于其他 Ruby 运算和赋值运算符。`x &#124;&#124;= y` 等同于 `x = x &#124;&#124; y`。由于 Ruby 对布尔运算符的短路求值，该表达式意味着如果 `x` 为 `nil`，新值就是 `y`，如果 `x` 不为 `nil`，则 `x` 的值保持不变。通常用作设置默认值的快捷方式。 |

| =~ !~ | 匹配运算符 | 当运算符一侧是字符串，另一侧是正则表达式时，`=~` 在字符串匹配正则表达式时返回 `true`，`!~` 在字符串不匹配正则表达式时返回 `true`。 |

| %i() | 符号分隔符，符号百分比字面量 | 接受一组裸词并将其转换为符号数组。例如，`%i[a b c]` 变为 `[:a, :b, :c]`。`%i` 后的分隔符是任意的，数组持续到表达式末尾遇到匹配的分隔符。 |

| %w() | 数组分隔符，数组百分比字面量 | 接受一组裸词并将其转换为字符串数组。例如，`%w[a b c]` 变为 `["a", "b", "c"]`。`%w` 后的分隔符是任意的，数组持续到表达式末尾遇到匹配的分隔符。 |

| %q() 或 %Q() | 字符串分隔符，字符串百分比字面量 | 充当字面字符串分隔符。小写 `q` 充当单引号字符串，大写 `Q` 充当双引号字符串。通常用于避免转义，如果引号是字符串的一部分。分隔符是任意的，字符串持续到遇到匹配的分隔符。 |

| %r() | 正则表达式分隔符，正则表达式百分比字面量 | 充当字面正则表达式分隔符。通常用于避免转义，如果 `/` 是正则表达式的一部分。`r` 后的分隔符是任意的，字符串持续到遇到匹配的分隔符。 |

| `Array()`, `Integer()` | 转换方法或转换包装器 | 将参数转换为指定的类型。 |

| << | 铲子 | 被许多不同的类使用，包括 `String`、`Array` 和 `File`，用于将值附加到现有值的末尾。 |

| `class << foo` | 单例运算符 | 允许访问对象 `foo` 的单例类。最常与类名一起使用来定义类方法。 |




| &. | 安全导航或孤独运算符 | 在诸如 `foo&.bar` 的方法调用中，如果安全导航运算符的左侧为 `nil`，则允许方法调用继续执行并返回 `nil`，而不是抛出错误。 |

| <=> | 飞船运算符 | 在 `x <=> y` 中，如果 `x` 小于 `y`，返回 `-1`；如果 `x` 大于 `y`，返回 `1`；如果相等，则返回 `0`。 |

| #{EXPRESSION} | 字符串插值 | 在双引号字符串内，计算表达式，将其转换为字符串，并插入到字符串中。 |

| x ? y : z | 三元运算符 | 如果 `x` 为真，则返回 `y`，否则（else）返回 `z`。 |

| (ARGS) -> { EXPR } | 刺状 Lambda | 创建一个等同于 `lambda { |ARGS| EXPR }` 的 lambda。 |

| :: | 作用域解析 | 在模块或类内部查找常量值，如 `Foo::Bar`。如果运算符左侧没有任何内容，例如 `::Foo`，则强制在顶层全局作用域中查找，这在从嵌套模块内部进行查找时很有用。 |

| * | 展开运算符 | 在方法调用中，如 `thing(*[1, 2, 3])`，将数组转换为方法中的一系列位置参数。在方法定义中，将任意数量的可选参数转换为数组。 |

| ** | 双展开运算符 | 在方法调用中，将哈希转换为方法中的一组关键字参数。在方法定义中，将任意数量的关键字参数转换为哈希。 |

| &, 特指 &:foo | Proc 运算符 | 在方法调用中，将作为显式参数传递的 proc 或 lambda 转换为方法的隐式块参数。如果用 `&` 修饰的参数不是 `Proc`，Ruby 将尝试通过调用 `to_proc` 方法将其转换为 Proc。例如，`thing(&:foo)` 将对符号 `:foo` 调用 `to_proc`。在方法定义中，捕获隐式块参数并将其转换为可在方法中引用的 `Proc`。 |

| ... | 参数转发 | 将给定方法的所有参数传递给新方法，无论它们是位置参数、关键字参数还是块参数。外部方法需要将参数定义为类似 `def outer(...)` 的形式，内部调用也必须使用三个点：`user.inner(...)`。 |

| {x:, y:} | 哈希快捷语法、简写哈希语法或“双关” | 通过仅引用键来向哈希字面量添加键/值对。值将来自当前绑定中与键同名的值。也适用于方法调用中的关键字参数。 |

| _1, _2 | 编号块参数 | 在块中，`_1` 到 `_9` 引用传递给该块的位置参数，第一个参数为 `_1`，第二个为 `_2`，依此类推。 |

| \1, \2 | 编号匹配捕获 | 在正则表达式中，可用于引用表达式中其他地方括号组捕获的文本，`\1` 为第一组，`\2` 为第二组，依此类推。 |

版权所有 © 2024, The Pragmatic Bookshelf.

# 附录 3：命令行基础

尽管 IDE 对 Ruby 提供了强大的支持，但你可能仍会花大量时间在系统的命令提示符下，也称为 shell 提示符或简称提示符。最流行的 IDE 也会在代码旁边的另一个窗口中提供自己的 shell 提示符。

## 命令提示符

如果你是 Linux 用户，可能已经熟悉命令提示符。如果还没有桌面图标，可以查找名为 `Terminal` 或 `xterm` 的应用程序。

在 macOS 上，运行“应用程序” → “实用工具” → `Terminal.app`。（我们也推荐在 macOS 上使用出色的 iTerm2^([[53]](#f_0254.xhtml_FOOTNOTE-53))。）

在 Windows 上，你可以安装 Windows Subsystem for Linux^([[54]](#f_0254.xhtml_FOOTNOTE-54))，获得一个行为类似于 Linux 或 MacOS shell 的 shell，或者你可以使用默认的 Windows Power Shell，正如我们将看到的，它的行为略有不同。在 Windows 上，我们建议安装 Windows Terminal ([`docs.microsoft.com/en-us/windows/terminal/install`](https://docs.microsoft.com/en-us/windows/terminal/install))，这使得使用其他 shell 类型更容易。

运行应用程序时，会弹出一个相当空的窗口，其中包含一个横幅和一个提示符。尝试在提示符下输入 `echo hello` 并按 Enter（或 Return，取决于你的键盘）。你应该会看到 `hello` 被回显，并且应该出现另一个提示符。

## 文件夹、目录和导航

如果你习惯于使用 GUI 工具（如 Windows 上的资源管理器或 MacOS 上的 Finder）来导航文件，那么你会熟悉文件夹的概念——硬盘上可以存放文件和其他文件夹的位置。

当你在命令提示符下时，可以访问相同的文件夹。但在提示符下，这些文件夹通常称为目录（因为它们包含其他目录和文件的列表）。这些目录被组织成严格的层次结构。在基于 Unix 的系统（包括 macOS 和 WSL）中，有一个顶级目录，称为 `/`（正斜杠）。在普通 Windows 上，系统上的每个驱动器都有一个顶级目录，因此你会在 `C:\`（驱动器字母 `C`、冒号和反斜杠）找到 `C:` 驱动器的顶级目录。

文件或目录的路径是从顶级目录到达它所需遍历的目录集合，后跟文件或目录本身的名称。此名称中的每个组件由正斜杠（在 Unix 上）或反斜杠（在 Windows 上）分隔。例如，如果你将项目组织在顶级目录下的 `projects` 目录中，并且 `projects` 目录有一个用于你的 `time_planner` 项目的子目录，那么 `README` 文件的完整路径在 Unix 上是 `/projects/time_planner/readme.txt`，在 Windows 上是 `C:\projects\time_planner\readme.txt`。

### 目录名和文件名中的空格

操作系统允许你创建名称中包含空格的文件夹。这在 GUI 级别工作时很棒。但是，从命令提示符下，空格可能很麻烦，因为解释你输入的 shell 会将文件和文件夹名称中的空格视为参数分隔符，而不是名称的一部分。你可以解决这个问题（通常通过将整个文件名放在引号中），但通常不值得麻烦。如果你正在创建新的文件夹和文件，最简单的方法是避免在名称中使用空格。

要导航到目录，请使用 `cd` 命令。（因为 Unix 提示符因系统而异，我们这里只用一个美元符号表示它。）

```
$ cd /projects/time_planner (on Unix)
C:\> cd \projects\time_planner (on Windows)
```

在 Unix 系统上，父目录表示为 `..`（两个点），当前目录是 `.`（单个点）。因此，`cd ..` 会带你上一级，`cd ..\..` 会带你上两级。（一些 Unix shell 程序有更多可用的快捷方式。例如，在 ZShell 中，`cd -` 会带你回到上一个目录。）

在 Unix 系统上，你通常不想创建顶级目录。相反，Unix 为每个用户提供自己的主目录。因此，如果你的用户名是 `dave`，你的主目录可能位于 `/usr/dave`、`/home/dave` 或 `/Users/dave`。在 shell 提示符下，特殊字符 `~`（单个波浪号）代表你的主目录路径。你始终可以使用 `cd ~` 更改目录到你的主目录。

要找出你当前所在的目录，可以输入 `pwd`（在 Unix 上）或在 Windows 上输入 `cd`。例如，在 Unix 上你可以输入：

```
$ cd /projects/time_planner
$ pwd
/projects/time_planner
$ cd ~
$ pwd
/Users/dave
```

在 Windows 上，命令类似：

```
C:\> cd \projects\time_planner
C:\projects\time_planner> cd \projects
C:\projects> cd %userprofile%
```




在 Unix 系统中，你可以使用 `mkdir` 命令在当前目录下创建一个新目录：

| | `$ cd /projects` |
| | `$ mkdir expense_tracker` |
| | `$ cd expense_tracker` |
| | `$ pwd` |
| | `/projects/expense_tracker` |

请注意，要切换到新目录，你只需提供相对于当前目录的名称即可，无需输入完整路径。

我们建议你创建一个名为 `pickaxe` 的目录，用于存放你在阅读本书时编写的代码：

| | `$ mkdir ~/pickaxe`（在 Unix 上） |
| | `C:\> mkdir \pickaxe`（在 Windows 上） |

养成在开始工作前切换到该目录的习惯会很有帮助：

| | `$ cd ~/pickaxe`（在 Unix 上） |
| | `C:\> cd \pickaxe`（在 Windows 上） |

#### 脚注

[[53]](#f_0253.xhtml_FNPTR-53)

[`iterm2.com`](https://iterm2.com)

[[54]](#f_0253.xhtml_FNPTR-54)

[`learn.microsoft.com/en-us/windows/wsl/about`](https://learn.microsoft.com/en-us/windows/wsl/about)

版权所有 © 2024, The Pragmatic Bookshelf.

# 附录 4

## Ruby 运行时

Ruby 代码通过解释器转换为可执行代码。当前的默认解释器称为 YARV（Yet Another Ruby VM），自 Ruby 1.9 起成为标准，取代了最初的解释器，该解释器被称为 CRuby 或 MRI（Matz's Ruby Interpreter）。实际上，你仍然会看到 CRuby 和 MRI 这两个名称与 YARV 互换使用，指代当前版本的解释器。

解释器在将 Ruby 代码转换为机器码时会做出数十种选择，例如如何存储对象、如何将对象与其方法关联等等。这些选择中的每一个都会对 Ruby 的运行时性能产生影响。

并非所有 Ruby 的使用场景都相同。一次性脚本可以优化为快速启动，即使这可能会导致后续性能问题——因为短脚本可能没有“后续”。相反，长时间运行的 Web 服务器可能愿意牺牲更长的启动时间，以换取后续更好的性能。

目前有多种 Ruby 解释器选项可供选择。其中一些，如即时编译器，是核心 Ruby 自带的选项。另一些，如 TruffleRuby，是第三方解决方案，具有不同的速度特性。还有一些，如 JRuby，还能让 Ruby 访问其他运行时库。

让我们来逐一了解各种可用的解释器。

## 即时编译器

历史上，计算机语言以两种不同的方式进行翻译。一种语言可能使用编译器将程序代码直接转换为机器语言。这种编译发生在代码执行之前的单独步骤中，并生成机器语言产物。当需要运行代码时，运行的是机器语言版本，而原始源代码则不再使用。

Ruby 通常使用一种称为解释器的不同工具。解释器在运行时将源代码转换为机器语言，通常不会创建中间机器语言产物。在解释型语言中，你通常在运行时使用原始源代码。

话虽如此，编译器和解释器之间的界限是模糊的。一种常见的技术（Java 等语言使用）是先编译成与机器无关的字节码，然后使用特定于机器的运行时解释器来执行代码。这种技术的一个优点是，翻译中特定于机器的部分被最小化，使得将语言移植到不同的操作系统更容易。（事实上，YARV 在内部于运行时编译成字节码，然后再进行解释，但这个字节码版本通常仅供内部使用。）

另一种模糊这种区别的方式是使用即时编译器（JIT）。JIT 编译器在运行时运行，开始时作为解释器，但随后可以在执行过程中将频繁使用的代码从 Ruby 的字节码编译为机器码。通常，这会增加初始启动成本，因为有额外的编译步骤，但如果代码的某些部分在长时间运行的进程中被反复执行，机器编译版本最终会更快。

Ruby 附带了两种不同的 JIT 实现：RJIT 和 YJIT。

### RJIT

RJIT——其中的“r”代表“ruby”——是 Ruby 3.3 中添加的 JIT 编译器的 Ruby 实现。旧版本的 Ruby 有一个不同的 JIT 实现，称为 MJIT。你可以通过在调用 Ruby 时使用 `--rjit` 来启用 RJIT：

| | `$ ruby options.foo --rjit` |

RJIT 旨在作为实验性功能，不适用于生产代码。

RJIT 会监视代码中频繁调用的方法，并编译它认为使用率高的方法。RJIT 是用纯 Ruby 编写的。

从你作为 Ruby 开发者的角度来看，RJIT 的运行方式应该与 YARV 相同，但会带来某种性能提升。具体提升多少取决于你的应用程序参数（而且目前可供选择的可靠 Ruby 3.3 基准测试并不多）。

一些命令行选项可以改变 RJIT 的工作方式；但其中大多数是用于测试目的，如果你实际上是在开发 RJIT，而不仅仅是编写 Ruby：

| `--rjit-call-threshold=num` | 指定触发 RJIT 编译所需的方法调用次数。默认值为 10。 |
| `--rjit-exec-mem-size=num` | RJIT 中可执行内存块的大小，默认值为 64。 |
| `--rjit-stats` | 允许收集 RJIT 统计信息。 |

### YJIT

Ruby 附带的第二个 JIT 编译器采用了截然不同的编译方法。YJIT（yet another Yet Another 的缩写）本身就是一个完整的编译器，从 Ruby 3.2 开始，它也是用 Rust 实现的。YJIT 使用一种称为“惰性基本块版本化”的机制进行编译，这意味着它基于比方法更小的代码块（如循环）来编译代码段。

YJIT 还利用运行时类型信息来优化已知类型的编译。如果它看到一段代码是用整数值调用的，它将为整数值优化编译步骤。如果该代码段经常被不同类型的值调用，则会生成不同的编译代码。这就是基本块版本化中的“版本化”部分——YJIT 根据输入值为代码块创建不同的编译版本。“惰性”部分在于 YJIT 只在运行时动态看到代码块时才为其生成版本。这种组合意味着 YJIT 可以在不牺牲 Ruby 灵活性的前提下生成快速的编译代码。

YJIT 随 Ruby 一起安装，前提是你的计算机上安装了 Rust 语言版本 1.58 或更高版本。Rust 安装说明可在 [`www.rust-lang.org/tools/install`](https://www.rust-lang.org/tools/install) 找到。

可以通过在调用时添加 `--yjit` 将 YJIT 作为 Ruby 运行时的一部分执行：

| | `ruby options.foo --yjit` |

也可以通过将环境变量 `RUBY_YJIT_ENABLE` 设置为 `true` 来启用 YJIT。

使用 YJIT 可以为长时间运行的进程提供显著的性能提升。因为 YJIT 只在方法被重复调用多次后（默认是 30 次）才进行编译，所以你可能不会在较短的脚本或单元测试中看到好处。当前 Rust 版本的 YJIT 是全新的，因此可供参考的用例不多，但一项早期测试表明，使用 YJIT 可以使基准测试性能翻倍。^([[55]](#f_0260.xhtml_FOOTNOTE-55))

YJIT 还有一些额外的命令行选项，可以调整其行为，并在你实际开发 YJIT 本身时允许获取更多调试信息。请注意，某些调试信息依赖于编译为生成 YJIT 统计信息的 Ruby 版本。



| `--yjit-call-threshold=num` | 一个方法在被 YJIT 通过编译优化之前被调用的次数。默认值为 30。 |

| `--yjit-exec-mem-size=num` | 专用于可执行代码的内存大小，单位为 MiB。默认值为 128。 |

| `--yjit-greedy-versioning` | 如果设置，将启用贪婪版本控制模式，这可能会增加编译代码的大小。 |

| `--yjit-max-versions=N` | YJIT 将为不同的类型信息生成的编译代码块的最大版本数。默认值为 4。 |

| `--yjit-stats` | 如果启用，将在程序结束时显示关于 YJIT 使用情况的统计信息。 |

| `--yjit-trace-exits` | 当 YJIT 退出编译模式时，生成堆栈跟踪。同时启用`--yjit-stats`。 |

## TruffleRuby

现在，我们从随 Ruby 虚拟机一起发行的运行时引擎，转向在各种其他环境中运行的 Ruby 实现。总的来说，这些实现以滞后于 Ruby 新特性以及限制访问 Ruby 生态系统（因为并非所有 gem 都能在其他环境中运行）为代价，提供了性能改进。

GraalVM^([[56]](#f_0260.xhtml_FOOTNOTE-56))是一个用 Java 实现的虚拟机环境，旨在成为一个高性能、跨语言的虚拟环境。TruffleRuby，^([[57]](#f_0260.xhtml_FOOTNOTE-57))由 Chris Seaton 创建，是一个构建在 GraalVM 之上的 Ruby 实现。TruffleRuby 提供了相对于标准 Ruby 实现非常高的性能，但它与标准 Ruby 并非完全兼容。

如果你使用 Ruby 版本管理器来安装 Ruby，它很可能将 TruffleRuby 作为其可下载选项之一。本书推荐的`rbenv`以及其他常用的版本管理器如 RVM、asdf 和 chruby 都是如此。当前版本是 23.1.1，但新版本会定期发布。

在`rbenv`中，你可以像安装任何其他 Ruby 实现一样安装 TruffleRuby（`rbenv install truffleruby-23.1.1`或`rbenv install truffleruby+graalvm-23.1.1`）。在默认版本中，TruffleRuby 已经被编译为本地可执行文件。`+graalvm`版本在运行时运行在 Graal Java 虚拟机内，就像任何其他 Java 应用程序一样。GraalVM 版本以牺牲一些短期性能为代价，提供了与其他语言工具更好的兼容性。TruffleRuby 团队建议对于运行时间较短的程序、内存使用较少或任何启动时间很重要的情况使用本地配置。对于需要更好性能的长期运行进程，推荐使用 GraalVM 版本。

一旦你安装了 TruffleRuby，它的运行方式与常规 Ruby 相同。所有适用于普通 Ruby 的 CLI 命令都适用，除了那些涉及 TruffleRuby 中不存在的 JIT 编译器等内容的命令。

TruffleRuby 的一个很棒的特性是它尝试用 Ruby 重新实现核心库。（主运行时中的大部分核心库是用 C 编写的。）其理念是 TruffleRuby 将核心用 Ruby 编写会更好，因为可以使用相同的优化，而不是将其外包给名义上更快的语言。你可以在[`github.com/oracle/truffleruby/tree/master/src/main/ruby/truffleruby/core`](https://github.com/oracle/truffleruby/tree/master/src/main/ruby/truffleruby/core)找到这些定义，它们有助于理解 Ruby 的一些核心方法是如何工作的。

使用第三方 Ruby 运行时的一个缺点是不能保证与当前版本的 CRuby 兼容。TruffleRuby 22.3.0 基于 Ruby 3.2.2，根据一项 Ruby 运行时比较，^([[58]](#f_0260.xhtml_FOOTNOTE-58))它通过了 97%的`ruby-spec`测试套件，大多数失败与 CLI 或语言中的边缘情况有关。如果你打算在你的应用程序中尝试使用 TruffleRuby，你应该有良好的测试覆盖率，并确保 TruffleRuby 通过你的测试。

TruffleRuby 可以提供显著的性能改进。一组基准测试^([[59]](#f_0260.xhtml_FOOTNOTE-59))表明比 Ruby 3.1 快六倍，虽然 Ruby 3.2 稍快一些，但对于特别注重性能且不依赖于 TruffleRuby 无法处理的那些 Ruby 部分的长期运行进程，TruffleRuby 似乎值得考虑。

## JRuby

JRuby 是较早且更成熟的 Java 运行时版本的 Ruby。在落后于核心 Ruby 几年之后，2022 年 11 月的发布（JRuby 9.4）使 JRuby 与 Ruby 3.1 持平，预计很快将支持 Ruby 3.2。在撰写本文时，JRuby 的支持存在一些重大限制。

*   Ruby 的线程构造没有完全支持，特别是 Ractors 和线程调度器还不支持。但你可以与 Java 线程安全数据进行互操作。

*   此版本的自述文件说“几乎实现了 CRuby 的 NEWS 文件中的所有功能。”同样，我们建议如果你考虑切换到 JRuby，请确保你的测试继续运行。

*   Rails 对大多数数据库的支持不完整。

所有这些方面的改进都在进行中，到你阅读本文时，情况可能已经改善。

JRuby 也可以通过大多数 Ruby 版本管理器获得，如果你一直遵循本书的默认设置，`rbenv install jruby-9.4.4.0`就可以完成安装。你也可以在[`www.jruby.org/download`](https://www.jruby.org/download)获取独立的下载安装程序。对于独立版本，你需要安装 Java 标准版运行时^([[60]](#f_0260.xhtml_FOOTNOTE-60))，但你的计算机很可能已经安装了一个。

你可以使用安装的独立 JRuby 通过`jruby <filename>`运行文件，并且可以通过`jirb`运行`irb`。如果你使用`rbenv`安装它，那么常规的`ruby`和`irb`命令就可以工作。在独立模式下，如果你运行基于 Ruby 的命令行工具如`rake`，建议使用`jruby -S <COMMAND>`以确保 JRuby 实际执行该命令。

编译为 C 的 Ruby gem 无法与 JRuby 一起工作。

使用 JRuby 时，你可以导入 Java 类路径中的任何 Java 库。如果你在文件中添加`require "java"`，你可以通过完全限定的类名访问 Java 类。JRuby 会将 Ruby 风格的下划线方法名转换为 Java 风格的驼峰命名法，因此调用`JavaClass.do_a_thing`将引用 Java 方法`doAThing`。同样，Java 的 getter 和 setter 将被转换为 Ruby 的 getter 和 setter 方法，因此`JavaClass.getFoo()`和`JavaClass.setFoo()`将可以作为`instance.foo`和`instance.foo = value`访问。JRuby 会将 Ruby 字符串、布尔值和数字转换为相应的 Java 类型，反之亦然。数组需要调用`to_java`方法才能来回传递。有关完整细节，请参阅 JRuby^([[61]](#f_0260.xhtml_FOOTNOTE-61))文档。

如果你能够使用 JRuby，意味着你的代码符合 Ruby 3.1 并且不使用使用原生 C 代码的 gem（如 Nokogiri），你可以获得显著的（两到三倍）性能提升。如果你在一个已经有 Java 后端的环境中工作，访问 Java 库和资源可能是一个巨大的优势。（不过要小心：我们中的一人曾经参与过一个 JRuby 项目，该项目有两个`User`类，它们都支持同一个数据库表，一个使用 Ruby 和 ActiveRecord，另一个使用 Java 和 Hibernate。这并没有帮助。）

## mRuby

mRuby（极简 Ruby）是官方 Ruby 的一个分支，由许多相同的开发者领导。它实现了 Ruby 的一个子集，旨在最小化内存占用，并用于嵌入到 C 程序中，例如在内存可能紧张的设备中。其理念是允许硬件开发者将 Ruby 作为脚本语言使用。



你可以通过 Ruby 版本管理器（`rbenv install mruby-3.1.0`）来安装 `mRuby`，也可以从下载站点独立安装。^([[62]](#f_0260.xhtml_FOOTNOTE-62)) 如果通过版本管理器安装，你可以使用 `ruby` 命令来运行它；如果独立安装，则使用 `mruby` 命令。

## 其他运行时

其他正在开发中、使用不多或已被放弃的 Ruby 运行时尝试。

### Artichoke Ruby

Artichoke Ruby 是一个尝试用 Rust 构建符合 CRuby 规范的 Ruby 运行时的项目。目前处于预生产阶段。

### Opal

Opal 是一个将 Ruby 编译为 JavaScript 的编译器。

### MagLev

MagLev 是一个构建在 GemStone Smalltalk 运行时之上的 Ruby 运行时。自 2016 年以来，其开发活动似乎非常少。

### Rubinius

Rubinius 是一个尝试用 Ruby 构建 Ruby 运行时的项目，部分目的是用作参考实现。自 2020 年以来，其开发活动似乎很少。

### Iron Ruby

Iron Ruby 是一个 .NET 平台的 Ruby 实现，自 2011 年以来似乎开发活动很少。

#### 脚注

[[55]](#f_0256.xhtml_FNPTR-55)

[`www.solnic.dev/p/benchmarking-ruby-32-with-yjit`](https://www.solnic.dev/p/benchmarking-ruby-32-with-yjit)

[[56]](#f_0257.xhtml_FNPTR-56)

[`www.graalvm.org`](https://www.graalvm.org)

[[57]](#f_0257.xhtml_FNPTR-57)

[`www.graalvm.org/ruby`](https://www.graalvm.org/ruby)

[[58]](#f_0257.xhtml_FNPTR-58)

[`eregon.me/rubyspec-stats`](https://eregon.me/rubyspec-stats)

[[59]](#f_0257.xhtml_FNPTR-59)

[`eregon.me/blog/2022/01/06/benchmarking-cruby-mjit-yjit-jruby-truffleruby.html`](https://eregon.me/blog/2022/01/06/benchmarking-cruby-mjit-yjit-jruby-truffleruby.html)

[[60]](#f_0258.xhtml_FNPTR-60)

[`www.oracle.com/java/technologies/downloads`](https://www.oracle.com/java/technologies/downloads)

[[61]](#f_0258.xhtml_FNPTR-61)

[`github.com/jruby/jruby/wiki/CallingJavaFromJRuby`](https://github.com/jruby/jruby/wiki/CallingJavaFromJRuby)

[[62]](#f_0259.xhtml_FNPTR-62)

[`mruby.org/downloads`](https://mruby.org/downloads)

版权所有 © 2024, The Pragmatic Bookshelf.

# 附录 5

Ruby 的变化

在本书的大部分内容中，我们假设你使用的是最新的 Ruby 版本，即 3.3 版。除少数例外，我们不会特别说明某个特性是何时加入 Ruby 的，因为我们发现这会使正文更加混乱。

本附录涵盖了本书中提到的 Ruby 特性所涉及的变化。每个版本还有更多变化，其中许多与核心库和 gem 方法有关，本书并未涵盖。Ruby 的文档^([[63]](#f_0273.xhtml_FOOTNOTE-63)) 列出了自 1.8.7 以来每个版本新增的内容。由 Victor Shepelev 维护的 Ruby Evolution 网站^([[64]](#f_0273.xhtml_FOOTNOTE-64)) 包含了更多关于这些变化的细节。本附录仅用于告诉你主要变化首次出现的版本，从 2.0 版开始。（更早的版本由本书的先前版本涵盖，并且使用了不同的编号方案。）

## 版本 2.0

*   引入了 `Module#prepend`。

*   默认源编码更改为 UTF-8。

*   添加了 Refinements（细化）。

*   添加了关键字参数，但始终需要默认值，并且内部实现仍与位置参数重叠。

*   添加了 `%i` 作为符号列表的分隔符。

*   添加了惰性枚举器。

*   添加了 `to_h` 和 `Kernel#Hash` 作为转换为 Hash 对象的约定。

*   添加了 `TracePoint`。

*   数值被冻结。

## 版本 2.1

*   现在允许没有默认值的关键字参数。

*   `def` 现在返回方法的符号名称。

*   添加了有理数和复数的字面量语法。

*   `Array` 和 `Enumerable` 获得了默认的 `to_h`。

## 版本 2.2

*   添加了方法 `Object#itself`，返回接收者对象。

*   允许不寻常的符号作为 Hash 键，以带尾随冒号的字符串形式表示，如 `{"unusual symbol": 1}`。

## 版本 2.3

*   添加了安全导航操作符 `&.`。

*   `Array`、`Hash` 和 `Struct` 添加了 `dig` 方法。

*   添加了带 `~` 的 Heredoc，可移除前导空格，允许缩进文本。

*   添加了 `Hash#to_proc`。

## 版本 2.4

*   在顶层使用 `return` 会退出程序。

*   所有整数现在都属于 `Integer` 类。以前，较小的整数是 `Fixnum`，较大的整数是 `Bignum`。

*   添加了正则表达式匹配的布尔方法 `match?`。

*   Refinements 可以在 `send` 和 `Symbol#to_proc` 中使用。

## 版本 2.5

*   Structs 可以用关键字初始化。

*   允许在块内进行异常 rescue。

## 版本 2.6

*   添加了 `Object#then` 以允许链式函数调用。

*   允许没有结束值的范围。

## 版本 2.7

*   添加了对模式匹配的实验性支持。

*   块现在支持编号参数来匹配位置参数，如 `[1, 2, 3].map { _1 * _1}`。

*   安全概念被弃用。本书未涵盖它们，但上一版涵盖了。

*   私有方法现在可以使用 `self` 作为接收者访问。以前，这是一个错误。

*   关键字参数和位置参数在内部被区分，但旧的语义未被移除。

*   添加了使用 `...` 转发参数的能力。

*   添加了 `Enumerator#produce` 方法。

*   允许没有起始值的范围。

## 版本 3.0

*   类变量不再能在子类或包含的模块中被覆盖。

*   添加了单行“无尽”方法定义语法。

*   关键字参数和位置参数现在完全分离。以前，`def foo(*arg)` 会将关键字参数捕获到 `arg` 中。

*   添加了用于类型定义的 `RBS`。

*   通过模式匹配添加了向右赋值 `=>`。用于模式匹配的 `in` 操作符成为布尔检查。

*   添加了模式匹配的查找模式 `[*start, pattern, *rest]`。

*   使用 `...` 的参数转发现在允许在 `...` 之前指定特定参数。

*   添加了非阻塞 Fibers 和 Fiber 调度 API。

## 版本 3.1

*   模式匹配的 pin 操作符 `^` 允许使用带有符号标记的表达式和变量。

*   当关键字和哈希中的键已经是本地绑定中的名称时，可以省略其值。如果 `x` 有值，则可以写 `{x:}`。

*   块参数可以使用 `&` 匿名接收。

*   添加了 `Ractor`。

*   对 `IRB` 进行了重大更新。

*   对内部调试工具进行了重大更新。

## 版本 3.2

*   `Set` 被添加到核心库。

*   匿名的位置参数和关键字参数可以通过 `*` 和 `**` 传递。

*   `Data` 对象被添加到核心库。

*   `Struct` 不再需要 `keyword_init: true` 即可与关键字参数一起使用。

*   `YJIT` 的 Rust 实现被认为已达到生产就绪状态。

## 版本 3.3

*   添加了 `Prism` 解析器，作为处理 Ruby 代码解析的一种方式。

*   `MJIT` 被 `RJIT` 替代。

*   `YJIT` 获得了显著的性能改进。

*   在 Ruby 3.4 中，关键字 `it` 预计将被启用作为 `_1` 的同义词。在 Ruby 3.3 中，使用可能与此未来用法冲突的 `it` 将导致警告。

#### 脚注

[[63]](#f_0261.xhtml_FNPTR-63)

[`docs.ruby-lang.org/en`](https://docs.ruby-lang.org/en)

[[64]](#f_0261.xhtml_FNPTR-64)

[`rubyreferences.github.io/rubychanges/evolution.html`](https://rubyreferences.github.io/rubychanges/evolution.html)

版权所有 © 2024, The Pragmatic Bookshelf.

谢谢！

我们希望你喜欢这本书，并且你已经在思考接下来想学什么。为了帮助你更容易地做出决定，我们为你准备了这份礼物。

现在就访问 [`pragprog.com`](https://pragprog.com)，使用优惠券代码 `BUYANOTHER2024`，在你的下一本电子书上节省 30%。在禁止或限制的地区，此优惠无效。此优惠不适用于《The Pragmatic Programmer》电子书的任何版本。



如果您希望与世界分享您的专业知识，何不向我们提出一个写作创意呢？毕竟，我们许多最优秀的作者最初都和您一样，是我们的读者。高达 50%的版税、世界级的编辑服务以及您信赖的品牌，这一切让您毫无损失。立即访问 [`pragprog.com/become-an-author/`](https://pragprog.com/become-an-author/) 了解更多信息并开始创作。

我们感谢您一如既往的支持，并期待很快再次收到您的来信！

The Pragmatic Bookshelf

![images/Coupon.png](img/Coupon.png)

## 您可能感兴趣的…

*选择封面以获取更多信息*

### 使用 Rails 7 进行敏捷 Web 开发

![](http://pragmaticprogrammer.com/titles/rails7)

Rails 7 完全重新定义了创造卓越用户体验的含义，并提供了一种以极低复杂度实现单页应用所有优势的方法。Rails 7 将 Stimulus 和 Turbo 的 Hotwire 框架直接集成为新的默认设置，同时引入了热门的 import maps。其结果是一个功能如此强大的工具包，它允许单个开发者创建现代应用程序，并在此基础上构建有竞争力的业务。这正是过去的方式。

Sam Ruby

(474 页) ISBN: 9781680509298 $59.95

### Ruby 性能优化

![](http://pragmaticprogrammer.com/titles/adrpo)

您不必接受缓慢的 Ruby 或 Rails 性能。在这本全面的 Ruby 优化指南中，您将学习如何编写更快的 Ruby 代码——但这仅仅是开始。了解究竟是什么导致了 Ruby 和 Rails 代码运行缓慢，以及如何修复它。Alex Dymo 将引导您穿越内存和 CPU 优化、性能分析、测量、性能测试、垃圾回收和调优的险境。您会发现所有那些“困难”的事情其实并没有那么难，而您的代码运行速度将提升数个数量级。

Alexander Dymo

(200 页) ISBN: 9781680500691 $36

### Ruby 元编程（第 2 版）

![](http://pragmaticprogrammer.com/titles/ppmetr2)

编写强大、易于维护和修改的 Ruby 代码。通过元编程，您可以生成优雅、简洁且美观的程序。元编程曾经是 Ruby 专家的专属领域，现在所有级别的程序员都可以掌握。这本经过全面修订和更新的畅销书《Ruby 元编程》以通俗易懂的风格解释了元编程，并为您提供了一个实用的工具箱，帮助您写出有史以来最好的 Ruby 代码。

Paolo Perrotta

(276 页) ISBN: 9781941222126 $38

### Programming Ruby 1.9 & 2.0（第 4 版）

![](http://pragmaticprogrammer.com/titles/ruby4)

Ruby 是目前增长最快、最令人兴奋的动态语言。如果您需要快速交付可运行的程序，就应该将 Ruby 加入您的工具箱。本书是唯一一本完整涵盖 Ruby 1.9 和 Ruby 2.0（Ruby 的最新版本）的参考书。

Dave Thomas, with Chad Fowler and Andy Hunt

(886 页) ISBN: 9781937785499 $50

### Python 数据结构与算法常识指南（第 1 卷）

![](http://pragmaticprogrammer.com/titles/jwpython)

如果您认为数据结构和算法只是理论，那么您就错过了它们能为您的 Python 代码带来的好处。学习使用大 O 表示法，让您的代码运行速度提升数个数量级。从哈希表、树和图等数据结构中选择，以指数级提高代码效率。本书使用简单的语言和清晰的图表，使这个复杂的主题易于理解，无论您的背景如何。每章都包含实践练习，为您提供掌握日常工作中所需的数据结构和算法的实践信息。

Jay Wengrow

(502 页) ISBN: 9798888650356 $57.95

### 使用 JavaScript 进行文本处理

![](http://pragmaticprogrammer.com/titles/fkjavascript)

您可能认为正则表达式是文本处理的圣杯，但您确定自己不是在标准内置解决方案已经存在且效果更好的情况下强行使用它们吗？JavaScript 本身为程序员提供了出色的文本操作方法，了解如何以及何时使用它们将帮助您编写更高效、性能更好的代码。从从 API 提取数据到计算字数，以及介于两者之间的一切，探索如何为工作选择合适的工具，并每次都充分利用它。

Faraz K. Kelhini

(240 页) ISBN: 9798888650332 $51.95

### 从对象到函数

![](http://pragmaticprogrammer.com/titles/uboop)

使用函数式编程和 Kotlin 更快、更省力地构建应用程序。通过构建一个完整的应用程序来学习，从收集需求到交付遵循函数式编程原则的微服务架构。学习如何以函数式方式实现 CQRS 和事件溯源，以便更好地将领域映射到代码，并在整个应用程序生命周期中保持较低的变更成本。如果您对函数式编程感到好奇，或者正在努力将其付诸实践，本指南将帮助您通过组合小函数而不是创建臃肿对象来提高生产力。

Uberto Barbini

(468 页) ISBN: 9781680508451 $47.95

### Java 函数式编程（第 2 版）

![](http://pragmaticprogrammer.com/titles/vsjava2e)

想象一下编写读起来像问题陈述的 Java 代码，这种代码表达力强、简洁、易于阅读和修改，并且降低了复杂性。借助 Java 中的函数式编程能力，这并非幻想。本书将引导您从熟悉的命令式风格过渡到函数式编程的实践方面，并提供大量示例。应用您学到的技术，将高度复杂的命令式代码转换为优雅且易于理解的函数式风格代码。本版已更新至最新版本的 Java，包含四个新章节，涵盖错误处理、重构为函数式风格、数据转换和函数式编程惯用法。

Venkat Subramaniam

(274 页) ISBN: 9781680509793 $53.95

* * *
