

# 泛型编程与伴随

Ralf Hinze

牛津大学计算机科学系
Wolfson Building, Parks Road, Oxford, OX1 3QD, 英国
ralf.hinze@cs.ox.ac.uk
http://www.cs.ox.ac.uk/ralf.hinze/

## 摘要

伴随是数学中最重要的构造之一。这些讲义展示了它们在泛型编程中的高度相关性。首先，每个基本数据类型——和、积、函数类型、递归类型——都是由一个伴随构造出来的。伴随的定义特性导致了编程代数的著名定律。其次，伴随在统一和推广递归方案中起到了重要作用。我们讨论了多种基本的伴随并展示了它们与编程和程序推理的直接相关性。

## 1 引言

Haskell 程序员已经接受了函子 [1]、自然变换 [2]、单子 [3]、单子函子 [4]，也许在较小程度上接受了初始代数 [5] 和终结余代数 [6]。现在是时候让他们关注伴随了。

伴随的概念由丹尼尔·坎在 1958 年引入 [7]。简单来说，如果类型为 L A → B 的箭头与类型为 A → R B 的箭头一一对应，并且这种双射在 A 和 B 上还是自然的，那么函子 L 和 R 就是伴随的。伴随在范畴论中被证明是最重要的思想之一，主要是因为它们的普遍性。许多数学构造都是形成伴随和伴随函子的伴随，正如 Mac Lane [8, p. vii] 所说：“伴随函子无处不在。”这些讲义的目的是展示伴随的概念对编程也非常相关，特别是对于泛型编程。这个概念至少有两种不同但相关的方式是相关的。

首先，每个基本数据类型——和、积、函数类型、递归类型——都是由伴随产生的。伴随的范畴学要素对应于引入和消除规则；伴随的定义特性对应于β-规则、η-规则和融合定律，这些规则和定律体现了基本的优化原则。

其次，伴随在统一和泛化递归方案中起着重要作用。从历史上看，编程代数 [9] 基于初始代数的理论：程序以折叠的形式表达，并且程序计算基于折叠的通用性质。简而言之，通用形式化地表明折叠是其定义方程的唯一解。它暗示了计算规律和优化规律，如融合。通过对偶原理进一步增强了推理的经济性：初始代数对偶为最终余代数，相应地折叠对偶为展开。一份价格，两个理论。

然而，闪闪发光的并不都是黄金。大多数，如果不是全部，程序需要一些调整才能以折叠或展开的形式给出，从而使它们适合进行形式化操作。有点讽刺的是，这在函数式编程的“Hello, world!”程序中尤其明显：阶乘、斐波那契函数和追加。例如，追加不具有折叠的形式，因为它需要一个稍后在基本情况中使用的第二个参数。

为了应对这个缺点，在过去的二十年里引入了大量不同的递归方案。使用伴随的概念，许多这些方案可以统一和泛化。得到的方案被称为伴随折叠。标准折叠坚持一个观点，即函数的控制结构始终遵循其输入数据的结构。伴随折叠放松了这种紧密耦合 - 控制结构通过伴随隐式给出。

从技术上讲，核心思想是通过允许折叠的参数或展开的结果被包装在一个函子应用中来获得灵活性。在 append 的情况下，函子本质上是配对。并非每个函子都是可接受的：为了保持折叠和展开的显著属性，我们要求函子具有右伴随，对偶地，展开需要左伴随。与折叠类似，伴随折叠然后是其定义方程的唯一解，而且如预期的那样，这对偶到展开。

这些讲义分为两个主要部分。第一部分（第 2 节）研究了使用伴随来定义‘数据结构’。它部分基于在春季学校分发的“范畴论入门”[10]。本节包括一些范畴论的背景材料，旨在使讲义对没有专业知识的读者易于理解。

第二部分（第 3 节）说明了使用伴随来给出‘算法’的精确语义。它在即将发表的文章“伴随折叠和展开 - 扩展研究”[11] 的基础上进行了大部分编写。一些材料已被省略，一些新材料已被添加（第 3.3.3 节和第 3.4.2 节）；此外，所有的例子都已经重新制作。

这两部分可以相对独立地阅读。实际上，在第一次阅读时，我建议直接跳到第二部分，尽管它依赖于第一部分的结果。第 3 节的发展伴随着一系列在 Haskell 中的例子，这些例子可能有助于激发和理解不同的构造。然后，第一部分有助于更深入地理解材料。

这些笔记还配有一系列练习，可以用来检查进展。其中一些练习形成独立的主题，介绍了更高级的材料。例如，伴随与 Haskell 程序员最喜欢的工具，单子：每个伴随都引出一个单子和一个余单子；反过来，每个 (余) 单子都可以通过一个伴随来定义。这些高级练习标有一个‘*’。

享受阅读!

## 2 数据结构的伴随

这些讲义的第一部分结构如下。第 2.1 节和 2.2 节提供了一些范畴论的背景知识，为这些讲义的其余部分做准备。第 2.3 节和 2.4 节展示了如何以范畴论的方式建模非递归数据类型、有限积和和。我们强调构造的计算性质，仔细研究了伴随的核心概念，然后在第 2.5 节中引入了它。这一节讨论了伴随的基本性质，并通过更多的例子来说明这个概念。特别地，它引入了指数，用于建模高阶函数类型。然后，第 2.6 节展示了如何捕捉递归数据类型，引入了初始代数和终结余代数。这两个构造都源于一个伴随，与自由代数和余自由余代数相关，这些构造在相当深入地研究。最后，第 2.7 节介绍了一个重要的范畴论工具，Yoneda 引理，在讲义的第二部分中反复使用。

### 2.1 类别、函子和自然变换

本节介绍了范畴论的三位一体：类别、函子和自然变换。如果你已经熟悉这个主题，那么你可以跳过这一节和下一节，除非是符号。如果这是未知领域，试着吸收定义，研究例子，最重要的是，花时间让材料沉淀。

#### 2.1.1 类别

一个类别由对象和对象之间的箭头组成。

我们让 C, D 等等代表范畴。我们写 A:C 来表示 A 是 C 的一个对象。我们让 A, B 等等代表对象。对于每一对对象 A, B:C，存在从 A 到 B 的箭头类，记作 C(A, B)。如果从上下文中明显可以得知 C，我们可以用 f:A→B 或 f:B←A 来缩写 f:C(A, B)。我们也可以轻松地说 A→B 是 f 的类型。我们让 f, g 等等代表箭头。

对于每个对象 A:C 存在一个箭头 id_A:A→A，称为恒等箭头。如果两个箭头的类型匹配，它们可以组合：如果 f:A→B 和 g:B→C，那么 g·f:A→C。我们要求组合是关联的，恒等箭头是其中性元素。

一个范畴通常被认为是其对象的类。例如，我们说 Set 是集合的范畴。然而，同样重要的是范畴的箭头。因此，Set 实际上是集合和全函数的范畴。

(还有 Rel，即集合和关系的范畴。) 对于 Set，恒等箭头是恒等函数，组合是函数组合。

如果对象具有附加结构（幺半群、群等），那么箭头通常是保持结构的映射。

**练习 1**。定义范畴 Mon，其对象为幺半群，箭头为幺半群同态。

然而，范畴的对象不一定是集合，箭头也不一定是函数：

**练习 2**。一个前序 ≤ 是一个范畴的极端例子：当且仅当 A ≤ B 时， C(A, B) 是非空的。因此，每个 C(A, B) 最多只有一个元素。详细说明一下。

**练习 3**。幺半群是范畴的另一个极端例子：只有一个对象。详细说明一下。

一个范畴 C 的子范畴 S 是 C 的一些对象和一些箭头的集合，使得保留恒等和组合以确保 S 构成一个范畴。在一个全子范畴中，对于所有的对象 A, B:S，S(A, B) = C(A, B)。

如果存在一个箭头 f:A→B，使得存在一个箭头 g:A←B 满足 g·f = id_A 和 f·g = id_B，那么箭头 f 是可逆的。如果存在逆箭头，它是唯一的，并且用 f°表示。如果存在一个可逆箭头 f:A→B，那么对象 A 和 B 是同构的，记作 A ≅ B。我们也用 f:A ≅ B:f°表示箭头 f:A→B 和箭头 f°:A←B 见证了同构 A ≅ B。

**练习 4**。证明箭头的逆是唯一的。

#### 2.1.2 函子

每个数学结构都带有保持结构的映射；同样，范畴也是如此，其中这些映射被称为函子。（事实上，范畴论可以看作是对保持结构的映射的研究。Mac Lane [8, p.30] 写道：“范畴论对于每种类型的数学对象都提出了一个问题：‘它们的态射是什么？’”）由于范畴由两部分组成，即对象和箭头，一个函子 F:C→D 由一个对象的映射和一个箭头的映射组成。通常用相同的符号表示这两个映射。

我们也会宽松地将 F 的箭头部分称为“映射”。箭头的作用必须尊重类型：如果 f:C(A, B)，那么 F f:D(F A, F B)。此外，F 必须保持恒等和组合：

F id_A = id_F A ,

F (g · f) = F g · F f 。

函子性的力量在于对箭头的作用以及对组合的保持。我们让 F, G 等等遍历函子。函子 F:C→C 在范畴 C 上被称为自函子。

**练习 5**。证明函子保持同构。

Ff: FA ≅ FB:f° ⇐= f: A ≅ B:f° □

* **练习 6**。范畴 Mon 比 Set 具有更多的结构。定义一个函子 U:Mon→Set，它忽略了额外的结构。（函子 U 被称为遗忘或底层函子。）

存在一个恒等函子，Id_ℂ:ℂ→ℂ，并且函子可以组合：(G∘F)A = G(FA)和 (G∘F)f = G(Ff)。这些数据将小范畴¹和函子转化为一个称为 Cat 的范畴。

**练习 7**。证明 Id_ℂ和 G∘F 确实是函子。

#### 2.1.3 自然变换

设 F, G:ℂ→𝒟是两个平行函子。

一个变换 α:F→G 是一组箭头，对于每个对象 A:ℂ存在一个箭头 αA:𝒟(FA, GA)。换句话说，一个变换是从对象到箭头的映射。一个变换是自然的，如果 α:F→G，则

Gh · α Ā = α Ā · Fh

对于所有对象 Â 和 Ā 以及对于所有箭头 h:ℂ(Â, Ā)。请注意 α 在两个不同的实例中使用：𝒟(F Â, G Â) 和 𝒟(F Ā, G Ā)—我们将习惯性地使用一个帽子（ˆ）和一个倒置的帽子（ˇ）来装饰实例。

现在，给定 α和 h，基本上有两种方法可以将 F Â的事物转化为 G Ā的事物。相容性条件（3）要求它们相等。该条件通过一个交换图来可视化：从相同源到相同目标的所有路径通过组合得到相同的结果。

![](bbox=[433, 568, 570, 651])

如果 α 是一个自然同构，我们写作 F ≅ G。举个例子，恒等映射是一个类型为 F ≅ F 的自然同构。我们用 α, β等来表示自然变换的范围。

### 2.2 对偶、积和函子范畴

在前一节中，我们遇到了一些范畴的例子。接下来，我们将展示如何从旧范畴创建新的范畴。

为了避免悖论，我们要求 Cat 的对象是小的，即一个范畴被称为小范畴，当其对象类和所有箭头类都是集合时。根据这个标准，Set 和 Cat 本身都不是小范畴。

#### 2.2.1 对偶范畴

设 $\mathscr{C}$是一个范畴。对偶范畴 $\mathscr{C}^{\mathrm{op}}$具有与 $\mathscr{C}$相同的对象；$\mathscr{C}^{\mathrm{op}}$中的箭头与 $\mathscr{C}$中的箭头一一对应，即 $f^{\mathrm{op}}: \mathscr{C}^{\mathrm{op}}(A, B)$当且仅当 $f: \mathscr{C}(B, A)$。恒等映射和复合的定义是相反的：

```
$id = id^{\mathrm{op}} \quad \quad \text{和} \quad \quad f^{\mathrm{op}} \cdot g^{\mathrm{op}} = (g \cdot f)^{\mathrm{op}} \quad .$
```

类型为 $\mathscr{C}^{\mathrm{op}} \rightarrow \mathscr{D}$ or $\mathscr{C} \rightarrow \mathscr{D}^{\mathrm{op}}$的函子有时被称为反变函子从 $\mathscr{C}$到 $\mathscr{D}$的函子，通常的类型被称为协变。操作 $(-)^{\mathrm{op}}$本身可以扩展为一个协变函子 $(-)^{\mathrm{op}}: \mathbf{Cat} \rightarrow \mathbf{Cat}$，其箭头部分定义为 $\mathrm{F}^{\mathrm{op}} A = \mathrm{F} A$和 $\mathrm{F}^{\mathrm{op}} f^{\mathrm{op}} = (\mathrm{F} f)^{\mathrm{op}}$。我们同意 $(f^{\mathrm{op}})^{\mathrm{op}} = f$，因此该操作是一个对合。（在后面的章节中，我们经常会粗心地省略箭头上的双射 $(-)^{\mathrm{op}}$。）

一个有点近亲的反变函子的例子是预合成$\mathscr{C}(-, B): \mathscr{C}^{\mathrm{op}} \rightarrow \mathrm{Set}$，其对箭头的作用由 $\mathscr{C}(h^{\mathrm{op}}, B) f = f \cdot h$给出。

(映射和运算符的部分应用使用“范畴虚拟符号”来表示，其中–表示第一个参数，=表示第二个参数（如果有）。) 该函子$\mathscr{C}(-, B)$将一个对象 $A$映射到从$A$到固定的 $B$的箭头集合中，并且它将一个箭头 $\mathscr{C}^{\mathrm{op}}: \mathscr{C}^{\mathrm{op}}(\hat{A}, \check{A})$映射到一个函数 $\mathscr{C}(h^{\mathrm{op}}, B): \mathscr{C}(\hat{A}, B) \rightarrow \mathscr{C}(\check{A}, B)$。对偶地，后合成$\mathscr{C}(A,-): \mathscr{C} \rightarrow \mathrm{Set}$ 是一个协变函子，定义为 $\mathscr{C}(A, k) f = k \cdot f$。

**练习 8**。证明 $\mathscr{C}(A,-)$和 $\mathscr{C}(-, B)$是函子。 □

#### 2.2.2 乘积范畴

设 $\mathscr{C}_{1}$和 $\mathscr{C}_{2}$是范畴。乘积范畴 $\mathscr{C}_{1} \times \mathscr{C}_{2}$的对象是一对对象 $\left\langle A_{1}, A_{2}\right\rangle$，其中 $A_{1}: \mathscr{C}_{1}$和 $A_{2}: \mathscr{C}_{2}$；箭头 $(\mathscr{C}_{1} \times \mathscr{C}_{2})\left(\left\langle A_{1}, A_{2}\right\rangle,\left\langle B_{1}, B_{2}\right\rangle\right)$是一对箭头$\left\langle f_{1}, f_{2}\right\rangle$，其中 $f_{1}: \mathscr{C}_{1}\left(A_{1}, B_{1}\right)$和 $f_{2}: \mathscr{C}_{2}\left(A_{2}, B_{2}\right)$。恒等和复合定义为逐分量定义：

```
$id = \langle id, id\rangle \quad \quad \text{和} \quad \quad \left\langle g_{1}, g_{2}\right\rangle \cdot \left\langle f_{1}, f_{2}\right\rangle = \left\langle g_{1} \cdot f_{1}, g_{2} \cdot f_{2}\right\rangle \quad .$
```

投影函子 $\operatorname{Outl}: \mathscr{C}_{1} \times \mathscr{C}_{2} \rightarrow \mathscr{C}_{1}$和 $\operatorname{Outr}: \mathscr{C}_{1} \times \mathscr{C}_{2} \rightarrow \mathscr{C}_{2}$由 $\operatorname{Outl}\left\langle A_{1}, A_{2}\right\rangle=A_{1}, \operatorname{Outl}$$\left\langle f_{1}, f_{2}\right\rangle=f_{1}$ 和 $\operatorname{Outr}\left\langle A_{1}, A_{2}\right\rangle=A_{2}, \operatorname{Outr}\left\langle f_{1}, f_{2}\right\rangle=f_{2}$ 给出。

产品类别避免了多个参数的函子的需要。来自产品类别的函子，如 Outl和 Outr有时被称为双函子。

对角函子 $\Delta: \mathscr{C} \rightarrow \mathscr{C} \times \mathscr{C}$是一个进入产品类别的函子的例子：它复制了它的参数 $\Delta A=\langle A, A\rangle$和 $\Delta f=\langle f, f\rangle$。

