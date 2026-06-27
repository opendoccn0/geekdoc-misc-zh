# Rust 脑筋急转弯：锻炼你的思维（实用程序员系列）



## 关于 Pragmatic Bookshelf

Pragmatic Bookshelf 是一家敏捷出版公司。我们在此是因为我们希望改善开发者的生活。我们通过创造及时、实用的书籍来实现这一目标，这些书籍由程序员为程序员而写。

我们的 Pragmatic 课程、研讨会和其他产品可以帮助您和您的团队创建更好的软件并获得更多乐趣。有关更多信息以及最新的 Pragmatic 书籍，请访问 [`pragprog.com`](http://pragprog.com)。

我们的电子书不包含任何数字版权管理，并且始终是无 DRM 的。我们开创了 Beta 书的概念，您可以在书籍仍在撰写时购买和阅读，并向作者提供反馈，以帮助为每个人制作更好的书籍。所有购买者均可获得的免费资源包括源代码下载（如适用）、勘误和讨论论坛，所有这些都可在书籍主页 pragprog.com 上找到。我们在此是为了让您的生活更轻松。

### 新书公告

想了解我们的最新书籍和公告，以及偶尔的特别优惠吗？只需在 [pragprog.com](https://pragprog.com) 上创建一个帐户（只需一个电子邮件地址和密码），然后选择复选框以接收新闻通讯。您也可以在 Twitter 上关注我们，账号为 @pragprog。

### 关于电子书格式

如果您直接从 [pragprog.com](https://pragprog.com) 购买，您将获得所有可用格式的电子书，价格统一。您可以通过 Dropbox 在所有设备（包括 iPhone/iPad、Android、笔记本电脑等）之间同步您的电子书。您可以在版本有效期内获得免费更新。当然，您也可以随时返回并重新下载您的书籍。从 Amazon Kindle 商店购买的电子书受 Amazon 政策的约束。Amazon 文件格式的限制可能导致电子书在不同设备上显示不同。有关更多信息，请参阅我们的常见问题解答 [pragprog.com/#about-ebooks](https://pragprog.com/support/#about-ebooks)。要了解有关本书的更多信息并访问免费资源，请访问本书主页 [`pragprog.com/book/hwrustbrain`](https://pragprog.com/book/hwrustbrain)。

感谢您持续的支持，

Andy Hunt

The Pragmatic Programmers

本书的制作团队包括：Dave Rankin（CEO）Janet Furlow（COO）Tammy Coron（执行编辑）Tammy Coron（开发编辑）L. Sakhi MacMillan（文字编辑）Potomac Indexing, LLC（索引）Gilson Graphics（排版）Andy Hunt 和 Dave Thomas（创始人）

如需客户支持，请联系 support@pragprog.com。

如需国际版权事宜，请联系 rights@pragprog.com。

献给 Henry，我忠诚的犬类编程伙伴十三年——遗憾的是，他未能亲眼看到本书的出版。


# 对 *Rust 脑筋急转弯* 的早期赞誉

这是一本精彩的脑筋急转弯合集，它不仅会向你介绍 Rust 最奇特的怪癖概念，还能教你一些关于编程的有趣知识。无论你是否打算将 Rust 作为主要语言（嗯，你绝对应该），这本书都能为每个人提供很棒的内容。

| → | Vladyslav Batyrenko |

|  | 软件工程师 |

Herbert 的最新著作探讨了 Rust 的一些怪异之处，这些怪异之处作为初学者肯定会困扰你几次。每个谜题都简短明了，解释很棒，充满了知识和智慧。强烈推荐拿起这本书，度过一个充满令人挠头的 Rust 编程谜题的下午，我保证你会爱不释手。

| → | Olivia Ifrim |

# 致谢

如果没有我的妻子 Mel Wolverson 的耐心、支持和爱，这本书是不可能完成的。

Margaret Eldridge 值得特别感谢，是她建议我写这本书。当她向我提出这个书名时，我正在创作《Hands-on Rust》。在短暂的震惊之后——出版商竟然会找到我——我接受了。同样要感谢 PragProg 的所有员工——特别是 Dave Rankin 和 Miki Tebeka——允许我为这个书名稍微调整一下“脑筋急转弯”类型。

感谢编辑 Tammy Coron——在这个项目上的帮助和热情。Tammy 是一位出色的编辑，除了让我保持专注并引导我完成出版流程外，她还在 Rust Playground 中测试了困难的代码，超出了职责范围。没有她的帮助，我无法完成这本书。

我的父母——Robert Wolverson 和 Dawn McLaren——值得深深感谢。他们在我很小的时候就激发了我对计算机的热爱，鼓励我尝试和学习。他们都是退休教师，向我灌输了对学习和教学的终身热爱。

我在 iZones 的同事 Kent Froeschle 和 Stephen Turner 获得特别的“感谢”，感谢他们持续的鼓励、工作时间的灵活性，以及耐心应对全球大流行和我的写作计划。

如果没有技术审阅者的耐心和彻底的帮助，这本书就不会是现在的样子：Jurgis Balciunas、Forest Anderson、Vladyslav Batyrenko、Bas Zalmstra、Remco Kuijper、Andy Lester，以及无数提交勘误和问题的 Beta 读者。同样要感谢 Steve Cotteril，在整个创作过程中充当了倾听者。


# 前言

Rust 是一门非常一致的语言。Rust 核心团队努力确保 Rust 按照你的要求执行，而不会在你背后执行额外任务让你感到惊讶。Rust 的工具集——特别是 Clippy 和 Rust 的安全保证——会检查你的程序中的常见错误，并经常建议改进。Rust 程序员通常会注意到，用 Rust 编写程序需要稍长一点的时间，但当他们运行它时，它会按预期工作。

Rust 语言有一些怪癖。有时它们潜入系统之间的缝隙，有时它们是有意识的设计选择，以避免做更糟糕的事情。在本书中，你将回顾一系列独立的 Rust 程序，这些程序探索了这些怪癖。每个程序，被称为脑筋急转弯，教授了 Rust 的一个旨在让你惊讶的方面。当你阅读每个脑筋急转弯时，试着正确猜测程序的输出。可能的答案是：

*   程序无法编译。

*   程序产生一些意外的输出（例如，“算术仍然有效！”）。

*   程序发生 panic 并以错误消息终止。



每个脑筋急转弯之后，你都会得到一个解释，说明为什么程序会产生这样的结果，以及类似的问题可能如何影响你自己编写的程序。为了充分利用本书，建议在翻页阅读答案和讨论之前，先尝试自己运行代码。采取这些步骤有助于巩固你所学的知识。通过理解这些怪异之处，你可以成为一名更好的 Rust 程序员——并希望在自己的项目中避免这些陷阱。

## 关于作者

Herbert Wolverson 是 *Hands-on Rust*^([[1]](#f_0010.xhtml_FOOTNOTE-1)) 和 *Rust Roguelike Tutorial*^([[2]](#f_0010.xhtml_FOOTNOTE-2)) 的作者。他开发并维护着 `bracket-lib` 开源库（现已成为 Amethyst 基金会的一部分），并且多年来参与了许多开源项目。^([[3]](#f_0010.xhtml_FOOTNOTE-3)) Herbert 是 Bracket Productions 的唯一所有者。

## 关于代码

示例项目和代码尽可能简短，并专注于展示每个脑筋急转弯的最小示例。这些示例包含在一个 Rust 工作区中。要执行每个示例，请在终端中切换到示例目录并输入 `cargo run`。

一些脑筋急转弯需要额外的库支持。在这些情况下，`Cargo.toml` 文件会显示在示例源代码旁边。

## 关于你

本书假设你已经安装了 Rust 并且熟悉如何创建和运行 Rust 应用程序。因此，这些脑筋急转弯针对的是初级到中级开发者。（如果你是 Rust 核心团队成员，你可能比我更了解这些怪异之处。）

本书并不试图教你 Rust 的入门知识；如果你从未使用过 Rust，请从 *The Rust Programming Language* [KN19] 或 *Hands-on Rust* [Wol21] 开始。^([[4]](#f_0010.xhtml_FOOTNOTE-4))

## 保持开放的心态

本书揭示了 Rust 的一些怪异之处——有时也包括编程中的一般性问题。尽管 Rust 有其奇特之处，但它是一门出色的语言，这些怪异之处并非意在批评语言本身。相反，在许多情况下，你会发现事情之所以这样做是有原因的，这会让它们看起来不那么怪异，而更像是深思熟虑的设计。

在阅读本书时，请保持开放的心态，像犯罪现场调查员一样对待每个脑筋急转弯。所有的线索都已呈现，一旦你理解了每个脑筋急转弯背后的讨论，你将更好地理解事情为何如此运作，以及如何避免这些特定的陷阱。你甚至可能学到一些新的技巧。

如果你想了解更多，请随时通过 Twitter 上的 `@herberticus` 或 Reddit 上的 `u/thebracket` 联系 Herbert。

#### 脚注

[[1]](#f_0007.xhtml_FNPTR-1)
[`pragprog.com/titles/hwrust/hands-on-rust/`](https://pragprog.com/titles/hwrust/hands-on-rust/)

[[2]](#f_0007.xhtml_FNPTR-2)
[`bfnightly.bracketproductions.com/rustbook/`](http://bfnightly.bracketproductions.com/rustbook/)

[[3]](#f_0007.xhtml_FNPTR-3)
[`github.com/amethyst/bracket-lib`](https://github.com/amethyst/bracket-lib)

[[4]](#f_0009.xhtml_FNPTR-4)
[`doc.rust-lang.org/book/`](https://doc.rust-lang.org/book/)


# 第一部分

## Rust 脑筋急转弯

### 谜题 1：三又一点

[`three_and_a_bit/src/main.rs`](http://media.pragprog.com/titles/hwrustbrain/code/three_and_a_bit/src/main.rs)

```rust
fn main() {
    const THREE_AND_A_BIT : f32 = 3.4028236;
    println!("{}", THREE_AND_A_BIT);
}
```

**猜测输出**

![images/aside-icons/important.png](img/important.png) 在翻到下一页之前，试着猜猜输出是什么。

![images/hline.png](img/hline.png)

程序将显示以下输出：

```
3.4028237
```

![images/hline.png](img/hline.png)

### 讨论

你可能期望程序打印 `3.4028236`。令人惊讶的是，结果相差了 `0.0000001`——你设置的值是 `3.4028236`，但结果却是 `3.4028237`。这种差异与 Rust 如何表示 32 位浮点数（`f32` 类型）有关。Rust——像许多其他语言一样——使用 IEEE-754 标准来表示浮点数，该标准定义了浮点数的内存布局如下：

![images/FloatInaccurate/FloatBits.png](img/FloatBits.png)

该标准还提供了一个公式，用于从内存中的浮点变量中提取数据：

![images/FloatInaccurate/FloatFormula.png](img/FloatFormula.png)

Rust 计算出表示 `3.4028236` 最有效的方式是使用指数 `2` 和尾数 `1.7014118432998657`。这是一个非常接近的近似值：`1.7014118` 乘以 `2` 得到 `3.4028236`——这是正确答案。

事实证明，`7014118` 无法在 32 位二进制中完美表示。请注意，数字的开头（`1.`）被 IEEE-754 标准假定存在，但实际上并未存储。最接近的表示是 `7014118432998657`，这引入了以下误差：

![images/FloatInaccurate/FloatCalc.png](img/FloatCalc.png)

`6` 之后的数字导致结果向上舍入。

> **我们需要更大的浮点数**
>
> ![images/aside-icons/tip.png](img/tip.png) 有时你可以通过使用更大的浮点类型来解决浮点精度错误。你可以用 `f64` 表示 `3.4028237`。如果 64 位不够，`f128` crate 可以提供 128 位浮点数（但会带来性能损失）。这不是万能药——有些数字顽固地无法表示为浮点数。一些常数如 π 根本无法用数字表示；你总是使用近似值。其他数字可以表示，但无法干净地表示为 IEEE-754 浮点数。如果你确实需要完美的表示，Cargo 包含数学库（如 `rug`），可以提供任意精度。^([[5]](#f_0035.xhtml_FOOTNOTE-5)) 这些库通常会带来显著的性能损失，因此在使用它们之前，请考虑你需要多少精度。

### 你需要多少精度？

并非每个程序都需要相同级别的浮点精度。例如，在视频游戏中，图形放置中的微小不精确通常不会被注意到。如果你处理的是真实资金，浮点错误可能是灾难性的（通常使用整数类型，包括以最后两位数字表示分，或使用定点库进行财务计算）。

通过巧妙的设计，你可以完全避免精度问题。假设你正在设计一款基于太空的建造游戏，并且你想模拟地球和冥王星上的建筑。在这种情况下，将两个行星包含在同一个坐标系统中可能是个坏主意。相反，你可以使用“行星本地”系统，该系统：

*   允许你使用精度低得多的坐标。
*   使考虑天体持续移动的恼人习惯变得更容易。
*   不会将坐标空间浪费在大部分空旷的太空区域上。

与计算机科学中的所有事情一样，性能和准确性之间存在权衡。因此，花点时间思考一下你试图用程序解决的问题，并根据你的需求以及程序需要运行的速度来选择数值精度。浮点数由你的 CPU 直接支持——并且非常快。即使使用浮点数，`f32` 也可能比 `f64` 更快，因为 32 位版本使用更少的内存——你可以将更多的浮点数放入缓存中。定点和任意精度库可以很快，但比使用内置浮点支持要慢。由你来决定程序的准确性/性能权衡要求。

### 延伸阅读

IEEE-754 浮点标准：




[`en.wikipedia.org/wiki/IEEE_754`](https://en.wikipedia.org/wiki/IEEE_754)

RUG—任意精度数字 crate：

[`lib.rs/crates/rug`](https://lib.rs/crates/rug)

f128 crate：

[`lib.rs/crates/f128`](https://lib.rs/crates/f128)

fixed crate：

[`docs.rs/fixed/1.10.0/fixed/`](https://docs.rs/fixed/1.10.0/fixed/)

## 谜题 2：非标准输入

[standard_input/src/main.rs](http://media.pragprog.com/titles/hwrustbrain/code/standard_input/src/main.rs)

```rust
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

### 猜测输出

![images/aside-icons/important.png](img/important.png) 在翻到下一页之前，试着猜猜输出是什么。

![images/hline.png](img/hline.png)

程序的交互过程将大致如下所示：

```
<= What is 3+2? Type your answer and press enter.
=> 5
<= Incorrect!
```

![images/hline.png](img/hline.png)

### 讨论

通常情况下，`3 + 2` 应该等于 `5`，但在 Rust 处理字符串的方式下却并非如此。要找出原因，请在程序末尾添加以下行：

```rust
println!("{:#?}", input);
```

通过这行新代码，你就能看到 Rust 从 `stdin` 返回的完整字符串：

```
<= What is 3+2? Type your answer and press enter.
=> 5
<= Incorrect!
"5\r\n"
```

请注意，在基于 UNIX 的系统上，你会看到 `5\n`。

Rust 的标准输入系统包含了表示回车键的控制序列。`\r` 表示回车，而 `\n` 表示换行。你可以使用 `trim` 函数来清理非打印字符。

通过以下程序，你可以正确识别出这个算术问题的答案：

```rust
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

### 不要信任输入

一个经验法则是永远不要信任输入；然而，当必须处理输入时，你可以采取一些措施来最小化问题：

*   处理字符串时，使用 `trim` 来移除空白字符。

*   比较字符串时，使用 `to_lowercase` 或 `to_uppercase` 来确保你在比较相同大小写的字符串。这些函数会处理 Unicode 大小写折叠。^([[6]](#f_0035.xhtml_FOOTNOTE-6))

*   解析复杂字符串时，使用正则表达式来提取字符串的部分内容。

### SQL 注入

![images/aside-icons/warning.png](img/warning.png) 对于传递给 SQL 数据库或其他接受文本命令的系统输入，要格外小心。恶意用户可能会将其姓名输入为：`10; DROP TABLE members; /*`。如果你的程序只是简单地拼接字符串，最终可能会在你的数据库上执行以下 SQL：

```sql
SELECT * FROM members WHERE id=10; DROP TABLE members; */
```

那将是不幸的——因为用户刚刚删除了你的 members 数据库表。为帮助避免此问题，你可以利用参数化查询，你的数据库系统应该支持此功能。

### 延伸阅读

*   String：[`doc.rust-lang.org/std/string/struct.String.html`](https://doc.rust-lang.org/std/string/struct.String.html)
*   `trim` 函数：[`doc.rust-lang.org/std/string/struct.String.html#method.trim`](https://doc.rust-lang.org/std/string/struct.String.html#method.trim)
*   Regex Crate：[`crates.io/crates/regex/`](https://crates.io/crates/regex/)
*   SQL 注入备忘单：[`www.netsparker.com/blog/web-security/sql-injection-cheat-sheet/`](https://www.netsparker.com/blog/web-security/sql-injection-cheat-sheet/)

## 谜题 3：类型转换

[type_conversion/src/main.rs](http://media.pragprog.com/titles/hwrustbrain/code/type_conversion/src/main.rs)

```rust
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

### 猜测输出

![images/aside-icons/important.png](img/important.png) 在翻到下一页之前，试着猜猜输出是什么。

![images/hline.png](img/hline.png)

程序将显示以下输出：

```
x does not equal y.
```

![images/hline.png](img/hline.png)

### 讨论

Rust 的 `as` 关键字是有损的。当你使用它在类型之间转换时，你可能会在没有警告的情况下丢失精度。

在这个例子中，`y` 被赋值为 `4_294_967_296`，但由于该数字大于 32 位无符号整数的最大值，结果被截断了。令人惊讶的是，Rust 编译器、Clippy 或运行时都没有生成任何关于数据丢失的警告或错误。

如果你确实计划使用 `as` 关键字在类型之间转换——因为大多数时候 Rust 都能很好地执行转换——请记住以下几点：

*   将较小的类型转换为较大的类型（例如，`u32` 到 `u64`）不会丢失精度，所以你是安全的。

*   当处理保证能同时放入两种类型的数字时，你不会丢失任何数据。但是，要小心用户提交的数据或计算结果——如果你不控制数据，你就无法确定数据是否在有效范围内。

*   小心浮点数到整数的转换，因为 Rust 总是向下取整。考虑到这一点，最好用 `my_float.floor` 表示向下取整，`my_float.ceil` 表示向上取整，或 `my_float.round` 表示执行正常的数值舍入来明确期望的行为。如果你想要舍入，请在使用 `as` 之前执行舍入操作。

幸运的是，Rust 提供了一些帮助和其他方法来处理类型转换。

#### 字面量和非字面量值

如果你处理的是字面量值（例如，直接在源代码中定义的值），Rust 编译器擅长检测不适合某种类型的值。例如，看看以下代码：

```rust
let x: u32 = 18_446_744_073_709_551_615;
```

这段代码无法编译，错误信息为：“字面量 `18_446_744_073_709_551_615` 不适合类型 `u32`，其范围是 `0..=4294967295`。”

Rust 还能保护你免受字面量值的算术错误。例如，`let x = 4_294_967_295 * 2;` 将无法编译。

当处理非字面量变量（例如，用户输入或计算值）时，Rust 编译器无法提前看到这些值。当你使用 `as` 时，你是在告诉 Rust 你知道自己在做什么。

另一个选择是不使用 `as`，这样 Rust 就更容易保护你免受意外行为的影响。

#### 保护自己免受精度损失

Rust 提供了一个名为 `Into` 的 trait 来提供编译时安全的类型转换。例如，你可以使用以下代码从 `u32` 转换到 `u64`：

```rust
let y = u32::max_value();
let z: u64 = y.into();
```




Rust 的 `Into` trait 通过不实现那些可能无法完成的转换来解决转换不可能实现的问题。

示例的反向操作——将 `u64` 转换为 `u32`——用 `Into` 是无法实现的。如果你尝试 `let z : u32 = (12_u64).into()`，`into` 函数调用将无法通过编译。

对于可能成功的转换，Rust 提供了另一个 trait：`TryInto`。以下代码使用 `try_into` 尝试在 `u64` 和 `u32` 之间进行转换：

```rust
use std::convert::TryInto;

let z: u32 = (5000_u64).try_into().expect("Conversion error");
```

`try_into` 函数返回一个 `Result` 类型。你可以像处理其他 `Result` 类型一样访问其内容。例如，你可以：

*   `unwrap` 内容，如果转换失败则程序崩溃。
*   使用 `unwrap_or` 替换为一个默认值。
*   使用 `match` 匹配 `Result` 以显式处理错误。
*   使用 `expect`。

示例代码使用了 `expect`。如果你将 `5000` 替换为一个无法放入 32 位无符号整数的数字，程序在尝试转换时会因 panic 而崩溃。

> **过度的类型转换**
>
> 大量的类型转换可能是一种“代码异味”——表明你的推理存在问题。如果所有使用 `x` 的函数都期望该值为 `u32`，考虑一开始就将其定义为 `u32`。如果后续函数需要该值为 `usize`，通过一次性转换而不是在每次函数调用时转换，可以使你的代码清晰得多。

#### 使用 Clippy 发现类型转换错误

Rust 包含一个名为 `Clippy` 的工具，可帮助你发现代码中的问题。你在终端输入 `cargo clippy` 来调用 `Clippy`，它会列出发现的问题。`Clippy` 的默认设置不会发现此示例中的任何问题，但更严格的 pedantic 模式可以注意到潜在问题。要启用 pedantic 模式，在 `main.rs` 文件开头添加一行，如下所示：

```rust
#[warn(clippy::pedantic)]
```

现在，当你运行 `cargo clippy` 时，`Clippy` 会报告以下警告：

```
warning: casting `u64` to `u32` may truncate the value
warning: casting `u32` to `u64` may become silently lossy if you later
change the type
```

Pedantic 模式的 `Clippy` 会积极报告它注意到的每一个潜在错误——即使它们并未引起问题。许多开发者觉得这种级别的报告很烦人。此外，pedantic 检查可能会拖慢大型项目的进度。一个很好的折中方案是定期以 pedantic 模式运行 `Clippy`，然后在消化结果后注释掉该更改。

### 延伸阅读

*   “as”: [`doc.rust-lang.org/std/keyword.as.html`](https://doc.rust-lang.org/std/keyword.as.html)
*   “as” considered harmful?: [`users.rust-lang.org/t/as-considered-harmful/35338`](https://users.rust-lang.org/t/as-considered-harmful/35338)
*   `Into`: [`doc.rust-lang.org/std/convert/trait.Into.html`](https://doc.rust-lang.org/std/convert/trait.Into.html)
*   `TryInto`: [`doc.rust-lang.org/std/convert/trait.TryInto.html`](https://doc.rust-lang.org/std/convert/trait.TryInto.html)
*   `f32` rounding: [`doc.rust-lang.org/std/primitive.f32.html#method.round`](https://doc.rust-lang.org/std/primitive.f32.html#method.round)

## 谜题 4：字节大小的块

[byte_sized/src/main.rs](http://media.pragprog.com/titles/hwrustbrain/code/byte_sized/src/main.rs)

```rust
fn main() {
    let mut counter : i8 = 0;
    loop {
        println!("{}", counter);
        counter += 1;
    }
}
```

> **猜测输出**
>
> 在翻到下一页之前，试着猜猜输出是什么。

---

答案取决于你如何运行程序。

*   如果你使用 `cargo run` 在调试模式下运行程序，程序将显示从 0 到 127 的一系列数字，然后因以下错误消息而崩溃：`thread 'main' panicked at 'attempt to add with overflow', overflow\src\main.rs:6:9`。
*   如果你使用 `cargo run --release` 在发布模式下运行程序，程序将显示从 0 到 127，然后从 -128 到 -1 的一系列数字。它会重复直到你用 Ctrl+C 停止它。如果你有 C/C++ 背景，这种行为很可能正是你所预期的。

---

### 讨论

现代计算机通常使用二进制补码存储有符号整数。数字的第一位（二进制）表示该数字是正数（0）还是负数（1）。如果第一位被设置，该数字等于可用位数所能表示的最小数字（对于 `i8` 是 -128）减去其他位的值。

二进制算术的工作方式类似于十进制（基数为 10）的列式算术；然而，它不是进位大于 10 的数字，而是进位大于 1 的数字。符号位的位置导致二进制补码算术产生一些有趣的结果。

看以下两个有符号 8 位整数的例子：

*   1 + 1 = 2，正如你所预期的。
*   127 + 1 = -128，因为最后一位进位，设置了符号位。

> **在调试模式下测试**
>
> Rust 在启用调试模式时包含大量在发布构建中不存在的测试。Rust 编译器会尽力帮助你避免灾难，但你必须让它这样做。如果调试模式太慢，但你仍然想要溢出检查带来的额外安全性，你可以启用带优化的调试模式。为此，在 `Cargo.toml` 中添加以下代码：
>
> ```toml
> [profile.dev]
> opt-level = 1 # 1 用于最小优化和良好的调试。
> ```
>
> 启用调试优化将加速你的调试模式代码，但编译时间会更长，并且如果 Rust 重新排列了你的代码，调试器可能会跳来跳去——天下没有免费的午餐。

### 当你需要溢出时

有时，你希望发生数值溢出。许多加密和随机数生成算法假设会发生整数回绕。Rust 允许你通过 `std::num::Wrapping` 工具选择这种行为。该程序的安全版本如下所示：

[byte_sized_wrap/src/main.rs](http://media.pragprog.com/titles/hwrustbrain/code/byte_sized_wrap/src/main.rs)

```rust
use std::num::Wrapping;

fn main() {
    let mut counter = Wrapping(0i8);
    loop {
        println!("{}", counter);
        counter += Wrapping(1i8);
    }
}
```

### 在不崩溃的情况下检测溢出

如果你的程序不需要回绕行为，但你担心可能会遇到变量容量溢出的情况，Rust 会支持你。Rust 的数值类型实现了一系列检查函数：`checked_add`、`checked_div`、`checked_mul`、`checked_sub` 等。[[7]](#f_0035.xhtml_FOOTNOTE-7)

检查函数返回一个 `Option`，如果操作成功则包含 `Some(x)`，如果发生溢出则包含 `None`，如本例所示：

```rust
if let Some(n) = x.checked_add(b) {
    // 成功了，n 包含结果。
} else {
    // 发生溢出 - 处理错误。
}
```

最后，你可以使用 `overflowing_` 函数将 `Wrapping` 行为与检测结合起来。这些函数返回一个元组，其中包含结果（包括溢出）和一个 `bool`，指示是否发生了回绕。[[8]](#f_0035.xhtml_FOOTNOTE-8)

### 延伸阅读

*   `std::num::Wrapping`: [`doc.rust-lang.org/std/num/struct.Wrapping.html`](https://doc.rust-lang.org/std/num/struct.Wrapping.html)
*   二进制补码




[Cargo 配置文件](https://doc.rust-lang.org/cargo/reference/profiles.html)

[Rust 数据类型](https://doc.rust-lang.org/book/ch03-02-data-types.html)

## 谜题 5：字符串有多长？

[`string_length/src/main.rs`](http://media.pragprog.com/titles/hwrustbrain/code/string_length/src/main.rs)

```rust
const HELLO_WORLD : &'static str = "Halló heimur";

fn main() {
    println!("{} is {} characters long.",
        HELLO_WORLD,
        HELLO_WORLD.len()
    );
}
```

> **猜测输出**
> 在翻到下一页之前，试着猜猜输出是什么。

程序将显示以下输出：

```
Halló heimur is 13 characters long.
```

### 讨论

你的眼睛没有欺骗你——“Halló heimur”包含 12 个字符（包括空格）。让我们退一步，看看 Rust 的 `String` 类型是如何工作的。`String` 的内部结构定义非常简单：

```rust
pub struct String {
    vec: Vec<u8>,
}
```

字符串只是一个字节向量（`u8`），以名为 UTF-8 的编码表示 Unicode 字符。Rust 会自动将你的字符串转换为 UTF-8。这种编码看起来像这样：

![images/HowLongIsAString/utf8encoding.png](img/utf8encoding.png)

你原来的字符串 “Halló heimur” 由 11 个 ASCII 字符（包括空格）和一个拉丁-1 补充字符组成：即 `ó`。ASCII 字符需要 1 个字节来编码，拉丁补充字符需要 2 个字节。

Rust 的字符串编码足够智能，不会为每个 Unicode 字符存储额外的零。如果它这样做了，`String` 就会是一个 `char` 类型的向量。Rust 的 `char` 恰好是 4 字节长——这是单个 Unicode 字符的最大大小。`char` 变量不代表单个 ASCII 字符；相反，它们代表一个 Unicode 标量值。标量值可以代表单个字形或对另一个字形的修改。

#### 字符串长度

`String.len` 计算字符串底层向量中的字节数。如果 `String` 将每个字符都存储为一个 `char`，你会期望 `Halló heimur` 占用 48 字节的内存。Rust 的 `String` 并不存储字符；它存储的是一个字节数组，只包含输出存储文本所需的字节。

并非所有 UTF-8 字符都需要全部 4 个字节来渲染。例如，一个空格只需要 1 个字节（`0x20`），而大多数拉丁扩展字符使用 2 个字节。第一个字节（`0xC3`）表示该字符使用拉丁扩展字符区域，第二个字节（`ó` 的 `0xB3`）标识该字符。

字符串 `Halló heimur` 包含 11 个 ASCII 字符——每个占用 1 字节内存——共占用 11 字节。加上 `ó` 的 2 字节，你的字符串总共占用 13 字节内存。

#### 计算字符数

你可以使用以下代码正确计算 `Halló heimur` 中的字符数：

```rust
println!("{} is {} characters long.",
    HELLO_WORLD,
    HELLO_WORLD
        .chars() // Convert to an iterator over a char sequence
        .count() // Count the characters in the sequence
);
```

当你调用 `my_str.chars` 时，你请求的是一个迭代器，它返回字符串中每个表示为 `char` 的元素。Rust 正确推断出总共有 12 个字形——或 Unicode 标量值——构成了这个字符串。迭代器将它们中的每一个作为 4 字节的 `char` 传递给你的消费者。即使一个字形只需要 1 或 2 字节的内存，Rust 也会为 `char` 类型分配全部 4 字节。遍历迭代器使用的额外内存非常少。如果你在迭代器上调用 `collect`——以创建一个 `char` 数据的向量——该向量将消耗 40 字节的内存。

使用 `my_str.chars` 来访问 `String` 中的单个字符。它是一个迭代器，所以你可以使用 `nth`、`for_each` 和其他迭代器函数来查找你需要的内容。例如，你可以通过 `my_str.chars().nth(4)` 访问字符串中的第四个字符。

### UTF-8 大小的影响

Unicode 字符串大小有时可能会令人困惑，这可能导致你的代码产生意想不到的结果。你需要意识到字符和字节之间的区别：

*   当你验证字符串长度时，要清楚什么算数，什么不算。例如，如果你只接受 10 个字符或更少的用户名，你需要决定你指的是字形还是字节。

*   当在数据库中存储字符串时，你需要记住为非英语字符集字符串分配足够的空间。

*   当向远程 API 发送或从远程 API 接收信息时，你需要就传输中编码字符串的长度标准达成一致。

*   如果你正在为内存受限的系统编写程序，逐字符解析 Unicode 字符串可能会消耗比你预期多得多的内存。字符串 `love: ❤` 长度为 7 个字符，在 `String` 中需要 12 字节的存储空间——而作为单个字符处理时需要 32 字节的内存。这看起来可能是一小部分内存，但如果读者将整部《战争与和平》输入到你程序的输入框中，逐字符解析可能需要比你预期更多的资源。

*   当访问字符串中的单个字符时，使用 `chars` 比直接访问字节数组安全得多。字符知道 Unicode 边界——而字节不知道。打印 “Können” 的前 6 个字节只会打印出 “Könne”。打印前 6 个字符则会输出整个单词。

### 延伸阅读

*   [Char](https://doc.rust-lang.org/std/primitive.char.html)
*   [String length](https://doc.rust-lang.org/std/string/struct.String.html#method.len)
*   [Unicode Symbol Reference](https://www.compart.com/en/unicode/)
*   [Wikipedia UTF-8](https://en.wikipedia.org/wiki/UTF-8)
*   [String Source Code](https://doc.rust-lang.org/src/alloc/string.rs.html)

## 谜题 6：请重启宇宙

[`reboot_universe/src/main.rs`](http://media.pragprog.com/titles/hwrustbrain/code/reboot_universe/src/main.rs)

```rust
fn main() {
    if 0.1 + 0.2 == 0.3 {
        println!("Arithmetic still works.");
    } else {
        println!("Please reboot the universe.");
    }
}
```

> **猜测输出**
> 在翻到下一页之前，试着猜猜输出是什么。

程序将显示以下输出：

```
Please reboot the universe.
```

### 讨论

你会期望 `0.1 + 0.2` 等于 `0.3`——它确实等于，但在浮点数运算中并非如此。答案非常接近，但浮点近似值阻止了比较成功，就好像算术不再有效一样。这个场景与之前的谜题 1，三和一点有关。

正如你现在可能已经猜到的，浮点数比较充满了错误——这些错误乍一看可能并不那么明显。




考虑一个长时间运行的程序，它通过检查某个计算的浮点乘积来判断是否完成；或者你可能有一系列单元测试，仔细地将你的数学函数与已知正确的答案进行比对。在这两种情况下，计算出的值可能并不“足够接近”正确值，以至于无法按预期工作。换句话说，程序可能永远不会终止，测试也可能失败——即使它们本不该失败。

因为微小误差的累积可能导致更大的问题，许多计算机科学老师告诉学生“永远不要比较浮点数”。

### 使用 Clippy 帮助捕获错误

值得庆幸的是，你可以使用 Clippy（Rust 的代码检查工具）在问题出现之前发现它们。

要查看 Clippy 如何处理这个难题，请在 `code/float_compare` 示例目录中输入 `cargo clippy` 来调用 Clippy。

Clippy 将产生以下警告：

![images/FloatCompare/Clippy.png](img/Clippy.png)

作为额外好处，Clippy 提供了一种安全的替代比较方法。如果你在比较中包含浮点精度限制，你就可以安全地比较浮点数，并确保它们“足够接近”你想要的答案。

Clippy 还建议使用 `EPSILON` 作为误差范围。`EPSILON` 内置于 Rust 的每种浮点类型中。你可以使用以下代码恢复对 Rust 算术能力的信心：

```rust
if (0.1f32 + 0.2f32 - 0.3f32).abs() < std::f32::EPSILON {
    println!("Arithmetic works");
}
```

使用 `EPSILON` 进行比较可能很笨拙。`float_cmp` crate 提供了一个方便的接口，用于通过 `approx_eq!` 宏计算近似相等性。^([[11]](#f_0035.xhtml_FOOTNOTE-11))

> **警惕外部库**
>
> ![images/aside-icons/warning.png](img/warning.png) 当你与外部库的浮点结果交互时要格外小心。如果它们是使用 C fastmath 扩展编译的，它们可能比你预期的更不准确。Fastmath 为了速度在计算上做了一些变通，提供的答案非常接近你需要的，但并不完全准确。在某些情况下，fastmath 可能会选择应用优化，也可能不会——如果精度很重要，尽量寻找不使用此优化的外部库版本。
>
> 我的团队最近将一些射频计算从一个旧的 C++ 库移植到 Rust。尽管使用了 `EPSILON`，我们的单元测试仍然失败。经过一番苦思冥想，我们发现使用了近十年的库在四位小数之后就不准确了。有趣的是：这完全无关紧要，因为我们从来不需要那么高的精度。我们使用 `float_cmp` 并设置更大的误差范围来证明我们移植的代码与旧库中已知正确的值足够接近，然后继续前进。

### 延伸阅读

- `float-cmp` crate：[`crates.io/crates/float-cmp`](https://crates.io/crates/float-cmp)
- Clippy 的浮点比较警告：[`rust-lang.github.io/rust-clippy/master/index.html#float_cmp`](https://rust-lang.github.io/rust-clippy/master/index.html#float_cmp)

## 谜题 7：往返转换

[there_and_back/src/main.rs](http://media.pragprog.com/titles/hwrustbrain/code/there_and_back/src/main.rs)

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
    fn from(item : Degrees) -> Self {
        Self(item.0 * PI / 180.0)
    }
}

fn main() {
    let one_eighty_degrees = Degrees::new(180.0);
    let one_eighty_radians : Radians = one_eighty_degrees.into();
    println!("180 Degrees in Radians = {}", one_eighty_radians.0);
}
```

> **猜测输出**
>
> ![images/aside-icons/important.png](img/important.png) 在翻到下一页之前，试着猜猜输出是什么。

![images/hline.png](img/hline.png)

程序将显示以下输出：

```
180 Degrees in Radians = 3.1415927
```

![images/hline.png](img/hline.png)

### 讨论

这里的惊喜在于，虽然没有实现 `Into` trait，但程序仍然能够对 `Radians` 类型使用 `into` 函数。

当你定义 `From` trait 时，Rust 会自动为你实现其互逆的 `Into` trait。这非常方便——考虑到 Rust 通常坚持行为必须显式定义，这也令人惊讶。在 Rust 1.4.1 版本之前，这种自动实现仅对定义该 trait 的 crate 可访问的类型执行；新版本则总是包含互逆实现。

使用本谜题的示例代码，你可以使用 `let r : Radians = d.into()` 或 `let r = Radians::from(d)` 将度数转换为弧度。这种转换之所以有效，是因为 Rust 为 `Degrees` 类型添加了 `into`，而程序已经定义了 `from`。然而，由于 Rust 没有添加反向转换，程序也没有添加，你需要添加以下代码才能将弧度转换为度数：

```rust
impl From<Radians> for Degrees {
    fn from(item: Radians) -> Self {
        Self(item.0 / (PI / 180.0))
    }
}
```

添加此代码后，你就可以在度数和弧度之间相互转换了。Rust 不会自动实现双向转换，因为有时只在一个方向上转换才有意义。你可以把鸡蛋变成煎蛋卷，但把煎蛋卷变回鸡蛋就不那么容易了。数据类型也是如此。如果转换会丢失任何数据，Rust 无法知道应该向目标类型的每个字段插入什么值。

#### 在不可能的转换上失败

正如你在谜题 3 类型转换 中看到的，并非每个转换都有效。但别担心，你可以为你的类型实现自己的 `TryFrom` trait，以提供可能报告失败的转换。

假设你想约束一个数值类型只接受 0 到 10 之间的值；你可能会这样实现 `try_from`：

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

就像 `From` trait 一样，定义 `TryFrom` 会自动为你创建一个互逆的 `TryInto`。

> **使用强类型减少错误**




| ![images/aside-icons/tip.png](img/tip.png) | 假设你正在处理不同的度量单位，比如米、英尺、英寸和厘米。为了减少英寸到厘米转换中可能出现的错误，你可以定义度量单位以及它们之间的转换关系。然后，当你执行需要度量单位的计算时，你可以在函数的参数中定义单位类型。一些语言——尤其是 Ada——允许你将类型限制在某个范围内。这种范围限制在值不应超出定义范围的情况下非常有用。通过定义一个范围受限的类型，你可以在执行类型转换时自动包含这个测试。强类型有助于将逻辑错误——比如本想用弧度却用了度——转化为编译时错误，从而减少代码中的 bug。 |

### 延伸阅读

`std::convert::From` trait

[`doc.rust-lang.org/std/convert/trait.From.html`](https://doc.rust-lang.org/std/convert/trait.From.html)

`std::convert::TryFrom` trait

[`doc.rust-lang.org/std/convert/trait.TryFrom.html`](https://doc.rust-lang.org/std/convert/trait.TryFrom.html)

## 谜题 8：像鸭子一样走路，像鸭子一样叫

[`quack/src/main.rs`](http://media.pragprog.com/titles/hwrustbrain/code/quack/src/main.rs)

```rust
fn double_it(n: u64, _: i32) -> u64 {
    n * 2
}

fn main() {
    let one: i32 = 1;
    let n = double_it(one as _, 3);
    println!("{}", n);
}
```

| 猜猜输出 |
| --- |
| ![images/aside-icons/important.png](img/important.png) | 在翻到下一页之前，试着猜猜输出是什么。 |

![images/hline.png](img/hline.png)

程序将显示以下输出，没有任何警告或错误：

```
2
```

![images/hline.png](img/hline.png)

### 讨论

我们发现了两个意外之处：

*   你可以将函数参数命名为 `_`，这要求该函数的调用者必须在该参数位置传递一个变量。这个变量永远不会被使用，并且在 release 构建中会被优化掉。

*   `one as _` 可以编译并正常工作。`i32` 被转换成了 `u64`，而无需指定类型。

Rust 不支持鸭子类型——即如果存在任何相似类型就自动进行类型转换——并且通常对类型转换非常严格。

Rust 的下划线（或占位符）符号在不同的上下文中有不同的含义：

*   当用作变量名前缀时（例如，`_ignore_me : i32`），下划线向 Rust 表明该变量是故意未使用的，并抑制“未使用变量”的警告。

*   当用作整个变量名时，你是在告诉 Rust 你从未打算使用该变量。当在 `match` 语句中使用时（例如，`_ => { .. }`），下划线表示一个默认操作。如果没有其他匹配分支被选中，则将执行默认操作。

*   下划线可以与返回标记为 `#[must_use]` 的值的函数一起使用。例如，`let _ = my_important_function()` 将忽略函数的结果，抑制你未使用该结果的错误或警告。

当与 `as` 关键字一起使用时，`_` 表示 Rust 应尝试将值转换为当前上下文中期望的任何类型。例如，`function_that_requires_a_u32(x as _)` 将尝试将 `x`（无论其类型如何）转换为 `u32`。如果 `x` 的类型永远无法转换为 `u32`，Rust 编译器将报错并停止。如果它是一个可能可转换的类型，Rust 将尝试进行转换——并可能遇到你在谜题 7 往返之旅 中看到的精度损失问题。

这被称为类型推断。Rust 会尝试从变量使用的上下文中推断出其期望的类型。在这个例子中，函数需要一个 `u64`，所以 Rust 会尝试将你的变量转换为一个 64 位无符号整数。

类型推断可以是一个非常有用的简写，尤其是在处理复杂的类型名时，但你不应该在所有地方都使用它。

#### 为什么不在所有地方都使用类型推断？

在代码中到处使用 `as _` 并停止担心类型转换是非常诱人的。大多数情况下，这都能奏效——但会受到数据截断的限制。那么，为什么你不想这样做呢？

Rust 文档明确指出，该语言不希望你到处使用 `as _`：

> 当目标类型可以被推断时，`as` 也可以与 `_` 占位符一起使用。请注意，这可能会导致推断中断，通常此类代码应使用显式类型以提高清晰度和稳定性。^([[12]](#f_0035.xhtml_FOOTNOTE-12))

使用 `as _` 的缺点可以总结如下：

*   使用清晰命名的类型——并且清晰地命名它们——可以使代码的意图更容易推断。即使你独自工作，当你几周后回到项目时，可能很难记起你写 `x as _` 时的想法。

*   有时，当需要推断一系列变量的类型时，Rust 的类型推断会中断。

*   许多开发环境在显示推断转换后变量的具体类型方面会遇到困难。

*   如果 Rust 的类型推断认为某个类型可以工作，但它不是你期望的类型，你可能会引入微妙的 bug。

所以，即使 Rust 用鸭子类型的解决方案诱惑你，通常也不是一个好主意。当你将类型推断问题与 `as` 关键字潜在的精度损失结合起来时，你就是在自找麻烦。在许多情况下，你应该使用 `into`（或 `try_into`）而不是 `as`。

#### 什么时候应该使用类型推断？

`as _` 最常见的用例是底层指针代码。以下代码克隆一个类型并将其作为指针返回：

```rust
unsafe fn clone_ptr(&self) -> *mut () {
    Box::into_raw(Box::new(self.clone())) as _
}
```

你并不经常需要这样做，但当你需要时，`as _` 有助于简化一些已经难以阅读的代码。在仍处于早期开发阶段的库中也经常遇到 `as _`。库开发者可能还不确定接口将使用什么类型，因此在 API 稳定之前，使用 `as _` 的示例很常见。

### 在实际代码中转换类型

| ![images/aside-icons/tip.png](img/tip.png) | 在较大的程序中，不可避免地需要在类型之间进行转换。当 Rust 能够确定所需类型时，你可以使用 `as _`——但这不建议作为你的首选方法。通常，尝试按以下优先顺序进行类型转换：

1.  使用 `into()` 是精确的，并且优化得很好。

2.  `try_into()` 让你可以处理失败的转换。

3.  当你确定转换是安全的时，使用 `as type`。

4.  当你实在无计可施时，使用 `as _`。

 |

### 延伸阅读

Underscore

[`runrust.miraheze.org/wiki/Underscore`](https://runrust.miraheze.org/wiki/Underscore)

As

[`doc.rust-lang.org/std/keyword.as.html`](https://doc.rust-lang.org/std/keyword.as.html)

## 谜题 9：乱序

[`out_of_order/src/main.rs`](http://media.pragprog.com/titles/hwrustbrain/code/out_of_order/src/main.rs)

```rust
fn main() {
    let mut floats = vec![3.1, 1.2, 4.5, 0.3];
    floats.sort();

    println!("{:#?}", floats);
}
```

| 猜猜输出 |
| --- |
| ![images/aside-icons/important.png](img/important.png) | 在翻到下一页之前，试着猜猜输出是什么。 |

![images/hline.png](img/hline.png)

程序将无法编译，你会收到以下错误信息：

```
the trait `Ord` is not implemented for `{float}`
```

![images/hline.png](img/hline.png)

### 讨论




Rust 使得排序大多数类型的向量变得简单。向量的 `sort` 函数可以轻松地按字母顺序排序字符串向量或按数值排序整数向量。那么，为什么排序浮点数向量就不行了呢？由于浮点数并不总是数字（稍后详述），它们并不总是天然可排序的。Rust 通常使排序值变得容易，但也谨慎地避免可能让程序员感到意外的隐式行为。

考虑以下“不可能的”数学计算：

*   90° 的正切值是无穷大，因此没有合适的结果。

*   除以零会产生无穷大或负无穷大。

*   比较无穷大与无穷大没有意义。

*   比较非数字浮点数与任何值也没有意义。

在每个例子中，结果都不是一个数字。为了使此类计算成为可能，浮点数还可以存储非数字（NaN）和无穷大。

Rust 引入了 `PartialOrd` 和 `PartialEq` trait——以及配套的 `partial_cmp` 函数——来表示通常可比较但可能存在两个数字无法自然比较或排序情况的数值类型。

| tan(90°) |
| --- |
| ![images/aside-icons/info.png](img/info.png) | 90° 的正切值是 NaN。有趣的是，浮点数的不精确性使得演示这一点变得困难：<br> `println!("{}", (90.0 * (std::f32::consts::PI/180.0)).tan());` <br> 这段代码片段打印出 -22877334.0。90° 转换为弧度时丢失了精度，导致得到一个确实有正切值的角度。 |

Rust 的浮点数同时支持 `PartialOrd` 和 `PartialEq`，因此它们可以被排序，但不能使用与其他类型相同的语法。

### 安全地排序浮点数

你可以使用以下代码对浮点数向量进行排序：

```rust
let mut floats = vec![3.1, 1.2, 4.5, 0.3];
floats.sort_by(|a, b| a.partial_cmp(b).unwrap());
```

`partial_cmp` 函数（通过 `PartialOrd` trait 提供）返回一个 `Option`。你可以通过对结果调用 `unwrap` 来访问其中包含的排序信息。如果值无法排序——因为数据中混入了 `INFINITY` 或 `NaN`——解包一个空的 option 会导致你的程序崩溃。

如果你确定不会处理无效的浮点数，你可以简单地解包 `partial_cmp` 的结果，并在 `sort_by` 函数中使用它来对数据进行排序。

如果你的代码可能遇到无效值，你可以使用 `unwrap_or` 为无效数字提供默认的排序顺序：

```rust
use std::cmp::Ordering::Less;
let mut floats = vec![
    3.1, 1.2, 4.5, 0.3, std::f32::INFINITY, std::f32::NAN
];
floats.sort_by(|a, b| a.partial_cmp(b).unwrap_or(Less));
```

这个更长的 `sort_by` 调用可以工作，并且对无效数字是安全的，但每次需要对浮点数切片进行排序时，都需要输入大量代码。为了解决这个问题，这里有一个方便的函数，你可以将其保存在你的工具箱中以简化此过程：

```rust
fn float_sort<T : PartialOrd>(data: &mut [T]) {
    use std::cmp::Ordering::Less;
    data.sort_by(|a, b| a.partial_cmp(b).unwrap_or(Less));
}
```

然后你可以使用 `float_sort` 函数安全地对任何浮点数切片（数字集合，通常是数组或向量的内容）进行排序：

```rust
let mut floats = vec![
    3.1, 1.2, 4.5, 0.3, std::f32::INFINITY, std::f32::NAN
];
float_sort(&mut floats);
```

| 你说的切片是什么意思？ |
| --- |
| ![images/aside-icons/info.png](img/info.png) | 切片是 Rust 中对容器内容的称呼。一个包含 `[1,2,3]` 的向量或数组可以将其内容称为切片，而无需了解容器的工作原理。 |

### 延伸阅读

*   `Ord` trait: [`doc.rust-lang.org/std/cmp/trait.Ord.html`](https://doc.rust-lang.org/std/cmp/trait.Ord.html)
*   `PartialOrd` trait: [`doc.rust-lang.org/std/cmp/trait.PartialOrd.html`](https://doc.rust-lang.org/std/cmp/trait.PartialOrd.html)
*   `f32` 原始类型: [`doc.rust-lang.org/std/primitive.f32.html`](https://doc.rust-lang.org/std/primitive.f32.html)

## 谜题 10：X 标记地点

[x_marks_spot/src/main.rs](http://media.pragprog.com/titles/hwrustbrain/code/x_marks_spot/src/main.rs)

```rust
fn main() {
    if 'X' == 'Χ' {
        println!("It matches!");
    } else {
        println!("It doesn't match.");
    }
}
```

| 猜猜输出 |
| --- |
| ![images/aside-icons/important.png](img/important.png) | 在翻到下一页之前，试着猜猜输出是什么。 |

![images/hline.png](img/hline.png)

程序将显示以下输出：

```
It doesn't match.
```

![images/hline.png](img/hline.png)

### 讨论

Unicode 允许使用同形异义字，这些是非常相似或相同的字符，但可以以不同的方式编码。第一个 `X` 是拉丁 Unicode 字符，编码为 `0x58`。第二个 `Χ` 是希腊大写字母 Chi，在 UTF-8 中编码为 `0xCE 0xA7`。如果你仔细观察，它们并不完全相同，但在某些字体中——特别是 Windows 上的 Consolas——它们是无法区分的。

同形异义字在钓鱼攻击中很受欢迎。域名 `bertbank.com` 看起来可能是在无害地要求你更改密码，但其中的 `e` 实际上是西里尔字母（`0xD0 0xB5`）。你可能没有习惯将登录信息交给假银行，但乍一看并不容易发现这个假域名。

| 同形异义字帮助即将到来 |
| --- |
| ![images/aside-icons/info.png](img/info.png) | Rust 编译器警告目前正在开发中，旨在帮助你识别代码中使用令人混淆的相似字符的情况。它并不完美，但当此编译器功能完成后，它将在你编译代码时生成警告。你也可以使用 `Nettfiske` crate 来检测文本中可能的混淆。 |

同形异义字的第二个令人惊讶的影响与字符串长度有关。`X` 在 `String` 中只需要一个字节（作为 `char` 仍然是 4 字节长）。西里尔字母 `Χ` 是 2 字节长。你应该小心，要么将用户输入长度清理为预期值，要么足够灵活地处理来自非英语键盘用户的输入。

### 多字形同形异义字

以防你还没有感到困惑，UTF-8 引入了另一种生成相同字符的方式。一些 Unicode 字符用于修改字符串中下一个或上一个字符的输出。例如，你可以使用带波浪号的拉丁小写字母 N（`0xC3 0xB1`）来表示 `Mañana`，或者你可以使用 UTF-8 符号 `0x0303` 将其表示为 `man\u{0303}ana`。`0x0303` 符号将波浪号应用于前一个字符 `n`。

如果你修改字符串，这尤其成问题。例如，使用拉丁字符反转 `mañana` 正确地得到 `anañam`。使用相同的 `.chars().rev().collect()` 来反转带有修饰符的版本会错误地得到 `anãnam`——波浪号位置错误。`unicode-reverse` crate 可以帮助处理这个特定情况，但由于这个问题，在编辑 UTF-8 字符串时你需要格外小心。

修饰符字符通常用于在 Reddit 等论坛上输入看起来很疯狂的文本。以下示例都是无衬线字体，但它们使用 UTF-8 修饰符来调整文本：

![images/Homoglyphs/CrazyTextTraced.png](img/CrazyTextTraced.png)

### 延伸阅读

*   维基百科 同形异义字: [`en.wikipedia.org/wiki/Homoglyph`](https://en.wikipedia.org/wiki/Homoglyph)
*   同形异义字攻击生成器




[`www.irongeek.com/homoglyph-attack-generator.php`](https://www.irongeek.com/homoglyph-attack-generator.php)

Nettfiske—同形字检测器 Crate

[`crates.io/crates/nettfiske`](https://crates.io/crates/nettfiske)

Unicode 反转 Crate

[`crates.io/crates/unicode-reverse`](https://crates.io/crates/unicode-reverse)

怪异文本生成器

[`lingojam.com/WeirdTextGenerator`](https://lingojam.com/WeirdTextGenerator)

| 谜题 11 | 堆叠盒子 |

[`boxes/src/main.rs`](http://media.pragprog.com/titles/hwrustbrain/code/boxes/src/main.rs)

| ​ | ​`fn`​ ​`main`​() { |
| ​ | ​`let`​ c = ​`Box`​::​`new`​([0u32; 10_000_000]); |
| ​ | println!(​`"{}"`​, c​`.len`​()); |
| ​ | } |

| 猜测输出 |
| --- |
| ![images/aside-icons/important.png](img/important.png) | 在翻到下一页之前，试着猜猜输出是什么。 |

![images/hline.png](img/hline.png)

在调试模式下，程序会崩溃并显示消息 `thread 'main' has overflowed its stack`。在发布模式下，程序将显示以下输出：`10000000`。

![images/hline.png](img/hline.png)

### 讨论

10,000,000 个 32 位整数需要 40Mb 的内存来存储——这超过了默认的栈大小。为了绕过这个限制，代码使用 `Box` 将结构体放在堆上。然而，在调试模式下，Rust 会先在栈上分配数组，然后将其移动到堆上，导致程序崩溃。

为了更好地理解这个例子，让我们看看程序内存是如何组织的。计算机程序在运行时使用两个不同的内存区域：栈和堆。

#### 什么是栈？

每个在你计算机上运行的程序都维护自己的栈——一个默认情况下每个线程使用 2 兆字节的小资源。^([[14]](#f_0035.xhtml_FOOTNOTE-14)) 栈被有意保持较小以获得更好的性能。

因为栈很小，它很可能完全位于 CPU 的内存缓存中。你的程序运行得更快，栈保持“热”状态——不太可能被从缓存中逐出或分页到虚拟内存中。

栈存储局部变量、函数参数和调用栈——一个你的程序已调用的函数列表，以及当函数执行完毕后应返回的执行点。

栈被认为是 LIFO（后进先出）。为了更好地理解这个概念，可以把栈想象成一摞餐盘。你放到盘子堆上的最后一个盘子是你稍后可以访问的第一个盘子。向栈中添加一个元素称为压栈，而从栈中移除最顶层的元素称为出栈。

栈在你的程序运行时被持续使用：

*   每当你创建一个局部变量（一个仅存在于当前作用域中的变量），该变量就会被压入栈中。局部变量可以是引用，在这种情况下，引用本身存储在栈上——但被引用的数据可能在任何地方。

*   每当你离开一个作用域，该作用域的变量就会从栈中弹出。

*   每当你调用一个函数，函数的参数就会被压入栈中，连同函数操作完成后应返回的内存地址。

栈还提供了一个方便的调试工具。每次函数调用都会被压入栈中；如果你的程序崩溃，Rust 会遍历栈以向你显示一个堆栈跟踪，描述程序崩溃时的状态。

#### 什么是堆？

堆——每个程序维护的另一个内存区域——受限于你计算机的可用内存、虚拟内存和操作系统限制。堆内存很大，并且根据你的操作系统，它可能是连续的，也可能不是。

在堆上存储数据比在栈上存储数据需要更多的步骤。首先，Rust 的标准库需要请求一个堆分配，该分配返回一个指向可用内存区域的指针。然后，它需要在将数据写入堆之前存储该指针。

从堆中读取数据也需要多一点工作：要读取数据，你的程序首先需要读取指针以确定堆数据存储在哪里。一旦知道了位置，程序就可以从那里读取数据。

由于堆读写访问所需的额外步骤——尤其是频繁的分配——访问堆上的数据可能比访问栈上的数据慢得多。为什么？因为 CPU 的内存缓存会尽力保持你的堆数据可用——但堆分配的数据通常很大，并且比程序的栈更有可能被从缓存中逐出。堆在内存中也不如栈那样可能连续，这使得缓存未命中的可能性更大。

Rust 的大多数容器类型自动使用堆。例如，`Vec` 类型定义如下：^([[15]](#f_0035.xhtml_FOOTNOTE-15))

| ​ | ​`pub`​ ​`struct`​ `Vec<T, A: Allocator = Global>` { |
| ​ | buf: `RawVec<T, A>`, |
| ​ | len: `usize`, |
| ​ | } |

向量只是一个指向内存区域的指针（在 `RawVec` 内部抽象）和存储数据的长度。

现在你已经理解了栈和堆之间的区别，让我们考虑一些在堆上存储大型数据结构的策略。

### 在堆上存储大型数据块

`Box` 类型代表一个指向堆内存的智能指针，使其成为在堆上存储大型数组的自然方式。不幸的是，使用 `Box::new` 构造一个盒子会先在栈上创建数组，然后将其移动到堆上。这个过程会导致你的栈溢出并使程序崩溃。

有几种方法可以确保数据存储在堆上，从而解决这个例子中的问题：

*   用 `Vec` 替换你的数组，它会自动使用堆。

*   使用 `Box` 来包装一个指向堆的指针。

*   使用编译器优化来避免这个例子中的问题。

让我们从完全不使用数组开始。

#### 使用向量解决栈溢出

你可以通过使用 `Vec` 而不是数组来避免耗尽栈内存。向量总是在堆上分配其内容，允许安全地使用更大的数据集。以下代码直接在向量中分配内存到堆上：

| ​ | ​`#`​[​`feature`​(box_syntax)] |
| ​ | ​`fn`​ ​`main`​() { |
| ​ | ​`let`​ x = `vec![0u32; 10_000_000]`; |
| ​ | } |

| 其他语言中的栈与堆 |
| --- |
| ![images/aside-icons/info.png](img/info.png) | 来自 C、C++ 或其他系统语言的读者会遇到类似的问题。在大多数语言中，栈是有限的资源，其用于大型数据结构时应仔细权衡。在 C 中，你可以通过使用 `malloc` 为数据结构分配内存区域来解决问题。在 C++ 中，`new` 或智能指针提供相同的服务。就像 `Box` 一样，你是在分配堆而不是栈。使用 `Vec` 会增加少量开销——向量的大小会被存储。如果你在创建向量后不扩展它，它的性能与其他语言中在堆上分配的数组完全相同。Rust 还在调试模式构建中为你提供溢出检测（并在优化构建中省略它们），为你提供额外的开发安全性——并且在发布构建中没有速度开销。使用 `Vec` 而不是数组是为 Rust 带来的额外内存安全性付出的非常小的代价。 |

使用向量会浪费几个字节的内存（存储大小），但提供等效的操作。在大多数情况下，这“足够好”。然而，如果你一心想使用数组，编译器可以帮你。

#### 使用编译器优化解决栈溢出

当你在发布模式下运行示例时，程序运行正常。这是因为 LLVM（Rust 底下的编译器引擎）足够智能，可以检测到分配被立即移动到堆上，并完全跳过栈分配。然而，依赖这种优化有两个问题：




1.  你无法总是 100%确定优化一定会被应用；它通常会生效，但编译器并非完美无缺。

2.  你将无法再以调试模式运行程序。

依赖编译器来挽救局面或许可行，但这并非最优解。Rust 核心团队已意识到此问题，并正在着手解决。一种新的`Box`语法——尚未在主线 Rust 中稳定——可以彻底解决这个问题。

#### 使用 Nightly/Unstable Rust 解决栈溢出

你也可以利用提议中的`box_syntax`特性，但它在核心 Rust 中尚未稳定。对于`box`语法的必要性已达成普遍共识，但其稳定化进程缓慢——因此尚不清楚该特性何时/是否会被提升至稳定版 Rust。以下代码使用提议的`Box`语法直接在堆上分配内存：

```rust
#![feature(box_syntax)]

fn main() {
    let x = box [0; 10_000_000];
}
```

新的`Box`语法目前仅在 Rust 的不稳定分支中可用。使用不稳定特性需要你启用 nightly Rust 工具链。如果你想默认使用 nightly 工具链——它并非总是完全稳定——你可以使用`rustup`切换默认工具链：

```bash
rustup default nightly
```

你也可以使用 Cargo 编译程序，并附加一个命令行标志：

```bash
cargo +nightly run
```

> **Unstable 并非 Stable**
>
> ![images/aside-icons/warning.png](img/warning.png) nightly 提供了许多即将推出的 Rust 特性，包括一些不会进入稳定通道的特性。Nightly 特性可能会改变，甚至可能消失。使用它们需自行承担风险。此外，beta 通道提供了对计划纳入主编译器的、接近稳定特性的访问。

在某个时刻，Rust 将稳定新的`Box`语法。在此之前，你的选择并不理想：你可以用`Vec`替换数组，依赖编译器，或者使用尚未稳定的语法。在这些选择中，`Vec`可能是最佳方案，因为向量非常稳定，操作类似数组，并且性能出色。

### 延伸阅读

-   [栈与堆](https://doc.rust-lang.org/1.22.0/book/first-edition/the-stack-and-the-heap.html)
-   [Box 类型](https://doc.rust-lang.org/std/boxed/struct.Box.html)
-   [box_syntax](https://doc.rust-lang.org/beta/unstable-book/language-features/box-syntax.html)

## 谜题 12：失忆症

[amnesia/src/main.rs](http://media.pragprog.com/titles/hwrustbrain/code/amnesia/src/main.rs)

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
> ![images/aside-icons/important.png](img/important.png) 在翻到下一页之前，试着猜测一下输出是什么。

![images/hline.png](img/hline.png)

该程序将永远显示以下输出：

```
.
```

![images/hline.png](img/hline.png)

### 讨论

程序无限运行并不令人惊讶，因为程序会无限循环，没有中断来停止循环。令人惊讶的是，当你让它运行一段时间后，它最终会耗尽计算机的所有内存，或者被操作系统终止。分配内存、丢失其引用且从不清理，这被称为内存泄漏。

同样令人惊讶的是，Rust 通常要求你将违反内存安全保证的操作包裹在`unsafe`标签中；然而，本示例中并未显示任何`unsafe`标签。

Rust 做出了强有力的——编译器保证的——关于内存安全的承诺。然而，令人惊讶的是，内存泄漏并不违反内存安全。事实上，Rust 甚至提供了`std::mem::forget`和`Box::leak`来让你显式地造成内存泄漏。

#### 内存泄漏是安全的吗？

`forget`函数过去被标记为`unsafe`，但 Rust 核心团队决定内存泄漏超出了 Rust 内存保护保证的范围。Huon Wilson（Rust 核心团队校友）总结了 Rust 关于内存泄漏的哲学如下：

> 简而言之：内存不安全是用无效数据做某事，而内存泄漏是未用有效数据做某事。^([[16]](#f_0035.xhtml_FOOTNOTE-16))

Rust 文档对此补充道：

> `forget`未被标记为`unsafe`，因为 Rust 的安全保证不包括析构函数总会运行的保证。例如，一个程序可以使用`Rc`创建引用循环，或者调用`process::exit`退出而不运行析构函数。因此，允许从安全代码中调用`mem::forget`并不会从根本上改变 Rust 的安全保证。^([[17]](#f_0035.xhtml_FOOTNOTE-17))

Rust 提供了两种停止使用变量的方式：

第一种是使用`std::mem::drop`，因为它保证任何通过`Drop` trait 实现的析构函数都会被执行。使用`std::mem::drop`通常会清理内存，是首选方法。使用`std::mem::drop`，或者当变量离开作用域时，任何`Drop`析构函数都会为你执行。

另一种方法是使用`std::mem::forget`，它会跳过析构函数，简单地“忘记”被遗忘变量所指向的内存区域的引用。使用`std::mem::forget`，被遗忘的变量仍然被分配并占用内存。

尽管内存泄漏是安全的，但 Rust 确实帮助你避免它们。

#### Rust 确实有助于防止泄漏

在正常使用中，Rust 默认帮助你避免内存泄漏。当变量“离开”作用域时，其 drop 析构函数会自动调用。以下代码在作用域退出时丢弃向量：

```rust
{
    let my_vec = vec![100; 100];
}
```

前面的代码在功能上等同于以下代码：

```rust
let my_vec = vec![100; 100];
std::mem::drop(my_vec);
```

在这两种情况下，向量的析构函数都会被调用。对于向量，这会安全地删除分配的缓冲区，并记得对每个存储的项调用`drop`。所有 Rust 内置集合类型都提供自动清理。同样，Rust 的内置变量类型也会自行清理。在大多数情况下，你创建的任何类型都会这样做，但如果你需要显式释放任何资源，你总是可以实现`Drop` trait。

许多 Rust 程序不需要担心内存管理，只需让 Rust 在变量离开作用域时销毁它们即可。如果你需要更多控制，Rust 提供了智能指针类型。

#### 智能指针

创建指向堆的指针的一种常见方式是将变量嵌入`Box`中。`Box`是智能指针，类似于 C++中的`unique_ptr`。`Box`包含一个指向其内容的指针，并实现了`Drop`以确保当你的`Box`离开作用域时指针被删除。除非你显式地对`Box`调用`leak`或`forget`，否则它保证会为你正确地从内存中移除。

Rust 还包括一个类似于 C++ `shared_ptr`的模拟，即引用计数指针。`Rc`类型将数据包装在指针中，并在克隆时增加引用计数。`Rc`在丢弃时减少引用计数，如果引用计数达到零，则销毁整个结构及其内容。

Rust 还提供了`Arc`，这是一个原子引用计数智能指针。原子变量自动提供线程安全访问。`Arc`的工作方式类似于常规引用计数指针，但它在多线程环境中使用是安全的。任务可以并发地增加或减少引用计数，而不会导致程序崩溃或产生数据竞争。

Rust 提供了你需要的工具来避免内存泄漏——那么它为什么提供这个选项呢？有时你需要 Rust 停止管理某个内存区域。

#### 有时你需要遗忘



大多数经验丰富的开发者会告诉你，故意泄漏内存是个坏主意。但有时你需要“遗忘”一个变量。例如，你可能需要将一块内存区域或控制句柄的控制权交给另一个程序，并要求 Rust 不要删除它。

例如，如果你打开了一个文件句柄（使用 `File::open`），并立即将该句柄传递给另一个应用程序，你需要“遗忘”这个句柄，这样你的程序才不会关闭它，从而避免使第二个程序的访问失效。

另一个例子是与其他程序的互操作。你可能分配了一块内存区域——可能位于用于进程间内存共享的特定位置——然后你想将该内存的控制权交给另一个程序。你不希望 Rust 为你清理内存，因为现在这是接收程序的责任。另一个程序甚至可能不是用 Rust 编写的——`forget` 经常出现在 C 互操作代码中，原因就在于此。^([[18]](#f_0035.xhtml_FOOTNOTE-18))

`std::mem::forget` 是一个强大的工具，但必须极其谨慎地使用。除非你有非常具体的需求，否则最好不要“遗忘”你的内存。

### 延伸阅读

`std::mem::Forget`

[`doc.rust-lang.org/std/mem/fn.forget.html`](https://doc.rust-lang.org/std/mem/fn.forget.html)

`std::boxed::Box`

[`doc.rust-lang.org/std/boxed/struct.Box.html`](https://doc.rust-lang.org/std/boxed/struct.Box.html)

| 谜题 13 | 反转中子流的极性 |

[`reverse_polarity/src/main.rs`](http://media.pragprog.com/titles/hwrustbrain/code/reverse_polarity/src/main.rs)

```rust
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

| 猜测输出 |
| --- |
| ![images/aside-icons/important.png](img/important.png) | 在翻到下一页之前，试着猜猜输出是什么。 |

![images/hline.png](img/hline.png)

程序将显示以下输出：

```
Neutron Flow is reversed
Neutron Flow is normal
```

![images/hline.png](img/hline.png)

### 讨论

代码创建了一个名为 `polarity` 的变量。然后它创建了另一个同名但值不同的变量。重用变量名在 Rust 开发界被称为“遮蔽”，是一个有争议的话题。Rust 明确允许创建被遮蔽的变量；然而，与许多其他语言不同，使用此特性时你不会收到编译器警告。

让我们退一步，看看 `let polarity = 1;` 实际上做了什么。有了这段代码，编译器会：

1.  在内存中划出一块区域——通常在栈上——用于存放你的数据，其大小根据你的数据类型而定。

2.  将值 `1` 写入这块新的内存区域。

3.  更新其当前作用域的“变量绑定”列表，表明 `polarity` 指向这块内存区域。

编译器不会存储名称 `polarity`——为变量命名是为了方便你，程序员。记住一个名字比记住一个内存地址容易得多。（调试信息会存储名称和关联关系；这就是调试器能向你显示变量信息的方式。）

编译器对每个变量赋值都执行这些步骤。如果你在同一作用域内调用 `let polarity = 1; let polarity = 2;`，第一个变量仍然存在，但其变量绑定被替换，你无法再访问它。

下图说明了正在发生的事情：

![images/ShadowImmutables/ScopeFlow.png](img/ScopeFlow.png)

代码利用了作用域规则。`polarity` 在内部作用域内被绑定到一个新名称。当该作用域结束时，原始的变量绑定恢复，仍然连接到同一块内存区域。将变量名重新绑定到新变量可能会引起混淆，这是许多开发团队要求程序员不要使用变量遮蔽的原因之一。请记住变量遮蔽的这些影响：

*   遮蔽变量在完成之前不会替换名称绑定，因此你可以在赋值语句中访问变量的先前版本。

*   创建遮蔽变量不会影响原始变量。你并没有神奇地将其更改为可变的；新变量在内存中有自己的空间。唯一改变的是名称绑定现在指向了新值。

*   一旦你遮蔽了一个变量，在新的绑定离开作用域之前，你无法访问原始变量。

*   被遮蔽的变量不必保留与先前变量相同的类型或可变性要求。事实上，它们完全不必相关，因为它是一个全新的变量。

*   初始的——但不可访问的——变量仍然占用内存。如果你担心内存使用，遮蔽无济于事。Rust 编译器通常会为你移除未使用的变量，但最好确认它已被移除。

有时遮蔽可以帮助提高代码的清晰度。

#### 遮蔽何时有用？

允许遮蔽是因为它可以使你的代码更易于阅读。支持允许遮蔽最常见的论点是函数中重用的单字母变量。遇到类似以下代码的情况并不少见：

```rust
let x = a+b;
// 对 x 做一些处理
let x = c/d;
// 对 x 做一些处理
```

对于一次性程序，重用变量名可能很有用；但是，如果你需要长期维护该程序，短变量名并不是最佳设计选择。考虑以下场景：

*   如果你将来返回查看代码，或者你与其他开发人员一起工作，几乎没有线索表明 `x`、`a` 和其他单字母变量名可能意味着什么。诚然，较长的变量名意味着更多的输入，但使用有意义的变量名可以使你的代码更易于管理。

*   如果你的函数执行两个不同的操作，也许每个操作都应该是一个单独的函数。每个函数都有自己的作用域，因此你可以使用变量而无需遮蔽它们的名称。

*   如果你确实不想使用单独的函数，考虑将短生命周期变量的使用限制在一个作用域内。将你的代码限定在作用域内，可以让阅读代码的人更清楚地看到 `x` 不需要在定义它的作用域之外存在。

遮蔽的另一个用途是将泛型输入转换为具体类型，并重用名称以提高清晰度。遮蔽类型转换可以提高可读性。看看这个例子：

```rust
fn examine_a_string<S: ToString>(my_string: S) -> String {
    let my_string = my_string.to_string();
    // 在这里执行大量复杂的处理
    my_string
}
```

函数 `examine_a_string` 接受任何可以通过 `to_string` 函数转换为 `String` 的类型。在函数顶部强制转换允许你在整个函数中使用易于阅读的名称 `my_string`——可能避免混淆。你不再有对原始 `my_string` 的命名访问，也不必担心哪个具体类型匹配了 `ToString` 泛型要求——`my_string` 保证已被转换为 `String`。

变量遮蔽的另一个有用场景是提供内部可变性，而无需在函数签名中要求可变性。看看这个例子：

```rust
fn my_complex_function(base: f32, data: &[f32]) -> f32 {
```




| ​  | `let mut base = if (base < 0.0) { base + 100.0 } else { base };` |

| ​  | `// 迭代计算 base。你可能会在这里做一些更有用的事情。`​ |

| ​  | `data.iter().for_each(|n| base += data);` |

| ​  | `base` |

| ​  | `}` |

`my_complex_function` 创建了 `base` 的一个可变影子变量，并将其用于内部计算。许多程序员发现这比在函数签名中声明 `mut base: f32`（效果相同）更易于阅读，并且被遮蔽的变量被很好地限制在函数的作用域内，因此混淆的空间有限。这种模式在处理变量的本地克隆时尤其常见；`let n = n.clone()` 通常比 `let n_clone = n.clone()` 更具可读性。

#### 什么时候不应该使用变量遮蔽？

Rust 的变量遮蔽规则存在争议，并在网上引发了一些激烈的讨论。许多 Rust 开发机构和经验丰富的开发者会指导你完全不要使用变量遮蔽。如果你的代码因为遮蔽而开始显得过于复杂，那就不要使用它。只需花一点时间输入一个新的变量名，当你几个月后回来调试代码，却记不清为什么使用了一个很酷的遮蔽技巧时，你会感谢自己的。

| 使用 Clippy 检测遮蔽 |
| --- |
| ![images/aside-icons/info.png](img/info.png) | 如果你习惯使用 C 或 C++，当你遮蔽一个变量名时，你会期望编译器发出警告。Rust 特别允许遮蔽，因此默认情况下不会生成警告。Clippy 可以提供帮助。 |

*   可选的 `shadow_same` 规则可以检测你何时将变量重新绑定到自身，例如，`let mut x = &mut x`。

*   另一个名为 `shadow_reuse` 的可选规则会警告你本简介中提到的大多数遮蔽模式。它会发现你重用了一个变量到遮蔽变量中的情况。如果你倾向于在很大程度上禁止遮蔽，`shadow_reuse` 就是适合你的规则。简介中的代码会触发此警告。

*   另一个可选规则 `shadow_unrelated` 会在你遮蔽一个变量但从未使用该名称的原始变量时发出警告。

如果你想启用可选的 Clippy 规则，你可以使用 `cargo clippy -- -W clippy:rule_name` 调用 Clippy，或者在你的代码中添加 `[warn(clippy::rule_name)]` 语句。宏有作用域：在模块顶部添加宏仅适用于该模块。你可以通过在前面加上感叹号来在整个 crate 范围内启用警告：`#![warn(clippy:rule_name)]`。

### 延伸阅读

作用域与遮蔽（Rust by Example）

[`doc.rust-lang.org/rust-by-example/variable_bindings/scope.html`](https://doc.rust-lang.org/rust-by-example/variable_bindings/scope.html)

| 谜题 14 | 结构体大小 |
| --- | --- |
| [structure_sizing/src/main.rs](http://media.pragprog.com/titles/hwrustbrain/code/structure_sizing/src/main.rs) | |

| ​  | `use std::mem::size_of;` |

| ​  |  |

| ​  | `struct VeryImportantMessage {` |

| ​  | `_message_type: u8,` |

| ​  | `_destination: u16` |

| ​  | `}` |

| ​  |  |

| ​  | `fn main() {` |

| ​  | `println!(` |

| ​  | `"VeryImportantMessage occupies {} bytes.",` |

| ​  | `size_of::<VeryImportantMessage>()` |

| ​  | `);` |

| ​  | `}` |

| 猜猜输出 |
| --- |
| ![images/aside-icons/important.png](img/important.png) | 在翻到下一页之前，试着猜猜输出是什么。 |

![images/hline.png](img/hline.png)

程序将显示以下输出：

| ​  | `VeryImportantMessage occupies 4 bytes.` |

![images/hline.png](img/hline.png)

### 讨论

`_message_type` 和 `_destination` 的大小如你所料，分别占用 1 和 2 字节的内存。那么，为什么 `VeryImportantMessage` 占用 4 字节的内存呢？

默认情况下，Rust 对结构体的内存表示做出两个承诺：

*   出于性能原因，结构体的大小可能与其内容的大小不同。

*   如果优化器认为有助于性能，结构体内部存储数据的顺序可能与你指定的顺序不同。

大多数现代 CPU 在内存和缓存中将数据对齐到 32 位边界。访问 8 位（一个字节）或 16 位（两个字节）很快，因为 CPU 提供了执行此操作的原语，并且结构体可以沿着 32 位边界打包。

一个 24 位（3 字节）的结构体不能自然地对齐到 32 位内存映射，因此默认情况下，Rust 为每个结构体浪费 8 位内存，以确保在计算机内存中快速访问该结构体。当你处理数组或其他连续的 3 字节结构体块时，这种行为尤其有用，因为每个其他结构体都将从 32 位块的第 24 位开始，从而降低缓存和读取效率。

然而，有时这种行为可能会导致问题。例如：

*   如果你存储大量的 24 位结构体，每个结构体浪费一个字节可能会超出你的内存分配——尤其是在嵌入式系统上。

*   如果你正在与其他语言进行互操作，该语言可能期望你的结构体大小正好是 24 位。相反，用 Rust 编写的服务器可能会在结构体中添加填充——用填充字节让客户端感到惊讶。

*   同样，如果你正在与其他语言进行互操作，让 Rust 在内存中重新排列你的数据可能会在与其他语言传递数据时导致奇怪的问题。

#### 约束 Rust 的优化器

你可以使用名为 `#[repr()]` 的装饰器来关闭 Rust 的两个结构体优化，它让你控制结构体在内存中的表示方式：

*   `#[repr(C)]` 声明你需要与 C 语言互操作。Rust 不会重新排列你的结构体内容。

*   `#[repr(packed)]` 告诉 Rust 不要在你的结构体上浪费空间。这可能会带来轻微的性能损失，但保证结构体的大小正好合适。

你可以组合这些装饰器。例如，一个用 `#[repr(C, packed)]` 装饰的结构体不会重新排列或填充你的结构体：

| ​  | `#[repr(C, packed)]` |

| ​  | `struct ReallyThreeBytes {` |

| ​  | `a: u8,` |

| ​  | `b: u16` |

| ​  | `}` |

| ​  |  |

| ​  | `fn main() {` |

| ​  | `println!(` |

| ​  | `"ReallyThreeBytes occupies {} bytes.",` |

| ​  | `size_of::<ReallyThreeBytes>()` |

| ​  | `);` |

| ​  | `}` |

此代码打印：

| ​  | `ReallyThreeBytes occupies 3 bytes.` |

### 延伸阅读

repr(Rust)

[`doc.rust-lang.org/nomicon/repr-rust.html`](https://doc.rust-lang.org/nomicon/repr-rust.html)

类型布局

[`doc.rust-lang.org/reference/type-layout.html`](https://doc.rust-lang.org/reference/type-layout.html)

结构体和元组的布局

[`rust-lang.github.io/unsafe-code-guidelines/layout/structs-and-tuples.html`](https://rust-lang.github.io/unsafe-code-guidelines/layout/structs-and-tuples.html)

| 谜题 15 | 无限循环 |
| --- | --- |
| [linked_list/src/main.rs](http://media.pragprog.com/titles/hwrustbrain/code/linked_list/src/main.rs) | |

| ​  | `use std::cell::RefCell;` |

| ​  | `use std::rc::Rc;` |

| ​  |  |

| ​  | `type Link = Option<Rc<RefCell<Node>>>;` |

| ​  |  |

| ​  | `#[derive(Debug)]` |

| ​  | `struct Node {` |

| ​  | `elem: i32,` |

| ​  | `next: Link,` |

| ​  | `}` |

| ​  |  |

| ​  | `fn main() {` |

| ​  | `let mut head = Some(Rc::new(` |

| ​  | `RefCell::new(Node{ elem: 1, next: None })` |

| ​  | `));` |

| ​  | `head` |

| ​  | `.as_mut()` |

| ​  | `.unwrap()` |

| ​  | `.borrow_mut()` |

| ​  | `.next = Some(Rc::new(RefCell::new(` |

| ​  | `Node{ elem: 2, next: head.clone() })` |

| ​  | `));` |

| ​  |  |

| ​  | `println!("{:?}", head);` |

| ​  | `}` |

| 猜猜输出 |
| --- |
| ![images/aside-icons/important.png](img/important.png) | 在翻到下一页之前，试着猜猜输出是什么。 |




![images/hline.png](img/hline.png)

程序将显示节点 1、节点 2，然后再次显示节点 1。输出会重复，直到程序退出并显示以下消息：`thread 'main' has overflowed its stack`。

![images/hline.png](img/hline.png)

### 讨论

链表是计算机科学课程中人们最早遇到的动态数据结构之一，概念上很简单：列表中的每个条目都包含一个指向下一个条目的指针。^([[19]](#f_0035.xhtml_FOOTNOTE-19)) 链表允许你轻松地将项目插入到列表中间——你找到插入点，并将其下一个指针复制到新元素。将前一个条目的 `next` 更改为你的新条目，你就完成了在不重新排列现有节点的情况下向列表中间插入。你可以通过跟随每个节点的指针到下一个项目来遍历链表。你可以如下可视化一个链表：

![images/MagicInto/LinkedList.png](img/LinkedList.png)

每个节点中的 `Next` 字段是一个 `Option`，它包含下一个节点，或者在到达列表末尾的情况下，包含 `None`。

#### 在 Rust 中实现链表

尽管 Rust 的内存模型使得创建链表变得困难，^([[20]](#f_0035.xhtml_FOOTNOTE-20)) 但你可以通过使用 `Rc` 和 `RefCell` 来绕过这些困难——这是两个旨在为借用检查器增加灵活性的底层结构。它们的作用如下：

*   `Rc` 提供引用计数。当你调用 `get` 来访问一个 `Rc` 时，引用计数会增加 1。同样，当你丢弃引用时，计数会减少 1。当一个 `Rc` 不再有引用时，其内容会被删除。使用 `Rc`，你可以安全地从其他结构引用包含的结构，并保证在你完成使用后内容会被删除。^([[21]](#f_0035.xhtml_FOOTNOTE-21))

*   `RefCell` 提供一个可变的内存位置，并使借用检查在运行时而非静态时进行。当你借用 `RefCell` 的内容时，Rust 会在运行时记录借用的发生，而不是在编译时。虽然第二次可变借用仍然可能失败，但它会作为运行时错误而非编译时错误发生。^([[22]](#f_0035.xhtml_FOOTNOTE-22))

| 什么是引用计数？ |

| --- |

| ![images/aside-icons/info.png](img/info.png) | 如果你使用过 C# 或 Java，你可能熟悉引用计数。引用计数是一种“垃圾回收”形式——它为你清理未使用的内存，消除了你自己管理内存的需要。引用计数的工作原理是让一个对象维护一个“指向”或“引用”它的变量计数。一旦引用计数归零，就没有变量在使用该变量——因此可以安全地删除。 |

当一起使用时，`Rc` 和 `RefCell` 创建了一个动态的垃圾回收结构，类似于 Java 或 C#。通过这个“强力组合”，你可以访问单个节点，同时确信你的节点在不再需要（被引用）时会被删除。此外，通过使用 `Rc` 和 `RefCell` 实现你自己的垃圾回收器，你可以绕过 Rust 的借用检查器对链表的安全顾虑。

当你需要创建可能循环的数据结构时，`Rc` 和 `RefCell` 也很方便，这些结构可能会迅速压倒 Rust 的保证安全检查。在这种情况下，你可以在访问节点时动态借用每个元素，而不是借用整个列表。并且，通过引用计数，你确保了未使用节点的最终销毁。

#### 循环引用

该示例崩溃是因为它创建了一个循环引用，其中第一个节点的 `next` 元素指回第一个节点，导致列表迭代永远继续。你可以如下可视化这个引用循环：

![images/MagicInto/LinkedListCircular.png](img/LinkedListCircular.png)

Rust 无法从内存中删除此结构，因为节点彼此保留引用，导致列表没有明确的结束。

循环引用也是垃圾回收语言中的一个问题。一旦创建了引用循环，就无法知道何时可以安全地从内存中删除节点。

在该示例中，默认的 `Debug` 实现尝试跟随下一个节点并打印其内容，这反过来又循环回到同一个节点，再次打印它。最终，程序耗尽调用栈空间并崩溃。

你可以通过定义自己的 `Debug` 系统来避免这个特定的崩溃，该系统不打印下一个节点。不要忘记从 `Node` 定义中移除 `#[derive(Debug)]`：

| ​  | ​*//#[derive(Debug)]*​ |

| ​  | ​**struct**​ `Node` { |

| ​  | `elem`: i32, |

| ​  | `next`: `Link`, |

| ​  | } |

| ​  |  |

| ​  | ​**use**​ ​**std**​::fmt; |

| ​  | ​**impl**​ ​**fmt**​::Debug ​**for**​ `Node` { |

| ​  | ​**fn**​ ​**fmt**​(&​**self**​, f: &​**mut**​ ​**fmt**​::Formatter<'_>) ​**->**​ ​**fmt**​::Result { |

| ​  | write!(f, ​*"elem: {}"*​, ​**self**​.elem) |

| ​  | } |

| ​  | } |

这个更新后的代码并没有解决循环引用的一般问题——它只是防止了程序崩溃。

通常，你应该避免创建循环结构，因为它们难以安全地迭代和删除。相反，使用 Rust 标准库的 `std::collections::LinkedList`。^([[23]](#f_0035.xhtml_FOOTNOTE-23)) Rust 的链表为你处理节点创建和链接。

### 我应该使用链表吗？

链表并没有经受住时间的考验。现代 CPU 和内存架构有利于连续数据以提高性能，而跟随下一个指针在内存中跳跃可能导致计算机加载下一个内存区域时出现延迟。

链表的使用仍然是一个有争议的话题，但测试表明 `Vec` 在几乎所有基准测试中都优于 `LinkedList`。即使它的主要优势——将项目插入列表中间——也比将项目插入向量然后对数据进行排序要慢。^([[24]](#f_0035.xhtml_FOOTNOTE-24))

你可能对链表有特定的需求——但如果性能对你的应用程序很重要，请务必与向量进行基准测试。

### 延伸阅读

Learn Rust with Entirely Too Many Linked Lists

[`rust-unofficial.github.io/too-many-lists/index.html`](https://rust-unofficial.github.io/too-many-lists/index.html)

Reference Counting

[`en.wikipedia.org/wiki/Reference_counting`](https://en.wikipedia.org/wiki/Reference_counting)

| 谜题 16 | 双倍或无 |

[double_or_nothing/src/main.rs](http://media.pragprog.com/titles/hwrustbrain/code/double_or_nothing/src/main.rs)

| ​  | ​**fn**​ ​**double_it**​(n: i32) ​**->**​ i32 { |

| ​  | n * 2 |

| ​  | } |

| ​  |  |

| ​  | ​**fn**​ ​**double_it**​(n: f32) ​**->**​ f32 { |

| ​  | n * 2.0 |

| ​  | } |

| ​  |  |

| ​  | ​**fn**​ ​**main**​() { |

| ​  | println!(​*"2 * 4 = {}"*​, ​**double_it**​(2)); |

| ​  | } |

| 猜猜输出 |

| --- |

| ![images/aside-icons/important.png](img/important.png) | 在翻到下一页之前，试着猜猜输出是什么。 |

![images/hline.png](img/hline.png)

程序将无法编译，你将收到以下错误消息：

| ​  | error[E0428]: the name "double_it" is defined multiple times |

![images/hline.png](img/hline.png)

### 讨论

在 C++ 和类似语言中，用不同的参数类型重新定义函数被称为函数重载。这是一种常见的惯用法，允许你为多种类型提供类似的功能，而不必为每个选项想出特定于类型的函数名。例如，以下 C++ 代码是有效的：

| ​  | ​**float**​ ​**double_it**​(​**float**​ n) { |

| ​  | ​**return**​ n * 2.0; |

| ​  | } |

| ​  |  |

| ​  | ​**int**​ ​**double_it**​(​**int**​ n) { |

| ​  | ​**return**​ n * 2; |

| ​  | } |



函数重载在 C++ 中有效而在 Rust 中无效，这是由于名称修饰（name mangling）的原因。^([[25]](#f_0035.xhtml_FOOTNOTE-25)) 当一个函数被编译时，编译器会为该函数创建一个特定的名称，链接器使用这个名称将函数调用连接到实际的内存地址。在 C++ 中，修饰后的名称包含函数名和参数类型。`double_it(float)` 和 `double_it(int)` 是不同的函数。Rust 只对函数名进行修饰，因此即使参数列表不同，你也不能在同一个命名空间中拥有两个同名的函数。

别担心，Rust 提供了一种实现相同功能的方法。Rust 泛型允许你创建一个接受多种参数类型的泛型函数，而不是定义具有多组参数的函数。

## Rust 泛型

在 Rust 中，你仍然可以创建一个 `double_it` 函数来操作不同类型。你不必重新定义函数，而是必须使用泛型。^([[26]](#f_0035.xhtml_FOOTNOTE-26)) 泛型是创建可跨类型重用代码的极其有用的工具，但它可能很快变得非常复杂。这是一个 `double_it` 函数，适用于任何支持乘法且可以按值复制的类型：

[double_or_nothing_working/src/main.rs](http://media.pragprog.com/titles/hwrustbrain/code/double_or_nothing_working/src/main.rs)

```rust
fn double_it<T>(n: T) -> T
where T: std::ops::Mul<Output = T> + From<i32>
{
    n * 2.into()
}

fn main() {
    println!("2+2 = {}", double_it(2));
}
```

①

`T` 作为泛型类型被添加到函数签名中，要加倍的数字被定义为需要类型 `T`。

②

Rust 泛型使用 `where` 关键字来约束泛型函数可以操作的类型。你可以用 `+` 符号分隔要求。

第一个约束要求 `T` 实现 `std::ops::Mul`，这意味着该类型必须支持乘法运算符，并且乘法的输出必须是类型 `T`。

你通过 `+ From<i32>` 添加了第二个约束，要求输入类型可以从整数构造。如果你不要求这个约束，`* 2` 将无法编译，因为 Rust 无法保证数字 `2` 可以转换为与函数参数类型兼容的类型。

③

在函数体内，你已经确定 `n` 参数必须支持乘法并与整数 `2` 兼容。你可以使用普通的 Rust 运算符执行乘法。

Rust 泛型非常强大，但一开始也可能令人望而生畏。Rust 泛型函数和类型通过组合 trait 来工作，为类型必须满足的最低标准建立规范，以便函数可以适用。它们值得投入时间学习使用，尤其是在库代码中。通过接受泛型类型，你的代码对最终用户来说更容易使用。用户的代码不再需要 `as my_type` 或 `into()` 转换——它直接就能工作。最棒的是：你的泛型代码保留了 Rust 的所有安全保证，针对最终用户决定使用的类型进行了显式检查。代价是：泛型函数编译时间更长。这通常是一个值得付出的代价，但如果编译时间变得太慢，请考虑放宽泛型的使用。

> **Rust/C++ 互操作性**
>
> 当你与 C++ 互操作时，你可能会怀念函数名重载。如果你在 Rust 端声明函数，请为每种参数类型声明一个新函数——例如，`fn new(name: &str)` 和 `fn new_with_age(name: &str, age: u16)`。^([[27]](#f_0035.xhtml_FOOTNOTE-27)) 使用需要函数名重载的 C++ 库则更为困难。Rust 不允许你定义多个同名的函数实例，这使得与依赖函数名重载的库进行一对一映射变得困难。你可能需要创建一个“垫片”库，将重载的函数映射到不同的函数名，以便 Rust 能够调用你的库。

### 延伸阅读

- [泛型（Rust by Example）](https://doc.rust-lang.org/rust-by-example/generics.html)
- [Rust 泛型](https://doc.rust-lang.org/book/ch10-01-syntax.html)
- [学习 Rust — 泛型](https://learning-rust.github.io/docs/b4.generics.html)
- [Rust 程序设计语言 — 泛型](http://web.mit.edu/rust-lang_v1.25/arch/amd64_ubuntu1404/share/doc/rust/html/book/first-edition/generics.html)

## 谜题 17：向量有多长？

[vec_size/src/main.rs](http://media.pragprog.com/titles/hwrustbrain/code/vec_size/src/main.rs)

```rust
fn main() {
    let mut my_vec = Vec::with_capacity(1);
    my_vec.push("Hello");
    println!("{}", my_vec.capacity());
    my_vec.push("World");
    println!("{}", my_vec.capacity());
}
```

> **猜测输出**
>
> 在翻到下一页之前，试着猜猜输出是什么。

---

程序将显示以下输出：

```
1
4
```

---

### 讨论

向量包含两样东西：一个长度，表示向量中存储了多少个元素（项）；以及一个连续的堆内存缓冲区，其中包含每个项的数据，一个接一个地存放。这个缓冲区通常比向量中存储的元素总数要大。

向量与数组非常相似，但它们的大小是可变的。你可以使用 `new` 创建一个容量为 0 的向量，或者使用 `with_capacity` 创建一个具有用户指定容量大小的向量。容量代表向量的总大小。

当你向向量添加一个项时，向量会检查向量的长度（向量中实际项的数量）是否小于向量的容量。如果是，那么添加到向量就很简单：向量的长度增加，该项被移动到向量中下一个可用的空间。如果缓冲区末尾没有空闲空间，向量会：

1.  分配一个新的缓冲区，其空间足以容纳新向量长度的两倍。
2.  将现有缓冲区移动到新缓冲区的开头。
3.  释放旧缓冲区。
4.  增加长度，并将新项添加到新的、更大的缓冲区的末尾。

你可以将向量的增长可视化如下：

![向量增长图](img/VectorGrowth.png)

向量增长看起来工作量很大，但它带来了非常实际的性能优势。整个向量保证在计算机内存中是相邻的，这使其非常缓存友好——操作向量非常快。像所有好处一样，它也有一个权衡：当你超过向量的容量时，扩展向量是一个慢得多的操作。

`Vec` 包含一个名为 `with_capacity` 的构造函数，它允许你指定新向量的确切大小（以元素为单位）。如果你从不超过这个大小，向量将永远不会重新分配内存。



在示例中，调用 `Vec::with_capacity(1)` 会创建一个具有足够容纳一个元素容量的新向量。然后，它使用该槽位向向量添加一个新条目（"Hello"），从而填满向量。此时，向量并不知道将来是否还需要增加容量，因此容量保持为 1。接着，代码向向量中推入另一个新条目（"World"）；然而，这次没有空间了，因此向量增加了三个额外的空间以允许未来增长，导致容量变为 4。

Rust 的向量增长策略在语言标准中并未保证，可能会发生变化。在撰写本文时，Rust 使用 2 的“增长因子”。在大多数情况下，当向量需要额外容量时，其大小会翻倍。如果你向向量中顺序添加许多项目，此操作可能会导致大量内存重新分配，从而可能引发性能问题。

### 向量使用技巧

使用向量时，请记住以下几点：

*   如果你大致知道可能需要存储多少数据，请使用 `Vec::with_capacity` 提前预留适当的空间——这样做可以完全避免内存重新分配。

*   如果你要添加大量数据，请尝试使用 `Vec::extend`，以便 Rust 能够看到你正在添加的数据大小，并仅重新分配一次。`extend` 仅在从已知长度的源收集数据时才能避免分配。从一个向量复制到另一个向量允许 Rust 为新向量分配其所需的精确空间，因为长度是已知的。同样，任何实现了 `ExactSizeIterator` 的迭代器都能从这种优化中受益。任意大小的迭代器可能会重复分配，因为你正在复制的数据大小事先未知。

*   使用 `push` 将元素添加到向量的末尾，而不是使用 `insert` 添加到特定槽位。虽然 `insert` 给你更多控制权，但它比 `push` 慢得多，因为 Rust 需要重新排列向量以为新元素腾出空间。如果你需要在开头插入元素，`VecDeque` 结构是更好的选择。

### 延伸阅读

`std::vec::Vec`

[`doc.rust-lang.org/std/vec/struct.Vec.html`](https://doc.rust-lang.org/std/vec/struct.Vec.html)

## 谜题 18：可变的不可变性

`mutable_immutable/src/main.rs`

```rust
fn main() {
    let life_the_universe = &mut 41;
    *life_the_universe += 1;
    println!("Life, the Universe and Everything: {}", life_the_universe);
}
```

**猜测输出**

![images/aside-icons/important.png](img/important.png) 在翻到下一页之前，试着猜猜输出是什么。

![images/hline.png](img/hline.png)

程序将显示以下输出：

```
Life, the Universe and Everything: 42
```

![images/hline.png](img/hline.png)

### 讨论

这个谜题令人惊讶的部分在于，`life_the_universe` 变量是不可变的，但你却能够更改其内容。要理解这是如何可能的，请看下面的图示：

![images/MutableImmutables/DeclarationExplanation.png](img/DeclarationExplanation.png)

注意这里运用的几个技巧：

*   你可以声明一个对字面量的引用。当你这样做时，Rust 会创建一个包含所需值的临时内存区域，并且由于字面量是可变的，你可以更改它。

*   `life_the_universe` 引用本身保持不可变——一旦你定义了引用，它将永远指向同一内存区域，你无法更改它。

*   你可以使用 `*` 运算符解引用你的不可变引用，这使你能够可变地访问其内容。

以下代码也适用于变量，并且更清晰一些：

```rust
let mut life = 40;
let the_universe = &mut life;
*the_universe += 2;
println!("{}", the_universe);
```

将 `life` 设为可变变量明确地将 `life` 标记为期望更改的变量。因此，当你获取 `life` 的可变引用（`the_universe`）时，你期望能够更改其内容。Rust 编译器强制执行的可变性和借用检查规则仍然得到遵守：

*   `life` 是可变的，可以更改。

*   `the_universe` 是不可变的，因为一旦设置，它将始终指向 `life`。

*   解引用 `the_universe` 允许你更改 `life` 的内容。

*   Rust 的借用检查规则仍然适用于可变引用。你不能多次可变借用 `life` 指向的内存区域，不能在离开活动作用域后引用它，也不能在没有同步原语的情况下在线程间可变共享它。

你可以任选一种方式组织代码——但使 `life` 的可变性显而易见使其更易于阅读。Rust 的可变性规则并不介意你如何布局代码；两种方式效果相同。可变变量（内存区域的标签）被其他变量访问的模式很常见。

#### 借用的可变性

很少需要以这种方式借用字面量。大多数情况下，创建一个原生类型的可变变量并直接操作它要清晰得多。可变性不那么混乱，并且当编译器不优化（通过移除）解引用时，你的代码可能更快。你通常不需要直接将变量的内容声明为可变引用。

可变借用的变量非常有用。你可以将 `x: &mut my_type` 传递给函数，函数可以更改原始（借用的）值，而不是必须返回一个全新的结构。你仍然受益于 `x` 变量的不可变性，因为 `x` 是指向内存区域的指针，这意味着你不能无意中更改指针本身或引用指向的内存位置。然而，你可以更改引用指向的数据，因为借用保持可变。

在嵌入式系统和驱动程序代码中，经常会遇到指向可变内存的指针和引用。Rust 代码在这方面可以像 C 代码一样工作，但增加了防止意外更改状态的保护。

### 延伸阅读

引用与借用

[`doc.rust-lang.org/book/ch04-02-references-and-borrowing.html`](https://doc.rust-lang.org/book/ch04-02-references-and-borrowing.html)

可变性（Rust by Example）

[`doc.rust-lang.org/rust-by-example/scope/borrow/mut.html`](https://doc.rust-lang.org/rust-by-example/scope/borrow/mut.html)

## 谜题 19：Tokio 中的无眠者

`sleepless/Cargo.toml`

```toml
[package]
name = "sleepless"
version = "0.1.0"
edition = "2018"

[dependencies]
tokio = { version = "1.7", features = ["full"] }
```

`sleepless/src/main.rs`

```rust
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
    // Join 并发运行多个任务，并在它们全部完成执行后返回。
    join!(count_and_wait(1), count_and_wait(2), count_and_wait(3));
```




| ​  | `Ok(())` |

| ​  | } |

| 猜测输出 |

| --- |

| ![images/aside-icons/important.png](img/important.png) | 在翻到下一页之前，试着猜猜输出是什么。 |

![images/hline.png](img/hline.png)

程序将显示以下输出：

| ​  | Starting 1 |

| ​  | Returning 1 |

| ​  | Starting 2 |

| ​  | Returning 2 |

| ​  | Starting 3 |

| ​  | Returning 3 |

![images/hline.png](img/hline.png)

### 讨论

结果令人惊讶，因为 `join` 宏承诺并发运行三个 `count_and_wait` 实例，但输出显示任务是顺序运行的，这常常让 Rust 异步系统的新手感到意外。理解异步编程和线程编程之间的差异可以帮助你避免陷阱——并帮助你为程序选择正确的模型。

异步程序和多线程程序的运行方式不同，各有其优缺点。异步（基于 Future 的）任务与线程任务不同，它们需要一些注意才能确保并发运行。然而，完全可以在一个线程上运行异步程序。

图表展示了线程执行和异步执行之间的基本区别：

![images/AsyncIsntThreaded/ThreadedExecutionModel.png](img/ThreadedExecutionModel.png)![images/AsyncIsntThreaded/AsyncExecutionModel.png](img/AsyncExecutionModel.png)

在线程模型中，每个任务都在操作系统支持的完整线程内运行。线程独立于其他线程和进程进行调度。异步模型将任务存储在任务队列中，并运行它们，直到它们将控制权交还给执行程序。

让我们探讨几种并发运行这个示例的方法。

#### 原生线程

线程由操作系统进行抢占式调度。当线程挂起时，其他线程继续运行。这个示例的纯线程版本如下所示：

[async_threaded/src/main.rs](http://media.pragprog.com/titles/hwrustbrain/code/async_threaded/src/main.rs)

```rust
use std::thread;
use std::time::Duration;
fn count_and_wait(n: u64) -> u64 {
    println!("Starting {}", n);
    std::thread::sleep(Duration::from_millis(n * 100));
    println!("Returning {}", n);
    n
}

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let a = thread::spawn(|| count_and_wait(1));
    let b = thread::spawn(|| count_and_wait(2));
    let c = thread::spawn(|| count_and_wait(3));
    a.join().unwrap();
    b.join().unwrap();
    c.join().unwrap();
    Ok(())
}
```

该程序生成三个线程，它们各自并发运行。因为程序在每个线程上调用 `sleep` 并延迟执行，所以你几乎——除非你的计算机非常繁忙——肯定会看到以下输出：

| ​  | Starting 1 |

| ​  | Starting 2 |

| ​  | Starting 3 |

| ​  | Returning 1 |

| ​  | Returning 2 |

| ​  | Returning 3 |

线程提供了出色的并发性，但这是有代价的。线程拥有由操作系统维护的独立上下文。启动线程需要系统调用，如果你需要创建许多线程，这可能会很慢。不同的操作系统有不同的限制，但你能创建的线程数量有一个硬性限制——而且你的操作系统通常不是为同时调度数千个线程而设计的。原生线程语法也可能比等效的异步 `join` 或 `await` 调用更笨重。

线程在调用 `Thread::spawn` 时立即开始运行。然后线程运行——由操作系统调度——直到完成或收到终止信号。

#### 异步任务

异步任务是协作式调度的。操作系统不会介入以确保每个线程获得公平的执行时间分配。任务运行直到它们让出控制权。让出控制权会将控制权返回给执行器——负责维护异步环境的代码。任务在以下情况下让出控制权：

*   任务返回结果（错误消息或值）。

*   任务完成执行。

*   任务等待一个或多个其他任务。

*   任务显式调用 `yield_now`，挂起自身直到执行器恢复它。

正确使用时，基于异步任务的代码可以提供出色的性能。这对于 I/O 密集型程序尤其如此——即那些必须等待数据库、磁盘文件或其他进程完成的程序。轻量级任务向其他系统发送请求并等待结果。然后每个任务队列可以非常快速地继续处理请求，仅在请求的数据准备好时执行任务。

| 什么是执行器？ |

| --- |

| ![images/aside-icons/info.png](img/info.png) | Rust 的异步实现提供了构建异步环境所需的一切，但它只提供了实现执行器所需的功能。执行器负责跟踪生成的任务、执行它们，并提供诸如 `yield` 之类的服务。Tokio 是最受欢迎的执行器之一，提供了一个“开箱即用”的系统，包含大多数常见任务所需的功能。`std-async` 和 `futures` crate 也很受欢迎。如果你需要特定功能，你也可以编写自己的执行器。许多执行器将任务分配到一组线程中的队列，但它们不必如此。大多数执行器在每个线程上调度多个任务——称为 M:N 绿色线程——但异步设置可以完全是单线程的。其他平台也使用这种范式。NodeJS、Erlang/Elixir 和各种 .NET 系统提供类似的功能。 |

事实证明，异步任务只有在你遵守其规则并避免任何阻塞调用时才能提供出色的性能。阻塞调用会挂起进程执行，并在调用完成后恢复。此外，阻塞调用不会将控制权让回给执行器——调用 `Thread::sleep` 会挂起整个线程的执行，包括执行器。这就是为什么示例程序是串行运行的，即使 `join` 宏承诺了并发性。

对于常见的休眠任务，Tokio 提供了一个安全、非阻塞的调用，使任务暂停指定的时间。将 `count_and_wait` 函数中的 `Thread::sleep` 替换为以下代码：

```rust
tokio::time::sleep(Duration::from_millis(n*100)).await;
```

运行程序，你将看到与线程版本相同的输出，这意味着你的程序并发运行了。

#### 异步阻塞任务

有时，你需要阻塞执行；例如，当你有一个长时间运行的任务、需要与某个不提供异步友好代码包装器的硬件通信，或者必须使用另一个库时。`tokio` 为这些情况提供了一个不会阻塞执行管道的函数：

```rust
let blocking_task = tokio::spawn_blocking(|| {
    // 在这里做一些真正缓慢且阻塞的事情
});

// 运行任务
blocking_task.await.unwrap();
```

`spawn_blocking` 代码告诉 `tokio` 你的任务将阻塞，`tokio` 将在其自己的线程中生成它，挂起当前任务直到线程返回。你的任务在后台运行，你的执行器可以继续处理其他任务。请注意，阻塞任务仍然等待返回；当阻塞任务完成时，Tokio 将唤醒父任务。

#### 长时间运行的异步任务




有时，你需要在异步任务中执行一些繁重的计算。一个任务可以随时调用 `yield_now` 来暂停操作，让其他任务运行。当调度器返回到该任务时，它会从上次中断的地方继续执行。例如，看看这段代码：

```rust
async fn my_big_task() {
    for i in 0..1_000_000 {
        // Do something intensive with i
        tokio::task::yield_now();
    }
}
```

这个任务会在每次计算后将控制权交还给执行器，从而减少繁重计算带来的阻塞影响，而无需创建线程。

#### 选择线程或异步操作

`tokio` 和其他系统为常见的需要输入/输出的操作提供了异步版本。读写文件、连接数据库，甚至日志记录，都以执行器友好的格式提供。对于频繁需要等待其他系统的程序，基于任务的异步代码可以非常快速。Web 和其他服务器通常能从基于任务的结构中显著受益，并提供非常高的吞吐量。

线程更适合 CPU 密集型任务和必须阻塞的任务。线程有其自身的开销，但如果线程任务在 CPU 负载方面足够“繁重”，它们可以超越基于任务的异步系统。在嵌入式领域，或者编写性能关键代码时，你通常更倾向于使用线程，因为你可以控制它们的调度属性（并将它们固定到单个 CPU）——从而提供更多的执行时间保证。

> **Rayon：基于任务的线程**
>
> ![images/aside-icons/tip.png](img/tip.png) Rayon 是一个流行的 Rust crate，它实现了基于任务的线程。Rayon 创建一个线程池，这些线程空闲等待被分配工作。当你创建一个 Rayon 任务时，下一个可用的线程会执行它。该任务独立执行，当你进行阻塞调用时不会阻塞管道。Rayon 可以为 CPU 密集型任务提供两全其美的方案——基于任务的语法、更简单的管理和更低的开销。Rayon 表现非常出色，但在输入/输出密集型服务器任务上，它仍然经常被更传统的异步设置所超越。当然，你可以混合使用两者，但你必须注意工作线程池的大小，以确保你的执行器不会因 CPU 时间不足而饥饿。

### 延伸阅读

- Rust 中的异步编程：[`rust-lang.github.io/async-book/01_getting_started/01_chapter.html`](https://rust-lang.github.io/async-book/01_getting_started/01_chapter.html)
- Rust Futures：[`github.com/rust-lang/futures-rs`](https://github.com/rust-lang/futures-rs)
- Tokio：[`github.com/tokio-rs/tokio`](https://github.com/tokio-rs/tokio)
- Async-Std：[`github.com/async-rs/async-std`](https://github.com/async-rs/async-std)
- Rayon：[`github.com/rayon-rs/rayon`](https://github.com/rayon-rs/rayon)

## 谜题 20：你好，Bonjour

[hello_bonjour/src/main.rs](http://media.pragprog.com/titles/hwrustbrain/code/hello_bonjour/src/main.rs)

```rust
fn main() {
    let hello = || println!("Hello World");
    let hello = || println!("Bonjour le monde");
    hello();
}
```

> **猜测输出**
>
> ![images/aside-icons/important.png](img/important.png) 在翻到下一页之前，试着猜猜输出是什么。

![images/hline.png](img/hline.png)

程序将显示以下输出：

```
Bonjour le monde
```

![images/hline.png](img/hline.png)

### 讨论

在谜题 16 *双倍或全无* 中，你看到即使参数列表不同，也不能用同名函数覆盖函数。函数遮蔽规则不适用于闭包（有时也称为 lambda 函数）。

闭包实际上没有名称。保存闭包的变量是指向包含该函数的内存区域的指针。指向闭包的变量与其他变量遵循相同的遮蔽规则（谜题 13 *反转中子流的极性*）。函数名修饰不适用，因为闭包没有可以修饰的函数名；相反，它们是通过指向它们的变量来标识的。

你可以根据与变量相同的作用域规则，创建任意多个遮蔽的 lambda 函数。一旦你重新声明一个标识符以指向不同的闭包，原始变量将保持不可访问，直到——或者如果——新的声明离开活动作用域。

以这种方式遮蔽闭包定义并不是特别有用——它说明了闭包遵循变量而非函数遮蔽规则的事实。

与其创建一个闭包然后立即替换它，你可能更想选择一个来运行。你可以在编译时使用静态分发，或者在运行时使用动态分发来执行此选择。

#### 静态分发

静态分发允许你的程序在编译时做出行为决策。在 Rust 中实现静态分发的两种主要方法是条件编译和常量函数。让我们先看看条件编译。

**特性标志和条件编译**

Rust 支持广泛的条件编译系统。你可以更改程序在不同平台、不同编译器上的编译方式，甚至根据 shell 的环境变量进行响应。特性标志对于调整程序与不同系统的交互方式非常有用。Rust 还提供了特性标志，允许你自定义代码以满足最终用户的要求。

让我们通过向 `Cargo.toml` 文件添加一些特性标志来测试条件编译：

[hello_bonjour_static/Cargo.toml](http://media.pragprog.com/titles/hwrustbrain/code/hello_bonjour_static/Cargo.toml)

```toml
[package]
name = "hello_bonjour_static"
version = "0.1.0"
edition = "2018"

[features]
english = []
french = []

[dependencies]
```

接下来，我们修改代码，使每个 `hello` 的定义都取决于一个特性标志：

[hello_bonjour_static/src/main.rs](http://media.pragprog.com/titles/hwrustbrain/code/hello_bonjour_static/src/main.rs)

```rust
fn main() {
    #[cfg(feature = "english")]
    let hello = || println!("Hello World");
    #[cfg(feature = "french")]
    let hello = || println!("Bonjour le monde");
    hello();
}
```

如果你用 `cargo run` 运行程序，它将无法编译，因为没有定义 `hello` 函数。但是，你可以用 `cargo run --features english` 运行程序来获得英文问候，或者用 `cargo run --features french` 来获得法文问候。

**常量函数**

如果你在不断增长的、可以在常量函数（使用 `const fn`）内执行的代码子集中工作，你也可以使用这些函数来实现静态分发。这里有一个例子：

[hello_bonjour_const/src/main.rs](http://media.pragprog.com/titles/hwrustbrain/code/hello_bonjour_const/src/main.rs)

```rust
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

而在另一端，动态分派在程序运行时做出决策。让我们来看看。

### 动态分派

动态分派是一个花哨的计算机科学术语，意思是“使用匹配语句在运行时决定做什么”。以下是一个示例：

```rust
enum Language = { English, French };

let language = Language::English;

let hello = match language {
    Language::English => || println!("Hello World"),
    Language::French => || println!("Bonjour le monde"),
};
```

动态分派比编译时决策慢，但差距不大。在现代计算机上，简单的匹配语句非常快——更复杂的匹配语句可能会更慢，尤其是在它们出现在大循环内部时。请注意，闭包仍然像变量一样：你可以从匹配语句中返回完整的闭包。这是因为它们是变量，类型为 `Fn`（用于不可变函数）或 `FnMut`（可以修改捕获的变量）。当你需要自定义执行流程时，运行时选择闭包非常强大。

### 我应该何时使用动态分派与静态分派？

动态分派是一个很好的起点，但静态分派在以下情况下非常有用：

*   你需要保持程序尽可能小，排除在给定目标上不会使用的功能。

*   你想选择性地支持额外功能。例如，一个图形库可能需要一个 `wasm` 功能标志来启用 Web Assembly 支持。当你需要仅在针对特定环境时编译部分代码时，使用条件编译是必要的——针对其他目标编译时，WASM 特定的函数将不存在。条件编译还可以让你在编译为针对特定操作系统时改变程序的行为。

*   你想实现几种算法并测试哪一种最好。静态分派让你在编译时选择一种，而不会给你的基准测试增加额外成本。

> **本地化**
>
> 大型应用程序很少使用不同函数提供多种语言的文本。更常见的做法是在“语言文件”中定义应用程序中的所有文本，并加载程序配置文件中指定的适当语言。

### 延伸阅读

*   功能：[`doc.rust-lang.org/cargo/reference/features.html`](https://doc.rust-lang.org/cargo/reference/features.html)
*   常量函数：[`doc.rust-lang.org/reference/const_eval.html#const-functions`](https://doc.rust-lang.org/reference/const_eval.html#const-functions)
*   闭包：[`doc.rust-lang.org/book/ch13-01-closures.html`](https://doc.rust-lang.org/book/ch13-01-closures.html)

## 谜题 21：解开戈尔迪之结

[gordian_knot/src/main.rs](http://media.pragprog.com/titles/hwrustbrain/code/gordian_knot/src/main.rs)

```rust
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

> **猜测输出**
>
> 在翻到下一页之前，试着猜猜输出是什么。

程序将无法编译，并显示以下消息：

```
error[E0505]: cannot move out of `document` because it is borrowed
 --> gordian_knot\src\main.rs:14:13
```

### 讨论

这个示例无法编译并不令人惊讶；在结构体内部设置指向结构体其他部分的引用看起来就像代码异味。令人惊讶的是，编译器几乎执行到代码末尾才在倒数第二行标记错误。

#### 结构体引用

在结构体中存储引用是完全有效的，但你必须为结构体和引用都提供生命周期标注。在这个示例中，结构体本身指定了生命周期：`struct Parser<'a>`。并且结构体的生命周期与存储的引用相关联：`subtext : &'a str`。生命周期语法如下图所示：

![images/SelfReference/lifetime.png](img/lifetime.png)

将结构体生命周期与引用的生命周期连接起来有助于 Rust 提供生命周期保证。除非它包含的引用确定比结构体的生命周期更长，否则你无法实例化 `Parser` 类型的变量。生命周期标注帮助 Rust 的生命周期检查器帮助你。你不能无意中创建一个引用，销毁原始变量，然后错误地使用 `Parser` 变量；尝试使用过期的引用将产生编译错误。

但不要被误导——结构体中的生命周期和引用并不是问题的原因。那么自引用赋值呢？那可能是问题所在吗？让我们找出答案。

#### 自引用赋值

该示例将 `Parser` 结构体的一部分赋值给它自己的另一部分：

```rust
a.subtext = &a.body;
```

自引用赋值可能看起来可疑，但令人惊讶的是，代码是有效的，因此可以编译。该赋值没有违反 Rust 的任何内存安全规则：

*   存储对自身的引用不会违反生命周期规范。对结构体一部分的引用必须与结构体一样长。这里没有问题。

*   `body` 被不可变地借用，并且只借用了一次。没有违反借用检查器规则。

如果借用检查器和生命周期也不是问题，那么为什么这个示例无法编译？

#### 有效但不可变的结构体

一旦 `document` 被赋予自引用，它就处于一种不寻常的状态：它保持有效但无法修改。因此，以下 Rust 安全约束生效：

*   生命周期 `'a` 要求结构体的 `body` 成员保持有效。丢弃 `body` 将使 `subtext` 的生命周期保证失效。

*   借用检查器记住 `subtext` 不可变地借用了 `body`。任何尝试修改 `body` 的操作——包括更改或丢弃它——都会失败。

奇怪的是，Rust 允许你创建一个戈尔迪之结——一个看起来太难解决的复杂问题。`document` 是有效的，但使用它几乎总是无效的。当你将 `subtext` 赋值为指向 `body` 的引用（指针）——同一结构体内的引用——时，你创建了两个安全保证：

![images/SelfReference/SetupSelfReference.png](img/SetupSelfReference.png)

看似无害的语句 `let b = a` 触发了借用检查器违规。将 `document` 赋值给 `b` 触发了移动。存储 `document` 的内存被移动到 `b` 中。这算作一次修改，借用检查器拒绝让你执行移动，因为 `document.body` 被不可变地借用。即使在发布模式构建中移动也会失败——编译器几乎肯定会优化掉实际的内存复制/移动。借用检查违规发生是因为你的 `Parser` 正在从自身借用：

![images/SelfReference/AssignmentFail.png](img/AssignmentFail.png)

编辑 `document` 也非常困难。如果你尝试用 `document.body = "World".to_string()` 编辑 `document.body`，借用检查器会标记该编辑并阻止你这样做。你创建了一个可变的只读变量。



同样，要移除文档也非常困难。`std::mem::drop(document)` 也会因借用检查器错误而失败。Rust 尝试 `Drop` 该结构体会违反借用检查器的规则，因为该结构体已经被借用了。

那么，如何解开这个看似无解的结呢？

### 解开戈尔迪之结

解开戈尔迪之结的一种方法是将其置于自己的作用域中。以下代码可以编译通过：

```rust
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

因此，你可以在函数内部安全地使用自引用结构体。Rust 知道当整个结构体离开活动作用域时它会消失，并且会一次性地将其处理掉。

### 为什么使用自引用结构体？

如果你的结构体持有大量数据，存储对部分已存储数据的引用会非常有用。例如，一个解析器可能需要存储对其正在读取的源代码部分的引用。以下是一些建议，可在你需要这样做时提供帮助：

*   考虑将自引用系统提取为引用父变量的独立结构体。这种方案使得对象的删除变得明确：你可以随时安全地删除子对象，但 Rust 的生命周期保护仍然保证父对象必须比其子对象存活更久。

*   将自引用对象的使用限制在可以安全删除的短生命周期作用域内。

*   如果你引用的是索引数据，你可以存储你所引用的索引，而不是对被引用数据的直接引用/指针。

*   如果以上方法都失败了，使用引用计数（`Rc`）和弱指针来解开你的数据。^([[35]](#f_0035.xhtml_FOOTNOTE-35))

Rust 的借用检查和生命周期检查功能有时会为你的代码增加一点复杂性。这是一种权衡：一方面，创建危险代码非常困难。另一方面，有时你想执行一个安全操作，却不得不额外费些周折来向 Rust 证明你的操作是安全的。

### 延伸阅读

使用生命周期验证引用

[`doc.rust-lang.org/book/ch10-03-lifetime-syntax.html`](https://doc.rust-lang.org/book/ch10-03-lifetime-syntax.html)

引用与借用

[`web.mit.edu/rust-lang_v1.25/arch/amd64_ubuntu1404/share/doc/rust/html/book/first-edition/references-and-borrowing.html`](http://web.mit.edu/rust-lang_v1.25/arch/amd64_ubuntu1404/share/doc/rust/html/book/first-edition/references-and-borrowing.html)

## 谜题 22：等待戈多

[waiting_for_godot/Cargo.toml](http://media.pragprog.com/titles/hwrustbrain/code/waiting_for_godot/Cargo.toml)

```toml
[package]
name = "waiting_for_godot"
version = "0.1.0"
edition = "2018"

[dependencies]
tokio = { version = "1", features = ["full"] }
```

[waiting_for_godot/src/main.rs](http://media.pragprog.com/titles/hwrustbrain/code/waiting_for_godot/src/main.rs)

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

| 猜测输出 |
| --- |
| ![images/aside-icons/important.png](img/important.png) | 在翻到下一页之前，试着猜猜输出是什么。 |

![images/hline.png](img/hline.png)

该程序不会打印任何内容。

![images/hline.png](img/hline.png)

### 讨论

你在谜题 19 Tokio 中的无眠 中探索了异步任务调度，你了解到任务由程序的执行器执行，运行直到它们将控制权交还给任务队列。任务仅在返回值或错误、调用另一个异步任务、完成执行或调用 `yield_now` 时才会让出控制权。任务在调用时也不会立即开始执行。当你调用一个用 `async` 关键字修饰的函数时，它会返回一个 `Future`。^([[36]](#f_0035.xhtml_FOOTNOTE-36)) 调用一个 `async` 修饰的函数并不会执行该函数——相反，它会将其打包以供将来执行。

让我们看看异步函数的生命周期：

![images/AsyncWaiting/ExecutionFlow.png](img/ExecutionFlow.png)

执行一个 `async` 函数是一个两步过程。第一步创建一个未来执行的承诺。将这两个步骤分开，让你能够灵活地决定如何实际运行你的函数。

#### 异步 Future 的选择

当你调用一个用 `async` 关键字修饰的函数时，该函数不会自动开始执行。相反，它返回一个实现了 `Future` trait 的变量。^([[37]](#f_0035.xhtml_FOOTNOTE-37)) `Future` 是异步编程的主要构建块。当你创建一个 `Future` 时，你表明你的任务已经打包好并准备就绪。一旦你有了一个 `Future`，你可以：

*   调用 `spawn` 将任务添加到执行器的任务队列中，而不必等待结果。

*   `await` 任务的结果，将控制权让给其他任务，直到结果可用。

*   使用 `join` 宏同时执行多个任务并等待它们全部完成。

*   调用 `select` 执行多个任务，并在其中一个返回结果时继续执行。

让我们使用 `await` 来执行 `hello` 函数。

#### 执行 Hello

你可以通过告诉 `main` 函数 `await` 来自 `hello` 的结果，使程序打印 `Hello, World!`。为此，你需要将代码调整如下：

```rust
#[tokio::main]
pub async fn main() -> Result<(), Box<dyn std::error::Error>> {
    hello().await;
    Ok(())
}
```

`await` 指示 `tokio` 执行器挂起当前任务的执行，并开始执行 `hello`。当 `hello` 函数执行完毕后，它将控制权交还给 `main` 函数——然后 `main` 函数退出。经过此修改，程序将按你预期的方式运行，显示以下输出：

```
Hello, World!
```

| Clippy 的未来增强 |
| --- |
| ![images/aside-icons/info.png](img/info.png) | 创建一个 `Future` 却不执行它（通过生成任务或使用 `await` 关键字）是 Rust 异步编程新手常犯的错误。Rust 编译器会发出警告，提示你的函数除非被 `await` 或 `spawn`，否则将不会执行。 |

### 延伸阅读

Rust 中的异步编程

[`rust-lang.github.io/async-book/`](https://rust-lang.github.io/async-book/)

Rust Futures

[`doc.rust-lang.org/std/future/trait.Future.html`](https://doc.rust-lang.org/std/future/trait.Future.html)

揭秘 Rust 中的闭包、Futures 和 async-await - 第 3 部分：Async & Await

[`medium.com/@alistairisrael/demystifying-closures-futures-and-async-await-in-rust-part-3-async-await-9ed20eede7a4`](https://medium.com/@alistairisrael/demystifying-closures-futures-and-async-await-in-rust-part-3-async-await-9ed20eede7a4)

## 谜题 23：常量循环

[const_loop/src/main.rs](http://media.pragprog.com/titles/hwrustbrain/code/const_loop/src/main.rs)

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

| 猜测输出 |
| --- |




| ![images/aside-icons/important.png](img/important.png) | 在翻到下一页之前，请尝试猜测一下输出结果。 |

![images/hline.png](img/hline.png)

程序将无法编译，并显示以下错误信息：

| ​ | 'for' is not allowed in a 'const fn' |

![images/hline.png](img/hline.png)

### 讨论

将一个函数标记为 `const` 会导致该函数在编译时运行，而不是在运行时运行。当一个函数在编译时运行时，编译器会预先根据常量输入计算结果，这有助于加速你可能在后续需要的复杂计算。

假设你的程序需要大量的斐波那契数。如果没有 `const` 函数，你的程序将需要根据需要重新计算这些数字，而且可能不止一次。然而，通过使用 `const` 函数，你可以将这些数字作为常量值存储在程序中，从而显著提高程序的性能。

`const` 函数——一个相对较新的 Rust 特性——正逐渐变得更加强大。然而，在本书出版时，你不能在常量函数内部使用以下 Rust 特性：^([[38]](#f_0035.xhtml_FOOTNOTE-38))

*   浮点运算（你可以移动它们，但不能对它们进行操作）。

*   动态 trait 类型。

*   除 `Sized` 之外的参数上的泛型约束。

*   裸指针操作。

*   联合体（枚举）字段访问。

*   `transmute` 和类似的内存操作。

事实证明，`for` 循环属于不可用的类别，因为它们需要一个 `Range`——由于泛型约束的限制而被禁止。这导致示例代码无法编译。

不过，其他循环类型可以正常工作。例如，你可以使用 `while` 循环重写示例：

[const_loop_works/src/main.rs](http://media.pragprog.com/titles/hwrustbrain/code/const_loop_works/src/main.rs)

```rust
const fn fib(n: u128) -> u128 {
    let mut a = 1;
    let mut b = 1;
    let mut counter = 2;
    while counter < n {
        let tmp = a + b;
        a = b;
        b = tmp;
        counter += 1;
    }
    b
}

fn main() {
    for i in 0..5 {
        println!("Fib {} = {}", i, fib(i));
    }
}
```

随着时间的推移，Rust 正在添加越来越多的 `const fn` 支持，因为编译时环境正在扩展以支持它。

| 常量保证 |
| --- |
| ![images/aside-icons/info.png](img/info.png) | C++ 包含一个将函数标记为 `constexpr` 的机制。在 C++ 中，这并不保证函数在编译时运行——它只是建议如此。Rust 更加严格：常量函数必须在编译时运行，而不是在常规程序执行期间运行。这确保了你确切知道执行该函数所利用的资源：运行时零开销，代价是更长的编译时间。^([[39]](#f_0035.xhtml_FOOTNOTE-39))C++ `constexpr` 在推出时支持的功能非常有限，随着时间的推移才增加了可用的功能。Rust 正在遵循类似的轨迹。 |

### 使用常量函数

正如你刚刚了解到的，常量函数可以将部分计算负担转移到编译时，从而帮助加速程序的执行。以下是常量函数有用的几个场景：

*   程序经常依赖于具有有限输入集的复杂计算结果。通过使用 `const` 变量和函数，你可以构建所需结果的查找表，从而跳过在运行时执行这些计算的需要。

*   有时你的程序依赖于预先确定的数学计算，但展示计算过程有助于解释程序的功能。将该工作转移到编译时消除了执行计算的运行时性能损失——并且你仍然可以自由地在源代码中调整数学公式。

然而，请注意，常量函数对其可以使用的数据类型有一些严重的限制。一个替代方案是编写一个单独的程序来计算查找表，然后将结果复制并粘贴到 `const` 变量中。

### 延伸阅读

常量函数

[`doc.rust-lang.org/reference/const_eval.html#const-functions`](https://doc.rust-lang.org/reference/const_eval.html#const-functions)

| 谜题 24 | 范围之家 |

[morse_code/src/main.rs](http://media.pragprog.com/titles/hwrustbrain/code/morse_code/src/main.rs)

```rust
fn main() {
    .. .. ..;
}
```

| 猜测输出 |
| --- |
| ![images/aside-icons/important.png](img/important.png) | 在翻到下一页之前，请尝试猜测一下输出结果。 |

![images/hline.png](img/hline.png)

程序将编译并运行，但不会显示任何输出。

![images/hline.png](img/hline.png)

### 讨论

`..` 符号在 Rust 中有几种含义：

*   不带数字的 `..` 表示一个包含所有可用值的范围。

*   `1..3` 创建一个从 1 开始、到 2 结束的范围。

*   `1..` 创建一个从 1 开始并无限持续的范围。

*   `..10` 创建一个包含直到但不包括 10 的所有数字的范围。

*   用于索引类型时，`[..]` 创建一个 `RangeFull` 值。

*   在 `match` 或 `if let` 语句中，`MyOption(field, ..)` 会忽略所有你未明确命名的其他参数。

该示例是在累积范围表达式。没有提供任何范围，但语法在技术上仍然有效。该示例可以编译，但你几乎永远不需要它。

Rust 是在开放环境中开发的，并积累了大量可以编译但并无实际用处的表达式。Rust 语言仓库包含了一系列此类奇特用法。^([[40]](#f_0035.xhtml_FOOTNOTE-40)) 该仓库甚至包含一个将此示例推向极端的例子：

```rust
fn punch_card() -> impl std::fmt::Debug {
    ..=..=.. .. .. .. .. .. .. .. .. .. .. ..=.. ..
    ..=.. ..=.. .. .. .. .. .. .. .. .. ..=..=..=..
    ..=.. ..=.. ..=.. ..=.. .. ..=..=.. .. ..=.. ..
    ..=..=.. .. ..=.. ..=.. ..=.. .. .. .. ..=.. ..
    ..=.. ..=.. ..=.. ..=.. .. ..=.. .. .. ..=.. ..
    ..=.. ..=.. ..=.. ..=.. .. .. ..=.. .. ..=.. ..
    ..=.. ..=.. .. ..=..=.. ..=..=.. .. .. ..=.. ..
}
```

每种语言都积累了类似的、并非那么有用——但很有趣——的语法，它们能编译通过却让你感到惊讶。发现它们可能很有趣。

| 占位符 |
| --- |
| ![images/aside-icons/tip.png](img/tip.png) | 当我发现可以使用 `..` 作为函数体时，我非常想用它来表示占位符——即仍然需要编写的代码。Rust 有一个内置的解决方案：`todo!` 宏。^([[41]](#f_0035.xhtml_FOOTNOTE-41)) |

### 延伸阅读

Rust 奇特表达式

[`github.com/rust-lang/rust/blob/master/src/test/ui/weird-exprs.rs`](https://github.com/rust-lang/rust/blob/master/src/test/ui/weird-exprs.rs)

#### 脚注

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





## 参考文献

[KN19]

Steve Klabnik and Carol Nichols. *The Rust Programming Language (Covers Rust 2018).* No Starch Press, San Francisco, CA, 2019\. Steve Klabnik and Carol Nichols. *The Rust Programming Language (Covers Rust 2018)*. No Starch Press, San Francisco, CA, 2019.

[Wol21]

Herbert Wolverson. *Hands-on Rust*. The Pragmatic Bookshelf, Raleigh, NC, 2021.


我们希望你喜欢这本书，并且已经在思考接下来想学些什么。为了帮助你更容易地做出决定，我们为你准备了这份礼物。

现在就访问 [`pragprog.com`](https://pragprog.com)，使用优惠券代码 `BUYANOTHER2022`，在你购买下一本电子书时可节省 30%。在禁止或限制的地区，此优惠无效。此优惠不适用于《The Pragmatic Programmer》电子书的任何版本。

如果你想与世界分享你的专业知识，何不向我们提出一个写作想法？毕竟，我们许多最优秀的作者都是从像你一样的读者开始的。凭借 50%的版税、世界级的编辑服务以及你信赖的品牌，你没有任何损失。今天就访问 [`pragprog.com/become-an-author/`](https://pragprog.com/become-an-author/) 了解更多并开始吧。

我们感谢你持续的支持，并希望很快能再次收到你的消息！

The Pragmatic Bookshelf

![images/Coupon.png](img/Coupon.png)

## 你可能感兴趣的…

*选择封面以获取更多信息*

### Hands-on Rust

![](http://pragmaticprogrammer.com/titles/hwrust)

Rust 是一门令人兴奋的新编程语言，它结合了 C 语言的强大功能、内存安全、无畏并发和生产力提升——而学习它的最好方式莫过于制作游戏。本书的每一章都提供了从“Hello, World”到构建完整地牢探索游戏的动手实践项目。通过本书，你将学习到适用于其他引擎（包括 Unity 和 Unreal）的游戏开发技能。

Herbert Wolverson

(342 页) ISBN: 9781680508161 $47.95

### Programming WebAssembly with Rust

![](http://pragmaticprogrammer.com/titles/khrust)

WebAssembly 实现了 Web 技术长期以来的承诺：快速的代码、编译时类型安全、在浏览器、嵌入式设备或任何其他地方执行。Rust 在一门严格强制类型安全的语言中提供了 C 语言的强大功能。将这两种语言结合起来，你就能以前所未有的方式为 Web 编写代码！学习如何与 JavaScript 集成，在浏览器以外的平台上运行代码，并迈入物联网领域。探索构建跨平台应用程序的简便方法，无需牺牲性能，并改变你为 Web 编写代码的方式。

Kevin Hoffman

(238 页) ISBN: 9781680506365 $45.95

### Pandas Brain Teasers

![](http://pragmaticprogrammer.com/titles/d-pandas)




本书包含 25 个简短的程序，它们将挑战你对 Pandas 的理解。如同任何大型项目一样，Pandas 的开发者们不得不做出一些有时看似令人惊讶的设计决策。本书将这些特性作为教学契机。通过理解你知识中的盲区，你将能提升自己的技能。其中一些谜题源于作者将错误引入生产环境的经历，另一些则来自他人的类似经历。谜题和难题很有趣，学习如何解决它们可以教你避免编程错误，甚至可能让你给同事和未来的雇主留下深刻印象。

Miki Tebeka

(110 页) ISBN: 9781680509014 $18.95

### Go 脑筋急转弯

![](http://pragmaticprogrammer.com/titles/d-gobrain)

本书包含 25 个简短的程序，它们将挑战你对 Go 的理解。如同任何大型项目一样，Go 的开发者们不得不做出一些有时看似令人惊讶的设计决策。本书将这些特性作为教学契机。通过理解你知识中的盲区，你将能提升自己的技能。其中一些谜题源于作者将错误引入生产环境的经历，另一些则来自他人的类似经历。谜题和难题很有趣，学习如何解决它们可以教你避免编程错误，甚至可能让你给同事和未来的雇主留下深刻印象。

Miki Tebeka

(110 页) ISBN: 9781680508994 $18.95

### Python 脑筋急转弯

![](http://pragmaticprogrammer.com/titles/d-pybrain)

我们极客热爱谜题并乐于解决它们。Python 编程语言很简单，但像所有其他语言一样，它也有其特性。本书通过 30 个简单的 Python 程序，将这些特性作为教学契机，挑战你对 Python 的理解。这些谜题将帮助你避免错误，发现知识盲区，并提升你的技能。用这些谜题给你的同事留下深刻印象，或者只是在那些无聊的会议上打发时间。谜题很有趣！

Miki Tebeka

(116 页) ISBN: 9781680509007 $18.95

### 实用编程（第三版）

![](http://pragmaticprogrammer.com/titles/gwpy3)

这本畅销编程入门书籍的新版经过数万名学生的课堂检验，适合任何想要理解计算机科学的人。学习设计、算法、测试和调试。探索使用 Python 3.6（一种在数百万设备中使用的语言）的编程基础。编写程序来解决现实世界的问题，并掌握产出高质量代码所需的一切。本版已更新，以使用 Python 3.6 中的新语言特性。

Paul Gries, Jennifer Campbell, Jason Montojo

(410 页) ISBN: 9781680502688 $49.95

### Kotlin 与 Android 开发（含 Jetpack）

![](http://pragmaticprogrammer.com/titles/mfjetpack)

开始使用 Kotlin 和 Jetpack 提供的丰富工具、库和最佳实践，以现代方式构建原生 Android 应用。学习如何使用 Fragments 创建高效、健壮的视图，并通过 ViewModels 在视图之间共享数据。使用 Room 快速持久化有价值的数据，并利用 Kotlin 避免 NullPointerExceptions 和 Java 冗长的表达式。你甚至可以使用 Kotlin 协程优雅地处理异步 Web 服务调用。通过遵循详细的、分步的说明构建两个功能齐全的应用程序，你将实现所有这些以及更多功能。

Michael Fazio

(444 页) ISBN: 9781680508154 $49.95

### 使用 Tailwind 的现代 CSS

![](http://pragmaticprogrammer.com/titles/tailwind)

Tailwind CSS 是一个令人兴奋的新 CSS 框架，它允许你通过组合简单的实用工具类来设计网站，从而创建复杂的效果。使用 Tailwind，你可以设置文本样式、在页面上移动元素、设计复杂的页面布局，并使你的设计适应从手机到宽屏显示器的各种设备。通过本书，你将学习如何利用 Tailwind 的灵活性和一致性，从排版的最小细节到网站的整体设计。

Noel Rappin

(90 页) ISBN: 9781680508185 $26.95

* * *
