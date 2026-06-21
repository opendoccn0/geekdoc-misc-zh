 
 ![](img/Image00036.jpg)

# Rust 与 Python 编程基础

## 面向零基础初学者

### 作者：Tam Sel

- Rust 编程语言
- Rust 安装
- 第一个 Rust 程序
- 'If' 语句
- "if-else"
- 使用 - "if in a let" - 语句
- 循环
- While 循环
- For 循环
- Rust 所有权
- Rust - 引用与借用
- Rust 中的切片
- 更新语法
- 方法语法
- Rust 枚举
- Match 运算符
- Python 简介
- Python 特性
- 安装 pip
- 执行第一个程序
- Python 关键字
- Python 内置关键字
- Python 中的注释
- Python 中的块注释
- 创建多行注释
- Python 数值类型
- 变量与数据类型
- 确定 Python 变量的类型
- Python 算术运算符
- Python 身份运算符
- Python 中的成员运算符
- Python 中自增运算符的行为
- 逻辑与按位 NOT 运算符
- 字符串上的逻辑运算符
- if else 条件运算符

---

## 零基础 Rust 入门

### 作者：Tam Sel

# Rust 编程语言

我们的 Rust 编程语言详解面向初学者和专家。Rust 编程语言旨在提升内存安全性，目前仍在持续开发中。

## 什么是 Rust？

- Rust 是一种系统编程语言，由 Mozilla 员工 **Graydon Hoare** 于 2006 年创建。他表示，这种语言"安全、并发且实用"，支持函数式和命令式编程范式。
- Rust 的语法与 **C++** 编程语言相似。
- Rust 是免费的开源软件，这意味着任何人都可以免费使用它，源代码公开发布，以便他人改进产品设计。
- 在 2016 年、2017 年和 2018 年的 Stack Overflow 开发者调查中，Rust 被评为"最受喜爱的编程语言"之一。
- 没有 `calloc` 或 `malloc` 风格的内存管理。Rust 在内部负责内存管理。

## Rust 适用于

让我们来看看：

- **开发团队**：对于"开发团队"来说，Rust 证明非常实用。底层编程代码存在缺陷，需要测试人员彻底测试。然而，在 Rust 的情况下，如果代码包含缺陷，编译器会拒绝编译。通过与编译器并行工作，开发者可以专注于程序的逻辑，而不是缺陷。
- **学生**：许多人可以使用 Rust 学习如何构建操作系统。Rust 团队正努力使系统原理对非程序员更加友好，特别是那些刚入门的新手。
- **企业**：无论大型企业还是小型公司，都使用 Rust 来完成各种任务。这些任务包括命令行工具、Web 服务、DevOps 工具、嵌入式设备、音视频分析与转码、加密货币、生物信息学、搜索引擎、物联网应用、机器学习，甚至 Firefox 网页浏览器的大部分内容。
- **开源开发者**：Rust 是一种开源语言，这意味着源代码可自由获取。因此，他们可以使用源代码来改进 Rust 的设计。

## Rust 的特性

Rust 是一种系统编程语言。Rust 具有以下特性：

1. 零成本抽象
2. 错误信息
3. 移动语义
4. 无数据竞争的线程
5. 模式匹配
6. 保证内存安全
7. 高效的 C 绑定
8. 安全的内存空间分配
9. 最小化时间

### 1. 零成本抽象

我们可以在 Rust 编程中添加抽象，而不会损害其运行时性能。它提高了代码的清晰度和质量，同时不牺牲运行时效率。

### 2. 错误信息

与 GCC 相比，C++ 编程中的错误信息有了很大改进。Rust 在清晰度方面更进一步。在我们的程序中，错误信息以（格式化、颜色）形式呈现，还会提示拼写错误。

### 3. 类型推断

Rust 具有**类型推断**特性，这意味着它能自动检测表达式的类型。

### 4. 移动语义

当源对象是临时对象时，Rust 提供了这一功能，允许用移动操作替代复制操作。

### 5. 无数据竞争的线程

当两个或多个线程同时访问同一内存地址时，就会发生数据竞争。由于 Rust 中的所有权机制，线程可以在没有数据竞争的情况下运行。所有权机制只将不同对象的所有者发送到不同的线程，两个线程永远无法拥有对同一变量的写入权限。

### 6. 模式匹配

Rust 提供了**模式匹配**功能。Rust 中的模式匹配将模式与 `match` 表达式结合使用，为程序员提供更多对程序控制流的控制。以下是一些模式组合：

- 字面量
- 数组、枚举、结构体或元组
- 变量
- 通配符
- 占位符

### 7. 保证内存安全

Rust 使用**所有权**概念来确保内存安全。所有权是 C 的内存控制与 Java 的垃圾回收之间的折中方案。在 Rust 程序中，变量拥有内存空间，该空间被其他变量临时借用。这使得 Rust 能够在编译时提供内存安全，而无需依赖垃圾回收器。

### 8. 高效的 C 绑定

Rust 中"高效的 C 绑定"特性意味着 Rust 语言可以与 C 语言通信，就像它与自身通信一样。Rust 提供了"外部函数接口"来与 C API 交互，同时利用其所有权结构确保内存安全。

### 9. 安全的内存空间分配

Rust 中的内存管理是手动的，这意味着程序员对内存的分配和释放位置及时间有明确的控制权。在 C 中，我们使用 `malloc` 函数分配内存，然后对其进行初始化，而 Rust 拒绝用单个 `~` 运算符同时完成这两项操作。该运算符返回指向 int 的智能指针。智能指针是一种决定对象何时释放的值类型。智能指针之所以"智能"，是因为它们不仅能跟踪对象的位置，还能清理对象。

# Rust 安装

安装 Rust 是第一步。首先，使用 `rustup` 下载 Rust，这是一个命令行工具，用于管理所有 Rust 版本及相关工具。

## Rust 安装 - Windows

- 要在 Windows 上安装 Rust，请访问 `https://www.rust-lang.org/install.html` 并按照说明操作。按照所有说明操作后，Rust 将被安装，并出现以下屏幕：

![Image 1.jpg](img/Image00000.jpg)

- 安装后，Rust 的 PATH 变量会自动添加到您的系统 PATH 中。


 
打开命令提示符后，运行以下命令：

```
$ rustc --version
```

运行此命令后，你应该能看到版本号、提交哈希和提交日期。

如果看到上述信息，说明 Rust 已成功安装。恭喜！！！

![Image 2.jpg](img/Image00001.jpg)

## Rust 安装 - Linux 或 macOS

如果你使用的是 Linux 或 macOS，请打开终端并输入以下命令：

```
$ curl https://sh.rustup.rs -sSf | sh
```

上述程序会下载一个脚本并启动 `rustup` 工具的安装。这将把 Rust 更新到最新版本。如果安装成功，将出现以下消息：

```
Rust installed now.
```

下次登录后，此安装会自动将 Rust 添加到你的系统路径中。如果你希望立即启动 Rust 而无需重启终端，请在 shell 中输入以下命令，手动将路径添加到你的系统 `PATH`：

```
$ source $HOME/.cargo/env
```

安装后需要一个链接器。当你尝试启动 Rust 应用程序时，会出现错误"a linker could not execute"。这意味着你的机器上没有安装链接器。C 编译器总能找到正确的编译器。在你的计算机上安装一个 C 编译器。此外，一些 Rust 包依赖 C 代码，因此需要一个 C 编译器。

### 更新与卸载

**更新：** 使用 `rustup` 安装 Rust 后，你应该更新到最新版本。要更新到最新版本，请使用以下命令：

