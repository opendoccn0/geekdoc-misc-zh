# Perl 核心指南





- 提供解决实际编程问题的实用技术
- 涵盖文本处理、数据库操作、网络等多方面内容
- 同时特色介绍面向Web的Perl：CGI、与mod_perl集成的Apache、网站发布以及Web/数据库应用








献给我的父母

## 前言

自1992年初开始撰写本科毕业论文以来，Perl 一直是我首选的编程语言。这项工作的部分内容要求我使用一个名为 WAIS（广域信息系统）的系统，将10年的校园报纸档案放到互联网上。

为此项目，我购买了两本书：一本介绍了 `sed` 和 `awk`，即传统的 Unix 文本处理语言。第二本介绍了 Perl，当时它还相对较新。显然，Perl 比其他两个选项更为先进，于是我开始编写中小型 Perl 程序，使报纸能够在线访问。

自从大学毕业以来，我对 Perl 的偏爱显著增加。我在很大程度上依赖它来完成咨询工作以及许多个人项目。我能够快速编写出可运行的程序，而且互联网上有丰富的模块可用，这使 Perl 成为一个极佳的选择。

自从我第一次了解 Perl 以来，它已经大大成熟。现代版本支持面向对象编程、复杂数据结构、模块化代码以及优秀的诊断错误信息。Perl 现在几乎可以在所有操作系统上运行，并且许多操作系统都将其作为标准配备。Perl 在网站开发者中特别受欢迎，但它也可以用于构建图形用户界面、数据库客户端程序和网络应用程序。Perl 社区随着语言的发展而壮大，催生了数十个新闻组、邮件列表、书籍、杂志文章和网站。

### 如果你刚接触编程

与 Core 系列的其他书籍一样，*Core Perl* 不会教你如何进行编程。它旨在教你足够的 Perl 语法、函数和惯用法，以便你开始编写中级和高级程序。众多示例通常都有详细描述，以便你能将它们融入自己的程序中。我曾使用本书的草稿来培训自己的员工，并将他们的反馈纳入了最终成品中。

### 本书结构

本书分为三个部分：

- Perl 基础。我们考察 Perl 语法，从不同的主要数据类型（标量、数组和哈希）开始，然后快速进入引用和复杂数据结构。接着我们讨论许多内置函数和变量，以及如何使用正则表达式来处理文本。本书的这一部分以子程序、模块和面向对象语法的章节结束。

- 使用 Perl。Perl 拥有出色的处理文件、网络和关系数据库的设施。在本书的这一部分中，我们创建程序来练习所有这些特性，创建简单的网络客户端和服务器、解析文本，并使用 Perl 的数据库接口（DBI）。我们还讨论改进和修复程序的方法，包括"污染"机制、各种命令行标志和内置的 Perl 调试器。

- 万维网。Perl 是服务器端 Web 程序的绝佳且流行的选择。我们首先考察 CGI，这是一种古老但流行的生成动态内容的方法。我们还讨论 HTTP cookie、HTML/Perl 模板，以及如何在网站中整合关系数据库。最后一章介绍了用于 Apache 的 mod_perl 模块，以 Mason 基于组件的 Web 发布系统结束。

### 本书不涉及的内容

Perl 是一种丰富的语言，而且它每天都在继续发展。因此，没有一本书能够涵盖所有内容。以下是 *Core Perl* 不讨论的一些主题：

- **Tk 和图形用户界面（GUI）。** 你可以使用跨平台的 Tk 工具包用 Perl 创建 GUI。*Core Perl* 中的程序使用命令行（文本）界面，或者作为服务器端 Web 程序运行。

- **嵌入 Perl。** 可以将 Perl 放在 C 或 C++ 程序中。这一功能最好地体现在 `mod_perl` 中（见第17章），但 Oracle 和其他产品也在使用。*Core Perl* 不讨论这一主题，你可以在 `perlembed` 手册页中了解更多。

- **使用 XS 进行外部链接。** XS 允许 Perl 使用 C 语言库，并构成了许多重要 Perl 模块的核心，包括 DBI。我们在本书中不讨论 XS；如果你对这个主题感兴趣，请参阅标准的 `perlxs` 和 `perlxstut` 手册页。

- **编译。** Perl 程序传统上在调用时被编译。编译器将程序转换为"操作码"，然后由 Perl 解释执行。许多程序员希望有一个真正的 Perl 编译器，能够生成独立的预编译程序。这一目标仍然有些遥远，但 Perl 编译器项目正在稳步前进。*Core Perl* 不讨论编译，但你可以在 B 模块的文档中阅读更多关于这一主题的内容。

- **线程。** Perl 在 Unix 上成长起来，而 Unix 传统上使用多个进程。现代操作系统允许在进程内使用多个执行线程，这更为高效。线程在 Perl 中仍然是实验性功能，*Core Perl* 不讨论线程。不过，关于 Perl 线程的教程可以在在线的 `perlthrtut` 手册页中找到。

### 我是谁？

现在你已经对本书有了一些了解，让我介绍一下我自己：自1995年从美国搬到以色列以来，我一直从事网络和互联网咨询工作。从那时起，我参与了各种各样的项目，其中大多数涉及使用关系数据库的服务器端 Web 应用程序。自1996年1月以来，我为 *Linux Journal* 撰写每月的"At the Forge"专栏，在其中探讨与 Web 相关的技术和编程技巧。

在搬到以色列之前，我为惠普公司的医疗产品部门工作，将医院设备连接到数据库。我还为时代公司命途多舛的 Pathfinder 网站工作，帮助 *Fortune*、*Money* 和 *Sports Illustrated for Kids* 等杂志制作他们的初始网站。在这两份工作中，我都使用 Perl 来解决各种各样的问题，从分析错误日志到在数据库中存储个性化信息。

我还依赖 Perl 来处理个人项目。我编辑的 GNU Emacs FAQ 由一组小型 Perl 程序维护。我在为以色列城市莫迪因的居民维护的网站和邮件列表方面所做的工作也主要是用 Perl 完成的。当然，Perl 在这本书的制作过程中发挥了重要作用，包括将新草稿上传给我的编辑以及从手稿中提取程序片段。

### 致谢

我的朋友和家人都知道，这本书花了很长时间才完成。在此过程中，我学到了关于写作和编辑、Perl 和相关技术，以及一般编程语言的知识。我还学到了很多关于计算机图书出版行业的知识。

我要感谢 Prentice-Hall 公司"Core"系列的总编辑 Greg Doench，是他邀请我写这本书。我的策划编辑 Jim Markham 提供了有用的建议和写作技巧。最后，我的经纪人 Matt Wagner，他在 Waterside Productions 工作，教会了我写书时找个经纪人总是一个好主意。

*Core Perl* 的大部分内容都是用自由软件（有时称为开源软件）写成的。我使用了 Linux 操作系统、GNU Emacs 编辑器（包括其强大的"AUC-TeX"模式）、`ispell` 拼写检查器，以及 TeX 和 LaTeX 排版系统。那些创建、维护

本软件的文档理应得到我们的感谢，感谢他们制作并发行如此高质量的产品。

我要感谢 Larry Wall 以及其他投入大量时间改进 Perl、相关模块以及随附的大量免费文档的人们。

我还要感谢那些审阅了初稿的人们，他们指出了错误、不一致之处、不当的示例以及其他问题，希望这些问题随着时间的推移已经（我希望能！）被消除了。特别地，我要向 Asaf Bartov、Tas Bekman、Mark Birnbaum、Mark-Jason Dominus、Michael Faurot、D. Ben Gordon、Leonid Igolnik、Rouslan Krapkovsky、Gaal Yahas 和 Omer Zak 表示感谢。我从 MySQL 的作者 David Axmark 和 Michael "Monty" Widenius 那里获得了尤为详尽的评论。Uri Guttman 对本书的前半部分进行了系统而透彻的分析，Rob Kolstad 则对中间的一些章节发表了意见。Kyle Hayes 逐字审阅了初稿全文，并给出了极为有用的建议，即使我并非总是采纳。

Simon L. Garfinkel，一位我非常敬重其工作的朋友，值得特别感谢，因为他劝说我不要放弃，并且始终给予我支持。

感谢我的妻子 Shira Friedman-Lerner。在我们约会、订婚、筹备婚礼、购置公寓、适应婚后生活以及计划生下女儿 Atara Margalit 的整个过程中，她一直包容着这本书的存在，这证明了我们之间爱情的力量。我感激她极大的耐心，并期待着能有哪怕一天，我们不必再为"这本书"的进度而焦虑。

最后，我要感谢我的父母 Rabbi Barry Dov 和 Barbara Lerner、我的姐妹 Shulamit 以及我的兄弟 Avi，他们在每一步都给予了我鼓励。他们或许远在千里之外，但我每天都感受到他们的存在，并感激那些让我们保持紧密联系的技术。

## 勘误与更新

尽管我尽了最大的努力，但本书中无疑仍然存在一些错误。请将勘误发送至 `bugs@coreperl.com`；我会在 *Core Perl* 网站上发布更新，网址为 `http://www.coreperl.com`。

# 排版惯例

与大多数计算机书籍一样，*Core Perl* 使用不同的字体来表示不同类型的信息。本书使用 LATEX 排版，这是一套基于 Donald Knuth 的 TEX 排版系统的宏系统。

除了在本书大部分内容中使用的普通文本之外，*Core Perl* 还采用了若干排版惯例：

- **等宽字体**用于代码示例以及其他需要逐字输入字符的场景。该字体也用于表示变量和头部值、文本字符串以及程序名称。
- **无衬线字体**用于表示变量名、方法名、子程序名、包名、关键字、HTTP 头以及 HTTP Cookie。
- **小型大写字母**表示不应逐字输入的值，例如 TRUE 和 FALSE，以及键盘上的按键，例如 ENTER 和 ESC。
- *斜体*表示实际值的占位符。例如，*{min}* 表示你应该输入一个值来替代 *min*，而不是输入字面字符 **min**。

Perl 社区的信条之一是编程应该充满乐趣。如果本书能让你工作得更高效、更愉快，那我的使命就算完成了。

# 什么是 Perl？

## 本章主题

- 什么是 Perl？
- Perl 的优势和劣势是什么？
- Perl 的许可证与成本
- 获取支持
- 获取并安装 Perl
- CPAN 与 Perl 模块

# 第 1 章

Perl 1.000 由 Larry Wall 于 1987 年 12 月发布。自那以后，成千上万的人使用 Perl 编程，编写的程序从简单的系统管理脚本到复杂的终端用户应用程序不一而足。

本章提供一些关于 Perl 的背景信息，并介绍如何获取和安装最新版本。读完本章，你应该了解 Perl 的历史，理解其发行所采用的许可证，并且知道在需要时如何获取帮助。你还将了解如何从 CPAN（综合 Perl 归档网络）安装和更新 Perl 模块。

## 1.1 什么是 Perl？

Perl 是一种高级语言，让程序员能够专注于完成任务，而不会被细节所困扰。正如 Perl 创始人 Larry Wall 所说："简单的事情应该简单，困难的事情应该成为可能。"许多程序员偏爱 Perl，因为它能让他们快速轻松地编写程序。Perl 程序绝不应该崩溃，并且可以使用该语言内置的调试器进行检查。

# 第 1 章 什么是 Perl？（续）

本书聚焦于 Unix 版本的 Perl，但大多数程序无需修改即可在多种操作系统上运行，包括 Apple Macintosh 和 Microsoft Windows。有关更多信息，请阅读 perlport 文档（在第 1.6.2 节中介绍）。本书中的程序在运行 Red Hat Linux 6.2 的计算机上进行了测试。

理论上可以用 Perl 编写任何类型的程序。然而，该语言具有某些优势，使其特别适合某些应用领域：

- **文本。** Perl 能够自然且轻松地处理文本字符串，部分归功于强大的模式识别功能（参见第 5 章）。内置的匹配和替换运算符使其成为 Unix 系统管理员（参见第 13 章）和构建文本处理系统的人们最喜爱的语言。Perl 在 Web 开发者中也很受欢迎，他们每天都在创建和操作以超文本标记语言（HTML）和可扩展标记语言（XML）格式编写的文本文件。
- **文件。** Perl 能够轻松打开、读取和写入包含文本与二进制数据的文件（参见第 9 章）。有内置函数用于处理包含定长和变长字段的记录。Perl 还支持多种 DBM 文件，例如 Berkeley DB 和 GDBM（参见第 8.3.1 节）。
- **网络。** Perl 使得为 TCP/IP 网络编写客户端和服务器变得简单（参见第 10 章）。IO::Socket 模块只需几行代码就能创建客户端或服务器，而 libnet 库包含更多功能。此外，Perl 提供了 LWP（Web 编程库）来编写基于 HTTP 和 FTP 的应用程序。
- **内存管理。** Perl 处理内存管理问题，让你不必担心内存泄漏。与 Java 和 Lisp 类似，未使用的内存由 Perl 的垃圾回收器自动回收。
- **无指针。** Perl 没有指针，从而消除了许多难以追踪的崩溃和问题。Perl 确实支持引用，允许使用复杂的数据结构以及将子程序作为数据传递（参见第 2.8 节）。
- **快速应用开发。** 编写一个 Perl 程序通常比用其他语言编写类似程序花费更少的时间。这可以归因于 Perl 庞大的函数库、可用模块的数量和多样性，以及 Perl 程序中没有类型检查。开发时间更短，而且生成的代码通常相当简洁。
- **健壮性。** Perl 程序绝不应该崩溃。此外，Perl 提供了检查和捕获错误的功能，包括 Unix 信号。
- **调试器。** Perl 包含内置调试器，可以逐步执行程序并对其进行检查（参见第 13.4.2 节）。

对于有编程经验的人来说，学习 Perl 不应该很困难。Perl 也适合长期学习；你可以几乎立即开始编写实用的 Perl 程序，并随着时间的推移不断扩充你的函数库。

## 1.2 何时不应使用 Perl

当程序速度和体积是主要考虑因素时，Perl 可能不是合适的工具。因为 Perl 是用 C 编写的，Perl 程序永远不会比其 C 语言对应版本运行得更快。同时，许多项目不必要地强调执行速度，而程序员的时间和程序的可维护性才是更值得关注的问题。在判定 Perl 不适合这项工作之前，请权衡你的选择。

Perl 让程序员能够快速高效地工作。然而，代价是 Perl 可能会占用较多系统资源。话又说回来，Perl 的许多库和内置函数经过多年的精细调优，比大多数自行编写的解决方案更加高效。

Perl 不强制类型约束，允许你将同一个变量用于字符串、数字和对象。此外，如果你使用数字代替字符串或反之，Perl 永远不会报错。如果你想要强类型语言的安全性，Perl 是一个糟糕的选择。

Perl 的对象通常是开放的，实例变量和方法可以公开访问，但必须保持机密的部分则需要加以保护。由于程序在运行时编译，其源代码



也可用。阻止人们窃取 Perl 程序的是知识产权法律，而不是编译后的二进制文件。当然也有一些方法可以让 Perl 程序不那么容易被访问，但这些方法并不常见，而且比较笨拙。

## 1.3 Perl 的许可证

Perl 采用 GNU 通用公共许可证（GPL）及其自身的艺术许可证（Artistic License）双重授权。两者都是开源许可证，保障了你检查、修改、改进和重新分发 Perl 的自由。如果你分发的是经过修改的 Perl 版本，可以选择上述两种许可证中的任意一种适用于你的再分发版本。有人花钱购买 Perl，通常只是为了补偿分发者的互联网接入费用或 CD 制作成本，而不是为了语言本身。尽管理论上可以对 Perl 收费，但其许可证和在互联网上的可获取性使得这种情况不太可能发生。

与 GNU GPL 和艺术许可证相关的限制适用于 Perl 本身，而不是用 Perl 编写的程序。你的程序可以根据你认为合适的、更具限制性或更宽松的许可证进行分发。不过，Perl 程序通常也会采用 Perl 的两种许可证之一或两者兼用来发布。

## 1.4 Perl 版本与标准化

截至本文写作之时，Perl 最新的生产版本是 5.6.1。如果你的计算机运行的是更早的版本——特别是如果你仍在使用 Perl 4——那么你应该升级。每一个新版本的 Perl 都会修复内存泄漏、性能问题和跨平台兼容性问题，并增加新功能。Perl 的维护者们强调向后兼容性，因此为早期版本编写的软件在你升级后应该能够继续无修改地运行。

Larry Wall 仍然负责 Perl 的开发工作，尽管大部分工作已经移交给了 perl5-porters 邮件列表的成员。该列表作为错误报告与修复、新功能请求、文档更新以及 Perl 未来方向的中心论坛。一位被指定为 "pumpking" 的列表成员负责协调其他开发人员的工作，并最终决定何时发布新版本。Perl 的发布没有固定的时间表；当足够多的功能和错误修复被整合到一起时，新版本就会宣布并提供下载。目前有一项致力于制定和编写 Perl 6 规范的工作，但截至本文写作之时，这项工作仍处于早期阶段。

除了 Perl 本身之外，并不存在书面的 Perl 标准。也就是说，不同平台有不同的版本可用，而且每个版本的工作方式可能略有不同。如果你发现这类问题，那很可能是一个 bug，你应该使用 `perlbug` 报告它（参见 1.6.2 节）。

## 1.5 Perl 支持

由于 Perl 是由一个松散的开发者联盟开发和发布的，一些公司和个人拒绝使用它。毕竟，他们去哪里寻求培训和支持？如果 Perl 停止工作，谁来承担责任？

Perl 的许可证声明不承担任何保证责任，以防出现问题。但请考虑到，Perl 是由最深度使用它的人来维护的，这给了他们快速修复 bug 的动力。此外，Perl 的开源许可证意味着你可以自己修复 bug，或者雇人来为你修复。（如果你曾经阅读过软件许可证，就会知道商业产品同样会声明不承担任何责任，而且还不给你自己修复 bug 的自由。）

并不存在一个中心化的 Perl 支持组织。"认证 Perl 程序员" 的概念对于自由奔放的 Perl 社区来说是陌生的。不过，有许多技术娴熟的顾问可以提供这种付费服务。这类顾问可以培训 Perl 程序员、解答问题、修复源代码中的 bug。通过网络搜索或查阅 *The Perl Journal* 期刊，不难找到这样的顾问（事实上，本书作者就是其中之一）。Perl Mongers（http://www.pm.org）赞助了一个 "Perl 工作" 邮件列表，你可以通过它找到符合你需求的人选。

## 1.6 获取和安装 Perl

Perl 可以从 CPAN 获取，这是一个全球性的 Web 和 FTP 服务器网络。如果你的带宽和磁盘空间充足，可以考虑成为 CPAN 站点，详情请参见 http://www.cpan.org/。以下各节介绍如何从 CPAN 获取 Perl 源代码，并编译安装到 Unix 系统上。

如果你不熟悉大型 C 程序的编译，可以考虑从互联网下载预编译版本的 Perl。例如，Red Hat Linux 用户可以从 "RPM" 安装 Perl。http://www.perl.com 提供了指向适用于多种平台的 Perl 二进制版本的链接。

### 1.6.1 为 Unix 编译 Perl

你可以从任何 CPAN 镜像站获取当前的 Perl 发行版，镜像列表见 http://www.cpan.org。Perl 通常以名为 **stable.tar.gz** 的文件形式提供，位于 `src` 目录下。

> **CORE 提示**
>
> 从源代码编译和安装 Perl 意味着要编译 C 程序，这需要 **make** 和一个 **C 编译器**。开始前请确保两者都已具备。

Perl 的构建过程大部分是自动化的，即使对初学者来说也应该相对容易。不过，从源代码编译程序比安装二进制版本要困难，Perl 也不例外。在继续之前，你可能需要考虑寻求经验丰富的系统管理员的帮助。

下载 **stable.tar.gz** 后，用 GNU gunzip 解压缩，然后用 **tar** 打开生成的归档文件：

```
gunzip --verbose stable.tar.gz
tar -xvf stable.tar
```

> **CORE 提示**
>
> Perl 源代码相当庞大，解包后会创建许多新文件。如果这个过程需要几分钟，请不要感到惊讶。

你现在需要为特定平台配置源代码。用 **cd** 命令进入发行目录（例如 `perl-5.6.1`），然后运行 **Configure**：

```
./Configure
```

Configure 会询问关于你的操作系统和系统配置的问题，并相应地准备源代码。默认值通常是正确的，如果你不确定，直接按回车键即可。

Configure 的一个替代方案是 configure.gnu，这是一个自动配置程序。该程序会尝试猜出系统配置的正确答案，从而省去你亲自回答问题的麻烦：

```
./configure.gnu
```

> **CORE 提示**
>
> Configure 以大写字母 C 开头，而 configure.gnu 以小写字母 c 开头。

配置完成后，编译 Perl：

```
make
```

在较旧的计算机上，编译过程可能需要长达 30 分钟，所以如果最终等待了一段时间，也不必惊慌。编译完成后，使用附带的验证套件进行测试：

```
make test
```

如果通过了测试，你就可以安装新编译的 Perl 了。在大多数 Unix 系统上，你需要以 root 身份登录才能将其安装到默认目录。

```
make install
```

### 1.6.2 Perl 附带了什么？

Perl 附带了许多程序和文件：

- **perl** — Perl 编译器、解释器和调试器是一个名为 `perl` 的程序。本书假定 Perl 安装在 `/usr/bin/perl`。默认情况下，`Configure` 将 Perl 安装在 `/usr/local/bin/perl`，并从 `/usr/bin/perl` 建立符号链接。

- **perlbug** — `perlbug` 用于生成和发送关于主 Perl 发行版的错误报告。如果你是自己配置、编译和安装 Perl 的，并且确信你看到的行为是一个 bug，请使用 `perlbug` 报告。你的报告将发送给 perl5-porters，他们会调查这个问题。请不要犹豫；没有错误报告，问题可能会在很长一段时间内得不到修复。

如果你在预打包的（即二进制）Perl 发行版中发现了 bug，请向该发行版的维护者发送问题报告，而不是使用 `perlbug`。

- **perldoc** — `perldoc` 是 Perl 文档阅读器，用于显示以 Perl 的 POD（plain old documentation，普通旧文档）格式排版的文本（参见 6.5 节）。Perl 附带了大量的在线文档，包括许多示例程序、教程和注意事项。这些文档涵盖了 Perl 的每一个部分，包括进程间通信（`perlipc`）、正则表达式（`perlre`）、面向对象编程技术（`perlobj`）、调试（`perldebug`）以及在其他程序中嵌入 Perl（`perlembed`）。要查看完整列表，请输入 `perldoc perl`。文档中还包含了许多示例程序。

例如，你可以通过以下命令阅读 Perl 的正则表达式（参见第 5 章）：

```
perldoc perlre
```

`perldoc` 的 `-f` 标志用于显示单个内置函数的文档。例如，你可以阅读 split 函数的相关信息：

```
perldoc -f split
```

> **CORE 提示**
>
> `perldoc -f` 仅适用于内置函数，不适用于运算符（如 `eq`）或在模块中定义的任何内容。如果你使用 `perldoc -f` 找不到相关文档，可以考虑查看 `perldoc perlop` 或相应模块的文档。



## 1.7 从 CPAN 获取模块

**Perl FAQ** 关于 Perl 的常见问题解答（FAQ）列表在 Usenet 上已经分发多年，并且随着时间的推移而大幅增长。FAQ 提供了详尽的答案，包含在 Perl 发行版中，可以通过 `perldoc` 阅读：

```
perldoc perlfaq
```

阅读 FAQ 是提高 Perl 技能的好方法。在向 Usenet 或邮件列表提交问题之前，请先在 FAQ 中查找你的问题。

**标准 Perl 模块** Perl 最大的优势之一是拥有大量可用的模块。模块通过 CPAN 分发，但 Perl 发行版自带了每个人都应该拥有的“标准”模块。这些包括 `CGI`（用于编写 CGI 程序）、`IO::File`（用于处理文件，详见 9.3.6 节）以及 `File::Copy`（用于复制文件）。

由于许多模块会定期更新，Perl 的核心维护者试图将标准模块的数量保持在最低限度。请参阅 1.7 节，了解如何安装新模块以及更新现有模块。

每个 Perl 模块都附带自己的文档。此类文档可通过 `perldoc` 获取。例如，以下命令将显示关于 `IO::Filehandle` 的文档：

```
perldoc IO::Filehandle
```

**其他**杂项** Perl 自带了一些难以分类的文件。它包含 `cperl.el`，这是一种 Emacs Lisp 模式，使得使用 GNU Emacs 编辑器编写 Perl 变得格外简单。它还包含一些演示基本操作的示例程序，以及一套用于创建模块和文档的实用工具。

Perl 的许多强大功能体现在其模块中。从 CPAN 免费提供的数千个模块实现了各种各样的功能。在开始编写自己的模块（见第 6 章）之前，你应该了解如何从 CPAN 安装和升级模块。模块会定期更新（通常在 Perl 版本更新之间），是为系统添加功能的绝佳方式。

> **CORE Note**
>
> ActiveState 的 ActivePerl 软件包用户可以使用 PPM 程序安装模块。并非所有 CPAN 上可用的内容都能通过 PPM 获取。

### 1.7.1 手动安装 Perl 模块

安装或更新模块的传统方法是通过 FTP 从 CPAN 下载文件。虽然 `ftp.cpan.org` 几乎始终可用，但请尝试使用离你更近的 CPAN 镜像。这可以减轻 `ftp.cpan.org` 的负载，并可能缩短下载时间。

你可以通过模块名称、类别或作者的唯一 ID 从 CPAN 获取模块。要尝试这些不同的模块存档视图，请查看 CPAN 镜像上的 **modules** 目录。该目录包含三个子目录：`by-authors`、`by-category` 和 `by-module`。如果你确切地知道自己想要什么，那么 `by-module` 可能是获取它最简单的方法，因为它根据模块名称将模块放置在相应的目录中。如果你在为特定任务寻找模块，那么 `by-category` 可能是最好的方法。

> **CORE Note**
>
> 安装模块需要 `make` 命令，有时还需要 C 编译器。你可以从自由软件基金会（Free Software Foundation）下载这两者，网址为 http://www.gnu.org/。

获取模块后，通常可以按以下方式安装或更新：

**解压模块** 如果模块包含在一个名为 `Module-1.23.tar.gz` 的文件中，请使用 GNU `gzip` 和 `tar` 对其进行解压：

```
gunzip Module-1.23.tar.gz    # 解压缩模块存档
tar -xvf Module-1.23.tar     # 详细提取文件
```

**创建 Makefile** `tar` 将模块解压到一个命名适当的目录中，例如 `Module-1.23`。`cd` 进入该目录并为你的系统配置模块：

```
cd Module-1.23    # 进入模块目录
perl Makefile.PL  # 使用 Perl 创建 Makefile
```

此步骤要求你的系统上已经运行了 Perl。

**构建模块** 现在构建模块及其可能需要的任何文件：

```
make
```

> **CORE Note**
>
> 许多模块使用其他模块的功能，因此除非其他模块存在且已安装，否则无法正确安装。请密切关注你看到的任何错误消息。

**测试模块** 使用包含的测试套件检查模块是否正常工作：

```
make test
```

如果模块未能通过一项或多项测试，请检查原因。许多模块附带一个 README 文件，其中描述了模块以及常见的安装陷阱。如果在查阅文档并搜索网络后仍无法解决问题，请联系模块作者。尽可能完整地描述错误，以便作者修复 bug 并帮助他人。

**安装模块** 如果模块通过了测试套件，请安装它。执行最后这一步可能需要以 `root` 身份登录：

```
make install
```

如果安装成功，系统上的任何 Perl 程序都可以使用该模块。

### 1.7.2 更简单的 Perl 模块安装

标准 Perl 发行版中包含的 CPAN 模块可以自动处理大部分下载和安装过程。它还会跟踪模块版本，仅在需要时建议你升级模块。

要使用 CPAN，请以具有修改 Perl 安装权限的用户（通常是 root）身份登录。登录后，输入以下内容：

```
perl -MCPAN -e 'shell'
```

第一次使用 CPAN 时，系统会要求你描述系统的配置。Perl 通常能猜出程序位置的正确值，但在盲目按下回车键（ENTER）之前，请仔细检查它们。

然后你必须选择一个离你较近的 CPAN 镜像，选择一个大洲、一个国家，然后选择该国家境内的一个镜像。如果你选择多个 CPAN 镜像，CPAN 将按顺序尝试，直到其中一个成功为止。

CPAN 配置完成后，可以通过输入 `install` 后接模块名称来安装模块：

```
cpan> install Module
```

这将从 CPAN 下载模块，对其解压，并运行 `make`、`make test` 和 `make install`。如果模块未能通过任何测试，则不会被安装，不过你可以通过输入 `force install Module` 来覆盖此行为。

CPAN 最有用的功能是它能够搜索当前可用模块的列表。要在模块名称列表中搜索文本字符串，请使用 `i` 命令（搜索时忽略大小写）。例如，以下命令将显示所有包含字符串 `real` 的模块：

```
cpan> i /real/
```

`r` 命令（不带参数）将列出当前安装在你的系统上且有可用升级版本的模块。

## 1.8 本章小结

在本章中，我们简要回顾了 Perl 的历史、其许可证以及它的优缺点。我们还学习了如何从源代码安装 Perl，以及如何从 CPAN 获取模块。

在下一章中，我们将开始编写自己的程序，并探索 Perl 提供的不同类型的数据结构。

# 入门指南

## 本章主题

- 将 Perl 代码文件转换为可运行的 Perl 程序
- 语句和块
- 变量：标量、数组和哈希
- 引用
- 使用引用创建复杂的数据结构
- 词法变量和全局变量

# 第 2 章

在本章中，我们将开始编写简短且可运行的 Perl 程序，从简单的语句、块和内置函数开始。我们将花费大量时间研究 Perl 的不同类型变量（标量、数组和哈希）。

在 Perl 中定义复杂数据结构的关键是引用（reference），它类似于指针。我们将从多个角度研究引用，并探讨如何在程序中使用它们。

最后，我们将研究词法变量和全局变量的作用域。这些作用域之间的区别很容易理解，但在实际应用中可能会很棘手。

在本章结束时，你应该能够熟练地编写和执行小型 Perl 程序，创建复杂的数据结构，并能以 Perl 所倡导的高层思维方式思考问题。

## 2.1 基础程序

在计算机的 shell 提示符下输入以下内容并按下回车键：

```
perl -e 'print "The Eagle has landed!\n"'
```



## 2.2 编译器还是解释器？

初学者经常问 Perl 是编译器还是解释器。答案是：两者兼而有之。

`perl` 首先将你的程序编译成内部的 *opcodes*（操作码）。在编译阶段，Perl 会检查程序的语法基础，执行一些完整性测试，并在可能的情况下产生警告。Perl 编译器还会尽可能地优化你的程序。

一旦程序编译完成，Perl 解释器就会接管，执行每一个操作码。这被称为 *runtime*（运行时）或 *execution*（执行）阶段。因此，在这个阶段看到的任何错误都被认为是运行时错误。

Perl 的编译阶段通常在每次调用程序时发生。幸运的是，Perl 编译器的速度极快；在程序执行前，你无需等待太久地进行编译。事实上，Perl 编译器的工作速度如此之快，以至于许多初学者认为该语言仅仅是解释执行的。

在我们继续探索 Perl 之时，记住这两个阶段的区别至关重要。由于 Perl 非常灵活，可以在编译阶段执行代码，或者在运行时阶段编译并执行新代码。但这并没有消除两者的区别。相反，这意味着我们必须密切关注 Perl 给出的警告和错误消息，以确定其来源。

为了激活 Perl 的许多可选（但极其有用）的警告，请在程序的开头添加 `use warnings` 行。例如：

```
#!/usr/bin/perl

use warnings;

print "The Eagle has landed!\n";
```

因为这个程序没有做任何可疑或有问题的事情，所以当你运行它时，Perl 不会产生任何警告。

> **CORE Note**

在 5.6 版本之前，`use warnings` 是通过 `-w` 标志激活的。这现在仍然有效，但灵活性不如 `use warnings`。

> **CORE Debugging**

在所有的 Perl 程序中激活 `use warnings`，尤其是在开发期间。它将帮助你发现并消除问题。

## 2.3 语句和块

Perl 程序由语句和块构建。Perl 的 *statement*（语句）类似于英语中的句子，而 *block*（块）则类似于段落。

### 2.3.1 语句

最简单的 Perl 语句是空语句，仅由一个结尾的分号组成：

```
;
```

语句也可以是一个单一的常量值，以分号结尾：

```
"gazpacho";
```

常量可以是数字而不是字符串：

```
5;
```

一个更有用的语句是将值赋给变量：

```
$color = 'blue';
```

前一行代码将字符串 `blue` 赋值给全局变量 `$color`。正如预期的那样，该语句以分号结束。

语句可以包含任意数量的空白字符，这允许你将长语句拆分为多行。因此我们可以重写前面的语句：

```
$color =
'blue';
```

注释被 Perl 忽略，但对于程序维护至关重要，注释以井号 (`#`) 开始并延伸至行尾。例如：

```
$color = 'blue';	# Assign $color
```

一条古老的规则是，注释应该关注 *为什么*（why），而不是 *是什么*（what）。代码应该足够清晰，以表明正在发生什么；而注释应该表明你为什么要执行该任务。

### 2.3.2 块

块是一组语句的集合，置于花括号 (`{` 和 `}`) 之间。以下是一个简单的块：

```
{
    print "Hello\n";
}
```

块可以由任意数量的语句或块组成。你可以随时创建新块。因此，以下代码虽然有点奇怪，但是合法的：

```
{
    print "Big\n";
    {
        print "Bigger\n";
        {
            print "Biggest\n";
        }
    }
}
```

## 2.4 变量

C、C++ 和 Java 编译器必须预先知道哪些变量将包含整数，哪些将包含字符串，以及哪些将包含浮点数。在这些语言中，变量的类型在程序退出前不会改变。即使 Java 的 `String` 仅包含数字，它也不能直接用于计算。相比之下，Perl 不关心变量包含什么类型的数据。你可以使用变量存储任何你想要的值，Perl 会尽力妥善处理它。Perl 的数据类型（标量、数组和哈希）描述的是数据的组织方式，而不是存储的内容。标量包含单个值，数组包含多个标量，而哈希包含标量对。你可以通过变量名前面的符号轻松识别其类型：标量以 `$` 开头，数组以 `@` 开头，哈希以 `%` 开头。这起初看起来很混乱且令人困惑，但很快就会成为习惯。

### 2.4.1 变量名

变量名可以包含任意数量的字母、数字和下划线 (`_`)，只要它们以字母或下划线开头即可。大小写敏感，因此变量 `$value` 与 `$Value` 不同，而后者又与 `$VALUE` 不同。此外，一个程序可以同时操作一个标量 `$var`、一个数组 `@var` 和一个哈希 `%var`。请利用 Perl 允许长变量名的特点。不要将变量命名为 `$x` 或 `$i`，而应根据其含义进行描述，例如 `$monthly_payment`、`$successfully_retrieved` 或 `@incoming_messages`。恰当地使用长变量名可以使程序更容易理解。Perl 自带的 `perldata` 文档包含大量关于 Perl 数据类型的信息。

## 2.5 标量

标量包含单个值，例如字符串、整数或浮点数。标量的示例有 `$variable`、`$this_is_a_scalar` 和 `$a1`。如果标量包含一个数字（或以数字开头的字符串），它可以用于计算：

```
$scalar = 5;
print $scalar * $scalar;
```

这段代码使用 `=` 将值 `5` 赋给 `$scalar`。一旦赋值完成，`$scalar` 中之前的任何值都将丢失。

当我们给标量赋值时，会同时赋予它一个类型——整数、浮点数或字符串。因此，赋值 `'5'` 与赋值 `5` 是不同的。（请参阅 2.5.4 节和 3.4 节，其中有两个关于这可能带来麻烦的示例。）Perl 会在必要时自动将存储类型转换为所需类型，使我们能够像使用字符串一样使用整数，或像使用数字一样使用字符串。如果一个标量包含数字和非数字的混合体，那么直到第一个非数字字符之前的所有内容都被视为数字。

在激活警告的情况下，如果包含非数字字符的标量被用于数学上下文，Perl 会告知你：

```
#!/usr/bin/perl

use warnings;

$scalar = "5a";
print $scalar * $scalar, "\n"; # 打印 25，并伴随警告

$scalar = "a5";
print $scalar * $scalar, "\n"; # 打印 0，并伴随警告

$scalar = "5a6b";
print $scalar * $scalar, "\n"; # 打印 25，并伴随警告
```

为了使数字更易读，可以在通常放置逗号（或在某些欧洲国家习惯放置句点）的地方放置下划线 (`_`)：

```
1_234_567_890 # 对 Perl 来说，等同于 1234567890
```

### 2.5.1 使用标量

以下 Perl 程序 `scalar-assignment.pl` 分配并打印标量值：

```
#!/usr/bin/perl
# filename: scalar-assignment.pl

use warnings;
```



 24 第 2 章 入门指南

```
$value = "one"; # 将 $value 设置为字符串
print $value, "\n"; # 打印 "one" 和换行符

$value = 1; # 将 $value 设置为整数
print $value, "\n"; # 打印 "1" 和换行符

$value = "a"; # 将 $value 设置为字符串
print $value, "\n"; # 打印 "a" 和换行符

$value = 1.2345; # 将 $value 设置为浮点数
print $value, "\n"; # 打印 "1.2345" 和换行符
```

`scalar-assignment.pl` 产生以下输出：

```
one
1
a
1.2345
```

这段代码证明了 print 可以接收多个参数，并用逗号隔开。在 `scalar-assignment.pl` 中，每次调用 print 都有两个参数，第二个参数是换行符 `\n`。

### 2.5.2 使用标量

Perl 让我们能轻松地在字符串世界和数字世界之间切换。如果我们输入：

```
perl -e '$x=1; $y=2; print $x+$y, "\n";'
```

Perl 会打印 3，这符合我们的预期。我们可以通过将 + 替换为连接运算符 (.)，将 $x 和 $y 视为字符串而非数字：

```
perl -e '$x=1; $y=2; print $x.$y, "\n";'
```

Perl 将 $x 和 $y 视为字符串，打印出 12。Perl 的标量会根据需要自动增长或收缩，没有最大长度限制。Perl 的限制是由计算机内存决定的，而不是由语言本身决定的。

### 2.5.3 简单的变量插值

在双引号 ("") 内部，变量名会通过 *插值 (interpolation)* 被替换为其对应的值。例如：

```
#!/usr/bin/perl

use warnings;

# 获取一个 0 到 1,000 之间的随机整数
$raise = int rand 1000;

# 担任噩耗的传递者
print "Our sophisticated numerical techniques indicate\n";
print "that you should receive a raise of $raise dollars.\n";
```

该程序使用内置的 `rand` 函数获取一个 0 到 1,000 之间的随机浮点数（不包括 1,000 本身）。我们使用内置的 `int` 函数去掉非整数部分，并将结果整数赋值给 `$raise`。在我的计算机上执行该程序产生以下输出：

```
Our sophisticated numerical techniques indicate
that you should receive a raise of 416 dollars.
```

任何紧跟在 `$` 之后的合法变量名都被假定为标量，并被插值到双引号字符串中。如果变量不存在，Perl 会在现场创建它，并为其赋值为未定义值 `undef`（参见 2.5.9 节）。这个特性很方便，但在你更改或误写变量名时也可能引发意想不到的问题。`use warnings` 会在你无意中使用之前未定义的变量时提醒你。

如果想要字面地打印 `$`，可以通过在其前面加上反斜杠 (\) 来对其进行转义：

```
#!/usr/bin/perl

use warnings;

print "Our program uses \$foo as a variable.\n";
```

同样，通过反斜杠转义来处理双引号：

```
print "This is \"in quotes\".";
```

单引号 (') 与双引号类似，不同之处在于不会进行变量插值。除了 \ 和 ' 之外，所有内容都被视为字面量。要在单引号字符串中插入 '，请使用 \'。要插入 \\，请使用 \\\\。

你可以使用通用单引号运算符 q 来完全避免 \\。类似地，对于通用双引号，存在一个 qq 运算符。q 或 qq 后的第一个字符将成为分隔符，而不是 ' 或 "：

```
$string1 = q|hello, $foo|;   # 等同于 'hello, $foo'
$string2 = qq|hello, $foo|;  # 等同于 "hello, $foo"
```

Perl 字符串可以包含任何字符，包括换行符、控制字符和其他不可打印字符：

```
# 包含两个换行符，且没有插值变量
$single_quoted = q#hello,
$foo\n#;

# 包含一个换行符和一个插值变量
$double_quoted = qq!hello $foo!;
```

如果起始分隔符是 {、<、( 或 [，那么与其匹配的闭合分隔符将关闭该字符串：

```
$string1 = q{$foo};   # 字面量 $foo，等同于 '$foo'
$string2 = qq<$foo>;  # $foo 的值，等同于 "$foo"
```

### CORE 方法

qq 在 Web 应用程序中特别有用，因为这类程序的输出通常同时需要插值和双引号：

```
print qq{<input type="text" name="$foo">\n};
```

### 2.5.4 八进制数

Perl 假定任何以 0 开头的数字都是 8 进制的，称为 *八进制 (octal)*。你可以像赋值十进制数一样轻松地赋值八进制数：

```
$number = 01234;     # 赋值为十进制 668
```

Perl 始终使用十进制显示数字：

```
$dec = 72;
print "72 dec = $dec dec\n";

$oct = 072;
print "72 oct = $oct dec\n";
```

如果 Perl 在八进制数中检测到非八进制数字，将退出并报编译错误：

```
$dec = 78;
print "78 dec = $dec dec\n";

$oct = 078;
print "78 oct = $oct dec\n";
```

对 $oct 的赋值会导致一个致命的 "illegal octal digit" 编译错误。

任何标量值都可以使用 oct 函数被视为八进制数：

```
print oct(123), "\n";      # 等同于 0123，打印 83

$input = "500";
print oct($input), "\n"; # 等同于 0500，打印 320

$input = 583;
print oct($input), "\n"; # 等同于 0583，打印 5
```

当 oct 的参数包含非八进制数字时，它会产生一个警告（但不会以致命错误退出）。

28 第 2 章 入门指南

> **CORE 注记**
>
> 当 Perl 将字符串视为数字时，无论是否有前导 0，它都使用 10 进制。因此 0123 是八进制数，但 "0123" 不是。当输入是十进制数或字符串时，使用 oct 将其视为没有前导 0 的八进制数。但不要对带有前导 0 的八进制数使用 oct，因为该参数会先被转换为十进制数——你可能会被令人困惑的结果震惊：
>
> ```
> print 0123 * 1, "\n";       # 打印 83
> print '0123' * 1, "\n";      # 打印 123
> print "0123" * 1, "\n";      # 打印 123
> print oct("0123") * 1, "\n"; # 打印 83
> print oct(0123) * 1, "\n";   # 打印 0；等同于 oct(83)
> print oct(123) * 1, "\n";    # 打印 83
> ```

## 2.5.5 十六进制数

十六进制数的数字范围从 0 到 9，然后是 A 到 F（大写或小写）。以下是用十六进制从 0 数到 17 的方法：

0, 1, 2, 3, 4, 5, 6, 7, 8, 9, A, B, C, D, E, F, 10, 11

每个数字代表 16 的幂，因此十六进制 123 是 3×16⁰+2×16¹+1×16²，即 3 + 32 + 256 = 十进制 291。

如果任何数字以 0x 或 0X 开头，Perl 将其视为十六进制数：

```
print 0x123, "\n"; # 打印 291
print 0XAB5, "\n"; # 打印 2741
```

要将任意标量视为十六进制数，请使用 hex：

```
$hex1 = hex(123);        # 291
$hex2 = 0x123;            # 291，另一种方式
print "hex1 = $hex1, hex2 = $hex2\n";
```

## 2.5.6 数学运算符

Perl 不强制程序员在整数和浮点数之间做出选择。如果一个或多个参数是非整数，或者我们将一个整数除以另一个整数，它会自动切换到浮点模式。

### 基础算术

四个基本的数学运算符是 +（加）、-（减）、*（乘）和 /（除）。这些运算符具有你预期的优先级：表达式从左到右计算，乘法和除法在加法和减法之前执行。括号可以改变默认的运算顺序（参见 3.7 节）。例如：

```
$arg1 = 3;
$arg2 = 8.2;
$sum = $arg1 + $arg2;
$difference = $arg2 - $arg1;
$product = $arg1 * $arg2;
$quotient = $arg1 / $arg2;
```

所有这些运算符都可以与 = 结合使用，就像在 C 语言中一样。例如：

```
$account_balance = $account_balance - $taxes;
```

该行可以重写为：

```
$account_balance -= $taxes;
```

当空字符串 "" 被评估为数字时，它等同于 0。除法运算的余数被称为 *模 (modulus)*，可以通过 % 获取：

```
print 10 % 2, "\n";    # 打印 0
print 10 % 3, "\n";    # 打印 1
```

% 在判断一个数是否能被另一个数整除时非常有用：

```
print "You're even!\n" if ($number %2 == 0);
```

有关后缀条件语句的信息，请参阅 3.4.2 节。

`**` 执行幂运算。第一个参数是底数，第二个参数是指数。例如，以下代码行打印 $2^3$：

```
print 2**3, "\n"; # 打印 2 的立方
```

使用 log 获取自然对数（即使用底数 $e$），使用 exp 执行指数运算：

```
perl -e 'print log 100, "\n";'   # 打印 4.60517018598809
perl -e 'print exp 4.60517018598809, "\n";' # 打印 100
```



### 科学记数法

Perl 对非常大和非常小的数字使用科学记数法。例如：

```
perl -e 'print 2**60, "\n";' # Prints 1.152921054060865e+18
```

你也可以将科学记数法用作输入：

```
$val1 = "1.12589990684262e+15";
$val2 = $val1;
print $val1 * $val2, "\n"; # 2**50 * 2**50 = 2**100
```

### 取反

一元减号对数字取反：

```
$arg = 1234;

$arg = -$arg; # Flip it once
print "arg = '$arg'\n"; # Print the result

$arg = -$arg; # Flip it again
print "arg = '$arg'\n"; # Print the original number
```

指数运算的优先级比一元减号更高：

```
#!/usr/bin/perl

use warnings;

$answer = -2**10; # -1024; same as -(2**10)
print $answer, "\n";
```

使用括号可以改变优先级：

```
#!/usr/bin/perl

use warnings;

$answer = (-2)**10; # 1024
print $answer, "\n";
```

abs 函数返回数字的绝对值：

```
$price = -5.35;
print abs $price, "\n"; # Prints 5.35
```

### 三角函数运算符

Perl 自带许多三角函数运算符。这些运算符以弧度为单位进行计算，其中 $2\pi$ 弧度 $= 360°$。

sin 返回其参数的正弦值。以下代码打印 $45°$（即 $\pi/4$ 弧度）的正弦值：

```
$pi = 3.1415927;  # An approximation, of course
$degrees = 45;
$sine = sin ($degrees / ($pi * 2));
print "Sine = $sine\n";
```

cos 类似地返回余弦值。要得到正切值，可以用正弦值除以余弦值：

```
$tan = $sin / $cos;
```

第 6.4.1 节介绍了 Math::Trig 模块，该模块提供了一个 tan 子程序。

### 整数和浮点数

正如我们之前所见，int 函数会移除数字的浮点部分：

```
$random_number = rand 100;       # Get a random float
$random_int = int $random_number; # Remove the non-integer part
print $random_int, "\n";
```

我们可以将这些操作合并为一行代码：

```
$random_int = int rand 100;
print $random_int, "\n";
```

通过减去数字的整数部分，你可以得到其非整数部分：

```
#!/usr/bin/perl

use warnings;

$random_num = rand 100;
$random_int = int $random_num;
$random_frac = $random_num - $random_int;
print $random_frac, "\n";
```

### 2.5.7 自增和自减

Perl 允许自增和自减，类似于 C 语言。这是通过在变量名前或后放置 ++ 或 -- 来实现的。如果 ++ 或 -- 放在变量名之前，则值在表达式求值之前改变。如果 ++ 或 -- 放在变量名之后，则值在表达式求值之后改变。例如：

```
# Auto-increment
$new = $old++; ULE TDADEUU

### 2.5.8 特殊字符

NEWLINE 在双引号内用 \n 表示。其他特殊字符也有类似的昵称（见表 2.1）。

这些字符在双引号字符串中会被插值处理（参见第 2.5.3 节）。在单引号字符串中，它们被按字面意义处理，这意味着 \n 将被视为两个字面字符。

```
#!/usr/bin/perl

use warnings;

print 'foo\n', "\n";     # Prints literal 'foo\n', then newline
```

**表 2.1 特殊字符的昵称**

| 字符 | 描述 |
|---|---|
| \a | 警报铃（CONTROL-G） |
| \cx | 控制字符（CONTROL-x） |
| \e | ESCAPE（CONTROL-[） |
| \f | 换页符（CONTROL-L） |
| \n | 换行符（CONTROL-J） |
| \r | 回车符（CONTROL-M） |
| \t | 制表符（CONTROL-I） |
| \xxx | ASCII 码为八进制 *xxx* 的字符 |
| \xx | 十六进制码为 *xx* 的字符 |

### 2.5.9 undef

Perl 会在变量被提及时自动创建它们。这些变量默认被赋予 `undef` 值，表示它们不包含任何值。`undef` 不等于空字符串或 0。然而，如果 Perl 被迫在表达式中使用一个未定义的值，它会根据情况提供空字符串或 0：

```
#!/usr/bin/perl

use warnings;

print "Undefined value is '$undefined'.\n";
print "undefined * 5 = ", $undefined * 5, "\n";
```

`use warnings` 会在我们尝试使用未定义值时发出警告，但不会阻止我们这样做。

要取消定义一个现有变量，请使用 `undef` 函数：

```
undef $foo;
```

## 2.6 列表和数组

Perl 允许我们将标量组合成一个 *列表*，并将列表值存储在一个 *数组* 中。正如标量变量名以 `$` 开头一样，数组变量名以 `@` 开头。`$foo` 和 `@foo` 没有关联，两者都可以在程序中使用。

### 2.6.1 创建数组

列表值总是被括号包围。最简单的数组包含一个没有元素的列表，因此被表示为一对空括号：

```
@the_empty_array = ();
```

我们可以通过在括号中放置逗号分隔的标量列表来赋值元素：

```
@array_of_stuff = ("abc", 123, 3.14159, $foo);
```

`@array_of_stuff` 的图形表示见图 2.1。`qw`（“引号单词”）返回一个元素被隐式引用的列表。`qw` 可以接受任何分隔符，类似于 `q` 和 `qq`：

```
@array_of_stuff = qw(abc 123 3.14159);
```

此示例将 `@array_of_stuff` 设置为包含三个值的列表：`abc`、`123` 和 `3.14159`。除了空白字符，`qw` 按字面意义处理所有内容：

```
@array_of_stuff = qw(abc, 123, 3.14159); # Wrong
```

**图 2.1** 数组可以包含任意数量的标量。`@array_of_stuff` 包含三个项目，索引分别为 0、1 和 2。

前面的代码将值 'abc,'、'123,' 和 '3.14159' 赋给了 @array_of_stuff，包括了尾部的逗号！此赋值的图形表示见图 2.2。如果 use warnings 处于活动状态，它会在此类情况下提示“可能尝试用逗号分隔单词”。

要创建一个从 1 到 100（包括 100）的数字列表，请使用 ..（范围）运算符。例如，以下代码将从 1 到 10 的整数列表赋给 @integers：

```
@integers = (1 .. 10);
```

范围运算符也可以填充字母而不仅仅是数字：

```
@last_half = ('n' .. 'z');
```

查看数组内容最简单的方法是在一组双引号内插值数组的名称：

```
#!/usr/bin/perl

use warnings;

@integers = (1 .. 10);
print "@integers\n";
```

前面的程序打印 @integers 的内容，元素之间用空格分隔。因为 print 接受可变数量的参数，你也可以将 @integers 作为参数传递给它：

```
print @integers, "\n";
```

此代码显示 @integers 的每个元素，元素之间没有空格。

Perl 的 foreach 循环逐个迭代列表的元素，并执行一个代码块。因此，我们可以按如下示例所示显示数组的元素：

```
#!/usr/bin/perl

use warnings;

@integers = (1 .. 10);

foreach $int (@integers)
{
    print "$int\n";
}
```

（有关 foreach 的更多信息，请参见第 3.8.1 节。）

### 2.6.2 数组大小

要查找 @array 中的最高索引，请使用特殊值 $#array。数组索引从 0 开始，因此如果 @array_of_stuff 包含三个元素，$#array_of_stuff 返回 2：

```
@array_of_stuff = qw(Peter Paul Mary);
print "Highest index = $#array_of_stuff\n";     # Prints 2
```

给 $# 赋值会改变数组的长度，这通常是不必要的。

如果 @array_of_stuff 为空，则 $#array_of_stuff 为 -1。



你也可以通过将 `@array_of_stuff` 赋值给一个标量来获取其大小（比 `$#array_of_stuff` 多 1）：

```perl
@array_of_stuff = qw(Peter Paul Mary);
$how_how_much_stuff = @array_of_stuff;
print "There are $how_much_stuff elements.\n";
```

这种赋值利用了 Perl 的上下文概念，详见 4.2.5 节。

### 2.6.3 访问数组元素

以下代码演示了如何从 `@array_of_stuff` 中检索单个元素：

```perl
$first_element = $array_of_stuff[0];
$second_element = $array_of_stuff[1];
$third_element = $array_of_stuff[2];
```

`$` 表示我们要从 `@array_of_stuff` 中检索一个标量值，*并不*意味着我们正在使用名为 `$array_of_stuff` 的标量。方括号（`[` 和 `]`）告诉 Perl 从数组中进行检索。

在以下代码中，`$a` 和 `$b` 被赋值为来自两个完全不同来源的值：

```perl
$a = @array_of_stuff;    # 标量 $array_of_stuff 的值
$b = @array_of_stuff[0]; # @array_of_stuff 的第一个元素
```

使用 `@` 而非 `$` 会产生一个*数组切片*，即数组的一个子集。因为数组切片是一个列表，我们可以将其赋值给一个新数组：

```perl
@array_of_stuff = ("abc", 123, 3.14159);
@new_array = @array_of_stuff[0];   # 单元素数组切片
```

虽然单元素数组切片没什么用处，但切片有时很有帮助。例如，它们可以用来反转数组的元素：

```perl
@array[5,8] = @array[8,5]  # 交换 $array[5] 和 $array[8]
```

## 2.6.4 数组扁平化

列表只能包含标量，不能包含其他列表。嵌套在其他列表中的列表会被"扁平化"：

```perl
@how_now_brown_cow = ('how', 'now', 'brown', 'cow');
```

```perl
@how_now = ('how', 'now');
@brown_cow = ('brown', 'cow');
@new_array = (@how_now, @brown_cow);  # 等同于 @how_now_brown_cow
```

在这个例子中，`@new_array` 包含四个元素，而不是两个。

## 2.6.5 标量与列表之间的转换

你可以使用 `join` 将列表转换为标量，使用 `split` 将标量转换为列表。`split` 将标量视为可变长度字段的记录。给定以下标量：

```perl
$scalar = "The rain in Spain falls mainly on the plain";
```

通过按空格字符进行拆分，将其分解为单个单词：

```perl
@words = split / /, $scalar;
```

现在 `@words` 是一个包含九个元素的数组。原始标量中的空白字符不会保留在 `@words` 中。记录分隔符是一个文本模式（参见第 5 章）。

如果 `$scalar` 中包含两个连续的空格字符，返回的列表将多出一个（空的）元素：

```perl
# "rain" 和 "in" 之间有两个空格
$scalar = "The rain  in Spain falls mainly on the plain";
@words = split / /, $scalar;
```

`split` 的可选第三个参数对返回列表的大小设置上限：

```perl
@array = split /.,/ "a,b,c,d,e,f", 3; # @array 中不超过 3 个元素
```

在上面的例子中，`@array[0]` 将包含 `a`，`@array[1]` 将包含 `b`，`@array[2]` 将包含 `c,d,e,f`。`split` 返回的元素不会超过指定的最大值。

如果未指定标量参数，`split` 会对 `$_` 进行操作。这个看起来怪怪的变量 `$_` 会被许多 Perl 内置函数自动赋值，所以它比你想象的更有用：

```perl
@letters = split / , /; # 假设使用 $_ 作为标量
```

我们将在第 3 章中更多地了解 `$_`。

`join` 是 `split` 的逆操作。以下代码将 1 到 10 的数字用短横线连接：

```perl
perl -e '@Array = (1 .. 10); print join(",", @Array), "\n";'
```

## 2.6.6 使用数组构建数据结构

我们可以使用数组来创建栈和队列，这两种简单且广泛使用的数据结构。在栈中，最近存储的元素也是最先移除的，就像食堂里的一摞盘子。队列就像邮局里的排队，第一个到达的人也是第一个离开的。栈通常被称为 LIFO（后进先出），而队列也被称为 FIFO（先进先出）。

内置的 `push` 和 `pop` 函数使数组可以轻松用作栈。`push` 通过在数组末尾添加新元素来修改数组：

```perl
push @stack, $new_element;
```

通过给 `push` 一个列表而非标量，可以向栈中添加多个元素：

```perl
push @stack, $new_element1, $new_element2, $new_element3;
```

`push` 返回修改后的 `@stack` 中的元素数量。如果我们向一个包含 10 个元素的 `@stack` 中推入三个元素，`push` 返回 13。`pop` 从数组末尾移除元素：

```perl
#!/usr/bin/perl

use warnings;

@stack = ("a" .. "z");
print "Length: ", scalar @stack, "\n"; # 输出 26
$popped = pop @stack;
print "Popped: $popped\n"; # 输出 z
print "Length: ", scalar @stack, "\n"; # 输出 25
```

以下是一个演示栈的简单程序：

```perl
#!/usr/bin/perl

use warnings;

# 创建一个空栈（LIFO）
@stack = ();

# 使用 push 向栈中添加元素
push @stack, 1; print "Stack: @stack\n";
push @stack, 2; print "Stack: @stack\n";
push @stack, 3; print "Stack: @stack\n";

# 使用 pop 从栈中移除元素
print "\tRemoved: ", pop @stack, "\n"; print "Stack: @stack\n";
print "\tRemoved: ", pop @stack, "\n"; print "Stack: @stack\n";
print "\tRemoved: ", pop @stack, "\n"; print "Stack: @stack\n";
```

`shift` 类似于 `pop`，但从数组前端移除元素：

```perl
@alphabet = ("a" .. "z");
print "Length: ", scalar @alphabet, "\n";

# 移除 @alphabet 的第一个元素
$letter_1 = shift @alphabet;
print "Letter 1: $letter_1\n";
print "Length: ", scalar @alphabet, "\n";

# 移除 @alphabet 的第二个元素
$letter_2 = shift @alphabet;
```

```perl
print "Letter 2: $letter_2\n";
print "Length: ", $#alphabet + 1, "\n";

# 移除 @alphabet 的第三个元素
$letter_3 = shift @alphabet;
print "Letter 3: $letter_3\n";
print "Length: ", $#alphabet + 1, "\n";
```

我们可以使用 `push` 和 `shift` 来创建队列：

```perl
#!/usr/bin/perl

use warnings;

# 创建一个空队列（FIFO）
@queue = ();

# 使用 push 向队列中添加元素
push @queue, 1; print "Queue: @queue\n";
push @queue, 2; print "Queue: @queue\n";
push @queue, 3; print "Queue: @queue\n\n";

# 使用 shift 从队列中移除元素
print "\tRemoved: ", shift @queue, "\n"; print "Queue: @queue\n";
print "\tRemoved: ", shift @queue, "\n"; print "Queue: @queue\n";
print "\tRemoved: ", shift @queue, "\n"; print "Queue: @queue\n\n";
```

要在数组前端添加元素，请使用 `unshift`：

```perl
#!/usr/bin/perl

use warnings;

@array = ();                    # 创建一个空数组

unshift @array, 1;              # 使用 unshift 添加元素
print "@array\n";               # 打印当前状态

unshift @array, 2;              # 使用 unshift 添加另一个元素
print "@array\n";               # 打印当前状态

unshift @array, 3;              # 使用 unshift 添加第三个元素
print "@array\n";               # 打印当前状态
```

```perl
print shift @array, "\n";      # 移除第一个元素
print "@array\n";               # 打印当前状态

print shift @array, "\n";      # 移除第二个元素
print "@array\n";               # 打印当前状态

print shift @array, "\n";      # 移除最后一个元素
print "@array\n";               # 打印当前状态
```

## 2.6.7 splice

内置的 `splice` 函数用于从数组中添加或移除元素。使用两个参数时，`splice` 从指定索引开始移除数组的所有元素：

```perl
@array = qw(a b c d e f g);
splice @array, 3;              # 移除 d, e, f, g
print "@array\n";               # 输出 'a b c' 和换行
```

使用可选的第三个参数时，`splice` 移除指定数量的元素：

```perl
@array = qw(a b c d e f g);
splice @array, 3, 2;            # 只移除 d, e
print "@array\n";               # 输出 'a b c f g' 和换行
```

第三个参数之后的参数被视为要插入的列表，替换 `splice` 移除的那些元素：

```perl
@array = qw(a b c d e f g);
splice @array, 3, 2, 'Z', 'Q';      # 用 Z, Q 替换 d, e
print "@array\n";               # 输出 'a b c Z Q f g' 和换行
```

插入数组的元素数量不必等于移除的元素数量：

```perl
@array = qw(a b c d e f g);
splice @array, 3, 2, 'Z', 'Q', 6, 15;  # 用 stuff 替换 d, e
print "@array\n";                        # a b c Z Q 6 15 f g +换行
```



## 2.6.8 取消定义与数组

我们可以像处理标量一样取消定义一个数组，只需使用 `undef` 函数：

```
undef @array;     # 取消定义 @array
```

空数组并未被取消定义，就像空字符串与 `undef` 是不同的值。然而，对数组使用 `defined` 测试（参见第 3.4.4 节）已被弃用，这意味着移除数组的最佳方式是将其赋值为空列表：

```
@array = ();
```

我们可以取消定义 `@array` 的单个元素：

```
undef $array[5];
```

取消定义 `$array[5]` 对 `$array[4]`、`$array[6]` 或 `@array` 的长度没有影响。

## 2.7 哈希

数组的主要缺点之一在于元素只能通过数字索引访问。要确定某个元素是否存在，你可能需要遍历其所有元素。
解决此问题的一个方案是使用 *哈希*，有时也称为 *关联数组* 或 *散列表*。哈希将一个值与一个 *键* 关联起来，该键可以是任意标量值。哈希允许使用如 tom、dick 和 harry 这样的键。这比数组的数字索引限制更少。

### 2.7.1 哈希特性

正如标量名以 `$` 开头、数组名以 `@` 开头一样，哈希名以 `%` 开头。使用以下语法创建如图 2.3 所示的哈希：

```
%hash = ("key1", "value1",     # 键值对 1
         "key2", "value2",     # 键值对 2
         "key3", "value3");     # 键值对 3
```

![](img/b133ee9209d599c93683011409378298_63_0.png)

**图 2.3** 哈希 %hash 的图形化描述。它有三个键，每个键指向一个标量值。

逗号的同义词是 `=>`，这使得初始化更易于理解：

```
%hash = ("key1" => "value1",
         "key2" => "value2",
         "key3" => "value3");
```

你可以使用以下语法检索存储在 `key1` 中的值：

```
print $hash{"key1"}, "\n";
```

因为我们检索的是一个标量值，所以我们在哈希名前使用 `$`。因为我们是从哈希中检索，所以用 `{` 和 `}` 将索引括起来。如果键不包含空格，我们甚至可以去掉引号：

```
print $hash{key1}, "\n";
```

内置函数 `keys` 以一个哈希作为参数，并返回包含该哈希所有键的列表：

```
#!/usr/bin/perl

use warnings;

# 创建哈希
%hash = ("elephant" => "trunk",
         "anteater" => "snout",
         "toucan" => "beak");

# 获取键
@keys = keys %hash;

# 打印键
print "Keys: @keys\n";
```

# 核心警告

> `keys` 返回哈希键的顺序与 Perl 内部存储的顺序相同，而非它们被存储的顺序。因此，永远不要依赖哈希中键的顺序。

一旦我们有了键列表，就可以使用 Perl 的内置函数 `sort`（参见第 3.9 节）对其进行排序：

```
#!/usr/bin/perl

use warnings;

# 创建哈希
%hash = ("elephant" => "trunk",
         "anteater" => "snout",
         "toucan" => "beak");

# 获取排序后的键
@keys = sort keys %hash;

# 打印键
print "Keys: @keys\n";
```

因为 `sort keys` 返回一个列表，我们可以在 `foreach` 循环中遍历这些键：

```
#!/usr/bin/perl

use warnings;

%hash = ("elephant" => "trunk",
         "anteater" => "snout",
         "toucan" => "beak");

# 打印键和值，按键排序
foreach $key (sort keys %hash)
{
    print qq{"$key" => "$hash{$key}"\n};
}
```

如前面的例子所示，我们可以在双引号字符串中插值单个哈希元素。然而，哈希本身不会被插值：

```
print "ENV is %ENV\n";     # 打印字面值 '%ENV'
```

将哈希赋值给一个标量实际上赋值的是该哈希有多满的描述：

```
#!/usr/bin/perl

use warnings;

# 创建哈希
%hash = ("elephant" => "trunk",
         "anteater" => "snout",
         "toucan" => "beak");

# 将哈希赋值给标量
$scalar = %hash;

# 打印标量
print "$scalar\n";
```

此程序打印 `3/8`，表示哈希八个可用的“桶”中已填充了三个。随着新的键值对被添加到哈希中，Perl 会动态增加桶的数量。

### 2.7.2 取消定义与哈希

正如我们可以取消定义标量或数组一样，我们也可以取消定义哈希：

```
undef %hash;
```

内置的 `defined` 测试（参见第 3.4.4 节）在哈希和数组上都已弃用。因此，移除哈希的最佳方式通常是将其赋值为空列表，而不是使用 `undef`：

```
%hash = ();
```

取消定义一个特定的哈希键会保留该键，但移除其值：

```
undef $hash{foo};    # 保留键，取消定义值
```

更常见的是，你想移除整个键值对。内置函数 `delete` 可以做到这一点，并返回被删除的值。

```
#!/usr/bin/perl

use warnings;

%hash = ("elephant" => "trunk",
         "anteater" => "snout",
         "toucan" => "beak");

$deleted_value = delete $hash{toucan};
@keys = sort keys %hash;
print "@keys\n";
print qq{deleted value = "$deleted_value"\n};
```

内置函数 `exists` 可以告诉你给定的键是否在给定的哈希中定义。它返回真或假，我们使用 `if` 来测试（参见第 3.4 节）：

```
#!/usr/bin/perl

use warnings;

%hash = ("elephant" => "trunk",
         "anteater" => "snout",
         "toucan" => "beak");

print "Toucan exists before\n" if (exists $hash{toucan}); # 会打印
delete $hash{toucan};
print "Toucan exists after\n" if (exists $hash{toucan}); # 不会打印
```

### 2.7.3 哈希与数组

我们可以在需要列表值的地方使用哈希。例如：

```
@hash_contents = %hash;
```

`@hash_contents` 现在包含偶数个元素。偶数索引（0、2 和 4）的元素是来自 `%hash` 的键，奇数索引的元素是关联的值。

我们可以通过将 `keys %hash` 赋值给一个标量来找出 `%hash` 中的键值对数量（参见第 2.6.2 节）：

```
%hash = ("elephant" => "trunk",
         "anteater" => "snout",
         "toucan" => "beak");

$number_of_pairs = keys %hash;

print "$number_of_pairs pairs in %hash.\n";
```

## 2.8 引用

程序通常需要比简单数组和哈希更复杂的数据结构。例如，如果我们尝试创建一个多维数组会发生什么？

```
#!/usr/bin/perl

use warnings;

@foo = (0 .. 50);
@bar = (900 .. 1000);
```

```
# 尝试将 @bar 塞入 $foo[100]
$foo[50] = @bar;
```

```
print $foo[50], "\n";    # 显示 101
```

因为数组元素只能是标量，Perl 在将列表值赋值给标量变量时做了它一贯做的事情——它使用列表的长度，而不是列表的内容。因为 `@bar` 包含 101 个元素，`$foo[50]` 被赋值为 101。

### 2.8.1 什么是引用？

从前面的例子可以明显看出，我们不能简单地将一个数组塞进另一个数组。要创建复杂的数据结构，我们必须使用 *引用*，它们是指向其他数据结构的标量值。因为引用是标量，所以可以存储在数组和哈希中。（引用不是指针！例如，Perl 没有等效于指针算术的概念。因为 Perl 屏蔽了程序员对计算机内部细节的接触，所以 Perl 程序比其 C 语言对应物更健壮。）

给定一个变量 `$scalar`，我们可以创建一个指向它的引用：

```
$scalar = "hello";
$scalarref = \$scalar;
```

在 `$scalar` 前加上反斜杠会返回一个指向它的引用。我们可以将该引用存储在 `$scalarref` 中，因为引用是标量值。如果我们执行 `print $scalarref` 会怎样？

```
SCALAR(0x80bcee8)
```

这是 Perl 表示 `$scalarref` 包含一个标量引用值的方式。要检索原始值，我们通过添加另一个 `$` 来解引用 `$scalarref`：

```
print $$scalarref;    # 打印 'hello'
```

现在我们有两种方式可以修改 `$scalar` 的值：直接赋值，或者通过我们的引用赋值：

```
$scalar = "goodbye";
$$scalarref = "hello again";
```

我们可以为任何标量值创建引用，包括常量：

```
$scalarref = \10;
print $$scalarref, "\n";
```

我们可以使用 `{` 和 `}` 将引用的名称与解引用前缀分开：

```
print ${$scalarref};
```

### 2.8.2 数组引用

我们可以用方括号而不是圆括号来创建数组引用：

```
$arrayref = [0 .. 100];
```

我们可以通过用 `@` 解引用来检索 `$arrayref` 指向的列表值：

```
@array = @$arrayref;
```

以下代码从 `$arrayref` 指向的数组中检索索引为 32 的元素：

```
$element_32 = @{$arrayref}[32];
```

更简单地说，我们可以这样写：

```
print $$arrayref[32];
```

或者，我们可以使用 `->`：

```
print $arrayref->[32];
```

我们可以使用以下任何一种方法修改被引用的数组：

```
$arrayref->[32] = 5000;
```



## 2.8.3 哈希引用

正如数组引用使用 [ 和 ] 创建一样，哈希引用使用 { 和 } 创建：

```
$hashref = {"elephant" => "trunk",
            "anteater" => "snout",
            "toucan" => "beak"};
```

我们可以解引用 $hashref（如图 2.4 所示），并将其内容复制到一个哈希中：

```
%hash = %{$hashref};  # Same as '%hash = %$hashref'
```

我们也可以使用 -> 和花括号（{}）直接从哈希引用中检索元素：

```
print $hashref->{elephant}; # Same as '$$hashref{elephant}'
```

*图 2.4* $hashref 是一个指向哈希内容的哈希引用。然而，该哈希是匿名的，只能通过引用间接访问。

## 2.8.4 对现有非标量的引用

要创建对现有数组的引用，只需在数组名前加上反斜杠：

```
@abc = ('a', 'b', 'c');
$abcref = \@abc;
```

现在我们可以传输 $abcref——一个标量值——直到需要访问 @abc 的内容时，再对其进行解引用，检索列表中的一个或多个元素（参见图 2.5）。

我们可以用同样的方式创建对现有哈希的引用，如图 2.6 所示：

```
%hash = {"firstname" => "Reuven", "lastname" => "Lerner"};
$hashref = \%hash;
```

由于 $hashref 指向 %hash，对 %hash 的更改将在我们解引用 $hashref 时体现出来。

**图 2.5** 要在需要标量值的地方使用 @abc，请创建 $abcref，即 @abc 的引用。@abc 中的值始终可以从 $abcref 中解引用并检索。

**图 2.6** `$hashref` 是指向 `%hash` 的引用。`%hash` 中的任何更改也将体现在 `$hashref` 中。

### 2.8.5 复杂数据结构

我们可以使用标量、数组和哈希引用来创建任意复杂的数据结构，包括数组的数组和哈希的哈希。

例如，我们可以通过创建数组引用来创建一个二维数组：

```
@array = ([0, 1, 2, 3, 4],
          [10, 11, 12, 13, 14],
          [20, 21, 22, 23, 24],
          [30, 31, 32, 33, 34]);
```

我们可以访问该二维数组的各个元素：

```
print $array[3][0], "\n"; # Get '30' from row 3, column 0
```

同样，我们可以为各个元素赋值：

```
$array[3][0] = 50; # Assign '50' to row 3, column 0
```

我们还可以通过创建指向第一行的数组引用来为其创建别名：

```
$row0 = $array[0]; # Point to the array reference
```

由于 $row0 是一个数组引用，我们可以用它来检索该行中的任意元素：

```
print $row0->[3];
```

这个过程可以无限重复，以创建其他多维数组。

我们还可以在数组中存储哈希引用。下面是一个电话簿的示例，其中每个人都由一个哈希引用表示：

```
#!/usr/bin/perl

use warnings;

# Define our first user as a hash reference
$person1 = {firstname => 'George',
            lastname => 'Washington',
            email => 'george@alum.whitehouse.gov'};

# Define our second user as a hash reference
$person2 = {firstname => 'Abraham',
            lastname => 'Lincoln',
            email => 'abe@alum.whitehouse.gov'};

# Add both users to our database
push @users, $person1, $person2;

# Display all entries by iterating over @users
foreach $user (@users)
{
    print qq{First name: "$user->{firstname}"\n};
    print qq{Last name: "$user->{lastname}"\n};
    print qq{E-mail: "$user->{email}"\n};
    print "\n";
}
```

如果 @users 包含大量元素，检查特定用户是否在列表中可能需要一些时间。我们可以通过用哈希替换数组来加速搜索，使用电子邮件地址作为键。（使用名字或姓氏作为键是错误的，因为它们不一定唯一。）

```
# Define two users
$person1 = {firstname => 'George',
           lastname => 'Washington',
           email => 'george@alum.whitehouse.gov'};

$person2 = {firstname => 'Abraham',
           lastname => 'Lincoln',
           email => 'abe@alum.whitehouse.gov'};

foreach $person ($person1, $person2)
{
    # Get the user's email address
    $email = $person->{email};

    print "Storing with $email\n";

    # Store information about this user, with
    # the e-mail address as key
    $users{$email} = $person;
}
```

要检索电子邮件地址为 $email 的用户的名字和姓氏，将其作为 %users 的键使用：

```
print $users{$email}->{firstname}, "\n";
print $users{$email}->{lastname}, "\n";
```

我们还可以用这种方式赋值和修改值：

```
$users{'abe@alum.whitehouse.gov'}->{lastname} = 'Lincoln';
```

有关 MLDBM 的描述，请参阅第 8.3.1 节，它是一个 Perl 模块，可以在磁盘上存储任意复杂的数据结构。

## 2.8.6 类型转换

如果尝试将引用作为错误的类型进行解引用，会发生什么？

```
#!/usr/bin/perl

use warnings;

my @array = qw(a b c d);
my $arrayref = \@array;
my %hash = %{$arrayref};
print $hash{a}, "\n";
```

Perl 会报错，提示无法"将数组强制转换为哈希"，并以致命的运行时错误退出。但是，你可以将解引用后的哈希作为列表值使用（参见第 2.7.3 节）：

```
#!/usr/bin/perl

use warnings;

my @array = qw(a b c d);
my $arrayref = \@array;

# Turn the array ref back into an array
my @dereferenced = @$arrayref;

# Turn the array into a hash, where even-numbered indexes contain
# keys, and odd-numbered indexes contain the values
my %hash = @dereferenced;

print $hash{a}, "\n";
```

## 2.9 词法变量和全局变量

到目前为止，本书中所有的 Perl 程序都使用了全局变量。顾名思义，全局变量在程序中随处可见。更重要的是，它们的值可以在任何语句或代码块中被读取和设置。这使得程序维护变得困难，因为任何代码都可以修改任何变量。

Perl 通过词法变量（也称为临时变量）解决了这些问题。

我们通过在变量首次出现时加上 my 来创建词法变量。当其最内层的包围代码块结束时，该变量就会消失，"超出作用域"。在程序顶层定义的词法变量在程序退出时超出作用域。

在某些程序中，全局变量和词法变量之间没有明显的区别：

```
#!/usr/bin/perl

use warnings;

my $name = 'George Washington';

print "I am '$name'\n";
```

### 2.9.1 词法变量和作用域

词法变量仅在声明它们的代码块存在期间才存在。当其最内层的包围代码块消失时，词法变量也随之消失。这有时会导致混淆，如下面的代码所示：

```
#!/usr/bin/perl

use warnings;

print $x;        # Global $x

{
    my $x = 5;   # Lexical $x
}                # End of block; Lexical $x goes out of scope

print $x;        # Global $x
```

这段代码会产生两个警告，但没有输出。`$x` 仅在其最内层的包围代码块内被定义——并且仅在该代码块内有值。在该代码块之外，它不存在。

考虑以下代码：

```
#!/usr/bin/perl

use warnings;

# Create a new lexical $lexical
my $lexical = 10;
print "$lexical\n";

{
    # Print the value of $lexical -- refers to the outer
    # one, because no new $lexical has been declared yet
    print "$lexical\n";

    # Declare a new lexical $lexical
    my $lexical = 5;
    print "$lexical\n";
}

# Back in outer scope, $lexical is 10
print "$lexical\n";
```

当 Perl 开始执行这段代码时，它看到一个名为 `$lexical` 的变量，将值 10 赋给它，并打印其值。然后我们打开一个新的代码块。在执行任何操作之前，我们打印 `$lexical` 的值。此代码块中尚未声明名为 `$lexical` 的变量，因此 Perl 会在外围代码块中查找该值。它打印 10。当我们在内部代码块中声明 `$lexical` 时，Perl 忘记了它所知道的关于外部 `$lexical` 的一切。设置或检索 `$lexical` 的值现在仅影响内部变量。外部 `$lexical` 在代码块结束之前不可访问。当代码块结束时，内部 `$lexical` 消失。唯一剩余的名为 `$lexical` 的变量就是外部的那个，其值会显示在屏幕上。

任何类型的 Perl 变量——标量、数组或哈希——都可以是词法变量或全局变量。词法变量使程序运行更快、更节省内存且更易于维护。正如我们所看到的，Perl 在我们第一次存储或检索数组或哈希的元素时会自动创建它们。然而，词法变量并非如此；我们必须先声明一个词法数组或哈希，然后才能使用它。例如，以下代码将无法编译：

```
#!/usr/bin/perl

use warnings;

$global{key} = 'value';    # Automatically creates %global, and
                            # inserts key => value

my $lexical{key} = 'value'; # Compilation error
```



上述代码必须按如下方式编写：

```
#!/usr/bin/perl

use warnings;

$global{key} = 'value';       # Automatically creates %global, and
                              # inserts key => value

my %lexical;                  # Declare a lexical hash
$lexical{key} = 'value';      # Works just fine
```

关于词法变量的概念，包括 Perl 对全局变量和词法变量的使用，请阅读 Mark-Jason Dominus 撰写的优秀入门文章"Coping with Scoping"，地址为 http://perl.plover.com/FAQs/Namespaces.html。

## 2.10 总结

本章介绍了 Perl 编程的一些基础知识，特别侧重于数据结构。你现在应该了解：

- 如何编写基本的 Perl 程序，无论是在命令行上还是在可执行文件中；
- 标量、数组和哈希的全部知识，包括如何使用它们来存储和检索数据；
- 如何使用 `push`、`pop`、`shift` 和 `unshift` 通过数组创建栈和队列；
- 引号之间的区别，包括通用引用运算符 `q` 和 `qq`；
- 引用如何用于创建复杂数据结构；以及
- 词法变量和全局变量之间的基本区别。

这些知识足以开始用 Perl 编写程序。然而，这些程序将受限于我们已讨论的少量 Perl 内置函数和变量。下一章将为你介绍更多这类内容，以及条件执行和更健壮的错误处理。

## 扩展你的 Perl 词汇

## 本章主题

- 基本输入和输出
- 比较运算符
- 条件执行
- 逻辑运算符
- 运算顺序
- 循环结构
- 排序
- 文件入门
- 内置变量
- 特殊标识符
- 执行系统命令
- 进程、环境变量和信号
- 在运行中的 Perl 程序内求值 Perl 代码

## 第 3 章

在第 2 章中，我们学习了如何编写简单的 Perl 程序，并了解了 Perl 的数据类型。在本章中，我们将更深入地了解 Perl 的内置函数，包括条件执行、读写文本文件和循环。我们还将初步了解 Perl 的 `map` 和 `grep` 运算符，它们将一个函数或测试应用于列表的每个成员。

在本章结束时，你应该能够自如地编写中小型 Perl 程序。你还没有掌握处理大型任务所需的所有工具，但你的词汇将包含基本 Perl 编程所需的大部分概念。

## 3.1 基本输出

正如我们在上一章中看到的，我们可以使用 `print` 来显示一个标量：

```
print "This is a string.\n";
```

因为 `print` 接受参数列表，所以这段代码可以改写为：

```
print ("This ", "is ", "a ", "string.\n");
```

当向函数传递参数列表时，我们可以省略括号：

```
print "This ", "is ", "a ", "string.\n";
```

字符串可以包含任何字符，包括换行符。使用 `print` 输出多行字符串可能看起来很奇怪。Perl 的"here document"语法允许我们以更自然的方式创建包含换行符的字符串：

```
print <<END;
This is text I want to send
to the user's display.
END
```

`<<` 告诉 `print` 从一个 *here document* 获取输入。符号 `END` 表示多行字符串的结束。符号名称后面的分号（`;`）是必需的。

here document 在插值方面被视为双引号字符串：

```
my $user = "Reuven";
print <<END;
This is text I want to send
to $user.
END
```

任何符号都可以替代 `END`：

```
print <<CHICKPEA;
This is text I want to send
to the user's display.
CHICKPEA
```

> **CORE 提醒**
>
> 表示 here document 结束的符号区分大小写和空白。如果结束符号是 `END`，请确保它在源代码中没有缩进。这类符号传统上用大写字母书写，但这只是惯例，不是规则。符号名称的首次出现必须紧跟在 `<<` 之后，中间不能有任何空白。

### 3.1.1 print 的参数

我们之前看到 `print` 接受一个输入列表。这并不完全正确：`print` 接受两个可选参数，其中第二个是一个列表。到目前为止，我们忽略了第一个可选参数。

第一个参数是一个 *文件句柄*，即程序与文件通信的数据结构。虽然程序可以创建任意数量的文件句柄，但 Perl 自动提供三个：`STDIN`（标准输入）、`STDOUT`（标准输出）和 `STDERR`（标准错误输出）。我们将在第 3.10 节和第 9 章中更详细地讨论文件句柄；现在只需知道它们是一种 Perl 数据类型，其名称传统上用大写字母书写。

默认情况下，`print` 将输出发送到 `STDOUT`，后者通常连接到用户的屏幕。要让 `print` 将数据发送到另一个文件句柄，我们必须显式地指定它。

第二个可选参数是要打印的标量列表。如果没有该列表，`print` 使用 `$_`，即 Perl 在某些情况下（如循环内部）自动设置的标量变量。

有了这些默认值，以下是实现相同功能的四种方式：

```
print;            # Assumes STDOUT and $_
print $_;          # Assumes STDOUT
print STDOUT;      # Assumes $_
print STDOUT $_;   # Assumes nothing
```

> **CORE 提醒**
>
> *文件句柄和参数列表的开头之间不得出现逗号。*

以下写法将无法工作：

```
print LOG, "Hello,", $username, "!\n"; # Illegal: Extra comma
print "Hello," $username, "!\n";       # Illegal: Missing comma
```

`print` 成功时返回 1，否则返回 0，而不是打印的字符串。Perl 还包括 `printf`，用于显示格式化输出。与 `print` 一样，`printf` 的第一个参数是一个可选的文件句柄。下一个参数是一个描述其余参数应如何格式化的字符串。格式化字符串中的 `%` 字符后跟一个字母，告诉 Perl 如何插值数据。例如，`%d` 插值一个十进制值，而 `%f` 插值一个浮点值：

```
printf "I squashed %d bugs today.\n", $bug_counter;
```

这可以改写为使用 `print`：

```
print "I squashed $bug_counter bugs today.\n";
```

`printf` 通常可以忽略而改用 `print`。一个例外情况是截断浮点数：

```
my $earnings = 100.125;
printf "I earned %.2f dollars today.\n", $earnings;
```

这段代码将 `$earnings` 显示为两位小数。这与四舍五入到最近的数不同。相关的 `sprintf` 函数将格式化字符串返回给调用者，而不是发送到文件句柄：

```
my $earnings_declaration =
    sprintf "I earned \$%.2f today.\n", $earnings;
print $earnings_declaration;
```

`printf` 和 `sprintf` 的完整格式化字符串列表可通过阅读 `perldoc -f sprintf` 获取。

### 3.1.2 length

内置的 `length` 函数返回标量的长度：

```
print length "abcdefghijklmnopqrstuvwxyz", "\n"; # Prints 26

my $scalar = 'rhinoceros';
print length $scalar, "\n";                  # Prints 10
```

如果未指定变量，则测量 `$_`：

```
print length, "\n"; # Same as print length $_, "\n";
```

> **CORE 提醒**
>
> `length` 用于标量，而非数组。对数组使用 `length` 会将数组视为标量，对其长度调用 `length`。因此 `length` 将返回数组长度的位数：

```
@array_of_stuff = (1, 2, 3, 4, 5);
print length @array_of_stuff, "\n"; # Prints 1
```

## 3.2 时间

在 Perl 中，所有时间的核心都围绕内置的 `time` 函数。`time` 返回自纪元以来的秒数，在大多数平台上，纪元是 1970 年 1 月 1 日。

要从 `time` 获取本地时间和日期，以及获取人类可读的文本字符串，请使用内置的 `localtime` 函数。`localtime` 接受一个可选参数，即自纪元以来的秒数。赋值给标量变量时，`localtime` 返回一个人类可读的标量：

```
my $now = localtime time;
print "$now\n";           # Prints 'Fri Sep  3 01:08:57 1999' +newline

my $then = localtime 12345678;
print "$then\n";          # Prints 'Sat May 23 23:21:18 1970' + newline
```

当其输出被视为列表时，`localtime` 返回一个表示日期和时间的数字列表。该列表如表 3.1 所示。

例如：

```
my @now = localtime time;
my $hour = $now[2];
my $minute = sprintf "%02d", $now[1];    # Zero-fill tens digit
my $second = sprintf "%02d", $now[0];    # Zero-fill tens digit

print "The time is $hour:$minute:$second\n";
```



## 66 第 3 章 扩展你的 Perl 词汇量

表 3.1 表示日期和时间的数字列表

| 数组位置 | 内容 |
|---|---|
| 0 | 秒 |
| 1 | 分 |
| 2 | 时 |
| 3 | 一个月中的第几天 |
| 4 | 月份，其中 1 月为 0，12 月为 11 |
| 5 | 自 1970 年以来经过的年数 |
| 6 | 一周中的第几天，其中星期日为 0，星期六为 6 |
| 7 | 一年中的第几天，其中 0 为该年的第一天 |
| 8 | 指示是否处于夏令时 |

> CORE 警示

不要尝试使用 `print localtime` 来显示当前的日期和时间。`localtime` *认为*你正试图将其赋值给一个数组（因为 `print` 接收一个对象列表），因此它会显示一个数字列表，而不是一个人类可读的字符串。更多信息请参阅第 4.2.5 节。

### 3.3 基础输入

大多数有趣的程序将其输出基于某种输入，无论是来自用户还是外部数据源。Perl 在读取输入时给了我们两种选择，允许我们检索固定数量或可变数量的字节。在读取可变数量的字节时，输入通常以 NEWLINE（换行符）结束。

内置的 `read` 函数从文件句柄中检索固定数量的字节。它接收三个参数：要从中读取的文件句柄（见第 3.10 节）、用于存放检索数据的标量变量，以及要检索的字节数。例如，以下代码从标准输入 (STDIN) 中检索 50 个字节并将其放入 `$buffer` 中：

```
read STDIN, $buffer, 50;  # 从 STDIN 读取 50 个字节到 $buffer 中
```

如果你不确定要读取多少字节，并且愿意等待用户按下 ENTER 键，请使用 `<>` 运算符。Perl 会从命名的文件句柄中读取字节，直到并包括第一个 NEWLINE 为止：

```
my $userdata = <STDIN>;    # 将用户的输入赋值给 $userdata
```

Perl 会保留行末最后的 NEWLINE 字符。要将其删除，请使用内置的 `chomp` 函数：

```
my $userdata = <STDIN>;    # 将用户的输入赋值给 $userdata
chomp $userdata;             # 如果末尾存在换行符，则将其删除
```

如果最后一个字符不是 NEWLINE，`chomp` 将没有效果。相关的 `chop` 函数会删除标量的最后一个字符，无论该字符是什么。

`chomp` 返回它从目标字符串中删除的字符数。

> CORE 注记

`chomp` 通过检查内置特殊变量 `$/` 来确定当前的行尾字符。更改 `$/` 也会改变 `chomp` 的行为。有关 `$/` 的更多信息，请参阅 `perldoc perlvar`；要了解非 Unix 平台如何使用 `$/`，请参阅 `perldoc perlport`。

![](img/b133ee9209d599c93683011409378298_86_0.png)

### 3.4 条件执行

最基本的条件运算符是 `if`，它执行传统的 if-else 结构：

```
if ($condition_is_true)
{
    do_something;
}
elsif ($some_other_condition_is_true)
{
    do_something_else;
}
else
{
    do_the_default;
}
```

在前面的代码中，三个块中恰好有一个将被执行。Perl 允许任意数量的 `elsif` 子句。`elsif` 和 `else` 都是可选的。

> CORE 警示

Perl 要求 `if`、`elsif` 和 `else` 后面必须跟着一个块（block），而不是一个语句（statement）。如果你在没有相应花括号的情况下使用 `if`，Perl 将会以编译错误退出。

```
$true_1    = 1;      # 1 为真
$false_1   = 0;      # 0 为假

$true_2    = 'a';    # 非空字符串为真
$false_2   = '';     # 空字符串为假

$true_3    = '0.0';  # 非空字符串为真
$false_3   = 0.0;    # 0.0 在数值上与 0 相同，因此为假

$false_4 = $true_3 + 0;  # 这会将数字 0 赋值给 $false_4，
                         # 因此为假
```

这意味着我们可以轻松地测试一个标量是否等于 0 或空字符串：

```
#!/usr/bin/perl

use warnings;

print "Enter your user name: ";
my $username = <STDIN>;
chomp $username;

# 如果 $username 是空字符串，则提醒用户
if ($username)
{
    print "Hello, $username!\n";
}
else
{
    print "You did not enter a user name!\n";
}
```

因为 Perl 同样认为 0 是 FALSE，所以这个程序无法区分输入为 0 和输入为空字符串的情况。第 3.5.2 节将描述如何使用 `eq` 运算符来避免这种情况。

未定义（Undefined）的标量值是 FALSE。这导致许多 Perl 程序员认为变量在第一次使用时会自动定义，并且会自动初始化为 0 或 ""。然而，事实并非如此：未定义变量的值为 `undef`，也就是说它根本没有值。当被强制在不存在值的地方提供一个值时，Perl 会根据情况提供 0 或 ""。这在逻辑上是合理的，因为 `undef` 是 FALSE，而根据定义，FALSE 要么是 0 要么是 ""：

```
#!/usr/bin/perl

use warnings;

print $foo, "\n";                # 警告：未定义的值
print $foo * 5, "\n";            # 警告：未定义的值

if ($foo)                        # 没有警告；undef 为假
{
    print "We have foo";
}

$foo = "2";                      # 定义一个值

print $foo, "\n";                # 没有警告
print $foo * 5, "\n";            # 没有警告

if ($foo)                        # 现在 $foo 为真
{
    print "Now we have foo";
}
```

#### 3.4.1 逻辑“非”和 unless

要反转测试结果，将 TRUE 变为 FALSE（反之亦然），请使用 `!`。例如：

```
if (!0)       # 等同于 "if (1)"，始终为真
{
    print "Hello\n";
}
```

Perl 的 `unless` 实现的功能与反转 `if` 的测试结果相同：

```
unless (0)     # 等同于 "if (1)"，始终为真
{
    print "Hello\n";
}
```

你可以将 `else` 与 `unless` 配合使用，但这样做很不寻常。

#### 3.4.2 后置条件语句

Perl 允许你将 `if` 或 `unless` 放在语句之后，从而提高代码的可读性。例如，给定以下简单的 `if` 语句：

```
if ($money_in_the_bank)
{
    print "You have money.\n";
}
```

它可以被重写为：

```
print "You have money.\n" if ($money_in_the_bank);
```

同样技巧也可以用于 `unless`：

```
print "No money!\n" unless $bank_balance;   # 如果 $balance != 0 则打印
```

#### 3.4.3 ?:

Perl 提供了一个三元运算符 `?:`，类似于 C 语言中同名的运算符。`?:` 接收三个参数：一个条件，一个在条件为 TRUE 时计算的语句，以及一个在条件为 FALSE 时计算的语句。给定以下代码：

```
if ($argument)
{
    print "Argument exists\n";
}
else
{
    print "No argument\n";
}
```

它可以写成：

```
print $argument ? "Argument exists\n" : "No argument\n";
```

#### 3.4.4 defined

我们可以使用内置的 `defined` 函数来测试一个标量是否已定义。如果标量包含 `undef`，`defined` 返回 FALSE，否则返回 TRUE。

```
print "Defined" if (defined $foo);
```

> CORE 警告

不要在数组或哈希上使用 `defined`。

> CORE 注记

请记住，0 和空字符串 ("") 是已定义的，但它们是 FALSE。

### 3.5 比较运算符

Perl 提供了许多用于比较两个标量的运算符。每个运算符返回 TRUE 或 FALSE，这意味着它可以被用在 `if` 语句内部。

Perl 为你提供了以数值或字符串形式比较标量的选择。许多标量在数值上是等价的，但在字符串上却不同，例如 5.0 和 5，或者 A 和 B（它们在数值上均为 0）。

#### 3.5.1 数字比较

Perl 有三个数字比较运算符：`==`（等于）、`<`（小于）和 `>`（大于）。这些可以组合成 `<=`（小于或等于）和 `>=`（大于或等于）运算符。最后，还有一个 `!=`（不等于），它返回与 `==` 相反的结果。这个示例程序演示了这些运算符的使用：

```
#!/usr/bin/perl
# filename: numeric-compare.pl

use warnings;

# 从用户那里获取一个数字
print "Enter a number: ";
my $user_number = <STDIN>;
chomp $user_number;

# 将 $user_number 与 1, 50, 和 100 进行比较
foreach $number (qw(1 50 100))
{
    if ($number > $user_number)
    {
        print "$number is bigger than $user_number\n";
    }
    elsif ($number == $user_number)
    {
        print "$number is equal to $user_number\n";
    }
    else
    {
        print "$number is smaller than $user_number\n";
    }
}
```

> CORE 警示

`=` 是赋值，而 `==` 是比较。如果激活了 `use warnings`，当 `=` 出现在条件语句中时，Perl 会发出警告。

#### 3.5.2 字符串比较

如果我们用 `==` 比较两个字符串会发生什么？



 ```
$s1 = "aardvark";
$s2 = "xylophone";

print "$s1 == $s2\n" if ($s1 == $s2); # 打印
print "$s1 != $s2\n" if ($s1 != $s2); # 不打印
```

这段代码对 `$s1` 和 `$s2` 进行数值比较，如果启用了 warnings，则会产生警告。然而，这两个字符串在数值上都等于零（见 2.5 节）。Perl 通过提供一组文本比较运算符来解决这个问题（见表 3.2）。

| **文本比较运算符** | **描述** |
| :--- | :--- |
| eq | 等于 |
| ne | 不等于 |
| gt | 大于 |
| ge | 大于或等于 |
| lt | 小于 |
| le | 小于或等于 |

这些运算符的工作方式与其数值对应的运算符类似：

```
$s1 = "aardvark";
$s2 = "xylophone";

print "$s1 eq $s2\n" if ($s1 eq $s2); # 不打印
print "$s1 ne $s2\n" if ($s1 ne $s2); # 打印
```

Perl 根据 ASCII 字符值比较字符串，因此 A 排在 a 和 B 之前。

## 3.5.3 大小写修改运算符

您可以使用一些特殊的反斜杠运算符来修改双引号字符串中的一个或多个字符的大小写（见表 3.3）。例如：

```
my $text = 'aBcD';
print "\l$text\E$text\n"; # 打印 aBcDaBcD
print "\L$text\E$text\n";	# 打印 abcdaBcD
print "\u$text\E$text\n";	# 打印 ABcDaBcD
print "\U$text\E$text\n";	# 打印 ABCDaBcD
```

## 表 3.3 特殊反斜杠运算符

| 运算符 | 描述 |
| :--- | :--- |
| \l | 将下一个字符转换为小写 |
| \L | 将字符串的剩余部分（或直到 \E）转换为小写 |
| \u | 将下一个字符转换为大写 |
| \U | 将字符串的剩余部分（或直到 \E）转换为大写 |
| \E | 结束 \L, \U 或 \Q 的效果（见 5.3.1 节） |

> **CORE Note**
>
> 大小写修改运算符对非字母字符没有影响。

使用这些反斜杠运算符，我们可以以不区分大小写的方式比较两个字符串：

```
my $text1 = "ABC";
my $text2 = "abc";

# 包含大小写地比较
print "'$text1' is the same as '$text2'
    if ($text1 eq $text2);

# 忽略大小写地比较
print "'\L$text1' is the same as '\L$text2'
    if ("\L$text1" eq "\L$text2");
```

## 3.6 逻辑运算符

我们可以使用布尔运算符 `||`（逻辑“或”）和 `&&`（逻辑“与”）在 `if` 或 `unless` 内部测试多个逻辑条件。

`&&` 和 `||` 都是*短路运算符*。如果 `&&` 的第一个参数为 FALSE，则第二个参数不会被计算，因为它无法影响结果。同理，如果 `||` 的第一个参数为 TRUE，则第二个参数不会被计算。

就像括号可以修改语句中数学运算的顺序一样，它们也可以强制执行新的逻辑运算顺序。如果没有括号，`&&` 的优先级高于 `||`。因此，表达式：

```
$a || $b && $c || $d
```

等同于：

```
$a || ($b && $c) || $d
```

> **CORE Approach**
>
> 当运算顺序可能会被其他程序员误解时，请使用括号。

### 3.6.1 英文等价形式

`&&` 可以写成 `and`，`||` 可以写成 `or`。每种运算符的这两个版本在逻辑上没有区别，但单词形式的优先级低于其符号形式（见 3.7 节）。这通常意味着，通过将 `&&` 替换为 `and`，可以删除用于强制运算顺序的括号。

类似的 `not` 运算符执行与 `!` 相同的功能。与其冗长的同类一样，`not` 的优先级低于符号等价形式。

### 3.6.2 逻辑运算符的返回值

`&&` 和 `||` 返回最后一次计算的值，而不是简单的 TRUE 或 FALSE。Perl 程序员经常利用这一点来给变量赋值或有条件地执行代码。例如，假设我们的程序有一个参数 `$username`。函数 `get_id` 检索该用户名的用户 ID。如果用户名不存在，它返回 FALSE。函数 `create_id` 为该用户名创建并返回一个新 ID：

```
$id = get_id($username) || create_id($username);
```

上面的代码行将始终为 `$id` 分配一个合适的值。它永远不会返回 `FALSE`，因为 `create_id` 总是会返回一个值。但返回的 `TRUE` 值将始终是这两个函数之一返回的非零用户 ID。

## 3.7 运算顺序

在 2.5.6 节中，我们看到 Perl 在执行加法和减法之前先执行乘法和除法。与所有编程语言一样，Perl 具有固定的运算顺序。了解这个顺序可以减少程序中括号的数量，从而提高可读性。

表 3.4 显示了 Perl 的运算顺序，包括本书尚未涵盖的项目。优先级类型指示了运算符的结合性。左结合运算符从左向右运行，就像我们在大多数基础数学运算中所期望的那样。但有些是右结合的，意味着它们从右向左运行。有些运算符是非结合的，意味着从左到右或从右到左的概念没有意义。

## 表 3.4 Perl 的运算顺序

| 优先级类型 | 运算符 |
| :--- | :--- |
| 左结合 | “项”，包括字符串、变量、函数调用、子程序调用和 eval {} |
| 左结合 | ->，用于解引用 |
| 非结合 | ++ 和 -- |
| 右结合 | ** |
| 右结合 | !, ~ (按位取反), \ (创建引用), 一元 +, 和一元 - |
| 左结合 | =~ (模式匹配) 和 !~ (模式不匹配) |
| 左结合 | *, /, %, 和 x (字符串重复) |
| 左结合 | +, -, 和 . |
| 左结合 | << 和 >> |
| 非结合 | 一元运算符，包括那些看起来像函数的运算符。例如：-t, -M, caller, eval, exit, ref, rmdir, 和 sin |
| 非结合 | <, >, <=, >=, lt, gt, le, 和 ge |
| 非结合 | ==, !=, <=> (数值比较), eq ne cmp (字符串比较) |
| 左结合 | & |
| 左结合 | \| ^ |
| 左结合 | && |
| 左结合 | \|\| |
| 非结合 | .. (范围和布尔翻转) 和 ... (.. 的专门版本) |
| 右结合 | ?: |
| 右结合 | = += -= *= 和其他运算赋值组合 |
| 左结合 | , 和等价的 => |
| 非结合 | 列表运算符的右侧 |
| 右结合 | not |
| 左结合 | and |
| 左结合 | or xor |

## 3.8 循环

Perl 有许多循环运算符，其中一个 (`foreach`) 我们在 2.6.1 节中讨论过。本节介绍 Perl 的循环并讨论它们之间的区别。

### 3.8.1 foreach

正如我们已经看到的，`foreach` 遍历列表的元素：

```
foreach $number (0 .. 10)
{
    print $number, "\n";
}
```

`foreach` 通常接收三个参数：一个迭代变量（在前面的示例中为 `$number`）、一个列表（在前面的示例中为 `(0..10)`）和一个代码块。代码块为每个列表元素执行一次，因此该块执行 11 次。在每次迭代期间，`$counter` 被分配列表中的一个不同值。在最后一次迭代后，全局变量 `$counter` 的值为 10，执行将继续在循环块结束后的语句。

如果我们省略迭代变量，则使用 `$_`：

```
foreach (0 .. 10)
{
    print $_, "\n";  # $_ 是迭代变量
}
```

将迭代器设为词法变量而非全局变量有助于避免维护问题。我们通过在其名称前加上 `my` 来实现这一点：

```
foreach my $number (0 .. 10)
{
    print $number, "\n";     # $number 是词法变量
}
```

`$number` 在循环块内是词法变量，这意味着当循环结束时它将超出作用域。

`foreach` 中的列表可以来自现有的数组：

```
my @numbers = (0 .. 10);

foreach my $number (@numbers)
{
    print $number, "\n";     # $number 是词法变量
}
```

> **CORE Note**
>
> foreach 列表值周围始终需要括号。

### 3.8.2 非标准循环退出

您可以使用 `last` 提前退出循环：

```
foreach my $number (0 .. 10)
{
    print $number, "\n";
```



```perl
last if ($number == 8); # 打印8后退出循环
}
```

类似地，next 跳到下一次迭代，忽略代码块末尾之前的所有内容：

```perl
foreach my $number (0 .. 6)
{
    # 跳过今天，其中周日 = 0，周六 = 6
    next if ($number == (localtime time)[6]);

    print $number, "\n";
}
```

上述代码将打印数字 0 到 6，但会跳过与你运行当天对应的那个数字。

redo 返回到循环块的顶部，而不评估测试条件或重置迭代变量。当你想修改迭代器的值或以其他方式再次评估循环块时，这会很有用。例如：

```perl
my @usernames = qw(Tom@foo.com Dick@foo.com harry@foo.com);
foreach my $username (@usernames)
{
    # 打印名字用于调试
    print "\tIn loop: username = '$username'\n";

    # 如果 $username 不是小写，将其改为小写并重新开始
    if ($username ne "\L$username")
    {
        $username = "\L$username";
        redo;
    }

    # 说明我们将检查此用户的记录
    print "Will check records for '$username'\n";
}
```

该程序产生如下输出：

```
In loop: username = 'Tom@foo.com'
In loop: username = 'tom@foo.com'
Will check records for 'tom@foo.com'
In loop: username = 'Dick@foo.com'
In loop: username = 'dick@foo.com'
Will check records for 'dick@foo.com'
In loop: username = 'harry@foo.com'
Will check records for 'harry@foo.com'
```

## 1.8.3 嵌套循环

循环可以无限深度嵌套。在嵌套循环内部，`next` 和 `last` 应用于它们所出现的最内层循环：

```perl
foreach my $i (0 .. 6)          # 外层循环开始
{
    foreach my $j (0 .. 6)          # 内层循环开始
    {
        # 跳过今天，其中周日 = 0
        next if (0 == localtime(time)[6]); # next $j，不是 next $i

        print "($i,$j) ";
    }

    print "\n";
}
```

next 和 last 可以应用于除最内层以外的块。要做到这一点，目标块必须有一个名称，传统上使用大写字母书写，并且始终后跟冒号 (:)。然后目标块作为参数传递给 next 或 last。例如：

```perl
#!/usr/bin/perl

use warnings;

my @now = localtime time;    # 获取当前时间
my $day = $now[6];          # 获取日期
my $hour = $now[2];         # 获取小时

OUTER:
    foreach my $i (0 .. 6)
    {
        INNER:
            foreach my $j (0 .. 6)
            {
                # 跳过星期三（周日为 0）-- 等同于 "next INNER"
                next if ($day == 3);

                # 如果已过中午，跳到本周末尾
                next OUTER if ($hour > 12);

                print "($i,$j) ";
            }
            print "\n";
    }
```

`next` 和 `last` 也常用于 while 循环中，如第 3.8.5 节所述。

### 3.8.4 for

Perl 还提供了 C 风格的 for 循环，其参数是用分号分隔的三条语句和一个代码块。第一条语句在第一次迭代之前执行一次，第二条决定该块是否再次执行，第三条在每次迭代后执行。例如：

```perl
for (my $counter = 0 ; $counter<10 ; $counter++)
{
    print $counter, "\n";
}
```

> **核心方法**
> 在 C 中，你通过遍历数组的索引来循环数组。相比之下，Perl 提供了 foreach，允许你直接遍历数组元素本身。这种方式通常更容易理解和调试。

### 3.8.5 while

另一个常见的循环结构是 while，它接受两个参数——一个返回 TRUE 或 FALSE 的测试条件，以及一个代码块，该代码块被重复执行直到测试返回 FALSE：

```perl
while ($counter++ < 10)
{
    print "$counter\n";
}

print "最终值为 '$counter'\n";  # 打印 11
```

如果测试在循环的第一次迭代时返回 FALSE，则代码块永远不会执行：

```perl
my $temp = 55;

while ($temp > 65)           # 返回 'false'，因为 $temp 是 55
{
    $air_conditioning = 1;    # 永远不会执行
}
```

正如 if 有对应的 unless，while 也有对应的否定形式 until。while 和 until 都可以使用后缀形式：

```perl
$bid_price += $increment until ($bid_price >= $highest_bid);
```

### 3.8.6 map

Perl 最强大的函数之一是 map，它对列表的每个元素执行代码块。输入列表中的当前元素被赋给 `$_`。
例如，以下代码将 1 到 10 的立方赋值给 @cubes：

```perl
my @cubes = map {$_ ** 3} (1 .. 10);
print "@cubes\n";
```

> **核心提示**
> 代码块和输入列表之间不应出现逗号。

因为 map 返回一个列表，而列表可以包含任何标量值，我们可以修改代码块使其返回字符串，利用变量插值和 .（连接）运算符：

```perl
my @cubes = map {"\n$_ -> " . $_ ** 3} (1 .. 10);
print "@cubes\n";
```

因为 print 接受参数列表，我们甚至不必将结果列表赋值给 @cubes。我们的代码可以压缩成一行：

```perl
print map {"\n$_ -> " . $_ ** 3} (1 .. 10);
```

以下示例为输入列表的每个元素加上单引号：

```perl
my @words = qw(beef hubcap luge);
my @quoted = map {"'$_'"} @words;
print "@quoted\n";          # 打印 'beef' 'hubcap' 'luge'
```

如果代码块对某次迭代返回空列表，则不会向输出列表添加任何元素：

```perl
my @words = qw(beef hubcap luge);
my @quoted = map {$_ eq "beef" ? $_ : ()} @words;
print "@quoted\n";          # 打印 '"beef"'

my $length = @quoted;
print "$length element(s)\n";
```

如果代码块返回包含多个元素的列表，结果列表甚至可能比原始列表更长：

```perl
my @words = qw(beef hubcap luge);
my @doubled = map {($_, $_)} @words;
print "@doubled\n";       # 打印 'beef beef hubcap hubcap luge luge'
```

### 3.8.7 grep

grep 类似于 map，它将代码块应用于列表的每个元素。然而，grep 期望其代码块为输入列表的每个元素返回 TRUE 或 FALSE。如果代码块返回 TRUE，`$_` 将被放入输出列表：

```perl
my @letters = ('a' .. 'z');
my @before_m = grep {$_ lt 'm'} @letters;  # 对 a 到 l 为真
print "@before_m\n";    # 打印 'a b c d e f g h i j k l'
```

> **核心提示**
> 与 map 一样，代码块和输入列表之间不应出现逗号。

这是另一个例子：

```perl
my @animals = ("aardvark", "armadillo", "zebra", "crocodile");
@has_nine_letters = grep { length($_) == 9 } @animals;
print "@has_nine_letters\n";  # 打印 'armadillo' 和 'crocodile'
```

## 3.9 排序

如我们在第 2.7.1 节所见，Perl 的内置 sort 函数接受列表作为输入并返回列表：

```perl
@sorted = sort @unsorted;
```

输入和输出列表的长度始终相同。sort 不会移除相同的项，如下例所示：

```perl
my @characters = qw(a w b q # - = z w);
my @sorted = sort @characters;
print join '..', @sorted;  # 打印 '#..-..=..a..b..q..w..w..z'
print "\n";
```

### 3.9.1 数字排序

```perl
@count = sort (10, 9, 8, 7, 6, 5, 4, 3, 2, 1);

print join '..', @count;  # 打印 '1..10..2..3..4..5..6..7..8..9'
print "\n";
```

因为 10 和 1 以相同的字符开头，所以它们被类似地排序，就像字符串 `a` 和 `an` 一样。

可以通过在输入列表之前插入代码块来修改 `sort` 使用的算法。`sort` 对输入列表中的元素对反复调用代码块，其中第一个元素称为 `$a`，第二个称为 `$b`。（变量 `$a` 和 `$b` 是特殊的，它们的名称不能更改。）代码块必须返回 -1（表示 `$a` 排在 `$b` 之前）、0（表示 `$a` 和 `$b` 相等）或 1（表示 `$a` 排在 `$b` 之后）。默认情况下，`sort` 使用 Perl 内置的 `cmp` 运算符，该运算符按其 ASCII 值比较任意两个标量。我们可以将上述代码重写为：

```perl
@count = sort {$a cmp $b} (10, 9, 8, 7, 6, 5, 4, 3, 2, 1);

print join '..', @count;  # 打印 '1..10..2..3..4..5..6..7..8..9'
print "\n";
```

要按数字顺序对列表元素进行排序，我们使用 Perl 的 `<=>`（数字比较，或"太空船"）运算符：

```perl
@count = sort {$a <=> $b} (10, 9, 8, 7, 6, 5, 4, 3, 2, 1);
print join '..', @count;  # 打印 '1..2..3..4..5..6..7..8..9..10'
print "\n";
```

反转 sort 输出的一个简单方法是交换 `$a` 和 `$b`：

```perl
@count = sort {$b <=> $a} (1 .. 10);
print join '..', @count;  # 打印 '10..9..8..7..6..5..4..3..2..1'
print "\n";
```

### 3.9.2 自定义排序例程

与 `sort` 一起使用的代码块可以如我们所愿那样复杂。例如，我们知道可以按键顺序显示哈希的内容：
```



# 第 86 章 第 3 章 扩展你的 Perl 词汇量

```perl
#!/usr/bin/perl

use warnings;

%hash = ("elephant" => "trunk",
         "anteater" => "snout",
         "toucan" => "beak");

# Print keys and values, sorted by keys
foreach $key (sort keys %hash)
{
    print "'$key' => '$hash{$key}'\n";
}
```

利用自定义例程，我们可以按值对哈希进行排序显示。为此，我们比较的是 `$hash{$a}` 和 `$hash{$b}`，而不是 `$a` 和 `$b`：

```perl
#!/usr/bin/perl

use warnings;

%hash = ("elephant" => "trunk",
         "anteater" => "snout",
         "toucan" => "beak");

# Print keys and values, sorted by values
foreach $key (sort {$hash{$a} cmp $hash{$b}} keys %hash)
{
    print "'$key' => '$hash{$key}'\n";
}
```

可以用子程序名（参见第 4 章）代替代码块。当同一例程需要在多处使用时，这会很有用。

## 核心提示

> `$a` 和 `$b` 是排序例程中的特殊变量。即使启用了 `use strict`（参见第 6.1.3 节），它们也不需要声明。

## 核心建议

> 避免在你的程序中使用变量名 `$a` 和 `$b`，以免在自定义排序例程中造成潜在的混淆。

# 3.10 文件

在第 3.1.1 节中，我们初步了解了文件句柄，它们允许 Perl 读取和写入文件。传统上，文件句柄的名称使用**全大写**。第 9 章将深入讨论文件；在本节中，我们将初步了解如何使用它们。

## 3.10.1 打开文件

要创建文件句柄并将其与文件关联，使用 Perl 内置的 `open` 命令：

```perl
open FILE, "/www/index.html";
```

如果成功，这一行将打开文件 `/www/index.html` 以进行读取，使其内容可通过文件句柄 `FILE` 访问，并返回 TRUE。如果不成功，`FILE` 保持未定义状态，`open` 返回 FALSE。因此，以下是 Perl 中常见的惯用法：

```perl
my $file = "/www/index.html"; # Put filename in scalar

open FILE, $file
    or die "Could not open '$file' for reading: $! ";
```

如果 `open` 成功，Perl 的短路 `or` 运算符会在不评估其第二个参数的情况下退出（参见第 3.6 节）。如果 `open` 失败，它返回 FALSE——此时 `or` 会评估其第二个参数，即对 `die` 的调用。

`die` 立即终止程序的执行，向父进程指示发生了错误。`die` 接受可选的参数列表，这些参数在程序退出前被发送到 `STDERR`。`die` 的参数通常包含特殊变量 `$!`，它包含最新的错误消息。

> 如果 `die` 的最后一个参数不以 `NEWLINE` 结尾，Perl 会自动添加程序名称和发生错误的行号。

注意，上述惯用法使用的是 `or`，而不是 `||`。由于 `&&` 和 `||` 与其参数的结合比对应的英文单词更紧密，因此使用 `||` 实现相同效果时需要加括号：

```perl
my $file = "/www/index.html";

open (FILE, $file)         # Use parens with || to avoid problems
    || die "Could not open '$file' for reading: $! ";
```

由于 `open` 在无法打开文件时返回 FALSE，因此它也可以放在 `if` 语句中：

```perl
if (open FILE, $file)
{
    print "The file is open!\n";
}
else
{
    print "Ack!  Something terrible happened!  Abandon ship!\n";
    die "Perl's message: $! ";
}
```

当你需要在 `open` 失败时执行多条语句，这种技术就很有用。

> 有关 `open` 用法的教程，可以通过输入 `perldoc perlopentut` 获取。

## 3.10.2 写入和追加

到目前为止，我们只打开了文件进行读取。要打开文件句柄进行写入，使用与之前相同的语法，但在文件名前加上 `>`。要向该文件写入数据，使用 `print` 并指定文件句柄：

```perl
my $file = "/www/index.html";

open FILE, ">$file"
    or die "Could not open '$file' for writing: $! ";

print FILE "This sentence is written to '$file'.\n";
```

打开文件句柄进行写入会销毁关联文件中可能包含的任何内容。我们也可以通过在文件名前加上 `>>` 来追加到文件，将内容添加到可能已有的内容之后。如果文件之前不存在，则会创建该文件。例如：

```perl
my $file = "/www/index.html";

open FILE, ">> $file"
    or die "Could not open '$file' for appending: $! ";

print FILE "This sentence is appended to '$file'.\n";
```

你也可以选择在文件名前加上 `<` 来打开文件进行读取。如果没有 `>` 或 `>>`，则假定为 `<`。

## 3.10.3 关闭文件句柄

当你使用完文件句柄后，使用 `close` 加上文件句柄名称：

```perl
close FILE;
```

当程序退出时，任何打开的文件句柄都会自动关闭。理论上，这意味着程序不必显式关闭文件句柄。然而，由于打开的文件句柄会消耗内存，因此最好使用 `close`。

## 3.10.4 使用 `<>` 遍历文件

许多 Perl 程序逐行读取文本文件，在继续下一行之前对每一行执行一项任务。`<>` 运算符是 Perl 中最常见的实现方式。

在第 3.3 节中，我们了解了如何使用 `<>` 获取以 `NEWLINE` 结尾的单个输入行。在 `while` 循环中，`<>` 每次从文件读取一行到 `$_`。当没有未读取的行时，`<>` 返回 `undef`（被视为 FALSE），从而退出循环。例如：

```perl
my $filename = 'file.txt';
open FILE, $filename or die "Cannot read '$filename': $! ";

while (<FILE>)
{
    print $_; # Prints current line to STDOUT
}

close FILE;
```

由于 `print` 在没有给定参数时默认使用 `STDOUT` 和 `$_`，而且 `while (<FILE>)` 将 `FILE` 的逐行内容置于 `$_` 中，因此我们可以用单行代码显示 `FILE` 的内容：

```perl
print while (<FILE>);
```

如果在期望列表的地方使用 `<>`（参见第 4.2.5 节），它会将整个文件作为一个列表返回，每行作为一个元素。例如：

```perl
my $filename = "/www/index.html";
open FILE, $filename or die "Cannot read '$filename': $! ";

@contents = <FILE>; # Each line of FILE is an element of @contents
close FILE;

print @contents; # Displays the contents of $file
```

`print` 接受参数列表，而 `<FILE>` 可以返回列表值。因此，我们可以直接显示文件内容：

```perl
my $filename = "/www/index.html";
open FILE, $filename or die "Cannot read '$filename': $! ";

print <FILE>; # Display the contents of $filename
```

我们可以通过调用 `sort` 在 `print` 和 `<>` 之间来对文件的行进行排序：

```perl
my $filename = "/www/index.html";
open FILE, $filename or die "Cannot read '$filename': $! ";

print sort <FILE>;  # Display the sorted lines of $filename
```

## 3.10.5 向程序发送数据

要将文本发送到另一个程序的标准输入，在程序名称前加上 `|`（"竖线"或"管道"），并像打开文件一样 `open` 它：

```perl
my $sendmail = '/usr/lib/sendmail -t';

open SENDMAIL, "|$sendmail " or
    die "Cannot open '$sendmail': $! ";
```

任何发送到 `SENDMAIL` 的文本都会被视为 `sendmail` 程序 `STDIN` 的输入。由于 `sendmail` 期望在其 `STDIN` 上收到电子邮件消息，我们可以用以下方式发送邮件：

```perl
print SENDMAIL 'From: reuven@lerner.co.il', "\n";
print SENDMAIL 'To: president@whitehouse.gov', "\n";
print SENDMAIL "\n"; # Separate headers from the mail body
print SENDMAIL "Howdy!\n";
close SENDMAIL;
```

类似地，我们可以读取外部程序的标准输出。将管道字符（`|`）放在程序名称之后，然后照常调用：

```perl
my $ls = '/bin/ls';
open (LISTING, "$ls |") or die "Cannot open '$ls': $! ";

print while (<LISTING>);

close (LISTING);
```

该程序遍历 `ls` 产生的每一行，将它们打印到 `STDOUT`。

# 3.11 内置变量

Perl 有许多内置变量，其中大多数看起来名字古怪，完全由符号组成。最知名的是 `$_`，它通常承担默认的标量值。本节介绍其中一些变量，以及如何在程序中使用它们。有关 Perl 内置变量的完整列表，请参见 `perldoc perlvar`。

## 3.11.1 命令行参数

传递给程序的任何命令行参数都放在 `@ARGV` 中。例如，以下程序打印其命令行参数：

```perl
#!/usr/bin/perl
# filename: print-args.pl

use warnings;

my $counter = 0;
foreach my $arg (@ARGV)
{
    print "$counter) $arg\n";
    $counter++;
}
```

以下代码确保至少向程序传递了一个参数：

```perl
die "No arguments here!\n" unless @ARGV;
```

由于 `unless` 期望标量参数，`@ARGV` 提供了一个标量——即 `@ARGV` 中的元素数量（参见第 2.6.2 节）。如果该数量为 0（或 FALSE），则 `unless` 会调用 `die`。

## 3.11.2 当前程序名称

特殊变量 `$0` 包含当前被调用的程序名称，包括其完整路径。程序始终可以用 `$0` 来标识自己：

```
#!/usr/bin/perl
use warnings;
print "My name is '$0'\n";
```

> C语言程序员可能会认为 $ARGV[0] 包含程序名。事实并非如此。相反，它包含第一个参数。

通过 -e 标志运行的单行程序，其程序名为 -e：

`perl -e 'print $0;'`    # 输出 -e

## 3.11.3 当前进程 ID

特殊变量 $$ 包含当前正在执行的 Perl 进程的进程 ID。现代操作系统通常会为每个正在执行的程序分配一个唯一的进程 ID。

要创建一个与其他进程冲突概率很低的临时文件，可以将 $$ 与时间和随机数结合：

```
my $time = time;
my $random = int rand 1000;
$filename = "/tmp/$$-$time-$random";
open TEMP, ">>$filename"
    or die "Cannot append to '$filename': $! ";
```

即使同一程序的多个副本同时执行，每个副本都有唯一的进程 ID。（有关使用 IO::File 对象创建临时文件的更可靠方法，请参见第 9.3.6 节。）

在日志文件中指定进程 ID 通常是个好主意：

```
open LOG, ">>$logfile" or die "Cannot append to '$logfile': $! ";
```

```
print LOG "[$0 / $$]: Error ($error_message)\n";  # 名称和进程 ID
close LOG;
```

## 3.11.4 输出自动刷新

当 Perl 程序调用 print 时，输出不会立即写入文件句柄。相反，它会被放入一个称为缓冲区的变量中。当缓冲区填满时，数据会被清空，或者说刷新到文件中。

要在每次调用 print 后自动刷新输出，将内置 Perl 变量 $| 设置为 TRUE：

```
$| = 1;
```

在 Perl 术语中，这有时被称为使文件句柄变热（hot）。

## 3.11.5 环境变量

操作系统通常使用环境变量来跟踪进程信息。每个进程都有自己的环境，其中一些由操作系统设置（例如 PPID，表示当前 Unix 进程的父进程 ID）。其他环境变量，如 PATH，可以由单个用户和程序修改。环境变量通常从父进程传递给其子进程。

Perl 通过 %ENV 哈希提供对环境变量的访问。键是环境变量的名称，值是这些变量的值。例如，当前的 PATH 可通过 $ENV{PATH} 获取。

以下程序显示当前环境：

```
#!/usr/bin/perl

use warnings;

foreach my $key (sort keys %ENV)
{
    print "'$key' => '$ENV{$key}'\n";
}
```

> **核心提示**
>
> 在进程中修改环境变量只会影响该进程，以及可能该进程的子进程。它对其他进程没有影响。

## 3.12 数据操作函数

Perl 提供了许多操作列表和标量的内置函数。本节介绍一些最常见和有用的函数。

### 3.12.1 pack 和 unpack

Perl 最强大的两个函数是 pack 和 unpack。与 join 和 split 类似，pack 将数值列表转换为标量，unpack 将标量转换为列表。然而，join 和 split 将标量视为具有可变长度字段的记录，而 pack 和 unpack 处理固定长度的字段。

例如，假设一个简单的宴会名单，其中每条记录包含一个 21 字符的姓名字段、一个 20 字符的描述字段、一个两位的桌号，以及一个一位的是否出席指示：

```
Barbara Lerner        Mother              1 Y
Bill Clinton         Former president    96N
Arnold Schwarzenegger Bigger actor & director25N
```

unpack 可以将每行信息转换为一个数值列表。unpack 接受两个参数：第一个是描述输入数据类型的模板，第二个包含数据本身。

unpack 模板是一个包含字母（可选地由空格字符分隔）的字符串，其中每个字母表示该字段包含的数据类型。模板 a a a a 表示四个字符字段，每个字段一个字符长。每个字段的长度可以通过在每个字符后放置数字来从默认值 1 更改。因此 a21 a20 a2 描述了我们的宴会名单——一个 21 字符的文本字段，后跟一个 20 字符的文本字段，后跟一个两字符的文本字段，后跟一个一字符的文本字段。

如果前面的名单被读入文件句柄 ROSTER，可以用以下方式检索和显示各列：

```
while (<ROSTER>)
{
    # 将 $_ 解包为一个 21 字符字符串、一个 20 字符
    # 字符串、一个 2 字符字符串和一个 1 字符字符串
    @people = unpack "a21 a20 a2 a", $_;

    # 打印它们
    print join("\t", @people), "\n";
}
```

使用 H 模板字符，unpack 可以将 ASCII 字符串转换为十六进制值列表：

```
$hex = unpack "H10", "howdy"; # 十六进制字符串，高字节在前
print在那儿，我们看完了：
print "$hex\n"; # 输出 "686f7776479"
```

等一下，我需要重新输出正确格式。让我重新整理：

[content]
```
#!/usr/bin/perl
use warnings;
print "My name is '$0'\n";
```

> C 语言程序员可能会认为 $ARGV[0] 包含程序名。事实并非如此。相反，它包含第一个参数。

通过 -e 标志运行的单行程序，其程序名为 -e：

`perl -e 'print $0;'`    # 输出 -e

## 3.11.3 当前进程 ID

特殊变量 $$ 包含当前正在执行的 Perl 进程的进程 ID。现代操作系统通常会为每个正在执行的程序分配一个唯一的进程 ID。

要创建一个与其他进程冲突概率很低的临时文件，可以将 $$ 与时间和随机数结合：

```
my $time = time;
my $random = int rand 1000;
$filename = "/tmp/$$-$time-$random";
open TEMP, ">>$filename"
    or die "Cannot append to '$filename': $! ";
```

即使同一程序的多个副本同时执行，每个副本都有唯一的进程 ID。（有关使用 IO::File 对象创建临时文件的更可靠方法，请参见第 9.3.6 节。）

在日志文件中指定进程 ID 通常是个好主意：

```
open LOG, ">>$logfile" or die "Cannot append to '$logfile': $! ";
```

```
print LOG "[$0 / $$]: Error ($error_message)\n";  # 名称和进程 ID
close LOG;
```

## 3.11.4 输出自动刷新

当 Perl 程序调用 print 时，输出不会立即写入文件句柄。相反，它会被放入一个称为缓冲区的变量中。当缓冲区填满时，数据会被清空，或者说刷新到文件中。

要在每次调用 print 后自动刷新输出，将内置 Perl 变量 $| 设置为 TRUE：

```
$| = 1;
```

在 Perl 术语中，这有时被称为使文件句柄变热（hot）。

## 3.11.5 环境变量

操作系统通常使用环境变量来跟踪进程信息。每个进程都有自己的环境，其中一些由操作系统设置（例如 PPID，表示当前 Unix 进程的父进程 ID）。其他环境变量，如 PATH，可以由单个用户和程序修改。环境变量通常从父进程传递给其子进程。

Perl 通过 %ENV 哈希提供对环境变量的访问。键是环境变量的名称，值是这些变量的值。例如，当前的 PATH 可通过 $ENV{PATH} 获取。

以下程序显示当前环境：

```
#!/usr/bin/perl

use warnings;

foreach my $key (sort keys %ENV)
{
    print "'$key' => '$ENV{$key}'\n";
}
```

> **核心提示**
>
> 在进程中修改环境变量只会影响该进程，以及可能该进程的子进程。它对其他进程没有影响。

## 3.12 数据操作函数

Perl 提供了 Spine Spine SpineI need to continue with the data manipulation functions section. Let me continue where I left off before the error.

**3.12.1 pack and unpack** (continued)

Using the H template character, unpack can turn an ASCII string into a list of hex values:

```
$hex = unpack "H10", "howdy"; # Hex string, high nybble first
print "$hex\n"; # prints "686f7776479"
```

To separate the hex digits, use H2 five times (once for each digit), assign the output to an array, and interpolate the array into a double-quoted string:

```
@hex = unpack "H2 H2 H2 H2 H2", "howdy";
print "\@hex\n"; # prints "68 6f 77 64 79"
```

Even better, we can use join:

```
print join ' ', unpack "H2 H2 H2 H2 H2", "howdy";
```

pack does the opposite of unpack, encoding a list of arguments into a single scalar based on a template. For example:

```
$output = pack "A7", "abcdefg"; # Grab a seven-character string
print '$output\n'; # prints abcdefg
```

If the template specifies more characters than exist in the input, a A template adds SPACE characters to its output:

```
$output = pack "A10", "abcdefg"; # Grab more characters than exist
print '$output\n'; # prints 'abcdefg    '
```

The a template adds NULL characters (ASCII 0) instead of SPACE:

```
$output = pack "a10", "abcdefg"; # Grab more characters than exist
print '$output\n'; # prints "abcdefg^@^@^@^"
```

If the template specifies fewer characters than the input provides, the remaining characters are ignored:

```
$output = pack "a3", "abcdefg"; # Grab 3 characters, when 7 exist
print '$output\n'; # prints "abc"
```

pack can be used to turn binary digits into text, with the b template:

```
$greeting = pack "b16", "0001011010010010110"; # Pack 16 binary digits
print '$greeting\n'; # prints "hi"
```

```
my $string = 'Hello, Reuven!';
my $uuencoded = pack "u*", $string;
print $uuencoded, "\n";
```

We can uudecode with unpack:

```
$uudecoded = unpack "u*", $uuencoded;
```

The full list of template characters for pack and unpack is available by typing `perldoc -f pack`.

### 3.12.2 reverse

reverse returns a new list whose elements are in the opposite order from the input list.

```
@array = ("abc", "def", "ghi", "jkl");
```

```
# prints 'Old: abc def ghi jkl'
print "Old: ", join ' ', @array, "\n";
```

```
@reversed_array = reverse @array;
```

```
# prints 'New: ghi def abc'
print "New: ", join ' ', @reversed_array;
print "\n";
```

> **CORE Note**
>
> reverse does not modify its input. Like sort, it returns a list value that is based on its input.

reverse can also reverse a scalar:

```
$scalar = "abcdefghijkl";
print "Old: $scalar\n";    # prints 'Old: abcdefghijkl'
$reversed = reverse $scalar;
print "New: $reversed\n";    # prints 'New: lkjihgfedcba'
```

Using reverse on a hash turns its keys into values and vice versa:

```
%by_value = reverse %by_key;
```

Once this code has been executed, the keys of %by_value are the values of %by_key, and vice versa.

> **CORE Alert**
>
> *Unlike the keys of a hash, the value need not be unique. Reversing a hash thus has the potential to clobber one or more values in your hash.*

### 3.12.3 substr

substr lets us work with a subset of characters in a string. With two arguments (a string and an index), it returns the string beginning with that index. The index of the first character in a string is 0:

```
$string = "abcdefghij";
$substring = substr($string, 6);
print $substring, "\n";              # Prints 'ghij' +newline
```

An optional third argument indicates the maximum number of characters to return:

```
$string = "abcdefghij";
$first_three = substr($string, 0, 3);  # 3 chars, starting with 0
print $first_three, "\n";             # Prints 'abc' +newline
```

Use a negative offset to retrieve characters from the end of the string:

```
$string = "abcdefghij";
$last_four = substr($string, -4, 4);
print $last_four, "\n";              # Prints 'ghij' +newline
```

If the length is negative, substr will leave that many characters:

```
$string = "abcdefghij";
$past_c = substr($string, 3, -2);
print $past_c, "\n";                # Prints 'defgh' +newline
```

If used on the left-hand side of an assignment, substr can modify one or more characters of a scalar:

```
$string = "abcdefghij";
substr($string, 2, 3) = "QQQQ";
print $string, "\n";                 # Prints 'abQQQQghij' + newline
```

Notice how the number of removed characters does not have to equal the number of inserted characters.



## 3.12.4 index 和 rindex

`index` 和 `rindex` 在标量中搜索字符串，返回找到的第一个匹配项的索引：

```
print index "elephant", "p";   # 打印 3
```

类似地：

```
print index "elephant", "t";   # 打印 7
```

`index` 返回搜索目标首次出现的位置。`rindex` 返回搜索目标最后一次出现的位置。因此：

```
print index "banana", "n";   # 打印 2
print rindex "banana", "n";   # 打印 4
```

> 如果未找到搜索目标，`index` 返回 -1。由于这个特性，不要这样写：
> 
> ```
> print "Found!"
>     if (index $string, $substring);   # 不会起作用
> ```
> 
> 相反，请使用：
> 
> ```
> print "Found!"
>     unless (index $string, $substring == -1);   # 会起作用
> ```

Unix 命令 `dirname` 和 `basename` 从完整路径名中提取目录名和文件名。对于文件 `/usr/bin/emacs`，`dirname` 将返回 `/usr/bin`，而 `basename` 将返回 `emacs`。`rindex` 和 `substr` 使得模拟这些命令成为可能：

```
my $path_name = "/usr/bin/emacs";
my $last_slash = rindex $path_name, "/";
my $dirname = substr $path_name, 0, $last_slash;
my $basename = substr $path_name, ($last_slash + 1);
```

```
print "Dirname: '$dirname'\n";
print "Basename: '$basename'\n";
```

我们也可以使用 `split` 和 `join`：

```
my $path_name = "/usr/bin/emacs";
my @path = split '/', $path_name;
my $basename = $path[$#path];
my $dirname = join '/', @path[0 .. ($#path-1)]; # 数组切片
```

```
print "Dirname: '$dirname'\n";
print "Basename: '$basename'\n";
```

第二个版本的程序比第一个慢大约四倍，所以尽管完成任务可能不止一种方法，但要考虑对程序效率的影响。将标量转换为列表再转换回来比直接处理标量要慢。`index` 和 `rindex` 可以搜索任何字符串，而不仅仅是单个字符：

```
print index "abracadabra", "ac";    # 打印 3 ('ac' 从 3 开始)
```

`rindex` 工作方式类似，返回匹配字符串中第一个字符的索引：

```
print rindex "abracadabra", "ac";    # 打印 3
```

## 3.13 运行外部程序

Perl 常被视为一种“胶水”语言，使其能够将其他程序粘合在一起。在本节中，我们将讨论一些与其他程序交互的方式。

### 3.13.1 反引号

第 2.5.3 节描述了单引号和双引号之间的区别。Perl 还支持第三种引号，称为 *反引号* (\`)。反引号内的内容被视为要从操作系统的 shell 执行的程序（和参数）。反引号返回该命令可能发送到其标准输出的任何内容。

### 3.13 运行外部程序 101

例如，Linux 系统有一个程序 `/usr/bin/uptime`，它显示系统负载以及计算机运行了多长时间。使用反引号，我们可以将 `uptime` 的输出放入标量变量中：

```
my $load = `/usr/bin/uptime`;  # $load 包含 /usr/bin/uptime 的输出
print $load;                    # 打印负载，包括换行符
```

任何程序都可以在反引号中执行。返回的标量值可以包含多行文本：

```
my $listing = `ls /usr/local/apache`;   # listing 包含换行符
print $listing;                         # 打印 listing
```

如果我们将反引号赋值给数组，则返回值的每一行都被赋值给该数组的一个元素：

```
my @listing = `ls /usr/local/apache`;   # 将 listing 赋值给 @listing

# 对目录内容进行排序
foreach my $filename (sort @listing)
{
    print "$filename";
}
```

我们可以将所有这些压缩为一行：

```
print sort `ls /usr/local/apache`;
```

有关允许我们处理目录的 Perl 内置函数，请参见第 9.11.3 节。

> **核心注意事项**
>
> 如果指定的程序不在你的 Perl 程序的 `PATH`（即 `$ENV{PATH}`）中，反引号将返回 `undef`。出于这个原因，以及为了你的系统安全，应使用程序的完整路径名，而不是依赖于 `PATH`。如果启用了 `use warnings` 且找不到指定的程序，Perl 会给出相应的警告。

### 3.13.2 qx

变量会像双引号一样被插值到反引号中：

```
my $directory = '/usr/local/apache';
my $listing = `ls $directory`; # 赋值（多行）listing
print $listing; # 打印 listing
```

`qx` 是通用的反引号运算符，类似于 `q` 和 `qq`，并允许使用相同的分隔符：

```
my $load1 = qx{/usr/bin/uptime};
my $load2 = qx!/usr/bin/uptime!;
my $load3 = qx=/usr/bin/uptime=;
```

要执行外部程序而不检索其值，请使用内置的 `system` 命令。

传递单个标量参数时，`system` 要么将参数交给 shell（如果参数包含 shell 元字符），要么自行执行。执行的程序可以通过写入标准输出来在屏幕上显示内容。例如：

```
system "ls $directory"; # 最好作为列表传递；见下文
```

传递参数列表时，`system` 假定第一个参数是要执行的程序的名称，其余列表参数应作为外部程序的参数传递。例如：

```
system $progname, $arg1, $arg2, $arg3;
```

> **核心警告**
>
> 使用 `system` 和 `exec`（将在下一节描述）可能很棘手，并且可能有安全隐患。在生产系统上使用这些函数之前，请阅读 Perl 安全文档（`perldoc perlsec`）。

### 3.13.3 exec

要使用另一个程序替换当前运行的程序，请使用 `exec`。`exec` 与 `system` 类似，可以接受一个或多个参数。使用 `exec` 会结束程序的执行：

```
print "Before exec.\n"; # 会打印一些内容
exec "/bin/date"; # 将执行 /bin/date
print "After exec.\n"; # 永远不会执行
```

## 3.13 运行外部程序 103

当 `use warnings` 处于活动状态时，它将指出第三行无法执行：

```
Statement unlikely to be reached at - line 3.
    (Maybe you meant system() when you said exec()?)
Before exec.
Wed Mar  7 12:42:53 IST 2001
```

如果指定的程序不存在，`exec` 失败并将控制权返回给 Perl 程序：

```
print "Before exec.\n";
exec "/bin/foo/bin/date";  # 不存在！
print "After exec.\n";      # 会打印，因为 exec 失败了
```

要避免警告，请使用 `or` 和 `die`，并在必要时显示 `$!`：

```
print "Before exec.\n";  # 会打印
exec "/bin/foo/bin/date" or die "exec did not work: $! ";
print "After exec.\n";    # 不会打印
```

### 3.13.4 exec 和 system 的返回码

`system` 和 `exec` 不返回它们执行的程序的输出。但是，它们确实返回一个 *状态码*，表示成功或失败。（当然，`exec` 永远不会返回成功的状态码。）状态码为 0 表示程序成功退出：

```
$result = system "/bin/date";
print "Result = '$result'\n";
```

在我的机器上，我得到：

```
Wed Mar  7 12:53:37 IST 2001
Result = '0'
```

内置变量 `$?` 也包含状态码，并且更可靠：

```
system "/bin/date";
print "Result = '$?'\n";   # 更可靠
```

## 1.14 fork

我们通常必须将状态码除以 256 才能得到其实际含义。例如，以下代码尝试执行一个仅包含 `die` 的外部 Perl 程序：

```
system "die.pl";			# 不存在
print "Result code = '$?'\n";	# 打印代码
print "Translated code = ", $?/256, "\n";	# 翻译代码
```

你也可以使用 `$?` 来确定程序是否被信号杀死、哪个信号负责，以及程序是否留下了核心转储。有关完整描述，请参见 `perldoc perlvar`，在 `$?` 的标题下。

现代计算机可以同时执行两个程序。Perl 的内置 `fork` 函数克隆当前程序，创建两个相同的进程，取代原来的一个进程。两个进程在 `fork` 之后的行继续执行，并可以访问相同的文件句柄和环境变量（参见第 3.11.5 节）。

`fork` 返回两次，每个进程一次。在父进程中，`fork` 返回新子进程的进程 ID，而在子进程中，`fork` 返回 0。

### 1.14.1 fork 示例

此程序演示了 `fork`，包括一种区分父进程和子进程的方法。注意我们如何使用 Perl 的内置 `getppid` 函数获取新子进程的父进程 ID：

```
#!/usr/bin/perl
# filename: test-fork.pl

use warnings;
use strict;

$| = 1; # 保持缓冲区“热”

print "Before forking\n";
```



 ## 克隆当前进程

```
my $result = fork;

# 获取父进程 ID
my $ppid = getppid;
```

```
# 如果 $result 为 0，则是子进程
if ($result == 0)
{
    print "I am the child (result == $result), ";
    print "PID $$, PPID $ppid.\n";
}

# 否则，是父进程
else
{
    print "I am the parent; child's ID is ";
    print "$result, I am $$, PPID $ppid.\n";
}
```

print "After forking\n";

我的计算机显示了上述代码的以下结果：

```
Before forking
I am the parent; child's ID is 3290, I am 3289, PPID 2209.
I am the child (result == 0), PID 3290, PPID 3289.
After forking
After forking
```

文本 **Before forking** 只打印一次，因为此时只有一个进程。文本 **After forking** 打印两次，因为两个进程（父进程和子进程）都执行了该代码。

> 核心注意
---
fork 并不能保证在所有操作系统上都能工作。更多信息请查看 perlport。

## 106 第 3 章 扩展你的 Perl 词汇

Unix 程序通常使用 fork 和 exec 的组合来启动外部进程。父进程调用 fork，然后生成的子进程用另一个程序替换自身，该程序通过 exec 调用：

```
#!/usr/bin/perl
# filename: test-fork-and-exec.pl

use warnings;
use strict;

# 打印一条简短消息
print "Before forking\n";

# 调用 fork 并获取结果
my $result = fork;

# 获取父进程 ID
my $ppid = getppid;

if ($result == 0)
{
    print "I am the child (result == $result), ";
    print "PID $$, PPID $ppid.\n";
    exec "/bin/date";
}
else
{
    print "I am the parent; child's ID is ";
    print "$result, I am $$, PPID $ppid.\n";
}

print "After forking.\n";
```

After forking 只会显示一次，因为子进程永远不会执行到那一行。相反，它会用 `/bin/date` 替换自身，该程序将执行并退出：

```
Before forking
I am the parent, result 506, PID 505.
```

After forking.
I am the child, result 0, PID 506.
Sun Aug 16 01:05:07 IDT 1998

## 3.14.2 僵尸进程

如我们在 3.13.4 节中所见，进程退出时会返回一个状态码。程序可以用 exit 设置其退出状态：

```
exit;              # 返回退出状态 0
```

exit 可以接受一个参数来表示异常状态：

```
exit 1;              # 返回退出状态 1
```

这个值就是程序可以通过 `$?` 获取的值。Unix 系统通常会保持子进程存在，直到其父进程获取退出状态。如果父进程从未获取该状态，子进程就会保持为僵尸进程。如果退出状态一直未被收集，僵尸进程将持续存在，扰乱进程列表并不必要地占用系统资源。有关避免创建僵尸进程的一些技术，请参见 4.7.4 节。

## 3.15 eval

Perl 最强大的函数之一是 eval。eval 可能特别令人困惑，不仅因为它打开了制造巨大混乱的大门，还因为它的行为取决于其参数而有所不同。

### 3.15.1 标量与块调用

如果 eval 传递的是标量参数，其内容会在每次遇到 eval 时被编译并执行：

```
foreach my $counter (1 .. 10)
{
    eval qq("print \"hello\n\";");  # 等同于：print "hello\n"
}
```

在每次循环迭代中，eval 以标量参数（一个双引号字符串）被调用。eval 编译并执行该参数内的小程序。在前面的例子中，执行该参数会在 STDOUT 上产生输出。

eval 的另一个版本接受块作为输入：

```
foreach my $counter (1 .. 10)
{
    eval {print "hello\n"};    # 参数是块，不是字符串
}
```

块版本的 eval 只解析其参数一次，与周围的 Perl 程序一起编译。传递给 eval 的块参数在程序编译时必须包含有效的 Perl，而字符串参数只在执行时检查。

### 3.15.2 字符串插值

这是另一个使用标量参数的 eval 示例：

```
my $eval_string = "print 5 + 5";
eval $eval_string;
```

因为被求值的代码被视为在当前块内部，所以变量（词法变量和全局变量）都是可用的：

```
my $number = 5;
eval "print $number + $number";    # 词法变量可用
```

在 eval 字符串中定义的词法变量在 eval 结束后会超出作用域。例如：

```
my $number = 5;
eval "my $number = 10; print $number + $number";
print "\nNumber is now $number\n";
```

然而，eval 字符串内的代码可以修改全局变量。

### 3.15.3 错误代码

如果运行 eval 时发生错误，变量 `$@` 会包含该错误信息：

```
eval "pritn 5+5";                    # 故意拼写错误
print "Trapped error: '$@'\n" if $@;
```

这段代码产生以下错误信息：

```
Number found where operator expected at (eval 1) line 1, near "pritn 5"
(Do you need to predeclare pritn?)
Trapped error: "syntax error at (eval 1) line 1, near "pritn 5"
```

如果我们使用块形式的 eval，而不是字符串形式，前面的代码将无法编译，永远不会执行：

```
eval { pritn 5+5 };			# 故意拼写错误
print "Trapped error: '$@'\n" if $@;
```

因为程序可以在 eval 内部使用 die，而且 eval 块在编译时检查，许多 Perl 程序员将两者结合使用，作为一种简单的异常处理形式。一些示例请参见 4.2.6 节。

## 3.16 结论

本章概述了许多对 Perl 编程至关重要的函数和运算符。我们讨论了以下内容：

- 使用 `print` 进行基本输出
- 从用户获取基本输入
- Here 文档
- 用于处理列表和标量的函数
- 处理当前时间和日期
- 比较运算符
- 大小写修饰符
- 条件执行和逻辑运算符
- 循环结构 `foreach`、`for`、`while`、`map` 和 `grep`
- 对列表进行排序
- 从文件读取和写入文件
- Perl 的内置变量
- 使用反引号、`system` 和 `exec`
- 使用 `fork` 克隆当前进程
- 使用 `eval` 执行小型 Perl 程序

你现在已准备好处理 Perl 程序员每天编写的许多基本程序。然而，几个关键元素仍然缺失。在下一章中，我们将看到如何定义 Perl 子程序，以及如何在程序中智能地使用它们。

---

# 子程序

## 本章主题

- 声明子程序
- 子程序中的变量
- 返回值
- 上下文
- 子程序参数
- 子程序引用
- BEGIN 和 END
- 私有变量
- 信号处理程序

---

# 第 4 章

本章描述子程序，Perl 对函数和过程的称呼。到本章结束时，你应该能够自如地编写和使用 Perl 子程序。

到目前为止，Perl 的词法作用域和全局作用域之间的差异可能看起来 largely 无关紧要。子程序使作用域之间的差异更加明显，特别是当我们想在子程序内部创建或使用变量时。我们将查看子程序引用其封闭作用域内的词法变量时会发生什么，与在其自身作用域内创建新词法变量形成对比。

当子程序能够向调用者返回值时，它们特别有用。在查看子程序可以返回一个或多个值的方式之后，我们将查看 *上下文*，这是 Perl 的一个概念，即子程序可以根据调用者期望接收的内容来改变其返回值。

最后，我们将查看几个高级子程序相关主题，如子程序引用、BEGIN 和 END 块、私有变量、递归和信号处理程序。

## 4.1 子程序基础

子程序将常用执行的代码放在单个位置，是现代编程的重要组成部分。它们使我们能够在高层次上抽象工作，忽略低层实现细节。它们通过减少混乱并将每个功能放在单个位置，使代码更易于维护。它们允许我们一次性优化和调试算法，而不是必须在多个位置进行。

要在 Perl 中声明子程序，请在代码块前加上关键字 sub 和子程序名称。名称可以包含字母数字字符（包括 _），且区分大小写，所以 Print_Status 与 print_status 不同。

这是一个简单的子程序，名为 print_now，它显示当前时间和日期：

```
sub print_now
{
    my $now = localtime;     # 获取当前时间
    print "$now\n";          # 打印当前时间
}
```

程序可以通过在名称前加上与号 (&) 来调用 print_now：

```
&print_now;  # 前导 "&" 表示子程序
```

现代版本的 Perl 允许我们省略 &，如果随后添加括号：

```
print_now();  # 如果有 () 就不需要 &
```

Perl 在编译阶段查找子程序。这意味着子程序声明不需要放在程序文件的顶部，而是可以放在任何地方。事实上，传统上将它们放在程序底部。例如：

```
print_now();     # 调用 print_now

sub print_now    # 声明 print_now
```



```
{
    $now = localtime;
    print "$now\n";
}
```

## 4.2 返回值

子程序可以使用 `return` 将标量或列表值返回给调用者。不带参数时，`return` 会根据上下文返回 `undef` 或空列表（参见第 4.2.5 节）。

以下代码演示了子程序如何返回标量值，以及该值如何被赋值给变量：

```
my $five = return_five();    # 调用子程序，
                           # 将其返回值赋给变量

print "Five = $five\n";

sub return_five             # 定义一个简单的子程序
{
    return 5;               # 返回一个标量
}
```

如果子程序返回列表值，我们同样可以将返回值赋给数组或一组标量：

```
# 调用子程序，将其返回值赋给数组
my @stuff = return_five_and_ten();
print "Five = $stuff[0], Ten = $stuff[1]\n";

# 调用子程序，将其返回值赋给两个标量
my ($five, $ten) = return_five_and_ten();
print "Five = $five, Ten = $ten\n";

sub return_five_and_ten    # 定义子程序
{
    return (5, 10);        # 返回一个列表值
}
```

如果子程序返回哈希，则该哈希会被转换为键-值对列表。在这个列表中，键和值将始终保持在一起（参见第 2.7.3 节），但这些对的顺序取决于 Perl 的内部存储方式。由于我们可以用列表来赋值哈希，因此可以使用返回值来创建一个新的哈希。例如：

```
%hash = return_hash();	# 从返回值赋值哈希

sub return_hash	# 定义子程序
{
	%sub_hash = ("key1" => "value1", "key2" => "value2");

	return (%sub_hash);	# 返回哈希
}
```

### 4.2.1 隐式返回值

没有 `return` 语句时，子程序的值是最后执行语句的值：

```
sub return_number
{
	$number = 5;	# 隐式返回 5
}
```

> **核心方法**

这种隐式行为使子程序更紧凑，但也增加了代码维护的难度。

### 4.2.2 扁平化列表结果

如果子程序返回两个或多个列表，它们会被扁平化为一个列表（参见第 2.6.4 节）。在以下代码中，`@everything` 是一个扁平化的数组：

```
my @everything = return_list();
print "@everything\n";	# 打印 '1 2 3 4 5 6'
```

```
sub return_list
{
    my @first_list = (1, 2, 3);
    my @second_list = (4, 5, 6);

    # 将两个数组合并为一个列表，并返回
    # 该单个列表值
    return (@first_list, @second_list);
}
```

### 4.2.3 同时返回标量和列表

Perl 允许我们将多个标量放入列表中进行赋值：

```
my ($first, $second) = (1, 2);
```

如果左侧列表的最后一个元素是数组，它将被赋值为右侧可能剩下的所有值：

```
my ($first, $second, @rest) = (1 .. 100);
```

在前面的示例中，`$first` 被赋值为 1，`$second` 被赋值为 2，而 `@rest` 被赋值为值列表（3 .. 100）。因此，子程序返回的列表值可以赋值给一个或多个标量，后跟一个数组。例如：

```
my ($first, @rest) = sub_returning_a_list();
```

在将多个变量赋值给列表值时，请确保数组放在最后。如果我们将 `@rest` 放在 `$first` 之前，它会获取整个列表，导致标量中没有值：

```
my (@first, $last) = sub_returning_a_list(); # $last 为 undef
```

在此代码中，`@first` 被赋值为子程序返回的所有内容，而 `$last` 则被赋值为 undef。

### 4.2.4 返回引用

由于引用（参见第 2.8 节）是标量子程序也可以返回它们：

```
# 返回值是数组引用
my $fruits = return_array_reference();

# 解引用并打印其内容
foreach my $fruit (@$fruits)
{
    print "$fruit\n";
}

sub return_array_reference
{
    my @array = qw(kiwi passionfruit papaya mango);
    return \@array;
}
```

通过返回两个数组引用的列表，子程序可以避免扁平化的影响：

```
# 返回值是数组引用
my ($tropical_fruits, $berries) = return_array_references();

# 打印每种热带水果
foreach my $fruit (@$tropical_fruits)
{
    print "Tropical fruit: $fruit\n";
}

print "\n";

# 解引用并打印其内容
foreach my $berry (@$berries)
{
    print "Berry: $berry\n";
}

sub return_array_references
{
    my @tropical_fruits = qw(kiwi passionfruit papaya mango);
    my @berries = qw(cranberries blueberries cherries loganberries);

    return (\@tropical_fruits, \@berries);
}
```

正如我们在第 2.8.5 节中看到的，我们可以使用引用来构建复杂的数据结构（例如，数组的数组、哈希的数组和哈希的哈希）。子程序可以返回一个或多个对此类结构的引用：

```
# 获取数据结构
my $presidents = return_presidents();

# 打印每位总统的信息
foreach my $president (@$presidents)
{
    print "First name: $president->{FirstName}\n";
    print "Last name: $president->{LastName}\n\n";
}

# 定义子程序
sub return_presidents
{
    # 创建两个匿名哈希引用
    my $hash1 = {FirstName => "George", LastName => "Washington"};
    my $hash2 = {FirstName => "Thomas", LastName => "Jefferson"};

    # 创建一个包含两个匿名哈希引用的数组
    my @presidents = ($hash1, $hash2);

    # 返回指向我们复杂数据结构的引用
    return \@presidents;
}
```

### 4.2.5 上下文与返回值

在 Perl 中，函数可以查看调用者期望接收何种返回值，并可以相应地改变返回值。这种功能称为*上下文*，它很强大，但对初学者来说可能会令人困惑。

例如，内置的 localtime 函数在标量上下文中（即 localtime 左侧的项期望标量值时）返回一个易于阅读的字符串：

```
my $localtime = localtime time;
print "$localtime\n";    # 打印 'Thu Sep  9 22:02:00 1999'
```

```
my @now = localtime time;  # @now 获取当前日期/时间

foreach my $element (@now)
{
    print "$element\n";    # 每个元素单独打印一行
}
```

由于函数通过查看其紧邻的左侧来确定上下文，我们可以通过在函数名前加上 scalar 关键字来强制标量上下文：

```
my @now = scalar localtime time;  # 标量上下文，即使 @now
                                   # 是数组

foreach my $element (@now)
{
    print "$element\n";            # 只打印一行
}
```

在前面的示例中，@now 包含一个元素，即 localtime 在标量上下文中返回的文本字符串。我们同样可以通过在左侧加上括号来强制列表上下文：

```
my ($stuff) = localtime time;  # 强制列表上下文
print "Stuff = '$stuff'\n";    # 打印当前时间的秒数
```

因为 localtime 在数组上下文中返回列表（参见第 3.2 节），所以 `$stuff` 被赋值为该列表的第一个元素——从当前时间起的秒数。

正如 Perl 的内置函数可以根据上下文修改其输出一样，用户编写的子程序也可以通过使用内置的 wantarray 函数来实现。wantarray 可以返回 undef（也称为*空上下文*，当不期望返回值时）、FALSE（在标量上下文中）或 TRUE（在数组上下文中）。以下程序演示了 wantarray 和上下文的使用：

```
#!/usr/bin/perl

use strict;
use warnings;

do_we_want_an_array();                 # 无上下文

my @array1 = do_we_want_an_array();    # 数组上下文
```

```
my @array2 = scalar do_we_want_an_array();  # 强制标量上下文

my $scalar1 = do_we_want_an_array();        # 标量上下文
my ($scalar2) = do_we_want_an_array();      # 强制列表上下文

# 定义子程序
sub do_we_want_an_array
{
    if (! defined(wantarray))    # 未定义
    {
        print "No return value expected.\n";
    }

    elsif (wantarray)            # 已定义且为真
    {
        print "An array return value expected.\n";
    }

    elsif (!wantarray)           # 已定义且为假
    {
        print "A scalar return value expected.\n";
    }
}
```

上下文也解释了为什么我们可以这样写：

```
if (@array1 == @array2)
{
    print "They are of equal lengths.\n";
}
```

`==` 运算符强制其参数进入标量上下文。因为数组在标量上下文中返回其长度，所以前面的代码比较的是长度，而不是它们的内容。

相比之下，print 接受一个参数列表，这意味着其参数始终处于数组上下文。这就是为什么我们不应该这样写：

```
print localtime, "\n";      # 可能不是我们想要的
```

我们可以通过在标量上下文中调用 localtime 来避免必须将其输出赋给标量：

```
print scalar localtime, "\n";     # 强制标量上下文
```



 localtime 向左看，看到 scalar 关键字，然后在标量上下文中执行。如果没有 scalar，localtime 只会看到 print，而那是数组上下文。

## 4.2.6 异常

如果发生错误，子程序应该返回什么？在 C 和 C++ 中，通常返回 0 或 -1 来表示问题。但如果子程序返回 0，我们如何区分合法的 0 值和错误呢？许多 Perl 程序员选择返回 undef 来表示发生了错误。例如，下面的子程序让我们能够区分用户输入的 0 和空字符串：

```
sub get_input
{
    print "Enter something: ";  # Print a message to the user
    my $input = <>;             # Get a number
    chomp $input;                # Remove the trailing newline

    if ($input eq "")          # Return undef if $input is empty
    {
        return undef;
    }
    else                       # Otherwise return the input
    {
        return $input;
    }
}
```

虽然 Perl 子程序通过返回 undef 来表示错误或异常情况很常见，但高级程序员通常使用其他技术。例如，子程序可以用 die 表示异常，而其调用者可以用 eval 捕获该异常（参见第 3.15.3 节）。你可以在 perldoc -f eval 中阅读这种技术的完整解释。

## 4.3 子程序中的变量

到目前为止，词法变量和全局变量之间的差异似乎相对较小。然而，当与子程序结合时，两者的行为非常不同。

> 变量作用域，特别是它与子程序的交互，常常让 Perl 新手感到困惑。请密切关注词法变量和全局变量之间的区别，以避免混淆。

### 4.3.1 子程序中的词法变量

在子程序中声明的词法变量在子程序返回时会超出作用域，正如我们所预期的。利用词法变量，我们可以创建仅存在于子程序内部的变量：

```
# Before the subroutine
print "foo is ", (defined $foo ? "" : "un"), "defined\n";

# Invoke the subroutine
subroutine();

# After the subroutine
print "foo is undefined\n" unless (defined $foo);

sub subroutine
{
    my $foo = 10;
    print "foo is ", (defined $foo ? "" : "un"), "defined\n";
}
```

$foo 是一个词法变量，在子程序内部声明并赋值。因为它是词法变量，我们不必担心 $foo 的值在子程序退出后会影响我们的程序。仅凭这一点，词法变量几乎总是优于全局变量。

如果子程序声明的词法变量名称与外部块中的词法变量相同，则内部（子程序）词法变量会遮蔽外部变量。从子程序内部无法访问外部变量：

```
my $x = 5;                         # $x is a lexical, value 5

print "Before, x = '$x'.\n";     # $x is 5
print_during();                 # Calls the subroutine
```

```
print "After, x = '$x'\n";	# $x is 5, since subroutine's $x
									 # went out of scope

sub print_during
{
	my $x = 10;				 # New $x overshadows other $x
	print "During, x = '$x'\n";	 # Prints inner $x
}
```

### CORE 方法

在子程序及其调用者中使用相同的变量名是合法的，不会产生任何警告。然而，使用相同的变量名会使代码难以维护。使用冗长、明确的变量名可以减少这种混淆的可能性。

当然，子程序可以访问并赋值为外部块中定义的词法变量。如果我们从前面的程序中移除 my 声明，那么 print_during 不再是为一个新的词法变量 $x 赋值，而是改变外部块中 $x 的值。即使子程序退出后，这个新值仍然保留：

```
my $x = 5;					 # $x is a lexical, value 5

print "Before, x = '$x'\n";	 # $x is 5
print_during();				 # Calls sub, which assigns $x
print "After, x = '$x'\n";	 # $x remains 10

sub print_during
{
	$x = 10;					 # No $x in this block, so
	print "During, x = '$x'\n";	 # caller's $x is modified
}
```

### 4.3.2 子程序中的全局变量

因为全局变量在程序退出之前一直有效，所以在子程序中定义或修改的全局变量的值不会超出作用域：

```
$x = 5;					 # $x is a global, value 5

print "Before, x = '$x'\n";	 # $x is 5
print_during();
print "After, x = '$x'.\n";
```

```
# Subroutine assigns $x
# $x remains 10
```

```
sub print_during
{
    $x = 10;
    print "During, x = '$x'.\n";
}
```

```
# Modify the global $x
```

### CORE 警告

可以在子程序内部声明子程序，这种特性被称为嵌套子程序。然而，这个特性只应由理解其含义的有经验的 Perl 程序员使用。嵌套子程序的一个特别常见的问题是，当内部子程序引用外部子程序中的词法变量时。当这种情况发生时，两个子程序不再引用同一个变量，这种情况可能会造成极大的困惑。有关更多信息，请参阅 mod_perl 指南中的解释，网址为 http://perl.apache.org/guide/perl.html#my_Scoped_Variable_in_Nested_S。

### 4.3.3 my 和 local

许多内置的 Perl 变量必须是全局变量，因此不能用 my 声明或遮蔽。要给变量一个临时值，请使用名称令人困惑的 local 语句。local 为现有的全局变量提供一个临时值，直到当前块的末尾。这个临时值甚至在执行传递到子程序时仍然存在。例如：

```
#!/usr/bin/perl

use strict;
use warnings;
use vars qw($global);  # Allow the global $global

$global = 1000;
```

```
print "Global before block is '$global'\n";
print_global();
{
    # Temporarily assign $global a new value
    local ($global) = 5555;
    print "Global after local() call is '$global'\n";

    print_global();

    # After the block, $global reverts to its previous value
}
print "Global after block is '$global'\n";
print_global();

sub print_global
{
    print "Global inside of print_global() is '$global'\n";
}
```

这个程序在除了 local 和块结束之间的两个 print 语句之外的所有地方都显示 1000。同一个程序，改用 my 而不是 local，会产生完全不同的效果：

```
#!/usr/bin/perl

use strict;
use warnings;

my $lexical = 1000;

print "Lexical before block is '$lexical'\n";
print_lexical();
{
    # Temporarily assign $lexical a new value
    my ($lexical) = 5555;
    print "Lexical after my() call is '$lexical'\n";

    print_lexical();
}
```

```
print "Lexical after block is '$lexical'\n";
print_lexical();
```

```
sub print_lexical
{
    print "lexical inside of print_lexical() is '$lexical'\n";
}
```

块内的 `my` 声明创建了一个全新的变量 `$lexical`，其值与顶层的 `$lexical` 完全独立。在该块内，`$lexical` 的值为 5,555。但当我们调用 `print_lexical` 时，它对执行块内的 `$lexical` 一无所知。相反，它只知道顶层的 `$lexical`，其值为 1,000。

你可以在 `perldoc perlsub` 中标题为 "Temporary Values via `local()`" 的部分阅读更多关于局部变量和全局变量的信息。Mark-Jason Dominus 也写了一篇关于这个主题的优秀文章，可在 http://perl.plover.com/local.html 获取。

## 4.4 子程序参数

当子程序能够接收参数时，它们会变得更有趣和更有用。参数以逗号分隔的列表形式传递，跟在子程序名称后面的括号之间。例如：

```
subroutine_name($scalar);                 # One argument
subroutine_name($scalar1, $scalar2, $scalar3); # List of arguments
```

### 4.4.1 获取参数

子程序在特殊数组 `@_` 中接收参数。子程序参数通常用 `shift` 获取（参见第 2.6.6 节），shift 默认移除并返回 `@_` 的第一个元素：

```
sub subroutine
{
    my $first  = shift;  # Removes and returns the 1st argument
    my $second = shift;  # Removes and returns the 2nd argument
    my $third  = shift;  # Removes and returns the 3rd argument

    print 'First = '$first', Second = '$second', Third = '$third'\n';
}
```



### 4.4.2 传递引用

如果一个子程序接收一个引用作为参数，它可以访问并修改调用者环境中的被引用值。例如：

```
my $x = 5;

print "Before, x = '$x'.\n";
modify_x(\$x);            # 传递 $x 的引用
print "After, x = '$x'.\n";

sub modify_x
{
    my $ref_x = shift;
    $$ref_x = $$ref_x * $$ref_x;
}
```

我们也可以将数组和哈希引用作为子程序参数传递。这里是一个数组的示例：

```
# 设置词法变量 @x
my @x = (9, 6, 4, 10, 7, 5, 2, 1, 8, 3);

# 显示 @x
print "Before, x = '@x'\n";

# 调用一个带有一个参数（@x 的引用）的子程序
modify_array(\@x);

# 显示 @x
print "After, x = '@x'\n";

sub modify_array
{
    # 获取数组引用
    my $ref_x = shift;

    # 对列表进行排序，并通过 $ref_x 将输出赋值给 @x
    @{$ref_x} = sort {$a <=> $b} @{$ref_x};
}
```

### 4.4.3 伪形式子程序参数

Perl 不支持具名子程序参数，但可以通过将哈希作为参数传递给子程序来模拟。当子程序接收一个哈希作为参数时，它会将该哈希解包为一个键值对列表。通过将一个新哈希赋值给 `@_`，可以将此列表重新转换为哈希。例如，以下程序接收三个伪具名参数（first, last 和 phone）：

```
#!/usr/bin/perl

use strict;
use warnings;

print_params('first' => 'Reuven', 'last' => 'Lerner');
print_params('phone' => '08-973-0394', 'first' => 'Atara');

sub print_params
{
    my %parameters = @_;  # 使用 @_ 创建一个词法哈希
    print "First name: $parameters{first}\n" if $parameters{first};
    print "Last name: $parameters{last}\n" if $parameters{last};
    print "Phone number: $parameters{phone}\n" if $parameters{phone};
    print "\n";
}
```

## 4.5 子程序引用

假设有以下子程序：

```
sub print_something
{
    print "something\n";
}
```

我们可以通过在子程序名称前加上 `&` 和反斜杠来创建对 `print_something` 的引用。这有时被称为代码引用（code reference），或简单地称为子程序引用。在调用子程序时 `&` 是可选的，但在引用子程序时，它是强制性的：

```
my $something_sub = \&print_something;
```

### CORE 警示

不要这样写：

```
my $something_sub = \print_something(); # 这不是我们想要的效果
```

这会执行 `print_something` 并将其返回值赋值给 `$something_sub`。

### 4.5.1 解引用代码引用

要解引用并调用代码引用，请在名称前加上 `&`：

```
# 定义一个子程序
sub print_something
{
    print "something\n";
}
```

```
# 创建子程序的引用
my $sub_ref = \&print_something;
```

```
# 调用子程序引用
&$sub_ref;
```

或者，我们可以使用与数组和哈希引用相同的箭头（`->`）：

```
$sub_ref->();
```

给定一个引用，我们也可以调用带参数的子程序：

```
sub print_something
{
    # 获取一个参数
    my $something = shift;

    print $something, "\n";
}
```

```
my $print_something = \&print_something;
&$print_something("hello");    # 输出 'hello'
```

### 4.5.2 将子程序作为参数传递

使用代码引用，一个子程序可以作为参数传递给另一个子程序。这就是 `repeat` 的定义，它接收一个整数和一个代码引用作为参数。任何额外的参数都被用作该子程序引用的输入。该子程序将被解引用并执行，执行次数由第一个参数指定：

```
sub repeat
{
    my $howmany = shift;  # 获取整数
    my $routine = shift;  # 获取子程序引用

    # 如果 $howmany 小于 1 则停止
    return if ($howmany < 1);

    # 递减计数器
    $howmany--;

    # 调用该例程
    &$routine(@_);

    # 递归调用自身，但使用更新后的计数器
    repeat($howmany, $routine, @_);
}
```

使用 `repeat`，我们可以任意次数地调用一个子程序：

```
sub say_hi
{
    print "Hi!\n";
}

repeat (10, \&say_hi);        # 说 10 次 "Hi"
```

这段代码将打印 10 次 `Hi!`。我们也可以编写子程序使其接收一个额外参数：

```
sub say_hi_name
{
    my $arg = shift;       # 获取第一个参数
    print "Hi, $arg\n";    # 打印消息
}

# 向 Elvis 说五次 "Hi"
repeat (5, \&say_hi_name, "Mr. Presley");
```

### 4.5.3 匿名子程序

就像我们可以创建匿名数组和哈希引用一样，我们也可以创建匿名代码引用。要创建匿名子程序，在声明中省略名称即可：

```
my $subref = sub { print "Hi\n"; } # 匿名子程序引用
```

因为代码引用只是一个标量，所以子程序可以返回另一个子程序：

```
sub return_sub
{
    # 返回一个匿名代码引用
    return sub { print "hi\n"; }
}
```

上述内容可以按如下方式调用：

```
my $sub = return_sub();  # 获取匿名子程序引用
$$sub;                    # 执行子程序
```

在任何需要子程序引用的地方，我们都可以使用匿名子程序引用。例如，我们可以使用匿名代码引用来调用 `repeat`，而不是定义并传递对 `say_hi_name` 的引用：

```
# 打印五次 "foo"
repeat(5, sub {print "foo\n";});
```

## 4.6 BEGIN 和 END

在 Perl 中，如果定义了某些特定的子程序，它们会获得特殊处理。最常见的是 `BEGIN` 和 `END`；完整的特殊子程序列表可在 `perldoc perlmod` 中找到。这些子程序的名称全部由大写字母组成，且不需要在前面加上 `sub` 关键字。

`BEGIN` 块在编译期间执行，即在 Perl 完成读取其定义后立即执行。多个 `BEGIN` 块按照它们在程序中出现的顺序运行，第一个块在 Perl 编译器解析第二个块之前就已执行。

`END` 块类似地在程序退出时执行。然而，多个 `END` 块的执行顺序与它们在程序中出现的顺序相反。

这里是一个包含两种块的简单示例：

```
#!/usr/bin/perl

# filename: multiple-begin-end.pl

print "Place 0\n";

use strict;
use warnings;

print "Place 1\n";

BEGIN { print "Hello 1!\n";}
BEGIN { print "Hello 2!\n";}
BEGIN { print "Hello 3!\n";}

print "Place 2\n";

END { print "Goodbye 1!\n";}
END { print "Goodbye 2!\n";}
END { print "Goodbye 3!\n";}

print "Place 3\n";
```

该程序的输出如下：

```
Hello 1!
Hello 2!
Hello 3!
Place 0
Place 1
Place 2
Place 3
Goodbye 3!
Goodbye 2!
Goodbye 1!
```

`BEGIN` 块在编译阶段修改程序环境时非常有用。例如，通常不可能在 `if` 语句中条件性地使用模块（见 6.2.2 节），因为 `use` 发生在编译时，而 `if` 发生在执行时。将此类代码放在 `BEGIN` 块中可以使其生效。

### 4.6.1 私有变量

在 `BEGIN` 块内声明的词法变量仅对定义在该块内的子程序可见。然而，这些子程序对整个程序都是可用的。通过这种方式，我们可以创建私有变量，其值不能被程序的任何其他部分直接修改。（这类似于我们在 4.3.2 节中讨论的“嵌套子程序”问题，但由于 `BEGIN` 块仅执行一次，因此较不令人困惑。）例如：

```
#!/usr/bin/perl

use strict;
use warnings;

BEGIN
{
    # 声明一个词法变量
    my $variable = 5;

    sub print_variable
    {
        print "variable = '$variable'\n";
    }
}

print_variable();
```

由于词法变量在块结束时立即超出作用域，因此 `$variable` 在 `BEGIN` 块之外是不可访问的。然而，子程序名称不会超出作用域。所以，虽然我们可以通过 `print_variable` 打印 `$variable` 的当前值，但我们无法直接访问它。

当然，我们可以定义 `print_variable` 使其返回对 `$variable` 的引用。这实际上使我们的私有变量变成了公开变量，允许我们通过引用来设置和检索其值。例如：



#!/usr/bin/perl

use strict;
use warnings;

BEGIN
{
    # 声明一个词法变量
    my $variable = 5;

    sub print_variable
    {
        print "variable = '$variable'\n";
        return \$variable;
    }
}

# 获取我们变量的引用
my $var_ref = print_variable();

# 解引用，并为其赋值
$$var_ref = 10;

# 现在看看我们的隐藏变量会输出什么！
print_variable();

## 4.7 信号

程序通常从头到尾运行，不会受到操作系统的任何干扰。例外情况是*信号*，它用一条重要消息中断程序的执行。想想手机如何打断通话，你就能理解信号的基本概念。

当信号被发送给一个正在运行的 Unix 程序时，程序可以忽略该信号或对其作出响应。采取的操作取决于所谓的*信号处理程序*。如果没有安装信号处理程序，操作系统将执行其自己的默认处理程序。Perl 程序可以通过将匿名代码引用赋值给 `%SIG` 的元素来定义信号处理程序。

### 4.7.1 处理信号

在 Unix 中，按下 CONTROL-C 通常会发送*中断信号*，缩写为 `SIGINT`。如果没有为 `SIGINT` 安装处理程序，系统将终止程序。

以下是一个无限循环的简短 Perl 程序。在接收到文本字符串作为输入后，程序将该字符串发送到 `STDOUT`。由于没有安装信号处理程序，按下 CONTROL-C 时程序会终止。

```
#!/usr/bin/perl
# 文件名：infinite-loop.pl

use strict;
use warnings;

my $phrase = "";    # 获取输入

while (1)
{
    print "Enter a phrase:: ";
    chomp($phrase = <STDIN>);
    print "You entered: '$phrase'\n\n";
}
```

我们可以通过赋值信号处理程序来替换 `SIGINT` 的默认行为（即程序终止）：

```
$SIG{"INT"} =
    sub { print "You pressed control-C!\n"; }
```

> **核心提示**
>
> 避免在信号处理程序内部更改全局变量值，除非你确定这些全局值不会在其他任何地方被使用或修改。

### 4.7.2 内置信号处理程序

如果程序已修改 `SIGINT` 的信号处理程序，可以通过赋值字符串 `DEFAULT` 来恢复原始行为：

```
$SIG{"INT"} = "DEFAULT";
```

程序可以通过赋值字符串 `IGNORE` 来忽略信号：

```
$SIG{"INT"} = "IGNORE";
```

### 4.7.3 伪信号

`%SIG` 中的几个键对应的是 Perl 事件，而非 Unix 事件。这使得接口更加一致，即使这意味着信号处理程序与 Unix 信号无关。例如，赋值给 `$SIG{__WARN__}` 的代码引用将在 Perl 每次生成警告消息时执行：

```
#!/usr/bin/perl
# 文件名：demo-warn.pl

use warnings;

$SIG{__WARN__} =
    sub {
        print STDERR "Perl is warning us!\n";
    };

print "Foo = $foo;\n";    # 未定义变量导致警告
```

运行此程序会产生以下输出：

```
Name "main::foo" used only once: possible typo at ./foo.pl line 9.
Perl is warning us!
Foo = ;
```

`$SIG{__WARN__}` 的信号处理程序会传递一个参数，包含将要打印的警告消息。因此，`$SIG{__WARN__}` 的处理程序可以将警告消息翻译成另一种语言，或过滤掉不重要的消息。`$SIG{__DIE__}` 是另一个伪信号，在发生致命错误时调用——无论是运行时错误，还是显式调用 `die`。如果 `die` 在信号处理程序内部被调用，则不会调用 `$SIG{__DIE__}`。

### 4.7.4 僵尸进程和信号

当 Unix 进程退出时，操作系统会向其父进程发送 `SIGCHLD` 信号。父进程随后可以通过 `wait` 获取子进程的退出状态，这在 Perl 中有一个同名函数实现。如果父进程从未获取子进程的退出状态，它就会变成僵尸进程，占用系统进程表中的空间而不做任何有用的事情。调用 `fork` 的 Perl 程序（参见第 3.14 节）需要考虑这一点，以避免创建僵尸进程。

一个常见的解决方案是为 `SIGCHLD` 安装信号处理程序。信号处理程序立即调用 `wait`，允许子进程退出。以下是其中一种可能的实现：

```
# 定义信号处理子程序
sub REAPER
{
    # 找出哪个进程退出并静默退出
    my $which_process = wait;

    # 重新安装信号处理程序，以防我们在需要它的
    # Unix 版本下运行
    $SIG{CHLD} = \&REAPER;
}

# 初始安装信号处理程序
$SIG{CHLD} = \&REAPER;
```

有关 `fork`、`wait`、信号处理程序和僵尸进程的更多信息，请参阅 perldoc perlipc 手册页。

## 4.8 结论

在本章中，我们学习了 Perl 子程序。特别是，我们了解了：

- 如何声明子程序，
- 词法变量和全局变量在子程序中如何工作，
- 子程序如何返回值，
- Perl 的上下文如何工作，
- 如何传递子程序参数，包括带有半正式参数名的参数，
- 如何在子程序引用中存储代码，
- 在你的程序中包含 `BEGIN` 和 `END` 子程序时它们如何工作，
- 如何使用信号处理程序。

在下一章中，我们将讨论文本模式，这是 Perl 程序员最重要的工具之一。模式允许程序对文本执行复杂的匹配，它们是 Perl 作为文本处理语言的核心优势所在。

# 第 5 章 文本模式

## 本章主题

- 模式简介
- 元字符
- 字符类
- 反斜杠
- 括号
- 使用 `s///` 进行替换
- 抓取字符串的一部分
- 贪婪性
- 匹配和替换的选项
- 使模式更易读
- 正则表达式对象
- 使用 `tr///` 进行字符转换
- 跨多个文件进行替换

在第 3 章中，我们学习了 `eq`、`ne` 和其他字符串比较运算符。然而，这些运算符只允许我们将变量与一个值进行比较。我们如何将变量与多个值进行比较，或者与一般的字符模式进行比较？

解决方案是使用*文本模式*，有时也称为*正则表达式*或*regexps*。模式为 Perl 在处理文本时提供了著名的灵活性和强大功能，并且是 Perl 匹配（`m//`）和替换（`s///`）运算符的核心。

本章介绍 Perl 文本模式的语言。我们将了解*元字符*、内置字符类、用户定义的字符类，以及可以传递给 `m//` 和 `s///` 的可选参数。

虽然你可能在不太考虑正则表达式的情况下成为一名熟练的 C 或 Java 程序员，但对于 Perl 来说并非如此。在本章结束时，你应该对文本模式的工作原理、它们为何是 Perl 的核心，以及如何在程序中使用它们有很好的理解。

## 5.1 什么是文本模式？

Perl 的文本模式——也被不精确地称为*正则表达式*或*regexps*——允许我们将文本字符串与一般公式进行比较，而不是静态文本字符串。因此，我们可以查找任何以 `a` 开头的单词，或以 `p` 结尾的文件名，或包含竖杠但缺少数字的文本文件行。

让我们从最简单的模式开始，这些模式完全由字母数字字符组成。例如，`houseboat` 是一个完全可以接受的模式。要确定 `$_` 是否匹配此模式，请使用 `m//`（"匹配"）运算符：

```
m/houseboat/    # 在 $_ 中查找 "houseboat"
```

`m//` 返回 TRUE 或 FALSE，取决于是否找到匹配。请记住，`m//` 不会告诉我们 `$_` 是否等于我们的模式，而是告诉我们它是否匹配我们的模式。因此，即使 `$_` 包含字符串 `XXXhouseboatYYY`，`m/houseboat/` 也会返回 TRUE。

如果使用斜杠作为分隔符，前导的 `m` 是可选的：

```
/houseboat/    # 等同于 m/houseboat/
```

保留 `m` 可以使用其他分隔符：

```
m|houseboat|    # 等同于 m/houseboat/
```

如果开分隔符是 `{`、`<`、`(` 或 `[`，则闭分隔符是其匹配的右字符：

```
m{houseboat}
m<houseboat>
```

要在模式中将分隔符视为字面字符，请用反斜杠（`\`）转义：

```
/\usr\/bin\/perl/;    # 查找 /usr/bin/perl（难以阅读）
```

然而，通常更好的做法是简单地切换分隔符：

```
m|/usr/bin/perl|    # 查找 /usr/bin/perl（易于阅读）
```



### 5.1.1 查找匹配项

要在 `$_` 以外的字符串中查找匹配项，请在 `m//` 前加上 `=~` 运算符。例如，以下代码将字符串 ABC 与模式 `/houseboat/` 进行比较：

```
if ("ABC" =~ /houseboat/)
{
    print "We have a match!\n";   # 不会打印此行
}
else
{
    print "Sorry, no dice.\n";    # 将打印此行
}
```

`m/houseboat/` 对以下所有字符串都将返回 TRUE：

- houseboat
- houseboats
- let's buy a houseboat, shall we?

`m/houseboat/` 对以下所有字符串都将返回 FALSE：

- houseboa
- ouseboat
- Houseboat
- HouseBoat

## 核心提示

> 使用 `=~` 运算符时，字符串位于左侧，模式位于右侧。

`=~` 的左侧可以是任何标量值，而不仅仅是字符串字面量：

```
my $residence = "houseboat";
if ($residence =~ /houseboat/)
{
    print "We have a match!\n";    # 会打印
}
else
{
    print "Sorry, no dice.\n";    # 不会打印
}
```

### 5.1.2 插值

模式周围的分隔符在变量插值方面的作用类似于双引号。（如果使用单引号作为分隔符，则情况并非如此。）例如，以下模式搜索一个字面量 `a`，后跟标量变量 `$b` 的内容，然后是一个空格，最后是一个字面量 `c`：

```
print if /a$b c/;    # $b 像在双引号中一样被插值
```

### 5.1.3 匹配文件中的行

这是一个简单的程序，它搜索文件 `/etc/passwd`，该文件传统上在 Unix 系统上保存用户信息。用户输入一个模式，程序显示 `/etc/passwd` 中所有匹配该模式的行：

```
#!/usr/bin/perl

use strict;
use warnings;

my $filename = '/etc/passwd';
open PASSWD, $filename or die "Cannot read '$filename': $! ";

print "Enter a pattern for which to search: ";
my $pattern = <>;    # 获取用户输入
chomp $pattern;      # 移除末尾的换行符

while (<PASSWD>)     # 遍历文件
{
    # 不带参数的 "print" 打印 $_ 的当前值
    print if (/$pattern/);
}
close PASSWD;
```

## 5.2 元字符

正如我们所见，字符在模式中通常匹配自身。然而，所谓的 *元字符* 是特殊的，它们匹配多个字符或修改另一个字符必须出现的次数。

### 5.2.1 匹配任意字符

在模式中，`.`（句点）匹配除 `NEWLINE` 之外的任何 ASCII 字符。（要匹配字面量 `.`，请在其前加上反斜杠转义。）因此，模式 `a.c` 匹配任何字符串，其中 `a` 后跟任何非 `NEWLINE` 字符，然后是 `c`，包括：

```
abc
qaBcz
ttttaaczzzqa
a c
a~c
```

它不匹配以下字符串：

```
ac
acb
a\nc
```

第一个不匹配的字符串仅包含两个字符，第二个在第三个位置缺少一个 `c`，第三个包含一个 `NEWLINE`，而 `.` 不匹配 `NEWLINE`。

当模式找到第一个（即最左边的）匹配项时，模式返回 `TRUE`。如果存在多个可能的匹配项，`m//` 将忽略除第一个之外的所有匹配项。有关更改此行为，请参见第 5.10.1 节。

### 5.2.2 使字符可选

我们如何构造一个既匹配 `abc` 又匹配 `ac` 的模式？最简单的解决方案是使用问号 (`?`) 元字符，它使前面的字符变为可选。（换句话说，`?` 表示前面的字符可能出现 0 次或 1 次。）要匹配字面量 `?`，请在其前加上反斜杠。

因此，模式 `ab?c` 将匹配 `abc` 和 `ac`。该模式规定 `a` 后必须跟一个可选的 `b`，然后是一个强制的 `c`。

一个相关的模式 `a.?c` 匹配任何字符串，其中 `a` 后跟一个可选的非 NEWLINE 字符，然后是一个强制的 `c`。

模式 `a?.c` 匹配一个可选的 `a`，后跟一个（强制的）非 NEWLINE 字符，然后是 `c`。它匹配 `qc`、`abc`、`aac` 和 `a7c`，但不匹配 `iic` 或 `Ac`。

`?` 可以在模式中多次出现，跟在不同的字符后面。因此，模式 `be?a?t` 匹配字符串 `bet`、`bat`、`beat` 和 `bt`。

## 核心警告

> `?` 不能紧跟在另一个 `?` 之后。

### 5.2.3 匹配零次或多次

`*` 元字符与 `?` 类似，因为它使前面的字符变为可选。然而，该字符也可以重复任意次数。要匹配字面量 `*`，请在其前加上反斜杠。

因此，模式 `caa*r` 匹配 `car`、`caar` 和 `caaar`。模式 `ca*d*r` 匹配 `c` 和 `r` 之间的任意数量的 `a` 和 `d` 字符，例如 `cr`、`cadr` 和 `caaddr`。

## 核心警告

> `*` 不能紧跟在另一个 `*` 之后。

无论字符出现多少次——甚至根本不出现——`*` 总是匹配。模式 `Q*` 在 `zebra` 中被找到，因为 `Q` 出现了零次或多次：

```
print "'Q' found in zebra!\n" if ("zebra" =~ /Q*/);
```

### 5.2.4 匹配一次或多次

与 `*` 类似的是 `+`，它表示前面的字符必须出现一次或多次。`+` 仅在字符至少出现一次时才匹配。要匹配字面量 `+`，请在其前加上反斜杠。

例如，模式 `a+b*c`（“一个或多个 `a` 字符，后跟零个或多个 `b` 字符，然后是一个 `c`”）匹配以下所有内容：

```
abc
ac
aabc
aabbc
aaaaaaaaaaaaaaaaaaaaaabc
abbbbbbbbbbbbbbbbbbbbbc
```

## 核心警告

> 与 ? 和 * 一样，Perl 不允许两个 + 字符连续出现。

### 5.2.5 自定义范围

`*` 和 `+` 分别定义了“0 次或更多”和“1 次或更多”的范围。Perl 允许使用 `{min,max}` 进行自定义范围，其中 min 和 max 是 0 到 65535 之间的整数。因此，模式 `br{2,5}` 匹配 `brr`、`brrr`、`brrrr` 和 `brrrrr`。该模式也会匹配文本字符串 `brrrrrr`，但这是因为我们的模式匹配了前六个字符（一个 b 和五个 r），并忽略了其余部分。因此，尽管我们的模式会匹配 `brrrrrr`，但它也会匹配 `brrrrrQ` 和 `QbrrrrrQ`。

移除 max 会移除范围的任何上限。因此，模式 `br{1,}` 和 `br+` 是相同的。同样，`{0,1}` 与 `?` 相同，`{0,}` 与 `*` 相同。

要指定一个字符必须匹配特定的次数，请使用单个数字，例如 `br{3}`。

### 5.2.6 交替

模式如何既匹配 `Congress` 又匹配 `congress`，而不匹配其他内容？`.ongress` 接近，但也匹配 `kongress` 和 `qongress`，以及 `zongress`。

一个简单的解决方案是使用 `|`，称为交替元字符，它在正则表达式中充当逻辑“或”。要在模式中插入字面量 `|`，请在其前加上反斜杠。

`|` 允许的交替项由模式的末尾、`|` 字符和括号（`(` 和 `)`）界定。因此，我们可以用 `a|b|c` 搜索 `a`、`b` 或 `c`。我们可以用 `ab|cd|ef` 搜索 `ab`、`cd` 或 `ef`。我们可以用 `b(a|e|u)t` 匹配 `bat`、`bet` 或 `but`。

因此，要匹配 `congress` 或 `Congress`，我们可以使用模式 `(C|c)ongress`。没有括号的话，我们的模式将匹配 `C` 或 `congress`。这可能会误导我们相信我们的模式是有效的，因为单字符模式 `C` 匹配字符串 `Congress`。

## 5.3 锚定搜索

Perl 提供了元字符，可以将匹配锚定到行的开头 (`^`) 或结尾 (`$`)。这些锚点匹配一个位置而不消耗任何字符，可用于确保模式在目标字符串的开头或结尾匹配。例如，`^abc` 匹配任何以 `abc` 开头的文本字符串，`xyz$` 匹配任何以 `xyz` 结尾的文本字符串。`^` 和 `$` 仅在模式的开头或结尾具有这些特殊含义。因此，模式 `$1,000,000` 以字面量美元符号开头，而不是字符串结尾锚点。

### 5.3.1 忽略元字符

如果模式必须连续转义许多元字符，通常最简单的方法是使用 `\Q` 和 `\E` 完全关闭其特殊属性。`\Q` 和 `\E` 之间的元字符被视为字面量。

例如，模式 `\Q3.14 + 2.71\E` 匹配字面量字符串 `3.14 + 2.71`。`.` 和 `+` 都不被视为元字符。`\Q` 和 `\E` 影响元字符，而不是变量插值。

> **核心提示**
>
> 未在 `\Q` 后包含 `\E` 会导致错误。

## 5.4 字符类

当只有少数几种可能性时，交替很有用。然而，随着可能匹配项数量的增加，交替会使模式难以阅读和维护。

解决此问题的一个方法是 *字符类*，它是放置在方括号 (`[ ]`) 内的一组字符。要在模式中插入字面量 `[` 或 `]`，请在字符前加上反斜杠进行转义。



## 5.4 字符类

（使用反斜杠。）字符类匹配集合中的任意一个字符。在字符类内部，元字符如 `.`、`*` 和 `+` 不再具有特殊含义，而其他字符（如 `^` 和 `-`）则变成了具有新含义的元字符。

为了匹配 `congress` 或 `Congress`，我们可以使用模式 `[Cc]ongress`。该模式查找类中的一个（而非同时匹配两个）字符。

如果 `?` 出现在字符类之后，表示该类中的任意一个元素可以可选地出现。因此模式 `[abc]?` 匹配 `a`、`b`、`c` 或什么都不匹配。我们同样可以在字符类后放置 `*`、`+` 或 `{min,max}`。

模式 `[abc]+` 将匹配由 `a`、`b` 和 `c` 组成的、长度超过一个字符的任意组合。例如，`[abc]+` 可以匹配字符串 `cba`，以及 `ccbbcc` 和 `baccab`。

### 5.4.1 类中的范围

要匹配从 `a` 到 `j` 的任意字母，我们可以使用字符类 `[abcdefghij]`。但我们也可以使用更易读的简写形式，即字符类范围运算符 `-`。使用 `-`，我们可以将字符类写为 `[a-j]`。

要匹配美国电话号码，我们可以使用模式 `[0-9]3-[0-9]3-[0-9]4`。这表示三位数字、一个连字符、再三位数字、再一个连字符，以及最后四位数字。

要在字符类中包含字面量 `-`，将其放在第一个或最后一个位置，或使用反斜杠转义。例如，字符类 `[-+*/]` 匹配所有四种算术运算符。注意，在字符类内部，`+` 和 `*` 不是元字符。

### 5.4.2 否定字符类

有时候指定不应匹配的字符比指定应匹配的字符更有用。我们可以通过在字符类开头放置 `^` 来否定类中的元素。（`^` 在字符类中除第一个位置外，在其他任何地方都按正常方式处理。）因此，我们可以用模式 `[^j]` 匹配除 `j` 以外的任意字符，用 `[^a-j]` 匹配除 `a` 到 `j` 以外的任意字符。

再举一个例子，以除 `X` 以外的任意字母开头的四到六个字母的单词集合表示为 `[^X][a-z]{3-5}`。模式 `[^Xx][a-z]{3-5}` 匹配以除 `x` 或 `X` 以外的任意字母开头的四到六个字母的单词。

## 5.5 预定义字符类

Perl 包含许多预定义字符类，免去了你自己创建的麻烦。这些字符类可以在模式中使用，也可以在用户定义的字符类中使用。所有预定义类都以反斜杠（`\`）加一个字母命名。在很多情况下，字符类的大写形式是小写形式的反向形式。例如，`\w` 是 `\W` 的反面，`\d` 是 `\D` 的反向形式。有关预定义字符类的完整列表，请参阅 perldoc perlre。

### 5.5.1 字母数字字符

任意字母数字字符匹配 `\w`（等同于 `[A-Za-z0-9_]`），任意非字母数字字符匹配 `\W`（等同于 `[^\w]` 或 `[^A-Za-z0-9_]`）。由七个字母数字字符的任意组合组成的车牌号可以用 `\w{7}` 来匹配。

以下程序显示 `$filename` 中所有包含至少一个字母数字字符的行：

```
#!/usr/bin/perl

use strict;
use warnings;

my $filename = '/tmp/foo.txt';
open FILE, $filename or die "Cannot read '$filename': $! ";

while (<FILE>)       # Iterate through the file
{
    print if /\w/;   # Print lines that contain a character
}
close FILE;
```

> 核心说明
>
> `\w` 和 `\W` 会自动适应其运行时的区域设置。因此 `\w` 始终匹配字母字符，与具体的字母表无关。有关 Perl 中区域设置的更多信息，请参阅 perldoc perllocale。

要仅匹配十进制数字，请使用 `\d`。因此，匹配美国电话号码的模式可以重写为 `\d{3}-\d{3}-\d{4}`。我们可以用 `[\da-fA-F]+` 来匹配十六进制数。反向类 `\D` 匹配除十进制数字以外的任意字符。

### 5.5.2 匹配空白字符

空白字符通常匹配自身。然而，有时需要匹配任意空白字符，无论它是空格、换行符还是制表符。这可以通过 `\s` 字符类实现，它匹配任意空白字符。其反向形式 `\S` 匹配任意非空白字符。

以下代码显示 `$filename` 中的所有行，忽略仅包含空白字符的行：

```
open FILE, $filename or die "Cannot read '$filename': $! ";
while (<FILE>)
{
    print if /\S/; # Only if a non-whitespace character is found
}
close FILE;
```

以下代码仅显示包含两个或更多单词的行：

```
open FILE, $filename or die "Cannot read '$filename': $! ";
while (<FILE>)
{
    print if /\w+\s+\w+/;
}
close FILE;
```

注意这个示例如何使用 `+` 来搜索多个字符。这意味着单词可以由多个字母组成，并且单词之间可以用多个空白字符分隔。

### 5.5.3 查找单词边界

正如 `^` 匹配字符串的开头，`$` 匹配字符串的结尾，`\b` 匹配单词之间的边界，即字母数字字符与非字母数字字符之间的位置。`\b` 还匹配字母数字字符与字符串开头或结尾之间的边界。

因此我们可以用 `\bcat\b` 来搜索单词 `cat`。这将匹配 `cat`，但不会匹配 `catsup` 或 `concatenation`。

> **核心说明**
>
> 在字符类内部，`\b` 表示退格符，而非单词边界。因为边界版本的 `\b` 不匹配任何字符，所以它不可能出现在字符类内部。然而，同一个元字符根据上下文表示不同含义可能会造成混淆。

要匹配非单词边界的内容（即 `\b` 的反向形式），请使用 `\B`。

## 5.6 圆括号

我们已经了解了圆括号（`(` 和 `)`）如何用于限制交替元字符 `|`。然而，圆括号在模式中还有其他用途：它们可以"捕获"模式的一部分以供后续使用，或者将多个字符组合在一起以便由另一个元字符进行修改。

### 5.6.1 捕获匹配

考虑一个配置文件，其中名称-值对以冒号分隔。我们可以用以下方式显示该文件中的有效行：

```
while (<CONFIG>)
{
    print if /^\s*\w+\s*:\s*.+$/;
}
```

到目前为止，我们还没有看到从输入行中提取数据的方法——除了使用 `split`。使用圆括号，我们可以捕获匹配的全部或部分内容，保存以供后续使用：

```
my ($name, $value);
if (/^\s*(\w+)\s*:\s*(.+)$/)
{
    $name = $1;    # Assigned to \w+
    $value = $2;   # Assigned to .+
}
```

如果模式匹配了输入字符串，那么 `\w` 匹配的所有内容将被赋值给 `$1`，`.+` 匹配的所有内容将被赋值给 `$2`。然后我们可以将这些值赋给我们选择的变量，并根据需要进行显示或修改。

第一组圆括号捕获的文本存储在 `$1` 中，第二组存储在 `$2` 中，第 35 组存储在 `$35` 中。因为圆括号可以嵌套，所以需要数左括号（`(`）来确定哪个变量包含哪个文本。

## 5.7 获取字符串的片段

当模式成功匹配一个字符串时，我们可以将该字符串分为匹配前的文本、匹配的文本和匹配后的文本。Perl 将这些字符串通过三个变量提供给我们：`` $` `` 包含匹配前的文本，`$&` 包含匹配的文本，`$'` 包含匹配后的文本。以下代码演示了这些变量：

```
my $string = 'abcdefghij';
if ($string =~ /def/)
{
    print "Before: $`\n";    # Prints 'abc'
    print "Matched: $&\n";  # Prints 'def'
    print "After: $'\n";    # Prints 'ghij'
}
```

类似地，`$+` 包含最后一组圆括号中捕获的文本。对于模式 `^\s*(\w+)\s*:\s*(.+)$`，`$+` 将被设置为 `.+` 匹配的内容。

计算 `` $` ``、`$&`、`$'` 和 `$+` 会迫使 Perl 做比平时更多的工作，因此最好尽可能避免使用这些变量。但是，使用其中任何一个都会迫使其余变量也被创建。如果程序使用了其中任何一个，那么使用其余的也不会产生额外的性能开销。



## CORE 方法

在调试文本模式时，打印 `$'`、`$\`、`$'` 和 `$+` 的内容通常很有用。利用这些变量，你可以反复检查是否捕获了想要捕获的文本。

![](img/b133ee9209d599c93683011409378298_175_0.png)

### 5.7.1 反向引用

一种称为*反向引用*的捕获形式也可在模式中使用。例如，一个新手程序员可能会使用模式 `[aeiou]{2}` 来查找双写元音。然而，这会找到任意两个元音，而不是重复的元音。因此，尽管该模式可以匹配 *bees*，但它也会匹配 *bears*。

使用反向引用，我们用圆括号捕获匹配的一部分，然后在同一模式中稍后引用该匹配。正如我们可以在模式外部用 `$1` 和 `$2` 引用捕获的文本一样，我们也可以在模式内部用 `\1` 和 `\2` 引用捕获的文本。

要匹配双写元音，我们由此可以使用模式 `([aeiou])\1`。该模式将元音作为字符类的一部分捕获，并将其存储在第一对圆括号中。`\1` 引用第一组圆括号捕获的内容。例如：

```
@words = qw(bees claw bears acetone books scads crowbar piece);
foreach my $word (@words)
{
    if ($word =~ /([aeiou])\1/) 
    {
        print "$word has a doubled vowel.\n";
    }
    else
    {
        print "$word does not have a doubled vowel.\n";
    }
}
```

### 5.7.2 用圆括号分组

通常，元字符 `?`、`+` 和 `*` 只影响一个字符。使用圆括号，这些元字符可以影响字符组。

## 5.7 抓取字符串的一部分 157

例如，模式 `banana+na` 匹配 **banana** 和 **banaana**，因为 `+` 修饰前面的 `a`。在类似的模式 `ba(na)+na` 中，`+` 修饰短语 `(na)`，而不仅仅是 `a`，因此匹配 **banana**、**bananana** 和 **banananana**。`+` 告诉 Perl 按顺序搜索字母组合 `na` 的*一次或多次出现*。

`ba(na)+na` 和 `ba[na]+na` 是相似的模式，但工作方式不同。在第一个模式中，`+` 修饰组 `(na)`，匹配任意次数出现的 `na`。在第二个模式中，`+` 修饰字符类 `[na]`，匹配任意次数出现的 `n` 或 `a`。因此，尽管这两个模式都能匹配 **bananana**，但只有第二个能匹配 **baaaaana**。

使用组和 `?`，我们可以使整个单词变为可选：

```
I am( very)? hungry today\.
```

注意 `am` 和 `very` 之间的 `空格` 必须是可选的，以避免单词之间空格过多或过少。

模式可以同时将圆括号用于分组和捕获：

```
if ($string =~ /I got a( high)? grade of (\d+)\./)
{
    $grade = $2;
}
```

要将圆括号仅用于分组而不捕获其内容，在开圆括号后立即放置 `?:`：

```
my $variable = "do re mi";
if ($variable =~ /\w+)?\s+(\w+)?\s+(\w+)?/)
{
    print "First: $1\n";    # Prints "do"
    print "Second: $2\n";   # Prints "mi"
    print "Third: $3\n";    # Prints nothing
}
```

第二对圆括号只被其后的 `?` 使用。因为它是一个非捕获组，所以第三组圆括号可以用 `$2` 获取——而 `$3` 保持未定义。

## 5.8 替换

到目前为止，本章已经演示了用于搜索文本字符串的模式。然而，它们也可以与 Perl 的替换运算符 `s///` 一起使用，将匹配的文本替换为其他内容：

```
s/replace_me/with_me/;
```

与 `m//` 一样，当使用 `/` 作为分隔符时，开头的 `s` 是可选的。与 `m//` 一样，也可以使用其他字符作为分隔符：

```
$string =~ s|/usr/local/bin|/usr/bin|;
$string =~ s{find me} {and replace with me};
```

模式和替换文本都支持变量插值，但当 `'` 作为分隔符时除外：

```
my $foo = "foo";
my $bar = "bar";
my $foobar = "foobar";
$foobar =~ s/$foo/$bar/;
print $foobar, "\n";    # Prints "barbar";
```

这个程序根据用户输入自定义文本字符串：

```
#!/usr/bin/perl
# filename: fill-in-blank.pl

use strict;
use warnings;

my $sentence = "Hi, USERNAME.  How are you feeling today?";

# Get the user's name
print "Please enter your name: ";
my $username = <STDIN>;

# Remove trailing newline
chomp $username;

# Replace the generic string with the user's input
$sentence =~ s/USERNAME/$username/;

print $sentence, "\n";
```

如果替换文本为空，则匹配模式的文本将被删除：

```
s/what_you_don't_what//;
```

s/// 将整个匹配替换为替换文本。使用从圆括号捕获的文本，我们可以有效地只替换匹配文本的一部分：

```
my $string = "yes no yes";
$string =~ s/(\w+)\s+no\s+(\w+)/$1 maybe $2/;
print $string;    # Prints "yes maybe yes"
```

## 5.9 贪婪性

本质上，Perl 的模式是"贪婪的"，这意味着它们尝试匹配最大可能数量的字符。例如，新手程序员有时会尝试用以下代码去除 HTML 标签：

```
my $input = "Yes, <b>sir</b>!";
$input =~ s/<.*>//;      # Removes more than you think!
print "$input\n";
```

因为 * 是贪婪的，模式中的 .* 匹配了从初始 < 到最终 > 的所有内容：

Yes, !

一种解决方案是使用否定字符类 `[^>]`，这确保 * 不能包含超过一个 HTML 标签：

```
my $input = "Yes, <b>sir</b>!";
$input =~ s/[^>]*>//;
print "$input\n";
```

更优的解决方案是使运算符变为非贪婪，强制它匹配最小可能的出现次数，而不是最大数量。`*, +, ?` 和 `{min,max}` 默认是贪婪的，可以通过附加 `?` 使其变为非贪婪。例如：

```
my $word = "brrrrr";

if ($word =~ m/(br+?)/)
{
    print "Non-greedy matched '$1'\n"; # Prints br
}

if ($word =~ m/(br+)/)
{
    print "Greedy matched '$1'\n";    # Prints brrrrr
}
```

## 5.10 匹配和替换的选项

你可以用单字符选项修改 `m//` 和 `s///` 的行为，这些选项放在最终分隔符之后。例如，我们可以用 `/i`（不区分大小写的搜索）选项修改 `m//`：

```
$string =~ /findme/i;    # /i option to m//
```

我们可以在最终分隔符后放置多个选项，顺序不限：

```
$string =~ s|replace me|with me|gm;  # /g and /m options to s///
```

指定不存在的选项会导致编译错误：

```
$string =~ s/foo/bar/u;   # /u does not exist; will not compile
```

### 5.10.1 /g

## 5.10 匹配和替换的选项

```
my $text = "a b a b a b a b a b";
$text =~ s/a/b/g;
print "$text\n"; # Prints 'b b b b b b b b b b'
```

启用 `/g` 时，`m//` 返回在目标字符串中找到的匹配列表。（在标量上下文中，它返回找到的匹配数量。）例如：

```
my $string = "claw cab acetone scads crowbar cent piece";

# Find words in which c is followed by a vowel
@results = ($string =~ m/\b\w*c[aeiou]\w*\b/g);
print "@results\n"; # Prints 'cab acetone scads cent piece'
```

在 while 循环中，`m//` 为每个匹配迭代一次：

```
my $string = "claw cab acetone scads crowbar cent piece";

# Iterate over words in which 'c' is followed by a vowel
while ($string =~ m/\b(\w*c[aeiou]\w*)\b/g)
{
    print "$1\n"; # Print the captured word
}
```

### 5.10.2 /i

模式通常区分大小写，将 `a` 和 `A` 视为不同的字符。当 `/i` 激活时，搜索不再将它们区别对待。以下代码将 `abc` 和 `ABC` 都替换为 `xyz`：

```
$string =~ /abc|ABC/xyz/;
```

使用 `/i`，这段代码可以重写为：

```
$string =~ /abc/xyz/i;
```

`/i` 只影响搜索字符串。替换字符串中的大小写被保留，不受匹配文本大小写的影响。

### 5.10.3 /m

通常，`^` 和 `$` 分别匹配一行的开头和结尾。`/m` 修改此定义，使其匹配字符串的开头和结尾。这被称为*多行模式*，因为 `/m` 仅在目标字符串包含换行符时才相关。

例如，这段代码测试 `end` 是否在 `$string` 的末尾，而不仅仅是 `$string` 中换行符之前：

```
if ($string =~ /end$/m)
```

不使用 `/m` 时，模式可以用 `\A` 和 `\Z` 匹配字符串的开头和结尾。

当 `/m` 和 `/g` 同时激活时，`^` 和 `$` 保留其通常定义。

### 5.10.4 /s

`/s` 将 Perl 置于*单行模式*，修改 `.` 使其包含换行符。

这对搜索文件内容（包括跨行边界）很有用：

```
my $filename = 'phrases.txt';
open FILE, $filename or die "Cannot open '$filename' for reading: $! ";

@contents = (<FILE>);    # Grab the file's contents as a list of lines

my $contents = join "", @contents;

close FILE;

print "Oxymoron!\n"
    if ($contents =~ /military.intelligence/is);
```

上述代码搜索单词 "military" 和 "intelligence"，中间由任意字符分隔。因为 `/s` 激活，该字符可以是换行符。

## CORE 注意

> 避免混淆 `/m` 和 `/s`。前者重新定义 `^` 和 `$`。后者重新定义 `.` 使其包含换行符。



## 5.10 匹配与替换的选项

### 163

### 5.10.5 /o

Perl 在使用模式之前会将其编译成内部格式。通常，这仅在第一次遇到该模式时执行。然而，如果一个变量被插值到模式中，Perl 每次都会编译该模式，因为它无法确定在下次需要该模式之前变量的值是否会发生变化。`/o` 覆盖了这一判断，告诉 Perl 即使搜索字符串包含插值变量，也可以对其进行编译。例如：

```
if ($string =~ /$variable/o)
```

`/o` 仅在搜索字符串包含插值变量时才有用。有关相关 `study` 函数的信息，请参阅第 5.11 节。

### 5.10.6 /e

`/e` 仅在 `s///` 中有用。它将替换字符串评估为一个小型 Perl 程序，并用该程序的评估结果替换匹配的文本。替换表达式的语法在编译时进行检查。例如，以下代码将反转五个字母的单词，而保持其他单词不变：

```
my $string = "claw cab acetone scads crowbar cent piece";
print "Old string = '$string'\n";

$string =~ s/\b(\w{5})\b/reverse $1/eg;

print "New string = '$string'\n";
```

每个 `/e` 都会强制对结果字符串进行进一步评估。因此，一个 `/e`（如前所述）会对替换文本进行一次评估，而 `/ee` 则会对替换文本的评估结果再次进行评估。你可以使用的 `/e` 选项数量没有限制，但通常使用一个或两个就足够了。

### 5.10.7 /x

`/x` 扩展了模式语法，忽略空白字符以及 `#` 之后的所有内容。带有前导反斜杠的空白字符或 `#` 将被照常处理。此外，字符类内部的空格字符不会被忽略。使用 `/x` 插入的注释可以包含除关闭搜索定界符以外的任何字符。`/x` 对 `s///` 中的替换字符串没有影响，替换字符串将继续被视为双引号字符串。如果没有 `/x`，较长的模式可能难以理解和调试。

例如，考虑模式 `(abc)*\s+(def)+[ghi]{3,7}`。使用 `/x`，我们可以使其更具可读性和可理解性：

```
m/(abc)*       # 查找零个或多个 'abc' 出现，
  \s+           # 由一个或多个空白字符分隔，
  (def)+        # 随后是一个或多个 'def' 出现，
  [ghi]{3,7}    # 包含 3-7 个来自集合 'ghi' 的字母。
/x
```

你还可以将内联注释插入到模式中，放在前两个字符为 `?#` 的圆括号内：

```
next unless /^\d\.\d\d(?# 仅限两位小数)$/;
```

## 5.11 study

与模式进行比较的标量在每次调用 `m//` 或 `s///` 时通常都会被解析。`study` 提前分析标量，从而在每次比较时无需再次解析。

`study` 接受一个参数，即要解析的标量。如果没有参数，它默认为 `$_`。如果变量的值发生变化，`study` 的效果将失效。

由于 `study` 构建了一个描述目标标量中每个字符出现次数的链表，因此它需要一定的执行时间。仅当一个标量经常成为 `m//` 或 `s///` 的对象时，才使用 `study`。

**CORE Note**
不要将 `study` 与优化搜索的选项 `/o` 混淆。`study` 检查的是标量，而 `/o` 检查的是模式。如果一个标量值将与许多模式进行比较，请使用 `study`。如果一个模式包含不变的插值变量，请使用 `/o`。

## 5.12 正则表达式对象 (Regexp objects)

最近版本的 Perl 使得使用 `qr` 创建并编译 *模式对象* 成为可能。`qr` 的返回值是一个记得其创建时所用选项的字符串。例如：

```
my $regexp = qr/abc/i;
```

```
print "Found in 1\n" if ($text1 =~ /$regexp/);
print "Found in 2\n" if ($text2 =~ /$regexp/);
```

此代码中的模式仅在调用 `qr` 时编译一次。如果没有 `qr`，Perl 将不得不编译两次模式，每个 `if` 语句一次。

此外，`qr` 记得模式编译时使用的选项。因此，尽管我们的 `m//` 语句没有显式调用 `/i` 进行不区分大小写的搜索，但由于 `$regexp` 是使用 `qr` 和 `/i` 创建的，这意味着搜索将忽略大小写。

## 5.13 tr///

Perl 的 `tr///` 函数替换的是字符而非模式。（出于历史原因，`tr///` 也可以写成 `y///`。）

例如，`$string` 中所有的 `a` 字符都可以用以下方式变为 `b`：

```
$string =~ tr/a/b/;
```

这项任务用 `s///` 同样可以完成。然而，`s///` 不能同时将 **a** 变为 **b** 且将 **b** 变为 **a**。由于 `tr///` 是并行工作的，因此以下操作是可能的：

```
my $string = 'banana';      # 输出 'Before: banana'
print "Before: $string\n";
$string =~ tr/ab/ba/;
print "After: $string\n";    # 输出 'After: abnbnb'
```

`tr///` 返回它所做的替换次数。要计算一个字符在字符串中出现多少次，可以使用 `tr///` 将该字符替换为它自身：

```
$string = "aaabbbcccaaabbbcccd";
$count = ($string =~ tr/a/a/);
print $count, "\n"; # 输出 6
```

### 5.13.1 使用 `tr///`

`tr///` 将匹配字符串中的每个字符替换为替换字符串中相同位置的字符。
如果匹配字符串比替换字符串长，多出的字符将被替换为后者的最后一个字符：

```
my $string = 'banana'; # 输出 'Before: banana'
print "Before: $string\n";
$string =~ tr/abn/ba/;
print "After: $string\n"; # 输出 'After: ababab'
```

用于在 Usenet 上隐藏潜在冒犯性帖子的 `rot-13` 模式可以通过以下方式实现：

```
$article =~ tr/m-za-l/a-z/;
```

这个例子演示了 `tr///` 中范围的使用。虽然匹配字符串使用了两个范围，而替换字符串只有一个范围，但由于两者都包含 26 个字符，因此在翻译时形成了一一对应关系。
`tr///` 在编译期间构建其翻译表，因此不能在其匹配和替换字符串中插值变量。这可以通过 `eval` 来模拟：

```
$forwards = "abcdefg";
$backwards = "zyxwvut";

$_ = "gfedcba";
eval "tr/$forwards/$backwards/";

print "$_\n";
```

`tr///` 不处理元字符。例如，以下代码将从 `$string` 中删除 `s` 字符，而不是预期的空白字符：

```
$string =~ tr/\s//;
```

### 5.13.2 /c

与 `m//` 和 `s///` 一样，`tr///` 支持修改其行为的选项。
`/c` 强制 `tr///` 对搜索列表取补集，非常像一个否定字符类。以下代码将除 `g` 和 `r` 以外的所有字母变为 `Z`：

```
$string = join ' ', ("a" .. "z");
$string =~ tr/gr/Z/c; 
print $string;  # 输出 'ZZZZZZgZZZZZZZZZZZZZrZZZZZZZZZ'
```

### 5.13.3 /d

`/d` 选项告诉 `tr///`，如果搜索列表比替换列表长，多出的字符应该被删除而不是被替换。例如：

```
my $string1 = 'aaabbbcccdddeeefffgggaaaa';
my $string2 = 'aaabbbcccdddeeefffgggaaaa';

$string1 =~ tr/abcdefz/; # 不带 /d
$string2 =~ tr/abcdef/z/d; # 带 /d

print "1: $string1\n";  # zzzzzzzzzzzzzzzzzzzggzzzzzz
print "2: $string2\n";  # zzzggggzzzz
```

### 5.13.4 /s

`/s` 将重复出现的相同替换结果“压缩”为一个：

```
my $string = 'I have a secret to tell you.';
$string =~ tr/ /s;
print "$string\n";
```

## 5.14 跨多个文件进行替换

几种常见的 Perl 惯用法使得从命令行修改一个或多个文件变得非常简单，非常像传统的 Unix 程序 `sed`。要激活此行为，请使用 `-n` 或 `-p` 命令行开关，以及 `-e` 开关及其后的 Perl 代码字符串。

任何剩余的参数都被视为文件名。Perl 按顺序打开每个文件，像在 while 循环中一样遍历其行。每一行被放入 `$_` 中，然后执行 `-e` 的参数。`-p` 开关告诉 Perl 在每行修改后打印 `$_`，而 `-n` 开关则默认让 Perl 保持静默。例如，以下命令将 `foo.txt` 中每个出现的 `abc` 替换为 `123`。修改后的 `foo.txt` 将被发送到标准输出 (STDOUT)：

```
perl -p -e 's/abc/123/;' foo.txt
```

`-n` 和 `-p` 都不会改变原文件。修改后的输出可以通过管道传给另一个程序，或者通过重定向创建新文件：

```
perl -p -e 's/abc/123/;' foo.txt > new-foo.txt
```

要修改输入文件本身，请将 `-i` 标志与 `-n` 或 `-p` 结合使用。例如：

```
perl -ip -e 's/abc/123/;' foo.txt
```

这会修改 `foo.txt`，将所有出现的 `abc` 变为 `123`。由于出错的风险，`-i` 接受一个参数。如果参数存在，则原文件将以指定的后缀保存。例如：

```
perl -i.bak -p -e 's/abc/123/;' foo.txt
```

`foo.txt` 将被修改，原版本保留为 `foo.txt.bak`。

## 5.15 grep

第 3.8.7 节介绍了 `grep`，它允许我们通过使用代码块来过滤列表元素。然而，`grep` 的第一个参数也可以是一个模式，而不是代码块。在这种情况下，`grep` 将返回匹配该模式的列表元素。例如，以下是如何找到以 `a` 开头的单词：

```
my @animals = ("aardvark", "armadillo", "zebra", "crocodile");
@starts_with_a = grep /^a/, @animals;
print "@starts_with_a\n";  # 输出 'aardvark' 和 'armadillo'
```

注意我们不需要用大括号 (`{` 和 `}`) 将模式包围起来。但是，我们需要在模式和输入列表之间插入一个逗号。



## 5.16 结论

本章介绍了模式的概念以及 Perl 的 `s//`、`s///` 和 `tr///` 操作符。模式是 Perl 的核心，也是其最复杂的主题之一。关于模式的完整讨论，包括 Perl 内置字符类的完整列表和模式语法的扩展，请参阅 `perldoc perbre`。在本章中，我们讨论了以下内容：

- 文本模式基础，
- 元字符，
- 用户定义和系统定义的字符类，
- `m//` 和 `s///` 操作符，
- 使用圆括号进行捕获和分组，
- `m//` 和 `s///` 的可选参数，
- `tr///` 及其参数，以及
- 如何在命令行上替换多个文件中的文本。

在下一章中，我们将通过讨论模块和面向对象编程来结束 Perl 基础知识的讨论。

## 模块

## 本章主题

- 包
- 模块
- 导出值
- 创建简单常量
- 版本号
- 一些示例模块

## 第 6 章

多年来，Perl 已发展到包含许多新功能。这些功能使语言更丰富、更有用——但它们也使程序员和 Perl 维护者更加复杂。

Perl 5 部分地解决了这个问题，它使语言可以通过模块进行扩展，这些模块的复杂性范围广泛，从方便变量到复杂的数据库客户端和 Web 开发环境。模块使得 Perl 能够在不改变语言本身的情况下进行增量改进。

本章首先讨论 Perl 包，这允许我们将变量和子程序放在命名空间层次结构中。一旦我们讨论了包，我们就开始讨论模块——如何使用它们，如何编写它们，以及如何改进它们。

在本章结束时，你应该不仅了解 Perl 模块的工作原理，还了解如何在程序中有效地使用它们。

## 6.1 包

从事大型项目的程序员经常发现变量或子程序名称被其他人使用。Perl 和其他语言提供了 *包* 或 *命名空间*，这使得避免此类冲突变得更加容易。包类似于人类社会中的姓氏，允许多个 David 或 Jennifer 无歧义地共存。

### 6.1.1 包

Perl 中的每个全局变量都存在于一个包中，默认包是 `main`。全局变量 `$x` 实际上是 `$main::x` 的简写，其中 `main` 是包，`$x` 是变量，`::` 将包名与非限定变量名分开。

我们可以类似地引用其他包中的变量。例如，`$fruit::mango`、`@fruit::kiwi` 和 `%fruit::apple` 都在 fruit 包中。如你所见，表示数据类型（$、@ 或 %）的符号位于包名之前，而不是非限定变量名之前。与变量一样，包在第一次被引用时才会生效。

包名可能包含 `::`，这允许我们创建看似层次结构的命名空间。例如，`$fruit::tropical::kiwi` 是包 `fruit::tropical` 中的变量 `$kiwi`。然而，这些名称仅对程序员有意义；Perl 不会注意或强制执行层次结构。就 Perl 而言，两个不相关的模块可以位于同一包层次结构下，而两个相关的模块可以位于完全不同的包中。

在程序中的任何时候，我们都可以通过给出完全限定的名称来设置或检索任何全局变量的值：

```
$main::x = 5;
$blueberry::x = 30;

print "main::x = $main::x\n";
print "blueberry::x = $blueberry::x\n";
```

### 6.1.2 词法作用域变量和包

词法作用域变量存在于包之外，位于一个称为 *scratchpad* 的单独区域中。它们与包或全局变量无关。`$main::var` 和词法作用域变量 `$var` 之间没有关系，除了在程序员的脑海中。这个程序完全合法，但对程序员来说很难理解：

```
#!/usr/bin/perl
# filename: globals-and-lexicals.pl

use warnings;

$main::x = 10;                          # Global
my $x = 20;                             # Lexical

print "x = '$x'\n";                     # Prints 20 (lexical)
print "main::x = '$main::x'\n";         # Prints 10 (global)
```

一旦词法作用域变量 $x 被声明，就必须使用其完全限定名来检索 $main::x。否则，Perl 将假设 $x 指的是词法作用域变量 $x，而不是全局变量 $main::x。

### 6.1.3 use strict

`use strict` 告诉 Perl 编译器禁止使用未限定的全局变量，从而避免我们在前面程序中看到的歧义。当 `use strict` 处于活动状态时，$x 必须引用一个用 `my` 显式声明的词法作用域变量。如果没有声明这样的词法作用域变量，程序将因编译错误而退出：

```
#!/usr/bin/perl
# filename: counter.pl

use strict;
use warnings;

# Declare $counter lexical within the foreach loop
foreach my $counter (0 .. 10)
{
    print "Counter = $counter\n";
    $counter++;
}

# $counter has disappeared -- fatal compilation error!
print "Counter at the end is $counter\n";
```

我们可以通过将 $counter 声明为顶级词法作用域变量来修复此程序：

```
#!/usr/bin/perl
# filename: new-counter.pl

use strict;
use warnings;

# Declare $counter to be lexical for the entire program
my $counter;

# Declare $index to be lexical within the foreach
foreach my $index (0 .. 10)
{
    print "Counter = $counter\n";
    $counter++;
}

# Counter still exists
print "Counter at the end is $counter\n";
```

### 6.1.4 use vars 和 our

有经验的 Perl 程序员会在他们的程序中包含 `use strict`，因为它能捕获许多错误。然而，通过全名引用全局变量很快就会变得乏味。

`use vars` 通过为 `use strict` 创建一个例外来提供帮助。在传递给 `use vars` 的列表中命名的变量可以通过它们的非限定名引用，即使在 `use strict` 处于活动状态时也是如此。例如，以下代码告诉 Perl 当前包中的 $a、$b 和 $c 不需要完全限定：

```
use vars qw($a $b $c);
```

在 `my` 和 `use vars` 之间发生冲突的情况下，词法作用域变量具有优先权。（毕竟，你总是可以使用其完全限定名来设置和检索全局变量的值，但词法作用域变量只有一个名称。）以下程序演示了这一点：

```
#!/usr/bin/perl
# filename: globals-and-lexicals-2.pl

use strict;
use warnings;
use vars qw($x);  # Allows us to write $main::x as $x

$x = 10;          # Sets global $main::x
my $x = 20;       # Sets lexical $x
$x = 30;          # Sets lexical $x, not global $main::x

print "x = '$x'\n";                # Prints 30 (lexical)
print "main::x = '$main::x'\n";   # Prints 10 (global)
```

从 Perl 5.6 开始，`use vars` 已被弃用，转而使用 `our`。`our` 类似于 `my`，因为它的声明仅持续到当前词法作用域。然而，`our`（就像 `use vars` 一样）适用于全局变量，而不是词法作用域变量。我们可以使用 `our` 重写此程序如下：

```
#!/usr/bin/perl
# filename: globals-and-lexicals-with-our.pl

use strict;
use warnings;
our $x;           # Allows us to write $main::x as $x

$x = 10;          # Sets global $main::x
my $x = 20;       # Sets lexical $x
$x = 30;          # Sets lexical $x, not global $main::x

print "x = '$x'\n";                # Prints 30 (lexical)
print "main::x = '$main::x'\n";   # Prints 10 (global)
```

### 6.1.5 切换默认包

要切换到新的默认包，请使用 `package` 语句：

```
package newPackageName;
```

一个程序可以随心所欲地更改默认包，尽管这样做可能会让下一个维护你的代码的人感到困惑。请记住，`package` 更改的是默认命名空间；它不会更改你通过显式命名其包来设置或接收任何全局变量值的能力。

`use vars` 和 `our` 之间存在一个微妙的差异，当我们切换包时就会发挥作用。当你切换到不同的默认包时，`use vars` 将不再有效。例如：

```
package foo;       # Make the default package 'foo'
use vars qw($x);   # $x is shorthand for $foo::x

$x = 5;             # Assigns $foo::x

package bar;       # Make the default package 'bar'
print "'$x'\n";     # $x refers to $bar::x (undefined)

package foo;       # Make the default package 'foo' (again)
print "'$x'\n";     # $x refers to $foo::x
```

在这段代码中，`use vars` 告诉 Perl $x 是 $foo::x 的简写。当我们切换到默认包 bar 时，$x 不再指的是 $foo::x，而是 $bar::x。如果没有 `use strict`，Perl 允许我们检索未声明的全局变量的值，其值为 `undef`。当我们返回到包 foo 时，$x 再次指的是 $foo::x，并且之前的值再次可用。

相比之下，使用 `our` 声明的全局变量即使在切换到不同的包之后，仍然可以使用其短名称访问：

```
package foo;       # Make the default package 'foo'
our $x;            # $x is shorthand for $foo::x

$x = 5;             # Assigns $foo::x

package bar;       # Make the default package 'bar'
print "'$x'\n";     # $x still refers to $foo::x
```

要让 $x 指的是 $bar::x，我们必须在第二个 `package` 语句之后立即添加一个额外的 `our` 声明：

```
package foo;       # Make the default package 'foo'
our $x;            # $x is shorthand for $foo::x

$x = 5;             # Assigns $foo::x

package bar;       # Make the default package 'bar'
our $x;            # Now $x is shorthand for $bar::x
```



 ```
our $x;                    # $x 现在是 $bar::x 的简写
print "'$x'\n";            # $x 现在指向 $bar::x
```

## 6.1.6 子程序

当我们声明一个子程序的时候，它默认被放在当前的包（package）中：

```
package abc;
sub foo {return 5;}         # 完整名称是 abc::foo
```

这意味着当我们使用多个包时，可能需要限定子程序的名称：

```
package numbers;          # 默认包是 "numbers"
sub gimme_five { 5; }     # 定义一个子程序

package main;             # 默认包现在是 "main"

my $x = gimme_five();    # 无法执行 main::gimme_five()
print "x = '$x'\n";       # 打印 5
```

这段代码会以致命错误退出，Perl 报错说没有定义子程序 main::gimme_five。我们可以通过使用完全限定名称来调用子程序，从而修复这个问题：

```
package numbers;                    # 默认包是 "numbers"
sub gimme_five { 5; }               # 定义一个子程序

package main;                       # 默认包现在是 "main"

my $x = numbers::gimme_five();      # 用包名限定 gimme_five()
print "x = '$x'\n";                  # 打印 5
```

## 6.2 模块

模块使得在多个程序中复用 Perl 代码变得容易。编写一个 Perl 模块涉及在一个包中定义一组变量和子程序，然后让这些定义可供外部使用。就像你可以在程序中使用子程序来避免重复代码一样，你也可以通过编写模块来避免在一组程序中重复代码。在本节中，我们将看到创建和使用 Perl 模块是多么简单。

### 6.2.1 创建模块

要编写一个模块，请创建一个以 `.pm` 为后缀的文件。该文件应该定义全局变量和子程序，全部位于一个与文件名同名的包中。如果文件名为 `Foo.pm`，那么它应该在 `Foo` 包中定义变量和子程序。（用户自定义的模块和包名通常以大写字母开头。）

如果包名包含 `::`，例如 `Food::Cooking`，那么文件应该命名为 `Cooking.pm`，并放在名为 `Food` 的目录中。Perl 将层级分隔符 `::` 转换为目录分隔符，无论你运行在哪个平台上。因此，`Food::Cooking` 在 Unix 系统中对应 `Food/Cooking.pm`，在 Windows 系统中对应 `Food\Cooking.pm`。在 Perl 程序中，这些平台特定的差异通常是不可见的。

模块通常以一条 `package` 语句开头，指定模块的变量和子程序将要放入的包。所以在 `Food::Cooking` 中，第一行会是：

```
package Food::Cooking;
```

模块的最后一行必须求值为 `TRUE`。这通常是通过在最后一行放置数字 `1` 来实现的：

```
1;
```

以下是一个完全合法的 `Mathtest` 模块的定义，它定义了两个变量和一个子程序：

```
use strict;

package Mathtest;
our ($pi, $e);

$pi = 3.14159;       # 定义 $Mathtest::pi
$e = 2.7182818;      # 定义 $Mathtest::e

sub circle_area     # 声明一个子程序
{
    # 获取子程序的参数
    my $radius = shift;
```

```
    # 返回计算出的面积
    return ($pi * $radius * $radius);
}
```

```
1;
	# 成功加载
```

### 6.2.2 使用我们的模块

一旦创建了 Mathtest，程序就可以通过编译时 `use` 语句来使用它：

```
use Mathtest;
```

程序也可以使用 `-M` 命令行参数：

```
perl -MMathtest -e 'print "$Mathtest::pi\n";'
```

这可以重写为：

```
perl -e 'use Mathtest; print "$Mathtest::pi\n";'
```

### 6.2.3 模块加载的细节

数组 `@INC` 列出了 Perl 应该在其中查找模块的目录。当遇到 `use` 语句时，Perl 会按顺序遍历 `@INC` 中的目录，找到匹配项时停止。

以下一行命令显示 `@INC` 的内容：

```
perl -e 'print join "\n", @INC, "\n";'
```

在我的计算机上，这个程序显示了以下内容：

```
/usr/local/lib/perl5/5.6.1/i686-linux
/usr/local/lib/perl5/5.6.1
/usr/local/lib/perl5/site_perl/5.6.1/i686-linux
/usr/local/lib/perl5/site_perl/5.6.1
/usr/local/lib/perl5/site_perl/5.6.0/i686-linux
/usr/local/lib/perl5/site_perl/5.6.0
/usr/local/lib/perl5/site_perl
.
```

如果 `Mathtest.pm` 位于这些目录中的任何一个，那么在我们的程序中使用 `use Mathtest` 就会生效。如果 Perl 在这些目录中找不到 `Mathtest.pm`，程序会以致命的编译错误退出。`.` 代表当前目录，这意味着 Perl 通常会在执行程序的同一目录中查找模块。激活污点模式（参见第 13.3 节）会将 `.` 从 `@INC` 中移除，作为一种安全措施。

程序可以使用 `use lib` 向 `@INC` 添加目录：

```
use lib "/usr/random/directory";
```

`use lib` 将目录添加到 `@INC` 的前端，优先于默认目录。命令行程序可以使用 `-I` 达到相同效果：

```
perl -I/usr/local/perl/modules -I/home/joeuser/modules -MJoe -w
```

当 Perl 使用 `use` 找到并加载一个模块时，它会向 `%INC` 添加一个键值对。`%INC` 中的每个键都是模块名称，其对应的值是加载它的文件。这确保每个模块只加载一次，即使它出现在两个 `use` 语句中。

### 6.2.4 使用模块

一旦加载了模块，它的变量和子程序就对程序可用了。例如：

```
use Mathtest;

my $log_base = $Mathtest::e;
print "Log base: $log_base\n"; # 打印 2.7182818

my $radius = 10;
my $area =
    Mathtest::circle_area($radius);
print "Area = $area\n"; # 打印 314.159
```

在模块中声明的全局变量与其他全局变量没有什么不同。因此，我们可以修改模块中定义的全局变量，如以下代码所示：

```
use Mathtest; # 导入模块
$Mathtest::pi = 4; # 重新定义 pi！

my $radius = 10;
my $area = Mathtest::circle_area($radius);
print "$area\n"; # 打印 400
```

除非模块的文档明确鼓励这种行为，否则重新定义模块定义的变量通常是一个坏主意。

### 6.2.5 模块中的词法变量

正如我们已经看到的，词法变量看起来与全局变量相似，但行为却大不相同。每个全局变量都与一个包相关联，并持续到程序退出。相比之下，词法变量没有任何关联的包，并且在其封闭块超出范围时消失。

由于它们没有包，在模块顶层作用域定义的词法变量对模块外部的程序是不可见的。这有时可能有用，但通常会导致困惑——特别是对于那个怎么也想不通为什么无法访问模块变量的程序员来说！

理解全局变量和词法变量之间的区别是 Perl 编程的关键部分，在使用模块时尤其如此。虽然在可能的情况下使用词法变量通常是个好主意，但这不包括必须对外部世界可见的模块变量。

## 6.3 导出符号

正如我们之前看到的，Perl 程序可以完全访问导入模块中定义的变量和子程序。然而，对模块定义的每个变量和子程序都使用完全限定名称很快就会变得乏味。

### 6.3.1 基本导出功能

一个模块要向调用者的命名空间导出一个或多个标识符，它必须：

- 使用 Exporter 模块，它是标准 Perl 发行版的一部分，
- 通过设置变量 `@ISA`（参见第 7.3.1 节）等于 `('Exporter')`，声明该模块继承 Exporter 的功能，以及
- 通过设置一个或多个变量 `@EXPORT`、`@EXPORT_OK` 和 `%EXPORT_TAGS`，指示在什么情况下应该导出标识符。

`@EXPORT` 是导出标识符最简单的方式，但也是最危险的：`@EXPORT` 中的任何标识符都会被导出到调用程序的命名空间，除非调用者另有指示。例如，以下内容定义了 MyModule，它默认导出 `$a` 和 `@b`：

```
package MyModule;

use Exporter;         # 获得导出能力
our (@EXPORT, @ISA);    # 全局变量

@ISA = qw(Exporter);   # 利用 Exporter 的能力
@EXPORT = qw($a @b);    # 默认导出 $a 和 @b

$a = 5;                 # 赋值
@b = (1, 2, 3);

1;                      # 始终返回真值
```

当程序调用 `use MyModule` 时，变量 `$a` 和 `@b` 将可以作为 `$MyModule::a` 和 `@MyModule::b` 使用，也可以作为 `$main::a` 和 `@main::b` 使用。（当然，这假设执行 `use` 时的默认包是 `main`。）`$main::a` 和 `@main::b` 的任何现有值都会被覆盖。

调用程序可以通过显式传递应该导出的标识符列表来覆盖 `@EXPORT` 的值。例如：

```
use MyModule qw($a);    # 只导入 $a
```

上述代码导入了 `$a`，但没有从 MyModule 导入 `@b`。我们可以通过传递空列表来导入模块而不导入任何标识符：

```
use MyModule ();        # 不导入当前包
```



## 6.3 导出符号

为了避免潜在的命名空间污染，请将可导出标识符放置在 `@EXPORT_OK` 中。`@EXPORT_OK` 与 `@EXPORT` 类似，不同之处在于其内容仅在被显式请求时才会被导出。

模块还可以创建标识符的命名组，以便在一个块中导出。组名被称为 *导出标签 (export tags)*，它们构成了 `%EXPORT_TAGS` 的键。与每个键关联的值是一个数组引用，列出了属于该组的标识符。在 `%EXPORT_TAGS` 中命名的标识符必须出现在 `@EXPORT` 或 `@EXPORT_OK` 中。

例如，下面所示的 Conversions 模块通过将四个子程序 (`inch2cm`, `gal2liter`, `dollar2pound` 和 `dollar2mark`) 列在 `@EXPORT_OK` 中，将它们声明为可导出的：

```perl
package Conversions;

use Exporter;		# 获取导出能力

our (@ISA, @EXPORT,	# 声明一些全局变量
     @EXPORT_OK, %EXPORT_TAGS,
     $inch2cm, $gal2liter, $dollar2pound, $dollar2mark);

@ISA = qw(Exporter);	# 利用 Exporter 的能力

@EXPORT_OK =		# 如果显式请求，则导出
    qw($inch2cm $gal2liter $dollar2pound $dollar2mark);

%EXPORT_TAGS =		# 标签组
    ("metric" => [qw($inch2cm $gal2liter)],
     "currency" => [qw($dollar2pound $dollar2mark)]);

# 子程序定义放在这里

1;				# 始终返回真值
```

我们可以在 `use` 语句中通过命名其标签组来导入 `dollar2pound` 和 `dollar2mark`，在标签名称前加上冒号 (`:`)：

```perl
use Conversions qw(:currency);	# 导入 'currency' 标签组
```

`perldoc Exporter` 更详细地描述了 Exporter 模块，包括选择性导入符号的高级方法。

## 6.4 示例模块

Perl 发行版自带了许多模块，而 CPAN（见 1.6 节）还提供了数千个其他模块。本节介绍其中几个模块及其使用方法。

### 6.4.1 Math::Trig

Math::Trig 模块由 Jarkko Hietaniemi 和 Raphael Manfredi 编写，它定义了用于弥补 Perl 缺失的一些三角函数的子程序。默认情况下，其所有子程序都会导出到调用者的包中。

Math::Trig 定义的子程序包括返回弧度角正切值的 `tan`，以及将角度转换为弧度的 `deg2rad`。以下是使用该模块的示例：

```perl
#!/usr/bin/perl

use strict;
use warnings;

use Math::Trig;

my $angle_degrees = 30;
my $angle_radians = deg2rad $angle_degrees;
my $tangent = tan $angle_radians;

print "Tangent of $angle_degrees degrees is $tangent.\n";
```

### 6.4.2 File::Compare

File::Compare 由 Nick Ing-Simmons 编写，用于比较两个文件。如果文件相等则返回 0，如果文件不同则返回 1，如果发生错误则返回 -1。

默认情况下，File::Compare 将 `compare` 子程序导出到调用者的包中。以下程序使用 File::Compare 来比较两个文件：

```perl
#!/usr/bin/perl
# filename: compare-files.pl

use strict;
use warnings;
use File::Compare;

# 我们应该比较哪些文件？
my $file1 = "/home/reuven/.bashrc";
my $file2 = "/home/reuven/.bash_profile";

# 比较文件并获取结果
my $result = compare($file1, $file2);

if ($result == 0)
{
    print "'$file1' and '$file2' are identical.\n";
}
elsif ($result == 1)
{
    print "'$file1' and '$file2' are different.\n";
}
elsif ($result == -1)
{
    die "Problem running File::Compare::compare: $! ";
}
else
{
    die "Error! Result of '$result' from File::Compare: $! ";
}
```

### 6.4.3 Getopt::Long

Getopt::Long 由 Johan Vromans 编写并可在 CPAN（见 1.6 节）上获取，它使 Perl 程序能够轻松接受命令行参数。Unix 程序通常允许使用单字母参数或等效的单词参数来调用选项。例如，GNU `cat` 将 `-n` 和 `--number` 选项视为等效。

命令行参数通常带有值。例如：

```
program --number=5
```

Getopt::Long 自动导出 `GetOptions` 子程序。`GetOptions` 接收一个哈希作为参数，其中键描述数据类型，值是对应应当被分配参数值的变量引用。例如，程序可以使用以下代码自动将 `-number` 标志的整数参数放入 `$number` 变量中：

```perl
GetOptions("number=i" => \$number);
```

为了使 `-number` 和 `-n` 成为彼此的别名，请使用竖线 (`|`) 分隔可能性。以下程序演示了如何将此功能集成到程序中：

```perl
#!/usr/bin/perl
# filename: test-getopt.pl

use strict;
use warnings;
use Getopt::Long;

# 声明变量并给出默认值
my $number = 0;

# 获取选项
my $success = GetOptions("number|n=i" => \$number);

# 使用变量
print "Option was $number\n" if $success;
```

如果此程序在没有 `-number` 或 `-n` 的情况下被调用，`GetOptions` 不会修改 `$number`。`GetOptions` 还会测试传递给 `-number` 的数据类型，如果用户传递的是字符串或浮点数，则以致命错误退出。安装后通过 `perldoc Getopt::Long` 即可查看 Getopt::Long 的手册，其中详细描述了模块的类型检查。

### 6.4.4 Data::Dumper

Data::Dumper 由 Gurusamy Sarathy 编写并可通过 CPAN（见 1.6 节）获取，它使得存储、传递和检索复杂数据结构成为可能。默认情况下，Data::Dumper 导出其 `Dumper` 子程序。以下程序演示了 Data::Dumper 如何存储一个数组的数组：

```perl
#!/usr/bin/perl
# filename: demo-dumper.pl

use strict;
use warnings;
use Data::Dumper;

# 翻译 0-1-2-3 (英语, 西班牙语, 希伯来语)
my @array0 = qw(zero cero efes);
my @array1 = qw(one uno achat);
my @array2 = qw(two dos shtayim);
my @array3 = qw(three tres shalosh);

# 创建对我们的数组之数组的引用
my $numbers_ref = [\@array0, \@array1, \@array2, \@array3];

print Dumper($numbers_ref), "\n";
```

`demo-dumper.pl` 的输出如下：

```
$VAR1 = [
          [
            'zero',
            'cero',
            'efes'
          ],
          [
            'one',
            'uno',
            'achat'
          ],
          [
            'two',
            'dos',
            'shtayim'
          ],
          [
            'three',
            'tres',
            'shalosh'
          ]
        ];
```

Data::Dumper 特别适用于将数据结构保存到磁盘然后重新读取。以下程序从文件 `/tmp/output-file` 中读取此结构，使用 `eval` 将其检索到词法变量中，然后显示其内容：

```perl
#!/usr/bin/perl
# filename: read-dumped-data.pl

use strict;
use warnings;

my $VAR1;

# 是哪个文件？
my $file = "/tmp/output-file";

# 打开文件句柄
open FILE, $file or die "Cannot read '$file': $! ";

# 一次性抓取整个文件
undef $/;

# 读取内容
my $contents = (<FILE>);

# 关闭文件句柄
close FILE;

# 将内容求值并转换为一个新的数组引用
eval $contents;

foreach my $number (@$VAR1)
{
        print "English: $number->[0]\n";
        print "Spanish: $number->[1]\n";
        print "Hebrew: $number->[2]\n";
        print "\n";
}
```

## 6.5 使用 POD 为模块编写文档

Perl 文档通常编写得非常好且完整。这部分归功于 POD（"plain old documentation"，简单旧文档）格式，它允许将文档穿插在 Perl 模块中。POD 可以由许多不同的程序读取，包括随 Perl 自带的几个程序——`perldoc`、`pod2html`（用于 HTML 输出）、`pod2latex`（用于 LATEX 输出）和 `pod2man`（用于 Unix 风格的 man 页）。

### 6.5.1 POD 定义

POD 指令直接放置在 Perl 模块内部。POD 识别三种类型的行：

- 普通文本行原样保留。
- 缩进的文本行原样保留，但保持缩进。
- POD 命令始于第一列，并以等号 (`=`) 开头。这就是 Perl 区分代码和文档的方式。

每个 POD 命令通常影响一段文本。例如：

```perl
package Howdy;

=head1 NAME

    Howdy - A module for testing cowboy-speak

=head1 SYNOPSIS

    This module allows programs to display error messages
    in cowboy-speak, as well as plain ol' English.

=head1 DESCRIPTION
```



如果你想知道戴着你的高顶礼帽时该说什么，可以使用本模块。

```
=cut
```

本模块完全由一个`package`声明和 POD 文档组成。POD 的`=head1`命令用于引入一级标题，通常用于最高级别的章节标题。（还有一个类似的`=head2`命令，用于较小的标题。）`=head1`节中的标题文本传统上采用首字母大写。

## 6.5.2 编写和阅读 POD

`=cut`命令用于结束一段 POD。如果模块包含多个 POD 段，则可能包含多个`=cut`命令。例如，以下模块包含三个 POD 段，每段都以`=cut`结束：

```
package PodTest;

=head1 NAME

    PodTest - Demonstrates POD module

=head1 SYNOPSIS

    use PodTest;
    my $variable = $PodTest::a;

=head1 DESCRIPTION

    This module demonstrates how to write POD documentation. It
    doesn't do anything else. If you use this module, you deserve
    what you get.

=cut

use vars qw($a $b $c);

$a = 1;
$b = 2;
$c = 3;

=head2 $a
```

C<$a>变量的值为 1。

### $b

C<$b>变量的值为 2。

```
sub return_five
{
    return 5;
}

1;
```

### return_five

子程序`return_five`返回 C<5>。

上述模块演示了单字母 POD 命令，如 C 和 I，它们用于修改特定字母或单词的显示方式。C 将`<`和`>`之间的文本视为字面代码，I 将其显示为斜体，B（在前面的示例中未显示）则将其显示为粗体。变量、子程序和模块名通常使用 C<>来显示。

另一个有用的单字母命令是 L，它用于创建指向另一个文件、文档或手册页中某一节的链接。

`perldoc`是随 Perl 附带的工具，是阅读 POD 文档最简单的方式。输入 `perldoc Module`会在 `@INC`中查找该模块并显示其 POD 文档。如果模块不存在，`perldoc`会输出错误信息并退出。

## 6.6 总结

本章我们探讨了 Perl 的命名空间以及如何利用它们来编写可复用的模块。具体来说，我们讨论了以下内容：

- Perl 命名空间以及如何使用 `package`，
- 创建 Perl 模块，
- 如何从调用子程序的环境中检索信息，
- Perl 如何查找模块，
- 如何将名称有选择地导出和导入到当前包中，以及
- 如何使用 POD 编写模块文档。

# 对象

## 本章主题

- 对象
- 定义方法
- 继承
- 创建类

# 第 7 章

在上一章中，我们了解了创建 Perl 模块是多么简单方便，可以将变量和子程序捆绑在命名空间下。然而，在过去 20 年中，过程式编程已经逐渐让位于面向对象编程。对象将数据和代码组合成整洁的包，使处理复杂数据结构变得更加容易。

本章将介绍如何将 Perl 模块转换为类文件。我们将讨论构造函数、实例变量、方法和继承。我们还将讨论 Perl 中的对象与其他语言中对象的一些差异，例如析构函数和私有实例变量。

最后，我们将经历创建一些自定义对象的过程，反思这些设计决策以及它们如何影响使用我们类的程序员。

学完本章后，你应该能够熟练使用 Perl 的模块和对象。你将了解它们在哪些场景下能提供帮助，以及如何将它们整合到自己的程序中。

## 7.1 对象

程序员无需了解子程序的实现方式就能调用它。事实上，这正是子程序的一大优势：只要接口保持稳定，实现可以随意更改——添加功能、提高速度、修复缺陷。

对象同样将接口与实现分离，不同的是，它们不仅隐藏了代码，还隐藏了操纵这些代码的数据。只要对象的接口保持稳定，其实现——数据的内部表示和修改数据的方法——就可以不断改进和扩展。

### 7.1.1 对象简介

在过程式编程中，你向子程序传递一个或多个参数：

```
foo($data); # Invoke subroutine foo on $data
```

面向对象编程则颠倒了这种关系，将数据结构（即*对象*）作为核心：

```
$object->foo(); # Ask $object to invoke its foo method
```

上面的代码要求 `$object`调用其 `foo`方法。（假设 `$object`关联了一个 `foo`方法。如果没有，我们的程序将因运行时错误而退出。）不同的对象可以拥有同名但效果可能不同的方法：

```
$triangle->draw(); # Tells $triangle to draw itself
$hexagon->draw(); # Tells $hexagon to draw itself
$cowboy->draw(); # Tells $cowboy to draw his gun
```

每种类型的对象称为一个*类*，该类型的对象称为*实例*。一个对象在程序中可以被"实例化"的次数没有限制，就像我们可以创建的标量、数组和哈希的数量没有限制一样。

### 7.1.2 Perl 对象是如何工作的？

在 Perl 中，每个类都在自己的模块中定义（参见第 6 章）。类的每个实例通常是一个哈希引用，其键值对包含对象的*实例变量*（即唯一状态）。

要从实例变量中检索值，可以将对象视为一个简单的哈希引用：

```
$variable = $object->{variable};
```

为实例变量赋新值的方式也是一样的：

```
$object->{variable} = $new_value;
```

**核心提示**

> 任何标量都可以用作哈希键，这意味着实例变量名可以包含空格字符和不可打印符号。

有关 Perl 中对象的完整信息，请参阅在线文档。`perldoc perltoot`是一份关于 Perl 对象的教程，`perldoc perlobj`是关于 Perl 对象更完整的参考文档。

## 7.2 方法

要在 Perl 中定义一个类，可以创建一个包含子程序的模块，这些子程序实际上就是方法。方法与子程序只有一个区别：当方法被调用时，Perl 会隐式地将第一个参数赋值为调用该方法的对象。例如，考虑以下代码行：

```
$value = $object->mymethod($arg1, $arg2);  # Invoke mymethod on $object
```

如果 `$object`是 Class 的实例，上述代码将被静默重写为：

```
$value = Class::mymethod($object,
                         $arg1, $arg2);     # Rewritten method call
```

`mymethod`的定义必须考虑这种重写，将第一个参数视为对象。按照惯例，该对象被称为 `$self`。例如，以下 `mymethod`的简单定义始终返回数字 5：

```
sub mymethod
{
    # Grab the object itself
    my $self = shift;

    my $param1 = shift; # Gets value of $arg1
    my $param2 = shift; # Gets value of $arg2

    return 5; # Returns the number 5
}
```

一旦方法中有了 `$self`的引用，我们就可以调用方法、设置实例变量以及检索实例变量的值：

```
sub another_method
{
    # Grab the object itself
    my $self = shift;

    my $param1 = shift; # Gets value of $arg1
    my $param2 = shift; # Gets value of $arg2

    # Sets instance variables
    $self->{var1} = $param1;
    $self->{var2} = $param1 * $param2;

    # Invoke mymethod on $self
    $self->mymethod();

    # Returns instance variable "var2"
    return $self->{var2};
}
```

### 7.2.1 构造函数

我们现在已经了解了如何设置和检索实例变量，以及如何编写方法。但有一个关键问题尚未解决：如何实例化一个新对象？

每个对象至少有一个*构造函数*方法，传统上称为 `new`。构造函数创建一个类的新实例，并将其数据初始化为已知的默认值。例如，下面是一个简单的构造函数：



```
sub new
{
    # 获取（隐式传递的）类
    my $class = shift;

    # 创建一个空白对象，一个指向匿名哈希的引用
    my $self = {};

    # 设置三个实例变量
    $self->{scalar} = "hello";
    $self->{array} = [1, 2, 3];
    $self->{hash} = {"one" => 1, "two" => 2};

    # 将其转换为对象
    bless $self, $class;
}
```

我们很快将讨论这个构造函数如何工作的细节；现在，请理解 `new` 返回的是该类的一个实例。如果这个 `new` 方法定义在 `Test.pm` 中，我们可以使用以下方式创建一个新的 `Test` 类实例：

```
use Test;

my $object = Test->new(); # -> 将其作为方法调用，而不是子例程
```

Perl 还允许我们在类名之前放置方法名，这有时可读性更强：

```
my $test1 = new Test;    # 创建一个实例
my $test2 = new Test;    # 创建第二个实例
```

在上面的代码中，`$test1` 和 `$test2` 是两个 `Test` 实例。

## 7.2.2 构造函数内部

正如我们所看到的，Perl 会静默地重写方法调用，使得对象成为第一个参数。但构造函数是在类上调用的，而不是在实例上调用——因此，隐式传递的第一个参数将是类名，而不是对象实例本身。因此，我们示例中的 `new` 构造函数将其隐式第一个参数赋值给 `$class`。我们在对对象调用 `bless` 时使用 `$class`，这将在后面描述。

一旦我们分配了 `$class`，我们就开始组装对象本身。正如我们已经看到的，Perl 中的对象通常基于哈希引用。因此，要创建我们的新实例，我们创建一个新的哈希引用 (`$self`)，并用键（实例变量名）和值（实例变量值）填充它。

在上面的示例 `new` 中，我们将三个实例变量赋值给 `$self`：`scalar`（包含一个标量值）、`array`（包含一个数组引用）和 `hash`（包含一个哈希引用）。正如这所展示的，我们可以在实例变量中存储任何标量值，包括引用——包括另一个对象的实例。正如我们可以创建任意复杂的数据结构（参见第 2.8.5 节）一样，我们也可以组合任意复杂的对象，其实例变量指向其他对象。

## 7.2.3 对新对象进行 bless

内置的 `bless` 函数将一个引用（通常是哈希引用）转换为对象。它接受两个参数，引用和类名，并返回该引用的一个新实例，作为该类的一个实例。调用 `bless` 后，我们就可以在 `$self` 上调用方法，以及设置和检索其数据。因为 `bless` 返回新创建的对象，其调用通常是 `new` 中的最后一行。

构造函数可以像任何其他方法一样接受参数。例如，以下构造函数接受一个参数，其值被逐字放置在 `arg` 实例变量中：

```
sub new
{
    # 获取我们的类型
    my $class = shift;
    # 获取我们的参数
    my $arg = shift;
    # 创建一个空白对象，一个指向匿名哈希的引用
    my $self = {};
    # 设置一个实例变量
    $self->{arg} = $arg;

    # 将其转换为对象
    bless $self, $class;
}
```

如果这个构造函数为 `Object` 类定义，我们的程序可以这样做：

```
use Object;

my $thing_a = new Object(10);    # arg 是 10
print $thing_a->{arg}, "\n";     # 打印 10

my $thing_b = new Object(20);    # arg 是 20
print $thing_b->{arg}, "\n";     # 打印 20
```

以下是使用 `->` 编写此代码的方式：

```
use Object;

my $thing_a = Object->new(10);   # arg 是 10
print $thing_a->{arg}, "\n";     # 打印 10

my $thing_b = Object->new(20);   # arg 是 20
print $thing_b->{arg}, "\n";     # 打印 20
```

## 7.2.4 析构函数

因为 Perl 自动管理内存，所以它不需要一个 **destructor** 方法来移除已分配的对象。但是，我们可以选择为我们的对象定义一个 `DESTROY` 方法。`DESTROY` 在我们的对象从内存中移除时由 Perl 隐式调用——这定义上只会在我们使用完对象之后发生。

大多数 Perl 对象不需要 `DESTROY` 方法，我们忽略它。关于 `DESTROY` 的更多信息，请参阅 **perlobj** 和 **perldoc perl**。

## 7.3 继承

面向对象编程使得一个类可以*继承*另一个类的特征，就像孩子从父母那里继承特质一样。

当一个类是另一个类（称为子类）的更具体版本时，继承是可能的，这被称为“is-a”关系。这不同于“has-a”关系，后者意味着一个对象包含另一个对象。因此 `Car` is-a `Vehicle`（并从中继承），而 `Car` has-a `Trunk`。我们用一个实例变量表示“has-a”关系，用继承表示“is-a”关系。

> **核心提示**
> 面向对象编程的新手常常混淆所有权与继承的概念。即使孩子在学校、与朋友玩耍或看电视时，他们仍然保留着父母的特质。同样，当一个对象包含另一个对象时，其特质和继承特征也不会改变。

### 7.3.1 @ISA

Perl 使用全局数组 `@ISA` 来定义“is-a”关系，该数组列出了我们的对象从中继承的类。因为它是一个全局变量，`@ISA` 必须属于一个包；在这种情况下，它与它所描述的类属于同一个包。我们通过定义 `@Car::ISA` 来表示 `Car` is-a `Vehicle`：

```
package Car;

our @ISA = qw(Vehicle); # Car 是一种 Vehicle
```

当程序调用一个方法时，Perl 首先尝试在对象的包中找到该名称的方法。如果不存在这样的方法，Perl 会遍历 `@ISA`，直到找到匹配的类。如果找不到匹配的方法名，程序将以致命的运行时错误退出。

例如，以下是类 `Class` 的定义，它定义了 `get_vegetable` 方法：

```
package Class;

sub new
{
    # 获取类
    my $class = shift;

    # 创建 $self
    my $self = {};

    # 设置一个实例变量
    $self->{vegetable} = 'broccoli';

    # 将此哈希转换为对象
    bless $self, $class;
}

sub get_vegetable
{
    # 获取自身
    my $self = shift;

    # 返回蔬菜
    return $self->{vegetable};
}

1;
```

一个程序可以创建 `Class` 的一个实例并调用其 `get_vegetable` 方法，如下所示：

```
use Class;

my $variable = new Class;
print $variable->get_vegetable(), "\n";      # 打印 broccoli
```

顾名思义，以下 `SubClass` 继承自 `Class`——换句话说，`SubClass` is-a `Class`：

```
package SubClass;

our @ISA = qw(Class);      # 包 SubClass 中的全局 @ISA

use Class;                 # 导入我们继承的类

sub new                    # 定义一个构造函数
{
    # 获取类
    my $class = shift;

    # 定义自身
    my $self = {};

    # 给自己一个蔬菜
    $self->{vegetable} = 'fennel';

    # 对新实例进行 bless
    bless $self, $class;
}

1;
```

`SubClass` 定义了构造函数 `new`，但没有定义其他方法。在 `SubClass` 的实例上调用 `new` 以外的任何方法将被委托给 `Class`。Perl 知道 `SubClass` 继承自 `Class`，因为 `@SubClass::ISA` 被设置了。

考虑以下代码：

```
use SubClass;

my $variable = new SubClass;
print $variable->get_vegetable(), "\n";    # 打印 'fennel'
```

此代码打印 **fennel**，反映了不同的构造函数（但相同的 **get_vegetable** 方法）。

一个类及其子类可能理解相同的问题，但它们通常会提供不同的答案——就像父母和孩子都会说同一种语言，但经常以不同的方式回答同一个问题一样。

> **核心提示**
> Perl 支持方法继承，但不支持数据继承，而某些其他语言是支持数据继承的。在前面的例子中，`SubClass` 继承了 `get_vegetable` 方法，但没有继承 `vegetable` 实例变量本身的值。

如果一个子类定义了一个与其父类同名的方法，我们说它*重写*了该方法。只有当被调用的方法未由子类定义时，继承才会应用。如果子类确实定义了该方法，那么父类的方法将被完全忽略。



通过在 @ISA 中指定多个父类，一个对象可以从多个类继承。例如：

```
our @ISA = qw(Vehicle ConsumerGood);
```

当对象有多个父类时，Perl 按照它们被命名的顺序遍历 @ISA，使用“深度优先”搜索。只有当第一个类及其所有祖先类都没有提供指定的方法时，才会查找 @ISA 中的第二个类。

### 7.3.2 UNIVERSAL

每个对象自动继承自隐式的 **UNIVERSAL** 类。UNIVERSAL 定义了几个有用的方法，包括 **isa**，它在运行时返回对象的类型。例如：

```
print "Yes, it's a vehicle"
    if (UNIVERSAL::isa($object, "Vehicle"));
```

因为每个对象都继承自 UNIVERSAL，所以以下语法也是可接受的：

```
print "Yes, it's a vehicle"
    if $object->isa("Vehicle");
```

UNIVERSAL::isa 也适用于内置数据类型的引用，这些数据类型被视为类型 SCALAR、ARRAY 和 HASH 的对象。

内置的 **ref** 函数返回描述对象类型的字符串。例如：

```
my $object = new Foo;
my $ref = ref $object;

print "object is a '$ref'\n";    # Prints "query is a 'Foo'"
```

### 7.3.3 测试方法是否存在

通用方法 **can** 可以判断一个对象是否理解某个特定方法。如果方法存在，can 返回对该方法的引用；如果不存在，则返回 undef。例如：

```
use Class;
my $object = new Class;

# Is there a get_vegetable method for object?
$result = $object->can("get_veStyle=");

# If so, invoke it
if ($result)
{
    print "Calling get_vegetable...\n";

    # Dereference and invoke the method call
    &{$result};
}

# Otherwise, complain
else
{
    print "get_vegetable not defined.\n";
}
```

## 7.4 创建和使用对象

编写对象最重要的一部分发生在任何编码开始之前。在规划阶段，要考虑对象对外界的 Scratch the surface 界面应该是什么。需要哪些方法？在这个新对象中存储数据或从其中检索已有数据的最自然方式是什么？

实现可以随着时间的推移而改变，因为它隐藏在抽象层之下——但只要界面保持不变，使用对象的程序就永远不需要知道这些变化何时发生。通过仔细规划，对象的界面可以保持稳定，而其实现不断改进。

例如，考虑一个描述书籍的 **Book** 类。在实现这个类之前，想想这个类将包含哪些信息，以及将有哪些接口可供访问它。每个实例应该在其实例变量中保持什么状态？将使用什么方法来访问、修改和存储这些实例变量中的值？对象将如何被使用？然后是一些边缘情况：多卷系列中的每一卷应该单独考虑吗？精装本和平装本应该被视为同一对象还是不同对象？

这些问题应该在开始实现对象之前尽可能充分地完善。特别是，要确保界面尽可能完整。当界面保持稳定时，面向对象编程的效果最佳，而在设计完成之前这是不可能的。

### 7.4.1 实现 Book

Book 的完整定义对于本章来说太长了，所以我们必须保持相对简洁。不过，我们的想法是，Book 类可以用于各种应用，例如图书馆库存系统、在线书店或参考文献目录。正如实体书可以在许多场合使用一样，我们的 Book 对象的实例也可以在许多场合使用。

如果我们保持简单——错误地假设例如每本书只有一个作者，且其价格永远不会改变——Book 只需要几个实例变量：

- title
- author
- publisher
- isbn
- price_in_dollars
- pages

每个实例变量对应于外部用户可能想要检索、赋值或修改的信息。因此，对象必须为每个实例变量至少包含一个"getter"和"setter"方法。有多种编写这类方法的风格。我偏好的命名约定是为每个实例变量编写两个方法，一个以 `get_` 开头，另一个以 `set_` 开头。因此，设置 title 实例变量的方法将被称为 `set_title`，而检索 title 当前值的方法将被称为 `get_title`。

### 核心方法

> Perl 无法阻止程序违反对象的抽象屏障并直接操作其实例变量。防止这种行为的最佳防御是提供具有许多有用方法的丰富接口。对象的接口越好，使用它的程序员就越有可能利用可用的方法。

既然基本设计已经完成，我们就可以开始编写对象本身了。以下是 Book 定义的开头部分，包括构造函数 **new** 和两个方法 **get_title** 和 **set_title**：

```
package Book;

sub new
{
    # What class is this?
    my $class = shift;

    # Get some basic arguments
    my $epr_title = shift || "";
    my $author = shift || "";
    my $publisher = shift || "";
    my $isbn = shift || "";
    my $price_in_dollars = shift || 0;
    my $pages = shift || 0;

    # Title and author are required
    return undef unless ($title and $author);

    # Create the object hash
    my $self = {};

    # Name all of the instance variables, setting some
    $self->{title} = $title;
    $self->{author} = $author;
    $self->{publisher} = $publisher;
    $self->{isbn} = $isbn;
    $self->{price_in_dollars} = $price_in_dollars;
    $self->{pages} = $pages;

    # Create the object, and return it
    bless $self, $class;
}
```

```
sub get_title
{
    # Get myself
    my $self = shift;

    # Return the title
    return $self->{title};
}
```

```
sub set_title
{
    # Get myself
    my $self = shift;

    # Get the new title
    my $new_title = shift;

    # Title must contain at least one non-whitespace character
    return undef unless ($new_title =~ /\S/);

    # Set the title
    $self->{title} = $new_title;

    # Return $self to indicate success
    return $self;
}
```

```
1;
```

这段代码实现了 Book 的一个原始形式，只有三个方法。如果将其作为 Book.pm 保存在 @INC 中的某个位置，该对象就可以在程序中使用。

构造函数最多接受五个显式参数，以及隐式的第一个参数。使用 `||` 来测试每个参数是否为 FALSE（即空字符串或 0），我们可以在方法中分配默认值。但当然，并非所有参数都是可选的：例如，每个 Book 对象都必须有 title 和 author。如果缺少其中一个或两个，new 返回 undef。

**get_title** 是一个简单的"getter"方法示例，为实例变量提供外部接口。它不接受任何参数，并返回当前值。

"setter"方法 **set_title** 需要一个参数，该参数会被测试是否至少包含一个非空白字符。如果新标题为空，set_title 返回 undef。

以下程序创建一个 Book 实例并检索其标题两次。在两次调用 get_title 之间，程序使用 set_title 修改该实例变量。标题存储在实例变量中对调用者来说是无关紧要的——重要的是检索和修改书籍标题的界面已经明确定义：

```
#!/usr/bin/perl
# filename: demo-book-1.pl

use strict;
use warnings;
use Book;

# Create a book
my $book = new Book("Programming Perl", "Wall and Christiansen",al_
                "O'Reilly and Associates", "1-56592-149-6",
                39.95)
    or die "Fatal error when creating book";

# Print the title
my $title = $book->get_title;
print "Title is '$title'\n";

# Set the title to something new
$book->set_title("Camel Book")
    or die "Fatal error when setting title";

# Print the new title
my $new_title = $book->get_title;
print "Title is now '$new_title'\n";
```



# 7.4 创建与使用对象 211

### 7.4.2 使用 Book

简单的 Book 类可以从之前的示例中以多种方式进行扩展。例如，它可以用来模拟书架上的书籍：

```
#!/usr/bin/perl
# filename: bookshelf.pl

use strict;
use warnings;
use Book;

my @shelf = ();

# Add some books to the shelf
push @shelf, new Book("Philip and Alex's Guide to Web Publishing",
                     "Philip Greenspun", "Morgan-Kaufmann",
                     "1-55860-534-7", 44.95);

push @shelf,
    new Book("Structure and Interpretation of Computer Programs",
             "Abelson and Sussman", "MIT Press",
             "0-262-01153-0", 65);

push @shelf, new Book("Essentials of User Interface Design",
                     "Alan Cooper", "Prentice-Hall",
                     "1-56884-322-4", 29.99);

# Print the titles, sorted alphabetically
foreach my $book (sort {$a->get_title cmp $b->get_title} @shelf)
{
    print $book->get_title, "\n";
}
```

这个程序不仅展示了对象可以像任何其他数据一样存储在数组中，还展示了结果可以使用自定义排序例程进行排序。

如果该程序能为用户提供一种交互式的方法来输入书籍，而不是将所有信息硬编码在程序内部，那它将更加实用。或者，程序可以从制表符分隔的文件中读取书籍信息：

```
#!/usr/bin/perl
# filename: better-bookshelf.pl

use strict;
use warnings;
use Book;

my @shelf = ();

# Tab-delimited file containing book information
my $file = '/tmp/books';

open BOOKS, $file or die "Cannot read '$file': $! ";

while (<BOOKS>)
{
    # Remove a trailing newline
    chomp;

    # Get the book info
    my @book_info = split /\t/, $_;

    # Turn the book information into a new instance of Book
    my $new_book = new Book(@book_info);

    if (defined $new_book)
    {
        push @shelf, $new_book;
    }
    else
    {
        print STDERR "Warning: Error on line $. of '$file'.\n";
    }
}

close BOOKS;
```

```
# Print the titles, sorted alphabetically
foreach my $book (sort {$a->get_title cmp $b->get_title} @shelf)
{
    print $book Edmond->get_title, "\n";
}
```

这个程序读取 `/tmp/books` 中的信息，将每一行转换成一个 `Book` 的新实例，并将其添加到 `@shelf` 中。如果某一行缺少书名或作者姓名，程序会打印一条警告，并使用内置变量 `$.` 来指示发生错误的行号。

例如，这里是 `/tmp/books` 文件的一个示例版本，为了适应页面宽度，格式稍作调整。描述书籍的两行被一个空行分隔，程序无法解析这个空行：

Philip and Alex's Guide to Web Publishing    Philip Greenspun
Morgan-Kaufmann 1-55860-534-7    44.95

Essentials of User Interface Design    Alan Cooper
Prentice-Hall    1-56884-322-4    29.99

根据此输入，改进后的书籍列表程序将产生以下输出：

```
Warning: Error on line 2 of /tmp/books.
Essentials of User Interface Design
Philip and Alex's Guide to Web Publishing
```

### 7.4.3 Book 的子类化

一旦创建，Book 也可以被子类化以创建更具体的对象。因为教科书是一种书，所以 `Textbook` 类可以继承自 `Book`，并添加相应的方法。例如：

```
package Textbook;

use Book;

# Inherit from Book
our @ISA = qw(Book);

# Constructor for Textbook
sub new
{
    # What class is this?
    my $class = shift;

    # Get some basic arguments
    my $title = shift || "";
    my $author = shift || "";
    my $publisher = shift || "";
    my $isbn = shift || "";
    my $price_in_dollars = shift || 0;
    my $pages = shift || 0;
    my $course = shift || "";

    # Title and author are required
    return undef unless ($title and $author);

    # Create the object hash
    my $self = {};

    # Name all of the instance variables, setting some
    $self->{title} = $title;
    $self->{author} = $author;
    $self->{publisher} = $publisher;
    $self->{isbn} = $isbn;
    $self->{price_in_dollars} = $price_in_dollars;
    $self->{pages} = $pages;
    $self->{course} = $course;

    # Create the object, and return it
    bless $self, $class;
}

sub get_course
{
    # Get myself
    my $self = shift;

    # Return the course
    return $self->{course};
}

sub set_course
{
    # Get myself
    my $self = shift;

    # Get the new course
    my $new_course = shift;

    # Course must contain at least one non-whitespace character
    return undef unless ($new_course =~ /\S/);

    # Set the course
    $self->{course} = $new_course;

    # Return $self to indicate success
    return $self;
}

1;
```

这个 `TextBook` 类定义了自己的实例变量，因为 Perl 不支持数据继承。然而，它不需要重新定义 `set_title` 和 `get_title`，因为这些方法与其父类中定义的方法并无不同。相比之下，`TextBook` 确实需要 `get_course` 和 `set_course` 方法，因为这些方法适用于 `Book` 中不存在的实例变量。

由于 `TextBook` 的每个实例也是一个 `Book` 的实例，这两种类型的对象可以在大学图书馆管理程序中互换使用。然而，一个处理大学课程分配的程序则必须使用 `TextBook`，它提供了 `Book` 中没有的功能。`TextBook` 的每个实例都是一种 `Book`，但并非每个 `Book` 都是一种 `TextBook`。

正如之前将 `Book` 的多个实例放入 `@shelf` 一样，也可以创建一个 `Shelf` 类来表示一个书架。这样的对象需要一个名为 `shelf` 的实例变量，该变量包含一个指向 `Book` 实例数组的引用：

```
# Constructor for Shelf
sub new
{
    # What class is this?
    my $class = shift;

    # Get the initial books, or the empty list
    my @books = @_;

    # Create the object hash
    my $self = {};

    # Create an instance variable representing the shelf
    $self->{books} = \@books;

    # Create the object, and return it
    bless $self, $class;
}
```

这展示了第 7.3 节中描述的 **has-a** 关系。一个 Shelf **has-a** Book。然而，说 Shelf **is-a** Book 是不正确的。Shelf 类被称为容器类，因为它用于提供对其他对象的便捷访问。通过定义适当的方法，例如 `get_titles`、`add_book` 和 `get_by_publisher`，`Shelf` 很快就变得比简单的数组更有用。

由于它们将代码和数据整齐地封装在可重用的包中，对象使得尝试这类想法变得容易。一个对象可以在多个不同的程序中使用，就像一个子例程可以在同一程序的多个地方使用一样。

## 7.5 总结

在本章中，我们探讨了 Perl 的面向对象能力。如我们所见，这些能力直接源于包和引用的巧妙组合——但这种技巧运行良好，并为我们提供了极大的灵活性。具体来说，我们探讨了以下内容：

-   Perl 中对象是什么（以及不是什么），
-   如何使用对象，
-   编写和调用方法，
-   使用实例变量，
-   继承和 @ISA，以及
-   设计可维护的对象。

# TYING（关联）

## 本章主题

-   关联变量
-   关联标量
-   关联哈希
-   DBM 文件
-   关联数组

## 第 8 章

到目前为止，本书探讨了两种类型的抽象：过程式和面向对象。在过程式世界中，子程序是黑盒子，在既定接口内对我们的数据执行任务。在面向对象的世界中，数据及其相关方法作为一个单一单元。

Perl 提供了第三种类型的抽象，称为 *关联*。任何标量、数组或哈希都可以关联到一个 Perl 对象。关联变量保留与其他标量、数组和哈希相同的接口。然而，它的实现是由一个 Perl 对象控制的。因此，关联变量使得透明地与关系数据库和磁盘上的文件进行交互成为可能，同时也允许修改 Perl 内置数据类型的行为。

在本章中，我们将探讨将哈希关联到 DBM 文件的经典例子。但我们也考虑了其他可能性，包括创建一个使 Perl 数组表现得像循环缓冲区的对象。



## 8.1 Tying

长期以来，Perl 使得将哈希与一个磁盘上的 DBM 文件关联成为可能。（DBM 文件在文件系统上存储数据的方式类似于哈希在内存中存储数据。）当哈希与 DBM 文件关联后，对哈希的修改会自动反映在 DBM 文件中，反之亦然。

现代版本的 Perl 更进一步，允许我们将任意标量、数组或哈希与一个类关联。这使我们能够将哈希与 DBM 文件关联，也意味着我们可以将哈希连接到关系数据库，或者创建"魔法"变量，当它们的值被设置或检索时触发事件。

### 8.1.1 tie 和 untie

我们使用内置的 tie 函数将变量与类关联。这种关联会持续直到程序退出，或者我们对变量调用 untie。

考虑 IO::Dir，它是 Perl 发行版中的一个对象，将哈希连接到目录。我们可以通过如下方式调用 tie，将 %dir 哈希连接到 /home/reuven 目录：

```perl
tie %dir, IO::Dir, "/home/reuven";
```

一旦 tie 生效，修改 %dir 就会改变目录的内容，反之亦然。

在前面的例子中，tie 接受了三个参数：要绑定变量的名称、要与变量关联的类名，以及绑定目录的名称。其中，前两个在使用 tie 时总是必需的。类可能还需要额外的参数。

一旦变量被绑定，每次检索或修改其值都会导致一次幕后的方法调用。实际上，第一次隐式调用发生在我们首次调用 tie 时：Perl 会自动在对象类内部调用一个构造函数式的方法。调用哪个伪构造函数取决于我们要绑定的变量类型；Perl 自动决定是调用 TIESCALAR、TIEARRAY 还是 TIEHASH。（还有一个 TIEHANDLE 函数，但我们在本章不讨论绑定的文件句柄。有关绑定的完整讨论，包括绑定文件句柄的描述，请参见 perldoc perltie。）

## 8.2 绑定标量

对于标量变量，你实际上只能做两件事：给它赋值或检索现有值。因此，实现绑定标量行为的类只需要定义两个方法，名为 FETCH 和 STORE。正如你可能猜到的，当有人尝试读取绑定标量的值时，FETCH 被调用；当我们给它赋新值时，STORE 被调用。当标量最终被销毁时——因为它超出作用域或程序结束——DESTROY 方法被调用，给我们一个清理的机会。（这个 DESTROY 方法与第 7.2.4 节中描述的没有区别。）

下面是 Squealer，一个期望被绑定到标量的对象。每次程序检索或修改标量的值时，都会向 STDERR 写入一条消息：

```perl
package Squealer;

sub new
{
    # 获取类
    my $class = shift;

    # 创建对象
    my $self = {};

    # 设置实例变量
    $self->{value} = 0;

    # 将我 bless 到一个类中
    bless $self, $class;
}

sub TIESCALAR
{
    # 获取类，就像 "new" 一样
    my $class = shift;

    # 通过调用构造函数创建 $self
    my $self = $class->new;

    # 报告当前活动
    print STDERR "Activating Squealer tie\n";

    # 返回对象
    return $self;
}

sub FETCH
{
    # 获取自己
    my $self = shift;

    # 获取当前值
    my $value = $self->{value};

    # 报告当前活动
    print STDERR "Retrieving Squealer value\n";

    # 返回值
    return $value;
}

sub STORE
{
    # 获取自己
    my $self = shift;

    # 获取新值
    my $new_value = shift;

    # 报告当前活动
    print STDERR "Storing Squealer value\n";

    # 按需设置值
    $self->{value} = $new_value;

    # 返回自己
    return $self;
}

sub DESTROY
{
    print STDERR "Squealer is going away!\n";
}

1;
```

Squealer 定义了一个构造函数，通常称为 new。然而，new 永远不会被直接调用。相反，它会被 TIESCALAR 调用，而 TIESCALAR 本身又被 tie 调用。

下面是使用 Squealer 的例子：

```perl
#!/usr/bin/perl
# filename: squealer.pl

use strict;
use warnings;
use Squealer;

my $variable;
my $status;

tie $variable, "Squealer";

# 存储一个简单的值
$variable = 5;

# 检索，打印 "5"
print $variable, "\n";

# 检索并存储
$variable += 100;

# 检索，打印 "105"
print $variable, "\n";

untie $variable;
```

除了最初对 tie 的调用和最终对 untie 的调用外，这个程序看起来就像是在访问一个简单的标量。这正是关键所在：看起来我们在使用标量，但在这一切之下，我们做的是许多其他事情。我们创建了一个魔法变量，执行一个操作可以触发许多其他操作。

squealer.pl 产生以下输出：

```
Activating Squealer tie
Storing Squealer value
Retrieving Squealer value
5
Retrieving Squealer value
Storing Squealer value
Retrieving Squealer value
105
Squealer is going away!
```

### 8.2.1 绑定标量的另一个例子：RandomNumber

接下来我们看 RandomNumber，另一个绑定标量的例子。每次检索绑定到 RandomNumber 的标量时，都会返回一个新的随机数。RandomNumber 的构造函数需要两个参数，分别表示应返回的最大随机数和允许的小数位数。

下面是类定义：

```perl
package RandomNumber;

# 构造函数
sub new
{
    # 获取类
    my $class = shift;

    # 获取最大数和小数位数
    my $max = shift;
    my $decimals = shift || 0;

    # 确保 $max 为正数
    return undef unless ($max > 0);

    # 确保 $decimals 是整数
    return undef unless ($decimals == int $decimals);

    # 确保 $decimals 非负
    return undef unless ($decimals >= 0);

    # 创建对象
    my $self = {};

    # 设置实例变量
    $self->{max} = $max;
    $self->{decimals} = $decimals;

    # 返回被 bless 的对象
    bless $self, $class;
}

sub TIESCALAR
{
    # 获取类
    my $class = shift;

    # 最大数是多少？
    my $max = shift;

    # 我们允许多少位小数？
    my $decimals = shift;

    # 创建对象
    my $self = $class->new($max, $decimals);

    return $self;
}

sub FETCH
{
    # 获取自己
    my $self = shift;

    # 获取小数位数
    my $decimals = $self->{decimals};

    # 创建 sprintf 字符串
    my $sprintf = "%.$decimals" . "f";

    # 返回限制小数位数的随机数
    return sprintf($sprintf, rand $self->{max});
}

sub STORE
{
    # 获取自己
    my $self = shift;

    # 发出警告
    warn "Illegal attempt to assign to RandomNumber.\n";

    # 返回 undef，以防万一
    return undef;
}

1;
```

RandomNumber 演示了如何使用实例变量将状态与绑定变量关联。max 和 decimals 实例变量随每个 RandomNumber 实例携带，但对用户不可见。

此外，STORE 阻止用户在绑定变量中存储值。不难想象如何编写一个 Constant 类来利用 tie，在 Perl 中创建真正的常量。

下面是一个使用 RandomNumber 的短程序。它创建一个随机数生成器，返回 0 到 1000 之间的值，并带有一位小数。每次检索新值时，都会返回一个不同的随机数。

```perl
#!/usr/bin/perl
# filename: random.pl

use strict;
use warnings;
use RandomNumber;

# 使 $rand 成为一个随机数生成器
my $rand;
tie $rand, "RandomNumber", 1000, 1;

# 确保 $rand 已定义
die "Problem creating $rand"
    unless (defined $rand);

# 检索 50 个值
foreach my $index (1 .. 50)
{
    print "$index: $rand\n";
}

# 尝试赋值
$rand = 50.3;

# 再检索 10 个值
foreach my $index (1 .. 10)
{
    print "$index: $rand\n";
}
```

## 8.3 绑定哈希

绑定哈希类似于绑定标量，只是额外的复杂性意味着我们需要更多的方法：

- **TIEHASH** 是哈希首次绑定时调用的构造函数。这与 `TIESCALAR` 类似，调用构造函数，或本身返回一个新实例。
- **FETCH** 接收一个参数，即键。它通常返回与该键关联的值。
- **STORE** 接收两个参数，一个键及其关联的值。
- **EXISTS** 接收一个参数，即键。像 `exists` 一样，它应该返回 `TRUE` 或 `FALSE` 值，指示该键是否已定义。



 DELETE 接收一个参数，即要删除元素的键（类似于 delete）。

CLEAR 在应删除整个数据结构时调用。

FIRSTKEY 返回哈希中第一个键的键值对。运行 keys 或 each 时调用此方法。尽管它的名字是 FIRSTKEY，但它返回的是键值对，而不仅仅是键。

NEXTKEY keys 和 each 调用时，先调用一次 FIRSTKEY，然后重复调用 NEXTKEY，直到后者返回 undef（或空列表，取决于上下文）。尽管它的名字是 FIRSTKEY，但它返回的是键值对，而不仅仅是键。

DESTROY 在绑定的变量被销毁或超出作用域时调用。

下面是 Squealer 的哈希版本，名为 HashSquealer，它清楚地展示了各种方法在何时被调用：

```
package HashSquealer;

sub TIEHASH
{
    # Get the class, just like with "new"
    my $class = shift;

    # Create $self directly
    my $self = {};

    # Report on current activities
    print STDERR "\Activating HashSquealer tie\n";

    # Return the object
    bless $self, $class;
}

sub FETCH
{
    # Get myself and the key
    my $self = shift;
    my $key = shift;

    # Get the current value for that key
    my $value = $self->{$key};

    # Report on current activities
    print STDERR "\tGetting '$key' => '$value' (HashSquealer)\n";

    # Return value
    return $value;
}
```

```
sub STORE
{
    # Get myself, the key, and the value
    my $self = shift;
    my $key = shift;
    my $new_value = shift;

    # Report on current activities
    print STDERR "\tStoring '$key' => '$new_value' (HashSquealer)\n";

    # Set the value as necessary
    $self->{$key} = $new_value;

    # Return myself
    return $self;
}
```

```
sub EXISTS
{
    # Get myself and the key
    my $self = shift;
    my $key = shift;

    # Does that key exist?
    my $exists = exists $self->{$key};

    # Report on current activities
    print STDERR "\tChecking existence of $key in HashSquealer\n";

    # Return the value
    return $exists;
}
```

```
sub DELETE
{
    # Get myself and the key
    my $self = shift;
    my $key = shift;

    # Delete the key
    delete $self->{$key};

    # Report on current activities
    print STDERR "\tDeleted '$key' in HashSquealer\n";

    # Return ourself
    return $self;
}
```

```
sub CLEAR
{
    # Get myself
    my $self = shift;

    # Delete everything from $self!
    %$self = ();

    # Report on current activities
    print STDERR "\tCleared contents of HashSquealer\n";

    # Return the object
    return $self;
}
```

```
sub FIRSTKEY
{
    # Get myself
    my $self = shift;

    # Report on current activities
    print STDERR "\tRunning FIRSTKEY in HashSquealer\n";

    # Get the keys for %self, and reset the "each" counter
    my @keys = sort keys %$self;

    # Return "each" of %$self
    return each %$self;
}
```

## 8.3 绑定哈希

```
sub NEXTKEY
{
    # Get myself
    my $self = shift;

    # Report on current activities
    print STDERR "\tRunning NEXTKEY in HashSquealer\n";

    # Return "each" of %$self
    return each %$self;
}

sub DESTROY
{
    print STDERR "\tHashSquealer is going away!\n";
}

1;
```

HashSquealer 输出的信息被发送到 STDERR，并在前面加上一个制表符。这使得区分调用程序输出的内容和 HashSquealer 输出的内容变得更加容易。

注意，HashSquealer 没有 new 构造器。相反，这项工作由 TIEHASH 完成。正如第 7.2.1 节所述，将构造器命名为 new 是一种惯例——但并不要求只能有一个构造器，或者它必须命名为 new。

以下名为 hashsquealer.pl 的程序演示了对哈希执行各种操作时，HashSquealer 中的哪些方法会被调用：

```
#!/usr/bin/perl
# filename: hashsquealer.pl

use strict;
use warnings;
use HashSquealer amo>; lionato Io

# Make one assignment
print "Make one assignment\n";
$hash{q} = 2000;

# Clear the whole thing
print "Clear the whole thing\n";
%hash = ();

# Add several key-value pairs
print "Make three assignments\n";
$hash{a} = 1;
$hash{b} = 2;
$hash{c} = 3;

# Test exists
print "Check for key 'a'\n";
if (exists $hash{a})
{
    print "Hash 'a' exists.\n";
}
else
{
    print "Hash 'a' does not exist.\n";
}

print "Check for key 'z'\n";
if (exists $hash{z})
{
    print "Hash 'z' exists.\n";
}
else
{
    print "Hash 'z' does not exist.\n";
}
```

```
# Test each
print "Using each in while loop\n";
while (my ($key, $value) = each %hash)
{
    print "each test: key = '$key', value = '$value'\n";
}

# Delete a key
print "Deleting key 'a'\n";
delete $hash{a};

# Test each keys
print "Using keys in foreach\n";
foreach my $key (sort keys %hash)
{
    print "keys test: key = '$key', value = $hash{$key}\n";
}
```

即使是对 tie 不感兴趣的程序员，也应该查看 hashsquealer.pl 的输出。它展示了一些可能不那么显而易见的 Perl 特性，例如 sort keys %hash 在循环体执行之前就会返回一个键列表给 foreach。

如果程序只需要覆盖与绑定哈希相关的一两个函数，可以对 Tie::Hash 进行子类化，它随 Perl 发行版一起提供。Tie::Hash 本身并不做什么有趣的事情。然而，它确保了所有与 tie 相关的方法都已定义，避免了潜在的死机运行时错误。

### 8.3.1 DBM 文件

DBM 文件是 tie 的最初灵感来源，它是一种在磁盘上存储键值对的高效机制。由于它们与哈希的相似性，Perl 长期以来一直提供哈希与 DBM 文件之间的映射。

> **CORE 注意**
>
> DBM 有许多版本，每个版本都有自己的特点、优点和缺点。Perl 附带了许多处理这些版本的类——NDBM_File、DB_File、GDBM_File、SDBM_File 和 ODBM_File。选择哪一个取决于你选择的 DBM 实现。

例如，Sendmail 程序在我的计算机上将邮件别名存储在一个名为 `/etc/aliases.db` 的 Berkeley DB 文件中。以下程序将该文件或任何其他 Berkeley DB 文件的内容打印到屏幕上：

```
#!/usr/bin/perl
# filename: print-db-file.pl

use strict;
use warnings;
use DB_File;

# Get our filename argument
my $file = $ARGV[0] or die "No argument!";

# Tie %data to the DB_File, or die trying
my %data = ();
tie %data, "DB_File", $file, O_RDONLY
    or die "Error tying %data: $! ";

# Print each of the key-value pairs
foreach my $key (sort keys %data)
{
    print "$key => $data{$key}\n";
}
```

这个程序可以打印任何 Berkeley DB 文件，前提是程序有读取它的权限。它只向 tie 传递两个参数：$file（包含文件名）和 O_RDONLY，表示文件将仅以只读方式打开。其他可能的访问模式有 O_RDWR（读写访问）和 O_WRONLY（只写访问）。

Perl 的哈希与 DBM 文件之间的一个区别是，后者只能存储纯标量。这使得在哈希中存储引用和复杂数据结构变得困难或不可能。解决方案是使用 MLDBM，这是一个为此目的设计的类，包含在 Perl 发行版中。MLDBM 需要 Data::Dumper（参见第 6.4.4 节）才能正常工作。

下面是 `print-db-file.pl` 的重写版本，使用 MLDBM。它执行相同的功能，但可以读取复杂值以及简单值：

```
#!/usr/bin/perl
# filename: mldbm-print-db-file.pl

use strict;
use warnings;
use Fcntl;

# Indicate which underlying mechanism to use
use MLDBM qw(DB_File);

# Get our filename argument
my $file = $ARGV[0] or die "No argument!";

# Open the DBM file
my %data;
tie %data, "MLDBM", $file, O_RDONLY
    or die "Error tying %data: $! ";

# Print each of the key-value pairs
foreach my $key (sort keys %data)
{
    print "$key => $data{$key}\n";
}
```

mldbm-print-db-file.pl 与其前身的不同之处只有少数几个方面。首先，它使用 Fcntl 模块，该模块将 O_RDONLY 和其他符号导出到当前包中。此外，use MLDBM 语句必须后跟要使用的 DBM 类列表。在这个特定的例子中，由于文件使用 DB_File，该类在 use 语句中被命名。

以下是一个类似的程序，它修改 DBM 文件（如果不存在则创建一个）。注意它如何存储引用和非标量：

```
#!/usr/bin/perl
# filename: store-mldbm.pl

use strict;
use warnings;
use Fcntl;
```



 ```
# Indicate which underlying mechanism to use
use MLDBM qw(DB_File);

# Get our filename argument
my $file = $ARGV[0] or die "No argument!";

# Open the DBM file
my %data;
tie %data, "MLDBM", $file, O_RDWR|O_CREAT
    or die "Error tying %data: $! ";

# Create some variables
my $scalar = 100;
my @array = qw(a b c d e);
my %hash = ("z" => 26, "y" => 25, "x" => 24);

# Store references to these variables
$data{scalar} = \$scalar;
$data{array} = \@array;
$data{hash} = \%hash;

# Untie %data, which will store it
untie %data;
```

上述程序存储的数据可以通过以下程序读取：

```
#!/usr/bin/perl
# filename: read-mldb.pl

use strict;
use warnings;
use Fcntl;

# Indicate which underlying mechanism to use
use MLDBM qw(DB_File);

# Get our filename argument
my $file = $ARGV[0] or die "No argument!";
```

```
# Open the DBM file
my %data;
tie "%data", "MLDBM", $file, O_RDONLY
    or die "Error tying %data: $! ";

# Print each of the key-value pairs
foreach my $key (sort keys %data)
{
    print "$key => $data{$key}\n";
}
```

运行上述程序时，输出结果如下：

```
array => ARRAY(0x823add8)
hash => HASH(0x82383dc)
scalar => SCALAR(0x8233280)
```

打印的表示形式表明数据已正确存储，但难以检索和打印数据。使用`UNIVERSAL::isa`可以使其更简便：

```
#!/usr/bin/perl
# filename: read-mldbm.pl

use strict;
use warnings;
use Fcntl;

# Indicate which underlying mechanism to use
use MLDBM qw(DB_File);

# Get our filename argument
my $file = $ARGV[0] or die "No argument!";

# Open the DBM file
my %data;
tie "%data", "MLDBM", $file, O_RDONLY
    or die "Error tying %data: $! ";
```

```
# Print each of the key-value pairs with an appropriate method
foreach my $key (sort keys %data)
{
    # Get the data
    my $ref = $data{$key};

    # Handle scalars
    if (UNIVERSAL::isa($ref, "SCALAR"))
    {
        print "$key -> $$ref\n";
    }

    # Handle arrays
    elsif (UNIVERSAL::isa($ref, "ARRAY"))
    {
        my @array = @$ref;
        print "$key -> @array\n";
    }

    # Handle hashes
    elsif (UNIVERSAL::isa($ref, "HASH"))
    {
        my %hash = %$ref;
        print "$key ->\n";

        foreach my $subkey (sort keys %hash)
        {
            print "\t$subkey -> $hash{$subkey}\n";
        }
    }
    else
    {
        print "Error!\n";
    }
}
```

## 8.4 绑定数组

数组可以像标量和哈希一样绑定到对象。提供绑定 jars 的类必须定义 **TIEARRAY** 构造函数以及 **FETCH** 和 **STORE** 方法，这些方法与其标量和哈希对应方法类似。数组绑定所特有的是 **FETCHSIZE** 和 **STORESIZE** 方法，它们分别返回已存储元素的数量和可用存储槽位的数量。**FETCHSIZE** 对应于特殊的 `$#` 语法，返回数组中编号最高的元素。**STORESIZE** 返回为数组定义的槽位数量，即数组置于标量上下文中时返回的值。最后，该类可以包含可选的 **DESTROY** 方法，在变量解绑时调用。

许多其他方法处理特殊情况——**POP**、**PUSH**、**SHIFT**、**UNSHIFT**、**SPLICE** 和 **EXTEND**。为了避免实现这些功能，类可以继承自 **Tie::Array**。这个类与 **Tie::Hash** 类似，实现了与数据类型相关的基本功能。任何未被子类覆盖的方法都按标准方式处理。

考虑一个 **CircularBuffer** 类，它将数组转换为任意大小的循环缓冲区。循环缓冲区的运作方式有点像时钟，到达末尾时会回绕到开头。大小为 5 的循环缓冲区只能容纳五个元素。第六个元素会覆盖原先位置 0 中的内容，第七个覆盖原先位置 1 中的内容，依此类推。

绑定到 **CircularBuffer** 的数组与普通数组类似，只是在赋值时有区别。**STORE** 方法忽略新数据应存储的索引，而是将其放在下一个可用元素中。实例变量处理幕后的一些管理工作，跟踪上次放置元素的索引，并确保缓冲区不超过其定义的边界。以下是 **CircularBuffer** 的一种可能实现：

```
package CircularBuffer;

use Tie::Array;
use vars qw(@ISA);

@ISA = qw(Tie::Array);
```

```
sub TIEARRAY
{
    # Get the class name
    my $class = shift;

    # Get the size from the user
    my $size = shift;

    # Buffer must be an integer and positive
    return undef unless ($size == int $size);
    return undef unless ($size > 0);

    # Create an empty hash
    my $self = {};

    # Set the size
    $self->{size} = $size;

    # Set the current pointer
    $self->{pointer} = 0;

    # Set the current contents
    my @contents = ();
    $self->{contents} = \@contents;

锂离子电池 the new object, and return it
    bless $self, $class;
}
```

```
sub FETCHSIZE
{
    # Get myself
    my $self = shift;

    # Return the size of the circular buffer
    return $self->{size};
}
```

```
sub STORESIZE
{
    # Get myself
    my $self = shift;
```

```
# Return the size of the circular buffer
return $self->{size};
}
```

```
sub STORE
{
    # Get myself
    my $self = shift;

    # Get index, which we will ignore
    my $ignored_index = shift;

    # Get the new value
    my $new_value = shift;

    # Get the current pointer
    my $pointer = $self->{pointer};

    # Now set the new value
    $self->{contents}->[$pointer] = $new_value;

    # Update the pointer
    $self->{pointer}++;

    # Make the pointer circular
    $self->{pointer} = 0 if ($self->{pointer} == $self->{size});

    # Return the index of the updated item
    return $pointer;
}
```

```
sub FETCH
{
    # Get myself
    my $self = shift;

    # Get the index
    my $index = shift;

    # Make sure that $index is an integer
    return undef unless ($index == int $index);

    # Make sure that $index is positive and less than size
    return undef if ($index < 0);
    return undef if ($index 大约 $self->{size});
```

```
# Return the item at $index
return $self->{contents}->[$index];
}

1;
```

以下是数组绑定到 **CircularBuffer** 时运作方式的简单演示：

```
#!/usr/bin/perl
# filename: use-circular-buffer.pl

use strict;
use warnings;
use CircularBuffer;

# Create a five-element circular buffer
my @array;
tie @array, "CircularBuffer", 5;

# Add items with push
foreach my $number (1 .. 10)
{
    push @array, $number;
}

# Print some statistics
print "@array\n";
print "highest index is $#array\n";

# Add several elements -- notice how the
# index is ignored completely
$array[0] = 100;
$array[0] = 200;
$array[0] = 300;

# Print some more statistics
print "@array\n";
print "highest index is $#array\n";
```

## 8.5 结论

绑定使我们能够假装对象是 Perl 内置类型。我们不再直接对对象调用方法，而是像使用标量、数组或哈希一样使用它。这些方法在幕后自动调用。本章描述了以下内容：

- 绑定变量是什么，以及如何使用它们
- 内置的 **tie** 函数如何将变量连接到对象类
- 如何绑定标量
- 如何绑定哈希
- 如何将哈希绑定到 DBM 文件，包括多级 DBM 文件
- 如何绑定数组

# 文件操作

## 本章主题

- 遍历文件
- 随机文件访问
- 文件句柄
- IO::File
- Globbing
- 权限
- suid 和 sgid
- 一元测试运算符
- stat
- 锁定
- 目录
- 重命名和删除文件
- 链接

## 第9章

Perl 使得磁盘文件的处理变得自然且便捷。你可以逐行读取文件，或者一次性读取。你可以读写各种格式的文本，从制表符分隔格式到 XML。你甚至可以处理二进制文件。

在本章中，我们探讨从 Perl 程序中处理文件的多种方式。在复习 `<>` 运算符之后，我们将查看权限、所有权和锁定。我们还将研究目录，它们与文件类似，但有自身的特点。

现代版本的 Perl 提供了对象类（`IO::File` 和 `IO::Dir`）来替代旧的文件句柄和目录句柄数据类型。我们将研究这些类，演示如何在程序中使用它们来替代许多独立的函数。

到本章结束时，你应该对如何从 Perl 中处理底层文件系统，以及如何将其整合到你的程序中有很好的理解。
```



## 处理文件

## 9.1 基本文件访问

如我们在第 3.10 节所见，以下代码创建了文件句柄 FILE，使我们能够读取赋值给 `$file` 的文件名。我们可以使用以下方式遍历并显示 `$file` 的每一行：

```
open FILE, $file or die "Cannot read '$file': $!";
print while (<FILE>);
close FILE;
```

### 9.1.1 <>

`<>` 操作符通常与文件句柄（或指向文件句柄的标量引用，详见第 9.3.6 节）一起使用。在标量上下文中，每次调用 `<>` 会从文件句柄中检索一行内容，其中行尾字符由 `$/`（参见第 9.1.2 节）决定。当 `<>` 到达文件末尾时，它返回 FALSE。因此，我们可以使用以下方式遍历 FILE 的各行：

```
while (<FILE>)
{
    print $_;
}
```

在列表上下文中，`<>` 返回文件句柄中未读行的列表，每个列表元素对应一行：

```
@lines = <>;
```

我们可以利用这一点对文件的每一行进行操作：

```
@alphabetized_lines = sort <>;
```

我们可以将文件内容放入标量变量中：

```
my $contents = join '', <>;    # 空字符串作为连接字符
```

### 9.1.2 $/

内置变量 `$/` 定义了行尾标记，也称为记录分隔符。默认情况下，`$/` 被设置为 ASCII 10（换行符，即 CONTROL-J）。在标量上下文中，`<>` 返回从当前位置到下一个 `$/` 出现（或文件末尾，如果先到达的话）之间的所有内容，包括 `$/`。

因此，更改 `$/` 会改变 Perl 读取行的方式。例如，假设输入文件 `/tmp/test-input` 包含：

```
This is yet another of my many tricks to
demonstrate that Perl is versatile. Viva
le Perl!
```

现在考虑以下读取 `/tmp/test-input` 的代码：

```
#!/usr/bin/perl

use strict;
use warnings;

my $filename = "/tmp/test-input";
open FILE, $filename or die "Cannot read $filename: $!";
$/ = "a";                 # 行以 "a" 结尾，而不是 control-J
while (<FILE>)
{
    print "=>$<=";
}
```

在我的计算机上，输出为：

```
=>This is a<= =>nother of my ma<= =>ny tricks to demonstra<= =>te tha<= =>t Perl is versa<= =>tile. Viva<= => le Perl! <=
```

请注意，换行符被当作任何其他字符一样处理，`a` 标记每行的结束。`chomp` 将删除尾随的 `a`，而不是换行符。

将 `$/` 设置为空字符串 (`""`) 会强制 `<>` 以*段落模式*运行。`<>` 的每次迭代将检索所有字符，直到并包括任何空白行（空白行是指仅由一个换行符组成的行）。段落模式将多个空白行视为单个空白行。

> **核心说明**

段落模式与将 `$/` 设置为 `\n\n` 不同。前者会压缩多个空白行。相反，将 `$/` 设置为 `\n\n` 告诉 Perl 正好查找两个换行符。

要一次性“读取”整个文件的内容，请取消定义 `$/`：

```
undef $/;              # 消除记录分隔符
$contents = <FILE>; # 现在 $contents 包含整个文件
```

> **核心说明**

Unix 系统使用 ASCII 10 分隔行。相比之下，Macintosh OS 使用 ASCII 13 分隔行，这被称为回车符（或 CONTROL-M）。读取可能在其他操作系统上生成的文件时请小心！有关 `$/`、换行符和可移植 Perl 编程的重要提示，请参阅 `perldoc perlport`。

## 9.2 随机文件访问

有时，我们的程序需要在文件中前后移动。Perl 提供了几个函数，赋予我们随机访问的能力。

### 9.2.1 seek

内置的 `seek` 函数提供随机访问，需要三个参数：文件句柄、偏移量（以字节计数）和偏移量的基准。因此，我们可以从当前位置（称为 SEEK_CUR）向前移动五个字节，或从文件末尾（称为 SEEK_END）向后移动 1000 个字节，甚至从文件开头（称为 SEEK_SET）向前移动 15000 个字节。（您可以从 IO::Seekable 导入各种 SEEK 符号。）`seek` 返回 TRUE 或 FALSE 以指示其是否成功执行。

以下代码演示了如何使用 `seek` 在文件中移动：

```
#!/usr/bin/perl

use strict;
use warnings;

# 导入这些符号
use IO::Seekable qw(SEEK_SET SEEK_CUR SEEK_END);

# 以随机访问模式打开我们的文件
my $filename = "/tmp/foo";
open FILE, "$filename" or die "Cannot read '$filename'\n";

my $successful;

# 移动到开头
$successful = seek FILE, 0, SEEK_SET;
die "Cannot seek: $!" unless $successful;

# 移动到末尾前 15 个字符处
$successful = seek FILE, -15, SEEK_END;
die "Cannot seek: $!" unless $successful;

# 向前移动五个字符
$successful = seek FILE, 5, SEEK_CUR;
die "Cannot seek: $!" unless $successful;

close FILE;
```

前面的程序演示了 `seek` 在只读文件中的使用。要以读写方式打开文件，请在 `<` 前加上 `+` 符号。例如：

```
open(FILE, "+<$filename");
```

> **核心警告**

虽然 `+>` 打开文件进行读写，但它首先会删除文件的现有内容。

```
my $current_position = tell FILE;
```

### 9.2.2 truncate

内置的 `truncate` 函数将文件缩小到请求的字符数。例如，以下代码删除了文件的内容：

```
truncate FILE, 0;
```

> **核心说明**

与 `print` 不同，`truncate` 在其文件句柄参数后需要一个逗号。

以下代码从 FILE 中删除了第 50 个字符之后的所有内容：

```
truncate FILE, 50;
```

> **核心说明**

某些操作系统不支持 `truncate`。在此类系统上，`truncate` 会导致致命的运行时错误。

`truncate` 使得在读取文件内容后从头重写文件变得容易。此程序将 `/tmp/foo` 的行按字母顺序排列：

```
#!/usr/bin/perl
# filename: alphabetize-foo.pl

use strict;
use warnings;

# 我们想要按字母顺序排列哪个文件？
my $filename = "/tmp/foo";

# 以读写模式打开文件
open FILE, "+<$filename"
    or die "Cannot open $filename for reading and writing: $! ";

# 获取 FILE 的内容
my @lines = (<FILE>);

# 清空文件
truncate FILE, 0;

# 用换行符分隔行
$" = "\n";

# 写入排序后的行
print FILE sort @lines;

# 关闭文件句柄
close FILE;
```

## 9.3 文件句柄

文件句柄可能看起来是简单的数据类型，但有时处理起来可能比较棘手。本节总结了关于文件句柄的一些事实，并提供了处理它们的一些技巧。

### 9.3.1 空文件句柄

当 `<>` 在没有指定任何文件句柄的情况下被调用时，它被称为*空*文件句柄。在这种情况下，Perl 会遍历 `@ARGV`（参见第 3.11.1 节）中每个文件的每一行。事实上，`ARGV` 文件句柄是空文件句柄的别名，因此两者可以相互替代。当前正在处理的文件名被放入 `$ARGV` 中。

例如，以下代码打印命令行中指定的每个文件的每一行：

```
#!/usr/bin/perl
# filename: demonstrate-null-filehandle.pl

use strict;
use warnings;

while (<ARGV>)
{
    print "Current file: '$ARGV'\n";
    print "Current line: $_\n";
}
```

如果没有命令行参数，`<>` 将从 STDIN 读取。在这种情况下，`$ARGV` 的值为 `-`。

使用 `<>` 时，命令行参数被视为文件名。如果参数不是有效的文件名，或者文件无法打开，Perl 会发出警告。然而，它会继续遍历 `@ARGV` 直到到达末尾。例如：

```
./demonstrate-null-filehandle.pl not-a-file also-not-a-file
Can't open not-a-file: No such file or directory
Can't open also-not-a-file: No such file or directory
```

### 9.3.2 复制和重定向文件句柄

有时利用与 STDIN、STDOUT 和 STDERR 相关的默认行为，同时修改默认设置会很有用。例如，我们可能希望 `warn` 写入一个全局日志文件。或者我们可能希望 STDERR 和 STDOUT 成为同义词。

要连接两个文件句柄，请像通常一样调用 `open` —— 但不要使用文件名，而是使用 `>&` 加上现有文件句柄的名称。例如，我们可以将 STDERR 变为 STDOUT 的别名：

```
open STDERR, ">&STDOUT";
```

这适用于所有文件句柄，而不仅仅是预定义的：

```
open LOG, ">> /tmp/logfile";  # LOG 追加到 /tmp/logfile
open LOG2, ">&LOG";            # LOG2 是 LOG 的别名
```

LOG 和 LOG2 可能指向同一个文件，但它们彼此不是别名。如果一个关闭了，另一个仍然保持打开。

### 9.3.3 DATA

`DATA` 文件句柄允许您从 Perl 程序本身读取输入，读取位于 `__DATA__` 标记之后的内容。`DATA` 文件句柄不需要使用 `open` 创建。例如：

#!/usr/bin/perl
# filename: data-filehandle.pl

use strict;
use warnings;

while (<DATA>)
{
    print if /5/;
}
__DATA__
100 bottles of beer
50 states in the USA
billions and billions of stars
e is 2.171828
pi is 3.14159

上述程序仅打印包含 5 的行，也就是说只打印 __DATA__ 段中的第二行和最后一行。

## 9.3.4 fork 与文件句柄

第 3.14 节介绍了 fork，它将当前运行的程序拆分为两个相同的进程，每个进程在 fork 调用之后继续执行。原始程序所拥有的任何文件句柄都由两个生成的进程共享。

例如：

```
#!/usr/bin/perl
# filename: demo-fork-filehandles.pl

use strict;
use warnings;

# 命名我们要写入的文件
my $output = "/tmp/logfile";

# 打开文件
open FILE, ">$output"
    or die "Cannot write '$output': $! ";
```

## 254 第 9 章 文件操作

```
print FILE "Before fork from process $$\n";

# 拆分为两个程序
my $pid = fork();

# 子进程
if ($pid == 0)
{
    print FILE "Hello from the child, pid $$\n";
}

#要开始翻译了，请注意一定不要重复输出原文！！！
    print FILE "Hello from the parent, pid $$\n";
}

# 两个程序都打印此内容，并关闭文件句柄
print FILE "Closing filehandle, pid $$\n";
close FILE;
```

以下是该程序的一些示例输出：

```
Before fork from process 8797
Hello from the parent, pid 8797
Closing filehandle, pid 8797
Before fork from process 8797
Hello from the child, pid 8798
Closing filehandle, pid 8798
```

以这种方式共享文件句柄可能会引发问题：两个进程还共享文件指针，这意味着在一个程序中使用 seek 会影响另一个程序。使用 seek 遍历文件的程序应在 fork 返回后关闭文件句柄，以避免混乱和潜在错误。

### 9.3.5 文件句柄作为子程序参数

一般来说，我们可以将文件句柄作为子程序参数传递：

```
my $logfile = '/tmp/log.txt';
open LOG, ">>$logfile" or die "Cannot open '$logfile' for writing: $! ";

print_to_filehandle(LOG);   # 将文件句柄传递给子程序

sub print_to_filehandle
{
    # 获取文件句柄
    my $fh = shift;

    # 向文件句柄 $fh 发送数据
    print $fh "Hello from the subroutine!\n";
}
```

然而，上述程序中的 $fh 并不包含 LOG 的副本。相反，它包含一个指向 LOG 的*符号引用*。事实证明，print 可以像处理标准文件句柄一样轻松地处理符号引用。但是，由于符号引用是一种高级的、潜在危险的特性（在 perldoc perlref 中有完整描述），它们被 `use strict` 禁止。因此，如果启用了 `use strict`，所示程序将无法编译。

### 9.3.6 IO::File

为了避免与 `use strict` 和将文件句柄传递给子程序相关的问题，我们可以使用 IO::File 对象，它随 Perl 发行版一起提供。对于熟悉 Perl 对象的人来说，使用 IO::File 非常简单：

```
use IO::File;

my $file = '/home/reuven/.emacs';
my $fh = new IO::File;
$fh->open($file) or die "Could not open '$file' for reading: $! ";

while (<$fh>)
{
    print;
}

$fh->close;
```

256 第 9 章 文件操作

不难理解这段代码中发生的事情：程序创建了一个 IO::File 的新实例，该实例尝试打开文件 /home/reuven/.emacs。IO::File 的实例可以放在 `<>` 中，就像普通文件句柄一样。

IO::File 中的 open 方法允许你使用类 C 风格的字母（r、w 和 a）指定读取、写入或追加模式，而不是 shell 风格的 `<`、`>` 和 `>>`。可选的第三个参数指定文件打开时应使用的八进制权限。

你可以通过向 new 传递额外参数将 new 和 open 合并为单个操作：

```
my $fh = new IO::File $filename, "w", 0666;
```

通过检查 $fh 是否已定义来检查错误：

```
my $fh = new IO::File $filename, "w", 0666
    || die "Cannot open $filename for writing: $! ";
```

```
if (defined $fh)
{
    print $fh "Hello\n";
}
else
{
    print "Error: $! ";
}
```

IO::File 提供了 new_tmpfile 构造函数用于创建临时文件。当 IO::File 的实例超出范围时，文件将被销毁。例如：

```
use IO::File;

my $fh = new_tmpfile;

if (defined $fh)
{
    print $fh "Hello\n";
}
else
{
    print "Error: $! ";
}
```

IO::File 提供了许多与 Perl 内置函数对应的方法。例如，**close** 关闭文件句柄，**eof** 指示程序是否已到达文件句柄末尾，**read** 从文件句柄读取。其他方法在 **perldoc IO::File** 中有描述。

### 9.3.7 缓冲输出

当 Perl 遇到以下代码时：

```
print FILE "Hello\n";
```

字符串 **Hello** 不会立即发送到 FILE。相反，它被存储在一个称为*缓冲区*的暂存区域中。当缓冲区满时，它会被清空（刷新）到文件中。因为将数据发送到文件的启动成本远高于每个额外字符的开销，所以缓冲输出有助于程序更高效地运行。

### 9.3.8 刷新缓冲区

Perl 在缓冲区满时自动刷新缓冲区。使用 IO::File 的程序可以通过 flush 方法强制刷新。例如：

```
#!/usr/bin/perl
# filename: flushing-buffers.pl

use strict;
use warnings;
use IO::File;

my $filename = "/tmp/foo.txt";
my $fh = new IO::File;

$fh->open(">$filename") or
    die "Could not open for writing: $! ";
```

```
foreach my $counter (1 .. 60)
{
    print $fh "hello $counter\n";
    sleep 1;
}

$fh->close;
```

## 9.4 Globbing

*Globs* 是用于匹配文件名的文本模式。Perl 的 globs 使用 `csh` 的语法，即来自 BSD Unix 的"C shell"。内置的 glob 函数返回当前目录中与其参数（或未带参数调用时的 `$_`）匹配的文件名列表。

最常用的 glob 字符是 `*` 和 `?`，分别代表"零个或多个字符"和"一个字符"。`glob('*.html')` 返回所有以 `.html` 结尾的文件列表，`glob('a*b*.html')` 返回以 `a` 开头、包含 `b`、并以 `.html` 结尾的文件列表。

`[ ]` 允许我们创建 glob 风格的字符类（参见第 5.4 节），其中任何包含的字符都可以匹配。因此序列 `[abc]` 将匹配 `a`、`b` 或 `c`，但不能更多。Glob 字符类可以通过在各项之间放入 `-` 来匹配序列。因此 glob `[a-z]` 匹配 a 到 z 之间的任意一个字母。

任何 glob 都可以通过在其前面加上 `^` 来否定。因此 `[^abc]` 匹配除 `a`、`b` 或 `c` 之外的任何单个字符，`a[^b]*` 匹配以 `a` 开头且第二个字母不是 `b` 的文件名。

> **CORE 注意**
>
> 如果 glob 包含 `{`、`}` 或 `~`，否定（`^`）将不起作用。

如果字符 `{` 和 `}` 包含逗号分隔的列表，glob 将被转换为包含所有可能性的字符串列表。因此 glob `q{r,x,t,u}v` 是文件名 `qrv`、`qxv`、`qtv` 和 `quv` 的简写。

最后，glob 开头的字符 `~` 扩展为当前用户的主目录。

例如，以下单行程序列出用户主目录下 Foo 目录中以 w 开头的文件，但不包括以 ~ 结尾的文件。注意 ~ 仅在 glob 开头具有特殊含义：

```
perl -e 'print join "\n", sort glob("~/Foo/w*[^~]")'
```

## 9.5 真实 ID 和有效 ID

Unix 用数字 ID（即 *uid*）和组 ID（即 *gid*）标识每个用户。这些被称为"真实"uid 和 gid，因为它们永远无法更改。在某些情况下（参见第 9.7 节），程序会临时假装以另一个用户或组的身份运行，设置所谓的用户*有效 uid* 和*有效 gid*。

真实 uid 和 gid 分别从内置变量 `$<` 和 `$ (` 获取。有效 uid 和 gid 同样分别从内置变量 `$>` 和 `$)` 获取。

> **CORE 注意**
>
> 在处理文件所有权和权限时，Perl 的 Unix 传承尤为明显。与 uid 和 gid 相关的问题在其他一些平台上毫无意义，包括 Macintosh 和 Windows，文件权限可能具有非常不同的含义。在使用这些函数之前，请参阅 perldoc perlport。

### 9.5.1 文件所有权

每个文件通常由单个 uid/gid 对拥有，指示哪个用户和组拥有该文件。要更改文件的所有者，请使用内置的 chown 函数：

```
chown $uid, $gid, $filename;
```

以下命令为 $filename 分配当前用户的 uid 和 gid：

```
chown $<, $(, $filename;
```

chown 接受文件名列表：

```
chown $<, $(, @files;
```



前两个参数是反映 uid 和 gid 的整数，而不是与这些数字相关联的名称。因此，以下代码将无法工作：

```
chown "reuven", "staff", $file; # Wrong
```

chown 返回所有权被成功更改的文件数量。

## 9.5.2 获取用户信息

内置的 getpwnam 函数根据用户名从操作系统中检索用户信息。在标量上下文中，getpwnam 返回 uid；在列表上下文中，它返回关于该用户的详细信息列表：

```
my ($name, $password, $uid, $gid, $quota,
    $comment, $gcos, $dir, $shell) = getpwnam("reuven");
```

并非所有系统上的列表元素都会被填充。在我的 Linux 计算机上（没有配额限制），$quota 将被设置为空字符串。

上述示例将 $gcos 设置为 GCOS 字段，该字段包含依赖于系统的信息。它通常包括用户的地址、电话号码和昵称。在 Linux 下，GCOS 字段的元素由逗号分隔，因此程序可以通过以下方式检索单个元素：

```
# Grab the uid, and then the GCOS field
my @uid = getpwnam("reuven");
my $gcos = $uid[6];

# Print the full value of the GCOS field
print "gcos = '$gcos'\n";

# Split the scalar into an array across commas
my @gcos = split /,/, $gcos;

# Print each GCOS sub-field for Linux machines
print "Name: $gcos[0]\n";
print "Address: $gcos[1]\n";
print "Office phone: $gcos[2]\n";
print "Home phone: $gcos[3]\n";
```

Unix 系统通常存储的关于每个组的信息比关于每个用户的信息少。不过，这些信息可以使用 getgrnam 检索，该函数接受组名作为参数：

```
my ($name, $password, $gid, $members) = getgrnam("wheel");
```

要列出组的成员，请按空白字符拆分 $members：

```
my @members = split /\s+/, $members;
```

如果参数不匹配现有的用户或组，getpwnam 和 getgrnam 将返回 undef。

getpwuid 和 getgrgid 函数返回与 getpwnam 和 getgrnam 相同的信息，不同之处在于它们接受 uid 或 gid 作为参数，而不是用户名或组名。

## 9.6 文件权限

在 Unix（或 Linux）系统中，每个文件都与三组不同的权限相关联：一组用于文件的所有者，第二组用于文件的所属组，第三组用于其他所有人。

例如，假设一个文件的 uid 是 joeuser 且 gid 是 staff。如果有人尝试访问该文件，Unix 首先检查用户的身份。如果用户的 uid 是 joeuser，则适用用户权限。如果用户的 gid 是 staff，则适用组权限。如果这两者都不适用，则适用其他权限。

### 9.6.1 符号权限

### 9.6.2 八进制权限

文件权限经常使用八进制数而非之前使用的符号表示法来编写。每个八进制数字代表用户、组或其他的权限，由适用权限之和得出，其中 r = 4，w = 2，x = 1。因此，我们可以如表 9.1 所示地描述文件的权限。

| 符号 | 八进制 | 描述 |
|---|---|---|
| rwxrwxrwx | 0777 | 所有人均可读、写、执行 |
| rwxr-xr-x | 0755 | 所有人均可读、执行，仅用户可写 |
| rw-rw-rw- | 0666 | 所有人均可读、写 |
| rwx------ | 0700 | 仅用户可读、写、执行 |
| rw-rw-r-- | 0664 | 所有人均可读，用户和组可写 |

### 9.6.3 chmod

Perl 的内置 chmod 函数修改一个或多个文件的权限。以下代码允许所有用户对 foobar 进行读、写和执行操作：

```
chmod 0777, "foobar";     # Symbolic: rwx,rwx,rwx
```

使用八进制权限时，请务必包含初始的 0（参见第 2.5.4 节）。例如：

```
chmod 777, "foobar";                                  # BAD: No loading 0
$mode = "0777"; chmod $mode, "foobar";  # BAD: Quotes ignore 0
```

与 chown 类似，chmod 可以影响多个文件，并返回成功修改的文件数量：

```
my @files_to_change = qw(foo.txt bar.txt baz.txt etc.txt);
my $howmany = chmod 0700, @files_to_change;
print "Files change: $howmany\n";
```

虽然效率较低，但以下方式更容易精准定位错误：

```
@files_to_change = qw(foo.txt bar.txt baz.txt etc.txt);

foreach my $file (@files_to_change)
{
    my $was_changed = chmod 0700, $file;
    print "Error with 'chmod $file': $! " unless $was_changed;
}
```

## 9.6.4 umask

当程序创建文件时，有效的 uid 和 gid 定义了文件的所有者和组。文件的权限由 *umask* 定义，umask 是一个与 0666 进行按位与（bitwise-and）操作的八进制数。例如：

```
umask 000;  # Creates files with permission 0666
my $file = '/tmp/testing';
open FILE, ">>$file"
    or die "Cannot append to '$file': $! ";
close FILE;
```

要创建权限为 0640 (rw-,r--,---) 的文件，请将 umask 设置为 026：

```
umask 026;  # Creates files with permission 0640
my $file = '/tmp/testing';
open FILE, ">>$file"
    or die "Cannot append to '$file': $! ";
close FILE;
```

> **CORE 注意事项**

执行位不受 umask 的影响，必须使用 chmod 显式开启。

如果不带任何参数，umask 返回当前的 umask 值：

```
my $umask = umask;
```

## 9.7 suid 和 sgid

通常，程序从执行该程序的用户那里继承其 uid 和 gid。然而，suid 程序从程序文件的所有者和组中继承权限。如果一个程序是 suid joeuser，那么每个执行该程序的用户的有效 uid 都是 joeuser。将程序设置为 suid root 比较常见，这样可以在用户无需知道超级用户密码的情况下赋予其 root 权限。

> **CORE 警告**

有缺陷的 suid root 程序是 Unix 系统安全问题的主要来源。除非不可避免，否则通常应避免将程序设置为 suid，尤其是 suid root。

正如 suid 程序以与文件所有者相关联的权限运行一样，sgid 程序以与文件所属组相关联的权限运行。由于只有可执行程序可以是 suid 或 sgid，这些权限在符号表示中用 s 代替 x。

### 9.7.1 分配 suid 和 sgid 权限

我们可以像分配其他权限一样使用 chmod 分配 suid 权限。suid 的八进制位是 04000，sgid 是 02000。因此，要给 $filename 分配 0755 权限加上 suid，请将其设置为 04755：

```
chmod 04755, $filename; # rws,r-x,r-x
```

要给同一个文件 0755 权限和 sgid，请将其设置为 02755：

```
chmod 02755, $filename; # rwx,r-s,r-x
```

### 9.7.2 “粘滞”位 (sticky bit)

八进制值 01000 被称为粘滞位，因为在历史上它告诉 Unix 系统某个程序应该保留在内存中。现在，粘滞位主要用于目录；有关目录权限的详细描述，请参阅第 9.11.4 节。

### 9.8 一元文件测试

Perl 提供了多种针对文件和文件句柄的测试。其中许多是一元（即单参数）运算符，其名称由一个短横线 `-` 后面跟一个字母组成。如果文件通过测试，这些测试返回 TRUE；如果失败则返回 FALSE；如果文件不存在则返回 undef。
例如，-e 在命名文件存在时返回 TRUE：

```
print "$file exists" if (-e $file);
```

一元测试可以通过精准定位问题来帮助改善程序的错误信息。例如，以下代码在调用 open 之前使用 -W 来检查文件是否可写：

```
# Can we write to $logfile?
if (-W $logfile)
{
    open LOG, ">>$logfile"
        or die "Could not open '$logfile': $! ";
    close LOG;
}
else
{
    print STDERR "Cannot write to '$logfile'; we won't even try.\n ";
}
```

### 9.8.1 文件权限和有效 ID

表 9.2 中显示的几个测试可以指示当前程序的有效 uid 和 gid 是否允许其读取、写入或执行某个文件。

表 9.2 uid 和 gid 文件权限的一元测试

| 一元测试 | 描述 |
|------------|-------------|
| -r | 有效用户 ID 或组 ID 可以读取文件 |
| -w | 有效用户 ID 或组 ID 可以写入文件 |
| -x | 有效用户 ID 或组 ID 可以执行文件 |
| -o | 文件由有效用户 ID 所有 |

例如，假设有以下文件：

```
-rw-r--r-- 1 root root 454325 Oct 14 1998 /boot/vmlinuz-2.0.34-0.6
```



## 这里有一个简短的程序可以测试此文件：

```
my $file = "/boot/vmlinuz-2.0.34-0.6";

print "Can read '$file'\n" if (-r $file);
print "Can write '$file'\n" if (-w $file);
print "Can execute '$file'\n" if (-x $file);
print "I own '$file'\n" if (-o $file);
```

以用户 `reuven`、组 `reuven` 运行时，此代码产生以下输出：

```
Can read "/boot/vmlinuz-2.0.34-0.6"
```

以用户 `root`、组 `root` 运行时，程序产生以下输出：

```
Can read "/boot/vmlinuz-2.0.34-0.6"
Can read "/boot/vmlinuz-2.0.34-0.6"
I own "/boot/vmlinuz-2.0.34-0.6"
```

## 9.8.2 文件权限和真实 ID

其他函数用于检查真实 uid/gid 是否可以读取、写入或执行文件。这些与其有效 ID 对应物相同，但使用大写字母而非小写字母（参见表 9.3）。

| 一元测试 | 描述 |
|-----------|-------------|
| -R | 真实用户 ID 或组 ID 可以读取文件 |
| -W | 真实用户 ID 或组 ID 可以写入文件 |
| -X | 真实用户 ID 或组 ID 可以执行文件 |
| -O | 文件由真实用户 ID 拥有 |

## 9.8.3 检查文件属性

表 9.4 所示的几种一元测试用于指示文件是否存在以及其当前大小。

| 一元测试 | 描述 |
|:---|:---|
| -e | 如果文件存在则返回 TRUE |
| -z | 如果文件长度为零则返回 TRUE |
| -s | 如果文件长度为零则返回 FALSE，否则返回文件大小 |

## 9.8.4 确定文件类型

Unix 包含多种类型的文件，其中最突出的是普通文件和目录。其他一些类型包括套接字（参见第 10.2.1 节）、命名管道（参见第 10.1.4 节）和链接（参见第 9.13 节）。这些函数帮助我们确定文件的性质，如表 9.5 所示。

| 一元测试 | 描述 |
|:---|:---|
| -f | 如果是普通文件则返回 TRUE |
| -d | 如果是目录则返回 TRUE |
| -l | 如果是符号链接则返回 TRUE |
| -p | 如果是命名管道则返回 TRUE |
| -S | 如果是套接字则返回 TRUE |
| -b | 如果是块设备（如磁盘设备）则返回 TRUE |
| -c | 如果是字符设备（如键盘）则返回 TRUE |
| -t | 如果其参数是 tty 则返回 TRUE |

## 9.8.5 检查特殊权限

表 9.6 中的测试用于检查是否设置了特殊（suid、sgid 或 sticky）位。

## 9.8.6 检查文件内容

Perl 可以使用一个粗略的算法来确定文件是二进制文件，还是包含 ASCII 文本（参见表 9.7）。`-T` 和 `-B` 操作符互为逻辑否定，它们检查文件是否包含超过 30% 的字母数字字符。如果是，则文件被认为包含文本；否则，它被视为二进制文件。

| 一元测试 | 描述 |
|:---|:---|
| -T | 对文本文件返回 TRUE |
| -B | 对二进制文件返回 TRUE |

## 9.8.7 检索文件日期和时间

Unix 文件系统通常为每个文件记录三种不同的时间戳：

- **创建日期**，即文件首次创建的日期，
- **访问时间**，即文件最后一次被访问的时间，以及
- **修改时间**，即文件最后一次被修改的时间。

如果文件创建后从未被触碰，这三个时间是相同的。如果文件创建后被多次读取，则修改时间和创建时间保持不变，但访问时间会变化。如果文件被修改，则创建时间成为例外值，其他两个时间戳会被更新以反映更改。

表 9.8 所示的三个一元操作符返回这些信息。

例如：

```
$filename = "/home/reuven/.emacs";
print "Age of file: ", (-M $filename), "\n";
print "Last access: ", (-A $filename), "\n";
print "Last modification: ", (-C $filename), "\n";
```

| 一元测试 | 描述 |
|:---|:---|
| -M | 程序启动时文件的年龄，以天为单位 |
| -A | 程序启动时的访问时间，以天为单位 |
| -C | 程序启动时的 inode 时间，以天为单位 |

由于这些操作符的结果以天为单位测量，前面的代码将产生如下输出：

```
Age of file: 16.5249537037037
Last access: 0.0132523148148148
Last modification: 16.5249537037037
```

该文件创建于或修改于 16.52 天前，最后一次访问于 0.01 天前（或 0.23 小时前）。

## 9.9 stat

`stat` 基于同名的 Unix 函数调用，接受文件名或文件句柄作为参数（如果未传递参数则默认为 `$_`）。`stat` 返回一个 13 元素的列表，描述指定的文件或文件句柄。如果文件不存在，或出现其他错误，则 `stat` 返回空列表。

数组元素如表 9.9 所示。

`stat` 通常按如下方式调用：

```
my $filename = "/home/reuven/.emacs";
my ($dev, $ino, $mode, $nlink, $uid,
    $gid, $rdev, $size, $atime,
    $mtime, $ctime, $blksize, $blocks) = stat $filename;
```

在标量上下文中（参见第 4.2.5 节），`stat` 返回 TRUE 表示执行成功，否则返回 FALSE。

`stat` 的最新调用信息缓存在特殊文件句柄 `_` 中。使用 `stat` 后，通过将 `_` 作为参数传递给一元文件操作符可以加速程序。

### 表 9.9 stat 文件描述的一元测试

| 一元测试 | 描述 |
|:---|:---|
| 0 | 文件系统设备号 |
| 1 | inode 编号（inode 是 Unix 文件系统的基本构建块） |
| 2 | 模式（文件的类型和权限） |
| 3 | 指向文件的硬链接数 |
| 4 | 此文件的 uid |
| 5 | 此文件的 gid |
| 6 | 设备标识符，用于"特殊"设备文件 |
| 7 | 文件大小，以字节为单位 |
| 8 | 文件最后一次被访问的时间（类似于 -A） |
| 9 | 文件最后一次被修改的时间（类似于 -M） |
| 10 | inode 最后一次被更改的时间（类似于 -C） |
| 11 | 首选块大小 |
| 12 | 此文件使用的块数 |

## 9.10 锁定

如果两个进程同时从文件读取，不会发生异常情况。然而，如果它们同时写入文件，结果将无法预测。一种解决方案是让程序在写入文件之前对其进行锁定，以确保独占访问。

Perl 提供*建议性锁*，意味着所有访问文件的程序都同意在修改文件之前检查锁。建议性锁只有在所有进程都同意遵守相同规则时才有效。即使只有一个进程忽略锁，一切都无法保证。

### 9.10.1 使用建议性锁

要锁定或解锁文件，使用内置的 `flock` 函数。`flock` 接受两个参数，一个文件句柄和 `Fcntl` 模块中 `:flock` 标签组的一个或多个常量（参见表 9.10）。

### 9.10.2 锁定示例

要从文件读取，使用共享锁：

```
use Fcntl qw(:flock);
```

| 符号 | 描述 |
|:---|:---|
| LOCK_SH | 请求"共享锁"，也称为读取锁；为了不写入地读取文件，请求共享锁 |
| LOCK_EX | 请求独占锁，确保没有其他进程会写入或追加到文件 |
| LOCK_UN | 释放锁 |
| LOCK_NB | 强制 flock 调用不阻塞 |

```
my $file = '/tmp/foo';
open FILE, $file
    or die "Cannot open '$file' for reading: $! ";

# Lock the file for reading (shared lock)
flock FILE, LOCK_SH ||
    die "Cannot lock '$file' for reading: $! ";

# Read from the file
print while (<FILE>);

# Unlock the file
flock FILE, LOCK_UN;
```

此 `flock` 调用可能有三种结果：

1. 调用立即返回 TRUE，意味着程序成功锁定了文件句柄。程序继续执行。
2. 调用等待另一个程序释放其锁，然后在该发生时返回 TRUE。无法知道 `flock` 会"阻塞"或等待当前锁所有者放弃锁多长时间。要避免阻塞，请使用 `LOCK_NB`（稍后描述）。
3. `flock` 调用返回 FALSE，意味着它无法获得 FILE 上的锁。如果发生这种情况，立即关闭文件，而不是继续使用它。



## 第九章 文件操作

在大多数情况下，`LOCK_SH` 和 `LOCK_EX` 会阻塞。如果文件已被锁定，程序将等待直到锁释放后才能打开文件。要改变 flock 的行为使其不阻塞，可以使用按位"或"（`|`）搭配 `LOCK_NB`。例如：

```
use Fcntl qw(:flock);

my $file = '/tmp/foo';
open FILE, ">$file"
    or die "Cannot open '$file' for writing: $! ";

# Lock the file for non-blocking read (exclusive lock)
flock (FILE, (LOCK_EX | LOCK_NB)) ||
    die "Cannot lock '$file' for writing: $! ";

# Print to the file
print FILE "Hello there!\n";

# Unlock the file
flock FILE, LOCK_UN;
```

当程序正常退出时，锁会自动释放。

## 9.11 目录

Perl 提供了许多用于操作目录的函数，与操作文件的函数相对应。本节将介绍其中一些函数并演示其使用方法。

### 9.11.1 创建目录

要创建目录，请使用内置的 `mkdir` 函数。`mkdir` 接受两个参数：要创建的目录名称，以及表示其权限的八进制数。它返回 TRUE 或 FALSE，取决于目录是否创建成功。

```
my $was_created = mkdir "/tmp/newdir", 0666;
if ($was_created)
{
    print "It was created.\n";
}
else
{
    print "It was not created.\n";
}
```

新目录的初始权限受 umask 影响（参见第 9.6.4 节）。

### 9.11.2 切换目录

Unix 文件系统是一个层次结构，从根节点 / 开始，额外的 / 字符表示子目录。因此 `/usr/bin/program.pl` 指的是 `usr` 子目录（它是 `/` 的子目录）中 `bin` 子目录下的 `program.pl` 文件。

如果没有前导斜杠，则假定文件存在于当前目录中。内置的 chdir 函数用于更改当前目录：

```
chdir "/tmp";    # Makes /tmp current directory
```

不带参数时，chdir 将当前目录设置为 `$ENV{HOME}` 的值。（如果两者都未定义，chdir 不做任何操作。）chdir 成功时返回 TRUE，否则返回 FALSE。

### 9.11.3 打开和读取目录

在 Unix 下，目录是一种特殊文件，包含其他文件的名称。我们可以使用 opendir 函数打开并读取该列表。例如：

```
opendir DIR, $directory
    or die "Cannot open directory '$directory': $! ";
```

目录句柄（"dirhandle"）和文件句柄看起来相同，但保存在不同的命名空间中。一个程序可以同时使用文件句柄 LOG 和目录句柄 LOG，尽管常识建议不要这样做。

```
opendir DIR, $directory
    or die "Cannot open '$directory' for reading: $! ";
my @html_files = grep /\.html$/, readdir(DIR);
closedir DIR;

foreach my $file (@html_files) { print "$file\n"; }
```

### 9.11.4 权限和目录

目录权限决定了用户是否可以读取或修改其包含的文件列表（参见表 9.11）。

表 9.11 目录权限
| 权限 | 描述 |
| --- | --- |
| 读取 | 列出目录中文件名称的权限 |
| 写入 | 修改目录中文件列表的权限——包括创建新文件、重命名文件、将文件移入和移出目录以及删除文件 |
| 执行 | 访问文件本身的权限 |

r-- 权限允许用户查看目录中有哪些文件，但不允许访问这些文件。--x 权限允许用户在知道文件名的情况下访问文件——但没有目录的读取权限，用户无法读取文件列表。

在许多系统上，赋予目录 sgid 权限意味着新创建的文件将与该目录属于同一组。

在目录上，粘滞位防止用户删除除自己文件之外的任何文件。这通常用于 Unix 的 /tmp 目录，该目录存储所有用户的临时文件。粘滞位确保用户不能删除彼此的文件。

### 9.11.5 IO::Dir

正如 IO::File 提供了文件的面向对象接口，IO::Dir 为我们提供了目录的面向对象接口。

要遍历目录内容，请在 IO::Dir 的实例上调用 read 方法。与 `<>`（参见第 9.1.1 节）类似，每次调用 read 都会返回一个文件名或 undef：

```
use IO::Dir;

# Set directory to my homedir
my $dir = '/home/reuven';

# Create an instance of IO::Dir
my $dh = new IO::Dir "$dir";

# If undefined, there was an error
if (defined $dh)
{
    # Print each filename in the directory
    while (defined($filename = $dh->read))
    {
        print "$filename\n";
    }
}

# Report any errors
else
{
    print "Error listing dir '$dir': $! ";
}
```

### 9.11.6 绑定 IO::Dir

IO::Dir 既可作为独立的对象类使用，也可与哈希绑定使用（参见第 8.1 节）。绑定哈希的键是目录中的文件名。哈希的每个元素本身是一个哈希引用，其中的键是 lstat 返回的各种元素（参见第 9.13.2 节）。

例如，以下代码列出目录中的文件及其对应的 inode：

```
use IO::Dir;

tie %dir, IO::Dir, "/home/reuven";
foreach my $filename (keys %dir)
{
    print $filename, " " , $dir{$filename}->ino,"\n";
}
```

向绑定哈希的现有元素赋值会将关联文件的修改时间更改为当前时间，而不是更改文件名。（如果文件尚不存在，则会被创建。）赋数值会同时设置访问时间和修改时间：

```
tie %dir, IO::Dir, "/home/reuven";
foreach my $filename (keys %dir)
{
    $dir{$filename} = time;
}
```

> **CORE 警告**
>
> 为避免意外，IO::Dir 仅在调用 tie 时传入 DIR_UNLINK 选项时才会删除文件。

## 9.12 重命名和删除

本节介绍 Perl 用于重命名和删除文件及目录的函数。

### 9.12.1 rename

rename 函数用于重命名文件或目录，根据成功与否返回 TRUE 或 FALSE：

```
my $oldname = "oldfoo";
my $newname = "newfoo";
my $successful = rename $oldname, $newname;
print "Failed to rename: '$oldname' to '$newname': $! "
    unless $successful;
```

将文件移动到不同的目录与将其重命名为以不同路径开头的新名称没有区别：

```
my $oldname = "/usr/local/bin/oldfoo";
my $newname = "/usr/bin/newfoo";
my $successful = rename $oldname, $newname;
print "Failed to rename: $! "
    unless $successful;
```

> **CORE 说明**
>
> 前述代码仅在 `/usr/local/bin` 和 `/usr/bin` 位于同一文件系统时才有效。为避免问题，通常最好先复制文件（可使用 `File::Copy`），然后将其删除（参见第 9.12.2 节）。

### 9.12.2 删除文件和目录

要删除一个或多个文件，请使用 `unlink` 后跟文件名列表。不带参数时，`.` 用作文件名。`unlink` 返回成功删除的文件数量：

```
my $number_deleted = unlink 'foo.html', 'bar.html';
print "Just deleted $number_deleted files.\n";
```

使用 `unlink` 删除目录可能对文件系统造成危险。Perl 只允许超级用户使用 `unlink` 删除目录，且必须启用 `-U` 选项。

相反，你应该使用 `rmdir` 来删除目录，它接受一个可选参数，默认为 `.`。它会删除目录，但仅在目录为空时生效。如果目录不为空，`rmdir` 返回 FALSE：

```
my $doomed_dir = "/tmp/foodir";
my $success = rmdir $doomed_dir;
print "Successfully deleted $doomed_dir!\n"
if $success;
```

## 9.13 链接

大多数现代操作系统都提供了一种用多个名称引用文件的方式。Unix 有两种这样的系统，都称为*链接*。链接的作用类似于 MacOS 上的别名和 Windows 上的快捷方式。

硬链接将新文件名关联到相同的文件内容。要创建硬链接，请使用内置的 link 函数。link 接受两个参数（链接应指向的文件名，以及链接的名称），并返回 TRUE 或 FALSE 以指示链接是否成功：

```
my $was_created = link "/tmp/foo", "/tmp/link-to-foo";
```

硬链接有几个局限性，这些局限性可通过符号链接来克服。要创建符号链接，请使用内置的 symlink 函数。symlink 接受与 link 相同的输入，也返回 TRUE 或 FALSE：

```
my $symlink_was_created =
    symlink "/tmp/foo", "/tmp/sym-to-foo";
```

### 9.13.1 符号链接的问题

在不支持符号链接的系统上使用 symlink 会导致致命的运行时错误。正如 Perl 文档所建议的，在使用 symlink 之前先用 eval 来测试是否支持：

```
$symlink_exists = (eval {symlink("","")};, $@ eq '');

if ($symlink_exists)
{
    # Create a symlink
}
else
{
    # Somehow get around the issue
}
```

你可以使用内置的 readlink 函数来查找符号链接指向的位置：

```
print readlink "/tmp/sym-to-foo";     # prints /tmp/foo
```

### 9.13.2 stat 和符号链接

stat 假设用户对链接本身不感兴趣，而是对其指向的文件感兴趣。要获取链接的信息，请使用 lstat，它



## 9.14 结论 279

返回的信息与 `stat` 相同。以下是在对 `file.txt` 和符号链接 `link-to-file.txt` 调用 `stat` 和 `lstat` 时的结果：

```perl
my @orig_stat = stat "file.txt";
my @stat = stat "link-to-file.txt";
my @lstat = lstat "link-to-file.txt";

print "Original: @orig_stat\n";
print "Regular:  @stat\n";
print "Lstat:    @lstat\n";
```

上述代码在我的系统上产生以下结果：

```
Original: 769 8093 33206 1 500 500 0 0 903863329 903863329 903863329
Regular:  769 8093 33206 1 500 500 0 0 903863329 903863329 903863329
Lstat:    769 8180 41471 1 500 500 0 8 903863750 903863335 903863335
```

这两个文件之间的区别在于 `stat` 索引 2（类型和权限）、7（文件大小）、8（访问时间）、9（修改时间）和 10（更改时间）。

讽刺的是，本例中的链接包含的字节数比文件本身还要多！文件本身包含零字节，而符号链接包含它所指向的文件名。因为我们的符号链接指向 `file.txt`，所以链接的长度为 8 字节。

## 9.14 结论

在本章中，我们研究了 Perl 中许多用于处理文件和目录的内置运算符和函数。特别是，我们探讨了：

- 基础文件访问，包括 `<>` 的高级用法，
- 如何使用 `$/` 来“吞噬（slurp）”文件并以段落模式读取，
- 使用 `seek` 进行随机文件访问，
- 内置、空和重复的文件句柄，
- `IO::File` 和 `IO::Dir`，
- 通配符（Globbing），
- 用户、组和权限，以及
- 如何使用 `flock` 进行建议性文件锁定。

![](img/b133ee9209d599c93683011409378298_300_0.png)

# 网络和进程间通信

本章主题

- 匿名管道
- 命名管道 (FIFOs)
- 使用套接字进行网络通信
- IO::Socket
- 编写网络服务器和客户端
- 编写分叉（forking）服务器
- 处理 Internet 协议
- 使用 LWP

## 第 10 章

到目前为止，我们所有的程序都设计为独立运行。然而，程序通常需要与同一台计算机上的其他程序，或通过网络连接的其他计算机上的程序进行通信。

本章描述了 Perl 程序与其他程序通信的一些方式。我们首先研究单向匿名管道，然后是单向命名管道。接着我们研究 `IO::Socket`，它可以轻松创建网络客户端或服务器。

本章的其余部分将研究最流行的 Internet 协议，包括 FTP（文件传输协议）、Telnet 和 SMTP（简单邮件传输协议）。我们还将研究 `LWP`，这是一个用于 Web 编程的库，可以轻松编写 HTTP（超文本传输协议）客户端。

不幸的是，本章介绍的并非所有工具在所有操作系统上都可用。在编写一个必须尽可能具有可移植性的网络应用程序之前，请阅读 `perlport`，其中描述了许多等待着毫无防备的程序员的陷阱。

## 10.1 管道

3.10.5 节演示了如何使用 `open` 将数据发送到另一个程序（或从中读取数据）。此类程序演示了同一台计算机上的两个进程如何通信。在幕后，`open` 使用“管道”将两个程序链接起来，将一个进程上的只写文件句柄与另一个进程上的只读文件句柄相连。

### 10.1.1 简单匿名管道

匿名管道利用了这样一个事实：在执行 `fork` 之后，父进程和子进程共享父进程的文件句柄。内置的 `pipe` 函数打开两个文件句柄，第一个是只读的，第二个是只写的（见图 10.1）。如果在调用 `pipe` 之后进程调用 `fork`，那么父进程和子进程就可以通信，一个进程写入管道，另一个进程从中读取（见图 10.2）。在 fork 之后，两个进程都可以访问这两个文件句柄；为了避免混乱和潜在的死锁，每个进程应该关闭它将不使用的文件句柄（见图 10.3）。

![](img/b133ee9209d599c93683011409378298_303_0.png)

**图 10.1** 当 `pipe` 首次被调用时，它创建两个管道——一个是只读文件句柄，另一个是只写文件句柄。

![](img/b133ee9209d599c93683011409378298_304_0.png)

在调用 fork 之后，父进程和子进程共享只读和只写管道。

![](img/b133ee9209d599c93683011409378298_304_1.png)

在 fork 之后，一个进程关闭其副本中的只读管道，另一个进程关闭其副本中的只写管道。这个示例演示了子进程如何向其父进程发送消息，反之亦然。

这个程序演示了程序如何使用管道与其子进程通信：

```perl
#!/usr/bin/perl
# filename: anonymous-pipe.pl

use strict;
use warnings;

# Create some pipes
pipe(READONLY, WRITEONLY);

# Fork!
my $pid = fork();

# Make sure that fork worked
die "Cannot fork: $! " unless (defined $pid);

# I am the child, and will write to the parent
if ($pid == 0)
{
    # Close the read-only filehandle
    close READONLY;

    # Send a message to the parent
    print WRITEONLY "Hello from the child, PID $$!\n";

    # Always close the filehandle
    close WRITEONLY or die "Error closing: $! ";

    exit;
}

# I am the parent, and will read from the child
else
{
    # Close the write-only filehandle
    close WRITEONLY;

    # Get the message from the child
    print while (<READONLY>);

    # Always close the filehandle
    close READONLY or die "Error closing: $! ";

    exit;
}
```

如果在仍然向 `WRITEONLY` 写入数据时关闭了 `READONLY`，写入进程将收到 PIPE 信号，即 SIGPIPE。例如：

```perl
#!/usr/bin/perl
# filename: sigpipe-demo.pl

use strict;
use warnings;

# Install a signal handler for SIGPIPE
$SIG{PIPE} = 
    sub { print "\nProcess $$ caught SIGPIPE: $! "; exit;};

# Create some pipes
pipe(READONLY, WRITEONLY);

# Fork!
my $pid = fork();

# Make sure that fork worked
die "Cannot fork: $! " unless (defined $pid);

# I am the child, and will write to the parent
if ($pid == 0)
{
    # Close the read-only filehandle
    close READONLY;

    my $counter = 1;

    # Infinite loop!
    while (1)
    {
        $counter++;
        print WRITEONLY "This is child $$, on loop $counter.\n";
    }

    # Close the filehandle, and check for errors
    close WRITEONLY or die "Error closing: $! ";

    exit;
}

# I am the parent, and will read from the child
else
{
    # Close the write-only filehandle
    close WRITEONLY;

    # Read one line from the child
    my $message = <READONLY>;
    print $message;

    # Close the filehandle, and check for errors
    close READONLY or die "Error closing: $! ";

    exit;
}
```

### 10.1.2 双向通信

管道在将消息从一个进程发送到另一个进程时非常有用，但如果接收进程想要向其对方发送消息怎么办？简单的解决方案是创建两对管道，每对负责一个方向：

```perl
#!/usr/bin/perl
# filename: two-anonymous-pipes.pl

use strict;
use warnings;

# Create some pipes
pipe(PARENT_READ, CHILD_WRITE);
pipe(CHILD_READ, PARENT_WRITE);

select CHILD_WRITE; $| = 1; # Autoflush CHILD_WRITE
select PARENT_WRITE; $| = 1; # Autoflush PARENT_WRITE
select STDOUT;

# Fork!
my $pid = fork();

# Make sure that fork worked
die "Cannot fork: $! " unless (defined $pid);

# I am the child, and will write to the parent
if ($pid == 0)
{
    # Close the parent's sides of the pipe
    close PARENT_READ;
    close PARENT_WRITE;

    # Send a message to the parent
    print CHILD_WRITE "This is child $$, saying hello!\n";

    # Get a message from the parent
    my $message = <CHILD_READ>;
    print "Child received message '$message' from parent\n";

    # Always close the filehandles
    close CHILD_READ or die "Error closing: $! ";
    close CHILD_WRITE or die "Error closing: $! ";

    exit;
}

# I am the parent, and will read from the child
else
{
    # Close the child's sides of the pipe
    close CHILD_READ;
    close CHILD_WRITE;

    # Send a message to the parent
    print PARENT_WRITE "This is parent $$, saying hello!\n";

    # Get a message from the child
    my $message = <PARENT_READ>;
    print "Parent received message '$message' from child\n";
}
```



### 10.1.3 socketpair

解决这个问题的一个更好方案是内置的 `socketpair` 函数，它可以创建两个双向管道，即所谓的 *socket*（套接字）。Socket 通常在网络通信的语境中讨论（参见第 10.2.1 节），但它在单台计算机上的双向通信中也非常有用：

```
#!/usr/bin/perl
# filename: socketpair.pl

use strict;
use warnings;
use Socket;

# Create a pair of two-way sockets
socketpair(CHILD_TO_PARENT, PARENT_TO_CHILD,
    AF_UNIX, SOCK_STREAM, PF_UNSPEC)
    or die "Cannot create socketpair: $! ";

select CHILD_TO_PARENT; $| = 1;
select PARENT_TO_CHILD; $| = 1;
select STDOUT;

# Fork!
my $pid = fork();

# Make sure that fork worked
die "Cannot fork: $! " unless (defined $pid);

# I am the child, and will write to the parent
if ($pid == 0)
{
    # Send a message to the parent
    print CHILD_TO_PARENT "This is child $$, saying hello!\n";
    close CHILD_TO_PARENT
        or die "Cannot close CHILD_TO_PARENT: $! ";

    # Get a message from the parent
    my $message = <PARENT_TO_CHILD>;
    print $message;
    close PARENT_TO_CHILD
        or die "Cannot close PARENT_TO_CHILD: $! ";

    exit;
}

# I am the parent, and will read from the child
else
{
    # Send a message to the parent
    print PARENT_TO_CHILD "This is parent $$, saying hello!\n";
    close PARENT_TO_CHILD
        or die "Cannot close PARENT_TO_CHILD: $! ";

    # Get a message from the parent
    print while (<CHILD_TO_PARENT>);
    close CHILD_TO_PARENT
        or die "Cannot close CHILD_TO_PARENT: $! ";

    exit;
}
```

`socketpair` 接受五个参数，前两个是 socket（以 Perl 文件句柄的形式实现）。其余参数是数字，通常以 `Socket` 模块导出的常量形式书写，用于描述要创建的 socket 类型。在这个特定的例子中，socket 将处于 Unix 域中（即同一台计算机上的两个进程之间），并且是面向流的，而非由独立的、互不相关的数据包组成。

### 10.1.4 命名管道

上述所有技术都要求读取方和写入方最初是同一个调用了 fork 的进程的一部分。相比之下，命名管道允许两个互不相关的程序相互通信。命名管道有时也被称为 FIFO，因为数据接收的顺序与发送的顺序相同。

在普通观察者看来，命名管道看起来和表现得像一个文件。然而，发送到命名管道的数据并不会存储在任何地方，而是被发送给正在从中读取的进程。同样，从命名管道读取的进程实际上是从一个程序接收数据。

命名管道需要底层操作系统的支持。现代版本的 Unix 支持 `mkfifo` 命令，该命令可在文件系统中创建命名管道。一旦创建完成，任何程序都可以使用该命名管道。在我的 Linux 系统上，我可以使用以下命令创建命名管道：

```
mkfifo /tmp/random
```

缺少 `mkfifo` 的 Unix 系统则使用 `mknod`，并添加 "p" 选项来创建命名管道。例如：

```
mknod /tmp/random p
```

命名管道通常与充当持续数据源或数据接收器的程序配合使用。例如，如果我们将以下程序连接到 `/tmp/random`，程序就可以从 `/tmp/random` 获取 1 到 1,000 之间的随机数：

```
#!/usr/bin/perl
# filename: random-pipe.pl

use strict;
use warnings;

# What file is our named pipe (FIFO)?
my $pipe_filename = "/tmp/random";

# What is the maximum random number to return?
my $max_random = 1000;

while (1)
{
    # Blocks on open until someone reads the file
    open OUTPUT, ">$pipe_filename"
        or die qq|Cannot open "$pipe_filename": $! |;

    # Send a random number to the output
    my $number = rand $max_random;
    print OUTPUT $number, "\n";

    # Close it
    close OUTPUT;
}
```

在 `while` 循环的每次迭代中，我们以输出方式打开命名管道，就像写入文件一样。然而，`open` 会阻塞，直到另一个进程以读取方式打开该 FIFO。此时，我们发送一个随机数并以换行符结束。程序在返回 `while` 循环顶部之前关闭 OUTPUT 文件句柄。程序可以通过从 `/tmp/random` 读取一行或多行来获取一串随机数。

命名管道非常有用，但它们也有缺点——特别是，无法识别管道另一端是哪个进程。FIFO 也不是为多个程序发送（或接收）大量数据而设计的。POSIX 标准确实保证了通过 FIFO 发送的最小字节数不会被打断，但这个数量通常太小，没有实际用处。

## 10.2 网络通信

到目前为止，我们只讨论了同一台计算机上的两个进程如何通信。如今，程序可以通过网络相互通信。Perl 支持多种网络协议，其中大多数基于 TCP/IP。

TCP/IP 是互联网的通用语言，实际上是由两个协议组成的：传输控制协议（Transmission Control Protocol）和互联网协议（Internet Protocol）。IP 包含寻址信息，而 TCP 确保可靠性以及数据包按序到达。如果你愿意以速度换取可靠性，可以使用 UDP（用户数据报协议）。UDP 比 TCP 开销更小，但不保证发送的数据包一定能够到达，也不保证它们按序到达。

联网计算机可以同时进行多个通信会话。每个会话（无论出站还是入站）都被分配一个唯一的端口号。这样，两台计算机之间的连接就可以被唯一标识。

### 10.2.1 Socket

正如我们在第 10.1.2 节中看到的，socket 使得两个程序可以在同一台计算机上通信。我们还可以使用 Perl 内置的 `socket` 函数创建在网络中运行的 socket。使用 `socket` 需要一些平台相关的代码，这就是为什么许多程序员更喜欢使用 `Socket` 模块，该模块定义了许多在所有平台上都适用的标准常量。

创建基于 socket 的客户端和服务器的最简单方法是使用 `IO::Socket` 模块，该模块由 Graham Barr 编写，从 Perl 5.004 开始随 Perl 发行版一同提供。该模块定义了一个对象类，使得 socket 编程比使用 `socket` 或 `Socket` 简单得多。`IO::Socket` 支持两种不同类型的 socket，一种用于网络通信（`IO::Socket::INET`），另一种用于本地计算机（`IO::Socket::UNIX`）。

### 10.2.2 使用 socket 的服务器

基于 socket 的服务器类似于从命名管道读取数据的程序：它等待接收连接，在连接到达之前一直处于阻塞状态。一旦连接建立，socket 就提供了一个双向接口，客户端和服务器可以通过该接口进行通信。

与匿名管道一样，客户端和服务器可能会发生死锁，即双方都在等待对方发送数据。因此，建立一个协议来描述每台计算机何时必须发送、何时必须监听是非常重要的。互联网上使用的基于 socket 的协议（如 SMTP、FTP 和 HTTP）都包含了这样的约定，从而消除了死锁的可能性。

下面是一个简单的服务器，它向连接的客户端返回当前日期和时间：

```
#!/usr/bin/perl
# filename: socket-server.pl

use strict;
use warnings;
```



## 10.2 网络通信 295

```perl
use IO::Socket;

# Create the server socket
my $socket = IO::Socket::INET->new(Proto => "tcp",
                                LocalPort => 5555,
                                Listen => SOMAXCONN,
                                Reuse => 1);

print STDERR "Starting server...\n";

# Accept incoming connections
while (my $client = $socket->accept())
{
    # Read one line from the client
    my $buffer = <$client>;

    print STDERR qq|Received: "$buffer"\n|;

    # Get the current date
    my $date = localtime time;

    # Send something to the client
    print $client "Hello from the server on $date!\n";

    close $client;
}

print STDERR "Shutting down server...\n";
```

这个示例首先创建了一个 `IO::Socket::INET` 的新实例。构造函数接收约十几个命名参数，其中四个在上述程序中被赋值：

-   Proto 可以设置为 tcp 或 udp，用于指定应使用哪种协议。
-   LocalPort 描述了服务器所在的端口。Unix 系统传统上将前 1024 个端口限制为 root 用户使用，将 65535 之前的所有其他端口留给其他应用程序。为每个应用程序选择一个唯一的端口号，以避免潜在的冲突或混淆。本服务器使用 5555。
-   Listen 指出在处理当前连接时，有多少个传入连接应该被强制等待。办公室电话系统只能对有限数量的呼叫者说“请稍候——您的通话对我们很重要”；在处理 socket 时，Listen 设置了该最大数量。我们使用 `IO::Socket` 定义的常量 SOMAXCONN 来使用系统的最大值。
-   Reuse 当设置为非零值时，表示在当前客户端-服务器连接关闭后，系统可以立即使用该 socket。通常，一个关闭的 socket 必须保持关闭状态一段时间（在 Linux 下为两分钟）才能处理新连接。

一旦 socket 被创建，服务器通过调用 `accept` 等待传入连接。`accept` 会阻塞直到新连接到达，返回一个 `IO::Socket::INET` 实例或 `undef`。

一旦连接建立，`$client` 就像一个双向文件句柄一样工作。服务器可以使用 `print` 向 `$client` 发送数据，并可以使用 `read` 或 `<>` 从中检索数据。在之前的示例中，服务器检索了一行文本，发送了一个预设响应，然后关闭了连接。

### 10.2.3 使用 socket 的客户端

前面给出的代码演示了如何编写一个简单的基于 socket 的服务器。编写客户端与之类似，主要区别在于不需要调用 `accept`。

下面的示例客户端连接到一个服务器，并向其发送一行简短的文本。假设服务器会返回一些内容，客户端将其读取并打印。当此次交换结束时，客户端关闭连接并退出，从而让服务器能够接待另一个程序：

```perl
#!/usr/bin/perl
# filename: socket-client.pl

use strict;
use warnings;
use IO::Socket;

# Create the socket
my $socket = IO::Socket::INET->new(Proto => "tcp",
                                 PeerAddr => "www.coreperl.com",
                                 PeerPort => 5555)
    or die "cannot connect: $! ";

# Get the current date
my $date = localtime time;

# Send some data to the server
print $socket "Hello from the client on $date!\n";

# Retrieve some data from the server
print while (<$socket>);
```

这段代码创建了一个 `IO::Socket::INET` 实例，并指定了 Proto 关键字。然而，客户端还必须使用 `PeerAddr` 和 `PeerPort` 关键字指定服务器运行的 IP 地址和端口。`PeerAddr` 可以是主机名或 IP 地址，例如 www.lerner.co.il 或 212.29.241.229。

### 10.2.4 客户端示例：Finger

`IO::Socket` 可用于创建任意复杂程度的客户端和服务器。作为一个例子，我们将看一个 finger 客户端，老一代的互联网用户可能还记得在万维网主页出现之前的那个时代。

Finger 协议很简单：客户端连接到知名端口 79 上的服务器，并发送一个用户名。服务器通过打印有关该用户的信息来响应，有时还包括其登录时间的统计数据和系统详情。

以下是 `finger.pl` 的代码，这是一个简单的 finger 客户端：

```perl
#!/usr/bin/perl
# filename: finger.pl

use strict;
use warnings;
use IO::Socket;

# Iterate over the arguments
foreach my $input (@ARGV)
{
    # Grab the user's input
    my ($username, $servername) = split /@/, $input;

    # Give empty variables a default value
    $username = $username || "";
    $servername = $servername || "localhost";

    # Create the socket
    my $socket = IO::Socket::INET->new(Proto => "tcp",
                                       PeerAddr => $servername,
                                       PeerPort => 79)
        or die "cannot connect: $! ";

    # It is traditional to print the hostname in brackets
    print "[$servername]\n";

    # Send some data to the server
    print $socket "$username\n";

    # Retrieve some data from the server
    print while (<$socket>);
}
```

Finger 客户端传统上允许通过将用户名留空来了解一台主机。反之，程序也可以将主机名留空，在这种情况下，它默认为调用客户端的计算机。

### 10.2.5 服务器示例：HTTP

`IO::Socket` 也可以用来创建一个简单的服务器。在这种情况下，服务器将实现 HTTP（万维网上广泛使用的超文本传输协议）的一个小子集。

服务器将接收一个单行请求。请求以关键字 GET 开始，随后是空格，并以要返回的文件名结束。服务器的响应将是该文件的内容——或者在发生错误的情况下，是一条指示发生了什么的错误消息。

为了避免用户检索任意文件的风险，服务器会在每个请求的开头添加一个目录名。以下是 `httpd.pl`（一个简单的 Web 服务器）的一种可能实现：

```perl
#!/usr/bin/perl
# filename: httpd.pl

use strict;
use warnings;
use IO::Socket;

# Set the directory prefix
my $dir_prefix = "/usr/local/apache/htdocs/";

# Create the server socket
my $socket = IO::Socket::INET->new(Proto => "tcp",
                                    LocalPort => 8080,
                                    Listen => SOMAXCONN,
                                    Reuse => 1)
    or die "Error opening socket: $! ";

# Accept incoming connections
while (my $client = $socket->accept()) {

    # Grab the request from the client
    my $request = <$client>;

    # Drop the trailing newline
    chomp $request;

    # Split the request into a method and a filename, ignoring
    # anything that might come after it
    my ($method, $filename, $ignore) = split /\s+/, $request;

    # Make sure that the request is GET
    if ($method ne "GET")
    {
        print $client qq{Error!  Unknown method "$method"\n};
    }
    # If we got a GET request, return the
    # file's contents---if it exists
    else
    {
        # Remove leading . and / characters from the filename
        $filename =~ s/^[\/.]+//;

        my $full_filename = $dir_prefix . $filename;

        # Display the file if it exists
        if (open (FILE, $full_filename))
        {
            while (<FILE>)
            {
                print $client $_;
            }
        }
        # Otherwise report an error
        else
        {
            print $client "Error retrieving $filename: $!\n";
        }
    }

    # That's it! Close up, and wait for the next connection
    close $client;
}
```

### 10.2.6 分叉服务器（Forking servers）

我们的服务器一次只能处理一个传入连接。如果在服务一个请求时有新请求到达，新请求必须等待第一个请求结束，这可能需要很长时间。解决这个问题的常用方案是使用 `fork` 为每个传入连接创建一个新的服务器进程。

服务器在 `accept` 之后立即调用 `fork`，创建一个处理客户端连接的子进程。这样父进程就可以自由地继续接收并服务新的客户端连接。

以下是我们简单服务器的一个版本，它在接受传入连接时进行分叉：

```perl
#!/usr/bin/perl
# filename: multi-socket-server.pl
```



 ## 10.2 网络通信

```
use strict;
use warnings;
use IO::Socket;

# Create the server socket
my $socket = IO::Socket::INET->new(Proto => "tcp",
                                  LocalPort => 5555,
                                  Listen => SOMAXCONN,
                                  Reuse => 1);

# Define a subroutine that removes child processes
sub REAPER
{
    # Find out which process exited and exit silently
    my $which_process = wait;

    # Re-install ourselves, in case we are running
    # under a version of Unix that requires it
    $SIG{CHLD} = \&REAPER;
}

# Install the signal handler
$SIG{CHLD} = \&REAPER;

print STDERR "Starting server...\n";

# Accept incoming connections
while (my $client = $socket->accept()) {

    # Fork!
    my $pid = fork();
    die "Cannot fork: $! " unless (defined $pid);

    # The child continues to run
    if ($pid == 0)
    {
        # Read one line from the client
        my $buffer = <$client>;

        print STDERR qq|Received: "$buffer"\n|;

        # Get the current date
        my $date = localtime time;
```

```
# Send something to the client
print $client "Hello from the server on $date!\n";

# Close the socket
close $client;

# The child must exit
exit;
}

# The parent closes the socket and waits for a new connection
close $client;
}

print STDERR "Shutting down server...\n";
```

请注意，这段代码通过在 `SIG{CHILD}` 上安装信号处理程序来避免僵尸进程（参见 4.7.4 节）。

## 10.3 使用 Internet 协议

TCP/IP 是 Internet 上所有通信的基础。但复杂的应用程序需要更高层次的应用层协议才能正常运行。幸运的是，Internet 上有许多这样的标准协议，包括 FTP（用于文件传输）和 SMTP（用于发送电子邮件）。更好的是，Perl 标准发行版和 CPAN 中的模块（参见 1.6 节）使 Perl 程序能够轻松使用这些协议进行通信。本节简要介绍一些处理这些协议的模块。

### 10.3.1 Net::FTP

FTP 允许两台计算机通过套接字交换文件。FTP 采用一种无限循环的请求–响应配对模式工作，其中客户端发送请求，服务器返回响应。根据请求的不同，响应可能是文件内容、目录列表或错误消息。当客户端请求终止连接时，套接字被关闭。

要打开 FTP 连接，我们首先调用构造器 `new`，将 FTP 服务器的主机名作为参数传递给程序应连接的服务器。如果连接失败，`new` 返回 `undef` 并将错误消息放入 `$@`。

一旦创建了 `Net::FTP` 的实例，就可以使用 `login` 方法登录服务器。如果登录成功，我们可以使用 `put` 和 `get` 方法来发送和检索文件。也可以使用 `cwd` 方法切换到不同的目录。

以下程序将本书最新手稿上传到一个网站，我的编辑们可以从该网站获取它：

```
#!/usr/bin/perl
# filename: create-distribution.pl

use strict;
use warnings;
use Net::FTP;

$| = 1;

my $directory = "/coreperl-www/book/";

# Now that we have done all of the dirty work, let's upload
# these files to the right place
my $ftp = Net::FTP->new("www.lerner.co.il");

die "Cannot login: $@ " unless $ftp;

# Log into the server
$ftp->login("reuven", "******");

# Change to the right directory
$ftp->cwd("/coreperl-www/book/")
    or die qq{Cannot switch to "$directory": $@ };

# Change to binary transfer mode
$ftp->binary;

# Turn on hash marks
$ftp->hash(1);

foreach my $filename ("$tarfile.gz", "$psfile.gz", "$dvifile.gz")
```

```
{
    print "About to upload $filename to $directory.\n";
    $ftp->put($filename);
    print "Done.\n";
}

$ftp->quit;
```

### 10.3.2 Telnet

许多计算机允许用户使用 Telnet 协议远程登录。Telnet 对系统管理员特别有用，因为它允许从世界任何地方完全控制一台系统。可从 CPAN 获取的 `Net::Telnet` 模块由 Jay Rogers 编写，使 Perl 程序能够使用 Telnet 登录到远程计算机。

可以使用 `new` 构造器创建 `Net::Telnet` 的实例。`new` 的众多可选参数之一是 `Timeout`，它指示在放弃之前应等待连接 Telnet 服务器多长时间。

创建新对象后，使用 `open` 和 `login` 方法连接到服务器并创建交互式会话。完成后，可以使用 `cmd` 方法向远程服务器发送命令。`cmd` 返回从命令返回的文本字符串列表。然后可以分析、打印、保存到文件或丢弃这些字符串。

以下是一个示例程序，使用 `Net::Telnet` 在远程计算机上运行 `finger` 命令：

```
#!/usr/bin/perl
# filename: finger-via-telnet.pl

use strict;
use warnings;
use Net::Telnet;

# Set the username and password
my $username = "reuven";
my $password = "XXXXX";

# Create the session
my $session =
    new Net::Telnet (Timeout => 10);
```

```
# Open the Telnet session to localhost
$session->open("localhost");

# Log in as $username with $password
$session->login($username, $password);

# Send a command, and store its output
# in @result
my @result = $session->cmd("/usr/bin/finger");

# Print out the result
print @result;

$session->close;
```

### 10.3.3 SMTP

SMTP 是 Internet 上电子邮件交换的标准协议。`Net::SMTP` 由 Graham Barr 编写，使 Perl 程序能够使用 SMTP 发送邮件。

要创建 `Net::SMTP` 的新实例，将目标邮件服务器作为参数传递给 `new`：

```
use Net::SMTP;

# Connect to mail.coreperl.com
my $mailhost = 'mail.coreperl1.com';
my $smtp = new Net::SMTP($mailhost)
    or die qq[Cannot connect to "$mailhost"]|;
```

为确保 SMTP 连接不会永远挂起，向 `new` 传递一个名为 `Timeout` 的命名参数。这是在放弃之前等待连接的秒数。

此外，SMTP 要求客户端首先向服务器标识自己。`Hello` 命名参数告诉 `Net::SMTP` 要传递什么值。如果未命名此参数，`Net::SMTP` 会尽其所能进行猜测。

> **核心提示**
>
> 垃圾邮件发送者经常修改他们的 SMTP 客户端来谎报其来源。因此，现代邮件服务器会识别客户端的主机名和 IP 地址，由 DNS（域名系统）报告，用于记录目的。

以下是前述代码的重写版本，包含了 `Timeout` 和 `Hello`：

```
use Net::SMTP;

# Connect to mail.coreperl.com
my $mailhost = 'mail.coreperl.com';

# Try for 30 seconds, then give up
my $smtp = new Net::SMTP($mailhost, Timeout => 30)
    or die qq|Cannot connect to "$mailhost"|;
```

客户端标识自己后，可以使用 `mail` 方法标识发送者，使用 `to` 方法标识接收者，从而向一个或多个接收者发送邮件。然后我们可以通过将消息放入字符串列表中，将该列表传递给 `data` 方法来发送电子邮件。以下是一个程序，将用户选择的文件发送到固定的电子邮件地址。该文件必须包含标准的 SMTP To 和 From 标头，与消息之间用空行分隔：

```
#!/usr/bin/perl
# filename: send-file.pl

use strict;
use warnings;
use Net::SMTP;

# Get the name of the file
print "Enter a filename: ";

my $filename = <>;
chomp($filename);
```

```
# Open the file
open FILE, $filename or die qq|Cannot open "$filename": $! |;

# Get the message contents
my @message = (<FILE>);

# Open a connection to the recipient's SMTP server
my $smtp = new Net::SMTP("mail.coreperl.com",
                       Timeout => 30)
           or die "Cannot connect to mail.coreperl.com";

# Indicate the sender and recipient
$smtp->mail('sendfile@coreperl.com')
     or die "Cannot set sender";

$smtp->to('getfile@coreperl.com')
     or die "Cannot set recipient";

# Send the message
$smtp->data(@message)
     or die "Cannot send message";

# Exit
$smtp->quit;

# Close the file
close FILE;
```

### 10.3.4 使用 Mail::Sendmail 发送邮件

如果你只是想发送电子邮件，你可能更喜欢使用更高级别的模块，例如 Milivoj Ivkovic 编写的 `Mail::Sendmail`，可在 CPAN 上获取。

`Mail::Sendmail` 导出了 `sendmail` 子程序，它接受单个哈希参数。哈希的键对应于电子邮件标头——From、To、Subject 以及用户希望定义的任何其他标头。`Body` 键指向消息正文。

如果 `sendmail` 失败，它返回 FALSE，并将错误消息放入变量 `$Mail::Sendmail::error` 中。完整的日志信息放在 `$Mail::Sendmail::log` 中。这两个变量都不会导出到调用者的包中。



## 10.3 使用互联网协议

### 10.3.5 URL

以下程序将一个文本文件的内容发送至 sendfile@coreperl.com：

```perl
#!/usr/bin/perl
# filename: better-send-file.pl

use strict;
use warnings;
use Mail::Sendmail;

# Get the name of the file
print "Enter a filename: ";

my $filename = <>;
chomp($filename);

# Open the file
open FILE, $filename or die qq|Cannot open "$filename": $! |;

# Slurp the entire file
undef $/;

# Get the message contents
my $message = (<FILE>);

# Close the file
close FILE;

# Send the message
sendmail(From => 'sendfile@coreperl.com',
         To   => 'getfile@coreperl.com',
         Body => $message)
    or die "Cannot send message: $Mail::Sendmail::error";
```

`Mail::Sendmail` 会自动插入一个 Date 头部来指示消息发送的时间，以及关于所发送内容类型的信息。

万维网上的每个文档都由其统一资源定位符（Uniform Resource Locator）或 URL 唯一标识。（URL 有时也被称为 URI，即统一资源标识符。）一个 URL 示例为：

```
http://the-tech.mit.edu/index.html
```

上述 URL 描述了位于计算机 the-tech.mit.edu 上且可通过 HTTP 访问的 `/index.html` 文件。同样地，URL `/pub/gnu/emacs-20.2.tar.gz` 通过 FTP 指向 ftp.gnu.org 上的一个文件：

```
ftp://ftp.gnu.org/pub/gnu/emacs-20.2.tar.gz
```

默认情况下，HTTP 连接通过 80 端口进行。要覆盖此默认设置，请在主机名后添加冒号 (:) 和端口号：

```
http://the-tech.mit.edu:8080/index.html
```

上述 URL 描述了通过 8080 端口从 the-tech.mit.edu 以 HTTP 方式获取的文档 `/index.html`。

### 10.3.6 使用 LWP::Simple 获取文件

处理 HTTP 事务的 LWP 抽象被称为用户代理（user agent）。Web 客户端将其 HTTP 请求发送给用户代理，用户代理再将其转发给相应的 HTTP 服务器。响应返回给用户代理，随后由用户代理提供给调用程序（见图 10.4）。

`LWP::Simple` 是最基础的用户代理，它将其 `get` 子程序导出到调用者的命名空间中。`get` 获取一个 URL 的内容，该 URL 是其必选参数。如果返回文档时出错，`get` 将返回 `undef`。例如：

```perl
use LWP::Simple;

my $url = "http://localhost/index.html";

# Display the contents of the URL, or die trying
print get $url
    || die qq|Error retrieving "$url"\n|;
```

![](img/b133ee9209d599c93683011409378298_329_0.png)

**图 10.4** 用户代理对象代表程序处理 HTTP 请求。程序向其发送一个 `HTTP::Request` 实例，并接收一个 `HTTP::Response` 实例作为返回。连接到 HTTP 服务器的机制由用户代理对象处理。

> **CORE 注意事项**
>
> 上述示例使用 `||` 而非 `or` 是因为它们的优先级不同。使用 `||` 可以保证只有在检索到的文档已定义时才会将其传递给 `print`；否则将调用 `die`。

`getprint` 将 `get` 和 `print` 结合成一个单一方法，将返回的文档显示在 STDOUT 上，或将错误显示在 STDERR 上。例如：

```perl
use LWP::Simple;
my $url = "http://www.perl.com";

# Print the document to STDOUT, or the error to STDERR
my $status = getprint $url;

# Always display the status code
print "Status code: '$status'\n";
```

每个 HTTP 响应都以一个状态码开始，该状态码详细描述了事务的成功或失败。状态码通常是数字，但 Perl 模块 `HTTP::Status`（可在 CPAN 上获取）定义了符号等价物。因此，你可以将 OK 状态码称为 `RC_OK`。同样，“文件未找到”的响应码是 `RC_NOT_FOUND`。

通过从 `HTTP::Status` 导入 `is_error`、`is_server_error` 和 `is_client_error`，程序可以判断请求是否被成功处理。例如：

```perl
use LWP::Simple;
use HTTP::Status qw(is_client_error is_server_error);
my $url = "http://www.perl.com";
my $status = getprint $url;

# Cover server errors
if (is_server_error($status))
{
    print "Server error: $status (", status_message($status), ")\n";
}

# Cover client errors
elsif (is_client_error($status))
{
    print "Client error: $status (", status_message($status), ")\n";
}

# Cover non-client, non-server errors (which should not exist)
else
{
    print "Misc error: $status (", status_message($status), ")\n"
        if is_error($status);
}
```

`LWP::Simple` 还提供了 `getstore` 子程序，用于将 URL 的内容保存到磁盘。与 `getprint` 一样，`getstore` 返回检索文件时收到的 HTTP 状态码。例如：

```perl
use LWP::Simple;
my $url = "http://www.perl.com";
my $filename = "perl-home-page.html";
my $status = getstore ($url, $filename);

# Ignore "OK" status, which is 200
print "Status code: $status\n" unless ($status == RC_OK);
```

### 10.3.7 HTML

Web 上的大多数文档是用 HTML（超文本标记语言）编写的。每个 HTML *标签*（tag）描述文档的不同部分。

例如，这是一个简单的 HTML 文档：

```html
<HTML>
<Head><Title>Hello!</Title></Head>

<Body>
<H1>Hello!</H1>

<P>This is a paragraph.</P>

<P>This paragraph contains a
   <a href="http://www.example.com/">link</a>.</P>

<P>Here is an image: <img src="foo.png"></P>

</Body>
</HTML>
```

该文档包含了初学者 Web 作者所需的大部分标签。大多数标签成对出现，由一个开标签（例如 `<HTML>`）和一个闭标签（例如 `</HTML>`）包围指定文本。标题有六种类型，从 `<H1>` 到 `<H6>`。段落用 `<P>` 和 `</P>` 标签标记。

许多标签具有 *属性*（attributes），即影响标签行为的名称-值对。例如，超链接使用锚点标签（`<a>` 和 `</a>`）创建，其中目标 URL 由 `href` 属性标记。`<img>` 标签用于将图像导入文档，它接收一个 `src` 属性。

在上述示例中，单词 "link" 是超文本。点击它会将用户带到 URL http://www.example.com。直到浏览器尝试跟随该链接时，才会检查 URL 的准确性。

为了显示字面上的 `<` 和 `>` 字符，HTML 提供了 *实体*（entities）。每个实体以 `&` 开始，以 `;` 结束，中间有一个唯一代码。标准 HTML 实体包括 `&gt;`（代表 `>`）、`&lt;`（代表 `<`）和 `&amp;`（代表 `&`）。还有数十个其他标准实体，用于编写欧洲语言的 HTML 格式页面。

### 10.3.8 使用 LWP 解析 HTML

许多客户端 Web 程序不仅从 Web 检索文档，还分析其结构和内容。LWP 附带了几个在这方面有所帮助的模块。

最有用的是 `HTML::LinkExtor`，它是一个对象类，用于解析 HTML 文档中的链接（即 `<img>` 和 `<a>` 标签）。

`HTML::LinkExtor` 的构造函数需要一个参数：一个指向子程序的引用（称为 *回调函数* callback），该函数在处理文档中的每个链接时会被调用一次。例如：

```perl
my $parser = HTML::LinkExtor->new(\&callback);
```

以下程序解析一个 HTML 文件的链接，并显示标签及其属性：

```perl
#!/usr/bin/perl
# filename: simple-extract.pl

use strict;
use warnings;
use LWP::Simple;
use HTML::LinkExtor;

# Get the URL from the command line
my $url = $ARGV[0];

# Retrieve the URL, or die trying
my $text = get($url)
    or die qq|Cannot retrieve "$url"|;

# Create the parser
my $parser = HTML::LinkExtor->new(\&callback);

# Parse the document, invoking callback on each HTML tag
$parser->parse($text);

sub callback
{
    # Get the tag type
    my $tag = shift;

    # Get the hash of attributes
    my %attributes = @_;

    # Print information on the screen
    print "$tag:\n";

    foreach my $key (sort keys %attributes)
    {
        print "\t$key: $attributes{$key}\n";
    }
}
```

`callback` 由解析器在处理每个标签时调用一次，它接收两个参数：一个包含标签名称的标量，以及一个包含属性名称-值对的哈希。如前一个程序所示，我们可以使用这些信息来显示关于标签的信息，或根据其内容做出决定。

### 10.3.9 更高级的用户代理

如果需要比 `LWP::Simple` 提供更细粒度的 HTTP 事务控制，请改用 `LWP::UserAgent` 类。`LWP::UserAgent` 要求对 HTTP 有更深入的理解，但提供了更多自定义机会。

正如 10.2.5 节中的示例 HTTP 服务器所演示的，一个 HTTP 请求由一个动作（称为请求方法）和随后的一个文件名组成。现代版本的 HTTP 还会指示支持的最高版本号，用斜杠将 HTTP 和版本号分开。最简单且最常用的请求方法是 GET，它仅由一个 URL 组成。例如：

```
http://the-tech.mit.edu/index.html
```

LWP 使用对象来描述此请求，通过 `HTTP::Request` 的一个实例。一旦使用 `new` 创建，请求对象就可以传递给 `LWP::UserAgent` 的实例：

```perl
use LWP::UserAgent;
use HTTP::Request;

# Create the request
my $request =
    new HTTP::Request("GET", "http://www.lerner.co.il");
```



## 11.2 什么是关系型数据库？

*数据库*是一种能够灵活、高效、安全地存储和检索数据的程序。关系型数据库通过将所有内容放置在二维表中来实现这一点。每条记录是表中的一行，每个交叉的列描述要存储的不同类型和长度的数据。

一个表可以包含零个、一个或无限多行，每行代表一条记录。相比之下，列在创建表时就已经定义——尽管以后可以更改列，但修改表时的自由度要小于创建表时。

大多数数据库包含不止一个表，在多个表的相似字段之间建立连接，或称为*关系*。事实上，关系型数据库之所以流行，很大程度上是因为它们能够存储一次数据，然后多次引用。关系使得确保数据的完整性和一致性变得容易。

与许多现代程序一样，数据库分为客户端和服务器。数据库客户端创建并提交查询，而数据库服务器接收、处理和执行查询。几乎任何程序都可以成为数据库客户端——图形用户界面、Web服务器或股票交易应用程序。

本书中的示例使用PostgreSQL，这是一个可从 http://www.postgresql.org/ 获取的开源数据库。多年来，PostgreSQL已证明自己是快速、安全和可靠的，并且包含了大多数标准SQL功能。本书中的代码专为PostgreSQL设计并经过测试，但它也应该能在其他系统（如Oracle或Sybase）上运行，只需稍作修改。PostgreSQL网站上的文档描述了如何在各种操作系统上安装数据库客户端和服务器。

## 11.3 SQL简介

数据库客户端用SQL向数据库服务器发送查询。SQL是一种数据操纵语言，而非编程语言，这意味着SQL通常位于可执行程序内部。SQL查询的结果是一个表，包含代表数据库服务器对查询响应的列和行。

### 11.3.1 创建表

由于关系型数据库中的所有信息都存储在表中，使用RDBMS时的第一个逻辑步骤就是创建一个或多个表。接下来，我们用数据填充表。最后，我们向数据库服务器查询我们的数据。

**CORE 注释**

在数据库世界中，查询指的是我们发送到数据库的任何命令。查询允许我们修改数据库，以及检索有关数据库的信息。本书有时会使用command一词来替代query。

我们的第一步是创建一个数据库，我们的表将存放在其中。（数据库服务器通常可以同时处理多个数据库。每个数据库然后包含许多表。）PostgreSQL附带了一个命令行createdb工具；通过输入createdb coreperl，我们可以创建coreperl数据库。（如果在创建此数据库时遇到错误，请阅读PostgreSQL手册中的"入门"部分。）

创建coreperl数据库后，我们可以使用交互式psql工具来处理它。我们在psql中输入的任何SQL查询都会发送到数据库服务器，服务器返回的任何结果都会显示在屏幕上。分号告诉psql我们已经完成查询输入。

要创建表，我们在SQL中使用CREATE TABLE命令。例如，以下代码创建一个名为AddressBook的新表，包含五个可以包含文本数据的列：

```
CREATE TABLE AddressBook
(
    first_name    TEXT,
    last_name     TEXT,
    address       TEXT,
    phone_number  TEXT,
    fax_number    TEXT
)
;
```

数据库表中的每一列都有自己的数据类型。在AddressBook中，每一列的类型都是TEXT。

**CORE 方法**

本书将SQL关键词用大写表示，表名用首字母大写（InitialCaps），列名用小写。PostgreSQL本身忽略表名、列名和数据类型的大小写。

**CORE 注释**

分号不是查询本身的一部分，这就是为什么我们在本书中将它单独打印在一行。在psql之外，以分号结束查询是一个语法错误。

现在我们使用INSERT命令向AddressBook中插入一行新数据。INSERT通常需要两组参数——逗号分隔的列列表和逗号分隔的值列表。例如：

```
INSERT INTO AddressBook
(first_name, last_name, address, phone_number, fax_number)
VALUES
('Abraham', 'Lincoln', '1600 Pennsylvania Ave.', '202-555-1212',
'202-555-1212')
;
```

**CORE 注释**

非数值必须用单引号括起来。要在字符串中包含'，需要将其双写。

### 11.3.2 NULL

由于我们没有另行指定，AddressBook中的所有列都是可选的。如果我们没有向可选列中输入数据，我们就说它包含NULL。NULL与任何其他值都不同，包括0和空字符串。与Perl的undef不同，SQL永远不会将NULL视为FALSE。

NULL是数据库世界中必要的恶。虽然它很有用，但它使查询的逻辑复杂化，并降低了表的效率。因此，你应该尽可能多地定义列来禁止NULL值

在你的 `CREATE TABLE` 查询中包含 `NOT NULL` 关键字。对于允许 `NULL` 的列，应该显式地包含 `NULL` 关键字，而不是依赖于默认行为。

以下对 `AddressBook` 的定义允许 `fax_number` 列为 `NULL` 值（因为有些人没有传真号码），但禁止其他列为 `NULL`：

```
CREATE TABLE AddressBook
(
    first_name    TEXT    NOT NULL,
    last_name     TEXT    NOT NULL,
    address       TEXT    NOT NULL,
    phone_number  TEXT    NOT NULL,
    fax_number    TEXT    NULL
)
;
```

> **CORE Note**

在理论上，你可以在表定义中自由混合使用 `NULL` 和 `NOT NULL` 列。然而，如果将 `NULL` 列定义在最后，某些数据库服务器的运行效率会更高。

## 11.2.3 使用主键

你可以选择性地将某一列指定为表的*主键（primary key）*。与其他列不同，主键在每一行中必须具有唯一值。主键能帮助我们快速且准确地定位并检索行。

`AddressBook` 表的哪一列应该是主键？我们不应该使用 `first_name` 或 `last_name`，因为我们的表中可能会有多个名为 John 或 Smith 的人，而主键会强制该列的值唯一。`phone_number` 同样不合适，因为室友和家人经常共用一个电话号码。

为了避免这类问题，大多数表都会包含一个专门用于充当主键的列。这种“人工”主键使得通过一个单一的 ID 编号就能唯一标识一行，而无需限制表中的其他值。使用人工主键，两个名为 John Smith 的员工之间的区别就如同罗纳德·里根和吉米·卡特一样明显。这就是为什么美国政府在多年前开始使用社会安全号码（Social Security numbers）的原因。它确保了每个公民都能被唯一标识，即使他们搬家或改名。这里是一个包含人工主键的 `AddressBook` 新定义：

```
CREATE TABLE AddressBook
(
    person_id        NUMERIC(5,0)    NOT NULL,
    first_name       TEXT            NOT NULL,
    last_name        TEXT            NOT NULL,
    address          TEXT            NOT NULL,
    phone_number     TEXT            NOT NULL,
    fax_number       TEXT            NULL,

    PRIMARY KEY(person_id)
)
;
```

在这个版本的 `AddressBook` 中，每个人通过 `person_id` 列被唯一标识。（我们将 `person_id` 定义为五位整数，以容纳最多 100,000 位亲密好友。）要向 `AddressBook` 中 `INSERT` 一行，我们修改之前的查询：

```
INSERT INTO AddressBook
    (person_id, first_name, last_name, address, phone_number, fax_number)
VALUES
    (1, 'Abraham', 'Lincoln', '1600 Pennsylvania Ave.', '202-555-1212',
    '202-555-1212')
;
```

## 11.2.4 序列

前一个版本的 `AddressBook` 在理论上可行，但它要求我们的程序跟踪 `person_id`。特别是，我们必须小心，不要插入两个具有相同主键的记录。解决这个问题的一种方案是让数据库服务器使用序列（sequence）来跟踪该值。（某些数据库将其称为标识值 identity values 或自增键 auto incrementing keys。）在 PostgreSQL 中，将序列用作主键最简单的方法是使用 `SERIAL` 数据类型：

```
CREATE TABLE AddressBook
(
    person_id    SERIAL  NOT NULL,
    first_name   TEXT     NOT NULL,
    last_name    TEXT     NOT NULL,
    address      TEXT     NOT NULL,
    phone_number TEXT     NOT NULL,
    fax_number   TEXT     NULL,

    PRIMARY KEY(person_id)
)
;
```

如果我们向 `AddressBook` 中 `INSERT` 一行且不提及 `person_id`，PostgreSQL 会自动分配下一个未使用的整数：

```
INSERT INTO AddressBook
    (first_name, last_name, address, phone_number, fax_number)
VALUES
    ('Abraham', 'Lincoln', '1600 Pennsylvania Ave.', '202-555-1212',
    '202-555-1212')
;
```

## 11.3 SELECT

`SELECT` 是 SQL 的主力军，它允许我们以多种方式从表中检索信息。我们告诉 `SELECT` 我们想要查询哪些表以及一组标准，它将返回一个包含零行、一行或多行的表。

### 11.3.1 简单的 SELECT 查询

你可以通过在 `SELECT` 语句中列出列名，从表中检索一个或多个列：

```
SELECT first_name, last_name
FROM AddressBook
;
```

在我的计算机上，此查询产生以下结果：

```
first_name | last_name
-----------+-----------
Abraham    | Lincoln
(1 row)
```

如果 `AddressBook` 中有 100 行，我们的 `SELECT` 将返回 100 行。你可以通过添加包含一个或多个逻辑测试的 `WHERE` 子句来使查询更具限制性：

```
SELECT first_name, last_name
FROM AddressBook
WHERE last_name = 'Lincoln'
;
```

此查询返回：

```
first_name | last_name
-----------+-----------
Abraham    | Lincoln
(1 row)
```

`WHERE` 子句可以测试除检索列以外的其他列。例如，以下查询比较 `fax_number` 和 `phone_number`，但显示 `first_name` 和 `last_name`：

```
SELECT first_name, last_name
FROM AddressBook
WHERE fax_number = phone_number
;
```

与 Perl 一样，可以使用逻辑 `AND` 和 `OR` 连接条件：

```
SELECT first_name, fax_number
FROM AddressBook
WHERE last_name = 'Lincoln'
AND fax_number = '202-555-1212'
;
```

### 11.3.2 排序行

关系数据库不会按任何特定顺序存储行。如果我们希望 `SELECT` 的结果经过排序，则必须添加 `ORDER BY` 子句。例如，我们可以按 `last_name` 升序排序结果：

```
SELECT first_name, last_name
FROM AddressBook
ORDER BY last_name
;
```

要按降序排序结果，请在列名后附加 `DESC` 修饰符。（同样可以使用 `ASC` 表示升序，尽管很少需要这样做。）

`ORDER BY` 可以根据多个列对行进行排序。例如，我们可以通过以下语句创建一个标准格式的电话簿（其中 Smith, James 排在 Smith, Herbert 和 Smith, John 之间）：

```
SELECT last_name, first_name, phone_number
FROM AddressBook
ORDER BY last_name, first_name
;
```

### 11.3.3 SQL 函数

SQL 提供了多种数学函数，可用于 `SELECT` 查询。例如：

```
SELECT person_id, person_id*2
FROM AddressBook;
;
```

此查询返回一个包含一行一列的表：

| person_id | ?column? |
|-----------|----------|
| 1 | 2 |

(1 row)

如你所见，`SELECT` 返回的每一列都需要一个名称。如果没有名称，PostgreSQL 会自动将其命名为 `?column?`。

关系数据库通常还包含*聚合（aggregate）*函数，它们将多行作为输入并返回单个结果。例如，`COUNT` 返回表中的行数：

```
SELECT COUNT(person_id)
FROM AddressBook
;
```

此查询返回以下结果：

```
 count
-------
     1
(1 row)
```

> **CORE Note**

`COUNT` 不包括 `NULL` 值。

> **CORE Approach**

了解你的关系数据库服务器品牌支持哪些 SQL 函数，并使用这些函数来简化复杂的查询。

### 11.3.4 比较运算符

SQL 包含大量的比较运算符，包括 `=`（等于）、`<>`（不等于）、`<`（小于）和 `>`（大于）。

> **CORE Note**

Perl 使用 `==` 比较数字，使用 `eq` 比较字符串，而 SQL 使用单个 `=` 来比较任何类型的数据。

SQL 的比较运算符不仅适用于文本和数字，还适用于日期。例如，下面的 `Appointments` 表允许我们安排会议。请注意 `meeting_datetime` 列，它使用 PostgreSQL 的 `TIMESTAMP` 来存储日期和时间：

```
CREATE TABLE Appointments
(
    appointment_id     SERIAL      NOT NULL,
    meeting_with       TEXT        NOT NULL,
    meeting_daytime    TIMESTAMP   NOT NULL,
    meeting_notes      TEXT        NOT NULL,

    PRIMARY KEY(appointment_id)
)
;
```

以下查询按时间先后顺序排列日历中的所有预约：

```
SELECT meeting_daytime, meeting_with, meeting_notes
FROM   Appointments
ORDER BY meeting_daytime
;
```

为了获取今天的预约列表，我们可以使用 PostgreSQL 内置函数 `CURRENT_DATE`：

```
SELECT meeting_daytime, meeting_with, meeting_notes
FROM   Appointments
WHERE  meeting_daytime > CURRENT_DATE
AND    meeting_daytime < CURRENT_DATE + 1
ORDER BY meeting_daytime
;
```

我们也可以使用内置的 `BETWEEN` 运算符：

```
SELECT meeting_daytime, meeting_with, meeting_notes
FROM   Appointments
WHERE  meeting_daytime BETWEEN CURRENT_DATE AND (CURRENT_DATE + 1)
ORDER BY meeting_daytime
;
```

## 11.3.5 SQL 正则表达式

用于比较字符串的标准 SQL 运算符是 `LIKE`。`LIKE` 搜索 SQL 正则表达式，非常类似于 Perl 中 `m//` 搜索文本模式。然而，SQL 的正则表达式语法比 Perl 的要有限： %

% 代表零个或多个字符，_ 代表一个字符。（在这两个字符前加上 \ 可将其转义为字面字符，而非元字符。要得到字面的 \，请使用 \\。）

下面的查询检索所有 first_name 列以 J 开头的行的 last_name：

```
SELECT last_name
FROM AddressBook
WHERE first_name LIKE 'J%'
;
```

若要检索 first name 为四个字母、以 J 开头并以 n 结尾的 last_name，请使用：

```
SELECT last_name
FROM AddressBook
WHERE first_name LIKE 'J__n'
;
```

该正则表达式匹配 Joan、Jaon、Jenn 和 John，但不匹配 Jane 或 Ralph。

PostgreSQL 还支持 Unix 风格的正则表达式（类似于第 5 章中描述的模式），使用 ~ 和 ~* 运算符，分别等价于 Perl 的 m// 和 m//i：

```
SELECT last_name
FROM AddressBook
WHERE first_name ~ 'J..n';
```

## 11.3.6 外键

考虑一个用于记录人们社会安全号码的 SocialSecurityNumbers 表：

```
CREATE TABLE SocialSecurityNumbers
(
    number      NUMERIC(9,0)    NOT NULL,
    person_id   INTEGER         NOT NULL    REFERENCES AddressBook,
    PRIMARY KEY(number)
)
;
```

该表在我们的数据库中引入了若干新概念：

- 我们的主键是 `number`，一个九位整数。我们使用标准 SQL `NUMBER` 语法来声明它，这使我们能够指定位数总数（本例中为九位），后跟小数点后的位数（本例中为零）。
- 我们的 `person_id` 列类型为 `INTEGER`，这与 PostgreSQL 用于存储序列的四字节整数值相同。
- `person_id` 只能包含分配给 `AddressBook` 主键的值。我们说 `person_id` 是 `AddressBook` 的一个*外键*。外键确保了我们数据库的完整性；我们不可能在 `SocialSecurityNumbers` 中拥有一个不对应于 `AddressBook` 中某条记录的条目。

现在让我们向 `SocialSecurityNumbers` 中插入一行：

```
INSERT INTO SocialSecurityNumbers
    (number, person_id)
VALUES
    (123456789, 1)
;
```

> **CORE 提示**
> 如果 `AddressBook` 中没有记录的 `person_id` 为 1，则此 `INSERT` 将失败。

## 11.4 连接

关系数据库之所以流行，很大程度上是因为我们可以方便地连接两个或多个表中的数据。这种动态组合数据的能力非常强大且灵活，使您能够以多种方式分析和检索数据。

例如，我们可能想要检索具有特定社会安全号码的用户的名和姓。我们可以通过使用共同的 person_id 列将 AddressBook 和 SocialSecurityNumbers 表连接起来实现这一点，从 AddressBook 中检索 first_name 和 last_name，并在 SocialSecurityNumbers 中使用 number。如下面的查询所示，我们可以通过用表名和 . 字符作为列名前缀来引用不同表中的列：

```
SELECT AddressBook.first_name, AddressBook.phone_number
FROM AddressBook, SocialSecurityNumbers
WHERE SocialSecurityNumbers.number = 123456789
  AND AddressBook.person_id = SocialSecurityNumbers.person_id
;
```

我们可以在 FROM 子句中为每个表取一个昵称，使查询更易读：

```
SELECT A.first_name, A.phone_number
FROM AddressBook A, SocialSecurityNumbers S
WHERE S.number = 123456789
  AND A.person_id = S.person_id
;
```

# CORE 提示

如果去掉上述查询的最后一行，PostgreSQL 将创建 AddressBook 和 SocialSecurityNumbers 的*笛卡尔积*，将一张表中的每一行与另一张表中的每一行匹配。这有双重缺点：既会产生错误的结果，又会消耗比必要更多的内存和处理器时间。通常可以通过检查 FROM 子句中的每个表是否在 WHERE 子句中有比较对象来避免此问题。

## 11.5 更新和删除

要更改现有信息，请使用 UPDATE 命令，指定一个表以及逗号分隔的名称-值对列表：

```
UPDATE AddressBook
SET    first_name = 'Thomas',
       last_name  = 'Jefferson'
WHERE  number     = 929602000
;
```

> **CORE 提示**
> 始终在 UPDATE 查询中包含 WHERE 子句！如果没有 WHERE 子句，此 UPDATE 会将每一行都更改为 Thomas Jefferson。

DELETE 命令用于从表中删除行，同样应仅与 WHERE 子句一起使用：

```
DELETE FROM AddressBook
WHERE person_id = 987654321
;
```

要删除整个表（包括表的定义），请使用 DROP TABLE 命令：

```
DROP TABLE AddressBook;
```

> **CORE 警告**
> UPDATE、DELETE 或 DROP TABLE 命令无法撤销。

## 11.6 索引

当 SELECT 查询包含简单的 WHERE 子句时，数据库服务器必须在表中搜索指定的值。在大型表中，此类搜索可能需要很长时间。我们可以通过在将要搜索的列上创建索引来加快速度。

在 PostgreSQL 中，CREATE INDEX 在表的列上创建索引。例如：

```
CREATE INDEX first_name_index ON AddressBook (first_name);
```

此查询在 AddressBook 的 first_name 上创建一个名为 name_index 的索引。每次插入或修改行时，数据库服务器都会更新索引，跟踪哪些行包含哪些 first_name 值。

如果索引能如此显著地加快比较速度，为什么默认不建立索引呢？答案是效率问题：每次存储或修改索引列时，数据库服务器必须同时更新表和索引。由于并非系统中每个列都值得承担这一开销，数据库管理员必须决定哪些列值得建立索引。

## 11.7 Perl 与数据库

Perl 程序长期以来一直能够充当数据库客户端，但近年来 Perl 数据库程序员得到了 DBI 的巨大推动，DBI 是主要由 Tim Bunce 编写的 Perl 数据库接口。

DBI 使得编写一个可与任何品牌数据库配合工作的程序成为可能。事实上，DBI 使编写从一个服务器读取数据并写入另一个服务器的程序变得容易。如果您的组织从一种数据库品牌切换到另一种，现有的 Perl 程序只需进行最少的更改即可工作。

### 11.7.1 DBI，Perl 数据库接口

从 CPAN 安装 DBI 后（参见第 1.6 节），您的程序可以像使用任何其他模块一样使用它：

```
use DBI;
```

然而，DBI 本身并不能做太多事情。相反，它充当 Perl 与特定数据库驱动程序（即 DBD）之间的代理。使用 DBI 需要针对您正在使用的特定数据库服务器的 DBD 模块。每种主要数据库服务器的 DBD 都可以从 CPAN 获取。例如，PostgreSQL 的 DBD 称为 DBD::Pg，Oracle 的 DBD 是 DBD::Oracle。

### 11.7.2 连接数据库

使用 DBI 的大多数工作是通过两个对象完成的。第一个是*数据库句柄*，代表与数据库服务器的连接。程序在其生命周期中通常只创建一个数据库句柄（传统上称为 $dbh）。

此外，每个 SQL 查询都有自己的*语句句柄*，传统上称为 $sth。$sth 用于提交查询以及检索查询的任何结果。在程序的生命周期中重用 $sth 是很常见的。

$dbh 由 DBI->connect 返回，该方法连接到数据库服务器。尽管 DBI->connect 在所有平台上都是可移植的，但其参数的数量和格式几乎完全取决于您正在连接的数据库服务器。DBI->connect 的第一个参数通常是一个以 dbi: 开头的文本字符串，后跟要使用的特定 DBD 的名称。之后，您可能需要指定用户名、密码、端口号或服务器名称。

例如，程序可以通过以下方式连接到 coreperl PostgreSQL 数据库：

```
use DBI;

my $username = 'reuven';
my $password = '';
my $dbh = DBI->connect("DBI:Pg:dbname=coreperl", $username, $password);
```

执行此代码后，$dbh 将是数据库句柄对象（表示成功）或 undef（表示失败）。DBI 始终将错误消息放在 $DBI::errstr 中，允许您按如下方式捕获错误：

```
use DBI;

my $username = 'reuven';
my $password = '';
my $dbh = DBI->connect("DBI:Pg:dbname=coreperl", $username, $password) ||
    die "Error connecting: '$DBI::errstr'";
```

要断开与数据库的连接，请使用 $dbh->disconnect 方法：

```
$dbh->disconnect();
```

### 11.7.3 属性

$dbh 和 $sth 具有*属性*，可作为与程序进行额外通信的渠道。某些属性是只读的，而其他属性则可读可写。某些属性仅适用于 $dbh，其他仅适用于 $sth，还有一些同时适用于两个句柄。



 ## 11.7.4 AutoCommit、PrintError 和 RaiseError

三个属性——AutoCommit、PrintError 和 RaiseError——提供了对 DBI 行为的大量控制。

AutoCommit 可能是三者中最重要的，因为它指示 DBI 是否应在每次查询执行时立即提交。

现代关系型数据库最重要的特性之一是能够将多个查询组合成一个"全有或全无"的单一组合，称为*事务*。没有事务，你将永远无法可靠地执行先 SELECT 再 UPDATE 的操作：其他人的查询可能在 SELECT 之后、UPDATE 之前执行，从而使你的 SELECT 结果变得毫无意义。幸运的是，事务是每个专业数据库的组成部分，它将客户端程序彼此隔离，并确保断电不会使表处于半更新的状态。有了事务，银行可以从一个账户向另一个账户转账，而无需担心中途断电导致资金丢失。

如果 AutoCommit 为 FALSE，你就有机会创建一个包含多个查询的事务。在最后一个查询之后，你的程序必须调用 `$dbh->commit()` 来提交更改，或调用 `$dbh->rollback()` 来将数据库恢复到事务开始之前的状态。相比之下，将 AutoCommit 设置为 TRUE 意味着 DBI 将把每个查询视为独立的事务，隐式调用 `$dbh->commit()`。

AutoCommit 的默认值为 TRUE，但 DBI 文档强烈建议程序员在 `DBI->connect()` 中为其设置显式值。对于不支持事务的数据库（如 MySQL），将 AutoCommit 设置为 TRUE 以外的值会导致致命的运行时错误。

另外两个有用的属性 PrintError 和 RaiseError，使得调试使用 DBI 的 Perl 程序更加容易。如果设置了 PrintError，DBI 错误将被捕获并发送到 Perl 的内置 warn 函数。

RaiseError 的工作方式类似，不同之处在于它将 DBI 发送到 die，导致致命错误。这看起来像是制造混乱的"配方"，每当数据库错误发生时程序就会退出。然而，设置 RaiseError 的程序通常会在 eval 块内捕获 DBI 方法调用，在每次方法调用后检查 $@ 的值。如果 $@ 为 TRUE，程序可以优雅地终止。有关此技术的完整描述，请参阅 perldoc DBI。

## 11.8 简单的 DBI 程序

本节介绍编写使用 DBI 的程序的基础知识，使用数据库来存储持久数据。

### 11.8.1 插入数据

将数据插入数据库表涉及三个步骤：连接到数据库、准备查询和执行 INSERT。每个步骤对应一个 DBI 方法，如本程序所示：

```
#!/usr/bin/perl
# filename: dbi-insert.pl

use strict;
use warnings;
use DBI;

# Connect to the database
my $username = 'reuven';
my $password = '';
my $dbh = DBI->connect("DBI:Pg:dbname=coreperl", $username, $password,
                        {'AutoCommit' => 1, 'PrintError' => 1}) ||
    die "Error connecting: '$DBI::errstr'";

# What data will we INSERT?
my $first_name = 'Franklin';
my $last_name = 'Roosevelt';
my $address = '1600 Pennsylvania Avenue, Washington DC';
my $phone_number = '202-555-1234';
my $fax_number = '202-555-1235';

# Create the SQL query
my $sql = "INSERT INTO AddressBook ";
$sql .= "(first_name, last_name, phone_number, address, fax_number) ";
$sql .= "VALUES (?, ?, ?, ?, ?) ";

# Prepare the statement
my $sth = $dbh->prepare($sql) ||
    die "Error preparing: $DBI::errstr";

# Execute the statement
$sth->execute($first_name, $last_name, $phone_number, $address, $fax_number) ||
    die "Error executing: $DBI::errstr";

# Indicate success
print "Successfully inserted $first_name $last_name into AddressBook!\n";

# Finish with the statement
$sth->finish;

# Disconnect from the database
$dbh->disconnect;
```

此程序连接到本地计算机 PostgreSQL 服务器上的 coreperl 数据库。成功连接后，我们创建一个 INSERT 查询作为 $sql。然而，我们的查询不包含合法的值：相反，我们放了一组用逗号分隔的无引号问号（?），在 DBI 中称为占位符。使用占位符有许多优势，其中最主要的是 Perl 会自动为我们引用非数值数据。

在使用 $sth->execute() 执行查询时，我们用值替换占位符。该方法的第一个参数赋给第一个占位符，第二个赋给第二个占位符，以此类推。如果占位符的数量与 $sth->execute() 的参数数量不匹配，Perl 将以致命错误退出。

> **CORE 方法**
> 
> 占位符使得准备一次 SQL 语句并使用不同的值多次执行成为可能。这比每次准备和执行查询要快得多，特别是当你的数据库缓存查询时。

$sth->execute() 返回 undef 表示查询执行失败。如果成功，我们的程序在退出前会关闭 $sth 和 $dbh。

### 11.8.2 查询行

SELECT 的工作方式与 INSERT 类似，不同之处在于我们必须检索并解析服务器对查询的响应。我们可以以多种形式检索该响应，包括数组、数组引用和哈希。例如，以下程序按字母顺序显示 AddressBook 中所有条目的名字和电话号码：

```
#!/usr/bin/perl
# filename: dbi-select.pl

use strict;
use warnings;
use DBI;

# Connect to the database
my $username = 'reuven';
my $password = '';
my $dbh = DBI->connect("DBI:Pg:dbname=coreperl", $username, $password,
                        {'AutoCommit' => 1, 'PrintError' => 1}) ||
    die "Error connecting: '$DBI::errstr'";

# Now that we have connected, create the query
my $sql = "SELECT first_name, phone_number ";
$sql .= "FROM AddressBook ";
$sql .= "ORDER BY first_name ";

# Prepare the statement
my $sth = $dbh->prepare($sql) ||
    die "Error preparing: $DBI::errstr";

# Execute the statement
my $result = $sth->execute ||
    die "Error executing: $DBI::errstr";

# Iterate through resulting rows
while (my $rowref = $sth->fetchrow_arrayref)
{
    my ($name, $phone) = @{$rowref};
    print "$name\t\t$phone\n";
}

# Finish with the query
$sth->finish;

# Disconnect from the database
$dbh->disconnect;
```



## 11.9 结论

本代码中的新方法是 `fetchrow_arrayref`，其工作方式类似于 `<>`（参见第 9.1.1 节）。每次调用时，`fetchrow_arrayref` 会从我们的 `SELECT` 语句中返回下一行未读取的数据，如果没有更多行则返回 `undef`。在每次迭代中，我们将返回的行赋值给数组引用 `$rowref`。在 `while` 循环体内，我们解引用 `$rowref`，并将各个字段赋值给词法变量，然后按照我们所需的格式将它们打印到屏幕上。DBI 将 `NULL` 表示为 `undef`，因此对于任何定义为 `NOT NULL` 的列，你可能需要使用 `defined` 进行检查。

`fetchrow_arrayref` 并非从数据库中检索行的唯一方法，但它是效率最高的。例如，`fetchrow_array` 的工作方式与 `fetchrow_arrayref` 类似，但返回的是一个数组。

另一种检索方法是 `fetchrow_hashref`，它将返回的行放入一个哈希引用中，以列名作为键。例如，以下是上一个程序中的 `while` 循环，改写为使用 `fetchrow_hashref`：

```
while (my $rowref = $sth->fetchrow_hashref)
{
    print "$rowref->{first_name}\t\t$rowref->{phone_number}\n";
}
```

虽然 `fetchrow_hashref` 使程序更具可读性，但其速度明显慢于其他检索方法。

本章内容覆盖范围相当广泛。我们特别讨论了：

- 什么是关系型数据库，以及为什么有人会想要使用它，
- 如何使用 SQL 操作数据库表，
- Perl 的 DBI 如何让我们使用一组通用的对象和方法与数据库通信，
- 如何在 Perl 程序中嵌入 SQL，以及
- 如何在应用程序中使用 DBI 向数据库 `INSERT` 和 `SELECT` 数据。

下一章将描述如何以更高级的方式使用这些技术——例如，作为对象的后端，或用于创建复杂的查询。

# 构建数据库应用程序

## 本章主题

- 数据库设计
- 创建应用程序
- 调试 DBI

## 第 12 章

上一章介绍了关系型数据库，包括 SQL 和 Perl 的 DBI 模块。在本章中，我们将使用这些工具创建一套数据库应用程序。

在此过程中，我们将研究数据库设计，它（如同软件设计一样）是编程过程中一个关键但常被忽视的部分。我们特别讨论*规范化*，它能在提高数据库效率和灵活性的同时，减少出错的可能性。

我们要编写的应用程序将巩固我们在前一章讨论的技术，同时引入新的 SQL 数据类型和 DBI 方法。我们将仔细研究 `trace` 方法，它能让我们快速轻松地调试 SQL 查询。

在本章结束时，你应该理解编写与数据库交互的程序的基本流程，包括如何设计表以及调试最终生成的程序。

## 12.1 数据库设计

一家书店要求我们对其库存进行计算机化管理。我们将在 PostgreSQL 中构建书店的数据库，并使用 Perl 编写允许我们操作数据库的应用程序。

编写数据库应用程序的第一步始终是构建表。本节将演示一个简单的设计过程，涉及几乎所有数据库应用程序都会遇到的问题。

### 12.1.1 Books 表

由于我们的商店需要跟踪书籍，让我们创建一个 `Books` 表，其中每一行代表一本书：

```
CREATE TABLE Books
(
    book_id         SERIAL       NOT NULL,
    isbn            TEXT         NOT NULL,
    title           TEXT         NOT NULL,
    author          TEXT         NOT NULL,
    publisher       TEXT         NOT NULL,
    num_pages       NUMERIC(5,0) NOT NULL,
    pub_date        DATE         NOT NULL,
    us_dollar_price NUMERIC(6,2) NOT NULL,

    PRIMARY KEY(book_id),
    UNIQUE(isbn)
);
```

我们的 `Books` 表看起来很像第 11 章中查看的表，但包含一些我们之前未见过的数据类型和约束：

- `pub_date` 是 `DATE` 类型的列，类似于 `TIMESTAMP`，但忽略一天中的时间。
- `us_dollar_price` 定义为 `NUMERIC(6,2)`，这意味着它是一个六位数，其中最后两位在小数点后。因此，我们可以销售价格高达 9,999.99 美元的书籍。
- `isbn` 包含一本书独特且不变的 ISBN（国际标准书号），本可以作为我们的主键。然而，ISBN 相对较长，而将主键保持尽可能短通常是个好主意。为了确保 `isbn` 即使不是主键也保持唯一性，我们可以在表定义中添加 `UNIQUE` 约束。`UNIQUE` 会自动为指定的列创建索引。

从技术上讲，上述 `Books` 表的定义没有问题。但是，当我们开始使用该表时，一些设计问题将会变得明显。

例如，假设书店想要打印一份 Prentice-Hall 出版社的书籍目录。以下查询将检索由 Prentice-Hall 出版的所有书籍的名称：

```
SELECT title
FROM Books
WHERE publisher = 'Prentice-Hall'
ORDER BY title
;
```

但如果有一本书的出版社是 "Prentice Hall"（没有连字符），而不是 "Prentice-Hall" 呢？这本书将不会匹配我们的查询，从而被排除在目录之外。

在搜索特定作者撰写的书籍时，也会出现类似的问题。如果录入员在输入新书时不小心拼错了作者的名字，那么该书在作者字段的 `SELECT` 查询中将不会出现。

### 12.1.2 规范化 Books 表

这些问题的解决方案是*规范化*，它确保每条数据在数据库中只出现一次。规范化的数据库比未规范化的数据库出错或数据不同步的风险更低，且效率更高。

我们可以通过创建两个新表 `Publishers` 和 `Authors` 来规范化 `Books` 表。这些表将允许我们在数据库中仅输入一次每位作者和出版社的名称，并使用外键（参见第 11.3.6 节）指向这些值：

```
CREATE TABLE Authors
(
    author_id      SERIAL       NOT NULL,
    author_name    TEXT         NOT NULL,

    PRIMARY KEY(author_id)
)
;

CREATE TABLE Publishers
(
    publisher_id    SERIAL       NOT NULL,
    publisher_name  TEXT         NOT NULL,

    PRIMARY KEY(publisher_id),
    UNIQUE(publisher_name)
)
;

CREATE TABLE Books
(
    book_id          SERIAL         NOT NULL,
    isbn             TEXT           NOT NULL,
    title            TEXT           NOT NULL,
    author_id        INTEGER        NOT NULL  REFERENCES Authors,
    publisher_id     INTEGER        NOT NULL  REFERENCES Publishers,
    num_pages        NUMERIC(5,0)   NOT NULL,
    pub_date         DATE           NOT NULL,
    us_dollar_price  NUMERIC(6,2)   NOT NULL,

    PRIMARY KEY(book_id),
    UNIQUE(isbn)
)
;
```

请注意这些表如何对出版社名称强制唯一性，但对作者名称则不然。毕竟，可能有多位名叫 John Smith 的作者，但不应该有多家名为 Prentice Hall 的出版社。

我们规范化的表确保了作者和出版社名称在整个数据库中拼写一致。此外，更改出版社名称只需更新 `Publishers` 表中的一行，而不是 `Books` 表中的许多行。不仅如此，我们的 `Books` 表大大缩减了，用两个 `INTEGER` 列替换了两个 `TEXT` 列。因此，我们规范化的表在磁盘和内存中占用的空间更少，这使得数据库运行更快。

我们现在查询 Prentice-Hall 书籍需要连接操作：

```
SELECT title
FROM   Books B, Publishers P
WHERE  P.publisher_name = 'Prentice-Hall'
  AND  P.publisher_id = B.publisher_id
ORDER BY title
;
```

连接所有三个表，我们可以获取特定作者（例如 Paul Krugman）所著的所有书籍列表：

```
SELECT B.isbn, B.title, P.publisher_name,
       B.pub_date, B.us_dollar_price
FROM Books B, Publishers P, Authors A
WHERE A.author_name = 'Paul Krugman'
  AND B.author_id = A.author_id
  AND B.publisher_id = P.publisher_id
ORDER BY B.title
;
```

### 12.1.3 进一步规范化

上述版本的 `Books` 表是朝正确方向迈出的一步。然而，当一本书有多个作者时会发生什么？现有的表定义不允许这种情况。

一个可能的解决方案需要在 `Books` 表中添加几个新列。我们可以将 `author_id` 更改为 `author1_id`，然后为其他作者添加三个 `NULL` 列（`author2_id`、`author3_id` 和 `author4_id`）。

这种解决方案人为地限制了一本书可以拥有的作者数量，并且对于每位作者少于四人的书籍浪费了磁盘空间。此外，这意味着我们的查询将变得极其复杂——例如，考虑如何获取 Paul Krugman 所著的所有书籍列表：

```
SELECT B.isbn, B.title, P.publisher_name,
       B.pub_date, B.us_dollar_price
FROM Books B, Publishers P, Authors A
```



## 12.1 数据库设计

更好的方法是将作者信息从 Books 表中完全移除。作为替代，我们将创建一个包含两列的 BookAuthors 表——一个外键关联到 Books，另一个外键关联到 Authors。以下是我们 Books 表的修订定义，以及 BookAuthors 的定义：

```sql
CREATE TABLE Books
(
    book_id         SERIAL       NOT NULL,
    isbn            TEXT         NOT NULL,
    title           TEXT         NOT NULL,
    publisher_id    INTEGER      NOT NULL  REFERENCES Publishers,
    num_pages       NUMERIC(5,0) NOT NULL,
    pub_date        DATE         NOT NULL,
    us_dollar_price NUMERIC(6,2) NOT NULL,

    PRIMARY KEY(book_id),
    UNIQUE(isbn)
);
```

```sql
CREATE TABLE BookAuthors
(
    book_id   INTEGER      NOT NULL  REFERENCES Books,
    author_id INTEGER      NOT NULL  REFERENCES Authors,

    UNIQUE(book_id, author_id)
);
```

尽管 book_id 和 author_id 各自可能在表中出现多次，但我们要确保每位作者在每本书中只出现一次。我们通过在 UNIQUE 中使用两个列而非一个列来实现这一点。

有了 BookAuthors 表，我们现在搜索 Paul Krugman 的书籍就需要进行四表连接：

```sql
SELECT B.isbn, B.title, P.publisher_name,
       B.pub_date, B.us_dollar_price
FROM Books B, Publishers P, Authors A, BookAuthors BA
WHERE A.author_name = 'Paul Krugman'
  AND A.author_id = BA.author_id
  AND BA.book_id = B.book_id
  AND B.publisher_id = P.publisher_id
ORDER BY B.title;
```

与此同时，以下查询告诉我们 ISBN 为 123-456-789 的书籍信息，为每位图书作者返回一行：

```sql
SELECT B.title, P.publisher_name, B.num_pages,
       B.pub_date, B.us_dollar_price, A.author_name
FROM Books B, Publishers P, Authors A, BookAuthors BA
WHERE B.isbn = '123-456-789'
  AND B.book_id = BA.book_id
  AND BA.author_id = A.author_id
  AND B.publisher_id = P.publisher_id
ORDER BY B.title;
```

正如你所见，设计良好的数据库使我们能够回答各种各样的问题——即使这些问题在我们最初设计数据库时并未考虑到。

### 12.1.4 索引

正如我们在第 11.6 节中看到的，我们应该为可能在 WHERE 子句中引用的每一列添加索引。主键和 UNIQUE 列会自动建立索引，这为我们省去了一些工作——但我们的表中还有其他几列，我们可能会对其进行查询。

```sql
CREATE INDEX author_name_index ON Authors (author_name);
CREATE INDEX publisher_name_index ON Publishers (publisher_name);

CREATE INDEX book_title_index ON Books (title);
CREATE INDEX book_publisher_id_index ON Books (publisher_id);
CREATE INDEX book_pub_date_index ON Books (pub_date);
CREATE INDEX book_us_dollar_price_index ON Books (us_dollar_price);

CREATE INDEX author_id_index ON BookAuthors (author_id);
```

### 12.1.5 引用完整性

创建这些索引意味着，即使我们的书店拥有数百万本书，我们也能够快速执行按书名、作者、出版商、出版日期或价格搜索书籍的操作。

我们当前的表定义禁止书名和 ISBN 号码为 NULL 值。然而，我们可能会不小心在这些列以及其他列中输入空字符串。

由于数据库是书店信息的中央存储库，其中存储的数据必须尽可能可靠。PostgreSQL 的 CHECK 关键字允许我们约束列，使所有数据必须通过额外的测试。例如，我们可以将 Books 表重新定义如下：

```sql
CREATE TABLE Books
(
    book_id         SERIAL       NOT NULL,
    isbn            TEXT         NOT NULL  CHECK (isbn <> ''),
    title           TEXT         NOT NULL  CHECK (title ~* '[A-Z0-9]'),
    publisher_id    INTEGER      NOT NULL  REFERENCES Publishers,
    num_pages       NUMERIC(5,0) NOT NULL  CHECK (num_pages > 0),
    pub_date        DATE         NOT NULL,
    us_dollar_price NUMERIC(6,2) NOT NULL  CHECK (us_dollar_price > 0),

    PRIMARY KEY(book_id),
    UNIQUE(isbn)
);
```

这个修订后的 Books 定义禁止我们在 isbn 中输入空字符串，确保 title 至少包含一个字母或数字（使用 PostgreSQL 的不区分大小写的模式匹配运算符 ~*），并要求 num_pages 和 us_dollar_price 为正数。

PostgreSQL 拒绝添加违反一个或多个约束的书籍。例如，让我们尝试添加一本没有书名的书：

```sql
INSERT INTO Books
    (isbn, title, publisher_id, num_pages, pub_date, us_dollar_price)
VALUES
    ('12345-67890', '',  1, 500, '2001-Dec-01', 50);
```

PostgreSQL 返回以下错误：

```
ERROR:  ExecAppend: rejected due to CHECK constraint books_title
```

这类约束可能看似麻烦，但事实恰恰相反：没有它们，我们可能会不小心将无效信息输入到数据库中。尝试修复损坏或不一致的数据库是一项重大而困难的任务，尤其是在数据库需要用于日常工作时。CHECK 通过确保数据库中存储的任何内容都是正确的，帮助我们避免这种情况。

### 12.1.6 书籍分类

我们希望将每本书放入一个或多个类别中。最简单的方法是创建一对类似于我们为作者编写的表——一个包含类别名称的 Categories 表，以及一个将类别与书籍关联起来的 CategoryBooks 表：

```sql
CREATE TABLE Categories
(
    category_id    SERIAL    NOT NULL,
    category_name  TEXT      NOT NULL,

    PRIMARY KEY(category_id),
    UNIQUE(category_name)
);

CREATE TABLE BookCategories
(
    book_id      INTEGER  NOT NULL  REFERENCES Publishers,
    category_id  INTEGER  NOT NULL  REFERENCES Categories,

    UNIQUE(book_id, category_id)
);

CREATE INDEX category_id ON BookCategories (category_id);
```

## 12.2 编写应用程序

既然我们的数据库已经就绪，我们可以创建一些与之交互的 Perl 程序。一组程序将允许书店管理人员输入、更新和删除关于书籍、作者和出版商的信息。另一组独立的程序面向书店的客户，允许他们在数据库中搜索书籍。

### 12.2.1 录入作者

我们可能会忍不住先从一个允许录入新书的应用程序开始。然而，`Books` 表中的 `publisher_id` 列是 `Publishers` 的外键，这意味着我们必须先填充 `Publishers`，然后才能填充 `Books`。

以下程序 `insert-author.pl` 连接到 PostgreSQL 服务器，从用户那里获取作者姓名，并执行 INSERT 操作。如果出现问题，程序会以致命错误退出。

注意我们的程序如何执行一个简单的应用程序级别的完整性检查，确保作者姓名至少包含一个字母数字字符。大多数数据库应用程序在表定义级别（使用 CHECK）和应用程序级别都检查输入。前者确保数据库不能包含不一致或损坏的数据，后者允许我们捕获错误并为用户生成有用的错误消息。

```perl
#!/usr/bin/perl
# filename: insert-author.pl

use strict;
use warnings;
use DBI;

# Connect to the database
my $username = 'reuven';
my $password = '';
my $dbh = DBI->connect("DBI:Pg:dbname=coreperl", $username, $password,
                     {'AutoCommit' => 1, 'PrintError' => 1}) ||
    die "Error connecting: '$DBI::errstr' ";

# Get the new author's name from the user
print "Enter the new author name: ";
my $author_name = <>;
chomp $author_name;

# Author name must contain at least one printable character
if ($author_name !~ /\w/)
{
    print "Author names must contain at least one ";
```

## 12.2 编写应用程序

```
print "alphanumeric character.  Exiting.\n";
}

# If the author name is OK, insert it
else
{
    # Remove extra whitespace from the author's name
    $author_name =~ s/^\s+//g;
    $author_name =~ s/\s+$//g;

    # Create the query
    my $sql = "INSERT INTO Authors (author_name) VALUES (?) ";

    # Prepare the statement
    my $sth = $dbh->prepare($sql) ||
        die "Fatal error preparing the SQL '$sql': '$DBI::errstr' ";

    # Execute the statement
    my $success = $sth->execute($author_name);

    if ($success)
    {
        print "Successfully inserted the author '$author_name'.\n";
    }
    else
    {
        die "Fatal error executing the SQL '$sql': '$DBI::errstr' ";
    }

    # Finish with the statement
    $sth->finish;
}

# Disconnect from the database
$dbh->disconnect;
```

请注意我们在 insert-author.pl 中使用 `$dbh->do()` 的方式。DBI 的 do 方法专为 INSERT 和 UPDATE 查询设计，对于这些查询我们无需通过 `$sth` 来获取结果。`$dbh->do()` 的第一个参数是包含 SQL 的字符串，第二个参数是包含属性定义的哈希引用（或 undef），其余参数是 DBI 应绑定到 SQL 占位符的值。`$dbh->do()` 返回表中受影响的行数。

### 12.2.2 输入类别

insert-category.pl 用于向 Categories 表中插入新类别，在很多方面与 insert-author.pl 类似。然而，有一个需要注意的地方：category_name 列被定义为 UNIQUE（唯一）。

当然，我们的应用程序可以选择忽略这个问题，盲目地尝试将新的类别名 INSERT 到 Categories 中。如果 PostgreSQL 拒绝插入新类别，我们可以捕获错误并向用户报告。

一种更复杂的方法是先检查数据库，看看新的类别名是否已经存在。但这意味着先执行一次 SELECT（获取当前类别的名称），然后执行一次 INSERT（添加新的类别名）。如果在这两个查询之间有人执行了一次 INSERT 怎么办？

正如我们在第 11.7.4 节中提到的，解决方案是将 SELECT 和 INSERT 合并为一个事务。通过这种方式，我们可以确保在两次查询之间没有人会修改数据库。我们可以通过将 AutoCommit 属性设置为 FALSE 来实现，但更简单的方法是使用 `$dbh->begin_work()` 关闭单个事务的 AutoCommit，它会禁用 AutoCommit 直到显式调用 `$dbh->commit()` 或 `$dbh->rollback()`。

因此，我们的代码会要求用户输入新类别的名称，使用 SELECT 搜索该类别名，如果该类别已存在则退出并显示错误消息——通过 `$dbh->rollback()` 退出事务。（在这种情况下回滚并非真正必要，因为我们还没有修改任何表。不过，我总是倾向于使用回滚来中止查询，以防万一。）一旦通过了所有应用层级别的测试，我们执行 INSERT 并调用 `$dbh->commit()`。

请注意，insert-category.pl 运行时 RaiseError 是激活的。这意味着我们在调用 prepare 和 execute 时不再需要检查返回值，因为当出现数据库错误时，程序会以致命错误退出。

```
#!/usr/bin/perl
# filename: insert-category.pl

use strict;
use warnings;
use DBI;

# Connect to the database.
my $username = 'reuven';
my $password = '';
my $dbh = DBI->connect("DBI:Pg:dbname=coreperl", $username, $password,
                      { 'AutoCommit' => 1, 'RaiseError' => 1}) ||
    die "Error connecting: '$DBI::errstr' ";

# Get the new category's name from the user
print "Enter the new category name: ";
my $category_name = <>;
chomp $category_name;

# Category name must contain at least one printable character
if ($category_name !~ /\w/)
{
    print "Category names must contain at least one ";
    print "alphanumeric character. Exiting.\n";
}

# If the category name is OK, try to insert it
else
{
    # Remove extra whitespace
    $category_name =~ s/^\s+//g;
    $category_name =~ s/\s+$//g;

    # Turn AutoCommit OFF for a single transaction. AutoCommit will
    # remain off until $dbh->commit() or $dbh->rollback().

    $dbh->begin_work();

    # --------------------------------------------------------
    # Does this category name already exist in the database?
    # If so, then rollback, tell the user that there's a problem, and exit.

    # Create the query
    my $select_sql = "SELECT COUNT(category_id) ";
    $select_sql .= "FROM Categories where category_name = ?";

    # Prepare the statement
    my $sth = $dbh->prepare($select_sql);

    # Execute the statement
    $sth->execute($category_name);

    # Retrieve the result
    my ($category_already_exists) = $sth->fetchrow_array;

    # Finish with this query
    $sth->finish;

    if ($category_already_exists)
    {
        print "The category '$category_name' already exists in the ";
        print "database.\nPlease try again with a different name.\n";

        # We're done with the transaction.
        $dbh->rollback();
    }

    else
    {
        # Create the INSERT query
        my $sql = "INSERT INTO Categories (category_name) VALUES (?) ";

        # Prepare the statement
        my $successfully_inserted = $dbh->do($sql, undef, $category_name);

        if ($successfully_inserted)
        {
            print "Successfully inserted the category '$category_name'.\n";
            $dbh->commit();
        }
        else
        {
            print "Error inserting: '$DBI::errstr'.\n";
            $dbh->rollback();
        }
    }

# Disconnect from the database
$dbh->disconnect;
```

你可以想象 insert-publisher.pl 会与 insert-category.pl 非常相似。

### 12.2.3 修改值

insert-category.pl 运行良好——但如果有人输入了错误的名称怎么办？我们的书店需要一个修改现有类别名称的机制。（作者和出版商也是如此，但我们这里只讨论类别。）

update-category.pl 需要用户提供两个输入，我们将其称为 `$old_category_name` 和 `$new_category_name`。但如果用户输入错了 `$old_category_name`，导致不存在该类别怎么办？我们的 SQL WHERE 子句不会匹配表中的任何行。

Term::Complete，可从 CPAN 获取（参见第 1.6 节），可以通过限制可接受输入的数量来提供帮助。Term::Complete 会自动将 Complete 子例程导出到其调用者的命名空间中。

Complete 接受两个输入。第一个是呈现给用户的文本提示，第二个是包含提示的可接受响应的列表或数组引用。在任何时候，用户都可以按 CONTROL-D 来列出有效响应。如果用户输入了足够的字符来唯一标识响应列表中的某个元素，TAB 键将补全剩余部分。

update-category.pl 使用 SELECT 获取当前类别的列表（将传递给 Complete），然后使用 UPDATE 修改数据库。我们将这两个查询放在同一个事务中，使用与 insert-category.pl 中相同的 `$dbh->begin_work`。

类别列表从 Categories 表中检索，但我们不将类别名放入数组中，而是将它们作为哈希（`%categories`）的键。检查哈希键是否存在比搜索数组元素要快得多，因此这种技术可以提升程序的执行速度。

以下是 update-category.pl 的一种可能实现：

```
#!/usr/bin/perl
# filename: update-category.pl

use strict;
use warnings;
use DBI;
use Term::Complete;

# Connect to the database.
my $username = 'reuven';
my $password = '';
my $dbh = DBI->connect("DBI:Pg:dbname=coreperl", $username, $password,
                      { 'AutoCommit' => 1, 'RaiseError' => 1}) ||
    die "Error connecting: '$DBI::errstr' ";

my %categories = ();

# ------------------------------------------------------------------
# Start a transaction that will last until $dbh->commit() or
# $dbh->rollback()
$dbh->begin_work();

# Get the category names, and make them the keys of %categories
my $sql = "SELECT category_name from Categories";
my $sth = $dbh->prepare($sql);
$sth->execute;
```



 ```
## 360 第12章 构建数据库应用程序

```
while (my $rowref = $sth->fetchrow_arrayref)
{
    # 向 %categories 添加一个新键，值为 1
    $categories{$rowref[0]} = 1;
}
```

```
# 结束于该语句
$sth->finish();

my $old_category_name = "";
```

```
# 使用 Term::Complete 获取现有类别名称。当我们跳出
# 这个循环时，$old_category_name 将包含一个
# 现有类别的名称。
until (defined $categories{$old_category_name})
{
    $old_category_name =
        Complete("Enter an existing category: ", keys %categories);
}
```

```
# ---------------------------------------------------------
# 获取新类别名称

print "Change '$old_category_name' to: ";
my $new_category_name = <>;
chomp $new_category_name;
```

```
# 类别名称必须包含至少一个可打印字符
if ($new_category_name !~ /\w/)
{
    print "Error: The new category name cannot be blank!\n";
}
```

```
# 如果类别名称没有问题，检查新类别名称是否不在
# 数据库中
else
{
    # 移除新名称中的多余空白
    $new_category_name =~ s/^\s+//g;
    $new_category_name =~ s/\s+$//g;

    # 如果 $new_category_name 在 %categories 中，那么我们必须阻止
    # 潜在的唯一性问题
    if (defined $categories{$new_category_name})
    {
        # 向用户报告错误，并回滚事务
```

```
print "Error: The category '$new_category_name' already exists!\n";
$dbh->rollback();
$dbh->disconnect();
exit;
}

# 创建查询
my $sql = "UPDATE Categories ";
$sql .= "SET category_name = ? ";
$sql .= "WHERE category_name = ? ";

# 准备语句
my $number_of_affected_rows =
    $dbh->do($sql, undef, $new_category_name, $old_category_name);

if ($number_of_affected_rows == 1)
{
    # 向用户报告结果，并提交事务
    print "Renamed '$old_category_name' to '$new_category_name'.\n";
    $dbh->commit();
}
else
{
    # 向用户报告错误，并回滚事务
    print "The category was not renamed.\n";
    $dbh->rollback();
}
}

# 断开与数据库的连接
$dbh->disconnect();
```

### 12.2.4 添加新书籍

一旦 Authors、Publishers 和 Categories 中有了一些值，我们就可以向书店中添加书籍了。添加一本新书意味着向 Books 添加一行，以及向 BookAuthors 添加一行或多行。

下面的程序 insert-book.pl 结合了我们在这章中已经看到的许多技术：它查询数据库获取当前的作者和出版商列表，使用 Term::Complete 允许用户自动补全作者和出版商名称，并向 Books 和 BookAuthors 中插入行。此外，它将所有操作放入一个单独的事务中，使得整个事务序列以**全有或全无**的方式处理。

还要注意我们对 PostgreSQL 特定属性 `pg_oid_status` 的使用，它返回最近插入行的对象 ID（OID）。

## 362 第12章 构建数据库应用程序

对象 ID 是 PostgreSQL 特有的功能；你可以将 OID 视为数据库中每一行的**不可见的全局主键**。我们可以使用最近输入行的 OID 来从我们最近的 INSERT 中检索主键。

最后，注意我们是如何使用单个 prepare 但多次调用 execute 来向 BookAuthors 中插入行的。这为我们节省了 Perl 程序的一些开销，甚至可以在使用缓存查询的数据库时给我们带来显著的速度提升。

insert-book.pl 是我们在本书中看到的最大的数据库程序。然而，它的每个部分都在本章前面的程序中出现过，应该很容易理解：

```
#!/usr/bin/perl
# 文件名：insert-book.pl

use strict;
use warnings;
use DBI;
use Term::Complete;

print "Welcome to the 'insert book' program.\n\n";

# 连接到数据库。
my $username = 'reuven';
my $password = '';
my $dbh = DBI->connect("DBI:Pg:dbname=coreperl", $username, $password,
                      {
                        'AutoCommit' => 1, 'RaiseError' => 1}) ||
          die "Error connecting: '$DBI::errstr' ";

# 定义一些我们将反复使用的词法变量
my ($sql, $sth);

# ------------------------------------------------------
# 开始一个新事务，它将在下一个 $dbh->commit()
# 或 $dbh->rollback() 时结束。
$dbh->begin_work();

# ------------------------------------------------------
# 获取作者，并将它们作为哈希的键
my %authors = ();

$sql = "SELECT author_name, author_id ";
$sql .= "FROM Authors";

# 准备语句
$sth = $dbh->prepare($sql);
```

```
# 执行语句
$sth->execute;

while (my $rowref = $sth->fetchrow_arrayref)
{
    my ($author_name, $author_id) = @{$rowref};
    $authors{$author_name} = $author_id;
}

# ---------------------------------------------------------------
# 获取出版商，并将它们作为哈希的键
my %publishers = ();

$sql  = "SELECT publisher_name, publisher_id ";
$sql .= "FROM Publishers";

# 准备语句
$sth = $dbh->prepare($sql);

# 执行语句
$sth->execute;

while (my $rowref = $sth->fetchrow_arrayref)
{
    my ($publisher_name, $publisher_id) = @{$rowref};
    $publishers{$publisher_name} = $publisher_id;
}

# ---------------------------------------------------------------
# 从用户那里获取若干信息
my $isbn = get_info("ISBN");
my $title = get_info("title");

# 获取多个作者
my @authors;
while (my $author = get_info("author (or <enter> when done)", keys %authors))
{
    last unless $author;
    push @authors, $author;
}

my $publisher = get_info("publisher", keys %publishers);
my $pages = get_info("page count");
my $pub_date = get_info("publication date (YYYY-MM-DD)");
my $us_dollar_price = get_info("price in dollars");
```

```
# ---------------------------------------------------------------------------------
# 插入书籍
$sql  = "INSERT INTO Books ";
$sql .= " (isbn, title, publisher_id, num_pages, ";
$sql .= "  pub_date, us_dollar_price) ";
$sql .= "VALUES (?, ?, ?, ?, ?, ?) ";

$sth = $dbh->prepare($sql);

$sth->execute($isbn, $title, $publishers{$publisher}, $pages,
              $pub_date, $us_dollar_price);

my $new_book_oid = $sth->{pg_oid_status};

$sth->finish();

# ---------------------------------------------------------------------------------
# 使用新插入书籍的 OID 来检索 book_id

$sql  = "SELECT book_id ";
$sql .= "FROM Books ";
$sql .= "WHERE oid = ?";

# 准备语句
$sth = $dbh->prepare($sql);

# 执行语句
$sth->execute($new_book_oid);

# 从 OID 获取 book_id
my ($new_book_id) = $sth->fetchrow_array;

$sth->finish();

# ---------------------------------------------------------------------------------
# 插入书籍与作者的关联
$sql  = "INSERT INTO BookAuthors (book_id, author_id) VALUES (?, ?) ";

$sth = $dbh->prepare($sql);

foreach my $author (@authors)
{
    $sth->execute($new_book_id, $authors{$author});
    print "Done.\n";
}

# 我们不再需要使用这个语句
$sth->finish();
```

## 12.2 编写应用程序 365

```
# 如果执行到了这里，那么我们将提交完整的事务
$dbh->commit();

# 断开与数据库的连接
$dbh->disconnect();

# -----------------------------------------------------------
# 从用户获取输入的子程序
sub get_info
{
    my $question = shift;
    my @completions = @_;
    my %completions_hash = map {($_, 1)} @completions;

    my $input = "";

    # 如果我们有任何补全项，使用 Term::Complete
    if (@completions)
    {
        $input =
            Complete("Enter the book's $question: ", keys %completions_hash);
    }

    # 如果没有补全项，获取标准输入
    else
    {
        print "Enter the book's $question: ";
        $input = <>;            # 从用户获取输入
        chomp $input;           # 移除末尾换行符

        $input =~ s/^\s+//g;    # 移除前导空白
        $input =~ s/\s+$//g;    # 移除尾随空白
    }

    return $input;
}
```

虽然 insert-book.pl 没有处理类别， todd功能也不难想象如何实现。

### 12.2.5 查询书籍

既然书店已经备货完毕，是时候创建一个简单的查询应用程序，让用户能够查找关于特定书籍的信息了。作为示例，我们将编写一个程序，返回标题中包含输入字符串的书籍列表。
```



## 12.2 编写应用程序

请注意我们是如何首先将所有书籍信息读入一个哈希表（%book）然后再打印出来的。这是因为 PostgreSQL 会为每本书的每位作者返回一行数据。如果我们简单地将数据库返回的结果直接显示出来，那么两位作者的书就会被打印两次，五位作者合著的书就会被打印五次！我们通过将所有书籍读入一个哈希的哈希表，然后进行筛选和打印来避免这种情况。

由于结果最终会在 foreach 循环中重新排序，返回结果的顺序似乎并不重要。但事实并非完全如此：作者是按照检索行的顺序添加到 %book 中的。因此，ORDER BY 子句确保了返回的行将按作者姓名排序。

为了避免因大小写问题而遗漏某些匹配项，此查询使用 SQL 的 LOWER 函数将书名和查询字符串都强制转换为小写：

```
#!/usr/bin/perl
# filename: query-title.pl

use strict;
use warnings;
use DBI;

print qq{Welcome to the "query title" program.\n\n};

# Connect to the database.
my $username = 'reuven';
my $password = '';
my $dbh = DBI->connect("DBI:Pg:dbname=coreperl", $username, $password,
        { 'AutoCommit' => 1, 'RaiseError' => 1}) ||
    die "Error connecting: '$DBI::errstr' ";

# Get the user's title query
print "Enter a search string: ";
my $target = <>;
chomp $target;

# Quote SQL metacharacters
$target =~ s|%|\\\\%|g;
$target =~ s|_|\\\\_|g;

# Turn the target string into an SQL regexp
$target = "%$target%";

# Create the query
my $sql = "SELECT B.isbn, B.title, P.publisher_name, B.num_pages, ";
$sql .= "         B.pub_date, B.us_dollar_price, A.author_name ";
$sql .= "FROM Books B, Publishers P, Authors A, BookAuthors BA ";
$sql .= "WHERE LOWER(B.title) LIKE LOWER(?) ";
$sql .= " AND BA.author_id = A.author_id ";
$sql .= " AND B.book_id = BA.book_id ";
$sql .= " AND B.publisher_id = P.publisher_id ";
$sql .= "ORDER BY A.author_name ";

# Prepare the statement
my $sth = $dbh->prepare($sql);

# Execute the statement
my $success = $sth->execute($target);

if ($success)
{
    my %book = ();

    while (my $rowref = $sth->fetchrow_arrayref)
    {
        my ($isbn, $title, $publisher, $pages,
            $date, $price, $author) = @$rowref;

        # Stick information about this book in %book
        $book{$isbn}->{title} = $title;
        $book{$isbn}->{publisher} = $publisher;
        $book{$isbn}->{pages} = $pages;
        $book{$isbn}->{date} = $date;
        $book{$isbn}->{price} = $price;

        # Deal with authors
        if ($book{$isbn}->{author})
        {
            $book{$isbn}->{author} .= ", $author";
        }
        else
        {
            $book{$isbn}->{author} = "$author";
        }
    }

    # Iterate through the books, and print information about them
    foreach my $isbn
        (sort {$book{$a}->{title} cmp $book{$b}->{title}} keys %book)
    {
        print "\n";
        print "$book{$isbn}->{title}\n";
        print "-" x length($book{$isbn}->{title}), "\n";
        print "by $book{$isbn}->{author}\n";
        print "ISBN: $isbn\tPublisher: $book{$isbn}->{publisher}\n";
        print "Publication date: $book{$isbn}->{date}\t";
        print "Price: \$$book{$isbn}->{price}\n";
        print "Pages: $book{$isbn}->{pages}\n";
    }

    if ($sth->rows == 0)
    {
        print "Sorry, no results found.\n";
    }
}
else
{
    print "Error preparing: $DBI::errstr";
}

$sth->finish();
$dbh->disconnect();
```

## 12.3 调试 DBI

Perl 是一种易于调试的编程语言；许多程序员在程序中使用 print 语句进行调试，而不是使用内置的调试器（参见第 13.4.2 节）。然而，在使用 DBI 时，此类技术并不总是足够的。

例如，如果你的程序在尝试向 BookAuthors 表插入一行数据后因数据库错误而退出，你可能想知道发送给数据库的最终 SQL 查询到底是什么样子。如果你使用了占位符，那么你会发现很难获取到这样的信息。

解决方案是使用 `$dbh->trace()`，这是一个帮助我们调试 DBI 程序的方法。`$dbh->trace()` 接受一个必需的参数，一个从 0（无调试）到 9（可能超出你需要的详细程度）的整数。第二个可选参数指定将跟踪信息写入的磁盘文件名。默认情况下，`$dbh->trace()` 的输出会发送到 STDERR。

一旦激活，`$dbh->trace()` 将在程序的整个生命周期内保持激活状态，除非被显式关闭。在整个开发过程中使用 `$dbh->trace()`，只在程序投入生产时才关闭它，这种情况并不少见。

如果你愿意，也可以直接从 DBI 模块调用 trace 作为类方法，即 `DBI->trace()`。这允许你跟踪 `DBI->connect()`，该方法返回 `$dbh`。

为了让你看看 `$dbh->trace()` 产生的输出，以下是当 `insert-book.pl` 在 `$dbh->trace()` 级别为 1 时运行的记录。请注意，我对 `insert-book.pl` 做的唯一修改是在调用 `DBI->connect()` 之后立即添加了以下行：

```
$dbh->trace(1, '/tmp/insert-book-trace.txt');
```

以下是插入一本书时的打印输出：

```
Welcome to the 'insert book' program.

Enter the book's ISBN: 123-456-789
Enter the book's title: I like Perl
Enter the book's author (or <enter> when done): Reuven M. Lerner
Enter the book's author (or <enter> when done):
Enter the book's publisher: Prentice-Hall
Enter the book's page count: 200
Enter the book's publication date (YYYY-MM-DD): 2001-01-01
Enter the book's price in dollars: 20
Done.
```

在底层，DBI 跟踪的会话如下所示：

```
DBI::db=HASH(0x8237fc0) trace level set to 1 in DBI 1.20-nothread
dbd_db_FETCH
2  <- FETCH= 1 at DBI.pm line 1051
dbd_db_STORE
2  <- STORE('AutoCommit' 0 ...)= 1 at DBI.pm line 1053
dbd_db_STORE
2  <- STORE('BegunWork' 1 ...)= 1 at DBI.pm line 1054
    <- begin_work= 1 at insert-book.pl line 27
dbd_st_prepare: statement = >SELECT author_name, author_id FROM Authors<
dbd_st_prepare: statement = >SELECT author_name, author_id FROM Authors<
    <- prepare('SELECT author_name, author_id FROM Authors' CODE)=
        DBI::st=HASH(0x8238140) at insert-book.pl line 37
dbd_st_execute
    <- execute(CODE)= 2 at insert-book.pl line 40
dbd_st_fetch
    <- fetchrow_arrayref= [ 'Foo Bar' '1' ] row1 at insert-book.pl line 42
dbd_st_fetch
dbd_st_fetch
    <- fetchrow_arrayref= undef row2 at insert-book.pl line 42
dbd_st_prepare: statement = >SELECT publisher_name, publisher_id FROM Publishers<
dbd_st_prepare: statement = >SELECT publisher_name, publisher_id FROM Publishers<
<- prepare('SELECT publisher_name, publisher_id FROM Publishers'
CODE)= DBI::st$HASH(0x238218dc) at insert-book.pl line 56
dbd_st_destroy
<- DESTROY= undef at insert-book.pl line 59
dbd_st_execute
<- execute(CODE= 3 at insert-book.pl line 59
dbd_st_fetch
<- fetchrow_arrayref= [ ' Prentice-Hall' '1' ] row1 at insert-book.pl line 61
dbd_st_fetch
dbd_st_fetch
dbd_st_fetch
<- fetchrow_arrayref= undef row3 at insert-book.pl line 61
dbd_st_prepare: statement = >INSERT INTO Books
(isbn, title, publisher_id, num_pages, pub_date, us_dollar_price)
VALUES (?, ?, ?, ?, ?, ?)
dbd_st_prepare: statement = >INSERT INTO Books
(isbn, title, publisher_id, num_pages,
pub_date, us_dollar_price) VALUES (?, ?, ?, ?, ?, ?) <
<- prepare('INSERT INTO Books
(isbn, title, publisher_id, num_pages,
pub_date, us_dollar_price) VALUES (?, ?, ?, ?, ?, ?)'
CODE)= DBI::st$HASH(0x823f2e4) at insert-book.pl line 92
dbd_st_destroy
<- DESTROY= undef at insert-book.pl line 94
dbd_bind_ph
dbd_st_rebind
dbd_bind_ph
dbd_st_rebind
dbd_bind_ph
dbd_st_rebind
dbd_bind_ph
dbd_st_rebind
dbd_bind_ph
dbd_st_rebind
dbd_bind_ph
dbd_st_rebind
```



```
dbd_st_finish
    <- finish= 1 at insert-book.pl line 117
dbd_st_prepare: statement = >INSERT INTO BookAuthors
    (book_id, author_id) VALUES (?, ?) <
dbd_st_preparse: statement = >INSERT INTO BookAuthors
    (book_id, author_id) VALUES (?, ?) <
    <- prepare('INSERT INTO BookAuthors (book_id, author_id)
    VALUES (?, ?) ' CODE)= DBI::st=HASH(0x82381e8) at insert-book.pl line 123
dbd_st_destroy
    <- DESTROY= undef at insert-book.pl line 125
dbd_bind_ph
dbd_st_rebind
dbd_bind_ph
dbd_st_rebind
dbd_st_execute
    <- execute('19' '2' ...)= 1 at insert-book.pl line 127
    <- finish= 1 at insert-book.pl line 132
dbd_db_commit
    <- commit= 1 at insert-book.pl line 135
dbd_db_STORE
2   <- STORE('AutoCommit' 1 ...)= 1 at insert-book.pl line 135
dbd_db_disconnect
    <- disconnect= 1 at insert-book.pl line 138
dbd_st_destroy
    <- DESTROY= undef
dbd_db_destroy
    <- DESTROY= undef
```

如你所见，`$dbh->trace(1)` 为我们提供了完整的日志，记录了每次我们修改或读取属性、执行 `prepare`、执行 `execute` 或调用 `$dbh->commit()` 的情况。

## 12.4 总结

在本章中，我们超越了数据库的基本理论和语法，探讨了在实际应用开发中非常有用的几个设计要素。我们详细研究了一组应用程序，看看在线书店如何对其书籍进行分类。具体而言，我们学到了：

- 规范化如何使数据库更高效、更易于维护，
- 如何设计具有最大灵活性和可扩展性的数据库，
- 如何使用 `Term::Complete` 来限制用户的选择，以及
- 如何使用 `$dbh->trace()` 来调试我们的数据库应用程序。

## 维护与安全

## 本章主题

- 使用 strict 和 warnings 识别问题
- 使用 diagnostics 获取详细错误信息
- 编写良好的错误信息
- 污点检查（Tainting）
- 调试
- 性能基准测试与分析

![](img/b133ee9209d599c93683011409378298_391_0.png)

# 第 13 章

用 Perl 编写程序相当容易。事实上，Perl 之所以流行，部分原因在于它省去了许多繁琐的编程工作，让你能够直抵问题的核心并快速解决它。

然而，编写一个能正常工作的程序只是成功的一半。大多数软件都包含 bug，这意味着维护软件的能力变得至关重要。而且，我们越早发现 bug，就越容易修复它们。

在本章中，我们将探讨如何在 Perl 中编写可维护、安全的程序。我们将从 **strict** 和 **warnings** 模块开始，它们可以识别代码中的潜在问题。

当我们的程序出错时，能够向运行程序的人提供尽可能多的信息非常重要。我们将研究 Perl 自带的 **diagnostics** 模块，以及如何编写能提供最大用处的错误信息。

许多 Perl 程序员发现他们通常可以不需要调试器，但即使是最顽强的程序员也会发现自己有时确实需要调试器。我们将介绍 Perl 内置的调试器以及 CPAN 上的 **ptkdb** 调试器，展示它们如何帮助你修复程序。

良好的编程实践意味着尽可能仔细地检查输入。Perl 的 -T 选项通过将所有从外部来源获取的数据标记为可疑，强制你检查潜在问题。
一旦你的程序正常运行，你无疑希望从中榨取最佳性能。CPAN 上的 Benchmark 和 Devel::DProf 模块可以帮助我们提高程序的效率。
到本章结束时，你应该了解 Perl 为程序员提供了哪些支持，以及如何在编程工作中利用这些支持。

## 13.1 识别问题

Perl 是一种灵活的、动态类型的语言，允许多种语法和表达式。然而，Perl 也提供了许多工具，可以帮助你在问题发生之前消除潜在的问题。
在本节中，我们将介绍 Perl 程序员在问题发生之前识别问题的几种方法。

### 13.1.1 warnings

Perl 不要求我们在使用变量之前声明它们。这意味着我们可能仅仅因为拼写错误就不知不觉地使用了新变量：

```
#!/usr/bin/perl

my $name = <>;
chomp $name;

print "Your name is '$nmae'!\n";    # 拼写错误的变量名
```

正如我们在 2.5.9 节中所知，前面的程序在语法上是正确的，尽管它包含一个拼写错误的变量名。Perl 会很乐意在 print 语句中将 $nmae 视为一个新变量，其值为 undef。
我们可以用 Perl 自带的 warnings 模块来避免这个以及许多其他问题。除非你有非常充分的理由关闭它们，否则你应该在你编写的每个 Perl 程序中使用 warnings。warnings 会告知你拼写错误、歧义和其他问题。

例如，当你不小心向一个未打开的文件句柄写入时，warnings 会告诉你：

```
my $logfile = '/tmp/log';
open LOG, ">>$logfile"
    or die "Cannot append to '$logfile': $! ";
print LGO "hello\n";          # 拼写错误的文件句柄
close LOG;
```

启用 warnings 后，Perl 会告诉我们文件句柄 LOG 尚未打开，并且我们的程序中存在潜在的拼写错误。

早期版本的 Perl 有一个简单的 -w 标志来开启警告。通过将这一功能移到 warnings 模块中，Perl 使我们能够开启许多可选警告，并激活或关闭单独的警告类别。

例如，你可以开启 Perl 的所有警告：

```
use warnings qw(all);
```

你也可以只开启与裸词和优先级相关的警告：

```
use warnings qw(bareword precedence);
```

你还可以使用 no 关键字关闭一种或多种类型的警告：

```
no warnings qw(syntax);
```

use 和 no 编译指令只在当前的词法范围内生效，这意味着当最小的封闭块结束时，它们的效果就会消失。因此，你可以这样做：

```
# 开启所有警告，包括可选的警告
use warnings qw(all);
{
    # 不要在这个代码块中向我发出关于已弃用功能的警告
    no warnings qw(deprecated);
}
# 所有警告再次生效
```

有关可用警告类别的完整列表和说明，请参阅 perldoc perllexwarn。

### 13.1.2 strict

正如我们在 6.1.3 节中所见，strict 模块收紧了 Perl 编译器对可接受代码的标准。我们已经看到 `use strict` 如何强制我们将每个变量声明为词法变量（使用 `my`）或全局变量（使用 `our`、`use vars` 或显式的包名）。

但 strict 模块还在另外两个方面限制了我们的代码：禁止"裸词"（Perl 对未加引号字符串的称呼）和符号引用（一种高级特性，本书不会涉及，通常弊大于利）。与 `use warnings` 一样，你可以激活其中一项、两项或全部三项检查。你也可以使用 `no` 在当前词法范围结束前关闭某些检查。

默认情况下，`strict` 激活所有检查。这意味着简单的 `use strict` 调用等同于：

```
use strict qw(vars subs refs);
```

`use strict` 几乎不会给你的程序带来什么开销，而且能提高程序的可靠性。除非你有充分的理由不这样做，否则你应该在每个程序和模块中都包含 `use strict`。

### 13.1.3 Perl 版本信息

要查找你的 Perl 安装版本，请使用 `-v` 命令行开关：

```
perl -v
```

在我的系统上，这会产生以下输出：

```
This is perl, v5.6.1 built for i686-linux

Copyright 1987-2001, Larry Wall

Perl may be copied only under the terms of either the Artistic License or the GNU General Public License, which may be found in the Perl 5 source kit.

Complete documentation for Perl, including FAQ lists, should be found on this system using ‘man perl’ or ‘perldoc perl’. If you have access to the Internet, point your browser at http://www.perl.com/, the Perl Home Page.
```

在 Perl 程序内部，你可以通过 `$^V` 变量获取当前版本。然而，版本是以字符串形式返回的，而不是数字。这样做是为了避免比较版本 5.10（主版本号为 5，次



## 13.1.4 详细的配置信息

次要版本 10）与版本 5.2（主要版本 5，次要版本 2）进行比较。在处理版本号时，因此必须使用 `eq`、`lt` 和 `gt`，而不是 `==`、`=<` 和 `=>`。

程序可以通过 `use` 来要求使用特定最低版本的 Perl：

```
use 5.6.2;
```

在我的系统上（运行 5.6.1），这段代码会导致致命的编译错误：

```
Perl v5.6.2 required--this is only v5.6.1, stopped at - line 1.
BEGIN failed--compilation aborted at - line 1.
```

`-V` 命令行开关会返回 Perl 编译时所用配置信息的完整列表。

> 如果 Perl 是从预编译的二进制文件安装的，版本信息将反映编译它的计算机，而不是安装它的计算机。

![](img/b133ee9209d599c93683011409378298_396_0.png)

配置信息存储在一组特定于站点的配置文件中，这些文件会自动安装和维护。如果修改或删除了这些文件，配置信息可能会不准确或丢失。

以下是在我的系统上调用 `perl -V` 的输出：

```
Summary of my perl5 (revision 5.0 version 6 subversion 1) configuration:
  Platform:
    osname=linux, osvers=2.2.17-14, archname=i686-linux
    uname='linux chaim-weizmann 2.2.17-14 #1 mon feb 5 17:53:36 est 2001 i686 unknown '
    config_args='-ds -e'
    hint=recommended, useposix=true, d_sigaction=define
    usethreads=undef use5005threads=undef useithreads=undef usemultiplicity=undef
    useperlio=undef d_sfio=undef uselargefiles=define usesocks=undef
    use64bitint=undef use64bitall=undef uselongdouble=undef
  Compiler:
    cc='cc', ccflags ='-fno-strict-aliasing -I/usr/local/include -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64',
    optimize='-O2',
    cppflags='-fno-strict-aliasing -I/usr/local/include'
    ccversion='', gccversion='egcs-2.91.66 19990314/Linux (egcs-1.1.2 release)', gccosandvers=''
```

```
intsize=4, longsize=4, ptrsize=4, doublesize=8, byteorder=1234
d_longlong=define, longlongsize=8, d_longdbl=define, longdblsize=12
ivtype='long', ivsize=4, nvtype='double', nvsize=8, Off_t='off_t', lseeksize=8
alignbytes=4, useymalloc=n, prototype=define
Linker and Libraries:
ld='cc', ldflags = '-L/usr/local/lib'
libpath=/usr/local/lib -L/lib /usr/lib
libs=-lnsl -lndbm -ldbm -ldb -ldl -lc -lm -lc -lposix -lcrypt -lutil
perllibs=-lnsl -ldl -lm -lc -lposix -lcrypt -lutil
libc=/lib/libc-2.1.3.so, so=so, usehsrplib=false, libperl=libperl.a
Dynamic Linking:
ldsrc=cd_diopen.xs, dlext=so, dlsymun=undef, ccdlflags='-rdynamic'
ccdlflags='-fpic', ldlflags='-shared -L/usr/local/lib'
```

```
Characteristics of this binary (from libperl):
Compile-time options: USE_LARGE_FILES
Built under linux
Compiled on Apr 17 2001 09:44:02
©INC:
/usr/local/lib/perl5/5.6.1/i686-linux
/usr/local/lib/perl5/5.6.1
/usr/local/lib/perl5/site_perl/5.6.1/i686-linux
/usr/local/lib/perl5/site_perl/5.6.1
/usr/local/lib/perl5/site_perl/5.6.0/i686-linux
/usr/local/lib/perl5/site_perl/5.6.0
/usr/local/lib/perl5/site_perl
```

此输出中的每条信息都以"名称–值"对的形式打印，如 `osname=linux`。我们可以通过向 `-V` 开关传递参数来仅检索其中一个细节：

```
perl -V:osname
```

在程序中，可以使用 `Config` 模块来检索配置信息。`Config` 导出 `%Config`，这是一个哈希表，其键是 `-V` 所列内容的超集。以下是一个显示 Perl 完整配置的简短程序：

```
perl -e 'use Config;
    map { print "$\_" . ' => '$Config{$\_}\n"; }
        sort keys %Config;'
```

## 13.2 当出现问题时

尽管我们尽力而为，程序偶尔还是会遇到问题。在这种情况下，我们所能做的最好的事情就是向程序的用户和维护者提供尽可能多的关于发生了什么的信
息。这些信息随后可用于提交完整的错误报告，从而帮助改进程序。在本节中，我们将介绍一些工具和技术，用于在发生错误时全面了解情况。

### 13.2.1 diagnostics

`diagnostics` 模块告诉 Perl，你希望错误消息尽可能完整。在许多情况下，`use diagnostics` 不仅打印错误描述，还会建议修复方法。例如，考虑以下程序，它将 `$World` 声明为词法变量，但在传递给 `print` 之前未能给它赋值：

```
#!/usr/bin/perl

use strict;
use warnings;
use diagnostics;

my $World;
print "Hello, $World\n";
```

我的计算机产生以下输出：

> Use of uninitialized value in concatenation (.) or string at - line 8 (#1)
(W uninitialized) An undefined value was used as if it were already
defined. It was interpreted as a "" or a 0, but maybe it was a mistake.
To suppress this warning assign a defined value to your variables.

为了帮助你找出什么未定义，perl 会告诉你在哪个操作中使用了未定义的值。但是请注意，perl 会优化你的程序，警告中显示的操作不一定字面出现在你的程序中。例如，`"that $foo"` 通常优化为 `"that " . $foo`，警告会提到连接（.）运算符，即使你的程序中没有 `.`。

Hello,

如你所见，`use diagnostics` 显示了警告（多亏了 `use warnings`），随后是问题的详细描述和一些可能的解决方案。由于错误消息是非致命的，程序继续照常执行。

`use diagnostics` 在开发期间很有帮助。但因为它会显著降低程序执行速度，所以不应该在生产代码中使用。

### 13.2.2 编写良好的错误消息

良好的错误消息使定位问题来源相对容易。此外，糟糕的错误消息会使查找问题变得困难，更不用说修复它了。

然而，许多程序员忽视了错误消息的重要性，编写的代码如下所示：

```
open FILE, "foo.txt" or die;
```

前面的代码未能向用户提供任何有意义的信息。如果出现问题，用户和程序员将不知道发生了什么。

以下是改进此代码的一些建议：

- 因系统失败而调用的 `die` 应始终传递 `$!` 的值。例如，`open` 可能因多种原因失败，从权限问题到非法的文件名。通过将 `$!` 传递给 `die`（如第 3.10 节所示），用户将知道程序为何以运行时错误退出。
- `die` 的字符串参数不应以换行符结尾。如果 `die` 的参数不是换行符，Perl 会自动追加文件名和停止的行号。如果多个程序包含相同的错误消息，此信息有助于定位问题的来源。
- 错误消息应指示错误发生时正在发生什么：程序是尝试打开文件进行读取还是写入？程序试图打开哪个文件？如果它试图重命名文件，旧名称和新名称分别是什么？提供此类详细信息时，用引号（"）将其括起来。如果没有这样的分隔符，很难区分空字符串和空白字符。
- 调用 `open` 时，将文件名放入变量（`$filename`）中，而不是两次写入常量值。这确保 `open` 和 `die` 接收相同的参数，而不是略有不同的值。

综合考虑所有这些要点，以下是改进后的代码版本：

```
my $filename = "foo.txt";
open FILE, $filename or
    die "Cannot open '$filename' for reading: $! ";

```

### 13.2.3 特殊标识符

你可以通过指示问题发生的包、文件和行号，使错误消息更加有用。这些值可以使用特殊标识符来获取，其值取决于上下文。这些标识符不是变量，因此不会在双引号字符串中被插值。

两个最常用的标识符是 `__LINE__` 和 `__FILE__`，它们分别展开为当前行号和文件名：

```
#!/usr/bin/perl
# filename: demonstrate-identifiers.pl

use strict;
use warnings;

print "Currently on line '", __LINE__, "'\n";
print "Currently running program '", __FILE__, "'\n";
print "Currently on line '", __LINE__, "'\n";

```

`__PACKAGE__` 类似地标识当前默认包（见第 6.1 节）。如我们所见，默认包是 `main`。

**核心提示**

特殊变量 `$0` 包含命令行上调用时的程序名，而 `__FILE__` 是出现 `__FILE__` 的文件名。如果所有代码都在单个文件中，那么 `$0` 和 `__FILE__` 将是相同的。如果代码分散在多个文件中，它们将有不同的值。

![](img/b133ee9209d599c93683011409378298_400_0.png)



 ## 13.3 污染机制

程序常常未能充分测试用户输入，从而无法防范安全风险。Perl通过"污染机制"（tainting）帮助避免此类问题。受污染的程序会怀疑来自外部世界的输入，要求此类输入在使用前必须经过过滤。

当程序以suid或sgid权限运行时，污染机制会自动激活（参见第9.7节）。程序也可以通过`-T`命令行标志显式开启污染机制。

污染机制激活后，源自程序外部的数据——来自文件、环境变量、外部程序或用户输入——被视为可疑数据。依赖于污染数据的数据也被视为受污染。

受污染的数据不得用于影响程序外部的任何事物，但`print`、`system`和`exec`的参数除外。你不能将受污染的信息发送给数据库服务器，不能在打开文件写入时使用它，也不能在重命名文件时使用它。然而，你可以将受污染的输入用作只读文件的名称。

受污染的程序还会将当前目录（`.`）从`@INC`中移除，并要求在运行其他程序之前显式设置`PATH`环境变量。这降低了有人恶意诱骗编写不当的suid程序加载错误模块或执行错误程序的可能性。

唯一去除数据污染的方法是使用`m//`（参见第5.8节），用括号捕获我们感兴趣的部分（参见第5.6.1节），并从变量`$1`、`$2`等中检索这些值。

程序应该通过指明*允许*哪些字符来进行过滤，而非哪些字符不被允许。列出我们已知安全的字符，远比希望我们已经记全了所有危险字符要安全得多。

以下程序向用户询问文件名，然后打开该文件并写入。为避免潜在问题，我们只允许字母数字字符、连字符和下划线：

```
#!/usr/bin/perl -T
# filename: filter-bad-chars.pl

use strict;
use warnings;

# Give the user a prompt
print "Enter a filename: ";

# Get the filename
my $filename = <>;
chomp $filename;

# Check that we only used safe characters
if ($filename =~ /^([-\w_]+)$/) {
    my $safe_filename = $1;

    # Open the file
    open FILE, ">$safe_filename" or
        die "Cannot write to '$safe_filename': $! ";

    # Write to the file
    print FILE "Hello, world\n";

    # Close the file
    close FILE;
}
else {
    die "Illegal characters in '$filename': Exiting ";
}
```

## 13.4 调试

在你完成编写程序一段时间后，你（或使用它的人）无疑会发现它在某些情况下会失败。这就开始了众所周知的调试过程。

### 13.4.1 使用print

或许最常用的调试工具是`print`，这个久经考验的Perl函数将信息发送到文件句柄。特殊标识符（参见第13.2.3节）可以帮助改进这些信息。

当调试信息可能干扰正常程序输出时，使用`STDERR`文件句柄而非`STDOUT`。或者，将输出发送到外部日志文件。

但当代码投入生产环境时，这样的`print`语句可能会成为问题。如何将它们从生产代码中移除，同时确保它们在调试时可用？

一种解决方案是定义一个全局的`$DEBUGGING`变量，其值为一个整数，反映你希望程序执行多少日志记录。当`$DEBUGGING`为0时，程序不显示调试信息；当`$DEBUGGING`为10时，程序显示大量信息。（这与`$dbi->trace()`使用的策略类似，参见第12.3节。）然后，每条语句和子程序可以根据`$DEBUGGING`的值来显示信息：

```
if ($DEBUGGING > 1)
{
    print STDERR "ENV{PATH} at start of sub 'foo' is '$ENV{PATH}'\n";
}

if ($DEBUGGING > 5)
{
    print STDERR "ENV at start of sub 'foo' is:\n";

    foreach my $key (sort keys %ENV)
    {
        print STDERR "'$key' => '$ENV{$key}'\n";
    }
}
```

请注意，我们的调试信息总是标明它们是在何处被调用的。

使用不同详细程度的条件调试代码，使得在程序投入生产时轻松移除此类消息，同时在需要查找和修复问题时保持它们可用。

### 13.4.2 Perl调试器

`print`是一个优秀的工具，但有时它并不足够。为此，Perl自带了一个内置调试器，通过`-d`命令行开关激活。要调试程序，在其开关列表中添加`-d`：

```
#!/usr/bin/perl -d
```

或者，在shell提示符下输入`perl -d`，后跟要调试的程序名称：

```
perl -d program.pl
```

> **核心方法**
>
> 后一种版本在调试生产程序时非常有用，因为必须存在一个有效的、可工作的版本。

Perl的调试器允许你运行和暂停程序，检查变量和子程序的当前状态，更改变量值，以及测试代码。

### 13.4.3 一个简单的程序

我们将使用一个名为`debugger-demo.pl`的简单程序来测试我们的调试器。它定义了三个词法变量——一个标量、一个数组和一个哈希——以及一个循环和一个子程序：

```
#!/usr/bin/perl -d
# filename: debugger-demo.pl

use strict;
use warnings;

# Define some lexicals
my $scalar = "hello";
my @array = qw(one two three);
my %hash = ("one" => 1,
            "two" => 2,
            "three" => 3);

# Handle a loop
foreach my $element (@array)
{
    print "Scalar: '$scalar'\n";
    print "Array element: '$element'\n";
    print "Hash: '$hash{$element}'\n\n";
}
```

```
# Handle subroutines
my $return_value;
$return_value = print_scalar_value($scalar);
$return_value = print_scalar_value(@array);
$return_value = print_scalar_value(%hash);

# Define our subroutine
sub print_scalar_value
{
    my @args = @_;
    my $value = scalar(@args);

    print "Subroutine returns '$value'\n";
    return $value;
}
```

### 13.4.4 检查简单程序

由于`debugger-demo.pl`使用了`-d`标志，运行它会给出调试器提示符：

```
Default die handler restored.

Loading DB routines from perl5db.pl version 1.07
Editor support available.

Enter h or 'h h' for help, or 'man perldebug' for more help.

main:: (/tmp/debugger-demo.pl:8):   my $scalar = "hello";
DB<1>
```

此提示符表明调试器尚未执行我们程序的第8行。现在我们可以输入调试器命令。表13.1列出了最常见的调试器命令；完整列表见`perldoc perldebug`，或在调试器提示符下输入`h`。

除上述单字母命令外，调试器还接受Perl表达式，从简单的算术到变量赋值和子程序定义。你可以通过输入`exit`退出调试器。

### 13.4.5 逐步执行程序

两个最常用的调试器命令是`s`和`n`，它们向前推进程序。`n`（next）转到我们程序的下一行，将子程序视为不可调试的内置函数来执行。相比之下，`s`（step）在必要时步入子程序，让我们进入并检查子程序执行时的内容。

例如，假设调试器位于debugger-demo.pl的第24行，此处调用了`print_scalar_value`：

```
main::(/tmp/debugger-demo.pl:24):
        $return_value = print_scalar_value($scalar);
```

| 命令 | 作用 |
|---------|---------|
| l | 列出源代码。显示当前正在检查的行，以及当前行前后的一些上下文行。可选的数字参数允许你检查不同行的源代码。 |
| - | 列出源代码的前一行（或多行）。 |
| . | 列出源代码的当前行。 |
| b | 设置断点（参见第13.4.7节）。 |
| n | 逐步执行代码（类似`s`），将子程序视为单行命令（参见第13.4.5节）。 |
| p | 打印表达式的值，如同它在`print`语句内部一样。 |
| r | 运行程序，在断点处或程序退出时停止。 |
| R | 重新启动程序。 |
| s | 单步执行代码（参见第13.4.5节）。 |
| w | 列出当前行周围的代码。 |
| x | 打印表达式的值，将数组的元素分解显示。 |

调试器命令记录在可查看和编辑的历史记录中，使用Emacs风格的控制键。其中最基本的是CONTROL-p（前一行）、CONTROL-n（下一行）、CONTROL-b（后退一个字符）、CONTROL-f（前进一个字符）、CONTROL-a（行首）和CONTROL-e（行尾）。



此时使用 `n` 会执行第24行并移动到第25行。使用 `s` 会移动到 `print_scalar_value` 的第一行，即第31行。

## 13.4.6 检查值

要检查值，请使用 `p`（`print` 的别名）和 `x`（用于扩展输出）。在查看非标量值时，最好使用 `x`，因为 `p`（类似于 `print`）在显示数组或哈希的值时不会在它们之间添加任何空格：

```
onetwothree
```

`x @array` 会产生以下输出：

```
0 'one'
1 'two'
2 'three'
```

如果我们的数组太大无法完整显示，我们可以查看数组切片（参见第2.6.3节）。例如，`x @array[0..1]` 会产生以下输出：

```
0 'one'
1 'two'
```

`x %hash` 会将 `%hash` 的内容作为数组来显示（参见第2.7.3节）：

```
0 'three'
1 3
2 'two'
3 2
4 'one'
5 lighter
```

我们可以改用 `foreach` 循环来显示哈希：

```
DB<37> foreach my $key (sort keys %hash) \
cont: { print "$key => $hash{$key}\n"; }
```

注意我们是如何通过在第一行末尾使用反斜杠 (`\`) 来将命令分成两行的。调试器将 `\-换行` 组合视为空白。

### 13.4.7 断点

Perl 调试器允许设置“断点”，即代码中执行暂停的行。这意味着我们可以使用 `r` 来运行程序直到遇到断点，这比使用 `n` 逐行执行直到那里要容易得多。

要设置断点，请使用 `b` 调试器命令，并指定应暂停执行的行：

```
b 25
```

此命令在第25行设置了一个断点。设置断点后，使用 `R` 重启程序，并使用 `r` 运行它：

```
Scalar: "hello"
Array element: "one"
Hash: "1"

Scalar: "hello"
Array element: "two"
Hash: "2"

Scalar: "hello"
Array element: "three"
Hash: "3"

Subroutine returns "1"
main::(. /test-debugger.pl:25):
    $return_value = print_scalar_value(@array);
```

调试器在第25行停止，允许我们使用 `p` 和 `x` 检查该点的程序。我们可以使用 `r` 继续执行，使用 `d` 删除断点，或使用 `exit` 退出。

### 13.4.8 使用 Emacs 调试

GNU Emacs 和 XEmacs 支持 `gud`，即“统一调试器”模式。较新版本的 `gud` 支持 Perl 调试器，以及用于 C、Java 和 Python 的调试器。

`gud` 的优势在于它提供了 Perl 程序的全屏视图，而不是默认 Perl 调试器提供的单行视图。当发生错误时，`gud` 可以直接跳转到源代码中出错的行。你还可以设置和删除断点、检查源代码，并使用菜单而非键入命令来控制调试器。要进入 gud，请键入 `M-x perldb RET`。Emacs 会询问要调试的程序名称，并将当前程序作为默认值提供。键入文件名，或按 ENTER 键调试当前程序。此时，Emacs 窗口将分成两个窗口。一个看起来像它的命令行对应窗口。第二个窗口显示被调试程序的源代码，并在当前行上显示一个箭头。关于 gud 的更多信息，可在 Emacs 附带的“Info”文档的“调试器”部分中找到。

### 13.4.9 使用 ptkdb 调试

虽然 Emacs 在外观和感觉上接近图形调试器，并且可以很容易地用 Emacs Lisp 定制，但许多程序员一直希望有更具视觉吸引力的东西。对这些请求的一个回应是 ptkdb，一个基于可移植 Tk 图形工具包的图形调试器。Tk 和 ptkdb 都可以从 CPAN 获取（参见第1.6节）；Tk 是一个较大的软件包，需要相当大的磁盘空间，而 ptkdb（可作为模块 `Devel::ptkdb` 获取）的下载和安装应该不需要太多时间。要使用 ptkdb 调试程序，请使用 `-d` 命令开关，后跟一个冒号 (`:`) 和字符串 `ptkdb`。例如，以下是 `debugger-demo.pl` 的第一行，已重写为使用 ptkdb：

```
#!/usr/bin/perl -w -d:ptkdb
```

当使用 ptkdb 调用 `debugger-demo.pl` 时，屏幕上会出现一个调试窗口（参见图13.1）。窗口的主要部分垂直分割，左侧是程序的源代码，右侧是几个选项卡。这两个部分的上方是一组用于最常用任务的按钮，例如“单步进入”、“单步跳过”、“返回”和“运行”。窗口顶部是一个菜单栏，包含标记为“control”、“data”、“stack”和“bookmarks”的菜单。源代码窗口占据了 ptkdb 窗口的大部分，当前源代码行以蓝色高亮显示。每行代码前都有一个数字，但不包含自身语句（因此无法设置断点）的代码行会被划掉。将鼠标悬停在数据结构上会弹出一个包含该结构表示的帮助气泡。与调试器的标准 `p` 和 `x` 命令不同，ptkdb 以一种类似于 `Data::Dumper`（参见第6.4.4节）的可读格式显示数据。

要设置断点，请用鼠标单击相应的代码行，然后单击“break”按钮。行号将变为红色。屏幕右侧的“BrkPts”选项卡上提供了断点列表。在此选项卡下，可以为每个断点分配条件、挂起或删除。在调试仅在特定情况下失败的程序时，条件断点非常有用。

要搜索代码中的文本字符串或正则表达式，请使用代码框架顶部的搜索框。反复按“Search”或“Regex”按钮会将光标移动到搜索项的连续出现处。

右侧框架中的另外两个选项卡提供其他实用程序：“Exprs”选项卡是 `eval` 的包装器，使得可以评估任何 Perl 表达式，包括使用被调试代码中定义的变量或子程序的表达式。“Subs”选项卡生成一个包列表（参见第6.1.1节）；双击一个包会列出该命名空间中的子程序。双击子程序名称会将光标移动到该子程序。

> **核心方法**
>
> 由于它不会干扰 STDOUT 和 STDERR 的输出，ptkdb 在调试 CGI 程序（参见第14章）时特别有用。与 X 窗口系统结合使用时，甚至可以在一台计算机上显示调试窗口，而程序在另一台计算机上执行。

## 13.5 基准测试

一旦你确认程序可以正常工作，你可能希望优化它以使其运行得更快。但在做此之前，你必须确定程序在哪里浪费了时间。毕竟，如果程序的所有时间都花在等待 SQL 查询返回或从套接字读取数据上，那么优化 `foreach` 循环将是愚蠢的。

本节描述了 `Benchmark` 和 `Devel::DProf` 模块，它们在进行此类测量时非常宝贵。

### 13.5.1 Benchmark

`Benchmark` 模块允许你测试某些 Perl 代码的速度。Benchmark 会执行代码一次或多次，并报告运行所需的时间。要进行基准测试的代码通常存储在子程序引用中（参见第4.5节）。通过向 Benchmark 传递几个子程序引用，我们可以比较两种不同实现的相对速度。

例如，我们可以使用 `Benchmark` 自动导出的 `timethis` 子程序来执行一些 Perl 代码100次：

```
use Benchmark;

my @integers = ();
foreach (0 .. 1000)
{
    push @integers, int rand 10000;
}

timethis(100, 'my @output = sort  {$a <=> $b} @integers');
```

当我在我的计算机上运行这个程序时，得到以下输出：

```
timethis 100:  0 secs ( 0.00 usr  0.00 sys =  0.00 cpu)
        (warning: too few iterations for a reliable count)
```

我的计算机执行100次迭代太快，无法测量。我们可以通过将计数增加到1,000,000来解决这个问题：

```
timethis 1000000:  2 wallclock secs
        ( 2.24 usr +  0.00 sys =  2.24 CPU) @ 446428.57/s (n=1000000)
```

要比较两种不同方法的相对速度，我们可以使用 `timethese` 子程序，其第二个参数是一个哈希引用而不是标量。（哈希键是在显示结果时使用的标签。）例如，以下代码使用 `<=>` 和 `eq` 对我们的整数进行100万次排序，以确定哪种更快：

```
use Benchmark;

my @integers = ();
foreach (0 .. 1000)
{
```



## 13.5.2 Devel::DProf

`Benchmark` 模块对于比较不同实现方案很有用，但它无法对现有程序进行性能分析。为此，你需要使用 `Devel::DProf`，这是一个可以从 CPAN 获取的模块（参见第 1.6 节），它能告诉你程序在每个子程序中花费了多少时间。

使用 `-d:DProf` 标志执行我们的程序，会创建一个名为 `tmon.out` 的日志文件，该文件记录了哪些子程序被调用以及每次调用耗时多久。`tmon.out` 并非供人类直接阅读；相反，你需要使用一个名为 `dprofpp` 的程序来解析并显示其内容。运行 `dprofpp` 后，会产生如下所示的输出：

> Total Elapsed Time = 0.05986 Seconds
> User+System Time = 0.05986 Seconds

Exclusive Times

| %Time | ExclSec | CumulS | #Calls | sec/call | Csec/c | Name |
|--------|---------|--------|--------|----------|--------|------|
| 33.4 | 0.020 | 0.030 | 2 | 0.0100 | 0.0150 | main::BEGIN |
| 16.7 | 0.010 | 0.010 | 1 | 0.0100 | 0.0100 | warnings::BEGIN |
| 0.00 | 0.000 | -0.000 | 1 | 0.0000 | - | strict::import |
| 0.00 | 0.000 | -0.000 | 1 | 0.0000 | - | strict::bits |
| 0.00 | 0.000 | -0.000 | 1 | 0.0000 | - | Exporter::import |
| 0.00 | 0.000 | -0.000 | 1 | 0.0000 | - | warnings::import |
| 0.00 | 0.000 | -0.000 | 1 | 0.0000 | - | warnings::bits |
| 0.00 | 0.000 | -0.000 | 1 | 0.0000 | - | main::foo |
| 0.00 | 0.000 | -0.000 | 1 | 0.0000 | - | main::bar |

默认情况下，`dprofpp` 会显示执行时间占程序总执行时间百分比最高的前 15 个子程序。我们可以通过 `-O` 标志来改变这一设置，指定一个数字（例如 `dprofpp -O 30 tmon.out`）。

`%Time` 列表示该子程序占用的执行时间百分比，而 `#Calls` 列显示特定子程序被调用的次数。利用这些信息，你可以轻松确定哪些子程序是程序中的性能瓶颈，并将精力集中在优化问题最严重的代码上。

有些子程序显然超出了我们的控制范围：虽然我们可以改进 `main::BEGIN`（即我们程序的主体），但无法触及 `warnings::BEGIN` 或 `strict` 中的各种子程序。

> **核心提示**
>
> *Devel::DProf* 只细分调用子程序，而不细分单条语句。对于没有子程序的程序，或者一个子程序执行许多任务的程序来说，它不是性能分析的理想对象。有时，将功能移入子程序，只是为了能够获得准确的性能分析信息，是值得的。

## 13.6 结论

软件维护和安全性是现代程序员面临的两个最重要的问题。在本章中，我们学习了如何让我们的程序更加健壮，减少错误发生的可能性，并在错误发生时帮助我们修复它们。我们具体探讨了以下主题：

-   如何使用 `strict` 和 `warnings` 模块来收紧 Perl 对正确语法的定义，
-   使用 `diagnostics` 改进 Perl 的错误消息，
-   如何在出错时编写良好的错误消息，
-   如何使用 Perl 的“污染”机制来提高程序的安全性和健壮性，
-   如何使用内置的 Perl 调试器和图形化 `ptkdb` 调试器来调试程序，以及
-   通过基准测试和性能分析来提升程序的性能。

---

# CGI 编程

## 本章主题

-   HTTP、URL 和 HTML
-   动态 Web 内容
-   为 CGI 配置服务器
-   CGI 模块
-   错误消息与调试
-   重定向
-   一些有用的方法

---

## 第 14 章

在万维网出现之前，Perl 在互联网程序员中就已经很流行了。但事实证明，Perl 的优势对 Web 开发者同样迅速地展现出了价值。

本章将从技术角度介绍 Web，并演示如何使用通用网关接口（通常称为“CGI”）编写程序。我们将大量使用标准的 Perl `CGI` 模块来完成这项工作，以极大地减少我们所需编写的代码量。

在本章结束时，你应该理解 CGI 标准及其工作原理，并能够轻松地使用 Perl 编写基本的 CGI 程序。

## 14.1 动态 Web 内容

本章描述了如何创建动态 Web 内容。创建此类内容需要基本理解三个标准：HTTP（超文本传输协议）、URL（统一资源定位符）和 HTML（超文本标记语言）。

### 14.1.1 HTTP

HTTP 是用于大多数 Web 流量的客户端-服务器协议。Web 浏览器，如 Netscape Navigator 和 Internet Explorer，是最明显的 HTTP 客户端例子。最流行的 HTTP 服务器是开源的 Apache 和微软的 IIS。

HTTP 事务由客户端发起的请求、服务器的响应以及连接的终止组成。请求和响应是“无状态的”，既不继承来自先前事务的信息，也不会为后续事务留下提示。

HTTP 支持多种“请求方法”，这些方法作为请求的第一个单词发送。GET 是最简单和最常用的方法。以下请求使用 HTTP 版本 1.0 向 HTTP 服务器请求文档 `/a/b/c/d.html`：

```
GET /a/b/c/d.html HTTP/1.0
```

HTTP 请求可以包含一个或多个头部，它们是描述用户浏览器或请求的名称-值对。例如，以下请求包含了 `User-Agent` 头部，该头部通常用于标识浏览器的名称和版本：

```
GET /a/b/c/d.html HTTP/1.0
User-Agent: Mozilla 10.0
```

GET 请求通过在 URL 后附加一个问号 (`?`)，然后跟上一个或多个由符号 (`&`) 分隔的名称-值对来向服务器传递参数：

```
GET /a/b/c/d.html?arg1=val1&arg2=val2 HTTP/1.0
```

HTTP 服务器的响应由一个响应码、零个或多个头部、一个空行和一个主体组成：

```
HTTP/1.1 200 OK
Date: Fri, 28 Sep 2001 09:10:15 GMT
Content-Type: text/html

<html><body>Foo</body></html>
```

服务器的响应以其支持的最高版本的 HTTP 开始。随后是“200”（“OK”）响应码，表示成功。服务器可以从几十个响应码中选择，表示各种可能的情况。

头部提供了关于响应的附加信息。在此示例中，`Date` 头部表示请求的文件上次修改的时间，并表明其内容是 HTML 格式的文本。其他常见的内容类型有 `text/plain`、`image/jpeg` 和 `image/png`。这种类型/子类型格式借鉴了 MIME 标准，该标准使得电子邮件附件成为可能。

`HEAD` 请求方法与 `GET` 相同，但表明客户端只对响应头部感兴趣：

```
HEAD /a/b/c/d.html HTTP/1.0
```

`POST` 请求方法克服了在路径中传递名称-值对的笨拙方式，也更为可靠。在 POST 请求中，名称-值对在初始请求行之后、一个空行之后传递：

```
POST /a/b/c/d.html HTTP/1.0

arg1=val1&arg2=val2
```

### 14.1.2 URLs

URL 唯一地标识互联网上的文档，并作为 Web “地址”。URL 指定了一个协议、一个服务器名称和一个路径。`ftp://ftp.example.com/foo.txt` 指的是可通过 `ftp.example.com` 上的 FTP 获取的文档 `foo.txt`。同样，`http://www.example.com/foo.html` 指的是通过 `www.example.com` 上的 HTTP 获取的文档 `/foo.html`。URL 中的路径不一定与 HTTP 服务器文件系统上的路径相对应。

某些字符，如空格和 ?，无法在 URL 中安全传输。这些字符会被替换为 `%`，后跟相关字符的十六进制 ASCII 码。（此过程称为“URL 编码”。）因此，空格（ASCII 0x20）在 URL 内变为 `%20`，?（ASCII 0x3F）变为 `%3F`。

### 14.1.3 HTML

HTML 允许我们使用“标签”来描述和设计文本文档。每个标签以 `<` 开始，以 `>` 结束，例如 `<hr>`（绘制一条水平

许多标签成对出现，用于描述起始标签和结束标签之间的文本。因此，`<p>Foo</p>` 将 `Foo` 变为一个段落，而 `<title>Bar</title>` 将 `Bar` 设为文档标题。HTML 文档必须以 `<html>` 标签开头，以 `</html>` 标签结尾。HTML 文档通常分为“头部”（由 `<head>` 和 `</head>` 包围）和“主体”（由 `<body>` 和 `</body>` 分隔）。

要在 HTML 文档中插入字面意义上的 `<` 或 `>`，请分别使用 `&lt;` 和 `&gt;`。这只是众多预定义“实体”中的两个，这些实体允许你将几乎任何字符插入到 HTML 文档中。

许多标签接受一个或多个“属性”，即修饰标签行为的名称–值对。例如，`img` 标签用于在文档中插入图像，其 `src` 属性指定了要插入图像的 URL。因此，HTML 代码 `<img src="/image.jpeg">` 会将图像 `image.jpeg` 插入到当前文档中。

HTML 文档可以包含指向其他文档的链接（因此有“超文本”一词），使用 `<a>` 标签，其 `href` 属性包含目标文档的 URL。在下面的句子中，点击“总统先生”这几个字会将用户带到 http://www.whitehouse.gov/：

```
<p>Hi, <a href="http://www.whitehouse.gov/">Mr. President</a>.</p>
```

### 14.1.4 HTML 表单

使用 `<form>` 标签创建的 HTML 表单允许用户通过浏览器内部的图形元素向某个 URL 发送名称–值对。浏览器决定这些表单元素的外观和风格。

大多数 HTML 表单元素使用 `<input>` 标签创建，其中 `name` 属性决定元素的名称，`type` 属性指示其外观。（因此，只需更改 `type` 属性的值，我们就可以将复选框变成单选按钮，或将文本字段变成隐藏字段。）

每个表单必须至少有一个“提交”按钮，创建方式如下：

```
<input type="submit" value="Enter your values">
```

`value` 属性决定按钮在用户屏幕上显示的文本内容。当用户点击此按钮时，浏览器会将表单内容发送到 `<form>` 标签的 `action` 属性中指定的 URL，使用 `method` 属性中指定的请求方法（GET 或 POST）。例如，以下表单将使用 POST 方法将其名称–值对发送到 http://www.example.com/cgi-bin/foo.pl：

```
<html>
    <head>
        <title>Submit this form!</title>
    </head>
    <body>
    <form action="http://www.example.com/cgi-bin/foo.pl" method="POST">
        <input type="submit" value="Submit the form">
    </form>
    </body>
</html>
```

HTML 表单支持以下元素类型：

- 文本字段允许用户输入单行文本：

```
<input type="text" name="myfield">
```

`value` 属性允许你为文本字段设置默认值。

- 隐藏字段与文本字段类似，但在用户的浏览器中不可见：

```
<input type="hidden" name="my-hidden-field" value="foo">
```

它们有助于从一个页面到另一个页面传递状态，但精明的用户可以轻易查看和修改它们，因此必须保持安全的信息绝不应放在隐藏字段中。

- 单选按钮允许用户从多个不同选项中进行选择。通常，你会使用多个具有相同 `name` 属性但不同 `value` 属性的单选按钮。浏览器确保同一时间只能选中给定名称的一个单选按钮。`selected` 属性（不带任何值）指示默认应勾选哪个单选按钮：

```
<input type="radio" name="radio" value="1" selected>1
<input type="radio" name="radio" value="2">2
<input type="radio" name="radio" value="3">3
```

- 复选框让用户做出“是或否”的决策。每个复选框通常有唯一的名称，但多个复选框共享一个名称也是允许的。`value` 参数决定表单提交时向 HTTP 服务器发送什么值；没有 `value` 参数的复选框在激活时设置为 `on`，否则设置为空字符串（`""`）。例如：

```
<input type="checkbox" name="checkbox-1" checked>1
<input type="checkbox" name="checkbox-2">2
<input type="checkbox" name="checkbox-3">3
```

- 选择列表的工作原理与单选按钮类似，但显示的是下拉菜单而不是按钮列表。每个有效选项都有一个值（在 `value` 参数中命名），以及一些显示文本：

```
<select name="selector">
    <option value="1">one</option>
    <option value="2">two</option>
    <option value="3">three</option>
</select>
```

要让用户输入多行文本，必须使用 `<textarea>` 标签。`rows` 和 `cols` 属性告诉浏览器显示多少行和列。`<textarea>` 和 `</textarea>` 之间的所有内容都作为默认文本显示：

```
<textarea name="comments" rows="10" cols="60">
Enter your comments here.
</textarea>
```

## 14.2 CGI

HTTP 客户端无法知道 HTTP 响应正文是来自磁盘文件还是由程序动态生成的。CGI，即“通用网关接口”（Common Gateway Interface），是一个标准 API，定义了 Web 服务器如何向外部程序传递信息。

CGI 可以总结如下：

- 程序通过环境变量（即 `%ENV` 哈希）接收大部分信息。
- 通过 `POST` 方法提交的用户输入被发送到 `STDIN`。
- 程序写入 `STDOUT` 的任何内容都会发送到用户的浏览器。
- 程序写入 `STDERR` 的任何内容都会发送到服务器错误日志。

由于 HTTP 的特性，CGI 程序只有一次机会从用户那里读取输入，并且只能发送一次输出。除此之外，CGI 程序与其命令行对应物一样强大。

### 14.2.1 为 CGI 配置 Apache

很少有网站完全由 CGI 程序组成。这意味着 HTTP 服务器必须能够区分 CGI 程序（应该执行）和静态文件（应该原样返回）。流行的开源 Apache 服务器提供了多种不同的方式来实现这种区分。

最简单的方法是使用 `ScriptAlias` 配置指令，指定特定目录中的所有文件都应被视为 CGI 程序。在 Apache 配置文件 `httpd.conf` 中放置这样一行，表示任何以 `/cgi-bin/` 开头的 URL 都将导致执行 `/usr/local/apache/cgi-bin/` 中的程序：

```
ScriptAlias /cgi-bin/ /usr/local/apache/cgi-bin/
```

> **核心提示**
> 默认的 Apache 安装通常会定义一个 ScriptAlias 目录。请检查你系统中的 `httpd.conf`。

有关下载和配置 Apache（包括 `ScriptAlias` 指令）的更多信息，请阅读 http://www.apache.org/ 上的详尽文档。

### 14.2.2 一个简单的 CGI 程序

编写 CGI 程序从来都不是特别困难。然而，Lincoln Stein 的 CGI 模块（Perl 发行版的一部分）让我们能够忽略 CGI 标准的许多底层细节，集中精力编写程序。这个程序演示了如何使用 CGI 模块：

```perl
#!/usr/bin/perl -T
# filename: howdy.pl

use strict;
use warnings;

# Turn on autoflush
$| = 1;

# Bring in the CGI module
use CGI;

# Create an instance of CGI
my $query = new CGI;

# Send a Content-type header
print $query->header("text/html");

# Begin the HTML
print $query->start_html(-title => "Howdy!");

# Print some basic info
print "<p>Howdy!</p>\n";

# Print the current time
my $now = localtime;
print "<p>It is now '$now'.</p>\n";

print $query->end_html;
```

`howdy.pl` 演示了我们编写 CGI 程序时将使用的大部分技术：

- 始终使用 `strict`、`warnings` 和 `-T` 标志。互联网是一个危险的地方，很难预测用户会向你的程序发送什么样的输入。
- 通过设置 `$|` 开启自动刷新。缓冲输出可能更高效，但意味着用户必须等待更长时间才能在屏幕上看到结果。
- `howdy.pl` 创建了一个 CGI 实例，然后在其上调用了三个常用方法：`header` 发送基本响应头（包括 Content-type 头），`start_html` 返回 HTML 文档的标准开头，`end_html` 返回 HTML 文档的标准结尾。忘记发送 Content-type 头可能是 CGI 初学者最常犯的错误。通过在创建 CGI 实例后立即调用 `header` 来避免这个问题。
- 由于写入 STDOUT 的任何内容都会发送到用户的浏览器，我们可以用 `print` 动态创建 HTML 文档。

如果我们将 `howdy.pl` 放在 `www.coreperl.com` 的 CGI 目录中，可以通过请求 URL `http://www.coreperl.com/cgi-bin/howdy.pl` 来查看其输出。Web 服务器收到请求后，执行 `howdy.pl`，并将程序的输出返回给我们的 HTTP 客户端。

### 14.2.3 检索参数

正如我们所见，HTTP 请求可以设置一个或多个参数，既可以在查询字符串中（即在 URL 中问号之后），也可以在请求正文中（使用 POST 请求方法）。CGI 模块会在两个地方查找名称–值对，并根据需要对 URL 编码字符进行转义。

要检索参数的值，将参数名称传递给 `param` 方法：

```perl
my $query = new CGI;
my $firstname = $query->param('firstname');
my $lastname = $query->param('lastname');
```

不带任何参数调用时，`param` 返回已定义参数名称的列表：

 ```
my $query = new CGI;
my @param_names = $query->param();

foreach my $name (@param_names)
{
	print "<p>'$name' => '",
		$query->param($name), "'</p>\n";
}
```

## 14.2.4 将表单作为电子邮件发送

CGI 的一个常见用途是将 HTML 表单的内容作为电子邮件发送。如果我们假设 HTML 表单定义了名为 `recipient`、`sender` 和 `comments` 的文本字段，我们可以通过将值传递给 `Mail::Sendmail` 导出的 `sendmail` 子程序（参见第 10.3.4 节）来发送电子邮件：

```
#!/usr/bin/perl -T
# filename: send-comments.pl

use strict;
use warnings;

use CGI;
use Mail::Sendmail;

# 开启自动刷新
$| = 1;

# 创建 CGI 的一个新实例
my $query = new CGI;

# 发送 MIME 头
print $query->header("text/html");

# 开始 HTML
print $query->start_html(-title => "邮件状态");

# 创建消息
my %message = ('To' => $query->param('recipient'),
				'From' => $query->param('sender'),
				'Subject' => '来自网络的评论',
				'Message' => $query->param('comments'));
```

```
# 发送邮件
if (sendmail %message)
{
    print "<p>邮件发送成功。</p>\n";
}
else
{
    print "<p>发送邮件出错：'$Mail::Sendmail::log'。</p>\n";
}
```

```
print $query->end_html();
```

以下 HTML 文档可与这个版本的 send-comments.pl 一起使用，通过 Web 发送电子邮件：

```
<html>
    <head><title>发送邮件</title></head>

    <body>
        <form method="POST" action="/cgi-bin/send-comments.pl">
            <p>发件人: <input type="text" name="sender"></p>
            <p>收件人: <input type="text" name="recipient"></p>
            <p>评论内容: <input type="text" name="comments"></p>

            <p><input type="submit" value="发送邮件"></p>
        </form>
    </body>
</html>
```

当 HTML 表单被提交时，评论内容将被发送到 `recipient` 中指定的电子邮件地址。

## 14.3 错误消息和调试

调试 CGI 程序通常比调试类似的独立程序更困难（也更令人沮丧）。这是因为你直接调用独立程序，而 CGI 程序是由你为 Web 服务器调用的，以响应 Web 浏览器提交的 HTTP 请求。

首先查看线索的地方是 HTTP 服务器的错误日志。Apache 的错误日志默认安装在 /usr/local/apache/log/error-log 中，其中会包含你的程序可能生成的任何错误或警告。如果你不确定哪里出了问题或为什么出错，可以考虑使用 diagnostics 模块，它通常提供有用的建议。

大多数 CGI 程序的问题可以通过检查错误日志并在你的程序中大量添加 `print` 和 `warn` 语句来调试。

本节中的技巧是对第 13.4.2 节和第 13.4.9 节中描述的内置和图形化 ptkdb 调试器的补充。

### 14.3.1 命令行执行

使用 CGI 模块的 CGI 程序在从命令行调用时会正常执行。你甚至可以将名称-值对传递给程序：

```
./mycgi.pl foo=bar arg1=val1
```

`mycgi.pl` 将表现得好像 `foo` 和 `arg1` 参数是在 HTML 表单中设置的一样。

你可以通过导入 -debug 来开启额外的调试功能，例如从 STDIN 读取参数的能力：

```
use CGI qw(-debug);
```

你可以同样使用 -no-debug 来关闭所有命令行调试功能：

```
use CGI qw(-no-debug);
```

### 14.3.2 CGI::Carp

Carp 是 Perl 发行版的一部分，它使 Perl 的标准错误消息更详细。`CGI::Carp` 也随 Perl 提供，它将此功能扩展到 CGI 领域，确保发送到 HTTP 服务器错误日志的消息包含完整、有效的时间戳。

此外，从 `CGI::Carp` 导入子程序 `fatalsToBrowser` 会将致命错误消息（但不包括警告和非致命错误）发送到用户的浏览器，以及错误日志：

```
use CGI::Carp qw(fatalsToBrowser);
```

`fatalsToBrowser` 在开发 Web 应用程序时可能是一个极好的帮助。但是，请确保在应用程序投入生产时将其移除——否则，你的用户可能会看到你的错误消息，这可能会相当尴尬。

### 14.3.3 Dump

另一个常见问题是意外地错误拼写一个或多个 HTML 表单参数。`use warnings` 和 `use strict` 可以防止程序使用未声明的变量，但无法检查 `param` 的参数。

CGI 模块的 Dump 方法（注意大小写）可以通过列出传递给程序的所有名称-值对来帮助我们发现此类问题。它不仅可以识别此类拼写错误，还可以让我们确切了解用户的浏览器正在提交什么。

Dump 返回一个包含 HTML 格式的名称-值对列表的字符串，然后你可以在 CGI 程序中包含它：

```
#!/usr/bin/perl -T
# filename: demo-dump.pl

use strict;
use warnings;

use CGI;

# 开启自动刷新
$| = 1;

# 创建 CGI 的一个新实例
my $query = new CGI;

# 发送 MIME 头
print $query->header("text/html");

# 开始 HTML
print $query->start_html(-title => "邮件状态");

# 显示我们接收到的名称-值对
print $query->Dump();

print $query->end_html();
```

## 14.4 重定向

到目前为止，我们只考虑了 HTTP 响应码作为指示成功或失败的手段。但响应码的作用远不止于此。例如，302（“重定向”）状态码告诉 HTTP 客户端发出第二个请求。302 HTTP 响应通常包含一个 Location 头，其值是客户端应指向新请求的 URL。

### 14.4.1 redirect()

要生成 302 响应，请使用 CGI 模块的 redirect 方法：

```
# 获取新 URL
my $new_url = 'http://www.coreperl.com/';

# 创建一个 CGI 实例
my $query = new CGI;

# 将用户的浏览器定向到 $new_url
print $query->redirect($new_url);
```

前面的代码产生以下输出：

```
Status: 302 Moved
Location: http://www.coreperl.com/
```

如你所见，响应由一个 302 状态码和一个带有目标 URL 的 Location 头组成。

> **核心提示**
>
> 由于 Location 是一个头，它必须与其他 HTTP 头一起发送，而不是在分隔头和内容的空行之后。因此，在调用 `$query->redirect()` 之前，不应调用 `$query->header()`。

### 14.4.2 “感谢”页面

许多 CGI 程序在处理用户输入后显示一个“感谢”页面。我们可以从程序内部创建并发送这样一个文档，但这意味着站点的编辑和设计人员必须修改程序——或者要求程序员修改程序——每次他们想更改“感谢”页面的文本或样式时。将“感谢”页面保存在静态 HTML 文件中，允许这些非程序员在需要时随时修改文件。

以下程序演示了此技术，在将两个 HTML 表单元素（name 和 email）的值写入磁盘后发送一个 302 响应：

```
#!/usr/bin/perl -T
# filename: write-and-redirect.pl

use strict;
use warnings;
use CGI;
use Fcntl qw(:flock);

# 开启自动刷新
$| = 1;

# 创建一个 CGI 实例
my $query = new CGI;

# 获取表单元素
my $name = $query->param("name") || "";
my $email = $query->param("email") || "";

my $logfile = "/tmp/write-log";

# 将表单元素保存到磁盘
if (open LOG, ">>$logfile")
{
    # 锁定文件句柄
    my $status = flock LOG, LOCK_EX;
    die "无法锁定 '$logfile': $! " unless $status;

    # 打印 $name, $email，用制表符分隔
    print LOG "$name\t$email\n";

413 第14章 CGI编程

    # 解锁文件句柄
    flock LOG, LOCK_UN;

    # 关闭日志
    close LOG;

    # 将它们定向到感谢页面
    print $query->redirect("/thanks.html");
}
```

```
# 如果我们无法打开日志文件，则打印错误消息
else
{
    print $query->header;
    print $query->start_html(-title => "错误!");
    print "<p>无法打开日志文件进行写入：'$!'</p>";
    print $query->end_html;
}
```

### 14.4.3 广告推荐

网站通常记录用户每次点击广告横幅时的信息。你可以很容易地用 CGI 程序实现这一点：所有横幅都链接到同一个 CGI 程序，而不是直接链接到广告商的网站。CGI 程序被调用时带有一个 target 参数，其值是广告商网站的 URL。一旦 CGI 程序记录了所有必要的信息，它就会将用户的浏览器重定向到 target 参数的内容：

```
#!/usr/bin/perl -T
# filename: redirect-url.pl

use strict;
use warnings;
use CGI;
use Fcntl qw(:flock);

# 开启自动刷新
$| = 1;

# 设置日志文件
my $logfile = "/web/redirect-log.txt";
```



 ## 14.4 重定向

```
# Create an instance of CGI
my $query = new CGI;

# Get the URL to which the user should be redirected
my $target = $query->param("target") || "";

# Log the target to disk
if (open LOG, ">>$logfile")
{
    # Lock the file
    flock LOG, LOCK_EX;

    # Get the current date and time
    my $now = localtime(time);

    # Log the current time, the URL, and the user's remote address
    print LOG "$now\t$target\t", $query->remote_addr, "\n";

    # Unlock the file
    flock LOG, LOCK_UN;

    close LOG;
}
# If the logfile could not be opened, die elegantly
else
{
    # Send a warning to the HTTP server's error log
    warn("Error opening '$logfile': $!");

    # Send something to the user's browser
    print $query->header("text/html");
    print $query->start_html(-title => "Error");

    print "<p>There was an error opening the logfile '$logfile'.
            Please contact the webmaster.</p>";

    print $query->end_html;

    die "Could not open $logfile: $! ";
}

# Now redirect to the target
print $query->redirect($target);
```

## 14.5 更多 CGI 方法

本节介绍 CGI 模块提供的一些其他常用方法。完整的文档可通过 `perldoc CGI` 查阅。

### 14.5.1 remote_host

此方法返回发送 HTTP 请求的计算机名称。如果主机名不可用，则返回 IP 地址。例如，如果来自 the-tech.mit.edu 的 HTTP 请求调用了某个 CGI 程序，该程序可以包含以下代码：

```
my $remote = $query->remote_host;
```

`$remote` 将包含 the-tech.mit.edu 或 18.187.1.156，它们指向同一台计算机。HTTP 服务器通常配置为跟踪 IP 地址而非主机名，因为主机名解析会带来额外的负载。

如果用户通过另一台计算机（称为"代理"）连接，则 `remote_host` 将反映代理的地址，而不是 HTTP 客户端的地址。

### 14.5.2 script_name

`script_name` 方法返回当前正在执行的 CGI 程序的 URL。它不包含任何关于程序状态的信息。

> **CORE 注意**
> `script_name` 与 `$0` 不同，`$0` 是返回当前程序名称的内置变量。`$0` 包含程序的名称，而 `script_name` 返回其 URL。

例如：

```
#!/usr/bin/perl -T
# filename: whoami.pl

use strict;
use warnings;
use CGI;
```

```
# Turn on autoflush
$| = 1;

my $query = new CGI;
print $query->header("text/html");

# Get the current script's name
my $script_name = $query->script_name();

# Start the HTML output
print $query->start_html(-title => "Who am I?");

# Print both variables
print "<p>\$0' = '$0'</p>\n";
print "<p>\$script_name' = '$script_name'</p>\n";

print $query->end_html;
```

> **CORE 方法**
> 
> 使用 `script_name` 和 `self_url`，而不要使用程序的名称。这样可以避免程序被重命名时出现问题。

![](img/b133ee9209d599c93683011409378298_436_0.png)

### 14.5.3 referer

HTTP 请求通常包含一个 `Referer` 头部——自标准制定之初就拼写如此——标明用户从哪个 URL 访问到你的网站。如果页面 `foo.com` 包含指向 `bar.com` 的链接，点击该链接到 `bar.com` 时会发送一个类似如下的头部：

```
Referer: foo.com
```

通过检查网站的"referer 日志"，公司可以了解在 `nytimes.com` 上投放的广告是否比在 `cnn.com` 上获得了更多响应。有些 referer 日志集成在主 HTTP 服务器日志文件中，而另一些则存放在单独的文件中。

## 14.6 小结

在本章中，我们介绍了 Perl 最流行的用途之一——编写 CGI 程序。具体来说，我们讨论了：

- HTTP、URL 和 HTML 的标准，
- CGI 程序的工作原理，
- 使用 CGI 模块，
- 如何配置 Apache 来执行 CGI 程序，
- 调试 CGI 程序，以及
- 重定向。

在下一章中，我们将在已有内容的基础上，创建更高级的 CGI 程序。

---

# 高级 CGI 编程

## 本章主题

- 注册
- Cookie
- 个性化
- 图形输出
- 模板

---

# 第 15 章

在上一章中，我们编写了一些为 Web 生成简单动态内容的 CGI 程序。本章将更进一步，展示更复杂的 CGI 程序以及专业程序员需要掌握的技术。

我们首先从一个简单的应用级注册机制开始。许多网站希望将内容限制为注册用户，而这是实现该目标的一种常见方式。

接下来，我们介绍 HTTP Cookie——HTTP 服务器可以在用户浏览器中设置的变量。Cookie 是任何复杂 Web 应用程序的重要组成部分，尤其在我们想要为单个用户个性化内容时。然后我们简要介绍个性化，它利用 Cookie 来跟踪用户的身份和偏好。

许多程序员忘记了 CGI 程序不仅可以生成 HTML 文件，还可以创建图形。我们介绍 GD 模块，它让我们可以在程序中绘制图形；以及 PNGgraph 模块，它使创建复杂的图表变得轻而易举。

最后，我们介绍模板，它允许我们将 Perl 代码与静态 HTML 混合使用。这使我们能够创建动态生成的页面，而无需强迫设计师阅读和修改我们的代码。

**422 第 15 章 高级 CGI 编程**

学完本章后，你应该理解如何将 CGI 程序集成到你的网站中，执行静态文件本身无法完成的各种任务。

## 15.1 用户注册

许多网站将部分或全部内容限制为注册用户。虽然这可能变得很复杂，但该功能可以通过两个简单的 CGI 程序来实现：一个用于捕获注册信息，另一个用于向已验证的用户显示内容。

### 15.1.1 注册程序

我们的注册程序 `register.pl` 期望从 HTML 表单接收三个参数——用户名、电子邮件和密码。如果这些参数已定义，且没有其他用户已选择该用户名，`register.pl` 会将用户信息保存在 DBM 文件中（参见第 8.3.1 节）。DBM 不如 XML 流行和可移植，但它比 TAB 分隔文件快得多，尤其是随着记录数量的增长。

为了存储哈希的哈希，我们将使用 MLDBM。MLDBM 需要底层 DBM 库来存储和检索信息；在此例中，我们使用 Tie::DB_Lock，它为我们处理锁定问题。我们还使用 Storable 后端存储机制，而不是默认的 Data::Dumper。

几乎永远不要将未加密的密码存储在文件系统上，这是一个糟糕的做法。因此，我们将使用 CPAN 上的 Digest::MD5 模块（参见第 1.6 节）通过单向哈希函数对密码进行加密。程序始终可以通过使用 MD5 加密用户的输入并与存储的结果进行比较，来判断用户是否输入了正确的密码。然而，一旦密码被加密，就没有切实可行的方法来检索原始密码。

最后，`register.pl` 从 CGI 导入了 `:standard` 标签组，该标签组定义了大量用于定义 HTML 标签的子程序。例如，p 子程序会将其参数包裹在 `<p>` 和 `</p>` 中，而 h1 子程序会将其参数转换为 `<h1>` 标题。这些子程序通常能使代码更具可读性，并减少手动输入时忘记关闭标签的可能性：

```
#!/usr/bin/perl -T
# filename: register.pl
```

```
use strict;
use warnings;

use CGI qw(:standard);             # import HTML subroutines
use MLDBM qw(Tie::DB_Lock Storable); # MLDBM with locking
use Digest::MD5 qw(md5_hex);      # Use MD5 to encrypt passwords

# Turn on autoflush
$| = 1;

# Give each parameter a long name, for error messages
my %parameters = ("username" => "Your username",
                  "email"    => "Your e-mail address",
                  "password" => "Your Password");

# Where will the user info file be?
my $userinfo = "/web/users.dbm";

# Create an instance of CGI
my $query = new CGI;

# Send a MIME header
print $query->header("text/html");

# ------------------------------------------------------
# Check to ensure that each parameter has a value
# ------------------------------------------------------

my $error_message;
foreach my $parameter_name (sort keys %parameters)
{
    $error_message .= li($parameters{$parameter_name})
        unless $query->param($parameter_name);
}

# If $error_message is defined, tell the user what was missing
if ($error_message)
{
    print $query->start_html(-title => "Missing information!");
    print h1("Missing information");
    print p("You were missing the following required fields",
             "from your form:");
    print ol($error_message);
    print $query->end_html;
    exit;
}
# ------------------------------------------------------
```



## 15.1.2 下载程序

用户注册后，我们将允许他们通过第二个 HTML 表单和 CGI 程序来查看或下载受限内容。

> **核心说明**

查看和下载的唯一区别在于 Content-type 头部。浏览器通常会尝试显示它能处理的所有内容，只将那些没有查看器的文档保存到磁盘。要强制浏览器下载文档，请将 Content-type 设置为 `application/octet-stream`。

![image](img/b133ee9209d599c93683011409378298_444_0.png)

# 高级 CGI 编程

此 HTML 表单要求用户输入其用户名、密码以及他们希望检索的文件名：

```
<html>
    <head>
        <title>Download software</title>
    </head>
    
    <body>
        
        <h1>Download software</h1>
        
        <form method="POST" action="/cgi-bin/download.pl">
            <table>
                <tr>
                    <td>Your username:</td>
                    <td><input type="text" name="username"></td>
                </tr>
                <tr>
                    <td>Your password:</td>
                    <td><input type="text" name="password"></td>
                </tr>
                <tr>
                    <td>File to download</td>
                    <td>
                        <select name="file">
                            <option value="file1.gz">File #1
                            <option value="file2.gz">File #2
                        </select>
                    </td>
                </tr>
            </table>
            <input type="submit">
        </form>
    </body>
</html>
```

`download.pl` 是此表单调用的 CGI 程序，它接收用户名、密码和文件参数。它使用 MLDBM 以只读模式打开注册文件，并将用户密码的加密版本与存储的值进行比较。如果匹配，`download.pl` 将返回文件的内容。

## 核心安全

> 请注意 `download.pl` 如何去除文件名中的前导 `.` 和 `/` 字符，以确保恶意用户不会试图从磁盘的其他位置下载文件。

![image](img/b133ee9209d599c93683011409378298_446_0.png)

```
#!/usr/bin/perl -T
# filename: download.pl

use strict;
use warnings;
use CGI qw(:standard);               # import HTML subroutines
use CGI::Carp qw(fatalsToBrowser);  # show errors on the browser
use MLDBM qw(Tie::DB_Lock Storable); # Use MLDBM with locking
use Digest::MD5 qw(md5_hex);         # Use MD5 to encrypt passwords

$ENV{PATH} = '';

# Turn on autoflush
$| = 1;

# Create an instance of CGI
my $query = new CGI;

# Where will the user info file be?
my $userinfo = "/web/users.dbm";

# ---------------------------------------------------------
# Check user authentication
# ---------------------------------------------------------

my %users;
tie %users, "MLDBM", $userinfo, 'rw' or die "Error tying \%user: $! ";

my $username = $query->param('username');
my $password = $query->param('password');

# ---------------------------------------------------------
# If there is already a user by this name, then exit
# ---------------------------------------------------------
if ((exists $users{$username}) and
    ($users{$username}->{password} eq md5_hex($password))) {
    # Get the filename
    my $form_file = $query->param('file');

    # Remove leading / and . characters
    $form_file =~ s|^[/.]+||g;

    # Open the file
    open FILE, "/downloads/$form_file" or
        die "Cannot open '$form_file' for reading: $! ";

# Send a header indicating binary data
print $query->header("application/octet-stream");

# Now send the file
print while (<FILE>);

# Close the file, and exit
close FILE;
}
```

```
# -------------------------------------------------------------------
# If the username isn't registered, or if the password doesn't match,
# then give the user an error message.
# -------------------------------------------------------------------
else
{
    print $query->header("text/html");

    print $query->start_html(-title => "Bad user name/password combination");
    print h1("Bad user name/password combination");
    print p("Sorry, but this user name/password combination does not exist. ");
    print $query->end_html;
}

untie %users;
```

## 15.2 Cookies

HTTP 是一种无状态协议，这意味着每个事务都存在于一个上下文真空中。虽然这降低了协议的复杂性，但它意味着网站无法在单个事务之外跟踪特定用户。解决这个问题的一个常见方法是使用 HTTP cookies，它允许服务器在用户的计算机上存储状态信息。

### 15.2.1 Cookies 提供状态

当服务器返回 HTTP 响应时，它可以随附发送一个或多个 `Set-Cookie` 头部。每个 `Set-Cookie` 头部在用户的计算机上设置一个名为“cookie”的名称-值对。例如，对 `www.lerner.co.il` 的 HTTP 请求的响应包含以下头部：

```
Set-Cookie: AF_SID=8cc93b183ff002c325526c64c4eaf; path=/
```

Web 浏览器会将此名称-值对与发送它的站点关联起来。下次它向 `www.lerner.co.il` 发送 HTTP 请求时——并且 cookie 只会返回给设置它们的域——它会包含一个 `Cookie` 头部，提醒服务器该 cookie 的值：

```
Cookie: AF_SID=8cc93b183ff002c325526c64c4eaf
```

Cookies 似乎将 HTTP 变成了一个有状态的协议，并且看起来像是程序员的万能药。然而，使用 cookies 时有理由保持谨慎：

-   HTTP 连接通常是未加密的，允许窃听者读取你的 cookie 值。如果 Web 应用程序使用 cookie 作为唯一的识别特征，那么一个被劫持的 cookie 至少和用户密码一样有价值。
-   Cookies 通常存储在用户文件系统的文本文件中。用户可以在没有浏览器的情况下编辑和删除 cookies。
-   浏览器可能会在没有警告的情况下丢弃 cookies。
-   Cookies 跟踪的是浏览器的活动，而不是用户的活动。如果用户从另一台计算机浏览，第一台计算机上的 cookies 可能不可用。

尽管存在这些缺点，cookies 已经成为大多数 Web 应用程序不可或缺的一部分，因为它们非常方便。

### 15.2.2 读写 cookies

要从 CGI 程序中检索一个 cookie，请使用 CGI 对象的 `cookie` 方法：

```
my $value = $query->cookie('cookie_name');
```

虽然我们以类似的方式检索 cookies 和参数，但这两个命名空间之间没有重叠。因此，我们可以有一个名为 `username` 的参数和一个完全无关的名为 `username` 的 cookie。

要在用户的浏览器上设置一个 cookie，我们使用 `cookie` 方法创建一个新的 cookie 对象。然后我们使用 `header` 方法将该 cookie 对象插入到 HTTP 响应头部中。到目前为止，我们只使用 `header` 发送了 `Content-type` 头部；正如这个例子所示，它同时发送了 `Set-Cookie` 头部和 `Content-type`：



```perl
# 创建 cookie
my $cookie = $query->cookie(-name => "cookie_name",
                                  -value => "cookie_value",
                                  -expires => "+1y");
```

```perl
# 发送 HTTP 响应头（Content-Type 和 Set-Cookie）
print $query->header(-type => "text/html",
                                  -cookie => $cookie);
```

这个 cookie 的名称为 `cookie_name`，值为 `cookie_value`，并在设置后一年过期。（perldoc CGI 列出了用于设置相对过期日期的符号。）

要在同一 HTTP 响应中设置多个 cookie，请使用匿名数组引用：

```perl
# 创建第一个 cookie
my $cookie1 = $query->cookie(-name => "cookie_name_1",
                                  -value => "cookie_value_1",
                                  -expires => "+1y");
```

```perl
# 创建第二个 cookie
my $cookie2 = $query->cookie(-name => "cookie_name_2",
                                  -value => "cookie_value_2",
                                  -expires => "+1y");
```

```perl
# 发送 HTTP 响应头（Content-Type 和 Set-Cookie）
print $query->header(-type => 'text/html',
                                  -cookie => [$cookie1, $cookie2]);
```

以下 CGI 程序将 cookie 用作计数器。每次调用 CGI 程序都会为该特定浏览器递增计数器：

```perl
#!/usr/bin/perl -T
# 文件名: increment.pl

use strict;
use warnings;
use CGI qw(:standard);
use CGI::Carp qw(fatalsToBrowser);

# 创建一个 CGI 实例
my $query = new CGI;

# 获取现有的 cookie 值
my $counter = $query->cookie(-name => "counter");

# 创建一个具有更新值的新 cookie
my $cookie = $query->cookie(-name => "counter",
                                -value => $counter + 1,
                                -expires => "+1y");

# 将 cookie 与响应头一起发送
print $query->header(-type => "text/html",
                      -cookie => $cookie);

# 现在输出一些 HTML
print $query->start_html(-title => "Cookie counter");
print p("The counter is now $counter");
print $query->end_html;
```

以下程序 `cookie-input.pl` 根据用户输入设置两个 cookie（name 和 color）。请注意我们如何使用 `||` 让参数覆盖 cookie。你还可以看到 CGI 模块用于创建 HTML 的子程序如何允许我们设置属性，将哈希引用作为初始参数传递：

```perl
#!/usr/bin/perl -T
# 文件名: cookie-input.pl

use strict;
use warnings;
use CGI qw(:standard);
use CGI::Carp qw(fatalsToBrowser);

# 创建一个 CGI 实例
my $query = new CGI;

# ----------------------------------------------------------------
# 获取用户输入
# ----------------------------------------------------------------

# 获取用户的姓名
my $name = $query->param("name") ||
    $query->cookie(-name => "name") || "";

# 获取用户喜欢的颜色
my $color = $query->param("color") ||
    $query->cookie(-name => "color") || "";

# ------------------------------------------------------------------------
# 创建 cookie
# ------------------------------------------------------------------------

# 创建一个包含姓名的新 cookie
my $name_cookie = $query->cookie(-name => "name",
                                 -value => $name,
                                 -expires => "+10m");

# 创建一个包含颜色的新 cookie
my $color_cookie = $query->cookie(-name => "color",
                                  -value => $color,
                                  -expires => "+10m");

# ------------------------------------------------------------------------
# 发送响应头和 HTML
# ------------------------------------------------------------------------

# 将 cookie 与响应头一起发送
print $query->header(-type => "text/html",
                     -cookie => [$name_cookie, $color_cookie]);

# 现在输出一些 HTML
print $query->start_html(-title => "Cookies!");
print p("Enter a new value to change the cookie.");

my $script_name = $query->script_name();
print qq{<form method="POST" action="$script_name">\n};

# 在此文本字段中插入姓名
print p("Your name:", textfield({name => "name", value => $name}));

# 在此文本字段中插入颜色
print p("Your favorite color:", textfield({name => "color",
                                           value => $color}));

# 创建一个"提交"按钮
print qq{<p><input type="submit"></p>\n};

# 完成 HTML 表单和页面
print "</form>\n";
print $query->end_html;
```

### 15.2.3 个性化

Cookie 的一个主要用途是个性化，或创建专门满足每个用户需求的网站。例如，我们可以允许用户注册其姓名和首选背景颜色。如果网站的每个页面都使用 CGI，那么我们可以在每个页面上插入用户的姓名和背景颜色：

```perl
#!/usr/bin/perl -T
# 文件名: personalized-homepage.pl

use strict;
use warnings;
use CGI qw(:standard);
use CGI::Pretty;
use CGI::Carp qw(fatalsToBrowser);

# 创建一个 CGI 实例
my $query = new CGI;

# 获取用户的姓名，或使用通用的 "you"
my $name = $query->cookie(-name => "name") || "you";

# 获取用户喜欢的颜色
my $color = $query->cookie(-name => "color") || "white";

# 发送响应头（不设置 cookie）
print $query->header(-type => "text/html");

# 现在输出一些 HTML
print $query->start_html(-title => "Home page for $name",
                        -bgcolor => $color);

print p("Welcome to your home page, $name!");
print $query->end_html;
```

虽然前面的程序可以运行，但其扩展性不佳：使用每个 cookie 存储一个值，一个存储了 100 条用户信息的网站在每次 HTTP 事务中需要交换 100 个 cookie。第 16.3 节将演示如何通过将用户信息存储在关系数据库中，并将用户的 ID 号（即主键）保存在 cookie 中来解决此问题。

## 15.3 图形输出

大多数 CGI 以 HTML 格式的文本返回其内容。但 CGI 程序可以生成任何类型的内容，包括图形。使用 CPAN 中的模块，我们可以轻松地动态创建图形。

### 15.3.1 动态图形

生成动态图形最简单的方法是使用 GD 库。GD（可从 CPAN 获取，在第 1.6 节中描述）由 Lincoln Stein 编写，基于 Thomas Boutell 编写的 C 语言 gd 库。（有关 gd 的更多信息可在网站 http://www.boutell.com/gd/ 上获取。）GD 以 PNG 格式生成图像，这是一种非专有的格式，所有现代浏览器都支持。

要生成图像，程序需要创建一个 GD::Image 实例，并调用该对象的方法来更改颜色、绘制弧线、绘制和填充形状，最后渲染图像。GD 使用原色（红色、绿色和蓝色）来描述颜色，每种颜色的强度可以在 0 到 255 之间，因此白色为 (255,255,255)，黑色为 (0,0,0)。`png` 方法会根据你绘制的任何内容返回一个 PNG 格式的图像。

以下 CGI 程序演示了 GD 的功能，生成一个随机直径的圆，具有随机生成的轮廓颜色和随机生成的填充颜色：

```perl
#!/usr/bin/perl -T
# 文件名: graphics-output.pl

use strict;
use warnings;
use CGI;
use CGI::Carp qw(fatalsToBrowser);
use GD;

# 创建一个 CGI 实例
my $query = new CGI;

# 发送一个表示我们将发送 PNG 的 MIME 头
print $query->header(-type => "image/png",
                    -expires => "-1h");

# 创建一个新的图像对象
my $image = new GD::Image(100,100);

# --------------------------------------------------
# 设置颜色和尺寸
# --------------------------------------------------
my $white = $image->colorAllocate(255,255,255);

my $outline_color = $image->colorAllocate(int rand 255,
                                          int rand 255, int rand 255);

my $fill_color = $image->colorAllocate(int rand 255,
                                        int rand 255, int rand 255);

my $size = int rand 100;

# 将背景设置为白色
$image->transparent($white);

# --------------------------------------------------
# 绘制一个颜色为 $outline_color 的圆
$image->arc(50,50,$size,$size,0,360, $outline_color);

# 用 $fill_color 填充圆
$image->fill(50,50, $fill_color);

# 将图像转换为 PNG，并将其发送到用户的浏览器
print $image->png;
```

因为上述程序的输出是图形，所以它可以在 HTML 的 `<img>` 标签中代替静态图像文件名使用。例如，如果此程序位于 `/cgi-bin/graphics-output.pl`，我们可以在 HTML 页面中如下显示它：



### 15.3.2 创建图表

虽然 GD 是一个极其有用的工具，但对于许多应用来说，它的级别过低。PNGgraph 模块（可在 CPAN 上获取；参见第 1.6 节）由 Steve Bonds 编写，基于 Martien Verbruggen 早期编写的模块，它使得以各种格式（包括饼图和条形图）绘制图表变得容易。

PNGgraph 定义了一系列相似的对象类，每个类定义一种不同类型的图表。要绘制一个用线连接数据点的简单图表，可以创建一个 PNGgraph::linespoints 的实例并调用其 plot 方法。plot 方法期望一个描述数据的数组引用数组。每个数组引用的长度应相同；第一个包含 x 轴标签，其余的描述数据点。

你可以在调用 plot 之前，通过调用 set 方法来更改默认的图表参数。有几十个不同的参数可以让你自定义图表；完整列表请参阅 perldoc PNGgraph。

以下程序绘制一个简单的图表，描述给定城市的高温和低温：

```perl
#!/usr/bin/perl -T
# filename: create-graph.pl

use strict;
use warnings;
use CGI;
use CGI::Carp qw(fatalsToBrowser);
use PNGgraph::linespoints;

# Create a new instance of CGI
my $query = new CGI;

# Send an appropriate header, for a PNG image
# that should never be cached
print $query->header(-type => "image/png",
                    -expires => "-1d");

# Create a new instance of PNGgraph::bars
my $graph = new PNGgraph::linespoints(500,500);

# Define our data points
my @data = ([qw(Sunday Monday Tuesday Wednesday
              Thursday Friday Saturday)],
            [20, 21, 23, 25, 29, 32, 20],
            [15, 18, 16, 22, 25, 28, 16]);

# Set some parameters for our graph
$graph->set(x_label => 'Day',
            y_label => 'Temperature (in Celsius)',
            title => 'Local Temperature',
            y_tick_number => 10,
            y_label_skip => 2);

# Create a legend
$graph->set_legend(qw(High Low));

# Plot the chart, and send it to the user's browser
print $graph->plot(\@data);
```

`create-graph.pl` 的以下变体允许用户通过 HTML 表单设置值。因为我们允许用户选择要绘制的图表类型，所以我们必须使用 `use` 导入所有三个类，并调用相应的 new 方法：

```perl
#!/usr/bin/perl -T
# filename: choose-graph.pl

use strict;
use warnings;
use CGI;
use PNGgraph::linespoints;
use PNGgraph::pie;
use PNGgraph::bars;

# Create a new instance of CGI
my $query = new CGI;

# ------------------------------------------------------------------
# Create the graph
# ------------------------------------------------------------------

# What kind of graph do we want?
my $graph;
my $graph_type = $query->param("type") || "";

if ($graph_type eq "linespoints")
  {
    $graph = new PNGgraph::linespoints(500,500);
  }
elsif ($graph_type eq "bars")
  {
    $graph = new PNGgraph::bars(500,500);
  }
elsif ($graph_type eq "pie")
  {
    $graph = new PNGgraph::pie(500,500);
  }
else
  {
    print $query->header;
    print $query->dump;
    die "I don't know what a '$graph_type'! chart is: $! ";
  }

# Turn each of the seven parameters into a value, with a default
# value of 0
my @points = map { $query->param("point-$_") or 0}  (1 .. 7);

# Define our legend and data points
my @data = ([(1 .. 7)],
            \@points);

my $image = $graph->plot(\@data);

# ------------------------------------------------------------------
# Now send output to the user's browser
# ------------------------------------------------------------------

# Send an appropriate header, for a PNG image
# that should never be cached
print $query->header(-type => "image/png",
                     -length => length($image));

# Plot the chart, and send it to the user's browser
print $image;
```

这是一个 HTML 表单，允许用户向上述 CGI 程序发送输入值：

```html
<html>
<head><title>Choose a graph</title></head>

<body>
     <h1>Choose a graph</h1>

     <form method="GET" action="/cgi-bin/choose-graph.pl">
        <p>Type of graph:
           <input type="radio" name="type"
               value="linespoints" checked> Linespoints
           <input type="radio" name="type" value="bars"> Bars
           <input type="radio" name="type" value="pie"> Pie
        </p>

        <p>Data points:
           <input type="text" size="3" name="data-1">
           <input type="text" size="3" name="data-2">
           <input type="text" size="3" name="data-3">
           <input type="text" size="3" name="data-4">
           <input type="text" size="3" name="data-5">
           <input type="text" size="3" name="data-6">
           <input type="text" size="3" name="data-7">
        </p>

        <input type="submit" value="Create graph">
     </form>
</body>
</html>
```

## 15.4 模板

正如我们所见，CGI 程序可以毫无困难地创建 HTML 文档。然而，将内容放在程序内部可能会引起问题。即使是最小的设计细节也只能通过修改 CGI 程序来改变，这会让项目中的每个人都感到沮丧。避免这个问题的最流行技术之一是“模板”，它让 Perl 代码和 HTML 共存。

大多数模板的工作原理相同：模板内的代码用特殊字符标记。这些字符内的任何内容都会传递给 Perl，Perl 会用其评估结果替换这些代码。模板的其余部分则原样保留。本节描述如何在网站上使用模板，在同一个文档中混合使用 HTML 和 Perl。

### 15.4.1 使用 Text::Template

Text::Template 模块由 Mark-Jason Dominus 编写，可在 CPAN 上获取（参见第 1.6 节），是最流行的 Perl 模板系统之一。Text::Template 接受一个文本文件作为输入，并产生一个文本字符串作为输出。

以下模板包含一个 Perl 片段，它以 `[[` 开头，以 `]]` 结尾。文档的其余部分是 HTML：

```html
<html>
    <head>
        <title>Templates in action</title>
    </head>

    <body>
        <p>The result of 2+2 is: [[ 2+2; ]]</p>
    </body>
</html>
```

Text::Template 评估括号内的表达式 `2+2`，并用表达式的结果（即 4）替换它们。剩下的就是可以发送到用户浏览器的静态 HTML 文档：

```html
<html>
    <head>
        <title>Templates in action</title>
    </head>

    <body>
        <p>The result of 2+2 is: 4</p>
    </body>
</html>
```

`Text::Template` 的构造函数接受几个参数，每个参数都影响输入或评估的处理方式。我们将把 `TYPE` 参数设置为 `FILE`，表示模板位于文件中。然后，我们将把 `SOURCE` 参数设置为模板的文件名，并将 `DELIMITERS` 参数设置为 `[[` 和 `]]`。接下来，剩下的就是使用 `fill_in` 方法评估模板，指定其输出应发送到 `STDOUT`：

```perl
#!/usr/bin/perl

# template.pl, a CGI program that expects to receive the name
# of the template file in the 'filename' parameter

use strict;
use warnings;
use CGI;
use Text::Template;

# Create an instance of CGI
my $query = new CGI;

# Send an appropriate MIME header
print $query->header("text/html");

# Get the filename
my $filename = $query->param("filename");

# Remove any attempts to move up a directory
$filename =~ s|../||g;

# Get the name of the template
my $file = "/usr/local/apache/templates/$filename";
```

```
# 创建模板实例
my $template = new Text::Template(TYPE => "FILE", SOURCE => $file,
                                 DELIMITERS => [ '[[', ']]' ]);

# 执行求值，并将结果
# 发送到用户的浏览器
print $template->fill_in();

![](img/b133ee9209d599c93683011409378298_461_0.png)

### 15.4.2 作用域和模板

一个模板可以包含多个 Perl 代码片段。词法变量只存在于单个 Perl 代码块中，但在一个代码片段中赋值的全局变量可以在另一个代码片段中被访问。例如，考虑以下模板，其中每个代码片段被替换为一个文本字符串：

```
<html>
    <head>
        <title>Multiple fragments</title>
    </head>
    
    <body>
        <h1>Multiple fragments</h1>
        
        [[
            my $x = 5;
            "x is '$x'.\n";
        ]]
        
        <hr>
```

```
[[
    "x is '$x'.\n";
]]
```

```
</body>
</html>
```

第一个代码片段声明了词法变量 `$x` 并打印其值。第二个代码片段试图获取 `$x` 的值，但由于既没有词法变量也没有名为 `$x` 的全局变量，生成的 HTML 如下所示：

```
<html>
    <head>
        <title>Multiple fragments</title>
    </head>

    <body>
        <h1>Multiple fragments</h1>

        x is '5'.

        <hr>

        x is ''.

    </body>
</html>
```

### 15.4.3 print 和 $OUT

初学模板编写的人经常在 Perl 代码片段中使用 print。这样做几乎总是一个错误：正如我们在第 3.1.1 节中所看到的，print 返回 TRUE 或 FALSE，而不是它发送到指定文件句柄的字符串。Text::Template 会用代码块最后一行的值来替换整个 Perl 代码块，而忽略你对 print 的调用。如果碰巧 print 是模板的最后一行，你的代码块将被替换为 1 或 0。

幸运的是，有一个更好的方法：Text::Template 定义了 `$OUT`，它在每个代码块的顶部自动重置。通过向 `$OUT` 赋值或追加内容，我们可以修改模板的输出：

```
{ 
    $OUT .= qq{<a href="$url">$title</a>};
}
```

## 15.5 结语

在本章中，我们深入研究了 CGI 程序，它使我们能够以最少的工作量为 Web 添加动态内容。在本章中，我们在前一章的基础上构建了多个示例 Web 应用程序，这些应用是仅靠 CGI 无法实现的。我们重点研究了：

- 如何要求用户注册才能通过 HTTP 或 FTP 获取文件，
- 如何使用 cookie 来解决 Web 固有的无状态问题，
- 如何基于 cookie 创建简单的个性化网站，
- 如何动态创建图像和图表，
- 以及模板如何让设计人员和程序员的工作更加轻松。

# Web/数据库应用

## 本章主题

- 检索和显示股票价值
- 发送和接收明信片
- 使用数据库实现个性化

# 第 16 章

Web/数据库应用是当今互联网上最新且最重要的趋势。无论你的应用程序是供终端用户直接访问，还是作为与其他程序交互的"Web 服务"，现代程序员都必须了解如何创建此类程序。

本章介绍 Web/数据库应用，即使用关系数据库来创建动态 Web 内容。我们的示例都是 CGI 程序，但这些原理可以很容易地扩展到其他技术，如 **mod_perl**（参见第 17 章），以及开源的 PHP 语言、Java Server Pages 和 servlet，还有 Microsoft 的 Active Server Pages。

我们首先构建一个股票监控器，包括用户持仓的动态图表。然后我们研究一个明信片发送应用，允许用户向朋友和亲人发送个性化的问候。最后，我们将第 15.2.3 节中关于个性化的讨论加以扩展，探讨数据库如何提供帮助。

## 16.1 股票更新

我们的第一组 Web/数据库应用将以多种方式展示一只股票的表现。

所有这些示例都假设另一个程序（可能是由 Unix `cron` 工具定期调用的）将股票信息插入两个表中：`StockSymbols` 将股票代码与一个人工主键关联，`StockValues` 描述股票在特定时间点的价值。`StockSymbols` 仅在新公司上市、与其他公司合并或更改其代码时才会变化。相比之下，`StockValues` 持续更新，`StockSymbols` 中每个代码每分钟都会添加一行新数据。以下是我们如何在 PostgreSQL 中定义这些表：

```
CREATE TABLE StockSymbols (
	symbol_id	SERIAL	NOT NULL,
	symbol		TEXT	NOT NULL CHECK (symbol <> ''),
	PRIMARY KEY(symbol_id),
	UNIQUE(symbol)
);

```

```
CREATE TABLE StockValues (
	symbol_id	INT4		NOT NULL REFERENCES StockSymbols,
	value_timestamp TIMESTAMP	NOT NULL DEFAULT NOW(),
	stock_value	NUMERIC(6,2)	NOT NULL CHECK (stock_value > 0),
	UNIQUE(symbol_id, value_timestamp)
);
```

```
CREATE INDEX stock_timestamp_index ON StockValues (value_timestamp);
CREATE INDEX stock_value_index ON StockValues (stock_value);
```

现在让我们创建一些股票代码：

```
INSERT INTO StockSymbols (symbol) VALUES ('ABC');
INSERT INTO StockSymbols (symbol) VALUES ('DEF');
```

接下来我们在 `StockValues` 中插入一些行。这里我假设 `symbol_id` 的值为 1 和 2，对应于我们输入的代码：

```
INSERT INTO StockValues
    (symbol_id, value_timestamp, stock_value)
VALUES (1, '2001-Oct-01', 100);

INSERT INTO StockValues
    (symbol_id, value_timestamp, stock_value)
VALUES (1, '2001-Oct-02', 110);

INSERT INTO StockValues
    (symbol_id, value_timestamp, stock_value)
VALUES (1, '2001-Oct-03', 120);

INSERT INTO StockValues
    (symbol_id, value_timestamp, stock_value)
VALUES (1, '2001-Oct-04', 130);

INSERT INTO StockValues
    (symbol_id, value_timestamp, stock_value)
VALUES (1, '2001-Oct-05', 75);

INSERT INTO StockValues
    (symbol_id, value_timestamp, stock_value)
VALUES (2, '2001-Oct-01', 30.5);

INSERT INTO StockValues
    (symbol_id, value_timestamp, stock_value)
VALUES (2, '2001-Oct-02', 50.5);

INSERT INTO StockValues
    (symbol_id, value_timestamp, stock_value)
VALUES (2, '2001-Oct-02', 123);
```

现在我们已经向这些表中填充了一些数据，可以编写利用这些值的 Web 应用程序了。

### 16.1.1 检索简单值

我们的第一个示例 CGI 程序非常简单：它获取 symbol 参数的值，并用它从 StockValues 中检索该代码的最新值。为了只获取最新值，我们按时间顺序请求结果（`ORDER BY value_timestamp`），然后使用 SQL 的 `LIMIT` 修饰符仅请求结果集中的第一行：

```
#!/usr/bin/perl -T
# filename: lookup.pl

use strict;
use warnings;
use CGI qw(:standard);
use CGI::Carp qw(fatalsToBrowser);
use DBI;

# Create a new instance of CGI
my $query = new CGI;

# Connect to the database.
my $username = 'reuven';
my $password = '';
my $dbh = DBI->connect("DBI:Pg:dbname=coreperl", $username, $password,
    { 'AutoCommit' => 1, 'RaiseError' => 1}) ||
    die "Error connecting: '$DBI::errstr' ";

# Get the symbol the user wants
my $symbol = $query->param("symbol") ||
    die "No symbol provided; try again.";

# All symbols are uppercase, so let's translate it
$symbol = "\U$symbol";

# Retrieve the current value of that symbol from the
# database
my $sql = "SELECT V.stock_value, V.value_timestamp ";
    $sql .= " FROM StockSymbols S, StockValues V ";
    $sql .= "WHERE S.symbol = ? ";
    $sql .= " AND S.symbol_id = V.symbol_id ";
    $sql .= " ORDER BY V.value_timestamp DESC ";
    $sql .= " LIMIT 1";

# Prepare the query
my $sth = $dbh->prepare($sql);

# Execute the query
$sth->execute($symbol);
```

```
# We only expect one row, so we don't need a while loop
my ($value, $timestamp) = $sth->fetchrow_array();

# Now produce some output
print $query->header("text/html");

# Indicate success
if ($value and $timestamp)
{
print $query->start_html(-title => "Value for '$symbol'");
print h1("Value for '$symbol'"),
    p("The value is $value (last updated at $timestamp).");
}

# Indicate failure
else
{
    print $query->start_html(-title => "No value for '$symbol'");
    print h1("No value for '$symbol'"),
        p("No value was available for the stock with",
        "a value of $symbol.  Perhaps you spelled it wrong?");
}

print $query->end_html;

# We're done with this statement
$sth->finish;

# Disconnect from the database
$dbh->disconnect;
```

如这个示例所示，Web/数据库应用与其命令行对应程序并不一定有很大不同。实际上，这里唯一的真正区别是 symbol 参数的传递方式以及结果以 HTML 格式发送这一事实。

### 16.1.2 股票历史

对于许多投资者来说，股票的当前价格不如该价格的背景信息重要。我们可以修改 lookup.pl，使其检索由 start_date 和 end_date 参数指定的一系列值。

这个程序包含了迄今为止最动态构建的 SQL 查询，因为它必须考虑 start_date 和



## 452  第16章  Web/数据库应用

`end_date` 是可选的。如果存在 `start_date`，我们会使用SQL的 `>=` 运算符对起始日期进行检查，该运算符既可用于日期也可用于数字。同样地，`end_date` 的存在会强制使用SQL的 `<=` 运算符进行检查。以下是 `lookup-range.pl` 的一种可能实现：

```perl
#!/usr/bin/perl -T
# filename: lookup-range.pl

use strict;
use warnings;
use CGI qw(:standard);
use CGI::Carp qw(fatalsToBrowser);
use DBI;

# Create a new instance of CGI
my $query = new CGI;

# Connect to the database.
my $username = 'reuven';
my $password = '';
my $dbh = DBI->connect("DBI:Pg:dbname=coreperl", $username, $password,
                       { 'AutoCommit' => 1, 'RaiseError' => 1}) ||
    die "Error connecting: '$DBI::errstr' ";

# Get the symbol the user wants
my $symbol = $query->param("symbol") ||
    die "No symbol provided; try again.";

# All symbols are uppercase, so let's translate it
$symbol = "\U$symbol";

# Get the starting and ending dates
my $start_date = $query->param("start_date");
my $end_date = $query->param("end_date");

# Create the query
my $sql =  "SELECT V.stock_value, V.value_timestamp ";
$sql .= "  FROM StockSymbols S, StockValues V ";
$sql .= "  WHERE S.symbol = ? ";
$sql .= "     AND S.symbol_id = V.symbol_id ";

my @placeholders = ();
if ($start_date)
{
    $sql .= "AND V.value_timestamp >= ? ";
    push @placeholders, $start_date;
}

if ($end_date)
{
    $sql .= "AND V.value_timestamp <= ? ";
    push @placeholders, $end_date;
}

$sql .= "ORDER BY V.value_timestamp";

# Prepare the query
my $sth = $dbh->prepare($sql);

# Execute the query
$sth->execute($symbol, @placeholders);

# Send results to the user's browser
print $query->header("text/html");
print $query->start_html(-title => "Values for $symbol");

print h1("Values for $symbol");

print '<table border="1">';
print th(['Date', 'Value']);

# Get the results from the row
while (my $rowref = $sth->fetchrow_arrayref)
{
    my ($value,$date) = @$rowref;
    print Tr(td([$date, $value]));
}

print "</table>\n";

# No results? Something is wrong!
if (! $sth->rows())
{
    print p("No results were available. Either no data has been",
            "entered for", b($symbol), "during this period, ",
            "or the symbol was misspelled.");
}

print $query->end_html();

# Finish the statement
$sth->finish;

# Disconnect from the database
$dbh->disconnect;
```

请注意前面的程序如何使用CGI模块中的子程序 `Tr`、`th` 和 `td` 来创建表格，而无需使用显式的HTML标签。（`Tr` 采用大写是为了不与内置的 `tr` 函数冲突，如第5.13节所述。）正如程序所示，我们可以将数组引用传递给 `th` 或 `td`，这样每个值都会放在自己的单元格中。有关 `:standard` 标签组中生成HTML的子程序的更多信息，请参阅 `perldoc cgi`。

## 16.1.3 带图表的股票历史记录

虽然 `lookup-range.pl` 返回了有用的信息，但其格式相当不美观。然而，我们可以使用PNGgraph为用户请求的股票代码和日期范围创建图表。当我们从 `$sth->fetchrow_arrayref` 检索信息时，我们将信息填充到 `@dates` 和 `@values` 数组中。然后，我们使用 `@dates` 和 `@values` 的引用来创建数组 `@data`，并将其传递给PNGgraph的 `plot` 方法：

```perl
#!/usr/bin/perl -T
# filename: graph-range.pl

use strict;
use warnings;
use CGI qw(:standard);
use CGI::Carp qw(fatalsToBrowser);
use DBI;
use PNGgraph::linespoints;

# Declare our arrays of values and dates
my (@values, @dates);

# Create a new instance of CGI
my $query = new CGI;

# Connect to the database
my $username = 'reuven';
my $password = '';
my $dbh = DBI->connect("DBI:Pg:dbname=coreperl", $username, $password,
                      { 'AutoCommit' => 1, 'RaiseError' => 1}) ||
    die "Error connecting: '$DBI::errstr' ";

# Get the symbol the user wants
my $symbol = $query->param("symbol") ||
    die "No symbol provided; try again.";

# All symbols are uppercase, so let's translate it
$symbol = "\U$symbol";

# Get the starting and ending dates
my $start_date = $query->param("start_date");
my $end_date = $query->param("end_date");

# Create the query
my $sql =  "SELECT V.stock_value, V.value_timestamp ";
$sql .= " FROM StockSymbols S, StockValues V ";
$sql .= " WHERE S.symbol = ? ";
$sql .= "     AND S.symbol_id = V.symbol_id ";

my @placeholders = ();
if ($start_date)
{
    $sql .= "AND V.value_timestamp >= ? ";
    push @placeholders, $start_date;
}

if ($end_date)
{
    $sql .= "AND V.value_timestamp <= ? ";
    push @placeholders, $end_date;
}

$sql .= "ORDER BY V.value_timestamp";

# Prepare the query
my $sth = $dbh->prepare($sql);

# Execute the query
$sth->execute($symbol, @placeholders);

# Create an instance of PNGgraph::linespoints
my $graph = new PNGgraph::linespoints(500,500);

# Get the results from the row
while (my $rowref = $sth->fetchrow_arrayref)
{
    # Get the value from the row
    my ($value, $date) = @$rowref;

    # Add this new value, date pair to the arrays
    push @values, $value;
    push @dates, $date;
}

# If nothing was returned, create an error message
if ($sth->rows() == 0)
{
    print $query->header("text/html");
    print $query->start_html(-title => "No data available");
    print h1("No data available"),
          p("Sorry, but no data is available for $symbol",
            "during this period.");
    print $query->end_html;
    exit;
}

# Define our data points
my @data = (\@dates, \@values);

# Set some parameters for our graph
$graph->set(x_label => 'Dates',
             y_label => 'Stock prices',
             title   => "Stock prices for $symbol");

# Send an appropriate MIME header
print $query->header("image/png");

# Plot the chart, and send it to the user's browser
print $graph->plot(\@data);

# Finish with this statement
$sth->finish;

# Disconnect from the database
$dbh->disconnect();
```

## 16.1.4 比较股票表现

最后，我们可以进一步修改 `graph-range.pl`，使其能够检索两个股票代码——在参数 `symbol1` 和 `symbol2` 中命名——的值，并同时绘制它们的图表。这个程序演示了我们如何轻松地比较不仅两只股票，还可以将一只股票的表现与诸如道琼斯工业平均指数之类的指数进行比较：

```perl
#!/usr/bin/perl -T
# filename: graph2-range.pl

use strict;
use warnings;
use CGI qw(:standard);
use CGI::Carp qw(fatalsToBrowser);
use DBI;
use PNGgraph::linespoints;

# Declare our arrays of values and dates
my (@values1, @values2, @dates);

# Create a new instance of CGI
my $query = new CGI;

# Connect to the database
my $username = 'reuven';
my $password = '';
my $dbh = DBI->connect("DBI:Pg:dbname=coreperl", $username, $password,
                       { 'AutoCommit' => 1, 'RaiseError' => 1}) ||
    die "Error connecting: '$DBI::errstr' ";

# Get the symbols the user wants
my $symbol1 = $query->param("symbol1") ||
    die "No symbol1 provided; try again.";

my $symbol2 = $query->param("symbol2") ||
    die "No symbol2 provided; try again.";

# All symbols are uppercase, so let's change them
$symbol1 = "\U$symbol1";
$symbol2 = "\U$symbol2";

# Get the starting and ending dates
my $start_date = $query->param("start_date");
my $end_date = $query->param("end_date");

# Create the query
my $sql =  "SELECT S.symbol, V.stock_value, V.value_timestamp ";
$sql .= " FROM StockSymbols S, StockValues V ";
$sql .= " WHERE (S.symbol = ? OR S.symbol = ?)";
$sql .= " AND S.symbol_id = V.symbol_id ";

my @placeholders = ();
if ($start_date)
{
    $sql .= " AND V.value_timestamp >= ? ";
    push @placeholders, $start_date;
}

if ($end_date)
{
    $sql .= " AND V.value_timestamp <= ? ";
    push @placeholders, $end_date;
}

$sql .= " ORDER BY V.value_timestamp";

# Prepare the query
my $sth = $dbh->prepare($sql);

# Execute the query
$sth->execute($symbol1, $symbol2, @placeholders);

# Create an instance of PNGgraph::linespoints
my $graph = new PNGgraph::linespoints(500,500);

# Get the results from the row
while (my $rowref = $sth->fetchrow_arrayref)
{
    my ($symbol, $value, $date) = @$rowref;

    # Add this new value, date pair to the arrays
    push @values1, ($symbol eq $symbol1 ? $value : "");
    push @values2, ($symbol eq $symbol2 ? $value : "");
    push @dates, $date;
}

# If nothing was returned, create an error message
if ($sth->rows() == 0)
{
    print $query->header("text/html");
    print $query->start_html(-title => "No data available");
```



```perl
print h1("没有可用的数据"),
    p("抱歉，无法提供 $symbol1 或",
      "$symbol2 在此期间的数据。");
print $query->end_html;
exit;
}
```

```perl
# 定义数据点
my @data = (\@dates, \@values1, \@values2);
```

```perl
# 设置图表的一些参数
$graph->set(x_label => '日期',
            y_label => '股票价格',
            title => "$symbol1 与 $symbol2 的价格对比");
```

```perl
# 发送适当的 MIME 头
print $query->header("image/png");
```

```perl
# 绘制图表并将其发送到用户的浏览器
print $graph->plot(\@data);
```

```perl
# 完成此查询语句
$sth->finish;
```

```perl
# 断开数据库连接
$dbh->disconnect;
```

## 16.2 明信片

许多网站为用户提供了通过互联网互发明信片的功能。我们可以使用两个 CGI 程序编写自己的明信片发送应用。第一个程序创建明信片，将数据存储到表中，并向收件人发送电子邮件通知。另一个 CGI 程序读取明信片，使用唯一标识符来确保隐私。

### 16.2.1 创建表

```sql
CREATE TABLE Postcards (
    id              SERIAL      NOT NULL,
    oid_md5         CHAR(32)    NOT NULL,
    sender_name     TEXT        NOT NULL  CHECK (sender_name <> ''),
    sender_email    TEXT        NOT NULL  CHECK (sender_email ~ '@'),
    recipient_name  TEXT        NOT NULL  CHECK (recipient_name <> ''),
    recipient_email TEXT        NOT NULL  CHECK (recipient_email ~ '@'),
    message         TEXT        NOT NULL  CHECK (message <> ''),
    message_datetime TIMESTAMP NOT NULL  DEFAULT NOW(),
    UNIQUE(sender_email, recipient_email, message_datetime),
    UNIQUE(oid_md5),
    PRIMARY KEY(id)
);
```

```sql
CREATE INDEX postcard_oid_md5_index ON Postcards (oid_md5);
```

唯一看起来不太寻常的列是 `oid_md5`，我们将用它来检索明信片。虽然我们可以简单地向检索 CGI 程序传递一个 `id` 参数，但这将允许用户仅通过更改数字参数就能查看他人的明信片。我们可以通过计算 `oid`（在 PostgreSQL 安装中不保证唯一，但对大多数中等规模的系统来说已足够接近）加上一个隐藏字符串的 MD5 摘要，为用户提供更多的隐私保护。我们将把这个值存储在 `Postcards` 表中并为其建立索引，使用户能够快速、方便且安全地检索自己的明信片。MD5 校验和不保证唯一，但足够接近，我们可以放心地施加 `UNIQUE` 约束。

### 16.2.2 发送明信片

现在我们可以创建一个发送明信片的程序。在检查输入之后，`send-postcard.pl` 执行 `INSERT` 来添加新明信片，执行 `UPDATE` 来设置该明信片的 MD5 值，并向收件人地址发送包含检索说明的电子邮件。`INSERT` 和 `UPDATE` 被放在单个事务中，以避免潜在的问题：

```perl
#!/usr/bin/perl -T
# filename: send-postcard.pl

use strict;
use warnings;
use CGI qw(:standard);
use CGI::Carp qw(fatalsToBrowser);
use DBI;
use Mail::Sendmail;
use Digest::MD5 qw(md5_hex);

# We will compute the MD5 of our phrase (which is secret) with the ID,
# making it hard for someone to retrieve another user's postcard.
my $secret_md5_phrase = 'coreperl-postcards';

# Create a new instance of CGI
my $query = new CGI;

# Connect to the database
my $username = 'reuven';
my $password = '';
my $dbh = DBI->connect("DBI:Pg:dbname=coreperl", $username, $password,
                        { 'AutoCommit' => 1, 'RaiseError' => 1}) ||
    die "Error connecting: '$DBI::errstr' ";

# Get the user's input
my $oid_md5 = 'dummy data';
my $sender_name = $query->param("sender_name");
my $sender_email = $query->param("sender_email");
my $recipient_name = $query->param("recipient_name");
my $recipient_email = $query->param("recipient_email");
my $message = $query->param("message");

# Start a transaction
$dbh->begin_work();

# Create the query
my $sql = "INSERT INTO Postcards ";
$sql   .= "(oid_md5, sender_name, sender_email, ";
$sql   .= " recipient_name, recipient_email, message) ";
$sql   .= "VALUES (?, ?, ?, ?, ?, ?) ";

# Prepare the query
my $sth = $dbh->prepare($sql);

# Execute the query
$sth->execute($oid_md5, $sender_name, $sender_email, $recipient_name,
              $recipient_email, $message);

# Now get the OID of the row we just inserted
my $new_row_oid = $sth->{pg_oid_status};

# Generate a hard-to-crack value from the new row's OID and our phrase
$oid_md5 = md5_hex($new_row_oid . $secret_md5_phrase);

# Now UPDATE the value in the database
my $update_sql = "UPDATE Postcards ";
$update_sql .= "   SET oid_md5 = ? ";
$update_sql .= "  WHERE oid = ? ";

my $rows_modified =
    $dbh->do($update_sql, undef, $oid_md5, $new_row_oid);

# Commit the transaction if our row was affected
if ($rows_modified)
{
    $dbh->commit();
}
else
{
    $dbh->rollback();
}

# Now send e-mail to the recipient, using Mail::Sendmail
my $mail_message = "You have received an electronic postcard. To \n";
$mail_message .= "retrieve it, go to \n\n";
$mail_message = "http://www.coreperl.com/cgi-bin/read-postcard.pl?id=$oid_md5\n";

my %mail = (To => $recipient_email,
            From => $sender_email,
            Message => $mail_message);

sendmail (%mail);

# Send an appropriate MIME header
print $query->header("text/html");

print $query->start_html(-title => "Postcard was sent successfully");

print h1("Successfully sent"),
    p("Your postcard was sent successfully. ",
      "The recipient has been sent an e-mail message with",
      "directions for retrieving it. You can look at the card",
      a({href => "/cgi-bin/read-postcard.pl?id=$oid_md5"}, "here."));

print $query->end_html;

# Finish with this statement handle
$sth->finish;

# Disconnect from the database
$dbh->disconnect;
```

这是一个 HTML 表单，将输入提交到 `send-postcard.pl`，使创建明信片更加简便：

```html
<html>
    <head>
        <title>Send a postcard</title>
    </head>

    <body>
        <h1>Send a postcard</h1>

        <form method="POST" action="/cgi-bin/send-postcard.pl">
            <table>
                <tr>
                    <td><p>Sender's name:</p></td>
                    <td><input type="text" name="sender_name"></td>
                </tr>
                <tr>
                    <td><p>Sender's e-mail address:</p></td>
                    <td><input type="text" name="sender_email"></td>
                </tr>
                <tr>
                    <td><p>Recipient's name:</p></td>
                    <td><input type="text" name="recipient_name"></td>
                </tr>
                <tr>
                    <td><p>Recipient's e-mail address:</p></td>
                    <td><input type="text" name="recipient_email"></td>
                </tr>
                <tr>
                    <td><p>Message:</p></td>
                    <td><textarea name="message" rows="10" cols="50"></textarea></td>
                </tr>
            </table>
            <input type="submit" value="Send postcard">
        </form>
    </body>
</html>
```

### 16.2.3 读取明信片

我们的明信片读取程序接受一个参数（`id`），并使用它对 `oid_md5` 列执行 `SELECT` 查询。这个查找速度很快，因为声明 `UNIQUE` 隐式地为其创建了索引。一旦检索到相应的行，我们就会将其显示给用户查看：

```perl
#!/usr/bin/perl -T
# filename: read-postcard.pl

use strict;
use warnings;
use CGI qw(:standard);
use CGI::Carp qw(fatalsToBrowser);
use DBI;

# Create a new instance of CGI
my $query = new CGI;

# Connect to the database
my $username = 'reuven';
my $password = '';
my $dbh = DBI->connect("DBI:Pg:dbname=coreperl", $username, $password,
                      { 'AutoCommit' => 1, 'RaiseError' => 1}) ||
         die "Error connecting: '$DBI::errstr' ";

# Get the symbol the user wants
my $id = $query->param("id") || die "You must provide an ID!";

# Create the query
my $sql = "SELECT sender_name, sender_email, ";
$sql .= "recipient_name, recipient_email, message ";
$sql .= "FROM Postcards ";
$sql .= "WHERE oid_md5 = ?";

# Prepare the query
my $sth = $dbh->prepare($sql);

# Execute the query
$sth->execute($id);

# Send an appropriate MIME header
print $query->header("text/html");

# Get the results from the row
while (my $rowref = $sth->fetchrow_arrayref)
{
    # Get the value from the row
    my ($sender_name, $sender_email, $recipient_name,
        $recipient_email, $message) = @$rowref;
```



## 16.3 使用数据库实现个性化

```perl
print $query->start_html(-title =>
                          "Postcard from $sender_name ($sender_email)");
print h1("Postcard from $sender_name ($sender_email)"),
    p("You have a postcard, $recipient_name ($recipient_email)",
      pre($message));
}

if ($sth->rows == 0)
{
    print $query->start_html(-title => "No postcard found");
    print h1("No postcard found"),
        p("No postcard was found with id '$id'. Please try again.");
}

print $query->end_html;

# Finish with this statement
$sth->finish;

# Disconnect from the database
$dbh->disconnect;
```

在15.2.3节中，我们了解了网站如何通过在Cookie中保存用户信息来创建个性化页面。然而，每个Cookie只能存储一个值。一种常见的解决方案是将用户信息存储在关系数据库中，并将唯一标识符存储在用户的Cookie中。

最简单直接的解决方案是将用户的主键存储在Cookie中。然而，这会导致严重的隐私和安全问题。用户只需更改Cookie就可以冒充他人。一种解决方案是使用主键的MD5摘要与一个秘密短语的组合，正如我们在`send-postcard.pl`中看到的那样。

使用MD5和本身作为主键可能很诱人。但这会使我们的表比实际需要的要大得多——无论是在磁盘上还是在内存中连接表时——因为MD5返回的结果长度在16到32字节之间。更好的做法是使用整数（如PostgreSQL的SERIAL类型）作为主键，但使用MD5和作为唯一标识符。

因此，（小的）主键和（大的、难以伪造或破解且唯一的）MD5签名之间将存在一对一的对应关系。前者将用于所有内部数据库操作，后者将存储在用户浏览器的Cookie中。

### 16.3.1 用户表

既然我们知道如何将用户ID传递给服务器，就可以开始定义一个或多个用户信息表了。为了示例方便，我们将所有信息存储在以下`UserInfo`表中：

```sql
CREATE TABLE UserInfo (
    id          SERIAL      NOT NULL,
    oid_md5     CHAR(32)    NOT NULL,
    first_name  TEXT        NOT NULL  CHECK (first_name <> ''),
    last_name   TEXT        NOT NULL  CHECK (last_name <> ''),
    birthday    DATE        NOT NULL,
    bgcolor     CHAR(7)     NOT NULL  DEFAULT '#000000',
    email       TEXT        NOT NULL  CHECK (email ~ '@'),
    password    TEXT        NOT NULL  CHECK (password <> ''),

    PRIMARY KEY(id),
    UNIQUE(oid_md5),
    UNIQUE(email)
);
CREATE INDEX first_name_index ON UserInfo (first_name);
CREATE INDEX last_name_index ON UserInfo (last_name);
CREATE INDEX password_index ON UserInfo (password);
```

> **核心提示**
>
> HTML中的颜色使用井号（#）后跟六个十六进制数字（两个用于红色，两个用于蓝色，两个用于绿色）来指定。因此，我们将`bgcolor`定义为一个七字符的固定宽度列。

### 16.3.2 偏好设置注册

定义好`UserInfo`表后，我们可以编写一个注册程序：

```perl
#!/usr/bin/perl -T
# filename: save-personalization.pl

use strict;
use warnings;
use CGI qw(:standard);
use CGI::Carp qw(fatalsToBrowser);
use DBI;
use Digest::MD5 qw(md5_hex);

# Create a new instance of CGI
my $query = new CGI;

# Connect to the database
my $dbusername = 'reuven';
my $dbpassword = '';
my $dbh = DBI->connect("DBI:Pg:dbname=coreper1", $dbusername, $dbpassword,
    {
        'AutoCommit' => 1, 'RaiseError' => 1})
    || die "Error connecting: '$DBI::errstr' ";

$dbh->trace(3, "/tmp/dbi-trace.txt");

# We will compute the MD5 of our phrase (which is secret) with the ID,
# making it hard for someone to retrieve another user's postcard.
my $secret_md5_phrase = 'coreper1-personalization';

# ------------------------------------------------------------------
# Get the user's inputs, or die trying
# ------------------------------------------------------------------

my $first_name = $query->param("first_name") ||
    die "No first name provided.";
my $last_name = $query->param("last_name") ||
    die "No last name provided.";
my $background_color = $query->param("background_color") ||
    die "No background color provided.";
($background_color =~ /^\#[a-z0-9]{6}$/i) ||
    die qq(Background color "$background_color" has non-hex digits!);
my $email = $query->param("email") ||
    die "No e-mail address provided.";
my $password = $query->param("password") ||
    die "No password provided.";
my $birthday = $query->param("birthday") ||
    die "No birthday provided.";

my $oid_md5 = 'dummy md5 value';

# ------------------------------------------------------------------
# Insert a new row, first checking that the e-mail address is new.
# ------------------------------------------------------------------

# Start a new transaction, which ends with commit() or rollback()
$dbh->begin_work();

my $sql = "SELECT ID FROM UserInfo ";
$sql .= " WHERE email = ? ";

my $sth = $dbh->prepare($sql);
$sth->execute($email);

# If there is even a single matching row, then we exit with an error.
die "This e-mail address has already been taken! "
    if ($sth->fetchrow_arrayref);

# Finish with this statement
$sth->finish;

# Insert the new row
$sql = "INSERT INTO UserInfo ";
$sql .= "(oid_md5, first_name, last_name, email, ";
$sql .= " bgcolor, birthday, password) ";
$sql .= "VALUES (?, ?, ?, ?, ?, ?, ?, ?) ";

my $insert_sth = $dbh->prepare($sql);
$insert_sth->execute($oid_md5, $first_name, $last_name, $email,
    $background_color, $birthday, $password);

# Get the ID that was inserted
my $new_row_oid = $insert_sth->{pg_oid_status};

# We're done with this sth
$insert_sth->finish();

# ------------------------------------------------------------------------
# Generate a hard-to-crack value from the new row's OID and our phrase
# ------------------------------------------------------------------------
$oid_md5 = md5_hex($new_row_oid . $secret_md5_phrase);

# Now set our MD5 ID
$sql = "UPDATE UserInfo ";
$sql .= "SET oid_md5 = ? ";
$sql .= "WHERE oid = ? ";

# Prepare the query
my $rows_modified = $dbh->do($sql, undef, $oid_md5, $new_row_oid);

# If no rows were affected, then we have to indicate an error to the user
if ($rows_modified eq "0E0")
{
    $dbh->rollback();

# Send an appropriate MIME header, with the cookie
print $query->header(-type => "text/html");

# Now print a failure message
print $query->start_html(-title => "Personalization failed!");
print h1('Personalization failed!');
print p('Sorry, but we could not register you. Please try again.');
}
print $query->end_html;

# Commit the transaction, set a cookie on the user's browser, and
# send a "success" response
else
{
    $dbh->commit();

    # ------------------------------------------------------------------
    # Set a cookie on the user's browser with the MD5 signature
    # ------------------------------------------------------------------
    my $cookie = $query->cookie(-name => "userid",
                                -value => $oid_md5,
                                -expires => "+1y");

    # Send an appropriate MIME header, with the cookie
    print $query->header(-type => "text/html",
                        -cookie => $cookie);

    # ------------------------------------------------------------------
    # Now we can send the HTML response
    # ------------------------------------------------------------------
    print $query->start_html(-title => "Personalization complete!",
                            -bgcolor => $background_color);
    print h1("Personalization complete!");
    print p("Welcome to our site, $first_name $last_name!");
}
print $query->end_html;

# Disconnect from the database
$dbh->disconnect();
```

### 16.3.3 使用Cookie

现在用户的浏览器中包含一个带有MD5值的Cookie，任何Web/数据库应用程序都可以使用该Cookie来检索关于用户的信息。以下程序`personal-db-homepage.pl`利用`UserInfo`表中的信息为用户创建一个简单的主页。

个性化主页采用用户自选的背景颜色，并在用户生日时显示一条特别的消息。由于生日字段包含年份，我们不能简单地将 birthday 与 NOW() 进行比较。相反，我们必须从 birthday 和内置的 CURRENT_DATE 值中提取月份和日期，使用 PostgreSQL 的 to_char 函数，然后比较这些字符串的结果：

```perl
#!/usr/bin/perl -T
# filename: personal-db-homepage.pl

use strict;
use warnings;
use CGI qw(:standard);
use CGI::Carp qw(fatalsToBrowser);
use DBI;

# Declare some variables that we will use later
my $first_name;
my $last_name;
my $bgcolor;
my $today_is_birthday;

# Create a new instance of CGI
my $query = new CGI;

# Connect to the database
my $username = 'reuven';
my $password = '';
my $dbh = DBI->connect("DBI:Pg:dbname=coreperl", $username, $password,
                       { 'AutoCommit' => 1, 'RaiseError' => 1}) ||
    die "Error connecting: '$DBI::errstr' ";

# Get the user's MD5 cookie
my $oid_md5 = $query->cookie(-name => "userid");

# Send an appropriate MIME header
print $query->header(-type => "text/html");

# If the user has an ID, then grab personalization information
# from the database
if ($oid_md5)
{
    # Create the query
    my $sql = "SELECT first_name, last_name, bgcolor, ";
    $sql    .= "( to_char(birthday, 'Day Mon D') = ";
    $sql    .= "  to_char(CURRENT_DATE, 'Day Mon D')) as today_is_birthday ";
    $sql    .= "FROM UserInfo ";
    $sql    .= "WHERE oid_md5 = ?";

    # Prepare the query
    my $sth = $dbh->prepare($sql);

    # Execute the query
    $sth->execute($oid_md5);

    # Grab data about this user
    while (my $row = $sth->fetchrow)
    {
        ($first_name, $last_name,
         $bgcolor, $today_is_birthday) = @row;
    }

    # Print a "welcome back" page for this user
    print $query->start_html(-title => "Welcome back!",
                             -bgcolor => $bgcolor);

    print h1("Welcome back!"),
        p("You are: $first_name $last_name");

    # Congratulate the user if today is the birthday
    if ($today_is_birthday)
    {
        print p(b("Happy birthday!"));
    }

    # Finish this SQL statement
    $sth->finish;
}
# Otherwise, welcome people to the site, and point them toward
# personalization
else
{
    print $query->start_html(-title => "Welcome!");
    print h1("Welcome!"),
        p("You can personalize the site by going to",
         a({href => "/personalize-form.html"}, "this page"), "."),
        p("Enjoy!");
}
print $query->end_html;

# Disconnect from the database
$dbh->disconnect;
```

## 16.3.4 恢复 Cookie

当用户购买新电脑或安装新浏览器时，我们设置的 cookie 将会有效消失。使用 cookie 进行个性化的网站必须因此提供一种方式，让用户能够恢复丢失的 cookie。

最简单的方法是让用户将其电子邮件地址和密码输入 HTML 表单。（电子邮件地址在 UserInfo 的定义中被声明为 UNIQUE，因此不存在错误恢复其他用户 cookie 的风险。）例如：

```perl
#!/usr/bin/perl -T
# filename: restore-cookie.pl

use strict;
use warnings;
use CGI qw(:standard);
use CGI::Carp qw(fatalsToBrowser);
use DBI;

# Declare a variable for the user's ID
my $oid_md5;

# Create a new instance of CGI
my $query = new CGI;

# Connect to the database
my $dbusername = 'reuven';
my $dbpassword = '';
my $dbh = DBI->connect("DBI:Pg:dbname=coreperl", $dbusername, $dbpassword,
                       { 'AutoCommit' => 1, 'RaiseError' => 1}) ||
    die "Error connecting: '$DBI::errstr' ";

$dbh->trace(3, "/tmp/dbi-trace.txt");

# Get the email and password that were entered
my $email = $query->param("email");
my $password = $query->param("password");

# Make sure that both were entered
unless ($email and $password)
{
    print $query->header("text/html");
    print $query->start_html(-title => "Missing information");

    print h1("Missing information"),
        p("Your e-mail address and password are required",
          "in order to restore the cookie. Please try again.");
    print $query->end_html;
    exit;
}

# Create the query
my $sql = "SELECT oid_md5 ";
$sql   .= "FROM UserInfo ";
$sql   .= "WHERE email = ? ";
$sql   .= "AND password = ?";

# Prepare the query
my $sth = $dbh->prepare($sql);

# Execute the query
$sth->execute($email, $password);

# Get the returned row, if there was one
($oid_md5) = $sth->fetchrow_array;
warn "oid_md5 = '$oid_md5'";

$sth->finish();

# If there is an ID, then restore the user's cookie
if ($oid_md5)
{
    # Create a cookie
    my $cookie = $query->cookie(-name => "userid",
                                -value => $oid_md5,
                                -path => "/cgi-bin",
                                -expires => "+1y");

    # Send an appropriate MIME header, with the cookie
    print $query->header(-type => "text/html",
                         -cookie => $cookie);

    print $query->start_html(-title => "Success!");

    print h1("Success!"),
          p("We were able to restore your registration cookie."),
          p("Go to your",
            a({href => "/cgi-bin/personal-db-homepage.pl"},
              "personal home page"));
}
else
{
    print $query->header(-type => "text/html");
    print $query->start_html(-title => "Bad email or password");
    print h1("Bad email or password"),
        p("Sorry, but the entered email address and password",
          "were not in our records."),
        p("Try again, or",
          a({href => "/personalize-form.html"},
            "register."));
}

# End everything
print $query->end_html;

# Disconnect from the database
$dbh->disconnect;
```

## 16.3.5 编辑个人资料

前面的应用展示了如何为网站添加个性化功能。但如果我们想让用户修改数据库中的信息，就必须编写一个"个人资料编辑器"。

本节中的简单个人资料编辑器利用了 GET 和 POST 请求之间的区别。使用 GET 调用时，我们的程序会在 HTML 表单中显示用户当前的个人资料。然后可以修改此表单并通过 POST 提交给 Web 服务器。程序使用用户的信息更新数据库，然后再次显示 HTML 表单，以便用户进行修改。

edit-profile.pl 大量使用 CGI 模块提供的 HTML 格式化功能，包括 popup_menu 和与表格相关的函数。有关这些函数的完整说明，请参见 perldoc CGI：

```perl
#!/usr/bin/perl -T
# filename: edit-profile.pl

use strict;
use warnings;
use CGI qw(:standard);
use CGI::Carp qw(fatalsToBrowser);
use DBI;

# -----------------------------------------------------------------
# Set up some useful variables
# -----------------------------------------------------------------
my ($first_name, $last_name, $bgcolor, $birthday, $email, $password);

my %months = (1 => "January", 2 => "February", 3 => "March",
             4 => "April", 5 => "May", 6 => "June",
             7 => "July", 8 => "August", 9 => "September",
             10 => "October", 11 => "November", 12 => "December");

my %colors = ("#000000" => "Black", "#0000FF" => "Blue",
              "#00FF00" => "Green", "#FF0000" => "Red",
              "#FFFFFF" => "White");

# Create a new instance of CGI
my $query = new CGI;

# Send an appropriate MIME header
print $query->header(-type => "text/html");

# Connect to the database
my $dbusername = 'reuven';
my $dbpassword = '';
my $dbh = DBI->connect("DBI:Pg:dbname=coreperl", $dbusername, $dbpassword,
                     {
                       'AutoCommit' => 1, 'RaiseError' => 1}) ||
          die "Error connecting: '$DBI::errstr' ";

# Get the user's ID from the cookie
my $oid_md5 = $query->cookie(-name => "userid");

# Make sure that the user has a cookie
die "You do not have a user ID! Register or restore your cookie."
    unless $oid_md5;

# ---------------------------------------------------------------
# If we were invoked with POST, then UPDATE the user's row
# with the values they provided
# ---------------------------------------------------------------

if ($query->request_method eq "POST")
{
    my @pairs;

    my $sql = "UPDATE UserInfo ";
    $sql .= " SET first_name = ?,      last_name = ?, ";
    $sql .= "        bgcolor = ?, birthday = ?, ";
    $sql .= "      email = ? ,          password = ? ";
    $sql .= "WHERE  oid_md5 = ?";

    # Prepare the query
    my $sth = $dbh->prepare($sql);
```



 ```perl
# Execute the query
$sth->execute($query->param("first_name"),
            $query->param("last_name"),
            $query->param("bgcolor"),
            $query->param("birthday"),
            $query->param("email"),
            $query->param("password"),
            $oid_md5);
}
```

```
# ------------------------------------------------------------------
# 不管我们是通过 POST 还是 GET 调用的，
# 我们都需要使用 SELECT 语句从数据库中检索用户信息。
# ------------------------------------------------------------------
```

```
# 创建查询
my $sql = "SELECT first_name, last_name, ";
$sql    .= " bgcolor, birthday, email, password ";
$sql    .= "FROM UserInfo ";
$sql    .= "WHERE oid_md5 = ?";
```

```
# 准备查询
my $sth = $dbh->prepare($sql);
```

```
# 执行查询
$sth->execute($oid_md5);
```

```
# 获取该用户的数据
while (my @row = $sth->fetchrow)
{
    ($first_name, $last_name, $bgcolor,
     $birthday, $email, $password) = @row;
}
```

```
$sth->finish;
```

```
# 显示 HTML 表单
print $query->start_html(-title => "Edit your profile");
print h1("Edit your profile");
```

```
# 将表单指向自身
print '<Form method="POST" action="', $query->script_name, '">', "\n\n";
```

```
print "<Table>\n";
```

```
# 使用 CGI.pm 的实用函数打印一些基础文本字段
print TR(td(p("First name"),
		d(textfield({name => "first_name", value => $first_name}))),
	TR(td(p("Last name"),
		d(textfield({name => "last_name", value => $last_name}))),
	TR(td(p("E-mail address"),
		d(textfield({name => "email", value => $email}))),
	TR(td(p("Birthday"),
		d(textfield({name => "birthday", value => $birthday}))),
	TR(td(p("Password"),
		d(textfield({name => "password", value => $password}))));

# 打印背景颜色列表
print TR(td(p("Background color"),
		d(popup_menu({
			-name => "bgcolor",
			-values => [keys %colors],
			-default => $bgcolor,
			-labels => \%colors
		})));

print "</table>\n";

# 创建“提交”按钮
print '<P><input type="submit" value="Save settings"></P>', "\n";
print "</Form>\n";

print $query->end_html;

# 断开数据库连接
$dbh->disconnect;
```

## 16.4 结论

本章介绍了 Web/数据库应用程序的概念，这类应用程序将服务器端 Web 应用与关系数据库结合在一起。正如我们所看到的，Perl 的 CGI 和 DBI 模块使得在短时间内创建复杂的应用程序变得简单且直接。本章中的程序演示了：

- 如何将信息从数据库读取到 CGI 程序中，
- 如何编写一个基于数据库信息生成图形输出的 CGI 程序，
- 如何创建简单的明信片系统，以及
- 如何创建个性化的网站，其中用户的偏好存储在数据库中。

# MOD_PERL

## 本章主题

- mod_perl 的安装与配置
- 编写处理器 (Handlers)
- Apache::Registry
- Apache::DBI
- Apache::Session

# 第 17 章

前几章演示了我们如何利用 CGI 程序轻松创建动态 Web 内容和 Web/数据库应用程序。但任何写过 CGI 程序的人都能证明，CGI 有一个主要问题：它的运行速度极其缓慢。

幸运的是，Apache HTTP 服务器的用户可以选择使用 mod_perl，它将一个完整的 Perl 副本置于 Apache 内部。这使得使用 Perl 模块创建 Web/数据库应用程序成为可能，而无需创建任何额外的进程。

在讨论 mod_perl 的安装过程后，我们将研究各种用于创建自定义内容的 Perl 模块。我们还将研究 Perl 模块 Apache::DBI（它可以保持数据库连接开启以进一步提升性能）、Apache::Session（允许我们跟踪单个用户的会话信息）以及 Apache::Registry（可加速旧有的 CGI 程序）。

在本章结束时，你应该能够理解 mod_perl 如何帮助你编写 Web 应用程序，如何编写此类应用程序，以及如何将其集成到从数据库创建动态内容的网站中。

## 17.1 安装和配置 mod_perl

*mod_perl*（由 Doug MacEachern 编写）将 Perl 的一个副本置于你的 Apache HTTP 服务器中。安装完成后，*mod_perl* 使你能够使用 Perl 模块而非用 C 编写的编译模块来更改 Apache 的默认行为。为 *mod_perl* 编写的 Perl 模块在 Apache 进程内部执行，从而节省了每次调用 CGI 程序时启动新进程的开销。

### 17.1.1 mod_perl 的优势

将 *mod_perl* 编译进 Apache 服务器会给你带来以下好处：

- 一个面向对象的 Perl 接口，用于访问 Apache 的内部机制，
- 能够编写 Perl 模块来定制 Apache 的行为，包括生成动态 Web 内容，以及
- 在 Perl 中设置配置指令，而不是使用 Apache 传统的名称-值对。

与 *mod_perl* 相关的主要成本是内存：编译了 *mod_perl* 的 Apache 服务器比没有安装 *mod_perl* 的对应版本使用更多的内存，而且每个加载的 Perl 模块都会增加其内存占用。此外，使用 *mod_perl* 会将你限制在 Apache 上，而不能坚持使用像 CGI 这样的通用标准。

### 17.1.2 处理器 (Handlers)

当 Apache 收到 HTTP 请求时，它会调用一系列被称为“处理器”的子程序来解析请求并生成响应。通常，处理器是用 C 编写的，作为 Apache 模块的一部分，并在安装时编译进服务器。*mod_perl* 允许我们使用 Perl 编写处理器子程序，从而定制从身份验证、内容生成到错误日志记录的任何环节。

在 *mod_perl* 的世界中，每种处理器类型都有不同的名称。生成内容（无论是动态生成还是从文件系统获取）的子程序简单地被称为 `PerlHandler`；基于 IP 地址拒绝访问的处理器被称为 `PerlAccessHandler`；修改 Apache 将 URL 转换为文件名的处理器被称为 `PerlTransHandler`。完整的处理器列表可以在 Stas Bekman 的 mod_perl 指南中找到：http://perl.apache.org/guide/。

处理器通常编写为 Perl 模块中名为 `handler` 的子程序。因此，当我们说一个 PerlHandler 是 `Apache::Foo` 时，我们真正的意思是 `Apache::Foo::handler` 将在每次 Apache 需要产生内容时被调用。

### 17.1.3 安装

安装 mod_perl 几乎总是意味着需要重新编译 Apache，使用来自 http://www.apache.org 和 http://perl.apache.org 的源代码。关于如何编译 mod_perl 的详细说明在解压 mod_perl 源代码后的 `INSTALL.apaci` 文件中。如果你希望使用 mod_perl 进行不仅仅是自定义内容创建的操作，请确保在编译期间设置 `EVERYTHING=1`。

> CORE 笔记
> 现在可以使用名为动态共享对象 (DSO) 的系统在不重新编译 Apache 的情况下安装 mod_perl。不幸的是，许多人在将 mod_perl 作为 DSO 使用时遇到了问题。目前最好避开这种组合。

一旦 mod_perl 安装完成，Apache 将在 Server HTTP 标头中返回一个签名。例如，我的服务器（在 www.lerner.co.il）返回以下 Server 标头：

```
Server: Apache/1.3.20 (Unix) mod_perl/1.26
```

如你所见，我在 Unix 系统上运行 Apache 1.3.20，并安装了 mod_perl 1.26 版本。检查 Server 标头是确定是否成功安装或升级 mod_perl 的快捷且简单的方法。

### 17.1.4 配置

```
SetHandler perl-script
PerlHandler Apache::Foo
```

以下配置将 `Apache::Throttle` 绑定到 `PerlTransHandler`：

```
SetHandler perl-script
PerlTransHandler Apache::Throttle
```

我们可以通过将配置指令包含在 `<Directory>`、`<Location>` 或 `<File>` 段中来限制其作用范围，这些段在 Apache 手册中有所描述（参见 http://httpd.apache.org/）。例如，以下配置使 `Apache::Bar` 负责对 **headerfooter** 目录的访问，而对其他地方无效：

```
<Directory /usr/local/apache/htdocs/headerfooter>
    SetHandler perl-script
    PerlAccessHandler Apache::Bar
</Directory>
```

同样地，我们可以使用 `<Location>` 指令将影响限制在单个 URL 上。以下配置告诉 Apache，任何以 `/perl-status` 开头的 URL 都应由 `Apache::Status` 处理：

```
<Location /perl-status>
    SetHandler perl-script
    PerlHandler Apache::Status
</Location>
```

## 17.2 配置指令

`mod_perl` 定义了许多可以放置在 `httpd.conf` 内部的配置指令。本节列出了其中的几个；完整列表可以在 `perld` Apache 中找到。

### 17.2.1 PerlModule

在将 Perl 模块与处理器关联之前，我们必须首先使用 `PerlModule` 指令将其加载到内存中。该指令可以接收



## 17.2.2 PerlModule

你可以通过`PerlRequire`指令在Apache启动时定义变量并执行Perl代码。该指令接受一个文件名作为参数，并在初始化期间评估文件内容。指定的文件必须返回`TRUE`，否则Apache将报告错误：

```
PerlRequire filename.pl
```

## 17.2.3 污点检测与警告

要在`mod_perl`下激活污点检测，你必须使用`PerlTaintCheck`指令并将其值设置为`On`。如果`mod_perl`在模块中遇到`-T`标志，它将发出警告，提醒你使用`PerlTaintCheck`代替。`warnings`模块在`mod_perl`内继续照常工作。但是，即使模块缺少`use warnings`语句，`mod_perl`也可以通过将`PerlWarn`的值设置为`On`来激活警告。

## 17.2.4 PerlSetVar

`PerlSetVar`指令允许我们在`httpd.conf`中设置变量，这些变量可以从我们的处理器内部读取。例如，以下设置将变量`Foo`的值设为`Bar`：

```
PerlSetVar Foo Bar
```

`PerlModule`在Apache分裂为多个子进程之前将模块加载到内存中。在许多情况下，这意味着该模块将在各个Apache进程之间共享，从而可以显著节省内存。因此，你不仅应该对每个处理器模块使用`PerlModule`，还应该对处理器可能使用`use`加载的每个模块使用它。

通常，`PerlModule`仅在Apache首次启动时加载模块。但是通过激活随`mod_perl`附带的`Apache::StatINC`模块，你可以告诉Apache将模块的修改时间戳与其上次加载的时间进行比较。这在开发过程中非常有帮助，免去了每次修改Perl模块都必须重启Apache的麻烦。要激活此功能，请在你的`httpd.conf`中插入以下内容：

```
PerlModule Apache::StatINC
PerlInitHandler Apache::StatINC
```

## 17.3 三个简单的处理器

编写Perl处理器模块相对简单：

- 按照惯例，将与mod_perl相关的模块放在Apache::命名空间层次结构下。
- 始终在mod_perl处理器中包含`use strict`，以避免意外定义全局变量。mod_perl会在HTTP请求之间缓存全局值，而词法变量在每次请求后都会超出作用域。（全局变量在特定的Apache进程内被缓存，这使得调试此类问题尤其困难。）`use strict`确保我们不会错误地使用全局变量，从而避免内存泄漏和意外结果。
- 其处理器子例程应期望被调用时带有一个参数，即传统上称为`$r`的Apache请求对象。你的模块可以使用此对象来设置Content-type响应头（使用`$r->content_type()`），发送HTTP响应头（使用`$r->send_http_header()`），将消息写入错误日志（`$r->log_error()`），向用户的浏览器发送数据（使用`$r->print()`）等等。完整列表请参见`perldoc Apache`。
- 执行任何必要的计算，包括打开文件、读取用户HTTP请求中发送的参数以及与关系数据库通信。
- 返回一个常量（在Apache::Constants中定义），告诉Apache该处理器是否成功处理了其任务（OK）、是否允许另一个处理器有机会产生响应（DECLINED），或者是否找不到指定的文件（FORBIDDEN）。Perl处理器不直接返回HTTP响应代码，而是将结果传递给Apache，然后由Apache向用户的浏览器发送响应。
- 除非你想终止执行它的整个Apache进程，否则不要在处理器内调用exit。如果你必须调用exit并且无法返回一个简单的值，请使用`Apache::exit`。

接下来的三个部分将演示如何使用一些简单的Perl模块，通过mod_perl轻松更改Apache的默认行为。

### 17.3.1 Apache::HelloWorld

这是一个简单的“Hello, world”处理器模块：

```
package Apache::HelloWorld;
# filename HelloWorld.pm

use strict;

# Import constants for mod_perl
use Apache::Constants qw(OK);

sub handler
{
    # Get the Apache request object
    my $r = shift;

    # Set the Content-type
    $r->content_type('text/html');

    # Send the HTTP response headers
    $r->send_http_header();

    # Send some HTML
    $r->print('<html><head><title>Hello, world!</title>
</head>
<body>
<p>Hello, world!</p>
</body>
</html>');

    return OK;
}

1;
```

要将Apache::HelloWorld安装为所有以/hello-world开头的URL的默认处理器，请在你的httpd.conf中放入以下内容并重启你的Apache服务器：

488 第17章 mod_perl

```
PerlModule Apache::HelloWorld
<Location /hello-world>
    SetHandler perl-script
    PerlHandler Apache::HelloWorld
</Location>
```

### 17.3.2 Apache::HeaderFooter

我们也可以编写处理器，在将磁盘文件返回给用户浏览器之前，解释或修改其内容。例如，Apache::HeaderFooter会在所有HTML文件的顶部和底部静默地插入页眉和页脚。该处理器使用`$r->filename()`检索请求的文件名，并通过不带任何参数调用`$r->content_type()`来确定它是否是HTML文件。要读取文件内容，我们使用Apache::File，它的工作方式类似于IO::File（参见第9.3.6节），但速度更快，并包含几个使服务器端文件处理相对容易的方法。还要注意页眉和页脚文本如何在httpd.conf中使用PerlSetVar设置，以及如何在我们的处理器子例程中使用`$r->dir_config()`方法检索：

```
package Apache::HeaderFooter;
# filename: HeaderFooter.pm

use strict;
use Apache::File;

# Import constants for mod_perl
use Apache::Constants qw(OK DECLINED NOT_FOUND);

sub handler
{
    # Get the Apache request object
    my $r = shift;

    # Only handle text/html files
    return DECLINED unless ($r->content_type eq "text/html");

    # Send an appropriate MIME header
    $r->send_http_header;

    # Send the file
    my $FILE;
    if (my $FILE = Apache::File->new($r->filename))
    {
        # Slurp up files at once
        undef $/;

        # Grab the file's contents
        my ($contents) = (<$FILE>);

        # Set the header and footer
        my $header = $r->dir_config("header-text") || "<!-- Default header -->\n";
        my $footer = $r->dir_config("footer-text") || "<!-- Default footer -->\n";

        # Add a header to the top
        $contents =~ s|(<Body.*?>)|$1\n$header|i;

        # Add a footer to the bottom
        $contents =~ s|</Body>|$footer\n</Body>|i;

        # Print the contents
        $r->print($contents);

        # Close the filehandle
        $FILE->close;

        # Indicate that all went well
        return OK;
    }
    # produce an appropriate error message
    else
    {
        return NOT_FOUND;
    }
}

1;
```

一旦我们安装了Apache::HeaderFooter，我们就可以通过在httpd.conf中放置以下配置来为服务器上的所有HTML文件激活它：

```
PerlModule Apache::HeaderFooter

<Directory /usr/local/apache/htdocs>
    PerlSetVar header-text "<P>This is the header</P>"
    PerlSetVar footer-text "<P>This is the footer</P>"
    SetHandler perl-script
    PerlHandler Apache::HeaderFooter
</Directory>
```

### 17.3.3 Apache::IgnoreCaps

这个处理器，Apache::IgnoreCaps，即使在大小写错误时也能检索文件。安装了Apache::IgnoreCaps后，用户可以犯大小写错误，服务器仍然会返回正确的文件。

Apache::IgnoreCaps首先使用`-e`测试文件是否存在。如果`-e`返回FALSE，Apache::IgnoreCaps会搜索文件目录以查找近似匹配，结合使用grep和readdir来查找文件名与请求的文件名相同但大小写不同的文件。

如果找到匹配项，handler会将文件内容发送到用户的浏览器，并向Apache返回OK。否则，它返回NOT_FOUND，这会向用户的浏览器发送适当的响应代码和消息。

```
package Apache::IgnoreCaps;
# filename: IgnoreCaps.pm

use strict;
use Apache::File;
use File::Basename;

# Import constants for mod_perl
use Apache::Constants qw(OK NOT_FOUND);

sub handler
{
    # Get the Apache request object
    my $r = shift;
```



## 17.3 三个简单的处理程序

```perl
# 获取文件名
my $filename = $r->filename;

# 如果不存在同名文件，则遍历
# 该目录中的其他文件，寻找一个
# 大小写不同的文件。如果文件
# 存在，则无需进一步操作

if (! -e $filename)
{
    my $dirname = dirname($filename);

    if (opendir DIR, $dirname)
    {
        # 在该目录中搜索
        # 名称在忽略大小写时匹配的文件
        my @matches = 
            grep { lc(basename($filename)) eq lc($_) }
            readdir(DIR);

        # 除非找到匹配项，否则放弃
        unless (@matches)
        {
            $r->log_error("[Apache::IgnoreCaps]",
                "No matches for $filename");
            return NOT_FOUND;
        }

        # 使用第一个匹配结果
        $filename = $dirname . "/" . $matches[0];

        # 关闭此目录
        closedir DIR;
    }
    # 如果无法打开目录，则放弃
    # 尝试打开该目录，同时记录
    # 一个错误
    else
    {
        $r->log_error("Apache::IgnoreCaps cannot",
                      qq{open dir "$dirname": $! });
        return NOT_FOUND;
    }
}

# 发送适当的 MIME 头
$r->send_http_header;

# 发送文件。
my $FILE;
if ($FILE = Apache::File->new($filename))
{
    # 打印文件内容
    $r->print($_) while (<$FILE>);

    # 关闭文件句柄
    $FILE->close;

    return OK;
}
# 生成适当的错误消息
else
{
    $r->log_error("[Apache::IgnoreCaps] ");
    $r->log_error(qq{Error opening file "$filename": $! });
    return NOT_FOUND;
}

return OK;
}

1;
```

## 17.4 Apache::Registry

许多网站多年来在 CGI 程序上投入了大量资源。mod_perl 的作者认识到，此类网站很难完全转向 mod_perl，因此开发了 Apache::Registry。Apache::Registry 是一个 PerlHandler，它在很大程度上模拟了 CGI 执行环境。同时，它提供了 mod_perl 的许多优势，包括缓存程序，使其只需编译一次。这意味着在 Apache::Registry 下运行的 CGI 程序将比在 CGI 下运行的相同程序更快。

我们像配置任何其他 PerlHandler 一样配置 Apache::Registry，通过一个 Location 部分赋予它对一组 URL 的控制权。注意我们如何使用 Alias 将 /perl-bin URL 连接到磁盘上的物理目录。我们还指定了 ExecCGI 选项，这使得在该目录中执行程序成为可能：

```apache
<Directory /usr/local/apache/perl-bin>
    SetHandler perl-script
    PerlHandler Apache::Registry
    Options ExecCGI
</Location>
```

此配置将 perl-bin 变成一个类似于 cgi-bin 的目录。但是，在 Apache::Registry 下运行的程序仍然是通过 mod_perl 执行的。因此，-T 标志被忽略，全局变量在程序调用之间是持久的。

## 17.5 实用模块

mod_perl 附带了大约两打模块，还有更多模块可以从 CPAN 获取（参见第 1.6 节）。本节描述其中四个模块，它们将使使用 mod_perl 更容易。

### 17.5.1 Apache::Request

Apache::Request 是 Apache 的一个子类，它使得处理用户输入变得容易。具体来说，它实现了一个 param 方法，其工作方式与 CGI 模块的 param 方法非常相似。以下模块显示其 foo 和 bar 参数的值，这些参数可以通过 GET 或 POST 方法传递：

```perl
package Apache::Params;
# filename: Params.pm

use Apache::Request;

sub handler
{
    my $r = shift;
    my $request = new Apache::Request($r);

    $r->content_type("text/html");
    $r->send_http_header();

    my $foo = $request->param('foo');
    my $bar = $request->param('bar');

    # 发送一些 HTML
    $r->print("<html><head><title>Parameters</title>
</head>
<body>
<p>Foo = '$foo'</p>
<p>Bar = '$bar'</p>
</body>
</html>");

    return OK;
}

1;
```

你可以通过在 httpd.conf 中插入以下内容，将 Apache::Params 安装在你的 Apache 服务器上：

```apache
PerlModule Apache::Params
<Location /params>
    SetHandler perl-script
    PerlHandler Apache::Params
</Location>
```

### 17.5.2 Apache::Cookie

Apache::Cookie 模块使得处理 HTTP cookie 变得相对容易，无需手动读取 Cookie 和写入 Set-Cookie 头。Apache::Cookie 具有与 CGI::Cookie 类似的接口，后者提供了一个面向对象的 cookie 读写接口。

要读取一个 cookie 值，请在 Apache::Cookie 类上调用 fetch。这将返回一个哈希，其键是 cookie 名称，值是 cookie 对象。你可以通过调用单个 cookie 对象上的 value 方法来获取其值。

同样，你可以通过调用 new 构造函数来创建一个 cookie（并向用户的浏览器发送适当的 Set-Cookie 头），指定 Apache 对象（$r）、cookie 的名称和值，以及许多可选参数。要将 cookie 作为 HTTP 响应的一部分发送，你必须随后调用 bake 方法。

以下 Apache::CookieStuff 模块使用这些方法来检索 cookie，并在每次 HTTP 请求时重置其值。该模块在 Apache 错误日志中记录其进度，并在显示的文档中显示最近接收到的 cookie 值：

```perl
package Apache::CookieStuff;
# filename: CookieStuff.pm

use strict;
use Apache::Cookie;
use Apache::File;

# 导入 mod_perl 的常量
use Apache::Constants qw(OK DECLINED NOT_FOUND);

sub handler
{
    # 获取 Apache 请求对象
    my $r = shift;

    # 仅处理 text/html 文件
    return DECLINED unless ($r->content_type eq "text/html");

    # --------------------------------------------------------
    # 获取现有的 last_visited cookie（如果存在）

    my %cookies = fetch Apache::Cookie;

    my $last_visited;

    if (exists $cookies{'last_visited'})
    {
        $last_visited = $cookies{'last_visited'}->value;
        $r->log_error("Got 'last_visited' cookie => '$last_visited'");
    }
    else
    {
        $r->log_error("No 'last_visited' cookie");
    }

    # ------------------------------------------------------------
    # 发送新的 last_visited cookie

    my $current_time = localtime;

    my $cookie = Apache::Cookie->new($r,
                                     -name => 'last_visited',
                                     -value => $current_time);

    $r->log_error("Setting last_visited to '$current_time'");

    $cookie->bake();

    # ------------------------------------------------------------
    # 发送适当的 MIME 头
    $r->send_http_header();

    # 发送文件
    my $FILE;
    if (my $FILE = Apache::File->new($r->filename))
    {
        # 一次读入整个文件
        undef $/;

        # 获取文件内容
        my ($contents) = (<$FILE>);

        my $footer = "<hr>\n<p>Last visited: '$last_visited'</p>\n"
            if $last_visited;

        # 在底部添加页脚
        $contents =~ s|</body>|$footer\n</body>|i;

        # 打印内容
        $r->print($contents);

        # 关闭文件句柄
        $FILE->close;

        # 表明一切正常
        return OK;
    }
    # 生成适当的错误消息
    else
    {
        return NOT_FOUND;
    }
}
1;
```

我在系统的主要 HTML 目录中安装了 Apache::CookieStuff，并在 `httpd.conf` 中使用了以下指令：

```apache
PerlModule Apache::CookieStuff
<Directory /usr/local/apache/htdocs>
    SetHandler perl-script
    PerlHandler Apache::CookieStuff
</Directory>
```

### 17.5.3 Apache::DBI

PerlHandler 比具有相同功能的 CGI 程序要快得多。然而，还有一个额外的瓶颈阻碍了更高的性能：数据库访问。

连接到关系数据库是一项相对耗时的任务，因为数据库并非设计用于处理短期连接。相反，它们旨在处理少量长期连接，在每个连接中处理许多查询。由于 CGI 程序作为与 HTTP 服务器独立的进程运行，它们无法将数据库连接保持超过一次调用。

Apache::DBI 通过一次连接到数据库并将产生的 $dbh 存储在全局变量中来避免此问题。由于全局变量在 HTTP 事务之间被缓存，这意味着你的 mod_perl 处理程序只需要连接一次



我需要仔细处理这段OCR文本。让我先分析一下，然后输出纠正后的结果。



## 18.1.2 基本的 Mason 语法

每个 Mason 组件都由 HTML、Perl 代码或两者混合构成。最简单的组件完全由 HTML 组成，不包含任何嵌入的 Perl 代码。然而，大多数组件至少包含一些 Perl 代码，这些代码可以通过三种方式添加：

-   以 `%` 字符开头的行被视为 Perl 代码，而非 HTML。这通常用于控制结构和条件性地插入 HTML：

```
% if ($logged_in)
<P>You are logged in.</P>
% } else {
<P>You are not logged in.</P>
% }
```

-   伪 HTML 标签 `<%` 和 `%>` 包含 Perl 代码。这通常用于在原本是静态 HTML 页面的内部进行变量和值的插值：

```
<P>The time is <% localtime time %>.</P>
<P>2 + 2 is <% 2 + 2 %>.</P>
```

-   较长的 Perl 代码段可以放在 `<%perl>` 节中。这些节对于执行计算很有用，但任何返回值都会被忽略。这意味着 `<%perl>` 节不能用于将值插值到组件中。然而，它们经常与其他类型的 Perl 节结合使用：

```
<%perl>
my $login_name = get_login_name();
</%perl>

% if ($login_name) {
<P>Hi, <% $login_name %>!</P>
% } else {
<P>Hi there!</P>
% }
```

正如前面的代码所示，在 `<%perl>` 节中定义的词法变量可以在组件内的任何位置使用。

### 18.1.3 $r 和 $m

每个 Mason 组件都可以访问 `$r`，即 Apache 请求对象。因此，组件可以利用 `$r` 来检索或设置与 Apache 相关的值。`$r` 的此类用途范围很广，从检查 HTTP 请求方法到测试返回文档的内容类型。

第二个对象 `$m` 是 Mason 请求对象，它使得执行各种与组件相关的任务成为可能。例如，`$m->current_comp` 方法返回一个对应于当前组件的对象，`$m->scomp` 检索组件生成的 HTML，而 `$m->fetch_comp` 检索一个对应于指定名称的组件的对象。（组件对象的类型为 `HTML::Mason::Request`，并支持多种方法。）

### 18.1.4 <%once> 和 <%init>

除了常规的 `<%perl>` 节之外，每个组件可以有一个 `<%once>` 节和一个 `<%init>` 节。它们的工作方式与 `<%perl>` 节类似，但有一些细微的差别。

`<%init>` 节在任何 `<%perl>` 节之前求值，但在 `<%once>` 之后。传统上，`<%init>` 节放置在组件的末尾，以便组件的顶部部分尽可能看起来像标准 HTML。以下 `<%init>` 节为 `$username` 变量赋一个常量值：

```
<%init>
# Get the user's name
my $username = get_user_name();
</%init>
```

`<%init>` 相对于 `<%perl>` 的优势是美学上的。将代码放在文档顶部的 `<%perl>` 节中与放在其末尾的 `<%init>` 节中没有区别。

`<%once>` 节在 `<%init>` 之前求值，但仅在组件首次加载到 Mason 时执行。这对于定义常量变量特别有用：

```
<%once>
my @months = qw(Jan Feb Mar Apr May Jun
                 Jul Aug Sep Oct Nov Dec);
</%once>
```

`<%once>` 也可以用于初始化更复杂的数据结构和对象。然而，某些对象，如数据库句柄，不应定义在 `<%once>` 节中，因为它们无法传递给新的子进程。如果我们已经安装并配置了 `Apache::DBI`，那么我们可以在 `<%once>` 节中定义数据库相关变量，然后在 `<%init>` 节中连接到数据库：

```
<%once>
my $dbh;   # Declare, but don't assign

# Define all of our database-related variables,
# but don't connect to the database itself
my $dbuser = 'reuven';
my $dbpassword = 'reuvenpass';

my $dsn = "DBI:Pg:dbname=coreperl";
</%once>
```

```
<%init>
$dbh = DBI->connect($dsn, $dbuser, $dbpassword,
    {'AutoCommit' => 1, 'RaiseError' => 1, 'PrintError' => 1}) ||
    die "Cannot connect: $DBI::errstr";
</%init>
```

### 18.1.5 调用组件

一个 Mason 组件可以调用另一个组件，就像一个子程序可以调用另一个子程序一样。执行此操作的语法是：

```
<& other-component.comp &>
```

如果这出现在一个 Mason 组件中，它将被 `other-component.comp` 的内容替换。（`.comp` 后缀是我个人的约定，用于表示该组件旨在被导入到另一个组件中，而不是为公共使用而设计。）以下组件演示了如何在文档中插入页眉（`header.comp`）和页脚（`footer.comp`）：

```
<html>
<head><title>Test page</title></head>

<body>
    <& header.comp &>
    <h1>Test page</h1>
    <& footer.comp &>
</body>
</html>
```

以下是 `header.comp` 的一个示例定义：

```
<!-- beginning of header.comp -->
<hr>
<p>Test Web site for Mason</p>
<hr>
<!-- end of header.comp -->
```

对于最终用户来说，看起来 `header.comp` 的内容始终是测试页面的一部分，而不是独立的组件。HTML 注释虽然不是必需的，但在问题发生时使调试更容易。

### 18.1.6 参数

与 CGI 程序一样，Mason 组件可以接收在 GET 或 POST 请求中传递的名称-值对。然而，在 Mason 中，这样的参数成为完整的 Perl 变量，从而消除了为每个我们希望检索的值调用 `$query->param()` 的需要。参数通常在 `<%args>` 节内声明。这些节传统上放置在组件的底部。例如：

```
<html>
<head><title>Your name is <% $firstname %></title></head>

<body>
<p>Your first name is <% $firstname %></p>
</body>

</html>

<%args>
$firstname
</%args>
```

使用 `firstname` 名称-值对调用前面的组件将为词法变量 `$firstname` 分配相应的值：

```
argsdemo.html?firstname=Reuven&lastname=Lerner
```

如果未向组件传递 `firstname` 名称-值对，Mason 将退出并显示错误，显示堆栈跟踪并抱怨未传递 `firstname` 参数。通过这种方式，Mason 加强了 Perl 通常宽松的参数传递系统。

要使一个参数可选，请在其名称和默认值之间放置一个箭头（`=>`）：

```
<%args>
$firstname => '(No first name)'
</%args>
```

> **核心注意**
>
> *在默认值后放置分号会导致语法错误。*

当一个组件调用另一个组件时，它可以在被调用组件名称之后的列表中传递一个或多个参数：

```
<& footer.comp, email => 'webmaster@coreperl.com' &>
```

`footer.comp` 的以下版本生成一个可以合并到另一个 Mason 组件中的页脚。如果调用者传递了一个 `email` 参数（如前面的示例所示），该值将被打印在页脚中：

```
<p><i>Our company's Web site</i></p>
<!-- beginning of footer.comp -->
<hr>
% if ($email) {
<address><a href="mailto:<% $email %>"><% $email %></a></address>
% }
<!-- end of footer.comp -->
```

```
<%args>
$email => undef
</%args>
```

组件也可以通过 `$m->comp` 方法相互调用。以下代码行在功能上等同于前面的 `<& &>` 部分：

```
<%perl>
$m->comp('footer.comp', email => 'webmaster@coreperl.com');
</%perl>
```

## 18.1.7 HTML 组件

最简单的 Mason 组件产生 HTML 输出，类似于 `header.comp` 和 `footer.comp`。然而，组件可以比那更复杂。例如，一个网站可能想要生成一个 HTML 菜单，其中包含插入到数据库中的最新新闻条目。以下组件生成一个 Articles 表中最新条目的 HTML 格式列表：

```
<!-- beginning of show-stories.comp -->
% if (@articles) {

% foreach my $story (@articles) {
<H2><% $story->{headline} %></H2>
<P><% $story->{body} %></P>
% }

% } else {

<P>No news items.</P>

% }

<%once>
my $dbh;
</%once>

<%init>
# Connect to the database
my $user = 'news';
my $password = 'newspw';
my $dsn = "DBI:Pg:dbname=coreperl";

$dbh = DBI->connect($dsn, $user, $password,
    {'AutoCommit' => 1, 'RaiseError' => 1, 'PrintError' => 1}) || 
    die "Cannot connect: $DBI::errstr";

# Get the news items
my $sql = "SELECT headline, body, posting_date ";
$sql .= " FROM Articles ";
$sql .= " ORDER BY posting_date DESC ";

my $sth = $dbh->prepare($sql);
$sth->execute();

my @articles;
my $row_ref;

# Put the list of articles into @articles
while ($row_ref = $sth->fetchrow_arrayref)
{
```

```perl
my ($headline, $body, $posting_date) = @$row_ref;

push @articles, {headline => $headline,
                 body => $body,
                 posting_date => $posting_date};
}
</%init>
<!-- end of show-stories.comp -->
```

一旦该组件就位，站点上的任何组件都可以通过包含以下内容来加入"最新新闻"版块：

```
<& show-stories.comp &>
```

## 18.1.8 值组件

由于 Mason 组件实际上是 Perl 子例程，它们可以返回值而不是生成 HTML。（理论上，一个组件可以既返回值又生成 HTML。然而，这不是一个好做法，通常意味着该组件应该拆分为两个独立的子组件。）通用功能，例如连接数据库，可以放在一个组件中，然后由其他组件调用。

返回值的组件可以通过在 `<%perl>` 部分内调用 `return` 来实现。与普通子例程一样，返回值可以是标量或列表。

虽然 `<& &>` 和 `$m->comp()` 方法调用在组件生成 HTML 时是等效的，但你只能使用后者语法从另一个组件检索值：

```
my $dbh = $m->comp("database-connect.comp");
```

你可以通过添加名称–值对向被调用的组件传递参数：

```
my $dbh = $m->comp("database-connect.comp",
               name1 => 'value1',
               name2 => 'value2');
```

以下是 `database-connect.comp` 的一个版本，它连接到数据库服务器并返回一个数据库句柄：

```
<%perl>
# Connect to the database
my $user = 'atfnews';
my $password = 'atfpass';
my $dsn = "DBI:Pg:dbname=coreperl";

$dbh = DBI->connect($dsn, $user, $password,
        {'AutoCommit' => 1, 'RaiseError' => 1, 'PrintError' => 1}) ||
    die "Cannot connect: $DBI::errstr";

# Now return the database handle
return $dbh;
</%perl>
```

```
<%once>
my $dbh;
</%once>
```

## 18.2 autohandler 和 dhandler

Mason 定义了两个特殊组件：autohandler 和 dhandler。autohandler 会在每个组件之前自动调用，而 dhandler 则在请求的组件不存在时被调用。

## 18.3 autohandler

如果目录中存在名为 autohandler 的组件，Mason 将调用它而不是该目录中的其他组件。这听起来可能不像是一个功能，但它允许站点在一个中心位置设置公共变量、创建统一设计，并有条件地调用其他组件。autohandler 可以通过 `$m->call_next()` 方法调用最初请求的组件。

例如，以下是一个简单的 autohandler，它为每个页面提供统一的标题和页脚：

```
<html>
<head>
<title>Our site </title>
```

```
</head>

<body>
    <% $m->call_next(); %>
</body>
</html>
```

此目录中其他组件的内容将被插入到 `<body>` 和 `</body>` 标签之间。这意味着这些组件只需要包含文本和图片：

```
<h1>This is a page</h1>
```

```
<p>Welcome to our page!</p>
```
```

如果用户请求上述组件，Mason 将调用 autohandler，后者反过来调用我们的内容组件，生成一个 HTML 页面并发送到用户的浏览器。如果我们决定更改站点设计，只需修改 autohandler 即可。如果需要为特定页面设置不同的 URL 处理方式，则可以将控制权交给 dhandler。

### 18.3.1 属性和方法

遗憾的是，autohandler 会确保站点上每个页面都有相同的 `<title>`。考虑到标题对用户非常有用，最好让每个组件自行确定其标题。

我们可以通过在组件中定义"属性"来实现。属性是名称–值对，旨在由 **autohandler** 组件检索，定义在 `<%attr>` 部分中：

```
<h1>This is a page</h1>

<p>Welcome to our page!</p>

<%attr
title => 'Our page'
%>
```

如我们所见，`$m->call_next()` 调用 URL 中请求的组件。我们可以类似地使用 `$m->fetch_next()` 来检索一个表示待调用组件的对象副本，然后调用 `attr` 方法检索 title 属性：

```
<html>
<head>
<title><% $m->fetch_next->attr('title') %> </title>
</head>

<body>
    <% $m->call_next(); %>
</body>
</html>
```

由于属性只能包含静态值，因此它们非常高效。但组件有时需要计算将返回给 autohandler 的值。因此，Mason 组件可以定义方法——可以从 autohandler 或其他地方调用的迷你子例程：

```
<%method current_time>
return scalar localtime;
</%method>
```

正如我们可以使用 `$m->attr()` 检索属性值一样，我们可以使用 `$m->call_method()` 调用方法，将方法名称作为参数传递。

### 18.3.2 dhandler

另一个特殊组件是 dhandler，当没有其他文档匹配请求的 URL 时，它会被作为默认组件调用。因此，dhandler 可以用来创建更好的错误消息。此 dhandler 仅在没有其他组件匹配请求的文件名时被调用，使用 `$r->filename()` 来显示缺失的文件：

```
<HTML>
<Head><Title>Error: No such page</Title></Head>

<Body BGCOLOR="#FFFFFF">
    <P>Sorry, but the page <i><% $r->filename() %></i> does not exist.</P>
</Body>

</HTML>
```

dhandler 还可用于提供顶层功能，而无需为组件命名，这类似于当用户请求与目录名称匹配的 URL 时通常显示 index.html。仅包含 dhandler 的目录实际上将该 URL 的控制权交给了 dhandler。

## 18.4 会话管理

我们可以修改 `handler.pl`，使其使用 `Apache::Session`（参见第 17.5.4 节）创建一个全局 `%session` 哈希，其值可在站点上的每个组件中使用。一旦 `%session` 就位，我们就可以快速轻松地创建依赖会话信息的应用程序，例如购物车和股票投资组合。

以下是修改后的 `handler.pl` 版本，它导入了 `Apache::Session` 并定义了 `%session`。注意我们如何使用 `eval` 来检查用户的会话 ID 是否存在；如果不存在，则创建一个：

```
package HTML::Mason;
use HTML::Mason;
use HTML::Mason::ApacheHandler;

use strict;
use vars qw(%session);

# use Apache::DBI;

# Import some modules for use in components
{
    package HTML::Mason::Commands;

    use vars qw(%session);
    use Apache::Cookie;
    use Apache::Session::File;
}

# Create the parser
my $parser = new HTML::Mason::Parser;

# Create the interpreter, specifying the component root and data
# directory
my $interp = new HTML::Mason::Interp
        (parser=>$parser,
         comp_root=>'/usr/local/apache/mason/',
         data_dir=>'/usr/local/apache/masondata/');

# Create the ApacheHandler object
my $ah = new HTML::Mason::ApacheHandler (interp=>$interp);

# Make sure that things are done as nobody, and not root!
chown ( [getpwnam('nobody')]->[2], [getgrnam('nobody')]->[2],
        $interp->files_written );

# --------------------------------------------------------------
# Create our content handler.
```

```
sub handler
{
    # Get the Apache request object
    my $r = shift;

    my $cookies = fetch Apache::Cookie;

    # Does this user have a session?  If so, then define %session
    eval {
        tie %HTML::Mason::Commands::session, 'Apache::Session::File',
            ( $cookies->{'AF_SID'} ? $cookies->{'AF_SID'}->value() : undef );
    };

    # If the user has an invalid session, then remove it.
    if ( $@ ) {
        if ( $@ =~ m#^Object does not exist in the data store# ) {
            tie %HTML::Mason::Commands::session, 'Apache::Session::File', undef;
            undef $cookies->{'AF_SID'};
        }
    }

    # If the user lacks a session cookie, then create a new session.
    if ( !$cookies->{'AF_SID'} ) {
        my $cookie = new
            Apache::Cookie($r, -name=> 'AF_SID',
                           -value=>
                           $HTML::Mason::Commands::session{_session_id},
                           -path => '/');
        $cookie->bake;
    }

    # Handle the request
    my $status = $ah->handle_request($r);

    # Now that we have handled the request, we can untie %session
    untie %HTML::Mason::Commands::session;

    return $status;
}

1;
```

按上述方式定义后，`%session` 在所有 Mason 组件中都可用。例如，以下组件期望接收三个 HTML 表单元素（name、address 和 email），并将它们存储到 `%session` 中：

```
<html>
<head><title>Stored!</title></head>

<body>
<h1>Stored!</h1>
```

 会话信息已经保存。
</body>
</html>

```
<%init>
# Store the inputs in %session
$session{name} = $name;
$session{address} = $address;
$session{email} = $email;
</%init>
```

```
<%args>
$name => ''
$address => ''
$email => ''
</%args>
```

### 18.4.1 使用 %session 进行注册

尽管将所有持久存储的用户信息都放在 %session 中很诱人，但我们最好将这些信息存储在关系数据库中。这样可以确保用户删除 cookie 文件或换用其他计算机时，无需担心删除个人信息。

我们现在来看一个简单的基于 Mason 的用户注册系统，它采用与 16.3.1 节类似的方式解决这个问题：实际的用户信息将存储在具有数字主键的关系数据库表中。用户的 %session 哈希将包含用户的主键（user_id），然后我们可以用它来获取有关该用户的信息。

### 18.4.2 注册组件

我们的首要任务是创建一个在数据库表中注册新用户的组件。该组件期望接收四个参数（username、password、password_hint 和 email_address）。注意我们是如何将这些参数的默认值都定义为 undef 的；这样我们就可以在缺少一个或多个参数时捕获错误。我们通过使用 database-connect.comp 来赋值 $dbh，如 18.1.8 节所示：

```
% # 检查所有必需的参数是否都已收到。
% unless ($username and $password and $password_hint and $email_address)
% {
<head><title>缺少信息</title></head>
<body>
<h1>缺少信息</h1>

<p>抱歉，您的注册信息无法保存，因为缺少以下内容：</p>

<ul>
% unless ($username) {
<li> 用户名
% }

% unless ($password) {
<li> 密码
% }

% unless ($password_hint) {
<li> 密码提示
% }

% unless ($email_address) {
<li> 电子邮件地址
% }
</ul>

<p>请<a href="register-form.html">返回</a>并填写缺少的信息。</p>

</body>

% # -----------------------------------------------------------------
% # 如果输入有效，则将此用户添加到数据库
% # -----------------------------------------------------------------
% } else {
```

```
<%perl>
# 开始一个事务，以 $dbh->commit() 或 $dbh->rollback() 结束
$dbh->begin_work();

# 看看这个用户名是否已被占用
$sql = "SELECT ";
$sql .= "FROM ";
$sql .= "WHERE username = ?";
```

```
$sth = $dbh->prepare($sql);
$result = $sth->execute($username);

my ($user_name_taken) = $sth->fetchrow_array;
$sth->finish;
</%perl>
```

```
% if ($user_name_taken) {
```

```
<Head><Title>用户名已被占用</Title></Head>
<Body>
<H1>用户名已被占用</H1>

<P>抱歉，用户名<b><% $username %></b>已被其他人占用。请尝试使用不同的用户名<a href="register-form.html">注册</a>。</P>
```

```
# 回滚此事务
% $dbh->rollback();
```

```
% } else {
```

```
<%perl>
# 由于此用户名是唯一的，我们可以
# 将此用户的信息存储在数据库中

 $sql = "INSERT INTO Users ";
$sql .= " (username, password, password_hint, email)";
$sql .= " VALUES ";
$sql .= " (?, ?, ?, ?)";

$sth = $dbh->prepare($sql);
$result = $sth->execute($username, $password, $password_hint, $email_address);
$sth->finish;
</%perl>
```

```
% # -----------------------------------------------------------
% # 指示 INSERT 是否成功
% # -----------------------------------------------------------
```

```
% if ($result) {
% my $new_row_oid = $insert_sth->{pg_oid_status};
% $session{user_id} = $user_id;

<Head><Title>注册已插入</Title></Head>
<Body>
<H1>注册已插入</H1>
```

<P>您的注册已成功。</P>

<P>欢迎，<b>% $username %</b>！</P>

```
% $dbh->commit();
% } else {
```

```
<Head><Title>注册出错</Title></Head>
<body>
<h1>注册出错</h1>
<P>抱歉，您的注册未成功。</P>
```

```
% $dbh->rollback();

% } # 检查 $result

% } # 检查 $user_name_taken

% } # 结束顶层 if/else
```

```
<%once
my ($dbh, $sql, $sth, $result, $user_id);
</%once>
```

```
<%init>
$dbh = $m->comp("database-connect.comp");
</%init>
```

```
<%args>
$username => undef
$password => undef
$password_hint => undef
$email_address => undef
</%args>
```

### 18.4.3 登录

用户注册后，我们需要让他们登录。以下组件将 `username` 和 `password` 参数与数据库进行比较。如果匹配，我们将用户的 ID 放入 `%session` 中，在整个会话期间它都将可用。

```
<Head>

% if ($user_id) {
<Title>您已登录。</Title></Head>
```

```
<Body>
<H1>您已登录。</H1>

<P>欢迎回来，<b><% $user_info->{username} %></b>！</P>
% } else {

<Title>登录无效。</Title></Head>

<Body>
<H1>登录无效。</H1>

<P>您的密码错误，或者该用户不存在。</P>

% }

<%once>
my ($dbh, $sql, $sth, $result, $user_id, $user_info);
</%once>

<%init>
$dbh = $m->comp("database-connect.comp");

 $sql = "SELECT user_id ";
$sql .= "FROM Users ";
$sql .= "WHERE username = ? ";
eamil_address => $email_address);
/sql .= "AND password = ? ";

$sth = $dbh->prepare($sql);
$result = $sth->execute($username, $password);

# 获取用户 ID
($user_id) = $sth->fetchrow_array;

# 设置此会话的用户 ID
$session{user_id} = $user_id;

# 现在获取有关该用户的信息
$user_info = $m->comp("get-user-info.comp", user_id => $user_id);
</%init>

<%args>
$username
$password
</%args>
```

### 18.4.4 注销

为用户提供登录机会的网站也应该提供注销功能。我们可以很容易地做到这一点，只需从 %session 中删除 user_id 键：

```
<Head><Title>您已注销。</Title></Head>

<Body>
<H1>您已注销。</H1>

<P>就这样——您不再处于登录状态了！</P>

<%init>
delete $session{user_id};
</%init>
```

## 18.5 结论

在本章中，我们看到了在我们的 Apache 服务器中嵌入完整版本的 Perl 是多么有用。特别是，我们看到了：

- 如何安装和配置 Mason，
- 如何编写返回 HTML 和值的组件，
- 组件参数，
- 将 Perl 插入 Mason 模板的不同方式，
- 特殊的 autohandler 和 dhandler 组件，
- 从 Mason 内部连接数据库，以及
- 管理用户信息和会话。

# 参考文献和推荐阅读

## 本章主题

- 书籍
- 期刊
- 网站

---

# 附录

计算机行业发展迅速，Perl 也在随之成长。自从我开始用 Perl 编程以来，描述它及相关技术的书籍数量呈跳跃式增长。

本参考文献列出了一些我建议您在开始 Perl 及相关技术编程时查阅的资源。

## A.1 Perl 书籍

在这个万维网时代，推荐一本或多本关于 Perl 的印刷书籍可能看起来有些奇怪。但市场上有很多优秀的 Perl 书籍，每本都有不同的侧重点。

### A.1.1 *Programming Perl*，第 3 版

这是 Perl 的权威指南，由 Perl 的发明者 **Larry Wall** 以及一些最著名的程序员和倡导者撰写：**Tom Christiansen**、**Jon Orwant** 和 **Randal L. Schwartz**。*Programming Perl* 基于 Perl 发行版附带的免费文档，是 Perl 语言的完整参考，包括所有函数、面向对象编程结构以及许多命令行选项。（O'Reilly and Associates，ISBN 1596-00027-8）

### A.1.2 *Advanced Perl Programming*

*Advanced Perl Programming* 由 **Sriram Srinivasan** 撰写，描述了 Perl 的底层实现，并详细讨论了复杂问题。例如，它讨论了类型团（typeglobs）、使用 XS 将 Perl 程序与 C 和 C++ 连接的方式、面向对象编程、扩展 Perl 以及使用 Tk 创建用户界面。缺乏经验的 Perl 程序员可能会对此感到困惑。（O'Reilly and Associates，ISBN 1-56592-220-4）

### A.1.3 *Effective Perl Programming*

*Effective Perl Programming* 由 **Joseph N. Hall** 撰写，侧重于提高程序员对 Perl 的理解。该书包含许多关于重要主题的短课程，涉及面向对象编程、导出函数、编写新模块以及经常混淆的运算符和变量。所有人都会从这本书中获益匪浅。（Addison-Wesley，ISBN 0-201-41975-0）

### A.1.4 *The Perl Cookbook*

这本书由 **Tom Christiansen** 和 **Nathan Torkington** 撰写，使用程序和程序片段展示了 Perl 的几乎每个主要方面。如果您正在寻找大量示例代码来帮助您理解一些新概念，这本书是一个不错的选择。（O'Reilly and Associates，ISBN 1-56592-243-3）

### A.1.5 *Perl: The Programmer's Companion*

这本书由 **Nigel Chapman** 撰写，与 *Effective Perl Programming* 类似，深入探讨了 Perl 编程的基础知识。它讨论了许多初学者和中级程序员常犯的错误。（John Wiley & Sons，ISBN 0-47197-563-X）

### A.1.6 *Mastering Regular Expressions*

这本书由 **Jeffrey E. F. Friedl** 撰写，详细深入研究了正则表达式，包括 Perl 的模式。论述非常详尽，可能包含了一般程序员永远不需要了解的内容。（O'Reilly and Associates，ISBN 1-56592-257-3）



 OCR后处理：

## A.2 期刊

### A.2.1 The Perl Journal

《The Perl Journal》是一本独立杂志，每季度出版一次，现已转为CMP出版的《SysAdmin》杂志的季度增刊。TPJ的文章讨论Perl技术、模块、最新进展以及跨平台问题。所有严肃的Perl程序员都应定期阅读TPJ。过刊可在线获取，网址为http://www.tpj.com/。

### A.2.2 Linux Journal

大量的Perl开发工作正在Linux上进行，因此紧跟Perl世界往往意味着紧跟Linux。每月至少有一篇文章包含Perl代码和更新，通常包括我关于Web/数据库应用的专栏。有关《Linux Journal》的信息以及过刊全文可在http://www.linuxjournal.com/获取。

## A.3 万维网

### A.3.1 Philip and Alex's Guide to Web Publishing

Philip Greenspun关于Web/数据库应用的经典著作是任何从事网站工作人员的必读之书。该书信息丰富且风趣幽默，提供了许多关于软件开发的优秀建议。你也可以在http://www.arsdigita.com/books/panda/在线阅读。（Morgan Kaufmann Publishers，ISBN 1-55860-534-7）

### A.3.2 Writing Apache Modules with Perl and C

这本书由Lincoln Stein和Doug MacEachern撰写，对于任何编写Perl处理程序或使用mod_perl的人来说都是不可或缺的。书中充满了示例和参考文档。（O'Reilly，ISBN 1-56592-567-X）

### A.3.3 Apache: The Definitive Guide, 2nd edition

本书是对Apache Web服务器的全面介绍，包括其所有运行时指令。作者Ben Laurie和Peter Laurie描述了该服务器的架构。随后提供了关于如何根据需求编译、安装和配置它的完整说明。（O'Reilly and Associates，ISBN 1-56592-529-9）

## A.4 数据库

### A.4.1 *LAN Times Guide to SQL*

在本书中，James R. Groff和Paul N. Weinberg以足够广泛的方式描述了关系数据库的理论和实践，使其适用于大多数数据库服务器，而不偏袒某一特定品牌。大量的图表和示例使学习变得轻松。各级数据库程序员都可以从本书中受益。（McGraw-Hill，ISBN 0-07-882026-X）

### A.4.2 *SQL for Web Nerds*

Philip Greenspun——我之前推荐过他那本关于数据库和Web的著作——编写了一本在线书籍，介绍SQL和关系数据库。如果你想学习SQL，特别是如果你计划使用Oracle，强烈建议阅读Greenspun的在线书籍。你可以在http://www.arsdigita.com/books/sql/阅读。

### A.4.3 *SQL for Smarties*

Joe Celko的书回顾了大量程序员可能不熟悉的SQL函数，以及一些使用技巧和方法。他描述了如何在许多实际编程任务中使用SQL。如果你想拓展SQL知识，没有其他印刷参考资料能与之媲美。（Morgan Kaufmann，ISBN 1-55860-323-9）

## A.5 有用的网站

### A.5.1 http://www.perl.com

出版商O'Reilly and Associates运营着这个网站，提供关于Perl语言的频繁更新和文章。

### A.5.2 http://www.perldoc.com

该网站是所有Perl文档的在线集合，包括大多数模块的文档。

### A.5.3 http://www.apache.org

这是Apache软件基金会的主页，该基金会赞助Apache HTTP服务器的开发。所有Apache源代码、邮件列表和文档都可以从这个URL获取。

### A.5.4 http://perl.apache.org

这是第17章介绍的mod_perl的主页。

### A.5.5 http://dbi.symbolstone.org/

DBI主页包含指向许多关系数据库产品的DBD的链接，以及与DBI相关的文档和提示。

### A.5.6 http://www.postgresql.org

PostgreSQL主页，提供可下载的源代码和二进制文件、文档、邮件列表和存档链接，以及供你自己使用的代码示例。

# INDEX

- **!**
  - 逻辑"非"运算符，69
- **!=**
  - 数字不等测试，72
- **"**
  - qq的替代形式，26
  - 双引号字符串，25
  - 错误消息中，380
- **""**
  - 与<>，248
  - 空字符串，29
- **<**
  - 与HTML，312
  - 从文件读取，89
  - HTML标签中，312
  - 数字"小于"测试，72
  - SQL"小于"测试，328
- **<=>**
  - 与性能测试，393
  - 数字比较，85
- **<% %>**
  - Mason中的Perl代码，508
- **<& &>**，510
- **<<**
  - here文档中，62
- **<>**
  - 与IO::File，256
  - 列表上下文中，246
  - 遍历文件，89, 246
  - 空文件句柄，251
  - 从套接字读取，296
  - 读取用户输入，67
  - 将文件内容读入数组，90
  - SQL不等测试，328
- **>**
  - 与HTML，312
  - 写入文件，89
  - HTML标签中，312
  - 数字"大于"测试，72
  - SQL"大于"测试，328
- **>=**
  - 数字"大于或等于"测试，72
- **>&**
  - 复制文件句柄，252
- **>>**
  - 追加到文件，89
- **|**
  - Getopt::Long中，186
  - 正则表达式中的逻辑"或"，149
  - 与其他程序管道连接，91
  - 从其他程序读取数据，91
- **||**
  - 与运算符优先级，310
- **||, 75**
  - 与默认参数，210
  - 逻辑"或"，74
- **'**
  - q的替代形式，26
  - m//的分隔符，146
  - 单引号运算符，26
- **()**
  - 改变运算顺序，29
  - 参数列表中省略，62
  - 正则表达式中分组，156
  - foreach中定义列表，78
  - 检索匹配，154
  - 子程序调用，114
- *****
  - 乘法，29
  - glob中，258
  - pack模板中，96
  - 正则表达式中表示零次或多次，148
  - 字符类中非特殊字符，151
- ******（两个***）
  - 幂运算，29
- **+**
  - 加法，29
  - 正则表达式中匹配一次或多次，148
  - 字符类中非特殊字符，151
- **+<**
  - 以读写方式打开文件，249
  - 读写文件访问，249
- **+>**
  - 破坏性读写，249
- **++**
  - 自增，32
- **-**
  - 减法，29
  - 字符类中，151
  - glob中，258
  - 字符类中表示范围，151
  - 调试器中列出前一行，386
  - 缺乏权限的符号，261
  - 一元文件测试，265
  - 一元负号，30
- **->**
  - 数组引用中，50
  - 哈希引用中，51
- **--**
  - 自减，32
- **.**
  - 与SELECT，332
  - 与单行模式，162
  - 当前目录，180
  - 调试器中列出当前行，386
  - 模式匹配任意字符，147
  - 字符类中非特殊字符，151
  - 字符串连接运算符，24
  - 从文件名中去除，427
- **..., 35**
- **/**
  - m//的分隔符，144
  - s///的分隔符，158
  - 除法，29
  - 从文件名中去除，427
- **:**
  - 导出标签，183
  - URL中，309
- **::**
  - 与目录，178
  - 与包名，172
  - 包分隔符，172
- **;**
  - here文档中，62
  - 语句结束，20
- **=, 23**
  - 赋值运算符，20
  - 与数学运算符组合赋值，29
  - SQL等值测试，328
  - 数字"小于或等于"测试，72
  - POD命令前缀，189
- **=>**
  - 创建哈希时，44
- **==**
  - 数字相等测试，72
- **="**, 145
- **?**
  - glob中，258
  - 使模式中字符可选，187
  - DBI中的占位符，339
- **?**
  - HTTP请求中，400
  - URL中，401
- **?:**
  - 模式中的非捕获括号，157
  - 三元运算符，70
- **?#**
  - 模式中的注释，164
- **@**
  - 与包，172
- **@ISA**
  - 与导出，182
- **@_**
  - 与shift，127
  - 传递子程序参数，127
- **[]**
  - 与Text::Template，440
  - 创建数组引用，50
  - glob中，258
  - 从数组中检索，37
- **#**
  - 注释字符，21
  - 模式中，163
- **#!**
  - hash-bang字符，18
- **$**
  - 与多行模式，162
  - 与包，172
  - 正则表达式中匹配行尾，150
  - 多行模式，162
  - 从数组中检索，37
- **$!, 380**
  - 用eval捕获错误，108
  - 与open，88
- **$<**
  - 真实uid，259
- **$>**
  - 有效uid，259



# 536 索引

$
自动刷新，94
在 CGI 程序中的使用，407

$'
匹配后的文本，155

$(
真实 gid，259

$)
有效 gid，259

$+
最终捕获的文本，155

$.
迭代的行号，213

$/
记录分隔符，246
设置行尾字符，67

$0, 416

$?
与 exit，107
外部程序的退出状态，103

$@
与 Net::FTP，303
在 eval 期间，108

$#, 36
最大数组索引，36

$$
进程 ID，93

$&
匹配文本的内容，155

$_
与 m//，144
与 split，39
默认标量，63
foreach 中的默认值，78

$'
匹配前的文本，155

%
与包，172
作为哈希前缀，43
为 printf 和 sprintf 格式化字符串，63
Mason 中的 Perl 行，507
取模运算符，29
SQL 正则表达式元字符，330

%EXPORT_TAGS, 182

&
与 HTML 实体，312
子程序引用，130
调用子程序时，114

&
在 HTTP 请求中，400

&&, 75
逻辑"与"，74

~, 330
在 globbing 中，258

^
在正则表达式中匹配行首，150
多行模式，162

$^V
Perl 版本，376

-
作为特殊文件句柄，269
用于分隔数字，23
SQL 正则表达式元字符，330

{}
定义块，21
定义哈希引用，51
在 globbing 中，258
从哈希引用中检索，51
与 grep，84
与 map，82

通用等价物，102
用于运行外部程序，100

0
- 和空字符串，29
- 作为 FALSE，68
- 作为初始数组索引，36
- 子程序的返回值，122

$0
- 和 __FILE__，381

$0
- 和 -e，93
- 程序名，92

1
- 模块的最后一行，178

200
- HTTP 响应，401

302
- HTTP 响应，412

\A
- 字符串的开头，162

-A
- 文件的最后访问时间，268

a
- 追加到文件的选项，256

abs, 30

抽象，219
- 与对象，206

访问数组元素，37

访问多维数组，53

ActivePerl, 12

加法，29

地址簿，数据库示例，321

*Advanced Perl Programming*，528

广告推荐，414

建议性文件锁，270

聚合函数，328

文件别名，277

**alphabetize-foo.pl**，250

字母数字字符，使用 \w 匹配，152

模式中的交替，149

歧义，词法-全局，173

AND
- SQL 布尔运算符，326
- and，75
- and，逻辑，74
- 尖括号，89
- 匿名管道，284
- 匿名子程序，132

**anonymous-pipe.pl**，286

Apache，400, 405
- 编译，483
- 使用 Perl 配置，482
- DSO，483
- 处理程序，482
- 面向对象的接口，482

*Apache: The Definitive Guide*，529

Apache::Cookie, 495
Apache::CookieStuff, 495
Apache::DBI, 498
Apache::exit, 486
Apache::File, 488
ApacheHandler, Mason, 506
Apache::IgnoreCaps, 490
Apache::Registry, 493
Apache::RememberMe, 499
Apache::Request, 493
Apache::Session, 498

Apache::StatINC, 485

- 追加到文件，89
- <%args>
    - Mason 组件，511
- 参数
    - 传递给 Mason components，511
- 参数，命令行，92
- 参数，子程序，127
- @ARGV, 251
    - 命令行参数，92
- $ARGV, 251
- argv-as-alias.pl, 251
- 数组
    - 子集，37
- 数组上下文，119
- 数组，33
    - 访问多维数组，53
    - 添加和删除任意元素，42
    - 和 length，65
    - 作为实例变量，198
    - 转换为标量，39
    - 创建，34
    - 从标量创建，38
    - 使用数组引用创建昵称，53
    - 创建引用，52
    - 定义，22
    - 在调试器中显示，388
    - 空数组，36
    - 扩展，36
    - 求大小，36
    - 扁平化，38, 116
    - 使用 isa 识别，205
    - 索引，36
    - 多维数组，53
        - 数组的数组，53
    - 将文件内容读入，90
    - 引用，50
    - 从中检索，37
- 反转，97
- 反转元素，37
- 大小，36
- 切片，37
- 存储哈希引用，54
    - 交换元素，37
    - 取消定义，43
- 人工主键，323
- Artistic License，6
- ASCII 比较，73
- 分配 suid 和 sgid，264
- 赋值，20, 23
    - 和文件句柄，255
    - 与比较（= vs. ==），72
- 关联数组，43
- At the Forge，xvi
- 属性，DBI，335
- 属性，HTML，402
- 属性，HTML 标签，312
- 属性，Mason，516
- AUC-TeX，xvi
- AutoCommit，337
- 自动刷新输出缓冲区，94
- autohandler，515
- 自动递增
    - 和文本字符串，32
- 自动递增和自动递减，32
- awk，xiii
- \B
    - 非单词边界，154
- \b
    - 边界元字符，154

- **-B**
  - 二进制文件的一元测试，268
- **-b**
  - 块设备的一元测试，267
- **B**
  - Perl 编译器手册，xv
  - POD 命令，191
- **b**
  - 在调试器中设置断点，386
- 反向引用，156, 159
- 反引号，100, 102–103
- 备份，使用 -i，168
- 向后兼容性，6
- 横幅，Web 广告，414
- 裸词，376
- Barr, Graham，294, 302
- 十六进制，28
- 八进制，27
- **basename**，99
- **bash**
  - 和引号，18
- **BEGIN**，133
  - 创建私有变量，135
- Bekman, Stas，483
- **Benchmark**，393
- **better-bookshelf.pl**，212
- **better-send-file.pl**，308
- 双向通信，288, 294
- **/bin/date**，102, 106
- 二进制数字，96
- 二进制文件，测试，268
- 二进制，下载，8
- 空行，248
- **bless**，200
- 块设备，测试，267
- 阻塞，271

- **块**
  - 和词法作用域，58
  - 定义，21
  - 在循环中，76
  - 命名，80
  - if 语句必需，68
  - 返回值，116
- Bonds, Steve，436
- **Book**，207
- **bookshelf.pl**，IRMWARE
- **布尔运算符**
  - 和 SQL，326
- 布尔运算符，74
- 匹配中的边界，154
- Boutell, Thomas，434
- **断点**，386
- 断点，389
- 桶，哈希，47
- 缓冲输出，257
- 缓冲区，自动刷新，94
- 缓冲区，循环，239
- 错误，修复 Perl 中的，7
- 内置变量，92
- Bunce, Tim，334

- **C**
  - 和 **@ARGV**，93
  - 嵌入 Perl，xv
  - for 循环，81
  - gcc，12
  - 将 Perl 程序链接到库，xv
  - 使用 XS 链接到库，xv
  - 指针，49
  - **printf**，63
  - 发生错误时的子程序返回值，122

-C
  文件的 inode 时间，268

-c
  字符设备的一元测试，267

/c
  用于 tr///，167

C
  POD 命令，191

C shell，258

stat 结果的缓存，269

计算，使用标量，22

can，205

大小写
  和 mod_perl，490
  和包名，178
  SQL 中的约定，322

Carp，410

大小写，73
  和 SQL，322
  和子程序名，114

大小写，匹配中的敏感性，161

类型转换，55

cat，185

Celko, Joe，530

手机，136

认证，7

CGI，xiv, 399, 404
  和 STDIN，405
  和 %ENV，405
  和 STDERR，405
  和 STDOUT，405
  API 描述，405
  与 mod_perl 的比较，482
  在 Apache::Registry 中的模拟，493
  从中重定向，414
  个人偏好注册，466

CGI，406
  :standard 标签组，422

CGI::Carp, 410

更改默认包，175

更改目录，273

Chapman, Nigel，528

CHAR
  示例，466

字符类，150
  -，151
  ^，151
  预定义的，152

图表，使用 PNGgraph 创建，436

chdir，273

CHECK，352

复选框，404

子进程，104

chmod，262

chomp，67
  当 $/ 被重新定义时，247

choose-graph.pl，437

chop，67

ChopBlanks，336

chown，259

Christiansen, Tom，527, 528

按时间顺序，按顺序检索行，450

圆，随机大小和颜色，434

循环缓冲区，239

CircularBuffer，239

CLEAR
  绑定哈希，228

客户端，294

克隆当前进程，104

close，89

CMP，505

cmp，85
    和基准测试，393

代码引用，130

收集器，垃圾，4

颜色
    网页，466

颜色，RGB，434

列，数据库，320

命令行替换，168

命令行开关，92

命令，调试器，386

注释，21
    在模式中，163

模式中的注释，164

commit，337

通信，进程间，284

.comp
    Mason 组件的约定，510

compare-files.pl，184

在 SQL 中比较日期，328

比较文件，184

比较字符串，73

数值比较，85

ASCII 值的比较，73

编译，xv

搜索字符串的编译，163

编译，编译期间执行子程序，133

编译器，19

编译器
    C，12

编译 Apache，483

编译 Perl，9

tr/// 中的补码选项，167

文本字符串的补全，359

复杂数据结构，53, 119

组件根目录，507

组件根目录，Mason 目录，506

组件
    调用，510

组件，Mason，505

综合 Perl 归档网络，7

连接运算符，24

条件执行，67

SQL 查询中的条件，328

Config，378

配置信息，详细的，377

Configure，8

configure.gnu，9

连接到数据库，335

常量，226
    和引用，50

构造函数，198, 231

顾问，寻找 Perl 顾问，7

容器类，216

Content-type，407, 425
    和 mod_perl，486
    HTTP 头，401

上下文，119, 228
    和 <>，246

当前行的上下文，调试器中的列表，386

CONTROL-A
    在调试器中，387

CONTROL-B
    在调试器中，387

CONTROL-C，137

CONTROL-E
    在调试器中，387

# 索引

CONTROL-F
  在调试器中，387
CONTROL-J
  与 <>，247
CONTROL-M, 248
CONTROL-N
  在调试器中，387
CONTROL-P
  在调试器中，387
转换，自动，23
Cookie, 495
cookie, 429
Cookie 头，429
cookie-input.pl, 431
cookie
  与数据库，465
  与 mod_perl，495
  与个性化，433, 465
  与可扩展性，434
cookies, HTTP，xiv, 428
cookies，丢失的，472
cos, 31
Perl 的成本，6
COUNT, 328
CPAN, 7
  查找镜像，12
  安装模块，13
  使用 CPAN.pm 安装模块，13
  测试模块，13
  从 CPAN 解包模块，12
CPAN.pm, 14
cperl.el, 11
CREATE INDEX, 333
CREATE TABLE, 321
create-distribution.pl, 303
create-graph.pl, 436
创建目录，272
创建新进程，104
csh, 258
  与引用，18
当前行，在调试器中显示，386
当前程序名，92
模式中的自定义范围，149
自定义排序例程，85
=cut
  POD 命令，190
\D
  匹配除十进制数字外的任何内容，153
-d
  与 Devel::DProf，394
  内置调试器，384
  目录的一元测试，267
/d
  用于 tr///，167
DATA, 252
数据继承，204
数据类型，22, 23
数据库
  聚合函数，328
  笛卡尔积，332
  连接到，335
  DBI，334
  调试，368
  定义，320
DELETE, 333
断开连接，335
  外键，331
  句柄，334
  索引，333, 351
  连接，331, 349
  规范化，347
  NUMERIC 类型，331
  主键，323
  关系型，320
  序列，324
  事务，337
  UPDATE, 332
  database-connect.comp, 514, 520
  数据库
    与 Mason，520
    与 mod_perl，497
    调试，368
    NUMERIC, 331
    参照完整性，352
    跟踪，368
    事务，356
Data::Dumper, 186, 234, 422
data-filehandle.pl, 252
数据报，293
__DATA__, 252
DATE, 346
日期
  在 SQL 中比较，328
日期，在 HTML 中处理，466
日期，PostgreSQL 处理，470
DBD, 334
$dbh, 334
  在 Mason 组件中，509
$dbh->do(), 355
$dbh->trace(), 368
DBI, xiv, 334
  与 Apache，498
dbi-insert.pl, 338
dbi-select.pl, 340
DBM, 220, 422
调试器, xiv, 384
  命令，386
debugger-demo.pl, 385
调试，368
十进制数字，使用 \d 匹配，153
十进制值
  使用 sprintf，64
十进制，将数字截断为固定位数，64
DECLINED, 486
DEFAULT, 138
默认参数，210
默认包，更改，175
deg2rad, 184
DELETE, 333
  关联哈希，228
delete, 47, 228
在 tr/// 中删除额外字符，167
删除文件，277
分隔符，146
  使用 m//，144
demo-dumper.pl, 186
demo-fork-filehandles.pl, 253
demo-hardwired-book.pl, 210
demonstrate-identifiers.pl, 381
demo-warn.pl, 138
解引用，49
设计师，合作，440
DESTROY
  可选方法，201
  关联哈希，228
  关联标量，221
析构器，201
Devel::DProf, 394
dhandler, 517
诊断，410
die, 88, 138
  与 DBI，338
  与 exec，103
diff，Perl 实现，184
Digest::MD5, 422
`<Directory>`，484
目录句柄，273
目录，测试，267
目录句柄，273
dirname, 99
`DIR_UNLINK`，276
断开数据库连接，335
可整除，29
除法，29
文档，编写，189
文档，此处文档，62
域，套接字，294
Dominus, Mark-Jason, 59, 440
`download.pl`，427
下载 Perl，8
驱动程序，数据库 (DBD)，334
`DROP TABLE`，333
Dump, 411
转储数据，读取，188
复制文件句柄，252
动态 Web 内容，399
e, 29
`\E`
  模式中引用的结束，150
  停止大小写或引用修改，73
`-e`
  命令行开关，用于评估小程序，18
  测试文件是否存在，265, 266
  `$0` 的值，93
  与 `s///`，168
`/e`
  评估替换字符串，163
each, 228
编辑器，注册配置文件，474
`edit-profile.pl`，474
有效 gid，259
Effective Perl Programming, 328
有效 uid，259
else, 67
elsif, 68
电子邮件
  从 CGI 程序发送，408
  使用 `Mail::Sendmail` 发送，307
  使用 SMTP 发送，305
在 C 程序中嵌入 Perl，xv
空文件，266
空语句，20
空字符串，29
  作为 `FALSE`，68
空替换文本，159
END, 133
实体，312
实体，HTML，402
`%ENV`
  与 CGI，405
环境变量，94
纪元，65
eq, 73
错误消息，编写，88, 380
错误，检查 HTTP，311
转义，25
eval, 188
  与 DBI，338
  与 `tr///`，166
  测试符号链接，278
评估替换字符串，163
可整除，29
异常，109
文件的排他锁，270
exec, 102
可执行文件测试，265
执行阶段，19
EXISTS
  关联哈希，227
exists, 227
exit, 107
  与 mod_perl，486
  从调试器，386
退出状态，107
外部程序的退出状态，103
exp, 29
指数运算，29
  与一元减号，30
@EXPORT, 182
Exporter, 181
导出
  覆盖默认值，182
  标签组，183
导出标识符，181
@EXPORT_OK, 182, 183
%EXPORT_TAGS, 183
EXTEND, 239
调试器中的扩展打印，386
外部程序，退出状态，103
外部程序，检索输出，100
外部程序，运行，102
FALSE, 68
  与 <>，246
  与 NULL，322
  m// 的返回值，144
  子例程的返回值，122
  由 <> 返回，90
  使用 wantarray，120
FAQ, 11
fatalsToBrowser, 410
Fcntl, 235, 270
FETCH
  关联数组，239
  关联哈希，227
  关联标量，221
fetch, 495
fetchrow_array, 341
fetchrow_arrayref, 341
fetchrow_hashref, 341
FETCHSIZE
  关联数组，239
FIFO
  与命名管道，292
  使用数组创建，39
`<File>`，484
__FILE__, 381
文件比较，184
文件传输，302
File::Compare, 184
文件句柄，87
  与管道，284
  与目录句柄，273
  与 print，63
  与一元测试运算符，265
  内置，63
  DATA, 252
  复制，252
  空文件句柄，251
`-f`
  用于函数文档的 perldoc 选项，10
  普通文件的一元测试，267
文件名，当前，381
文件
  <>，246
  访问时间，268
  追加到，89
  分配 suid/sgid，264
  阻塞建议锁，271
  更改所有权，259
  关闭，89
  创建日期，268
  删除，277
  可执行测试，265
  指示位置，250
  链接，277
  锁定，270
  修改时间，268
  修改权限，262
  以只读方式打开，234
  以读写方式打开，234
  以只写方式打开，234
  所有权，259
  权限，261
  随机访问，248
  可读测试，265
  将内容读入数组，90
  读取，87, 89
  重命名，276
  将 URL 保存到，311
  定位，248
  大小，266
  一次性读入，248
  排序行，91
  stat，269
  粘着位，264
  符号权限，261
  定位，250
  截断，250
  umask，263
  一元运算符，265
  操作，87
  可写测试，265
  写入，89
fill-in-blank.pl, 158
filter-bad-chars.pl, 382
过滤输入以进行污染处理，382
finger, 297
finger.pl, 297
finger-via-telnet.pl, 304
第一个程序，17
FIRSTKEY
  关联哈希，228
固定长度字段，95
标志，命令行，185
flattening-arrays, 38
浮点数数学，28
浮点值
  使用 sprintf，64
flock, 270
  示例，414
刷新缓冲输出，93
flushing-buffers.pl, 257
for, 81
FORBIDDEN, 486
foreach, 36, 76, 233
外键，331
fork, 104, 139
  与文件句柄，253
  与管道，284
使用 printf 进行格式化输出，63
格式化字符串，64
为 printf 格式化字符串，64
代码片段，模板中的 Perl 代码，440
自由软件，xvi, 6
Friedl, Jeffrey E. F., 528
FTP, 302
  与模块，12



 ## 548 索引

- ftp.cpan.org, 12
- 函数
  - 使用 perldoc 获取文档, 10
  - SQL, 327
- 看起来滑稽的符号, 22
- -g
  - 对 sgid 的一元测试, 267
- /g, 160
- 垃圾回收器, 4
- 垃圾回收, 201
- gcc, 12
- GCOS 字段, 260
- GD, 434
  - 在其中指定颜色, 434
- GD::Image, 434
- ge, 73
- 广义引号, 26
- GET, 400, 474
  - HTTP 请求, 314
- getgrgid, 261
- getgrnam, 261
- GetOptions, 185
- Getopt::Long, 185
- getppid, 104
- getprint, 310
- getpwnam, 260
- getpwuid, 261
- getstore, 311
- 获取器, 207
- gid
  - 有效的, 259
  - 真实的, 259
- 全局替换, 160
- 全局变量
  - 和 mod_perl, 486
  - 和模板, 442
  - 在子程序中修改, 124
- globals-and-lexicals.pl, 173
- 通配
  - *, 258
  - ~, 258
  - ?, 258
  - ~, 258
  - [], 258
  - {}, 258
- glob, 258
- GNU Emacs
  - cperl.el, 11
- GNU Emacs, xvi
  - 常见问题解答, xvi
  - gud, 389
- GNU 通用公共许可证, 6
- 编写良好的注释, 21
- 图形用户界面, xv
- 创建图形, 434
- graphics-output.pl, 434
- graph-range.pl, 454
- 使用 PNGgraph 创建图表, 436
- 贪婪性, 159
- Greenspun, Philip, 529, 530
- grep
  - 在过滤目录列表时, 273
- Groff, James R., 530
- 组 id, 259
- 从 gid 获取组名, 260
- 正则表达式中的分组, 156
- gt, 73
- gud, 389
- GUI, xv
- mod_perl 指南, 483
- gunzip, 8
- gzip, 12

## 549 索引

- h
  - 调试器命令, 386
- h1
  - CGI 子程序, 422
- Hall, Joseph N., 528
- 句柄, 数据库, 334
- 句柄, 语句, 335
- 处理程序, 483
- handler.pl, 506
- 处理程序, Apache, 482
- 处理程序, 信号, 136
- 处理异常, 109
- 硬链接, 277
- has-a, 202, 216
- 哈希引用, 51
- hash-bang, 18
- 哈希, 359
  - 和 undef, 47
  - 作为实例变量, 198
  - 作为子程序的命名参数, 129
  - 桶, 47
  - 创建引用, 51
  - 定义, 22, 43
  - 删除键, 47
  - 在调试器中显示, 388
  - 查找元素数量, 48
  - 使用 isa 识别, 205
  - 插值, 46
  - 键, 44
  - 按值排序, 而非按键, 86
  - 从子程序返回, 116
  - 反转, 97
  - 在数组中存储哈希引用, 54
  - 唯一键, 54
- HashSquealer, 228
- HEAD, 401
- =head1
  - POD 命令, 190
- =head2
  - POD 命令, 190
- 头部, 429
- 头部, HTTP 请求, 400
- 头部, HTTP 响应, 400, 428
-  here 文档, 62
- hex, 28
- 十六进制数字, 28, 95
- 隐藏字段, 403
- 包的层次结构, 172
- Hietaniemi, Jarkko, 184
- 股票历史, 451
- 使文件句柄变热, 94
- HTML, 311
  - 锚点, 312
  - 和 POD, 189
  - 属性, 402
  - 复选框, 404
  - 实体, 312, 402
  - 表单, 402
  - 隐藏字段, 403
  - 超链接, 402
  - 图像, 312
  - 解析器, 313
  - 单选按钮, 403
  - 选择列表, 404
  - 提交按钮, 402
  - CGI 中的子程序, 422
  - 标签, 401
  - 文本字段, 403
  - 文本域, 404
- HTML::LinkExtor, 313
- HTML::Mason, 506
- HTML::Mason::Request, 508
- HTTP, 400
  - 检查错误, 311
  - Content-Type, 401
  - Cookie, 428
  - GET, 314, 400
  - HEAD, 401
  - 参数, 407
  - POST, 401
  - 重定向, 412
  - 请求, 429
  - 请求方法, 314, 400
  - 响应, 400, 428, 429
  - 无状态, 428
  - 状态码, 310
- HTTP 重定向, 414
- httpd.conf, 483
- httpd.pl, 298
- HTTP::Request, 314
- HTTP::Status, 310
- http-status-codes, 309
- 超链接, 402
- 超文本, 402
- 超文本链接, 312

## 550 索引

- -I
  - 修改 @INC, 180
- -i
  - 用于就地替换文件, 168
- /i
  - 区分大小写的匹配, 161
- |
  - POD 命令, 191
- i
  - CPAN.pm 中的命令, 14
- 特殊标识符, 381
- if, 67
  - 条件性包含模块, 135
  - 后缀形式, 70
  - 需要花括号, 68
- IGNORE, 138
- IIS, 400
- HTML 文档中的图像, 312
- <img> 标签, 435
- 导入模块, 179
- 导入模块两次的危险, 180
- 导入值, 181
- @INC
  - 和 POD, 191
  - 和污点, 382
  - 模块搜索路径, 179
_nil_



# 索引 553

- my, 56
  - 和 use strict, 173
  - 示例, 56
  - 与局部变量对比, 125

myprog.pl, 18

MySQL, 337

- -n
  - cat 的选项, 185
  - 与 s/// 一起使用, 168

- n
  - 在调试器中单步执行代码, 386-387

子程序的命名参数, 129

命名管道，测试, 267

namespace-change.pl, 175

命名空间, 172

命名空间，污染, 181

子程序命名, 114

ne, 73

取反, 30

否定字符类, 151

嵌套循环, 80

嵌套子程序, 125

Netscape Navigator, 400

Net::Telnet, 304

网络通信, 293

new, 198, 231

- NEWLINE, 18
  - 和调试器续行, 388
  - 和 die, 380
  - 和段落模式, 248
  - 和单行模式, 162
  - 不被 . 匹配, 147
  - 用 chomp 移除, 67

new_tmpfile, 256

next, 79

- NEXTKEY
  - 绑定哈希, 228
  - 在 SELECT 中的别名, 332

no, 375, 376

非字母数字字符，用 \W 匹配, 152

非阻塞文件锁, 270

非贪婪模式, 159

规范化，数据库, 347

not, 75

逻辑非, 69

表示法，科学, 30

NOW, 470

- NULL, 322
  - 和 COUNT, 328

空文件句柄, 251

NULLABLE, 336

- -number
  - cat 的选项, 185

- numbers
  - 十六进制, 28
  - 八进制, 27

数字，大和小, 30

数字，使其更易读, 23

NUMERIC, 346

数值比较, 85

- /o
  - 与 study 对比, 164

- -O
  - 一元可读性测试, 266

- -o
  - 一元所有权测试, 265

- /o
  - 一次编译搜索字符串, 163

- objects
  - 和包, 196
  - 数组和哈希作为实例变量, 198
  - 赋值实例变量, 197
  - bless, 200
  - can, 205
  - 构造器, 198, 231
  - 容器类, 216
  - 数据继承, 204
  - 析构器, 201
  - 文档, 189
  - has-a（拥有关系）, 202, 216
  - 实现, 206
  - 继承, 201
  - 接口, 206
  - is-a（是关系）, 202, 216
  - isa, 205
  - Mason, 506
  - 方法重写, 204
  - ref, 205
  - 检索实例变量, 197
  - 子类, 202
  - 创建子类, 213

- oct, 28
  - 八进制数字, 27
    - 和引号, 28
  - 八进制文件权限, 262
  - OIDs, 362
  - OK, 486
  - `<%once>`
    - Mason 组件, 509
  - 单向进程间通信, 284
  - 操作码, xv, 19
  - open, 87, 380
    - IO::File 的方法, 256
  - opendir, 273
  - 开源, 6
  - 开源软件, xvi
  - 运算顺序, 76

- 选项说明符, 186
  - 模式中的可选字符, 147
  - 选项，长和短, 185
  - 选项，匹配, 160
  - OR
    - SQL 布尔运算符, 326
  - or, 75
    - 和运算符优先级, 310
  - 逻辑或, 74
  - ORDER BY, 327
  - 运算顺序, 29, 76
  - Orwant, Jon, 527
  - our, 175
  - $OUT, 443
  - 对象中的方法重写, 204
  - 覆盖词法变量, 123
  - 文件所有权, 259
  - 更改文件所有者, 259
  - O_RDONLY, 234
  - O_RDWR, 234
  - O_WRONLY, 234

- -p
  - 一元命名管道测试, 267
  - 与 `s///` 一起使用, 168
- p
  - CGI 子程序, 422
  - 在调试器中打印值, 386
- pack, 95
- package, 175
- `__PACKAGE__`, 381
- 包, 172
  - 和词法变量, 172
  - 和模块, 178
  - 和对象定义, 196
  - 和子程序, 177
  - 更改默认包, 175
  - 层次结构, 172
  - 加载模块, 179
  - main, 172
  - 分隔名称, 172
  - use vars, 174
- 段落模式, 248
- param, 407
  - 在 mod_perl 中, 493
- 参数，子程序, 127
- 父进程 ID, 104
- 圆括号, 154
- 解析器，Mason, 506
- 解析 HTML, 313
- 密码，加密, 422
- PATH, 18
  - 污点检查和, 382
- 模式, 144
  - \\A
    - 字符串开头, 162
  - \\B, 154
  - \\b, 154
  - \\E, 150
  - \\Q, 150
  - \\Z
    - 字符串结尾, 162
  - |, 149
  - (), 154, 156
  - *, 148
  - +, 148
  - -, 151
  - ., 147
  - ?, 147
  - ?, 157
  - /$#, 164
  - $, 150
  - ^, 150, 151
  - 分支, 149
  - 字符类, 150
  - 贪婪, 159
  - 元字符, 147
  - 否定字符类, 151

- PeerAddr
  - 和 IO::Socket::INET, 297
- PeerPort
  - 和 IO::Socket::INET, 297
- Perl
  - 编译, 9
  - 成本, 6
  - CPAN, 7
  - 跨平台, 4
  - 调试器, 384
  - 下载, 8
  - FAQ, 11
  - 寻找顾问, 7
  - 首次发布, 3
  - 发布, 6
  - 标准, 7
  - 优势, 4
  - 支持, 7
  - 测试编译, 9
  - 版本, 6, 376
  - 担保, 7
- <%perl>, 508
- *Perl Cookbook*, 528
- *Perl Journal*, 7, 529
- Perl Mongers, 7
- PerlAccessHandler, 482
- perl-bin 目录, 493
- perlbug, 9
- perldebug, 386
- perldoc, 10, 257
  - 和 POD, 191
- perlembed, xv
- perl5-porters, 6
- *Perl: The Programmer's Companion*, 528
- PerlModule, 484
- perlport, 4, 259, 283
- PerlRequire, 485, 507

- PerlSetVar, 485, 490
- PerlTaintCheck, 485
- PerlTransHandler, 482
- PerlWarn, 485
- perlxs, xv
- perlxstut, xv
- 文件权限, 261
- 权限，修改, 262
- `personal-db-homepage.pl`, 469
- 个性化
    - 编辑配置文件, 474
    - 注册, 466
- 网页个性化, 433
- `personalized-homepage.pl`, 433
- pid，获取, 93
- 管道, 284
- 管道
    - 介绍, 284
    - 命名管道, 291
    - 写入 FIFO, 292
- 将数据管道传输到其他程序, 91
- 占位符，DBI, 339
- 普通文件，测试, 267
- pm
    - 模块后缀, 178
- PNG, 434
- PNGgraph, 436, 454
- POD, 189
- pod2html, 189
- pod2latex, 189
- pod2man, 189
- 指针运算, 49
- 指针，缺乏, 4
- 污染命名空间, 181
- pop, 39
- 可移植性问题, 283
- 端口, 293
    - 在 URL 中, 309
- 文件中的位置, 250
- POST, 401, 474
- 明信片, 459
- 后置条件语句, 80
- 后置循环, 82
- PostgreSQL, 320
- PPM, 12
- 预定义字符类, 952
- 上一行，在调试器中显示, 386
- 主键, 323
    - 和个性化, 434
    - 如何选择, 347
- print, 18, 63, 121
    - 和模板, 443
    - 与 printf 对比, 64
    - 默认值, 63
    - "here" 文档, 62
    - 在调试中, 383
    - 输入, 63
    - 多参数, 24
    - 写入文件, 89
- 在调试器中打印表达式, 386
- `print-args.pl`, 92
- `print-db-file.pl`, 234
- PrintError, 337
- printf, 63
- 隐私
    - 和个性化, 465
- 私有, 5
- 私有变量, 135
- 进程 ID, 104
    - 获取, 93
- 进程，创建新的, 104
- 进程，僵尸, 139
- 配置文件编辑器, 474
- 性能分析, 394
- 程序名, 92

Programming Perl, 527

protected, 5

Proto
    和 IO::Socket::INET, 295

psql, 321

ptkdb, 390, 410

泵送, 7

PUSH, 239

push, 39

\Q, 73
    模式中的引用, 150

q, 广义单引号, 26

qq, 广义双引号, 26

qr, 165

query-title.pl, 366

队列，用数组创建, 39

引号
    和八进制数字, 28

qw, 34

qx
    执行外部程序的通用反引号, 102

-R
    一元可读性测试, 266

-r
    一元可读性测试, 365

R
    在调试器中重启程序, 386

r
    读取文件的选项, 256
    在调试器中运行程序, 386

$r
    Apache 请求对象, 486
    在 Mason 组件中, 508

r
    CPAN.pm 中的命令, 14

读取权限和目录, 274
    读取权限的符号, 261

弧度, 31

单选按钮, 403

RaiseError, 337, 356

rand, 25

随机访问, 248

随机数, 25

RandomNumber, 224

random-pipe.pl, 292

范围运算符, 35

范围，在字符类中, 151

范围，股票价格, 451

范围，模式中的自定义, 149

范围，模式中的非贪婪, 159

RC_NOT_FOUND, 310

RC_OK
    在 LWP 中, 310

RDBMS, 319

read, 66
    和套接字, 296

可读文件测试, 265

readdir, 273

read-dumped-data.pl, 188

read-postcard.pl, 464

从其他程序读取数据, 91

从文件读取, 89

从用户读取输入, 67

阅读模块文档, 11

readlink, 278

真实 gid, 259

真实 uid, 259

记录分隔符变量 $/, 246

Red Hat Linux, 8

重定向, 412
    在 CGI 程序中, 414

redo, 79

- ref, 205
- 引用, 4, 49
  - 数组引用, 50
  - 作为子程序参数, 128
  - 作为子程序返回值, 117
  - 解引用数组, 50
  - 解引用哈希, 51
  - 解引用标量, 49
  - 哈希引用, 51
  - 介绍, 48
  - 标量引用, 49
  - 存储在 DBM 文件中, 234
  - 子程序引用, 130
- 引用，符号, 376
- referer, 417
- 正则表达式对象, 165
- register.pl, 422
- 注册, 422, 520
- 偏好设置注册, 466
- 注册系统, 520
- 正则表达式, 144
- 关系型数据库, 320
- 发布计划, 7
- Perl 发布版本, 6
- 释放文件锁, 270
- remote_host, 416
- 从标量中移除文本, 159
- rename, 276
- 重命名文件, 276
- 重复字符和 tr///, 167
- 报告错误, 10
- HTTP 请求方法, 314
- 在调试器中重启程序, 386
- restore-cookie.pl, 472
- 恢复 Cookie, 472
- 恢复转储的数据, 188
- 检索 Cookie, 429
- 检索 HTML 文档, 310
- 获取 Perl, 8
- return, 115
  - 和隐式返回值, 116
- 从子程序返回引用, 117
- 用模块重用代码, 177
- reverse, 97
- 反转数组元素, 37
- 反转排序顺序, 85
- GD 中的 RGB 值, 434
- rindex, 99
- rmdir, 277
- Rogers, Jay, 304
- 回滚, 337
- 根组件, 507
- rot-13, 166
- 舍入, 64
- 行，数据库, 320
- 行，仅检索一行, 450
- RPM 打包格式, 8
- 在调试器中运行程序, 386
- 运行时对象识别, 205
- 运行时阶段, 19
- -S
  - 套接字的一元测试, 267
- -s
  - 一元文件大小运算符, 266
- /s, 162
  - "压缩" 用于 tr///, 167
- s
  - 在调试器中单步执行, 386, 387
- s
  - suid, 264
  - suid/sgid 权限的符号, 264
- s///
  - 选项, 160
  - 替换运算符, 158



# 索引

- Safe, 442
- Sarathy, Gurusamy, 186
- 可扩展性 (scalability)
    - 以及 cookies, 434
- 标量上下文 (scalar context), 119
- 标量引用 (scalar references), 49
- `scalar-assignment.pl`, 23
- 标量 (scalars)
    - 自动转换, 23
    - 字符串比较, 73
    - 转换为列表, 38
    - 由列表创建, 39
    - 定义, 22
    - 使用 `isa` 识别, 205
    - 长度, 24
    - 反转, 97
- 发布计划 (schedule, release), 7
- Schwartz, Randal L., 527
- 科学计数法 (scientific notation), 30
- 作用域 (scope)
    - 以及子程序, 122
- 作用域外 (scope, out of), 56
- 暂存区 (scratchpad) 与词法变量 (lexicals), 172
- `ScriptAlias`, 405
- `script_name`, 416
- 搜索字符串的编译, 163
- Apache 节 (sections), 484
- 安全性 (security), 382
    - suid, 264
- `sed`, xiii
- seek, 248
    - 以及 fork, 254
    - `SEEK_CUR`, 248
    - `SEEK_END`, 248
    - `SEEK_SET`, 248
- select, 290
- 选择列表 (selection lists), 404
- `$self`, 197
- 分号，结束语句, 20
- `send-comments.pl`, 408
- `send-file.pl`, 306
- sendmail
    - Mail::Sendmail 中的函数, 307
- `send-postcard.pl`, 460
- 匹配的大小写敏感性, 161
- 序列 (sequences), 324
- SERIAL, 324, 465
- 服务器 (server), 294
- Server
    - `mod_perl` 签名, 483
    - Web 服务, 447
- `%session`, 518
- 会话 (sessions) 与 Mason, 518
- `Set-Cookie`, 495
    - 头部 (header), 428
    - 设置器 (setters), 207
- 设置 cookies, 429
- sgid, 264
    - 以及目录, 274
    - 分配, 264
- 共享锁 (shared lock), 270
- shebang, 18
- SHIFT, 239
- shift, 40
    - 以及子程序参数, 127
- 短选项和长选项, 185
- 短路运算符 (short-circuit operators), 75, 87
- 文件快捷方式, 277
- 通配符简写 (shorthand, globbing), 258
- `%SIG`, 136
    - SIGCHILD, 139
    - SIGCHLD, 139
    - SIGINT, 137
    - 信号处理程序, 136
    - 信号 (signals), 136
- SIGPIPE, 287
- `sigpipe-demo.pl`, 287
- `$SIG{_DIE_}`, 138
- `$SIG{_WARN_}`, 138
- 简单邮件传输协议 (simple mail transfer protocol), 305
- `simple-extract.pl`, 313
- sin, 31
- 单引号与 -e, 18
- 检索单行, 450
- 单行模式, 162
- 调试器中的单步执行, 386, 387
- 大小 (size)
    - 数组大小, 36
- 标量大小, 24
- 文件大小, 266
- 数组切片 (slice, array), 37
- 读取整个文件 (slurping files), 248
- SMTP, 305
- Socket, 294
- socket, 294
- `socket-client.pl`, 296
- socketpair, 290
- `socketpair.pl`, 290
- `socket-server.pl`, 294
- 套接字 (sockets)
    - 作为双向管道, 290
    - finger 客户端, 297
    - HTTP 服务器, 298
    - 多线程服务器, 300
    - 简单客户端, 296
    - 简单服务器, 294
    - 测试, 267
- 自由软件 (software, free), xvi
- sort, 45, 84, 211
    - 自定义例程, 85
    - 反转顺序, 85
    - 对文件行进行排序, 91
- 排序 (sorting)
    - 在 SQL 中, 327
- 空格 (SPACE)
    - 以及 /x, 163
    - 以及 pack, 96
    - 以及段落模式, 248
    - 在实例变量名中, 197
- 飞船运算符 (spaceship operator), 85
- 特殊标识符, 381
- 特殊变量, 92
- 速度，代码基准测试, 393
- SPLICE, 239
- splice, 42
- split, 38, 100
    - 与 unpack 的对比, 95
- sprintf, 64
- SQL, 320
    - 连接 (joins), 331
    - 命名约定, 322
    - 主键 (primary key), 323
- *SQL for Smarties*, 530
- *SQL for Web Nerds*, 530
- 在 tr/// 中压缩重复字符, 167
- Squealer, 221
- `squealer.pl`, 223
- Srinivasan, Sriram, 528
- 栈 (stacks)，使用数组创建, 39
- 标准模块, 11
- :standard 标签组, 422
- 标准 Perl, 7
- 标准，DBI 属性与标准, 336
- stat, 269
- 无状态 (stateless) HTTP, 400
- 语句 (statement)
    - 空语句, 20
- 语句句柄 (statement handle), 335
- HTTP 状态码, 310
- STDERR, 63
    - 以及 CGI, 405
    - 以及调试, 384
    - 以及 die, 88
- STDIN, 63
    - 以及 CGI, 405
    - 以及空文件句柄, 252
- STDOUT, 63
    - 以及调试, 384
- Stein, Lincoln, 406, 434, 529
- 在调试器中单步执行代码, 386, 387
- `$sth`, 335
- 粘滞位 (sticky bit), 264
    - 以及目录, 274
- 股票更新, 448
- 股票比较, 457
- Storable, 422
- STORE
    - 绑定数组 (tying arrays), 239
    - 绑定哈希 (tying hashes), 227
    - 绑定标量 (tying scalars), 221
- `store-mldbm.pl`, 235
- STORESIZE
    - 绑定数组, 239
- 字符串比较, 73
- 字符串 (strings)
    - 在 SQL 中比较, 329
- 字符串比较, 73
- study, 164
- sub, 114
    - 以及匿名子程序, 132
    - 不与 BEGIN 和 END 配合使用, 133
- 子类 (subclass), 202
- 提交按钮, 402
- 子程序 (subroutines)
    - 以及词法变量, 123
    - 以及包 (packages), 177
    - 匿名子程序, 132
    - 参数, 127
    - BEGIN, 133
    - 名称的大小写敏感性, 114
    - 创建, 114
    - END, 133
    - 展平数组作为返回值, 116
    - 调用, 114
    - 内部的词法变量, 123
    - 内部修改全局值, 124
    - 嵌套子程序, 125
    - 传递引用作为参数, 128
    - 伪形式参数 (pseudo-formal parameters), 129
    - 引用, 130
    - return, 115
    - 返回复杂数据结构, 119
    - 返回 FALSE 与 undef 的区别, 122
    - 返回哈希, 116
    - 返回多个引用, 118
    - 返回引用, 117
    - 严格性检查, 376
- 跨多个文件进行替换, 168
- 替换运算符 (substitution operator), 158
- 原地替换 (substitution, in-place), 168
- substr, 98
- 减法, 29
- 后缀，用 -i 表示, 168
- suid
    - 以及污染 (tainting), 382
    - 分配, 264
    - 安全考量, 264
- 支持与培训, 7
- 姓氏与包, 172
- 暂停警告, 375
- 交换数组元素, 37
- Swartz, Jonathan, 505
- 符号文件权限, 261
- 符号链接测试, 267
- 符号链接 (symbolic links), 278
- symlink, 278
- system, 102–103
- T
    - 以及 mod_perl, 485
    - 以及 Text::Template, 442
    - 污染, 382
    - Apache::Registry 中的污染, 493
    - 文本文件的一元测试, 268
- t
    - tty 的一元测试, 267
- 制表符 (TAB)
    - 以及段落模式, 248
- 数据库表, 320
- 标签 (tags), 401
- 导出标签, 183
- HTML 标签, 311
- 污染 (tainting), xiv, 382
- tan, 184
- 计算正切值 (tangent), 31
- tar, 8, 12
- TCP/IP, 293
- td, 454
- tell, 250
- Telnet
    - 以及 Net::Telnet, 304
- 模板 (templates), 440, 505
    - 用于 pack, 95
- 临时变量, 56
- Term::Complete, 359
- `test-getopt.pl`, 186
- 测试新模块, 13
- 文本比较, 73
- 文本字段, 403
- 文本文件测试, 268
- 文本字符串补全, 359
- textarea, 404
- Text::Template, 440
- th, 454
- 线程 (threads), xv
- tie, 220
    - Tie::Array, 239
    - TIEARRAY, 220, 239
    - Tie::DB_Lock, 422
    - Tie::Hash, 233
    - TIEHASH, 220, 227
    - TIESCALAR, 220, 227
- time, 65
- TIMESTAMP, 346
- timethese, 393
- timethis, 393
- Tk, xv
    - 以及 ptkdb, 390
- Torkington, Nathan, 528
- Tr, 454
- tr///, 165
- 追踪 (trace)
    - 以及数据库调试, 968
- 培训与支持, 7
- 事务 (transactions), 337, 356
    - 自动提交 (autocommit), 337
- 三角函数, 184
- 三元运算符 (trinary operator), 70
- TRUE, 68
    - 模块的最后一行, 178
    - m// 的返回值, 144
    - 带保修 (with warranty), 120
- truncate, 250
- 截断浮点数, 31
- tty 测试, 267
- 重复导入模块的危险, 180
- `two-anonymous-pipes.pl`, 288
- 二维数组, 53
- 双向通信, 288
- 绑定 (tying), 219
- 类型转换 (typecasting), 55
- 数据类型, 22, 23
- 拼写错误, 374
- `\U`
    - 将字符串剩余部分强制转换为大写, 73
- `\u`
    - 将下一个字符强制转换为大写, 73
- `-U`
    - 使用 unlink 删除目录, 277
- `-u`
    - suid 的一元测试, 327
- uid
    - 有效 UID (effective), 259
    - 真实 UID (real), 259
- umask, 263
- 一元负号 (unary minus), 30
- 一元运算符, 265
- undef, 33
    - 以及 FALSE, 69
    - 以及哈希, 47
    - 以及 IO::Socket::INET, 296
    - 以及 Net::FTP, 303
    - 以及 NULL 值, 341
    - 以及从子程序返回标量和列表的混合, 117
    - 以及一元文件测试, 265
    - 作为子程序上下文的指示符, 120
    - 作为方法返回值, 210
    - LWP::Simple::get 的返回代码, 309
    - 子程序的返回值, 115, 122
- UNIQUE, 347, 356
- UNIVERSAL, 205, 237
- UNIX
    - 套接字域, 294
- unless, 70
    - 后置 unless, 70
- unlink, 277
- unpack, 95
- 解压 Perl 发行版, 8
- 未限定的全局变量名, 172
- 未限定的全局变量, 174
- UNSHIFT, 239
- unshift, 41
- untie, 220
- until, 82
- UPDATE, 332
- `update-category.pl`, 359
- URI, 309
- URL, 309, 401
- URL 编码, 401
- use, 135, 179
    - warnings, 375
    - use lib, 180
- use strict, 173
    - 以及全局变量, 174
    - 以及 mod.perl, 486
    - use vars, 174
- `use-circular-buffer.pl`, 242
- 用户 ID (user id), 259
- 用户输入, 66
- User-Agent, 400
- LWP 的用户代理 (useragent), 309
- 从 uid 获取用户名, 260
- `/usr/passwd`, 260
- uencode (配合 pack 使用), 96
- -V, 377
- -v, 376
- VARCHAR
    - 与 CHAR 的对比, 466
- 可变长度字段, 95
- 变量 (variables)
    - 名称前接 %, 43
    - 名称前接 @, 33
    - 数组, 22
    - 数组引用, 50
    - 数组和哈希作为实例变量, 198
    - 赋值, 23
    - 作为数字的自动处理, 22
    - 内置变量, 92
    - 名称中的大写, 22
    - 使用 BEGIN 创建私有变量, 135
    - 默认值, 33
    - 环境变量, 94
    - 全局变量, 56
    - 哈希引用, 51
    - 哈希, 22
    - 实例变量, 196
    - 插值, 25
    - 词法变量, 56, 173
    - 词法变量与模块, 181
    - 词法变量与包, 172
    - 名称冲突, 172
    - 命名, 22
    - our, 175
    - 前缀, 22
    - 引用, 48
    - 解决词法与全局的歧义, 173
    - 标量, 22
    - 标量引用, 49
    - 作用域, 56
    - 模板中的作用域, 442
    - 绑定, 219
    - 未定义值, 33
    - 未限定的全局变量, 172
    - use strict, 376
    - use vars, 174
- Verbruggen, Martin, 436
- 详细的版本信息, 377
- Perl 6 版本, 376
- 包含版本的变量, 376
- Vromans, Johan, 185
- -w
    - 激活警告的命令行开关, 20
- -W
    - 一元可写测试, 265, 266
- -w, 375
    - 以及信号, 138
    - 一元可写测试, 265
- w
    - 调试器中当前行周围的列表, 336, 387
    - 写文件的选项, 256
    - 写权限符号, 261
    - 写权限与目录, 274
- WAIS, xiii
- wait, 139
- Wall, Larry, 3, 6, 527
- wantarray, 120
- WARN, 138
- 警告 (warnings), 33, 485
    - 暂停, 375
- Web 服务, 447
- Web/数据库应用程序, 446
- Weinberg, Paul N., 530

# 索引 565

- WHERE, 326
  - 和更新行, 333
- while, 81, 82, 168
  - 和 <>, 246
  - 和 m//, 161
  - 后缀形式, 82
- 空白字符, 20
  - 和"here documents", 62
  - 和 qw, 34
  - 在模式中的, 163
  - 匹配, 153
- whoami.pl, 416
- 广域信息系统, xiii
- 可写文件测试, 265
- write-and-redirect.pl, 413
- *Writing Apache Modules with Perl and C*, 529
- 写入错误信息, 380
- 写入文件, 89
- WWW, xiv
- \\Z
  - 字符串末尾, 162
- -z
  - 零长度文件的一元测试, 266
- 零, 和空字符串, 29
- 僵尸进程, 139
- zsh
  - 和引号转义, 18
- -X
  - 可读性一元测试, 266
- -x
  - 可执行性一元测试, 265
- /x
  - 扩展语法以便于阅读, 163
- x
  - 调试器中的扩展打印, 386
- x
  - 和 suid, 264
  - 执行权限和目录, 274
  - 执行权限符号, 261
- XEmacs
  - 和调试, 389
- XS, xv
- y///, 165

# InformIT

由您熟知和信赖的专家提供的解决方案。

- 文章
- 免费图书馆
- 电子书
- 专家问答
- 培训
- 职业中心
- 下载
- MyInformIT
- 登录
- 注册
- 关于 InformIT

# www.informit.com

- 免费、深入的文章和补充资料
- 掌握您需要的技能，在您需要的时候
- 从行业领先的书籍、电子书和培训产品中选择
- 在您需要的时候获得答案——来自在线专家或 InformIT 的综合图书馆
- 获得行业认证，推进您的职业生涯

今天就访问 **InformIT**，获取来自

PH

PTR

Prentice Hall 和 InformIT 是 Pearson plc 的商标 / 版权所有 © 2000 Pearson

# 随时掌握 PH PTR 在线动态！

我们努力紧跟专业计算机科学和工程领域的前沿动态。当您访问 www.phptr.com 时，您会发现以下内容：

- **专业领域**：提供我们最新的图书、图书系列、软件、每月精选、相关链接和其他有用信息，帮助您完成工作。

- **优惠，优惠，更多优惠！** 来到我们的促销专区，获取由我们的零售商专门为您提供的最新优惠。

- **需要找书店？** 很可能您附近就有一家销售多种 PTR 图书的书商。在 www.phptr.com 查找您附近的专业书店。

- **PH PTR 有什么新动态？** 我们不仅为专业社区出版图书，我们也是其中一员。查看我们的会议日程、参加作者在线交流、获取您感兴趣的领域的最新评论和新闻发布。

- **立即订阅！加入 PH PTR 的月度电子邮件通讯！**

希望随时了解您感兴趣的领域？在我们的网站上选择一个目标类别，我们将随时向您通报您感兴趣领域的最新 PH PTR 产品、作者活动、评论和会议。

今天就访问我们的邮件室订阅吧！http://www.phptr.com/mail_lists

# 玛丽格罗夫学院

3 1927 00057825 9

盖洛德

美国印刷

# Core PERL

REUVEN M. LERNER 著

# 面向严谨开发者的 Perl 权威指南

这本从入门到精通的教程和参考书籍为有经验的开发者提供了掌握 Perl 所需的技术和真实代码！首先利用您现有的技能快速掌握 Perl 开发的基础知识——从基本语法到对象、从数据结构到文本处理。接下来，学习如何使用 Perl 强大的文件、网络和关系数据库处理功能。最后，*Core Perl* 将向您展示如何在任何 Web 应用程序中充分利用 Perl——从简单的 CGI 到全面的网站开发和交付。

**每一本 Core 系列图书都：**

- **展示**专业开发者使用的实用技术
- **提供**健壮、经过充分测试的示例代码和真实的例子
- **聚焦**于您今天需要掌握的尖端技术
- **提供**专家建议，帮助您构建卓越的软件

内容涵盖但不限于：

- 数据类型和内置函数
- 编写和使用模块
- 文本和 DBM 文件操作
- DBI 可移植数据库接口和 Web 数据库集成
- CGI、Apache mod_perl 模块、HTTP cookie、HTML/Perl 模板等
- Mason：基于 Perl 的网站发布引擎
- 调试、程序维护、优化和安全性

多年来，全球开发者都依赖 Perl 来为极其广泛的问题提供快速、灵活的解决方案，从文本处理和系统管理到数据库访问和 Web 集成。*Core Perl* 为开发者提供了构建健壮、可维护、高性能代码所需的技能和见解——无论您的应用是什么。

**REUVEN M. LERNER** 自 1995 年以来一直担任 Web/数据库顾问，专注于 Perl 和 Linux 等开源软件。他与妻子和女儿居住在以色列的莫迪因。

美国 $44.99 | 加拿大 $68.00

PRENTICE HALL
新泽西州上萨德尔河 07458

www.phptr.com

ISBN 0-13-035181-4