如果我们固定一个双函子的参数，我们得到一个函子。相反的情况并不成立：每个参数分别的函子性并不能暗示两者的函子性。相反，我们有以下情况：$(-\otimes-): \mathscr{C} \times \mathscr{D} \rightarrow \mathscr{E}$是一个双函子，如果对于所有的 $A: \mathscr{C}$，部分应用 $(A \otimes -$$：\mathscr{D} \rightarrow \mathscr{E}$是一个函子，对于所有的 $B: \mathscr{D}$，部分应用 $(- \otimes B): \mathscr{C} \rightarrow \mathscr{E}$是一个函子，并且如果两个一元函子的集合满足交换律。

```
$(\breve{A} \otimes g) \cdot(f \otimes \hat{B})=(f \otimes \breve{B}) \cdot(\hat{A} \otimes g) \quad,$
```

```
(4)
```

对于所有的对象 $\hat{A}$, $\breve{A}$, $\hat{B}$ 和 $\breve{B}$ 以及所有的箭头 $f: \mathscr{C}(\hat{A}, \breve{A})$ 和 $g: \mathscr{D}(\hat{B}, \breve{B})$。给定 $f$ 和 $g$, 有两种将 $\hat{A} \otimes \hat{B}$ 的事物转化为 $\breve{A} \otimes \breve{B}$ 的方式:

![](img/62590d51192b6f2b989ae11a432fb8aa_6_0.png)

相容性条件 (4) 要求它们相等。双函子的箭头部分，即对角线，由 (4) 的任一侧给出。交换律也可以看作是两个自然性条件，即 $f\otimes-$ 和 $-\otimes g$ 是自然变换！

- **练习 9**。证明双函子的特征描述。

相应的“双自然”变换的概念更直观。设 $\mathrm{F}, \mathrm{G}: \mathscr{C} \times \mathscr{D} \rightarrow \mathscr{E}$ 是两个平行函子。变换 $\alpha: \mathrm{F} \Rightarrow \mathrm{G}$ 在两个参数上都是自然的，当且仅当它在每个参数上都是分别自然的。

- **练习 10**。详细说明并证明该命题。

我们已经注意到，预合成 $\mathscr{C}(A,-)$ 和后合成 $\mathscr{C}(-, B)$ 是函子。预合成与后合成可交换:

$$\mathscr{C}(\breve{A}, g) \cdot \mathscr{C}(f^{\mathrm{op}}, \hat{B}) = \mathscr{C}(f^{\mathrm{op}}, \breve{B}) \cdot \mathscr{C}(\hat{A}, g)$$

这是交换律 (4) 的一个实例，因此可以得出所谓的同态函子 $\mathscr{C}(-, =): \mathscr{C}^{\mathrm{op}} \times \mathscr{C} \rightarrow \mathrm{Set}$ 是一个双函子。它将一对对象映射到它们之间的箭头集合，即所谓的同态集合；它对箭头的作用由以下给出

$$\mathscr{C}(f^{\mathrm{op}}, g) h = g \cdot h \cdot f$$

#### 2.2.3 函子范畴

存在一个恒等自然变换 $id_{\mathrm{F}}: \mathrm{F} \Rightarrow \mathrm{F}$ 定义为 $id_{\mathrm{F}} A = id_{\mathrm{F} A}$. 自然变换可以组合：如果 $\alpha: \mathrm{F} \Rightarrow \mathrm{G}$ 和 $\beta: \mathrm{G} \Rightarrow \mathrm{H}$, 那么 $\beta \cdot \alpha: \mathrm{F} \Rightarrow \mathrm{H}$ 被定义为 $(\beta \cdot \alpha) A = \beta A \cdot \alpha A$. 因此，类型为 $\mathscr{C} \rightarrow \mathscr{D}$ 的函子和它们之间的自然变换构成一个范畴，即函子范畴 $\mathscr{D}^{\mathscr{C}}$. (函子范畴是 $\mathbf{Cat}$ 中的指数，因此有这个符号。下一段是证明这个事实的第一步。) 将一个函子应用于一个对象本身也是函子性的。具体来说，它是一个类型为 $(-,=): \mathscr{D}^{\mathscr{C}} \times \mathscr{C} \rightarrow \mathscr{D}$ 的双函子。使用双函子的特征，我们需要证明对于每个 $\mathrm{F}: \mathscr{D}^{\mathscr{C}}$, $(\mathrm{F},-): \mathscr{C} \rightarrow \mathscr{D}$ 是一个函子，对于每个 $A: \mathscr{C}$, $(-, A): \mathscr{D}^{\mathscr{C}} \rightarrow \mathscr{D}$ 是一个函子，并且这两个集合满足交换律 (4)。前者是显然的，因为 $(\mathrm{F},-)$ 就是 $\mathrm{F}$. 后者的窄部分是 $(- A) \alpha = \alpha A$. 这个操作保持恒等性而组合是 $\mathscr{D}^{\mathscr{C}}$ 的定义的结果。最后，双函子的一致性条件 (4) 只是自然性条件 (3)。（实际上，可以反过来说：将函子应用转化为高阶函子的愿望决定了自然变换的概念，并且进而决定了 $\mathscr{D}^{\mathscr{C}}$ 的定义。）为了参考，我们记录下函子应用是一个双函子，其对箭头的作用是定义的。

$$\alpha f = \check{F} f \cdot \alpha \hat{A} = \alpha \check{A} \cdot \hat{F} f$$

设 $\mathrm{F}: \mathscr{C} \rightarrow \mathscr{D}$ 是一个函子。预合成 $-\circ \mathrm{F}$ 本身是一个函子，一个在函子范畴之间的函子 $-\circ \mathrm{F}: \mathscr{E}^{\mathscr{D}} \rightarrow \mathscr{E}^{\mathscr{C}}$。对于箭头，也就是自然变换，其作用被定义为 $(\alpha \circ \mathrm{F}) A = \alpha (\mathrm{F} A)$。对偶地，后合成 $\mathrm{F} \circ-$ 是一个类型为 $\mathrm{F} \circ -: \mathscr{C}^{\mathscr{E}} \rightarrow \mathscr{D}^{\mathscr{C}}$ 的函子，其定义为 $(\mathrm{F} \circ \alpha) A = \mathrm{F}(\alpha A)$。

练习 11. 证明 $\alpha \circ \mathrm{F}$ 和 $\mathrm{F} \circ \alpha$ 是自然变换。证明 $-\circ \mathrm{F}$ 和 $\mathrm{F} \circ-$ 保持恒等和组合。

前合成与后合成可交换：

$$(\check{\mathrm{F}} \circ \beta) \cdot (\alpha \circ \hat{\mathrm{G}}) = (\alpha \circ \check{\mathrm{G}}) \cdot (\hat{\mathrm{F}} \circ \beta),$$

再次，可以得出函子合成 $(-\circ-): \mathscr{E}^{\mathscr{D}} \times \mathscr{D}^{\mathscr{C}} \rightarrow \mathscr{E}^{\mathscr{C}}$ 是一个双函子。

### 2.3 乘积和余积

范畴论中的定义通常采用普遍构造的形式，这是我们在本节中探讨的一个概念。这种方法的典型例子是乘积的定义——实际上，这也是历史上的第一个例子。

### 2.3.1 乘积。两个对象 $B_1$ 和 $B_2$ 的乘积由一个对象 $B_1 \times B_2$ 和一对箭头 $outl: B_1 \times B_2 \rightarrow B_1$ 和 $outr: B_1 \times B_2 \rightarrow B_2$ 组成。

这三个事物必须满足以下普适性质：对于每个对象 $A$ 和每对箭头 $f_1: A \rightarrow B_1$ 和 $f_2: A \rightarrow B_2$，存在一个唯一的箭头 $g: A \rightarrow B_1 \times B_2$，使得 $f_1 = outl \cdot g$ 和 $f_2 = outr \cdot g$。（这个唯一的箭头也被称为中介箭头）。

如果我们用一个斯科伦函数^{2}替换存在量词变量 $g$，那么普适性质可以更有吸引力地表述：对于每个对象 $A$ 和每对箭头 $f_1: A \rightarrow B_1$ 和 $f_2: A \rightarrow B_2$，存在一个箭头 $f_1 \triangle f_2: A \rightarrow B_1 \times B_2$（读作“$f_1$ 分裂 $f_2$”），使得

$$f_1 = outl \cdot g \quad \wedge \quad f_2 = outr \cdot g \quad \Longleftrightarrow \quad f_1 \triangle f_2 = g,$$

2 存在量词变量 $g$ 在全称量词的范围内，因此需要一个斯科勒姆函数。

等价性捕捉到存在一个满足左侧属性的箭头，并且进一步说明 $f_1 \triangle f_2$ 是唯一的这样的箭头。下面的图表总结了类型信息。

![](img/62590d51192b6f2b989ae11a432fb8aa_8_0.png)

虚线箭头表示 $f_1 \triangle f_2$ 是从 $A$ 到 $B_1 \times B_2$ 的唯一箭头，使得图表成立。任意两个 $B_1$ 和 $B_2$ 的积都是同构的，这就是为什么我们通常称之为 the product（参见练习 12）。上述定义决定积只是同构的特性，而不是具体的实现。一个好的范畴定义作为规范。将其视为一个接口，可以有许多不同的实现方式。

像 (8) 这样的普适性质有两个直接的结果值得关注。如果我们将右边的值代入左边，我们得到计算规则（也称为 $\beta$ 规则）：

$$f_1 = outl \cdot (f_1 \triangle f_2), \tag{9}$$

$$f_2 = outr \cdot (f_1 \triangle f_2). \tag{10}$$

它们可以被看作是定义箭头 $f \triangle g$ 的方程。

将 (8) 中的 $g$ 实例化为恒等映射 $1_B$，我们得到反射规则（也称为简单 $\eta$ 规则或 $\eta$ 规则）：

$$outl \triangle outr = id_{B_1 \times B_2}. \tag{11}$$

这个规则表达了一个外延性质：将一个乘积拆开然后重新组装会得到原来的结果。

普遍性质还有两个进一步的结果，我们稍后将其识别为自然性质。第一个结果是融合定律，它允许我们将一个分裂与一个箭头融合成另一个分裂：

$$(f_1 \triangle f_2) \cdot h = f_1 \cdot h \triangle f_2 \cdot h, \tag{12}$$

对于所有的 $h: A \to A$。该定律说明 $\triangle$ 在 $A$ 中是自然的。为了证明，我们推理

$$f_1 \cdot h \triangle f_2 \cdot h = (f_1 \triangle f_2) \cdot h$$

$$\Longleftrightarrow \quad \{ \text{普遍性质 (8)} \}$$

$$f_1 \cdot h = outl \cdot (f_1 \triangle f_2) \cdot h \quad \wedge \quad f_2 \cdot h = outr \cdot (f_1 \triangle f_2) \cdot h$$

$$\Longleftrightarrow \quad \{ \text{计算 (9)-(10)} \}$$

$$f_1 \cdot h = f_1 \cdot h \quad \wedge \quad f_2 \cdot h = f_2 \cdot h .$$

练习 12. 使用计算、反射和融合来证明任意两个 $B_1$ 和 $B_2$ 的乘积是同构的。更准确地说，$B_1$ 和 $B_2$ 的乘积是唯一的，只要存在一个使图表相符的同构。（并不是说存在一个唯一的同构。例如，$B \times B$ 和 $B \times B$ 之间存在两个同构：恒等同构 $id_{B \times B} = outl \triangle outr$ 和 $outr \triangle outl$。）

![](bbox=[394, 203, 616, 303])

练习 13. 展示

$$f_1 \triangle f_2 = g_1 \triangle g_2 \Leftrightarrow f_1 = g_1 \land f_2 = g_2, \quad f = g \Leftrightarrow outl \cdot f = outl \cdot g \land outr \cdot f = outr \cdot g$$

再次，尝试使用上述所有定律。

现在让我们假设乘积 $B_1 \times B_2$ 对于每个组合 of $B_1$ 和 $B_2$ 都存在。在这种情况下，乘积的定义在 $B_1$ 和 $B_2$ 中也是函子性的——上述描述中的两个对象都是完全被动的。我们将将 $\times$ 转化为类型 $\mathscr{C} \times \mathscr{C} \rightarrow \mathscr{C}$ 的函子来捕捉这个属性。事实上，有一种唯一的方式可以将 $\times$ 转化为函子，使得投影箭头，$outl$ 和 $outr$，在 $B_1$ 和 $B_2$ 中都是自然的：

$$k_1 \cdot outl = outl \cdot (k_1 \times k_2) \tag{13}$$

$$k_2 \cdot outr = outr \cdot (k_1 \times k_2) \tag{14}$$

我们诉诸于通用性质

$$k_1 \cdot outl = outl \cdot (k_1 \times k_2) \land k_2 \cdot outr = outr \cdot (k_1 \times k_2) \Leftrightarrow \{ \text{通用性质 (8)} \} k_1 \cdot outl \triangle k_2 \cdot outr = k_1 \times k_2$$

这表明 $\times$ 的箭头部分被定义

$$f_1 \times f_2 = f_1 \cdot outl \triangle f_2 \cdot outr \tag{15}$$

我们推迟证明 $\times$ 保留恒等和组合性质。

函子融合定律表明我们可以将一个映射与一个分裂合并以形成另一个分裂：

$$(k_1 \times k_2) \cdot (f_1 \triangle f_2) = k_1 \cdot f_1 \triangle k_2 \cdot f_2 \tag{16}$$

该定律形式化了 $\triangle$ 在 $B_1$ 和 $B_2$ 中的自然性。(16) 的证明基于融合和计算：

$$\begin{aligned} &\left(k_{1} \times k_{2}\right) \cdot\left(f_{1} \triangle f_{2}\right) = \{ \times \text{的定义 (15) } \} \left(k_{1} \cdot outl \triangle k_{2} \cdot outr\right) \cdot\left(f_{1} \triangle f_{2}\right) \\ &= \quad \{ \text{融合 (12) } \} k_{1} \cdot outl \cdot\left(f_{1} \triangle f_{2}\right) \triangle k_{2} \cdot outr \cdot\left(f_{1} \triangle f_{2}\right) \\ &= \quad \{ \text{计算 (9)-(10) } \} k_{1} \cdot f_{1} \triangle k_{2} \cdot f_{2} \end{aligned}$$

在满足这些先决条件的情况下，很容易证明 $\times$ 保留了恒等性

$$\begin{aligned} & id_{A} \times id_{B} = & \{ \times \text{的定义 (15) } \} id_{A} \cdot outl \triangle id_{B} \cdot outr \\ &= & \{ \text{恒等和反射 (11) } \} id_{A \times B} \end{aligned}$$

和组合

$$\begin{aligned} & \left(g_{1} \times g_{2}\right) \cdot\left(f_{1} \times f_{2}\right) = & \{ \times \text{的定义 (15) } \} \left(g_{1} \cdot f_{1} \cdot outl \triangle g_{2} \cdot f_{2} \cdot outr\right) \\ &= & \{ \text{函子融合 (16) } \} g_{1} \cdot f_{1} \cdot outl \triangle g_{2} \cdot f_{2} \cdot outr \\ &= & \{ \times \text{的定义 (15) } \} g_{1} \cdot f_{1} \times g_{2} \cdot f_{2} \end{aligned}$$

$\triangle$ 的自然性可以通过产品范畴和同态函子精确地捕捉到（我们使用 $\forall X . F X \rightarrow G X$ 作为 $F \rightarrow G$ 的简写）。

$$(\triangle): \forall A, B \cdot(\mathscr{C} \times \mathscr{C})(\Delta A, B) \rightarrow \mathscr{C}(A, \times B)$$

Split 函数接受一对箭头作为参数，并返回一个箭头到一个乘积。

对象 $B$ 存在于一个乘积范畴中，所以 $\times B$ 是应用于 $B$ 的乘积函子；另一方面，对象 $A$ 存在于 $\mathscr{C}$ 中，对角函子将其发送到 $\mathscr{C} \times \mathscr{C}$ 中的一个对象。不要将对角函子 $\Delta$（希腊字母 Delta）与中介箭头 $\triangle$（一个朝上的三角形）混淆。融合定律 (12) 捕捉了 $A$ 中的自然性，$\mathscr{C}$ 中的自然性 $(h, \times B)$

$$\cdot(\triangle)=(\triangle) \cdot(\mathscr{C} \times \mathscr{C})(\Delta h, B), \text { 以 }$$

及函子融合定律 (16) 捕捉了 $B$ 中的自然性，$\mathscr{C}$ 中的自然性

$$(A, \times k) \cdot(\triangle)=(\triangle) \cdot(\mathscr{C} \times \mathscr{C})(\Delta A, k) 。$$

可以使用对角函子来捕捉 $outl$ 和 $outr$ 的自然性：

$$\langle outl, outr \rangle: \forall B . (\mathcal{C} \times \mathcal{C})(\Delta(\times B), B).$$

自然性条件 (13) 和 (14) 等于

$$k \cdot \langle outl, outr \rangle = \langle outl, outr \rangle \cdot \Delta(\times k) .$$

所有这些的重要性在于 $\times$ 是对角函子 $\Delta$ 的右伴随。我们以后还需要更多地讨论伴随情况（第 2.5 节）。

练习 14。证明 $A \times B \cong B \times A$ 和 $A \times (B \times C) \cong (A \times B) \times C$。

练习 15。$\langle A, B \rangle$ 和 $A \times B$ 之间的区别是什么？

### 2.3.2 余积。构造乘积很好地对偶到余积，它们是对偶范畴中的乘积。两个对象 $A_1$ 和 $A_2$ 的余积由一个写作 $A_1 + A_2$ 的对象和一对箭头 $inl : A_1 \rightarrow A_1 + A_2$ 和 $inr : A_2 \rightarrow A_1 + A_2$ 组成。这三个事物必须满足以下的普遍性质：对于每个对象 $B$ 和每对箭头 $g_1 : A_1 \rightarrow B$ 和 $g_2 : A_2 \rightarrow B$，存在一个箭头 $g_1 \nabla g_2 : A_1 + A_2 \rightarrow B$（读作“$g_1$ join $g_2$”），使得

$$f = g_1 \nabla g_2 \iff f \cdot inl = g_1 \land f \cdot inr = g_2, \tag{17}$$

对于所有 $f : A_1 + A_2 \rightarrow B$。

![](img/coproduct_diagram.png)

与乘积一样，普遍性质意味着计算、反射、融合和函子融合定律。计算定律：

$$(g_1 \nabla g_2) \cdot inl = g_1, \tag{18}$$

$$(g_1 \nabla g_2) \cdot inr = g_2. \tag{19}$$

反射定律：

$$id_{A+B} = inl \nabla inr. \tag{20}$$

融合法则：

$$k \cdot (g_1 \nabla g_2) = k \cdot g_1 \nabla k \cdot g_2. \tag{21}$$

有一种唯一的方法可以将 $+$ 转化为一个函子，使得注入箭头在 $A_1$ 和 $A_2$ 中是自然的：

$$(h_1 + h_2) \cdot inl = inl \cdot h_1, \tag{22}$$

$$(h_1 + h_2) \cdot inr = inr \cdot h_2. \tag{23}$$

余积函子的箭头部分由以下给出

$$g_1 + g_2 = inl \cdot g_1 \nabla inr \cdot g_2 \quad . \tag{24}$$

函子融合定律：

$$(g_1 \nabla g_2) \cdot (h_1 + h_2) = g_1 \cdot h_1 \nabla g_2 \cdot h_2 \quad . \tag{25}$$

这两个融合定律将 $\nabla$ 识别为一个自然变换：

$$(\nabla) : \forall A B . (\mathscr{C} \times \mathscr{C})(A, \Delta B) \to \mathscr{C}(+A, B) \quad .$$

以下是 $inl$ 和 $inr$ 的自然性。

$$(\mathscr{C} \times \mathscr{C})(A, \Delta(+A)) 。$$

这一切的重要性在于 $+$ 是对角函子 $\Delta$ 的左伴随。

### 2.4 初始对象和终结对象

如果对于每个对象 $B: \mathscr{C}$，对象 $A$ 被称为初始对象，那么从 $A$ 到 $B$ 的箭头只有一个。任意两个初始对象是同构的，这就是为什么我们通常称之为初始对象的原因。它被表示为 0，从 0 到 $B$ 的唯一箭头被写作 $0 \to B$ 或 $B \leftarrow 0$。

$$0 \xrightarrow{\quad 0 \to B \quad} B$$

这个唯一性也可以表达为一个普遍性属性：$f = 0 \to B \iff true$. (26)

对于所有 $f: 0 \to B$。将 $f$ 实例化为恒等映射 $id_0$，我们得到反射定律：$id_0 = 0 \to 0$。在唯一箭头之后的箭头可以融合成一个唯一的唯一箭头。

$$k \cdot (\hat{B} \leftarrow 0) = (\check{B} \leftarrow 0) \quad ,$$

对于所有 $k: \check{B} \leftarrow \hat{B}$。融合定律表达了 $0 \to B$ 在 $B$ 中的自然性。练习 16。证明任意两个初始对象是同构的。更准确地说，初始对象在唯一同构上是唯一的。□

双对偶地，如果对于每个对象 $A: \mathscr{C}$ 存在唯一的箭头从 $A$ 到 1，写作 $A \to 1$ 或者 $1 \leftarrow A$，则 1 是一个终结对象。

$$A \xrightarrow{\quad A \to 1 \quad} 1$$

我们采用算术符号来表示余积和积，初等和终结对象。这个选择是有理由的，因为这些构造满足高中代数的许多定律（见练习 14）。下面的练习要求你进一步探索这个类比。

练习 17. 展示 $A + 0 \cong A$ 和对偶 $A \times 1 \cong A$. □

练习 18. 那么 $A \times 0 \cong 0$ 和 $A \times (B + C) \cong A \times B + A \times C$ 怎么样？ □

练习 17 表明 0 可以被看作是一个零元余积，而 1 则是一个零元积。一般来说，如果一个范畴有一个终对象和二元积，则称其具有有限积。

### 2.5 伴随

我们在第 2.3 节中已经注意到积和余积是伴随的一部分。在本节中，我们深入探讨了伴随的概念。

设 $\mathscr{C}$ 和 $\mathscr{D}$ 为范畴。函子 $L: \mathscr{C} \leftarrow \mathscr{D}$ 和 $R: \mathscr{C} \to \mathscr{D}$ 是伴随的，记作 $L \dashv R$。

![](bbox=[442, 232, 559, 276])

当且仅当在同态集合之间存在双射时

$[-]: \mathscr{C}(LA, B) \cong \mathscr{D}(A, RB): [-]$，

这在 $A$ 和 $B$ 之间都是自然的。函子 $L$ 被称为 $R$ 的左伴随，而 $R$ 是 $L$ 的右伴随。同构 $[-]$ 被称为左伴随，而 $[-]$ 被称为右伴随。选择 $[-]$ 作为左伴随的符号是因为开括号类似于‘L’。同样地——尽管这可能有点费力——$[-]$ 的开括号可以看作是一个角‘r’。左伴随的另一个名称是伴随转置，这就是为什么 $[f]$ 通常被称为 $f$ 的转置（通常命名为 $f'$）。

使用等价关系可以捕捉到 $[-]: \mathscr{C}(LA, B) \to \mathscr{D}(A, RB)$ 和 $[-]: \mathscr{C}(LA, B) \leftarrow \mathscr{D}(A, RB)$ 互为逆的情况。

$f = [g] \iff [f] = g$

左边的方程存在于 $\mathscr{C}$，而右边的方程存在于 $\mathscr{D}$。作为一个简单的例子，恒等函子是自伴随的： $\text{Id} \dashv \text{Id}$。更一般地说，如果函子 $F$ 是可逆的，那么 $F$ 同时是左伴随和右伴随的： $F \dashv F^\circ \dashv F$。（注意，一般情况下 $F \dashv G \dashv H$ 并不意味着 $F \dashv H$。）

#### 2.5.1 产品和余积的再讨论

等式 (27) 类似于积的普遍性。如果我们将 (8) 重新表述为涉及的范畴（不要混淆 $\triangle$ 和 $\Delta$），那么后者确实定义了一个伴随。

$f = \langle \text{outl}, \text{outr} \rangle \cdot \Delta g \iff \Delta f = g$

下图的右侧解释了这些范畴。

![](bbox=[362, 721, 639, 767])

实际上，我们有一个双伴随，其中 $+$ 是 $\Delta$ 的左伴随。用乘积范畴的术语重写后，余积的普遍性质 (17) 变为

$f = \nabla g \iff \Delta f \cdot \langle \text{inl}, \text{inr} \rangle = g$

#### 2.5.2 初始对象和终结对象的再讨论

初始对象和终结对象也定义了一个伴随，尽管是一个相当平凡的伴随。

![](img/62590d51192b6f2b989ae11a432fb8aa_14_0.png)

范畴 1 由一个单一对象 $*$ 和一个单一箭头 $id_*$ 组成。对角函子现在被定义为 $\Delta A = *$ 和 $\Delta f = id_*$。对象 0 和 1 被视为从 1 到常量函子的函子。（一个对象 $A: \mathscr{C}$ 被视为一个函子 $A: \mathbf{1} \to \mathscr{C}$ 将 $*$ 映射到 $A$ 和 $id_*$ 映射到 $id_A$。）

$$ \begin{aligned} f = (0 \to B) \cdot (0 \to g) & \iff \quad \Delta f \cdot id_* = g \\ f = id_* \cdot \Delta g & \iff \quad (1 \to f) \cdot (1 \to A) = g \end{aligned} $$

通用性质在 (30) 的右侧和 (31) 的左侧都是空真值，因此它们有些退化。此外，$0 \to g$ 和 $1 \to f$ 都是恒等元素，因此 (30) 简化为 (26)，(31) 简化为等价关系 $\text{true} \iff A \to 1 = g$。

#### 2.5.3 余单位和单位

伴随可以以多种方式定义。请回忆一下，伴随 $[-]$ 和 $[-]$ 在 $A$ 和 $B$ 中都是自然的。

$$ \begin{aligned} [g] \cdot \mathrm{L} \, h &= [g \cdot h] \\ \mathrm{R} \, k \cdot [f] &= [k \cdot f] \end{aligned} $$

这意味着 $[id] \cdot \mathrm{L} \, h = [h]$ 和 $\mathrm{R} \, k \cdot [id] = [k]$。因此，伴随通过它们对单位元素的映射来唯一确定： $\epsilon = [id]$ 和 $\eta = [id]$。伴随的另一种定义是基于这两个自然变换，它们被称为伴随的余单位 $\epsilon: \mathrm{L} \circ \mathrm{R} \dashv \mathrm{Id}$ 和单位 $\eta: \mathrm{Id} \dashv \mathrm{R} \circ \mathrm{L}$。

这些单位必须满足所谓的三角恒等式

$(\epsilon \circ \mathrm{L}) \cdot (\mathrm{L} \circ \eta) = id_\mathrm{L} \quad \quad \text{和} \quad \quad (\mathrm{R} \circ \epsilon) \cdot (\eta \circ \mathrm{R}) = id_\mathrm{R} \ .$

图示解释了三角恒等式的名称。

![](img/62590d51192b6f2b989ae11a432fb8aa_14_1.png)

总的来说，伴随包括六个实体：两个函子，两个转置，和两个单位。所有这些都可以根据其他实体来定义：

$$ \begin{aligned} [g] &= \epsilon \, B \cdot \mathrm{L} \, g & \epsilon &= [id] & \mathrm{L} \, h &= [\eta \, B \cdot h] \\ [f] &= \mathrm{R} \, f \cdot \eta \, A & \eta &= [id] & \mathrm{R} \, k &= [k \cdot \epsilon \, A] \ , \end{aligned} $$

对于所有的 $f: \mathscr{C}(\mathrm{L} \, A, B)$, $g: \mathscr{D}(A, \mathrm{R} \, B)$, $h: \mathscr{D}(A, B)$ 和 $k: \mathscr{C}(A, B)$。

#### 2.5.4 伴随和编程语言

检查 (28)，我们注意到伴随 $\Delta \dashv \times$ 的余单位是投影箭头对 $(\text{outl}, \text{outr})$。单位是所谓的对角箭头 $\delta = id_\Delta \cdot id$。类似地，方程 (29) 表明 $+ \dashv \Delta$ 的单位是注入箭头对 $(\text{inl}, \text{inr})$。余单位是所谓的余对角箭头 $\nabla = id \cdot id$。

**练习 19**: 展示两种定义伴随的等价方式：

- 1. 假设伴随是通过满足 (27) 的伴随函数来定义的。证明定义的单位 $\epsilon = [id]$ 和 $\eta = [id]$ 是自然的，并且满足三角恒等式 (32)。
- 2. 反过来，假设伴随是通过满足三角恒等式 (32) 的单位来定义的。证明定义的伴随函数 $[g] = \epsilon_B \cdot \mathrm{L} \, g$ 和 $[f] = \mathrm{R} \, f \cdot \eta_A$ 是自然的，并且满足等价关系 (27)。

在编程语言的概念中，伴随对应于引入和消除规则：$\text{split} \ \Delta$ 引入一对，$\text{join} \ \nabla$ 消除一个标记值。单位可以被看作是这些规则的简单变体：counit $(\text{outl}, \text{outr})$ 消除对和 unit $(\text{inl}, \text{inr})$ 引入标记值。当我们讨论积时，我们从通用性质中推导出了各种法则。表 1 使用新的术语重新表述了这些法则。通过识别法则出现的单元格并从斜杠左侧或右侧读取标签，可以找到法则的名称。例如，从右伴随的角度来看，恒等式 $f = [[f]]$ 对应于一个计算法则或 $\beta$-规则，从左边来看则是一个 $\eta$-规则。³伴随通常涉及一个简单或原始的函子。在我们的运行示例中，这是对角函子 $\Delta$，其伴随函数是有趣的新概念。是新概念决定了视角。

因此，我们从右边观察等价关系 (28) 及其结果，并从左边观察其对偶 (29)。这个表格值得仔细研究。

#### 2.5.5 通用箭头再探

我们在第 2.3 节中讨论了通用构造。现在让我们来研究一下它是如何推广的。由于伴随的组成部分是相互定义的，因此可以通过提供部分数据来指定伴随。令人惊讶的是，只需要提供乘积的函子 $L = \Delta$ 和通用箭头 $\epsilon = (\text{outl}, \text{outr})$，其他成分可以从这些中派生出来。在本节的其余部分，我们将在伴随的更抽象设置中重演推导过程。

令 $L: \mathscr{C} \leftarrow \mathscr{D}$ 为一个函子，$R: \mathscr{C} \to \mathscr{D}$ 为一个对象映射，$\epsilon: \mathscr{C}(L(R B), B)$ 为一个通用箭头。普遍性意味着对于每个 $f: \mathscr{C}(L A, B)$，都存在一个唯一的箭头 $g: \mathscr{D}(A, R B)$，使得 $f = \epsilon \cdot \mathrm{L} \, g$。如同第 2.3.1 节中一样，我们用一个技巧性的写法 $[-]$ 来替换存在量化的变量 $g$。然后该语句变为：对于每个 $f: \mathscr{C}(L A, B)$

³同一个希腊字母既用于外延性 ($\eta$ 规则) 也用于伴随的单位。

存在一个箭头 $[f]: \mathscr{D}(A, \mathrm{R} B)$ 使得
$$f = \epsilon \cdot \mathrm{L} g \iff [f] = g \quad (34)$$

该公式表明 $\epsilon \cdot \mathrm{L} g = [g]$。计算定律：
将右侧代入左侧，我们得到
$$f = \epsilon \cdot \mathrm{L} [f] \quad (35)$$

反射定律：设置 $f=\square$ 和 $g=id$，得到
$$[\epsilon] = id \quad (36)$$

融合定律：建立
$$[f \cdot \mathrm{L} h] = [f] \cdot h \quad (37)$$

我们引用通用性质：
$$f \cdot \mathrm{L} h = \epsilon \cdot \mathrm{L} ([f] \cdot h) \iff [f \cdot \mathrm{L} h] = [f] \cdot h$$

为了证明左边，我们计算

$$ \begin{aligned} \epsilon \cdot \mathrm{L}([f] \cdot h) &= \{ \mathrm{L} \text{ 函子 (2)} \} \\ \epsilon \cdot \mathrm{L}[f] \cdot \mathrm{L} h &= \{ \text{计算 (35)} \} \\ f \cdot \mathrm{L} h \ . \end{aligned} $$

有一种独特的方式将对象映射 $R$ 转化为函子，使得余单位在 $B$ 中是自然的：

$$k \cdot \epsilon = \epsilon \cdot \mathrm{L}(\mathrm{R} k) \ .$$

我们只需引用通用性质 (34)

$$k \cdot \epsilon = \epsilon \cdot \mathrm{L}(\mathrm{R} k) \quad \Longleftrightarrow \quad [k \cdot \epsilon] = \mathrm{R} k \ ,$$

这暗示着定义

$$\mathrm{R} f = [f \cdot \epsilon] \ .$$

函子融合定律：

$$\mathrm{R} k \cdot [f] = [k \cdot f] \ .$$

为了证明，我们推理

$$ \begin{aligned} \mathrm{R} k \cdot [f] &= \{ \mathrm{R} \text{定义 (38)} \} \\ [k \cdot \epsilon] \cdot [f] &= \{ \text{融合 (37)} \} \\ [k \cdot \epsilon \cdot \mathrm{L} [f]] &= \{ \text{计算 (35)} \} \\ [k \cdot f] \ . \end{aligned} $$

函子性：$R$ 保持恒等性

$$ \begin{aligned} \mathrm{R} \ id &= \{ \mathrm{R} \text{的定义 (38)} \} \\ [id \cdot \epsilon] &= \{ \text{恒等性和反射 (36)} \} \\ id \end{aligned} $$

和组合

$$ \begin{aligned} \mathrm{R} g \cdot \mathrm{R} f &= \{ \mathrm{R} \text{的定义 (38)} \} \\ \mathrm{R} g \cdot [f \cdot \epsilon] &= \{ \text{函子融合 (39)} \} \\ [g \cdot f \cdot \epsilon] &= \{ \mathrm{R} \text{的定义 (38)} \} \\ \mathrm{R}(g \cdot f) \ . \end{aligned} $$

融合和函子融合表明 $L$ 在 $A$ 和 $B$ 中都是自然的。

相反地，一个函子 $R$ 和一个通用箭头 $\eta: \mathscr{C}(A, \mathrm{R}(\mathrm{L} A))$ 足以形成一个伴随关系。

$f=[g] \quad \Longleftrightarrow \quad \mathrm{R} f \cdot \eta=g$.

定义 $[f]=\mathrm{R} f \cdot \eta$ 和 $\mathrm{L} g=[\eta \cdot g]$. $\square$

### 2.5.6 指数

让我们将伴随的抽象概念实例化为另一个具体的例子。在 Set 中，具有两个参数的函数 $A \times X \rightarrow B$ 可以被视为第一个参数 $A \rightarrow B^{X}$ 的函数，其值是函数的第二个参数。一般来说，对象 $B^{X}$ 被称为 $X$ 和 $B$ 的指数。使用应用 $\operatorname{apply} : \mathscr{C}\left(B^{X} \times X, B\right)$ 可以消除 $B^{X}$ 的元素。

应用是一个通用箭头的例子：对于每个 $f: \mathscr{C}(A \times X, B)$ 存在一个箭头 $\Lambda f: \mathscr{C}(A, B^{X})$ (发音为"curry f")，使得

$$f = \text{apply} \cdot (g \times id_X) \quad \Longleftrightarrow \quad \Lambda f = g$$

函数 $\Lambda$ 将一个两个参数的函数转换为柯里化函数，因此得名。我们认识到一个伴随情况，$-\times^{X} \dashv (-)^{X}$。

![](bbox=[0.29, 631, 0.708, 678])

左伴随是与 $X$ 配对，右伴随是从 $X$ 的指数。

转向法则，由于指数是右伴随，我们必须从右边查看表 1。计算定律：

$$f = \text{apply} \cdot (\Lambda f \times id) \ .$$

反射定律：

$$\Lambda \text{apply} = \text{id}$$

融合定律：

$$\Lambda f \cdot h = \Lambda(f \cdot (h \times id)) \ .$$

表 1.伴随和定律（从左/右视角）。

| [-] 引入 / 消除 | [-] 消除 / 引入 |
| :--- | :--- |
| $[-]: \mathscr{D}(A, \mathrm{R} B) \rightarrow \mathscr{C}(\mathrm{L} A, B)$ | $[-]: \mathscr{C}(\mathrm{L} A, B) \rightarrow \mathscr{D}(A, \mathrm{R} B)$ |
| $f: \mathscr{C}(\mathrm{L} A, B)$ | $g: \mathscr{D}(A, \mathrm{R} B)$ |
| 普适性质 | |
| $f=[g] \iff [f]=g$ | |
| $\epsilon: \mathscr{C}(\mathrm{L}(\mathrm{R} B), B)$ | $\eta: \mathscr{D}(A, \mathrm{R}(\mathrm{L} A))$ |
| $\epsilon=[id]$ | $[id]=\eta$ |
| —/计算规则 | 计算规则/— |
| $\eta$规则 / $\beta$规则 | $\beta$规则 / $\eta$规则 |
| $f=[[f]]$ | $[[g]]=g$ |
| 反射定律/— | —/反射定律 |
| 简单 $\eta$规则 / 简单 $\beta$规则 | 简单 $\beta$规则 / 简单 $\eta$规则 |
| $id=[\eta]$ | $[\epsilon]=id$ |
| 函子融合定律/— | —/融合定律 |
| $[-]$对 $A$ 是自然的 | $[-]$对 $A$ 是自然的 |
| $[g] \cdot \mathrm{L} h=[g \cdot h]$ | $[f] \cdot h=[f \cdot \mathrm{L} h]$ |
| 融合定律/— | —/函子融合定律 |
| $[-]$对 $B$ 是自然的 | $[-]$对 $B$ 是自然的 |
| $k \cdot [g]=[\mathrm{R} k \cdot g]$ | $\mathrm{R} k \cdot [f]=[k \cdot f]$ |
| $\epsilon$ 对 $B$ 是自然的 | $\eta$ 对 $A$ 是自然的 |
| $k \cdot \epsilon=\epsilon \cdot \mathrm{L}(\mathrm{R} k)$ | $\mathrm{R}(\mathrm{L} h) \cdot \eta=\eta \cdot h$ |

## 指数与伴随

有一种独特的方式可以将 $(-)^X$ 转化为一个函子，使得应用在 $B$ 中是自然的：

$$ k \cdot \text{apply} = \text{apply} \cdot (k^X \times id) \quad (44) $$

指数函子的箭头部分由以下给出：

$$ f^X = \Lambda (f \cdot \text{apply}) \quad (45) $$

函子融合定律：

$$ k^X \cdot \Lambda f = \Lambda (k \cdot f) \quad (46) $$

指数具有一些额外的结构：如果所有必要的指数存在，则我们不仅有一个单一的伴随，而是一个伴随的族，$- \times X \dashv (-)^X$，对于每个 $X$ 的选择都有一个。指数在参数 $X$ 中是函子的，而伴随在该参数中是自然的。以下是详细信息：

我们已经知道 $\times$ 是一个双函子。有一种唯一的方法将指数转化为一个双函子，必然是对第一个参数逆变的，使得双射 $\Lambda : \mathscr{C}(A \times X, B) \cong \mathscr{C}(A, B^X)$ 的 $\Lambda^\circ$ 在 $X$ 上也是自然的：$\mathscr{C}(A \times \tilde{X}, B) \xrightarrow{\Lambda} \mathscr{C}(A, B^{\tilde{X}})$

![](img/62590d51192b6f2b989ae11a432fb8aa_19_0.png)

我们将高层次的证明推迟到第 2.7 节。现在我们通过部分应用手动构造双函子。固定一个对象 $B$。$B^{(-)} : \mathscr{C}^{\text{op}} \to \mathscr{C}$ 的箭头部分给出：

$$ B^p = \Lambda (\text{apply} \cdot (id \times p)) \quad (47) $$

**练习 21.** 证明 $B^{(-)}$ 保持恒等和组合。$\square$

预合成 $B^{(-)}$ 与后合成 $(-)^A$ 交换：

$$ g^{\tilde{A}} \cdot \tilde{B}^f = \tilde{B}^f \cdot g^{\tilde{A}} \quad (48) $$

因此，所谓的内部同态函子 $(=)^{(-)} : \mathscr{C}^{\text{op}} \times \mathscr{C} \to \mathscr{C}$ 是一个双函子。它将一对对象映射到它们的指数；它对箭头的作用由 $g \cdot f = \Lambda ( g \cdot \text{apply} \cdot (id \times f) )$ 给出。

由于 $\Lambda$ 也是对 $X$ 自然的，我们还有另一个融合定律，即参数融合定律：

$$ B^p \cdot \Lambda f = \Lambda (f \cdot (A \times p))) \quad (49) $$