```
$ rustup update
```

**卸载：** 如果你希望卸载 Rust，请使用 shell 执行以下命令：

```
$ rustup self uninstall
```

# 第一个 Rust 程序

让我们用 Rust 编程语言编写一个简单的程序。现在打开记事本文件并输入以下代码：

```
fn main()
{
    println!("Hello, world!");
}
```

**输出：**

```
Hello, world!
```

`main()`：在每个 Rust 可执行代码中，`main()` 函数始终是第一个代码。花括号用于封装 `main()` 函数。`main()` 函数不接受任何参数，也不返回任何结果。

`println!`：它是用 Rust 编写的宏。如果调用的是方法，则不含 `!`。

`"Hello World"`：它是一个字符串，作为参数传递给 `println!`，并打印到控制台。

## 创建、编译和运行程序的步骤

1. 打开记事本文件并在其中输入代码。
2. 文件应以 `.rs` 扩展名保存。

![Image 3.jpg](img/Image00002.jpg)

3. 打开命令提示符
4. 设置目录路径。假设项目在 D 盘。

![Image 4.jpg](img/Image00003.jpg)

5. 使用 `rustc` 命令编译上述程序。

![Image 5.jpg](img/Image00004.jpg)

6. 最后，使用 `filename.exe` 命令执行程序。

![Image 6.jpg](img/Image00005.jpg)

# 'If' 语句

`if` 语句检查条件是否为真。如果条件为真，则执行 `if` 块；否则，控制跳过 `if` 块。

表示 `if` 块的不同方式：

- `if` 块
- `if-else` 块
- `if else-if` 阶梯
- 嵌套 `if`

## `if` 的语法：

```
if condition
{
    //block statements;
}
```

如果上述语法中的条件为真，则执行块语句；否则跳过该块。

`if` 语句的流程图

![Image 7.jpg](img/Image00006.jpg)

### 例如：

让我们来看一个 `if` 语句的示例。

```
fn main()
{
    let a=1;
    if a==1
    {
        println!("a is equal to 1");
    }
}
```

**输出：**

```
a is equal to 1
```

在此示例中，`a` 的值为 `1`。由于 `if` 条件为真，作为参数传递给 `println!` 的字符串被打印到控制台。

# "if-else"

如果条件为真，则执行 `if` 块，并跳过 `otherwise` 块内的语句。如果条件为假，则执行 `else` 块而不是 `if` 块，并跳过其中的语句。

## "if-else" 的语法

```
if condition
{
    //block statements
}
else
{
    //block statements
}
```

"if-else" 的流程图

![Image 8.jpg](img/Image00007.jpg)

让我们来看一个简单的 `if-else` 语句。

```
fn main()
{
    let a=3;
    let b=4;
    if a>b
    {
        println!("a is greater than b");
    }
    else
    {
        println!("a is smaller than b");
    }
}
```

**输出：**

```
a is smaller than b
```

在此示例中，`a` 的值等于 `3`，且 `a` 的值小于 `b` 的值。因此，执行 else 块，并在屏幕上显示消息"a is smaller than b"。

## else-if

当你希望验证多个条件时，使用 `else-if` 表达式。

### else-if 的语法

```
if condition 1
{
    //block statements
}
else if condition 2
{
    //block statements
}
.
.
else{
    //block statements
}
```

在上述语法中，Rust 执行第一个真条件的块，一旦找到第一个真条件，就不再执行其余的块。

流程图 - "else if"

![Image 9.jpg](img/Image00008.jpg)

让我们来看一个 `else-if` 语句的示例。

```
fn main()
{
    let num= -5;
    if num>0
    {
        println!("number is greater than 0");
    }
    else if num<0
    {
        println!("number is less than 0 ");
    }
    else
    {
        println!("number is not equal to 0");
    }
}
```

**输出：**

```
number is less than 0
```

在此示例中，`num` 的值为 `-5`，且 `num` 小于 `0`。因此，执行 `if` 块。

## 嵌套 if-else

嵌套 `if-else` 定义为包含在另一个 `if` 或 `else` 块主体内的 `if-else` 语句。

### 语法 - 嵌套 if-else

```
if condition 1
{
    // block statements
    if condition 2
    {
        //block statements
    }
    else
    {
        //block statements
    }
}
else
{
    //block statements
}
```

让我们来看一个简单的嵌套 `if-else` 示例。

```
fn main()
{
    let a=5;
    let b=6;
    if a!=b
    {
        if a>b
        {
            println!("a is greater than b");
        }
        else
        {
            println!("a is less than b");
        }
    }
    else
HARDCODED
    {
        println!("a is equal to b");
    }
}
```

**输出：**

```
a is less than b
```

在此示例中，`a` 的值不等于 `b` 的值。因此，控制被包含在 `if` 块内，且 `a` 小于 `b`。因此，执行包含在 `if` 块内的 `else` 块。

# 使用 - "let 中的 if" - 语句

在 `let` 语句的右侧，使用 `if` 表达式，并将 `if` 表达式的值赋给 `let` 语句。

### 语法 - 'let 中的 if'

```
Let variable_name= if condition{
    //code blocks
}
else{
    //code block
}
```

在上述语法中，如果条件为真，则将 `if` 表达式的值赋给变量；如果条件为假，则将 `else` 表达式的值赋给变量。

![Image 10.jpg](img/Image00009.jpg)

### 示例 1

简单示例。

```
fn main()
{
    let a=if true
    {
        1
    }
    else
    {
        2
    };
    println!("value of a is: {}", a);
}
```

**输出：**

```
value of a is: 1
```

在此示例中，条件为真。因此，`if` 表达式的值被 `a` 变量绑定。现在我们有一个由一组成的值。

让我们来看另一个简单示例

