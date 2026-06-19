
![](img/cover.jpg)

# 使用 Elixir 和 Nerves 构建气象站

### 通过 Phoenix 和 Grafana 可视化你的传感器数据

### 作者：Alexander Koutmos, Bruce A. Tate, Frank Hunleth

版本：P1.0（2022 年 1 月）

版权所有 © 2022 The Pragmatic Programmers, LLC。本书授权给购买者个人使用。我们未设置版权保护，因为这会限制你将其用于自身目的的能力。请不要辜负这份信任——你可以在所有设备上使用本书，但请不要与团队其他成员、朋友或通过文件共享服务分享此副本。谢谢。

制造商和销售商用于区分其产品的许多名称已被注册为商标。当这些名称出现在本书中，并且 The Pragmatic Programmers, LLC 已知存在商标声明时，这些名称已以首字母大写或全大写形式印刷。The Pragmatic Starter Kit、The Pragmatic Programmer、Pragmatic Programming、Pragmatic Bookshelf 和链接 *g* 设备是 The Pragmatic Programmers, LLC 的商标。

本书的编写已采取一切预防措施。但是，出版商对错误或遗漏，或因使用本书所含信息（包括程序清单）而可能造成的任何损害不承担责任。

## 关于 Pragmatic Bookshelf

Pragmatic Bookshelf 是一家敏捷出版公司。我们在此是因为我们希望改善开发者的生活。我们通过创造及时、实用的书籍来实现这一目标，这些书籍由程序员为程序员而写。