我们还可以将这三个融合定律合并为一个定律：

$$ k^p \cdot \Lambda f \cdot h = \Lambda (k \cdot f \cdot (h \times p))) $$

然而，apply 在 $X$ 中并不是自然的——它的源类型 $B^X \times X$ 甚至在 $X$ 中也不是函子的。（相反，apply 是一个二自然变换的例子 [12]，也可以参考 [8，习题 IX.4.1]。）

顺便说一下，具有有限积（$\Delta \vdash 1$ 和 $\Delta \vdash \times$ 存在）和指数（对于每个选择的 $X$，存在 $- \times X \vdash (-)^X$）的范畴被称为笛卡尔闭。

**练习 22.** 证明逆变函子 $B^{(-)} : \mathscr{C}^{\text{op}} \to \mathscr{C}$ 是自伴的：$(B^{(-)})^{\text{op}} \vdash B^{(-)}$。

#### 2.5.7 幂和余幂

通过嵌套二进制乘积可以形成有限乘积：$A_1 \times (A_2 \times (\cdots \times A_n))$。（根据定义，$n$ 元乘积是 $n=0$ 时的最终对象 $1$。）或者，我们可以将乘积和余乘积推广到 $n$ 个分量（或者，事实上，推广到无限多个分量）。

双伴随 $+ \vdash \Delta \vdash \times$ 的核心是一个乘积范畴的概念。乘积范畴 $\mathscr{C} \times \mathscr{C}$ 可以看作是一个简单的函子范畴：$\mathscr{C}^2$，其中 2 是某个两元素集合。为了能够处理任意数量的分量，我们将 2 推广为任意索引集合。一个集合形成所谓的离散范畴：对象是集合的元素，唯一的箭头是恒等箭头。因此，从离散范畴到函子的映射是通过其对对象的作用唯一确定的。索引对象和箭头的范畴 $\mathscr{C}^I$，其中 $I$ 是某个任意索引集合，是一个从离散范畴到函子范畴的函子范畴：$A: \mathscr{C}^I$ 当且仅当 $\forall i \in I$。对角函子 $\Delta: \mathscr{C} \to \mathscr{C}^I$ 现在将每个索引映射到相同的对象：$(\Delta A)_i = A$。对角函子的左伴随和右伴随推广了二进制构造。对角函子的左伴随是一个简单形式的依赖和（也称为依赖乘积）。

$$ \mathscr{C}(\sum_{i \in I} A_i, B) \cong \mathscr{C}^I(A, \Delta B) $$

它的右伴随是一个依赖积（也称为依赖函数空间）。

$$ \mathscr{C}^I(\Delta A, B) \cong \mathscr{C}(A, \prod_{i \in I} B_i) $$

下面的图表总结了类型信息。

![](bbox=[361, 675, 639, 720])

让我们详细说明底层的通用性质。箭头族 $\iota_k: A_k \to (\sum_{i \in I} A_i)$ 推广了二进制注入 inl 和 inr。对于每个箭头族 $\forall i \in I . g_i : A_i \to B$，存在一个箭头 $(\nabla_{i \in I} g_i): (\sum_{i \in I} A_i) \to B$ 使得

$$ f = (\nabla_{i \in I} g_i) \iff (\forall i \in I . f \cdot \iota_i = g_i) \quad (50) $$

对于所有 $f: (\sum_{i \in I} A_i) \to B$。

相应地，家族 $\pi_k : (\prod_{i \in I} B_i) \to B_k$ 推广了二元投影 outl 和 outr。对于每个箭头家族 $\forall i \in I . f_i : A \to B_i$，存在一个箭头 $(\bigwedge_{i \in I} f_i) : A \to (\prod_{i \in I} B_i)$ 使得

$$ (\forall i \in I . f_i = \pi_i \cdot g) \iff (\bigwedge_{i \in I} f_i) = g \quad (51) $$

对于所有 $g : A \to (\prod_{i \in I} B_i)$。值得特别指出的是，我们将在以后需要的构造的一个特殊情况。首先，注意到 $\mathscr{C}^I(\Delta X, \Delta Y) \cong (\mathscr{C}(X, Y))^I \cong \prod I \to \mathscr{C}(X, Y)$。因此，如果求和的项和乘积的因子相同，$A_i = X$ 和 $B_i = Y$，我们得到另一个伴随情况：

$$ \mathscr{C}(\Sigma I . X, \Sigma I . Y) $$

退化的求和 $\Sigma I . A$ 也被称为 $I$ copower，有时写作 $I \bullet A$。

退化的乘积 $\prod I . A$ 也被称为 power，有时写作 $A^I$。（因此， $\Sigma I \dashv \prod I$ 本质上是柯里化的变体）。

#### 2.5.8 伴随的性质

伴随满足许多性质。一个值得记住的性质是，函子的左伴随和右伴随都是唯一的，可以通过自然同构来确定。为了证明，假设函子 $\mathrm{L}: \mathscr{C} \leftarrow \mathscr{D}$ 有两个右伴随： $[-]: \mathscr{C}(\mathrm{L} A, B) \cong \mathscr{D}(A, \mathrm{R} B), [-]': \mathscr{C}(\mathrm{L} A, B) \cong \mathscr{D}(A, \mathrm{R}' B)$。

自然同构由给出

$$ [\epsilon]': \mathrm{R} \cong \mathrm{R}' : [\epsilon'] $$

我们展示同构的一半，另一半的证明完全类似（这解决了练习 12，尽管是在抽象中）。

$$
\begin{array}{ll}
{[\epsilon]^{\prime} \cdot[\epsilon]} \\
{= & \{\text { 融合：}[-]^{\prime} \text { 在 } A \text { 中是自然的 (表 1) }\} \\
{= & [\epsilon \cdot \mathbf{L}[\epsilon]^{\prime}]^{\prime}} \\
{= & \{\text { 计算 (35) }\} \\
{= & [\epsilon^{\prime}]^{\prime}} \\
{= & \{\text { 反射 (表 1) }\} \\
{= & id}
\end{array}
$$

我们将在第 2.6.5 节中给出一个应用程序（在该应用程序中，我们展示了 $\mathrm{F}^{*} A \cong \mu \mathrm{F}_{A}$）。这里还有一个值得记忆的属性：左伴随保持初始对象和余积，而右伴随保持终结对象和积。（一般来说，左伴随保持所谓的余极限，而右伴随保持所谓的极限。）在接下来的内容中，让 $\mathrm{L}: \mathscr{C} \leftarrow \mathscr{D}$ 和 $\mathrm{R}: \mathscr{C} \rightarrow \mathscr{D}$ 成为一个伴随对的函子。

# 使用伴随在泛型编程中

如果一个函子 $F : \mathscr{C} \to \mathscr{D}$ 保持初始对象，那么它将 $\mathscr{C}$ 中的初始对象映射到 $\mathscr{D}$ 中的初始对象。为了证明左伴随 L 保持初始对象，我们需要证明对于每个对象 $B : \mathscr{C}$，存在一条从 $L0$ 到 $B$ 的唯一箭头。所需的箭头只是从 $RB$ 到唯一箭头的转置。

$$
\begin{aligned}
f &= [0 \rightarrow \mathrm{R} B] \ \\
&\iff \quad \{ \text { 伴随：} \quad f=[g] \iff[f]=g(27) \} \\
&\quad [f]=0 \rightarrow \mathrm{R} B \\
&\iff \quad \{ 0 \text { 是初始对象：唯一性质 }(26) \} \\
& \quad \text { 真 }
\end{aligned}
$$

由于初始对象在唯一同构下是唯一的（参见练习 16），我们得出结论：

$$ \mathrm{L} 0 \cong 0 $$

如果一个函子 $F: \mathscr{C} \rightarrow \mathscr{D}$ 保持积 $B_{1} \times B_{2}$, 那么 $F\left(B_{1} \times B_{2}\right)$ 与 $\mathrm{F} \text { outl }: \mathrm{F}\left(B_{1} \times B_{2}\right) \rightarrow \mathrm{F} B_{1}$ 和 $\mathrm{F} \operatorname{outr}: \mathrm{F}\left(B_{1} \times B_{2}\right) \rightarrow \mathrm{F} B_{2}$ 是 $\mathrm{F} B_{1}$ 和 $\mathrm{F} B_{2}$ 的积。为了证明右伴随 R 保持 $B_{1} \times B_{2}$，我们建立了积的普遍性质：

$$
\begin{aligned}
& f_{1}=\mathrm{R} \text { outl } \cdot g \quad \wedge \quad f_{2}=\mathrm{R} \text { outr } \cdot g \\
\iff & \quad\{ \text { 伴随：} \quad f=[g] \Longleftrightarrow[f]=g(27) \} \\
& \left[f_{1}\right]=\left[\mathrm{R} \text { outl } \cdot g\right] \quad \wedge \quad\left[f_{2}\right]=\left[\mathrm{R} \text { outr } \cdot g\right] \\
\Longleftrightarrow & \text { (融合：}[-]\text {在 } B \text { 中是自然的 (表 1) } \} \\
& {\left[f_{1}\right]=\text { outl } \cdot[g] \quad \wedge \quad\left[f_{2}\right]=\text { outr } \cdot[g]} \\
\Longleftrightarrow & \left\{B_{1} \times B_{2} \text { 是一个乘积：通用性质 }(8)\right\} \\
& \left[f_{1}\right] \triangle\left[f_{2}\right]=[g] \\
\iff & \{ \text { 伴随：} \quad f=[g] \Longleftrightarrow[f]=g(27) \} \\
& {\left[\left[f_{1}\right] \triangle\left[f_{2}\right]\right]=g \text { 。 }}
\end{aligned}
$$

计算表明 $[[f_{1}] \triangle [f_{2}]]$ 是所需的中介箭头，分割 $f_{1}$ 和 $f_{2}$。由于乘积在关于投影的唯一同构下是唯一的（参见练习 12），我们有

$$ \tau=\mathrm{R} \text { outl } \triangle \mathrm{R} \text { outr }: \mathrm{R}\left(B_{1} \times B_{2}\right) \cong \mathrm{R} B_{1} \times \mathrm{R} B_{2} \text {, } $$

因此

$$ \mathrm{R} \text { outl }=\text { outl } \cdot \tau \quad \wedge \quad \mathrm{R} \text { outr }=\text { outr } \cdot \tau \text { 。 } $$

为了说明“保持性质”，让我们将 $L \dashv R$ 实例化为“curry”伴随 $- \times X \dashv (-)^{X}$。对于左伴随，我们得到了熟悉的形式：

$$
\begin{gathered}
0 \times X \cong 0 \text { ， } \\
\left(A_{1}+A_{2}\right) \times X \cong A_{1} \times X+A_{2} \times X \text { 。 }
\end{gathered}
$$

这些定律是一个分配范畴的要求（也可以参见练习 17），这表明具有有限余积的笛卡尔闭范畴自动是分配的。对于右伴随，我们得到了指数的两个定律：

- $1^X \cong 1$
- $(B_1 \times B_2)^X \cong B_1^X \times B_2^X$

另一个有趣的例子是由伴随 $(B^{(-)})^{\text{op}} \dashv B^{(-)}$ 的练习 22 提供的。由于自伴随函子 $B^{(-)}$ 是逆变的，它将初始对象映射到最终对象，余积映射到积：

- $X^0 \cong 1$
- $X^{A_1+A_2} \cong X^{A_1} \times X^{A_2}$

我们得到指数的另外两个定律。

### 2.6 初始代数和终极余代数

产品模型对应乘积类型，余产品模型和指数模型高阶函数类型。在本节中，我们研究初始代数和最终余代数，它们给递归定义的类型赋予了意义。我们将在这些笔记的第二部分（第 3 节）中更详细地讨论递归类型和递归类型上的函数。

#### 2.6.1 初始代数

设 $F : \mathscr{C} \to \mathscr{C}$ 是一个自函子。一个 $F$-代数是一个对 $\langle A, a \rangle$，其中 $A : \mathscr{C}$ （代数的载体）和一个箭头 $a : \mathscr{C} (F A, A)$ （代数的作用）。在代数 $\langle A, a \rangle$ 和 $\langle B, b \rangle$ 之间的 $F$-代数同态是一个箭头 $h : \mathscr{C} (A, B)$，使得 $h \cdot a = b \cdot F h$。下面的图示说明了 $F$-代数及其同态。

![](img/62590d51192b6f2b989ae11a432fb8aa_23_0.png)

有两种方法可以将 $F A$ 转换为 $B$; $F$-代数同态的一致性要求它们相等。

身份是一个 $F$-代数同态，同态可以组合。因此，数据定义了一个称为 $F$-Alg($\mathscr{C}$) 或者只是 $F$-Alg 的范畴，如果上下文中的基本范畴是明显的。如果这个范畴中存在的话，初始对象被称为所谓的初始 $F$-代数 $\langle \mu F, in \rangle$。初始性的重要性在于，从 $\langle \mu F, \ in \rangle$到任何 $F$-代数 $\langle B, \ b \rangle$都存在唯一的箭头。这个唯一的箭头被写作 $(b)$ 并且被称为折叠或范畴论。$^{4}$用基本范畴的术语来表达，它满足以下唯一性属性。

$$ f = (b) \quad \iff \quad f \cdot in = b \cdot Ff \quad (\iff \quad f: \langle \mu F, \ in \rangle \to \langle B, \ b \rangle) \tag{54} $$

类似于产品，唯一性属性有两个直接的结果。

将左边代入右边得到计算规律:

$$ (b) \cdot in = b \cdot F(b) \quad (\iff \quad (b): \langle \mu F, \ in \rangle \to \langle B, \ b \rangle) \ . \tag{55} $$

设 $f=id$ 和 $b=in$, 我们得到反射规律:

$$ id = (in) \ . \tag{56} $$

由于初始代数是一个初始对象，我们还有一个融合规律，用于将箭头与折叠结合形成另一个折叠。

$$ k \cdot (\hat{b}) = (\check{b}) \quad \Longleftarrow \quad k \cdot \hat{b} = \check{b} \cdot Fk \quad (\Longleftarrow \quad k: \langle \hat{B}, \ \hat{b} \rangle \to \langle \breve{B}, \ \breve{b} \rangle) \tag{57} $$

如果以范畴 $F$-Alg($\mathscr{C}$) 的术语来表述，证明是平凡的。然而，我们也可以在底层范畴 $\mathscr{C}$ 中执行证明。

$$
\begin{aligned}
& k \cdot (\hat{b}) = (\check{b}) \\
\iff & \quad \{ \text{唯一性属性 (54)} \quad \quad \quad \quad \quad \} \\
& k \cdot (\hat{b}) \cdot in = \check{b} \cdot F(k \cdot (\hat{b})) \\
\iff & \quad \{ \text{计算规律 (55)} \quad \quad \quad \quad \quad \} \\
& k \cdot \hat{b} \cdot F(\hat{b}) = \check{b} \cdot F(k \cdot (\hat{b})) \\
\iff & \quad \{ \text{F 函子 (2)} \quad \quad \quad \quad \quad \} \\
& k \cdot \hat{b} \cdot F(\hat{b}) = \check{b} \cdot Fk \cdot F(\hat{b}) \\
\Longleftarrow & \quad \{ \text{在两边都取消-·F}(\hat{b})) \} \\
& k \cdot \hat{b} = \check{b} \cdot Fk \ .
\end{aligned}
$$

融合定律表明 (-) 在 $\langle B, \ b \rangle$中是自然的，也就是说，在 $F$-Alg($\mathscr{C}$) 中是一个箭头。这并不意味着在底层类别 $\mathscr{C}$ 中是自然的。（作为 $\mathscr{C}$ 中的一个箭头，折叠 (-) 是一个强二自然变换。）使用这些定律，我们可以证明 Lambek 的引理 [1 3]，它表明 $\mu F$ 是该函子的一个不动点：$F (\mu F) \cong \mu F$。这个同构由 $in: \mathscr{C}(F(\mu F), \mu F): (F in))$ 见证。我们计算 $in \cdot (F in)) = id \Longleftarrow \{$ 反射 (56) $\} in \cdot (F in)) = (in)) \Longleftarrow \{$ 融合 (57) $\} in \cdot F in = in \cdot Fin$。

> $^{4}$ Catamorphism 这个术语是由 Meertens 创造的，符号 (-) 是由 Malcolm 提出的，而香蕉括号的名称归功于 Van der Woude。

对于反向的方向，我们进行推理

```
(F \mathbf{in}) \cdot \mathbf{in}
= \{ \text{计算 (55)} \}
F \mathbf{in} \cdot F (\mathbf{in})
= \{ F \text{ 函子 (2)} \}
F (\mathbf{in} \cdot F (\mathbf{in}))
= \{ \text{参见上面的证明} \}
F \mathbf{id}
= \{ F \text{ 函子 (1)} \}
\mathbf{id}.
```

作为一个例子，`B = \mu B`，其中 `B A = \mathbb{N} + (A \times A)` 定义了二叉叶树的类型：一棵树要么是一个带有自然数标签的叶子，要么是由两个子树组成的节点。二叉叶树可以用来表示非空的自然数序列。为了定义一个计算这样一个序列和的函数，我们需要提供一个类型为 `B \mathbb{N} \rightarrow \mathbb{N}` 的代数。箭头 `id \nabla plus`，其中 `plus` 是加法，非常合适。因此，计算总和的函数为 `(id \nabla plus)`。

- 练习 23. 探索类别 `Id-Alg(\mathscr{C})`，其中 `Id` 是恒等函子。确定初始 `Id`-代数。
- 练习 24. 包含函子 `Incl : \mathscr{C} \rightarrow Id-Alg(\mathscr{C})`，定义 `Incl A = \langle A, id \rangle` 和 `Incl f = f`，将底层类别嵌入到 `Id`-代数类别中。`Incl` 有左伴随还是右伴随？
- 练习 25. 探索类别 `K-Alg(\mathscr{C})`，其中 `K A = C` 是常数函子。确定初始 `K`-代数。
- 练习 26. 是否存在最终 `F`-代数？

如果所有必要的初始代数存在，我们可以将 `\mu` 转化为高阶类型的函子 `\mathscr{C}^{\mathscr{C}} \rightarrow \mathscr{C}`。这个函子的对象部分将一个函子映射到它的初始代数；箭头部分将一个自然变换 `\alpha : F \rightharpoonup G` 映射到一个箭头 `\mu\alpha : \mathscr{C}(\mu F, \mu G)`。有一种唯一的方式来定义这个箭头，使得箭头 `in : F (\mu F) \rightarrow \mu F` 在 `F` 中是自然的：

```
\mu\alpha \cdot in = in \cdot \alpha (\mu\alpha)
```

请注意，高阶函子 `\lambda F \cdot F (\mu F)`，其对箭头的作用是 `\lambda \alpha \cdot \alpha (\mu\alpha) = \lambda \alpha \cdot \alpha (\mu G) \cdot F (\mu\alpha)`，涉及到‘应用函子’ (7)。要推导 `\mu\alpha`，我们只需引用通用性质 (54)：

```
\mu\alpha \cdot in = in \cdot \alpha (\mu G) \cdot F (\mu\alpha) \quad \Longleftrightarrow \quad \mu\alpha = (in \cdot \alpha (\mu G))
```

为了减少混乱，我们通常会在右侧省略 `\alpha` 的类型参数并定义 `\mu \alpha = (in \cdot \alpha)` (59)。与乘积一样，我们推迟证明 `\mu` 保留了恒等性和组合性。

折叠函数还享有第二个融合定律，我们称之为基本函子融合或者只是基础融合定律。它表明我们可以将一个映射后的折叠函数融合成另一个折叠函数：

```
(b \cdot \alpha) = b \cdot \mu \alpha \quad (60)
```

对于所有的 `\alpha : \hat{G} \rightarrow \hat{F}`，要建立基础融合，我们推理如下。为了建立基础融合，我们推理：

```
b \cdot \mu \alpha = (b \cdot \alpha)
\iff \{ \mu \text{ 的定义 (59)} \}
b \cdot (in \cdot \alpha) = (b \cdot \alpha)
\Leftarrow \{ \text{融合 (57)} \}
b \cdot in \cdot \alpha = b \cdot \alpha \cdot F(b)
\iff \{ \text{计算 (55)} \}
b \cdot F(b) \cdot \alpha = b \cdot \alpha \cdot F(b)
\iff \{ \alpha \text{ 是自然的：} F(h) \cdot \alpha = \alpha \cdot F(h) \}
b \cdot \alpha \cdot F(b) = b \cdot \alpha \cdot F(b)
```

在满足这些先决条件的情况下，很容易证明 `\mu` 保持恒等和组合：

```
\mu \text{id}
= \{ \mu \text{ 的定义 (59)} \}
(in \cdot \text{id})
= \{ \text{恒等和反射 (56)} \}
\text{id}
```

和组合：

```
\mu \beta \cdot \mu \alpha
= \{ \mu \text{ 的定义 (59)} \}
(in \cdot \beta) \cdot \mu \alpha
= \{ \text{基础融合 (60)} \}
(in \cdot \beta \cdot \alpha)
= \{ \mu \text{ 的定义 (59)} \}
\mu (\beta \cdot \alpha)
```

总结一下，基础融合表达了 `( - )` 在 `F: \mathscr{C}^{\mathscr{C}} \rightarrow \mathbf{Cat}` 中的自然性。

```
(-) : \forall F . \mathscr{C}(F B, B) \rightarrow \mathscr{C}(\mu F, B)
```

注意 `\mathscr{C}(\mu F, B)` 和 `\mathscr{C}(F B, B)` 是逆变的、高阶函子，类型为 `\mathscr{C}^{\mathscr{C}} \rightarrow \mathbf{Set}^{\mathrm{op}}`。

举个例子，`\alpha = succ \triangledown id` 是一个类型为 `B \rightarrow B` 的自然变换。现在 `\mu \alpha` 增加了二叉叶树中包含的标签。

#### 2.6.2 最终余代数

对偶很好地对偶到 `F`-余代数和展开。一个 `F`-余代数是一个由对象 `C \in \mathscr{C}` 和一个箭头 `c: C \to F C` 组成的对 `\langle C, c \rangle`。在余代数 `\langle C, c \rangle` 和 `\langle D, d \rangle` 之间的 `F`-余代数同态是一个箭头 `h: C \to D` 使得 `F h \cdot c = d \cdot h`。恒等映射是一个 `F`-余代数同态，而同态可以组合。因此，这些构成了一个称为 `F-Coalg(\mathscr{C})` 或者简称 `F-Coalg` 的范畴。如果存在的话，这个范畴中的最终对象被称为所谓的最终 `F`-余代数 `\langle \nu F, out \rangle`。最终的重要性在于从任何 `F`-余代数 `\langle C, c \rangle` 到 `\langle \nu F, out \rangle` 存在唯一的箭头。

这个独特的箭头被写作 `[[c]]` 并被称为展开或解构。用基本范畴的术语来表达，它满足以下唯一性属性：

```
(g: \langle C, c \rangle \rightarrow \langle \nu F, out \rangle \quad \Longleftrightarrow \quad F g \cdot c = out \cdot g \quad \Longleftrightarrow \quad [[c]] = g \quad (61))
```

与初始代数一样，唯一性属性意味着计算、反射、融合和基础融合定律。

计算定律：
```
[[c]]: \langle C, c \rangle \rightarrow \langle \nu F, out \rangle \quad \Longleftrightarrow \quad F[[c]] \cdot c = out \cdot [[c]] \quad (62)
```

反射定律：
```
[[out]] = id \quad (63)
```

融合法则：
```
[[c]] = c \cdot h \quad \Leftarrow \quad F h \cdot c = c \cdot h \quad (\Leftarrow \quad h: \langle \hat{C}, \hat{c} \rangle \rightarrow \langle \hat{C}, \hat{c} \rangle) \quad (64)
```

有一种唯一的方式可以将 `\nu` 转化为一个函子，使得 `out` 在 `F` 中是自然的：

```
\alpha (\nu \alpha) \cdot out = out \cdot \nu \alpha
```

函子 `\nu` 的箭头部分由以下给出：

```
\nu \alpha = [[\alpha \cdot out]] \quad (65)
```

基本融合法则：

```
\nu \alpha \cdot [[c]] = [[\alpha \cdot c]] \quad (66)
```

以 `Tree = \nu T` 为例，其中 `T A = A \times \mathbb{N} \times A` 定义了分叉的类型，即无限二叉树的自然数。（分叉是将状态或动作分为两个分支的过程。）展开 `generate = [[(shift 0 \triangle id \triangle shift 1)]]`，其中 `shift 0 n = 2 * n + 0` 和 `shift 1 n = 2 * n + 1`，生成了一个无限树：`generate 1` 包含所有正整数。

- 练习 27. 探索类别 `Id-Coalg(\mathscr{C})`，其中 `Id` 是恒等函子。确定最终 `Id`-余代数。
- 练习 28. 探索类别 `K-Coalg(\mathscr{C})`，其中 `K A = C` 是常量函子。确定最终 `K`-余代数。
- 练习 29. 是否存在初始 `F`-余代数？

#### 2.6.3 自由代数和余自由代数

我们已经用伴随的方式解释了余积、积和指数。我们能否对初始代数和最终余代数做同样的事情？嗯，初始代数是一个初始对象，因此它是 `F-Alg` 和 `1` 之间的一个平凡伴随。同样地，最终余代数是一个最终对象，产生了 `1` 和 `F-Coalg` 之间的一个伴随。以下提供了一个更令人满意的答案：

类别 `F-Alg(\mathscr{C})` 比 `\mathscr{C}` 有更多的结构。遗忘或底层函子 `U : F-Alg(\mathscr{C}) \rightarrow \mathscr{C}` 忽略了额外的结构：`U\langle A, a\rangle = A` 和 `U h = h`。类似的函子可以为 `F-Coalg(\mathscr{C})` 定义。尽管遗忘函子的定义看起来很简单，但它们通过两个伴随引出了两个有趣的概念。

![](img/62590d51192b6f2b989ae11a432fb8aa_28_0.png)

函子 `Free` 将对象 `A` 映射到所谓的自由 `F`-代数 `Free A`。对偶地，`Cofree` 将对象 `A` 映射到余自由 `F`-余代数 `Cofree A`。

#### 2.6.4 自由代数

让我们更深入地探讨自由代数的概念。首先，`Free A` 是一个 `F`-代数。我们将其动作命名为 `com`，原因一会儿就清楚了。在 `Set` 中，`U (Free A)` 的元素是由 `F` 确定的构造器构建的术语，并且从 `A` 中提取变量。将 `F` 函子视为描述语言语法的语法规则。动作 `com : \mathscr{C}(F (U (Free A)), U (Free A))` 从子术语的 `F`-结构构造一个复合术语。还有一个操作 `var : \mathscr{C}(A, U (Free A))` 用于将变量嵌入术语中。这个操作是一个进一步的通用箭头的例子：对于每个 `g : \mathscr{C}(A, U B)`，都存在一个 `F`-代数同态映射 `eval g : F-Alg(Free A, B)`（发音为“用 g 评估”），使得：