```
fn main()
{
    let b=if false
    {
        9
    }
    else
    {
        "Rustlang"
    };
}
```


 
 ```markdown
12. `println!("value of a is: {}", a);`

输出：

发生了一些错误：E0308

此示例中的 `if` 代码块计算结果为整数值，而 `otherwise` 部分计算结果为字符串值。因此，该程序会生成错误，因为两个代码块包含不同类型的值。

# 循环

如果我们想要多次执行语句块，那么循环的概念就派上用场了。如果我们希望多次运行语句块，循环的概念就派上用场了。循环会运行循环体内的代码，直到到达末尾，然后从开头重新开始。

Rust 中有三种类型的循环：

* `loop`
* `for` 循环
* `while` 循环

## `loop`

`loop` 没有任何条件。它是一个关键字，告诉 Rust 持续执行同一代码块，直到你显式终止循环。

### `loop` 的语法

```
loop {
    // 代码块语句
}
```

在上述语法中，代码块语句会无限次运行。

循环流程图：

![Image 11.jpg](img/Image00010.jpg)

让我们看一个简单的无限循环示例。

```
fn main()
{
    loop
    {
        println!("Hello Rustlang");
    }
}
```

输出：

Hello Rustlang

Hello Rustlang

Hello Rustlang

Hello Rustlang

.

.

.

无限次

在这种情况下，`"Hello Rustlang"` 会一遍又一遍地打印，直到我们手动中断循环。在大多数情况下，使用 `"ctrl+c"` 命令来退出循环。

## 从循环中终止

要退出循环，请使用 `break` 关键字。如果未提供 `break` 关键字，循环将无限期运行。

简单示例

```
fn main()
{
    let mut i=1;
    loop
    {
        println!("Hello Rustlang");
        if i==7
        {
            break;
        }
        i+=1;
    }
}
```

输出：

Hello Rustlang

Hello Rustlang

Hello Rustlang

Hello Rustlang

Hello Rustlang

Hello Rustlang




 
栈内存是一种组织良好的内存类型。由于其访问内存的方式，它比堆内存更快。

如果数据的大小在编译时未知，则内容存储在堆内存中。

堆内存：堆内存是一种组织良好的内存类型。

操作系统返回一个指向堆内存中空位置的指针。这被称为"在堆上分配"。

数据在栈内存中总是按顺序插入，并按相反顺序删除。

它遵循"后进先出"的概念，这意味着最后插入的数据总是最先被删除。

栈内存是一种组织良好的内存类型。由于其访问内存的方式，它比堆内存更快。

如果数据的大小在编译时未知，则内容存储在堆内存中。

![Image 15.jpg](img/Image00014.jpg)

指针存储在栈中，而内容存储在堆中。

## 简单示例

```rust
fn main()
{
  let v1=vec![1, 2, 3];
  let v2=v1;
}
```

### 步骤 1

在程序的第一个语句中，向量 `v1` 与数字 `1`、`2` 和 `3` 绑定。

一个向量由三部分组成：指向内存中存储数据的内存指针、向量的长度和向量的容量。

如下所示，这些组件存储在栈中，而数据保存在堆内存中：

![Image 16.jpg](img/Image00015.jpg)

### 步骤 2

在程序的第二个语句中，`v1` 向量被赋值给向量 `v2`。

我们将引用、长度和容量复制到栈中，但不将内容复制到堆内存。让我们看看内存是如何表示的：![Image 17.jpg](img/Image00016.jpg)

### 然而，这种表示形式可能存在问题。

当 `v1` 和 `v2` 都退出作用域时，它们都会尝试释放内存。

这导致了双重释放内存的情况，从而导致内存损坏。

### 步骤 3

为了确保内存安全，Rust 避免了步骤 2 的情况。

Rust 判定 `v1` 向量不再有效，并且不复制已分配的内存。

因此，没有必要释放 `v1` 的内存，因为 `v1` 已经退出作用域。

![Image 18.jpg](img/Image00017.jpg)

## Copy Trait 的使用

Copy trait 是一种特殊的注解，应用于存储在栈上的类型，例如整数。如果类型具有 Copy trait，则即使在赋值操作后，旧变量仍然可以使用。

## 所有权与函数

当变量传递给函数时，所有权会转移给被调用函数的变量。传递值与给变量赋值的语义相同。

让我们看一个例子来帮助理解：

```rust
fn main()
{
  let s=String::from("Rustlang");
  take_ownership(s);
  let ch='a';
  moves_copy(ch);
  println!("{}",ch);
}

fn take_ownership(str:String)
{
  println!("{}",str);
}

fn moves_copy(c:char)
{
  println!("{}",c);
}
```

输出：

```
Rustlang
a
a
```

在上面的例子中，字符串 `s` 与值 `"Rustlang"` 绑定，`s` 变量的所有权通过 `take_ownership()` 函数转移给变量 `str`。

`ch` 变量的所有权通过 `moves_copy()` 函数转移给变量 `c`，`c` 与值 `'a'` 绑定。

因为 `ch` 变量的类型是 "copy" trait，所以它也可以在之后使用。

## 返回值与作用域

当你从函数返回值时，你也在转移所有权。考虑以下示例：

```rust
fn main()
{
  let x= gives_ownership();
  println!("value of x is {}",x);
}

fn gives_ownership()->u32
{
  let y= 100;
  y
}
```

输出：

```
value of x is 100
```

`gives_ownership()` 函数返回 `y` 的值，在这种情况下是 `100`，`y` 变量的所有权转移给 `x` 变量。

# Rust - 引用与借用

引用是作为参数传递给函数的地址。借用就像借东西一样，用完后归还。借用和引用是互斥的，这意味着当引用被放弃时，借用也随之终止。

## 为什么需要借用？

借用概念的使用基于以下原因：

- 借用允许对单一资源的多个引用，同时保持"单一所有者"的要求。
- 在 C 中，引用类似于指针。
- 对象就是引用。有两种类型的引用：可变引用和不可变引用。不可变引用被复制，而可变引用被移动。

让我们看一个例子来了解它是如何工作的。

```rust
fn main()
{
  let str=String::from("Rustlang");
  let len=calculate_length(&str);
  println!("length of the string {}",len);
}

fn calculate_length(s:&String)->usize
{
  s.len()
}
```

输出：

```
length of the string 10
```

在上面的例子中，`calculate_length()` 函数有一个对字符串 `str` 的引用作为参数，但它不拥有该字符串的所有权。

```rust
let str=String::from("Rustlang");
let len=calculate_length(&str);
```

在上面的例子中，`&str` 是对变量 `str` 的引用，但它不拥有它。因此，即使引用超出作用域，它所引用的值也不会丢失。

```rust
fn calculate_length(s:&String)->usize
  s.len()
```

在上述情况下，变量 `s` 在控制返回到 `main()` 函数之前都是有效的。当变量作为引用而不是实际值传递给函数时，我们不需要返回值来重新获得所有权。

让我们看看是否可以修改借用的值。

```rust
fn main()
{
  let x= 1;
  value_changed(&x)
}

fn value_changed(y:&i32)
{
  *y= 9;
}
```

以下是输出

![Image 19.jpg](img/Image00018.jpg)

因为 `&x` 是不可变引用，所以在上面的情况下会抛出错误。因此，我们无法修改 `y` 的值。

## 可变引用

使用可变引用，我们可以解决上述问题。可变引用是指可以被修改的引用。让我们看一个例子来了解它是如何工作的。

```rust
fn main()
{
  let mut x= 1;
  value_changed(&mut x);
  println!("After modifying, the value of x is {}",x);
}

