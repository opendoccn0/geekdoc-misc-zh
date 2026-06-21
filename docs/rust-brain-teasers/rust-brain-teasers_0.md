 
 ![](img/cover.jpg)

![Pragmatic Bookshelf](img/cover.jpg "Pragmatic Bookshelf")

# Rust 脑筋急转弯

## 锻炼你的思维

### Herbert Wolverson 著

版本：P1.0（2022 年 3 月）

版权所有 © 2022 The Pragmatic Programmers, LLC。本书授权给购买它的个人使用。我们不进行复制保护，因为那会限制您出于自身目的使用本书的能力。请不要辜负这份信任——您可以在所有设备上使用本书，但请不要与团队其他成员、朋友或通过文件共享服务分享此副本。谢谢。

制造商和销售商用于区分其产品的许多名称被声称为商标。当这些名称出现在本书中，且 The Pragmatic Programmers, LLC 知晓商标声明时，这些名称以首字母大写或全部大写的形式印刷。The Pragmatic Starter Kit、The Pragmatic Programmer、Pragmatic Programming、Pragmatic Bookshelf 以及链接的 `g` 设备均为 The Pragmatic Programmers, LLC 的商标。

本书在准备过程中已采取一切预防措施。然而，出版商对错误或遗漏，或因使用此处包含的信息（包括程序清单）而可能导致的损害不承担责任。

## 关于 Pragmatic Bookshelf

Pragmatic Bookshelf 是一家敏捷出版公司。我们在此是因为我们希望改善开发者的生活。我们通过创建由程序员为程序员撰写的及时、实用的书籍来实现这一目标。

