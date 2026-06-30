# Rails 食谱


![](img/b84f700fea07c0546b1a59952b790fb7_2_0.png)

莫斯科 · 圣彼得堡 · 下诺夫哥罗德 · 沃罗涅日
顿河畔罗斯托夫 · 叶卡捷琳堡 · 萨马拉 · 新西伯利亚
基辅 · 哈尔科夫 · 明斯克

2008


诸如用户身份验证、访问权限分配、与数据库服务器的最高效数据交换以及许多其他任务，都是在构建几乎任何 Web 应用程序时都需要解决的。本书使开发者无需耗费时间自行寻找解决方案，而是可以参考那些已经解决过类似任务并应对过特定场景下 Ruby on Rails 细节问题的经验。**本书对每一位具备 Ruby on Rails 基础知识、将这些知识付诸实践并希望避免每次“重新发明轮子”的读者都将大有裨益。**




## 引言

### 食谱集的价值何在？

购买一本真正的食谱集——一本烹饪书时，我不会指望它提供蔬菜切割指南或锅具使用说明。类似的信息在简明的烹饪手册中也能找到。食谱集致力于介绍那些有时你自己无法想到的菜肴制作方法。这里不进行试错的讨论，而是直接提供现成、可行的解决方案。有时涉及的是那些曾让你觉得超出自身能力范围的菜肴。

如果有人渴望掌握印度烹饪的秘诀，他会购买一本印度烹饪大师的食谱书，并严格遵循其中的所有说明。没有人会去购买那些早已众所周知的食谱。人们只对那些品质值得信赖的食谱感兴趣。或许正因如此，出自著名厨师之手的才是真正的畅销书。人们想烹饪美味的菜肴，而厨师们知道如何做到这一点，并且知道如何教你做到同样的事。

一本好的食谱集会教授烹饪技巧。有时甚至会介绍新的工具。但教学是在特定的背景下进行的，具有纯粹的实用目的，其任务不仅是教你如何使用工具。

当我编写《Rails. 食谱集》这本书时，我的目标是教你使用Rails创作一些非同寻常的东西，并且要从第一次尝试就开始。书中提供的食谱及其相关技术，源于我自身的实践，也来自伟大的Rails"主厨"：核心开发团队成员、教师、书籍作者以及其实际应用的开拓者们。

我希望不仅能向你展示如何做以及做什么，还能解释为什么一切都按照预期的方式工作。在学完所有食谱后，你将进入理解Rails的新境界，并能够为你未来的新应用列出一份令人印象深刻的、成功制作的烹饪杰作清单。

书中所有的食谱在篇幅和复杂程度上并不相同。为了给我们的厨房增添一些刺激感，我在食谱中加入了一些我称之为"开胃小菜"的简短建议。它们仅占一两页篇幅，将在你享用正餐的间隙帮助你垫垫肚子。

### 这对谁有用？

这本食谱集是为那些熟悉Rails、并希望看看经验丰富的Rails开发者如何攻克各类问题的读者准备的。

这里，如同真正的食谱集一样，你可以浏览目录，找到一些从实践角度你感兴趣的内容，并在几分钟内从头到尾掌握所有必要的知识。

我冒昧地假设你已经了解基础知识，或者可以在各种教程或互联网资源中找到相关说明。当你忙于创作时，已经没有空闲时间去浏览入门材料了。因此，如果你尚未克服学习Rails的初始阶段，请准备一本《Ruby on Rails：复杂Web应用开发》[2]，并将Rails API文档¹的链接加入收藏夹。

### Rails版本

除非另有说明，本书中的所有示例都将在Rails 1.0或更高版本下运行。部分食谱包含了Rails 1.1中引入的新特性。

### 资源

了解Rails信息的最佳去处是专门的Rails网站²。在那里你还可以找到邮件列表、网络聊天和博客的链接。

Pragmatic Programmers出版社为本书读者开设了一个论坛，用于讨论食谱、互助解决问题、进一步发展解决方案，甚至创造新的食谱。当本书的测试版发布时，该论坛成为了绝佳的创意来源，结果书中收录了读者通过电子邮件发送的几个食谱。论坛地址是：http://fora.pragprog.com/rails-recipes。

本书中几乎所有示例的源代码都可以在此处找到：http://www.pragmaticprogrammer.com/titles/fr_rr/code.html。

#### 致谢

Dave Thomas是我们行业中快速发展的Ruby领域公认的导师和值得效仿的专家。如果不是有Dave可以依靠，我根本无法想象自己会去写书。

我感谢Rails的创造者David Heinemeier Hansson，他指导了我的工作，也感谢众多Ruby拥护者的持续和无私的奉献。自从我们因对Ruby的热爱而相识以来，David一直是我的朋友和帮手。他的想法和支持在很大程度上决定了这本书的价值。

我感谢Shaun Fanning和Steve Smith，他们围绕这样一个出色的产品聚集了一群人，并且有足够的勇气和远见，从零开始投入Rails的工作。作为一名程序员，我曾梦想在Naviance工作，而我们所创造事物的深度和复杂度，成为了我作为一名整体软件开发者和特定Rails开发者成长的催化剂。

有时我觉得Mike Clark能读懂我的心思想法，因为他总是在最关键的时刻，突然在我的邮件程序里留下某个有力的评论或绝妙的食谱创意。

Sean Mountcastle、Frederick Ros、Bruce Williams、Tim Case、Marcel Molina, Jr.、Rick Olson、Jamis Buck、Luke Redpath、David Vincelli、Tim Lucas、Shaun Fanning、Tom Moertel、Jeremy Kemper、Scott Barron、David Alan Black、Dave Thomas和Mike Clark——所有这些人都贡献了完整的食谱，或者是代码和想法，让这些或那些食谱得以诞生。这本书是集体努力的结果，我无比感谢所有参与者。

在编写本书的过程中，Rails开发团队充当了共鸣板的角色，他们的贡献无法估量。在写书期间，我可以花数小时与那些创造书中所述功能的人讨论想法、克服困难。我感谢Scott Barron、Jamis Buck、Thomas Fuchs、David Heinemeier Hansson、Jeremy Kemper、Michael Koziarski、Tobias Lütke、Marcel Molina, Jr.、Rick Olson、Nicholas Seckar、Sam Stephenson和Florian Weber，感谢他们让我——形象地说——成为一只坐在墙上的苍蝇，见证了这个出色软件工具的演变过程。

这本书在最早的写作阶段是以电子测试版的形式发布的。我们这些撰写Ruby相关书籍的作者，得到了这个领域最富思考力和最有帮助的受众群体的祝福。为了提高书籍质量，它被分发给了这些最早的读者。我感谢他们报告错误，提出建议，有时甚至贡献了完整的食谱。

最后也是最深的感谢，要给Kelly，感谢她以极大的耐心，忍受了我在Ruby上漫长的编程日，随后是漫长的夜晚和周末，将这些劳动成果整理到未来书页之中。没有你，我可能根本无法完成这一切。

Chad Fowler。
2006年5月
chad@chadfowler.com

### 来自出版社

您的意见、建议和问题，请发送电子邮件至 comp@piter.com（彼得出版社，计算机编辑部）。
我们很乐意听到您的意见！
关于我们的图书的详细信息，请访问出版社网站 http://www.piter.com。



## 第1章

## 与用户界面相关的配方

### 配方 1. 表单的本地编辑

#### 问题

在应用程序中，经常会遇到需要用户进行轻微编辑的数据片段。如果能为用户提供一种简单的方法，让他们在数据所在位置直接编辑数据，而无需打开单独的表单，那就太好了。

#### 解决方案

在 Rails 中实现本地编辑相当简单，只需使用属于 script.aculo.us 库的 InPlaceEditor 控件及其相关的辅助方法。让我们直接进入正题，在实践中测试所有这些。首先，创建一个模型和控制器，用于演示。假设我们正在创建的应用程序是一个简单的地址簿。将使用以下 Active Record 迁移来定义数据模式：

```ruby
# InPlaceEditing/db/migrate/001_add_contacts_table.rb
class AddContactsTable < ActiveRecord::Migration
  def self.up
    create_table :contacts do |t|
      t.column :name, :string
      t.column :email, :string
      t.column :phone, :string
      t.column :address_line1, :string
      t.column :address_line2, :string
      t.column :city, :string
      t.column :state, :string
      t.column :country, :string
      t.column :postal_code, :string
    end
  end

  def self.down
    drop_table :contacts
  end
end
```

现在，我们将使用为我们 Contact 类默认生成的模型。为了节省时间，我们可以使用脚手架工具生成模型、控制器和一些简单的视图，脚手架是 Rails 应用程序的临时平台：

```bash
chad> ruby script/generate scaffold Contact
exists app/controllers/
: : :
create app/views/layouts/contacts.rhtml
create public/stylesheets/scaffold.css
```

现在可以启动 `script/server` 脚本，访问 `http://localhost:3000/contacts/` 并添加一两个联系人。点击刚刚添加的某个联系人上的 "Show" 链接。将会出现一个普通的页面，在白色背景上显示所选联系人的无格式详细信息。我们打算正是在这个页面上添加本地编辑工具。

首先，要使用 Ajax，需要确保所有必要的 JavaScript 文件都包含在视图中。在 HTML 文档的 `<head>` 块中的任何位置，需要进行以下调用：

```erb
<%= javascript_include_tag :defaults %>
```

通常，我会将此声明放在应用程序默认使用的布局中（在 `app/views/layouts/application.rhtml` 文件中），这样我就不必在每个创建的视图中考虑包含它（以及包含应用程序通用的样式设置、标记等）。如果 Ajax 效果仅在应用程序的某个独立部分中使用，可以使用本地包含 JavaScript 文件的方法。在本例中，脚手架生成器已为我们创建了位于 `app/views/layouts` 目录中的布局 `contacts.rhtml`。在此布局中，可以在调用 `stylesheet_link_tag()` 方法之后立即包含 JavaScript。

在编辑器中打开 `app/views/contacts/show.rhtml` 文件。最初它看起来如下所示：

```erb
# InPlaceEditing/app/views/contacts/show.rhtml.default
<% for column in Contact.content_columns %>
<p>
  <b><%= column.human_name %>:</b> <%=h @contact.send(column.name) %>
</p>
<% end %>

<%= link_to 'Edit', :action => 'edit', :id => @contact %> |
<%= link_to 'Back', :action => 'list' %>
```

默认使用的 `show()` 视图会遍历模型的列，并动态显示列名及其值，在屏幕上形成如图 1.1 所示的图像。

![图 1.1. 脚手架的标准视图](img/b84f700fea07c0546b1a59952b790fb7_13_0.png)

图 1.1. 脚手架的标准视图

让我们从这个文件开始，为它的字段添加本地编辑工具。首先删除不再需要的 "Edit" 链接。然后将显示的值放入本地编辑辅助方法的调用中。现在 `show.rhtml` 文件将如下所示：

```erb
# InPlaceEditing/app/views/contacts/show.rhtml
<% for column in Contact.content_columns %>
<p>
    <b><%= column.human_name %>:</b>
    <%= in_place_editor_field :contact, column.name, {}, :rows => 1 %>
</p>
<% end %>
<%= link_to 'Назад', :action => 'list' %>
```

`in_place_editor_field()` 辅助方法需要知道，我们需要为我们正在遍历的模型列名属性创建一个实例变量的编辑工具，该实例变量名为 `@contact`。更具体地说，如果我们不是使用脚手架，那么为 Contact 创建姓名编辑工具的代码片段将是：

```erb
<%= in_place_editor_field :contact, :name %>
```

请注意，在 `in_place_editor_field()` 方法中，作为第一个参数，假定使用实例变量的名称，而不是实例本身（因此使用 `:contact` 而不是 `@contact`）。

在刷新由 `show()` 视图生成的页面后，将能够点击联系人信息中的某个值，从而自动打开如下所示的编辑工具：

![就地编辑](img/b84f700fea07c0546b1a59952b790fb7_14_0.png)

点击 "OK" 按钮将导致出现一个极其令人不快的 JavaScript 错误警告。但这完全在预料之中。本地编辑工具创建了一个用于编辑联系人信息的表单，但没有将其映射到任何将该信息发送到的操作。查看应用程序的日志文件，可以看到以下行：

```
127.0.0.1 . . . "POST /contacts/set_contact_name/1 HTTP/1.1" 404 581
```

这意味着应用程序试图向名为 `set_contact_name()` 的操作发送 POST 请求（根据命名约定），并收到了 404（未找到）响应代码。

现在可以查看 `ContactsController` 类并在其中定义 `set_contact_name()` 方法，但这项任务并不超出 Rails 中有效的约定范围，因此在解决时完全可以依赖这些约定！打开控制器文件 `app/controllers/contacts_controller.rb`，并在类定义之后立即（合适的位置是第二行）插入以下内容：

```ruby
in_place_edit_for :contact, :name
```

如果现在返回浏览器，修改姓名 (name) 数据并再次点击 "OK" 按钮，数据将被更改、保存并重新显示。调用 `in_place_edit_for()` 方法会动态定义 `set_contact_name()` 操作，该操作会为我们执行所有名称更新操作。页面上显示的其他属性将无法编辑，因为控制器没有收到生成相应操作的指令。当然，可以复制并粘贴刚刚创建的行，只需更改其中的属性名称。由于我们需要获取模型 `Contact` 中所有属性的编辑工具，而创建的脚手架已经向我们展示了如何将模型列名传递给方法，让我们遵循 DRY 原则（不要重复代码）。将现有的 `in_place_edit_for()` 方法调用替换为以下内容：

```ruby
# InPlaceEditing/app/controllers/contacts_controller.rb
Contact.content_columns.each do |column|
  in_place_edit_for :contact, column.name
end
```

现在所有属性对应的本地编辑工具都将保存所做的更改。一旦确定 `in_place_edit_for` 方法会生成相应命名的操作来处理更新的数据，还需要理解的是，为了在编辑过程中实现某种特殊行为，必须自己定义处理更新的操作。例如，如果需要对邮政编码更新进行特殊处理，需要定义名为 `set_contact_postal_code()` 的操作。本地编辑工具创建的表单传递了两个重要参数：联系人信息的标识符（很可能称为 `id`）和用于更新的新值（参数键为 `value`）。

#### RAISE() — 你的朋友

如果我到目前为止还没有讲述如何自己创建本地编辑操作，那么你如何知道该怎么做呢？

我们在配方中看到，通过查看日志文件，可以确定 Ajax 控件试图调用哪个操作。但其创建的 POST 请求的特性使得无法在日志中看到其参数。那么，如何在不查看一大堆源代码的情况下，知道应该从自动生成的表单中期望哪些参数呢？

为此，我创建了一个在日志中看到的名称的操作，内容如下：

```ruby
def set_contact_name
  raise params.inspect
end
```

在提交表单数据时，我看到了 Rails 创建的错误消息，在其顶部列出了传递的参数。

#### 注意

对于存储在数据库中的信息更新，本地编辑工具使用 Active Record 的 `update_attribute()` 方法。此方法绕过了 Active Record 模型执行的数据验证。如果每次更新都需要进行数据可接受性检查，那么为了处理本地编辑的结果，需要创建自己的操作。

嗯，很好，我们的可编辑字段完全可以正常工作。但它们看起来有点糟糕。例如，如何让文本字段稍长一些？因为一些较长的电子邮件地址或姓名可能无法放入默认设置的文本字段大小。许多 Rails 辅助方法接受额外的参数，这些参数可以直接传递给发送的 HTML 元素，从而可以轻松控制长度等因素。

在 InPlaceEditor 中，情况略有不同（并且，根据某些人的观点，更好）。它默认在生成的表单中设置一个类名，该类名随后可用作 CSS 选择器。因此，要调整生成的文本字段的大小，可以使用以下 CSS：

.inplaceeditor-form input[type="text"] {
    width: 260px;
}

当然，既然这里使用了CSS，那么就可以实现这项技术的所有可能性。

#### 讨论

您可能已经注意到，在这个示例中，我们假设编辑了文本框中的所有数据。但是，通过使用 `in_place_editor_field()` 方法的第四个参数 `:rows`，我们可以让 InPlaceEditor 创建文本框或者多行文本框——`<textarea>`。任何大于1的值都会使 InPlaceEditor 生成 `<textarea>`。

那么，如果需要编辑的不仅仅是可重新排列的文本元素，该怎么办呢？对于这个问题，InPlaceEditor 的发布版本中没有提供解决方案。要学习如何自行解决此问题，请参考配方编号2“创建自己的 JavaScript 助手”。

同样很容易注意到，如果字段没有值，InPlaceEditor 将不允许通过单击来编辑它。可以通过用默认值填充空字段来绕过此限制，例如：“单击进行更改”。

### 配方编号2. 创建自己的 JavaScript 助手

#### 问题

Rails 让我们很高兴地享受到在用户界面中使用 JavaScript 的许多优势，把我从我不喜欢的工作中解放出来——即手工创建 JavaScript 代码。Rails 中有很多神奇的单行表达式，它们可以创建令人印象深刻的用户界面效果，而不需要使用任何一行 JavaScript。

不幸的是，Rails 并不能解决我遇到的所有用户界面问题。尽管 JavaScript 助手库将会不断扩充（无论是在发布的核心代码中，还是在用户创建的外部模块中），但无论有多少免费发布的代码可用，在创建具有复杂用户界面的 Web 应用程序时，都难免会遇到一些需要自己编写 JavaScript 代码的棘手问题。

这些小的 JavaScript 片段往往在自身项目或公司之外找不到应用场景，但它们将在我个人的作品中被重复使用。

如何将不起眼的 JavaScript 单行代码片段转换成自己的神奇表达式呢？

#### 解决方案

在这个配方中，我们将稍微涉及 JavaScript 和 Ruby。我们打算创建一个小型的 JavaScript 库，然后将其放入一个辅助 Ruby 方法中，之后就可以从视图中调用它。

阅读完配方编号1后，您可能已经理解，内置的 InPlaceEditor 工具仅为本地编辑提供了生成文本框的机制。为了演示如何创建 JavaScript 助手，我们打算扩展 InPlaceEditor，使其也能够生成 HTML 标签 `<select>`，这样用户在单击编辑元素时，将看到一个可用值的列表，而不是一个可以输入任何内容的文本框。

我们假定将使用与配方编号1中相同的地址簿管理应用程序。如果您还没有使用过该应用程序，请为 Contact 模型创建迁移和临时平台脚本。由于我们打算使用 Ajax 技术，请不要忘记在布局文件 `app/views/layouts/contacts.rhtml` 中包含必要的 JavaScript 文件。

让我们从动作 `show()` 的简化视图开始。文件 `app/views/contacts/show.rhtml` 应该如下所示：

MakingYourOwnJavaScriptHelper/app/views/contacts/show.rhtml.first_version

```html
<p>
    <b>姓名:</b> <%= in_place_editor_field :contact, :name %> <br />
    <b>国家:</b> <%= in_place_editor_field :contact, :country %>
</p>
<br />

<%= link_to '返回', :action => 'list' %>
```

在此视图中，允许对数据库中存储的任何 Contact 对象的 `name()` 和 `country()` 属性进行本地编辑。单击国家名称时，将打开一个文本框，类似于下图所示。

![](img/b84f700fea07c0546b1a59952b790fb7_17_0.png)

返回

在视图中调用 `in_place_editor_field()` 方法将生成以下普通的 JavaScript 代码（您可以通过查看浏览器中的源 HTML 代码自行验证）：

```html
<b>国家:</b>
<span class="in_place_editor_field" id="contact_country_1_in_place_editor"
>
美国
</span>
<script type="text/javascript" >
    new Ajax.InPlaceEditor('contact_country_1_in_place_editor',
                           '/contacts/set_contact_country/1')
</script>
```

看来，这些助手也并不那么神奇。它们所能做的就是生成 JavaScript 和 HTML 片段。这只是普通的文本创建，而这实际上就是 JavaScript 代码。

您当然记得，我们打算创建自己的 InPlaceEditor 扩展，以便浏览器发送 `<select>` 标签而不是文本框。由于我们刚刚查看的源 HTML 代码表明 InPlaceEditor 只生成 JavaScript 调用，因此为了创建所需的属性，我们必须深入到 InPlaceEditor 工具的内部。

InPlaceEditor 工具定义在文件 `public/javascripts/controls.js` 中。查看其源代码，可以注意到其中初始化了鼠标点击事件与函数 `enterEditMode()` 的关联。在 `enterEditMode()` 函数的定义中，可以跟踪到 `createForm()` 函数的调用，而在该函数中，又调用了 `createEditField()` 函数。总之，总结一下（并忽略细节），在本地编辑工具中的文本上单击会导致 JavaScript 函数 `createForm()` 被调用，该函数在设置可编辑字段时又依赖于 `createEditField()` 函数。`createEditField()` 函数创建一个文本类型的 `<input>` 字段或一个 `<textarea>` 字段，并将其添加到表单中。

到目前为止一切顺利，`createEditField()` 函数是替换 InPlaceEditor 在创建字段时所表现出的行为的合适且完全可理解的起点。在 JavaScript 中执行此操作有多种可能性。我们不会深入探讨实现细节，而是利用 Prototype JavaScript 库中提供的继承机制，对 InPlaceEditor 的子类进行操作。

我们将创建自己的类，名为 `InPlaceSelectEditor`，在该类中，我们将简单地替换 InPlaceEditor 中已有的 `createEditField()` 方法。

让我们在 `public/javascripts` 目录下的 `in_place_select_editor.js` 文件中创建一个新的 JavaScript 类。如有需要，此文件可以被包含在任何页面中。该文件的内容应如下所示：

MakingYourOwnJavaScriptHelper/public/javascripts/in_place_select_editor.js

```javascript
第1行   Ajax.InPlaceSelectEditor = Class.create();
-
Object.extend(Object.extend(Ajax.InPlaceSelectEditor.prototype,
-
                                Ajax.InPlaceEditor.prototype), {
-
              createEditField: function() {
5                  var text;
-
                  if(this.options.loadTextURL) {
-
                      text = this.options.loadingText;
-
                  } else {
-
                      text = this.getText();
10  }
-   this.options.textarea = false;
-   var selectField = document.createElement("select" );
-   selectField.name = "value" ;
15  selectField.innerHTML=this.options.selectOptionsHTML ||
-       "<option>" + text + "</option>" ;
-   $A(selectField.options).each(function(opt, index){
-       if(text == opt.value) {
-           selectField.selectedIndex = index;
20  }
-   );
-   selectField.style.backgroundColor =
-   this.options.highlightcolor;
-   this.editField = selectField;
25  if(this.options.loadTextURL) {
-       this.loadExternalText();
-   }
-   this.form.appendChild(this.editField);
-   }
-   });
```

让我们不深入探讨 InPlaceEditor 的内部内容，简要查看这段 JavaScript 代码，以理解所有关键点。首先，创建一个新的类 `InPlaceSelectEditor`，它扩展了 `InPlaceEditor` 类，然后重写了 `createEditField()` 方法。从第六行开始，为字段的当前值设置了变量 `text`。然后在第十二行，创建了一个新的 `<select>` 元素，并在下一行将其名称设置为 "value"。InPlaceEditor 在服务器端生成的操作将等待名为 "value" 的参数中的数据。

在第十四行，提取了 `selectOptionsHTML` 参数的值，该参数可以作为第三个参数（表示一个 JavaScript 哈希）传递给 `InPlaceSelectEditor` 构造函数。刚刚创建的 `<select>` 标签的 `innerHTML` 值被设置为传递给它的参数块，或者包含当前字段值的单个参数¹。

最后，从第16行开始的循环遍历每个参数，直到找到当前字段的值，并将该参数设置为选中状态。

如果没有这段代码，选择字段的初始值将是不可预测的，并且与当前设置的值不同。

¹ 尽管有保证说此代码在 Firefox 和 Safari 浏览器中有效，但就 Internet Explorer 而言，它对 HTML 的处理更为挑剔。为了使一切在 Internet Explorer 中也能正常工作，需要通过编程方式创建 DOM 元素。为避免使材料复杂化和臃肿，我们将此改进作为您的 JavaScript 工作练习留给您。

现在JavaScript代码已经定义好了，我们需要通过布局文件 `app/views/layouts/contact.rhtml` 将其包含到页面中。具体操作如下：

# MakingYourOwnJavaScriptHelper/app/views/layouts/contacts.rhtml

```erb
<%= javascript_include_tag "in_place_select_editor" %>
```

现在让我们创建一个简单的演示视图，以便查看这个新JavaScript类的实际效果。在目录 `app/views/contacts/demo.rhtml` 中创建一个新视图，包含以下代码：

# MakingYourOwnJavaScriptHelper/app/views/contacts/demo.rhtml

```erb
<span class="in_place_editor_field" id="an_element_we_want_to_edit" >Some Value</span>
<script type="text/javascript" >
    new Ajax.InPlaceSelectEditor(
        'элемент_подлежащий_редактированию',
        '/используемый_для_обновления/url',
        { selectOptionsHTML: '<option>Некое значение</option>' +
                         '<option>Еще одно</option>' +
                         '<option>И еще одно</option>'});
</script>
```

这里使用的参数与传递给原始 `InPlaceEditor` 的参数相同，唯一的区别是第三个（可选的）哈希参数可以接受额外的键 `selectOptionsHTML`。

现在，既然JavaScript相关的部分都能正常工作了，我们究竟该如何避免编写JavaScript代码呢？是时候创建辅助方法了！
我们已经看到，Rails中使用的JavaScript辅助方法本质上只是生成作为JavaScript代码的文本。那么，要生成这样的辅助方法需要做什么呢？总的来说，我们需要生成与我们在上一个演示示例中手动编写的代码等效的代码。

我们稍微取巧一下，在Action Pack的 `java_script_macros_helper.rb` 文件中查找（然后复制）`in_place_editor_field()` 方法的定义。新辅助方法的实现将包含两个方法，它们位于构成 `InPlaceEditor` 基础的代码之后。为了使其对所有视图可用，我们将它放在 `app/helpers/application_helper.rb` 文件中。我们将第一个方法命名为 `in_place_select_editor_field()`。由于我们希望实现传递对象和字段名的功能，`in_place_select_editor_field()` 方法的任务是基于提供的对象和字段名设置参数 `id` 和 `url`，以便传递给JavaScript类 `InPlaceSelectEditor`。以下是其实现方式：

# MakingYourOwnJavaScriptHelper/app/helpers/application_helper.rb

```ruby
def in_place_select_editor_field(object, method, tag_options = {},
                                in_place_editor_options = {})
  tag = ::ActionView::Helpers::InstanceTag.new(object, method, self)
  tag_options = { :tag => "span" ,
                  :id => "#{object}_#{method}_#{tag.object.id}_in_place_editor" ,
                  :class => "in_place_editor_field" }.merge!(tag_options)
  in_place_editor_options[:url] =
      in_place_editor_options[:url] ||
      url_for({ :action => "set_#{object}_#{method}" ,
                  :id => tag.object.id })
  tag.to_content_tag(tag_options.delete(:tag), tag_options) +
      in_place_select_editor(tag_options[:id], in_place_editor_options)
end
```

现在可以注意到，这个方法将职责委托给了 `in_place_select_editor()` 方法，该方法负责生成将被插入到执行视图中的JavaScript文本。而 `in_place_select_editor()` 方法应该如下所示：

```ruby
def in_place_select_editor(field_id, options = {})
    function = "new Ajax.InPlaceSelectEditor("
    function << "'#{field_id}', "
    function << "'#{url_for(options[:url])}'"
    function << (', ' + options_for_javascript(
      {
        'selectOptionsHTML' =>
        %('#{escape_javascript(options[:select_options].gsub(/\n/, ""))}')
      }
    )
    ) if options[:select_options]
    function << ')'
    javascript_tag(function)
end
```

提供参数 `selectOptionsHTML` 的方式有一个积极的副作用，那就是它简化了Rails中用于处理表单参数的辅助方法的应用。
为了使工作达到逻辑上的完成，让我们来看一下文件 `app/views/contacts/show.rhtml`，它已经修改为使用我们的新辅助方法。请注意，国家列表是由Rails内置的辅助方法 `country_options_for_select()` 提供的。

MakingYourOwnJavaScriptHelper/app/views/contacts/show.rhtml

```erb
<p>
    <b>Имя:</b>
        <%= in_place_editor_field :contact, :name %> <br />
    <b>Страна:</b>
        <%= in_place_select_editor_field(
            :contact,
            :country,
            {},
            :selected_options => country_options_for_select) %>
</p>
<br />

<%= link_to 'Назад', :action => 'list' %>
```

点击国家名称后，表单将呈现出如图1.2所示的外观。

![图1.2](img/b84f700fea07c0546b1a59952b790fb7_22_0.png)

图1.2. 我们创建的JavaScript辅助方法在实际运行

#### 讨论

在我们的辅助方法 `in_place_select_editor_field()` 和 `in_place_select_editor()` 中，包含了太多重复的代码。Rails内置的JavaScript辅助方法 `in_place_editor_field()` 和 `in_place_editor()` 并非为了易于扩展而设计。

使它们更通用、更容易被扩展并不太难，这也能减少和简化我们自制的辅助方法。做这件事会很不错，但对于本书来说，它可能不是一个足够清晰的示例。所以，这里有一个课后作业：让本地编辑辅助方法变得更通用，使其具有可扩展性，然后将这个辅助方法接入其中。发布你得到的结果。

### 配方 3：实现实时预览

#### 致谢

本配方的技术借鉴自 Typo 博客引擎 (http://typosphere.org/)。

#### 问题

我们希望为用户提供在编辑数据时进行实时预览的能力，这样就不会出现数据提交后格式错误的情况（例如，当涉及到一篇即将公之于众的日记条目时）。

#### 解决方案

实时预览可以利用Rails内置的JavaScript辅助方法轻松实现。对于这个配方，我们将仅创建一个用于创建日记条目的最简单表单的实时预览。

在创建任何与Ajax相关的Rails效果时，首要任务是确保代码中包含所需的JavaScript库。为了实现实时预览效果，只需要包含一个库——Prototype。我建议在应用的主模板中进行包含（在我们的例子中是 `layouts/standard.rhtml` 文件）：

```erb
<html>
    <head>
        <%= javascript_include_tag "prototype" %>
    </head>
    <body>
    ...
    </body>
</html>
```

现在，在确保加载了所需的JavaScript库之后，我们需要创建支持日记条目输入的模型和控制器。我们将调用 `Entry` 类作为模型类，为其传递 `title` 和 `body` 属性。如果您希望继续工作而不定义相应的Active Record表，那么文件 `app/models/entry.rb` 应如下所示：

```ruby
class Entry
    attr_accessor :title, :body
end
```

控制器将命名为 `DiaryController`。我们将在文件 `app/controllers/diary_controller.rb` 中创建它。让我们保持基础，并将创建新条目的动作命名为 `new()`：

```ruby
def new
    @entry = Entry.new
end
```

现在轮到核心功能了。我们将在这个动作创建的视图中施展魔法。创建文件 `app/views/diary/new.rhtml`，并赋予其如下外观：

```erb
<%= start_form_tag({:action => "save" },
                        :id => "entry-form" )
%>
<%= text_field :entry, :title %><br />
<%= text_area :entry, :body %><br />
<%= submit_tag "Save" %>
<%= end_form_tag %>

<%= observe_form "entry-form" ,
                  :frequency => 1,
                  :update => "live-preview",
                  :complete => "Element.show('live-preview')",
                  :url => { :action => "preview" } %>

<div id="live-preview" style="display: none; border: 1px solid"></div>
```

我们创建了一个标准的、通用的表单，其 `id` 值为 `entry-form`，因此可以从其余所有代码中引用它。表单定义之后是对 `observe_form()` 辅助方法的调用，它生成所需的JavaScript代码，用于轮询页面上渲染的每个表单元素（通过 `id` 引用它）并查找更改。轮询将通过参数 `:frequency` 指定的时间间隔（以秒为单位）进行。一旦检测到更改，就会向参数 `:url` 定义的URL发起调用，并将表单数据作为参数传递。参数 `:update` 指定了一个HTML元素（同样是通过其 `id`），其内容将被URL调用的结果更新。在本例中，用于实时预览的 `<div>` 元素的内容将被 `preview()` 动作调用最终返回的内容更新。

为了使实时预览元素在页面初始加载时不可见，我们使用了内联CSS。在用户输入任何数据之前，实时预览元素中没有内容可显示。传递给 `observe_form()` 辅助方法的参数 `:complete` 规定了在 `preview()` 动作调用完成后，执行一段JavaScript代码，该代码将显示实时预览元素。

如果在实时预览中只需要显示一个字段，我们可以改用 `observe_field()` 辅助方法。

现在只剩下确保 `preview()` 动作被执行。以下是控制器中的该动作代码：

```ruby
def preview
  render :layout => false
end
```

该动作代码执行的唯一任务是“短路”应用程序中使用的标准数据提交模式。由于我们打算在日记条目创建页面上更新实时预览元素，并且仅使用 `preview()` 动作返回的结果，因此不需要返回完整的HTML页面。我们只需要一个片段，它在更丰富的屏幕内容中有特定的含义。

为 `preview()` 动作设计的视图位于文件 `app/views/diary/preview.rhtml`，其内容应如下所示：

```erb
<h2>Просмотр дневниковой записи</h2>
<h3><%= params[:entry][:title] %></h3>
<%= textilize params[:entry][:body] %>
```

就是这样！这个视图使用HTML标题显示条目标题，然后使用 `textilize()` 方法生成HTML输出。在这个

## Метода используется библиотека RedCloth для преобразования простой текстовой разметки в HTML.
Теперь можно загрузить форму ввода дневниковой записи и посмотреть, как обычный текст преобразуется в HTML еще до того, как будет сделан щелчок на кнопке «Обновить».

## Обсуждение

Параметру `frequency`, используемому в методах `observe_field()` и `observe_form()`, можно присвоить нулевое или отрицательное значение, что приведет к обзору поля в реальном масштабе времени. Казалось бы, что может быть плохого в мгновенной реакции пользовательского интерфейса, но на самом деле она будет подавлена, не говоря уже о дополнительной тяжелой нагрузке на серверы. При отслеживании изменений в реальном масштабе времени каждое изменение вызовет отправку запроса на сервер, от которого нужно ждать результата, чтобы увидеть обновление на экране. Изменения становятся в очередь, в результате чего обновления оперативного просмотра медленно следуют за ними, ожидая очередного перехвата.

### Рецепт № 4. Автозаполнение текстового поля

#### Проблема

Вам наверняка приходилось пользоваться изящной работой элементов управления, обладающих свойством автозаполнения. Вы точно знаете, стоит только приступить к вводу данных, как приложение еще до завершения ввода начнет динамический подбор соответствий. Это был самый впечатляющий писк моды в девяностых годах прошлого столетия.
Для нового, сногсшибательного приложения вполне естественно желание оформить стильный поиск.

#### Решение

В Rails имеется удивительно простой в использовании элемент управления с автозаполнением, который является частью JavaScript-библиотеки script.aculo.us.
С его помощью можно вполне справиться с задачей и получить привлекательное, современное поле поиска менее чем в десяти строчках кода.
Представьте, что у вас есть приложение кулинарных рецептов и желание быстрого поиска рецептов по названиям. Предположим, что все необходимые таблицы базы данных и классы модели уже созданы, а миграция Active Record для создания таблиц выглядит следующим образом:

```ruby
3_add_recipes.rb
    def self.up
        create_table "recipes" do |t|
            t.column "name", :string
            t.column "region", :string
        end
    end
    t.column "instructions", :text
  end
  create_table "ingredients" do |t|
    t.column "recipe_id", :integer
    t.column "name", :string
    t.column "unit", :string
    t.column "quantity", :integer
  end
end
```

Теперь давайте создадим для поиска новый контроллер и представление:

```bash
app> script/generate controller Search
:::
```

Теперь, чтобы создать новое представление для контроллера поиска, давайте отредактируем файл `search.rhtml`, в котором будет реализовано наше модное автозаполнение. Как видите, для этого много кода не потребуется:

`live_search/search.rhtml`

```erb
<html>
<head>
    <%= javascript_include_tag :defaults %>
</head>
<body>
    <%= text_field_with_auto_complete :recipe, :name %>
</body>
</html>
```

Первое, что бросается в глаза, — строка в самом начале кода с содержимым `javascript_include_tag :defaults`. Про эту строку нетрудно и забыть, а потом куда сложнее понять, что случилось. Эта строка в код включает файлы JavaScript, осуществляющие Rails-Ajax-волшебство. Без нее, в зависимости от типа используемого браузера, будет отображаться что-нибудь, начиная загадочными сообщениями об ошибке и заканчивая безжизненными формами HTML, без объяснения, что модная вставка отсутствует. Это может вызвать столь сильное раздражение, что я хочу обратить ваше внимание на следующий лозунг:

> **НЕ ЗАБЫВАЙТЕ ВКЛЮЧАТЬ В КОД ФАЙЛЫ JAVASCRIPT!**

Теперь, когда магические заклинания включены в код, мы можем их вызвать:

```erb
<%= text_field_with_auto_complete :recipe, :name %>
```

Это приведет к тому, что Rails создаст текстовое поле со всеми необходимыми JavaScript-прикреплениями. Так же, как и большинство других помощников Rails, метод `text_field_with_auto_complete()` не содержит ничего такого, что нельзя было бы сделать самостоятельно.
Но если вам когда-либо приходилось прикреплять JavaScript-обработку событий к HTML-элементам, вы поймете, какую реальную пользу приносят помощники.

Все, что клиент набирает, подключено к коду JavaScript, который наблюдает за текстовым полем и, по мере того как пользователь набирает текст в браузере, посылает запросы серверу. И еще один, завершающий, ингредиент — надо сообщить серверу, что следует делать при получении этих запросов. Привязка клиентских запросов к модели приложения весьма тривиальна. Она осуществляется одной строкой, включенной в `SearchController`:

```ruby
live_search/search_controller.rb
class SearchController < ApplicationController
  auto_complete_for :recipe, :name
end
```

Этой строкой Rails предписывается динамическая генерация метода действия под названием `auto_complete_for_recipe_name()`, который будет осуществлять поиск объектов, соответствующих введенному тексту, и отправлять результаты. В браузере эти результаты будут попадать в `innerHTML`, расположенный в `<div>`-элементе DHTML-автозаполнения, создавая привлекательный всплывающий эффект.

### Рецепт № 5. Создание сортируемого списка с перетаскиваемыми элементами

#### Благодарность

Спасибо Брюсу Уильямсу (Bruce Williams) за код, вдохновивший меня на этот рецепт.

#### Проблема

В приложении есть модель со списком, который нужно отсортировать. Желательно управлять порядком сортировки списка, находящегося в базе данных, и предоставить пользователям привлекательный, современный интерфейс с перетаскиванием, позволяющий установить порядок следования элементов списка.

#### Решение

Предположим, что создается приложение для управления списком закупаемых продуктов. Учитывая размеры современных американских продуктовых супермаркетов, прежде чем добраться до торговых рядов, важно выработать стратегию закупок. В противном случае можно потратить впустую драгоценные часы жизни, следуя по неоптимальным закупочным маршрутам. Файл миграции Active Record для приложения по оптимизации закупок имеет следующий вид:

```ruby
DragAndDropSortableList/db/migrate/001_add_person_and_grocery_lists_and_food_items_tables.rb
class AddPersonAndGroceryListsAndFoodItemsTables < ActiveRecord::Migration
  def self.up
    create_table :people do |t|
      t.column :name, :string
    end

    create_table :grocery_lists do |t|
      t.column :name, :string
      t.column :person_id, :integer
    end

    create_table :food_items do |t|
      t.column :grocery_list_id, :integer
      t.column :position, :integer
      t.column :name, :string
      t.column :quantity, :integer
    end
  end

  def self.down
    drop_table :people
    drop_table :grocery_lists
    drop_table :food_items
  end
end
```

Из кода видно, что у нас есть таблицы со списком людей, списками закупок и записями продуктов, попадающими в эти списки (наряду с нужным количеством каждого продукта). Все они связаны стандартным в Active Record отношении `has_many()`, за исключением столбца `position` в таблице `food_items`. Через пару минут мы поймем, что этот столбец играет особую роль.
Все связанные с таблицами файлы моделей одинаково коротки и незатейливы. Модели `Person` принадлежит множество объектов `GroceryList`:

`DragAndDropSortableList/app/models/person.rb`

```ruby
class Person < ActiveRecord::Base
    has_many :grocery_lists
end
```

А у каждой модели `GroceryList` имеется список объектов `FoodItem`, который будет извлекаться в соответствии со значением столбца `position` таблицы `food_items`:

`DragAndDropSortableList/app/models/grocery_list.rb`

```ruby
class GroceryList < ActiveRecord::Base
    has_many :food_items, :order => :position
    belongs_to :person
end
```

И наконец, мы дошли до самого вкусного. Класс `FoodItem` содержит объявление Active Record `acts_as_list()`, позволяющее содержащемуся в нем объекту (`GroceryList`) «автоматически» управлять порядком следования его элементов:

`DragAndDropSortableList/app/models/food_item.rb`

```ruby
class FoodItem < ActiveRecord::Base
  belongs_to :grocery_list
  acts_as_list :scope => :grocery_list
end
```

Параметр `:scope` сообщает `acts_as_list()`, что порядок сортировки распространяется на содержимое одного списка, элементы которого имеют одинаковый `grocery_list_id`. Таким образом, сортировка одного закупочного списка не повлияет на порядок, установленный в других списках.

Имя столбца `position` играет для `acts_as_list()` особую роль. По соглашению, когда в модели присутствует объявление `acts_as_list()`, Rails будет автоматически использовать это имя столбца для управления порядком сортировки. Если здесь нужно будет использовать нестандартное имя столбца, то можно передать объявлению параметр `:column`, но для нашего скромного списка продуктов имеет смысл имя `position`, поэтому мы его оставим в покое.

После запуска миграции и создания файлов моделей, давайте включим консоль Rails и испытаем эту новую структуру:

```ruby
chad> ruby script/console
>> kelly = Person.create(:name => "Келли")
=> #<Person:0x26ec854 ...>>
>> list = kelly.grocery_lists.create(:name => "Званый обед по случаю Нового года по тибетскому календарю")
=> #<GroceryList:0x26b9788 ...>>
>> list.food_items.create(:name => "Мешок муки", :quantity => 1)
=> #<FoodItem:0x26a8898 ...>>
>> list.food_items.create(:name => "Фунт говяжьего фарша", :quantity => 2)
=> #<FoodItem:0x269b60c ...>>
>> list.food_items.create(:name => "Зубок чеснока", :quantity => 5)
=> #<FoodItem:0x26937e0 ...>>
```

Итак, теперь в нашей базе данных есть человек по имени Келли, который, похоже, планирует вечеринку по случаю празднования Нового года по тибетскому календарю. Пока в ее списке лишь три наименования. Разумеется, под списком еще не подведена черта, но вы сможете приготовить тибетское блюдо и из этих трех ингредиентов. Давайте взглянем на то, что произошло со столбцом `position` при создании этих объектов:

```ruby
>> list.food_items.find_by_name("Пунд говяжьего фарша").position
=> 2
>> list.food_items.find_by_name("Мешок муки").position
=> 1
```

Вот это да! Active Record обновил для нас столбец `position`! К тому же объявление `acts_as_list()` привело к установке целого пакета превосходных и удобных методов для выполнения таких задач, как выбор следующей (по порядку) записи в списке или перемещение позиции записи вверх или вниз. Но давайте все же не



我们现在就来逐一探讨模型中的所有内容。我们已经准备好了一切，接下来要处理的就是拖拽功能。

和往常一样，在准备应用任何与Ajax相关的时髦功能时，都需要在HTML的某个地方引入必要的JavaScript库。通常我会在 `app/views/layouts/standard.rhtml` 文件中创建一个标准布局，然后用以下代码填充它：

```
DragAndDropSortableList/app/views/layouts/standard.rhtml
<html>
<head>
    <%= javascript_include_tag :defaults %>
</head>
<body>
    <%= yield %>
</body>
</html>
```

接下来，假设我们已经有了一个用于创建列表并将其与特定用户关联的界面，让我们创建一个控制器和一个操作，用于执行列表中元素顺序的更改。我们将创建控制器 `app/controllers/grocery_list_controller.rb`，其中包含一个名为 `show()` 的操作。

控制器代码的开头应如下所示：

```
DragAndDropSortableList/app/controllers/grocery_list_controller.rb
class GroceryListController < ApplicationController
    layout "standard"
    def show
        @grocery_list = GroceryList.find(params[:id])
    end
    # ...
```

请注意，我们引入了 `standard.rhtml` 布局，并定义了主要操作，该操作将根据提供的参数（参见下图）简单地查找购物清单。

然后，在 `app/views/grocery_list/show.rhtml` 文件中，我们将创建相应的视图：

```
DragAndDropSortableList/app/views/grocery_list/show.rhtml
<h2>购物清单，用户：
        <%= @grocery_list.person.name %> </h2>
<h3><%= @grocery_list.name %></h3>
<ul id="grocery-list" >
        <% @grocery_list.food_items.each do |food_item| %>
    <li id="item_<%= food_item.id %>" >
        <%= food_item.quantity %> 份 <%= food_item.name %>
    </li>
        <% end %>
</ul>
```

![](img/b84f700fea07c0546b1a59952b790fb7_31_0.png)

目前还看不到什么特别之处。这是标准的、只读的Action View材料。不过值得注意的是，`li` 标签的元素标识符是自动生成的。这在切换到排序代码时会用到，因此在现阶段不要忽略这个细节。我们可以通过启动应用程序的开发服务器并在浏览器中访问（假设使用默认端口）`http://localhost:3000/grocery_list/show/listid` 来查看这个页面的样子，其中 `listid` 是在控制台模式下创建的 `GroceryList` 模型对象的id。

现在，让我们使列表可用于排序。为此，我们将在 `show.rhtml` 文件内容的末尾添加以下代码：

```
DragAndDropSortableList/app/views/grocery_list/show.rhtml

<%= sortable_element 'grocery-list',
  :url => { :action => "sort", :id => @grocery_list },
  :complete => visual_effect(:highlight, 'grocery-list')
%>
```

这个辅助方法将生成必要的JavaScript，用于将我们无序的列表转换为一个动态的、可通过拖拽排序的表单。第一个参数 `grocery-list` 引用当前HTML页面上需要转换为可排序列表的元素的标识符。参数 `:url` 定义了在排序更改后将被调用的URL所包含的控制器和操作。我们在这里定义了当前控制器的 `sort()` 操作，并添加了当前购物清单的标识符。最后，参数 `:complete` 设置了在 `sort()` 操作完成后将应用的视觉效果。

让我们将 `sort()` 操作的代码付诸实现，并看看这一切是如何工作的。我们将在 `grocery_list_controller.rb` 文件中添加如下所示的 `sort()` 操作：

```
DragAndDropSortableList/app/controllers/grocery_list_controller.rb

def sort
  @grocery_list = GroceryList.find(params[:id])
  @grocery_list.food_items.each do |food_item|
    food_item.position =
      params['grocery-list' ].index(food_item.id.to_s) + 1
    food_item.save
  end
  render :nothing => true
end
```

首先，根据提供的标识符选择购物清单。然后，遍历列表中的每条记录，并根据其在 `grocery-list` 参数中的索引来更改其位置。这个参数是由 `sortable_element()` 辅助方法自动生成的，它创建了一个包含列表记录标识符的有序数组。由于 `position` 列的值从1开始，而数组索引从0开始，因此在保存位置之前，我们将索引值加1。

最后，我们明确地告诉Rails，这个操作不应该返回任何内容。因为可排序列表的可视化显示就是列表本身（它已经显示出来了），所以我们让操作完成其工作而无需任何外部表现。

如果我们想通过操作的执行结果来更新HTML页面，我们就需要在调用 `sortable_element()` 时添加一个 `:update` 参数，并传递需要用这些结果填充的HTML元素的标识符。

如果我们在此页面添加 `sortable_element()` 辅助方法后刷新购物清单，我们将能够通过拖拽来上下移动列表中的记录，从而改变它们在页面上和数据库中的顺序。

**另见** 《Agile Web Development with Rails》一书的第15章[2]包含了关于 `acts_as_list()` 声明的更完整介绍。

### 方案6：使用单个Ajax请求更新多个元素

#### 问题

你已经看到，使用表单的Ajax辅助方法可以允许使用远程操作的结果来更新工作页面的一部分。许多Ajax操作使用 `:update` 参数来指定需要从远程操作获取数据来更新的HTML元素的标识符。

对于大多数情况，这个机制非常方便且完全足够。如果需要向列表中添加一条记录，那么只会使用从服务器获取的更改版本来更新该列表的HTML。在本地编辑表单时也会发生同样的情况。

但是，如果需要通过页面上的单个点击或操作来更新多个彼此独立的元素，这个模式就行不通了。例如，图1.3显示了一个模拟的购物车应用程序。页面顶部显示了购物车中商品的数量，每个商品都可以被添加到购物车或从购物车中移除，而无需刷新整个页面。

![](img/b84f700fea07c0546b1a59952b790fb7_33_0.png)

图1.3. 模拟的购物车

使用 `:update` 参数来解决这个问题的可能性相当渺茫且存在问题。

#### 依赖条件

- Rails 1.1 或更高版本。

#### 解决方案

在Rails 1.1中，出现了一种新的模板类型，称为Remote JavaScript，或称RJS。就像文件扩展名为 `.rxml` 的Builder模板一样，扩展名为 `.rjs` 的文件会自动被作为RJS模板处理。

RJS提供了简单、简洁的Ruby方法，用于生成冗长的JavaScript代码。你可以调用方法

```
page.hide 'element-id'
```

RJS会生成将指定元素的显示模式设置为 `none` 的JavaScript代码，然后将该JavaScript发送给浏览器。内容以 `Content-type` 为 `text/javascript` 的形式返回给浏览器。随Rails一起分发的JavaScript库Prototype会识别这个 `Content-type`，并使用返回的内容调用JavaScript函数 `eval()`。

为了看到这一切的实际效果，让我们来看一个小例子。假设我们已经有一个生成的应用程序，我们将为它生成一个新的控制器来处理：

```
chad> ruby script/generate controller AjaxFun
      exists  app/controllers/
      exists  app/views/ajax_fun
      create  test/functional/ajax_fun_controller_test.rb
      create  app/controllers/ajax_fun_controller.rb
      create  app/views/ajax_fun/index.rhtml
```

然后，在 `index.rhtml` 文件中，我们将为这个控制器创建一个简单的视图，它将成为我们Ajax的试验场。考虑到HTML元素标识符的重要性，`index.rhtml` 文件的内容应如下所示：

```
UpdateMultiplePageElementsWithAjax/app/views/ajax_fun/index.rhtml

<html>
<head>
    <%= javascript_include_tag :defaults %>
</head>
<body>
    <h2 id="header">Ajax 测试</h2>
    <div>
        本页面最初加载于 <%= Time.now %>
    </div>
    <div>
        本页面更新于 <span id="time_updated">
            <%= Time.now %></span>
    </div>
    <ul id="the_list">
        <li>初始第一个元素</li>
        <li>另一个元素</li>
        <li id="item_to_remove">此元素将被移除</li>
    </ul>
    <div id="initially_hidden" style="display: none;">
        此文本最初不可见。
    </div>
    <%= link_to_remote "Ajax 的魔力", :url => {:action => "change"} %><br/>
```



## 食谱6：动态更新页面多个元素

我们细致地通过HTML属性 `!ID` 标记了需要动态更新的元素。位于页面末尾的远程资源链接触发了一个 `XMLHttpRequest` 请求，该请求被发送到控制器的 `change()` 方法。我们的精彩表演就从这个链接开始。请注意，`link_to_remote()` 链接并未传递 `:update` 参数。让我们先来看看控制器：

```ruby
# UpdateMultiplePageElementsWithAjax/app/controllers/ajax_fun_controller.rb
class AjaxFunController < ApplicationController
    def change
        @rails_version = Rails::VERSION::STRING
    end
end
```

其中仅设置了一个名为 `@rails_version` 的实例变量的值，该变量将在视图中被使用。所有真正的工作将在为此操作创建的视图中进行，该视图位于 `change.js` 文件中：

```javascript
// UpdateMultiplePageElementsWithAjax/app/views/ajax_fun/change.js
1 page.replace_html 'time_updated', Time.now.to_s
2                page.visual_effect :shake, 'time_updated'
3
4                page.insert_html :top, 'the_list', '<li>Король вершины</li>'
5               page.visual_effect :highlight, 'the_list'
6
7                page.show 'initially_hidden'
8
9                page.delay(3) do
10                   page.alert @rails_version
11                end
12
13                page.remove 'item_to_remove'
```

可以注意到，RJS 隐式地提供了一个名为 `page` 的对象，该对象提供了所有生成 JavaScript 的方法。第一行将 ID 为 `time-updated` 的 span 标签内的 HTML 替换为当前时间。下一行通过图像的轻微抖动提醒用户时间已更新。

第四行将列表的新值插入到其未指定的元素中，随后调用名为“37signals 创造的黄色淡入效果”的效果。请注意，`insert_html()` 和 `replace_html()` 这两个方法中的每一个都可以接受字符串，如本例所示，或者接受 `render()` 方法接受的相同参数。因此，例如，可以将部分视图模板发送的结果插入到页面中。第七行调用了显示页面隐藏元素的操作。具有相反作用的是 `hide()` 方法，不要将其与第十三行用于真正从HTML页面删除元素的 `remove()` 方法混淆。最后，在第九行，我们使用了一个相当不寻常的方法 `delay()`，它在页面加载后三秒触发一个 JavaScript 弹出警告。`delay()` 方法生成一个 JavaScript 的 `timeout` 函数，该函数将执行为其提供的代码块内生成的任何 JavaScript 代码。

请注意，在 `alert()` 方法中使用了实例变量 `@rails_version`，其值是在控制器中分配的。实例变量和辅助方法在 RJS 模板中也可用，就像在任何其他视图中一样。已经提到过，RJS 模板生成 JavaScript 并将其发送到浏览器执行。具体到此 RJS 模板，生成的 JavaScript 如下所示：

```javascript
Element.update("time-updated", "Sat Jan 28 15:40:45 MST 2006");
new Effect.Shake('time-updated', {});
new Insertion.Top("the-list", "<li>Король вершины</li>");
new Effect.Highlight('the-list', {});
Element.show("initially-hidden");
setTimeout(function() {
  alert("0.14.3");
}, 3000);
["item-to-remove"].each(Element.remove);
```

好了，就这些。简单至极。随着 RJS 的出现，Ajax 不再是过于复杂的东西了。

#### 讨论

RJS 模板的内容类型——Content-type——应设置为 `text/javascript`。RJS 处理程序会为你完成此操作，但如果应用程序中存在明确指定 Content-type 的代码，可能会发现 RJS 模板不起作用。如果怀疑 RJS 模板完全没有任何作用，请检查应用程序中是否有设置 Content-type 的“之后”(after)过滤器。

你还需要了解 RJS 模板应用的另一个特点。由于它们生成要在浏览器中执行的 JavaScript，因此在错误确定方面存在困难。例如，如果你在控制器或视图中犯了语法错误，Rails 将返回其通常以 HTML 格式的堆栈记录。问题在于代码在没有明显迹象的情况下执行，如果 JavaScript 代码无法执行，那么浏览器最终什么也不会发生。因此，如果你盯着浏览器上毫无生气的屏幕，无限期地等待强化的 RJS Ajax 操作完成，需要检查日志记录以理解请求已出错。

### 食谱7：闪电般快速的JavaScript自动完成

**问题**
当用户不得不多次执行同一功能时，希望它尽可能快地工作。Google 在为 GMail 系统开发电子邮件地址自动完成功能时就意识到了这一点。你开始输入地址，期间没有任何延迟。弹出地址的速度与你的输入速度相当。

Google 是如何达到这种速度的？它又是如何在不拖垮其服务器的情况下实现的？Google 从浏览器的内部缓存内存中进行预测性地址采样和自动完成。

**解决方案**
首先，我们需要提供一些东西，以便浏览器可以加载一次，并且自动完成功能可以访问它。那么使用 JavaScript 数组如何？通常包含在 HTML 文件开头的 `prototype.js`、`controls.js` 和 `effects.js` 等 JavaScript 源文件是静态文本文件，直接为浏览器提供服务。但同样，没有什么能阻止我们向其提供动态生成的 JavaScript 文件。

假设我们试图创建一个自动完成的搜索字段，用于搜索为该出版社撰写的所有作者。为此，我们可能有一个 `BookController` 类，其中包含以下操作：

```ruby
# LightningFastJavaScriptAutoCompletes/app/controllers/book_controller.rb
def authors_for_lookup
    @authors = Author.find(:all)
    @headers['content-type'] = 'text/javascript'
end
```

我们选择所有作者，然后，同样重要的是，将内容类型设置为 `text/javascript`。对于某些浏览器，这是必要条件。我们也可以将其作为规则。此外还应注意：如果使用布局，则需要在操作结束时进行以下调用，以确保 JavaScript 不与应用程序的 HTML 布局混合：

```ruby
render :layout => false
```

现在让我们看看相应的视图：

```erb
# LightningFastJavaScriptAutoCompletes/app/views/book/authors_for_lookup.rhtml
var authors = new Array(<%= @authors.size %>);

<% @authors.each_with_index do |author, index| %>
    authors[<%= index %>] = "<%= author.name %>";
<% end %>
```

需要理解的是，即使 HTML 被放入 ERb 模板中，只要放入的是不包含 ERb 代码语法偏差的文本，ERb 仍会动态生成其中的内容。因此，在此模板中，我们生成一个小的 JavaScript 片段，该片段获取 Ruby 数组并将其也转换为 JavaScript 的源代码。

现在，当我们能够访问这个数组时，它就可以与其他 JavaScript 文件一起包含在模板中。下一个代码清单展示了将使用此文件的模板的开头。请注意，Rails 默认使用的 JavaScript 文件也包含在内，因为我们将要在动态自动完成中使用它们。

```erb
# LightningFastJavaScriptAutoCompletes/app/views/book/search_page.rhtml
<head>
<%= javascript_include_tag :defaults %>
<script src="/book/authors_for_lookup" type="text/javascript"></script>
```

这里使用了 `<script>` 标签的插入，其中放置了指向我们创建的 JavaScript 操作的相对路径。一切极其简单。现在我们可以从动态生成的脚本中访问 `authors` 变量。在此页面上，可以发出任意数量的 Ajax 请求，而无需重新加载数组，因为浏览器已经拥有了它。

现在 `authors` 变量对浏览器可用，我们可以使用它了。Rails 附带了一个易于使用的自动完成库，配备了 Ruby 辅助方法以及支持它们的广泛 JavaScript 库。辅助 Ruby 方法假设自动完成将基于远程服务器查询结果执行。尽管如此，支持这些功能的 JavaScript 库也具有“本地”工作模式。

我们需要使用名为 `Autocompleter.Local¹` 的 JavaScript 类。它的构造函数接受三个强制参数：它所附加的文本元素的 id，用于更新自动完成结果的 `<div>` 元素的 id，以及用作自动完成工具数据源的 JavaScript 字符串数组（这是我们的 `authors` 变量）。

本地自动完成调用的示例如下所示：

```erb
<%= javascript_tag("new Autocompleter.Local('author_lookup',
'author_lookup_auto_complete',
authors);") %>
```

`Autocompleter.Local` 构造函数使用的前两个参数假定存在两个尚未创建的 HTML 元素。第一个是文本输入，第二个是将用于显示结果的 `<div>`。

¹ 官方文档位于 http://wiki.script.aculo.us/scriptaculous/show/Autocompleter.Local。



## 第1章 · 与用户界面相关的技巧

其中一个是文本框，用户将在其中输入搜索任务。另一个（最初为空）是 `<div>` 标签，用于放置自动补全的结果。我们可以用以下代码定义它们：

```
<input type="text" id="author_lookup" name="author_lookup" />
<div class="auto_complete" id="author_lookup_auto_complete"></div>
```

请注意应用于空 `<div>` 标签的 `class` 属性。为了使自动补全结果呈现用户熟悉的样式，需要对该 `<div>` 标签应用样式。Rails 的自动补全辅助方法默认提供了所需的样式，但由于我们正在创建自己的 JavaScript 自动补全器，因此无法使用这些辅助方法。

但别担心我们会重新发明轮子（我是说：“我受够了 CSS”）。我暂时向模板添加了一个内置的辅助函数，在浏览器中查看了它，然后提取了 `<style>` 标签并将其插入到我们的模板中。为了让您省去额外的工作，我将其附在下方：

```
<style>
div.auto_complete {
    width: 350px;
    background: #fff;
}
div.auto_complete ul {
    border: 1px solid #888;
    margin: 0;
    padding: 0;
    width: 100%;
    list-style-type: none;
}
div.auto_complete ul li {
    margin: 0;
    padding: 3px;
}
div.auto_complete ul li.selected {
    background-color: #ffb;
}
div.auto_complete ul strong.highlight {
    color: #800;
    margin: 0;
    padding: 0;
}
</style>
```

现在只需将其添加到页面已有的 `<head>` 标签内某处，您的自动补全功能就会呈现应有的外观。将所有部分组合在一起，我们将得到一个包含表单、JavaScript 和所需 CSS 的完整页面：

```
<html>
<head>
    <%= javascript_include_tag :defaults %>
    <script src="/book/authors_for_lookup" type="text/javascript"></script>
    <style>
        div.auto_complete {
            width: 350px;
            background: #fff;
        }
        div.auto_complete ul {
            border:1px solid #888;
            margin:0;
            padding:0;
            width:100%;
            list-style-type:none;
        }
        div.auto_complete ul li {
            margin:0;
            padding:3px;
        }
        div.auto_complete ul li.selected {
            background-color: #ffb;
        }
        div.auto_complete ul strong.highlight {
            color: #800;
            margin:0;
            padding:0;
        }
    </style>
</head>
<body>
    <label for="author_lookup" >Author Search</label>
    <input type="text" id="author_lookup" name="author_lookup" />
    <div class="auto_complete" id="author_lookup_auto_complete" >
    </div>
    <%= javascript_tag("new Autocompleter.Local('author_lookup',
                           'author_lookup_auto_complete',
                           authors,
                           {fullSearch: true,
                            frequency: 0,
                            minChars: 1
                           }
                          );") %>
</body>
</html>
```

我希望自动补全功能变得真正灵敏，因此我向 `Autocompleter.Local` 初始化器添加了第四个参数。这第四个参数是一个参数哈希表，类似于 Rails 中许多辅助方法按惯例使用的那些。我希望能够同时在名字和姓氏中搜索匹配项，因此将 `fullSearch` 的值设置为 `true`。为了最小化获取结果时的延迟，我将检查更改的频率设置为零（将定时检查转变为事件驱动检查），并将 `minChars` 的值设置为 1。这意味着，只要用户开始输入，他们立即就能看到相应的结果。即时结果！与在出版社网站上搜索作者相比，此操作提供了一种真正快速、响应瞬时的自动补全方法，其效果如下所示：

![](img/b84f700fea07c0546b1a59952b790fb7_41_0.png)

### 小技巧 № 8. 简单的主题样式支持

感谢艾伦·布莱克 (Alan Black) 提供了这个技巧的思路。为应用程序添加主题支持可能会花费大量时间。如果应用程序需要为不同的主题使用不同的布局，那么这或许值得投入精力。然而，在大多数情况下，通过使用完全基于 CSS 的简化主题创建方法，即可达到所需的效果。通过向应用程序的 `User` 模型（或其等效模型）添加一个字符串字段，您可以在几分钟内实现以下应用程序布局中的主题支持：

```
<html>
<head>
    <%= stylesheet_link_tag(session[:user].style || "default" ) %>
</head>
<body>
    <div id='main'>
        <div id='header'>
            <h1>Здравствуйте, <%= session[:user].name %>!</h1>
        </div>
        <div id='content'>
            <%= yield %>
        </div>
    </div>
</body>
</html>
```

对于未设置 `style` 属性的用户，将使用默认的 CSS 样式表（即名为 `default.css` 的那个）。现在，要改变用户的视觉体验，只需执行以下操作：

```
chad> ruby script/console
>> User.find_by_name("Chad").update_attribute(:style, "hideous")
=> true
```

当名为 Chad 的用户再次刷新他的页面时，页面将呈现不同的样式，根据 `public/stylesheets/hideous.css` 文件的内容进行样式化。

### 小技巧 № 9. 在静态页面中使用 Ajax 覆盖层

在 Ajax 应用于超级动态 Web 应用程序的令人印象深刻的示例背景下，我们可能会忽略其最简单的优点之一。如果一个页面为一系列记录提供了摘要信息和详细信息（例如商品目录），我们可能希望为用户提供列表中每条记录的简要概述，并在点击时显示更详细的信息，而无需刷新页面。例如，可以为每个商品定义一个空的 `<div>` 容器来存储详细信息，然后当用户点击“更多”链接时显示这个 `<div>`。

当然，可以将所有详细信息都插入到每个显示的列表中，但这样 HTML 页面会变得过大，加载时间会增加，浏览器也会变得不稳定。因此，从远程源提取详细信息要合理得多。

即使在静态 HTML 页面上也可以创建对远程源的链接。以以下视图片段为例：

```
:url => '/catalog/details/1.html' %>
</span>
</div>
<div id='product-1-detail'></div>
</li>
</ul>
```

当用户点击“更多”链接时，会发起一个 Ajax 请求，该请求只是从 Web 服务器获取 `1.html` 文件，并将其内容放入 HTML 容器 `<div>`（其标识符为 `product-1-detail`）中。请注意，我们指示 Rails 向服务器发送 HTTP GET 请求。默认情况下，对于远程资源链接，Rails 使用 POST 请求，这不适合获取静态文件。

### 小技巧 № 10. 处理单词单复数的合理方法

在开发应用程序时，我们每个人都会偶尔遇到一个小而烦人的问题，即根据从数据库返回的信息单元数量，需要将单词设置为单数或复数形式。他的（或她的）收件箱中有多少条消息？财务团队需要处理多少次失败的交易？Rails 包中有一个名为 `Inflector` 的出色工具，它（除了执行其他任务外）根据关联的模型名称确定表名应该是什么。它的逻辑中蕴含着许多巧妙之处，这些巧妙之处可以很好地应用于 Rails 应用程序的任何地方。实际上，Action View 中已有的那个方便的打包方法就是为处理前面提到的最常见单复数使用情况而创建的。它的用法如下：

```
<%= pluralize @recipes.size, "unread recipe" %>
```

如果应用程序不使用英语，或者需要支持（无论多么可怕）新的技术人员俚语趋势，即使用术语 `boxen` 来指代服务器（server boxes），该怎么办？如果抛开品味问题不谈，这可以通过个性化设置 `Inflector` 对象中的单词单复数转换规则来实现。为此，需要在 `config/environment.rb` 文件的内容中添加类似以下内容：

SmartPluralizationOfWords/config/environment.rb

```ruby
Inflector.inflections do |inflect|
  inflect.plural /(ox)$/i, '\1en'
  inflect.singular /(ox)en/i, '\1'
end
```

现在，单词 box 的复数形式会变为 boxen，反之亦然。对于没有复数形式的单词，可以使用 Inflector 对象的 uncountable() 方法；而对于具有不规则复数形式的单词，则可以使用 irregular() 方法进行配置：

```ruby
inflect.uncountable "fish", "information", "money"
inflect.irregular "person", "people"
```

### 小技巧 #11：调试 Ajax

所有通过 Ajax 实现的功能看起来都相当令人印象深刻。但由于 Ajax 介入时间不长，使用该技术进行软件开发的方法尚未完全成熟。这种不成熟最明显的体现，就是问题总是毫无征兆地出现。

错误的 Ajax 请求可能会让你对着死寂的屏幕发呆，浪费宝贵的几分钟甚至几小时生命去查明列表为何不更新，或者某个效果为何不生效。

为了简化 Ajax 的调试过程，我们提供三个简单的建议。

首先，如果工作在 Rails 1.1 环境下进行并使用了 RJS 模板，可以在 config/environments/development.rb 文件中添加以下一行：

```ruby
config.action_view.debug_rjs = true
```

对于由 Rails 1.1 或更高版本生成的应用程序，此行为是默认启用的，这与 config/environments/development.rb 文件中的现有设置一致。特殊情况下，你也可以在其他环境文件中启用调试，但除非万不得已，最好避免这样做。

该设置会在 RJS 管理下的 JavaScript 异常发生时，生成有用的 JavaScript 警告信息。如果添加了这一行，但在 RJS 模板中调用异常时没有出现警告，则无需担心。这些警告仅在调用 JavaScript 异常时才会显示，例如，当代码引用了一个不存在的 ID 元素时。

DebuggingAjax/app/views/ajax/index.rhtml

```erb
<% if ActionView::Base.debug_rjs %>
    <script type="text/javascript" >
        Ajax.Responders.register({
            onComplete: function(request, transport) {
                new Insertion.Bottom('debug',
                    '<div style="border: 1px solid" >' +
                    transport.responseText.escapeHTML() +
                    '</div>')
            }
        });
    </script>
<% end %>
```

现在，只需在现有模板中添加一个空的 id="debug" 的 <div> 容器，如果应用程序配置为使用 RJS 调试模式，每个 Ajax 请求都将显示在添加到该 <div> 的行中。查看每个请求的内容行可能会节省大量时间。

最后，如果你使用 Firefox，就不能错过由 Joe Hewitt 开发的 FireBug¹ 工具。FireBug 允许记录 JavaScript 错误、检查页面元素以及查看 XMLHttpRequest 的输出（类似于我们 <debug> 技巧）。

### 小技巧 #12：创建自定义表单构建器

#### 致谢

感谢 Mike Clark 和 Bruce Williams 为这个小技巧分享的创意。

#### 问题描述

你在应用程序中一直使用一种特定的、成熟的表单样式。你需要创建一个辅助方法，以便用于创建高度自定义的表单。

#### 所需条件

- Rails 1.1 或更高版本。

#### 解决方案

Rails 1.1 引入的 form_for() 辅助方法家族，催生了表单构建器（form builder）的概念。Rails 1.1 的传统形式可能如下所示：

___________________________

¹ 可从 http://www.joehewitt.com/software/firebug/ 获取。

```erb
<% form_for :contact do |f| %>
  <%= f.text_field :name %>
  <%= f.text_field :email %>
  <%= f.text_field :phone %>
<% end %>
```

这段代码为 contact 变量生成了一个表单。语法看起来好多了，但生成的仍然是那个自 Rails 首次引入 start_form_tag() 方法以来就广为人知的、令人厌烦的旧 HTML 表单。更引人注目的是使用 form_for() 的 :builder 参数带来的优势。构建器本身是一个传递给 form_for() 块的实例对象。由于该对象调用了代理方法，它正是那个为表单及其标签生成 HTML 的构建器。

假设你需要始终生成一个表格形式的表单，其中每个字段占据表格的一行（<tr>），该行包含用于字段标签和字段本身的列。那么，对 form_for() 的调用应该如下所示：

```erb
<% form_for :contact, :builder => TabularFormBuilder do |f| %>
  <%= f.text_field :name %>
  <%= f.text_field :email %>
  <%= f.text_field :phone %>
<% end %>
```

接着，你需要在辅助方法文件中定义 TabularFormBuilder 类。我将它定义在 application_helper.rb 文件中，因为我希望所有视图都能使用它。该定义如下所示：

**CustomFormBuilder/app/helpers/application_helper.rb**

```ruby
class TabularFormBuilder < ActionView::Helpers::FormBuilder
  (field_helpers - %w(check_box radio_button hidden_field)).each do |selector|
      src = <<-END_SRC
        def #{selector}(field, options = {})
          @template.content_tag("tr",
            @template.content_tag("td", field.to_s.humanize + ":") +
            @template.content_tag("td", super))
        end
      END_SRC

      class_eval src, __FILE__, __LINE__
    end
  end
```

如果你没有深入研究过 Ruby 元编程，那么这个类的定义起初可能看起来有点令人震惊。没关系，不必深究细节，最好相信这段代码可以正常工作，并将其用作创建自己的构建器的模板。你需要理解的是，它遍历了 FormBuilder 中定义的所有辅助方法，并用自己的方法定义替换了自动生成的方法。如果你侧目看这段代码，可以注意到在循环中，它定义了每个辅助方法（例如 text_field() 和 text_area()）名称的方法，在这些方法中设置了表格行、包含标签的表格列，以及用于放置 FormBuilder 原始辅助方法结果的空表格列。

现在，我们更新后的 form_for() 辅助方法会生成以下代码（部分内容已换行以适应页面宽度）：

```html
<form action="/contacts/new" method="post" >
    <tr>
        <td>Name:</td>
        <td>
            <input id="contact_name" name="contact[name]" size="30" type="text" />
        </td>
    </tr>
    <tr>
        <td>Email:</td>
        <td>
            <input id="contact_email" name="contact[email]" size="30" type="text" />
        </td>
    </tr>
    <tr>
        <td>Phone:</td>
        <td>
            <input id="contact_phone" name="contact[phone]" size="30" type="text" />
        </td>
    </tr>
</form>
```

这已经相当不错了！唯一的问题是，我们的 form_for() 生成了表格行，但没有包含表格本身。当然，可以在使用此辅助方法的地方直接添加 <table> 标签，但这会导致大量重复。更好的方法是，我们为 form_for() 创建自己的包装器，它不仅负责插入 <table> 标签，还让我们在每次创建表单时不必输入 :builder 参数。我们将此方法的定义放在 application_helper.rb 文件中：

**CustomFormBuilder/app/helpers/application_helper.rb**

```ruby
def tabular_form_for(name, object = nil, options = nil, &proc)
    concat("<table>", proc.binding)
```



## 配方 12. 创建自定义表单构建器

```ruby
def tabular_form_for(name, object, options = nil, &proc)
    concat("<table>", proc.binding)
    form_for(name,
             object,
             (options||{}).merge(:builder => TabularFormBuilder),
             &proc)
    concat("</table>", proc.binding)
end
```

该方法的实现非常简单。其中包含了与之前相同的、标准的 `form_for()` 调用，并通过 `concat()` 调用将 `<table>` 的开始和结束标签附加到结果中。

现在，在视图代码中就可以创建如下所示的表单了：

**CustomFormBuilder/app/views/contacts/new.rhtml**

```erb
<html>
<head>
    <%= stylesheet_link_tag "application" %>
</head>
<body>
<% tabular_form_for :contact do |f| %>
    <%= f.text_field :name %>
    <%= f.text_field :email %>
    <%= f.text_field :phone %>
<% end %>
</body>
</html>
```

在让这一切运转起来之后，我们可以思考一下，表单中是否还有其他经常出现的元素。比如，让表单的行颜色交替变化如何？以下是实现这一想法的表单构建器的代码：

**CustomFormBuilder/app/helpers/application_helper.rb**

```ruby
class TabularAlternatingColorFormBuilder <
ActionView::Helpers::FormBuilder
(field_helpers - %w(check_box radio_button hidden_field)).each do
|selector|
    src = <<-END_SRC
        def #{selector}(field, options = {})
            @template.content_tag("tr",
                @template.content_tag("td", field.to_s.humanize + ":" ) +
                @template.content_tag("td", super),
                :class => (@alt = (@alt ? false : true)) ? "alt-row" : ""
        )
    end
    END_SRC
    class_eval src, __FILE__, __LINE__
end
end
```

```ruby
def tabular_form_with_alternating_colors_for(name,
                                           object = nil,
                                           options = nil,
                                           &proc)
    concat("<table>", proc.binding)
    form_for(name,
             object,
             (options||{}).merge(:builder =>
             TabularAlternatingColorFormBuilder),
             &proc)
    concat("</table>", proc.binding)
end
```

在这个构建器中，使用实例变量 `@alt` 来在表格的每一行中切换 CSS 类名。只需将以下 CSS 代码片段添加到应用程序的样式表中，就能获得一种易于阅读的交替行颜色效果：

```css
.alt-row {
    background: #fab444;
}
```

## 配方 13. 创建美观的图表

#### 问题

希望拥有根据应用程序数据动态生成美观图表的能力。

#### 所需组件

- ImageMagick。可以从 http://www.imagemagick.org 获取此库。
- ImageMagick 的 Ruby 绑定 —— RMagick。通过 gem 包 rmagick 安装。ImageMagick 和 RMagick 的配置有时可能会带来一些小麻烦。在安装 RMagick 之前，建议查阅位于 http://rmagick.rubyforge.org/install-faq.html 的常见问题解答集。一切顺利之后，剩下的就只有享受了。
- Jeffrey Grosenbach 编写的图表构建库 Beautiful Gruff，可通过 gem 包 gruff 安装。

#### 解决方案

在本配方中，我们将看到如何使用 Gruff 创建美观的图表，以及如何将它们包含在应用程序的视图中。让我们立即开始行动。

所有的图表逻辑将被放置在一个名为 GraphController 的控制器中。虽然将图表构建逻辑放在单独的控制器中并非必须，但在这里我们这样做，是为了将所有与 Gruff 库相关的代码集中在一起。

Gruff 支持多种不同类型的图表：折线图、柱状图、面积图、饼图和堆叠柱状图。我们将从一个简单的饼图开始。通常，图表是基于模型对象计算出的数据或与您领域相关的其他统计数据构建的。为了不使示例复杂化，并使其对所有 Rails 程序员都易于理解，我们将使用应用程序本身的统计数据作为图表的数据模型。

让我们在新的 GraphController 类中添加以下 `stats()` 动作：

**MakePrettyGraphs/app/controllers/graph_controller.rb**

```ruby
require 'gruff'

STATS_DIRECTORIES = [
    %w(Helpers app/helpers),
    %w(Controllers app/controllers),
    %w(APIs app/apis),
    %w(Components components),
    %w(Functional\ tests test/functional),
    %w(Models app/models),
    %w(Unit\ tests test/unit),
    %w(Libraries lib/),
    %w(Integration\ tests test/integration)
].collect { |name, dir|
        [ name, "#{RAILS_ROOT}/#{dir}" ]
}.select { |name, dir|
    File.directory?(dir)
}

def stats
    code_stats = CodeStatistics.new(*STATS_DIRECTORIES)
    statistics = code_stats.instance_variable_get(:@statistics)
    g = Gruff::Pie.new(500)
    g.font = "/Library/Fonts/Arial"
    g.title = "Code Stats"
    g.theme_37signals
    g.legend_font_size = 10
    0xFDD84E.step(0xFF0000, 1500) do |num|
        g.colors << "#%x" % num
    end
    statistics.each do |key, values|
        g.data(key, [values["codelines"]])
    end
    send_data(g.to_blob,
        :disposition => 'inline',
        :type => 'image/png',
        :filename => "code_stats.png")
end
```

> ¹ 更多信息可以在配方 27，“对模型数据进行计算”中找到。

运行此操作将生成如图 1.4 所示的彩色图表。

让我们逐步分析这段代码。首先引入了 Gruff 库，然后定义了常量 `STATS_DIRECTORIES` 的值，该常量借鉴自 Rails 提供的 `stats()` Rake 任务。其功能是为 `CodeStatistics` 类提供要处理的目录列表。

现在来看 `stats()` 动作。前两行建立了我们的数据模型，该模型将传递给图表绘制机制。由于无法直接获取原始统计数据，我们不得不采用一个不太优雅的技巧，即使用 `instance_variable_get()` 方法。在您的应用程序中，这部分应替换为对为该应用程序定义的模型进行查询的代码。

接下来的几行用于设置图表。传递给构造函数的数字 500 定义了图像的宽度。设置了标题字体，然后选择了（可选）Gruff 中已有的一种主题。也可以选择其他主题：`theme_keynote`、`theme_rails_keynote` 和 `theme_odeo`。接着，由于我们的图例中包含相当长的单词，因此设置了图例的字体大小。为了完成配置设置，我们循环遍历十六进制值，以设置图表的颜色范围。对于少量数据集，这并非必需，因为默认主题提供了足够的颜色集来为每行数据着色。

最后，我们用数据填充图表。为此，我们顺序遍历包含代码统计数据的哈希，并为哈希中的每个元素向图表添加一行数据。图表的 `data()` 方法的第二个参数是实际值的数组。在这种情况下，每行只跟踪一个值，但仍然需要传递一个数组，因此我们使用了一个包含该目录中代码行数的单元素数组。

最后，为了不在文件系统中创建文件，Rails 内置的 `send_data()` 方法用于将图像数据流式传输到浏览器。

如果想把这张图表转换成柱状图呢？再简单不过了！只需要将 `Gruff::Pie` 所在的行改为 `Gruff::Bar` 即可。就这么简单！这对于 Gruff 中其他可用的图表类型也同样适用，尽管有些类型不适合我们的二维数据集，比如 Line 和 Area。

一旦掌握了基础知识（并且正确安装了 ImageMagick！），Gruff 将成为一个非常简单且方便的图表构建库。对不同图表类型使用几乎相同的接口，极大地简化了对该工具的研究和实验。



## 第2章

## 与数据库相关的技巧

### 技巧14. 不使用数据库运行Rails

#### 问题

在使用像Rails这样“具体的”软件产品时，大家普遍认为开发工作必然会使用数据库。通常情况也确实如此。但如果开发一个将数据存储在文件系统中的应用程序呢？或者创建一个仅作为服务器上外部API前端界面的应用程序呢？在这些情况下，Rails对用户需求的考虑就显得不足，尤其是在应用测试方面。

#### 解决方案

Rails默认假设在测试时需要连接数据库，并在每次运行测试时初始化它。因此，如果数据库不存在，测试就会变得相当困难。当然，可以简单地创建一个不存储任何内容的数据库，但这样一来就会引入额外且完全不必要的基础设施。只需对Rails脚本化应用进行少量修改，即可在不使用数据库的情况下使其恢复到可测试状态。

为了方便那些打算实践此技巧的人，我们将从创建一个新应用开始。这样，你也能轻松地对自己的应用进行相同操作。现在，让我们开始创建应用。应用可以随意命名，但我给它取名为DatabaselessApplication。

接下来，我们将在lib目录下创建一个简单的类，并编写一些测试。为了简化，我们创建一个名为Adder的类，用于计算数字之和：

```ruby
DatabaselessApplication/lib/adder.rb

class Adder
  def initialize(first, second)
    @first = first
    @second = second
  end

  def sum
    @first + @second
  end
end
```

现在，我们为它创建一个简单的测试，并将其放入test/unit/adder_test.rb文件中：

```ruby
DatabaselessApplication/test/unit/adder_test.rb

require File.join(File.dirname(__FILE__), "..", "test_helper")
require 'adder'

class AdderTest < Test::Unit::TestCase
  def test_simple_addition
    assert_equal(4, Adder.new(3,1).sum)
  end
end
```

现在运行这个测试：

```
chad> rake test_units
(in /Users/chad/src/FR_RR/Book/code/DatabaselessApplication)
rake aborted!
#42000Unknown database 'databaselessapplication_development'
```

这给人的印象是，Rails内置的Rake任务`test_units()`执行了某种数据库初始化操作。

`rake -P`命令证实了这个猜测¹：

```
chad> rake -P |tail
prepare_test_database
rake stats
rake test_functional
prepare_test_database
rake test_plugins
environment
rake test_units
prepare_test_database
rake unfreeze_rails
rake update_javascripts
```

现在清楚了，`test_units()`依赖于`prepare_test_database()`任务。那么，如果直接运行测试，不使用Rake任务呢？

> ¹ 请注意，在本书编写过程中，Rake进行了重大更新。现在Rake支持在命名空间中放置任务。这里显示的任务名称在语法上可能有所不同。例如，任务`prepare_test_database`后来被重命名为`db:test:prepare`。

```
chad> ruby test/unit/adder_test.rb
Loaded suite test/unit/adder_test
Started
EE
Finished in 0.052262 seconds.

1) Error:
test_simple_addition(AdderTest):
Mysql::Error: #42000Unknown database 'databaselessapplication_test'
(省略)
```

经过一些探索，可以发现在执行`test_helper.rb`所需的所有链路中的某处，出现了依赖于数据库的继承方法`setup()`和`teardown()`。当然，可以在这个测试中自己添加`require "test/unit"`，但这样就必须为每个创建的测试重复相同的操作。而且，这可能无法正确初始化Rails工作环境。因此，最好直接修改`test_helper.rb`文件的内容。显然，在`test_helper.rb`中包含`test_help.rb`文件会引发一系列问题。因此，我们不调用`require()`来引入`test_help.rb`，而是只选择我们需要从它那里获得的所有内容。由于我们删除了所有与测试夹具（fixture）相关的定义，因此也会删除与生成它们相关的所有代码。

我们的新`test_helper.rb`文件内容如下：

```ruby
DatabaselessApplication/test/test_helper.rb

ENV["RAILS_ENV"] = "test"
require File.expand_path(File.dirname(__FILE__) + "/../config/environment")
require 'application'
require 'test/unit'
require 'action_controller/test_process'
require 'action_web_service/test_invoke'
require 'breakpoint'
```

如果不打算使用ActionWebService，可以安全地删除包含`action_web_service/test_invoke`的那一行。

现在，重新运行刚才的测试，它通过了！

```
chad> ruby test/unit/adder_test.rb
Loaded suite test/unit/adder_test
Started
.
Finished in 0.002703 seconds.
1 tests, 1 assertions, 0 failures, 0 errors
```

既然我们有了一个可工作的单元测试，让我们尝试创建一个功能测试。首先，需要生成一个控制器（及其相关测试）：

```
chad> ruby script/generate controller MyController
exists app/controllers/
exists app/helpers/
create app/views/my_controller
create test/functional/
create app/controllers/my_controller_controller.rb
create test/functional/my_controller_controller_test.rb
create app/helpers/my_controller_helper.rb
```

让我们试试直接运行这个未修改的测试，看看它是否能工作：

```
chad> ruby test/functional/my_controller_controller_test.rb
Loaded suite test/functional/my_controller_controller_test
Started
.
Finished in 0.002624 seconds.
1 tests, 1 assertions, 0 failures, 0 errors
```

原来，事情比想象中简单得多。现在，只剩下让这些测试与Rake一起工作了。逐个独立运行测试文件，这偏离了Rails中的测试原则。Rails内置的测试系统运行良好，因此在执行我们自己的任务时，最好避免损失该系统提供的功能。但同时，我们又不想将其中的代码复制到我们自己的Rake任务中，因为那样会失去错误修复和内置任务更新带来的好处。最好也能摆脱内置任务中必须调用的`prepare_test_database()`函数。

幸运的是，Rails加载用户定义的Rake任务的方式并不局限于定义新任务。可以修改Rake文件，在其执行前改变内置Rake任务的行为。其中三个任务特别值得关注：`test_units()`、`test_functional()`和`recent()`（一个非常方便的任务，只运行最近修改过的测试）。如果我们创建文件`lib/tasks/clear_database_prerequisites.rake`，就能达到目的：

```ruby
DatabaselessApplication/lib/tasks/clear_database_prerequisites.rake
[:test_units, :test_functional, :recent].each do |name|
  Rake::Task[name].prerequisites.clear
end
```

在Rake 0.7.0的API中存在一个小的不兼容性。如果你使用的是0.7.0之前的Rake版本，则需要将代码替换为：

```ruby
DatabaselessApplication/lib/tasks/clear_database_prerequisites.rake
[:test_units, :test_functional, :recent].each do |name|
  Rake::Task.lookup(name).prerequisites.clear
end
```

这一行代码使用了Rake API来查看并清除对我们无用的前置依赖。安装此文件后，就可以在不使用数据库的情况下成功运行这三个内置测试任务中的任何一个。

#### 讨论

即使不需要在没有数据库的情况下运行应用程序，通过控制Rails环境在应用初始化时加载的内容，也可以节省内存空间并提高性能。在刚刚生成的Rails 1.0应用中，有一个`config/environment.rb`文件，其中包含以下部分，建议跳过加载不必要的环境组件：

```ruby
# Skip frameworks you're not going to use
# config.frameworks -= [ :active_record, :action_web_service, :action_mailer ]
```

如果去掉这行开头的注释符号，就可以定义任何不打算使用的环境组件。对于本技巧，将`:active_record`添加到此列表中是合理的。

### 技巧15. 连接到多个数据库

#### 致谢

感谢戴夫·托马斯（Dave Thomas）让我意识到这个如此重要的问题，并启发我找到解决方案。

#### 问题

对于*大多数*情况，Rails中简单约定——每个应用程序*仅连接到一个*数据库——完全适用。正因为如此，连接过程简单快捷。所有最常见的问题都不应引起困难。问题在于，有时解决方案的简便性掩盖了其背后的实现机制。Rails充满了各种魔法，而连接到数据库是它提供的一个特别神奇的领域。

默认情况下，Rails应用在初始化过程中会确定其运行模式（开发、测试或生产），并从`config/database.yml`文件中查找与当前运行模式对应的数据库配置。以下是该文件的一个简单示例：

```yaml
ConnectingToMultipleDatabases/config/typical-database.yml

development:
    adapter: mysql
    database: ConnectingToMultipleDatabases_development
    username: root
    password: 
    socket: /tmp/mysql.sock
```



test:
  adapter: mysql
  database: ConnectingToMultipleDatabases_test
  username: root
  password:
  socket: /tmp/mysql.sock
production:
  adapter: mysql
  database: ConnectingToMultipleDatabases_production
  username: root
  password:
  socket: /tmp/mysql.sock

如果你曾在Rails中使用过任何数据库，那么你很可能见过（甚至可能配置过）类似的文件。命名约定明确地定义了文件中包含的所有内容，因此你可以不假思索地编辑这个文件并得到预期的结果。

但是，如果需要偏离常规并连接到多个数据库怎么办？例如，如果需要连接到正在运行的应用程序中的表，以便将你那个最新、最出色且基于Web 2.0技术构建的新程序与公司多年来一直依赖的某个工具进行集成，那么在这种情况下应该如何配置和建立连接？

#### 解决方案

要理解如何从Rails应用程序连接到多个数据库，最好首先掌握默认连接是如何创建的。应用程序是如何从YAML格式的配置文件过渡到数据库连接的？Active Record模型如何“知道”需要连接到哪个数据库？

在Rails应用程序加载过程中，其`config/environment.rb`文件也会被加载。在这个文件中，会调用Rails的初始化器——Initializer，它执行大量工作来检查配置的正确性并协调Rails的所有组件。它的任务之一就是初始化数据库连接。

随后，根据Rails的默认配置，Initializer会调用`ActiveRecord::Base.establish_connection( )`方法。如果调用此方法时不带参数，它会检查`RAILS_ENV`常量的值，该值会在已加载的`config/database.yml`文件中查找。默认情况下，`RAILS_ENV`的值为`development`。因此，如果不做任何更改就启动Rails应用程序，它会在`config/database.yml`文件中查找名为`development`的数据库配置部分，并配置为连接到其中指定的数据库。

请注意，此时并没有发生实际的连接。Active Record只会在需要时（通常是在首次引用`connection()`类方法时）才建立连接。因此，如果继续深入研究并查找已打开的数据库连接，不必惊讶于它们并未在应用程序启动后立即出现。

数据库连接的配置只解决了我们难题的一部分。但连接仍然必须在使用它的模型类中体现出来。接下来情况开始变得有趣了。当默认连接由Initializer提供时，它是直接从`ActiveRecord::Base`类建立的，该类是所有Active Record模型的基础类。由于`establish_connection( )`是从`ActiveRecord::Base`调用的，该连接就与这个类关联起来，并对其所有子模型类（在你的应用程序中定义）都可用。因此，如果不做任何修改，你所有的模型都可以访问默认建立的连接。但这仅限于从`ActiveRecord::Base`建立的连接。如果从某个模型类中（调用`establish_connection()`方法）建立连接，那么这个连接将可从该类及其所有子类中访问，但不能从其父类或超类（包括`ActiveRecord::Base`）中访问。

当模型请求连接时，一切都始于发出请求的那个类，并沿着继承层级向上查找，直到找到可用的连接。这正是处理多个数据库时的关键所在。

现在，既然我们了解了Active Record连接的工作原理，就将这些知识付诸实践吧。为此，我们将创建两个示例数据库，用于后续的演示。然后，我们将着手处理`config/database.yml`文件。现在，我们有两个数据库。其中一个，标记为`development`，将作为默认数据库。另一个——标记为`products`——将在我们的新应用程序中模拟一个假设场景，即存在一个包含商品信息的外部数据库。

```yaml
ConnectingToMultipleDatabases/config/database.yml

development:
  adapter: mysql
  database: myrailsdatabase_development
  username: root
  password:
  socket: /tmp/mysql.sock

products:
  adapter: mysql
  database: products
  username: root
  password:
  socket: /tmp/mysql.sock
```

在这些数据库中，我们将创建几个表，以便将它们连接到Active Record模型。对于Rails默认使用的数据库，我们将创建一个迁移来定义用于存储用户数据（users）和购物车数据（shopping carts）的表。

## ConnectingToMultipleDatabases/db/migrate/001_add_tables_for_users_and_carts.rb

```ruby
class AddTablesForUsersAndCarts < ActiveRecord::Migration
  def self.up
    create_table :users do |t|
      t.column :name, :string
      t.column :email, :string
    end
    create_table :carts do |t|
      t.column :user_id, :integer
    end
    create_table :carts_products, :id => false do |t|
      t.column :cart_id, :integer
      t.column :product_id, :integer
    end
  end

  def self.down
    drop_table :users
    drop_table :carts
    drop_table :carts_products
  end
end
```

在我们的假设场景中，第二个数据库已经存在，你不需要（或无法）通过Active Record迁移来管理它。此外，Active Record迁移机制并不适用于管理多个数据库。我们就保持这个状态吧。鉴于当前的数据库管理水平，你最好还是不要将它们混在一起。在我们的示例中，假设`products`数据库已经包含一个名为`products`的表，其中有一个用于存储商品名称的`varchar`类型字段和一个用于存储价格的`float`类型字段。为了满足这些假设，在MySQL数据库中创建该表可以使用以下简单的DDL语句：

## ConnectingToMultipleDatabases/db/products.sql

```sql
DROP TABLE IF EXISTS `products`;
CREATE TABLE `products` (
  `id` int(11) NOT NULL auto_increment,
  `name` varchar(255) default NULL,
  `price` float default NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=latin1;
```

现在，在准备好我们的数据库之后，我们将为用户、购物车和商品生成模型——`User`、`Cart`和`Product`。用户模型——`User`可以拥有一个与之关联的购物车——`Cart`，而该购物车又可以拥有多个与之关联的商品——`Product`。`User`类遵循Active Record的标准规范：

## ConnectingToMultipleDatabases/app/models/user.rb

```ruby
class User < ActiveRecord::Base
    has_one :cart
end
```

然而，`Cart`类的情况就复杂一些了。它与`User`类以常规方式关联。而对于`:products`这个关联名称，我们本希望使用`has_and_belongs_to_many( )`，但这不可能实现，因为我们的`products`表不在同一个数据库中。`has_and_belongs_to_many( )`方法的作用是连接表，而这无法通过跨数据库连接来实现。以下是`Cart`模型与`Product`类没有任何关联的样子：

## ConnectingToMultipleDatabases/app/models/cart.rb

```ruby
class Cart < ActiveRecord::Base
end
```

在将`Cart`模型与`Product`模型关联起来之前，让我们先看看`Product`模型：

## ConnectingToMultipleDatabases/app/models/product.rb

```ruby
class Product < ActiveRecord::Base
    establish_connection :products
end
```

我们之前了解到，Active Record以分层方式建立连接。当Active Record模型试图建立数据库连接时，它们会查找直接与自身关联的连接，或者与其最近的超类关联的连接。对于`Product`类，我们在其内部声明了连接，因此涉及`Product`模型的所有数据库操作都将使用为`products`数据库配置的连接。

现在，如果我们启动Rails控制台，就能根据访问的模型不同，验证到它们连接的是不同的数据库：

```ruby
chad> ruby script/console
>> Cart.connection.instance_eval {@config[:database]}
=> "myrailsdatabase_development"
>> Product.connection.instance_eval {@config[:database]}
=> "products"
```

很好！现在，如果我们调用，比如说`Product.find( )`，搜索将在`products`数据库中进行。但是，究竟如何将`Cart`模型与`Product`模型关联起来呢？这可以通过多种不同的方式实现，但我倾向于采用最“懒惰”的解决方案。

为了在应用程序默认使用的数据库中建立这种关联，我们将创建一个映射表（类似于已存在的`cart`表）：

## ConnectingToMultipleDatabases/db/migrate/002_add_product_reference_table.rb

```ruby
class AddProductReferenceTable < ActiveRecord::Migration
    def self.up
        create_table :product_references do |t|
            t.column :product_id, :integer
        end
    end

    def self.down
        drop_table :product_references
    end
end
```

此表的唯一用途是为商品提供本地引用。商品引用表的 `product_id` 字段将存储商品标识符。接下来，我们将为这个新表创建模型：

## ConnectingToMultipleDatabases/app/models/product_reference.rb

```ruby
class ProductReference < ActiveRecord::Base

    belongs_to :product
    has_and_belongs_to_many :carts,
                            :join_table => "carts_products",
                            :foreign_key => "product_id"

    def name
        product.name
    end

    def price
        product.price
    end
end
```

我们为新类 `ProductReference` 和 `Cart` 类之间创建了 `has_and_belongs_to_many()` 关系，从而建立了每个 `ProductReference` 与 `Product` 的关联。由于我们的 `Product` 类过于简单，我们特意赋予该类调用 `name()` 和 `price()` 的权限，因此在读取意义上，商品引用（`ProductReference`）将等同于商品本身（`Product`）。现在，我们只需将购物车（`Cart`）与其商品（`products`）关联起来：

## ConnectingToMultipleDatabases/app/models/cart.rb

```ruby
class Cart < ActiveRecord::Base

    has_and_belongs_to_many :products,
                            :class_name => "ProductReference",
                            :join_table => "carts_products",
                            :association_foreign_key => "product_id"
end
```

现在，我们可以编写类似 `User.find(1).cart.products.first.name` 这样的表达式来获取所需数据。当然，这个解决方案需要在 `product_references` 表中创建与重复数据库中所有商品相对应的记录。这可以通过批处理模式或在程序运行过程中自动完成。

如果需要连接到同一外部数据库中的多个表该怎么办？基于已有的工作，可以认为这只需在相应的模型中为每个新表添加 `establish_connection()` 调用即可。这可能会出乎您意料地为每个引用外部数据库的模型建立独立的连接。考虑到表的数量众多，以及在生产模式下将负载分配到多个 Rails 进程的部署情况，最终一切可能运行得相当快。

如果我们回想起基于类层次结构选择数据库连接的知识，那么解决这个问题的方法可以定义一个包含同一服务器上所有表的父类，然后让这些外部模型从该父类继承。

例如，如果我们想在 `products` 数据库中引用一个名为 `tax_conversions` 的表，可以创建一个名为 `External` 的模型：

```ruby
class External < ActiveRecord::Base
  self.abstract_class = true
  establish_connection :products
end
```

然后我们的 `Product` 和 `TaxConversion` 模型可以继承其属性：

```ruby
class Product < External
end
```

```ruby
class TaxConversion < External
end
```

请注意，我们将 `establish_connection()` 调用从 `Product` 移到了 `External`。所有 `External` 的子类都将使用同一个连接。为了告知 Active Record `External` 类本身没有基础数据库表，我们还将 `abstract_class` 设置为 `true`。

> 在编写本书时，用于连接 Oracle 数据库的适配器在调用 `establish_connection()` 时行为相当任意。此处提供的代码可能导致为每个 `External` 子类打开一个新的连接。为了绕过这个限制，可以将 `establish_connection()` 调用放在一个条件表达式中，该表达式使用 `connected?()` 方法检查模型的连接状态，以确定连接是否已打开。

当然，在相应的数据库表存在之前，您无法为 `External` 赋予任何值。如果外部数据库中确实存在一个名为 `externals` 的表，那么我们需要为我们的类选择另一个名称，以免引起麻烦。

#### 讨论

尽管有配置多个数据库连接的可能性，但最好遵循 Rails 现有的惯例。试着找机会将所有数据迁移到一个地方。并且，如果有选择的话，总是将新表放在同一个数据库中。不要把事情搞得太复杂。

如果您*不得不*继续使用外部数据库，可以考虑使用批处理来迁移数据的问题。尽管批处理在管理方面存在一些自身的困难，但如果外部数据不经常更新，批处理数据迁移可以使 Rails 代码更整洁，数据库操作性能显著提高。存储在一个数据库中的信息通常可以通过单个 SQL 查询检索，而存储在外部源的数据则始终需要为每次检索发出单独的查询。

### 食谱 16：集成遗留数据库

#### 致谢

我感谢读者弗雷德里克·罗斯 (Frederick Ros) 为本食谱提供的想法。

#### 问题

需要连接一个不遵循 Rails 约定的数据库。这可能涉及一个古老的、遗留的系统，您正在逐步替换它。或者需要与外部的非 Rails 应用程序集成，该应用程序有其自己的命名约定。

Rails 的准则之一是：“约定优于配置”。这是一个绝妙的想法。但在约定方面可能会出现问题，而且不止一个。在这个食谱中，您将学习如何抵制约定，以及如何使用 Wordpress¹ 的数据模式将模型绑定到另一个约定。

#### 解决方案

让我们从查看一个最典型的 Wordpress 表的定义开始。以下是 Wordpress `comments` 表的定义：

¹ Wordpress — 一个流行的开源网络博客管理引擎，使用 PHP 编写，可通过 http://www.wordpress.org 访问。

66 第 2 章 · 数据库相关食谱

```sql
CREATE TABLE `wp_comments` (
  `comment_id` bigint(20) unsigned NOT NULL auto_increment,
  `comment_post_id` int(11) NOT NULL default '0',
  `comment_author` tinytext NOT NULL,
  `comment_author_email` varchar(100) NOT NULL default '',
  `comment_author_url` varchar(200) NOT NULL default '',
  `comment_author_IP` varchar(100) NOT NULL default '',
  `comment_date` datetime NOT NULL default '0000-00-00 00:00:00',
  `comment_date_gmt` datetime NOT NULL default '0000-00-00 00:00:00',
  `comment_content` text NOT NULL,
  `comment_karma` int(11) NOT NULL default '0',
  `comment_approved` enum('0','1','spam') NOT NULL default '1',
  `comment_agent` varchar(255) NOT NULL default '',
  `comment_type` varchar(20) NOT NULL default '',
  `comment_parent` int(11) NOT NULL default '0',
  `user_id` int(11) NOT NULL default '0',
  PRIMARY KEY (`comment_id`),
  KEY `comment_approved` (`comment_approved`),
  KEY `comment_post_id` (`comment_post_id`)
)
```

首先，为了将 Active Record 绑定到此表，需要为它生成一个模型。按照 Rails 约定，该表的模型名应为 `WpComment`。由于这个名字不够流畅，我们将生成一个名为 `Comment` 的模型，并解决其不兼容性问题。

在 Active Record 中有一个配置参数，允许设置模型中使用的表名前缀。要设置它，只需调用 `ActiveRecord::Base.table_name_prefix=` 即可。由于我们希望此设置适用于整个应用程序，因此将其放在 `config/environment.rb` 文件的末尾：

## LegacyDatabases/config/environment.rb

```ruby
ActiveRecord::Base.table_name_prefix = "wp_"
```

该参数还有一个 `_suffix` 形式，用于设置表名后缀。

现在，我们可以启动控制台并从模型中查询 `wp_comments` 表。请注意，如果遇到非常不寻常的表名，始终可以在模型定义中调用 `set_table_name()` 方法并传递表名来解决。

```ruby
>> spam = Comment.find(:all).last
=> #<Comment:0x2524830 @attributes={"comment_date_gmt"=>"2006-01-20
 18:50:05",
  "comment_approved"=>"0", "comment_parent"=>"0", "comment_content"=>
  "<a href=\"http://some-poker-spam.blogeasy.com\" ...",
                  "comment_author"=>"texas holdem",
```



## 配方 16：如何处理遗留数据库

哎呀，`id` 字段不见了。

```ruby
>> Comment.column_names.grep(/id/i)
=> ["comment_id", "comment_post_id", "user_id"]
```

关键字段名为 `comment_id`。查看 WordPress 的其他表可以发现，这似乎是整个软件产品（或其大部分）中使用的标准约定。对我们来说幸运的是，这种约定在业界应用得如此广泛，以至于 Rails 允许轻松适应它。在 `config/environment.rb` 文件末尾添加以下行，将使 Active Record 能够在此约定下正常工作：

```ruby
# LegacyDatabases/config/environment.rb
ActiveRecord::Base.primary_key_prefix_type = :table_name_with_underscore
```

如果需要使用类似 `commentid` 这种约定的模式，则可以将此参数设置为 `:table_name`。现在我们可以根据主键来查找和删除记录了：

```ruby
>> Comment.find(441)
=> #<Comment:0x221a504 @attributes={"comment_date_gmt"=>"2006-02-08 13:24:35",
..."comment_id"=>"441"}>
>> Comment.destroy(441)
=> #<Comment:0x2218010 @attributes={"comment_date_gmt"=>"2006-02-08 13:24:35",
..."comment_id"=>"441"}>
```

如果表名为 `wp_comment`，并且所有其他表也都使用单数形式的名称，该怎么办？那么只需在 `config/environment.rb` 文件中添加以下行即可，一切都会正常：

```ruby
ActiveRecord::Base.pluralize_table_names = false
```

最后，如果你的数据模式中普遍需要使用任意（但重复的）键字段名，例如 `identifier`，这类似于 Rails 中使用 `id`，则可以使用以下行设置键字段名：

```ruby
ActiveRecord::Base.set_primary_key = "identifier"
```

#### 讨论

虽然 Rails 允许进行一系列配置以适应偏离其惯用约定的模式，但在使用 Rails 时，阻力最小（且收益最大！）的路径是尽可能遵循其约定。仅当存在需要适配到你的应用程序中的遗留数据库时，才使用这些建议。但在创建新应用程序或迁移现有应用程序时，请节省你的精力并遵循所有默认设置。你会节省时间并从中获得更多乐趣。

### 配方 17：如何优化（DRY UP）数据库配置

#### 问题

DRY 是务实程序员的一条准则，呼吁避免重复——“不要重复自己”。¹ 重复是浪费时间的根源，也是错误和返工的来源。

我们程序员花费大量时间寻找创建系统的方法，以避免代码重复。那么，如何将此规则应用于 Rails 中的 `database.yml` 配置文件呢？许多应用程序在连接不同数据库时使用相同的主机或登录信息。能否消除这种重复？

#### 解决方案

`database.yml` 文件最初非常小且简单，以至于我们很容易忘记它是用非常简单的 YAML 标记语言编写的。其中有一个很少使用的属性，叫做 *合并键*。这些键允许你将一个哈希字面上与另一个*合并*。

猜猜看，`database.yml` 中的配置条目是什么？没错，是哈希。因此，YAML 合并键可用于将基于重复的文件：

```yaml
# DRYUpYourDatabaseConfig/config/database.yml.yuck
development:
    adapter: mysql
    database: DRYUpYourDatabaseConfig_development
    username: root
    password:
    socket: /tmp/mysql.sock

test:
    adapter: mysql
    database: DRYUpYourDatabaseConfig_test
    username: root
    password:
    socket: /tmp/mysql.sock

production:
  adapter: mysql
  database: DRYUpYourDatabaseConfig_production
  username: root
  password:
  socket: /tmp/mysql.sock
```

转换为符合 DRY 原则的、更整洁的版本：

```yaml
# DRYUpYourDatabaseConfig/config/database.yml
defaults: &defaults
  adapter: mysql
  username: root
  password: secret
  socket: /tmp/mysql.sock

development:
  database: DRYUpYourDatabaseConfig_development
  <<: *defaults

test:
  database: DRYUpYourDatabaseConfig_test
  <<: *defaults

production:
  database: DRYUpYourDatabaseConfig_production
  <<: *defaults
```

从功能上讲，这两种方式是等效的，但第二种方式以后引起任何需要绞尽脑汁解决的麻烦的可能性要小得多。

#### 讨论

我们没有深入探讨合并键的工作原理。YAML 是一种丰富的语言，拥有许多可以成功应用于数据库配置和测试环境的属性。通过学习 YAML 规范（可在 http://yaml.org/spec/ 免费获取）来开发你的现代项目吧。

¹ 务实程序员 [1]。

### 配方 18：基于模型内部引用构建“多对多”关系

#### 致谢

我感谢 Luke Redpath 提供的灵感，这些想法促成了这个配方的诞生。

#### 问题

有一个模型，需要在其内部构建“多对多”关系。例如，可能需要跟踪一群人并关注谁是他们的朋友。用 Active Record 的语言来说，每个人（Person）都有很多朋友，并且他反过来也是许多像他一样的人的朋友。但当这个关系在两端都指向同一个类时，你如何看待 `has_and_belongs_to_many` 关系？

#### 解决方案

让我们从建立一个简单的数据模型开始，它表示人及其朋友。为了不使我们的系统复杂化，我们将只提供关于人的最基本信息。为了创建我们的数据模型，我们将使用以下 Active Record 迁移：

```ruby
class AddPeopleAndTheirFriendsRelationship < ActiveRecord::Migration
    def self.up
        create_table :people do |t|
            t.column "name" , :string
        end
        create_table :friends_people, :id => false do |t|
            t.column "person_id" , :integer
            t.column "friend_id" , :integer
        end
    end

    def self.down
        drop_table :people
        drop_table :friends_people
    end
end
```

现在我们有了一个表结构，可以存储关于人的极其简单的信息以及人和朋友之间的关系。这类似于由 Person 模型和 Friend 模型共同定义的普通 `has_and_belongs_to_many` 关系。因为我们希望在这个关系的两端都是 Person 对象，所以需要比通常更详细地表达 `has_and_belongs_to_many` 关系。以下是 Person 类的代码应该是什么样子：

```ruby
class Person < ActiveRecord::Base
  has_and_belongs_to_many :friends,
    :class_name => "Person" ,
    :join_table => "friends_people" ,
    :association_foreign_key => "friend_id" ,
    :foreign_key => "person_id"
end
```

在这个声明中，创建了一个名为 `friends` 的 Person 对象属性。由于我们忽略了 Rails 的惯用命名约定，我们需要定义该关系所指向的模型类名，在本例中是 `Person` 类。我们还必须定义 `:join_table`，因为按照命名约定，`people` 和 `people` 的连接表应该叫做 `people_people`。

然后我们设置 `:association_foreign_key`，其中将存储我们人的朋友的标识符，以及 `:foreign_key`，其中将包含拥有朋友的人的标识符。

加载控制台后，我们可以确认一切工作符合预期：

```ruby
chad> ruby script/console
Loading development environment.
>> person1 = Person.create(:name => "Chad")
=> #<Person:0x233db98 @errors=#<ActiveRecord::Errors:0x2312ee8 @errors={},
    @base=#<Person:0x233db98 ...>>, @attributes={"name"=>"Chad", "id"=>7},
    @new_record_before_save=false, @new_record=false>
>> person2 = Person.create(:name => "Erik")
=> #<Person:0x230e0f0 @errors=#<ActiveRecord::Errors:0x230d5ec @errors={},
    @base=#<Person:0x230e0f0 ...>>, @attributes={"name"=>"Erik", "id"=>8},
    @new_record_before_save=false, @new_record=false>
>> person1.friends << person2
=> [#<Person:0x230e0f0 @errors=#<ActiveRecord::Errors:0x230d5ec @errors={},
    @base=#<Person:0x230e0f0 ...>>, @attributes={"name"=>"Erik", "id"=>8},
    @new_record_before_save=false, @new_record=false>]
```

太棒了！但现在，作为一个理想主义者，我不禁想，如果我把某人当作朋友，那么这个人也会把我当作朋友……

```ruby
>> person2.friends
=> []
```

当然，这很令人难过，尽管我确信问题不在于人性，而在于 Active Record 使用的命名约定的限制。由于一个键用于拥有 `has_and_belongs_to_many` 关系的一方，另一个键用于被该关系包含的一方，在现有命名约定下，无法赋予关系互惠性，除非借助一些外部帮助。幸运的是，从 Rails 0.13.1 开始，Active Record 提供了通过相互关联的回调让这个世界变得更加友好的可能性。



### 方案19：为内容添加标签

#### 问题

我敢打赌，您（以及您程序的许多用户）一定已经听说过**使用社交网络**这一现象。不久前，这项新技术还风靡一时，被推至流行的顶峰。它既带来了使用的乐趣，也改变了使用它的应用程序。

而现在，人们*期望*网络应用程序能在所有可能的地方利用社交网络的效果。如果您在寻找某些书籍，就会期望在线书店能提供某种增强买家行为效率的方法，以帮助找到所需的文献。音乐也如此。或者对您试图做的任何事情或探索的内容都适用。**当然，您可以雇佣计算机专家来制定预测每个用户搜索意图的算法，但更简单、更便宜的方法是让用户自己完成这项工作。**

如今，在所有喧嚣过后，在“面向社交”的应用程序领域，留下的核心只剩下*标签化*。简单的文本标识符被放置在应用程序元素中，它们不构成层次结构，而是通过应用程序所有用户行为的综合效应，创建了一个自组织系统。这个想法最初因 del.icio.us 和 Flickr 网站而流行，现在在整个互联网上都被视为普遍接受的做法。得益于您的推动，您网站上的标签将帮助用户发现他们以前甚至不知道存在的新偏好。那么在 Rails 中这一切是如何实现的呢？

#### 所需组件

- David Heinemeier Hansson 的外部模块 `acts_as_taggable`，您可以通过以下命令从 Rails 应用程序的根目录安装它：
- Rails 1.1 或更高版本。`acts_as_taggable()` 方法的工作依赖于多态关联的使用，而多态关联是在 Rails 1.0 发布之后才添加的（参见方案23，“多态关联 — has_many :任意_模型”）。

```
chad> ruby script/plugin install acts_as_taggable
+ ./acts_as_taggable/init.rb
+ ./acts_as_taggable/lib/README
+ ./acts_as_taggable/lib/acts_as_taggable.rb
+ ./acts_as_taggable/lib/tag.rb
+ ./acts_as_taggable/lib/tagging.rb
+ ./acts_as_taggable/test/acts_as_taggable_test.rb
```

#### 解决方案

假设您已经安装了 `acts_as_taggable` 外部模块，那么为您的应用程序添加标签功能的第一步就是准备数据库以存储标签及其与模型的关联。相应的数据库迁移应该如下所示：

```ruby
Tagging/db/migrate/001_add_database_structure_for_tagging.rb
class AddDatabaseStructureForTagging < ActiveRecord::Migration
  def self.up
    create_table :taggings do |t|
      t.column :taggable_id, :integer
      t.column :tag_id, :integer
      t.column :taggable_type, :string
    end
    create_table :tags do |t|
      t.column :name, :string
    end
  end

  def self.down
    drop_table :taggings
    drop_table :tags
  end
end
```

现在我们就可以给某些东西打标签了。但为此，我们需要有可以被打标签的东西！当然，在您自己的应用程序中总能找到适合打标签的模型。但为了演示目的，让我们创建一个简单的模型来跟踪地址簿应用程序中的联系人。为此，我们照例创建一个 Active Record 迁移：

```ruby
Tagging/db/migrate/002_add_contacts_table.rb
class AddContactsTable < ActiveRecord::Migration
  def self.up
    create_table :contacts do |t|
      t.column :name, :string
      t.column :address_line1, :string
      t.column :address_line2, :string
      t.column :city, :string
      t.column :state, :string
      t.column :postal_code, :string
    end
  end

  def self.down
    drop_table :contacts
  end
end
```

然后我们为模型添加场景，并准备它与标记功能一起工作。我们不需要为 Tag 对象本身创建模型，因为它们已经包含在 `acts_as_taggable` 外部模块中。

```ruby
Tagging/app/models/contact.rb
class Contact < ActiveRecord::Base
  acts_as_taggable
end
```

信不信由您，现在我们就可以为我们的联系人打标签了。让我们看看控制台屏幕：

```
chad> ruby script/console
Loading development environment.
>> c = Contact.create(:name => "Josef K", :address_line1 => "123 Main St.",
    :address_line2 => "Apt. 2", :city => "Vienna",
    :state => "Colorado", :postal_code => "54321")
=> #<Contact:0x267a8f8 @new_record=false, @base=#<Contact:0x267a8f8 ...>>
>> c.tag_with("friends colorado existentialists")
=> ["friends", "colorado", "existentialists"]
```

在这里，我们创建了一个 Contact 类的实例，并使用 `tag_with()` 方法为其打上了一个由空格分隔的标签列表。`acts_as_taggable` 外部模块会自动解析该列表，然后要么创建新的 Tag 对象实例，要么与已存在的实例建立关联。接着，`tags()` 方法允许我们访问该模型关联的标签：

```
>> c.tags
=> [#<Tag:0x264f450 @attributes={"name"=>"friends", "id"=>"1"}>,
   #<Tag:0x264f414 @attributes={"name"=>"colorado", "id"=>"2"}>,
   #<Tag:0x264f3d8 @attributes={"name"=>"existentialists", "id"=>"3"}>]
```

现在，如果我们创建一个新联系人并用一个已存在的标签为其打标，我们会看到数据库中已有的标签实例会被重用并与该模型关联：

```
>> c2 = Contact.create(:name => "John Barth",
    :address_line1 => "432 South End Rd.",
    :city => "Gotham", :state => "North Carolina", :postal_code => "12345")
=> #<Contact:0x26463c8 @new_record=false, @base=#<Contact:0x26463c8 ...>>
>> c2.tag_with("friends carolina pragmatists")
=> ["friends", "carolina", "pragmatists"]
>> c2.tags
=> [#<Tag:0x2605bc0 @attributes={"name"=>"friends", "id"=>"1"}>,
   #<Tag:0x2605b84 @attributes={"name"=>"carolina", "id"=>"4"}>,
   #<Tag:0x2605b48 @attributes={"name"=>"pragmatists", "id"=>"5"}>]
```

一切正常。我们的模型已经准备好进行标签化了！让我们退出控制台，并在真实的 Web 应用程序中使用标签。所有标签化的应用程序都需要完成三项任务：为记录分配标签、查看分配给记录的标签，以及按标签搜索记录。让我们从最简单的开始——查看分配给记录的标签。

首先需要能够查看记录，为此我们将快速编写一个简单的 action。在 `ContactsController` 类的开头会出现以下几行：

```ruby
Tagging/app/controllers/contacts_controller.rb
class ContactsController < ApplicationController
  def list
    @contacts = Contact.find(:all)
  end
```

这是一个典型的查看 action。在视图中，我们将发挥更多想象力，引入一些 Ajax 效果来活跃用户的工作。毕竟，在当今时代，没有 Ajax 的标签化就如同

即使穿着一件昂贵的貂皮大衣，配一双破旧磨损的运动鞋。我们使用的文件 `contacts/list.html` 是一个简单的包装器，其中包含了显示我们联系人的实际逻辑模板片段：

```
Tagging/app/views/contacts/list.rhtml

<ul id="contacts-list" >
    <% if @contacts.blank? %>
        <li class="no-contacts" >Контакты отсутствуют</li>
    <% else %>
        <%= render :partial => "detail" , :collection => @contacts %>
    <% end %>
</ul>
```

使用模板片段是因为它有助于将代码分解成更小、更易于管理的部分，同时也因为我们打算在响应 Ajax 请求时使用这个视图。模板片段 `contacts/_detail.html` 包含两部分：联系人显示块和用于编辑与联系人相关标签的表单。为了支持后续的 Ajax 请求，显示块被提取到另一个模板片段中——`contacts/_content.rhtml`：

```
Tagging/app/views/contacts/_content.rhtml

<div class="name" ><%= contact.name %>
    <%=
        if contact.tags.blank?
            ...
        else
            "(" + contact.tags.collect{|tag| tag.name}.join(", ") + ")"
        end
    %>
    <%= link_to_function("Edit Tags" , "Element.toggle($('#{form_id}'))" )
    %>
</div>
<div class="address" >
    <%= contact.address_line1 %><br/>
    <%= contact.address_line2 %><br/>
    <%= contact.city %>, <%= contact.state %> <%= contact.postal_code %>
</div>
```

本质上，这是非常普通的视图代码。紧接在联系人名称后的括号里，我们显示与之关联的标签（如果存在的话）。

每个联系人都有自己独立的表单来编辑与之关联的标签。

下面是它在浏览器窗口中的样子。

![](img/b84f700fea07c0546b1a59952b790fb7_76_0.png)

最初，该表单处于隐藏状态，当用户点击 `Edit Tags` 链接时，通过调用 JavaScript 函数 `Element.toggle()` 来显示。为了完成联系人显示部分，接下来完整展示了文件 `contacts/_detail.rhtml` 中的代码，该文件创建了用于编辑与联系人相关标签的表单，并引用了显示模板片段。

> 为了启用 Ajax 效果，请不要忘记包含所需的 JavaScript 文件。为此，在视图的 `<head>` 部分的任何位置插入以下行：
> <%= javascript_include_tag :defaults %>

```
Tagging/app/views/contacts/_detail.rhtml
```

```
<li class="contact-item" >
  <% form_id = "tag-form-for-#{detail.id}" %>
  <%= form_remote_tag :url => {:action => "tag", :id => detail},
                  :complete => "Element.toggle($('#{form_id}'))" ,
                  :success => visual_effect(:shake, "contact-#{detail.id}"),
                  :update => "contact-#{detail.id}" ,
                  :html => {:id => form_id, :style => "display:none"} %>

    <%= text_field_tag "tag_list" ,
                    detail.tags.collect{|t| t.name}.join(" "),
                    :size => 40 %>

    <%= hidden_field_tag "form_id" , form_id %>
    <%= submit_tag "save" %>
  <%= end_form_tag %>
  <div id="contact-<%=detail.id%>" class="contact-details" >
  <%= render :partial => "content" ,
      :locals => {:contact => detail, :form_id => form_id} %>
  </div>
</li>
```

首先，为表单生成一个 HTML ID，用于切换其显示状态。接着，为了尽可能简化标签更新，我们使用 `form_remote_tag()` 方法创建表单。当用户提交表单数据时，此方法会向 `ContactsController` 控制器的 `tag` 动作发起一个异步 HTTP 请求。如果请求成功完成，标签编辑表单将切换为隐藏状态，联系人显示将被更新，并且会轻微抖动，以便用户注意到发生了变化。实现标签功能剩下的唯一工作就是实现 `tag` 动作。我们刚刚在控制台操作中已经明白了需要做什么，所以实现起来并不困难：

```
Tagging/app/controllers/contacts_controller.rb
    def tag
        contact = Contact.find(params[:id])
        contact.tag_with(params[:tag_list])
        contact.save
        render :partial => "content",
               :locals => {:contact => contact, :form_id => params[:form_id]}
    end
```

现在，我们能够显示和编辑与联系人相关的标签了，只缺少按标签搜索联系人的功能。既然 `list()` 动作已经存在，修改它以满足我们的需求比创建另一个动作来显示列表更有意义。下面是修改后的该动作版本：

```
Tagging/app/controllers/contacts_controller.rb
    def list
        @contacts = if tag_name = params[:id]
            Tag.find_by_name(tag_name).tagged
        else
            Contact.find(:all)
        end
    end
```

这段代码读取 URI 中提供的标签名称，并查找标记了该名称的记录。因此，例如，可以通过 URI `/contacts/list/colorado` 调用应用程序，以获取仅标记了 `colorado` 标签的联系人列表。如果 URI 中没有标签名称，动作代码将像以前一样返回数据库中的所有联系人。

`acts_as_taggable()` 库的妙处在于它可以用于为多种类型的模型添加标签。想象一下，例如，我们的联系人数据库变成了一个完整的个人信息管理系统，我们添加了创建笔记和日历条目的功能。显然，除了联系人之外，也有必要为这些信息组件添加标签。由于 `acts_as_taggable()` 使用了 Active Record 的一个新属性，允许创建多态关联，因此可以为任何模型添加标签。唯一需要做的就是使用 `acts_as_taggable()` 将每个这样的模型声明为支持标签的，其余的一切都会由外部模块处理。

### 食谱 20. 在模型中实现数据版本管理

#### 讨论

到目前为止，我们的数据模式中还没有添加任何数据库索引。在大型应用中，为提供的各个表的不同字段建立索引是有意义的，这不仅包括 `tags` 表的 `name` 列。

#### 问题

应用程序包含用户可编辑的数据。有时用户编辑时会出错，因此他们希望能够像电子表格和文字处理器那样进行撤销操作。有时，人们希望有能力比较两个版本的数据片段，看看究竟发生了哪些变化。在某些情况下，甚至可能存在合法的要求，需要在一段时间内跟踪数据及其更改。

#### 材料

- Rick Olson 的外部模块 `acts_as_versioned`。通过以下命令安装：
  - `script/plugin discover`
  - `script/plugin install acts_as_versioned`

#### 解决方案

外部模块 `acts_as_versioned` 使模型能够轻松地将每个版本的数据保存在一个特殊的表中，并附加一个版本标识符，该标识符可用于列出、检索或回滚到之前的任意数据版本。

为了演示该解决方案，我们将使用一个旨在用于简单书籍协作工具的模型。在这个应用中，每本书被划分为多个章节，并保存更改后的版本。如果书中的一位作者删除了一个重要的情节转折点，我们的用户可以轻松地回滚到之前的版本，并查看该章节的整个变更历史。

让我们从为 `Chapter` 对象定义模型开始，我们将管理其版本。请注意，我们首先创建的是模型本身。这种顺序的重要性，等我们开始定义该模型所需的数据库表时你就会明白。

```
chad> ruby script/generate model Chapter
exists app/models/
exists test/unit/
exists test/fixtures/
create app/models/chapter.rb
```



创建 test/unit/chapter_test.rb
创建 test/fixtures/chapters.yml

现在，为了声明 Chapter 模型应具有版本控制系统，我们将编辑 chapter.rb 文件。由于外部模块 acts_as_versioned 已经安装，我们只需要添加一行代码。

# Download ActsAsVersioned/app/models/chapter.rb

```
class Chapter < ActiveRecord::Base
  acts_as_versioned
end
```

这个对 `acts_as_versioned()` 的一次性调用伴随着一组过滤器的隐藏定义，这些过滤器会设置在我们的代码和 Chapter 对象的存储系统之间。现在，既然我们已定义 Chapter 具有版本控制系统，外部模块 acts_as_versioned 将负责处理所有其他事务。

模型定义已经就绪，现在让我们创建一个迁移来定义支持带版本管理的 Chapter 模型的表结构。（如果使用的是 Rails 1.1 或更高版本，迁移将在创建 Chapter 模型时自动创建，并被命名为 001_add_chapter.rb。）

```
chad> ruby script/generate migration add_chapter_and_version_tables
create db/migrate
create db/migrate/001_add_chapter_and_version_tables.rb
```

这个迁移应该如下所示：

# ActsAsVersioned/db/migrate/001_add_chapter_and_version_tables.rb

```
class AddChapterAndVersionTables < ActiveRecord::Migration
    def self.up
        create_table :chapters do |t|
            t.column "title", :string
            t.column "body", :text
            t.column "version", :integer
        end
        Chapter.create_versioned_table
    end

    def self.down
        drop_table :chapters
        Chapter.drop_versioned_table
    end
end
```

请注意对 `Chapter.create_versioned_table()` 方法及其功能相反的 `Chapter.drop_versioned_table()` 方法的调用。这些专门的方法是由外部模块 acts_as_versioned 动态添加到我们的模型中的。本质上，它们为这个模型定义了一个表的副本。如果我们没有先创建模型类，我们将无法在迁移文件中使用这些方法。现在，为了将这些表添加到数据库中，请运行命令 `rake migrate`。

现在我们已经有了带版本控制系统的模型以及支持它的数据库架构，让我们通过 `script/console` 命令加载控制台，看看我们可以用这一切做些什么。

```
chad> ruby script/console
>> chapter = Chapter.create(:title => "Ligeti's Legacy", :body =>
    "Ligeti turned in time to see a look of terror sweep over his wife's
                                                                                       face..")

=> #<Chapter:0x232ad68 @attributes={ "body"=>
    "Ligeti turned in time to see a look of terror sweep over his wife's
                                                                                       face..",
    "title"=>"Ligeti's Legacy", "id"=>1, "version"=>1},
    @changed_attributes=[], @new_record_before_save=false,
    @new_record=false, =#<Chapter:0x232ad68 ...>, @errors={}>>
>> chapter.version
=> 1
>> chapter.title = "Ligeti's Legacy of Lunacy"
=> "Ligeti's Legacy of Lunacy"
>> chapter.version
=> 1
>> chapter.save
=> true
>> chapter.version
=> 2
chapter.body << "Ligeti didn't know what to think."
=> "Ligeti turned in time to see a look of terror sweep over
    his wife's face..Ligeti didn't know what to think."
>> chapter.save
=> true
>> chapter.version
=> 3
```

我们创建了一个 Chapter 类的实例，并且它被自动分配了第一个版本号。请注意，当我们修改标题时，版本号直到对象被保存后才会更新。现在我们拥有一个具有三个版本的 Chapter 实例。那么我们可以用它们做什么呢？

```
>> chapter.versions.size
=> 3
>> chapter.version
=> 3
>> chapter.find_version(1).title
=> "Ligeti's Legacy"
>> chapter.revert_to(2)
=> true
>> chapter.body
=> "Ligeti turned in time to see a look of terror sweep over his wife's face..."

>> chapter.versions.size
=> 3
>> chapter.title = "Another version's title"
=> "Another version's title"
>> chapter.save
=> true
>> chapter.version
=> 4
```

我们可以访问之前版本的数据，甚至可以将对象恢复到之前版本的状态。然而，从会话中出现的最新版本号可以推断，将对象恢复到之前的状态实际上是在改变外部模块 acts_as_versioned 所跟踪的版本。为了恢复到之前的版本而不保存当前更改，可以使用 `revert_to()` 方法的 bang 版本。为了演示它的工作原理，让我们从一个全新的 Chapter 对象开始：

```
>> chapter = Chapter.create(:title => "The Next Day",
    :body => "Liget woke up with a throbbing headache...")
=> #<Chapter:0x231e4b4 @attributes={"title"=>"The Next Day",
    "body"=>"Liget woke up with a throbbing headache...",
    "id"=>1, "version"=>1}, @changed_attributes=[],
    @base=#<Chapter:0x231e4b4 ...>, @errors={}> 
>> chapter.title = "different title"
=> "different title"
>> chapter.save
=> true
>> chapter.title = "different title again"
=> "different title again"
>> chapter.save
=> true
>> chapter.versions.size
=> 3
>> chapter.version
=> 3
>> chapter.revert_to!(1)
=> true
>> chapter.version
=> 1
>> chapter.title
=> "The Next Day"
>> chapter.versions.size
=> 3
```

因此，我们看到，对 Chapter 对象调用 `revert_to()` 方法会将版本及其关联的数据库恢复到被引用的版本状态，在此恢复过程中不会保存新的更改。这更像是在执行典型的撤销场景。值得注意的是，恢复到版本 1 丝毫没有影响版本 2 和 3：

```
>> chapter.versions.size
=> 3
>> chapter.title = "What will my version be?"
=> "What will my version be?"
>> chapter.save
=> true
>> chapter.version
=> 4
>> chapter.versions(true).size
=> 4
```

在没有任何可见迹象的情况下，外部模块 acts_as_versioned 使用迁移运行时创建的额外表来管理模型的版本。显然，不必惊讶于管理是使用 Active Record 模型进行的。版本表的模型在应用程序运行时被创建。它可以通过 `versioned_class()` 方法访问，该方法由外部模块 acts_as_versioned 添加到你的模型类中。对于这个管理模型，你可以做所有与普通 Active Record 模型相同的事情。例如，如果你想查看每个 Chapter 实例的所有版本，可以执行以下操作：

```
>> Chapter.versioned_class.find(:all).collect do |version|
     [version.chapter_id, version.title]
   end
=> [[1, "Ligeti's Legacy"], [1, "Ligeti's Legacy of Lunacy"],
    [1, "Ligeti's Legacy of Lunacy"], [1, "Another version's title"],
    [2, "What will my version be?"]]
```

### 配方 #21：迁移到基于迁移的数据架构

#### 致谢

我感谢 Rails 核心开发者 Jamis Buck (http://jamis.jamisbuck.org)，他关于这个主题的原创博客文章启发了我使用迁移。

#### 问题

Active Record 迁移是发展数据架构的绝佳方式，它独立于所使用的数据库类型，并随着应用程序代码的发展而进行。对于 Ruby 程序员来说，能够使用他们更熟悉的语言来定义数据架构，是从不可避免的 Google 搜索和每次遇到 SQL DDL 时抓耳挠腮的解脱。

不幸的是，我们许多 Rails 应用程序的开发要么始于 Rails 添加迁移机制之前，要么始于我们没有时间学习迁移特性之时。这种情况就像第二十二条军规。你想使用迁移，但你不能，因为你从一开始就没用过！如何从传统的、SQL 驱动的架构转向典型的 Active Record 迁移驱动的数据架构？

#### 解决方案

为了在实践中看到真正的迁移，让我们从一个属于网络应用程序所使用的烹饪食谱数据库的一小组示例表开始。假设这些包含数据的表已经存在于我们的数据库中。

```sql
ConvertExistingAppToMigrations/db/initial_schema.sql
CREATE TABLE `ingredients` (
    `id` int(11) NOT NULL auto_increment,
    `recipe_id` int(11) default NULL,
    `name` varchar(255) default NULL,
    `quantity` int(11) default NULL,
    `unit_of_measurement` varchar(255) default NULL,
    PRIMARY KEY (`id`)
);

CREATE TABLE `ratings` (
    `id` int(11) NOT NULL auto_increment,
    `recipe_id` int(11) default NULL,
    `user_id` int(11) default NULL,
    `rating` int(11) default NULL,
    PRIMARY KEY (`id`)
);

CREATE TABLE `recipes` (
    `id` int(11) NOT NULL auto_increment,
    `name` varchar(255) default NULL,
    `spice_level` int(11) default NULL,
    `region` varchar(255) default NULL,
    `instructions` text,
    PRIMARY KEY (`id`)
);
```

难点在于如何在不丢失数据的情况下，从 SQL 驱动的架构维护方法过渡到使用 Active Record 迁移。Active Record 迁移通过一个名为 ActiveRecord::Schema 的专用语言进行管理。这个语言为 Rails 定义了独立于具体 SQL 方言的数据库结构描述。



数据库中模式的表示，完全通过Ruby语言实现。从1.0版本开始，Rails提供了一个名为`ActiveRecord::SchemaDumper`的类，该类旨在检查您的数据库并以`ActiveRecord::Schema`格式打印其模式定义。

在加载`active_record/schema_dumper`文件后（Rails默认不加载它），调用`ActiveRecord::SchemaDumper.dump()`会将默认数据库的模式输出到控制台。要查看实际操作，需要执行以下步骤（为了将命令放在页面上，它被分成了两行）：

```
chad> ruby script/runner 'require "active_record/schema_dumper";
      ActiveRecord::SchemaDumper.dump'
```

但Rails开发者可以做得更简单。利用他们手中的Rake任务`db:schema:dump`，可以随时将数据模式的打印输出到文件`db/schema.rb`中。让我们针对现有模式来操作：

```
chad> rake db:schema:dump
(in /Users/chad/src/FR_RR/Book/code/ConvertExistingAppToMigrations)
```

现在我们已有的模式被转换成了`ActiveRecord::Schema`格式，放入了文件`db/schema.rb`，看起来如下所示：

# ConvertExistingAppToMigrations/db/schema.rb

```
# This file is autogenerated. Instead of editing this file,
# please use the migrations feature of ActiveRecord to
# incrementally
# modify your database, and then regenerate this schema
definition.

ActiveRecord::Schema.define(:version => 1) do

  create_table "ingredients", :force => true do |t|
    t.column "recipe_id", :integer
    t.column "name", :string
    t.column "quantity", :integer
    t.column "unit_of_measurement", :string
  end

  create_table "ratings", :force => true do |t|
    t.column "recipe_id", :integer
    t.column "user_id", :integer
    t.column "rating", :integer
  end

  create_table "recipes", :force => true do |t|
    t.column "name", :string
    t.column "spice_level", :integer
    t.column "region", :string
    t.column "instructions", :text
  end
end
```

一切进展顺利且简单。由于在迁移中使用了完全相同的格式，文件中的`create_table()`代码将成为我们第一个迁移的基础。让我们开始创建它：

```
chad> ruby script/generate migration InitialSchema
exists db/migrate
create db/migrate/001_initial_schema.rb
```

现在我们可以从文件`db/schema.rb`中获取代码，并将其粘贴到刚生成的迁移文件`db/migration/001_initial_schema.rb`中。它看起来将如下所示（请注意：如果您在阅读后续内容之前运行此迁移，数据可能会丢失！）：

ConvertExistingAppToMigrations/db/migrate/001_initial_schema.rb

```
class InitialSchema < ActiveRecord::Migration
  def self.up
    create_table "ingredients" do |t|
      t.column "recipe_id", :integer
      t.column "name", :string
      t.column "quantity", :integer
      t.column "unit_of_measurement", :string
    end

    create_table "ratings" do |t|
      t.column "recipe_id", :integer
      t.column "user_id", :integer
      t.column "rating", :integer
    end

    create_table "recipes" do |t|
      t.column "name", :string
      t.column "spice_level", :integer
      t.column "region", :string
      t.column "instructions", :text
    end
  end

  def self.down
    drop_table :ingredients
    drop_table :ratings
    drop_table :recipes
  end
end
```

请注意，在`self.down()`方法定义中添加了对`drop_table()`方法的调用，指示Active Record在需要回滚到版本号更低的状态时删除这些表（尽管对于我们这个最初的模式版本，这不太可能发生）。如果您执行类似操作，请确保在删除表时不违反外键约束。

至此，我们的*应用*已经转为使用迁移。在数据库为空的情况下，可以运行`rake migrate`命令来设置模式。也可以开始生成后续迁移以发展数据库。但问题尚未解决。迁移*尚未准备好*。按现有方式运行它将导致所有现有数据丢失：

```
chad> ruby script/runner 'puts Recipe.count'
253
chad> rake migrate
chad> ruby script/runner 'puts Recipe.count'
0
```

就是这样！您可能注意到，在我们的迁移中，`create_table()`方法的调用传递了一个值为`true`的`:force`参数。正是这个参数导致Active Record先*删除*已存在的表（如果存在），然后重新创建它。删除原始表会导致其所有行丢失。

在运行迁移之前，请从其中删除`:force`参数。这不会完全解决问题，但我们需要去除它以避免数据丢失。如果我们现在运行迁移，将得到以下结果：

```
chad> rake migrate
(in /Users/chad/src/FR_RR/Book/code/ConvertExistingAppToMigrations)
rake aborted!
Mysql::Error: #42S01Table 'ingredients' already exists:
CREATE TABLE ingredients (`id` int(11) DEFAULT NULL auto_increment PRIMARY KEY,
`recipe_id` int(11), `name` varchar(255), `quantity` int(11),
`unit_of_measurement` varchar(255)) ENGINE=InnoDB
```

迁移无法创建表，因为它们已经存在。现在我们有两个选择。

第一种是强力解决方案。我们可以将所有现有数据打印出来作为测试用例（配方编号42，“从真实存在的数据中提取测试用例”）。然后我们可以删除并重建整个数据库，从一开始就使用迁移。重建数据库后，我们可以运行`rake migrate`，然后运行`rake load_fixtures`来恢复数据。之后，我们的应用就可以顺利地进行任何未来的迁移了。

另一种选择可能更简单、更安全。Active Record尝试重新创建现有表，因为其确定当前数据库模式版本的方法不可用。Active Record使用一个名为`schema_info`的特殊表来跟踪当前数据库版本。此表包含唯一一行，其中有一个名为`version`的列。也许在生成迁移文件时，您注意到其文件名以编号001开头。这就是放置在每个迁移文件名开头的编号，Active Record用它来确定哪些文件比上次运行`rake migrate`时使用的文件更新，因此需要处理。

所以，我们标记为版本1的模式文件，比Active Record在首次运行时考虑的版本0更新。（如果您检查数据库状态，您会看到确实创建了一个名为`schema_info`的表，并且在运行失败时设置了版本为零。）

因此，替代的解决方案是在运行迁移之前将模式版本设置为1。以下是执行此操作的命令（同样，为了适应页面，它被分成了两行）：

```
chad> ruby script/runner 'ActiveRecord::Base.connection.execute(
 "UPDATE schema_info SET version = 1")'
```

当然，在将模式版本设置为1后，运行`rake migrate`命令会正常工作。恭喜！现在您离Rails的涅槃境界又近了一步。但要小心。迁移可能会搞砸。一旦您开始使用它们，您将不想回到过去。

**另请参阅** 更多关于使用迁移的信息可以在Rails API文档¹中找到。

### 配方编号22。使用附加数据的“多对多”关系

#### 致谢

我感谢小马塞尔·莫利纳（Marcel Molina, Jr.）为本配方提供的示例想法。

#### 问题

通常，两个模型之间的关系不仅仅是关系。例如，一个人有宠物，他是他们的
¹ http://api.rubyonrails.org/classes/ActiveRecord/Migration.html.



#### 材料

- Rails 1.1 或更高版本。

#### 解决方案

我们已经了解，在 Rails 应用模型中，要获得“多对多”关系，需要使用宏定义 `has_and_belongs_to_many()`（habtm）和关联表。但 habtm 更适合那些自身没有属性的关系。可以在设置 `has_and_belongs_to_many()` 时为关联表添加属性，但事实证明，在许多情况下，这不是最合适的解决方案，它已被列入未来 Rails 版本中不推荐使用的属性列表。

在 Rails 1.1 中引入了一个新概念，称为关联模型。无需担心：你不必学习全新的模型类型。`ActiveRecord::Base` 类仍将被使用和扩展。关联模型与其说是一种技术，不如说是一种技巧或结构模式。关联模型的思想如下：如果需要让“多对多”关系具备某些额外属性，那么可以将这个关系的核心从简单的、原始的关联表，转变为一个完整的、映射到 Active Record 模型的表。

让我们模拟一本杂志及其读者群体。杂志（正如出版商所希望的）有很多读者，而读者也可能对多本杂志感兴趣。因此，在 Rails 中对这种情况建模的常规方式是使用 habtm。为了实现这一想法，以下典型模式是合适的：

```
# ManyToManyWithAttributesOnTheRelationship/db/migrate/001_add_tables_for_typical_habtm.rb
def self.up
  create_table :magazines do |t|
    t.column :title, :string
  end

  create_table :readers do |t|
    t.column :name, :string
  end

  create_table :magazines_readers, :id => false do |t|
    t.column :magazine_id, :integer
    t.column :reader_id, :integer
  end
end
```

然后需要声明，杂志模型 `Magazine` 拥有多个它所属的读者——`has_and_belongs_to_many :readers`，反之亦然。

现在想象一种情况，你不仅需要跟踪当前的读者，还需要跟踪所有曾经是杂志固定读者的人。很自然地，为此引入“订阅”这一概念。订阅了你杂志的人就是其读者。订阅本身拥有自己的属性，例如时长和最后更新日期。

在 Rails 中，可以将这些属性添加到 habtm 关系中，并将它们与用于连接 `Magazine` 和 `Reader` 对象的外键一起保存在关联表中（在此例中是 `magazines_readers`）。但是，应用这种技术所产生的结果，极大地贬低了那个构建整个设想的、对该领域而言*真实的*、具体的和本质的概念的价值。我们需要的是能够成为独立类的东西，并且能将一系列属性作为一个整体附加到具体的关系上。因为这正是初衷。

而在这里，关联模型可以助我们一臂之力。借助它们，可以在杂志和读者之间建立方便、完全可访问的联系，并将关系本身表示为一个真正的对象：在此例中就是 `Subscription`（订阅）。

让我们将新版本的模式整合起来，但这次使用 `Subscription` 作为关联模型。假设我们已经有一个安装了旧版本模式的迁移，我们将创建以下迁移：

```
# ManyToManyWithAttributesOnTheRelationship/db/migrate/002_create_join_model_readership_schema.rb
def self.up
  drop_table :magazines_readers
  create_table :subscriptions do |t|
    t.column :reader_id, :integer
    t.column :magazine_id, :integer
    t.column :last_renewal_on, :date
    t.column :length_in_issues, :integer
  end
end
```

在新模式中，我们使用已存在的 `magazines` 和 `readers` 表，但关联表 `magazines_readers` 被一个名为 `subscriptions` 的新表所取代。

我们还需要生成 `Subscription` 模型，并修改所有三个模型以在它们之间建立相应的关联。此时，它们的外观如下：

```
# ManyToManyWithAttributesOnTheRelationship/app/models/subscription.rb
class Subscription < ActiveRecord::Base
  belongs_to :reader
  belongs_to :magazine
end
```

```
# ManyToManyWithAttributesOnTheRelationship/app/models/reader.rb
class Reader < ActiveRecord::Base
  has_many :subscriptions
  has_many :magazines, :through => :subscriptions
end
```

```
# ManyToManyWithAttributesOnTheRelationship/app/models/magazine.rb
class Magazine < ActiveRecord::Base
  has_many :subscriptions
  has_many :readers, :through => :subscriptions
end
```

`Subscription` 模型与 `Magazine` 和 `Reader` 都是“多对一”的关系，从而在 `Magazine` 和 `Reader` 之间创建了一个隐含的“多对多”关系。在这两个类中，都发生了某种奇妙的事情，尽管这在 Rails 1.0 中还不可能实现。

现在，我们可以通过声明 `has_many()` 来设定，杂志对象 `Magazine` 通过与之关联的订阅（`subscriptions`）拥有多个读者（`readers`）。这种关联既具有概念意义，也具有技术意义。让我们启动控制台看看这一切是如何工作的：

```
chad> ruby script/console
>> magazine = Magazine.create(:title => "Ruby Illustrated")
=> #<Magazine:0x26a3708 @errors=#<ActiveRecord::Errors:0x26a227c
@errors={},
...@attributes={"title"=>"Ruby Illustrated", "id"=>1}>
>> reader = Reader.create(:name => "Anthony Braxton")
=> #<Reader:0x26993c0 @errors=#<ActiveRecord::Errors:0x2697b74 @errors={},
...@attributes={"name"=>"Anthony Braxton", "id"=>1}>
>> subscription = Subscription.create(:last_renewal_on => Date.today,
    :length_in_issues => 6)
=> #<Subscription:0x26da3d4 @errors=#<ActiveRecord::Errors:0x26b6204
    ... "length_in_issues"=>6, "reader_id"=>nil, "magazine_id"=>nil}>
>> magazine.subscriptions << subscription
=> [#<Subscription:0x26da3d4 @errors=#<ActiveRecord::Errors:0x26b6204
...}>]
>> reader.subscriptions << subscription
=> [#<Subscription:0x26da3d4 @errors=#<ActiveRecord::Errors:0x26b6204
... "reader_id"=>1, "magazine_id"=>1>}]
>> subscription.save
=> true
```

到目前为止，这并没有什么新意。但现在，在建立这种关联之后，请看出现的可能性：

```
>> magazine.readers
=> [#<Reader:0x267cc20 @attributes={"name"=>"Anthony Braxton", "id"=>"1"}>]
>> reader.magazines
=> [#<Magazine:0x267aed4 @attributes={"title"=>"Ruby Illustrated", "id"=>"1"}>]
```

尽管我们从未显式地将读者与杂志关联起来，但这种关联是通过 `has_many()` 声明中的 `:through` 参数隐含的。Active Record 会悄然为我们生成连接表的 SQL `select` 语句。例如，调用 `reader.magazines` 会生成以下语句：

```sql
SELECT magazines.*
FROM subscriptions, magazines
WHERE (magazines.id = subscriptions.magazine_id AND
subscriptions.reader_id = 1)
```

当关系通过关联模型建立时，你可以像使用普通 `has_many` 声明一样，访问其中声明的所有内容¹。例如，如果我们需要一个简单的方法来访问订阅了半年的杂志读者，我们可以在 `Magazine` 模型中添加以下几行：

```
# ManyToManyWithAttributesOnTheRelationship/app/models/magazine.rb
class Magazine < ActiveRecord::Base
  has_many :subscriptions
  has_many :readers, :through => :subscriptions
  has_many :semiannual_subscribers,
           :through => :subscriptions,
           :source => :reader,
           :conditions => [ 'length_in_issues = 6' ]
end
```

现在我们可以访问拥有半年订阅的杂志读者了：

```
chad> ruby script/console
>> Magazine.find(1).semiannual_subscribers
=> [#<Reader:0x26ba05c @attributes={"name"=>"Anthony Braxton", "id"=>"1"}>]
```

¹ 唯一的例外是 `:class_name` 参数。当创建关联模型时，应使用 `:source` 参数代替，其值应包含所使用关联的名称，而不是类名。



### 处方编号 23. 多态关联 — `has_many :任意_模型`

#### 问题描述

当关联关系的两端都设定了具体的类时，Active Record 的 `has_many()` 和 `belongs_to()` 关联非常有效。例如，作者（Author）模型可以拥有多本图书（Books），图书馆（Library）模型也可以拥有多本图书（Books）。

但有时我们需要用一个表和模型来表示某种可能与多种类型对象关联的东西。例如，如何建模一个地址（Address），使其既能属于个人（Person）也能属于公司（Company）？显然，个人和公司都可以有一个或多个相关地址。然而，`has_many()` 关联依赖于外键，而这个外键必须能唯一标识关联的所有者。如果关联到多个所有者表，外键的唯一性就无法保证。例如，可能有一个 id 为 42 的个人，同时有一个 id 为 42 的公司。

#### 所需条件

-   Rails 1.1 或更高版本。

#### 解决方案

Rails 1.1 引入了多态关联。尽管名字听起来可能有些吓人，但其实没什么可担心的。多态关联允许将一个类型的对象关联到多种类型的对象。例如，如果为 `Address` 类的对象设置了多态关联，它就可以属于一个 Person，或一个 Company，或任何其他需要声明并使用该关联的模型。让我们通过一个典型的例子来实践一下。我们将创建一组简单的模型来表示个人、公司以及与之相关的地址。首先从以下 Active Record 迁移开始：

```ruby
class AddPeopleCompanyAndAddressTables < ActiveRecord::Migration
    def self.up
        create_table :people do |t|
            t.column :name, :string
        end

        create_table :companies do |t|
            t.column :name, :string
        end

        create_table :addresses do |t|
            t.column :street_address1, :string
            t.column :street_address2, :string
            t.column :city, :string
            t.column :state, :string
            t.column :country, :string
            t.column :postal_code, :string
            t.column :addressable_id, :integer
            t.column :addressable_type, :string
        end
    end

    def self.down
        drop_table :people
        drop_table :companies
        drop_table :addresses
    end
end
```

在 **addresses** 表中，你会立即注意到一些不寻常之处。首先，外键名称中既没有 **people_id** 也没有 **company_id**，这偏离了 Active Record 的常规约定。相反，这个键被命名为 **addressable_id**。我们还添加了一个名为 **addressable_type** 的列。我们打算如何使用这些列，一两分钟后就会明了。如果你还没看解释就已经猜到了，那值得称赞！

拥有数据库模式后，让我们使用生成器来创建模型。我们将为个人（**Person**）、公司（**Company**）和地址（**Address**）生成模型。然后，在 **Person** 和 **Company** 模型中，我们将添加 `has_many()` 声明，使其变为如下形式：

```ruby
class Person < ActiveRecord::Base
  has_many :addresses, :as => :addressable
end
```

```ruby
class Company < ActiveRecord::Base
  has_many :addresses, :as => :addressable
end
```

不难发现，两个模型中的 `has_many()` 调用是相同的。现在，让我们开始逐步理解 **addresses** 表的 **addressable** 列名的含义。`as` 参数是多态关联新实现的一部分，它告诉 Active Record，当前模型在此关联中的角色是作为地址的拥有者（**addressable**），而不是 **person** 或 **company**。这正是“多态”概念的核心所在。虽然这些模型作为个人和公司的表示而存在，但在它们与 **Address** 的关联上下文中，它们确实获得了某种拥有地址的形式。

下一步，我们将修改生成的 **Address** 模型，以声明它属于（`belongs_to()`）某个拥有地址的东西：

```ruby
class Address < ActiveRecord::Base
  belongs_to :addressable, :polymorphic => true
end
```

如果我们在 `belongs_to()` 声明中省略 `:polymorphic` 参数，Active Record 会认为 Addresses 属于 Addressable 类的对象，并像往常一样处理外键和查找。但是，由于我们在 `belongs_to()` 声明中包含了 `:polymorphic` 参数，Active Record “知道”查找需要同时基于外键和类型进行。`has_many()` 声明及其相应的 `:as` 参数也是如此。

要更好地理解其工作原理，最好亲自实践一下。让我们启动 Rails 控制台，让我们的模型工作起来：

```ruby
chad> ruby script/console
Loading development environment.
>> person = Person.create(:name => "Egon")
=> #<Person:0x22c2434 @new_record_before_save=true,
  @errors=#<ActiveRecord::Errors:0x2293a94 @errors={},
  @base=#<Person:0x22c2434 ...>>, @new_record=false,
  @attributes={"name"=>"Egon", "id"=>1}>
>> address = Address.create(:street_address1 =>
                           "Wiedner Hauptstrasse 27-29",
  :city => "Vienna", :country => "Austria", :postal_code => "091997")
=> #<Address:0x2289864 @errors=#<ActiveRecord::Errors:0x2285160 @errors={},
  @base=#<Address:0x2289864 ...>>,
  @new_record=false, @attributes={"city"=>"Vienna",
                                 "postal_code"=>"091997",
  "addressable_type"=>nil, "country"=>"Austria", "id"=>1,
  "addressable_id"=>nil,
  "street_address1"=>"Wiedner Hauptstrasse 27-29",
  "street_address2"=>nil, "state"=>nil}>
>> address.addressable = person
=> #<Person:0x22c2434 @new_record_before_save=true,
  @errors=#<ActiveRecord::Errors:0x2293a94
  @errors={}, @base=#<Person:0x22c2434 ...>>, @new_record=false,
  @attributes={"name"=>"Egon", "id"=>1}>
>> address.addressable_id
=> 1
>> address.addressable_type
=> "Person"
```

就是这样！将 `Person` 与 `Address` 关联起来会同时填充 `addressable_id` 和 `addressable_type` 两个字段。同样，将 `Company` 与 `Address` 关联也会产生类似的效果：

```ruby
>> company = Company.create(:name => "TCB, Inc.")
=> #<Company:0x2262df4 @new_record_before_save=true,
  @errors=#<ActiveRecord::Errors:0x2260194 @errors={},
  @base=#<Company:0x2262df4 ...>, @new_record=false,
  @attributes={"name"=>"TCB, Inc.", "id"=>1}>
>> address = Address.create(:street_address1 => "123 Main",
    :city => "Memphis", :country => "US", :postal_code => "38104")
=> #<Address:0x2256dc4 @errors=#<ActiveRecord::Errors:0x2255bb8
@errors={}, @base=#<Address:0x2256dc4 ...>,
@new_record=false, @attributes={"city"=>"Memphis",
"postal_code"=>"38104", "addressable_type"=>nil,
"country"=>"US", "id"=>3, "addressable_id"=>nil,
"street_address1"=>"123 Main",
"street_address2"=>nil, "state"=>nil}>
>> address.addressable = company
=> #<Company:0x2262df4 @new_record_before_save=true,
@errors=#<ActiveRecord::Errors:0x2260194 @errors={},
@base=#<Company:0x2262df4 ...>, @new_record=false,
@attributes={"name"=>"TCB, Inc.", "id"=>1}>
>> address.addressable_id
=> 1
>> address.addressable_type
=> "Company"
```

请注意，在两个例子中 `addressable_id` 的值都被设置为 1。如果关联没有声明为多态，调用 `Company.find(1).addresses` 将返回与 `Person.find(1).addresses` 相同（且错误）的列表，因为 Active Record 无法区分一号个人和一号公司。

相反，当调用 `Company.find(1).addresses` 时，将执行以下 SQL 语句：

```sql
SELECT *
    FROM addresses
WHERE (addresses.addressable_id = 1 AND
       addresses.addressable_type = 'Company')
```

#### 讨论

通过一些手动操作，在 Rails 1.0 中也能实现类似的效果。这需要手动管理 `addresses` 表的 `addressable_type` 字段。保存新关联时，必须设置 `addressable_type` 字段的值，并且在声明任何关联时，都需要设置包含所需 `addressable_type` 值查询的 `:conditions` 参数。例如，`Person` 模型中的 `has_many()` 声明应如下所示：

```ruby
has_many :addresses,
    :foreign_key => "addressable_id",
    :conditions => ["addressable_type = ?", "Person"]
```



### 食谱 24：为 Active Record 关联添加特殊行为

#### 问题

当使用 `has_many` 或 `has_and_belongs_to_many` 关联访问 Active Record 模型对象时，返回的是一个类数组对象，它提供了对关联对象的访问。通常情况下，这些关联提供的数组形式功能足以满足所有需求。

但有时，我们需要为这些关联添加某种特殊的行为模式。为关联添加特殊行为可以使代码更清晰、更具表现力。然而，由于这些关联是由 Rails 自动生成的，问题就来了：如何扩展它们的功能呢？显然，我们无法直接访问这些关联的类或对象来添加新功能。那么，该如何实现呢？

#### 解决方案

首先，让我们创建一个简单的演示模型。在这个例子中，我们将创建表示学生及其学校成绩的模型。为了创建相应的数据模式，我们将使用以下 Active Record 迁移：

```
AddingBehaviorToActiveRecordAssociations/db/migrate/001_add_students_tables.rb
class AddStudentsTables < ActiveRecord::Migration
  def self.up
    create_table :students do |t|
      t.column :name, :string
      t.column :graduating_year, :integer
    end

    create_table :grades do |t|
      t.column :student_id, :integer
      t.column :score, :integer # 四分制
      t.column :class, :string
    end
  end

  def self.down
    drop_table :students
    drop_table :grades
  end
end
```

接下来，我们将为这些表创建简单的 Active Record 模型。在 Student 类中，我们声明与 Grade 的“一对多”关系——`has_many()`。以下是这些模型的样子：

```
AddingBehaviorToActiveRecordAssociations/app/models/student.rb
class Student < ActiveRecord::Base
  has_many :grades
end
```

```
AddingBehaviorToActiveRecordAssociations/app/models/grade.rb
class Grade < ActiveRecord::Base
end
```

现在，我们有了一个可工作的模型，让我们创建几个对象：

```
chad> ruby script/console
>> me = Student.create(:name => "Chad", :graduating_year => 2006)
=> #<Student:0x26d18d8 @new_record=false, @attributes={"name"=>"Chad", "id"=>1, "graduating_year"=>2006}>
>> me.grades.create(:score => 1, :class => "Algebra")
=> #<Grade:0x269cb10 @new_record=false, @errors={}, @attributes={"score"=>1, "class"=>"Algebra", "student_id"=>1, "id"=>1}>
```

> （我数学从来就不好，成绩不及格——得分为1。）

如果你仔细研究了代码清单，你可能已经注意到一些有趣的事情。例如，`create()` 方法是从哪里来的？我好像不记得在 Array 类中见过 `create()` 方法的定义。也许这些关联根本不是返回数组。让我们来一探究竟：

```
>> me.grades.class
=> Array
>> Array.instance_methods.grep /create/
=> []
```

那么问题出在哪里呢？关联显示返回的是一个数组（Array），但 `create()` 方法又是从哪里来的呢？

Ruby 是一门非常动态的语言。当我遇到类似这样的“奇迹”时，我会在脑海里列出所有可能的实现方式，然后逐一排除。在这个例子中，我最初可能会假设，关联确实创建了一个 Array 类的实例，并且向这个实例添加了一个或多个独立的方法。

但是，在验证我的假设时，我查看了 Rails 的源代码，发现自己错了。实际上，调用 `grades()` 返回的是一个 `ActiveRecord::Associations::AssociationProxy` 的实例。它是模型代码与该模型关联的对象之间的代理。它伪装成你期望的类的对象（在本例中是 Array），并将方法调用转发给相应的模型专用对象。

那么，`create()` 方法是从哪里来的呢？它定义在关联本身中，并传递给 Grade 类以创建成绩。

一旦意识到对关联的访问实际上返回的是一个代理，就更容易理解如何为该关联添加特殊行为了。只需将该行为添加到代理中即可。由于每次访问关联都可能创建一个新的 AssociationProxy 实例，我们无法通过调用 `grades()` 并添加行为来直接操作关联。

Active Record 管理这些对象的创建和返回，因此要扩展代理对象，我们需要直接与 Active Record 交互。幸运的是，Active Record 提供了两种方式来进行这种交互。首先，我们可以在一个模块中定义额外的方法，然后用这个模块来扩展关联的代理。例如，我们可以创建一个模块，用于执行成绩的查询，包括选择低于平均分的成绩。这个模块可能如下所示：

```
AddingBehaviorToActiveRecordAssociations/lib/grade_finder.rb
module GradeFinder
  def below_average
    find(:all, :conditions => ['score < ?', 2])
  end
end
```

这个简单的扩展为 `grades()` 关联添加了 `below_average()` 方法，该方法将查找所有低于“C”（在四分制中对应2分）的成绩。然后，我们可以使用以下代码将这个模块包含到我们的模型中：

```
AddingBehaviorToActiveRecordAssociations/app/models/student.rb
require "grade_finder"
class Student < ActiveRecord::Base
  has_many :grades, :extend => GradeFinder
end
```

现在，新方法在我们的关联中变得可用：

```
chad> ruby script/console
>> Student.find(1).grades.below_average
=> [#<Grade:0x26aacc0 @attributes={"score"=>"1", "class"=>"Algebra", "student_id"=>"1", "id"=>"1"}>]
```

作为替代方案，我们也可以通过向 `has_many()` 声明传递一个代码块来直接定义这个方法：

```
AddingBehaviorToActiveRecordAssociations/app/models/student.rb
class Student < ActiveRecord::Base
  has_many :grades do
    def below_average
      find(:all, :conditions => ['score < ?', 2])
    end

    def foo
      raise self.inspect
    end
  end
end
```

这些关联代理可以访问所有通常在关联中定义的方法，特别是 `find()`、`count()` 和 `create()`。

#### 讨论

有趣的是，在其中一个扩展方法的定义范围内，特殊变量 `self` 引用的是关联的 Active Record 对象数组。这意味着我们可以通过索引访问数组元素，并对 `self` 执行任何可以应用于数组的操作。

### 小食谱 25：动态配置数据库

Rails 中使用的数据库配置文件 `config/database.yml` 是 YAML 格式的。但在它被交给 YAML 解析器之前，它会先经过 ERb 预处理。这意味着，就像视图模板一样，我们可以在这个文件中嵌入 Ruby 代码，从而利用这门语言的全部威力。

我曾经在一个由三名开发人员组成的团队中工作。我们都使用 Macintosh 电脑，所以我们的配置通常没什么不同。但有时，我们每个人都需要在 Linux 环境下进行开发，这时我们的配置就会发生变化。令人烦恼的是，我们所有的 `database.yml` 文件都需要指定不同的 MySQL 套接字文件。如果其中一个人进行了本地更改并意外保存了它，另一个人在更新时就会遇到错误信息。

因此，我们现在在 `database.yml` 文件中使用 ERb，它会在我们所有计算机上所有可能的位置搜索 MySQL 套接字文件，并选择实际存在的那个位置：

```
DynamicDatabaseConfiguration/config/database.yml
development:
  adapter: mysql
  database: DynamicDatabaseConfiguration_development
  username: root
  password:
  socket: <%= ["/tmp/mysqld.sock",
               "/tmp/mysql.sock",
               "/var/run/mysqld/mysqld.sock",
               "/var/run/mysql/mysql.sock"
              ].detect { |f| File.exist? f } %>
```



### 食谱第26号：在Rails之外使用Active Record

Rails的工作环境配置得相当出色。其出色程度之高，以至于我们很少需要（或根本不需要）去关心Rails子系统的初始化过程。

从实践角度看，甚至很难想象Active Record能够脱离Rails应用程序的上下文来使用。然而，这不仅是可行的，而且实现起来相当简单。

下面这个场景展示了如何使用Active Record连接数据库并查找未处理的订单。随后，程序会调用外部程序，将这些订单发送给一个运行中的通用计算系统进行处理。

```ruby
# UseActiveRecordOutsideOfRails/process_orders_nightly.rb

require 'active_record'
ActiveRecord::Base.establish_connection(
    :adapter => "mysql",
    :host => "localhost",
    :username => "nightlybatch",
    :password => "secret",
    :database => "web_orders"
)
class Order < ActiveRecord::Base
end

ActiveRecord::Base.logger = Logger.new(STDOUT)
Order.find(:all).each do |o|
    puts "Processing order number #{o.id}"
    "./sendorder -c #{o.customer_id} \\
        -p #{o.product_id} \\
        -q #{o.quantity}"
end
```

这仅仅是利用ERb为`database.yml`文件添加合理行为的众多示例之一。如果深入思考，可以找到其他节省时间、避免动态数据库配置带来麻烦的方法。

如果你工作在包含某些非Rails应用程序的环境中，这样一个简单的场景可能会非常有用。有了它，你就不必为了使用Active Record而创建单独的环境，也不必为了运行最简单的任务而启动完整的Rails应用程序或整个Rails环境。

### 食谱第27号：对模型数据执行计算

#### 致谢

我衷心感谢瑞克·奥尔森（Rick Olson）对开发此食谱的帮助，以及他为Active Record创建的计算代码。

#### 问题

我们希望使用存储在数据库中的数据来执行计算。同时，我们不愿意退回到使用SQL，但数据集过于庞大，无法在Ruby中选择所有数据并执行计算。

#### 材料

- Rails 1.1或更高版本。

#### 解决方案

你需要Rails 1.1中引入的`ActiveRecord::Calculations`模块。它包含了在数据库内部执行应用任务所需的SQL代码，并提供了一个非常便捷的接口，任何使用过Active Record的人都会感到熟悉。

`ActiveRecord::Calculations`模块在模型级别为你提供了用于查询总数量、总和、平均值、最大值和最小值的方法。例如，如果在你的系统中需要确定年龄大于21岁的人数，可以使用以下命令：

```ruby
>> Person.count("age > 21")
=> 23
```

在Active Record内部，它会生成类似这样的SQL：

```sql
SELECT count(*) AS count_all FROM people WHERE (age > 21)
```

要确定你系统中所有记录在案的人的平均年龄、最大年龄和最小年龄，你可以使用以下命令：

```ruby
>> Person.average(:age)
=> 26.1765
>> Person.minimum(:age)
=> 1
>> Person.maximum(:age)
=> 42
```

由于`ActiveRecord::Calculations`使用的代码与`find()`方法非常相似，因此它们提供了类似的接口。例如，可以传递与`find()`方法中使用的完全相同的`:conditions`参数。以下代码计算所有名字中包含字母“T”的人的平均年龄：

```ruby
>> Person.average(:age, :conditions => ["name like ?", '%T%'])
=> 20.6
```

你还可以根据模型属性对计算进行分组。例如，要计算每日自愿慈善捐款的总和，可以使用以下命令：

```ruby
>> Donation.sum(:amount, :group => :created_at)
=> [[Sun Mar 26 18:48:43 MST 2006, 3053], [Mon Mar 27 18:48:43 MST 2006, 1597], [Tue Mar 28 18:48:43 MST 2006, 3809], ....等。
```

在`:group`参数中，你也可以使用SQL函数。要执行相同操作，但按年份进行分组，可以使用以下命令：

```ruby
>> Donation.sum(:amount, :group => 'YEAR(created_at)')
=> [[2005, 450243], [2006, 23503]]
```

如果希望代码不依赖于特定的数据库类型，则应避免在`:group`参数中使用SQL，因为并非所有数据库都支持相同的函数。

你还可以按关联进行分组。如果你有一个带有评分系统的网络日志，并且想要获取系统中每篇文章的平均评分，可以这样做：

```ruby
>> Rating.average(:value,
:group => :post).collect{|post, rating| [post.title, rating]}
=> [["Increase your life time earnings chadfowler", 3.6667],
["All m3mory enhancers on one portal!", 0.6667],
["300 free welcome bonus!", 4.0], ["A Free ...等。
```

按关联进行分组会返回一个有序哈希（`OrderedHash`），其中键是被处理的整个关联对象。因此，如果你想获取特定文章的平均评分，并考虑所有现有文章，可以使用以下命令：

```ruby
>> Rating.average(:value, :group => :post)[Post.find(2)]
=> 0.6667
```

最后，如果你需要在特定范围内执行计算，可以使用在Active Record其他地方同样有效的技巧。例如，要获取某个特定人的文章的平均评分，可以使用以下命令：

```ruby
>> Person.find_by_name("Adam").ratings.average(:value)
=> 2.0
```

### 食谱第28号：通过设置作用域消除Active Record代码中的重复片段

通常需要根据某些指示来限制应用程序的大多数或所有查询范围。例如，你可能有一组用户在一个账户下共享某些文档。或者，你希望允许用户访问工作任务列表，但不显示他未参与创建的列表。

你可以在所有`find()`方法调用中加入条件参数——`:conditions`——并且总是在`create()`方法调用中插入该参数。这会导致大量重复，并且使代码变得不那么可靠（甚至可以说丑陋）。

Active Record提供了一系列工具来帮助你在类似情况下消除代码重复。首先使用`with_scope()`方法是个不错的主意。让我们看一个例子。假设你正在创建一个用户管理页面，注册的所有者可以在该页面上管理其组内的用户。最好让他们只能查看或创建自己范围内的用户记录。

```ruby
User.with_scope(
    :find => {:conditions => ["account_id = ?" , current_account()]},
    :create => {:account_id => current_account()}) do
      @users = User.find(:all)
      @new_user = User.create(:name => "Jerry" )
end
```

`with_scope()`方法在其所属的代码块内设定数据库操作的范围。如果`current_account()`方法返回当前注册用户的账户编号，那么该代码块内的任何`User`调用都会自动受到限制。将此操作放入一个“之前”过滤器中，使用`before_filter()`方法，你不仅能得到一个结构良好的程序代码基础，还能降低**忘记**限制数据库查询范围的风险（否则用户可能会看到不属于其账户的其他用户记录，这是绝对不能允许的！）。

另一个足够可靠地限制应用范围的技巧是使用`find()`方法基于关联来查找对象。例如，如果只需要选择属于特定账户的用户，而不是使用以下代码：

```ruby
User.find(:all, :conditions => ['account_id = ? AND name = ?' ,
current_account, "Chad" ])
```



### 配方29：使用宏定义`composed_of()`为同构结构存储的数据赋予意义

#### 问题

有时，虽然明白同构的表结构更适合存储简单数据，但仍希望在Ruby代码中获得扩展的、面向对象的数据表示。那么，能否从简单数据创建出逻辑严谨的对象呢？

#### 解决方案

Active Record长期以来一直附带一个相当强大却鲜有人赏识的宏定义——`composed_of()`。其标准语法如下：

```ruby
class SomeModel < ActiveRecord::Base
    composed_of :some_attribute,
        :class_name => 'SomeSpecialClass',
        :mapping => [%w(model_attribute_name special_class_attribute)]
end
```

问题在于，这段代码读起来像是：“某个模型由某个属性组成”。这里的宏定义`composed_of()`的真正意图完全未被理解。实际上，它应该解读为：“添加一个属于模型的属性，并使用一个特殊的类来表示模型属性名对应的字段。”

假设我们管理着学生的记录，并想利用每个学生的学习时间线来判断他们是否符合学术要求，以及是否能参加学校赞助的各种课外活动。例如，可以说学生要加入数学俱乐部，必须以不低于B的成绩完成代数第二部分的课程。

对于每个完成课程的学生记录，我们存储他们对该课程掌握程度的字母等级。这些等级可以是A到F，并可能带有“+”或“-”的调整符号，例如B+。我们在数据库中以字符串形式存储字母等级。

这正是可以利用`composed_of()`创建表示的地方。我们的内部字段本身没有特定的作用，它只是一个字段，不具备特殊的评分行为。但我们必须确保A-的等级高于F，且忽略字母的大小写。

以下是`CourseRecord`类的相关代码：

```ruby
# MakeDumbDataSmart/app/models/course_record.rb
class CourseRecord < ActiveRecord::Base
  composed_of :grade,
             :class_name => 'Grade',
             :mapping => [%w(letter_grade letter_grade)]
end
```

`CourseRecord`模型有一个名为`letter_grade`的表属性，它将被映射到同名的`Grade`类的字段，通过`CourseRecord`类的`grade()`属性可以访问该类。`Grade`类的名称遵循与模型和控制器名称转换为对应源文件名相同的命名约定¹。假定`composed_of()`宏定义可以通过将每个映射值传递给其构造函数来为生成的类赋值。因此，我们可以确信`Grade`类接受单一属性。它目前看起来是这样的：

```ruby
# MakeDumbDataSmart/app/models/grade.rb
class Grade
  include Comparable
  attr_accessor :letter_grade
  SORT_ORDER = ["f", "d", "c", "b", "a"].inject({}) { |h, letter|
    h.update "#{letter}-" => h.size
    h.update letter => h.size
    h.update "#{letter}+" => h.size
  }
  def initialize(letter_grade)
    @letter_grade = letter_grade
  end
  def <=>(other)
    SORT_ORDER[letter_grade.downcase] <=>
    SORT_ORDER[other.letter_grade.downcase]
  end
end
```

我们定义了`<=>`方法并包含了`Comparable`模块，这是任何需要进行比较功能的Ruby类所必需的。`<=>`方法返回1、0或-1中的一个值，具体取决于接收对象在语义上是大于、等于还是小于提供的属性。哈希`SORT_ORDER`定义了排序顺序，包括加号和减号。

让我们启动控制台，看看这一切是如何工作的：

```ruby
chad> ruby script/console
>> grade = CourseRecord.find(:first).grade
=> #<Grade:0x2241618 @letter_grade="a">
>> grade > Grade.new("a-")
=> true
>> grade > Grade.new("a+")
=> false
```

在`composed_of()`场景中创建的值对象应被视为不可变的。你可以在任何地方修改它们，但值永远不会被保存：

```ruby
>> course = CourseRecord.find(:first)
=> #<CourseRecord:0x2237514
      @attributes={"student_id"=>..."letter_grade"=>"a"...}>
>> course.grade
=> #<Grade:0x22364c0 @letter_grade="a">
>> course.grade.letter_grade = "f"
=> "f"
>> course.save
=> true
>> course = CourseRecord.find(:first)
=> #<CourseRecord:0x222e900
      @attributes={"student_id"=>..."letter_grade"=>"a"...}>
```

要实际更改存储在数据库中的值，需要创建一个新的`Grade`对象并将其赋给`CourseRecord`类：

```ruby
>> course.grade = Grade.new("f")
=> #<Grade:0x222c54c @letter_grade="f">
>> course.save
=> true
>> course = CourseRecord.find(:first)
=> #<CourseRecord:0x2226d90
      @attributes={"student_id"=>..."letter_grade"=>"f"...}>
```

#### 讨论

`composed_of()`宏定义也可以用于为同构结构提供有序表示。如果出于某些考虑需要将结构化数据（例如地址）与拥有这些数据的对象存储在同一张表中，则可以将多个字段映射到一个统一的对象中。例如：

```ruby
class Person < ActiveRecord::Base
    composed_of :address, :mapping => [ %w(address_street street),
                                        %w(address_city city),
                                        %w(address_state state),
                                        %w(address_country country) ]
end
```

`people`表的`address_street`、`address_city`、`address_state`和`address_country`字段将被映射到`Address`类中，使你能够像处理真正的对象一样处理地址，即使它们在数据库中是以无序属性的形式存储的。

### 配方30：在迁移中安全使用模型

我感谢蒂姆·卢卡斯（Tim Lucas）为此配方提供的代码。

Active Record迁移的妙处在于它们提供了数据库模式持续发展的可能性。以前无法无痛地重命名、添加或删除列的地方，迁移大大简化了任务。

但这种灵活性伴随着不断增长的可能性，即添加、删除和重命名表及列的欲望，会演变为对模型进行同样操作的欲望和需求。这可能导致一系列问题。由于在迁移过程中有时需要操作数据，因此很容易诱使人们在迁移本身中使用Active Record模型。毕竟，与使用纯SQL相比，使用Active Record通常更轻松一些，且使用的词汇更少。

但如果模型需要重命名怎么办？之前进行的迁移将停止工作，因为文件系统（甚至源代码管理工具）没有内置与迁移兼容的版本管理系统。之前进行的迁移将依赖于已被删除或移动的模型。

那么解决方案是什么呢？在迁移本身中定义你的模型（即使它们已经在它们通常所在的位置存在）。例如：

```ruby
class AddPositionToProducts < ActiveRecord::Migration
  class Product < ActiveRecord::Base; end
  class SoftwareProduct < Product; end
  class CourseProduct < Product; end
  def self.up
    add_column :products, :position, :integer
    Product.reset_column_information

    # 设置列表中的初始顺序
    SoftwareProduct.find(:all).each_with_index {|p, i|
      p.position = i; p.save! }
    CourseProduct.find(:all).each_with_index {|p, i| p.position = i;
      p.save! }
  end
end
```

¹ 命名约定可以通过向每个`composed_of()`方法传递`:class_name`参数来忽略。



def self.down
    remove_column :products, :position
end
end
```

该迁移将始终有效，与文件系统中存在的模型无关。请注意，模型是在迁移类内部定义的。这一点很重要，因为它们通过命名空间进行隔离，以防在其他迁移中需要使用不同版本的模型类。例如，Product 类实际上是 AddPositionToProducts::Product 类。这确保了模型在迁移中的唯一性。

## 第 3 章

## 与控制器相关的配方

### 配方编号 31. 用户识别

#### 致谢

感谢读者汤姆·默特尔（Tom Moertel）提供的建议以及本配方中使用的噪声生成代码。

#### 问题

正在开发的应用程序中有一个独立的功能领域，支持管理功能。这可能是一个简单的网络游戏，具有允许添加问题及其答案的界面。自然地，你不想让答案对所有玩家都可访问，因此你希望通过用户名和密码系统来保护管理界面。

#### 解决方案

尽管我们手头有多个外部模块和生成器形式的识别库，但使用 Rails 本身进行简单的识别是如此简单，以至于通常不值得为此任务引入依赖于第三方开发人员附加组件的额外负担。快速创建的新用户模型与来自 Action Controller 武器库的 `before_filter`（前置过滤器）相结合，其吸引力在于，只需几分钟即可获得受登录系统保护的操作。

为避免复杂化，最好将所有需要受限访问的功能放在一个单独的控制器中。让我们假设我们有一个名为 AdminController 的控制器，我们希望使用用户名和密码系统来保护其中的所有操作。

首先，我们将创建一个包含与识别相关信息的模型。为此，我们将生成一个 Active Record 迁移，用于创建一个简单的表。要创建此迁移的空结构，请从应用程序的根目录运行生成脚本。

（如果您使用的是 Rails 1.1 或更高版本，在创建 User 模型时会自动创建迁移，并将其命名为 001_add_user_table.rb。）

```
chad> ruby script/generate migration add_user_table
```

然后我们将用所需内容填充迁移：

**Authentication/db/migrate/001_add_user_table.rb**

```ruby
class AddUserTable < ActiveRecord::Migration
  def self.up
    create_table :users do |t|
      t.column "username", :string
      t.column "password_salt", :string
      t.column "password_hash", :string
    end
  end

  def self.down
    drop_table :users
  end
end
```

数据模式并不复杂。用户拥有用户名、哈希密码和噪声，正如您很快将了解到的，这将有助于我们生成哈希密码。现在我们将使用迁移并创建数据库表，应用以下命令：

```
chad> rake migrate
```

接下来，我们需要一个支持刚刚创建的表的 Active Record 模型。我们也可以生成它¹：

```
chad> ruby script/generate model User
```

现在，我们将向 User 模型添加与识别相关的代码。文件 user.rb 的内容应如下所示：

**Authentication/app/models/user.rb**

```ruby
require 'digest/sha2'
class User < ActiveRecord::Base
  def password=(pass)
    salt = [Array.new(6){rand(256).chr}.join].pack("m").chomp
    self.password_salt, self.password_hash =
      salt, Digest::SHA256.hexdigest(pass + salt)
  end
end
```

¹ 请注意，在 Rails 1.1 或更高版本中，生成模型会自动创建用于相应表的迁移。如果您使用的是 Rails 1.1 或更高版本，则应在本配方中使用的任何模型生成命令后添加 `--skip-migration` 后缀，或者直接使用随模型一起创建的迁移。

## 第 3 章 · 与控制器相关的配方 112 页

由于在数据库中存储明文密码是不可取的，我们将使用 Ruby 中现有的 SHA2 库来创建可存储的哈希版本的明文密码。实际上，密码本身并不存储在数据库中。我们只存储一个可以从明文密码可重现地生成的字符串。噪声字符串也被添加到密码的预哈希中，大大增加了攻击者破解密码的难度。因此，数据库中存储的是噪声字符串和哈希密码。在用户识别时，我们通过用户名查找用户，然后对噪声和提供的密码进行哈希处理，并将结果与存储的哈希密码进行比较。

现在，我们有了支持用户对象（User）的数据模型，我们需要创建用户本身。该模型并不复杂，因此我们可以轻松地创建一个具有管理员权限的用户数据输入表单（可能由同一个新的 AdminController 控制），甚至使用简单的临时创建方法。但这次，我们将直接使用 Rails 控制台创建用户：

```
chad> ruby script/console
Loading development environment.
>> chad = User.create(:username => "chad")
=> #<User:0x2416350
    @errors=#<ActiveRecord::Errors:0x241598c...@new_record=false>
>> chad.password = "secret"
=> "secret"
>> chad.password_hash
=> "fa56838174d3aef09623ea003cb5ee468aa1b0aa68a403bd975be84dd999e76c"
>> chad.password_salt
=> "luBKiKLa"
>> chad.save
=> true
```

现在，我们有了用于识别登录的用户，就可以修改 AdminController 以在执行任何操作之前要求识别。我们可以通过应用 Action Controller 中包含的 `before_filter`（前置过滤器）来实现。让我们在 AdminController 类定义的开头添加以下代码片段：

**Authentication/app/controllers/admin_controller.rb**

```ruby
before_filter :check_authentication

def check_authentication
    unless session[:user]
        session[:intended_action] = action_name
        session[:intended_controller] = controller_name
        redirect_to :action => "signin"
    end
end
```

通过这种方式，我们告诉 Rails 在启动此控制器的任何操作之前，需要执行识别方法 `check_authentication()`，该方法检查 session 对象中是否存在用户标识符。如果用户未注册（因此未通过识别），应用程序将将其重定向到 `signin` 操作，该操作将获取其用户名和密码。您很快将看到，保存 `session[:intended_action]` 和 `session[:intended_controller]` 允许我们跟踪用户在识别之前试图执行的操作，因此我们可以在验证权限后出于礼貌将其引导至其请求的路由。这对于支持书签功能尤其重要。

在当前代码状态下，我们仍有一个问题需要解决。`check_authentication()` 方法将我们重定向到 `signin` 操作，而该操作又将再次触发控制器中现有的 `before_filter`，使我们陷入循环。要避免陷入无限循环，需要修改 `before_filter` 的调用，将与识别相关的操作排除在识别检查之外：

```ruby
before_filter :check_authentication, :except => [:signin]
```

现在，对 `signin` 操作的访问将始终是开放的。
`signin` 操作将负责显示登录表单以及基于从该表单发送的数据的实际识别过程。用于收集用户凭据数据的 HTML 表单放置在文件 `app/views/admin/signin.rhtml` 中：

```html
<html>
  <head>
    <title>管理访问注册</title>
  </head>
  <body>
    <%= start_form_tag :action => "signin" %>
      <label for="username">用户名：</label>
      <%= text_field_tag "username" %><br />
      <label for="password">密码：</label>
      <%= password_field_tag "password" %><br />
      <%= submit_tag "登录" %>
    <%= end_form_tag %>
  </body>
</html>
```

然后用户通过 `signin` 操作提供其用户名和密码，该操作通过 `User` 模型将其与数据库数据进行核对：

```ruby
def signin
  if request.post?
    user = User.find(:first, :conditions => ['username = ?',
        params[:username]])
    if user.blank? ||
           Digest::SHA256.hexdigest(params[:password] +
           user.password_salt) != user.password_hash
```



```markdown
raise "用户名或密码无效 "
end
session[:user] = user.id
redirect_to :action => session[:intended_action],
:controller => session[:intended_controller]
end
end
```

该操作中包含的 SQL 和 SHA2 代码更多地属于模型层的实现，在那里它会显得更加合适，因此我们可以将其移至 User 模型。同时，我们还将添加一个验证，确保只有唯一一个用户拥有该名称：

## Authentication/app/models/user.rb

```ruby
require 'digest/sha2'
class User < ActiveRecord::Base
validates_uniqueness_of :username

def self.authenticate(username, password)
user = User.find(:first, :conditions => ['username = ?' , username])
if user.blank? ||
Digest::SHA256.hexdigest(password + user.password_salt) != user.password_hash
raise "Username or password invalid"
end
user
end
end
```

现在，`signin` 操作可以简化了：

```ruby
def signin
if request.post?
session[:user] = User.authenticate(params[:username],
params[:password]).id
redirect_to :action => session[:intended_action],
:controller => session[:intended_controller]
end
end
```

最后，为了给成果撒上一点糖霜（锦上添花），我们将添加从认证区域退出的功能。`signout` 操作只需从会话中删除用户标识，并将用户重定向到应用程序的主页。AdminController 控制器将呈现如下最终形态：

```ruby
class AdminController < ApplicationController
before_filter :check_authentication, :except => [:signin]

def check_authentication
unless session[:user]
session[:intended_action] = action_name
session[:intended_controller] = controller_name
redirect_to :action => "signin"
end
end

def signin
session[:user] = User.authenticate(params[:username],
params[:password]).id
redirect_to :action => session[:intended_action],
:controller => session[:intended_controller]
end

def signout
session[:user] = nil
redirect_to home_url
end
# ...然后放置与应用程序本身相关的操作。
end
```

请注意，`home_url()` 是对一个假定路由的引用，您需要自行配置它。要了解如何配置，请阅读**食谱 36，“创建有意义且美观的 URL”**。
如果认证需要应用于多个控制器呢？这很简单：将所有认证代码（包括过滤器的定义）移至 ApplicationController 类。由于我们所有的控制器默认都自动继承自 ApplicationController，因此它们都将继承其中定义的过滤器和方法。

#### 讨论

如果需要在用户对象中存储更多关于用户的信息，可能会有人想将整个 User 对象放入会话数据中。当然，最好不要这样做，因为您不可避免地会陷入调试应用程序的无用工作中，奇怪为什么您修改的用户信息没有任何反映，直到您意识到您查看的是从会话数据中获取的静态信息副本。
另一方面，有时根本不需要用户对象或模型。如果您不需要跟踪究竟是谁登录了您的应用程序，那么简单密码就足够了。例如，尽管一些互联网博客支持多位作者并可能显示某篇文章的作者署名，但许多博客并不这样做。对于这样的系统，简单的发布权限保护就足够了，为此目的，使用一个简单的密码（即使是硬编码的）是完全可行的，这将节省您的时间。

关于此方法有一点需要提醒：即使我们将用户重定向回最初请求的操作，该操作在认证前传递的所有参数都将丢失。使用这个模式时，我们习惯于将请求的操作和控制器保存下来。那么，如何保存请求的参数，以便在以后一起传递呢？

**另请参阅** 如果您需要更细粒度的访问控制，请参阅下一个食谱。

### 食谱 32. 按角色对用户进行授权

#### 问题

应用程序的不同部分应该根据用户是谁及其扮演的角色，对不同的人开放。例如，您可以创建一个在线公共食谱簿，其中一些员工有权在数据库中添加和编辑食谱。这些用户比那些只有账户只能发表评论的用户拥有更多权限，但比您和少数拥有网站管理员权限的助手拥有更少权限。管理员界面应允许您向其他用户授予权限，并改变用户对整个网站的体验。

#### 原料

-   食谱 31，“用户认证”，完整内容。

#### 解决方案

本食谱假设应用程序中已经安装了用户认证系统，类似于食谱 31，“用户认证”中讨论的那个。如果您的认证系统与本书中描述的有所不同，也没关系。本质上，该系统只需要两样东西：某种在会话中标识用户的方法，以及一个表示用户对象的 Active Record 模型。在本食谱中，它们将分别由 `session[:user]`（其中用户标识以数字形式存储）和 `User` 承担。

我们的角色授权方案的主要组成部分是用户、角色和权限。用户可以扮演多个角色。每个角色被授予零个或多个权限。假设我们已经有了 User 模型，让我们从生成代表角色和权限的模型开始：

```bash
chad> ruby script/generate model Role
chad> ruby script/generate model Right
```

然后，我们将建立用户、角色和权限之间的关系，即 User、Role 和 Right 之间的关系：

```ruby
class User < ActiveRecord::Base
  has_and_belongs_to_many :roles
  # 其余部分省略，以免分散注意力
end

class Role < ActiveRecord::Base
  has_and_belongs_to_many :users
  has_and_belongs_to_many :rights
end

class Right < ActiveRecord::Base
  has_and_belongs_to_many :roles
end
```

到目前为止，这还没有什么不寻常之处。由 User 对象表示的用户拥有由 Role 对象表示的角色，这些角色为他们提供了相应的、由 Right 对象表示的权限。现在，我们将通过生成支撑这些模型的数据库表来具体说明 Role 和 Right 是什么。（如果您使用的是 Rails 1.1 或更高版本，迁移将在创建模型时自动生成。您可以在名为 `nnn_add_role.rb` 和 `nnn_add_right.rb` 的文件中找到它们。）

```bash
chad> ruby script/generate migration add_roles_and_rights_tables
```

然后，我们将编辑生成的迁移文件，使其呈现如下形式：

```ruby
class AddRolesAndRightsTables < ActiveRecord::Migration
  def self.up
    create_table :roles_users, :id => false do |t|
      t.column "role_id" , :integer
      t.column "user_id" , :integer
    end

    create_table :roles do |t|
      t.column "name" , :string
    end

    create_table :rights_roles, :id => false do |t|
      t.column "right_id" , :integer
      t.column "role_id" , :integer
    end

    create_table :rights do |t|
      t.column "name" , :string
      t.column "controller" , :string
      t.column "action", :string
    end
  end

  def self.down
    drop_table :roles_users
    drop_table :roles
    drop_table :rights
    drop_table :rights_roles
  end
end
```

在定义 `roles_users` 和 `rights_roles` 表时使用了 `:id => false` 设置，告知 Rails 这些是引用表，无需生成标识符字段（id）。`roles` 表用作用户及其权限之间的连接表，因此它只包含自动生成的 `id` 字段和名称字段 `name`。

我们的角色授权方案数据模型中最值得注意的部分是 `rights` 表。权限模型（Right）表示用户可以执行的某些操作，而在 Rails 世界中，一切都是通过控制器及其包含的操作来完成的。因此，对于我们的模型，我们打算用控制器和操作来表达权限，通过这些控制器和操作来执行授予用户权限（Right）的操作。以互联网食谱为例，可以创建一个名为 `CreateRecipe` 的 Right 对象，其中 `controller` 属性值为 `recipe`，`action` 属性值为 `create`。

然后，Right 对象可以被授予一个或多个 Role 对象，这些 Role 被允许创建食谱。例如，可能有一批扮演 Author（作者）角色的用户。稍后我们将讨论更典型的例子。

在迁移用于创建数据库表之后，我们就可以将这个新模型投入使用了。这意味着配置我们的控制器，只允许用户访问那些被授予了权限的操作。与认证食谱一样，我们将通过使用 `before_filter` 来实现这一点。结合认证和授权食谱的代码，ApplicationController 将呈现如下形式：

```ruby
class ApplicationController < ActionController::Base
  layout 'standard'
  before_filter :check_authentication,
                :check_authorization,
                :except => [:signin_form, :signin]

  def check_authentication
    unless session[:user]
      session[:intended_action] = action_name
      redirect_to :controller => "admin", :action => "signin_form"
      return false
    end
  end

  def check_authorization
    # 授权检查（代码继续）
  end
end
```

#### 讨论

本配方展示了创建更复杂授权方案的简单起点。基于控制器和操作名称的权限无法保护数据库中特定模型实例免受未授权访问。本配方为满足更复杂需求提供了不错的基础，您还可以探索第三方开发者提供的选项，例如布鲁斯·佩伦斯（Bruce Perens）开发的ModelSecurity<sup>1</sup>，该方案将授权提升到如此高的粒度级别，允许对Active Record模型的各个操作设置权限。

新方法`check_authorization()`从会话数据（session）中获取用户对象User，并在其角色中查找与当前控制器和操作名称匹配的权限（Right）。如果未找到相应权限，则将消息放入flash并重定向到浏览器来源页面（如果存在）或应用程序的主非受保护页面（配方#36“创建有意义的（且吸引人的）URL”）。我们可以通过在标准应用程序布局中添加以下代码片段来在屏幕上显示此类错误消息：

```ruby
def check_authorization
    user = User.find(session[:user])
    unless user.roles.detect{|role|
        role.rights.detect{|right|
            right.action == action_name && right.controller ==
            self.class.controller_path
        }
    }
    flash[:notice] = "您无权查看请求的页面"
    request.env["HTTP_REFERER" ] ? (redirect_to :back) :
    (redirect_to home_url)
    return false
    end
end
```

```erb
<% if flash[:notice] %>
    <div class="errors" >
        <%= flash[:notice] %>
    </div>
<% end %>
```

```ruby
class HomeController < ApplicationController
    skip_before_filter :check_authentication, :check_authorization
    def index
        render :text => "无需授权和任何权限的页面"
    end
end
```

请注意，过滤器中使用的方法在未成功完成时会返回`false`。此行为对于停止过滤器链中的进一步处理是必要的。例如，如果在方法`check_authentication()`中不包含`return false`，则即使用户未在会话数据中找到，方法`check_authorization()`也会执行。

最后，在设置所有这些过滤器之后，我们就可以测试新的授权方案了！到目前为止，我们尚未向系统中添加任何角色或权限，因此我们曾经全能的用户将无法访问除应用程序主页和身份验证表单之外的任何内容。在真实应用程序中，您将需要创建一个管理界面来管理权限和角色。但在我们的这个小配方中，我们将手动添加它们。

```ruby
chad> ruby script/console
Loading development environment.
>> user = User.find_by_username("chad")
=> #<User:0x230ed5c @attributes={"username"=>"chad", "id"=>"5",
    "password"=>"2034f6e32958647fdff75d265b455ebf"}>
>> role = Role.create :name => "配方作者"
=> #<Role:0x230bc88 @errors=#<ActiveRecord::Errors:0x230903c @errors={},
    @base=#<Role:0x230bc88 ...>>, @new_record=false,
    @new_record_before_save=false,
    @attributes={"name"=>"配方作者", "id"=>2}>
>> user.roles << role
=> [#<Role:0x230bc88 @errors=#<ActiveRecord::Errors:0x230903c @errors={},
    @base=#<Role:0x230bc88 ...>>, @new_record=false,
    @new_record_before_save=false,
    @attributes={"name"=>"配方作者", "id"=>2}>]
>> user.save
=> true
>> right = Right.create :name => "创建配方",
                       :controller => "recipe", :action => "create"
=> #<Right:0x22f53ac @errors=#<ActiveRecord::Errors:0x22f1d88 @errors={},
    @base=#<Right:0x22f53ac ...>>, @new_record=false,
    @new_record_before_save=false, @attributes={"name"=>"创建配方",
    "action"=>"create", "id"=>2, "controller"=>"recipe"}>
>> role.rights << right
=> [#<Right:0x22f53ac @errors=#<ActiveRecord::Errors:0x22f1d88 @errors={},
    @base=#<Right:0x22f53ac ...>>, @new_record=false,
    @new_record_before_save=false, @attributes={"name"=>"创建配方",
    "action"=>"create", "id"=>2, "controller"=>"recipe"}>]
>> role.save
=> true
```

我们创建了一个名为“配方作者”（Recipe Author）的角色，并将其分配给名为chad的用户。然后，我们创建了一个名为“创建配方”（Create Recipes）的权限，并将其添加到新创建角色的权限列表中。由于创建配方的权限（Create Recipes）提供了对`recipe`控制器`create`操作的访问，用户chad现在可以访问该操作。

### 配方#33. 通过次要操作简化控制器

感谢马塞洛·莫利纳·朱尔（Marcel Molina, Jr.）提供本配方中使用的代码示例。

开始学习Rails时，您从每个请求执行一个操作的原则开始。对于每次点击或表单提交，控制器中都有一个操作等待该事件的发生以进行响应。

但有时每个请求一个操作的约定变得多余，并导致代码复杂化。

例如，当您创建编辑或创建新Active Record模型实例的代码时，它必须包含表单请求和表单数据提交的请求。结果可能出现四个独立的操作：新对象的表单、创建新对象、对象编辑表单和更新对象。最终，您将拥有一整套命名模糊的操作，例如`edit()`、`create()`、`new()`和`update()`，在一段时间后查看代码时可能会混淆。

事实证明，所有这些请求都可以由同一个操作处理<sup>2</sup>：

```ruby
def edit
    @recipe = Recipe.find_by_id(params[:id]) || Recipe.new
    if request.post?
        @recipe.attributes = params[:recipe]
        redirect_to :main_url and return if @recipe.save
    end
end
```

这样我们避免了重复并大大简化了代码。

<sup>1</sup> http://perens.com/FreeSoftware/ModelSecurity/.

<sup>2</sup> 您可能已经注意到，我们在`redirect`之后显式调用了`return`。虽然在这个例子中不需要，因为`redirect`是方法的最后一行，但重要的是要注意，Rails中的重定向（`redirect`）不会导致返回（`return`）。`redirect_to()`调用之后的任何代码都将被执行，直到遇到`return`。

### 配方#34. 跟踪会话过期

#### 致谢

感谢戴夫·托马斯（Dave Thomas）提供本配方的思路和实现。

#### 问题

您的应用程序总是在用户一段时间不活动后结束会话（您知道，任何进行网上银行交易的应用程序都是如此），并且您想帮助用户了解应用程序注销他们之前还剩多少时间。

#### 材料

- Rails 1.1或更高版本。

#### 解决方案

通过组合“后置”过滤器`after_filter()`、周期性远程调用方法`periodically_call_remote()`和RJS模板，我们可以快速获得一个相当不错的结果。以下是`BankAccountController`控制器的主体部分，它在用户无活动十分钟后结束会话：

```ruby
# KeepAnEyeOnYourSessionExpiry/app/controllers/bank_account_controller.rb

class BankAccountController < ApplicationController
    before_filter :update_activity_time, :except => :session_expiry

    def update_activity_time
        session[:expires_at] = 10.minutes.from_now
    end

    def session_expiry
        @time_left = (session[:expires_at] - Time.now).to_i
        unless @time_left > 0
            reset_session
            render '/signin/redirect'
        end
    end
end
```

实际上，在我们的应用程序中，每次请求之前我们都会调用过滤器方法`update_activity_time`。此过滤器设置会话的生存时间。



### 食谱第35号：在操作中发送以逗号分隔的值

我感谢迈克·克拉克（Mike Clark）提供了这个食谱的灵感。
有时，满足与响应消息相关的最简单且最适合（你和你的用户）的方式，是以你的用户可以导入到其熟悉的报告和分析工具中的格式提供应用程序数据。在这种情况下，最常用的格式是CSV，即Comma-Separated Values（以逗号作为分隔符的值）。
可以从Rails生成CSV，方法如下。
假设你有一个用于跟踪送货订单的Order模型。要将你的订单导出到CSV文件，可以使用以下控制器：

```ruby
class ExportController < ApplicationController
  def orders
    content_type = if request.user_agent =~ /windows/i
                     'application/vnd.ms-excel'
                   else
                     'text/csv'
                   end
    CSV::Writer.generate(output = "") do |csv|
      Order.find(:all).each do |order|
        csv << [order.id, order.price, order.purchaser,
                order.created_at]
      end
    end
    send_data(output,
              :type => content_type,
              :filename => "orders.csv")
  end
end
```

在orders()操作的第一行中，隐藏着一个非常有趣的技巧。如果浏览器变量USER_AGENT中包含字符串windows，我们就为响应的content type设置一个特定值，如果系统中安装了Microsoft Excel，这将导致Excel启动。否则，content type将被设置为标准值text/csv。
此操作将发送类似以下内容的文本：

```
1,123.22,Kilgore Trout,Sun Apr 02 17:14:58 MDT 2006
2,44.12,John Barth,Sun Apr 02 17:14:58 MDT 2006
3,42.44,Josef K,Sun Apr 02 17:14:58 MDT 2006
```

这里使用了Ruby CSV库来发挥其主要功能。如果你需要输出更精细地适配客户端请求的数据，请参阅CSV库的文档。

### 食谱第36号：创建有意义（且美观）的URL

#### 问题

我们希望URL由有意义且易于记忆的内容组成。在流行的现代Web 2.0应用程序中，例如Flickr和del.icio.us，已经摒弃了以前由Active Server Page生成的糟糕、混乱的URL，转而采用简单、简洁且用户可理解的URL。例如，在del.icio.us网站上，标记为“rails”的热门书签可以通过地址 http://del.icio.us/popular/rails 访问。2006年3月期间提交到Flickr网站的最有趣照片可以通过地址 http://flickr.com/explore/interesting/2006/03/ 访问。
如何在应用程序中支持这种URL风格，而无需将相同的代码分发到多个控制器和视图？如何将应用程序URL中使用的组件明确地转换为控制应用程序业务逻辑的参数？

#### 解决方案

Action Controller附带了一个相当强大的路由器，名为Routes。这个路由器允许传入URL的路由映射到你的应用程序的特定控制器、操作甚至参数。与例如在外部Apache模块mod_rewrite中使用的技术不同，Action Controller的路由系统完全用Ruby编写。

路由在位于应用程序根目录的config/routes.rb文件中声明。当生成新应用程序时，会为其创建一组初始路由。以下是Rails 1.0默认创建的routes.rb文件的示例（为简洁起见，已删除注释）：

```
MeaningfulURLs/config/routes.rb
ActionController::Routing::Routes.draw do |map|
    map.connect ':controller/service.wsdl' , :action => 'wsdl'
    map.connect ':controller/:action/:id'
end
```

路由通过connect()方法创建。该方法的第一个参数是用于比较的传入请求路径。第二个可选参数是一个包含额外参数的哈希。routes.rb文件初始内容中的第一个路由支持Web Services Description Language的URL。这里特别重要的部分是第一个参数中被标记为:controller的片段。任何以冒号开头的路由组件都被解释为变量。不足为奇，:controller组件是一个变量，用于放置控制器的名称。存在这样的路由意味着传入请求 /photos/service.wsdl 将被转换为调用PhotosController类中定义的wsdl()操作。

routes.rb文件初始内容中的第二个（也是列表中的最后一个）路由，对于任何曾从事过Rails应用程序开发的人来说应该都很熟悉。这是Rails现有URL约定的核心，支持类似 /photos/show/905 的URL，其处理将导致调用PhotosController类中定义的show()操作，并且参数:id的值设置为905。

现在我们已经知道路由放在哪里以及它们看起来是什么样子，让我们为自己做点什么。假设我们正在开发一个网站，用户可以在上面发布烹饪食谱并与他人分享。我们有一个名为RecipesController的控制器，它包含了应用程序中大部分的主要逻辑。在RecipesController控制器中，有一个list()操作，它能够使用各种标准（如食谱作者）来搜索和显示食谱列表。

这个控制器及其相关的视图被设计用于在应用程序中任何可能请求这些列表的部分显示食谱列表。

让我们首先创建一个路由，允许用户显示特定作者创建的所有食谱。由于整个网站都是关于食谱的，在URL中使用*recipes*（食谱）一词可能有些多余。我们希望支持的URL如下所示（假设应用程序安装在网站railsrecipes.com上）：http://railsrecipes.com/chad。连接到此URL将显示所有由名为chad的用户创建的食谱列表。

为了学习目的，我们将添加一个临时版本的list操作，它只会引发异常并传递给它的所有参数。这将导致应用程序崩溃并在Web浏览器中显示这些参数。我们不会深入探讨搜索的实现细节，因为一旦你了解了如何提取参数，搜索就不会有任何新内容。以下是我们的控制器代码应如下所示：

```ruby
MeaningfulURLs/app/controllers/recipes_controller.rb
class RecipesController < ApplicationController
  def list
    raise params.inspect
  end
end
```

现在可以创建我们设想的路由了。打开应用程序的config/routes.rb文件，并在其他路由定义之后添加以下行：



### 技巧 #37. 在身份验证系统中使用占位符

本技巧由 Rails 核心开发团队成员马塞尔·莫利纳·朱尼尔（Marcel Molina, Jr.）编写。

您知道，随着时间的推移，您的 Rails 应用程序将集成身份验证系统。首先需要专注于最重要的事情。身份验证只是众多需求之一，但它很少作为应用程序核心功能的基础。

将所有身份验证逻辑放入名为 `logged_in?` 的方法中，并始终使用此方法来判断用户是否通过身份验证。在项目开发初期，请在 `ApplicationController` 控制器的 `logged_in?` 方法中添加一个仅返回 `true` 的占位符实现。

```ruby
def logged_in?
    true
end
helper_method :logged_in?
```

然后，您就可以在应用程序中随处使用 `logged_in?` 方法，而无需关心其具体实现细节。

日后，当您准备好实施真正的身份验证方案时，只需将 `true` 替换为实际的身份验证代码即可。

如果不仅需要检查用户是否已验证，还需要访问其用户数据，可以使用以下方法：

```ruby
def current_user
    Struct.new("User", :name, :password).new("chad", "secret")
end
```

随后，`current_user` 方法便可在应用程序中随处使用，并在准备好后替换其实现代码。

### 技巧 #38. 迁移到使用 Active Record 的会话存储

默认情况下，为简化开发流程，Rails 将会话数据以序列化 Ruby 对象的形式存储在文件系统中。在单独的开发机器上，这种方式运行良好，但在应用程序投入生产环境时，其可扩展性较差。

更高效可靠的解决方案是使用 Active Record 将会话存储在数据库中。

此类重构任务看似复杂，但在 Rails 中解决起来却异常简单，仅需一分钟：

1. 默认配置文件 `config/environment.rb` 中已包含用于将会话存储到数据库的必要配置，但该配置在源文件中被注释掉了。请在该文件中找到以下行，并移除其行首的注释符号：
    ```ruby
    config.action_controller.session_store = :active_record_store
    ```
2. 现在需要创建用于存储会话数据的表。请使用现有的 Rake 任务来生成创建该表所需的 Active Record 迁移：
    - 对于 Rails 1.1，输入命令 `rake db:sessions:create`；或
    - 对于 Rails 1.0，输入命令 `rake create_sessions_table`。
3. 执行迁移命令 `rake migrate`。
4. 重启服务器。

现在，您可以访问应用程序中任何会话生效的操作。如果执行以下 SQL 语句，您将看到新的会话记录：
    ```sql
    select * from sessions;
    ```

### 技巧 #39. 编写生成代码的代码

#### 问题

您注意到应用程序中存在重复代码片段。您在不同的控制器中反复编写几乎相同的操作代码。

当您看到 Rails 众多辅助方法（如 `in_place_edit_for()` 和 `auto_complete_for()`）中使用的声明式编码风格时，您会希望以同样简洁的方式表达自己的代码。

那么，Rails 是如何执行这段为您创建这些操作的宏代码的呢？



#### 解决方案

Ruby 是一门极其动态的语言。我们每天都在使用它的动态类型系统，但 Ruby 的动态性远不止于此。与 Lisp 和 Smalltalk 等先驱语言类似，Ruby 允许程序员轻松创建能够自行编写并在程序运行时加载代码的代码。这是一个非常深入的话题，我们不打算在此深入探讨。我们将专注于实现 Action Controller 自定义宏所需的细节。

假设我们有一个功能复杂的应用程序，拥有庞大的自有模型，并且有许多用于执行简单搜索的操作。这些搜索功能在整个应用程序中的外观是标准化的，因此用户在任何地方都会遇到相同的界面。实际上，界面外观的统一性正是得益于所有搜索操作都可以重用同一个视图。

一个典型的操作实例可能如下所示。这个操作旨在在相应的数据库中搜索联系人。

```ruby
WriteCodeThatWritesCode/app/controllers/contacts_controller.rb

def search
    Contact.with_scope(:find => {
        :conditions => ['account_id = ?', current_user.account_id]})
        do
            @title = "Ваши контакты"
            @results = Contact.find(:all,
            :conditions => ['name like ?', "%#{params[:term]}%" ])
            @display_as = :name
            @display_action = "view"
            render :template => 'shared/search_results'
        end
    end
end
```

随着应用程序的开发，由于各个操作都已调整为可使用同一个视图，我们最终采用了“通过实例变量进行配置”的风格。在这个操作中，我们设置了几个变量的值，这些变量会影响共享视图的行为。现在，让我们来看看这个所有操作通用的视图：

```erb
WriteCodeThatWritesCode/app/views/shared/search_results.rhtml

<h2 class='search_header'>
    <%= @title %>
</h2>
<ul>
    <% @results.each do |result| %>
    <li>
    <%= link_to result.send(@display_as),
      :action => @display_action,
      :id => result
    %>
    </li>
    <% end %>
</ul>
```

我们看到，用于显示搜索结果的视图，其结构对所有搜索操作都是统一的，并使用实例变量来决定：使用哪个标题、将每个结果与哪个操作关联，以及使用返回记录的哪个属性作为该链接的显示值。现在，只要遵循预期的协议，我们就可以轻松地将这个视图用于显示几乎任何 Active Record 模型的搜索结果。

问题在于，虽然消除了视图中的重复，但在控制器中却留下了一大堆重复的代码。在大型应用程序中，这种模式可能会被复制数十次。如果需要修改搜索结果视图的行为，我们将需要编辑每一个引用它的操作。这是不可接受的。

另外请注意，我们的操作中使用了 `with_scope()` 方法来限制搜索范围，使其仅包含符合特定条件集的联系人。在这个例子中，我们模拟的是一个拥有多个账户（每个订阅公司一个账户）的系统，每个账户由多个用户使用。用户不应能够查看其他公司账户下创建的数据，因此我们必须不断地注意限制查询的作用域。如果在某个搜索操作中忘记这一点，情况就会失控并损害应用程序的声誉。最好能将这一切自动化，以消除不断记忆的负担。

如果能在控制器中想要一个搜索操作时，能够做到类似这样，那就太棒了：

```ruby
search_action_for :contacts, :title => "Ваши контакты"
```

按照地道的 Rails 风格，这行代码将为 Contact 模型创建一个搜索操作，并带有一组方便的默认设置，这些设置可以通过传递给该方法的可选哈希参数来覆盖。现在，让我们把现有的 `search()` 操作转换为由宏控制执行。

创建这样一个宏（在应用程序的任何控制器中都可用）最简单快捷的方法，是在 `ApplicationController` 中定义它。以下是带有已定义宏的 `ApplicationController` 的样子：

```ruby
WriteCodeThatWritesCode/app/controllers/application.rb

class ApplicationController < ActionController::Base
  def self.search_action_for(table, options = {})
    model_class = Object.const_get(table.classify)
    define_method(:search) do
      search_code = lambda do
        @title = options[:title] || "Ваши #{table.humanize}"
        search_column = options[:search_column] || 'name'
        @display_as = options[:display_as] || :name
        @display_action = options[:display_action] || "view"
        @results = model_class.find(:all, :conditions =>
                 ["#{search_column} like ?", "%#{params[:term]}%" ])
        render :template => 'shared/search_results'
      end

      (options[:scoped] == false) ?
        search_code.call : scope(model_class, &search_code)
    end
  end

  def scope(model_class, &block)
    model_class.with_scope(
      :find => { :conditions => ['account_id = ?',
                   current_user.account_id] }, &block)
    end
end
```

分析这段代码，可以看到 `search_action_for()` 方法使用了 `self.search_action_for()` 来定义。这样做的原因是，我们定义的是一个供控制器类自身调用的方法，而不是供该类的实例调用。当我们在类定义内部调用方法时，它是从该类进行调用的。在这个方法中，使用 `const_get()` 来根据名称动态查找常量。在 Ruby 中，类就是常量，因此在这里我们实际上是按名称查找类。

Rails 的操作只是在控制器中定义的方法。因此，为了编写能为我们生成 Rails 操作的代码，我们需要能够动态定义方法。这可以通过 Ruby 的 `define_method()` 方法实现。我们将方法命名为 `search()`，因为我们需要获得一个名为 `search()` 的操作。虽然这段代码是在 `ApplicationController` 中定义的，但它将在调用它的那个控制器的环境中运行。因此，如果从 `ContactsController` 调用它，那么它将在该控制器（而不是 `ApplicationController`）中定义名为 `search()` 的方法。

接着，使用 `lambda()` 方法来定义一个代码块。正是这个代码块为 `search()` 填充了实际的操作逻辑。这里我们也可以不使用 `lambda`，而将代码放在一行中，但使用代码块形式是为了能在稍后在此方法中执行 `with_scope()` 的条件调用。我们稍后会再讨论这一点，现在请先接受这一点。

首先，搜索代码的逻辑设置了配置项。我们维护了一组方便的默认设置，用户可以通过使用 `options` 参数来任意覆盖。除了在我们的联系人版本的 `search()` 方法中设置的变量外，我们还提供了替换查询中 WHERE 条件所用列的选项，我们在 `options` 参数中将其命名为 `search_column`。

现在，在处理完所有设置之后，我们在第 10 行调用了 `find()` 方法。请注意，我们是对 `model_class` 变量调用 `find()`。这个赋值是在动态方法定义的作用域之外完成的，它指向我们为其创建搜索操作的那个模型类。由于 Ruby 支持闭包，这个类被嵌入到操作中，并且当操作被调用时，它不会被再次查找。

最后，可能存在一些情况，我们不希望将 `account_id` 标识符的作用域应用到模型上。在我们的简单示例中，我们允许 `option` 关闭限制设置并使用默认设置的作用域。在第 14 行，我们条件性地将作用域应用于代码，要么直接调用它，要么将其作为块传递给 `scope()` 方法。`scope()` 方法假设接收到的任何模型都有 `account_id` 列。如果将来需要，我将支持更多作用域定义方法的挑战留给你们作为练习。

现在，我们有了一个搜索操作生成器，可以在任何控制器和任何模型中使用。如果我们有一个用于管理预约的控制器，并且希望为其添加搜索支持，我们只需要在该控制器中添加以下几行代码来实现这一愿望：

```ruby
search_action_for :appointments,
        :title => "планируемые назначения",
        :search_column => 'description',
        :display_as => :subject
```

这是一个极好的方式，可以使用更少的代码来实现相同的功能，消除重复，并简化我们的工作。这里我们探讨了一个简单的例子，但其标准构建块可以应用于解决各种不同的问题。现在，既然你已经看到了它是如何工作的，请发挥你的想象力，你一定会在自己的项目中找到许多应用这种技术的方法。

#### 讨论

抵制代码重复有多种方法。两种最常见的方式是：要么生成代码，要么在程序运行时创建某种构造。在这个技巧中，我们结合了这两种方式。我们在程序运行时生成代码。



这种在运行时生成代码的方式可能是一个非常强大的工具，但代价高昂。创建如此强大的抽象需要编写复杂的代码，并且经常使用Ruby语言中最前沿的特性。在开发过程中，处理生成的代码可能会带来调试上的困难。

尽管如此，精心设计的生成代码能够创建富有表现力、高效的工作环境。是否值得这样做，需要你自己权衡，这应该是一个经过深思熟虑的决定。

**另请参阅** 如果你想以这种方式创建可重复使用的东西，可以考虑将其构建为外部模块。更详细的信息可以参考Rick Olson提出的食谱52“创建你自己的Rails外部模块”。

最后，作为实验，请思考一下你在本食谱中学到的所有知识，能以多大程度应用于为Active Record模型创建宏。你会惊讶于自己的能力得到了多大的提升！

### 小食谱 40. 使用Rails管理静态网站

在Rails环境中工作足够长时间后，我已如此习惯使用布局机制，以至于在创建静态网站时开始认真地想念它们了。当然，其他系统专门为创建静态网站而设计。但我在Ruby和Rails环境下工作，不想为了处理静态网站而去学习其他系统。

考虑到Rails内置了简单而强大的缓存机制，我们可以将Rails用作管理静态网站的工具。只需设置一个控制器来管理静态内容（我称之为我的*页面*），并在控制器类定义中添加以下一行代码：

```
after_filter { |c| c.cache_page }
```

这会告诉控制器需要缓存每一个被请求的动作。现在，当浏览器请求一个页面时，Rails会创建它的静态缓存版本，后续的请求将直接由Web服务器提供服务。

生成的页面可以包含任何布局，这些布局可以像往常一样应用，甚至可以包含从视图中提取的模板片段。这是组合静态内容的一种绝佳方式。例如，如果网站的多个位置显示相同的联系信息列表，你可以创建一个包含该信息的模板片段，然后将其在需要的地方渲染出来。

请注意，如果在需要用户身份验证的页面上使用此方法，缓存中存储的将是用户最初看到的页面版本。因此，如果页面显示的是敏感信息，它将会被展示给任何访问该网站的用户。此技术仅适用于显示公开内容！

## 第4章

## 与测试相关的食谱

### 食谱 41. 创建动态测试固件

#### 问题

自从Rails引入通过测试固件文件管理测试数据的功能后，我们所有人都变成了某种服务人员。这些文件可以是使用逗号作为分隔符的文本文件，或者更常见的是YAML格式的文件。测试固件中存放的是任意数据，这些数据会在测试运行前直接加载，为您的测试提供样本数据，以确保所创建的代码表现符合预期。

但是，即使Rails极大地简化了测试工作，在处理一个大型、功能广泛的应用程序时，创建测试固件数据也可能成为一项极其繁琐的任务。你需要确保样本数据既包含应用程序正常流程的数据，也包含边界情况的数据。而创建所有这些数据，尤其是当其中许多属性对于要执行的测试来说并不重要时，可能会变得乏味且耗时。

在Rails环境中工作本应充满乐趣。那么，如何才能摆脱创建大量测试固件的繁琐工作呢？

#### 解决方案

许多人忽略了Rails处理测试文件的下一步：在将YAML格式的测试固件文件传递给YAML解析器之前，它们会先经过ERb的处理。这正是用于在模板中增强`.html`文件功能的那个ERb机制。这一特性允许在本质上没有动态特征的文本中插入任意的Ruby表达式。

这种方法在使用YAML格式创建的文本固件中将特别有效。让我们看下面的例子。这个固件数据是一个大型文件的一部分，用于测试一个BBS应用程序中的帖子。在这个应用程序中，帖子（Post）可以是对现有帖子的回复，这由`parent_id`字段的值定义。想象一下，为了测试各种关键条件而需要创建大量此类帖子，这会有多么无聊（以及可能导致多少错误）。

```
DynamicTestFixtures/test/fixtures/posts.yml

first_post:
  id: 1
  title: 第一个帖子！
  body: 我发了第一个帖子！一切正常！
  created_at: 2006-01-29 20:03:56
  updated_at: 2006-01-29 21:00:00
  user_id: 1

reply_to_first_post:
  id: 2
  title: 非常感人
  body: 像您这样的人为这个论坛的价值做出了巨大贡献。谢谢。
  parent_id: 1
  created_at: 2006-01-30 08:03:56
  created_at: 2006-01-30 08:03:56
  user_id: 2

third_level_nested_child_post:
  id: 3
  title: 这个帖子会迷失在评论的深处
  body: 这里没有包含任何重要信息。我们只是想测试帖子流的逻辑。
  created_at: 2006-01-30 08:03:56
  created_at: 2006-01-30 08:03:56
  parent_id: 2
  user_id: 1
```

当我写到第三条记录时，我已经厌倦在`posts.yml`文件中输入这些数据，于是我开始不假思索地进行复制粘贴。例如，在我们设想的应用程序中，第三条记录的目的是提供一个用于测试嵌套评论的数据样本。我们可能需要显示一个帖子的所有嵌套子回复的总数，以便对这部分讨论的活跃程度得出一个总体的结论。在这种情况下，只有第三条固件记录的`parent_id`字段具有实际意义——正是它表明了该帖子是根帖子的子回复。我不在乎它的标题、正文内容或发送者是谁。我只需要这个帖子存在于这里并被纳入计数。

由于固件会经过ERb预处理，我们可以利用内置的Ruby代码块来生成测试固件数据。假设我们需要测试的不止三个帖子，而是更多，让我们生成一组随机分配到现有讨论中的帖子块：

```
DynamicTestFixtures/test/fixtures/posts.yml
<% 1.upto(50) do |number| %>
child_post_<%= number %>:
  id: <%= number + 3 %>
  title: 这是自动生成的编号<%= number %>的回复
  body: 我们处理的是编号<%= number %>的回复
  created_at: 2006-01-30 08:03:56
  created_at: 2006-01-30 08:03:56
  <%# 从生成的帖子中随机选择父帖子 -%>
  parent_id: <%= rand(number - 1) + 1 %>
  user_id: <%= rand(5) + 1 %>
<% end %>
```

现在，如果加载我们的测试固件，可以看到数据库中存在53个帖子：

```
chad> rake load_fixtures
(in /Users/chad/src/FR_RR/Book/code/DynamicTestFixtures)
chad> ruby script/runner 'puts Post.count'
53
chad> ruby -rpp script/runner 'pp Post.find(53)'
#<Post:0x23311e0
 @attributes=
 {"updated_at"=>nil,
  "body"=>"我们处理的是编号50的回复",
  "title"=>"这是自动生成的编号50的回复",
  "id"=>"53",
  "user_id"=>"4",
  "parent_id"=>"36",
  "created_at"=>"2006-01-30 08:03:56"}>
```

太棒了！那么，如果我们需要操作这些数据呢？
例如，我们希望测试当一个帖子被更新后，它会重新出现在列表顶部并再次显示为最新创建的。当然，我们可以通过复制粘贴日期并手动编辑来实现，但谁愿意把时间花在这种事情上呢？我们可以节省时间和精力，并且可能避免一些人为的错误，方法是借助一些辅助方法。



## 第4章 · 测试相关食谱

我们将这样操作：

### DynamicTestFixtures/test/fixtures/posts.yml

```erb
<%
    def today
            Time.now.to_s(:db)
    end
    def next_week
            1.week.from_now.to_s(:db)
    end
    def last_week
            1.week.ago.to_s(:db)
    end
%>
post_from_last_week:
    id: 60
    title: 披萨
    body: 昨晚我吃了披萨。我喜欢AWDWR讲述的那个故事。 :)
    created_at: <%= last_week %>
    updated_at: <%= last_week %>
    user_id: 1
post_created_in_future_should_not_display:
    id: 61
    title: 预测
    body: 我预测这篇公告将在下周出现。
    created_at: <%= next_week %>
    updated_at: <%= next_week %>
    user_id: 1
updated_post_displays_based_on_updated_time:
    id: 62
    title: 这将显示为今日的公告。
    body: 啦啦啦
    created_at: <%= last_week %>
    updated_at: <%= today %>
    user_id: 2
```

这种技术不仅节省时间并减少出错的几率，更重要的是，其中使用的代码可读性要高得多。短语“下周”比硬编码的日期承载了更多的语义信息。它不仅说明了这是什么日期，还解释了为什么日期是这样设定的。其他与日期相关的方法，例如`month_end_closing_date()`或`random_date_last_year()`，可以表达数值的重要性（或中性）。当然，没有必要仅限于日期。我们使用的是ERb，这意味着我们在使用Ruby，因此在Ruby中能做的事情，在这些测试平台中都可以实现。

您可能注意到了像`1.week.ago()`这样的调用。这种形式在Ruby中并不存在；它也不包含将`Time`对象格式化以供数据库使用的能力。这些方法是Rails提供的。由于您的测试平台是在Rails应用程序的上下文中加载的，因此所有模型类、辅助方法库以及Rails环境本身都可供您使用。

#### 讨论

虽然使用ERb可以在应用程序运行时生成测试数据，但有时提前生成它们会更简单。如果只需要一个静态数据包，这些数据不会有太大变动，并且需要进行常规的功能性和可管理性检查，那么可以考虑创建一个生成静态YAML测试平台的脚本。

另一种快速创建测试数据的方法是为您的模型创建临时平台，通过自动生成的表单输入数据，然后将实际数据导出到测试文件中。关于从真实数据导出测试数据的更多信息，请参阅食谱42《基于真实数据获取测试平台》。

**另请参阅** 由于测试文件通常以YAML格式声明，因此为了更轻松地创建它们，您可能需要深入了解这种格式。YAML规范与YAML格式本身一样，采用开放许可证，可从http://yaml.org/spec/下载。

### 食谱 42. 基于真实数据获取测试平台

#### 致谢

我感谢Rails核心开发人员杰里米·肯珀（Jeremy Kemper）为这个食谱奠定了基础的代码。

#### 问题

您想利用Rails中已有的单元测试功能，但数据模型过于复杂，创建所有测试数据似乎是一项艰巨的任务。应用程序开发已取得相当进展，您已能够通过应用程序本身的界面填充数据库——使用界面工作比处理简单的纯文本YAML文件要好得多！现在您手头已有足够的数据来进行单元测试。如何从这些数据创建测试平台呢？

#### 解决方案

Active Record为我们提供了从现有数据创建测试平台所需的一切。为此，我们需要执行以下主要步骤：

- 建立与数据库的连接。
- 从数据库查询其表名。
- 依次选择每个表中的所有数据并将其转换为YAML。
- 为行数据生成一个唯一的名称。
- 将结果写入以表名命名的文件。

让我们用一个简单的数据库模型作为演示。创建的模型将表示人员及其参与的俱乐部。首先创建模型。可以先按常规顺序创建表定义，但我们打算利用模型在处理迁移过程中创建数据基准。

```ruby
# CreateFixturesFromLiveData/app/models/person.rb
class Person < ActiveRecord::Base
  has_and_belongs_to_many :clubs
end

# CreateFixturesFromLiveData/app/models/club.rb
class Club < ActiveRecord::Base
  has_and_belongs_to_many :people
end
```

人员可以参与多个俱乐部，俱乐部也可以有多个成员。为了演示目的，我们将在迁移文件中生成一些简化的数据。在现实世界中，为了输入数据，我们可能会设置一组简单的临时平台，并轻松创建更多的样本数据。Active Record迁移文件应如下所示：

```ruby
# CreateFixturesFromLiveData/db/migrate/001_create_people_and_clubs_tables.rb
class CreatePeopleAndClubsTables < ActiveRecord::Migration
  def self.up
    create_table :people do |t|
      t.column :name, :string
    end

    create_table :clubs do |t|
      t.column :name, :string
    end

    create_table :clubs_people, :id => false do |t|
      t.column :person_id, :integer
      t.column :club_id, :integer
    end
    chad = Person.create(:name => "Chad")
    kelly = Person.create(:name => "Kelly")
    james = Person.create(:name => "James")

    hindi_club = Club.create(:name => "Hindi Study Group")
    snow_boarders = Club.create(:name => "Snowboarding Newbies")

    chad.clubs.concat [hindi_club, snow_boarders]
    kelly.clubs.concat [hindi_club, snow_boarders]
    james.clubs.concat [snow_boarders]
    [chad, kelly, james].each {|person| person.save}
  end

  def self.down
    drop_table :people
    drop_table :clubs
    drop_table :clubs_people
  end
end
```

运行此迁移后，数据库中应该有两个`Club`对象和三个`Person`对象。现在让我们启动Rails控制台，并采取一系列步骤来实现从这些数据创建测试平台的最终目标：

```
chad> ruby script/console
  Loading development environment.
  >> ActiveRecord::Base.establish_connection
  => #<ActiveRecord::Base::ConnectionSpecification:0x233cd38
@config...
  >> ActiveRecord::Base.connection.tables
  => ["clubs", "clubs_people", "people", "schema_info"]
```

根据食谱描述开头列出的步骤，我们现在已经差不多完成一半了！但数据模式中有一个表，不应该为其创建测试平台。特殊的`schema_info`表被Active Record用于管理迁移。请记住这一点，我们继续按列表工作。我们需要为每个表的数据创建查询，并将每一行转换为YAML。让我们从一个单独的表开始：

```
  >> ActiveRecord::Base.connection.select_all("select * from people")
  => [{"name"=>"Chad", "id"=>"1"}, {"name"=>"Kelly", "id"=>"2"},
       {"name"=>"James", "id"=>"3"}]
```

```
>> puts ActiveRecord::Base.connection.select_all("select * from people").map do |row|
      row.to_yaml
    end
name: Chad
id: "1"
name: Kelly
id: "2"
name: James
id: "3"
=> nil
```

我们离目标很近了！到目前为止，我们已经掌握了所有最复杂的步骤，因此有必要将所有这些代码捆绑成一个可以在需要时随时运行的脚本。由于在Rails中，大多数自动化任务都是通过Rake管理的，因此我们本质上会将所有内容整合到一个Rake任务中。有关创建Rake任务的完整说明，请参阅食谱48《创建自己的Rake任务》。我们将创建一个名为`lib/tasks/extract_fixtures.rake`的文件，并将我们的研究成果填充进去：

```ruby
desc 'Create YAML test fixtures from data in an existing database.
Defaults to development database. Set RAILS_ENV to override.'

task :extract_fixtures => :environment do
  sql = "SELECT * FROM %s"
  skip_tables = ["schema_info"]
  ActiveRecord::Base.establish_connection
  (ActiveRecord::Base.connection.tables - skip_tables).each do |table_name|
    i = "000"
    File.open("#{RAILS_ROOT}/test/fixtures/#{table_name}.yml", 'w') do |file|
      data = ActiveRecord::Base.connection.select_all(sql % table_name)
      file.write data.inject({}) { |hash, record|
        hash["#{table_name}_#{i.succ!}"] = record
        hash
      }.to_yaml
    end
  end
end
```

现在我们可以执行这个任务了，为此需要在应用程序的根目录中输入命令`rake extract_fixtures`。由于任务在Rails环境中运行，默认情况下，测试数据将从开发数据库中提取。若要从生产数据库中提取测试数据，需要将环境变量`RAILS_ENV`设置为`production`。

要使用来自生产环境数据库的实时数据填充测试装置，需要将 `RAILS_ENV` 环境变量设置为 `production`。请注意，此任务会覆盖所有现有的测试装置文件，因此在运行前请确保已为这些文件创建备份。运行新的 Rake 任务后，将在 `test/fixtures/` 目录中为应用创建类似以下文件 `people.yml` 的测试装置文件：

CreateFixturesFromLiveData/test/fixtures/people.yml

```
people_001:
    name: Chad
    id: "1"
people_002:
    name: Kelly
    id: "2"
people_003:
    name: James
    id: "3"
```

这些测试装置文件已准备好通过 Rake 任务 `load_fixtures` 或通过你的单元/功能测试进行加载。

#### 讨论

有时你可能会遇到一些数据，在提取时无法正确加载。由于测试装置文件采用 YAML 格式，提取的数据可能适用于 YAML 解析器处理。如果遇到解析器无法正确处理的字符串，需要确保这些字符串在提取时被排除在处理之外。为此，你可以覆盖 `String` 类的 `to_yaml()` 方法。在 Rake 文件的开头（在定义任何任务之前）添加以下代码片段：

```
require 'yaml/encoding'
class String
    alias :old_to_yaml :to_yaml
    def to_yaml(opts = {})
        YAML.escape(self).old_to_yaml(opts)
    end
end
```

### 食谱 43：覆盖多个控制器的测试

#### 致谢

此食谱由 Rails 核心开发团队成员 Jamis Buck 编写。

#### 问题

需要为应用中一个涉及多个控制器、多步骤的现有流程创建测试。

#### 材料

- Rails 1.1 或更高版本。

#### 解决方案

集成测试是 Rails 1.1 中引入的新功能，它将应用测试提升到了一个新的水平。它是在现有测试系列基础上的逻辑进阶：

- 单元测试，专注于测试单个模型。
- 功能测试，专注于测试单个控制器及其使用的模型之间的交互。
- 集成测试，涉及广泛的组件，并在应用的场景层面进行。通过它们可以检查应用中所有控制器的各种操作是否协同工作。

进行这些测试有助于消除会话管理中的重复，并确定路由错误。但是，如果你遇到一个在用户会话中积累垃圾数据时才显现的缺陷怎么办？在功能测试中模拟这种情况相当困难。

让我们以一个虚构的财务应用为例。我们有一系列描述其预期工作的“用户故事”：

- Bob 希望注册以访问该应用。他进入应用的登录页面，点击“注册”链接并填写表单。提交表单后，系统会为他创建一个新的财务账本，他自动登录并跳转到概览页面。
- Jim 是一位有经验的用户，他获得了一张新的信用卡，并想为其开设一个新账户。他登录应用，选择要添加此账户的财务账本，并执行操作。然后，他被重定向到该账户的管理页面。
- Stacy 对某些事情不满意，因此决定关闭她的账户。登录后，她进入“账户个性化设置”页面并关闭了账户。她的所有数据都被删除，然后她被重定向到“我们很遗憾您离开”的页面。

在开始编写第一个用户故事时，我们可以创建类似以下的测试，该测试位于 `test/integration` 目录中的 `stories_test.rb` 文件。

IntegrationTesting/test/integration/stories_test.rb

```
require "#{File.dirname(__FILE__)}/../test_helper"

class StoriesTest < ActionController::IntegrationTest
  fixtures :accounts, :ledgers, :registers, :people

  def test_signup_new_person
    get "/login"
    assert_response :success
    assert_template "login/index"

    get "/signup"
    assert_response :success
    assert_template "signup/index"

    post "/signup", :name => "Bob", :user_name => "bob", :password => "secret"
    assert_response :redirect
    follow_redirect!
    assert_response :success
    assert_template "ledger/index"
  end
end
```

通过直接使用 Ruby 执行文件或输入以下命令来运行此测试：

```
chad> rake test:integration
```

使用的代码相当简单：首先我们获取 URL `/login` 并断言会得到预期的响应。然后我们获取 URL `/signup`，发送一些数据，并跟随重定向到财务账本页面。

但集成环境最好的特性之一是能够从你的操作中提取出用于测试的领域特定语言¹，从而大大简化类似我们这样的用户故事的叙述。在最简单的形式中，我们可以通过向测试添加一些辅助方法来实现这一点。以下是我们修正后的测试方法及其新辅助方法的样子：

```
def test_signup_new_person
  go_to_login
  go_to_signup
  signup :name => "Bob", :user_name => "bob", :password => "secret"
end

private
def go_to_login
    get "/login"
    assert_response :success
    assert_template "login/index"
end

def go_to_signup
    get "/signup"
    assert_response :success
    assert_template "signup/index"
end

def signup(options)
    post "/signup", options
    assert_response :redirect
    follow_redirect!
    assert_response :success
    assert_template "ledger/index"
end
```

¹ 领域特定语言。

现在你可以在其他测试中重用这些操作，使你的测试具有良好的可读性和易于构建性。但这可以做得更简洁！通过利用 `ActionController::IntegrationTest` 类的 `open_session()` 方法的优势，你可以创建自己的会话实例并使用专门创建的方法来丰富它们。

将会话视为单个用户与你的网站交互的一个案例。考虑以下示例：

```
class StoriesTest < ActionController::IntegrationTest
    fixtures :accounts, :ledgers, :registers, :people

    def test_signup_new_person
        new_session do |bob|
            bob.goes_to_login
            bob.goes_to_signup
            bob.signs_up_with :name => "Bob", :user_name => "bob",
            :password => "secret"
        end
    end
end
```

```
module MyTestingDSL
    def goes_to_login
        get "/login"
        assert_response :success
        assert_template "login/index"
    end

    def goes_to_signup
        get "/signup"
        assert_response :success
        assert_template "signup/index"
    end

    def signs_up_with(options)
        post "/signup", options
        assert_response :redirect
        follow_redirect!
        assert_response :success
        assert_template "ledger/index"
    end
end

def new_session
    open_session do |sess|
        sess.extend(MyTestingDSL)
        yield sess if block_given?
    end
end
```

示例末尾的 `new_session()` 方法只是使用 `open_session()` 创建一个新会话，并通过与我们的 DSL 模块混合来丰富它。

通过向 `MyTestingDSL` 模块添加额外的方法，你可以构建自己的 DSL，使你的测试更具分量和表现力。为了确保你的应用预期获得的内容与你的测试中断言的内容之间的一致性，你甚至可以在测试中使用命名路由（参见食谱 36，“创建有意义（且美观）的 URL”）！例如：

```
def goes_to_login
    get login_url
    ...
end
```

请注意，`new_session()` 方法实际上会返回一个新的会话。因此，你可以定义一个测试来模拟两个或更多用户同时操作你的系统的行为。



### 快技巧 43：使用 DSL 构建复杂测试

```ruby
# IntegrationTesting/test/integration/stories_test.rb

class StoriesTest < ActionController::IntegrationTest
    fixtures :accounts, :ledgers, :registers, :people

    def test_multiple_users
        jim = new_session_as(:jim)
        bob = new_session_as(:bob)
        stacey = new_session_as(:stacey)
        jim.selects_ledger(:jims)
        jim.adds_account(:name => "checking" )
        bob.goes_to_preferences
        stacey.cancels_account
    end

    private

    module MyTestingDSL
        attr_reader :person

        def logs_in_as(person)
            @person = people(person)
            post authenticate_url, :user_name => @person.user_name,
                :password => @person.password
            is_redirected_to "ledger/list"
        end

        def goes_to_preferences
            # ...
        end

        def cancels_account
            # ...
        end
    end

    def new_session_as(person)
        new_session do |sess|
            sess.goes_to_login
            sess.logs_in_as(person)
            yield sess if block_given?
        end
    end
end
```

为了继续演示构建 DSL 的能力，让我们来实践本技巧开头讲述的三个用户故事中的第二个。

吉姆添加一个信用卡账户：

```ruby
# IntegrationTesting/test/integration/stories_test.rb
def test_add_new_account
    new_session_as(:jim) do |jim|
        jim.selects_ledger(:jims)
        jim.adds_account(:name => "credit card" )
    end
end

private

module MyTestingDSL
    attr_accessor :ledger

    def is_redirected_to(template)
        assert_response :redirect
        follow_redirect!
        assert_response :success
        assert_template(template)
    end

    def selects_ledger(ledger)
        @ledger = ledgers(ledger)
        get ledger_url(:id => @ledger.id)
        assert_response :success
        assert_template "ledger/index"
    end

    def adds_account(options)
        post new_account_url(:id => @ledger.id), options
        is_redirected_to "register/index"
    end
end
```

使用 DSL 的复杂测试提高了代码的可读性，使测试成为一项更令人愉快的工作。当测试不再引发不快的联想时，人们会更愿意进行测试。

#### 讨论

你可能会注意到，单个集成测试的运行速度比单个块测试或功能测试要慢。这是因为它们测试的应用程序部分更为庞大。本技巧中展示的每个测试都负责测试多个请求。而大多数功能测试仅测试一个请求。此外，集成测试需要经过完整的循环——从分发器经由路由到控制器再返回。而功能测试则直接跳转到控制器。

### 快技巧 44：为辅助函数创建测试

感谢 Rails 核心开发团队成员斯科特·巴伦（Scott Barron）提供了本技巧的创意。

你已将所有的表示逻辑提取为整洁、清晰的辅助函数。由于这些辅助方法在应用程序中无处不在，因此需要确保它们得到可靠的测试。但如何为这些辅助函数创建块测试呢？

假设我们正在开发一个在线食谱手册，并且拥有如下所示的辅助函数：

```ruby
# WriteTestsForHelpers/app/helpers/application_helper.rb

# 添加到此辅助模块中的方法将对应用程序的所有模板可用。
module ApplicationHelper
    def recipe_link(recipe)
        link_to "#{recipe.name} (#{recipe.comments.count})",
        { :controller => 'recipes',
          :action => 'show',
          :id => recipe},
          :class => "recipe-link#{recipe.comments.count > 0 ? '-with-comments' : ''}" }
    end
end
```

这个辅助函数允许我们在网站的任何地方轻松地链接到特定的食谱，并根据该食谱是否有用户评论来调整 CSS 类，从而避免了重复输入相同代码的麻烦。现在，我们想为这类功能创建自动化测试。

通常，块测试无法直接访问辅助方法，因此与 Rails 的许多其他方面不同，我们一开始并不清楚如何访问它们。首先，我们需要在 `test/unit/` 目录下创建一个 Ruby 源文件来放置我们的测试。我们将其命名为 `recipe_link_helper_test.rb`。在这个文件中，除了通常使用的 Test::Unit 标准库代码外，我们还将包含我们的 `ApplicationHelper` 和所有依赖的 Rails 辅助方法。`test/unit/recipe_link_helper_test.rb` 文件的初始部分如下所示：

```ruby
# WriteTestsForHelpers/test/unit/recipe_link_helper_test.rb

require File.dirname(__FILE__) + '/../test_helper'
class RecipeLinkHelperTest < Test::Unit::TestCase
    include ActionView::Helpers::UrlHelper
    include ActionView::Helpers::TextHelper
    include ActionView::Helpers::TagHelper
    include ApplicationHelper
```

现在可以创建一个使用我们辅助函数的测试了：

```ruby
# WriteTestsForHelpers/test/unit/recipe_link_helper_test.rb
    def test_link_to_recipe_with_comments_shows_count
        r = Recipe.create(:name => "test" )
        3.times {r.comments.create}
        assert_match(/\(3\)/, recipe_link(r))
    end
```

不幸的是，运行这个测试会导致一个令人不快的错误，提示 `url_for()` 方法调用了 `nil`。在 Rails 源代码中追踪这个错误会涉及一系列的修复和错误。为了节省你的时间，我将提供以下 `setup()` 方法，你可以将其添加到测试中，为测试提供之前缺少的所有内容：

```ruby
# WriteTestsForHelpers/test/unit/recipe_link_helper_test.rb
    def setup
        @controller = RecipesController.new
        request = ActionController::TestRequest.new
        @controller.instance_eval { @params = {}, @request = request }
        @controller.send(:initialize_current_url)
    end
```

如果这些（或其他）功能特性在其他测试中也需要，你可以将 `setup()` 方法定义在一个模块中，并根据需要将其包含在测试中。

## 第 5 章

## 通用技巧

### 技巧 45：使用自定义生成器实现自动化开发

#### 问题

有时，为了创建应用程序的不同片段，你不得不重复一套相同的操作。可能你已经有一个现成的结构或模式，并在整个代码库中一致地使用。结果，当你创建一个新应用程序或应用程序的新组件时，你发现自己纯粹是在机械地应用已有的模式。

#### 解决方案

如果你使用过 Rails，你大概已经了解什么是生成器。至少你肯定在创建应用程序初始结构、创建控制器和视图、添加新模型以及生成新迁移时使用过它们。当然，你也知道 Rails 最受诟病的脚手架生成器，它为指定模型的 CRUD 组件（创建、读取、更新和删除，即 create, read, update, delete）生成代码。幸运的是，Rails 开发者没有使用一次性技巧来创建这类生成器，而是发明了一个基于模板的、可重复使用的代码生成环境。

这个环境使得创建自定义生成器并将其安装为 `generate` 脚本的正式成员变得容易。

生成器可能在两种情况下有用：一是在不同的应用程序中重用某些模式；二是在同一个应用程序中为多个组件创建相同的结构。作为一个具体的例子，假设你正在创建一个类似 Tumblelog<sup>1</sup> 的网站，它类似于一个包含大量不同类型短条目的普通博客。例如，你可以发布图片、引言、链接或音频片段，每种类型的条目都有自己的表单。

<sup>1</sup> 示例请参见 http://project.ioni.st。



输入以及各自专属的表示形式。图片可能需要包含标题和URL的表单，而引文则需要文本字段和来源链接。对于每种类型，您还需要创建模型文件，并且您已经决定更简单的方法是分离行为特征，为每种发布类型创建一个控制器。即使支持的通信类型数量不多，您也必然会采用如下所示的结构。

```
+   ▼ 📁 controllers
    link_controller.rb
    picture_controller.rb
    post_controller.rb
    quote_controller.rb
▼ 📁 models
    link.rb
    picture.rb
    post.rb
    quote.rb
▼ 📁 views
    ▼ 📁 link
        _form.rhtml
        _view.rhtml
    ▼ 📁 picture
        _form.rhtml
        _view.rhtml
    ▼ 📁 post
        _form.rhtml
        _view.rhtml
    ▼ 📁 quote
        _form.rhtml
        _view.rhtml
```

在此结构中，每个模型类都是`Post`的子类，以利用单继承模型的优势。所有控制器都是`PostController`的子类，以便访问所有通信类型共有的功能。并且，为了能够在添加新通信类型时快速启动，拥有`_view.rhtml`和`_form.rhtml`这些包含`Post`所有可能字段的模板片段将非常方便，这样您可以立即添加新类型的通信，然后调整视图使其符合该类型。

如果有丰富的想象力，可以为我们的新Tumblelog系统构想出无穷无尽的通信类型列表。即使使用Rails自带的模型和控制器生成器，添加类型很快也会变成一项非常繁琐的工作。这正是最好快速创建自己的生成器的情况。

创建自己的生成器的第一步是在Rails期望其出现的位置之一创建其目录结构。当调用`script/generate`命令时，Rails会在以下位置查找用户自定义的生成器（此处`RAILS_ROOT`是您应用的根目录，波浪号`~`是您的主目录）：

- `RAILS_ROOT/lib/generators`
- `RAILS_ROOT/vendor/generators`
- `RAILS_ROOT/vendor/plugins/任何子目录/generators`
- `~/.rails/generators`

![](img/b84f700fea07c0546b1a59952b790fb7_155_0.png)

除了这些搜索路径外，`script/generate`命令还会查找名称以`_generator`结尾的已安装gem包。

通常，`vendor`目录用于存储第三方软件，即由其他人开发的程序。由于我们的生成器与我们的Tumblelog应用紧密相关，我们希望将其存储在同一应用目录结构中，而不是在我们的主目录中。因此，通过排除法，我们将生成器创建在应用根目录所属的`lib/generators`目录中。

按照约定，生成器位于如图5.1所示的位置。

您可以随意命名生成器目录。在此示例中，生成器将命名为`tumblepost`，并通过以下命令调用：

```
ruby script/generate tumblepost
```

`tumblepost`目录中的第一个文件`tumblepost_generator.rb`包含生成器的主要逻辑——`logic.USAGE`是一个文本文件，包含当不带参数调用生成器时显示的使用说明，而`templates`是存放原始模板的目录，代码将从这些模板生成。对于我们的Tumblelog Post生成器，我们将为它创建的每个文件创建一个模板。

生成器的核心是在`tumblepost_generator.rb`文件中定义的清单（manifest）。让我们看看这个文件的内容：

```ruby
class TumblepostGenerator < Rails::Generator::NamedBase
  def manifest
    record do |m|
      m.class_collisions class_name

      m.template "app/controllers/controller_template.rb",
                  "app/controllers/#{file_name}_controller.rb"

      m.template "app/models/model_template.rb",
                  "app/models/#{file_name}.rb"

      m.directory File.join('app/views', file_name)
      m.template "app/views/form_template.rhtml",
                  "app/views/#{file_name}/_form.rhtml"
      m.template "app/views/view_template.rhtml",
                  "app/views/#{file_name}/_view.rhtml"

      m.readme "POST_GENERATION_REMINDER"
    end
  end
end
```

Rails提供了两个类，通过扩展它们可以构建您的生成器：`Rails::Generator::Base`和`Rails::Generator::NamedBase`。`NamedBase`是`Base`生成器的扩展，后者只包含最基本的元素，并为处理命令行单个命名参数（例如您要创建的控制器或模型的名称）提供了大量有用的功能。`NamedBase`对您绝对有用，除非您的任务是*极其*简单的。

生成器的第一个任务是创建清单，Rails打算通过名为`manifest()`的方法来访问它。`record()`方法提供了一种创建新清单的简单方式，它将清单（在本例中作为变量`m`传递）传递给它所调用的代码块。清单的工作是存储关于生成器应该做什么的信息。这包括诸如复制文件、创建目录和检查名称冲突等操作。创建生成器时，操作列表被写入清单，然后在运行`script/generate`命令时执行这些操作。由于清单实际上*并不执行*所需的操作，Rails可以利用它作为文件列表，通过`script/destroy`命令来删除这些文件。

我们的清单极其简单。首先，它使用属于`NamedBase`的`class_name()`方法检查所需的类名是否尚未被Ruby或Rails使用。这将防止您执行类似以下操作：

```
chad> ruby script/generate tumblepost File
```

对于Tumblelog，创建仅包含附加文件的File类型的通信可能看起来是个不错的主意，但`File`类名与Ruby核心类名冲突可能会导致意外结果。`class_name`方法有助于在这些异常情况出现之前就发现它们。

然后清单中有两个`template()`方法调用。每个调用都告诉生成器，第一个参数应该用作模板指针，生成器应从该模板生成第二个参数指定的文件。按照约定，模板文件应位于名为`templates`的目录中，而生成的文件将被放置在相对于应用根目录计算路径的目录中。此处，为使用`NamedBase`的`file_name()`方法生成生成对象名称的正确屈折形式（用作文件名）。由于我们使用了`template()`方法，源文件在写入目标文件之前将经过ERb处理。这允许以编程方式创建生成的文件内容。例如，我们的`controller_template.rb`文件的开头可能如下所示：

```erb
class <%= class_name %>Controller < TumblepostController
  def new
    @thing = <%= class_name %>.new
  end
end
```

如果我们改用`NamedBase`的`file()`方法，生成器只会简单地复制源文件并将其放置到目标文件。`file()`和`template()`两个方法都支持用于设置生成文件权限的参数，以及自动创建shebang行（那个神奇的UNIX shell脚本第一行，告诉操作系统应该使用哪个程序来执行该脚本）。因此，对于一个旨在执行的脚本，可以这样做：

```ruby
m.file "bin/source_script",
"scripts/generated_script",
:chmod => 0755,
:shebang => "/some/weird/path/to/ruby"
```

此代码将为脚本设置公开读取和执行权限，并将其第一行设置为：

```
#!/some/weird/path/to/ruby
```

除了这些参数外，`template()`方法还可以接受一个包含局部赋值（assigns）的哈希，类似于Action View的普通ERb模板。因此，例如，以下代码：

```ruby
m.template "source_file.rb",
"destination_file.rb",
:assigns => { :name_for_class => "HelloWorld" }
```



## 配方 45. 使用自定义生成器进行自动化开发

将把本地变量 `name_for_class` 的值绑定为 "HelloWorld"，供模板文件内部使用。由于模板是由 ERb 处理的，如果我们的源文件是一个包含在应用程序执行时调用的动态代码片段的 ERb 模板，我们可能会遇到问题。例如，在 .rhtml 源文件中插入片段 `<%= flash[:notice] %>` 将导致在生成文件名时，`flash[:notice]` 中的替换值会被生成，这显然不符合我们的意图。为了防止此类情况，.rhtml 模板可以使用双百分号来禁用这些标签，例如 `<%#= flash[:notice] %>`。这些标签在生成 .html 文件时，将被替换为仅包含单个百分号的等效标签。

在结束我们对清单文件的概览时，让我们看看 `directory()` 和 `readme()` 方法的调用。调用 `directory()` 方法会告知生成器需要创建一个由相对路径指定的目录。在我们的例子中，需要为视图模板创建相应的目录，以便将它们写入其中。`readme()` 方法允许生成器的创建者定义一个或多个文本文件，这些文件将在代码生成过程中显示在屏幕上。

例如，如果在生成后需要自行采取一些操作，以便在 Tumblelog 中创建一种新类型的帖子，我们可以指定一条消息（保存在文件 `templates/POST_GENERATION_REMINDER` 中），该消息将在生成过程结束时显示在屏幕上。

现在生成器已安装，我们可以从应用程序的根目录调用它。如果需要创建一种新类型的帖子，允许上传音频文件，可以为此类型生成以下结构：

```
chad> ruby script/generate tumblepost SoundClip
      create app/controllers/sound_clip_controller.rb
      create app/models/sound_clip.rb
      create app/views/sound_clip
      create app/views/sound_clip/_form.rhtml
      create app/views/sound_clip/_view.rhtml
      readme POST_GENERATION_REMINDER
```

请记住根据你的任务调整自动生成的视图！

#### 讨论

代码生成是一个有争议的话题。如果生成器中存在某个缺陷，它会被广泛传播，这将使得在缺陷被发现时难以修复。你会认为找到的缺陷已修复，而实际上它可能是众多缺陷中的一个。在选择使用代码生成器和选择在程序代码执行期间以更明确的方式创建相同内容之间，存在某种合理的界限。

那么，如果需要一个用于创建数据库表的生成器呢？Rails 生成器支持创建 Active Record 迁移。如果使用 `migration_template()` 方法，生成器将足够智能，可以找到最后一个可用迁移的编号，并为新迁移分配相应的名称。方法调用如下所示：

```ruby
m.migration_template "db/migrations/migration_template.rb", "db/migrate"
```

与 `template()` 方法不同，使用 `migration_template()` 时，第二个参数不指定目标文件的完整路径。只指定目标目录，`migration_template()` 会自行创建文件名。

> **另请参阅** 如果你安装了 RubyGems 包，请尝试运行以下命令：
> `gem search -r generator`
> 你将看到许多被创建并作为 gem 包部署的 Rails 生成器列表。这不仅是学习创建自己的生成器的绝佳示例来源，而且其中可能以某种形式存在你需要创建的那些生成器。安装其中一些生成器并尝试使用它们。一些对你有用的东西已经存在了。

### 配方 46. 核心代码的持续构建

#### 问题

你或你团队中的某人在提交软件代码前，可能无意中忘记了对其进行测试。或者，你可能忘记将某个重要文件添加到版本安装系统中，从而将“黄金”版本的应用程序置于无法工作的状态。

#### 原料

- 外部模块 `continuous_builder`，可以从 Rails 应用程序的根目录通过以下命令安装：

```
chad> ruby script/plugin install continuous_builder
+ ./continuous_builder/README.txt
+ ./continuous_builder/lib/continuous_builder.rb
+ ./continuous_builder/tasks/test_build.rake
```

- 本配方需要源代码由 Subversion 版本控制系统 (http://subversion.tigris.org) 管理。如果由于某种原因该版本控制系统不适合，请尝试使用 Damage Control 系统 (http://dev.buildpatterns.com/trac/wiki/DamageControl)。

#### 解决方案

隐藏在 Rails 外部模块目录中的这个小巧而出色的程序，提供了跟踪 Subversion 存储库状态并在有人向其提交代码时运行块和功能测试的可能性。在类似的持续代码构建系统中这并不新鲜，但正是这个系统因其简单易用而名列前茅。由 Rails 核心开发人员 David Heinemeier Hansson 和 Tobias Lütke 创建的外部模块 Continuous Builder 是一个简单的 Rake 任务，它会在每次向源代码存储库提交时执行，并将所有异常结果发送到你选择的电子邮件地址。

在适当的指导下（当然，本配方就是指导），这个模块很容易进行配置。假设它已经安装并位于应用程序的 `vendor/plugins` 目录中，首先让我们关注 Subversion 的安装。

Continuous Builder 模块必须作为拦截器安装在 Subversion 服务器中。要安装它，你需要对存储你的应用程序的活动存储库拥有访问权限。如果不知道存储库的位置，请向设置它的人寻求帮助。在存储库目录中，你会找到一个名为 `hooks` 的子目录。在那里找到一个名为 `post-commit` 的文件。如果该文件不存在，可以使用任何文本编辑器创建它。

该文件的初始内容应如下所示：

```sh
#!/bin/sh
DEVELOPERS=chad@chadfoley.com
BUILDER=`'Continuous Builder' <cb@chadfowler.com>`
BUILD_DIRECTORY=/path/to/build_directory
APP_NAME=MyApp
RAKE=/usr/local/bin/rake

cd $BUILD_DIRECTORY/my_app_under_svn && \
    $RAKE -t test_latest_revision NAME="$APP_NAME" \
                                       RECIPIENTS="$DEVELOPERS" \
                                       SENDER="$BUILDER" &
```

当然，你需要根据你的应用程序和环境调整其内容。`DEVELOPERS` 的值应为一个以逗号分隔的电子邮件地址列表，用于在构建失败时接收消息。每次向存储库提交代码时，Continuous Builder 都会访问你在 `BUILD_DIRECTORY` 指定的目录，运行 Subversion 更新，然后执行你指定的测试。当你决定了这个目录的位置后，创建它并将你的代码复制（svn co）进去。你*不应*将 `BUILD_DIRECTORY` 指定的目录用于开发。

`APP_NAME` 为你的应用程序提供一个唯一名称，Continuous Builder 在发送关于问题的电子邮件时会以此标识它。最后，`RAKE` 将指定 Rake 可执行文件的完整路径。出于安全考虑，Subversion 在执行拦截器时使用空环境，因此这里需要指定绝对路径。

保存文件后，需要确保 Subversion 的启动进程能够执行它。如果 Subversion 作为 Apache 的模块运行，它在启动后将使用 Apache 作为服务器（`ps aux|grep httpd` 可能会向你显示这一点，如果你自己弄不明白的话）。你还必须确保你在 `BUILD_DIRECTORY` 指定的目录对同一个用户可读可写。

如果你跳过了上一段，请返回并务必阅读。Subversion 并不太关心在其拦截器中发送错误消息。如果你向你的应用程序提交了更改，但 Subversion 服务器似乎没有任何反应，那么你可能存在访问权限问题。

现在，进入 `BUILD_DIRECTORY` 指定的目录，并确保你可以成功运行测试。只要你的原始 Rakefile 没有经过重大修改，运行空的 `rake` 命令应该会执行测试。请记住：如果应用程序使用数据库，那么要运行测试，必须能够访问该数据库（以及正确配置的 `database.yml` 文件）。如果测试运行正常，让我们测试一下提交拦截器。回到开发环境，在测试中进行一些更改，使其故意失败。与其修改现有的测试方法，我更倾向于添加一个具有以下内容的新测试方法：

```ruby
def test_check_to_see_if_the_post_commit_hook_is_listening
  assert false
end
```

运行测试并观察它们失败。现在将代码提交到存储库。几分钟后，你应该会收到来自 `BUILDER` 设置中指定地址的电子邮件，告知构建失败（图 5.2）。收到消息后，删除有问题的测试并提交所做的更改。现在你应该会收到一封电子邮件，告知构建已修复。

如果你想以这种方式跟踪多个应用程序，可以在 `post-commit` 文件末尾为你打算进行自动构建的每个应用程序添加以下行：

```sh
cd $BUILD_DIRECTORY/my_other_app_under_svn &&
  $RAKE -t test_latest_revision NAME="Other Application Name" \
    RECIPIENTS="$DEVELOPERS" \
    SENDER="$BUILDER" &
```

现在，当这一切都运行起来后，你和你的同事就可以安心回家，而不会有那种担心遗漏了什么的隐隐不安的感觉。

#### 讨论

那么，如果故意制造的构建失败没有检测到任何电子邮件消息，该怎么办？



很遗憾，Subversion 中的提交后钩子（post-commit hooks）通常不会主动报告任何异常。它们往往保持沉默，让你对发生的情况感到困惑。

![图 5.2. 持续构建系统会向你发送邮件通知](img/b84f700fea07c0546b1a59952b790fb7_162_0.png)

如果这种情况发生，首先请检查你是否拥有提交后钩子的执行权限。确保它是由启动 Subversion 的用户执行的。然后尝试手动运行它，以确认没有明显的错误：

```
chad> ./post-commit
```

接下来，找到 Subversion 为你的应用程序在服务器上分配的目录，并查看其中是否存在名为 `log/last_build.log` 的文件。如果该文件不存在，那么持续构建器（Continuous Builder）很可能未被调用，或者在过程的早期就出现了问题。如果该文件*存在*且包含带有 `failed` 标记的文本，那么可以确定提交后钩子正在运行，但邮件发送出现了问题。在这种情况下，如果可能，请使用启动 Subversion 的用户名登录系统（或使用 `sudo` 成为该用户），并尝试手动运行 `rake` 命令：

```
rake -t test_latest_revision NAME=MyApp \
      RECIPIENTS=youremail@example.com \
      SENDER=youremail@example.com
```

如果这仍然无法揭示问题所在，请检查垃圾邮件过滤器，以确保邮件未被过滤。如果确认问题出在提交后钩子中，获取错误信息的唯一方法是将过程输出重定向到日志文件。可以在提交后钩子的最后一行进行如下更改：

```
cd $BUILD_DIRECTORY/my_app_under_svn &&
$RAKE -t test_latest_revision NAME="$APP_NAME" \
                          RECIPIENTS="$DEVELOPERS" \
                          SENDER="$BUILDER" 2>
/tmp/post-commit.log
```

这样，在下次提交后，所有错误输出都将被定向到文件 `/tmp/post-commit.log`。如果你仍然无法找到问题的原因，Subversion 的常见问题解答¹中有一个关于调试提交后钩子的部分，可能会有所帮助。

### 配方 47. 获取未处理异常的通知

#### 问题

你坚信自己能够在处理特定操作的异常与允许错误在运行时环境中暴露之间取得务实的平衡。你*相信*大多数关键错误已被考虑在内，未处理的异常在应用程序运行期间*会*很少见。然而，你希望对这些情况有所防范，并希望了解所有未被发现的异常情况，即使这并不总是正常运行后出现的延迟。

#### 材料

-   外部模块 `exception_notification`，可以从 Rails 应用程序的根目录安装：
    ```
    chad> ruby script/plugin install exception_notification
    ```
-   Rails 1.1 或更高版本。

#### 解决方案

当一个操作导致未处理的异常时，Action Controller 会调用其 `rescue_action_in_public()` 方法。在 Rails 1.0 中，该方法的实现如下：

```
def rescue_action_in_public(exception)
    case exception
    when RoutingError, UnknownAction then
        render_text(IO.read(File.join(RAILS_ROOT, 'public', '404.html')),
        "404 Not Found")
    else
        render_text "<html><body><h1>Application error (Rails)</h1></body></html>"
    end
end
```

> ¹ http://subversion.tigris.org/faq.html#hook-debugging.

你可能在应用程序 URL 拼写错误或创建了导致未处理异常的代码时见过此方法的消息。这个方法并不乐于助人，也没有提供任何关于具体发生了什么的信息。好在你的应用程序中可以修改此方法的行为。可以添加代码，在发生某种故障时发出通知，该通知可以配置为符合你应用程序的主要内容。让我们做个实验，看看它是如何工作的，创建一个我们自己的版本。
由于我们是在开发模式下进行此操作，首先需要配置应用程序，使其*不将*所有请求视为本地请求。Rails 环境会区分本地和非本地请求，因此它可以在开发过程中（通常根据回送 IP 地址 127.0.0.1）向程序员透露其秘密，但在部署给所有用户时会隐藏其内部细节。而我们希望在实验中让 Rails 在开发模式下的行为与生产模式下相同。也就是说，我们希望没有一个请求是本地的。首先，打开 `config/environments/development.rb` 文件，找到以以下片段开头的行：

```
config.action_controller.consider_all_requests_local
```

将此变量的值设置为 `false`。
现在可以进入选定的控制器并添加以下代码：

```
def local_request?
    false
end
```

这段代码以一种相当巧妙但完全合适的方式替换了 `ActionController::Base` 中的 `local_request?` 方法。实验结束后，我们将删除此代码，因此这种小把戏对我们来说是完全可以接受的。
然后，在同一文件中添加以下方法的定义：

```
def rescue_action_in_public(exception)
    render :text => "发生了一些不好的事情。"
end
```

最后，我们需要创建一些有问题的代码来演示错误处理。下面这个操作可以帮助我们：

```
def boom
  raise "boom!"
end
```

现在可以启动应用程序并访问 `boom` 操作对应的 URL。你应该会看到一个空白页面，上面写着：“发生了一些不好的事情”。

那么，现在你可以想象如何增强此方法，将所有诊断信息整合在一起，并以电子邮件的形式发送给你。你可能希望在其中包含传递给操作的所有参数、会话中的一些数据、当前环境的详细信息以及任何有意义的跟踪结果，并且所有这些都以格式良好的形式呈现，以便在出现问题时更易于阅读。

仿佛听到了你所有的愿望，Rails 核心开发人员 Jamis Buck 已经为你完成了所有这些工作。你将在 Rails 的主要外部模块仓库中找到 Exception Notifier。如果尚未安装，现在就应该安装。

首先，我们需要从控制器中删除实验代码。保留 `boom()` 方法（我们将用它来演示 Exception Notifier 的工作），并删除 `rescue_action_in_public()` 和 `local_request?()` 方法。现在，在同一个控制器中，在类定义行之后再添加两行：

```
include ExceptionNotifiable
local_addresses.clear
```

Rails 的模块加载器会找到并为我们加载该模块。因此，这两行就是 Exception Notifier 开始处理你控制器中的异常所需的全部内容。`local_addresses.clear` 调用的目的相当于之前替换的 `local_request?()` 方法。一旦我们看到通知器正常工作，`local_addresses.clear` 的调用将被删除。

再花一点时间进行配置，就可以全部测试了。在编辑器中打开应用程序中的 `config/environment.rb` 文件，并在末尾添加以下几行：

```
ExceptionNotifier.exception_recipients = %w(你的邮箱@你的域名.com)
ExceptionNotifier.sender_address =
  %("Application Error" <你的邮箱@你的域名.com>)
ExceptionNotifier.email_prefix = "[应用程序名称]"
```

此代码分别设置接收错误通知的人员、发件人是谁以及邮件主题行的开头。请务必将这些值替换为你自己的电子邮件地址和应用程序名称。如果你不知道在发件人地址（`sender_address`）中填写什么，可以填写你自己的电子邮件地址。进行这些更改后，请重新启动 Rails 应用程序以使更改生效。



### 食谱 48. 创建自定义 Rake 任务

#### 问题

软件开发充满了重复、枯燥且因此容易出错的任务。即使在 Rails 极其高效的开发模式下，开发任何复杂应用时，总会发现有 *一部分* 工作最好是自动化完成。而谈到自动化，Rails 预设的道路是指向使用吉姆·韦里奇 (Jim Weirich) 的 Rake。

Rails 自带了一系列有用的 Rake 任务。如何向其中添加你自己的任务？

#### 解决方案

Rake 与早期的 make 类似，是一个主要目的在于自动化软件构建过程的工具。与 make 不同，Rake 使用 Ruby 编写，其命令语言也是纯粹的 Ruby。作为 Rake 的简要介绍，我们将探讨两个简单的、与 Rails 无关的 Rake 任务，以展示 Rake 的基本工作原理。

假设你维护一个网站，该网站存储了一个按乐器类型和音乐流派分类的爵士音乐家目录，网站访问者可以浏览内容并发现他们以前不了解的音乐家。你希望该网站承担一个次要任务：将浏览到的以逗号分隔的文本文件转换为 XML 格式，并上传到你的 Web 服务器以进行后续处理。这个任务是自动化的良好候选对象。Rake 的命令需要在 `Rakefile` 中定义。按照约定，如果你在调用 `rake` 命令时没有指定文件名，Rake 会自动在当前目录中查找名为 `Rakefile` 的文件。否则，你可以通过 `-f` 参数告诉 rake 加载哪个文件。以下是一个用于处理我们音乐家列表的简单 `Rakefile` 示例：

CreatingYourOwnRakeTasks/SimpleRakefile

```
第 1 行 desc "如果 musicians.csv 发生更改，则将其转换为 musicians.xml。"
-     file 'musicians.xml' => 'musicians.csv' do |t|
-       convert_to_xml(t.prerequisites.first, t.name)
-     end
5   require 'rake/contrib/sshpublisher'
-   desc "将音乐家列表 XML 文件上传到 Web 服务器以供后续处理。"
-   task :upload => 'musicians.xml' do |t|
-           puts "正在传输 #{t.prerequisites.last}..."
10          publisher = Rake::SshFilePublisher.new(
-               "www.chadowler.com" ,
-               "/var/www/html/jazz_people" ,
-               File.dirname(__FILE__),
-               t.prerequisites.first)
15          publisher.upload
-           end
-
-       task :default => :upload
```

简而言之，这个 `Rakefile` 会检查 `musicians.csv` 文件是否发生更改，如果发生了，则将该文件转换为 XML。然后，它会将新的 `musicians.xml` 文件上传到服务器。假设所有这些代码都保存在一个名为 `Rakefile` 的文件中，你可以在命令行中输入 `rake` 来触发这一系列操作。现在让我们分析这是如何工作的。在第 8 行，我们定义了一个名为 `upload` 的 Rake 任务。这个名称是我们用来告诉 `rake` 命令在启动时该做什么。定义 Rake 任务时，在名称之后可以额外定义一个或多个依赖项。在本例中，我们声明了对 `musicians.xml` 文件的依赖。这是我们的程序将上传到 Web 服务器的文件。在第 9 行，我们看到对任务所属方法 `prerequisites()` 的引用。不出所料，它指的是在任务定义中指定的先决条件（prerequisites）列表——在本例中就是 `musicians.xml` 文件。

任务和依赖关系构成了 Rake 的工作基础。第 8 行定义的依赖关系所扮演的角色远不止是对文件名的静态引用。由于我们在第二行声明了 `file` 任务，现在我们的 `musicians.xml` 文件依赖于另一个名为 `musicians.csv` 的文件。简单来说，`Rakefile` 中的描述是：在上传文件之前，需要确保 `musicians.xml` 尚未过时。只有当 `musicians.xml` 的最后处理时间是在 `musicians.csv` 最后更新时间之后，该文件才被视为未过时。Rake 所属的 `file()` 方法会自动创建一个任务来帮我们检查文件的创建时间。如果 `musicians.csv` 比其 XML 对应文件更新，那么根据其内容，在第 3 行将创建一个新的 `musicians.xml` 文件。（`convert_to_xml()` 方法也在 `Rakefile` 的某处定义，但出于简洁考虑，在示例中未包含。）

在最后一行声明 `upload()` 任务将被用作默认任务，这意味着如果在不带参数的情况下调用 `rake` 命令，该任务将被执行。

调用 `desc`（例如在第一行声明）为每个任务的目标提供描述。它执行两个功能：在阅读 `Rakefile` 内容时作为静态注释，以及当 `rake` 命令需要列出所有可用任务时输出描述：

```
chad> rake -tasks
rake musicians.xml # 如果 musicians.csv 发生更改，则将其转换为 musicians.xml。
rake upload # 将音乐家列表 XML 文件上传到 Web 服务器以供后续处理。
```

如果我们需要创建一个包含以下内容的 `musicians.csv` 文件：

CreatingYourOwnRakeTasks/musicians.csv

```
    Albert, Ayler, Saxophone
    Dave, Douglas, Trumpet
    Bill, Frisell, Guitar
    Matthew, Shipp, Piano
    Rashid, Ali, Drums
    William, Parker, Bass
```

那么调用 `upload` 任务后，将产生以下输出信息：

```
    chad> rake
    (in /Users/chad/src/FR_RR/Book/code/CreatingYourOwnRakeTasks)
    正在将 musicians.csv 转换为 musicians.xml...
    正在传输 musicians.xml...
    scp -q ./musicians.xml www.chadfowler.com:/var/www/html/jazz_people
```

但如果我们立即再次运行该任务，将会看到以下内容：

```
    chad> rake
    (in /Users/chad/src/FR_RR/Book/code/CreatingYourOwnRakeTasks)
    正在传输 musicians.xml...
    scp -q ./musicians.xml www.chadfowler.com:/var/www/html/jazz_people
```

因为 `musicians.xml` 文件尚未过时，`rake` 命令跳过了其生成过程，直接开始上传。那么，现在我们知道如何定义依赖于其他 Rake 任务的 Rake 任务，以及如何使文件生成依赖于其他文件。虽然我们当然没有涵盖 Rake 的每一个细节，但由于这里使用 Ruby 作为命令语言，我们的知识已经足够让我们立即开始创建自己的任务。假设我们决定使用 Rails 重写爵士音乐家数据库，并且希望简单地将 CSV 文件中的记录插入数据库，而不是生成和传输 XML 文件。我们有一个 `Musician` 模型，具有字符串属性：名字 (`given_name`)、姓氏 (`surname`) 和乐器 (`instrument`)。让我们以之前的示例为基础，使其与 Rails 一起工作。

首先想到的可能是需要编辑位于应用程序根目录下的 Rails 生成的 `Rakefile`，并向其中添加我们的任务。然而，为了避免代码重复，Rails 开发者将其 Rake 任务分开，并将其放入随 Rails 环境分发的外部文件中。打开 `Rakefile`，你会发现它几乎是空的，只包含一个初始注释，指示将自定义任务放入应用程序所属的 `lib/tasks` 目录。当调用 Rails 生成的 Rakefile 时，Rails 环境会自动加载该目录下所有扩展名为 `.rake` 的文件。这样，现有内容的更新...

现在，如果你访问 `boom` 动作，你将看到应用程序的 `public/500.html` 页面，而在后台，你的收件箱中应该会收到一封类似图 5.3 所示的电子邮件消息。

#### 讨论

如果出于某种原因你没有收到电子邮件，请告知 Rails 不要对发送失败保持沉默。在编辑器中打开 `config/environments/development.rb` 文件，找到设置 `config.action_mailer.raise_delivery_errors` 值的行。将其设置为 `true` 并重启应用程序。下次调用 `boom` 动作时，你就能在浏览器屏幕上看到关于所有电子邮件发送错误的报告。



在 Rails 中，创建主要的 Rake 任务会简化，并且文件冲突的可能性大大降低。让我们在应用程序的根目录下创建自己的 Rake 任务，文件名为 `lib/tasks/load_musicians.rake`：

```
desc "Загрузка сведений о музыкантах и их инструментах в базу данных."
task :load_musicians => 'musicians.csv' do |t|
  before_count = Musician.count
  File.read(t.prerequisites.first).each do |line|
    given_name, surname, instrument = line.split(/,/)
    Musician.create(:given_name => given_name,
                    :surname => surname,
                    :instrument => instrument)
  end
  puts "Loaded #{Musician.count - before_count} musicians."
end
```

这是一个相对简单的任务。它的执行取决于 `musicians.csv` 文件的存在，其内容被读取，并为每一行创建一个新的 `Musician` 记录。任务执行完成时会输出加载的记录数量。不幸的是，运行这个任务不会达到预期的结果：

```
chad> rake load_musicians
(in /Users/chad/src/FR_RR/Book/code/CreatingYourOwnRakeTasks)
rake aborted!
ActiveRecord::ConnectionNotEstablished
```

看来，我们没有连接到数据库。此外，仔细想想，我们并没有告诉 Rake 任务应该连接到哪个具体的数据库。在普通的 Rails 应用程序中，这些都是由环境设置管理的。幸运的是，Rails 开发者为我们提供了一种创建依赖于 Rails 环境的 Rake 任务的方法。我们的直觉告诉我们，这个问题可以通过名为 `:environment` 的 Rake 依赖关系来解决。让我们将 `:environment` 添加到我们任务的依赖列表中：

```
desc "Загрузка сведений о музыкантах и их инструментах в базу данных."
task :load_musicians => ['musicians.csv', :environment] do |t|
  before_count = Musician.count
  File.read(t.prerequisites.first).each do |line|
    given_name, surname, instrument = line.split(/,/)
    Musician.create(:given_name => given_name,
                    :surname => surname,
                    :instrument => instrument)
  end
  puts "Loaded #{Musician.count - before_count} musicians."
end
```

有了 `musicians.csv` 文件，任务将正常执行：

```
chad> rake load_musicians
(in /Users/chad/src/FR_RR/Book/code/CreatingYourOwnRakeTasks)
Loaded 6 musicians.
```

很好。但目前我们的应用程序还很原始，我们将继续开发它。那么，如果我们的数据模型经常发生变化怎么办？首先，我们需要让我们的文本文件解析和加载逻辑变得更智能一些。下面是一个改进版本的任务，它能更好地适应变化。假设文件的第一行包含列名，这些列名对应于文件其余内容中的值。

```
desc "Загрузка сведений о музыкантах и их инструментах в базу данных."
task :load_musicians_enhanced =>
['musicians_with_column_names.csv', :migrate] do |t|
    before_count = Musician.count
    lines = File.read(t.prerequisites.first).split("\n")
    # Strip white space
    attributes = lines.shift.split(/,/).collect{|name| name.strip}
    lines.each do |line|
        values = line.split(/,)
        data = attributes.inject({}) do |hash,attribute|
            hash[attribute] = values.shift
            hash
        end
        Musician.create(data)
    end
    puts "Loaded #{Musician.count - before_count} musicians."
end
```

现在我们可以更灵活地处理文件拆分，甚至可以向文件添加新列。当然，添加这些列需要相应地更新数据库。如果数据模型由 Active Record 迁移管理，我们可以通过将任务 `:migrate` 添加到任务依赖列表中，从而省去不断记住更新的麻烦。由于任务 `:environment` 已经初始化了 Rails 环境，我们可以用 `:migrate` 依赖替换 `:environment` 依赖。现在，每次运行任务 `:load_musicians_enhanced` 时，都会首先更新数据库架构！

> **另请参阅** Martin Fowler 在其网站上发布了一篇关于 Rake 的精彩介绍：http://www.martinfowler.com/articles/rake.html。

### 配方 49. 处理时区

#### 致谢

我要感谢 Rails 核心开发者 Jamis Buck 和 Scott Barron 对本配方的贡献和创意。

#### 问题

Web 应用程序虽然物理上位于一个地方，但通常需要满足全球用户的需求。在桌面应用程序或小型纯企业内网中使用的日期感知和展示方式，不适合分散在世界各地的用户。

如何在 Rails 应用程序中存储、检索和显示日期，以符合用户的时区？

#### 解决方案

支持时区主要有两种方式。一种是将日期存储在用户的时区中，并在需要相对于其他用户日期或系统时间进行计算时（这两个类别可能属于其他时区），进行无形的转换。另一种是将所有日期相对于一个时区存储，并根据每个用户的基础，将所有与日期相关的用户交互转换到相应的时区。

尽管对于*本地*时间的表示方式，在不同时区我们有许多想法，但如果不去探讨形而上学的辩论，实际上我们地球上的时间是一个集中化的概念。只有一个当前时间。区别仅在于我们如何根据自己的位置来表达它。您可以将时区类比为文件系统中的符号链接或数据库中的规范化数据结构。时间只有一个，而时区提供了对这个时间的符号化、本地化的表示。

因此，我们将选择这种方式来存储时间。更准确地说，我们将存储格林威治时间，也就是以其缩写 UTC（协调世界时）而闻名的时间。

由于时间存储在 UTC，我们需要两件事：以某种方式了解我们用户的时区，并找到在用户使用我们的应用程序时，将本地时间转换为 UTC 以及从 UTC 转换回来的方法。

让我们为了演示目的创建一个简单的应用程序，它可以提醒用户他们的事务。我们需要创建表示用户及其任务的模型。从数据库架构开始，我们为简化版的应用程序创建一个迁移：

```
class AddUsersAndTaskRemindersTables < ActiveRecord::Migration
  def self.up
    create_table :users do |t|
      t.column :name, :string
      t.column :time_zone, :string
    end

    create_table :task_reminders do |t|
      t.column :user_id, :integer
      t.column :due_at, :datetime
      t.column :description, :text
    end
  end

  def self.down
    drop_table :users
    drop_table :task_reminders
  end
end
```

从迁移中可以看出，用户有一个名称和一个时区（`time_zone`）。从列名可以推断，我们还在用户和任务提醒之间建立了 `has_many()` 的一对多关系。以下是与模型对应的文件内容：

```
class User < ActiveRecord::Base
  has_many :task_reminders, :order => "due_at"
end
```

```
class TaskReminder < ActiveRecord::Base
  belongs_to :user
end
```

模型建立后，让我们看看 `users` 表的 `time_zone` 属性。其中存储了什么？由于我们打算相对于 UTC 查看本地时间，并将其（也就是进行数学运算）转换为 UTC 以及从 UTC 转换回来，也许最好存储时区相对于 UTC 的偏移量，以便在需要转换时，只需加上或减去该值。有一种诱惑是将 `time_zone` 列的类型设为 `integer`，并将偏移量以秒为单位直接存储在 `users` 表中。问题在于，仅有一个偏移量是不够的。以美国使用的山地时区、亚利桑那州时区和墨西哥奇瓦瓦州的时区为例。这三个时区具有相同的偏移量（UTC -7小时）。但这是三个不同的时区。不要强迫墨西哥用户为自己的时区选择“山地时区”。他们不知道那是什么。更糟糕的是，在亚利桑那州，与山地时区和奇瓦瓦州不同，不实行夏令时。因此，在夏季月份，他们的时间转换实际上与其他地方不同。



### 技巧 50. 保持在技术前沿（Rails 开发）

#### 问题

促使开发者积极使用像 Rails 这样新颖、先进框架的因素之一，在于它自身的持续演进。每天都会有新的特性被加入，各种缺陷也会被修复。

那么，如何在应用中利用新特性所带来的优势呢？

#### 解决方案

主要有三种方法可以让你的应用保持在 Rails 开发的最前沿。

在 Rails 中，为了始终领先一步，它假设你的应用由 Subversion 版本控制系统管理。为此，需要利用 Subversion 的 `svn:externals` 属性，将 Rails 的代码库设置为一个外部模块。这个属性被配置到你代码库中的某个目录，告诉 Subversion 在更新该目录时，需要从外部的 Rails 代码库中拉取指定的子目录。这有点类似于为你的版本控制系统设置一个符号链接。

要配置你的应用以使用 Edge Rails（Rails 开发团队的术语），请进入应用的 `vendor/` 目录并执行以下命令：

```
chad> svn propset svn:externals \
  "rails http://dev.rubyonrails.org/svn/rails/trunk" .
```

现在，你已经告知 Subversion，在下一次更新你的工作副本时，它需要将主 Rails 代码库的内容与 `vendor/rails` 目录进行核对。只需在应用根目录下简单地执行 Subversion 更新命令，就能安装 Edge Rails，这意味着你的 Rails 安装在最后一次更新源代码树时，是当时最新的版本。

```
chad> svn up
Fetching external item into 'rails'
A  vendor/rails/cleanlogs.sh
A  vendor/rails/release.rb
```

## 技巧 49. 处理时区 (Dealing with Time Zones)

#### 问题

因此，我们将不存储偏移量，而是存储时区的名称，并显示其相对于 UTC 的正确偏移量。例如，美国落基山脉地区的时区将被称为“Mountain Time (US & Canada)”。现在我们只需要弄清楚从哪里获取这些映射关系以及如何存储它们。

#### 解决方案

事实证明，在安装了 Rails 的环境中，你已经拥有了所有必需的映射关系。ActiveSupport 环境为你提供了一个名为 `TimeZone` 的类，它存储了一个庞大的列表，涵盖了世界上几乎所有使用的时区，并且能够将指定时区的时间转换为 UTC，反之亦然。

让我们在 Rails 控制台中测试 `TimeZone` 的工作方式：

```
chad> ruby script/console
>> TimeZone.all.size
=> 142
>> TimeZone["Wellington"]
=> #<TimeZone:0x22df354 @name="Wellington", @utc_offset=43200>
>> now = Time.now
=> Thu Feb 09 09:13:11 MST 2006
>> time_in_wellington = TimeZone["Wellington"].adjust(now)
=> Fri Feb 10 04:13:11 MST 2006
>> TimeZone["Wellington"].unadjust(time_in_wellington)
=> Thu Feb 09 09:13:11 MST 2006
```

因此，从这个例子可以看出，如果我们知道用户位于惠灵顿时区，我们就可以获得相应的 `TimeZone` 实例的引用，并轻松地将时间调整到惠灵顿时间，反之亦然。了解这一点后，我们就可以在我们的技巧中将各个模型部分组合起来。假设我们有一个 `due_date` 对象，其数据类型为 `Time`，它是在用户配置的时区（例如，本例中为新德里）中创建的。在创建新的提醒（`TaskReminder`）之前，我们需要先将时间转换为 UTC。而如果我们需要为用户提取和显示这个时间，则需要进行反向转换。下面是如何实现：

```
chad> ruby script/console
>> u = User.create(:name => "Chad", :time_zone => "New Delhi")
=> #<User:0x22dbb28 @attributes={"name"=>"Chad", "id"=>1,
     "time_zone"=>"New Delhi"},
      ... @base=#<User:0x22dbb28 ...>, @errors={}>>
>> due_date # (imagine this was supplied by the user)
=> Sun Feb 19 10:30:15 MST 2006
>> utc_due_date = TimeZone[u.time_zone].unadjust(due_date)
=> Sat Feb 18 22:00:15 MST 2006
>> reminder = u.task_reminders.create(:due_at => utc_due_date,
     :description => "Return library books")
=> #<TaskReminder:0x227fb84 @attributes={"id"=>1,
       "description"=>"Return library books",
       "due_at"=>Sat Feb 18 22:00:15 MST 2006, "user_id"=>1}, ...
       @errors={}>>
>> # Then, to display to the user:
?> puts "Task '#{reminder.description}' due at \
                #{TimeZone[u.time_zone].adjust(reminder.due_at)}"
Task 'Return library books' due at Sun Feb 19 10:30:15 MST 2006
```

看起来似乎并不太难，对吧？但 `TimeZone` 转换代码看起来有些笨拙。可以通过使用 Active Record 中的 `composed_of()` 宏来彻底优化它。以下是新的 `User` 类定义：

```
DealingWithTimeZones/app/models/user.rb
class User < ActiveRecord::Base
    has_many :task_reminders, :order => "due_at"
    composed_of :tz,
               :class_name => 'TimeZone',
               :mapping => %w(time_zone name)
end
```

现在我们可以这样访问它：

```
chad> ruby script/console
>> u = User.find(:first)
=> #<User:0x2255dd4 @attributes={"name"=>"Chad", "id"=>"1",
    "time_zone"=>"New Delhi"}>
>> u.tz
=> #<TimeZone:0x22abba8 @name="New Delhi", @utc_offset=19800>
>> u.tz = TimeZone['Wellington']
=> #<TimeZone:0x22ab770 @name="Wellington", @utc_offset=43200>
>> u.tz.adjust(Time.now)
=> Fri Feb 10 05:43:51 MST 2006
```

现在只剩下找到一种方法，让每个用户都能选择自己的时区。我们可以使用 `TimeZone.all()` 方法构建一个选择列表。幸运的是，Rails 伸出了援手，提供了一个内置的辅助方法 `time_zone_select()`。以下是一个简单的视图，允许用户选择时区，并将其与其他数据一起存储：

```
DealingWithTimeZones/app/views/user/time_zone.rhtml
<% form_for :user, @user, :url => {:action => "update_time_zone"} do |f| %>
    <label for="time_zone">
        Выберите свой часовой пояс:
    </label>
    <%= f.time_zone_select :time_zone %><br />
    <%= submit_tag %>
<% end %>
```

请注意，在这个例子中，我们使用了 `form_for()` 方法，它需要 Rails 1.1 版本。
使用 `time_zone_select()` 生成的表单将如下所示：

![](img/b84f700fea07c0546b1a59952b790fb7_176_0.png)

在我们为应用添加了时区支持之后，立刻就能明白，控制器和视图中出现了大量用于时间转换的代码。重复是万恶之源，应该通过在 `ApplicationController` 类中加入以下方法来消除（假设 session 中存储了用户 id）：

```
DealingWithTimeZones/app/controllers/application.rb
class ApplicationController < ActionController::Base
  def user2utc(time)
    current_user.tz.unadjust(time)
  end

  def utc2user(time)
    current_user.tz.adjust(time)
  end

  def current_user
    User.find(session[:user])
  end
end
```

这些方法简化了控制器和视图，允许根据当前登录用户的时区来转换时间。

#### 讨论

当前的 `TimeZone` 实现不考虑夏令时。如果需要支持夏令时，由 Philip Ross 创建的 TZInfo gem 包可以提供这个功能。你可以通过命令 `(sudo) gem install tzinfo` 来安装它。TZInfo gem 包的运行速度比 Rails 内置的 `TimeZone` 类慢得多，因此最好只在确实需要考虑夏令时的情况下使用它。

Jamis Buck 也创建了一个插件，可用于连接 Rails 内置功能和 TZInfo 包。这个插件可以通过命令 `ruby script/plugin install tzinfo_timezone` 安装。被替换的 `TimeZone` 函数的工作方式与 Rails 内置的 `TimeZone` 类相同，只是应该分别调用 `local_to_utc()` 和 `utc_to_local()`，而不是 `adjust()` 和 `unadjust()`。



### 食谱第51号：在网站上使用RSS订阅源

#### 问题

RSS和Atom订阅源已无处不在。尽管它们最初是为了跟踪新闻而创建的，但现在它们也已成为应用程序的常见功能，提供涉及任何可能随时间更新内容的新闻源。应用程序提供RSS和Atom订阅源，以使用户能够跟踪评论、发布内容等。

#### 解决方案

当今获取信息主要有两种格式¹：RSS（Really Simple Syndication，或非常简单的信息获取方式）和Atom。虽然这些格式在技术上略有不同，但它们提供了相同的用户体验水平：RSS和Atom都允许通过XML渠道获取按时间顺序排列的信息源，这些源在网站上持续更新。

互联网上有大量资源²，详细描述了这些格式以及它们从架构角度如何工作，因此我们不想在这里讨论这些问题。只需说明一点，RSS和Atom这两种技术都包括生成XML文件的过程，该文件由特定类型的服务器生成，由一个或多个称为新闻**聚合器**的客户端消费并显示其内容（通常按逆时间顺序排列）。这些聚合器提供了一种简单、统一的方式来了解潜在大量网站上的变更。

因此，如果需要让网站生成适合由这些聚合器显示的内容，您需要朝着聚合器的方向来发布它。目前所有主要的新闻聚合器都支持RSS和Atom，因此对于本食谱，我们将专注于仅使用其中一种格式——RSS。创建RSS流时使用的概念与创建Atom流的概念极为相似，因此通过一些研究，您可以轻松地处理两者的创建。让我们停止空谈，开始制作信息流！作为示例，我们将创建一个流，提供有关添加到在线烹饪指南应用程序的新食谱的信息。用户将在每次添加或更新食谱时，有机会在其新闻聚合器上获取更新信息。让我们创建一个简单的模型，表示指南中的用户和食谱。

从定义数据库模式的迁移开始：

```ruby
# SyndicateYourSite/db/migrate/001_add_users_and_recipes.rb

class AddUsersAndRecipes < ActiveRecord::Migration
  def self.up
    create_table :users do |t|
      t.column :name, :string
      t.column :password, :string
    end

    create_table :recipes do |t|
      t.column :title, :string
      t.column :instructions, :text
      t.column :author_id, :integer
      t.column :created_at, :datetime
      t.column :updated_at, :datetime
    end

    create_table :ingredients do |t|
      t.column :recipe_id, :integer
      t.column :name, :string
      t.column :unit, :string
      t.column :amount, :float
    end
  end

  def self.down
    drop_table :ingredients
    drop_table :recipes
    drop_table :users
  end
end
```

该模式的主要思想是存在用户（他们是许多食谱的作者）和食谱（食谱由多种配料组成或根本不含配料）。尽管极其简单，但这个模式完全可行。以下是相关的模型代码：

```ruby
class User < ActiveRecord::Base
  has_many :recipes, :foreign_key => 'author_id'
end

class Recipe < ActiveRecord::Base
  belongs_to :author, :foreign_key => 'author_id', :class_name => 'User'
  has_many :ingredients
end

class Ingredient < ActiveRecord::Base
  belongs_to :recipe
end
```

---

¹ 实际上，RSS是Web领域许多政治潮流的主题，因此它至少分裂成三种变体。除了RSS 2.0，不必费心关注其他任何东西。
² http://en.wikipedia.org/wiki/Web_feed.

---

Rails环境中的`vendor/rails`目录扮演着特殊角色。加载应用程序时，`config/boot.rb`文件会检查该目录是否存在。如果存在，Rails将从该目录加载，而不是从已安装的gem包加载。在`vendor/rails`目录中，可以找到所有Rails核心组件的子目录：actionmailer、activerecord、actionpack、activesupport、railties和actionwebservice。

如果您不使用Subversion来管理应用程序代码怎么办？没关系。我们还有另外两种方法可以始终处于前沿并使用Edge。

如果您安装了Subversion客户端，您可以将主Rails存储库的状态检出到`vendor/rails`目录。请记住，如果您有一个结构正确的`vendor/rails`目录，您的应用程序将始终从该目录加载Rails，而不是从已安装的gem包加载，无论它最初安装在何处。

在`vendor/`目录中运行以下命令：

```
chad> svn co http://dev.rubyonrails.org/svn/rails/trunk rails
A rails/cleanlogs.sh
A rails/release.rb
A rails/actionmailer
A rails/actionmailer/test
A rails/actionmailer/test/mail_helper_test.rb
...
```

这种方法的缺点是，希望将Rails安装保持在现有的Edge级别需要显式运行`svn up`命令。此方法也无法在不同开发环境间迁移，因为必须在每台新计算机和使用它的每份应用程序副本上复制控制权。

如果要适应Rails不断发展的本质，阻力最小的路径显然是使用Subversion不仅管理Rails，还管理应用程序的源代码。

现在，Edge Rails启动后，有时可能需要其特定版本提供的稳定性。例如，您可能计划发布一个使用某些最新特性的演示版本，但需要排除因引入网络分发的Rails中的某个未知不兼容性而导致一切崩溃的风险。如果您启动了*可工作的*Edge Rails版本，则可以使用以下命令在应用程序中“冻结”该版本：

```
chad> rake freeze_edge
(in /Users/chad/src/FR_RR/Book/code/LivingOnTheEdge)
rm -rf vendor/rails
mkdir -p vendor/rails
mkdir -p vendor/rails/railties
A vendor/rails/railties/lib
A vendor/rails/railties/lib/rails_generator
A vendor/rails/railties/lib/rails_generator/commands.rb
…
```

当您准备好返回前沿时，可以使用`rake unfreeze_rails`命令来实现。

如果由于某些原因无法*安装*Subversion（更不用说使用该工具管理自己的代码），还有另一种方法保持在Rails开发的前沿：使用gem包的测试版。Rails开发团队在专门的测试服务器上定期发布gem包的更新，您可以使用RubyGems安装方法来安装这些测试版本：

```
chad> sudo gem install rails -s http://gems.rubyonrails.org
```

这不会让您处于Rails开发的*最*前沿，但对于那些希望比稳定版本稍领先一些，同时遵循他们熟悉的、基于RubyGems的常规安装过程的人来说，是一个简单的替代方案。

#### 讨论

处于前沿总是有风险的。在开发过程中，不仅会消除源材料中的旧缺陷，还会*引入*新的缺陷。更不用说，最好在稳定版本的Rails上部署应用程序。如果在开发环境中运行Edge或Beta Rails，可能会遇到其异常行为，而原因难以追踪。为了避免在应用程序调试上花费大量时间却毫无结果，在自己的工作机器上放一个提醒贴是个好主意，提醒内容应类似于：“你确定这不是Rails本身的缺陷吗？”*完全*无法工作的网络分发Rails版本极为罕见，但根据经验，非常令人沮丧的是浪费数小时寻找*自己的*错误，结果却发现是运行环境本身的错误。



## 食谱编号51：在网站上使用RSS订阅

我们希望通过创建RSS源获得什么？如果应用程序的主要用途是让用户能够分享食谱，那么我们希望添加一个信息流，允许我们的用户描述一个持续更新的新食谱和已更新食谱的流。在许多人如今承受的信息过载情况下，允许系统跟踪新内容的能力可以带来显著的改变。

首先，为服务新闻流创建一个单独的控制器。当然，为此*不必*创建专门的控制器，但在复杂的应用程序中，经常会遇到普通操作无法满足RSS源服务需求的情况。这里不需要应用同样的身份验证和授权规则（我们稍后会再提及这一点）。对于RSS源，不需要应用可能用于其他HTML操作的相同过滤器。归根结底，将这些操作分开会更简单、更清晰。

由于该网站将与信息订阅（feed）关联，控制器将获得一个具有双重含义的名称：FeedController。

```
chad> ruby script/generate controller Feed
exists  app/controllers/
    :
```

现在，让我们创建一个简单的操作，从数据库中选取最新的15个食谱，并将其命名为`recipes()`。这个操作将保持FeedController开放，以便将来可能需要服务其他流。

**SyndicateYourSite/app/controllers/feed_controller.rb**

```ruby
def recipes
    @recipes = Recipe.find(:all, :order => "updated_at, created_at",
                           :limit => 15)
    @headers["Content-Type"] = "application/rss+xml"
end
```

现在，最简单的工作已经完成。我们的FeedController控制器选取了要添加到信息流中的食谱。请注意，我们为此操作设置了内容类型值为`"application/rss+xml"`。这向HTTP客户端表明它们接收的是RSS，并可以做出相应反应。如今，RSS支持甚至出现在一些浏览器中，因此，如果告知客户端系统正在传输什么，我们就能获得它们相当得体的行为。

现在轮到创建信息流本身了，我们需要决定如何为其制作XML。

有三种相当不错的创建新闻源文件的方法。可以使用Ruby内置的RSS库，它为生成和解析RSS都提供了不错的、易于理解的API。可以选择另一种方式，创建一个ERb模板（扩展名为`.rhtml`的文件），该模板已预先格式化为RSS信息流，并使用Ruby代码片段的动态插入来生成食谱内容。最后，我们还可以利用XML Builder库，通过.rxml模板生成RSS信息流。

每种方法都有其优势。如果我们希望食谱尽可能与Atom兼容，那么使用Ruby内置的RSS库就必须排除。结果，我们只剩下ERb或XML Builder。就XML信息流而言，使用XML Builder会更直观，因此我们将继续使用这个库。

XML Builder模板与ERb模板一样，必须以它们提供视图的操作命名。以下是recipes.rxml模板的样子：

**SyndicateYourSite/app/views/feed/recipes.rxml**

```ruby
xml.instruct!
xml.rss "version" => "2.0",
    "xmlns:dc" => "http://purl.org/dc/elements/1.1/" do
  xml.channel do
    xml.title 'Recipes on Rails'
    xml.link url_for(:only_path => false,
                     :controller => 'recipes',
                     :action => 'list')
    xml.pubDate CGI.rfc1123_date(@recipes.first.updated_at)
    xml.description h("Recipes created for and by guys who shouldn't be cooking.")
    @recipes.each do |recipe|
      xml.item do
        xml.title recipe.title
        xml.link url_for(:only_path => false,
                         :controller => 'recipes',
                         :action => 'show',
                         :id => recipe)
        xml.description h(recipe.instructions.to_s)
        xml.pubDate CGI.rfc1123_date(recipe.updated_at)
        xml.guid url_for(:only_path => false,
                         :controller => 'recipes',
                         :action => 'show',
                         :id => recipe)
        xml.author h(recipe.author.name)
      end
    end
  end
end
```

如果您以前从未见过XML Builder模板，那么简而言之，XML Builder的工作原理是：所有这些方法，通过间接访问xml对象，最终生成同名的XML标签。标签获得传递给方法调用的值，如果传递了一个块，那么所有内部调用都会创建嵌套标签。

XML Builder模板是Ruby代码，作为Rails视图运行，这意味着您可以调用通常在您的.html文件中使用的那些出色的辅助方法。在此示例中，我们使用了Action View的url_for()方法。同样，可以轻松使用Rails内置或您在应用程序中定义的任何辅助函数。

我们不会过于详细地深入探讨RSS规范和新闻源中每个元素的含义。如果您愿意，可以访问 http://blogs.law.harvard.edu/tech/rss 阅读完整的RSS 2.0规范。这里我们只提供一个概览。

RSS源由频道组成。频道有自己的名称和URL、标题和描述。最重要的是，频道本身有元素，这些元素同样有URL、标题和描述，以及作者和创建时间戳。在我们的例子中，很明显这些元素就是食谱。

在简要了解了XML Builder和RSS之后，recipes.rxml模板的工作不言自明。一个您可能没有注意到的小但非常重要的细节是在url_for()方法中使用了:only_path参数。很容易忽略它，因为在日常的Rails开发中，很少需要它。该参数告诉Rails需要生成包含完整协议和主机名的URL，而不是在URL中仅使用相对路径。由于提供的信息将在我们的应用程序外部消费，相对路径将无法工作。

以下是生成的RSS信息流的简化示例：

**SyndicateYourSite/sample.xml**

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<rss version="2.0" xmlns:dc="http://purl.org/dc/elements/1.1/" >
    <channel>
        <title>Recipes on Rails</title>
        <link>http://myserver:2003/recipes/list</link>
        <pubDate>Fri, 03 Mar 2006 04:53:50 GMT</pubDate>
        <description>
            Recipes created for and by guys who shouldn't be cooking.
        </description>
        <item>
            <title>Рыбные консервы с жареным картофелем</title>
            <link>http://myserver:2003/recipes/show/6</link>
            <description>
                1. Open can. 2. Empty contents into bowl. 3. Serve.
            </description>
            <pubDate>Fri, 03 Mar 2006 04:58:42 GMT</pubDate>
            <guid>http://myserver:2003/recipes/show/6</guid>
            <author>David</author>
        </item>
    </channel>
</rss>
```

而以下是在RSS聚合器中完整信息流的样子：

![](img/b84f700fea07c0546b1a59952b790fb7_185_0.png)

现在，既然我们有了可用的信息流，我们自然希望告知所有人它的存在。当然，总有一个可靠的方法，就是在网站上放置一个大的、与信息流相关的RSS按钮。但还有一个巧妙的方法，可以帮助网页浏览器和聚合器自动发现可用的信息流。RSS自动发现标准，尽管它从未在任何地方正式发布或获得官方认可，但实际上已经通过使用HTML `<link>`标签而形成。此标签放置在页面的`<head>`元素中，如下所示（在我的网站上）：

```html
<link href="http://www.chadfowler.com/index.cgi?rss"
      rel="alternate"
      title="RSS"
      type="application/rss+xml" />
```

浏览器和聚合器知道如何从网页中提取此类标签以查找指向新闻源的链接。在您的布局中放置类似的结构是个不错的主意。为了描述您的信息流，用户更容易记住的是mycooldomain.com，而不是某个技术性URL。幸运的是，Rails简化了我们添加自动发现链接的任务。在属于页面模板的`<head>`元素内，需要添加以下代码：

```erb
<%= auto_discovery_link_tag(:rss, {:controller => 'feed',
                                 :action => 'recipes' }) %>
```



如果你创建了 Atom 源，那么可以用 `:atom` 替换 `:rss`。Rails 会自动生成 `<link>` 代码，因此你无需记住其语法。

最后，为了优化性能，考虑到我们已将 RSS 代码放在了单独的控制器中，我们可以在该控制器代码的最开头（紧接在类定义之后）添加以下一行：

```
session :off
```

RSS 请求是无状态的，因此无需为每个请求生成会话。由于聚合器在发送请求时通常不会附带任何 cookie，为新闻源启用会话可能会导致在短时间内产生大量完全不必要的会话。

#### 讨论

RSS 源是跟踪大量新闻信息的绝佳方式。它们既适用于跟踪公开的网站，也适用于跟踪你的私人信息。例如，一个连接到错误跟踪系统、源代码管理系统存储库和讨论论坛的 RSS 聚合器，是管理软件项目的强大工具。

问题在于，这些数据是保密的，通常需要身份验证流程。当涉及到支持身份验证系统时，RSS 聚合器往往表现不佳，因此很可能需要找到某种解决方案。一种方法是使用经过伪装的、专门构造的 URL。要了解如何操作，可以参阅“秘方 #53：秘密 URL”。

**另请参阅** 使用新闻源时还需要注意，它们可能会导致与网站的通信量增加。由于新闻源聚合器会定期从服务器拉取信息，你可能会观察到流量呈指数级增长。

为了减少实际流量，你可以让动作响应 HTTP 头 `If-Modified-Since`（如果在特定时间段内发生了更改）。大多数聚合器会在每个请求中发送此头信息，显示上次获取更新内容的时间。你的应用程序可以利用此头信息中的数据来确定是否有新的信息项，如果没有，则返回 HTTP 状态码 304，表示“未发生更改”。

关于 `If-Modified-Since` 头的更多信息，可以在 HTTP 1.1 规范¹中找到。要查找 Rails 中支持此头的示例，请参阅在线 Rails 手册中关于 HTTP 缓存的讨论，地址为：http://manuals.rubyonrails.com/read/chapter/62。

¹ http://www.w3.org/Protocols/rfc2616/rfc2616-sec14.html#sec14.25.

### 秘方 #52. 创建自定义 Rails 插件

#### 致谢

此秘方由 Rick Olson 创作，他是 Rails 插件领域的杰出专家，也是 Rails 核心开发团队成员。

#### 问题

你已经创建了一系列应用程序，并准备好开始创建一个新的。同时你注意到，在之前的项目中，你成功地开发了一个方便的搜索方法，它对新应用的模型会很有用。最好将其提取出来，放入一个公共库中，这样它不仅能用于你的应用程序，也能被整个 Rails 社区的应用程序使用。

#### 解决方案

插件是扩展 Rails 环境的简单方法。它们允许你通过添加新功能或重新打开 Ruby 或 Rails 中的现有类来激活特定的功能。这些新功能可以解决一些在大多数应用中不常见的特定问题，或者仅仅是通过一些小的修改（所谓的“猴子补丁”¹）来修复某些方法的缺陷。

通常，插件起源于某个真实应用程序的一个组件。最好用的可重用代码往往源自具体的需求。考虑到这一点，让我们执行从现有应用程序中提取代码到通用插件的过程。

假设你已经创建了一个博客应用程序，其中实现了一个简单的界面，可以根据给定的字符串搜索模型（在本例中是 Post）的多个字段。这段代码有助于查找那些标题、内容或摘要与给定字符串匹配的博客文章。Post 模型可能如下所示：

```
class Post < ActiveRecord::Base
  has_many :comments

  def self.search(query, fields, options = {})
    find :all,
         options.merge(:conditions => [[fields].flatten.map { |f|
           "LOWER(#{f}) LIKE :query" }.join(' OR '),
           {:query => "%#{query}%"}])
  end
end
```

> ¹ 这个术语由 Python 程序员发明，用于描述该语言在运行时修复核心功能错误时所具有的动态特性。这个术语在 Python 社区中带有贬义，但在 Ruby 支持者中却备受推崇。

{:query => "%#{query.to_s.downcase}%" }])
end
end

在开发新应用程序时，你会意识到对这个功能的需求会一次又一次地出现，因此它很适合被提取为插件。让我们来实现这个想法。

首先，使用插件生成器创建模板文件。为了简化我们的任务，Rails 中有一个非常合适的生成器。要查看其文档，请输入命令 `ruby script/generate plugin`：

```
rick> ruby script/generate plugin active_record_search
create vendor/plugins/active_record_search/lib
      :       :       :
```

现在，让我们将方法从 Post 模型中提取到 `ActiveRecordSearch` 模块中。为此，我们对文件 `vendor/plugins/active_record_search/lib/active_record_search.rb` 进行如下修改：

```
# 向 ActiveRecord 模型查询添加搜索方法
module ActiveRecordSearch
  # ActiveRecord 模型查询示例。
  #
  # Post.search 'foo', [:title, :summary]
  # => [#<Post>, #<Post>, #<Post>]
  #
  def search(query, fields, options = {})
    find :all, options.merge(:conditions => [fields.flatten.map { |f| "#{f} LIKE :query" }.join(' OR '), {:query => "%#{query}%" }])
  end
end
```

库创建后，需要创建 Rails 用于加载插件的代码。在 Rails 应用程序初始化的最后阶段，总会运行属于插件的 `init.rb` 文件。正是在这里，你可以采取步骤来加载插件。

但我们不仅仅需要加载 `ActiveRecordSearch` 模块，还需要用它来扩展 `ActiveRecord::Base`。这里使用 `extend()` 方法而不是 `include()` 方法，因为 `search()` 方法需要是模型中的一个类方法（而不是只能在其特定实例上调用的实例方法）。

```
require 'active_record_search'
ActiveRecord::Base.extend ActiveRecordSearch
```

现在，插件已经实现，任何安装了它的应用程序中的任何模型，都将通过我们的“魔法”获得 `search()` 方法，该方法能够检测模型中一个或多个字段的匹配项。

### INIT.RB 的特殊变量

`init.rb` 可以访问 Rails 初始化器设置的一些变量：
- `directory` 存储系统中指向插件的完整路径。
- `name` 存储从目录（`directory`）名称中获取的插件名称。
- `loaded_plugins` 存储已加载的插件名称集合。
- `config` 包含指向当前配置对象的引用。

插件还有一个特殊的文件 `install.rb`，它在插件安装后立即运行。我通常用它来打印 `README` 文件的内容：

```
puts IO.read(File.join(directory, 'README' ))
```

> 注意：要使用 `install.rb` 的功能，需要 Rails 1.1。

#### 讨论

插件很快获得了 Rails 社区的支持。它们为开发者提供了一个便利的基础框架，用于分发那些因各种原因未包含在 Rails 中的功能。以下是一些典型的例子：

- 专门创建的 Active Record 功能，如“扮演”行为（类似于内置的 `acts_as_list()` ——“扮演列表”）。
- 作为 RHTML 替代方案的新 Action View 模板。
- 具有诸如输出压缩、请求过滤等功能的控制器过滤器。
- 与外部产品或服务集成的辅助方法。

**另请参阅** 学习创建插件的最佳方法是研究现有的示例。Rails 维基中有一个插件列表¹，Rails 核心开发者创建的插件也可供参考²。

¹ http://wiki.rubyonrails.org/rails/pages/Plugins.
² http://dev.rubyonrails.org/svn/rails/plugins/.

### 秘方 #53. 秘密 URL

#### 问题

有时需要限制对某些资源的访问，例如 URL、电子邮件地址或即时通讯程序的用户，但使用常规的用户名和密码验证机制既不方便也不切实际。一个典型的例子是 RSS 源。要求提供用户名和密码是不可取的，因为聚合器可能不支持这种类型的验证。或者……

可用的 RSS 聚合服务，例如 My Yahoo 或 Bloglines，而且（这是很自然的）你可能不想输入用户名和密码。

另一个常见的例子可能是用于账户激活的链接。用户订阅你的网站，并收到你通过电子邮件发送的确认信息，这至少保证了他们可以通过该电子邮件地址被追踪到。你需要为他们提供一种简化的方式，从电子邮件页面返回到网站，因此你给他们一个简单的激活链接。

那么，如何实现资源保护，同时又无需用户名和密码呢？

#### 解决方案

解决此问题最常见的方法是生成某个复杂的 URL，该 URL 能够直接将某人写入账户，或者允许其访问受保护的资源。

让我们分析一个简单的例子。假设我们正在为一个严肃的应用程序开发一个简单的消息传递模块。该应用程序为每个用户提供一个收件箱，其用户可以在该大型应用程序的环境中，使用此收件箱发送和接收简单消息。

用户自己要求创建这样一种非常方便的功能，但实际上，这导致了又一个地方（除了他们的电子邮件和其他网站之外）需要用户访问，以便了解新信息。为了消除这个问题，我们决定建立一个简单的 RSS 源，允许每个用户跟踪其收件箱的内容。

根据配方 51，“在网站上使用 RSS 源”中描述的说明，我们可以轻松地为每个收件箱创建源。现在的问题在于，这些消息是机密的，需要受到保护。

但可能没有机会让 RSS 聚合器使用用户名和密码工作。因此，我们将生成某个复杂的 URL，通过该 URL 可以访问这些源。

首先，让我们看一下描述用户、他们的收件箱以及这些收件箱中消息的图表。可以通过以下迁移文件来定义此图表：

```
SecretURLs/db/migrate/001_add_users_inboxes_messages.rb

class AddUsersInboxesMessages < ActiveRecord::Migration
  def self.up
    create_table :users do |t|
      t.column :name, :string
      t.column :password, :string
    end
    create_table :inboxes do |t|
      t.column :user_id, :integer
      t.column :access_key, :string
    end

    create_table :messages do |t|
      t.column :inbox_id, :integer
      t.column :sender_id, :integer
      t.column :title, :string
      t.column :body, :text
      t.column :created_at, :datetime
    end
  end

  def self.down
    drop_table :users
    drop_table :inboxes
    drop_table :messages
  end
end
```

这个模型并不复杂。用户（users）有收件箱（inboxes），收件箱有消息（messages）。模型中唯一不寻常的部分是第九行的内容，其中为 `inboxes` 表定义了 `access_key` 列。这就是我们将使用的那个神奇钥匙，它允许用户在没有用户名和密码的情况下进入应用程序的特定部分。

然后，我们将利用 Rails 中现有的标准模型生成器，创建 `User`、`Inbox` 和 `Message` 模型。以下是这些模型及其关系的外观。

```
SecretURLs/app/models/user.rb

class User < ActiveRecord::Base
  has_one :inbox
end
```

```
SecretURLs/app/models/inbox.rb

class Inbox < ActiveRecord::Base
  has_many :messages
end
```

```
SecretURLs/app/models/message.rb

class Message < ActiveRecord::Base
  belongs_to :inbox
end
```

那么，现在如何填写属于 `Inbox` 的 `access_key` 列呢？由于每个收件箱都需要一个访问密钥，我们可以在创建收件箱时填写它。确保此填写的最可靠方法是在模型中定义 `before_create()` 方法。这样，我们可以在每次创建 `Inbox` 时设置 `access_key`，而无需在调用代码中费心设置它。以下是更新后的 `inbox.rb` 文件的外观：

```
SecretURLs/app/models/inbox.rb

class Inbox < ActiveRecord::Base
  has_many :messages
  before_create :generate_access_key

  def generate_access_key
    @attributes['access_key'] = MD5.hexdigest((object_id +
      rand(255)).to_s)
  end
end
```

在现有 `Inbox` 的 `before_create()` 回调中，我们创建一个随机的访问密钥并将其值分配给相应的属性。然后，Active Record 实例创建的生命周期将继续，`Inbox` 将被保存，同时访问密钥也会被保存。在本示例中，我们使用 Ruby 指定的对象标识符和一个随机数创建了一个随机的访问密钥。不保证访问密钥的唯一性，这在理论上可能是一个问题。要获得更可靠的唯一标识符，请参考 Bob Aman 创建的 UUIDTools 库[1]。

现在，每个收件箱都有其自己的复杂访问密钥。剩下的就是建立对收件箱 RSS 源的访问控制，只允许拥有正确密钥的人访问它。

让我们假设该源的处理在单独的控制器 `FeedController` 中进行，其中不使用任何身份验证或授权（例如，这可能在 `InboxesController` 中应用，这可能是将 RSS 源处理分离到单独控制器的一个充分理由）。可以使用“前置”过滤器 `before_filter` 来设置对收件箱源的访问权限检查。以下是简化的 `FeedController` 的外观：

```
SecretURLs/app/controllers/feed_controller.rb

class FeedController < ApplicationController
  before_filter :authenticate_access_key, :only => [:inbox]

  def authenticate_access_key
    inbox = Inbox.find_by_access_key(params[:access_key])
    if inbox.blank? || inbox.id != params[:id].to_i
      raise "Unauthorized"
    end
  end

  def inbox
    @inbox = Inbox.find(params[:id])
  end
end
```

方法 `before_filter()` 告诉 Action Controller 在每次 `inbox` 操作请求时都需要运行 `authenticate_access_key()`。方法 `authenticate_access_key()` 查找具有相应访问代码的 `inbox`，然后检查返回的 `Inbox` 是否确实是用户请求的那个。如果找不到相应的 `inbox`，则设置错误。否则，请求处理将继续，并发送 RSS 源作为响应。

为第 5 号收件箱创建的源的 URL 大致如下：
`http://localhost/feed/inbox/5?access_key=b6da56...92f98287b12c04d47`。我们可以在视图中使用以下代码（假设我们可以访问实例变量 `@inbox`）为此源生成 URL（我们的用户可以订阅该 URL）：

```
<%= url_for :controller => 'feed',
           :action => 'inbox',
           :id => @inbox,
           :access_key => @inbox.access_key
%>
```

**另请参阅** 要使这些复杂的 URL 看起来更美观一些，请参考配方 36，“创建有意义的（且有吸引力的）URL”。

### 配方 54：快速检查会话内容

有时在开发过程中，会话数据会发生一些莫名其妙的事情。而且，遗憾的是，如果 Rails 中的会话数据出现了无法想象的问题，在这个阶段很容易陷入困境。在这种情况下，最好能够在控制台窗口中查看会话内容。
默认情况下，Rails 会话以序列化的 Ruby 对象形式存储在文件系统中。在 Rails 1.0 中，它们最初位于 `/tmp` 目录中，而在 Rails 1.1 中，它们存储在应用程序根目录下的 `tmp` 目录中（如果该目录存在）。
为了显示 `/tmp` 目录中所有会话文件的内容，我使用以下脚本。当情况因不明原因失控时，我确切知道是时候使用它们了。

```
DumpingSessionContentsDuringDevelopment/script/dump_sessions

#!/usr/bin/env ruby
require 'pp'
require File.dirname(__FILE__) + '/../config/environment'
Dir['app/models/**/*.rb'].each{|f| require f}
pp Dir['/tmp/ruby_sess*'].collect {|file|
```



### 食谱55：多个应用程序共享模型

#### 问题

我们有一组现有的模型，需要被多个Rails应用程序使用。这些应用程序各自承担不同的功能，但都使用相同的数据库和模型逻辑。

#### 解决方案

当然，可以将这些模型作为普通的Ruby库或Ruby Gems来安装。这种做法意味着需要将库放置在Ruby的加载路径（`$LOAD_PATH`）中的某个位置，然后通过常规的`require`调用来访问它们。可以将`require`调用添加到`config/environment.rb`文件中，这样你的应用程序就能访问这些模型了。

但这种方案不太适合开发环境。为了免去每次修改代码片段后都要重启和重新启动正在使用的开发服务器，Rails采取了许多非常规措施。你会发现，如果使用`require`方法，代码不会被正确地重新加载。然而，切换到每次都会重新加载文件的`load`方法，在应用程序的生产环境中又会效率低下。

另外，我们也不希望每次修改模型时都重新部署它们。如果模型的开发位置与应用程序开发环境查找它们的位置相同，那会方便得多。

如果你使用的是支持符号链接的系统，那么使用符号链接将是解决此问题最简单的方案。假设你将模型存放在目录`~/development/rails/shared_models/`中，而你的应用程序分别在目录`~/development/rails/app1`和`~/development/rails/app2`中。你可以从`~/development/rails/app1/app/models`目录创建一个指向`../../shared_models`的符号链接。接着，如果`~/development`是你的源代码管理目录的根目录，请确保所有项目始终能获取到正确的模型路径，因为符号链接使用的是相对路径。

如果你使用的是版本控制系统，那么一个更精巧且跨平台的方法，可能是利用Subversion的`svn:externals`属性，将`app/models`目录指向一个外部存储库。例如，如果模型代码的管理存储库是`http://railsrecipes.com/svn/shared_models`，你可以用它来替代你的`models`目录。为此，你需要进入`app`目录，并在其中执行以下命令：

```
svn propset svn:externals "models
http://railsrecipes.com/svn/shared_models"
```

之后，所有通过`svn up`命令更新应用程序代码的操作，都会同时拉取共享模型代码的任何变更。此外，如果在`app/models`目录中修改了代码，你可以直接从那里提交，以更新共享存储库。

最终，你可以将你的模型作为Rails外部插件来安装。首先，需要使用Rails生成器来生成一个外部插件的结构：

```
chad> ruby script/generate plugin shared_models
   ...
create vendor/plugins/shared_models/init.rb
create vendor/plugins/shared_models/lib/shared_models.rb
create vendor/plugins/shared_models/tasks/shared_models_tasks.rake
create vendor/plugins/shared_models/test/shared_models_test.rb
```

然后，需要将你的模型文件直接放入`vendor/plugins/shared_models/lib`目录。作为外部插件分发的代码，会通过Rails的常规重载机制自动重新加载。

当这些模型只是每个应用程序所需模型的一个子集时，将共享模型设置为外部插件可能是一个非常合适的解决方案。例如，如果你有一个管理型和一个面向客户的应用程序，而它们都管理着相同的核心数据，你可以将这些核心模型作为外部插件进行分发，同时让每个专门的应用程序拥有自己的`app/models`目录，其中包含为满足其特定需求而创建的模型。

为了方便安装这些模型，你可以使用Rails内置的外部插件安装器，将你的模型放置在Subversion存储库或可通过HTTP访问的目录中。

**另请参阅** 关于创建Rails外部插件的更多信息，请参阅食谱52，“创建自定义Rails外部插件”。

### 小食谱56：创建应用程序文档

Ruby自带一个名为RDoc的强大文档系统。当为你的应用程序及其依赖组件生成和查看文档时，应该遵循什么步骤？

首先，你可能想要获取Rails本身的文档。如果Rails是通过RubyGems安装的，那么你总是可以通过使用`gem_server`命令，来获取你安装的所有Rails版本（以及系统中安装的每个gem包！）的文档。

只需启动`gem_server`，并在浏览器中访问地址`http://localhost:8808`。如果需要使用不同的端口来启动它，可以通过`-p`参数设置：`gem_server -p 2600`。你将看到所有已安装gem包的列表，点击某个gem包的名称，就可以查看它的文档。

如果你正在运行Edge Rails（参见食谱50，“保持处于前沿（Rails开发）”），可以使用内置的Rake任务`doc:rails`来生成文档。生成的HTML文件将放入`doc/api`目录。这尤其有用，因为Rails官方网站上并没有针对快速发展中的Rails世界的当前文档。根据需要，你可以通过设置环境变量`template`来更改所使用的RDoc模板，并在其中指定所需模板的名称。

如果你使用了一个或多个外部插件，可以使用`rake doc:plugins`命令为它们生成HTML文档，该命令会将文档输出到`doc/plugins/插件路径`目录（每个已安装的外部插件对应一个目录）。

最后，你可以使用`rake doc:app`命令为*你自己的*应用程序生成文档。正如预期，此命令会将生成的文档保存在`doc/app`目录中。

### 食谱57：处理上传的图片

#### 致谢

本食谱由布鲁斯·威廉姆斯（Bruce Williams）创建。

#### 问题

你计划创建一个图片上传功能，并希望你的应用程序在查看时能将大图缩小为缩略图尺寸。

#### 所需材料

要完成此食谱，你需要RMagick，这是Ruby访问ImageMagick和GraphicsMagick的API。一旦你安装了ImageMagick和GraphicsMagick（以及它们的头文件），剩下的就是安装gem包了：

```
bruce> sudo gem install rmagick
```

#### 解决方案

假设我们正在创建一个应用程序，作为一个小型个人画廊，用于存储家庭照片。我们不打算存储太多信息：只有名称（name）、描述（description）和图像文件本身。

让我们直接来看代码。下面是用于上传文件的表单：

```
<% form_for :image,
           :url => { :action => 'create' },
           :html => { :multipart=>true } do |f| %>
    <label for='image_name' >名称：</label>
    <%= f.text_field :name %><br/>
    <label for='image_file_data' >图像文件：</label>
    <%= f.file_field :file_data %><br/>
    <label for='image_description' >描述：</label><br/>
    <%= f.text_area :description, :cols => 80, :rows => 5 %><br/>
    <%= submit_tag "保存" %>
<% end %>
```



#### Rails 中的图像处理

控制器代码极其简洁。所有与图像存储和处理相关的元素，都被封装到了它们所属的 `Image` 模型中：

### Image 模型的代码

```ruby
# ProcessingImages/app/models/image.rb

require 'RMagick'

class Image < ActiveRecord::Base

  DIRECTORY = 'public/uploaded_images'
  THUMB_MAX_SIZE = [125, 125]

  after_save :process
  after_destroy :cleanup

  def file_data=(file_data)
    @file_data = file_data
    write_attribute 'extension',
      file_data.original_filename.split('.').last.downcase
  end

  def url
    path.sub(/^public/, '')
  end

  def thumbnail_url
    thumbnail_path.sub(/^public/, '')
  end

  def path
    File.join(DIRECTORY, "#{self.id}-full.#{extension}")
  end

  def thumbnail_path
    File.join(DIRECTORY, "#{self.id}-thumb.#{extension}")
  end

  #######
  private
  #######

  def process
    if @file_data
      create_directory
      cleanup
      save_fullsize
      create_thumbnail
      @file_data = nil
    end
  end

  def save_fullsize
    File.open(path, 'wb') do |file|
      file.puts @file_data.read
    end
  end

  def create_thumbnail
    img = Magick::Image.read(path).first
    thumbnail = img.thumbnail(*THUMB_MAX_SIZE)
    thumbnail.write thumbnail_path
  end

  def create_directory
    FileUtils.mkdir_p DIRECTORY
  end

  def cleanup
    Dir[File.join(DIRECTORY, "#{self.id}-*")].each do |filename|
      File.unlink(filename) rescue nil
    end
  end

end
```

核心思想在于，`Image.create()` 会调用 `file_data=` 方法，设置 `@file_data` 和 `extension` 属性（我们将其保留备用）。图像对象保存到数据库后，`process()` 方法被调用。首先，该方法会执行一系列辅助操作，确保图像存储目录的存在，并删除该图像对象的所有旧文件（在更新的情况下）。一旦这些操作完成，`process()` 方法便会执行其核心任务，保存原始尺寸的图像及其关联的缩略图。

模型的其余部分提供了一些便利功能，并包含了在视图中用于获取文件路径和图像 URL 的方法。模型代码中一个特别重要的部分是 `cleanup()` 方法，它在模型实例被销毁时调用，因为我们不再需要关联的文件。

#### 讨论

这只是实现目标的方法之一。关键是要记住，应该是模型（而非控制器）负责处理其关联文件的存储、处理和删除等相关细节。

使用 `after_save` 的核心文件处理思想，在许多其他应用中也能派上用场。同样类型的拦截方式，可用于文档转码或执行大量其他模型辅助操作。

在这个秘诀中，我们只是浅尝辄止了 RMagick 的部分功能。关于 RMagick 的更多信息，可以访问其相关网页：http://rmagick.rubyforge.org。

> 另请参阅：看看塞巴斯蒂安·坎塔克（Sebastian Kanthak）¹ 创建的外部模块 `file_column`，它包含了类似的功能以及一些专为模板设计的辅助函数，并拥有自己的小型架构。我们之所以将秘诀编写得如此简单，是为了清晰地展示其中的核心思想。如果您需要更强大的功能，`file_column` 可能是一个不错的起点。

¹ http://www.kanthak.net/opensource/file_column/。

### 速食秘诀 # 58. 简化列表分组

Rails 1.1 引入了两个虽小但功能强大的方法，使处理列表变得更加轻松。`Array#group_by()` 和 `Array#in_groups_of()` 这两个方法，解决了 Web 开发过程中经常遇到的两类问题。

以下是 `Array#group_by()` 方法的应用示例：

```erb
<%
employees = Employee.find(:all).group_by {|employee|
    employee.title
}
%>
<% employees.each do |title, people| %>
    <h2><%= title %></h2>
    <ul>
        <% people.each do |person| %>
            <li><%= person.name %></li>
        <% end %>
    </ul>
<% end %>
```

`group_by()` 方法接收一个返回分组依据值的代码块，并返回一个哈希（Hash）。该哈希包含原始列表的所有元素，并按照 `group_by()` 方法代码块返回的值作为键进行分组。

而如果您试图创建一个记录数量可变的网格状值表，那么新引入的 `Array#in_groups_of()` 方法将能简化您的工作：

```erb
<table class="calendar">
<% (1..DAYS_IN_MARCH).to_a.in_groups_of(7) do |group| %>
    <tr>
        <% group.each do |day| %>
            <td><%= day %></td>
        <% end %>
    </tr>
<% end %>
</table>
```

`Array#in_groups_of()` 方法将数组拆分为由其第一个参数定义的大小的组，然后将这些组传递给代码块进行后续处理。默认情况下，`in_groups_of()` 方法会用 `nil` 值填充组中的空白单元格。调用此方法时，可以使用第二个可选参数，指定一个值来填充这些空白单元格。

### 秘诀 # 59. 跟踪用户的所有操作

#### 致谢

感谢戴夫·托马斯（Dave Thomas）提供了这个秘诀的思路。

#### 问题描述

您的应用程序包含机密信息，并且出于审计目的，您需要跟踪是谁以及在何时修改了这些信息。审计跟踪在很多情况下都是必要的，比如为了应对持续不断的（且不公平的）抱怨，即用户不满地声称您的应用程序扭曲了他们的数据，或者为了遵守某些政府规定。

那么，如何在不使现有代码充斥着大量注册日志操作的情况下，创建审计跟踪功能呢？

#### 解决方案

如果需要以与模型代码无关的方式来标记模型中的更新，那么 Active Record 的观察者（observers）是一个不错的选择。然而，如果在更新过程中需要访问会话状态或其他位于控制器级别的数据元素，观察者将无法正常获取这些信息。

请利用 Action Controller 中现有的 `Cache::Sweeper` 对象。这些对象旨在当被缓存页面的源数据发生变化时，清除应用程序的页面缓存。但如果我们拓宽视野并客观地看待它们，实际上它们是弱耦合的观察者，在应用程序的模型层和控制器层之间架起了一座桥梁。

缓存清除器可以像 Active Record 自身的观察者一样，监视您的 Active Record 模型。但当它们的回调方法被触发时，它们能够访问处理当前请求的控制器！

让我们通过一个简单的例子来说明。为此，我们将创建一个简单的系统来管理某个群体的智商测试结果。为了保护系统安全，我们将使用秘诀 # 31 “用户身份验证”中的身份验证机制。该应用程序的简化数据模式将通过以下迁移创建：

```ruby
# KeepingTrackOfWhoDidWhat/db/migrate/001_add_people_table.rb

class AddPeopleTable < ActiveRecord::Migration
  def self.up
    create_table :people do |t|
      t.column :name, :string
      t.column :age, :integer
      t.column :iq, :integer
    end
  end

  def self.down
    drop_table :people
  end
end
```

为了进行演示，在执行此迁移后，让我们为 `Person` 模型对象生成一个脚手架：

```
chad> ruby script/generate scaffold Person
exists app/controllers/
  : :
```

现在我们有了一个简单的模型以及一组管理该模型的操作。按照秘诀 # 31 “用户身份验证”中的说明，我们将通过 `app/controllers/application.rb` 文件为应用程序添加身份验证系统。现在，我们不仅可以限制对个人数据的访问，还可以确定具体是谁执行了某个操作。

接下来，我们将创建一个简单的 `Cache::Sweeper` 对象，用于监视 `Person` 模型实例的变更，并将这些变更记录到数据库中。我们将创建的类命名为 `AuditSweeper`，并将其文件放入 `app/models/` 目录中。其代码如下：

class AuditSweeper < ActionController::Caching::Sweeper
    observe Person
    def after_destroy(record)
        log(record, "DESTROY" )
    end
    def after_update(record)
        log(record, "UPDATE" )
    end
    def after_create(record)
        log(record, "CREATE" )
    end
    def log(record, event, user = controller.session[:user])
        AuditTrail.create(:record_id => record.id,
                          :record_type => record.type.name,
                          :event => event, :user_id => user)
    end
end

如果你曾接触过Active Record的回调，那么应该认出三个以`after_`（意为“之后”）为前缀的方法。它们在该清理器（sweeper）所观察的模型中发生的每个命名事件之后被调用。请注意，为了访问刚创建的、在记录保存之前尚未设置的记录标识符，我们需要使用“之后”过滤器（`after`），而非“之前”过滤器（`before`）。在第二行，你可以看到这个清理器观察的是Person模型。清理器的真正价值体现在`log()`方法中。对于Person实例的每次更改，`log()`方法会创建一条AuditTrail记录，其中记录了谁进行了更改、更改了哪条记录以及采取了什么操作（更新、创建或删除）。请注意，我们通过`controller`属性访问会话中的用户，该属性属于`Cache::Sweeper`，它返回处理当前请求的控制器实例。

你可能会惊讶，AuditTrail模型从何而来，它的数据存储在哪里？这是一个完全合理的问题，因为我们还没有创建这个模型。让我们来弥补这个空白。

该数据结构由以下迁移定义（如果你使用Rails 1.1或更高版本，迁移文件会在创建AuditTrail模型后自动生成）：

```ruby
# KeepingTrackOfWhoDidWhat/db/migrate/002_add_audit_trails_table.rb
class AddAuditTrailsTable < ActiveRecord::Migration
    def self.up
        create_table :audit_trails do |t|
            t.column :record_id, :integer
            t.column :record_type, :string
            t.column :event, :string
            t.column :user_id, :integer
            t.column :created_at, :datetime
        end
    end

    def self.down
        drop_table :audit_trails
    end
end
```

然后，我们将为这个结构生成一个Active Record模型。生成的类完全能满足我们的需求。

```
chad> ruby script/generate model AuditTrail
: : :
```

应用刚刚创建的迁移后，我们就可以使用清理器创建新的AuditTrail记录了。但我们的PeopleController还不知道清理器的存在，如果保持现状，它永远不会被调用。为了通知PeopleController清理器可用，可以在创建临时脚手架时生成的`app/controllers/people_controller.rb`文件内容的最开始添加以下一行：

**KeepingTrackOfWhoDidWhat/app/controllers/people_controller.rb**

    cache_sweeper :audit_sweeper

最后，为了测试所有功能，需要确保缓存已启用。即使你在技术上没有使用过缓存，我们的监控机制也依赖于Rails在缓存时使用的代码，而Rails的默认开发模式是关闭缓存的。要启用缓存，请编辑`config/environments/development.rb`文件，将其中以`config.action_controller.perform_caching`开头的行的值设置为`true`，如果本地服务器已在运行，请重启它。

> **注意**
> 由于我们使用Rails现有的缓存机制来实现审计跟踪的代码，因此可以在开发模式下保持缓存启用。如果你忘记它已启用，可能会遇到应用程序行为异常的问题。一旦缓存清理器开始工作，就应该禁用开发模式的缓存，并随着应用程序的发展，使用块测试和功能测试来验证其正常运行。

现在，当通过PeopleController创建、更新或删除Person模型中的记录时，将会创建新的AuditTrail记录，其中包含有关更改性质、谁进行了更改以及何时发生更改的详细信息。例如，如果我使用脚手架并创建一个名为Barney的新Person记录，我将在Rails控制台中看到类似以下的内容：

```
chad> ruby script/console
Loading development environment.
>> AuditTrail.find(:all)
=> [#<AuditTrail:0x26b6a60 @attributes={"record_type"=>"Person",
"event"=>"CREATE", "id"=>"1", "user_id"=>"2", "record_id"=>"1",
"created_at"=>"2006-03-12 12:31:02"}>]
```

#### 讨论

我们目前创建的内容告诉我们**谁**执行了**什么操作**以及**何时**发生的。但在记录创建和更新的情况下，我们创建的机制不会报告具体哪些记录属性受到影响。

如果我们需要如此详细的记录，我们有多种方法可以实现。由于`audit_trails`表旨在与任何类型的模型一起使用，我们可以添加一个文本字段用于模型数据，并通过Active Record将数据转换为序列化形式（YAML）。

### 方法 60：以单个目录树形式分发应用程序

#### 致谢

感谢Tim Case提供此方法的思路。

#### 问题

应用程序的运行依赖第三方库。当然，可以使用RubyGems来处理这些库的安装，但最好还是将应用程序作为单一、完整的包进行分发。这意味着应用程序的根目录分支中必须包含Rails及其所有组件，以及应用程序所依赖的所有其他组件。

#### 解决方案

首先处理Rails，因为其开发团队已经为我们考虑到了一切。如果从RubyGems运行Rails，它附带一个Rake任务，可以将所有gem包移动到应用程序的根目录分支中，以便在应用程序初始化时自动加载它们。

```
chad> rake freeze_gems
(in /Users/chadfowler/topsecretapp)
Freezing to the gems for Rails 1.0.0
rm -rf vendor/rails
mkdir -p vendor/rails
Unpacked gem: 'activesupport-1.2.5'
Unpacked gem: 'activerecord-1.13.2'
Unpacked gem: 'actionpack-1.11.2'
Unpacked gem: 'actionmailer-1.1.5'
Unpacked gem: 'actionwebservice-1.0.0'
Unpacked gem: 'rails-1.0.0'
```

`freeze_gems` Rake任务会获取Rails的gem包并将它们解压到属于应用程序的`vendor`目录中。现在你的应用程序将使用解压并固定的特定版本。这通常是你的系统中可用的最新版本，但也可能是你在`environment.rb`文件中指定的任何首选版本。

固定gem包后，`vendor`目录的结构如下：

![](img/b84f700fea07c0546b1a59952b790fb7_206_0.png)

如果将来你想切换回使用RubyGems版本（例如，可能希望更新固定的版本），你可以通过另一个Rake任务轻松完成：

```
chad> rake unfreeze_rails
(in /Users/chadfowler/topsecretapp)
rm -rf vendor/rails
```

此任务只会从`vendor`目录中删除整个`rails`子目录。Rails需要知道的仅此而已，即可返回使用系统中安装的gem包。那么那些与Rails无关的库呢？也许你的应用程序依赖Mike Granger的BlueCloth库，该库用于将Markdown文本转换为HTML[^1]。如何将其包含在应用程序根目录的一个分支中，以避免在每个希望运行应用程序的系统上安装该库？

Rails是一个属于Ruby的环境，Ruby提供了多种实现此目的的方式。但在这里，与大多数Rails相关任务一样，适用一个约定：所有第三方库都应放在`vendor`目录中。因此，它被命名为vendor（供应商）。

[^1]: http://daringfireball.net/projects/markdown/.



在使用外部Rails模块（参见技巧50“持续站在（Rails开发的）前沿”）之前，最好通过将外部库解压到属于应用程序的`vendor`目录，并编辑`config/environment.rb`文件将该目录添加到Ruby使用的加载目录列表`$LOAD_PATH`中，来固定它们。因此，对于BlueCloth，你需要从属于应用程序的`vendor`目录运行以下命令：

```
chad > gem unpack BlueCloth
Unpacked gem: 'BlueCloth-1.0.0'
```

此命令将创建一个名为`BlueCloth-1.0.0`的目录，可以通过在`config/environment.rb`文件末尾添加以下行将其添加到应用程序使用的`$LOAD_PATH`中：

```
$LOAD_PATH.unshift '#{RAILS_ROOT}/vendor/BlueCloth-1.0.0/lib'
```

这样，`BlueCloth`所属目录`lib`中的文件就可以被Ruby的`require()`方法访问了。但大多数应用程序都遵循关于放置其目录的约定。而这个约定与Rails的外部模块系统完全兼容。该约定是，它们都倾向于创建自己的`lib`子目录，该目录应被添加到加载路径中。Rails的外部模块系统从一开始就自动将所有此类目录添加到Ruby的加载路径中。

因此，如果你要安装的库遵循此约定（就像BlueCloth一样），你可以从属于应用程序的`vendor/plugins`目录而不是`vendor`目录运行`gem unpack`命令，而无需修改`config/environment.rb`文件。

现在，你可以将所有这些结构放入源代码管理系统使用的存储库中，或将其包含在用于分发的应用程序归档中，这样运行应用程序时就不需要再安装它依赖的所有包了。

### 技巧61. 为应用程序添加本地化支持

#### 致谢

本技巧由经验丰富的Ruby程序员和设计师布鲁斯·威廉姆斯（Bruce Williams）创建（他早年曾是一名阿拉伯语翻译）。

#### 问题

你的应用程序已经（或将要）在全球范围内使用。你希望它能支持多种语言，并能以与当前用户所在地规范相符的时间和货币格式提供信息。

#### 所需材料

由乔什·哈维（Josh Harvey）和杰里米·沃里斯（Jeremy Voorhis）创建的`Globalize`外部模块，你可以使用以下命令从应用程序的根目录安装：

```
bruce> ruby script/plugin install \
http://svn.globalize-rails.org/svn/globalize/globalize/trunk
```

#### 解决方案

在本技巧中，我们将模拟一个专注于从中东和亚洲国家进口食品的小型互联网商店。该商店的主要客户首先是不懂英语的中东和亚洲代表，因此应用程序需要本地化。

假设你已经安装了`Globalize`外部模块，首先要设置它所需的表和数据：

```
bruce> rake globalize:setup
```

然后在`config/environment.rb`文件中，需要设置基础语言和默认使用的本地化信息。可以在该文件末尾的某个位置添加这些信息。对于居住在美国的英语使用者，这些信息可能如下所示：

```
include Globalize
Locale.set_base_language 'en-US'
Locale.set 'en-US'
```

#### 国际字符

默认情况下，Rails未配置处理非英语字符。
要使其能处理国际字符，请执行以下操作：

1.  向`config/environment.rb`文件添加以下行：

```
$KCODE = 'u'
require 'jcode'
```

这将在Ruby中设置字符编码为UTF-8。

2.  然后，将数据库连接配置为使用UTF-8传输信息。对于MySQL和PostgreSQL，需要在`config/database.yml`文件的数据库配置中添加一行。对于MySQL，使用以下行：

```
encoding: utf8
```

对于PostgreSQL，则使用：

```
encoding: unicode
```

对于SQLite，只需编译时启用UTF-8支持即可。对于其他数据库管理系统，要了解如何设置不同的字符编码，请参阅其文档。

3.  为你将要访问的数据库和（或）表设置字符集和排序规则。排序规则通过引用将用于它的方法来指定。如果将字符集更改为Unicode，但保持数据库中设置的排序规则不变，可能会遇到`ORDER BY`运算符的意外结果。

有关设置数据库字符集和排序规则的详细信息，请参阅数据库软件的文档。

4.  在应用程序为每个请求返回的内容类型中设置编码信息。实现此目的的最简单方法是在`ApplicationController`控制器中使用`after_filter`过滤器。以下是一个过滤器示例，它在大多数情况下都能正常工作（包括使用RJS模板）：

```
after_filter :set_charset

def set_charset

  unless @headers["Content-Type" ] =~ /charset/i

    @headers["Content-Type" ] ||= ""

    @headers["Content-Type" ] += "; charset=utf-8"

  end

end
```

5.  在模板中添加编码信息。即使文档是使用Unicode传输的，如果用户将其保存在本地硬盘上，也必须有一种方式来标识这种编码。在模板`<head>`部分的顶部放置以下代码片段：

```
<![CDATA[
  <meta http-equiv="Content-Type"
        content="text/html; charset=utf-8" >
]]>
```

无论这个过程看起来多么漫长和复杂，一个完整的解决方案并不仅仅止步于此。尽管Ruby 2.0在这方面做了重大改进，但国际化仍然是Ruby面临某些挑战的领域。为了克服这些挑战，一些工具正在开发中，它们正处于实现阶段。但在撰写本书时，这些工具仍未脱离实验阶段。可以通过订阅Rails的邮件列表来跟踪它们的发布。

恭喜，你已准备好进行翻译工作了！

现在，深入研究服务于一家小型食品店的应用程序的具体细节时，我们将把全部注意力集中在设置用户语言和本地特性上。用户将有两种方式来实现这一点：

-   在登录应用程序时设置（适用于那些在查看可用商品之前就连接到应用程序的用户）。
-   手动设置，如果他们没有通过登录应用程序（指的是那些更愿意先查看商品，然后在下单前创建账户或登录已有账户的用户）。

为了实现这两种方法，我们将使用设置会话变量值并调用`before_filter`过滤器，该过滤器将在每个请求上调用`Locale.set()`方法。为此，我们需要在`AccountsController`控制器（就是那个用于管理身份验证过程的控制器）中添加一个代码片段来设置会话变量，并在`ApplicationController`控制器中添加`before_filter`，以便可以使用`Locale.set()`来本地化每个请求。

下面展示了`AccountsController`控制器；我们向其添加的所有内容就是设置会话变量的`login`操作，以及自行创建的`change_locale`操作。

```
Globalize/app/controllers/accounts_controller.rb

class AccountsController < ApplicationController
  def login
    case request.method
    when :post
      begin
        user = User.authenticate(@params[:email], @params[:password])
        session[:user] = user.id
        session[:locale] = user.locale
        go_to = session[:destination]
        session[:destination] = nil
        redirect_to (go_to || home_url) unless performed?
      rescue User::InvalidLoginException => e
        flash[:notice] = e.message
        redirect_to login_url unless performed?
      end
    when :get
    end
  end

  def logout
    @session[:user] = nil
    redirect_to home_url
  end

  def change_locale
    session[:locale] = params[:locale] unless params[:locale].blank?
    redirect_to :back
  end
end
```

在这个控制器中没有什么特别之处。在`login`操作中，我们只是使用了为用户保存的本地化变量（`locale`）的值，而在`change_locale`操作中，我们使用了CGI参数。现在，让我们

— до фильтра «до» — before_filter в контроллере ApplicationController, который будет управлять фактической установкой локализации во время обработки каждого запроса:

```
before_filter :set_locale
def set_locale
  Locale.set session[:locale] unless session[:locale].blank?
    true
end
```

Итак, у нас уже есть работоспособная система, которая может управлять выбором локализации. И с этого момента начинается самое интересное. Наверное, польза от локализации легче всего просматривается в представлениях, а к моделям мы перейдем чуть позже.

Globalize предоставляет ряд простых в использовании строковых методов для обработки переводов в представлениях. Для осуществления простых переводов предназначены методы translate() и t() (последний является простым синонимом первого метода), а метод /() предназначен для осуществления тех же функциональных возможностей, которые предоставляются методом print. Вот несколько примеров из нашего приложения:

```
<% unless params[:search].blank? %>
  <p><%= "Found %d products." / @products.size %></p>
<% end %>
```

Для ускоренного, простого и небольшого по объему перевода используется метод t(). Он используется на той странице, где пользователи могут управлять своим заказом:

```
<%= link_to "Remove".t, :action => 'remove', :id => item.product_id %>
```

Оказывается, метод translate() на самом деле является синтаксическим упрощением метода translate(), имеющим несколько предустановленных параметров. За подробностями можно обратиться к принадлежащему Globalize файлу core_ext.rb. Также этим средством любезно предоставлен очень простой метод loc() (localize() ) для отображения локализованных версий дат и валютных единиц:

```
<%= Time.now.loc "%H:%M %Z" %>
```

Получается, что перевод на локальную версию представлений не такая уж и трудная задача. Поскольку сами по себе переводы хранятся в globalize_translations, имеет смысл запустить для их редактирования какую-нибудь временную платформу.

Теперь в нашем магазине-приложении по большому счету все, что мы собираемся отобразить, — это данные модели, то есть наши товары. Чтобы все работало как настоящее интернациональное приложение, нам нужно также получить возможность осуществлять перевод свойств модели. Мы не станем затевать размещение заказа на 25 языках, тем более что единственный способ выяснить, какой именно товар покупается, — это посмотреть на его изображение.

А со всем остальным Globalize превосходно справляется. Давайте, к примеру, взглянем на нашу модель товаров — Product:

```
class Product < ActiveRecord::Base
  translates :name, :description
end
```

Вызов метода translates() дает внешнему модулю Globalize понять, что ему нужно обработать перевод свойств названия товара — name и его описания — description. Теперь давайте взглянем на то, как при добавлении нового товара сохраняется модель с несколькими вариантами перевода:

```
Locale.set 'en-US'
prod = Product.create(:name => "Yemenese Coffee",
                     :description => "Coffee from the South of Yemen")

Locale.set 'ar-LB'
prod.name = "قهوة يمنية"
prod.description = "قهوة من جنوب اليمن"

prod.save
```

Здесь очевидно просматривается особая роль метода Locale.set. Когда свойства модели обрабатываются внешним модулем Globalize, он интерпретирует любые присваиваемые им значения, как их переводы в текущей локализации. Globalize упрощает весь процесс, незримо обрабатывая все детали, используя таблицу globalize_translations и осуществляя ряд тонких подмен отдельных внутренних методов ActiveRecord::Base (таких как find()); эти его особенности нужно иметь в виду при использовании метода find_by_sql(), который подмене не подвергается.

> **ВНИМАНИЕ**
> Названия локализаций, передаваемые Locale.set состоят из кода языка (из таблицы globalize_languages) и кода страны (из таблицы globalize_countries). Все бы хорошо, но поскольку перевод сохраняется по языковому признаку, а не по месту локализации, если, к примеру, потребуется особой перевод на канадский вариант английского языка, к таблице globalize_languages придется добавить новую языковую строку.

Локализация — вещь забавная, и она может показаться несколько сложной, но с использованием Globalize с ней нетрудно справиться.

## Обсуждение

Чтение слева направо ведется не во всех языках! Нужно проявить внимание и к таким языкам, как арабский и иврит, и поддерживать правостороннюю верстку страниц (подсказка: проверяя значение, возвращаемое методом Locale.active.language.direction(), загружайте другую таблицу стилей, и, может быть, даже размещайте надписи для полей формы слева или справа, в зависимости от направления письма).

Разумеется, мы не затронули всех возможностей внешнего модуля Globalize; в нем имеются такие функции, как образование формы множественного числа существительного (pluralization), маршрутизация с использованием локализованных шаблонов и также валютный класс Currency, использование которого в данном случае не рассматривалось. Модуль Globalize битком набит полезными функциями, поэтому возьмите его на заметку, здесь мы всего лишь подогрели ваш аппетит!

**СМ. ТАКЖЕ** На веб-сайте Globalize¹ выложены дополнительные сведения об этом внешнем модуле, включая ответы на наиболее часто задаваемые вопросы, примеры и информация на более сложные темы.

### Рецепт закуски № 62. Ваш друг — консоль

Одним из лучших средств перехода в Rails из других платформ является команда script/console. Неплохо вообще выработать привычку оставлять открытым окно консоли при работе с Rails-приложениями. Консоль является превосходным средством как для проведения исследований в процессе разработки, так и для администрирования в процессе эксплуатации.

```
chad> ruby script/console
Loading development environment.
>>
```

Вместо того чтобы непосредственно обращаться к базе, если нужно сделать запрос каких-нибудь данных, относящихся к приложению, лучше из консоли напрямую воспользоваться моделями и не набирать SQL в консоли серверного монитора базы данных. То, что вы испытаете при работе с консолью Rails, будет предельно близко к тому, что испытывают ваши конечные пользователи, поскольку при этом используется один и тот же код:

```
>> Person.find_by_first_name("Chad").email
=> "chad@chadfowler.com"
```

Если вы постоянно забываете названия столбцов, то их можно просто запросить:

```
>> Calendar.column_names
=> ["id", "creator_id", "description", "org_id"]
```

Если Ruby скомпилирован с поддержкой readline¹, вы можете при наборе имен классов и методов использовать автозаполнение, активизирующееся по клавише Tab. Наберите часть имени метода, нажмите Tab и увидите список имен методов, соответствующих набранному фрагменту. Кому вообще нужна IDE?! Если вы повторно работаете с одним и тем же классом или объектом, можно изменить область действия текущего сеанса работы, направив ее на этот объект, и тогда все вызываемые методы будут адресоваться только ему:

```
>> me = Person.find_by_first_name("Chad")
...
>> irb me
>> name
=> "Chad Fowler"
>> email
=> "chad@chadfowler.com"
```

Чтобы перейти в исходную среду окружения, нужно лишь набрать команду exit. Если в модели или в поддерживаемые классы внесены изменения и вы хотите, чтобы они нашли свое отражение в уже запущенной консоли, вам не нужно выходить из нее и перезапускать консоль. В Rails 1.0 к перезагрузке классов приведет

> ¹ Чтобы определить, так ли это на самом деле, наберите команду ruby -rreadline -e 'p Readline'. Если Ruby вернет вам слово Readline, значит, он у вас есть!

вызов метода Dispatcher.reset_application!( ). Имеющийся в Rails 1.1 метод reload!( ) позволяет сделать это еще проще.

Если говорить о Rails 1.1, то в ней консоль предоставляет скрытую переменную app, являющуюся экземпляром ActionController::Integration::Session. С ее помощью вы можете напрямую вызывать методы, как будто находитесь внутри действующего комплексного теста¹.

```
>> app.get "/"
=> 302
>> app.follow_redirect!
=> 200
```

### Рецепт № 63. Автоматическое сохранение предварительного содержания формы

#### Благодарность

Я благодарен читателю Дэвиду Винселли (David Vincelli) за идею этого рецепта.

#### Проблема

На заполнение некоторых форм уходит довольно много времени. Разработчики приложений пытаются его сократить всеми доступными средствами, подбирая для своих проектов все более дружественные методы, но иногда что-либо предпринять им просто не под силу. Это, к примеру, касается систем электронной почты, досок объявлений и тех систем, которые по своей природе требуют перед отправкой формы ввода большого объема данных.

Когда я набираю публикацию, предназначенную для всеобщего обозрения, то, прежде чем щелкнуть на кнопке отправки, я хочу убедиться, что в ней все правильно изложено. Но я переживаю за все, что набрано между этими сохранениями. Ваши пользователи также волнуются за набранный материал. Что, если зависнет браузер или возникнут перебои в электропитании и компьютер выключится? Вы потеряете всю проделанную работу. Не знаю, как вы, а я, потратив десять минут на набор какого-нибудь текста только для того, чтобы его тут же потерять, утрачиваю всякое желание набрать его заново. Это происшествие рывает все планы и лишает дальнейшей мотивации. Нам бы не хотелось, чтобы пользователи испытывали подобные негативные ощущения.

Как же дать им возможность сохранять краткие, неопубликованные наброски их работы, присутствующие в форме еще до ее полной отправки? А еще лучше, как можно сделать, чтобы это сохранение происходило без их участия, чтобы им даже не нужно было помнить о необходимости щелкнуть на кнопке «Сохранить»?

#### Решение

Для этого рецепта мы наскоро создадим упрощенный прототип модели, представляющей веб-лог-систему. У публикаций веб-лога есть автор, заголовок, тело

> ¹ См. Рецепт № 43, «Тестирование, охватывающее работу нескольких контроллеров».



以及发布时间戳，显示其创建日期。可以定义以下Active Record迁移来为该模式提供支持。（如果您使用的是Rails 1.1或更新版本，则在下一步创建Post模型时，迁移文件将自动生成。）

```ruby
AutomaticallySaveADraft/db/migrate/001_add_posts_table.rb

def self.up
    create_table :posts do |t|
        t.column :author, :string
        t.column :title, :string
        t.column :body, :text
        t.column :created_at, :datetime
    end
end
```

为了支持此模式，我们将使用自动生成的模型原始版本：

```
chad> ruby script/generate model Post
exists app/models/
exists test/unit/
exists test/fixtures/
create app/models/post.rb
create test/unit/post_test.rb
```

为了最大限度地简化用户操作，我们将使用Ajax异步保存草稿。因此，不要忘记包含Rails内置的JavaScript文件。通常我将其放在应用程序布局的`<head>`标签中：

```erb
<%= javascript_include_tag :defaults %>
```

为了管理我们的博客发布，我们将生成一个名为PostsController的控制器。然后，我们将创建一个简单的动作和一个用于创建新发布的表单。该动作将管理此表单（在其中创建新的发布Post）以及保存Post到数据库的表单回调：

```ruby
AutomaticallySaveADraft/app/controllers/posts_controller.rb

def new
    if request.get?
        @post = session[:post_draft] || Post.new
    else
        @post = Post.create(params[:post])
        session[:post_draft] = nil
        redirect_to :action => 'list'
    end
end
```

除了会话变量session[:post_draft]外，此示例中可能没有其他不寻常之处。我们马上会深入探讨这一点，但您可能已经开始猜测这里发生了什么。以下是与控制器相关的视图，它使用了Rails 1.1新增的form_for()方法。如果您未使用Rails 1.1或更新版本，则需要调整此视图以使用Rails之前用于辅助创建表单的方法。

```erb
AutomaticallySaveADraft/app/views/posts/new.rhtml

<% form_for :post, @post,
        :url => { :action => "new" },
        :html => {:id => 'post_form'} do |f| %>
    标题: <%= f.text_field :title %><br/>
    正文: <%= f.text_area :body %><br/>
    <%= submit_tag "保存发布" %>
<% end %>
<div id='draft-message' style='color:red;'></div>
<%= observe_form 'post_form',
        :url => {:action => 'save_draft'},
        :update => 'draft-message',
        :frequency => 30 %>
```

表单本身没有特别之处，而*真正*有趣的是紧随表单定义之后的代码。这里有一个空的`<div>`标签，标记为draft-message，以及一个表单观察器，它根据其工作结果更新此`<div>`标签的内容。每30秒，表单内容将被发送到以下动作：

```ruby
AutomaticallySaveADraft/app/controllers/posts_controller.rb

def save_draft
    session[:post_draft] = Post.new(params[:post])
    render :text => "<i>草稿已于 #{Time.now} 保存</i>"
end
```

简单而高效。save_draft()动作将表单内容以Post对象的形式保存到会话中，然后发送一条消息（该消息将填充我们之前空的、标记为draft-message的HTML `<div>`标签），通知用户草稿已保存。

回到我们的new()动作，我们可以看到，如果存在Post对象，则以下代码行会使用该对象；否则将初始化一个新对象：

```ruby
@post = session[:post_draft] || Post.new
```

当Post对象最终被提交时，new()动作将将其从会话中移除。

现在，您可以加载表单，输入一些想法，并等待出现草稿保存消息。这样在提交表单之前浏览网页就安全了。您可以返回该表单，您所有的思考都将保持完整，准备好发布。

### 配方 64. 验证非Active Record对象

#### 问题

您有一些模型对象不涉及数据库，但需要进行验证。您希望在此情况下也能使用Active Record的验证环境来声明这些对象的验证顺序。您还希望在视图中使用error_messages_on()和error_messages_for()辅助方法。

那么，如何让单独创建的模型对象与Active Record的验证环境协同工作？

#### 解决方案

Active Record的验证环境在一个模块中实现，该模块是ActiveRecord::Base类的一部分。该模块包含了声明验证、执行验证以及管理验证错误消息和输出所需的所有代码。在理想世界中，使用这些功能将与本示例所示的一样简单：

```ruby
class MySpecialModel < SomeOtherInfrastructure
  include ActiveRecord::Validations
end
```

遗憾的是，我们的世界并不完美，我们不能以如此简单的方式使用Active Record的验证环境。如果您尝试按常规顺序使用代码，您会发现，当ActiveRecord::Validations模块成为MySpecialModel的一部分时，它会尝试按名称调用与其相关的某些方法，而这些方法我们并未定义。它在调用valid?()方法时也会拒绝工作，因为这将尝试调用一个或多个动态生成的方法，而这些方法在此情况下不存在。

如果您跟踪这些错误并逐一修复，您可能会得出以下模块：

```ruby
ValidatingNonARObjects/lib/validateable.rb
module Validateable
  [:save, :save!, :update_attribute].each{|attr| define_method(attr){}}
  def method_missing(symbol, *params)
    if(symbol.to_s =~ /^(.*)_before_type_cast$/)
      send($1)
    end
  end

  def self.append_features(base)
    super
    base.send(:include, ActiveRecord::Validations)
  end
end
```

将此模块放入lib/validateable.rb文件，您就可以将其混入您自己的、不涉及Active Record的模型中。现在，就验证和错误报告而言，您的模型实际上与真正的Active Record模型无异。

以下是一个不涉及Active Record本身但支持Active Record验证环境的模型示例：

```ruby
ValidatingNonARObjects/app/models/person.rb

class Person
  include Validateable
  attr_accessor :age
  validates_numericality_of :age
end
```

要触发验证，只需调用属于模型的valid?()方法即可。它将根据对象是否通过验证返回true或false，并填充模型对象的errors属性，使错误消息可供Active Record的视图辅助方法使用。

以下是与验证环境交互的Rails控制台示例：

```
chad> ruby script/console
>> person = Person.new
=> #<Person:0x236e180>
>> person.age = "NOT A NUMBER"
=> "NOT A NUMBER"
>> person.valid?
=> false
>> person.errors
=> #<ActiveRecord::Errors:0x236b430 @base=#<Person:0x236e180 @age="NOT A NUMBER", @errors=#<ActiveRecord::Errors:0x236b430 ...>>>
@errors={"age"=>["is not a number"]}>
>> person.age = 30
=> 30
>> person.valid?
=> true
>> person.errors
=> #<ActiveRecord::Errors:0x236b430 @base=#<Person:0x236e180 @age=30>>
```

#### 讨论

Ruby的动态特性允许我们进行许多技巧，使我们的对象能够按照我们期望的方式行事。这既强大又危险。在本例中，为了达到目的，我们依赖于对Active Record验证支持内部结构的深入了解。这种方法的问题在于，当Active Record的内部行为发生变更，变得与旧版本不兼容时，我们的验证补丁将停止工作。如果您预期到这种转折点并知道如何解决问题，那就很好。如果不知道，那么您可能需要创建自己的验证环境。

### 配方 65. 创建允许的HTML标签列表

#### 致谢

本配方由书籍测试读者肖恩·芒特卡斯尔（Sean Mountcastle）基于科恩·艾斯沃格尔斯（Koen Eijsvogels）在书籍论坛上提出的想法创建。

#### 问题

您希望允许用户使用特定的HTML标签，同时禁止使用所有其他标签。这有助于应对诸如意外破坏网站格式的问题，或防止更恶意的问题，如在评论中传播垃圾信息。

#### 解决方案

创建此类可用列表有两种方法：在用户输入完成后过滤，将过滤后的版本保存在数据库中；或仅在显示时对该输入进行过滤。我们将选择后者，因为如果出现问题，保留用户实际输入的记录更好，以便有机会查明不利情况的原因。

我们将通过创建一个用于视图的辅助方法来实现此功能，并将其命名为whitelist()。在lib/rails_patch/text_helper.rb目录下创建一个名为text_helper.rb的新文件，并添加以下代码：

```ruby
EasyHTMLWhitelists/lib/rails_patch/text_helper.rb
module ActionView
  module Helpers
    module TextHelper
      ALLOWED_TAGS = %w(a img) unless defined?(ALLOWED_TAGS)

      def whitelist(html)
        # 仅在绝对必要时执行此操作
```

```ruby
if html.index("<")
    tokenizer = HTML::Tokenizer.new(html)
    new_text = ""

    while token = tokenizer.next
        node = HTML::Node.parse(nil, 0, 0, token, false)
        new_text << if node === HTML::Tag &&
            ALLOWED_TAGS.include?(node.name)
            node.to_s
        else
            node.to_s.gsub(/</, "&lt;")
        end
    end

    html = new_text
end
html
end
end
end
end
```

此代码允许在模块 `ActionView::Helpers::TextHelper` 的内容中直接添加一个辅助方法，即在定义所有类似 Rails 自带辅助方法的地方。这样一来，我们的辅助方法就将在应用程序的所有视图中可用。

请注意，此辅助方法使用了 `HTML::Tokenizer` 类。这是一个简单的 HTML 解析器，随 Rails 一起提供。其主要操作流程是：我们解析一段文本（但仅在其中出现任何 HTML 标签时才进行解析），并将任何不在白名单中的 HTML 标签的开头字符 `<` 替换为 `&lt;`。

现在需要使此辅助方法对我们的应用程序可用。最简单的方法是在 `config/environment.rb` 文件的末尾添加以下行：

```ruby
require_dependency 'rails_patch/text_helper'
```

重启应用程序后，`whitelist()` 方法将在您的所有视图中可用。在任何您想要对来自用户的数据应用白名单的地方，您可以插入以下调用：

```erb
<%= whitelist(@数据) %>
```

#### 讨论

在此方案中，我们利用了 Ruby 中类（在本例中也包括模块）是开放的这一特性，并使用我们自己的方法修补了 Rails 所属的 `TextHelper` 模块。这种被称为猴子补丁（monkey patching）的小幅改进技术。

作为替代，我们也可以在应用程序所属的 `application_helper.rb` 文件中定义此辅助方法。两种方式都可行，但我们选择的方式使得仅通过提取和移动一个文件，就能在其他应用程序中使用此功能特性。

如果您希望允许使用更多的标签，仅限于使用指向标签和图像标签，请在以下行中将额外的标签添加到 `%w()` 中：
```ruby
ALLOWED_TAGS = %w(a img) unless defined?(ALLOWED_TAGS)
```

**另请参阅** 您可以在 Turro 网络日志的源代码中看到 *猴子补丁* 技术的其他应用示例，其中 `ActiveRecord::Base` 和 `ActionController::Components` 类被进行了修改。

### 方案 66. 为操作添加简单的 Web 服务支持

#### 问题

从 Web 浏览器需要获取对相同业务逻辑的调用，无论是发送帖子、使用 XML 服务还是发送 Ajax 请求。那么，在使用相同操作的同时，如何优雅地支持多个表现层逻辑集呢？

#### 依赖条件

- Rails 1.1 或更高版本。

#### 解决方案

以下简单的操作在数据库中创建一个新的 `Contact` 行。接着是一个典型的保存联系人示例，然后重定向到包含所有联系人列表的页面。
`AddDeadSimpleWebServiceSupportToExistingActions/app/controllers/contacts_controller.rb`

```ruby
def create
    @contact = Contact.new(params[:contact])
    if @contact.save
        flash[:notice] = 'Контакт успешно создан.'
        redirect_to :action => 'list'
    else
        render :action => 'new'
    end
end
```

但是，如果客户端发送的不是以普通方式编码的数据，而是 XML 呢？现在我们需要根据访问操作的具体客户端来改变发送的信息？让我们从第一个问题开始，因为它更简单。如何修改我们的操作使其能接受 XML？假设我们有一个如下所示的 Java 程序，用于将数据从遗留系统发送到新的 Rails 应用程序：

`AddDeadSimpleWebServiceSupportToExistingActions/CommandLinePost.java`

```java
import java.io.BufferedReader;
import java.net.URLConnection;
import java.net.URL;
import java.io.InputStreamReader;
import java.io.OutputStreamWriter;

public class CommandLinePost {

    private static void usage()
    {
        System.err.println("usage: java CommandLinePost <url>");
        System.exit(1);
    }

    public static void main(String args[])
    {
        if(args.length > 2)
            usage();
        String endPoint = args[0];
        try {
            String data = "<contact>" +
                            "<name>Kurt Weill</name>" +
                            "<phone>501-555-2222</phone>" +
                            "</contact>";
            URL url = new URL(endPoint);
            URLConnection conn = url.openConnection();
            conn.setRequestProperty("Content-Type", "application/xml");
            conn.setDoOutput(true);
            OutputStreamWriter wr =
                new OutputStreamWriter(conn.getOutputStream());
            wr.write(data);
            wr.flush();

            BufferedReader rd =
                new BufferedReader(new
                                    InputStreamReader(conn.getInputStream()));
            String line;
            while ((line = rd.readLine()) != null) {
                // 试想这段代码将数据重定向回我们继承的
                // Java 系统。为简化起见，我们在此仅将其打印出来。
                System.out.println(line);
            }
            wr.close();
            rd.close();
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```

我们需要对操作进行哪些修改才能使其接受类似的传入 XML 并将其转换为可以处理的形式？实际上，不需要任何修改。

默认情况下，任何指定了内容类型为 `application/xml` 的 POST 请求，都会被 Rails 内置的 `XmlSimple` 类解析，并转换成我们熟悉的参数哈希表，该哈希表通常通过 `params` 方法在您的控制器中可用。为了将 XML 转换为哈希表，Rails 使用简单但有效的规则。如果根元素（如此处所示）名为 `<contact>`，则参数将通过 `params[:contact]` 访问。

如果 `<contact>` 标签有一系列子标签，那么它在 `params` 列表中将被转换为数组。否则，像本例中一样，它将被转换为一个哈希表，其中子元素的名称用作键。因此，如果您以 Rails 预期的方式创建 XML 结构，参数将被填充，就像它们是从 HTML 表单发送的一样。

现在让我们回到食谱开头提出的第二个问题：我们如何根据访问我们操作的客户端类型发送不同的响应？我们可以一起想出办法，让不同的客户端传递一些特殊参数。或者，如果设置了 HTTP `USER_AGENT` 字段，我们可以检查它。我们可以根据发送给操作的内容类型做出判断。

但有一个更吸引人的方法。根据规范，HTTP 支持一个名为 `Accept` 的头字段。在此字段中，客户端可以列出所有它能够接受的 MIME 类型（在此上下文中，从技术上讲称为格式范围）。

因此，作为一个简单的例子，浏览器可以传递类似 `text/html,text/plain` 的值，以表示接受这两种格式。

客户端也可以传递通配符，例如 `text/*` 或甚至 `*/*`。然后服务器必须提供最典型请求类型（服务器能够返回的类型）的内容。客户端还可以在每个内容类型后添加分号分隔的 `q` 参数。这被称为质量参数，可用于进一步指定传输格式范围中的首选顺序。
```



## 这种方法的优势在于它按照HTTP标准的预期用途来使用该标准。这种行为模式得到了许多HTTP客户端的支持，而且在您的Web服务中实现Accept头也很容易。但这里的缺点是：标准越多，其实现逻辑就越复杂，这与我们最初简洁的构想相比会显得更繁琐。

幸运的是，在Rails 1.1中，这种逻辑已经内置于框架本身。通过使用新的`respond_to()`方法，配置单一动作对不同格式范围（从而对不同类型客户端）的响应，变得轻而易举。

以下是开头部分给出的`create()`动作的修订版本：

```ruby
AddDeadSimpleWebServiceSupportToExistingActions/app/controllers/contacts_controller.rb

def create
  @contact = Contact.create(params[:contact])
  respond_to do |wants|
    wants.html do
      flash[:notice] = 'Контакт успешно создан.'
      redirect_to :action => 'list'
    end
    wants.xml do
      render(:xml => @contact.to_xml, :status => "201 Created" )
    end
    wants.js
  end
end
```

我们的新版本动作在客户端期望HTML时，其行为与之前类似。然而，如果客户端期望XML，它会将HTTP状态码设置为201（相应地表示*成功创建*），然后使用模型中现有的新方法`to_xml()`将XML发送给客户端。此方法发送的XML遵循与入站XML所期望遵循的相同基本约定。由于我们在调用`render()`方法时使用了`:xml`参数，响应的内容类型会自动为我们设置为`application/xml`。

最后，如果客户端期望JavaScript（例如，由Rails内置的Prototype库生成的异步请求的情况），则不需要任何特殊代码，因此在这种情况下使用的是Rails的原始行为，动作将继续发送名为`create`的模板。这种行为非常适合Ajax动作，对于这些动作，使用RJS模板是首选。

请注意，要让客户端实现我们讨论的这种行为，需要在客户端程序中添加Accept头。以下是来自我们之前讨论过的示例的Java代码，它将客户端配置为接收XML：

```java
conn.setRequestProperty("Accept", "application/xml");
```

就是这样！如果重新编译代码并再次运行，当我们调用`create()`动作时，我们将得到一个外观良好且可用的XML响应。

#### 讨论

如果默认的解析器参数规则不符合您的需求，您可以定义自己的规则。例如，如果需要解析RSS文档而不是XML，则可以在`config/environment.rb`文件中定义自己的解析器参数，可能如下所示（代码借用自Rails API文档并稍作修改）：

```ruby
mime_type = Mime::Type.lookup('application/rss+xml')
ActionController::Base.param_parsers[mime_type] = Proc.new do |data|
  node = REXML::Document.new(data)
  { node.root.name => node.root }
end
```

## 第6章

## 与电子邮件相关的食谱

### 食谱编号67. 发送具有丰富格式的简化版电子邮件消息

#### 问题

尽管围绕万维网所提供的一切曾有过多年的狂热，但互联网无可争议的关键应用程序一直是电子邮件。即使在极具现代感的Web 2.0世界中，电子邮件在信息传播领域也扮演着日益重要的角色。在应用程序中使用Web 2.0技术旨在简化用户的生活。在互联网源源不断的信息流中，通过电子邮件获取信息使用户能够了解他可能订阅的众多Web应用程序中每一个的动态。

可以说，互联网宠坏了所有电子邮件用户。我们已经习惯了精美的HTML应用程序，以至于过去完全满足我们的简单纯文本电子邮件与之相比显得相当单调。此外，从纯文本中提取最重要的信息要困难得多。因此，随着时间的推移，电子邮件消息变得越来越丰富。但另一方面，电子邮件和短信的使用也在以惊人的速度增长，这使得它们对于互联网应用程序也变得至关重要。那么，获取手机消息最简单、最普遍的方式是什么？没错，就是电子邮件。

所以，我们拥有的是挑剔的用户，他们既使用改进的邮件客户端程序，也使用界面简陋的手机。那么，我们该如何创建发送邮件的应用程序，而又事先不知道它最终会落入何处——是手机还是Apple Mail客户端程序？

#### 解决方案

互联网工程任务组（IETF）制定了一个名为`multipart/alternative`的MIME类型标准，旨在解决这个问题。具有`multipart/alternative` MIME类型的消息结构与常规的`multipart/mixed`类型消息（即包含一个或多个附件的消息）完全相同。但是，尽管结构相同，接收者对`multipart/alternative`消息的解释方式却不同。

假设编码为`multipart/alternative`的消息的每一部分是相同信息的替代表示。收到`multipart/alternative`类型的消息后，邮件客户端可以选择最适合它的格式。

在Rails中，发送`multipart/alternative`类型的消息主要有两种方式。让我们来探讨一下。

假设我们要处理的应用程序已经创建，并生成一个新的邮件程序类来包含我们的代码：

```
chad> ruby script/generate mailer Notifier multipart_alternative
exists app/models/
: :
```

我们还要求生成器为我们创建一个名为`multipart_alternative()`的邮件方法。在编辑时，我们将向其中添加自己的逻辑，之后它将呈现以下形式：

```ruby
GracefullyDegradingRichTextEmails/app/models/notifier.rb
第1行  def multipart_alternative(recipient, name, sent_at = Time.now)
第2行    subject              "Something for everyone."
第3行    recipients           recipient
第4行    from                 'barnam@chadfowler.com'
第5行    sent_on               sent_at
第6行    content_type          "multipart/alternative"
第7行
第8行    part :content_type => "text/plain" ,
第9行      :body => render_message("multipart_alternative_plain" ,
第10行                                                     :name => name)
第11行    part :content_type => "text/html" ,
第12行      :body => render_message("multipart_alternative" , :name =>
name)
第13行  end
```

在第6行，消息的MIME类型被设置为`multipart/alternative`。然后，在第8行和第11行，就像发送`multipart/mixed`类型的消息一样，我们为它添加了部分，并为每部分设置了内容类型。在`render_message()`方法调用中，指定了不带扩展名的模板文件名，这些模板保存在`app/views/notifier`目录中。

普通文本版本的视图如下所示：

```
GracefullyDegradingRichTextEmails/app/views/notifier/multipart_alternative_plain.rhtml

Hi <%= @name %>!

This is a plain-text message. Enjoy!
```

而，为了体现"替代"（**alternative**）一词，HTML版本如下所示：

```
GracefullyDegradingRichTextEmails/app/views/notifier/multipart_alternative.rhtml

<html>
  <body>
    <h1>Hi <%= @name %>!</h1>
    This is a rich-text message. Enjoy!
  </body>
</html>
```

这就是全部所需！现在我们可以发送消息并看看结果如何：

```
chad> ruby script/runner 'Notifier.deliver_multipart_alternative( \
    "Chad Fowler <chad@chadfowler.com>", \
    "Chad")'
```

在我的Macintosh计算机上，此消息显示如下：

![](img/b84f700fea07c0546b1a59952b790fb7_228_0.png)

在简化版控制台邮件客户端（http://www.mutt.org/）的屏幕上，同一消息显示如下（参见下一页的图片）。

现在，让这一切运转起来之后，让我们简化一些东西。我不知道你们怎么想，但当我看到这些用于设置消息各个部分的`part()`方法调用时，我认为它们看起来不太符合Rails的风格。为什么不让这段代码具备所有其他Rails代码的特点，并且只是*自动识别*我打算做什么呢？

我们力所能及。让我们通过在`Notifier`类中创建另一个方法来演示这一点：

```
GracefullyDegradingRichTextEmails/app/models/notifier.rb

def implicit_multipart(recipient, name, sent_at = Time.now)
  subject "Something for everyone."
end
```



### 食谱第68号：测试接收的电子邮件

#### 问题

假设你正在开发一个处理传入电子邮件的应用程序。如果每次修改电子邮件处理器后都需要发送消息并等待结果，开发过程将变得缓慢且复杂。团队中的一些开发者可能无法在其开发使用的计算机上轻松启动邮件服务器，因此，到目前为止，与电子邮件处理相关的组件开发仅限于那些拥有可运行邮件服务器的开发者。你需要一个有效的测试工具来测试电子邮件消息处理代码。

#### 解决方案

测试通过 Action Mailer 接收的传入邮件消息的支持，并不像测试发送的邮件消息那样明显。对于通过 Action Mailer 发送的所有邮件，有相当具体的测试工具，而与此同时，如何测试*传入*消息的处理过程则不太明确。

幸运的是，测试传入消息的过程并不比测试传出消息困难多少，尽管它呈现得不如测试传出消息那样直观。为了理解这一点，让我们简要了解一下如何设置传入消息的处理。为了不使讨论复杂化，我们假设使用 sendmail 和 procmail 程序。有关使用 Rails 设置邮件处理的详细信息，请参阅《Ruby on Rails：开发复杂Web应用程序》第19章[2]或访问：http://wiki.rubyonrails.com/rails/pages/HowToReceiveEmailsWithActionMailer。

在典型的 sendmail 系统中，你可以在主目录中设置 .forward 文件，指定接收传入消息的电子邮件地址。如果定义的不是电子邮件地址，而是一个管道符号（|），后面跟着一个程序名称，那么传入的消息将通过*管道*传递到该程序的标准输入以供进一步处理。.forward 文件的一个简单示例可能如下所示：

```
"|procmail"
```

然后，procmail 程序将在用户的主目录中查找名为 .procmailrc 的文件，该文件包含 procmail 按顺序处理传入消息的指令，这些指令以可配置的规则集形式呈现。我们不会深入探讨这些规则，只需说明以下 .procmailrc 文件指示 procmail 将所有传入消息通过管道传递到名为 mail_receiver 的 Rails 应用程序——具体来说，是传递到其 Receiver 类。（我们将命令分成多行以适应页面显示。）

```
:0 c
* 
| cd /home/listener/mail_receiver && \
/usr/bin/ruby script/runner 'Receiver.receive(STDIN.read)'
```

从创建测试的角度来看，以下片段值得关注：
Receiver.receive(STDIN.read)

Action Mailer 中的电子邮件接收器接收未处理的电子邮件消息，在本例中，我们将其配置为通过应用程序的标准输入传递。因此，要在测试模式下启动邮件接收器，只需获取原始的邮件文本并将其传递给接收器的 receive() 方法即可。

让我们停止空谈，付诸行动吧！

如果你的生活和我一样，那么每天邮箱里都会塞满各种商业提议，这些提议在任何情况下都不能错过。无论是好的交易、神奇的营养补充剂，还是通过帮助某人将一定金额从一个银行账户转移到另一个账户来赚取数百万美元，我总是担心收到太多来自亲人和朋友的邮件，以至于可能错过这些对我来说无比珍贵的消息之一。因此，为了演示在 Rails 中测试传入邮件消息处理器的过程，我们将从一个小型应用程序开始，该应用程序帮助我们筛选所有传入的商业提议，以确保不会错过任何一个。

首先，我们使用 script/generate 命令设置邮件程序：

```
chad> ruby script/generate mailer Receiver
: :
create app/models/receiver.rb
test/unit/receiver_test.rb
```

正如 Rails 世界中常见的情况，生成器不仅为我们创建了电子邮件接收器的模板，还创建了单元测试文件。在开始填充此文件之前，让我们先看看它的原始形式：

TestingIncomingEmail/test/unit/receiver_test_pristine.rb

```
require File.dirname(__FILE__) + '/../test_helper'
require 'receiver'
class ReceiverTest < Test::Unit::TestCase
    FIXTURES_PATH = File.dirname(__FILE__) + '/../fixtures'
    CHARSET = "utf-8"
    include ActionMailer::Quoting
    def setup
        ActionMailer::Base.delivery_method = :test
        ActionMailer::Base.perform_deliveries = true
        ActionMailer::Base.deliveries = []
        @expected = TMail::Mail.new
        @expected.set_content_type "text", "plain", { "charset" => CHARSET
        }
    end

    private
    def read_fixture(action)
        IO.readlines("#{FIXTURES_PATH}/receiver/#{action}" )
    end
    def encode(subject)
        quoted_printable(subject, CHARSET)
    end
end
```

文件结构的主要部分旨在支持测试传出消息。除了标准的测试平台外，对我们来说最合适的组件是 read_fixture() 方法。它没有什么神奇之处，只是为我们提供了如何处理我们准备提供给电子邮件接收器的原始邮件文本的线索。也就是说，我们可以将每条消息保存在应用程序的 test/fixtures/receiver 目录中的一个文本文件中。如果这样做，那么只需调用生成的 read_fixture() 方法，并将返回的数据传递给 Receiver 类的 receive() 方法即可。因此，我们需要的只是一些原始的邮件文本。由于它仅仅是文本，我们可以手动创建，但我们手头也有读取不需要的消息的功能，而且时间就是金钱！事实上，大多数客户端邮件程序通常都具有我们并不经常使用的功能，即显示电子邮件消息的原始文本。

如果你能在邮件客户端程序中实现此功能，可以向自己发送具有所需特征的测试消息，或者从收件箱中提取现有消息，然后简单地将其原始源文本复制并粘贴到一个文本文件中。然后，需要将此文件保存在用于测试数据的目录中。

**THUNDERBIRD**

> 如果你的邮件客户端程序不允许查看消息的原始形式，请尝试使用 Thunderbird 程序（http://www.mozilla.com）。这是一个免费的、跨平台的程序，提供了显示消息原始源文本的功能。在“视图”菜单中查找“消息源”（Message Source）选项（以原始 HTML 形式）。

由于我们即将创建一个帮助在收件箱中筛选众多有利可图的提议的代码，我提取了一封具有相应价值的电子邮件：

---
收件人    收件人
发件人          'barnam@chadfowler.com'
发送时间       sent_at
正文(:name => name)
结束
```

但是之前的所有代码都到哪里去了呢？答案隐藏在相应视图文件的名称中。与前一个示例中相同的视图保存在 app/views/notifier/ 目录中，文件名分别为 implicit_multipart.text.html.rhtml 和 implicit_multipart.text.plain.rhtml。

Action Mailer 识别这些模板，通过文件名识别其结构，自动将消息的 MIME 类型设置为 multipart/alternative，并根据每个视图文件名中隐含的内容类型添加每个发送的视图。

> **注意**
> 在撰写本文时，Rails 和外部 Localization 模块之间存在已知的不兼容性。在它解决之前，基于文件名隐式指定内容类型的 multipart/alternative 技术将无法正常工作。你将不得不像第一个示例中那样显式地添加所有内容。

在 Rails 极大地方便了发送 multipart/alternative 格式的消息之后，可以放心地将 HTML 发送到手机了。

#### 讨论

我们的读者 Peter Michaux 提出了以下观点：如果超出这里给出的简单示例范围，就会想在 HTML 格式的消息中使用图像和样式表（CSS）。为此需要解决一些问题，强烈建议研究 Campaign Monitor 网站上的材料，可通过 http://www.campaignmonitor.com/blog/archives/2006/03/a_guide_to_css_1.html 访问。



Return-Path: <webmaster@elboniabank.com>
Received: from [192.168.0.100] (c-192-168-0-1.sd.o.nonex.net [192.168.0.100])
by rasp.chadfowler.com (8.12.10/8.12.10) with ESMTP id jBLUc021232
for <chad@chadfowler.com>; Wed, 21 Dec 2005 11:19:40 -0500
Mime-Version: 1.0 (Apple Message framework v746.2)
Content-Transfer-Encoding: 7bit
Message-Id: <E75372B2-32AD-402B-B930-5421238557921@chadfowler.com>
Content-Type: text/plain; charset=US-ASCII; format=flowed
To: chad@chadfowler.com
From: N'Dugu Wanaskamya <webmaster@elboniabank.com>
Subject: **机密机会**
Date: Wed, 21 Dec 2005 04:19:00 -0700
Bulwayo, Republic of Elbonia.

我的荣幸，

这是一份背景提案，但实际是一份呼吁，恳求您毫无保留地协助完成一项需要最高机密性的紧急交易。尽管这种方式看似急迫，但我向您保证，关于此提案您可能需要提出的任何问题或需要了解的任何其他事项，都将得到充分解答，以使您更清晰地理解它，从而达成一个成功的结论。

毫无疑问，这个提案会让您感到忧虑，我恳请您务必保持最高机密性，并请放心，这笔交易对我们双方都将是极其有利可图的。另请注意，我们将需要您协助在您的国家投资我们的份额。

谢谢并致以问候，
N'Dugu Wanaskamya 先生
第一埃博尼亚银行

Мы сохраним этот текст в файле под названием `confidential_opportunity`, в каталоге `test/fixtures/receiver`, который принадлежит корневому каталогу приложения. Теперь мы можем создать простой тест, чтобы убедиться, что все работает, как и ожидалось. Добавьте в файл `receiver_test.rb` следующий код (расположив его выше методов, объявленных частными — private):

```
TestingIncomingEmail/test/unit/receiver_test.rb
def test_fixtures_are_working
    email_text = read_fixture("confidential_opportunity").join
    assert_match(/opportunity/i, email_text)
end
```

Это всего лишь тест на «продувку», чтобы убедиться, что мы можем добраться до проверочных данных и получить на выходе строковую переменную, которая затем может быть предоставлена получателю почты. Запустите тест. Он должен заработать. Если этого не произойдет, то, скорее всего, файл был размещен не там, где надо. Вы сможете легко обнаружить просчет, если проследите за всеми сделанными шагами:

```
chad> ruby test/unit/receiver_test.rb
Loaded suite test/unit/receiver_test
Started
.
Finished in 0.068315 seconds.
1 tests, 1 assertions, 0 failures, 0 errors
```

Теперь, когда у нас есть надежно настроенная сеть передачи данных, можно приступить к созданию кода. Цель нашего приложения — каким-то образом отделить значимые для нас сообщения электронной почты от тех, которые только засоряют почтовый ящик. В конечном счете мы создадим простую модель для хранения сообщений и их рейтинговой нумерации. Чем выше рейтинг, тем больший интерес представляет сообщение. Здесь мы не будет вдаваться в подробности структуры данных, а просто возьмем в расчет то, что у нас есть модель по имени Mail (с соответствующей ей таблицей mails), в которой содержатся ожидаемые нами следующие свойства: тема — subject, тело сообщения — body, отправитель — sender, и т. д., а также числовое свойство рейтинга — rating.

Начнем с малого и протестируем только обработку сообщения, чтобы убедиться, что оно добавляется в базу данных. Давайте сначала напишем тест:

```
# TestingIncomingEmail/test/unit/receiver_test.rb
def test_incoming_email_gets_added_to_database
    count_before = Mail.count
    email_text = read_fixture("confidential_opportunity").join
    Receiver.receive(email_text)
    assert_equal(count_before + 1, Mail.count)
    assert_equal("CONFIDENTIAL OPPORTUNITY", Mail.find(:all).last.subject)
end
```

Этот тест не сможет быть успешно завершен, поскольку у нас еще не создан получатель почты. И все же давайте его запустим. Посмотрим, как он потерпит неудачу, чтобы почувствовать облегчение потом, когда он, наконец, будет пройден.

```
chad> rake test_units
(in /Users/chad/src/FR_RR/Book/code/TestingIncomingEmail)
/usr/local/bin/ruby -Ilib:test
"/usr/local/lib/ruby/.../rake_test_loader.rb" "test/unit/mail_test.rb" "test/unit/receiver_test.rb"
Loaded suite /usr/local/lib/ruby/.../rake_test_loader
Started
..F
Finished in 0.157008 seconds.
1) Failure: test_incoming_email_gets_added_to_database(ReceiverTest)
[./test/unit/receiver_test.rb:31]:
<3> expected but was <2>.
3 tests, 3 assertions, 1 failures, 0 errors
```

Теперь мы заставим этот тест успешно отработать. Давайте создадим получатель электронной почты. Отредактируем файл app/models/receiver.rb, придав ему следующий вид:

```
TestingIncomingEmail/app/models/receiver_2.rb
class Receiver < ActionMailer::Base
  def receive(email)
    Mail.create(:subject => email.subject, :body => email.body,
                :sender => email.from, :rating => 0)
  end
end
```

Здесь мы просто создаем новый экземпляр класса Mail и наполняем его содержимым входящего сообщения. Но свойство rating устанавливаем в 0. Давайте выработаем простое правило для увеличения рейтинга любого сообщения, в котором содержится слово opportunity (возможность). И опять начнем с теста:

```
TestingIncomingEmail/test/unit/receiver_test.rb
def test_email_containing_opportunity_rates_higher
  email_text = read_fixture("confidential_opportunity").join
  Receiver.receive(email_text)
  assert(Mail.find_by_subject("CONFIDENTIAL OPPORTUNITY").rating > 0)
end
```

А простейший вариант реализации нашего правила будет выглядеть примерно так:

```
TestingIncomingEmail/app/models/receiver_2a.rb
class Receiver < ActionMailer::Base
  def receive(email)
    rating = 0
    if(email.subject + email.body =~ /opportunity/i)
      rating += 1
    end

    Mail.create(:subject => email.subject, :body => email.body,
                :sender => email.from, :rating => rating)
  end
end
```

Нетрудно понять, как можно продолжить эту цепочку действий, понижая рейтинг сообщения, если оно получено от родственников и друзей, или повышая его, если сообщение пришло из некой страны под названием Republic of Elbonia (известной распространительницы очень выгодных финансовых предложений для непредупрежденного предпринимателя). Мы оставим вас на время, чтобы дать возможность составить обо всем этом свое представление. А что, если нужно будет проверить прикрепления, которые могут быть у сообщения? Как их протестировать?

## 食谱 68：测试入站电子邮件

Хотя почтовые прикрепления зачастую состоят из материала, который сам по себе текстом не является, но для передачи по Интернету они кодируются, как текст. Это нам на руку, значит, используемые подходы менять не придется. Вот как может выглядеть необработанный текст сообщения, имеющего прикрепление:

```
TestingIncomingEmail/test/fixtures/receiver/latest_screensaver
Return-Path: <chad@chadfowler.com>
Received: from [192.168.0.100] (c-24-8-92-53.hsd1.co.comcast.net [24.8.92.53])
        by ns1.chadfowler.com (8.12.10/8.12.10) with ESMTP id jBN2fhUc007473
        for <chad@chadfowler.com>; Thu, 22 Dec 2005 21:41:43 -0500
Mime-Version: 1.0 (Apple Message framework v746.2)
To: chad@chadfowler.com
Message-Id: <689771CD-862F-49CB-B0E8-94C1517EB5C5@chadfowler.com>
Content-Type: multipart/mixed; boundary=Apple-Mail-1-231420468
From: Chad Fowler <chad@chadfowler.com>
Subject: 最新的新屏幕保护程序！
Date: Thu, 22 Dec 2005 19:28:46 -0700
X-Mailer: Apple Mail (2.746.2)
X-Spam-Checker-Version: SpamAssassin 2.63 (2004-01-11) on ns1.chadfowler.com
X-Spam-Level: *
X-Spam-Status: No, hits=1.2 required=5.0 tests=BAYES_01,RCVD_IN_DYNABLOCK, RCVD_IN_SORBS autolearn=no version=2.63
--Apple-Mail-1-231420468
Content-Transfer-Encoding: 7bit
Content-Type: text/plain;
        charset=US-ASCII;
        delsp=yes;
        format=flowed

嘿，兄弟，我想你会喜欢看这个。这是最新的新屏幕保护程序。办公室里的每个人都喜欢它！

--Apple-Mail-1-231420468
Content-Transfer-Encoding: base64
Content-Type: application/zip;
        x-unix-mode=0644;
        name="screensaver.zip"
Content-Disposition: attachment;
        filename=screensaver.zip
iVBORw0KGgoAAAANSUhEUgAAABAAAAAQCAIAAACkQlCVAAAAAXNSR0IArs4c6QAAAARnQU1BAACx
jwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAAA2SURBVDhPY/hPIWBkZARxQBywBEhgUJxA
MnABkA2RAXKAsQEGQDaQDEwMGAAAZ7kE8e2uL8wAAAAASUVORK5CYII=
--Apple-Mail-1-231420468--
```

... 4Bv4JE4RyYntVaLtouSfBg28b6Dgse+7vFJvL6V/J+g+1nVd12XZtu2eGlZhmqaU0umGlJLW+ulIrfWRPj2ptWatvaStta21rzufwHsfY7yAGKP3/jkQkVKKMeZojTG1lMuIE+j7fp7no53nue/774CI5JydcyLinMs5y62uQClVa+26rtaqlPoZiEgIYRzHEML9SEQe//G3AgAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAMBfAe8r3B9sCnIPeQAAABJRUErkJggg==

-Apple-Mail-1-231420468-

如果我们需要跟踪屏幕保护程序（screensavers）以及其他类似的、我们时不时会收到的附件，可以添加另一条规则，并在测试中断言，附带的 zip 文件会提高电子邮件消息的 `rating` 属性值：

```
TestingIncomingEmail/test/unit/receiver_test.rb
def test_zip_file_increases_rating
    email_text = read_fixture("latest_screensaver" ).join
    Receiver.receive(email_text)
    assert(Mail.find_by_subject("The latest new screensaver!" ).rating > 0)
end
```

然后，我们可以在电子邮件接收器中添加检查 zip 文件的代码，这样测试就会通过：

```
TestingIncomingEmail/app/models/receiver_3.rb
class Receiver < ActionMailer::Base
    def receive(email)
        rating = 0
        if(email.subject + email.body =~ /opportunity/i)
            rating += 1
        end
        if email.has_attachments?
            email.attachments.each do |attachment|
                rating += 1 if attachment.original_filename =~ /zip$/i
            end
        end

        Mail.create(:subject => email.subject, :body => email.body,
                :sender => email.from, :rating => rating)
    end
end
```

随着应用程序的发展，可能需要重构，以赋予规则集更大的灵活性。

### 食谱编号 69. 发送带附件的电子邮件

**问题**
需要从 Rails 应用程序发送一封带有附件的电子邮件。

**解决方案**
Action Mailer 将帮助简化发送带附件电子邮件的任务。让我们来看一个简单的例子。
首先，我们将生成一个控制器，为用户提供相应的界面。我们称其为 SpamController：

```
chad> ruby script/generate controller Spam
exists  app/controllers/
      : :
```

然后，我们将生成一个邮件程序。为此，我们将调用生成名为 Spammer 的邮件程序，并让生成器创建一个名为 `spam_with_attachment()` 的唯一邮件方法：

```
chad> ruby script/generate mailer Spammer spam_with_attachment
      : :
create  app/views/spammer/spam_with_attachment.rhtml
create  test/fixtures/spammer/spam_with_attachment
```

让我们看看邮件程序是如何工作的。首先专注于用户界面。
从邮件表单开始。我们将其放在 `app/views/spam/` 目录下的 `index.rhtml` 文件中。该表单接受姓名、收件人电子邮件地址和要上传的文件。请注意，在 `form_tag()` 方法的调用中，表单被声明为多部分（multipart）。这是为了在传输普通表单数据的同时，也能传输上传的文件。表单代码如下所示：

```
SendingEmailsWithAttachments/app/views/spam/index.rhtml
<%= form_tag( { :action => "spam" }, :multipart => true ) %>
    <label for="name" >收件人姓名：</label>
    <%= text_field_tag "name" %><br />
    <label for="email" >发送地址：</label>
    <%= text_field_tag "email" %><br />
    <label for="file" >上传文件：</label>
    <%= file_field_tag "file" %><br />
    <%= submit_tag "Spam!" %>
<%= end_form_tag %>
```

从代码中可以看出，表单数据被传递给名为 `spam()` 的动作。这个动作的首要任务是将权限传递给 `Action Mailer` 类。完成此操作后，将简单地重定向回表单。毕竟，这整个东西被称为垃圾邮件程序——Spammer——所以完全可以推测用户会希望一个接一个地发送邮件。
以下是整个 `SpamController` 类：

```
SendingEmailsWithAttachments/app/controllers/spam_controller.rb

class SpamController < ApplicationController
    def spam
        Spammer.deliver_spam_with_attachment(params[:name],
                                           params[:email],
                                           params[:file])
        redirect_to :action => "index"
    end
end
```

现在我们几乎大功告成。剩下的只是创建实际的电子邮件发送程序。它将在两个文件中实现：邮件程序本身和一个用于发送消息正文的模板。视图实现为一个最简单的 ERb 模板，其名称与邮件类中现有的发送方法名称相同，本例中为 `spam_with_attachment.rhtml`。

```
SendingEmailsWithAttachments/app/views/spammer/spam_with_attachment.rhtml

Hey <%= @name %>,

I thought you'd appreciate this file.

Regards,
Chad
```

所有真正的工作都发生在邮件类中。它看起来像这样：

```
SendingEmailsWithAttachments/app/models/spammer.rb

class Spammer < ActionMailer::Base
    def spam_with_attachment(name, email, file)
        @subject = 'Have a Can of Spam!'
        @body = {:name => name}
        @recipients = email
        @from = 'spam@chadfowler.com'
        unless file.blank?
            attachment :body => file.read,
                       :filename => file.original_filename
        end
    end
end
```

方法代码从设置实例变量开始，`Action Mailer` 使用这些变量来确定邮件应发送给谁以及邮件主题是什么。`@body` 变量包含一个哈希值，这些值将作为局部变量对我们的视图模板可见。
第8行及其包含的 `unless()` 代码块包含用于添加附件的代码。`:body` 参数包含实际要附加的数据，在本例中，这些数据是从用户浏览器提交的多部分表单中读取的。这里还可以包含一个可选的 `:content_type` 参数，用于设置附件邮件的 MIME 类型。在没有显式指定 `:content_type` 的情况下，Rails 默认会将邮件的 MIME 类型设置为 `text/plain`。大多数现代邮件客户端能很好地根据文件名识别 MIME 类型，因此，尽管最好还是发送 MIME 类型，但有时这并非绝对必要。
如果需要，可以向邮件添加多个文件。每次成功调用 `attachment()` 方法都会为邮件创建一个额外的附件。

#### 讨论

Rails 1.0 版本存在一个错误，该错误会影响同时包含附件和消息正文的邮件。在邮件中包含附件可能导致加载邮件模板失败，从而导致消息正文为空。如果您遇到此问题，需要将 Rails 升级到 1.0 之后的官方版本，或者使用 Edge Rails。
**另见** 奥斯汀·齐格勒（Austin Ziegler）的库 `MIME::Types` 极大地简化了根据给定文件名确定正确 MIME 类型的过程。可以通过 RubyGems 安装 `MIME::Types`：

```
chad> gem install mime-types
```

### 食谱编号 70. 处理退回给发件人的电子邮件

#### 问题

有时，您的 Web 应用程序（就像许多其他现代应用程序一样）会向其用户发送电子邮件。由于电子邮件发送是通过程序完成的，并且可能使用系统账户，因此要了解系统发送的邀请、提醒或其他类型的通知是否已送达目标收件人非常困难。错误的电子邮件地址或网络问题可能导致您的用户*认为*他们已经让系统发送了消息，而实际上该消息从未发送过。



虽然跟踪*成功*邮件投递的能力并不总是被呈现出来，但要说在投递过程中发生了失败，大多数情况下是成功的。当邮件服务器无法投递收到的消息时，它们会发送关于其退回的消息。

是否可以通过编程方式利用这些邮件退回的消息来通知系统和用户投递失败的情况？

#### 解决方案

不足为奇的是，互联网上早有权威人士考虑过开发这样的方案，并早在1996年就提出了互联网工程任务组的RFC文档，编号为1891和1892。请不要因此联想到填报收入申报表的要求而感到困扰。我们不会强迫你去阅读这些RFC。

简而言之，RFC 1892定义了一个名为`multipart/report`的MIME类型，用于发送与邮件系统相关的消息。如果你查看返回到收件箱的电子邮件源代码，就可以看到这一切是什么样子的。符合RFC 1892要求的消息语法，与更常见的、用于发送带附件电子邮件的`multipart/mixed`非常相似。

这意味着，一个`multipart/report`编码的消息是一个用于嵌套消息的*容器*，这些嵌套消息有其自己的MIME类型。这正是描述其投递状态的消息格式发挥作用的地方。例如，失败——这是一个投递状态，可以包含在按照RFC 1891要求编码的消息中发送。

让我们看一下发送到一个故意不存在的电子邮件地址的退回消息的源代码。当我收到退回通知时，我在我的邮件客户端上观察到了以下消息源代码。

它将分部分呈现，从标题开始：

HandlingBouncedMail/bounce_example.txt

```
Return-Path: <MAILER-DAEMON@ns1.chadfowler.com>
Received: from localhost (localhost)
    by ns1.chadfowler.com (8.12.10/8.12.10) id k25GHX28007404;
    Sun, 5 Mar 2006 11:17:33 -0500
Date: Sun, 5 Mar 2006 11:17:33 -0500
From: Mail Delivery Subsystem <MAILER-DAEMON@ns1.chadfowler.com>
Message-Id: <200603051617.k25GHX28007404@ns1.chadfowler.com>
To: <Chad@chadfowler.com>
MIME-Version: 1.0
Content-Type: multipart/report; report-type=delivery-status;
        boundary="k25GHX28007404.1141575453/ns1.chadfowler.com"
Subject: Returned mail: see transcript for details
Auto-Submitted: auto-generated (failure)
```

请注意设置内容类型（`Content-Type`）的那一行。如果你曾经处理过`multipart/mixed`类型的消息，那么这里使用的示例会很熟悉。它设置了`Content-Type`，定义了消息类型并声明了边界。这个边界将被电子邮件接收者用作分隔符，将消息分割成各个部分。

下一部分是一个完全可读的文本消息。这正是你通常在邮件客户端程序中看到的部分，当你收到退回的电子邮件消息时：

**HandlingBouncedMail/bounce_example.txt**
-k25GHX28007404.1141575453/ns1.chadfowler.com

```
The original message was received at Sun, 5 Mar 2006 11:17:22 -0500
from c-67-190-70-79.hsd1.co.comcast.net [67.190.70.79]
    -- The following addresses had permanent fatal errors --
<randomaddress@pragprog.com>
    (reason: 550 <randomaddress@pragprog.com>: Recipient address rejected:
      User unknown in local recipient table)
    -- Transcript of session follows --
... while talking to mail.pragprog.com.:
>>> DATA
<<< 550 <randomaddress@pragprog.com>: Recipient address rejected:
      User unknown in local recipient table
550 5.1.1 <randomaddress@pragprog.com>... User unknown
<<< 554 Error: no valid recipients
```

你已经见过它了，而且也不需要对它做任何处理。对我们来说更有趣的是下一部分：

**HandlingBouncedMail/bounce_example.txt**
-k25GHX28007404.1141575453/ns1.chadfowler.com
Content-Type: message/delivery-status

```
Reporting-MTA: dns; ns1.chadfowler.com
Received-From-MTA: DNS; c-67-190-70-79.hsd1.co.comcast.net
Arrival-Date: Sun, 5 Mar 2006 11:17:22 -0500
Final-Recipient: RFC822; randomaddress@pragprog.com
Action: failed
Status: 5.1.1
Remote-MTA: DNS; mail.pragprog.com
Diagnostic-Code: SMTP; 550 <randomaddress@pragprog.com>:
    Recipient address rejected: User unknown in local recipient table
Last-Attempt-Date: Sun, 5 Mar 2006 11:17:33 -0500
```

这部分是计算机可读的关于特定消息投递尝试状态的解释。所有现有的字段在某种程度上都可能有用，但现在对我们真正重要的是`Final-Recipient`和`Status`字段。在`Final-Recipient`字段中呈现的当然是消息需要投递到的最终地址，而在`Status`字段中呈现的是一个特殊代码（在RFC 1893文档中定义）¹，表示投递状态。

我们不会深入讨论这些代码的具体含义，但你最好知道代码中由点号分隔的第一部分指示了投递状态的类别。具体如下：

- `2.X.X` 表示消息已成功投递。
- `4.X.X` 表示消息投递出现临时故障。后续尝试可能会成功。这种情况可能在收件人的邮件服务器暂时不可用时发生。
- `5.X.X` 表示投递失败，并且不会再有尝试。在我们的示例中，尝试将消息发送到虚构的电子邮件地址时获得的就是这个代码。接收消息的服务器明确表示：“号码无效，挂断”。

最后，编码为`multipart/report`的消息包含原始消息，包括与其一起发送的标题。如果你在收到退回消息时记不起来具体发送了什么，它会很有用。在程序化处理退回消息时它也会派上用场，因为我们需要访问原始的邮件消息ID。退回的原始消息的重要性还在于，它将与我们尝试发送的消息进行比较。

```
HandlingBouncedMail/bounce_example.txt

    -k25GHX28007404.1141575453/ns1.chadfowler.com
    Content-Type: message/rfc822

    Return-Path: <Chad@chadfowler.com>
    Received: from [192.168.0.107] (xyz.comcast.net [67.190.70.79])
        by ns1.chadfowler.com (8.12.10/8.12.10) with ESMTP id
        k25GH628007376
        for <randomaddress@pragprog.com>; Sun, 5 Mar 2006 11:17:22 -0500
    Content-Transfer-Encoding: 7bit
    Message-Id: <6624C411-80B4-40AD-AF6D-DFA5878A1A3C@chadfowler.com>
    Content-Type: text/plain; charset=US-ASCII; format=flowed
    To: randomaddress@pragprog.com
    From: Chad Fowler <Chad@chadfowler.com>
    Subject: You will never get this...
    Date: Sun, 5 Mar 2006 09:16:52 -0700
    X-Mailer: Apple Mail (2.746.2)

...because you don't exist.

-k25GHX28007404.1141575453/ns1.chadfowler.com-
```

好了，现在我们知道关于消息投递失败的通知是如何进行的，以及这种通知格式是什么样子。我们准备好创建程序代码了，将从一个简单的邮件程序开始，该程序将发送虚构的会议提醒，并保存提醒已发送这一事实。邮件程序的代码如下所示：

```
HandlingBouncedMail/app/models/reminder.rb
class Reminder < ActionMailer::Base
    def reminder(recipient, text)
        @subject = 'Automated Reminder!'
        @body = {:text => text}
        @recipients = recipient
        @from = 'chad@chadfowler.com'
        @sent_on = Time.now
        @headers = {}
    end
end
```

其中没有什么特别之处。获取收件人的电子邮件地址、要发送的文本，并完成所有必要的操作。调用这个邮件程序是从下面这个最简单的控制器代码开始的：

```
HandlingBouncedMail/app/controllers/reminder_controller.rb
class ReminderController < ApplicationController
    def deliver
        mail = Reminder.deliver_reminder(params[:recipient],
    params[:text])
    Delivery.create(:message_id => mail.message_id,
                    :recipient => params[:recipient],
                    :content => params[:text], :status => 'Sent' )
        render :text => "Message id #{mail.message_id} sent."
    end
end
```

控制器接受与邮件程序相同的参数，并调用该程序本身。这里的关键是，然后它从投递的邮件对象中获取消息标识符（ID），并将其保存到我们本地数据库的`deliveries`表中。该表将用于跟踪所有已发送的提醒及其投递状态。该表的结构由以下迁移定义：



## 第6章 · 电子邮件相关技巧

### HandlingBouncedMail/db/migrate/001_add_deliveries_table.rb

```ruby
class AddDeliveriesTable < ActiveRecord::Migration
  def self.up
    create_table :deliveries do |t|
      t.column :message_id, :string
      t.column :recipient, :string
      t.column :content, :text
      t.column :status, :string
    end
  end

  def self.down
    drop_table :deliveries
  end
end
```

默认生成的 `Delivery` 模型从 Ruby 的角度满足了我们所有的需求。这样，我们现在就可以发送邮件（或者至少尝试发送），并保存足够的信息，以便在邮件被退回时，能够更新本地数据库中的投递状态，并向用户展示。让我们在实践中完成这一切。

首先，创建一个新的邮件程序，其唯一任务就是接收退回的邮件。我们称之为 `BounceReceiver`。`receive()` 方法看起来如下所示：

### HandlingBouncedMail/app/models/bounce_receiver.rb

```ruby
def receive(email)
  return unless email.content_type == "multipart/report"
  bounce = BouncedDelivery.from_email(email)
  msg = Delivery.find_by_message_id(bounce.original_message_id)
  msg.update_attribute(:status, bounce.status)
end
```

我们创建的接收器结构相当简单。如果邮件不是 `multipart/report` 类型，接收器会忽略它。否则，它会解析退回的通知（我们稍后将详细讨论这个主题），并更新投递记录，为其写入新的状态。接收器方法的简单性是因为我们将所有复杂的工作都封装到了 `BouncedDelivery` 类中。这个类与 `BounceReceiver` 类定义在同一个文件中。它的样子如下：

### HandlingBouncedMail/app/models/bounce_receiver.rb

```ruby
class BouncedDelivery
  attr_accessor :status_info, :original_message_id
  def self.from_email(email)
    returning(bounce = self.new) do
      status_part = email.parts.detect do |part|
        part.content_type == "message/delivery-status"
      end
      statuses = status_part.body.split(/\n/)
      bounce.status_info = statuses.inject({}) do |hash, line|
        key, value = line.split(/:/)
        hash[key] = value.strip rescue nil
        hash
      end
      original_message_part = email.parts.detect do |part|
        part.content_type == "message/rfc822"
      end
      parsed_msg = TMail::Mail.parse(original_message_part.body)
      bounce.original_message_id = parsed_msg.message_id
    end
  end

  def status
    case status_info['Status']
    when /^5/
      'Failure'
    when /^4/
      'Temporary Failure'
    when /^2/
      'Success'
    end
  end
end
```

`BouncedDelivery` 类的任务是将编码为 `multipart/report` 的邮件解析为相应的部分。考虑到 Rails（通过其相关的 TMail 库）已经为我们自动完成了所有主要的解析工作，这个任务大大减轻了。

让我们不要过于深入 `BouncedDelivery` 类的实现细节，而只考察对于理解其内部工作原理至关重要的要点。首先，在第5行，我们将从收到的电子邮件的多个部分中，识别出包含计算机可识别的投递状态信息的那一部分。然后，在第9行开始的块定义中，我们将这段文本信息转换成一个方便使用的哈希表。接着，我们将识别出包含原始邮件文本的部分，并在第17行使用 TMail 来解析它并放入一个对象中，这样我们就可以轻松地提取出原始的邮件ID。

最后，我们关注的这个类实现的最后一部分位于第21行，我们的 `status()` 方法返回一个可用的状态代码，我们将用它来更新 `deliveries` 表的 `status` 字段。
当这段代码被集成并配置为通过退回邮件的投递地址（即*发送原始邮件的地址*）接收传入邮件时¹，我们的接收器将更新 `deliveries` 表的数据，使用户能够轻松地看到哪些邮件的投递遇到了问题。
虽然无法准确确定哪些邮件是*已送达*的（除非你给所有预定收件人打电话询问他们是否收到了你的电子邮件），但至少我们朝着确保发送的邮件不是发往虚假电子邮件地址的目标迈进了一步。

> ¹ 关于如何配置你的系统以使用 Rails 处理邮件的更多详细信息，请参阅《Ruby on Rails：Web开发实战》一书的第19章[2]。

## 附录
资源

### 附录1. 参考书目

1.  亨特, 托马斯.《程序员修炼之道》. 圣彼得堡: 彼得出版社, 2007.
2.  托马斯, 汉森.《Ruby on Rails：Web开发实战》. 圣彼得堡: 彼得出版社, 2008.

### 附录2. 源代码

本书中提供的源代码可以从以下网站下载：http://pragmaticprogrammer.com/titles/fr_rr/code.html.

## 字母索引

-!:as, 参数, 94
-:builder, 参数, 47
-:class_name, 参数, 92
-:column, 参数, 30
-:complete, 参数, 25
-:conditions, 参数, 96, 103
-:content_type, 参数, 241
-:day, 参数, 128
-:force, 参数, 87
-:frequency, 参数, 25
-:group, 参数, 103
-:month, 参数, 128
-:polymorphic, 参数, 95
-:requirements, 参数, 128
-:rows, 参数, 17
-:scope, 参数, 30
-:source, 参数, 92
-:tag, 参数, 127
-:through, 参数, 92
-:update, 参数, 25, 33
-:url, 参数, 32
-:user, 参数, 127
-:year, 参数, 128

-ActiveRecord::SchemaDumper, 类, 85
-acts_as_list(), 方法, 29
-acts_as_taggable, 模块, 73
-acts_as_versioned, 模块, 79
-AdminController, 110
-alert(), 方法, 37
-Apache, 162
-API, 54, 57–58, 88, 183, 198
-ApplicationController, 129, 211
-Atom, 180
-auto_complete_for_recipe_name(), 方法, 28
-Autocompleter.Local, 类, 39

# A

-AccountsController, 211
-Action Controller, 110, 125, 131, 164, 203
-Action Mailer, 232, 239
-Action Pack, 21
-Action View, 32, 44
-Active Record, 24, 28, 59, 66, 89, 101, 195, 203, 218
-ActiveRecord::Base, 类, 89
-ActiveRecord::Calculations, 模块, 102

# B

-BankAccountController, 122
-be_friendly_to_friend(), 方法, 72
-Beautiful Gruff, 库, 50
-before_filter(), 方法, 104, 194, 211
-before_filter, 方法, 113
-belongs_to(), 方法, 93
-below_average(), 方法, 99
-Beta Rails, 180
-BlueCloth, 库, 207
-BookController, 38
-Builder-模板, 34

# C

-change(), 方法, 36
-Chapter.create_versioned_table(), 方法, 80
-Chapter.drop_versioned_table(), 方法, 80
-check_authentication(), 方法, 113
-check_authorization(), 方法, 119
-class_name(), 方法, 157
-cleanup(), 方法, 200
-CodeStatistics, 类, 52

-Comma-Separated Values, 124
-composed_of(), 方法, 105
-connect(), 方法, 125, 128
-connection(), 方法, 59
-Contact, 类, 13
-ContactsController, 类, 15
-continuous_builder, 模块, 160
-count(), 方法, 100
-country_options_for_select(), 方法, 22
-create(), 方法, 98
-createEditField(), 方法, 19
-createForm(), 方法, 19
-CSS, 16, 42, 50, 152
-CSV, 124
-current_account(), 方法, 104

# D

-Damage Control, 160
-data(), 方法, 53
-DDL, 61, 84
-define_method(), 方法, 133
-delay(), 方法, 37
-DiaryController, 24
-directory(), 方法, 159
-div, 标签, 40, 123, 217
-drop_table(), 方法, 87
-DRY, 68
-DSL, 147

# E

-Edge Rails, 178, 197, 241
-enterEditMode(), 方法, 19
-ERb, 100, 137, 183
-ERb-模板, 39
-error_messages_for(), 方法, 218
-error_messages_on(), 方法, 218
-establish_connection(), 方法, 60
-eval(), 方法, 35
-exception_notification, 模块, 164
-extend(), 方法, 189

# F

-file(), 方法, 158, 169
-file_name(), 方法, 158
-find(), 方法, 103 - 104, 134
-find(), 方法, 100

# G

-Globalize, 模块, 209
-GraphController, 51
-GraphicsMagick, 198
-group_by(), 方法, 201

# H

-has_and_belongs_to_many(), 方法, 62
-has_many(), 方法, 91
-has_many(), 方法, 29, 93, 98, 174
-head, 标签, 40
-hide(), 方法, 37

# I

-ImageMagick, 198
-ImageMagick, 库, 50
-in_groups_of(), 方法, 202
-in_place_editor_field(), 方法, 14, 18
-in_place_select_editor_field(), 方法, 21
-include(), 方法, 189
-Inflector, 工具, 44
-InPlaceEditor, 工具, 18
-InPlaceEditor, 工具, 12
-insert_html(), 方法, 36
-instance_variable_get(), 方法, 52
-irregular(), 方法, 45

# L

-link, 标签, 186
-link_to_remote(), 方法, 36
-Locale.set(), 方法, 211
-logged_in?, 方法, 129

# M

-manifest(), 方法, 157
-migration_template(), 方法, 160
-MIME::Types, 库, 241
-MySQL, 61, 100

# N

-new_session(), 方法, 149

# O

-Observed, 模块, 163
-OfficeHelper, 135

# P

-page, 标签, 186
-page_cache, 91
-page_cache_directory(), 方法, 181
-page_cache_expires_in(), 方法, 181
-page_cache_layout, 91
-page_cache_path, 91
-page_cache_purchase_url(), 方法, 181
-page_cache_routing_filter, 182
-page_cache_with_params, 91
-paginate(), 方法, 103
-Paginator, 类, 103
-parent(), 方法, 107
-partition(), 方法, 202
-passwd(), 方法, 59
-path, 参数, 180
-PDF, 224
-PNG, 198
-Polymorphic, 95
-post, 标签, 40
-POST, 117
-process(), 方法, 198
-process_action(), 方法, 125
-process_purchase(), 方法, 173
-processes, 模块, 189
-Purchase, 类, 170
-PurchaseController, 类, 170

# R

-Radiant, 180
-Rails, 20, 27, 54, 154, 178
-Random, 模块, 119
-record_not_found, 131
-redirect_to(), 方法, 130
-redirect_to_back_or_default(), 方法, 130
-redmine, 52
-regex, 33
-Regex, 类, 103
-regular(), 方法, 45
-render(), 方法, 100, 135
-render_component, 103
-render_error(), 方法, 129
-render_file(), 方法, 103, 125, 137
-render_nothing(), 方法, 135
-render_partial(), 方法, 103, 125, 150
-render_text(), 方法, 135
-require, 189
-resources, 14
-returning(), 方法, 19
-RJS, 36, 140
-RSS, 180
-RTF, 224
-Ruby, 20, 27, 34, 54
-ruby-prof, 53

# S

-safe_level, 113
-scaffold(), 方法, 13
-scoped(), 方法, 96
-scoped_by_user(), 方法, 103
-SCOPE, 103
-search(), 方法, 103
-secure(), 方法, 149
-SendSecure, 149
-send(), 方法, 189
-sending_email, 232
-serialize(), 方法, 105
-Session, 110, 149
-session, 113, 129
-session=(), 方法, 113
-set, 14
-set_session_to_nil(), 方法, 129
-settings, 模块, 189
-set_table_name(), 方法, 105
-shellescape(), 方法, 127
-show(), 方法, 36
-Simple, 157
-singular?, 方法, 100
-size(), 方法, 135
-sql, 127
-SQL, 61, 84, 127, 227
-sql_commands, 88
-sqlite, 84
-SQLite, 84
-Sqlite3Adapter, 类, 89
-src, 参数, 127
-ssl_required!, 方法, 149
-start(), 方法, 164
-start, 参数, 180
-Static, 157
-status, 19
-status_code(), 方法, 136
-stop(), 方法, 164
-strftime(), 方法, 128
-strip(), 方法, 100
-sub, 200
-sub!, 200
-subdomains, 184
-subclasses(), 方法, 189
-success(), 方法, 136
-SVG, 208
-SVG::Graph, 208
-symbolize_keys(), 方法, 127

# T

-table_exists?(), 方法, 87
-table_name, 参数, 105
-table_name_prefix, 105
-technoweenie, 174
-text_field_tag(), 方法, 46
-textilize(), 方法, 207
-time_zone, 128
-to_json(), 方法, 180
-to_param(), 方法, 128
-to_xml(), 方法, 180
-TMail, 241
-TMail::Mail, 类, 241
-TMail::Mail::UnstructuredField, 类, 241
-token(), 方法, 117
-to_s(), 方法, 14
-transition, 189
-truncate(), 方法, 127
-transaction, 137
-truncate(), 方法, 135
-TMail::HeaderField::DateField, 类, 241
-TMail::HeaderField::MailboxListField, 类, 241
-TMail::HeaderField::UnstructuredField, 类, 241

# U

-uncache_page(), 方法, 91
-unloadable(), 方法, 189
-untaint(), 方法, 113
-update, 方法, 117, 134
-update_all(), 方法, 134
-update_attribute(), 方法, 134
-update_attributes(), 方法, 134
-update_page_cache(), 方法, 91
-upload(), 方法, 158
-uploaded_data, 参数, 158
-url_for(), 方法, 110, 180
-user=(), 方法, 113

# V

-validate_attachment_size(), 方法, 158
-validate_attachment_content_type(), 方法, 158
-validate(), 方法, 131
-validate_on_create, 方法, 131
-validated?, 方法, 131
-validates_acceptance_of(), 方法, 131
-validates_associated(), 方法, 131
-validates_confirmation_of(), 方法, 131
-validates_each(), 方法, 131
-validates_exclusion_of(), 方法, 131
-validates_format_of(), 方法, 131
-validates_inclusion_of(), 方法, 131
-validates_length_of(), 方法, 131
-validates_numericality_of(), 方法, 131
-validates_presence_of(), 方法, 131
-validates_uniqueness_of(), 方法, 131
-validate_uniqueness_of(), 方法, 131
-validate_with(), 方法, 131
-validate_with_proc(), 方法, 131
-version, 110, 120
-versions, 174
-Video, 类, 15
-VideoController, 类, 15

# W

-web, 参数, 127
-when(), 方法, 125
-with_scope(), 方法, 103

# X

-XML, 36, 49, 180
-xml_builder, 180
-XmlSimple, 49
-xsl, 36

# Y

-YAML, 124

# Z

-zip(), 方法, 158
-zipfile, 158



## 字母索引

**O**
- `observe_field()`，方法，25
- `observe_form()`，方法，25
- `open_session()`，方法，148
- Oracle，64
- OrderedHash，103

**P**
- PhotosController，126
- PostController，155
- `prepare_test_database()`，方法，57
- `preview()`，方法，25
- Prototype，库，19, 24, 35

**R**
- Rails 0.13.1，71
- Rails 1.0，58, 85, 96, 125, 130, 164, 194, 214, 241
- Rails 1.1，34, 45-46, 73, 80, 89, 93, 102, 111, 117, 122, 130, 146, 164, 194, 201, 215-216, 222
- Rake，55, 85, 144, 161, 168, 195, 206
- Rake 0.7.0，57
- RDoc，197
- `readme()`，方法，159
- RecipesController，126
- `record()`，方法，157
- Remote JavaScript 模板，34
- `remove()`，方法，37
- `render()`，方法，36
- `replace_html()`，方法，36
- `require()`，方法，56, 208
- `rescue_action_in_public()`，方法，164
- `revert_to()`，方法，82
- RFC，242
- RJS 模板，35, 45, 122-123
- RMagick，50, 198
- RSS，180
- RSS 库，183
- RubyGems，160, 180, 197, 206, 241

**S**
- scaffold，13
- `scope()`，方法，134
- script，术语，39
- script.aculo.us，库，26
- script.aculo.us，库，12
- `search()`，方法，132, 189
- `search_action_for()`，方法，133
- SearchController，28
- select，术语，18
- `self.down()`，方法，87
- `send_data()`，方法，53
- `set_contact_name()`，方法，15
- `set_contact_postal_code()`，方法，16
- `set_table_name()`，方法，66
- `setup()`，方法，56, 153
- SHA2，库，112
- `show()`，方法，14, 18
- `sort()`，方法，32
- `sortable_element()`，方法，33
- SQL，84
- `start_form_tag()`，方法，47
- `stats()`，方法，51
- String，类，145
- style，术语，40
- `stylesheet_link_tag()`，方法，13
- Subversion，160, 178

**T**
- table，术语，48
- TabularFormBuilder，类，47
- `tag_with()`，方法，75
- `teardown()`，方法，56
- `template()`，方法，158
- `text_area()`，方法，48
- `text_field()`，方法，48
- `time_zone_select()`，方法，176
- `TimeZone.all()`，方法，176
- TMail，库，247
- `to_yaml()`，方法，145
- TZInfo，gem 包，177

**U**
- `uncountable()`，方法，45
- URI，78
- `url_for()`，方法，153
- UUIDTools，库，193

**V**
- `valid?()`，方法，218
- `versioned_class()`，方法，83

**W**
- `with_scope()`，方法，132
- `with_scope()`，方法，104
- Wordpress，65

**И**
- 用户身份验证，110
- 异常，45, 164
- 测试用例，137, 141

**X**
- XML Builder，库，184

**K**
- 类
    - ActiveRecord::Base，89
    - ActiveRecord::SchemaDumper，85
    - AutoCompleter.Local，39
    - CodeStatistics，52
    - Contact，13
    - ContactsController，15
    - String，145
    - TabularFormBuilder，47
- 合并键，68
- 控制器
    - AccountsController，211
    - AdminController，110
    - ApplicationController，129, 211
    - BankAccountController，122
    - BookController，38
    - DiaryController，24
    - GraphController，51
    - PhotosController，126
    - PostController，155
    - RecipesController，126
    - SearchController，28
- 简化，121

**Y**
- YAML，59, 68, 100, 137, 141

**А**
- 自动完成，26, 38
- 用户授权，116

**Б**
- 库
    - BlueCloth，207
- 数据库，54, 58, 65, 100, 102
- 库
    - Beautiful Gruff，50
    - ImageMagick，50
    - MIME::Types，241
    - Prototype，19, 24, 35
    - RSS，183
    - script.aculo.us，12, 26
    - SHA2，112
    - TMail，247
    - UUIDTools，193
    - XML Builder，184

**Л**
- 本地化，208

**В**
- Web 2.0，59, 125, 227
- 时间平台，13, 18, 112, 141-142, 203, 205, 212, 233

**М**
- 路由器，125
- 现场编辑，12
- 方法
    - `acts_as_list()`，29
    - `alert()`，37
    - `auto_complete_for_recipe_name()`，28
    - `be_friendly_to_friend()`，72
    - `before_filter()`，104, 113, 194, 211
    - `belongs_to()`，93
    - `below_average()`，99
    - `change()`，36
    - `Chapter.create_versioned_table()`，80
    - `Chapter.drop_versioned_table()`，80
    - `check_authentication()`，113
    - `check_authorization()`，119
    - `class_name()`，157
    - `cleanup()`，200
    - `composed_of()`，105
    - `connect()`，125, 128
    - `connection()`，59
    - `count()`，100
    - `country_options_for_select()`，22
    - `create()`，98
    - `createEditField()`，19
    - `createForm()`，19
    - `current_account()`，104
    - `data()`，53
    - `define_method()`，133
    - `delay()`，37
    - `directory()`，159
    - `drop_table()`，87
    - `enterEditMode()`，19
    - `error_messages_for()`，218
    - `error_messages_on()`，218
    - `establish_connection()`，60
    - `eval()`，35
    - `extend()`，189
    - `file()`，158, 169
    - `file_name()`，158
    - `find()`，100, 103, 104, 134
    - `form_for()`，46, 217
    - `form_remote_tag()`，77
    - `group_by()`，201
    - `has_and_belongs_to_many()`，62
    - `has_many()`，29, 91, 93, 98, 174
    - `hide()`，37
    - `in_groups_of()`，202
    - `in_place_editor_field()`，14, 18
    - `in_place_select_editor_field()`，21
    - `include()`，189
    - `insert_html()`，36
    - `instance_variable_get()`，52
    - `irregular()`，45
    - `link_to_remote()`，36
    - `Locale.set()`，211
    - `logged_in?()`，129
    - `manifest()`，157
    - `migration_template()`，160
    - `new_session()`，149
    - `observe_field()`，25
    - `observe_form()`，25
    - `open_session()`，148
    - `prepare_test_database()`，57
    - `preview()`，25
    - `readme()`，159
    - `record()`，157
    - `remove()`，37
    - `render()`，36
    - `replace_html()`，36
    - `require()`，56, 208
    - `rescue_action_in_public()`，164
    - `revert_to()`，82
    - `scope()`，134
    - `search()`，132, 189
    - `search_action_for()`，133
    - `self.down()`，87
    - `send_data()`，53
    - `set_contact_name()`，15
    - `set_contact_postal_code()`，16
    - `set_table_name()`，66
    - `setup()`，56, 153
    - `show()`，14, 18
    - `sort()`，32
    - `sortable_element()`，33
    - `start_form_tag()`，47
    - `stats()`，51
    - `stylesheet_link_tag()`，13
    - `tag_with()`，75
    - `teardown()`，56
    - `template()`，158
    - `text_area()`，48
    - `text_field()`，48
    - `TimeZone.all()`，176
    - `time_zone_select()`，176
    - `to_yaml()`，145
    - `uncountable()`，45
    - `url_for()`，153
    - `valid?()`，218
    - `versioned_class()`，83
    - `with_scope()`，104, 132
- Active Record 迁移，12, 26, 61, 70, 74, 83, 93, 97, 108, 110, 142, 216

**О**
- 元素更新，34
- 数据实时预览，23
- Ajax 调试，45
- 跟踪，202

**П**
- 参数
    - `:as`，94
    - `:builder`，47
    - `:class_name`，92
    - `:column`，30
    - `:complete`，25
    - `:conditions`，96, 103
    - `:content_type`，241
    - `:day`，128
    - `:force`，87
    - `:frequency`，25
    - `:group`，103
    - `:month`，128
    - `:polymorphic`，95
    - `:requirements`，128
    - `:rows`，17
    - `:scope`，30
    - `:source`，92
    - `:tag`，127
    - `:through`，92
    - `:update`，25, 33
    - `:url`，32
    - `:user`，127
    - `:year`，128
- 多态关联，93

**С**
- 中介模型，89
- 版本控制系统，160, 178
- Rails 测试系统，57
- 模型共享，195
- 创建外部模块，188
- 列表排序，28
- 工具
    - Inflector，44
    - InPlaceEditor，12, 18

**Т**
- 术语
    - div，40, 123, 217
    - head，40
    - link，186
    - script，39
    - select，18
    - style，40
    - table，48
- 标签，220
- 标签化，73
- 测试，146

**У**
- 遗留数据库，65
- 数据版本管理，79

**Ф**
- 复数形式，44

**Ч**
- 时区，173

## 查德·福勒

### Rails. 实战技巧与秘方

*Н. Вильчинский 英译俄*

| | |
|---|---|
| 责任编辑 | А. Санурыкин |
| 项目负责人 | П. Мамышев |
| 主要编辑 | О. Некруткина |
| 文学编辑 | О. Некруткина |
| 美术设计 | С. Маликова |
| 校对 | И. Тимофеева |
| 排版 | К. Быстров |

2007年10月26日付印。开本 70×100/16。印张 20.64。发行量 2500。订单号 0000。
OOO «Питер Пресс»，198206，圣彼得堡，彼得堡公路73号，А29号建筑。

税收优惠——俄罗斯产品分类代码 ОК 005-93，第2卷；95 3005——教材类。

由 ОАО «Печатный двор» им. А. М. Горького 按 CtP 技术印制。
197110，圣彼得堡，奇卡洛夫斯基大街15号。