fn value_changed(y:&mut i32)
{
  *y= 9;
}
```

输出：

```
After modifying, the value of x is 9
```

在上面的例子中，我们创建了一个可变引用 `&mut x`，该引用由 `&i32` 类型的变量 `y` 指向。我们现在可以修改 `y` 变量所引用的值。我们给它赋值为 `9`，即 `*y=9`。因此，`x` 的值变为 `9`，因为两个变量指向同一个内存地址。

## 可变引用的限制

在给定作用域内，我们只能对一段数据有一个可变引用。

例如：

```rust
let mut str=String::from("Rustlang");
let a= &mut str;
let b= &mut str;
```

在上述情况下，编译器会抛出错误，因为它包含两个可变引用，这在 Rust 语言中是不允许的。

如果我们的应用程序中有一个不可变引用，那么我们就不能有一个可变引用。

例如：

```rust
let mut str=String::from("Rustlang");
let a= &str;
let b=&str;
let c=&mut str;
```

在上述情况下，编译器会抛出错误，因为我们在拥有不可变引用的同时不能拥有可变引用。

# Rust 中的 Slice

Slice 是一种不被任何人拥有的数据类型。

Slice 引用的是连续的内存分配，而不是引用整个集合。

它允许你以安全高效的方式访问数组，而无需复制它。


 
切片是从现有变量派生而来的，而不是从头构建的。

切片的长度决定了它是否可变。切片的行为与数组类似。

## 字符串切片

字符串切片是字符串的一部分。以下是切片的示例：

```
let str = String::from("Rustlang tutorial");
let Rustlang = &str[0..10];
let tutorial = &str[11, 18];
```

与其获取完整的字符串，我们更想获取其中的一部分。

`[start..end]` 语法表示一个范围，从开头开始，到结尾结束。

因此，我们可以通过在大括号内定义范围来创建切片，例如 `[start..end]`，其中 `start` 定义元素的起始位置，`end` 比切片的结束位置大一个位置。

如果我们希望包含字符串的末尾，必须使用 `..=` 而不是 `..`。

```
let str = String::from("Rustlang tutorial");
let Rustlang = &str[0..=9];
let tutorial = &str[11..=18];
```

图示表示：

![Image 20.jpg](img/Image00019.jpg)

如果你想从零开始索引，我们也可以省略初始索引。它看起来如下：

```
let str = String::from("hello world");
let hello = &str[0..5];
let hello = &str[..5];
```

如果你想从零开始索引，我们也可以省略第一个索引。以下情况看起来是这样：

```
let str = String::from("hello world");
let hello = &str[6..len];
let world = &str[6..];
```

让我们看一个简单的例子

```
fn main()
let str = String::from("Rustlang tutorial");
let Rustlang = &str[..=9];
println!("first word of the given string is {}", Rustlang);
```

输出：

```
first word of the given string is Rustlang
```

## 字符串切片是字面量

字符串字面量仅被视为字符串切片，因为它们存储在二进制中。让我们看看：

```
let str = "Hello Rustlang";
```

`&str` 是 `str` 的类型。它是一个指向特定二进制点的切片。`&str` 是不可变引用，字符串字面量也是不可变的。

## 字符串切片作为参数

如果我们有一个字符串切片，可以直接传递它。

为了使 API 更广泛和有用，同时不失去其功能，我们将字符串切片作为参数传递给方法，而不是引用。

```
fn main()
{
let str = String::from("Computer Science");
let first_word = first_word(&str[..]); //first_word 函数查找字符串的第一个单词。
let s = "Computer Science"; // 字符串字面量
let first_word = first_word(&s[..]); // first_word 函数查找字符串的第一个单词。
let first_word = first_word(s); // 字符串切片与字符串字面量相同。因此，也可以这样写。
}
```

## 其他切片

切片可用于处理数组。

它们的行为与字符串切片相同。

切片的类型是 `[&i32]`。它们的工作方式与字符串切片相同，第一个元素是引用，第二个是长度。

考虑一个数组：

```
let arr = [100, 200, 300, 400, 500]; // 数组初始化
let a = &arr[1..=3]; // 获取第二、第三和第四个元素
```

让我们看一个简单的例子。

```
fn main()
let arr = [100, 200, 300, 400, 500, 600];
let mut i = 0;
let a = &arr[1..=3];
let len = a.len();
println!("Elements of 'a' array:");
while i < len
{
println!("{}", a[i]);
i = i + 1;
}
}
```

输出：

```
Elements of 'a' array:
200
300
400
```

## 什么是结构体？

结构体是一种由用户指定的数据类型，由各种数据类型的变量组成。

xyz

`struct` 关键字用于结构体名称之前来定义它。

大括号括起结构体成员。

结构体成员在大括号内用其名称和类型定义，结构体成员也称为字段。

### 结构体的语法

```
struct Student
{
member-variable1;
member-variable2;
.
.
}
```

在上面的语法中，关键字 `struct` 用于定义结构体。结构体由各种不同类型的变量组成。

### 如何声明结构体的实例

```
let user = Student{
// key:value pairs;
}
```

在上面的语句中，`user` 是 `Student` 结构体的一个实例。

结构体名称后跟大括号来定义它。

大括号包含键值对，键表示字段名称，值表示要存储在键字段中的数据。

让我们创建一个员工结构体：

```
struct Employee{
employee_name: String,
employee_id: u64,
employee_profile: String,
active: bool,
}
```

员工结构体的示例如下：

```
let employee = Employee{
employee_name: String::from("Akshay Gupta"),
employee_id: 12,
employee_profile: String::from("Computer Engineer"),
active: true,
};
```

### 如何访问特定的结构体成员变量？

可以使用点符号访问结构体的单个成员变量。

如果我们想访问 `Employee` 结构体中的员工姓名变量，可以这样做：

```
employee.employee_name;
let mut employee = Employee{
employee_name: String::from("William"),
employee_id: 12,
employee_profile: String::from("Computer Engineer"),
active: true,
};
employee.employee_name = String::from("John");
```

在函数体内创建实例：

```
fn create_employee(name: String, profile: String)
{
Employee{
employee_name: name,
employee_id: 12,
employee_profile: profile,
active: true,
}
}
```

在上面的示例中，`Employee` 结构体在函数体内隐式形成。

函数 `create_employee()` 使用指定的姓名和职位创建 `Employee` 结构体的一个实例。

当函数的参数和字段具有相同名称时，使用字段初始化简写。

当变量和字段都具有相同名称时，Rust 允许你使用字段初始化简写。

不需要重复字段和变量。

```
fn create_employee(employee_name: String, employee_profile: String)
{
Employee{
employee_name,
employee_id: 12,
employee_profile,
active: true,
}
}
```

在上面的示例中，参数和字段的名称相同。因此，不需要


 
 `..` 语法表示剩余的字段未被显式设置，且与当前实例中的字段具有相同的值。

让我们看一个简单的结构体示例：

```
struct Triangle
{
    base:f64,
    height:f64,
}

fn main()
{
    let triangle= Triangle{base: 20.0 ,height: 30.0 };
    print!("Area of a right angled triangle is {}", area(&triangle));
}

fn area(t:&Triangle)->f64
{
    0.5 * t.base * t.height
}
```

输出：

```
Area of a right angled triangle is 300
```

在上面的示例中，建立了三角形的结构体，它包含两个变量，即直角三角形的`base`（底边）和`height`（高）。

在`main()`方法中，生成了一个`Triangle`实例。

# 方法语法

方法与函数类似，它们以`fn`关键字开头，后跟函数名称。

参数和返回值也包含在方法中。

然而，当在结构体中指定方法时，方法语法与普通函数不同。

`Self`（表示调用函数的实例）始终是这类方法的第一个参数。

## 定义方法

当方法在结构体上下文中声明时，我们来定义它。

```
struct Square
{
    a : u32,
}
impl Square
{
    fn area(& self )->u32
    {
        self .a *  self .a
    }
}

fn main()
{
    let square = Square{a: 10 };
    print!("Area of square is {}", square.area());
}
```

输出：

```
Area of square is 100
```

当方法在结构体上下文中声明时，我们在实现块（即`impl`块）内定义该方法。

```
impl Square
{
    fn area(& self )->u32
    {
        self .a *  self .a
    }
}
```

第一个条件是在签名和整个主体中要有`self`意识。

要调用`area()`函数，我们使用**方法语法**。方法语法中，实例后跟点运算符、方法名、参数以及任何参数。

```
square.area();
```

`square`是一个实例，函数名是`area()`。

方法语法具有以下优点：

方法语法相对于函数的关键优势在于，与实例相关的所有数据都包含在`impl`块中，而不是分散在整个代码中。

# Rust 枚举

枚举是一种特殊的数据类型，具有一组固定的值。枚举名称前面有`enum`关键字。它也可以包含方法。

## 枚举的语法：

```
enum enum_name
{
    variant1,
    variant2,
    .
    .
}
```

在上述样式中，enum_name 是枚举的名称，`variant1`、`variant2`、... 是与枚举名称相关联的枚举值。

### 例如：

```
enum Computer_language

    C,
    C++,
    Java,
