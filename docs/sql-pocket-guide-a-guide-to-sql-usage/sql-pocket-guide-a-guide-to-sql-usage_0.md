# SQL 速查手册：SQL 使用指南

# 前言

# 为什么是 SQL？

自上一版 *SQL 口袋指南* 出版以来，数据领域发生了巨大变化。生成和收集的数据量呈爆炸式增长，许多工具和职位应运而生以处理这些涌入的数据。在所有这些变化中，SQL 始终是数据领域不可或缺的一部分。

在过去的 15 年里，我曾担任工程师、顾问、分析师和数据科学家，在每一个角色中我都使用了 SQL。即使我的主要职责集中在其他工具或技能上，我也必须了解 SQL 才能在公司中访问数据。

> *如果有一个编程语言最佳配角奖，SQL 会赢得这个奖项。*

随着新技术的涌现，在处理数据时，SQL 仍然是首选。基于云的存储解决方案，如 Amazon Redshift 和 Google BigQuery，要求用户编写 SQL 查询来提取数据。分布式数据处理框架，如 Hadoop 和 Spark，分别有 Hive 和 Spark SQL 作为其辅助工具，为用户提供类似 SQL 的接口来分析数据。

SQL 已经存在了近五十年，并且短期内不会消失。它是当今仍在广泛使用的最古老的编程语言之一，我很高兴能在本书中与您分享最新和最棒的内容。

# 本书目标

市面上有许多现有的 SQL 书籍，从教授初学者如何编写 SQL 代码的书籍，到为数据库管理员准备的详细技术规范。本书并非旨在深入涵盖所有 SQL 概念，而是作为一个简单的参考，适用于以下情况：

*   您忘记了某些 SQL 语法，需要快速查找
*   您在新工作中遇到了略有不同的数据库工具集，需要查找细微差别
*   您专注于另一种编程语言已有一段时间，需要快速复习 SQL 的工作原理

如果 SQL 在您的工作中扮演着重要的配角角色，那么这本口袋指南将是您的完美选择。

# 第四版更新

Jonathan Gennick 的 *SQL 口袋指南* 第三版于 2010 年出版，受到了读者的好评。我对第四版进行了以下更新：

*   语法已针对 Microsoft SQL Server、MySQL、Oracle Database 和 PostgreSQL 进行了更新。由于 IBM 的 Db2 流行度下降，已将其移除；由于 SQLite 流行度上升，已将其添加。
*   本书第三版是按字母顺序组织的。我在第四版中重新排列了章节，将相似的概念分组在一起。本书末尾仍有一个按字母顺序列出概念的索引。
*   由于现在有许多数据分析师和数据科学家在工作中使用 SQL，我添加了关于如何将 SQL 与 Python 和 R（流行的开源编程语言）结合使用的章节，以及一个 SQL 速成课程，供需要快速复习的人使用。

# 本书导航

本书分为三个部分。

## I. 基本概念

*   第 1 至 3 章介绍了编写 SQL 代码的基本关键字、概念和工具。
*   第 4 章 分解了 SQL 查询的每个子句。

## II. 数据库对象、数据类型和函数

*   第 5 章 列出了在数据库中创建和修改对象的常用方法。
*   第 6 章 列出了 SQL 中使用的常见数据类型。
*   第 7 章 列出了 SQL 中的常用运算符和函数。

## III. 高级概念

*   第 8 和 9 章解释了高级查询概念，包括连接、case 语句、窗口函数等。
*   第 10 章 介绍了一些最常搜索的 SQL 问题的解决方案。

# 本书使用的约定

本书使用以下排版约定：

*斜体*
表示新术语、URL、电子邮件地址、文件名和文件扩展名。

`等宽字体`
用于程序清单，以及在段落中引用程序元素，如变量或函数名、数据库、数据类型、环境变量、语句和关键字。

**`等宽粗体`**
显示用户应按字面意思输入的命令或其他文本，或由上下文确定的值。

###### 提示
此元素表示提示或建议。

###### 注意
此元素表示一般说明。

###### 警告
此元素表示警告或注意事项。

# 使用代码示例

如果您对使用代码示例有技术问题或遇到问题，请发送电子邮件至 *bookquestions@oreilly.com*。

本书旨在帮助您完成工作。通常，如果本书提供了示例代码，您可以在程序和文档中使用它。除非您要复制大部分代码，否则无需联系我们获取许可。例如，编写一个使用本书中多个代码块的程序不需要许可。销售或分发 O’Reilly 图书中的示例则需要许可。通过引用本书并引用示例代码来回答问题不需要许可。将本书中大量示例代码纳入产品文档则需要许可。

我们感谢但通常不要求署名。署名通常包括书名、作者、出版商和 ISBN。例如：“*SQL Pocket Guide, 4th ed.* by Alice Zhao (O’Reilly). Copyright 2021 Alice Zhao, 978-1-492-209040-3。”



如果您觉得您对代码示例的使用超出了合理使用范围或上述许可范围，请随时通过 `permissions@oreilly.com` 联系我们。

# O'Reilly 在线学习

> **注意**
>
> 40 多年来，[O'Reilly Media](http://oreilly.com) 一直致力于提供技术和商业培训、知识与见解，帮助企业取得成功。

我们独特的专家和创新者网络通过书籍、文章以及我们的在线学习平台分享他们的知识和专长。O'Reilly 的在线学习平台为您提供按需访问的直播培训课程、深入的学习路径、交互式编码环境，以及来自 O'Reilly 和 200 多家其他出版商的大量文本和视频资源。欲了解更多信息，请访问 [`oreilly.com`](http://oreilly.com)。

# 如何联系我们

请将有关本书的意见和问题发送给出版商：

*   O'Reilly Media, Inc.
*   1005 Gravenstein Highway North
*   Sebastopol, CA 95472
*   800-998-9938（美国或加拿大）
*   707-829-0515（国际或本地）
*   707-829-0104（传真）

我们为本书设有一个网页，上面列出了勘误、示例和任何其他信息。您可以通过 [`oreil.ly/jreAj`](https://oreil.ly/jreAj) 访问此页面。

发送电子邮件至 `bookquestions@oreilly.com` 以评论或提出有关本书的技术问题。

有关我们书籍和课程的新闻和信息，请访问 [`oreilly.com`](http://oreilly.com)。

在 Facebook 上找到我们：[`facebook.com/oreilly`](http://facebook.com/oreilly)。

在 Twitter 上关注我们：[`twitter.com/oreillymedia`](http://twitter.com/oreillymedia)。

在 YouTube 上观看我们：[`youtube.com/oreillymedia`](http://youtube.com/oreillymedia)。

# 致谢

感谢 Jonathan Gennick 从零开始创建这本袖珍指南并撰写了前三版，也感谢 Andy Kwan 信任我继续出版工作。

没有我的编辑 Amelia Blevins、Jeff Bleiel 和 Caitlin Ghegan，以及我的技术审阅者 Alicia Nevels、Joan Wang、Scott Haines 和 Thomas Nield 的帮助，我无法完成这本书。我真心感谢你们花时间阅读本书的每一页。你们的反馈非常宝贵。

感谢我的父母——感谢你们培养了我对学习和创造的热爱。感谢我的孩子 Henry 和 Lily——你们对这本书的兴奋让我感到温暖。最后，感谢我的丈夫 Ali——感谢你对本书的所有笔记、你的鼓励，以及作为我最大的粉丝。

# 第 1 章 SQL 速成课程

本章旨在帮助您快速掌握基本的 SQL 术语和概念。

# 什么是数据库？

让我们从基础开始。*数据库* 是一个以有组织方式存储数据的地方。组织数据的方式有很多种，因此也有许多数据库可供选择。数据库主要分为两类：*SQL* 和 *NoSQL*。

## SQL

SQL 是 *结构化查询语言* 的缩写。想象一下，你有一个能记住所有朋友生日的应用程序。SQL 是你用来与该应用程序交流的最流行的语言。

> *英语*：“嘿，应用。我丈夫的生日是什么时候？”
>
> *SQL*：
> ```sql
> SELECT * FROM birthdays WHERE person = 'husband';
> ```

SQL 数据库通常被称为 *关系数据库*，因为它们由关系组成，而关系通常被称为表。许多相互连接的表构成了一个数据库。图 1-1 展示了 SQL 数据库中一个关系的示意图。

![spg4 0101](img/spg4_0101.png)

> **图 1-1.** SQL 数据库中的一个关系（也称为表）

关于 SQL 数据库，需要注意的主要一点是它们需要预定义的 *模式*。你可以将模式理解为数据库中数据的组织或结构方式。假设你想创建一个表。在将任何数据加载到表中之前，必须先确定表的结构，包括表中有哪些列、这些列是存储整数值还是小数值等等。

然而，有时数据无法以如此结构化的方式组织。你的数据可能具有不同的字段，或者你可能需要一种更有效的方式来存储和访问大量数据。这就是 NoSQL 的用武之地。

## NoSQL

NoSQL 代表 *不仅仅是 SQL*。本书不会详细介绍它，但我想指出这一点，因为自 2010 年代以来，这个术语的受欢迎程度大幅增长，而且理解除了表之外还有其他存储数据的方式很重要。

NoSQL 数据库通常被称为 *非关系数据库*，它们形态各异。它们的主要特点是具有动态模式（意味着模式不必预先锁定）并且允许水平扩展（意味着数据可以分布在多台机器上）。

最流行的 NoSQL 数据库是 *MongoDB*，它更具体地说是一种文档数据库。图 1-2 展示了 MongoDB 中数据存储方式的示意图。你会注意到数据不再位于结构化的表中，并且每个文档（类似于行）的字段数量（类似于列）各不相同。

![spg4 0102](img/spg4_0102.png)

> **图 1-2.** NoSQL 数据库 MongoDB 中的一个集合（表的变体）

尽管如此，本书的重点是 SQL 数据库。即使引入了 NoSQL，大多数公司仍然将其大部分数据存储在关系数据库的表中。

## 数据库管理系统 (DBMS)

你可能听说过 *PostgreSQL* 或 *SQLite* 这样的术语，并想知道它们与 SQL 有何不同。它们是两种类型的 *数据库管理系统* (DBMS)，这是一种用于操作数据库的软件。

这包括诸如弄清楚如何导入数据并组织它，以及管理用户或其他程序如何访问数据等事情。*关系数据库管理系统* (RDBMS) 是专门用于关系数据库（即由表组成的数据库）的软件。

每个 RDBMS 对 SQL 的实现都不同，这意味着语法在不同软件之间略有差异。例如，以下是在 5 种不同的 RDBMS 中输出 10 行数据的方式：

**MySQL、PostgreSQL 和 SQLite**

```sql
SELECT * FROM birthdays LIMIT 10;
```

**Microsoft SQL Server**

```sql
SELECT TOP 10 * FROM birthdays;
```

**Oracle Database**

```sql
SELECT * FROM birthdays WHERE ROWNUM <= 10;
```

本书涵盖了 SQL 基础知识以及五种流行数据库管理系统的细微差别：Microsoft SQL Server、MySQL、Oracle Database、PostgreSQL 和 SQLite。

有些是专有的，意味着它们归公司所有，使用需要付费；有些是开源的，意味着任何人都可以免费使用。表 1-1 详细说明了 RDBMS 之间的差异。

**表 1-1. RDBMS 对比表**

| RDBMS | 所有者 | 亮点 |
| --- | --- | --- |
| Microsoft SQL Server | Microsoft | - 流行的专有 RDBMS<br>- 通常与其他 Microsoft 产品（包括 Microsoft Azure 和 .NET 框架）一起使用<br>- 在 Windows 平台上很常见<br>- 也称为 *MSSQL* 或 *SQL Server* |
| MySQL | 开源 | - 流行的开源 RDBMS<br>- 通常与 HTML/CSS/Javascript 等 Web 开发语言一起使用<br>- 被 Oracle 收购，但仍然是开源的 |
| Oracle Database | Oracle | - 流行的专有 RDBMS<br>- 由于其丰富的功能、工具和支持，通常在大型企业中使用<br>- 也简称为 *Oracle* |
| PostgreSQL | 开源 | - 人气增长迅速<br>- 通常与 Docker 和 Kubernetes 等开源技术一起使用<br>- 高效，非常适合处理大型数据集 |
| SQLite | 开源 | - 世界上使用最广泛的数据库引擎<br>- 在 iOS 和 Android 平台上很常见<br>- 轻量级，非常适合小型数据库 |

> **注意**



在本书后续内容中：

*   Microsoft SQL Server 将简称为 `SQL Server`。

*   Oracle Database 将简称为 `Oracle`。

各关系数据库管理系统的安装说明和代码片段可在第 2 章的 RDBMS 软件部分找到。

## SQL 查询

SQL 领域中一个常见的缩写是 *CRUD*，它代表“创建、读取、更新和删除”。这是数据库中可用的四种主要操作。

## SQL 语句

拥有数据库*读写权限*的人可以执行所有四种操作。他们可以创建和删除表、更新表中的数据以及从表中读取数据。换句话说，他们拥有全部权限。

他们编写 *SQL 语句*，这是可以编写来执行任何 CRUD 操作的通用 SQL 代码。这些人通常拥有*数据库管理员*（DBA）或*数据库工程师*等头衔。

## SQL 查询

拥有数据库*读取权限*的人只能执行读取操作，这意味着他们可以查看表中的数据。

他们编写 *SQL 查询*，这是一种更具体的 SQL 语句类型。查询用于查找和显示数据，也称为“读取”数据。此操作有时称为*查询表*。这些人通常拥有*数据分析师*或*数据科学家*等头衔。

接下来的两节是编写 SQL 查询的快速入门指南，因为这是你最常遇到的 SQL 代码类型。有关创建和更新表的更多详细信息，请参阅第 5 章。

## SELECT 语句

最基本的 SQL 查询（适用于任何 SQL 软件）是：

```sql
SELECT * FROM my_table;
```

它的意思是，显示名为 `my_table` 的表中的所有数据——所有列和所有行。

虽然 SQL 不区分大小写（`SELECT` 和 `select` 等效），但你会注意到有些单词是全大写，有些则不是。

*   查询中的大写单词称为*关键字*，这意味着 SQL 保留了它们来对数据执行某种操作。

*   所有其他单词均为小写。这包括表名、列名等。

大写和小写格式并非强制要求，但为了可读性，遵循这种良好的风格约定是值得的。

让我们回到这个查询：

```sql
SELECT * FROM my_table;
```

假设我不想返回当前状态下的所有数据，而是想：

*   过滤数据

*   排序数据

这时你需要修改 `SELECT` 语句以包含更多*子句*，结果将类似于：

```sql
SELECT *
FROM my_table
WHERE column1 > 100
ORDER BY column2;
```

有关所有子句的更多详细信息，请参阅第 4 章，但需要注意的主要一点是：子句必须始终按相同的顺序列出。

###### 注意

`--` 是 SQL 中注释的开始，意味着其后的文本仅用于文档说明，代码不会被执行。

在大多数情况下，`SELECT` 和 `FROM` 子句是必需的，所有其他子句都是可选的。例外情况是如果你在选择特定的数据库函数，那么只需要 `SELECT`。

记住子句顺序的经典助记符是：

> *Sweaty feet will give horrible odors*（汗脚会散发难闻的气味）。

如果你不想每次写查询时都想到汗脚，这里有一个我编的：

> *Start Fridays with grandma's homemade oatmeal*（周五从奶奶的自制燕麦粥开始）。

## 执行顺序

SQL 代码的执行顺序通常不是初级 SQL 课程中教授的内容，但我将其包含在这里，因为这是我在教来自 Python 编程背景的学生 SQL 时经常遇到的一个常见问题。

一个合理的假设是你*编写*子句的顺序与计算机*执行*子句的顺序相同，但事实并非如此。查询运行后，计算机处理数据的顺序如下：

1.  `FROM`

2.  `WHERE`

3.  `GROUP BY`

4.  `HAVING`

5.  `SELECT`

6.  `ORDER BY`

与你实际编写子句的顺序相比，你会注意到 `SELECT` 被移到了第五位。这里高层次的要点是 SQL 按此顺序工作：

1.  使用 `FROM` 收集所有数据

2.  使用 `WHERE` 过滤数据行

3.  使用 `GROUP BY` 将行分组

4.  使用 `HAVING` 过滤分组后的行

5.  使用 `SELECT` 指定要显示的列

6.  使用 `ORDER BY` 重新排列结果

# 数据模型

我想在速成课程的最后一节介绍一个简单的*数据模型*，并指出一些你经常在办公室里有趣的 SQL 对话中听到的术语。

数据模型是一种可视化表示，总结了数据库中所有表之间的相互关系，以及每个表的一些详细信息。图 1-3 是一个学生成绩数据库的简单数据模型。

![spg4 0103](img/spg4_0103.png)

###### 图 1-3\. 学生成绩数据模型

表 1-2 列出了描述数据模型中内容的术语。

表 1-2\. 用于描述数据模型内容的术语

| 术语 | 定义 | 示例 |
| --- | --- | --- |
| 数据库 | 数据库是以有组织的方式存储数据的地方。 | 此数据模型显示了学生成绩数据库中的所有数据。 |
| 表 | 表由行和列组成。在数据模型中，它们由矩形表示。 | 学生成绩数据库中有两个表：`Students` 和 `Grades`。 |
| 列 | 表由多个列组成，有时也称为属性或字段。每列包含特定类型的数据。在数据模型中，表中的所有列都列在每个矩形内。 | 在 `Students` 表中，列是 `student_id`、`student_name` 和 `date_of_birth`。 |
| 主键 | *主键*唯一标识表中的每一行数据。主键可以由表中的一列或多列组成。在数据模型中，它被标记为 `pk` 或带有钥匙图标。 | 在 `Students` 表中，主键是 `student_id` 列，这意味着每行数据的 `student_id` 值都是不同的。 |
| 外键 | 表中的*外键*引用另一个表中的主键。两个表可以通过公共列链接在一起。一个表可以有多个外键。在数据模型中，它被标记为 `fk`。 | 在 `Grades` 表中，`student_id` 是一个外键，这意味着该列中的值与 `Students` 表中相应主键列中的值匹配。 |
| 关系 | *关系*描述了一个表中的行如何映射到另一个表中的行。在数据模型中，它由一条两端带有符号的线表示。常见类型是一对一和一对多关系。 | 在此数据模型中，两个表具有一对多关系，由叉形符号表示。一个学生可以有多个成绩，或者 `Students` 表中的一行映射到 `Grades` 表中的多行。 |

有关这些术语的更多详细信息，请参阅第 5 章中的“创建表”。

你可能想知道为什么我们要花这么多时间阅读数据模型，而不是直接编写 SQL 代码！原因是你经常会编写链接多个表的查询，因此首先熟悉数据模型以了解它们如何连接是一个好主意。

数据模型通常可以在公司的文档库中找到。你可能想要打印出你经常使用的数据模型——既便于参考，也便于装饰桌面。



你也可以在关系型数据库管理系统（RDBMS）中编写查询，以查找数据模型中包含的信息，例如数据库中的表、表的列或表的约束。

# 第 2 章。我可以在哪里编写 SQL 代码？

本章介绍了三个可以编写 SQL 代码的地方：

# RDBMS 软件

要编写 SQL 代码，你首先需要下载一个 RDBMS，如 MySQL、Oracle、PostgreSQL、SQL Server 或 SQLite。每个 RDBMS 的细微差别在"RDBMS 软件"部分有重点说明。

# 数据库工具

一旦你下载了 RDBMS，编写 SQL 代码最基本的方式是通过*终端窗口*，这是一个纯文本的黑白屏幕。大多数人更喜欢使用*数据库工具*，这是一种更用户友好的应用程序，它在后台连接到 RDBMS。

数据库工具会有一个*图形用户界面*（GUI），允许用户直观地浏览表并更轻松地编辑 SQL 代码。"数据库工具"部分介绍了如何将数据库工具连接到 RDBMS。

# 其他编程语言

SQL 可以在许多其他编程语言中编写。本章特别关注两种：Python 和 R。它们是数据科学家和数据分析师常用的开源编程语言，他们也经常需要编写 SQL 代码。

你不必在 Python/R 和 RDBMS 之间来回切换，而是可以将 Python/R 直接连接到 RDBMS，并在 Python/R 中编写 SQL 代码。"其他编程语言"部分将逐步介绍如何操作。

# RDBMS 软件

本节包括本书涵盖的五种 RDBMS 的安装说明和简短代码片段。

## 选择哪个 RDBMS？

如果你在一家已经使用 RDBMS 的公司工作，你需要使用相同的 RDBMS。

如果你在进行个人项目，你需要决定使用哪个 RDBMS。你可以回顾第 1 章中的表 1-1，查看一些流行 RDBMS 的详细信息。

## 什么是终端窗口？

我将在本章中经常提到终端窗口，因为一旦你下载了 RDBMS，它是与 RDBMS 交互最基本的方式。

*终端窗口*是你计算机上的一个应用程序，通常具有黑色背景，并且只允许文本输入。应用程序名称因操作系统而异：

*   在 Windows 上，使用命令提示符应用程序。

*   在 macOS 和 Linux 上，使用终端应用程序。

一旦你打开一个终端窗口，你会看到一个*命令提示符*，它看起来像一个`>`后面跟着一个闪烁的方框。这意味着它已准备好接收用户的文本命令。

###### 提示

接下来的部分包含指向 Windows、macOS 和 Linux 的 RDBMS 安装程序下载链接。

在 macOS 和 Linux 上，除了下载安装程序，你也可以使用[Homebrew](https://brew.sh)包管理器。安装 Homebrew 后，你可以从终端运行简单的`brew install`命令来完成所有 RDBMS 的安装。

## SQLite

SQLite 是免费的，并且是最轻量级的安装，这意味着它不会占用你计算机太多空间，并且设置极其快速。对于 Windows 和 Linux，可以从[SQLite 下载页面](https://oreil.ly/gNagl)下载 SQLite 工具。macOS 已经预装了 SQLite。

###### 提示

开始使用 SQLite 最简单的方法是打开一个终端窗口并输入`sqlite3`。然而，使用这种方法，所有操作都在内存中进行，这意味着一旦你关闭 SQLite，更改将不会被保存。

```
> sqlite3
```

如果你想保存更改，你应该在打开时使用以下语法连接到数据库：

```
> sqlite3 my_new_db.db
```

SQLite 的命令提示符如下所示：

```
sqlite>
```

一些快速测试代码：

```
sqlite> CREATE TABLE test (id int, num int);
sqlite> INSERT INTO test VALUES (1, 100), (2, 200);
sqlite> SELECT * FROM test LIMIT 1;

1|100
```

显示数据库、显示表和退出：

```
sqlite> .databases
sqlite> .tables
sqlite> .quit
```

###### 提示

如果你想在输出中显示列名，请输入：

```
sqlite> .headers on
```

要再次隐藏它们，请输入：

```
sqlite> .headers off
```

## MySQL

MySQL 是免费的，尽管它现在归 Oracle 所有。可以从[MySQL 社区下载](https://oreil.ly/Bkv0m)页面下载 MySQL 社区服务器。或者，在 macOS 和 Linux 上，你可以通过在终端中输入`brew install mysql`来使用 Homebrew 进行安装。

MySQL 的命令提示符如下所示：

```
mysql>
```

一些快速测试代码：

```
mysql> CREATE TABLE test (id int, num int);
mysql> INSERT INTO test VALUES (1, 100), (2, 200);
mysql> SELECT * FROM test LIMIT 1;

+------+------+
| id   | num  |
+------+------+
|    1 |  100 |
+------+------+
1 row in set (0.00 sec)
```

显示数据库、切换数据库、显示表和退出：

```
mysql> show databases;
mysql> connect another_db;
mysql> show tables;
mysql> quit
```

## Oracle

Oracle 是专有软件，可在 Windows 和 Linux 机器上运行。可以从[Oracle 数据库 XE 下载页面](https://oreil.ly/FGoXw)下载免费的 Oracle 数据库快速版。

Oracle 的命令提示符如下所示：

```
SQL>
```

一些快速测试代码：

```
SQL> CREATE TABLE test (id int, num int);
SQL> INSERT INTO test VALUES (1, 100);
SQL> INSERT INTO test VALUES (2, 200);
SQL> SELECT * FROM test WHERE ROWNUM <=1;

        ID        NUM
---------- ----------
         1        100
```

显示数据库、显示所有表（包括系统表）、显示用户创建的表和退出：

```
SQL> SELECT * FROM global_name;
SQL> SELECT table_name FROM all_tables;
SQL> SELECT table_name FROM user_tables;
SQL> quit
```

## PostgreSQL

PostgreSQL 是免费的，经常与其他开源技术一起使用。可以从[PostgreSQL 下载](https://oreil.ly/8MyzC)页面下载 PostgreSQL。或者，在 macOS 和 Linux 上，你可以通过在终端中输入`brew install postgresql`来使用 Homebrew 进行安装。

PostgreSQL 的命令提示符如下所示：

```
postgres=#
```

一些快速测试代码：

```
postgres=# CREATE TABLE test (id int, num int);
postgres=# INSERT INTO test VALUES (1, 100),
  (2, 200);
postgres=# SELECT * FROM test LIMIT 1;

 id | num
----+-----
  1 | 100
(1 row)
```

显示数据库、切换数据库、显示表和退出：

```
postgres=# \l
postgres=# \c another_db
postgres=# \d
postgres=# \q
```

###### 提示

如果你看到`postgres-#`，这意味着你忘记在 SQL 语句末尾加分号。输入`;`，你应该会再次看到`postgres=#`。

如果你看到`:`，这意味着你已自动切换到 vi 文本编辑器，你可以通过输入`q`退出。

## SQL Server

SQL Server 是专有软件（由 Microsoft 拥有），可在 Windows 和 Linux 机器上运行。它也可以通过 Docker 安装。可以从[Microsoft SQL Server 下载](https://oreil.ly/zAxh9)页面下载免费的 SQL Server 速成版。

SQL Server 的命令提示符如下所示：

```
1>
```

一些快速测试代码：

```
 1> CREATE TABLE test (id int, num int);
2> INSERT INTO test VALUES (1, 100), (2, 200);
3> go
1> SELECT TOP 1 * FROM test;
2> go
```

```
 id         num
---------- ----------
         1        100

(1 row affected)
```

显示数据库、切换数据库、显示表和退出：

```
1> SELECT name FROM master.sys.databases;
2> go
1> USE another_db;
2> go
1> SELECT * FROM information_schema.tables;
2> go
1> quit
```

###### 注意

在*SQL Server*中，SQL 代码不会执行，直到你在新行输入`go`命令。

# 数据库工具



大多数人不会直接使用关系型数据库管理系统，而是通过数据库工具与数据库交互。数据库工具提供了友好的图形用户界面，让你能够通过点击和编写 SQL 代码，在用户友好的环境中操作。

在后台，数据库工具使用*数据库驱动*——一种帮助数据库工具与数据库通信的软件。图 2-1 展示了通过终端窗口直接访问数据库与通过数据库工具间接访问之间的视觉差异。

![spg4 0201](img/spg4_0201.png)

###### 图 2-1. 通过终端窗口与数据库工具访问关系型数据库的对比

市面上有多种数据库工具可供选择。有些专门针对单一关系型数据库系统，有些则支持多种系统。表 2-1 列出了每种关系型数据库系统及其对应的最流行数据库工具之一。表中所有数据库工具均可免费下载使用，此外还有许多商业工具可供选择。

表 2-1. 数据库工具对比表

| 关系型数据库系统 | 数据库工具 | 详情 |
| --- | --- | --- |
| SQLite | DB Browser for SQLite | - 与 SQLite 开发者不同- SQLite 众多工具选项之一 |
| MySQL | MySQL Workbench | - 与 MySQL 开发者相同 |
| Oracle | Oracle SQL Developer | - 由 Oracle 开发 |
| PostgreSQL | pgAdmin | - 与 PostgreSQL 贡献者不同- 随 PostgreSQL 安装包附带 |
| SQL Server | SQL Server Management Studio | - 由 Microsoft 开发 |
| 多种系统 | DBeaver | - 连接多种关系型数据库系统（包括上述五种）的众多工具选项之一 |

## 将数据库工具连接到数据库

打开数据库工具后，第一步是连接到数据库。这可以通过几种方式完成：

选项 1：创建新数据库

你可以通过编写`CREATE`语句创建全新的数据库：

```
CREATE DATABASE my_new_db;
```

之后，你可以创建表来填充数据库。更多详情请参阅第 5 章中的"创建表"部分。

选项 2：打开数据库文件

你可能已经下载或获得了一个带有*.db*扩展名的文件：

```
my_new_db.db
```

这个*.db*文件已经包含多个表。你只需在数据库工具中打开它，就可以开始与数据库交互。

选项 3：连接到现有数据库

你可能需要连接到计算机上或*远程服务器*上的数据库，这意味着数据位于其他位置的计算机上。这在当今*云计算*环境中非常普遍，人们使用亚马逊、谷歌或微软等公司拥有的服务器。

###### 注意

对于*SQLite*，无需填写这五个数据库连接字段，只需输入你要连接的*.db*数据库文件的文件路径。

正确填写数据库连接字段后，你应该就能访问数据库了。现在可以使用数据库工具查找感兴趣的表和字段，并开始编写 SQL 代码。

# 其他编程语言

SQL 可以在多种其他编程语言中编写。本章重点介绍两种流行的开源语言：Python 和 R。

作为数据科学家或数据分析师，你可能使用 Python 或 R 进行分析，同时也需要编写 SQL 查询从数据库中提取数据。

上述方法适合快速的一次性导出。但如果你需要持续编辑 SQL 查询或处理多个查询，这很快就会变得繁琐。

第二种方法允许你在单一工具中完成所有查询和分析，这在分析过程中需要调整查询时非常有用。本章剩余部分将提供第二种工作流程每个步骤的代码。

## 将 Python 连接到数据库

将 Python 连接到数据库需要三个步骤：

1.  为 Python 安装数据库驱动。

2.  在 Python 中设置数据库连接。

3.  在 Python 中编写 SQL 代码。

### 步骤 1：为 Python 安装数据库驱动

数据库驱动是帮助 Python 与数据库通信的软件，有许多驱动选项可供选择。表 2-2 包含了为每种关系型数据库系统安装流行驱动的代码。

这是一次性安装，需要通过`pip install`或`conda install`完成。以下代码应在终端窗口中运行。

表 2-2. 使用 pip 或 conda 为 Python 安装驱动

| 关系型数据库系统 | 选项 | 代码 |
| --- | --- | --- |
| SQLite | 不适用 | 无需安装（Python 3 自带 sqlite3） |
| MySQL | pip | `pip install mysql-connector-python` |
| conda | `conda install -c conda-forge mysql-connector-python` |
| Oracle | pip | `pip install cx_Oracle` |
| conda | `conda install -c conda-forge cx_oracle` |
| PostgreSQL | pip | `pip install psycopg2` |
| conda | `conda install -c conda-forge psycopg2` |
| SQL Server | pip | `pip install pyodbc` |
| conda | `conda install -c conda-forge pyodbc` |

### 步骤 2：在 Python 中设置数据库连接

要设置数据库连接，首先需要知道要连接的数据库的位置和名称，以及你的用户名和密码。更多详情请参阅"数据库连接字段"。

表 2-3 包含了每次计划在 Python 中编写 SQL 代码时需要运行的 Python 代码。你可以将其放在 Python 脚本的开头。

表 2-3. 设置数据库连接的 Python 代码

| 关系型数据库系统 | 代码 |
| --- | --- |
| SQLite | `import sqlite3 conn = sqlite3.connect('my_new_db.db')` |
| MySQL | `import mysql.connector conn = mysql.connector.connect( host='localhost', database='my_new_db', user='alice', password='password')` |
| Oracle | `# 连接到 Oracle Express Edition import cx_Oracle conn = cx_Oracle.connect(dsn='localhost/XE', user='alice', password='password')` |
| PostgreSQL | `import psycopg2 conn = psycopg2.connect(host='localhost', database='my_new_db', user='alice', password='password')` |
| SQL Server | `# 连接到 SQL Server Express import pyodbc conn = pyodbc.connect(driver='{SQL Server}', host='localhost\SQLEXPRESS', database='my_new_db', user='alice', password='password')` |

###### 提示

并非所有参数都是必需的。如果完全省略某个参数，将使用默认值。例如，默认主机是*localhost*，即你的计算机。如果没有设置用户名和密码，则可以省略这些参数。

### 步骤 3：在 Python 中编写 SQL 代码

数据库连接建立后，你就可以在 Python 代码中编写 SQL 查询了。

编写一个简单的查询来测试数据库连接：

```
cursor = conn.cursor()
cursor.execute('SELECT * FROM test;')
result = cursor.fetchall()
print(result)
```

```
[(1, 100),
 (2, 200)]
```

###### 警告

在 Python 中使用`cx_Oracle`时，请移除所有查询末尾的分号（`;`）以避免错误。

将查询结果保存为 pandas 数据框：

```
# pandas 必须已安装
import pandas as pd

df = pd.read_sql('''SELECT * FROM test;''', conn)
print(df)
print(type(df))

   id  num
0   1  100
1   2  200
<class 'pandas.core.frame.DataFrame'>
```

使用完数据库后关闭连接：

```
cursor.close()
conn.close()
```

关闭数据库连接始终是良好的实践，可以节省资源。

## 将 R 连接到数据库

将 R 连接到数据库需要三个步骤：

1.  为 R 安装数据库驱动

2.  在 R 中设置数据库连接



3.  在 R 中编写 SQL 代码

### 步骤 1：为 R 安装数据库驱动程序

数据库驱动程序是帮助 R 与数据库通信的软件，有许多驱动程序选项可供选择。表 2-4 包含了如何为每种关系数据库管理系统安装流行驱动程序的代码。

这是一次性安装。以下代码应在 R 中运行。

表 2-4. 为 R 安装驱动程序

| 关系数据库管理系统 | 代码 |
| --- | --- |
| SQLite | `install.packages("RSQLite")` |
| MySQL | `install.packages("RMySQL")` |
| Oracle | `ROracle` 包可以从 [Oracle ROracle 下载](https://oreil.ly/Hgp6p) 页面下载。 |
| | `setwd("folder_where_you_downloaded_ROracle")` |
| | `# 根据最新版本更新 .zip 文件的名称`<br>`install.packages("ROracle_1.3-2.zip", repos=NULL)` |
| PostgreSQL | `install.packages("RPostgres")` |
| SQL Server | 在 Windows 上，`odbc`（开放数据库连接）包是预装的。在 macOS 和 Linux 上，可以从 [Microsoft ODBC](https://oreil.ly/xrSP6) 页面下载。 |
| | `install.packages("odbc")` |

### 步骤 2：在 R 中设置数据库连接

要设置数据库连接，你首先需要知道要连接的数据库的位置和名称，以及你的用户名和密码。更多详情可以在 "数据库连接字段" 中找到。

表 2-5 包含了你每次计划在 R 中编写 SQL 代码时需要运行的 R 代码。你可以将其放在 R 脚本的顶部。

表 2-5. 设置数据库连接的 R 代码

| 关系数据库管理系统 | 代码 |
| --- | --- |
| SQLite | `library(DBI)`<br>`con <- dbConnect(RSQLite::SQLite(), "my_new_db.db")` |
| MySQL | `library(RMySQL)`<br>`con <- dbConnect(RMySQL::MySQL(), host="localhost", dbname="my_new_db", user="alice", password="password")` |
| Oracle | `library(ROracle)`<br>`drv <- dbDriver("Oracle")`<br>`con <- dbConnect(drv, "alice", "password", dbname="my_new_db")` |
| PostgreSQL | `library(RPostgres)`<br>`con <- dbConnect(RPostgres::Postgres(), host="localhost", dbname="my_new_db", user="alice", password="password")` |
| SQL Server | `library(DBI)`<br>`con <- DBI::dbConnect(odbc::odbc(), Driver="SQL Server", Server="localhost\\SQLEXPRESS", Database="my_new_db", User="alice", Password="password", Trusted_Connection="True")` |

###### 提示

并非所有参数都是必需的。如果你完全省略一个参数，那么将使用默认值。

*   例如，默认主机是 `localhost`，即你的计算机。
*   如果没有设置用户名和密码，那么这些参数可以省略。

### 步骤 3：在 R 中编写 SQL 代码

一旦建立了数据库连接，你就可以开始在 R 代码中编写 SQL 查询。

显示数据库中的所有表：

```
dbListTables(con)

[1] "test"
```

###### 提示

对于 `SQL Server`，包含模式名称以限制显示的表数量——`dbListTables(con, schema="dbo")`。`dbo` 代表数据库所有者，是 SQL Server 中的默认模式。

查看数据库中的 `test` 表：

```
dbReadTable(con, "test")

  id num
1  1 100
2  2 200
```

###### 注意

对于 `Oracle`，表名区分大小写。由于 Oracle 会自动将表名转换为大写，你可能需要运行以下命令：`dbReadTable(con, "TEST")`。

编写一个简单的查询并输出一个数据框：

```
df <- dbGetQuery(con, "SELECT * FROM test
                       WHERE id = 2")
print(df); class(df)

  id num
1  2 200
[1] "data.frame"
```

使用完数据库后关闭连接。

```
dbDisconnect(con)
```

关闭数据库连接始终是节省资源的良好实践。

# 第 3 章. SQL 语言

本章涵盖 SQL 基础知识，包括其标准、关键术语和子语言，并解答以下问题：

*   什么是 ANSI SQL，它与 SQL 有何不同？
*   什么是关键字与子句？
*   大小写和空白字符重要吗？
*   除了 `SELECT` 语句，还有什么？

# 与其他语言的比较

技术领域的一些人不认为 SQL 是一种真正的编程语言。

虽然 SQL 代表“结构化查询*语言*”，但你不能像使用其他一些流行的编程语言（如 Python、Java 或 C++）那样使用它。使用那些语言，你可以编写代码来指定计算机完成任务所需的确切步骤。这被称为*命令式编程*。

在 Python 中，如果你想对一系列值求和，你可以确切地告诉计算机你*如何*想要这样做。以下示例代码逐项遍历列表，并将每个值添加到运行总计中，最终计算总和：

```
calories = [90, 240, 165]
total = 0
for c in calories:
    total += c
print(total)
```

使用 SQL，你不是告诉计算机你*如何*想要做某事，而是描述你*想要*完成什么，在这种情况下就是计算总和。在幕后，SQL 会弄清楚如何最优地执行代码。这被称为*声明式编程*。

```
SELECT SUM(calories)
FROM workouts;
```

这里的主要要点是，SQL 不是像 Python、Java 或 C++ 那样的*通用编程语言*，可以用于各种应用程序。相反，SQL 是一种*专用编程语言*，专门用于管理关系数据库中的数据。

# ANSI 标准

*美国国家标准协会*（ANSI）是一个总部位于美国的组织，负责记录从饮用水到螺母和螺栓等各种事物的标准。

SQL 在 1986 年成为 ANSI 标准。1989 年，他们发布了一份非常详细的规范文件（想想数百页），规定了数据库语言应该能够做什么以及应该如何做。每隔几年，标准就会更新，这就是为什么你会听到像 ANSI-89 和 ANSI-92 这样的术语，它们分别是 1989 年和 1992 年添加的不同 SQL 标准集。最新的标准是 ANSI SQL2016。

即使有了标准，也没有两个关系数据库管理系统是完全相同的。虽然有些旨在完全符合 ANSI 标准，但它们都只是部分符合 ANSI 标准。每个供应商最终选择实施哪些标准以及构建哪些仅在其软件中有效的附加功能。

假设你有一个在 `Oracle` 中运行的以下查询。它不符合 ANSI 标准，因为 `DECODE` 函数仅在 `Oracle` 中可用，而其他软件中没有。如果我将查询复制到 `SQL Server`，代码将无法运行：

```
-- Oracle 特定代码
SELECT item, DECODE (flag, 0, 'No', 1, 'Yes')
             AS Yes_or_No
FROM items;
```

以下查询具有相同的逻辑，但使用了 `CASE` 语句，这是 ANSI 标准。因此，它将在 `Oracle`、`SQL Server` 和其他软件中运行：

```
-- 适用于任何关系数据库管理系统的代码
SELECT item, CASE WHEN flag = 0 THEN 'No'
             ELSE 'Yes' END AS Yes_or_No
FROM items;
```

# SQL 术语

下面是一段 SQL 代码块，显示了每位员工在 2021 年完成的销售额。我们将使用此代码块来突出显示一些 SQL 术语。

```
-- 2021 年完成的销售额
SELECT e.name, COUNT(s.sale_id) AS num_sales
FROM employee e
  LEFT JOIN sales s ON e.emp_id = s.emp_id
WHERE YEAR(s.sale_date) = 2021
  AND s.closed IS NOT NULL
GROUP BY e.name;
```

## 关键字和函数

关键字和函数是 SQL 内置的术语。

### 关键字

*关键字*是在 SQL 中已经具有某种含义的文本。代码块中的所有关键字在此处加粗：



# SQL 基础概念

## 函数

*函数*是一种特殊的关键字类型。它接受零个或多个输入，对输入进行处理，并返回一个输出。在 SQL 中，函数通常后跟括号，但并非总是如此。代码块中的两个函数已加粗显示：

```sql
SELECT e.name, COUNT(s.sale_id) AS num_sales
FROM employee e
  LEFT JOIN sales s ON e.emp_id = s.emp_id
WHERE YEAR(s.sale_date) = 2021
  AND s.closed IS NOT NULL
GROUP BY e.name;
```

函数分为四类：数值、字符串、日期时间和其他：

*   `COUNT()` 是一个数值函数。它接受一个列，并返回非空行（具有值的行）的数量。

*   `YEAR()` 是一个日期函数。它接受一个日期或日期时间数据类型的列，提取年份，并将值作为新列返回。

常用函数列表可在 表 7-2 中找到。

## 标识符和别名

标识符和别名是用户定义的术语。

### 标识符

*标识符*是数据库对象的名称，例如表或列。代码块中的所有标识符已加粗显示：

```sql
SELECT e.name, COUNT(s.sale_id) AS num_sales
FROM employee e
  LEFT JOIN sales s ON e.emp_id = s.emp_id
WHERE YEAR(s.sale_date) = 2021
  AND s.closed IS NOT NULL
GROUP BY e.name;
```

标识符应以字母（`a`-`z` 或 `A`-`Z`）开头，后跟字母、数字和下划线（`_`）的任意组合。某些软件允许使用其他字符，如 `@`、`#` 和 `$`。

为了可读性，标识符通常使用小写，而关键字使用大写，尽管代码的运行与大小写无关。

> **提示**
>
> 作为最佳实践，标识符不应与现有关键字同名。例如，您不希望将列命名为 `COUNT`，因为这已经是 SQL 中的关键字。

如果您仍然选择这样做，可以通过将标识符用双引号括起来来避免混淆。因此，与其将列命名为 `COUNT`，您可以将其命名为 `"COUNT"`，但最好使用完全不同的名称，如 `num_sales`。

*MySQL* 使用反引号（`` ` ``）而不是双引号（`""`）来括起标识符。

### 别名

*别名*临时重命名列或表，仅在查询期间有效。换句话说，新的别名名称将显示在查询结果中，但原始列名在您查询的表中将保持不变。代码块中的所有别名已加粗显示：

```sql
SELECT e.name, COUNT(s.sale_id) AS num_sales
FROM employee e
  LEFT JOIN sales s ON e.emp_id = s.emp_id
WHERE YEAR(s.sale_date) = 2021
  AND s.closed IS NOT NULL
GROUP BY e.name;
```

标准做法是在重命名列时使用 `AS`（`AS num_sales`），在重命名表时不使用额外文本（`e`）。但从技术上讲，两种语法都适用于列和表。

除了列和表之外，如果您想临时命名一个子查询，别名也很有用。

## 语句和子句

这些是引用 SQL 代码子集的方式。

### 语句

*语句*以关键字开头，以分号结尾。整个代码块称为 `SELECT` 语句，因为它以关键字 `SELECT` 开头。

```sql
SELECT e.name, COUNT(s.sale_id) AS num_sales
FROM employee e
  LEFT JOIN sales s ON e.emp_id = s.emp_id
WHERE YEAR(s.sale_date) = 2021
  AND s.closed IS NOT NULL
GROUP BY e.name;
```

> **提示**
>
> 许多提供图形用户界面的数据库工具不需要在语句末尾使用分号（`;`）。

`SELECT` 语句是最流行的 SQL 语句类型，通常被称为查询，因为它在数据库中查找数据。其他类型的语句在“子语言”中介绍。

### 子句

*子句*是引用语句特定部分的方式。这是我们原始的 `SELECT` 语句：

```sql
SELECT e.name, COUNT(s.sale_id) AS num_sales
FROM employee e
  LEFT JOIN sales s ON e.emp_id = s.emp_id
WHERE YEAR(s.sale_date) = 2021
  AND s.closed IS NOT NULL
GROUP BY e.name;
```

此语句包含四个主要子句：

*   `SELECT` 子句

    ```sql
    SELECT e.name, COUNT(s.sale_id) AS num_sales
    ```

*   `FROM` 子句

    ```sql
    FROM employee e
      LEFT JOIN sales s ON e.emp_id = s.emp_id
    ```

*   `WHERE` 子句

    ```sql
    WHERE YEAR(s.sale_date) = 2021
      AND s.closed IS NOT NULL
    ```

*   `GROUP BY` 子句

    ```sql
    GROUP BY e.name;
    ```

在对话中，您经常会听到人们将语句的某个部分称为“查看 `FROM` 子句中的表”。这是放大代码特定部分的一种有用方式。

> **注意**
>
> 此语句实际上比列出的四个子句更多。在语法中，子句是包含主语和动词的句子的一部分。因此，您可以将以下内容称为 `LEFT JOIN` 子句，如果您想更具体地说明您所指的代码部分：

```sql
LEFT JOIN sales s ON e.emp_id = s.emp_id
```

六个最流行的子句以 `SELECT`、`FROM`、`WHERE`、`GROUP BY`、`HAVING` 和 `ORDER BY` 开头，并在第 4 章中详细介绍。

## 表达式和谓词

这些是函数、标识符等的组合。

### 表达式

*表达式*可以被视为产生值的公式。代码块中的一个表达式是：

```sql
COUNT(s.sale_id)
```

此表达式包含一个函数（`COUNT`）和一个标识符（`s.sale_id`）。它们共同构成了一个计算销售数量的表达式。

其他表达式示例包括：

*   `s.sale_id + 10` 是一个包含基本数学运算的数值表达式。

*   `CURRENT_DATE` 是一个日期时间表达式，只是一个返回当前日期的函数。

### 谓词

*谓词*是产生三个值之一的逻辑比较：`TRUE`/`FALSE`/`UNKNOWN`。它们有时被称为*条件语句*。代码块中的三个谓词已加粗显示：

```sql
SELECT e.name, COUNT(s.sale_id) AS num_sales
FROM employee e
  LEFT JOIN sales s ON e.emp_id = s.emp_id
WHERE YEAR(s.sale_date) = 2021
  AND s.closed IS NOT NULL
GROUP BY e.name;
```

从这些示例中您会注意到：

*   等号（`=`）是比较值最流行的运算符。

*   `NULL` 表示没有值。在检查字段是否没有值时，您应该写 `IS NULL` 而不是 `= NULL`。

## 注释、引号和空白

这些是在 SQL 中具有意义的标点符号。

### 注释

*注释*是在代码运行时被忽略的文本，如下所示。

```sql
 -- Sales closed in 2021
```

在代码中包含注释很有用，这样其他代码审查者（包括未来的您！）可以快速理解代码的意图，而无需阅读全部内容。

要注释掉：

*   单行文本：

```sql
-- These are my comments
```

*   多行文本：

```sql
/* These are
my comments */
```

### 引号

在 SQL 中可以使用两种类型的引号：单引号和双引号。

```sql
SELECT "This column"
FROM my_table
WHERE name = 'Bob';
```

**单引号：字符串**

看看 `'Bob'`。单引号用于引用字符串值。在实践中，您会看到比双引号多得多的单引号。

**双引号：标识符**



请查看 `"This column"`。双引号用于引用标识符。在这种情况下，由于 `This` 和 `column` 之间存在空格，双引号对于将 `This column` 解释为列名是必要的。如果没有双引号，SQL 会因为空格而抛出错误。也就是说，最佳实践是在命名列时使用 `_` 而不是空格，以避免使用双引号。

###### 注意

*MySQL* 使用反引号（``）来包围标识符，而不是双引号（`""`）。

### 空白

SQL 不关心术语之间的空格数量。无论是一个空格、一个制表符还是一个换行符，SQL 都会从第一个关键字开始执行查询，直到语句末尾的分号。以下两个查询是等效的。

```
SELECT * FROM my_table;
```

```
SELECT *
  FROM my_table;
```

###### 注意

对于简单的 SQL 查询，你可能会看到代码全部写在一行上。对于有几十行甚至几百行的较长查询，你会看到新子句使用新行，列出多个列或表时使用制表符等。

最终目标是拥有可读的代码，因此你需要决定如何设置代码间距（或遵循公司的指导方针），使其看起来整洁并能快速浏览。

# 子语言

SQL 中可以编写多种类型的语句。它们都属于五种子语言之一，详见 表 3-1。

表 3-1\. SQL 子语言

| 子语言 | 描述 | 常用命令 | 参考章节 |
| --- | --- | --- | --- |
| 数据查询语言 (DQL) | 这是大多数人熟悉的语言。这些语句用于从数据库对象（如表）中检索信息，通常被称为 SQL 查询。 | `SELECT` | 本书大部分内容致力于 DQL |
| 数据定义语言 (DDL) | 这是用于定义或创建数据库对象（如表或索引）的语言。 | `CREATE` `ALTER` `DROP` | 创建、更新和删除 |
| 数据操作语言 (DML) | 这是用于操作或修改数据库中数据的语言。 | `INSERT` `UPDATE` `DELETE` | 创建、更新和删除 |
| 数据控制语言 (DCL) | 这是用于控制数据库中数据访问的语言，有时被称为权限或特权。 | `GRANT` `REVOKE` | 未涵盖 |
| 事务控制语言 (TCL) | 这是用于管理数据库中事务或对数据库应用永久更改的语言。 | `COMMIT` `ROLLBACK` | 事务管理 |

虽然大多数数据分析师和数据科学家会编写 DQL `SELECT` 语句来查询表，但重要的是要知道数据库管理员和数据工程师也会用这些其他子语言编写代码来维护数据库。

# 第 4 章\. 查询基础

*查询*是 `SELECT` 语句的昵称，它由六个主要子句组成。本章的每一节都详细涵盖一个子句：

1.  `SELECT`

2.  `FROM`

3.  `WHERE`

4.  `GROUP BY`

5.  `HAVING`

6.  `ORDER BY`

本章最后一节涵盖了 LIMIT 子句，*MySQL*、*PostgreSQL* 和 *SQLite* 均支持该子句。

本章中的代码示例引用了四个表：

`waterfall`

密歇根上半岛的瀑布

`owner`

瀑布的所有者

`county`

瀑布所在的县

`tour`

包含多个瀑布站点的旅游路线

这是一个使用六个主要子句的示例查询。其后是查询结果，也称为*结果集*。

```
-- 包含 2 个或更多公共瀑布的旅游路线
SELECT   t.name AS tour_name,
         COUNT(*) AS num_waterfalls
FROM     tour t LEFT JOIN waterfall w
         ON t.stop = w.id
WHERE    w.open_to_public = 'y'
GROUP BY t.name
HAVING   COUNT(*) >= 2
ORDER BY tour_name;

tour_name  num_waterfalls
---------- ---------------
M-28                     6
Munising                 6
US-2                     4
```

*查询*数据库意味着从数据库中检索数据，通常是从一个或多个表中检索。

###### 注意

也可以查询*视图*而不是表。视图看起来像表，并且派生自表，但它们本身不保存任何数据。更多关于视图的信息可以在 第 5 章 的 “视图” 中找到。

# SELECT 子句

`SELECT` 子句指定你希望语句返回的列。

在 `SELECT` 子句中，`SELECT` 关键字后跟一个由逗号分隔的列名和/或表达式列表。每个列名和/或表达式随后成为结果中的一列。

## 选择列

最简单的 `SELECT` 子句列出 `FROM` 子句中表的一个或多个列名：

```
SELECT id, name
FROM owner;

id    name
----- ----------------
    1 Pictured Rocks
    2 Michigan Nature
    3 AF LLC
    4 MI DNR
    5 Horseshoe Falls
```

## 选择所有列

要返回表中的所有列，你可以使用单个星号，而不是写出每个列名：

```
SELECT *
FROM owner;

id    name             phone         type
----- ---------------- ------------- --------
    1 Pictured Rocks   906.387.2607  public
    2 Michigan Nature  517.655.5655  private
    3 AF LLC                         private
    4 MI DNR           906.228.6561  public
    5 Horseshoe Falls  906.387.2635  private
```

###### 警告

星号在测试查询时是一个有用的快捷方式，因为它可以节省你大量的输入。然而，在生产代码中使用星号是有风险的，因为表中的列可能会随时间变化，导致当列数少于或多于预期时代码失败。

## 选择表达式

除了简单地列出列之外，你还可以在 `SELECT` 子句中列出更复杂的表达式，以作为结果中的列返回。

以下语句包含一个计算人口减少 10% 的表达式，四舍五入到零位小数：

```
SELECT name, ROUND(population * 0.9, 0)
FROM county;

name       ROUND(population * 0.9, 0)
---------- ---------------------------
Alger                             8876
Baraga                            7871
Ontonagon                         7036
...
```

## 选择函数

`SELECT` 列表中的表达式通常引用你正在提取的表中的列，但也有例外。例如，一个不引用任何表的常见函数是返回当前日期的函数：

```
SELECT CURRENT_DATE;

CURRENT_DATE
-------------
2021-12-01
```

前面的代码在 *MySQL*、*PostgreSQL* 和 *SQLite* 中有效。在其他 RDBMS 中有效的等效代码可以在 第 7 章 的 “日期时间函数” 中找到。

###### 注意

大多数查询都包含 `SELECT` 和 `FROM` 子句，但在使用特定的数据库函数（如 `CURRENT_DATE`）时，只需要 `SELECT` 子句。

也可以在 `SELECT` 子句中包含*子查询*（嵌套在另一个查询中的查询）的表达式。更多细节可以在 “选择子查询” 中找到。

## 列别名



# 列别名与限定列

*列别名*的目的是为`SELECT`子句中列出的任何列或表达式提供一个临时名称。这个临时名称，即列别名，随后将作为结果显示中的列名。

请注意，这不是永久性的名称更改，因为原始表中的列名保持不变。别名仅存在于查询内部。

以下代码显示三列。

```sql
SELECT id, name,
       ROUND(population * 0.9, 0)
FROM county;

id    name       ROUND(population * 0.9, 0)
----- ---------- ---------------------------
    2 Alger                             8876
    6 Baraga                            7871
    7 Ontonagon                         7036
...
```

假设我们想重命名结果中的列名。`id`过于模糊，我们希望给它一个更具描述性的名称。`ROUND(population * 0.9, 0)`太长，我们希望给它一个更简单的名称。

要创建列别名，你需要在列名或表达式后跟上 (1) 一个别名名称，或 (2) `AS`关键字和一个别名名称。

```sql
 -- alias_name
SELECT id county_id, name,
       ROUND(population * 0.9, 0) estimated_pop
FROM county;
```

或：

```sql
 -- AS alias_name
SELECT id AS county_id, name,
       ROUND(population * 0.90, 0) AS estimated_pop
FROM county;

county_id  name       estimated_pop
---------- ---------- --------------
         2 Alger                8876
         6 Baraga               7871
         7 Ontonagon            7036
...
```

在创建别名时，这两种选项在实践中都会使用。在`SELECT`子句中，第二种选项更受欢迎，因为`AS`关键字在视觉上更容易区分列名和别名，尤其是在列名列表较长时。

> **注意：** 较旧版本的*PostgreSQL*在创建列别名时需要使用`AS`。

虽然列别名不是必需的，但在处理表达式时强烈建议使用它们，以便为结果中的列提供有意义的名称。

### 别名的大小写敏感性和标点符号

从列别名`county_id`和`estimated_pop`可以看出，命名列别名的惯例是使用小写字母，并用下划线代替空格。

你也可以使用双引号语法创建包含大写字母、空格和标点符号的别名，如本例所示：

```sql
SELECT id AS "Waterfall #",
  name AS "Waterfall Name"
FROM waterfall;

Waterfall #  Waterfall Name
------------ ---------------
           1 Munising Falls
           2 Tannery Falls
           3 Alger Falls
...
```

## 限定列

假设你编写了一个从两个表中提取数据的查询，并且这两个表都包含一个名为`name`的列。如果你只是在`SELECT`子句中包含`name`，代码将不知道你指的是哪个表。

为了解决这个问题，你可以通过表名来*限定*列名。换句话说，你可以使用*点表示法*（如`table_name.column_name`）为列添加前缀，以指定它属于哪个表。

以下示例查询单个表，因此虽然这里不需要限定列，但为了演示目的而展示。这就是如何通过表名限定列：

```sql
SELECT owner.id, owner.name
FROM owner;
```

> **提示：** 如果你在 SQL 中遇到引用*模糊列名*的错误，这意味着你的查询中有多个表具有同名的列，并且你没有指定你指的是哪个表/列组合。你可以通过限定列名来解决此错误。

### 限定表

如果你通过表名限定列名，你也可以通过其数据库或模式名称来限定该表名。以下查询专门从`sqlbook`模式中的`owner`表检索数据：

```sql
SELECT sqlbook.owner.id, sqlbook.owner.name
FROM sqlbook.owner;
```

前面的代码很长，因为`sqlbook.owner`被重复了多次。为了节省输入，你可以提供一个*表别名*。以下示例为表`owner`指定别名`o`：

```sql
SELECT o.id, o.name
FROM sqlbook.owner o;
```

或：

```sql
SELECT o.id, o.name
FROM owner o;
```

## 选择子查询

*子查询*是嵌套在另一个查询中的查询。子查询可以位于各种子句中，包括`SELECT`子句。

在以下示例中，除了`id`、`name`和`population`之外，假设我们还想查看所有县的平均人口。通过包含子查询，我们在结果中创建了一个用于平均人口的新列。

```sql
SELECT id, name, population,
       (SELECT AVG(population) FROM county)
       AS average_pop
FROM county;

id    name       population  average_pop
----- ---------- ----------- ------------
    2 Alger             9862        18298
    6 Baraga            8746        18298
    7 Ontonagon         7818        18298
...
```

这里需要注意几点：

*   子查询必须用括号括起来。

*   在`SELECT`子句中编写子查询时，强烈建议你指定一个列别名，本例中为`average_pop`。这样，该列在结果中就有一个简单的名称。

*   `average_pop`列中只有一个值在所有行中重复。当在`SELECT`子句中包含子查询时，子查询的结果必须返回单列和零行或一行，如下面计算平均人口的子查询所示。

```sql
SELECT AVG(population) FROM county;

AVG(population)
----------------
           18298
```

*   如果子查询返回零行，则新列将填充`NULL`值。

### 关联子查询的性能问题

以下查询返回每个所有者的瀑布数量。注意子查询中的`o.id = w.owner_id`步骤引用了外部查询中的`owner`表，使其成为关联子查询。

```sql
SELECT o.id, o.name,
       (SELECT COUNT(*) FROM waterfall w
       WHERE o.id = w.owner_id) AS num_waterfalls
FROM owner o;

id    name             num_waterfalls
----- ---------------- ---------------
    1 Pictured Rocks                 3
    2 Michigan Nature                3
    3 AF LLC                         1
    4 MI DNR                         1
    5 Horseshoe Falls                0
```

更好的方法是使用`JOIN`重写查询。这样，表首先连接在一起，然后运行查询的其余部分，这比为每行数据重新运行子查询要快得多。更多关于连接的信息可以在第 9 章的“连接表”中找到。

```sql
 SELECT   o.id, o.name,
         COUNT(w.id) AS num_waterfalls
FROM     owner o LEFT JOIN waterfalls w
         ON o.id = w.owner_id
GROUP BY o.id, o.name

id    name             num_waterfalls
----- ---------------- ---------------
    1 Pictured Rocks                 3
    2 Michigan Nature                3
    3 AF LLC                         1
    4 MI DNR                         1
    5 Horseshoe Falls                0
```

## DISTINCT

当列列在`SELECT`子句中时，默认情况下，所有行都会返回。为了更明确，你可以包含`ALL`关键字，但它是完全可选的。以下查询返回每个`type`/`open_to_public`组合。

```sql
SELECT o.type, w.open_to_public
FROM owner o
JOIN waterfall w ON o.id = w.owner_id;
```

或：

```sql
SELECT ALL o.type, w.open_to_public
FROM owner o
JOIN waterfall w ON o.id = w.owner_id;

type     open_to_public
-------- ---------------
public   y
public   y
public   y
private  y
private  y
private  y
private  y
public   y
```



如果你想从结果中移除重复的行，可以使用 `DISTINCT` 关键字。以下查询返回一个唯一的 `type`/`open_to_public` 组合列表。

```sql
SELECT DISTINCT o.type, w.open_to_public
FROM owner o
JOIN waterfall w ON o.id = w.owner_id;

type     open_to_public
-------- ---------------
public   y
private  y
```

### COUNT 和 DISTINCT

要统计*单个列*中唯一值的数量，你可以在 `SELECT` 子句中组合使用 `COUNT` 和 `DISTINCT` 关键字。以下查询返回唯一 `type` 值的数量。

```sql
SELECT COUNT(DISTINCT type) AS unique
FROM owner;

unique
-------
      2
```

要统计*多个列*的唯一组合数量，你可以将一个 `DISTINCT` 查询包装成一个子查询，然后对子查询执行 `COUNT`。以下查询返回唯一的 `type`/`open_to_public` 组合的数量。

```sql
SELECT COUNT(*) AS num_unique
FROM (SELECT DISTINCT o.type, w.open_to_public
      FROM owner o JOIN waterfall w
      ON o.id = w.owner_id) my_subquery;

num_unique
-----------
         2
```

`MySQL` 和 `PostgreSQL` 支持在多个列上使用 `COUNT(DISTINCT)` 语法。以下两个查询等效于前面的查询，无需使用子查询：

```sql
-- MySQL 等效写法
SELECT COUNT(DISTINCT o.type, w.open_to_public)
       AS num_unique
       FROM owner o JOIN waterfall w
            ON o.id = w.owner_id;

-- PostgreSQL 等效写法
SELECT COUNT(DISTINCT (o.type, w.open_to_public))
       AS num_unique
       FROM owner o JOIN waterfall w
            ON o.id = w.owner_id;

num_unique
-----------
          2
```

# FROM 子句

`FROM` 子句用于指定你要检索的数据来源。最简单的情况是在查询的 `FROM` 子句中命名单个表或视图。

```sql
SELECT name
FROM waterfall;
```

你可以使用点表示法，通过数据库或模式名称来限定表或视图。以下查询专门从 `sqlbook` 模式中的 `waterfall` 表检索数据：

```sql
SELECT name
FROM sqlbook.waterfall;
```

## 从多个表中查询

你通常不是从一个表中检索数据，而是希望从多个表中汇集数据。最常见的方法是在 `FROM` 子句中使用 `JOIN` 子句。以下查询从 `waterfall` 和 `tour` 两个表中检索数据，并显示一个结果表。

```sql
SELECT *
FROM waterfall w JOIN tour t
     ON w.id = t.stop;

id    name            ... name      stop  ...
----- ---------------     --------- -----
    1 Munising Falls      M-28          1
    1 Munising Falls      Munising      1
    2 Tannery Falls       Munising      2
    3 Alger Falls         M-28          3
    3 Alger Falls         Munising      3
...
```

让我们分解代码块的每个部分。

### 表别名

```sql
waterfall w JOIN tour t
```

`waterfall` 和 `tour` 表被赋予了表别名 `w` 和 `t`，这是查询中表的临时名称。`JOIN` 子句中不强制要求使用表别名，但它们对于缩短需要在 `ON` 和 `SELECT` 子句中引用的表名非常有帮助。

### JOIN … ON …

```sql
waterfall w JOIN tour t
ON w.id = t.stop
```

这两个表通过 `JOIN` 关键字连接在一起。`JOIN` 子句后面总是跟着一个 `ON` 子句，它指定了表之间应如何关联。在这个例子中，`waterfall` 表中瀑布的 `id` 必须与 `tour` 表中瀑布的 `stop` 匹配。

###### 注意

你可能会看到 `FROM`、`JOIN` 和 `ON` 子句位于不同的行或缩进。这不是必需的，但为了可读性，特别是当你连接多个表时，这样做很有帮助。

### 结果表

查询总是产生一个单一的表。`waterfall` 表有 12 列，`tour` 表有 3 列。将这些表连接在一起后，结果表有 15 列。

```sql
id    name            ... name      stop  ...
----- ---------------     --------- -----
    1 Munising Falls      M-28          1
    1 Munising Falls      Munising      1
    2 Tannery Falls       Munising      2
    3 Alger Falls         M-28          3
    3 Alger Falls         Munising      3
...
```

你会注意到结果表中有两个名为 `name` 的列。第一个来自 `waterfall` 表，第二个来自 `tour` 表。要在 `SELECT` 子句中引用它们，你需要限定列名。

```sql
SELECT w.name, t.name
FROM waterfall w JOIN tour t
     ON w.id = t.stop;

name            name
--------------- ---------
Munising Falls  M-28
Munising Falls  Munising
Tannery Falls   Munising
...
```

为了区分这两列，你还应该为列名设置别名。

```sql
SELECT w.name AS waterfall_name,
       t.name AS tour_name
FROM waterfall w JOIN tour t
     ON w.id = t.stop;

waterfall_name  tour_name
--------------- ----------
Munising Falls  M-28
Munising Falls  Munising
Tannery Falls   Munising
Alger Falls     M-28
Alger Falls     Munising
...
```

### JOIN 的变体

在前面的例子中，如果一个瀑布没有出现在任何旅游路线中，那么它就不会出现在结果表中。如果你想在结果中看到所有的瀑布，你需要使用不同类型的连接。

SQL 中使用了多种连接类型，这在第 9 章的“连接表”中有更详细的介绍。

## 从子查询中查询

子查询是嵌套在另一个查询内部的查询。`FROM` 子句中的子查询应该是独立的 `SELECT` 语句，这意味着它们完全不引用外部查询，并且可以独立运行。

###### 注意

`FROM` 子句中的子查询也称为*派生表*，因为子查询最终在查询期间本质上充当一个表。

以下查询列出了所有公有的瀑布，子查询部分已加粗。

```sql
SELECT w.name AS waterfall_name,
       o.name AS owner_name
FROM (SELECT * FROM owner WHERE type = 'public') o
     JOIN waterfall w
     ON o.id = w.owner_id;

waterfall_name  owner_name
--------------- ---------------
Little Miners   Pictured Rocks
Miners Falls    Pictured Rocks
Munising Falls  Pictured Rocks
Wagner Falls    MI DNR
```

理解查询的执行顺序非常重要。

### 步骤 1：执行子查询

首先执行子查询的内容。你可以看到这产生了一个仅包含公有所有者的表：

```sql
SELECT * FROM owner WHERE type = 'public';

id    name            phone         type
----- --------------- ------------- -------
    1 Pictured Rocks  906.387.2607  public
    4 MI DNR          906.228.6561  public
```

回到原始查询，你会注意到子查询后面紧跟着字母 `o`。这是我们分配给子查询结果的临时名称或别名。

###### 注意

在 `MySQL`、`PostgreSQL` 和 `SQL Server` 中，`FROM` 子句中的子查询需要别名，但在 Oracle 和 SQLite 中则不需要。

### 步骤 2：执行整个查询

接下来，你可以认为字母 `o` 取代了子查询的位置。现在查询照常执行。

```sql
SELECT w.name AS waterfall_name,
       o.name AS owner_name
FROM o JOIN waterfall w
     ON o.id = w.owner_id;

waterfall_name  owner_name
--------------- ---------------
Little Miners   Pictured Rocks
Miners Falls    Pictured Rocks
Munising Falls  Pictured Rocks
Wagner Falls    MI DNR
```

## 为什么在 FROM 子句中使用子查询？



使用子查询的主要优势在于，你可以将一个大问题分解成若干个小问题。以下是两个示例：

## 示例 1：多步骤获取结果

假设你想找出一次旅行的平均停靠站点数。首先，你需要找出每次旅行的停靠站点数，然后计算平均值。

以下查询找出每次旅行的停靠站点数：

```sql
SELECT name, MAX(stop) as num_stops
FROM tour
GROUP BY name;

name      num_stops
--------- ----------
M-28              11
Munising           6
US-2              14
```

然后，你可以将这个查询转换为子查询，并在其外围编写另一个查询来计算平均值：

```sql
SELECT AVG(num_stops) FROM
(SELECT name, MAX(stop) as num_stops
FROM tour
GROUP BY name) tour_stops;

AVG(num_stops)
-----------------
10.3333333333333
```

## 示例 2：FROM 子句中的表过大

最初的目标是列出所有公共瀑布。实际上，这可以不用子查询，而是通过 `JOIN` 来完成：

```sql
 SELECT w.name AS waterfall_name,
       o.name AS owner_name
FROM   owner o
       JOIN waterfall w ON o.id = w.owner_id
WHERE  o.type = 'public';

waterfall_name  owner_name
--------------- ---------------
Little Miners   Pictured Rocks
Miners Falls    Pictured Rocks
Munising Falls  Pictured Rocks
Wagner Falls    MI DNR
```

假设这个查询运行时间非常长。当你连接巨大的表（想象一下数千万行）时，就可能发生这种情况。有多种方法可以重写查询以加快速度，其中之一就是使用子查询。

由于我们只对公共所有者感兴趣，我们可以先编写一个子查询来过滤掉所有私人所有者。然后，将这个较小的 `owner` 表与 `waterfall` 表连接，这样耗时更少，并且产生相同的结果。

```sql
 SELECT w.name AS waterfall_name,
       o.name AS owner_name
FROM   (SELECT * FROM owner
       WHERE type = 'public') o
       JOIN waterfall w ON o.id = w.owner_id;

waterfall_name  owner_name
--------------- ---------------
Little Miners   Pictured Rocks
Miners Falls    Pictured Rocks
Munising Falls  Pictured Rocks
Wagner Falls    MI DNR
```

这些只是子查询如何用于将一个更大的查询分解成更小步骤的众多示例中的两个。

# WHERE 子句

`WHERE` 子句用于将查询结果限制为仅感兴趣的行，或者简单地说，它是过滤数据的地方。你很少会想显示表中的所有行，而是想显示符合特定条件的行。

> **提示**
> 当探索一个包含数百万行的表时，你永远不想执行 `SELECT * FROM my_table;`，因为它会花费不必要长的时间来运行。

相反，过滤数据是一个好主意。两种常见的方法是：

1.  在 `WHERE` 子句中按列过滤。更好的是，按已索引的列过滤，以使检索更快。

```sql
 SELECT *
FROM my_table
WHERE year_id = 2021;
```

2.  使用 `LIMIT` 子句（或在 Oracle 中使用 `WHERE ROWNUM <= 10`，或在 SQL Server 中使用 `SELECT TOP 10 *`）显示前几行数据。

```sql
 SELECT *
FROM my_table
LIMIT 10;
```

以下查询找出所有名称中不包含 *Falls* 的瀑布。关于 `LIKE` 关键字的更多信息可以在第 7 章中找到。

```sql
SELECT id, name
FROM waterfall
WHERE name NOT LIKE '%Falls%';

id    name
----- ----------------
    7 Little Miners
   14 Rapid River Fls
```

加粗部分通常被称为条件语句或谓词。谓词对每一行数据进行逻辑比较，结果为 `TRUE`/`FALSE`/`UNKNOWN`。

`waterfall` 表有 16 行。对于每一行，它检查瀑布名称是否包含 *Falls*。如果不包含 *Falls*，则 `name NOT LIKE '%Falls%'` 谓词为 `TRUE`，该行将包含在结果中，就像前面两行一样。

## 多个谓词

也可以使用 `AND` 或 `OR` 等*运算符*组合多个谓词。以下示例显示了名称中没有 *Falls* 且没有所有者的瀑布：

```sql
SELECT id, name
FROM waterfall
WHERE name NOT LIKE '%Falls%'
      AND owner_id IS NULL;

id    name
----- ----------------
   14 Rapid River Fls
```

关于运算符的更多详细信息可以在第 7 章的运算符部分找到。

## 在子查询上过滤

子查询是嵌套在另一个查询中的查询，`WHERE` 子句是常见的放置位置。以下示例检索位于阿尔杰县的公共瀑布：

```sql
SELECT w.name
FROM   waterfall w
WHERE  w.open_to_public = 'y'
       AND w.county_id IN (
           SELECT c.id FROM county c
           WHERE c.name = 'Alger');

name
---------------
Munising Falls
Tannery Falls
Alger Falls
...
```

> **注意**
> 与 `SELECT` 子句或 `FROM` 子句中的子查询不同，`WHERE` 子句中的子查询不需要别名。事实上，如果你包含别名，你会得到一个错误。

### 为什么在 WHERE 子句中使用子查询？

最初的目标是检索位于阿尔杰县的公共瀑布。如果你从头开始编写这个查询，你可能会从以下开始：

```sql
SELECT w.name
FROM   waterfall w
WHERE  w.open_to_public = 'y';
```

此时，你有了所有公共瀑布。最后一步是找出那些特别位于阿尔杰县的瀑布。你知道 `waterfall` 表没有县名列，但 `county` 表有。

你有两个选择将县名引入结果。你可以（1）在 `WHERE` 子句中编写一个子查询，专门提取阿尔杰县的信息，或者（2）连接 `waterfall` 和 `county` 表：

```sql
-- WHERE 子句中的子查询
SELECT w.name
FROM   waterfall w
WHERE  w.open_to_public = 'y'
       AND w.county_id IN (
           SELECT c.id FROM county c
           WHERE c.name = 'Alger');
```

或者：

```sql
-- JOIN 子句
SELECT w.name
FROM   waterfall w INNER JOIN county c
       ON w.county_id = c.id
WHERE  w.open_to_public = 'y'
       AND c.name = 'Alger';

name
---------------
Munising Falls
Tannery Falls
Alger Falls
...
```

这两个查询产生相同的结果。第一种方法的优点是子查询通常比连接更容易理解。第二种方法的优点是连接通常比子查询执行得更快。

### 过滤数据的其他方法

`WHERE` 子句不是 `SELECT` 语句中过滤数据行的唯一位置。

*   `FROM` 子句：当连接表时，`ON` 子句指定它们应如何链接。这是你可以包含条件以限制查询返回的数据行的地方。更多详细信息，请参见第 9 章中的连接表。

*   `HAVING` 子句：如果 `SELECT` 语句中有聚合，`HAVING` 子句是你指定如何过滤聚合的地方。更多详细信息，请参见“HAVING 子句”。

*   `LIMIT` 子句：要显示特定数量的行，你可以使用 `LIMIT` 子句。在 *Oracle* 中，这是通过 `WHERE ROWNUM` 完成的，在 *SQL Server* 中，这是通过 `SELECT TOP` 完成的。更多详细信息，请参见本章中的“LIMIT 子句”。

# GROUP BY 子句

`GROUP BY` 子句的目的是将行收集到组中，并以某种方式汇总组内的行，最终每个组只返回一行。这有时被称为将行“切片”成组，并将每个组中的行“汇总”。



以下查询统计每个旅游路线上瀑布的数量：

```sql
SELECT   t.name AS tour_name,
         COUNT(*) AS num_waterfalls
FROM     waterfall w INNER JOIN tour t
         ON w.id = t.stop
GROUP BY t.name;
```

```
tour_name  num_waterfalls
---------- ---------------
M-28                     6
Munising                 6
US-2                     4
```

这里有两个部分需要关注：

*   行的收集，这在 `GROUP BY` 子句中指定

*   组内行的汇总，这在 `SELECT` 子句中指定

### 步骤 1：行的收集

在 `GROUP BY` 子句中：

```sql
GROUP BY t.name
```

我们声明希望查看所有数据行，并将 M-28 路线的瀑布放入一个组，将 Munising 路线的瀑布放入另一个组，依此类推。在后台，数据是这样分组的：

```
tour_name  waterfall_name
---------- ----------------
M-28       Munising Falls
M-28       Alger Falls
M-28       Scott Falls
M-28       Canyon Falls
M-28       Agate Falls
M-28       Bond Falls

Munising   Munising Falls
Munising   Tannery Falls
Munising   Alger Falls
Munising   Wagner Falls
Munising   Horseshoe Falls
Munising   Miners Falls

US-2       Bond Falls
US-2       Fumee Falls
US-2       Kakabika Falls
US-2       Rapid River Fls
```

### 步骤 2：行的汇总

在 `SELECT` 子句中，

```sql
SELECT t.name AS tour_name,
       COUNT(*) AS num_waterfalls
```

我们声明对于每个组，或每条路线，我们想要计算该组中的数据行数。因为每一行代表一个瀑布，这将得出每条路线上瀑布的总数。

这里的 `COUNT()` 函数更正式的名称是聚合函数，或者说是将许多行数据汇总为单个值的函数。更多聚合函数可以在第 7 章的"聚合函数"中找到。

###### 警告

在此示例中，`COUNT(*)` 返回每条路线上瀑布的数量。然而，这仅仅是因为 `waterfall` 和 `tour` 表中的每一行数据都代表一个单独的瀑布。

如果一个瀑布被列在多行中，`COUNT(*)` 的结果将比预期的值更大。在这种情况下，你可能需要使用 `COUNT(DISTINCT waterfall_name)` 来查找唯一的瀑布。更多细节可以在 `COUNT 和 DISTINCT` 中找到。

关键要点是，手动检查聚合函数的结果以确保它按照你预期的方式汇总数据非常重要。

现在，既然已经使用 `GROUP BY` 子句创建了分组，聚合函数将对每个组应用一次：

```
tour_name  COUNT(*)
---------- ---------
M-28               6
M-28
M-28
M-28
M-28
M-28

Munising           6
Munising
Munising
Munising
Munising
Munising

US-2               4
US-2
US-2
US-2
```

任何未应用聚合函数的列（在此例中是 `tour_name` 列）现在被折叠为一个值：

```
tour_name  COUNT(*)
---------- ---------
M-28               6
Munising           6
US-2               4
```

###### 注意

将许多详细行折叠为一个聚合行意味着，当使用 `GROUP BY` 子句时，`SELECT` 子句应*仅*包含：

*   `GROUP BY` 子句中列出的所有列：`t.name`

*   聚合：`COUNT(*)`

```sql
SELECT t.name AS tour_name,
       COUNT(*) AS num_waterfalls
...
GROUP BY t.name;
```

不这样做可能会导致错误消息或返回不准确的值。

对于更复杂的分组情况，包括 `ROLLUP`、`CUBE` 和 `GROUPING SETS`，请转到第 8 章的"分组与汇总"。

# HAVING 子句

`HAVING` 子句对从 `GROUP BY` 查询返回的行施加限制。换句话说，它允许你在应用 `GROUP BY` 之后对结果进行过滤。

###### 注意

`HAVING` 子句总是紧跟在 `GROUP BY` 子句之后。没有 `GROUP BY` 子句，就不能有 `HAVING` 子句。

这是一个使用 `GROUP BY` 子句列出每条路线上瀑布数量的查询：

```sql
SELECT   t.name AS tour_name,
         COUNT(*) AS num_waterfalls
FROM     waterfall w INNER JOIN tour t
         ON w.id = t.stop
GROUP BY t.name;
```

```
tour_name  num_waterfalls
---------- ---------------
M-28                     6
Munising                 6
US-2                     4
```

假设我们只想列出恰好有六个站点的路线。为此，你需要在 `GROUP BY` 子句之后添加一个 `HAVING` 子句：

```sql
SELECT   t.name AS tour_name,
         COUNT(*) AS num_waterfalls
FROM     waterfall w INNER JOIN tour t
         ON w.id = t.stop
GROUP BY t.name
HAVING   COUNT(*) = 6;
```

```
tour_name  num_waterfalls
---------- ---------------
M-28                     6
Munising                 6
```

你会注意到 `HAVING` 子句引用的是聚合 `COUNT(*)`，

```sql
SELECT COUNT(*) AS num_waterfalls
...
HAVING COUNT(*) = 6;
```

而不是别名，

```sql
# 代码将无法运行
SELECT COUNT(*) AS num_waterfalls
...
HAVING num_waterfalls = 6;
```

这样做的原因是由于子句的执行顺序。`SELECT` 子句写在 `HAVING` 子句之前。然而，`SELECT` 子句实际上是在 `HAVING` 子句*之后*执行的。

这意味着在执行 `HAVING` 子句时，`SELECT` 子句中的别名 `num_waterfalls` 还不存在。`HAVING` 子句必须引用原始的聚合 `COUNT(*)`。

###### 注意

*MySQL* 和 *SQLite* 是例外，它们允许在 `HAVING` 子句中使用别名（`num_waterfalls`）。

# ORDER BY 子句

`ORDER BY` 子句用于指定你希望如何对查询结果进行排序。

以下查询返回所有者和瀑布的列表，没有任何排序：

```sql
SELECT COALESCE(o.name, 'Unknown') AS owner,
       w.name AS waterfall_name
FROM   waterfall w
       LEFT JOIN owner o ON w.owner_id = o.id;
```

```
owner            waterfall_name
---------------- ---------------
Pictured Rocks   Munising Falls
Michigan Nature  Tannery Falls
AF LLC           Alger Falls
MI DNR           Wagner Falls
Unknown          Horseshoe Falls
...
```

以下查询返回相同的列表，但首先按所有者字母顺序排序，然后按瀑布名称排序：

```sql
SELECT   COALESCE(o.name, 'Unknown') AS owner,
         w.name AS waterfall_name
FROM     waterfall w
         LEFT JOIN owner o ON w.owner_id = o.id
ORDER BY owner, waterfall_name;
```

```
owner            waterfall_name
---------------- ---------------
AF LLC           Alger Falls
MI DNR           Wagner Falls
Michigan Nature  Tannery Falls
Michigan Nature  Twin Falls #1
Michigan Nature  Twin Falls #2
...
```

默认排序是升序，意味着文本从 A 到 Z，数字从最低到最高。你可以使用关键字 `ASCENDING` 和 `DESCENDING`（可以缩写为 `ASC` 和 `DESC`）来控制每列的排序。

以下是先前排序的修改版本，但这次，它按所有者名称的逆序排序：

```sql
SELECT COALESCE(o.name, 'Unknown') AS owner,
       w.name AS waterfall_name
...
ORDER BY owner DESC, waterfall_name ASC;
```

```
owner            waterfall_name
---------------- ---------------
Unknown          Agate Falls
Unknown          Bond Falls
Unknown          Canyon Falls
...
```

你可以按不在 `SELECT` 列表中的列和表达式进行排序：



# LIMIT 子句

快速查看表时，最佳实践是返回有限数量的行，而不是整个表。

`MySQL`、`PostgreSQL` 和 `SQLite` 支持 `LIMIT` 子句。`Oracle` 和 `SQL Server` 使用不同的语法实现相同功能：

```sql
 -- MySQL, PostgreSQL, and SQLite
SELECT *
FROM owner
LIMIT 3;

-- Oracle
SELECT *
FROM owner
WHERE ROWNUM <= 3;

-- SQL Server
SELECT TOP 3 *
FROM owner;

id  name             phone         type
--- ---------------- ------------- --------
  1 Pictured Rocks   906.387.2607  public
  2 Michigan Nature  517.655.5655  private
  3 AF LLC                         private
```

另一种限制返回行数的方法是在 `WHERE` 子句中对列进行过滤。如果该列已建立索引，过滤操作将执行得更快。

# 第 5 章 创建、更新和删除

本书大部分内容涵盖了如何使用 SQL 查询从数据库读取数据。读取是创建、读取、更新和删除（CRUD）这四种基本数据库操作之一。

本章重点介绍数据库、表、索引和视图的其余三种操作。此外，事务管理部分介绍了如何将多个命令作为一个单元执行。

# 数据库

*数据库*是以有组织的方式存储数据的地方。

在数据库中，你可以创建*数据库对象*，即存储或引用数据的事物。常见的数据库对象包括表、约束、索引和视图。

*数据模型*或*模式*描述了数据库对象在数据库中的组织方式。

图 5-1 展示了一个包含多个表的数据库。关于表如何定义（即 `Sales` 表包含五列）以及它们如何相互连接（即 `Sales` 表中的 `customer_id` 列与 `Customer` 表中的 `customer_id` 列匹配）的具体细节，都是数据库*模式*的一部分。

![spg4 0501](img/spg4_0501.png)

###### 图 5-1. 一个包含星型模式的数据库

图 5-1 中的表以*星型模式*排列，这是数据库中组织表的一种基本方式。星型模式包括一个位于中心的*事实表*，周围环绕着*维度表*（也称为*查找表*）。事实表记录所做的交易（本例中为销售）以及附加信息的 ID，这些信息在维度表中被详细列出。

## 数据模型与模式

设计数据库时，你首先会提出一个*数据模型*，即你希望数据库在高层次上如何组织。它可能看起来像图 5-1，包括表名、它们如何相互连接等。

当你准备采取行动时，你会创建一个*模式*，即数据模型在数据库中的实现。在你使用的软件中，你需要指定表、约束、主键和外键等。

###### 注意

模式的定义在某些关系数据库管理系统中有所不同。

在 `MySQL` 中，模式与数据库是同一回事，这两个术语可以互换使用。

在 `Oracle` 中，模式由特定用户拥有的数据库对象组成，因此*模式*和*用户*这两个术语可以互换使用。

## 显示现有数据库的名称

所有数据库对象都驻留在数据库中，因此一个好的第一步是查看当前存在哪些数据库。表 5-1 显示了在每个关系数据库管理系统中显示所有现有数据库名称的代码。

表 5-1. 显示现有数据库名称的代码

| 关系数据库管理系统 | 代码 |
| --- | --- |
| MySQL | `SHOW databases;` |
| Oracle | `SELECT * FROM global_name;` |
| PostgreSQL | `\l` |
| SQL Server | `SELECT name FROM master.sys.databases;` |
| SQLite | `.database`（或在文件浏览器中查找 *.db* 文件） |

###### 注意

`SQLite`：对于大多数关系数据库管理系统软件，数据库位于关系数据库管理系统内部。然而，对于 SQLite，数据库存储在 SQLite 外部，作为 *.db* 文件。要使用数据库，你需要在启动 SQLite 时指定 *.db* 文件名：

```bash
> sqlite3 existing_db.db
```

## 显示当前数据库的名称

在编写任何查询之前，你可能希望确认当前所在的数据库。表 5-2 显示了在每个关系数据库管理系统中显示当前数据库名称的代码。

表 5-2. 显示当前数据库名称的代码

| 关系数据库管理系统 | 代码 |
| --- | --- |
| MySQL | `SELECT database();` |
| Oracle | `SELECT * FROM global_name;` |
| PostgreSQL | `SELECT current_database();` |
| SQL Server | `SELECT db_name();` |
| SQLite | `.database` |

###### 注意

你可能已经注意到，`Oracle` 和 `SQLite` 的当前数据库代码与现有数据库代码相同。

`Oracle` 的一个实例一次只能连接到一个数据库，通常你不会切换数据库。

使用 `SQLite` 时，你一次只能打开并操作一个数据库文件。

## 切换到另一个数据库

你可能希望使用另一个数据库中的数据或切换到新创建的数据库。表 5-3 显示了在每个关系数据库管理系统中切换到另一个数据库的代码。

表 5-3. 切换到另一个数据库的代码

| 关系数据库管理系统 | 代码 |
| --- | --- |
| MySQL, SQL Server | `USE another_db;` |
| Oracle | 你通常不会切换数据库（参见前面的注释），但要切换用户，你需要输入：`connect another_user` |
| PostgreSQL | `\c another_db` |
| SQLite | `.open another_db` |

## 创建数据库

如果你有 CREATE 权限，你可以创建一个新数据库。如果没有，你可能只能在现有数据库中工作。表 5-4 显示了在每个关系数据库管理系统中创建数据库的代码。

表 5-4. 创建数据库的代码

| 关系数据库管理系统 | 代码 |
| --- | --- |
| MySQL, Oracle, PostgreSQL, SQL Server | `CREATE DATABASE my_new_db;` |
| SQLite | `> sqlite3 my_new_db.db` |

###### 注意

`Oracle`：在 Oracle 中，`CREATE DATABASE` 语句周围有一些额外的步骤（涉及实例、环境变量等），可以在 Oracle [文档](https://oreil.ly/lXKOF)中找到。

`SQLite`：`>` 符号不是你实际输入的字符。它只是表示这是命令行代码，而不是 SQL 代码。

## 删除数据库

如果你有 DELETE 权限，你可以删除一个数据库。表 5-5 显示了在每个关系数据库管理系统中删除数据库的代码。

###### 警告



如果你删除一个数据库，你将丢失该数据库中的所有数据。*此操作无法撤销*，除非事先创建了备份。我建议除非你 100%确定不再需要该数据库，否则不要运行此命令。

表 5-5. 删除数据库的代码

| 关系数据库管理系统 | 代码 |
| --- | --- |
| MySQL, Oracle, PostgreSQL, SQL Server | `DROP DATABASE my_new_db;` |
| SQLite | 在文件浏览器中删除 `*.db` 文件 |

###### 注意

*Oracle*：在 Oracle 中，围绕 `DROP DATABASE` 语句有一些额外的步骤（涉及挂载等），可以在 Oracle [文档](https://oreil.ly/v0Tjd)中找到。

在某些关系数据库管理系统中，你无法删除当前正在使用的数据库。你必须先切换到另一个数据库，例如默认数据库，然后才能删除目标数据库：

*   在 *PostgreSQL* 中，默认数据库是 `postgres`：

```
\c postgres
DROP DATABASE my_new_db;
```

*   在 *SQL Server* 中，默认数据库是 `master`：

```
USE master;
go
DROP DATABASE my_new_db;
go
```

# 创建表

表由行和列组成，存储数据库中的所有数据。在 SQL 中，表有一些额外的要求：

*   表的每一行应该是唯一的。
*   列中的所有数据必须是相同的数据类型（整数、文本等）。

###### 注意

在 *SQLite* 中，列中的数据*不必*全部是相同的数据类型。SQLite 更灵活，每个值都有一个关联的数据类型，而不是整个列。

为了与其他关系数据库管理系统兼容，SQLite 确实支持为列指定数据类型。这些*类型亲和性*是列的推荐数据类型，但不是必需的。

## 创建一个简单的表

在 SQL 中创建表需要两个步骤。你必须先定义表的结构，然后才能向其中加载数据：

1.  创建一个表。

    以下代码创建一个名为 `my_simple_table` 的空表，包含三列：`id`、`country` 和 `name`。第一列（`id`）中的所有值必须是整数，另外两列（`country`、`name`）最多可包含 2 个和 15 个字符：

    ```
    CREATE TABLE my_simple_table (
      id INTEGER,
      country VARCHAR(2),
      name VARCHAR(15)
    );
    ```

    除了 `INTEGER` 和 `VARCHAR` 之外的更多数据类型列在 第 6 章。

2.  插入行。

    1.  插入单行数据。

        以下代码向 `id`、`country` 和 `name` 列插入一行数据：

        ```
        INSERT INTO my_simple_table (id, country, name)
        VALUES (1, 'US', 'Sam');
        ```

    2.  插入多行数据。

        表 5-6 展示了如何在每个关系数据库管理系统中向表中插入多行数据，而不是一次插入一行。

表 5-6. 插入多行数据的代码

| 关系数据库管理系统 | 代码 |
| --- | --- |
| MySQL, PostgreSQL, SQL Server, SQLite | `INSERT INTO my_simple_table (id, country, name) VALUES (2, 'US', 'Selena'), (3, 'CA', 'Shawn'), (4, 'US', 'Sutton');` |
| Oracle | `INSERT ALL INTO my_simple_table (id, country, name) VALUES (2, 'US', 'Selena') INTO my_simple_table (id, country, name) VALUES (3, 'CA', 'Shawn') INTO my_simple_table (id, country, name) VALUES (4, 'US', 'Sutton') SELECT * FROM dual;` |

插入数据后，表将如下所示：

```
SELECT * FROM my_simple_table;

id  country  name
--- -------- -------
  1 US       Sam
  2 US       Selena
  3 CA       Shawn
  4 US       Sutton
```

插入数据行时，值的顺序必须与列名的顺序完全匹配。

任何在列列表中省略的列中的值将采用其默认值 `NULL`，除非指定了另一个默认值。

###### 注意

你需要 `CREATE` 权限才能创建表。如果在运行前面的代码时出错，说明你没有执行权限，需要联系你的数据库管理员。

# 显示现有表的名称

在创建表之前，你可能想查看表名是否已存在。表 5-7 展示了在每个关系数据库管理系统中显示数据库中现有表名称的代码。

表 5-7. 显示现有表名称的代码

| 关系数据库管理系统 | 代码 |
| --- | --- |
| MySQL | `SHOW tables;` |
| Oracle | `-- 所有表，包括系统表 SELECT table_name FROM all_tables;` |
| | `-- 所有用户创建的表 SELECT table_name FROM user_tables;` |
| PostgreSQL | `\dt` |
| SQL Server | `SELECT table_name FROM information_schema.tables;` |
| SQLite | `.tables` |

## 创建尚不存在的表

在 *MySQL*、*PostgreSQL* 和 *SQLite* 中，你可以在创建表时使用 `IF NOT EXISTS` 关键字来检查表是否已存在：

```
CREATE TABLE IF NOT EXISTS my_simple_table (
   id INTEGER,
   country VARCHAR(2),
   name VARCHAR(15)
);
```

如果表名不存在，将创建一个新表。如果表名已存在，没有 `IF NOT EXISTS`，你会收到错误消息。有了 `IF NOT EXISTS`，则不会创建新表，从而避免错误消息。

如果你想替换一个现有的表，有两种方法：

*   你可以使用 `DROP TABLE` 完全删除现有表，然后创建一个新表。
*   你可以*截断*现有表，这意味着保留表的模式（即结构），但清除其中的数据。这可以通过使用 `DELETE FROM` 从表中删除数据来实现。

## 创建带有约束的表

*约束*是规定可以向表中插入何种数据的规则。以下代码创建了两个表和多个约束（加粗显示）：

```
CREATE TABLE another_table (
   country VARCHAR(2) NOT NULL,
   name VARCHAR(15) NOT NULL,
   description VARCHAR(50),
   CONSTRAINT pk_another_table
      PRIMARY KEY (country, name)
);

CREATE TABLE my_table (
   id INTEGER NOT NULL,
   country VARCHAR(2) DEFAULT 'CA'
      CONSTRAINT chk_country
      CHECK (country IN ('CA','US')),
   name VARCHAR(15),
   cap_name VARCHAR(15),
   CONSTRAINT pk
      PRIMARY KEY (id),
   CONSTRAINT fk1
      FOREIGN KEY (country, name)
      REFERENCES another_table (country, name),
   CONSTRAINT unq_country_name
      UNIQUE (country, name),
   CONSTRAINT chk_upper_name
      CHECK (cap_name = UPPER(name))
);
```

`CONSTRAINT` 关键字为约束命名以供将来参考，是可选的。你应该避免对列和约束使用相同的名称。

快速访问约束部分：`NOT NULL`、`DEFAULT`、`CHECK`、`UNIQUE`、`PRIMARY KEY`、`FOREIGN KEY`。

### 约束：使用 NOT NULL 禁止列中的 NULL 值

在 SQL 表中，没有值的单元格用术语 `NULL` 表示。对于每一列，你可以指定是否允许 `NULL` 值：

```
CREATE TABLE my_table (
   id INTEGER NOT NULL,
   country VARCHAR(2) NULL,
   name VARCHAR(15)
);
```

`id` 列上的 `NOT NULL` 约束意味着该列不允许 `NULL` 值。换句话说，不能向该列插入缺失值，否则你会收到错误消息。

`country` 列上的 `NULL` 约束意味着该列允许 `NULL` 值。如果你在向表中插入数据时省略了 `country` 列，那么将不会插入任何值，该单元格将被替换为 `NULL` 值。



通过不指定 `NULL` 或 `NOT NULL`，`name` 列默认为 `NULL`，这意味着它将允许 `NULL` 值。

## 约束：在列中使用 DEFAULT 设置默认值

向表中插入数据时，缺失的值会被替换为 `NULL`。要将缺失的值替换为其他值，可以使用 `DEFAULT` 约束。以下代码将任何缺失的 `country` 值替换为 `CA`：

```sql
CREATE TABLE my_table (
   id INTEGER,
   country VARCHAR(2) DEFAULT 'CA',
   name VARCHAR(15)
);
```

## 约束：在列中使用 CHECK 限制值

你可以使用 `CHECK` 约束来限制列中允许的值。以下代码仅允许 `country` 列中的值为 `CA` 和 `US`。

你可以将 `CHECK` 关键字紧跟在列名和数据类型之后：

```sql
CREATE TABLE my_table (
   id INTEGER,
   country VARCHAR(2) CHECK
      (country IN ('CA', 'US')),
   name VARCHAR(15)
);
```

或者，你可以将 `CHECK` 关键字放在所有列名和数据类型之后：

```sql
CREATE TABLE my_table (
   id INTEGER,
   country VARCHAR(2),
   name VARCHAR(15),
   CHECK (country IN ('CA','US'))
);
```

你也可以包含检查多个列的逻辑：

```sql
CREATE TABLE my_table (
   id INTEGER,
   country VARCHAR(2),
   name VARCHAR(15),
   CONSTRAINT chk_id_country
   CHECK (id > 100 AND country IN ('CA','US'))
);
```

## 约束：在列中使用 UNIQUE 要求唯一值

你可以使用 `UNIQUE` 约束来要求列中的值是唯一的。

你可以将 `UNIQUE` 关键字紧跟在列名和数据类型之后：

```sql
CREATE TABLE my_table (
   id INTEGER UNIQUE,
   country VARCHAR(2),
   name VARCHAR(15)
);
```

或者，你可以将 `UNIQUE` 关键字放在所有列名和数据类型之后：

```sql
CREATE TABLE my_table (
   id INTEGER,
   country VARCHAR(2),
   name VARCHAR(15),
   UNIQUE (id)
);
```

你也可以包含强制多个列组合唯一的逻辑。以下代码要求 `country`/`name` 组合是唯一的，这意味着一行可以包含 `CA`/`Emma`，另一行可以包含 `US`/`Emma`：

```sql
CREATE TABLE my_table (
   id INTEGER,
   country VARCHAR(2),
   name VARCHAR(15),
   CONSTRAINT unq_country_name
   UNIQUE (country, name)
);
```

## 创建具有主键和外键的表

主键和外键是特殊类型的约束，用于唯一标识数据行。

### 指定主键

*主键*唯一标识表中的每一行数据。主键可以由表中的一个或多个列组成。每个表都应该有一个主键。

你可以将 `PRIMARY KEY` 关键字紧跟在列名和数据类型之后：

```sql
CREATE TABLE my_table (
   id INTEGER PRIMARY KEY,
   country VARCHAR(2),
   name VARCHAR(15)
);
```

或者，你可以将 `PRIMARY KEY` 关键字放在所有列名和数据类型之后：

```sql
CREATE TABLE my_table (
   id INTEGER,
   country VARCHAR(2),
   name VARCHAR(15),
   PRIMARY KEY (id)
);
```

要指定由多个列组成的主键（也称为*复合键*）：

```sql
CREATE TABLE my_table (
   id INTEGER NOT NULL,
   country VARCHAR(2),
   name VARCHAR(15) NOT NULL,
   CONSTRAINT pk_id_name
   PRIMARY KEY (id, name)
);
```

通过创建 `PRIMARY KEY`，你对列施加的约束是它们不能包含 `NULL` 值（`NOT NULL`）并且值必须是唯一的（`UNIQUE`）。

### 指定外键

表中的*外键*引用另一个表中的主键。两个表可以通过公共列链接在一起。一个表可以有零个或多个外键。

图 5-2 展示了两个表的数据模型：`customers` 表，其主键为 `id`；以及 `orders` 表，其主键为 `o_id`。从 `customers` 的角度来看，其 `order_id` 列与 `o_id` 列的值匹配，使得 `order_id` 成为一个外键，因为它引用了另一个表中的主键。

![spg4 0502](img/spg4_0502.png)

###### 图 5-2. 具有主键和外键的两个表

要指定外键，请使用以下步骤：

1.  找到你计划引用的表并确定其主键。

    在本例中，我们将引用 `orders`，具体是 `o_id` 列：

    ```sql
     CREATE TABLE orders (
       o_id INTEGER PRIMARY KEY,
       o_location VARCHAR(20),
       o_price DECIMAL(6,2)
    );
    ```

2.  创建一个带有外键的表，该外键引用另一个表中的主键。

    在本例中，我们创建 `customers` 表，其中 `order_id` 列引用 `orders` 表中的 `o_id` 主键：

    ```sql
     CREATE TABLE customers (
       id INTEGER PRIMARY KEY,
       order_id INTEGER,
       name VARCHAR(15),
       location VARCHAR(20),
       FOREIGN KEY (order_id)
       REFERENCES orders (o_id)
    );
    ```

要指定由多个列组成的外键，主键也必须由多个列组成：

```sql
CREATE TABLE orders (
   o_id INTEGER,
   o_location VARCHAR(20),
   o_price DECIMAL(6,2),
   PRIMARY KEY (o_id, o_location)
);
```

```sql
CREATE TABLE customers (
   id INTEGER PRIMARY KEY,
   order_id INTEGER,
   name VARCHAR(15),
   location VARCHAR(20),
   CONSTRAINT fk_id_name
   FOREIGN KEY (order_id, location)
   REFERENCES orders (o_id, o_location)
);
```

###### 注意

外键（`order_id`）和它引用的主键（`o_id`）必须具有相同的数据类型。

## 创建具有自动生成字段的表

如果你计划加载一个没有唯一 ID 列的数据集，你可能希望创建一个能自动生成唯一 ID 的列。表 5-8 中的代码在每种关系数据库管理系统（RDBMS）中都会在 `u_id` 列自动生成顺序数字（1, 2, 3 等）。

表 5-8. 自动生成唯一 ID 的代码

| RDBMS | 代码 |
| --- | --- |
| MySQL |  ```sql CREATE TABLE my_table (    u_id INTEGER PRIMARY KEY AUTO_INCREMENT,    country VARCHAR(2),    name VARCHAR(15) ); ``` |
| Oracle |  ```sql CREATE TABLE my_table (   u_id INTEGER GENERATED BY DEFAULT                ON NULL AS IDENTITY,   country VARCHAR2(2),   name VARCHAR2(15) ); ``` |
| PostgreSQL |  ```sql CREATE TABLE my_table (    u_id SERIAL,    country VARCHAR(2),    name VARCHAR(15) ); ``` |
| SQL Server |  ```sql -- u_id 从 1 开始，每次递增 1 CREATE TABLE my_table (    u_id INTEGER IDENTITY(1,1),    country VARCHAR(2),    name VARCHAR(15) ); ``` |
| SQLite |  ```sql CREATE TABLE my_table (    u_id INTEGER PRIMARY KEY AUTOINCREMENT,    country VARCHAR(2),    name VARCHAR(15) ); ``` |

###### 注意

在 *Oracle* 中，通常使用 `VARCHAR2` 而不是 `VARCHAR`。它们在功能上是相同的，但 `VARCHAR` 将来可能会被修改，因此使用 `VARCHAR2` 更安全。

*SQLite* 建议除非绝对必要，否则不要使用 `AUTOINCREMENT`，因为它会使用额外的计算资源。即使不使用，代码仍然可以无错误地运行。

## 将查询结果插入表中

你可能希望从现有表加载数据到新表中，而不是手动输入要插入新表的值。

这是一个表：

```sql
SELECT * FROM my_simple_table;

id  country  name
--- -------- -------
  1 US       Sam
  2 US       Selena
  3 CA       Shawn
  4 US       Sutton
```

创建一个包含两列的新表：

```sql
CREATE TABLE new_table_two_columns (
             id INTEGER,
             name VARCHAR(15)
);
```

将查询结果插入新表：

```sql
INSERT INTO new_table_two_columns
            (id, name)
SELECT id, name
FROM   my_simple_table
WHERE  id < 3;
```

新表将如下所示：



# 修改表

本节介绍如何更改表名、列、约束以及表中的数据。

> **注意**
> 修改表需要 `ALTER` 权限。如果在运行本节中的代码时收到错误，说明您没有相应权限，需要联系数据库管理员。

## 重命名表或列

创建表后，您仍然可以重命名表及其列。

> **警告**
> 修改表将永久改变表结构。*此操作无法撤销*，除非已创建备份。执行语句前请仔细检查。

### 重命名表

表 5-10 中的代码展示了如何在各关系数据库管理系统中重命名表。

**表 5-10. 重命名表的代码**

| 关系数据库管理系统 | 代码 |
| --- | --- |
| MySQL, Oracle, PostgreSQL, SQLite | `ALTER TABLE old_table_name RENAME TO new_table_name;` |
| SQL Server | `EXEC sp_rename 'old_table_name', 'new_table_name';` |

### 重命名列

表 5-11 中的代码展示了如何在各关系数据库管理系统中重命名列。

**表 5-11. 重命名列的代码**

| 关系数据库管理系统 | 代码 |
| --- | --- |
| MySQL, Oracle, PostgreSQL, SQLite | `ALTER TABLE my_table RENAME COLUMN old_column_name TO new_column_name;` |
| SQL Server | `EXEC sp_rename 'my_table.old_column_name', 'new_column_name', 'COLUMN';` |

## 显示、添加和删除列

创建表后，您可以查看、添加和删除表中的列。

### 显示表的列

表 5-12 中的代码展示了如何在各关系数据库管理系统中显示表的列。

**表 5-12. 显示表列的代码**

| 关系数据库管理系统 | 代码 |
| --- | --- |
| MySQL, Oracle | `DESCRIBE my_table;` |
| PostgreSQL | `\d my_table` |
| SQL Server | `SELECT column_name FROM information_schema.columns WHERE table_name = 'my_table';` |
| SQLite | `pragma table_info(my_table);` |

### 向表中添加列

表 5-13 中的代码展示了如何在各关系数据库管理系统中向表添加列。

**表 5-13. 向表中添加列的代码**

| 关系数据库管理系统 | 代码 |
| --- | --- |
| MySQL, PostgreSQL | `ALTER TABLE my_table ADD new_num_column INTEGER, ADD new_text_column VARCHAR(30);` |
| Oracle | `ALTER TABLE my_table ADD ( new_num_column INTEGER, new_text_column VARCHAR(30));` |
| SQL Server | `ALTER TABLE my_table ADD new_num_column INTEGER, new_text_column VARCHAR(30);` |
| SQLite | `ALTER TABLE my_table ADD new_num_column INTEGER; ALTER TABLE my_table ADD new_text_column VARCHAR(30);` |

### 从表中删除列

表 5-14 中的代码展示了如何在各关系数据库管理系统中从表中删除列。

> **注意**
> 如果列有任何约束，必须先删除约束，然后才能删除该列。

**表 5-14. 从表中删除列的代码**

| 关系数据库管理系统 | 代码 |
| --- | --- |
| MySQL, PostgreSQL | `ALTER TABLE my_table DROP COLUMN new_num_column, DROP COLUMN new_text_column;` |
| Oracle | `ALTER TABLE my_table DROP COLUMN new_num_column;` `ALTER TABLE my_table DROP COLUMN new_text_column;` |
| SQL Server | `ALTER TABLE my_table DROP COLUMN new_num_column, new_text_column;` |
| SQLite | 请参阅 SQLite 的手动修改步骤 |

## 显示、添加和删除行

您还可以从现有表中插入值，并在此过程中添加或修改其他值。

创建一个包含四列的新表：

```sql
CREATE TABLE new_table_four_columns (
             id INTEGER,
             name VARCHAR(15),
             new_num_column INTEGER,
             new_text_column VARCHAR(30)
);
```

将查询结果插入新表，并为新列填充值：

```sql
INSERT INTO new_table_four_columns
       (id, name, new_num_column, new_text_column)
SELECT id, name, 2017, 'stargazing'
FROM   my_simple_table
WHERE  id = 2;
```

将查询结果插入新表，并更改行中的值（本例中为 `id`）：

```sql
INSERT INTO new_table_four_columns
       (id, name, new_num_column, new_text_column)
SELECT 3, name, 2017, 'wolves'
FROM   my_simple_table
WHERE  id = 2;
```

新表将如下所示：

```sql
SELECT * FROM new_table_four_columns;

id  name    new_num_column  new_text_column
--- ------- --------------- ----------------
  2 Selena  2017            stargazing
  3 Selena  2017            wolves
```

## 从文本文件将数据插入表中

您可能希望将数据从*文本文件*（以纯文本存储且无特殊格式的数据）加载到表中。一种常见的文本文件类型是 *.csv* 文件（逗号分隔值）。文本文件可以在关系数据库管理系统之外的应用程序中打开，包括 Excel、记事本、TextEdit 等。

以下代码展示了如何将 `my_data.csv` 文件加载到表中。

`my_data.csv` 文件的内容：

```
unique_id,canada_us,artist_name
5,"CA","Celine"
6,"CA","Michael"
7,"US","Stefani"
8,,"Olivia"
...
```

创建一个表：

```sql
CREATE TABLE new_table (
   id INTEGER,
   country VARCHAR(2),
   name VARCHAR(15)
);
```

表 5-9 中的代码展示了如何在各关系数据库管理系统中将 `my_data.csv` 文件加载到 `new_table` 表中。加载数据时，您可以指定有关数据的附加详细信息，例如：

*   数据以逗号（`,`）分隔

*   文本值用双引号（`""`）括起来

*   每个新行位于新行（`\n`）

*   应忽略文本文件的第一行（包含标题）

**表 5-9. 从 .csv 文件插入数据的代码**

| 关系数据库管理系统 | 代码 |
| --- | --- |
| MySQL | `LOAD DATA LOCAL INFILE '<file_path>/my_data.csv' INTO TABLE new_table FIELDS TERMINATED BY ',' ENCLOSED BY '"' LINES TERMINATED BY '\n' IGNORE 1 ROWS;` |
| Oracle | 虽然可以使用 `sqlldr` 在命令行完成此操作，但更好的方法是通过图形用户界面（如 SQL*Loader 或 SQL Developer）加载数据。 |
| PostgreSQL | `\copy new_table FROM '<file_path>/my_data.csv' DELIMITER ',' CSV HEADER` |
| SQL Server | `BULK INSERT new_table FROM '<file_path>/my_data.csv' WITH ( FORMAT = 'CSV', FIELDTERMINATOR = ',', FIELDQUOTE = '"', ROWTERMINATOR = '\n', FIRSTROW = 2, TABLOCK );` |
| SQLite | `.mode csv .import <file_path>/my_data.csv new_table --skip 1` |

插入数据后，表将如下所示：

```sql
SELECT * FROM new_table;

id  country  name
--- -------- --------
  5 CA       Celine
  6 CA       Michael
  7 US       Stefani
  8 NULL     Olivia
...
```

> **注意**
> 如果 *MySQL* 给出错误提示“加载本地数据已禁用”，您可以通过更新全局变量 `local_infile`、退出并重启 MySQL 来启用它：

```sql
SET GLOBAL local_infile=1;
quit
```

### 缺失数据和 NULL 值

每个关系数据库管理系统对 *.csv* 文件中缺失数据的解释方式不同。当 *.csv* 文件中的以下行：

```
8,,"Olivia"
```

被插入到 SQL 表中时，`8` 和 `Olivia` 之间的缺失值将被替换为：

*   *PostgreSQL* 和 *SQL Server* 中的 `NULL` 值

*   *MySQL* 和 *SQLite* 中的空字符串（`''`）

在 *MySQL* 和 *SQLite* 中，您可以在 *.csv* 文件中使用 `\N` 来表示 SQL 表中的 `NULL` 值。当 *.csv* 文件中的以下行，

```
8,\N,"Olivia"
```

被插入到 *MySQL* 表中时，`\N` 将被替换为表中的 `NULL` 值。

当它被插入到 *SQLite* 表中时，`\N` 将被硬编码到表中。然后您可以运行代码，

```sql
UPDATE new_table
SET country = NULL
WHERE country = '\N';
```

以将表中的 `\N` 占位符替换为 `NULL` 值。



创建表后，你可以查看、添加和删除表中的行。

## 显示表中的行

要显示表中的行，只需编写一个 `SELECT` 语句：

```sql
SELECT * FROM my_table;
```

## 向表中添加行

使用 `INSERT INTO` 向表中添加数据行：

```sql
INSERT INTO my_table
   (id, country, name)
VALUES (9, 'US', 'Charlie');
```

## 从表中删除行

使用 `DELETE FROM` 从表中删除数据行：

```sql
DELETE FROM my_table
WHERE id = 9;
```

省略 `WHERE` 子句将删除表中的所有行：

```sql
DELETE FROM my_table;
```

从表中删除行也称为 *截断*，它会删除表中的所有数据，但不改变表定义。因此，虽然表的列名和约束仍然存在，但表现在是空的。

要完全删除一个表，你可以 删除表。

## 显示、添加、修改和删除约束

*约束* 是指定可以向表中插入何种数据的规则。关于各种约束类型的更多信息，可以在本章前面的 创建带约束的表 部分找到。

### 显示表的约束

表 5-15 中的代码展示了如何在每种关系数据库管理系统中显示表的约束。

**表 5-15. 显示表约束的代码**

| 关系数据库管理系统 | 代码 |
| --- | --- |
| MySQL | `SHOW CREATE TABLE my_table;` |
| Oracle | `SELECT * FROM user_cons_columns WHERE table_name = 'MY_TABLE';` |
| PostgreSQL | `\d my_table` |
| SQL Server | `-- 列出约束（默认约束除外） SELECT table_name, constraint_name, constraint_type FROM information_schema.table_constraints WHERE table_name = 'my_table';` |
| `-- 列出所有默认约束 SELECT OBJECT_NAME(parent_object_id), COL_NAME(parent_object_id, parent_column_id), definition FROM sys.default_constraints WHERE OBJECT_NAME(parent_object_id) = 'my_table';` |
| SQLite | `.schema my_table` |

> **注意**
>
> *Oracle* 以全大写形式存储表名和列名，除非你用 双引号 将列名括起来。在 SQL 语句中引用表名或列名时，必须使用全大写形式（`MY_TABLE`）。

### 添加约束

让我们从以下 `CREATE TABLE` 语句开始：

```sql
CREATE TABLE my_table (
   id INTEGER NOT NULL,
   country VARCHAR(2) DEFAULT 'CA',
   name VARCHAR(15),
   lower_name VARCHAR(15)
);
```

表 5-16 中的代码添加了一个约束，确保在每种关系数据库管理系统中，`lower_name` 列是 `name` 列的小写版本。

**表 5-16. 添加约束的代码**

| 关系数据库管理系统 | 代码 |
| --- | --- |
| MySQL, PostgreSQL, SQL Server | `ALTER TABLE my_table ADD CONSTRAINT chk_lower_name CHECK (lower_name = LOWER(name));` |
| Oracle | `ALTER TABLE my_table ADD ( CONSTRAINT chk_lower_name CHECK (lower_name = LOWER(name)));` |
| SQLite | 参考 SQLite 的手动修改步骤 |

### 修改约束

让我们从以下 `CREATE TABLE` 语句开始：

```sql
CREATE TABLE my_table (
   id INTEGER NOT NULL,
   country VARCHAR(2) DEFAULT 'CA',
   name VARCHAR(15),
   lower_name VARCHAR(15)
);
```

表 5-17 中的代码修改了以下约束：

*   将 `country` 列的默认值从 `CA` 改为 `NULL`

*   将 `name` 列从允许 15 个字符改为允许 30 个字符

**表 5-17. 修改表中约束的代码**

| 关系数据库管理系统 | 代码 |
| --- | --- |
| MySQL | `ALTER TABLE my_table MODIFY country VARCHAR(2) NULL, MODIFY name VARCHAR(30);` |
| Oracle | `ALTER TABLE my_table MODIFY ( country DEFAULT NULL, name VARCHAR2(30) );` |
| PostgreSQL | `ALTER TABLE my_table ALTER country DROP DEFAULT, ALTER name TYPE VARCHAR(30);` |
| SQL Server | `ALTER TABLE my_table ALTER COLUMN country VARCHAR(2) NULL;` |
| `ALTER TABLE my_table ALTER COLUMN name VARCHAR(30) NULL;` |
| SQLite | 参考 SQLite 的手动修改步骤 |

### 删除约束

表 5-18 中的代码展示了如何在每种关系数据库管理系统中从表中删除约束。

**表 5-18. 从表中删除约束的代码**

| 关系数据库管理系统 | 代码 |
| --- | --- |
| MySQL | `ALTER TABLE my_table DROP CHECK chk_lower_name;` |
| Oracle, PostgreSQL, SQL Server | `ALTER TABLE my_table DROP CONSTRAINT chk_lower_name;` |
| SQLite | 参考 SQLite 的手动修改步骤 |

> **注意**
>
> 在 *MySQL* 中，`CHECK` 可以替换为 `DEFAULT`、`INDEX`（用于 `UNIQUE` 约束）、`PRIMARY KEY` 和 `FOREIGN KEY`。要删除 `NOT NULL` 约束，你需要改为 `修改` 该约束。

## 更新一列数据

使用 `UPDATE .. SET ..` 来更新一列数据中的值。

这是一个表：

```sql
 SELECT *
FROM my_table;

id  country  name     awards
--- -------- -------- -------
  2 CA       Celine         5
  3 CA       Michael        4
  4 US       Stefani        9
```

预览你想要进行的更改：

```sql
 SELECT LOWER(name)
FROM my_table;

LOWER(name)
------------
celine
michael
stefani
```

更新一列数据中的值：

```sql
 UPDATE my_table
SET name = LOWER(name);

SELECT * FROM my_table;

id  country  name     awards
--- -------- -------- -------
  2 CA       celine         5
  3 CA       michael        4
  4 US       stefani        9
```

## 更新数据行

使用 `UPDATE .. SET .. WHERE ..` 来更新一行或多行数据中的值。

这是一个表：

```sql
 SELECT *
FROM my_table;

id  country  name     awards
--- -------- -------- -------
  2 CA       Celine         5
  3 CA       Michael        4
  4 US       Stefani        9
```

预览你想要进行的更改：

```sql
 SELECT awards + 1
FROM my_table
WHERE country = 'CA';

awards + 1
-----------
          6
          5
```

更新多行数据中的值：

```sql
 UPDATE my_table
SET awards = awards + 1
WHERE country = 'CA';

SELECT * FROM my_table;

id  country  name     awards
--- -------- -------- -------
  2 CA       Celine         6
  3 CA       Michael        5
  4 US       Stefani        9
```

> **警告**
>
> 当你更新特定数据行时，在 `SET` 子句中包含 `WHERE` 子句非常重要。没有 `WHERE` 子句，整个表都会被更新。

## 使用查询结果更新数据行

你可以根据查询结果设置新值，而不是手动输入值来更新表。

这是一个表：

```sql
 SELECT * FROM my_table;

id  country  name     awards
--- -------- -------- -------
  2 CA       Celine         5
  3 CA       Michael        4
  4 US       Stefani        9
```

预览你想要进行的更改：

```sql
 SELECT MIN(awards) FROM my_table;

MIN(awards)
------------
           4
```

基于查询更新值：

```sql
 UPDATE my_table
SET awards = (SELECT MIN(awards) FROM my_table)
WHERE country = 'CA';

SELECT * FROM my_table;

id  country  name     awards
--- -------- -------- -------
  2 CA       Celine         4
  3 CA       Michael        4
  4 US       Stefani        9
```

> **注意**
>
> *MySQL* 不允许你使用对同一表的查询来更新该表。在前面的示例中，你不能同时有 `UPDATE my_table` 和 `FROM my_table`。如果你查询 `FROM another_table`，该语句将可以运行。
>
> 查询的结果必须始终返回一列，并且返回零行或一行。如果返回零行，则值将被设置为 `NULL`。

## 删除表

当你不再需要一个表时，可以使用 `DROP TABLE` 语句将其删除：

```sql
DROP TABLE my_table;
```



在 *MySQL*、*PostgreSQL*、*SQL Server* 和 *SQLite* 中，你也可以添加 `IF EXISTS` 来避免在表不存在时出现错误信息：

```
DROP TABLE IF EXISTS my_table;
```

###### 警告

如果你删除一个表，你将丢失该表中的所有数据。*此操作无法撤销*，除非之前创建了备份。我建议除非你 100%确定不再需要该表，否则不要运行此命令。

### 删除带有外键引用的表

如果其他表有引用你正在删除的表的外键，你需要在删除该表的同时删除其他表中的外键约束。

表 5-19 中的代码展示了如何在每种关系数据库管理系统中删除带有外键引用的表。

表 5-19. 删除带有外键引用的表的代码

| 关系数据库管理系统 | 代码 |
| --- | --- |
| Oracle | `DROP TABLE my_table CASCADE CONSTRAINTS;` |
| PostgreSQL | `DROP TABLE my_table CASCADE;` |
| MySQL, SQL Server, SQLite | 没有 `CASCADE` 关键字，因此你必须在删除表之前手动删除任何引用该表的外键约束。 |

###### 警告

在不完全清楚删除内容的情况下使用 `CASCADE` 是危险的。请谨慎操作。我建议除非你 100%确定不再需要这些约束，否则不要运行此命令。

# 索引

假设你有一个包含 1000 万行的表。你编写一个查询来返回在 `2021-01-01` 记录的值：

```
SELECT *
FROM my_table
WHERE log_date = '2021-01-01';
```

这个查询运行起来会花费很长时间。原因是在后台，每一行都会被检查以查看 `log_date` 是否与 `2021-01-01` 匹配。这就是 1000 万次检查。

为了加快速度，你可以在 `log_date` 列上创建一个*索引*。这是一次性的操作，所有未来的查询都可以从中受益。

## 书籍索引与 SQL 索引的比较

为了更好地理解 SQL 索引的工作原理，使用类比会很有帮助。表 5-20 将本书末尾的索引与 SQL 表中的索引进行了比较。

表 5-20. 书籍索引与 SQL 索引的比较

| | 书籍 | SQL 表 |
| --- | --- | --- |
| 术语 | 一本书有许多*页*。每页都有*属性*，包括字数、涵盖的概念等。 | 一个表有许多*行*。每行都有*列*，包括 `customer_id`、`log_date` 等。 |
| 场景 | 你正在阅读本书，想要找到所有关于*子查询*概念的页面。 | 你正在查询一个表，想要找到所有 `log_date` 为 `2021-01-01` 的行。 |
| 慢速方法 | 你可以从第 1 页开始，翻阅本书的每一页，查看是否提到了*子查询*。这将花费很长时间。 | 你可以从第 1 行开始，扫描每一行，查看 `log_date` 是否为 `2021-01-01`。这将花费很长时间。 |
| 创建索引 | 为本书中的所有概念创建了一个索引。每个概念都列在索引中，并附有讨论该概念的页码。 | 在表的 `log_date` 列上创建了一个索引。每个 `log_date` 都列在索引中，并附有包含该 `log_date` 的行号。 |
| 快速方法 | 要找到关于*子查询*的页面，你可以转到索引，快速找到引用*子查询*的页码，然后转到那些页面。 | 要找到 `log_date` 为 `2021-01-01` 的行，你的查询使用索引快速找到包含该日期的行号，并返回这些行。 |

当在 `my_table`（现在 `log_date` 列已建立索引）上运行相同的查询时：

```
SELECT *
FROM my_table
WHERE log_date = '2021-01-01';
```

查询运行速度会快得多，因为它不是检查表中的每一行，而是看到 `log_date` 为 `2021-01-01`，然后转到索引，并快速提取所有具有该 `log_date` 的行。

###### 提示

在经常用于过滤的几列上创建索引是个好主意。例如，主键列、日期列等。

不过，你不会想为太多列创建索引，因为它确实会占用空间。此外，每当添加或删除行时，索引都需要重建，这很耗时。

## 创建索引以加速查询

以下代码在 `my_table` 表的 `log_date` 列上创建了一个名为 `my_index` 的新索引：

```
CREATE INDEX my_index ON my_table (log_date);
```

###### 注意

在 *Oracle* 中创建索引时，你必须将列名大写并用引号括起来：

```
CREATE INDEX my_index ON my_table
  ('LOG_DATE');
```

Oracle 在创建表时会自动为 `PRIMARY KEY` 和 `UNIQUE` 列创建索引。

创建索引可能需要很长时间。然而，这是一项一次性的任务，从长远来看，对于未来许多更快的查询来说是值得的。

你也可以创建多列索引或*复合索引*。以下代码在两列上创建索引：`log_date` 和 `team`：

```
CREATE INDEX my_index ON my_table (log_date, team);
```

这里的列顺序很重要。如果你编写一个过滤条件为：

*   两列的查询：索引将使查询快速
*   第一列（`log_date`）的查询：索引将使查询快速
*   第二列（`team`）的查询：索引将不起作用，因为它首先按 `log_date` 组织数据，然后才是 `team` 列

###### 注意

你需要 `CREATE` 权限才能创建索引。如果在运行前面的代码时出现错误，说明你没有权限，需要联系你的数据库管理员。

### 删除索引

表 5-21 中的代码展示了如何在每种关系数据库管理系统中删除索引。

表 5-21. 删除索引的代码

| 关系数据库管理系统 | 代码 |
| --- | --- |
| MySQL, SQL Server | `DROP INDEX my_index ON my_table;` |
| Oracle, PostgreSQL, SQLite | `DROP INDEX my_index;` |

###### 警告

删除索引无法撤销。在删除索引之前，请 100%确定你想要删除它。

好的一面是，没有数据丢失。表中的数据不受影响，你总是可以重新创建索引。

# 视图

假设你有一个冗长而复杂的 SQL 查询，包含许多连接、过滤、聚合等。查询的结果对你很有用，并且是你希望在以后再次引用的内容。

这是创建*视图*或为查询输出命名的绝佳情况。记住，查询的输出是一个单独的表，所以视图看起来就像一个表。不同之处在于视图实际上并不像表那样保存任何数据，而只是引用数据。

###### 注意

有时数据库管理员（DBA）会创建视图来限制对表的访问。假设有一个 `customer` 表。大多数人应该只能读取表中的数据，而不能对其进行更改。

DBA 可以创建一个 `customer` 视图，其中包含与 `customer` 表相同的数据。现在，每个人都可以查询 `customer` *视图*，而只有 DBA 才能编辑 `customer` *表*中的数据。

以下代码是一个复杂的查询，我们不想一遍又一遍地编写：

```
 -- 每个所有者拥有的瀑布数量
SELECT o.id, o.name,
       COUNT(w.id) AS num_waterfalls
FROM owner o LEFT JOIN waterfall w
     ON o.id = w.owner_id
GROUP BY o.id, o.name;

id    name             num_waterfalls
----- ---------------- ---------------
    1 Pictured Rocks                 3
    2 Michigan Nature                3
    3 AF LLC                         1
    4 MI DNR                         1
    5 Horseshoe Falls                0
```

假设我们想找出一个所有者平均拥有的瀑布数量。我们可以使用子查询或视图来实现：



# 创建视图以保存查询结果

使用 `CREATE VIEW` 可以将查询结果保存为视图。之后，可以像查询表一样查询该视图。

使用以下查询：

```sql
SELECT *
FROM my_table
WHERE country = 'US';

id  country  name
--- -------- ------
  1 US       Anna
  2 US       Emily
  3 US       Molly
```

创建一个视图：

```sql
CREATE VIEW my_view AS
SELECT *
FROM my_table
WHERE country = 'US';
```

查询该视图：

```sql
SELECT * FROM my_view;

id  country  name
--- -------- ------
  1 US       Anna
  2 US       Emily
  3 US       Molly
```

## 显示现有视图

表 5-22 中的代码展示了如何在每种关系数据库管理系统中显示所有现有视图。

表 5-22. 显示现有视图的代码

| 关系数据库管理系统 | 代码 |
| --- | --- |
| MySQL | `SHOW FULL TABLES WHERE table_type = 'VIEW';` |
| Oracle | `SELECT view_name FROM user_views;` |
| PostgreSQL | `SELECT table_name FROM information_schema.views WHERE table_schema NOT IN ('information_schema', 'pg_catalog');` |
| SQL Server | `SELECT table_name FROM information_schema.views;` |
| SQLite | `SELECT name FROM sqlite_master WHERE type = 'view';` |

## 更新视图

更新视图也可以理解为覆盖视图。表 5-23 中的代码展示了如何在每种关系数据库管理系统中更新视图。

表 5-23. 更新视图的代码

| 关系数据库管理系统 | 代码 |
| --- | --- |
| MySQL, Oracle, PostgreSQL | `CREATE OR REPLACE VIEW my_view AS SELECT * FROM my_table WHERE country = 'CA';` |
| SQL Server | `CREATE OR ALTER VIEW my_view AS SELECT * FROM my_table WHERE country = 'CA';` |
| SQLite | `DROP VIEW IF EXISTS my_view; CREATE VIEW my_view AS SELECT * FROM my_table WHERE country = 'CA';` |

## 删除视图

当不再需要某个视图时，可以使用 `DROP VIEW` 语句将其删除：

```sql
DROP VIEW my_view;
```

> **警告**
> 删除视图的操作无法撤销。在删除视图之前，请务必百分之百确定。
>
> 好消息是，这不会导致数据丢失。数据仍然保留在原始表中，你可以随时重新创建该视图。

# 事务管理

*事务*允许你更安全地更新数据库。它由一系列作为单个单元执行的操作组成。要么所有操作都执行，要么都不执行，这也被称为*原子性*。

以下代码在对表进行任何更改之前启动了一个事务。在语句运行后，除非提交更改，否则不会对数据库进行永久性更新：

```sql
START TRANSACTION;

INSERT INTO page_views (user_id, page)
   VALUES (525, 'home');
INSERT INTO page_views (user_id, page)
   VALUES (525, 'contact us');
DELETE FROM new_users WHERE user_id = 525;
UPDATE page_views SET page = 'request info'
   WHERE page = 'contact us';

COMMIT;
```

通常，如果你正在更新数据库，使用事务是一种良好的实践。

以下部分介绍了两种使用事务很有帮助的场景——一种以 `COMMIT` 结束以确认更改，另一种以 `ROLLBACK` 结束以撤销更改。

## 在 COMMIT 前仔细检查更改

假设你想删除一些数据行，但希望在永久从表中删除它们之前，仔细检查是否删除了正确的行。

以下代码展示了如何在 SQL 中使用事务逐步完成此操作。

1.  启动一个事务。

    ```sql
    -- MySQL 和 PostgreSQL
    START TRANSACTION;
    或
    BEGIN;

    -- SQL Server 和 SQLite
    BEGIN TRANSACTION;
    ```

    在 *Oracle* 中，你本质上始终处于一个事务中。当你执行第一条 SQL 语句时，事务就开始了。事务结束（通过 `COMMIT` 或 `ROLLBACK`）后，当下一条 SQL 语句执行时，另一个事务就开始了。

2.  查看你计划更改的表。

    此时你处于事务模式，这意味着不会对数据库进行任何更改。

    ```sql
    SELECT * FROM books;

    +------+--------------+
    | id   | title        |
    +------+--------------+
    |    1 | Becoming     |
    |    2 | Born a Crime |
    |    3 | Bossypants   |
    +------+--------------+
    ```

3.  测试更改并查看其对表的影响。

    你想删除所有包含多个单词的书名。以下 `SELECT` 语句允许你查看表中所有包含多个单词的书名。

    ```sql
    SELECT * FROM books WHERE title LIKE '% %';

    +------+--------------+
    | id   | title        |
    +------+--------------+
    |    2 | Born a Crime |
    +------+--------------+
    ```

    以下 `DELETE` 语句使用相同的 `WHERE` 子句来删除表中包含多个单词的书名。

    ```sql
    DELETE FROM books WHERE title LIKE '% %';

    SELECT * FROM books;

    +------+--------------+
    | id   | title        |
    +------+--------------+
    |    1 | Becoming     |
    |    3 | Bossypants   |
    +------+--------------+
    ```

    此时你仍处于事务模式，因此更改尚未永久生效。

4.  使用 `COMMIT` 确认更改。

    使用 `COMMIT` 来锁定更改。完成此步骤后，你将不再处于事务模式。

    ```sql
    COMMIT;
    ```

> **警告**
> 一旦事务被提交，就无法撤销（即回滚）。

## 使用 ROLLBACK 撤销更改

事务对于测试更改并在必要时撤销它们特别有用。

1.  启动一个事务。

    ```sql
    -- MySQL 和 PostgreSQL
    START TRANSACTION;
    或
    BEGIN;

    -- SQL Server 和 SQLite
    BEGIN TRANSACTION;
    ```

    在 *Oracle* 中，你本质上始终处于一个事务中。当你执行第一条 SQL 语句时，事务就开始了。事务结束（通过 `COMMIT` 或 `ROLLBACK`）后，当下一条 SQL 语句执行时，另一个事务就开始了。

2.  查看你计划更改的表。

    此时你处于事务模式，这意味着不会对数据库进行任何更改。

    ```sql
    SELECT * FROM books;

    +------+--------------+
    | id   | title        |
    +------+--------------+
    |    1 | Becoming     |
    |    2 | Born a Crime |
    |    3 | Bossypants   |
    +------+--------------+
    ```

3.  测试更改并查看其对表的影响。

    你想删除所有包含多个单词的书名。以下 `DELETE` 语句意外地删除了整个表（你在 `'%%'` 中忘记了一个空格）。你并不希望发生这种情况！

    ```sql
    DELETE FROM books WHERE title LIKE '%%';

    SELECT * FROM books;

    +------+--------------+
    | id   | title        |
    +------+--------------+
    ```

    好在你此时仍处于事务模式，因此更改尚未永久生效。

4.  使用 `ROLLBACK` 撤销更改。

    不使用 `COMMIT`，而是使用 `ROLLBACK` 撤销更改。表将不会被删除。完成此步骤后，你将不再处于事务模式，可以继续执行其他语句。

    ```sql
    ROLLBACK;
    ```

# 第 6 章. 数据类型



在 SQL 表中，每一列只能包含单一数据类型的值。本章将介绍常用的数据类型，以及如何和何时使用它们。

以下语句指定了三列及其各自的数据类型：`id` 存储整数值，`name` 存储最多包含 30 个字符的值，`dt` 存储日期值：

```sql
CREATE TABLE my_table (
   id INT,
   name VARCHAR(30),
   dt DATE
);
```

`INT`、`VARCHAR` 和 `DATE` 只是 SQL 中众多数据类型中的三种。表 6-1 列出了四类数据类型及其常见子类。数据类型语法因关系数据库管理系统（RDBMS）而异，本章的每个小节都会详细说明这些差异。

表 6-1. SQL 中的数据类型

| 数值型 | 字符串型 | 日期时间型 | 其他类型 |
| --- | --- | --- | --- |
| 整数 (`123`)<br>小数 (`1.23`)<br>浮点数 (`1.23e10`) | 字符 (`'hello'`)<br>Unicode (`'西瓜'`) | 日期 (`'2021-12–01'`)<br>时间 (`'2:21:00'`)<br>日期时间 (`'2021-12-01 2:21:00'`) | 布尔 (`TRUE`)<br>二进制 (图像、文档等) |

表 6-2 列出了每种数据类型的示例值，以展示它们在 SQL 中的表示方式。这些值通常被称为 *字面量* 或 *常量*。

表 6-2. SQL 中的字面量

| 类别 | 子类 | 示例值 |
| --- | --- | --- |
| 数值型 | 整数 | `123` `+123` `-123` |
| 小数 | `123.45` `+123.45` `-123.45` |
| 浮点数 | `123.45E+23` `123.45e−23` |
| 字符串型 | 字符 | `'Thank you!'` `'The combo is 39-6-27.'` |
| Unicode | `N'Amélie'` `N'♥♥♥'` |
| 日期时间型 | 日期 | `'2022-10-15'` `'15-OCT-2022'` *(Oracle)* |
| 时间 | `'10:30:00'` `'10:30:00.123456'` `'10:30:00 -6:00'` |
| 日期时间 | `'2022-10-15 10:30:00'` `'15-OCT-2022 10:30:00'` *(Oracle)* |
| 其他类型 | 布尔 | `TRUE` `FALSE` |
| 二进制 (示例值以十六进制显示) | `X'AB12'` *(MySQL, PostgreSQL)*<br>`x'AB12'` *(MySQL, PostgreSQL)*<br>`0xAB12` *(MySQL, SQL Server, SQLite)* |

# 如何选择数据类型

在为列选择数据类型时，平衡存储空间和灵活性非常重要。

表 6-3 展示了几个整数数据类型的示例。请注意，每种数据类型允许的值范围不同，所需的存储空间也不同。

表 6-3. 整数数据类型示例

| 数据类型 | 允许的值范围 | 存储大小 |
| --- | --- | --- |
| `INT` | -2,147,483,648 到 2,147,483,647 | 4 字节 |
| `SMALLINT` | -32,768 到 32,767 | 2 字节 |
| `TINYINT` | 0 到 255 | 1 字节 |

假设你有一列数据，包含教室里的学生人数：

```
15
25
50
70
100
```

这一列包含数值数据——更具体地说，是整数。你可以选择 表 6-3 中的任何一种整数数据类型分配给这一列。

`INT` 的理由

如果存储空间不是问题，那么 `INT` 是一个简单而可靠的选择，适用于所有 RDBMS。

`TINYINT` 的理由

由于所有值都在 0 到 255 之间，选择 `TINYINT` 可以节省存储空间。

`SMALLINT` 的理由

如果以后可能会插入更高的学生人数，`SMALLINT` 提供了更大的灵活性，同时比 `INT` 使用更少的空间。

这里没有单一的正确答案。列的最佳数据类型取决于所需的存储空间和灵活性。

###### 提示

如果你已经创建了一个表，但想更改列的数据类型，可以通过使用 `ALTER TABLE` 语句修改列的约束来实现。更多详情请参阅第 5 章的 修改约束。

# 数值数据

本节介绍数值，让你了解它们在 SQL 中的表示方式，然后详细讨论整数、小数和浮点数数据类型。

包含数值数据的列可以输入到数值函数中，例如 `SUM()` 和 `ROUND()`，这些函数在 第 7 章 的 数值函数 部分有介绍。

## 数值

数值包括整数、小数和浮点数。

### 整数值

没有小数点的数字被视为整数。`+` 号是可选的。

```
123   +123   -123
```

### 小数值

小数包含小数点，并作为精确值存储。`+` 号是可选的。

```
123.45   +123.45   -123.45
```

### 浮点数值

浮点数值使用科学计数法。

```
123.45E+23   123.45e−23
```

这些值分别被解释为 123.45 × 10²³ 和 123.45 × 10^(–23)。

###### 注意

*Oracle* 允许在末尾使用 `F`、`f`、`D` 或 `d` 来表示 `FLOAT` 或 `DOUBLE`（更精确的 `FLOAT` 值）：

```
123F   +123f   -123.45D   123.45d
```

## 整数数据类型

以下代码创建了一个整数列：

```sql
CREATE TABLE my_table (
   my_integer_column INT
);

INSERT INTO my_table VALUES
   (25),
   (-525),
   (2500252);

SELECT * FROM my_table;

+-------------------+
| my_integer_column |
+-------------------+
|                25 |
|              -525 |
|           2500252 |
+-------------------+
```

表 6-4 列出了每种 RDBMS 的整数数据类型选项。

表 6-4. 整数数据类型

| RDBMS | 数据类型 | 允许的值范围 | 存储大小 |
| --- | --- | --- | --- |
| MySQL | `TINYINT` | –128 到 127<br>0 到 255 (无符号) | 1 字节 |
| `SMALLINT` | –32,768 到 32,767<br>0 到 65,535 (无符号) | 2 字节 |
| `MEDIUMINT` | –8,388,608 到 8,388,607<br>0 到 16,777,215 (无符号) | 3 字节 |
| `INT` 或 `INTEGER` | –2,147,483,648 到 2,147,483,647<br>0 到 4,294,967,295 (无符号) | 4 字节 |
| `BIGINT` | –2⁶³ 到 2⁶³ – 1<br>0 到 2⁶⁴ – 1 (无符号) | 8 字节 |
| Oracle | `NUMBER` | –10¹²⁵ 到 10¹²⁵ – 1 | 1 到 22 字节 |
| PostgreSQL | `SMALLINT` | –32,768 到 32,767 | 2 字节 |
| `INT` 或 `INTEGER` | –2,147,483,648 到 2,147,483,647 | 4 字节 |
| `BIGINT` | –2⁶³ 到 2⁶³ – 1 | 8 字节 |
| SQL Server | `TINYINT` | 0 到 255 | 1 字节 |
| `SMALLINT` | –32,768 到 32,767 | 2 字节 |
| `INT` 或 `INTEGER` | –2,147,483,648 到 2,147,483,647 | 4 字节 |
| `BIGINT` | –2⁶³ 到 2⁶³ – 1 | 8 字节 |
| SQLite | `INTEGER` | –2⁶³ 到 2⁶³ – 1<br>(如果更大，将切换到 `REAL` 数据类型) | 1, 2, 3, 4, 6, 或 8 字节 |

###### 注意

*MySQL* 允许有符号范围（正整数和负整数）和无符号范围（仅正整数）。默认是有符号范围。要指定无符号范围：

```sql
CREATE TABLE my_table (
   my_integer_column INT UNSIGNED
);
```

*PostgreSQL* 有一个 `SERIAL` 数据类型，它在列中创建一个 自增整数（1, 2, 3 等）。表 6-5 列出了 `SERIAL` 选项，每个选项的范围不同。

表 6-5. PostgreSQL 中的 Serial 选项

| 数据类型 | 生成的值范围 | 存储大小 |
| --- | --- | --- |
| `SMALLSERIAL` | 1 到 32,767 | 2 字节 |
| `SERIAL` | 1 到 2,147,483,647 | 4 字节 |
| `BIGSERIAL` | 1 到 9,223,372,036,854,775,807 | 8 字节 |

## 小数数据类型

小数也称为 *定点* 数。它们包含小数点，并作为精确值存储。货币数据（如 `799.95`）通常存储为小数。

以下代码创建了一个小数列：



```
CREATE TABLE my_table (
   my_decimal_column DECIMAL(5,2)
);

INSERT INTO my_table VALUES
   (123.45),
   (-123),
   (12.3);

SELECT * FROM my_table;

+-------------------+
| my_decimal_column |
+-------------------+
|            123.45 |
|           -123.00 |
|             12.30 |
+-------------------+
```

在定义数据类型 `DECIMAL(5,2)` 时：

*   `5` 是存储的*总位数*的最大值。这被称为*精度*。

*   `2` 是*小数点右边*的位数。这被称为*标度*。

表 6-6 列出了每个关系数据库管理系统的十进制数据类型选项。

### 表 6-6. 十进制数据类型

| 关系数据库管理系统 | 数据类型 | 允许的最大位数 | 默认值 |
| --- | --- | --- | --- |
| MySQL | `DECIMAL` 或 `NUMERIC` | 总计：65<br>小数点后：30 | `DECIMAL(10,0)` |
| Oracle | `NUMBER` | 总计：38<br>小数点后：–84 到 127（负数表示小数点前） | 小数点后 0 位 |
| PostgreSQL | `DECIMAL` 或 `NUMERIC` | 小数点前：131,072<br>小数点后：16,383 | `DECIMAL(30,6)` |
| SQL Server | `DECIMAL` 或 `NUMERIC` | 总计：38<br>小数点后：38 | `DECIMAL(18,0)` |
| SQLite | `NUMERIC` | 无输入 | 无默认值 |

## 浮点数据类型

浮点数是计算机科学中的一个概念。当一个数字在小数点前或后有很多位时，浮点数不会存储所有位，而是只存储有限数量的位以节省空间。

*   数字：`1234.56789`

*   浮点表示法：`1.23 x 10³`

你会注意到小数点向左“浮动”了几个位置，并且存储的是一个*近似*值（`1.23`），而不是完整的原始值（`1234.56789`）。

有两种浮点数据类型：

*   *单精度*：数字由至少 6 位表示，完整范围约为 1E–38 到 1E+38

*   *双精度*：数字由至少 15 位表示，完整范围约为 1E–308 到 1E+308

以下代码创建了一个单精度（`FLOAT`）和一个双精度（`DOUBLE`）浮点列：

```
CREATE TABLE my_table (
   my_float_column FLOAT,
   my_double_column DOUBLE
);

INSERT INTO my_table VALUES
   (123.45, 123.45),
   (-12345.6789, -12345.6789),
   (1234567.890123456789, 1234567.890123456789);

SELECT * FROM my_table;

+-----------------+--------------------+
| my_float_column | my_double_column   |
+-----------------+--------------------+
|          123.45 |             123.45 |
|        -12345.7 |        -12345.6789 |
|         1234570 | 1234567.8901234567 |
+-----------------+--------------------+
```

> **警告**
>
> 由于浮点数据存储的是近似值，比较和计算结果可能与你的预期略有偏差。
>
> 如果你的数据总是具有相同的小数位数，最好使用定点数据类型（如 `DECIMAL`）来存储精确值，而不是使用浮点数据类型。

表 6-7 列出了每个关系数据库管理系统的浮点数据类型选项。

### 表 6-7. 浮点数据类型

| 关系数据库管理系统 | 数据类型 | 输入范围 | 存储大小 |
| --- | --- | --- | --- |
| MySQL | `FLOAT` | 0 到 23 位 | 4 字节 |
| | `FLOAT` | 24 到 53 位 | 8 字节 |
| | `DOUBLE` | 0 到 53 位 | 8 字节 |
| Oracle | `BINARY_FLOAT` | 无输入 | 4 字节 |
| | `BINARY_DOUBLE` | 无输入 | 8 字节 |
| PostgreSQL | `REAL` | 无输入 | 4 字节 |
| | `DOUBLE PRECISION` | 无输入 | 8 字节 |
| SQL Server | `REAL` | 无输入 | 4 字节 |
| | `FLOAT` | 1 到 24 位 | 4 字节 |
| | `FLOAT` | 25 到 53 位 | 8 字节 |
| SQLite | `REAL` | 无输入 | 8 字节 |

> **注意**
>
> *Oracle* 的 `FLOAT` 数据类型**不是**浮点数。相反，`FLOAT` 等同于 `NUMERIC`，即十进制数。对于浮点数据类型，你应该使用 `BINARY_FLOAT` 或 `BINARY_DOUBLE`。

### 位、字节与数字

1 *位* 是最小的存储单位。它的值可以是 `0` 或 `1`。

1 *字节* 由 8 位组成。字节示例：`10101010`。

每个字符由一个字节表示。数字 *`7`* 的字节形式是 `00000111`。

# 字符串数据

本节介绍字符串值，让你了解它们在 SQL 中的表示方式，然后详细说明字符和 Unicode 数据类型。

包含字符串数据的列可以输入到字符串函数中，例如 `LENGTH()` 和 `REGEXP()`（正则表达式），这些函数在第 7 章的字符串函数部分有介绍。

## 字符串值

字符串值是字符序列，包括字母、数字和特殊字符。

### 字符串基础

标准做法是将字符串值用单引号括起来：

```
'This is a string.'
```

当需要在字符串中嵌入单引号时，使用两个相邻的单引号：

```
'You''re welcome.'
```

SQL 会将两个相邻的单引号视为字符串内的一个单引号，并返回：

```
'You're welcome.'
```

> **提示**
>
> 作为最佳实践，单引号（`''`）应用于括起字符串值，而双引号（`""`）应用于标识符（表名、列名等）。

### 单引号的替代方案

如果你的文本包含许多单引号，并且你想使用不同的字符来表示字符串，Oracle 和 PostgreSQL 允许你这样做。

*Oracle* 允许你在字符串前加上 `Q` 或 `q`，后跟任意字符，然后是字符串，最后再跟一次该字符：

```
Q'[This is a string.]'
q'[This is a string.]'
Q'|This is a string.|'
```

*PostgreSQL* 允许你用两个美元符号和一个可选的标签名来包围文本：

```
$$This is a string.$$
$mytag$This is a string.$mytag$
```

### 转义序列

MySQL 和 PostgreSQL 支持*转义序列*，即具有特殊含义的文本序列。表 6-8 列出了常见的转义序列。

### 表 6-8. 常见转义序列

| 转义序列 | 描述 |
| --- | --- |
| `\'` | 单引号 |
| `\t` | 制表符 |
| `\n` | 换行符 |
| `\r` | 回车符 |
| `\b` | 退格符 |
| `\\` | 反斜杠 |

*MySQL* 允许你使用 `\` 字符在字符串中包含转义序列：

```
SELECT 'hello', 'he\'llo', '\thello';

+-------+--------+------------+
| hello | he'llo |      hello |
+-------+--------+------------+
```

*PostgreSQL* 允许你在字符串中包含转义序列，前提是整个字符串以 `E` 或 `e` 开头：

```
SELECT 'hello', E'he\'llo', e'\thello';

----------+----------+---------------
 hello    | he'llo   |         hello
```

转义序列仅适用于用单引号括起的字符串，不适用于用美元符号括起的字符串。

## 字符数据类型

存储字符串值最常用的方法是使用字符数据类型。以下代码创建了一个最多允许 50 个字符的可变字符列：

```
CREATE TABLE my_table (
   my_character_column VARCHAR(50)
);

INSERT INTO my_table VALUES
   ('Here is some text.'),
   ('And some numbers - 1 2 3 4 5'),
   ('And some punctuation! :)');

SELECT * FROM my_table;

+------------------------------+
| my_character_column          |
+------------------------------+
| Here is some text.           |
| And some numbers - 1 2 3 4 5 |
| And some punctuation! :)     |
+------------------------------+
```

有三种主要的字符数据类型：

`VARCHAR`（可变字符）

这是最流行的字符串数据类型。如果数据类型是 `VARCHAR(50)`，那么该列将允许最多 50 个字符。换句话说，字符串长度是可变的。

`CHAR`（字符）



如果数据类型是 `CHAR(5)`，那么该列中的每个值都将恰好包含 5 个字符。换句话说，字符串长度是固定的。数据会用空格进行右填充，以达到指定的长度。例如，`'hi'` 将被存储为 `'hi   '`。

`TEXT`

与 `VARCHAR` 和 `CHAR` 不同，`TEXT` 不需要输入参数，这意味着你不必为文本指定长度。它适用于存储长字符串，比如一段或更多文本。

表 6-9 列出了每个关系数据库管理系统的字符数据类型选项。

### 表 6-9. 字符数据类型

| 关系数据库管理系统 | 数据类型 | 输入范围 | 默认值 | 存储大小 |
| --- | --- | --- | --- | --- |
| MySQL | `CHAR` | 0 到 255 个字符 | `CHAR(1)` | 可变 |
| | `VARCHAR` | 0 到 65,535 个字符 | 需要输入 | 可变 |
| | `TINYTEXT` | 无需输入 | 无需输入 | 255 字节 |
| | `TEXT` | 无需输入 | 无需输入 | 65,535 字节 |
| | `MEDIUMTEXT` | 无需输入 | 无需输入 | 16,777,215 字节 |
| | `LARGETEXT` | 无需输入 | 无需输入 | 4,294,967,295 字节 |
| Oracle | `CHAR` | 1 到 2,000 个字符 | `CHAR(1)` | 可变 |
| | `VARCHAR2` | 1 到 4,000 个字符 | 需要输入 | 可变 |
| | `LONG` | 无需输入 | 无需输入 | 2 GB |
| PostgreSQL | `CHAR` | 1 到 10,485,760 个字符 | `CHAR(1)` | 可变 |
| | `VARCHAR` | 1 到 10,485,760 个字符 | 需要输入 | 可变 |
| | `TEXT` | 无需输入 | 无需输入 | 可变 |
| SQL Server | `CHAR` | 1 到 8,000 字节 | 需要输入 | 可变 |
| | `VARCHAR` | 1 到 8,000 字节，或 `max` | 需要输入 | 可变，或最大 2 GB |
| | `TEXT` | 无需输入 | 无需输入 | 2,147,483,647 字节 |
| SQLite | `TEXT` | 无需输入 | 无需输入 | 可变 |

> **注意**
> Oracle 的 `VARCHAR2` 通常被用来代替 `VARCHAR`。它们在功能上是相同的，但 `VARCHAR` 未来可能会被修改，因此使用 `VARCHAR2` 更安全。

## Unicode 数据类型

字符数据类型通常以 ASCII 数据形式存储，但如果需要更大的字符库，也可以存储为 Unicode 数据。

以下代码展示了 `VARCHAR` 和 `NVARCHAR`（Unicode）数据类型之间的区别：

```sql
CREATE TABLE my_table (
   ascii_text VARCHAR(10),
   unicode_text NVARCHAR(10)
);

INSERT INTO my_table VALUES
   ('abc', 'abc'),
   (N'赵欣婉', N'赵欣婉');

SELECT * FROM my_table;

+------------+--------------+
| ascii_text | unicode_text |
+------------+--------------+
| abc        | abc          |
| ???        | 赵欣婉       |
+------------+--------------+
```

> **注意**
> 当从文本文件向 `NVARCHAR` 列插入 Unicode 数据时，文本文件中的 Unicode 值不需要 `N` 前缀。

表 6-10 列出了每个关系数据库管理系统的 Unicode 数据类型选项。

### 表 6-10. Unicode 数据类型

| 关系数据库管理系统 | 数据类型 | 描述 |
| --- | --- | --- |
| MySQL | `NCHAR` | 类似 `CHAR`，但用于 Unicode 数据 |
| | `NVARCHAR` | 类似 `VARCHAR`，但用于 Unicode 数据 |
| Oracle | `NCHAR` | 类似 `CHAR`，但用于 Unicode 数据 |
| | `NVARCHAR2` | 类似 `VARCHAR2`，但用于 Unicode 数据 |
| PostgreSQL | `CHAR` | `CHAR` 支持 Unicode 数据 |
| | `VARCHAR` | `VARCHAR` 支持 Unicode 数据 |
| SQL Server | `NCHAR` | 类似 `CHAR`，但用于 Unicode 数据 |
| | `NVARCHAR` | 类似 `VARCHAR`，但用于 Unicode 数据 |
| SQLite | `TEXT` | `TEXT` 支持 Unicode 数据 |

# 日期时间数据

本节介绍日期时间值，让你了解它们在 SQL 中的表示方式，然后详细说明每个关系数据库管理系统中的日期时间数据类型。

包含日期时间数据的列可以输入到日期时间函数中，例如 `DATEDIFF()` 和 `EXTRACT()`，这些函数在第 7 章的日期时间函数部分有介绍。

## 日期时间值

日期时间值可以是日期、时间或日期时间的形式。

### 日期值

日期列的值应采用 *YYYY-MM-DD* 格式。在 *Oracle* 中，默认格式是 *DD-MON-YYYY*。

2022 年 10 月 15 日写作：

```
'2022-10-15'
```

在 *Oracle* 中，2022 年 10 月 15 日写作：

```
'15-OCT-2022'
```

在查询中引用日期值时，必须在字符串前加上 `DATE` 或 `CAST` 关键字，以告诉 SQL 这是一个日期，如表 6-11 所示。

### 表 6-11. 在查询中引用日期

| 关系数据库管理系统 | 代码 |
| --- | --- |
| MySQL | `SELECT DATE '2021-02-25';`<br>`SELECT DATE('2021-02-25');`<br>`SELECT CAST('2021-02-25' AS DATE);` |
| Oracle | `SELECT DATE '2021-02-25' FROM dual;`<br>`SELECT CAST('25-FEB-2021' AS DATE) FROM dual;` |
| PostgreSQL | `SELECT DATE '2021-02-25';`<br>`SELECT DATE('2021-02-25');`<br>`SELECT CAST('2021-02-25' AS DATE);` |
| SQL Server | `SELECT CAST('2021-02-25' AS DATE);` |
| SQLite | `SELECT DATE('2021-02-25');` |

> **注意**
> 在 *Oracle* 中，`DATE` 关键字后的日期格式与 `CAST` 函数内的日期格式不同。
>
> 此外，在 *Oracle* 中，当进行计算或查找仅包含 `SELECT` 子句的系统变量时，需要在查询末尾添加 `FROM dual`。`dual` 是一个虚拟表，只包含一个值。

```sql
SELECT DATE '2021-02-25' FROM dual;
SELECT CURRENT_DATE FROM dual;
```

如果列包含不同格式的日期，例如 *MM/DD/YY*，你可以应用字符串转日期函数，以便 SQL 将其识别为日期。

### 时间值

时间列的值应采用 *hh:mm:ss* 格式。上午 10:30 写作：

```
'10:30:00'
```

你也可以包含更精确的秒，最多六位小数：

```
'10:30:12.345678'
```

你还可以添加时区。中部标准时间也称为 `UTC-06:00`：

```
'10:30:12.345678 -06:00'
```

在查询中引用时间值时，必须在字符串前加上 `TIME` 或 `CAST` 关键字，以告诉 SQL 这是一个时间，如表 6-12 所示。

### 表 6-12. 在查询中引用时间

| 关系数据库管理系统 | 代码 |
| --- | --- |
| MySQL | `SELECT TIME '10:30';`<br>`SELECT TIME('10:30');`<br>`SELECT CAST('10:30' AS TIME);` |
| Oracle | `SELECT TIME '10:30:00' FROM dual;`<br>`SELECT CAST('10:30' AS TIME) FROM dual;` |
| PostgreSQL | `SELECT TIME '10:30';`<br>`SELECT CAST('10:30' AS TIME);` |
| SQL Server | `SELECT CAST('10:30' AS TIME);` |
| SQLite | `SELECT TIME('10:30');` |

> **注意**
> 在 *Oracle* 中，`TIME` 关键字后的时间格式也必须包含秒。

如果列包含不同格式的时间，例如 *mmss*，你可以应用字符串转时间函数，以便 SQL 将其识别为时间。

### 日期和时间值

日期时间列的值应采用 *YYYY-MM-DD hh:mm:ss* 格式。在 *Oracle* 中，默认格式是 *DD-MON-YYYY hh:mm:ss*。

2022 年 10 月 15 日上午 10:30 写作：

```
'2022-10-15 10:30'
```

在 *Oracle* 中，2022 年 10 月 15 日上午 10:30 写作：

```
'15-OCT-2022 10:30'
```

在查询中引用日期时间值时，必须在字符串前加上 `DATETIME`、`TIMESTAMP` 或 `CAST` 关键字，以告诉 SQL 这是一个日期时间，如表 6-13 所示。

### 表 6-13. 在查询中引用日期时间

| 关系数据库管理系统 | 代码 |
| --- | --- |
| MySQL | `SELECT TIMESTAMP '2021-02-25 10:30';`<br>`SELECT TIMESTAMP('2021-02-25 10:30');`<br>`SELECT CAST('2021-02-25 10:30' AS DATETIME);` |
| Oracle | `SELECT TIMESTAMP '2021-02-25 10:30:00' FROM dual;`<br>`SELECT CAST('25-FEB-2021 10:30' AS TIMESTAMP) FROM dual;` |
| PostgreSQL | `SELECT TIMESTAMP '2021-02-25 10:30';`<br>`SELECT CAST('2021-02-25 10:30' AS TIMESTAMP);` |
| SQL Server | `SELECT CAST('2021-02-25 10:30' AS DATETIME);` |
| SQLite | `SELECT DATETIME('2021-02-25 10:30');` |

> **注意**



在 *MySQL* 中，关键字是 `TIMESTAMP`，但在 `CAST` 函数内，数据类型是 `DATETIME`。

在 *Oracle* 中，`TIMESTAMP` 关键字后的日期格式与 `CAST` 函数内的日期格式不同。此外，`TIMESTAMP` 关键字后的时间格式必须包含秒，但在 `CAST` 函数内则不是必需的。

如果一个列包含不同格式的日期时间，例如 *MM/DD/YY mm:ss*，你可以应用一个字符串转日期或字符串转时间函数，以便 SQL 将其识别为日期时间。

## 日期时间数据类型

存储日期时间值的方式有很多。由于数据类型差异很大，本节为每个关系数据库管理系统（RDBMS）分别设置了一个小节。

### MySQL 日期时间数据类型

以下代码创建了五个不同的日期时间列：

```sql
CREATE TABLE my_table (
   dt DATE,
   tm TIME,
   dttm DATETIME,
   ts TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
   yr YEAR
);

INSERT INTO my_table (dt, tm, dttm, yr)
   VALUES ('21-7-4', '6:30',
           2021, '2021-12-25 7:00:01');

+------------+----------+---------------------+
| dt         | tm       | dttm                |
+------------+----------+---------------------+
| 2021-07-04 | 06:30:00 | 2021-12-25 07:00:01 |
+------------+----------+---------------------+

+---------------------+------+
| ts                  | yr   |
+---------------------+------+
| 2021-01-29 12:56:20 | 2021 |
+---------------------+------+
```

表 6-14 列出了 MySQL 中常见的日期时间数据类型选项。

表 6-14. MySQL 日期时间数据类型

| 数据类型 | 格式 | 范围 |
| --- | --- | --- |
| `DATE` | YYYY-MM-DD | 1000-01-01 到 9999-12-31 |
| `TIME` | hh:mm:ss | –838:59:59 到 838:59:59 |
| `DATETIME` | YYYY-MM-DD hh:mm:ss | 1000-01-01 00:00:00 到 9999-12-31 23:59:59 |
| `TIMESTAMP` | YYYY-MM-DD hh:mm:ss | 1970-01-01 00:00:01 UTC 到 2038-01-19 03:14:07 UTC |
| `YEAR` | YYYY | 0000 到 9999 |

###### 注意

`DATETIME` 和 `TIMESTAMP` 都存储日期和时间。区别在于 `DATETIME` 没有时区信息，而 `TIMESTAMP` 存储 Unix 时间值（一个特定的时间点），通常用于记录记录的创建或更新时间。

### Oracle 日期时间数据类型

以下代码创建了四个不同的日期时间列：

```sql
CREATE TABLE my_table (
   dt DATE,
   ts TIMESTAMP,
   ts_tz TIMESTAMP WITH TIME ZONE,
   ts_lc TIMESTAMP WITH LOCAL TIME ZONE
);

INSERT INTO my_table VALUES (
   '4-Jul-21', '4-Jul-21 6:30',
   '4-Jul-21 6:30:45AM CST', '4-Jul-21 6:30'
);

DT           TS
------------ -------------------------------
04-JUL-21    04-JUL-21 06.30.00.000000 AM

TS_TZ
--------------------------------------
04-JUL-21 06.30.45.000000 AM CST

TS_LC
-------------------------------
04-JUL-21 06.30.00.000000 AM
```

表 6-15 列出了 Oracle 中常见的日期时间数据类型选项。

表 6-15. Oracle 日期时间数据类型

| 数据类型 | 描述 |
| --- | --- |
| `DATE` | 可以仅存储日期，或者如果更新了 `NLS_DATE_FORMAT`，也可以存储日期和时间 |
| `TIMESTAMP` | 类似 `DATE`，但增加了小数秒（默认为六位，但小数点后最多可达九位） |
| `TIMESTAMP WITH TIME ZONE` | 类似 `TIMESTAMP`，但增加了时区 |
| `TIMESTAMP WITH LOCAL TIME ZONE` | 类似 `TIMESTAMP WITH TIME ZONE`，但会根据用户的本地时区进行调整 |

### 检查 Oracle 中的日期时间格式

以下代码检查当前的日期和时间戳格式：

```sql
SELECT value
FROM nls_session_parameters
WHERE parameter in ('NLS_DATE_FORMAT',
                    'NLS_TIMESTAMP_FORMAT');

VALUE
---------------------------
DD-MON-RR
DD-MON-RR HH.MI.SSXFF AM
```

要更改日期或时间戳格式，你可以修改 `NLS_DATE_FORMAT` 或 `NLS_TIMESTAMP_FORMAT` 参数。

以下代码将当前的 `NLS_DATE_FORMAT = DD-MON-RR` 更改为也包含时间：

```sql
ALTER SESSION
SET NLS_DATE_FORMAT = 'YYYY-MM-DD HH:MI:SS';
```

其他常用的日期和时间符号，例如表示年份的 `YYYY` 和表示小时的 `HH`，可以在表 7-27：日期时间格式说明符中找到。

### PostgreSQL 日期时间数据类型

以下代码创建了五个不同的日期时间列：

```sql
CREATE TABLE my_table (
   dt DATE,
   tm TIME,
   tm_tz TIME WITH TIME ZONE,
   ts TIMESTAMP,
   ts_tz TIMESTAMP WITH TIME ZONE
);

INSERT INTO my_table VALUES (
   '2021-7-4', '6:30', '6:30 CST',
   '2021-12-25 7:00:01', '2021-12-25 7:00:01 CST'
);

     dt     |    tm    |    tm_tz    |
------------+----------+-------------+
 2021-07-04 | 06:30:00 | 06:30:00-06 |

         ts          |         ts_tz
---------------------+------------------------
 2021-12-25 07:00:01 | 2021-12-25 07:00:01-06
```

表 6-16 列出了 PostgreSQL 中常见的日期时间数据类型选项。

表 6-16. PostgreSQL 日期时间数据类型

| 数据类型 | 格式 | 范围 |
| --- | --- | --- |
| `DATE` | YYYY-MM-DD | 公元前 4713 年 到 公元 5874897 年 |
| `TIME` | hh:mm:ss | 00:00:00 到 24:00:00 |
| `TIME WITH TIME ZONE` | hh:mm:ss+tz | 00:00:00+1459 到 24:00:00–1459 |
| `TIMESTAMP` | YYYY-MM-DD hh:mm:ss | 公元前 4713 年 到 公元 294276 年 |
| `TIMESTAMP WITH TIME ZONE` | YYYY-MM-DD hh:mm:ss+tz | 公元前 4713 年 到 公元 294276 年 |

### SQL Server 日期时间数据类型

以下代码创建了六个不同的日期时间列：

```sql
CREATE TABLE my_table (
   dt DATE,
   tm TIME,
   dttm_sm SMALLDATETIME,
   dttm DATETIME,
   dttm2 DATETIME2,
   dttm_off DATETIMEOFFSET
);

INSERT INTO my_table VALUES (
   '2021-7-4', '6:30', '2021-12-25 7:00:01',
   '2021-12-25 7:00:01', '2021-12-25 7:00:01',
   '2021-12-25 7:00:01-06:00'
);

dt            tm
------------- ---------------------
2021-07-04    06:30:00.00000000

dttm_sm
-----------------------
2021-12-25 07:00:00

dttm
---------------------------
2021-12-25 07:00:01.000

dttm2
------------------------------
2021-12-25 07:00:01.0000000

dttm_off
-------------------------------------
2021-12-25 07:00:01.0000000 -06:00
```

表 6-17 列出了 SQL Server 中常见的日期时间数据类型选项。

表 6-17. SQL Server 日期时间数据类型

| 数据类型 | 格式 | 范围 |
| --- | --- | --- |
| `DATE` | YYYY-MM-DD | 0001-01-01 到 9999-12-31 |
| `TIME` | hh:mm:ss | 00:00:00.0000000 到 23:59:59.9999999 |
| `SMALLDATETIME` | YYYY-MM-DD hh:mm:ss | *日期*: 1900-01-01 到 2079-06-06 *时间*: 0:00:00 到 23:59:59 |
| `DATETIME` | YYYY-MM-DD hh:mm:ss | *日期*: 1753-01-01 到 9999-12-31 *时间*: 00:00:00 到 23:59:59.999 |
| `DATETIME2` | YYYY-MM-DD hh:mm:ss | *日期*: 0001-01-01 到 9999-12-31 *时间*: 00:00:00 到 23:59:59.9999999 |
| `DATETIMEOFFSET` | YYYY-MM-DD hh:mm:ss +hh:mm | 时区偏移范围从 –12:00 到 +14:00 |

### SQLite 日期时间数据类型

SQLite 没有专门的日期时间数据类型。相反，可以使用 `TEXT`、`REAL` 或 `INTEGER` 来存储日期时间值。

###### 注意

尽管 SQLite 中没有特定的日期时间数据类型，但包括 `DATE()`、`TIME()` 和 `DATETIME()` 在内的日期时间函数允许你在 SQLite 中处理日期和时间。

更多详情可以在第 7 章的日期时间函数部分找到。

以下代码展示了在 SQLite 中存储日期时间值的三种方式：

```sql
CREATE TABLE my_table (
   dt_text TEXT,
   dt_real REAL,
   dt_integer INTEGER
);

INSERT INTO my_table VALUES (
   '2021-12-25 7:00:01',
   '2021-12-25 7:00:01',
   '2021-12-25 7:00:01'
);

dt_text|dt_real
2021-12-25 7:00:01|2021-12-25 7:00:01

dt_integer
2021-12-25 7:00:01
```

表 6-18 列出了 SQLite 中的日期时间数据类型选项。

表 6-18. SQLite 日期时间数据类型

| 数据类型 | 描述 |
| --- | --- |
| `TEXT` | 以 *YYYY-MM-DD HH:MM:SS.SSS* 格式的字符串存储 |



| `REAL` | 以儒略日数存储，即自公元前 4714 年 11 月 24 日格林威治正午以来的天数 |

| `INTEGER` | 以 Unix 时间存储，即自 1970-01-01 00:00:00 UTC 以来的秒数 |

# 其他数据类型

SQL 中还有许多其他数据类型，包括特定于每个关系数据库管理系统（RDBMS）的类型。

其中一些属于现有数据类型类别，但能捕获更详细的数据，例如数值类型`MONEY`或日期时间类型`INTERVAL`。

另一些则捕获更复杂的数据，例如记录地球上特定位置的地理空间数据，或以 JSON/XML 格式存储的网络数据。

本节介绍两种额外的数据类型：布尔数据和来自外部文件的数据。

## 布尔数据

两个布尔值是`TRUE`和`FALSE`。它们不区分大小写，书写时不应加引号：

```
SELECT TRUE, True, FALSE, False;

+------+------+-------+-------+
|    1 |    1 |     0 |     0 |
+------+------+-------+-------+
```

### 布尔数据类型

`MySQL`、`PostgreSQL`和`SQLite`支持布尔数据类型。以下代码创建一个布尔列：

```
CREATE TABLE my_table (
   my_boolean_column BOOLEAN
);

INSERT INTO my_table VALUES
   (TRUE),
   (false),
   (1);

SELECT * FROM my_table;

+-------------------+
| my_boolean_column |
+-------------------+
|                 1 |
|                 0 |
|                 1 |
+-------------------+
```

`Oracle`和`SQL Server`没有布尔数据类型，但有变通方法：

*   在`Oracle`中，使用`CHAR(1)`数据类型存储值`'T'`和`'F'`，或使用`NUMBER(1)`数据类型存储值`1`和`0`。

*   在`SQL Server`中，使用`BIT`数据类型，它存储`1`、`0`和`NULL`值。

## 外部文件（图像、文档等）

如果您计划在数据列中包含图像（.jpg、.png 等）或文档（.doc、.pdf 等），有两种方法可以实现：存储文件链接（更常见）或将文件存储为二进制值。

方法 1：存储文件链接

如果您的文件每个都超过 1 MB，这通常是推荐的方法。作为参考，一张 iPhone 照片平均大小为几 MB。

文件将存储在数据库外部，从而减轻数据库负担，并通常能获得更好的性能。

存储文件链接的步骤：

1.  记录文件在文件系统上的路径名（`/Users/images/img_001.jpg`）。

2.  创建一个存储字符串的列，例如`VARCHAR(100)`。

3.  将路径名插入该列。

方法 2：将文件存储为二进制值

如果您的文件较小，这通常是推荐的方法。

文件将存储在数据库内部，这使得备份数据等操作更直接。

存储二进制值的步骤：

1.  将文件转换为二进制（如果您打开一个二进制文件，它看起来会像一串随机字符，例如`Z™⁄≈jhJcE Ät, ÷mfPfõrà`）。

2.  创建一个存储二进制值的列，例如`BLOB`。

3.  将二进制值插入该列。

### 二进制和十六进制值

二进制数据表示计算机解释的原始值。它通常以一种更紧凑、人类可读的形式显示，称为*十六进制*。

*   字符：`a`

*   等效二进制值：`01100001`

*   等效十六进制值：`61`

十六进制将 1 和 0 转换为包含 16 个符号（0-9 和 A-F）的数字系统。十六进制以`X`、`x`或`0x`开头：

```
SELECT X'AF12', x'AF12', 0xAF12;

+----------+----------+--------+
| 0xAF12   | 0xAF12   | 0xAF12 |
+----------+----------+--------+
```

`MySQL`支持所有三种格式。`PostgreSQL`支持前两种格式。`SQL Server`和`SQLite`支持第三种格式。

在`Oracle`中，虽然不能轻松显示十六进制值，但可以使用`TO_NUMBER`函数将十六进制值显示为数字：`SELECT TO_NUMBER('AF12', 'XXXX') FROM dual;`，其中`X`代表十六进制表示法。

### 二进制数据类型

以下代码创建一个二进制数据列：

```
CREATE TABLE my_table (
   my_binary_column BLOB
);

INSERT INTO my_table VALUES
   ('a'),
   ('aaa'),
   ('ae$ iou');

SELECT * FROM my_table;

+--------------------------------------+
| my_binary_column                     |
+--------------------------------------+
| 0x61                                 |
| 0x616161                             |
| 0x61652420696F75                     |
+--------------------------------------+
```

在`MySQL`、`Oracle`和`SQLite`中，最常见的二进制数据类型是`BLOB`。

在`PostgreSQL`中，使用`bytea`代替。

在`SQL Server`中，使用`VARBINARY`（例如`VARBINARY(100)`）代替。

###### 注意

在`Oracle`和`SQL Server`中，字符串`ae$ iou`不会自动识别为二进制值，需要先将其转换为二进制值，然后才能插入表中。

```
-- Oracle
SELECT RAWTOHEX('ae$ iou') FROM dual;

-- SQL Server
SELECT CONVERT(VARBINARY, 'ae$ iou');
```

表 6-19 列出了每个 RDBMS 的二进制数据类型选项。

表 6-19\. 二进制数据类型

| RDBMS | 数据类型 | 描述 | 输入范围 | 存储大小 |

| --- | --- | --- | --- | --- |

| MySQL | `BINARY` | 固定长度二进制字符串，值用 0 填充以达到精确大小 | 0 到 255 字节 | 可变 |

| `VARBINARY` | 可变长度二进制字符串 | 0 到 65,535 字节 | 可变 |

| `TINYBLOB` | 微型二进制大对象 | 无输入 | 255 字节 |

| `BLOB` | 二进制大对象 | 无输入 | 65,535 字节 |

| `MEDIUMBLOB` | 中型二进制大对象 | 无输入 | 16,777,215 字节 |

| `LARGEBLOB` | 大型二进制大对象 | 无输入 | 4,294,967,295 字节 |

| Oracle | `RAW` | 可变长度二进制字符串 | 1 到 32,767 字节 | 可变 |

| `LONG RAW` | 更大的`RAW` | 无输入 | 2 GB |

| `BLOB` | 更大的`LONG RAW` | 无输入 | 4 GB |

| PostgreSQL | `BYTEA` | 可变长度二进制字符串 | 无输入 | 1 或 4 字节加上实际二进制字符串 |

| SQL Server | `BINARY` | 固定长度二进制字符串，值用 0 填充以达到精确大小 | 1 到 8,000 字节 | 可变 |

| `VARBINARY` | 可变长度二进制字符串 | 1 到 8,000 字节，或`max` | 可变，或最大 2 GB |

| SQLite | `BLOB` | 二进制大对象 | 无输入 | 按输入原样存储 |

# 第 7 章\. 运算符和函数

*运算符*和*函数*用于在 SQL 语句中执行计算、比较和转换。本章提供了常用运算符和函数的代码示例。

以下查询突出了五个运算符（`+`、`=`、`OR`、`BETWEEN`、`AND`）和两个函数（`UPPER`、`YEAR`）：

```
 -- 员工加薪
SELECT name, pay_rate + 5 AS new_pay_rate
FROM employees
WHERE UPPER(title) = 'ANALYST'
      OR YEAR(start_date) BETWEEN 2016 AND 2018;
```

除了`SELECT`语句，运算符和函数也可以在`INSERT`、`UPDATE`和`DELETE`语句中使用。

本章包括一节关于运算符和五节关于函数：聚合函数、数值函数、字符串函数、日期时间函数和空值函数。

表 7-1 列出了常用运算符，表 7-2 列出了常用函数。

表 7-1\. 常用运算符

| 逻辑运算符 | 比较运算符（符号） | 比较运算符（关键字） | 数学运算符 |

| --- | --- | --- | --- |

| `AND``OR``NOT` | `=``!=,` `<>``<``<=``>``v=` | `BETWEEN``EXISTS``IN``IS NULL``LIKE` | `+``-``*``/``%` |

表 7-2\. 常用函数

| 聚合函数 | 数值函数 | 字符串函数 | 日期时间函数 | 空值函数 |



| --- | --- | --- | --- | --- |

| `COUNT()` `SUM()` `AVG()` `MIN()` `MAX()` | `ABS()` `SQRT()` `LOG()` `ROUND()` `CAST()` | `LENGTH()` `TRIM()` `CONCAT()` `SUBSTR()` `REGEXP()` | `CURRENT_DATE` `CURRENT_TIME` `DATEDIFF()` `EXTRACT()` `CONVERT()` | `COALESCE()` |

# 运算符

运算符可以是符号或关键字。它们可以执行计算（`+`）或比较（`BETWEEN`）。本节描述 SQL 中可用的运算符。

## 逻辑运算符

逻辑运算符用于修改条件，其结果为 `TRUE`、`FALSE` 或 `NULL`。代码块中的逻辑运算符（`NOT`、`AND`、`OR`）已加粗：

```sql
SELECT *
FROM employees
WHERE start_date IS NOT NULL
      AND (title = 'analyst' OR pay_rate < 25);
```

###### 提示

当使用 `AND` 和 `OR` 组合多个条件语句时，最好用括号 `()` 明确说明运算顺序。

表 7-3 列出了 SQL 中的逻辑运算符。

表 7-3. 逻辑运算符

| 运算符 | 描述 |
| --- | --- |
| AND | 如果两个条件都为 `TRUE`，则返回 `TRUE`。如果任一条件为 `FALSE`，则返回 `FALSE`。否则返回 `NULL`。 |
| OR | 如果任一条件为 `TRUE`，则返回 `TRUE`。如果两个条件都为 `FALSE`，则返回 `FALSE`。否则返回 `NULL`。 |
| NOT | 如果条件为 `FALSE`，则返回 `TRUE`。如果条件为 `TRUE`，则返回 `FALSE`。否则返回 `NULL`。 |

假设有一个名为 `name` 的列。表 7-4 展示了在条件语句中，不使用 `NOT` 和使用 `NOT` 时，该列中的值将如何被评估。

表 7-4. `NOT` 示例

| `name` | `name IN ('Henry', 'Harper')` | `name NOT IN ('Henry', 'Harper')` |
| --- | --- | --- |
| `Henry` | TRUE | FALSE |
| `Lily` | FALSE | TRUE |
| `NULL` | NULL | NULL |

假设有两个名为 `name` 和 `age` 的列。表 7-5 展示了在条件语句中，使用 `AND` 和使用 `OR` 时，这些列中的值将如何被评估。

表 7-5. `AND` 和 `OR` 示例

| `name` | `age` | `name = 'Henry'` | `age > 3` | `name = 'Henry' AND age > 3` | `name = 'Henry' OR age > 3` |
| --- | --- | --- | --- | --- | --- |
| `Henry` | 5 | TRUE | TRUE | TRUE | TRUE |
| `Henry` | 1 | TRUE | FALSE | FALSE | TRUE |
| `Lily` | 2 | FALSE | FALSE | FALSE | FALSE |
| `Henry` | `NULL` | TRUE | NULL | NULL | TRUE |
| `Lily` | `NULL` | FALSE | NULL | FALSE | NULL |

## 比较运算符

比较运算符用于谓词中。

代码块中的比较运算符（`IS NULL`、`=`、`BETWEEN`）已加粗：

```sql
SELECT *
FROM employees
WHERE start_date IS NOT NULL
      AND (title = 'analyst'
      OR pay_rate BETWEEN 15 AND 25);
```

表 7-6 列出了符号形式的比较运算符，表 7-7 列出了关键字形式的比较运算符。

表 7-6. 比较运算符（符号）

| 运算符 | 描述 |
| --- | --- |
| `=` | 测试是否相等 |
| `!=, <>` | 测试是否不相等 |
| `<` | 测试是否小于 |
| `<=` | 测试是否小于或等于 |
| `>` | 测试是否大于 |
| `>=` | 测试是否大于或等于 |

###### 注意

*MySQL* 还允许使用 `<=>`，这是一种空值安全的相等测试。

当使用 `=` 时，如果比较两个值且其中一个为 `NULL`，则结果为 `NULL`。

当使用 `<=>` 时，如果比较两个值且其中一个为 `NULL`，则结果为 `0`。如果两者都为 `NULL`，则结果为 `1`。

表 7-7. 比较运算符（关键字）

| 运算符 | 描述 |
| --- | --- |
| `BETWEEN` | 测试一个值是否在给定范围内 |
| `EXISTS` | 测试子查询中是否存在行 |
| `IN` | 测试一个值是否包含在值列表中 |
| `IS NULL` | 测试一个值是否为空 |
| `LIKE` | 测试一个值是否匹配简单模式 |

###### 注意

`LIKE` 运算符用于匹配简单模式，例如查找以字母 `A` 开头的文本。更多详情请参阅 `LIKE` 部分。

正则表达式用于匹配更复杂的模式，例如提取位于两个标点符号之间的任何文本。更多详情请参阅正则表达式部分。

每个关键字比较运算符将在以下各节中详细解释。

### BETWEEN

使用 `BETWEEN` 测试一个值是否落在某个范围内。`BETWEEN` 是 `>=` 和 `<=` 的组合。两个值中较小的一个应始终写在前面，并用 `AND` 运算符分隔。

查找所有年龄大于或等于 35 且小于或等于 44 的行：

```sql
SELECT *
FROM my_table
WHERE age BETWEEN 35 AND 44;
```

查找所有年龄小于 35 或大于 44 的行：

```sql
SELECT *
FROM my_table
WHERE age NOT BETWEEN 35 AND 44;
```

### EXISTS

使用 `EXISTS` 测试子查询是否返回结果。通常，子查询会引用另一个表。

以下查询返回同时也是客户的员工：

```sql
SELECT e.id, e.name
FROM employees e
WHERE EXISTS (SELECT *
              FROM customers c
              WHERE c.email = e.email);
```

以下查询返回从未购买过的客户：

```sql
SELECT c.id, c.name
FROM customers c
WHERE NOT EXISTS (SELECT *
                  FROM orders o
                  WHERE o.email = c.email);
```

### IN

使用 `IN` 测试一个值是否在值列表中。

以下查询返回几位员工的信息：

```sql
SELECT *
FROM employees
WHERE e.id IN (10001, 10032, 10057);
```

以下查询返回未休过假的员工：

```sql
SELECT e.id
FROM employees e
WHERE e.id NOT IN (SELECT v.emp_id
                   FROM vacations v);
```

###### 警告

当使用 `NOT IN` 时，如果子查询的列中（本例中为 `v.emp_id`）存在哪怕一个 `NULL` 值，子查询将永远不会返回 `TRUE`，这意味着不会返回任何行。

如果子查询的列中可能存在 `NULL` 值，最好使用 `NOT EXISTS`：

```sql
SELECT e.id
FROM employees e
WHERE NOT EXISTS (SELECT *
                  FROM vacations v
                  WHERE v.emp_id = e.id);
```

### IS NULL

使用 `IS NULL` 或 `IS NOT NULL` 测试一个值是否为空。

以下查询返回没有经理的员工：

```sql
SELECT *
FROM employees
WHERE manager IS NULL;
```

以下查询返回有经理的员工：

```sql
SELECT *
FROM employees
WHERE manager IS NOT NULL;
```

### LIKE

使用 `LIKE` 匹配简单模式。百分号（`%`）是一个通配符，表示一个或多个字符。

这是一个示例表：

```sql
SELECT * FROM my_table;

+------+--------------------+
| id   | txt                |
+------+--------------------+
|    1 | You are great.     |
|    2 | Thank you!         |
|    3 | Thinking of you.   |
|    4 | I'm 100% positive. |
+------+--------------------+
```

查找所有*包含* `you` 一词的行：

```sql
SELECT *
FROM my_table
WHERE txt LIKE '%you%';

-- MySQL, SQL Server 和 SQLite 结果
+------+------------------+
| id   | txt              |
+------+------------------+
|    1 | You are great.   |
|    2 | Thank you!       |
|    3 | Thinking of you. |
+------+------------------+

-- Oracle 和 PostgreSQL 结果
+------+------------------+
| id   | txt              |
+------+------------------+
|    2 | Thank you!       |
|    3 | Thinking of you. |
+------+------------------+
```

在 *MySQL*、*SQL Server* 和 *SQLite* 中，模式匹配不区分大小写。`You` 和 `you` 都会被 `'%you%'` 匹配到。

在 *Oracle* 和 *PostgreSQL* 中，模式匹配区分大小写。只有 `you` 会被 `'%you%'` 匹配到。

查找所有*以* `You` *开头*的行：



```
SELECT *
FROM my_table
WHERE txt LIKE 'You%';

+------+----------------+
| id   | txt            |
+------+----------------+
|    1 | You are great. |
+------+----------------+
```

使用 `NOT LIKE` 来返回不包含指定字符的行。

除了使用百分号（`%`）来匹配一个或多个字符外，你还可以使用下划线（`_`）来精确匹配一个字符。

###### 警告

由于 `%` 和 `_` 在与 `LIKE` 一起使用时具有特殊含义，如果你想搜索这些实际字符，就需要添加 `ESCAPE` 关键字。

以下代码查找所有包含 `%` 符号的行：

```
SELECT *
FROM my_table
WHERE txt LIKE '%!%%' ESCAPE '!';

+------+--------------------+
| id   | txt                |
+------+--------------------+
|    4 | I'm 100% positive. |
+------+--------------------+
```

在 `ESCAPE` 关键字之后，我们声明 `!` 为转义字符，因此当 `!` 放在 `%!%%` 中间的 `%` 前面时，`!%` 被解释为 `%`。

`LIKE` 在搜索特定字符串时很有用。对于更高级的模式搜索，你可以使用正则表达式，这将在本章后面的正则表达式部分介绍。

## 数学运算符

数学运算符是可以在 SQL 中使用的数学符号。代码块中的数学运算符（`/`）已加粗：

```
SELECT salary / 52 AS weekly_pay
FROM my_table;
```

表 7-8 列出了 SQL 中的数学运算符。

表 7-8. 数学运算符

| 运算符 | 描述 |
| --- | --- |
| `+` | 加法 |
| `-` | 减法 |
| `*` | 乘法 |
| `/` | 除法 |
| `%`（在 *Oracle* 中为 `MOD`） | 取模（求余） |

###### 注意

在 *PostgreSQL*、*SQL Server* 和 *SQLite* 中，整数除以整数的结果是整数：

```
SELECT 15/2;
7
```

如果你希望结果包含小数，可以除以一个小数或使用 `CAST` 函数：

```
SELECT 15/2.0;
7.5
```

```
-- PostgreSQL 和 SQL Server
SELECT CAST(15 AS DECIMAL) /
       CAST(2 AS DECIMAL);
       7.5
```

```
-- SQLite
SELECT CAST(15 AS REAL) /
       CAST(2 AS REAL);
7.5
```

其他数学运算符包括：

*   *位运算符*，如 `&`（与）、`|`（或）和 `^`（异或），用于处理位（0 和 1 值）。

*   *赋值运算符*，如 `+=`（加等于）和 `-=`（减等于），用于更新表中的值。

## 聚合函数

*聚合函数*对多行数据执行计算并产生单个值。表 7-9 列出了 SQL 中的五个基本聚合函数。

表 7-9. 基本聚合函数

| 函数 | 描述 |
| --- | --- |
| `COUNT()` | 计算值的数量 |
| `SUM()` | 计算列的总和 |
| `AVG()` | 计算列的平均值 |
| `MIN()` | 查找列的最小值 |
| `MAX()` | 查找列的最大值 |

聚合函数对列中的非空值应用计算。唯一的例外是 `COUNT(*)`，它计算*所有*行，包括空值。

你也可以使用 `ARRAY_AGG`、`GROUP_CONCAT`、`LISTAGG` 和 `STRING_AGG` 等函数将多行聚合为单个列表。更多详情可以在第 8 章的将行聚合为单个值或列表部分找到。

###### 注意

*Oracle* 支持额外的聚合函数，如中位数（`MEDIAN`）、众数（`STATS_MODE`）和标准差（`STDDEV`）。

聚合函数（在示例中加粗）位于查询的 `SELECT` 和 `HAVING` 子句中：

```
SELECT COUNT(*) AS total_rows,
       AVG(age) AS average_age
FROM my_table;

SELECT region, MIN(age), MAX(age)
FROM my_table
GROUP BY region
HAVING MIN(age) < 18;
```

###### 警告

如果你选择在 `SELECT` 语句中同时包含聚合列和非聚合列，你*必须*将所有非聚合列包含在 `GROUP BY` 子句中（在前面的示例中是 `region`）。

如果你不这样做，一些关系数据库管理系统（RDBMS）会抛出错误。其他 RDBMS（如 *SQLite*）则不会抛出错误并允许语句运行，即使返回的结果将是*不准确的*。最好仔细检查你的结果以确保它们合理。

# 数值函数

数值函数可以应用于具有数值数据类型的列。本节介绍 SQL 中常见的数值函数。

## 应用数学函数

SQL 中有多种类型的数学计算：

数学运算符

使用 `+`、`-`、`*`、`/` 和 `%` 等符号进行的计算

聚合函数

将整列数据汇总为单个值的计算，如 `COUNT`、`SUM`、`AVG`、`MIN` 和 `MAX`

数学函数

使用应用于每一行数据的关键字进行的计算，如 `SQRT`、`LOG` 等，列在表 7-10 中

###### 注意

*SQLite* 仅支持 `ABS` 函数。其他数学函数需要手动启用。更多详情可以在 [SQLite 网站](https://oreil.ly/0XwjB)的数学函数页面上找到。

表 7-10. 数学函数

| 类别 | 函数 | 描述 | 代码 | 结果 |
| --- | --- | --- | --- | --- |
| 正负值 | `ABS` | 绝对值 | `SELECT ABS(-5);` | 5 |
| | `SIGN` | 根据数字是负数、零还是正数返回 –1、0 或 1 | `SELECT SIGN(-5);` | –1 |
| 指数和对数 | `POWER` | *x* 的 *y* 次幂 | `SELECT POWER(5,2);` | 25 |
| | `SQRT` | 平方根 | `SELECT SQRT(25);` | 5 |
| | `EXP` | *e* (=2.71828) 的 *x* 次幂 | `SELECT EXP(2);` | 7.389 |
| | `LOG`（在 *SQL Server* 中为 `LOG(y,x)`） | 以 *x* 为底 *y* 的对数 | `SELECT LOG(2,10);` `SELECT LOG(10,2);` | 3.322 |
| | `LN`（在 *SQL Server* 中为 `LOG`） | 自然对数（以 *e* 为底） | `SELECT LN(10);` `SELECT LOG(10);` | 2.303 |
| | `LOG10`（在 *Oracle* 中为 `LOG(10,x)`） | 以 10 为底的对数 | `SELECT LOG10(100);` `SELECT LOG(10,100) FROM dual;` | 2 |
| 其他 | `MOD`（在 *SQL Server* 中为 `x%y`） | *x* / *y* 的余数 | `SELECT MOD(12,5);` `SELECT 12%5;` | 2 |
| | `PI`（在 *Oracle* 中不可用） | 圆周率的值 | `SELECT PI();` | 3.14159 |
| | `COS`、`SIN` 等 | 余弦、正弦和其他三角函数（输入以弧度为单位） | `SELECT COS(.78);` | 0.711 |

## 生成随机数

表 7-11 展示了如何在每个 RDBMS 中生成随机数。在某些情况下，你可以输入一个*种子*，以便每次生成的随机数相同。

表 7-11. 随机数生成器

| RDBMS | 代码 | 结果范围 |
| --- | --- | --- |
| MySQL, SQL Server | `SELECT RAND();` | 0 到 1 |
| | `-- 可选种子 SELECT RAND(22);` | |
| Oracle | `SELECT DBMS_RANDOM.VALUE FROM dual;` | 0 到 1 |
| | `SELECT DBMS_RANDOM.RANDOM FROM dual;` | –2E31 到 +2E31 |
| PostgreSQL | `SELECT RANDOM();` | 0 到 1 |
| SQLite | `SELECT RANDOM();` | –9E18 到 +9E18 |

随机数函数有时用于返回表中的几行随机数据。虽然这不是最有效的查询（因为必须对表进行排序），但它是一个快速的变通方法：

```
-- 返回 5 行随机数据
SELECT *
FROM my_table
ORDER BY RANDOM()
LIMIT 5;
```

*Oracle* 和 *SQL Server* 允许你随机采样表：

```
-- 在 Oracle 中返回随机 20% 的行
SELECT *
FROM my_table
SAMPLE(20);

-- 在 SQL Server 中返回随机 100 行
SELECT *
FROM my_table
TABLESAMPLE(100 ROWS);
```

## 四舍五入和截断数字

表 7-12 展示了在每个 RDBMS 中对数字进行四舍五入的各种方法。

表 7-12. 四舍五入选项

| 函数 | 描述 | 代码 | 输出 |
| --- | --- | --- | --- |



| `CEIL`（`SQL Server` 中为 `CEILING`） | 向上取整至最接近的整数 | `SELECT CEIL(98.7654);` `SELECT CEILING(98.7654);` | 99 |

| `FLOOR` | 向下取整至最接近的整数 | `SELECT FLOOR(98.7654);` | 98 |

| `ROUND` | 四舍五入到指定的小数位数，默认为 0 位小数 | `SELECT ROUND(98.7654,2);` | 98.77 |

| `TRUNC`（`MySQL` 中为 `TRUNCATE`；`SQL Server` 中为 `ROUND(x,y,1)`） | 截断到指定的小数位数，默认为 0 位小数 | `SELECT TRUNC(98.7654,2);` `SELECT TRUNCATE(98.7654,2);` `SELECT ROUND(98.7654,2,1);` | 98.76 |

###### 注意

`SQLite` 仅支持 `ROUND` 函数。其他舍入选项需要手动启用。更多详情请参阅 [SQLite 网站](https://oreil.ly/rF2Rt) 上的数学函数页面。

## 将数据转换为数值数据类型

`CAST` 函数用于在各种数据类型之间进行转换，常用于数值数据。

在以下示例中，我们希望将一个字符串列与一个数值列进行比较。

这是一个包含字符串列的表：

```
+------+---------+
| id   | str_col |
+------+---------+
|    1 | 1.33    |
|    2 | 5.5     |
|    3 | 7.8     |
+------+---------+
```

尝试将字符串列与数值进行比较：

```
SELECT *
FROM my_table
WHERE str_col > 3;

-- MySQL、Oracle 和 SQLite 的结果
+------+---------+
| id   | str_col |
+------+---------+
|    2 | 5.5     |
|    3 | 7.8     |
+------+---------+

-- PostgreSQL 和 SQL Server 的结果
Error
```

###### 注意

在 `MySQL`、`Oracle` 和 `SQLite` 中，查询返回正确结果，因为当引入 `>` 运算符时，字符串列被识别为数值列。

在 `PostgreSQL` 和 `SQL Server` 中，你必须显式地将字符串列 `CAST` 为数值列。

将字符串列转换为十进制列以与数字进行比较：

```
SELECT *
FROM my_table
WHERE CAST(str_col AS DECIMAL) > 3;

 id | str_col
----+---------
  2 | 5.5
  3 | 7.8
```

###### 注意

使用 `CAST` 不会永久更改列的数据类型；它仅在查询期间有效。要永久更改列的数据类型，你可以 修改表。

# 字符串函数

字符串函数可应用于具有 字符串数据类型 的列。本节介绍 SQL 中常见的字符串操作。

## 查找字符串的长度

使用 `LENGTH` 函数。

在 `SELECT` 子句中：

```
SELECT LENGTH(name)
FROM my_table;
```

在 `WHERE` 子句中：

```
SELECT *
FROM my_table
WHERE LENGTH(name) < 10;
```

在 `SQL Server` 中，使用 `LEN` 代替 `LENGTH`。

###### 注意

大多数关系数据库管理系统在计算字符串长度时会排除尾随空格，而 `Oracle` 会包含它们。

示例字符串：`'Al   '`

长度：2

在 Oracle 中的长度：5

要在 Oracle 中排除尾随空格，请使用 `TRIM` 函数：

```
SELECT LENGTH(TRIM(name))
FROM my_table;
```

## 更改字符串的大小写

使用 `UPPER` 或 `LOWER` 函数。

`UPPER`：

```
SELECT UPPER(type)
FROM my_table;
```

`LOWER`：

```
SELECT *
FROM my_table
WHERE LOWER(type) = 'public';
```

`Oracle` 和 `PostgreSQL` 还有 `INITCAP(`*`string`*`)`，用于将字符串中每个单词的首字母大写，其余字母小写。

## 修剪字符串周围不需要的字符

使用 `TRIM` 函数删除字符串值前后不需要的字符。下表包含几个我们希望删除的字符：

```
SELECT * FROM my_table;

+----------------+
| color          |
+----------------+
| !!red          |
|  .orange!      |
|    ..yellow..  |
+----------------+
```

### 删除字符串周围的空格

默认情况下，`TRIM` 会删除字符串左右两侧的空格：

```
SELECT TRIM(color) AS color_clean
FROM my_table;

+-------------+
| color_clean |
+-------------+
| !!red       |
| .orange!    |
| ..yellow..  |
+-------------+
```

### 删除字符串周围的其他字符

你可以指定除单个空格外要删除的其他字符。以下代码删除字符串周围的感叹号：

```
SELECT TRIM('!' FROM color) AS color_clean
FROM my_table;

+-----------------+
| color_clean     |
+-----------------+
| red             |
|  .orange        |
|    ..yellow..   |
+-----------------+
```

在 `SQLite` 中，使用 `TRIM(color, '!')` 代替。

### 从字符串的左侧或右侧删除字符

有两种选项可以删除字符串任一侧的字符。

选项 1：`TRIM(LEADING .. )` 和 `TRIM(TRAILING .. )`

在 `MySQL`、`Oracle` 和 `PostgreSQL` 中，你可以分别使用 `TRIM(LEADING ..)` 和 `TRIM(TRAILING ..)` 从字符串的左侧或右侧删除字符。以下代码从字符串开头删除感叹号：

```
 SELECT TRIM(LEADING '!' FROM color) AS color_clean
FROM my_table;

+----------------+
| color_clean    |
+----------------+
| red            |
|  .orange!      |
|    ..yellow..  |
+----------------+
```

选项 2：`LTRIM` 和 `RTRIM`

使用关键字 `LTRIM` 和 `RTRIM` 分别从字符串的左侧或右侧删除字符。

在 `Oracle`、`PostgreSQL` 和 `SQLite` 中，所有不需要的字符都可以列在单个字符串中。以下代码从字符串开头删除句点、感叹号和空格：

```
 SELECT LTRIM(color, '.! ') AS color_clean
FROM my_table;

+-------------+
| color_clean |
+-------------+
| red         |
| orange!     |
| yellow..    |
+-------------+
```

在 `MySQL` 和 `SQL Server` 中，只能使用 `LTRIM(color)` 或 `RTRIM(color)` 删除空白字符。

## 连接字符串

使用 `CONCAT` 函数或连接运算符（`||`）。

```
-- MySQL、PostgreSQL 和 SQL Server
SELECT CONCAT(id, '_', name) AS id_name
FROM my_table;

-- Oracle、PostgreSQL 和 SQLite
SELECT id || '_' || name AS id_name
FROM my_table;

+-----------+
| id_name   |
+-----------+
| 1_Boots   |
| 2_Pumpkin |
| 3_Tiger   |
+-----------+
```

## 在字符串中搜索文本

有两种方法可以在字符串中搜索文本。

方法 1：文本是否出现在字符串中？

使用 `LIKE` 运算符确定文本是否出现在字符串中。使用以下查询，将仅返回包含文本 `some` 的行：

```
SELECT *
FROM my_table
WHERE my_text LIKE '%some%';
```

更多详情请参阅本章前面的 `LIKE` 部分。

方法 2：文本在字符串中的什么位置？

使用 `INSTR`/`POSITION`/`CHARINDEX` 函数确定文本在字符串中的位置。

表 7-13 列出了每个关系数据库管理系统中位置函数所需的参数。

表 7-13\. 查找字符串中文本位置的函数

| 关系数据库管理系统 | 代码格式 |

| --- | --- |

| MySQL | `INSTR(`*`string`*`,` *`substring`*`)` `LOCATE(`*`substring`*`,` *`string`*`,` *`position`*`)` |

| Oracle | `INSTR(`*`string`*`,` *`substring`*`,` *`position`*`,` *`occurrence`*`)` |

| PostgreSQL | `POSITION(`*`substring`* `IN` *`string`*`)` `STRPOS(`*`string`*`,` *`substring`*`)` |

| SQL Server | `CHARINDEX(`*`substring`*`,` *`string`*`,` *`position`*`)` |

| SQLite | `INSTR(`*`string`*`,` *`substring`*`)` |

输入参数为：

*   *string*（*必需*）：你正在搜索的字符串（即 `VARCHAR` 列的名称）

*   *substring*（*必需*）：你正在搜索的字符串（即一个字符、一个单词等）

*   *position*（*可选*）：搜索的起始位置。默认从第一个字符（1）开始。如果 *position* 为负数，则从字符串末尾开始搜索。

*   *occurrence*（*可选*）：子字符串在字符串中出现的第几次（第一次/第二次/第三次等）。默认为第一次出现（1）。

这是一个示例表：



# 字符串操作

## 查找子字符串

```
+------------------------------+
| my_text                      |
+------------------------------+
| Here is some text.           |
| And some numbers - 1 2 3 4 5 |
| And some punctuation! :)     |
+------------------------------+
```

在字符串`my_text`中查找子字符串`some`的位置：

```
SELECT INSTR(my_text, 'some') AS some_location
FROM my_table;

+---------------+
| some_location |
+---------------+
|             9 |
|             5 |
|             5 |
+---------------+
```

> **注意**
> 在`Oracle`中，也可以使用正则表达式`REGEXP_INSTR`来搜索子字符串。更多详情请参阅 Oracle 中的正则表达式部分。

## 提取字符串的一部分

使用`SUBSTR`或`SUBSTRING`函数。不同关系数据库管理系统（RDBMS）的函数名和输入参数有所不同：

```
-- MySQL, Oracle, PostgreSQL, and SQLite
SUBSTR(string, start, length)

-- MySQL
SUBSTR(string FROM start FOR length)

-- MySQL, PostgreSQL, and SQL Server
SUBSTRING(string, start, length)

-- MySQL and PostgreSQL
SUBSTRING(string FROM start FOR length)
```

输入参数说明：

*   `string`（*必需*）：要搜索的字符串（即`VARCHAR`列的名称）。

*   `start`（*必需*）：搜索的起始位置。如果`start`设置为`1`，搜索将从第一个字符开始；`2`表示从第二个字符开始，以此类推。如果`start`设置为`0`，则被视为`1`。如果`start`为负数，搜索将从最后一个字符开始。

*   `length`（*可选*）：返回字符串的长度。如果省略`length`，则返回从`start`到字符串末尾的所有字符。在`SQL Server`中，`length`是必需的。以下是一个示例表：

```
+------------------------------+
| my_text                      |
+------------------------------+
| Here is some text.           |
| And some numbers - 1 2 3 4 5 |
| And some punctuation! :)     |
+------------------------------+
```

提取子字符串：

```
SELECT SUBSTR(my_text, 14, 8) AS sub_str
FROM my_table;

+----------+
| sub_str  |
+----------+
| text.    |
| ers - 1  |
| tuation! |
+----------+
```

> **注意**
> 在`Oracle`中，也可以使用正则表达式`REGEXP_SUBSTR`来提取子字符串。更多详情请参阅 Oracle 中的正则表达式部分。

## 替换字符串中的文本

使用`REPLACE`函数。请注意函数输入参数的顺序：

```
REPLACE(string, old_string, new_string)
```

以下是一个示例表：

```
+------------------------------+
| my_text                      |
+------------------------------+
| Here is some text.           |
| And some numbers - 1 2 3 4 5 |
| And some punctuation! :)     |
+------------------------------+
```

将单词`some`替换为`the`：

```
SELECT REPLACE(my_text, 'some', 'the')
       AS new_text
FROM my_table;

+-----------------------------+
| new_text                    |
+-----------------------------+
| Here is the text.           |
| And the numbers - 1 2 3 4 5 |
| And the punctuation! :)     |
+-----------------------------+
```

> **注意**
> 在`Oracle`和`PostgreSQL`中，也可以使用正则表达式`REGEXP_REPLACE`来替换字符串。更多详情请参阅 Oracle 中的正则表达式和 PostgreSQL 中的正则表达式部分。

## 从字符串中删除文本

可以使用`REPLACE`函数，但将替换值指定为空字符串。

将单词`some`替换为空字符串：

```
SELECT REPLACE(my_text, 'some ', '')
       AS new_text
FROM my_table;

+-------------------------+
| new_text                |
+-------------------------+
| Here is text.           |
| And numbers - 1 2 3 4 5 |
| And punctuation! :)     |
+-------------------------+
```

## 使用正则表达式

*正则表达式*允许你匹配复杂的模式。例如，查找所有恰好有五个字母的单词，或查找所有以大写字母开头的单词。

假设你有以下塔可调味料的配方：

```
- 1 tablespoon chili powder
- .5 tablespoon ground cumin
- .5 teaspoon paprika
- .25 teaspoon garlic powder
- .25 teaspoon onion powder
- .25 teaspoon crushed red pepper flakes
- .25 teaspoon dried oregano
```

你想排除数量，只保留配料列表。为此，你可以编写一个正则表达式来提取`spoon`一词之后的所有文本。

正则表达式如下：

```
(?<=spoon ).*$
```

结果如下：

```
chili powder
ground cumin
paprika
garlic powder
onion powder
crushed red pepper flakes
dried oregano
```

正则表达式遍历了所有文本，并提取了夹在`spoon`一词和行尾之间的任何文本。

关于正则表达式的几点说明：

*   正则表达式语法并不直观。使用在线工具（如[Regex101](https://regex101.com)）来分解正则表达式每个部分的含义会很有帮助。

*   正则表达式并非 SQL 专用。它们可以在许多编程语言和文本编辑器中使用。

*   [RegexOne](https://regexone.com)提供了一个快速入门教程。你也可以参考 Thomas Nield 的 O'Reilly 文章，["正则表达式简介"](https://oreil.ly/1jJQk)。

> **提示**
> 与其记忆正则表达式语法，我建议查找现有的正则表达式，并根据需要进行修改。
>
> 对于前面的正则表达式，我搜索了“regular expression text after string”。
>
> 第二个 Google 搜索结果让我找到了`(?<=WORD).*$`。我使用[Regex101](https://regex101.com)来理解正则表达式的每个部分，最后将`WORD`替换为`spoon`。

正则表达式函数在不同 RDBMS 中差异很大，因此每个 RDBMS 都有单独的部分。SQLite 默认不支持正则表达式，但可以实现。更多详情请参阅[SQLite 文档](https://oreil.ly/gmxS6)。

### MySQL 中的正则表达式

使用`REGEXP`在字符串中查找正则表达式模式。

以下是一个示例表：

```
+----------------------------+-------------+
| title                      | city        |
+----------------------------+-------------+
| 10 Things I Hate About You | Seattle     |
| 22 Jump Street             | New Orleans |
| The Blues Brothers         | Chicago     |
| Ferris Bueller's Day Off   | Chi         |
+----------------------------+-------------+
```

查找芝加哥的所有变体拼写：

```
SELECT *
FROM movies
WHERE city REGEXP '(Chicago|CHI|Chitown)';

+--------------------------+---------+
| title                    | city    |
+--------------------------+---------+
| The Blues Brothers       | Chicago |
| Ferris Bueller's Day Off | Chi     |
+--------------------------+---------+
```

MySQL 的正则表达式对字符字符串不区分大小写；`CHI`和`Chi`被视为等效。

查找标题中包含数字的所有电影：

```
SELECT *
FROM movies
WHERE title REGEXP '\\d';

+----------------------------+-------------+
| title                      | city        |
+----------------------------+-------------+
| 10 Things I Hate About You | Seattle     |
| 22 Jump Street             | New Orleans |
+----------------------------+-------------+
```

在 MySQL 中，正则表达式中的任何单个反斜杠（`\d` = 任何数字）都需要更改为双反斜杠。

### Oracle 中的正则表达式

Oracle 支持多种正则表达式函数，包括：

*   `REGEXP_LIKE`：在文本中匹配正则表达式模式。

*   `REGEXP_COUNT`：计算模式在文本中出现的次数。

*   `REGEXP_INSTR`：定位模式在文本中出现的位置。



# 正则表达式

`REGEXP_SUBSTR` 返回文本中与模式匹配的子字符串。

`REGEXP_REPLACE` 将与模式匹配的子字符串替换为其他文本。

以下是一个示例表：

```
 TITLE                        CITY
---------------------------- -------------
 10 Things I Hate About You   Seattle
 22 Jump Street               New Orleans
 The Blues Brothers           Chicago
 Ferris Bueller's Day Off     Chi
```

查找标题中包含数字的所有电影：

```
SELECT *
FROM movies
WHERE REGEXP_LIKE(title, '\d');

 TITLE                        CITY
---------------------------- -------------
 10 Things I Hate About You   Seattle
 22 Jump Street               New Orleans
```

###### 注意

以下表达式是等效的：

```
REGEXP_LIKE(title, \d)
REGEXP_LIKE(title, [0-9])
REGEXP_LIKE(title, [[:digit:]])
```

第三种选项使用 [POSIX](https://oreil.ly/G3Tkw) 正则表达式语法，Oracle 支持该语法。

统计标题中大写字母的数量：

```
SELECT title, REGEXP_COUNT(title, '[A-Z]')
       AS num_caps
FROM movies;

 TITLE                        NUM_CAPS
---------------------------- ----------
 10 Things I Hate About You          5
 22 Jump Street                      2
 The Blues Brothers                  3
 Ferris Bueller's Day Off            4
```

查找标题中第一个元音字母的位置：

```
SELECT title, REGEXP_INSTR(title, '[aeiou]')
       AS first_vowel
FROM movies;

 TITLE                        FIRST_VOWEL
---------------------------- -------------
 10 Things I Hate About You             6
 22 Jump Street                         5
 The Blues Brothers                     3
 Ferris Bueller's Day Off               2
```

返回标题中的所有数字：

```
SELECT title, REGEXP_SUBSTR(title, '[0-9]+')
       AS nums
FROM movies
WHERE REGEXP_SUBSTR(title, '[0‐9]+') IS NOT NULL;

 TITLE                        NUMS
---------------------------- ------
 10 Things I Hate About You     10
 22 Jump Street                 22
```

将标题中的所有数字替换为数字 `100`：

```
SELECT REGEXP_REPLACE(title, '[0-9]+', '100')
       AS one_hundred_title
FROM movies;

 ONE_HUNDRED_TITLE
-----------------------------
 100 Things I Hate About You
 100 Jump Street
```

###### 注意

更多关于 Oracle 中正则表达式的细节和示例，请参阅 Jonathan Gennick 和 Peter Linsley（O’Reilly）所著的 [*Oracle 正则表达式袖珍指南*](https://oreil.ly/5As3T)。

## PostgreSQL 中的正则表达式

使用 `SIMILAR TO` 或 `~` 在字符串中查找正则表达式模式。

以下是一个示例表：

```
 title            |    city
----------------------------+-------------
 10 Things I Hate About You | Seattle
 22 Jump Street             | New Orleans
 The Blues Brothers         | Chicago
 Ferris Bueller's Day Off   | Chi
```

查找芝加哥的所有变体拼写：

```
SELECT *
FROM movies
WHERE city SIMILAR TO '(Chicago|CHI|Chi|Chitown)';

          title           |  city
--------------------------+---------
 The Blues Brothers       | Chicago
 Ferris Bueller's Day Off | Chi
```

PostgreSQL 的正则表达式对字符字符串区分大小写；`CHI` 和 `Chi` 被视为不同的值。

以下示例使用 `~` 代替 `SIMILAR TO`。

查找标题中包含数字的所有电影：

```
SELECT *
FROM movies
WHERE title ~ '\d';

+----------------------------+-------------+
| title                      | city        |
+----------------------------+-------------+
| 10 Things I Hate About You | Seattle     |
| 22 Jump Street             | New Orleans |
+----------------------------+-------------+
```

PostgreSQL 还支持 `REGEXP_REPLACE`，它允许你替换字符串中与特定模式匹配的字符。

将标题中的所有数字替换为数字 `100`：

```
SELECT REGEXP_REPLACE(title, '\d+', '100')
FROM movies;

regexp_replace
-----------------------------
100 Things I Hate About You
100 Jump Street
The Blues Brothers
Ferris Bueller's Day Off
```

正则表达式 `\d` 等效于 `[0-9]` 和 `[[:digit::]]`。

## SQL Server 中的正则表达式

SQL Server 通过其 `LIKE` 关键字支持非常有限的正则表达式。

以下是一个示例表：

```
 title                        city
---------------------------- -------------
 10 Things I Hate About You   Seattle
 22 Jump Street               New Orleans
 The Blues Brothers           Chicago
 Ferris Bueller's Day Off     Chi
```

SQL Server 使用略有不同的正则表达式语法风格，详细信息请参阅 [Microsoft 文档](https://oreil.ly/QANyP)。

查找标题中包含数字的所有电影：

```
SELECT *
FROM movies
WHERE title LIKE '%[0-9]%';
```

```
 title                        city
---------------------------- -------------
 10 Things I Hate About You   Seattle
 22 Jump Street               New Orleans
```

## 将数据转换为字符串数据类型

当字符串函数应用于非字符串数据类型时，即使存在数据类型不匹配，通常也不会有问题。

以下表有一个名为 `numbers` 的数值列：

```
+---------+
| numbers |
+---------+
| 1.33    |
| 2.5     |
| 3.777   |
+---------+
```

当字符串函数 `LENGTH`（或 *SQL Server* 中的 `LEN`）应用于数值列时，该语句在大多数关系数据库管理系统中执行时不会出错：

```
SELECT LENGTH(numbers) AS len_num
FROM my_table;

-- MySQL、Oracle、SQL Server 和 SQLite 的结果
+---------+
| len_num |
+---------+
|       4 |
|       3 |
|       5 |
+---------+

-- PostgreSQL 的结果
Error
```

在 *PostgreSQL* 中，你必须显式地将数值列 `CAST` 为字符串列：

```
SELECT LENGTH(CAST(numbers AS CHAR(5))) AS len_num
FROM my_table;

 len_num
---------
       4
       3
       5
```

###### 注意

使用 `CAST` 不会永久更改列的数据类型——它仅在查询期间有效。要永久更改列的数据类型，你可以 修改表。

# 日期时间函数

日期时间函数可以应用于具有 日期时间数据类型 的列。本节介绍 SQL 中常见的日期时间函数。

## 返回当前日期或时间

以下语句返回当前日期、当前时间和当前日期时间：

```
-- MySQL、PostgreSQL 和 SQLite
SELECT CURRENT_DATE;
SELECT CURRENT_TIME;
SELECT CURRENT_TIMESTAMP;

-- Oracle
SELECT CURRENT_DATE FROM dual;
SELECT CAST(CURRENT_TIMESTAMP AS TIME) FROM dual;
SELECT CURRENT_TIMESTAMP FROM dual;

-- SQL Server
SELECT CAST(CURRENT_TIMESTAMP AS DATE);
SELECT CAST(CURRENT_TIMESTAMP AS TIME);
SELECT CURRENT_TIMESTAMP;
```

还有许多其他等效函数，包括 *MySQL* 中的 `CURDATE()`、*SQL Server* 中的 `GETDATE()` 等。

以下三种情况展示了这些函数在实践中的使用方式。

显示当前时间：

```
SELECT CURRENT_TIME;

+--------------+
| current_time |
+--------------+
| 20:53:35     |
+--------------+
```

创建一个标记创建日期和时间的表：

```
CREATE TABLE my_table
       (id INT,
       creation_datetime TIMESTAMP DEFAULT
                         CURRENT_TIMESTAMP);

INSERT INTO my_table (id)
       VALUES (1), (2), (3);

+------+---------------------+
| id   | creation_datetime   |
+------+---------------------+
|    1 | 2021-02-15 20:57:12 |
|    2 | 2021-02-15 20:57:12 |
|    3 | 2021-02-15 20:57:12 |
+------+---------------------+
```

查找某个日期之前的所有数据行：

```
SELECT *
FROM   my_table
WHERE  creation_datetime < CURRENT_DATE;

+------+---------------------+
| id   | creation_datetime   |
+------+---------------------+
|    1 | 2021-01-15 10:47:02 |
|    2 | 2021-01-15 10:47:02 |
|    3 | 2021-01-15 10:47:02 |
+------+---------------------+
```

## 添加或减去日期或时间间隔



你可以对日期和时间值进行各种时间间隔（年、月、日、时、分、秒等）的加减运算。

表 7-14 列出了减去一天的方法。

表 7-14. 返回昨天的日期

| 关系数据库管理系统 | 代码 |
| --- | --- |
| MySQL | `SELECT CURRENT_DATE - INTERVAL 1 DAY;` `SELECT SUBDATE(CURRENT_DATE, 1);` `SELECT DATE_SUB(CURRENT_DATE, INTERVAL 1 DAY);` |
| Oracle | `SELECT CURRENT_DATE - INTERVAL '1' DAY FROM dual;` |
| PostgreSQL | `SELECT CAST(CURRENT_DATE - INTERVAL '1 day' AS DATE);` |
| SQL Server | `SELECT CAST(CURRENT_TIMESTAMP - 1 AS DATE);` `SELECT DATEADD(DAY, -1, CAST( CURRENT_TIMESTAMP AS DATE));` |
| SQLite | `SELECT DATE(CURRENT_DATE, '-1 day');` |

表 7-15 列出了加上三小时的方法。

表 7-15. 返回三小时后的日期和时间

| 关系数据库管理系统 | 代码 |
| --- | --- |
| MySQL | `SELECT CURRENT_TIMESTAMP + INTERVAL 3 HOUR;` `SELECT ADDDATE(CURRENT_TIMESTAMP, INTERVAL 3 HOUR);` `SELECT DATE_ADD(CURRENT_TIMESTAMP, INTERVAL 3 HOUR);` |
| Oracle | `SELECT CURRENT_TIMESTAMP + INTERVAL '3' HOUR FROM dual;` |
| PostgreSQL | `SELECT CURRENT_TIMESTAMP + INTERVAL '3 hours';` |
| SQL Server | `SELECT DATEADD(HOUR, 3, CURRENT_TIMESTAMP);` |
| SQLite | `SELECT DATETIME(CURRENT_TIMESTAMP, '+3 hours');` |

## 查找两个日期或时间之间的差异

你可以计算两个日期、时间或日期时间值之间以各种时间间隔（年、月、日、时、分、秒等）表示的差异。

### 查找日期差异

给定一个开始日期和结束日期，表 7-16 列出了查找两个日期之间天数的方法。

这是一个示例表：

```
+------------+------------+
| start_date | end_date   |
+------------+------------+
| 2016-10-10 | 2020-11-11 |
| 2019-03-03 | 2021-04-04 |
+------------+------------+
```

表 7-16. 两个日期之间的天数

| 关系数据库管理系统 | 代码 |
| --- | --- |
| MySQL | `SELECT DATEDIFF(end_date, start_date) AS day_diff FROM my_table;` |
| Oracle | `SELECT (end_date - start_date) AS day_diff FROM my_table;` |
| PostgreSQL | `SELECT AGE(end_date, start_date) AS day_diff FROM my_table;` |
| SQL Server | `SELECT DATEDIFF(day, start_date, end_date) AS day_diff FROM my_table;` |
| SQLite | `SELECT (julianday(end_date) - julianday(start_date)) AS day_diff FROM my_table;` |

运行表中的代码后，结果如下：

```
-- MySQL, Oracle, SQL Server, and SQLite
+----------+
| day_diff |
+----------+
|     1493 |
|      763 |
+----------+

-- PostgreSQL

       day_diff
---------------------
 4 years 1 mon 1 day
 2 years 1 mon 1 day
```

### 查找时间差异

给定一个开始时间和结束时间，表 7-17 列出了查找两个时间之间秒数的方法。

这是一个示例表：

```
+------------+----------+
| start_time | end_time |
+------------+----------+
| 10:30:00   | 11:30:00 |
| 14:50:32   | 15:22:45 |
+------------+----------+
```

表 7-17. 两个时间之间的秒数

| 关系数据库管理系统 | 代码 |
| --- | --- |
| MySQL | `SELECT TIMEDIFF(end_time, start_time) AS time_diff FROM my_table;` |
| Oracle | 无时间数据类型 |
| PostgreSQL | `SELECT EXTRACT(epoch from end_time - start_time) AS time_diff FROM my_table;` |
| SQL Server | `SELECT DATEDIFF(second, start_time, end_time) AS time_diff FROM my_table;` |
| SQLite | `SELECT (strftime('%s',end_time) - strftime('%s',start_time)) AS time_diff FROM my_table;` |

运行表中的代码后，结果如下：

```
 -- MySQL
+-----------+
| time_diff |
+-----------+
| 01:00:00  |
| 00:32:13  |
+-----------+
```

```
-- PostgreSQL, SQL Server, and SQLite

 time_diff
-----------
 3600
 1933 
```

### 查找日期时间差异

给定一个开始日期时间和结束日期时间，表 7-18 列出了查找两个日期时间之间小时数的方法。

这是一个示例表：

```
+---------------------+---------------------+
| start_dt            | end_dt              |
+---------------------+---------------------+
| 2016-10-10 10:30:00 | 2020-11-11 11:30:00 |
| 2019-03-03 14:50:32 | 2021-04-04 15:22:45 |
+---------------------+---------------------+
```

表 7-18. 两个日期时间之间的小时数

| 关系数据库管理系统 | 代码 |
| --- | --- |
| MySQL | `SELECT TIMESTAMPDIFF(hour, start_dt, end_dt) AS hour_diff FROM my_table;` |
| Oracle | `SELECT (end_dt - start_dt) AS hour_diff FROM my_table;` |
| PostgreSQL | `SELECT AGE(end_dt, start_dt) AS hour_diff FROM my_table;` |
| SQL Server | `SELECT DATEDIFF(hour, start_dt, end_dt) AS hour_diff FROM my_table;` |
| SQLite | `SELECT ((julianday(end_dt) - julianday(start_dt))*24) AS hour_diff FROM my_table;` |

运行表中的代码后，结果如下：

```
-- MySQL, SQL Server, and SQLite
+-----------+
| hour_diff |
+-----------+
|     35833 |
|     18312 |
+-----------+

-- Oracle

 HOUR_DIFF
---------------------------
 +000001493 01:00:00.000000
 +000000763 00:32:13.000000

-- PostgreSQL

           hour_diff
------------------------------
 4 years 1 mon 1 day 01:00:00
 2 years 1 mon 1 day 00:32:13
```

###### 注意

`PostgreSQL` 的结果较长：

```
SELECT AGE(end_dt, start_dt)
FROM my_table;

             age
------------------------------
 4 years 1 mon 1 day 01:00:00
 2 years 1 mon 1 day 00:32:13
```

使用 `EXTRACT` 函数仅提取 `year` 字段。

```
 SELECT EXTRACT(year FROM
               AGE(end_dt, start_dt))
FROM my_table;

 date_part
-----------
        4
        2
```

## 提取日期或时间的一部分

有多种方法可以从日期或时间值中提取时间单位（月、时等）。表 7-19 展示了如何提取月份时间单位。

表 7-19. 从日期中提取月份

| 关系数据库管理系统 | 代码 |
| --- | --- |
| MySQL | `SELECT EXTRACT(month FROM CURRENT_DATE);` `SELECT MONTH(CURRENT_DATE);` |
| Oracle | `SELECT EXTRACT(month FROM CURRENT_DATE) FROM dual;` |
| PostgreSQL | `SELECT EXTRACT(month FROM CURRENT_DATE);` `SELECT DATE_PART('month', CURRENT_DATE);` |
| SQL Server | `SELECT DATEPART(month, CURRENT_TIMESTAMP);` `SELECT MONTH(CURRENT_TIMESTAMP);` |
| SQLite | `SELECT strftime('%m', CURRENT_DATE);` |

`MySQL` 和 `SQL Server` 都支持特定于时间单位的函数，如 `MONTH()`，如 表 7-19 所示。

*   `MySQL` 支持 `YEAR()`、`QUARTER()`、`MONTH()`、`WEEK()`、`DAY()`、`HOUR()`、`MINUTE()` 和 `SECOND()`。

*   `SQL Server` 支持 `YEAR()`、`MONTH()` 和 `DAY()`。

你可以将 表 7-19 中的 `month` 或 `%m` 值替换为其他时间单位。表 7-20 列出了每个关系数据库管理系统接受的时间单位。

表 7-20. 时间单位选项

| MySQL | Oracle | PostgreSQL | SQL Server | SQLite |
| --- | --- | --- | --- | --- |
| microsecondsecondminutehourdayweekmonthquarteryear | secondminutehourdaymonthyear | microsecondmillisecondsecondminutehourdaydowweekmonthquarteryeardecadecentury | nanosecondmicrosecondmillisecondsecondminutehourweekweekdaydaydayofyearmonthquarteryear | %f (小数秒)%S (秒)%s (自 1970-01-01 以来的秒数)%M (分)%H (时)%J (儒略日数)%w (星期几)%d (月份中的天数)%j (年份中的天数)%W (年份中的周数)%m (月份)%Y (年份) |

###### 注意

你也可以从字符串值中提取时间单位。代码可以在 表 7-28：从字符串中提取年份 中找到。

## 确定日期是星期几

给定一个日期，确定其是星期几：

*   日期：`2020-03-16`

*   数字星期几：`2`（星期日为第一天）

*   星期几：`星期一`




表 7-21 返回给定日期的数字星期几。星期日是第一天，星期一是第二天，依此类推。

表 7-21. 返回数字星期几

| 关系数据库管理系统 | 代码 | 值范围 |
| --- | --- | --- |
| MySQL | `SELECT DAYOFWEEK('2020-03-16');` | 1 到 7 |
| Oracle | `SELECT TO_CHAR( date '2020-03-16', 'd') FROM dual;` | 1 到 7 |
| PostgreSQL | `SELECT DATE_PART('dow', date '2020-03-16');` | 0 到 6 |
| SQL Server | `SELECT DATEPART(weekday, '2020-03-16');` | 1 到 7 |
| SQLite | `SELECT strftime('%w', '2020-03-16');` | 0 到 6 |

表 7-22 返回给定日期的星期几名称。

表 7-22. 返回星期几名称

| 关系数据库管理系统 | 代码 |
| --- | --- |
| MySQL | `SELECT DAYNAME('2020-03-16');` |
| Oracle | `SELECT TO_CHAR(date '2020-03-16', 'day') FROM dual;` |
| PostgreSQL | `SELECT TO_CHAR(date '2020-03-16', 'day');` |
| SQL Server | `SELECT DATENAME(weekday, '2020-03-16');` |
| SQLite | 不可用 |

## 将日期四舍五入到最近的时间单位

`Oracle` 和 `PostgreSQL` 支持四舍五入和截断（也称为向下取整）。

### Oracle 中的四舍五入

`Oracle` 支持将日期四舍五入或截断到最近的年、月或日（一周的第一天）。

向下取整到当月第一天：

```sql
SELECT TRUNC(date '2020-02-25', 'month')
FROM   dual;

01-FEB-20
```

四舍五入到最近的月份：

```sql
SELECT ROUND(date '2020-02-25', 'month')
FROM   dual;

01-MAR-20
```

### PostgreSQL 中的四舍五入

`PostgreSQL` 支持将日期截断到最近的年、季度、月、周（一周的第一天）、日、小时、分钟或秒。其他时间单位可在 [PostgreSQL 文档](https://oreil.ly/OONv8) 中找到。

向下取整到当月第一天：

```sql
SELECT DATE_TRUNC('month', DATE '2020-02-25');

2020-02-01 00:00:00-06
```

向下取整到分钟：

```sql
SELECT DATE_TRUNC('minute', TIME '10:30:59.12345');

10:30:00
```

## 将字符串转换为日期时间数据类型

将字符串转换为日期时间数据类型有两种方法：

*   对于简单情况，使用 `CAST` 函数。

*   对于自定义情况，使用 `STR_TO_DATE`/`TO_DATE`/`CONVERT`。

### CAST 函数

如果字符串列包含标准格式的日期，你可以使用 `CAST` 函数将其转换为日期数据类型。

表 7-23 展示了转换为日期数据类型的代码。

表 7-23. 将字符串转换为日期

| 关系数据库管理系统 | 所需日期格式 | 代码 |
| --- | --- | --- |
| MySQL, PostgreSQL, SQL Server | `YYYY-MM-DD` | `SELECT CAST('2020-10-15' AS DATE);` |
| Oracle | `DD-MON-YYYY` | `SELECT CAST('15-OCT-2020' AS DATE) FROM dual;` |
| SQLite | `YYYY-MM-DD` | `SELECT DATE('2020-10-15');` |

表 7-24 展示了转换为时间数据类型的代码。

表 7-24. 将字符串转换为时间

| 关系数据库管理系统 | 所需时间格式 | 代码 |
| --- | --- | --- |
| MySQL, PostgreSQL, SQL Server | `hh:mm:ss` | `SELECT CAST('14:30' AS TIME);` |
| Oracle | `hh:mm:ss` `hh:mm:ss AM/PM` | `SELECT CAST('02:30:00 PM' AS TIME) FROM dual;` |
| SQLite | `hh:mm:ss` | `SELECT TIME('14:30');` |

表 7-25 展示了转换为日期时间数据类型的代码。

表 7-25. 将字符串转换为日期时间

| 关系数据库管理系统 | 所需日期时间格式 | 代码 |
| --- | --- | --- |
| MySQL, SQL Server | `YYYY-MM-DD hh:mm:ss` | `SELECT CAST('2020-10-15 14:30' AS DATETIME);` |
| Oracle | `DD-MON-YYYY hh:mm:ss` `DD-MON-YYYY hh:mm:ss AM/PM` | `SELECT CAST('15-OCT-20 02:30:00 PM' AS TIMESTAMP) FROM dual;` |
| PostgreSQL | `YYYY-MM-DD hh:mm:ss` | `SELECT CAST('2020-10-15 14:30' AS TIMESTAMP);` |
| SQLite | `YYYY-MM-DD hh:mm:ss` | `SELECT DATETIME('2020-10-15 14:30');` |

`CAST` 函数也可用于将日期转换为数值和字符串数据类型。

### STR_TO_DATE、TO_DATE 和 CONVERT 函数

对于非标准 `YYYY-MM-DD`/`DD-MON-YYYY`/`hh:mm:ss` 格式的日期和时间，请改用字符串转日期或字符串转时间函数。

表 7-26 列出了每个关系数据库管理系统的字符串转日期和字符串转时间函数。代码中的示例字符串采用非标准格式 `MM-DD-YY` 和 `hhmm`。

表 7-26. 字符串转日期和字符串转时间函数

| 关系数据库管理系统 | 字符串转日期 | 字符串转时间 |
| --- | --- | --- |
| MySQL | `SELECT STR_TO_DATE('10-15-22', '%m-%d-%y');` | `SELECT STR_TO_DATE('1030', '%H%i');` |
| Oracle | `SELECT TO_DATE('10-15-22', 'MM-DD-YY') FROM dual;` | `SELECT TO_TIMESTAMP('1030', 'HH24MI') FROM dual;` |
| PostgreSQL | `SELECT TO_DATE('10-15-22', 'MM-DD-YY');` | `SELECT TO_TIMESTAMP('1030', 'HH24MI');` |
| SQL Server | `SELECT CONVERT( VARCHAR, '10-15-22', 105);` | `SELECT CAST( CONCAT(10,':',30) AS TIME);` |
| SQLite | 无非标准日期函数 | 无非标准时间函数 |

###### 注意

`SQL Server` 使用 `CONVERT` 函数将字符串更改为日期时间数据类型。`VARCHAR` 是原始数据类型，`10-15-22` 是日期，`105` 代表格式 `MM-DD-YYYY`。

其他日期格式有 `MM/DD/YYYY` (101)、`YYYY.MM.DD` (102)、`DD/MM/YYYY` (103) 和 `DD.MM.YYYY` (104)。更多格式列在 [Microsoft 文档](https://oreil.ly/qY0IH) 中。

时间格式有 `hh:mi:ss` (108) 和 `hh:mi:ss:mmm` (114)，两者都不匹配 表 7-26 中的格式，这就是为什么 `SQL Server` 无法使用 `CONVERT` 读取时间。

你可以将 表 7-26 中的 `%H%i` 或 `HH24MI` 值替换为其他时间单位。表 7-27 列出了 `MySQL`、`Oracle` 和 `PostgreSQL` 的常用格式说明符。

表 7-27. 日期时间格式说明符

| MySQL | Oracle 和 PostgreSQL | 描述 |
| --- | --- | --- |
| %Y | YYYY | 4 位数年份 |
| %y | YY | 2 位数年份 |
| %m | MM | 数字月份 (1–12) |
| %b | MON | 缩写月份 (Jan–Dec) |
| %M | MONTH | 月份名称 (January–December) |
| %d | DD | 日 (1–31) |
| %h | HH 或 HH12 | 12 小时制 (1–12) |
| %H | HH24 | 24 小时制 (0–23) |
| %i | MI | 分钟 (0–59) |
| %s | SS | 秒 (0–59) |

### 将日期函数应用于字符串列

假设你有以下字符串列：

```
str_column
10/15/2022
10/16/2023
10/17/2024
```

你想从每个日期中提取年份：

```
year_column
2022
2023
2024
```

问题

你不能在字符串列 (`str_column`) 上使用日期时间函数 (`EXTRACT`)。

解决方案

首先将字符串列转换为日期列。然后应用日期时间函数。表 7-28 列出了在每个关系数据库管理系统中如何操作。

表 7-28. 从字符串中提取年份

| 关系数据库管理系统 | 代码 |
| --- | --- |
| MySQL | `SELECT YEAR(STR_TO_DATE(str_column, '%m/%d/%Y')) FROM my_table;` |
| Oracle | `SELECT EXTRACT(YEAR FROM TO_DATE(str_column, 'MM/DD/YYYY')) FROM my_table;` |
| PostgreSQL | `SELECT EXTRACT(YEAR FROM TO_DATE(str_column, 'MM/DD/YYYY')) FROM my_table;` |
| SQL Server | `SELECT YEAR(CONVERT(CHAR, str_column, 101)) FROM my_table;` |
| SQLite | `SELECT SUBSTR(str_column, 7) FROM my_table;` |

###### 注意

`SQLite` 没有日期时间函数，但一个解决方法是使用 `SUBSTR`（子字符串）函数提取最后四位数字。

# Null 函数

Null 函数可应用于任何类型的列，并在遇到空值时触发。

## 如果存在空值则返回替代值

使用 `COALESCE` 函数。

这是一个示例表：

```
+------+----------+
| id   | greeting |
+------+----------+
|    1 | hi there |
|    2 | hello!   |
|    3 | NULL     |
+------+----------+
```




当没有问候语时，返回 `hi`：

```sql
SELECT COALESCE(greeting, 'hi') AS greeting
FROM my_table;

+----------+
| greeting |
+----------+
| hi there |
| hello!   |
| hi       |
+----------+
```

`MySQL` 和 `SQLite` 也接受 `IFNULL(greeting, 'hi')`。

`Oracle` 也接受 `NVL(greeting, 'hi')`。

`SQL Server` 也接受 `ISNULL(greeting, 'hi')`。

# 第 8 章 高级查询概念

本章介绍了一些使用 SQL 查询处理数据的高级方法，这些方法超出了第 4 章 *查询基础*中涵盖的六个主要子句，以及第 7 章 *运算符和函数*中涵盖的常用关键字。

表 8-1 包含了本章涵盖的四个概念的描述和代码示例。

表 8-1. 高级查询概念

| 概念 | 描述 | 代码示例 |
| --- | --- | --- |
| Case 语句 | 如果满足条件，则返回特定值。否则，返回另一个值。 |  ```sql
 SELECT house_id,
  CASE WHEN flg = 1
  THEN 'for sale'
  ELSE 'sold' END
FROM houses;
```  |
| 分组和汇总 | 将数据分成组，汇总每个组内的数据，并为每个*组*返回一个值。 |  ```sql
 SELECT zip, AVG(ft)
FROM houses
GROUP BY zip;
```  |
| 窗口函数 | 将数据分成组，汇总或排序每个组内的数据，并为每个*行*返回一个值。 |  ```sql
 SELECT zip,
  ROW_NUMBER() OVER
  (PARTITION BY zip
  ORDER BY price)
FROM houses;
```  |
| 透视和逆透视 | 将一列中的值转换为多列，或将多列合并为一列。`Oracle` 和 `SQL Server` 支持此功能。 |  ```sql
 -- Oracle 语法
SELECT *
FROM listing_info
PIVOT
  (COUNT(*) FOR
  room IN ('bd','br'));
```  |

本章将详细描述表 8-1 中的每个概念，以及常见的用例。

# Case 语句

`CASE` 语句用于在查询中应用 if-else 逻辑。例如，你可以使用 `CASE` 语句来明确指定值。如果看到 `1`，则显示 `vip`。否则，显示 `general` `admission`。

```
+--------+       +-------------------+
| ticket |       | ticket            |
+--------+       +-------------------+
|      1 |       | vip               |
|      0 |  -->  | general admission |
|      1 |       | vip               |
+--------+       +-------------------+
```

在 `Oracle` 中，你可能还会看到 `DECODE` 函数，这是一个较旧的函数，其操作方式与 `CASE` 语句类似。

###### 注意

使用 `CASE` 语句会在查询期间临时更新值。要保存更新后的值，可以使用 `UPDATE` 语句。

以下两节将介绍两种类型的 `CASE` 语句：

*   用于*单列*数据的*简单* `CASE` 语句

*   用于*多列*数据的*搜索* `CASE` 语句

## 基于单列的 If-Then 逻辑显示值

要在单列数据中检查相等性，请使用*简单* `CASE` 语句语法。

我们的目标：

不显示值 `1`/`0`/`NULL`，而是显示值 `vip`/`reserved seating`/`general admission`：

*   如果 `flag = 1`，则 `ticket = vip`

*   如果 `flag = 0`，则 `ticket = reserved seating`

*   否则，`ticket = general admission`

这是一个示例表：

```sql
SELECT * FROM concert;

+-------+------+
| name  | flag |
+-------+------+
| anton |    1 |
| julia |    0 |

| maren |    1 |
| sarah | NULL |
+-------+------+
```

使用简单的 `CASE` 语句实现 if-else 逻辑：

```sql
SELECT name, flag,
   CASE flag WHEN 1 THEN 'vip'
   WHEN 0 THEN 'reserved seating'
   ELSE 'general admission' END AS ticket
FROM concert;

+-------+------+-------------------+
| name  | flag | ticket            |
+-------+------+-------------------+
| anton |    1 | vip               |
| julia |    0 | reserved seating  |
| maren |    1 | vip               |
| sarah | NULL | general admission |
+-------+------+-------------------+
```

如果没有 `WHEN` 子句匹配，并且没有指定 `ELSE` 值，则将返回 `NULL`。

## 基于多列的 If-Then 逻辑显示值

要在可能涉及多列的数据中检查任何条件（`=`、`<`、`IN`、`IS NULL` 等），请使用*搜索* `CASE` 语句语法。

我们的目标：

不显示值 `1`/`0`/`NULL`，而是显示值 `vip`/`reserved seating`/`general admission`：

*   如果 `name = anton`，则 `ticket = vip`

*   如果 `flag = 0` 或 `flag = 1`，则 `ticket = reserved seating`

*   否则，`ticket = general admission`

这是一个示例表：

```sql
SELECT * FROM concert;

+-------+------+
| name  | flag |
+-------+------+
| anton |    1 |
| julia |    0 |
| maren |    1 |
| sarah | NULL |
+-------+------+
```

使用搜索 `CASE` 语句实现 if-else 逻辑：

```sql
 SELECT name, flag,
   CASE WHEN name = 'anton' THEN 'vip'
   WHEN flag IN (0,1) THEN 'reserved seating'
   ELSE 'general admission' END AS ticket
FROM concert;

+-------+------+-------------------+
| name  | flag | ticket            |
+-------+------+-------------------+
| anton |    1 | vip               |
| julia |    0 | reserved seating  |
| maren |    1 | reserved seating  |
| sarah | NULL | general admission |
+-------+------+-------------------+
```

如果满足多个条件，则列出的第一个条件优先。

###### 注意

要将列中的所有 `NULL` 值替换为另一个值，你可以使用 `CASE` 语句，但更常见的做法是使用 `NULL` 函数 `COALESCE`。

# 分组和汇总

SQL 允许你将行分成组，并以某种方式汇总每个组中的行，最终每个组只返回一行。

表 8-2 列出了与分组和汇总数据相关的概念。

表 8-2. 分组和汇总概念

| 类别 | 关键字 | 描述 |
| --- | --- | --- |
| 主要概念 | `GROUP BY` | 使用 `GROUP BY` 子句将数据行分成组。 |
| 汇总每个组内行的方法 | `COUNT` `SUM` `MIN` `MAX` `AVG` | 这些聚合函数将多行数据汇总为*单个值*。 |
| `ARRAY_AGG` `GROUP_CONCAT` `LISTAGG` `STRING_AGG` | 这些函数将多行数据合并为*单个列表*。 |
| `GROUP BY` 子句的扩展 | `ROLLUP` | 包括小计行和总计行。 |
| `CUBE` | 包括按分组列的所有可能组合的聚合。 |
| `GROUPING SETS` | 允许你指定要显示的特定分组。 |

## GROUP BY 基础

下表显示了两个人消耗的卡路里数量：

```sql
SELECT * FROM workouts;

+------+----------+
| name | calories |
+------+----------+
| ally |       80 |
| ally |       75 |
| ally |       90 |
| jess |      100 |
| jess |       92 |
+------+----------+
```

要创建汇总表，你需要决定如何：

1.  分组数据：将所有 `name` 值分成两组——`ally` 和 `jess`。

2.  汇总组内的数据：找出每个组内的总 `calories`。

使用 `GROUP BY` 子句创建汇总表：

```sql
 SELECT name,
       SUM(calories) AS total_calories
FROM workouts
GROUP BY name;

+------+----------------+
| name | total_calories |
+------+----------------+
| ally |            245 |
| jess |            192 |
+------+----------------+
```



关于 `GROUP BY` 在幕后如何工作的更多细节，可以在第 4 章的 GROUP BY 子句部分找到。

### 按多列分组

下表显示了两个人在日常锻炼中消耗的卡路里数量：

```sql
SELECT * FROM daily_workouts;
```

```
+------+------+------------+----------+
| id   | name | date       | calories |
+------+------+------------+----------+
|    1 | ally | 2021-03-03 |       80 |
|    1 | ally | 2021-03-04 |       75 |
|    1 | ally | 2021-03-05 |       90 |
|    2 | jess | 2021-03-03 |      100 |
|    2 | jess | 2021-03-05 |       92 |
+------+------+------------+----------+
```

当编写一个使用 `GROUP BY` 子句按多列分组和/或包含多个聚合的查询时：

*   `SELECT` 子句应包含所有你希望在输出中出现的*列名*和*聚合*。

*   `GROUP BY` 子句应包含与 `SELECT` 子句中相同的*列名*。

使用 `GROUP BY` 子句来汇总每个人的统计数据，返回 `id` 和 `name` 以及两个聚合值：

```sql
SELECT id, name,
       COUNT(date) AS workouts,
       SUM(calories) AS calories
FROM daily_workouts
GROUP BY id, name;

+------+------+----------+----------+
| id   | name | workouts | calories |
+------+------+----------+----------+
|    1 | ally |        3 |      245 |
|    2 | jess |        2 |      192 |
+------+------+----------+----------+
```

## 将行聚合为单个值或列表

使用 `GROUP BY` 子句时，你必须指定如何汇总每个组内的数据行，可以使用以下方式之一：

*   *一个聚合函数将行汇总为单个值*：`COUNT`、`SUM`、`MIN`、`MAX` 和 `AVG`

*   *一个将行汇总为列表的函数*（如示例表所示）：`GROUP_CONCAT` 以及 表 8-3 中列出的其他函数

这是一个示例表：

```sql
SELECT * FROM workouts;

+------+----------+
| name | calories |
+------+----------+
| ally |       80 |
| ally |       75 |
| ally |       90 |
| jess |      100 |
| jess |       92 |
+------+----------+
```

在 *MySQL* 中使用 `GROUP_CONCAT` 创建卡路里列表：

```sql
SELECT name,
       GROUP_CONCAT(calories) AS calories_list
FROM workouts
GROUP BY name;

+------+---------------+
| name | calories_list |
+------+---------------+
| ally | 80,75,90      |
| jess | 100,92        |
+------+---------------+
```

`GROUP_CONCAT` 函数在每个关系数据库管理系统中有所不同。表 8-3 显示了每个 RDBMS 支持的语法：

表 8-3. 在每个 RDBMS 中将行聚合为列表

| RDBMS | 代码 | 默认分隔符 |
| --- | --- | --- |
| MySQL | `GROUP_CONCAT(calories)`, `GROUP_CONCAT(calories SEPARATOR ',')` | 逗号 |
| Oracle | `LISTAGG(calories)`, `LISTAGG(calories, ',')` | 无值 |
| PostgreSQL | `ARRAY_AGG(calories)` | 逗号 |
| SQL Server | `STRING_AGG(calories, ',')` | 需要分隔符 |
| SQLite | `GROUP_CONCAT(calories)`, `GROUP_CONCAT(calories, ',')` | 逗号 |

在 *MySQL*、*Oracle* 和 *SQLite* 中，分隔符部分（`','`）是可选的。*PostgreSQL* 不接受分隔符，而 *SQL Server* 需要分隔符。

你也可以返回排序后的列表或唯一值列表。表 8-4 显示了每个 RDBMS 支持的语法。

表 8-4. 在每个 RDBMS 中返回排序或唯一的值列表

| RDBMS | 排序列表 | 唯一列表 |
| --- | --- | --- |
| MySQL | `GROUP_CONCAT(calories ORDER BY calories)` | `GROUP_CONCAT(DISTINCT calories)` |
| Oracle | `LISTAGG(calories) WITHIN GROUP (ORDER BY calories)` | `LISTAGG(DISTINCT calories)` |
| PostgreSQL | `ARRAY_AGG(calories ORDER BY calories)` | `ARRAY_AGG(DISTINCT calories)` |
| SQL Server | `STRING_AGG(calories, ',') WITHIN GROUP (ORDER BY calories)` | 不支持 |
| SQLite | 不支持 | `GROUP_CONCAT(DISTINCT calories)` |

## ROLLUP、CUBE 和 GROUPING SETS

除了 `GROUP BY`，你还可以添加 `ROLLUP`、`CUBE` 或 `GROUPING SETS` 关键字来包含额外的汇总信息。

下表列出了三个月内的五笔购买记录：

```sql
SELECT * FROM spendings;

 YEAR  MONTH  AMOUNT
----- ------ -------
 2019      1      20
 2019      1      30
 2020      1      42
 2020      2      37
 2020      2     100
```

本节中的示例基于以下 `GROUP BY` 示例构建，该示例返回每月的总支出：

```sql
SELECT year, month,
       SUM(amount) AS total
FROM spendings
GROUP BY year, month
ORDER BY year, month;

 YEAR  MONTH  TOTAL
----- ------ ------
 2019      1     50
 2020      1     42
 2020      2    137
```

### ROLLUP

*MySQL*、*Oracle*、*PostgreSQL* 和 *SQL Server* 支持 `ROLLUP`，它通过包含小计和总计的额外行来扩展 `GROUP BY`。

使用 `ROLLUP` 同时显示年度和总支出。添加 `ROLLUP` 后，增加了 2019、2020 和总支出行：

```sql
SELECT year, month,
       SUM(amount) AS total
FROM spendings
GROUP BY ROLLUP(year, month)
ORDER BY year, month;

 YEAR  MONTH  TOTAL
----- ------ ------
 2019      1     50
 2019            50 -- 2019 支出
 2020      1     42
 2020      2    137
 2020           179 -- 2020 支出
                229 -- 总支出
```

前面的语法在 *Oracle*、*PostgreSQL* 和 *SQL Server* 中有效。*MySQL* 的语法是 `GROUP BY year, month WITH ROLLUP`，这在 *SQL Server* 中也有效。

### CUBE

*Oracle*、*PostgreSQL* 和 *SQL Server* 支持 `CUBE`，它通过包含你正在分组的所有列的可能组合的额外行以及总计来扩展 `ROLLUP`。

使用 `CUBE` 同时显示月度支出（跨多年的单月支出）。添加 `CUBE` 后，增加了 1 月和 2 月的支出行：

```sql
SELECT year, month,
       SUM(amount) AS total
FROM spendings
GROUP BY CUBE(year, month)
ORDER BY year, month;

 YEAR  MONTH  TOTAL
----- ------ ------
 2019      1     50
 2019            50
 2020      1     42
 2020      2    137
 2020           179
           1     92 -- 1 月支出
           2    137 -- 2 月支出
                229
```

前面的语法在 *Oracle*、*PostgreSQL* 和 *SQL Server* 中有效。*SQL Server* 也支持语法 `GROUP BY year, month WITH CUBE`。

### GROUPING SETS

*Oracle*、*PostgreSQL* 和 *SQL Server* 支持 `GROUPING SETS`，它允许你指定要显示的特定分组。

此数据是 `CUBE` 生成结果的子集，仅包含一次一列的分组。在这种情况下，仅返回年度总计和月度总计支出：

```sql
SELECT year, month,
       SUM(amount) AS total
FROM spendings
GROUP BY GROUPING SETS(year, month)
ORDER BY year, month;

 YEAR  MONTH  TOTAL
----- ------ ------
 2019            50
 2020           179
           1     92
           2    137
```

# 窗口函数

*窗口函数*（或 *Oracle* 中的*分析函数*）类似于聚合函数，因为它们都在数据行上执行计算。区别在于聚合函数返回单个值，而窗口函数为每一行数据返回一个值。

下表列出了员工及其每月销售额。以下查询使用此表来展示聚合函数和窗口函数之间的区别。



```
SELECT * FROM sales;

+-------+-------+-------+
| name  | month | sales |
+-------+-------+-------+
| David |     3 |     2 |
| David |     4 |    11 |
| Laura |     3 |     3 |
| Laura |     4 |    14 |
| Laura |     5 |     7 |
| Laura |     6 |     1 |
+-------+-------+-------+
```

## 聚合函数

`SUM()` 是一个聚合函数。以下查询汇总每个人的销售额，并返回每个 `name` 及其对应的 `total_sales` 值。

```
SELECT name,
       SUM(sales) AS total_sales
FROM sales
GROUP BY name;

+-------+-------------+
| name  | total_sales |
+-------+-------------+
| David |          13 |
| Laura |          25 |
+-------+-------------+
```

# 窗口函数

`ROW_NUMBER() OVER (PARTITION BY name ORDER BY month)` 是一个窗口函数。在以下查询的**加粗部分**中，为每个人生成一个行号，代表他们销售商品的第一个月、第二个月等。查询返回每一行及其对应的 `sale_month` 值。

```
SELECT name,
       ROW_NUMBER() OVER (PARTITION BY name
       ORDER BY month) AS sale_month
FROM sales;

+-------+------------+
| name  | sale_month |
+-------+------------+
| David |          1 |
| David |          2 |
| Laura |          1 |
| Laura |          2 |
| Laura |          3 |
| Laura |          4 |
+-------+------------+
```

以下部分包含窗口函数在实际应用中的示例。

## 对表中的行进行排名

使用 `ROW_NUMBER()`、`RANK()` 或 `DENSE_RANK()` 函数为表的每一行添加行号。

下表显示了使用流行名字的婴儿数量：

```
SELECT * FROM baby_names;

+--------+--------+--------+
| gender | name   | babies |
+--------+--------+--------+
| F      | Emma   |     92 |
| F      | Mia    |     88 |
| F      | Olivia |    100 |
| M      | Liam   |    105 |
| M      | Mateo  |     95 |
| M      | Noah   |    110 |
+--------+--------+--------+
```

以下两个查询：

*   按受欢迎程度对名字进行排名

*   按性别对名字的受欢迎程度进行排名

按受欢迎程度对名字进行排名：

```
SELECT gender, name,
       ROW_NUMBER() OVER (
       ORDER BY babies DESC) AS popularity
FROM baby_names;

+--------+--------+------------+
| gender | name   | popularity |
+--------+--------+------------+
| M      | Noah   |          1 |
| M      | Liam   |          2 |
| F      | Olivia |          3 |
| M      | Mateo  |          4 |
| F      | Emma   |          5 |
| F      | Mia    |          6 |
+--------+--------+------------+
```

按性别对名字的受欢迎程度进行排名：

```
SELECT gender, name,
       ROW_NUMBER() OVER (PARTITION BY gender
       ORDER BY babies DESC) AS popularity
FROM baby_names;

+--------+--------+------------+
| gender | name   | popularity |
+--------+--------+------------+
| F      | Olivia |          1 |
| F      | Emma   |          2 |
| F      | Mia    |          3 |
| M      | Noah   |          1 |
| M      | Liam   |          2 |
| M      | Mateo  |          3 |
+--------+--------+------------+
```

## 返回每组中的第一个值

使用 `FIRST_VALUE` 和 `LAST_VALUE` 分别返回窗口的第一行和最后一行。

以下查询分解了返回每个性别最受欢迎名字的两步过程。

步骤 1：显示每个性别最受欢迎的名字。

```
SELECT gender, name, babies,
       FIRST_VALUE(name) OVER (PARTITION BY gender
       ORDER BY babies DESC) AS top_name
FROM baby_names;

+--------+--------+--------+----------+
| gender | name   | babies | top_name |
+--------+--------+--------+----------+
| F      | Olivia |    100 | Olivia   |
| F      | Emma   |     92 | Olivia   |
| F      | Mia    |     88 | Olivia   |
| M      | Noah   |    110 | Noah     |
| M      | Liam   |    105 | Noah     |
| M      | Mateo  |     95 | Noah     |
+--------+--------+--------+----------+
```

将输出用作下一步的子查询，下一步将对子查询进行过滤。

步骤 2：仅返回包含最受欢迎名字的两行。

```
SELECT * FROM

(SELECT gender, name, babies,
       FIRST_VALUE(name) OVER (PARTITION BY gender
       ORDER BY babies DESC) AS top_name
FROM baby_names) AS top_name_table

WHERE name = top_name;

+--------+--------+--------+----------+
| gender | name   | babies | top_name |
+--------+--------+--------+----------+
| F      | Olivia |    100 | Olivia   |
| M      | Noah   |    110 | Noah     |
+--------+--------+--------+----------+
```

在 `Oracle` 中，省略 `AS top_name_table` 部分。

## 返回每组中的第二个值

使用 `NTH_VALUE` 返回每个窗口内的特定排名值。`SQL Server` 不支持 `NTH_VALUE`。请参考下一节 返回每组中的前两个值 中的代码，但只返回第二个值。

以下查询分解了返回每个性别第二受欢迎名字的两步过程。

步骤 1：显示每个性别第二受欢迎的名字。

```
SELECT gender, name, babies,
       NTH_VALUE(name, 2) OVER (PARTITION BY gender
       ORDER BY babies DESC) AS second_name
FROM baby_names;

+--------+--------+--------+-------------+
| gender | name   | babies | second_name |
+--------+--------+--------+-------------+
| F      | Olivia |    100 | NULL        |
| F      | Emma   |     92 | Emma        |
| F      | Mia    |     88 | Emma        |
| M      | Noah   |    110 | NULL        |
| M      | Liam   |    105 | Liam        |
| M      | Mateo  |     95 | Liam        |
+--------+--------+--------+-------------+
```

`NTH_VALUE(name, 2)` 中的第二个参数指定了窗口中的第二个值。这可以是任何正整数。

将输出用作下一步的子查询，下一步将对子查询进行过滤。

步骤 2：仅返回包含第二受欢迎名字的两行。

```
SELECT * FROM

(SELECT gender, name, babies,
       NTH_VALUE(name, 2) OVER (PARTITION BY gender
       ORDER BY babies DESC) AS second_name
FROM baby_names) AS second_name_table

WHERE name = second_name;

+--------+--------+--------+-------------+
| gender | name   | babies | second_name |
+--------+--------+--------+-------------+
| F      | Emma   |     92 | Emma        |
| M      | Liam   |    105 | Liam        |
+--------+--------+--------+-------------+
```

在 `Oracle` 中，省略 `AS second_name_table` 部分。

## 返回每组中的前两个值

在子查询中使用 `ROW_NUMBER` 来返回每个组内的多个排名值。

以下查询分解了返回每个性别最受欢迎和第二受欢迎名字的两步过程。

步骤 1：显示每个性别的受欢迎程度排名。

```
SELECT gender, name, babies,
       ROW_NUMBER() OVER (PARTITION BY gender
       ORDER BY babies DESC) AS popularity
FROM baby_names;

+--------+--------+--------+------------+
| gender | name   | babies | popularity |
+--------+--------+--------+------------+
| F      | Olivia |    100 |          1 |
| F      | Emma   |     92 |          2 |
| F      | Mia    |     88 |          3 |
| M      | Noah   |    110 |          1 |
| M      | Liam   |    105 |          2 |
| M      | Mateo  |     95 |          3 |
+--------+--------+--------+------------+
```

将输出用作下一步的子查询，下一步将对子查询进行过滤。

步骤 2：过滤出排名为 1 和 2 的行。



# 窗口函数

## 返回前一行的值

使用 `LAG` 和 `LEAD` 函数可以分别向前或向后查看指定行数的数据。

使用 `LAG` 返回前一行：

```sql
SELECT gender, name, babies,
       LAG(name) OVER (PARTITION BY gender
       ORDER BY babies DESC) AS prior_name
FROM baby_names;
```

```
+--------+--------+--------+------------+
| gender | name   | babies | prior_name |
+--------+--------+--------+------------+
| F      | Olivia |    100 | NULL       |
| F      | Emma   |     92 | Olivia     |
| F      | Mia    |     88 | Emma       |
| M      | Noah   |    110 | NULL       |
| M      | Liam   |    105 | Noah       |
| M      | Mateo  |     95 | Liam       |
+--------+--------+--------+------------+
```

使用 `LAG(name, 2, 'No name')` 返回前两行的姓名，并将 `NULL` 值替换为 `'No name'`：

```sql
SELECT gender, name, babies,
       LAG(name, 2, 'No name')
       OVER (PARTITION BY gender
       ORDER BY babies DESC) AS prior_name_2
FROM baby_names;
```

```
+--------+--------+--------+--------------+
| gender | name   | babies | prior_name_2 |
+--------+--------+--------+--------------+
| F      | Olivia |    100 | No name      |
| F      | Emma   |     92 | No name      |
| F      | Mia    |     88 | Olivia       |
| M      | Noah   |    110 | No name      |
| M      | Liam   |    105 | No name      |
| M      | Mateo  |     95 | Noah         |
+--------+--------+--------+--------------+
```

`LAG` 和 `LEAD` 函数各接受三个参数：`LAG(name, 2, 'None')`

*   `name` 是你想要返回的值。这是必需参数。
*   `2` 是行偏移量。这是可选参数，默认值为 1。
*   `'No name'` 是当没有值时将返回的值。这是可选参数，默认值为 `NULL`。

## 计算移动平均值

结合使用 `AVG` 函数和 `ROWS BETWEEN` 子句来计算移动平均值。

这是一个示例表：

```sql
SELECT * FROM sales;
```

```
+-------+-------+-------+
| name  | month | sales |
+-------+-------+-------+
| David |     1 |     2 |
| David |     2 |    11 |
| David |     3 |     6 |
| David |     4 |     8 |
| Laura |     1 |     3 |
| Laura |     2 |    14 |
| Laura |     3 |     7 |
| Laura |     4 |     1 |
| Laura |     5 |    20 |
+-------+-------+-------+
```

为每个人计算从两个月前到当前月的三个月销售移动平均值：

```sql
SELECT name, month, sales,
       AVG(sales) OVER (PARTITION BY name
       ORDER BY month
       ROWS BETWEEN 2 PRECEDING AND
       CURRENT ROW) three_month_ma
FROM sales;
```

```
+-------+-------+-------+----------------+
| name  | month | sales | three_month_ma |
+-------+-------+-------+----------------+
| David |     1 |     2 |         2.0000 |
| David |     2 |    11 |         6.5000 |
| David |     3 |     6 |         6.3333 |
| David |     4 |     8 |         8.3333 |
| Laura |     1 |     3 |         3.0000 |
| Laura |     2 |    14 |         8.5000 |
| Laura |     3 |     7 |         8.0000 |
| Laura |     4 |     1 |         7.3333 |
| Laura |     5 |    20 |         9.3333 |
+-------+-------+-------+----------------+
```

**注意**

上面的示例查看了从当前行往前两行的数据：

```sql
ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
```

你也可以使用 `FOLLOWING` 关键字来查看后续行：

```sql
ROWS BETWEEN 2 PRECEDING AND 3 FOLLOWING
```

这些范围有时被称为*滑动窗口*。

## 计算累计总和

结合使用 `SUM` 函数和 `ROWS BETWEEN UNBOUNDED` 子句来计算累计总和。

为每个人计算截至当前月的销售累计总和：

```sql
SELECT name, month, sales,
       SUM(sales) OVER (PARTITION BY name
       ORDER BY month
       ROWS BETWEEN UNBOUNDED PRECEDING AND
       CURRENT ROW) running_total
FROM sales;
```

```
+-------+-------+-------+---------------+
| name  | month | sales | running_total |
+-------+-------+-------+---------------+
| David |     1 |     2 |             2 |
| David |     2 |    11 |            13 |
| David |     3 |     6 |            19 |
| David |     4 |     8 |            27 |
| Laura |     1 |     3 |             3 |
| Laura |     2 |    14 |            17 |
| Laura |     3 |     7 |            24 |
| Laura |     4 |     1 |            25 |
| Laura |     5 |    20 |            45 |
+-------+-------+-------+---------------+
```

**注意**

这里，我们计算了每个人的累计总和。要计算整个表的累计总和，可以移除代码中的 `PARTITION BY name` 部分。

# 行转列与列转行

`Oracle` 和 `SQL Server` 支持 `PIVOT` 和 `UNPIVOT` 操作。`PIVOT` 将单列拆分为多列。`UNPIVOT` 将多列合并为单列。

## 将一列的值拆分为多列

假设你有一个表，其中每一行是一个人以及他们当天吃的水果。你希望将 `fruit` 列拆分为每个水果一个单独的列。

这是一个示例表：

```sql
SELECT * FROM fruits;
```

```
+------+-------+--------------+
| id   | name  | fruit        |
+------+-------+--------------+
|    1 | Henry | strawberries |
|    2 | Henry | grapefruit   |
|    3 | Henry | watermelon   |
|    4 | Lily  | strawberries |
|    5 | Lily  | watermelon   |
|    6 | Lily  | strawberries |
|    7 | Lily  | watermelon   |
+------+-------+--------------+
```

期望输出：

```
+-------+--------------+------------+------------+
| name  | strawberries | grapefruit | watermelon |
+-------+--------------+------------+------------+
| Henry |            1 |          1 |          1 |
| Lily  |            2 |          0 |          2 |
+-------+--------------+------------+------------+
```

在 `Oracle` 和 `SQL Server` 中使用 `PIVOT` 操作：

```sql
-- Oracle
SELECT *
FROM fruits
PIVOT
(COUNT(id) FOR fruit IN ('strawberries',
                'grapefruit', 'watermelon'));

-- SQL Server
SELECT *
FROM fruits
PIVOT
(COUNT(id) FOR fruit IN ([strawberries],
                [grapefruit], [watermelon])
) AS fruits_pivot;
```

在 `PIVOT` 部分中，引用了 `id` 和 `fruit` 列，但没有引用 `name` 列。因此，`name` 列将作为其自己的列保留在最终结果中，而每种水果将转换为一个新列。

表中的值是原始表中包含每个特定 `name`/`fruit` 组合的行数计数。

## 将多列的值列在单列中

假设你有一个表，其中每一行是一个人以及包含他们最喜欢水果的多个列。你希望重新排列数据，使所有水果都在一列中。

这是一个示例表：

```sql
SELECT * FROM favorite_fruits;
```

```
+----+-------+-----------+-----------+-----------+
| id | name  | fruit_one | fruit_two | fruit_thr |
+----+-------+-----------+-----------+-----------+
|  1 | Anna  | apple     | banana    |           |
|  2 | Barry | raspberry |           |           |
|  3 | Liz   | lemon     | lime      | orange    |
|  4 | Tom   | peach     | pear      | plum      |
+----+-------+-----------+-----------+-----------+
```

期望输出：



```
+----+-------+-----------+------+
| id | name  | fruit     | rank |
+----+-------+-----------+------+
|  1 | Anna  | apple     |    1 |
|  1 | Anna  | banana    |    2 |
|  2 | Barry | raspberry |    1 |
|  3 | Liz   | lemon     |    1 |
|  3 | Liz   | lime      |    2 |
|  3 | Liz   | orange    |    3 |
|  4 | Tom   | peach     |    1 |
|  4 | Tom   | pear      |    2 |
|  4 | Tom   | plum      |    3 |
+----+-------+-----------+------+
```

在 `Oracle` 和 `SQL Server` 中使用 `UNPIVOT` 操作：

```sql
-- Oracle
SELECT *
FROM favorite_fruits
UNPIVOT
(fruit FOR rank IN (fruit_one AS 1,
    fruit_two AS 2,
    fruit_thr AS 3));

-- SQL Server
SELECT *
FROM favorite_fruits
UNPIVOT
(fruit FOR rank IN (fruit_one,
                    fruit_two,
                    fruit_thr)
) AS fruit_unpivot
WHERE fruit <> '';
```

`UNPIVOT` 部分将 `fruit_one`、`fruit_two` 和 `fruit_thr` 这些列合并到一个名为 `fruit` 的单一列中。

完成此操作后，你可以继续使用典型的 `SELECT` 语句来提取原始的 `id` 和 `name` 列以及新创建的 `fruit` 列。

# 第 9 章 处理多表与查询

本章介绍如何通过连接或使用联合运算符将多个表组合在一起，以及如何使用公共表表达式处理多个查询。

表 9-1 包含了本章涵盖的三个概念的描述和代码示例。

表 9-1. 处理多表与查询

| 概念 | 描述 | 代码示例 |
| --- | --- | --- |
| 连接表 | 基于匹配的行，将两个表的列组合起来。 | ```sql SELECT c.id, l.city FROM customers c INNER JOIN loc l ON c.lid = l.id; ``` |
| 联合运算符 | 基于匹配的列，将两个表的行组合起来。 | ```sql SELECT name, city FROM employees; UNION SELECT name, city FROM customers; ``` |
| 公共表表达式 | 临时保存查询的输出结果，供另一个查询引用。还包括递归和层次查询。 | ```sql WITH my_cte AS ( SELECT name, SUM(order_id) AS num_orders FROM customers GROUP BY name) SELECT MAX(num_orders) FROM my_cte; ``` |

# 连接表

在 SQL 中，*连接* 意味着在单个查询中将来自多个表的数据组合在一起。下面的两个表列出了一个人居住的州和他们拥有的宠物：

```
-- states            -- pets
+------+-------+    +------+------+
| name | state |    | name | pet  |
+------+-------+    +------+------+
| Ada  | AZ    |    | Deb  | dog  |
| Deb  | DE    |    | Deb  | duck |
+------+-------+    | Pat  | pig  |
                    +------+------+
```

使用 `JOIN` 子句将这两个表连接成一个表：

```sql
SELECT *
FROM states s INNER JOIN pets p
     ON s.name = p.name;

+------+-------+------+------+
| name | state | name | pet  |
+------+-------+------+------+
| Deb  | DE    | Deb  | dog  |
| Deb  | DE    | Deb  | duck |
+------+-------+------+------+
```

结果表只包含 `Deb` 的行，因为她同时存在于两个表中。

左侧的两列来自 `states` 表，右侧的两列来自 `pets` 表。输出中的列可以使用别名 `s.name`、`s.state`、`p.name` 和 `p.pet` 来引用。

除了 `INNER JOIN`，表 9-2 列出了 SQL 中各种类型的连接。以下查询展示了连接表的一般格式：

```sql
SELECT *
FROM states s [JOIN_TYPE] pets p
     ON s.name = p.name;
```

将加粗的 `[JOIN_TYPE]` 部分替换为“关键字”列中的关键字，即可得到“结果行”列中所示的结果。对于 `CROSS JOIN` 连接类型，省略 `ON` 子句即可得到表中所示的结果。

表 9-2. 连接表的方式

| 关键字 | 描述 | 结果行 |
| --- | --- | --- |
| `JOIN` | 默认为 `INNER JOIN`。 | ``` nm  &#124; st &#124; nm  &#124; pt -----+----+-----+------ Deb &#124; DE &#124; Deb &#124; dog Deb &#124; DE &#124; Deb &#124; duck ``` |
| `INNER JOIN` | 返回共有的行。 | ``` nm  &#124; st &#124; nm  &#124; pt -----+----+-----+------ Deb &#124; DE &#124; Deb &#124; dog Deb &#124; DE &#124; Deb &#124; duck ``` |
| `LEFT JOIN` | 返回左表中的行以及另一表中匹配的行。 | ``` nm  &#124; st &#124; nm   &#124; pt -----+----+------+------ Ada &#124; AZ &#124; NULL &#124; NULL Deb &#124; DE &#124; Deb  &#124; dog Deb &#124; DE &#124; Deb  &#124; duck ``` |
| `RIGHT JOIN` | 返回右表中的行以及另一表中匹配的行。 | ``` nm   &#124; st   &#124; nm  &#124; pt ------+------+------+-----+------ Deb  &#124; DE   &#124; Deb &#124; dog Deb  &#124; DE   &#124; Deb &#124; duck NULL &#124; NULL &#124; Pat &#124; pig ``` |
| `FULL OUTER JOIN` | 返回两个表中的所有行。 | ``` nm   &#124; st   &#124; nm   &#124; pt ------+------+------+------+------ Ada  &#124; AZ   &#124; NULL &#124; NULL Deb  &#124; DE   &#124; Deb  &#124; dog Deb  &#124; DE   &#124; Deb  &#124; duck NULL &#124; NULL &#124; Pat  &#124; pig ``` |
| `CROSS JOIN` | 返回两个表中所有行的组合。 | ``` nm  &#124; st &#124; nm  &#124; pt -----+----+-----+------ Ada &#124; AZ &#124; Deb &#124; dog Ada &#124; AZ &#124; Deb &#124; duck Ada &#124; AZ &#124; Pat &#124; pig Deb &#124; DE &#124; Deb &#124; dog Deb &#124; DE &#124; Deb &#124; duck Deb &#124; DE &#124; Pat &#124; pig ``` |

除了使用标准的 `JOIN ... ON ...` 语法连接表之外，表 9-3 列出了 SQL 中连接表的其他方式。

表 9-3. 连接表的语法

| 类型 | 描述 | 代码 |
| --- | --- | --- |
| `JOIN ... ON ...` 语法 | 最常见的连接语法，适用于 `INNER JOIN`、`LEFT JOIN`、`RIGHT JOIN`、`FULL OUTER JOIN` 和 `CROSS JOIN`。 | `SELECT * FROM states s` `INNER JOIN` `pets p` `ON` `s.name = p.name;` |
| `USING` 快捷方式 | 如果连接的列名匹配，可以使用 `USING` 代替 `ON` 子句。 | `SELECT * FROM states INNER JOIN pets` `USING (name)` `;` |
| `NATURAL JOIN` 快捷方式 | 如果所有连接的列名都匹配，可以使用 `NATURAL JOIN` 代替 `INNER JOIN`。 | `SELECT * FROM states` `NATURAL JOIN` `pets;` |
| 旧连接语法 | 返回两个表中所有行的组合。等同于 `CROSS JOIN`。 | `SELECT * FROM` `states s, pets p` `WHERE s.name = p.name;` |
| 自连接 | 使用旧连接或新连接语法，返回一个表与其自身所有行的组合。 | `SELECT * FROM` `states s1, states s2` `WHERE s1.region = s2.region; SELECT * FROM` `states s1` `INNER JOIN` `states s2` `WHERE s1.region = s2.region;` |

以下部分将详细描述表 9-2 和 9-3 中的概念。

## 连接基础与 INNER JOIN

本节将介绍连接在概念上是如何工作的，以及使用 `INNER JOIN` 的基本连接语法。

### 连接基础

你可以将连接表想象成两个步骤：

1.  显示表中所有行的组合。

2.  筛选具有匹配值的行。

以下是我们想要连接的两个表：



```
-- states            -- pets
+------+-------+    +------+------+
| name | state |    | name | pet  |
+------+-------+    +------+------+
| Ada  | AZ    |    | Deb  | dog  |
| Deb  | DE    |    | Deb  | duck |
+------+-------+    | Pat  | pig  |
                    +------+------+
```

步骤 1：显示所有行的组合。

通过在 `FROM` 子句中列出表名，可以返回两个表中所有可能的行组合。

```
SELECT *
FROM states, pets;

+------+-------+------+------+
| name | state | name | pet  |
+------+-------+------+------+
| Ada  | AZ    | Deb  | dog  |
| Deb  | DE    | Deb  | dog  |
| Ada  | AZ    | Deb  | duck |
| Deb  | DE    | Deb  | duck |
| Ada  | AZ    | Pat  | pig  |
| Deb  | DE    | Pat  | pig  |
+------+-------+------+------+
```

`FROM states, pets` 这种语法是 SQL 中执行连接的一种较旧方式。一种更现代的实现相同功能的方式是使用 `CROSS JOIN`。

步骤 2：筛选具有匹配名称的行。

你可能不希望显示两个表中所有行的组合，而只希望显示两个表的 `name` 列相匹配的情况。

```
SELECT *
FROM states s, pets p
WHERE s.name = p.name;

+------+-------+------+------+
| name | state | name | pet  |
+------+-------+------+------+
| Deb  | DE    | Deb  | dog  |
| Deb  | DE    | Deb  | duck |
+------+-------+------+------+
```

行 `Deb`/`DE` 被列出了两次，因为它与 `pets` 表中的两个 `Deb` 值相匹配。

前面的代码等同于一个 `INNER JOIN`。

> **注意**
>
> 前面描述的两步过程纯粹是概念性的。数据库在执行连接时很少会进行交叉连接，而是以更优化的方式进行。
>
> 然而，从这些概念性角度思考将帮助你正确编写连接查询并理解其结果。

### INNER JOIN

连接两个表最常见的方式是使用 `INNER JOIN`，它返回同时存在于两个表中的行。

使用 `INNER JOIN` 仅返回两个表中都有的人

```
SELECT *
FROM states s INNER JOIN pets p
     ON s.name = p.name;

+------+-------+------+------+
| name | state | name | pet  |
+------+-------+------+------+
| Deb  | DE    | Deb  | dog  |
| Deb  | DE    | Deb  | duck |
+------+-------+------+------+
```

连接两个以上的表

这可以通过包含额外的 `JOIN .. ON ..` 关键字集来实现：

```
SELECT *
FROM states s
     INNER JOIN pets p
        ON s.name = p.name
     INNER JOIN lunch l
        ON s.name = l.name;
```

基于多个列进行连接

这可以通过在 `ON` 子句中包含额外的条件来实现。假设你想基于 `name` 和 `age` 两个列连接以下表：

```
-- states_ages            -- pets_ages
+------+-------+-----+    +------+-----+-----+
| name | state | age |    | name | pet | age |
+------+-------+-----+    +------+-----+-----+
| Ada  | AK    |  25 |    | Ada  | ant |  30 |
| Ada  | AZ    |  30 |    | Pat  | pig |  45 |
+------+-------+-----+    +------+-----+-----+
```

```
SELECT *
FROM states_ages s INNER JOIN pets_ages p
     ON s.name = p.name
     AND s.age = p.age;

+------+-------+------+------+------+------+
| name | state | age  | name | pet  | age  |
+------+-------+------+------+------+------+
| Ada  | AZ    |   30 | Ada  | ant  |   30 |
+------+-------+------+------+------+------+
```

## LEFT JOIN、RIGHT JOIN 和 FULL OUTER JOIN

使用 `LEFT JOIN`、`RIGHT JOIN` 和 `FULL OUTER JOIN` 来合并来自两个表的行，包括那些未同时出现在两个表中的行。

### LEFT JOIN

使用 `LEFT JOIN` 返回 `states` 表中的所有人。`states` 表中不在 `pets` 表中的人将以 `NULL` 值返回。

```
SELECT *
FROM states s LEFT JOIN pets p
     ON s.name = p.name;

+------+-------+------+------+
| name | state | name | pet  |
+------+-------+------+------+
| Ada  | AZ    | NULL | NULL |
| Deb  | DE    | Deb  | dog  |
| Deb  | DE    | Deb  | duck |
+------+-------+------+------+
```

`LEFT JOIN` 等同于 `LEFT OUTER JOIN`。

### RIGHT JOIN

使用 `RIGHT JOIN` 返回 `pets` 表中的所有人。`pets` 表中不在 `states` 表中的人将以 `NULL` 值返回。

```
SELECT *
FROM states s RIGHT JOIN pets p
     ON s.name = p.name;

+------+-------+------+------+
| name | state | name | pet  |
+------+-------+------+------+
| Deb  | DE    | Deb  | dog  |
| Deb  | DE    | Deb  | duck |
| NULL | NULL  | Pat  | pig  |
+------+-------+------+------+
```

`RIGHT JOIN` 等同于 `RIGHT OUTER JOIN`。

*SQLite* 不支持 `RIGHT JOIN`。

> **提示**
>
> `LEFT JOIN` 比 `RIGHT JOIN` 常见得多。如果需要 `RIGHT JOIN`，可以在 `FROM` 子句中交换两个表的位置，然后改用 `LEFT JOIN`。

### FULL OUTER JOIN

使用 `FULL OUTER JOIN` 返回 `states` 和 `pets` 表中的所有人。两个表中缺失的值将以 `NULL` 值返回。

```
SELECT *
FROM states s FULL OUTER JOIN pets p
     ON s.name = p.name;

+------+-------+------+------+
| name | state | name | pet  |
+------+-------+------+------+
| Ada  | AZ    | NULL | NULL |
| Deb  | DE    | Deb  | dog  |
| Deb  | DE    | Deb  | duck |
| NULL | NULL  | Pat  | pig  |
+------+-------+------+------+
```

`FULL OUTER JOIN` 等同于 `FULL JOIN`。

*MySQL* 和 *SQLite* 不支持 `FULL OUTER JOIN`。

## USING 和 NATURAL JOIN

在连接表时，为了节省输入，你可以使用 `USING` 或 `NATURAL JOIN` 快捷方式，而不是标准的 `JOIN .. ON ..` 语法。

### USING

*MySQL*、*Oracle*、*PostgreSQL* 和 *SQLite* 支持 `USING` 子句。

你可以使用 `USING` 快捷方式代替 `ON` 子句，来连接两个名称完全相同的列。连接必须是等值连接（`ON` 子句中的 `=`）才能使用 `USING`。

```
-- ON 子句
SELECT *
FROM states s INNER JOIN pets p
     ON s.name = p.name;

+------+-------+------+------+
| name | state | name | pet  |
+------+-------+------+------+
| Deb  | DE    | Deb  | dog  |
| Deb  | DE    | Deb  | duck |
+------+-------+------+------+

-- 等效的 USING 快捷方式
SELECT *
FROM states INNER JOIN pets
     USING (name);

+------+-------+------+
| name | state | pet  |
+------+-------+------+
| Deb  | DE    | dog  |
| Deb  | DE    | duck |
+------+-------+------+
```

两个查询的区别在于，第一个查询返回四列，包括 `s.name` 和 `p.name`，而第二个查询返回三列，因为两个 `name` 列被合并为一列，简单地称为 `name`。

### NATURAL JOIN

*MySQL*、*Oracle*、*PostgreSQL* 和 *SQLite* 支持 `NATURAL JOIN`。

你可以使用 `NATURAL JOIN` 快捷方式代替 `INNER JOIN .. ON ..` 语法，基于所有名称完全相同的列来连接两个表。连接必须是等值连接（`ON` 子句中的 `=`）才能使用 `NATURAL JOIN`。

```
-- INNER JOIN ... ON ... AND ...
SELECT *
FROM states_ages s INNER JOIN pets_ages p
     ON s.name = p.name
     AND s.age = p.age;

+------+-------+------+------+------+------+
| name | state | age  | name | pet  | age  |
+------+-------+------+------+------+------+
| Ada  | AZ    |   30 | Ada  | ant  |   30 |
+------+-------+------+------+------+------+

-- 等效的 NATURAL JOIN 快捷方式
SELECT *
FROM states_ages NATURAL JOIN pets_ages;

+------+------+-------+------+
| name | age  | state | pet  |
+------+------+-------+------+
| Ada  |   30 | AZ    | ant  |
+------+------+-------+------+
```

两个查询的区别在于，第一个查询返回六列，包括 `s.name`、`s.age`、`p.name` 和 `p.age`，而第二个查询返回四列，因为重复的 `name` 和 `age` 列被合并，简单地称为 `name` 和 `age`。

> **警告**



使用 `NATURAL JOIN` 时请务必小心。它虽然能节省不少输入，但如果表中添加或删除了同名列，可能会导致意外的连接。它更适合用于快速查询，而非生产代码。

## 交叉连接与自连接

连接表的另一种方式是显示两个表中行的所有组合。这可以通过 `CROSS JOIN` 来实现。如果对一个表与自身进行这种操作，则称为 *自连接*。当你想比较同一表中的行时，自连接非常有用。

### 交叉连接

使用 `CROSS JOIN` 返回两个表中行的所有组合。这等同于在 `FROM` 子句中列出表（有时也称为“旧式连接语法”）。

```sql
-- 交叉连接
SELECT *
FROM states CROSS JOIN pets;

-- 等效的表列表
SELECT *
FROM states, pets;

+------+-------+------+------+
| name | state | name | pet  |
+------+-------+------+------+
| Ada  | AZ    | Deb  | dog  |
| Deb  | DE    | Deb  | dog  |
| Ada  | AZ    | Deb  | duck |
| Deb  | DE    | Deb  | duck |
| Ada  | AZ    | Pat  | pig  |
| Deb  | DE    | Pat  | pig  |
+------+-------+------+------+
```

列出所有组合后，你可以选择通过添加 `WHERE` 子句来过滤结果，根据你的需求返回更少的行。

### 自连接

你可以使用自连接将一个表与自身连接。自连接通常包含两个步骤：

1.  显示一个表与自身所有行的组合。

2.  根据某些条件对结果行进行过滤。

以下是两个实际应用中的自连接示例。

这是一个包含员工及其经理的表：

```sql
SELECT * FROM employee;

+------+--------+----------+--------+
| dept | emp_id | emp_name | mgr_id |
+------+--------+----------+--------+
| tech |    201 | lisa     |    101 |
| tech |    202 | monica   |    101 |
| data |    203 | nancy    |    201 |
| data |    204 | olivia   |    201 |
| data |    205 | penny    |    202 |
+------+--------+----------+--------+
```

示例 1：返回员工及其经理的列表。

```sql
SELECT e1.emp_name, e2.emp_name as mgr_name
FROM employee e1, employee e2
WHERE e1.mgr_id = e2.emp_id;

+----------+----------+
| emp_name | mgr_name |
+----------+----------+
| nancy    | lisa     |
| olivia   | lisa     |
| penny    | monica   |
+----------+----------+
```

示例 2：将每个员工与其所在部门的另一名员工匹配。

```sql
SELECT e.dept, e.emp_name, matching_emp.emp_name
FROM employee e, employee matching_emp
WHERE e.dept = matching_emp.dept
      AND e.emp_name <> matching_emp.emp_name;

+------+----------+----------+
| dept | emp_name | emp_name |
+------+----------+----------+
| tech | monica   | lisa     |
| tech | lisa     | monica   |
| data | penny    | nancy    |
| data | olivia   | nancy    |
| data | penny    | olivia   |
| data | nancy    | olivia   |
| data | olivia   | penny    |
| data | nancy    | penny    |
+------+----------+----------+
```

###### 注意

前面的查询有重复行（`monica`/`lisa` 和 `lisa`/`monica`）。要移除重复项并只返回四行而不是八行，你可以添加以下行：

```sql
AND e.emp_name < matching_emp.emp_name
```

到 `WHERE` 子句中，以仅返回第一个名字在字母顺序上早于第二个名字的行。以下是无重复项的输出：

```sql
+------+----------+----------+
| dept | emp_name | emp_name |
+------+----------+----------+
| tech | lisa     | monica   |
| data | nancy    | olivia   |
| data | nancy    | penny    |
| data | olivia   | penny    |
+------+----------+----------+
```

# 联合运算符

使用 `UNION` 关键字可以组合两个或多个 `SELECT` 语句的结果。`JOIN` 和 `UNION` 的区别在于，`JOIN` 在单个查询中链接多个表，而 `UNION` 则堆叠多个查询的结果：

```sql
-- JOIN 示例
SELECT *
FROM birthdays b JOIN candles c
     ON b.name = c.name;

-- UNION 示例
SELECT * FROM writers
UNION
SELECT * FROM artists;
```

图 9-1 基于前面的代码，展示了 `JOIN` 和 `UNION` 结果之间的差异。

![spg4 0901](img/spg4_0901.png)

###### 图 9-1\. `JOIN` 与 `UNION`

有三种方式可以组合两个表的行。这些也被称为 *联合运算符*：

`UNION`

组合多个语句的结果。

`EXCEPT`（在 *Oracle* 中为 `MINUS`）

返回一个结果集减去另一个结果集的结果。

`INTERSECT`

返回重叠的结果。

## UNION

`UNION` 关键字将两个或多个 `SELECT` 语句的结果组合成一个输出。

以下是我们想要组合的两个表：

```sql
-- staff
+---------+---------+
| name    | origin  |
+---------+---------+
| michael | NULL    |
| janet   | NULL    |
| tahani  | england |
+---------+---------+

-- residents
+---------+---------+------------+
| name    | country | occupation |
+---------+---------+------------+
| eleanor | usa     | temp       |
| chidi   | nigeria | professor  |
| tahani  | england | model      |
| jason   | usa     | dj         |
+---------+---------+------------+
```

使用 `UNION` 组合两个表并消除任何重复行：

```sql
SELECT name, origin FROM staff
UNION
SELECT name, country FROM residents;

+---------+---------+
| name    | origin  |
+---------+---------+
| michael | NULL    |
| janet   | NULL    |
| tahani  | england |
| eleanor | usa     |
| chidi   | nigeria |
| jason   | usa     |
+---------+---------+
```

请注意，`tahani`/`england` 同时出现在 `staff` 和 `residents` 表中。然而，它在结果集中只显示为一行，因为 `UNION` 会从输出中移除重复行。

### UNION ALL

使用 `UNION ALL` 组合两个表并保留重复行：

```sql
SELECT name, origin FROM staff
UNION ALL
SELECT name, country FROM residents;

+---------+---------+
| name    | origin  |
+---------+---------+
| michael | NULL    |
| janet   | NULL    |
| tahani  | england |
| eleanor | usa     |
| chidi   | nigeria |
| tahani  | england |
| jason   | usa     |
+---------+---------+
```

###### 提示

如果你确定不可能有重复行，请使用 `UNION ALL` 以提高性能。`UNION` 在后台会进行额外的排序以识别重复项。

### UNION 与其他子句

你也可以在使用 `UNION` 时包含其他子句，例如 `WHERE`、`JOIN` 等。但是，整个查询只允许一个 `ORDER BY` 子句，并且它应该放在最后。

过滤空值并排序 `UNION` 查询的结果：

```sql
SELECT name, origin
FROM staff
WHERE origin IS NOT NULL

UNION

SELECT name, country
FROM residents

ORDER BY name;

+---------+---------+
| name    | origin  |
+---------+---------+
| chidi   | nigeria |
| eleanor | usa     |
| jason   | usa     |
| tahani  | england |
+---------+---------+
```

### UNION 与两个以上的表

你可以通过包含额外的 `UNION` 子句来联合两个以上的表。

组合两个以上表的行：

```sql
SELECT name, origin
FROM staff

UNION

SELECT name, country
FROM residents

UNION

SELECT name, country
FROM pets;
```

###### 提示

`UNION` 通常用于组合来自多个表的结果。如果你正在组合来自单个表的结果，最好编写单个查询，并使用适当的 `WHERE` 子句、`CASE` 语句等。

## EXCEPT 和 INTERSECT

除了使用 `UNION` 组合多个表的行之外，你还可以使用 `EXCEPT` 和 `INTERSECT` 以不同的方式组合行。

### EXCEPT

使用 `EXCEPT` 从一个查询的结果中“减去”另一个查询的结果。

返回不是居民的员工：

```sql
SELECT name FROM staff
EXCEPT
SELECT name FROM residents;

+---------+
| name    |
+---------+
| michael |
| janet   |
+---------+
```



`MySQL` 不支持 `EXCEPT`。作为替代方案，你可以使用 `NOT IN` 关键字：

```sql
SELECT name
FROM staff
WHERE name NOT IN (SELECT name FROM residents);
```

`Oracle` 使用 `MINUS` 而不是 `EXCEPT`。

`PostgreSQL` 还支持 `EXCEPT ALL`，它不会移除重复项。`EXCEPT` 会移除值的所有出现，而 `EXCEPT ALL` 只移除特定的实例。

### INTERSECT

使用 `INTERSECT` 来查找两个查询之间的共同行。

返回既是员工又是居民的成员：

```sql
SELECT name, origin FROM staff
INTERSECT
SELECT name, country FROM residents;

+---------+---------+
| name    | origin  |
+---------+---------+
| tahani  | england |
+---------+---------+
```

`MySQL` 不支持 `INTERSECT`。作为替代方案，你可以使用 `INNER JOIN`：

```sql
SELECT s.name, s.origin
FROM staff s INNER JOIN residents r
     ON s.name = r.name;
```

`PostgreSQL` 还支持 `INTERSECT ALL`，它会保留重复值。

# 公共表表达式

*公共表表达式（CTE）* 是一个临时结果集。换句话说，它会临时保存一个查询的输出，以便你编写引用它的其他查询。

当你看到 `WITH` 关键字时，就可以识别出 CTE。CTE 有两种类型：

非递归 CTE

供其他查询引用的查询（参见 "CTE 与子查询"）。

递归 CTE

引用自身的查询（参见 "递归 CTE"）。

###### 注意

非递归 CTE 比递归 CTE 常见得多。大多数情况下，如果有人提到 CTE，他们指的是非递归 CTE。

以下是非递归 CTE 的实际示例：

```sql
-- 查询 my_cte 的结果
WITH my_cte AS (
   SELECT name, AVG(grade) AS avg_grade
   FROM my_table
   GROUP BY name)

SELECT *
FROM my_cte
WHERE avg_grade < 70;
```

以下是递归 CTE 的实际示例：

```sql
-- 生成数字 1 到 10
WITH RECURSIVE my_cte(n) AS
(
  SELECT 1 -- 在 Oracle 中需包含 FROM dual
  UNION ALL
  SELECT n + 1 FROM my_cte WHERE n < 10
)

SELECT * FROM my_cte;
```

在 `MySQL` 和 `PostgreSQL` 中，需要 `RECURSIVE` 关键字。在 `Oracle` 和 `SQL Server` 中，必须省略 `RECURSIVE` 关键字。`SQLite` 两种语法都支持。

在 `Oracle` 中，你可能会看到使用 `CONNECT BY` 语法进行递归查询的旧代码，但如今 CTE 要常见得多。

## CTE 与子查询

CTE 和子查询都允许你编写一个查询，然后编写另一个引用第一个查询的查询。本节描述这两种方法之间的区别。

假设你的目标是找到平均工资最高的部门。这可以分两步完成：编写一个查询返回每个部门的平均工资；使用 CTE 或子查询围绕第一个查询编写一个查询，返回平均工资最高的部门。

步骤 1：查找每个部门平均工资的查询

```sql
SELECT dept, AVG(salary) AS avg_salary
FROM employees
GROUP BY dept;

+-------+------------+
| dept  | avg_salary |
+-------+------------+
| mktg  |      78000 |
| sales |      61000 |
| tech  |      83000 |
+-------+------------+
```

步骤 2：使用前面的查询查找平均工资最高部门的 CTE 和子查询

```sql
-- CTE 方法
WITH avg_dept_salary AS (
   SELECT dept, AVG(salary) AS avg_salary
   FROM employees
   GROUP BY dept)

SELECT *
FROM avg_dept_salary
ORDER BY avg_salary DESC
LIMIT 1;

-- 等效的子查询方法
SELECT *
FROM

(SELECT dept, AVG(salary) AS avg_salary
FROM employees
GROUP BY dept) avg_dept_salary

ORDER BY avg_salary DESC
LIMIT 1;

+------+------------+
| dept | avg_salary |
+------+------------+
| tech |      83000 |
+------+------------+
```

`LIMIT` 子句的语法因软件而异。在 `Oracle` 中将 `LIMIT 1` 替换为 `ROWNUM = 1`，在 `SQL Server` 中替换为 `TOP 1`。更多详情请参阅 第 4 章 中的 LIMIT 子句 部分。

## 递归 CTE

本节将介绍两个递归 CTE 可能有用的实际情况。

### 填充数据序列中缺失的行

以下表格包含日期和价格。请注意，`date` 列缺少本月第二和第五天的数据。

```sql
SELECT * FROM stock_prices;

+------------+--------+
| date       | price  |
+------------+--------+
| 2021-03-01 | 668.27 |
| 2021-03-03 | 678.83 |
| 2021-03-04 | 635.40 |
| 2021-03-06 | 591.01 |
+------------+--------+
```

通过两步过程填充日期：

1.  使用递归 CTE 生成日期序列。

2.  将日期序列与原始表连接。

###### 注意

以下代码在 `MySQL` 中运行。表 9-4 包含每个 RDBMS 的语法。

步骤 1：使用递归 CTE 生成名为 `my_dates` 的日期序列。

`my_dates` 表从日期 `2021-03-01` 开始，然后不断添加下一个日期，直到日期 `2021-03-06`：

```sql
-- MySQL 语法
WITH RECURSIVE my_dates(dt) AS (
   SELECT '2021-03-01'
   UNION ALL
   SELECT dt + INTERVAL 1 DAY
   FROM my_dates
   WHERE dt < '2021-03-06')

SELECT * FROM my_dates;

+------------+
| dt         |
+------------+
| 2021-03-01 |
| 2021-03-02 |
| 2021-03-03 |
| 2021-03-04 |
| 2021-03-05 |
| 2021-03-06 |
+------------+
```

步骤 2：将递归 CTE 与原始表进行左连接。

```sql
-- MySQL 语法
WITH RECURSIVE my_dates(dt) AS (
   SELECT '2021-03-01'
   UNION ALL
   SELECT dt + INTERVAL 1 DAY
   FROM my_dates
   WHERE dt < '2021-03-06')

SELECT d.dt, s.price
FROM my_dates d
     LEFT JOIN stock_prices s
     ON d.dt = s.date;

+------------+--------+
| dt         | price  |
+------------+--------+
| 2021-03-01 | 668.27 |
| 2021-03-02 |   NULL |
| 2021-03-03 | 678.83 |
| 2021-03-04 | 635.40 |
| 2021-03-05 |   NULL |
| 2021-03-06 | 591.01 |
+------------+--------+
```

步骤 3（可选）：用前一天的价格填充空值。

将 `SELECT` 子句（`SELECT d.dt, s.price`）替换为：

```sql
SELECT d.dt, COALESCE(s.price,
       LAG(s.price) OVER
       (ORDER BY d.dt)) AS price
...

+------------+--------+
| dt         | price  |
+------------+--------+
| 2021-03-01 | 668.27 |
| 2021-03-02 | 668.27 |
| 2021-03-03 | 678.83 |
| 2021-03-04 | 635.40 |
| 2021-03-05 | 635.40 |
| 2021-03-06 | 591.01 |
+------------+--------+
```

每个 RDBMS 的语法有所不同。

以下是生成日期列的通用语法。加粗部分因 RDBMS 而异，特定软件的代码列在 表 9-4 中。

```sql
[WITH] my_dates(dt) AS (
   SELECT [DATE]
   UNION ALL
   SELECT [DATE PLUS ONE]
   FROM my_dates
   WHERE dt < [LAST DATE])

SELECT * FROM my_dates;
```

表 9-4\. 在每个 RDBMS 中生成日期列

| RDBMS | WITH | DATE | DATE PLUS ONE | LAST DATE |
| --- | --- | --- | --- | --- |
| MySQL | `WITH RECURSIVE` | `'2021-03-01'` | `dt + INTERVAL 1 DAY` | `'2021-03-06'` |
| Oracle | `WITH` | `DATE '2021-03-01'` | `dt + INTERVAL '1' DAY` | `DATE '2021-03-06'` |
| PostgreSQL | `WITH RECURSIVE` | `CAST( '2021-03-01' AS DATE)` | `CAST(dt + INTERVAL '1 day' AS DATE)` | `'2021-03-06'` |
| SQL Server | `WITH` | `CAST( '2021-03-01' AS DATE)` | `DATEADD(DAY, 1, CAST(dt AS DATE))` | `'2021-03-06'` |
| SQLite | `WITH RECURSIVE` | `DATE( '2021-03-01')` | `DATE(dt, '1 day')` | `'2021-03-06'` |

### 返回子行的所有父行

以下表格包含各种家庭成员的角色。最右边的列包含一个人的父级 `id`。



# 第 9 章 我该如何……？（续）

## 列出每个关系型数据库管理系统中的所有父级

```sql
SELECT * FROM family_tree;

+------+---------+----------+-----------+
| id   | name    | role     | parent_id |
+------+---------+----------+-----------+
|    1 | Lao Ye  | Grandpa  |      NULL |
|    2 | Lao Lao | Grandma  |      NULL |
|    3 | Ollie   | Dad      |      NULL |
|    4 | Alice   | Mom      |         1 |
|    4 | Alice   | Mom      |         2 |
|    5 | Henry   | Son      |         3 |
|    5 | Henry   | Son      |         4 |
|    6 | Lily    | Daughter |         3 |
|    6 | Lily    | Daughter |         4 |
+------+---------+----------+-----------+
```

> **注意**
> 以下代码在 *MySQL* 中运行。表 9-5 列出了每种关系型数据库管理系统的语法。

你可以使用递归公共表表达式列出每个人的父母和祖父母：

```sql
-- MySQL 语法
WITH RECURSIVE my_cte (id, name, lineage) AS (
   SELECT id, name, name AS lineage
   FROM family_tree
   WHERE parent_id IS NULL
   UNION ALL
   SELECT ft.id, ft.name,
          CONCAT(mc.lineage, ' > ', ft.name)
   FROM family_tree ft
        INNER JOIN my_cte mc
        ON ft.parent_id = mc.id)

SELECT * FROM my_cte ORDER BY id;

+------+---------+-------------------------+
| id   | name    | lineage                 |
+------+---------+-------------------------+
|    1 | Lao Ye  | Lao Ye                  |
|    2 | Lao Lao | Lao Lao                 |
|    3 | Ollie   | Ollie                   |
|    4 | Alice   | Lao Ye > Alice          |
|    4 | Alice   | Lao Lao > Alice         |
|    5 | Henry   | Ollie > Henry           |
|    5 | Henry   | Lao Ye > Alice > Henry  |
|    5 | Henry   | Lao Lao > Alice > Henry |
|    6 | Lily    | Ollie > Lily            |
|    6 | Lily    | Lao Ye > Alice > Lily   |
|    6 | Lily    | Lao Lao > Alice > Lily  |
+------+---------+-------------------------+
```

在前面的代码（也称为*层次查询*）中，`my_cte` 包含两个联合在一起的语句：

*   第一个 `SELECT` 语句是起点。`parent_id` 为 `NULL` 的行被视为树的根节点。

*   第二个 `SELECT` 语句定义了父行和子行之间的递归链接。每个树根的子节点被返回并附加到 `lineage` 列中，直到完整的谱系被拼写出来。

每种关系型数据库管理系统的语法有所不同。

以下是列出所有父级的通用语法。加粗部分因关系型数据库管理系统而异，特定于软件的代码列在 表 9-5 中。

```sql
 [WITH] my_cte (id, name, lineage) AS (
   SELECT id, name, [NAME] AS lineage
   FROM family_tree
   WHERE parent_id IS NULL
   UNION ALL
   SELECT ft.id, ft.name, [LINEAGE]
   FROM family_tree ft
        INNER JOIN my_cte mc
        ON ft.parent_id = mc.id)

SELECT * FROM my_cte ORDER BY id;
```

**表 9-5. 列出每个关系型数据库管理系统中的所有父级**

| 关系型数据库管理系统 | WITH | NAME | LINEAGE |
| --- | --- | --- | --- |
| MySQL | `WITH RECURSIVE` | `name` | `CONCAT(mc.lineage, ' > ', ft.name)` |
| Oracle | `WITH` | `name` | `mc.lineage &#124;&#124; ' > ' &#124;&#124; ft.name` |
| PostgreSQL | `WITH RECURSIVE` | `CAST(name AS VARCHAR(30))` | `CAST(CONCAT( mc.lineage, ' > ', ft.name) AS VARCHAR(30))` |
| SQL Server | `WITH` | `CAST(name AS VARCHAR(30))` | `CAST(CONCAT( mc.lineage, ' > ', ft.name) AS VARCHAR(30))` |
| SQLite | `WITH RECURSIVE` | `name` | `mc.lineage &#124;&#124; ' > ' &#124;&#124; ft.name` |

# 第 10 章 我该如何……？

本章旨在作为常见 SQL 问题的快速参考，这些问题结合了多个概念：

*   查找包含重复值的行
*   选择另一列具有最大值的行
*   将多个字段的文本连接成单个字段
*   查找包含特定列名的所有表
*   更新 ID 与另一表匹配的表

## 查找包含重复值的行

下表列出了七种茶叶及其应冲泡的温度。请注意，有两组重复的 `tea`/`temperature` 值，它们以粗体显示。

```sql
 SELECT * FROM teas;

+----+--------+-------------+
| id | tea    | temperature |
+----+--------+-------------+
|  1 | green  |         170 |
|  2 | black  |         200 |
|  3 | black  |         200 |
|  4 | herbal |         212 |
|  5 | herbal |         212 |
|  6 | herbal |         210 |
|  7 | oolong |         185 |
+----+--------+-------------+
```

本节涵盖两种不同的场景：

*   返回所有唯一的 `tea`/`temperature` 组合
*   仅返回具有重复 `tea`/`temperature` 值的行

### 返回所有唯一组合

要排除重复值并仅返回表的唯一行，请使用 `DISTINCT` 关键字。

```sql
 SELECT DISTINCT tea, temperature
FROM teas;

+--------+-------------+
| tea    | temperature |
+--------+-------------+
| green  |         170 |
| black  |         200 |
| herbal |         212 |
| herbal |         210 |
| oolong |         185 |
+--------+-------------+
```

### 潜在扩展

要返回表中唯一行的数量，请同时使用 `COUNT` 和 `DISTINCT` 关键字。更多详情可在 第 4 章 的 DISTINCT 部分找到。

### 仅返回具有重复值的行

以下查询标识表中具有重复值的行。

```sql
 WITH dup_rows AS (
     SELECT tea, temperature,
            COUNT(*) as num_rows
     FROM teas
     GROUP BY tea, temperature
     HAVING COUNT(*) > 1)

SELECT t.id, d.tea, d.temperature
FROM teas t INNER JOIN dup_rows d
     ON t.tea = d.tea
     AND t.temperature = d.temperature;

+----+--------+-------------+
| id | tea    | temperature |
+----+--------+-------------+
|  2 | black  |         200 |
|  3 | black  |         200 |
|  4 | herbal |         212 |
|  5 | herbal |         212 |
+----+--------+-------------+
```

### 解释

大部分工作在 `dup_rows` 查询中完成。所有 `tea`/`temperature` 组合都被计数，然后使用 `HAVING` 子句仅保留出现超过一次的组合。`dup_rows` 看起来像这样：

```sql
+--------+-------------+----------+
| tea    | temperature | num_rows |
+--------+-------------+----------+
| black  |         200 |        2 |
| herbal |         212 |        2 |
+--------+-------------+----------+
```

查询第二部分中 `JOIN` 的目的是将 `id` 列拉回最终输出中。

### 查询中的关键字

*   **`WITH dup_rows`** 是 公共表表达式 的开始，它允许你在单个查询中使用多个 `SELECT` 语句。

*   **`HAVING COUNT(*) > 1`** 使用 `HAVING` 子句，它允许你对像 `COUNT()` 这样的聚合进行过滤。

*   **`teas t INNER JOIN dup_rows d`** 使用 `INNER JOIN`，它允许你将 `teas` 表和 `dup_rows` 查询组合在一起。

### 潜在扩展

要从表中删除特定的重复行，请使用 `DELETE` 语句。更多详情可在 第 5 章 找到。

## 选择另一列具有最大值的行

下表列出了员工及其完成的销售数量。你希望返回每位员工最近的销售数量，这些数量以粗体显示。



```
SELECT * FROM sales;

+------+----------+------------+-------+
| id   | employee | date       | sales |
+------+----------+------------+-------+
|    1 | Emma     | 2021-08-01 |     6 |
|    2 | Emma     | 2021-08-02 |    17 |
|    3 | Jack     | 2021-08-02 |    14 |
|    4 | Emma     | 2021-08-04 |    20 |
|    5 | Jack     | 2021-08-05 |     5 |
|    6 | Emma     | 2021-08-07 |     1 |
+------+----------+------------+-------+
```

### 解决方案

以下查询返回每位员工在其最近销售日期（即每位员工的最大日期值）的销售数量。

```
SELECT s.id, r.employee, r.recent_date, s.sales
FROM (SELECT employee, MAX(date) AS recent_date
      FROM sales
      GROUP BY employee) r
INNER JOIN sales s
           ON r.employee = s.employee
           AND r.recent_date = s.date;

+------+----------+-------------+-------+
| id   | employee | recent_date | sales |
+------+----------+-------------+-------+
|    5 | Jack     | 2021-08-05  |     5 |
|    6 | Emma     | 2021-08-07  |     1 |
+------+----------+-------------+-------+
```

### 解释

这个问题的关键在于将其分解为两个部分。第一个目标是确定每位员工的最近销售日期。这就是子查询 `r` 的输出结果：

```
+----------+-------------+
| employee | recent_date |
+----------+-------------+
| Emma     | 2021-08-07  |
| Jack     | 2021-08-05  |
+----------+-------------+
```

第二个目标是将 `id` 和 `sales` 列拉回最终输出，这是通过查询后半部分的 `JOIN` 实现的。

### 查询中的关键字

*   `GROUP BY employee` 使用了 `GROUP BY` 子句，它按 `employee` 拆分表，并为每位员工找到 `MAX(date)`。

*   `r INNER JOIN sales s` 使用了 `INNER JOIN`，它允许你将子查询 `r` 和 `sales` 表连接在一起。

### 潜在扩展

`GROUP BY` 解决方案的替代方法是使用窗口函数（`OVER` … `PARTITION BY` …）和 `FIRST_VALUE` 函数，这将返回相同的结果。更多详情可在第 8 章的“窗口函数”部分找到。

# 将多个字段的文本连接成单个字段

本节涵盖两种不同的场景：

*   将*单行*中的字段文本连接成单个值

*   将*多行*中的字段文本连接成单个值

## 连接单行中的字段文本

下表有两列，你想将它们连接成一列。

```
+----+---------+        +-----------+
| id | name    |        | id_name   |
+----+---------+        +-----------+
|  1 | Boots   |  --->  | 1_Boots   |
|  2 | Pumpkin |        | 2_Pumpkin |
|  3 | Tiger   |        | 3_Tiger   |
+----+---------+        +-----------+
```

使用 `CONCAT` 函数或连接运算符（`||`）将值组合在一起：

```
-- MySQL, PostgreSQL, and SQL Server
SELECT CONCAT(id, '_', name) AS id_name
FROM my_table;

-- Oracle, PostgreSQL, and SQLite
SELECT id || '_' || name AS id_name
FROM my_table;

+-----------+
| id_name   |
+-----------+
| 1_Boots   |
| 2_Pumpkin |
| 3_Tiger   |
+-----------+
```

### 潜在扩展

第 7 章，*运算符和函数*，涵盖了除 `CONCAT` 之外处理字符串值的其他方法，包括：

*   查找字符串的长度

*   在字符串中查找单词

*   从字符串中提取文本

## 连接多行中的字段文本

下表列出了每个人消耗的卡路里。你想将每个人的卡路里连接成单行。

```
+------+----------+      +------+----------+
| name | calories |      | name | calories |
+------+----------+      +------+----------+
| ally |       80 | ---> | ally | 80,75,90 |
| ally |       75 |      | jess | 100,92   |
| ally |       90 |      +------+----------+
| jess |      100 |
| jess |       92 |
+------+----------+
```

使用 `GROUP_CONCAT`、`LISTAGG`、`ARRAY_AGG` 或 `STRING_AGG` 等函数来创建列表。

```
SELECT name,
       GROUP_CONCAT(calories) AS calories_list
FROM workouts
GROUP BY name;

+------+---------------+
| name | calories_list |
+------+---------------+
| ally | 80,75,90      |
| jess | 100,92        |
+------+---------------+
```

此代码适用于 *MySQL* 和 *SQLite*。在其他关系数据库管理系统中，请将 `GROUP_CONCAT(calories)` 替换为以下内容：

Oracle

`LISTAGG(calories, ',')`

PostgreSQL

`ARRAY_AGG(calories)`

SQL Server

`STRING_AGG(calories, ',')`

### 潜在扩展

第 8 章中的将行聚合为单个值或列表部分详细介绍了如何使用除逗号（`,`）之外的其他分隔符、如何对值进行排序以及如何返回唯一值。

# 查找包含特定列名的所有表

假设你有一个包含许多表的数据库。你想快速找到所有包含列名中带有 `city` 一词的表。

### 解决方案

在大多数关系数据库管理系统中，有一个特殊的表包含所有表名和列名。表 10-1 显示了如何在每个关系数据库管理系统中查询该表。

每个代码块的最后一行是可选的。如果你想为特定数据库或用户缩小结果范围，可以包含它。如果省略，将返回所有表。

表 10-1. 查找包含特定列名的所有表

| 关系数据库管理系统 | 代码 |
| --- | --- |
| MySQL |  |
| Oracle |  |
| PostgreSQL, SQL Server |  |

输出将显示所有包含 `city` 一词的列名及其所在的表：

```
+------------+-------------+
| TABLE_NAME | COLUMN_NAME |
+------------+-------------+
| customers  | city        |
| employees  | city        |
| locations  | metro_city  |
+------------+-------------+
```

###### 注意

*SQLite* 没有包含所有列名的表。相反，你可以手动显示所有表，然后查看每个表中的列名：

```
.tables
pragma table_info(my_table);
```

### 潜在扩展

第 5 章，*创建、更新和删除*，涵盖了与数据库和表交互的更多方法，包括：

*   查看现有数据库

*   查看现有表

*   查看表的列

第 7 章，*运算符和函数*，涵盖了除 `LIKE` 之外搜索文本的更多方法，包括：

*   `=` 搜索精确匹配

*   `IN` 搜索多个术语

*   正则表达式 搜索模式

# 更新与另一个表 ID 匹配的表




假设你有两个表：`products` 和 `deals`。你希望用 `products` 表中具有匹配 `id` 的项目名称来更新 `deals` 表中的名称。

```
 SELECT * FROM products;

+------+--------------------+
| id   | name               |
+------+--------------------+
|  101 | Mac and cheese mix |
|  102 | MIDI keyboard      |
|  103 | Mother's day card  |
+------+--------------------+

SELECT * FROM deals;

+------+--------------+
| id   | name         |
+------+--------------+
|  102 | Tech gift    | --> MIDI keyboard
|  103 | Holiday card | --> Mother's day card
+------+--------------+
```

### 解决方案

使用 `UPDATE` 语句，通过 `UPDATE ... SET ...` 语法来修改表中的值。表 10-2 展示了如何在每种关系数据库管理系统中执行此操作。

表 10-2. 更新 ID 与另一个表匹配的表

| 关系数据库管理系统 | 代码 |
| --- | --- |
| MySQL | `UPDATE deals d, products p SET d.name = p.name WHERE d.id = p.id;` |
| Oracle | `UPDATE deals d SET name = (SELECT p.name FROM products p WHERE d.id = p.id);` |
| PostgreSQL, SQLite | `UPDATE deals SET name = p.name FROM deals d INNER JOIN products p ON d.id = p.id WHERE deals.id = p.id;` |
| SQL Server | `UPDATE d SET d.name = p.name FROM deals d INNER JOIN products p ON d.id = p.id;` |

`deals` 表现在已使用 `products` 表中的名称进行了更新：

```
 SELECT * FROM deals;

+------+-------------------+
| id   | name              |
+------+-------------------+
|  102 | MIDI keyboard     |
|  103 | Mother's day card |
+------+-------------------+
```

###### 警告

一旦执行了 `UPDATE` 语句，结果就无法撤销。例外情况是在执行 `UPDATE` 语句之前启动了事务。

### 潜在扩展

第 5 章，*创建、更新和删除* 涵盖了更多修改表的方法，包括：

*   更新数据列
*   更新数据行
*   使用查询结果更新数据行
*   向表中添加列

# 索引

### 符号

*   `!=`（不等于）运算符，比较运算符
*   `""`（双引号）
    *   列别名，区分大小写和标点的别名
    *   包围标识符，标识符，引号，字符串基础
    *   在文件中包围文本值，从文本文件向表中插入数据
*   `$$`（美元符号），在 PostgreSQL 中包围字符串，单引号的替代方案
*   `%`（百分号）
    *   取模运算符，数学运算符
    *   与 LIKE 一起使用，LIKE，LIKE
*   `''`（单引号）
    *   在字符串值中嵌入单引号，字符串基础
    *   包围字符串值，引号，字符串基础
        *   其中的转义序列，转义序列
*   `()`（圆括号）
    *   包围子查询，选择子查询
    *   指示运算顺序，逻辑运算符
*   `*`（星号）
    *   乘法运算符，数学运算符
    *   选择所有列，选择所有列
*   `+`（加号），加法运算符，运算符和函数，数学运算符
*   `,`（逗号）分隔符，SELECT 子句，从文本文件向表中插入数据，将行聚合为单个值或列表，潜在扩展
*   `-`（减号）减法运算符，数学运算符
*   `--` 单行代码注释，SELECT 语句，注释
*   `.`（点表示法），限定列
*   `/`（正斜杠）除法运算符，数学运算符
*   `/* */` 多行代码注释，引号
*   `;`（分号）结束 SQL 语句，语句
*   `<`（小于）运算符，比较运算符
*   `<=`（小于或等于）运算符，比较运算符
*   `<=>`（空值安全相等）MySQL 中的运算符，比较运算符
*   `<>`（不等于）运算符，比较运算符
*   `=`（等号）
    *   等于运算符，运算符和函数，比较运算符
    *   等值连接，NATURAL JOIN
    *   最常用的比较运算符，谓词
*   `>`（大于）运算符，比较运算符
*   `>=`（大于或等于）运算符，比较运算符
*   `\`（反斜杠）在 MySQL 中转义正则表达式，MySQL 中的正则表达式
*   `\d`（数字）在正则表达式中，MySQL 中的正则表达式，PostgreSQL 中的正则表达式
*   `_`（下划线），与 LIKE 一起使用，LIKE
*   `||`（连接）运算符，连接字符串，连接单行中的字段文本
*   `~`（波浪号）PostgreSQL 中有限的正则表达式支持，PostgreSQL 中的正则表达式

### A

*   绝对值，应用数学函数
*   聚合函数，聚合函数-数值函数
    *   将行聚合为单个值或列表，将行聚合为单个值或列表，潜在扩展
    *   COUNT，步骤 2：行的汇总
    *   在 GROUP BY 中使用多个，按多列分组
    *   与窗口函数对比，窗口函数
*   别名，别名
    *   列别名，列别名
    *   子查询别名，步骤 1：执行子查询
    *   列与表，限定表
*   ALL 关键字，DISTINCT
*   ALTER 权限，修改表
*   ALTER TABLE 语句，修改表，从表中删除列
*   模糊的列名（错误），限定列




### A

*   `AND` 运算符，多条件谓词，运算符与函数，运算符与函数，逻辑运算符

*   ANSI 标准，ANSI 标准-ANSI 标准

    *   决定在编写 SQL 代码时是否使用，ANSI 标准

    *   决定在 SQL 代码中使用哪个，ANSI 标准

*   `ARRAY_AGG` 函数，聚合函数，分组与汇总，连接多行中的字段文本

*   `AS` 关键字

    *   列别名，列别名，限定表名

    *   重命名列时使用，别名

    *   与表别名一起使用，限定表名

*   `ASCENDING` (`ASC`) 关键字，ORDER BY 子句

*   ASCII 与 Unicode 编码，Unicode 数据类型

*   赋值运算符，数学运算符

*   原子性，事务管理

*   属性，数据模型

*   `AUTOINCREMENT`，创建带有自动生成字段的表

*   `AVG` 函数，聚合函数

    *   `ROWS BETWEEN` 子句，与之配合使用，计算移动平均值

### B

*   `BETWEEN` 运算符，运算符与函数，BETWEEN

*   二进制数据类型，二进制数据类型

*   二进制值，二进制与十六进制值

    *   将外部文件存储为，外部文件（图像、文档等）

*   位，位、字节与数字

*   位运算符，数学运算符

*   `BLOB` 数据类型，二进制数据类型

*   布尔数据类型，布尔数据类型

*   `bytea` 数据类型 (PostgreSQL)，二进制数据类型

*   字节，位、字节与数字

### C

*   `CASCADE` 关键字，删除具有外键引用的表

    *   使用注意事项，删除具有外键引用的表

*   大小写不敏感

    *   SQL 中的关键字，关键字

    *   MySQL、SQL Server 和 SQLite 中的 `LIKE` 模式，LIKE

    *   MySQL 中的正则表达式，MySQL 中的正则表达式

    *   在 SQL 中，SELECT 语句

*   大小写敏感

    *   双引号中的别名，具有大小写敏感性和标点的别名

    *   Oracle 和 PostgreSQL 中的 `LIKE` 模式，LIKE

    *   PostgreSQL 中的正则表达式，PostgreSQL 中的正则表达式

*   `CASE` 语句，高级查询概念，CASE 语句-分组与汇总

    *   `PIVOT` 操作的替代方案，将一列的值拆分为多列

    *   用于替代 Oracle 的 `DECODE` 函数，ANSI 标准

*   大小写，更改字符串的大小写，更改字符串的大小写

*   `CAST` 函数

    *   将字符串转换为日期时间数据类型，CAST 函数

    *   转换为数值数据类型，将数据转换为数值数据类型-将数据转换为数值数据类型

    *   转换为字符串数据类型，将数据转换为字符串数据类型

    *   引用日期值，日期值

    *   引用日期时间值，日期和时间值

    *   引用时间值，时间值

*   `CHAR` 数据类型，字符数据类型

*   字符数据类型，字符数据类型

    *   ASCII 与 Unicode 编码，Unicode 数据类型

    *   Unicode 编码，Unicode 数据类型

    *   `VARCHAR`、`CHAR` 和 `TEXT`，字符数据类型

*   字符，修剪字符串周围的字符，修剪字符串周围不需要的字符-从字符串的左侧或右侧移除字符

*   `CHARINDEX` 函数，在字符串中搜索文本

*   `CHECK` 约束，约束：使用 CHECK 限制列中的值

    *   `DROP CHECK` 和 `DROP CONSTRAINT`，删除约束

*   子句，SELECT 语句，子句，子语言，查询基础

    *   其中的运算符和函数，运算符与函数

    *   `SELECT` 语句中子句的顺序，SELECT 语句

    *   `SELECT` 语句中的执行顺序，执行顺序

    *   使用六个主要子句的示例查询，查询基础

*   云，托管在云上的数据库，将数据库工具连接到数据库

*   基于云的存储解决方案

    *   需要对其执行 SQL 查询，为什么使用 SQL？

*   `COALESCE` 函数，ORDER BY 子句，如果存在空值则返回替代值，在数据序列中填充缺失的行

*   本书中的代码示例，使用代码示例

*   列别名，结果表，连接表

    *   具有大小写敏感性和标点，具有大小写敏感性和标点的别名

    *   创建，列别名

    *   与表别名的区别，限定表名

    *   在 `SELECT` 子句中与子查询一起使用，选择子查询

*   列名，搜索，解决方案

*   列，数据模型

    *   向表中添加列，向表中添加列

    *   从表中删除列，从表中删除列

    *   在 SQLite 输出中显示列名，SQLite

    *   显示表的列，显示表的列

    *   在 `WHERE` 子句中按列筛选，WHERE 子句

    *   多列，计算唯一组合，COUNT 和 DISTINCT

    *   多列，在 `GROUP BY` 中，按多列分组




*   合格列名，合格列
    *   重命名，重命名列
    *   使用别名重命名，别名
    *   更新其中的数据，更新列数据

*   命令提示符，什么是终端窗口？
    *   用于 MySQL，MySQL
    *   用于 Oracle，Oracle
    *   用于 PostgreSQL，PostgreSQL
    *   用于 SQL Server，SQL Server
    *   用于 SQLite，SQLite

*   注释，注释

*   `COMMIT` 命令，事务管理
    *   使用其确认更改，在 COMMIT 前仔细检查更改
    *   之后无法 `ROLLBACK`，在 COMMIT 前仔细检查更改

*   公共表表达式 (CTEs)，公共表表达式-返回子行的所有父行
    *   非递归，公共表表达式-CTE 与子查询
    *   递归，递归 CTE-返回子行的所有父行
    *   与子查询对比，CTE 与子查询-CTE 与子查询
        *   CTE 的优势，CTE 与子查询

*   比较运算符，比较运算符-`LIKE`
    *   `BETWEEN`，BETWEEN
    *   `EXISTS`，EXISTS
    *   `IN`，IN
    *   `IS NULL`，IS NULL
    *   关键字，比较运算符
    *   `LIKE`，LIKE
    *   符号，比较运算符

*   复合索引，创建索引以加速查询

*   复合键，指定主键

*   `CONCAT` 函数，连接单行中的字段文本

*   连接字符串
    *   `CONCAT` 函数，连接字符串
    *   将多个字段的文本连接成单个字段，将多个字段的文本连接成单个字段-潜在扩展
        *   连接多行中字段的文本，连接多行中字段的文本-潜在扩展
        *   连接单行中字段的文本，连接单行中的字段文本
    *   `||`（连接）运算符，连接字符串

*   条件语句，谓词，WHERE 子句，比较运算符
    *   （另见谓词）

*   连接（数据库）
    *   将数据库工具连接到数据库，将数据库工具连接到数据库
    *   为 Python 设置，步骤 2：在 Python 中设置数据库连接-步骤 3：在 Python 中编写 SQL 代码
    *   为 R 设置，将 R 连接到数据库-步骤 3：在 R 中编写 SQL 代码

*   常量，数据类型
    *   （另见字面量）

*   `CONSTRAINT` 关键字，创建带约束的表

*   约束，创建带约束的表，指定主键，显示、添加、修改和删除约束-删除约束
    *   向表中添加，添加约束
    *   删除列前删除，从表中删除列
    *   从表中删除，删除约束
    *   显示表的约束，显示表的约束
    *   外键，删除带有外键引用的表，删除带有外键引用的表
    *   修改表中的约束，修改约束
    *   不允许列中出现 `NULL` 值，约束：使用 NOT NULL 禁止列中出现 NULL 值
    *   要求列中的值唯一，约束：使用 UNIQUE 要求列中的值唯一
    *   限制列中的值，约束：使用 CHECK 限制列中的值
    *   设置列中的默认值，约束：使用 DEFAULT 设置列中的默认值
    *   指定外键，指定外键
    *   指定主键，指定主键

*   `CONVERT` 函数，STR_TO_DATE、TO_DATE 和 CONVERT 函数

*   相关子查询，选择子查询
    *   性能问题，相关子查询的性能问题

*   `COUNT` 函数，步骤 2：行的汇总，聚合函数
    *   `HAVING` 子句引用，HAVING 子句
    *   查询中的 `HAVING COUNT`，查询中的关键字
    *   与 `DISTINCT` 一起使用，COUNT 和 DISTINCT，潜在扩展

*   SQL 中从 1 开始计数，在字符串中搜索文本

*   `CREATE` 语句
    *   用于数据库，创建数据库
    *   用于索引，创建索引以加速查询
    *   执行权限，创建数据库，创建简单表，创建索引以加速查询，视图
    *   用于表，创建简单表，创建尚不存在的表
    *   用于视图，视图

*   创建、读取、更新和删除（参见 CRUD 操作）

*   `CROSS JOIN`，连接表，连接表，连接基础，CROSS JOIN 和自连接
    *   语法，连接表

*   CRUD 操作，SQL 查询，创建、更新和删除-使用 ROLLBACK 撤销更改
    *   用于数据库，数据库-创建表
    *   用于索引，索引-删除索引
    *   用于表，创建表-删除带有外键引用的表





### C

*   与事务管理一起使用，事务管理-使用 ROLLBACK 撤销更改
*   用于视图，视图-删除视图
*   CSV 文件，将数据从文件插入表中，从文本文件向表中插入数据-缺失数据和 NULL 值
*   CTE（参见公用表表达式）
*   CUBE 关键字，CUBE
*   获取当前日期或时间，返回当前日期或时间-添加或减去日期或时间间隔
*   `CURRENT_DATE` 函数，表达式，返回当前日期或时间
*   `CURRENT_TIME` 函数，返回当前日期或时间
*   `CURRENT_TIMESTAMP` 函数，返回当前日期或时间

### D

*   数据分析工作流，其他编程语言
*   数据控制语言 (DCL)，子语言
*   数据定义语言 (DDL)，子语言
*   数据操作语言 (DML)，子语言
*   数据模型，数据模型-数据模型，数据库
    *   与模式的对比，数据模型与模式
*   数据查询语言 (DQL)，子语言
*   数据类型，数据类型-二进制数据类型
    *   为列选择数据类型，如何选择数据类型
    *   列的数据类型，创建表
    *   日期时间数据，日期时间数据-SQLite 日期时间数据类型
        *   日期时间数据类型，日期时间数据类型-SQLite 日期时间数据类型
    *   数值数据，数值数据-位、字节与数字
        *   十进制数据类型，十进制数据类型
        *   浮点数据类型，浮点数据类型
        *   整数数据类型，整数数据类型-十进制数据类型
    *   其他数据，其他数据-二进制数据类型
        *   布尔数据类型，布尔数据类型
        *   外部文件，外部文件（图像、文档等）-二进制数据类型
    *   字符串数据，字符串数据-日期时间数据
        *   字符数据类型，字符数据类型-字符数据类型
        *   Unicode 数据类型，Unicode 数据类型
*   数据库驱动程序，数据库工具
    *   为 Python 安装驱动程序，步骤 1：为 Python 安装数据库驱动程序
    *   为 R 安装驱动程序，步骤 1：为 R 安装数据库驱动程序
*   数据库文件，将数据库工具连接到数据库
*   数据库管理系统 (DBMS)，数据库管理系统 (DBMS)
*   数据库对象，数据库
*   数据库工具，在哪里可以编写 SQL 代码？，数据库工具-将数据库工具连接到数据库
    *   工具比较，数据库工具
    *   连接到数据库，将数据库工具连接到数据库
*   数据库，数据模型，数据库-创建表
    *   关于数据库，什么是数据库？
    *   创建数据库，将数据库工具连接到数据库，创建数据库
    *   数据模型，数据模型
    *   数据模型与模式，数据模型与模式
    *   删除数据库，删除数据库
    *   显示当前数据库名称，显示当前数据库名称
    *   显示现有数据库名称，显示现有数据库名称
    *   NoSQL，NoSQL
    *   用数据库名限定表，限定表
    *   查询数据库，查询基础
    *   数据库模式，数据库
    *   在 MySQL 中显示，MySQL
    *   在 Oracle 中显示，Oracle
    *   在 PostgreSQL 中显示，PostgreSQL
    *   在 SQL Server 中显示，SQL Server
    *   在 SQLite 中显示，SQLite
    *   SQL 数据库，SQL
    *   切换到另一个数据库，切换到另一个数据库
*   `DATE` 数据类型，数据类型
*   `DATE` 关键字，日期值
*   `DATEDIFF` 函数，查找日期差
*   日期，日期时间数据
    *   将字符串转换为日期数据类型，STR_TO_DATE、TO_DATE 和 CONVERT 函数
    *   数据类型（参见日期时间数据类型）
    *   日期格式，STR_TO_DATE、TO_DATE 和 CONVERT 函数
    *   不同 RDBMS 中的日期单位，提取日期或时间的一部分
    *   日期值，日期值
    *   日期时间格式说明符，STR_TO_DATE、TO_DATE 和 CONVERT 函数
    *   使用递归 CTE 填充缺失日期，在数据序列中填充缺失行-返回子行的所有父行
*   日期时间数据，日期时间数据-SQLite 日期时间数据类型
*   `DATETIME` 数据类型，MySQL 日期时间数据类型
*   日期时间函数，函数，日期时间数据，日期时间函数-将日期函数应用于字符串列
    *   将字符串转换为日期时间数据类型，将字符串转换为日期时间数据类型-将日期函数应用于字符串列
        *   将日期函数应用于字符串列，将日期函数应用于字符串列
        *   使用 `CAST` 函数，CAST 函数
        *   使用 `STRING_TO_DATE`、`TO_DATE` 和 `CONVERT`，STR_TO_DATE、TO_DATE 和 CONVERT 函数
    *   确定日期是星期几，确定日期是星期几




### D

*   提取日期或时间的某一部分，提取日期或时间的某一部分-提取日期或时间的某一部分
*   查找两个日期之间的差异，查找日期差异
*   查找两个日期时间之间的差异，查找日期时间差异
*   查找两个时间之间的差异，查找时间差异
*   返回当前日期或时间，返回当前日期或时间-添加或减去日期或时间间隔
*   将日期四舍五入到最近的时间单位，将日期四舍五入到最近的时间单位
*   在 SQLite 中，SQLite 日期时间数据类型
*   减去日期或时间间隔，添加或减去日期或时间间隔
*   `DATETIME` 关键字，日期和时间值
*   日期时间值，日期时间值-日期和时间值
    *   日期和时间值，日期和时间值
    *   日期值，日期值
    *   日期时间数据类型，日期时间数据类型-SQLite 日期时间数据类型
    *   时间值，时间值
*   DB 文件（参见数据库文件）
*   DCL（数据控制语言），子语言
*   DDL（数据定义语言），子语言
*   `DECIMAL` 数据类型，浮点数据类型
*   十进制数
    *   十进制数据类型，十进制数据类型
    *   十进制值，十进制值
*   声明式编程，与其他语言的比较
*   `DEFAULT` 约束，约束：使用 DEFAULT 为列设置默认值
*   `DELETE` 语句，创建尚不存在的表，从表中删除行，在 COMMIT 前仔细检查更改，使用 ROLLBACK 撤销更改
    *   其中的运算符和函数，运算符和函数
*   `DENSE_RANK` 函数，对表中的行进行排名
    *   与 `ROW_NUMBER` 和 `RANK` 的比较，对表中的行进行排名
*   派生表，来自子查询
*   `DESCENDING` (`DESC`) 关键字，ORDER BY 子句
*   数字，位、字节与数字
*   `DISTINCT` 关键字，DISTINCT，返回所有唯一组合
    *   与 `COUNT` 一起使用，步骤 2：行的汇总
    *   在 `SELECT` 子句中与 `COUNT` 一起使用，COUNT 和 DISTINCT，潜在扩展
*   分布式数据处理框架，类 SQL 接口，为什么选择 SQL？
*   DML（数据操作语言），子语言
*   文档，存储以在 SQL 中使用，外部文件（图像、文档等）
*   `DOUBLE` 数据类型，浮点数据类型
*   双精度（浮点数据类型），浮点数据类型
*   DQL（数据查询语言），子语言
*   `DROP` 语句
    *   `DROP CHECK` 和 `DROP CONSTRAINT`，删除约束
    *   用于数据库，删除数据库
    *   用于索引，删除索引
    *   用于表，创建尚不存在的表，删除表
    *   用于视图，删除视图
*   重复项
    *   使用 `UNION` 排除重复行，UNION
    *   查找包含重复值的行，查找包含重复值的行-查询中的关键字
    *   使用 `UNION ALL` 保留重复行，UNION ALL
    *   使用 `DISTINCT` 从结果中移除重复行，DISTINCT，返回所有唯一组合

### E

*   `ESCAPE` 关键字，LIKE
*   转义序列
    *   仅适用于用单引号括起来的字符串，不适用于美元符号 (`$$`)，转义序列
*   字符串中的转义序列，转义序列
*   `EXCEPT` 运算符，EXCEPT 和 INTERSECT
    *   执行顺序，INTERSECT
*   `EXISTS` 运算符，EXISTS
    *   与 `JOIN` 的比较，EXISTS
    *   `NOT EXISTS`，EXISTS，IN
*   表达式，表达式
    *   （另请参阅公共表表达式）
*   SQL 的扩展，与其他语言的比较
*   外部文件（图像、文档等），外部文件（图像、文档等）
*   `EXTRACT` 函数，将日期函数应用于字符串列

### F

*   `FALSE` 和 `TRUE` 值，布尔数据
*   桌面文件路径（示例），将文本文件中的数据插入表
*   过滤数据
    *   `WHERE` 子句的替代方案，过滤数据的其他方式
    *   使用 `HAVING` 子句，HAVING 子句
    *   使用 `WHERE` 子句，WHERE 子句-为什么在 WHERE 子句中使用子查询？
        *   对列进行过滤，WHERE 子句
        *   对子查询进行过滤，对子查询进行过滤-为什么在 WHERE 子句中使用子查询？
*   `FIRST_VALUE` 函数，返回每组中的第一个值
*   定点数，十进制数据类型
*   `FLOAT` 数据类型，浮点数据类型
*   浮点数据类型，浮点数据类型
*   浮点值，浮点值
*   外键，数据模型
    *   删除具有外键引用的表，删除具有外键引用的表
    *   指定，指定外键
*   常见问题解答 (FAQ)，我该如何...？-潜在扩展
    *   将多个字段的文本连接成单个字段，将多个字段的文本连接成单个字段
        *   来自单行中的字段，连接单行中的字段文本



### G

*   `go` 命令 (SQL Server)，SQL Server

*   `GREATEST` 函数，聚合函数

*   `GROUP BY` 子句，SELECT 语句，子句，GROUP BY 子句-步骤 2：行的汇总，GROUP BY 基础-ROLLUP、CUBE 和 GROUPING SETS

    *   将行聚合为单个值或列表，将行聚合为单个值或列表

    *   行的收集，步骤 1：行的收集

    *   按多列分组，按多列分组

    *   后跟 `HAVING` 子句，HAVING 子句

    *   非聚合列，聚合函数

    *   在 SELECT 语句中的执行顺序，执行顺序

    *   在查询中选择具有最大值的行，查询中的关键字

    *   使用时的步骤，步骤 2：行的汇总

    *   按组汇总行，步骤 2：行的汇总

    *   用于创建汇总表，GROUP BY 基础

*   分组与汇总，高级查询概念，分组与汇总-窗口函数

    *   `GROUP BY` 子句，GROUP BY 基础

    *   使用 `ROLLUP`、`CUBE` 和 `GROUPING SETS`，ROLLUP、CUBE 和 GROUPING SETS

        *   `CUBE` 关键字，CUBE

        *   `GROUPING SETS` 关键字，GROUPING SETS

        *   `ROLLUP` 关键字，ROLLUP

*   `GROUPING SETS` 关键字，GROUPING SETS

*   `GROUP_CONCAT` 函数，聚合函数，将行聚合为单个值或列表，连接多行中的字段文本

*   GUI（图形用户界面）

    *   在数据库工具中，在哪里可以编写 SQL 代码？

    *   使用数据库工具 GUI 修改表，从表中删除列

### H

*   `HAVING` 子句，SELECT 语句，HAVING 子句-HAVING 子句

    *   过滤 `GROUP BY` 的结果，HAVING 子句

    *   查询中的 `HAVING COUNT`，查询中的关键字

    *   运算符和函数，运算符和函数

    *   在 SELECT 语句中的执行顺序，执行顺序

    *   在查找重复值的查询中，解释

    *   必须跟在 `GROUP BY` 之后，HAVING 子句

    *   与 `SELECT` 一起使用，执行顺序，HAVING 子句

    *   用于过滤数据，过滤数据的其他方式

    *   `WHERE` 与之对比，HAVING 子句

*   十六进制值，二进制和十六进制值

*   Homebrew 包管理器 (Linux 和 macOS)，什么是终端窗口？

*   如何...（参见常见问题）

### I

*   标识符，标识符

    *   用双引号 (`""`) 括起来，引号

    *   命名，标识符

*   `IF EXISTS` 关键字，删除表

*   `IF NOT EXISTS` 关键字，创建尚不存在的表

*   图像，数据类型

    *   在外部文件中，外部文件（图像、文档等）

*   不可变性，主键，指定主键

*   命令式编程，与其他语言的比较

*   `IN` 运算符，IN

    *   `NOT IN`，逻辑运算符，IN

*   索引，索引-删除索引




### I

*   索引
    *   书籍索引与 SQL 索引对比，`Book Index Versus SQL Index Comparison`
    *   创建索引以加速查询，`Create an Index to Speed Up Queries`
    *   删除索引，`Delete an index`
    *   限制索引数量，`Book Index Versus SQL Index Comparison`

*   `INNER JOIN`，`JOIN variations`，`Joining Tables`，`Joining Tables`，`INNER JOIN`-`LEFT JOIN, RIGHT JOIN, and FULL OUTER JOIN`
    *   在查询中查找重复值，`Keywords in the query`
    *   在查询中选择具有最大值的行，`Keywords in the query`

*   `INSERT` 语句，`Create a Simple Table`，`Insert the Results of a Query into a Table`，`Add rows to a table`
    *   其中的运算符和函数，`Operators and Functions`

*   安装，关系数据库管理系统，`What Is a Terminal Window?`

*   `INSTR` 函数，`Search for Text in a String`

*   `INTEGER` 数据类型，`Create a Simple Table`，`Data Types`，`How to Choose a Data Type`，`SQLite datetime data types`

*   整数
    *   除以整数，`Math Operators`
    *   整数数据类型，`Integer Data Types`
    *   整数值，`Integer values`
    *   整数数据类型示例，`How to Choose a Data Type`

*   `INTERSECT` 运算符，`INTERSECT`
    *   执行顺序，`INTERSECT`

*   时间间隔
    *   `INTERVAL` 数据类型，`Other Data`
    *   减去日期或时间间隔，`Add or Subtract a Date or Time Interval`

*   `IS NOT NULL` 运算符，`IS NULL`

*   `IS NULL` 运算符，`Predicates`，`IS NULL`

### J

*   连接，`Joining Tables`-`Joining Tables`
    *   基础知识，`Join basics`
    *   `CROSS JOIN`，`CROSS JOIN and Self Join`
    *   在重复行查询中，`Explanation`
    *   `EXISTS` 与 `JOIN` 对比，`EXISTS`
    *   `FULL OUTER JOIN`，`FULL OUTER JOIN`
    *   `INNER JOIN`，`Join Basics and INNER JOIN`，`INNER JOIN`-`LEFT JOIN, RIGHT JOIN, and FULL OUTER JOIN`
    *   `JOIN` 子句，`Joining Tables`
        *   详解，`Joining Tables`
    *   连接条件，`Joining Tables`
    *   `JOIN` 默认为 `INNER JOIN`，`JOIN variations`，`Joining Tables`
    *   连接类型，`Joining Tables`
    *   `JOIN` 与 `UNION` 对比，`Union Operators`
    *   `JOIN … ON …` 语法，`JOIN … ON …`，`INNER JOIN`
    *   `LEFT JOIN`，`LEFT JOIN, RIGHT JOIN, and FULL OUTER JOIN`
    *   在查询中选择具有最大值的行，`Explanation`
    *   用连接重写子查询，`Performance issues with correlated subqueries`，`Why Use a Subquery in the FROM Clause?`
    *   `RIGHT JOIN`，`RIGHT JOIN`
    *   自连接，`Self join`-`Union Operators`
    *   连接表的语法，`Joining Tables`
    *   `USING` 和 `NATURAL JOIN` 快捷方式，`USING and NATURAL JOIN`-`NATURAL JOIN`
    *   使用连接代替相关子查询，`Selecting Subqueries`
    *   在 `FROM` 子句中使用 `JOIN` 子句，`From Multiple Tables`

### K

*   关键字，`The SELECT Statement`，`Keywords`，`Sublanguages`
    *   SQL 中关键字不区分大小写，`Keywords`
    *   运算符作为关键字，`Operators`

### L

*   `LAG` 函数，`Return the Prior Row Value`，`Fill in missing rows in a sequence of data`

*   `LAST_VALUE` 函数，`Return the First Value in Each Group`

*   `LEAD` 函数，`Return the Prior Row Value`

*   `LEAST` 函数，`Aggregate Functions`

*   `LEFT JOIN`，`Joining Tables`，`LEFT JOIN`，`Fill in missing rows in a sequence of data`

*   `LEFT OUTER JOIN`，`LEFT JOIN`

*   `LENGTH` 函数，`Find the Length of a String`，`Convert Data to a String Data Type`
    *   SQL Server 中的 `LEN` 函数，`Convert Data to a String Data Type`

*   `LIKE` 运算符，`Comparison Operators`，`LIKE`
    *   SQL Server 中有限的正则表达式支持，`Regular expressions in SQL Server`
    *   `NOT LIKE`，`LIKE`
    *   在字符串中搜索文本，`Search for Text in a String`

*   `LIMIT` 子句，`Other Ways to Filter Data`，`The LIMIT Clause`

*   `LISTAGG` 函数，`Aggregate Functions`，`Grouping and Summarizing`，`Concatenate Text from Fields in Multiple Rows`

*   字面量，`Data Types`

*   `localhost`，`Step 2: Set up a database connection in Python`，`Step 2: Set up a database connection in R`

*   逻辑运算符，`Logical Operators`

*   `LOWER` 函数，`Change the Case of a String`

*   `LTRIM` 和 `RTRIM` 函数，`Remove characters from the left or right side of a string`

### M

*   数学函数，`Apply Math Functions`

*   数学运算符，`Math Operators`

*   `MAX` 函数，`Aggregate Functions`，`Aggregate Functions`，`Grouping by multiple columns`

*   Microsoft SQL Server（参见 SQL Server）

*   `MIN` 函数，`Aggregate Functions`，`Aggregate Functions`

*   缺失数据
    *   来自 CSV 文件，关系数据库管理系统的解释，`Missing Data and NULL Values`
    *   用另一个值替换缺失值，`Constraint: Setting default values in a column with DEFAULT`




### N

*   MongoDB，NoSQL
*   MySQL
    *   MySQL Workbench，数据库工具
    *   模式与数据库，数据模型与模式
    *   使用其编写 SQL 代码，MySQL
*   命名约定
    *   列别名，区分大小写和标点的别名
    *   标识符，标识符
*   `NATURAL JOIN`，连接表
    *   使用注意事项，`NATURAL JOIN`
    *   用于替代`INNER JOIN`，`NATURAL JOIN`
*   非关联子查询，选择子查询
*   非递归 CTE，公用表表达式
*   NoSQL，NoSQL
*   `NOT NULL`约束，约束：使用 NOT NULL 禁止列中出现 NULL 值，指定主键
*   `NOT`运算符，逻辑运算符
*   `NTH_VALUE`函数，返回每组中的第二个值
*   `NULL`值，谓词
    *   允许列中出现，约束：使用 NOT NULL 禁止列中出现 NULL 值
    *   来自 CSV 文件，关系数据库管理系统的解释，缺失数据与 NULL 值
    *   `IS NULL`和`IS NOT NULL`运算符，`IS NULL`
    *   `NOT IN`与`NOT EXISTS`运算符，`IN`
    *   `NULL`和`NOT NULL`列约束，约束：使用 NOT NULL 禁止列中出现 NULL 值
    *   空值函数，空值函数
    *   `NULL`字面量，数据类型
    *   由`COALESCE`函数替代，ORDER BY 子句
*   数值数据，数值数据-位、字节与数字
    *   比较数值列与字符串列，将数据转换为数值数据类型
    *   十进制数据类型，十进制数据类型
    *   浮点数据类型，浮点数据类型
    *   整数数据类型，整数数据类型
    *   数值，数值
*   数值函数，函数，数值数据，数值函数-将数据转换为数值数据类型
    *   `CAST`，转换为数值数据类型，将数据转换为数值数据类型-将数据转换为数值数据类型
    *   生成随机数，生成随机数
    *   数学运算，应用数学函数
    *   四舍五入与截断数字，四舍五入与截断数字
*   `NVARCHAR`数据类型，Unicode 数据类型
    *   `VARCHAR`与之对比，Unicode 数据类型

### O

*   对象关系映射器（ORM），步骤 3：在 Python 中编写 SQL 代码
*   `ON`子句，`JOIN … ON …`
    *   `JOIN … ON …`语法，其中的多个条件，`INNER JOIN`
    *   其中的运算符，运算符与函数
    *   在连接中用`USING`替代，`USING`
*   运算符，运算符与函数-数学运算符
    *   比较运算符，比较运算符-`LIKE`
    *   与函数对比，运算符与函数
    *   在连接条件中，连接表
    *   逻辑运算符，逻辑运算符
    *   数学运算符，数学运算符
    *   最常用的，运算符与函数
    *   与谓词对比，比较运算符
    *   集合运算符，集合运算符-`INTERSECT`
    *   用于组合谓词，多个谓词
*   `OR`运算符，多个谓词，运算符与函数，逻辑运算符，逻辑运算符
*   Oracle
    *   与其他关系数据库管理系统对比，数据库管理系统（DBMS）
    *   Oracle SQL Developer，数据库工具
    *   过程化 SQL（PL/SQL），与其他语言的比较
    *   模式与用户，数据模型与模式
    *   使用其编写 SQL 代码，Oracle
*   Oracle 数据库（参见 Oracle）
*   `ORDER BY`子句，SELECT 语句，ORDER BY 子句-ORDER BY 子句，窗口函数
    *   按字母升序排序，ORDER BY 子句
    *   不能在子查询中使用，ORDER BY 子句
    *   在 SELECT 语句中的执行顺序，执行顺序
    *   按 SELECT 中未出现的列或表达式排序，ORDER BY 子句
    *   按降序排序，ORDER BY 子句
    *   在 UNION 查询中，UNION 与其他子句
*   执行顺序
    *   SELECT 和 HAVING 子句，HAVING 子句
    *   SELECT 语句，执行顺序
    *   集合运算符，`INTERSECT`
*   `OVER`关键字，窗口函数
*   `OVER … PARTITION BY …`语法，窗口函数，潜在扩展

### P

*   pandas 数据框，步骤 3：在 Python 中编写 SQL 代码
*   `PARTITION BY`关键字，窗口函数，计算累计总和
*   密码
    *   连接数据库工具，将数据库工具连接到数据库
    *   Python 连接数据库，步骤 2：在 Python 中设置数据库连接
    *   R 连接数据库，步骤 2：在 R 中设置数据库连接
*   模式匹配
    *   `LIKE`运算符，`LIKE`
        *   （另请参阅正则表达式）
*   性能
    *   关联子查询的问题，关联子查询的性能问题
    *   优化代码，为什么在 WHERE 子句中使用子查询？
    *   使用索引加速查询，创建索引以加速查询




### P

*   `PIVOT` 操作，将一列的值拆分为多列-将多列的值列在单列中
    *   `CASE` 语句作为其替代方案，将一列的值拆分为多列

*   行转列与列转行，高级查询概念，行转列与列转行-将多列的值列在单列中
    *   将一列的值拆分为多列，将一列的值拆分为多列-将多列的值列在单列中
    *   将多列的值列在单列中，将多列的值列在单列中-将多列的值列在单列中

*   `PL/SQL`（过程化语言 SQL），与其他语言的比较

*   `POSITION` 函数，在字符串中搜索文本

*   POSIX 语法，正则表达式，Oracle 中的正则表达式，PostgreSQL 中的正则表达式

*   PostgreSQL
    *   与其他关系数据库管理系统的比较，数据库管理系统（DBMS）
    *   默认数据库 `postgres`，删除数据库
    *   `pgAdmin`，数据库工具
    *   使用其编写 SQL 代码，PostgreSQL

*   精度，十进制数据类型
    *   双精度浮点数据类型，浮点数据类型
    *   单精度浮点数据类型，浮点数据类型

*   谓词，谓词，WHERE 子句
    *   使用运算符组合多个谓词，多个谓词
    *   运算符与谓词，比较运算符

*   主键，数据模型，创建具有主键和外键的表-指定主键
    *   最佳实践，指定主键
    *   引用主键的外键，指定外键

*   编程语言
    *   SQL 与其他语言的比较，与其他语言的比较
    *   在其他语言中编写 SQL 代码，在哪里可以编写 SQL 代码？，其他编程语言-步骤 3：在 R 中编写 SQL 代码
        *   Python，将 Python 连接到数据库-将 R 连接到数据库
        *   R，将 R 连接到数据库-步骤 3：在 R 中编写 SQL 代码

*   列别名中的标点符号，区分大小写和标点符号的别名

*   Python，与其他语言的比较
    *   连接到数据库，将 Python 连接到数据库-步骤 3：在 Python 中编写 SQL 代码
    *   连接到关系数据库管理系统并在其中编写 SQL 代码，在哪里可以编写 SQL 代码？
    *   `SQLAlchemy` 包，步骤 3：在 Python 中编写 SQL 代码
    *   在 Python 中使用 SQL，第四版更新
    *   在 Python 中编写 SQL 代码，步骤 3：在 Python 中编写 SQL 代码-将 R 连接到数据库

### Q

*   限定列名，限定列，结果表

*   限定表名，限定表

*   查询，SQL 查询-数据模型，查询基础-LIMIT 子句
    *   基础，查询基础
    *   使用 `UNION` 组合查询，UNION
    *   创建视图以保存查询结果，创建视图以保存查询结果
    *   将查询结果插入表中，将查询结果插入表中
    *   通过创建索引来加速查询，创建索引以加速查询
    *   使用查询结果更新行，使用查询结果更新数据行

*   高级查询概念，高级查询概念-将多列的值列在单列中
    *   `CASE` 语句，CASE 语句-分组与汇总
    *   分组与汇总，分组与汇总-窗口函数
    *   行转列与列转行，行转列与列转行-将多列的值列在单列中
    *   窗口函数，窗口函数-计算累计总和

*   SQL 中的引号，引号

### R

*   R 语言
    *   连接到数据库，将 R 连接到数据库-步骤 3：在 R 中编写 SQL 代码
    *   连接到关系数据库管理系统并在其中编写 SQL 代码，在哪里可以编写 SQL 代码？
    *   在 R 中使用 SQL，第四版更新
    *   在 R 中编写 SQL 代码，步骤 3：在 R 中编写 SQL 代码

*   随机数生成器，生成随机数

*   范围
    *   `RANGE BETWEEN` 与 `ROWS BETWEEN`，计算累计总和
    *   使用 `BETWEEN` 测试值是否在范围内，BETWEEN

*   `RANK` 函数，对表中的行进行排名
    *   与 `ROW_NUMBER` 和 `DENSE_RANK` 的比较，对表中的行进行排名

*   关系数据库管理系统软件，在哪里可以编写 SQL 代码？

*   关系数据库管理系统
    *   ANSI SQL 与特定关系数据库管理系统的 SQL，ANSI 标准
    *   比较，数据库管理系统（DBMS）
    *   决定使用哪个关系数据库管理系统，选择哪个关系数据库管理系统？
        *   MySQL，MySQL
        *   Oracle，Oracle
        *   PostgreSQL，PostgreSQL
        *   SQL Server，SQL Server
        *   SQLite，SQLite
    *   定义，数据库管理系统（DBMS）
    *   使用 `SQLAlchemy`，步骤 3：在 Python 中编写 SQL 代码
    *   SQL 语法的差异，数据库管理系统（DBMS），潜在扩展
    *   使用其编写 SQL 代码，关系数据库管理系统软件




### S

*   `scale`，十进制数据类型

*   `schemas`，数据库
    *   数据模型与模式，数据模型与模式
    *   使用模式名称限定表，限定表
    *   在 SQL 数据库中，SQL
    *   在关系数据库管理系统中的不同定义，数据模型与模式

*   `SELECT`子句，SELECT 语句，子句，SELECT 子句-FROM 子句
    *   列别名，列别名
        *   区分大小写和标点的别名，区分大小写和标点的别名
    *   `COUNT`和`DISTINCT`，COUNT 和 DISTINCT
    *   `DISTINCT`，DISTINCT
    *   运算符和函数，运算符和函数
    *   `SELECT`语句中的执行顺序，执行顺序
    *   限定列，限定列
    *   限定表，限定表
    *   选择子查询，选择子查询-DISTINCT

*   `SELECT`语句，SELECT 语句，语句，提交前仔细检查更改
    *   子句，SELECT 语句，子句
    *   使用`UNION`合并两个或多个结果，UNION
    *   运算符和函数，运算符和函数

*   自连接，连接表，自连接-联合运算符

*   半连接，EXISTS

*   分隔符，将行聚合为单个值或列表，潜在扩展

*   `SIMILAR TO`，PostgreSQL 中有限的正则表达式支持，PostgreSQL 中的正则表达式

*   单精度（浮点数据类型），浮点数据类型

*   `SMALLINT`数据类型，如何选择数据类型

*   排序
    *   升序和降序，ORDER BY 子句
    *   按`SELECT`列表中未包含的列和表达式排序，ORDER BY 子句

*   SQL
    *   关于，SQL
    *   与其他编程语言的比较，与其他语言的比较
    *   在数据领域中的核心作用，为什么选择 SQL？
    *   语言概述，子语言




*   在线搜索语法，数据库管理系统 (DBMS)
    *   子语言，子语言
*   SQL Server，数据库管理系统 (DBMS)
    *   与其他关系数据库管理系统的比较，数据库管理系统 (DBMS)
    *   默认数据库 master，删除数据库
    *   SQL Server Management Studio，数据库工具
    *   使用其编写 SQL 代码，SQL Server
*   SQL 语句，SQL 语句
*   SQLAlchemy 包 (Python)，步骤 3：在 Python 中编写 SQL 代码
*   SQLite
    *   与其他关系数据库管理系统的比较，数据库管理系统 (DBMS)
    *   存储在外部文件中的数据库，显示现有数据库的名称
    *   DB Browser for SQLite，数据库工具
    *   设置最快的关系数据库管理系统，选择哪个关系数据库管理系统？
*   星型模式，数据库
*   周五从奶奶的自制燕麦粥开始（子句助记符），SELECT 语句
*   START TRANSACTION，事务管理
*   语句，SQL 语句，语句
    *   其中的子句，子句
*   字符串函数，函数，字符串数据，字符串函数-将数据转换为字符串数据类型
    *   更改字符串的大小写，更改字符串的大小写
    *   连接字符串，连接字符串
    *   转换为字符串数据类型，将数据转换为字符串数据类型
    *   从字符串中删除文本，从字符串中删除文本
    *   提取字符串的一部分，提取字符串的一部分
    *   查找字符串的长度，查找字符串的长度
    *   替换字符串中的文本，替换字符串中的文本
    *   在字符串中搜索文本，在字符串中搜索文本
    *   修剪字符串周围不需要的字符，修剪字符串周围不需要的字符-从字符串的左侧或右侧移除字符
    *   使用正则表达式，使用正则表达式-将数据转换为字符串数据类型
*   字符串，字符串数据-日期时间数据
    *   转换为十进制以与数字比较，将数据转换为数值数据类型
    *   字符数据类型，字符数据类型
    *   比较字符串列与数值列，将数据转换为数值数据类型
    *   转换为日期时间数据类型，将字符串转换为日期时间数据类型-对字符串列应用日期函数
    *   用单引号 ('') 括起来，引号
    *   字符串到日期函数，日期值
    *   字符串到日期时间函数，日期和时间值
    *   字符串到时间函数，时间值
    *   字符串值，字符串值，转义序列
        *   使用单引号的替代方法，单引号的替代方法
        *   字符串的转义序列，转义序列
    *   Unicode 数据类型，Unicode 数据类型
*   STRING_AGG 函数，聚合函数，分组和汇总，连接多行中的字段文本
*   STR_TO_DATE 函数，STR_TO_DATE、TO_DATE 和 CONVERT 函数
*   子语言 (SQL)，子语言
*   子查询
    *   公共表表达式与子查询的比较，CTE 与子查询-CTE 与子查询
    *   相关子查询与非相关子查询，选择子查询
    *   相关子查询的性能问题，相关子查询的性能问题
    *   基于子查询过滤数据，返回每组中的第一个值，返回每组中的第二个值
    *   在 FROM 子句中使用，FROM 子查询-为什么在 FROM 子句中使用子查询？
        *   使用的好处，为什么在 FROM 子句中使用子查询？-为什么在 FROM 子句中使用子查询？
        *   示例查询的执行顺序，FROM 子查询-步骤 2：执行整个查询
    *   使用别名临时命名，别名
    *   不包含 ORDER BY 子句，ORDER BY 子句
    *   在 SELECT 子句中使用，选择子查询
    *   用作视图的替代，视图
    *   与视图的比较，视图
    *   在 WHERE 子句中使用，基于子查询过滤
        *   好处，为什么在 WHERE 子句中使用子查询？
    *   与 WITH 子句的比较，步骤 2：执行整个查询
    *   在子查询中包装 DISTINCT 并使用 COUNT，COUNT 和 DISTINCT
*   SUBSTR 或 SUBSTRING 函数，提取字符串的一部分
*   子字符串，在字符串中查找，在字符串中搜索文本
*   SUM 函数，聚合函数，聚合函数
    *   与 ROWS BETWEEN UNBOUNDED 子句一起使用，计算累计总和
*   汗脚会散发恶臭（子句助记符），SELECT 语句

### T

*   表别名，限定表
    *   列别名与表别名的比较，限定表
    *   在 FROM 子句中使用，表别名
*   表名，显示，解决方案
*   表，SQL，数据模型
    *   使用 UNION 组合并消除重复行，UNION
    *   创建简单表，创建简单表
    *   创建尚不存在的表，创建尚不存在的表
    *   创建具有自动生成字段的表，创建具有自动生成字段的表





# 创建带约束的表
*   创建带约束的表-创建带主键和外键的表
    *   不允许列中出现 NULL 值，约束：使用 NOT NULL 禁止列中出现 NULL 值
    *   要求列中的值唯一，约束：使用 UNIQUE 要求列中的值唯一
    *   使用 CHECK 限制列中的值，约束：使用 CHECK 限制列中的值
    *   设置列的默认值，约束：使用 DEFAULT 设置列的默认值

# 创建带主键和外键的表
*   创建带主键和外键的表-创建自动生成字段的表
    *   指定外键，指定外键
    *   指定主键，指定主键

# 创建以填充新数据库
*   将数据库工具连接到数据库

# 派生表
*   来自子查询

# 显示现有表的名称
*   显示现有表的名称

# 将查询结果插入
*   将查询结果插入表中-从文本文件向表中插入数据

# 将文本文件数据插入
*   从文本文件向表中插入数据-缺失数据和 NULL 值

# 修改
*   修改表-删除具有外键引用的表
    *   添加列，向表中添加列
    *   添加约束，添加约束
    *   添加行，向表中添加行
    *   更改列的数据类型，如何选择数据类型
    *   删除表，删除表
    *   从表中删除列，从表中删除列
    *   删除约束，删除约束
    *   删除行，从表中删除行
    *   删除具有外键引用的表，删除具有外键引用的表
    *   显示列，显示表的列
    *   显示约束，显示表的约束
    *   显示行，显示表的行
    *   修改约束，修改约束
    *   重命名列或表，重命名表或列-显示、添加和删除列
    *   更新数据列，更新数据列
    *   更新数据行，更新数据行
    *   使用查询结果更新行，使用查询结果更新数据行

# 限定表名
*   限定表名

# 使用别名重命名
*   别名

# 在 MySQL 中显示
*   MySQL

# 在 Oracle 中显示
*   Oracle

# 在 PostgreSQL 中显示
*   PostgreSQL

# 在 SQL Server 中显示
*   SQL Server

# 在 SQLite 中显示
*   SQLite

# 的 SQL 要求
*   创建表

# 视图与
*   查询基础，视图

# 处理多个
*   处理多个表和查询-返回子行的所有父行

# TCL（事务控制语言）
*   子语言

# 终端窗口，在其中编写 SQL 代码
*   在哪里可以编写 SQL 代码？，什么是终端窗口？
    *   （另请参阅命令提示符）

# 文本
*   将多个字段连接成单个字段，将多个字段的文本连接成单个字段-潜在扩展
*   查找包含特定列名的所有表，查找包含特定列名的所有表-更新 ID 与另一表匹配的表
*   将文本文件中的数据插入表中，从文本文件向表中插入数据-缺失数据和 NULL 值
*   在字符串中替换，在字符串中替换文本
*   在字符串中搜索，在字符串中搜索文本

# TEXT 数据类型
*   字符数据类型，SQLite 日期时间数据类型

# 时间
*   日期时间数据
    *   （另请参阅日期时间数据）
    *   将字符串转换为时间数据类型，CAST 函数
    *   数据类型（请参阅日期时间数据类型）
    *   时间格式，STR_TO_DATE、TO_DATE 和 CONVERT 函数
    *   不同 RDBMS 中的时间单位，提取日期或时间的一部分
    *   时间值，时间值

# TIME 关键字
*   时间值

# TIMESTAMP 数据类型
*   MySQL 日期时间数据类型

# TIMESTAMP 关键字
*   日期和时间值

# TINYINT 数据类型
*   如何选择数据类型

# TO_DATE 函数
*   STR_TO_DATE、TO_DATE 和 CONVERT 函数

# 尾随空格
*   在字符串长度中排除，查找字符串的长度
*   使用 RTRIM 移除，从字符串的左侧或右侧移除字符

# 事务控制语言（TCL）
*   子语言

# 事务管理
*   事务管理-使用 ROLLBACK 撤销更改
    *   好处，事务管理
    *   在 COMMIT 前仔细检查更改，在 COMMIT 前仔细检查更改
    *   COMMIT 后无法 ROLLBACK，在 COMMIT 前仔细检查更改
    *   使用 ROLLBACK 撤销更改，使用 ROLLBACK 撤销更改

# 事务，定义
*   事务管理

# TRIM 函数
*   查找字符串的长度，修剪字符串周围不需要的字符
    *   移除前导或尾随字符，从字符串的左侧或右侧移除字符

# TRUE 和 FALSE 值
*   布尔数据




### U

*   Unicode 数据类型，Unicode 数据类型
    *   ASCII 与 Unicode 编码对比，Unicode 数据类型
*   `UNION ALL`，作为 `UNPIVOT` 的替代方案，在单列中列出多列的值
*   联合运算符，联合运算符-`INTERSECT`
    *   `EXCEPT`，`EXCEPT` 和 `INTERSECT`
    *   `INTERSECT`，`INTERSECT`
    *   `JOIN` 与 `UNION` 对比，联合运算符
    *   执行顺序，`INTERSECT`
    *   要求匹配的数据类型，`UNION`
    *   `UNION`，`UNION`
        *   用于两个以上表，`UNION` 用于两个以上表
        *   与其他子句结合使用，`UNION` 与其他子句结合使用
    *   `UNION ALL`，`UNION ALL`，在数据序列中填充缺失的行
*   `UNIQUE` 约束，约束：使用 `UNIQUE` 要求列中的值唯一，指定主键
*   唯一行（参见 `DISTINCT` 关键字）
*   `UNPIVOT` 操作，在单列中列出多列的值-在单列中列出多列的值
    *   `UNION ALL` 作为其替代方案，在单列中列出多列的值
*   `UPDATE` 语句，更新一列数据
    *   无法撤销结果，解决方案
    *   其中的运算符和函数，运算符和函数
    *   更新一列数据，更新一列数据
    *   更新数据行，更新数据行
    *   更新与另一表 ID 匹配的表，解决方案
    *   基于查询更新值，使用查询结果更新数据行
*   `UPPER` 函数，运算符和函数，更改字符串的大小写
*   用户名
    *   连接到数据库工具，将数据库工具连接到数据库
    *   用于 Python 连接数据库，步骤 2：在 Python 中设置数据库连接
    *   用于 R 连接数据库，步骤 2：在 R 中设置数据库连接
*   `USING` 子句，在连接中替代 `ON`，连接表，`USING`
*   UTF（Unicode 转换格式），Unicode 数据类型

### V

*   `VARBINARY` 数据类型（SQL Server），二进制数据类型
*   `VARCHAR` 数据类型，创建一个简单的表，数据类型，字符数据类型
    *   与 `NVARCHAR` 对比，Unicode 数据类型
    *   Oracle 中的 `VARCHAR2`，创建一个具有自动生成字段的表
*   `vi` 文本编辑器，PostgreSQL
*   视图，视图-删除视图
    *   创建以限制对表的访问，视图
    *   创建以保存查询结果，创建视图以保存查询结果
    *   删除，删除视图
    *   显示现有视图，显示现有视图
    *   查询，查询基础
    *   子查询与视图对比，视图
    *   更新，更新视图

### W

*   本书的网页，如何联系我们
*   `WHERE` 子句，`SELECT` 语句，子句，`WHERE` 子句-过滤数据的其他方式
    *   在 `CROSS JOIN` 中，`CROSS JOIN`
    *   `DELETE` 语句中使用，在 `COMMIT` 前仔细检查更改
    *   对列进行过滤，`WHERE` 子句，`LIMIT` 子句
    *   对子查询进行过滤，对子查询进行过滤
    *   与 `HAVING` 对比，`HAVING` 子句
    *   在 `DELETE` 语句中省略，从表中删除行
    *   其中的运算符和函数，运算符和函数
    *   在 SQL 代码中的执行顺序，执行顺序
    *   在自连接中，自连接
    *   在 `UPDATE` 语句中，更新数据行
*   空白字符
    *   移除字符串周围的空格，移除字符串周围的空格
    *   列别名中的空格，具有大小写敏感性和标点的别名
    *   在 SQL 中，空白字符，子语言
*   窗口函数，高级查询概念，窗口函数-计算累计总和
    *   聚合函数与窗口函数对比，窗口函数
    *   窗口函数分解，窗口函数
    *   计算移动平均值，计算移动平均值
    *   计算累计总和，计算累计总和
    *   对表中的行进行排名，对表中的行进行排名
    *   返回每组中的前两个值，返回每组中的前两个值
    *   返回每组中的第一个值，返回每组中的第一个值
    *   返回前一行的值，返回前一行的值
    *   返回每组中的第二个值，返回每组中的第二个值
*   窗口，定义，窗口函数
*   `WITH` 子句
    *   在公用表表达式中，公用表表达式
    *   支持的 RDBMS，步骤 2：执行整个查询
    *   子查询与 `WITH` 子句对比，步骤 2：执行整个查询
*   编写可运行的代码，然后优化，为什么在 `WHERE` 子句中使用子查询？

### Y

*   `YEAR` 函数，运算符和函数，提取日期或时间的一部分

# 关于作者



**爱丽丝·赵**是一位数据科学家，热衷于教学，并擅长将复杂概念讲解得通俗易懂。她曾在 Metis 担任高级数据科学家，并作为 Best Fit Analytics 的联合创始人，教授过大量 SQL、Python 和 R 课程。她在 YouTube 上广受好评的技术教程以实用、有趣和视觉吸引力强而闻名。

她在自己的博客*A Dash of Data*上撰写关于数据分析和流行文化的文章。她的作品曾被*赫芬顿邮报*、*Thrillist*和*Working Mother*收录。她曾在纽约 Strata 和旧金山 ODSC 等多个会议上发表演讲，主题涵盖自然语言处理到数据可视化。她拥有西北大学的分析学硕士学位和电气工程学士学位。

# 版权页

*SQL 口袋指南*封面上的动物是高山蝾螈（*salamandra atra*）。这种蝾螈最常见于阿尔卑斯山高处的峡谷（海拔 1000 米以上），以其非凡的耐寒能力而著称。这种闪亮的黑色生物偏爱阴暗潮湿的地方以及石墙的裂缝和缝隙。它以蠕虫、蜘蛛、蜗牛和小型昆虫幼虫为食。

与其他蝾螈不同，高山蝾螈直接产下发育完全的幼体。其妊娠期为两年，但在更高海拔地区（1400-1700 米），妊娠期可长达三年。该物种在整个阿尔卑斯山区普遍受到保护，但气候变化近年来影响了它们偏好的多岩石、不太干燥的栖息地。

奥莱利图书封面上的许多动物都濒临灭绝；它们对世界都很重要。

封面插图由 Karen Montgomery 绘制，基于*Lydekker’s Royal Natural History*中的一幅黑白版画。封面字体为 Gilroy Semibold 和 Guardian Sans。正文字体为 Adobe Minion Pro；标题字体为 Adobe Myriad Condensed；代码字体为 Dalton Maag 的 Ubuntu Mono。