```
f = eval \ g \iff U f \cdot var = g \quad (67)
```

换句话说，一个术语的含义是由变量的含义唯一确定的。事实上，`eval g` 是一个同态映射，这意味着含义函数是组合的：一个复合术语的含义是根据其组成部分的含义来定义的。

普遍性质意味着通常的法则。尽管 `U` 对箭头的作用是无操作，`U h = h`，但我们不会省略对 `U` 的应用，因为它提供了有价值的“类型信息”：它明确了 `h` 是一个 `F`-代数同态，而不仅仅是 `\mathscr{C}` 中的一个箭头。计算法则：

```
U (eval \ g) \cdot var = g \quad (68)
```

反射定律：

```
id = eval \ var \quad (69)
```

融合定律：

```
k \cdot eval \ g = eval (U k \cdot g) \quad (70)
```

请注意，计算定律适用于基础范畴 `\mathscr{C}`，而反射定律和融合定律适用于 `F-Alg(\mathscr{C})`。

通常情况下，有一种独特的方法将 `Free` 转化为一个函子，使得单位变量在 `A` 中是自然的：

```
U (Free \ h) \cdot var = var \cdot h
```

函子 `Free` 的箭头部分如下所示：

```
Free \ g = eval \ (var \cdot g)
```

函子融合定律：

```
eval \ g \cdot Free \ h = eval \ (g \cdot h)
```

代数 `com : \mathscr{C}(F(U(Free \ A)), U(Free \ A))` 在 `A` 中也是自然的。

```
U(Free \ h) \cdot com = com \cdot F(U(Free \ h))
```

这只是一个事实的重新表述 `Free h`: `Free A \rightarrow Free B` 是一个 `F`-代数同态。

作为一个例子，平方函子的自由代数 `Sq A = A \times A` 概括了从自然数的类型中抽象出来的二叉叶树的类型：`var` 创建一个叶子和 `com` 一个内部节点（参见例子 21 和练习 42）。

- *练习 30.* 每个伴随 `L \vdash R` 都会产生一个单子 `R \circ L`。这个练习要求你探索 `M = U \circ Free`，即所谓的自由单子 `F`。单子的单位是 `var: Id \rightarrow M`，它将一个变量嵌入到一个项中。单子的乘法，`join: M \circ M \rightarrow M`，实现了替换。使用 `eval` 定义 `join` 并证明单子定律（`\circ` 比 `\cdot` 的优先级更高）：
  ```
  join \cdot var \circ M = id_{M}, \quad join \cdot M \circ var = id_{M}, \quad join \cdot join \circ M = join \cdot M \circ join
  ```
  这些定律捕捉了替换的基本属性。请解释。

- 练习 31. 什么是函子 `Id` 的自由单子？常量函子 `K A = C` 的自由单子有用吗？

- 练习 32. 练习 6 要求你定义忘却函子 `U : Mon \rightarrow Set`，它忽略了 `Mon` 的附加结构。证明函子 `Free : Set \rightarrow Mon`，它将集合 `A` 映射到 `A` 上的自由幺半群，是 `U` 的左伴随。这个伴随的单位是熟悉的列表处理函数。哪些函数？

自由代数具有一些额外的结构。与乘积一样，我们没有一个单一的伴随，而是一族伴随，每个选择 `F` 对应一个伴随。自由代数的构造在基础函子 `F` 上是函子性的，并且操作在该函子中是自然的。与乘积相比，情况更加复杂，因为每个选择的 `F` 都会产生不同的代数范畴。我们需要一些基础设施来快速切换这些不同的范畴：

令人惊讶的是，构造 `(-)-Alg` 可以转化为一个逆变函子，类型为 `\mathscr{C}^{\mathscr{C}} \rightarrow \mathbf{Cat}^{\mathrm{op}}`：它将函子 `F` 发送到 `F`-代数的范畴，将自然变换 `\alpha: F \rightarrow G` 发送到函子 `\alpha-Alg : G-Alg \rightarrow F-Alg`，定义为 `\alpha-Alg \langle A, a\rangle = \langle A, a \cdot \alpha A\rangle` 和 `\alpha-Alg h = h`（作为一个例子，`\mu \alpha` 是一个类型为 `\langle\mu F, in\rangle \rightarrow \alpha-Alg \langle\mu G, in\rangle` 的 `F`-代数同态）。出现了一些证明义务。我们必须证明 `G`-代数同态 `h: A \rightarrow B` 也是一个类型为 `\alpha-Alg A \rightarrow \alpha-Alg B` 的 `F`-代数同态。

![](img/62590d51192b6f2b989ae11a432fb8aa_30_0.png)

此外，`(-)-Alg` 必须保持恒等性和组合性：

```
(id_{F})-Alg = Id_{F-Alg}
```
```
(\alpha \cdot \beta)-Alg = \beta-Alg \circ \alpha-Alg
```

证明很简单，因为函子 `(-)-Alg` 不改变代数的载体。这是一个值得特别关注的重要性质：`U_{F} \circ \alpha-Alg = U_{G}`。

![](img/62590d51192b6f2b989ae11a432fb8aa_30_1.png)

由于涉及到多个基础函子，我们已经用相应的函子对构造进行了索引。

借助这个新的机制，我们现在可以将融合定律 (70) 推广到不同类型的同态。假设 `\alpha: F \rightarrow G`，我们有：

```
U_{G} k \cdot U_{F}(\text{eval}_{F} g) = U_{F}(\text{eval}_{F}(U_{G} k \cdot g))
```

原始的融合定律存在于 `F-Alg(\mathscr{C})`，而这个定律存在于底层范畴 `\mathscr{C}`。证明中必须要用到性质 (77)。

![](img/62590d51192b6f2b989ae11a432fb8aa_30_2.png)

#### 2.6.5 关于 F* 和 μF 的关系

$$
\begin{aligned}
&= \{ \text{融合 (70)} \} \\
&U_F (\text{eval}_F (U_F (\alpha\text{-Alg}_k) \cdot g)) \\
&= \{ U_G = U_F \circ \alpha\text{-Alg} (77) \} \\
&U_F (\text{eval}_F (U_G k \cdot g))
\end{aligned}
$$

$\alpha\text{-Alg}$ 的应用可以看作是一个适配器。在计算中，代数是不可见的，它们可以通过使用提供的类型信息来显式表示。

现在让我们转向问题的核心。引入一个快捷方式来表示自由代数的载体是方便的：

$$
F^* = U_F \circ \text{Free}_F \ . \quad (79)
$$

这定义了一个函子，其箭头部分为 $F^* g = U_F (\text{eval}_F (\text{var}_F \cdot g))$。使用 $F^*$ 我们可以为构造函数分配更简洁的类型：$\text{var}_F : \mathcal{C}(A, F^* A)$ 和 $\text{com}_F : \mathcal{C}(F (F^* A), F^* A)$。

我们声称 $(-)^*$ 是一个高阶函子类型 $C \to C \to C$，将基本函子 $F$ 映射到所谓的自由单子函子 $F^*$。通常情况下，我们希望推导出箭头部分的定义，它将自然变换 $\alpha : F \to G$ 映射到自然变换 $\alpha^* : F^* \to G^*$。人们希望构造函数 $\text{var}_F : \mathcal{C}(A, F^* A)$ 和 $\text{com}_F : \mathcal{C}(F (F^* A), F^* A)$ 在 $F$ 中是自然的：

$$
\begin{aligned}
& \alpha^* A \cdot \text{var}_F = \text{var}_G \\
& \alpha^* A \cdot \text{com}_F = \text{com}_G \cdot \alpha (\alpha^* A)
\end{aligned}
$$

请注意，函子 $\lambda F . F (F^* A)$，其对箭头的作用是 $\lambda \alpha . \alpha (\alpha^* A) = \lambda \alpha . \alpha (\mu G) \cdot F (\alpha^* A)$，涉及到“应用函子” (7)。因此，第二个条件表达了箭头 $\alpha^* A$ 是类型为 $\text{Free } F A \to \alpha\text{-Alg}(\text{Free } G A)$ 的 $F$-同态的事实：

$$
\alpha^* A \cdot \text{com}_F = \text{com}_G \cdot \alpha (\mu G) \cdot F \alpha^* A
$$
$$
\iff \alpha^* A : \langle F^* A, \text{com}_F \rangle \to \langle G^* A, \text{com}_G \cdot \alpha (\mu G) \rangle
$$

为了推导 $\alpha^* A$ 的箭头部分，我们推理：

$$
\begin{aligned}
& \alpha^* A \cdot \text{var}_F = \text{var}_G \\
\iff & \{ \alpha^* A \text{ 是一个 } F\text{-同态，见上文} \} \\
& U_F (\alpha^* A) \cdot \text{var}_F = \text{var}_G \\
\iff & \{ \text{通用性质 (67)} \} \\
& \alpha^* A = \text{eval}_F \, \text{var}_G \\
\iff & \{ \text{eval}_F \, \text{var}_G \text{ 是一个 } F\text{-同态} \} \\
& \alpha^* A = U_F (\text{eval}_F \, \text{var}_G)
\end{aligned}
$$

有两点需要注意。首先，在第二步中，通用性质适用于 $\text{var}_G : A \to U_G (\text{Free}_G A) = A \to U_F (\alpha\text{-Alg} (\text{Free}_G A))$。其次，这些方程式存在于不同的类别中：最后一个方程式存在于 $\mathscr{C}$ 中，而倒数第二个方程式存在于 $\text{F-Alg}(\mathscr{C})$ 中。总结一下，高阶函子 $\alpha^*$ 的箭头部分被定义为：

$$
\alpha^* A = U_F (\text{eval}_F \, \text{var}_G) \ . \quad (80)
$$

转向证明，我们首先要证明 $\alpha^*$ 确实是自然的。假设 $h : \mathscr{C}(\hat{A}, \check{A})$，那么

$$
\begin{aligned}
G^* h \cdot \alpha^* \hat{A} &= \{ G^* (79) \text{ 和 } \alpha^* (80) \text{ 的定义} \} \\
U_G (\text{eval}_G (\text{var}_G \cdot h)) \cdot U_F (\text{eval}_F \, \text{var}_G) &= \{ \text{广义融合 (78)} \} \\
U_F (\text{eval}_F (U_G (\text{eval}_G (\text{var}_G \cdot h))) \cdot \text{var}_G)) &= \{ \text{计算 (68)} \} \\
U_F (\text{eval}_F (\text{var}_G \cdot h)) &= \{ \text{函子融合 (73)} \} \\
U_F (\text{eval}_F \, \text{var}_G \cdot \text{Free}_F h) &= \{ U_F \text{ 函子 (2)} \} \\
U_F (\text{eval}_F \, \text{var}_G) \cdot U_F (\text{Free}_F h) &= \{ \alpha^* (80) \text{ 和 } F^* (79) \text{ 的定义} \} \\
\alpha^* \check{A} \cdot F^* h
\end{aligned}
$$

像往常一样，我们推迟证明 $(-)^*$ 保留恒等性和组合性。

基函子融合定律表明：

$$
U_G (\text{eval}_G g) \cdot \alpha^* A = U_F (\text{eval}_F g) \circ \ . \quad (81)
$$

我们推理：

$$
\begin{aligned}
U_G (\text{eval}_G g) \cdot \alpha^* A &= \{ (-)^* \text{ 的定义 (80)} \} \\
U_G (\text{eval}_G g) \cdot U_F (\text{eval}_F \, \text{var}_G) &= \{ \text{广义融合 (78)} \} \\
U_F (\text{eval}_F (U_G (\text{eval}_G g) \cdot \text{var}_G)) &= \{ \text{计算 (68)} \} \\
U_F (\text{eval}_F g) \circ
\end{aligned}
$$

#### 练习 33

形式化香蕉分裂定律的对偶（涉及展开和余积）。

#### 2.6.6 香蕉分裂

伴随 $\text{Free} \dashv U$ 告诉我们很多关于代数范畴结构的信息。我们已经利用了左伴随保持初始对象的事实：$\text{Free } 0 \cong 0$。由于右伴随保持终结对象和积，我们还知道

$$
U 1 \cong 1 \ ,
$$
$$
U (B_1 \times B_2) \cong U B_1 \times U B_2 \ .
$$

由于 $U$ 是一个遗忘函子，我们可以利用这些性质来推导代数范畴中终结对象和积的定义。性质 (82) 表明最终代数由（这解决了练习 26）：

$$
1 = \langle 1, F 1 \to 1 \rangle \ .
$$

最终代数的作用是确定的，因为从 $F 1$ 到 $1$ 的箭头只有一个。从任何代数 $\langle A, a \rangle$ 到最终代数的唯一同态是简单的 $A \to 1$。同态条件 $(1 \leftarrow A) \cdot a = (1 \leftarrow F 1) \cdot F (1 \leftarrow A)$ 来自于融合。

同样，属性 (83) 确定了乘积代数的载体。为了确定它的作用，我们进行如下推理。积的投影也意味着 $U \text{outl} = \text{outl}$ 和 $U \text{outr} = \text{outr}$——这些是 (53) 的实例，假设在 (83) 中是相等而不是同构。换句话说，outl 和 outr 必须是 $F$-代数同态：$\text{outl} : \langle B_1 \times B_2, x \rangle \to \langle B_1, b_1 \rangle$ 和 $\text{outr} : \langle B_1 \times B_2, x \rangle \to \langle B_2, b_2 \rangle$，其中 $x$ 是待确定的作用。让我们计算一下。

$$
\begin{aligned}
& \text{outl} : \langle B_1 \times B_2, x \rangle \to \langle B_1, b_1 \rangle \land \text{outr} : \langle B_1 \times B_2, x \rangle \to \langle B_2, b_2 \rangle \\
\iff & \{ \text{同态条件} \} \\
& \text{outl} \cdot x = b_1 \cdot F \text{outl} \land \text{outr} \cdot x = b_2 \cdot F \text{outr} \\
\iff & \{ \text{通用性质 (8)} \} \\
& x = b_1 \cdot F \text{outl} \triangle b_2 \cdot F \text{outr}
\end{aligned}
$$

因此，代数的乘积被定义为：

$$
\langle B_1, b_1 \rangle \times \langle B_2, b_2 \rangle = \langle B_1 \times B_2, b_1 \cdot F \text{outl} \triangle b_2 \cdot F \text{outr} \rangle \ .
$$

还有一个最终的证明义务：我们必须证明中介箭头 $\triangle$ 将同态映射到同态映射。

$$
\begin{aligned}
f_1 \triangle f_2 : \langle A, a \rangle \to \langle B_1, b_1 \rangle \times \langle B_2, b_2 \rangle \\
\Leftarrow f_1 : \langle A, a \rangle \to \langle B_1, b_1 \rangle \land f_2 : \langle A, a \rangle \to \langle B_2, b_2 \rangle
\end{aligned}
$$

我们推理：

$$
\begin{aligned}
& (f_1 \triangle f_2) \cdot a \\
&= \{ \text{融合 (12)} \} \\
& f_1 \cdot a \triangle f_2 \cdot a \\
&= \{ \text{假设：} f_1 : \langle A, a \rangle \to \langle B_1, b_1 \rangle \land f_2 : \langle A, a \rangle \to \langle B_2, b_2 \rangle \} \\
& b_1 \cdot F f_1 \triangle b_2 \cdot F f_2 \\
&= \{ \text{计算 (9)-(10)} \} \\
& b_1 \cdot F (\text{outl} \cdot (f_1 \triangle f_2)) \triangle b_2 \cdot F (\text{outr} \cdot (f_1 \triangle f_2)) \\
&= \{ F \text{ 函子 (2)} \} \\
& b_1 \cdot F \text{outl} \cdot F (f_1 \triangle f_2) \triangle b_2 \cdot F \text{outr} \cdot F (f_1 \triangle f_2) \\
&= \{ \text{融合 (12)} \} \\
& (b_1 \cdot F \text{outl} \triangle b_2 \cdot F \text{outr}) \cdot F (f_1 \triangle f_2) \ .
\end{aligned}
$$

使用乘积代数我们可以证明香蕉分裂定律 [9]，这是一个重要的程序优化，它将双重树遍历替换为单一遍历。

$$
(b_1) \triangle (b_2) = (b_1 \cdot F \text{outl} \triangle b_2 \cdot F \text{outr}) : \langle \mu F, \text{in} \rangle \to \langle B_1, b_1 \rangle \times \langle B_2, b_2 \rangle
$$

左边的双重遍历转换为右边的单一遍历。（该定律被称为“香蕉分裂”，因为折叠括号就像香蕉一样，而 $\triangle$ 的发音是“分裂”。）该定律现在可以通过两种不同的方式进行证明：因为 $(b_1) \triangle (b_2)$ 是唯一的同态映射到乘积代数，以及因为 $(b_1 \cdot F \text{outl} \triangle b_2 \cdot F \text{outr})$ 是从初始代数到唯一的 $F$-代数同态映射。

#### 2.6.7 余自由余代数

自由代数的对偶是余自由余代数。在集合中，$U(\text{Cofree } A)$ 的元素是由 $F$ 确定的具有无限分支结构的树，其标签来自 $A$。余代数的作用，$\text{subtrees} : \mathcal{C}(U(\text{Cofree } A), F(U(\text{Cofree } A)))$，将一棵树映射为一个 $F$-结构的子树。将函子 $F$ 视为系统所有可能行为的静态描述。此外，还有一个操作 $\text{label} : \mathcal{C}(U(\text{Cofree } A), A)$ 用于提取（根节点的）标签。这个操作是通用的：对于每个 $f : \mathcal{C}(U A, B)$，都存在一个 $F$-余代数同态 $\text{trace } f : F\text{-Coalg}(A, \text{Cofree } B)$，使得

$$
f = \text{label} \cdot U g \iff \text{trace } f = g \ , \quad (84)
$$

对于所有的 $g : F\text{-Coalg}(A, \text{Cofree } B)$。将 coalgebra $A$ 视为一种状态类型，其动作是从状态到后继状态的映射。通用性质表达了给定起始状态的无限行为树是由状态的标记函数唯一确定的。顺便提一下，$\text{Cofree } A$ 的载体，记作 $F^\infty A$，也被称为 generalized rose tree。

举个例子，平方函子 $\text{Sq } A = A \times A$ 的 cofree coalgebra 泛化了分叉类型，将自然数类型抽象出来（参见 Exercise 43）。

#### 练习 34

组合 $U \circ \text{Cofree}$ 是函子 $F$ 的 cofree comonad。探索 $F = \text{Id}$ 和 $F = K$ 的结构，其中 $K$ 是常量函子。

由于右伴随保留最终对象，我们有 $\text{Cofree } 1 \cong \langle \nu F, \text{out} \rangle$ 并且因此 $F^\infty 1 = U (\text{Cofree } 1) \cong U \langle \nu F, \text{out} \rangle = \nu F$。换句话说，$\nu F$ 的元素是带有平凡标签的无限树。相反，自由余代数可以用最终余代数表示：$\langle F^\infty A, \text{subtrees} \rangle \cong \langle \nu F_A, \text{outr} \cdot \text{out} \rangle$ 其中 $F_A X = A \times F X$。

表 2 总结了本节讨论的伴随关系。

| 伴随 | 初始对象 | 终态对象 | 余积 | 积 | 一般余积 | 通用产品 | 指数到 | 自由代数 | 自由余代数 |
|---|---|---|---|---|---|---|---|---|---|
| L | 0 | $\Delta$ | $+$ | $\Delta$ | $\Sigma_{i \in I} . (-)_i$ | $\Delta$ | $- \times X$ | 自由 | $U$ |
| R | $\Delta$ | 1 | $\Delta$ | $\times$ | $\Delta$ | $\prod_{i \in I} . (-)_i$ | $(-)^X$ | $U$ | 自由 |
| $[-]$ | | | $\nabla$ | | $\nabla_{i \in I} . (-)_i$ | | $\wedge^\circ$ | 求值 | |
| $[-]$ | | | | $\Delta$ | $\Delta_{i \in I} . (-)_i$ | $\wedge$ | | 追踪 | |
| $\epsilon$ | $i$ | | $id \nabla id$ | $\langle \text{outl}, \text{outr} \rangle$ | | $\pi_{(-)}$ | 应用 | | 标签 |
| $\eta$ | $!$ | $\langle \text{inl}, \text{inr} \rangle$ | $\delta = id \wedge id$ | $\iota_{(-)}$ | | | 变量 | | |

### 2.7 余内达引理

本节介绍了一个重要的范畴工具：余内达引理。它与续延传递风格相关，并引出了一个重要的证明技巧，间接证明原则 [14]。

回顾一下，反变协变同态函子 $\mathcal{C}(-, X) : \mathcal{C}^\text{op} \to \text{Set}$ 将一个箭头 $f : \mathcal{C}(B, A)$ 映射为一个函数 $\mathcal{C}(f, X) : \mathcal{C}(A, X) \to \mathcal{C}(B, X)$。这个函数在 $X$ 上是自然的——这是恒等式 (5) 的重要性。此外，每一个类型为 $\mathcal{C}(A, -) \to \mathcal{C}(B, -)$ 的自然变换都可以表示为 $\mathcal{C}(f, -)$ 的像，其中 $f$ 是某个箭头。因此，我们有以下箭头和自然变换之间的同构关系。

$$
\mathcal{C}(B, A) \cong \mathcal{C}(A, -) \to \mathcal{C}(B, -)
$$

这个同构是更一般的结果的一个实例，被称为 Yoneda 引理 [8]。设 $H : \mathcal{C} \to \text{Set}$ 是一个集合值函子，那么

$$
H A \cong \mathcal{C} (A, -) \to H \ . \quad (85)
$$

（这个同构在 $H$ 和 $A$ 中是自然的。）下面的箭头是 Yoneda 同构的证明：

$$
\begin{aligned}
y_s X &= \lambda f : \mathcal{C} (A, X) . H f \, s \ \text{和} \\
y^\circ \alpha &= \alpha_A \, \text{id}_A \ . \quad (86)
\end{aligned}
$$

观察到 $y$ 只是 $H$ 的两个参数交换。很容易看出 $y^\circ$ 是 $y$ 的左逆。

$$
\begin{aligned}
y^\circ (y \, s) &= \{ \text{定义 } y^\circ (86) \text{ 的等式} \} \\
y \, \text{id}_A &= \{ \text{定义 } y (86) \text{ 的等式} \} \\
H \, \text{id}_A &= \{ H \text{ 函子 (2)} \} \\
s
\end{aligned}
$$