```

在前面的示例中，`Computer_language`是枚举名称，计算机语言的值为`C`、`C++`和`Java`。

## 枚举值

让我们首先创建每个变体的实例。它看起来如下：

```
let c = Computer_language :: C;
let cplus = Computer_language :: C++;
let java = Computer_language :: Java;
```

在上述情况下，我们创建了三个实例：`c`、`cplus`和`java`，分别具有值`C`、`C++`和`Java`。

每种枚举形式都在其标识符下进行了命名空间处理，并使用了双冒号。

这很有用，因为`Computer_language::C`、`Computer_language::C++`和`Computer_language::Java`都属于同一类型`Computer_language`。

还可以在特定实例上定义函数。让我们定义一个接受`Computer_language`实例的函数，它看起来像这样：

```
fn language_type(language_name::Computer_language);
```

以下任何变体都可以调用此函数：

```
language_type(Computer_language :: C++);
```

让我们来看一个示例。

```
#[derive(Debug)]
enum Employee {
    Name(String),
    Id(i32),
    Profile(String),
}
fn main() {

    let n = Employee::Name("Hema".to_string());
    let i = Employee::Id( 2 );
    let p = Employee::Profile("Computer Engineer".to_string());
    println!(" {:?} s {:?} b {:?}", n,i,p);
}
```

输出：

```
Name("Hema") s Id(2) b Profile("Computer Engineer")
```

在上面的示例中，`Employee`是一个自定义数据类型，有三个变体：`Name(String)`、`Id(i32)`和`Profile(String)`。`":?"`用于打印每个变体的实例。

# 匹配运算符

匹配运算符将值与一组模式进行比较，如果找到匹配项，则运行代码。模式可以是字面量、变量名、通配符以及各种其他项目。

让我们来看一个示例，以便更好地理解匹配运算符：

```
enum Computerlanguage
{
    C,
    Cplus,
    Java,
    Csharp,
}
fn language(language:Computerlanguage)
{
    match language
    {
        Computerlanguage::C=> println!("C language"),
        Computerlanguage::Cplus=> println!("C++ language"),
        Computerlanguage::Java=> println!("Java language"),
        Computerlanguage::Csharp=> println!("C# language"),
    }
}
fn main()
{
    language(Computerlanguage::C);
    language(Computerlanguage::Cplus);
    language(Computerlanguage::Java);
    language(Computerlanguage::Csharp);
}
```

输出：

```
C language
C++ language
Java language
C# language
```

在上面的示例中，`Computerlanguage`是一个自定义数据类型，有四个变体：`C`、`Cplus`、`Java`和`Csharp`。匹配运算符将 language 的值与匹配运算符块中的表达式进行比较。

## 与 `Option<T>` 匹配

当我们希望从某个情况中获取`T`的内部值时，我们使用`Option<T>`。

`Option<T>`有两种变体：

*   `None`：表示失败或缺乏值。
*   `Some(value)`：它是一个元组结构体，将`T`包装在值周围。

让我们来看一个示例：

```
fn main()
{
    even_number( 2 );
    even_number( 3 );
}
fn even_number(n:i32)
{
    let num apartado=n;
    match checked_even(n)
    {
        None=>println!("None"),

        Some(n)=>
        {
            if n== 0
            {
                println!("{} is a even number",num);
            }
            else
            {
                println!("{} is a odd number",num);
            }},
    }
}
fn checked_even(number:i32)->Option<i32>
{

    Some(number% 2 )

}
```

输出：

```
2scope of this document.
2 is a even number
3 is a odd number
```

## 匹配是穷尽的

Rust 中的匹配是穷尽的，这意味着代码必须涵盖所有可能的情况才能有效。如果我们忘记编写`None`情况，Rust 编译器将报告"pattern 'None' not covered"错误。

让我们来看一个示例来更好地理解这种情况：

```
fn main()
{
    Some( 5 );
}
fn Value(n:Option<i32>)
{
    match n
    {
        Some(n)=>println!("{}is a Number",n),
    }
}
```

输出：

![Image 1.jpg](img/Image00020.jpg)

PYTHON

编程基础

绝对初学者指南

作者

TAM SEL

# Python 简介

## Python 的显著特点

它是一种通用编程语言，可用于科学和非科学编程。

对于初学者来说，它非常优秀，因为该语言是解释型的，从而产生即时结果。

它比同时代的其他语言更好地结合了异常处理和动态绑定的原则。

用 Python 编写的程序易于阅读和理解。

它是一种独立于平台的编程语言。

它适合作为可定制应用程序的扩展语言。

学习和使用它都很简单。

## 主要应用

谷歌搜索引擎、Twitter 等。


 
使用 Python 编写了 Bit Torrent 点对点文件共享。

Intel、Cisco、HP、IBM 等公司使用 Python 进行硬件测试。

Maya 提供了 Python 脚本 API。

工业机器人的创建使用了 Python

NASA 及其他机构将 Python 用于其科学编程活动。

## 设置 Python 解释器

为了编写和运行 Python 程序，我们需要在计算机上安装 Python 解释器。

标准且最常见的 Python 开发环境是 `IDLE`（集成 GUI）。

`IDLE` 指的是**集成开发环境**。

这允许在单个 GUI 中编辑、运行、搜索和调试 Python 程序。这种环境使编写程序变得简单。

> 注意：在这些教程中，我们将使用 Python `IDLE` 的 3.6 版本来开发和运行 Python 代码。它可在 www.python.org 免费获取。

启动 `IDLE`

![](img/Image00021.jpg)

# Python 的特性

- 面向对象
- 强大的异常处理
- 自动内存管理
- 动态性
- 强数据类型
- 简洁的语法
- 基于缩进
- 容错性强

在 Python 中打印 "Hello World"

![](img/Image00022.jpg)

# 安装 pip

`Pip` 是一个能够安装和管理 Python 包的平台。

## Python：安装 pip

为了在 MacOS 上安装新版本的 pip，运行以下命令

```
$ sudo easy_install pip
$ sudo pip install --upgrade pip
```

在 Ubuntu 上安装 pip

```
$ sudo apt-get update
$ sudo apt-get install python-pip
$ sudo pip install --upgrade pip
```

在 Centos 上安装 pip

```
$ sudo yum update
$ sudo yum install epel-release
$ sudo yum install python-pip
## version>= Centos7
$ sudo pip install --upgrade pip
```

# 执行第一个程序

我们将在设备上启动 Python，以交互模式运行。

在提示符（`>>>`）之后，我们输入 Python 表达式/语句/命令，Python 会自动在提示符后输出结果。

## Python 的第一个程序

让我们从在提示符后输入 "Hello Python!" 开始。

```
>>>print("Hello Python!")
```

![](img/Image00023.jpg)

尝试以下内容

a) `5+7`

b) `4*10`

c) `7/8`

d) `9%2`

e) `6//4`

![](img/Image00024.jpg)

## 也试试这个

```
>>> x=1
>>> y=5
>>> z = x+y
>>> print (z)
```

![](img/Image00025.jpg)

其他操作：

```
>>> a=3
>>>a+1, a-1
```

![](img/Image00026.jpg)

## 2) 脚本模式

在脚本模式下，我们将 Python 程序输入到文件中，然后使用解释器执行文件中的内容。

对于初学者和测试小段代码来说，交互模式很有用，因为我们可以立即测试它们。

但我们应该保存我们的代码，以便在编写超过几行代码时能够修改和重用代码。

如果 `IDLE` 环境中默认未启用脚本模式，我们将使用以下步骤在 `IDLE` 中创建和运行 Python 脚本。

1. 文件>新建文件
2. 编写 Python 代码。
3. 保存（`^S`）。
4. 通过（`^F5`）在交互模式下执行——使用运行选项