我们的 Pragmatic 课程、研讨会和其他产品可以帮助你和你的团队创建更好的软件并获得更多乐趣。欲了解更多信息以及最新的 Pragmatic 书籍，请访问我们的网站 [`pragprog.com`](http://pragprog.com)。

我们的电子书不包含任何数字版权管理，并且始终是无 DRM 的。我们开创了 beta 书的概念，你可以在书籍仍在撰写时购买和阅读，并向作者提供反馈，以帮助为每个人制作更好的书籍。所有购买者均可获得的免费资源包括源代码下载（如适用）、勘误和讨论论坛，所有这些都可在书籍主页 pragprog.com 上找到。我们在此是为了让你的生活更轻松。

### 新书公告

想了解我们的最新书籍、公告以及偶尔的特别优惠吗？只需在 [pragprog.com](https://pragprog.com) 上创建一个账户（只需一个电子邮件地址和密码），并选择复选框以接收新闻通讯。你也可以在 Twitter 上关注我们，账号为 @pragprog。

### 关于电子书格式

如果你直接从 [pragprog.com](https://pragprog.com) 购买，你将获得所有可用格式的电子书，价格统一。你可以通过 Dropbox 在所有设备（包括 iPhone/iPad、Android、笔记本电脑等）之间同步你的电子书。在版本有效期内，你将获得免费更新。当然，你也可以随时回来重新下载你的书籍。从 Amazon Kindle 商店购买的电子书受 Amazon 政策的约束。Amazon 文件格式的限制可能导致电子书在不同设备上显示不同。更多信息，请参阅我们的常见问题解答 [pragprog.com/#about-ebooks](https://pragprog.com/support/#about-ebooks)。要了解有关本书的更多信息并获取免费资源，请访问本书主页 [`pragprog.com/book/passweather`](https://pragprog.com/book/passweather)。

感谢你持续的支持，

Andy Hunt

The Pragmatic Programmers

本书的制作团队包括：Dave Rankin (CEO)、Janet Furlow (COO)、Tammy Coron (Managing Editor)、Jacquelyn Carter (Development Editor)、L. Sakhi MacMillan (Copy Editor)、Gilson Graphics (Layout)、Andy Hunt 和 Dave Thomas (Founders)

如需客户支持，请联系 support@pragprog.com。

如需国际版权事宜，请联系 rights@pragprog.com。

版权所有 © 2022, The Pragmatic Bookshelf.

# 对 *使用 Elixir 和 Nerves 构建气象站* 的早期赞誉

我接触这本书时没有任何 Nerves 经验，但离开时感到充满力量。作者们展示了 Nerves 的强大之处，以及我们如何用极少的代码构建有用的硬件项目。我强烈推荐这本书，特别是如果你这是你的第一个硬件项目。

| → | Stephen Bussey |

|  | Clove 创始人，《Real-Time Phoenix》作者 |

该项目非常清晰，又不失趣味性。看起来真的很有趣，而且根据我的经验，Nerves 是获得 Elixir 实践经验的好方法。

| → | Lars Wikman |

|  | Underjord AB 创始人兼 CEO |

这是一本很好的 Nerves 入门书，通过一个实用项目，同时也成功介绍了 Docker Compose、Grafana 和 TimescaleDB 等强大工具。

| → | Anderson Cook |

|  | dscout 软件工程师 |

系统设计和嵌入式开发知识的引人入胜的交织，揭示了使用 Nerves 的高效且易于上手的工作流程。

| → | Jason Johnson |

|  | FullSteam Labs 联合创始人 |

# 致谢

这句话很可能以前说过，但我们认为值得再说一遍：编写并出版一本你真正引以为豪的书需要一个团队的努力。你面前所见的一切，若没有本节提到的人们，将不可能实现，我们想借此机会感谢他们付出的所有时间和努力。

我们首先要感谢 The Pragmatic Bookshelf 的全体员工，感谢他们所有的帮助和支持。与 The Pragmatic Bookshelf 合作既是一种乐趣，也是一种荣幸。特别感谢我们的编辑 Jackie Carter，她不知疲倦地工作，确保我们制作的书籍尽善尽美。对我们中的几个人来说，这本书是我们的第一本出版物，Jackie 总是在我们需要帮助时给予指导。

创建一本既简洁又令人愉悦的基于项目的书并非易事，我们需要大力感谢我们的技术审稿人，他们帮助我们实现了这一目标。Steve Bussey、Anderson Cook、Sophie DeBenedetto、Jason Johnson、Nikos Maroulis、Parker Selbert 和 Lars Wikman 都提供了必要的反馈，以确保最终的书籍在技术上正确、易于理解且行文流畅。

作为本书的作者之一，我们也要大力感谢 Frank Hunleth 在 Nerves 方面的所有辛勤工作。没有他对 Nerves 框架以及围绕 Nerves 的工具生态系统的所有贡献，这本书将不可能完成。同样，我们也要感谢 Justin Schneck 对 Nerves 和支持生态系统的所有贡献，因为如果没有他的努力，这些工具就不会是今天的样子。

特别感谢 Elixir 编程语言的创造者 José Valim。Elixir 编程语言和社区对我们所有人的职业生涯都产生了深远的影响，我们都非常感激 José 为推动语言、社区和生态系统发展所做的一切。

最后，我们要感谢我们的家人和朋友，在我们撰写本书期间给予的所有爱和支持。创作这本书是一项爱的劳动，如果没有围绕我们的这些了不起的人，这是不可能实现的。

## Alexander Koutmos

我想亲自感谢我的妻子 Carol 和我们的两个女儿，感谢你们每一天给予我的爱、幸福和快乐。你们三人是我力量和动力的源泉，让我能够创作出像这本书这样的作品，我真的很幸运能有你们在我的生活中。

## Bruce Tate



写作是一项充满热爱的劳动，我由衷地敬佩那些为此付出的人。玛吉，你永远是我的快乐与灵感源泉。你满怀喜悦地陪伴着我，看着那颗微小闪烁的 LED 灯，逐渐发展成一个完整的焊接台、一个书架，以及比托尼·斯塔克还多的备用零件。我爱你！

## 弗兰克·亨莱斯

我要感谢我的合著者们邀请我参与这个项目。能够与你们两位分享我从硬件工作中获得的乐趣，真是令人兴奋。还有克里斯蒂，感谢你让我能够追随自己的热情，并为我们的家庭带来如此多的欢乐。

版权所有 © 2022，The Pragmatic Bookshelf。

# 引言

Erlang 虚拟机和 Elixir 编程语言已经成功进入了广泛的软件领域。我们相信，这在很大程度上归功于 BEAM 运行时的技术优势以及 Elixir 编程语言提供的卓越开发者体验。掌握了这两项利器，你在使用 Elixir 编程时，真的会感觉自己拥有了超能力。

如果你曾经编写、维护或部署过 Phoenix 应用程序，这种拥有“超能力”的感觉会立刻显现。^([[1]](#f_0012.xhtml_FOOTNOTE-1)) Phoenix 框架和 Elixir 带来的容错性、可扩展性和开发便捷性，堪称完美。更不用说，如果你的需求包含某种实时用户交互，Elixir 生态系统中可用的工具更是无与伦比。

虽然 Elixir 在 API 后端和 Web 应用领域取得了巨大成功（这要归功于 Phoenix LiveView^([[2]](#f_0012.xhtml_FOOTNOTE-2))），但如果你能在嵌入式系统和物联网（IoT）环境中也实现同样的“超能力”呢？这正是 Nerves 项目的目标。^([[3]](#f_0012.xhtml_FOOTNOTE-3)) 借助 Nerves，你可以在不牺牲生产力的情况下，开发可靠且容错的物联网应用程序。Nerves 负责处理所有底层问题，让你只需专注于应用特定的事务。此外，由于你手握 Erlang 虚拟机的强大能力，你可以利用所有已有的抽象概念来创建并发的实时应用。

正如你将在本短书中看到的，Nerves 让你能够以创纪录的速度创建功能强大的物联网应用程序，而无需承受从零开始构建一切的痛苦和挫折。在不到 100 页的篇幅里，你将获得一个端到端的解决方案，用于捕获和可视化天气数据——从嵌入式 Nerves 应用程序捕获并发布数据，到 Phoenix 应用程序接收并持久化数据。你甚至可以毫不费力地构建一个从嵌入式硬件层到应用层的完整 Elixir 解决方案！

## 你将构建什么

为了获得 Nerves 的实践经验，你将构建一个简单而强大的气象站。本书首先从硬件层开始，重点介绍如何入门 Nerves。在你的 Nerves 设备启动并运行后，你将开始编写必要的代码，从气象站传感器中获取传感器数据。当你的 Nerves 应用程序代码需要发布其收集的数据时，你将把注意力转向一个轻量级的 Phoenix JSON API。这个 Phoenix JSON API 会将捕获的天气数据存储到 TimescaleDB 中，以实现高效的时间序列查询。^([[4]](#f_0012.xhtml_FOOTNOTE-4)) 一旦 Phoenix API 启动并运行，你将切换回 Nerves 应用程序代码，编写一个轻量级的、基于 HTTP 的数据发布器，将环境指标推送到你的 Phoenix 后端。当所有天气数据最终都进入 TimescaleDB 后，你将利用 Grafana 来可视化所有的时间序列数据。^([[5]](#f_0012.xhtml_FOOTNOTE-5))

## 如何阅读本书

本书将带你逐步完成构建一个端到端物联网气象站的过程——从数据收集、数据持久化、数据可视化，到其间的一切。因此，强烈建议你从头到尾阅读本书，因为省略步骤可能会导致最终产品无法正常工作。

### 本书适合谁

本书适合任何熟悉 Elixir 编程语言基础并有兴趣涉足嵌入式系统领域的 Elixir 程序员。由于你将使用现成的即插即用硬件，因此无需焊接或深厚的硬件经验。

### 本书不适合谁

如果你刚开始学习 Elixir（顺便说一句，欢迎！），或者对 GenServers 和模式匹配等概念感到吃力，我们强烈建议你在开始阅读本书之前，先选择一本更面向初学者的 Elixir 书籍。幸运的是，市面上有一些优秀的资源，比如《Programming Elixir 1.6》。^([[6]](#f_0012.xhtml_FOOTNOTE-6)) 虽然 Elixir 1.6 已经发布几年了，但核心语言在此期间变化不大，因此这本书将帮助你打下坚实的 Elixir 基础。读完那本书后，欢迎再次拿起本书，亲自动手实践一个基于物联网的项目。

## 运行代码练习

能够构建和运行你的应用程序代码，是理解本书所述概念的关键。因此，拥有接下来几节中列出的物品非常重要，这样你才能拥有完成气象站项目所需的一切。

### 软件要求

除了嵌入式硬件，你还需要以下内容：

*   Elixir 1.9 或更高版本

*   一台用于开发的 Linux、MacOS 或 Windows 机器

*   一台用于运行 Phoenix API 服务器的 Linux、MacOS 或 Windows 机器

*   一个用于本地局域网的无线接入点

*   运行 Docker 容器的能力

如果你拥有所有这些物品，那么从开发机器的角度来看，你就准备就绪了，剩下的就是 Nerves 相关的硬件。

### 硬件要求

虽然你可以购买的硬件（例如哪个版本的树莓派）以及从哪里购买有一定的灵活性，但作者使用了以下物品：

*   带排针的 Raspberry Pi Zero W

*   用于 Raspberry Pi 的 Qwiic pHAT v2.0

*   VEML6030 光传感器（Qwiic 连接）

*   BME680 环境传感器（Qwiic 连接）

*   SGP30 空气质量传感器（Qwiic 连接）

*   Qwiic 连接线缆

*   MicroUSB 连接线缆

*   4GB+ MicroSD 卡

*   MicroSD 卡读卡器

如果你不知道这些东西是什么或在哪里购买，别担心——我们将在第一章中解释所有这些。

## 在线资源

本项目的所有代码都可以在 Pragmatic Programmers 网站的本书页面^([[7]](#f_0012.xhtml_FOOTNOTE-7))或这个 GitHub 仓库^([[8]](#f_0012.xhtml_FOOTNOTE-8))中找到。如果你需要关于 Elixir 和 Nerves 的任何帮助，请务必查看 Elixir 论坛，那里有一个充满活力的社区随时准备提供帮助。^([[9]](#f_0012.xhtml_FOOTNOTE-9))

#### 脚注

[[1]](#f_0008.xhtml_FNPTR-1)

[`phoenixframework.org/`](https://phoenixframework.org/)

[[2]](#f_0008.xhtml_FNPTR-2)

[`hex.pm/packages/phoenix_live_view`](https://hex.pm/packages/phoenix_live_view)

[[3]](#f_0008.xhtml_FNPTR-3)

[`www.nerves-project.org/`](https://www.nerves-project.org/)

[[4]](#f_0009.xhtml_FNPTR-4)

[`www.timescale.com/`](https://www.timescale.com/)

[[5]](#f_0009.xhtml_FNPTR-5)

[`grafana.com/`](https://grafana.com/)

[[6]](#f_0010.xhtml_FNPTR-6)

[`pragprog.com/titles/elixir16/programming-elixir-1-6/`](https://pragprog.com/titles/elixir16/programming-elixir-1-6/)

[[7]](#f_0012.xhtml_FNPTR-7)

[`pragprog.com/titles/passweather`](https://pragprog.com/titles/passweather)

[[8]](#f_0012.xhtml_FNPTR-8)

[`github.com/akoutmos/nerves_weather_station`](https://github.com/akoutmos/nerves_weather_station)

[[9]](#f_0012.xhtml_FNPTR-9)

[`elixirforum.com/`](https://elixirforum.com/)



版权所有 © 2022, The Pragmatic Bookshelf.

# 第一章：面向物联网的 Elixir 与 Nerves

在本书中，我们将探索 Elixir 编程语言与 Nerves 物联网平台相结合的能力。为了理解真实的 Nerves 应用程序是如何开发和构建的，我们将构建一个支持网络的物联网气象站。这个由 Nerves 驱动的气象站将能够收集各种传感器数据，然后将这些数据发布到一个轻量级的 Phoenix 后端应用程序，该应用程序将由一个时序数据库支持，以实现高效的数据存储和检索。

正如你将在项目的各个阶段中看到的，能够利用 Linux 内核的力量，使你可以快速迭代，并专注于项目的重要部分——让你的气象站读取传感器数据并通过网络发布。再加上并发、函数式且务实的 Elixir 编程语言的力量，你就拥有了一个强大而简单的、支持网络的嵌入式物联网设备的配方。

![Frank 说：](img/Frank.png)Frank 说：Nerves 与 Linux 有何关系？

区分 Linux 内核与 Linux 系统上所有的库、Shell、实用程序和其他软件非常重要。Nerves 使用 Linux 内核来提供基本的操作服务和设备驱动程序，例如使用 WiFi 或操作摄像头所需的驱动程序。Nerves 配置 Linux 内核，使其在启动时启动 BEAM 和你的应用程序。

由于 OTP 开箱即提供了如此丰富的服务集，通常不需要 Linux 实用程序，Nerves 默认提供精简高效的基础镜像。然而，在无法避免使用 Linux 程序或服务的情况下，Nerves 提供了一种包含这些程序或服务的方法。^([[10]](#f_0019.xhtml_FOOTNOTE-10)) Elixir 和 BEAM 在 Nerves 中始终处于核心地位，但你并不局限于只使用这些技术。

你将从创建一个标准的 Nerves 项目开始气象站传感器集线器应用程序的开发，并将该固件推送到 Raspberry Pi。在将初始固件烧录到设备后，你将着手将其连接到无线网络，以便即使在未连接到开发机器时也能与你的物联网设备通信。接下来，你将学习如何组织你的 Nerves 项目以及通过 I2C 读取传感器数据。在所有传感器连接并获取数据后，你将向你的 Nerves 应用程序添加一个组件，以通过网络发布数据。

一旦你开始开发支持网络的应用程序，Elixir 和 OTP 的主要特性就会迅速凸显出来。由于网络软件通常必须等待远程服务器的响应，因此并发变得至关重要。此外，鉴于复杂的软件更容易崩溃，OTP 能够自我重启的能力变得至关重要。最后，在具有更多更好抽象的高级语言中处理复杂性更容易；Elixir 的函数式编程模型也为提高生产力提供了大量机会。

不过，在深入气象站项目之前，有必要先从高层次讨论一下什么是物联网，以及为什么 Nerves 非常适合物联网领域。

## 为什么选择 Nerves 用于物联网？

物联网的核心在于拥有地理分布的互联计算设备，使其能够执行所需的工作。例如，在汽车行业，物联网设备可能用于通过 GPS 跟踪车辆的位置，使用加速度计检测急刹车事件的发生，甚至从发动机的 ECU（电子控制单元）捕获数据，以查看其在燃油经济性方面的运行情况。所有这些“事物”都可以由物联网设备测量和捕获，然后通过 WiFi、蓝牙、LTE 或 NFC（近场通信）发送到其他系统进行进一步处理或长期存储。

这种从动态环境中捕获和中继数据的需求，跨越了许多行业和领域。物联网设备正被用于制造、供应链和物流、农业、智能家居甚至医疗保健等领域。Nerves 在开发物联网应用程序方面的优势在于，它能够使用消费级可用的硬件（如 Raspberry Pi、BeagleBone 甚至 x86 架构的硬件），而无需从头开始构建一切。

具体来说，Nerves 提供了工具和基础，可以在不到三十分钟内将一个设备从零状态启动并运行一个标准应用程序。许多社区库可用于帮助你配置传感器，而无需编写任何底层代码。能够部署由 Elixir、Nerves 和 OTP 驱动的健壮且容错的物联网设备，可以成为你企业的战略优势，或者如果这是你爱好的驱动力，那纯粹就是乐趣。

正如你将在本书中看到的，Elixir（以及延伸的 Nerves）可以为你提供所需的工具，让你以创纪录的时间启动并运行你的物联网项目！

## 时序传感器集线器

为了体验 Elixir 在物联网环境中的健壮性，你将利用 Nerves 框架及其众多工具来构建一个传感器集线器气象站。物联网传感器集线器将定期收集天气数据，然后将这些数据发布到 Phoenix RESTful API。为了让你能够检索这些天气数据以供后续查看，你的 Phoenix 服务器将把这些传感器天气数据持久化到 PostgreSQL 中。

虽然我们可以为此项目使用 PostgreSQL 的标准安装，但我们的数据性质是时序的，最好利用时序数据库。具体来说，如果我们从一个将时序数据作为一等公民支持的持久化数据存储中查询传感器数据，性能会好得多。幸运的是，一个 PostgreSQL 扩展正好解决了这个问题，它叫做 TimescaleDB。

通过利用 TimescaleDB 扩展，你可以获得使用 PostgreSQL 的所有好处，以及专门处理时序数据的实用程序。在底层，TimescaleDB 扩展将自动按时间对数据进行分区，并允许你像与单个数据库表交互一样与这些数据交互。你与之交互的数据库表也被称为超表，它只是所有时间切片分区的外观。^([[11]](#f_0019.xhtml_FOOTNOTE-11)) 这消除了手动分区表以及在数据库中随着天/周的推移创建新分区的所有管理开销。从 Elixir 的角度来看，鉴于我们仍然与 PostgreSQL 数据库交互，我们所有的数据库交互仍然使用 Ecto 进行。

![Alex 说：](img/Alex.png)Alex 说：按空间分区

除了按时间高效分区数据外，TimescaleDB 还允许你按空间对数据进行分区。这意味着你可以告诉 TimescaleDB 通过额外的维度进一步分区每个超表，以从 TimescaleDB 中提取更多性能。这个额外的维度源自你的表模式，可以是除用于创建超表的时间戳列之外的任何其他列。

当你的数据集非常适合时间和空间分区时，利用空间分区可能很有用，但如果数据集不适合，它也可能降低性能。^([[12]](#f_0019.xhtml_FOOTNOTE-12)) 在物联网应用程序的背景下，按发布数据的设备或按部署了多个设备的地理区域对传入数据进行空间分区可能很有用。



正如你将在本书整个项目开发过程中看到的，将时序数据库与物联网传感器中枢配对使用，是一套非常强大的技术栈。对于这个特定项目，我们将连接到无线局域网，并将测量数据发布到局域网上运行的服务器。虽然在实际场景中，这些物联网设备可能位于远离 WiFi 网络覆盖的偏远地区，但所提出的设置方案非常适合此应用。

如果你有兴趣构建在远程环境中运行的 Nerves 项目，请务必查看`VintageNetMobile`^([[13]](#f_0019.xhtml_FOOTNOTE-13))和`VintageNetQMI`^([[14]](#f_0019.xhtml_FOOTNOTE-14))项目，了解如何利用蜂窝调制解调器从你的嵌入式设备进行通信。

## 架构布局

鉴于本项目包含多个组件（一个时序数据库、一个 Nerves 传感器中枢和一个 Phoenix 后端 API），并且它们都在不同的层级上运行，首先将所有部分及其相互交互方式可视化将大有裨益。让我们来看一下架构图，并分解各个组件将如何协同工作。

![images/arch_diagram.png](img/arch_diagram.png)

在图表的左下角，你会注意到我们有 Nerves 气象站 1、2 和 N 的条目，这表明我们可以根据需要任意扩展或缩减物联网设备集群。在实际应用中，你可能部署了大量的传感器中枢，它们都向你的服务器端应用程序报告数据。因此，Phoenix API 充当了所有物联网设备收集的传感器数据的网关。

在我们的物联网传感器中枢集群和 Phoenix API 之间是一个网络接口。对于本书将要构建的气象站应用，这个网络接口是树莓派内置的 WiFi 天线和我们的家庭局域网。对于生产用途，这个网络接口可以是以太网或 LTE，^([[15]](#f_0019.xhtml_FOOTNOTE-15))具体取决于你的物联网设备部署的位置。

一旦我们的数据从 Nerves 物联网设备通过 HTTP 推送到 Phoenix API，我们的服务器端应用程序就会将这些数据持久化到启用了 TimescaleDB 的 PostgreSQL 实例中。TimescaleDB 之所以适合当前问题，原因之一是它能很好地处理高基数数据。^([[16]](#f_0019.xhtml_FOOTNOTE-16))

| 什么是基数？ |
| --- |
| ![images/aside-icons/info.png](img/info.png) | 基数，就数据库中存储的数据而言，是衡量某个特定字段或列存在多少不同值的指标。例如，如果你使用 UUID 来捕获用户 ID，你将拥有高基数，因为每个用户都有一个唯一的 ID。换句话说，如果你有 50,000 个用户，那么 id 列将有 50,000 个可能的值。另一方面，如果你有一个名为 user_type 的列，例如，它是一个枚举类型，可能的值为 basic、admin 和 super_user，那么 user_type 列的基数就会很低。原因在于，即使你的数据库表中存储了 50,000 个用户，user_type 也只能是三个可能值中的一个。 |

在 Phoenix 应用程序将数据持久化到 PostgreSQL 之后，它对这些数据的职责实际上就结束了。我们或许可以扩展 Phoenix 应用程序，通过 RESTful API 返回这些数据，甚至通过 LiveView SVG 图表展示时序数据。^([[17]](#f_0019.xhtml_FOOTNOTE-17))但本着快速启动运行的精神，我们将依赖强大而简单的数据可视化工具 Grafana。^([[18]](#f_0019.xhtml_FOOTNOTE-18))

Grafana 能够连接到各种各样的数据源，如 Prometheus、^([[19]](#f_0019.xhtml_FOOTNOTE-19))InfluxDB、^([[20]](#f_0019.xhtml_FOOTNOTE-20))甚至 PostgreSQL+TimescaleDB。^([[21]](#f_0019.xhtml_FOOTNOTE-21))这将允许我们托管自己的 Grafana 实例（通过 Docker），然后我们可以与之交互，将所有时序数据在持久化到数据库时进行可视化。

在对所有组件如何组合在一起以及它们如何相互通信有了高层次的理解之后，是时候深入探讨 Nerves 方面的内容，看看你将如何构建你的 Nerves 项目。

## 组织你的 Nerves 项目

在编写任何代码之前，首先理解气象站所需的功能以及我们如何组织项目结构是很重要的。正如你很快会看到的，Nerves 项目有其特殊的组织结构，这使得它对于嵌入式 Elixir 应用程序来说非常方便。

### 规划功能

从根本上说，气象站传感器中枢项目由传感器、REST API 接口和一个管理应用程序生命周期的固件项目组成。让我们更具体一些。以下是我们需要构建的各个功能：

*   每个传感器都需要有自己的`GenServer`，并负责收集其传感器的测量数据。

*   我们联网的树莓派将有一个`GenServer`，它定期从连接的传感器捕获测量数据，并将其发布到我们的 Phoenix REST API。

*   固件项目将负责构建 Nerves 固件，启动所有传感器`GenServer`，以及启动 HTTP 发布器`GenServer`。这将充当粘合剂，将我们所有的依赖项和外部来源的依赖项整合在一起。

让我们更深入地探讨一下我们将如何构建气象站的代码结构。

### 组织项目

如果你以前使用过 Elixir 项目，你可能知道它们通常有两种通用形式。第一种是常规的独立 Elixir 应用程序，另一种是伞形应用程序。前者可用于容纳单个 Elixir 应用程序，其依赖项从外部来源（例如 Hex）拉取。而后者则允许你将多个应用程序全部放在同一个单体仓库中。此外，你还可以在伞形项目中拥有供各个应用程序使用的依赖项。虽然你可以按照上述任一方式组织你的 Nerves 应用程序，但还有一种推荐的组织 Nerves 项目的方法，称为 poncho 项目。

简而言之，poncho 项目提供了一种机会，可以将 Nerves 特定代码与依赖项隔离，保护主要接口，将复杂性一次限制在一个层中，并分离打包和分发的关注点。poncho 项目通过将独立的 Elixir 项目分组在同一个顶级目录结构中来实现这一目标。如果 poncho 项目中的一个 Elixir 应用程序需要引用同样在 poncho 项目中的依赖项，它可以通过在`mix.exs`文件中使用`path: "../adjacent_elixir_app"`关键字列表条目来实现。

这特别有用，因为 poncho 项目中的每个应用程序都可以维护自己的配置文件，并且你可以从专门用于 Nerves 的 poncho 应用程序中烧录固件。这与伞形应用程序形成对比，伞形应用程序中的所有应用程序共享相同的配置文件。

![Frank says:](img/Frank.png)Frank says:Poncho 项目的由来



早期，许多人对在 Nerves 设备上使用 Phoenix 来提供本地管理界面感兴趣。Phoenix 和 Nerves 各自都具有足够的复杂性，将它们组合在同一个项目中颇具挑战。当时，技术问题导致 Elixir 的伞项目无法正常工作，而 Justin Schneck 发现，在一个单体仓库中使用简单的路径依赖效果很好，且易于解释。他为我们早期的一个培训课程创造了“poncho 项目”这个术语，以区别于更知名的伞项目。

话虽如此，让我们看看我们将如何规划项目。以下是我们将遵循的 poncho 项目结构（我们将在下一章开始构建它，但提前了解项目布局会很有用）：

```
└── sensor_hub_poncho
    ├── publisher
    ├── sensor_hub
    └── veml6030
```

顶层文件夹`sensor_hub_poncho`通常将作为你的代码仓库。它本身不是一个 Elixir 项目，因为你将使用普通的`mkdir`命令来创建它，而不是使用`mix new`或`mix nerves.new`。`sensor_hub_poncho`内的每个子项目都是一个常规的 Elixir 应用程序，拥有自己的`config/`目录和`mix.exs`文件。

这里需要注意的是，`sensor_hub`子项目是你的固件项目。固件项目仅处理配置、生命周期管理、依赖关系和粘合代码。因此，当你构建额外功能和项目依赖时，需要将其他子项目添加到`sensor_hub`中。

Poncho 项目通常还有两种类型的依赖项目。硬件依赖项目不需要固件，因为它们通常直接写入硬件接口。这些项目通常完全独立于特定配置。`veml6030`项目就是一个很好的硬件依赖项目示例，因为它只封装了环境光传感器。

第二种依赖项目——硬件无关依赖——更有趣。仔细想想，将尽可能多的代码放在硬件无关层是有意义的，因为在主机上开发通常比在目标设备上工作更高效，因为没有固件更新周期。只要有可能，将代码从硬件依赖移入硬件无关依赖是很重要的。我们的`publisher`子项目将提供 HTTP API 客户端实现，是一个独立项目的绝佳示例。你将构建`publisher`子项目，使其无需与特定硬件特性集成。

固件项目将使用路径依赖连接到依赖项目。^([[22]](#f_0019.xhtml_FOOTNOTE-22)) 例如，`sensor_hub`子项目将在其`mix.exs`文件中对`publisher`和`veml6030`子项目设置路径依赖。我们将在固件项目中完成大部分的配置和依赖管理，并在依赖项目中完成尽可能多的其余项目代码。

在对 Nerves 应用程序的结构有了清晰的认识后，我们需要在执行任何代码之前组装好我们的气象站。让我们了解一下本项目所需的硬件以及组装完成后的样子。

## 组装气象站

要构建我们的物联网传感器集线器，我们需要一些传感器以及将这些传感器连接到开发板的方法。通常，传感器是必须连接到称为分线板的电路板上的微小芯片。这些板超出了本书的范围，但好消息是，我们有许多可用的接口和预制分线板。我们将使用一种名为 Qwiic Connect System 的免焊接连接接口。使用 Qwiic Connect System，我们将能够将 I2C^([[23]](#f_0019.xhtml_FOOTNOTE-23))兼容的传感器连接到我们的 Nerves 物联网设备，并在创纪录的时间内启动运行。

| 什么是 I2C？ |
| --- |
| ![images/aside-icons/info.png](img/info.png) | 集成电路总线（简称 I2C）是一种通信协议，允许我们将多个外部设备连接到一个或多个主机设备。外部设备（在我们的例子中是传感器）可以全部菊花链式连接在一起，并通过同一数据总线与主机设备通信。 |

你可以通过购买一个易于使用的排针 HAT^([[24]](#f_0019.xhtml_FOOTNOTE-24))来设置你的树莓派以支持 Qwiic Connect 传感器，或者如果你更喜欢 DIY，也可以自己将 Qwiic Connect SHIM^([[25]](#f_0019.xhtml_FOOTNOTE-25))焊接到你的树莓派上。你也可以购买一些已经带有 Qwiic Connect 排针的分线板传感器，以便快速组装项目。让我们看看构建气象站需要什么。

### 收集硬件

一家名为 SparkFun 的创客商店是获取传感器的好地方，因此我们将从该网站构建我们的整个项目清单。这些产品来来去去，价格也经常变化，所以一定要货比三家以获得最优惠的价格。我们需要一个树莓派以及一些支持硬件、一个环境传感器、一个空气质量传感器、一个环境光传感器以及使用 Qwiic 接口连接所有设备的方法：

- **带排针的 Raspberry Pi Zero W**^([[26]](#f_0019.xhtml_FOOTNOTE-26))
  这台计算机将作为我们的物联网传感器集线器。你不仅限于使用 Raspberry Pi Zero W，因为 Nerves 支持多种嵌入式设备，但这是目前最具性价比的设备。如果你购买的是预焊好排针的树莓派，那么你可以轻松地将传感器连接到 2x20 排的引脚上。

- **Qwiic pHAT v2.0 for Raspberry Pi**^([[27]](#f_0019.xhtml_FOOTNOTE-27))
  这块板将允许你轻松地将 Qwiic Connect 分线板连接到你的树莓派，并与其他 I2C 设备通信。如前所述，如果你想要更便宜和更 DIY 的方案，可以选择 SparkFun Qwiic SHIM for Raspberry Pi。

- **VEML6030 Light Sensor (Qwiic)**^([[28]](#f_0019.xhtml_FOOTNOTE-28))
  一种可以检测光线并通过称为 I2C 的标准化接口连接到树莓派的设备。

- **BME680 Environmental Sensor**^([[29]](#f_0019.xhtml_FOOTNOTE-29))
  一种用于测量温度、湿度和气压，并通过 I2C 连接到树莓派的传感器。

- **SGP30 Air Quality Sensor**^([[30]](#f_0019.xhtml_FOOTNOTE-30))
  一种用于检测空气质量的传感器，可以与其他传感器链式连接，并通过 I2C 连接到树莓派。

- **Qwiic Connection Cables**^([[31]](#f_0019.xhtml_FOOTNOTE-31))
  如果你的传感器没有附带这些线缆，请购买几根。它们通常不到一美元。

- **MicroUSB connection cables**^([[32]](#f_0019.xhtml_FOOTNOTE-32))
  你需要通过有线连接将树莓派连接到计算机，以配置网络并为设备供电。

- **4GB+ MicroSD card**^([[33]](#f_0019.xhtml_FOOTNOTE-33))
  你需要一张 MicroSD 卡来存储树莓派的 Nerves 固件。任何容量 4GB 或更大的卡都可以。

- **其他 I2C 传感器**^([[34]](#f_0019.xhtml_FOOTNOTE-34))
  你可能还想通过 I2C 连接其他传感器。如果可能，请使用 Qwiic 连接器连接到链上的其他传感器。

### 组装传感器集线器

下图展示了我们将要使用的所有组件。从分线板到 Qwiic 线缆，再到树莓派本身以及 Qwiic Connect HAT，这就是我们捕获环境数据所需的一切。

![images/project_parts.jpg](img/project_parts.jpg)

组装传感器集线器应该感觉就像组装一套乐高积木。Qwiic Connect HAT 应该能很好地滑到树莓派的排针引脚上，从那里你可以将所有分线板菊花链式连接在一起（顺序无关紧要，因为 I2C 不规定任何特定方向），如下图所示。

![images/assembled_project.jpg](img/assembled_project.jpg)



你的气象站已经组装完毕，现在可以开始使用这些传感器并采集天气数据了。

## 动手实践

本章我们讨论了为什么 `Elixir` 和 `Nerves` 是开发物联网应用的绝佳选择，以及我们计划如何利用这些工具来开发一个支持网络连接的气象站。

### 你构建了什么

虽然本章没有深入讲解任何 `Elixir` 和 `Nerves` 代码，但我们讨论了构建项目所需的组件，甚至组装了所有硬件。这为下一章奠定了良好的基础，届时我们将编写所有 `Nerves` 特定的代码，并直接从分线板读取传感器数据。

### 为什么这很重要

本章涵盖的内容非常重要，因为它为我们即将构建的项目奠定了基础，阐明了这些概念如何与现实世界相结合，以及在拥有 `Elixir` 和 `Nerves` 工具箱的情况下，我们未来如何处理类似问题。

### 下一步

在下一章中，我们将直接深入编写驱动设备的代码。我们将把本章涵盖的所有架构相关概念付诸实践，应用到我们的 `Nerves` 传感器中心 poncho 项目中。

#### 脚注

[[10]](#f_0013.xhtml_FNPTR-10)

[`github.com/nerves-project/nerves/blob/main/docs/Customizing%20Systems.md`](https://github.com/nerves-project/nerves/blob/main/docs/Customizing%20Systems.md)

[[11]](#f_0015.xhtml_FNPTR-11)

[`docs.timescale.com/latest/introduction/architecture`](https://docs.timescale.com/latest/introduction/architecture)

[[12]](#f_0015.xhtml_FNPTR-12)

[`docs.timescale.com/timescaledb/latest/how-to-guides/hypertables/best-practices/#space-partitions`](https://docs.timescale.com/timescaledb/latest/how-to-guides/hypertables/best-practices/#space-partitions)

[[13]](#f_0015.xhtml_FNPTR-13)

[`github.com/nerves-networking/vintage_net_mobile`](https://github.com/nerves-networking/vintage_net_mobile)

[[14]](#f_0015.xhtml_FNPTR-14)

[`github.com/nerves-networking/vintage_net_qmi`](https://github.com/nerves-networking/vintage_net_qmi)

[[15]](#f_0016.xhtml_FNPTR-15)

[`github.com/nerves-networking/vintage_net_mobile`](https://github.com/nerves-networking/vintage_net_mobile)

[[16]](#f_0016.xhtml_FNPTR-16)

[`blog.timescale.com/blog/what-is-high-cardinality-how-do-time-series-databases-influxdb-timescaledb-compare`](https://blog.timescale.com/blog/what-is-high-cardinality-how-do-time-series-databases-influxdb-timescaledb-compare)

[[17]](#f_0016.xhtml_FNPTR-17)

[`github.com/mindok/contex`](https://github.com/mindok/contex)

[[18]](#f_0016.xhtml_FNPTR-18)

[`grafana.com/`](https://grafana.com/)

[[19]](#f_0016.xhtml_FNPTR-19)

[`prometheus.io`](https://prometheus.io)

[[20]](#f_0016.xhtml_FNPTR-20)

[`www.influxdata.com`](https://www.influxdata.com)

[[21]](#f_0016.xhtml_FNPTR-21)

[`grafana.com/docs/grafana/latest/datasources/postgres/`](https://grafana.com/docs/grafana/latest/datasources/postgres/)

[[22]](#f_0017.xhtml_FNPTR-22)

[`hexdocs.pm/mix/Mix.Tasks.Deps.html`](https://hexdocs.pm/mix/Mix.Tasks.Deps.html)

[[23]](#f_0018.xhtml_FNPTR-23)

[`learn.sparkfun.com/tutorials/i2c/all`](https://learn.sparkfun.com/tutorials/i2c/all)

[[24]](#f_0018.xhtml_FNPTR-24)

[`www.sparkfun.com/products/15945`](https://www.sparkfun.com/products/15945)

[[25]](#f_0018.xhtml_FNPTR-25)

[`www.sparkfun.com/products/15794`](https://www.sparkfun.com/products/15794)

[[26]](#f_0018.xhtml_FNPTR-26)

[`www.sparkfun.com/products/15470`](https://www.sparkfun.com/products/15470)

[[27]](#f_0018.xhtml_FNPTR-27)

[`www.sparkfun.com/products/15945`](https://www.sparkfun.com/products/15945)

[[28]](#f_0018.xhtml_FNPTR-28)

[`www.sparkfun.com/products/15436`](https://www.sparkfun.com/products/15436)

[[29]](#f_0018.xhtml_FNPTR-29)

[`www.sparkfun.com/products/16466`](https://www.sparkfun.com/products/16466)

[[30]](#f_0018.xhtml_FNPTR-30)

[`www.sparkfun.com/products/16531`](https://www.sparkfun.com/products/16531)

[[31]](#f_0018.xhtml_FNPTR-31)

[`www.sparkfun.com/products/14426`](https://www.sparkfun.com/products/14426)

[[32]](#f_0018.xhtml_FNPTR-32)

[`www.sparkfun.com/products/10215`](https://www.sparkfun.com/products/10215)

[[33]](#f_0018.xhtml_FNPTR-33)

[`www.sparkfun.com/products/15051`](https://www.sparkfun.com/products/15051)

[[34]](#f_0018.xhtml_FNPTR-34)

[`www.sparkfun.com/qwiic`](https://www.sparkfun.com/qwiic)

版权所有 © 2022, The Pragmatic Bookshelf.

# 第 2 章

无线读取传感器数据

现在我们已经清楚地了解了要构建什么以及如何着手解决问题，让我们从创建一个全新的 `Nerves` 项目开始，并连接到我们的家庭无线网络。

## 创建支持网络的传感器中心项目

为了启动项目，我们将首先生成一个新的 `Nerves` 项目，然后将固件烧录到设备上，最后通过 `SSH` 连接到设备。一旦通过 `SSH` 连接到设备，我们就能配置网络设置。

| 安装 Nerves 项目生成器 |

| --- |

| ![images/aside-icons/info.png](img/info.png) | 在使用 `Nerves` 项目生成器和 `Nerves` CLI 工具之前，你需要确保你的工作站已正确设置。请务必访问 `HexDocs` 上的安装说明，为你的特定平台（MacOS、Linux 或 Windows）安装所有必要的组件。^([[35]](#f_0024.xhtml_FOOTNOTE-35)) |

一旦你准备好了 `Nerves` 工具，我们将首先创建一个顶层目录来存放我们的 poncho 项目。之后，我们将进入该顶层 poncho 目录，并创建一个新的 `Nerves` 项目，正如我们在前一章中讨论的那样：

```
$ mkdir sensor_hub_poncho

$ cd sensor_hub_poncho
$ mix nerves.new sensor_hub
  * creating sensor_hub/config/config.exs
  * creating sensor_hub/config/host.exs
  * creating sensor_hub/config/target.exs
  * creating ...

  Your Nerves project was created successfully.

  ...
```

对于接下来的一系列命令，你需要告诉 `Nerves` 你正在操作的“目标”是什么。换句话说，`Nerves` 需要知道它正在为哪个平台构建固件。在本书中，我们将使用 `Raspberry Pi 0 Wireless`，但如果你碰巧拥有其他 `Raspberry Pi` 型号甚至 `BeagleBone`，请务必查看支持的目标列表。^([[36]](#f_0024.xhtml_FOOTNOTE-36))

由于你将连续执行几个命令，在终端会话期间导出目标环境变量会更容易。此外，你还需要将 `MicroSD` 卡插入工作站，以便将你的第一个 `Nerves` 固件烧录到 `MicroSD` 卡上（如果工作站连接了多张 `MicroSD` 卡，请确保在 `mix burn` 步骤中使用正确的 `MicroSD` 卡）。

```
$ cd sensor_hub
$ export MIX_TARGET=rpi0

$ mix deps.get
...

$ mix firmware
...

$ mix burn
==> nerves
==> sensor_hub

Nerves environment
MIX_TARGET: rpi0
MIX_ENV: dev

Use 14.84 GiB memory card found at /dev/rdisk2? [Yn] y
100% [====================================] 33.32 MB in / 35.76 MB out
Success!
Elapsed time: 4.765 s
```

| 设置设备 SSH 密钥 |

| --- |




| ![images/aside-icons/info.png](img/info.png) | 当你尝试将固件烧录到你的树莓派时，可能会遇到一个关于缺少 SSH 公钥的错误：

&#124; ​  &#124; ** (Mix) No SSH public keys found in ~/.ssh. An ssh authorized ... &#124;

&#124; ​  &#124; log into the Nerves device and update firmware on it using ssh. &#124;

&#124; ​  &#124; See your project's config.exs for this error message. &#124;

请务必按照 Nerves 文档中的说明来设置你的 SSH 密钥。^([[37]](#f_0024.xhtml_FOOTNOTE-37)) |

就这样，你已经将一个基于 Erlang 的超精简固件烧录到了 MicroSD 卡上，其中包含了你的原生 Elixir Nerves 应用程序！现在，你可以将 MicroSD 卡插入树莓派，并在启动后通过 SSH 连接到它（你可以保持传感器集线器按照第 1 章末尾的样子组装好）。请确保你使用的是 USB 数据线，而不是仅供电的电源线：

| ​  | ​$ ​​**ssh**​​ ​​**nerves.local**​ |

| ​  | ​...​ |

| ​  |  |

| ​  | iex(1)> hostname() |

| ​  | "nerves-dc74" |

| ​  |  |

| ​  | iex(2)> exit() |

| ​  | Connection to nerves.local closed. |

一旦你知道了 Nerves 设备的主机名，你也可以通过其名称进行 SSH 连接。例如，你可以运行 `ssh nerves-dc74.local` 而不是 `ssh nerves.local` 来连接到 Nerves 设备（请务必将 `nerves-dc74.local` 替换为你设备的实际主机名）。

另外请注意，务必将 USB 线从你的工作站连接到标有 USB 的端口，而不是 PWR IN 端口。原因是标有 USB 的端口允许你与树莓派建立虚拟以太网网络连接，这正是你能够通过 SSH 连接到树莓派的方式。第一张图片 突出显示了你应该使用哪个 MicroUSB 端口连接到你的设备以启用虚拟以太网连接：

![images/rasp_pi_closeup.jpg](img/rasp_pi_closeup.jpg)

如果你能够 SSH 连接到设备，那么现在应该已经准备就绪并运行了！如果你想终止你的 IEx 会话，可以运行 `exit()` 函数，如第二张图片所示。

![images/fully_hookedup_laptop.jpg](img/fully_hookedup_laptop.jpg)

现在，让我们开始了解 Nerves 设备上的网络以及如何配置我们的无线网络接口。

## 连接到网络

如前所述，你已经通过 USB 线缆的有线连接与你的项目建立了网络连接。通过 Shell 连接到树莓派以及更新固件都使用这个 USB 网络。让我们看看使 USB 网络成为可能的配置。打开 `sensor_hub/config/target.exs`：

| ​  | config ​*:vintage_net*​, |

| ​  | ​*regulatory_domain:*​ ​*"*​​*US"*​, |

| ​  | ​*config:*​ [ |

| ​  | {​*"*​​*usb0"*​, %{​*type:*​ VintageNetDirect}}, |

| ​  | {​*"*​​*eth0"*​, |

| ​  | %{ |

| ​  | ​*type:*​ VintageNetEthernet, |

| ​  | ​*ipv4:*​ %{​*method:*​ ​*:dhcp*​} |

| ​  | }}, |

| ​  | {​*"*​​*wlan0"*​, %{​*type:*​ VintageNetWiFi}} |

| ​  | ] |

此配置条目建立了与你项目相关的所有网络需求的配置。这里值得关注的行是 `{"usb0", %{type: VintageNetDirect}}`。名称 `usb0` 很重要，因为它是 Linux 内核用于访问虚拟 USB 以太网的网络接口名称。第一个元组中的第二个值是一个配置映射，VintageNet^([[38]](#f_0024.xhtml_FOOTNOTE-38)) 在底层使用它来配置该特定网络接口。`VintageNetDirect` 模块配置了通过 `usb0` 的直接连接。虽然它接受额外的选项，但默认值对于像我们正在使用的这种点对点以太网链路来说效果很好。

### 配置无线网络

随着我们项目的演进，我们希望摆脱使用 USB 线缆进行网络连接，转而利用 WiFi。这将使我们能够将树莓派 Zero W 插入 USB 墙壁电源适配器或电池组，并与我们的工作站断开连接运行。你可以在树莓派上创建一个新的接入点（即树莓派托管自己的 WiFi 网络），或者连接到现有的接入点。

我们将采取第二种选项，连接到现有的接入点。如果你愿意，你可以直接在 `target.exs` 配置文件中配置网络连接。虽然这种方法可行，但在将该配置文件纳入源代码管理时需要小心。相反，我们将采取另一种方法——我们将通过 Shell 连接到树莓派并建立一个持久连接。

在设置我们的无线网络接口之前，我们应该再做一件事。如果我们希望设备访问互联网，我们需要在 `mix.exs` 的 `extra_applications` 列表中添加 `:inets`。然后，导出 `MIX_TARGET=rpi0` 环境变量，调用 `mix firmware` 和 `mix upload`。这个新的 `mix upload` 命令将通过 SSH 对 Nerves 设备上的固件执行升级。现在，是时候配置无线网络以充分利用树莓派的无线适配器了。

### 构建持久的无线配置

要连接到无线接入点，你需要指定一个配置，可以在 `target.exs` 中指定，也可以通过远程 IEx 使用 `VintageNet` 来指定。为了将配置排除在源代码管理之外，让我们通过 Shell 连接到树莓派来添加它。将你的树莓派通过 USB 线连接好，然后通过 Shell 连接到你的系统：

| ​  | ssh nerves.local |

| ​  | ... |

| ​  |  |

| ​  | ​iex(1)>​ VintageNet.configure(​*"*​​*wlan0"*​, %{ |

| ​  | ​...(1)>​ ​*type:*​ VintageNetWiFi, |

| ​  | ​...(1)>​ ​*vintage_net_wifi:*​ %{ |

| ​  | ​...(1)>​ ​*networks:*​ [%{ |

| ​  | ​...(1)>​ ​*key_mgmt:*​ ​*:wpa_psk*​, |

| ​  | ​...(1)>​ ​*ssid:*​ ​*"*​​*<YOUR NETWORK NAME>"*​, |

| ​  | ​...(1)>​ ​*psk:*​ ​*"*​​*<YOUR WIRELESS PASSWORD>"*​ |

| ​  | ​...(1)>​ }] |

| ​  | ​...(1)>​ }, |

| ​  | ​...(1)>​ ​*ipv4:*​ %{​*method:*​ ​*:dhcp*​} |

| ​  | ​...(1)>​ }) |

| ​  | :ok |

在我们通过 Shell 连接到设备并配置网络后，`VintageNet` 会自动将该配置保存到树莓派上的持久存储中。或者，你可以使用采用以下形式的简写 API：

| ​  | ​iex>​ VintageNetWiFi.quick_configure(​*"*​​*<NETWORK NAME>"*​, ​*"*​​*<WIRELESS PASSWORD>"*​) |

无论采用哪种方法，我们都可以利用 IEx 来确保文件在设备上：

| ​  | ​iex>​ ls ​*"*​​*/data/vintage_net/wlan0"*​ |

| ​  | /data/vintage_net/wlan0 |

我们即将让设备与工作站解耦。我们现在需要做的就是将 USB 线从 USB 端口断开，然后将其连接到树莓派上的另一个 MicroUSB 端口（标有 PWR IN 的那个）。下图突出了你应该仅用于为设备供电的 MicroUSB 端口：

![images/rasp_pi_closeup_pwr_in.jpg](img/rasp_pi_closeup_pwr_in.jpg)

通过该 MicroUSB 端口仅为设备供电，我们将能够检查无线网络是否配置正确。你可以将 USB 线的另一端重新插入计算机以提供电源，也可以使用 USB 电源适配器。给树莓派大约一分钟左右的时间启动后，你应该能够通过在终端中运行 `ssh nerves.local` 来远程 Shell 连接回树莓派。连接到 Nerves 设备后，运行以下命令以确保你具有互联网连接：

| ​  | ​iex(1)>​ ping ​*"*​​*akoutmos.com"*​ |

| ​  | Press enter to stop |

| ​  | Response from akoutmos.com (52.73.87.228): time=31.992ms |

| ​  | Response from akoutmos.com (52.73.87.228): time=35.048ms |

| ​  | ctrl-c |

太棒了！我们已经连接到无线网络并接入了互联网。现在，输入此命令以获取有关连接的信息：

| ​  | ​iex(1)>​ VintageNet.info() |

| ​  | VintageNet 0.9.3 |

| ​  |  |





| ​  | 所有接口：["lo", "usb0", "wlan0"] |

| ​  | 可用接口：["wlan0"] |

| ​  |  |

| ​  | 接口 eth0 |

| ​  | ... |

| ​  |  |

| ​  | 接口 usb0 |

| ​  | ... |

| ​  |  |

| ​  | 接口 wlan0 |

| ​  | 类型：VintageNetWiFi |

| ​  | 存在：true |

| ​  | 状态：:configured (28.7 s) |

| ​  | 连接：:internet (21.2 s) |

| ​  | 地址：192.168.1.52/24, fe80::ba27:ebff:fecb:8921/64 |

| ​  | 配置： |

| ​  | %{ |

| ​  | ipv4: %{method: :dhcp}, |

| ​  | type: VintageNetWiFi, |

| ​  | vintage_net_wifi: %{ |

| ​  | networks: [ |

| ​  | %{ |

| ​  | key_mgmt: :wpa_psk, |

| ​  | mode: :infrastructure, |

| ​  | psk: "....", |

| ​  | ssid: "<YOUR NETWORK NAME>" |

| ​  | } |

| ​  | ] |

| ​  | } |

| ​  | } |

正如你从 `wlan0` 条目所见，它存在，拥有一个 IP 地址，并且已连接。既然你知道 IP 地址是 `192.168.1.52`，你甚至可以从你的主机 ping 它。如果你遇到任何问题，务必查看通过 `h Toolshed` 提供的工具，以便调试你的网络连接问题。现在我们的设备已连接到无线网络，是时候开始从我们的传感器阵列读取数据了。

## 捕获传感器数据

我们将要使用的接口是 Inter Integrated Circuit Protocol，简称 `I2C`。它是一种用于连接两个集成电路的协议。该标准是一种通信总线，意味着你可以用它来连接多个设备。你可以有一个控制器连接到多个外设，就像我们将要做的那样，甚至可以有多个控制器连接到多个外设，这在构建更复杂的电路时非常方便。

广义上，该协议使用系统时钟和电压在设备之间发送值。每个 `I2C` 设备都有一个地址，我们通常会发送一个请求并接收一个响应。我们将阅读规格说明书，以确切了解与光传感器交互需要哪些值。

让我们下载规格说明书，看看它说了什么。

### 阅读规格说明书

如果你仔细观察我们的光传感器板，你会看到底层的传感器是 `VEML6030` 环境光传感器。芯片制造商有两份重要的 PDF，一份规格说明书^([[39]](#f_0024.xhtml_FOOTNOTE-39))和一份应用指南，^([[40]](#f_0024.xhtml_FOOTNOTE-40))定义了如何与传感器交互。我们需要的所有细节都在那里，但信息量很大，如果你不是每天与硬件打交道，其中一些可能会令人困惑。Sparkfun 也有一份指南，^([[41]](#f_0024.xhtml_FOOTNOTE-41))包含了我们连接它所需的大部分信息。

我们将使用十六进制表示值，因为这样处理传感器所需的各种字节和位更容易。在 Elixir 中，十六进制值以 `0xff` 的形式书写。传感器的地址是 `0x48`。它还有一个可以配置的中断功能，但我们不会使用它。如果我们愿意，我们可以在传感器检测到高于或低于某个阈值的水平时触发中断。

相反，我们感兴趣的是从传感器读取值并将其报告给我们的 Phoenix API 服务器。传感器支持各种灵敏度，称为增益。可能的值是 `1`、`2`、`1/8` 和 `1/4`，根据 Sparkfun 指南的建议，我们将使用相当低的设置 `1/4`。

传感器还需要一个积分时间设置。权衡是更高的时间需要更长的时间，但允许你测量更暗的光水平。可能的值是 `800`、`400`、`200`、`100`、`50` 和 `25`。我们将使用 `100`。这意味着我们需要在读数之间等待至少十分之一秒。

记住，我们得到的读数将具有几种不同的分辨率，这意味着我们得到的传感器值必须考虑该分辨率。在规格说明书^([[42]](#f_0024.xhtml_FOOTNOTE-42))和 Sparkfun 指南中都有一个转换表。^([[43]](#f_0024.xhtml_FOOTNOTE-43))

请将你的规格说明书放在手边，因为是时候使用它们来与设备交互了。

### 通过 Circuits.I2C 获取传感器数据

现在，是时候启动 Raspberry Pi 并稍微更新我们的代码了。你可能已经注意到，每当你的设备通电时，所有连接的传感器都有一个明亮的红色 LED 灯亮起。如果你阅读 LED 正上方的标签，你会看到它标记为 `PWR`。这让我们知道传感器正在运行，并准备好与我们的 Raspberry Pi 接口。如果一切正确组装，你的气象站在通电时应该看起来像这样：

![images/sensors_power_on.jpg](img/sensors_power_on.jpg)

让我们打开 `mix.exs` 并为我们的项目添加一个额外的依赖项。这个依赖项允许我们与 `I2C` 传感器接口，并由 Elixir Circuits GitHub 组织维护。^([[44]](#f_0024.xhtml_FOOTNOTE-44)) 我们需要做的就是将以下内容添加到我们的 `sensor_hub/mix.exs` 文件中：

```elixir
defp deps do
  [
    # Dependencies for all targets
    ...
    {:circuits_i2c, "~> 0.3.8"},

    # Dependencies for all targets except :host
    ...

    # Dependencies for specific targets
    ...
  ]
end
```

有了这个，在你的终端中运行以下命令，以便你可以获取新的依赖项，创建新的固件，将新固件上传到你的 Raspberry Pi，最后，在设备重启后连接到设备（确保你在 `sensor_hub` poncho 项目中，并且 `MIX_TARGET=rpi0` 已导出）：

```bash
$ mix deps.get
...

$ mix firmware
...

$ mix upload
...

$ ssh nerves.local
...
```

现在我们已经连接到设备（SSH 进入设备可能需要一分钟，因为新固件正在替换旧固件），让我们为 `Circuits.I2C` 库设置别名，并查看连接了哪些设备：

```elixir
iex(1)> alias Circuits.I2C
Circuits.I2C

iex(2)> I2C.detect_devices()
Devices on I2C bus "i2c-1":
 * 72 (0x48)
 * 88 (0x58)
 * 119 (0x77)

3 devices detected on 1 I2C buses
```

太好了。你会注意到有三个设备连接到 `I2C` 总线（每个传感器一个条目）。让我们从 `IEx` REPL 中操作 `VEML6030` 环境光传感器（即设备 `0x48`），看看我们是否能提取测量读数。

一个常见的 `I2C` 模式是写入设备和寄存器，然后读取返回的值。Elixir Circuits 库将这种写/读模式包装在单个函数调用中。读取默认设置将展示该模式的工作原理。`write_read!/4` 函数接受一个 `i2c` 引用、一个设备地址、一个寄存器和要读取的字节数。结果将以 16 位值的形式返回，最低有效字节在前（也称为小端序）。由于典型的 Elixir 返回最高有效字节在前（大端序），我们需要调整结果。让我们使用命令获取寄存器 `0`，看看它的值是多少：

```elixir
iex(1)> alias Circuits.I2C
Circuits.I2C

iex(2)> sensor = 0x48
72

iex(3)> command = <<0>>
<<0>>

iex(4)> byte_size = 2
2

iex(5)> {:ok, i2c_ref} = I2C.open("i2c-1")
{:ok, #Reference<0.1635386997.268828675.62058>}

iex(6)> <<value::little-16>> = I2C.write_read!(i2c_ref, sensor, command, 2)
<<1, 0>>

iex(7)> value |> inspect(base: :binary)
"0b1"
```




我们首先设置几个在整个 REPL 会话中使用的常量。然后，我们从支持 I2C 的光传感器获取一个值，最后将该值转换为二进制，以便更容易与规格表进行比较。如你所见，`ob1`的值表示设备已关闭。

让我们来修复这个问题。

规格表告诉我们，需要将第 11 位和第 12 位设置为`0b11`来设置增益。积分时间设置在第 6 位到第 9 位，我们需要将这些位全部设置为`0`。这很方便。我们还需要将第 0 位设置为`0`以启动设备。我们可以使用`0bxxxx`语法的 16 位二进制数来设置该值，然后写入寄存器`0`以打开传感器，如下所示：

```
iex(8)> config = 0b0001100000000000
6144

iex(9)> Circuits.I2C.write(i2c_ref, sensor, <<0, config::little-16>>)
:ok

iex(10)> <<value::little-16>> = I2C.write_read!(i2c_ref, sensor, command, 2)
<<0, 24>>

iex(11)> value |> inspect(*base:* *:binary*)
"0b1100000000000"
```

我们通过使用规格表上的位来构建一个 16 位数字来指定传感器。我们得到一个`:ok`，然后读取寄存器并得到相同的数字。它已打开，并且配置正如我们所期望的那样。

完成这些后，我们的传感器就可以使用了。规格表说明光读数在寄存器`4`中，所以让我们读取该值：

```
iex(12)> light_reading = 4
4

iex(13)> <<value::little-16>> =
...(13)> Circuits.I2C.write_read!(i2c_ref, sensor, <<light_reading>>, 2)

iex(14)> value
440
```

我们得到了一个值。现在，用手盖住传感器，让光线变少，看看值是否变低：

```
iex(15)> <<value::little-16>> =
...(15)> Circuits.I2C.write_read!(i2c_ref, sensor, <<light_reading>>, 2)

iex(16)> value
40
```

值变低了，所以传感器按预期工作！但这些数字意味着什么？事实证明，我们需要根据设置应用一个转换因子。如果你阅读标题为“将 ALS 测量结果转换为十进制值”的应用指南，你会发现一个用于转换为流明（一种粗略的光测量单位）的因子。在某些情况下，例如通过有色玻璃或非常明亮的灯光工作时，你需要应用一个校正公式，但粗略的值完全符合我们的目的。我们的转换因子是`0.2304`。让我们在 IEx 会话中编写一个快速函数来读取、提取值并将测量值转换为流明：

```
iex(17)> measure_light = fn i2c, address ->
...(17)>   <<value::little-16>> = I2C.write_read!(i2c, address, <<4>>, 2)
...(17)>   value * 0.2304
...(17)> end
#Function<43.97283095/2 in :erl_eval.expr/5>

iex(16)> measure_light.(i2c_ref, sensor)
57.6
```

这个函数将我们目前积累的数据整合成一个方便的函数。现在，带着你的家人或同事在房子里走动，在各种位置尝试你的传感器：

```
iex(18)> IO.puts("*In the shade: #{measure_light.(i2c_ref, sensor)}")
In the shade: 64.512
:ok

iex(19)> IO.puts("*In the sunlight: #{measure_light.(i2c_ref, sensor)}")
In the sunlight: 5339.9808
:ok

iex(20)> IO.puts("*In the closet: #{measure_light.(i2c_ref, sensor)}")
In the closet: 1.3824
:ok
```

太棒了！传感器根据周围环境报告了相当广泛和敏感的响应。现在我们有了一个可用于集线器的传感器。这是一个良好的开端，你还有一个第二个传感器可以尝试。是时候应用这些技术了。

## 轮到你了

在本章中，你了解了为什么 Elixir 和 Nerves 为创建支持网络的物联网设备提供了出色的平台。通过利用提供的 Nerves 网络工具，你能够连接到你的设备，远程推送固件更新，并读取实时传感器数据。所有这些都得益于 Elixir 和 Nerves 为我们提供的坚实基础。这使我们能够专注于问题的核心，而不是担心底层细节。

### 你构建了什么

你使用 Nerves 的`mix nerves.new`命令在应用程序中创建了第一个 poncho 项目。通过新创建的项目，你能够将固件烧录到设备上，并通过 USB 电缆的默认有线连接 SSH 进入它。通过一个活跃的 IEx REPL 会话，你能够运行一些命令并建立无线连接。得益于 Nerves VintageNet 工具，你的网络配置被自动保存，这样每当设备重启时，它都可以连接到无线网络，而无需你进行任何手动干预。

Nerves 中的传感器通常使用 I2C 接口，并且访问它们的接口差异很大。使用它们的典型模型是写入一个寄存器以发出命令，并从另一个寄存器读取作为响应。`Circuits.I2C`库提供了一些函数来简化这个过程，正如你在光传感器中看到的那样。

### 为什么重要

这是你第一次使用 Nerves 和我们的 Raspberry Pi 让一切运行起来。通过少量的配置和一些初始设置，你朝着环境传感器集线器的最终目标取得了很大进展。这里的重要收获是，你现在建立了一个开发工作流程，你可以在工作站上进行代码更改，然后通过无线网络将更新的固件刷入你的设备。这是 Elixir 和 Nerves 的主要优势之一，你可以快速构建和测试你的设备，而无需太多繁琐的步骤。

### 下一步

本章为你准备了下一章的工作，你将在其中构建核心和边界层，以便设置你的传感器集线器将指标发布到你的 Phoenix API 服务器。你还将设置其余的传感器，以便使用你的 Nerves 驱动的 Raspberry Pi 获得环境的全面视图。

#### 脚注

[[35]](#f_0021.xhtml_FNPTR-35)
[`hexdocs.pm/nerves/installation.html`](https://hexdocs.pm/nerves/installation.html)

[[36]](#f_0021.xhtml_FNPTR-36)
[`hexdocs.pm/nerves/targets.html#supported-targets-and-systems`](https://hexdocs.pm/nerves/targets.html#supported-targets-and-systems)

[[37]](#f_0021.xhtml_FNPTR-37)
[`hexdocs.pm/nerves_firmware_ssh/readme.html#device-keys`](https://hexdocs.pm/nerves_firmware_ssh/readme.html#device-keys)

[[38]](#f_0022.xhtml_FNPTR-38)
[`github.com/nerves-networking/vintage_net`](https://github.com/nerves-networking/vintage_net)

[[39]](#f_0023.xhtml_FNPTR-39)
[`www.vishay.com/docs/84366/veml6030.pdf`](https://www.vishay.com/docs/84366/veml6030.pdf)

[[40]](#f_0023.xhtml_FNPTR-40)
[`www.vishay.com/docs/84367/designingveml6030.pdf`](https://www.vishay.com/docs/84367/designingveml6030.pdf)

[[41]](#f_0023.xhtml_FNPTR-41)
[`learn.sparkfun.com/tutorials/qwiic-ambient-light-sensor-veml6030-hookup-guide`](https://learn.sparkfun.com/tutorials/qwiic-ambient-light-sensor-veml6030-hookup-guide)

[[42]](#f_0023.xhtml_FNPTR-42)
[`www.vishay.com/docs/84366/veml6030.pdf`](https://www.vishay.com/docs/84366/veml6030.pdf)

[[43]](#f_0023.xhtml_FNPTR-43)
[`learn.sparkfun.com/tutorials/qwiic-ambient-light-sensor-veml6030-hookup-guide`](https://learn.sparkfun.com/tutorials/qwiic-ambient-light-sensor-veml6030-hookup-guide)

[[44]](#f_0023.xhtml_FNPTR-44)
[`github.com/elixir-circuits/circuits_i2c`](https://github.com/elixir-circuits/circuits_i2c)

版权所有 © 2022, The Pragmatic Bookshelf.

# 第 3 章



## 聚合传感器数据

既然我们已经建立了高效的开发工作流程，现在是时候将我们的项目提升到生产级状态了。虽然通过无线网络连接到我们的 Nerves 设备是验证一切是否按预期工作的好方法，但我们的目标是让设备能够自主工作，以便在设备开机时自动聚合和发布传感器数据。为此，我们需要将每个传感器封装在自己的 `GenServer`^([[45]](#f_0029.xhtml_FOOTNOTE-45)) 中，并将其添加到我们的应用程序监督树中。这样，我们就可以利用 Erlang 和 OTP 的容错性和可靠性特性来构建我们的物联网气象站。

### 将传感器封装在 GenServer 中

从上一章中，你已经知道 `VEML6030` 传感器与 `Circuits.I2C` 接口配合良好，你可以通过编写 I2C 命令和读取响应来与之交互。虽然用户可以直接从 I2C 调用传感器，但如果能让他们免于处理许多繁琐的 I2C 细节会更好。规格说明书中有许多细节，例如配置设置和转换系数，我们的用户不应该需要知道这些。

虽然我们可以将 `GenServer` 封装器直接放在 `sensor_hub` 项目中，但为了更好的架构，我们应该利用 poncho 项目结构，将其拆分为一个独立的项目。然后，我们可以利用 Mix 解析路径依赖的能力，直接从我们的 `sensor_hub` 固件项目中使用我们的 `veml6030` 项目。

话虽如此，让我们来构建一个精简的 `GenServer` 封装器。以后，如果有需要并且我们积累了足够的功能，可以将其提取为一个发布的 Hex 包，以便社区可以共享该项目的成本和收益。

导航到 `sensor_hub_poncho` 目录并创建一个新项目：

```
$ mix new veml6030
```

```
$ cd veml6030
```

项目创建后，更新 `veml6030` 子项目中的 `mix.exs` 文件，使其具有以下依赖项（鉴于我们需要与 I2C 传感器通信，我们将需要 `Circuits.I2C` 库）：

```elixir
defp deps do
  [
    {:circuits_i2c, "~> 0.3.8"}
  ]
end
```

`veml6030` 子项目将是一个基础依赖项目。`VEML6030` `GenServer` 的监督将在 `sensor_hub` 固件项目中进行，该项目负责启动和配置这些依赖项。

由于这个项目比较复杂，我们将从开发简单且可预测的地方开始编写代码。我们将在核心层实现项目中最困难的部分，即为传感器构建命令的层。

#### 根据规格说明书构建核心

典型的硬件项目大部分工作都致力于以各种配置移动比特和字节。Elixir 位字符串可以轻松完成此类任务。使用我们的光传感器最困难的部分是发送一个代表我们想要读取的数据配置的命令。其他所有内容基本上都是通过 I2C 发送和接收简单的一字节命令并读取结果。

![Bruce 说：](img/Bruce.png)Bruce 说：构造 |> 归约 |> 转换

CRC 是一种思考组合函数的方式，它类似于 Elixir 管道。管道头部的构造器将方便的输入转换为中心类型，便于后续处理。管道中间的归约器执行少量工作。管道末端的转换器将中心数据类型转换为便于使用的数据。更多信息请参阅此博客文章。^([[46]](#f_0029.xhtml_FOOTNOTE-46))

让我们创建一个位于 `lib/veml6030/config.ex` 的文件，它代表一个抽象配置。在其中，你将构建一个构造器来构建各个组件，以及一个转换器来转换为最终要发送的配置命令。创建配置后，你永远不会更改它，因此不需要归约器。

让我们从创建 `lib/veml6030/config.ex` 文件开始，一次添加一部分内容。将以下内容添加到 `lib/veml6030/config.ex`：

```elixir
defmodule VEML6030.Config do
  defstruct [
    gain: :gain_1_4th,
    int_time: :it_100_ms,
    shutdown: false,
    interrupt: false
  ]

  def new, do: struct(__MODULE__)
  def new(opts), do: struct(__MODULE__, opts)
end
```

这个新的 `VEML6030.Config` 模块将包含配置设置，包括通过 `:int_time` 设置积分时间，通过 `:gain` 设置增益。我们还在结构体中包含了关机和中断设置，因为这些功能可以通过 I2C 支持。

构造器完成后，让我们继续转换器。它将使用位字符串和小型自定义函数，这些函数直接从规格说明书中插入各个值，如下所示：

```elixir
defmodule VEML6030.Config do
  ...

  def to_integer(config) do
    reserved = 0
    persistence_protect = 0

    <<integer::16>> = <<
      reserved::3,
      gain(config.gain)::2,
      reserved::1,
      int_time(config.int_time)::4,
      persistence_protect::2,
      reserved::2,
      interrupt(config.interrupt)::1,
      shutdown(config.shutdown)::1
    >>

    integer
  end
end
```

这就是命令的整体格式。你可以看到它直接转换为规格说明书，这让我们很高兴。现在我们将使用模式匹配构建简短的函数来处理每个设置，如下所示：

```elixir
defmodule VEML6030.Config do
  ...

  defp gain(:gain_1x), do: 0b0
  defp gain(:gain_2x), do: 0b01
  defp gain(:gain_1_8th), do: 0b10
  defp gain(:gain_1_4th), do: 0b11
  defp gain(:gain_default), do: 0b11

  defp int_time(:it_25_ms), do: 0b1100
  defp int_time(:it_50_ms), do: 0b1000
  defp int_time(:it_100_ms), do: 0b0000
  defp int_time(:it_200_ms), do: 0b0001
  defp int_time(:it_400_ms), do: 0b0010
  defp int_time(:it_800_ms), do: 0b0011
  defp int_time(:it_default), do: 0b0000

  defp shutdown(true), do: 1
  defp shutdown(_), do: 0

  defp interrupt(true), do: 1
  defp interrupt(_), do: 0
end
```

这些小函数非常简单。每个函数都将一个配置设置转换为规格说明书中触发命令的位。剩下的就是一个转换系数，用户将将其应用于每次测量。由于转换系数基于配置，我们将把它放在模块属性中并在配置中进行转换，如下所示：

```elixir
defmodule VEML6030.Config do
  # 这个流明系数映射还有更多内容。完整列表请参见
  # https://github.com/akoutmos/nerves_weather_station 仓库中的
  # nerves_code/veml6030/lib/veml6030/config.ex 文件。
  @to_lumens_factor %{
    {:it_800_ms, :gain_2x} => 0.0036,
    {:it_800_ms, :gain_1x} => 0.0072,
    {:it_800_ms, :gain_1_4th} => 0.0288,
    {:it_800_ms, :gain_1_8th} => 0.0576,
    ...
  }

  def to_lumens(config, measurement) do
    @to_lumens_factor[{config.int_time, config.gain}] * measurement
  end
end
```



这张表格相当长，因此我们省略了大部分内容。如果你想查看完整表格，请查看评论中的 GitHub 项目。让我们在主机开发机器上通过运行 `iex -S mix` 进行快速测试：

| ​ | `iex(1) ▶ VEML6030.Config.new()` |
| --- | --- |
| ​ | `%VEML6030.Config{` |
| ​ | `gain: :gain_1_4th,` |
| ​ | `int_time: :it_100_ms,` |
| ​ | `interrupt: false,` |
| ​ | `shutdown: false` |
| ​ | `}` |
| ​ |  |
| ​ | `iex(2) ▶ VEML6030.Config.new() &#124;>` |
| ​ | `...(2) ▶ VEML6030.Config.to_integer() &#124;>` |
| ​ | `...(2) ▶ inspect(base: :hex)` |
| ​ | `"0x1800"` |
| ​ |  |
| ​ | `iex(3) ▶ [gain: :gain_1x] &#124;>` |
| ​ | `...(3) ▶ VEML6030.Config.new() &#124;>` |
| ​ | `...(3) ▶ VEML6030.Config.to_integer() &#124;>` |
| ​ | `...(3) ▶ inspect(base: :hex)` |
| ​ | `"0x0"` |

如果你查看 `VEML6030` 规格表，你会看到这些值都是正确的。现在我们需要在硬件层中使用这些函数。

#### 创建边界硬件层

`lib/veml6030/config.ex` 文件在抽象和字节层面都很好地表示了配置。它还通过选择合理的默认值，将用户从繁琐的仪式中解放出来，尽管这只是解决与该传感器交互问题的一部分，因为它尚未与硬件交互。

我们已经知道如何使用 `Circuits.I2C` 打开设备，但还有一个名为 `discover_one!/1` 的函数可以用来简化体验。创建一个名为 `lib/veml6030/comm.ex` 的文件，并首先添加以下内容：

```elixir
defmodule VEML6030.Comm do
  alias Circuits.I2C
  alias VEML6030.Config

  @light_register <<4>>
end
```

我们为创建的核心和 `Circuits.I2C` 硬件接口设置了别名。现在是时候使用那个新的 `discover_one!/1` 函数了：

```elixir
defmodule VEML6030.Comm do
  ...

  def discover(possible_addresses \\ [0x10, 0x48]) do
    I2C.discover_one!(possible_addresses)
  end
end
```

不同的物联网设备和不同的传感器呈现不同的总线和地址组合。通过将地址列表缩小到仅几个可能性，`I2C` 库可以扫描工作总线和传感器。然后我们可以提供一个 API 来打开传感器，在失败时引发异常，如下所示：

```elixir
defmodule VEML6030.Comm do
  ...

  def open(bus_name) do
    {:ok, i2c} = I2C.open(bus_name)

    i2c
  end
end
```

它只是一个 `I2C.open/1` 和一个模式匹配。由于我们有一个可以构建配置命令的接口，编写配置就变成了一个简单的 `I2C` 写入：

```elixir
defmodule VEML6030.Comm do
  ...

  def write_config(configuration, i2c, sensor) do
    command = Config.to_integer(configuration)

    I2C.write(i2c, sensor, <<0, command::little-16>>)
  end
end
```

我们获取配置，将其转换为命令，然后写入。注意命令寄存器是 `0`，规格表说明命令必须以 16 位小端编码发送。在 Elixir 中，我们通过使用 `::little-16` 编码来表达 16 位字节（最低有效字节在前）来实现这一点。

现在我们可以通过写入寄存器名称并将结果转换为流明来读取和解包结果。

```elixir
defmodule VEML6030.Comm do
  ...

  def read(i2c, sensor, configuration) do
    <<value::little-16>> =
      I2C.write_read!(i2c, sensor, @light_register, 2)

    Config.to_lumens(configuration, value)
  end
end
```

这一切都运行良好。我们将等到能够建立 `GenServer` 并从 `sensor_hub` 项目中引用它时再执行此代码。现在，是时候继续了。

#### 将核心和硬件包装在 GenServer 中

通常将传感器包装在 OTP `GenServer` 中，因为通常需要定期从它们读取以获得一致的读数。在我们的例子中，包装也是实用的，因为代码必须在读数之间等待。时间量在传感器的规格表中指定。通过每秒定期测量一次，我们将没问题。让我们构建一个 `GenServer` 来做到这一点。

由于 `GenServer` 也将作为整个项目的 API，我们可以将 `GenServer` 放在顶层 `lib/veml6030.ex` 文件中。继续删除 `mix new` 创建的模块代码，并从 `GenServer` 样板开始：

```elixir
defmodule VEML6030 do
  use GenServer

  require Logger

  alias VEML6030.{Comm, Config}
end
```

在这里，我们根据需要 `use`、`require` 和 `alias` 各种依赖项。接下来，添加两个版本的 `init/1` `GenServer` 回调，如下所示：

```elixir
defmodule VEML6030 do
  ...

  @impl true
  def init(%{address: address, i2c_bus_name: bus_name} = args) do
    i2c = Comm.open(bus_name)

    config =
      args
      |> Map.take([:gain, :int_time, :shutdown, :interrupt])
      |> Config.new()

    Comm.write_config(config, i2c, address)
    :timer.send_interval(1_000, :measure)

    state = %{
      i2c: i2c,
      address: address,
      config: config,
      last_reading: :no_reading
    }

    {:ok, state}
  end
end
```

此版本创建配置并打开 `I2C` 总线。它还以一秒间隔向自身发送周期性消息。然后它设置 `GenServer` 的状态。

现在我们可以编写一个替代的 `init`，以便在未设置地址和总线时发现它们，如下所示：

```elixir
defmodule VEML6030 do
  ...

  def init(args) do
    {bus_name, address} = Comm.discover()
    transport = "bus: #{bus_name}, address: #{address}"

    Logger.info("Starting VEML6030. Please specify an address and a bus.")
    Logger.info("Starting on " <> transport)

    defaults =
      args
      |> Map.put(:address, address)
      |> Map.put(:i2c_bus_name, bus_name)

    init(defaults)
  end
end
```

如果地址或总线不存在，代码会自动发现传感器，创建一组默认配置，并调用我们之前的 `init/1` 实现。接下来，我们将编写 `GenServer` 回调来处理我们定期每秒发送的 `:measure` 消息和返回 `GenServer` 最后一次测量读数的 `:get_measurement` 消息：

```elixir
defmodule VEML6030 do
  ...

  @impl true
  def handle_info(
        :measure,
        %{i2c: i2c, address: address, config: config} = state
      ) do
    last_reading = Comm.read(i2c, address, config)
    updated_with_reading = %{state | last_reading: last_reading}

    {:noreply, updated_with_reading}
  end

  @impl true
  def handle_call(:get_measurement, _from, state) do
    {:reply, state.last_reading, state}
  end
end
```

处理 `:measure` 消息的 `handle_info/2` 回调根据 `Comm` 模块的响应更新 `GenServer` 状态中的 `:last_reading` 键。这个更新后的 `GenServer` 状态现在包含来自 `VEML6030` 传感器的最新光照测量值。



为了使这些数据易于访问，我们还需要添加几个公共 API 函数：

```elixir
defmodule VEML6030 do
  # ...

  def start_link(options \\ %{}) do
    GenServer.start_link(__MODULE__, options, name: __MODULE__)
  end

  def get_measurement do
    GenServer.call(__MODULE__, :get_measurement)
  end

  # ...
end
```

我们的 `start_link/1` 函数封装了 `GenServer.start_link/3` 函数，并将 GenServer 进程的名称设置为 `VEML6030`（即模块的名称）。`get_measurement/0` 函数是另一个 GenServer 封装，它使得从 GenServer 进程获取光照测量值变得更加容易。由于我们为 GenServer 指定了 `:name` 选项，我们可以直接通过 `__MODULE__` 调用它（可以将其视为一个单例进程）。

让我们在树莓派上测试所有这些功能。打开 `sensor_hub` 子项目中的 `mix.exs` 文件，并将以下内容添加到你的依赖项中：

```elixir
defp deps do
  [
    # ...

    # Dependencies for all targets except :host
    {:veml6030, path: "../veml6030", targets: @all_targets},

    # ...
  ]
end
```

然后，在终端会话中，运行以下命令将固件烧录到设备（假设你的树莓派已连接到无线网络，并且你已导出 `MIX_TARGET=rpi0`）：

```bash
$ cd sensor_hub
$ mix deps.get
...

$ mix firmware
...

$ mix upload
...

# You may have to wait a little until the device reboots
$ ssh nerves.local
...
```

通过 SSH 连接到树莓派后，运行以下命令：

```elixir
iex(1)> VEML6030.start_link()
{:ok, #PID<0.1278.0>}

iex(2)> VEML6030.get_measurement() # Hand covering the sensor
6.4512

iex(3)> VEML6030.get_measurement() # Hand not covering the sensor
71.6544
```

如你所见，我们能够毫无问题地从 `VEML6030` GenServer 获取传感器读数。这里唯一的问题是，我们需要从 IEx 会话中手动启动 GenServer 进程，并且没有任何机制来监督它以防崩溃。幸运的是，OTP 为我们提供了所有必要的构造，使我们的 GenServer 具有容错性和高可用性。让我们在下一节中解决这个问题，同时完成 `sensor_hub` 固件项目中的配置和粘合代码。

## 构建固件项目

`sensor_hub` 子项目是整个系统的核心。固件项目对应于项目的每个主要配置。例如，如果你决定在家中部署传感器中心，你可能会选择在户外的 Grisp^([[47]](#f_0029.xhtml_FOOTNOTE-47)) 上安装风速计，而在室内的树莓派 Zero 上安装空气质量传感器。如果是这样，你需要为每个设备创建一个子项目。

每个固件子项目负责收集依赖项、配置目标、提供粘合代码以及管理其部署设备的生命周期。这意味着除了 `application.ex` 中的粘合代码和监督器之外，你不会看到很多 `lib/*.ex` 文件。你构建的大部分代码将位于 `config.exs` 中，可能还有一些测试在 `test/*_test.exs` 中，以及依赖项在 `mix.exs` 中。

`sensor_hub` 项目将处理依赖项、管理配置、提供粘合代码并实现应用程序生命周期。这些是我们需要完成的任务：

*   添加项目所需的路径和 hex 依赖项。

*   为项目提供配置。

*   创建传感器封装器，使每个传感器在 `lib/sensor_hub/sensor.ex` 中呈现统一的接口。

*   启动每个传感器依赖项和 HTTP 数据发布器。

让我们从一些通用配置开始，这些配置将建立我们的应用程序生命周期并设置设备的网络名称。

### 配置名称

本着配置项目的精神，让我们设置名称。打开 `sensor_hub` 项目中的 `config/target.exs`。记住，这是适用于除主机外所有目标的配置文件。让我们将节点命名为 `hub`，以保持简短和描述性：

```elixir
config :mdns_lite,
  # ...comments...
  host: [:hostname, "hub"],
```

从现在起，你将通过 `hub.local` 而不是 `nerves.local` 来引用 Nerves 设备。上传完成的应用程序并重启目标后，你将使用命令 `mix upload hub.local` 上传固件，并使用 `ssh hub.local` 连接到设备。

有了这个闪亮的新名字，是时候配置前几个传感器依赖项了。

### 包含传感器的依赖项

在上一节中，我们将 `veml6030` 子项目作为路径依赖项添加到了 `sensor_hub` 子项目中。这使我们能够在通过 SSH 连接到设备时查询传感器的光照测量值。你可能想知道我们将如何连接到另外两个菊花链连接的传感器（SGP30 和 BME680 传感器）。为了回答这个问题，我们将转向 Elixir 生态系统，并依赖于发布到 Hex 的开源包。

BME680 传感器在 Hex 上已经有几个依赖项。截至撰写本文时，最好的一个是 `bmp280`^([[48]](#f_0029.xhtml_FOOTNOTE-48)) 项目（该项目涵盖了包括我们的 BME680 在内的多种 Bosch 传感器）。请确保你获取 0.2.5 或更高版本，因为 Nerves 联合创始人 Frank Hunleth 做了一些工作以使该依赖项适用于本书。（谢谢，Frank！）。

SGP30 传感器在 Hex 上也有一个可用的包。^([[49]](#f_0029.xhtml_FOOTNOTE-49)) 在撰写本文时，0.2.0 是该库的最新版本，因此我们将使用它。

让我们继续更新 `sensor_hub` 子项目中的 `mix.exs` 文件，以利用这些社区库。确保你的 `deps` 函数如下所示：

```elixir
defp deps do
  [
    # ...

    # Dependencies for all targets except :host
    {:veml6030, path: "../veml6030", targets: @all_targets},
    {:sgp30, "~> 0.2.0", targets: @all_targets},
    {:bmp280, "~> 0.2.5", targets: @all_targets},

    # ...
  ]
end
```

完成后，运行 `mix deps.get` 以获取所有新的项目依赖项。现在我们可以对项目进行测试了。使用 `mix firmware` 烧录固件，并使用 `mix upload hub.local` 上传它。接下来，我们将进入 shell 并尝试新的传感器。

### 尝试新传感器

虽然项目可能尚未完全配置，但我们正在取得进展，并且这是我们第一次尝试 BME680 和 SGP30 传感器。通过 `ssh hub.local` 连接到设备后，运行以下命令：

```elixir
iex(1)> SGP30.start_link([])
{:ok, #PID<0.1309.0>}

iex(2)> SGP30.state()
%SGP30{
  address: 88,
  co2_eq_ppm: 400,
  ethanol_raw: 16681,
  h2_raw: 12746,
  i2c: #Reference<0.1234438711.268828680.114585>,
  serial: 22277397,
  tvoc_ppb: 0
}

iex(3)> BMP280.start_link([i2c_address: 0x77, name: BMP280])
{:ok, #PID<0.1312.0>}

iex(4)> BMP280.read(BMP280)
{:ok,
 %BMP280.Measurement{
   altitude_m: 70.54530262376304,
   dew_point_c: 8.70336750857366,
   gas_resistance_ohms: 1616.047839376146,
   humidity_rh: 37.11383545983376,
   pressure_pa: 99166.5629969961,
   temperature_c: 24.274734566038205,
   timestamp_ms: 245233
 }}
```



一切都能正常工作，但每个传感器打包信息的方式各不相同。`SGP30`传感器返回一个结构体，`BMP280`返回一个结果元组，而我们的`VEML6030`传感器库则返回一个单一值。让我们用一个传感器包装器来解决这个问题。

### 通过粘合代码标准化传感器测量

让我们编写几个函数来标准化传感器测量，这样我们就能以相同的方式读取每个传感器，并将它们转换为具有相同格式的测量值。每个传感器都将有一个包含其测量字段的结构体、一个用于测量的读取函数、一个用于标准化这些测量的转换函数，以及一个名称，该名称将是实现该传感器的模块。在`sensor_hub`固件项目中，让我们在`lib/sensor_hub/sensor.ex`中打开一个新文件，并从结构体定义开始：

```elixir
defmodule SensorHub.Sensor do
  defstruct [:name, :fields, :read, :convert]
end
```

每个传感器将跟踪其测量的字段，并拥有知道如何读取和写入每个传感器的函数。现在让我们为这个结构体添加构造函数以及字段读取函数：

```elixir
defmodule SensorHub.Sensor do
  ...

  def new(name) do
    %__MODULE__{
      read: read_fn(name),
      convert: convert_fn(name),
      fields: fields(name),
      name: name
    }
  end

  def fields(SGP30), do: [:co2_eq_ppm, :tvoc_ppb]
  def fields(BMP280), do: [:altitude_m, :pressure_pa, :temperature_c]
  def fields(VEML6030), do: [:light_lumens]
end
```

构造函数创建一个新的传感器，跟踪我们稍后需要与之交互或测量它的所有数据。`name`和`fields`属性跟踪传感器的名称及其收集的测量值。我们使用模式匹配来提取所需的字段，具体取决于传感器类型。我们还需要与每个传感器交互，因此让我们编写知道如何读取测量值的函数，如下所示：

```elixir
defmodule SensorHub.Sensor do
  ...

  def read_fn(SGP30), do: fn -> SGP30.state() end
  def read_fn(BMP280), do: fn -> BMP280.measure(BMP280) end
  def read_fn(VEML6030), do: fn -> VEML6030.get_measurement() end

  def convert_fn(SGP30) do
    fn reading ->
      Map.take(reading, [:co2_eq_ppm, :tvoc_ppb])
    end
  end

  def convert_fn(BMP280) do
    fn reading ->
      case reading do
        {:ok, measurement} ->
          Map.take(measurement, [:altitude_m, :pressure_pa, :temperature_c])

        _ ->
          %{}
      end
    end
  end

  def convert_fn(VEML6030) do
    fn data -> %{light_lumens: data} end
  end
end
```

就像我们的`fields/1`函数一样，我们利用模式匹配来为这些函数计算每种传感器类型所需的值。你可能认得这些转换函数，因为我们在通过 SSH 会话试验设备时使用了相同的技术。最后，我们可以用一个便捷函数抽象出一次测量，像这样：

```elixir
defmodule SensorHub.Sensor do
  ...

  def measure(sensor) do
    sensor.read.()
    |> sensor.convert.()
  end
end
```

这就是我们粘合代码需要做的全部工作。我们获取一个传感器，读取一个值，然后将该值转换为有效的测量值。我们可以使用这些新函数来简化我们的传感器交互工作。让我们通过创建更新的固件、上传它并 SSH 连接到我们的设备来测试所有这些。连接到设备后，运行以下命令：

```elixir
iex(1)> SGP30.start_link([])
{:ok, #PID<0.1343.0>}

iex(2)> BMP280.start_link([i2c_address: 0x77, name: BMP280])
{:ok, #PID<0.1345.0>}

iex(3)> alias SensorHub.Sensor
SensorHub.Sensor

iex(4)> gas = Sensor.new(SGP30)
%SensorHub.Sensor{
  ...
}

iex(5)> environment = Sensor.new(BMP280)
%SensorHub.Sensor{
  ...
}

iex(6)> Sensor.measure(gas)
%{co2_eq_ppm: 413, tvoc_ppb: 4}

iex(7)> Sensor.measure(environment)
%{
  altitude_m: 71.55274464815629,
  pressure_pa: 99154.70173348083,
  temperature_c: 25.223801961747085
}
```

一切运行得非常出色。到目前为止，固件子项目包含了依赖项、配置和少量粘合代码。如果我们愿意，我们可以为定制的树莓派构建小型传感器中心，每个都有自己的定制传感器固件项目。现在我们需要做的就是编写代码来管理我们设备的生命周期。

## 管理生命周期

`application.ex`文件通常是 Elixir 在新应用程序中调用的第一个模块。它实现了一个监督者，并且是附加初始启动功能的便捷点。就本项目而言，我们还需要启动传感器和服务器发布者服务（我们将在下一章讨论发布者）。大部分配置将作为参数放入`application.ex`文件中，传递给我们启动的每个新`GenServer`。

### 设置监督树

在`sensor_hub`子项目中打开`lib/sensor_hub/application.ex`，让我们填写将启动固件项目各部分的小函数。让我们从`children/1`函数开始（特别是对`_target`进行模式匹配的版本）：

```elixir
defmodule SensorHub.Application do
  ...

  def children(_target) do
    # The sensors will fail on the host so let's
    # only start them on the target devices.
    [
      {SGP30, []},
      {BMP280, [i2c_address: 0x77, name: BMP280]},
      {VEML6030, %{}}
    ]
  end

  ...
end
```

这段代码应该看起来有点熟悉。如果你还记得我们的`IEx`会话，当我们手动启动传感器`GenServer`时，我们必须向它们的`start_link/1`函数传递某些选项才能使它们正常工作。我们不再在应用程序启动时手动执行此操作，而是让我们的应用程序监督者现在来处理它。

让我们也更新我们的`start/2`回调，并确保它看起来像这样：

```elixir
defmodule SensorHub.Application do
  ...

  @impl true
  def start(_type, _args) do
    # See https://hexdocs.pm/elixir/Supervisor.html
    # for other strategies and supported options
    opts = [strategy: :one_for_one, name: SensorHub.Supervisor]

    children = children(target())

    Supervisor.start_link(children, opts)
  end

  ...
end
```



正如我们在这里看到的，我们的监督者（supervisor）会根据我们运行的目标设备，提供子进程列表。如果你查看 Nerves 生成的代码，匹配 `:host` 的 `children/1` 版本没有任何子进程，而我们的树莓派目标则包含了所有的传感器（这个值由 `target/0` 函数提供）。这意味着，无论何时我们在工作站上运行这个项目，都不会启动任何传感器 GenServer，这很合理，因为传感器只应在项目运行在树莓派上时才启动。

既然我们的应用程序生命周期代码已经在监督者中设置好了，现在是时候测试一切，确保启动和行为都符合预期了。

### 尝试运行

代码已更新，现在是时候通过 `mix firmware` 创建最新的固件，使用 `mix upload hub.local` 上传固件，然后通过 `ssh hub.local` 连接到设备了。连接到设备后，我们可以运行以下命令来检查设备，并确保我们的传感器 GenServer 已启动并运行：

| ​ | ​iex(1)>​ `Supervisor.which_children(SensorHub.Supervisor)` |
| --- | --- |
| ​ | [ |
| ​ | `{VEML6030, #PID<0.1287.0>, :worker, [VEML6030]},` |
| ​ | `{BMP280, #PID<0.1286.0>, :worker, [BMP280]},` |
| ​ | `{SGP30, #PID<0.1285.0>, :worker, [SGP30]}` |
| ​ | ] |
| ​ |  |
| ​ | ​iex(2)>​ `alias SensorHub.Sensor` |
| ​ | `SensorHub.Sensor` |
| ​ |  |
| ​ | ​iex(3)>​ `BMP280 |> Sensor.new() |> Sensor.measure()` |
| ​ | `%{` |
| ​ | `altitude_m: 77.29732484024902,` |
| ​ | `pressure_pa: 99087.08904119114,` |
| ​ | `temperature_c: 25.63860611162145` |
| ​ | `}` |

通过在 IEx 中运行 `which_children/1` 调用，我们能够看到指定监督者下的子进程。如你所见，我们的 Nerves 应用程序启动了 `application.ex` 文件中指定的所有 GenServer，你甚至能够与 `BMP280` 传感器交互以获取传感器数据。

## 动手实践

在本章中，我们将前面章节学到的内容整合在一起，创建了一个能够自行启动、初始化所有传感器硬件并自动刷新传感器测量值的 Nerves 应用程序。

### 你构建了什么

本章开始时，你创建了 `veml6030` 子项目，并创建了与光传感器交互的无状态组件。这些无状态组件源自 `VEML6030` 规格书，是配置和与传感器通信所必需的。一旦这些就绪，你向其中添加了一个有状态元素——即 `VEML6030` GenServer 模块。这个 GenServer 会定期轮询传感器，并将结果存储在其状态中。然后，你可以在任何时候读取此状态，以获取房间环境光的最新读数。

创建了 `veml6030` 传感器子项目后，你能够借助 Elixir 和 Nerves 生态系统，拉取用于处理其他气象站传感器的库。然后，你配置了应用程序监督树，以便在设备初始化时启动所有传感器，并添加了一些胶水代码，以便轻松地从所有传感器获取数据。

### 为什么这很重要

本章详细介绍了如何构建你的 Nerves 应用程序，使其坚不可摧并准备好投入生产。虽然通过 SSH 进入设备并临时配置它们对于开发和实验是可以接受的，但我们需要利用可用的 OTP 来创建可靠且容错的物联网体验。通过使用 GenServer 和监督者，我们成功实现了这一点。

### 下一步

既然你的 Nerves 应用程序已接近完成，现在是时候设置一个 Phoenix REST API，以便你可以将传感器数据发布并持久化到 PostgreSQL+TimescaleDB。一旦你的 HTTP 服务器启动并运行，你将重新审视你的 Nerves 应用程序，并向 poncho 项目添加一个数据发布子项目，类似于你创建 `veml6030` 子项目的方式。

#### 脚注

[[45]](#f_0025.xhtml_FNPTR-45)

[`hexdocs.pm/elixir/GenServer.html`](https://hexdocs.pm/elixir/GenServer.html)

[[46]](#f_0026.xhtml_FNPTR-46)

[`redrapids.medium.com/learning-elixir-its-all-reduce-204d05f52ee7`](https://redrapids.medium.com/learning-elixir-its-all-reduce-204d05f52ee7)

[[47]](#f_0027.xhtml_FNPTR-47)

[`www.grisp.org`](https://www.grisp.org)

[[48]](#f_0027.xhtml_FNPTR-48)

[`hex.pm/packages/bmp280`](https://hex.pm/packages/bmp280)

[[49]](#f_0027.xhtml_FNPTR-49)

[`hex.pm/packages/sgp30`](https://hex.pm/packages/sgp30)

版权所有 © 2022, The Pragmatic Bookshelf.

# 第 4 章

发布传感器数据

随着项目的硬件部分接近完成，现在是时候创建一个由 Phoenix 驱动的 REST 服务器，以便你可以持久化你的气象站数据。以“按需”方式通过 SSH 进入设备对于验证一切是否正常工作非常有用，但在生产级应用程序中，你需要一个数据库来存储所有这些数据。对于这个特定项目（以及许多其他物联网应用程序），首选的数据库是时序数据库。幸运的是，PostgreSQL 有一个名为 TimescaleDB 的时序扩展，因此你可以毫无问题地使用所有优秀的 Elixir PostgreSQL 工具（即 Ecto^([[50]](#f_0034.xhtml_FOOTNOTE-50))）。

你需要在工作站上安装的只有 Docker^([[51]](#f_0034.xhtml_FOOTNOTE-51)) 和 Docker Compose。^([[52]](#f_0034.xhtml_FOOTNOTE-52)) 一旦你为特定平台安装了这两者，就可以开始深入研究了！

## 设置 Docker Compose

虽然精通 Docker 和 Docker Compose 并非必需，但如果你有兴趣了解更多关于 Docker 工作原理以及为什么它是一项有用的技术，我们建议你查阅 Docker 文档^([[53]](#f_0034.xhtml_FOOTNOTE-53))，并熟悉一些与容器化应用程序相关的术语和概念。简而言之，你可以将容器视为非常轻量级的虚拟机（或简称 VM）。关键区别在于，VM 为每个实例拥有独立的内核，而容器共享底层操作系统内核。话虽如此，让我们首先启动 PostgreSQL，以便你的 Phoenix 应用程序有一个可以交互的数据库。

### 将 PostgreSQL 添加到技术栈

你首先需要创建一个标准的 Phoenix 应用程序，以便有一个地方放置你的 `docker-compose.yml` 配置文件。如果你的机器上尚未安装 Phoenix 项目生成器，请通过运行 `mix archive.install hex phx_new 1.5.8` 进行安装。安装完成后，在你的工作站上找一个目录来创建你的 Phoenix 应用程序，运行以下命令：

```
$ mix phx.new weather_tracker \
  --binary-id --no-webpack --no-html --no-gettext --no-dashboard
```

此命令将创建一个标准的 Phoenix 应用程序，使用二进制 ID，没有前端相关工具，没有 LiveDashboard，也没有国际化工具。你可以根据需要启用这些被禁用的项目，但鉴于这严格来说是一个 RESTful 服务，这些其他组件并非必需。

有了新的标准应用程序后，继续运行 `cd weather_tracker && touch docker-compose.yml` 进入应用程序目录并创建 `docker-compose.yml` 文件。现在使用你的编辑器，将以下内容添加到 `docker-compose.yml` 文件中，我们将逐步介绍每个部分的作用：

```yaml
version: '3.3'

services:
  postgres:
    image: timescale/timescaledb:2.1.0-pg13
    ports:
      - '5432:5432'
    volumes:
      - postgres-data:/var/lib/postgresql/data
    environment:
      POSTGRES_PASSWORD: postgres
      POSTGRES_USER: postgres

volumes:
  postgres-data: {}
```



你会注意到 YAML 文件有两个主要部分：`services` 和 `volumes`。`services` 键用于告诉 Docker 在栈中应该启动哪些服务，而 `volumes` 键则用于告诉 Docker 需要为运行中的容器分配哪些卷。如你所见，`postgres-data` 条目在 postgres 定义的 `volumes` 部分被引用。这使我们能够在容器重启后保留数据库数据，从而不会丢失数据库的状态。你还会看到，我们的 postgres 服务使用了 `timescale/timescaledb:2.1.0-pg13` 镜像。这个 PostgreSQL 镜像预装了 TimescaleDB，因此你可以直接使用所有时序数据工具，而无需担心自行安装或配置任何东西。准备好这些之后，你就可以启动 Docker Compose 栈了。

### 启动 Docker Compose 栈

现在你只需在终端中运行 `docker-compose up`（假设你位于 `docker-compose.yml` 文件所在的目录），你的 PostgreSQL 容器就应该会立即启动并开始输出日志：

```
$ docker-compose up
...
postgres_1 | PostgreSQL init process complete; ready for start up.
```

就这样，你的 PostgreSQL 已经启动并运行，并且支持时序数据！让我们回到 Elixir 的世界，继续开发 Phoenix 应用程序。你可以让 Docker Compose 保持运行状态，因为你很快就会从 Phoenix 应用程序连接到它。如果你确实需要因任何原因关闭它，只需按 `Control+C` 即可。

## 创建 Phoenix 应用程序

为了将数据持久化到 PostgreSQL 中，我们需要执行一些数据库迁移，以便创建必要的表来存储数据。通过运行以下命令来完成：

```
$ mix ecto.gen.migration set_up_weather_data_table
```

该命令应该会在 `priv/repo/migrations` 目录中生成一个文件。打开该文件并设置其内容如下所示：

[weather_tracker/priv/repo/migrations/20210504160714_set_up_weather_data_table.exs](http://media.pragprog.com/titles/passweather/code/weather_tracker/priv/repo/migrations/20210504160714_set_up_weather_data_table.exs)

```elixir
defmodule WeatherTracker.Repo.Migrations.SetUpWeatherDataTable do
  use Ecto.Migration

  def up do
    execute("CREATE EXTENSION IF NOT EXISTS timescaledb")

    create table(:weather_conditions, primary_key: false) do
      add :timestamp, :naive_datetime, null: false
      add :altitude_m, :decimal, null: false
      add :pressure_pa, :decimal, null: false
      add :temperature_c, :decimal, null: false
      add :co2_eq_ppm, :decimal, null: false
      add :tvoc_ppb, :decimal, null: false
      add :light_lumens, :decimal, null: false
    end

    execute("SELECT create_hypertable('weather_conditions', 'timestamp')")
  end

  def down do
    drop table(:weather_conditions)
    execute("DROP EXTENSION IF EXISTS timescaledb")
  end
end
```

这个特定的迁移分为两部分：`up/0` 函数和 `down/0` 函数。`up/0` 函数将向前迁移数据库并创建你定义的项目，而 `down/0` 函数将回滚数据库，移除你定义的所有项目。在这个特定案例中，我们希望迁移创建一个名为 `weather_conditions` 的新表，其中包含我们将要收集的每个传感器数据点（温度、海拔、环境光等）的列。迁移还将为应用程序数据库启用 `timescaledb` 扩展，并最终将 `weather_conditions` 表转换为时序表（`create_hypertable` 是 TimescaleDB 扩展提供的一个函数调用，用于将常规 PostgreSQL 表转换为支持时序数据的超表）。^([[54]](#f_0034.xhtml_FOOTNOTE-54))

迁移就绪后，你只需运行以下命令：

```
$ mix ecto.setup
The database for WeatherTracker.Repo has been created

12:23:18.621 [info] == Running 20210504160714 WeatherTracker.Repo.Mig...
12:23:18.622 [info] execute "CREATE EXTENSION IF NOT EXISTS timescaledb"
12:23:18.623 [info] extension "timescaledb" already exists, skipping
12:23:18.623 [info] create table weather_conditions
12:23:18.626 [info] execute "SELECT create_hyper..."

12:23:18.629 [info] == Migrated 20210504160714 in 0.0s
```

现在，让我们将注意力转向负责与该数据库表交互的 Phoenix 上下文。

### 创建我们的 Ecto Schema

为了处理来自数据库的 `weather_conditions` 实例，我们需要有一个 Ecto Schema，它与你在迁移中定义的字段一一对应。为此，在 `lib/weather_tracker/weather_conditions/` 目录中创建一个名为 `weather_condition.ex` 的文件。该文件将包含所有 Ecto 相关的部分，以便我们可以向数据库读写天气状况数据。在该文件中放入以下内容：

```elixir
defmodule WeatherTracker.WeatherConditions.WeatherCondition do
  use Ecto.Schema
  import Ecto.Changeset

  @allowed_fields [
    :altitude_m,
    :pressure_pa,
    :temperature_c,
    :co2_eq_ppm,
    :tvoc_ppb,
    :light_lumens
  ]

  @derive {Jason.Encoder, only: @allowed_fields}
  @primary_key false
  schema "weather_conditions" do
    field :timestamp, :naive_datetime
    field :altitude_m, :decimal
    field :pressure_pa, :decimal
    field :temperature_c, :decimal
    field :co2_eq_ppm, :decimal
    field :tvoc_ppb, :decimal
    field :light_lumens, :decimal
  end
end
```

这个 Ecto Schema 模块包含了我们在 Nerves 设备上可用的所有传感器数据的字段，并添加了一个时间戳，以便我们确切知道条目何时被添加到数据库。你还会注意到该 schema 被标注了 `@primary_key false`。这样做的原因是，通过唯一标识符从数据库中获取数据的用例并不多。`timestamp` 字段是此表的关键索引，也是你在迁移中用来告诉 TimescaleDB 如何生成超表的字段。`@derive` 属性用于指示 Jason（JSON 序列化/反序列化库）如何将 `%WeatherCondition{}` 结构体编码为 JSON，以便可以方便地返回给请求的应用程序（在大多数情况下，你的响应负载会非常轻量级，但在此应用程序中对于调试目的很有用，正如你将看到的）。你还需要在 `mix.exs` 文件中添加 `{:decimal, "~> 2.0.0"}`，因为我们对所有传感器测量字段都使用了 `:decimal` 类型。

接下来，我们需要向 schema 模块添加一个 changeset 函数，以便我们可以对传入的数据进行类型转换和验证，为写入数据库做准备。将以下内容附加到 `WeatherCondition` schema 模块中：

```elixir
defmodule WeatherTracker.WeatherConditions.WeatherCondition do
  ...

  def create_changeset(weather_condition = %__MODULE__{}, attrs) do
    timestamp =
      NaiveDateTime.utc_now()
      |> NaiveDateTime.truncate(:second)
```




| ​  | weather_condition |

| ​  | &#124;> cast(attrs, @allowed_fields) |

| ​  | &#124;> validate_required(@allowed_fields) |

| ​  | &#124;> put_change(​*:timestamp*​, timestamp) |

| ​  | ​**end**​ |

| ​  | ​**end**​ |

这样，我们的传入数据就能被正确地转换类型并验证必填字段，同时，当调用 changeset 函数时，时间戳也会自动为你创建。有了这些，我们就可以继续创建 Phoenix 上下文模块，以便将数据插入数据库。

### 创建 Phoenix 上下文模块

鉴于我们的 Phoenix 应用程序只会写入 PostgreSQL（下一章将由 Grafana 处理我们的展示层需求），我们的 Phoenix 上下文模块将只包含一个函数。该函数将利用你在上一节创建的 `WeatherCondition` 模式，并通过你的 `Repo` 模块将其插入数据库。要创建 Phoenix 的 `WeatherCondition` 上下文模块，请在 `lib/weather_tracker/weather_conditions.ex` 创建一个文件，内容如下：

[weather_tracker/lib/weather_tracker/weather_conditions.ex](http://media.pragprog.com/titles/passweather/code/weather_tracker/lib/weather_tracker/weather_conditions.ex)

| ​  | ​**defmodule**​ `WeatherTracker.WeatherConditions` ​**do**​ |

| ​  | alias WeatherTracker.{ |

| ​  | Repo, |

| ​  | WeatherConditions.WeatherCondition |

| ​  | } |

| ​  |  |

| ​  | ​**def**​ `create_entry(attrs)` ​**do**​ |

| ​  | %WeatherCondition{} |

| ​  | &#124;> WeatherCondition.create_changeset(attrs) |

| ​  | &#124;> Repo.insert() |

| ​  | ​**end**​ |

| ​  | ​**end**​ |

如果通过 `attrs` 传入的数据无效，那么此函数将返回一个错误标记的元组，形式为 `{:error, %Ecto.Changeset{}}`。如果一切顺利且数据已插入数据库，你将得到一个 `{:ok, %WeatherCondition{}}` 标记的元组。

Phoenix 上下文准备就绪后，服务端应用程序剩下的工作就是创建一个控制器来处理传入的 API 请求，然后在路由器中连接该控制器。

### 设置 Phoenix API

与我们的 Phoenix 上下文类似，我们的 `WeatherConditionsController` 将非常轻量级，并专注于在数据库中创建条目，因此我们只会有一个 POST 处理程序（根据 REST 约定，POST 用于在服务中创建数据）。需要注意的一点是，我们不会在控制器层执行任何输入验证，因为我们在 Ecto 模式层验证输入负载。

这里还应该指出的一点是，我们的 API 没有执行任何验证来检查传入数据是否来自受信任的源。鉴于我们是在同一个局域网上运行 Nerves 设备和 Phoenix API，请求真实性问题不是我们将在本书中解决的问题。如果你计划部署此项目并使其可通过公共互联网访问，你需要在控制器中设置一些东西来验证传入请求是否来自受信任的源。为此，你可能需要研究使用 HMAC 并使用服务器也可以验证的共享密钥对传出的 Nerves 负载进行签名。^([[55]](#f_0034.xhtml_FOOTNOTE-55))

在做了这个小小的免责声明之后，让我们把控制器准备好。在 `lib/weather_tracker_web/controllers` 中创建一个文件 `weather_conditions_controller.ex`，内容如下：

[weather_tracker/lib/weather_tracker_web/controllers/weather_conditions_controller.ex](http://media.pragprog.com/titles/passweather/code/weather_tracker/lib/weather_tracker_web/controllers/weather_conditions_controller.ex)

| ​  | ​**defmodule**​ `WeatherTrackerWeb.WeatherConditionsController` ​**do**​ |

| ​  | ​**use**​ `WeatherTrackerWeb, :controller` |

| ​  |  |

| ​  | ​**require**​ Logger |

| ​  |  |

| ​  | alias WeatherTracker.{ |

| ​  | WeatherConditions, |

| ​  | WeatherConditions.WeatherCondition |

| ​  | } |

| ​  |  |

| ​  | ​**def**​ `create(conn, params)` ​**do**​ |

| ​  | IO.inspect(params) |

| ​  |  |

| ​  | ​**case**​ WeatherConditions.create_entry(params) ​**do**​ |

| ​  | {​*:ok*​, weather_condition = %WeatherCondition{}} -> |

| ​  | Logger.debug(​*"*​​*Successfully created a weather condition entry"*​) |

| ​  |  |

| ​  | conn |

| ​  | &#124;> put_status(​*:created*​) |

| ​  | &#124;> json(weather_condition) |

| ​  | error -> |

| ​  | Logger.warn(​*"*​​*Failed to create a weather entry:* ​​*#{*​inspect(error)​*}*​​*"*​) |

| ​  |  |

| ​  | conn |

| ​  | &#124;> put_status(​*:unprocessable_entity*​) |

| ​  | &#124;> json(%{​*message:*​ ​*"*​​*Poorly formatted payload"*​}) |

| ​  | ​**end**​ |

| ​  | ​**end**​ |

| ​  | ​**end**​ |

我们的控制器利用了标准的 `Phoenix.Controller`^([[56]](#f_0034.xhtml_FOOTNOTE-56)) 函数调用以及我们在上一节编写的上下文模块。当上下文模块成功在数据库中创建天气状况条目时，我们向客户端返回 201 状态码。如果由于数据格式错误而失败，我们记录错误并向客户端返回 422 状态码。这将在你实现 Nerves 应用程序中的数据发布器时有所帮助，以便你可以调试任何 API 问题。

控制器准备就绪后，最后需要做的是在 `router.ex` 文件中添加一个条目，这样当路由被调用时，我们的控制器就会被调用。打开 `lib/weather_tracker_web/router.ex`，确保其内容如下：

[weather_tracker/lib/weather_tracker_web/router.ex](http://media.pragprog.com/titles/passweather/code/weather_tracker/lib/weather_tracker_web/router.ex)

| ​  | ​**defmodule**​ `WeatherTrackerWeb.Router` ​**do**​ |

| ​  | ​**use**​ `WeatherTrackerWeb, :router` |

| ​  |  |

| ​  | pipeline ​*:api*​ ​**do**​ |

| ​  | plug ​*:accepts*​, [​*"*​​*json"*​] |

| ​  | ​**end**​ |

| ​  |  |

| ​  | scope ​*"*​​*/api"*​, WeatherTrackerWeb ​**do**​ |

| ​  | pipe_through ​*:api*​ |

| ​  |  |

| ​  | post ​*"*​​*/weather-conditions"*​, WeatherConditionsController, ​*:create*​ |

| ​  | ​**end**​ |

| ​  | ​**end**​ |

由于 Phoenix 应用程序只提供 RESTful API 调用，你将只有一个 `:api` 管道，用于验证传入负载是否为 `application/json` 类型。往下看，你会注意到 `WeatherConditionsController` 只有在向 `/api/weather-conditions` 发出 POST 请求时才会被调用。有了这些，你就可以运行 `mix phx.server` 并启动 Phoenix 服务器了！让服务器保持运行状态，因为你很快就要发布指标了，并确保你知道工作站的 IP 地址，以便将指标发送到正确的服务器。

现在需要做的就是配置 Nerves 应用程序将指标发布到 Phoenix 服务器，我们就可以查看所有时间序列数据了。让我们回到 Nerves 应用程序并启动它。

## 发布指标

现在我们的 Phoenix 服务器正在监听传入的请求，我们希望在树莓派上运行一些东西，定期从传感器收集并发布指标。类似于我们将 VEML6030 传感器代码拆分到一个单独的 poncho 子项目中，你也会希望将发布器代码拆分到它自己的子项目中。如果你导航回 `sensor_hub_poncho` 项目目录并运行 `mix new publisher`，你将创建一个新的标准 Mix 项目。有了这个，让我们开始设置发布器代码。

### 创建数据发布器




导航到发布者目录后，打开 `lib/publisher.ex` 文件。这个子项目将专注于仅发布传感器数据，因此这个文件将是你唯一需要编辑的文件。就像 `VEML6030` 模块是在固件子项目中启动的 `GenServer` 一样，我们的 `Publisher` 模块也将遵循类似的模式。从高层次来看，`Publisher` 模块也将是一个 `GenServer`，它会定期将传感器数据发布到配置的主机。让我们从实现 `start_link/1` 和 `init/1` 函数开始：

```elixir
defmodule Publisher do
  use GenServer

  require Logger

  def start_link(options \\ %{}) do
    GenServer.start_link(__MODULE__, options, name: __MODULE__)
  end

  @impl true
  def init(options) do
    state = %{
      interval: options[:interval] || 10_000,
      weather_tracker_url: options[:weather_tracker_url],
      sensors: options[:sensors],
      measurements: :no_measurements
    }

    schedule_next_publish(state.interval)

    {:ok, state}
  end

  defp schedule_next_publish(interval) do
    Process.send_after(self(), :publish_data, interval)
  end
end
```

`start_link/1` 函数用于启动 `Publisher` `GenServer` 并为其赋予一个唯一的名称，以便这个单例进程可以通过模块名被引用。在 `init/1` 函数中，你会看到你从提供的选项中提取某些字段并构建 `GenServer` 的状态。调用 `schedule_next_publish/0` 函数会安排一条消息在十秒后（或你决定配置的任何时间间隔）发送给 `self()`（即 `GenServer` 的 PID）。我们稍后会解释为什么这很重要。

![Alex 说：](img/Alex.png)Alex 说：为什么不每秒发布一次传感器数据？

如果你还记得第 3 章，你在 `VEML6030` `GenServer` 的 `init/1` 回调中通过 `:timer.send_interval(1_000, :make)` 调用每秒刷新一次传感器数据。你可能想知道，既然我们以一秒的分辨率捕获测量值，为什么 `Publisher` 模块只每十秒向服务器发送一次数据？

原因在于，对于这个特定项目，十秒的分辨率已经绰绰有余。天气状况是相对缓慢变化的现象，对传感器进行过采样会导致数据库中存储过多数据。例如，如果你每秒存储一组测量值，那么 Nerves 设备每天捕获和发布数据时，数据库中就会产生大约 86,400 行数据。对于某些用例，这可能是必需的，但对于这个应用程序来说，这并非必要。

你可以自己尝试调整数据发布间隔，看看数据库中的数据是什么样子。或者，你甚至可以每秒采样一次传感器，持续十秒，然后对该时间窗口内的结果取平均值，以平滑传感器读数随时间的变化，并仅发布该十秒时间窗口的一个数据点。我们鼓励你尝试数据收集和数据处理方面，看看最终结果如何变化。

现在需要处理的是 `handle_info/2` 回调，以服务 `:publish_data` 消息。接下来让我们添加它及其支持的私有函数：

```elixir
defmodule Publisher do
  ...

  @impl true
  def handle_info(:publish_data, state) do
    {:noreply, state |> measure() |> publish()}
  end

  defp measure(state) do
    measurements =
      Enum.reduce(state.sensors, %{}, fn sensor, acc ->
        sensor_data = sensor.read.() |> sensor.convert.()
        Map.merge(acc, sensor_data)
      end)

    %{state | measurements: measurements}
  end

  defp publish(state) do
    result =
      :post
      |> Finch.build(
        state.weather_tracker_url,
        [{"Content-Type", "application/json"}],
        Jason.encode!(state.measurements)
      )
      |> Finch.request(WeatherTrackerClient)

    Logger.debug("Server response: #{inspect(result)}")

    schedule_next_publish(state.interval)

    state
  end
end
```

`handle_info/2` 回调很简短，将大部分工作委托给支持的私有函数。这些私有函数返回一个更新后的状态映射，因此你可以使用管道运算符组合它们。`measure/1` 函数负责从所有配置的传感器聚合指标，然后用捕获的测量值更新 `GenServer` 状态。然后，它将更新后的状态传递给下一个私有函数 `publish/1`，该函数利用 HTTP 库 `Finch` 将数据发送到配置的 URL（数据使用 `Jason` 库转换为 JSON）。

你应该注意的一行是管道链的最后一个元素 `Finch.request(WeatherTrackerClient)`。这个函数调用就是向我们的服务器发出 HTTP 请求的地方。为了进行此 HTTP 调用，`Finch` 需要一个正在运行的连接池（在这种情况下，连接池可以通过名称 `WeatherTrackerClient` 访问）。要使用 `Finch` HTTP 库，你需要更新发布者子项目中的 `mix.exs` 文件，并在依赖列表中包含 `{:finch, "~> 0.6.3"}` 和 `{:jason, "~> 1.2.2"}`。现在让我们将数据发布 `GenServer` 和 `Finch` 连接池添加到固件项目的监督树中，以使其端到端工作。

### 将其接入固件项目

要完成此应用程序的 Nerves 部分，请在 `sensor_hub` 子项目中打开 `lib/sensor_hub/application.ex`，并将模块更新如下：

```elixir
defmodule SensorHub.Application do
  ...

  alias SensorHub.Sensor

  ...

  def children(_target) do
    [
      {SGP30, []},
      {BMP280, [i2c_address: 0x77, name: BMP280]},
      {VEML6030, %{}},
      {Finch, name: WeatherTrackerClient},
      {
        Publisher,
        %{
          sensors: sensors(),
          weather_tracker_url: weather_tracker_url()
        }
      }
    ]
  end

  defp sensors do
    [Sensor.new(BMP280), Sensor.new(VEML6030), Sensor.new(SGP30)]
  end

  defp weather_tracker_url do
    Application.get_env(:sensor_hub, :weather_tracker_url)
  end

  ...
end
```

从更新后的 `children/1` 函数中可以看到，我们现在有一个条目用于我们在上一节编写的 `Publisher` `GenServer` 模块，以及一个将处理创建 HTTP 连接池的 `Finch` 进程。现在需要做的最后一件事是更新 `sensor_hub/config/target.exs` 文件，并包含一个 `:weather_tracker_url` 的配置条目，你在 `SensorHub.Application` 模块底部看到了对它的引用。

话虽如此，请将以下内容添加到 `sensor_hub/config/target.exs` 中，并将 `<SERVER_IP_ADDRESS>` 替换为你的 Phoenix 服务器在局域网上的 IP 地址：

```elixir
config :sensor_hub, :weather_tracker_url,
  "http://<SERVER_IP_ADDRESS>:4000/api/weather-conditions"
```



最后，你需要更新 `sensor_hub` 子项目中的 `mix.exs` 文件，以包含新的 poncho 项目依赖。就像处理其他 poncho 项目依赖一样，使用 `:path` 选项来包含 `:publisher` 子项目：

```elixir
defp deps do
  [
    # Dependencies for all targets
    ...

    # Dependencies for all targets except :host
    {:publisher, path: "../publisher", targets: @all_targets},
    ...

    # Dependencies for specific targets
    ...
  ]
end
```

现在剩下的就是烧录固件并将其上传到树莓派。和之前一样，请确保已导出 `MIX_TARGET` 环境变量，然后运行以下命令：

```bash
$ mix firmware
$ mix upload
$ ssh hub.local
```

通过 SSH 连接到设备后，在你的 IEx 会话中运行以下命令，以附加到默认的 Nerves 日志记录器后端，并查看返回到你的 Nerves 设备的服务器响应：

```elixir
iex(1)> RingLogger.attach()
:ok

19:28:48.411 [debug] Server response: {:ok, %Finch.Response{..., status: 201}}

19:28:58.855 [debug] Server response: {:ok, %Finch.Response{..., status: 201}}

iex(2)> exit()
```

通过在 Nerves 设备上运行 `RingLogger.attach()`，你可以看到从 Publisher GenServer 输出的调试日志消息，这些消息会告诉你你的设备正在与 Phoenix 应用程序通信。如果你看到除了 `status: 201` 以外的任何内容，你就知道应用程序的服务端存在问题，可以从那里开始调试。如果你看到类似以下的内容，那么你就知道 Nerves 应用程序配置有问题，因为它无法与 Phoenix 服务器通信。

```elixir
iex(1)> RingLogger.attach()
:ok
19:33:11.235 [debug] Server response: {:error, %Mint.TransportError{...}}
```

如果你确实看到了这个，请确保你在配置中设置的 IP 地址是局域网上服务器的实际 IP 地址，并且端口号也设置正确。

## 轮到你了

在本章中，我们构建了用于接收所有 Nerves 传感器数据的 Phoenix 服务器应用程序。得益于 TimescaleDB，传感器数据随后作为时间序列数据存储到 Postgres 中。

### 你构建了什么

本章开始时，你创建了一个 Docker Compose 栈，用于启动一个预装了 TimescaleDB 扩展的 Postgres 容器。你还确保在 YAML 清单文件中添加了卷条目，以便你的时间序列数据在应用程序重启后得以持久化。然后，你通过一个编写的 Phoenix 后端应用程序利用了这个 Postgres 实例。一旦 Ecto 迁移、模式、Phoenix 上下文和控制器组合在一起，你就准备好接收时间序列数据了。

接下来，你将注意力转回 Nerves 应用程序，并添加了一个额外的 poncho 子项目，用于定期发布传感器数据。在为数据发布 GenServer 添加了一些次要配置后，你能够从 IEx 会话日志中看到数据正在成功回流。

### 为什么这很重要

本章标志着一个重要的里程碑，因为你终于拥有了一套完全端到端工作的技术栈。树莓派上的 Nerves 应用程序能够捕获传感器数据，并通过无线局域网将其发布到 Phoenix 服务器，而 Phoenix 应用程序能够将所有数据持久化到数据库中。令人惊叹的是，你能够在两个平台上使用相同的编程语言，而无需依赖任何逃生舱口。Elixir 在后端和嵌入式设备上（得益于 Nerves）同样强大。

### 下一步

现在你已经有了从树莓派流向 Phoenix 后端的数据，剩下的就是将所有这些数据可视化。你可能注意到 WeatherConditions Phoenix 上下文中没有读取操作。原因是你将利用一个功能极其强大的可视化服务，名为 Grafana。幸运的是，Grafana 在 Docker 容器中运行良好，因此你将更新你的 Docker Compose 栈以包含 Grafana，并轻松地将你的 Nerves 传感器中心捕获的所有天气数据可视化。话虽如此，请确保将你的 Nerves 传感器中心插在某个有趣的地方几个小时，这样你将有足够的时间序列数据通过 Grafana 展示出来。

#### 脚注

[[50]](#f_0030.xhtml_FNPTR-50) [`hex.pm/packages/ecto`](https://hex.pm/packages/ecto)

[[51]](#f_0030.xhtml_FNPTR-51) [`docs.docker.com/get-docker/`](https://docs.docker.com/get-docker/)

[[52]](#f_0030.xhtml_FNPTR-52) [`docs.docker.com/compose/install/`](https://docs.docker.com/compose/install/)

[[53]](#f_0031.xhtml_FNPTR-53) [`docs.docker.com/get-started/overview/`](https://docs.docker.com/get-started/overview/)

[[54]](#f_0032.xhtml_FNPTR-54) [`docs.timescale.com/api/latest/hypertable/create_hypertable/`](https://docs.timescale.com/api/latest/hypertable/create_hypertable/)

[[55]](#f_0032.xhtml_FNPTR-55) [`dashbit.co/blog/how-we-verify-webhooks`](https://dashbit.co/blog/how-we-verify-webhooks)

[[56]](#f_0032.xhtml_FNPTR-56) [`hexdocs.pm/phoenix/Phoenix.Controller.html`](https://hexdocs.pm/phoenix/Phoenix.Controller.html)

版权所有 © 2022, The Pragmatic Bookshelf.

# 第 5 章

整合一切

随着 Nerves 设备定期向我们的 Phoenix 应用程序发送数据，剩下的就是在仪表板中呈现所有这些时间序列数据。幸运的是，Grafana 既是开源的，又非常擅长在可配置的可视化（如折线图、饼图、热图和仪表盘等）中展示数据（尤其是时间序列数据）。

让我们首先将 Grafana 添加到 Docker compose 栈中，并使其能够从 Postgres 实例中获取数据。

## 将 Grafana 添加到 Docker Compose

与 TimescaleDB 类似，我们可以轻松地在容器内运行 Grafana，只需在需要的地方挂载相应的卷，以便 Grafana 能够在重启后持久化仪表板更改。我们将利用 Docker Hub 上的 Docker 镜像，并将这个额外的服务添加到我们的 YAML `docker-compose.yml` 清单文件中。^([[57]](#f_0039.xhtml_FOOTNOTE-57))

打开 `docker-compose.yml` 并添加以下内容：

```yaml
version: '3.3'

services:
  postgres:
    ...

  grafana:
    image: grafana/grafana:8.0.5
    depends_on:
      - postgres
    ports:
      - '3000:3000'
    volumes:
      - grafana-data:/var/lib/grafana

volumes:
  ...
  grafana-data: {}
```

与我们定义 `postgres` 服务的方式类似，我们定义新的 `grafana` 服务，并指定该服务应使用哪个 Docker 镜像。在撰写本文时，8.0.5 版本是 Grafana 的最新版本。我们还指定了一个 `depends_on` 子句，让 Docker Compose 知道此服务应在 Postgres 之后启动，因为仪表板将依赖于从 Postgres 读取数据。我们还指定该服务应可通过主机工作站的 3000 端口访问，最后我们定义了卷，这样当 Docker Compose 栈重启时，我们不会丢失仪表板。



完成上述配置后，只需使用 `docker-compose up` 启动更新后的 Docker Compose 堆栈即可。如果你的 Docker Compose 堆栈仍在运行并收集数据，请按 `Control+C` 停止它，然后运行 `docker-compose up`。Docker 完成下载新的容器镜像后，导航至 `localhost:3000`，我们将开始探索数据（默认情况下，Grafana 的用户名和密码均为 `admin`）。

## 使用 SQL 探索数据

导航至 `http://localhost:3000` 后，将鼠标悬停在左侧导航栏的“Configuration”按钮上，并选择“Data Sources”（你也可以直接导航至 `http://localhost:3000/datasources`，而无需通过侧边菜单）。

Grafana 的这一部分用于配置 Grafana 可以与之通信以检索和显示数据的持久化数据源。虽然 Grafana 支持多种数据源，但我们感兴趣的是 Postgres。点击“Add data source”按钮，然后搜索 Postgres，如下图所示：

![images/find_data_source.png](img/find_data_source.png)

找到后，选择它并按照下图所示配置数据源：

![images/configure_data_source.png](img/configure_data_source.png)

请确保将 TimescaleDB 选项切换为启用状态，以便 Grafana 知道它正在使用的 Postgres 实例支持 TimescaleDB 时间序列查询，并使用与 Phoenix 后端相同的用户名和密码（如果你没有提供自己的凭据，则用户名和密码都应为 `postgres`）。同时请确保禁用 TLS/SSL 模式，因为此应用堆栈并非在公共互联网上运行，在局域网上使用不安全的传输方式对于本项目的目的来说是可以接受的。完成所有这些操作后，点击底部的“Save & Test”按钮，并确保 Grafana 报告“Database Connection OK”。Postgres 数据源设置完成后，我们就可以开始探索 Postgres 数据库了。

### 检查环境 CO2

虽然 Grafana 可以在很短的时间内创建出色的仪表板，但它也提供了一种很好的方式来进行临时查询并探索已配置数据源中的数据。让我们通过将鼠标悬停在侧边导航的指南针图标上并点击“Explore”菜单项（或直接导航至 `http://localhost:3000/explore`）来试用一下。进入“Explore”页面后，按如下方式填写查询构建器：

![images/co2_levels_explore.png](img/co2_levels_explore.png)

在预览结果之前，让我们先了解一下这里使用查询构建器做了什么。首先，我们告诉 Grafana 查询 `weather_conditions` 表，并专门从该表中 `SELECT` `co2_eq_ppm` 列。时间列和 WHERE 选项保持原样，因为 Grafana 的默认值对于此查询来说已经足够。

查询构建完成后，点击屏幕右上角的“Run query”按钮并观察结果。以下是我运行查询并绘制捕获数据后得到的结果：

![images/co2_graph.png](img/co2_graph.png)

在我特定的实例中，我在撰写本章时将传感器集线器放在办公室里，并观察 SGP30 传感器测量的 CO2 水平。有趣的是，当我在办公室里没有打开窗户时，CO2 水平以稳定的速率上升。一旦我打开办公室窗户，CO2 PPM 测量值在大约五分钟内就下降了近 100 个点。请随意探索和调查其他传感器数据点，并尝试将数据与环境中发生的事件关联起来。

现在我们已经了解了如何探索时间序列数据，让我们从进行临时数据库查询切换到让仪表板自动呈现我们感兴趣的所有数据点。

## 创建天气仪表板

开箱即用的 Grafana 可以生成适用于不同类型数据的各种可视化图表。你可以创建条形图、统计面板、仪表盘、热图、折线图等等。为了熟悉 Grafana 提供的几种可视化类型，你将创建一个利用统计面板、仪表盘和时间序列图表类型的仪表板。我们将在本章中构建的最终产品将如下所示：

![images/complete_dashboard.png](img/complete_dashboard.png)

如果你想让仪表板具有自己的风格并希望不同的外观，请随意偏离说明。话虽如此，让我们从创建“Current Measurements”行面板开始。

### 添加统计面板

要创建你的第一个 Grafana 仪表板，请将鼠标悬停在侧边导航的加号图标上并选择“Dashboard”。点击后，你将看到一个空白仪表板以及“Add an empty panel”或“Add a new row”的选项。选择“Add a new row”，然后将鼠标悬停在该行上并点击齿轮图标，将其命名为“Current Measurements”。完成后，点击右上角标有“Add panel”的按钮以创建新面板，如图像所示。

![images/new_panel.png](img/new_panel.png)

点击“Add panel”按钮后，你将看到与首次创建仪表板时相同的选项。这次，点击“Add an empty panel”按钮。你现在应该处于“Edit Panel”页面，以便配置新面板。由于这将是一个统计面板，请点击右上角的下拉菜单，将可视化类型（默认选择的类型是“Time Series”）更改为“Stat”。统计面板将显示所选时间范围内数据库中的最后一个非空值。在“Edit Panel”页面上要做的第一件事是填写查询构建器，使其如下所示：

![images/stat_panel_query_builder.png](img/stat_panel_query_builder.png)

填写查询构建器后，你应该会看到数据填充到上方的统计面板中。既然它现在显示数据，请随意浏览右侧菜单并自定义面板。请务必为面板提供标题，将单位设置为“Lumens (Lm)”，如果你不希望统计面板在光传感器接收到大量光线时改变颜色，请移除默认的颜色阈值。

配置好统计面板后，点击右上角的“Apply”按钮，并通过拖动面板右下角来调整面板大小。现在一个统计面板已经创建好了，你可以轻松地复制它并稍微调整查询构建器以显示不同的数据点。要复制统计面板，请点击面板标题，转到“More...”菜单，然后选择“Duplicate”。然后你可以通过再次点击标题并选择“Edit”来编辑复制的面板。在查询构建器中，你可以输入 `altitude_m` 来显示海拔高度（请务必更改单位和标题，以免混淆哪个面板是哪个）。作为参考，本节开头的最终仪表板可视化图中包含了环境光、海拔和大气压的统计面板。

完成后，让我们尝试一下仪表盘可视化类型。

### 添加仪表盘

与之前类似，首先点击左上角的“Add panel”按钮，并将空白面板移动到你刚刚创建的统计面板下方。然后点击“Add an empty panel”，并从可视化下拉菜单中选择“Gauge”。与统计面板类似，填写查询构建器，但这次选择 `temperature_c` 列。

填写标题和单位字段后，转到“Thresholds”部分并按如下方式填写：

![images/gauge_thresholds.png](img/gauge_thresholds.png)



你可以通过点击彩色圆圈并为每个阈值选择一种颜色来设置其颜色。同时，请确保将 `Min` 设置为 `0`，`Max` 设置为 `50`，并将 `Show threshold labels` 设置为启用状态。完成这些设置后，你应该会得到一个类似这样的仪表盘：

![images/gauge_sample.png](img/gauge_sample.png)

与统计面板一样，你可以复制刚刚创建的仪表盘，并编辑选中的列以显示 `CO2` 和 `TVOC` 测量值的仪表盘。请随时参考本节开头的截图来设置这些面板的阈值。现在，完成气象站仪表盘只剩下绘制一些随时间变化的测量值了。我们接下来就做这个。

### 添加折线图

与之前一样，首先点击 `Add panel` 按钮，然后选择 `Add a new row`。为该行设置标题为 `Over Time Records`，并将其拖动到仪表盘的底部（在拖动之前，你需要折叠该行，否则它会固定在原位）。完成后，再次点击 `Add panel` 按钮，然后点击 `Add an empty panel`。由于 `Time series` 是 Grafana 中的默认可视化类型，你无需更改任何设置即可在折线图中绘制时间序列数据。

与之前的可视化一样，填写查询构建器，并输入 `temperature_c` 作为要绘制的所需列。完成后，为面板输入一个标题，并确保将单位设置为 `Celsius (°C)`。完成这些后，你应该会得到一个类似这样的可视化效果：

![images/time_series_temp_plot.png](img/time_series_temp_plot.png)

一旦你按照自己的喜好设置好时间序列图，就可以继续复制它来绘制 `CO2` 和 `TVOC` 水平。虽然统计和仪表盘可视化仅显示最后一个非空值，但时间序列图将绘制所选时间范围内所有持久化的数据点。你可以通过在右上角的下拉菜单中选择所需的时间范围来自定义可见的时间窗口。

### 总结

在仪表盘页面，你可以通过点击 `Add panel` 按钮旁边的 `Save dashboard` 按钮来保存仪表盘的当前状态，或者你可以添加额外的可视化面板。从这里开始，这取决于哪些数据点对你特别重要，以及你希望如何呈现这些信息。你甚至可以让 Grafana 在环境读数达到某个阈值时发送通知。^([[58]](#f_0039.xhtml_FOOTNOTE-58))

如果你想导入本节开头展示的仪表盘，请务必查看此项目的 GitHub 源码。^([[59]](#f_0039.xhtml_FOOTNOTE-59)) 该仓库中的 JSON 仪表盘定义可以使用 Grafana 导入工具导入，该工具可在 `http://localhost:3000/dashboard/import` 找到。你也可以通过点击时间范围下拉菜单旁边的齿轮图标来导出你的仪表盘。进入仪表盘设置页面后，你可以转到 `JSON Model` 选项卡并提取仪表盘的 JSON 定义。然后可以将其保存到版本控制中，以便在未来的任何 Grafana 部署中加载此仪表盘。

## 动手实践

恭喜你完成了基于 Nerves 的气象站的设置，并使其端到端运行起来！现在你已经拥有了一个完整的气象站解决方案（从数据收集到展示），很容易就能看出为什么 Elixir 和 Nerves 是物联网应用如此引人注目的技术栈，以及它们为何如此适合这类问题。从 Elixir 的 `GenServer` 和监督结构，到 Nerves 开箱即用的无线上传设备固件镜像的能力，整个开发体验都经过了优化，以实现最佳的生产力和可靠性。

### 你构建了什么

在本章中，你通过将 Grafana 添加到技术栈中，完成了气象站项目。有了 Grafana 并连接到 `Postgres+TimescaleDB`，你能够创建仪表盘来展示 Nerves 设备捕获的时间序列测量值。随着这最后一块拼图的到位，你拥有了一套端到端的解决方案，可以捕获、持久化和查看由你的树莓派收集的天气数据。

### 为什么这很重要

这是项目中的一个重要里程碑，因为它展示了基于 Nerves 的气象站作为完整物联网解决方案的能力。使用 Elixir 编程语言，你能够从嵌入式设备捕获和发布指标。并且使用相同的编程语言，你能够将这些数据持久化到时间序列数据库中。这证明了 Elixir 编程语言和 Erlang 虚拟机非常适合广泛的问题领域。可靠性、容错性和高效的开发体验这些基本承诺，在嵌入式设备和后端 API 的背景下得到了充分展示。

### 下一步

现在你已经有了高效的开发工作流程和一个可运行的 Nerves 设备，下一步由你决定。你可以连接其他 I2C Qwiic 传感器或 LCD 屏幕，^([[60]](#f_0039.xhtml_FOOTNOTE-60)) 你可以部署一组 Nerves 设备并聚合所有设备的指标，或者你甚至可以尝试将相同的 Nerves 应用部署到其他嵌入式设备上，比如 BeagleBone Black。^([[61]](#f_0039.xhtml_FOOTNOTE-61)) 通过理解如何开发、组织和部署 Nerves 应用，你应该能够胜任各种嵌入式 Elixir+Nerves 项目。我们鼓励你探索 Nerves 框架的诸多方面，并构建更健壮、更可靠的 Nerves 应用。

#### 脚注

[[57]](#f_0036.xhtml_FNPTR-57)

[`hub.docker.com/r/grafana/grafana`](https://hub.docker.com/r/grafana/grafana)

[[58]](#f_0038.xhtml_FNPTR-58)

[`grafana.com/docs/grafana/latest/alerting/notifications/`](https://grafana.com/docs/grafana/latest/alerting/notifications/)

[[59]](#f_0038.xhtml_FNPTR-59)

[`github.com/akoutmos/nerves_weather_station`](https://github.com/akoutmos/nerves_weather_station)

[[60]](#f_0039.xhtml_FNPTR-60)

[`www.sparkfun.com/qwiic`](https://www.sparkfun.com/qwiic)

[[61]](#f_0039.xhtml_FNPTR-61)

[`beagleboard.org/black`](https://beagleboard.org/black)

版权所有 © 2022, The Pragmatic Bookshelf。谢谢！

我们希望你喜欢这本书，并且已经在思考接下来想学什么。为了帮助你更容易地做出决定，我们为你准备了这份礼物。

现在就访问 [`pragprog.com`](https://pragprog.com)，并使用优惠券代码 `BUYANOTHER2022` 在你的下一本电子书上节省 30%。在禁止或限制的地区，此优惠无效。此优惠不适用于《The Pragmatic Programmer》电子书的任何版本。

如果你想与世界分享你的专业知识，为什么不向我们提出一个写作想法呢？毕竟，我们许多最优秀的作者最初都是我们的读者，就像你一样。凭借 50% 的版税、世界级的编辑服务和值得信赖的声誉，你没有任何损失。今天就访问 [`pragprog.com/become-an-author/`](https://pragprog.com/become-an-author/) 以了解更多信息并开始吧。

我们感谢你持续的支持，并希望很快再次收到你的来信！

The Pragmatic Bookshelf

![images/Coupon.png](img/Coupon.png)

## 你可能感兴趣的…

*选择封面以获取更多信息*

### 用 Go 编写强大的命令行应用

![](http://pragmaticprogrammer.com/titles/rggo)

使用 Go 编程语言编写你自己的快速、可靠且跨平台的命令行工具。Go 可能是自动化任务、分析数据、解析日志、与网络服务通信或满足其他系统需求的最快——也可能是最有趣的方式。创建各种与文件交互、连接服务和管理外部进程的命令行工具，同时使用测试和基准测试来确保你的程序快速且正确。

Ricardo Gerardi



(508 页) ISBN: 9781680506969 $45.95

### Pythonic Programming

![](http://pragmaticprogrammer.com/titles/dzpythonic)

遵循经过验证且高效的 Pythonic 编程技巧，让你优秀的 Python 代码变得更出色。避免那些通常不被 Python linter 和代码格式化工具检测到的逻辑错误，例如在长列表中频繁查找数据、不恰当地使用局部和全局变量，以及错误处理用户输入。探索一些罕见的语言特性，如 rational numbers、set comprehensions、counters 和 pickling，它们可能会提升你的生产力。了解如何在你的 Python 代码中应用通用的编程模式，包括缓存。成为一名优于平均水平的 Python 程序员，开发出自文档化、可维护、易于理解、运行速度快且难以出错的程序。

Dmitry Zinoviev

(150 页) ISBN: 9781680508611 $26.95

### Concurrent Data Processing in Elixir

![](http://pragmaticprogrammer.com/titles/sgdpelixir)

学习在 Elixir 中编写并发代码的不同方法，提升你的应用程序性能，同时不牺牲可扩展性或容错性。大多数项目都能从运行后台任务和并发处理数据中受益，但 OTP 和各种库的世界可能充满挑战。应该使用哪个 Supervisor 和什么策略？GenServer 怎么样？也许你需要背压，但 GenStage、Flow 或 Broadway 是更好的选择吗？你将学到回答这些问题所需的一切知识，立即开始构建高度并发的应用程序，并编写出不仅快速，而且能抵御错误、易于扩展的代码。

Svilen Gospodinov

(174 页) ISBN: 9781680508192 $39.95

### Testing Elixir

![](http://pragmaticprogrammer.com/titles/lmelixir)

Elixir 提供了新的范式，并挑战你以非常规方式进行测试。从 ExUnit 开始：它几乎涵盖了编写测试所需的一切，从单元测试到集成测试，覆盖所有细节层次，但前提是你知道如何充分利用它——我们将向你展示如何做到。探索测试 Elixir 特有的挑战，例如基于 OTP 的模块、异步代码、基于 Ecto 的应用程序和 Phoenix 应用程序。探索像 Mox（用于模拟）和 StreamData（用于基于属性的测试）这样的新工具。掌握了这些知识，你就可以创建能为你的生产周期增加价值并防止回归的测试套件。

Andrea Leopardi 和 Jeffrey Matthias

(262 页) ISBN: 9781680507829 $45.95

### Help Your Boss Help You

![](http://pragmaticprogrammer.com/titles/kkmanage)

培养与经理打交道时更高效的习惯。作为商业世界的专业人士，你关心的是以正确的方式完成工作。你的工作质量对你很重要，无论是作为专业人士还是作为个人。你所在的公司关心赚钱，你的老板也基于此进行评估。有时这些目标会重叠，但不同的优先级意味着冲突是不可避免的。采取具体步骤，与你的经理建立一种有助于双方成功的关系。

Ken Kousen

(160 页) ISBN: 9781680508222 $26.95

### Web Development with Clojure, Third Edition

![](http://pragmaticprogrammer.com/titles/dswdcloj3)

如今，越来越多的开发者采用 Clojure 作为 Web 开发平台。通过创建一系列复杂度递增的 Web 应用程序，探索使用现代函数式语言进行 Web 开发的完整过程，亲身体验是什么让 Clojure 如此令人向往。这本全面更新的第三版揭示了快速发展的 Clojure 生态系统中的变化，并提供了对 Clojure Web 技术栈的实用、完整的讲解。

Dmitri Sotnikov 和 Scot Brown

(468 页) ISBN: 9781680506822 $47.95

### Hands-on Rust

![](http://pragmaticprogrammer.com/titles/hwrust)

Rust 是一门令人兴奋的新编程语言，它结合了 C 语言的强大功能、内存安全、无畏并发和生产力提升——而学习它的最好方式莫过于制作游戏。本书的每一章都提供了从“Hello, World”到构建完整地牢探索游戏的动手实践项目。通过本书，你将学到适用于其他引擎（包括 Unity 和 Unreal）的游戏开发技能。

Herbert Wolverson

(342 页) ISBN: 9781680508161 $47.95

### Modern Front-End Development for Rails

![](http://pragmaticprogrammer.com/titles/nrclient)

通过丰富、引人入胜的客户端交互，改善你的 Rails 应用程序的用户体验。学习使用 Rails 6 工具，简化复杂的 JavaScript 生态系统。使用 Hotwire、Turbo、Stimulus 和 Webpacker 构建用户交互比以往任何时候都更容易。你可以在不增加太多复杂性的情况下添加出色的前端效果。使用 React 构建更复杂的客户端功能集。利用这些强大的选项，为不同层次的客户端需求构建你的代码结构。今天就将它添加到你的工具箱中吧！

Noel Rappin

(396 页) ISBN: 9781680507218 $45.95

* * *