对于反方向，我们利用 $\alpha$ 的自然性，即 $H h \cdot \alpha_{\hat{X}} = \alpha_{\hat{X}} \cdot \mathcal{C} (A, h)$，或者以逐点的方式写为：$H h (\alpha_X g) = \alpha_X (h \cdot g)$，其中 $h : \mathcal{C}(X, X')$ 和 $g : \mathcal{C}(A, X)$。

$$
\begin{aligned}
y (y^\circ \alpha) X &= \{ \text{定义 } y (86) \text{ 的等式} \} \\
\lambda f . H f (y^\circ \alpha) &= \{ \text{定义 } y^\circ (86) \text{ 的等式} \} \\
\lambda f . H f (\alpha_A \text{id}_A) &= \{ \alpha \text{ 是自然变换：} H h (\alpha_{\hat{X}} g) = \alpha_{\hat{X}} (h \cdot g) \} \\
\lambda f . \alpha_X (f \cdot \text{id}_A) &= \{ \text{identity} \} \\
\lambda f . \alpha_X f &= \{ \text{extensionality}—\alpha_X \text{ 是一个函数} \} \\
\alpha_X
\end{aligned}
$$

此外，同构简化为 $y g = \mathcal{L}(g, -)$ 作为一个快速计算显示。

$$
\mathcal{L} (g, X) f = \mathcal{L}(g, X)
$$

此外，同构简化为 $y g = \mathcal{L}(-, g)$。

这些特殊情况引出了间接证明的原则。

$$
f = g \iff \mathcal{L}(f, -) = \mathcal{L}(g, -) \quad (87)
$$
$$
f = g \iff \mathcal{L}(-, f) = \mathcal{L}(-, g) \quad (88)
$$

我们不直接证明 $f$ 和 $g$ 的相等性，而是展示它们的 Yoneda 图像 $y f$ 和 $y g$ 的相等性。

当我们讨论指数（见第 2.5 节）时，我们注意到有一种将指数 $B^X$ 转化为双函数的唯一方法，从而得到双射。

$$
\Lambda : \mathcal{L}(A \times X, B) \cong \mathcal{L}(A, B^X) : \Lambda^\circ \quad (89)
$$

也是自然的 $X$。这个事实的证明基本上使用了 Yoneda 引理。回忆一下，如果在每个参数上都是自然的，那么在 $n$ 元函子之间的变换也是自然的。设 $p : \mathcal{C}(X, X)$，那么自然性条件 (89) 意味着
```
$\mathscr{C}(-, B^p) \cdot \Lambda = \Lambda \cdot \mathscr{C}(- \times p, B)$
$\Longleftrightarrow \{ \text{伴随性：} \quad \Lambda \cdot \Lambda^\circ = id \text{ 和 } \quad \Lambda^\circ \cdot \Lambda = id \ (27) \ \}$
$\mathscr{C}(-, B^p) = \Lambda \cdot \mathscr{C}(- \times p, B) \cdot \Lambda^\circ$
$\Longleftrightarrow \{ \text{Yoneda 引理：} \quad \mathscr{C}(B^{\hat{X}}, B^{\hat{X}}) \cong \mathscr{C}(-, B^{\hat{X}}) \to \mathscr{C}(-, B^{\hat{X}}) \ (85) \ \}$
$y^\circ (\mathscr{C}(-, B^p)) = y^\circ (\Lambda \cdot \mathscr{C}(- \times p, B) \cdot \Lambda^\circ)$
$\Longleftrightarrow \{ y^\circ \text{的定义} \}$
$\mathscr{C}(-, B^p) B^{\hat{X}} id = (\Lambda \cdot \mathscr{C}(- \times p, B) \cdot \Lambda^\circ) B^{\hat{X}} id$
$\Longleftrightarrow \{ \text{自然变换的组合} \ \}$
$\mathscr{C}(-, B^p) B^{\hat{X}} id = (\Lambda \cdot \mathscr{C}(B^{\hat{X}} \times p, B) \cdot \Lambda^\circ) id$
$\Longleftrightarrow \{ \text{同态函子的定义 (6) } \ \}$
$B^p = \Lambda (\Lambda^\circ id \cdot (B^{\hat{X}} \times p))$
$\Longleftrightarrow \{ \text{应用 } = \Lambda^\circ id \text{ (表 1) } \quad \}$
$B^p = \Lambda (\text{应用 } \cdot (B^{\hat{X}} \times p)) \ .$
```
反射定律 (42) 意味着 $B (-)$ 保留了恒等性。由于自然性条件 (89) 唯一确定了 $B (-)$ 对箭头的作用，它还保留了组合：
```
$\mathscr{C}(-, B^{p \cdot q})$
$= \{ \text{自然性条件 (89) } \qquad \qquad \}$
$\Lambda \cdot \mathscr{C}(- \times (p \cdot q), B) \cdot \Lambda^\circ$
$= \{ A \times - \text{协变函子和 } \mathscr{C}(-, B) \text{逆变函子 } \ \}$
$\Lambda \cdot \mathscr{C}(- \times q, B) \cdot \mathscr{C}(- \times p, B) \cdot \Lambda^\circ$
$= \{ \text{自然性条件 (89) } \qquad \qquad \}$
$\Lambda \cdot \mathscr{C}(- \times q, B) \cdot \Lambda^\circ \cdot \mathscr{C}(-, B^p)$
$= \{ \text{自然性条件 (89) 和伴随 } \Lambda \cdot \Lambda^\circ = id \ (27) \ \}$
$\mathscr{C}(-, B^q) \cdot \mathscr{C}(-, B^p)$
$= \{ \mathscr{C}(A, -) \text{ 协变函子 } \qquad \qquad \}$
$\mathscr{C}(-, B^q \cdot B^p) \ .$
```
应用间接证明原理 (88)，我们得出 $B^{p \cdot q} = B^q \cdot B^p$ 的结论。

#### 练习 35
将上述论证推广到具有参数的任意伴随。设 $\mathbf{L} : \mathscr{C} \leftarrow \mathscr{D} \times_X$ 为一个双函子，为了清晰起见，写作 $\mathbf{L} \mathscr{X} A$，使得部分应用 $\mathbf{L}_X : \mathscr{C} \leftarrow \mathscr{D}$ 对于每个选择的 $X : X$，都有一个右伴随 $\mathbf{R}_X : \mathscr{C} \to \mathscr{D}$：
```
$[-] : \mathscr{C}(\mathbf{L}_X A, B) \cong \mathscr{D}(A, \mathbf{R}_X B) \ .$ (90)
```
- 证明存在一种唯一的方式将 R 转化为一个类型为 $\mathscr{X}^{\text{op}} \times \mathscr{C} \to \mathscr{D}$ 的双函子，使得双射 (90) 在所有三个变量 $A, B$ 和 $X$ 上都是自然的。
![](img/62590d51192b6f2b989ae11a432fb8aa_40_0.png)
- 解释为什么 $\text{R}_X$ 在参数 $X$ 上必然是逆变的。
- 设 $\eta_X: \text{Id} \to \text{R}_X \circ \text{L}_X$ 为带有参数的伴随的单位。单位 $\eta$ 的哪个性质对应于双射 (90) 在 $X$ 上的自然性？（单位在 $X$ 上不是自然的，因为 $\text{R}_X \circ \text{L}_X$ 在 $X$ 上不是函子性的。为什么？）

## 3 个算法的伴随

在这些讲义的第一部分中，我们已经看到每个基本的‘数据结构’都是由一个伴随产生的。在第二部分中，我们将注意力转向‘算法’。我们的目标是为一大类递归方程提供精确的语义——这些方程可能在 Haskell 程序中出现。

第二部分的组织如下。第 3.1 节回顾了在第 2.6 节中介绍的传统折叠和展开。我们采用了一种稍微非标准的方法，并将它们重新引入为所谓的 Mendler 风格方程的解决方案。第 3.2 节将这些方程推广为伴随方程，并演示了许多 Haskell 函数都属于这个范畴。第 3.3 节将伴随方程专门化为各种基本的伴随关系，并探索了由此产生的递归方案。第 3.4 节发展了伴随折叠的计算属性。与它们的普通对应物一样，它们享有反射、计算和融合定律。

对函数式编程语言 Haskell [15] 的一些了解是有用的，因为正式的开发与一系列的编程示例相伴而行。

### 3.1 不动点方程

在本节中，我们稍微介绍了数据类型的语义，但有一点不同。以下两个 Haskell 程序作为运行示例。

**示例 1。** 数据类型 $Bush$ 模拟了二叉叶树，这是一种表示非空自然数序列的方式。
```haskell
data Bush = Leaf Nat | Fork (Bush, Bush)
```
类型 $(A, B)$ 是 Haskell 语法中的笛卡尔积 $A \times B$。

```haskell
total :: Bush -> Nat
total (Leaf n) = n
total (Fork (l, r)) = total l + total r
```

这是一个典型的 fold 的例子，它是一个消耗数据的函数。

**示例 2。** 类型 Tree 捕捉分叉，无限自然数二叉树。
（分叉是将状态或动作分为两个分支的过程。）
```haskell
data Tree = Branch (Tree, Nat, Tree)
```
调用 `generate 1` 构建一个无限树，标记为从 1 开始的自然数。
```haskell
generate :: Nat -> Tree
generate n = Branch (generate (2 * n + 0), n, generate (2 * n + 1))
```

这是一个典型的展开的例子，一个产生数据的函数。

类型 Bush 和 Tree 以及函数 total 和 generate 都是通过递归方程给出的。一开始，这些方程是否有解以及解是否唯一都不清楚。习惯上，将解递归方程的问题重新表述为一个不动点问题：形式为 $x = \Psi x$ 的递归方程隐式地定义了一个函数 $\Psi$，即递归方程的基函数。基函数的不动点就是递归方程的解，反之亦然。

考虑定义 Bush 的类型方程，它的基本函数或者说它的基本函子由以下给出：
```haskell
data Bush b = Leaf Nat | Fork (b, b)
instance Functor Bush where
    fmap f (Leaf n) = Leaf n
    fmap f (Fork (l, r)) = Fork (f l, f r)
```
我们采用的约定是将基本函子命名为底层类型的名称，使用粗体字体表示前者，使用此字体表示后者。Bush 的类型参数标记了递归组件。在 Haskell 中，functor 的对象部分由 data 声明定义；箭头部分由 Functor 实例给出。

使用算术符号 Bush 被写作 Bush = Nat + B × B。

所有基于一阶数据类型声明（和积的和，无函数类型）的函子都有两个极端不动点：初始 F-代数 $(\mu F, in)$ 和最终 F-余代数 $(\nu F, out)$，其中 $F: \mathscr{C} \to \mathscr{C}$ 是所讨论的函子（第 2.6 节）。一些编程语言，如 Charity [16] 或 Coq [17]，允许用户在初始解和最终解之间进行选择。数据类型声明被标记为归纳或余归纳。Haskell 不是其中之一。由于 Haskell 的基础范畴是 S Epo，即完全偏序范畴和严格连续函数的范畴，并且初始代数和最终余代数实际上是相同的 [18, 19] —— 进一步的背景知识在本节末尾提供。相比之下，在集合 Set 中，归纳类型的元素是有限的，而余归纳类型的元素可能是无限的。从操作上看，归纳类型的元素可以在有限的步骤序列中构造，而余归纳类型的元素允许任意有限的观察序列。

转向我们的运行示例，我们将 Bush 视为一个初始代数——尽管归纳和余归纳树都同样有用。对于 Tree，只有余归纳的解读是有用的，因为在集合 Set 中，树的基本函子的初始代数是空集。

**定义 3。** 在 Haskell 中，初始代数和最终余代数可以定义如下。
```haskell
newtype μF = In { in° :: F (μF) }
newtype νF = Out { out :: F (νF) }
```
这些定义使用 Haskell 的记录语法引入了解构器 `in` 和 `out` 除了构造器 `In` 和 `Out` 之外。新类型声明确保 $\mu F$ 和 $F(\mu F)$ 在运行时共享相同的表示，对于 $\nu F$ 和 $F(\nu F)$ 也是如此。换句话说，构造器和解构器是无操作的。当然，由于在 Haskell 中初始代数和最终余代数重合，它们可以通过单个 `newtype` 定义来定义。然而，由于我们希望将 Haskell 用作集合的元语言，我们将它们保持分开。

为了实现对 total 的语义，让我们首先将其定义调整为新的“两级类型” $\mu \text{Bush}$。这个术语归功于 [20]；一个级别描述数据的结构，另一个级别将递归节点联系在一起。
```haskell
total :: μ Bush -> Nat
total (In (Leaf n)) = n
total (In (Fork (l, r))) = total l + total r
```
现在，如果我们抽象出递归调用，我们得到一个非递归基本函数，类型为 $(\mu \text{Bush} \to \text{Nat}) \to (\mu \text{Bush} \to \text{Nat})$。与函子一样，我们采用的约定是基本函数以底层函数命名，前者使用粗体字体，后者使用此字体。
```haskell
total :: (μ Bush -> Nat) -> (μ Bush -> Nat)
total total (In (Leaf n)) = n
total total (In (Fork (l, r))) = total l + total r
```
这种类型的函数可能有很多固定点——考虑一个极端的例子，即恒等基函数，它有无限多个固定点。

有趣的是，如果我们额外删除构造函数 `In`，歧义的问题就会消失。
```haskell
total :: ∀x. (x -> Nat) -> (Tree x -> Nat)
total total (Leaf n) = n
total total (Fork (l, r)) = total l + total r
```
基函数的类型在递归调用的参数中变成了多态的。我们将在下一节中展示，这种类型保证了 total
```haskell
total :: μ Tree -> Nat
total s = total total s
```
在方程中，它在某种意义上是良定义的，因为方程只有一个解。

对类型 Tree 和函数 generate 应用类似的转换，我们得到
```haskell
data Tree tree = Branch (tree, Nat, tree)
generate :: ∀x. (Nat -> x) -> (Nat -> Tree x)
generate generate n = Branch (generate generate (2 * n + 0), n, generate generate (2 * n + 1))
generate :: Nat -> ν Tree
generate n = Out (generate generate n).
```
再次，基本函数具有多态类型，保证了递归函数的良定义性。

抽象出语法的具体细节，这些例子表明了对形式为固定点方程的考虑。
$x \cdot in = \Psi x$，并且对偶地 $out \cdot x = \Psi x$，
其中未知变量 $x$ 的类型在左边是 $\mathscr{C}(\mu F, A)$，在右边是 $\mathscr{C}(A, \nu G)$。

上述的 Haskell 定义是这些方程的逐点版本：$x(In\ a)=\Psi x\ a$ 和 $x\ a = Out(\Psi x\ a)$。通过这种形式定义的箭头被称为 Mendler 风格的折叠和展开，因为它们最初是在类型理论的背景下由 Mendler [21] 引入的。通常我们会省略限定词，简称解决方案为折叠和展开。实际上，语言的滥用是合理的，因为每个 Mendler 风格的方程都等价于标准（不）折叠的定义方程。接下来我们将首先考虑折叠。

#### 3.1.1 初始不动点方程
让 $\mathscr{C}$ 是一些基本类别，让 $F: \mathscr{C} \to \mathscr{C}$ 是一些自函子。一个未知数的初始不动点方程在 $x: \mathscr{C}(\mu F, A)$ 具有以下句法形式
$x \cdot in = \Psi x$
其中基本函数 $\Psi$ 的类型为
$\mathscr{C}(X, A) \to \mathscr{C}(FX, A)$。
在不动点方程 (92) 中，自然变换 $\Psi$ 被实例化为初始代数：$x \cdot in = \Psi (\mu F) x$。为了可读性，我们通常省略自然变换的“类型参数”。下面的图显示了所涉及的类型。
![](bbox=[416, 176, 592, 272])

自然性条件可以看作是受保护的析构条件 [22] 的语义对应物。如果我们将等式 $in: \mathrm{F}(\mu \mathrm{F}) \cong \mu \mathrm{F}$ 中的等价关系移动到右侧，则可以看到这一点：$x = \psi x \cdot in^{\circ}$。这里 $in^{\circ}$ 是保护递归调用的析构函数。该方程具有直观的操作解读。对 $x$ 的参数进行析构，得到一个类型为 $\mathrm{F}(\mu \mathrm{F})$ 的元素。然后，基本函数 $\psi$ 对 $\mathrm{F}$ -结构进行操作，可能将其第一个参数，即 $x$ 的递归调用，应用于类型为 $\mu \mathrm{F}$ 的元素。这些元素是原始参数的适当子项——请记住，$\mathrm{F}$ 的类型参数标记了递归组件。 $\psi$ 的自然性确保仅这些子项可以传递给递归调用。

这是否意味着 $x$ 是终止的？终止是一个操作性概念；如何将这个概念转化为一个指示性设置取决于底层范畴。我们的主要目标是证明方程 (92) 有一个唯一解。

在 Set 中工作时，这个结果意味着方程有一个解，而且是一个总函数。此外，$x = \psi x \cdot in^{\circ}$ 的操作性解读表明，$x$ 是终止的，因为归纳类型的元素只能被有限次地析构。（根据求值策略，这个论断也受到 F-结构本身是有限的条件的限制。）另一方面，如果底层范畴是 SCpo，那么解是一个连续函数，它不一定对所有输入都终止，因为 SCpo 中的初始代数可能包含无限元素。

尽管 total 的定义很好地适应了上述框架，但以下程序却没有。

**例子 4。** 自然性条件是充分但不必要的，二进制增量的例子证明了这一点。
```haskell
data Nat = N | O Nat | I Nat
succ :: Nat -> Nat
succ N = I N
succ (O b) = I b
succ (I b) = O (succ b)
```
与 total 的情况一样，我们将数据类型分为两个层次。
```haskell
type Nat = μ Nat
data Nat nat = N | O nat | I nat
instance Functor Nat where
    fmap f (N) = N
    fmap f (S b) = S (f b)
    fmap f (J b) = J (f b)
```
在集合中，继承函数的实现明显是终止的。然而，相关的基本函数
```haskell
succ :: (Nat -> Nat) -> (Nat -> Nat)
succ succ (N) = In (I (In N))
succ succ (S b) = In (I b)
succ succ (J b) = In (S (succ b))
```
缺乏自然性。从某种意义上说，它的类型太具体了，因为它揭示了递归调用传递了一个二进制数。对手可以利用这些信息，将终止的程序变成非终止的程序：
```haskell
bogus :: (Nat -> Nat) -> (Nat -> Nat)
bogus succ (N) = In (I (In N))
bogus succ (S b) = In (I b)
bogus succ (J b) = Succ (In (J b)) .
```
我们将在第 3.3.2 节（例子 19）中回到这个例子。
> □
转向唯一性的证明，让我们详细说明基本函数 $\Psi$ 的自然性质。使用同态函子的定义（6），这展开为
$\Psi f \cdot F h = \Psi (f \cdot h) , \ (93)$
对于所有箭头 $f : \mathscr{C}(X_2, A)$。这个性质特别意味着 $\Psi$ 完全由其对 id 的映射确定，即 $\Psi h = \Psi id \cdot F h$。现在，为了证明方程 $x \cdot in = \Psi x$ (92) 有一个唯一的解，我们证明如果且仅如果 $x$ 是一个标准折叠，那么 $x$ 是一个解。
```
x · in = Ψ x
⇔ { Ψ 是自然的 (93) }
x · in = Ψ id · F x
⇔ { 标准折叠的唯一性属性 (54) }
x = (Ψ id)
```
通过重载香蕉括号，固定点方程的唯一解 $x \cdot in = \Psi x$ (92) 被写作 $(\Psi)$。

让我们更深入地探索标准折叠和 Mendler 风格折叠之间的关系。上面的证明依赖于 $\Psi$ 的类型与 $\mathscr{C}(F A, A)$，即 F-代数的类型同构。
$\mathscr{C}(F A, A) \cong (\forall X : \mathscr{C} . \mathscr{C}(X, A) \to \mathscr{C}(F X, A))$。

箭头和自然变换之间的这种双射是 Yoneda 引理 (第 2.7 节) 的一个实例，其中反变函子 $H: \mathcal{C}^{op} \to \text{Set}$ 由 $H = \mathcal{C}(F-, A)$ 给出。因此，Mendler 风格的折叠和标准折叠通过 $(\psi \Psi) = (y \circ \Psi) = (\Psi \ \text{id})$ 和 $(\lambda x . a \cdot F x) = (y a) = (a)$ 相关。

例子 1。计算自然数 Bush 的总和的标准折叠是 $(\text{id} \nabla \text{plus})$，参见第 2.6.1 节。以逐点方式编写的代数 $\text{id} \nabla \text{plus}$ 为：

```haskell
total : Bush Nat → Nat
total (Leaf n) = n
total (Branch left right) = left + right
```

代数和基本函数之间的关系是 $\text{sum} = \text{sum id}$ 和 $\text{sum} \text{sum} = \text{sum} \text{fmap} \text{sum}$，这意味着 $(\text{sum}) = (\text{sum})$。

#### 3.1.2 最终不动点方程

前一节的发展对偶到最终余代数。为了完整起见，让我们详细说明细节。
未知数 $x: \mathcal{C}(A, \nu G)$ 的最终不动点方程具有以下形式

$$
\text{out} \cdot x = \Psi x \quad (94)
$$

其中基本函数 $\Psi$ 的类型为

$$
\mathcal{C}(A, X) \to \mathcal{C}(A, GX) .
$$

通过重载镜头括号，(94) 的唯一解记为 $[\Psi]$。在 $\text{Set}$ 中，自然性条件捕捉到了由构造函数保护的条件 [22]，确保了生产力。如果我们将同构移动到右侧，这一点可以更清楚地看到：$x = \text{out}^\circ \cdot \Psi x$。这里 $\text{out}^\circ$ 是保护递归调用的构造函数。基本函数 $\Psi$ 必须生成一个 $G(\nu G)$ 结构。为了创建类型为 $\nu G$ 的递归组件，基本函数 $\Psi$ 可以使用它的第一个参数，即 $x$ 的递归调用。然而，$\Psi$ 的自然性保证这些调用只能在受保护的位置进行。

$\Psi$ 的类型与 $\mathcal{C}(A, GA)$ 的同构，即 $G$-余代数的类型：

$$
\mathcal{C}(A, GA) \cong (\forall X:\mathcal{C}.\mathcal{C}(A,X) \to \mathcal{C}(A,GX))^\circ .
$$

再次，这是 Yoneda 引理的一个实例：现在 $H = \mathcal{C}(A, G-)$ 是一个协变函子 $H:\mathcal{D} \to \text{Set}$。

例子 2。构造一个无限自然数树的标准展开是 $[\text{shift}_0 \triangle \text{id} \triangle \text{shift}_1]$，参见第 2.6.2 节。以逐点方式写的余代数 $\text{shift}_0 \triangle \text{id} \triangle \text{shift}_1$ 读作 $\text{generate} : \text{Nat} \to \text{Tree Nat}$。$\text{generate } n$：

```haskell
generate n = Branch (2*n+0, n, 2*n+1)
```

共代数和基础函数通过 $\text{unfold} = \text{unfold id}$ 和 $\text{unfold gen} = \text{fmap gen} \cdot \text{unfold}$ 相关，这意味着 $[\text{unfold}] = [\text{unfold}]$。

在接下来的章节中，我们将展示定点方程是非常通用的。比起一开始可能想的更多函数适用于这个范围。

#### 3.1.3 互相递归类型

在 Haskell 中，数据类型可以通过互相递归来定义。

例子 5。想象一个简单的命令式编程语言。表达式和语句的抽象语法通常通过互相类型递归来定义（这是一个非常简化的例子）。

```haskell
data Expr = Var Var | Block (Stmt, Expr)
data Stmt = Assign (Var, Expr) | Seq (Stmt, Stmt)
```

由于函数遵循形式，消耗抽象语法树的函数通常通过相互值递归来定义。

```haskell
type Vars = Set Var
varsExpr :: Expr → Vars
varsExpr (Var x) = {x}
varsExpr (Block (s, e)) = varsStmt s ∪ varsExpr e

varsStmt :: Stmt → Vars
varsStmt (Assign (x, e)) = {x} ∪ varsExpr e
varsStmt (Seq (s_1, s_2)) = varsStmt s_1 ∪ varsStmt s_2
```

这些函数确定表达式或语句的变量，假设存在适当的集合类型 $\text{Set}$，具有操作 $\{-\}$ 和 $\cup$。

我们能否将上述定义适应前一节的框架中？是的，我们只需要选择一个合适的基础范畴：在这种情况下，是一个乘积范畴（第 2.2.2 节）。表达式和语句的基础函子是一个自函子，作用于乘积范畴上：

$$
\text{Grammar } \langle A, B \rangle = \langle \text{Var} + B \times A, \text{Var} \times A + B \times B \rangle .
$$

Haskell 类型 $\text{Expr}$ 和 $\text{Stmt}$ 然后成为定点的组成部分：$\mu \text{Grammar} = \langle \text{Expr, Stmt}\rangle$。函数 $\text{varsExpr}$ 和 $\text{varsStmt}$ 相应地处理：我们将它们捆绑成一个单一的箭头

$$
\text{vars} = \langle \text{varsExpr}, \text{varsStmt} \rangle : (\mathcal{C} \times \mathcal{C})(\mu \text{Grammar}, \langle \text{Vars, Vars}\rangle) .
$$

下面的计算明确说明了初始的定点方程
在 $\mathcal{C} \times \mathcal{D}$ 中对应于两个方程，一个在 $\mathcal{C}$ 中，一个在 $\mathcal{D}$ 中。

$$
\begin{aligned}
x \cdot \text{in} &= \Psi x : (\mathcal{C} \times \mathcal{D})(\mathbf{F}(\mu\mathbf{F}), \langle A_1, A_2 \rangle) \\
&\iff \{\text{surjective pairing: } f = \langle \text{Outl } f, \text{Outr } f \rangle \} \\
\langle \text{Outl } x, \text{Outr } x \rangle \cdot \langle \text{Outl } \text{in}, \text{Outr } \text{in} \rangle &= \Psi \langle \text{Outl } x, \text{Outr } x \rangle \\
&\iff \{\text{set } x_1 = \text{Outl } x, x_2 = \text{Outr } x \text{ and } \text{in}_1 = \text{Outl } \text{in}, \text{in}_2 = \text{Outr } \text{in} \} \\
\langle x_1, x_2 \rangle \cdot \langle \text{in}_1, \text{in}_2 \rangle &= \Psi \langle x_1, x_2 \rangle \\
&\iff \{\text{definition of composition in } \mathcal{C} \times \mathcal{D} \} \\
\langle x_1 \cdot \text{in}_1, x_2 \cdot \text{in}_2 \rangle &= \Psi \langle x_1, x_2 \rangle \\
&\iff \{\text{surjective pairing: } f = \langle \text{Outl } f, \text{Outr } f \rangle \} \\
\langle x_1 \cdot \text{in}_1, x_2 \cdot \text{in}_2 \rangle &= \langle \text{Outl } (\Psi \langle x_1, x_2 \rangle), \text{Outr } (\Psi \langle x_1, x_2 \rangle)) \rangle
\end{aligned}
$$

基本函数 $\Psi_1$ 和 $\Psi_2$ 都是参数化的，参数分别为 $x_1$ 和 $x_2$。除此之外，语法形式与标准的固定点方程相同。

将例子 5 的方程式转化为这种形式是一个简单的练习：

定义 6。在 Haskell 中，互递归类型可以如下建模。

```haskell
newtype μ1 f1 f2 = In1 { in1° : f1 (μ1 f1 f2) (μ2 f1 f2) }
newtype μ2 f1 f2 = In2 { in2° : f2 (μ1 f1 f2) (μ2 f1 f2) }
```

由于 Haskell 在类型层面上没有对偶的概念，也就是说，没有乘积种类，我们必须对类型构造函数进行柯里化：$\mu_1 f_1 f_2 = \text{Outl } (\mu \langle f_1, f_2 \rangle)$ 和 $\mu_2 f_1 f_2 = \text{Outr } (\mu \langle f_1, f_2 \rangle)$。

例子 7。表达式和语句的基本函子是

```haskell
data ExprStat = Var | Block (Stmt, Expr)
data ExprStat = Assign | Seq (Stmt, Stmt)
```

由于所有的 Haskell 函数都属于同一个范畴，我们必须用范畴 $\mathcal{C}$ 中的箭头对来表示 $\mathcal{C} \times \mathcal{C}$ 中的箭头对。

```haskell
varsExpr :: ∀ x1 x2 . (x1 → Vars, x2 → Vars) → (Expr x1 x2 → Vars)
varsExpr (varsExpr, varsStat) (Var x) = {x}
varsExpr (varsExpr, varsStat) (Block (s, e)) = varsStat s ∪ varsExpr e

varsStat :: ∀ x1 x2 . (x1 → Vars, x2 → Vars) → (Stat x1 x2 → Vars)
varsStat (varsExpr, varsStat) (Assign (x, e)) = {x} ∪ varsExpr e
varsStat (varsExpr, varsStat) (Seq (s1, s2)) = varsStat s1 ∪ varsStat s2
```

变量表达式和变量语句的定义与上述方案完全匹配。

```haskell
varsExpr :: μ1 ExprStat → Vars
varsExpr (In1 e) = varsExpr (varsExpr, varsStat) e
varsStat :: μ2 ExprStat → Vars
varsStat (In2 s) = varsStat (varsExpr, varsStat) s
```

由于这两个方程等价于一个在 $\mathcal{C} \times \mathcal{C}$ 中的初始不动点方程，它们确实有唯一解。

$$
\begin{aligned}
&\Longleftrightarrow \{\text{set } \Psi = \text{Outl} \circ \Psi \text{ and } \Psi_2 = \text{Outr} \circ \Psi \} \\
&\langle x_1 \cdot \text{in}_1, x_2 \cdot \text{in}_2 \rangle = \langle \Psi_1 \langle x_1, x_2 \rangle, \Psi_2 \langle x_1, x_2 \rangle \rangle \\
&\Longleftrightarrow \{\text{在 } \mathcal{C} \times \mathcal{D} \text{ 中的箭头相等 }\} \\
&x_1 \cdot \text{in}_1 = \Psi_1 \langle x_1, x_2 \rangle : \mathcal{C} (\text{Outl} (\text{F}(\mu\text{F})), A_1) \text{ and} \\
&x_2 \cdot \text{in}_2 = \Psi_2 \langle x_1, x_2 \rangle : \mathcal{D} (\text{Outr} (\text{F}(\mu\text{F})), A_2)
\end{aligned}
$$

处理相互递归的数据类型和相互递归函数不需要新的理论。通过对偶性，对于最终余代数也是如此。

对于最终不动点方程，我们有以下对应关系。

$$
\text{out} \cdot x = \Psi x \iff \text{out}_1 \cdot x_1 = \Psi_1 \langle x_1, x_2 \rangle \text{ and } \text{out}_2 \cdot x_2 = \Psi_2 \langle x_1, x_2 \rangle
$$

#### 3.1.4 类型函子

在 Haskell 中，数据类型可以通过类型进行参数化。

例子 8。随机访问列表的类型 [23] 由以下给出

```haskell
data Array a = Null | Zero (Array (a, a)) | One (a, Array (a, a))
instance Functor Array where
  fmap f Null = Null
  fmap f (Zero s) = Zero (fmap (f × f) s)
  fmap f (One (a, s)) = One (f a, fmap (f × f) s)
  (×) :: (a → b) → (c → d) → ((a, c) → (b, d))
  (f × g) (a, b) = (f a, g b)
```

类型 Array 是所谓的嵌套数据类型 [24]，因为类型参数在递归调用中从 $a$ 变为 $(a, a)$。随机访问列表是一种数值表示，一种模拟数字系统的容器类型，这里是二进制数。

```haskell
size :: ∀ a . Array a → Nat
size (Null) = 0
size (Zero s) = 2 * size s + 0
size (One (a, s)) = 2 * size s + 1
```

函数 size 计算随机访问列表的大小，说明了随机访问列表和二进制数之间的对应关系。定义需要多态递归 [25]，因为递归调用的类型为 $\text{Array} (a, a) \to \text{Nat}$，这是声明类型的一个替代实例。

我们能将上述定义放入 3.1.1 节的框架中吗？再次，答案是肯定的。我们只需要选择一个合适的基础范畴：这次是一个函子范畴（2.2.3 节）。Array 的基础函子是一个函子范畴中的自函子：

$$
\text{Array } F A = 1 + F (A \times A) + A \times F (A \times A) .
$$

二阶函子 Array 将一个函子映射到另一个函子。由于它的不动点 $\text{Array} = \mu \text{Array}$ 存在于一个函子范畴中，对于随机访问列表的折叠必然是自然变换。函数 size 是一个自然变换，因为我们可以给它赋予以下类型：

$$
\text{size} : \mu \text{Array} \to \mathcal{K} \text{Nat} ,
$$

其中 $\mathcal{K} : \mathcal{D} \to \mathcal{D}^\mathcal{C}$ 是一个常量函子，定义为 $KA B = A$。同样，我们可以在 Haskell 中重复这个发展过程。

定义 9. 第二阶初代代数和最终余代数的定义与定义 3 相同，只是多了一个类型参数。

```haskell
newtype μf a = In \{ in° : f(μf) a \}
newtype νf a = Out° \{ out : f(νf) a \}
```

为了捕捉到 $\mu f$ 和 $\nu f$ 都是函子的事实，只要 $f$ 是一个二阶函子，我们就需要对 Haskell 2010 类系统进行扩展。