步骤 1：文件> 新建文件

步骤 2：编写：

```python
def test():
    x=2
    y=6
    z = x+y
    print (z)
```

![](img/Image00027.jpg)

步骤 3：保存或文件 > 另存为

步骤 4：执行时，按 `^F5`

```
>>>test()
```

![](img/Image00028.jpg)

# Python 关键字

关键字是 Python 编程语言（以及 C、C++、Java 等其他编程语言）的保留词，其含义已定义且不可更改。

Python 编程语言中的关键字是区分大小写的。

## Python 关键字列表

在 Python 2.5 中

```
and       del       from      not       while    
as        elif      global    or        with     
assert    else      if        pass      yield    
break     except    import    print              
class     exec      in        raise              
continue  finally   is        return             
def       for       lambda    try
```

在 Python 3.8.1 中

```
False   None    True    and     as
assert  async   await   break   class
continue def    del     elif    else
except  finally for     from    global
if      import  in      is      lambda
nonlocal not   or      pass    raise
return  try     while   with    yield
```

# Python 内置关键字

Python 编程语言中有内置的 Python 关键字，用于执行不同目的的不同任务。

## 所有 Python 关键字 – 列表

![](img/Image00029.jpg)

![](img/Image00030.jpg)

![](img/Image00031.jpg)

# Python 中的注释

Python 中的注释用于提高代码的可读性。

对于读者更好地理解代码和解决给定问题时所使用的逻辑，程序员在源代码中提供的有价值信息非常有用。

在编译过程中，注释不会被执行，也不会显示在输出中。

## Python 中的注释类型

1. 单行注释（`#`）
2. 多行字符串作为注释（`'''`）

### 1) 单行注释

单行注释在 Python 中用于单行语句，例如各种变量、函数、表达式等的说明。

使用井号（`#`）符号来创建单行注释，注释内容前不加空格；当注释延续到下一行时，必须在下一行的开头各自放置井号（`#`）。

让我们看一个实例，尝试理解如何在软件中应用单行注释。

#### 示例

```python
# 单行注释示例
# 一个打印给定字符串和进行加法运算的程序。
print('Welcome @ Learnpython')
a=2
b=5
print(a+b)
# 使用加号(+)符号对两个数进行加法运算。
```

### 2) 多行字符串注释

正如我们在上面的例子中看到的，对于多行注释，我们必须在每行放置一个井号（`#`）符号。

在 Python 中，多行字符串注释使用定界符来提供，当内容无法放入一行时，这很有帮助。

对于多行字符串注释，我们必须用定界符将字符串的两端都括起来。

#### 示例

```python
'''
    这里我们将检查给定数字 n 是偶数还是奇数
    使用 Python 中的多行注释。
'''
n=6768
if n%2==0:
      print("Even number.")
else:
      print("Odd number.")
```

# Python 中的块注释

## 注释

注释是计算机程序中旨在作为解释或注解的一段文本。

它在源代码中供作者阅读，编译器/解释器会忽略它。

## Python 注释的类型

块注释和内联注释，

### 1) 块注释

块注释适用于其后的代码段。它可以指代码的一部分或整个代码。

它们的缩进程度与该代码相同。

每个注释行以 `#` 开头。

#### 示例

```python
# Python 程序打印
# Hello World
print("Hello World")
```

输出：

```
Hello World
```

也可以使用 `'''` 来创建块注释。写在这些引号中的内容被称为注释。

\# 示例

```python
'''
Python program to print
Hello World
'''
print("Hello World")
```

## 示例 2

```python
def hello():
    '''
    Here, this is docstring
    since it is written right after
    the function definition.
    below given print statement will print
    Hello World
    '''
    print("Hello World")

if __name__ == "__main__":
  # calling hello function
  hello()
```

### 2) 内联注释

与声明在同一行的注释是内联注释。

内联注释应与参数至少间隔两个空格。

它们应该以 `#` 和一个空格开头。

#### 示例

```python
print("Hello World")  # 这是一个内联注释
```

#### 输出

```
Hello World
```

# 创建多行注释


 
 当我们需要对多行/多条语句进行注释时，有两种方法，要么对每一行进行注释，要么构建多行注释（或块注释）。

第一种方法是对每一部分进行注释，

这可以看作是 Python 中的单行注释——在每一行要注释的开头，我们使用井号字符（`#`）。

```
# This is line 1
# This is line 2
# This is line 3
```

第二种注释段落的方法，

这可以看作是 Python 中的多行注释——我们在要注释的段落开头使用三个单引号（`'''`），在结尾也使用三个单引号（`'''`）。

```
'''
This is line 1
This is line 2
This is line 3
'''
```

#### 示例

```
'''
Function name: print_text
Parameters: None
Return type: None
Description: This function will print
some text on the screen
'''

def print_text():
  print("Hello, world! How are you?")

if __name__ == "__main__":
  # Here, we will call the print_text function
  # that will print some text on the screen
  print_text()
```

# Python 数值类型

数据类型是编程中的一个重要概念。

不同种类的数据可以根据我们希望变量执行的角色存储在变量中。

在 Python 中，内置的数据类型有

*   文本类型
*   数值类型
*   映射类型
*   序列类型
*   集合类型
*   布尔类型
*   二进制类型

Python 中的 3 种数值数据类型：

1.  `int`
2.  `float`
3.  `complex`

## 1) int

整数数值形式用于不带小数点存储有符号整数，例如 -5、2、78 等。

#### 示例

```python
# Assigning integer values to Variables
x = 8
y = -9

# Manipulating the value of x
x = x + y

# Prints the updated value of x
print("x= ", x)

# Prints the Data Type of x
print("Data type of x: ", type(x))
```

输出

```
x=  -1
Data type of x:  <class 'int'>
```

## 2) float

浮点数的数值形式用于存储浮点数值，例如 6.66、58.9、3.14 等。

浮点数也可以用科学记数法表示，以 10 的幂次表示（`3.6e3` = 3.6×10³ = 3600），用 `E` 或 `e` 表示。

#### 示例

```python
# Assigning float values to Variables
x = 8.9
y = -9.1

# Manipulating the value of x
x = x - y

# Prints the updated value of x
print("x= ", x)

# Prints the Data Type of x
print("Data type of x: ", type(x))
```

输出

```
x=  18.0
Data type of x:  <class 'float'>
```

## 3) complex

复数数值形式用于存储复数，例如 3.14j、8.0 + 5.3j、2 + 6j 等。

格式：实部 + 虚部 `j`

注意：`J` 必须用于表示复数的虚部。如果我们用 `i` 来表示，在 Python 中会被视为无效语法。

#### 示例

```python
# Assigning complex values to Variables
x = 1+8.5j
y = 4+9j

# Manipulating the value of x
x = x + y

# Prints the updated value of x
print("x= ", x)

# Prints the Data Type of x
print("Data type of x: ", type(x))
```

输出

```
x=  (5+17.5j)
Data type of x:  <class 'complex'>
```

# 变量与数据类型

## 1. 数字

数字数据类型存储数值。这种数据类型是**不可变的**，即其对象的含义不能被修改（这方面将在后面讨论）。

它们有三种不同的种类：

*   整数和长整数
*   浮点数/浮点
*   复数

### i) 整数：

整数是带有小数位的完整数字，例如 100000、-99、0、17，包含 + 或 - 符号。

当我们希望一个值被视为非常长的整数值时，会在值后面附加 `L`。Python 将这些值视为长整数。