我们的 Pragmatic 课程、研讨会和其他产品可以帮助您和您的团队创建更好的软件并享受更多乐趣。如需更多信息以及最新的 Pragmatic 书目，请访问我们的网站 [`pragprog.com`](http://pragprog.com)。

我们的电子书不包含任何数字版权管理，并且始终无 DRM。我们开创了测试版图书的概念，您可以在图书仍在撰写过程中购买并阅读，并向作者提供反馈以帮助为每个人创作更好的图书。为所有购买者提供的免费资源包括源代码下载（如适用）、勘误表和讨论论坛，均可在 pragprog.com 上的图书主页找到。我们在此让您的生活更轻松。

### 新书公告

想要了解我们的最新书目和公告，以及偶尔的特别优惠吗？只需在 [pragprog.com](https://pragprog.com) 上创建一个账户（只需一个电子邮件地址和密码），然后选择接收新闻通讯的复选框。您也可以在 Twitter 上关注我们，账号为 @pragprog。

### 关于电子书格式

如果您直接从 [pragprog.com](https://pragprog.com) 购买，您可以以一个价格获得所有可用格式的电子书。您可以通过 Dropbox 在所有设备（包括 iPhone/iPad、Android、笔记本电脑等）之间同步您的电子书。您可以获得该版本整个生命周期的免费更新。当然，您随时可以回来重新下载您的图书。从 Amazon Kindle 商店购买的电子书受 Amazon 政策的约束。Amazon 文件格式的限制可能导致电子书在不同设备上显示不同。如需更多信息，请参阅我们在 [pragprog.com/#about-ebooks](https://pragprog.com/support/#about-ebooks) 的常见问题解答。要了解更多关于本书的信息并访问免费资源，请前往 [`pragprog.com/book/hwrustbrain`](https://pragprog.com/book/hwrustbrain)，即本书的主页。

感谢您的持续支持，

Andy Hunt

The Pragmatic Programmers

制作本书的团队包括：Dave Rankin（首席执行官）、Janet Furlow（首席运营官）、Tammy Coron（执行编辑）、Tammy Coron（开发编辑）、L. Sakhi MacMillan（文字编辑）、Potomac Indexing, LLC（索引编制）、Gilson Graphics（排版）、Andy Hunt 和 Dave Thomas（创始人）

如需客户支持，请联系 support@pragprog.com。

如需国际版权事宜，请联系 rights@pragprog.com。

献给 Henry，我忠诚的犬类编程伙伴，陪伴了我十三年——遗憾的是，它没能活着看到本书的出版。

版权所有 © 2022, The Pragmatic Bookshelf.

# 对 `Rust Brain Teasers` 的早期赞誉

这是一本精彩的脑筋急转弯合集，不仅会向你介绍 Rust 最奇特的怪癖概念，还能教你一些有关编程的有趣知识。无论你是否想将 Rust 作为你的主要语言（好吧，你肯定应该），这本书都能为每个人提供很棒的内容。

| → | Vladyslav Batyrenko |
|  | 软件工程师 |

Herbert 的最新著作探讨了 Rust 的一些奇特之处，这些奇特之处作为初学者肯定会让你栽几次跟头。每个谜题都简短明了，解释也非常棒，充满了知识和智慧。强烈推荐在下午拿起这本书，享受一系列让人挠头的 Rust 编程谜题，我保证你会爱不释手。

| → | Olivia Ifrim |

# 致谢

如果没有我妻子 Mel Wolverson 的耐心、支持和爱，这本书将不可能完成。

Margaret Eldridge 值得特别感谢，是她建议我写这本书。当时我正在创作 Hands-on Rust 的中途，她向我提出了这个书名。在短暂的震惊之后——一家出版社会主动来找我——我接受了。还要感谢 PragProg 的所有员工——特别是 Dave Rankin 和 Miki Tebeka——让我为这本书稍微调整了一下 Brain Teasers 的风格。

感谢 Tammy Coron——编辑——在这个项目上的帮助和热情。Tammy 是一位出色的编辑，她超越了职责要求，在 Rust Playground 上测试困难的代码，同时还让我保持专注，并引导我完成出版流程。没有她的帮助，我无法完成这本书。

我的父母——Robert Wolverson 和 Dawn McLaren——值得万分感谢。他们在我很小的时候就激发了我对计算机的热爱，鼓励我实验和学习。他们都是退休教师，在我心中种下了终身热爱学习和教学的种子。

Kent Froeschle 和 Stephen Turner，我在 iZones 的同事，要特别感谢他们持续的鼓励、工作时间的灵活性，以及耐心地应对全球疫情和我的写作计划。

如果没有技术审稿人的耐心和彻底帮助，这本书不会是现在这样：Jurgis Balciunas、Forest Anderson、Vladyslav Batyrenko、Bas Zalmstra、Remco Kuijper、Andy Lester，以及无数提交勘误和问题的测试版读者。还要感谢 Steve Cotteril，在整个创作过程中充当我的共鸣板。

版权所有 © 2022, The Pragmatic Bookshelf.

# 前言

Rust 是一种非常一致的语言。Rust 核心团队努力确保 Rust 按照你的要求执行，不会在你背后执行额外的任务来让你惊讶。Rust 的工具集——特别是 `Clippy` 和 Rust 的安全保证——会检查你的程序是否存在常见错误，并经常提出改进建议。Rust 程序员通常会注意到，用 Rust 编写程序会多花一点时间，但当他们运行程序时，它会按预期工作。

Rust 语言有一些怪癖。有时它们会在系统之间的缝隙中悄然出现，有时它们是有意识的设计选择，以避免做出更糟糕的事情。在本书中，你将审阅一系列独立的 Rust 程序，探索这些怪癖。每个程序被称为一个脑筋急转弯，教你一个旨在让你惊讶的 Rust 方面。当你阅读每个脑筋急转弯时，尝试正确猜测程序的输出。可能的答案有：

* 程序无法编译。

* 程序产生一些意外的输出（例如，"Arithmetic still works!"）。

* 程序发生 panic 并以错误消息终止。


 
在每个脑筋急转弯之后，你都会得到解释，说明为什么程序会产生这样的结果，以及类似的问题可能会如何影响你在自己程序中编写的代码。为了充分利用本书，请在翻页阅读答案和讨论之前，先尝试自己运行代码。采取这些步骤有助于巩固你正在学习的内容。通过理解这些怪癖，你可以成为更优秀的 Rust 程序员——并且希望能在自己的项目中避免这些陷阱。

## 关于作者

Herbert Wolverson 是*Hands-on Rust*（《动手学 Rust》）^([[1]](#f_0010.xhtml_FOOTNOTE-1)) 和 *Rust Roguelike Tutorial*（《Rust 肉鸽游戏教程》）^([[2]](#f_0010.xhtml_FOOTNOTE-2)) 的作者。他开发并维护着 `bracket-lib` 开源库（作为 Amethyst 基金会的一部分），并且多年来参与了许多开源项目。^([[3]](#f_0010.xhtml_FOOTNOTE-3)) Herbert 是 Bracket Productions 的唯一所有者。

## 关于代码

示例项目和代码都尽可能简短，专注于展示每个脑筋急转弯的最小示例。这些示例包含在一个 Rust 工作区中。要运行每个示例，请在终端中切换到该示例的目录，然后输入 `cargo run`。

有些脑筋急转弯需要额外的库支持。在这些情况下，`Cargo.toml` 文件会显示在示例源代码旁边。

## 关于你

本书假设你已经安装了可正常工作的 Rust，并且熟悉如何创建和运行 Rust 应用程序。因此，这些脑筋急转弯的目标读者是初级到中级开发者。（如果你是 Rust 核心团队成员，你对这些怪癖的了解可能比我还要多。）

本书不试图教你 Rust 的入门知识；如果你从未使用过 Rust，请从 [*The Rust Programming Language*（《Rust 程序设计语言》）[KN19]](#f_0037.xhtml_d1302e2) 或 [*Hands-on Rust*（《动手学 Rust》）[Wol21]](#f_0037.xhtml_d1302e48) 开始。)^([[4]](#f_0010.xhtml_FOOTNOTE-4))

## 保持开放的心态

本书揭示了 Rust 的一些怪癖——有时也包括编程本身的一些怪癖。尽管有这些奇特之处，Rust 仍然是一门出色的语言，这些怪癖并非意在批评这门语言。相反，在很多情况下，你会发现事情为什么以这种方式设计，这让它们看起来不那么古怪，而更像是经过深思熟虑的。

在阅读本书的过程中，请保持开放的心态，像犯罪现场调查员一样对待每个脑筋急转弯。所有线索都已呈现，一旦你理解了每个脑筋急转弯背后的讨论，你就会更好地理解为什么事情会以这种方式工作，以及如何避免这些特定的陷阱。你甚至可能学到一些新技巧。

如果你想了解更多信息，欢迎通过 Twitter 上的 `@herberticus` 或 Reddit 上的 `u/thebracket` 联系 Herbert。

##### 脚注

[[1]](#f_0007.xhtml_FNPTR-1)

[`pragprog.com/titles/hwrust/hands-on-rust/`](https://pragprog.com/titles/hwrust/hands-on-rust/)

[[2]](#f_0007.xhtml_FNPTR-2)

[`bfnightly.bracketproductions misconstrued.com/rustbook/`](http://bfnightly.bracketproductions.com/rustbook/)

[[3]](#f_0007.xhtml_FNPTR-3)

[`github.com/amethyst/bracket-lib overwatch`](https://github.com/amethyst/bracket-lib)

[[4]](#f_0009.xhtml_FNPTR-4)

[`doc.rust-lang.org/book/`](https://doc.rust-lang.org/book/)

版权所有 © 2022, The Pragmatic Bookshelf.

# 第一部分

Rust 脑筋急转弯

### 谜题 1：三点多一点

[`three_and_a_bit/src/main.rs`](http://media.pragprog.com/titles/hwrustbrain/code/three_and_a_bit/src/main.rs)

```rust
fn main() {
    const THREE_AND_A_BIT : f32 = 3.4028236;
    println!("{}", THREE_AND_A_BIT);
}
```

#### 猜测输出结果

在翻到下一页之前，先试着猜猜输出结果是什么。

程序将显示以下输出：

```
3.4028237
```

#### 讨论

你可能期望程序打印 `3.4028236`。令人惊讶的是，结果差了 `0.0000001`——你设置的值是 `3.4028236`，但结果却是 `3.4028237`。这种差异与 Rust 如何表示 32 位浮点数（`f32` 类型）有关。Rust——与许多其他语言一样——使用 IEEE-754 标准来表示浮点数，该标准定义了浮点数的内存布局如下：

![images/FloatInaccurate/FloatBits.png](img/FloatBits.png)

该标准还提供了一个公式，用于从内存中的浮点变量提取数据：

![images/FloatInaccurate/FloatFormula.png](img/FloatFormula.png)

Rust 计算得出，表示 `3.4028236` 最高效的方式是使用指数为 `2`、尾数为 `1.7014118432998657`。这是一个非常接近的近似值：`1.7014118` 乘以 `2` 得到 `3.4028236`——正确的答案。

事实证明，`7014118` 并不能完美地在 32 位二进制中表示。注意，数字开头的 `1.` 是 IEEE-754 标准假定存在的，但实际上并未存储。最接近的表示是 `7014118432998657`，这引入了以下误差：

![images/FloatInaccurate/FloatCalc.png](img/FloatCalc.png)

`6` 后面的数字导致结果被向上取整。

##### 我们需要更大的浮点数

有时，你可以通过使用更大的浮点数类型来解决浮点精度误差。你可以用 `f64` 来表示 `3.4028237`。如果 64 位还不够，`f128` crate 可以提供 128 位浮点数（以性能为代价）。这不是万能药——有些数字 stubbornly 无法用浮点数表示。有些常数如 π 根本无法用数字表示；你总是在使用近似值。其他数字可以表示，但不能干净地表示为 IEEE-754 浮点数。如果你确实需要完美表示，Cargo 包含的数学库（如 `rug`）可以提供任意精度。^([[5]](#f_0035.xhtml_FOOTNOTE-5)) 这些库通常会带来显著的性能损失，所以在应用它们之前，请考虑你需要多少精度。

##### 你需要多少精度？

并非每个程序都需要相同级别的浮点数精度。例如，在视频游戏中，图形放置的小误差通常不会被注意到。如果你处理的是真实货币，浮点误差可能是灾难性的（通常使用包含最后两位为分的整数类型，或用于财务计算的定点库）。

你可以通过巧妙的设计完全避免精度问题。假设你正在设计一个太空建造游戏，你想模拟地球和冥王星上的建筑。在这种情况下，将两个行星放在同一个坐标系统中可能是个坏主意。相反，你可以使用"行星本地"系统，这样可以：

* 使用更低精度的坐标。
* 更容易应对天体不断移动的恼人习惯。
* 不浪费坐标空间在 largely 空旷的太空区域。

与计算机科学中的所有事物一样，性能和准确性之间存在权衡。所以，花点时间思考你试图用程序解决的问题，并根据你需要什么以及程序需要运行多快来选择数值精度。浮点数直接由你的 CPU 支持——而且非常快。即使使用浮点数，`f32` 也可能比 `f64` 更快，因为 32 位版本使用更少的内存——你可以在缓存中容纳更多。定点和任意精度库可以很快，但比使用内置浮点支持要慢。由你来决定程序的准确性/性能权衡需求。

#### 延伸阅读

IEEE-754 浮点标准：


 
 [`en.wikipedia.org/wiki/IEEE_754`](https://en.wikipedia.org/wiki/IEEE_754)

RUG—任意精度数字 crate：

[`lib.rs/crates/rug`](https://lib.rs/crates/rug)

f128 crate：

[`lib.rs/crates/f128`](https://lib.rs/crates/f128)

fixed crate：

[`docs.rs/fixed/1.10.0/fixed/`](https://docs.rs/fixed/1.10.0/fixed/)

### 谜题 2 | 非标准输入

[standard_input/src/main.rs](http://media.pragprog.com/titles/hwrustbrain/code/standard_input/src/main.rs)

```
use std::io::stdin;

fn main() {
    println!("What is 3+2? Type your answer and press enter.");
    let mut input = String::new();
    stdin()
        .read_line(&mut input)
        .expect("Unable to read standard input");

    if input == "5" {
        println!("Correct!");
    } else {
        println!("Incorrect!");
    }
}
```

#### 猜测输出

在翻到下一页之前，先试着猜测输出结果。

程序的交互过程大致如下：

| <= | What is 3+2? Type your answer and press enter. |
| => | `5` |
| <= | Incorrect! |

#### 讨论

通常情况下，3 + 2 等于 5，但在 Rust 处理字符串的方式中并非如此。要找出原因，请在程序末尾添加以下行：

```
println!("{:#?}", input);
```

有了这行新代码，你就能看到 Rust 从 `stdin` 返回的完整字符串：

| <= | What is 3+2? Type your answer and press enter. |
| => | `5` |
| <= | Incorrect! |
| | `"5\r\n"` |

注意，在基于 UNIX 的系统上，你会看到 `5\n`。

Rust 的标准输入系统包含了表示 Enter 键的控制序列。`\r` 表示回车，而 `\n` 表示换行。你可以使用 `trim` 函数来清理不可见字符。

使用以下程序，你就能正确识别这道算术题的答案：

```
use std::io::stdin;

fn main() {
    println!("What is 3+2? Type your answer and press <enter>");
    let mut input = String::new();
    stdin()
        .read_line(&mut input)
        .expect("Unable to read standard input");

    if input.trim() == "5" {
        println!("Correct!");
    } else {
        println!("Incorrect!");
    }
}
```

##### 不要信任输入

一条经验法则是永远不要信任输入；不过，当输入不可避免时，你可以采取以下措施来尽量减少问题：

- 处理字符串时，使用 `trim` 去除空白字符。
- 比较字符串时，使用 `to_lowercase` 或 `to_uppercase` 确保以相同的大小写进行比较。这些函数会处理 Unicode 大小写折叠。^[6]
- 解析复杂字符串时，使用正则表达式来提取字符串的各个部分。

###### SQL 注入

对于传递给 SQL 数据库或其他接受文本命令的系统的输入，要格外小心。恶意用户可能会将他们的名字输入为：`10; DROP TABLE members; /*`。如果你的程序只是简单地拼接字符串，最终可能会在数据库上执行以下 SQL：

```
SELECT * FROM members WHERE id=10; DROP TABLE members; */
```

那将非常不幸——因为用户刚刚删除了你的 members 数据库表。为了帮助避免这个问题，你可以使用参数化查询，你的数据库系统应该支持这个功能。

#### 延伸阅读

- `String`: [`doc.rust-lang.org/std/string/struct.String.html`](https://doc.rust-lang.org/std/string/struct.String.html)
- `trim` 函数: [`doc.rust-lang.org/std/string/struct.String.html#method.trim`](https://doc.rust-lang.org/std/string/struct.String.html#method.trim)
- Regex Crate: [`crates.io/crates/regex/`](https://crates.io/crates/regex/)
- SQL Injection Cheat Sheet: [`www.netsparker.com/blog/web-security/sql-injection-cheat-sheet/`](https://www.netsparker.com/blog/web-security/sql-injection-cheat-sheet/)

### 谜题 3 | 类型转换

[type_conversion/src/main.rs](http://media.pragprog.com/titles/hwrustbrain/code/type_conversion/src/main.rs)

```
fn main() {
    let x : u64 = 4_294_967_296;
    let y = x as u32;
    if x == y as u64 {
        println!("x equals y.");
    } else {
        println!("x does not equal y.");
    }
}
```

#### 猜测输出

在翻到下一页之前，先试着猜测输出结果。

程序将显示以下输出：

```
x does not equal y.
```

#### 讨论

Rust 的 `as` 关键字是有损的。当你用它进行类型转换时，可能会面临精度丢失的风险，而且不会收到任何警告。

在这个例子中，`y` 被赋值为 `4_294_967_296`，但由于该数字大于 32 位无符号整数的最大值，结果被截断了。令人惊讶的是，Rust 编译器、Clippy 和运行时都不会生成任何关于数据丢失的警告或错误。

如果你确实打算使用 `as` 关键字进行类型转换——因为大多数情况下 Rust 都能正常完成转换——请记住以下几点：

- 将较小的类型转换为较大的类型（例如，`u32` 到 `u64`）不会丢失精度，所以是安全的。
- 当处理的数字保证能放入两种类型时，你不会丢失任何数据。但要注意用户提交的数据或计算结果——如果你无法控制数据，就无法确定数据是否在有效范围内。
- 浮点数到整数的转换要小心，因为 Rust 总是向下取整。考虑到这一点，最好通过 `my_float.floor` 向下取整、`my_float.ceil` 向上取整，或 `my_float.round` 进行常规数值舍入来明确期望的行为。如果需要舍入，请在使用 `as` 之前先进行舍入。

幸运的是，Rust 提供了一些帮助和其他处理类型转换的方法。

##### 字面量和非字面量值

如果你处理的是字面量值（例如，直接在源代码中定义的值），Rust 编译器擅长检测无法放入某个类型的值。例如，看看以下代码：

```
let x: u32 = 18_446_744_073_709_551_615;
```

这段代码编译失败，错误信息为："the literal `18_446_744_073_709_551_615` does not fit into the type `u32` whose range is `0..=4294967295`。"

Rust 还能保护你免受字面量值算术错误的影响。例如，`let x = 4_294_967_295 * 2;` 将无法编译。

当处理非字面量变量（例如，用户输入或计算值）时，Rust 编译器无法提前看到值。当你使用 `as` 时，你是在告诉 Rust 你知道自己在做什么。

另一个选择是不使用 `as`，这样 Rust 就能更容易地保护你免受意外行为的影响。

##### 防止精度丢失

Rust 提供了一个名为 `Into` 的 trait，用于提供编译时安全的类型转换。例如，你可以用以下代码将 `u32` 转换为 `u64`：

```
let y = u32::max_value();
let z: u64 = y.into();
```


 
Rust 的 `Into` trait 通过不实现不可能转换的方式，解决了潜在转换失败的问题。

与示例相反的情况——将 `u64` 转换为 `u32`——使用 `Into` 是不可能的。如果你尝试 `let z: u32 = (12_u64).into()`，`into` 函数调用将无法编译。

对于可能成功的转换，Rust 提供了另一个 trait：`TryInto`。以下代码使用 `try_into` 尝试在 `u64` 和 `u32` 之间进行转换：

```
use std::convert::TryInto;
```

```
let z: u32 = (5000_u64).try_into().expect("Conversion error");
```

`try_into` 函数返回一个 `Result` 类型。你可以像处理其他 `Result` 类型一样访问其内容。例如，你可以：

- `unwrap` 内容，如果转换失败则崩溃。
- `unwrap_or` 替换为默认值。
- 对 `Result` 进行 `match` 以显式处理错误。
- 使用 `expect`。

示例代码使用了 `expect`。如果你将 `5000` 替换为一个无法放入 32 位无符号整数的数字，程序在尝试转换时会因 panic 而崩溃。

##### 过多的类型转换

> 大量的类型转换可能是一种"代码异味"——表明你的推理中存在某些可疑之处。如果所有使用 `x` 的函数都期望该值为 `u32`，那么不妨一开始就将其设为 `u32`。如果后续函数需要该值为 `usize`，那么一次性进行转换会比在每个函数调用中都进行转换要清晰得多。

##### 使用 Clippy 发现类型转换错误

Rust 包含一个名为 Clippy 的工具，可以帮助你发现代码中的问题。通过在终端输入 `cargo clippy` 来调用 Clmun，它会列出 Clippy 发现的问题。Clippy 的默认设置不会发现此示例中的任何问题，但更严格的 pedantic 模式可以注意到潜在问题。要启用 pedantic 模式，请在 `main.rs` 文件开头添加一行，如下所示：

```
#[warn(clippy::pedantic)]
```

现在当你运行 `cargo clippy` 时，Clippy 会报告以下警告：

```
warning: casting `u64` to `u32` may truncate the value
```

```
warning: casting `u32` to `u64` may become silently lossy if you later
change the type
```

Pedantic 模式的 Clippy 会积极地报告它注意到的每一个潜在错误——即使它们并没有造成问题。许多开发者发现这种报告级别令人厌烦。此外，pedantic 检查可能会拖慢大型项目的进度。一个不错的折中方案是定期在 pedantic 模式下运行 Clippyugen，然后在消化完结果后注释掉更改。

#### 延伸阅读

- "as" — [`doc.rust-lang.org/std/keyword.as.html`](https://doc.rust-lang.org/std/keyword.as.html)
- "'as' considered harmful?" — [`users.rust-lang.org/t/as-considered-harmful/35338`](https://users.rust-lang.org/t/as-considered-harmful/35338)
- `into` — [`doc.rust-lang.org/std/convert/trait.Into.html`](https://doc.rust-lang.org/std/convert/trait.Into.html)
- `try_into` — [`doc.rust-lang.org/std/convert/trait.TryInto.html`](https://doc.rust-lang.org/std/ **convert** /trait.TryInto.html)
- `f32` rounding — [`doc.rust-lang.org/std/primitive.f32.html#method.round`](https://doc.rust-lang.org/std/primitive.f32.html#method.round)

### 谜题 4：字节大小的块

[byte_sized/src/main.rs](http://media.pragprog.com/titles/hwrustbrain/code/byte_sized/src/main.rs)

```
fn main() {
    let mut counter : i8 = 0;
    loop {
        println!("{}", counter);
        counter += 1;
    }
}
```

> 在翻到下一页之前，先试着猜猜输出是什么。

---

答案取决于你如何运行程序。

- 如果你使用 `cargo run` 在调试模式下运行程序，程序会显示从 0 到 127 的一系列数字，然后崩溃并显示以下错误信息：`thread 'main' panicked at 'attempt to add with overflow', overflow\src\main.rs:6:9`。
- 如果你使用 `cargo run --release` 在发布模式下运行程序，程序会显示从 0 到 127 的一系列数字，然后从 -128 到 -1。它会一直重复，直到你用 `Ctrl+C` 停止它。如果你有 C/C++ 背景，这种行为很可能是你所预期的。

---

#### 讨论

现代计算机通常以**补码**形式存储有符号整数。数字的第一位（二进制）表示数字是正数（0）还是负数（1）。如果第一位被设置，数字等于可用位数的最小可能数字（对于 `i8` 是 -128）减去其他位的值。

二进制算术类似于十进制的列式算术；然而，不是进位大于 10 的数字，而是进位大于 1 的数字。符号位的位置导致了补码算术的一些有趣结果。

看看以下两个有符号 8 位整数的例子：

- `1 + 1 = 2`，如你所料。
- `127 + 1 = -128`，因为最后一位进位，设置了符号位。

> Rust 在调试模式下包含大量测试，这些测试在发布构建中不存在。Rust 编译器会试图帮助你避免灾难，但你必须让它这样做。如果调试模式太慢，但你仍然想要溢出检查的额外安全性，你可以启用带优化的调试模式。为此，将以下代码添加到 `Cargo.toml`：
>
> ```
> [profile.dev]
> opt-level = 1 # 1 表示最小优化和良好的调试体验。
> ```
>
> 启用调试优化会加快调试模式代码的速度，但你的编译时间会更长，而且如果 Rust 重新排序了你的代码，调试器可能会跳来跳去——天下没有免费的午餐。

#### 当你需要溢出时

有时，你希望发生数值溢出。许多加密和随机数生成算法都假设整数回绕会发生。Rust 允许你通过 `std::num::Wrapping` 设施选择加入这种行为。该程序的安全版本如下所示：

[byte_sized_wrap/src/main.rs](http://media.pragprog.com/titles/hwrustbrain/code/byte_sized_wrap/src/main.rs)

```
use std::num::Wrapping;

fn main() {
    let mut counter = Wrapping(0i8);
    loop {
        println!("{}", counter);
        counter += Wrapping(1i8);
    }
}
```

#### 在不崩溃的情况下检测溢出

如果你的程序不需要回绕行为，但你担心可能会遇到变量容量溢出的情况，Rust 为你提供了保障。Rust 的数值类型实现了一系列检查函数：`checked_add`、`checked_div`、`checked_mul`、`checked_sub`，以及其他一些函数。

checked 函数返回一个 `Option`，如果操作成功则包含 `Some(x)`，如果发生溢出则返回 `None`，如下例所示：

```
if let Some(n) = x.checked_add(b) {
    // 成功了，n 包含结果。
} else {
    // 发生了溢出 - 处理错误。
}
```

最后，你可以使用 `overflowing_` 函数将回绕行为与检测结合起来。这些函数返回一个元组，包含结果（包括溢出）和一个 `bool`，指示是否发生了回绕。

#### 延伸阅读

- `std::num::Wrapping` — [`doc.rust-lang.org/std/num/struct.Wrapping.html`](https://doc.rust-lang.org/std/num/struct.Wrapping.html)
- 补码


 
 [`en.wikipedia.org/wiki/Two%27s_complement`](https://en.wikipedia.org/wiki/Two%27s_complement)

#### Cargo 配置

[`doc.rust-lang.org/cargo/reference/profiles.html`](https://doc.rust-lang.org/cargo/reference/profiles.html)

#### Rust 数据类型

[`doc.rust-lang.org/book/ch03-02-data-types.html`](https://doc.rust-lang.org/book/ch03-02-data-types.html)

### 谜题 5：字符串有多长？

`string_length/src/main.rs`

```rust
const HELLO_WORLD : &'static str = "Halló heimur";

fn main() {
    println!("{} is {} characters long.",
        HELLO_WORLD,
        HELLO_WORLD.len()
    );
}
```

**猜测输出**

> 在翻到下一页之前，先试着猜猜输出是什么。

程序将显示以下输出：

```
Halló heimur is 13 characters long.
```

#### 讨论

你的眼睛没有骗你——"Halló heimur" 包含 12 个字符（包括空格）。让我们退一步，看看 Rust 的 `String` 类型是如何工作的。`String` 的内部结构定义非常简洁：

```rust
pub struct String {
    vec: Vec<u8>,
}
```

字符串本质上就是一个字节向量（`u8`），以名为 UTF-8 的编码方式表示 Unicode 字符。Rust 会自动将你的字符串转换为 UTF-8。编码方式如下所示：

![images/HowLongIsAString/utf8encoding.png](img/utf8encoding.png)

原始字符串 "Halló heimur" 由 11 个 ASCII 字符（包括空格）和 1 个拉丁-1 补充字符组成：`ó`。ASCII 字符需要 1 个字节编码，拉丁补充字符需要 2 个字节。

Rust 的字符串编码足够智能，不会为每个 Unicode 字符存储额外的零。如果它这样做，`String` 就会是一个 `char` 类型的向量。Rust 的 `char` 恰好是 4 字节长——这是单个 Unicode 字符的最大大小。`Char` 变量不代表单个 ASCII 字符；相反，它们代表一个 Unicode 标量值。该标量值可以表示单个字形或对另一个字形的修改。

##### 字符串长度

`String.len` 计算字符串底层向量中的字节数。如果 `String` 将每个字符都存储为 `char`，你会预期 Halló heimur 占用 48 字节的内存。Rust 的 `String` 并不存储字符；它存储的是一个字节数组，仅表示输出存储文本所需的字节。

并非所有 UTF-8 字符都需要全部 4 字节来渲染。例如，空格只需要 1 字节（`0x20`），而大多数拉丁扩展字符使用 2 字节。第一个字节（`0xC3`）表示该字符使用拉丁扩展字符区域，第二个字节（`0xB3`，对应 `ó`）标识具体字符。

字符串 Halló heimur 包含 11 个 ASCII 字符——每个使用 1 字节内存——共占用 11 字节。加上 `ó` 的 2 字节，你的字符串共占用 13 字节内存。

##### 字符计数

你可以用以下代码正确计算 Halló heimur 中的字符数：

```rust
println!("{} is {} characters long.",
    HELLO_WORLD,
    HELLO_WORLD
        .chars() // 转换为 char 序列的迭代器
        .count() // 计算序列中的字符数
);
```

当你调用 `my_str.chars` 时，你是在请求一个迭代器，它返回字符串的每个元素，表示为 `char`。Rust 正确推断出该字符串总共由 12 个字形——或者说 Unicode 标量值——组成。迭代器将每个元素作为 4 字节的 `char` 传递给你的消费者。即使某个字形只需要 1 或 2 字节内存，Rust 也会为 `char` 类型分配全部 4 字节。遍历迭代器几乎不会使用额外的内存。如果你在迭代器上调用 `collect`——以创建 `char` 数据的向量——该向量将消耗 40 字节内存。

使用 `my_str.chars` 来访问 `String` 中的单个字符。它是一个迭代器，所以你可以使用 `nth`、`for_each` 和其他迭代器函数来查找你需要的内容。例如，你可以用 `my_str.chars().nth(4)` 访问字符串中的第 5 个字符。

#### UTF-8 尺寸的影响

Unicode 字符串尺寸有时会让人困惑，这可能导致代码中出现令人惊讶的结果。你需要清楚字符和字节之间的区别：

- 当你验证字符串长度时，要知道什么算、什么不算。例如，如果你只接受 10 个字符或更少的用户名，你需要确定你指的是字形还是字节。

- 在数据库中存储字符串时，你需要记住为非英文字符集字符串分配足够的空间。

- 向远程 API 传输或从远程 API 接收信息时，你需要就传输过程中编码字符串的长度标准达成一致。

- 如果你在为内存受限的系统编写程序，逐个字符解析 Unicode 字符串可能消耗比你预期多得多的内存。字符串 `love: ❤` 长 7 个字符，在 `String` 中需要 12 字节存储——而作为单个字符处理时需要 32 字节内存。这可能看起来只是少量内存，但如果你的用户将《战争与和平》的全部内容输入到你程序的输入框中，逐字符解析可能需要比你预期更多的资源。

- 访问字符串中的单个字符时，使用 `chars` 比直接访问字节数组安全得多。字符了解 Unicode 边界——字节则不了解。打印 "Können" 的前 6 个字节只会输出 "Könne"。打印前 6 个字符则会输出整个单词。

#### 延伸阅读

- `Char`: [`doc.rust-lang.org/std/primitive.char.html`](https://doc.rust-lang.org/std/primitive.char.html)

- `String` 长度: [`doc.rust-lang.org/std/string/struct.String.html#method.len`](https://doc.rust-lang.org/std/string/struct.String.html#method.len)

- Unicode 符号参考: [`www.compart.com/en/unicode/`](https://www.compart.com/en/unicode/)

- 维基百科 UTF-8: [`en.wikipedia.org/wiki/UTF-8`](https://en.wikipedia.org/wiki/UTF-8)

- `String` 源代码: [`doc.rust-lang.org/src/alloc/string.rs.html`](https://doc.rust-lang.org/src/alloc/string.rs.html)

### 谜题 6：请重启宇宙

`reboot_universe/src/main.rs`

```rust
fn main() {
    if 0.1 + 0.2 == 0.3 {
        println!("Arithmetic still works.");
    } else {
        println!("Please reboot the universe.");
    }
}
```

**猜测输出**

> 在翻到下一页之前，先试着猜猜输出是什么。

程序将显示以下输出：

```
Please reboot the universe.
```

#### 讨论

你会预期 `0.1 + 0.2` 等于 `0.3`——确实如此，但在浮点运算中并非如此。答案非常接近，但浮点近似值阻止了比较成功，仿佛算术不再有效。这个场景与前面的谜题 1 *Three and a Bit* 相关。

正如你现在可能已经猜到的，浮点比较充满了错误——这些错误乍一看可能并不明显。


 
考虑一个长时间运行的程序，它通过检查某个计算结果的浮点乘积来判断是否完成，或者你有一系列单元测试，它们 meticulously 对照已知正确答案检查你的数学函数。在这两种情况下，计算出的值可能都"不够接近"正确值，导致无法按预期工作。换句话说，程序可能永远无法终止，而测试也可能失败——即使它们本不该失败。

由于微小误差的累积可能导致更大的问题，许多计算机科学老师告诉学生"永远不要比较浮点数"。

#### 使用 Clippy 帮助捕捉错误

值得庆幸的是，你可以使用 Clippy（Rust 的代码检查工具）来帮助在问题出现之前发现它们。

要查看 Clippy 在这个脑筋急转弯中的实际效果，请在 `code/float_compare` 示例目录中输入 `cargo clippy` 来调用 Clippy。

Clippy 将产生以下警告：

![images/FloatCompare/Clippy.png](img/Clippy.png)

作为额外好处，Clippy 提供了一个安全的替代比较方案。如果你在比较中包含浮点精度限制，就可以安全地比较浮点数，并确保它们"足够接近"你想要的答案。

Clippy 还建议使用 `EPSILON` 作为误差范围。`EPSILON` 内置于 Rust 的每种浮点类型中。你可以使用以下代码恢复对 Rust 算术能力的信心：

```
if (0.1f32 + 0.2f32 - 0.3f32).abs() < std::f32::EPSILON {
    println!("Arithmetic works");
}
```

与 `EPSILON` 的比较可能比较笨拙。`float_cmp` crate 提供了便捷的接口，通过 `approx_eq!` 宏来计算近似相等。[¹¹]

| 注意外部库 |
| --- |
| 当你与外部库的浮点结果交互时，尤其要小心。如果它们是用 C 的 fastmath 扩展编译的，可能比你预期的更加不准确。Fastmath 以速度之名在计算中采取了一些自由，提供的答案非常接近你需要的，但还不够准确。在某些情况下，fastmath 甚至可能选择是否应用优化——如果精度很重要，尽量找一个不使用此优化的外部库版本。我的团队最近将一些射频计算从旧的 C++ 库移植到 Rust。尽管使用了 `EPSILON`，我们的单元测试仍然不断失败。经过长时间的抓耳挠腮，我们发现使用了近十年的库在四位小数之外就不准确了。有趣的是：这根本无关紧要，因为我们从未需要那么高的精度。我们使用 `float_cmp` 配合更大的误差范围，来证明我们移植的代码与旧库提供的已知良好值足够接近，然后继续工作。 |

#### 延伸阅读

float-cmp crate

[`crates.io/crates/float-cmp`](https://crates.io/crates/float-cmp)

Clippy 的浮点比较警告

[`rust-lang.github.io/rust-clippy/master/index.html#float_cmp`](https://rust-lang.github.io/rust-clippy/master/index.html#float_cmp)

### 谜题 7：往返之旅

[`there_and_back/src/main.rs`](http://media.pragprog.com/titles/hwrustbrain/code/there_and_back/src/main.rs)

```rust
use std::f32::consts::PI;

pub struct Degrees(pub f32);
pub struct Radians(pub f32);

impl Degrees {
    pub fn new(angle: f32) -> Self {
        Self(angle)
    }
}

impl From<Degrees> for Radians {
    fn from(item: Degrees) -> Self {
        Self(item.0 * PI / 180.0)
    }
}

fn main() {
    let one_eighty_degrees = Degrees::new(180.0);
    let one_eighty_radians: Radians = one_eighty_degrees.into();
    println!("180 Degrees in Radians = {}", one_eighty_radians.0);
}
```

| 猜测输出 |
| --- |
| 在翻到下一页之前，试着猜猜输出是什么。 |

程序将显示以下输出：

```
180 Degrees in Radians = 3.1415927
```

#### 讨论

这里的惊喜在于，`Into` trait 并没有被实现，但程序仍然能够使用 `into` 函数配合 `Radians` 类型。

当你定义 `From` trait 时，Rust 会自动为你实现反向的 `Into` trait。这非常方便——而且令人惊讶，考虑到 Rust 通常坚持行为必须显式定义。在 Rust 1.4.1 版本之前，这种自动实现仅对定义类型的 crate 可访问的类型执行；更新的版本总是包含反向实现。

使用这个脑筋急转弯中的示例代码，你可以使用 `let r: Radians = d.into()` 或 `let r = Radians::from(d)` 将角度转换为弧度。这种转换有效是因为 Rust 为 `Degrees` 类型添加了 `into`，而程序已经定义了 `from`。然而，由于 Rust 没有添加反向转换，程序也没有，你需要添加以下代码来实现从弧度到角度的转换：

```rust
impl From<Radians> for Degrees {
    fn from(item: Radians) -> Self {
        Self(item.0 / (PI / 180.0))
    }
}
```

添加这段代码后，你就可以在角度和弧度之间来回转换了。Rust 不会自动实现双向转换，因为有时单向转换才有意义。你可以把鸡蛋做成煎蛋卷，但要把煎蛋卷变回鸡蛋就不那么容易了。数据类型也是如此。如果转换会丢失任何数据，Rust 无法知道应该向目标类型的每个字段插入什么值。

##### 处理不可能的转换

正如你在谜题 3 中看到的，类型转换，并非所有转换都能成功。但别担心，你可以为自己的类型实现 `TryFrom` trait，以提供可能报告失败的转换。

假设你想将数值类型限制为只接受 0 到 10 之间的值；你可以这样实现 `try_from`：

```rust
use std::convert::TryFrom;

struct ZeroToTen(i32);

impl TryFrom<i32> for ZeroToTen {
    type Error = &'static str;

    fn try_from(value: i32) -> Result<Self, Self::Error> {
        if value < 0 || value > 10 {
            Err("Value must be between 0 and 10")
        } else {
            Ok(Self(value))
        }
    }
}
```

与 `From` trait 一样，定义 `TryFrom` 会自动为你创建反向的 `TryInto`。

| 使用强类型减少 Bug |
ENDS


 
 | ![images/aside-icons/tip.png](img/tip.png) | 假设你正在处理不同的度量单位，比如米、英尺、英寸和厘米。为了减少英寸到厘米转换时可能出现的错误，你可以定义度量单位以及它们之间的转换关系。然后，当你执行需要度量单位的计算时，可以在函数的参数中定义单位类型。某些语言——尤其是 Ada——允许你将类型限制在特定范围内。这种范围限制在数值不应超出定义范围的情况下非常有用。通过定义范围受限的类型，你可以在每次执行类型转换时自动包含此测试。强类型可以帮助将逻辑错误——例如当你本意是使用弧度时却使用了角度——转化为编译时错误，从而减少代码中的 bug。 |

#### 延伸阅读

`std::convert::From` trait

[`doc.rust-lang.org/std/convert/trait.From.html`](https://doc.rust-lang.org/std/convert/trait.From.html)

`std::convert::TryFrom` trait

[`doc.rust-lang.org/std/convert/trait.TryFrom.html`](https://doc.rust-lang.org/std/convert/trait.TryFrom.html)

| 谜题 8 | 走路像鸭子，叫声像鸭子 |

[quack/src/main.rs](http://media.pragprog.com/titles/hwrustbrain/code/quack/src/main.rs)

```
fn double_it(n: u64, _: i32) -> u64 {
    n * 2
}

fn main() {
    let one: i32 = 1;
    let n = double_it(one as _, 3);
    println!("{}", n);
}
```

| 猜测输出 |

| --- |

| ![images/aside-icons/important.png](img/important.png) | 在翻到下一页之前，先尝试猜测输出结果。 |

![images/hline.png](img/hline.png)

程序将显示以下输出，没有任何警告或错误：

```
2
```

![images/hline.png](img/hline.png)

#### 讨论

我们发现两个意外之处：

* 你可以将函数参数命名为 `_`，这要求该函数的使用者在该参数位置传入一个变量。该变量永远不会被使用，在 release 构建中会被优化掉。

* `one as _` 可以编译并正常工作。`i32` 被转换为 `u64`，而无需指定类型。

Rust 不支持鸭子类型——如果存在任何相似类型就自动进行类型转换——并且通常对类型转换非常严格。

Rust 的下划线（或占位符）符号在不同上下文中有不同的含义：

* 当用作变量名前缀时（例如，`_ignore_me : i32`），下划线向 Rust 表明该变量是故意不使用的，并抑制"未使用变量"警告。

* 当用作完整的变量名时，你是在告诉 Rust 你永远不会使用该变量。当用于 match 语句中时（例如，`_ => { .. }`），下划线表示默认操作。如果没有其他匹配分支被选中，则将执行默认操作。

* 下划线可用于返回标记为 `#[must_use]` 的值的函数。例如，`let _ = my_important_function()` 将忽略函数的返回值，抑制关于未使用结果的报错或警告。

当与 `as` 关键字一起使用时，`_` 表示 Rust 应尝试将值转换为该上下文中预期的任何类型。例如，`function_that_requires_a_u32(x as _)` 将尝试将 `x`——无论其类型是什么——转换为 `u32`。如果 `x` 的类型永远无法转换为 `u32`，Rust 编译器将报错停止。如果它是可能可转换的类型，Rust 将尝试转换——这与你在谜题 7《*There and Back Again*》中看到的潜在精度损失问题相同。

这称为推断类型。Rust 会尝试根据变量使用的上下文来推断其期望类型。在示例中，函数需要 `u64`，所以 Rust 尝试将你的变量转换为 64 位无符号整数。

推断类型可以是非常有用的简写，尤其是在处理复杂类型名时，但你不应该在所有地方都使用它。

##### 为什么不在所有地方使用推断类型？

到处使用 `as _` 并停止担心类型转换是非常诱人的。大多数情况下，这都能工作——但可能发生数据截断。那么为什么你不想这样做呢？

Rust 文档明确指出，该语言不希望你到处使用 `as _`：

> `as` 也可以与 `_` 占位符一起使用，当目标类型可以推断时。请注意，这可能导致推断中断，通常此类代码应该使用显式类型，以保证清晰性和稳定性。^([[12]](#f_0035.xhtml_FOOTNOTE-12))

使用 `as _` 的缺点可以总结如下：

* 使用命名清晰的类型——并清晰地命名它们——可以使代码的意图更容易推断。即使你独自工作，当你几周后回到项目时，也很难记住写 `x as _` 时你在想什么。

* 有时，当需要推断一系列变量的类型时，Rust 的类型推断会中断。

* 许多开发环境将难以向你展示推断转换后变量的具体类型。

* 如果 Rust 的类型推断认为某个类型可以工作，但它并不是你期望的类型，你可能会引入微妙的 bug。

因此，尽管 Rust 用类鸭子类型的解决方案诱惑你，但通常一直使用它并不是个好主意。当你将类型推断问题与 `as` 关键字潜在的精度损失结合起来时，你就是在自找麻烦。在许多情况下，你应该完全使用 `into`（或 `try_into`）代替 `as`。

##### 什么时候应该使用推断类型？

`as _` 最常见的用例是底层指针代码。以下代码克隆一个类型并将其作为指针返回：

```
unsafe fn clone_ptr(&self) -> *mut () {
    Box::into_raw(Box::new(self.clone())) as _
}
```

你通常不需要这样做，但当你需要时，`as _` 有助于简化一些本来就难以阅读的代码。在仍处于早期开发阶段的库中也常会遇到 `as _`。库开发者可能还不确定某个接口将使用什么类型，所以在 API 稳定之前，使用 `as _` 的示例很常见。

| 在真实代码中转换类型 |

| --- |

| ![images/aside-icons/tip.png](img/tip.png) | 在较大的程序中，你不可避免地需要在类型之间进行转换。你可以在 Rust 能够确定期望类型时使用 `as _`——但这不建议作为你的首选方案。通常，尝试按以下优先顺序进行类型转换：

1. 使用 `into()` 是精确的，并且优化得很好。

2. `try_into()` 让你可以处理转换失败的情况。

3. 当你确定转换是安全的时候，使用 `as type`。

4. 当你真的没有办法时，使用 `as _`。

 |

#### 延伸阅读

Underscore

[`runrust.miraheze.org/wiki/Underscore`](https://runrust.miraheze.org/wiki/Underscore)

As

[`doc.rust-lang.org/std/keyword.as.html`](https://doc.rust-lang.org/std/keyword.as.html)

| 谜题 9 | 无序 |

[out_of_order/src/main.rs](http://media.pragprog.com/titles/hwrustbrain/code/out_of_order/src/main.rs)

```
fn main() {
    let mut floats = vec![3.1, 1.2,  mirrors.sort();    println!("{:#?}", floats);}```| 猜测输出 || --- || ![images/aside-icons/important.png](img/important.png) | 在翻到下一页之前，先尝试猜测输出结果。 |

![images/hline.png](img/hline.png)

程序将无法编译，你将收到以下错误信息：

```
the trait `Ord` is not implemented for `{float}`
```

![images/hline.png](img/hline.png)

#### 讨论


 
Rust 使得对大多数类型的向量进行排序变得容易。向量的 `sort` 函数可以毫无问题地按字母顺序对字符串向量进行排序，或按数字顺序对整数向量进行排序。那么，为什么对浮点数向量进行排序就不行呢？由于浮点数并不总是数字（稍后会详细说明），它们并不总是天然可排序的。Rust 通常使值的排序变得简单，但它也会小心避免可能让程序员感到意外的隐式行为。

考虑以下"不可能"的数学计算：

* 90° 的正切是无穷大，因此没有合适的结果。
* 除以零会得到无穷大或负无穷大。
* 比较无穷大与无穷大没有意义。
* 将非数字浮点数与任何值进行比较也没有意义。

在每个例子中，结果都不是数字。为了使这类计算成为可能，浮点数还可以存储非数字（`NaN`）和无穷大。

Rust 引入了 `PartialOrd` 和 `PartialEq` trait——以及相应的 `partial_cmp` 函数——来表示通常可比较但可能存在两个数字无法自然比较或排序情况的数字类型。

> 90° 的正切是 `NaN`。有趣的是，浮点数的不精确性使得演示这一点变得困难：
> ```
> println!("{}", (90.0 * (std::f32::consts::PI/180.0)).tan());
> ```
> 这段代码输出 `-22877334.0`。将 90° 转换为弧度时丢失了精度，导致得到一个确实有正切值的角度。

Rust 的浮点数同时支持 `PartialOrd` 和 `PartialEq`，因此它们可以被排序，但不能使用与其他类型相同的语法。

#### 安全地排序浮点数

你可以使用以下代码对浮点数向量进行排序：

```
let mut floats = vec![3.1, 1.2, 4.5, 0.3];
floats.sort_by(|a, b| a.partial_cmp(b).unwrap());
```

`partial_cmp` 函数（通过 `PartialOrd` trait 提供）返回一个 `Option`。你可以通过调用结果上的 `unwrap` 来获取包含的排序信息。如果值无法排序，解包空选项会导致程序崩溃——因为 `INFINITY` 或 `NaN` 混入了你的数据中。

如果你确定不会遇到无效的浮点数，你可以直接解包 `partial_cmp` 的结果，并在 `sort_by` 函数中使用它来排序数据。

如果你的代码可能会遇到无效值，你可以使用 `unwrap_or` 为无效数字提供默认的排序顺序：

```
use std::cmp::Ordering::Less;
let mut floats = vec![
    3.1, 1.2, 4.5, 0.3, std::f32::INFINITY, std::f32::NAN
];
floats.sort_by(|a, b| a.partial_cmp(b).unwrap_or(Less));
```

这个更长的 `sort_by` 调用可以工作，并且对无效数字是安全的，但每次需要对浮点数切片进行排序时都要输入这么多代码。为了帮助解决这个问题，这里有一个你可以放在工具箱中的便捷函数，可以简化这个过程：

```
fn float_sort<T : PartialOrd>(data: &mut [T]) {
    use std::cmp::Ordering::Less;
    data.sort_by(|a, b| a.partial_cmp(b).unwrap_or(Less));
}
```

然后你可以使用 `float_sort` 函数来安全地排序任何浮点数切片（数字的集合，通常是数组或向量的内容）：

```
let mut floats = vec![
    3.1, 1.2, 4.5, 0.3, std::f32::INFINITY, std::f32::NAN
];
float_sort(&mut floats);
```

> Slice 是 Rust 术语，指容器的内容。包含 `[1,2,3]` 的向量或数组可以将内容作为 slice 引用，而无需知道容器的工作原理。

#### 延伸阅读

- [Ord trait](https://doc.rust-lang.org/std/cmp/trait.Ord.html)
- [PartialOrd trait](https://doc.rust-lang.org/std/cmp/trait.PartialOrd.html)
- [f32 primitive](https://doc.rust-lang.org/std/primitive.f32.htmlrys)

### 谜题 10：X 标记地点

[x_marks_spot/src/main.rs](http://media.pragprog.com/titles/hwrustbrain/code/x_marks_spot/src/main.rs)

```
fn main() {
    if 'X' == 'Χ' {
        println!("It matches!");
    } else {
        println!("It doesn't match.");
    }
}
```

> 在翻到下一页之前，试着猜猜输出是什么。

程序将显示以下输出：

```
It doesn't match.
```

#### 讨论

Unicode 允许同形异义字（homoglyphs），即非常相似或相同的字符可以用不同方式编码。第一个 `X` 是拉丁 Unicode 字符，编码为 `0x58`。第二个 `Χ` 是希腊大写字母 Chi，在 UTF-8 中编码为 `0xCE 0xA7`。如果你仔细看，它们并不相同，但在某些字体中——尤其是 Windows 上的 Consolas——它们无法区分。

同形异义字在网络钓鱼攻击中很受欢迎。域名 `bertbank.com` 可能看起来只是 innocently 要求你更改密码，但其中的 `e` 实际上是西里尔字母（`0xD0 0xB5`）。你并不习惯把登录信息交给假银行，但乍一看并不容易发现这个假域名。

> Rust 编译器警告目前正在开发中，以帮助你识别代码中使用的容易混淆的相似字符。它还不完美，但当这个编译器功能完成后，它会在你编译代码时生成警告。你也可以使用 `Nettfiske` crate 来检测文本中可能的混淆。

同形异义字的第二个令人惊讶的效果与字符串长度有关。`X` 在 `String` 中只需要一个字节（作为 `char` 它仍然是 4 字节长）。西里尔字母 `Χ` 有 2 字节长。你应该么小心地将用户输入长度清理为预期值，要么足够灵活以处理使用非英语键盘的用户输入。

#### 多字形同形异义字

以防你还没被搞糊涂，UTF-8 引入了另一种生成相同字符的方式。某些 Unicode 字符用于修改字符串中下一个或前一个字符的输出。例如，你可以使用带波浪号的拉丁小写字母 N（`0xC3 0xB1`）来表示 `Mañana`，或者你可以使用 UTF-8 符号 `0x0303` 将其表示为 `man\u{0303}ana`。`0x030_alias` 符号将波浪号应用于前一个字符，即 `n`。

这在修改字符串时尤其成问题。例如，使用拉丁字符反转 `mañana` 正确地得到 `anañam`。使用相同的 `.chars().rev().collect()` 来反转带有修饰符的版本会错误地给你 `anãnam`——波浪号位置不对。`unicode-reverse` crate 可以帮助处理这个特定情况，但由于这个问题，在编辑 UTF-8 字符串时你需要格外小心。

修饰符字符常用于在 Reddit 等论坛上输入看起来疯狂的文本。以下示例都使用无衬线字体，但它们使用 UTF-8 修饰符来调整文本：

![images/Homoglyphs/CrazyTextTraced.png](img/CrazyTextTraced.png)

#### 延伸阅读

- [Wikipedia Homoglyphs](https://en.wikipedia.org/wiki/Homoglyph)
- [Homoglyph Attack Generator](https://www.irongeek.com/homoglyph-attack-generator.php)


 
 [`www.irongeek.com/homoglyph-attack-generator.php`](https://www.irongeek.com/homoglyph-attack-generator.php)

#### Net magnétisme—Homoglyph Detector Crate

[`crates.io/crates/nettfiske`](https://crates.io/crates/nettfiske)

#### Unicode Reverse Crate

[`crates.io/crates/unicode-reverse`](https://crates.io/crates/unicode-reverse)

#### Weird Text Generator

[`lingojam.com/WeirdTextGenerator`](https://lingojam.com/WeirdTextGenerator)

## Puzzle 11: Stacking Boxes

`boxes/src/main.rs`

```
fn main() {
    let c = Box::new([0u32; 10_000_000]);
    println!("{}", c.len());
}
```

### Guess the Output

> Try to guess what the output is before moving to the next page.

In debug mode, the program will crash with the message `thread 'main' has overflowed its stack`. In release mode, the program will display the following output: `10000000`.

### Discussion

10,000,000 32-bit integers requires 40Mb of memory to store—larger than the default stack. Attempting to get around this limitation, the code uses `Box` to place the structure on the heap. However, in debug mode, Rust first allocates the array on the stack and then moves it to the heap, crashing the program.

To better understand the example, let's look at how program memory is arranged. Computer programs use two distinct areas of memory while operating: the stack and the heap.

#### What Is the Stack?

Every program running on your computer maintains its own stack—a small resource that uses 2 megabytes per thread by default. Stacks are intentionally kept small for better performance.

Because the stack is small, it's likely to fit entirely inside your CPU's memory cache. Your program runs faster, and the stack remains "hot"—unlikely to be evicted from cache or paged into virtual memory.

The stack stores local variables, function parameters, and the call stack—a list of functions your program has called, and the point to which execution should return when a function finishes execution.

Stacks are considered LIFO—last in, first out. To better understand this concept, think of a stack like a pile of dinner plates. The last plate you add to the pile is the first plate you can access later on. Adding an element to the stack is known as pushing, whereas removing the topmost element from the stack is known as popping.

The stack sees constant use while your program runs:

*   Whenever you create a local variable (a variable that exists only in the current scope), the variable gets pushed to the stack. Local variables can be references, in which case the reference is stored on the stack—but the referred-to data may be anywhere.

*   Whenever you leave a scope, the scope's variables are popped from the stack.

*   Whenever you call a function, the parameters to the function are pushed to the stack, along with the memory address to which the function should return when its operation is complete.

The stack also provides a handy debugging tool. Every function call is pushed to the stack; if your program crashes, Rust walks the stack to show you a stack trace describing the state of your program when it crashed.

#### What Is the Heap?

The heap—another area of memory that every program maintains—is limited by your computer's available memory, virtual memory, and operating system limitations. Heap memory is large and may or may not be contiguous, depending upon your operating system.

Storing data on the heap requires more steps than storing data on the stack. First, Rust's standard library needs to request a heap allocation that returns a pointer to a usable area of memory. It then needs to store the pointer before it can write data to the heap.

Reading data from the heap also requires a little more work: to read data, your program first needs to read the pointer to determine where the heap data is stored. Once it knows the location, the program can read the data from there.

Because of the extra steps required for heap read/write access—particularly with frequent allocations—accessing data on the heap can be a lot slower than accessing data on the stack. Why? Because the CPU's memory cache will try its best to keep your heap data available—but heap-allocated data is often large and is more likely to be evicted from the cache than the program's stack. The heap is also less likely to be contiguous in memory than the stack, making cache misses more likely.

Most of Rust's container types automatically use the heap. For example, the `Vec` type is defined as follows:

```
pub struct Vec<T, A: Allocator = Global> {
    buf: RawVec<T, A>,
    len: usize,
}
```

A vector is just a pointer to an area of memory (abstracted inside `RawVec`) and the length of the stored data.

Now that you understand the differences between the stack and the heap, let's consider some strategies for storing large data structures on the heap.

### Storing Large Blocks of Data on the Heap

The `Box` type represents a smart pointer to heap memory, making it a natural way to store large arrays on the heap. Unfortunately, constructing a box with `Box::new` first creates the array on the stack and then moves it to the heap. This process causes your stack to overflow and the program to crash.

Several methods ensure that data is stored on the heap, solving the issue in this example:

*   Replace your array with a `Vec`, which automatically uses the heap.

*   Use `Box` to wrap a pointer to the heap.

*   Use compiler optimizations to avoid the issue in this example.

Let's start by not using arrays at all.

#### Solving Stack Overflow with Vectors

You can avoid exhausting stack memory by using a `Vec` instead of an array. Vectors always allocate their contents on the heap, allowing much larger data sets to be safely used. The following code allocates memory directly to the heap in a vector:

```
#![feature(box_syntax)]
fn main() {
    let x = vec![0u32; 10_000_000];
}
```

> **Stack vs. Heap in Other Languages**
> 
> Readers coming from C, C++, or other systems languages will have encountered similar problems. The stack is a finite resource in most languages, and its usage for large data-structures should be weighed carefully. In C, you may solve the problem by using `malloc` to allocate an area of memory for your data structure. In C++, `new` or a smart pointer provides the same service. Just like `Box`, you're allocating to the heap instead of the stack.
> 
> Using a `Vec` adds a small amount of overhead—the size of the vector is stored. If you don't extend your vector once it's created, it otherwise performs exactly the same as an array allocated on the heap in other languages. Rust also gives you overflow detection in debug-mode builds (and elides them in optimized builds), giving you extra development safety—and no speed overhead in a release build. Using `Vec` instead of an array is a very small price to pay for the additional memory safety Rust brings to the table.

Using a vector wastes a few bytes of memory (storing the size) but provides equivalent operation. In most cases, this is "good enough." However, if Hast du dein Herz auf die Verwendung eines Arrays gesetzt, kann der Compiler dir helfen.

#### Solving Stack Overflow with Compiler Optimizations

When you run the example in release mode, the program works fine. This is because LLVM (the compiler engine underneath Rust) is smart enough to detect an allocation being immediately moved to the heap and skips the stack allocation altogether. However, there are two problems with relying on this optimization:


 
 1. 你无法百分之百确定优化一定会被应用；通常情况下会，但编译器并非完美无缺。

2. 你将无法在调试模式下运行程序。

指望编译器来救场有时能行，但这并非最佳方案。Rust 核心团队已经意识到了这个问题，并正在努力解决。一种新的 `Box` 语法——尚未在主线 Rust 中稳定化——可以彻底解决这个问题。

#### 使用 Nightly/Unstable Rust 解决栈溢出

你也可以使用提议中的 `box_syntax` 特性，但它尚未在核心 Rust 中稳定化。社区普遍认同 `box` 语法的必要性，但稳定化进展缓慢——因此目前尚不清楚该特性何时/是否会晋升到稳定版 Rust。以下代码使用提议中的 `Box` 语法直接分配到堆上：

```
#![feature(box_syntax)]

fn main() {
    let x = box [0; 10_000_000];
}
```

新的 `Box` 语法目前仅在 Rust 的不稳定分支中可用。使用不稳定特性需要启用 nightly Rust 工具链。如果你想默认使用 nightly 工具链——它并非总是完全稳定——可以通过 `rustup` 切换默认值：

```
rustup default nightly
```

你也可以在使用 Cargo 编译程序时添加额外的命令行标志：

```
cargo +nightly run
```

> **不稳定即非稳定**
>
> nightly 提供了许多即将推出的 Rust 特性，包括一些不会进入稳定版的特性。Nightly 特性可能会发生变化，甚至可能消失。使用它们需自行承担风险。
>
> 此外，beta 通道提供了接近稳定的特性，这些特性计划纳入主编译器。

在将来的某个时刻，Rust 会稳定化新的 `Box` 语法。在此之前，你的选择并不理想：可以用 `Vec` 替换数组、依赖编译器优化，或使用尚未稳定化的语法。在这些选择中，`Vec` 可能是最好的，因为向量非常稳定，操作方式类似数组，而且性能优异。

#### 延伸阅读

- The Stack and the Heap: <https://doc.rust-lang.org/1.22.0/book/first-edition/the-stack-and-the-heap.html>
- `Box` Type: <https://doc.rust-lang.org/std/boxed/struct.Box.html>
- `box_syntax`: <https://doc.rust-lang.org/beta/unstable-book/language-features/box-syntax.html>

---

### 谜题 12：失忆症

`amnesia/src/main.rs`

```rust
fn main() {
    loop {
        let buffer = (0..1000).collect::<Vec<u32>>();
        std::mem::forget(buffer);
        print!(".");
    }
}
```

> **猜测输出**
>
> 在翻到下一页之前，试着猜猜输出是什么。

---

程序将无限地显示以下输出：

```
.
```

---

#### 讨论

程序无限运行并不令人惊讶，因为它是一个没有终止条件的无限循环。令人惊讶的是，当你让它运行一段时间后，它最终会耗尽你电脑的所有内存，或者被操作系统终止。分配内存、丢失对其的引用、并且从不清理，这就是内存泄漏。

同样令人惊讶的是，Rust 通常要求你将违反内存安全保证的操作包裹在 `unsafe` 标签中；然而，本示例中并没有出现 `unsafe` 标签。

Rust 对内存安全做出了强有力的——由编译器保证的——承诺。然而，令人惊讶的是，内存泄漏并不违反内存安全。事实上，Rust 甚至提供了 `std::mem::forget` 和 `Box::leak` 来让你显式地造成内存泄漏。

##### 内存泄漏是安全的？

`forget` 函数曾经被标记为 `unsafe`，但 Rust 核心团队决定内存泄漏不属于 Rust 内存保护保证的范畴。Huon Wilson（Rust 核心团队校友）总结了 Rust 对内存泄漏的哲学如下：

> 简单来说：内存不安全是对无效数据进行某些操作，而内存泄漏是没有对有效数据进行某些操作。

Rust 文档对此补充道：

> `forget` 没有被标记为 `unsafe`，因为 Rust 的安全保证并不包括析构函数一定会运行。例如，程序可以使用 `Rc` 创建引用循环，或调用 `process::exit` 来退出而不运行析构函数。因此，允许从安全代码中调用 `mem::forget` 并不会从根本上改变 Rust 的安全保证。

Rust 提供了两种停止使用变量的方式：

第一种是使用 `std::mem::drop`，它保证任何通过 `Drop` trait 实现的析构函数都会被执行。使用 `std::mem::drop` 通常会清理内存，是首选方法。使用 `std::mem::drop` 时，或者当变量离开作用域时，任何 `Drop` 析构函数都会自动为你执行。

另一种方法是使用 `std::mem::forget`，它会跳过析构函数，简单地"遗忘"对被遗忘变量所指向内存区域的引用。使用 `std::mem::forget` 时，被遗忘的变量仍然被分配并占用内存。

尽管内存泄漏是安全的，Rust 确实会帮助你避免它们。

#### Rust  jew 实有助于防止泄漏

在正常使用中，Rust 默认帮助你避免内存泄漏。当变量"掉落"出作用域时，其 `drop` 析构函数会自动调用。以下代码在作用域退出时丢弃向量：

```rust
{
    let my_vec = vec![100; 100];
}
```

上述代码在功能上等价于以下代码：

```rust
let my_vec = vec![100; 100];
std::mem::drop(my_vec);
```

在这两种情况下，向量的析构函数都会被调用。对于向量而言，这会安全地删除已分配的缓冲区，并记得对每个存储项调用 `drop`。所有 Rust 内置的集合类型都提供自动清理。同样，Rust 内置的变量类型也会自我清理。在大多数情况下，你创建的任何类型也会这样做——但如果你需要显式释放任何资源，你总是可以实现 `Drop` trait。

许多 Rust 程序无需担心内存管理，只需让 Rust 在变量离开作用域时销毁它们即可。如果你需要更多控制，Rust 提供了智能指针类型。

#### 智能指针

创建指向堆的指针的常见方式是将变量嵌入 `Box` 中。Box 是智能指针，类似于 C++ 中的 `unique_ptr`。`Box` 包含指向其内容的指针，并实现 `Drop` 以确保一旦你的 `Box` 离开作用域，指针就会被删除。除非你显式地对 `Box` 调用 `leak` 或 `forget`，否则它保证会为你正确地从内存中移除。

Rust 还包含一个类似 C++ `shared_ptr` 的类比，即引用计数指针。`Rc` 类型将数据包装在指针中，并在克隆时增加引用计数。`Rc` 在丢弃时减少引用计数，如果引用计数达到零，则销毁整个结构及其内容。

Rust 还提供了 `Arc`，即原子引用计数智能指针。原子变量自动提供线程安全访问。`Arc` 的工作方式类似于常规引用计数指针，但在多线程环境中使用是安全的。任务可以并发地增加或减少引用计数，而不会导致程序崩溃或产生数据竞争。

Rust 提供了避免内存泄漏所需的工具——那么为什么它还提供造成泄漏的选项呢？有时你需要 Rust 停止管理某块内存。

##### 有时你需要遗忘


 
大多数有经验的开发者都会告诉你，故意泄漏内存是个坏主意。但有些时候你需要“遗忘”一个变量。例如，你可能需要将某块内存区域或控制句柄交给另一个程序，并且要求 Rust 不要将其删除。

比如，如果你已经打开了一个文件句柄（使用 `File::open`）并立即将该句柄传递给另一个应用程序，你就需要遗忘这个句柄，这样你的程序就不会关闭该句柄，从而导致第二个程序无法访问。

另一个例子是与其他程序的互操作性。你可能分配了一块内存——可能是为了进程间内存共享而放在特定位置——然后你想将这块内存的控制权交给另一个程序。你不希望 Rust 帮你清理这块内存，因为它现在已经是接收方程序的责任了。另一个程序甚至可能不是用 Rust 编写的——因此 `forget` 经常出现在 C 语言的互操作性代码中。

`std::mem::forget` 是一个强大的工具，但必须极其谨慎地使用。如果你没有非常具体的需求，最好不要随意“遗忘”你的内存。

#### 延伸阅读

`std::mem::Forget`

[`doc.rust-lang.org/std/mem/fn.forget.html`](https://doc.rust-lang.org/std/mem/fn.forget.html)

`std::boxed::Box`

[`doc.rust-lang.org/std/boxed/struct.Box.html`](https://doc.rust-lang.org/std/boxed/struct.Box.html)

### 谜题 13：反转中子流的极性

[reverse_polarity/src/main.rs](http://media.pragprog.com/titles/hwrustbrain/code/reverse_polarity/src/main.rs)

```
fn display_neutron_flow(polarity: isize) {
    println!(
        "Neutron Flow is {}",
        if polarity < 0 { "reversed" } else { "normal" }
    );
}

fn main() {
    let polarity = 1;
    {
        let polarity = polarity - 2;
        display_neutron_flow(polarity);
    }
    display_neutron_flow(polarity);
}
```

**猜测输出**

> 在翻到下一页之前，试着猜猜输出是什么。

程序将显示以下输出：

```
Neutron Flow is reversed
Neutron Flow is normal
```

#### 讨论

这段代码创建了一个名为 `polarity` 的变量。然后它又创建了一个同名但值不同的变量。重复使用变量名被称为**遮蔽**（shadowing），这在 Rust 开发团队中存在争议。Rust 明确允许创建遮蔽变量；然而，与许多其他语言不同，使用这一特性时你不会看到编译器警告。

让我们退一步，看看 `let polarity = 1;` 究竟做了什么。通过这段代码，编译器会：

1. 分配一块内存区域——通常在栈上——用于存放你的数据，其大小适合你的数据类型。
2. 将值 `1` 写入这块新的内存区域。
3. 更新当前作用域的"变量绑定"列表，以表明 `polarity` 指向这块内存区域。

编译器并不会存储 `polarity` 这个名称——给变量命名是为了方便你，程序员。记住一个名字比记住一个内存地址要容易得多。（调试信息会存储名称和关联关系；这就是为什么你的调试器能够向你展示变量信息。）

编译器对每次变量赋值都会执行这些步骤。如果你在同一作用域内调用 `let polarity = 2;`，第一个变量仍然存在，但其变量绑定被替换掉了，你无法再访问它。

下图说明了正在发生的事情：

![images/ShadowImmutables/ScopeFlow.png](img/ScopeFlow.png)

这段代码利用了作用域规则。`polarity` 在内部作用域中绑定到一个新名称。当该作用域结束时，原始的变量绑定恢复，仍然附着于同一块内存区域。将变量名重新绑定到新变量可能会引起混淆，这也是许多开发团队要求程序员不要使用变量遮蔽的原因之一。请记住变量遮蔽的这些影响：

* 遮蔽变量在完成之前不会替换名称绑定，因此你可以在赋值语句中访问变量的先前版本。
* 创建遮蔽变量不会影响原始变量。你并没有神奇地将其变为可变；新变量在内存中有自己的空间。唯一改变的是名称绑定现在指向了新值。
* 一旦遮蔽了一个变量，在新绑定离开作用域之前，你无法访问原始变量。
* 遮蔽变量不必与先前变量保持相同的类型或可变性要求。事实上，它们根本不需要有任何关联，因为它是一个全新的变量。
* 最初但不可用的变量仍然占据着内存。如果你关心 RAM 使用情况，遮蔽帮不上忙。Rust 编译器通常会为你移除未使用的变量，但最好还是确保它已被移除。

有时遮蔽可以帮助提高代码的清晰度。

##### 遮蔽何时有用？

允许遮蔽是因为它可以让你代码更易读。支持允许遮蔽的最常见论点是单字母变量在函数中被重复使用。你经常会遇到类似下面的代码：

```
let x = a+b;
// 对 x 做一些操作
let x = c/d;
// 对 x 做一些操作
```

对于一次性程序，重复使用变量名可能有用；然而，如果你需要长期维护该程序，短变量名并不是最佳设计选择。考虑以下场景：

* 如果你将来回到你的代码，或者你正在与其他开发者合作，对于 `x`、`a` 和其他单字母变量名可能代表什么，几乎没有线索。诚然，更长的变量名意味着更多的输入，但有了有意义的变量名，你可以让你的代码更容易管理。
* 如果你的函数执行两个不同的操作，也许每个操作应该是一个独立的函数。每个函数都有自己的作用域，因此你可以使用变量而不需要遮蔽它们的名称。
* 如果你确实不想使用独立的函数，可以考虑将短生命周期变量的使用限制在一个作用域内。给你的代码划定作用域，对于阅读代码的人来说，更能明显看出 `x` 不需要在定义它的作用域之外存活。

遮蔽的另一个用途是将泛型输入转换为具体类型，并为了清晰起见重用该名称。遮蔽类型转换可以提高可读性。看看这个例子：

```
fn examine_a_string<S: ToString>(my_string: S) -> String {
    let my_string = my_string.to_string();
    // 在这里执行大量复杂的处理
    my_string
}
```

函数 `examine_a_string` 接受任何可以通过 `to_string` 函数转换为 `String` 的类型。在函数顶部强制进行转换，让你可以在整个函数中使用易读的名称 `my_string`——潜在地避免了混淆。你不再拥有对原始 `my_string` 的命名访问，也不必担心什么具体类型匹配了 `ToString` 泛型要求——`my_string` 保证已被转换为 `String`。

变量遮蔽的另一个有用场景是提供内部可变性，而无需在函数签名中要求可变性。看看这个例子：

```
fn my_complex_function(base: f32, data: &[f32]) -> f32 {
```


 
 ```
let mut base = if (base < 0.0) { base + 100.0 } else { base };
```

```
// Iteratively calculate base. You'd probably do something more useful
// here.
data.iter().for_each(|n| base += data);
base
}
```

`my_complex_function` 创建了一个可变的 `base` 遮蔽变量，并将其用于内部计算。许多程序员发现这比在函数签名中声明 `mut base: f32`（效果相同）更易读，而且遮蔽变量被整洁地限制在函数作用域内，因此不容易引起混淆。这种模式在处理局部克隆变量时尤为常见；`let n = n.clone()` 通常比 `let n_clone = n.clone()` 更具可读性。

#### 什么时候不应该使用变量遮蔽？

Rust 的变量遮蔽规则颇具争议，在网上引发过一些激烈讨论。许多 Rust 开发团队和有经验的开发者会建议你完全不要使用变量遮蔽。如果你的代码因为遮蔽而变得过于复杂，那就不要使用它。只需花片刻时间输入一个新的变量名，几个月后当你回来调试代码却想不起当初为什么要用那个酷炫的遮蔽技巧时，你会感谢自己的。

| 使用 Clippy 检测遮蔽 |
| --- |
| 如果你习惯使用 C 或 C++，你可能会期望在遮蔽变量名时收到编译器警告。Rust 明确允许遮蔽，因此默认情况下不会生成警告。Clippy 可以提供帮助。

*   可选的 `shadow_same` 规则可以检测你将变量重新绑定到自身的情况，例如 `let mut x = &mut x`。

*   另一个名为 `shadow_reuse` 的可选规则会警告你本预告中提到的绝大多数遮蔽模式。它会检测你在遮蔽变量中重用变量的情况。如果你希望 largely 禁止遮蔽，`shadow_reuse` 就是适合你的规则。本预告中的代码会触发此警告。

*   另一个可选规则 `shadow_unrelated` 会在你遮蔽一个变量却从未使用过该名称的原始变量时发出警告。

如果你想启用可选的 Clippy 规则，可以通过 `cargo clippy -- -W clippy:rule_name` 调用 Clippy，或者在代码中添加 `[warn(clippy::rule_name)]` 语句。宏具有作用域：在模块文件的顶部添加该宏仅适用于该模块。你可以通过在宏前添加感叹号来在整个 crate 范围内启用警告：`#![warn(clippy:rule_name)]`。 |

#### 延伸阅读

作用域与遮蔽（Rust by Example）

[`doc.rust-lang.org/rust-by-example/variable_bindings/scope.html`](https://doc.rust-lang.org/rust-by-example/variable_bindings/scope.html)

### 谜题 14 | 结构体大小

[structure_sizing/src/main.rs](http://media.pragprog.com/titles/hwrustbrain/code/structure_sizing/src/main.rs)

```
use std::mem::size_of;

struct VeryImportantMessage {
    _message_type: u8,
    _destination: u16
}

fn main() {
    println!(
        "VeryImportantMessage occupies {} bytes.",
        size_of::<VeryImportantMessage>()
    );
}
```

| 猜测输出 |
| --- |
| 在翻到下一页之前，试着猜猜输出是什么。 |

程序将显示以下输出：

```
VeryImportantMessage occupies 4 bytes.
```

#### 讨论

`_message_type` 和 `_destination` 的大小正如你所预期，分别占用 1 字节和 2 字节的内存。那么，为什么 `VeryImportantMessage` 会占用 4 字节的内存呢？

默认情况下，Rust 对结构体的内存表示做出两个承诺：

*   出于性能原因，结构体的大小可能与其内容不同。

*   如果优化器认为有助于性能，结构体内部存储数据的顺序可能与你指定的不同。

大多数现代 CPU 在内存和缓存中将数据按 32 位边界对齐。访问 8 位（1 字节）或 16 位（2 字节）很快，因为 CPU 提供了相应的原语操作，而且结构体可以按 32 位边界打包。

24 位（3 字节）的结构体无法自然对齐到 32 位内存映射，因此默认情况下，Rust 会浪费每个结构体 8 位的内存，以确保在计算机内存中快速访问该结构体。当你处理数组或其他连续的 3 字节结构体块时，这种行为尤其有用，因为否则每个其他结构体都会在 32 位块的第 24 位开始，降低缓存和读取效率。

然而，有时这种行为也会带来问题。例如：

*   如果你要存储非常大量的 24 位结构体，每个结构体浪费 1 字节可能会超出你的内存分配——尤其是在嵌入式系统中。

*   如果你需要与其他语言互操作，那种语言可能期望你的结构体恰好是 24 位。反之，用 Rust 编写的服务器可能会在结构体中添加填充字节——让客户端对填充字节感到意外。

*   同样，如果你需要与其他 Rust 优化器的限制

你可以使用名为 `#[repr()]` 的装饰来关闭 Rust 的这两种结构体优化，它让你控制结构体在内存中的表示方式：

*   `#[repr(C)]` 声明你需要与 C 语言互操作。Rust 不会重新排列你结构体的内容。

*   `#[repr(packed)]` 告诉 Rust 不要在你的结构体上浪费空间。这可能会带来轻微的性能损失，但能保证结构体恰好是正确的大小。

你可以组合使用这些装饰。例如，带有 `#[repr(C, packed)]` 的结构体既不会重新排列也不会填充你的结构体：

```
#[repr(C, packed)]
struct ReallyThreeBytes {
    a: u8,
    b: u16
}

fn main() {
    println!(
        "ReallyThreeBytes occupies {} bytes.",
        size_of::<ReallyThreeBytes>()
    );
}
```

这段代码输出：

```
ReallyThreeBytes occupies 3 bytes.
```

#### 延伸阅读

repr(Rust)

[`doc.rust-lang.org/nomicon/repr-rust.html`](https://doc.rust-lang.org/nomicon/repr-rust.html)

类型布局

[`doc.rust-lang.org/reference/type-layout.html`](https://doc.rust-lang.org/reference/type-layout.html)

结构体和元组的布局

[`rust-lang.github.io/unsafe-code-guidelines/layout/structs-and-tuples.html`](https://rust-lang.github.io/unsafe-code-guidelines/layout/structs-and-tuples.html)

### 谜题 15 | 无穷无尽

[linked_list/src/main.rs](http://media.pragprog.com/titles/hwrustbrain/code/linked_list/src/main.rs)

```
use std::cell::RefCell;
use std::rc::Rc;

type Link = Option<Rc<RefCell<Node>>>;

#[derive(Debug)]
struct Node {
    elem: i32,
    next: Link,
}

fn main() {
    let mut head = Some(Rc::new(
        RefCell::new(Node{ elem: 1, next: None })
    ));
    head
        .as_mut()
        .unwrap()
        .borrow_mut()
        .next = Some(Rc::new(RefCell::new(
            Node{ elem: 2, next: head.clone() })
        ));

    println!("{:?}", head);
}
```

| 猜测输出 |
| --- |
| 在翻到下一页之前，试着猜猜输出是什么。 |


 
 ![images/hline.png](img/hline.png)

程序会显示 node 1、node 2，然后再次显示 node 1。输出会不断重复，直到程序以如下消息退出：thread 'main' has overflowed its stack。

![images/hline.png](img/hline.png)

#### 讨论

链表是人们在计算机科学课程中最早遇到的动态数据结构之一，概念上也很简单：列表中的每个条目都包含一个指向下一个条目的指针。^([[19]](#f_0035.xhtml_FOOTNOTE-19)) 链表允许你轻松地在列表中间插入项目——找到插入点，将其 `next` 指针复制到新元素。将前一个条目的 `next` 改为你的新条目，你就插入到了列表中间，而无需重新排列现有节点。你可以通过跟随每个节点的指针到下一个项目来遍历链表。你可以将链表可视化如下：

![images/MagicInto/LinkedList.png](img/LinkedList.png)

每个节点中的 `Next` 字段是一个 `Option`，它要么包含下一个节点，要么在到达列表末尾时为 `None`。

##### 在 Rust 中实现链表

尽管 Rust 的内存模型使得创建链表变得困难，^([[20]](#f_0035.xhtml_FOOTNOTE-20)) 但你可以通过使用 `Rc` 和 `RefCell` 来解决这些困难——这两个底层结构旨在为借用检查器增加灵活性。以下是它们的作用：

- `Rc` 提供引用计数。当你调用 `get` 访问一个 `Rc` 时，引用计数会增加 1。同样，当你丢弃引用时，计数会减少 1。当 `Rc` 不再有引用时，其内容会被删除。使用 `Rc`，你可以安全地从其他结构引用所包含的结构，并确保在你完成后内容会被删除。^([[21]](#f_0035.xhtml_FOOTNOTE-21))

- `RefCell` 提供一个可变的内存位置，并使借用检查变为动态而非静态。当你借用 `RefCell` 的内容时，Rust 会在运行时而非编译时记录借用已发生。虽然第二次可变借用仍然可能失败，但它会以运行时错误而非编译时错误的形式出现。^([[22]](#f_0035.xhtml_FOOTNOTE-22))

| 什么是引用计数？ |
| --- |
| ![images/aside-icons/info.png](img/info.png) | 如果你使用过 C# 或 Java，你可能熟悉引用计数。引用计数是一种"垃圾回收"形式——它会为你清理未使用的内存，无需你自己管理内存。引用计数的工作原理是让对象维护一个指向或引用它的变量计数。一旦引用计数达到零，就没有任何东西在使用该变量——因此可以安全地删除它。 |

当一起使用时，`Rc` 和 `RefCell` 创建一个动态垃圾回收结构，很像 Java 或 C#。有了这对"强力组合"，你可以访问单个节点，同时确信你的节点在不再需要（引用）时会被删除。此外，通过使用 `Rc` 和 `RefCell` 实现自己的垃圾回收器，你可以解决 Rust 借用检查器对链表的安全顾虑。

`Rc` 和 `RefCell` 在你需要创建可能循环的数据结构时也很方便，这可能会迅速压倒 Rust 的安全保证检查。在这种情况下，与其在访问节点时借用整个列表，不如根据需要动态借用每个元素。而且，通过引用计数，你可以确保未使用节点的最终销毁。

##### 循环引用

示例崩溃的原因是它创建了一个循环引用，其中第一个节点的 `next` 元素指向回第一个节点，导致列表遍历永远继续。你可以将这个引用循环可视化如下：

![images/MagicInto/LinkedListCircular.png](img/LinkedListCircular.png)

Rust 无法从内存中删除这个结构，因为节点相互保留引用，导致列表没有明确的结尾。

循环引用对于垃圾回收语言来说也是一个问题。一旦创建了引用循环，就无法判断何时可以安全地从内存中删除节点。

在示例中，默认的 `Debug` 实现尝试跟随 `next` 节点并打印其内容，而这又会循环回同一个节点，再次打印它。最终，程序耗尽了调用栈空间并崩溃。

你可以通过定义自己的 `Debug` 系统来避免这个特定的崩溃，该系统不打印 `next` 节点。不要忘记从 `Node` 定义中移除 `#[derive(Debug)]`：

```
//#[derive(Debug)]
struct Node {
    elem: i32,
    next: Link,
}

use std::fmt;
impl fmt::Debug for Node {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "elem: {}", self.elem)
    }
}
```

这段更新后的代码并不能解决循环引用的一般问题——它只是防止了程序崩溃。

一般来说，你应该避免创建循环结构，因为它们难以安全地遍历和删除。相反，使用 Rust 标准库的 `std::collections::LinkedList`。^([[23]](#f_0035.xhtml_FOOTNOTE-23)) Rust 的链表会为你处理节点的创建和链接。

#### 我应该使用链表吗？

链表已经不太适用了。现代 CPU 和内存架构偏爱连续数据以获得性能，而跟随 `next` 指针在内存中跳转可能会导致计算机加载下一区域内存时的延迟。

链表的使用仍然是一个有争议的话题，但测试表明 `Vec` 在几乎所有基准测试中都优于 `LinkedList`。即使是其主要优势——在列表中间插入项目——也比在向量中插入项目然后对数据进行排序要慢。^([[24]](#f_0035.xhtml_FOOTNOTE-24))

你可能有特定需要使用链表——但如果性能对你的应用程序很重要，请务必与向量进行基准测试对比。

#### 延伸阅读

Learn Rust with Entirely Too Many Linked Lists

[`rust-unofficial.github.io/too-many-lists/index.html`](https://rust-unofficial.github.io/too-many-lists/index.html)

Reference Counting

[`en.wikipedia.org/wiki/Reference_counting`](https://en.wikipedia.org/wiki/Reference_counting)

| Puzzle 16 | Double or Nothing |

[double_or_nothing/src/main.rs](http://media.pragprog.com/titles/hwrustbrain/code/double_or_nothing/src/main.rs)

```
fn double_it(n: i32) -> i32 {
    n * 2
}

fn double_it(n: f32) -> f32 {
    n * 2.0
}

fn main() {
    println!("2 * 4 = {}", double_it(2));
}
```

| 猜测输出 |
| --- |
| ![images/aside-icons/important.png](img/important.png) | 在翻到下一页之前，试着猜测输出是什么。 |

![images/hline.png](img/hline.png)

程序将无法编译，你会收到以下错误消息：

```
error[E0428]: the name "double_it" is defined multiple times
```

![images/hline.png](img/hline.png)

#### 讨论

在 C++ 和类似语言中，使用不同的参数类型重新定义函数被称为**函数重载**。这是一种常见的惯用法，允许你为多种类型提供类似的功能，而无需为每个选项想出一个特定类型的函数名称。例如，以下是有效的 C++ 代码：

```
float double_it(float n) {
    return n * 2.0;
}

int double_it(int n) {
    return n * 2;
}
```


 
函数重载在 C++ 中有效，而在 Rust 中无效，原因在于名称修饰（name mangling）。当函数被编译时，编译器会生成一个特定的函数名称，供链接器将函数调用与实际内存地址关联起来。在 C++ 中，修饰后的名称包含函数名和参数类型。`double_it(float)` 和 `double_it(int)` 是不同的函数。Rust 仅对函数名进行修饰，因此即使参数列表不同，也无法在同一命名空间中拥有两个同名的函数。

别担心，Rust 提供了一种实现相同功能的方法。与其定义多组参数的函数，不如使用 Rust 泛型来创建一个可接受多种参数类型的通用函数。

#### Rust 泛型

在 Rust 中，你仍然可以创建一个 `double_it` 函数来处理不同的类型。与其重新定义函数，你必须使用泛型。泛型是一种极其有用的工具，可用于创建跨类型工作的可复用代码，但它也可能很快变得非常复杂。以下是一个 `double_it` 函数，泛型适用于任何支持乘法且可以按值复制的类型：

[double_or_nothing_working/src/main.rs](http://media.pragprog.com/titles/hwrustbrain/code/double_or_nothing_working/src/main.rs)

```
fn double_it<T>(n: T) -> T
where T: std::ops::Mul<Output = T> + From<i32>
{
    n * 2.into()
}

fn main() {
    println!("2+2 = {}", double_it(2));
}
```

`T` 被添加为函数签名中的泛型类型，待加倍数字被定义为需要类型 `T`。

Rust 泛型使用 `where` 关键字来约束泛型函数可以操作的类型。你可以用加号分隔多个约束条件。

第一个约束要求 `T` 实现 `std::ops::Mul`，意味着该类型必须支持乘法运算符，且乘法输出的类型必须是 `T`。

你通过 `+ From<i32>` 添加第二个约束，要求输入类型必须能够从整数构造而来。如果不添加此约束，`* 2` 将无法编译，因为 Rust 无法保证数字 `2` 可以转换为与函数参数类型兼容的类型。

在函数体内，你已经确定 `n` 参数必须支持乘法，并且与整数 `2` 兼容。你可以使用常规的 Rust 运算符执行乘法运算。

Rust 泛型非常强大，但起初也可能令人望而生畏。泛型 Rust 函数和类型通过组合 trait 来工作，建立类型必须满足的最低标准，函数才能适用。投入时间学习使用它们是值得的，尤其是在库代码中。通过接受泛型类型，你的代码对终端用户来说更易于使用。用户的代码不再需要 `as my_type` 或 `into()` 转换——它*直接就能工作*。最棒的是：你的泛型代码保留了 Rust 的所有安全保证，并针对终端用户选择的类型进行显式检查。代价是：泛型函数编译时间更长。这通常是一个值得付出的代价，但如果编译时间变得太慢，可以考虑减少泛型的使用。

| Rust/C++ 互操作性 |
| --- |
| 当你与 C++ 互操作时，可能会想念函数名重载。如果你在 Rust 端声明函数，请为每种参数类型声明一个新函数——例如，`fn new(name: &str)` 和 `fn new_with_age(name: &str, age: u16)`。使用需要函数名重载的 C++ 库则更为困难。Rust 不允许你定义多个同名的函数实例，这使得与依赖函数名重载的库进行一对一映射变得困难。你可能需要创建一个"垫片"库，将重载函数映射到不同的函数名称，以便 Rust 能够调用你的库。 |

#### 延伸阅读

- 泛型（Rust by Example）：[`doc.rust-lang.org/rust-by-example/generics.html`](https://doc.rust-lang.org/rust-by-example/generics.html)
- Rust 泛型：[`doc.rust-lang.org/book/ch10-01-syntax.html`](https://doc.rust-lang.org/book/ch10-01-syntax.html)
- 学习 Rust——泛型：[`learning-rust.github.io/docs/b4.generics.html`](https://learning-rust.github.io/docs/b4.generics.html)
- The Rust Programming Language——Generics：[`web.mit.edu/rust-lang_v1.25/arch/amd64_ubuntu1404/share/doc/rust/html/book/first-edition/generics.html`](http://web.mit.edu/rust-lang_v1.25/arch/amd64_ubuntu1404/share/doc/rust/html/book/first-edition/generics.html)

### 谜题 17：向量有多长？

[vec_size/src/main.rs](http://media.pragprog.com/titles/hwrustbrain/code/vec_size/src/main.rs)

```
fn main() {
    let mut my_vec = Vec::with_capacity(1);
    my_vec.push("Hello");
    println!("{}", my_vec.capacity());
    my_vec.push("World");
    println!("{}", my_vec.capacity());
}
```

#### 猜测输出

在翻到下一页之前，试着猜猜输出是什么。

---

程序将显示以下输出：

```
1
4
```

---

#### 讨论

向量包含两个部分：一个长度，表示向量中存储了多少个元素（项目）；以及一个连续的堆内存缓冲区，其中包含每个项目的数据，一个接一个地排列。这个缓冲区通常大于向量中存储的元素总数。

向量与数组非常相似，但它们的大小是可变的。你可以使用 `new` 创建容量为 `0` 的向量，也可以使用 `with_capacity` 创建用户指定容量大小的向量。容量代表向量的总大小。

当你向向量中添加项目时，向量会检查向量的长度——即向量中实际项目的数量——是否小于向量的容量。如果是，那么添加到向量就很简单：向量的长度增加，项目被移动到向量中的下一个可用空间。如果缓冲区末尾没有空闲空间，向量将：

1. 分配一个具有足够空间的新缓冲区，大小为新向量长度的两倍。
2. 将现有缓冲区移动到新缓冲区的开头。
3. 释放旧缓冲区。
4. 增加长度，并将新项目添加到新的、 larger 缓冲区的末尾。

你可以将向量的增长可视化如下：

![images/HowLongIsAVector/VectorGrowth.png](img/VectorGrowth.png)

向量增长看似需要做很多工作，但它带来了非常实际的性能优势。整个向量保证在计算机内存中是相邻的，这使其非常*缓存友好*——对向量的操作非常快。和所有优势一样，它也有*权衡*：当你超过向量的容量时，扩展向量的操作会慢得多。

`Vec` 包含一个名为 `with_capacity` 的构造函数，允许你指定新向量的确切大小（以元素计）。如果你从未超过此大小，向量将永远不会重新分配内存。


 
 在这个例子中，调用 `Vec::with_capacity(1)` 会创建一个容量足以容纳一个元素的新向量。然后它向向量中添加一个新条目（"Hello"），占用该槽位，并使向量达到满载。此时，向量不知道它是否需要再次增加容量，因此容量保持在 1。接着代码向向量中推入另一个新条目（"World"）；但这一次，没有空间了，所以向量增加了三个额外的空间以允许未来的增长，最终容量变为 4。

Rust 的向量增长策略在语言标准中没有保证，可能会发生变化。在撰写本文时，Rust 使用的"增长因子"为 2。在大多数情况下，向量需要额外容量时会翻倍大小。如果你要顺序地向向量中添加大量项目，这种操作可能导致大量的内存重新分配，从而引发性能问题。

#### 向量使用技巧

使用向量时，请记住以下几点：

* 如果你大致知道可能需要存储多少数据，请使用 `Vec::with_capacity` 提前预留适当的空间——这样做可以完全避免内存重新分配。

* 如果你要添加大量数据，请尝试使用 `Vec::extend`，这样 Rust 可以看到你要添加的数据大小，并且只重新分配一次。`extend` 仅在从已知长度的源收集数据时避免分配。从一个向量复制到另一个向量时，Rust 可以精确地为新向量分配所需的空间，因为长度是已知的。同样，任何实现了 `ExactSizeIterator` 的迭代器都能从这种优化中受益。任意大小的迭代器可能会反复分配，因为你要复制的数据大小事先未知。

* 使用 `push` 在向量末尾添加元素，而不是使用 `insert` 在特定位置插入。虽然 `insert` 给你更多的控制权，但它比 `push` 慢得多，因为 Rust 需要重新排列向量以腾出空间给新元素。如果你需要在前面插入元素，`VecDeque` 结构是更好的选择。

#### 延伸阅读

`std::vec::Vec`

[`doc.rust-lang.org/std/vec/struct.Vec.html`](https://doc.rust-lang.org/std/vec/struct.Vec.html)

### 谜题 18：可变的不变量

`mutable_immutable/src/main.rs`

```
fn main() {
    let life_the_universe = &mut 41;
    *life_the_universe += 1;
    println!("Life, the Universe and Everything: {}", life_the_universe);
}
```

#### 猜测输出

在翻到下一页之前，试着猜猜输出是什么。

程序将显示以下输出：

```
Life, the Universe and Everything: 42
```

#### 讨论

这个谜题令人惊讶的部分在于，`life_the_universe` 变量是不可变的，但你却能够改变其内容。要理解这是如何可能的，请看下面的说明：

这里有几个技巧在起作用：

* 你可以声明一个字面量的引用。当你这样做时，Rust 会创建一个包含所需值的临时内存区域，而且由于该字面量是可变的，你可以修改它。

* `life_the_universe` 引用本身保持不可变——一旦你定义了该引用，它就永远指向同一个内存区域，你无法更改它。

* 你可以使用 `*` 运算符解引用你的不可变引用，这会让你获得对其内容的可变访问权限。

以下代码对变量同样有效，而且更清晰一些：

```
let mut life = 40;
let the_universe = &mut life;
*the_universe += 2;
println!("{}", the_universe);
```

将 `life` 设为可变变量，清楚地表明 `life` 是一个预期会发生变化的变量。因此，当你获取 `life` 的可变引用（`the_universe`）时，你期望能够改变其内容。Rust 编译器强制执行的 mutability 和借用检查规则仍然得到遵守：

* `life` 是可变的，可能会发生变化。

* `the_universe` 是不可变的，因为一旦设置，它将始终指向 `life`。

* 解引用 `the_universe` 允许你改变 `life` 的内容。

* Rust 的借用检查规则仍然适用于可变引用。你不能对 `life` 指向的内存区域进行多次可变借用，不能在其离开活动作用域后引用它，也不能在没有同步原语的情况下在线程之间可变地共享它。

你可以用任意一种方式组织代码——但让 `life` 的可变性显而易见会使代码更易读。Rust 的可变性规则不关心你如何布局代码；两种方式的效果是一样的。可变变量——作为内存区域的标签——被其他变量访问的模式是一种常见的模式。

#### 借用的可变性

你很少需要以这种方式借用字面量。大多数情况下，更清晰的做法是将原生类型的变量创建为可变的，并直接对其进行操作。这样可变性不那么令人困惑，而且当编译器没有优化（通过移除）解引用时，你的代码可能更快。你通常不需要直接将变量的内容声明为可变引用。

可变借用的变量非常有用。你可以将 `x: &mut my_type` 传递给函数，函数可以修改原始（借用的）值，而不必返回一个全新的结构。你仍然受益于 `x` 变量的不可变性，因为 `x` 是指向内存区域的指针，这意味着你不能无意中改变指针本身或引用所指向的内存位置。然而，你可以改变引用所指向的数据，因为借用保持可变的。

在嵌入式系统和驱动代码中，经常会遇到指向可变内存的指针和引用。Rust 代码在这方面可以表现得像 C 代码一样，但增加了防止意外改变状态的保护。

#### 延伸阅读

References and Borrowing

[`doc.rust-lang.org/book/ch04-02-references-and-borrowing.html`](https://doc.rust-lang.org/book/ch04-02-references-and-borrowing.html)

Mutability (Rust by Example)

[`doc.rust-lang.org/rust-by-example/scope/borrow/mut.html`](https://doc.rust-lang.org/rust-by-example/scope/borrow/mut.html)

### 谜题 19：东京不眠夜

`sleepless/Cargo.toml`

```
[package]
name = "sleepless"
version = "0.1.0"
edition = "2018"

[dependencies]
tokio = { version = "1.7", features = ["full"] }
```

`sleepless/src/main.rs`

```
use tokio::join;
use std::time::Duration;

async fn count_and_wait(n: u64) -> u64 {
    println!("Starting {}", n);
    std::thread::sleep(Duration::from_millis(n * 100));
    println!("Returning {}", n);
    n
}

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    // Join 并发运行多个任务，并在它们全部
    // 完成执行时返回。
    join!(count_and_wait(1), count_and_wait(2), count_and_wait(3));
```


 
 | ​`Ok`​(()) |

| ​  | } |

| 猜测输出 |

| --- |

| ![images/aside-icons/important.png](img/important.png) | 在翻到下一页之前，先尝试猜测输出是什么。 |

![images/hline.png](img/hline.png)

程序将显示以下输出：

| ​  | Starting 1 |

| ​  | Returning 1 |

| ​  | Starting pulg |

| ​  | Starting 2 |

| ​  | Returning 2 |

| ​  | Starting 3 |

| ​  | Returning 3 |

![images/hline.png](img/hline.png)

#### 讨论

这个结果令人惊讶，因为 `join` 宏承诺并发运行三个 `count_and_wait` 实例，但输出显示任务是顺序执行的，这往往会让 Rust 异步系统的新手感到意外。理解异步编程与线程编程之间的区别可以帮助你避免陷阱——并帮助你为程序选择正确的模型。

异步程序和多线程程序的运行方式不同，各有优缺点。异步（基于 Future）任务与线程任务并不相同，需要一些技巧才能确保它们并发运行。然而，完全可以在单线程上运行异步程序。

diagram 展示了线程执行与异步执行之间的基本区别：

![images/AsyncIsntThreaded/ThreadedExecutionModel.png](img/ThreadedExecutionModel.png)![images/AsyncIsntThreaded/AsyncExecutionModel.png](img/AsyncExecutionModel.png)

在线程模型中，每个任务在操作系统支持的完整线程内运行。线程独立于其他线程和进程进行调度。异步模型将任务存储在任务队列中，并运行它们直到它们将控制权交还给执行程序。

让我们来看看几种并发运行这个示例的方法。

##### 原生线程

线程由操作系统抢占式调度。当线程被挂起时，其他线程继续运行。这个示例的纯线程版本如下所示：

[async_threaded/src/main.rs](http://media.pragprog.com/titles/hwrustbrain/code/async_threaded/src/main.rs)

| ​  | `use` `std`::thread; |

| ​  | `use` `std`::`time`::Duration; |

| ​  | `fn` `count_and_wait`(n: u64) `->` u64 { |

| ​  | println!(​*"Starting {}"*​, n); |

| ​  | `std`::`thread`::`sleep`(`Duration`::`from_millis`(n * 100)); |

| ​  | println!(​*"Returning {}"*​, n); |

| ​  | n |

| ​  | } |

| ​  |  |

| ​  | `fn` `main`() `->` Result<(), Box<dyn `std`::`error`::Error>> { |

| ​  | `let` a = `thread`::`spawn`(|| `count_and_wait`(1)); |

| ​  | `let` b = `thread`::`spawn`(|| `count_and_wait`(2)); |

| ​  | `let` c = `thread`::`spawn`(|| `count_and_wait`(3)); |

| ​  | a.`join`().`unwrap`(); |

| ​  | b.`join`().`unwrap`(); |

| ​  | c.`join`().`unwrap`(); |

| ​  | `Ok`(()) |

| ​  | } |

程序生成三个线程，它们并发运行。因为程序在每个线程上调用 `sleep` 延迟执行，所以你几乎——除非你的计算机非常繁忙——肯定会看到以下输出：

| ​  | Starting 1 |

| ​  | Starting 2 |

| ​  | Starting 3 |

| ​  | Returning 1 |

| ​  | Returning 2 |

| ​  | Returning 3 |

线程提供了出色的并发性，但这是有代价的。线程由操作系统维护其自身的上下文。启动线程需要系统调用，如果你需要创建大量线程，这可能会很慢。不同的操作系统有不同的限制，但你可以创建的线程数量有硬性限制——而且你的操作系统通常不会设计为同时调度数千个线程。原生线程语法也可能比等效的 async `join` 或 `await` 调用更笨拙。

线程在你调用 `Thread::spawn` 时立即开始运行。然后线程——由操作系统调度——运行直到完成或收到终止信号。

##### 异步任务

异步任务是协作式调度的。操作系统不会干预以确保每个线程获得公平的执行时间分配。任务运行直到它们让出控制权。让出控制权将控制权返回给执行器——负责维护异步环境的代码。任务在以下情况下让出：

*   任务返回结果（错误消息或值）。
*   任务完成执行。
*   任务等待一个或多个任务。
*   任务显式调用 `yield_now`，暂停自身直到执行器恢复它。

如果使用得当，基于异步任务的代码可以提供出色的性能。这对于 I/O 密集型程序尤其如此——那些必须等待数据库、磁盘上的文件或其他进程完成的程序。轻量级任务向其他系统发送请求并等待结果。然后每个任务队列可以非常快速地继续处理请求，仅在请求的数据准备好时才执行任务。

| 什么是执行器？ |

| --- |

| ![images/aside-icons/info.png](img/info.png) | Rust 的异步实现提供了创建异步环境所需的一切，但它只提供了实现执行器所需的功能。执行器负责跟踪生成的任务、执行它们，并提供诸如让出等服务。`Tokio` 是最流行的执行器之一，提供了一个"开箱即用"的系统，具有大多数常见任务可用的功能。`std-async` 和 `futures` crate 也很受欢迎。如果你需要特定功能，也可以编写自己的执行器。许多执行器将任务分配到线程组中的队列，但它们不必这样做。大多数在每个线程上调度多个任务——称为 M:N 绿色线程——但异步设置可以完全单线程。其他平台也使用这种范式。`NodeJS`、`Erlang`/`Elixir` 和各种 `.NET` 系统提供类似的功能。 |

事实证明，异步任务只有在你遵守规则并避免任何阻塞调用时才能提供出色的性能。阻塞调用会暂停进程执行，并在调用完成时恢复。此外，阻塞调用不会将控制权交还给执行器——调用 `Thread::sleep` 会暂停整个线程的执行，包括执行器。这就是为什么示例程序顺序运行，即使 `join` 宏承诺并发。

对于常见的睡眠任务，`Tokio` 提供了一个安全的非阻塞调用，使任务暂停指定时间。将 `count_and_wait` 函数中的 `Thread::sleep` 替换为以下代码：

| ​  | `tokio`::`time`::`sleep`(`Duration`::`from_millis`(n*100)).await; |

运行程序，你会看到与线程版本相同的输出，这意味着你的程序并发运行了。

##### 异步阻塞任务

有时，你需要阻塞执行；例如，当你有一个长时间运行的任务，需要与某些不提供异步友好代码包装器的硬件通信，或者必须使用另一个库时。`tokio` 为这些场景提供了一个不会阻塞执行管道的函数：

| ​  | `let` blocking_task = `tokio`::`spawn_blocking`(|| { |

| ​  | `// 在这里做一些非常慢且阻塞的事情` |

| ​  | }); |

| ​  |  |

| ​  | `// 运行任务` |

| ​  | blocking_task.await.`unwrap`(); |

`spawn_blocking` 代码告诉 `tokio` 你的任务将阻塞，`tokio` 会在自己的线程中生成它，暂停当前任务直到线程返回。你的任务在后台运行，你的执行器可以继续处理其他任务。注意，阻塞任务仍然等待返回；`Tokio` 会在阻塞任务完成时唤醒父任务。

##### 长时间运行的异步任务


 
偶尔，你需要在异步任务中执行一些繁重的计算。任务可以在任何时候调用 `yield_now` 来暂停操作，让其他任务运行。当调度器返回到该任务时，它会从上次离开的地方继续执行。例如，看看这段代码：

```
async fn my_big_task() {
  for i in 0..1_000_000 {
    // Do something intensive with i
    tokio::task::yield_now();
  }
}
```

这个任务会在每次计算后将控制权交还给执行器，从而减少繁重计算造成的阻塞影响，而无需创建线程。

#### 选择线程还是异步操作

`tokio` 和其他系统为需要输入/输出的常见操作提供了异步版本。读写文件、连接数据库，甚至日志记录都有对执行器友好的格式。对于经常需要等待其他系统的程序来说，基于任务的异步代码可以非常快。Web 服务器和其他服务器通常能从基于任务的结构中显著受益，并提供非常高的吞吐量。

线程更适合 CPU 密集型任务和必须阻塞的任务。线程会带来自身的开销，但如果线程任务在 CPU 负载方面足够"繁重"，它们可以胜过基于任务的异步系统。在嵌入式领域，或编写性能关键代码时，你通常更倾向于使用线程，因为你可以控制它们的调度 stagger 属性（并将它们固定到单个 CPU）——这为执行时间提供了更多的保证。

> **Rayon：基于任务的线程**
>
> `Rayon` 是一个流行的 Rust crate，实现了基于任务的线程。`Rayon` 创建了一个线程池，线程空闲等待被分配工作。当你创建一个 `Rayon` 任务时，下一个可用线程会执行它。任务独立执行，当你进行阻塞调用时不会阻塞流水线。`Rayon` 可以为 CPU 密集型任务提供两全其美的方案——基于任务的语法、更简单的管理和更低的开销。`Rayon` 表现非常出色，但在 I/O 密集型服务器任务上，仍然经常被更传统的异步设置所超越。当然，你可以混合使用两者，但必须注意工作线程池的大小，以确保你的执行器不会被剥夺 CPU 时间。

#### 延伸阅读

Rust 异步编程

[`rust-lang.github.io/async-book/01_getting_started/01_chapter.html`](https://rust-lang.github.io/async-book/01_getting_started/01_chapter.html)

Rust Futures

[`github.com/rust-lang/futures-rs`](https://github.com/rust-lang/futures-rs)

Tokio

[`github.com/rayon-rs/rayon`](https://github.com/rayon-rs typo: should be https://github.com/tokio-rs/tokio)

Async-Std

[`github.com/async-rs/async-std`](https://github.com/async-rs/async-std)

Rayon

[`github.com/rayon-rs/rayon`](https://github.com/rayon-rs/rayon)

### 谜题 20：Hello, Bonjour

`hello_bonjour/src/main.rs`

```
fn main() {
  let hello = || println!("Hello World");
  let hello = || println!("Bonjour le monde");
  hello();
}
```

> **猜测输出**
>
> 在翻到下一页之前，试着猜猜输出是什么。

程序将显示以下输出：

```
Bonjour le monde
```

#### 讨论

在谜题 16，*Double or Nothing* 中，你看到不能用相同的名称遮蔽函数——即使参数列表不同。函数遮蔽规则不适用于闭包（有时称为 lambda 函数）。

闭包实际上没有名称。持有闭包的变量是指向包含函数的内存区域的指针。指向闭包的变量与其他变量受相同的遮蔽规则约束（谜题 13，*Reverse the Polarity of the Neutron Flow*）。函数名称修饰不适用，因为闭包没有函数名称可以修饰；相反，它们由指向其所指向的变量来标识。

你可以创建任意多个遮蔽 lambda 函数，受与变量相同的作用域规则约束。一旦你将某个标识符重新声明为指向不同的闭包，原始变量将保持不可访问，直到——或如果——新声明离开活动作用域。

以这种方式遮蔽闭包定义并不是特别有用——它说明了闭包遵循变量遮蔽规则而非函数遮蔽规则。

与其创建一个闭包并立即替换它，你可能想要选择其中一个来运行。你可以在编译时通过静态分发执行此选择，或在运行时通过动态分发。

#### 静态分发

静态分发允许你的程序在编译时做出行为决策。在 Rust 中实现静态分发的两种主要方法是条件编译和常量函数。让我们从条件编译开始。

##### 特性标志和条件编译

Rust 支持广泛的的条件编译系统。你可以在不同平台、不同编译器上改变程序的编译方式，甚至响应 shell 的环境变量。特性标志对于调整程序与不同系统的交互方式非常有用。Rust 还提供了特性标志，允许你自定义代码以满足最终用户的需求。

让我们通过向 `Cargo.toml` 文件添加一些特性标志来测试条件编译：

`hello_bonjour_static/Cargo.toml`

```
[package]
name = "hello_bonjour_static"
version = "0.1.0"
edition = "2018"

[features]
english = []
french = []

[dependencies]
```

接下来，我们修改代码，使每个 `hello` 的定义都依赖于一个特性标志：

`hello_bonjour_static/src/main.rs`

```
fn main() {
  #[cfg(feature = "english")]
  let hello = || println!("Hello World");
  #[cfg(feature = "french")]
  let hello = || println!("Bonjour le monde");
  hello();
}
```

如果你用 `cargo run` 运行程序，它会编译失败，因为没有定义 `hello` 函数。但是，你可以用 `cargo run --features english` 运行程序以英语问候，或用 `cargo run --features french` 以法语问候。

##### 常量函数

如果你在可以在常量函数（使用 `const fn`）中执行的日益增长的代码子集内工作，你也可以使用这些函数实现静态分发。以下是一个例子：

`hello_bonjour_const/src/main.rs`

```
enum Language { English, French }

const fn hello(language: Language) -> &'static str {
  match language {
    Language::English => "Hello World",
    Language::French => "Bonjour le monde",
  }
}

fn main() {
  println!("{}", hello(Language::English));
}
```


 
 在这段代码中，`hello` 是一个常量函数。它完全在编译时求值，因此 `language` 参数必须来自常量来源。

而在光谱的另一端，动态分派在程序运行时做出决策。让我们来看一看。

#### 动态分派

动态分派是计算机科学中的一个花哨说法，意思是"使用 `match` 语句在运行时决定做什么"。以下是一个例子：

```
enum Language = { English, French };

let language = Language::English;

let hello = match language {

  Language::English => || println!("Hello World"),

  Language::French => || println!("Bonjour le monde"),

};
```

动态分派比编译时决策慢，但慢不了多少。在现代计算机上，简单的 `match` 语句非常快——更复杂的 `match` 语句可能会更慢，尤其是当它们出现在大型循环内部时。注意，闭包仍然表现得像变量：你可以从 `match` 语句返回完整的闭包。这是因为它们是变量，类型为 `Fn`（用于不可变函数）或 `FnMut`（可以修改捕获的变量）。当你需要自定义执行流程时，闭包的运行时选择非常强大。

#### 何时使用动态分派与静态分派？

动态分派是一个很好的起点，但静态分派在以下情况下非常有用：

* 你需要让程序尽可能小，排除在特定目标上不会使用的功能。

* 你想选择性地支持额外的功能。例如，图形库可能需要一个 `wasm` 功能标志来启用 Web Assembly 支持。当你需要仅在针对特定环境时编译部分代码，条件编译是必要的——针对其他目标编译时，WASM 特定的函数将不存在。条件编译还可以让你在针对特定操作系统编译时改变程序的行为。

* 你想实现几种算法并测试哪种最好。静态分派让你在编译时选择一个，不会给基准测试增加额外开销。

> 对于较大的应用程序来说，使用不同的函数来提供多种语言文本并不常见。更常见的做法是在"语言文件"中定义应用程序中的所有文本，并加载程序配置文件中指定的适当语言。

#### 延伸阅读

功能特性（Features）

[`doc.rust-lang.org/cargo/reference/features.html`](https://doc.rust-lang.org/cargo/reference/features.html)

常量函数（Const Functions）

[`doc.rust-lang.org/reference/const_eval.html#const-functions`](https://doc.rust-lang.org/reference/const_eval.html#const-functions)

闭包（Closures）

[`doc.rust-lang.org/book/ch13-01-closures.html`](https://doc.rust-lang.org/book/ch13-01-closures.html)

### 谜题 21：解开戈尔迪之结

`gordian_knot/src/main.rs`

```
#[derive(Debug)]

struct Parser<'a> {

  body: String,

  subtext : &'a str,

}

fn main() {

  let mut document = Parser {

    body: "Hello".to_string(),

    subtext: ""

  };

  document.subtext = &document.body;

  let b = document;

  println!("{:?}", b);

}
```

> 在翻到下一页之前，试着猜猜输出是什么。

该程序将无法通过编译，并显示以下错误信息：

```
error[E0505]: cannot move out of `document` because it is borrowed

--> gordian_knot\src\main.rs:14:13
```

#### 讨论

这个例子编译失败并不令人惊讶；在结构体内部设置指向结构体其他部分的引用看起来就是一种代码异味。令人惊讶的是，编译器几乎检查到了代码末尾，才在倒数第二行标记出错误。

#### 结构体引用

在结构体中存储引用是完全有效的，但你必须为结构体和引用都提供生命周期注解。在这个例子中，结构体本身指定了生命周期：`struct Parser<'a>`。而且结构体的生命周期与存储的引用相关联：`subtext : &'a str`。生命周期语法如下图所示：

![images/SelfReference/lifetime.png](img/lifetime.png)

将结构体生命周期与引用生命周期连接起来，有助于 Rust 提供生命周期保证。你不能实例化 `Parser` 类型的变量，除非它所包含的引用确定会比结构体的生命周期更长。生命周期注解帮助 Rust 的生命周期 Yer 检查器帮助你。你不能无意中创建一个引用，销毁原始变量，然后错误地使用 `Parser` 变量；尝试使用过期引用将产生编译错误。

但不要被误导——结构体中的生命周期和引用并不是问题的根源。那么自引用赋值呢？那可能是问题所在吗？让我们找出答案。

#### 自引用赋值

这个例子将 `Parser` 结构体的一部分赋值给自身的另一部分：

```
a.subtext = &a.body;
```

自引用赋值看起来可能可疑，但令人惊讶的是，这段代码是有效的，因此可以编译。该赋值没有违反 Rust 的任何内存安全规则：

* 存储指向自身的引用不违反生命周期规范。指向结构体某部分的引用必须和结构体一样长。这方面没有问题。

* `body` 被不可变地借用，且仅借用一次。没有违反借用检查器的规则。

如果借用检查器和生命周期都不是问题，那为什么这个例子无法编译呢？

#### 有效但不可变的结构体

一旦 `document` 被赋予自引用，它就处于一个不寻常的状态：它保持有效，但无法被修改。因此，以下 Rust 安全约束开始生效：

* 生命周期 `a` 要求结构体的 `body` 成员保持有效。丢弃 `body` 将使 `subtext` 的生命周期保证失效。

* 借用检查器记得 `subtext` 正在不可变地借用 `body`。任何对 `body` 的修改尝试——包括更改或丢弃它——都会失败。

奇怪的是，Rust 允许你创建一个戈尔迪之结——一个看起来太难解决的复杂问题。`document` 是有效的，但使用它几乎总是不可行的。当你将 `subtext` 赋值为指向 `body` 的引用（指针）——即同一结构体内的引用时，你创建了两个安全保证：

![images/SelfReference/SetupSelfReference.png](img/SetupSelfReference.png)

看似无害的语句 `let b = a` 触发了借用检查器违规。将 `document` 赋值给 `b` 触发了一次移动。存储 `document` 的内存被移入 `b`。这算作一次修改，而借用检查器拒绝让你执行移动，因为 `document.body` 正被不可变地借用。即使在发布模式构建中，移动也会失败——尽管编译器几乎肯定会优化掉实际的内存复制/移动。借用检查器违规发生是因为你的 `Parser` 正在从自身借用：

![images/SelfReference/AssignmentFail.png](img/AssignmentFail.png)

编辑 `document` 也非常困难。如果你尝试用 `document.body = "World".to_string()` 编辑 `document.body`，借用检查器会标记该编辑并阻止你这样做。你创建了一个可变但只读的变量。


 
 要摆脱 `document` 也非常困难。`std::mem::drop(document)` 同样会因为借用检查器错误而失败。Rust 尝试对结构体进行 `Drop` 时违反了借用检查器的规则，因为该结构体已经被借用了。

那么，你如何解开这个看似不可能的结呢？

#### 解开戈尔迪悖论

解开戈尔迪之结的一种方法是将其置于自己的作用域中。以下代码可以编译：

```
fn main() {
    {
        let mut a = Parser {
            body: "Hello".to_string(),
            subtext: ""
        };
        a.subtext = &a.body;
    }
}
```

因此，你可以在函数内部安全地使用自引用结构体。Rust 知道当结构体离开当前作用域时，整个结构体会一并消失，于是将其一次性处理掉。

#### 为什么要使用自引用结构体？

如果你的结构体持有大量数据，存储指向部分已存储数据的引用会非常有用。例如，解析器可能需要存储指向其正在读取的源代码部分的引用。以下是一些在你需要这样做时的建议：

* 考虑将自引用系统提取到引用父变量的独立结构体中。这种解决方案使对象的删除变得明确：你可以随时安全地删除子对象，但 Rust 的生命周期保护仍然保证父对象必须比其子对象存活得更久。

* 将自引用对象的使用限制在可以安全删除的短生命周期作用域内。

* 如果你引用的是索引数据，可以存储你正在引用的索引，而不是直接引用/指向被引用数据的指针。

* 如果所有方法都失败了，使用引用计数（`Rc`）和弱指针来解开你的数据。

Rust 的借用检查和生命周期检查功能有时会给你的代码增加一些复杂性。这是一种权衡：一方面，很难创建危险的代码。另一方面，有时你想执行一个安全的操作，但却需要额外绕几个弯来证明你的操作对 Rust 来说是安全的。

#### 延伸阅读

使用生命周期验证引用

[`doc.rust-lang.org/book/ch10-03-lifetime-syntax.html`](https://doc.rust-lang.org/book/ch10-03-lifetime-syntax.html)

引用与借用

[`web.mit.edu/rust-lang_v1.25/arch/amd64_ubuntu1404/share/doc/rust/html/book/first-edition/references-and-borrowing.html`](http://web.mit.edu/rust-lang_v1.25/arch/amd64_ubuntu1404/share/doc/rust/html/book/first-edition/references-and-borrowing.html)

### 谜题 22：等待戈多

`waiting_for_godot/Cargo.toml`

```toml
[package]
name = "waiting_for_godot"
version = "0.1.0"
edition = "2018"

[dependencies]
tokio = { version = "1", features = ["full"] }
```

`waiting_for_godot/src/main.rs`

```rust
async fn hello() {
    println!("Hello, World!")
}

#[tokio::main]
pub async fn main() -> Result<(), Box<dyn std::error::Error>> {
    hello();
    Ok(())
}
```

#### 猜测输出

在翻到下一页之前，试着猜猜输出是什么。

该程序不会打印任何内容。

#### 讨论

YouMutableYou 在谜题 19 *Sleepless in Tokio* 中探讨了异步任务调度，在那里你了解到任务由程序的执行器执行，直到它们将控制权交还给任务队列。任务只有在返回值或错误、调用另一个异步任务、执行完毕或调用 `yield_now` 时才会让出控制权。任务也不会在你调用它们时就开始执行。当你调用用 `async` 关键字修饰的函数时，它会返回一个 `Future`。调用 `async` 修饰的函数并不会执行该函数——而是将其打包以备将来执行。

让我们来看看异步函数的生命周期：

执行 `async` 函数是一个两步过程。第一步创建了一个未来执行的承诺。将这些步骤分开让你可以灵活地决定如何实际运行你的函数。

#### 异步 Future 的选择

当你调用用 `async` 关键字修饰的函数时，函数不会自动开始执行。相反，它会返回一个实现了 `Future` trait 的变量。`Future` 是异步编程的主要构建块。当你创建一个 `Future` 时，你是在表明你的任务已经打包好并准备就绪。一旦你有了 `Future`，你可以：

* 调用 `spawn` 将任务添加到你的执行器的任务队列中，然后不再等待结果。

* `await` 任务的结果，将控制权让给其他任务，直到结果可用。

* 使用 `join` 宏同时执行多个任务，并等待它们全部完成。

* 调用 `select` 来执行多个任务，并在其中一个返回结果时继续。

让我们使用 `await` 来执行 `hello` 函数。

#### 执行 Hello

你可以通过让 `main` 函数 `await` `hello` 的结果来使程序打印 `Hello, World!`。为此，你需要将代码调整如下：

```rust
#[tokio::main]
pub async fn main() -> Result<(), Box<dyn std::error::Error>> {
    hello().await;
    Ok(())
}
```

`.await` 指示 tokio 执行器暂停当前任务的执行，并开始执行 `hello`。当 `hello` 函数执行完毕后，该函数将控制权交还给 `main` 函数——然后 `main` 函数退出。经过这样的修改，程序将会按照你预期的方式运行，显示以下输出：

```
Hello, World!
```

创建 `Future` 但不执行它（通过生成任务或使用 `await` 关键字）是 Rust 异步编程新手非常常见的错误。Rust 编译器会发出警告，提示你的函数不会执行，除非你使用 `await` 或 `spawn`。

#### 延伸阅读

Rust 中的异步编程

[`rust-lang.github.io/async-book/`](https://rust-lang.github.io/async-book/)

Rust Futures

[`doc.rust-lang.org/std/future/trait.Future.html`](https://doc.rust-lang.org/std/future/trait.Future.html)

揭秘 Rust 中的闭包、Future 和 async-await：第三部分：Async & Await

[`medium.com/@alistairisrael/demystifying-closures-futures-and-async-await-in-rust-part-3-async-await-9ed20eede7a4`](https://medium.com/@alistairisrael/demystifying-closures-futures-and-async-await-in-rust-part-3-async-await-9ed20eede7a4)

### 谜题 23：常量循环

`const_loop/src/main.rs`

```rust
const fn fib(n: u128) -> u128 {
    let mut a = 1;
    let mut b = 1;
    for _ in 2..n {
        let tmp = a + b;
        a = b;
        b = tmp;
    }
    b
}

fn main() {
    for i in 0..5 {
        println!("Fib {} = {}", i, fib(i));
    }
}
```

#### 猜测输出


 
 | ![images/aside-icons/important.png](img/important.png) | 在翻到下一页之前，试着猜一猜输出结果。 |

![images/hline.png](img/hline.png)

该程序将无法编译，并显示以下错误信息：

| ​  | `'for'` is not allowed in a `'const fn'` |

![images/hline.png](img/hline.png)

#### 讨论

将函数标记为 `const` 会使函数在编译时运行，而不是在运行时运行。当函数在编译时运行时，编译器会根据常量输入/out>输入预先计算结果，这有助于加速后续可能需要的复杂计算。

假设你的程序需要大量的斐波那契数。如果没有 `const` 函数，你的程序需要在需要时重新计算这些数字，而且可能不止一次。但是，通过使用 `const` 函数，你可以将这些数字作为常量值存储在程序中，从而显著提高程序的性能。

`const` 函数——Rust 中相对较新的特性——正在逐渐变得更加强大。然而，在本书出版时，你不能在常量函数中使用以下 Rust 特性：^([[38]](#f_0035.xhtml_FOOTNOTE-38))

* 浮点运算（你可以移动它们，但不能对它们进行操作）。
* 动态 trait 类型。
* 除 `Sized` 以外的参数泛型约束。
* 原始指针操作。
* `Union`（枚举）字段访问。
* `transmute` 和类似的内存操作。

事实证明，`for` 循环属于不可用的类别，因为它们需要 `Range`——由于泛型约束限制而被禁止。这使得示例代码无法编译。

不过，其他循环类型可以正常工作。例如，你可以使用 `while` 循环重写示例：

[const_loop_works/src/main.rs](http://media.pragprog.com/titles/hwrustbrain/code/const_loop_works/src/main.rs)

```
​const​ ​fn​ ​fib​(n: u128) ​->​ u128 {
    ​let​ ​mut​ a = 1;
    ​let​ ​mut​ b = 1;
    ​let counters = 2;
    ​while​ counter < n {
        ​let​ tmp = a + b;
        a = b;
        b = tmp;
        counter += 1;
    }
    b
}

​fn​ ​main​() {
    ​for​ i in 0..5 {
        println!(​"Fib {} = {}"​, i, ​fib​(i));
    }
}
```

Rust 正在随着时间的推移增加越来越多的 `const fn` 支持，因为编译时环境正在扩展以支持它。

| 常量保证 |
| --- |
| ![images/aside-icons/info.png](img/info.png) | C++ 包含一种将函数标记为 `constexpr` 的设施。在 C++ 中，这并不能保证函数在编译时运行——它只是建议这样做。Rust 更加严格：常量函数必须在编译时运行，而不能在常规程序执行期间运行。这确保了你确切知道执行该函数时使用了什么资源：运行时没有任何开销，代价是更长的编译时间。^([[39]](#f_0035.xhtml_FOOTNOTE-39)) C++ 的 `constexpr` 在推出时支持的功能非常有限，随后逐步增加了可用功能。Rust 正在遵循类似的轨迹。 |

#### 使用常量函数

正如你刚刚学到的，常量函数可以将部分计算负担转移到编译时，有助于加快程序的执行速度。以下是常量函数有用的一些场景：

* 程序通常依赖于有限输入集的复杂计算结果。使用 `const` 变量和函数，你可以构建所需结果的查找表，避免在运行时执行这些计算。
* 有时你的程序 Dil 赖于预先确定的数学运算，但展示计算过程有助于解释程序的作用。将该运算移到编译时可以消除执行计算的运行时性能损失——而且你仍然可以在源代码中调整数学运算。

不过请注意，常量函数对它们可以使用的数据类型有一些严重的限制。另一种替代方案是编写一个单独的程序来计算查找表，然后将结果复制粘贴到 `const` 变量中。

#### 延伸阅读

常量函数

[`doc.rust-lang.org/reference/const_eval.html#const-functions`](https://doc.rust-lang.org/reference/const_eval.html#const-functions)

| 谜题 24 | 范围之家 |

[morse_code/src/main.rs](http://media.pragprog.com/titles/hwrustbrain/code/morse_code/src/main.rs)

```
​fn​ ​main​() {
    .. .. ..;
}
```

| 猜测输出 |
| --- |
| ![images/aside-icons/important.png](img/important.png) | 在翻到下一页之前，试着猜一猜输出结果。 |

![images/hline.png](img/hline.png)

该程序将编译并运行，但不会显示任何输出。

![images/hline.png](img/hline.png)

#### 讨论

`..` 符号在 Rust 中有几种含义：

* `..` 不带数字表示包含所有可用值的范围。
* `1..3` 创建一个从 `1` 开始、到 `2` 结束的范围。
* `1..` 创建一个从 `1` 开始、无限延续的范围。
* `..10` 创建一个包含所有小于 `10` 但不包含 `10` 的数的范围。
* 在索引类型上使用，`[..]` 创建一个 `RangeFull` 值。
* 在 `match` 或 `if let` 语句中，`MyOption(field, ..)` 忽略所有其他未显式命名的参数。

该示例正在累积范围表达式。没有提供范围，但语法在技术上仍然有效。该示例可以编译，但你很可能永远用不到它。

Rust 是公开开发的，已经积累了数量惊人的可以编译但并无用处的表达式。Rust 语言仓库中收集了这些奇特性。^([[40]](#f_0035.xhtml_FOOTNOTE-40)) 该仓库甚至包含一个将此示例发挥到极致的例子：

```
​fn​ ​punch_card​() ​->​ ​impl​ ​std​::​fmt​::Debug {
    ..=..=.. .. .. .. .. .. .. .. .. .. .. ..=.. ..
    ..=.. ..=.. .. .. .. .. .. .. .. .. ..=..=..=..
    ..=.. ..=.. ..=.. ..=.. .. ..=..=.. .. ..=.. ..
    ..=..=.. .. ..=.. ..=.. ..=.. .. .. .. ..=.. ..
    ..=.. ..=.. ..=.. ..=.. .. ..=.. .. .. ..=.. ..
    ..=.. ..=.. ..=.. ..=.. .. .. ..=.. .. ..=.. ..
    ..=.. ..=.. .. ..=..=.. ..=..=.. .. .. ..=.. ..
}
```

每种语言都积累了类似的列表——那些不太有用但有趣的语法，让你惊讶于它们居然能编译。发现它们可以很有趣。

| 占位符 |
| --- |
| ![images/aside-icons/tip.png](img/tip.png) | 当我发现可以使用 `..` 作为函数体时，我非常想用它来指示占位符——即仍需编写的代码。Rust 有一个内置解决方案：`todo!` 宏。^([[41]](#f_0035.xhtml_FOOTNOTE-41)) |

#### 延伸阅读

Rust 怪异表达式

[`github.com/rust-lang/rust/blob/master/src/test/ui/weird-exprs.rs`](https://github.com/rust-lang/rust/blob/master/src/test/ui/weird-exprs.rs)

##### 脚注

[[5]](#f_0012.xhtml_FNPTR-5)

[`lib.rs/crates/rug`](https://lib.rs/crates/rug)

[[6]](#f_0013.xhtml_FNPTR-6)

[`github.com/rust-lang/rust/issues/9363`](https://github.com/rust-lang/rust/issues/9363)

[[7]](#f_0015.xhtml_FNPTR-7)

[`doc.rust-lang.org/std/primitive.u32.html#method.checked_add`](https://doc.rust-lang.org/std/primitive.u32.html#method.checked_add)

[[8]](#f_0015.xhtml_FNPTR-8)

[`doc.rust-lang.org/std/primitive.u32.html#method.overflowing_add`](https://doc.rust-lang.org/std/primitive.u32.html#method.overflowing_add)

[[9]](#f_0016.xhtml_FNPTR-9)

[`doc.rust-lang.org/std/primitive.char.html#representation`](https://doc.rust-lang.org/std/primitive.char.html#representation)

[[10]](#f_0016.xhtml_FNPTR-10)

[`doc.rust-lang.org/std/str/struct.Chars.html`](https://doc.rust-lang.org/std/str/struct.Chars.html)


 
 [[11]](#f_0017.xhtml_FNPTR-11)

[`crates.io/crates/float-cmp`](https://crates.io/crates/float-cmp)

[[12]](#f_0019.xhtml_FNPTR-12)

[`doc.rust-lang.org/std/keyword.as.html`](https://doc.rust-lang.org/std/keyword.as.html)

[[13]](#f_0021.xhtml_FNPTR-13)

[`rust-lang.github.io/rfcs/2457-non-ascii-idents.html`](https://rust-lang.github.io/rfcs/2457-non-ascii-idents.html)

[[14]](#f_0022.xhtml_FNPTR-14)

[`doc.rust-lang.org/std/thread/`](https://doc.rust-lang.org/std/thread/)

[[15]](#f_0022.xhtml_FNPTR-15)

[`doc.rust-lang.org/src/alloc/vec/mod.rs.html`](https://doc.rust-lang.org/src/alloc/vec/mod.rs.html)

[[16]](#f_0023.xhtml_FNPTR-16)

[`huonw.github.io/blog/2016/04/memory-leaks-are-memory-safe/`](http://huonw.github.io/blog/2016/04/memory-leaks-are-memory-safe/)

[[17]](#f_0023.xhtml_FNPTR-17)

[`doc.rust-lang.org/std/mem/fn.forget.html`](https://doc.rust-lang.org/std/mem/fn.forget.html)

[[18]](#f_0023.xhtml_FNPTR-18)

[`www.ralphminderhoud.com/blog/rust-ffi-wrong-way/`](https://www.ralphminderhoud.com/blog/rust-ffi-wrong-way/)

[[19]](#f_0026.xhtml_FNPTR-19)

[`en.wikipedia.org/wiki/Linked_list`](https://en.wikipedia.org/wiki/Linked_list)

[[20]](#f_0026.xhtml_FNPTR-20)

[`rust-unofficial.github.io/too-many-lists/`](https://rust-unofficial.github.io/too-many-lists/)

[[21]](#f_0026.xhtml_FNPTR-21)

[`doc.rust-lang.org/std/rc/struct.Rc.html`](https://doc.rust-lang.org/std/rc/struct.Rc.html)

[[22]](#f_0026.xhtml_FNPTR-22)

[`doc.rust-lang.org/std/cell/struct.RefCell.html`](https://doc.rust-lang.org/std/cell/struct.RefCell.html)

[[23]](#f_0026.xhtml_FNPTR-23)

[`doc.rust-lang.org/std/collections/struct.LinkedList.html`](https://doc.rust-lang.org/std/collections/struct.LinkedList.html)

[[24]](#f_0026.xhtml_FNPTR-24)

[`github.com/matklad/vec-vs-list`](https://github.com/matklad/vec-vs-list)

[[25]](#f_0027.xhtml_FNPTR-25)

[`en.wikipedia.org/wiki/Name_mangling`](https://en.wikipedia.org/wiki/Name_mangling)

[[26]](#f_0027.xhtml_FNPTR-26)

[`doc.rust-lang.org/rust-by-example/generics.html`](https://doc.rust-lang.org/rust-by-example/generics.html)

[[27]](#f_0027.xhtml_FNPTR-27)

[`locka99.gitbooks.io/a-guide-to-porting-c-to-rust/content/features_of_rust/polymorphism.html`](https://locka99.gitbooks.io/a-guide-to-porting-c-to-rust/content/features_of_rust/polymorphism.html)

[[28]](#f_0028.xhtml_FNPTR-28)

[`doc.rust-lang.org/std/iter/trait.ExactSizeIterator.html`](https://doc.rust-lang.org/std/iter/trait.ExactSizeIterator.html)

[[29]](#f_0028.xhtml_FNPTR-29)

[`doc.rust-lang.org/std/collections/struct.VecDeque.html`](https://doc.rust-lang.org/std/collections/struct.VecDeque.html)

[[30]](#f_0029.xhtml_FNPTR-30)

[`doc.rust-lang.org/reference/expressions/literal-expr.html`](https://doc.rust-lang.org/reference/expressions/literal-expr.html)

[[31]](#f_0029.xhtml_FNPTR-31)

[`doc.rust-lang.org/reference/expressions.html#temporary-lifetimes`](https://doc.rust-lang.org/reference Ancel/reference/expressions.html#temporary-lifetimes)

[[32]](#f_0029.xhtml_FNPTR-32)

[`docs.rust-embedded.org/book/peripherals/a-first-attempt.html`](https://docs.rust-embedded.org/book/peripherals/a-first-attempt.html)

[[33]](#f_0031.xhtml_FNPTR-33)

[`doc.rust-lang.org/reference/conditional-compilation.html`](https://doc.rust-lang.org/reference/conditional-compilation.html)

[[34]](#f_0031.xhtml_FNPTR-34)

[`doc.rust-lang.org/cargo/reference/features.html`](https://doc.rust-lang.org/cargo/reference/features.html)

[[35]](#f_0032.xhtml_FNPTR-35)

[`doc.rust-lang.org/std/rc/struct.Weak.html`](https://doc.rust-lang.org/std/rc/struct.Weak.html)

[[36]](#f_0033.xhtml_FNPTR-36)

[`doc.rust-lang.org/std/future/index.html`](https://doc.rust-lang.org/std/future/index.html)

[[37]](#f_0033.xhtml_FNPTR-37)

[`doc.rust-lang.org/std/future/trait.Future.html`](https://doc.rust-lang.org/std/future/trait.Future.html)

[[38]](#f_0034.xhtml_FNPTR-38)

[`doc.rust-lang.org/reference/const_eval.html#const-functions`](https://doc.rust-lang.org/reference/const_eval.html#const-functions)

[[39]](#f_0034.xhtml_FNPTR-39)

[`en.cppreference.com/w/cpp/language/constexpr`](https://en.cppreference.com/w/cpp/language/constexpr)

[[40]](#f_0035.xhtml_FNPTR-40)

[`github.com/rust-lang/rust/blob/master/src/test/ui/weird-exprs.rs`](https://github.com/rust-lang/rust/blob/master/src/test/ui/weird-exprs.rs)

[[41]](#f_0035.xhtml_FNPTR-41)

[`doc.rust-lang.org/std/macro.todo.html`](https://doc.rust-lang.org/std/macro.todo.html)

# 参考文献

[KN19]

Steve Klabnik 和 Carol Nichols. `The Rust Programming Language (Covers Rust 2018)`. No Starch Press, San Francisco, CA, 2019. Steve Klabnik 和 Carol Nichols. `The Rust Programming Language (Covers Rust 2018)`. No Starch Press, San Francisco, CA, 2019.

[Wol21]

Herbert Wolverson. `Hands-on Rust`. The Pragmatic Bookshelf, Raleigh, NC, 2021.

版权所有 © 2022, The Pragmatic Bookshelf. 感谢您！

希望您喜欢这本书，并且已经在考虑接下来想学习什么了。为了让您更容易做出决定，我们为您准备了这份礼物。

立即访问 [`pragprog.com`](https://pragprog.com)，使用优惠券代码 `BUYANOTHER2022` 购买下一本电子书可享 30% 折扣。此优惠在法律禁止或限制的地区无效。此优惠不适用于 `The Pragmatic Programmer` 电子书的任何版本。

如果您想与世界分享自己的专业知识，为什么不向我们提出写作构想呢？毕竟，我们许多优秀的作者最初都是像您一样的读者。50% 的版税、世界一流的编辑服务以及值得信赖的品牌，您没有任何损失。立即访问 [`pragprog.com/become-an-author/`](https://pragprog.com/become-an-author/) 了解更多信息并开始创作。

感谢您一直以来的支持，期待很快再次收到您的来信！

The Pragmatic Bookshelf

![images/Coupon.png](img/Coupon.png)

## 您可能感兴趣…

*点击封面了解更多信息*

### Hands-on Rust

![](http://pragmaticprogrammer.com/titles/hwrust)

Rust 是一种令人兴奋的新编程语言，结合了 C 语言的强大功能、内存安全性、无畏并发以及生产力提升工具——而学习它的最佳方式莫过于制作游戏。本书每一章都提供动手实践的实用项目，从 "Hello, World" 到构建完整的地下城探险游戏。通过本书，您将学到适用于其他引擎的游戏开发技能，包括 Unity 和 Unreal。

Herbert Wolverson

(342 页) ISBN: 9781680508161 $47.95

### Programming WebAssembly with Rust

![](http://pragmaticprogrammer.com/titles/khrust)

WebAssembly 实现了 Web 技术长期以来的承诺：快速代码、编译时类型安全、在浏览器、嵌入式设备或其他任何地方执行。Rust 在严格强制执行类型安全的语言中提供了 C 语言的强大功能。将两种语言结合起来，您可以前所未有地编写 Web 应用！学习如何与 JavaScript 集成、在浏览器以外的平台上运行代码，并迈入物联网领域。发现构建跨平台应用的简便方法，无需牺牲性能，改变您编写 Web 代码的方式。

Kevin Hoffman

(238 页) ISBN: 9781680506365 $45.95

### Pandas Brain Teasers

![](http://pragmaticprogrammer.com/titles/d-pandas)


 
 本书包含 25 个简短程序，将挑战你对 Pandas 的理解。与任何大型项目一样，Pandas 开发人员不得不做出一些设计决策，这些决策有时看似令人惊讶。本书利用这些奇特之处作为教学机会。通过了解你知识中的差距，你将在工作中变得更加出色。一些谜题来自作者将 bug 发布到生产环境的经验，还有一些来自其他人同样的经历。谜题和难题很有趣，学习如何解决它们可以教会你避免编程错误，甚至可能给你的同事和未来雇主留下深刻印象。

Miki Tebeka

(110 页) ISBN: 9781680509014 $18.95

## Go 脑筋急转弯

![](http://pragmaticprogrammer.com/titles/d-gobrain)

本书包含 25 个简短程序，将挑战你对 Go 的理解。与任何大型项目一样，Go 开发人员不得不做出一些设计决策，这些决策有时看似令人惊讶。本书利用这些奇特之处作为教学机会。通过了解你知识中的差距，你将在工作中变得更加出色。一些谜题来自作者将 bug 发布到生产环境的经验，还有一些来自其他人同样的经历。谜题和难题很有趣，学习如何解决它们可以教会你避免编程错误，甚至可能给你的同事和未来雇主留下深刻印象。

Miki Tebeka

(110 页) ISBN: 9781680508994 $18.95

## Python 脑筋急转弯

![](http://pragmaticprogrammer.com/titles/d-pybrain)

我们极客喜欢谜题并乐于解决它们。Python 编程语言虽然简单，但与其他所有语言一样，它也有奇特之处。本书通过 30 个简单的 Python 程序，利用这些奇特之处作为教学机会，挑战你对 Python 的理解。这些谜题将帮助你避免错误，发现你知识中的差距，并在工作中变得更加出色。用这些谜题来给你的同事留下深刻印象，或者只是在那些无聊的会议中打发时间。谜题很有趣！

Miki Tebeka

(116 页) ISBN: 9781680509007 $18.95

## 实用编程（第三版）

![](http://pragmaticprogrammer.com/titles/gwpy3)

经过数万名学生的课堂检验，这本畅销的编程入门书新版面向任何想要理解计算机科学的人。学习设计、算法、测试和调试。探索使用 Python 3.6 进行编程的基础知识——这种语言在数百万设备中使用。编写解决实际问题的程序，并掌握编写高质量代码所需的一切。本版已更新，以使用 Python 3.6 中的新语言特性。

Paul Gries, Jennifer Campbell, Jason Montojo

(410 页) ISBN: 9781680502688 $49.95

## 使用 Jetpack 的 Kotlin 与 Android 开发

![](http://pragmaticprogrammer.com/titles/mfjetpack)

开始使用 Kotlin 和 Jetpack 庞大的工具、库和最佳实践集，以现代方式构建原生 Android 应用。学习如何使用 Fragment 创建高效、有弹性的视图，并使用 ViewModel 在视图之间共享数据。使用 Room 快速持久化有价值的数据，并通过 Kotlin 避免 `NullPointerException` 和 Java 的冗长表达式。你甚至可以使用 Kotlin 协程优雅地处理异步 Web 服务调用。在构建两个功能齐全的应用的同时，遵循详细的逐步说明，实现所有这些以及更多功能。

Michael Fazio

(444 页) ISBN: 9781680508154 $49.95

## 使用 Tailwind 的现代 CSS

![](http://pragmaticprogrammer.com/titles/tailwind)

Tailwind CSS 是一个令人兴奋的新 CSS 框架，它允许你通过组合简单的实用类来设计你的网站，从而创建复杂的效果。使用 Tailwind，你可以设计文本样式、在页面上移动项目、设计复杂的页面布局，并使你的设计适应从手机到宽屏显示器的各种设备。通过本书，你将学习如何使用 Tailwind 的灵活性和一致性，从排版的最小细节到整个网站的设计。

Noel Rappin

(90 页) ISBN: 9781680508185 $26.95