```haskell
instance (∀x . Functor x) ⇒ Functor (f x) ⇒ Functor (μf) where
  fmap f (In s) = In (fmap f s)
```

```haskell
instance (∀x . Functor x) ⇒ Functor (f x) ⇒ Functor (νf) where
  fmap f (Out° s) = Out° (fmap f s)
```

这些声明使用所谓的多态谓词 [26]，精确地捕捉了 $f$ 将函子映射到函子的要求。不幸的是，这个扩展还没有被实现。它可以在 Haskell 2010 中模拟 [27]，但是生成的代码有些笨拙。或者，可以使用“递归字典”

```haskell
instance Functor (f(μf)) ⇒ Functor (μf) where
  fmap f (In s) = In (fmap f s)
instance Functor (f(νf)) ⇒ Functor (νf) where
  fmap f (Out° s) = Out° (fmap f s)
```

并依赖于编译器来解决递归结构 [28]。

让我们将定点方程特化为函子范畴。

$$
\begin{aligned}
x \cdot \text{in} &= \Psi x \\
&\iff \{\text{D}^\mathcal{C} \text{中箭头的等式}\} \\
&\forall A : \mathcal{C} . (x \cdot \text{in}) A = \Psi x A \\
&\iff \{\text{D}^\mathcal{C} \text{中组合的定义}\} \\
&\forall A : \mathcal{C} . x A \cdot \text{in} A = \Psi x A
\end{aligned}
$$

在 Haskell 中，类型应用是不可见的，因此在函子范畴中的定点方程无法与基本范畴中的方程区分开来。

例子 10。继续例子 8，Array 的基本函子将函子映射到函子：它的类型为 $(∗ \to ∗) \to (∗ \to ∗)$。

```haskell
data Array array a = Null | Zero (array(a, a)) | One (a, array(a, a))
instance (Functor array) ⇒ Functor (Array array) where
  fmap f Null = Null
  fmap f (Zero s) = Zero (fmap (f × f) s)
  fmap f (One (a, s)) = One (f a, fmap (f × f) s)
```

#### 表 3 不同类别中的初始代数和最终余代数

| 类别 | 初始不动点方程 <br> $x \cdot \text{in} = \Psi x$ | 最终不动点方程 <br> $\text{out} \cdot x = \Psi x$ |
| :--- | :--- | :--- |
| $\text{Set}$ | 归纳类型<br>标准折叠 | 余归纳类型<br>标准展开 |
| $\text{Cpo}$ | — | 连续余代数 (域)<br>连续展开<br>($F$ 在 $\text{SCpo}$ 中局部连续) |
| $\text{SCpo}$ | 连续代数 (域)<br>严格连续折叠<br>($F$ 在 $\text{SCpo}$ 中局部连续，$\mu F \cong \nu F$) | 连续余代数 (域)<br>严格连续展开 |
| $\mathcal{C} \times \mathcal{D}$ | 相互递归归纳类型<br>相互递归余归纳类型<br>相互递归折叠<br>$x_1 \cdot \text{in}_1 = \Psi_1 \langle x_1, x_2 \rangle$<br>$x_2 \cdot \text{in}_2 = \Psi_2 \langle x_1, x_2 \rangle$ | 相互递归展开<br>$\text{out}_1 \cdot x_1 = \Psi_1 \langle x_1, x_2 \rangle$<br>$\text{out}_2 \cdot x_2 = \Psi_2 \langle x_1, x_2 \rangle$ |
| $\mathcal{D}^\mathcal{C}$ | 归纳类型函子<br>高阶折叠<br>$x A \cdot \text{in} A = \Psi x A$ | 余归纳类型函子<br>高阶展开<br>$\text{out} A \cdot x A = \Psi x A$ |

它对箭头的作用，如上所示，将自然变换映射到自然变换。因此，size 的基本函数是一个二阶自然变换，它将自然变换映射到自然变换。

```haskell
size :: ∀ x . (∀ a . x a → Nat) → (∀ a . Array x a → Nat)
size size Null = 0
size size (Zero s) = 2 * size size s + 0
size size (One (a, s)) = 2 * size size s + 1
size :: ∀ a . μ Array a → Nat
size (In s) = size size s
```

得到的方程符合初始不动点方程的模式 (在 Haskell 中类型应用是不可见的)。因此，它有唯一的解。