```
>>> a = 10
>>> b = 5192L #example of supplying a very long value to a variable
>>> c= 4298114
>>> type(c) # type ( ) is used to check data type of value
```

### ii) 浮点数：

浮点数称为分数或小数点数字。

浮点数由符号（+,-）和小数点组成的一系列小数位数字构成，例如 0.0、-21.9、0.98333328、15.2963。

### iii) 复数：

Python 复数由两个浮点数值组成，分别用于实部和虚部。

我们将使用 `x.real` 和 `x.imag` 来访问向量（对象）`x` 的各个部分。

数字的虚部由 `j` 而不是 `I` 定义，因此 1 + 0j 的虚部表示零。

#### 示例

```
>>> x = 1+0j
>>> print (x.real,x.imag)
1.0 0.0
```

## 2. None

这是一种具有单一值的特殊数据类别。它用于表示值缺失/为假的场景。它由 `None` 表示。

## 3. 序列

序列是由正整数索引的有序对象集合。

它是可变和不可变数据类型的混合体。

字符串、列表和元组是 Python 中可用的三种序列数据形式类型。

### 3.1) 字符串：

它是字符/字母的有序序列。

它们出现在单引号（`'`）或双引号（`"`）中。

引号不构成字符串的一部分。

它们只是告诉机器字符串常量从哪里开始和结束。

```
>>>type ('Good Morning')
<class'str'>
>>> type ('3.2')
<class'str'>
```

### 3.2) 列表：

列表也是某种重要性的序列。

列表中的值称为元素/对象。这些是可变且已索引/有序的。

列表用方括号括起来。

### 3.3) 元组：

元组是一组某种类型的值，由整数索引。它们是不可更改的。

## 4. 集合

集合是任何类型的无序值数组，没有重复条目。集合将是不可变的。

#### 示例

```
>>>s = set ([1,2,3,4])
>>>print(s)
{1, 2, 3, 4 }
```

# 确定 Python 变量的类型

## 1) type() 方法

如果向 `type()` 传递单个参数，它将返回给定对象的类型。

#### 示例

```
>>> test_string = "yes"
>>> test_number = 1
>>> print(type(test_string))
<class 'str'>
>>> print(type(test_number))
<class 'int'>
```

## 2) isinstance() 方法

`isinstance()` 函数测试一个对象（第一个参数）是否是类信息类的实例或子类（第二个参数）

#### 示例

```python
class Example:
    name = 'include_help'

ExampleInstance = Example()
print(isinstance(ExampleInstance, Example))
print(isinstance(ExampleInstance, (list, set)))
print(isinstance(ExampleInstance, (list, set, Example)))
```

输出：

```
True
False
True
```

## type() 与 isinstance() 的比较

![](img/Image00032.jpg)

# Python 算术运算符

算术运算符用于执行不同的算术/数学运算，它们是二元运算符，意味着计算需要两个操作数。

![](img/Image00033.jpg)

语法：

```
    exp1  +  exp2
    exp1  -  exp2
    exp1  *  exp2
    exp1 **  exp2
    exp1  /  exp2
    exp1 //  exp2
    exp1  %  exp2
```

## 程序

```python
# Python program to demonstrate
# the example of arithmetic operators
a = 10
b = 3

# printing the values
print("a:", a)
print("b:", b)

# operations
print("a + b :", a + b)
print("a - b :", a - b)
print("a * b :", a * b)
print("a ** b:", a ** b)
print("a / b :", a / b)
print("a // b:", a // b)
print("a % b :", a % b)
```

输出：

```
a: 10
b: 3
a + b : 13
a - b : 7
a * b : 30
a ** b: 1000
a / b : 3.3333333333333335
a // b: 3
a % b : 1
```

## 示例 2

```python
# Python program to demonstrate
# the example of arithmetic operators
a = 10.10
b = -2.5

# printing the values
print("a:", a)
print("b:", b)

# operations
print("a + b :", a + b)
```


 
 ```python
print("a - b :", a - b)
```

```python
print("a * b :", a * b)
```

```python
print("a ** b:", a ** b)
```

```python
print("a / b :", a / b)
```

```python
# // operator rounds the result
# down to the nearest whole number
print("a // b:", a // b)
```

```python
print("a % b :", a % b)
```

输出：

```
a: 10.1
b: -2.5
a + b : 7.6
a - b : 12.6
a * b : -25.25
a ** b: 0.0030845837443758094
a / b : -4.04
a // b: -5.0
a % b : -2.4000000000000004
```

## 示例 3

```python
# Python program to demonstrate
# the example of arithmetic operators
# Operations on lists, strings, etc

x = "Hello"
y = "World"

# '+', '*' with strings
print("x + y:", x + y)
print("x + y + x:", x + y + x)
print("x * 2:", x * 2)
print("x * 10:", x * 10)
print()

# '+', '*' with lists
x = [10, 20, 30, 40]
y = [40, 30, 20, 10]

print("x + y:", x + y)
print("x + y + x:", x + y + x)
print("x * 2:", x * 2)
print("x * 3:", x * 3)
print()
```

输出：

```
x + y: HelloWorld
x + y + x: HelloWorldHello
x * 2: HelloHello
x * 10: HelloHelloHelloHelloHelloHelloHelloHelloHelloHello
x + y: [10, 20, 30, 40, 40, 30, 20, 10]
x + y + x: [10, 20, 30, 40, 40, 30, 20, 10, 10, 20, 30, 40]
x * 2: [10, 20, 30, 40, 10, 20, 30, 40]
x * 3: [10, 20, 30, 40, 10, 20, 30, 40, 10, 20, 30, 40]
```

# Python 身份运算符

身份运算符用于执行对象比较操作，即这些运算符检查两个操作数是否指向同一个对象（具有相同的内存地址）。

身份运算符如下，

![](img/Image00034.jpg)

语法：

```
operand1 is operand2
operand1 is not operand2
```

## 'is' 运算符示例

```python
# Python program to demonstrate the
# example of identity operators

x = [10, 20, 30]
y = [10, 20, 30]
z = x

# Comparing the values using == operator
print("x == y: ", x == y)
print("y == z: ", y == z)
print("z == x: ", z == x)
print()

# Comparing the objects
# whether they are referring
# the same objects or not
print("x is y: ", x is y)
print("y is z: ", y is z)
print("z is x: ", z is x)
print()
```

输出：

```
x == y:  True
y == z:  True
z == x:  True
x is y:  False
y is z:  False
z is x:  True
```

## 'is not' 运算符示例

```python
# Python program to demonstrate the
# example of identity operators

x = [10, 20, 30]
y = [10, 20, 30]
z = x

# Comparing the values
# using != operator
print("x != y: ", x != y)
print("y != z: ", y != z)
print("z != x: ", z != x)
print()

# Comparing the objects
# whether they are referring
# the same objects or not
print("x is not y: ", x is not y)
print("y is not z: ", y is not z)
print("z is not x: ", z is not x)
print()
```

输出：

```
x != y:  False
y != z:  False
z != x:  False
x is not y:  True
y is not z:  True
z is not x:  False
```

# Python 中的成员运算符

成员运算符用于检查某个值/变量（如字符串、列表、元组、集合、字典）是否存在于序列中。

## Python 成员运算符

![](img/Image00035.jpg)

### 示例

