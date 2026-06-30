# Rails、Angular、Postgres 与 Bootstrap：强大、高效且实用的全栈 Web 开发指南





## 对《Rails, Angular, Postgres, and Bootstrap》的早期赞誉

对于任何想利用当代普及技术来实际理解全栈开发的人来说，本书都是一个绝佳的资源。作者能够以如此有建设性和凝聚力的方式，涵盖如此多不同的软件组件，这一点尤其令我印象深刻。作为一名大部分时间都花在数据层上的工程师，我从中获得了关于典型应用堆栈其他层级的诸多有用见解。

**Matthew Oldham**
数据架构总监，Graphium Health

一本探讨如何将 Angular 集成到 Rails 中的书，正是我期待已久的，而这里的内容确实超越了现有的在线教程。和作者一样，我习惯将不同的数据库管理系统视为彼此相似的黑盒子，而这本书让我重新思考了这种思路。我强烈推荐这本书给那些想尝试 Angular 并利用 PostgreSQL 高级功能的 Rails 开发者。

**Nigel Lowry**
公司董事，Lemmata

《Rails, Angular, Postgres, and Bootstrap》是所有对全栈开发感兴趣的软件工程师的强大资源。无论你在技术栈的每一层水平如何，你都将获得一种能立即应用于你项目的新技术。

**Simeon Willbanks**
首席软件工程师，Stitch Fix

这本书为初学者开发者提供了坚实的步骤，让“你的”应用程序运行起来，并能够亲自动手看到/实践。我向那些刚开始学习 Angular 的 Rails 开发者推荐这本书。

> ► **Maricris Nonato**
> 高级 Ruby on Rails 开发者，Premiere Speakers Bureau




## 致谢

我首先要感谢我的妻子艾米，她给了我鼓励和空间，让我每天早晨都有时间撰写这本书。

我还要感谢我的编辑法希达·拉希德，她负责管理从最初作为客户服务应用程序功能需求文档开始的项目，并帮助我将其转变为一本实用的书。

我还要进一步感谢许多审阅了本书进行中版本的人，包括克里斯·霍夫曼、大卫·麦克莱恩、J.丹尼尔·阿什顿、雅各布·蔡、约翰·卡特、玛丽克里斯·诺纳托、马修·奥尔德姆、内尔·沙姆雷尔、奈杰尔·洛瑞、西蒙·威尔班克斯和杰里米·弗伦斯（他有特别的见解，我希望我已很好地反映出来）。还要特别感谢在本书测试版中指出错误（包括一些相当令人尴尬的遗漏）的各种读者：安德烈·布法洛·里瓦、布拉德福德·贝克、布伦特·诺德奎斯特、C.R.迈尔斯、克里斯·麦肯、哈里·乔里、J.丹尼尔·阿什顿、杰米·芬莱、赫苏斯·阿尔克、约翰·里昂斯、迈克尔·波普、纳龙萨克·吉拉加鲁旺、尼克·克莱德、帕特里克·乔伊斯、拉夫斯·马丁、塞尔宁·范德克罗尔、斯蒂芬·劳埃德和沃尔克·维甘德。

最后，我要感谢你将在本书中学习的软件的贡献者们。那些抽出自己的空闲时间来开发Ruby、Rails、Postgres、Angular、Bootstrap、PhantomJS、Teaspoon、Poltergeist、Devise、Capybara、RSpec、Angular-UI、Database Cleaner、Bower以及所有其他开源软件的人，数量太多，无法在此一一列出，但没有他们的工作，大多数开发者将很难完成他们的工作。

# 引言

想想你最擅长应用中的哪个部分。如果你是一名Rails开发者，你很可能更喜欢后端，也就是驱动应用程序业务逻辑的Ruby代码。如果你对数据库也同样感到舒适，比如调整查询和使用数据库系统的高级功能呢？如果你*也*对制作动态、可用、吸引人的用户界面所需的JavaScript和CSS感到舒适呢？

如果你在应用技术栈的每一层都拥有这种舒适度，你将作为一名开发者拥有强大的能力，能够快速生产高质量的软件。你解决问题的能力将不会受限于单一框架所提供的工具，你也不会因为需要难以找到的专家来帮助你处理那些实际上很简单的工程任务而束手无策。

Rails框架鼓励开发者不要过于深入地研究数据库。Rails引导你远离JavaScript框架，转而采用其*点缀*方法，即所有内容都在服务器端渲染。本书将让你大开眼界，了解你可以用数据库完成的所有事情，并将你引向一条包含JavaScript框架的道路。以Rails作为你工作的基础，你将学习如何拥抱应用技术栈的所有其他部分。

#### 应用技术栈

许多Web应用程序——特别是那些使用Ruby on Rails构建的——采用分层架构，通常称为*技术栈*，因为大多数图表（比如我们在本书中使用的图表）都将各层描绘为堆叠的方块。

| 层级 |
|---|
| 用户界面 |
| 中间件 |
| 数据存储 |

Rails代表了技术栈的中间层，被称为*中间件*。这是应用程序核心逻辑所在的地方。技术栈的底层——数据存储——是应用程序保存和处理的重要数据所在的地方。这通常是一个关系数据库管理系统（RDBMS）。技术栈的顶层是用户界面。在Web应用程序中，这是提供给浏览器的HTML、CSS和JavaScript。

技术栈的每一部分在使软件变得有价值方面都扮演着至关重要的角色。数据存储是组织最重要的资产——其数据——的规范位置。即使组织失去了所有源代码，只要它保留了数据，它仍然可以生存。然而，失去所有数据将是灾难性的。

技术栈的顶层也很重要，因为这是用户查看和输入数据的方式。对用户来说，用户界面*就是*数据库。一个优秀的用户界面和一个糟糕的用户界面之间的区别，可能意味着快乐的用户和恼怒的用户、准确的数据和不可靠的数据、成功的产品和惨败的区别。

剩下的就是大多数开发者感到最舒适的部分：中间件。构造不良的中间件很难改变，这意味着变更成本很高，从而组织应对变更的能力就更加困难。

技术栈的每一部分在使软件成功方面都扮演着重要角色。作为一名Rails开发者，你已经积累了许多技巧，使中间件尽可能高质量。Rails（和Ruby）使得编写整洁、可维护的代码变得容易。

深入挖掘技术栈的另外两个部分将对你作为开发者大有裨益。你的工具箱里将有更多的工具，使你更加高效。当你*确实*能接触到专家时，你与他们的合作也会轻松得多，因为你已经很好地掌握了数据库和前端。这正是你将在本书中学到的。当你读完后，你将对应用程序开发有一个整体的视角，并将拥有一套新的、强大的工具来补充你的Rails知识。有了这种整体视角，你可以轻松地构建看似复杂的功能，有时甚至轻而易举。

你将学习*PostgreSQL*、*AngularJS*和*Bootstrap*，但你可以将这里学到的许多经验应用于其他数据存储、JavaScript库和CSS框架。除了看到这些特定工具的强大功能之外，你还会鼓起勇气去思考编写超出Rails所提供的软件。

# PostgreSQL、Angular和Bootstrap：我们技术栈中缺失的部分

如果你只用数据库创建表、插入数据和查询，那么当你看到还能做什么时，你会感到兴奋。同样，如果你在Web视图中所做的只是向服务器渲染的HTML中添加一些jQuery调用，那么当你拥有一个功能完备的JavaScript框架时，你会惊讶于只需很少的代码就能做到什么。最后，如果你一直在手动编写自己的CSS，像Bootstrap这样的框架会让你的生活简单得多，你的视图看起来和感觉也会好得多。

在本书中，我们将专注于PostgreSQL（或简称*Postgres*）作为我们的数据存储——技术栈的底层——以及AngularJS（或简称*Angular*）和Bootstrap作为我们的前端——技术栈的顶层。这些技术中的每一种都广泛使用且功能强大。你很可能在现实世界中遇到它们，它们各自强调了你可以用来交付优秀软件的各种功能，超出了Rails所提供的范围。

选择这些技术后，我们的应用技术栈如下所示：

| Angular | Bootstrap |
|---|---|
| Rails | |
| Postgres | |

在每一章中，我们将重点介绍我们将要关注的技术栈部分，并指出你将学习的这些技术的各个方面。并非每一章都会关注技术栈的所有部分，因此在每章开始时，你会看到一个像这样的学习路线图：

![](img/b4e857d1863b7452330f13fed81e7cd5_12_0.png)

让我们从PostgreSQL开始，先体验一下它们各自能提供什么。

# PostgreSQL

PostgreSQL是一个开源的SQL数据库，于1997年发布。它支持许多在其他流行的开源数据库（如MySQL¹）或商业数据库（如Microsoft SQL Server）²中找不到的高级功能。以下是你将学到的一些功能（我将向你展示如何在Rails中使用它们）：

# 检查约束

你可以在表列上创建比`not null`更复杂的约束。例如，你可以要求用户的电子邮件地址必须位于特定域上（我们将在[第2章，保护登录数据库，第25页](https://www.example.com/)中看到），美国地址中的州必须完全以两个大写字母编写，或者地址中的州必须已经在允许的州代码列表中。

虽然你可以用Rails来完成此操作，但在数据库层执行此操作意味着代码中的任何错误、任何现有脚本、任何在控制台上的开发者以及任何未来的程序都无法将错误数据放入你的数据库。这种数据完整性仅靠Rails本身是无法实现的。

# 高级索引

在许多数据库系统中，你只能对数据库列中的值进行索引。在Postgres中，你可以对转换后的值进行索引。例如，你可以对某人姓名的小写版本进行索引，这样不区分大小写的搜索速度与精确匹配搜索一样快。我们将在[第3章，使用快速查询，第33页](https://www.example.com/)中看到这一点。

#### 物化视图

数据库视图是基于SELECT语句的逻辑表。在Postgres中，物化视图是一种内容存储在实际表中的视图——访问物化视图不会像普通视图那样再次运行查询。我们将在[第9章，缓存复杂查询，第151页](https://www.example.com/)中使用一个。

# 高级数据类型

Postgres支持枚举类型、数组和字典（称为HSTORE）。在大多数数据库系统中，你必须使用单独的表来建模这些数据结构。

¹ [https://www.mysql.com/](https://www.mysql.com/)
² [http://www.microsoft.com/en-us/server-cloud/products/sql-server/](http://www.microsoft.com/en-us/server-cloud/products/sql-server/)

# 自由格式的JSON...可被索引

Postgres支持JSON数据类型，允许你在列中存储任意数据。这意味着你可以将Postgres用作文档数据存储，或者用于存储不符合严格模式的数据（否则你就得使用另一种类型的数据库）。并且，通过使用JSONB数据类型，你可以确保JSON字段能像结构化表字段一样被索引。

虽然在Rails中你可以使用TEXT数据类型将哈希序列化为JSON，但你无法查询它们，当然也无法索引它们。JSONB字段不仅能与Rails之外的许多系统互操作，还提供了出色的性能。

##### AngularJS

AngularJS³是一个由Google创建和维护的JavaScript模型-视图-控制器（MVC）框架（Angular自称是模型-视图-任意框架，但在本书中，这个*任意*将是一个控制器）。Angular不把你的视图看作静态的HTML片段，而是将其视为一个成熟的应用程序。通过采用前端是动态、互联界面而非静态页面集合的思维方式，你开启了诸多新的可能性。

Angular提供了强大的工具来组织代码，并允许你构建标记，以创建意图清晰、可测试、可管理的前端代码。无论任务大小——随着你的UI变得越来越复杂，Angular比像jQuery这样更基础的工具具有好得多的扩展性。

例如，考虑使用jQuery来显示和隐藏DOM中的某个部分。你可能会这样做：

```html
<section>
  <p>You currently owe: $123.45</p>
  <button class="reveal-button">Show Details</button>
  <ul style="display: none" class="details">
    <li>Base fee: $120.00</li>
    <li>Taxes: $3.45</li>
  </ul>
</section>
<script>
  $(".reveal-button").click(function($event) {
    $(".details").toggle();
  });
</script>
```

代码量不算多，但如果你曾处理过稍微复杂点的逻辑，你的标记和JavaScript就会变成一堆魔法字符串、以js-开头的类和奇怪的data-元素。

Angular版本的实现可能看起来像这样：

```html
<section ng-app="account" ng-model="showDetails"
        ng-init="showDetails = false">
  <p>You currently owe: $123.45</p>
  <button ng-click="showDetails = !showDetails">Show/Hide Details</button>
  <ul ng-if="showDetails">
    <li>Base fee: $120.00</li>
    <li>Taxes: $3.45</li>
  </ul>
</section>
<script>
  var app = angular.module("account",[]);
</script>
```

在这里，视图不仅是对静态内容的描述，还清晰地表明了它应如何行为。意图显而易见——你无需了解底层实现就能看懂其工作原理——而且代码量大大减少。这就是像Angular这样的更高级抽象带给你的东西，否则用jQuery或纯JavaScript处理会是一团糟。

不同于Postgres——几乎没有功能和性能相当的开源替代品——有许多JavaScript框架可以与Angular媲美。其中许多都能很好地处理本书将涵盖的功能。我们使用Angular有几个原因。首先，它非常流行，这意味着你可以在网上找到更多学习资源，包括比我们这里更深入的内容。其次，它允许你以类似于在Rails中组合后端的方式来组合前端，但它足够灵活，允许你在需要时后续偏离这种模式。

如果你以前没怎么在前端用过JavaScript，或者你只习惯于jQuery，你会对Angular带给你的东西感到惊喜：

> *代码与视图的清晰分离*
>
> Angular将你的前端建模为一个拥有自己路由、控制器和视图的应用程序。这使得组织JavaScript变得容易，并驯服了大量复杂性。

从一开始就是单元测试
测试JavaScript——尤其是使用jQuery时——一直是个挑战。Angular从设计之初就旨在使JavaScript的单元测试简单便捷。

清晰、声明式的视图
Angular视图就是HTML。Angular添加了称为*指令*的特殊属性，允许你将数据和函数清晰地连接到标记上。不会内联代码或脚本，视图和代码之间有清晰的分隔。

庞大的生态系统
由于其流行性，存在一个庞大的组件和模块生态系统。许多常见问题在Angular生态系统中都有解决方案。

如果不实际使用，很难充分体会像Angular这样的JavaScript框架的威力，但我们将亲身体验。我们会用很少的代码，将一个普通的搜索功能转变为一个动态的、异步的实时搜索。

# Bootstrap

Bootstrap⁴是Twitter创建的一个*CSS框架*，用于其内部应用。CSS框架是一组你应用于标记的CSS类，以获得特定的外观和感觉。Bootstrap还包含*组件*，这些是当你以特定方式在特定HTML元素上使用时，能生成独特视觉元素的类，例如表单、面板或警报消息。

像Bootstrap这样的CSS框架的优势在于，你可以创建功能齐全的用户界面而无需编写任何CSS。为什么非要被这样一个丑陋难用的表单困住呢？

![](img/b4e857d1863b7452330f13fed81e7cd5_16_0.png)

只需在元素上添加一些类，你就可以得到这样一个精致而专业的效果：

![](img/b4e857d1863b7452330f13fed81e7cd5_16_1.png)

在下一章，我们将对Devise gem提供的登录和注册表单进行这样的处理。我们将拥有外观精美的用户注册和登录体验，而无需编写任何CSS。

Bootstrap包含大量适用于各种场景的CSS。

## 排版
- 只需在应用程序中包含Bootstrap并使用语义化HTML，就能获得具有良好整体排版的美观内容。

## 网格系统
- Bootstrap的网格系统使布局复杂的多组件部分变得容易。其重要性和强大功能怎么强调都不为过。

## 表单样式
- 设计美观的表单可能很困难，但Bootstrap提供了许多CSS类使这变得容易。Bootstrap样式的表单具有良好的间距和视觉吸引力，对用户来说感觉连贯且吸引人。

## 组件
- Bootstrap还包括无数组件，这些是当应用于特定标记时，能生成可视化组件的CSS类，例如样式化的框或警报消息。这些组件可以为解决简单的设计问题提供绝佳灵感。

需要注意的是，Bootstrap并非设计师的替代品，并非所有使用Bootstrap创建的UI都天生可用。有时，视觉设计、交互设计或前端实现方面的专家对于项目的成功至关重要。

但对于许多应用来说，你并不需要这些专家（当你需要时，他们非常难找）。Bootstrap让你无需他们也能制作专业、吸引人的用户界面。Bootstrap还让你能实现那些看似用CSS很难实现的视觉设计。在[第4章，创建清晰的搜索结果，第51页](#)和[第8章，设计出色的UI，第137页](#)中，你将看到无需编写CSS就能创建定制化UI是多么容易，这一切都归功于Bootstrap。

即使你有设计师或前端专家，通过使用Bootstrap学到的技能仍然适用——你的前端开发人员不会编写每一行标记和CSS。他们会给你一个像Bootstrap这样的框架，使你能够完成本书中我们将要做的许多事情。

现在你已经对我们即将涵盖的内容有了初步了解，让我们来谈谈你将如何学习它们。

# Postgres, Angular, and Bootstrap——同时进行

如果你已经看过目录，你会发现本书并没有分成三部分——一部分讲Postgres，一部分讲Angular，一部分讲Bootstrap。全栈开发者不是这样处理开发的。全栈开发者被赋予一个问题来解决，并需要调动一切力量来解决它。

例如，如果你正在实现一个搜索功能，它速度很慢，你会考虑既在数据库中创建索引，也通过Ajax调用执行搜索，以创建更动态、更流畅的UI。你应该利用技术栈每一层的特性来完成工作。

![](img/b4e857d1863b7452330f13fed81e7cd5_18_0.png)

这种整体方法是你将如何学习这些技术。我们将一起构建一个Rails应用程序，一次添加一个功能。这些功能将展示我们所用技术的各个方面。

为了保持简单，每一章将专注于一种技术，我们将在几章内完成一个功能。例如，在下一章，我们将为应用程序设置一个简单的注册系统，并使用Bootstrap来设计视图样式。在[第2章，保护登录数据库，第25页](#chapter-2)中，我们将继续这个功能，但重点是使用Postgres在数据库层增加额外的安全性。这将使我们看到每个功能在引入应用栈相关部分后如何演进。这将给你带来信心，以便在你自己应用中的其他功能上做同样的事情。

同样需要强调Rails在这一切中的作用。虽然Rails没有内置使用Postgres高级特性的API，也不支持Angular的代码组织方式，但它并没有阻止我们使用它们。而且Rails是一个优秀的中间件；可能是最好的之一。



因此，除了学习Postgres、Angular和Bootstrap，你还将学习如何让它们与Rails协同工作。你不仅会看到如何在我们的表列上创建检查约束，还会看到如何从Rails迁移中实现这一点。而且，你不仅会学习如何用Bootstrap来设置Angular组件的样式——你将使用由asset pipeline提供的资源来完成它。

让我们了解一下本书中我们将要构建的Rails应用程序。

## Shine，我们将要构建的应用程序

在本书中，我们将创建一个Rails应用程序并为其添加功能。我们为假设公司的客服代表创建这个应用程序。我们公司有一个客户使用的公共网站，但我们希望为客服代表创建一个单独的应用程序。你可能见过或听说过这样的内部应用程序。也许你甚至参与过开发（大多数软件都是面向内部的）。

这个应用程序将被命名为*Shine*（因为它能让我们的优质客户服务*闪耀*在客户面前）。我们将为这个应用程序构建的功能涉及搜索、查看和处理客户数据。

例如，我们将允许用户搜索客户。

![](img/b4e857d1863b7452330f13fed81e7cd5_19_0.png)

他们可以点击并查看或编辑客户的数据。

![](img/b4e857d1863b7452330f13fed81e7cd5_20_0.png)

这些功能表面上看起来很简单，但其中隐藏的复杂性我们将能够借助Postgres、Angular和Bootstrap来驯服。在每一章中，我们都会在Shine上取得一些进展，在此过程中你将学习Postgres、Angular、Bootstrap和Rails的特性。

## 如何阅读本书

如前所述，每一章在构建功能的一部分时，都会专注于我们技术栈的一个部分。为了帮助你掌握进度，每章开头都会有一个图表，显示我们将专注于栈的哪些部分、正在构建什么功能以及你将学习每种技术的哪些方面。

我们将构建的第一个功能是一个注册和登录系统，这将允许我们使用Bootstrap来设置用户界面的样式，同时使用Postgres来保护底层数据库。我们将在[第1章 使用Bootstrap和Devise创建美观的登录页面，第1页](#)中设置Rails应用程序并为登录页面设置样式。然后，我们将在[第2章 保护登录数据库，第25页](#)中通过学习*检查约束*来加强安全性。

接下来，我们将转向客户搜索功能，这是学习全栈开发的沃土。在[第3章 使用...进行快速查询，第33页](#)中，我们将实现一个基本的模糊搜索，你将学习如何检查Postgres的*查询计划*以了解为什么我们的搜索速度慢。然后，我们将使用Postgres的高级索引功能使其变快。在[第4章 创建简洁的搜索结果，第51页](https://example.com)中，你将学习如何使用Bootstrap的一些内置组件和辅助类来创建美观的非表格化搜索结果。

[第5章 使用AngularJS构建动态UI，第61页](https://example.com)是对AngularJS的介绍，我们将用它来使我们的客户搜索更加动态。本章将探讨如何将Angular作为asset pipeline的一部分进行设置和管理，以及如何读取用户输入并对我们的Rails应用程序进行Ajax调用。

在实现了完整的客户搜索之后，我们将在[第6章 测试这些花哨的新代码，第83页](https://example.com)暂停一下，讨论如何为你学到的所有内容编写测试。测试一直是Rails的重要组成部分，因此每当我们偏离Rails的黄金路径时，确保我们拥有良好的测试体验非常重要。

[第7章 创建单页应用，第119页](https://example.com)将是我们构建更复杂功能（显示客户详情）的第一步。我们将把客户搜索转变为一个客户端的单页应用程序，允许用户在不重新加载页面的情况下从搜索结果导航到客户详情。这将为你提供一个了解Angular路由器和导航功能的机会。

在[第8章 使用...设计优秀的UI，第137页](https://example.com)中，你将了解一个强大的网络设计工具*网格*以及Bootstrap如何实现它。我们将使用它来创建一个密集、清晰、易用的UI。在[第9章 缓存复杂查询，第151页](https://example.com)中，我们将通过将一个高度复杂的连接查询转化为一个简单的、使用Postgres的*物化视图*自动更新的缓存，来实现客户详情视图的后端。

在[第10章 异步加载数据，第171页](https://example.com)中，你将学习Angular的异步特性如何使我们即使需要来自多个源的数据时也能保持前端的简单。我们将在[第11章 处理表单和...，第193页](https://example.com)中完成客户详情页面的功能，以及对这些技术的深入探讨，通过探索Angular的数据绑定，它将允许你自动保存用户在前端所做的更改。

所有这些只是Bootstrap、Angular和Postgres功能的一小部分，所以在[第12章 深入探讨，第213页](https://example.com)中，我们将概述一些我们没有篇幅介绍的其他功能。

最终，你将有信心使用应用程序栈中所有可用的工具来解决问题。你将像在数据库中设置视图和触发器一样，轻松创建动画进度条。此外，你将看到如何在舒适的Rails环境中使用这些功能。

## 示例代码

本书中的运行示例是从经过完整测试的源代码中提取的，应该可以按原样工作，但你应该从 https://pragprog.com/titles/dcbang/source_code 下载示例代码。我们通过这个主题的每一步都有不同的子目录，每个子目录包含一个完整的Rails应用程序。虽然本书只向你展示你需要做的更改，但可下载的代码记录了书中该时间点完全工作的应用程序快照。

## 命令行执行

我们将在本书中运行大量命令。Rails开发严重依赖命令行，本书在操作过程中展示了你需要执行的命令。理解如何解释我们使用它们的方式很重要。每次你看到命令行*会话*，文本首先会显示如何调用命令行，然后是预期的输出。

在下面的示例中，我们调用命令行 `bundle exec rails generate devise:install`。这是你将键入终端并按回车键的命令。命令行*之后*的行显示预期的或示例输出。

```
$ bundle exec rails generate devise:install
      create  config/initializers/devise.rb
      create  config/locales/devise.en.yml
```

有时我需要展示一个无法在单行中显示的命令行调用。在这种情况下，我将使用反斜杠来表示命令的延续（这是在像bash这样的shell中实际运行多行命令的方式）。最后一行*不会*有反斜杠。例如，这里我们从 `rails` 键入到 `shine`。

```
$ rails new --skip-turbolinks \
            --skip-spring \
            --skip-test-unit \
            -d postgresql \
            shine
       create
       create  README.rdoc
       create  Rakefile
       create  config.ru
       create  .gitignore
       create  Gemfile
```

示例输出并不总是与你看到的完全匹配，但它应该很接近。包含它是为了让你在跟着做的时候有办法检查你的操作是否正确。

第二种命令行会话形式是我们与Postgres交互的时候。我们将首先执行 `rails dbconsole` 来指示这一点，然后在Postgres命令行解释器中显示SQL命令。在下面的代码清单中，我们执行 `rails dbconsole`；然后我们在Postgres中执行 `select count(*) from users`；（注意提示符略有变化）。之后，我们看到命令的预期或示例结果。

```
$ rails dbconsole
postgres> select count(*) from users;
| count |
+-------+
|     100 |
+-------+
```

## 在线论坛和勘误

在阅读本书时，你可能会对材料有疑问，或者可能会发现错别字或错误。对于后者，你可以在本书的勘误页面 https://pragprog.com/titles/dcbang/errata 添加问题。把它想象成本书的bug报告系统。

对于前者——关于材料的问题——你应该访问在线论坛 https://forums.pragprog.com/forums/389。在那里，你将能够与其他读者和我互动，以充分利用材料。

## 你需要知道什么

本书涵盖了许多网络开发的高级主题。然而，我希望无论你的技能水平如何，你都能从中受益匪浅。尽管如此，代码和概念的编写都假设你对所涉及的主题有一定的基本了解：

### Ruby和Rails

本书中大部分Rails内容都在配置中，特别是为了让Rails与Angular、Bootstrap以及它们所在的生态系统协同工作。如果你创建过一个简单的Rails应用程序，并且知道控制器、模型、视图、迁移和测试是什么，你应该不会



### SQL

我们假设你具备一定的SQL知识。如果你了解如何进行数据查询、更新和插入的基本操作，以及如何执行联接查询，那么你已掌握了理解本书中Postgres相关内容所需的全部知识。对于SQL新手，我们正在开发一门名为“Learn SQL the Hard Way”的在线课程[^5]，它将为你提供必要的技能。在本书撰写时，练习0–6应已涵盖包括联接查询在内的基础知识。

### JavaScript

你不必成为JavaScript专家，但应了解其作为一门语言的基本工作原理。[《JavaScript: The Good Parts》(Cro08)](http://www.it-ebooks.info) 是一本快速读物，如你需要基础知识，此书应能满足。你无需了解*任何*Angular知识。我将涵盖所需内容，并假设你从未接触过Angular代码。

### CSS

本书中没有实际的CSS代码。你只需了解CSS是什么及其作用即可。所有样式制作都将使用Bootstrap，我们不要求任何先验知识。

## 环境搭建

要跟随学习，你无需做太多准备工作。只需安装Ruby、Rails和Postgres。

### Ruby and Rails

如果尚未安装Ruby，请遵循Ruby官网的说明进行操作[^6]。我推荐使用安装程序或版本管理器，但只要你安装了Ruby 2.2并具备安装gems的能力，即可顺利进行。

安装Ruby后，你需要安装Rails。这通常很简单：

```
$ gem install rails
```

请确保获取最新版本的Rails，本书撰写时为4.2版。

[^5]: http://sql.learncodingthehardway.org/book/
[^6]: https://www.ruby-lang.org/en/downloads/

### Postgres

Postgres是免费开源的，你可以通过访问其官方网站上对应操作系统的安装说明来本地安装。⁷ 请确保至少安装9.4版本，因为我们讨论的部分功能是在该版本中引入的。在[第2章“保护登录数据库”第25页](#)中，我们将概述如何设置用户以访问数据库。

另一种选择是使用免费托管的Postgres服务，例如Heroku Postgres。⁸ 你可以在其网站上注册，他们将提供访问托管数据库所需的凭证（你将在第一章学习如何使用）。

### 库和工具版本

对于其他所有需要的内容，我将在具体使用时展示如何设置和安装。我们将使用大量第三方库和工具——整合它们正是本书的核心。请特别注意示例代码下载中Gemfile和Bowerfile里包含的库版本。虽然我已尽力使代码具备向前兼容性，但库的某个小版本更新仍有可能引发问题。

我使用以下版本的工具和库编写了本书：

- Ruby 2.2
- Rails 4.2
- Bootstrap 3
- Angular 1.4
- Teaspoon 2
- Devise 3.5
- Postgres 9.4 或 9.5

我预计此处所有内容都可在Rails 5下运行。在本书撰写时，Angular 2预计将是彻底重写的版本——本质上是一个全新的框架——但1.4版本预计将在相当长的时间内得到支持。Bootstrap 4也即将推出，它将有破坏性变更，但团队目前计划在可预见的未来继续支持3.x版本。

我希望你已准备好开始全栈应用开发的旅程！让我们从创建一个新的Rails应用程序并搭建一个外观精美、安全的登录系统开始吧。

⁷: http://www.postgresql.org/download/
⁸: https://www.heroku.com/postgres

![](img/b4e857d1863b7452330f13fed81e7cd5_26_0.png)

# 第一章

## 使用 Bootstrap 和 Devise 创建外观精美的登录系统

面向公司员工的应用程序需要某种访问限制。这些*内部应用*对公司运营至关重要，因此我们需要谨慎控制谁有权访问它们。这意味着我们需要一个认证系统。

认证系统是作为全栈开发者思考问题的一个*绝佳*起点——我们希望用户体验出色，同时后端也要安全，一直延伸到数据层。在本章中，我们将使用*Devise* gem来处理认证的中间件部分，并使用Bootstrap来提升用户体验。

由于这是第一章，我们将设置一个全新的Rails应用程序。同时还需要安装Bootstrap。因为我们的应用（名为Shine）最终将使用AngularJS和其他前端组件，我们将把Bootstrap的安装作为学习*Bower*的契机，它类似于Bundler¹，但专门用于JavaScript和CSS库。

本页顶部（及后续章节顶部）的图表展示了你将学习的所有内容在我们的应用技术栈中的位置。

让我们开始吧，使用一个由Devise驱动的简单登录系统来设置全新的Rails应用程序。

¹: http://bundler.io/

### 设置 Devise 进行认证

从头构建认证系统很少是个好主意。由于安全控制可能被非常规且违反直觉的方式绕过，要确保每个部分都正确非常困难。因此，我们将使用一个久经考验的Rails插件——Devise。

Devise旨在处理几乎所有类型的认证需求，绝对能满足我们的需求。以下是我们希望认证系统实现的功能：

- 需要使用我们应用的员工将自行注册。
- 注册时必须使用公司邮箱。
- 密码长度必须至少10个字符。

我们不要求用户验证电子邮件地址，主要是为了通过避免邮件配置来简化流程。对于实际应用，你应该考虑启用此功能，一旦完全配置好邮件发送器，Devise使其易于实现。

由于添加登录功能是我们要实现的第一个特性，我们将从设置Rails应用程序开始。请注意，虽然我们将Devise添加到一个全新的Rails应用程序中，但将其添加到已开发中的应用程序同样简单。

#### 设置我们的 Rails 应用

除了使用 `rails new` 生成的基本Rails应用外，我们确实不需要太多其他设置。但既然我们知道现在和本书后续都会使用Postgres和AngularJS，我们希望现在设置一些选项。

让我们将新应用命名为`shine`（因为它将让用户在工作时*发光*，得益于我们后续能为他们添加的所有精彩功能）。它将使用Postgres而非默认的SQLite数据库。

我们不希望使用TurboLinks，因为它将与我们后续使用AngularJS时编写的JavaScript冲突。我们也将跳过Spring，主要因为它不是100%可靠，可能导致你使用这些示例的体验与本书描述不符。最后，我们跳过Test::Unit作为测试框架，因为我们将使用RSpec⁶。正如你将在[第6章“测试这个花哨的新代码”第83页](#)看到的，我们有充分理由使用RSpec，所以现在请稍安勿躁。

以下是按照我们的规范创建Rails应用的命令（如果尚未安装Rails，需要先执行 `gem install rails`）。

```
$ rails new --skip-turbolinks \
             --skip-spring        \
             --skip-test-unit     \
             -d postgresql        \
             shine
```

这将如你所料创建我们的新应用。由于几乎所有工作都将在这个Rails应用中进行，让我们立即将当前目录更改为包含新Rails应用的shine目录：

```
$ cd shine
```

在运行Rails应用之前，我们需要设置数据库（如果尚未安装Postgres，请回顾[第xxvi页“Postgres”部分](#)的设置说明）。如果你已在本地安装Postgres，需要创建一个用户（如果你使用的是Postgres即服务，应该已有用户并可跳过此步骤）。我们的用户将名为shine，密码为shine。我们可以使用Postgres安装的命令行工具createuser来创建。

```
$ createuser --createdb --login -P shine
```

系统将提示你输入密码，请按要求输入两次shine。--createdb告知Postgres我们的用户应能创建数据库（后续步骤需要）。--login开关允许我们的用户登录数据库，-P表示我们希望立即设置新用户的密码（这就是为什么你会被提示输入密码）。

> **如果系统中找不到 createuser 命令**
>
> 在某些Linux安装中，createuser命令不可用。虽然你应该查阅操作系统的安装文档，但也可以直接在Postgres内部创建用户。你需要访问postgres模式，通常可以使用psql这样做：
>
> $ psql postgres

⁶: http://rspec.info/
https://github.com/plataformatec/devise
http://guides.rubyonrails.org/action_mailer_basics.html#action-mailer-configuration
https://github.com/rails/turbolinks
https://github.com/rails/spring



如果系统中找不到 `createuser` 命令

执行 *这一步* 可能会比较棘手，因为你可能需要成为系统中的 postgres 用户。同样，你的操作系统安装说明应该会指引你完成这一步。完成之后，你可以在 psql 中创建一个用户：

```
$ psql postgres
postgres> CREATE USER shine PASSWORD 'shine';
```

接下来，修改 `config/database.yml` 文件，以便应用程序可以连接到数据库。

```
default: &default
  adapter: postgresql
  encoding: unicode
  host: localhost
  username: shine
  password: shine
  pool: 5
```

```
development:
  <<: *default
  database: shine_development
```

```
test:
  <<: *default
  database: shine_test
```

请注意，如果你使用的是 Postgres-as-a-service 服务，你需要使用你获得的凭据，而不是此处显示的凭据。通常，你会得到一个 URL，因此你需要手动将其分解为 `config/database.yml` 所需的部分。URL 的格式通常为 `postgres://some_user:their_password@some_host.com:PORT/database_name`。

接下来，我们将设置数据库。

```
$ bundle exec rake db:create
$ bundle exec rake db:migrate
```

现在我们可以启动应用程序来验证一切是否正常工作。虽然我们还没有任何数据库表，但如果数据库配置错误，Rails 应该会报错，因此这是对我们配置的一个不错的测试。

```
$ bundle exec rails server
```

你现在可以访问 `http://localhost:3000`，并看到第5页熟悉的 Rails 欢迎页面。

![](img/b4e857d1863b7452330f13fed81e7cd5_30_0.png)

最后，我们需要在应用中创建一个需要认证的页面。我们将其称为 *仪表板*，我们的初始版本将包含一个简单的静态视图。

在 `config/routes.rb` 中添加路由。

```
login/create-dashboard/shine/config/routes.rb
root 'dashboard#index'
```

接下来，创建 `app/controllers/dashboard_controller.rb`。

```
login/create-dashboard/shine/app/controllers/dashboard_controller.rb
class DashboardController < ApplicationController
  def index
  end
end
```

最后，创建包含一些基本内容的 `app/views/dashboard/index.html.erb`。

```
login/create-dashboard/shine/app/views/dashboard/index.html.erb
<header>
  <h1>
    Welcome to Shine!
  </h1>
  <h2>
    We're using Rails <%= Rails.version %>
  </h2>
</header>
<section>
  <p>
    Future home of Shine's Dashboard
  </p>
</section>
```

重启服务器，重新加载应用，你应该会看到我们创建的页面。

![](img/b4e857d1863b7452330f13fed81e7cd5_31_0.png)

现在我们有了一个可以工作的 Rails 应用，我们可以安装 Devise 来开始我们的登录功能。

#### 安装 Devise

首先，我们将 Devise 添加到 `Gemfile`。

```
login/install-devise/shine/Gemfile
gem 'devise'
```

接下来，我们使用 Bundler 安装它。

```
$ bundle install
```

Devise 包含几个生成器⁷，我们可以用它们来简化设置和初始配置。`devise:install` 生成器是我们需要用来在应用程序中引导 Devise 的第一个生成器。

```
$ bundle exec rails generate devise:install
        create  config/initializers/devise.rb
        create  config/locales/devise.en.yml
```

此命令还将输出一段相当长的信息，关于设置 Devise 所需采取的进一步操作。我们将在本节中解决所有这些建议，所以现在不用担心。

接下来，我们需要告诉 Devise 我们将用于认证的模型和数据库表。尽管我们公司的公共网站有一个面向我们 *客户* 的用户认证机制，但我们希望为我们的内部用户使用一个单独的系统。这允许两个系统根据业务不同部分的需要而变化。它还在客户和用户之间建立了一道更明确的墙，并防止客户访问我们的内部系统。

Devise 是这个独立系统的一部分，但我们还需要一个独立的数据库表和模型。由于我们将客户称为“客户”，我们将内部用户简称为“用户”。Devise 可以使用名为 `devise` 的生成器为我们创建该表。它将创建一个具有 Devise 功能所需字段的 User Active Record 模型和数据库表（名为 `users`）。

```
$ bundle exec rails generate devise user
  invoke  active_record
  create    db/migrate/20150228234349_devise_create_users.rb
  create    app/models/user.rb
  insert    app/models/user.rb
    route    devise_for :users
```

让我们通过查看迁移文件来了解它创建了什么。

```
login/install-devise/shine/db/migrate//20150228234349_devise_create_users.rb
class DeviseCreateUsers < ActiveRecord::Migration
  def change
    create_table(:users) do |t|
      ## Database authenticatable
      t.string :email,              null: false, default: ""
      t.string :encrypted_password, null: false, default: ""

      ## Recoverable
      t.string   :reset_password_token
      t.datetime :reset_password_sent_at

      ## Rememberable
      t.datetime :remember_created_at

      ## Trackable
      t.integer  :sign_in_count, default: 0, null: false
      t.datetime :current_sign_in_at
      t.datetime :last_sign_in_at
      t.inet     :current_sign_in_ip
      t.inet     :last_sign_in_ip

      t.timestamps
    end

    add_index :users, :email,                unique: true
    add_index :users, :reset_password_token, unique: true
  end
end
```

每个被注释的部分都指明了哪些字段与哪些 Devise 模块相关。现在不用担心这些是什么。此时我们也不会添加任何自己的字段。如果以后需要，我们随时可以通过新的迁移添加。

在最终看到 Devise 运行之前，还有最后一步。我们需要指出哪些控制器操作需要身份验证。没有这个，Devise 将不会做任何事情，因为它会认为所有页面都对匿名用户开放。

Devise 提供了一个名为 `authenticate_user!` 的控制器过滤器，我们可以在 `ApplicationController` 中使用它，因为我们希望限制所有页面和操作。

```
login/install-devise/shine/app/controllers/application_controller.rb
class ApplicationController < ActionController::Base
  protect_from_forgery with: :exception
  before_action :authenticate_user!
end
```

作为我们确认已实际认证用户的一种方式，让我们在仪表板上显示电子邮件地址。Devise 提供了一个名为 `current_user` 的辅助方法，它返回当前已认证用户的 User 实例。由于它是一个辅助方法，我们可以在视图中直接使用它。

```
login/install-devise/shine/app/views/dashboard/index.html.erb
<header>
  <h1>
    Welcome to Shine, <%= current_user.email %>
  </h1>
  <h2>
    We're using Rails <%= Rails.version %>
  </h2>
</header>
<section>
  <p>
    Future home of Shine's Dashboard
  </p>
</section>
```

现在，我们准备好看到它工作了。我们需要运行迁移，然后启动服务器。

```
$ bundle exec rake db:migrate
== 20150228234349 DeviseCreateUsers: migrating ==============================
-- create_table(:users)
   -> 0.0538s
-- add_index(:users, :email, {:unique=>true})
   -> 0.0043s
-- add_index(:users, :reset_password_token, {:unique=>true})
   -> 0.0025s
== 20150228234349 DeviseCreateUsers: migrated (0.0608s) =====================
$ bundle exec rails server
```

导航到 `http://localhost:3000` 将不再显示仪表板页面，而是会要求我们登录或注册。

![](img/b4e857d1863b7452330f13fed81e7cd5_34_0.png)

由于我们还没有用户账户，让我们点击 "Sign up" 来创建一个。

![](img/b4e857d1863b7452330f13fed81e7cd5_34_1.png)

如果你填写了字段，你的账户将被创建，并且你将自动登录。你应该能在仪表板页面上看到你的电子邮件地址，正如我们所期望的那样。

![](img/b4e857d1863b7452330f13fed81e7cd5_34_2.png)

我们也可以通过直接进入数据库来查看 Devise 是否在 `users` 表中创建了一个条目。使用 Rails 的 `dbconsole` 命令。

```
$ bundle exec rails dbconsole
postgres> \x on
Expanded display is on.
postgres> select * from users;
-[ RECORD 1 ]----+---------------------------------------------------------------
id               | 1
email            | exampleuser@example.com
encrypted_password | $2a$10$h60FdaL5FsYwoRTwUF.hCrSgT0XEiMUT1x40wk3Kqe
reset_password_token | 
reset_password_sent_at | 
remember_created_at | 
sign_in_count    | 1
current_sign_in_at | 2015-02-28 23:51:40.315758
last_sign_in_at  | 2015-02-28 23:51:40.315758
current_sign_in_ip | ::1
```

8. [http://guides.rubyonrails.org/command_line.html#rails-dbconsole](http://guides.rubyonrails.org/command_line.html#rails-dbconsole)



### 使用 Bower 安装 Bootstrap

我们希望用户在 Shine 中的体验是良好的，但我们没有大量时间来修饰和完善它。我们可能甚至不具备做好这项工作的*专业知识*。软件开发的现实，尤其是对于内部工具来说，是很少有足够的时间或人员来打造出色的设计。

幸运的是，现在有许多*CSS 框架*可以帮助我们产出不错的设计。框架是一组可重用的类，我们可以直接应用它们来为我们的标记设置样式，而无需编写任何实际的 CSS。例如，一个框架可能会设置一组配合使用效果良好的字体大小。它还可能提供我们可以应用于表单字段的类，使它们在页面上有效布局。

Bootstrap[9] 是最受欢迎且使用最广泛的 CSS 框架之一，它将赋予用户极大的能力来控制应用程序的外观和感觉，而我们自己无需编写任何 CSS。Bootstrap 并不能替代真正的设计师——其默认的视觉风格不会赢得任何设计奖项。但是，对于像 Shine 这样的内部应用程序来说，它是完美的。它将使我们的应用程序看起来更好。

为了将我们丑陋的登录和注册表单变成我们可以引以为豪的东西，我们需要安装 Bootstrap，将其配置在我们 Rails 应用程序的资产管道中，[10]，然后对 Devise 为这些屏幕提供的标记进行一些更改。

[9] http://getbootstrap.com
[10] http://guides.rubyonrails.org/asset_pipeline.html

仅仅是安装一个 gem 并在我们的应用程序中添加几行代码，就能获得如此惊人的功能。而且，由于 Devise 经过反复测试，我们知道我们的身份验证系统是可靠和值得依赖的。但它很丑。

我们可以打开 `app/assets/stylesheets/application.css` 并开始尝试让它看起来更好，但我们没有必要这样做。Bootstrap 提供了大量的样式，我们可以将其应用到我们的标记上，使我们的登录界面看起来很棒，而且我们无需编写任何 CSS。

#### 安装 Bootstrap

有三种方法可以将 Bootstrap 安装到 Rails 应用程序中：作为 Ruby Gem、通过引用托管在 CDN[11] 上的公开可用版本，或者通过将其下载并存储在我们应用程序的源代码中。

我们将使用后者，并借助一个名为 Bower 的工具。在本书后面，我们将需要使用一些无法作为 RubyGems 获取的前端资源（CSS 和 JavaScript 库），因此 Bower 将成为我们所有前端事物的一站式商店（而不是通过我们的 Gemfile 管理一些资源，通过 Bower 管理另一些资源；有关此决定的更多信息，请参见以下侧边栏）。

> **为什么不用 RubyGems？**
>
> 仅仅使用打包成 gem 的前端资源版本而不是设置 Bower 来下载和管理一切，似乎更容易。问题在于 RubyGems 成为了一个不必要的中间人，模糊了你实际使用的资源版本（在撰写本文时，jquery-rails gem 的版本是 4.0.3，兼容 Rails 4.2，并捆绑了 jQuery 2.1.3，我觉得这极其令人困惑）。
>
> 此外，你最终依赖于其他人来打包你需要的资源，因此你必须*希望*你想要的资源是可用的，并且最新版本已被 gem 的维护者打包。如果这两者都不成立，你就必须找到替代方案，这意味着要么*你*成为该 gem 的维护者，要么你就手动下载资源。
>
> 这是一个非常现实的问题，因为前端库的世界远比 Rails 广阔。围绕 Bootstrap 等前端资产框架的社区已经选择 Bower 作为管理这些资源的工具。尽管在我们这边设置它需要一些额外的工作，但使用 Bower 将使我们的工具链具有灵活性和可预测性。

要使用 Bower 安装 Bootstrap，我们首先需要安装 Bower；然后我们将指示它下载并安装 Bootstrap；最后，我们将配置资产管道以使 Bootstrap 可用。

##### 安装 Bower

Bower 自称为 Web 的包管理器。它由 Twitter 创建，类似于 RubyGems，但管理前端资源（包括像 Bootstrap 这样的 CSS 框架和像 Angular 这样的 JavaScript 库）。Bower 是用 JavaScript 编写的，因此它需要一个 JavaScript 运行时才能工作。这意味着你必须安装 Node.js。

[11] http://en.wikipedia.org/wiki/Content_delivery_network

要安装 Node，[13]，只需访问 http://nodejs.org 并按照你操作系统的说明操作。特别地，你可能需要查看通过包管理器安装 Node 的页面，[14]，因为它有针对各种操作系统的广泛文档。

[13] http://nodejs.org
[14] https://github.com/joyent/node/wiki/Installing-Node.js-via-package-manager

一旦你安装了 Node，你就可以访问 `npm` 命令行应用程序。这是一个 JavaScript 的包管理器，我们将用它来安装 Bower。

```
$ npm install -g bower
```

仅仅为了安装另一个将与我们现有的基于 Ruby 的包管理器并用的包管理器，就安装一个包管理器，这似乎很滑稽，但事实就是如此。Bower 将通过让我们清晰、完整地控制前端资源，使我们的生活更轻松。这个初始设置将是物有所值的。

安装 Bower 后，我们*可以*使用 `bower` 命令行应用程序来管理我们的依赖项。但是，有一个名为 `bower-rails` 的 Ruby gem 使我们与 Bower 的交互更“Rails 风格”，所以让我们也通过将其添加到我们的 Gemfile 中来安装它。

```
gem 'bower-rails'
```

我们可以用 Bundler 来安装它。

```
$ bundle install
```

`bower-rails` gem 为我们做两件事。首先，它允许我们在一个名为 `Bowerfile` 的简单文件中指定依赖项，这比 `bower` 命令行应用程序要求的 JSON 格式[15]更容易使用。Bower-rails 还提供了 rake 任务来为我们运行 Bower。

```
$ bundle exec rake -T bower
rake bower:cache:clean         # Clear the bower cache
rake bower:clean                # Attempt to keep only files…
rake bower:install[options]    # Install components from bower…
rake bower:install:development # Install both dependencies…
rake bower:install:production  # Install only dependencies, exc…
rake bower:list                # List bower components
rake bower:resolve             # Resolve assets paths in bower…
rake bower:update[options]     # Update bower components
rake bower:update:prune[options] # Update existing components….
```

[15] http://bower.io/docs/creating-packages/#bowerjson

我们将在下一节中了解 `Bowerfile` 的工作原理，届时我们将把 Bootstrap 下载到我们的应用程序中。

#### 下载 Bootstrap

既然 Bower 已经安装好了，我们将添加我们的第一个前端依赖项，即 Bootstrap。Bower-rails 将查找 `Bowerfile` 来找到我们的依赖项列表。它看起来非常类似于 `Gemfile`，并公开了 `asset` 方法用于指定前端依赖项。我们将这样创建 `Bowerfile`：

```
asset 'bootstrap-sass-official'
```

我们怎么知道要使用字符串 `'bootstrap-sass-official'` 来下载 Bootstrap？我们是通过搜索 Bower 中央注册表找到的。Bower 包托管在公共 git 仓库中（通常托管在 GitHub 上），并在 http://bower.io/search 注册，这类似于 http://rubygems.org。你可以通过运行 `bower search bootstrap` 在该注册表中搜索任何名称为“bootstrap”的包。

```
$ bower search bootstrap | head
```

搜索结果：

```
bootstrap git://github.com/twbs/bootstrap.git
angular-bootstrap git://github.com/angular-ui/bootstrap-bower.git
bootstrap-sass-official git://github.com/twbs/bootstrap-sass.git
sass-bootstrap git://github.com/jlong/sass-bootstrap.git
bootstrap-datepicker git://github.com/eternicode/bootstrap-datepicker.git
bootstrap-select git://github.com/silviomoreto/bootstrap-select.git
angular-ui-bootstrap-bower git://github.com/angular-ui/bootstrap-bower
angular-ui-bootstrap git://github.com/angular-ui/bootstrap.git
```

结果列表比我们这里展示的*长得多*（Bootstrap 在 Bower 注册表中有*大量*的附加组件），但第一个结果显示了指向 GitHub 上 Bootstrap 官方源代码的 URL。该 URL 前面的字符串就是你需要在 `Bowerfile` 中使用以获取该资源的名称。

在我们的例子中，我们不想使用第一个，因为那个版本使用的是 LESS[16] 作为 CSS 预处理器。Rails 使用 SASS 进行 CSS 预处理（这在 Glyphicons 中会变得有用，当我们需要修改资产管道的字体处理方式时）。

[16] http://lesscss.org



准备好我们的 `bower:install` rake 任务后，我们将使用由 `bower-rails` 提供的 `bower:install` rake 任务来安装 Bootstrap。

```
$ bundle exec rake bower:install
```

```
bower.js files generated
/usr/local/share/npm/bin/bower install -p
bower bootstrap-sass-official#*   cached git://github.com/twbs/bootstrap-...
bower bootstrap-sass-official#*   validate 3.3.1 against git://github.co...
bower bootstrap-sass-official#*       new version for git://github.com/...
bower bootstrap-sass-official#*    resolve git://github.com/twbs/bootstr...
bower bootstrap-sass-official#*   download https://github.com/twbs/boots...
bower bootstrap-sass-official#*    extract archive.tar.gz
bower bootstrap-sass-official#*    resolved git://github.com/twbs/bootstr...
bower jquery#>= 1.9.0             cached git://github.com/jquery/jquer...
bower jquery#>= 1.9.0             validate 2.1.3 against git://github.co...
bower bootstrap-sass-official#*    install bootstrap-sass-official#3.3.3
bower jquery#>= 1.9.0             install jquery#2.1.3

bootstrap-sass-official#3.3.3 bower_components/bootstrap-sass-official
└── jquery#2.1.3

jquery#2.1.3 bower_components/jquery
```

##### Bower 底层使用 git

从 `bower search` 的输出你可能猜到，Bower 是 git 的一个包装器，它会通过 `git clone` 来拉取仓库。如果你的网络连接阻止了某些端口，你可能会遇到“连接被拒绝”的错误。在这种情况下，尝试通过 `git config --global url."https://".insteadOf git://` 来修改你的 git 配置。

默认情况下，`bower-rails` 会将文件放在 `vendor/assets/bower_components` 目录中。如果你查看该目录，你会看到 Bootstrap 的所有 JS 和 CSS 文件都已下载。你还会注意到 jQuery 也被安装了。这是因为 Bootstrap 的 JavaScript 部分依赖 jQuery。Bower 会检测这种传递性依赖并处理下载，就像 RubyGems 在类似情况下会做的那样。

实际上，我们不会使用 Bootstrap 的 JavaScript，也不会使用 jQuery，但没有简单的方法可以避免下载它们（不存在 `bootstrap-sass` 的“仅 CSS”版本）。最终，这并不重要，因为我们不会配置资产管道来提供它们——它们本质上将是项目中无用的文件。

既然 Bootstrap 已经下载好了，我们想要配置 Rails，让它将 Bootstrap 作为我们应用程序的 CSS 资产的一部分提供出来。

## 将 Bootstrap 添加到我们的资产管道

Rails 资产管道管理着前端资产部署到用户浏览器的过程。本质上，它允许我们按照自己的意愿组织 JavaScript 和 CSS，但在运行时将所有内容打包成两个文件：一个用于 CSS，一个用于 JavaScript。

默认情况下，资产管道会将 `app/assets/stylesheets` 和 `app/assets/javascripts` 中的文件分别打包为 `application.css` 和 `application.js`。由于 Bower 将 CSS（最终还有 JavaScript）添加到 `app/assets` 之外，我们需要为资产管道添加一些额外配置，以便它知道这些文件。

就像我们通过设置路径和使用 `require` 来组装 Ruby 应用程序一样，资产管道（由 Sprockets 驱动）是通过包含*指令*的*资产路径*来配置的，这些指令描述了我们希望作为资产提供的所有文件。

Bower-rails 会自动将 `vendor/assets/bower_components` 添加到资产路径中，因此我们不需要进行任何额外配置。要使用 Bootstrap 的 CSS 文件，我们将使用 `require` 指令来告诉它将这些文件引入我们的应用程序。因为默认的应用程序布局引用了 `application.css`，所以我们可以在 `app/assets/stylesheets/application.css` 中添加此指令，这也是 Rails 默认放置该文件的位置。

```
/*
 *= require_tree .
 *= require_self
 *= require 'bootstrap-sass-official'
 */
```

通常，`require` 会引入与指令后字符串同名的文件，在本例中就是 `bootstrap-sass-official.css`。如果你查看 `vendor/assets/bower_components`，你不会看到那个文件，那么这是如何工作的呢？

为 Bower 分发资产需要创建一个名为 `bower.json` 的*清单*文件来描述包。Bootstrap 就是以这种方式打包的，如果你查看 `vendor/assets/bower_components/bootstrap-sass-official/bower.json`，你可以看到它的清单。Sprockets 实际上知道要查找这个文件。

Sprockets 看到我们要求了 `bootstrap-sass-official`，看到在其资产路径（即 `vendor/assets/bower_components`）中有一个同名的目录，并且看到该目录包含一个 `bower.json`。然后它读取该文件以确定要作为资产提供的实际文件。

让我们看看实际效果。当你导航到主页时，你会看到字体已从浏览器的默认字体（可能是 Times New Roman）变成了 Helvetica，这是 Bootstrap 默认使用的字体。

![](img/b4e857d1863b7452330f13fed81e7cd5_41_0.png)

如果你查看提供的源代码，你会看到我们的应用程序已获取 `vendor/assets/bower_components/bootstrap-sass-official` 中的资产。

```
<link rel="stylesheet" media="all" href="/assets/application-78386373b678ffd4f96d8483bd55b01c.css?body=1" />

<link rel="stylesheet" media="all" href="/assets/bootstrap-sass-official/assets/stylesheets/_bootstrap-242cc2b1c4514d91448d4c8fdeb4662b.css?body=1" />
```

这里已重新格式化以适应页面，但你可以看到 Rails 已从 `bower.json` 中得知 CSS 文件位于 `vendor/assets/bower_components/bootstrap-sass-official/assets/stylesheets`。

随着 Bootstrap 的安装，我们可以利用它提供的类和组件，使我们的登录体验看起来很棒。

## 为登录和注册表单设置样式

Bootstrap 对标记中的裸元素没有太多作用。它设置默认字体并进行一些颜色更改，但 Bootstrap 所做的大部分工作要求我们以特定方式向某些元素添加类。这意味着我们需要在开始之前访问标记。

你可能还记得我们没有为登录屏幕编写任何标记——它们都是由 Devise 提供的。Devise 被打包为一个 Rails 引擎，<sup>18</sup> 所以 gem 本身包含了视图。但它还包含一个名为 `devise:views` 的生成器，该生成器会将这些视图提取到我们的应用程序中，允许我们修改它们。

```
$ bundle exec rails generate devise:views
      invoke  Devise::Generators::SharedViewsGenerator
      create  app/views/devise/shared
      create  app/views/devise/shared/_links.html.erb
      invoke form_for
      create  app/views/devise/confirmations
      create  app/views/devise/confirmations/new.html.erb
      create  app/views/devise/passwords
      create  app/views/devise/passwords/edit.html.erb
      ...
      invoke erb
      create  app/views/devise/mailer
      create  app/views/devise/mailer/confirmation_instructions.html.erb
      create  app/views/devise/mailer/reset_password_instructions.html.erb
      create  app/views/devise/mailer/unlock_instructions.html.erb
```

<sup>18</sup> [http://guides.rubyonrails.org/engines.html](http://guides.rubyonrails.org/engines.html)

既然我们可以编辑这些文件，我们就可以使用 Bootstrap 的 CSS 类来让它们看起来符合我们的要求。

由于我们想要为登录屏幕*和*注册屏幕设置样式，我们需要一种方法来注销自己，以便可以看到它们。Devise 已经为我们设置好了所有必要的路由，所以我们只需要在 `app/views/dashboard/index.html.erb` 中创建一个指向正确路径的链接。

```
login/use-bootstrap/shine/app/views/dashboard/index.html.erb
<section>
  <p>
    Future home of Shine's Dashboard
  </p>
  <%= link_to "Log Out", destroy_user_session_path, method: :delete %>
</section>
```

有了这个链接，我们可以注销以查看我们要设置样式的屏幕。我们只会使用 Bootstrap 提供的样式——我们不会自己编写任何 CSS。你会惊讶于仅仅这些简单的改变就能让我们的屏幕看起来好多少。

首先，我们需要确保我们所有的标记都在 Bootstrap 的一个“容器”中，这将“解锁”我们所需的许多功能。我们可以在应用程序布局的 body 元素上应用这个类。

```
login/use-bootstrap/shine/app/views/layouts/application.html.erb
<body class="container">
  <p class="notice"><%= notice %></p>
  <p class="alert"><%= alert %></p>

  <%= yield %>

</body>
```

重新加载我们的应用程序，我们可以看到这个类添加了一些合理的边距和内边距。



### 设计登录界面

由于 Devise 使用 Rails 的 RESTful 路由方案，围绕登录的"资源"被称为"用户会话"。因此，登录界面的视图位于 `app/views/devise/sessions/new.html.erb`。

关于表单样式设计，Bootstrap 的文档[^19]提供了几种不同的选项。我们将使用最基础的第一种，这完全符合我们的需求。

我们将把每个标签和输入元素包裹在一个带有 `form-group` 类的 div 中，并为每个控件添加 `form-control` 类。复选框需要稍微不同的处理方式——我们把它放在自己的标签内，该标签又位于一个带有 `checkbox` 类的元素中——而提交按钮需要添加一些类才能使其看起来像一个按钮。

这是我们修改后的模板：

```ruby
# login/use-bootstrap/shine/app/views/devise/sessions/new.html.erb
<header>
  <h1>Log in</h1>
</header>

<%= form_for(resource, as: resource_name,
                  url: session_path(resource_name)) do |f| %>
  <div class="form-group">
    <%= f.label :email %>
    <%= f.email_field :email, autofocus: true, class: "form-control" %>
  </div>

  <div class="form-group">
    <%= f.label :password %>
    <%= f.password_field :password, autocomplete: "off", class: "form-control" %>
  </div>

  <%- if devise_mapping.rememberable? -%>
    <div class="checkbox">
      <label>
        <%= f.check_box :remember_me %> Remember Me
      </label>
    </div>
  <% end -%>

  <%= f.submit "Log in", class: "btn btn-primary btn-lg" %>
<% end %>
<%= render "devise/shared/links" %>
```

[^19]: [http://getbootstrap.com/css/#forms](http://getbootstrap.com/css/#forms)

如果你重新加载浏览器，表单现在看起来比之前*好很多*。

元素的间距和"垂直节奏"更令人愉悦。表单控件感觉更宽敞、更吸引人。"Log in"按钮看起来更可点击。你甚至会注意到在切换活动表单字段时会有微妙的动画和高亮效果。而我们所做的只是在标记中添加了几个类！

在继续注册界面之前，这里还有一件事需要修复。如果你在没有提供电子邮件或密码的情况下提交表单，你会再次看到登录表单，并在顶部看到一条错误消息："Invalid email or password."。这条消息很难看清。

此消息由 Devise 放入 Rails flash[^20]中，我们应该用一种让用户更容易看到的方式来设计它的样式。这将帮助用户更好地理解何时出了问题。

### 设计 Flash 消息样式

除了为现有 HTML 实体（如表单）设计的类之外，Bootstrap 还提供了"组件"，这是一组应用于元素（或一组元素）时会产生特定效果的类。对于 flash 消息，Bootstrap 提供了一个名为 alert 的组件。[^21]

[^20]: [http://guides.rubyonrails.org/action_controller_overview.html#the-flash](http://guides.rubyonrails.org/action_controller_overview.html#the-flash)
[^21]: [http://getbootstrap.com/components/#alerts](http://getbootstrap.com/components/#alerts)

在我们应用程序的默认布局文件 `app/views/layouts/application.html.erb` 中，有 flash 消息的虚拟占位符。

```erb
<p class="notice"><%= notice %></p>
<p class="alert"><%= alert %></p>
```

由于 `notice` 或 `alert` 类没有样式设计，这就是为什么我们的 flash 消息看起来如此糟糕。让我们使用 Bootstrap 的 alert 组件重新创建它们，这只需要使用 `alert` 类，然后分别为 `alert` 和 `notice` flash 消息使用 `alert-danger` 或 `alert-info`。

```ruby
# login/style-flash/shine/app/views/layouts/application.html.erb
<body class="container">
  <% if notice.present? %>
    <aside class="alert alert-info">
      <%= notice %>
    </aside>
  <% end %>
  <% if alert.present? %>
    <aside class="alert alert-danger">
      <%= alert %>
    </aside>
  <% end %>

  <%= yield %>

</body>
```

我们的标记变得有点复杂。我们使用 `aside` 而不是 `div`，因为它在语义上更正确（Bootstrap 通常不关心样式应用于哪种类型的元素）。我们还必须将每个 alert 组件包装在代码中以检查该消息是否实际设置。这是因为即使没有内容，Bootstrap 的 alert 组件在视觉上仍然会显示出来，看起来很奇怪。

完成后，我们可以导航到需要登录的页面，提供错误的登录详细信息，然后看到 flash 消息被适当地样式化。用户现在可以轻松看到他们的错误并理解他们的成功，如[第 21 页的截图](the%20screenshots%20on%20page%2021)所示。

剩下的唯一事情就是设计注册页面的样式。

### 设计注册页面

Devise 将用户注册的资源称为 *registration*，因此注册表单位于 `app/views/devise/registrations/new.html.erb`。我们将为这个页面应用与之前相同的类。

Invalid email or password.

# Log in

Email

Password

Remember Me

Sign up

Forgot your password?

Welcome! You have signed up successfully.

# Welcome to Shine, user2346@example.com

# We're using Rails 4.2.5

Future home of Shine's Dashboard

Log Out

```ruby
# login/style-registration/shine/app/views/devise/registrations/new.html.erb
<h2>Sign up</h2>
<%= form_for(resource, as: resource_name,
                          url: registration_path(resource_name)) do |f| %>
  <%= devise_error_messages! %>

  <div class="form-group">
    <%= f.label :email %><br />
    <%= f.email_field :email, autofocus: true, class: "form-control" %>
  </div>

  <div class="form-group">
    <%= f.label :password %>
    <% if @validatable %>
      <em>(<%= @minimum_password_length %> characters minimum)</em>
    <% end %><br />
    <%= f.password_field :password, autocomplete: "off", class: "form-control" %>
  </div>

  <div class="form-group">
    <%= f.label :password_confirmation %><br />
    <%= f.password_field :password_confirmation, autocomplete: "off",
                                                          class: "form-control" %>
  </div>

  <%= f.submit "Sign up", class: "btn btn-primary btn-lg" %>
<% end %>

<%= render "devise/shared/links" %>
```

重新加载页面并导航到注册屏幕。我们可以看到它的样式现在与登录页面类似。

Devise 还提供了重置密码和编辑登录详细信息的界面。我们将把这些页面的样式设计留给你作为练习，但它将和我们已经看到的一样简单。

我们现在有了一个安全且看起来很棒的登录系统，而我们几乎没有编写任何代码。我们仍然有一些登录需求需要实现，这些需求 Devise 默认没有提供。在下一节中，我们将看到如何配置 Devise 以满足这些需求。

### 验证注册

如果我们查看 Devise 为我们创建的 User 模型，我们可以看到使用了一个名为 `devise` 的 Devise 提供的方法。这就是你可以按模型控制 Devise 用于注册和身份验证行为的方式。

```ruby
# login/add-devise-validations/shine/app/models/user.rb
class User < ActiveRecord::Base
  devise :database_authenticatable,
         :registerable,
         :recoverable,
         :rememberable,
         :trackable,
         :validatable
end
```

我们感兴趣的是 `:validatable` *模块*。在模型中使用此模块，Devise 将为模型设置各种验证，即密码至少八个字符，以及电子邮件地址看起来像电子邮件地址。这些默认值是在我们运行 `rails generate devise:install` 时 Devise 创建的初始化器中设置的。

初始化器位于 `config/initializers/devise.rb`，其中包含大量关于所有 Devise 配置选项的文档。如果我们搜索字符串 "validatable"，我们可以找到我们想要更改的选项，即 `password_length` 和 `email_regexp`。我们将最小密码长度更改为 10，并要求电子邮件以我们公司的域（即 `example.com`）结尾。

```ruby
# login/add-devise-validations/shine/config/initializers/devise.rb
# ==> Configuration for :validatable
config.password_length = 10..128
config.email_regexp = /\A[^@]+@example\.com\z/
```

由于我们更改了初始化器，我们需要重启服务器。一旦我们这样做，如果我们尝试使用短密码或无效电子邮件进行注册，我们将收到一条错误消息。

这涵盖了用户体验，并且因为这是使用 Active Record 验证实现的，所以也涵盖了大多数可能更改用户电子邮件地址的典型代码路径。大多数，但不是全部。

## 下一步：使用 Postgres 使我们的登录更安全

Devise 无法绝对防止不符合我们安全标准的用户进入我们的数据库。例如，Active Record 提供了 `update_attribute` 方法，该方法跳过验证，可用于将任何电子邮件地址的用户插入 USERS 表。我们需要的是数据层本身来强制执行我们的要求。

Postgres 的检查约束可以做到这一点。



## 第二章

### 使用 Postgres 约束保护登录数据库

多亏了 Bootstrap，我们的注册和登录系统看起来很棒；多亏了 Devise，系统运行也很出色。但它的安全性还不尽如人意。大家可能还记得，我们曾使用验证来防止用户使用非公司邮箱地址注册。但由于这是在 Rails 层面实现的，攻击者很容易通过 Rails 的 API 或直接连接数据库来绕过验证。甚至一些无意的错误，比如我们代码中的缺陷，也可能引入安全漏洞。

我们希望的是，能从根本上阻止非公司邮箱地址进入数据库。大多数 SQL 数据库并不具备强大的功能来防止不良数据。然而，借助 Postgres，我们可以通过使用一个名为“检查约束”的特性来实现这一点。本章将围绕如何在 Rails 的数据库迁移中为 Postgres 设置一个检查约束展开。

在探讨 Postgres 如何解决我们的漏洞之前，让我们先简单了解一下，明确我们到底要解决什么问题。

#### 揭露 Devise 和 Rails 留下的安全漏洞

要验证我们应用程序中的安全漏洞非常简单：创建一个新用户，登出，然后在数据库中更改该用户的邮箱地址，再用新的邮箱地址和之前的密码重新登录即可。这个问题可能听起来有点理论化，但实际发生的可能性比你想象的要高得多。

即使在一家小公司，也可能有一些访问数据库的流程不属于我们应用程序的一部分，因此无法受益于我们 User 模型中的验证。此外，Rails 本身也提供了像 `update_attribute` 这样绕过验证的方法，这意味着如果代码中存在使用这些方法的软件缺陷，就可能引入安全漏洞。

这个问题如何演变成一个真实的麻烦呢？设想一个叫莎莉的新员工。在莎莉入职第一天，她的公司邮箱还没设置好，但她需要使用 Shine。莎莉是由工程师鲍勃招募的。鲍勃想在朋友莎莉入职第一天帮帮她，于是用她的个人邮箱地址为她创建了一个用户，这样她就能开始使用 Shine 了。

几个月后，莎莉离开了公司，人力资源部的亚伦去停用她访问公司系统的权限。亚伦认为，只要停用了莎莉的公司邮箱账户，她就无法再访问任何内部系统了。但亚伦不知道，莎莉其实一直在使用她的个人邮箱账户进行操作。于是，我们现在面临的情况是：公司以为莎莉的访问权限已被切断，但实际上并没有。

尽管这一切都是假设，但现在看来，它比最初感觉更有可能发生。当面临此类安全问题时，你必须权衡安全漏洞带来的损失与防范它的成本。这意味着我们需要弄清楚，防止这种攻击向量需要投入多少精力。

如果防范它需要耗费好几天时间，那可能就不值得了。但既然我们使用的是 Postgres，这只需要一行代码就能搞定，那就是使用 *检查约束*。

#### 使用检查约束防止不良数据

如果你做过一些数据库工作，你肯定熟悉“非空约束”（NOT NULL），它能防止向数据库表的列中插入空值。

```
CREATE TABLE people (
    id         INT           NOT NULL,
    name       VARCHAR(255)  NOT NULL,
    birthdate  DATE          NULL
);
```

在这个表中，`id` 和 `name` 不能为 NULL，但 `birthdate` 可以。Postgres 将“空约束”的概念大大扩展，允许在字段上设置任意的约束。Postgres 还支持正则表达式。这意味着我们可以为电子邮件字段创建一个约束，要求其值必须匹配我们在 Rails 代码中使用的那个正则表达式。这将从根本上阻止非公司邮箱地址被插入表中。

首先，我们将创建一个新的迁移，在其中添加这个约束。

```
$ bundle exec rails g migration add-email-constraint-to-users
  invoke  active_record
  create    db/migrate/20150303133619_add_email_constraint_to_users.rb
```

编写 Rails 迁移的 *领域特定语言*（DSL）没有提供创建此约束的任何手段，因此我们必须使用纯 SQL 来完成。尽管 Postgres 的 *数据定义语言*（DDL）看起来与我们通常在迁移中使用的不同，但它仍然相对简单直接，并且在线上有完善的文档。¹

我们约束的基本结构是：我们要“修改” USERS 表，“添加”一个约束，该约束将“检查”电子邮件列的无效值。我们的迁移代码将如下所示（参见以下边栏了解为什么我们使用旧的 `up` 和 `down` 方法）。

```
login/add-postgres-constraint/shine/db/migrate/20150303133619_add_email_constraint_to_users.rb
class AddEmailConstraintToUsers < ActiveRecord::Migration
  def up
    execute %{
      ALTER TABLE
        users
      ADD CONSTRAINT
        email_must_be_company_email
      CHECK ( email ~* '^[^@]+@example\\.com' )
    }
  end

  def down
    execute %{
      ALTER TABLE
        users
      DROP CONSTRAINT
        email_must_be_company_email
    }
  end
end
```

`~*` 操作符是 Postgres 执行正则表达式匹配的方式。因此，这段代码意味着电子邮件列的值必须匹配我们给出的正则表达式，否则插入或更新命令将会失败。这个正则表达式与我们配置 Devise 时使用的几乎相同。

让我们看看它的实际效果。首先，我们将运行迁移。

##### 为什么我们的 Rails 迁移没有使用 change 方法？

Rails 3.1 引入了通过迁移 DSL 中的 `change` 方法实现 *可逆迁移* 的概念。Rails 的作者们意识到，大多数 `down` 方法的实现只是为了撤销 `up` 方法内部的操作，Rails 可以自动推断出如何反转 `up` 方法中的代码。

为了使这能工作，程序员需要将 `change` 方法的内容限制在 Rails 知道如何反转的迁移方法内，这些方法列在 `ActiveRecord::Migration::CommandRecorder` 中。

在本书我们将编写的大多数迁移中，我们不使用那些方法，而通常只使用 `execute`，因为我们需要运行 Postgres 特定的命令。我们也可以在 Reversible Migrations 框架内通过使用 `reversible` 来工作，但生成的代码有些笨拙：

```
class AddEmailConstraintToUsers < ActiveRecord::Migration
  def change
    reversible do |direction|
      direction.up {
        execute %{
          ...
        }
      }
      direction.down {
        execute %{
          ...
        }
      }
    end
  end
end
```

由于 `up` 和 `down` 并没有被弃用，对于我们将要编写的这类迁移，坚持使用旧的语法反而更简单。

² http://api.rubyonrails.org/classes/ActiveRecord/Migration/CommandRecorder.html

```
$ bundle exec rake db:migrate
== 20150303133619 AddEmailConstraintToUsers: migrating ==========
-- execute("ALTER TABLE
  users
ADD CONSTRAINT
  email_must_be_company_email
CHECK ( email ~* '[A-Za-z0-9._%\-]+@example\.com' )
;
")
   -> 0.0012s
== 20150303133619 AddEmailConstraintToUsers: migrated (0.0013s) =========
```

如果你运行了迁移并看到类似以下的错误，你需要做更多的工作来应用此更改。

```
$ bundle exec rails db:migrate
ActiveRecord::StatementInvalid: PG::CheckViolation: ERROR:
  check constraint "email_must_be_company_email" is violated by some row:
      ALTER TABLE
        users
      ADD CONSTRAINT
        email_must_be_company_email
      CHECK ( email ~* '[A-Za-z0-9._%-]+@example\.com' )
;
```

这意味着你的开发数据库中至少有一行数据，其电子邮件列的值违反了我们的新约束。Postgres 拒绝应用此约束，因为它不知道该如何处理。

在开发环境中，你可以轻松地更改或删除那些违反约束的行。但如果你是在一个活跃的生产数据集上操作，你就没有这种便利了。你需要更有创意地处理。有几种方法可以解决：

- 创建一个迁移，删除所有使用不良电子邮件地址的用户。这是很极端的措施，但确实有效。
- 创建一个迁移，为现有的不良账户分配一个虚假的公司邮箱地址。这将阻止这些用户登录，但能保留他们的历史记录。你可以稍后手动纠正这些账户，同时约束也能得到满足。
- 你也可以做一些更复杂的事情，比如用一个新字段来区分活跃用户和非活跃用户，并阻止非活跃用户登录。然后，你的检查约束可以只检查活跃用户，例如：`active = true AND email ~* '[A-Za-z0-9._%-]@example\.com'`。

无论如何，如果你正在为一个正在运行的生产系统添加约束，你需要更加小心。

##### 约束生效

应用迁移后，让我们看看它是如何工作的。首先，我们将插入一个电子邮件地址属于我们公司域名的用户。

```
$ bundle exec rails dbconsole
shine_development> INSERT INTO
                    users (
                      email,
                      encrypted_password,
```

¹ http://www.postgresql.org/docs/9.5/static/ddl-constraints.html



created_at,
    updated_at
)
VALUES (
    'foo@example.com',
    '$abcd',
    now(),
    now()
);

INSERT 0 1

一切如预期般正常工作。现在，让我们尝试使用一个*不同的*域名来插入用户。

```
shine_development> INSERT INTO
    users (
        email,
        encrypted_password,
        created_at,
        updated_at
    )
    VALUES (
        'foo@bar.com',
        '$abcd',
        now(),
        now()
    );

ERROR:  new row for relation "users" violates
        check constraint "email_must_be_company_email"
DETAIL: Failing row contains (4,
                             foo@bar.com,
                             '$abcd',
                             null,
                             null,
                             null,
                             0,
                             null,
                             null,
                             null,
                             null,
                             '2015-03-03 12:12:14.000',
                             '2015-03-03 12:12:14.000').
```

我们可以看到，Postgres 会拒绝将无效数据插入表中（并且我们还能得到一条非常有用的错误信息）。这意味着，无论是恶意的应用程序、我们代码中的错误，还是生产控制台中的开发人员，都无法让任何没有公司邮箱地址的用户获得访问权限。

考虑到这几乎没有花费什么功夫，却能给我们带来安心的保障，添加这种级别的安全措施是毋庸置疑的明智之举。Postgres 使其变得简单，这意味着保护我们网站的成本很低。

最后还有一件事需要修改，因为我们使用了一个 Postgres 特有的功能。默认情况下，Rails 会在 `db/schema.rb` 中存储数据库模式的快照，这是一个使用 Rails 迁移 DSL 的 Ruby 源文件。Rails 通过检查数据库模式并创建本质上是一个单一迁移（用 Ruby 编写）来从头开始创建模式，从而生成此文件。测试使用它来创建一个全新的数据库。

问题在于 Rails 不知道 check 约束的存在，因此我们刚刚添加的约束不会出现在 `db/schema.rb` 中。这很容易解决，只需告诉 Rails 使用 SQL 而不是 Ruby 来存储模式即可。我们可以通过在 `config/application.rb` 中添加一行配置来实现。

```
login/add-postgres-constraint/shine/config/application.rb
config.active_record.schema_format = :sql
```

然后，我们需要删除旧的 `db/schema.rb` 文件，通过运行迁移创建 `db/structure.sql`，最后通过删除并重新创建来重置我们的测试数据库。我们可以使用 `rake` 完成所有这些操作。

```
$ rm db/schema.rb
$ bundle exec rake db:migrate
$ RAILS_ENV=test bundle exec rake db:drop
$ RAILS_ENV=test bundle exec rake db:create
```

> **你可能会在 `db/structures.sql` 中遇到变动**

因为 `db/structure.sql` 是 Postgres 特定的模式转储，它的某些方面依赖于本地环境。例如，如果你使用了 `add_foreign_key`，Postgres 自动生成的名称在不同的机器上可能会有所不同。

这对你的应用程序行为来说不是什么大问题，因为 `db/structure.sql` 在生产环境中不会被使用，但它可能会在版本控制历史中产生不必要的变动。你可以通过严格控制每位开发人员使用的 Postgres 版本、为约束和索引提供显式名称以及不提交该文件的无关更改来应对这个问题。

# 为什么要使用 Rails 验证？

既然 check 约束给了我们如此强大的功能，为什么还要费心使用 Rails 验证呢？部分答案在于为什么从全栈视角看待开发如此重要——那就是用户体验。

Rails 验证是让用户在通过 Web 表单提供数据时获得出色体验的一种优雅而强大的方式。验证 API 极具表现力、可配置且可扩展。如果你从我们的代码中移除验证，并尝试使用无效的电子邮件进行注册，你将得到一个异常——这不是一个好的用户体验。

这*确实*会导致一些重复，从而可能让不一致性悄然进入我们的应用，但我们可以通过为每一层架构编写测试（我们将在 [第 6 章，测试这个花哨的新代码，第 83 页](http://www.it-ebooks.info) 中进行）来对抗这种重复。

# 下一步：使用 Postgres 索引加速模糊搜索

我们的注册和登录功能现在既安全*又*易用。通过结合 Postgres 和 Bootstrap 的优势，我们很好地体验了使用完整的应用程序栈来交付一个优秀功能的过程。这些工具的力量使我们能够轻松、快速地处理应用程序的任何重要部分——身份验证——而不会牺牲安全性或用户体验。

在下一章中，我们将开始一个新功能：客户搜索。搜索是了解全栈开发各个方面的绝佳方式。它包含了所有要素：用户输入、复杂的输出和复杂的数据库查询。我们将从实现一个简单的模糊搜索开始这个功能，然后我们可以使用 Postgres 提供的特殊索引来检查和优化它。

![](img/b4e857d1863b7452330f13fed81e7cd5_57_0.png)

## 第 3 章

### 使用高级 Postgres 索引实现快速查询

我们的用户现在可以使用一个精心设计的登录表单安全地登录到 Shine，这是一个体验 Postgres 和 Bootstrap 所能提供的功能的好方法。在接下来的几章中，我们将实现一个客户搜索功能，更深入地了解 Postgres 和 Bootstrap。我们还将在第 5 章 *使用 AngularJS 构建动态 UI*（第 61 页）中开始学习 AngularJS。

在本章中，我们将实现搜索功能的基础部分，它的性能表现会不佳。这将让你了解 Postgres 的高级索引功能，无需更改任何代码或设置新的基础设施，就能加速这个搜索。你还将学习如何在 Postgres 中理解查询性能，从而确保你创建的索引能带来你想要的性能提升。

由于这是我们为该功能编写的第一个代码片段，我们还需要一些 UI 和中间件逻辑。虽然本章主要关于 Postgres，但我们将在所有架构层中进行工作。

具体来说，我们将在 Rails 中编写搜索逻辑的基础部分，你将学习如何在 Bootstrap 中使用输入组（input groups）来设置表单样式，以及 Bootstrap 如何设置表格样式。在第 4 章 *创建清晰的搜索结果*（第 51 页）中，我们将花更多时间在搜索结果本身上。

首先，我们将实现一个简单的模糊搜索，允许我们的用户根据名字、姓氏或电子邮件来定位客户。它看起来会像下面这样：

![](img/b4e857d1863b7452330f13fed81e7cd5_58_0.png)

之后，我们将使用 Postgres 的*查询计划*来查看 Active Record 的 SQL 查询的性能。然后，我们将使用一种特殊类型的索引来加速我们的搜索，并通过重新检查新的查询计划来验证其效果。这一切可能感觉非常底层，但你会惊讶于只需几行代码就能从 Postgres 中获得如此出色的性能。

让我们开始实现搜索的简单版本。

#### 使用 Rails 实现基础的模糊搜索

正如我们在 [简介，第 xi 页](https://example.com) 中提到的，Shine 将与一个现有的面向客户的应用程序共享一个数据库。我们要构建的客户搜索功能将搜索该数据库中的一个表。

在现实世界中，我们的数据库已经存在，我们会直接连接到它。既然情况并非如此（因为这是书中的一个示例），我们需要通过在 Shine 的数据库中创建该表来模拟它的存在。而且，由于我们将使用 Postgres 查询性能优化，我们的表需要包含大量数据。

##### 设置新表和数据

如果我们使用的是现有的表，我们就不需要迁移——我们只需创建 Customer 模型就完成了。但情况并非如此（因为这是书中的一个示例），所以我们需要自己创建这个表。它最终会看起来像 [第 35 页的模式](https://example.com)。

一个客户拥有名字和姓氏、电子邮件地址、用户名、创建日期和最后更新日期。所有字段都不允许为空，并且 username 和 email 字段中的数据都必须是唯一的（这就是“index_customers_on_email” UNIQUE, btree (email) 所告诉我们的）。这或多或少就是我们对存储客户信息的表的期望。



##### 最终的客户表结构

| 列名 | 类型 | 约束条件 |
|---|---|---|
| id | integer | not null default nextval('customers_id_seq') |
| first_name | character varying | not null |
| last_name | character varying | not null |
| email | character varying | not null |
| username | character varying | not null |
| created_at | timestamp without time zone | not null |
| updated_at | timestamp without time zone | not null |

索引：
"customers_pkey" PRIMARY KEY, btree (id)
"index_customers_on_email" UNIQUE, btree (email)
"index_customers_on_username" UNIQUE, btree (username)

由于这个表在我们的示例中还不存在，我们可以使用 Rails 的模型生成器来创建它。这将同时创建创建此表的数据库迁移文件以及允许我们在代码中访问它的 `Customer` 类。

```
$ bundle exec rails g model customer first_name:string \
                                last_name:string \
                                email:string \
                                username:string
      invoke  active_record
      create    db/migrate/20150304140122_create_customers.rb
      create    app/models/customer.rb
```

Rails 创建的迁移文件将定义我们的表、列名及其类型，但它不会包含 `not null` 和唯一约束。我们可以通过打开 `db/migrate/20150304140122_create_customers.rb` 文件轻松地自己添加这些约束。

search/setup-customer-data/shine/db/migrate/20150304140122_create_customers.rb

```
class CreateCustomers < ActiveRecord::Migration
  def change
    create_table :customers do |t|
      t.string :first_name, null: false
      t.string :last_name, null: false
      t.string :email, null: false
      t.string :username, null: false
      t.timestamps null: false
    end

    add_index :customers, :email, unique: true
    add_index :customers, :username, unique: true
  end
end
```

创建完成后，我们可以继续运行迁移。

```
$ bundle exec rake db:migrate
== 20150304140122 CreateCustomers: migrating ===================
-- create_table(:customers)
   -> 0.0193s
-- add_index(:customers, :email, {:unique=>true})
   -> 0.0037s
-- add_index(:customers, :username, {:unique=>true})
   -> 0.0029s
== 20150304140122 CreateCustomers: migrated (0.0262s) ===========
```

接下来，我们需要一些客户数据。与其为您提供一个巨大的数据库转储文件来安装（或将其包含在本书的代码下载中），我们将通过算法生成数据。我们的目标是生成 350,000 行“看起来真实”的数据。为了帮助我们，我们将使用一个名为 <i>faker</i> 的 gem，它通常用于创建测试数据。首先，我们将它添加到我们的 `Gemfile` 中。

```
search/setup-customer-data/shine/Gemfile
gem 'faker'
```

然后，我们安装它。

```
$ bundle install
Installing faker 1.4.3
```

我们现在可以使用 `faker` 来创建看起来真实的数据，这将使我们在开发环境中使用 Shine 变得容易得多，因为我们将拥有听起来真实的姓名和电子邮件地址。我们将通过编写一个小脚本 `db/seeds.rb` 来创建这些数据。Rails 的种子数据功能旨在用参考数据（如国家列表）预填充一个新的数据库，但它也可以用于创建我们的示例数据。

```
search/setup-customer-data/shine/db/seeds.rb
350_000.times do |i|
    Customer.create!(
        first_name: Faker::Name.first_name,
        last_name: Faker::Name.last_name,
        username: "#{Faker::Internet.user_name}#{i}",
        email: Faker::Internet.user_name + i.to_s +
                "@#{Faker::Internet.domain_name}")
end
```

我们将索引追加到用户名和电子邮件后面的原因是为了确保这些值是唯一的。由于我们在创建表时为这些字段添加了唯一约束，`faker` 将需要超过 350,000 种变化，并且具有完美的随机分布。与其单纯地希望如此，我们将通过添加数字来确保唯一性。创建好我们的种子文件后，我们将运行它（这将需要一些时间——可能需要 30 分钟——取决于您计算机的性能）。

```
$ bundle exec rake db:seed
```

现在我们的表中充满了数据，我们可以开始实现搜索功能的基础部分了。

##### 构建搜索界面

开始一个新功能时，最好从用户界面开始，特别是如果我们没有设计师提前为我们设计好界面的话。回想一下，我们的需求是允许按名字、姓氏和电子邮件地址进行搜索。我们不要求用户指定他们正在搜索哪个字段，而是提供一个搜索框，并在后端对所有字段进行包含性搜索。我们还将以表格形式显示结果，因为这是搜索结果非常典型的做法。

搜索将实现为客户资源的 `index` 操作。首先，我们在 `config/routes.rb` 中添加一条路由。

```
search/search-ui/shine/config/routes.rb
resources :customers, only: [ :index ]
```

这个路由期望 `CustomersController` 类上有一个 `index` 方法，所以接下来让我们创建它。我们将实现它来仅获取数据库中的前 10 个客户，这样我们就有一些数据可以用来设计视图的样式。

```
search/search-ui/shine/app/controllers/customers_controller.rb
class CustomersController < ApplicationController
  def index
    @customers = Customer.all.limit(10)
  end
end
```

我们现在可以开始在 `app/views/customers/index.html.erb` 中构建视图了。我们的视图需要两个主要部分：一个搜索表单和一个结果表格。我们还需要一个标题，让用户知道他们所在的页面。

```
search/search-ui/shine/app/views/customers/index.html.erb
<header>
  <h1 class="h2">客户搜索</h1>
</header>
```

接下来，我们将创建搜索表单。因为只有一个字段，我们不需要一个显式的标签（尽管我们会包含一个只对屏幕阅读器可见的标记）。我们想要的设计是一个单行，包含字段和提交按钮，填充容器的水平宽度（一个大的字段会让人感觉友好且易于使用）。

Bootstrap 为一种叫做 *input group* 的组件提供了 CSS。input group 允许您将元素附加到表单字段上。在我们的例子中，我们将使用它将提交按钮附加到文本字段的右侧。这，再加上 Bootstrap 将输入标签样式设置为 100% 宽度，将给我们想要的效果。

```
search/search-ui/shine/app/views/customers/index.html.erb
<section class="search-form">
  <%= form_for :customers, method: :get do |f| %>
    <div class="input-group input-group-lg">
      <%= label_tag :keywords, nil, class: "sr-only" %>
      <%= text_field_tag :keywords, nil,
            placeholder: "名字、姓氏或电子邮件地址",
            class: "form-control input-lg" %>
      <span class="input-group-btn">
        <%= submit_tag "查找客户",
              class: "btn btn-primary btn-lg" %>
      </span>
    </div>
  <% end %>
</section>
```

我们标签上的 `sr-only` 类是由 Bootstrap 提供的，意思是“仅屏幕阅读器可见”。您应该在语义上“必需”（如表单标签）但出于美观原因您不想让其可见的元素上使用它。这使您的 UI 对所有设备上的用户都尽可能具有包容性。

我们的搜索表单样式设置好后（我们稍后会看到它的样子），我们将为结果创建一个简单的表格。将类 `table` 应用于任何表格都会使 Bootstrap 为其内容适当地设置表格样式。添加第二个类 `table-striped` 将创建一种“条纹”效果，其中每隔一行的背景为浅灰色。这可以帮助用户在具有许多行的表格中进行视觉导航。

```
search/search-ui/shine/app/views/customers/index.html.erb
<section class="search-results">
  <header>
    <h1 class="h3">结果</h1>
  </header>
  <table class="table table-striped">
    <thead>
      <tr>
        <th>名字</th>
        <th>姓氏</th>
        <th>电子邮件</th>
        <th>用户名</th>
      </tr>
    </thead>
    <tbody>
      <% @customers.each do |customer| %>
        <tr>
          <td><%= customer.first_name %></td>
          <td><%= customer.last_name %></td>
          <td><%= customer.email %></td>
          <td><%= customer.username %></td>
        </tr>
      <% end %>
    </tbody>
  </table>
</section>
```



###### 实现搜索逻辑

现在表格样式已经设置完成，我们可以查看整个视图了。效果看起来相当不错，而且我们还没编写任何实际的CSS代码。

既然用户界面已经就绪，接下来只需将`CustomersController`中`index`方法的实现替换为实际的搜索逻辑即可。

从高层次看，我们的搜索功能应该接收一个字符串并正确处理。因为用户是通过电子邮件与客户交互的，所以我们希望按邮箱搜索；但考虑到客户有时使用多个邮箱地址，我们同时也需要按名字和姓氏搜索。更严格地说，我们的需求如下：

-   如果搜索词包含“@”字符，则按该词搜索邮箱。
-   使用邮箱的*名称部分*来搜索名字和姓氏（例如，对于“bob123@example.com”这个搜索词，我们将搜索“bob”）。
-   如果搜索词*不*包含“@”字符，则不搜索邮箱，而是搜索名字和姓氏。
-   搜索应不区分大小写。
-   名字和姓氏的搜索应匹配以搜索词开头的名称，因此搜索“Bob”应匹配“Bobby”。
-   结果应排序，使精确匹配的邮箱排在最前，其他匹配项按姓氏排序。

这并不是最出色的搜索算法，但对于我们此处的目的——实现功能并展示即使是中等复杂度查询中也存在的性能问题——已经足够了。

我们运行的搜索有两个棘手的问题。第一，我们希望匹配不区分大小写，而Active Record没有直接实现这一点的API。第二，我们希望精确匹配的邮箱排在最前。幸运的是，Postgres提供了同时实现这两点的方法。我们可以使用像`lower(first_name) LIKE 'bob%'`这样的SQL语句，并且可以在ORDER BY子句中使用复杂的表达式。最终，我们想要的查询应该像这样：

```sql
SELECT
    *
FROM
    customers
WHERE
    lower(first_name) LIKE 'bob%' OR
    lower(last_name)  LIKE 'bob%' OR
    lower(email)      =      'bob@example.com'
ORDER BY
    email = 'bob@example.com' DESC,
    last_name ASC
```

Postgres的ORDER BY可以接受各种各样的表达式。根据文档，它可以是“查询SELECT列表中有效的任何表达式”。³ 在我们的例子中，我们可以根据将email列值与bob@example.com匹配的结果来排序字段。这将对每一行计算出真或假。

> 3. http://www.postgresql.org/docs/9.5/static/queries-order.html

因为Postgres认为false小于true，所以升序排序会先列出不匹配bob@example.com的行，因此我们使用desc来将邮箱匹配的行排在最前。

要使用Active Record执行此查询，我们需要编写以下代码：

```ruby
Customer.where("lower(first_name) LIKE :first_name OR " +
               "lower(last_name) LIKE :last_name OR " +
               "lower(email) = :email", {
    first_name: "bob%",
    last_name: "bob%",
    email: "bob@example.com"
}).order("email = 'bob@example.com' desc, last_name asc")
```

注意我们在名字搜索词后添加了%并使用like，以满足“以...开头”的要求。我们必须这样做，因为Active Record没有直接实现此功能的API。为了在我们的代码中创建此查询，让我们创建一个名为CustomerSearchTerm的类，它可以解析params[:keywords]并生成where和order所需的参数。

我们的类将公开三个属性：where_clause、where_args和order。这些值将根据搜索类型的不同而不同。如果用户的搜索词包含@，我们将在搜索last_name和first_name之外，还要搜索email列。如果没有@，我们只搜索first_name和last_name。

假设存在两个名为build_for_email_search和build_for_name_search的私有方法，它们将根据搜索词指定的搜索类型适当地设置属性。我们稍后会看到它们的实现，但以下是在CustomerSearchTerm的构造函数中使用它们的方式：

```ruby
search/naive-search/shine/app/models/customer_search_term.rb
class CustomerSearchTerm
  attr_reader :where_clause, :where_args, :order
  def initialize(search_term)
    search_term = search_term.downcase
    @where_clause = ""
    @where_args = {}
    if search_term =~ /@/
      build_for_email_search(search_term)
    else
      build_for_name_search(search_term)
    end
  end
end
```

我们首先将搜索词转换为小写，以便后续不必再做转换，并且我们也在假设`@where_clause`和`@where_args`会被我们的私有方法修改的情况下初始化它们。

让我们首先实现`build_for_name_search`。我们将创建一个辅助方法`case_insensitive_search`来构造我们需要的SQL片段，并用它来在`build_for_name_search`中构建`@where_clause`。我们还将创建一个名为`starts_with`的辅助方法来处理在搜索词后添加`%`。

```ruby
search/naive-search/shine/app/models/customer_search_term.rb
def build_for_name_search(search_term)
  @where_clause << case_insensitive_search(:first_name)
  @where_args[:first_name]  = starts_with(search_term)

  @where_clause << " OR #{case_insensitive_search(:last_name)}"
  @where_args[:last_name] = starts_with(search_term)

  @order = "last_name asc"
end

def starts_with(search_term)
  search_term + "%"
end

def case_insensitive_search(field_name)
  "lower(#{field_name}) like :#{field_name}"
end
```

接下来，我们将实现`build_for_email_search`，它稍微复杂一些。给定搜索词“bob123@example.com”，我们希望在搜索的邮箱部分使用这个确切的词。但因为我们希望first_name或last_name以“bob”开头的行，我们将创建一个名为`extract_name`的辅助方法，该方法使用正则表达式和`gsub`来删除`@`之后的所有内容以及任何数字。

```ruby
search/naive-search/shine/app/models/customer_search_term.rb
def extract_name(email)
  email.gsub(/@.*$/, '').gsub(/[0-9]+/, '')
end
```

最后还有一个复杂点，那就是排序。要创建我们想要的ORDER BY子句，看起来可能需要这样做：

`@order = "email = '#{search_term}' desc, last_name asc"`

如果构建这样的SQL字符串让您担忧，那是应该的。因为search_term包含用户提供的数据，它可能通过SQL注入创建一个攻击向量。⁴ 为了防止这种情况，我们需要在将search_term发送给Postgres进行查询之前对其进行SQL转义。Active Record提供了一个quote方法，可在ActiveRecord::Base的连接对象上使用。

掌握了这个知识以及我们的辅助方法extract_name_from_email，我们现在可以实现build_for_email_search了。

```ruby
search/naive-search/shine/app/models/customer_search_term.rb

def build_for_email_search(search_term)
  @where_clause << case_insensitive_search(:first_name)
  @where_args[:first_name] = starts_with(extract_name(search_term))

  @where_clause << " OR #{case_insensitive_search(:last_name)}"
  @where_args[:last_name] = starts_with(extract_name(search_term))

  @where_clause << " OR #{case_insensitive_search(:email)}"
  @where_args[:email] = search_term

  @order = "lower(email) = " + ActiveRecord::Base.connection.quote(search_term) + " desc, last_name asc"
end
```

注意，我们在case_insensitive_search中创建SQL片段时不需要使用quote，因为涉及的字符串是来自我们代码中的字面量，而不是用户输入。因此，我们知道它们是安全的。

既然CustomerSearchTerm已经实现，我们可以在CustomersController中使用它来实现搜索。

```ruby
search/naive-search/shine/app/controllers/customers_controller.rb

class CustomersController < ApplicationController
  def index
    if params[:keywords].present?
      @keywords = params[:keywords]
      customer_search_term = CustomerSearchTerm.new(@keywords)
      @customers = Customer.where(
                    customer_search_term.where_clause,
                    customer_search_term.where_args).
                order(customer_search_term.order)
    else
      @customers = []
    end
  end
end
```

这可能看起来很复杂，但重要的是要注意，这个搜索与我们实际想要实现的相比已经大大简化了。我们可能确实需要更复杂的功能；例如，搜索词"Bob Jones"应该触发对"bob"的名搜索和对"jones"的姓搜索。关键在于，我们这种简化的搜索对于Active Record的API来说仍然过于复杂。我们必须创建自己的`where`子句和`order by`。

现在我们的搜索功能已经实现，我们可以通过启动服务器（通过`rails server`）并导航到`http://localhost:3000/customers`来查看结果。你会看到邮箱匹配的结果列在第一位，其余结果则按姓氏排序。

![查询结果示意图](img/b4e857d1863b7452330f13fed81e7cd5_68_0.png)

根据你使用的计算机不同，这个搜索可能看起来足够快，也可能显得有点慢。如果`customers`表有更多行，或者我们的数据库承受着真实生产环境的压力，这个搜索可能会慢到无法接受。一种流行的解决方案是将结果缓存到NoSQL数据库（如Elasticsearch）中。

虽然缓存可能有其适用场景，但Postgres提供了比普通SQL数据库更多的选项来加速搜索，这意味着在使用额外数据存储使架构复杂化之前，我们可以通过直接实现获得很大提升。在下一节中，你将了解Postgres提供的强大索引功能。你会看到它们比大多数SQL数据库提供的索引强大得多。

###### 通过查询计划理解查询性能

如果你不熟悉数据库索引，Wikipedia有一个相当好的定义，^6 但本质上，索引是在数据库内部创建的一种数据结构，用于加速查询操作。通常，数据库使用像B-tree这样的高级数据结构来查找你需要的数据，而无需检查表中的每一行。

如果你*熟悉*索引，你可能只熟悉Active Record的Migrations API能创建的那种索引。这个API提供了一种"最低共同标准"的方法。我们最多只能在`last_name`、`first_name`和`email`上创建索引。这样做实际上对我们没有帮助，因为我们需要匹配*以*搜索词开头的值，并忽略大小写。

Postgres允许创建更复杂的索引。为了看看这如何提供帮助，让我们要求Postgres告诉我们它将如何执行我们现有的查询。这可以通过在SQL语句前加上`EXPLAIN ANALYZE`来实现。输出有些晦涩，但很有用。我们将逐步分析它。

```sql
$ bundle exec rails dbconsole
shine_development> EXPLAIN ANALYZE
          SELECT *
          FROM   customers
          WHERE
            lower(first_name) like 'bob%' OR
            lower(last_name)  like 'bob%' OR
            lower(email)      = 'bob@example.com'
          ORDER BY
            email = 'bob@example.com' DESC,
            last_name ASC ;
```

```
QUERY PLAN
------------------------------------------------------------------------------
 Sort  (cost=15479.51..15494.00 rows=5797 width=79)
       (actual time=957.825..957.843 rows=234 loops=1)
 Sort Key: (((email)::text = 'bob@example.com'::text)), last_name
 Sort Method: quicksort  Memory: 57kB
 ->  Seq Scan on customers  (cost=0.00..15117.17 rows=5797 width=79)
       (actual time=33.091..955.392 rows=234 loops=1)
       Filter: (((lower((first_name)::text) ~~ 'bob%'::text) OR
                 (lower((last_name)::text) ~~ 'bob%'::text)  OR
                 (lower((email)::text) = 'bob@example.com'::text)))
       Rows Removed by Filter: 388153
 Total runtime: 957.945 ms
```

这段"天书"就是*查询计划*，如果你知道如何解读它，它非常有用。其中有四个部分将帮助我们理解Postgres将如何执行我们的查询。

1.  这里，Postgres告诉我们它正在对结果进行排序，这很合理，因为我们的查询中使用了`order by`子句。其中的细节（例如，cost=15479.51）对于微调查询很有用，但我们现在不关心这个。只需知道排序是查询的一部分即可。
2.  这是*这个*查询计划中最重要的信息。"Seq Scan on customers"意味着Postgres必须检查表中的每一行来满足查询。这意味着表越大，Postgres需要做的搜索工作就越多。出于这个原因，你经常运行的查询不应该需要检查表中的每一行。
3.  这向我们展示了Postgres如何解释我们的`where`子句。它和我们查询中的内容基本一致，但Postgres用它解释这些值时使用的内部数据类型对其进行了注解。
4.  最后，Postgres估算了查询的运行时间。在这种情况下，它接近一秒。一秒钟对你我来说不算什么，但对数据库来说，这几乎是永恒。

鉴于这一切，很明显我们的查询性能会很差。它很可能在我们的开发机上表现不佳，在真实场景中肯定也无法扩展。

在大多数数据库中，由于大小写不敏感的搜索以及使用`like`，我们能做的不多。然而，Postgres可以创建一个能处理这种搜索方式的索引。

###### 为派生值和部分值创建索引

Postgres允许你在列的*转换*值上创建索引。这意味着我们可以为三个字段中的每一个的全小写值创建索引。此外，我们可以配置索引的方式，使Postgres能够优化我们正在进行的"以...开头"的搜索。基本语法如下：

```sql
CREATE INDEX
    customers_lower_last_name
ON
    customers (lower(last_name) varchar_pattern_ops);
```

如果你熟悉一般的索引创建，*varchar_pattern_ops*可能看起来很奇怪。这是Postgres的一个特性，称为*操作符类*。指定操作符类不是必需的；但是，Postgres使用的默认操作符类只会为精确匹配优化索引。因为我们在搜索中使用了`like`，我们需要使用非标准的操作符类`varchar_pattern_ops`。你可以在Postgres的文档中阅读更多关于操作符类的内容。

现在我们已经看到了创建这些索引所需的SQL，我们需要将它们适配到Rails迁移中。Rails没有提供通过Active Record的migrations API来执行此操作的方法，但它*确实*提供了一个`execute`方法，可以执行任意SQL。让我们使用Rails的生成器创建迁移文件。

```bash
$ bundle exec rails g migration add-lower-indexes-to-customers
  invoke  active_record
  create    db/migrate/20150308225243_add_lower_indexes_to_customers.rb
```

接下来，我们将编辑迁移文件，使用`execute`来创建索引。

```ruby
search/add-indexes/shine/db/migrate/20150308225243_add_lower_indexes_to_customers.rb
class AddLowerIndexesToCustomers < ActiveRecord::Migration
  def up
    execute %{
      CREATE INDEX
        customers_lower_last_name
      ON
        customers (lower(last_name) varchar_pattern_ops)
    }
    execute %{
      CREATE INDEX
        customers_lower_first_name
      ON
        customers (lower(first_name) varchar_pattern_ops)
    }
    execute %{
      CREATE INDEX
        customers_lower_email
      ON
        customers (lower(email))
    }
  end
  def down
    remove_index :customers, name: 'customers_lower_last_name'
    remove_index :customers, name: 'customers_lower_first_name'
    remove_index :customers, name: 'customers_lower_email'
  end
end
```

注意我们没有在email索引上使用操作符类，因为我们总是进行精确匹配。坚持使用默认的操作符类就足够了。



如果没有特殊原因，我们建议执行此操作。接下来，我们将运行这次迁移（注意，由于需要索引的数据量较大，可能耗时超过30秒）。

```
$ bundle exec rake db:migrate
== 20150308225243 AddLowerIndexesToCustomers: migrating ===================
-- execute("CREATE INDEX
           customers_lower_last_name
           ON
           customers (lower(last_name) varchar_pattern_ops)
         ")
   -> 9.8050s
-- execute("CREATE INDEX
           customers_lower_first_name
           ON
           customers (lower(first_name) varchar_pattern_ops)
         ")
   -> 10.1730s
-- execute("CREATE INDEX
           customers_lower_email
           ON
           customers (lower(email))
         ")
   -> 13.5807s
== 20150308225243 AddLowerIndexesToCustomers: migrated (33.5590s) =========
```

在我们尝试运行应用之前，让我们再次运行`EXPLAIN ANALYZE`，看看它的结果。请注意高亮显示的行。

```
$ bundle exec rails dbconsole
shine_development> EXPLAIN ANALYZE
                  SELECT *
                  FROM   customers
                  WHERE
                    lower(first_name) like 'bob%' OR
                    lower(last_name)  like 'bob%' OR
                    lower(email)      = 'bob@example.com'
                  ORDER BY
                    email = 'bob@example.com' DESC,
                    last_name ASC
                  ;
                  QUERY PLAN
--------------------------------------------------------------------
Sort  (cost=6308.33..6322.83 rows=5797 width=79)
      (actual time=19.802..19.820 rows=234 loops=1)
  Sort Key: (((email)::text = 'bob@example.com'::text)), last_name
  Sort Method: quicksort  Memory: 57kB
  ->  Bitmap Heap Scan on customers
        (cost=159.03..5945.99 rows=5797 width=79)
        (actual time=15.437..17.333 rows=234 loops=1)
Recheck Cond: ((lower((first_name)::text) ~~ 'bob%'::text) OR
               (lower((last_name)::text)  ~~ 'bob%'::text) OR
               (lower((email)::text) = 'bob@example.com'::text))
Filter: ((lower((first_name)::text) ~~ 'bob%'::text) OR
        (lower((last_name)::text)  ~~ 'bob%'::text) OR
        (lower((email)::text) = 'bob@example.com'::text))
  ->  BitmapOr  (cost=159.03..159.03 rows=5826 width=0)
        (actual time=15.307..15.307 rows=0 loops=1)
        ->  Bitmap Index Scan on customers_lower_first_name
              (cost=0.00..43.85 rows=1942 width=0)
              (actual time=9.331..9.331 rows=234 loops=1)
              Index Cond: ((lower((first_name)::text) >= 'bob'::text) AND
                           (lower((first_name)::text) <~ 'boc'::text))
        ->  Bitmap Index Scan on customers_lower_last_name
              (cost=0.00..43.85 rows=1942 width=0)
              (actual time=4.851..4.851 rows=0 loops=1)
              Index Cond: ((lower((last_name)::text) >= 'bob'::text) AND
                           (lower((last_name)::text) <~ 'boc'::text))
        ->  Bitmap Index Scan on customers_lower_email
              (cost=0.00..66.99 rows=1942 width=0)
              (actual time=1.122..1.122 rows=0 loops=1)
              Index Cond: (lower((email)::text) = 'bob@example.com'::text)
Total runtime: 20.027 ms
```

这次，出现了*更多*看似杂乱的技术细节，但如果我们仔细观察，对`customers`表的顺序扫描（Seq Scan）已经消失，并且我们可以看到关于`WHERE`子句的许多详细信息。高亮显示的行表明了*索引扫描*，这与我们之前看到的顺序扫描形成对比。索引扫描使用了我们的索引，因此*没有*检查表中的每一行来找到正确结果。我们可以看到它执行了三次查找，每次查找一个字段，使用我们的索引，然后将结果合并起来。

暂且不论Postgres具体是如何做到这一点的，我们可以看到结果快了大约50倍——查询应该能在20毫秒内完成！

如果我们现在在Shine应用中尝试搜索，结果几乎会立即返回。我们通过迁移中的几行SQL，将搜索性能提升了超过50倍。*而且*我们无需在Rails应用程序中修改一行代码。如果我们使用的是功能较弱的数据库，就需要为此搜索功能搭建新的基础设施，这可能对开发、维护和生产支持产生重大成本。

这类索引只是冰山一角——Postgres拥有许多高级功能。幸运的是，Rails使我们能够通过`execute`方法轻松使用这些功能，即使它们没有直接内置于Active Record API中。

随着搜索性能的提升，让我们最后再优化一下用户界面。Bootstrap的默认表格样式使我们能够迅速创建一个合理的用户界面。这让我们得以专注于Rails应用程序的行为和性能。如果我们现在就停止并发布当前版本，我们将发布一个令我们自豪的功能。但是，既然我们在这个功能上并没有投入*太多*时间，让我们看看是否有什么方法可以为我们的用户改善UI。

#### 下一步：使用Bootstrap列表组呈现更美观的结果

我们的搜索功能拥有了坚实的后端。它现在非常快速，而我们除了在数据库中添加几个索引外，什么也没做。考虑到我们并没有花太多时间在UI上，它实际上也还不算太差。但它可以变得更好。

下一章我们将回到前端，重新设计搜索结果。我们将看到，Bootstrap的众多辅助类和组件可以轻松尝试新的设计。这意味着我们可以为用户提供更好的软件，而无需在编写CSS上投入大量时间。

## 第四章

### 使用Bootstrap组件创建简洁的搜索结果

我们实现的客户搜索功能使用了表格来显示结果。表格是一种常用的设计组件，但它们并非总是最佳选择。它们之所以如此常见，并非因为结果必然是表格化的，而是因为表格在默认情况下看起来还算不错。所有内容都合理地对齐，并且表格的行和列特性默认就具有可用性。

Bootstrap为我们提供了比表格更多的选项来获得美观的结果。这就是我们将在本章中学到的内容。我们将重新设计结果样式，以实现两个目标：首先，我们将摒弃表格，创建更像Google搜索结果的样式，将每个客户信息格式化为一种*组件*风格，而不是表格中的一行。

这将演示如何通过使用Bootstrap的*列表组*、其排版样式和CSS浮动，轻松构建看似复杂的设计。我们还将使用Bootstrap的一个自定义组件对结果进行分页。而且我们*不会*编写任何CSS。

我们将构建的UI将看起来像[第52页的截图](page 52)。

让我们从移除表格并将其替换为基于组件的结果开始。

#### 创建无表格的Google风格搜索结果

如果我们自己来设计这个应用程序，那么定制一个非表格化的搜索结果页面（例如类似Google）的前景可能并不那么吸引人。我们需要弄清楚布局、设计和CSS才能将其做得恰到好处。由于我们总是承受着发布软件并转向下一个功能的压力，我们可能无法花时间去为用户提供更好的体验。

Bootstrap提供了许多组件，使我们能够轻松地*尝试*一些不同的东西，而无需投入大量时间。让我们尝试使用*列表组*组件。该组件以列表形式呈现信息，但允许我们比表格更灵活地格式化每个列表项的内容。

您会记得这个功能的原始动机——用户希望通过名称或电子邮件搜索客户，以查看他们是否在某个日期之前注册。这意味着注册日期相当重要。同样值得注意的是，我们的用户可能会收到客户发来的电子邮件，这些邮件中很可能包含他们的全名，例如 Bob Jones。最后，我们的用户可能会在他们的电子邮件中包含其用户名。

也许用户界面用每个用户一个迷你组件来呈现会比在表格中使用一行更好？

> Robert Jones bobby_kathlyn
> bob123@somewhere.net
> 加入于 2015-12-02

除非你经常编写CSS，否则这种布局看起来实现起来会有些棘手，特别是当你考虑到所有子组件的对齐效果有多好时。幸运的是，Bootstrap让这变得简单。我们将使用Bootstrap的三个特性来实现：列表组组件、小HTML元素内的排版行为，以及一些浮动元素辅助类。

列表组组件会为一组元素设置样式，使得每个元素的内容都包含在一个带边框的框内，并带有适当的间距和填充，以便在类似的元素列表中显示良好。为了使用它，我们将用一个带有`list-group`类的有序列表替换我们的表格，并为每个列表项添加`list-group-item`类。在每个列表元素内部，我们将根据信息对于当前任务的重要性，将每条信息放入适当的“H”标题元素中。

```
search/simple-list-group/shine/app/views/customers/index.html.erb
<section class="search-results">
  <header>
    <h1 class="h3">Results</h1>
  </header>
  <ol class="list-group">
    <%- @customers.each do |customer| %>
      <li class="list-group-item">
        <h2><%= customer.first_name %> <%= customer.last_name %></h2>
        <h3>Joined <%= l customer.created_at.to_date %></h3>
        <h4><%= customer.email %></h4>
        <h5><%= customer.username %></h5>
      </li>
    <%- end %>
  </ol>
</section>
```

结果有些混合，但我们可以看到设计开始成型，因为Bootstrap的列表组在格式化信息方面做得相当不错。请看[第54页的截图](page 54)。

接下来，我们要调整元素的位置以匹配我们之前的设计。主要挑战是让客户的加入日期对齐到组件的右侧。为此，我们将使用Bootstrap提供的一些用于浮动的辅助类。

###### 客户搜索

bob123@somewhere.net

搜索结果

| 姓名 | 加入日期 | 电子邮件 | 用户名 |
| :--- | :--- | :--- | :--- |
| Robert Jones | 2015-12-02 | bob123@somewhere.net | bobby_te |
| Easton Bob | 2015-12-02 | andres0@hamill.net | brionna0 |
| Tillman Bob | 2015-12-02 | constance.blanda1@kris.io | cortney_kreiger1 |

CSS中的浮动是将内容向左或向右移动并允许其他内容环绕它的方法。例如，如果我们把一些内容向左浮动，跟在浮动内容后面的标记将渲染到浮动内容的右侧。浮动是CSS中许多高级布局技术的基础。

实现这一点可能很棘手，特别是如果你不熟悉浮动在各种上下文中的行为。Bootstrap提供了两个我们将用来帮助实现设计的类：`pull-right`和`clearfix`（还有一个`pull-left`，但我们的设计不需要它）。

```
search/list-group-positioned/shine/app/views/customers/index.html.erb
<section class="search-results">
  <header>
    <h1 class="h3">Results</h1>
  </header>
  <ol class="list-group">
    <% @customers.each do |customer| %>
      <li class="list-group-item clearfix">
        <h3 class="pull-right">
          Joined <%= l customer.created_at.to_date %>
        </h3>
        <h2><%= customer.first_name %> <%= customer.last_name %></h2>
        <h4><%= customer.email %></h4>
    <% end %>
  </ol>
</section>
```

```
<h5><%= customer.username %></h5>
</li>
<% end %>
</ol>
</section>
```

我们将包含加入日期的`h3`元素移到了包含客户姓名的`h2`元素上方，因为我们希望姓名向左流动到加入日期的左侧。如果我们保持加入日期在原始位置，只有用户名和电子邮件会向左流动。

`clearfix`类由Bootstrap提供，用于“重置”浮动。由于浮动的实现方式，如果我们不重置它们，我们的页面会向右“爆炸”（很难解释，但试试移除`clearfix`类看看会发生什么）。现在我们的设计已经非常接近我们想要达到的效果了。

![](img/b4e857d1863b7452330f13fed81e7cd5_79_0.png)

![](img/b4e857d1863b7452330f13fed81e7cd5_79_1.png)

我们需要做的最后一件事是降低用户名和“Joined”标签的视觉权重。这能让其他信息以一种微妙的方式突出出来。为此，我们将这两个元素都放在`small`标签内，这将触发Bootstrap的替代排版样式。我们还会在“Joined”标签上使用`text-uppercase`类，使其在视觉上既微妙又明显地区别于组件中更动态的部分。

```
search/better-ui/shine/app/views/customers/index.html.erb
<section class="search-results">
  <header>
    <h1 class="h3">Results</h1>
  </header>
```

```
<ol class="list-group">
  <% @customers.each do |customer| %>
    <li class="list-group-item clearfix">
      <h3 class="pull-right">
        <small class="text-uppercase">Joined</small>
        <%= l customer.created_at.to_date %>
      </h3>
      <h2 class="h3">
        <%= customer.first_name %> <%= customer.last_name %>
        <small><%= customer.username %></small>
      </h2>
      <h4><%= customer.email %></h4>
    </li>
  <% end %>
</ol>
</section>
```

注意，我们还为用户的姓名添加了`h3`类。这将使其在视觉上与包含加入日期的`h3`元素完全相同。这样做将确保两个元素的文本在水平方向上正确对齐。这是一个细微的差别，但这样的打磨将使*Shine*对其用户来说体验更好。

现在，搜索看起来非常棒了！

![](img/b4e857d1863b7452330f13fed81e7cd5_80_0.png)

这种布局比你以前见过的要复杂得多，但Bootstrap使其变得简单易行，而且我们*仍然*没有编写任何CSS。这就是像Bootstrap这样的CSS框架的力量：如果你心中有一个设计，即使你只是想快速尝试一下，Bootstrap在每一级抽象层次上都提供了大量工具来实现它。

在继续之前，我们还有最后一件事需要处理。普通搜索返回了*大量*结果。这可能是因为我们的假数据只有有限的假用户名可供选择，但即使在真实的数据集中，常见的名字也可能产生比用户想要滚动浏览的更多的结果。让我们对结果进行分页，这样我们的用户一次只能看到十个结果，并假设他们想要的结果在前十条中。

##### 使用Bootstrap组件对结果进行分页

添加分页只需两步：调整查询以找到正确的“页面”，并在视图中添加分页控件。市面上有几个RubyGems可以帮我们，但自己编写代码量也不大。既然我们将在下一章将视图移植到Angular，那么此时集成一个gem收益甚微。

我们将一步一步来。首先，调整控制器以处理分页。

###### 在控制器中处理分页

为简单起见，我们将页面大小硬编码为10个结果，并查找一个新参数`:page`，它表示用户想要哪一页，默认值为0。

```
search/pagination/shine/app/controllers/customers_controller.rb
class CustomersController < ApplicationController
  PAGE_SIZE = 10

  def index
    @page = (params[:page] || 0).to_i

    # ...

  end
end
```

接下来，我们将使用`PAGE_SIZE`和`@page`来构建Active Record的`offset`和`limit`方法的参数。由于我们的结果是排序的，我们可以依赖这两个方法来可靠地翻页浏览结果，而不会改变页面之间的顺序。

```
search/pagination/shine/app/controllers/customers_controller.rb
@customers = Customer.where(
    customer_search_term.where_clause,
    customer_search_term.where_args).
    order(customer_search_term.order).
    offset(PAGE_SIZE * @page).limit(PAGE_SIZE)
```

这就是我们的控制器的全部内容。现在，我们将调整视图以允许分页。

###### 在视图中添加分页控件

为了保持简单，我们将采用上一页/下一页的分页方式。这意味着我们需要在页面上添加两个链接，我们可以通过将`@page`加1或减1并将结果传递给Rails提供的`customers_path`辅助方法来创建它们。

为了给链接添加样式，Bootstrap提供了一个我们可以使用的组件，称为*分页器*。让我们在一个局部模板中设置它，然后我们将用它在结果列表的*前面*和*后面*放置分页器（这使用户可以随时使用分页器）。我们已经高亮显示了Bootstrap为设置分页器样式所需的标记和类。特别注意*disabled*类，如果我们处于第一页，它将使“上一页”按钮呈现禁用状态。

```
search/pagination/shine/app/views/customers/_pager.html.erb
<nav>
  <ul class="pager">
    <li class="previous <%= page == 0 ? 'disabled' : '' %>">
      <%= link_to_if page > 0, "&larr; Previous".html_safe,
                     customers_path(keywords: keywords, page: page - 1) %>
    </li>
    <li class="next">
      <%= link_to "Next &rarr;".html_safe,
                 customers_path(keywords: keywords, page: page + 1) %>
    </li>
  </ul>
</nav>
```

现在，我们将把局部模板包含在`app/views/customers/index.html.erb`中。

```
search/pagination/shine/app/views/customers/index.html.erb
<section class="search-results">
  <header>
    <h1 class="h3">Results</h1>
  </header>
  <%= render partial: "pager", locals: { keywords: @keywords, page: @page } %>

  <ol class="list-group">
    <!-- ... -->
  </ol>
  <%= render partial: "pager", locals: { keywords: @keywords, page: @page } %>
</section>
```



如果我们启动服务器并进行搜索，现在只会看到十条结果，我们的分页控制器可以让我们逐页浏览。

###### 客户搜索

bob123@somewhere.net | 查找客户

##### 结果

← 上一页 | 下一页 →

---
Robert Jones bobby_brook.waters | 加入于 2015-12-02
bob123@somewhere.net
---
Bob Aufderhar jackson4 | 加入于 2015-12-02
shyanne4@towne.org
---
Celestine Bob breanne0 | 加入于 2015-12-02
allan_barton0@leuschke.org
---
Ethelyn Bob ocie_orn1 | 加入于 2015-12-02
desmond_cormier1@friesen.biz
---
Scottie Bob lavern2 | 加入于 2015-12-02
hal2@hintz.biz
---
Cathy Bob julia3 | 加入于 2015-12-02
maude3@blickabbott.info
---
Erika Bobby cristel_ritchie5 | 加入于 2015-12-02
guido.huels5@pfannerstill.org
---
Bob Borer willis2 | 加入于 2015-12-02
flo_wiegand2@bogisichferry.biz
---
Bob Hermiston zora.turcotte1 | 加入于 2015-12-02
carley.bode1@rath.name
---
Bob Kunze lorena3 | 加入于 2015-12-02
wilhelm.prosacco3@nader.name
---

← 上一页 | 下一页 →

得益于我们的索引、Postgres 强大的 `order by` 实现以及 Bootstrap 预制的组件，我们只用了寥寥数行代码就添加了高性能的分页功能。

#### 下一站：Angular！

在下一章中，我们将为工具箱添加第三个工具——AngularJS。AngularJS 是一个功能齐全的 JavaScript 模型-视图-控制器 (MVC) 框架。与 jQuery 等库不同，Angular 为设计交互式用户界面提供了更高层次的抽象。

尽管 Angular 对于 Shine 当前拥有的功能来说可能显得有些笨重，但事实并非如此。Angular 可以轻量级地应用，逐屏添加，使交互行为比使用 jQuery 容易得多。Angular 还能随着视图复杂性的增加而扩展——在 jQuery 代码开始变得混乱的地方，Angular 能保持事物的简洁。

让 Angular 与 Rails 协同工作需要比简单安装一个 gem 更多的设置，因此在下一章中，我们将设置 Angular 并通过实现“类型提前”搜索来学习它的工作原理。我们将不再要求用户输入搜索词并点击搜索按钮，而是在他们输入时实时获取结果。由于我们的搜索现在非常快——这要归功于 Postgres 特定的索引——用户界面将感觉非常灵敏，而驱动它的代码将是干净、清晰且易于维护的。

![](img/b4e857d1863b7452330f13fed81e7cd5_85_0.png)

## 第5章

### 使用 AngularJS 构建动态 UI

我们已经了解了 Postgres 和 Bootstrap 的一些能力，但我们的用户界面仍然相当静态。现在是时候了解 AngularJS 的核心内容以及它如何改善用户体验了。

我们将重新设计搜索功能，使系统在用户输入时进行搜索，在用户输入用户名时动态更改结果。例如，如果用户想找到一个名叫 Bobby Smith 的客户，仅搜索 Bob 可能会返回比需要更多的结果。用户将不得不使用更精确的查询再次搜索。如果在输入时就能看到结果，用户只需输入 Bobby，就有可能立即找到所需的记录，而无需等待浏览器重新渲染视图。第 62 页的截图展示了实际效果。

Angular 使实现此功能变得容易，尽管我们需要完成相当多的一次性设置。这就是本章的内容。我们将探索如何在 Rails 应用程序中安装和设置 Angular。然后，我们将通过监听正确的 DOM 事件并使用 Angular 的 Ajax 功能，在用户输入时执行异步搜索。

首先，我们将在应用程序中设置 Angular，并通过一个简单的 Angular 应用验证设置。然后，我们将使用 Angular 为现有的搜索功能提供支持，保持输入搜索词并点击按钮的现有用户体验。最后，我们将移除该按钮，并使搜索在用户输入时发生。

![](img/b4e857d1863b7452330f13fed81e7cd5_86_0.png)

![](img/b4e857d1863b7452330f13fed81e7cd5_86_1.png)

> **“App” 与 “Application”**
> 需要记住的一点是，Angular *app* 是前端代码和模板，而 Rails *application* 指的是我们整个 Rails 代码库，在本例中即 Shine。换句话说，我们的 Rails 应用程序可以（并且将会）驱动多个 Angular 应用。我们将在本书中始终遵循这一约定。

#### 配置 Rails 和 Angular

要开始在 Rails 中使用 Angular，我们主要只需要使用 Bower 安装 Angular，并安排 Angular 的代码通过资产管道提供。首先，我们将 Angular 添加到 Bowerfile。

```
typeahead/install-angular/shine/Bowerfile
asset 'bootstrap-sass-official'
# START_HIGHLIGHT
# END_HIGHLIGHT
asset 'angular', '~> 1.5'
resolution 'angular', '1.5'
```

注意 `resolution` 关键字的使用。Bower 在处理依赖方面不如 Bundler 智能，当它不能 100% 确定应该获取哪个版本时，它会交互式地询问你。这有点不便，因此你可以为特定的资源指定一个要使用的特定版本。在这种情况下，它*确实*看起来有些混乱，因为我们实际上只有 Bootstrap 和 Angular，但当我们在后面添加更多 Angular 模块时，这将确保我们的资源版本是可预测的。

接下来，我们将使用 bower-rails 提供的 rake 任务进行安装。

```
$ bundle exec rake bower:install
bower.js files generated
/usr/local/share/npm/bin/bower install -p

bower angular#1.4.3  not-cached git://github.com/angular/...
bower angular#1.4.3      resolve git://github.com/angular/...
bower angular#1.4.3     download https://github.com/angul...
bower angular#1.4.3      extract archive.tar.gz
bower angular#1.4.3     resolved git://github.com/angular/...
bower angular#1.4.3      install angular#1.4.3
```

Angular 安装后，我们需要通过将其添加到 `app/assets/javascripts/application.js` 来将其引入资产管道。该文件是我们应用程序中所有 JavaScript 的清单，就像 `app/assets/stylesheets/application.css`（我们在[第1章，使用 Bootstrap 和 Devise 创建美观的登录界面，第1页](Chapter 1, Create a Great-Looking Login with Bootstrap and Devise, on page 1)中修改它以引入 Bootstrap）是 CSS 的清单一样。

```
typeahead/install-angular/shine/app/assets/javascripts/application.js
//= require jquery
//= require jquery_ujs
//= require angular
//= require_tree .
```

如前所述，我们希望在深入学习 Angular 之前验证此配置是否正常工作。我发现学习新技术时，最好采取非常小的步骤来确保设置和配置正常工作，这样如果出现问题，我可以很容易地缩小问题范围。在这种情况下，我们将创建世界上最简单的 Angular 应用程序。它将需要一个四行的控制器、一个简单的 HTML 模板和恰好一行 JavaScript。但它将完成任务——验证 Angular 在我们的应用程序中正常工作。

首先是 `angular_test`，一个基本的控制器和视图。我们将路由添加到 `config/routes.rb`：

```
typeahead/install-angular/shine/config/routes.rb
get "angular_test", to: "angular_test#index"
```

然后我们创建 `AngularTestController` 来提供 index 动作。

```
typeahead/install-angular/shine/app/controllers/angular_test_controller.rb
class AngularTestController < ApplicationController
  def index
  end
end
```

接下来，我们编写带有某些自定义 HTML 属性的 ERB 模板以*激活* Angular。这些属性将我们的标题文本值绑定到输入字段内的值。由于这种绑定，当我们更改输入字段中的文本时，Angular 将更新标题的值。现在不要过多担心这*如何*工作——我们只是在测试我们的配置。

我们的模板位于 `app/views/angular_test/index.html.erb`，如下所示：

```
typeahead/install-angular/shine/app/views/angular_test/index.html.erb
<article ng-app="angular_test">
  <header>
    <h1 ng-if="name">Hello, {{name}}</h1>
  </header>
  <section>
    <form class="form-inline">
      <div class="form-group">
        <label for="name">Name</label>
        <input class="form-control"
               name="name"
               type="text"
               placeholder="Enter your name"
               autofocus
               ng-model="name">
      </div>
    </form>
  </section>
</article>
```

我们稍后会详细解释，但 `ng-app` 属性的存在将使此标记*Angular 化*。我们赋予该属性的应用名称 `angular_test` 必须在某处定义。我们将创建文件 `app/assets/javascripts/angular_test_app.js` 来定义它（记住 Rails 的默认配置会加载 `app/assets/javascripts` 中的所有文件，因此无需将此文件添加到 `application.js`）。Angular 提供了 `module` 函数，允许我们声明我们的应用。

```
typeahead/install-angular/shine/app/assets/javascripts/angular_test_app.js
angular.module('angular_test', []);
```

使用 `rails server` 启动 Shine 并浏览到 `http://localhost:3000/angular_test`：

![](img/b4e857d1863b7452330f13fed81e7cd5_88_0.png)

如果我们（比如说）在文本框中输入 Bob，标题应该会出现并实时更新。

![](img/b4e857d1863b7452330f13fed81e7cd5_88_1.png)



这验证了Angular已安装并能与我们的Rails应用程序协同工作。我们创建的这个小型应用也让我们得以一窥自动补全功能的大致工作原理。你会注意到，我们并没有编写任何真正的代码来实现这一功能——Angular自动检测我们的按键并更新UI。在实现自动补全功能时，我们会看到它是如何工作的，但现在，让我们先用Angular重新实现现有的搜索功能。

#### 将我们的搜索功能移植到Angular

尽管Angular在动态用户界面方面表现最佳，但引入新技术时，往往更容易从解决现有问题入手。这样，你就不必同时费力理解新功能和新技术。为此，我们将使用Angular重写Shine中现有的搜索功能。和以前一样，用户仍将输入关键词并点击提交按钮执行搜索。不同的是，搜索将由Angular驱动，而非通过浏览器提交表单。

我们将编写JavaScript代码，获取用户输入的搜索词，向服务器提交Ajax请求，接收JSON响应，并用搜索结果更新DOM，所有这些操作都无需重新加载页面。

这在概念上感觉相当直接。再次说明，这并非展示Angular强大功能的最佳示例，但它足够简单，能让我们初步体验Angular的一些概念。我们需要这个基础来理解后续更强大的功能。因此，尽管这个示例看起来很简单，我们将循序渐进地进行。

首先，我们将通过移除所有Rails辅助方法并添加一些Angular特定的属性（类似于我们在上一节验证配置时使用的属性）来*Angular化*我们的视图。接下来，我们将编写一些JavaScript，展示如何响应点击事件。然后，我们将更新该JavaScript，以便在用户执行搜索时向视图中填充预设数据——这将演示我们如何操作DOM。最后，我们将修改代码，通过发出Ajax调用从服务器获取真实结果。

##### Angular化我们的视图

在验证Angular已正确安装和配置时，我们向HTML中添加了ng-app属性。在Angular术语中，ng-app被称为*指令*。尽管它是DOM元素上的一个属性，但使用*指令*一词可以让我们区分控制Angular应用的特殊属性和作为HTML一部分的普通属性。

###### 带有ng-属性的HTML将无法通过验证

> 技术上，包含Angular ng-属性的HTML文档将无法通过验证，因为它们不被HTML规范识别。你可以通过在前面加上data-来规避此问题，例如<article data-ng-app='angular_test'>。

实际上，这并不重要，因为浏览器可以很好地处理这些无效元素。仅使用ng-也能使你的标记更紧凑、更易读且更易编写。但如果你有强烈的需求或愿望让HTML通过验证，你需要使用data-版本。

此指令的存在告诉Angular开始管理包含ng-app指令的所有子元素的标记。*管理*意味着两件事。首先，Angular创建一个根作用域来保存我们编写的任何数据和代码。其次，它编译包含ng-app指令的元素内的DOM（这类似于Rails处理我们的ERB模板的方式）。

为了使我们现有的搜索表单准备好与Angular一起使用，我们首先需要将其包装在一个我们可以放置ng-app的元素中。与我们的测试应用情况不同，*此*应用将需要一些实质性代码。Angular期望这些代码放在一个*控制器*中，这类似于Rails控制器。

与Rails可以从路由派生控制器名称不同，Angular要求你显式命名要使用的控制器。这可以通过使用ng-controller指令来完成。此指令也将放在我们用于包装标记的元素上。

我们将使用article元素来包装app/views/customers/index.html.erb中的标记，并保存ng-app和ng-controller指令。

```
<article ng-app="customers" ng-controller="CustomerSearchController">
    <!-- 现有标记的其余部分 -->
</article>
```

在了解如何定义CustomerSearchController之前，让我们先完善搜索表单的其余部分。之前，我们使用了各种Rails表单辅助方法。这些方法在我们的Angular模板中将不起作用，因此我们需要将表单转换回HTML。其中有一些新的Angular指令，我稍后会解释，但让我们先看看代码。

```
typeahead/port-search-front-end/shine/app/views/customers/index.html.erb
<section class="search-form">
  <form>
    <div class="input-group input-group-lg">
      <label for="keywords" class="sr-only">关键词</label>
      <input type="text"
             name="keywords"
             class="form-control input-lg"
             placeholder="名、姓或电子邮件地址"
             ng-model="keywords">
      <span class="input-group-btn">
        <button class="btn btn-primary btn-lg"
                ng-click="search(keywords)">
          查找客户
        </button>
      </span>
    </div>
  </form>
</section>
```

你会注意到我们在输入字段上使用了ng-model。我们在之前的简单测试应用中见过这个指令。该指令告诉Angular将我们提供的符号（在这种情况下是keywords）*绑定*到表单字段的值。这个变量存在于我们之前提到的Angular创建的作用域中（我们稍后会看到它表现为一个对象）。

我们使用的另一个指令是我们之前没见过的：ng-click。与ng-model类似，它将DOM元素绑定到代码中的一个对象。然而，在这种情况下，它绑定的是一个函数，而不是一个变量。像这样使用ng-click告诉Angular，当用户点击按钮时，调用在为我们设置的作用域中定义的名为search的函数，并将keywords的当前值传递给它。

现在我们的视图已经为Angular应用准备就绪，我们需要定义CustomerSearchController，其中将包含search的实现。

##### 创建我们的第一个Angular控制器

为了尽可能简单，我们将只编写足以看到运行效果的代码。我们的目标是实现search函数，使其将用户的搜索词记录在一个变量中，我们将在视图中暴露该变量。这样，我们就可以了解如何设置控制器并使其工作，而无需过多担心搜索功能本身的细节。

首先，我们需要使用angular.module定义我们的Angular应用，就像我们之前创建测试应用时所做的那样。我们需要使用与我们在视图中给ng-app的相同字符串（customers），并将代码放在app/assets/javascripts/customers_app.js中（有关我们为何不使用CoffeeScript的简要解释，请参见以下边栏）。我们的新文件将被资产管道自动获取，因为它位于app/assets/javascripts中。

```
var app = angular.module('customers',[]);
```

接下来我们将定义控制器。由于JavaScript没有真正的类概念，Angular将所有事物建模为函数。因此，我们的控制器将是一个函数。Angular在引导Angular应用时会调用此函数一次。Angular会将我们一直提到的作用域作为参数传递给我们的控制器函数。

那个作用域是一个Scope¹，我们将参数命名为$scope。Angular提供的对象通常以$为前缀。然后我们可以在这个对象上设置属性（数据和函数），这些属性将对视图可用。

###### 为什么我们不使用CoffeeScript？

> CoffeeScript^a 是Rails中编写前端代码的默认设置。如果你不熟悉它，CoffeeScript是一种可以翻译成JavaScript的语言。理论上，CoffeeScript更易于阅读和编写，使用它可以帮助我们避免开发者使用JavaScript时常见的错误。
>
> CoffeeScript是一门不错的语言，你绝对可以用它编写Angular应用。我们在本书中不使用它有几个原因。首先，当你在网上搜索Angular帮助时，几乎总是会看到用JavaScript编写的代码。通过用JavaScript学习Angular，对你入门来说会更容易。
>
> 其次，JavaScript在印刷品上更易读。CoffeeScript严重依赖空格来构建结构和含义，这使得在印刷品狭窄的页边距下格式化CoffeeScript代码变得困难。而JavaScript，连同其所有的逗号、括号和花括号，我们更容易将代码格式化以用于印刷品。

________________________
a. http://coffeescript.org/

目前，我们希望将search属性赋值给我们的search函数。在search函数内部，我们将searchedFor属性赋值给*传递给*search函数的keywords。

```
var CustomerSearchController = function($scope) {
    $scope.search = function(searchTerm) {
        $scope.searchedFor = searchTerm;
    }
}
```

1. [https://docs.angularjs.org/api/ng/type/$rootScope.Scope](https://docs.angularjs.org/api/ng/type/$rootScope.Scope)



在我们的视图中，我们写了`ng-click="search(keywords)"`。当用户点击该元素时，Angular会在`$scope`中查找名为`search`的函数，这个函数正是我们刚刚定义的。

然而，工作还没有完全完成。虽然我们声明了一个名为`CustomerSearchController`的函数，但这还不足以让Angular知道当我们写`ng-controller="CustomerSearchController"`时所指的就是这个函数。Angular的设计并非去查找特定名称的变量，而是查看一个内部注册表。

因此，我们需要将我们的控制器注册到Angular，以便它能找到它。从`module`（代表我们的应用，并被赋值给变量`app`）返回的对象是一个`angular.Module`<sup>2</sup>，它有一个名为`controller`的函数，该函数将注册我们的控制器函数。

在查看实际调用之前，我想先展示一个`controller`的简化用法，以说明其概念，但这在生产环境中实际上无法工作。

```
// 此代码在概念上是正确的，但在生产环境中无法工作
app.controller("CustomerSearchController", CustomerSearchController);
```

我们可以看到`controller`的作用：它将我们的`CustomerSearchController`函数注册到字符串`CustomerSearchController`下。这两个值不必相同——我们本可以将我们的控制器命名为`CustomerSearchCtrl`。Angular并不关心名称是否匹配，只关心它们是否被正确注册。但为什么这在生产环境中无法工作？

Angular非常灵活。因此，对于控制器函数应接受什么参数，并没有正式的约定。我们编写控制器时，期望传入我们需要暴露给视图的值和函数的作用域。就像Angular中的所有东西一样，`$scope`在内部被注册并映射到字符串`$scope`。而且，在我们的开发环境中，Angular实际上会检查我们函数参数的*名称*，并使用它们来定位注册的对象。

这可能看起来有点奇怪，所以我再详细说明一下。Angular会看到我们在控制器函数中声明的参数名是`$scope`。然后它会在其内部注册表中查找映射到字符串`$scope`的对象。由于Angular自身在该名称下注册了一个`Scope`，它会找到它并将其传递给我们的控制器函数。

<sup>2.</sup> [https://docs.angularjs.org/api/ng/type/angular.Module](https://docs.angularjs.org/api/ng/type/angular.Module)

你会注意到我说了“在我们的开发环境中”。在生产环境中，Rails资源管道会*压缩*³ JavaScript代码。如果你曾经看过压缩后的JavaScript，它几乎不可读。除了其他操作，压缩会将变量名改为更短的名称，这一切都是为了在用户通过浏览器下载JavaScript时节省空间和带宽。我们的`$scope`参数在压缩过程中可能被重命名为*a*。

当Angular在压缩后检查我们控制器函数的参数时，参数的名称将会不同。如果`$scope`变成了`a`，Angular会在其注册表中查找字符串`a`，但什么也找不到，并生成一个错误。

我们需要告诉Angular我们希望传递给函数的对象是什么，方法是将这些信息放在不会被压缩掉的地方。为此，我们可以使用一个数组作为`controller`的第二个参数。之前，我们只是简单地传入了我们的控制器函数。现在，我们将传入一个数组，该数组包含我们希望传递给控制器函数的所有对象的名称列表，而我们的控制器函数则是该数组的最后一个元素。

```
app.controller("CustomerSearchController",
           [ "$scope", CustomerSearchController ]
);
```

现在，当这段代码被压缩时，数组中的字符串`"$scope"`不会被改变，因为压缩不会更改字符串字面量。Angular将会看到，无论我们控制器函数的参数*实际*名称是什么，我们都希望它传递映射到字符串`"$scope"`的内部注册表对象。

就像我说的，这有点奇怪。其原因部分在于JavaScript整体上缺乏高级语言特性，部分由于压缩问题，还有一部分是Angular为了尽可能灵活而做出的设计决策。我只能说你会习惯的。事实上，你会发现像这样声明控制器更容易：

```
typeahead/port-search-front-end/shine/app/assets/javascripts/customers_app.js
app.controller("CustomerSearchController", [
    "$scope",
    function($scope) {
      $scope.search = function(searchTerm) {
        $scope.searchedFor = searchTerm;
      }
    }
]);
```

³. [http://en.wikipedia.org/wiki/Minification_%28programming%29](http://en.wikipedia.org/wiki/Minification_%28programming%29)

`"$scope"`与函数定义中`scope`的对齐将突显这种设置代码的方式虽然奇特但必要。

既然我们已经定义了控制器，让我们在视图中添加一些代码，以便可以看到`searchTerm`的值。在闭合的`form`标签之后，我们将添加一个`h1`，如果`searchedFor`有值，则显示它的值。

```
typeahead/port-search-front-end/shine/app/views/customers/index.html.erb
</form>
<h1 class="searchedFor" ng-if="searchedFor">
  <small>Searched for:</small> {{searchedFor}}
</h1>
```

我们在测试应用中已经见过花括号语法。这是Angular的模板系统，它会将`searchedFor`的值代入视图，并在值发生变化时更新它。它期望在`$scope.searchedFor`中找到当前值，你可能会想起，这是我们在控制器中的`search`函数内部设置值的地方。

`ng-if`指令的工作方式正如你所想：它只在其被应用的元素（即`h1`）及其所有子元素*仅当*`searchedFor`有值时才进行渲染。

这个模板类似于以下ERB代码：

```
<% if searchedFor.present? %>
  <h1>
    <small>Searched for:</small> <%= searchedFor %>
  </h1>
<% end %>
```

启动你的服务器，导航到 http://localhost:3000/customers，输入一个搜索词，然后点击“查找客户”。你应该会看到带有你的搜索词的`h1`出现。

这证明了我们可以使用Angular指令从表单元素访问数据，并使用这些数据执行我们编写的代码。现在，我们需要在视图中渲染一个结果列表。我们将通过修改`search`方法，返回一组预设的结果来实现，这些结果看起来就像我们期望从服务器获得的结果。这将让你在不涉及Ajax请求和服务器JSON响应的情况下，学到更多东西。

##### 渲染预设的搜索结果

既然我们的搜索表单已经就位，让我们修改`search`方法，用一些预设的结果填充结果部分。这将完成两件事：它将让我们了解如何用Angular渲染集合，同时也会激励我们弄清楚在最终实现搜索本身时，我们需要从服务器获取什么样的数据。

首先，让我们修改`search`方法，将一个结果列表赋值给`$scope`中一个名为`customers`的新对象。我们将使用与我们的Active Record对象字段相对应的键——这将使后端实现变得轻而易举。

```
typeahead/canned-results/shine/app/assets/javascripts/customers_app.js
$scope.customers = [];
$scope.search = function(searchTerm) {
  $scope.customers = [
    {
      "first_name":"Schuyler",
      "last_name":"Cremin",
      "email":"giles0@macgyver.net",
      "username":"jillian0",
      "created_at":"2015-03-04",
    },
    {
      "first_name":"Derick",
      "last_name":"Ebert",
      "email":"lupe1@rennerfisher.org",
      "username":"ubaldo_kaulke1",
      "created_at":"2015-03-04",
    },
    {
      "first_name":"Derick",
      "last_name":"Johnsons",
      "email":"dj@somewhere.org",
      "username":"djj",
      "created_at":"2015-03-04",
    }
  ]
}
```

你会注意到在代码段的第一行，我们明确地将`$scope.customers`初始化为一个空数组。虽然这并非绝对必要，但这是个好习惯...



##### 通过 Ajax 请求完善功能

我们当前的 Rails 控制器仅处理基于常规浏览器的请求。为了通过 Ajax 请求提供结果，我们需要使用一种对 JavaScript 更友好的格式。JSON 是最适合的选择，因此我们将修改控制器以在请求时提供 JSON。

我们需要使用 Rails 的 `respond_to` 方法来表明我们处理 JSON，然后使用 `json` 方法来指定要返回的 JSON。

```ruby
# typeahead/angularized-search/shine/app/controllers/customers_controller.rb
class CustomersController < ApplicationController
  def index
    # 现有的 index 方法
    respond_to do |format|
      format.html {}
      format.json { render json: @customers }
    end
  end
end
```

Rails 会负责将我们的 Customer 实例转换为 JSON，⁴ 这将使用我们为预设结果所采用的格式，这意味着一旦我们开始使用这个现在已 JSON 化的端点，我们就无需更改模板。

要将此数据引入我们的视图，我们需要修改搜索以使用此端点。Angular 提供了一个名为 `$http`⁵ 的服务，我们可以用它来发出 Ajax 请求。就像 `$scope` 以 `$scope` 名称注册一样，Angular 也以 `$http` 名称注册 `$http`。这意味着，如果我们想访问它，只需在我们的构造函数初始化数组中添加字符串 `"$http"`，并在初始化函数中添加第二个参数。

```javascript
# typeahead/angularized-search/shine/app/assets/javascripts/customers_app.js
app.controller("CustomerSearchController", [
    "$scope" , "$http",
    function($scope , $http) {
```

要使用 `$http` 发出 Ajax 请求，我们将使用它提供的 `get` 函数。

`get` 函数接受一个 URL 和一些选项（我们在其中指定请求参数），并返回一个 promise 对象（我们将在[第 174 页的 Promise 部分](#)中进一步讨论）。这个对象公开了 `then` 函数，该函数接受两个参数，两者都是函数。这些函数允许我们分别指定在 Ajax 请求成功或失败时要执行的操作。它们会在 Ajax 请求完成时被调用。这可能会有点令人困惑，但几乎所有 JavaScript 代码都是这样工作的——异步执行。让我们看看代码。

```javascript
# typeahead/angularized-search/shine/app/assets/javascripts/customers_app.js
$scope.search = function(searchTerm) {
  $http.get("/customers.json",
            { "params": { "keywords": searchTerm } }
  ).then(function(response) {
      $scope.customers = response.data;
  },function(response) {
      alert("出现了一个问题: " + response.status);
  });
  }
}
```

这将向服务器发出 Ajax 请求，当我们收到成功响应时，会调用传递给 `then` 的第一个函数。如果响应不成功（HTTP 错误代码为 400 或更大），则调用我们传递给 `then` 的第二个函数。

这两个函数都接受一个名为 `response` 的参数。它上面有四个属性，但我们只关心其中一个：`data`。这将是一个表示服务器返回的已解析 JSON 的对象。由于它与我们为预设数据使用的格式完全相同，我们可以直接将其赋值给 `$scope.customers`。

作为第二个参数传递的函数——用于处理错误——工作方式类似。使用 `alert` 处理来自服务器的错误并不是很好的用户体验，我们稍后会改进这一点。但现在这已经足够了，尤其是因为我们并不期望服务器返回任何错误。

如果我们启动服务器并导航到 `http://localhost:3000/customers`，我们现在就可以像以前一样执行搜索了，不过现在完全由 Angular 驱动！

你会注意到的一件事是，`created_at` 是一个时间戳，而不是一个日期，因此它的渲染效果并不完全如我们所愿。在我们的 ERB 模板中，我们使用 `|` 辅助方法将其转换为日期。Angular 有一种不同的处理方式。

在 Angular 中，过滤器的工作方式更像 Unix 管道，而不是方法调用。在这种情况下，Angular 提供了一个名为 `date` 的过滤器，它可以在模板中的花括号内使用，如下所示：

```html
# typeahead/angularized-search/shine/app/views/customers/index.html.erb
<li class="list-group-item clearfix"
    ng-repeat="customer in customers">
  <h3 class="pull-right">
    <small class="text-uppercase">加入时间</small>
    {{ customer.created_at | date }}
  </h3>
  <h2 class="h3">
    {{ customer.first_name }} {{ customer.last_name }}
    <small>{{ customer.username }}</small>
  </h2>
  <h4>{{ customer.email }}</h4>
</li>
```

`date`⁶ 过滤器可以接受许多选项来自定义时间戳的渲染方式，但就我们的目的而言，默认行为就可以满足需求。Angular 包含其他过滤器，⁷ 并且编写自己的过滤器也很简单（正如你稍后将看到的）。

有了这个，我们的搜索看起来就和以前一模一样了。

不过，我们仍然需要处理分页。

#### 重新实现分页

在我们搜索的原始版本中，控制器向视图公开了 `@page`，因此视图知道当前正在查看哪一页。这允许我们在链接中传回 `@page + 1` 或 `@page - 1` 作为页面参数。我们的 Angular 化版本使用的是 Ajax，因此我们需要在这些请求中发送正确的页码。

为此，我们需要跟踪当前所在页面，并在调用 `$http.get` 时使用它。我们还需要重新实现分页按钮。首先，让我们修改控制器和 Ajax 请求。

```javascript
# typeahead/angularized-pagination/shine/app/assets/javascripts/customers_app.js
function($scope , $http) {

  var page = 0;

  $scope.customers = [];
  $scope.search = function(searchTerm) {
    $http.get("/customers.json",
        { "params": { "keywords": searchTerm, "page": page } }
      ).success(
```

请注意，`page` 不是 `$scope` 的一部分——它对于我们的控制器函数是局部变量。由于视图不访问此值，因此无需将其公开。JavaScript 的作用域规则意味着 `$scope.search` 可以访问它，但视图不能。

接下来，我们将修改分页部分，使用 `ng-click` 代替 Rails 链接辅助方法。我们将假设控制器上存在名为 `nextPage` 和 `previousPage` 的两个函数。我们稍后会看到它们的实现。

```html
# typeahead/angularized-pagination/shine/app/views/customers/_pager.html.erb
<nav>
  <ul class="pager">
    <li class="previous">
      <a href="" ng-click="previousPage()">&larr; 上一页</a>
    </li>
    <li class="next">
      <a href="" ng-click="nextPage()">下一页 &rarr;</a>
    </li>
  </ul>
</nav>
```

注意我们的模板变得多么简单。我们不再需要那些必须记住会更改服务器上当前结果页的链接，而是有了更短、更可读的标记。即使你完全不懂 Angular，你也能立即明白这段代码的意图。

要实现 `previousPage`，我们需要从视图中获取关键词的值。因为我们在 input 元素上使用了 `ng-model`，所以 `$scope.keywords` 将始终包含字段中的关键词值（这意味着我们实际上不需要将其发送给 `search`，但这将使稍后测试此方法更容易）。所以，我们只需要递减 `page`（假设它不为零）并调用 `search`。

```javascript
# typeahead/angularized-pagination/shine/app/assets/javascripts/customers_app.js
$scope.previousPage = function() {
  if (page > 0) {
    page = page - 1;
    $scope.search($scope.keywords);
  }
}
```

---
⁴. http://guides.rubyonrails.org/v3.2.9/action_controller_overview.html#rendering-xml-and-json-data  
⁵. https://docs.angularjs.org/api/ng/service/$http  
⁶. https://docs.angularjs.org/api/ng/filter/date  
⁷. https://docs.angularjs.org/api/ng/filter



`nextPage`函数看起来非常相似。

```javascript
// typeahead/angularized-pagination/shine/app/assets/javascripts/customers_app.js
$scope.nextPage = function() {
    page = page + 1;
    $scope.search($scope.keywords);
}
```

现在，当我们启动服务器并进行搜索时，可以点击“下一页”，下一页的搜索结果就会被获取并显示在视图中。

![带分页的搜索结果](img/b4e857d1863b7452330f13fed81e7cd5_103_0.png)

将搜索转换为使用Angular只是我们让搜索功能更好地服务于用户这一目标的一个步骤。通过在转换到Angular的同时保持功能不变，我们得以专注于该功能的基于Angular的方面。现在，我们已经完成了这一步，可以改变搜索方式，使其在输入时即进行搜索。

#### 将搜索改为使用类型提示

考虑到我们到目前为止所做的一切，将搜索从必须点击按钮搜索改为在输入时进行搜索，实际上会相当直接。因为Angular使我们能够分离关注点，我们已经将所有需要的代码准备就绪。我们只需以不同的方式将其连接到用户界面。

首先，让我们修改搜索功能，使其仅在用户输入三个或更多字符时才访问服务器。用户不太可能根据一两个字符来理解搜索结果，因此我们可以省去几次服务器请求。

```javascript
// typeahead/actual-typeahead/shine/app/assets/javascripts/customers_app.js
$scope.search = function(searchTerm) {
    if (searchTerm.length < 3) {
        return;
    }
    // ... 函数的其余部分
```

我们需要安排在用户输入时调用搜索功能，*而不是*在用户点击“查找客户”按钮时调用。正如我们使用`ng-click`将按钮的点击事件绑定到搜索函数一样，我们可以在输入字段上使用`ng-change`，在文本字段内容变化时调用搜索。

让我们去掉搜索按钮。这使我们的表单更简洁，因为不再需要将文本字段和提交按钮放入Bootstrap的`input-group`中。

```html
<!-- typeahead/actual-typeahead/shine/app/views/customers/index.html.erb -->
<section class="search-form">
  <form>
    <label for="search.keywords" class="sr-only">关键词</label>
    <input type="text"
           name="keywords"
           class="form-control input-lg"
           placeholder="名字、姓氏或电子邮件地址"
           ng-change="search(keywords)"
           ng-model="keywords">
  </form>
</section>
```

你会注意到我们已经高亮了input标签，你可以看到我们使用了`ng-change`来安排当输入内容变化时，用`keywords`调用`search`。

启动服务器并开始输入。在我的测试数据中，有三个用户的姓氏以`bob`开头，其中一个姓氏是`Bobby`。只输入`bob`，我看到了所有三个结果。

![搜索 'bob' 的结果](img/b4e857d1863b7452330f13fed81e7cd5_104_0.png)

如果我继续输入`bobby`，结果会自动减少到只匹配的结果。

![搜索 'bobby' 的结果](img/b4e857d1863b7452330f13fed81e7cd5_105_0.png)

类型提示功能实现了！整个功能只需要很少的代码（一旦我们安装和配置了Angular——这是一次性的成本），而且我们没有使用专门的库来实现类型提示，而是建立了一个可以实现我们可能需要的任何用户界面的框架。由于Angular的工作方式，我们不必费力地将JavaScript附加到DOM元素或与后端交互。由于Rails的工作方式，我们的后端与原始后端几乎相同。

换句话说，通过使用Rails提供的功能，以及Angular提供的功能，我们能够快速创建一个相当复杂的功能，而不需要大量代码。并且它很快，这要归功于Postgres复杂的索引和排序功能。

#### 下一步：测试

在浏览器中使代码运行是一回事，但要对代码有足够的信心，能够将其交付给用户则是另一回事。要获得这种信心，你需要自动化测试。到目前为止，我们完全避免编写测试，因为这会使学习Angular、Bootstrap和Postgres的任务复杂化。

现在我们对这些新技术有了一定的信心，可以转向关注测试了。在下一章中，我们将基于Rails提供的测试工具，学习如何测试数据库约束、为我们的Angular代码编写单元测试，以及编写在真实浏览器中执行Angular应用程序的验收测试。

![测试概念插图](img/b4e857d1863b7452330f13fed81e7cd5_106_0.png)

## 第六章：测试这个新奇的代码

要对新的库和技术充满信心，我们需要做的不仅仅是编写可工作的代码——我们必须能够测试它。Rails有着支持和鼓励测试的悠久历史，为测试应用程序的每个部分提供了许多有用的功能。我们希望测试Angular和数据库约束的体验与测试Rails模型和控制器的体验相同。我们也希望在浏览器中进行端到端测试时能有无缝的体验。

Rails没有内置对JavaScript测试的支持，也没有提供直接测试数据库约束的方法。而且，没有“Rails方式”来在浏览器中运行端到端测试。但是Rails具有足够的可配置性，允许我们自己设置。这就是我们将在这里关注的内容。

你将学习如何为我们在[第25页，揭露Devise和Rails留下的漏洞](https://example.com)中创建的数据库约束编写清晰明了的测试。然后，你将学习如何创建在真实浏览器中运行的验收测试，使用Capybara、PhantomJS和Poltergeist，以与用户浏览器相同的方式执行我们的客户端代码。

最后，我将向你展示如何使用基于JavaScript的测试库Jasmine，为我们在[第61页，第五章，使用AngularJS构建动态UI](https://example.com)中编写的Angular代码编写单元测试。这将使我们能够为Angular应用程序的各个部分编写小而专注的测试，而不必完全依赖于基于浏览器的验收测试。

对于我们将用Ruby编写的测试，我们将使用RSpec而不是Test::Unit，这需要对我们的Rails应用程序进行一些额外的设置。因此，在进入实际测试之前，让我们先设置好，并理解*为什么*我们想要使用RSpec。

### 为测试安装RSpec

Rails默认自带Test::Unit作为测试框架。Test::Unit是一个不错的选择，很好地展示了Rails中的测试概念。尽管如此，RSpec在Ruby开发者中非常受欢迎。Hampton Catlin¹进行的一项年度调查显示，在受访的开发者中，69.4%的人更喜欢使用RSpec进行测试。

虽然这是熟悉RSpec的一个好理由，但不是我们在这里使用它的主要原因。当我们在[第103页，为Angular组件编写单元测试](http://example.com)时，我们将使用Jasmine来测试我们的JavaScript，而Jasmine和RSpec共享相似的语法。这是一个RSpec测试示例：

```ruby
describe "a simple test" do
  it "should test something" do
    expect(number).to eq(10)
  end
end
```

以下是同样的测试在Jasmine中：

```javascript
describe("a simple test", function() {
  it("should test something", function() {
    expect(number).toEq(10);
  });
});
```

如你所见，两个测试具有相似的形状和结构。这意味着当你在Ruby和JavaScript测试之间切换时，心理负担会更小，因为你会看到相同的测试结构和组织的整体方式。因此，虽然RSpec有许多优点，但我们在这里使用它的原因是为了在测试应用程序的整个技术栈时减少摩擦。

话虽如此，设置它很容易。首先，在Gemfile中添加`rspec-rails`。这个gem包含了RSpec与Rails的紧密集成，并将引入基础的RSpec gem作为依赖项。

```ruby
group :development, :test do
  gem "rspec-rails", '~> 3.0'
end
```

现在，我们运行`bundle install`。

```bash
$ bundle install
```

RSpec 附带了一个生成器，它会添加必要的配置以使 RSpec 正常工作。

```
$ bundle exec rails g rspec:install
create  .rspec
exist  spec
create  spec/spec_helper.rb
create  spec/rails_helper.rb
```

RSpec 的大部分配置位于 `spec/spec_helper.rb`。它包含一组默认设置（已注释掉），并建议你取消注释。我们将取消注释其中大部分以使用它们，同时也会添加一些非默认的配置选项。以下是该文件在添加了我们的内容后应有的样子，其中新增部分已高亮显示。

```
testing/install-rspec-from-blank/shine/spec/spec_helper.rb
RSpec.configure do |config|
  config.expect_with :rspec do |expectations|
    expectations.include_chain_clauses_in_custom_matcher_descriptions = true
    expectations.syntax = [:expect]
  end

  config.mock_with :rspec do |mocks|
    mocks.verify_partial_doubles = true
    mocks.verify_doubled_constant_names = true
  end

  config.filter_run :focus
  config.run_all_when_everything_filtered = true

  config.disable_monkey_patching!
  config.expose_dsl_globally = true

  if config.files_to_run.one?
    config.default_formatter = 'doc'
  end

  config.profile_examples = 10

  config.order = :random

  Kernel.srand config.seed
end
```

我们明确要求使用 `expect(..)` 语法——我们不想使用 `.should` 断言，因为这将违背我们希望 Ruby 和 JavaScript 测试相似的愿望。我们设置了 `verify_doubled_constant_names` 作为额外的安全措施，以防我们将来需要模拟类的行为（如果模拟了不存在的类，它会警告我们）。最后，我们设置了 `expose_dsl_globally`，这将允许我们的测试直接使用 RSpec 的 DSL 方法（如 `describe`），而无需在前面加上 `RSpec.` 前缀。

目前，`spec/rails_helper.rb` 中的 Rails 特定配置看起来没问题。我们来创建一个虚拟的 spec 文件，以验证 `spec/dummy_spec.rb` 中的一切是否正常工作。

```
testing/install-rspec-from-blank/shine/spec/dummy_spec.rb
require "rails_helper.rb"

describe "testing that rspec is configured" do
  it "should pass" do
    expect(true).to eq(true)
  end
  it "can fail" do
    expect(false).to eq(true)
  end
end
```

当我们运行 `rake` 时，它将运行这个 spec，我们应该看到一个测试通过，另一个失败。

```
$ bundle exec rake
testing that rspec is configured
  should pass
can fail (FAILED - 1)

Failures:

  1) testing that rspec is configured can fail
     Failure/Error: expect(false).to eq(true)

       expected: true
            got: false

       (compared using ==)
     # ./spec/dummy_spec.rb:8:in `block (2 levels) in <top (required)>'

Finished in 0.00388 seconds (files took 4.06 seconds to load)
2 examples, 1 failure

Failed examples:

rspec ./spec/dummy_spec.rb:7 # testing that rspec is configured can fail
```

这看起来不错，我们现在可以开始测试我们讨论过的新功能和技术了。请注意，我们不会详细介绍为 Rails 应用编写的典型测试。这并不是说你不应该编写它们（你应该），而是因为我们要专注于讨论内容所需的新类型测试。我们所见的 Rails 代码*已经过测试*，如果你想了解我们是如何测试的，可以参考本书附带的源代码。

让我们从编写 User 模型的测试开始，这些测试将验证我们在[揭露 Devise 和 Rails 留下的漏洞，第 25 页](#)中创建的数据库约束。

### 测试数据库约束

当将你的 SQL 数据库视为一个“哑存储”（或使用缺乏 Postgres 高级特性的关系数据库管理系统）时，你通常会使用 Active Record 的各种功能来确保数据库完整性，并且自然地，你会希望测试这些代码。尽管我们使用约束来强制执行数据库完整性（例如[揭露 Devise 和 Rails 留下的漏洞，第 25 页](#)中的 check 约束），但我们仍然希望有足够的测试覆盖来验证约束确实在按预期工作。

我们可以在 RSpec 中轻松测试这个约束，但这需要一个使用异常的、有些笨重的断言机制。首先，我们将了解其工作原理，然后我们将创建一个 RSpec 匹配器来抽象掉这个笨拙的语法，使我们的测试更简洁、更清晰。

#### 使用 RSpec 的匹配器断言约束存在

要测试我们的数据库约束，我们需要强制 Active Record 向数据库插入错误数据，以便让 *Postgres* 而非 Active Record 生成关于错误数据的错误。你还记得我们添加了 Active Record 验证来辅助注册过程，这意味着使用 Active Record 向数据库插入错误数据会很困难。困难，但并非不可能。

`update_attribute` 方法在所有 Active Record 实例上都可用，它会绕过验证。我们可以在测试中使用它来尝试插入错误数据，并模拟一个不使用 Active Record 的恶意代理。它会立即尝试写入数据库，因此使用非 example.com 电子邮件地址调用它应该会失败。以下是它在 Rails 控制台中的样子。

```
$ bundle exec rails c
2.2.0 :002 > User.first.update_attribute(:email,"foo@somewhere.com")
   User Load (0.7ms)  SELECT "users".* FROM "users" ORDER BY "users"."id" ASC LIMIT 1
                     (0.1ms)  BEGIN
   SQL (1.8ms)  UPDATE "users" SET "email" = $1, "updated_at" = $2 WHERE "users"."id" = $3
                     [["email", "foo@somewhere.com"],
                      ["updated_at", "2015-03-18 15:33:08.091547"],
                      ["id", 2]]

PG::CheckViolation: ERROR:  new row for relation "users" violates
check constraint "email_must_be_company_email"
ActiveRecord::StatementInvalid: PG::CheckViolation: ERROR:
new row for relation "users" violates
check constraint "email_must_be_company_email"
```

我已经重新格式化了错误消息，只显示我们感兴趣的部分，但我们可以看到 Rails 内部抛出了一个 `PG::CheckViolation`，Active Record 将其包装在 `ActiveRecord::StatementInvalid` 异常中。为了测试此错误是否发生，我们需要使用 RSpec 的 `expect { ... }.to raise_error(...)` 形式。

`raise_error` 匹配器接受两个参数：我们期望的异常，以及它应该包含的消息（或它应该匹配的正则表达式）。由于 `ActiveRecord::StatementInvalid` 非常通用，如果我们只检查是否收到了该异常，即使发生了不同的错误，我们的测试也可能通过。我们希望测试*仅*在约束被违反时通过。因此，我们期望既抛出 `ActiveRecord::StatementInvalid`，又期望错误消息中指明我们的约束。这虽然不如我们希望的那样精确，但这是我们能做到的最好方式，也是一个合理的折中方案。

```
testing/test-postgres-constraint/shine/spec/models/user_spec.rb
require 'rails_helper'

describe User do
  describe "email" do
    let(:user) {
      User.create!(email: "foo@example.com",
                   password: "qwertyuiop",
                   password_confirmation: "qwertyuiop")
    }
    it "absolutely prevents invalid email addresses" do
      expect {
        user.update_attribute(:email, "foo@bar.com")
      }.to raise_error(ActiveRecord::StatementInvalid,
                       /email_must_be_company_email/i)
    end
  end
end
```

请注意，我们使用正则表达式作为 `raise_error` 的第二个参数，这样我们就不会与特定的错误消息耦合得太紧。让我们运行测试（注意我们使用 `rspec` 来运行单个测试文件——`rake` 仍然可以运行整个测试套件）。

```
$ rspec spec/models/user_spec.rb
Randomized with seed 16383
User
  email
    absolutely prevents invalid email addresses

Finished in 0.09785 seconds (files took 4.91 seconds to load)
1 example, 0 failures
```

我们的测试通过了。这为我们提供了一种通过测试来驱动复杂数据库约束添加的方法。但是，捕获异常并断言其消息与正则表达式匹配确实很丑陋。不幸的是，没有更好的方法来做到这一点，但我们*可以*通过创建自定义 RSpec 匹配器来使我们的测试代码更整洁、更具意图表达性。

#### 使用 RSpec 匹配器使我们的测试代码更整洁

RSpec 使用术语 *matcher* 来描述其提供的用于评估断言的构造。在像 `expect(2 + 2).to eq(4)` 这样的代码行中，`eq` 方法就是一个匹配器。它将 `2 + 2` 的结果与常量 `4` 进行匹配。

我们可以创建自己的自定义匹配器来测试我们代码中更符合特定场景的属性。这可以节省我们的测试代码并使测试更清晰。理想情况下，我们希望我们的测试能这样编写：

```
testing/custom-rspec-matcher/shine/spec/models/user_spec.rb
it "absolutely prevents invalid email addresses" do
  expect {
    user.update_attribute(:email, "foo@bar.com")
  }.to violate_check_constraint(:email_must_be_company_email)
end
```

如果我们能创建 `violate_check_constraint` 匹配器，它不仅能使我们的测试更清晰，还能让我们抽象掉用于测试的方法：捕获异常并检查其消息。这意味着，如果我们能设计出更好的约束测试方法，我们只需更改匹配器这一个地方即可。

RSpec 使得创建这样的匹配器变得容易。实现它的代码相当密集，但一旦你明白了它的工作原理，你就会发现创建自己的自定义匹配器是直接了当的。

我们将在 `spec/support/violate_check_constraint_matcher.rb` 中创建我们的自定义匹配器。按照惯例，支持你测试的代码放在 `spec/support` 中。将文件命名为 `violate_check_constraint_matcher.rb` 将使你很容易知道里面是什么以及在哪里找到它，因为它使用了匹配器的名称加上 `_matcher` 后缀。



让我们来看一下代码，然后我们可以逐行解析它。

```ruby
testing/custom-rspec-matcher/shine/spec/support/violate_check_constraint_matcher.rb
RSpec::Matchers.define :violate_check_constraint do |constraint_name|
  supports_block_expectations
  match do |code_to_test|
    begin
      code_to_test.()
      false
    rescue ActiveRecord::StatementInvalid => ex
      ex.message =~ /#{constraint_name}/
    end
  end
end
```

就像我说的，这段代码比较紧凑，所以我们会一步一步来。

1.  这里，我们定义了匹配器并说明了它的名称。由于RSpec有类似英语的语法，你希望你的匹配器能接在单词 "to" 后面。在这个例子中，我们期望我们的代码 "to violate check constraint email_must_be_company_email"。任何传递给匹配器的参数都会作为参数传递给代码块。我们将期望的参数命名为 `constraint_name`。
2.  默认情况下，自定义匹配器不支持我们正在使用的代码块语法。在这种情况下，`match` 方法（接下来讨论）会接收被测试代码的结果。由于我们需要自己实际执行被测试代码——以便检测到抛出的异常——我们必须使用代码块语法。`supports_block_expectations` 方法告诉RSpec这种情况。
3.  这里，我们定义了通过或失败意味着什么。`match` 接受一个代码块，该代码块预期在实际值与期望值匹配时评估为真，否则为假。由于我们使用了 `supports_block_expectations`，传递的参数是未执行的代码块。我们的工作是执行它并看看会发生什么。
4.  这里，我们运行被测试的代码。
5.  如果我们没有得到异常，控制流将在这里结束。由于我们期望一个异常，走到这里意味着我们的测试失败了，所以我们返回 `false`。
6.  这里，我们捕获预期的异常。如果我们得到任何其他异常，测试将失败。捕获异常只是测试的一部分。

测试的最后部分是检查捕获到的异常的消息。就像我们之前所做的那样，我们将简单地断言它包含我们期望被违反的约束的名称。

我们几乎可以准备使用我们的自定义匹配器了。最后一步是将它引入我们的 spec 文件。虽然可以配置 RSpec 自动加载 `spec/support` 中的所有内容，但这样做会使你的 spec 更难理解。因为RSpec对Ruby语法的处理非常灵活，有时查看一个匹配器的使用并找出它的定义位置可能会很有挑战性。

为此，我们将显式地要求我们的自定义扩展，如下所示：

```ruby
testing/custom-rspec-matcher/shine/spec/models/user_spec.rb
require 'rails_helper'
require 'support/violate_check_constraint_matcher'

describe User do
  describe "email" do
    # ... 测试的其余部分
  end
end
```

运行我们的spec，可以看到它仍然通过了。

```
$ rspec spec/models/user_spec.rb
Randomized with seed 2818
User
  email
    absolutely prevents invalid email addresses

Finished in 0.15076 seconds (files took 5.78 seconds to load)
1 example, 0 failures
```

我们现在看到了 RSpec 如何让我们测试数据库约束，并且通过使用自定义匹配器，能够以干净清晰的测试代码来完成。

现在，让我们转向应用程序堆栈的完全相反的一端，学习如何编写在真实浏览器中运行的端到端验收测试，从而执行我们编写的 Angular 代码并模拟用户行为。

### 在 PhantomJS 中运行无头验收测试

*验收测试* 是我们确保应用程序满足用户需求的方式。在大多数 Rails 应用程序中，验收测试是对 HTTP 端点和路由进行 *黑盒测试*。

当我们的应用程序使用大量 JavaScript 时——就像我们的 Angular 驱动的类型ahead搜索一样——验收测试通常需要在运行的浏览器中执行下载的 HTML、CSS 和 JavaScript，以便我们确信我们所做的所有 DOM 操作实际上都在工作。

通常，开发人员会使用 Selenium，它会启动一个 Instrumented 的 Firefox 实例，在验收测试阶段在你的桌面上运行。这相当繁琐且缓慢，并且对于在远程持续集成服务器上运行测试，它需要特殊配置才能允许像 Firefox 这样的图形应用程序运行。

理想情况下，我们希望有一个在真实浏览器中执行前端代码——包含 JavaScript 解释器——但可以 *无头* 运行的工具，即不弹出图形应用程序。*PhantomJS*² 就是这样一个浏览器。

PhantomJS 自称是 "一个无头的 WebKit，可以通过 JavaScript API 进行脚本化。" WebKit 是为苹果 Safari 提供支持的浏览器引擎（也是谷歌 Chrome 的基础）。"可脚本化的 JavaScript API" 意味着我们可以在测试中与之交互。

大多数 Rails 验收测试使用 *Capybara*，³ 它提供了一个与这种 Instrumented 浏览器交互的 API。为了让 Capybara 与 PhantomJS 通信，我们将使用 *Poltergeist*，⁴ 这类似于我们使用 Firefox 时的 Selenium。

这听起来可能像是 *大量* 新技术和流行词，但为了获得我们需要的那种测试覆盖，这一切都是值得的。我们需要将 PhantomJS 和 Poltergeist gems 添加到我们的 Gemfile，进行一些配置，然后开始像往常一样编写验收测试。让我们开始吧。

#### 安装和设置 PhantomJS 和 Poltergeist

首先，你需要下载并安装 PhantomJS。具体细节取决于你的操作系统，但 Mac、Windows 和 Linux 的详细信息都在 PhantomJS 的下载页面上。⁵

你可以通过运行 `phantomjs` 并执行一些基本的 JavaScript 来验证你的安装。

```
$ phantomjs
phantomjs> console.log("HELLO!");
HELLO!
undefined
phantomjs>
```

这是你唯一需要以这种方式与 PhantomJS 交互的时候，但这足以验证你的安装。

现在，我们将安装 Poltergeist，它是我们为验收测试编写的 Ruby 代码和 PhantomJS 提供的 "可脚本化的 JavaScript API" 之间的适配器。要执行此操作，请将其添加到 Gemfile 的 testing 组中，然后运行 `bundle install` 进行安装。

```ruby
testing/setup-poltergeist/shine/Gemfile
group :development, :test do
  # 其他 gems...
  gem 'rspec-rails'
  # START_HIGHLIGHT
  gem 'poltergeist'
  # END_HIGHLIGHT
end
```

安装 Poltergeist 会将 Capybara 作为依赖项引入。如果你不熟悉它，我们会在看到验收测试时进行更多解释。

要使用已安装的 Poltergeist，我们需要做两件事。首先，我们必须配置 Capybara 在测试运行期间使用它。其次，我们必须配置 RSpec，使其对验收测试的数据库处理方式与单元测试不同。我稍后会详细解释。

要连接 Poltergeist 和 Capybara，我们只需要在 `spec/rails_helper.rb` 中添加几行代码。我们需要 require Poltergeist，然后将 Capybara 的驱动程序设置为使用它。Capybara 有两个不同的驱动程序：一个默认驱动程序，一个用于 JavaScript 的驱动程序。如果我们没有太多 JavaScript，并且希望验收测试通常使用一个不会在页面上执行 JavaScript 的特殊进程内驱动程序，这会很方便。对于 Shine 来说情况并非如此，因此我们将对所有验收测试使用 Poltergeist（它驱动 PhantomJS）。

以下是 `spec/rails_helper.rb` 的更改：

```ruby
ENV['RAILS_ENV'] ||= 'test'
require 'spec_helper'
require File.expand_path('../../config/environment', __FILE__)
require 'rspec/rails'
require 'capybara/poltergeist'

Capybara.javascript_driver = :poltergeist
Capybara.default_driver    = :poltergeist

ActiveRecord::Migration.maintain_test_schema!

RSpec.configure do |config|

    # 文件的其余部分 ...

end
```

注意，我们使用的是 `spec/rails_helper.rb` 而不是 `spec/spec_helper.rb`，因为这些测试需要 Rails 的全部功能来执行（即访问 Active Record 和路径辅助方法）。

配置 Poltergeist 是简单的部分。更棘手的部分是如何处理测试数据库。在普通的 Rails 单元测试中，测试数据库是通过 *数据库事务* 来维护的。⁶ 在测试运行开始时，Rails 会打开一个新事务。我们的测试将向数据库写入数据以设置测试，运行测试（可能会对数据库进行进一步更改），然后断言结果，这些结果通常需要查询数据库。当测试完成时，Rails 将 *回滚* 事务，有效地撤销我们所做的所有更改，将测试数据库恢复到原始状态。

之所以有效，是因为启动事务的进程可以看到在该事务内对数据库所做的所有更改，即使其他进程无法看到。由于 Rails 在用于执行测试的同一进程中运行我们的测试，使用事务是管理测试数据的一种巧妙而高效的方式。但我们的验收测试实际上将运行 *两个* 进程：我们的应用程序和我们的测试代码（将使用 PhantomJS 访问我们的应用程序）。

这意味着，如果我们的测试在事务中设置测试数据库，我们的服务器将无法看到该数据，我们的测试将无法工作。我们需要做的是 *真正地* 将数据写入数据库并永久提交这些更改。

这样做会带来一个新的问题，即我们现在需要一种方法在测试运行之间将测试数据库恢复到原始状态。例如，如果我们正在通过在数据库中填充四个名为 "Bob" 的用户来测试搜索功能，但我们同时也在通过注册一个名为 "Bob" 的用户来测试注册功能，如果注册测试先运行，我们的搜索测试可能会失败，因为会有 *五个* 名为 "Bob" 的用户。

---
² http://phantomjs.org/
³ https://github.com/jnicklas/capybara
⁴ https://github.com/teampoltergeist/poltergeist
⁵ http://phantomjs.org/download.html
⁶ http://en.wikipedia.org/wiki/Database_transaction



#### DatabaseCleaner

幸运的是，这是一个常见问题，而且有一个相对简单的解决方案：*DatabaseCleaner*<sup>7</sup> gem。

DatabaseCleaner 与 RSpec 和 Rails 协同工作，将数据库重置到初始状态，而无需使用事务（尽管它也可以——它提供了多种策略）。RSpec 允许我们通过测试类型自定义数据库的设置和清理。这意味着我们可以为单元测试保留快速高效的基于事务的方法，但为验收测试使用不同的方法。

首先，我们将 DatabaseCleaner 添加到 Gemfile 并执行 `bundle install`：

```
testing/setup-poltergeist/shine/Gemfile
group :development, :test do

  # other gems...

  gem 'database_cleaner'
end
```

现在，我们在 `spec/rails_helper.rb` 中配置它。为此，我们将 RSpec 的内置数据库处理代码禁用，方法是将 `use_transactional_fixtures` 设置为 false（注意，生成的 `rails_helper.rb` 中默认将其设置为 true）。然后，我们将使用 RSpec 的钩子<sup>8</sup>让 DatabaseCleaner 来处理数据库。默认情况下，我们将使用 DatabaseCleaner 的 `:transaction` 策略，其工作方式与 RSpec 和 Rails 的默认策略相同。但对于我们的验收测试（RSpec 称之为 "features"），我们将使用 `:truncation`，这意味着 DatabaseCleaner 将使用 SQL 的 `truncate` 关键字来清除已提交到数据库的数据。

以下是我们将添加到 `spec/rails_helper.rb` 的内容，其中最相关的部分已突出显示。

```
testing/setup-poltergeist/shine/spec/rails_helper.rb
RSpec.configure do |config|
  config.fixture_path = "#{::Rails.root}/spec/fixtures"

  config.use_transactional_fixtures = **false**
  config.infer_spec_type_from_file_location!

  # rest of the file...

  config.before(:suite) do
    DatabaseCleaner.clean_with(:truncation)
  end
end
```

```
config.before(:each) do
  DatabaseCleaner.strategy = :transaction
end

config.before(:each, :type => :feature) do
  DatabaseCleaner.strategy = :truncation
end

config.before(:each) do
  DatabaseCleaner.start
end

config.after(:each) do
  DatabaseCleaner.clean
end
end
```

既然我们已经设置好了 PhantomJS、Poltergeist 和 DatabaseCleaner，就准备好编写验收测试了。

7. https://github.com/DatabaseCleaner/database_cleaner
8. https://www.relishapp.com/rspec/rspec-core/v3-2/docs/hooks/before-and-after-hooks

#### 编写我们的第一个验收测试

为了验证我们的测试设置是否正常工作，以及 PhantomJS 是否在浏览器中正确执行 JavaScript，让我们为在[第5章，使用 AngularJS 构建动态 UI，第61页](http://it-ebooks.info/chapter/5/)中创建的测试 Angular 应用编写一个测试。正如你所记得的，这个 Angular 应用有一个文本字段，我们可以输入名字。当我们输入时，标题会根据我们输入的内容动态更新。

在看到实际的测试之前，让我们先规划一下它将如何工作。首先，我们必须登录，因为 Shine 的每个页面都需要登录。这意味着我们需要设置一个测试用户，并在登录屏幕上填写该用户的名称和密码。然后，我们将在 Angular 测试应用的文本字段中输入一些文本。最后，我们将断言 DOM 已根据我们输入的内容进行了更新。

早在[第2章，保护登录数据库，第25页](http://it-ebooks.info/chapter/2/)，我们讨论了 Devise 如何妥善保护我们的用户信息，包括密码。这意味着我们在测试中编写有效的加密密码将非常困难。幸运的是，Devise 对 User 模型的扩展允许我们直接这样做。

```
User.create!(email: "bob@example.com",
             password: "password123",
             password_confirmation: "password123")
```

这就是用户注册时发生的事情，所以我们可以在测试中直接调用这样的代码。RSpec 提供了 `before` 方法，允许我们在任何测试运行之前运行代码（我们在设置 DatabaseCleaner 时看到了类似的东西）。

我们还将使用 `feature` 方法（而不是 `describe`）来表示这是一个验收测试。

最后，我们希望避免重复测试用户的电子邮件和密码，所以我们使用 `let` 将它们放入变量中。以下是我们验收测试的大纲，位于 `spec/features/angular_test_app_spec.rb`。

```
require 'rails_helper'

feature "angular test" do

  let(:email)     { "bob@example.com" }
  let(:password) { "password123" }

  before do
    User.create!(email: email,
                 password: password,
                 password_confirmation: password)
  end

  # tests will go here...

end
```

我们的测试本身需要登录、断言我们位于 Angular 测试应用的页面、填写一个名字，并断言 DOM 已更新。这正是我们将看到 Capybara 的 DSL 实际应用的地方。所有可用功能的详细参考可以在 Capybara 的 GitHub 页面<sup>9</sup>上找到，但我将重点介绍我们使用的方法。

我们将主要使用 `visit`（导航到特定 URL）、`fill_in`（在文本字段中输入数据）和 `click_button`（顾名思义，点击一个按钮）来模拟用户行为。为了断言我们的应用程序正在工作，我们将使用 `have_content` 匹配器，它会检查给定 DOM 元素内的文本。默认情况下，它会检查整个页面。我们还将使用 `within`，它将限制我们断言内容的页面部分。

让我们看看测试。

```
require 'rails_helper'

feature "angular test" do

  # setup from before...

  scenario "Our Angular Test App is Working" do
    visit "/angular_test"

    # Log In
    fill_in "Email", with: "bob@example.com"
    fill_in "Password", with: "password123"
    click_button "Log in"

    # Check that we go to the right page
    expect(page).to have_content("Name")

    # Test the page
    fill_in "name", with: "Bob"
    within "header h1" do
      expect(page).to have_content("Hello, Bob")
    end
  end
end
```

得益于 Capybara 的 DSL，测试非常易读。当我们运行它时，它成功了，从而验证了 PhantomJS 在页面上正确执行了 Angular 应用。

```
$ rspec spec/features/angular_test_app_spec.rb
angular test
Our Angular Test App is Working
Finished in 2.05 seconds (files took 4.43 seconds to load)
1 example, 0 failures
```

在继续之前，让我们为上一章中的 typeahead 功能编写一个测试。这样做会稍微复杂一些，并允许我们测试 Shine 的一个*实际*功能，同时看看如何在具有更重客户端代码的动态页面中使用 Capybara。

### 测试 Typeahead 搜索

typeahead 搜索有两个部分可以测试。第一部分是仅在搜索字段中输入就会执行搜索。第二部分是我们的结果是按照[第3章，使用快速查询，第33页](http://it-ebooks.info/chapter/3/)中的原始规范排序的。

为了测试搜索，我们将编写两个测试：一个按名称搜索，第二个按电子邮件搜索。这将允许我们验证匹配的电子邮件列在最前面。两个测试都将断言仅输入搜索词就能返回结果。

与我们的 Angular 测试应用的测试不同，*这个*测试需要更多的设置。我们需要在数据库中创建客户，创建一个测试用户，以该用户身份登录，并导航到客户搜索页面。

为了创建客户，我们将在测试文件中手动创建它们。虽然 Rails 提供了 `test fixtures`<sup>10</sup> 来做这件事，但我们这里不会使用它们。因为与搜索相关的测试需要对许多不同行进行细致的设置，我们希望该设置在测试文件中，以便我们（以及未来的代码维护者）可以清楚地看到我们为测试设置了什么。

为了帮助我们创建客户，我们将定义一个辅助方法 `create_customer`，它允许我们只指定客户所需的字段，并使用 Faker 填充其余必需字段。

```
testing/setup-poltergeist/shine/spec/features/customer_search_spec.rb
require 'rails_helper'

feature "Customer Search" do
  def create_customer(first_name: nil,
                      last_name: nil,
                      email: nil)

    first_name ||= Faker::Name.first_name
    last_name  ||= Faker::Name.last_name
    email       ||= "#{Faker::Internet.user_name}#{rand(1000)}@" +
                    "#{Faker::Internet.domain_name}"
    Customer.create!(
      first_name: first_name,
      last_name: last_name,
      username: "#{Faker::Internet.user_name}#{rand(1000)}",
      email: email
    )
  end
```

我们还将重新创建 Angular 测试应用测试中的 `let` 语句，因为我们需要在这里创建一个用户并在测试前登录。

```
testing/setup-poltergeist/shine/spec/features/customer_search_spec.rb
let(:email)     { "bob@example.com" }
let(:password)  { "password123" }
```

有了 `create_customer`、`email` 和 `password`，我们现在可以创建运行测试所需的测试数据了。像以前一样，我们将在 `before` 块中完成此操作。

`before` 块*也*可用于行为设置，例如在测试前让用户登录。在我们的 Angular 测试应用测试中，我们让用户登录是作为 `before` 块的*一部分*。

10. [http://guides.rubyonrails.org/testing.html#the-low-down-on-fixtures](http://guides.rubyonrails.org/testing.html#the-low-down-on-fixtures)



由于我们没有显式测试用户登录功能，这使得我们的测试比实际需要的更加冗长。我们可以在其他地方测试登录功能，因此对于*这个*测试，我们希望避免在测试本身中包含登录代码。但我们仍然需要保持登录状态来运行测试。这种*行为设置*可以放在 `before` 块中。

我们的 `before` 块现在如下所示（我高亮了从 Angular 测试应用测试中复制的登录代码）：

```
testing/setup-poltergeist/shine/spec/features/customer_search_spec.rb
before **do**
  User.create!(email: email,
               password: password,
               password_confirmation: password)

  create_customer first_name: "Robert",
                  last_name: "Aaron"

  create_customer first_name: "Bob",
                  last_name: "Johnson"

  create_customer first_name: "JR",
                  last_name: "Bob"

  create_customer first_name: "Bobby",
                  last_name: "Dobbs"

  create_customer first_name: "Bob",
                  last_name: "Jones",
                       email: "bob123@somewhere.net"
▷ visit "/customers"
▷ fill_in    "Email",    with: "bob@example.com"
▷ fill_in    "Password", with: "password123"
▷ click_button "Log in"
end
```

现在我们可以开始编写测试了。我们的第一个测试将按姓名搜索。如果我们搜索字符串 "bob"，根据我们的测试数据，我们应该期望返回四个结果。此外，我们应该期望名为 "JR Bob" 的测试用户排在第一位，而名为 "Bob Jones" 的测试用户排在最后（因为我们的搜索是按姓氏排序的）。

为了断言这一点，我们将使用 Capybara 在测试中提供的页面对象的 `all` 方法。`all` 返回页面上所有匹配给定选择器的 DOM 节点。在我们的例子中，我们可以使用 CSS 选择器来计算所有具有 `list-group-item` 类的列表项（你会记得 [第4章，创建干净的搜索结果，第51页](https://example.com) 中我们使用 Bootstrap 的 List Group 组件设计了结果）。

我们也可以对 `all` 返回的值进行引用，以对特定列表项的内容进行断言。

我们的测试如下所示（注意使用 `scenario` 而不是 `it`——这纯粹是风格上的，但大多数 RSpec 验收测试都使用它以提高可读性）。

```
testing/setup-poltergeist/shine/spec/features/customer_search_spec.rb
scenario "Search by Name" do
  within "section.search-form" do
    fill_in "keywords", with: "bob"
  end
  within "section.search-results" do
    expect(page).to have_content("Results")
    expect(page.all("ol li.list-group-item").count).to eq(4)

    expect(page.all("ol li.list-group-item")[0]).to have_content("JR")
    expect(page.all("ol li.list-group-item")[0]).to have_content("Bob")

    expect(page.all("ol li.list-group-item")[3]).to have_content("Bob")
    expect(page.all("ol li.list-group-item")[3]).to have_content("Jones")
  end
end
```

这个测试很可能会失败。尽管测试在逻辑上是合理的，但如果你仔细观察，我们是在假设后端会在 `fill_in` *之后*、第一个 `expect` *之前*的时间段内响应（并且结果会被渲染）。这很可能时间不够，这意味着我们会在浏览器中渲染结果之前就开始在测试中期望结果（这是一种*竞态条件*）。更糟糕的是，如果你尝试调试它（参见下面的侧边栏了解一些技巧），测试会通过。

我们想要做的是让测试等待后端完成。有很多方法可以做到这一点，但最干净的方法，也是 Capybara 设计的方式，是编写我们的标记和测试，使得 DOM 的变化表示后端的完成。

对于 Capybara 部分，我们实际上已经设置好等待 DOM 了。`within` 是通过使用 `find`¹ 实现的，其文档说明它会等待配置的时间量以让元素出现在 DOM 中——这正是我们想要的！

问题在于，我们测试的结果（包含在 `<section class='search-results'>` 中）即使在我们有结果之前也总是显示。这意味着 `within` 不需要等待，因为元素已经在那里，它将继续执行期望，而这些期望会失败。因此，我们将更改我们的模板，仅在有搜索结果时才显示此标记，方法如下，使用 `ng-if`：

11. http://www.rubydoc.info/github/jnicklas/capybara/master/Capybara/Node/Finders#find-instance_method

```
testing/setup-poltergeist/shine/app/views/customers/index.html.erb
<section class="search-results" ng-if="customers.length > 0">
  <header>
    <h1 class="h3">Results</h1>
  </header>

  <!-- ... -->

</section>
```

`ng-if` *真正*做的是，如果表达式计算为 false，则从 DOM 中删除元素。这意味着在我们有结果之前，将没有任何元素匹配 `section.search-results`，这意味着 `within` 会等待该元素出现。只要我们的后端在三秒内返回（Capybara 的默认等待时间），我们的测试就会通过。如果你发现添加 `sleep` 调用使测试通过，请考虑重新检查你对 `within` 和 `find` 的使用，并看看是否可以更改标记以使用这种方法。

### 调试基于浏览器的测试

在基于 Selenium 的测试设置中，你可以在测试期间观察浏览器。这使得调试那些在手动执行时功能正常但测试失败的功能成为可能。对于无头测试，这要困难得多。以下是我用于帮助调试这些测试的两种技术。

*打印 HTML*  Capybara 的页面对象有一个名为 `html` 的方法，它会转储当前浏览器的 HTML。在失败的期望之前简单地调用 `puts page.html` 通常可以很好地说明页面的状态。如果你将此与视图代码中的调试信息结合使用，你的测试问题的答案通常会自己显现。

*截屏*  Capybara 也可以通过 `save_screenshot`<a id="fnref:a" href="#fn:a">a</a> 方法截取屏幕截图（事实上，本书中的大多数截图都是使用此功能创建的）。你可以给它一个文件名，它会显示浏览器在那一刻会渲染的内容——例如，`save_screenshot("/tmp/screenshot.png")`。

---

<a id="fn:a" href="#fnref:a">a.</a> http://www.rubydoc.info/github/jnicklas/capybara/master/Capybara/Session#save_screenshot-instance_method

既然我们理解了 `within` 的重要性，让我们看看我们按电子邮件搜索的测试。它的结构将与我们之前的测试类似，但我们希望检查具有匹配电子邮件的用户是否列在第一位。然后我们将检查其余结果是否按姓氏排序，使用与我们在按姓名搜索测试中看到的类似技术。

```
testing/setup-poltergeist/shine/spec/features/customer_search_spec.rb
scenario "Search by Email" do
  within "section.search-form" do
    fill_in "keywords", with: "bob123@somewhere.net"
  end
  within "section.search-results" do
    expect(page).to have_content("Results")
    expect(page.all("ol li.list-group-item").count).to eq(4)

    expect(page.all("ol li.list-group-item")[0]).to have_content("Bob")
    expect(page.all("ol li.list-group-item")[0]).to have_content("Jones")

    expect(page.all("ol li.list-group-item")[1]).to have_content("JR")
    expect(page.all("ol li.list-group-item")[1]).to have_content("Bob")

    expect(page.all("ol li.list-group-item")[3]).to have_content("Bob")
    expect(page.all("ol li.list-group-item")[3]).to have_content("Johnson")
  end
end
```

现在，让我们运行测试。

```
$ rspec spec/features/customer_search_spec.rb
```

```
Customer Search
Search by Email
Search by Name

Finished in 3.63 seconds (files took 7.08 seconds to load)
2 examples, 0 failures
```

它们通过了！我们现在有了一种以用户使用的方式测试我们的功能：使用真实浏览器。我们的测试可以正确处理我们对 JavaScript 的广泛使用，但它们不需要弹出 Web 浏览器，这使它们易于在持续集成环境中运行。

当然，纯粹在浏览器中测试我们的 Angular 代码有些繁琐，特别是当它变得复杂且包含许多边缘情况时。为了帮助我们获得良好的测试覆盖范围，而不必总是通过浏览器，我们需要能够对 Angular 代码进行单元测试。

### 为 Angular 组件编写单元测试

基于浏览器的验收测试既慢又脆弱。尽管我们通过使用 PhantomJS 避免了为每个测试启动实际浏览器，但我们仍然必须启动我们的服务器，并让它为无头浏览器提供页面。此外，我们的测试依赖于 DOM 元素和 CSS 类来定位内容。

用于验证行为。我们可能需要（或希望）对视图进行更改，这些更改不会破坏功能，但会破坏我们的测试。

尽管我们不想放弃验收测试——毕竟，它们是唯一能端到端测试系统的测试——我们需要一种方法来测试独立的功能模块（通常称为*单元测试*）。在Rails中，我们有模型测试和控制器测试，允许我们对服务器端代码进行这种测试。不幸的是，Rails没有为我们客户端代码的单元测试提供任何帮助。

在经典的Rails应用中，客户端代码本来就不多，所以我们不明确测试它也没问题。在我们更现代的应用中，大量逻辑用JavaScript编写，缺乏单元测试将成为一个问题。例如，在我们用Angular构建的驱动第[5章，使用AngularJS构建动态UI，第61页](http://example.com)中我们构建的类型提前搜索的应用中，`previousPage`函数包含防止页面编号变为负数的逻辑。这应该被测试，并且将其作为单元测试来测试，比设置整个验收测试来验证我们不能跳转到负页要合理得多。

在本节中，我们将建立一种为我们的Angular代码编写和运行单元测试的方法。我们将使用*Jasmine*，这是一个常用的JavaScript测试框架。我们还将使用*Teaspoon*，一个Rails插件，来帮助将Jasmine集成到我们的工作流程中。有了这些，Angular提供了测试所需的一切（事实上，测试是Angular进行我们之前看到的所有依赖注入的原因）。我们将从一个简单的代码测试开始，然后看看如何使用*测试间谍*进行更复杂的测试。

首先，让我们安装Jasmine和Teaspoon，这样我们就有了为Angular代码编写单元测试的地方。

#### 设置Jasmine和Teaspoon

*Jasmine*[^12]是一个类似于RSpec的JavaScript测试框架。它与Rails无关，设计用于在浏览器或命令行中运行。*Teaspoon*[^13]是一个用于Rails的JavaScript测试运行器。它不是特定于Jasmine的，但它可以运行Jasmine测试。在本节中，我们将让它们在Shine项目中协同工作，然后我们就可以为Angular代码编写单元测试了。

[^12]: [http://jasmine.github.io/](http://jasmine.github.io/)
[^13]: [https://github.com/modeset/teaspoon](https://github.com/modeset/teaspoon)

首先，我们将Teaspoon添加到我们的Gemfile中并运行`bundle install`。注意，我们添加的是gem `teaspoon-jasmine`，而不仅仅是`teaspoon`。Teaspoon有一个核心gem，它需要第二个特定于我们正在使用的测试框架的gem。在我们的例子中，是Jasmine，而`teaspoon-jasmine`依赖于`teaspoon` gem，所以我们只需要添加`teaspoon-jasmine`。

```ruby
# testing/setup-jasmine-and-teaspoon/shine/Gemfile
group :development, :test do

  # rest of gems...
  gem 'teaspoon-jasmine'
end
```

在使用`bundle install`安装`teaspoon-jasmine`之后，我们可以使用Teaspoon提供的Rails生成器来帮助我们设置。我们将运行它，并告诉它我们不想使用CoffeeScript（关于为什么我们不使用CoffeeScript的一些细节，请参见[第68页，为什么我们不使用CoffeeScript？](#)）。

```bash
$ bundle exec rails generate teaspoon:install --no-coffee
       create  spec/teaspoon_env.rb
       create  spec/javascripts/support
       create  spec/javascripts/fixtures
       create  spec/javascripts/spec_helper.js
+===================================================================+
Congratulations!  Teaspoon was successfully installed. Documentation
and more can be found at: https://github.com/modeset/teaspoon
```

如果你查看`spec/javascripts/spec_helper.js`，你会看到该文件中有很多注释，以及看起来像Sprockets指令的内容，比如`//= require application`。Teaspoon使用资产管道来引入我们的代码。这对我们Rails开发者来说是个好消息，因为这意味着我们不必学习第二种将JavaScript引入作用域执行和测试的方法。

还要注意，我们不需要显式安装Jasmine——Teaspoon会自己引入它需要的版本。

为了验证我们的设置，我们将使用Jasmine编写一个最基本的测试，并确保它能运行。Jasmine的测试语法类似于RSpec，我们使用`describe`来设置测试套件，使用`it`来编写单个测试。我们将在`spec/javascripts/dummy_spec.js`中创建最简单的测试。

```javascript
describe("Testing Jasmine", function() {
  it("can run a test", function() {
    expect(true).toBe(false);
  });
});
```

你会注意到我们期望`true`为`false`。这将让我们看到测试失败，这样我们就可以修复它并看到它成功。

要运行我们的测试，Teaspoon提供了一个rake任务：`teaspoon`。

```bash
$ bundle exec rake teaspoon
Starting the Teaspoon server...
Puma 2.11.1 starting...
* Min threads: 0, max threads: 16
* Environment: test
* Listening on tcp://0.0.0.0:53430
Teaspoon running default suite at http://127.0.0.1:53430/teaspoon/default

F

Failures:
  1) Testing Jasmine can run a test
     Failure/Error: Expected true to be false.

Finished in 0.00600 seconds
1 example, 1 failure

Failed examples:

teaspoon -s default --filter="Testing Jasmine can run a test."
rake teaspoon failed
```

这是一个好的失败。这意味着我们的测试已执行，我们的断言失败了。我们可以通过将`toBe(false)`改为`toBe(true)`来修复测试。

```javascript
# testing/setup-jasmine-and-teaspoon/shine/spec/javascripts/dummy_spec.js
describe("Testing Jasmine", function() {
  it("can run a test", function() {
    expect(true).toBe(true);
  });
});
```

现在，我们可以再次运行测试并看到成功。

```bash
$ bundle exec rake teaspoon
Starting the Teaspoon server...
Puma 2.11.1 starting...
* . .
Teaspoon running default suite at http://127.0.0.1:53459/teaspoon/default
.
Finished in 0.00400 seconds
1 example, 0 failures
```

这验证了我们的JavaScript单元测试设置。接下来，我们将使用这个设置来编写一个Angular代码的测试。

#### 为我们的Angular代码编写单元测试

测试Angular组件就像测试我们的Ruby代码一样：我们设置测试条件，执行代码的一个公开函数，然后检查结果。对于我们的Angular代码，设置稍微复杂一些，但一旦我们开始编写测试，它们看起来会很熟悉。

我们将分三个步骤进行测试。第一步，我们将逐步讲解设置测试所需的步骤。这出人意料地复杂，但允许我们的实际测试保持简单。第二步，我们将测试控制器加载时`$scope.customers`是否为空。这将让我们检查设置测试的过程，而无需担心模拟Ajax调用。最后，我们将使用Angular的*angular-mocks*包提供的函数来模拟Ajax调用。

##### 设置一个Angular控制器测试

正如你在[第5章，使用AngularJS构建动态UI，第61页](https://www.it-ebooks.info/chapter/?id=61)中回忆的那样，Angular将我们的控制器函数存储在一个注册表中，当应用启动时，它会调用一次该函数。此外，你会回忆起我们的控制器函数的参数在此过程中需要由Angular传递。

```javascript
# testing/angular-unit-test/shine/app/assets/javascripts/customers_app.js
app.controller("CustomerSearchController", [ 
    '$scope','$http',
    function($scope , $http) {

```

在测试环境中，我们不会启动Angular应用；相反，我们需要找到我们的控制器函数并显式调用它。此外，我们需要访问`$scope`以便编写我们的测试。`$scope`是我们的公共函数所在的地方，也是视图可用的值所在的地方——可以将其视为控制器的公共接口。

在考虑访问我们的控制器之前，我们需要指示Angular加载我们的应用（这与*启动*应用不同）。由于我们所有的Angular代码都在回调函数中，默认情况下它们都不会被执行。我们可以使用Angular提供的`module`函数来加载我们的应用。

```javascript
module("*customers*");
```

为了创建我们控制器的实例，Angular提供了一个名为`$controller`的服务函数。[^14]这个函数接受两个参数：第一个是...

[^14]: [https://docs.angularjs.org/api/ng/service/$controller](https://docs.angularjs.org/api/ng/service/$controller)



##### 编写我们 Angular 代码的简单测试

我们将使用 `inject` 函数来访问 Angular 的依赖注入系统。此函数可用于请求 Angular 在其内部注册表中调用包含任意对象的函数。因此，我们将请求 Angular 将 `$controller` 和 `$rootScope` 一起传入一个函数，我们将在该函数中设置我们的控制器。

这体现了 Angular 的灵活性。它看起来有点奇怪，感觉像是本应由 Angular 为我们完成的工作。我只能说，你会慢慢习惯的。我们的代码将如下所示：

```javascript
module("customers");
inject(function($controller, $rootScope) {
  var scope = $rootScope.$new();
  var controller = $controller("CustomerSearchController",
                                 { "$scope": scope });
});
```

如果你仔细观察，会发现我们使用 `inject` 的方式与在生产代码中使用控制器的方式略有不同，即我们没有使用字符串数组参数。在第 67 页的 *创建我们的第一个 Angular 控制器* 中，我们详细讨论了为什么必须将参数名称保持为字符串，以便 Angular 知道在运行时传递什么。由于我们的测试不会经过压缩并通过资产管道提供，因此不必担心 `inject` 的参数会被压缩掉。所以，我们只需使用普通语法，允许 Angular 直接检查参数名称。

一个更迫切的问题可能是 `inject` 从哪里来。我们是否需要调用另一个函数来让 *它* 传入我们的测试？

答案是“不”。`inject` 是 `angular.mock.inject` 的别名，它由 *angular-mocks* 模块提供。此模块将 `inject` 添加到全局命名空间，特别是为了让我们能够编写我们所见过的代码。

要安装 angular-mocks，我们需要将其添加到我们的 Bowerfile，然后运行 `rake bower:install`。

```
testing/angular-unit-test/shine/Bowerfile
asset 'angular-mocks'
```

安装后，我们需要使用 Sprockets require 指令将其引入到我们的测试代码中。由于我们不希望它出现在生产代码中，我们将把 require 指令添加到 `spec/javascripts/spec_helper.js`（而不是 `app/assets/javascripts/application.js`）。请注意，angular-mocks 需要在其他 Angular 模块引入*之后*被引入，因此我们将在引入 `application.js`（它将我们的生产 JavaScript 带入测试）之后添加 require 指令：

```javascript
testing/angular-unit-test/shine/spec/javascripts/spec_helper.js
//= require application
//= require angular-mocks
```

完成此操作后，我们对 `inject` 的调用将按描述工作。下一个问题是在哪里调用它？Jasmine 提供了一个名为 `beforeEach` 的函数，其工作方式类似于 RSpec 中的 `before`。我们还需要在 `beforeEach` 块中调用 `module("customers")`，以便我们的应用始终被加载。

最后，我们希望持有对我们的 scope 和 controller 的引用，以便在测试中使用它们。为此，我们将在 `beforeEach` 函数*外*声明 `scope` 和 `controller`。这意味着我们的设置代码将如下所示：

```javascript
testing/angular-unit-test/shine/spec/javascripts/controllers/customer_search_controller_spec.js
describe("CustomerSearchController", function() {
  describe("Initialization", function() {

    var scope       = null,
        controller  = null;

    beforeEach(module("customers"));

    beforeEach(inject(function ($controller, $rootScope) {
      scope      = $rootScope.$new();
      controller = $controller("CustomerSearchController", {
        $scope: scope
      });
    }));

    // 测试代码放在这里...

  });
});
```

测试文件本身没有特定的存放位置，因此我们默认使用基于我们的 Angular 应用名称（customers_app）在 `spec/javascripts` 内创建一个目录，并在其中为组件类型（controllers）创建一个子目录。此外，我们使用 Rails 的约定（将类名转换为下划线形式，例如 `customer_search_controller_spec.rb`）来命名文件。Angular、Jasmine 和 Teaspoon 完全不在意这一点，所以你可以使用任何对你有意义的命名方式。

现在我们已经设置好了一切，正如承诺的那样，编写测试非常简单。

对于这个测试，我们将断言 `$scope.customers` 的初始值是空数组。你可能会觉得应该这样编写测试：

```javascript
it("defaults to an empty customer list", function() {
  expect(scope.customers).toBe([]);
});
```

这将失败，并给出一个“非常有帮助”的错误信息：

```
$ bundle exec rake teaspoon
Teaspoon running default suite at http://127.0.0.1:65305/teaspoon/default
F.

Failures:

  1) CustomerSearchController Initialization defaults to an empty customer list
     Failure/Error: Expected [  ] to be [  ].

Finished in 0.01700 seconds
2 examples, 1 failure
```

我不知道你怎么想，但 `[]` 和 `[]` 看起来确实相等，所以这是怎么回事？问题在于 `toBe` 期望被测试的两个对象是*完全相同的对象*，而不仅仅是两个具有相同值的对象。

虽然对于这个特定的测试来说，这个问题不大——我们可以检查 `scope.customers` 的长度是否为 0——但我们稍后会编写另一个测试，期望 `scope.customers` 中包含数据。不幸的是，Jasmine 没有提供比较数组和对象内部值的匹配器。但是，与 RSpec 非常类似，Jasmine 允许我们创建自定义匹配器。此外，Angular 提供了 `angular.equals` 函数，它可以进行我们需要的比较，因此我们所需要做的就是使用 `angular.equals` 创建一个自定义的 Jasmine 匹配器。

在 Jasmine 中添加自定义匹配器有点复杂（请参阅文档获取详细的演练），但这不是我们在本书中会经常做的事情，所以我们不必担心细节。我们需要做的只是将此代码添加到 `spec/javascripts/spec_helper.js` 的末尾：

```javascript
testing/angular-unit-test/shine/spec/javascripts/spec_helper.js
beforeEach(function(){
  jasmine.addMatchers({
    toEqualData: function(util,customEqualityTesters) {
      return {
        compare: function(actual,expected) {
          var result = {};
          result.pass = angular.equals(actual, expected);
          return result;
        }
      };
    }
  });
});
```



我们已经突出了匹配器的核心部分，即调用 `angular.equals`。Jasmine 会查看返回结果对象的 `pass` 属性是 `true` 还是 `false`。我们现在可以像这样编写我们的测试：

```javascript
describe("CustomerSearchController", function() {
  describe("Initialization", function() {

    // 先前的设置代码...

    it("defaults to an empty customer list", function() {
      expect(scope.customers).toEqualData([]);
    });
  });
});
```

然后，我们的测试通过了！

```
$ bundle exec rake teaspoon
Starting the Teaspoon server...
Puma 2.11.1 starting...
* Min threads: 0, max threads: 16
* Environment: test
* Listening on tcp://0.0.0.0:65382
Teaspoon running default suite at http://127.0.0.1:65382/teaspoon/default
..
Finished in 0.02500 seconds
2 examples, 0 failures
```

尽管设置过程有些繁琐，但我们真正的测试——最重要的代码——是直接且易读的。接下来，让我们为搜索功能编写一个测试。我们想看到调用 `search` 时传入一个关键词会发出一个 Ajax 请求，并将结果填充到 `$scope.customers` 中。因为这是一个单元测试，我们需要模拟对服务器的 HTTP 调用。

##### 在单元测试中模拟 Ajax 调用

你可能还记得，为了发起 Ajax 调用，我们将 `$http` 注入到了 Angular 控制器中。我们可以传入自己实现的 `$http`——就像我们处理 `$scope` 那样——但这将需要大量工作。`$http` 包含了大量功能，我们需要在我们的测试对象中模拟这些功能，以确保控制器在从测试中执行时能够正常工作。作为替代，`angular-mocks` 提供了一个仅用于测试的 `$httpBackend` 版本，这正是 `$http` 底层使用的东西。

模拟版本的 `$httpBackend`<sup>21</sup> 让我们可以指定可能会发生哪些 Ajax 请求，并控制返回什么内容。函数 `when` 可用于配置一个 HTTP 调用，而函数 `respond` 控制响应内容：

```javascript
describe("Fetching Search Results", function() {
    beforeEach(module("customers"));

    beforeEach(function() {
        httpBackend.when('GET','/customers.json?keywords=bob&page=0').
                    respond(serverResults);
    });
});
```

和之前一样，我们需要 Angular 将 `$httpBackend` 注入到我们的测试代码中，以便我们能获取它的引用。我们通过在设置控制器时将 `$httpBackend` 添加到 `inject` 调用中来实现这一点。同时进行修改时，我们也会用从服务器传回的模拟结果来填充 `serverResults`。

```javascript
describe("Fetching Search Results", function() {
    var scope          = null,
        controller     = null,
        httpBackend    = null,
        serverResults  = [
            {
                id: 123,
                first_name: "Bob",
                last_name: "Jones",
                email: "bjones@foo.net",
                username: "jonesy"
            },
            {
                id: 456,
                first_name: "Bob",
                last_name: "Johnsons",
                email: "johnboy@bar.info",
                username: "bobbyj"
            }
        ];

    beforeEach(inject(function ($controller, $rootScope, $httpBackend) {
        scope          = $rootScope.$new();
        httpBackend    = $httpBackend;
        controller     = $controller("CustomerSearchController", {
            $scope: scope
        });
    }));
});
```

> 21. https://docs.angularjs.org/api/ngMock/service/$httpBackend

有了这些设置，我们现在可以编写测试了。我们需要做的就是调用 `scope.search`，然后检查 `scope.customers` 是否包含了正确的数据。唯一的麻烦在于 JavaScript 中的 HTTP 调用是异步的。因此，我们需要一种方式来告诉 `$httpBackend` 调用我们在控制器中注册的回调函数。我们可以使用 `flush` 函数来做到这一点。

我们的测试如下：

```javascript
// 先前的设置代码
it("populates the customer list with the results", function() {
  scope.search("bob");
  httpBackend.flush();
  expect(scope.customers).toEqualData(serverResults);
});
});
```

如果我们再次运行测试，可以看到我们的新测试通过了。

```
$ bundle exec rake teaspoon
Starting the Teaspoon server...
Puma 2.11.1 starting...
* Min threads: 0, max threads: 16
* Environment: test
* Listening on tcp://0.0.0.0:49187
Teaspoon running default suite at http://127.0.0.1:49187/teaspoon/default
...
Finished in 0.02400 seconds
3 examples, 0 failures
```

有了这些基础构件，我们可以测试各种各样的服务器交互。`respond` 函数非常灵活，允许我们模拟不同的响应，包括服务器错误。如果你还记得，我们的错误处理代码会弹出一个 JavaScript 警告框。虽然这算不上是最佳的用户体验，但它 (a) 足够用了，并且 (b) 是我们代码目前的做法。如果我们能测试这一点就更理想了。在下一节中，我们将学习如何使用测试间谍来实现这一点。

##### 使用间谍测试浏览器提供的功能

如果你为 Rails 应用编写过很多测试，你肯定使用过（或至少听说过）模拟对象。模拟对象是真实对象的替身，用于测试隔离。我们在上一节使用的 `$httpBackend` 变量就是一个例子。我们不希望测试进行真正的 HTTP 调用；我们可以假设 Angular 的 `$http` 服务工作正常，只专注于我们自己的代码。

Jasmine 提供了一种称为*测试间谍*的模拟对象形式，它允许我们记录与一个对象的交互，并稍后检查这些交互。当我们想测试一个函数的行为（相对于其返回值）时，这非常合适。

我们的客户搜索错误处理代码提供了一个示例。

```javascript
}).error(
    function(data,status,headers,config) {
        alert("There was a problem: " + status);
    });
```

这里，我们用特定的消息调用了 `alert`。因为 `alert` 会弹出一个对话框，而我们的单元测试并非在真实浏览器中运行，所以我们想*监视* `window`（`alert` 所定义的全局作用域），并验证当出现错误时，`window.alert` 是否被调用并传入了我们期望的消息。

要测试这一点，我们需要配置 `$httpBackend` 返回一个错误，而不是客户列表。我们还需要告诉 Jasmine 开始*监视 window 的 alert 函数*，方法是使用 `spyOn` 函数。`spyOn` 接受两个参数：要监视的对象和要监视的函数。Jasmine 会捕获对该函数在被监视对象上进行的任何调用，允许我们稍后检查该函数是否被调用以及传递了哪些参数。

```javascript
describe("Error Handling", function() {

    // 与上一个测试相同的设置...

    beforeEach(function() {
        httpBackend.when('GET','/customers.json?keywords=bob&page=0').
                    respond(500,'Internal Server Error');
        spyOn(window, "alert");
    });
});
```

`respond` 函数的参数非常灵活。之前，我们将一个对象作为第一个参数传递。在这种情况下，`$httpBackend` 将其解释为 HTTP 200 响应，将给定的对象作为 JSON 返回。这里，我们使用了一个数字——500——它被解释为一个 HTTP 状态码。这应该会触发我们控制器中搜索函数的错误回调。

为了验证这一点，我们想要断言我们的客户列表仍然是空的*并且* `window.alert` 被调用时传入了 “There was a problem: 500” 字符串。我们可以使用匹配器 `toHaveBeenCalledWith` 来测试后者，它断言给定的函数被调用了，并且是用特定的参数调用的。



testing/angular-unit-test/shine/spec/javascript .../p/controllers/customer_search_controller_spec.js
it("在错误时提醒用户", function() {
  scope.search("bob");
  httpBackend.flush();
  expect(scope.customers).toEqualData([]);
  expect(window.alert).toHaveBeenCalledWith(
    "There was a problem: 500");
});

运行我们的测试，我们可以看到它通过了。

```
$ bundle exec rake teaspoon
Starting the Teaspoon server...
Puma 2.11.1 starting...
* Min threads: 0, max threads: 16
* Environment: test
* Listening on tcp://0.0.0.0:64968
Teaspoon running default suite at http://127.0.0.1:64968/teaspoon/default
....
Finished in 0.02400 seconds
4 examples, 0 failures
```

为了完整性，我们来让它失败，预期一个不同的消息。

```
it("在错误时提醒用户", function() {
  scope.search("bob");
  httpBackend.flush();
  expect(scope.customers).toEqualData([]);
  expect(window.alert).toHaveBeenCalledWith("OH NOES! 500");
});
```

```
$ bundle exec rake teaspoon
Teaspoon running default suite at http://127.0.0.1:64993/teaspoon/default
..F.
Failures:
  1) CustomerSearchController Error Handling alerts the user on an error
     Failure/Error: Expected spy alert to have been called with
       [ 'OH NOES!' ]
     but actual calls were
       [ 'There was a problem: 500' ]

Finished in 0.04000 seconds
4 examples, 1 failure
```

你现在已经了解了如何在 Rails 应用中使用 Teaspoon 和 Jasmine 设置单元测试运行。你学会了如何为你的 Angular 代码编写单元测试，包括使用 Angular 提供的一些模拟对象。最后，你看到了如何使用 Jasmine 的测试间谍来断言你的代码是否调用了你预期的外部函数。这些是编写前端代码测试所需的基石。

## 下一章：全面提升

你在本章中学习了大量关于测试 Rails 应用程序在技术栈每一层的知识。现在我们能够测试从数据库约束、JavaScript 函数到端到端用户交互的任何内容，我们准备好继续学习更复杂的特性了。

现在是时候全面提升我们了。在接下来的几章中，我们将构建一个复杂的客户详情视图。这将是学习如何使用 Bootstrap 设计密集型用户界面、用 Angular 处理多个数据源以及在 Postgres 内部优化复杂查询的好机会。但首先，我们需要通过学习 Angular 的路由和导航服务，将我们简单的搜索屏幕变成一个*单页应用*。

![](img/b4e857d1863b7452330f13fed81e7cd5_141_0.png)

## 第 7 章
使用 Angular 的路由器创建单页应用

此时，我们开始感到自信了。我们尝试了 Postgres 的一些强大功能，使用 Bootstrap 快速制作了漂亮的屏幕，并且借助 Angular 在不需要大量代码的情况下创建了动态用户界面。我们还为每一部分都编写了坚如磐石的测试。现在，是时候更上一层楼了。

在本章中，我们将使用 Angular 的路由器将我们简单的客户搜索功能转变为一个功能齐全的*单页应用*，并在浏览器内引导用户在页面间导航。你将学习如何像我们在 Rails 中做的那样，在不同的模板中管理你的 Angular 视图，并让它们与资源管道良好协作。

我们将实现一个在未来几章中将要构建的功能的第一部分。这个功能是客户信息的详细视图，它包含的数据比我们在结果页面看到的更多，并且需要从许多不同的数据源拉取数据，所有这些都可以在一个屏幕上查看，如[第 120 页的截图](the screenshot on page 120)所示。

# 第 7 章。使用 Angular 的路由器创建单页应用 • 120

![](img/b4e857d1863b7452330f13fed81e7cd5_142_0.png)

首先，我们将把现有的 Angular 应用转变为一个*单页应用*，允许从搜索结果导航到详细视图（该视图最初将只是基础版本）。

![](img/b4e857d1863b7452330f13fed81e7cd5_142_1.png)

这样做将演示如何使用 Angular 的路由器（它是任何 Angular 应用的核心）以及一些用于导航和 URL 解析的 Angular 服务。你还将学习如何使用资源管道提供 Angular 模板。完成之后，我们可以向 Angular 应用添加第二个视图，并设置搜索结果和初步的详细视图之间的导航。

首先，让我们设置路由器。

#### 使用 Angular 的路由器进行用户导航

与 Rails 类似，Angular 也支持通过 URL 进行导航。由于 Angular 的设计理念基于灵活性，Angular 应用不一定必须使用路由器，尽管在大多数情况下你会使用，并且会从一开始就设置它。我们最初没有设置，只是为了保持对 Angular 的介绍尽可能简单，并减少你需要吸收的新概念数量。

现在，我们需要将现有的 Angular 应用转换为使用路由器。

目前，我们的 Angular 应用硬编码了视图和控制器。视图是通过将所有 HTML 放在 `<article ng-app='customers'>` 中来硬编码的。控制器是通过使用 ng-controller 指令来硬编码的。我们将使用路由器来打破这种硬编码。

为了完成这个任务，我们将做三件事。首先，安装提供路由器本身的 *angular-route* 模块。接下来，我们将配置它，设置一个与当前匹配的路由——单个斜杠 (/) 应该渲染客户搜索视图。最后，我们将现有的视图代码提取到一个独立的模板中，这将需要使用一个名为 *angular-rails-templates* 的 Rails 插件来帮助进行资源管道集成。

##### 安装 Angular 的路由器

由于 Angular 高度可配置和灵活，默认情况下没有安装路由器。相反，我们需要安装 *angular-route* 模块，我们可以通过将其添加到 Bowerfile 并运行 `rake bower:install` 来完成。

```
complex-views/setup-angular-router/shine/Bowerfile
asset 'angular-route'
```

我们需要通过将其添加到 app/assets/javascripts/application.js 将其引入资源管道。

```
complex-views/setup-angular-router/shine/app/assets/javascripts/application.js
//= require angular
//= require angular-route
```

尽管我们已经安装了 angular-route 并配置它可通过资源管道使用，但我们的 Angular 应用不会立即能够开始使用它。我们的 Angular 应用需要显式地将该模块作为依赖项引入。这更多的是 Angular 的可配置性和灵活性——尽管大多数应用会使用 Angular 的路由器，但并非*所有*应用都会使用，因此 Angular 希望我们主动选择使用路由器。

每个 Angular 应用在声明时都有一个依赖模块列表。如果你记得，当我们使用 angular.module 声明应用时，第二个参数是一个空数组：

```
var app = angular.module('customers',[]);
```

那个参数就是我们应用的依赖模块列表。它目前是空的，因为除了 Angular 提供的之外，我们不需要任何东西。现在，我们需要将 angular-route 添加到这个数组中。

不幸的是，这并不像将 "angular-route" 添加到数组中那么简单。在 Angular 中，用于声明依赖项的模块名称不必与我们下载的模块名称相同。对于官方提供的 Angular 模块，不幸的是情况就是这样。

按照惯例，Angular 模块在代码中使用的名称可以通过将 angular- 替换为 ng 并将剩余的模块名称转换为驼峰式命名法来推导。这意味着 angular-route 变为 ngRoute，因此 "ngRoute" 是要添加到我们依赖项列表中的字符串。

```
var app = angular.module(
  'customers',
  [
    'ngRoute'
  ]
);
```

现在我们已经安装了 angular-route，下一步是使用路由器配置单个路由。

##### 配置路由器

从高层次来看，配置 Angular 的路由器类似于向 Rails 的 config/routes.rb 添加路由。但可以认为 Angular 的路由器在抽象层次上更低一级。Rails 处理资源和动作，并推导出控制器、URL 和视图的名称。Angular 的路由器直接在那个层面上处理，要求你将 URL 映射到控制器和视图。

我们应用目前使用的路由实际上是 /，即使我们没有在任何地方设置它。如果你期望我说我们的 Angular 应用使用的是路由 /customers，那么在混淆 Angular 路由和 Rails 路由方面，你并不孤单。

当在 Rails 中谈论 Angular 应用时，有三个路由在起作用：

+   - 用户在浏览器中看到的完整 URL。在我们的开发环境中，它是 http://localhost:3000/customers。



#### 将现有视图转换为 Angular 模板

要使用 angular-route 配置路由，我们需要访问 `$routeProvider` 对象。该对象有一个名为 `when` 的函数，允许我们为给定的 URL 配置相应的控制器和模板。

就像我们 Angular 应用中的 `$http` 和 `$scope`，以及我们测试中的 `$controller` 一样，我们需要安排 Angular 将 `$routeProvider` 传递给我们定义的一个函数，以便我们可以在其上调用函数。Angular 应用提供了一个 `config` 函数，它正是用于此目的。

在 `app/assets/javascripts/customers_app.js` 中，您会记得我们将 Angular 应用赋值给了变量 `app`。然后我们可以在 `app` 上调用 `config`，传递一个类似于我们在[创建第一个 Angular 控制器](#)（第 67 页）中定义控制器时使用的数组。该数组有两个元素。第一个是字符串 `"$routeProvider"`，这是 Angular 在其内部注册表中存储 `$routeProvider` 对象时使用的名称。第二个是我们的函数，该函数将接收实际的 `$routeProvider` 作为参数。

```
complex-views/setup-angular-router/shine/app/assets/javascripts/customers_app.js
app.config([
    "$routeProvider",
    function($routeProvider) {

        // 在此处配置我们的路由...

    }
]);
```

随着您更多地使用 Angular，您会发现组件的大部分设置和配置都发生在您传递给 `config` 的函数内部。该函数是您在 Angular 应用启动之前设置任何所需内容的通用位置。

现在我们已经配置了我们的函数以接收 `$routeProvider`，我们将告诉它我们希望为 URL `/` 使用控制器 `CustomerSearchController`。我们还需要给它一个视图模板，因此我们将使用名称 `"customer_search.html"`（稍后我们将用视图代码填充它）。我们可以使用 `when` 函数注册此路由。

```
complex-views/setup-angular-router/shine/app/assets/javascripts/customers_app.js
app.config([
        "$routeProvider",
    function($routeProvider) {

        $routeProvider.when("/", {
            controller: "CustomerSearchController",
            templateUrl: "customer_search.html"
        });
    }
]);
```

我们几乎完成了。最后一步是将我们的视图模板代码从 `app/views/customers/index.html.erb` 移动到我们的路由配置中指定的文件 `customer_search.html`。为了做到*这一点*，我们需要知道该文件放在哪里，以及 Angular 在运行时将如何访问它。这需要配置资产管道以提供 Angular 模板。

#### 从资产管道提供 Angular 模板

根据我们配置路由的方式，Angular 将向服务器请求文件 `/customer_search.html`，这将导致 404 错误。我们可以将视图文件放在 `public` 中，但大多数 Rails 部署不会从该目录提供静态资源，而是更倾向于从 CDN 或 Web 服务器提供。理想情况下，我们希望我们的模板与所有其他资产一样被管理——通过资产管道。

这是一个 HTML 文件的事实带来了一些挑战，特别是如果我们使用 CDN。因为我们的资产将从与 Rails 应用程序不同的服务器和域提供服务，大多数浏览器不会允许 Angular 在未配置 CDN 服务器进行跨源资源共享（CORS）的情况下获取 HTML 文件。这可能很复杂，调试也困难。

相反，我们将安排将我们的模板编译成 JavaScript，这样它们将被打包在应用程序的资源包中，就像我们所有其他 JavaScript 一样。我们可以使用 Rails 插件 *angular-rails-templates* 来做到这一点。这个 gem 将处理我们 HTML 模板的编译以及 Angular 内部必要的配置，以使一切正常工作。

首先，我们将 angular-rails-templates 添加到 Gemfile：

```
complex-views/setup-angular-router/shine/Gemfile
gem "angular-rails-templates"
gem "sprockets", "~> 2.0"
```

> Sprockets 与 angular-rails-templates 的兼容性
您会注意到我们将 Sprockets 固定在了 2.x 版本。Sprockets 是资产管道的基础，而 3.x 版本的更改会破坏 angular-rails-templates。目前，没有解决方法；但是，Sprockets 2.x 对于我们的使用来说完全没问题。在 Gemfile 中指定它可以确保我们获得兼容的版本。请注意，在做出此更改后，您可能需要运行 `bundle update`，以便 Bundler 更新所有依赖的 gem。

通过 `bundle install` 安装后，我们需要将其添加到 `app/assets/javascripts/application.js`。angular-rails-templates 假设我们的 HTML 模板位于 `app/assets/javascripts/templates`，并要求我们也将该目录添加到应用程序的 JavaScript 资源包中。

```
complex-views/setup-angular-router/shine/app/assets/javascripts/application.js
//= require angular-route
//= require angular-rails-templates
//= require_tree ./templates
//= require_tree .
```

`app/assets/javascripts/templates` 作为模板的位置似乎有些奇怪。angular-rails-templates 允许您配置此位置，但在学习新事物时，通常坚持使用默认值更容易。所以，即使感觉不是正确的地方，我们现在还是坚持使用它。

随 angular-rails-templates 附带的 JavaScript 代码是一个 Angular 模块，我们的 Angular 应用必须依赖它（就像它必须依赖路由器一样）。包含的模块名称是 `templates`，因此我们需要像这样修改 Angular 应用的依赖项：

```
complex-views/setup-angular-router/shine/app/assets/javascripts/customers_app.js
var app = angular.module(
  'customers',
  [
    'ngRoute',
    'templates'
  ]
);
```

通过该配置，我们可以将最外层 `<article>` 标签内的所有标记移动到 `app/assets/javascripts/templates/customer_search.html` 中。我们还将从 `app/views/customers/index.html.erb` 中移除 `ng-controller` 的使用。最后，我们需要在那里添加一个带有 `ng-view` 指令的 HTML 元素。这允许 Angular 知道将视图放在哪里。最终，`app/views/customers/index.html.erb` 将如下所示：

```
complex-views/setup-angular-router/shine/app/views/customers/index.html.erb
<article ng-app="customers">
  <div ng-view></div>
</article>
```

我们还需要移除用于分页控件的 Rails 部分模板的使用，因为 Rails 部分模板在 Angular 内部无法工作。我们可以通过简单地内联标记来做到这一点，如下所示：

```
<section class="search-results" ng-if="customers.length > 0">
  <header>
    <h1 class="h3">Results</h1>
  </header>
  <nav>
    <ul class="pager">
      <li class="previous">
        <a href="" ng-click="previousPage()">&larr; Previous</a>
      </li>
      <li class="next">
        <a href="" ng-click="nextPage()">Next &rarr;</a>
      </li>
    </ul>
  </nav>

  <!-- 其余标记 -->

  <nav>
    <ul class="pager">
      <li class="previous">
        <a href="" ng-click="previousPage()">&larr; Previous</a>
      </li>
      <li class="next">
        <a href="" ng-click="nextPage()">Next &rarr;</a>
      </li>
    </ul>
  </nav>
</section>
```

所有这些配置完成后，Shine 应该以与之前相同的方式工作。我们可以通过运行测试套件并验证没有东西被破坏来验证这一点。

```
$ bundle exec rake
Randomized with seed 46987
.......................
Finished in 6.4 seconds (files took 2.59 seconds to load)
26 examples, 0 failures
$ bundle exec rake teaspoon
Teaspoon running default suite at http://127.0.0.1:50159/teaspoon/default
....
Finished in 0.03000 seconds
4 examples, 0 failures
```

现在我们已经将 Angular 应用重构为使用路由器，我们可以轻松地添加详细视图以及必要的链接，以允许用户导航到它。

#### 向我们的 Angular 应用添加第二个视图和控制器

现在我们已经安装并配置了 Angular 的路由器，我们可以添加详细视图了。在本节中，我们将设置从现有搜索结果视图到详细视图的一些导航，该视图最初将只是一个基础视图，用于验证导航和后端是否正常工作。

我们的初始后端将只是以最小的方式暴露我们已有的数据。我们只是想让导航工作，所以我们不想陷入 UI 设计或复杂的后端集成中——我们将在后面的章节中看到这些。

为了制作我们的基础视图，我们需要做三件事：添加到一个使用新视图和控制器的新路由的导航，设计视图的基础版本，并让其控制器对 Rails 进行 Ajax 调用以获取客户详细信息。

#### 从一个视图导航到另一个视图

在 Rails 中，我们使用像 `link_to` 这样的帮助器来创建导航，它在 HTML 中创建一个 `a` 元素。我们给 `link_to` 一个参数，该参数通常是调用您希望用户导航到的路由的 Rails URL 帮助器的结果——例如，`customers_path`。在 Angular 中，这有点不同。

Angular 视图的设计更像用户界面而非文档，因此要将用户从一个路由链接到另一个路由，我们将元素上的点击操作绑定到一个函数。我们在[第 5 章，使用 AngularJS 构建动态 UI](/)（第 61 页）中看到了类似的内容，当时我们使用 `ng-change` 指令在文本字段的 change 事件和控制器的搜索方法之间创建了绑定。



这里，我们将在每个搜索结果上添加一个新按钮，并使用 `ng-click` 指令。该指令将绑定到函数 `viewDetails`，该函数将处理导航。首先，让我们看看它的样子，然后我们将了解如何实现 `viewDetails`，最后再添加我们的新路由。

##### 添加导航按钮

我们希望导航到详细视图的按钮命名为 *查看详情*，并显示在搜索结果列表视图组件的右下角。我们可以使用 Bootstrap 提供的 `pull-right` 类来实现这一点，就像我们处理 `最后登录` 字段时一样。

```
complex-views/navigation-to-new-view/shine/app/assets/javascripts/templates/customer_search.html
<ol class="list-group">
  <li class="list-group-item clearfix"
      ng-repeat="customer in customers">
    <div class="pull-right">
      <button class="btn btn-small btn-primary"
              ng-click="viewDetails(customer)">
        View Details...
      </button>
    </div>
    <h4>{{ customer.email }}</h4>
  </li>
</ol>
```

现在搜索结果包含一个按钮，允许查看客户详情：

![](img/b4e857d1863b7452330f13fed81e7cd5_150_0.png)

注意，我们需要将按钮放在电子邮件*之前*，这样电子邮件就会流向按钮的左侧（因为 `pull-right` 就是这样做的）。还要注意，`ng-click` 的值包含了对 `viewDetails` 的调用，包括参数 `customer`。当我们点击按钮时，Angular 会根据我们点击的结果，将正确的客户传递给我们的函数。

现在，我们将了解如何通过使用 Angular 服务将用户导航到不同的路由来实现 viewDetails。

##### 在路由之间导航

Angular 有一个名为 $location 的服务，它允许我们更改用户正在使用的路由。它有一个函数 path，该函数接受一个参数，即我们希望用户导航到的新路由。

与 Rails 不同，Rails 的视图最终将路由嵌入在 HTML 属性中，Angular 在用户操作和路由之间有一个间接层，即我们赋予 ng-click 的函数。这会导致代码量稍多一些，但能更好地将视图与响应用户操作的代码分离。

与我们见过的其他 Angular 服务（如 $http）一样，可以通过在参数列表中放置字符串 "$location" 并在列表末尾添加一个参数，将 $location 传递给我们的控制器函数（请参阅[第 67 页的创建我们的第一个 Angular 控制器](http://localhost)以复习此参数列表的工作原理）。

```
complex-views/navigation-to-new-view/shine/app/assets/javascripts/customers_app.js
app.controller("CustomerSearchController", [
              '$scope','$http','$location',
    function($scope , $http , $location) {

        // 控制器的其余部分....
    }]);
```

现在，通过传入 $location 服务，我们可以使用它将用户路由到新的视图。

#### 使用 $location 服务进行路由

正如我们提到的，$location 上的 path 函数是我们可以用来路由用户的函数。path 接受一个字符串参数，表示我们想要路由到的路径。由于 Angular 的灵活性，我们可以使用任何我们想要的路径。

由于我们正在获取单个客户的详细视图，路径中应包含客户 ID，以便我们稍后编写的控制器可以从 URL 中提取该 ID（就像我们在 Rails 中所做的那样），并请求正确客户的详情。在 Rails 中，我们将使用 URL /customers/1234 来查看 ID 为 1234 的客户的详细视图。

请记住，我们 Angular 应用程序的 Rails 部分 URL 是 /customers/。这就是为什么我们客户搜索的路由只是 /——我们的 Angular 应用程序只关于客户。额外的 /customers 是多余的。将用户路由到 Angular 路由 /customers/1234 毫无意义，因为用户浏览器中的 URL 将是 http://localhost:3000/customers#/customers/1234。所以，让我们使用 /1234 作为详细视图的路由。

考虑到这一点，viewDetails 的实现将只是像这样使用客户 ID 创建 URL：

```
complex-views/navigation-to-new-view/shine/app/assets/javascripts/customers_app.js
$scope.viewDetails = function(customer) {
  $location.path("/" + customer.id);
}
```

为了使这个 URL 实际将用户路由到某处，当我们将其传递给 path 时，我们需要配置路由（类似于我们在 config/routes.rb 中配置 Rails 路由的方式）。就像在 Rails 中一样，Angular 路由可以包含动态信息。Angular 甚至使用相同的字符串格式——:id。因此，我们详细视图的路由将是 /:id，并且我们将使用一个新的、尚未编写的控制器，名为 CustomerDetailController。

```
complex-views/navigation-to-new-view/shine/app/assets/javascripts/customers_app.js
app.config([
  "$routeProvider",
  function($routeProvider) {
    $routeProvider.when("/", {
      controller: "CustomerSearchController",
      templateUrl: "customer_search.html"
    }).when("/:id",{
      controller: "CustomerDetailController",
      templateUrl: "customer_detail.html"
    });
  }
]);
```

现在，当我们点击其中一个搜索结果上的“查看详情”按钮（例如客户 1234）时，Angular 将把用户的路由设置为 /1234（请记住，这会导致完整的 URL 为 http://localhost:3000/customers#/1234）。设置该路由将导致路由器显示 app/assets/javascripts/templates/customer_detail.html 中的视图，并使用控制器 CustomerDetailController。

由于两者都尚不存在，如果您在浏览器中打开 JavaScript 控制台，您将看到一个错误。在下一节中，我们将创建它们。

#### 创建和渲染基本视图

为了闭环导航和路由，我们只想创建一个关于我们所拥有的客户数据的最基本的视图。我们将在下一节中设计完整的详细视图，然后在下一章中学习如何检索它所需的数据。目前，我们只显示我们拥有的数据。

为此，我们需要创建视图标记本身，然后创建一个新的控制器以向服务器发出适当的 Ajax 调用。

##### 创建视图标记

根据我们对该路由的配置，视图标记应位于 app/assets/javascripts/templates/customer_detail.html 中。由于我们将在下一节中重新设计此视图，我们只需要一些内容来显示其中的动态数据。因此，我们将把我们客户上的每个字段放在适当的 h 标签中。

```
complex-views/navigation-to-new-view/shine/app/assets/javascripts/templates/customer_detail.html
<article class="customer-details">
  <h1>Customer {{customer.id}}</h1>
  <h2>{{customer.first_name}} {{customer.last_name}}</h2>
  <h3>{{customer.email}}</h3>
  <h4>{{customer.username}}</h4>
  <h5>
    <small class="text-uppercase">Joined</small>
    {{customer.created_at | date}}
  </h5>
</article>
```

根据这种视图的编写方式，它期望一个名为 customer 的对象从控制器暴露在作用域上。让我们先创建控制器，然后向服务器发出 Ajax 调用以填充 $scope.customer。

##### 创建控制器

我们的控制器最终需要向我们的 Rails 后端发出 Ajax 调用，为此，它需要从路由中提取客户 ID。Angular 提供了一个名为 $routeParams 的服务，可以做到这一点。由于我们将发出 Ajax 调用，我们知道我们还需要 $http 服务，因此我们将像创建 CustomerSearchController 一样创建我们的新控制器，使其接受这些参数。

```
complex-views/navigation-to-new-view/shine/app/assets/javascripts/customers_app.js
app.controller("CustomerDetailController", [
  "$scope", "$http", "$routeParams",
  function($scope , $http , $routeParams) {
    // 发出 Ajax 调用并设置 $scope.customer...
  }
]);
```

我们的控制器已准备好实现。

##### 实现详细视图的控制器

为了实现控制器，我们需要完善 CustomerDetailController 的函数，使其向我们的 Rails 应用程序发出 Ajax 调用，然后我们需要实现 Rails 端。

由于我们知道如何为控制器编写单元测试，让我们使用测试驱动开发 (TDD) 来驱动此测试。这将展示 CustomerDetailController 和 CustomerSearchController 之间的一个区别，即 CustomerDetailController 在加载时发出 Ajax 调用，而不是在用户发起操作时发出。

首先，我们将设置与我们之前看到的相同的样板。这主要是声明测试中需要的变量，但我们也将创建我们假装从后端发送到控制器的测试客户。

```
complex-views/navigation-to-new-view/shine/spec ... p/controllers/customer_detail_controller_spec.js
describe("CustomerDetailController", function() {
    describe("Initialization", function() {
        var scope        = null,
            controller   = null,
            id           = 42,
            httpBackend  = null,
            customer     = {
                id: id,
                first_name: "Bob",
                last_name: "Jones",
                username: "bob.jones",
                email: "bobbyj@somewhere.net",
                created_at: "2014-01-03T11:12:34"
            };

        beforeEach(module("customers"));
```

接下来，我们将设置控制器。这段代码的大部分内容与我们在[第 83 页的第 6 章测试这个全新的代码](...)中看到的相似，但我突出显示了一些不同之处。首先，您会注意到我们在设置中注入了 $routeParams。此服务允许我们的控制器访问路由的动态部分。因此，当我们的路由指示 :id 是路由的一部分时，运行时的值将可从 $routeParams.id 获得。所以，我们在测试中明确设置了这一点。

您还会注意到，我们在调用 $controller *之前*在 httpBackend 上设置了期望值。这是因为调用 $controller 将执行控制器函数，我们希望该函数自动发出 Ajax 调用。因此，我们需要先配置我们期望的调用以及它应该如何响应。



## 第8章 使用Bootstrap网格和组件设计出色的UI

在[第7章 创建单页应用](http://www.it-ebooks.info/)中，我们看到了一个客户详情视图的模型。我们现在将构建这个页面，以学习Bootstrap的真正威力——它的网格。我们还将探讨Bootstrap提供的众多组件，这些组件将使我们能够创建一个精致且视觉吸引力强的用户界面。

我们将分三个部分来讨论这个主题。首先，我会提供一些关于基于网格的设计的背景知识。这将帮助你理解为什么Bootstrap基于网格，以及你如何将任何用户界面分解为网格，从而简化你的工作。接下来，你将使用Bootstrap的网格来轻松布局我在上一章中暗示的客户详情屏幕。最后，你将使用各种Bootstrap组件（如面板和标签）来打磨我们的用户界面。在本章结束时，你将对使用Bootstrap构建用户界面有一个坚实的基础，甚至对自己设计它们会有一点信心。你仍然离成为一个“真正的”网页设计师很远，但你将能够独立完成一些常见、简单的任务。

我们在上一章已经看到了模型，但这里再次展示它，以一个稍微扩展的形式，让你知道我们的目标：

![](img/b4e857d1863b7452330f13fed81e7cd5_159_0.png)

让我们学习网格以及它如何帮助我们创建用户界面。

### 网格：网页设计的基石

我不知道你怎么看，但看到一个像我们将要构建的复杂布局，会让我有点焦虑。这不仅仅是因为CSS可能很难使用，而且如何驾驭这个设计的所有部分也并不立即明了。

就像编程中的功能分解一样，*网格*是我们可以将用户界面分解为更小部分的方式。我们可以专注于设计的每个部分，并依靠网格来保持所有东西在视觉上保持一致。

网格或多或少正如其声音所暗示的——一种沿固定水平和/或垂直轴对齐元素的方法。你可能没有意识到，但你已经在使用网格了。仅仅通过使用Bootstrap的默认样式和表单类，我们在第1章《使用Bootstrap和Devise创建漂亮的登录页面》（以及第4章《创建干净的搜索结果》）中创建的表单就在使用*水平网格*。这意味着每行信息都以特定的方式间隔，使文本和其他元素看起来令人愉悦且有序。

对于这里的视图，我们需要一个垂直网格，它允许我们将内容放置在并排的列中。这将是我们实现所需大部分布局的方式。Bootstrap提供了一组CSS类，允许我们创建网格。在底层，它使用CSS浮动，这可能会很快变得混乱，但Bootstrap的网格将其抽象化了。

Bootstrap的网格有12列。你可以以任何你喜欢的方式组合列以创建更大的列，而不会破坏网格的流动和间距。例如，你可以有一个两列布局，其中第一列占总宽度的25%，为第二列留下75%；或者你可以有三个大小相等的列，每一列占可用宽度的33%。

如果你从行和列的角度思考你的设计，你就可以开始看到网格从我们的设计中浮现出来。你可以看到两个网格单元格，每个占用50%的可用空间，作为我们设计的主列，但你也可以在每个表单中看到一个嵌套的网格。运输地址的城市/州/邮政编码部分可以被认为是一个网格，其中城市占用50%（六个网格单元格），州占用17%（或两个网格单元格），邮政编码占用剩余的33%（或四个网格单元格）。

![](img/b4e857d1863b7452330f13fed81e7cd5_160_0.png)



这意味着，如果我们拥有足够通用的CSS类，可以将内容放入网格单元格，将这些单元格放入行，并在彼此之间嵌套网格，同时设置适当的填充、间距和边距，我们就可以将任何设计分解为一系列网格。

这正是Bootstrap的网格系统将要实现的功能。

### 使用Bootstrap的网格

Bootstrap的网格功能非常强大，特别是如果您之前从未使用过。在本节中，我们将使用Bootstrap的网格来构建视图的布局。正如我们在上一节所看到的，我们的布局从两个等大的网格单元格开始：一个用于客户信息和配送地址，另一个用于账单信息。

首先，我们将创建这些单元格，这将演示启用Bootstrap网格所需的各种CSS类。然后，我们将看到网格如何在其自身内部嵌套，以将客户信息和配送地址布局为网格中的网格。

#### 布局两个主要列

我们设计中最明显的网格是包含两个主要列的网格，每列占据可用空间的一半。为此，我们将在父级div内创建两个嵌套的div标签，并为每个div分配适当的CSS类——由Bootstrap提供——以网格布局将其全部排列（关于为什么使用div，请参阅第141页的侧边栏了解一些细节）。

外部div具有类`row`，告诉Bootstrap我们将在其中放置列。row内部的div具有类`col-md-X`，其中`X`是此特定列应占据的12列中的列数。由于我们想要两个等大的列，我们希望*我们的*每列占据Bootstrap的六个。因此，每个div将获得类`col-md-6`（有关`-md-`的含义，请参阅第237页的“轻松为移动设备设计”）。

我们可以将此标记添加到`app/assets/javascripts/templates/customer_detail.html`，替换掉上一节中的基本标记。

```
<form><div class="row">
    <div class="col-md-6">
        <h1>客户</h1>
    </div>
    <div class="col-md-6">
        <h1>账单信息</h1>
    </div>
</div></form>
```

使用Bootstrap的网格 • 141

> ## 为什么我们有时使用div，有时不使用？
>
> 在HTML5之前，没有太多标准元素可用于描述我们的内容。因此，`div`元素作为一种组织内容的方式而流行起来，特别是为了CSS样式的目标。随着HTML5的出现，出现了更多有意义的元素，例如`article`、`section`、`header`和`footer`。
>
> 因此，W3C建议`div`只在最后手段时使用，当没有其他元素可用时。
>
> 这意味着我们希望在描述内容时使用正确的标签，无论我们追求什么可视化效果。然后我们可以使用`div`标签来实现我们想要的布局。由于`div`在语义上没有意义，它允许任何阅读我们视图模板的人清楚地看到视图的哪些部分用于样式和布局，哪些部分用于组织内容。
>
> 因此，一般经验法则是在需要样式化的元素时使用div，*而不是*作为描述内容的方式。
>
> a. [http://www.w3.org/TR/html5/grouping-content.html#the-div-element](http://www.w3.org/TR/html5/grouping-content.html#the-div-element)

如果您在浏览器中查看此内容，您会看到我们的两个标题并排显示。

![](img/b4e857d1863b7452330f13fed81e7cd5_162_0.png)

现在，让我们处理这些列*内部*的内容。正如我们之前所看到的，我们可以将页面的每个部分视为在此网格内有一个嵌套网格。Bootstrap的网格正是以这种方式工作的。

##### 使用网格中的网格构建表单

Bootstrap的网格不是固定宽度，因此只要您编写`<div class="row">`，Bootstrap就会根据可用空间划分该行中的网格。这是网格系统的一个强大功能。就像我们将复杂对象分解为更小的对象以使代码更易于理解一样，我们可以使用网格将较大的视图分解为较小的视图。

通过将每个页面的组件视为网格，我们可以设计该组件，而不必担心它在页面上的位置。Bootstrap的网格组件将确保它有效。

让我们使用网格为客户信息部分设置样式。从我们的模型中可以看到，我们有三行，第一行有三列。由于第二行和第三行只有一列占据整个行，我们不需要为它们使用网格标记。因此，我们只需要为第一行创建一个网格。

我们将使用在[第1章“使用Bootstrap和Devise创建外观精美的登录页面”第1页](#)中看到的表单类，所以希望这看起来会很熟悉。名字、姓氏和用户名在数据大小上都差不多，所以我们可以为它们创建三个等大的列。因为Bootstrap的网格是12列，我们希望我们的每列占据Bootstrap的四列，所以我们将在每个div上使用类`col-md-4`。

```
<form><div class="row">
    <div class="col-md-6">
      <h1>客户</h1>
      <div class="row">
          <div class="col-md-4">
            <div class="form-group">
              <label class="sr-only" for="first-name">名字</label>
              <input type="text" class="form-control"
                     name="first-name" value="Bob">
            </div>
          </div>
          <div class="col-md-4">
            <div class="form-group">
              <label class="sr-only" for="last-name">姓氏</label>
              <input type="text" class="form-control"
                     name="last-name" value="Jones">
            </div>
          </div>
          <div class="col-md-4">
            <div class="form-group">
              <label class="sr-only" for="username">用户名</label>
              <input type="text" class="form-control"
                     name="username" value="bobert123">
            </div>
          </div>
      </div>
      <div class="form-group">
        <label class="sr-only" for="email">电子邮件</label>
        <input type="text" class="form-control"
               name="email" value="bobbyj@somewhere.net">
      </div>
      <label for="joined">加入日期</label> 12/13/2014
      <h2>配送地址</h2>
```

请注意，我们在不同于`col-md-4`的元素上使用了`form-group`。这在技术上不是必需的，但通常这样做是为了分离关注点。通常，您希望用于网格的类与用于样式的类分开，这样您就可以确保网格不会被样式类弄乱。此外，我们可以稍后添加更多样式，而不必担心网格会如何影响它。如果我们在浏览器中查看我们所做的一切，我们可以看到它看起来相当不错！

![](img/b4e857d1863b7452330f13fed81e7cd5_164_0.png)

到目前为止，我们创建的网格单元格大小都相同。让我们布局页面的配送地址部分，这需要一些网格单元格比其他单元格更大。

#### 使用不同大小的网格单元格

我们视图的主要列以及用户信息都使用了相同大小的网格单元格。这对于地址视图不起作用，因为城市、州和邮政编码的大小都不同。对于信用卡信息视图也不起作用，因为卡号和类型可能很长，但我们仍然需要为（最终）将用户带到支付处理商页面以处理客户卡的按钮留出空间。

在本节中，我们将使用不同的网格大小为这两个视图设置样式。结果将是一个连贯、布局良好的页面，即使网格单元格大小不相同。

首先，我们将从地址开始。

#### 布局地址

在美国典型的地址中，州代码非常短——两个字符——邮政编码通常是五位或九位数字。因此，让我们为城市——通常更长——创建一个列，占据可用空间的一半。在剩余的一半中，我们将给邮政编码剩余空间的三分之二，最后三分之一留给州代码。

这相当于城市占六列，州代码占两列（因为6 ÷ 3等于2），邮政编码占剩余的四列（两行街道地址可以各占一整行，因此我们不需要为它们使用网格标记）。

```
<h2>配送地址</h2>
<div class="form-group">
  <label class="sr-only" for="street-address">
    街道地址
```



#### 布局信用卡信息

信用卡区域包含两个不同部分：卡片信息本身，以及将用户引导至该卡片支付处理页面的按钮。我们将卡片信息分配十二列中的七列，剩余五列用于按钮（这些数值可能看起来有些神秘，它们是通过实验得出的——您可以随意更改它们并观察对布局的影响，确保一行中的所有列总和为12）。

```
<div class="col-md-7">
  <p>
    ****_****_****-1234
    VISA
  </p>
  <p>
    <label>有效期至:</label> 04/19
  </p>
</div>
<div class="col-md-5 text-right">
  <button class="btn btn-lg btn-default">
    查看详情...
  </button>
</div>
```

请注意，我们在按钮上使用了辅助类 `text-right`，使其与网格右对齐，从而与卡片信息区分开来。之前，我们在搜索结果中使用 `pull-right` 实现了这一点。回想起来，您可能会发现为每个结果使用网格比使用浮动布局更成功。幸运的是，自己尝试起来非常容易！

既然我们将所有内容都放置在网格中，可以看到页面开始真正成型了。

![](img/b4e857d1863b7452330f13fed81e7cd5_166_0.png)

Bootstrap 的网格系统可能是其最有用的功能。在我了解网格作为设计工具之前，在我使用像 Bootstrap 这样的工具用 CSS 创建网格之前，设计这样页面会花费我很长时间。根据我所承受的时间压力，我可能会选择一个不同、不那么优化但更容易构建的设计，仅仅因为我创建正确视图的能力受限于我的知识和工具的缺乏。

现在布局已经确定，让我们梳理一下视图，打磨一些粗糙的边缘。

### 使用 Bootstrap 组件增加精致感

我们的视图看起来很不错——当然比没有 Bootstrap 时在相同时间内能实现的效果要好——但它可以更好。例如，标题文本有点过大，视图的三个部分之间没有清晰的区别，而且信用卡信息有点混乱，因为所有文本都使用相同大小和字重的字体。

我们希望区分视图的各个部分，使用户更容易进行视觉导航。如果您浏览 Bootstrap 的文档，可以获得一些关于我们如何实现这一点的灵感。复杂表单的诀窍是允许用户用眼睛导航所有数据。使用 *面板* 组件我们可以取得很大进展，它是一个围绕内容的框，带有页眉和页脚。

#### 使用面板

面板看起来像这样：

![](img/b4e857d1863b7452330f13fed81e7cd5_167_0.png)

可以通过如下标记使用 Bootstrap 创建：

```
<article class="panel panel-primary">
  <header class="panel-heading">
    <h1>面板标题</h1>
  </header>
  <section class="panel-body">
    面板内容
  </section>
  <footer class="panel-footer">
    面板页脚
  </footer>
</article>
```

让我们将屏幕的三个部分各自放入一个面板中。面板可以赋予不同的样式，因此让我们使客户信息面板与其他两个面板的样式不同，使其更加突出。每个面板需要两个类：`panel` 和另一个决定其样式的类。

我们将对客户信息使用 `panel-primary`，其标题将使用反色方案，对其他两个使用 `panel-default`。最后，我们将 *加入时间* 字段移至客户信息面板的页脚内。正如我们将看到的，这个值对用户不可编辑，因此将其移至页脚将强化这一事实。

结果看起来相当不错：

![](img/b4e857d1863b7452330f13fed81e7cd5_168_0.png)

接下来，让我们改进信用卡信息部分。如果我们能让卡片类型与卡号和有效期更加区分开来，将有助于用户快速区分这些信息。我们可以使用 *标签* 来实现这一点。

#### 使用标签突出显示信息

*标签* 是一个 Bootstrap 组件，它在彩色框内渲染文本，采用反色方案（不要与 HTML 元素 `label` 混淆，后者用于在表单中为字段打标签）。与其为每种信用卡类型寻找和下载图像，我们可以简单地将信用卡类型放在一个标签中，它就会很突出。

标签和面板一样，需要两个类：一个 `label` 类，以及一个控制颜色的装饰性类。我们将使用 `label-success`，它将创建一个绿色标签。

```
<div class="col-md-7">
  <p>
    ****-****-****-1234
    <span class="label label-success">VISA</span>
  </p>
  <p>
    <label>有效期至:</label> 04/19
  </p>
</div>
```

仅通过这些标记，信用卡类型就相当突出了。

![](img/b4e857d1863b7452330f13fed81e7cd5_169_0.png)

最后，我们将对字体排版进行一些调整——标题有点太大了。

#### 使用 h 类驯服字体排版

我们视图中的标题都稍大一些，虽然我们的标记在语义上是正确的，但一些子标题比其他子标题更大。此外，掩码后的信用卡号有点太小。

我们可以使用 Bootstrap 提供的 `h` 类来管理标题的大小（这可能看起来很奇怪，但这些类允许我们保持语义正确的元素而不继承它们的视觉大小）。我们也可以将它们应用于环绕信用卡号的 `p` 标签，使其更加突出。

我们稍后将看到完整的标记，但这里有一个我所说内容的示例：

```
<article class="panel panel-default">
  <header class="panel-heading">
    <h2 class="h4">
      账单信息
    </h2>
  </header>
  <!-- ... -->
  <p class="h4">
    ****-****-****-1234
    <span class="label label-success">VISA</span>
  </p>
```

这类事情与其说是科学，不如说是艺术，因此我在这里选择的值代表了我认为正确的外观。Bootstrap 的美妙之处在于，尝试这些东西很容易，无论您做什么，最终看起来都会相当不错，这要归功于支撑所有字体的水平网格。

我们想添加的最后一个润色是区分客户信息部分中的用户名和名字、姓氏。您会注意到在我们的模型中，用户名前面有一个 @ 符号。Bootstrap 使用 *表单附加组件* 可以轻松实现这一点。

#### 表单附加组件

通常，在值前面（或后面）添加一个符号可以为用户提供足够的上下文来理解其含义，而无需使用标签。这在像我们客户详细信息视图这样的密集页面上可能很方便。由于客户信息部分的第一行只是三个大小相等的字符串，因此可能不清楚它们的含义。

如果我们在用户名前添加 @（类似于 Twitter 在推文中提及某人的方式），这可能为用户提供足够的上下文，知道第三个字段是用户名，前两个分别是名字和姓氏。

Bootstrap 提供了 `input-group-addon` 类，可以以令人愉悦的方式完成此操作。我们只需将表单元素包裹在 `input-group` 中，并创建一个带有 `input-group-addon` 类的内部 div，其中包含我们想要前置的文本（您可以将该 div 放在元素后面以附加它）。

```
<div class="input-group">
  <div class="input-group-addon">@</div>
  <input type="text" class="form-control"
         name="username" value="bobert123">
</div>
```

进行了所有这些调整后，[第 150 页的渲染表单](第 150 页)看起来精致而专业，体现了模型的精神。

HTML 标记相当冗长（尤其是因为我们必须大量包裹它以适应本书的边距），所以我们只看到了片段。整个屏幕的标记可以在[附录 1，客户详细信息页面 HTML 完整列表，第 249 页](附录 1，客户详细信息页面 HTML 完整列表，第 249 页)中查看，不过通过下载示例代码来检查它会更容易。<sup>1</sup>

请注意，我们*仍然*没有编写任何 CSS。我们仅使用几个简单的类，结合 Bootstrap 的网格系统，就能够创建一个高度复杂的表单，以清晰易读的方式显示大量数据。

在本章中，我们看到了 Bootstrap 的几个新特性，特别是其网格系统，还看到一些允许我们润色 UI 的 UI 组件。

- 1. [https://pragprog.com/titles/dcbang/source_code](https://pragprog.com/titles/dcbang/source_code)



## 下一步：轻松高效地填充视图

快速且简单地实现。你应从本节开头提到的内容中获得的收获是：这些工具允许你在浏览器中进行设计和构建。

这消除了开始新用户界面开发时的大部分摩擦。仅借助 Bootstrap，你就可以快速创建复杂的界面，并在找到最佳设计时不断迭代。

本章重点讨论了技术栈的顶层：视图。你学习了如何配置我们的 Angular 应用，以允许路由到由不同控制器支持的不同视图。你看到了为我们的客户详情视图设计复杂 UI 是多么容易。

在下一章中，你将学习如何将实际数据引入我们创建的 UI。我们将使用 Postgres 的一个名为物化视图的功能，使从 Rails 查询数据变得非常容易。你还将看到 Angular 的异步特性如何让我们轻松地使用来自数据库以及第三方支付处理系统数据来实现我们的 UI。

### 使用物化视图缓存复杂查询

当我们需要查询存储在多个表中的数据时，需要做出权衡。要么我们通过使用 Active Record 来保持代码简单——这会导致对数据库进行多次查询——要么我们通过使用针对特定需求的单个高效查询来使代码更复杂。在这两种情况下，性能都是一个问题，因为我们正在拉取大量数据。Postgres 通过其物化视图功能解决了这个困境，该功能提供了简洁的代码、通过单个查询访问数据，并展现出高性能。

在本章中，我们将继续构建一个展示客户详情的持续示例。为此，我们需要从五个不同的表中获取数据。我们将看到惯用的 Rails 方式（使用 Active Record）实际上会导致我们不得不对数据库进行七次查询。相比之下，一个更直接的单次查询会导致代码复杂，但可能具有更好的性能。

然后，我们将为我们的单次查询创建一个物化视图。物化视图部分是视图，部分是表。像视图一样，它由作为其数据来源的查询支持。像表一样，数据存储在磁盘上。物化视图提供了一种通过重新运行支持查询来更新磁盘上数据的方法。这意味着我们可以在 Rails 代码中以惯用方式使用 Active Record，同时仍然获得极高的性能：两全其美！我们还将看到如何使用数据库触发器来自动保持视图的更新。

首先，让我们通过了解我们需要访问的表，来考察两种方法——Active Record 与使用单个更复杂查询——的性能特征。

#### 理解复杂数据的性能影响

在[第 8 章，使用...设计出色的 UI，第 137 页](#)中，我们构建了这里要查询的数据的用户界面。除了我们已经在 CUSTOMERS 表中看到的数据外，我们还需要显示客户的账单地址、送货地址和信用卡信息。信用卡信息存储在其他地方（我们将在下一章处理），所以现在我们只查询客户的账单和送货地址。

我们已经看到过 CUSTOMERS 表，并且知道它不包含这两项数据中的任何一项。正如你从[第 3 章，使用...进行快速查询，第 33 页](#)中回忆的那样，我们假设的公司有一个共享数据库，Shine 可以访问其中的表。在这种情况下，我们将假设我们需要访问账单和送货地址的表也可以通过共享数据库供我们使用。

让我们看看 Active Record 和单次查询在同时访问所有这些表时的表现如何。我们首先从结构开始，以便了解我们处理的是什么。

#### 我们将要查询的表

[第 153 页的图表](#)展示了我们将要访问的表及其相互关系。

在我们假设的系统中，所有地址都存储在 ADDRESSES 表中。此表包含你在美国式地址中预期的字段，除了美国各州的邮政编码。州存储在 STATES 中，ADDRESSES 通过 STATE_ID 列（在图中标记为“1”）引用该表。

由于所有地址都存储在 ADDRESSES 中，我们需要知道哪些是用于账单，哪些是用于送货。为此，我们有两个联结表，称为 CUSTOMERS_BILLING_ADDRESSES 和 CUSTOMERS_SHIPPING_ADDRESSES。

在图中，我们可以看到标记为“2”的关系通过 CUSTOMER_ID 引用一个客户，而标记为“3”的关系通过 ADDRESS_ID 引用一个地址。这就是我们将两个表连接在一起的方式。

CUSTOMERS_SHIPPING_ADDRESSES 使用类似的结构，关系标记为“4”和“5”。但是，你会注意到有一个名为 PRIMARY 的列。这是因为在我们假设的系统中，一个客户可能有多个送货地址。PRIMARY 表示他们的主要送货地址，这也是我们将在 Shine 中显示的地址。

正如我们在*设置新表和数据，第 34 页*中对 CUSTOMERS 所做的那样，我们将为本地开发设置这些新表。在现实世界中，这些表已经存在，但我们在这里必须手动创建它们以遵循此示例。

我们的迁移文件如下所示：

```ruby
class AddAddresses < ActiveRecord::Migration
  def change
    create_table :states do |t|
      t.string :code, size: 2, null: false
      t.string :name,          null: false
    end

    create_table :addresses do |t|
      t.string     :street,   null: false
      t.string     :city,     null: false
      t.references :state,    null: false
      t.string     :zipcode,  null: false
    end
  end
end
```

```ruby
create_table :customers_billing_addresses do |t|
  t.references :customer, null: false
  t.references :address,   null: false
end

create_table :customers_shipping_addresses do |t|
  t.references :customer, null: false
  t.references :address,   null: false
  t.boolean    :primary,   null: false, default: false
end
```

有了这些，我们可以运行 `rake db:migrate` 来创建表。我们需要在这些表中放入数据，因此我们将增强 `db/seeds.rb` 来为我们创建数据。由于我们需要创建所有 50 个美国州，以及我们所有客户的送货和账单地址，这将需要一些代码。完整列表在附录 2“创建客户地址种子数据”（第 253 页），或可从本书网站下载的源代码中找到。¹

访问这些数据有两种主要方式：我们可以将这些表映射到 Active Record 对象，建模关系，并在控制器中导航它们；或者我们可以用一个大的查询拉回数据。让我们考察一下每种方法的性能。

#### 使用 Active Record 的性能

由于我们最终不会使用 Active Record 来建模这些数据，我将跳过你需要为此编写的代码，但你可以想象它会是什么样子。我们将能够编写如下代码来访问我们需要的所有数据：

```ruby
def show
  customer = Customer.find(params[:id])
  respond_to do |format|
    format.json do
      render json: {
               customer: customer,
          shipping_address: customer.shipping_address,
            billing_address: customer.billing_address,
      }
    end
  end
end
```

此代码将运行七次查询：一次从 CUSTOMERS 拉取数据，一次查询 CUSTOMERS_BILLING_ADDRESSES，接着一次查询 ADDRESSES 和 STATES。然后它将查询 CUSTOMERS_SHIPPING_ADDRESSES，接着再次查询 ADDRESSES 和 STATES。让我们使用 `EXPLAIN ANALYZE` 来看看它们的性能如何。

```sql
sql> EXPLAIN ANALYZE SELECT * FROM customers WHERE id = 2000;
QUERY PLAN
-----------------------------------------------------------------------------------------------
 Index Scan using customers_pkey on customers
   (cost=0.42..8.44 rows=1 width=79)
   (actual time=1.298..1.299 rows=1 loops=1)
   Index Cond: (id = 2000)
 Planning time: 5.120 ms
 Execution time: 1.387 ms
```

```sql
sql> EXPLAIN ANALYZE SELECT * FROM customers_billing_addresses
                    WHERE customer_id = 2000;
QUERY PLAN
-----------------------------------------------------------------------------------------------
 Index Scan using customers_billing_addresses_customer_id
   on customers_billing_addresses
   (cost=0.42..8.44 rows=1 width=12)
   (actual time=0.105..0.106 rows=1 loops=1)
   Index Cond: (customer_id = 2000)
 Planning time: 0.241 ms
 Execution time: 0.130 ms
```

```sql
sql> EXPLAIN ANALYZE SELECT * FROM customers_shipping_addresses
                    WHERE customer_id = 2000;
QUERY PLAN
-----------------------------------------------------------------------------------------------
 Index Scan using customers_shipping_addresses_customer_id
   on customers_shipping_addresses
   (cost=0.42..8.48 rows=3 width=13)
   (actual time=0.118..0.119 rows=2 loops=1)
   Index Cond: (customer_id = 2000)
 Planning time: 0.519 ms
 Execution time: 0.171 ms
```

```sql
sql> EXPLAIN ANALYZE SELECT * FROM addresses WHERE id = 2000;
QUERY PLAN
-----------------------------------------------------------------------------------------------
 Index Scan using addresses_pkey on addresses
   (cost=0.43..8.45 rows=1 width=47)
   (actual time=1.238..1.240 rows=1 loops=1)
   Index Cond: (id = 2000)
 Planning time: 0.984 ms
 Execution time: 1.267 ms
```

```sql
sql> EXPLAIN ANALYZE select * FROM states WHERE id = 5;
QUERY PLAN
```

¹ https://pragprog.com/titles/dcbang/source_code



所有这些查询都表现良好，这并不奇怪，因为它们都是针对相关表的主键进行查询的。我们可以通过查询计划中的信息*索引扫描*看到这一点（不过有趣的是，针对STATES表的查询使用了全表扫描——Seq Scan——可能是因为这张表非常小，使用主键索引反而更慢）。如果我们假设查询计划报告的时间是一个合理的平均值，这意味着这七个查询的总耗时约为13毫秒。

然而，查询时间并不是访问这些数据的全部时间。每个请求都需要网络传输时间，每个响应也同样需要。这通常被称为*网络往返*。

![](img/b4e857d1863b7452330f13fed81e7cd5_177_0.png)

我们执行了七个查询：那就是七次网络往返。一个缓慢的网络会对我们的总响应时间产生显著影响。

如果我们能通过单次查询获取数据，我们的性能将较少依赖于网络性能，我们的系统将更具可预测性（并且如果我们的网络习惯性地慢，可能还会更快）。让我们来构建这个查询，并看看它的表现。

#### 使用SQL的性能

为了使用单次查询获取这些数据，我们需要进行大量的连接（JOIN）。让我们先构建查询，然后看看它的表现。

#### 构建查询

如果你对数据库连接很熟悉，可以跳过这一部分，但我发现跨多个表的连接（尤其是当需要两次连接同一张表时，比如我们将对ADDRESSES表做的操作）可能很棘手，所以逐步查看查询的构建过程可能会有所帮助。

首先，我们需要列出我们想要返回的字段。在我们的例子中，我们需要CUSTOMERS表中我们一直在使用的所有字段，需要用于账单地址和收货地址的ADDRESSES表的所有字段，以及对应的STATES表中的州代码。我们查询的SELECT部分如下所示：

```sql
SELECT
    customers.id           AS customer_id,
    customers.first_name   AS first_name,
    customers.last_name    AS last_name,
    customers.email        AS email,
    customers.username     AS username,
    customers.created_at   AS joined_at,
    billing_address.id     AS billing_address_id,
    billing_address.street AS billing_street,
    billing_address.city   AS billing_city,
    billing_state.code     AS billing_state,
    billing_address.zipcode AS billing_zipcode,
    shipping_address.id    AS shipping_address_id,
    shipping_address.street AS shipping_street,
    shipping_address.city  AS shipping_city,
    shipping_state.code    AS shipping_state,
    shipping_address.zipcode AS shipping_zipcode
FROM
    customers
```

这里需要注意几点。因为所有地址都存储在ADDRESSES表中，我们需要对该表进行两次连接（我们稍后会看到）。这意味着我们需要知道正在引用的是哪一次连接——是引入收货地址的连接，还是引入账单地址的连接。为此，我们将在每次连接中将ADDRESSES表分别别名²为`shipping_address`和`billing_address`，以便我们知道引用的是什么。

现在我们知道了需要返回的数据，就需要添加必要的连接来获取它。首先，我们将CUSTOMERS表与CUSTOMERS_BILLING_ADDRESSES表进行连接，因为这是我们最终获取实际地址的方式。

```sql
JOIN customers_billing_addresses ON
    customers.id = customers_billing_addresses.customer_id
```

接下来，我们将CUSTOMERS_BILLING_ADDRESSES表与ADDRESSES表连接。注意，这是我们别名ADDRESSES为`billing_address`的地方。

```sql
JOIN addresses billing_address ON billing_address.id = customers_billing_addresses.address_id
```

然后，我们需要将ADDRESSES表与STATES表连接，以便获取州代码。

```sql
JOIN states billing_state ON billing_address.state_id = billing_state.id
```

再次注意，我们不得不将STATES表别名为`billing_state`。

最后，我们将对CUSTOMERS_SHIPPING_ADDRESSES表重复这个结构，并在连接中增加通过主键进行限制。

```sql
JOIN customers_shipping_addresses ON customers.id = customers_shipping_addresses.customer_id AND customers_shipping_addresses.primary = true
JOIN addresses shipping_address ON shipping_address.id = customers_shipping_addresses.address_id
JOIN states shipping_state ON shipping_address.state_id = shipping_state.id
```

查询构建完成后，让我们看看它的表现。

#### 查询性能

我们可以在查询上使用`EXPLAIN ANALYZE`来查看可能预期的性能表现。

```sql
sql> EXPLAIN ANALYZE SELECT
    customers.id              AS customer_id,
    customers.first_name      AS first_name,
    customers.last_name       AS last_name,
    customers.email           AS email,
    customers.username        AS username,
    customers.created_at      AS joined_at,
    billing_address.id        AS billing_address_id,
    billing_address.street    AS billing_street,
    billing_address.city      AS billing_city,
    billing_state.code        AS billing_state,
    billing_address.zipcode   AS billing_zipcode,
    shipping_address.id       AS shipping_address_id,
    shipping_address.street   AS shipping_street,
    shipping_address.city     AS shipping_city,
    shipping_state.code       AS shipping_state,
    shipping_address.zipcode  AS shipping_zipcode
  FROM
    customers
  WHERE
    customers.id = 2000
;
QUERY PLAN
----------------------------------------------------------------------------------------------------------------------
Nested Loop  (cost=1.12..169.81 rows=1 width=157)
               (actual time=0.028..0.028 rows=0 loops=1)
   ->  Nested Loop  (cost=0.98..169.64 rows=1 width=158)
         (actual time=0.027..0.027 rows=0 loops=1)

«省略大量查询计划详情»

Planning time: 20.192 ms
Execution time: 5.724 ms
```

规划时间稍微长一些，但如果我们假设这具有合理的代表性（至少与单独的查询相比），它应该只需要不到26毫秒左右。这仍然相当快，但比所有七个查询的总和慢了一倍。然而，这个查询只产生一次网络往返。如果我们假设网络往返需要1毫秒，那么这意味着这个查询将耗时27毫秒，而我们的七个查询将耗时20毫秒。

*这*意味着，我们这个复杂但较慢的查询值得考虑使用，*特别是*如果我们能加速该查询的话（我们将使用物化视图来实现）。

> **关于优化的一点说明**
>
> 在你确定所要优化的内容确实是个问题（基于你的观察）之前，你绝对应该避免像这样优化你的系统。`EXPLAIN ANALYZE`在解释性能不佳方面很有用，而不是在识别性能不佳方面。
>
> 本章旨在教你一种处理性能不佳的技术，而不是让你在每次需要查询多个表时都默认使用。在优化之前，请务必先测量系统的性能。

#### 在Rails中使用此查询

使用Active Record的API来生成这个查询将是困难的，即使不是不可能。在这些情况下，直接使用SQL字符串并执行查询会更容易。我们可以通过使用`ActiveRecord::Base`上的`connection`方法提供的底层连接对象上的`execute`方法来做到这一点。

```ruby
class CustomerDetail
  QUERY = %{
    «之前的大查询»
  }

  def self.find(customer_id)
    ActiveRecord::Base.connection.execute(
      QUERY + " WHERE customers.id = #{customer_id}"
    ).first
  end
end
```

这段代码并不理想，我们希望避免在应用程序中出现这样的代码。首先，它包含一个SQL注入漏洞，因为我们在构造SQL时没有转义`customer_id`的值。我们可以直接使用Postgres的API来解决这个问题，但这会使代码更难理解。其次，这段代码不会返回一个漂亮的对象，而是返回一个哈希（hash），我们必须深入其中才能访问数据。

这不是世界上最糟糕的代码，但它不是地道的Rails代码。这段代码，以及任何调用它的代码，都会显得格外显眼，让所有看到它的人都感到困惑。

这可能看起来是件小事，但这种不必要的复杂性会使代码库难以阅读、理解和管理。有时候，我们不得不接受这样的代码，但总是值得尝试找到更好的方法。即使Active Record版本的代码执行了更多的查询，并产生了更高的网络往返代价，它看起来像地道的Rails代码。

我们现在看到，建模我们访问此数据的默认*Rails方式*将导致每次执行七个查询，这些查询表现相当好，但在网络往返方面付出了代价。我们还看到，使用连接（JOIN）的大型单次查询*可能*表现更好，但会导致丑陋、难以维护的代码。

现在，我们将看到第三种替代方案——物化视图。

### 使用物化视图提升性能

物化视图是*数据库视图*的一种特殊形式，其性能要好得多。如果你不熟悉视图，它们是一种类似表的结构，抽象了一个复杂的查询。例如，我们可以创建一个名为`ADDRESSES_WITH_STATES`的视图，它抽象了需要连接ADDRESSES表和STATES表的必要性，如下所示：

---
². https://en.wikipedia.org/wiki/Alias_(SQL)



#### 保持物化视图更新

物化视图比常规视图快得多的原因在于，它本质上将基础查询的结果缓存到了一个真实的表中。其代价是，该表的内容可能会落后于基础查询所查询的表中的数据。

Postgres提供了一种通过 `REFRESH MATERIALIZED VIEW` 来刷新视图的方法。在Postgres 9.4版本之前，以这种方式刷新物化视图存在一个问题，因为它会在刷新期间锁定视图。这意味着任何想要查询该视图的应用程序都必须等到更新完成。由于这可能需要很长时间，这使得物化视图在9.4版本之前基本无法使用。

从Postgres 9.4版本开始，刷新可以在后台并发进行，允许表的使用者在刷新完成前继续查询旧数据。我们将在这里设置此功能，这需要运行命令 `REFRESH MATERIALIZED VIEW CONCURRENTLY`。

让我们试试看。

```
sql> refresh materialized view concurrently customer_details;
sql> select * from customer_details where customer_id = 388399;
- [ RECORD 1 ]------------+-----------------------------------------------------------
customer_id              | 388399
first_name               | Dave
last_name                | Copeland
email                    | dave@dave.dave
username                 | davetron5000
joined_at                | 2015-06-25 08:28:54.327645
billing_street           | 530 Nienow Stravenue
billing_city             | West Aniyah
billing_state            | RI
billing_zipcode          | 72842-8201
shipping_address_id      | 1
shipping_street          | 530 Nienow Stravenue
shipping_city            | West Aniyah
shipping_state           | RI
shipping_zipcode         | 72842-8201
shipping_address_created_at | 2015-06-20 16:51:06.891914-04
```

现在我们知道如何刷新视图了，关键在于*何时*刷新。这高度取决于底层数据变更的频率，以及在视图中看到最新数据对我们的重要性。我们将在这里探讨两种实现此目的的技术。第一种是创建一个rake任务，按计划刷新视图。第二种是使用*数据库触发器*，在底层数据变更时刷新视图。

---

现在，我们可以像查询普通表一样查询 ADDRESSES_WITH_STATES：

```
sql> select * from addresses_with_states where id = 12;
-[ RECORD 1 ]-------------------
id       | 12
street   | 11828 Kuhn Turnpike
city     | Willmsmouth
state    | WA
zipcode  | 46419-7547
```

我们也可以像使用普通表一样，使用Active Record进行映射。

```ruby
class AddressesWithState < ActiveRecord::Base
end
```

```ruby
AddressesWithState.find(12).state
# => WA
```

但是，视图只是存储查询的地方。它可能让我们的Rails代码更好看，但不一定比七个更简单的查询性能更好，因为我们仍然在底层运行复杂的连接。

对于大多数关系型数据库，我们无法使用数据库来解决这个问题。我们需要建立某种缓存解决方案，比如 memcached³ 或 Elasticsearch。⁴ 我们会在离线运行复杂的查询，并用数据填充缓存，然后在运行时查询这些数据。

Postgres通过*物化视图*提供了这个功能。物化视图本质上是一个真实的表，存储了基础查询的实际数据。实际上，Postgres做了这些替代缓存方案所做的事情——将查询结果存储在另一个可以快速搜索的表中。

其优势在于，就像普通视图一样，我们可以像访问常规表一样访问物化视图，使用Active Record，这意味着我们的Rails代码仍然是规范的。但是，由于物化视图不需要每次都运行昂贵的查询，我们可以非常快地获取数据（尽管这确实会增加磁盘空间的成本，因为物化视图的数据存储在磁盘上）。

要创建一个物化视图，我们只需使用 `CREATE MATERIALIZED VIEW` 代替 `CREATE VIEW`。现在让我们通过创建一个新的迁移来这样做。

```
$ bundle exec rails g migration create-customer-details-materialized-view
invoke active_record
create db/migrate/20150625130204_create_customer_details_materialized_view.rb
```

现在，我们将在迁移中使用 `execute` 来创建物化视图，使用我们之前使用的那个大型复杂查询。由于物化视图在底层创建了一个表，我们还将为 `customer_id` 创建一个索引，因为这是我们用于查询物化视图的字段（它还将使我们能够保持视图最新，正如我们稍后将看到的）。

```ruby
materialized-views/actual-materialized-view/shine/db/migrate/20150625130204_create_customer_details_materialized_view.rb
class CreateCustomerDetailsMaterializedView < ActiveRecord::Migration
  def up
    execute %{
    CREATE MATERIALIZED VIEW customer_details AS
      SELECT
        customers.id                AS customer_id,
        customers.first_name        AS first_name,
        customers.last_name         AS last_name,
        customers.email             AS email,
        customers.username          AS username,
        customers.created_at        AS joined_at,
        billing_address.id          AS billing_address_id,
        billing_address.street      AS billing_street,
        billing_address.city        AS billing_city,
        billing_state.code          AS billing_state,
        billing_address.zipcode     AS billing_zipcode,
        shipping_address.id         AS shipping_address_id,
        shipping_address.street     AS shipping_street,
        shipping_address.city       AS shipping_city,
        shipping_state.code         AS shipping_state,
        shipping_address.zipcode    AS shipping_zipcode
      FROM
        customers
      JOIN customers_billing_addresses ON
        customers.id = customers_billing_addresses.customer_id
      JOIN addresses billing_address   ON
        billing_address.id = customers_billing_addresses.address_id
      JOIN states billing_state        ON
        billing_address.state_id = billing_state.id
      JOIN customers_shipping_addresses ON
        customers.id = customers_shipping_addresses.customer_id
        AND customers_shipping_addresses.primary = true
      JOIN addresses shipping_address ON
        shipping_address.id = customers_shipping_addresses.address_id
      JOIN states shipping_state ON
        shipping_address.state_id = shipping_state.id
    }
    execute %{
        CREATE UNIQUE INDEX
            customer_details_customer_id
        ON
            customer_details(customer_id)
    }
  end

  def down
    execute "DROP MATERIALIZED VIEW customer_details"
  end
end
```

接下来，我们使用 `rake db:migrate` 运行迁移。这将需要一些时间，因为它基本上是在所有这些表的每一行上运行这个查询。完成后，我们将能够非常快地查询这些数据。

让我们对新的物化视图进行一次 `EXPLAIN ANALYZE`。

```
sql> EXPLAIN ANALYZE
    SELECT * FROM customer_details WHERE customer_id = 2000;
QUERY PLAN
-----------------------------------------------------------------
Index Scan using customer_details_customer_id on customer_details
    (cost=0.42..8.44 rows=1 width=404)
    (actual time=0.125..0.125 rows=1 loops=1)
  Index Cond: (customer_id = 2000)
Planning time: 1.750 ms
Execution time: 0.196 ms
```

这相当不错！我们在不到2毫秒的时间内拉回了所有需要的数据。这比使用Active Record的*规范Rails方式*以及我们复杂的查询都要快得多。

我们现在可以创建一个 `CustomerDetail` 类，并像查询任何其他Active Record对象一样查询它，保持代码干净且规范，但它将会非常快。

```ruby
materialized-views/actual-materialized-view/shine/app/models/customer_detail.rb
class CustomerDetail < ActiveRecord::Base
    self.primary_key = 'customer_id'
end
```

由于我们的物化视图没有名为ID的字段，我们需要使用 `primary_key=` 来告诉Active Record使用 `CUSTOMER_ID`。有了这个设置，我们的控制器看起来就像一个普通的Rails控制器。

```ruby
materialized-views/simple-view/shine/app/controllers/customers_controller.rb
def show
  customer_detail = CustomerDetail.find(params[:id])
  respond_to do |format|
    format.json { render json: customer_detail }
  end
end
```

看起来我们通过创建一个非常快的获取数据的方式来解决了性能问题，但没有编写看起来不合时宜或难以理解和维护的复杂代码。让我们看看当我们向数据库插入一个新客户时会发生什么。

```
sql> insert into customers(
    first_name,last_name,email,username,created_at,updated_at)
  values (
    'Dave','Copeland','dave@dave.dave','davetron5000',now(),now());
INSERT 0 1
> select id from customers where username = 'davetron5000';
    id    
---------+
  388399 |
(1 row)

> insert into customers_billing_addresses(
    customer_id,address_id)
  values (388399,1);
INSERT 0 1
> insert into customers_shipping_addresses(
    customer_id,address_id,"primary")
  values (388399,1,true);
INSERT 0 1
```

让我们为这个新客户查询我们的物化视图。

```
sql> select * from customer_details where customer_id = 388399;
(No rows)
```

哎呀，看起来出了点问题。这是由于物化视图的实现方式导致的。像任何缓存解决方案一样，当数据更改时，必须更新缓存（在我们的例子中是物化视图）。这是缓存的权衡，也是它能够快速的原因。

在下一节中，我们将看到如何设置数据库以保持物化视图更新。



##### 按计划刷新视图

刷新视图最简单的方法是创建一个 rake 任务，然后安排该任务按计划定期运行。我们可以通过创建 `lib/tasks/refresh_materialized_views.rake` 并使用 `ActiveRecord::Base` 上的 `connection` 方法来实现，这允许我们执行任意 SQL。

```ruby
materialized-views/actual-materialized-view/shine/lib/tasks/refresh_materialized_views.rake
desc "Refreshes materialized views"
task refresh_materialized_views: :environment do
  ActiveRecord::Base.connection.execute %{
    REFRESH MATERIALIZED VIEW CONCURRENTLY customer_details
  }
end
```

然后我们可以通过 rake 在命令行运行它：

```
$ bundle exec rake refresh_materialized_views
```

配置好这个之后，我们可以配置生产系统定期运行它，例如使用 cron。运行频率取决于用户需要的数据有多新鲜，以及刷新需要多长时间。如果用户需要数据相当及时，我们可以尝试每五分钟运行一次。如果用户可以在没有最新数据的情况下完成工作，我们可以每小时甚至每天运行一次。

如果用户需要它绝对与底层表保持同步，我们可以通过使用触发器让数据库本身在底层数据更改时刷新视图。

##### 使用触发器刷新视图

数据库触发器类似于 Active Record 回调：它是在特定事件发生时运行的代码。在我们的例子中，我们希望在基于该视图的表中的数据发生变化时刷新我们的物化视图。

为此，我们将创建一个刷新物化视图的数据库函数，然后在相关表中的数据发生变化时创建几个使用该函数的触发器。我们可以在 Rails 迁移中完成所有这些操作，因此让我们创建一个可以放置此代码的迁移。

```
$ bundle exec rails g migration trigger-refresh-customer-details
invoke  active_record
create    db/migrate/20150626120132_trigger_refresh_customer_details.rb
```

首先，我们将创建一个刷新物化视图的函数。这需要使用 Postgres 的 PL/pgSQL 语言。它看起来相当古老，但我们不需要使用太多。

```ruby
materialized-views/actual-materialized-view/shi ... 150626120132_trigger_refresh_customer_details.rb
execute %{
    CREATE OR REPLACE FUNCTION
      refresh_customer_details()
      RETURNS TRIGGER LANGUAGE PLPGSQL
    AS $$
    BEGIN
      REFRESH MATERIALIZED VIEW CONCURRENTLY customer_details;
      RETURN NULL;
    EXCEPTION
      WHEN feature_not_supported THEN
        RETURN NULL;
    END $$;
}
```

这的关键部分是 `RETURNS TRIGGER`，它允许我们在接下来设置的触发器中使用此函数。还要注意从 `EXCEPTION` 开始的异常处理子句。这类似于 Ruby 的 `rescue` 关键字，是处理运行时发生错误的一种方式。我们可以提供任意数量的 `WHEN` 子句来指示如何处理特定的异常。在这种情况下，我们处理 `feature_not_supported`，如果我们在物化视图更新之前运行此函数，就会抛出此异常。实际上这不会发生，但在我们的测试环境中可能会发生，因为我们在测试期间会重置数据库。

我们想要的触发器形式如下：

```sql
CREATE TRIGGER
    refresh_customer_details
AFTER
    INSERT OR
    UPDATE OR
    DELETE
ON
    customers
FOR EACH STATEMENT
    EXECUTE PROCEDURE refresh_customer_details();
```

此触发器的代码反映了它的作用：对 `customers` 表的任何插入、更新或删除操作都会导致数据库运行 `refresh_customer_details`。因此，我们只需要为每个相关的表设置此触发器。

如果我们假设美国州列表不会改变，我们可以为其他三个表设置触发器：`ADDRESSES`、`CUSTOMERS_SHIPPING_ADDRESSES` 和 `CUSTOMERS_BILLING_ADDRESSES`。由于每个表的代码几乎相同，我们将遍历表名并动态构建 SQL。

```ruby
materialized-views/actual-materialized-view/shi... 150626120132_trigger_refresh_customer_details.rb
%w(customers
    customers_shipping_addresses
    customers_billing_addresses
    addresses).each do |table|
  execute %{
    CREATE TRIGGER refresh_customer_details
      AFTER
        INSERT OR
        UPDATE OR
        DELETE
      ON #{table}
        FOR EACH STATEMENT
          EXECUTE PROCEDURE
            refresh_customer_details()
  }
end
```

运行 `rake db:migrate` 后，我们可以插入新客户并看到视图自动刷新。

```sql
sql> insert into customers(
    first_name,last_name,email,username,created_at,updated_at)
    values (
      'Amy','Copeland','amy@amy.dave','amytron',now(),now());
INSERT 0 1
sql> insert into customers_shipping_addresses
      (customer_id,address_id,"primary")
    values
      (388400,1,true);
INSERT 0 1
sql> insert into customers_billing_addresses
      (customer_id,address_id)
    values
      (388400,1);
INSERT 0 1
> select * from customer_details where customer_id = 38800;
-[ RECORD 1 ]---+----------------------------
customer_id     | 2
first_name      | Amy
last_name       | Copeland
email           | amy@amy.dave
username        | amytron
joined_at       | 2015-06-26 08:17:17.536305
billing_address_id | 1
billing_street         | 123 any st
billing_city           | washington
billing_state          | DC
billing_zipcode        | 20001
shipping_address_id    | 1
shipping_street        | 123 any st
shipping_city          | washington
shipping_state         | DC
shipping_zipcode       | 20001
```

使用触发器，你不必担心设置外部进程来保持物化视图刷新。缺点是如果你的表有大量写入或更新，你会频繁刷新视图，这可能会拖慢你的数据库。你需要根据实际使用情况评估哪种技术最合适。

引导我们走向物化视图的道路是高性能和代码简洁的承诺。这可能感觉有些绕，但它很好地展示了作为全栈开发人员所拥有的那种能力。通过了解可用工具的广度以及如何使用它们，你可以创建简单的解决方案。

尽管我们必须创建物化视图和触发器来保持其更新，但我们避免为缓存设置新的基础设施，并且可以更好地利用我们已经部署的数据库系统。我们的 Rails 代码看起来像普通的 Rails 代码（我们使用 Active Record 查询数据），我们也不需要编写后台进程来保持数据更新。最终，我们的查询需求会复杂到无法使用这种技术，但我们已经比使用其他 RDBMS 走得更远了。

## 下一步：在 Angular 中与第二个数据源结合

我们即将完成为我们用户创建高性能、可用且简洁的客户详情查看方式的旅程。我们的 UI 已经设计并构建完成，后端现在也变得简洁、快速。现在我们需要在 Angular 应用中将它们结合起来。

根据我们对 Angular 的了解，在视图中使用这些数据相当容易。我们已经看到如何使用 `$http` 从服务器请求信息，以及如何使用 Angular 的模板系统以及 `ng-model` 指令在视图中显示该数据。

你可能注意到的一件事是我们的 `CustomerDetail` 模型没有暴露一些账单信息，例如客户信用卡的最后四位数字和有效期。我们不在数据库中存储这些数据，但我们需要它出现在视图中。在下一章中，你将看到 Angular 如何通过更多地了解其异步特性的工作原理来处理这个问题。

你将学习如何从两个独立的数据源拉取数据并将其显示在视图中，在数据到达时显示数据，以获得最佳用户体验，而无需大量代码。



# 第10章 从多个来源异步加载数据

在上一章中，我们看到了使用物化视图如何轻松地从几个不同的数据库表中聚合数据。但如果我们需要的数据来自多个来源呢？我们是在服务器端收集所有来源的数据，让用户等待所有数据都可用后才能看到任何数据？还是有一种方法，可以在数据到来时就向用户展示，并随时更新用户界面？

后者能带来更好的用户体验，这正是我们接下来要探讨的。我们将使用 Angular 的异步设计，在数据到来时就向用户展示，而不是让他们等待。我们将使用 `angular-resource` 模块来保持代码整洁清晰，并通过为视图使用多个控制器来保持代码的解耦。我们还将使用 Bootstrap 来确保用户在等待数据时的体验是可接受的。

如你所知，我们的运行示例展示了客户信息的详细视图。它包括我们从物化视图中拉取的数据，也包括关于他们信用卡的数据，这些数据位于第三方服务中（我们将模拟这个服务）。我们将以一种简洁的方式解决这个问题，同时保持尽可能好的用户体验。

我们将分小步骤进行。首先，我们将学习 *angular-resource*，它使管理异步代码变得更容易，并实现我们想要的用户体验。我们将用它来获取我们在[第9章 缓存复杂查询，第151页](第9章 缓存复杂查询，第151页)中创建的客户详细信息。接下来，我们将在视图中嵌套控制器，以便为获取信用卡详细信息创建一个单独的控制器。

用户界面的结构就位后，我们将看到如何使用 Bootstrap 的进度组件向用户展示一个与 Ajax 调用关联的加载动画。用户*体验*完成后，我们将看到两个控制器如何相互通信，以便它们能保持彼此解耦。最后，鉴于这些新信息，我们将重新审视如何对 Angular 控制器进行单元测试。

首先，让我们概述一下异步代码在 Angular 中是如何工作的。由于异步代码不是 Rails 的一部分，你可能在概念上没有太多经验，这可能会让我们难以理解我们将要编写的代码。让我们梳理一下某些异步请求的生命周期。

### 理解异步请求的工作原理

如果你做过任何 JavaScript 编程，你一定熟悉*回调*（*callbacks*）。这些是*稍后*被调用的函数。最简单的例子是 setTimeout，它接受一个回调函数和毫秒数。在给定的毫秒数过后，该函数将被调用。

在这段代码中，我们在一秒钟后执行 errorMessage 函数：

```
var errorMessage = function() {
    alert("OH NOES!");
};
setTimeout(errorMessage, 1000);
```

我们在[第5章 使用 AngularJS 构建动态 UI](https://www.it-ebooks.info/chapter-5/)（第61页）中使用 `$http` 时也见过这种情况，当时我们传递了一个回调给 get 方法，以便在从服务器收到响应时执行我们的代码。我们并没有真正讨论*为什么* `$http` 以这种方式工作。现在我们将讨论。

#### 为什么需要异步？

联系服务器需要时间。即使我们已经改进了 Rails 控制器的性能，通过互联网获取数据也不是瞬时的。如果我们的 JavaScript 要发起一个 Ajax 调用并仅仅等待响应（称为*同步请求*），那么在整个浏览器等待网络响应期间，浏览器会挂起。

为了防止这种情况，我们希望在后台发起调用，让我们的主要代码（以及整个浏览器）在网络请求发生时继续运行。在许多编程语言中，这是通过线程来完成的。JavaScript 不向用户暴露线程的概念，而是要求程序员使用运行时内部管理的回调。

这意味着我们的代码通常被组织成三部分：设置 Ajax 请求、发起请求、以及请求完成后运行的代码。当有多个请求时，这就变得棘手了。考虑这段代码：

```
var base = "http://billing.example.com"
$http.get(base + "/cardholder/123").then(function(response) {
  alert("Got card details!");
});
$http.get("/customer/123.json").then(function(response) {
  alert("Got customer!");
});
alert("Requests complete!");
```

虽然这段代码看起来是从上到下运行的，但实际上并非如此。第1行和第2行先执行。当那个 Ajax 调用正在进行时，代码会继续执行到第5行。之后，第8行会被调用。

这意味着第3行和第6行还没有执行！它们将在各自的 Ajax 调用完成时执行，而完成的顺序可能是任意的。我们代码中很大一部分——处理服务器响应——不能依赖任何特定的顺序。[第174页的图](第174页的图)展示了整体流程。

这很快会变得混乱，特别是当代码*确实*需要按特定顺序运行时。假设我们需要从客户详细信息中获取信用卡持有人ID，以便从我们的第三方计费服务中获取客户的卡片信息。我们需要在获取客户详细信息时调用的回调内部发起对计费服务的调用，从而创建一个如下的嵌套结构：

```
var base = "http://billing.example.com"
$http.get("/customer/123.json").then(function(response) {
  alert("Got customer!");
  var url = base + "/cardholder/" + data.cardholder_id
  $http.get(url).then(function(response) {
    alert("Got card details!");
  });
});
alert("Requests complete!");
```

这被称为*回调地狱*（*callback hell*）。它使你的客户端代码难以处理。部分原因是异步模型编程的现实。但是，有一些被称为 *promises* 的工具来帮助我们驯服这种复杂性。

#### Promises

你会注意到我们没有像给 setTimeout 传递函数那样给 `$http.get` 传递一个函数。相反，我们在 `$http.get` 返回的任何东西上调用 `then` 函数。它返回的是一个被称为 *promise* 的东西。

promise 是一个代表可能已完成也可能未完成的后台调用的对象。最基本地说，promise 包含一个函数，该函数接受一个在底层调用完成时被调用的函数。当 promise 完成时，它被称为*已解决*（*resolved*），当这种情况发生时，我们的函数会收到结果被调用。

Angular 所有的异步代码都建立在它的 `$q` 库¹之上，该库使用 `then` 函数：

```
var promise = $http.get("/customers/123.json");
promise.then(function(response) {
    // Ajax 调用成功完成后被调用
});
```

Promise 是一个很深的话题，我们不会深入探讨，但理解它们是什么很重要。在下一节中，我们将看到 promise 如何让我们清理代码。你应该记住的主要一点是，存在表示后台工作的对象，可以在工作进行时访问它们。

我们目前编写的代码（使用 `$http`）使用了 `$http` 返回的 promises，但仍然是用回调风格编写的。既然你已经了解了 promises，让我们专注于 *angular-resource*，它更智能地使用底层的 promise，提供了一个*不需要*回调的 API。

### 使用 Angular-Resource 连接 Rails

Rails 设计 HTTP 端点的方式（一种 *RESTful* 风格²）并非 Rails 特有。它在 Rails 世界之外也非常常见。因此，我们可以使用比 `$http` 提供的更高级别的抽象。Angular 模块 *angular-resource* 提供了这样的抽象。

它将允许我们编写如下代码：

```
$scope.customer = Customer.get(customer_id);
```

尽管没有回调，这段代码仍然是异步的。调用之后执行继续；它不会等待 Ajax 调用完成。这是因为 `Customer.get` 返回的对象是一个 promise，当它被解决时，它的行为将像一个客户对象一样，暴露调用中的各个字段。

这让我们可以在视图中使用 `customer`，就好像它是一个已填充的对象。当 promise 被解决时，视图会自动更新。没有回调，我们的代码整洁易读，并且不会阻塞在远程 HTTP 调用上。

为了能够以这种风格编写我们的控制器，我们需要安装并配置 `angular-resource`。它提供了 `$resource` 服务，我们可以用它来创建像 `Customer` 这样的对象。然后 `Customer` 可以用来发起我们如前所示的 Ajax 调用。

1. https://docs.angularjs.org/api/ng/service/$q
2. https://en.wikipedia.org/wiki/Representational_state_transfer



#### 安装 Angular-Resource

还记得我们在[第7章 第119页 创建单页应用](https://example.com)中是如何安装 `angular-route` 的吗？对于 `angular-resource` 我们将采取同样的步骤。首先，我们将它添加到 Bowerfile 中，然后运行 `rake bower:install` 命令来下载它。

```ruby
angular-async/start/shine/Bowerfile
asset 'bootstrap-sass-official'
asset 'angular-mocks'
asset 'angular-route'
# START_HIGHLIGHT
asset 'angular-resource'
# END_HIGHLIGHT
asset 'angular', '~> 1.5'
resolution 'angular', '1.5'
```

接下来，我们将它添加到 `app/assets/javascripts/application.js` 文件中。

```javascript
angular-async/start/shine/app/assets/javascripts/application.js
//= require angular
//= require angular-route
//= require angular-resource
//= require angular-rails-templates
//= require_tree ./templates
//= require_tree .
```

最后，在设置我们的应用时，将 `angular-resource` 作为依赖模块添加进来。和之前一样，我们不能使用字符串 `angular-resource`，而必须将其转换为模块名 `ngResource`。

```javascript
angular-async/start/shine/app/assets/javascripts/customers_app.js
var app = angular.module(
    'customers',
    [
        'ngRoute',
        'ngResource',
        'templates'
    ]
);
```

所有这些设置将使我们能够访问 `$resource` 服务。[^3]

#### 使用 $resource

`$resource` 服务是一个*工厂函数*[^4]，它接受一个 URL 片段作为参数，并返回一个对象，我们可以使用该对象向我们的 Rails 控制器发出 Ajax 调用，而无需使用回调函数。

3. https://docs.angularjs.org/api/ngResource/service/$resource
4. https://en.wikipedia.org/wiki/Factory_(object-oriented_programming)

首先，我们将它注入到我们的 `CustomerDetailController` 中，方法是将其名称添加到参数列表中，并在函数定义中添加参数 `$resource`（请参阅*第67页 创建我们的第一个 Angular 控制器*，回顾一下为什么我们必须这样做）。

```javascript
angular-async/start/shine/app/assets/javascripts/customers_app.js
app.controller("CustomerDetailController", [
                "$scope","$routeParams","$resource",
                function($scope , $routeParams , $resource) {
]);
```

既然它已经可以在我们的控制器中使用了，我们就可以用以下代码完全替换控制器的内部实现：

```javascript
angular-async/start/shine/app/assets/javascripts/customers_app.js
var customerId = $routeParams.id;
var Customer = $resource('/customers/:customerId.json')
```

```javascript
$scope.customer = Customer.get({ "customerId": customerId})
```

这段代码更简洁、更清晰。它*看起来*像一个简单的同步调用，但它仍然是异步的。这是因为我们从 `Customer.get` 得到的对象是一个 promise，当它被解析时，会根据调用的结果在自身上设置属性。

我们可以通过实际操作来验证这一点，但首先我们需要在我们的视图中使用 `$scope.customer`。

#### 填充视图

我们不会重新审视在*第8章 设计出色的UI*（第137页）中设计的整个视图，而只会展示一些我们需要进行的更改。如果你一直跟着操作，这些应该都不陌生。

我们将使用 `ng-model` 指令将我们的表单元素与从 Ajax 调用中获取的值进行绑定。

```html
angular-async/start/shine/app/assets/javascripts/templates/customer_detail.html
<article class="panel panel-primary">
  <header class="panel-heading">
    <h1 class="h3">
      Customer
    </h1>
  </header>
  <section class="panel-body">
    <div class="row">
      <div class="col-md-4">
        <div class="form-group ">
          <label class="sr-only" for="first-name">
            First Name
          </label>
          <input type="text" class="form-control"
              name="first-name" ng-model="customer.first_name">
        </div>
      </div>
      <div class="col-md-4">
          <div class="form-group ">
              <label class="sr-only" for="last-name">Last Name</label>
              <input type="text" class="form-control"
                  name="last-name" ng-model="customer.last_name">
          </div>
      </div>
      <div class="col-md-4">
          <div class="form-group ">
              <label class="sr-only" for="username">Username</label>
              <div class="input-group">
                  <div class="input-group-addon">@</div>
                  <input type="text" class="form-control"
                      name="username" ng-model="customer.username">
              </div>
          </div>
      </div>
    </div>
    <div class="form-group">
        <label class="sr-only" for="email">Email</label>
        <input type="text" class="form-control"
            name="email" ng-model="customer.email">
    </div>
  </section>
  <footer class="panel-footer">
      <label for="joined">Joined</label>
      {{ customer.joined_at | date }}
  </footer>
</article>
```

视图的其余部分类似。现在我们应该能够导航到客户搜索页面，找到一个客户，点击查看详细信息，并看到数据填充到我们的表单中（除了信用卡信息，我们稍后会处理）。这在[第179页的截图](screenshot on page 179)中有所展示。

我们可以通过在控制器方法中添加一个 `sleep` 调用来观察异步 promise 的实际效果。

```ruby
def show
    customer_detail = CustomerDetail.find(params[:id])
    sleep 5
    respond_to do |format|
        format.json { render json: customer_detail }
    end
end
```

这个 `sleep` 调用会使我们的控制器人为地变慢，从而使 Ajax 调用花费很长时间。我们还可以在 Angular 控制器中添加一个 `alert` 调用，它会在 Ajax 调用发出后、完成前立即执行：

```javascript
var customerId = $routeParams.id;
var Customer = $resource('/customers/:customerId.json')

$scope.customer = Customer.get({ "customerId": customerId})
alert("Ajax Call Initiated!");
```

如果你现在重新加载详情页，你应该会看到警告弹出。如果你迅速关闭它，屏幕将显示一个空白表单几秒钟，当控制器中的 `sleep` 完成后，数据将自动填充到视图中。

Angular 通过*绑定*来知道如何执行此操作。当我们使用 `ng-model` 或在视图中通过 `{{value}}` 语法引用作用域中的值时，Angular 会将这些值*绑定*到视图。然后它开始监视这些值是否发生变化。当 Ajax 调用完成并为 `customer.first_name` 和 `customer.joined_at` 等属性设置值时，Angular 会注意到并更新受新值影响的任何 DOM 部分。

我们将在[第119页 第11章 操控表单和...]中了解更多关于绑定的知识，届时我们将把用户的更改保存回服务器。

现在我们已经简化了对后端的访问，并将所有内容连接到新的详情视图，我们可以开始思考如何将信用卡信息放入此视图。由于这些数据将来自与我们目前使用的数据不同的来源，值得考虑是否可以将代码分开。

#### 嵌套控制器以组织代码

到目前为止，我们一直采用每个视图一个控制器的设置。我们可以在这里继续这样做，并在 `CustomerDetailController` 中添加必要的代码，以从第二个来源获取用户的信用卡信息。虽然对于手头的任务来说这样做可能不会太复杂，但你应该学习如何以更好的方式来实现，特别是如果以后事情变得复杂的话。代码量不会增加太多，并且会使我们的 Angular 应用更容易维护。

我们可以通过使用第二个嵌套控制器来实现这种分离，该控制器通过 `ng-controller` 附加到视图的一个子集。在我们引入 `angular-route` 之后，我们不需要使用 `ng-controller`，因为要使用的控制器是在路由配置中配置的。但我们仍然可以在视图中使用 `ng-controller` 来有效地覆盖此配置。

实现控制器本身很简单：我们只需要知道从哪个 URL 获取信用卡信息。由于这只是一个模拟，我们将在 Rails 应用中创建一个端点来充当支付处理器的网站。

首先，我们将在 config/routes.rb 中添加一个名为 *fake_billing* 的路由：

```ruby
angular-async/start/shine/config/routes.rb
Rails.application.routes.draw do
  devise_for :users
  root 'dashboard#index'
  resources :customers, only: [ :index, :show ]

  get "angular_test", to: "angular_test#index"
  get "fake_billing", to: "fake_billing#show"
end
```

FakeBillingController 将使用 Faker 根据*持卡人 ID* 返回预设数据。

```ruby
angular-async/start/shine/app/controllers/fake_billing_controller.rb
class FakeBillingController < ApplicationController
  skip_before_action :authenticate_user!
  def show
    if params[:cardholder_id]
      sleep 3
      render json: {
        lastFour: Faker::Business.credit_card_number[-4..-1],
        cardType: Faker::Business.credit_card_type,
```



expirationMonth: Faker::Business.credit_card_expiry_date.month,
expirationYear: Faker::Business.credit_card_expiry_date.year,
detailsLink: Faker::Internet.url,
}
else
  head :not_found
end
end
end

我们使用 `sleep` 来模拟支付处理器的缓慢响应。这将让我们看到我们设计的用户界面的效果。我们应该会看到客户详情快速弹出，稍后出现信用卡信息。这将更接近真实世界的情况，同时也让我们能够验证对各种 Ajax 调用的异步处理是否按预期进行。

在设置好模拟的支付处理器之后，我们可以编写嵌套的 Angular 控制器，我们称之为 `CustomerCreditCardController`。它的工作方式与 `CustomerDetailController` 类似，我们将使用 `$resource` 创建 `CreditCardInfo` 对象，该对象将访问我们之前创建的信用卡端点，然后使用它来获取信息。

尽管我们使用 Rails 模拟了第三方支付处理器，但 `$resource` 并不限于 Rails 端点。它适用于任何符合 RESTful 规范的 HTTP 端点。如果我们正在集成一个真实的支付处理器，并且他们的 API 与 Rails 的工作方式类似，我们的代码将与这里的代码一样工作（当然，`$resource` 具有高度灵活性，可以配置来处理几乎任何情况）。

以下是 `CustomerCreditCardController` 的实现（我们现在将使用一个硬编码的持卡人 ID，并在本章后面的章节中了解如何获取真实值）：

```javascript
// angular-async/start/shine/app/assets/javascripts/customers_app.js
app.controller("CustomerCreditCardController", [
          "$scope", "$resource",
  function($scope , $resource) {
    var CreditCardInfo = $resource('/fake_billing.json')
    $scope.creditCard = CreditCardInfo.get({ "cardholder_id": 1234})
  }
]);
```

这足以让我们在 UI 中实现功能。为此，我们将在其子元素应由 `CustomerCreditCardController` 管理的元素上使用 `ng-controller`。这样做将使放入 `CustomerCreditCardController` 的 `$scope` 的任何内容对该标记可用，但*不*能在其外部使用，从而实现我们想要的分离。

这是我们的模板，包括我们如何使用暴露的 `creditCard` 对象。

```html
<!-- angular-async/start/shine/app/assets/javascripts/templates/customer_detail.html -->
<div class="col-md-6">
    <article class="panel panel-default billing-info">
        <header class="panel-heading">
            <h2 class="h4">
                账单信息
            </h2>
        </header>
        <section class="panel-body">
            <article ng-controller="CustomerCreditCardController">
                <div class="row">
                    <div class="col-md-7">
                        <p class="h4">
                            ****.****.****-{{creditCard.lastFour}}
                            <span class="label label-success">
                                {{creditCard.cardType}}
                            </span>
                        </p>
                        <p class="h5">
                            <label>有效期至:</label>
                            {{creditCard.expirationMonth}}/{{creditCard.expirationYear}}
                        </p>
                    </div>
                    <div class="col-md-5 text-right">
                        <a href="{{creditCard.detailsLink}}"
                           class="btn btn-lg btn-default">
                            查看详情...
                        </a>
                    </div>
                </div>
            </article>
            <!-- 账单地址的其余标记... -->
        </section>
    </article>
</div>
</div></form>
```

随着我们的 UI 连接到嵌套控制器，我们可以重新加载页面并看到一切正常运行。一切看起来都一样，但你应该看到客户详情快速加载，然后在短暂的停顿后，信用卡信息出现。这表明我们具备了为用户提供最佳体验*并且*在此过程中保持代码组织的构建模块。

你会注意到我说的是“构建模块”。当前实现存在两个问题。首先，在请求进行期间，应用程序只是无所作为，没有提供任何关于它正在做什么的指示。其次，当用户等待数据时，他们会看到信用卡信息处于一种奇怪的空白状态。例如，如果我们没有可用的链接，为什么应该显示“查看详情”按钮？

![](img/b4e857d1863b7452330f13fed81e7cd5_204_0.png)

虽然我们仍然需要获取 `cardholder_id` 的实际值到我们的控制器中，但让我们先解决 UI 问题。我们可以通过结合 Angular 暴露的关于 Promise 解析状态的属性，以及 Bootstrap 的 `progress` 组件来实现这一点。

#### 在数据加载时使用 Bootstrap 的进度条

在传统应用程序中，视图在服务器上生成，在页面加载缓慢时你会免费获得合理的用户体验。大多数浏览器在页面渲染期间会有某种加载动画或消息提示。虽然不是很好，但总比没有强。

在大量使用像 Angular 这样的前端框架时，我们不再获得那部分 UI。正如我们在客户详情页面上看到的，没有任何迹象表明正在发生任何事情。用户可能会认为应用程序已损坏或挂起。我们想解决这个问题。

我们需要做两件事。首先，我们需要知道如何检测 Ajax 调用是否仍在进行中或是否已完成。我们将把它用于第二步，即如果调用仍在进行中，则渲染加载动画。

##### 基于 Ajax 调用状态动态渲染内容

我们已经看到如何使用 `ng-if` 指令显示或隐藏 DOM 的部分。我们需要知道的是，在 Ajax 调用进行期间使用什么表达式来显示或隐藏我们的 UI。正如你回忆的，`$resource` 创建一个工厂（在我们的例子中是 `CreditCardInfo`），它返回一个 Promise，这意味着 `$scope.creditCard` 是一个 Promise，当 Ajax 调用完成时会解析。

在 `$resource` 的文档中，你会看到所有此类对象都包含 `$resolved` 属性，它在 Ajax 调用进行期间为 false，在完成后为 true。

要使用它，请创建两个 div。第一个包含我们的加载动画。当 `$resolved` 为 false 时显示。第二个包含现有的信用卡信息 UI。

```html
<!-- angular-async/progress/shine/app/assets/javascripts/templates/customer_detail.html -->
<article ng-controller="CustomerCreditCardController">
    <div class="row">
        <div ng-if="!creditCard.$resolved">

            <!-- 加载动画将放在这里 -->

        </div>
        <div ng-if="creditCard.$resolved">

            <!-- 信用卡信息组件 -->

</article>
```

因为 Angular 正在监视 `$resolved`，当它从 false 变为 true 时，加载动画将被隐藏，并且包含我们从服务器获取的所有数据的 UI 将被显示。

我们只需要创建一个加载动画。

##### 使用动画进度条作为加载动画

网络上有无数的加载动画，有些是纯 CSS，有些需要 JavaScript。为了保持我们不编写任何 CSS 的主题，我们将使用 Bootstrap 的进度条组件。[^5] 它具有许多功能，包括动画。

虽然我们的 Ajax 调用的进度是不确定的，但 Bootstrap 的进度条可以作为不确定的进度指示器或加载动画。我们将简单地创建一个进度为 100% 的进度条，并对其进行动画处理，覆盖标签“Loading”。使用自定义 CSS，我们可能会做得更好，但考虑到手头的工具，这已经相当不错了。

[^5]: [http://getbootstrap.com/components/#progress](http://getbootstrap.com/components/#progress)

我们希望给进度条一些空间，以免它挤满面板。我们可以使用我们在第 8 章“设计出色的 UI”（第 137 页）中讨论的网格来实现这一点。我们将让进度条占据可用的 12 个网格单元格中的 10 个，并使用辅助类 `col-md-offset-1`，它将包含进度条的单元格偏移一个单元格，实际上将其居中在面板中，每边各有一个单元格的填充。

在我们的单元格内，我们将放入进度条的代码，如下所示：

```html
<!-- angular-async/progress/shine/app/assets/javascripts/templates/customer_detail.html -->
<div class="col-md-10 col-md-offset-1">
    <aside class="progress">
        <div class="progress-bar progress-bar-striped active"
             style="width: 100%">
            加载中...
        </div>
    </aside>
</div>
```

你会注意到我们稍微违反了“不使用 CSS”的规则，因为进度条的内部 div 上有一个 style 元素。这是 Bootstrap 知道要渲染多少进度的方式。它不是非常复杂，但它是在 HTML5 `progress` 元素广泛使用之前设计的（我们不能使用它，因为它的默认样式与 Bootstrap 的冲突，并且会消除我们此功能所需的动画）。但是，它看起来相当不错，并解决了我们的问题。这是一个很好的例子，在不引入复杂性的情况下，调整我们的工具以满足我们的需求。

正如第 186 页的截图所示，加载详情页面现在会显示一个动画进度条。

几秒钟后，Ajax 调用完成，你应该会看到信用卡信息 UI，其中包含来自后端的所有数据。

我们用很少的代码就能为自己和用户取得这样的成就，真是太神奇了。我们正在从后端异步获取数据，没有回调地狱，并且在慢速加载的资源可用时为用户提供体面的体验。我们几乎立即显示客户详情，并使用加载动画让用户知道信用卡信息即将到来。



#### 在控制器之间传递数据

目前，我们为 `cardholder_id` 使用了一个硬编码的值，但尚未解释它是什么。在我们模拟的支付处理后端中，我们需要传递一个标识符，以指明要显示谁的信用卡信息。

为简单起见，让我们假设在我们的假想系统中，在使用支付处理器创建信用卡信息时，我们明确声明持卡人的 ID 与我们在 `CUSTOMERS` 表中使用的内部 ID 相同。因此，从我们的控制器作为 `customer_id` 返回的值，就是应当用于 `cardholder_id` 的值。

既然如此，我们如何在 `CustomerCreditCardController` 内部获取我们正在查看的客户 ID 呢？我们可以像在 `CustomerDetailController` 中那样，从路由参数中提取它，但这感觉不对，因为这是在复制代码。它也使得我们的 `CustomerCreditCardController` 与视图和路由配置更加紧密耦合。

另一种选择是访问 `$scope`。因为我们将 `CustomerCreditCardController` 配置为嵌套在由 `CustomerDetailController` 驱动的视图中，Angular 会传入一个作用域，该作用域包含与 `CustomerDetailController` 中相同的数据。这意味着，如果我们在 `CustomerCreditCardController` 内部访问 `$scope.customer`，它将与 `CustomerDetailController` 处理的是同一个对象。

这种方法并不理想，因为它维持了我们两个控制器之间的紧密耦合。如果我们可以避免的话，`CustomerCreditCardController` 不应该要求必须嵌套在与 `CustomerDetailController` 相关的视图内部。`CustomerCreditCardController` 的解耦程度越高越好，这既有利于理解代码，也有利于测试。

我们可以采取的替代方案是使两个控制器之间的依赖关系更加明确。这意味着 `CustomerCreditCardController` 和 `CustomerDetailController` 根本不需要了解彼此的存在，从而使我们能够更轻松地处理这两个类。

为此，我们将使用指令 `ng-init`。`ng-init` 与 `ng-controller` 用于同一个元素，并允许你执行可以访问两个作用域的代码。实际上，我们可以使用 `CustomerDetailController` 公开的数据，并将其传递给 `CustomerCreditCardController` 公开的函数，如下所示：

```
<article ng-controller="CustomerCreditCardController"
         ng-init="setCardholderId(customer_id)">
```

将此逻辑放在视图中可能看起来有些奇怪，而且 Angular 文档确实警告不要过度使用此指令，但它为我们的问题提供了一个很好的解决方案。它将耦合两个控制器的代码放在了实际存在耦合的地方：视图中。

首先，我们将在 `CustomerCreditCardController` 中创建一个函数，该函数可用于 `ng-init` 来设置客户 ID。此函数将发起对支付处理后端的调用。

```
angular-async/ng-init/shine/app/assets/javascripts/customers_app.js
app.controller("CustomerCreditCardController", [ "$scope","$resource",
  function($scope , $resource) {
    var CreditCardInfo = $resource('/fake_billing.json')
    $scope.setCardholderId = function(cardholderId) {
      $scope.creditCard = CreditCardInfo.get(
        { "cardholder_id": cardholderId}
      )
    }
  }
]);
```

注意我们如何使用名称 `setCardholderId` 而不是 `setCustomerId`。这强化了这两段代码的解耦特性——`CustomerCreditCardController` 不应该需要知道我们在支付处理器的系统中使用客户 ID 作为持卡人 ID。

看起来我们可以在 `ng-init` 中调用此函数，像这样：

```
<article
    ng-controller="CustomerCreditCardController"
    ng-init="setCardholderId(customer.customer_id)">
```

然而，这行不通，因为 `customer` 是一个 promise，因此最初不会有 `customer_id` 的值。幸运的是，客户 ID 不是我们必须等待 Ajax 响应的值。由于它是 `routeParams` 的一部分，`CustomerDetailController` 无需访问后端即可访问它。我们可以简单地从 `CustomerDetailController` 公开此值，然后在 `ng-init` 中使用它。

首先，我们将通过 `$scope` 向视图公开客户 ID。

```
angular-async/ng-init/shine/app/assets/javascripts/customers_app.js
app.controller("CustomerDetailController", [
    "$scope", "$routeParams", "$resource",
    function($scope, $routeParams, $resource) {
        $scope.customerId = $routeParams.id;
        var Customer = $resource('/customers/:customerId.json')

        $scope.customer = Customer.get({ "customerId": $scope.customerId})

        // 控制器的其余部分...
    }
]);
```

现在，我们可以在 `ng-init` 中使用它了：

```
angular-async/ng-init/shine/app/assets/javascripts/templates/customer_detail.html
<article
    ng-controller="CustomerCreditCardController"
    ng-init="setCardholderId(customerId)">
    <div class="row">
        <div ng-if="!creditCard.$resolved">
```

有了这个设置，我们就将持卡人 ID 传递给了模拟支付处理器，从而使我们所有的代码保持分离和解耦，但仍然能够从所有正确的地方获取数据。这完成了我们查看客户详情的功能，但考虑到这种新的 Ajax 调用方式，值得重新审视我们的测试设置。

### 测试使用 Angular-Resource 的控制器

在第 6 章“测试这个花哨的新代码”（第 83 页）之前，我们的 Angular 代码使用 `$http` 发起 Ajax 调用。我们的测试使用 `$httpBackend` 来模拟控制器和服务器之间的 HTTP 交互。现在我们使用 `angular-resource`，这还能用吗？

简短的回答是：能用。因为 `angular-resource` 底层使用的是 `$http`，所以相同的技术仍然适用。事实上，你可以利用这些信息将 `CustomerSearchController` 重构为使用 `angular-resource`。

因为 `angular-resource` 要求我们理解 promise，所以让我们通过 `CustomerCreditCardController` 的一个基本测试来讲解，以便清楚地了解 promise 如何与我们的测试交互。

首先，我们像往常一样设置测试：

```
angular-async/ng-init/shine/spec/javascrpts/cu ... trollers/customer_credit_card_controller_spec.js
describe("CustomerCreditCardController", function() {
  describe("Initialization", function() {
    var scope      = null,
        cardholderId = 42,
        controller  = null,
        httpBackend = null,
        cardInfo    = { lastFour: '4321',
                       cardType: 'visa',
                       expirationMonth: 3,
                       expirationYear: 2018,
                       detailsLink: 'http://billing.example.com/foo' };

    beforeEach(module("customers"));

    beforeEach(inject(function ($controller,
                                $rootScope,
                                $httpBackend) {
      scope       = $rootScope.$new();
      httpBackend = $httpBackend;

      httpBackend.when('GET',
                       '/fake_billing.json?cardholder_id=' + cardholderId
      ).respond(cardInfo);

      controller = $controller("CustomerCreditCardController", {
        $scope: scope
      });
    }));
    // 测试将放在这里...
  });
});
```

从突出显示的部分可以看出，尽管我们的控制器实际上并没有使用 `$http`，但我们使用 `$httpBackend` 的方式与之前相同。

为了编写测试，我们首先编写一个测试，断言在控制器初始化时没有任何反应——如果 `setCardholderId` 未被调用，则不会发起任何 Ajax 调用。

```
angular-async/ng-init/shine/spec/javascripts/cu...trollers/customer_credit_card_controller_spec.js
it("does not hit the backend initially", function() {
    expect(scope.creditCard).not.toBeDefined();
});
```

这个测试看起来很简单，但如果在控制器初始化期间进行了任何 Ajax 调用，它就会失败。下一个测试针对的是控制器的实际行为，我们将在此逐步讲解 promise 何时被解析，以便清楚地了解所有这些是如何工作的。

```
angular-async/ng-init/shine/spec/javascripts/cu...trollers/customer_credit_card_controller_spec.js
it("when setCardholderId is called, hits back-end", function() {
    scope.setCardholderId(cardholderId);
    expect(scope.creditCard).toBeDefined();
    expect(scope.creditCard.lastFour).not.toBeDefined();
    httpBackend.flush();
    expect(scope.creditCard).toEqualData(cardInfo);
});
```

1.  这里我们通过直接调用公共函数 `setCardholderId` 来模拟 `ng-init` 中发生的事情。调用此函数后，Ajax 调用将处于进行中状态，而 `$scope.creditCard` 底层的 promise *尚未*解析。
2.  虽然我们通常不会测试 Angular 底层的 promise 系统，但我们在测试中可以看到它在起作用。这里我们看到 `scope.creditCard` *已*定义。
3.  在这里，我们可以看到尽管 `scope.creditCard` 已定义，但它没有设置任何属性。同样，你可能不会在实际测试中这样做，但它确实演示了操作顺序。
4.  这一行通过使用我们之前见过的 `httpBackend.flush()` 来模拟 Ajax 调用的完成。此时 promise 已解析，我们期望 `$scope.creditCard` 包含数据。
5.  最后，我们可以断言我们从服务器获取了数据。`scope.creditCard` 现在包含了我们期望的所有数据。

Promise 在你的生产代码中可能有点令人困惑，在测试代码中则更加令人困惑，因为你必须手动推进每一步才能看到 promise 被创建然后被解析。



值得指出的是，控制器的分离如何使我们的测试变得更简单。想象一下，如果我们把`CustomerCreditCardController`的所有代码都放到`CustomerDetailController`中，我们的测试将会更加复杂。它们将需要模拟两个HTTP调用才能确保一切正常工作。通过关注点分离和解耦，我们的控制器变得更容易测试。

## 下一步：将更改发送回服务器

在本章中，你学习了如何使用`angular-resource`轻松地从我们的Rails应用（以及第三方支付处理器）获取数据，并使用承诺（promises）在数据可用时将其展示给用户。但查看数据只是你需要学习的一部分。

在下一章中，我们将添加功能，允许用户编辑部分数据，并将其发送回服务器自动更新。你将更多地了解Angular的绑定，并学习如何处理我们呈现的客户详情视图与支持它的实际数据库模型之间的差异。

## 第11章

### 用Angular处理表单和验证

到目前为止，我们将应用程序视为信息的生产者，因为它快速、轻松且以可用的方式显示数据。但应用程序也需要消费信息，这正是我们将在本章中讨论的内容。到目前为止，我们设计了一个复杂的表单，向用户显示有关客户的一些信息，下一步是让用户修改这些信息。

一个典型的Rails应用程序可以访问Active Record和视图中的各种辅助工具，以提供良好的用户体验。你可以指定某个字段是必需的或必须匹配特定格式（例如，我们在[第1章，使用Bootstrap和Devise创建美观的登录页面，第1页]()中与Devise一起使用的验证器）。由于我们依赖Angular来渲染表单，我们无法访问Rails的所有功能来让用户更新数据。

本章将向你展示如何获得同样的好处，并为用户提供同样出色的体验，但使用的是Angular的表单支持以及Bootstrap的字段验证样式。这将真正考验你作为全栈开发人员的能力，因为Angular和Bootstrap并非设计为协同工作，因此让它们一切正常运行会有些棘手。

要理解如何做到这一点，你将首先了解*绑定*，这是Angular管理动态值的核心，也是`ng-model`的基础。然后，你将在此基础上探索Angular的表单支持。*Angular表单*为绑定生命周期提供了各种钩子，允许你检测值何时已更改、注入验证，以及通常管理你的前端代码。

从那里，你将学习如何将Angular表单与Bootstrap的样式一起使用，以便你的表单字段能够正确地向用户指示其有效或无效状态。然后，你将看到如何将数据保存回服务器。你还将看到Rails的验证器与这一切的关系。

但首先，让我们探索绑定。

#### 使用绑定管理客户端状态

在[第10章，异步加载数据，第171页](https://it-ebooks.info/chapter/10)中，我们看到了Angular如何使用绑定来检测模型中的更改，以及它如何在视图中更新这些更改。Angular的绑定是*双向*的，意味着表单上的更改也会反映回模型。

我们在[第5章，使用AngularJS构建动态UI，第61页](https://it-ebooks.info/chapter/5)中创建Angular测试应用程序时见证了这一点。如果你回想一下，我们的应用程序将在文本字段中输入的任何内容渲染为*h1*标签的值。正是Angular的绑定使之成为可能。

现在我们将允许用户编辑表单中的字段，我们需要更详细地了解绑定的工作原理。表面上看，当用户编辑表单字段时，该字段的值会被复制回模型。虽然确实如此，但情况远不止于此。

Angular的绑定会跟踪控件的详细状态：

- *有效 vs. 无效*：Angular将跟踪字段的有效性，并且*不会*将无效值同步回模型。它可以使用HTML5验证（如`required`¹）或你编写的自定义验证器来做到这一点。
- *脏 vs. 洁净*：如果用户尚未与控件交互，则该控件是*洁净*的，否则是*脏*的。Angular会跟踪这一点，你可以利用它来避免向用户显示一个带有大量必填字段错误标志的新空白表单。
- *已触摸 vs. 未触摸*：如果控件已*失去焦点*（例如，用户已使用Tab键离开它），则它已被*触摸*，否则未触摸。Angular也可以跟踪这一点（你可以利用它仅在用户完成与控件交互后同步值或显示错误）。

1. [http://www.w3.org/TR/2011/WD-html5-20110525/common-input-element-attributes.html#attr-input-required](http://www.w3.org/TR/2011/WD-html5-20110525/common-input-element-attributes.html#attr-input-required)

#### 使用Angular表单验证用户输入

Angular允许你编写由外部异步调用产生的验证。当你需要访问服务器进行验证时，这非常有用。

到这一点，这个功能列表对你来说应该不足为奇，因为它复杂而强大——这是对Angular总体的一个绝佳描述。在下一节中，我们将通过将HTML5验证器应用于我们的标记来使用这些功能。这将把Angular的验证添加到我们的表单中。

除了我们之前讨论的绑定属性外，Angular还提供了复杂的功能来与表单数据交互。²我们可以使用这些功能，利用HTML5的验证对我们的输入字段实现各种验证。例如，我们可以使用`required`来指示一个字段是必需的，如下所示：

```
<input type="text" name="first_name" required>
```

HTML5验证，因此也是Angular的表单验证，可以做的不仅仅是要求提供值。以下是我们将要实施的验证，并且不需要太多代码就能让它们工作：

- 名字、姓氏和用户名是必需的。
- 电子邮件是必需的，并且应该看起来像一个电子邮件地址。
- 地址和城市是必需的。
- 州应该正好是两个大写字母。
- 邮政编码应该正好是五位数字。

要实施这些验证，我们首先需要添加必要的标记来指示每个字段的验证是什么。接下来，我们将确切地看到这些信息如何暴露给我们的JavaScript代码，最后添加一个提交按钮，该按钮仅在所有字段都有效时启用。这将演示Angular表单验证的工作机制，以便我们准备好在下一节中设置已验证字段的样式。

##### 添加验证标记

Angular的内置验证记录在它们所应用的每个输入组件上。³由于我们几乎只使用文本字段，我们将使用`input type="text"`的验证器。⁴

2. https://docs.angularjs.org/guide/forms
3. https://docs.angularjs.org/api/ng/input
4. https://docs.angularjs.org/api/ng/input/input%5Btext%5D

当然，我们的电子邮件字段应该使用新的HTML5 `input type="email"`，因为这将触发Angular的电子邮件模式匹配验证。所以，让我们转换那个字段：

```
angular-forms/start/shine/app/assets/javascripts/templates/customer_detail.html
<div class="form-group">
  <label class="sr-only" for="email">Email</label>
  <input type="email" class="form-control" required
         name="email" ng-model="customer.email">
</div>
```

你还会注意到我们使用了HTML5的`required`属性。Angular也会获取它，并用它来验证此字段是否有值。

使用HTML5验证会产生一个问题，因为浏览器也会尝试验证这些值。由于Angular将处理这个问题，我们需要使用`novalidate`属性在表单元素上禁用浏览器验证：

```
<form novalidate>
  <div class="row">
    <!-- 标记的其余部分 -->
  </div>
</form>
```

解决这个问题后，我们可以继续为其余字段添加验证。对于名字、姓氏、用户名、地址和城市字段，我们只需要像这样使用`required`：

```
angular-forms/start/shine/app/assets/javascripts/templates/customer_detail.html
<div class="form-group">
  <label class="sr-only" for="first-name">
    First Name
  </label>
  <input type="text" class="form-control" required
         name="first_name" ng-model="customer.first_name">
</div>
```

其他字段的标记应该看起来类似。

对于州和邮政编码字段，我们仍然使用`required`，但也会使用HTML5的`pattern`属性，它允许我们指定一个正则表达式，字段的值必须匹配该表达式。对于州字段，正则表达式`[A-Z][A-Z]`应该足以捕获两位数的州代码。对于邮政编码字段，`\d\d\d\d\d`将捕获美国邮政编码所需的五位数字。

```
angular-forms/start/shine/app/assets/javascripts/templates/customer_detail.html
<div class="col-md-2">
  <div class="form-group">
    <label class="sr-only" for="state">State</label>
    <input type="text" class="form-control"
```



##### 访问和处理验证结果

通过对标记语言进行这些小改动，我们可以防止无效的提交。当一个绑定字段的值无效时，Angular 会将该字段对应的模型属性设置为 undefined。我们可以检查 `$scope.customer` 的所有属性是否都已定义，并且只在此情况下提交给服务器。

这样做有两个缺点：一是需要大量代码，如果表单字段发生变化就需要修改；二是无法提供良好的用户体验。我们希望在用户填写表单时，就在表单上显示问题所在，并提供一些信息说明用户需要做什么来修复问题。Angular 为我们提供了这一切，通过一个 NgFormController 实例。

可以随时查询 NgFormController 来获取表单验证的当前状态（以及其他信息）。为了获取它，我们只需要给表单元素添加一个 name 属性：

```
angular-forms/start/shine/app/assets/javascripts/templates/customer_detail.html
<form novalidate name="form"><div class="row">

    <!-- 剩余的标记 -->

</div></form>
```

现在，我们可以在控制器中访问一个名为 `$scope.form` 的对象。我们可以通过调用 `$valid` 函数来询问表单是否有效（注意前导的 `$`，Angular 经常用它来表示 Angular 提供的函数）。这个函数类似于 Active Record 提供的 `valid?` 方法，有一个小例外：`$valid` 是一个属性，随着数据变得有效或无效而变为 true 或 false。正如你所记得的，`valid?` 是一个只有在被调用时才会检查有效性的方法。

让我们试试看。在 `app/assets/javascripts/customers_app.js` 中，这样实现 `save`：

```
$scope.save = function() {
  alert($scope.form.$valid);
}
```

如果你搜索一个客户然后点击“保存更改”，你应该会看到一个 JavaScript 弹窗，显示消息 true。然后，如果你根据我们的规则和标记修改数据使其无效，再次点击，你会看到 false。这已经是一种比遍历每个值查找 undefined 更好的验证方式了。

然而，NgFormController 提供了更多功能。就像 Active Record 的 Errors 类一样，我们可以访问关于每个字段具体问题的详细信息。对于表单中的每个字段，NgFormController 上都有一个对应的对象。*这些*对象提供了大量关于字段的数据，包括表示字段值是否有效的属性 `$valid`，以及描述错误的 `$error` 对象。

让我们看看实际效果。我们将更新 save 函数，显示关于 email 字段有效性的信息。

```
$scope.save = function() {
  if ($scope.form.email.$valid) {
    alert("Email is valid");
  } else if ($scope.form.email.$error.required) {
    alert("Email is required");
  } else if ($scope.form.email.$error.email) {
    alert("Email must look like an email");
  }
}
```

有了这个，我们来尝试 email 字段的不同值。Angular 会在我们字段的 `$error` 对象中设置键，以指示问题所在。我们将在下一节中看到如何使用这些键。

除了向用户显示来自 `$error` 的错误信息外，我们还将使用 Bootstrap 来改善用户体验。我们目前使用的 JavaScript 弹窗体验并不好，所以我们会改进它们。

##### 使用 Bootstrap 为无效字段添加样式

现在我们可以检测哪些字段无效（以及原因），我们希望向用户显示这些信息，以便他们纠正问题。我们可以在屏幕顶部显示错误列表，但我们可以做得更好。Bootstrap 提供了允许我们高亮显示有效和无效字段以及显示错误消息的类。

Bootstrap 将此称为 *反馈*。为了显示前面显示的错误状态，我们将向包含表单元素的 div 添加类 `has-feedback` 和 `has-error`。为了确保错误消息文本采用相同的红色样式，我们将把它放在一个使用 `help-block` 类的 `p` 标签内：

```
<div class="form-group has-feedback has-error">
  <input type="email" class="form-control">
  <p class="help-block">
    This should be an email address
  </p>
</div>
```

对于有效状态，我们将在 div 上使用类 `has-feedback` 和 `has-success`：

```
<div class="form-group has-feedback has-success">
  <input type="email" class="form-control">
</div>
```

要使用这些功能，我们必须知道两件事：消息从哪里来，以及如何有条件地设置表单元素的样式。

###### 显示错误消息

根据我们目前的知识，我们可以有条件地显示错误消息，如下所示：

```
<p class="help-block" ng-if="form.email.$invalid">
  <span ng-if="form.email.$error.required">Email is required</span>
  <span ng-if="form.email.$error.email">Email must look like an email</span>
</p>
```

Angular 有一个名为 *Angular Messages* 的模块，它使这件事变得更容易一些，并允许我们这样写：

```
<p class="help-block" ng-messages="form.email.$error">
  <span ng-message="required">Email is required</span>
  <span ng-message="email">Email must look like an email</span>
</p>
```

我们将通过向 *Bowerfile* 添加 *angular-messages* 来安装它：

```
angular-forms/bootstrap/shine/Bowerfile
asset 'bootstrap-sass-official'
asset 'angular-mocks'
asset 'angular-route'
asset 'angular-resource'
asset 'angular-messages'
asset 'angular', '~> 1.5'
resolution 'angular', '1.5'
```

然后我们用 `rake bower:install` 安装它，并将其添加到 *app/assets/javascripts/application.js*：

```
angular-forms/bootstrap/shine/app/assets/javascripts/application.js
//= require angular
//= require angular-route
//= require angular-resource
//= require angular-messages
//= require angular-rails-templates
//= require_tree ./templates
//= require_tree .
```

正如我们在第 121 页的 *安装 Angular 的路由* 中看到的，我们必须翻译模块的名称，以便将其添加到代码中，表明它是 Angular 应用的依赖项。我们将使用的翻译名称是 `ngMessages`：

```
angular-forms/bootstrap/shine/app/assets/javascripts/customers_app.js
var app = angular.module(
  'customers',
  [
    'ngRoute',
    'ngResource',
    'ngMessages',
    'templates'
  ]
);
```

现在我们可以将此代码添加到每个表单元素中：



angular-forms/bootstrap/shine/app/assets/javascripts/templates/customer_detail.html

```html
<label class="sr-only" for="email">Email</label>
<input type="email" class="form-control" required
        name="email" ng-model="customer.email">
<p class="help-block" ng-messages="form.email.$error">
  <span ng-message="required">Email is required</span>
  <span ng-message="email">Email must look like an email</span>
</p>
```

请注意，根据我们在该字段上添加的验证规则，我们必须为 `ng-message` 使用不同的值。例如，运费邮编字段将如下所示：

```html
<label class="sr-only" for="shippingZip">Zip</label>
<input type="text" class="form-control"
    required pattern="\d\d\d\d\d"
    name="shippingZip" ng-model="customer.shipping_zipcode">
<p class="help-block" ng-messages="form.shippingZip.$error">
  <span ng-message="required">Zip is required</span>
  <span ng-message="pattern">Zip must be five digits</span>
</p>
```

一旦我们将这段代码添加到其余的表单字段中，用户就能获得关于他们操作错误的极佳反馈。不过，我们还需要使用之前讨论过的 `has-feedback` 类来对错误进行视觉上的高亮。

###### 条件性地设置表单元素样式

我们希望将无效字段显示为红色，有效字段显示为绿色，但不希望对任何值尚未被触及或更改的字段显示任何特殊高亮。

之所以这样做，是因为在视图模板加载的瞬间，控制器从后端获取值时，字段中会没有值。由于我们将大多数字段配置为必填，在 Ajax 调用完成之前，它们将被视为无效。这就是 `$pristine` 存在的原因。

此外，除非用户确实对字段执行了某些操作，否则我们不想将字段显示为绿色。这就是 `$touched` 发挥作用的地方。

这意味着，显示错误/无效状态的逻辑将要求 `form.email.$invalid` 和 `form.email.$dirty` 同时为真。同样，显示绿色成功状态的逻辑将要求 `form.email.$valid` 和 `form.email.$touched` 同时为真。

那么，我们如何将这种逻辑与 Bootstrap 提供的类连接起来呢？答案是 `ng-class`。`ng-class` 指令允许我们有条件地为元素添加类。

你将为该指令使用的值取决于你试图完成的任务。对于简单用法，我们可以提供一个解析为字符串的表达式。例如：

```html
<div ng-class="'email-' + form.email.$valid">
</div>
```

我们提供给 `ng-class` 的表达式是 `'email-' + form.email.$valid`，如果电子邮件字段无效，它将解析为 `'email-false'`。因此，浏览器将看到以下内容：

```html
<div class="email-false">
</div>
```

不幸的是，Bootstrap 的反馈类不允许我们像这样动态构建类名（或者至少，不涉及大量复杂代码）。因此，我们将使用 `ng-class` 接受的第二种形式，即对象语法。

在这种语法中，值是一个 JavaScript 对象，其中的键代表可能应用于元素的不同类。对于每个键，如果其值解析为真，该键就作为类应用于元素。使用对象语法的上一个示例如下所示：

```html
<div ng-class="{ 'email-false': form.email.$invalid,
                 'email-true': form.email.$valid }">
</div>
```

这种语法对于我们的目的来说要清晰得多。为了标记电子邮件字段，我们将这样做：

```html
<div class="form-group has-feedback" ng-class="{
    'has-error': form.email.$invalid && form.email.$dirty,
    'has-success': form.email.$valid    && form.email.$touched
}">

    <!-- 之前的表单标记... -->

</div>
```

尝试清除电子邮件地址，然后将其更改为非电子邮件，再将其更改为有效的电子邮件地址。你会看到字段将根据值显示为红色或绿色，错误消息也将根据问题动态变化。

![错误样式示例](img/b4e857d1863b7452330f13fed81e7cd5_224_0.png)

这正是我们想要的！我们需要将这些代码行添加到每个字段的 `form-group` 中。这可能感觉有点重复，有一种方法可以使用自定义 *指令* 来提取这个样板代码。这是一个高级主题，我们将在 [第 12 章，深入探讨，第 213 页](http://www.it-ebooks.info) 中简要介绍，但现在，我们将先处理一点重复。

我们应该做的最后一件事是在表单无效时禁用保存按钮。

###### 如果数据无效则禁用保存按钮

作为向用户表明有问题的最后一个指标，如果存在任何验证错误，我们不希望他们能够单击“保存更改”按钮。我们可以分两步完成。首先，我们将使用 `ng-disabled` 指令禁用该按钮。这将向按钮添加 `disabled="disabled"`，Bootstrap 会看到这一点；然后它将以较浅的禁用状态渲染按钮。

```html
<div class="text-right">
    <button ng-click="save()"
            class="btn btn-lg btn-primary"
            ng-disabled="form.$invalid || form.$pristine">
        保存更改
    </button>
</div>
```

请注意，我们还在表单处于原始状态时将其禁用。在这种情况下，没有数据被更改，也没有任何内容需要保存到服务器。

我们还将更改 `save` 函数，使其在表单无效时为空操作。

```javascript
$scope.save = function() {
    if ($scope.form.$valid) {
        alert("保存！");
    }
}
```

这严格来说不是必需的，因为浏览器应该禁用按钮。但这样做没有坏处，并且可以防止我们的控制器代码因视图更改而中断。

我们的表单现在可以正常工作并且看起来很棒。用户可以清楚地看到字段何时有效或无效，并在相关字段处获得解释问题的消息。我们需要做的最后一件事是将数据实际保存回服务器。

#### 将数据保存回服务器

通常，保存回服务器不会太有趣，因为我们可以直接发布一个 JSON 数据块，Rails 期望将其传递给 Active Record 的 `update` 方法。如果你还记得，我们的 `CustomerDetail` 类是由一个物化视图而非普通表支撑的。这意味着我们不能在其上调用 `update`，因为你不能更新物化视图。

这意味着我们必须弄清楚如何将数据从我们非规范化的 `CustomerDetail` 中取出，并放入数据库中的正确位置。但首先，让我们设置好 Angular 应用程序和 Rails 后端以接收数据。

##### 将数据发送回服务器

首先，让我们为 `CustomersController` 设置 `update` 动作，该动作将接收来自 Angular 应用程序的有效负载以更新客户详情。我们将修改 `config/routes.rb` 中的路由，如下所示：

```ruby
resources :customers, only: [ :index, :show, :update ]
```

我们还将添加一个简单的控制器动作，仅打印出参数：

```ruby
class CustomersController < ApplicationController

    # 控制器的其余部分...

    def update
        puts params.inspect
    end
end
```

最后，我们将修改 `CustomerDetailController` 中的 `save` 函数，以将数据发布到服务器。如你所记得的，我们使用了 `angular-resource` 从后端获取数据。我们从 `Customer.get` 返回的对象包含了 `angular-resource` 提供的用于保存到服务器的函数。在这种情况下，我们想要使用的函数是 `$save()`。注意前面的 `$`，它表示这是一个 Angular 提供的函数。

调用 `$save()` 将通过将 `$scope.customer` 中的数据 POST 到 `/customers.json` 来发送到服务器。这不太符合我们的要求。我们在 Rails 应用程序中设置的路由希望数据通过 PUT 或 PATCH 发送，并且希望它发送到包含客户 ID 的 URL，例如 `/customers.12345.json`。

幸运的是，通过调整我们对 `$resource` 的调用，这些都很容易处理。目前，它看起来像这样：

```javascript
var Customer = $resource('/customers/:customerId.json');
```

当我们调用 `Customer.get` 时，我们作为第二个参数提供了 `:customerId` 的值。由于我们正在调用 `$scope.customer` 上的 `$save()`，Angular 可以在一点帮助下推导出正确的值。`$resource` 的第二个参数是一个描述如何执行此操作的对象。

该对象的键应该是 URL 中所有动态部分。值是字符串，解释如何获取这些值。如果对象键的值以 `@` 开头，这告诉 Angular 在对象本身上查找该属性。因此，`{ "customerId": "@customer_id" }` 指示 Angular 使用我们调用 `$save()` 的对象上 `customer_id` 的值来填充 `:customerId`。

为了处理 HTTP 方法，我们可以使用 `$resource` 的第三个可选参数。这个对象非常灵活，允许从自定义 HTTP 方法（我们需要的）到添加自定义函数和动作的任何事情。在我们的情况下，我们只需要指示 `save` 动作使用 HTTP 方法 PUT。我们可以使用 `{ "save": { "method": "PUT" }}` 来实现这一点。将所有内容整合在一起如下所示：

```javascript
app.controller("CustomerDetailController", ["$scope", "$routeParams", "$resource",
    function($scope, $routeParams, $resource) {
      $scope.customerId = $routeParams.id;
      var Customer = $resource('/customers/:customerId.json',
          {"customerId": "@customer_id"},
          { "save": { "method": "PUT" }});

      // 控制器的其余部分...
    }
]);
```



现在，当我们调用`$scope.customer`上的`$save()`方法时，Angular会在`$scope.customer.customer_id`中查找数据来构造URL，以便使用PUT HTTP方法将其发送回服务器。

`$save()`接受两个参数：一个成功回调函数和一个错误回调函数。目前，我们保持简单，仅用提示框向用户告知操作结果。同时，我们还将在`$scope.form`上调用`$setPristine`和`$setUntouched`，将其重置为正常状态。这将清除因成功修改表单值而产生的任何绿色高亮显示。

```javascript
angular-forms/save/shine/app/assets/javascripts/customers_app.js
$scope.save = function() {
  if ($scope.form.$valid) {
    $scope.customer.$save(
      function() {
        $scope.form.$setPristine();
        $scope.form.$setUntouched();
        alert("Save Successful!");
      },
      function() {
        alert("Save Failed :(");
      }
    );
  }
}
```

我们可以重启应用，导航到一个详情页，修改其中一个字段，然后点击保存。如果我们查看Rails服务器日志，可能会对结果有些失望。

"PUT /customers/217689.json HTTP/1.1" 422 98873 0.2421

我们没有看到预期的参数输出，只得到了一个孤独的422状态码，它表示"无法处理实体"。这是Rails的跨站请求伪造（CSRF）保护机制⁶在妨碍我们。CSRF保护是Rails的一项功能，旨在防止恶意实体利用非GET端点来攻击我们的系统。虽然我们可以将此机制集成到我们的Angular应用中，⁷但Rails关于RequestForgeryProtection⁸的文档建议，对于像我们这样的Ajax请求，最好将其禁用。

我们可以通过在`ApplicationController`中有条件地跳过请求伪造保护来实现这一点：

```ruby
angular-forms/save/shine/app/controllers/application_controller.rb
class ApplicationController < ActionController::Base
  protect_from_forgery with: :exception
  skip_before_action :verify_authenticity_token, if: :json_request?
  before_action :authenticate_user!

  protected

    def json_request?
      request.format.json?
    end
end
```

如果再次尝试保存更改，我们应该能在日志中看到我们传递的参数：

{ "customer_id"=>217689, "first_name"=>"Bobby", "last_name"=>"Abernathy", "e...

现在，我们只需将这些数据保存到数据库中即可。

##### 从物化视图向数据库保存数据

如你所知，这些数据来自`CustomerDetail`类，该类由一个物化视图支撑。因此，我们不能直接调用`update`，因为我们无法使用SQL的UPDATE命令来更新物化视图。但我们仍然希望控制器代码看起来尽可能像标准的Rails代码。所以，我们计划重写`CustomerDetail`中的`update`方法来处理必要的逻辑，这样我们的控制器就能像一个典型的Rails控制器。

```ruby
angular-forms/save/shine/app/controllers/customers_controller.rb
def update
  customer_detail = CustomerDetail.find(params[:id])
  customer_detail.update(params)
  head :ok
end
```

请注意，我们只是返回了一个HTTP 200 (`:ok`) HEAD响应。实际上没有任何数据需要返回给调用者，因此这足以让我们的Angular应用知道所有数据都已正确保存。

现在，我们需要在`CustomerDetail`中实现`update`方法。为保持简单，我们将使用负载中的ID来查找`Customer`和两个`Address`记录，然后使用它们的`update`方法进行更新。

我们需要一个辅助方法来转换键名，例如将`billing_street`转换为`street`，因为两个地址属于同一类。

```ruby
angular-forms/save/shine/app/models/customer_detail.rb
class CustomerDetail < ActiveRecord::Base
  # 类的其余部分...
  def update(params)
    Customer.find(self.customer_id).update(
      params.permit(:first_name, :last_name, :username, :email))

    Address.find(self.billing_address_id).update(
      address_attributes(params,"billing"))

    Address.find(self.shipping_address_id).update(
      address_attributes(params, "shipping"))
  end

  private
  def address_attributes(params, type)
    {
      street: params["#{type}_street"],
      city: params["#{type}_city"],
      state: State.find_by_code(params["#{type}_state"]),
      zipcode: params["#{type}_zipcode"],
    }
  end
end
```

我们不会在此深入讨论，因为这是你可能已经习惯的简单Rails代码。值得指出的是，像这样的代码正是我们使用物化视图所带来的弊端。这是我们为获得极快查询速度而付出的代价。

如果我们重新加载页面，修改一些数据，然后点击“保存更改”，应该会看到一个表示成功的提示框，并且绿色高亮显示会消失。如果再次重新加载页面（强制Angular应用访问服务器），我们应该能看到数据已成功保存。

我们的客户详情功能完成了！但你可能会想知道Rails验证器。我们完全没有使用它们，实际上，所有验证都是在客户端完成的。通常，你不希望客户端成为唯一验证数据的地方，因为它无法阻止恶意用户（或有缺陷的代码）向服务器提交无效数据。

#### 理解Rails验证器的作用

在正常的Rails应用中，使用验证器至关重要，因为它们与Rails表单辅助方法集成，并提供与我们使用Angular表单支持提供的类似体验。鉴于我们没有使用Rails视图，验证器应该放在哪里？

这里有一些策略和流派，你需要将它们的一些组合应用到日常开发中。

一种流派认为，考虑到Postgres的强大功能，在使用Angular作为前端时，不需要Rails验证器。我们将所有验证都在前端实现，这样用户能获得良好体验并理解数据应有的格式。然后，我们使用Postgres的检查约束（比如我们在第2章“保护登录数据库”第25页创建的那样）来确保永远不会将错误数据写入数据库。

这是最理想的情况，因为它代码重复最少，并且将一切放在最恰当的位置：用户友好的验证位于视图层，对用户有帮助；数据库约束位于数据库层，使任何人难以或不可能将错误数据放入其中。此外，你的数据库很可能比应用代码更长寿，因此让它成为什么是有效数据、什么是无效数据的权威存储是最有意义的。

话虽如此，我们并非总是从零开始，或者可能无法轻松地将所有约束编码为数据库检查约束。例如，我们可能要求用户的电子邮件地址存在于我们用于管理营销活动的第三方系统中。数据库无法检查这一点。让我们的Angular应用检查这一点也可能很困难，因此它需要驻留在我们的中间件中——也就是Rails。

在这些情况下，你可以通过使用表单的`$asyncValidators`属性来使用Rails验证器（或你想要的任何中间件机制）。这个对象的键是你想要在服务器上运行的自定义验证的名称。它们的值是一个函数，该函数接受新值和旧值，并预期返回一个promise。当验证通过或失败时，该promise将相应地解决或拒绝。Angular的NgFormController文档⁹包含一些很好的示例。

通过这个机制，你可以让你的服务器端代码为你进行复杂的检查。

最后一种流派是直接使用Rails进行所有验证。在这种情况下，你需要在Angular应用端做更多工作。你需要为`$save`实现一个失败回调函数，该函数从响应中提取Active Record错误对象，并为每个字段标记返回的错误信息。除非你有很多基于Rails的视图将共享此代码，否则这可能不值得这样做。

⁶ http://guides.rubyonrails.org/security.html#cross-site-request-forgery-csrf
⁷ http://stackoverflow.com/questions/14734243/rails-csrf-protection-angular-js-protect-from-forgery-makes-me-to-log-out-on
⁸ http://api.rubyonrails.org/classes/ActionController/RequestForgeryProtection.html
⁹ https://docs.angularjs.org/api/ng/type/ngModel.NgModelController



### 深入探索

在整本书中，我们实现了一个简单的功能，用于搜索、查看和编辑客户详情。这是一个很好的框架性示例，让我们学到了很多关于全栈开发的知识，从优化数据库到创造卓越的用户体验。希望这能鼓励你深入探索正在使用的工具，你会发现解决日常问题的简便方法。

而 Angular、Postgres 和 Bootstrap 都是*功能强大*的工具。本节将向你介绍更多你会觉得方便但之前篇幅所限未能深入探讨的功能。与前面的章节不同，我们不会将这些内容编织成一个功能开发故事，而是通过简明扼要的示例并附上链接来展示更多信息。将此节视为你未来工作的灵感来源。

#### 解锁 Postgres 的更多力量

在我职业生涯的大部分时间里，我认为 SQL 数据库只是存储简单数据的“笨拙仓库”。Postgres 彻底改变了这种看法，而本节也将为你带来同样的改变。我们将讨论许多高级列类型，如 JSON、数组和枚举类型。然后我们会看到 Postgres 原生支持全文搜索，最后以最平凡但经常需要的任务结束：CSV 导出。

##### 使用高级列类型为数据建模

大多数数据库存储数字和字符串。要存储更高级的结构，如数组或映射，你通常需要用表来创建它们。Postgres 提供了更高级的类型来避免这样做，它们可以节省大量时间。让我们来看几个例子，并展示它们可能如何有用。

#### 数组

假设我们想为 Shine 添加基于角色的安全性。也就是说，一个用户可以拥有零个或多个角色，而 Shine 中的每个操作都要求用户拥有特定的角色。你可能需要 `view_billing` 角色来查看客户的账单信息，或者需要 `edit_customer` 角色来编辑客户数据。

在大多数 SQL 数据库中，你需要创建两个新表。第一个是角色表，第二个是连接用户和角色的连接表（USERS_ROLES）。

![](img/b4e857d1863b7452330f13fed81e7cd5_233_0.png)

在 Postgres 中，你可以避免所有这些，并在 customers 表上添加一个数组字段。这几乎如你所预期那样工作。Active Record 通过在定义列时使用 `array: true` 来支持此数据类型。以下是我们如何将其添加到现有 USERS 表的方法：

```ruby
grab-bag/one/shine/db/migrate/20150820224152_add_roles.rb
class AddRoles < ActiveRecord::Migration
  def change
    add_column :users, :roles, :string, array: true, default: []
  end
end
```

然后我们可以在 Ruby 中像使用普通数组一样使用它：

```ruby
$ rails c
:001 > u = User.first
  User Load (0.8ms)  SELECT "users".* FROM "users" ORDER BY "users"."id"...
=> #<User id: 1, email: "dave@example.com", encrypted_password: "$2a$10$aa...
:002 > u.roles = [ "admin", "edit_customers" ]
=> ["admin", "edit_customers"]
:003 > u.save!
  SQL (0.5ms)  UPDATE "users" SET "roles" = $1, "updated_at" = $2 WHERE "us...
=> true
:004 > u.reload
  User Load (0.6ms)  SELECT "users".* FROM "users" ORDER BY "users"."id"...
=> #<User id: 1, email: "dave@example.com", encrypted_password: "$2a$10$aa...
:005 > u.roles
=> ["admin", "edit_customers"]
:006 > u.roles.include?("admin")
=> true
```

但这还不是全部。数组可以用 SQL 进行搜索。假设我们想找到所有拥有 `edit_shipment` 角色的用户。Postgres 提供了 `@>` 操作符来完成这个任务。

```sql
SELECT
  *
FROM
  users
WHERE
  roles @> ARRAY['edit_shipment'::varchar];
```

`::varchar` 是必需的，它允许 Postgres 将我们数组中的值与我们使用的字面量 'edit_shipment' 进行比较。Postgres 将字符串字面量视为 TEXT 类型，但 Rails 将我们的数组声明为 VARCHAR 数组。

这已经相当方便了，但还可以更好。我们可以为这个数组创建*索引*，这样像前面所示的查询就可以被优化。如果我们有一个很大的 USERS 表，我们会发现查询有点慢。如果我们在查询上使用 `EXPLAIN ANALYZE`，我们会看到令人畏惧的顺序扫描。然而，只要我们使用 `@>` 操作符，就可以通过创建索引来改进查询。

不过，我们不能创建一个普通的索引。Postgres 只有在使用不同的索引类型时才能为数组创建索引。在第 3 章中，我们使用了一个特殊的操作符类创建了索引。索引还有一个我们可以通过同样方式控制的额外维度，称为*索引类型*。[^1] 默认的 B-Tree 索引无法索引数组值。但 GIN 类型可以。GIN[^2] 代表通用倒排索引，与 B-tree 相比，此索引将占用更多磁盘空间，并且创建速度更慢——但它可以索引数组。

```sql
CREATE INDEX
  users_roles
ON
  users
USING GIN (roles)
```

这里的关键部分是 `USING GIN`。有了这个设置，现在的查询非常快，我们的 `EXPLAIN ANALYZE` 表明索引正在被使用：

```sql
sql> EXPLAIN ANALYZE
    SELECT * FROM users
    WHERE roles @> ARRAY['edit_shipment'::varchar];
                                QUERY PLAN
------------------------------------------------------------------------
 Bitmap Heap Scan on admin_users  (cost=9.12..268.20 rows=145 width=...
                                   (actual time=0.073..0.175 rows=145...
   Recheck Cond: (roles @> '{edit_shipment}'::character varying[])
   Heap Blocks: exact=93
   ->  Bitmap Index Scan on admin_users_roles
                      (cost=0.00..9.09 rows=145 width=0)
                      (actual time=0.056..0.056 rows=145 loops=1)
 Index Cond: (roles @> '{edit_shipment}'::character varying[...
Planning time: 0.235 ms
Execution time: 0.219 ms
```

这意味着你可以在一个非常大的表上使用数组，并且仍然能获得出色的性能——这种性能肯定超过使用连接表。

[^1]: http://www.postgresql.org/docs/9.1/static/indexes-types.html
[^2]: http://www.postgresql.org/docs/9.1/static/textsearch-indexes.html

###### HSTORE

我们在数据建模时的另一个常见需求是存储键/值对。在大多数 SQL 数据库中，你需要设置一套通用的表来实现，可能是一个可能的键表，一个可能的值表，以及一个连接表将它们连接到需要它们的表。一个例子可能是用户设置。

![](img/b4e857d1863b7452330f13fed81e7cd5_235_0.png)

HSTORE[^3] 类型可以通过在 USERS 表上使用一个名为 `settings` 的字段来解决这个问题。HSTORE 是一个单层级的键/值存储。Active Record 支持它，并在代码中将其视为 Ruby 哈希。

此类型在 Postgres 中默认不可用，但可以通过 `enable_extension` 命令启用，我们可以在 Rails 迁移中通过 `execute` 来执行。完成后，我们可以使用 `:hstore` 类型创建列：

```ruby
grab-bag/one/shine/db/migrate/20150820231159_add_settings.rb
class AddSettings < ActiveRecord::Migration
  def up
    enable_extension :hstore
    add_column :users, :settings, :hstore, default: {}
  end
  def down
    remove_column :users, :settings
    disable_extension :hstore
  end
end
```

[^3]: http://www.postgresql.org/docs/9.5/static/hstore.html

---

# 所有其他内容

至此，我们的工作完成了！我们创建了一个具有简洁设计、性能良好且提供出色用户体验的高度复杂的页面。这需要掌握 Bootstrap、Angular 和 Postgres 的专业知识才能实现。花点时间在 Shine 上点击浏览，并反思我们所完成的工作。

尽管我们进行了大量的设置并安装了许多软件，但我们几乎没有编写任何代码，而我们应用的每一层都很整洁。我们没有编写任何 CSS，只编写了解决特定问题的 JavaScript：没有使用 hacky 的 `data-` 属性，也没有编写与 DOM 紧密耦合的代码。我们的 Rails 控制器代码看起来就像一个标准的 Rails 控制器，即使它的背后是一个强大的、自动更新的复杂数据物化视图。

还有很多我们可以涵盖的内容。我们仅仅触及了这些技术的冰山一角，但希望你已经开始看到，将 Angular、Bootstrap 和 Postgres 与 Rails 结合使用，可以让你毫不费力地完成大量出色的工作。你可以通过查阅文档并从中获得灵感来不断提升自己。

但在让你踏上征途之前，我想最后再带你看一遍这些技术，展示一些其他的可能性以及你可以用它们做出的惊人之事。下一章是一个“杂物箱”，涵盖了我们之前篇幅所限未能涉及的所有内容。



现在，`settings` 属性的行为类似于 Ruby 的哈希表：

```
$ rails c
:001 > u = User.first
   User Load (2.2ms)  SELECT "users".* FROM "users"  ORDER BY "users"...
=> #<User id: 1, email: "dave@example.com", encrypted_password: "$2a$...
:002 > u.settings[:page_size] = 20
=> 20
:003 > u.save!
   SQL (0.4ms)  UPDATE "users" SET "settings" = $1, "updated_at" = $2 W...
=> true
:004 > u.settings[:page_size]
=> 20
```

要在 SQL 中查询它，可以使用 `->` 操作符，其作用类似于 Ruby 的方括号。

```
sql>  select id,settings from users where (settings->'page_size')::int > 0;
-[ RECORD 1 ]---+-------------------------------
id              | 1
settings        | "page_size"=>"20"

sql> select * from users where (settings->'page_size')::int > 40;
(No rows)
```

注意，我们需要将 `settings->'page_size'` 的结果转换为 `int` 类型，因为 Postgres 将值存储为字符串。你也可以使用 `?` 操作符来检查 HSTORE 字段是否包含某个键：

```
sql>  select id,settings from users where (settings?'page_size');
-[ RECORD 1 ]---+-------------------------------
id              | 1
settings        | "page_size"=>"20"

sql> select * from users where (settings?'foo');
(No rows)
```

HSTORE 的索引选项有限。你可以使用 GIN 索引来辅助 `?` 操作符，也可以使用 B-tree 索引来辅助相等性测试，但目前没有办法为 HSTORE 中的特定键和值创建索引。

尽管如此，这仍然是存储键/值数据的有用数据类型，特别是当你不确定将来可能需要哪些键时。

###### JSON 和 JSONB

有时，你需要存储复杂的、结构化的数据，但这些数据不适合关系模型。它们要么是层级结构，要么没有一个小型的、预定义的属性集。如果你使用的是普通的 SQL 数据库，你将无法以有用的方式存储这些数据。你可能需要使用像 CouchDB 或 MongoDB 这样的文档型数据库。然而，Postgres *可以*使用 JSON 类型来存储这类数据类型。<sup>4</sup>

虽然你可以在 TEXT 字段中存储 JSON（甚至可以配置 Rails 来为你解析它），但你实际上无法以有用的方式查询 TEXT 字段（例如，查询某个 JSON 键具有特定值的行）。这就是为什么许多人转向文档型数据库，因为它们可以深入 JSON 文档的结构进行查询。

假设我们想允许我们的数据科学团队在数据库中存储关于客户的任意洞察。他们不知道需要什么格式，所以我们可以直接给他们一个 JSON 列。Active Record 通过 `:json` 类型支持这一点，因此我们可以像创建其他列一样创建它。

```
grab-bag/one/shine/db/migrate/20150820233327_add_insights_to_customers.rb
class AddInsightsToCustomers < ActiveRecord::Migration
  def change
    add_column :customers, :insights, :json, default: {}
  end
end
```

你可以完全按照预期的方式与此字段交互：

```
$ rails c
:001 > c = Customer.first
   Customer Load (2.3ms)  SELECT  "customers".* FROM "customers"  ORDER BY...
=> #<Customer id: 1, first_name: "Toby", last_name: "McKenzie", email: ...
:002 > c.insights[:spendiness] = 4.5
=> 4.5
:003 > c.insights[:curiosity] = { shoes: 3, hats: 99, accessories: true }
=> {:shoes=>3, :hats=>99, :accessories=>true}
:004 > c.save!
   SQL (7.7ms)  UPDATE "customers" SET "insights" = $1, "updated_at" = $2 ...
=> true
:005 > c.insights
=> {:spendiness=>4.5, :curiosity=>{:shoes=>3, :hats=>99, :accessories=>t...
:006 > c.insights[:curiosity][:hats]
=> 99
```

JSON 列支持 `->` 操作符（就像 HSTORE 一样），但此操作符返回的值也是 JSON 类型。这使得查询特定值变得困难，并且需要复杂的类型转换。为了解决这个问题，`->>` 操作符也可用，它返回一个 TEXT 值，处理起来要容易得多：

4. [http://www.postgresql.org/docs/9.5/static/datatype-json.html](http://www.postgresql.org/docs/9.5/static/datatype-json.html)

解锁 Postgres 的更多力量 • 219

```
sql> SELECT
    id,insights
  FROM
    customers
  WHERE
    (insights->'spendiness')::decimal > 4;
-[ RECORD 1 ]--------------------------------------------------
id    | 1
insights | {"spendiness":4.5,
         |  "curiosity":{"shoes":3,"hats":99, "accessories":true}}
```

```
sql> SELECT
    id,insights
  FROM
    customers
  WHERE
    (insights->'curiosity'->>'shoes')::decimal > 2;
-[ RECORD 1 ]--------------------------------------------------
id    | 1
insights | {"spendiness":4.5,
         |  "curiosity":{"shoes":3,"hats":99,"accessories":true}}
```

你也可以在深层嵌套级别进行相等性查询。假设我们想找到所有对配饰好奇的客户。我们可以使用 `@>` 操作符来检查包含关系。

```
sql> select id,insights from customers
where insights@>'{ "curiosity": { "accessories": true  }}';
-[ RECORD 1 ]--------------------------------------------------
id    | 1
insights | {"spendiness":4.5,
         |  "curiosity":{"shoes":3,"hats":99,"accessories":true}}
```

这段代码返回所有 `insights` 列包含键 `curiosity` 的行，该键又包含一个对象，该对象反过来包含一个键 `accessories`，其值为 `true`。

这显然非常方便。但还有更好的。有一种替代的 JSON 类型叫做 JSONB，它允许你为 JSON 创建索引。在 Active Record 中，你可以使用 `:jsonb` 而不是 `:json` 来创建这样的字段。这样做之后，我们现在可以创建一个 GIN 索引，它将有助于某些查询。

```
sql> EXPLAIN ANALYZE
    SELECT * FROM customers
    WHERE insights@>'{ "curiosity": { "accessories": true  }}';
                QUERY PLAN
------------------------------------------------------------------------------
Seq Scan on customers  (cost=0.00..9586.00 rows=350 width=111) (actua
  Filter: (insights @> '{"curiosity": {"accessories": true}}'::jsonb)
  Rows Removed by Filter: 349999
```

www.it-ebooks.info

报告勘误 • 讨论

```
Planning time: 0.116 ms
Execution time: 77.494 ms
(5 rows)

sql> create index on customers using GIN (insights);
CREATE INDEX

sql> EXPLAIN ANALYZE
SELECT * FROM customers
WHERE insights@>'{ "curiosity": { "accessories": true }}';
QUERY PLAN
-------------------------------------------------------------------
Bitmap Heap Scan on customers  (cost=74.71..1175.69 rows=350 width=11
  Recheck Cond: (insights @> '{"curiosity": {"accessories": true}}')
  Heap Blocks: exact=1
  ->  Bitmap Index Scan on customers_insights_idx  (cost=0.00..74.62
        Index Cond: (insights @> '{"curiosity": {"accessories": true}')
Planning time: 0.169 ms
Execution time: 0.043 ms
(7 rows)
```

很难高估这有多强大。这为你提供了文档型数据库的灵活性，同时又具备关系数据库查询的性能。这也意味着你可以编写功能来同时存储关系型和自由格式的数据，并利用事务完整性，这在使用多个数据存储时是不可能的。这意味着你可以将 Postgres 用于各种数据存储应用。

Active Record 支持此类型，但要进行高级查询，你仍然需要使用这些操作符编写 SQL。例如，要在 Rails 中执行我们之前查看的查询，你需要这样做：

```
Customer.where("insights @>?", { curiosity: { accessories: true }}.to_json)
```

由于很少有数据库支持这样的特性，Active Record 没有为此提供原生 API。幸运的是，`where` 足够灵活，让我们可以实现它。

###### 枚举

Rails 4 添加了对 `enum` 的支持，即*枚举类型*的缩写，<sup>5</sup> 它本质上是一个具有少量可能值的字段。一个常见的用途是状态码。例如，我们可能给客户一个状态："signed_up"、"verified" 或 "inactive"。

在 Rails 支持枚举之前，你需要在数据库中使用一个字符串字段，然后使用类似 `validates_inclusion_of` 的方法来确保只有

<sup>5</sup> [https://en.wikipedia.org/wiki/Enumerated_type](https://en.wikipedia.org/wiki/Enumerated_type)



允许的类型正在被使用。有了 Rails 4 的枚举支持，<sup>6</sup> 你现在可以更明确地实现这一点：

```ruby
class Customer < ActiveRecord::Base
  enum status: [ :signed_up, :verified, :inactive ]
end
```

```ruby
c = Customer.first
c.status
# => signed_up
c.signed_up?
# => true
c.status = :foo
ArgumentError: "foo" is not a valid status
```

这样做的问题是，默认情况下，Rails 会将其存储为数据库中对应于该值在数组中索引位置的数字。这不仅很脆弱，而且没有 Ruby 代码就无法解读数据。

我们可以告诉 Rails 改用字符串：

```ruby
class Customer < ActiveRecord::Base
  enum status: {
    signed_up: "signed_up",
    verified: "verified",
    inactive: "inactive",
  }
end
```

这有点重复，但能让数据更易理解。不过，这仅在 Rails 内部强制了有效值。为了在数据库层面强制有效值，我们可以使用检查约束：

```sql
ALTER TABLE
    customers
ADD CONSTRAINT
    allowed_statuses
CHECK
    (status in ('signed_up', 'verified', 'inactive'))
```

Postgres 还支持枚举类型，<sup>7</sup> 从而消除了对此类检查约束的需求。我们可以创建一个名为 customer_status 的自定义类型，Postgres 将在数据库层处理一切，并且这一切都与 Rails 兼容。

<http://api.rubyonrails.org/classes/ActiveRecord/Enum.html>
<http://www.postgresql.org/docs/9.5/static/datatype-enum.html>

```ruby
# grab-bag/one/shine/db/migrate/20150821123732_add_status_to_customer.rb
class AddStatusToCustomer < ActiveRecord::Migration
  def up
    execute %{ 
      CREATE TYPE
        customer_status
      AS ENUM
        ('signed_up', 'verified', 'inactive' )
    }
    add_column :customers, :status, "customer_status",
               default: "signed_up",
               null: false
  end
  def down
    remove_column :customers, :status
    execute %{ 
      DROP TYPE customer_status
    }
  end
end
```

唯一的缺点是必须在我们的 Active Record 模型中重复这些值，但为了在代码和数据库中拥有一个显式建模的字段，这是值得付出的小代价。

Postgres 还对范围类型、各种日期和时间类型、几何类型，甚至 IP 地址有丰富的支持。文档<sup>8</sup> 应该能为你提供关于可以在数据库中存储什么以及如何索引它的灵感。

除了提供高级数据类型外，我们还可以将 Postgres 用作全文搜索引擎。

##### 搜索自由形式文本

在 [第 3 章，第 33 页，使用快速查询](Chapter%203,%20Use%20Fast%20Queries%20with,%20on%20page%2033) 中，我们使用了 LIKE 对文本字段进行模糊搜索。Postgres 实际上支持一个完整的全文搜索引擎<sup>9</sup>，你可以用它来搜索大段文本。

为此，Postgres 有两种数据类型：`tsvector` 代表可搜索的 *文档*，而 `tsquery` 代表对某个文档的查询。要执行全文搜索，你可以使用 `@@` 运算符。左侧应该是一个 `tsvector`（你可以通过 `to_tsvector` 函数将任何字符串类型转换为它），右侧是一个 `tsquery`（类似地，你可以使用 `to_tsquery` 将字符串转换为 `tsquery`）。

> 8. <http://www.postgresql.org/docs/9.5/static/datatype.html>
> 9. <http://www.postgresql.org/docs/9.5/static/textsearch-intro.html>

这是一个示例，用于搜索给定的字符串，看它是否同时包含 "perform" 和 "search"。

```sql
> SELECT to_tsvector('Postgres can perform a full-text search') @@
        to_tsquery('perform & search');
?column?
----------
t
(1 row)
```

你也可以给 `to_tsquery` 一个配置名称，这有助于它更好地将文本与查询匹配。配置通常是一种语言，因此我们可以使用配置 `english`，这样 Postgres 就知道，如果我们搜索 `performs` 而不是 `perform`，该字符串仍然匹配，因为这两个词是相同的词元。 <sup>10</sup>

```sql
> SELECT to_tsvector('english','Postgres can perform a full-text search') @@
        to_tsquery('performs & search');
?column?
----------
t
(1 row)
```

假设我们想让客户为自己撰写开放式的个人简介，然后允许其他客户搜索这些简介以找到志同道合的购物者。我们可以在 CUSTOMERS 表中添加一个新的 TEXT 字段，并在其上创建一个特殊的索引。

我们之前谈到的 GIN 索引主要用于全文搜索（它只是碰巧对数组和 JSON 有用）。让我们看看它是什么样子的。

```ruby
# grab-bag/one/shine/db/migrate/20150822194126_add_bio_to_customers.rb
class AddBioToCustomers < ActiveRecord::Migration
  def up
    add_column :customers, :bio, :text
    execute %{ CREATE INDEX customers_bio_index ON customers
               USING gin(to_tsvector('english', bio)); }
  end

  def down
    remove_column :customers, :bio
  end
end
```

> 10. <https://en.wikipedia.org/wiki/Lexeme>

有了这个设置，我们对 CUSTOMERS 表中 bio 字段进行的全文模糊搜索将会被索引。

```sql
sql> EXPLAIN ANALYZE
    SELECT * FROM customers
    WHERE to_tsvector('english',bio) @@ to_tsquery('widgets');
                 QUERY PLAN
-----------------------------------------------------------------------
Bitmap Heap Scan on customers  (cost=209.57..4015.82 rows=1750 width=...
  Recheck Cond: (to_tsvector('english'::regconfig, bio) @@ to_tsquery...
  ->  Bitmap Index Scan on customers_bio_index  (cost=0.00..209.13 ro...
        Index Cond: (to_tsvector('english'::regconfig, bio) @@ to_tsq...
Planning time: 0.131 ms
Execution time: 0.036 ms
```

请注意，如果你在调用 `to_tsvector` 时省略了配置，Postgres 将无法使用该索引，因为那是我们在设置时使用的配置。

```sql
sql> EXPLAIN ANALYZE
    SELECT * FROM customers
    where to_tsvector(bio) @@ to_tsquery('widgets');
                 QUERY PLAN
-----------------------------------------------------------------------
Seq Scan on customers  (cost=0.00..12033.00 rows=1750 width=147) (actu...
  Filter: (to_tsvector(bio) @@ to_tsquery('widgets'::text))
  Rows Removed by Filter: 350000
Planning time: 0.136 ms
Execution time: 529.359 ms
```

我们可以看到这里它执行了顺序扫描（Seq Scan）而不是使用索引。

Postgres 中的全文搜索功能极其强大。你可以做的远不止我们刚刚看到的这些。你可以创建不被搜索/索引的停用词。你可以在连接字段上进行全文搜索。你可以创建同义词，例如，搜索 "database" 可以找到包含 "data store" 的字符串。你还可以控制搜索结果的排名方式。所有这些都在你的数据库内完成！

##### 将数据导出为外部世界的 CSV

查询数据库并生成逗号分隔值（CSV）格式的结果通常很方便。这对于与团队中的非技术成员共享结果，或者导入到不支持 SQL 的系统中非常有用。Postgres 通过 COPY<sup>11</sup> 命令使这项工作变得非常简单。

假设我们想获取所有客户的姓名、电子邮件和 ID。我们可以这样做：

> 11. <http://www.postgresql.org/docs/9.5/static/sql-copy.html>

```sql
sql> COPY (
    SELECT
        id, first_name, last_name, email
    FROM
        customers
) TO '/tmp/customers.csv' WITH CSV HEADER;
```

这将运行给定的查询，将其格式化为 CSV，并将其保存到 *服务器上的* /tmp/customers.csv。这并不总是很方便，但你可以使用 `\COPY` 将其保存到客户端。如果我们运行相同的命令，但使用 `\COPY`（注意反斜杠），它会将 CSV 保存到本地：

```sql
sql> \COPY (
    SELECT
        id, first_name, last_name, email
    FROM
        customers
) TO '/tmp/customers.csv' WITH CSV HEADER;
```

然后 *我们计算机上* 的 /tmp/customers.csv 将包含这个 CSV 文件。

这完成了我们对 Postgres 其他一些有用功能的快速概览。文档<sup>12</sup> 包含更多此类内容，并且非常易读，因此请务必查看。

#### 使用 Angular 进阶

Angular 是一项深入的技术，你在这里主要看到的是如何将其用于你通常会使用 JQuery 完成的任务，以及它如何使该代码更简单、更清晰。当你创建更高级的用户界面时，你将受益于 Angular 提供的用于组织代码的附加功能。

##### 使用指令创建可重用标记

假设我们想为客户详情页面添加一个页眉，看起来像我们在 [第 4 页，第 51 页，创建清晰的搜索结果](http://www.it-ebooks.info) 中创建的搜索结果组件。在 Rails 中，我们可以通过局部模板（partial）来完成这个。在 Angular 中，我们可以创建自己的指令，它可以充当局部模板。

Angular 指令 *极其* 复杂。它们不仅仅用于共享标记，但这是实践中最有用且最能说明概念的最简单用例。让我们看看它是如何工作的。

首先，我们将标记提取到一个新的模板 customer_summary.html 中。它使用了浮动，所以我们把整个内容包裹在一个带有 clearfix 类的 div 中。



我们的指令将被命名为 *customerSummary*，我们将这样使用它（注意我们的标记使用的是连字符形式，customer-summary）：

```
<customer-summary cust="customer" view-details-function="viewDetails">
</customer-summary>
```

你会看到，我们需要传入模板的两个动态部分：customer 对象本身，以及当点击“查看详情”时要调用的函数。我们这样做是为了让我们的组件与其使用处的代码不会紧密耦合。

为了使其工作，我们将使用应用（app）上的 `directive` 函数，该函数接收我们的指令名称和一个函数。该函数应返回一个描述我们指令的对象。

Angular 识别我们函数返回对象上的*许多*属性，因为指令非常灵活。在我们的例子中，我们只需要两个属性：`scope` 和 `templateUrl`。`templateUrl` 是我们模板文件的名称，而 `scope` 是包含我们希望暴露给该模板内容的对象。

举个简单的例子，假设我们的模板看起来像这样：
Hello *{{some_name}}*!

如果我们的 `scope` 包含 `{ "some_name": "Bob" }`，那么我们的模板将按预期工作，渲染出 "Hello Bob!"。`scope` 对象可以识别特殊值以使事情更简单。如果值是 `=`，这告诉 Angular 从指令上声明的属性中获取值。

让我们看看代码——这将使其更容易理解。

```
grab-bag/one/shine/app/assets/javascripts/customers_app.js
app.directive("customerSummary", function() {
    return {
        "scope": {
            "cust": "=",
            "viewDetailsFunction": "="
        },
        "templateUrl": "customer_summary.html"
    }
});
```

回想一下，我们将属性 `cust` 和 `view-details-function` 传递给了我们的指令。通过表明 `cust` 和 `viewDetailsFunction` 的 `scope` 值都是 `=`，我们确保 Angular 会从我们指定的内容中获取值。

换句话说，`cust` 将与 `$scope.customer` 相同，而 `viewDetailsFunction` 将与 `$scope.viewDetails` 相同。这意味着，如果我们在其他地方使用我们新的 `customer-summary` 指令，我们可以控制传入可重用指令的值。

假设我们更改结果代码来使用它：

```
grab-bag/one/shine/app/assets/javascripts/templates/customer_search.html
<ol class="list-group">
  <li class="list-group-item"
      ng-repeat="customer in customers">
    <customer-summary
        cust="customer"
        view-details-function="viewDetails">
    </customer-summary>
  </li>
</ol>
```

现在，当我们尝试搜索时，它看起来和工作起来应该与之前完全相同。

*现在*，我们可以将其添加到我们的客户详情页面，以创建我们想要的页眉：

```
grab-bag/one/shine/app/assets/javascripts/templates/customer_detail.html
<header>
  <customer-summary cust="customer"></customer-summary>
  <hr>
</header>
<form novalidate name="form"><div class="row">

    <!-- 剩余的标记 -->

</div></form>
```

你会注意到我们省略了 `view-details-function`。对于这个用例，它不需要，所以我们不想在未指定时显示它。我们可以通过在 `customer_summary.html` 中使用 `ng-if` 来实现这一点。

```
<div class="pull-right" ng-if="viewDetailsFunction">
    <button class="btn btn-small btn-primary"
            ng-click="viewDetailsFunction(cust)">
      View Details...
    </button>
</div>
```

现在，我们的详情页有了一个与结果页使用相同标记的页眉！

这是使用 Angular 指令创建可重用组件的最基本方式。你还可以做更多事情来保持代码整洁并减少重复。在第 240 页的[在 Angular 中使用 Bootstrap 驱动的组件](link)中，我们将看到一些旨在与 Bootstrap 配合使用的开源指令。在了解可以用指令做什么方面，它们是一个很好的灵感来源。

##### 使用过滤器格式化视图内容

在第 61 页的[第 5 章，使用 AngularJS 构建动态 UI](link)中，我们使用了 `date` 过滤器将我们的时间戳格式化为人类可读的日期。提醒一下，过滤器是 Angular 的 Rails 视图辅助方法等效物，但工作方式更像 Unix 管道：

```
<span class="date">{{ customer.joined_at | date }}</span>
```

你可以使用 Angular 模块上可用的 `filter` 函数自己创建过滤器。假设我们的 CUSTOMERS 表中的名称没有规范化，混合了全小写、全大写和混合大小写。我们希望正确地将这些名称首字母大写，但*仅当*名称是全小写或全大写时（以避免搞乱像 McAvoy 或 O’Drudy 这样的名字）。

我们将创建一个名为 `name` 的过滤器。我们可以通过在 `customers_app.js` 中的 `app` 上调用 `filter` 来实现这一点。

```
grab-bag/one/shine/app/assets/javascripts/customers_app.js
app.filter("name", function() {
  return function(input) {
    if (!input) {
      return input;
    }

    if ( (input.toLowerCase() === input) || (input.toUpperCase() === input) ) {

      return input.charAt(0).toUpperCase() + input.slice(1).toLowerCase();
    }
    else {
      return input;
    }
  }
});
```

然后我们可以像使用 `date` 过滤器一样使用它：

```
grab-bag/one/shine/app/assets/javascripts/templates/customer_summary.html
<h2 class="h3">
  {{ cust.first_name | name }} {{ cust.last_name | name }}
  <small>{{ cust.username }}</small>
</h2>
```

现在，当我们搜索时，我们可以看到用户的名字格式正确。

过滤器是创建用于格式化的视图逻辑的好方法，这些逻辑你通常会使用 Rails 辅助方法。

##### 在不同文件中组织代码

到目前为止，我们所有的 Angular 代码都放在 `customers_app.js` 中。Angular 对代码存放在哪些文件中没有固定要求，也没有标准来规定如何组织它。话虽如此，在任何软件系统中都不建议将所有代码放在一个大文件中。

要在 Rails 中实现这一点需要两件事。首先，我们必须将代码移动到不同的文件中，但更重要的是，我们必须确保资源管道（asset pipeline）以正确的方式引入它们。

至于什么代码放在什么文件里，你基本上可以随心所欲。我倾向于遵循 Rails 用于中间件代码的模式，为每种类型的组件创建一个目录。因此，我将在 `app/assets/javascripts` 中创建 `controllers`、`directives` 和 `filters` 目录。对于 Shine，这意味着我们将有 `controllers/customer_search_controller.js`、`controllers/customer_detail_controller.js`、`controllers/customer_credit_card_controller.js`、`filters/name_filter.js` 和 `directives/customer_summary_directive.js`。这将使 `customers_app.js` 只用于声明我们的模块依赖项和设置路由。

为了使它们与资源管道一起工作，我们必须做两件事。首先，因为 Rails 将所有 JavaScript 代码包装在一个立即调用的函数中^13，`app` 变量在声明它的文件之外是不可用的。可以认为我们在 `customers_app.js` 中的代码实际上是这样的：

```
function() {
  var app = angular.module(
    'customers',
    [
      'ngRoute',
      'ngResource',
      'ngMessages',
      'templates'
    ]
  );
})();
```

这意味着 `app` 是此文件的私有变量。因此，在每个包含我们 Angular 代码的文件中，我们必须通过 `angular.module` 查找我们的 Angular 应用。以下是 `CustomerCreditCardInfoController` 源码的示例：

```
grab-bag/two/shine/app/assets/javascripts/controllers/customer_credit_card_controller.js
> var app = angular.module('customers');
app.controller("CustomerCreditCardController", [ "$scope", "$resource",
```

> 13. https://en.wikipedia.org/wiki/Immediately-invoked_function_expression

```
function($scope , $resource) {
  var CreditCardInfo = $resource('/fake_billing.json')
  $scope.setCardholderId = function(cardholderId) {
    $scope.creditCard = CreditCardInfo.get(
      { "cardholder_id": cardholderId}
    )
  }
}
]);
```

你会注意到我们使用了只有一个参数的 `module`。以这种方式调用时，如果我们想要的模块不存在，Angular 会产生错误（当使用双参数版本时，就像我们在 `customers_app.js` 中所做的那样，如果模块不存在，Angular 会*创建*该模块，这不是我们在控制器文件中想要的）。这意味着我们必须确保 `customers_app.js` 中的代码首先运行。我们可以通过在 `application.js` 中更改资源管道的配置来做到*这一点*。

我们当前版本的最后一行是 `//= require_tree .`（注意那个点，它表示当前目录）。`require_tree` 指令会告诉资源管道递归地引入它找到的所有 JavaScript 文件。文档^14 说引入文件的顺序是未指定的，我们不能依赖它。

因此，我们只需要在 `require_tree` 指令之前显式地先引入 `customers_app.js`：

```
grab-bag/two/shine/app/assets/javascripts/application.js
//= require jquery
//= require jquery_ujs
//= require angular
//= require angular-route
//= require angular-resource
//= require angular-messages
//= require angular-rails-templates
//= require customers_app
//= require_tree ./templates
//= require_tree .
```

我们的应用应该仍然以相同的方式工作，并且我们所有的测试仍然会通过（因为 Teaspoon 使用资源管道来引入用于测试的文件）。

##### 将可重用代码提取为服务

除了将代码分解成单独的文件之外，将逻辑从控制器中提取出来可能也不错。在 Ruby 和 Rails 中，我们可以轻松地提取类来实现这一点。在 Angular 中，我们可以通过创建*服务*来做到这一点。

14. http://guides.rubyonrails.org/asset_pipeline.html#manifest-files-and-directives



服务（Service）是一种定义方式类似于我们之前定义控制器的函数，但它没有特殊用途，只是用来组织我们想要封装的代码。

使 Angular 服务区别于普通 JavaScript 对象的是，我们可以安排通过 Angular 的依赖注入机制为它注入依赖。例如，我们可以将所有的搜索逻辑从 `CustomerSearchController` 中提取到一个名为 `customerSearch` 的服务中。然后，我们可以像这样将 `customerSearch` 注入到 `CustomerSearchController`：

```javascript
grab-bag/two/shine/app/assets/javascripts/controllers/customer_search_controller.js
var app = angular.module('customers');
app.controller("CustomerSearchController", [
          '$scope','$location', "customerSearch",
  function($scope , $location ,   customerSearch) {

    $scope.customers = [];
    customerSearch.successCallback(function(customers) {
      $scope.customers = customers;
    });

    $scope.search        = customerSearch.search
    $scope.previousPage = customerSearch.previousPage;
    $scope.nextPage      = customerSearch.nextPage;

    $scope.viewDetails = function(customer) {
      $location.path("/" + customer.id);
    }
  }
]);
```

我们假设 `customerSearch` 的工作方式如下：我们配置一个成功回调（success callback），它会根据搜索词获得数据，并且它有三个可用的函数：`search`、`previousPage` 和 `nextPage`。`search` 处理搜索客户并将结果传递给我们通过 `successCallback` 声明的成功回调。`previousPage` 和 `nextPage` 都像以前一样进行分页，但它们会记住上次使用的搜索词，因此我们不必再次传递它。

请注意我们的控制器是多么简洁。它所做的只是向视图呈现数据和函数，但所有实际逻辑都已提取到服务中。这正是我们在 Rails 控制器中所追求的，因此能够对我们的 Angular 控制器也做到这一点，这很好。

要设置一个服务来容纳我们的搜索逻辑，我们声明一个函数，该函数将接收所有所需的依赖，并期望返回一个对象。该对象就是作为 `customerSearch` 对象注入到 `CustomerSearchController` 中的对象。基本轮廓如下：

```javascript
grab-bag/two/shine/app/assets/javascripts/services/customer_search.js
var app = angular.module('customers');
app.factory("customerSearch", [
          "$http",
  function($http) {

    // ...

    return {
      "successCallback": successCallback,
      "search": search,
      "previousPage": previousPage,
      "nextPage": nextPage
    };
  }]);
```

返回的对象是我们服务的公共接口。我们要做的就是实现这些函数。首先，让我们声明一些私有变量来存储当前页码、最近使用的搜索词和成功回调：

```javascript
grab-bag/two/shine/app/assets/javascripts/services/customer_search.js
var page = 0;
var mostRecentSearchTerm = undefined;
var success = function() {};
```

`successCallback` 的定义很直接：

```javascript
grab-bag/two/shine/app/assets/javascripts/services/customer_search.js
var successCallback = function(newCallback) {
  success = newCallback;
};
```

`nextPage` 和 `previousPage` 的实现与它们之前的版本看起来差不多，但它们使用了 `mostRecentSearchTerm`：

```javascript
grab-bag/two/shine/app/assets/javascripts/services/customer_search.js
var previousPage = function() {
  if ( (page > 0) && mostRecentSearchTerm) {
    page = page - 1;
    search(mostRecentSearchTerm);
  }
};

var nextPage = function() {
  if (mostRecentSearchTerm) {
    page = page + 1;
    search(mostRecentSearchTerm);
  }
};
```

这就剩下了 `search`，它看起来与之前类似；然而，它委托给了调用者提供的成功回调。请注意，我们没有传递从 `$http` 获得的整个响应对象，而是只通过 `response.data` 传递结果数据：

```javascript
grab-bag/two/shine/app/assets/javascripts/services/customer_search.js
var search = function(searchTerm) {
  if (searchTerm.length < 3) {
    return;
  }
  mostRecentSearchTerm = searchTerm;
  $http.get("/customers.json",
    { "params": { "keywords": searchTerm, "page": page } }
  ).then(function(response) {
      success(response.data);
    },
    function(response) {
      alert("There was a problem: " + response.status);
    }
  );
};
```

请注意这两处代码是多么的内聚，并且只关注整个流程中的一个部分。同时请注意，我们的控制器不再依赖于 `$http`，因为它只需要用来进行客户搜索。

从核心上看，Angular 中的服务只是将代码分解成更小部分的一种方式。我们可以为服务编写测试，就像我们为控制器所做的那样。这使我们能够以与处理中间件相同的方式来管理前端的复杂性。

正如我多次提到的，Angular 是一个丰富、深入、灵活且复杂的框架。它的流行意味着有许多插件和扩展可以帮助你处理常见任务。这种流行也意味着 Angular 具有高度的 *可搜索性（Googleable）*——你可以轻松找到常见问题的答案。

#### 充分利用 Bootstrap

与 Angular 和 Postgres 不同，Bootstrap 的规模较小，更专注于其范围。它的文档是寻找解决常见布局和设计问题的灵感的好地方。Bootstrap 中一个我们*无法*轻松使用的方便部分是标题为“JavaScript”的部分。该部分包含更多交互组件，如模态对话框和工具提示。这些是创建富客户端应用程序的宝贵工具，但由于它们基于 jQuery，

因此很难在 Angular 应用中使用它们。幸运的是，Angular UI<sup>15</sup> 项目已将其中许多重新实现为 Angular 组件。

但首先，让我们讨论 Bootstrap 附带的另一个方便的东西：图标。

##### Glyphicons

Bootstrap 包含一些属于 Glyphicons<sup>16</sup> 图标字体一部分的图标。这允许你只需对空元素应用 CSS 类，即可将图标添加到 UI 中。Bootstrap 的文档<sup>17</sup> 列出了包含的图标。

我们的客户详情页面很复杂，因此我们使用了面板来在元素之间创建分隔。但可以通过向面板标题添加图标来使其更易于导航。让我们在“客户”标题旁放置一个人物图标，在“收货地址”旁放置一个信封图标，在“账单信息”旁放置一个信用卡图标，并在“保存更改”按钮上放置一个保存图标：

![图片](img/b4e857d1863b7452330f13fed81e7cd5_254_0.png)

创建带有 `glyphicon` 类和图标类的空元素。

```html
<button ng-click="save()"
        class="btn btn-lg btn-primary"
        ng-disabled="form.$invalid || form.$pristine">
  <i class="glyphicon glyphicon-save" aria-hidden="true"></i>
  Save Changes
</button>
```

15. https://angular-ui.github.io/
16. http://glyphicons.com/
17. http://getbootstrap.com/components/#glyphicons

由于图标纯粹用于装饰，我们使用 `i` 标签以及 `aria-hidden="true"`，这样屏幕阅读器就不会混淆并向用户朗读此标记。`aria-` 标签是 Web 无障碍倡议（Web Accessibility Initiative）的一部分。

如果你重新加载页面，应该会看到图标。值得注意的一点是，图标在用户体验设计中是一个棘手的主题。大多数研究表明，没有文字的图标对用户来说极难理解。我们在这里使用它们作为演示，但与所有设计选择一样，在添加图标时要意识到你正在解决的问题。纯粹的美学原因有时可能是合理的，但在为用户创造出色的体验方面，它们不一定是最重要的。

我们的实现存在一个严重的技术问题：图标在我们的开发环境之外将无法工作。当出现问题时，Rails 资源管道（asset pipeline）以不透明而闻名。字体尤其成问题。如果你尝试运行一个访问此页面的测试，可以看到问题。你应该会得到类似 `No route matches [GET] "/fonts/bootstrap/glyphicons-halflings-regular.ttf"` 的错误。

要解决这个问题，我们需要做三件事：更改 CSS 中字体的配置方式，将 Bootstrap 的字体路径添加为资源路径，并配置资源管道以预编译所有字体。目前尚不清楚为什么字体在这方面与 CSS 或 JavaScript 受到不同的对待，但这是我们必须做的。

首先，我们必须将 `application.css` 文件重命名为 `application.scss`，因为我们将需要使用 SASS<sup>18</sup> 的 `@import` 指令来引入一个随 Bootstrap 附带的辅助文件，该文件将修复 CSS 中如何引用字体的问题。

```bash
$ mv app/assets/stylesheets/application.css app/assets/stylesheets/application.scss
```

默认情况下，Bootstrap 使用路径 `../fonts`，但相对路径在生产环境中不能可靠工作。Rails 提供了一个名为 `font-path` 的 SASS 函数，它在运行时动态确定用于引用字体的正确 URL。我们可以通过包含 Bootstrap 附带的文件 `bootstrap-sprockets` 来告诉 Bootstrap 使用这个函数。

现在，我们需要移除 `= require` 的使用，并将其替换为 `@import`：

```scss
grab-bag/three/shine/app/assets/stylesheets/application.scss

@import "bootstrap-sass-official/assets/stylesheets/bootstrap-sprockets";
@import "bootstrap-sass-official/assets/stylesheets/bootstrap";
/*
 *= require_tree .
 *= require_self
*/
```

18. http://sass-lang.com/



这里发生的情况是，`bootstrap-sprockets` 添加了配置，告诉 Bootstrap 使用 Rails 资源管道助手，而不是硬编码 `../fonts`。这个助手告诉 Rails 在 `app/assets/fonts` 中查找字体。但实际字体并不在那里——它们位于 `vendor/bower_components/bootstrap-sass-official/assets/fonts/bootstrap`。

因此，在 `config/application.rb` 中我们需要做几件事。我们必须将那个路径添加到资源路径中，还必须指定所有字体需要预编译。出于某些原因，任何不在 `app/assets/fonts` 中的字体，除非经过预编译，否则都无法正常提供。

```ruby
# grab-bag/three/shine/config/application.rb
module Shine
  class Application < Rails::Application
    config.assets.paths << Rails.root.join("vendor",
                                          "assets",
                                          "bower_components")
    config.assets.paths << Rails.root.join("vendor",
                                          "assets",
                                          "bower_components",
                                          "bootstrap-sass-official",
                                          "assets",
                                          "fonts")
    config.assets.precompile << /\.(?:svg|eot|woff|ttf|woff2)\z/
  end
end
```

现在我们可以放心地在应用程序中使用字形图标了！注意，如果你使用其他图标字体，如 Font Awesome，^19^ 你需要进行类似的配置。

##### 轻松为移动设备设计

*响应式网页设计*是一种针对多种不同屏幕尺寸和设备进行设计的技术。如果你在手机上访问过一个网站，它看起来很棒但与桌面电脑上显示的样子不同，这就是响应式设计在起作用。

Bootstrap 提供了一些基本工具来帮助进行响应式设计。如果你回想一下*第8章，在第137页使用...设计出色的UI*，当我们讨论基于网格的设计时，我们使用了包含 `md` 的 CSS 类，例如 `col-md-6`。那个 `md` 意思是 *这是我希望在中等尺寸设备上使用的列大小*。但还有其他选项，如 Bootstrap 的网格选项$^{20}$ 文档所述。

假设我们复杂的客户详情视图将用于手机。我们可以通过将浏览器窗口调整为较窄的宽度来快速模拟这种情况。因为我们使用了 `md` 形式的网格，当屏幕缩小到低于中等尺寸设备宽度（992px）时，每个网格单元将占据全宽，因为这是默认设置。

通常这没问题，但对于地址来说，有点极端。

![窄屏幕上客户地址表单的布局。](img/b4e857d1863b7452330f13fed81e7cd5_257_0.png)

假设对于移动设备，我们可以接受城市字段宽度为100%，但我们希望州和邮政编码在同一行。使用 Bootstrap 的响应式网格，实现这一点很简单。除了我们已经使用的 `col-md` 类之外，我们还可以添加 `col-xs` 类（xs 代表宽度低于768px的超小设备——即大多数智能手机）。

对于城市，我们将使用 `col-xs-12`，这意味着我们希望城市的网格为全宽（这有些多余，但明确我们的设计决策是好的，因为我们将使用其他 xs 类）。州将被赋予 `col-xs-4` 类，意味着它应该在 xs 尺寸下占据四个网格单元，而邮政编码将占据剩余的八个单元，这意味着我们需要 `col-xs-8` 类。

20. [http://getbootstrap.com/css/#grid-options](http://getbootstrap.com/css/#grid-options)

```html
<!-- grab-bag/three/shine/app/assets/javascripts/templates/customer_detail.html -->
<div class="row">
  <div class="col-md-6 col-xs-12">
    <!-- 城市表单标记 -->
  </div>
  <div class="col-md-2 col-xs-4">
    <!-- 州表单标记 -->
  </div>
  <div class="col-md-4 col-xs-8">
    <!-- 邮政编码表单标记 -->
  </div>
</div>
```

结果如预期：

![城市全宽、州和邮政编码在同一行的客户地址表单布局。](img/b4e857d1863b7452330f13fed81e7cd5_258_0.png)

只需添加几个额外的 CSS 类，我们就让截然不同的布局能够在不同的屏幕尺寸上工作。你甚至可以将浏览器窗口调整为更宽，观察屏幕布局变回我们最初的设计。

除了响应式网格，Bootstrap 还提供了一些用于响应式设计的辅助类²¹。例如，我们可以使用像 `hidden-xs` 这样的类在小屏幕上隐藏元素。这对于可以省略给移动用户的非必要元素（比如图标）很有用。

21. http://getbootstrap.com/css/#responsive-utilities

响应式设计是一个深入的话题，但 Bootstrap 为你提供了一些有用的功能，帮助你更轻松地实现它，而无需对你的标记进行彻底的更改。

##### 在 Angular 中使用 Bootstrap 驱动的组件

Bootstrap 有*组件*，这些是 JavaScript 驱动的功能，如模态对话框和选项卡控件。问题是它们不能很好地与 Angular 应用程序配合，因为它们依赖于 JQuery，而 JQuery 操作 DOM 的方式与 Angular 不同，可能会产生冲突。幸运的是，Angular UI 项目<sup>22</sup> 在其 Bootstrap 子项目中包含了大部分这些组件。<sup>23</sup>

这些组件设计为使用 Bootstrap 的样式和模板，但使用 Angular 而不是 JQuery，因此你可以更容易地将它们集成到你的 Angular 应用程序中。我们将看两个例子，它们将帮助你完成最常见的 UI 任务。首先是警报消息，其次是模态对话框，两者都将增强 Shine 编辑客户数据的能力。

首先，我们将安装并设置好它。

###### 安装 Angular UI Bootstrap

我们已经经历过好几次了，所以现在应该很熟悉了。首先，我们将资产 'angular-bootstrap' 添加到 Bowerfile 并运行 `rake bower:install`。然后，我们将 `//= require 'angular-bootstrap'` 添加到 `app/assets/javascripts/application.js`。最后，我们将 `ui.bootstrap` 添加到 `app/assets/javascripts/customers_app.js` 中的依赖模块列表：

```javascript
// grab-bag/three/shine/app/assets/javascripts/customers_app.js
var app = angular.module(
  'customers',
  [
    'ngRoute',
    'ngResource',
    'ngMessages',
    'ui.bootstrap',
    'templates'
  ]
);
```

22. https://angular-ui.github.io/
23. http://angular-ui.github.io/bootstrap/

要了解在模块列表中使用什么值，我们必须查看 Angular UI Bootstrap 的文档<sup>24</sup>（灵活性是有代价的）。
有了这个，让我们添加一个可关闭的警报。

###### 警报

Bootstrap 支持创建静态警报组件，<sup>25</sup> 因此我们可以用我们目前知道的东西来构建一个基本的警报系统。Bootstrap *还* 包含一个更动态的警报组件<sup>26</sup>，可以被关闭。我们将使用 Angular UI 的等效组件在成功保存客户信息后创建一个警报。

![显示保存成功警报消息的截图。](img/b4e857d1863b7452330f13fed81e7cd5_260_0.png)

Angular UI Bootstrap 包含 `uib-alert` 指令，我们可以像使用 HTML 元素一样使用它。我们可以使用属性 `type` 来指示它是哪种警报（成功还是危险），并使用 `close` 来提供一个我们将在用户点击关闭按钮时实现的用于移除警报的函数。

```html
<!-- grab-bag/three/shine/app/assets/javascripts/templates/customer_detail.html -->
<header>
  <customer-summary cust="customer"></customer-summary>
  <hr>
</header>
<section>
  <uib-alert ng-show="alert"
             type="{{alert.type}}"
             close="closeAlert()">
    {{alert.message}}
  </uib-alert>
</section>
<form novalidate name="form"><div class="row">
  <!-- 其余标记 -->
```

要使它工作，我们需要将 `$scope.alert` 设置为我们想向用户显示的警报，并实现 `closeAlert`。之前，我们的保存函数使用警报函数向用户显示保存结果。我们将替换它，改为填充 `$scope.alert`：

```javascript
// grab-bag/three/shine/app/assets/javascripts/controllers/customer_detail_controller.js
$scope.save = function() {
  if ($scope.form.$valid) {
    $scope.customer.$save(
      function() {
        $scope.form.$setPristine();
        $scope.form.$setUntouched();
        $scope.alert = {
          type: "success",
          message: "客户保存成功。"
        };
      },
      function(data) {
        $scope.alert = {
          type: "danger",
          message: "无法保存客户信息"
        };
      }
    );
  }
}
```

因为 `$scope.alert` 绑定到了 Angular UI Bootstrap 提供的警报组件，只需设置值就会导致它向用户显示。我们还需要在 `closeAlert` 内部清除 `$scope.alert`：

```javascript
// grab-bag/three/shine/app/assets/javascripts/controllers/customer_detail_controller.js
$scope.closeAlert = function(index) {
  $scope.alert = undefined;
}
```

现在，当我们保存客户详细信息时，我们会看到一个令人愉快的消息，就像我们之前看到的那样，告诉我们一切正常。

我们也可以看到错误消息：加载页面，进行更改，停止我们的服务器，然后点击“保存更改”。由于服务器无法响应我们的 Angular 应用程序的 Ajax 请求，错误回调将被调用，我们将看到一个错误消息。

![显示保存失败错误消息的截图。](img/b4e857d1863b7452330f13fed81e7cd5_261_0.png)

19. https://fortawesome.github.io/Font-Awesome/
24. http://angular-ui.github.io/bootstrap/#/getting_started
25. http://getbootstrap.com/components/#alerts
26. http://getbootstrap.com/javascript/#alerts



###### 模态对话框

假设我们希望允许Shine的用户停用某个客户（也许他们对服务不满意，不想再继续使用了）。由于这是一个破坏性操作，我们需要让Shine的用户（即我们之前提到的客服代表）确认客户的停用操作。我们可以使用JavaScript的`confirm`函数来获取确认，但这个控件存在一些问题。首先它很丑陋。更重要的是，它不够灵活。按钮只能显示“确定”和“取消”，并且我们对文本格式化的选项有限。

相反，让我们创建一个符合我们设计风格的、易于使用的模态对话框。

![](img/b4e857d1863b7452330f13fed81e7cd5_262_0.png)

Bootstrap提供了创建此对话框的CSS，而Angular UI Bootstrap则提供了代码。我们需要做几件事来使其工作。首先，我们将在视图中添加一个按钮来启动停用操作。接下来，我们将`$uibModal`注入到`CustomerDetailController`中，这是我们启动和与模态对话框交互的方式。然后，我们可以在停用函数中使用它来启动模态对话框。为了使模态对话框本身工作，我们需要为其创建一个新的视图和控制器。

我们的“停用”按钮将紧挨着“保存更改”按钮（注意我们使用了Glyphicon图标和`btn-danger`类来表明此操作更具危险性）：

```
grab-bag/three/shine/app/assets/javascripts/templates/customer_detail.html
<div class="text-right">
  <button ng-click="deactivate()"
          class="btn btn-lg btn-danger">
    <i class="glyphicon glyphicon-ban-circle"></i>
    Deactivate Customer
  </button>
  <button ng-click="save()"
          class="btn btn-lg btn-primary"
          ng-disabled="form.$invalid || form.$pristine">
    <i class="glyphicon glyphicon-save"></i>
    Save Changes
  </button>
</div>
```

为了实现我们用于`ng-click`的函数`deactivate`，我们需要访问Angular UI Bootstrap提供的`$uibModal`服务。我们以常规方式将其注入到控制器中：

```
grab-bag/three/shine/app/assets/javascripts/controllers/customer_detail_controller.js
var app = angular.module('customers');
app.controller("CustomerDetailController", [
  "$scope","$routeParams","$resource","$uibModal",
  function($scope , $routeParams , $resource , $uibModal) {
```

完成后，我们就可以使用`$uibModal`的`open`函数来打开我们的模态对话框。此函数返回一个表示promise的模态实例。我们将对它调用`then`，传入两个参数，都是函数。第一个是用户确认对话框时运行的函数。第二个是用户关闭或取消对话框时运行的函数。在这两种情况下，我们只是设置一个与结果相关的警报（实际上，在这里构建客户停用功能超出了我们的讨论范围）。

```
grab-bag/three/shine/app/assets/javascripts/controllers/customer_detail_controller.js
$scope.deactivate = function() {
  var modalInstance = $uibModal.open({
    templateUrl: 'confirm_deactivate.html',
    controller: 'ConfirmDeactivateController'
  });

  modalInstance.result.then(function () {
    $scope.alert = {
      type: "success",
      message: "Customer deactivated"
    }
  }, function (reason) {
    $scope.alert = {
      type: "warning",
      message: "Customer still active"
    }
  });
};
```

你会注意到`open`接受一个对象，我们定义了两个键：`templateUrl`和`controller`。它们分别指示模态框的视图和控制器。

对于视图，我们可以使用Bootstrap的模态框标记<sup>27</sup>来创建一个专门用于停用操作的模态框：

```
grab-bag/three/shine/app/assets/javascripts/templates/confirm_deactivate.html
<header class="modal-header">
  <button type="button" class="close" ng-click="nevermind()">
    <span aria-hidden="true">&times;</span>
  </button>
  <h1 class="modal-title">Deactivate Customer</h1>
</header>
<section class="modal-body">
  This will <strong>permanently</strong> deactivate the customer.
  They <strong>will not</strong> be able to log in or use our service.
</section>
<footer class="modal-footer">
  <button class="btn btn-danger" type="button" ng-click="deactivate()">
    <i class="glyphicon glyphicon-ok"></i>
    Deactivate
  </button>
  <button class="btn btn-info" type="button" ng-click="nevermind()">
    <i class="glyphicon glyphicon-remove"></i>
    Nevermind
  </button>
</footer>
```

你会注意到我们在标题栏中有一个关闭按钮，还有一个“算了”按钮，它们在被点击时都调用`nevermind`函数。我们还有一个“停用”按钮，点击时调用`deactivate`。这些标签，以及标题和正文文本可用的丰富格式，正是我们费尽周折创建模态对话框而不是使用JavaScript `confirm`的主要原因。

我们可以制作一条有助于用户理解他们正在做什么的消息，并且可以为按钮提供具有语义意义的标签。而不是让用户在心里将点击“确定”翻译成“停用”，我们可以直接将“停用”这个词放在按钮上。这使得该功能更难以被误用，也更容易理解。

视图完成后，我们只需要实现模态框的控制器。由于Angular UI Bootstrap负责处理启动和隐藏模态框的机制，以及调用我们的回调函数，所以模态框的控制器看起来就像一个普通的Angular控制器——这太棒了！

```
grab-bag/three/shine/app/assets/javascripts/controllers/confirm_deactivate_controller.js
var app = angular.module('customers');
app.controller("ConfirmDeactivateController", [ "$scope","$modalInstance",
function($scope , $modalInstance) {
    $scope.deactivate = function () {
        $modalInstance.close();
    };

    $scope.nevermind = function () {
        $modalInstance.dismiss('cancel');
    };
}
]);
```

唯一的不同之处是我们注入了`$modalInstance`。这与`CustomerDetailController`中`$uibModal.open`返回的值相同。它公开了两个函数：`close`和`dismiss`。当调用`close`时，它会resolve promise，这将调用我们传递给`then`的第一个函数。如果我们调用`dismiss`，它会reject promise，这将触发我们传递给`then`的第二个函数。

全部完成后，当我们点击“停用客户”按钮时，就会看到之前看到的那个外观精美的对话框。

如果我们在对话框中点击“停用”，我们会看到一条成功消息，使用了我们之前设置的警报系统：

![](img/b4e857d1863b7452330f13fed81e7cd5_265_0.png)

点击“算了”会显示一条警告消息，告知客户仍然处于活动状态：

![](img/b4e857d1863b7452330f13fed81e7cd5_265_1.png)

这些只是Angular UI提供的众多UI组件中的两个。正如你所看到的，它们在管理可能复杂的UI交互方面为我们节省了大量工作，同时仍然在如何为用户设计方面提供了极大的灵活性。

你也可以自己创建类似的组件。Angular UI Bootstrap的源代码提供了如何做到这一点的示例。Angular的指令文档<sup>28</sup>也是了解概况的一个绝佳起点。

这标志着我们旅程的结束。希望你不仅学会了如何使用Angular、Postgres和Bootstrap，还学会了以全局视角看待所使用的工具来解决每个软件问题的价值。有些问题通过更好的用户体验来解决最好，有些通过改进数据库性能来解决最好，而有些则需要将技术栈的所有部分结合在一起。

这里的信息仅仅是开始。我们使用过的所有工具的文档都非常完善，凭借你打下的基础，你现在可以更深入地探索Angular、Postgres和Bootstrap。如果我可以提供帮助，我愿意伸出援手；只需在我们的论坛上发帖即可。<sup>29</sup>

凭借你在本书中获得的知识，你现在有信心更深入地探索你的工具集——并有好奇心去发现新的、更好的解决问题的方法。

<sup>28</sup> https://docs.angularjs.org/guide/directive  
<sup>29</sup> https://forums.pragprog.com/forums/389



## 客户详情页面的完整HTML代码清单

这是我们在[第8章，在第137页设计优秀UI](#)中设计并构建的用户界面的完整标记代码清单。为了文档的完整性将其包含在此，但你会发现直接使用源代码会容易得多，你可以从本书的网站下载。¹

```
complex-views/ui/shine/app/assets/javascripts/templates/customer_detail.html
<form>
  <div class="row">
    <div class="col-md-6">
      <article class="panel panel-primary">
        <header class="panel-heading">
          <h1 class="h3">
            Customer
          </h1>
        </header>
        <section class="panel-body">
          <div class="row">
            <div class="col-md-4">
              <div class="form-group">
                <label class="sr-only" for="first-name">
                  First Name
                </label>
                <input type="text" class="form-control"
                       name="first-name" value="Bob">
              </div>
            </div>
            <div class="col-md-4">
              <div class="form-group">
                <label class="sr-only" for="last-name">Last Name</label>
                <input type="text" class="form-control"
                       name="last-name" value="Jones">
              </div>
            </div>
            <div class="col-md-4">
              <div class="form-group">
                <label class="sr-only" for="username">Username</label>
                <div class="input-group">
                  <div class="input-group-addon">@</div>
                  <input type="text" class="form-control"
                         name="username" value="bobert123">
                </div>
              </div>
            </div>
          </div>
          <div class="form-group">
            <label class="sr-only" for="email">Email</label>
            <input type="text" class="form-control"
                   name="email" value="bobbyj@somewhere.net">
          </div>
        </section>
        <footer class="panel-footer">
          <label for="joined">Joined</label> 12/13/2014
        </footer>
      </article>
      <article class="panel panel-default">
        <header class="panel-heading">
          <h2 class="h4">
            Shipping Address
          </h2>
        </header>
        <section class="panel-body">
          <div class="form-group">
            <label class="sr-only" for="street-address">
              Street Address
            </label>
            <input type="text" class="form-control"
                   name="street-address" value="123 Any St">
          </div>
          <div class="row">
            <div class="col-md-6">
              <div class="form-group">
                <label class="sr-only" for="city">City</label>
                <input type="text" class="form-control"
                       name="city" value="Washington">
              </div>
            </div>
            <div class="col-md-2">
              <div class="form-group">
                <label class="sr-only" for="state">State</label>
                <input type="text" class="form-control"
                       name="state" value="DC">
              </div>
            </div>
            <div class="col-md-4">
              <div class="form-group">
                <label class="sr-only" for="zip">Zip</label>
                <input type="text" class="form-control"
                       name="zip" value="20001">
              </div>
            </div>
          </div>
        </section>
      </article>
    </div>

    <div class="col-md-6">
      <article class="panel panel-default">
        <header class="panel-heading">
          <h2 class="h4">
            Billing Info
          </h2>
        </header>
        <section class="panel-body">
          <article>
            <div class="row">
              <div class="col-md-7">
                <p class="h4">
                  ****-****-****-1234
                  <span class="label label-success">VISA</span>
                </p>
                <p class="h5">
                  <label>Expires:</label> 04/19
                </p>
              </div>
              <div class="col-md-5 text-right">
                <button class="btn btn-lg btn-default">
                  View Details...
                </button>
              </div>
            </div>
          </article>
          <hr>
          <article class="well well-sm">
            <header>
              <h1 class="h5">
                Billing Address
                <small>
                  <input type="checkbox"> Same as shipping?
                </small>
              </h1>
            </header>
            <div class="form-group">
              <label class="sr-only" for="street-address">
                Street Address
              </label>
              <input type="text" class="form-control"
                     name="street-address" value="123 Any St">
            </div>
            <div class="row">
              <div class="col-md-6">
                <div class="form-group">
                  <label class="sr-only" for="city">City</label>
                  <input type="text" class="form-control"
                         name="city" value="Washington">
                </div>
              </div>
              <div class="col-md-2">
                <div class="form-group">
                  <label class="sr-only" for="state">State</label>
                  <input type="text" class="form-control"
                         name="state" value="DC">
                </div>
              </div>
              <div class="col-md-4">
                <div class="form-group">
                  <label class="sr-only" for="zip">Zip</label>
                  <input type="text" class="form-control"
                         name="zip" value="20001">
                </div>
              </div>
            </div>
          </article>
        </section>
      </article>
    </div>
  </div>
</form>
```

1. https://pragprog.com/titles/dcbang/source_code

## 附录 2
### 创建客户地址种子数据

这是 `db/seeds.rb` 文件的完整代码清单，用于为所有我们用于测试Postgres功能的虚构客户创建示例地址数据。此内容在第9章，缓存复杂查询，第151页中有所介绍。为了文档的完整性将其包含在此，但你会发现直接使用源代码会容易得多，你可以从本书的网站下载。

另外请注意，要使此代码工作，你必须创建 State、Address、CustomersBillingAddress 和 CustomersShippingAddress 模型。你还需要在 Customer 类内部创建必要的 ActiveRecord 关联。尽管这些对于 Shine 的运行并非必需，但它们对于种子数据的工作*是*必需的。它们的代码紧随种子数据代码之后。

注意，我们在创建客户的初始代码周围添加了一个防护条件——如果已经存在一些客户，我们不希望再次创建 350,000 个客户。另外请注意，当你运行 `rake db:seed` 时，它将花费*很长时间*——几个小时。

```
materialized-views/data-model/shine/db/seeds.rb
# Guard against re-creating customers if we already have some
if Customer.all.count == 0
  350_000.times do |i|
    email = Faker::Internet.user_name + i.to_s + "@#{Faker::Internet.domain_name}"
    Customer.create!(
      first_name: Faker::Name.first_name,
      last_name: Faker::Name.last_name,
      username: "#{Faker::Internet.user_name}#{i}",
      email: email)
  end
end

# Create all 50 states in the US
State.create!(name: "Alabama" , code: "AL")
State.create!(name: "Alaska" , code: "AK")
State.create!(name: "Arizona" , code: "AZ")
State.create!(name: "Arkansas" , code: "AR")
State.create!(name: "California" , code: "CA")
State.create!(name: "Colorado" , code: "CO")
State.create!(name: "Connecticut" , code: "CT")
State.create!(name: "Delaware" , code: "DE")
State.create!(name: "Dist. of Columbia" , code: "DC")
State.create!(name: "Florida" , code: "FL")
State.create!(name: "Georgia" , code: "GA")
State.create!(name: "Hawaii" , code: "HI")
State.create!(name: "Idaho" , code: "ID")
State.create!(name: "Illinois" , code: "IL")
State.create!(name: "Indiana" , code: "IN")
State.create!(name: "Iowa" , code: "IA")
State.create!(name: "Kansas" , code: "KS")
State.create!(name: "Kentucky" , code: "KY")
State.create!(name: "Louisiana" , code: "LA")
State.create!(name: "Maine" , code: "ME")
State.create!(name: "Maryland" , code: "MD")
State.create!(name: "Massachusetts" , code: "MA")
State.create!(name: "Michigan" , code: "MI")
State.create!(name: "Minnesota" , code: "MN")
State.create!(name: "Mississippi" , code: "MS")
State.create!(name: "Missouri" , code: "MO")
State.create!(name: "Montana" , code: "MT")
State.create!(name: "Nebraska" , code: "NE")
State.create!(name: "Nevada" , code: "NV")
State.create!(name: "New Hampshire" , code: "NH")
State.create!(name: "New Jersey" , code: "NJ")
State.create!(name: "New Mexico" , code: "NM")
State.create!(name: "New York" , code: "NY")
State.create!(name: "North Carolina" , code: "NC")
State.create!(name: "North Dakota" , code: "ND")
State.create!(name: "Ohio" , code: "OH")
State.create!(name: "Oklahoma" , code: "OK")
State.create!(name: "Oregon" , code: "OR")
State.create!(name: "Pennsylvania" , code: "PA")
State.create!(name: "Rhode Island" , code: "RI")
State.create!(name: "South Carolina" , code: "SC")
State.create!(name: "South Dakota" , code: "SD")
State.create!(name: "Tennessee" , code: "TN")
State.create!(name: "Texas" , code: "TX")
State.create!(name: "Utah" , code: "UT")
State.create!(name: "Vermont" , code: "VT")
State.create!(name: "Virginia" , code: "VA")
State.create!(name: "Washington" , code: "WA")
State.create!(name: "West Virginia" , code: "WV")
State.create!(name: "Wisconsin" , code: "WI")
```

1. https://pragprog.com/titles/dcbang/source_code



#### 州创建

```ruby
State.create!(name: "Wyoming", code: "WY")
```

#### 辅助方法

```ruby
# 辅助方法：为客户创建账单地址
def create_billing_address(customer_id, num_states)
  billing_state = State.all[rand(num_states)]
  billing_address = Address.create!(
    street: Faker::Address.street_address,
    city: Faker::Address.city,
    state: billing_state,
    zipcode: Faker::Address.zip
  )

  CustomersBillingAddress.create!(customer_id: customer_id,
                                 address: billing_address)
end

# 辅助方法：为客户创建收货地址
def create_shipping_address(customer_id, num_states, is_primary)
  shipping_state = State.all[rand(num_states)]
  shipping_address = Address.create!(
    street: Faker::Address.street_address,
    city: Faker::Address.city,
    state: shipping_state,
    zipcode: Faker::Address.zip
  )

  CustomersShippingAddress.create!(customer_id: customer_id,
                                  address: shipping_address,
                                  primary: is_primary)
end
```

#### 数据播种

```ruby
# 缓存州数量，避免每次循环都查询
num_states = State.all.count

# 遍历所有客户
Customer.all.pluck(:id).each do |customer_id|
  # 为他们创建账单地址
  create_billing_address(customer_id, num_states)

  # 创建随机数量的收货地址，确保至少创建 1 个
  num_shipping_addresses = rand(4) + 1

  num_shipping_addresses.times do |i|
    # 创建收货地址，将我们创建的第一个地址设置为“主要”地址
    create_shipping_address(customer_id, num_states, i == 0)
  end
end
```

### 模型定义

#### customer.rb

```ruby
class Customer < ActiveRecord::Base
  has_many :customers_shipping_address

  def primary_shipping_address
    self.customers_shipping_address.find_by(primary: true).address
  end
  has_one :customers_billing_address
  has_one :billing_address, through: :customers_billing_address,
                            source: :address
end
```

#### address.rb

```ruby
class Address < ActiveRecord::Base
  belongs_to :state
end
```

#### state.rb

```ruby
class State < ActiveRecord::Base
  has_many :addresses
end
```

#### customers_billing_address.rb

```ruby
class CustomersBillingAddress < ActiveRecord::Base
  belongs_to :address
  belongs_to :customer
end
```

#### customers_shipping_address.rb

```ruby
class CustomersShippingAddress < ActiveRecord::Base
  belongs_to :address
  belongs_to :customer
end
```

## 参考文献

[Cro08] Douglas Crockford. *JavaScript: The Good Parts*. O'Reilly & Associates, Inc., Sebastopol, CA, 2008.

[Rub13] Sam Ruby. *Agile Web Development with Rails 4*. The Pragmatic Bookshelf, Raleigh, NC, and Dallas, TX, 2013.

### 索引

### 符号

- $ 符号，在 Angular 对象前添加，68
- % 符号，在后面追加，41–42
- -> 运算符，217–218
- ->> 运算符，218
- / 路由，122, 129
- ? 运算符，217
- @ 符号
    - 表单附件，149
    - 搜索，39, 41
- @> 运算符，214, 219
- @@ 运算符，222
- {} （花括号）语法，71, 73
- ~* 运算符，27

### A

- 使用 RSpec 匹配器抽象方法，89
- 验收测试，另见无头测试；91–103 自动完成搜索，98–103
- Active Record，另见迁移；Postgres；查询；数组，214；区分大小写的匹配，40；使用 SQL 进行复杂数据查询，159；Devise，6；强制输入错误数据，87；HSTORE，216–217；索引和 Migrations API，45；:json 类型，218；:jsonb 类型，219；限制，57；物化视图，151, 161；偏移，57；复杂数据查询中的性能，154–156；搜索中的 SQL 转义，43；更新，208；valid?，199；验证，22, 87
- 附件，表单，149
- 地址
    - 使用物化视图缓存查询，160–170
    - 图标，235
    - 主要地址，152, 164
    - 复杂数据查询，152–160
    - 使用 Active Record 查询，154–156
    - 使用 SQL 查询，156–160
    - 种子数据，154, 253
    - 移动设备表单样式，238
    - 使用 Bootstrap 组件为表单添加样式，147
    - 使用 Bootstrap 网格为表单添加样式，143
    - 验证，195–199
- Agile Web Development with Rails 4，xxiv
- Ajax
    - 添加第二个控制器，131–135
    - 异步请求，173, 175, 177
    - 动态警报，242
    - 加载动画，172, 183–186
    - 发起请求，74–77
    - 分页，77–79
    - 将搜索功能移植到 Angular，65
    - 根据状态渲染内容，184
    - 为单元测试模拟调用，112
    - 跳过伪造保护，207
    - 测试异步加载数据的控制器，189–191
    - 自动完成搜索，61, 79–81
- alert
    - Ajax 请求错误，76
    - 动态警报，241
    - 异步加载数据，179
    - 为 flash 添加样式，20
    - 使用间谍进行测试，115
- alert-danger，为 flash 添加样式，20
- alert-info，为 flash 添加样式，20
- 警报
    - 动态警报，241
    - 异步加载数据，179
    - 模态对话框，244
    - 为 flash 添加样式，20
    - 使用间谍进行测试，115
- 别名，表，157
- 对齐，按钮，145
- all，100

#### Angular

*另见* Angular 应用；指令

- 关于，xv–xvii, 60
- 添加模块，122
- 添加第二个视图和控制器，127–135
- 优势，xvi
- 应用与 Rails 应用，62
- 将值绑定到视图，179
- Bootstrap 组件，240–247
- 配置，62–65
- 将视图转换为 Angular 模板，123
- 创建控制器，67–72
- 显示错误消息，201
- 将可重用代码提取到服务中，231–234
- 过滤器，76, 228–229
- 安装，62
- 安装和配置路由器，121–124
- 异步加载数据，171–191
- 管理表单，193–211
- 模态对话框，243–246
- 视图间导航，127–130
- 组织代码，230–231
- 其他功能，225–234
- 将搜索功能移植到，65–79
- 渲染预设的搜索结果，72–74
- 可重用标记，225–228
- 在技术栈中的角色，xiii
- 将数据保存回服务器，205–209
- 使用路由器的单页应用，119–135
- 来自资产管线的模板，124–127
- 自动完成搜索，61, 65, 79–81, 98–103
- 单元测试组件，103–116
- 使用路由器进行用户导航，121–124
- 验证表单，194–199
- 版本，xxvi

##### Angular 应用

*另见* Angular

- 验收测试，96–98
- 添加模块，122
- 添加第二个视图和控制器，127–135
- 创建控制器，67–72
- 加载，107
- 查找，230
- 路由，122
- 设置，61, 63–65
- 为控制器测试设置，107–110
- 使用路由器的单页应用，119–135
- 与 Rails 应用，62

##### Angular UI 项目

234, 240–247

- angular-messages，201
- angular-mocks，109, 112
- angular-rails-templates，124–127
- angular-resource
    - 关于，171
    - 连接到 Rails，175–180
    - 安装，176
    - 异步加载数据，171–191
    - 测试控制器，189–191
- angular-route，121–124

##### AngularJS

*见* Angular

#### 动画，加载

172, 183–186

#### 应用技术栈

- 关于，xi
- 整体式学习，xix
- 角色，xii–xiii

#### 应用，Rails

与 Angular 应用，62

#### 应用

*另见* Angular 应用：Shine

- 初始 Rails 设置，2–6
- 内部应用，xx, 1
- Rails 应用与 Angular 应用，62

#### aria 标签

236

#### 数组

xiv, 214–216

#### article 元素

66

#### aside 与 div

20

#### asset 方法

13

#### 资源路径

15, 236

#### 资产管线

- 添加 Bootstrap，15
- Angular 应用，67
- angular-route，121
- 配置 Angular，62
- 字体，236
- 压缩，70
- 使用文件组织代码，230
- 从资产管线提供模板，124–127
- Teaspoon，105
- 使用，xx

#### $asyncValidators

210

#### 异步请求

- 优势，172
- 控制器，175–180, 189–191
- 图表，173
- 加载数据，171–191
- 承诺，174–180
- 测试控制器，172
- 理解，172–175

#### 异步验证

195, 210

#### authenticate_user!

8

#### 身份验证

*见* 登录

### B

- B-Tree 索引，215, 217
- before，96, 99
- beforeEach，110
- 行为设置，99
- 账单地址，*见* 地址
- 绑定
    - 函数，67, 197
    - 头部，64
    - 视图间导航，127
    - 将符号绑定到表单字段，67
    - 验证表单，194–199
    - 将值绑定到视图，179
- 黑盒测试，验收测试作为，91
- 块语法，自定义 RSpec 匹配器，90
- 失焦，194
- Bootstrap，*另见* 组件，Bootstrap；表单；网格，Bootstrap；样式
    - 关于，xvii–xvii, 10
    - 添加到资产管线，15
    - 优势，xvii
    - 干净的搜索结果，51–60
    - 下载，13
    - 图标，235–237
    - h 类，148
    - 安装，10–16
    - 列表组，51–57, 100



### 索引

登录与注册
表单, 1, 16–22
移动设备, 237–240
其他功能, 234–247
进度条, 172, 183–186

提取可复用代码
到服务中, 232
将数据保存回服务器, 207

逗号分隔值，
请参阅 CSV
命令行, 本书的阅读示例, xxiii
组件, Angular, 单元
测试, 103–116

资源, 18
在技术栈中的角色, xiii
表格, 38
排版, xviii, 51, 53,
55, 148, 236
版本, xxvi

Capybara, 92–103
用例
转换, 42
过滤器, 228
为搜索建立索引, xiv
匹配, 40–44
搜索逻辑, 39, 42
设置搜索结果样式, 55

组件, Bootstrap
清理搜索结果, 51–60
定义, xvii–xviii, 240
动态警报, 241
即时消息, 20
Google 风格搜索结果, 52–57
无头验收测试, 100
输入组, 38
模态对话框, 243–246
分页器, 58, 77
面板, 146–147
进度条, 172, 183–186
搜索结果分页, 51, 57–60
用户界面, 137, 146–150
与 Angular 一起使用, 240–247

Bower
优势, 11
安装, 11
安装 Angular, 62
安装 Bootstrap, 11
注册表, 13
bower search bootstrap, 13
bower-rails, 12
Bowerfile, xxvi, 12

类型转换, 218
CDN, 11, 124
更改, 28
复选框, 18
检查约束
关于, xiv
枚举, 221
失败的迁移, 29
使用检查约束保护登录, 25–32
测试, 89–91
checkbox 类, 18
变更量, 31
类，分离网格与
样式, 142
clearfix 类, 55, 225
click_button, 97
关闭, 241, 246
closeAlert, 241
代码
本书的代码, xxiii, 249
将可复用代码提取
到服务中, 231–234
客户详情页的 HTML 标记, 149, 249
通过嵌套控制器组织, 180–183
使用文件组织, 230–231
种子数据, 154, 253
与视图分离, xvi

连接字段，搜索, 224
配置, 123
配置名称, 223
确认, 243

浏览器
禁用验证, 196
无头验收测试, 91–103
按钮
验收测试, 97
对齐, 145
绑定函数, 67, 197
信用卡支付, 144
停用客户, 243
禁用, 204
表单提交, 195, 197
模糊搜索表单, 38
图标, 235
登录, 18
导航, 128
取消, 245
分页, 58, 77
移除, 80
保存更改, 204, 235
设置禁用样式, 58, 204

连接
使用 SQL 进行复杂数据查询, 159
刷新物化视图, 166

约束
关于, xiv
枚举, 221
失败的迁移, 29
使用约束保护登录, 25–32
测试, 87–91
包含性，检查, 219

缓存
使用物化视图查询, 44, 151, 160–170
更新物化视图, 165–169
回调
异步请求, 172–173
回调地狱, 173
动态警报, 242

CoffeeScript, 68, 105
col-md-X, 140
col-md-offset-1, 185
col-xs 类, 238
集合，渲染, 73
颜色, 147
列类型，高级
Postgres, 213–222
列，请参阅 网格，Bootstrap

$controller
访问, 108
添加第二个控制器, 132
单元测试控制器, 107–108
控制器键, 244
控制器方法, 67–72, 110

控制器
添加第二个, 127–135
异步请求, 175–180, 189–191
显式调用, 107
创建 Angular 控制器, 67–72
解耦, 172, 180–183, 187
过滤器, 8
作为函数, 68
索引方法与模糊搜索, 37
指示哪些需要身份验证, 7
模态对话框, 243
嵌套, 171, 180–183
分页, 57
在控制器之间传递数据, 186–188
将搜索移植到 Angular, 66
注册, 69–71, 124
测试异步数据加载, 172
测试设置, 107–110
测试简单情况, 110–112
类型ahead搜索, 61, 79–81
使用路由器进行用户导航, 121–124

控件
状态与绑定, 194
设置基本登录样式, 18

COPY, 224

CORS（跨域资源共享）, 124

CREATE MATERIALIZED VIEW, 162

create_customer, 99

created_at, 76

--createdb, 3

createuser, 3

信用卡信息
图标, 235
异步加载数据, 171–191
物化视图, 169
在控制器之间传递数据, 186–188
模拟, 180
使用 Bootstrap 组件设置表单样式, 147
使用 Bootstrap 网格设置表单样式, 144

cron, 166

跨域资源共享（CORS）, 124

CSRF（Rails 跨站请求伪造）保护, 207

CSS，请另请参阅 Bootstrap
关于, xxv
字体, 236
框架, xvii, 10
字形图标, 235–237
选择器与无头验收测试, 100

CSS 浮动，请参阅 浮动

CSV，将数据导出为, 224

花括号语法, 71, 73

current_user, 8

自定义指令, 204

自定义匹配器
Jasmine, 111
RSpec, 89–91

自定义验证器, 210

客户，请参阅 Shine

仪表盘
创建页面, 5
显示当前用户, 8

数据，请另请参阅 Postgres
检查约束, 26
使用 Active Record 进行复杂查询, 154–156
使用 SQL 进行复杂查询, 156–160
创建客户表, 34
导出为 CSV, 224
强制错误数据, 87
生成数据, 36, 99
异步加载, 171–191
在控制器之间传递, 186–188
Postgres 高级列类型, 213–222
保存回服务器, 205–209
播种数据, 36, 154, 253
在单页应用中使用多个数据源, 119

数据定义语言（DDL），Postgres, 27

响应的数据属性, 76

数据存储，在技术栈中的角色, xii，请另请参阅 数据库

data- 关键字，为 ng- 属性添加前缀, 66

数据库触发器, 151, 165–169

DatabaseCleaner, 95–96

数据库，请另请参阅 检查约束; 索引; Postgres
面向文档的, 218
无头验收测试, 94–96
连接, 156–160, 214
在技术栈中的角色, xii
分离, 6
测试约束, 87–91

日期过滤器, 76

日期类型, 222

dbconsole, 9

DDL（数据定义语言），Postgres, 27

停用, 244

停用按钮, 243

停用客户, 243–246

调试, 101–102

指定依赖项, 13

依赖注入，服务, 232

派生值，索引, 46–50

desc 关键字, 41

设计，响应式 Web 设计, 237–240，请另请参阅 Bootstrap; 网格，Bootstrap; 样式

Devise
关于, 1
创建登录, 1–10
创建登出, 17
编辑登录详情和密码, 22
提取视图进行修改, 16
安装和设置, 6–10
设置注册页面样式, 20
验证注册, 22, 96
版本, xxvi
漏洞, 25

devise 生成器, 6

devise 方法, 22

对话框，模态, 243–246

字典（HSTORE）, xiv, 216–217

指令函数, 226

指令
优势, xvii
将标记 Angular 化, 65
资源管道, 15
创建可复用标记, 225–228
自定义, 204
ng-app, 64–65, 123
ng-change, 80
ng-class, 203
ng-click, 67, 78, 128, 197, 244
ng-controller, 66, 126
ng-disabled, 204
ng-if, 71, 101
ng-init, 187–188, 190
ng-message, 202
ng-model, 67, 78, 177
ng-repeat, 73
ng-view, 126
require_tree, 231
uib-alert, 241

目录
使用文件组织代码, 230
public, 124

脏控件, 194

禁用, 58, 204

禁用
保存更改按钮, 204
设置按钮样式, 58
验证, 196

解除, 246

div
与 aside 对比, 20
使用, 141

面向文档的数据库, 218

文档，搜索, 222–224

DOM
将搜索移植到 Angular, 65
显示/隐藏, xv
类型ahead搜索, 61, 98–103

down 方法, 27–28

驱动程序，Capybara, 93

DSL 方法，允许 RSpec 的, 85

动态警报, 241

Elasticsearch, 161

电子邮件地址
类型ahead搜索的验收测试, 98–103
清理搜索结果, 51–60
创建 Devise 登录, 1–10
失败的迁移, 29
模糊搜索, 33–50
图标, 235
渲染预设搜索结果, 72–74
搜索逻辑, 39, 41–44
种子数据, 36
测试数据, 99
验证, 2, 22, 25–32, 195–199

email_regexp, 23

enable_extension, 216

枚举类型, xiv, 220–222

相等性，查询, 219

equals, 111

ERB 模板
配置 Angular, 64
将时间戳转换为日期, 76
转换为 Angular, 73

$error, 199

错误
Ajax 请求, 75
显示无效的表单字段, 200–202
动态警报, 242
表单验证, 199
将数据保存回服务器, 207
使用 spies 测试错误处理, 114–116
使用 RSpec 匹配器测试, 88, 90

执行
使用 SQL 进行复杂数据查询, 159
物化视图, 162
迁移索引, 47
Postgres 高级功能, 49

expect(...), 85, 88

EXPLAIN ANALYZE, 45
复杂查询中的 Active Record 性能, 154
避免优化, 159
自由文本搜索, 224
索引搜索, 48
物化视图, 163
查询数组, 215
复杂查询中的 SQL 性能, 158
使用, 45

将数据导出为 CSV, 224

expose_dsl_globally, 85

extract_name, 42

提取
用于搜索的电子邮件地址, 42
将可复用代码提取到服务中, 231–234

工厂，$resource 服务, 176, 184

faker gem, 36, 99, 180

功能, 96

反馈, 200, 202

字段，请另请参阅 表单
将符号绑定到字段, 67
无效字段, 194, 198, 200–205
primary_key=, 164
验证字段, 194–199

文件，组织代码, 230–231

fill_in, 97

过滤器, 228

过滤器
控制器, 8
创建, 228
日期, 76
设置视图内容格式, 228–229

find 方法, 101

即时消息，设置登录样式, 19

浮动
Bootstrap 网格, 139
清理搜索结果, 51, 53
创建可复用标记, 225
重置浮动, 55

flush, 114, 190

Font Awesome, 237

字体路径, 236

font-path 函数, 236

字体, 236



### 索引 • 264

- 页脚、面板，147
- 强制输入错误数据，87
- 防伪保护，207
- 表单元素
    - 访问表单验证状态，198
    - 禁用验证，196
- form-control 类，18
- form-group 类，18, 142, 204
- 表单
    - 附加组件，149
    - 将符号绑定到字段，67
    - Bootstrap 文档，18
    - 使用 Bootstrap 网格构建，141–143
    - 自定义指令，204
    - 模糊搜索，37
    - 使用 Angular 管理，193–211
    - 保存更改按钮，204
    - 将数据保存回服务器，205–209
    - 无效字段的样式设置，200–205
    - 使用 Bootstrap 样式设置，xviii, 16–22, 146–150
    - 提交按钮，195, 197
    - 验证，194–199
- 论坛，xxiv, 247
- 自由格式文本，搜索，222–224
- 函数
    - 绑定，67, 197
    - 控制器作为函数，68
- 模糊搜索，33–44

### G

- Gemfile，版本，xxvi
- General Inverted Index（通用倒排索引），参见 GIN
- 生成器
    - Devise，6, 16
    - Rails，35
- 几何类型，222
- get 请求
    - 添加第二个控制器，134
    - Ajax 请求，75, 77
    - 将数据保存回服务器，206
- GIN
    - 数组，215
    - 全文搜索，223
    - HSTORE，217
    - JSON，219
- GitHub，Bower 包，13
- glyphicon 类，235
- glyphicons，235–237
- Google，xv
- 风格的搜索结果，52–57
- 网格，Bootstrap
    - 关于，138
    - 优势，xviii
    - 构建表单，141–143
    - 不同大小的单元格，143–146
    - 水平，138
    - 移动设备，237–240
    - 进度条加载动画，185
    - 提交按钮，197
    - 用户界面，137–150
    - 使用，140–146
    - 垂直，139
- gsub，42
- guard，种子数据，253

### H

- h 类，排版，148
- has-error，200
- has-feedback 类，200, 202
- has-success，200
- have_content，97
- 头部
    - 绑定，64
    - 创建可重用标记，225–228
    - 使用 Bootstrap 的 h 类设置样式，148
- 无头验收测试，91–103
- 辅助类，响应式设计，239
- hidden-xs，239
- 整体学习方法，xix
- 钩子，DatabaseCleaner，95
- 水平网格，138
- HSTORE，xiv, 216–217
- :hstore 类型，216
- HTML
    - 激活 Angular，64
    - Angular 模板，124
    - 从 Angular 转换回来，66
    - HTML5 验证，194–199
    - 客户详情页的标记，149, 249
    - 打印 HTML 以调试测试，102
- html 方法，102
- HTTP
    - 使用 angular-resource 的异步请求，175–180
    - $resource 服务，181
    - 将数据保存回服务器，206
- $http 服务
    - 添加第二个控制器，133
    - Ajax 请求，75, 77, 131
    - 回调，172
    - 单元测试 Angular 控制器，108
- httpBackend
    - 添加第二个控制器，132
    - 模拟 Ajax 调用，112
    - 测试间谍，115

### I

- i 标签，图标，236
- 图标，235–237
- index 方法，37, 39
- 索引扫描
    - Active Record 在复杂查询中的性能，156
    - 性能，49
- 索引
    - B-Tree，215, 217
    - 定义，45
    - GIN，215, 217, 219
    - 物化视图，162
    - 迁移，45, 47
    - 类型，215
- 索引编制
    - 高级，xiv, 33–50
    - 数组，215
    - 派生和部分值，46–50
    - 全文搜索，223
    - 模糊搜索，33–44
    - HSTORE，217
    - 索引类型，215
    - JSON，xv, 219
    - 查询计划，45–46
- inject，108
- input，typeahead 搜索，80
- input-group 组件，38
- input type="email"，196
- input type="text"，195
- input-group-addon，149
- install 生成器，6

#### 安装

- Angular，62
- Angular UI Bootstrap，240
- Angular 的路由器，121–124
- angular-messages，201
- angular-mocks，109
- angular-resource，176
- angular-route，121–124
- Bootstrap，10–16
- Bower，11
- Capybara，93
- DatabaseCleaner，95–96
- Devise，6–10
- Jasmine，104–106
- Node，12
- PhantomJS，92
- Poltergeist，93
- Postgres，xxvi
- Rails，xxv
- RSpec，84–87
- Ruby，xxv
- Teaspoon，104–106

- 内部应用程序，关于，xx, 1

#### 无效字段

- 处理无效的表单提交，198
- 状态和绑定，194
- 样式设置，200–205

- 反色，147
- IP 地址类型，222

### J

#### Jasmine

- beforeEach，110
- 自定义匹配器，111
- 安装，104–106
- 匹配器，111, 115
- 简单的 Angular 控制器测试，110–112
- 语法和 RSpec，84, 105
- 测试间谍，114–116

- JavaScript，*另请参见* Angular CoffeeScript，68
    - confirm，243
    - 下载，14
    - 压缩，70
    - 资源，xxv

- *JavaScript, the Good Parts*，xxv
- 连接表，152, 156–160, 214

#### jQuery

- 下载，14
- 显示/隐藏 DOM，xv

#### JSON

- 转换，74
- 索引，xv, 219
- 发出 Ajax 请求，74–77
- Postgres 支持，217–220

- json 方法，74
- :json 类型，218

#### JSONB

- 索引，xv, 219
- Postgres 支持，217–220

- :jsonb 类型，219

### K

- 键/值对，HSTORE，216–217
- keywords 变量，78

### L

- l 辅助方法，76
- label 类，147

#### 标签

- 模态对话框，245
- 屏幕阅读器，38
- 样式化表单，147

- 布局，使用 Bootstrap 网格，140–146
- "Learn SQL the Hard Way"，xxv
- 学习方法，整体，xix
- LESS，13
- let，97, 99
- 库，版本，xxvi
- like，41
- limit，57
- Linux 和 createuser 命令，3

#### 列表组，Bootstrap

- 风格的搜索结果，51–57
- 无头验收测试，100

- list-group 类，53
- list-group-item 类，53, 100

#### 加载

- Angular 应用程序，107
- 动画，172, 183–186
- 异步数据，171–191

- $location 服务，在路由间导航，129

#### 登录

- 使用 Bootstrap 和 Devise 创建，1–xv
- 编辑详情，22
- 安装 Bootstrap，10–16
- 使用 Postgres 约束进行保护，25–32
- 样式设置，10, 16–20

- --login 开关，3
- 注销，添加，17

### M

- 清单文件，15

#### 标记

- Angular 化，64–66
- 基本视图，131
- 创建可重用标记，225–228
- 提取，16
- 客户详情页的 HTML 标记，149, 249
- 模态框，244
- ng-repeat 指令，73
- 验证表单，195–197

- match 方法，90

#### 匹配器

- Jasmine，111, 115
- RSpec，87–91, 97

- 大小写匹配，40–44

#### 物化视图

- 关于，xiv, 151, 161
- 缓存查询，44, 151, 160–170
- 创建，162
- 数据库触发器，151, 165–169
- 将数据保存回服务器，205–209
- 更新，165–169

- md 网格表单，238
- memcached，161
- 中间件，Rails 作为中间件，xi

#### 迁移

- 检查约束，27
- 创建客户表，35
- 数据库触发器，166
- 失败，29
- 索引，45, 47
- 物化视图，162
- 查询复杂数据，153
- 可逆的，28

- 压缩，70

#### 移动设备

- 为移动设备设计，237–240
- 表单元素，38
- 图标，236

#### 模拟对象

- angular-mocks，109, 112
- mock 类警告，85
- 间谍，114–116

- 模态对话框，243–246
- 模态框标记，244
- $modalInstance，246
- 模型生成器，35
- 模型-视图-控制器 (MVC) 框架，xv, 60

#### 模块

- 定义 Angular 应用，67
- 加载 Angular 应用，107
- 查找 Angular 应用，230

- mostRecentSearchTerm，233
- MVC（模型-视图-控制器）框架，xv, 60

### N

- name 属性，198

#### 名称

- Angular 控制器，66
- 干净的搜索结果，51–60
- 创建 Devise 登录，1–10
- 自定义 RSpec 匹配器，89
- 过滤器，228
- 模糊搜索，33–50
- 图标，235
- 渲染固定的搜索结果，72–74
- 搜索逻辑，39, 41–44
- 种子数据，36
- 使用 Bootstrap 组件设置表单样式，147
- 使用 Bootstrap 表单附加组件设置表单样式，149
- 使用 Bootstrap 网格设置表单样式，142
- to_tsquery，223
- 验证，195–199

#### 导航

- Angular 路由器，121–124
- 在视图之间导航，127–130
- 按钮，128

#### 嵌套

- 异步请求，173
- 控制器，171, 180–183
- 网络往返，156, 159

- 取消按钮，245
- $new，108
- nextPage，78–79, 232
- ng- 属性，验证 HTML 文档，66
- ng-app，64–65, 123
- ng-change，80
- ng-class，203
- ng-click
    - 绑定函数，67, 197
    - 停用按钮，244
    - 在视图之间导航，128
    - 分页按钮，78
- ng-controller
    - 命名控制器，66
    - 嵌套控制器，180
    - 移除，126
- ng-disabled，204
- ng-if，71, 101
- ng-init，187–188, 190
- ng-message，202
- ng-model
    - 将符号绑定到表单字段，67
    - 异步加载数据，177
    - 分页按钮，78
- ng-repeat，73
- ng-view，126
- ngMessages，201
- ngResource，176
- ngRoute，122
- NgFormController，198, 210
- Node，11
- 规范化词素，223
- not null 约束，26, 35
- notice 类，20
- novalidate，196
- npm，12

### O

- 对象键，Rails 验证器，210
- 对象语法，ng-class，203
- offset 方法，57
- 偏移量，57, 185
- 打开，244
- 运算符类，varchar_pattern_ops，46
- 优化，避免，159
- order by，40, 42, 46
- order 方法，41

#### 排序

- 异步请求，173
- EXPLAIN ANALYZE，46
- require_tree，231
- 搜索逻辑，39–44

#### 组织代码

- 通过嵌套控制器，180–183
- 使用文件，230–231

### P

- -P 命令，3
- @page，57, 77
- 页面对象，验收测试，100, 102
- PAGE_SIZE，57
- 分页器组件，58, 77

#### 分页

- Angular 搜索，77–79
- 控件，58
- 风格的搜索结果，51, 57–60
- 服务，232

- panel-default，147
- panel-primary，147
- 面板，146–147

#### 部分视图

- Angular 指令，225–228
- 索引，46–50
- 移除，126

- 在控制器之间传递数据，186–188

#### 密码

- 创建 Devise 登录，1–10
- Devise 漏洞，25
- Postgres 登录，3
- 使用 Devise 重置，22



### 索引

-   测试数据，99
-   验证，22，96

-   PATCH，206
-   路径，$location 服务，129

### 路径

-   资产路径，15，236
-   字体路径，236
-   $location 服务，129
-   模式，196

### 性能

-   验收测试，92
-   高级索引，45–50
-   异步请求，172
-   使用物化视图缓存查询，151，160–170
-   使用 Active Record 进行复杂数据查询，154–156
-   使用 SQL 进行复杂数据查询，156–160
-   复杂数据，理解表，152–154
-   模糊搜索，44
-   GIN，215
-   网络往返，156，159
-   查询计划，45–46
-   查询数组，215

-   PhantomJS，无头验收测试，91–103
-   phantomjs 命令，92
-   PL/pgSQL 语言，167
-   Poltergeist，92–94，98–103
-   移植，搜索到 Angular，65–79
-   POST，206

#### Postgres，另请参阅检查约束；物化视图

-   关于，xiv
-   高级数据类型，xiv，213–222
-   高级索引，xiv，33–50
-   数组，xiv，214–216
-   基本搜索设置，33–50
-   使用物化视图缓存查询，44，151，160–170
-   大小写敏感匹配，40–44
-   命令行，xxiv
-   连接到，4
-   创建用户，3
-   DDL，27
-   枚举数据类型，xiv，220–222
-   导出数据为 CSV，224
-   HSTORE，xiv，216–217
-   索引派生值和部分值，46–50
-   初始设置，3–6
-   安装，xxvi
-   JSON，xv，217–220
-   JSONB，xv，217–220
-   登录，3
-   操作符类和变长字符模式操作符（varchar_pattern_ops），46
-   其他功能，213–225
-   PL/pgSQL 语言，167
-   查询计划，45–46
-   约束中的正则表达式，26
-   在技术栈中的角色，xiii
-   搜索自由格式文本，222–224
-   使用约束保障登录安全，25–32
-   服务，4
-   使用 execute 使用高级功能，49
-   版本，xxvi，31，165

-   postgres 架构，访问，3
-   PostgreSQL，参见 Postgres
-   previousPage，78，232
-   主地址，152，164
-   primary_key=，164
-   打印 HTML 以调试测试，102
-   $pristine，202
-   pristine 控件，194，202，207
-   进度条，加载动画，172，183–186
-   progress 元素，185

#### 承诺（Promises）

-   Ajax 请求，75
-   异步请求，174–180
-   异步加载数据的控制器，189–191
-   模态对话框，244
-   进度条动画，184
-   属性，Angular 对象，68

-   psql，使用其访问 postgres 架构，3
-   public 目录，124
-   pull-left，54
-   pull-right，54，128
-   PUT，206

### Q

-   $q 库，175
-   查询，另请参阅 EXPLAIN ANALYZE，搜索
-   Active Record 在复杂查询中的性能，154–156
-   高级索引，xiv，33–50
-   数组，214
-   缓存，151，160–170
-   使用物化视图缓存，44
-   相等性，219
-   导出数据为 CSV，224
-   自由格式文本，222–224
-   模糊搜索，33–44
-   HSTORE，217
-   JSON 和 JSONB，218
-   物化视图，xiv，151，160–170
-   查询计划，45–46
-   SQL 在复杂查询中的性能，156–160
-   引号，43

### R

-   竞态条件，101

#### Rails

-   Angular 应用路由，123
-   应用程序与 Angular 应用，62
-   作为中间件，xi
-   命令行执行，xxiii
-   使用 SQL 进行复杂数据查询，159
-   配置 Angular，62–65
-   使用 angular-resource 连接，175–180
-   CSRF（Rails 跨站请求伪造）保护，207
-   枚举支持，220
-   模糊搜索，34–44
-   初始 Shine 设置，2–6
-   安装，xxv
-   模型生成器，35
-   资源，xxiv
-   角色，xix
-   验证器的角色，209
-   种子数据，36，154，253
-   分散方法，xi
-   测试夹具，99
-   验证，25–32
-   验证器，209
-   版本，xxv，28，220

-   Rails 跨站请求伪造（CSRF）保护，207
-   raise_error，88
-   rake db:migrate，163
-   rake db:seed，253

#### Rake 任务

-   Bower，12，14
-   迁移，163
-   刷新物化视图，165
-   数据播种，253
-   使用 SQL 存储架构，31

-   范围类型，222
-   关系数据库管理系统（RDBMS），xi
-   REFRESH MATERIALIZED VIEW，165
-   REFRESH MATERIALIZED VIEW CONCURRENTLY，165
-   刷新，物化视图，165–169

#### 注册

-   控制器，69–71，124
-   路由，124

#### 注册（用户注册）

-   样式，20
-   验证，22，96

-   注册表，Bower，13

#### 正则表达式

-   检查约束，26
-   搜索电子邮件地址，42
-   使用 RSpec 匹配器进行测试，88
-   验证电子邮件地址，23，26
-   验证表单字段，196

-   关系数据库管理系统（RDBMS），xi

#### 移除

-   按钮，80
-   客户，243–246

#### 渲染

-   预设的搜索结果，72–74
-   根据 Ajax 调用状态渲染内容，184

#### require 指令

-   添加，15
-   angular-mocks，109
-   组织代码，231
-   Poltergeist，93

-   require_tree，231
-   required 属性，196
-   $resolved，184

#### $resource 服务

-   异步请求，175–181
-   进度条动画，184
-   将数据保存回服务器，206

#### 资源

-   本书资源，xxiv，249
-   Bootstrap，18
-   Capybara，97
-   自定义验证器，210
-   过滤器，76
-   JavaScript，xxv
-   PostgreSQL，222
-   Rails，xxiv
-   Ruby，xxiv
-   SQL，xxv

-   respond，113–115
-   respond_to，74
-   response 参数，76
-   响应式网页设计，237–240
-   RETURNS TRIGGER，167
-   可复用代码，提取到服务中，231–234
-   可复用标记，创建，225–228
-   可逆，28
-   可逆迁移，28
-   回滚事务，94

#### 根作用域

-   视图 Angular 化，66
-   Angular 控制器单元测试，108

-   $routeParams，131–132，134，188
-   $routeProvider，123

#### 路由器，Angular

-   安装和配置，121–124
-   从资产管道提供模板，124–127
-   单页应用与路由器，119–135
-   用户导航，121–124

#### 路由

-   Angular 应用，122
-   $location 服务，129
-   视图间导航，127–130
-   注册，124

-   行类，140

#### RSpec

-   自动加载，91
-   无头验收测试，91–103
-   安装，84–87
-   匹配器，87–91，97
-   语法，84，105
-   测试数据库约束，87–91
-   测试，2，83

-   rspec 命令，88
-   rspec-rails gem，84

#### Ruby

-   安装，xxv
-   资源，xxiv
-   存储架构，31

-   RubyGems，11
-   运行时，查询，46

### S

-   示例代码，xxiii，249
-   SASS，13，236

#### 保存

-   动态警报，241
-   表单，197–199，204
-   将数据保存回服务器，206

-   保存更改按钮，204，235
-   $save()，206–208
-   save_screenshot，102

#### 保存

-   数据回服务器，205–209
-   表单，197–199，204
-   场景，101

-   计划，刷新物化视图，166

#### 架构

-   访问，3
-   变更，31
-   使用 SQL 与 Ruby 存储，31

#### 作用域

-   添加第二个控制器，134
-   Angular，66
-   Angular 控制器，68–71，108，110，114
-   动态警报，241
-   表单验证，199
-   控制器间传递数据，187–188
-   可复用标记，226
-   根，66，108
-   测试控制器，107，110–112，190

-   scope 属性，可复用标记，226
-   Scope 类，Angular 应用，68
-   scope 变量，Angular 控制器，108，110

#### $scope

-   添加第二个控制器，134
-   Angular 应用，68–71
-   动态警报，241
-   表单验证，199
-   测试控制器，107，110–112，190

#### 屏幕阅读器

-   表单元素，38
-   图标，236

-   截图，使用其调试测试，102

#### search 方法

-   定义，68
-   提取可复用代码到服务，232
-   发起 Ajax 请求，74–77
-   渲染预设的搜索结果，72–74
-   类型ahead 搜索，79–81
-   单元测试，112–114

-   searchTerm 值，71
-   search_term，SQL 转义，43
-   searchedFor 属性，68，71

#### 搜索

-   Active Record 在复杂查询中的性能，154–156
-   高级索引，xiv，33–44
-   数组，214
-   Bower 注册表，13
-   缓存查询，44，151，160–170
-   大小写，xiv，39，42
-   使用 Bootstrap 清理搜索结果，51–60
-   相等性，219
-   导出数据为 CSV，224
-   提取可复用代码到服务，232
-   自由格式文本，222–224
-   模糊，33–44
-   Google 风格的搜索结果，52–57
-   HSTORE，217
-   JSON 和 JSONB，218
-   基本搜索的逻辑，39
-   发起 Ajax 请求，74–77
-   物化视图，xiv，151，160–170
-   按精确匹配排序，40–44
-   分页，57–60
-   移植到 Angular，65–79
-   渲染预设结果，72–74
-   单页应用与 Angular 路由器，119–135
-   SQL 在复杂查询中的性能，156–160
-   使用间谍测试错误处理，114–116
-   类型ahead，61，65，79–81，98–103

#### 安全性

-   Devise 漏洞，25
-   Rails 跨站请求伪造（CSRF）保护，207
-   Rails 验证器的角色，209
-   基于角色，214
-   使用 Postgres 约束保障登录安全，25–32
-   SQL 漏洞，43，160
-   验证注册，96

-   数据播种，36，154，253
-   SELECT，157

#### 分离

-   代码与视图，xvi
-   客户数据库与用户数据库，6
-   网格与样式类，142
-   嵌套控制器，171，180–183

#### Seq Scan（顺序扫描）

-   Active Record 在复杂查询中的性能，156
-   自由文本搜索，224
-   性能，46

-   服务器，保存数据回，205–209
-   serverResults，113

#### 服务

-   提取可复用代码到，231–234
-   Postgres，4
-   测试，234

-   $setPristine，207
-   setTimeout，172
-   $setUntouched，207

#### Shine

-   关于，xx
-   高级索引，45–50
-   使用物化视图缓存查询，151，160–170
-   清理搜索结果，51–60
-   使用 Bootstrap 和 Devise 创建登录，1–23
-   创建可复用标记，225–228
-   停用用户，243–246
-   为移动设备设计，237–240
-   动态警报，241
-   导出数据为 CSV，224
-   提取可复用代码到服务，231–234
-   使用过滤器格式化，228–229
-   模糊搜索，33–44
-   字形图标（glyphicons），235–237
-   无头验收测试，91–103
-   异步加载数据，171–191
-   修改和验证表单，193–211
-   使用文件组织代码，230–231
-   Postgres 高级列类型，213–222
-   Rails 设置，2–6
-   基于角色的安全，214
-   搜索自由格式文本，222–224



### 索引

通过约束确保登录安全，25–32
使用路由器的单页应用，119–135
使用 Bootstrap 网格为用户界面设置样式，137–150
测试约束，87–91
自动补全搜索，61、65、79–81
单元测试 Angular 组件，103–116
收货地址，*参见*地址
.should 断言，85
show 方法，134
:show 路由，134
使用 Angular 路由器的单页应用，119–135
跳过 CSRF 防护，207
sleep，102、178、181
small 标签，53、55
使用间谍进行测试，114–116
Spring，2
渐进式方法，xi
Sprockets
- 资源管道，15
- font-path 函数，236
- require，109
- 版本，125
spyOn，115
SQL，*另请参见* Postgres
- 数组，214
- HSTORE，216–217
- 复杂数据查询中的性能，156–160
- 刷新物化视图，166–167
- 资源，xxv
- 存储模式，31
- truncate 关键字，95
- 漏洞，43、160
sr-only 类，38
技术栈，*参见*应用技术栈
starts_with，42
状态
- 有条件地为表单元素设置样式，202
- 将数据保存回服务器，207
- 使用绑定验证表单，194–199
状态
- Active Record 在复杂查询中的性能，156
- 种子数据，154、253
- SQL 在复杂查询中的性能，157
- 为移动设备设置表单样式，238
- 使用 Bootstrap 网格设置表单样式，139、143
- 在表单中验证，195–196、198
状态码，枚举，220
停用词，224
字符串
- 转换为 tsvector 和 tsquery，222
- 枚举，221
style 元素，185
样式设置
- 干净的搜索结果，51–60
- 有条件，202–205
- 禁用按钮，58
- 闪现消息，19
- 使用 Bootstrap 组件设置表单样式，146–150
- 使用 Bootstrap 网格设置表单样式，141–143
- 模糊搜索表单，38
- 字形图标，235–237
- 谷歌风格搜索结果，52–57
- 无效的表单字段，200–205
- 登录和注册表单，10、16–22
- 针对移动设备，38、236–240
- 模态对话框，243–246
- 面板，147
- 进度条加载动画，185
- 表格，38
- 提交按钮，195、197
- 提交标签，18
supports_block_expectations，90
符号
- 绑定到表单字段，67
- 表单附加组件，149
同步请求，172
同义词，搜索，224

### T

table 类，样式，38
table-striped 类，38
表格
- 别名，157
- 为模糊搜索创建，34–37
- 使用 Devise 创建独立的表，6
- 复杂数据查询示意图，152
- 模糊搜索结果，37
- 连接表，152、156–160、214
- 查询复杂数据，152–160
- 刷新物化视图，165–169
- 条纹，38
- 样式，38
TDD（测试驱动开发），132
Teaspoon
- 安装，104–106
- 简单的 Angular 控制器测试，110–112
- 测试第二个控制器，133
- 版本，xxvi
teaspoon gem，105
teaspoon rake 任务，106、133
teaspoon-jasmine gem，105
templateUrl，226、244
模板
- 配置 Angular，64
- 将视图转换为 Angular，123
- 花括号语法，71、73
- ERB，64、73、76
- 渲染集合，73
- 从资源管道提供，124–127
templates 模块，125
测试夹具，99
测试间谍，*参见*间谍
测试驱动开发（TDD），132
Test::Unit，2、84
测试，*另请参见*单元测试
- 关于，83
- Angular 组件，103–116
- Angular 配置，63–65
- 控制器测试设置，107–110
- 用于异步加载数据的控制器，172、189–191
- 控制器，第二个，132–134
- 控制器，简单的，110–112
- 数据库配置，4
- 数据库约束，87–91
- 调试，101–102
- 无头验收测试，91–103
- RSpec，2、83
- 服务，234
- 使用间谍，114–116
- 测试驱动开发（TDD），132
- 自动补全搜索，98–103
TEXT 数据类型，xv、218
text-right，145
text-uppercase，55
then 方法
- 添加第二个控制器，134
- Ajax 请求，75
时间类型，222
时间戳，76
toBe，111
toHaveBeenCalledWith，115
to_tsquery，222
to_tsvector，222、224
$touched，202
触碰过的控件，194、202
:transaction，95
事务，无头验收测试，94–96
转换后的值，索引，xiv、46–50
触发器，数据库，151、165–169
truncate，95
:truncation，95
tsquery，222
tsvector，222
TurboLinks，2
Twitter，xvii、11
type alert 属性，241
自动补全搜索，61、65、79–81、98–103
排版
- Bootstrap 的优势，xviii
- 干净的搜索结果，51、53、55
- h 类，148
- 图标，236
- 为无效的表单字段设置样式，200–205
- 自动补全搜索，61、65、79–81、98–103

### U

UI，*参见*用户界面
$uibModal 服务，244
undefined，198
唯一约束，35
单元测试
- Angular 的优势，xvii
- Angular 组件，103–116
- 控制器测试设置，107–110
- 用于异步加载数据的控制器，172、189–191
- 控制器，第二个，132–134
- 简单的 Angular 控制器测试，110–112
- 模拟 Ajax 调用，112
未触碰过的控件，194、207
up 方法，27–28
更新，205、208
update_attribute，87
更新
- 物化视图，165–169
- 将数据保存回服务器，205–209
URL
- Angular 应用路由，122
- 将数据保存回服务器，206
use_transactional_fixtures，95
用户界面
- Bootstrap 组件，137、146–150
- Bootstrap 网格，137–150
- 干净的搜索结果，51–60
- 模糊搜索，37–39
- 使用 Angular 路由器进行导航，121–124
- 在技术栈中的角色，xii
- 搜索结果分页，57–60
用户
- 创建，3
- 创建账户，9
- 表单修改，193–211
- 显示当前用户，8
- 使用检查约束进行验证，27
用户名
- 使用 Bootstrap 表单附加组件设置表单样式，149
- 使用 Bootstrap 网格设置表单样式，142

### V

$valid 函数，199
valid? 方法，199
:validatable 模块，22
验证
- 访问和处理结果，198–199
- Active Record，22、87
- 表单中的地址，195–199
- Angular 配置，63–65
- 异步，195、210
- 自定义验证器，210
- 表单中的电子邮件地址，195–199
- 使用 Devise 验证电子邮件地址，2
- 使用检查约束验证电子邮件地址，26
- 表单，194–199
- 使用 ng- 属性验证 HTML，66
- 使用 Postgres 约束验证登录，25–32
- 表单中的名称，195–199
- 注册，22、96
- Rails 验证器的角色，209
值
- 数组，215
- 将视图绑定到值，179
- 枚举，221
- 索引派生值和部分值，46–50
::varchar，215
VARCHAR 类，215
varchar_pattern_ops，46
verify_doubled_constant_names，85
版本
- Angular，xxvi
- Bootstrap，xxvi
- Devise，xxvi
- 库和工具，xxvi
- Postgres，xxvi、31、165
- Rails，xxv、28、220
- RubyGems，11
- Sprockets，125
- Teaspoon，xxvi
垂直网格，139
viewDetails，127–135
视图，*另请参见*物化视图
- 添加第二个视图，127–135
- Angular，xvii、65
- 将值绑定到视图，179
- 转换为 Angular 模板，123
- 创建基础视图，130–135
- 使用 Devise 提取视图，16
- 使用过滤器进行格式化，228–229
- 模糊搜索 UI，37
- 异步加载数据，177–180
- 基础视图的标记，131
- 模态对话框，243
- 在视图之间导航，127–130
- 分页控件，58
- 与代码分离，xvi
- 从资源管道提供，124–127
视图（Devise），16
visit，97

### W

WebKit，92
when，113、123
where，41、46、220
where_args，41
where_clause，41
window，115
within，97、101

### X

xs 网格表单，238

### Z

邮政编码
- 为无效的邮政编码显示错误信息，202
- 为移动设备设置表单样式，238
- 使用 Bootstrap 网格设置表单样式，139、143
- 在表单中验证，195–196

# # 七周七框架

从 Web 框架到并发模型，通过这份介绍了解世界各地在七种不同方法上的实践。

## ## 七周七框架

无论你需要新工具还是仅仅寻求灵感，《七周七框架》探索了现代选项，让你对每种框架都有所了解，并提供能帮助你创建更好应用的创意。你将看到利用现代编程语言、采用独特架构、在客户端而非服务器端运行或拥抱类型系统的各种框架。你将看到从熟悉的 Ruby 和 JavaScript 到更奇特的 Erlang、Haskell 和 Clojure 的各种框架。

Jack Moffitt, Fred Daoud

(302 页) ISBN: 9781937785659. $38

https://pragprog.com/book/7web

![Image: 《七周七框架》封面](img/b4e857d1863b7452330f13fed81e7cd5_290_0.png)

## ## 七周七并发模型

你的软件需要利用多核处理器，处理成千上万的用户和 TB 级别的数据，并在硬件和软件故障面前继续工作。并发和并行是关键，《七周七并发模型》为你应对这个新世界做好了准备。了解 Actor 和函数式编程等新兴技术如何解决传统线程和锁开发中的问题。学习如何利用计算机 GPU 的并行性，以及使用 MapReduce 和流处理利用机器集群。所有这些都可以通过使用帮助你编写清晰、高质量代码的工具来自信地完成。

Paul Butcher

(296 页) ISBN: 9781937785659. $38

https://pragprog.com/book/pb7con

![Image: 《七周七并发模型》封面](img/b4e857d1863b7452330f13fed81e7cd5_290_1.png)



### 现代Web

快速掌握最新的JavaScript技术。

#### 用Ember 2构建大胆的Web应用

是时候让Web开发再次变得有趣，是时候在这个快速教程中编写引人入胜且富有吸引力的应用——快速地。用几行代码构建完整的用户界面，创建可复用的Web组件，访问RESTful服务并缓存结果以提升性能，以及使用JavaScript模块为你的代码带来抽象。了解如何快速启动并运行你的关键应用基础设施，这样你就能将时间花在打造伟大应用的核心要素上：功能特性。

Matthew White
（154页）ISBN: 9781680500783。$24
https://pragprog.com/book/mwjsember

#### 使用RxJS进行响应式编程

响应式编程是一场革命。它使异步编程变得清晰、直观且健壮。使用RxJS库以简单的方式编写复杂程序，将回调和Promise等异步机制统一为一个强大的数据类型：Observable。学会将你的程序视为数据流，通过表达*应该发生什么*来转换数据，而不是费力地编程*如何发生*。轻松管理现实世界的并发并编写复杂的应用事件流。

Sergi Mansilla
（142页）ISBN: 9781680501292。$18
https://pragprog.com/book/smreactjs

www.it-ebooks.info

### 安全且更优的JavaScript

保护你的Node应用，让JavaScript编写更轻松、更高效。

#### 保护你的Node.js Web应用

网络犯罪分子正将你的Web应用置于他们的瞄准镜中。他们搜索并利用你Web应用中的常见安全漏洞来窃取用户数据。学习如何保护你的Node.js应用、数据库和Web服务器，以避免这些安全漏洞。发现针对Web应用的主要攻击向量，并实施安全最佳实践和有效的对策。安全编码将使你成为更强的Web开发者和分析师，你也将保护你的用户。

Karl Düüna
（230页）ISBN: 9781680500851。$36
https://pragprog.com/book/kdnodesec

#### CoffeeScript

在过去五年中，CoffeeScript席卷了Web开发世界。凭借其谦逊的座右铭“它只是JavaScript”，CoffeeScript在友好而优雅的包中提供了JavaScript语言的所有强大功能。这本经过大幅修订和更新的新版本包含一个全新的项目，以演示CoffeeScript在实际中的应用，无论是在浏览器中还是在Node.js服务器上。没有比这更快的学习编写现代Web应用的方法了。

Trevor Burnham
（124页）ISBN: 9781941222263。$29
https://pragprog.com/book/tbcoffee2

### 务实的编程

我们将向你展示如何编写新代码和旧代码时更加务实和高效。

#### 你的代码即犯罪现场

开膛手杰克和遗留代码库之间的共同点比你想象的要多。受法医心理学方法的启发，这本书教你预测代码库未来、评估重构方向以及理解你的团队如何影响设计的策略。凭借其独特的法医心理学与代码分析的结合，这本书为你武装了所需的策略，无论你使用何种编程语言。

Adam Tornhill
（218页）ISBN: 9781680500387。$36
https://pragprog.com/book/atcrime

#### 软件开发的本质

你需要从你的软件项目中获得价值。你需要它“免费、立刻且完美”。我们无法让你达到那个境界，但我们可以帮助你实现“更便宜、更快、更好”。这本书将引导你从对价值的渴望，深入到帮助优秀的敏捷项目更早、以更低的成本交付更好软件的具体活动。作者用简单的草图和几句话，邀请你跟随他从半个世纪的软件开发以及从敏捷方法诞生之初就参与其中的经验中，学习和理解的道路。

Ron Jeffries
（178页）ISBN: 9781941222379。$24
https://pragprog.com/book/rjnsd

### 迷宫与数学的乐趣

重新发现迷宫和纯数学的乐趣与迷人的奇异性。

#### 程序员迷宫书

一本关于迷宫的书？认真的？

是的！

不是因为你整天都在创造迷宫，或者你特别喜欢解迷宫。

而是因为它很有趣。还记得编程曾经很有趣的时候吗？这本书将带你回到刚开始编程的日子，那时你想让你的代码做事情、画东西、解谜题。它很有趣，因为它让你探索和扩展你的代码，并提醒你纯粹思考的感觉。

有时感觉你的生活就像在一个曲折迷宫的小通道中，所有通道都一模一样。现在你可以编写你的代码来走出去。

Jamis Buck
（286页）ISBN: 9781680500554。$38
https://pragprog.com/book/jbmaze

#### 好的数学

数学是美丽的——它既可以有趣和令人兴奋，也可以实用。*好的数学*是你了解两千年来数学中一些最引人入胜主题的指南：从埃及分数到图灵机；从数字的真正含义到证明树、群对称性和机械计算。如果你曾好奇过在高中几何中你奋力完成的证明之外还有什么，或者是什么限制了你桌面上计算机的能力，那么这本书就是为你准备的。

Mark C. Chu-Carroll
（282页）ISBN: 9781937785338。$34
https://pragprog.com/book/mcmath

### 命令行万岁！

使用tmux和Vim实现惊人的无鼠标生产力。

#### tmux

你的鼠标正在拖慢你。你在编辑器和控制台之间切换所花费的时间正在侵蚀你的生产力。用tmux掌控你的环境，这是一个可以根据你的工作流程定制的终端多路复用器。学习如何自定义、编写脚本并利用tmux的独特能力，让你的手指保持在键盘的主行上。

Brian P. Hogan
（88页）ISBN: 9781934356968。$16.25
https://pragprog.com/book/bhtmux

#### 实用Vim，第二版

Vim是一个快速高效的文本编辑器，它将使你成为更快速、更高效的开发者。它几乎在所有操作系统上都可用，如果你掌握了本书中的技巧，你将永远不需要另一个文本编辑器。在超过120个Vim技巧中，你将快速学习编辑器的核心功能，并解决你最棘手的编辑和写作任务。这本备受喜爱的畅销书已经针对Vim 7.4进行了修订和更新，并包含三个全新的技巧和五个完全修订的技巧。

Drew Neil
（354页）ISBN: 9781680501278。$29
https://pragprog.com/book/dnvim2

### 在函数式中注入“乐趣”

Elixir将“乐趣”带回函数式编程，构建在强大、久经考验、工业级强度的Erlang环境之上。

#### 编程Elixir 1.2

你想探索函数式编程，但被其学术气息所困扰（再给我讲讲单子Monad吧）。你知道你需要并发应用，但也知道这些几乎不可能做对。认识一下Elixir，这是一门建立在坚如磐石的Erlang虚拟机上的函数式、并发语言。Elixir务实的语法和内置的元编程支持将使你高效，并让你长期保持兴趣。这本书是面向经验丰富的程序员的*权威*Elixir入门指南。

也许你需要更接近Ruby的东西，但要有一个在海量可扩展性、并发性、分布式和容错方面无与伦比的、久经考验的环境。也许现在正是迎来下一个大事的时机。也许就是*Elixir*。

本书的这一版本已更新至Elixir 1.2，包括新的`with`表达式、`exrm`发布管理器，以及移除已弃用的类型。

Dave Thomas
（340页）ISBN: 9781680501667。$38
https://pragprog.com/book/elixir12

#### 元编程Elixir

使用Elixir宏编写能编写代码的代码。宏使元编程成为可能，并定义了语言本身。在本书中，你将学习如何使用宏来扩展语言，编写快速、可维护的代码，并以你从未想过的方式共享功能。你将发现如何用你自己的一流特性扩展Elixir、优化性能，并创建领域特定语言。

Chris McCord
（128页）ISBN: 9781680500417。$17
https://pragprog.com/book/cmelixir



# 务实图书架

务实图书架汇集了开发者为开发者撰写的书籍。这些书延续了著名的**务实程序员**风格，并持续获得奖项和热烈好评。随着开发工作变得愈发艰巨，务实程序员们将带来更多著作和产品，助你始终保持领先。

# 在线访问我们

- **本书主页**
  [https://pragprog.com/book/dcbang](https://pragprog.com/book/dcbang)
  本书的源代码、勘误表及其他资源。欢迎在此向我们提供反馈！

- **注册获取更新**
  [https://pragprog.com/updates](https://pragprog.com/updates)
  及时获知图书更新和新书上架信息。

- **加入社区**
  [https://pragprog.com/community](https://pragprog.com/community)
  阅读我们的博客，参与在线讨论，加入邮件列表，与我们的维基互动，并从其他务实程序员的经验中获益。

- **新书与精选**
  [https://pragprog.com/news](https://pragprog.com/news)
  查看最新的务实发展动态、新书发布及其他精选内容。

# 购买本书

如果你喜欢这本电子书，也许也想拥有本书的纸质版。欢迎在我们的商店购买：[https://pragprog.com/book/dcbang](https://pragprog.com/book/dcbang)

# 联系我们

| 在线订购 | [https://pragprog.com/catalog](https://pragprog.com/catalog) |
| :--- | :--- |
| 客户服务 | [support@pragprog.com](mailto:support@pragprog.com) |
| 国际版权 | [translations@pragprog.com](mailto:translations@pragprog.com) |
| 学术用途 | [academic@pragprog.com](mailto:academic@pragprog.com) |
| 为我们撰稿 | [http://write-for-us.pragprog.com](http://write-for-us.pragprog.com) |
| 或致电 | +1 800-699-7764 |

www.it-ebooks.info