表 3 总结了我们迄今为止的发现。为了提供一些背景，Cpo 是完全偏序和连续函数的范畴；SCpo 是严格函数的全子范畴。如果一个函子 $F: \text{SCpo} \to \text{SCpo}$ 在箭头 $\text{SCpo}(A,B) \to \text{SCpo}(F(A),F(B))$ 上的作用是连续的，那么它被称为局部连续的。对于任意的对象 A 和 B。连续代数只是一个其载体是完全偏序且作用是连续函数的代数。在 SCpo 中，每个局部连续的函子都有一个初始代数，并且初始代数与最终余代数相一致。这就是为什么 SCpo 通常被认为是 Haskell 的环境范畴的原因。起初，懒惰程序被严格函数建模可能看起来有些奇怪。然而，非严格函数与从提升域到严格函数的一一对应关系：$\text{SCpo}(A_\perp, B) \cong \text{Cpo}(A, B)$。(换句话说，我们有一个伴随$(-)_{\perp} \vdash \text{Incl}$ 在提升和包含函子 $\text{Incl}: \text{SCpo} \to \text{Cpo}$ 之间。提升的语义概念是添加一个新的最小元素，它模拟了操作概念中的 thunk（也称为 closure、lazy 或 recipe）。

### 3.2 伴随的不动点方程

我们在前一节中已经看到，初始和最终的不动点方程是非常通用的。然而，显然有很多定义不符合这个模式。我们在引言中提到了列表的连接和其他内容。

例子 11。数据类型 Stack 表示自然数的堆栈。

```haskell
data Stack = Empty | Push (Nat, Stack)
```

函数 cat 将两个堆栈连接起来。

```haskell
cat : (Stack, Stack) → Stack
cat (Empty, ns)   = ns
cat (Push (m, ms), ns) = Push (m, cat (ms, ns))
```

这个定义不符合初始不动点方程的模式，因为它接受两个参数，并且只在第一个参数上进行递归。

例子 12。函数 left 和 right 生成带有零和一标签的无限树。

```haskell
left : () → Tree
left () = Branch (left (), 0, right ())
right : () → Tree
right () = Branch (left (), 1, right ())
```

这两个定义不是最终不动点方程的实例，因为虽然函数是相互递归的，但数据类型不是。

在例子 11 中，初始代数的元素被嵌入到一个上下文中。

以点无关的风格编写，cat 的定义形式为 $x \cdot (in \times id) = \Psi x$。这些讲义的核心思想是通过一个函子来建模这个上下文，将固定点方程推广到

$$x \cdot L \, in = \Psi x, \quad \text{并且对偶地} \quad R \, out \cdot x = \Psi x \quad, \quad (95)$$

在左边，未知的 x 的类型是 $\mathscr{C}(L(\mu F), A)$，在右边是 $\mathscr{C}(A, R(\nu G))$。函子 L 模拟了 $\mu F$ 的上下文。在 cat 的情况下，函子是 $L = - \times Stack$。对偶地，R 允许 x 返回嵌入在上下文中的 $\nu G$ 的元素。第 3.3.2 节讨论了例子 12 中 R 的合适选择。

当然，函子 L 和 R 不能是任意的。例如，对于 $L = K A$ 其中 $K: \mathscr{C} \to \mathscr{C}^{op}$ 是常量函子，$\Psi = id$，方程 $x \cdot L \, in = \Psi \, x$ 简化为 $x = x$，这是适当类型的每个箭头都满足的。确保唯一性的一种方法是要求 L 和 R 是伴随的：$L \vdash R$（第 2.5 节）。伴随转置允许我们在箭头的源中交换 L 以获得目标中的 R，这是证明广义固定点方程 (95) 具有唯一解的关键。这就是我们接下来要做的。

#### 3.2.1 伴随初始固定点方程

让 C 和 D 是范畴，让 $L \vdash R$ 是一对伴随函子 $L : C \leftarrow D$ 和 $R : C \to D$，让 $F : D \to D$ 是一些自函子。一个未知数 $x : C(L(\mu F), A)$ 的伴随初始固定点方程在未知数 $x$ 上的句法形式为

$$x \cdot L \, in = \Psi x \quad (96)$$

其中基本函数 $\Psi$ 的类型为

$$\mathscr{C}(L X, A) \to \mathscr{C}(L(F X), A)$$

(96) 的唯一解称为伴随折叠，表示为 $(\Psi)_{\vdash}$。下面的图表总结了类型信息。

![](bbox=[276, 350, 720, 453])

唯一性的证明必须基于左伴随在 A 中的自然性。

$$
\begin{aligned}
& x \cdot L \, in = \Psi x \\
\Leftrightarrow & \{ \text{伴随： } [[f]] = f (27) \} \\
& [[x \cdot L \, in]] = [[\Psi x]] \\
\Leftrightarrow & \{ \text{融合： } [[-]] \text{在} A \text{中是自然的}(37) \} \\
& [[x]] \cdot in = [[\Psi x]] \\
\Leftrightarrow & \{ \text{伴随： } [[f]] = f \} \\
& [[x]] \cdot in = [[\Psi [[x]]]] \\
\Leftrightarrow & \{ \text{第 3.1.1 节} \} \\
& [[x]] = (\lambda x . [[\Psi [[x]]]]) \\
\Leftrightarrow & \{ \text{伴随： } f = [[g]] \Leftrightarrow [[f]] = g \quad (27) \} \\
& x = [[(\lambda x . [[\Psi [[x]]]])]]
\end{aligned}
$$

通过三个简单的步骤，我们将伴随折叠 $[[x]]: C(L(\mu F), A)$ 转化为标准折叠 $[[x]]: D(\mu F, R A)$ 以及伴随基础函数 $\Psi: \forall X . C(LX, A) \to C(L(FX), A)$ 转化为标准基础函数 $\lambda x. [[\Psi [x]]]: \forall X . D(?, ?)$。我们在第 3.1.1 节中已经证明了该方程有唯一解。

总结一下，

$$(\Psi)_{\vdash} = [( \lambda x. [[\Psi [x]]] )] \quad \text{或者，等价地，} \quad [(\Psi)_{\vdash}] = (\lambda x. [[\Psi [x]]])$$

#### 3.2.2 伴随最终不动点方程

对偶地，一个未知数为 $x : D(A, R(\nu G))$ 的伴随最终不动点方程具有以下句法形式

$$R \, out \cdot x = \Psi x, \quad (97)$$

其中基本函数 $\psi$ 的类型为

$$D(A, RX) \to D(A, R(GX)).$$

(97) 的唯一解称为伴随展开，表示为 $[(\Psi)]_{\vdash}$。

### 3.3 探索伴随

最简单的伴随示例是 $Id \vdash Id$，它证明了伴随固定点方程 (95) 包含了固定点方程 (91)。

![](img/62590d51192b6f2b989ae11a432fb8aa_54_0.png)

在接下来的章节中，我们将探索更有趣的例子。每个章节的结构如下：我们介绍一个伴随，将方程 (95) 特化为伴随函子，并提供一些符合模式的 Haskell 示例。

#### 3.3.1 柯里化

Haskell 程序员最喜欢的伴随可能是柯里化：$- \times X \dashv (-)^X$（第 2.5.6 节）。让我们将伴随方程特化为 $L = - \times X$ 和 $R = (-)^X$ 在 Set 中。

$$x (in a, in c) = \Psi x (in a, in c)$$

$$R \, out \cdot x = \Psi x \Leftrightarrow \forall a, c. \, out (x a c) = \Psi x a c$$

伴随折叠函数接受两个参数，一个是初始代数的元素，另一个是第二个参数（通常是一个累加器，参见例子 14），两者都在右侧可用。转置折叠函数（未显示）是一个高阶函数，产生一个函数。相反地，柯里化的展开函数被转换为非柯里化的展开函数。

例子 13。为了将 cat 的定义（参见例子 11）转化为伴随方程的形式，我们按照第 3.1 节的步骤进行。首先，我们将 Stack 转换为一个两层类型。

```haskell
类型 Stack = μ Stack
数据 Stack stack = Empty | Push (Nat, stack)
实例 Functor Stack where
fmap f Empty = Empty
fmap f (Push (n, s)) = Push (n, f s)
```

其次，我们确定从递归调用中抽象出来的基本函数，此外还要移除 $in$，并且我们将递归节点绑定起来（$L = - \times Stack$）。

$$
\begin{aligned}
(Lx \to Stack) &\to (L(\mathbb{Stack}\, x) \to Stack) \\
cat & \quad cat \quad (Empty, ns) = ns \\
cat & \quad cat \quad (Push(m, ms), ns) = Push(m, cat(ms, ns)) \\
cat: L \, Stack &\to Stack \\
cat \, (In \, ms, ns) &= cat \, cat \, (ms, ns)
\end{aligned}
$$

定义方程符合伴随初始不动点方程的模式，

$$x \cdot (in \times id) = \Psi \, x_o$$

由于 $L = - \times Stack$ 有一个右伴随，cat 是唯一定义的。

转置折叠，$cat' = [cat]$，

```haskell
cat' : Stack      -> R Stack
cat' (In Empty)  = λ ns → ns
cat' (In (Push (m, ms))) = λ ns → Push (m, (cat' ms) ns)
```

只是 cat 的柯里化变体。

例子 14。函数 shunt 将第一个堆栈的元素推到第二个堆栈上。

```haskell
shunt : (μ Stack, Stack) → Stack
shunt (In Empty, ns) = ns
shunt (In (Push (m, ms)), ns) = shunt (ms, Push (m, ns))
```

与 cat 不同，shunt 的参数在递归调用中发生了变化——它充当累加器。尽管如此，shunt 适应了这个框架，因为它的基本函数

$$
\begin{aligned}
shunt : \forall x . (Lx \to Stack) &\to (L(\mathbb{Stack}\, x) \to Stack) \\
shunt \quad shunt \quad \quad (Empty, ns) &= ns \\
shunt \quad shunt \quad \quad (Push(m, ms), ns) &= shunt(ms, Push(m, ns))
\end{aligned}
$$

具有所需的自然性质。修订后的 shunt 定义

$$
\begin{aligned}
shunt : L(\mu \mathbb{Stack}) &\to Stack \\
shunt \, (In \, ms, ns) &= shunt \, shunt \, (ms, ns)
\end{aligned}
$$

完全符合伴随初始不动点方程的方案。

练习 36。下面的尾递归变体是否是 total 的（参见例子 1）？

```haskell
totalPlus : (Bush, Nat) → Nat
totalPlus (Leaf n, s)     = n + s
totalPlus (Fork(l, r), s) = totalPlus(l, totalPlus(r, s))
```

一个伴随折叠吗？

在 Haskell 中，列表是参数化的。我们能否将上述推理应用于参数化类型和多态函数？

例子 15。列表的类型被给定为一个高阶基础函子的初始代数，其种类为 $(\ast \to \ast) \to (\ast \to \ast)$。

```haskell
类型 List = μ List
数据 List list a = Nil | Cons (a, list a)
实例      (Functor list) ⇒ Functor (List list) where
    fmap f Nil          = Nil
    fmap f (Cons (a, as)) = Cons (f a, fmap f as)
```

（再次强调，我们不需要函子对箭头的作用，它将自然变换映射为自然变换。）列表将栈、自然数序列推广到任意元素类型。同样，函数

```haskell
append : ∀a . (μ List a, List a) → List a
append (In Nil,       bs)     = bs
append (In (Cons (a, as)), bs) = In (Cons (a, append (as, bs)))
```

将 cat（例子 11）推广到任意元素类型的序列。

∎ 如果我们将乘积逐点提升到函子，$(F \times G) A = F A \times G A$，我们可以将 append 视为类型的自然变换

$$append : List \times List \to List$$

剩下的就是找到提升乘积 $- \times H$ 的右伴随。有人可能会认为 $F \times H \dashv G \cong F \dashv (H \dashv G)$，但这种方法不起作用，因为 $H \dashv G$ 在任何明智的方式下都不是一个函子（回想一下 $H \dashv G$ 是从 H 到 G 的自然变换的集合）。此外，逐点提升指数 $G^H A = (G A)^H A$ 不起作用，因为数据再次不能定义一个函子，因为指数在其第一个参数中是逆变的。为了取得进展，让我们假设函子范畴是 $Set^C$，使得 $G^H : C \to Set$。（反变的、集合值的函子和自然变换的范畴被称为预层的范畴。）我们的推理如下：

$$
\begin{aligned}
G^H A \\
\cong \quad \{ \text{Yoneda 引理 (85)} \} \\
C(A, -) \dashv G^H \\
\cong \quad \{ \text{要求：} \quad - \times H \dashv (-)^H \} \\
C(A, -) \times H \dashv G.
\end{aligned}
$$

推导表明，函子 H 和 G 的指数由 $C(A, -) \times H \dashv G$ 给出。然而，计算并没有证明所定义的函子实际上是 $- \times H$ 的右伴随，因为它的存在在第二步中被假设。我们将证明留给读者作为一个（费力的）练习——一个更一般的结果，从 Set 抽象出来可以在 [11] 中找到。

练习 37。证明 $- \times H$ 是 $(-)^H$ 的左伴随。

1. 证明 $G^H A = C(A, -) \times H \dashv G$ 在 A 中是函子的。（函子 $G^H$ 将一个对象映射到一组自然变换，将一个箭头映射到一个将自然变换映射到自然变换的函数。）
2. 伴随 $- \times H \dashv (-)^H$ 的伴随定义

$$
\begin{aligned}
& \sigma X(F k s, t), \& [\tau] = \lambda A . \lambda(s, t) . \tau A s A(id, t) .\end{aligned}$$

证明它们在 F 和 G 中是自然的，并且互为逆。

练习 38。你能理解函子 $Id^{Id}$ 和 $Id^{Sq}$ 的含义吗？

定义 16。指数的定义超出了 Haskell 2010 的范围，因为它需要二阶类型（数据构造器 Exp 具有二阶类型）。

```haskell
新类型 Exp h g a = Exp {exp^∘ : ∀x . (a → x, h x) → g x}
实例 Functor (Exp h g) where
fmap f (Exp h) = Exp (λ(k, t) → h (k · f, t))
```

从道义上讲，h 和 g 也是函子。然而，它们的映射函数不需要用来定义 Functor 的 Exp h g 实例。伴随是被定义的

$$
\begin{aligned}
|-|_Exp &: (\text{函子 } f) \Rightarrow (\forall x . (f x, h x) \to g x) \to (\forall x . f x \to \text{Exp } h \ g \ x) \\
|\sigma|_Exp &= \lambda s \to \text{Exp}(\lambda(k, t) \to \sigma(fmap \ k \ s, t)) \\
|-|_Exp &: (\forall x . f x \to \text{Exp } h \ g \ x) \to (\forall x . (f x, h x) \to g x) \\
|\tau|_Exp &= \lambda(s, t) \to exp^∘(\tau s)(id, t) .
\end{aligned}$$

类型变量 f, g 和 h 隐式地普遍量化。再次，大多数函子实例是不需要的。

例子 17。继续例子 15，我们可以得出结论，定义方程 append 有唯一的解。它的转置类型 $List \dashv List^{List}$ 很有趣，因为它结合了 append 和 fmap：

$$
\begin{aligned}
(a \to x) \to (\text{List } x \to \text{List } x) \\
append' \equiv \lambda f \to \lambda bs \to append(fmap \ f \ as, bs) .
\end{aligned}
$$

为了清晰起见，我们已经内联了 Exp List List 的定义。

#### 3.3.2 相互递归

函数 left 和 right 在例子 12 中通过相互递归定义。该程序类似于例子 5，它定义了 varsExpr 和 varsStat，但有一个显著的区别，即只涉及一个数据类型，而不是一对相互递归的数据类型。

尽管如此，这个对应关系建议将 left 和 right 视为一个单一的箭头在一个乘积范畴中。

$$Tree : \langle 1, 1 \rangle \to \Delta(\nu Tree)$$

箭头 Tree 是一个伴随展开，因为对角函子 $\Delta : C \to C \times C$ 有一个左伴随，即余积（第 2.3.2 节和 2.5.1 节）。使用类似的推理

#### 3.3.3 单态递归

如同第 3.1.3 节所述，我们可以展开特化到对角函子的伴随最终不动点方程：

```
$\Delta \cdot out \cdot x = \Psi x \quad \Longleftrightarrow \quad out \cdot x_1 = \Psi_1 \langle x_1, x_2 \rangle \text{ 和 } out \cdot x_2 = \Psi_2 \langle x_1, x_2 \rangle,$
```

得到的方程与第 3.1.3 节中的方程类似，只是现在析构函数 out 在两个方程中是相同的。

#### 例子 18
继续例子 12，左和右的基本函数分别为

```
$\begin{gathered}
((\rightarrow x, () \rightarrow x) \rightarrow (() \rightarrow \text{Tree} x) \text{ Left} \n(\text{Left}, \quad \text{Right}) \quad () = \text{Branch}(\text{Left}(), 0, \text{Right}()) \forall \n x. (() \rightarrow x, () \rightarrow x) \rightarrow (() \rightarrow \text{Tree} x) \text{ Right} \n(\text{Left}, \quad \text{Right}) \quad () = \text{Branch} (\text{Left}(), 1, \text{Right} ())
\end{gathered}$
```

#### 递归方程
```
$\begin{aligned}
& \text{Left} : () \rightarrow \text{Tree} \\
& \text{Left} () = \text{out} \circ (\text{Left}(\text{Left}, \text{Right}) ()) \\
& \text{Right} : () \rightarrow \text{Tree} \\
& \text{Right} () = \text{out} \circ (\text{Right}(\text{Left}, \text{Right}) ())
\end{aligned}$
```

完全匹配上述模式（如果我们将 out $\circ$ 移到左边）。因此，两个函数都是唯一定义的。它们的转置，$[(\text{Left}, \text{Right})]$，使用余积将这两个函数合并为一个函数。

```
$\begin{aligned}
& \text{Tree} : \text{Either} () \rightarrow \text{Tree} \\
& \text{Tree} (\text{Left} ()) = \text{out} \circ (\text{Branch}(\text{Tree}(\text{Left}())), 0, \text{Tree}(\text{Right}())) \\
& \text{Tree} (\text{Right} ()) = \text{out} \circ (\text{Branch}(\text{Tree}(\text{Left}())), 1, \text{Tree}(\text{Right}()))
\end{aligned}$
```

预定义的数据类型 Either 由 `data Either a b = Left a | Right b` 是 Haskell 的余积。

让我们转向对偶情况。为了处理由相互递归定义的折叠，我们需要对角函子的右伴随，即 product（Sections 2.3.1 and 2.5.1）。特化伴随初始不动点方程得到

```
$\langle x_1, x_2 \rangle \cdot \Delta in = \Psi \langle x_1, x_2 \rangle \quad \Longleftrightarrow \quad x_1 \cdot in = \Psi_1 \langle x_1, x_2 \rangle \text{ and } x_2 \cdot in = \Psi_2 \langle x_1, x_2 \rangle .$
```

#### 例子 19
我们可以使用相互递归来适应二进制增量（例子 4）的定义到框架中。succ 的定义具有参数形式的参数形式 [29]，因为驱动递归的参数不仅仅在递归调用中使用。这个想法是通过恒等函数来‘保护’另一个出现，并假装这两个函数都是通过相互递归定义的。

```
$$\begin{aligned}
\text{succ: } \mu \text{Nat} & \rightarrow \text{Nat} \quad \quad \text{id: } \mu \text{Nat} & \rightarrow \text{Nat} \\
\text{succ} \quad (\text{In } n) & =\text{In} \quad (S (\text{In } n)) & \text{id} \quad (\text{In } n) & =\text{In } n \\
\text{succ} \quad (\text{In} \quad (S \quad b)) & =\text{In} \quad (S (\text{id} \quad b)) & \text{id} \quad (\text{In} \quad (S \quad b)) & =\text{In} \quad (S (\text{id} \quad b)) \\
\text{succ} \quad (\text{In} \quad (Z \quad b)) & =\text{In} \quad (S (\text{succ} \quad b)) & \text{id} \quad (\text{In} \quad (Z \quad b)) & =\text{In} \quad (Z (\text{id} \quad b))
\end{aligned}$$
```

如果我们忽略递归调用，我们会发现这两个基本函数确实具有所需的多态类型。

```
$$\begin{array}{llll}
((x \rightarrow \text{Nat}, x \rightarrow \text{Nat}) \rightarrow (\text{Nat} x \rightarrow \text{Nat}) \text{succ} & (\text{succ}, & \text{id}) & (n) \\
\text{succ} & (\text{succ}, & \text{id}) & (S b) \\
\text{succ} & (\text{succ}, & \text{id}) & (x \rightarrow \text{Nat}, x \rightarrow \text{Nat}) \rightarrow (\text{Nat} x \rightarrow \text{Nat}) \\
\text{id} & (\text{succ}, & \text{id}) & (n) \\
\text{id} & (\text{succ}, & \text{id}) & (S b) \\
\text{id} & (\text{succ}, & \text{id}) & (Z b)
\end{array}$$
```

转置折叠的类型为 $\mu \text{Nat} \to \text{Nat} \times \text{Nat}$，并对应于通常的参数形式编码（使用元组）。这个技巧对于‘基本函数’bogus 不起作用，因为结果函数仍然缺乏自然性。

#### 练习 39
证明阶乘函数

```
$$\begin{aligned}
\text{data Peano} & = Z \mid S \text{ Peano} \\
\text{fac} & : \text{Peano} \rightarrow \text{Peano} \\
\text{fac} \quad (Z) & = 1 \\
\text{fac} \quad (S n) & = S n * \text{fac} \ n
\end{aligned}$$
```

是一个伴随折叠。

#### 练习 40
你能否也适应斐波那契函数

```
$$\begin{aligned}
\text{fib}: \text{Peano} & \rightarrow \text{Peano} \\
\text{fib} \quad (Z) & = Z \\
\text{fib} \quad (S Z) & = S Z \\
\text{fib} \quad (S(S n)) & = \text{fib} \ n + \text{fib} \quad (S n)
\end{aligned}$$
```

进入伴随折叠的框架中？提示：引入第二个函数 `fib' n = fib (S n)`并将上述嵌套递归转化为相互递归。

#### 3.3.3 单态递归
我们已经讨论了相互递归函数和由单态递归定义的数据类型上的相互递归函数。但是对于一个在由相互递归定义的数据类型上递归的单个函数呢？

#### 例子 20
下面的数据类型（参见例子 5）模拟了一个简单函数式编程语言的抽象语法（通常情况下，这是一个非常简化的例子）。

#### 剥离的例子
```
data Expr = Var | Let (Decl, Expr)
data Decl = Def (Var, Expr) | And (Decl, Decl)

bound :: Expr -> [Var]
bound (Def (Var x, Expr e)) = { Var x }
bound (And (Decl1, Decl2)) = bound Decl1 ∪ bound Decl2
```

函数 bound 确定由声明定义的变量。

函数 bound 通过结构递归进行，但它不是一个简单的折叠因为声明不是一个初始代数：`Decl = Out(μ Syntax)`。我们可以将 bound 视为伴随折叠，前提是 Out 是伴随情况的一部分。事实证明，如果基本类别具有初始和终结对象，则投影函子 Outl 和 Outr 都有左和右伴随。我们证明 Out 有一个右伴随，其他证明完全类似。

```
$\mathscr{C}(\text{Outl } A, B)$
$\cong \{ S \times 1 \cong S \}$
$\mathscr{C}(\text{Outl } A, B) \times 1$
$\cong \{ \text{假设：}\mathscr{D} \text{ 有一个最终对象}\}$
$\mathscr{C}(\text{Outl } A, B) \times \mathscr{D}(\text{Outr } A, 1)$
$\cong \{ \mathscr{C} \times \mathscr{D}\text{的定义}\}$
$(\mathscr{C} \times \mathscr{D})(A, \langle B, 1 \rangle)$
```

同构在 A 和 B 中是自然的，因为每一步都是。下面的图表总结了伴随情况。

![](bbox=[360, 580, 641, 630])

将伴随不动点方程特化为 Outl 得到

```
$x \cdot in_1 = \Psi x,\quad\text{和}\quad out_1 \cdot x = \Psi x\ ,$
```

其中 $in_1 = \text{Outl } in$ 和 $out_1 = \text{Outl } out$.

#### 练习 41
定义 Haskell 函数

```
$freeExpr: Expr \to Vars$
$freeDecl: Decl \to Vars$
```

它们分别确定表达式和声明的自由变量。

尝试将它们捕获为伴随折叠。（这比你可能最初想的要复杂，因为 freeExpr 很可能还依赖于 Example 20 中的 bound 函数）。

给 bound 赋予语义的另一种方法是利用乘积范畴上的函子的不动点可以用一元函子的不动点来表示的事实 [30]：

```
$\mu F \cong \langle \mu X. F_1 \langle X, \mu Y. F_2 \langle X, Y \rangle \rangle, \mu Y. F_2 \langle \mu X. F_1 \langle X, Y \rangle, Y \rangle \rangle ,$
```

其中 $F_1 = \text{Outl} \circ F$ 和 $F_2 = \text{Outr} \circ F$.

#### 3.3.4 类型应用
高阶初始代数的折叠必然是自然变换，因为它们存在于一个函子范畴中。然而，许多 Haskell 函数在参数化数据类型上递归时实际上是单态的。

##### 例子 21
类型 Sequ 泛化了二叉叶树的类型，从类型 Nat 中抽象出来。

```
type Sequ = μSequ
data Sequ sequ a = Single a | Cat (sequ a, sequ a)
instance (Functor sequ) ⇒ Functor (Sequ sequ) where
fmap f (Single a) = Single (f a)
fmap f (Cat (l, r)) = Cat (fmap f l, fmap f r)
```

##### 函数 sums 定义
```
sums : μSequ Nat → Nat
sums (In (Single n)) = n
sums (In (Cat (l, r))) = sums l + sums r
```

sums 是一个非空自然数序列的求和函数。它是对参数化叶子树的总和（示例 1）的适应。

sums 的定义看起来很像一个折叠函数，但它不是，因为它的类型不对。对于随机访问列表的相应函数甚至不像折叠函数。

##### 例子 22
函数 suma 对随机访问列表求和。

```
suma : μArray Nat → Nat
suma (In (Null)) = 0
suma (In (Zero s)) = suma (fmap plus s)
suma (In (One (a, s))) = a + suma (fmap plus s)
plus : (Nat, Nat) → Nat
plus (a, b) = a + b
```

请注意，suma 的递归调用不适用于输入的子项。事实上，它们不能，因为参数 s 的类型是 `Array (Nat, Nat)`，而不是 `Array Nat`。顺便说一下，这个定义需要 μ的函子实例（定义 9）。

也许令人惊讶的是，上述定义符合伴随固定点方程的框架。我们已经知道类型应用是一个函子（第 2.2.3 节）。使用这个高阶函子，我们可以为 suma 分配类型
$$(-Nat) (\mu \text{Array}) \rightarrow \text{Nat}.$$ 剩下的就是检查 $-X$ 是否是伴随的一部分。事实证明，在一些温和的条件下（存在共能和幂）， $-X$ 有一个左伴随和一个右伴随。我们选择推导出左伴随。

![](img/62590d51192b6f2b989ae11a432fb8aa_62_0.png)

由于每一步在 A 和 B 中都是自然的，所以复合同构也是在 A 和 B 中自然的。我们称 $\text{Lsh}_X$为 X 的左移，因为没有更好的名称。类似地，右伴随是 $\text{Rsh}_X B=\lambda Y: \mathscr{D} . \prod \mathscr{D}(Y, X)$。B 是 X 的右移。下面的图表总结了类型信息。

![](img/62590d51192b6f2b989ae11a432fb8aa_62_1.png)

回想一下，在 Set 中，copower $\sum I$ 的定义如下。A 是笛卡尔积 $I \times A$ 和幂 $\prod I$ 的集合。A 是函数 $I \rightarrow A$ 的集合。这个对应关系暗示了下面的 Haskell 实现。然而，重要的是要记住 I 是一个集合，而不是环境范畴中的对象（如 A）。

##### 定义 23
可以如下定义函数 Lsh 和 Rsh。

```
newtype Lsh_x a y = Lsh (x \rightarrow y, a)
instance Functor (Lsh_x a) where
  fmap f (Lsh (k, a)) = Lsh (f · k, a)
newtype Rsh_x b y = Rsh { rsh^{\circ}: (y \rightarrow x) \rightarrow b }
instance Functor (Rsh_x b) where
  fmap f (Rsh g) = Rsh (\lambda k \rightarrow g (k · f))
```

类型 Lsh_x a y 可以被看作是一个抽象数据类型： a 是内部状态而 $x \rightarrow y$ 是观察函数—通常情况下，但不总是，类型 a 和 x 是相同的（Lsh_x x 是一个共函子，类似于共态共函子）。相反地，Rsh_x b y 实现了一个延续类型—同样，类型 x 和 b 很可能是保持源代码和数学符号不变 (Rsh_x x是延续单子，参见练习 44)。伴随被定义为

```
\[ - \]_{\text{Lsh}} : \forall x \ a \ b \ . \ (\forall y \ . \ \text{Lsh}_x \ a \ y \to b \ y) \to (a \to b \ x)
[ \alpha ]_{\text{Lsh}} = \lambda s \to \alpha \ (Lsh \ (id, s))
\[ - \]_{\text{Lsh}} : \forall x \ a \ b \ . \ (Functor \ b) \Rightarrow (a \to b \ x) \to (\forall y \ . \ \text{Lsh}_x \ a \ y \to b \ y)
[ g ]_{\text{Lsh}} = \lambda (Lsh \ (k, s)) \to fmap \ k \ (g \ s)
\[ - \]_{\text{Rsh}} : \forall x \ a \ b \ . \ (Functor \ a) \Rightarrow (a \ x \to b) \to (\forall y \ . \ a \ y \to \text{Rsh}_x \ b \ y)
[ f ]_{\text{Rsh}} = \lambda s \to Rsh \ (\lambda k \to f \ (fmap \ k \ s))
\[ - \]_{\text{Rsh}} : \forall x \ a \ b \ . \ (\forall y \ . \ a \ y \to \text{Rsh}_x \ b \ y) \to (a \ x \to b)
[ \beta ]_{\text{Rsh}} = \lambda s \to rsh^{\circ} \ (\beta \ s) \ id \ .
```

注意伴随也是自然的在 x 中，伴随的参数。(练习 45 要求你探索这个事实。)

像往常一样，让我们专门研究伴随方程（在 Set 中）。

```
\[ x \ (in \ X \ s) = \Psi x \ s \]
\[ (-X) \ out \cdot x = \Psi x \quad \Longleftrightarrow \quad \forall a \ . \ out \ X \ (x \ a) = \Psi x \ a \]
```

由于类型抽象和类型应用在 Haskell 中是不可见的，事实上，伴随方程与标准的不动点方程无法区分。

##### 例子 24
继续例子 22， sum a 的基本函数是

```
sum a: ∀ x .(函子 x)⇒
      (x Nat → Nat)→(Array x Nat→ Nat)
sum a   sum a                (Null)           = 0
sum a   sum a                (Zero s)      = sum a (fmap plus s)
sum a   sum a                (One (a, s))    = a + sum a (fmap plus s)
```

该定义需要数组 x 函子实例，进而引出了 函子 x 上下文。 sum a 的转置是一个返回高阶函数的折叠：sum a' : Array → Rsh Nat 函数。

```
sum a' : ∀ x . Array x            →(x →Nat) →Nat
sum a'           (Null)         = λ k           → 0
sum a'           (Zero s)       = λ k           → sum a' s (plus ⋅ (k × k))
sum a'           (One (a, s)) = λ k           → k a + sum a' s (plus ⋅ (k × k))
```

有趣的是，这个转换将一个广义折叠在 [31] 的意义下转化为一个高效的广义折叠在 [32] 的意义下。 两个版本都具有线性运行时间，但 sum a' 避免了重复调用映射函数 (fmap plus)。

##### 练习 42
非空序列的类型（参见示例 21）`data Sequ a = Single a | Cat (Sequ a, Sequ a)` 也可以将其视为平方函子的自由单子 `Sq A = A × A`，参见第 2.6.4 节。用 eval 表示 sums。

#### 3.3.5 类型组合

延续上一节的主题，对于参数化类型的函数，考虑以下示例。

##### 例子 25

定义的函数 `join`：

```haskell
join : ∀ a . μSequ (Sequ a) → Sequ a
join (In (Single s)) = s
join (In (Cat (l, r))) = In (Cat (join l, join r))
```

将非空序列的非空序列展平。

定义具有普通折叠的结构，但类型不完全正确：我们需要一个类型为 `μSequ → G` 的自然变换，但 `join` 的类型为 `μSequ ∘ Sequ → Sequ`。我们能否将定义适应伴随方程的框架中？答案是肯定的，“是的，我们可以！”类似于上一节的发展，第一步是确定一个左伴随。我们已经知道预合成是一个函子（第 2.2.3 节）。使用这个高阶函子，我们可以给 `join` 分配类型 `(- ∘ Sequ)(μSequ) ↷ Sequ`。（我们将 `Sequ ∘ Sequ` 解释为 `(- ∘ Sequ) Sequ` 而不是 `(Sequ ∘ -) Sequ`，因为外部列表，用 `μSequ` 表示，驱动递归。）

作为第二步，我们必须构建高阶函子的右伴随。事实证明，这是范畴论中一个经过深入研究的问题。类似于前一节的情况，在某些条件下 `- ∘ J` 既有左伴随又有右伴随。为了多样性，我们推导出后者。

$$
\begin{aligned}
F \circ J \rightharpoonup G \\
\cong \text{ \{ 自然变换作为一个末尾 [8, p.223] \} } \\
\forall Y : C . E(F(J Y), G Y) \\
\cong \text{ \{ Yoneda 引理 (85) \} } \\
\forall Y : D(X, J Y) \to E(FX, G Y) \\
\cong \text{ \{ 幂函数 : } I \to C(Y, B) \cong C(Y, \Pi I . B) \text{ (52) \} } \\
\forall Y : E(FX, \Pi D(X, J Y) . G Y) \\
\cong \text{ \{ 量词的互换 [8, p.231f] \} } \\
\forall X : E(F X, \Pi D(X, J Y) . G Y) \\
\cong \text{ \{ 同态函子 } E(A, -) \text{ 保持端 [8, p.225] \} } \\
\forall X : D . E(F X, \forall Y : C . \Pi D(X, J Y) . G Y) \\
\cong \text{ \{ 定义 } Ran_J G = \lambda X : D . \forall Y : C . \Pi D(X, J Y) . G Y \text{ \} } \\
\forall X : D . E(F X, Ran_J G X) \\
\cong \text{ \{ 自然变换作为一个端 [8, p.223] \} } \\
F \rightharpoonup Ran_J G
\end{aligned}
$$

由于每一步在 `F` 和 `G` 中都是自然的，所以复合同构也是自然的在 `F` 和 `G` 中。函子 `Ran_J G` 被称为沿着 `J` 的 Right Kan 扩展的 `G`。（如果我们将 `J : \mathscr{C} \to \mathscr{D}` 视为一个包含函子，则 `Ran_J G : \mathscr{D} \to \mathscr{E}` 将 `G : \mathscr{C} \to \mathscr{D}` 扩展到整个 `D`。）在 `Ran_J` 的定义中，普遍量化的对象是所谓的 end，它对应于 Haskell 中的多态类型。一个 end 通常用一个积分符号表示；我更喜欢使用普遍量词，特别是因为它与自然变换的符号表示相融合。而且，自然变换是 end 的一个例子： `D^C(F, G) = \forall X : C . D(FX, GX)`。我们将有兴趣的读者参考 [8] 以获取更多细节。

对偶地，`- ∘ J` 的左伴随被称为左 Kan 扩展，并且被定义为 `Lan_J F = \lambda X : D . \exists Y : C . \sum D(JY, X) . F Y`。存在量化的对象是一个共端，它对应于 Haskell 中的存在类型（因此有这个符号）。下面的图表总结了类型信息。

![]()

##### 定义 26

与 Exp 一样，右 Kan 扩展的定义需要 rank-2 类型（数据构造函数 `Ran` 具有 rank-2 类型）。

```haskell
newtype Ran_j g x = Ran { ran° : ∀ a . (x → j a) → g a }
instance Functor (Ran_j g) where
  fmap f (Ran h) = Ran (λk → h (k · f))
```

类型 `Ran_j g` 可以被看作是一个广义的延续类型—通常情况下，类型构造器 `J` 和 `g` 是相同的（`Ran_J` 被称为余密度单子，参见练习 46）。从道义上讲，`J` 和 `g` 是函数。然而，它们的映射函数不需要定义 `Ran J g` 的 `Functor` 实例。因此，我们省略了 `(Functor J, Functor g)` 上下文。伴随定义如下

```haskell
[-]_Ran : ∀ j f g . (Functor f) ⇒ (∀ x . f (j x) → g x) → (∀ x . f x → Ran_j g x)
[α]_Ran = λ s → Ran (λ k → α (fmap k s))
[-]_Ran : ∀ j f g . (∀ x . f x → Ran_j g x) → (∀ x . f (j x) → g x)
[β]_Ran = λ s → ran° (β s) id .
```

请注意，伴随也是 `j` 的自然变换，伴随的参数。（练习 47 要求你探索这个事实。）

转向左 Kan 扩展的定义，我们需要 Haskell 2010 类型系统的另一个扩展：存在类型。

```haskell
Lan (j a → x, f a)
instance Functor (Lan_j f) where
  fmap f (Lan (k, s)) = Lan (f · k, s) .
```

存在量词写作普遍量词在数据构造函数 `Lan` 之前。理想情况下，`Lan_j` 应该由一个 newtype 声明给出，但是 newtype 构造函数不能有存在上下文（在 GHC 中）。出于类似的原因，我们不能使用析构函数，也就是选择函数 `lan°`。类型 `Lan_j f` 可以看作是一个广义抽象数据类型：`f a` 是内部状态，`j a -> a` 是观察函数 - 同样，类型构造函数 `j` 和 `f` 很可能是相同的（`Lan_j J` 被称为密度余子）。伴随由以下给出

```haskell
[ - ]_{\text{Lan}} : \forall j \, f \, g . (\forall x . \text{Lan}_j \, f \, x \to g \, x) \to (\forall x . f \, x \to g \, (j \, x))
[\alpha]_{\text{Lan}} = \lambda s \to \alpha \, (\text{Lan} \, (\text{id}, s))
[ - ]_{\underline{\lambda}} : \forall j \, f \, g . (\text{函子 } g \quad) \Rightarrow (\forall x . f \, x \to g \, (j \, x)) \to (\forall x . \underline{\text{兰}}_j \, f \, x \to g \, x)
[\beta]_{\underline{\lambda}} = \lambda (\underline{\text{兰}} \, (\kappa, \sigma)) \to \text{fmap} \, \kappa \, (\beta \, \sigma)
```

在 Haskell 中，这种构造的对偶性有些模糊。

像往常一样，让我们专门研究伴随方程（在 Set 中）。

```haskell
out(JA) (x A a) = \Psi x A a
```

当阅读方程作为 Haskell 定义时，通常的警告适用：由于类型应用是不可见的，派生方程与原始方程无法区分。

##### 例子 27

继续例子 25，`join` 的基本函数很直观，除了类型可能有些复杂。

```haskell
join : \forall x . (\forall a . x (\text{Sequ } a) \to \text{Sequ } a) \to
               (\forall a . \text{Sequ } x (\text{Sequ } a) \to \text{Sequ } a)
join          join     (\text{Single } s)         = s
join          join     (\text{Cat } (l, r))       = \text{In } (\text{Cat } (\text{join } l, \text{join } r))
```

基本函数 `join` 是一个二阶自然变换。 `join` 的转置非常有启示性。首先，它的类型是

```haskell
join' : \text{Sequ} \dot{\to} \text{Ran}_{\text{Sequ}} \text{Sequ} \cong \forall a . \text{Sequ } a \to \forall b . (a \to \text{Sequ } b) \to \text{Sequ } b
```

类型表明 `join'` 是单子 Sequ（练习 42）的绑定，这确实是这种情况！

```haskell
join' : \forall a \, b . \mu\text{Sequ } a \to (a \to \text{Sequ } b) \to \text{Sequ } b
join'         as        = \lambda k \to join (fmap \, k \, as)
```

为了清晰起见，我们已经内联了 `\text{Ran}_{\text{Sequ}} \text{Sequo}`。

Kan 扩展推广了前一节的构造：如果范畴 `\mathscr{C}` 非空 (`\mathscr{C} \neq \mathbf{0}`)，那么我们有 `\text{Lsh}_A B \cong \text{Lan}_{(\text{K } A)} (\text{K } B)` 和 `\text{Rsh}_A B \cong \text{Ran}_{(\text{K } A)} (\text{K } B)`，其中 K 是常量函子。这是证明右伴随：

$$
\begin{aligned} 
\text{F } A \rightarrow B \ &\cong \{ \text{箭头作为自然变换：} A \rightarrow B \cong \text{K } A \dot{\rightarrow} \text{ K } B \text{如果 } \mathscr{C} \neq \mathbf{0} \} \ 
\text{K (F } A) \dot{\rightarrow} \text{ K } B \ &= \{ \text{K (F } A) = \text{F} \circ \text{K } A \} \ 
\text{F} \circ \text{K } A \dot{\rightarrow} \text{ K } B \ &\cong \{ (- \circ J) \vdash \text{Ran}_J \} \ 
\text{F } \dot{\rightarrow} \text{Ran}_{\text{K } A} (\text{K } B) \ . \end{aligned}
$$

由于伴随是同构唯一的（第 2.5.8 节），我们得出结论

```haskell
Ran_{\text{K } A} \circ \text{K } \cong \text{Rsh}_A \circ
```

##### 练习 46

Kan 扩展广义移位。同样，密度单子广义化了延续单子。这个练习是由 Mac Lane [8, Exercise X.7.3] 提出的；在即将发表的论文 [33] 中解决。

- 1. 将练习 44 的论证推广，以证明 `M = Ran_J J` 是一个单子对于每个选择的 `J : \mathscr{C} \to \mathscr{D}`。函子 `M` 被称为 `J` 的密度单子。（具体来说，如果我们将伴随 `- ∘ J ⊣ Ran_J` 特化为 `G := J`）

```haskell
[ - ] : \mathscr{D}^{\mathscr{C}}(\text{F} \circ \text{J}, \text{J}) \cong \mathscr{D}^{\mathscr{D}}(\text{F}, \text{M}) : [ - ] ,
```

我们得到一个对于函子 `F : \mathscr{D} \to \mathscr{D}` 的自然双射。密度单子的单位和乘法由以下给出

$$
\begin{aligned} \text{return} &= [id] , \ join &= [e \cdot \text{M} \circ e] \text{其中} \quad e = [id] , \end{aligned}
$$

其中自然变换 `e : \mathscr{D}^{\mathscr{C}}(\text{M} \circ \text{J}, \text{J})` 运行一个计算。）

- 2. 证明如果 `R : \mathscr{C} \to \mathscr{D}` 有一个左伴随 `L ⊣ R`，则 R 的密度单子是由伴随 `(R ∘ L, \eta, R ∘ \epsilon ∘ L)` 引发的单子。

##### 练习 47

伴随 `- ∘ J ⊣ Ran_J` 是带有参数的另一个伴随的例子。应用练习 35 证明有一种唯一的方法将 `Ran` 转化为高阶双函子，使得双射 `\mathscr{C}(\text{F} \circ J, G) \cong \mathscr{D}(\text{F}, Ran_J G)` 在 `J` 中也是自然的：

![]()

请记住 `- ∘ -` 是一个双函子（第 2.2.3 节）。因此， `- ∘ \alpha` 是一个高阶自然变换。探索一下。

#### 3.3.6 交换参数

到目前为止，我们只考虑了归纳和共归纳类型的孤立情况。下面的例子介绍了两个将归纳类型与共归纳类型结合的函数。

##### 例子 28

二进制数上的分叉和函数是一一对应的。函数 `tabulate` 和 `lookup` 证明了同构。

```haskell
tabulate : (Nat → Nat) → Tree
tabulate f = 分支 (制表 (函数 · O), 函数 N, 制表 (函数 · I))
查找 : 树 → (自然数 → 自然数)
查找 (分支 (左，值，右)) (N) = 值
查找 (分支 (左，值，右)) (O b) = 查找 左 b
查找 (分支 (左，值，右)) (I b) = 查找 右 b
```

第一个同构制表给定的函数，生成一个无限树它的值。它的逆向在给定位置查找二进制数。

制表是一个标准展开，但是查找呢？它的类型涉及指数：查找 `C(树，自然数 μ自然数)`。然而，curry 伴随 `- × X - (−) ^ X` 在这里不适用，因为右伴随固定源对象。我们需要它的对应物，函子 `X (-) : C^op → C`，它固定目标对象（练习 22）。由于这个函子是逆变的，查找的类型实际上是 `C^op((自然数 (-))^op(μ自然数), 树)`，这暗示着箭头是一个伴随折叠！如果我们将伴随方程特化为 `C = Set` 和 `L = X(-)`，我们得到

`x · L in = Ψ x ⇔ ∀s . ∀a . x a (in s) = Ψ x a s .`

所以 `x` 只是一个对第二个参数进行递归的柯里化函数。

到目前为止，我们还没有提到展开。原因可能令人惊讶。在这种特殊情况下，伴随展开与伴随折叠是相同的！考虑伴随展开的类型： `C(A, R(νF))`。由于 `R = X(-)` 是逆变的，在 `C^op` 中的最终余代数是 `C` 中的初始代数。此外，由于 `X(-)` 是自伴的，我们得到了伴随折叠的类型：`C(A, L(μF)) = C^op(L(μF), A)`。

表 4 总结了本节中考虑的伴随关系。

##### 练习 48

练习 32 要求你探索伴随关系 `Free ⊣ U`，其中 `U : Mon → Set` 是忘记了 Mon 的附加结构的函子。探索类型为 `Free(μF) → A` 的伴随折叠。

### 3.4 程序验证

在本节中，我们开发了伴随折叠的计算性质——读者被邀请将结果对偶化为伴随展开。3.4.1 节关注支持结构化无点理论的定律。然后，第 3.4.2 节将重点从无点理论转移到点点理论。它提供了一种统一的证明方法，可以轻松地适应支持有效的点点计算。

## 表 4. 伴随关系和递归类型。

| 伴随 | 初始不动点方程 | 最终不动点方程 |
| :--- | :--- | :--- |
| `L ⊣ R` | `x · L in = Ψ x`<br>`x' · in = ⌊Ψ ⌈x'⌉⌋` | 输出 `· x = Ψ x`<br>输出 `· x' = ⌈Ψ [ x' ]⌉` |
| `Id ⊣ Id` | 标准折叠 | 标准展开 |
| `- × X ⊣ (-)^X` | 参数化折叠<br>`x · (in × X) = Ψ x`<br>折叠成指数 | 柯里化展开<br>输出 `^X · x = Ψ x`<br>从乘积展开 |
| `(X^(-))^op ⊣ X^(-)` | 交换的柯里化折叠<br>变量在 `·` 变量 = Ψ 变量<br>折叠成指数 | |
| `(+) ⊣ Δ` | 递归从一个余积的<br>相互递归类型<br><br>在上的相互值递归<br>相互递归类型 | 相互值递归<br>输出 `· x₁ = Ψ₁ (x₁, x₂)`<br>输出 `· x₂ = Ψ₂ (x₁, x₂)`<br>从一个单一递归的<br>余积域 |
| `Δ ⊣ (×)` | 相互值递归<br>`x₁ · in = Ψ₁ (x₁, x₂)`<br>`x₂ · in = Ψ₂ (x₁, x₂)`<br>单一递归到一个<br>乘积域 | 递归到一个乘积的<br>相互递归类型<br><br>在上的相互值递归<br>相互递归类型 |
| `⟨-, 0⟩ ⊣ Outl` | — | 在上的单一值递归<br>相互递归类型<br>输出 `· x = Ψ x`<br>在上的‘相互’值递归<br>相互递归类型 |
| `Outl ⊣ ⟨-, 1⟩` | 单值递归<br>相互递归类型<br>`x · in₁ = Ψ x`<br>在上的‘相互’值递归<br>相互递归类型 | — |
| `Lsh_X ⊣ (- X)` | — | 单态展开<br>输出 `X · x = Ψ x`<br>从左移展开 |
| `(- X) ⊣ Rsh_X` | 单态折叠<br>`x · in X = Ψ x`<br>向右移折叠 | — |
| `Lan_J ⊣ (- ∘ J)` | — | 多态展开<br>输出 `∘ J · x = Ψ x`<br>从左侧 Kan 扩展展开 |
| `(- ∘ J) ⊣ Ran_J` | 多态折叠<br>`x · in ∘ J = Ψ x`<br>向右侧 Kan 扩展折叠 | — |

#### 3.4.1 唯一性属性

伴随折叠享有通常的唯一性属性。伴随初始不动点方程的唯一解可以通过以下等价性来捕捉，即唯一性属性。

`$x = (\Psi)_{\text{L}} \iff x \cdot \text{L in} = \Psi x \quad (98)$`

唯一性属性有两个简单的结果。首先，将左侧代入右侧得到计算规律。

`$(\Psi)_{\text{L}} \cdot \text{L in} = \Psi (\Psi)_{\text{L}} \quad (99)$`

该规律具有直观的操作性解读：伴随折叠的应用被折叠的主体替代。

其次，将 `$x$` 实例化为 `id`，我们得到反射规律。

`$(\Psi)_{\text{L}} = \text{id} \iff \Psi \, \text{id} = \text{L in} \quad (100)$`

作为这些等式的一个应用，让我们推广香蕉分裂规律 [9]。

在第 2.6.6 节中，我们已经以标准折叠的形式陈述了该定律。然而，它可以很容易地转换为伴随折叠。首先，我们介绍了两个代数的乘积的对应物（也参见练习 49）：

`$(\Phi \otimes \Psi) x = \Phi (\text{outl} \cdot x) \triangle \Psi (\text{outr} \cdot x)。 \quad (101)$`

值得指出的是，`⊗` 的定义既不涉及基函数 `F` 也不涉及伴随函子 `L`——从某种意义上说，基函数隐藏了不必要的细节。

**练习 49。** 我们在第 3.1.1 节中已经看到，类型为 `$\mathcal{C}(-, A) \rightarrow \mathcal{C}(F -, A)$` 和 `F-代数` 的基函数是一一对应的。证明 `⊗` 对应于代数的乘积（对于 `$\text{L} = \text{Id}$`）。

广义的香蕉分裂定律则说明

`$(\Phi)_{\text{L}} \triangle (\Psi)_{\text{L}} = (\Phi \otimes \Psi)_{\text{L}}。 \quad (102)$`

为了证明，我们引用了唯一性属性 (98)；义务如下所述被解除。

```
$$ 
\begin{aligned} 
& ((\Phi)_{\mathrm{L}} \triangle (\Psi)_{\mathrm{L}}) \cdot \mathrm{L} in \ 
= & \{ \text { 融合 (12) } \} \ 
& (\Phi)_{\mathrm{L}} \cdot \mathrm{L} in \triangle (\Psi)_{\mathrm{L}} \cdot \mathrm{L} in \ 
= & \{ \text { 计算 (99) } \quad \} \ 
& \Phi(\Phi)_{\mathrm{L}} \triangle \Psi(\Psi)_{\mathrm{L}} \ 
= & \{ \text { 计算 (9)-(10) } \quad \} \ 
& \Phi(\text{outl} \cdot ((\Phi)_{\mathrm{L}} \triangle (\Psi)_{\mathrm{L}})) \triangle \Psi(\text{outr} \cdot ((\Phi)_{\mathrm{L}} \triangle (\Psi)_{\mathrm{L}})) \ 
= & \{ \text { 定义 of } \otimes (101) \} \ 
& (\Phi \otimes \Psi)((\Phi)_{\mathrm{L}} \triangle (\Psi)_{\mathrm{L}}) 
\end{aligned} 
$$
```

**练习 50.** 考虑以下同构的字符串。

`$$ 
\begin{aligned} \mathbf{L} & A \rightarrow B_{1} \times B_{2} \ & \cong\left(\mathrm{L} A \rightarrow B_{1}\right) \times\left(\mathrm{L} A \rightarrow B_{2}\right) \ & \cong\left(A \rightarrow \mathrm{R} B_{1}\right) \times\left(A \rightarrow \mathrm{R} B_{2}\right) \ & \cong A \rightarrow \mathrm{R} B_{1} \times \mathrm{R} B_{2} \ & \cong A \rightarrow \mathrm{R}\left(B_{1} \times B_{2}\right) \ & \cong \mathrm{L} A \rightarrow B_{1} \times B_{2}\end{aligned} 
$$`

证明每一步。为什么广义香蕉分裂定律在某种意义上是不令人惊讶的？

融合定律规定了将箭头 `$f: \mathscr{C}(A, B)$` 与伴随折叠 `$(\Phi))_{\mathrm{L}}: \mathscr{C}(\mathrm{L}(\mu \mathrm{F}), A)$` 融合形成另一个伴随折叠 `\left(\Psi)_{\mathrm{L}}: \mathscr{C}(\mathrm{L}(\mu \mathrm{F}), B)$` 的条件。这个条件可以很容易地计算出来。

`$\begin{aligned}h \cdot(\Phi)_{\mathrm{L}} & =\left(\Psi\right)_{\mathrm{L}} \ \Longleftrightarrow \quad & \text { { 唯一性性质 (98) }} \quad \} \h \cdot(\Phi)_{\mathrm{L}} \cdot \mathrm{L} \text { in } & =\Psi\left(h \cdot(\Phi)_{\mathrm{L}}\right) \ \Longleftrightarrow \quad & \text { { 计算 (99) } } \h \cdot \Phi(\Phi)_{\mathrm{L}} & =\Psi\left(h \cdot(\Phi)_{\mathrm{L}}\right) \ \Longleftarrow & \text { {从 } (\Phi))_{\mathrm{L}} \text { 中抽象出来 } } \ & \forall f . h \cdot \Phi f=\Psi(h \cdot f)\end{aligned}$`

因此，

`$h \cdot(\Phi)_{\mathrm{L}}=\left(\Psi\right)_{\mathrm{L}} \Longleftarrow \quad \forall f . h \cdot \Phi f=\Psi(h \cdot f) \quad .$`

至于广义香蕉分裂，融合条件 `$h \cdot \Phi f=\Psi(h \cdot f)$` 不涉及基本函子 `F` 或伴随函子 `L`，这使得定律易于使用。

**练习 51.** 设 `$a$` 和 `$b$` 是与基本函数 `$\Phi$` 和 `$\Psi$`（对于 `$\mathrm{L}=\mathrm{Id}$`）相对应的代数。证明

`$h \cdot a=b \cdot \mathrm{F} h \quad \Longleftrightarrow \quad \forall f . h \cdot \Phi f=\Psi(h \cdot f) \quad .$`

换句话说，融合条件要求 `$h$` 是一个 `F-代数` 同态。

**例子 29.** 函数 `height` 确定堆栈的高度。

```
height: Stack -> 自然数
空的高度 = 0
高度 (推 (n, s)) = 1 + 高度 s
```

让我们证明高度是从堆栈幺半群到自然数加法幺半群的幺半群同态，即：(堆栈，空，◇) → (自然数，0, +)：

`空的高度 = 0 ,`

`高度 (x ◇ y) = 高度 x + 高度 y ,`

或者，以无点风格写成，

`高度 · 空 = 零 ,`

`高度 · 连接 = 加 · (高度 × 高度) . (107)`

这里，`零` 是产生 0 的常量箭头，`空` 是产生空的常量箭头，最后，`连接` 和 `加` 是 ◇和 + 的前缀写法。第一个条件 (106) 是高度定义的直接结果。关于第二个条件 (107)，没有明显的攻击区域，因为左边和右边都不是伴随折叠。因此，我们分两步进行：首先我们证明左边可以融合成一个伴随折叠，然后我们证明右边满足这个折叠的伴随不动点方程。

对于第一步，我们正在寻找一个基本函数 `height2`，使得

`height · (cat)⌊ = (height2)⌊ ,`

其中 `L = -×Stack`。基本函数 `cat` 在示例 13 中定义。融合 (103) 立即给我们

`∀ cat . height · cat cat = height2 (height · cat) ,`

从中我们可以轻松合成 `height2` 的定义：

```
情况 Empty:
height2 (height · cat) (Empty, y)
= { specification of height2 (108) }
height (cat cat (Empty, y))
= { cat 的定义 (示例 13) }
height y .
```

```
情况 Push (a, x):
height2 (height · cat) (Push (a, x), y)
= { height2 (108)的规范}
height (cat cat (Push (a, x), y))
= { cat 的定义 (例子 13) 和 In · Push = Push }
height (Push (a, cat (x, y)))
= { height 的定义}
1 + (height · cat) (x, y) .
```

从 `height · cat` 中抽象出来，我们得到

```
height2 : ∀x . (L x → Nat) → (L (Stack x) → 自然数)
height2 height2 (Empty, y) = height y
height2 height2 (Push (a, x), y) = 1 + height2 (x, y).
```

对于第二步，我们必须展示

`加 · (height × height) = (height2)_L .`

通过唯一性 (98)，我们还需要证明

`加 · (height × height) · L in = height2 (plus · (height × height)) ,`

这是很容易解决的。

#### 3.4.2 唯一不动点原理

假设你想证明两个箭头的相等。幸运的是，如果其中一个箭头采用伴随折叠的形式，我们可以要么通过唯一性属性，要么更好地调用融合定律来证明。不幸的是，更多的情况是，两个箭头都没有明确给出作为伴随折叠，这种情况下，这些定律都不直接适用。属性 (107) 说明了这一观察结果：方程的两边都涉及伴随折叠，但它们本身并不是伴随折叠。

下面的证明方法，唯一的不动点原理，提供了一种解决这个困境的方法。这个想法是证明 `f · L in = Θ f` 和 `Θ g = g · L in`。如果方程 `x · L in = Θ x` 有唯一解，那么我们可以得出结论 `f = g`。重要的是我们在计算过程中动态发现基本函数 `Θ`。这种风格的证明可以按照以下方式进行。

```
+   f · L in
= { 为什么？}
Θf
∝ { x · L in = Θx 有唯一解 }
Θg
= { 为什么？}
g · L in
```

符号 `∝` 意味着连接上部和下部的链接。总的来说，这个证明证实了 `f = g`。类似的方法可以用来证明两个伴随展开的相等性。

**例子 30.** 让我们再次展示 `height (x ⋄ y)=height x+height y(105)`，这次使用唯一的不动点原理。为了简洁起见，将 `cat` 和 `height` 的定义压缩成单一方程（我们缩写为 Empty 和 Push 用 E 和 P 表示）。

```
cat : (μStack, μStack) -> μStack
cat (In s, u) = case s of { E -> u; P (a, t) -> In (P (a, cat (t, u)))}
height : μStack -> Nat
height (In s) = case s of { E -> 0; P (a, t) -> 1 + height t }
```

以逐点方式表达计算会得到一个更有吸引力的证明，其过程如下：

```
height (cat (In s, u))
= { cat 的定义}
height (case s of { E -> u; P (a, t) -> In (P (a, cat (t, u)))})
= { case-fusion }
case s of { E -> height u; P (a, t) -> height (In (P (a, cat (t, u))))}
= { height 的定义}
case s of { E -> height u; P (a, t) -> 1 + height (cat (t, u))}
≃ { x (In s, u) = case s of { E -> height u; P (a, t) -> 1 + x (t, u) } }
case s of { E -> height u; P (a, t) -> 1 + (height t + height u)}
= { (Nat, 0, +) 是一个幺半群 }
情况 s 到 { E -> 0 + 高度 u; P (a, t) -> (1 + 高度 t) + 高度 u }
= { 情况 - 融合 }
(情况 s 到 { E -> 0; P (a, t) -> 1 + 高度 t }) + 高度 u
= { 高度的定义 }
高度 (在 s) + 高度 u
```

注意 `(连接 (在 s, u))=高度 (在 s)+高度 u` 是逐点版本的 `·连接·L in =加·(高度 × 高度)·L in`。同样地，`情况 - 融合` 是 `join-fusion (21)` 的逐点变体，`k·(g1 ▽ g2)= k·g1 ▽ k·g2`。

证明很简短而且简洁，每一步都是或多或少被迫的。此外，中心步骤，即应用单子律，非常明显。沿途我们重新发现了函数 `height2`。它还作为原始证明中的链接，证明了 `height·cat = height2 = plus·(height×height)` 需要两步。新的证明格式将两个独立的证明合并为一个。

从表面上看，上面的证明非常接近传统的归纳证明，其中 `in` 标记归纳论证，`IH` 标记归纳假设的应用。事实上，在 `Set` 的情况下，唯一的不动点证明可以很容易地转化为归纳证明。（反之亦然，如果归纳证明证明了两个函数的相等性：`∀x .f x =g x`。）然而，唯一的不动点原理对于底层范畴是不可知的，而且对于共归纳类型同样适用。

**练习 52.** 证明 (栈，空，◇) 是一个幺半群：

`空 ◇ s = s = s ◇ 空 , (s ◇ t) ◇ u = s ◇ (t ◇ u) ,`

或者，用无点风格写成

`猫 · (空 △ 身份) = 身份 = 猫 · (身份 △ 空) , 猫 · (猫 × 身份) = 猫 · (身份 × 猫) · assoc_r ,`

其中 `assoc_r : (A × B) × C ≅ A × (B × C)` 是嵌套乘积之间的标准同构。

## 4 进一步阅读

本节提供了一些关于我们主题的背景知识，包括进一步阅读的参考资料。更深入地了解相关工作可以在文章“Adjoint Folds and Unfolds—An Extended Study”[11] 中找到。

**范畴论。** 范畴论的三位一体——范畴、函子和自然变换——是由艾伦伯格和麦克莱恩发现的。第一篇独立研究范畴的论文出现在 1945 年 [34]，该论文探讨了自然同构的概念，非常值得一读。范畴论的权威参考书是麦克莱恩的杰作 [8]。范畴论的入门教材包括 Awodey [35]、Barr and Wells [36] 和 Pierce [37]。

伴随的概念是由丹尼尔·坎在 1958 年引入的 [7]。Rydeheard [38] 以自由构造一个幺半群作为运行示例，解决了一些练习题，阐述了这一概念。（在 20 世纪 80 年代和 90 年代，曾举办过一系列关于“范畴论和计算机科学”的会议；这篇论文是第一次会议的教程贡献，当时被称为“范畴论和计算机编程”。）Spivey [39] 探索了 Bird 关于列表理论 [40, 41] 的范畴背景，后来被称为 Bird-Meertens 形式化。我们对伴随的计算处理受到了 Fokkinga 和 Meertens 的论文 [42] 的启发。

**递归方案。** 关于递归方案或者‘态射’有大量的研究成果。利用范畴论中的函子和自然变换的概念，Malcolm [43] 将 Bird-Meertens 形式主义推广到任意的数据类型。他的工作假设底层范畴为 `Set`，并且被 Meijer 等人 [5] 改编为范畴 `Cpo`。后一篇论文还普及了现在著名的术语 `catamorphism` 和 `anamorphism`（用于折叠和展开），以及香蕉和镜头括号（`(-)` 和 `[(-)]`）。Fokkinga [44] 通过 `mutumorphisms` 捕捉了相互递归的函数。Pardo [45] 提出了解决‘append 问题’的另一种方法：他引入了带参数的折叠，并使用它们来实现通用累积。在 Hagino [46]、Malcolm [43] 和许多其他人的工作基础上，Bird 和 de Moor 在他们的经典教材 [9] 中给出了“编程代数”的全面介绍。of Hagino [46], Malcolm [43] and many others, Bird and de Moor gave a comprehensive account of the “Algebra of Programming” in their seminal textbook [9]. 教科书特别强调了一种关系方法来进行程序构建——从范畴的概念到更丰富的寓言结构。

嵌套数据类型及其表达能力的发现 [24, 47, 48] 引发了一系列的研究。嵌套数据类型上的标准折叠，通过构造是自然变换，被认为表达能力不够。

Bird 和 Paterson 在论文“嵌套数据类型的广义折叠”[31] 中通过向折叠添加额外参数来解决这个问题，从而引出了广义折叠的概念。这些讲义的第二部分实际上是基于他们的工作。为了证明广义折叠是唯一定义的，他们讨论了确保更一般的方程 $x \cdot L \cdot \text{in} = \Psi \cdot x$，即我们的伴随初始不动点方程，唯一定义 $x$ 的条件。对于这个问题提供了两个解决方案，其中第二个解决方案需要 $L$ 有一个右伴随。他们还证明了右 Kan 扩张是前合成的右伴随。

Mendler [21] 提出了一种替代的类型论方法来处理（共）归纳类型。他的归纳组合子 $R^\mu$ 和 $S^\nu$ 将基本函数映射到其唯一的不动点。强正规化由基本函数的多态类型保证。De Bruin [49] 给出了 Mendler 风格递归的第一个范畴论证明。

**其他递归方案。** 我们已经证明许多递归方案都属于伴随（非）折叠的范畴。然而，我们不能合理地期望伴随（非）折叠包含所有现有的态射类型。例如，标准折叠的一个大部分正交扩展是来自余态射的递归方案 [50, 51]。简而言之，给定一个余态射 $N$ 和一个分配律 $\alpha : \text{F} \circ \text{N} \to \text{N} \circ \text{F}$，我们可以定义一个箭头 $f = (\text{N} \cdot \text{in} \circ \alpha) : \mu\text{F} \to \text{N}\ (\mu\text{F})$，它将一个数据结构扩展开。然后在未知数 $x : \mu\text{F} \to A$ 的方程中，

```
$x \cdot \text{in} = a \cdot \text{F}\ (\text{N}\ x \circ f)$ ,
```

对于每个代数 $a : \text{F}\ (\text{N}\ A) \to A$，它有唯一的解。这个方案包括所谓的 histomorphisms 作为一个特例（斐波那契函数是一个 histomorphism 的例子）。

我们已经注意到初始代数和最终余代数是不同的实体。事实上，$\mu\text{F}$ 和 $\nu\text{F}$ 在一般情况下不兼容，这不幸地导致我们不能自由地组合折叠（消费者）和展开（生产者）。

摆脱这个困境的方法是使用基于递归余代数的 hylomorphisms 作为结构化递归方案 [52]。简而言之，如果对于每个代数 $\langle A , a \rangle$，方程式在未知数 $x : C\ (\mathcal{C}, A)$ 中有解，则一个余代数 $\langle C, c \rangle$ 被称为递归的。

```
$x = a \cdot \text{G}\ x \circ c \quad ,$ (109)
```

有一个唯一的解决方案。这个方程捕捉了分而治之计算模式的特点：问题被分成子问题（$c$），子问题被递归地解决（$\text{G}\ x$），最后将子解决方案组合成一个单一解决方案 (a)。唯一定义的箭头 $x$ 被称为 hylo morphism。Hylo-morphisms 比 adjoint folds 更具表现力。然而，这种增加的表现力是有代价的。然而，Hylo-morphisms 有时会遇到实际问题，即找到一个合适的控制函子 ($G$ 上面) 很困难，详见 [11] 进行更深入的比较。

**类型融合。** 初始代数方法是数据类型语义的基础，起源于 Lambek [13] 在范畴中的不动点工作。Lambek 建议格理论为范畴论中的结果提供了一个富有成果的灵感来源。这个观点被 Backhouse [53] 接受，他将一些格理论的不动点规则推广到范畴论中。一个重要的定律是类型融合，它允许我们将一个函子的应用与一个初始代数融合，形成另一个初始代数。

```
L(\mu F) \cong \mu G \Leftarrow L \circ F \cong G \circ L .
```

同构的见证 $L(\mu F) \cong \mu G$ 可以被定义为 (伴随) 不动点方程的解。使用类型融合，例如，可以展示 $\mu \text{List Nat} \cong \mu \text{Stack}$，这使我们能够将函数 `total` 和 `sums` 联系起来。论文 [11] 中包含了更多的例子，并展示了伴随 (非) 折叠和类型融合之间的密切联系。

## 5 结论

伴随因其普遍性而在范畴论中被证明是最重要的思想之一。许多数学构造都被证明是形成伴随的伴随函子，麦克莱恩 [8, p.vii] 曾经说过，“伴随函子无处不在。”

计算机科学可能也是如此。每个基本类型或类型构造器——初始对象、终结对象、和、积、指数、自由代数、自由余代数——都源自于一个伴随。伴随在表达中具有惊人的简洁性，将引入、消除、$\beta$ 和 $\eta$ 规则结合在一个语句中。事实上，可以通过使用伴随来定义适当的话语范畴，例如，如果存在以下伴随：$1 \dashv \Delta$，$ \Delta \dashv \times$，和 $(-) \times X \dashv (-)^X$ 对于每个选择的 $X$，则该范畴被称为笛卡尔闭范畴。

伴随折叠和展开在表达能力和使用便捷性之间取得了良好的平衡。我们已经证明许多 Haskell 函数适用于这个范畴。机制很简单：给定一个 (共) 递归函数，我们将其抽象出递归调用，并额外删除保护这些调用的 `in` 和 `out` 出现。在集合中，终止和生产力由结果基本函数的自然性条件保证。伴随的范畴概念在这个发展中起着核心作用。从某种意义上说，每个伴随都捕捉了不同的递归方案——累积参数、相互递归，多态递归嵌套数据类型等等，并允许方案被视为伴随（不）折叠的一个实例。

## 致谢

我感谢 Nate Foster, Jeremy Gibbons, José Pedro Magalhães 和 Nicolas Wu 为校对这些讲义的几个草稿提供的帮助。他们发现了许多错误，并提出了许多关于风格和表达的改进意见。

## 参考文献

1. Jones, M.P.: 构造器类的系统：重载和隐式高阶多态。函数式编程杂志 5 (1) (1995 年 1 月) 1-35.
2. Wadler, P.: 自由的定理！在第四届国际函数式编程语言和计算机体系结构会议（FPCA'89）上，伦敦，英国，Addison-Wesley Publishing Company (1989 年 9 月) 347-359.
3. Wadler, P.: 理解单子。在 1990 年 ACM 会议上的 LISP 和函数式编程，尼斯，ACM Press (1990 年 6 月) 61-78.
4. McBride, C., Paterson, R.: 功能珍珠：应用编程与效果。函数式编程期刊 18(1) (2008) 1-13.
5. Meijer, E., Fokkinga, M., Paterson, R.: 香蕉、镜头、信封和铁丝的函数式编程。在 Hughes, J., 编辑：第 5 届 ACM 函数式编程语言和计算机体系结构会议，FPCA'91，美国马萨诸塞州剑桥。计算机科学讲座笔记的第 523 卷，Springer Berlin / Heidelberg (1991) 124-144.
6. Gibbons, J., Jones, G.: 被低估的展开。在 Felleisen, M., Hudak, P., Queinnec, C., 编辑：第三届 ACM SIGPLAN 国际函数式编程会议，ACM Press (1998) 273-279.
7. Kan, D.M.: 伴随函子。美国数学学会交易 87(2) (1958) 294-329.
8. Mac Lane, S.: 工作数学家的范畴。第二版。数学研究文献。施普林格出版社，柏林 (1998).
9. Bird, R., De Moor, O.: 程序代数。欧洲普林斯顿大学出版社，伦敦 (1997).
10. Hinze, R.: 一个范畴论入门 (2010) www.cs.ox.ac.uk/ralf.hinze/SSGIP10/Notes.pdf.
11. Hinze, R.: 伴随折叠和展开 - 一个扩展研究。计算机科学的科学编程 (2011) 即将出版.
12. Mulry, P.: 强单子，代数和不动点。在 Fourman, M., Johnstone, P., Pitts, A., 编辑：范畴在计算机科学中的应用。剑桥大学出版社 (1992).
13. Lambek, J.: 完全范畴的不动点定理。数学杂志。103 (1968) 151-161.
14. Hinze, R., James, D.W.H.: 理由同构！在 Oliveira, B.C., Zalewski, M., eds.: 第 6 届 ACM SIGPLAN 泛型编程研讨会论文集 (WGP '10), 纽约，美国，ACM (2010 年 9 月) 85-96.
15. Peyton Jones, S.: Haskell 98 语言和库。剑桥大学出版社 (2003).
16. Cockett, R., Fukushima, T.: 关于 Charity。黄色系列报告 92/480/18, 卡尔加里大学计算机科学系 (1992 年 6 月).
17. Coq 开发团队：Coq 证明助手参考手册（2010 年）http://coq.inria.fr.
18. Goguen, J.A., Thatcher, J.W., Wagner, E.G., Wright, J.B.: 初始代数语义和连续代数。ACM 期刊 24(1)（1977 年 1 月）68–95.
19. Smyth, M.B., Plotkin, G.D.: 递归域方程的范畴论解决方案。SIAM 计算期刊 11(4)（1982 年）761–783.
20. Sheard, T., Pasalic, T.: 两级类型和参数化模块。函数式编程杂志 14(5) (2004 年 9 月) 547–587.
21. Mendler, N.P.: 二阶λ演算中的归纳类型和类型约束。纯粹与应用逻辑学杂志 51(1–2) (1991) 159–172.
22. Giménez, E.: 使用递归方案编码受保护的定义。在 Dybjer, P., Nordström, B., Smith, J.M., eds.: 证明和程序的类型，国际 Workshop TYPES'94, Båstad, Sweden, June 6-10, 1994, Selected Papers. Volume 996 of Lecture Notes in Computer Science., Springer-Verlag (1995) 39–59.
23. Okasaki, C.: 纯函数数据结构。剑桥大学出版社 (1998).
24. Bird, R., Meertens, L.: 嵌套数据类型。在 Jeuring, J.主编：第四届国际程序构造数学会议，MPC'98，瑞典马尔斯特兰德。计算机科学讲座笔记的第 1422 卷，Springer Berlin / Heidelberg（1998 年 6 月）52-67.
25. Mycroft, A.: 多态类型方案和递归定义。在 Paul, M., Robinet, B.主编：国际编程研讨会论文集，第 6 届学术讨论会，法国图卢兹。计算机科学讲座笔记的第 167 卷。（1984 年）217-228.
26. Hinze, R., Peyton Jones, S.: 可导出的类型类。在 Hutton, G.主编：2000 年 ACM SIGPLAN Haskell 研讨会论文集。电子理论计算机科学笔记的第 41（1）卷，Elsevier Science（2001 年 8 月）5-35。初步会议记录出现在诺丁汉大学技术报告中。
27. Trifonov, V.: 模拟量化类约束。在：Haskell '03：2003 年 ACM SIGPLAN Haskell 研讨会论文集，美国纽约，ACM（2003）98-102.
28. Lämmel, R., Peyton Jones, S.: 使用类扩展泛型函数。在 Pierce, B.（编）：2005 年国际函数编程会议论文集，爱沙尼亚塔林，2005 年 9 月 26 日 -28 日。（2005 年 9 月）.
29. Meertens, L.: Paramorphisms. 计算的形式方面 4（1992）413-424.
30. Backhouse, R., Bijsterveld, M., Van Geldrop, R., Van der Woude, J.: 类别作为一致构造格理论（2003）工作文档，可从 http://www.cs.nott.ac.uk/~rcb/MPC/CatTheory.ps.gz 获得.
31. Bird, R., Paterson, R.: 通用嵌套数据类型的折叠。计算的形式方面 11(2) (1999) 200–222.
32. Hinze, R.: 高效的通用折叠。在 Jeuring, J., ed.: 第二届通用编程研讨会论文集。（2000）1–16. 该论文集作为乌特勒支大学的技术报告 UU-CS-2000-19 出版.
33. Hinze, R.: 程序优化的 Kan 扩展—或者：art 和 dan 解释一个古老的技巧。在 Gibbons, J., Nogueira, P., eds.: 第 11 届程序构造数学国际会议 (MPC '12)。Lecture Notes in Computer Science 的第 7342 卷，Springer Berlin / Heidelberg (2012) 324–362.
34. Eilenberg, S., MacLane, S.: 自然等价的通用理论。美国数学学会交易 58(2) (1945 年 9 月) 231–294.
35. Awodey, S.: 范畴论。第二版。牛津大学出版社 (2010).
36. Barr, M., Wells, C.: 计算机科学的范畴论。第三版。Les Publications CRM, Montréal (1999). 这本书可以从 Centre de recherches mathématiques http://crm.umontreal.ca/获取.
37. Pierce, B.C.: 计算机科学家的基础范畴论。麻省理工学院出版社 (1991).
38. Rydehearn, D.: 伴随。在 Pitt, D., Abramsky, S., Poigné, A., Rydehearn, D., eds.: 范畴论和计算机科学。Lecture Notes in Computer Science. 第 240 卷，Springer Berlin / Heidelberg (1986) 51–57.
39. Spivey, M.: 列表理论的范畴论方法。在 Van de Snepscheut, J., ed.: 程序构造的数学。Lecture Notes in Computer Science. 第 375 卷，Springer Berlin / Heidelberg (1989) 399–408.
40. Bird, R.: 列表理论导论。在 Broy, M., ed.: 逻辑编程和离散设计的 NATO 高级研究所论文集，德国 Marktoberdorf, Springer Berlin / Heidelberg (1987) 5–42.
41. Bird, R.: 程序推导的函数演算。Technical Report PRG-64, Programming Research Group, 牛津大学计算机实验室 (1987).
42. Fokkinga, M.M., Meertens, L.: 伴随。Technical Report Memoranda Inf94-31, University of Twente, Enschede, 荷兰 (1994).
43. Malcolm, G.: 数据结构和程序转换。计算机科学的科学 14(2–3) (1990) 255–280.
44. Fokkinga, M.M.: 算法中的法律和秩序。University of Twente 博士论文，(1992 年 2 月).
45. Pardo, A.: 通用累积。在 Gibbons, J., Jeuring, J., eds.: Proceedings of the IFIP TC2 Working Conference on Generic Programming, Schloss Dagstuhl. Volume 243., Kluwer Academic Publishers (2002 年 7 月) 49–78.
46. Hagino, T.: 具有范畴类型构造的类型化λ演算。在 Pitt, D., Poigne, A., Rydehearn, D., eds.: Category Theory and Computer Science. Lecture Notes in Computer Science 的第 283 卷。(1987 年).
47. Connelly, R.H., Morris, F.L.: trie 数据结构的一般化。计算机科学中的数学结构 5(3) (1995 年 9 月) 381–418.
48. Okasaki, C.: 可连接的双端队列。在：1997 年 ACM SIGPLAN 国际函数式编程会议论文集，阿姆斯特丹，荷兰 (1997 年 6 月) 66–74. ACM SIGPLAN Notices, 32(8), 1997 年 8 月.
49. De Bruin, P.J.: 在构造性语言中的归纳类型。博士论文，格罗宁根大学 (1995 年).
50. Uustalu, T., Vene, V., Pardo, A.: 从余单子到递归方案。Nordic J. of Computing 8 (2001 年 9 月) 366–390.
51. Bartels, F.: 广义共归纳。Math. Struct. in Comp. Science 13 (2003) 321–348.
52. Capretta, V., Uustalu, T., Vene, V.: 从余单子到递归共代数。Information and Computation 204(4) (2006) 437–468.
53. Backhouse, R., Bijsterveld, M., Van Geldrop, R., Van der Woude, J.: 范畴固定点演算。In Pitt, D., Rydehearn, D.E., Johnstone, P., eds.: Proceedings of the 6th International Conference on Category Theory and Computer Science(CTCS '95), Cambridge, UK. Volume 953 of Lecture Notes in Computer Science., Springer-Verlag (August 1995) 159–179.