```python
# Python example of "in" \& "not in" Operators
# declare a list and a string
str1 = "Hello world"
list1 = [10, 20, 30, 40, 50]

# Check 'w' (capital exists in the str1 or not
if 'w' in str1:
    print "Yes! w found in ", str1
else:
    print "No! w does not  found in " , str1

# check 'X' (capital) exists in the str1 or not
if 'X' not in str1:
    print "yes! X does not exist in ", str1
else:
    print "No!  X exists in ", str1

# check 30 exists in the list1 or not
if 30 in list1:
    print "Yes! 30 found in ", list1
else:
    print "No! 30 does not found in ", list1

# check 90 exists in the list1 or not
if 90 not in list1:
    print "Yes! 90 does not exist in ", list1
else:
    print "No! 90 exists in ", list1
```

输出

```
Yes! w found in  Hello world
yes! X does not exist in  Hello world
Yes! 30 found in  [10, 20, 30, 40, 50]
Yes! 90 does not exist in  [10, 20, 30, 40, 50]
```

# Python 中自增运算符的行为

## 以及 Python 中的自减运算符

Python 是一种简洁且可读性强的语言。与 Java 不同，自增（`++`）和自减（`--`）运算符在 Python 中不受支持，无论是在优先级还是在返回值方面。

例如，`x++` 和 `++x`，或 `x--` 或 `--x`，在 Python 中都是无效的。

```python
x=1
x++
```

输出

```
  File "main.py", line 2
    x++
      ^
SyntaxError: invalid syntax
```

### 示例

```python
x=1
print(--x)
x=1
print(++x)
x=1
print(x--)
'''
  File "main.py", line 8
    print(x--)
              ^
SyntaxError: invalid syntax
'''
```

其原因在于 Python 中的整数是不可变的，因此无法被修改。所以，为了实现自增，我们需要执行以下操作。

```python
x = 1
x=x+1
print(x)
x=x-1
print(x)
x +=2
print(x)
x -= 1
print(x)
```

输出

```
2
1
3
2
```

# 逻辑和按位 NOT 运算符

## 在 Python 中对布尔值的操作

`not` 在 Python 中用于逻辑 NOT 运算符，`~` 用于按位 NOT。在这里，我们将看到它们在 Python 中的用途和执行方式。

逻辑 NOT（`not`）运算符用于反转结果，如果结果是"True"，则返回"False"；否则返回"True"。

按位 NOT（`~`）运算符用于反转所有位，即返回该数的补码。

### 逻辑 NOT（`not`）运算符

## 程序

```python
# Logical NOT (not) operator
x = True
y = False

# printing the values
print("x: ", x)
print("y: ", y)

# 'not' operations
print("not x: ", not x)
print("not y: ", not y)
```

输出：

```
x:  True
y:  False
not x:  False
not y:  True
```

### 按位 NOT（`~`）运算符

## 程序

```python
# Bitwise NOT (~) operator
x = True
y = False

# printing the values
print("x: ", x)
print("y: ", y)

# '~' operations
print("~ x: ", ~ x)
print("~ y: ", ~ y)

# assigning numbers
x = 123
y = 128

# printing the values
print("x: ", x)
print("y: ", y)

# '~' operations
print("~ x: ", ~ x)
print("~ y: ", ~ y)
```

输出：

```
x:  True
y:  False
~ x:  -2
~ y:  -1
x:  123
y:  128
~ x:  -124
~ y:  -129
```

# 字符串上的逻辑运算符

## 逻辑运算符

- 逻辑与（`and`）
- 逻辑或（`or`）
- 逻辑非（`not`）

### 与字符串一起使用

空字符串作为布尔值表示 False，而非空字符串作为布尔值表示 True。

对于 `and` 运算符：如果第一个操作数为真，则检查第二个操作数并返回第二个操作数。

对于 `or` 运算符：如果第一个操作数为 False，则检查第二个操作数并返回第二个操作数。

对于 `not` 运算符：如果操作数是空字符串，则返回 True；否则返回 False。

### 示例 1

```python
# Logical Operators on String in Python
string1 = "Hello"
string2 = "World"

# and operator on string
print("string1 and string2: ", string1 and string2)
print("string2 and string1: ", string2 and string1)
print()

# or operator on string
print("string1 or string2: ", string1 or string2)
print("string2 or string1: ", string2 or string1)
print()

# not operator on string
print("not string1: ", not string1)
print("not string2: ", not string2)
print()
```

输出：

```
string1 and string2:  World
string2 and string1:  Hello
string1 or string2:  Hello
string2 or string1:  World
not string1:  False
not string2:  False
```

## 示例 2

```python
# Logical Operators on String in Python
```


 
 ```python
string1 = "" # empty string

string2 = "World" # non-empty string

# Note: `repr()` function prints the string with
# single quotes

# and operator on string
print("string1 and string2: ", repr(string1 and string2))
print("string2 and string1: ", repr(string2 and string1))
print()

# or operator on string
print("string1 or string2: ", repr(string1 or string2))
print("string2 or string1: ", repr(string2 or string1))
print()

# not operator on string
print("not string1: ", not string1)
print("not string2: ", not string2)
print()
```

输出：

```
string1 and string2:  ''
string2 and string1:  ''
string1 or string2:  'World'
string2 or string1:  'World'
not string1:  True
not string2:  False
```

## if else 条件运算符

Python 也包含使用条件运算符测试条件语句的功能，与其他编程语言类似。

如果使用其他条件运算符，则根据给定布尔表达式的结果，来求值/获取两个值/语句中的任一值/语句。

### 语法

```
value1 if expression else value2
```

其中

- `Value1` — 表示条件表达式为真时的值。
- `Expression` — 表示要求值的布尔条件（即我们可以假设它是一个条件）。
- `Value2` — 表示条件表达式为假时的值。

### 示例 1

```python
# find the largest Value
x = 20
y = 10

# if else conditional operator
largest = x if x>y else y

# printing the values
print("x: ", x)
print("y: ", y)
print("largest: ", largest)
print()

x = 10
y = 20

# if else conditional operator
largest = x if x>y else y

# printing the values
print("x: ", x)
print("y: ", y)
print("largest: ", largest)
print()

x = 10
y = 10

# if else conditional operator
largest = x if x>y else y

# printing the values
print("x: ", x)
print("y: ", y)
print("largest: ", largest)
print()
```

输出：

```
x:  20
y:  10
largest:  20

x:  10
y:  20
largest:  20

x:  10
y:  10
largest:  10
```

## 示例 2

```python
# find the largest Value
x = 10
y = 20
z = 30

# if else conditional operator
largest = x if (x>y and x>z) else (y if(y>x and x>z) else z)

# printing the values
print("x: ", x)
print("y: ", y)
print Adoptionz: ", z)
print("largest: ", largest)
print()

x = 10
y = 30
z = 20

# if else conditional operator
largest = x if (x>y and x>z) else (y if(y>x and y>z) else z)

# printing the values
print("x: ", x)
print("y: ", y)
print("z: ", z)
print("largest: ", largest)
print()

x = 30
y = 20
z = 10

# if else conditional operator
largest = x if (x>y and x>z) else (y if(y>x and y>z) else z)

# printing the values
print("x: ", x)
print("y: ", y)
print("z: ", z)
print("largest: ", largest)
print()

x = 10
y = 10
z = 10

# if else conditional operator
largest = x if (x>y and x>z) else (y if(y>x and y>z) else z)

# printing the values
print("x: ", x)
print("y: ", y)
print("z: ", z)
print("largest: ", largest)
print()
```

输出：

```
x:  10
y:  20
z:  30
largest:  30

x:  10
y:  30
z:  20
largest:  30

x:  30
y:  20
z:  10
largest:  30

x:  10
y:  10
z:  10
largest:  10
```
