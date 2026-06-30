# Rails 实战（Pragmatic Programmers）







► **Dave Thomas**





# 章节

# 引言

## 1.1 一本好的食谱书应具备什么？

如果我要买一本*真正的*食谱书——你知道的，一本关于烹饪的书——我不会找一本告诉我如何切蔬菜或如何使用煎锅的书。这类信息在烹饪概论中就能找到。

食谱书是关于如何*制作*那些你可能无法轻易弄明白如何制作的东西。它关乎跳过反复试错，直接找到可行的解决方案。有时，它甚至是关于制作那些你从未想过自己*能够*制作的东西。

如果你想学习如何制作美味的印度菜，你会购买一本著名印度厨师的食谱书，并遵循他或她的指导。你购买的并非任意旧解决方案。你购买的是一个你能够*信任*其品质的解决方案。这就是为什么著名厨师能卖出大量的书。人们想制作美味的食物，而这些厨师知道如何制作（并教导*你*制作）美味的食物。

好的食谱书*确实*会教你技巧。有时它们甚至会教你新的工具。但它们是在*制作某物*的背景和最终目标下教授这些内容——而不仅仅是为了教授它们。

我对《Rails Recipes》的目标是教你如何使用 Rails 制作出色的东西，并且第一次尝试就能做对。这些食谱及其中的技巧，是从我自己的工作以及 Rails 的“名厨”中提炼出来的：Rails 核心开发团队、领先的培训师和作者，以及最早的早期采用者。

我还希望向你展示不仅*如何*做事情，还要解释它们*为什么*如此运作。在通读这些食谱后，你



## 1.2 适用人群

《Rails 食谱》面向那些已经理解 Rails，现在想看看经验丰富的 Rails 开发者如何攻克特定问题的人。就像一本真正的食谱书，你应该能翻阅目录，找到你需要*完成*的事情，并在几分钟内从头到尾完成它。

我假设你已经掌握了基础知识，或者你可以在教程或在线参考文档中找到它们。当你忙于*制作*某个东西时，你没有多余的时间去阅读入门材料。所以如果你还处于学习 Rails 的初级阶段，请务必准备好一本 [TH05] 并收藏 Rails API 文档<sup>1</sup>。

## 1.3 Rails 版本

本书中的示例，除非另有说明，都应该适用于 Rails 1.0 或更高版本。有几个食谱涵盖了随 Rails 1.1 发布的新功能。

## 1.4 资源

获取 Rails 信息的最佳地点是 Rails 网站：[http://www.rubyonrails.org](http://www.rubyonrails.org)。从那里，你可以找到邮件列表、IRC 频道和博客。

Pragmatic Programmers 还为 Rails Recipes 的读者建立了一个论坛，用于讨论食谱、互相帮助解决问题、扩展解决方案，甚至编写新的食谱。在 Rails Recipes 测试版期间，该论坛成为了极好的创意资源，有多位读者投稿的食谱被收录到了书中！你可以在以下地址找到该论坛：[http://forums.pragprog.com/rails-recipes](http://forums.pragprog.com/rails-recipes)。

你可以在以下地址找到本书的勘误表：[http://books.pragprog.com/titles/fr_rr/errata](http://books.pragprog.com/titles/fr_rr/errata)。
如果你提交发现的任何问题，我们会在那里列出它们。

<sup>1</sup>http://api.rubyonrails.org

你可以在 http://www.pragmaticprogrammer.com/titles/fr_rr/code.html 找到指向本书几乎所有示例源代码的链接。

如果你正在阅读本书的 PDF 版本，你可以通过点击页面底部的勘误链接来报告页面上的错误，并且可以通过点击出现在代码列表之前包含代码文件名的灰色菱形图案来获取示例的源代码。

## 1.5 致谢

无论喜欢与否，Dave Thomas 都是我们行业中不断壮大的一部分人——尤其是在 Ruby 领域——的导师和榜样。我无法想象为另一家出版商写书。其他任何选择无疑都将是一个巨大的倒退。如果这本书对你有帮助，这在很大程度上要归功于 Dave Thomas 和 Andy Hunt 对本书及其作者的影响。

David Heinemeier Hansson 创建了 Rails，这让我以及一大批 Ruby 爱好者全职从事我们热爱的事业。自从我们通过 Ruby 社区相识以来，David 一直是我朋友和支持者。他的想法和鼓励让 Rails Recipes 变得更好。

感谢 Shaun Fanning 和 Steve Smith 围绕一个伟大的产品建立了一家伟大的公司，并有勇气和远见从零开始使用 Rails。作为一名软件开发人员，Naviance 是我梦寐以求的工作环境，我们所做工作的深度和复杂性，总体上促进了我作为软件开发人员的成长，特别是在 Rails 开发方面。

Mike Clark 似乎总是在即时通讯软件上出现，带着鼓舞人心的评论或绝妙的食谱点子，就好像他能读懂我的心思，知道我最需要什么。

Sean Mountcastle、Frederik Ros、Bruce Williams、Tim Case、Marcel Molina, Jr.、Rick Olson、Jamis Buck、Luke Redpath、David Vincelli、Tim Lucas、Shaun Fanning、Tom Moertel、Jeremy Kemper、Scott Barron、David Alan Black、Dave Thomas 和 Mike Clark 都贡献了完整的食谱或代码与想法，使得食谱能够自己编写出来。这本书是社区共同努力的成果，我无法充分感谢各位贡献者。

Rails 核心团队成员在本书的开发过程中充当了宝贵的讨论对象。当我写这本书时，我花了几个小时与那些创造了我正在撰写的特性的人员讨论想法和解决问题。感谢 Scott Barron、Jamis Buck、Thomas Fuchs、David Heinemeier Hansson、Jeremy Kemper、Michael Koziarski、Tobias Lütke、Marcel Molina, Jr.、Rick Olson、Nicholas Seckar、Sam Stephenson 和 Florian Weber 允许我成为一个（相当大声的）旁听者，并见证这个伟大软件在实际发生过程中的演变。

Rails Recipes 在开发早期就作为测试版发布。我们 Ruby 作者有幸拥有行业中最具思想性和乐于助人的读者群体。Rails Recipes 因这些早期采用者而变得更好。感谢错误报告、建议，甚至完整的食谱。

最重要的是，感谢 Kelly 容忍了长时间的 Ruby 编程，接着是长时间的写作。没有你，我无法完成这一切。

Chad Fowler
2006年4月
chad@chadfowler.com

## 1.6 标签和索引标签

我尝试为每个食谱分配标签。例如，如果你想找到与*邮件*相关的食谱，请找到页面边缘的电子邮件标签。然后沿着书边看下去：你会发现每个合适的食谱都有一条与页面上标签对齐的索引标签。

- 数据库
- Ajax
- 自动化
- 搜索
- 邮件
- 插件
- Rails 内部原理
- 故障排除
- 测试
- 扩展 Rails
- 配置
- 集成
- HTML
- Rails 1.1+

# 第一部分

# 用户界面食谱

# 就地表单编辑

**问题**

你的应用程序有一块或多块数据经常被用户编辑——通常非常快速。你想为用户提供一种简便的方式，在*原地*编辑应用程序数据，而无需打开单独的编辑表单。

**解决方案**

Rails 通过 script.aculo.us 的 InPlaceEditor 控件和配套的辅助方法使就地编辑变得简单。让我们直接开始并尝试一下。
首先，我们将创建一个模型和控制器来演示。假设我们正在做一个简单的地址簿应用程序。以下是我们将用于定义架构的 ActiveRecord 迁移。

```ruby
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

我们将使用默认生成的 Contact 模型。为了快速启动并运行，我们可以只使用 Rails 的脚手架来生成模型、控制器和一些示例视图：

```
chad> ruby script/generate scaffold Contact
exists  app/controllers/
exists  app/helpers/
    create    app/views/contacts
    exists    test/functional/
dependency  model
    exists    app/models/
    exists    test/unit/
    exists    test/fixtures/
    create    app/models/contact.rb
    create    test/unit/contact_test.rb
    create    test/fixtures/contacts.yml
    create    app/views/contacts/_form.rhtml
    create    app/views/contacts/list.rhtml
    create    app/views/contacts/show.rhtml
    create    app/views/contacts/new.rhtml
    create    app/views/contacts/edit.rhtml
    create    app/controllers/contacts_controller.rb
    create    test/functional/contacts_controller_test.rb
    create    app/helpers/contacts_helper.rb
    create    app/views/layouts/contacts.rhtml
    create    public/stylesheets/scaffold.css
```

现在我们可以启动 `script/server`，导航到 [http://localhost:3000/contacts/](http://localhost:3000/contacts/)，并添加一两个联系人。

点击你刚添加的联系人之一的“显示”链接。你应该会看到一个纯白色的页面，上面没有任何装饰地显示了所选联系人的详细信息。这就是我们要添加就地编辑控件的页面。

任何 Ajax 功能启用的第一步是确保在视图中包含了必要的 JavaScript 文件。在 HTML 文档的 `<head>` 中的某个地方，你可以调用以下代码：

```erb
<%= javascript_include_tag :defaults %>
```

我通常将这个声明放在应用程序的默认布局中，这样我就不必担心在每个创建的视图中包含它（以及其他应用程序范围内的样式设置、标记等）。如果你只需要在应用程序的某些特定部分使用 Ajax 效果，你可能会选择局部包含这些 JavaScript 文件。在这种情况下，脚手架生成器已经在 `app/views/layouts/contacts.rhtml` 中为我们创建了一个布局。你可以在 `stylesheet_link_tag()` 调用下面包含 JavaScript。

在编辑器中打开 `app/views/contacts/show.rhtml`。默认情况下，它应该看起来像这样：

```erb
<%# InPlaceEditing/app/views/contacts/show.rhtml.default %>
<% for column in Contact.content_columns %>
<p>
```



## # raise() 是你的好帮手

如果我没有刚刚告诉你如何实现自己的自定义原地编辑操作，你怎么会知道该怎么做呢？

正如我们在示例中看到的，我们可以通过查看 Web 服务器日志来了解 Ajax 控件试图调用哪个操作。但由于它发出的是 POST 请求，我们无法在日志中看到参数。那么，在不阅读大量源代码的情况下，你如何知道自动生成的表单期望哪些参数呢？

我的做法是创建一个操作，其名称与我在日志中看到的、类似于以下内容的名称匹配：

```
def set_contact_name
  raise params.inspect
end
```

当我提交表单时，我看到了 Rails 的错误消息，其中列出了提交的参数。

## # 示例 2：创建你自己的 JavaScript 辅助方法

### ## 问题

我喜欢 Rails 的一个地方在于，虽然我乐于利用 JavaScript 提供的许多用户界面优势，但它让我免于编写我真正不喜欢写的 JavaScript 代码。Rails 充满了一行代码就能创建令人兴奋的用户界面效果的神奇方法——完全无需接触一行 JavaScript。

遗憾的是，Rails 并没有解决*所有*我可能遇到的用户界面问题。而且，尽管其 JavaScript 辅助库会不断增长（无论是通过核心分发还是用户贡献的插件），无论有多少免费可用的代码，如果你正在开发具有丰富用户界面的 Web 应用程序，你最终都会遇到一些特定于应用程序的问题，为此你必须编写自己的 JavaScript 代码。

但大多数时候，尽管这些小的 JavaScript 代码片段不能在你的项目或公司之外重用，但它们在你自己的上下文中是可以重用的。

你如何将这些丑陋的小的内联 JavaScript 代码片段变成你自己的神奇一行代码？

### ## 解决方案

这个示例需要一点 JavaScript 和一点 Ruby。我们将编写一个小型的 JavaScript 库，然后将其包装在一个 Ruby 辅助方法中，我们就可以在视图中调用它了。

如果你读过第 7 页的示例 1 *原地表单编辑*，你就知道内置的 `InPlaceEditor` 控件只提供了生成用于内容编辑的文本框的机制。为了演示如何创建 JavaScript 辅助方法，我们将扩展 `InPlaceEditor`，使其也能生成一个 HTML `<select>` 标签，这样点击一个元素进行编辑时，可以向用户展示一个有效选项列表，而不是仅仅一个可以输入任何内容的文本框。

---

默认的 show() 视图会遍历模型的列并动态显示每一列，包括标签和值，呈现如下内容：

**姓名：** Chad Fowler
**电子邮件：** chad@chadfowler.com
**电话：** 303-555-1212
**地址行 1：** 321 Main St.
**地址行 2：**
**城市：** Gotham
**州：** CA
**国家：** USA
**邮政编码：** 12345
[编辑 | 返回]

让我们从这个文件开始，为我们的字段添加原地编辑控件。首先，我们将移除“编辑”链接，因为我们不再需要它了。然后，我们将显示的值包装在对原地编辑器辅助方法的调用中。你的 show.rhtml 现在应该看起来像这样：

```
InPlaceEditing/app/views/contacts/show.rhtml
<% for column in Contact.content_columns %>
<p>
  <b><%= column.human_name %>:</b>
  <%= in_place_editor_field :contact, column.name %>
</p>
<% end %>

<%= link_to 'Back', :action => 'list' %>
```

我们告诉 in_place_editor_field() 辅助方法，我们希望它为名为 @contact 的实例变量创建一个编辑控件，该控件使用我们遍历模型列名时当前的属性。为了更具体一些，如果我们不在脚手架的动态世界中，我们将使用以下代码片段为 Contact 的 name 属性创建一个编辑控件：

```
<%= in_place_editor_field :contact, :name %>
```

请注意，`in_place_editor_field()` 方法期望的第一个参数是实例变量的 `name`——而不是实例本身（“@contact”）。

刷新 `show()` 页面，你应该能够点击联系人的某个值，使编辑控件在当前视图中自动打开。

![](img/dc545c5bfc29e948a366cb319937b748_16_0.png)

点击“确定”按钮现在应该会导致 JavaScript 警报框中出现一个又大又丑的错误。没关系。原地编辑器控件已经创建了一个用于编辑联系人数据的表单，但该表单没有对应的操作来提交。快速查阅应用程序的日志文件，我们看到以下行：

```
127.0.0.1 . . . "POST /contacts/set_contact_name/1 HTTP/1.1" 404 581
```

所以应用程序尝试 POST 到一个名为 `set_contact_name()` 的操作（注意命名约定），并收到了 404（未找到）响应代码。

现在我们可以进入我们的 `ContactsController` 并定义 `set_contact_name()`，但既然我们做的是如此*常规*的事情，我们可以依赖一个*约定*来为我们完成工作！打开你的 `app/controllers/contacts_controller.rb`，在类定义的开头（第 2 行是个好位置）添加以下行：

```
in_place_edit_for :contact, :name
```

现在，如果你回到浏览器，编辑联系人的姓名，然后再次点击“确定”，你会发现数据被更改、保存并重新显示了。对 `in_place_edit_for()` 的调用动态定义了一个名为 `set_contact_name()` 的操作，它将为我们更新联系人的姓名。页面上的其他属性仍然不起作用，因为我们还没有告诉控制器生成必要的操作。我们可以复制并粘贴刚刚添加的那行代码，并更改属性名称。但既然我们希望为 `Contact` 模型的所有属性都创建编辑控件，并且脚手架已经向我们展示了如何反射模型的列名，让我们保持 DRY 原则，将现有的 `in_place_edit_for()` 调用替换为以下内容：

```
Contact.content_columns.each do |column|
  in_place_edit_for :contact, column.name
end
```

现在所有属性都应该可以通过它们的原地编辑控件正常保存了。正如我们所看到的，`in_place_edit_for()` 只是生成适当命名的操作来处理数据更新，如果我们需要为给定的编辑实现特殊行为，我们可以定义自己的自定义操作来处理更新。例如，如果我们需要对邮政编码更新进行特殊处理，我们将定义一个名为 `set_contact_postal_code()` 的操作。原地编辑控件表单将传递两个值得注意的参数：联系人的 id（恰当地命名为 id）以及用于更新的新值，参数键为 value。

好的，这些编辑字段可以工作了。但它们有点丑。例如，你会如何使文本框更长？特别长的电子邮件地址或姓名可能无法放入默认的文本框大小中。许多 Rails 辅助方法接受额外的参数，这些参数将直接传递给它们渲染的 HTML 元素，让你可以轻松控制诸如 size 之类的内容。

`InPlaceEditor` 的工作方式有点不同（有些人可能会说更好）。它在生成的 HTML 表单上设置了一个默认的类名，你可以将该类名用作 CSS 选择器。因此，要自定义生成的文本框大小，你可以使用以下 CSS：

```
.inplaceeditor-form input[type="text"] {
  width: 260px;
}
```

当然，既然我们在这里使用 CSS，我们可以做任何 CSS 可能实现的事情。

### ## 讨论

你会注意到，我们这里的示例假设你想用文本框编辑所有数据。实际上，可以使用 `:rows` 选项将 `InPlaceEditor` 强制创建为文本字段或 `<textarea>` 字段。任何大于 1 的值都会告诉 `InPlaceEditor` 生成一个 `<textarea>`。

如果你想用除自由格式文本控件之外的东西进行编辑怎么办？`InPlaceEditor` 默认不提供任何此类功能。请参阅接下来的示例 **2** *创建你自己的 JavaScript 辅助方法*，了解如何自己实现。



## 创建自定义 JavaScript 辅助方法

我们将假设使用与 Recipe 1 *就地表单编辑*（第 7 页）中描述的相同联系人管理应用。如果您尚未设置，请先搭建应用环境、创建迁移文件并为 Contact 模型生成脚手架。同时，由于我们将使用 Ajax，请确保在 `app/views/layouts/contacts.rhtml` 布局文件中包含所需的 JavaScript 文件。我们将从为 `show()` 动作创建一个简化视图开始。您的 `app/views/contacts/show.rhtml` 文件应如下所示：

```ruby
# MakingYourOwnJavaScriptHelper/app/views/contacts/show.rhtml.first_version
<p>
  <b>Name:</b> <%= in_place_editor_field :contact, :name %> <br />
  <b>Country:</b> <%= in_place_editor_field :contact, :country %>
</p>
<br />

<%= link_to 'Back', :action => 'list' %>
```

此视图为我们提供了对数据库中任何 Contact 的 `name()` 和 `country()` 属性的就地编辑功能。点击国家名称将打开一个文本框，如下图所示：

![](img/dc545c5bfc29e948a366cb319937b748_20_0.png)

视图中对 `in_place_editor_field()` 的调用会生成以下 JavaScript（您可以通过在浏览器中查看页面的 HTML 源代码自行查看）：

```html
<b>Country:</b>
<span class="in_place_editor_field" id="contact_country_1_in_place_editor">
    United States of America
</span>
<script type="text/javascript">
    new Ajax.InPlaceEditor('contact_country_1_in_place_editor',
                           '/contacts/set_contact_country/1')
</script>
```

所有这些神奇的辅助方法实际上并没有那么神奇。它们所做的一切就是为我们生成 JavaScript 和 HTML 片段。这只是文本生成，只不过文本碰巧是 JavaScript。

正如您所记得的，我们的目标是创建自己的 InPlaceEditor 扩展，该扩展将渲染一个 `<select>` 标签而非文本框。因为，从我们刚刚查看的 HTML 源代码可以看出，InPlaceEditor 仅生成一个 JavaScript 调用，所以我们需要深入 InPlaceEditor 控件内部以实现此功能。

InPlaceEditor 定义在文件 `public/javascripts/controls.js` 中。浏览其源代码，我们可以看到其初始化器将点击事件绑定到函数 `enterEditMode()`。我们可以通过调用 `createForm()` 然后 `createEditField()` 来追踪此函数的定义。所以总结一下（并省略细节），点击就地编辑控件的文本会调用 JavaScript 函数 `createForm()`，该函数依赖 `createEditField()` 来设置实际的可编辑字段。`createEditField()` 函数创建一个类型为 "text" 的 `<input>` 字段或一个 `<textarea>`，并将其添加到表单中。

这是个好消息，因为 `createEditField()` 是一个简洁的入口点，可用于覆盖 InPlaceEditor 的字段创建行为。在 JavaScript 中有很多种方法可以实现这一点。我们不会详细介绍实现细节。我们将采用的方法是利用 Prototype JavaScript 库的继承机制来为 InPlaceEditor 创建子类。我们将创建一个名为 InPlaceSelectEditor 的自定义类，它将简单地覆盖 InPlaceEditor 的 `createEditField()` 方法。

让我们将新的 JavaScript 类放在一个单独的文件 `public/javascripts/in_place_select_editor.js` 中，以便在需要时包含。该文件应如下所示：

```javascript
# MakingYourOwnJavaScriptHelper/public/javascripts/in_place_select_editor.js
Ajax.InPlaceSelectEditor = Class.create();
Object.extend(Object.extend(Ajax.InPlaceSelectEditor.prototype,
                                Ajax.InPlaceEditor.prototype), {
    createEditField: function() {
        var text;
        if(this.options.loadTextURL) {
            text = this.options.loadingText;
        } else {
            text = this.getText();
        }
        this.options.textarea = false;
        var selectField = document.createElement("select");
        selectField.name = "value";
        selectField.innerHTML=this.options.selectOptionsHTML ||
                    "<option>" + text + "</option>";
        $A(selectField.options).each(function(opt, index){
            if(text == opt.value) {
                selectField.selectedIndex = index;
            }
        });
        selectField.style.backgroundColor = this.options.highlightcolor;
        this.editField = selectField;
    if(this.options.loadTextURL) {
        this.loadExternalText();
    }
    this.form.appendChild(this.editField);
}
});
```

在不过多讨论 InPlaceEditor 内部细节的情况下，让我们快速浏览一下这段 JavaScript 以理解关键点。我们首先创建新的 InPlaceSelectEditor 类，扩展 InPlaceEditor 然后覆盖 `createEditField()` 方法。从第 6 行开始的代码将 `text` 变量设置为字段的当前值。然后我们在第 12 行创建一个新的 `<select>` 元素，并在下一行将其 name 设置为 "value"。服务器生成的 InPlaceEditor 操作将期望接收参数名为 "value" 的数据。

在第 14 行，我们获取 `selectOptionsHTML` 参数的值，该参数可以通过构造函数的第三个参数（一个 JavaScript Hash 对象）传递给 InPlaceSelectEditor。我们将新生成的 `<select>` 标签的 `innerHTML` 设置为传入的选项块或包含字段当前值的单个选项。

最后，从第 16 行开始的循环遍历每个选项，直到找到字段的当前值并将该选项设置为选中状态。如果没有这段代码块，select 字段的初始值将与字段实际设置的值不同，这很不直观。

现在我们已经定义了 JavaScript，需要通过布局文件 `app/views/layouts/contact.rhtml` 将其包含在页面中。如下包含该文件：

```erb
<%= javascript_include_tag "in_place_select_editor" %>
```

现在让我们创建一个简单的演示视图，看看这个新的 JavaScript 类如何工作。在 `app/views/contacts/demo.rhtml` 中创建一个新视图，包含以下代码：

```html
<span id="an_element_we_want_to_edit">Some Value</span>
<script type="text/javascript">
    new Ajax.InPlaceSelectEditor(
        'an_element_we_want_to_edit',
        '/an/update/url',
        { selectOptionsHTML: '<option>Blah</option>' +
                             '<option>Some Value</option>' +
                             '<option>Some Other Value</option>'});
</script>
```

其参数与传递给原始 InPlaceEditor 的参数相同，不同之处在于第三个可选的 Hash 参数可以接受额外的 `selectOptionsHTML` 键。

现在 JavaScript 端已经可以工作了，我们如何完全消除对 JavaScript 编程的需求呢？是时候创建辅助方法了！

正如我们之前所见，Rails 的 JavaScript 辅助方法本质上只是生成碰巧是 JavaScript 的文本。对于*这个*辅助方法我们需要生成什么？基本上，我们只需要生成与我们在前面演示示例中手动编写的等效代码。

我们将稍微取巧，查看（并复制）ActionPack 中 `java_script_macros_helper.rb` 文件里 `in_place_editor_field()` 的定义。我们将按照 InPlaceEditor 实现的模式，将新的辅助方法实现为一对方法。为了让所有视图都能使用，我们将它们放在 `app/helpers/application_helper.rb` 中。我们将第一个方法命名为 `in_place_select_editor_field()`。因为我们希望能够传入一个对象和字段名，所以 `in_place_select_editor_field()` 的任务是根据提供的对象和字段名设置要传递给 InPlaceSelectEditor JavaScript 类的 id 和 url 参数。以下是实现：

```ruby
# MakingYourOwnJavaScriptHelper/app/helpers/application_helper.rb
def in_place_select_editor_field(object,
                                 method,
                                 tag_options = {},
                                 in_place_editor_options = {})
  tag = ::ActionView::Helpers::InstanceTag.new(object, method, self)
  tag_options = { :tag => "span",
                  :id => "#{object}_#{method}_#{tag.object.id}_in_place_editor",
                  :class => "in_place_editor_field"}.merge!(tag_options)
  in_place_editor_options[:url] =
    in_place_editor_options[:url] ||
    url_for({ :action => "set_#{object}_#{method}", :id => tag.object.id })
  tag.to_content_tag(tag_options.delete(:tag), tag_options) +
    in_place_select_editor(tag_options[:id], in_place_editor_options)
end
```

如您所见，此方法委托给 `in_place_select_editor()`，其任务是实际生成将要插入的 JavaScript 文本。

进入渲染后的视图。`in_place_select_editor()` 方法的效果应该如下所示：

```
def in_place_select_editor(field_id, options = {})
  function = "new Ajax.InPlaceSelectEditor("
  function << "'#{field_id}', "
  function << "'#{url_for(options[:url])}'"
  function << (', ' + options_for_javascript(
    {
      'selectOptionsHTML' =>
        %('#{escape_javascript(options[:select_options].gsub(/\n/, ""))}')
    }
  ) if options[:select_options]
  function << ')'
  javascript_tag(function)
end
```

`selectOptionsHTML` 参数的实现方式带来了一个幸运的副作用，即它很容易与 Rails 的表单选项辅助方法配合使用。

现在，将我们所有的成果整合起来，以下是修改后的 `app/views/contacts/show.rhtml` 文件，它使用了我们的新辅助方法。请注意，我们通过内置的 Rails `country_options_for_select()` 辅助方法来提供国家列表。

```
<p>
  <b>Name:</b>
      <%= in_place_editor_field :contact, :name %> <br />
  <b>Country:</b>
      <%= in_place_select_editor_field(
                  :contact,
                  :country,
                  {},
                  :select_options => country_options_for_select) %>
</p>
<br />

<%= link_to 'Back', :action => 'list' %>
```

点击国家名称后，表单现在看起来就像下一页图 1.1 所示的那样。

为了演示，我们实现的 `in_place_select_editor_field()` 和 `in_place_select_editor()` 方法包含了一段不太优雅的重复代码。`in_place_editor_field()` 和 `in_place_editor()` JavaScript 辅助方法并非为扩展而设计。将它们重构为更具可插拔性并非难事，这会使我们的自定义辅助方法更小、更简洁。那将是*正确*的做法，但作为一本书中的演示，它的效果就没那么好了。所以，这是你的课后作业：重构这些就地编辑辅助方法，使其可扩展，然后将这个辅助方法插入。请提交你的作业。

![](img/dc545c5bfc29e948a366cb319937b748_25_0.png)

图 1.1：我们的 JavaScript 辅助方法在运行

# 实时预览

### 致谢

本配方的技术提取自 Typo 网志引擎（[http://typosphere.org/](http://typosphere.org/)）。

### 问题

你希望赋予用户在*编辑数据时*就能实时预览其效果的能力。你不希望他们等到提交表单后才发现，比如一篇即将公开展示的日记条目，其格式被弄乱了。

### 解决方案

我们可以利用内置的 Rails JavaScript 辅助方法轻松实现实时预览效果。在本配方中，我们将为创建日记条目创建一个极其简单表单的实时预览。
创建任何基于 Ajax 的 Rails 效果的第一步，是确保你包含了正确的 JavaScript 库。对于实时预览效果，我们只需要包含 Prototype 库。我建议将其添加到你应用的主布局文件中（在我们的例子中是 `layouts/standard.rhtml`），如下所示：

```
<html>
  <head>
    <%= javascript_include_tag "prototype" %>
  </head>
  <body>
    ...
  </body>
</html>
```

现在我们已经加载了必要的 JavaScript 库，接下来将创建模型和控制器来支持我们的日记条目。我们将模型类命名为 `Entry`，并赋予它 `title` 和 `body` 属性。如果你想在不定义必要的 `ActiveRecord` 表的情况下继续学习，你的 `app/models/entry.rb` 文件应该如下所示：

```
class Entry
  attr_accessor :title, :body
end
```

控制器将命名为 DiaryController。我们将在 app/controllers/diary_controller.rb 文件中创建它。我们将创建新条目的动作命名为 new()。

```
def new
  @entry = Entry.new
end
```

现在是有趣的部分。这个动作的视图是魔法发生的地方。创建文件 app/views/diary/new.rhtml，并将其编辑成如下内容。

```
<%= start_form_tag({:action => "save"},
                     :id => "entry-form")
%>
<%= text_field :entry, :title %><br />
<%= text_area :entry, :body %><br />
<%= submit_tag "Save" %>
<%= end_form_tag %>
```

```
<%= observe_form "entry-form",
                 :frequency => 1,
                 :update => "live-preview",
                 :complete => "Element.show('live-preview')",
                 :url => { :action => "preview" } %>
```

```
<div id="live-preview" style="display: none; border: 1px solid"></div>
```

我们创建的是一个标准、普通的表单。我们给表单一个 id 为 entry-form，以便在代码中引用它。在表单定义下方，我们调用了 observe_form() 辅助方法。这个辅助方法生成必要的 JavaScript，用于轮询页面上表单的每个元素（通过 id 引用）以检测变化。它将按照 `:frequency` 参数指定的间隔（以秒为单位）进行轮询。当它检测到变化时，它会调用 `:url` 参数指定的 URL，并将表单的值作为参数传递。它的 `:update` 参数指定了要使用 URL 调用结果更新的 HTML 元素（同样是通过 id）。在这个例子中，`live-preview` <div> 的内容将被更新为 `preview()` 动作调用后渲染的任何内容。

我们使用了内联 CSS 来设置 `live-preview` 元素在页面初始加载时不可见。由于用户尚未输入任何数据，`live-preview` 将无内容可显示。`observe_form()` 的 `:complete` 参数表示在 `preview()` 动作调用完成后执行一段 JavaScript 代码，这将导致 `live-preview` 元素显示出来。

如果我们只想为一个字段元素显示实时预览，我们本可以使用 `observe_field` 辅助方法。

唯一还需要实现的是 `preview()` 动作。以下是控制器中的代码：

```
def preview
  render :layout => false
end
```

这个动作代码的唯一作用就是绕过应用程序通常的渲染流程。因为我们将使用 `preview()` 动作的完整结果来更新日记条目创建页面的 `live-preview` 元素，所以我们不希望它返回一个完整的 HTML 页面。我们只需要一段能在我们条目界面的大背景下合理显示的代码片段。

`preview()` 动作的视图位于 `app/views/diary/preview.rhtml`，应该如下所示：

```
<h2>Diary entry preview</h2>
<h3><%= params[:entry][:title] %></h3>
<%= textilize params[:entry][:body] %>
```

就是这样！这个视图将条目的标题打印为 HTML 标题，然后通过 `textilize()` 方法生成 HTML 输出。这个方法内部使用了 `RedCloth` 库，将非常简单的文本标记转换为 HTML。

现在你可以加载日记条目表单，并在点击“保存”按钮之前，就看着你的纯文本被转换成 HTML！

> 讨论

你可以将 `observe_field()` 和 `observe_form()` 方法的 `:frequency` 参数设置为零或更小的值，这将导致对字段进行实时监控。虽然这听起来是让界面响应更快的好方法，但它实际上会拖慢界面，更不用说给服务器增加了沉重的负担。如果你实时监控变化，*每一次*变化都会触发一个发往你服务器的请求，而你必须等待结果才能看到屏幕更新。变化会排队，最终你会看到实时预览更新速度落后于你的输入，等待它赶上。

# 实时搜索

## 配方 4

### 问题

你见过那些漂亮的“实时搜索”小部件。你知道的，就是你开始输入，应用程序在你完成输入之前就开始动态寻找匹配项的那种。这现在非常流行，任何达不到这种效果的东西都会让你显得非常老土（Oh So 1990’s）。

对于你的新应用，你自然希望以时尚的方式提供搜索功能。

### 解决方案

作为 Scriptaculous JavaScript 库的一部分，Rails 附带了一个使用起来极其简单的自动补全小部件。借助它，你可以在 10 行以内的代码中，拥有一个时髦现代的搜索框并开始运行。

假设你有一个食谱应用，并希望通过名称快速搜索一个食谱。我们假设已经创建了必要的数据库表和模型类，并且创建该表的 ActiveRecord 迁移如下所示。

```
3_add_recipes.rb
def self.up
  create_table "recipes" do |t|
    t.column "name", :string
    t.column "region", :string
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

为了简化，让我们为搜索代码创建一个新的控制器和视图。

```
app> script/generate controller Search
  exists  app/controllers/
  exists  app/helpers/
  create  app/views/search
  exists  test/functional/
```



创建 app/controllers/search_controller.rb
创建 test/functional/search_controller_test.rb
创建 app/helpers/search_helper.rb

在搜索控制器中，我们将创建一个新的视图——暂时称之为“search”——从中执行我们炫酷的实时搜索。如你所见，它没什么特别的。

live_search/search.rhtml

```
<html>
  <head>
    <%= javascript_include_tag :defaults %>
  </head>
  <<body>
    <%= text_field_with_auto_complete :recipe, :name %>
  </body>
</html>
```

你首先应该注意到的是靠近顶部的这行 `javascript_include_tag :defaults`。这行代码很容易忘记，而且一旦忘记，排查问题会更加困难。这行代码包含了使 Rails Ajax 魔法生效所需的 JavaScript 文件。如果没有这行代码，根据你的浏览器不同，你可能会看到各种晦涩的错误信息，或者一个死气沉沉的 HTML 表单，对其缺乏炫酷功能没有任何解释。事实上，它可能烦人到值得我再说一遍，而且要大声说。**不要忘记包含 JavaScript 文件！**

既然包含了这些魔法咒语，我们就可以调用它们，就像这样调用

```
<%= text_field_with_auto_complete :recipe, :name %>
```

这会让 Rails 为你创建一个文本框，并附加所有必需的 JavaScript。与大多数 Rails 辅助方法一样，`text_field_with_auto_complete()` 方法做的并不是你无法手动完成的事情。但是，如果你曾经需要将 JavaScript 事件附加到 HTML 元素，你就会知道这些辅助方法是多么大的福音。

我们已经用 JavaScript 将客户端设置好，可以观察文本框，并在用户在浏览器中输入时向服务器发出请求。最后一个关键部分是告诉服务器收到这些请求时该做什么。将这些客户端请求连接到你应用中的模型非常简单。只需在 SearchController 中添加一行即可。

live_search/search_controller.rb

```
class SearchController < ApplicationController
  auto_complete_for :recipe, :name
end
```

这告诉 Rails 动态生成一个名为 `auto_complete_for_recipe_name()` 的 action 方法，它将搜索与输入文本匹配的对象并呈现结果。这些结果将填充浏览器中自动补全的 DHTML `<div>` 元素的 `inner-HTML`，产生一个漂亮的弹出效果。

## 创建可拖拽排序的列表

**致谢**

感谢 Bruce Williams 提供了启发本食谱的代码。

**问题**

你的应用有一个包含列表的模型，该列表应该是可排序的。你想在数据库中管理列表的排序顺序，并想给用户提供一个炫酷的、现代化的拖放界面来维护排序顺序。

**解决方案**

假设我们正在创建一个管理购物清单的应用。考虑到如今美国超市“超级商店”的规模，在进入过道之前制定购物策略很重要。否则，你可能会浪费宝贵的几个小时按照未优化的购物路线行走。

我们购物优化应用的 ActiveRecord 迁移文件将如下所示。

```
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

如你所见，我们有表来支持人员、他们的购物清单以及每个清单上的物品（以及我们每个物品需要的数量）。这都是标准的 ActiveRecord `has_many()` 关系，除了 `food_items` 表中的 `position` 列。这个列很特别，我们稍后就会看到。

相关的模型文件同样简洁明了。

```
DragAndDropSortableList/app/models/person.rb
class Person < ActiveRecord::Base
  has_many :grocery_lists
end
```

Person 有许多 GroceryList 对象。

```
DragAndDropSortableList/app/models/grocery_list.rb
class GroceryList < ActiveRecord::Base
  has_many :food_items, :order => :position
  belongs_to :person
end
```

每个 GroceryList 都有一组 FoodItem 对象，它们将通过 `food_items` 表的 `position` 列进行检索。

```
DragAndDropSortableList/app/models/food_item.rb
class FoodItem < ActiveRecord::Base
  belongs_to :grocery_list
  acts_as_list :scope => :grocery_list
end
```

最后，我们来看点精髓。FoodItem 包含了 ActiveRecord 的 `acts_as_list()` 声明，它允许其包含对象 (GroceryList) 自动管理其排序顺序。`:scope` 参数告诉 `acts_as_list()` 排序顺序是在单个 `grocery_list_id` 的上下文中相关的。这样，一个购物清单的排序顺序不会影响任何其他清单的顺序。

列名 "position" 对 `acts_as_list()` 是特殊的。按照惯例，当一个模型声明了 `acts_as_list()` 时，Rails 会自动使用此列名来管理排序顺序。如果我们需要在此处使用非标准列名，我们可以传递 `:column` 参数，但 "position" 对于我们朴素的购物清单管理器来说很合理，所以我们就不画蛇添足了。

运行迁移并创建模型文件后，让我们启动 Rails 控制台并测试这个新结构。

```
chad> ruby script/console
>> kelly = Person.create(:name => "Kelly")
=> #<Person:0x26ec854 ...>
>> list = kelly.grocery_lists.create(:name => "Dinner for Tibetan New Year Party")
=> #<GroceryList:0x26b9788 ...>
>> list.food_items.create(:name => "Bag of flour", :quantity => 1)
=> #<FoodItem:0x26a8898 ...>
>> list.food_items.create(:name => "Pound of Ground Beef", :quantity => 2)
=> #<FoodItem:0x269b60c ...>
>> list.food_items.create(:name => "Clove of Garlic", :quantity => 5)
=> #<FoodItem:0x26937e0 ...>
```

所以现在我们数据库中有一个叫 Kelly 的人，她似乎正在为藏历新年庆祝活动策划一个派对。到目前为止，她的清单上有三个物品。显然，她还没完成清单——你不能只用这三种材料做馍馍！让我们看看当我们创建这些对象时，那个 position 列发生了什么。

```
>> list.food_items.find_by_name("Pound of Ground Beef").position
=> 2
>> list.food_items.find_by_name("Bag of Flour").position
=> 1
```

酷！ActiveRecord 已经为我们更新了 position 列！`acts_as_list()` 还设置了一堆方便的方法，用于执行诸如选择列表中下一个项目（按顺序）或将项目位置上移或下移等操作。不过，现在先别太沉迷于模型。我们已经实现了足够多，可以开始做一些有趣的事情了——拖放！

一如既往，如果你想做炫酷的 Ajax 功能，你需要确保在 HTML 中的某个地方包含了必要的 JavaScript 库。我通常创建一个标准布局，然后把 JavaScript 放进去。让我们在 `app/views/layouts/standard.rhtml` 中创建布局，然后填充如下内容。

```
<html>
  <head>
    <%= javascript_include_tag :defaults %>
  </head>
  <body>
    <%= yield %>
  </body>
</html>
```

接下来，假设我们已经有了某种界面来创建列表并将其与人员关联，让我们创建控制器和 action 来重新排序我们的列表。我们将在 `app/controllers/grocery_list_controller.rb` 中创建一个控制器，包含一个名为 `show()` 的 action。控制器的开头应该如下所示。

```
class GroceryListController < ApplicationController
  layout 'standard'

  def show
    @grocery_list = GroceryList.find(params[:id])
  end
end
```

注意，我们包含了 standard.html 布局，并定义了一个基本的 action，它将根据提供的参数查找购物清单。

![image](img/dc545c5bfc29e948a366cb319937b748_35_0.png)

接下来我们在 `app/views/grocery_list/show.rhtml` 中创建关联的视图。

```
<h2><%= @grocery_list.person.name %>'s Grocery List</h2>
<h3><%= @grocery_list.name %></h3>
<ul id="grocery-list">
  <% @grocery_list.food_items.each do |food_item| %>
  <li id="item_<%= food_item.id %>">
          <%= food_item.quantity %> units of <%= food_item.name %>
  </li>
  <% end %>
</ul>
```



再次强调，这没什么花哨的。这是标准的ActionView只读材料。我们可以通过启动开发服务器并在浏览器中访问（假设使用默认端口）http://localhost:3000/grocery_list/show/listid 来查看此页面的外观，其中listid应是我们在控制台中创建的GroceryList模型对象的id。

现在让列表变得可排序。在我们的show.rhtml末尾，我们将添加以下内容。

```
DragAndDropSortableList/app/views/grocery_list/show.rhtml
<%= sortable_element 'grocery-list',
    :url => { :action => "sort", :id => @grocery_list },
    :complete => visual_effect(:highlight, 'grocery-list')
%>
```

此辅助方法生成必要的JavaScript，将我们的无序列表转换为动态的、可拖拽排序的表单。第一个参数 `grocery-list` 指的是当前HTML页面中应转换为可排序列表的元素的ID。`:url` 选项指定了在排序更改时将调用的URL的组成部分，例如action和controller。我们指定了当前控制器的 `sort()` action，并附加了当前grocery_list的ID。最后，`:complete` 选项设置了当 `sort()` action完成时要执行的视觉效果。

让我们实现那个 `sort()` action，这样我们就能看到实际效果了！在 `grocery_list_controller.rb` 中，我们将添加一个如下所示的 `sort()` action：

```
DragAndDropSortableList/app/controllers/grocery_list_controller.rb
def sort
    @grocery_list = GroceryList.find(params[:id])
    @grocery_list.food_items.each do |food_item|
        food_item.position = params['grocery-list'].index(food_item.id.to_s) + 1
        food_item.save
    end
    render :nothing => true
end
```

首先我们通过提供的ID选择grocery列表。然后我们遍历列表中的项目，并将每个项目的位置更改为与其在 `grocery-list` 参数中的索引匹配。`grocery-list` 参数是由 `sortable_element()` 辅助方法自动生成的，它创建一个包含列表项ID的有序数组。由于我们的 `position` 列从1开始，而数组的索引从0开始，我们在保存位置之前将索引值加1。

最后，我们明确告诉Rails此操作不应渲染任何内容。由于排序列表的可视输出就是列表本身（我们已经在显示它了），我们让该操作默默地完成其工作。如果我们希望用操作结果更新HTML页面，我们可以在 `sortable_element()` 调用中添加 `:update` 选项，将其传递给HTML元素的ID，以填充操作结果。

如果我们刷新带有 `sortable_element()` 添加的grocery列表 `show()` 页面，我们现在就可以在列表中上下拖动项目，以在页面和数据库中更改它们的顺序。

另请参阅

-  *Agile Web Development with Rails* [TH05] 的第15章包含了对 `acts_as_list()` 的更详细介绍。

配方6

## 使用一个Ajax请求更新多个页面元素

### 问题

你已经看到Ajax表单辅助方法如何允许你用远程操作的结果更新你正在工作的页面部分。对于大多数Ajax操作，你可以使用 `:update` 参数指定一个HTML元素ID，该元素应使用远程操作的响应进行更新。这非常易于使用，并且在大多数情况下已足够。如果你想向列表添加一项，你只需使用从服务器重新渲染的版本更新列表的HTML。如果你想就地编辑表单，也是同样的道理。

如果你需要用*一次*点击或操作的结果更新同一页面上几个可能不相连的元素，这种模型就开始失效了。例如，下一页图1.2中的模型图展示了一个虚构的购物车应用程序。页面顶部显示用户购物车中的商品数量，每件商品都可以在不刷新页面的情况下被添加到购物车或从购物车中移除。

使用 `:update` 解决此问题的潜在方案既混乱又有问题。

### 条件

- Rails 1.1 或更高版本。

### 解决方案

Rails 1.1 引入了一种称为“远程JavaScript”（Remote JavaScript）或“RJS”的新型模板。正如Builder模板及其 "rxml" 扩展名一样，文件名扩展名为 "rjs" 的模板会被自动作为RJS模板处理。


你的购物车：（12件商品）

![](img/dc545c5bfc29e948a366cb319937b748_39_0.png)

添加到购物车

![](img/dc545c5bfc29e948a366cb319937b748_39_1.png)

此商品已在您的购物车中。

从购物车中移除

![](img/dc545c5bfc29e948a366cb319937b748_39_2.png)

添加到购物车

图1.2：购物车模型图

RJS提供了简单、简洁的Ruby方法，为你生成冗长的JavaScript代码。你调用诸如 `page.hide 'element-id'` 的方法，RJS会生成将指定元素的显示设置为 `none` 的JavaScript，然后将该JavaScript流式传输回浏览器。内容以 `Content-type` 为 `text/javascript` 的形式返回给浏览器。Rails附带的Prototype JavaScript库识别此 `Content-type` 并使用返回的内容调用JavaScript的 `eval()` 函数。

让我们快速制作一个例子来看看实际效果。假设我们已经生成了一个应用程序，我们将生成一个新的控制器来玩耍：

```
chad> ruby script/generate controller AjaxFun
  exists  app/controllers/
  exists  app/helpers/
  create  app/views/ajax_fun
  exists  test/functional/
  create  app/controllers/ajax_fun_controller.rb
  create  test/functional/ajax_fun_controller_test.rb
  create  app/helpers/ajax_fun_helper.rb
```

接下来，我们将为这个控制器制作一个简单的 `index.rhtml` 视图，它将作为我们的Ajax演练场。`index.rhtml` 应该如下所示，注意HTML元素ID名称很重要。

```
UpdateMultiplePageElementsWithAjax/app/views/ajax_fun/index.rhtml
<html>
  <head>
    <%= javascript_include_tag :defaults %>
  </head>
  <body>
    <h2 id="header">Ajax Fun</h2>
    <div>
      This page was initially loaded at <%= Time.now %>
    </div>
    <div>
      This page was updated at <span id="time_updated"><%= Time.now %></span>
    </div>
    <ul id="the_list">
      <li>Initially, the first item</li>
      <li>Another item</li>
      <li id="item_to_remove">This one will be removed.</li>
    </ul>
    <div id="initially_hidden" style="display: none;">
      This text starts out hidden.
    </div>
    <%= link_to_remote "Ajax Magic", :url => {:action => "change"} %><br/>
  </body>
</html>
```

我们已花时间用HTML ID属性标记了我们要动态更新的元素。页面底部的远程链接将向控制器的 `change()` 方法触发一个XMLHttpRequest。这就是我们将要施展魔法的地方。注意没有给 `link_to_remote()` 提供 `:update` 参数。让我们先看看控制器：

```
UpdateMultiplePageElementsWithAjax/app/controllers/ajax_fun_controller.rb
class AjaxFunController < ApplicationController
  def change
    @rails_version = Rails::VERSION::STRING
  end
end
```

我们只是设置了一个名为 `@rails_version` 的实例变量，我们将在视图中使用它。真正的工作发生在该操作的视图中，即 `change.rjs`：

```
UpdateMultiplePageElementsWithAjax/app/views/ajax_fun/change.rjs
Line 1    page['time_updated'].replace_html Time.now
          #page[:time_updated].visual_effect :shake
          
          page.insert_html :top, 'the-list', '<li>King of the Hill</li>'
5         page.visual_effect :highlight, 'the-list'
          
          page.show 'initially-hidden'
          
          page.delay(3) do
10           page.alert @rails_version
          end
          
          page.remove 'item-to-remove'
```

你会立刻注意到RJS隐式地提供了一个名为 `page` 的对象，该对象提供了所有JavaScript生成方法。第1行将 `time_updated` span标签的HTML替换为当前时间。下一行通过一个并非那么微妙的抖动来提醒用户，表明时间已更新。

第4行向页面的无序列表元素中插入一个新的列表项，随后是37Signals公司创造的“黄色淡出技术”的一个实例。注意 `insert_html()` 和 `replace_html()` 都可以接受像我们这里提供的字符串，或者与 `render()` 接受的相同参数。因此，例如，你可以将渲染部分视图模板的结果插入到页面中。

在第7行，我们使页面上隐藏的元素显示出来。与之相反的方法是 `hide()`，不要与 `remove()` 混淆，后者

在第13行实际使用，用于从HTML页面中*删除*一个元素。

最后，在第9行，我们使用了相当不寻常的`delay()`方法，使JavaScript警告框在页面加载三秒后弹出。`delay()`方法生成一个JavaScript超时函数，该函数将执行其提供的代码块中生成的任何JavaScript代码。

请注意，`alert()`方法使用了我们在控制器中设置的实例变量`@rails_version`。实例变量和辅助方法在RJS模板中同样可用，就像在任何其他视图中一样。

正如我们之前所说，RJS模板生成JavaScript代码并将其传递回浏览器进行执行。对于这个特定的RJS模板，生成的JavaScript代码可能如下所示：

```
Element.update("time-updated", "Sat Jan 28 15:40:45 MST 2006");
new Effect.Shake('time-updated',{});
new Insertion.Top("the-list", "<li>King of the Hill</li>");
new Effect.Highlight('the-list',{});
Element.show("initially-hidden");
setTimeout(function() {
;
alert("0.14.3");
}, 3000);
["item-to-remove"].each(Element.remove);
```

就是这样。小菜一碟。有了RJS，Ajax不再是令人头疼的事。

RJS模板的*内容类型*必须设置为`text/javascript`。RJS处理器会为你做这件事，但如果你的应用程序中有任何代码显式设置了内容类型，你可能会发现你的RJS模板*没有*做*任何事*。如果你的RJS模板似乎完全没有做任何事，请确保你的应用程序没有设置内容类型的后过滤器。

处理RJS模板时，你需要注意的另一个问题是，由于RJS模板生成供浏览器执行的JavaScript代码，错误可能更难检测。例如，如果你在控制器或视图中创建语法错误，Rails会返回其常规的HTML格式堆栈跟踪。问题在于它是在后台触发的，并且由于没有JavaScript需要执行，浏览器上最终将*什么也*不会发生。所以，如果你发现自己盯着浏览器一动不动的界面，无限期地等待一个由RJS驱动的Ajax操作完成，你可能需要检查日志，看看请求是否因错误而结束。

## 闪电般快速的JavaScript自动补全

**技巧7**

### 问题

当你的用户需要反复执行某个功能时，你会希望它尽可能快。谷歌在设计Gmail的电子邮件地址自动补全功能时就理解了这一点。你开始输入，几乎没有延迟。地址弹出的速度几乎和你输入的一样快。

他们是如何做到如此之快的？他们是如何在不压垮服务器的情况下做到这一点的？他们预先获取地址，并从浏览器缓存中进行自动补全。

这里有一种使用Rails实现的方法。

### 解决方案

首先，我们需要提供一些东西，让浏览器可以*下载一次*，并且自动补全器可以访问。一个JavaScript `Array`怎么样？我们通常在HTML文件顶部包含的JavaScript源文件，如`prototype.js`、`controls.js`和`effects.js`，是静态文本文件，直接提供给浏览器。但没有理由我们不能提供一个*动态*生成的JavaScript文件。

假设我们试图为所有为某家出版社撰稿的作者实现一个自动补全搜索字段。我们可能会有一个`BookController`，包含以下操作：

```
LightningFastJavaScriptAutoCompletes/app/controllers/book_controller.rb

def authors_for_lookup
    @authors = Author.find(:all)
    @headers['content-type'] = 'text/javascript'
end
```

我们选择了所有的作者，然后最重要的是，将内容类型设置为`text/javascript`。有些浏览器不在乎，但有些会在乎。还是正确设置为好。另外请注意，如果你使用布局，你需要在操作结束时调用以下命令，以确保JavaScript不会与应用程序的HTML布局混合：

```
render :layout => false
```

现在让我们看看对应的视图：

```
LightningFastJavaScriptAutoCompletes/app/views/book/authors_for_lookup.rhtml
var authors = new Array(<%= @authors.size %>);

<% @authors.each_with_index do |author, index| %>
    authors[<%= index %>] = "<%= author.name %>";
<% end %>
```

你看，尽管我们倾向于在ERb模板中放置HTML，但ERb实际上并不在乎我们动态生成的是*什么*，只要它是文本并且不包含语法错误的ERb代码。所以在这个模板中，我们生成了一个小的JavaScript代码片段，它将我们的Ruby `Array`转换为JavaScript数组的源代码。

既然我们能够提供它，我们就可以像包含任何其他JavaScript文件一样，在模板中包含它。下面是一个模板的开头，我们将使用这个文件。注意，我们也包含了默认的Rails JavaScript文件，因为我们将需要它们来实现动态自动补全。

```
LightningFastJavaScriptAutoCompletes/app/views/book/search_page.rhtml
<head>
    <%= javascript_include_tag :defaults %>
    <script src="/book/authors_for_lookup" type="text/javascript"></script>
```

我们只需要插入一个`<script>`标签，并放入我们JavaScript操作的相对路径。小菜一碟。现在我们可以从我们动态生成的脚本中访问`authors`变量。我们可以在这个页面上执行任意数量的Ajax请求，而无需再次重新加载这个`Array`。浏览器已经拥有了它。

既然`authors`变量对我们的浏览器可访问，我们就可以利用它。Rails自带了一个易于使用的自动补全库，包含Ruby辅助方法和一个丰富的JavaScript库作为支持。Ruby辅助方法假设我们想要根据对服务器的远程请求结果执行自动补全。但是，支持此功能的JavaScript库也有一个"本地"模式。

我们需要使用的JavaScript类叫做`Autocompleter.Local`。它的构造函数接受三个强制参数：要附加到的文本元素的id，用于更新自动补全结果的`<div>`元素的id，以及一个用作控件数据源的字符串JavaScript `Array`（这就是我们的`authors`变量）。

本地自动补全器的调用示例如下：

```
<%= javascript_tag("new Autocompleter.Local('author_lookup', 'author_lookup_auto_complete', authors);") %>
```

Autocompleter.Local构造函数的前两个参数意味着存在两个我们尚未创建的HTML元素。第一个是用户将输入搜索内容的文本字段。第二个是（初始为空的）`<div>`，用于填充自动补全结果。我们可以这样定义它们：

```
<input type="text" id="author_lookup" name="author_lookup" />
<div class="auto_complete" id="author_lookup_auto_complete"></div>
```

请注意我们应用于空`<div>`的class属性。为了给我们的自动补全结果一个用户熟悉的外观，我们需要自己设置`<div>`的样式。Rails自动补全辅助方法默认提供了必要的样式，但由于我们创建的是自己的JavaScript自动补全器，我们不能使用这些辅助方法。

不想重新发明轮子（这是我"CSS很烂"的委婉说法），我暂时将内置的自动补全辅助方法添加到我的模板中，在浏览器中查看它，并抓取生成的`<style>`标签添加到这里的模板中。所以你不必自己做这件事，它是这样的：

```
LightningFastJavaScriptAutoCompletes/app/views/book/search_page.rhtml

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
  }
</style>
```



padding: 0;
}
```

</style>
```

只需将其添加到页面的 `<head>` 标签中的任意位置，你的自动补全器就会如预期般工作。

综合来看，以下是包含表单、JavaScript 和必要 CSS 的完整页面。

LightningFastJavaScriptAutoCompletes/app/views/book/search_page.rhtml

```html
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
<label for="author_lookup">作者搜索</label>
<input type="text" id="author_lookup" name="author_lookup" />
<div class="auto_complete" id="author_lookup_auto_complete"></div>
<%= javascript_tag("new Autocompleter.Local('author_lookup',
                            'author_lookup_auto_complete',
                            authors,
                            {fullSearch: true,
                            frequency: 0,
                            minChars: 1
                            });") %>
</body>
</html>
```

我想要让自动补全器响应非常迅速，因此我在 Autocompleter.Local 初始化器中添加了第四个参数。第四个参数是一个选项哈希表，与许多 Rails 辅助方法遵循的约定非常相似。我希望能够匹配名字或姓氏，因此我将 `fullSearch` 设置为 `true`。为了最小化结果出现的延迟，我将轮询频率设置为 `0`（这使其基于事件而非基于时间），并将 `minChars` 设置为 `1`。这意味着用户一开始输入，他们就会开始看到匹配结果。非常敏捷！

对照 Pragmatic Bookshelf 作者列表查看此操作，我们得到了一个非常快速且响应灵敏的自动补全器，效果如下：

![](img/dc545c5bfc29e948a366cb319937b748_48_0.png)

### 提示与技巧

### 技巧 8

# 廉价且简便的主题支持

感谢 David Alan Black 提供了这个技巧的思路。

为应用程序添加主题支持可能需要花费大量时间。如果应用程序需要为不同主题使用不同布局，那么这种程度的努力可能是值得的。

不过，通常情况下，你可以采用一种轻量级的、完全由 CSS 驱动的主题方法来应付。

只需在你的应用程序的 User（或等效）模型中添加一个名为 `style` 的 String 字段，你就可以通过以下应用程序布局在几分钟内实现主题支持：

```html
CheapAndEasyThemeSupport/app/views/layouts/application.rhtml
<html>
  <head>
    <%= stylesheet_link_tag(session[:user].style || "default") %>
  </head>
  <body>
    <div id='main'>
      <div id='header'>
        <h1>Welcome, <%= session[:user].name %>!</h1>
      </div>
      <div id='content'>
        <%= yield %>
      </div>
    </div>
  </body>
</html>
```

任何没有配置 `style` 属性的用户都会获得默认的 CSS 样式表（字面上名为 default.css）。要改变用户的视觉体验，只需执行以下操作：

```
chad> ruby script/console
>> User.find_by_name("Chad").update_attribute(:style, "hideous")
=> true
```

下次可怜的 Chad 重新加载页面时，他将会看到使用 public/stylesheets/hideous.css 样式的普通页面。

### 提示与技巧

### 技巧 9

# 使用 Ajax 精简静态页面

由于 Ajax 被大力用于构建超动态 Web *应用*，你可能忽略了它一个更简单的优点。如果你有一个页面包含一组项目的摘要和详细信息（例如，产品目录），你可能希望允许用户在列表中查看每个项目的概览，然后点击查看详情，而无需刷新页面。例如，你可以为每个产品分配一个空的 `<div>` 来存储其详细信息，当用户点击“详情”链接时显示该 `<div>`。

你可以将所有这些详情直接嵌入到每个列表项中，但生成的 HTML 页面可能会变得非常大，并导致下载时间长和浏览器不稳定。因此，从远程位置获取详细信息是有意义的。

远程链接甚至可以链接到静态 HTML 页面。以下视图片段为例：

```html
StaticAjax/app/views/products/index.rhtml
<ul>
  <li>
    <div id="product-1" class="product-overview">
      <span class="title">Learn to Program (Chris Pine)
        <%= link_to_remote "detail",
               :update => 'product-1-detail',
               :method => 'get',
               :url => '/catalog/details/1.html'  %>
      </span>
    </div>
    <div id='product-1-detail'></div>
  </li>
</ul>
```

当用户点击“详情”链接时，会发出一个 Ajax 请求，该请求将从 Web 服务器检索文件 1.html，并用其内容替换 product-1-detail HTML `<div>`。

请注意，我们已指示 Rails 向服务器发出 HTTP GET 请求。对于远程链接，它默认为 POST，这对于获取静态文件是不合适的。

### 提示与技巧

### 技巧 10

# 智能复数化

我们在应用开发中有时不得不处理的一个烦人小问题是，当需要根据从数据库返回的项目数量，有条件地使用单词的复数或单数形式时。用户收件箱中有多少条消息？财务运营团队需要解决多少笔失败的交易？

Rails 附带了一个名为 Inflector 的强大工具，它可以（在其他任务中）根据关联模型的名称来确定表名应该是什么。这个逻辑涉及大量智能，并且庆幸的是，它已被公开供在 Rails 应用程序中的任何地方使用。事实上，ActionView 中有一个方便的包装器方法，专门用于处理上述最常见的复数化需求。以下是使用方法：

```erb
SmartPluralizationOfWords/app/views/recipes/index.rhtml

Hi <%= @user.name %>.
You have <%= pluralize @recipes.size, "unread recipe" %> in your inbox.
```

如果你的应用程序不是英文的，或者你想支持（糟糕的）极客文化倾向——将服务器称为“boxen”，该怎么办呢？抛开品味不谈，你可以通过自定义 Inflector 的复数化规则来实现。只需在你的 config/environment.rb 中添加类似以下的内容：

```ruby
SmartPluralizationOfWords/config/environment.rb

Inflector.inflections do |inflect|
  inflect.plural /(ox)$/i, '\1en'
  inflect.singular /(ox)en/i, '\1'
end
```

现在，“box”的复数形式是“boxen”，反之亦然。

你还可以使用 Inflector 的 `uncountable()` 方法来表示没有复数形式的单词，以及 `irregular()` 来配置复数化规则不遵循模式的单词。

```ruby
inflect.uncountable "fish", "information", "money"
inflect.irregular "person", "people"
```

### 提示与技巧

### 技巧 11

# 调试 Ajax

所有这些花哨的 Ajax 东西都很酷。但由于这是最近才流行起来的技术，使用这些技术进行软件开发的方法仍在成熟中。这种不成熟在出现问题时表现得最为明显。

一个错误的 Ajax 请求可能会让你盯着毫无生气的屏幕，宝贵的时间一分一秒地流逝，而你却试图弄清楚为什么列表没有更新或效果没有生效。

以下是三个简单的技巧，可以帮助你更轻松地调试 Ajax。

首先，如果你正在运行 Rails 1.1 并使用 RJS 模板，你可以在你的 config/environments/development.rb 中添加以下行：

```ruby
config.action_view.debug_rjs = true
```

对于使用 Rails 1.1 或更高版本 *生成* 的应用程序，这是默认行为，如在 config/environments/development.rb 中配置的那样。如果你*确实*需要，你可以在相应的文件中为你的生产环境开启调试，但除非绝对必要，否则最好不要这样做。

这将在发生 RJS 驱动的 JavaScript 异常时，产生一些非常有帮助的 JavaScript 警告。不要惊慌，即使你添加了这一行，并且 RJS 模板本身出现异常时没有弹出警告。这些警告仅在发生 JavaScript 异常时才会显示，例如通过 ID 引用不存在的元素。

其次，你可以注册自己的 Ajax 响应器，以在每次 Ajax 请求时更新页面。Rick Olson 建议这样做：

```erb
DebuggingAjax/app/views/ajax/index.rhtml
<% if ActionView::Base.debug_rjs %>
<script language="JavaScript">
  Ajax.Responders.register({
    onComplete: function(request, transport) {
      new Insertion.Bottom('debug',
        '<div style="border: 1px solid">' + transport.responseText.escapeHTML() + '</div>')
    }
  });
</script>
<% end %>
```

现在，在你的模板中，只需添加一个空的、id 为 “debug” 的 `<div>`，如果你已将你的应用程序配置为 RJS 调试模式，



最后，如果你使用的是FireFox，那么有一个Web开发者必备的浏览器扩展：Joel Hewitt的FireBug²。FireBug可以让你检查页面元素、记录JavaScript错误，以及检查XMLHttpRequest输出（类似于我们的`<debug>`技巧）。

²可从[http://www.joehewitt.com/software/firebug/](http://www.joehewitt.com/software/firebug/)获取。

## # 创建自定义表单构建器

方法 12

致谢

感谢Mike Clark和Bruce Williams为这个方法贡献的思路。

问题

你的应用程序需要持续使用一种你自己的表单风格。你希望创建一个可以用来创建自定义表单类型的辅助工具。

必需条件

+   - Rails 1.1 或更高版本

解决方案

通过新的`form_for()`系列辅助工具，Rails 1.1引入了表单构建器的概念。一个标准的Rails 1.1表单可能看起来像这样：

```
<% form_for :contact do |f| %>
  <%= f.text_field :name %>
  <%= f.text_field :email %>
  <%= f.text_field :phone %>
<% end %>
```

这会生成一个针对变量`contact`的表单。语法更优雅了，但它生成的还是自Rails在其初始版本中引入`start_form_tag()`以来我们一直看到的那个乏味的旧HTML表单。当你利用`form_for()`的`:builder`选项时，情况就更令人兴奋了。构建器是传递给`form_for()`代码块的对象。因为你在这个对象上调用辅助工具，所以是构建器实际生成了表单及其标签的HTML。

如果我们想总是生成一个表格形式的表单，每个字段都有自己的表格行（`<tr>`），其中包含字段标签和字段本身的列，该怎么办？`form_for()`调用会像这样：

```
<% form_for :contact, :builder => TabularFormBuilder do |f| %>
  <%= f.text_field :name %>
  <%= f.text_field :email %>
  <%= f.text_field :phone %>
<% end %>
```

然后我们将在辅助工具中定义`TabularFormBuilder`。我将这个放在`application_helper.rb`中，因为我希望它对所有视图都可用。以下是它的定义：

```
CustomFormBuilder/app/helpers/application_helper.rb
class TabularFormBuilder < ActionView::Helpers::FormBuilder
  (field_helpers - %w(check_box radio_button)).each do |selector|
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

如果你没有在Ruby中进行过大量的元编程，这个类起初可能看起来有点吓人。在某种程度上先相信它是可以的，所以不要让它阻碍你。你可以使用这个作为创建自己的构建器的模板。只需要知道我们正在做的是遍历`FormBuilder`上定义的所有辅助工具，并用我们自己的自动生成的方法定义覆盖它们。如果你把头歪向一边，眯着眼睛看这段代码，你会看到在循环中，它定义了与每个辅助工具同名的方法（例如`text_field()`和`text_area()`），该方法设置一个表格行，一个包含标签的表格列，以及一个用于放置来自`FormBuilder`的原始辅助工具输出的空表格列。

我们新的`form_for()`现在生成以下内容：

```
<form action="/contacts/new" method="post">
  <tr><td>Name:</td><td><input id="contact_name" name="contact[name]" size="30" type="text" /><td><tr>
  <tr><td>Email:</td><td><input id="contact_email" name="contact[email]" size="30" type="text" /><td><tr>
  <tr><td>Phone:</td><td><input id="contact_phone" name="contact[phone]" size="30" type="text" /><td><tr>
</form>
```

现在我们有所进展了！现在唯一的问题是我们的`form_for()`生成了表格行但没有包含表格的标签。当然，我们可以在使用此构建器的任何地方简单地插入`<table>`标签，但这会导致很多丑陋的重复。相反，让我们为`form_for()`创建自己的包装器，它不仅会处理插入`<table>`标签，还会让我们在每次创建表单时都无需输入构建器选项。我们将把此方法定义放在`application_helper.rb`中：

```
def tabular_form_for(name, object = nil, options = nil, &proc)
  concat("<table>", proc.binding)
  form_for(name,
           object,
           (options||{}).merge(:builder => TabularFormBuilder),
           &proc)
  concat("</table>", proc.binding)
end
```

这个方法很简单。它使用`concat()`调用包装了对`form_for()`的标准调用，将开始和结束的`<table>`标签连接到输出中。

我们的视图代码现在会像这样创建表单：

```
<html>
  <head>
    <%= stylesheet_link_tag "application" %>
  </head>
  <body>
  <% tabular_form_with_alternating_colors_for :contact do |f| %>
    <%= f.text_field :name %>
    <%= f.text_field :email %>
    <%= f.text_field :phone %>
  <% end %>
  </body>
</html>
```

既然你已经让它工作了，你不禁会问自己，还有哪些其他元素是你发现自己不断放在表单中的。比如，让表单中每一行的颜色交替显示怎么样？这是一个实现该功能的表单构建器：

```
class TabularAlternatingColorFormBuilder < ActionView::Helpers::FormBuilder
  (field_helpers - %w(check_box radio_button)).each do |selector|
    src = <<-END_SRC
      def #{selector}(field, options = {})
        @template.content_tag("tr",
          @template.content_tag("td", field.to_s.humanize + ":") +
          @template.content_tag("td", super),
          :class => (@alt = (@alt ? false : true)) ? "alt-row" : ""  )
      end
    END_SRC
    class_eval src, __FILE__, __LINE__
  end
end
```

```
def tabular_form_with_alternating_colors_for(name, object = nil, options = nil, &proc)
  concat("<table>", proc.binding)
  form_for(name,
           object,
           (options||{}).merge(:builder => TabularAlternatingColorFormBuilder),
           &proc)
  concat("</table>", proc.binding)
end
```

这个构建器使用实例变量`@alt`来在每个表格行切换CSS类名。将以下CSS代码段添加到你的应用程序样式表中，将为你提供一个美观、易读的交替表格行效果：

```
.alt-row {
  background: #fab444;
}
```

## 讨论

关于这个有什么特别要说的吗？

## # 方法 13
制作漂亮的图表

### # 问题

你希望在应用程序中动态生成吸引人且友好的数据图表。

### # 必需条件

+   - ImageMagick。从 http://www.imagemagick.org 获取。
- Ruby的ImageMagick绑定，RMagick。可通过 `gem install rmagick` 安装。ImageMagick和RMagick的设置有时可能有点困难。在尝试安装之前，请查看 RMagick 安装常见问题解答：http://rmagick.rubyforge.org/install-faq.html。你会庆幸自己这么做了。
- Geoffrey Grosenbach 美观的 Gruff 图表库，可通过 `gem install gruff` 安装。

### # 解决方案

在这个方法中，我们将了解如何使用 Gruff 制作漂亮的图表，以及如何将它们包含在应用程序的视图中。让我们直接进入正题：

我们将所有的图表逻辑集中在一个名为 `GraphController` 的控制器中。虽然没有必要将图表逻辑放在单独的控制器中，但在这种情况下我们会这样做，以便将所有与 Gruff 相关的代码放在一起。现在就去生成这个控制器吧。

Gruff 支持几种不同类型的图表：折线图、柱状图、面积图、饼图和堆叠柱状图。我们将从一个简单的饼图开始。通常你会根据模型对象或与你的领域相关的其他统计数据<sup>3</sup>计算出数据来绘制图表。为了保持这个示例简单并与*所有*Rails程序员相关，我们将使用应用程序的统计信息作为图表的数据模型。

<sup>3</sup>有关如何对模型执行计算的信息，请参见第 **110** 页的方法 **27**，*对模型数据执行计算*。



言归正传，我们将为新的`GraphController`添加以下`stats()`动作：

```
MakePrettyGraphs/app/controllers/graph_controller.rb
require 'gruff'

STATS_DIRECTORIES = [
  %w(Helpers            app/helpers),
  %w(Controllers        app/controllers),
  %w(APIs               app/apis),
  %w(Components         components),
  %w(Functional\ tests  test/functional),
  %w(Models             app/models),
  %w(Unit\ tests        test/unit),
  %w(Libraries          lib/),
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
#END
end
```

运行这个动作，会生成如下图所示的精美图表：

![](img/dc545c5bfc29e948a366cb319937b748_60_0.png)

让我们逐步解析这段代码。首先，我们引入`gruff`库，然后设置`STATS_DIRECTORIES`常量。这段代码是我从Rails自带的`stats()` Rake任务中提取出来的。它的功能很简单，就是为`CodeStatistics`类提供需要处理的目录列表。

接着，进入`stats()`动作，前两行代码设置了将要传递给图表引擎的模型数据。我们需要使用一个不太优雅的技巧来访问原始统计数据，因为代码中没有提供直接的访问器。这就是我们在这里使用`instance_variable_get()`的原因。在你自己的应用中，这部分代码会被替换为调用以选择你应用特定模型的代码。

接下来的几行代码用于配置图表。我们传给构造函数的数字`500`表示图像的宽度。我们设置了字体和标题，然后从Gruff提供的主题中（可选地）选择一个。其他可选的主题包括`theme_keynote()`、`theme_rails_keynote()`和`theme_odeo()`。接下来，由于我们的图例包含一些较长的单词，我们设置了图例的字体大小。最后，为了完成图表配置，我们通过一个十六进制值的循环来设置一系列图表颜色。对于小型数据集，这不是必需的，因为默认主题有足够的颜色来适应每一行数据。

我们最后一点图表工作是实际填充图表数据。我们遍历代码统计数据的`Hash`，并为`Hash`中的每个条目向图表添加一行数据。图表`data()`方法的第二个参数是一个包含实际值的数组。在这个例子中，我们每行只跟踪一个值，但仍然需要传递一个数组，所以我们传递了一个包含该目录代码行数的单元素数组。

最后，为了避免将文件写入文件系统，我们使用Rails内置的`send_data()`方法将原始图像数据流式传输到浏览器。

如果我们想把这个图表转换成柱状图怎么办？很简单！只需将`Gruff::Pie`那行改为`Gruff::Bar`。就这样！其他Gruff包含的图表类型也是如此，尽管像折线图（Line）和面积图（Area）等类型用在我们的二维数据集上没有意义。

一旦你掌握了基础知识（并且正确安装了ImageMagick！），Gruff就是一个易于使用、接口一致的图表库。不同图表类型的接口基本上是相同的，这使得探索和尝试变得非常容易。

## 第二部分

## 数据库配方

### 配方 14

# 无数据库的 Rails

### 问题

Rails 作为“有主见的软件”，假设你想使用数据库进行开发。通常情况确实如此，所以这个假设很合理。但如果你正在开发一个基于文件后端的应用程序呢？或者你可能只是为一个外部的基于服务的 API 构建前端。在这种情况下，Rails 对你就没那么友好了——尤其是在测试你的应用程序时。

### 解决方案

默认情况下，Rails 假设你每次运行测试时都想连接并初始化一个数据库。这意味着如果你没有数据库，测试就很难进行。当然，你可以仅仅为了测试而创建一个数据库，但这意味着你将无缘无故地支持额外的基础设施。对一个生成的 Rails 应用程序进行一些修改，就可以让它在没有数据库的情况下进入可测试状态。

为了保持简单和可重复，我们将从一个全新的应用开始。你将能够轻松地将我们在这里做的事情应用到你自己的应用中。现在让我们生成一个应用。你可以随便命名，我的叫做 "DatabaselessApplication"。

接下来，我们将在 `lib` 目录中创建一个简单的类，并为它编写一些测试。让我们简单点，创建一个名为 `Adder` 的类，用于将数字相加：

```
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

现在我们将在 `test/unit/adder_test.rb` 中为它创建一个简单的测试用例：

```
DatabaselessApplication/test/unit/adder_test.rb
require File.join(File.dirname(__FILE__), "..", "test_helper")
require 'adder'
class AdderTest < Test::Unit::TestCase
  def test_simple_addition
    assert_equal(4, Adder.new(3,1).sum)
  end
end
```

让我们尝试运行测试。

```
chad> rake test_units
       (in /Users/chad/src/FR_RR/Book/code/DatabaselessApplication)
rake aborted!
#42000Unknown database 'databaselessapplication_development'
```

看来 Rails 的 `test_units()` Rake 任务会进行一些数据库初始化工作。事实上，`rake -P` 证实了这一点：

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

果然，`test_units()` 任务依赖于 `prepare_test_database()` 任务。如果我们尝试直接运行测试，而不是使用 Rake 任务呢？

```
chad> ruby test/unit/adder_test.rb
Loaded suite test/unit/adder_test
Started
EE
Finished in 0.052262 seconds.

  1) Error:
test_simple_addition(AdderTest):
Mysql::Error: #42000Unknown database 'databaselessapplication_test'
(abbreviated)
```

进一步研究发现，在 `test_helper.rb` 被引入的过程中，我们不知不觉地继承了以数据库为中心的 `setup()` 和 `teardown()` 方法。我们可以在这里手动使用 `require "test/unit"`，但那样我们就必须在创建的每个测试文件中都复制这一点。我们还会发现，这样做无法初始化 Rails 环境。所以，我们将修改 `test_helper.rb` 本身。

具体来说，`test_helper.rb` 引入 `test_help.rb` 是问题的根源。因此，我们将不再使用 `require()` 来引入 `test_help.rb`，而是只从中挑选我们需要的部分。并且由于我们移除了与 fixture 相关的定义，我们将删除所有自动生成的与 fixture 相关的代码。这是我们新的 `test_helper.rb`。

```
ENV["RAILS_ENV"] = "test"
require File.expand_path(File.dirname(__FILE__) + "/../config/environment")
require 'application'
require 'test/unit'
require 'action_controller/test_process'
require 'action_web_service/test_invoke'
require 'breakpoint'
```

如果你不打算使用 ActionWebService，那么可以安全地移除引入 `action_web_service/test_invoke` 的那一行。

现在像之前一样运行我们的测试，它通过了！

```
chad> ruby test/unit/adder_test.rb
Loaded suite test/unit/adder_test
Started
.
Finished in 0.002703 seconds.

1 tests, 1 assertions, 0 failures, 0 errors
```

现在单元测试可以工作了，让我们试试功能测试。我们首先需要生成一个控制器（以及相关的测试）。

```
chad> ruby script/generate controller MyController
      exists  app/controllers/
      exists  app/helpers/
      create  app/views/my_controller
      create  test/functional/
      create  app/controllers/my_controller_controller.rb
      create  test/functional/my_controller_controller_test.rb
      create  app/helpers/my_controller_helper.rb
```

让我们直接运行这个测试，看看情况。也许它能行。

```
chad> ruby test/functional/my_controller_controller_test.rb
Loaded suite test/functional/my_controller_controller_test
Started
.
Finished in 0.002624 seconds.

1 tests, 1 assertions, 0 failures, 0 errors
```

嗯，很简单，不是吗？剩下的就是让这些测试在 Rake 下工作。不得不手动逐个调用我们的测试文件

这实际上是相对于Rails默认测试方式的一个**倒退**。Rails内置的测试任务运行得非常出色，因此我们宁愿在实现自己的任务时**不失去任何功能**。我们也不想将它们的代码复制粘贴到自己的Rake任务中。如果我们那样做，就无法享受到内置任务的bug修复和升级带来的好处。要是内置任务没有那个`prepare_test_database()`前置依赖就好了！

幸运的是，得益于Rails加载用户自定义Rake任务的方式，我们不仅可以定义自己的*新*任务，还可以使用“即插即用”的Rakefiles，在内置Rake任务执行之前修改其行为。我们特别感兴趣的三个任务是`test_units()`、`test_functional()`和`recent()`（一个非常方便的任务，只运行最近修改过的测试）。如果我们在`lib/tasks/clear_database_prerequisites.rake`中创建以下文件，它就能为我们解决问题。

```
DatabaselessApplication/lib/tasks/clear_database_prerequisites.rake
[:test_units, :test_functional, :recent].each do |name|
  Rake::Task.lookup(name).prerequisites.clear
end
```

这一行代码使用Rake的API查找每个任务并清除其依赖关系。安装此文件后，我们现在可以成功运行这三个内置测试任务中的任何一个，而无需数据库！

## 讨论

虽然不必要为了让应用程序在没有数据库的情况下运行，但通过控制应用程序初始化时加载哪些Rails框架，我们可以节省内存并提高性能。在一个新生成的Rails 1.0应用程序中，`config/environment.rb`文件包含如下部分：

```
# Skip frameworks you're not going to use
# config.frameworks -= [ :action_web_service, :action_mailer ]
```

如果我们取消注释这行代码，就可以指定任何我们*不*打算使用的框架。对于这个配方，将`:active_record`添加到这个列表中是有意义的。

## 连接到多个数据库

### 致谢

感谢Dave Thomas提出的实际问题，促成了这个解决方案。

### 问题

Rails简单、默认的约定，即每个应用程序连接到*一个*数据库，在*大多数*情况下都是合适的。这就是为什么它被设计得如此简单。最常做的事情应该容易。然而，问题在于有时候它太容易了，以至于你不知道它是如何工作的。Rails充满了魔法，而数据库连接是这个框架中一个特别神奇的领域。

默认情况下，在初始化时，Rails应用程序会发现它运行的环境（开发、测试或生产），并在`config/database.yml`中找到以当前环境命名的数据库配置。以下是一个简单的示例：

```
# ConnectingToMultipleDatabases/config/typical-database.yml
development:
  adapter: mysql
  database: ConnectingToMultipleDatabases_development
  username: root
  password:
  socket: /tmp/mysql.sock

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
```

如果你用Rails做过*任何*数据库工作，你已经看到（并且可能配置过）一个类似这样的文件。命名约定使得什么放在哪里非常清楚，所以你可能会发现自己盲目地编辑这个文件并达到了预期效果。

但如果你需要超越常规并连接到多个数据库呢？例如，如果你需要连接到一个商业应用程序的表，将你精巧的、符合Web 2.0标准的新应用程序与你的公司依赖多年的遗留工具集成起来？你如何配置和创建这些连接？

### 解决方案

要了解如何从Rails应用程序连接到多个数据库，最好的起点是理解*默认*连接是如何建立的。一个应用程序如何从YAML配置文件变成数据库连接？一个`ActiveRecord`模型如何知道使用哪个数据库？

当Rails应用程序启动时，它会加载其`config/environment.rb`文件。该文件调用Rails `Initializer`。`Initializer`肩负着确保Rails所有组件正确设置并粘合在一起的重大任务。它的任务之一是初始化数据库连接。

使用默认的Rails配置，`Initializer`然后调用`ActiveRecord::Base.establish_connection()`方法。当此方法在没有参数的情况下被调用时，它将检查`RAILS_ENV`常量的值，并在加载的`config/database.yml`中查找该值。`RAILS_ENV`的默认值是“development”。因此，默认情况下，如果你启动一个Rails应用程序，它将从其名为“development”的`config/database.yml`文件中查找数据库配置，并设置到该数据库的连接。

请注意，实际的连接尚未*建立*。`ActiveRecord`实际上并不在需要之前进行连接，而这发生在第一次引用类的`connection()`方法时。所以，如果你正在跟踪并观察打开的数据库连接，如果在应用程序启动后没有立即看到建立实际连接，不要感到惊讶。

设置与数据库的连接只解决了部分问题。这个连接仍然需要被需要它的模型类引用。事情在这里变得有趣了。当默认连接由`Initializer`建立时，它们是直接从`ActiveRecord::Base`类建立的，该类是所有ActiveRecord模型的超类。发生的情况是，因为对establish_connection()的调用是在ActiveRecord::Base上进行的，所以该连接与ActiveRecord::Base类相关联，并对其所有子类（你特定于应用程序的模型）可用。

因此，在默认情况下，你所有的模型都可以访问这个默认连接。但是，ActiveRecord::Base在这方面并不特殊。如果你从一个模型类（通过调用establish_connection()）建立连接，该连接将从该类及其任何子类可用，但不能从其超类（包括ActiveRecord::Base）使用。

当一个模型被请求其连接时，它的行为是从进行请求的**确切类**开始，并沿着继承层次结构向上查找，直到找到一个连接。这是处理多个数据库的关键点。

既然我们了解了ActiveRecord连接的工作原理，让我们将知识付诸实践。我们将构造几个示例数据库来演示。以下是我们config/database.yml文件。我们有两个数据库。一个标记为“development”，将作为我们的默认数据库。另一个称为“products”，模拟一个假设场景，即有一个新的应用程序需要连接到一个现有的、外部的产品数据库。

```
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

我们还需要在这些数据库中创建一些表，以便将它们连接到ActiveRecord模型。对于我们的默认Rails数据库，我们将创建一个迁移，定义用户和购物车的表。

```
ConnectingToMultipleDatabases/db/migrate/001_add_tables_for_users_and_carts.rb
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

在像这样的典型场景中，第二个数据库将是已经存在的，你不想（或不能）通过ActiveRecord迁移来控制。因此，ActiveRecord的迁移功能并非设计用于管理多个数据库。没关系。如果你能控制你的数据库，最好还是将它们放在一起。对于这个示例，我们假设products数据库已经有一个名为“products”的表，包含一个用于产品名称的varchar字段和一个用于价格的float字段。对于那些跟着做的读者，以下简单的DDL可以在MySQL数据库上创建这个表。

```
ConnectingToMultipleDatabases/db/products.sql
DROP TABLE IF EXISTS `products`;
CREATE TABLE `products` (
  `id` int(11) NOT NULL auto_increment,
  `name` varchar(255) default NULL,
  `price` float default NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=latin1;
```

现在我们已经设置好了数据库，我们将为User、Cart和Product生成模型。User模型可以有一个关联的Cart，其中可以包含多个Product。User类是标准的ActiveRecord风格：

```
ConnectingToMultipleDatabases/app/models/user.rb
class User < ActiveRecord::Base
  has_one :cart
end
```



## 集成遗留数据库

感谢读者 Frederick Ros 为本文贡献的思路。

你需要连接一个不遵循 Rails 约定的数据库。你可能有一个正在逐步替换的老旧遗留系统。或者，你需要集成一个遵循自身命名约定的外部非 Rails 应用程序。

Rails 的一个核心理念是“约定优于配置”。这确实是个好主意。但约定的问题在于可能存在多种不同的约定。在本文中，你将不仅学习如何摆脱 Rails 的约定，还将学习如何使用 Wordpress 数据库模式将你的模型绑定到另一种约定上。

让我们先来看一个 Wordpress 中具有代表性的表定义。这是 Wordpress 的评论表：

```sql
CREATE TABLE 'wp_comments' (
  'comment_id' bigint(20) unsigned NOT NULL auto_increment,
  'comment_post_id' int(11) NOT NULL default '0',
  'comment_author' tinytext NOT NULL,
  'comment_author_email' varchar(100) NOT NULL default '',
  'comment_author_url' varchar(200) NOT NULL default '',
  'comment_author_IP' varchar(100) NOT NULL default '',
  'comment_date' datetime NOT NULL default '0000-00-00 00:00:00',
  'comment_date_gmt' datetime NOT NULL default '0000-00-00 00:00:00',
  'comment_content' text NOT NULL,
  'comment_karma' int(11) NOT NULL default '0',
  'comment_approved' enum('0','1','spam') NOT NULL default '1',
  'comment_agent' varchar(255) NOT NULL default '',
  'comment_type' varchar(20) NOT NULL default '',
  'comment_parent' int(11) NOT NULL default '0',
  'user_id' int(11) NOT NULL default '0',
  PRIMARY KEY ('comment_id'),
  KEY 'comment_approved' ('comment_approved'),
  KEY 'comment_post_id' ('comment_post_id')
)
```

Wordpress 是一个非常流行的开源博客引擎，由 PHP 编写，可从 http://www.wordpress.org 获取。

将 ActiveRecord 接入此表的第一步是为其生成一个模型。按照 Rails 的约定，此表的模型名称应为 `WpComment`。这不太美观，因此我们将生成一个名为 `Comment` 的模型，并处理其不兼容性。

ActiveRecord 有一个配置选项可以设置模型的表名前缀。我们可以简单地调用 `ActiveRecord::Base.table_name_prefix=` 来进行设置。由于我们希望该设置影响整个应用程序，我们将其放在 `config/environment.rb` 文件的底部：

```ruby
# LegacyDatabases/config/environment.rb
ActiveRecord::Base.table_name_prefix = "wp_"
```

该属性还有一个用于设置表名后缀的“_suffix”形式。

此时，我们可以启动控制台，并使用我们的模型查询 `wp_comments` 表。请注意，如果表名确实非常特殊，你始终可以在模型的定义中调用 `set_table_name()`，并传入表的名称。幸运的是，在这种情况下我们不需要这样做。

```ruby
>> spam = Comment.find(:all).last
=> #<Comment:0x2524830 @attributes={"comment_date_gmt"=>"2006-01-20 18:50:05",
"comment_approved"=>"0", "comment_parent"=>"0", "comment_content"=>
"<a href=\"http://some-poker-spam.blogeasy.com\" ..."comment_author"=>"texas holdem",
..."comment_id"=>"340"}>
>> spam.destroy
ActiveRecord::StatementInvalid: Mysql::Error: Unknown column 'id' in 'where clause':
DELETE FROM wp_comments
             WHERE id = NULL
```

哎呀，没有 `id` 字段。

```ruby
>> Comment.column_names.grep(/id/i)
=> ["comment_id", "comment_post_id", "user_id"]
```

主键名为 `comment_id`。查看其他 Wordpress 表，这似乎是整个产品（大部分）使用的标准约定。幸运的是，这种约定在整个行业中也广泛使用，因此 Rails 提供了一种简便的方法来适应它。在 `config/environment.rb` 文件的末尾添加以下内容将使 ActiveRecord 能够正确使用此约定：

```ruby
# LegacyDatabases/config/environment.rb
ActiveRecord::Base.primary_key_prefix_type = :table_name_with_underscore
```

现在，对 `Comment` 的任何操作都应正常工作。

## 连接到多个数据库

感谢读者 Chris Mear 对此秘诀的贡献。本秘诀的一些早期版本由 Rob Sanheim 和 Robert Rasmussen 撰写。

假设你有一个遗留数据库和一个符合 Rails 约定的新 Rails 数据库。或者你可能希望从多个数据库中读取数据。例如，你可能有一个用户数据库和一个产品数据库。

这是我们在应用程序默认数据库中拥有的一组表：

```ruby
# app/models/user.rb
class User < ActiveRecord::Base
  has_one :cart
end

# app/models/cart.rb
class Cart < ActiveRecord::Base
  belongs_to :user
  has_and_belongs_to_many :products
end
```

这是在另一个数据库中找到的一组表：

```ruby
# app/models/product.rb
class Product < ActiveRecord::Base
end
```

最后，连接到多个数据库的配置设置：

```ruby
# config/database.yml
development:
  adapter: mysql
  database: myrailsdatabase_development
  username: root
  password:

products_development:
  adapter: mysql
  database: products
  username: root
  password:
```

Cart 类开始变得有点棘手了。它以常规方式与 User 关联，但我们无法使用常规的 `has_and_belongs_to_many()` 调用关联 `:products`，因为我们的产品表不在同一个数据库中。`has_and_belongs_to_many()` 方法将导致表连接，而我们无法跨数据库连接进行此操作。这是没有任何与 Product 类关联的 Cart。

```ruby
class Cart < ActiveRecord::Base
end
```

在我们将 Cart 与 Product 连接起来之前，让我们先看看我们的 Product 模型。

```ruby
class Product < ActiveRecord::Base
  establish_connection :products
end
```

正如我们之前所学的，连接是由 ActiveRecord 以分层方式建立的。当尝试建立数据库连接时，ActiveRecord 模型会查找与自身或最近超类关联的连接。因此，对于 Product 类，我们直接在该类中设置了连接，这意味着当我们使用 Product 模型进行数据库操作时，它们将使用我们配置的“products”数据库的连接。

如果我们现在加载 Rails 控制台，我们可以看到确实根据我们引用的模型连接到不同的数据库：

```ruby
chad> ruby script/console
>> Cart.connection.instance_eval {@config[:database]}
=> "myrailsdatabase_development"
>> Product.connection.instance_eval {@config[:database]}
=> "products"
```

太棒了！现在如果我们调用，比如说，`Product.find()`，我们将对“products”数据库执行 select 操作。那么，我们如何将 Cart 与 Product 关联起来呢？有很多不同的方法可以做到这一点，但我倾向于最简单的解决方案。

为了建立连接，我们将在应用程序的默认数据库中（与 Cart 表所在的数据库相同）创建一个映射表：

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

此表的唯一目的是提供对产品的本地引用。产品的 id 将存储在 product reference 的 `product_id` 字段中。然后，我们为这个新表创建一个模型：

```ruby
# ConnectingToMultipleDatabases/app/models/product_reference.rb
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

我们已经在新的 ProductReference 类和 Cart 类之间创建了 `has_and_belongs_to_many()` 关系，并将每个 ProductReference 与一个 Product 关联起来。由于我们的 Product 类很简单，我们还手动将对 `name()` 和 `price()` 的调用委托给了 Product，因此出于只读目的，产品*引用*在功能上等同于一个 Product。

剩下的就是将 Cart 与其产品关联起来：

```ruby
# ConnectingToMultipleDatabases/app/models/cart.rb
class Cart < ActiveRecord::Base
  has_and_belongs_to_many :products,
                        :class_name => "ProductReference",
                        :join_table => "carts_products",
                        :association_foreign_key => "product_id"
end
```

我们现在可以执行诸如 `User.find(1).cart.products.first.name` 之类的操作，并获取所需的数据。当然，此解决方案需要在 `product_references` 表中创建必要的行，以匹配我们在备用数据库中的任何产品。这可以在批处理中完成，也可以在运行时自动完成。

现在，如果你想连接到同一个外部数据库中的多个表呢？直观地，你可以为每个新表在对应的模型中添加对 `establish_connection()` 的调用。但你可能没有预料到的是，这将为每个引用外部数据库的模型创建一个单独的连接。给定几个表和一个在多个 Rails 进程间进行负载平衡的生产部署，这可能会很快累积起来。

回想一下我们学到的关于如何根据类层次结构选择数据库连接的知识，这个问题的解决方案是为所有位于同一服务器上的表定义一个父类，然后让那些外部模型继承该父类。例如，如果我们想引用“products”数据库中一个名为 `tax_conversions` 的表，我们可以创建一个名为 `External` 的模型，如下所示：

```ruby
class External < ActiveRecord::Base
  self.table_name_prefix = "foo"
  establish_connection :products
end
```

然后，我们的 `Product` 和 `TaxConversion` 模型可以像这样继承它：

```ruby
class Product < External
end

class TaxConversion < External
end
```

请注意，我们将 `establish_connection()` 调用从 `Product` 移到了 `External`。`External` 的所有子类都将使用相同的连接。

你将无法实例化一个 `External`，当然，因为没有匹配的数据库表。如果在你的外部数据库中存在一个名为 `externals` 的表，请为你的类选择一个不同的名称以确保安全。

> **讨论**
> 尽管可以配置多个数据库连接，但最好还是遵循 Rails 的方式。如果可能，尝试最终将所有数据迁移到同一个地方。并且，对于新表，如果可以选择，始终将它们放在同一个数据库中。没有必要把事情搞得比必要的更复杂。

如果你*必须*继续使用外部数据库，你可以考虑通过批处理过程迁移数据。虽然批处理过程带来其自身的管理挑战，但如果你的外部数据更新不频繁，批处理数据迁移可以使你的 Rails 代码更清晰*并*显著提高数据库性能。存储在同一个数据库中的数据通常可以通过单个 SQL 查询检索，而外部存储的数据则始终需要单独的查询来检索。



## 消除数据库配置的重复

"DRY"：这是实用主义程序员的术语，意思是“不要重复自己”。重复不仅是对你时间的浪费，也是导致bug和返工的根源。

作为程序员，我们花了大量时间学习如何设计能消除代码重复的系统。但当你处理配置文件时，比如 Rails 的 database.yml，你该如何应用同样的规则？许多应用程序会有多个数据库共享主机或登录信息的情况。如何消除这种重复呢？

database.yml 文件（默认情况下）非常小且简单，以至于人们很容易忘记它是用一种相当强大的标记语言编写的：YAML。YAML 有一个不太常用的功能，叫做“合并键”。合并键允许你将一个哈希表字面意义上地合并到另一个哈希表中。

猜猜 database.yml 的配置条目是什么？没错：它们就是哈希表。这意味着你可以使用 YAML 合并键，将这样一个充满重复项的文件：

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

转换成像下面这样符合 DRY 原则且体面的样子：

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

它们在功能上是等价的，但第二种写法在未来不太可能让你陷入尴尬地拍脑袋懊恼的境地。

> 另请参阅

- 我们没有详细说明合并键是如何工作的。YAML 是一门功能丰富的语言，有许多特性你可能想在数据库配置或测试夹具中加以利用。花一个下午的时间通读一下 YAML 规范（可在 http://yaml.org/spec/ 免费获取）是个不错的项目。

## 自引用的多对多关系

**致谢**

感谢 Luke Redpath 提出了构想出本技巧的思路。

**问题**

你有一个模型，它需要与自身建立多对多的关系。例如，你可能想记录一群人以及他们的朋友是谁。用 ActiveRecord 的术语来说，一个 `Person` 拥有并属于很多朋友，而这些朋友也是 Person。但是，当关系的两端都是同一个类时，你如何表示 `has_and_belongs_to_many` 关系呢？

**解决方案**

让我们从设置一个简单的数据模型开始，用来表示人及其朋友。为了保持简单，我们只给系统中的人最基本的信息。下面是创建我们数据模型的 `ActiveRecord` 迁移。

```ruby
class AddPeopleAndTheirFriendsRelationship < ActiveRecord::Migration
  def self.up
    create_table :people do |t|
      t.column "name", :string
    end

    create_table :friends_people do |t|
      t.column "person_id", :integer
      t.column "friend_id", :integer
    end
  end

  def self.down
    drop_table :people
    drop_table :friends_people
  end
end
```

我们现在有了一个表结构，它能够存储一个极其简单的人，以及人与朋友之间的联系。这看起来像是一个典型的 has_and_belongs_to_many 关系，前提是要存在一个 Person 模型*和*一个 Friend 模型。由于我们希望关系的两端都是 Person 对象，所以在指定 has_and_belongs_to_many 关系时，我们需要比通常情况更明确一些。下面是 Person 的代码。

```ruby
class Person < ActiveRecord::Base
  has_and_belongs_to_many :friends,
    :class_name => "Person",
    :join_table => "friends_people",
    :association_foreign_key => "friend_id",
    :foreign_key => "person_id"
end
```

这个声明在 Person 上创建了一个名为 friends 的属性。由于我们不符合 Rails 的常规命名约定，我们必须指定我们关联的模型的类名——在这里就是 Person 类。我们必须指定 :join_table，因为默认的命名约定下，关联人与人的表名会是 people_people。然后我们设置 :association_foreign_key，它将存储我们人们的 ID，以及 :foreign_key，它将存储拥有朋友的人的 ID。

加载控制台，我们可以看到它按预期工作：

```
chad> ruby script/console
Loading development environment.
>> person1 = Person.create(:name => "Chad")
=> #<Person:0x233db98 @errors=#<ActiveRecord::Errors:0x2312ee8 @errors={}, @base=#<Person:0x233db98 ...>>, @attributes={"name"=>"Chad", "id"=>7}, @new_record_before_save=false, @new_record=false>
>> person2 = Person.create(:name => "Erik")
=> #<Person:0x230e0f0 @errors=#<ActiveRecord::Errors:0x230d5ec @errors={}, @base=#<Person:0x230e0f0 ...>>, @attributes={"name"=>"Erik", "id"=>8}, @new_record_before_save=false, @new_record=false>
>> person1.friends << person2
=> [#<Person:0x230e0f0 @errors=#<ActiveRecord::Errors:0x230d5ec @errors={}, @base=#<Person:0x230e0f0 ...>>, @attributes={"name"=>"Erik", "id"=>8}, @new_record_before_save=false, @new_record=false>]
```

太棒了！但现在我想起来，作为一个理想主义者，我喜欢这样想：如果我视某人为我的朋友，他们也会报以同样的感情……

```
>> person2.friends
=> []
```

这让我有点难过，虽然我坚信问题不在于人性，而仅仅是 ActiveRecord 命名约定的局限性。因为对于 has_and_belongs_to_many 关系，我们必须有一个键给拥有者，另一个键给被拥有的对象，所以单靠命名约定无法让这个关系完全互惠。值得庆幸的是，从 Rails 0.13.1 开始，ActiveRecord 通过引入关联回调（association callbacks），让我们能够创造一个更友好的世界。

对我们 Person 模型的一个快速修改，得到了下面的结果。

```ruby
class Person < ActiveRecord::Base
  has_and_belongs_to_many :friends,
    :class_name => "Person",
    :join_table => "friends_people",
    :association_foreign_key => "friend_id",
    :foreign_key => "person_id",
    :after_add => :be_friendly_to_friend,
    :after_remove => :no_more_mr_nice_guy

  def be_friendly_to_friend(friend)
    friend.friends << self unless friend.friends.include?(self)
  end

  def no_more_mr_nice_guy(friend)
    friend.friends.delete(self) rescue nil
  end
end
```

你会注意到我们的 has_and_belongs_to_many 声明末尾多了两行。:after_add 选项期望一个 Proc 或者一个方法名的符号，两者都会在对象被添加到此关联后执行。同样，:after_remove 选项接受类似的参数，但它是在对象从关联中移除时被调用。所以，现在当我们调用以下代码时，

```ruby
person.friends << another_person
```

person 的 be_friendly_to_friend() 方法会被调用，参数是 another_person。我们的代码现在会鼓励——好吧，是强制——another_person 接受 person 作为他的朋友。



## 配方 19

# 标签

### 问题

时至今日，你（以及你软件的许多用户）很可能已经听说了“社交网络”这个东西。它最近风靡一时，代表着前沿技术，用起来令人愉悦，并且是那些实现了它的应用程序的差异化优势。

然而，现在，在相关场景下，网络应用程序*期望*能够采用某种社交网络效应。比如，如果你在寻找书籍，你会期望在线书店利用大众的购物行为来帮助你找到你喜欢的书。或者音乐。或者任何你可能想要尝试或探索的东西。虽然可以雇佣计算机科学家来开发预测每个用户将要寻找什么的算法，但让你的用户来做这项工作要便宜和容易得多。

所以，尘埃落定之后，“社交”应用领域留下的核心就是标签。你在应用程序中的项目上放置简单的、文本的、非层级的标识符，所有应用程序用户这样做的累积效应会创建一个自组织系统。这个想法因 del.icio.us 和 Flickr 等网站而流行起来，现在已经席卷了网络。幸运的话，你网站上的标签将帮助用户发现他们甚至不知道自己正在寻找的新欢。

那么，我们如何在 Rails 中实现这个呢？

## 原料

-   David Heinemeier Hansson 的 `acts_as_taggable` 插件，可以从你的 Rails 应用程序根目录通过以下方式安装：
-   Rails 1.1 或更高版本。`acts_as_taggable()` 插件依赖于多态关联功能（参见配方 23，多态关联）。

```
chad> ruby script/plugin install acts_as_taggable
+ ./acts_as_taggable/init.rb
+ ./acts_as_taggable/lib/README
+ ./acts_as_taggable/lib/acts_as_taggable.rb
+ ./acts_as_taggable/lib/tag.rb
+ ./acts_as_taggable/lib/tagging.rb
+ ./acts_as_taggable/test/acts_as_taggable_test.rb
```

*has_many* :whatevers, on page 99) of ActiveRecord, which was added after Rails 1.0.

### 解决方案

假设你已经安装了 `acts_as_taggable()` 插件，为应用程序添加标签功能的第一步是设置数据库以保存标签及其与模型的关联。数据库的迁移应该类似于以下内容。

```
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

现在我们有了标记东西的能力。很好。我们只需要一些可以标记的东西！让我们创建一个简单的模型来标记。当然，在你自己的应用程序中，你可能已经有需要标记的模型了。但为了演示，让我们创建一个简单的模型来跟踪地址簿应用程序中的联系人。一如既往，我们将使用 ActiveRecord 迁移。

```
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

接下来我们将生成模型并使其可标记。

```
Tagging/app/models/contact.rb
class Contact < ActiveRecord::Base
  acts_as_taggable
end
```

信不信由你，我们现在有了可标记的联系人。让我们在控制台中看看。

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

这里我们创建了一个 Contact 实例，并使用 tag_with() 方法用一个空格分隔的标签列表对其进行标记。`acts_as_taggable()` 插件会自动解析该列表，并创建新的 Tag 实例或关联现有的实例。然后可以通过模型上的 tags() 方法访问关联的标签。

```
>> c.tags
=> [#<Tag:0x264f450 @attributes={"name"=>"friends", "id"=>"1"}>,
    #<Tag:0x264f414 @attributes={"name"=>"colorado", "id"=>"2"}>,
    #<Tag:0x264f3d8 @attributes={"name"=>"existentialists", "id"=>"3"}>]
```

现在，如果我们创建一个新的联系人并用一个已存在的标签标记它，你会看到数据库中现有的标签实例被重用并与模型关联。

```
>> c2 = Contact.create(:name => "John Barth", :address_line1 => "432 South End Rd.",
     :city => "Gotham", :state => "North Carolina", :postal_code => "12345")
=> #<Contact:0x26463c8 @new_record=false, @base=#<Contact:0x26463c8 ...>>
>> c2.tag_with("friends carolina pragmatists")
=> ["friends", "carolina", "pragmatists"]
>> c2.tags
=> [#<Tag:0x2605bc0 @attributes={"name"=>"friends", "id"=>"1"}>,
    #<Tag:0x2605b84 @attributes={"name"=>"carolina","id"=>"4"}>,
    #<Tag:0x2605b48 @attributes={"name"=>"pragmatists", "id"=>"5"}>]
```

好了。我们的模型已经准备好被打上标签了！让我们把头脑从控制台中移开，将标签应用到真正的 Web 应用程序中。大多数支持标签的应用程序都希望做三件基本的事情：为项目分配标签、查看项目的标签以及按标签搜索项目。我们将从最简单的部分开始：查看项目的标签。

我们需要的第一件事是实际查看一个项目的能力，所以我们将为此快速编写一个简单的 action。以下是我们 ContactsController 类的开头。

```
class ContactsController < ApplicationController
  def list
    @contacts = Contact.find(:all)
  end
end
```

这是一个典型的 list action。我们会在视图上做点花样，加入一些用户友好的 Ajax 效果。毕竟，如今没有 Ajax 的标签就像穿着一件貂皮大衣配一双破旧的网球鞋。我们的 contacts/list.rhtml 是一个简单的包装器，包含了一个部分模板，里面是联系人实际的显示逻辑。

```
<ul id="contacts-list">
  <% if @contacts.blank? %>
    <h2 class="no-contacts">No contacts to display</h2>
  <% else %>
    <%= render :partial => "detail", :collection => @contacts %>
  <% end %>
</ul>
```

我们使用部分模板，因为它既能将代码分离成更小、更易管理的块，而且我们将在 Ajax 请求的渲染响应中使用相同的局部视图。模板 contacts/_detail.rhtml 由两部分组成：联系人显示部分和一个用于编辑联系人标签的表单。为了支持后续的 Ajax 请求，显示部分被分离到另一个部分模板 contacts/_content.rhtml 中：

```
<div id="contact-<%=contact.id%>" class="contact-details">
  <div class="name"><%= contact.name %>
  <%= if contact.tags.blank?
        ""
      else
        "(" + contact.tags.collect{|tag| tag.name}.join(", ") + ")"
      end %>
  <%= link_to_function("Edit Tags", "Element.toggle($$('#{form_id}'))") %>
  </div>

  <div class="address">
    <%= contact.address_line1 %><br/>
    <%= contact.address_line2 %><br/>
    <%= contact.city %>, <%= contact.state %>  <%= contact.postal_code %>
  </div>
</div>
```

这主要是典型的显示代码。我们在联系人姓名旁边用括号显示其标签（如果有的话）。以下是它在浏览器中的样子：

![](img/dc545c5bfc29e948a366cb319937b748_87_0.png)

每个联系人都有自己的独立表单来编辑标签。该表单最初是隐藏的，当用户点击“Edit Tags”链接时，通过 Element.toggle() JavaScript 调用显示。为了完成联系人显示的实现，以下是完整的 contacts/_detail.rhtml 代码，它创建了用于编辑联系人标签的表单并引用了显示部分：

别忘了包含必要的 JavaScript 文件，以便 Ajax 效果能够工作。在你视图的 `<head>` 部分的某个地方，你需要调用：

<%= javascript_include_tag :defaults %>

```
<li class="contact-item">
<% form_id = "tag-form-for-#{detail.id}" %>
<%= form_remote_tag :url => {:action => "tag", :id => detail},
                   :complete => "Element.toggle($('#{form_id}'))",
                   :success => visual_effect(:shake, "contact-#{detail.id}"),
                   :update => "contact-#{detail.id}",
                   :html => {:id => form_id, :style => "display:none"} %>

  <%= text_field_tag "tag_list",
                     detail.tags.collect{|t| t.name}.join(" "),
                     :size => 40 %>

  <%= hidden_field_tag "form_id", form_id %>
<% end_form_tag %>

<%= render :partial => "content",
           :locals => {:contact => detail, :form_id => form_id} %>
</li>
```



我们首先为表单生成一个HTML ID，用于切换表单的显示和隐藏。接着，由于我们希望标签更新尽可能简单无痛，我们通过`form_remote_tag()`创建表单。当用户提交表单时，它将在后台向`ContactsController`的`tag()`操作异步发送HTTP请求。该请求成功完成后，标签表单将被切换关闭，联系人显示将被更新，并且我们会让联系人的显示稍微晃动一下，让用户知道发生了什么。

实现标签功能的所有剩余工作就是实现`tag()`操作。我们已经在之前的`script/console`会话中学会了如何操作，因此实现起来很简单：

```
tagging/app/controllers/contacts_controller.rb
def tag
  contact = Contact.find(params[:id])
  contact.tag_with(params[:tag_list])
  contact.save
  render :partial => "content",
         :locals => {:contact => contact, :form_id => params[:form_id]}
end
```

既然我们可以显示和编辑联系人的标签，我们缺少的就是按标签搜索联系人的能力。既然我们已经创建了`list()`操作，修改它以满足我们的需求是有意义的，而不是创建另一个显示列表的操作。这是我们修改后的操作：

```
tagging/app/controllers/contacts_controller.rb
def list
  @contacts = if tag_name = params[:id]
    Tag.find_by_name(tag_name).tagged
  else
    Contact.find(:all)
  end
end
```

这段代码读取URI上提供的标签名称，并查找带有该标签的项目。例如，你可以使用URI `/contacts/list/colorado`调用应用程序，以仅列出标记为`colorado`的联系人。如果URI上没有提供标签，它将像以前一样返回数据库中*所有*联系人的列表。

`acts_as_taggable()`库的一个很好的特性是你可以用它来标记多种模型类型。例如，假设我们小型的联系人数据库发展成为一个成熟的个人信息管理器，我们添加了创建笔记和日历约会的能力。自然地，将这些内容与我们的联系人一起标记是合理的。

因为`acts_as_taggable()`使用了ActiveRecord新的多态关联特性，我们可以标记任何我们想要的模型。我们只需要将每个模型声明为`acts_as_taggable()`，插件会为我们处理剩下的事情。

**讨论**

在我们的模式中，我们尚未添加任何数据库索引。对于大型应用程序，为提供的表中的各个字段创建索引是有意义的，包括但不限于标签表的name列。

## 为你的ActiveRecord模型添加版本控制

你的应用程序包含用户可编辑的数据。有时用户在编辑数据时会犯错误，他们希望有一个像在电子表格和文字处理器中习惯的“撤销”功能。有时你可能只是想能够比较数据的两个版本，看看有什么变化。在某些情况下，你甚至可能有*法律*要求来跟踪你的数据及其随时间的变化。

- Rick Olson的`acts_as_versioned`插件。通过`script/plugin discover`安装，然后使用`script/plugin install acts_as_versioned`。

`acts_as_versioned`插件允许你轻松地让一个模型将其每个版本的数据保存在一个特殊表中，并附带一个版本标识符，可用于列出、检索或回滚到该数据的任意先前版本。

为了演示，我们将开发一个简单的协作书籍写作工具的模型。在这个应用程序中，每个Book被分成多个Chapters，其版本历史被存储。如果一本书的某位作者来删除了一个重要的情节转折，我们的用户将能够轻松地回滚到上一个版本，以及查看章节的发展历史。

我们将从定义版本控制的Chapter对象的模型开始。注意我们先做模型。你会看到这在开始定义支持模型的数据库表时为什么重要。

```
chad> ruby script/generate model Chapter
    exists  app/models/
    exists  test/unit/
    exists  test/fixtures/
    create  app/models/chapter.rb
    create  test/unit/chapter_test.rb
    create  test/fixtures/chapters.yml
```

现在我们将编辑chapter.rb，声明我们的Chapter模型应该是版本控制的。因为我们已经安装了acts_as_versioned插件，这很简单的一行代码。

```
ActsAsVersioned/app/models/chapter.rb
class Chapter < ActiveRecord::Base
  acts_as_versioned
end
```

对`acts_as_versioned()`的单次调用在后台定义了一堆过滤器，它们将站在我们的代码和实际保存Chapter对象之间。既然我们已经定义了Chapter是版本化的，acts_as_versioned插件会处理所有其他事情。

定义好模型后，我们将创建迁移来定义支持版本控制Chapter模型的表。

```
chad> ruby script/generate migration add_chapter_and_version_tables
      create  db/migrate
      create  db/migrate/001_add_chapter_and_version_tables.rb
```

迁移应该看起来像下面这样：

```
ActsAsVersioned/db/migrate/001_add_chapter_and_version_tables.rb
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

注意对`Chapter.create_versioned_table()`及其反向方法`Chapter.drop_versioned_table()`的调用。这些特殊方法是由“acts_as_versioned”插件动态添加到我们的模型中的。它们定义了本质上是给定模型表的一个副本。如果我们没有先创建模型类，我们就无法在迁移文件中使用这些方法。现在就运行`rake migrate`来添加这些表。

现在我们有了一个版本化的模型和一个支持它的数据库模式，让我们启动`script/console`看看这个东西能做什么。

```
chad> ruby script/console
>> chapter = Chapter.create(:title => "Ligeti's Legacy", :body =>
   "Ligeti turned in time to see a look of terror sweep over his wife's face..")
=> #<Chapter:0x232ad68 @attributes={"body"=>
   "Ligeti turned in time to see a look of terror sweep over his wife's face..",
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
>> chapter.body << "Ligeti didn't know what to think."
=> "Ligeti turned in time to see a look of terror sweep over
   his wife's face..Ligeti didn't know what to think."
>> chapter.save
=> true
>> chapter.version
=> 3
```

我们创建了一个Chapter实例，我们看到它被自动分配了`version()`为1。注意，当我们更改章节标题时，版本直到我们保存对象后才更新。现在我们有了一个包含三个版本的Chapter实例。我们可以用这些版本做什么？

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
=> "Ligeti turned in time to see a look of terror sweep over his wife's face.. "
>> chapter.versions.size
=> 3
>> chapter.title = "Another version's title"
=> "Another version's title"
>> chapter.save
=> true
>> chapter.version
=> 4
```

我们可以访问先前版本的数据，甚至可以将对象恢复到先前版本。然而，正如我们从这个会话的结束版本号所看到的，恢复对象本身是`acts_as_versioned`跟踪的一个更改。为了不保存新修订而恢复，我们可以使用`revert_to()`的感叹号版本。我们将启动一个全新的Chapter对象来演示：

```
>> chapter = Chapter.create(:title => "The Next Day",
   :body => "Ligeti woke up with a throbbing headache...")
=> #<Chapter:0x231e4b4 @attributes={"title"=>"The Next Day",
   "body"=>"Ligeti woke up with a throbbing headache...",
   "id"=>1, "version"=>1}, @changed_attributes=[],
   @base=#<Chapter:0x231e4b4 ...>, @errors={}>>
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

所以我们看到，调用Chapter的`revert_to!()`方法会将版本及相应的数据库恢复到引用版本号的状态，而在此过程中不保存新修订。这更类似于典型的“撤销”场景。你还会看到，尽管我们恢复到了版本1，但版本2和3仍然完好无损：

```
>> chapter.versions.size
=> 3
>> chapter.title = "What will my version be?"
=> "What will my version be?"
>> chapter.save
=> true
>> chapter.version
=> 4
```



## 讨论

在此我们将讨论可用于自定义 `ActsAsVersioned` 行为的各种选项。

## 将现有应用程序转换为迁移

### 致谢

感谢 Rails 核心开发者 Jamis Buck (http://jamis.jamisbuck.org)，他关于此主题的原始博客文章让 *我本人* 转而采用迁移方式。

### 问题

ActiveRecord 迁移是一种极好的、与数据库无关的方式来随着应用程序代码的演进逐步修改数据库模式。作为 Ruby 程序员，能够使用我可能还记得的语言来定义模式，这让我从每次不得不回到 SQL DDL 时不可避免的谷歌搜索和挠头中得到了极大的解脱。

不幸的是，我们的许多 Rails 应用程序要么是在迁移功能添加到 Rails 之前就开始开发的，要么是在我们有时间学习迁移工作原理之前就开始了。所以现在感觉像是一个自相矛盾的困境。你想使用迁移，但你却无法使用，因为你没有已经在用迁移！你如何从传统的、由 SQL 管理的模式过渡到由 ActiveRecord 迁移管理的模式？

### 解决方案

为了看到一个实际的转换到迁移的示例，让我们从一个小型的示例表集开始。以下是一个在线烹饪食谱数据库背后的三个简单表的 DDL。我们假设这些表已经存在于我们的数据库中，并且其中已有数据。

```sql
ConvertExistingAppToMigrations/db/initial_schema.sql
CREATE TABLE `ingredients` (
  `id` int(11) NOT NULL auto_increment,
  `recipe_id` int(11) default NULL,
  `name` varchar(255) default NULL,
  `quantity` int(11) default NULL,
  `unit_of_measurement` varchar(255) default NULL,
  PRIMARY KEY  (`id`)
);

CREATE TABLE `ratings` (
  `id` int(11) NOT NULL auto_increment,
  `recipe_id` int(11) default NULL,
  `user_id` int(11) default NULL,
  `rating` int(11) default NULL,
  PRIMARY KEY  (`id`)
);

CREATE TABLE `recipes` (
  `id` int(11) NOT NULL auto_increment,
  `name` varchar(255) default NULL,
  `spice_level` int(11) default NULL,
  `region` varchar(255) default NULL,
  `instructions` text,
  PRIMARY KEY  (`id`)
);
```

挑战在于，在不丢失任何数据的情况下，从这种由 SQL 驱动维护模式的方式过渡到使用 ActiveRecord 迁移。

ActiveRecord 迁移使用一种称为 ActiveRecord::Schema 的领域特定语言进行管理。ActiveRecord::Schema 定义了一个纯 Ruby 的、与数据库无关的数据库模式表示。从 Rails 1.0 开始，Rails 附带了一个名为 ActiveRecord::SchemaDumper 的类，其职责是检查您的数据库并以 ActiveRecord::Schema 格式打印其模式定义。

在 require() 了 active_record/schema_dumper（Rails 默认不加载它）之后，调用 ActiveRecord::SchemaDumper.dump() 将导致您默认数据库的模式被转储到您的控制台。要查看实际操作，请执行以下操作。（我们已将命令分成两行以使其适应屏幕显示。）

```bash
chad> ruby script/runner 'require "active_record/schema_dumper"; \
                      ActiveRecord::SchemaDumper.dump'
```

但 Rails 开发者让这变得比这更简单。使用提供的 Rake 任务 db_schema_dump，您可以随时将模式转储到文件 db/schema.rb 中。让我们对现有模式执行此操作。

```bash
chad> rake db_schema_dump
(in /Users/chad/src/FR_RR/Book/code/ConvertExistingAppToMigrations)
```

现在我们有了一个以 ActiveRecord::Schema 格式描述的模式，保存在 db/schema.rb 中。其内容如下所示：

```ruby
ConvertExistingAppToMigrations/db/schema.rb
# This file is autogenerated. Instead of editing this file, please use
# the migrations feature of ActiveRecord to incrementally modify your
# database, and then regenerate this schema definition.

ActiveRecord::Schema.define() do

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

简洁明了。而且，因为此格式与迁移使用的格式完全相同，所以第 5 行到第 27 行之间的代码将正好是我们第一个迁移的代码！让我们现在就创建那个迁移：

```bash
chad> ruby script/generate migration InitialSchema
exists  db/migrate
create  db/migrate/001_initial_schema.rb
```

现在我们可以从 db/schema.rb 中复制代码，并粘贴到我们刚生成的迁移文件 db/migrate/001_initial_schema.rb 中。迁移文件应该如下所示：

```ruby
ConvertExistingAppToMigrations/db/migrate/001_initial_schema.rb
class InitialSchema < ActiveRecord::Migration
  def self.up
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

  def self.down
    drop_table :ingredients
    drop_table :ratings
    drop_table :recipes
  end
end
```

请注意，我们还在迁移的 `self.down()` 定义中添加了 `drop_table()` 调用，这告诉 `ActiveRecord` 如果我们将来降级到此版本之前，就移除这些表（尽管考虑到这是模式的初始版本，这种情况不太可能发生）。

此时，我们的 `application` 已经转换为使用迁移。在一个全新的数据库上，我们可以运行 `rake migrate` 来安装我们的模式。我们也可以开始生成后续的迁移来演进我们的数据库。但我们仍然有一个问题。我们现有的数据库还没准备好。按照目前的形式，这个迁移会清空我们现有的数据：

```bash
chad> ruby script/runner 'puts Recipe.count'
253
chad> rake migrate
chad> ruby script/runner 'puts Recipe.count'
0
```

糟糕！您可能已经注意到，在我们的迁移中，`create_table()` 调用传递了 `:force` 参数，其值为 `true`。此参数导致 `ActiveRecord` 如果表已经存在，就先 `drop` 它，然后重新创建。而随着初始表的删除，它的所有行数据也都没了。

在尝试运行迁移之前，请务必从您的迁移中移除 `:force` 参数。虽然这不能完全解决问题，但我们应该移除它以避免丢失任何数据。现在当我们尝试运行迁移时会发生什么：

```bash
chad> rake migrate
(in /Users/chad/src/FR_RR/Book/code/ConvertExistingAppToMigrations)
rake aborted!
```

```ruby
>> chapter.versions(true).size
=> 4
>> Chapter.versioned_class.find(:all).collect do |version|
      [version.chapter_id, version.title]
    end
=> [[1, "Ligeti's Legacy"], [1, "Ligeti's Legacy of Lunacy"],
    [1, "Ligeti's Legacy of Lunacy"], [1, "Another version's title"],
    [2, "What will my version be?"]]
```

在底层，`acts_as_versioned` 通过在您运行迁移时设置的额外表来管理您模型的版本。这当然是使用 ActiveRecord 模型来完成的。您的版本表的模型在运行时在内存中构造。您可以通过 `versioned_class()` 方法访问它，该方法由 `acts_as_versioned` 添加到您的模型类中。使用这个类，您可以执行所有通常期望对 ActiveRecord 模型执行的操作。因此，例如，如果您想查看每个 `Chapter` 实例的所有版本，您可以这样做：

```ruby
>> Chapter.versioned_class.find(:all).collect do |version|
      [version.chapter_id, version.title]
    end
=> [[1, "Ligeti's Legacy"], [1, "Ligeti's Legacy of Lunacy"],
    [1, "Ligeti's Legacy of Lunacy"], [1, "Another version's title"],
    [2, "What will my version be?"]]
```



Mysql::Error: #42S01 表 'ingredients' 已存在：
CREATE TABLE ingredients ('id' int(11) DEFAULT NULL auto_increment PRIMARY KEY,
'recipe_id' int(11), 'name' varchar(255), 'quantity' int(11),
'unit_of_measurement' varchar(255)) ENGINE=InnoDB

它无法创建表，因为它们已经存在。此时，我们有两个选择。

第一个选择是暴力解决方案。我们可以将现有数据导出为夹具（参见第42个配方《从生产数据中提取测试夹具》，第153页，了解操作方法）。这将允许我们删除并重建整个数据库，从头开始使用迁移。重建数据库后，我们将运行 `rake migrate`，然后运行 `rake load_fixtures` 来恢复数据。之后，我们的应用程序就可以轻松应对任何未来的迁移了。

另一种选择可能既更简单又更安全。ActiveRecord 试图重建已存在表的原因是，它确定当前数据库模式版本的方法不可用。ActiveRecord 使用一个名为 `schema_info` 的特殊表来跟踪数据库的当前模式版本。该表包含一行和一列，列名为 `version`。你可能在生成迁移文件时注意到，其文件名以数字 001 开头。正是这个前缀在每个迁移文件名上的数字，被 ActiveRecord 用来确定哪些文件比上次运行 `rake migrate` 更新，因此需要处理。

所以，我们这个标记为版本 1 的文件，比 ActiveRecord 在首次运行时分配的版本号 0 更新。（如果你检查数据库，你会发现在失败的运行中，它确实创建了 `schema_info` 表并将版本设置为 0。）

因此，让事情正常运作的另一种方法是在迁移运行之前设置模式版本。以下命令将执行此操作（同样，由于格式原因分成两行）：

```
chad> ruby script/runner 'ActiveRecord::Base.connection.execute(
            "INSERT INTO schema_info (version) VALUES(1)")'
```

果然，在将模式版本设置为 1 后，调用 `rake migrate` 按预期工作了。恭喜！你现在离 Rails 的涅槃境界又近了一步。不过要小心，迁移会让你上瘾。一旦你用过它们，你就永远不想回头了。

## 配方 22：关系本身具有数据的多对多关系

**致谢**
感谢 Marcel Molina, Jr. 提供了这个配方的示例创意。

**问题**
通常，两个模型之间的关系仅仅是一种关系。例如，一个人拥有并属于许多宠物，你可以就此打住。这种关系很直接。两个模型之间的关联就是需要跟踪的全部。

但有时关系本身就有自己的数据。例如，一本杂志通过订阅拥有（并属于）许多读者。订阅本身是有趣的实体，与杂志相关的应用程序可能希望跟踪它们。

如何在实现多对多关系的同时，让*关系*本身拥有自己的属性？

+   **材料**
- Rails 1.1 或更高版本（参见第50个配方《生活在边缘（Rails开发的边缘）》，第197页）。

**解决方案**
我们被教导，当需要在 Rails 应用程序中建模多对多关系时，解决方案是使用带有相关联接表的 `has_and_belongs_to_many()` 宏。但 `has_and_belongs_to_many()` 最适合关系本身没有属性的情况。在 `has_and_belongs_to_many()` 设置中为联接表添加属性是*可能*的，但在许多情况下被证明很笨拙，并且是未来版本 Rails 中计划弃用的功能之一。

## 22. 关系本身具有数据的多对多关系

Rails 1.1 引入了一个新概念，称为“联接模型”。别惊慌：这不是你需要学习的全新模型类型。你仍然会使用并扩展 ActiveRecord::Base。实际上，联接模型更像是一种技术或设计模式，而不是一项技术。联接模型的思想是，如果你的多对多关系需要在关联中具有一些丰富性，你可以将一个具有关联 ActiveRecord 模型的完整表放在中间，而不是放置一个简单、无数据的联接表。

让我们看一个例子。我们将对一本杂志及其读者群体进行建模。（希望）杂志有许多读者，读者也可能拥有多本杂志。因此，在 Rails 中建模的典型方式是使用 `has_and_belongs_to_many()`。这是一个实现此目的的示例模式。

```
ManyToManyWithAttributesOnTheRelationship/db/migrate/001_add_tables_for_typical_habtfm.rb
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

然后你会说 Magazine 模型 `has_and_belongs_to_many :readers`，反之亦然。

现在想象一下，你需要跟踪的不仅是当前读者，还包括所有曾经是杂志常规读者的人。自然的思考方式是引入订阅的概念。拥有订阅的人是你的杂志的读者。订阅有自己的属性，例如订阅期限和最后续订日期。

在 Rails 中，可以通过 `has_and_belongs_to_many()` 关系添加这些属性，并将它们与关联 Magazine 和 Reader 实体的外键一起存储在联接表（本例中为 magazines_readers）中。

但是，这种技术实际上做的是将我们领域中的一个*真实的*、具体的、一等概念降级为几乎无关紧要的东西。我们把本应是一个独立类的东西，变成了挂在关联上的一组属性集合。感觉像是事后才想到的，因为它确实是。

这就是联接模型的用武之地。使用联接模型，我们可以保持杂志和读者之间方便、直接可访问的关联，同时将关系本身表示为一个一等对象：本例中的 Subscription。

让我们组合一个新的模式版本，但这次将 Subscription 作为联接模型。假设我们已经有了一个设置之前版本的迁移，这里是新的迁移：

```
ManyToManyWithAttributesOnTheRelationship/db/migrate/002_create_join_model_readership_schema.rb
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

我们的新模式使用现有的 magazines 和 readers 表，但用一个名为 subscriptions 的新表替换了 magazines_readers 联接表。现在我们还需要生成一个 Subscription 模型，并修改所有三个模型以设置它们的关联。以下是所有三个模型：

```
ManyToManyWithAttributesOnTheRelationship/app/models/subscription.rb
class Subscription < ActiveRecord::Base
  belongs_to :reader
  belongs_to :magazine
end
```

```
ManyToManyWithAttributesOnTheRelationship/app/models/reader.rb
class Reader < ActiveRecord::Base
  has_many :subscriptions
  has_many :magazines, :through => :subscriptions
end
```

```
ManyToManyWithAttributesOnTheRelationship/app/models/magazine.rb
class Magazine < ActiveRecord::Base
  has_many :subscriptions
  has_many :readers, :through => :subscriptions
end
```

Subscription 与 Magazine 和 Reader 都有多对一的关系，使得 Magazine 和 Reader 之间的隐式关系成为多对多关系。虽然在 Rails 1.0 中确实也可以做到，但 Magazine 和 Reader 类中都有一点“魔法”。



我们现在可以指定一个 Magazine 对象通过其关联的订阅关系`has_many()`读者。这既是概念上的关联，也是技术上的关联。让我们打开控制台来看看它是如何工作的。

```
>> magazine = Magazine.create(:title => "Ruby Illustrated")
=> #<Magazine:0x26a3708 @errors=#<ActiveRecord::Errors:0x26a227c @errors={},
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
    ...}>
>> reader.subscriptions << subscription
=> [#<Subscription:0x26da3d4 @errors=#<ActiveRecord::Errors:0x26b6204
    ... "reader_id"=>1, "magazine_id"=>1}>
>> subscription.save
=> true
```

目前还没有什么新东西。但是，既然我们已经建立了这个关联，看看我们现在能做什么：

```
>> magazine.readers
=> [#<Reader:0x267cc20 @attributes={"name"=>"Anthony Braxton", "id"=>"1"}>]
>> reader.magazines
=> [#<Magazine:0x267aed4 @attributes={"title"=>"Ruby Illustrated", "id"=>"1"}>]
```

尽管我们从未明确地将读者与杂志关联起来，但通过 `has_many()` 声明中的 `:through` 参数，这个关联是隐式建立的。

在幕后，ActiveRecord 为我们生成了一个连接表的 SQL 查询。例如，调用 `reader.magazines` 会生成：

```
SELECT magazines.*
  FROM subscriptions, magazines
 WHERE (magazines.id = subscriptions.magazine_id AND
             subscriptions.reader_id = 1)
```

使用连接模型关系，你仍然可以访问所有通常使用的 `has_many()` 选项。例如，如果我们想要一个方便的访问器来获取杂志的所有半年订阅者，我们可以在 Magazine 模型中添加以下内容：

```ruby
class Magazine < ActiveRecord::Base
  has_many :subscriptions
  has_many :readers, :through => :subscriptions
  has_many :semiannual_subscribers,
      :through => :subscriptions,
      :class_name => "Reader",
      :conditions => ['length_in_issues = 6']
end
```

现在我们可以按如下方式访问杂志的半年订阅者：

```
>> Magazine.find(1).semiannual_subscribers
=> [#<Reader:0x26ba05c @attributes={"name"=>"Anthony Braxton", "id"=>"1"}>]
```

## 第 23 食谱：多态关联 - has_many :whatevers

### 问题

当关系的双方具有固定的类时，ActiveRecord 的 `has_many()` 和 `belongs_to()` 关联工作得非常好。一个作者可以拥有多本书。一个图书馆可以拥有书籍。

但有时你可能希望使用一个表和模型来表示可以与许多不同类型实体关联的事物。例如，你如何建模一个既可以属于*人*又可以属于*公司*的地址？很明显，一个人和一个公司都可以有一个或多个关联的地址。但 `has_many()` 关系依赖于外键，该外键应该唯一标识关系的所有者。如果你混合多个拥有表，你就不能依赖外键在多个表之间保持唯一性。例如，可能存在一个 id 号为 42 的人*和*一个 id 号为 42 的公司。

## 材料

-   Rails 1.1 或更高版本（参见第 197 页的食谱 50，生活在 Rails 开发的边缘）。

### 解决方案

Rails 1.1 引入了所谓的“多态关联”。虽然它的名字听起来令人生畏，但实际上没什么可怕的。多态关联允许你将一种类型的对象与*多种*类型的对象相关联。因此，例如，通过多态关联，一个地址可以属于一个人或一个公司，或者任何其他希望声明和使用该关联的模型。

让我们通过一个基本的例子来演示。我们将创建一组简单的模型来表示人、公司及其关联的地址。我们将从一个如下所示的 ActiveRecord 迁移开始：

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

你会立即注意到 addresses 表有些不寻常。首先，外键的名称既不是 `people_id` 也不是 `company_id`，这偏离了通常的 ActiveRecord 约定。它被命名为 `addressable_id`。此外，我们添加了一个名为 `addressable_type` 的列。稍后你将看到我们将如何使用这些列。如果你能在继续阅读之前猜到，那就更棒了！

既然我们已经有了一个数据库模式可供使用，让我们使用生成器创建模型。我们将为 Person、Company 和 Address 生成模型。然后我们将向 Person 和 Company 模型添加 `has_many()` 声明，结果如下：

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

如你所见，两个模型中的 `has_many()` 调用是相同的。现在我们开始理解 addresses 表中的 `addressable` 列了。`:as` 选项是新的多态关联实现的一部分，它告诉 ActiveRecord 当前模型在该关联中的角色是一个“可寻址者”，而不是“人”或“公司”。这就是“多态”一词的由来。尽管这些模型是作为人和公司的表示而存在的，但在它们与地址关联的上下文中，它们实际上采用了“可寻址者”的形式。

接下来，我们将修改生成的 Address 模型，声明它属于 (`belongs_to()`) 可寻址的事物：

```ruby
class Address < ActiveRecord::Base
    belongs_to :addressable, :polymorphic => true
end
```

如果我们省略了 `belongs_to()` 中的 `:polymorphic` 选项，ActiveRecord 会假设地址属于类为 Addressable 的对象，并以通常的方式管理外键和查找。然而，由于我们在 `belongs_to()` 声明中包含了 `:polymorphic` 选项，ActiveRecord 知道要基于外键和类型进行查找。`has_many()` 查找及其对应的 `:as` 选项也是如此。

理解这里发生的事情的最好方法是看到它在实际中运行。让我们打开 Rails 控制台，试用我们的新模型：

```
>> person = Person.create(:name => "Egon")
=> #<Person:0x22c2434 @new_record_before_save=true,
    @errors=#<ActiveRecord::Errors:0x2293a94 @errors={},
    @base=#<Person:0x22c2434 ...>>, @new_record=false,
    @attributes={"name"=>"Egon", "id"=>1}>
>> address = Address.create(:street_address1 => "Wiedner Hauptstrasse 27-29",
        :city => "Vienna", :country => "Austria", :postal_code => "091997")
=> #<Address:0x2289864 @errors=#<ActiveRecord::Errors:0x2285160 @errors={},
    @base=#<Address:0x2289864 ...>>, @new_record=false, @attributes={"city"=>"Vienna", "postal_code"=>"091997",
    "addressable_type"=>nil, "country"=>"Austria", "id"=>1,
    "addressable_id"=>nil, "street_address1"=>"Wiedner Hauptstrasse 27-29",
    "street_address2"=>nil, "state"=>nil}>
>> address.addressable = person
=> #<Person:0x22c2434 @new_record_before_save=true,
    @errors=#<ActiveRecord::Errors:0x2293a94
    @errors={}, @base=#<Person:0x22c2434 ...>>, @new_record=false,
    @attributes={"name"=>"Egon", "id"=>1}>
>> address.addressable_id
```



=> 1
>> address.addressable_type
=> "Person"

原来如此！将 Person 与 Address 关联会同时填充 addressable_id *和* addressable_type 字段。同样地，将 Company 与 Address 关联也会产生类似的效果：

```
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

注意，在两个示例中，addressable_id 的值都被设置为 1。如果该关系没有被声明为多态的，那么调用 Company.find(1).addresses 将返回与 Person.find(1).addresses 相同的（错误的）列表，因为 ActiveRecord 无法区分编号为 1 的 *person* 和编号为 1 的 *company*。

相反，调用 Company.find(1).addresses 将执行以下 SQL：

```
SELECT *
    FROM addresses
  WHERE (addresses.addressable_id = 1 AND
          addresses.addressable_type = 'Company')
```

讨论

你也可以在 Rails 1.0 中手动实现类似的效果。为此，你需要手动管理 `addresses` 表中的 `addressable_type` 字段。当保存一个新关联时，你需要设置 `addressable_type` 字段，并且在声明任何关联时，你需要设置 `:conditions` 选项以包含对正确 `addressable_type` 的查询。例如，Person 模型中的 `has_many()` 声明需要如下所示：

```
has_many :addresses,
       :foreign_key => "addressable_id",
       :conditions => [ 'addressable_type = ?' , 'Person' ]
```

## 配方 24
为你的 ActiveRecord 关联添加行为

### 问题

当你在 `ActiveRecord` 模型对象上访问 `has_many()` 或 `has_and_belongs_to_many()` 关联时，它返回一个类似于 `Array` 的对象，该对象提供对与你开始时的对象相关联的单个对象的访问。大多数情况下，这些关联的内置 `Array` 类功能足以完成你需要做的工作。

然而，有时你可能想为关联添加行为。为关联添加行为可以使你的代码更具表现力且更易于理解。但是，由于这些关联是由 Rails 生成的，你如何扩展它们？没有一个易于访问的类或对象可以添加行为。那么你该如何做呢？

### 解决方案

在我们开始之前，让我们先创建一个简单的模型来演示。在这个例子中，我们将创建模型来表示学生和他们在学校的成绩。以下是实现该模式的 `ActiveRecord` 迁移：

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
      t.column :score, :integer # 4-point scale
      t.column :class, :string
    end
  end

  def self.down
    drop_table :students
    drop_table :grades
  end
end
```

接下来，我们将为这些表创建简单的 ActiveRecord 模型。我们将声明 Student 类 has_many() Grades。以下是这些模型：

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

现在我们有了一个可工作的模型，让我们创建一些对象：

```
chad> ruby script/console
>> me = Student.create(:name => "Chad", :graduating_year => 2006)
=> #<Student:0x26d18d8 @new_record=false, @attributes={"name"=>"Chad",
"id"=>1, "graduating_year"=>2006}>
>> me.grades.create(:score => 1, :class => "Algebra")
=> #<Grade:0x269cb10 @new_record=false, @errors={}, @attributes={"score"=>1,
"class"=>"Algebra", "student_id"=>1, "id"=>1}>
```

（我数学一直不太好——1 分是不及格的成绩。）

如果你仔细观察，你会注意到这已经变得有趣了。这个 create() 方法是从哪里来的？我不记得在 Array 类中定义过 create() 方法。也许这些关联毕竟不是返回数组。让我们找出真相：

```
>> me.grades.class
=> Array
>> Array.instance_methods.grep /create/
=> []
```

这里到底发生了*什么*？关联声称返回一个 Array，但 create() 方法是从哪里来的？

Ruby 是一种非常动态的语言。当我遇到像这样神奇的事情时，我会在脑海中推演所有可能的实现方式，然后逐一排除。在这个例子中，我可能首先假设该关联确实是一个添加了一个或多个单例方法的 Array 实例。

但是，查看 Rails 源代码以验证，结果证明我错了。真正发生的是，调用 grades() 返回一个 ActiveRecord::Associations::AssociationProxy 的实例。这个代理位于你的模型客户端代码和模型关联的实际对象之间。它伪装成你期望的类的对象（在这个例子中是 Array），并将调用委托给相应的特定于应用程序的模型对象。

那么，`create()` 是从哪里来的？它是在关联本身上定义的，并委托给 `Grade` 类来创建 grades。

理解关联调用实际上返回一个代理，就很容易看出你如何可以为该关联添加行为。你只需要将行为添加到代理上。由于每次访问关联都可能创建一个新的 `AssociationProxy` 实例，我们不能仅仅通过调用 `grades()` 获取关联然后将我们的行为添加到它上面。ActiveRecord 控制这些对象的创建和返回，所以我们需要请求 `ActiveRecord` 为我们扩展代理对象。

幸运的是，`ActiveRecord` 给了我们*两种*不同的方式来实现这一点。首先，我们可以在一个模块中定义额外的方法，然后用该模块扩展关联代理。例如，我们可能会创建一个模块用于对成绩进行自定义查询，包括选择低于平均分成绩的能力。这样的模块可能如下所示：

```
AddingBehaviorToActiveRecordAssociations/lib/grade_finder.rb
module GradeFinder
  def below_average
    find(:all, :conditions => ['score < ?', 2])
  end
end
```

这是一个简单的扩展，它向 `grades()` 关联添加了一个 `below_average()` 方法，该方法将查找所有低于 "C" 的成绩（在 4 分制中表示为 2）。然后我们可以用以下代码在模型中包含该模块：

```
AddingBehaviorToActiveRecordAssociations/app/models/student.rb
require "grade_finder"
class Student < ActiveRecord::Base
  has_many :grades, :extend => GradeFinder
end
```

现在可以通过以下方式在关联上访问新方法：

```
chad> ruby script/console
>> Student.find(1).grades.below_average
=> [#<Grade:0x26aecc0 @attributes={"score"=>"1", "class"=>"Algebra", "student_id"=>"1", "id"=>"1"}>]
```

或者，我们可以通过向 `has_many()` 关联的声明传递一个块来直接定义此方法：



`Student < ActiveRecord::Base` 的模型定义，其中 `has_many` 关联代理允许我们添加自己的方法。

```ruby
class Student < ActiveRecord::Base
  has_many :grades do
    def below_average
      find(:all, :conditions => ['score < ?', 2])
    end
  end
end
```

这些关联代理可以访问关联上通常定义的所有方法，例如 `find()`、`count()` 和 `create()`。

## 动态数据库配置

Rails 的数据库配置文件 `config/database.yml` 是一个 YAML 文件。但在交给 YAML 解析器之前，它会先用 ERb 进行预处理。这意味着你可以像处理视图模板一样，在文件中嵌入 Ruby 代码，从而获得该语言的全部强大功能。

我和一个三人开发团队一起工作。我们都在工作中使用 Mac 电脑，因此我们的配置通常是一样的。但有时我们各自会在 Linux 环境下进行开发，而我们的配置就各不相同了。这可能会变得很烦人，因为我们的 `database.yml` 文件都需要指向不同的 MySQL socket 文件。如果其中一个人做了本地更改并意外地提交了，那么下一个更新的人就会遇到错误信息。

所以现在我们在 `database.yml` 文件中使用 ERb，在我们各种计算机可能存储 MySQL socket 的所有位置中查找，然后选择正确的那个。

```yaml
DynamicDatabaseConfiguration/config/database.yml
development:
    adapter: mysql
    database: DynamicDatabaseConfiguration_development
    username: root
    password:
    socket: <%= [ "/tmp/mysqld.sock",
                  "/tmp/mysql.sock",
                  "/var/run/mysqld/mysqld.sock",
                  "/var/lib/mysql/mysql.sock" ].detect{|socket|
        File.exist?(socket)
    } %>
```

这只是在 `database.yml` 文件中使用 ERb 可以做的一个例子。保持开放的心态，你很可能会找到其他节省时间和避免挫折的方法来使用动态数据库配置。

## 提示与技巧 配方 26

## 在 Rails 之外使用 ActiveRecord

Rails 环境配置得非常好。它配置得如此之好，以至于我们很少（如果有的话）需要关心初始化 Rails 子框架的过程。

事实上，你可能甚至没有意识到，在 Rails 应用程序上下文之外使用 ActiveRecord 是*可能*的。这不仅是可能的，而且非常简单。

这是一个示例脚本，它使用 ActiveRecord 连接到数据库并搜索待处理的订单。然后它调用一个外部程序，将这些订单发送到旧的大型机系统进行处理。

```ruby
UseActiveRecordOutsideOfRails/process_orders_nightly.rb
require 'active_record'
ActiveRecord::Base.establish_connection(
  :adapter  => "mysql",
  :host     => "localhost",
  :username => "nightlybatch",
  :password => "secret",
  :database => "web_orders"
)

class Order < ActiveRecord::Base
end
ActiveRecord::Base.logger = Logger.new(STDOUT)

Order.find(:all).each do |o|
  puts "Processing order number #{o.id}"
  `./sendorder -c #{o.customer_id} \
    -p #{o.product_id} \
    -q #{o.quantity}`
end
```

如果你在一个有任何非 Rails 应用程序的环境中工作，这种轻量级的脚本会非常方便。对于如此简单的任务，无需创建整个 Rails 应用程序，也无需承担完整 Rails 环境的启动开销。

## 配方 27
## 对模型数据执行计算

### 致谢

感谢 Rails 核心团队成员 Rick Olson 在这个配方上的帮助，以及编写 `ActiveRecord` 计算代码。

### 问题

你想对数据库中的数据执行数值计算。你不想退回到 SQL，但你的数据集太大，无法选择所有数据并在 Ruby 中执行计算。

## 材料

- Rails 1.1 或更高版本。

### 解决方案

`ActiveRecord::Calculations` 模块（在 Rails 1.1 中引入）正是你需要的。它封装了在数据库中执行应用程序所需的 SQL，同时提供了一个友好的接口，让所有已经使用 `ActiveRecord` 的人感到非常熟悉。

`ActiveRecord::Calculations` 提供模型级方法来检索模型中数据的计数、总和、平均值、最大值和最小值。例如，如果你想找出系统中年龄大于 21 岁的人数，你可以这样做：

```ruby
>> Person.count("age > 21")
=> 23
```

在底层，`ActiveRecord` 生成类似这样的内容：

```sql
SELECT count(*) AS count_all FROM people WHERE (age > 21)
```

要找出系统中所有人的平均年龄、最小年龄和最大年龄：

```ruby
>> Person.average(:age)
=> 26.1765
>> Person.minimum(:age)
=> 1
>> Person.maximum(:age)
=> 42
```

因为 ActiveRecord::Calculations 使用了与 find() 相同的大部分代码，所以它的接口非常相似。例如，你可以像使用 find() 一样传递 :conditions 选项。以下代码计算了所有名字中包含字母“T”的人的平均年龄：

```ruby
>> Person.average(:age, :conditions => ["name like ?", '%T%'])
=> 20.6
```

你还可以按模型的属性对计算进行分组。例如，要计算捐赠活动中每天对慈善机构的捐赠总额，你可以这样做：

```ruby
>> Donation.sum(:amount, :group => :created_at)
=> [[Sun Mar 26 18:48:43 MST 2006, 3053], [Mon Mar 27 18:48:43 MST 2006, 1597], [Tue Mar 28 18:48:43 MST 2006, 3809], ....etc.
```

你还可以在 :group 参数中使用 SQL 函数。要执行相同的操作但按年分组，你可以这样做：

```ruby
>> Donation.sum(:amount, :group => 'YEAR(created_at)')
=> [[2005, 450243], [2006, 23503]]
```

> 如果你需要你的代码与数据库无关，请注意在 :group 中使用 SQL。并非所有数据库都支持相同的函数。

你也可以按关联进行分组。如果你有一个带评分系统的博客，并且想获取系统中每篇文章的平均评分，你可以这样做：

```ruby
>> Rating.average(:value, :group => :post).collect{|post, rating| [post.title, rating]}
=> [["Increase your life time earnings chadfowler", 3.6667], ["All m3mory enhancers on one portal!", 0.6667], ["300 free welcome bonus!", 4.0], ["A Free ...etc.
```

按关联分组会生成一个 OrderedHash，其键是完整的、已实例化的关联对象。因此，如果你想根据完整列表获取特定文章的平均值，你可以这样做：

```ruby
>> Rating.average(:value, :group => :post)[Post.find(2)]
=> 0.6667
```

最后，如果你想在特定范围内执行计算，它们的使用方式与 ActiveRecord 的其他部分相同。例如，要计算特定人发帖的平均评分，你可以这样做：

```ruby
>> Person.find_by_name("Adam").ratings.average(:value)
=> 2.0
```

## 提示与技巧 配方 28

## 用作用域使你的 ActiveRecord 代码更简洁（DRY）

许多领域应用程序中的一个常见模式是，需要根据某种键来限制应用程序的大部分或全部查询。也许你有一堆用户，在一个账户的上下文中彼此共享文档。或者你想让用户处理 TODO 列表，但不想显示他们没有创建的任何列表。

虽然你可以在你的 find() 调用中到处撒上 :conditions，并且总是在你的 create() 调用中扔一个参数进去，但这会造成很多重复，并使你的代码更脆弱（更不用说难看了）。

ActiveRecord 为你提供了一些工具来在这种情况下使你的代码更简洁。一个很好的起点是 `with_scope()`。这是一个例子。假设你正在创建一个用户管理页面，账户所有者可以用它来管理他们公司内的用户。你只想允许他们在他们的上下文中查看或创建用户。

```ruby
User.with_scope(
  :find => {:conditions => ["account_id = ?", current_account]},
  :create => {:account_id => current_account}) do
    @users = User.find(:all)
    @new_user = User.create(:name => "Jerry")
end
```

`with_scope()` 在其块内设置数据库操作的范围。如果 `current_account()` 是一个返回当前登录用户账户号的方法，那么在此块内涉及 Users 的任何调用都会自动为你设置范围。将操作包装在 `before_filter()` 中，你最终不仅得到一个更干净的代码库，而且大大降低了忘记按账户限定数据库查询范围的可能性（这会导致用户看到其账户之外的用户——这可不好！！）。

你可以用来正确限定范围的另一个技巧是通过关联 `find()` 对象。例如，如果你想选择某个账户中的用户，而不是这样做：

```ruby
User.find(:all, :conditions => ['account_id = ? AND name = ?', current_account, "Chad"])
```

你可以这样做：

```ruby
@account.users.find(:all, :conditions => ['name = ?', "Chad"])
```

为 Hilario Vega Coronel 专门准备



## 使用 composed_of 赋予数据智能

### 问题

有时，尽管将简单数据以扁平化结构存储在数据库表中是合理的，但你希望在 Ruby 代码中拥有一个丰富的、面向对象的数据表示。那么，如何从扁平数据中构建出智能的、结构化的对象呢？

### 解决方案

长期以来，ActiveRecord 一直附带一个强大但鲜为人知的宏——`composed_of()`。这个宏的基本语法如下：

```ruby
class SomeModel < ActiveRecord::Base
  composed_of :some_attribute,
              :class_name => 'SomeSpecialClass',
              :mapping => [%w(modelattrname specialclassattr)]
end
```

这里的问题在于，它读起来像是：“Some Model 由 some attribute 组成。” 这并没有完全体现 `composed_of()` 的真正含义。正确的理解应该是：“添加某个属性，该属性由 `SomeSpecialClass` 组成，并将 Some Model 的 `model_attr_name` 字段映射到 `special_class_attr`。”

假设我们正在管理一所学校的学生档案。我们希望根据每个学生的课程历史来判断他们是否满足参与各种校方赞助的课外活动的学术要求。例如，我们可能会说，学生必须完成代数 II 课程并获得 B 或更好的成绩，才能加入数学俱乐部。

对于学生完成一门课程的每条记录，我们存储该学生获得的字母成绩。字母成绩可以是“A”到“F”，并可以通过加号或减号进行修饰，如“B+”。我们在数据库中将字母成绩存储为字符串。

这是一个使用 `composed_of()` 映射的绝佳场景。我们的内部字段是“笨”的：只是一个没有特定成绩行为的字符串。但我们需要确保“A-”高于“F”，且不区分大小写。
以下是我们 `CourseRecord` 类中相关代码的样子：

```ruby
class CourseRecord < ActiveRecord::Base
  composed_of :grade,
             :class_name => 'Grade',
             :mapping => [%w(letter_grade letter_grade)]
end
```

`CourseRecord` 模型有一个名为 `letter_grade` 的表属性，它将映射到 `Grade` 类中同名的字段，并通过 `CourseRecord` 的 `grade()` 属性进行访问。类名 `Grade` 是由用于将模型和控制器类名转换为其对应源文件的相同约定决定的[5]。`composed_of()` 宏假设它可以实例化组成类，并将每个映射值传递给其构造函数。因此，我们将确保我们的 `Grade` 类接受单个参数。以下是现在的类：

```ruby
class Grade
  include Comparable
  attr_accessor :letter_grade
  SORT_ORDER = ["f", "d", "c", "b", "a"].inject({}) {|h, letter|
    h.update "#{letter}-" => h.size
    h.update letter => h.size
    h.update "#{letter}+" => h.size
  }
  def initialize(letter_grade)
    @letter_grade = letter_grade
  end
  def <=>(other)
    SORT_ORDER[letter_grade.downcase] <=> SORT_ORDER[other.letter_grade.downcase]
  end
end
```

我们定义了 `<=>()` 方法并包含了 `Comparable` 模块，这是任何 Ruby 类实现比较功能所需要的一切。`<=>()` 方法返回 `1`、`0` 或 `-1`，具体取决于接收对象在语义上是大于、等于还是小于提供的参数。`SORT_ORDER` 变量定义了字母成绩的排序方式，包括加号和减号。

让我们看看在控制台中这是如何工作的：

```ruby
chad> ruby script/console
>> grade = CourseRecord.find(:first).grade
   => #<Grade:0x2241618 @letter_grade="a">
>> grade > Grade.new("a-")
=> true
>> grade > Grade.new("a+")
=> false
```

我们在 `composed_of()` 场景中创建的值对象应被视为不可变对象。你可以随意就地修改这些对象，但值永远不会被保存：

```ruby
>> course = CourseRecord.find(:first)
=> #<CourseRecord:0x2237514 @attributes={"student_id"=>...,"letter_grade"=>"a"...>
>> course.grade
=> #<Grade:0x22364c0 @letter_grade="a">
>> course.grade.letter_grade = "f"
=> "f"
>> course.save
=> true
>> course = CourseRecord.find(:first)
=> #<CourseRecord:0x222e900 @attributes={"student_id"=>...,"letter_grade"=>"a"...>
```

要实际修改存储在数据库中的值，你必须创建一个新的 `Grade` 对象并将其分配给 `CourseRecord`：

```ruby
>> course.grade = Grade.new("f")
=> #<Grade:0x222c54c @letter_grade="f">
>> course.save
=> true
>> course = CourseRecord.find(:first)
=> #<CourseRecord:0x2226d90 @attributes={"student_id"=>"...", "letter_grade"=>"f"...>
```

`composed_of()` 宏也可用于使扁平结构看起来规范化。如果由于某种原因你需要将结构化数据（如地址）存储在与其所属实体相同的表中，你可以将多个字段映射到单个对象。例如：

```ruby
class Person < ActiveRecord::Base
  composed_of :address,
             :mapping => [ %w(address_street street),
                            %w(address_city city),
                            %w(address_state state),
                            %w(address_country country) ]
end
```

这将把 `people` 表上的 `address_street`、`address_city`、`address_state` 和 `address_country` 字段映射到 `Address` 类，使你能够将地址作为一等对象来处理，即使它们在数据库中存储为扁平属性。

## 在迁移中安全使用模型

感谢 Tim Lucas 为这个方法提供了灵感和代码。

ActiveRecord 迁移非常出色，因为它们支持数据库模式的持续演进。过去重命名、添加或删除列是很痛苦的事情，而迁移让这一切变得容易。

但这种灵活性也带来了越来越高的可能性：我们不仅希望添加、删除和重命名表和列，还希望对模型做同样的事情。这可能会导致问题。由于你有时需要在迁移期间操作数据，因此很容易在迁移本身中使用你的 ActiveRecord 模型。毕竟，与原始 SQL 相比，ActiveRecord 通常更简单、更简洁。

但如果你重命名了模型会怎样？早期的迁移将停止工作，因为你的文件系统（甚至你的源代码管理工具）没有内置与迁移兼容的版本控制系统。你早期的迁移将依赖于已被删除或移除的模型。

解决方案是什么？在迁移本身中定义你的模型（即使它们已经存在于通常的位置）。例如：

```ruby
class AddPositionToProducts < ActiveRecord::Migration
  class Product < ActiveRecord::Base; end
  class SoftwareProduct < Product; end
  class CourseProduct < Product; end
  def self.up
    add_column :products, :position, :integer
    Product.reset_column_information
    # Set default list orders
    SoftwareProduct.find(:all).inject(0) do |i,p|
      p.update_attribute(:position, i)
      i+1
    end
    CourseProduct.find(:all).inject(0) do |i,p|
      p.update_attribute(:position, i)
      i+1
    end
  end
  def self.down
    remove_column :products, :position
  end
end
```

无论你的文件系统上存在哪些模型，这个迁移*总是*有效。请注意，模型是定义在迁移类*内部*的。这一点很重要，因为它们通过命名空间隔开，以防你需要在其他迁移中使用不同版本的模型类。例如，`Product` 类实际上是 `AddPositionToProducts::Product`。这保证了模型在你的所有迁移中是唯一的。

## 第三部分

## 控制器方法

## 方法 31
## 身份验证

### 致谢

感谢读者 Tom Moertel 的建议以及本方法中与盐值相关的代码。

### 问题

你正在开发一个具有单独功能块来支持管理特性的应用程序。也许它是一个在线问答游戏，有一个用于添加问题及其答案的界面。自然地，你不希望所有玩家都能访问问题的答案，因此你希望使用用户名和密码来保护管理界面。

### 解决方案

虽然有几个身份验证库可以作为插件和生成器使用，但使用 Rails 进行简单的身份验证非常容易，通常不值得依赖第三方附加组件来处理身份验证带来的额外负担。快速结合一个新的用户模型和一个 `ActionController` 的 `before_filter`，你可以在几分钟内拥有一个受登录保护的操作。

为了简单起见，最好将所有敏感功能放在一个单独的控制器中。在我们的例子中，让我们假设我们有一个名为 `AdminController` 的控制器，我们希望将其所有操作都置于用户名和密码的保护之下。

第一步是创建一个模型来存储我们的身份验证信息。我们将通过生成一个 ActiveRecord 迁移来创建一个简单的表。从应用程序的根目录，我们使用 generate 脚本来创建迁移框架。

```ruby
chad> ruby script/generate migration add_user_table
```

然后我们填写迁移，如下所示：

```ruby
# Authentication/db/migrate/001_add_user_table.rb
class AddUserTable < ActiveRecord::Migration
  def self.up
    create_table :users do |t|
      t.column "username", :string
```



### 基于角色的授权

**问题**

您应用程序的不同部分应该根据用户的身份和扮演的角色，对不同的人开放访问权限。例如，您可能构建了一个在线社区食谱集，其中有一批贡献者拥有添加和编辑数据库中食谱的权限。这些用户比那些仅拥有发布评论账户的用户拥有更高的权限，但比您和您挑选的少数几位拥有网站管理权限的助手权限要低。在管理界面中，您可以授予其他用户权限，并更改整个网站的外观和感觉。

**前提条件**

- 已完成第121页的食谱31 *身份验证*

**解决方案**

在本食谱中，我们将假设您已经为应用程序设置了一个类似于第121页食谱31 *身份验证* 中描述的身份验证系统。如果您的身份验证系统与本书描述的不同，请不用担心。本质上，我们需要从它获取两样东西：会话中的某种用户标识符，以及一个代表用户对象的 ActiveRecord 模型。在本食谱中，这两者将分别是 `session[:user]`（包含用户ID作为数字）和 `User`。

我们基于角色授权方案的基本组成部分是：用户、角色和权限。一个用户扮演多个角色。每个角色赋予用户零个或多个权限。假设我们已经创建了一个 `User` 模型，我们将从生成代表角色和权限的模型开始。

```
chad> ruby script/generate model Role
chad> ruby script/generate model Right
```

接下来，我们将设置 `User`、`Role` 和 `Right` 之间的关系。

```
class User < ActiveRecord::Base
  has_and_belongs_to_many :roles
  # 为清晰起见，此处省略部分代码
end
```

## 身份验证

模式很简单。用户有一个用户名、一个哈希密码和一个盐值。正如您稍后将看到的，我们将使用盐值来生成哈希密码。然后，我们将使用迁移来生成数据库表：

```
chad> rake migrate
```

接下来，我们需要一个 ActiveRecord 模型来支持我们的新表。我们也可以生成它。

```
chad> ruby script/generate model User
```

接下来，我们将在 User 模型中添加一些身份验证特定的代码。这是 user.rb 文件：

```
Authentication/app/models/user.rb
class User < ActiveRecord::Base
  validates_uniqueness_of :username
  def password=(pass)
    salt = [Array.new(6){rand(256).chr}.join].pack("m").chomp
    self.password_salt, self.password_hash = \
      salt, Digest::SHA256.hexdigest(pass + salt)
  end
end
```

由于我们不想在数据库中存储明文密码，我们使用 Ruby 的 SHA2 库创建明文密码的哈希值用于存储。我们实际上并不存储密码本身。我们只存储一个字符串，该字符串可以*基于*明文密码可重现地生成。我们还在预哈希密码中添加了一个字符串（“盐值”），使得恶意用户通过暴力破解猜测密码变得极其困难。我们将盐值和哈希密码存储在数据库中。当我们想要验证用户身份时，我们通过用户名查找他们，然后对盐值和提供的密码进行哈希处理，看它们是否与存储的哈希值匹配。

现在我们已经有了一个支持 User 对象的数据模型，我们需要创建一个用户。这是一个简单的模型，所以我们很容易创建一个用户管理表单（可能也在我们新的 AdminController 下），甚至使用简单的脚手架。但目前，我们将只使用 Rails 控制台创建一个。

```
chad> ruby script/console
Loading development environment.
>> chad = User.create(:username => "chad")
=> #<User:0x2416350 @errors=#<ActiveRecord::Errors:0x241598c...@new_record=false>
>> chad.password = "secret"
=> "secret"
>> chad.password_hash
=> "fa56838174d3aef09623ea003cb5ee468aa1b0aa68a403bd975be84dd999e76c"
>> chad.password_salt
=> "luBKiKLa"
>> chad.save
=> true
```

现在我们有了一个可以用来登录的 User，我们可以修改 AdminController，要求在执行任何操作之前进行身份验证。我们可以使用 ActionController 中包含的 before_filter 宏来实现这一点。在 AdminController 类定义的顶部，让我们添加：

```
Authentication/app/controllers/admin_controller.rb
before_filter :check_authentication
```

```
def check_authentication
  unless session[:user]
    session[:intended_action] = action_name
    redirect_to :action => "signin_form"
  end
end
```

这告诉 Rails，在执行此控制器中的任何其他操作之前，始终执行 check_authentication() 方法。此方法检查会话对象中是否存在用户 ID。如果用户不存在（这意味着用户尚未进行身份验证），应用程序将重定向到 signin_form 操作，该操作将收集用户的用户名和密码。您很快会看到，保存 session[:intended_action] 将使我们能够跟踪用户在身份验证之前尝试执行的操作，这样在验证凭据后，我们可以将他们温和地放回预期的路径上。这对于支持书签功能尤为重要。

就代码的当前状态而言，我们面临一个问题。check_authentication() 方法会将我们重定向到 signin_form 操作，这将再次触发控制器的 before_filter，使我们陷入无限循环。为了避免无限循环，我们需要修改对 before_filter 的调用，以排除与登录相关的操作不进行身份验证检查：

```
before_filter :check_authentication, :except => [:signin_form, :signin]
```

现在我们可以访问登录表单和登录操作了。

signin_form 操作在控制器中不需要任何代码。它只需渲染一个用于收集用户凭据的 HTML 表单。我们应用程序的表单由一个简单的 eRB 视图组成：

```
<html>
  <head>
    <title>Signin for Admin Access</title>
  </head>
  <body>
    <%= start_form_tag :action => "signin" %>
      <label for="username">Username:</label>
      <%= text_field_tag "username" %><br />
      <label for="password">Password:</label>
      <%= password_field_tag "password" %><br />
      <%= submit_tag "Sign in" %>
    <%= end_form_tag %>
  </body>
</html>
```

然后，用户将其用户名和密码提交到 signin 操作，该操作会将其与我们数据库中的 User 模型进行比对：

```
def signin
  user = User.find(:first,
                    :conditions => ['username = ?', params[:username]])
  if user.blank? ||
        Digest::SHA256.hexdigest(params[:password] + user.password_salt) !=
            user.password_hash
      raise "Username or password invalid"
  end
  session[:user] = user.id
  redirect_to :action => session[:intended_action]
end
```

此操作中的 SQL 和 SHA 代码看起来不太美观，并且过多地暴露了模型的实现细节，因此我们可以将其移入 User 模型。同时，我们将添加一个验证器，确保只能使用相同的用户名创建一个 User。

```
class User < ActiveRecord::Base
  def self.authenticate(username, password)
    user = User.find(:first,
                      :conditions => ['username = ?', username])
    if user.blank? ||
        Digest::SHA256.hexdigest(password + user.password_salt) !=
            user.password_hash
        raise "Username or password invalid"
    end
    user
  end
end
```

现在我们可以简化 signin 操作，如下所示：

```
def signin
  session[:user] = User.authenticate(params[:username], params[:password]).id
  redirect_to :action => session[:intended_action]
end
```

最后，为了给这个食谱锦上添花，我们将添加从应用程序中登出的功能。signout 操作将简单地从会话中移除用户ID并重定向到应用程序的主页。完整的 AdminController 现在如下所示。

```
class AdminController < ApplicationController
  before_filter :check_authentication, :except => [:signin_form, :signin]

  def check_authentication
    unless session[:user]
      session[:intended_action] = action_name
      redirect_to :action => "signin_form"
    end
  end

  def signin
    session[:user] = User.authenticate(params[:username], params[:password]).id
    redirect_to :action => session[:intended_action]
  end

  def signout
    session[:user] = nil
    redirect_to home_url
  end

  # ...真实应用程序的操作将在此处。
end
```

请注意，home_url() 指的是您需要配置的一个假定的命名路由。请参阅第137页的食谱36 *让您的URL有意义（且美观）* 以了解如何操作。

**讨论**

通常，您希望随用户对象一起存储额外的配置文件信息。在这些情况下，可能会诱人在身份验证时将整个 User 对象存储在会话中。最好避免这样做，因为您会不可避免地发现自己在调试应用程序，奇怪为什么对用户配置文件的数据更改似乎没有生效，最后才意识到您查看的是会话中的过时数据副本。

在另一方面，有时您实际上根本不需要用户对象或模型。如果您不需要跟踪*谁*正在登录您的应用程序，有时一个简单的密码就足够了。例如，尽管一些博客系统支持多个作者并可以显示每篇文章的作者，但许多系统并非如此。对于这样的系统，只需保护发布故事的权限就足够了，为此，一个密码（甚至是硬编码的密码！）就能满足您的需求，同时为您节省时间。

> **另请参阅**

- 如果您需要更细粒度的访问控制，请参阅下一页的食谱 **32** *基于角色的授权*。

### 基于角色的授权

**问题**

您应用程序的不同部分应该根据用户的身份和扮演的角色，对不同的人开放访问权限。例如，您可能构建了一个在线社区食谱集，其中有一批贡献者拥有添加和编辑数据库中食谱的权限。这些用户比那些仅拥有发布评论账户的用户拥有更高的权限，但比您和您挑选的少数几位拥有网站管理权限的助手权限要低。在管理界面中，您可以授予其他用户权限，并更改整个网站的外观和感觉。

**前提条件**

- 已完成第121页的食谱31 *身份验证*

**解决方案**

在本食谱中，我们将假设您已经为应用程序设置了一个类似于第121页食谱31 *身份验证* 中描述的身份验证系统。如果您的身份验证系统与本书描述的不同，请不用担心。本质上，我们需要从它获取两样东西：会话中的某种用户标识符，以及一个代表用户对象的 ActiveRecord 模型。在本食谱中，这两者将分别是 `session[:user]`（包含用户ID作为数字）和 `User`。

我们基于角色授权方案的基本组成部分是：用户、角色和权限。一个用户扮演多个角色。每个角色赋予用户零个或多个权限。假设我们已经创建了一个 `User` 模型，我们将从生成代表角色和权限的模型开始。

```
chad> ruby script/generate model Role
chad> ruby script/generate model Right
```

接下来，我们将设置 `User`、`Role` 和 `Right` 之间的关系。

```
class User < ActiveRecord::Base
  has_and_belongs_to_many :roles
  # 为清晰起见，此处省略部分代码
end
```



class Role < ActiveRecord::Base
  has_and_belongs_to_many :users
  has_and_belongs_to_many :rights
end

class Right < ActiveRecord::Base
  has_and_belongs_to_many :roles
end

到目前为止一切都很正常。用户拥有角色，角色赋予他们相应的权限。现在，我们将通过生成支持性的数据库表，更具体地了解角色和权限的样貌。

chad> ruby script/generate migration add_roles_and_rights_tables

然后我们将编辑生成的迁移文件，使最终的代码如下所示：

class AddRolesAndRightsTables < ActiveRecord::Migration
  def self.up
    create_table :roles_users, :id => false do |t|
      t.column "role_id", :integer
      t.column "user_id", :integer
    end

    create_table :roles do |t|
      t.column "name", :string
    end

    create_table :roles_rights, :id => false do |t|
      t.column "role_id", :integer
      t.column "right_id", :integer
    end

    create_table :rights do |t|
      t.column "name", :string
      t.column "controller", :string
      t.column "action", :string
    end
  end

  def self.down
    drop_table :roles_users
    drop_table :roles
    drop_table :rights
    drop_table :roles_rights
  end
end

`roles_users` 和 `roles_rights` 表的定义设置了 `:id => false`，以告诉 Rails 它们是查找表，不需要生成 `id` 字段。`roles` 表仅作为用户和他们权限之间的链接，因此它除了隐式生成的 `id` 字段和 `name` 字段外，没有其他内容。

我们授权方案数据模型中最值得注意的部分是 `rights` 表。一个*权限*表示用户可以*执行*的操作，而在 Rails 的世界里，操作是通过控制器及其动作来*执行*的。因此，对于我们的模型，我们将根据实现权限所授予用户操作的控制器和动作来表达权限。以在线食谱书为例，你可能会创建一个名为*创建食谱*的权限，将控制器设置为 "recipe"，动作设置为 "create"。然后，该权限将被授予应该有权创建食谱的一个或多个角色。例如，我们可能有一些扮演"作者"角色的用户。稍后我们将看到一些更具体的例子。

在使用迁移创建数据库表之后，我们已准备好将这个新模型付诸实践。这意味着设置我们的控制器，仅允许用户访问他们被授予访问权限的动作。与认证方案（参见 Recipe 31, *认证*, 第 121 页）一样，我们将使用 `ActionController::Base` 的 `before_filter` 方法来实现这一点。结合认证和授权代码，我们的 `ApplicationController` 将如下所示。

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
    user = User.find(session[:user])
    unless user.roles.detect{|role|
      role.rights.detect{|right|
        right.action == action_name && right.controller == controller_name
      }
    }
      flash[:notice] = "您无权查看所请求的页面"
      request.env["HTTP_REFERER"] ? (redirect_to :back) : (redirect_to home_url)
    end
  end
end

新方法 `check_authorization()` 从会话中获取 `User`，并在用户的角色中搜索与当前控制器和动作名称匹配的 `Right`。如果未找到匹配的 `Right`，则会将消息放入 flash 中，并将浏览器重定向到其来源页面（如果有）或应用程序的不受保护的主页（参见 Recipe 36, *使您的 URL 有意义（且美观）*, 第 137 页）。我们可以通过用类似以下的片段装饰应用程序的标准布局来显示这些错误消息。

<% if flash[:notice] %>
  <div class="errors">
    <%= flash[:notice] %>
  </div>
<% end %>

class HomeController < ApplicationController
  skip_before_filter :check_authentication, :check_authorization
  def index
    render :text => "一个不需要登录或任何权限的页面"
  end
end

请注意，我们的过滤器方法在失败时返回 `false`。这对于阻止在过滤器链中进行额外处理是必要的。例如，如果我们省略了在 `check_authentication()` 中调用 `return false`，即使会话中未找到用户，也会执行 `check_authorization()`，从而导致无意义的错误。

最后，设置好所有这些过滤器，我们就可以尝试新的授权方案了！到目前为止，我们尚未向系统添加任何`角色`或`权限`，因此我们曾经无所不能的用户现在除了应用程序的主页和登录表单外，将无法访问任何内容。对于实际的应用程序，您需要构建一个管理界面来管理`权限`和`角色`。对于我们的小食谱应用程序，我们将手动添加它们。

chad> ruby script/console
Loading development environment.
>> user = User.find_by_username("chad")
=> #<User:0x230ed5c @attributes={"username"=>"chad", "id"=>"5", "password"=>"2034f6e32958647fdff75d265b455ebf"}>
>> role = Role.create :name => "食谱作者"
=> #<Role:0x230bc88 @errors=#<ActiveRecord::Errors:0x230903c @errors={},
    @base=#<Role:0x230bc88 ...>, @new_record=false,
    @new_record_before_save=false,
    @attributes={"name"=>"食谱作者", "id"=>2}>
>> user.roles << role
=> [#<Role:0x230bc88 @errors=#<ActiveRecord::Errors:0x230903c @errors={},
    @base=#<Role:0x230bc88 ...>, @new_record=false,
    @new_record_before_save=false,
    @attributes={"name"=>"食谱作者", "id"=>2}>>]
>> user.save
=> true
>> right = Right.create :name => "创建食谱",
                      :controller => "recipe", :action => "create"
=> #<Right:0x22f53ac @errors=#<ActiveRecord::Errors:0x22f1d88 @errors={},
    @base=#<Right:0x22f53ac ...>, @new_record=false,
    @new_record_before_save=false, @attributes={"name"=>"创建食谱",
    "action"=>"create", "id"=>2, "controller"=>"recipe"}>
>> role.rights << right
=> [#<Right:0x22f53ac @errors=#<ActiveRecord::Errors:0x22f1d88 @errors={},
    @base=#<Right:0x22f53ac ...>, @new_record=false,
    @new_record_before_save=false, @attributes={"name"=>"创建食谱",
    "action"=>"create", "id"=>2, "controller"=>"recipe"}>>]
>> role.save
=> true

我们创建了一个名为*食谱作者*的角色，并将其分配给名为 *chad* 的用户。然后，我们创建了一个名为*创建食谱*的权限，并将其添加到我们刚创建的角色的权限列表中。由于*创建食谱*权限授予了对 recipe 控制器的 create 动作的访问权限，用户 *chad* 现在将能够访问该动作。

> **讨论**

这里我们提供了一个简单的起点，您可以在此基础上构建更复杂的授权方案。将权限基于控制器和动作不允许您，例如，保护对数据库中特定模型实例的访问。对于更复杂的需求，这个方案将提供一个坚实的构建基础，或者您可以探索第三方选项，例如 Bruce Perens 的 ModelSecurity，<sup>6</sup> 它将授权提升到极其精细的粒度级别，允许您在 ActiveRecord 模型的各个操作上设置权限。

<sup>6</sup> http://perens.com/FreeSoftware/ModelSecurity/

### 提示与技巧

## Recipe 33: 使用 Post-back 动作清理控制器

感谢 Marcel Molina, Jr. 提供了此方案中使用的代码示例。

当您开始学习 Rails 时，您是从每个请求一个动作的范式开始的。对于每一次点击或表单提交，在某个地方的控制器中都有一个动作在等待响应。

但有时，每个请求一个动作的惯例是不必要的，并且会导致代码不如应有的清晰。

例如，当您编写代码来编辑或创建 ActiveRecord 模型的新实例时，会有针对表单和表单提交的请求。这可能导致四个单独的动作：新对象表单、新对象创建、编辑对象表单和更新对象。您最终会得到一堆名称模糊的动作，如 `edit()`、`create()`、`new()` 和 `update()`，当您以后必须回顾这些代码时，会感到困惑。

事实证明，所有这些请求都可以由单个动作处理：

def edit
  @recipe = Recipe.find_by_id(params[:id]) || Recipe.new
  if request.post?
    @recipe.attributes = params[:recipe]
    redirect_to :main_url and return if @recipe.save
  end
end

简洁且 DRY。

专为 Hilario Vega Coronel 准备



## 关注会话过期时间

致谢

感谢 Dave Thomas 提供此技巧的思路和实现。

问题

你的应用程序在一段不活动时间后会明确终止会话（你懂的——比如某些网上银行应用），你希望能帮助用户跟踪在应用程序将他们登出之前还有多少时间。

前置条件

- Rails 1.1 或更高版本（参见技巧 50，*紧跟（Rails 开发的）前沿*，第 197 页）。

解决方案

通过结合使用 `after_filter()`、`periodically_call_remote()` 调用和一个 RJS 模板，我们可以快速打造出一个不错的效果。以下是一个 `BankAccountController` 的关键部分，它在用户十分钟不活动后会终止会话：

```ruby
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

在我们应用程序的所有请求之前，我们都会调用 `update_activity_time()` 过滤器。此过滤器根据用户在应用程序中最后一次活动的时间，设置用户会话的过期时间。

我们不会对 `session_expiry()` 操作运行 `update_activity_time()` 过滤器。查看此控制器的一个示例视图就能明白原因：

```erb
KeepAnEyeOnYourSessionExpiry/app/views/bank_account/index.rhtml
<html>
<head>
    <%= javascript_include_tag :defaults %>
</head>
<body>
    <div id='header'></div>
    <%= periodically_call_remote :url => {
                                :action => 'session_expiry'},
                                :update => 'header' %>
    <div id='body'>Here's where your application's real functionality goes.</div>
</body>
```

使用 `periodically_call_remote()`，我们调用 `session_expiry()` 操作（每 10 秒一次——这是默认值），并将操作的内容放入名为 `header` 的初始为空的 `<div>` 标签中。如果会话尚未到期，`session_expiry()` 操作会渲染其视图：

```erb
KeepAnEyeOnYourSessionExpiry/app/views/bank_account/session_expiry.rhtml
<% if @time_left < 1.minute %>
<span style='color: red; font-weight: bold'>
    Your session will expire in <%= @time_left %> seconds
</span>
<% end %>
```

如果会话预定在一分钟内到期，`session_expiry()` 的视图将以加粗的红色字体显示警告，当然，这每 10 秒会更新一次。

如果会话即将超时，`session_expiry()` 将重置会话并调用一个 RJS 模板（参见技巧 6，用一个 Ajax 请求更新多个页面元素，第 32 页），该模板会将浏览器重定向到应用程序的登录 URL：

```rjs
KeepAnEyeOnYourSessionExpiry/app/views/signin/redirect.rjs
page << "window.location = '#{signin_url}' ;"
```

为什么我们没有在 `session_expiry()` 中使用 `redirect_to()` 来处理重定向？为什么求助于 JavaScript？当浏览器通过 Ajax 请求接收到 302 HTTP 响应码时，它们不会执行完整的重定向。所以，我们稍微取巧，使用 RJS 来生成客户端重定向。

## 技巧与诀窍 技巧 35

## 从你的操作中渲染逗号分隔值

感谢 Mike Clark 对此技巧的启发。

有时，实现报表需求最简单、最令人满意（对你*和*你的用户而言）的方式，就是以用户可以导入到他们喜欢的报表和分析工具中的格式来提供应用程序的数据。这种格式最常见的就是 CSV，即逗号分隔值。

以下是如何从 Rails 生成 CSV。

假设你有一个跟踪产品订单的 Order 模型。这里是一个简单的控制器，可以将你的订单导出到一个 CSV 文件：

```ruby
RenderCSV/app/controllers/export_controller.rb
class ExportController < ApplicationController
  def orders
    content_type = if request.user_agent =~ /windows/i
                     'application/vnd.ms-excel'
                   else
                     'text/csv'
                   end

    CSV::Writer.generate(output = "") do |csv|
      Order.find(:all).each do |order|
        csv << [order.id, order.price, order.purchaser, order.created_at]
      end
    end

    send_data(output,
              :type => content_type,
              :filename => "orders.csv")
  end
end
```

`orders()` 的第一行是一个有趣的技巧。如果浏览器的 `USER_AGENT` 包含字符串 "windows"，我们将响应的内容类型设置为一种类型，如果安装了 Microsoft Excel，它会自动弹出。否则，内容类型设置为标准的 `"text/csv"`。

此操作渲染的内容大致如下：

```
1,123.22,Kilgore Trout,Sun Apr 02 17:14:58 MDT 2006
2,44.12,John Barth,Sun Apr 02 17:14:58 MDT 2006
3,42.44,Josef K,Sun Apr 02 17:14:58 MDT 2006
```

这里我们使用了 Ruby CSV 库最基本的用法。如果你需要更可定制的输出，请查阅 CSV 库的文档。

## 使你的 URL 有意义（且美观）

你希望你的 URL 有意义且易于记忆。如今流行的“Web 2.0”应用程序，如 Flickr 和 del.icio.us，已经摒弃了过去那些丑陋、晦涩难懂、由 Active Server Page 生成的 URL，转而采用用户可以理解的、干净、简短的 URL。例如，在 del.icio.us 上，标记为“rails”的流行书签可以通过 http://del.icio.us/popular/rails 访问。2006 年 3 月在 Flickr 上发布的最有趣的照片可以通过 http://flickr.com/explore/interesting/2006/03/ 访问。

你如何在你的应用程序中支持这种风格的 URL，而无需将代码复制到多个控制器和视图中？你如何干净地将应用程序 URL 的组件转换为驱动应用程序业务逻辑的参数？

ActionController 自带一个名为 Routes 的强大框架。Routes 使你能够将传入的 URL 映射到特定的控制器、操作甚至参数。与 Apache 的 `mod_rewrite` 插件等技术不同，ActionController 的路由是用纯 Ruby 编写的。

路由在应用程序根目录的 `config/routes.rb` 文件中声明。当你生成一个新应用程序时，会为你创建一组默认的路由。以下是 Rails 1.0 版本的默认 `routes.rb`（为简洁起见，已移除注释）。

```ruby
MeaningfulURLs/config/routes.rb
ActionController::Routing::Routes.draw do |map|
  map.connect ':controller/service.wsdl', :action => 'wsdl'
  map.connect ':controller/:action/:id'
end
```

路由通过 `connect()` 方法创建。`connect()` 的第一个参数是传入的要匹配的路径。第二个参数是可选的附加参数哈希。默认 `routes.rb` 文件中的第一条路由是为了支持 Web 服务描述语言 URL。第一个参数中的 `:controller` 部分是特殊的。任何以冒号开头的路径组件都被解释为变量。毫不奇怪，`:controller` 是控制器应该放置的变量。有了这个路由，对“/photos/service.wsdl”的传入请求将被转换为对 `PhotosController` 类中 `wsdl()` 操作的调用。

我们默认 `routes.rb` 文件中的第二条（也是最后一条）路由，对于任何做过 Rails 开发的人来说应该都很熟悉。它是 Rails URL 约定的核心，支持诸如“/photos/show/905”这样的 URL，它将调用 `PhotosController` 类上的 `show()` 操作，并将 `:id` 参数设置为“905”。

现在我们知道路由放在哪里以及它们大概是什么样子，让我们来创建一些自己的路由。假设我们正在开发一个允许用户发布和分享烹饪食谱的网站。我们有一个名为 `RecipesController` 的控制器，它包含了应用程序的大部分逻辑。`RecipesController` 有一个 `list()` 操作，可以根据各种条件（如食谱作者）搜索和显示食谱列表。此控制器及其关联的视图足够通用，可用于应用程序中任何可能需要食谱列表的部分。

让我们从创建一个路由开始，让用户能够显示由特定作者创建的所有食谱。由于整个网站围绕食谱展开，在 URL 中包含“recipes”这个词将是多余的。我们希望支持一个看起来像这样的 URL（假设应用程序安装在 railsrecipes.com 上）：“http://railsrecipes.com/chad”。访问此 URL 应该显示由用户“chad”撰写的所有食谱列表。

为了学习目的，我们将在 `list()` 操作中放入一个临时版本，它只会对任何提供的参数执行 `raise()`，导致应用程序失败并在 Web 浏览器中显示这些参数。我们不会深入搜索的细节，因为一旦你知道如何获取参数，搜索就没什么新意了。控制器应该如下所示：

```ruby
class RecipesController < ApplicationController
  def list
    raise params.inspect
  end
end
```



# 36. 让你的URL有意义（且美观）

现在我们可以创建路由了。打开你的 `config/routes.rb` 文件，在其他所有路由定义之后添加以下行：

```
map.connect ':user', :controller => 'recipes',
            :action => 'list',
            :filter => 'user'
```

假设你的本地服务器在默认端口3000上运行，你现在应该能够访问 http://localhost:3000/chad。你应该会看到一个标题为 "RuntimeError in Recipes#list" 的错误页面。这是个好现象。这意味着你的请求被正确路由到了刚刚创建的 `list()` 动作。在标题下方，你应该能看到请求参数的转储信息。这个转储信息会包含三对数据：user参数、action（动作）以及controller（控制器）。

很好。那么，如果我们想进一步缩小搜索范围，只查看由指定用户创建 *并且* 被标记为"开胃菜"的食谱呢？有多种方法可以实现，其中一种是修改之前的路由声明，使其变成这样：

```
map.connect ':user/:tag', :controller => 'recipes',
             :action => 'list',
             :filter => 'user',
             :tag => ''
```

例如，这个路由会匹配 http://localhost:3000/chad/appetizer，同时填充 `:user` 和 `:tag` 参数。如果未提供tag参数，路由仍然会匹配，`:tag` 参数的默认值将是一个空字符串。默认参数值可以设置为任何Ruby表达式，所以如果我们希望所有搜索都默认使用"南印度风味"，我们可以将最后一个选项替换为 `:tag => 'south indian'`。

现在，让我们创建一个匹配 http://localhost:3000/popular 并显示网站排名靠前的食谱的路由。我们还会像之前的例子一样，提供可选添加标签的功能。我们可以通过向 `routes.rb` 添加以下内容来实现：

```
map.connect 'popular/:tag', :controller => 'recipes',
             :action => 'list',
             :tag => '',
             :filter => 'popular'
```

这里有两点值得注意。首先，你会注意到，如果你将这个规则放在 `routes.rb` 中现有路由的 *下方*，填充的参数会是错误的。为什么呢？因为路由引擎按文件中出现的顺序处理路由，而"popular"这个词与用户名没有什么区别。结果就是，我们之前的路由会匹配，"popular"会被放入user参数中。

这个例子第二个有趣的地方是，它展示了字符串字面量作为路由一部分的用法。事实上，路由可以完全由字面量组成，就像下面这个刻意构造的例子：

```
map.connect 'uta/tumba/chennaagide', :controller => 'recipes',
                                          :action => 'list',
                                          :filter => 'popular',
                                          :tag => 'south indian'
```

这个静态URL，http://localhost:3000/uta/tumba/chennaagide，将始终返回热门的南印度风味食谱列表。

最后，让我们提供对查看特定日期添加的食谱的支持，默认为当天日期。将此路由放在用户路由的 *前面*：

```
map.connect 'daily/:month/:day/:year',
            :controller => 'recipes',
            :action => 'list',
            :filter => 'daily',
            :month => Time.now.month,
            :day => Time.now.day,
            :year => Time.now.year,
            :requirements => {
              :year => /\d+/,
              :day => /\d+/,
              :month => /\d+/
            }
```

这是一个比较复杂的路由。它接受形如这样的URL：http://localhost:3000/daily/09/06/1997，并填充 :month、:day 和 :year 参数。如果URL中省略了年份，它将默认为当前年份。日期和月份也是如此。通过 `connect()` 调用的 `:requirements` 选项，我们还指定了年、日、月必须是数字，此路由才会匹配。

最后，路由附带一个我们不应该遗漏的强大功能：命名路由。你不需要在路由定义中调用 `connect()`，而是可以在 `map` 对象上调用一个不存在的方法，像这样：

```
map.popular 'popular/:tag', :controller => 'recipes',
                                :action => 'list',
                                :tag => '',
                                :filter => 'popular'
```

设置好这个之后，从你的控制器、视图、功能测试和集成测试中，你都可以使用自动生成的方法 `popular_url()` 来为这个路由构建URL。你甚至可以通过向生成的方法传递一个 `Hash` 来提供参数，像这样：

```
popular_url(:tag => 'south indian')
```

这不仅节省了输入，还让你的应用程序不那么脆弱。如果因为某些原因，你必须更改控制器或动作的名称，使用命名路由的话，你只需要更改一个地方对该控制器或动作的 *引用* 即可。

# 技巧与诀窍

## 配方37：快速搭建认证模块

本配方由Rails核心团队成员马塞尔·莫利纳（Marcel Molina, Jr.）撰写。

你知道你的Rails应用程序最终会包含认证功能。首先专注于最重要的事情。认证是一个需求，但它很少是应用程序的 *核心*。

将你的认证逻辑包装在一个名为 `logged_in?()` 的方法中。始终使用此方法来确定用户是否已认证。当你开始开发项目时，在你的 `ApplicationController` 中为 `logged_in?()` 添加一个桩实现，它只是包装 `local_request?()`。这意味着只要你从本地计算机访问应用程序，你将始终看起来已登录。

```
def logged_in?
  local_request?
end
helper_method :logged_in?
```

然后，你就可以在应用程序中按照预期使用 `logged_in?()` 方法，而无需担心实现细节。未被定义为本地的请求将被视为未认证请求。

之后，当你准备实现实际的认证方案时，只需将 `local_request?()` 替换为真正的认证代码即可。

如果你不仅需要检查某人是否已认证，还需要访问他们的用户资料，你可以使用类似下面的方法：

```
def current_user
  Struct.new("User", :name, :password).new("chad", "secret")
end
```

然后你可以在整个应用程序中使用 `current_user()` 方法，并在准备好时替换其实现。

## 配方38：将会话转换为ActiveRecord

默认情况下，为便于开发，Rails将它的会话以序列化的Ruby对象形式存储在文件系统上。这对开发者在单台计算机上运行没问题，但在生产环境中扩展性不佳。一个更快且更易维护的解决方案是使用ActiveRecord将会话存储在数据库中。

配置这样的事情听起来可能很困难，但它实际上是你在Rails中遇到的最简单易行的任务之一。只需要一分钟：

1.  默认的 `config/environment.rb` 文件附带了将会话存储在数据库中的必要配置，但默认是注释掉的。找到该文件中的以下行并取消注释：

    ```
    config.action_controller.session_store = :active_record_store
    ```

2.  现在我们需要创建存储会话数据的表。使用包含的Rake任务来生成一个ActiveRecord迁移以创建该表：Rails 1.1使用 `rake db:sessions:create`，1.0版本使用 `rake create_sessions_table`。

3.  运行迁移：`rake migrate`

4.  重启你的服务器。

现在你可以访问应用程序中任何启用会话的动作，执行以下SQL语句，你应该能看到一行新的记录：

```sql
select * from sessions;
```

## 配方39：编写能生成代码的代码

### 问题

你注意到应用程序中存在重复的模式。你在不同的控制器中反复编写本质上相同的动作。

看到像 `inplace_editor_for()` 和 `auto_complete_for()` 这样的Rails辅助方法的声明式风格，你希望你的代码也能如此简洁地表达。

Rails是如何实现这些为你编写动作的所谓"宏"的？

### 解决方案

Ruby是一门极其动态的语言。我们每天都接触它的动态类型系统，但它的动态性不止于此。

像之前的Lisp和Smalltalk一样，Ruby允许程序员轻松编写在运行时生成和加载代码的代码。这是一个非常深入的话题，我们在此不打算深入探讨。相反，我们将专注于实现自己的ActionController宏所需的细节。

假设我们有一个复杂的大型领域模型应用程序，我们需要许多动作来实现简单的搜索功能。你已经标准化了整个应用程序中此搜索的外观和感觉，以便用户获得一致的界面。事实上，你已经将外观和感觉做得如此一致，以至于你可以为所有搜索动作重用相同的视图。

其中一个动作的典型实例可能如下所示。这个动作用于在联系人数据库中搜索联系人：

## 讨论

处理代码复用有很多方法。最普遍的两种方法是生成代码或创建运行时框架。本配方将这两者结合起来。我们在运行时生成代码。



这种运行时代码生成技术非常强大，但也需要付出相应代价。要创建如此强大的抽象，有时需要编写极其复杂的代码，并运用Ruby最前沿的特性。在开发过程中，调试生成的代码可能会变得异常困难。

不过，只要运用得当，生成的代码能创造出富有表现力且高效的工作环境。这需要权衡利弊，务必谨慎决策。

> **延伸阅读**

若以这种方式创建可复用组件，可考虑将其封装为插件。更多详情请参见Rick Olson在第**209**页的配方**52**《创建自定义Rails插件》中的案例。

不妨尝试一个实验：看看本配方中的知识有多少能应用于为`ActiveRecord`模型创建宏。你会惊讶地发现自己已经能实现如此多的功能！

## 用Rails管理静态站点

在Rails中沉浸足够长时间后，我发现自己已习惯其布局机制，在进行静态站点开发时甚至会强烈怀念它。诚然，市面上有专门面向静态站点的构建系统。但我惯用Ruby和Rails，实在不愿在静态站点场景中再学习另一套系统。

鉴于Rails具备简洁稳健的缓存机制，我们完全可以将其作为静态站点管理工具。只需在控制器下创建一个存放静态内容的目录（我将其命名为"pages"），并在控制器类定义中添加以下代码：

```ruby
after_filter { |c| c.cache_page }
```

该配置会让控制器缓存每次访问的页面。当通过浏览器访问页面时，Rails会创建静态缓存版本，后续请求将由Web服务器直接提供该缓存文件。

生成的页面会包含所有应用的布局，甚至是视图中渲染的局部模板。这是实现静态内容组件化的绝佳方式。例如，若网站多处显示相同的联系人列表，可创建包含该信息的局部视图，并在需要的地方进行渲染。

需注意：若将此方法用于需要身份验证的页面，缓存的将是首位用户访问时的版本。若页面包含敏感账户信息，*所有*访问该网站的用户都将看到该用户的信息。此技术仅适用于对所有用户内容相同的页面！

# 第四部分

## 测试配方

## 配方41

### 创建动态测试夹具

### 问题

Rails框架通过内置夹具文件管理测试数据的功能，为开发者提供了极大便利。这些文件可以是逗号分隔的文本文件，更常见的是YAML文件。在测试运行前，夹具中预设的样本数据会被加载，为测试提供数据对象，确保代码按预期运行。

虽然Rails让测试工作变得简单许多，但在开发大型复杂领域应用时，创建夹具数据可能变得异常繁琐。你需要准备涵盖常规使用场景和边缘情况的样本数据，而创建这些数据——尤其是当多数属性与当前测试无关时——既耗时又费力。

Rails开发本应充满乐趣！如何才能摆脱创建大量测试夹具的枯燥工作呢？

### 解决方案

Rails处理夹具文件时有个常被忽视的特性：在将文件传入YAML解析器前，会先通过ERb处理。ERb与我们的.rhtml模板使用相同的模板引擎，它允许在静态文本中嵌入任意Ruby表达式。

当应用于YAML测试夹具时，这种方法能发挥惊人威力。请看以下示例：该夹具数据来自用于测试留言板应用帖子的大型文件。应用中的Post可以是对现有Post的回复，通过parent_id字段指定。想象一下，若需创建数十个此类帖子来测试各种边界条件，你会多么厌倦（且可能犯下多少错误）。

```yaml
DynamicTestFixture/test/fixtures/posts.yml

first_post:
  id: 1
  title: First post!
  body: I got the first post! I rule!
  created_at: 2006-01-29 20:03:56
  updated_at: 2006-01-29 21:00:00
  user_id: 1

reply_to_first_post:
  id: 2
  title: Very insightful
  body: It's people like you that make participation in this message board worthwhile. Thank you.
  parent_id: 1
  created_at: 2006-01-30 08:03:56
  created_at: 2006-01-30 08:03:56
  user_id: 2

third_level_nested_child_post:
  id: 3
  title: This post is buried deep in the comments
  body: The content isn't really important. We just want to test the application's threading logic.
  created_at: 2006-01-30 08:03:56
  created_at: 2006-01-30 08:03:56
  parent_id: 2
  user_id: 1
```

当我将数据录入posts.yml文件时，输入到第三条记录时已感到厌倦，开始不假思索地复制粘贴。例如，第三条记录在我们虚构的应用中，用于测试嵌套评论的示例数据。我们可能需要显示帖子回复的嵌套子评论总数，以概览该讨论区域的活跃程度。

若是这种情况，第三个夹具中唯一有意义的字段就是parent_id。它将该帖子与根帖子的子节点关联。我不在乎帖子的标题、内容或发布者。我只需要存在一个帖子并被计数。

由于夹具会通过ERb预处理，我们可以使用嵌入式Ruby代码生成测试数据。假设我们需要测试多于三个帖子的场景，让我们生成一组随机分布在现有线程下的帖子。

```erb
DynamicTestFixture/test/fixtures/posts.yml

<% 1.upto(50) do |number| %>
child_post_<%= number %>:
  id: <%= number + 3 %>
  title: This is auto-generated reply number <%= number %>
  body: We're on number <%= number %>
  created_at: 2006-01-30 08:03:56
  created_at: 2006-01-30 08:03:56
  <%# Randomly choose a parent from a post we've already generated -%>
  parent_id: <%= rand(number - 1) + 1 %>
  user_id: <%= rand(5) + 1 %>
<% end %>
```

现在加载夹具，会发现数据库中已有53个Post记录。

```bash
chad> rake load_fixtures
(in /Users/chad/src/FR_RR/Book/code/DynamicTestFixtures)
chad> ruby script/runner 'puts Post.count'
53
chad> ruby -rpp script/runner 'pp Post.find(53)'
#<Post:0x23311e0
 @attributes=
  {"updated_at"=>nil,
   "body"=>"We're on number 50",
   "title"=>"This is auto-generated reply number 50",
   "id"=>"53",
   "user_id"=>"4",
   "parent_id"=>"36",
   "created_at"=>"2006-01-30 08:03:56"}>
```

太棒了！如果想让日期更智能呢？例如，我们可能希望测试帖子更新时，它会重新排序至列表顶部，如同新帖一样显示。当然，我们可以通过复制粘贴日期再手动修改来实现，但谁愿意这样浪费时间呢？借助辅助方法，我们可以节省时间、减少痛苦，并可能避免人为错误。

具体实现如下：

```erb
DynamicTestFixtures/test/fixtures/posts.yml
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
  title: Pizza
  body: Last night I had pizza.  I really liked that story from AWDWR. :)
  created_at: <%= last_week %>
  updated_at: <%= last_week %>
  user_id: 1

post_created_in_future_should_not_display:
  id: 61
  title: Prognostication
  body: I predict that this post will show up next week.
  created_at: <%= next_week %>
  updated_at: <%= next_week %>
  user_id: 1

updated_post_displays_based_on_updated_time:
  id: 62
  title: This should show up as posted today.
  body: blah blah blah
  created_at: <%= last_week %>
  updated_at: <%= today %>
  user_id: 2
```

这种方法不仅节省时间、降低错误率，而且更易于阅读。"下周"这样的表述比硬编码日期具有更丰富的语义价值，它不仅说明了数据的*内容*，还揭示了数据设置的*原因*。其他与日期相关的方法名也能传递数值的重要性（或*无关性*），例如`month_end_closing_date()`或`random_date_last_year()`。当然，我们无需止步于日期处理。既然使用ERb就意味着使用Ruby，任何Ruby能实现的功能在这些夹具中都能实现。

你可能注意到使用了如`1.week.ago()`这类方法。这些并非Ruby内置功能，将`Time`对象格式化用于数据库也不是Ruby的原生特性。这些方法来自Rails框架。由于夹具在Rails应用上下文中加载，所有模型类、辅助库和Rails框架本身都可供使用。

## 讨论

虽然可以用ERb在运行时生成夹具，但有时预先生成更简便。若只需少量变化不大的静态数据，可以编写脚本创建静态YAML夹具，然后像往常一样提交并管理。

另一种快速生成测试数据的方法是使用脚手架生成器。



## 42. 从实时数据中提取测试夹具

**致谢**

感谢 Rails 核心开发人员 Jeremy Kemper (bitsweat) 提供的本配方所基于的代码。

**问题**

你希望利用 Rails 中的单元测试功能，但你的数据模型很复杂，手动创建所有这些夹具听起来是件很麻烦的事。你的应用已经实现了足够多的功能，能够通过应用本身的界面（比纯文本 YAML 文件好得多的界面）来填充数据库。现在你有了一套丰富的数据，非常适合用于单元测试。如何从这些现有数据中创建夹具呢？

**解决方案**

ActiveRecord 为我们提供了从现有数据生成夹具所需的所有要素。基本步骤如下：

-   建立与数据库的连接。
-   查询数据库，获取其所有表的名称。
-   对于每个表，查询其所有数据并将其转换为 YAML 格式。
-   为每行数据生成一个唯一名称。
-   将结果写入以表名命名的文件。

让我们用一个简单的数据库模型来演示。我们将创建一个模型来表示人员及其所属的俱乐部。首先，我们创建模型。我们通常会先创建表定义，但这次我们将使用模型在迁移过程中创建示例数据。

```ruby
class Person < ActiveRecord::Base
  has_and_belongs_to_many :clubs
end
```

```ruby
class Club < ActiveRecord::Base
  has_and_belongs_to_many :people
end
```

人员可以属于多个俱乐部，俱乐部也可以有很多成员。为了演示，我们将在迁移文件中生成一些示例数据。在现实世界中，我们可能会设置一组简单的脚手架用于数据输入，这样就能轻松创建更多示例数据。ActiveRecord 迁移文件应如下所示。

```ruby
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

运行完这个迁移后，我们的数据库中应该有两个俱乐部和三个人员对象。现在让我们启动 Rails 控制台，朝着从这些数据创建夹具这个最终目标迈出几步。

```ruby
>> ruby script/console
Loading development environment.
>> ActiveRecord::Base.establish_connection
=> #<ActiveRecord::Base::ConnectionSpecification:0x233cd38 @config...
>> ActiveRecord::Base.connection.tables
=> ["clubs", "clubs_people", "people", "schema_info"]
```

根据本配方开头列出的步骤，我们已经完成了近一半！但列表中有一个表是我们不想为其创建夹具的。特殊的 `schema_info` 表由 ActiveRecord 用于管理迁移，所以我们不想为它创建夹具。记住这一点，让我们继续检查清单。我们需要查询每个表的所有数据，并将每一行转换为 YAML 格式。我们先从一个表开始。

```ruby
>> ActiveRecord::Base.connection.select_all("select * from people")
=> [{"name"=>"Chad", "id"=>"1"}, {"name"=>"Kelly", "id"=>"2"},
    {"name"=>"James", "id"=>"3"}]
```

ActiveRecord 连接适配器的 `select_all()` 方法返回一个 Hash 对象的数组，每个 Hash 包含对应行的列名和值的键/值对。并非巧合，将这些 Hash 对象转换为夹具所需的 YAML 格式非常简单：

```ruby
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

我们快完成了！此时，所有困难的部分都已经处理完毕，所以将这段代码组合成一个脚本放在手边，以便需要时运行是很有意义的。由于大多数 Rails 自动化任务都使用 Rake 来处理，我们将快速创建一个 Rake 任务。你可以参考第 185 页的配方 48 "创建你自己的 Rake 任务" 来获取创建 Rake 任务的完整描述。我们将创建一个名为 `lib/tasks/extract_fixtures.rake` 的文件，并用我们探索的成果填充它。

```ruby
desc 'Create YAML test fixtures from data in an existing database.
Defaults to development database. Set RAILS_ENV to override.'

task :extract_fixtures => :environment do
  sql   = "SELECT * FROM %s"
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

现在，我们可以通过在应用程序根目录中输入 `rake extract_fixtures` 来调用此任务。该任务使用 Rails 环境，因此默认会从你的开发数据库中导出夹具。要从生产数据库中提取夹具，你需要将 `RAILS_ENV` 环境变量设置为 `"production"`。

请注意，此任务会覆盖你可能已有的任何现有夹具，因此在运行前请务必备份你的文件。

运行我们新的 Rake 任务后，夹具文件将被创建在应用程序的 `test/fixtures/` 目录下，如下所示的 `people.yml` 文件。

```yaml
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

这些夹具文件已准备好通过 `load_fixtures` Rake 任务或通过你的单元/功能测试来加载。

对于你的模型，通过自动生成的表单输入数据，然后将你的实时数据转储到夹具文件中。有关如何将数据转储到夹具中的更多信息，请参见配方 42，*从实时数据中提取测试夹具*。

> 另请参阅
* 由于夹具文件通常以 YAML 格式声明，因此透彻理解 YAML 语言可以使创建它们的过程更加愉快。YAML 规范与 YAML 本身一样，具有开放许可，可在 http://yaml.org/spec/ 下载。

## 43. 跨多个控制器进行测试

**致谢**

本配方由 Rails 核心团队成员 Jamis Buck 编写。

**问题**

你想为你的应用程序中跨越多个控制器的多步骤过程编写测试。

**所需条件**

* Rails 1.1 或更高版本（参见第 **197** 页的配方 **50**，*在 Rails 开发的前沿工作*）。

**解决方案**

集成测试是 Rails 1.1 的一项新功能，它将你的应用程序测试提升到了一个新的水平。它们是现有可用测试系列中的下一个逻辑进展：

* 单元测试非常专注于测试单个模型
* 功能测试专注于测试单个控制器及其所使用的模型之间的交互
* 集成测试是广泛的、故事级别的测试，用于验证应用程序支持的所有控制器之间的各种操作之间的交互

这使得在测试中重现会话管理和路由错误变得更加容易。如果你遇到一个由用户会话中累积的某些冗余数据触发的错误呢？用功能测试很难模拟这种情况。

例如，考虑一个虚构的金融应用程序。我们有一组描述应用程序应如何运作的 "故事"：



## 为你的辅助方法编写测试

感谢 Rails 核心团队成员 Scott Barron 提供的本篇指南灵感。

你已经将视图逻辑提取到清晰、整洁的辅助方法中。由于这些辅助方法会在整个应用程序中使用，你需要确保它们经过了充分的测试。但是，你该如何为辅助方法编写单元测试呢？

假设我们正在开发一个在线食谱书，并且拥有一个如下所示的辅助方法：

```ruby
# Methods added to this helper will be available to all templates in the application.
module ApplicationHelper
    def recipe_link(recipe)
        link_to "#{recipe.name} (#{recipe.comments.count})",
            {:controller => 'recipes',
            :action => 'show',
            :id => recipe},
            :class => "recipe-link#{recipe.comments.count > 0 ? '-with-comments' : ''}"
    end
end
```

这个辅助方法使我们能够在网站各处轻松地链接到特定食谱，并根据是否有用户评论来调整 CSS 类，而无需一遍又一遍地输入所有相同的代码。现在，我们想为这个功能编写自动化测试。

辅助方法通常无法从单元测试中访问，因此与 Rails 中的大多数功能不同，如何访问它们并不直观。首先，我们需要在 `test/unit/` 目录下创建一个 Ruby 源文件来存放测试。我们将其命名为 `recipe_link_helper_test.rb`。在这个文件中，除了通常的 Test::Unit 模板代码外，我们还将包含我们的 `ApplicationHelper` 及其依赖的 Rails 辅助方法。这是文件的开头部分，`test/unit/recipe_link_helper_test.rb`：

```ruby
require File.dirname(__FILE__) + '/../test_helper'

class RecipeLinkHelperTest < Test::Unit::TestCase
  include ActionView::Helpers::UrlHelper
  include ActionView::Helpers::TextHelper
  include ActionView::Helpers::TagHelper
  include ApplicationHelper
```

现在我们可以编写一个测试来检验我们的辅助方法。然而，集成框架最棒的部分之一是能够从你的操作中提取一个测试 DSL，使得编写这样的场景变得非常简单。最简单的方法是向测试中添加一些辅助方法。这是我们测试方法及其新辅助方法的修订版本：

```ruby
def test_signup_new_person
  go_to_login
  go_to_signup
  signup :name => "Bob",
        :user_name => "bob",
        :password => "secret"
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

现在，你可以在其他测试中重用这些操作，使你的测试非常易读且易于构建。但它还可以更简洁！利用 `ActionController::IntegrationTest` 的 `open_session()` 方法，你可以创建自己的会话实例并用自定义方法来装饰它们。将会话想象成用户与你的网站的一次互动体验。考虑这个例子：

```ruby
class StoriesTest < ActionController::IntegrationTest
  fixtures :accounts, :ledgers, :registers, :people

  def test_signup_new_person
    new_session do |bob|
      bob.goes_to_login
      bob.goes_to_signup
      bob.signs_up_with :name => "Bob",
                        :user_name => "bob",
                        :password => "secret"
    end
  end

  private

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
end
```

底部的 `new_session()` 方法只是使用 `open_session()` 创建一个新会话，并通过混入我们的 DSL 模块来装饰它。通过向 `MyTestingDSL` 模块添加更多方法，你可以构建自己的 DSL，使你的测试更丰富、更具表现力。你甚至可以在测试中使用命名路由，以确保应用程序预期的内容与测试断言的内容保持一致！例如：

```ruby
def goes_to_login
  get login_url
  ...
end
```

请注意，`new_session()` 方法实际上也会返回新会话。这意味着你可以定义一个模拟两个或更多用户同时与你的系统交互的行为的测试：

```ruby
class StoriesTest < ActionController::IntegrationTest
  fixtures :accounts, :ledgers, :registers, :people

  def test_multiple_users
    jim = new_session_as(:jim)
    bob = new_session_as(:bob)
    stacey = new_session_as(:stacey)

    jim.selects_ledger(:jims)
    jim.adds_account(:name => "checking")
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

为了进一步演示如何构建这些 DSL，让我们实现本文开头描述的三个场景中的第二个：Jim 添加一个信用卡账户。

```ruby
def test_add_new_account
    new_session_as(:jim) do |jim|
      jim.selects_ledger(:jims)
      jim.adds_account(:name => "credit card")
    end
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

带有 DSL 的集成测试不仅使你的代码更具可读性，而且让测试变得更有趣。而如果测试是有趣的，你就更有可能去做它。

> **讨论**
> 你可能注意到，单个集成测试比单个单元测试或功能测试运行得慢。这是因为它们测试的内容要多得多。上面显示的每个测试都测试了多个请求。而大多数功能测试只测试一个。此外，集成测试会贯穿整个堆栈，从调度器、经过路由、进入控制器再返回。功能测试则直接跳到控制器部分。

---

Bob 想要注册访问权限。他进入登录页面，点击“注册”链接，然后填写表单。提交表单后，系统为他创建了一个新的账本，他自动登录并进入概览页面。

Jim 是一位经验丰富的用户，他收到了一张新信用卡，并想为它设置一个新的账户。他登录后，选择要添加账户的账本，然后添加该账户。之后，他被转到该账户的账簿页面。

Stacey 是一位不满的用户。她决定取消她的账户。登录后，她进入“账户偏好设置”页面并取消了她的账户。她的所有数据都被删除，她被转到一个“很遗憾看到您离开”的页面。

从第一个场景开始，我们可能会编写如下内容。我们将在 `test/integration` 目录下创建 `stories_test.rb` 文件：

```ruby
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

    post "/signup", :name => "Bob",
                    :user_name => "bob",
                    :password => "secret"
    assert_response :redirect
    follow_redirect!
    assert_response :success
    assert_template "ledger/index"
  end
end
```

我们可以通过输入 `rake test:integration` 或直接通过 ruby 调用该文件来运行它。

代码非常直接：首先，我们获取 "/login" url 并断言响应符合预期。然后我们获取 "/signup" url，向它发送数据，并跟随重定向到账本页面。



WriteTestsForHelpers/test/unit/recipe_link_helper_test.rb

```ruby
require File.dirname(__FILE__) + '/../test_helper'
class RecipeLinkHelperTest < Test::Unit::TestCase
  include ActionView::Helpers::UrlHelper
  include ActionView::Helpers::TextHelper
  include ActionView::Helpers::TagHelper
  include ApplicationHelper
```

不幸的是，运行这个测试会导致一个关于在 `nil` 上调用 `url_for()` 的严重错误。跟随这个错误深入 Rails 源码会引出一系列补丁和错误。我将为你省去这个麻烦，提供一个你可以添加到测试中的 `setup()` 方法，它会做好充分设置以测试 helper：

```ruby
WriteTestsForHelpers/test/unit/recipe_link_helper_test.rb

def setup
  @controller = RecipesController.new
  request     = ActionController::TestRequest.new
  @controller.instance_eval { @params = {}, @request = request }
  @controller.send(:initialize_current_url)
end
```

如果你需要在整个测试中使用此功能（或更多），你可以将这个 `setup()` 方法定义在一个模块中，然后将其包含在需要它的测试中。

# 第五部分

# 大局观配方

# 使用你自己的生成器自动化开发

### 问题

你发现自己在重复创建应用程序片段的同一套步骤。也许你已经创建了一个在整个代码中持续使用的框架或模式。因此，每次创建一个新应用程序或应用程序中的一个新小部件时，你都会发现自己机械地应用这个模式。

### 解决方案

Rails 生成器。如果你使用 Rails，你肯定见过它们。你可能至少用它们来创建应用程序的初始结构、创建新的控制器和视图、添加新的模型以及生成新的迁移。当然，最臭名昭著的 Rails 生成器是脚手架生成器，它创建用于实现给定模型 CRUD 元素的代码。值得庆幸的是，Rails 开发者没有仅仅创建一次性 hack 来实现这些生成器，而是提出了一个用于模板驱动代码生成的可重用框架。

这意味着你可以轻松创建自己的生成器并安装它们，使它们在 `generate` 脚本的眼中成为一等公民。

生成器在跨多个应用程序重复一个模式或为单个应用程序中的多个元素创建类似结构时非常方便。举一个具体的例子，想象你创建了一个 Tumblelog（一种类似博客但包含许多不同类型短帖子的东西）。例如，你可能会发布图片、引言、链接或音频片段，每种帖子类型都有自己的输入表单和专门的视图。图片可能需要一个带有标题和 URL 的表单，而引言则需要正文和出处字段。对于每种类型，你还需要创建模型文件，并且你决定将专门的行为分离到每个帖子类型一个控制器是最简单的。只实现了几种帖子类型，你最终得到的结构大致如下：

- 控制器
  - link_controller.rb
  - picture_controller.rb
  - post_controller.rb
  - quote_controller.rb
- 模型
  - link.rb
  - picture.rb
  - post.rb
  - quote.rb
- 视图
  - link
    - _form.rhtml
    - _view.rhtml
  - picture
    - _form.rhtml
    - _view.rhtml
  - post
    - _form.rhtml
    - _view.rhtml
  - quote
    - _form.rhtml
    - _view.rhtml

在这个结构中，每个模型类都继承自 `Post`，以利用 Rails 的单表继承模型。所有控制器都继承自 `PostController`，以获得所有帖子类型共有的功能。为了在添加新帖子类型时能快速启动和运行，拥有包含 `Post` 所有可能字段的 `_view.rhtml` 和 `_form.rhtml` 局部模板会很方便，这样你就可以立即添加新类型的帖子，然后逐步修改视图以适合该类型。

如果你想象力丰富，你可以为你的新 Tumblelog 系统构思出无穷无尽的帖子类型列表。即使使用 Rails 内置的模型和控制器生成器，添加新的帖子类型也会很快成为负担。这是制作你自己的生成器的绝佳机会。

创建生成器的第一步是在 Rails 框架期望的位置之一设置生成器的目录结构。当调用 `script/generate` 命令时（其中 `RAILS_ROOT` 是你的应用程序根目录，`~` 是你的主目录），Rails 会在以下位置查找用户定义的生成器：

- `RAILS_ROOT/lib/generators`
- `RAILS_ROOT/vendor/generators`
- `RAILS_ROOT/vendor/plugins/任何子目录/generators`
- `~/.rails/generators`

除了这些路径，`script/generate` 命令还会查找名称以 `_generator` 结尾的已安装 Gems。

通常，`vendor` 目录用于存储第三方软件——由其他人开发的东西。并且，由于这个生成器与我们的 Tumblelog 应用程序紧密相连，我们希望将其保留在与应用程序相同的目录结构中，而不是放在我们的主目录中。因此，通过排除法，我们将在应用程序根目录下的 `lib/generators` 中创建我们的生成器。

按照惯例，生成器的布局如图 1.3 所示（在下一页）。你应该将生成器的目录命名为你希望调用生成器的名称。在本例中，生成器将被称为 `tumblepost`，并通过调用来调用：

```bash
ruby script/generate tumblepost
```

`tumblepost` 目录中的文件 `tumblepost_generator.rb` 包含我们生成器的主要逻辑。`USAGE` 文件是一个文本文件，包含在不带任何参数调用我们的生成器时将显示的使用说明。最后，`templates` 目录是我们放置源模板的地方，代码将从这些模板生成。对于我们的 Tumblelog Post 生成器，我们将为生成器应创建的每个文件创建一个模板文件。

生成器的核心是 `Manifest`，它在 `tumblepost_generator.rb` 中定义。让我们看看那个文件：

![img/dc545c5bfc29e948a366cb319937b748_176_0.png](img/dc545c5bfc29e948a366cb319937b748_176_0.png)

图 1.3：生成器的目录布局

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

Rails 附带了两个类，你可以从它们扩展你的生成器：`Rails::Generator::Base` 和 `Rails::Generator::NamedBase`。`NamedBase` 是精简版 `Base` 生成器的扩展，为处理命令行上的单个命名参数（例如，你想要创建的控制器或模型的名称）提供了许多有用的功能。除非你在生成器方面做极其简单的事情，否则你可能想使用 `NamedBase`。

生成器的主要任务是创建一个 Manifest，Rails 期望通过一个名为 `manifest()` 的方法访问它。`record()` 方法提供了一种简单的方法来创建新的 Manifest，它将其（在这种情况下作为变量 `m`）yield 给调用它的代码块。Manifest 的任务是保存关于生成器应该做什么的信息。这包括诸如复制文件、创建目录、检查命名冲突等操作。当你制作生成器时，你将一系列操作写入 Manifest，然后由 `script/generate` 命令执行。由于 Manifest 并不实际执行请求的操作，Rails 可以利用它们做有用的事情，例如使用它们作为通过 `script/destroy` 命令删除的文件列表。

我们的 Manifest 相当简单。首先，它使用 `NamedBase` 的 `class_name()` 方法检查，确保请求的类名尚未被 Ruby 或 Rails 使用。这将防止你这样做：

```
chad> ruby script/generate tumblepost File
```

一个 `FilePost` 类型在 Tumblelog 中看起来像是一个仅包含附加文件的帖子的好主意，但将类命名为 "File" 可能会导致一些意外行为，因为它与 Ruby 的核心 `File` 类重叠。`class_name` 将帮助你在这些问题发生之前捕捉到异常情况。

Manifest 接下来的部分，我们有两个 `template()` 调用，它告诉生成器使用第一个参数作为模板来生成第二个参数。按照惯例，你的模板文件应该放在一个名为 `templates` 的目录中，而生成的文件将放置在应用程序目录根目录的相对路径中。这里，我们使用 `NamedBase` 的 `file_name()` 方法为文件名生成生成对象名称的正确变体形式。因为我们使用了 `template()` 方法，源文件在写入目标之前将经过 eRB 处理。这允许我们以编程方式构建生成文件的内容。例如，我们的 `controller_template.rb` 的开头可能如下所示：

```ruby
class <%= class_name %>Controller < TumblepostController
  def new
    @thing = <%= class_name %>.new
  end
end
```

如果我们改用NamedBase的`file()`方法，生成器会从源文件到目标文件执行简单的复制操作。`file()`和`template()`方法都支持设置生成文件权限的选项，也支持自动生成文件的*shebang*行（即UNIX shell脚本开头的魔法首行，用于告知操作系统执行该脚本应使用哪个程序）。因此，对于需要设为可执行的脚本，你可能会这样编写：

```ruby
m.file "bin/source_script",
    "scripts/generated_script",
    :chmod => 0755,
    :shebang => '/some/weird/path/to/ruby'
```

这会将脚本权限设置为所有用户可读可执行，并将首行设置为：

```
#!/some/weird/path/to/ruby
```

除了这些选项外，`template()`方法还可以接受一个本地*赋值*（assigns）的哈希表，其用法类似于常规的ActionView eRB模板。例如：

```ruby
m.template "source_file.rb",
    "destination_file.rb",
    :assigns => {:name_for_class => "HelloWorld"}
```

这会将实例变量`@name_for_class`绑定到值"HelloWorld"，以便在模板文件中使用。

由于模板由eRB解析，如果我们的源文件是eRB模板，且其中包含需要在运行时由应用程序调用的动态代码片段，我们可能会遇到问题。例如，在源rhtml文件中包含`<%= flash[:notice] %>`会导致生成器在生成目标文件时替换`flash[:notice]`中的值，这显然不是我们想要的。为防止这种情况发生，rhtml模板可以使用双百分号来转义这些标签，例如`<%%= flash[:notice] %>`。这些标签将在生成的rhtml文件中被替换为单百分号形式的等价标签。

继续浏览清单（Manifest），我们会看到对`directory()`和`readme()`的调用。对`directory()`的调用告诉生成器在目标路径中创建一个具有给定相对路径的目录。在我们的例子中，我们需要在将视图模板写入各自位置之前，先为它们创建目录。`readme()`方法允许生成器创建者指定一个或多个在代码生成期间显示的文本文件。例如，如果在生成后需要手动执行一些步骤，以便在新类型的tumblelog中发布文章，我们可以显示一条消息（存储在`templates/POST_GENERATION_REMINDER`中），这条消息将在我们的生成器运行结束时显示。

现在我们的生成器已经设置好了，我们可以从应用程序的根目录调用它。如果我们想创建一种新的Post类型，允许上传音频文件，我们可以用以下命令生成该类型的结构：

```
chad> ruby script/generate tumblepost SoundClip
      create  app/controllers/sound_clip_controller.rb
      create  app/models/sound_clip.rb
      create  app/views/sound_clip
      create  app/views/sound_clip/_form.rhtml
      create  app/views/sound_clip/_view.rhtml
    readme  POST_GENERATION_REMINDER
Don't forget to customize the auto-generated views!
```

## 讨论

代码生成是一个有争议的话题。如果一个代码生成器有缺陷，它会以一种难以修复的方式传播错误。当你发现一个错误时，可能以为已经修复，但实际上只是修复了众多同类错误中的一个。在何时使用代码生成器是正确的选择，以及何时同样的事情可以用运行时框架代码更清晰地实现之间，存在一条微妙的界线。

如果生成器需要创建数据库表呢？Rails生成器支持创建ActiveRecord迁移。如果你使用`migration_template()`方法，生成器会智能地找到最新的迁移编号，并相应地命名新文件。其调用方式如下：

```ruby
m.migration_template "db/migrations/migration_template.rb", "db/migrate"
```

与`template()`不同，使用`migration_template()`时，你不需要在第二个参数中指定完整的目标文件路径，只需指定目标目录，`migration_template()`会为你创建文件名。

### 另请参阅
- 如果你安装了RubyGems，尝试运行以下命令：
    ```
    gem search -r generator
    ```
    你会看到许多已创建并作为gem部署的Rails生成器列表。这不仅是学习如何实现自己生成器的绝佳示例来源，你甚至可能发现你认为需要创建的生成器已经以某种形式存在了。安装几个试试看，它们已经为你完成了一些很棒的工作。

## 持续集成

### 问题

你和团队成员偶尔会忘记在提交代码前确保所有测试都正常运行。有时，你甚至会忘记将一个关键文件添加到版本控制中，导致应用程序的“黄金”副本无法使用。

### 所需条件
- continuous_builder插件，可通过以下命令从Rails应用根目录安装：
    ```
    chad> ruby script/plugin install continuous_builder
    + ./continuous_builder/README.txt
    + ./continuous_builder/lib/continuous_builder.rb
    + ./continuous_builder/tasks/test_build.rake
    ```
- 本指南要求你使用Subversion（http://subversion.tigris.org）版本控制系统来管理源代码。如果你需要支持其他版本控制系统，请尝试使用Damage Control（http://dev.buildpatterns.com/trac/wiki/DamageControl）

### 解决方案

Rails插件仓库中隐藏着一个迷人的小程序，它允许你监控subversion仓库，并在每次有人提交任何内容时运行应用程序的单元测试和功能测试。像这样的持续集成系统并不新鲜，但就简洁性而言，这个堪称典范。由Rails核心开发者David Heinemeier Hansson和Tobias Luetke创建的Continuous Builder插件是一个简单的Rake任务，它会在每次提交到源代码仓库时执行，然后通过电子邮件将任何异常结果发送到你指定的收件人。

在适当的指导下（当然就是本指南），该插件很容易设置。假设你已经安装它并将其签入到应用程序的`vendor/plugins`目录中，第一步是设置你的Subversion服务器。

Continuous Builder必须作为提交钩子（commit hook）安装到Subversion服务器中。要安装它，你需要拥有对应用程序所在实际仓库的访问权限。如果你不知道仓库的位置，请联系设置它的人寻求帮助。在仓库目录中，你会找到一个名为`hooks`的子目录。查找一个名为`post-commit`的文件。如果该文件不存在，你可以用你选择的文本编辑器创建它。

一个新文件应该大致如下所示：

```sh
#!/bin/sh
DEVELOPERS=chad@chadfowler.com
BUILDER='"Continuous Builder" <cb@chadfowler.com>'
BUILD_DIRECTORY=/path/to/build_directory
APP_NAME=MyApp
RAKE=/usr/local/bin/rake

cd $BUILD_DIRECTORY/my_app_under_svn && \
    $RAKE -t test_latest_revision NAME="$APP_NAME" \
                         RECIPIENTS="$DEVELOPERS" \
                         SENDER="$BUILDER" &
```

当然，你应该根据你的应用程序和环境调整这些设置。`DEVELOPERS`应设置为一个逗号分隔的电子邮件地址列表，当构建失败时，这些地址会收到消息。

每次你提交代码时，Continuous Builder会前往你的`BUILD_DIRECTORY`，运行Subversion更新，并执行你的测试。一旦你确定了该目录的位置，就创建该目录并将代码`svn co`到其中。你不应该将`BUILD_DIRECTORY`用于开发工作。

`APP_NAME`为你的应用程序提供一个唯一名称，以便在Continuous Builder出现问题时发送的邮件中标识它。最后，`RAKE`应指定你的Rake可执行文件的完整路径。出于安全原因，Subversion以其运行的用户身份执行钩子，环境变量是空的，因此你需要在这里指定一个绝对路径。

保存文件后，确保它被设置为Subversion运行进程的可执行权限。如果你在Apache模块中运行Subversion，那将是Apache服务器运行的用户身份（如果你不确定如何查看，`ps aux|grep httpd`可能会告诉你）。你还需要确保你指定的`BUILD_DIRECTORY`对同一个用户是可读且可写的。

如果你跳过了上一段，请回去重新阅读。Subversion在报告其钩子中的错误方面做得不太好。如果你提交...



## 技术方案 47：获取未处理异常的通知

**问题描述**

你认为自己已经在处理特定异常与让应用程序的错误向上传播到框架顶层之间，达到了一个务实的平衡。你*相信*大多数关键错误都已处理，未处理的异常在生产环境中会很少见。

然而，你希望确认情况确实如此，并且你希望了解任何未被捕获的异常，以防在上线后仍有任何影响使用的遗留问题。

**所需工具**

- `exception_notification` 插件，可通过你的 Rails 应用程序根目录安装：`chad> ruby script/plugin install exception_notification`
- Rails 1.1 或更高版本。

**解决方案**

当一个操作导致未处理的异常时，ActionController 会调用其 `rescue_action_in_public()` 方法。在 Rails 1.0 中，该方法的实现如下所示：

```ruby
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

如果你曾经输错过应用程序的 URL，或者编写了产生未处理异常的代码，你一定见过这个方法的输出。404 文件是标准的 Rails 文件，而通用的错误信息则相当平淡。如果你想在错误发生时立即知道，你需要做一些工作。

默认的 `rescue_action_in_public` 方法并不友好，它没有提供太多关于出了什么问题的信息。好消息是，你可以在自己的应用程序中覆盖此方法的行为。这是添加代码以在出现问题时通知你的好地方。你可以随心所欲地自定义它。

让我们作为实验放入我们自己的版本，看看它是否有效。由于我们是在开发环境中进行此操作，我们需要做的第一件事是将应用程序设置为*不*将所有请求视为“本地的”。Rails 会区分本地和非本地请求，以便在应用程序开发期间（通常是在本地回环地址 127.0.0.1 上）可以向程序员透露详细信息，同时在部署给公众时隐藏内部细节。

在我们的实验中，我们希望 Rails 在开发环境中的行为与其在生产环境中的行为一致。因此，我们不希望任何请求看起来是本地的。首先，打开 `config/environments/development.rb`，找到以

```ruby
config.action_controller.consider_all_requests_local
```

开头的那一行，确保该变量设置为 `false`。

接下来，我们可以进入选择的控制器，添加以下代码。

```ruby
def local_request?
  false
end
```

这以一种虽然有些取巧但足够的方式覆盖了 `ActionController::Base` 中的 `local_request?` 方法。我们将在完成后移除此代码，所以这种取巧是可行的。

接下来，在同一文件中，添加以下方法定义。

```ruby
def rescue_action_in_public(exception)
  render :text => "*Something bad happened.*"
end
```

最后，我们需要编写一些有问题的代码来演示错误处理程序。以下操作可以达到这个目的。

```ruby
def boom
  raise "boom!"
end
```

你现在可以启动你的应用程序，并通过相应的 URL 访问 `boom` 操作。你应该看到一个除了文本“Something bad happened.”外几乎空白的页面。

所以现在，你可以想象如何增强这个方法，打包各种诊断信息，并通过电子邮件发送给你。你可能希望包含发送到操作的所有参数、session 中的所有内容、当前环境的详细信息以及所有相关的回溯信息，全部格式化好，以便在问题发生时易于阅读。

仿佛读懂了你的心思，Rails 的核心贡献者 Jamis Buck 已经为你完成了所有这些工作。在中央 Rails 插件仓库中，你可以找到 Exception Notifier 插件。如果你还没有安装它，请现在就安装。

我们需要做的第一件事是从控制器中移除实验性的代码。暂时保留 `boom()` 方法（我们将用它来演示 Exception Notifier），但移除你的 `rescue_action_in_public()` 和 `local_request?()` 方法。现在，在同一个控制器中，在类定义行之后，添加以下两行代码。

```ruby
include ExceptionNotifiable
local_addresses.clear
```

Rails 插件加载器负责查找并加载插件。因此，这两行代码就是你告诉 Exception Notifier 开始处理控制器异常所需要的全部内容。调用 `local_addresses.clear` 的目的与我们之前覆盖的 `local_request?` 方法相同。一旦通知器工作正常，我们将移除 `local_addresses.clear` 调用。

最后一点配置，我们就可以试试了。编辑你的应用程序的 `config/environment.rb`，并在底部添加以下内容。

```ruby
ExceptionNotifier.exception_recipients = %w(you@yourdomain.com)
ExceptionNotifier.sender_address = %("Application Error" <notifier@yourdomain.com>)
ExceptionNotifier.email_prefix = "[Your Application Name] "
```

这段代码分别设置了谁接收错误通知、消息看起来像是*从*谁发送的，以及电子邮件主题行的开头是什么样子。请务必更改这些值以适合你自己的电子邮件地址和应用程序名称。如果你不知道该将 `sender_address` 设置为什么，可以将其设置为你自己的电子邮件地址。进行这些更改后，重启你的 Rails 应用程序以使更改生效。

---

现在，前往你的 `BUILD_DIRECTORY`，确保你可以成功运行测试。除非你对默认的 Rakefile 做了重大修改，否则运行一个简单的 `rake` 命令应该能运行测试。请记住，如果你的应用程序使用数据库，你需要能够访问数据库（以及正确的 `database.yml` 配置）才能运行测试。如果测试运行一切顺利，让我们来测试一下提交钩子。

回到你的开发环境，修改你的测试，故意让它失败一个。与其修改现有的测试方法，不如像这样添加一个新的：

```ruby
def test_check_to_see_if_the_post_commit_hook_is_listening
  assert false
end
```

运行你的测试并见证失败。现在提交你的代码。在一两分钟内，你应该会收到一封来自你配置为 `BUILDER` 的地址的电子邮件，告诉你构建失败了。收到电子邮件后，移除失败的测试并提交你的更改。现在你应该会收到一封电子邮件，告诉你已经修复了构建。

如果你想用这种方式监控多个应用程序，可以在你的 `post-commit` 文件末尾为每个你想要自动构建的应用程序添加一行，如下所示：

```bash
cd $BUILD_DIRECTORY/my_other_app_under_svn && \
    $RAKE -t test_latest_revision NAME="Other Application Name" \
                          RECIPIENTS="$DEVELOPERS" \
                          SENDER="$BUILDER" &
```

现在你已经让这个运行起来了，你和你的队友就可以安心地离开办公室，而不会因为担心忘记提交什么东西而感到烦恼。

**讨论**

> 如果你故意破坏构建后没有收到电子邮件怎么办？不幸的是，当事情出错时，Subversion 的 post-commit 钩子并不友好。它们只是静静地坐在那里，让你猜测发生了什么。

如果这发生在你身上，首先检查 post-commit 钩子本身的权限。确保它可被 Subversion 运行的用户执行。然后尝试手动运行它，以确保没有明显的错误。

```
chad> ./post-commit
```

接下来，在 Subversion 服务器上的你检出的应用程序目录中查找，看是否有名为 `log/last_build.log` 的文件。如果文件不存在，意味着 Continuous Builder 可能从未被调用，或者在过程的很早期就出现了问题。如果文件*确实*存在并且包含“failed”之类的文本，你就知道 post-commit 钩子正在运行，但电子邮件传递有问题。在这两种情况下，如果可以的话，登录为（或使用 `sudo` 成为）Subversion 运行的用户，并尝试手动运行 Rake 命令。

```bash
rake -t test_latest_revision NAME=MyApp \
              RECIPIENTS=youremail@example.com \
              SENDER=youremail@example.com
```

如果这没有提供任何线索，请检查你的垃圾邮件过滤器，确保电子邮件没有被过滤掉。

如果问题似乎出在 post-commit 钩子上，获取错误信息的唯一方法是将进程的输出重定向到日志文件。你可以将 post-commit 钩子的最后一行更改成这样：

```bash
cd $BUILD_DIRECTORY/my_app_under_svn && \
    $RAKE -t test_latest_revision NAME="$APP_NAME" \
                                       RECIPIENTS="$DEVELOPERS" \
                                       SENDER="$BUILDER" 2> /tmp/post-commit.log
```

这将导致在你下次提交时，错误输出被定向到文件 `/tmp/post-commit.log`。如果你仍然无法找到问题，Subversion 的常见问题解答中有一个关于调试 post-commit 钩子的部分，可能会有所帮助。

另一点需要注意的是，如果你在开发应用程序时同时演进数据库模式，当你提交依赖于新模式的代码时，你的测试将会失败。假设你使用迁移来管理模式更改，你可以通过将 Rake 的调用更改为如下方式来轻松解决这个问题：

```bash
$RAKE -t migrate test_latest_revision NAME="$APP_NAME" \
                                       RECIPIENTS="$DEVELOPERS" \
                                       SENDER="$BUILDER"
```

这将告诉 Rake 在运行应用程序测试之前运行任何待处理的迁移。

---

**讨论**

> 如果你故意破坏构建后没有收到电子邮件怎么办？不幸的是，当事情出错时，Subversion 的 post-commit 钩子并不友好。它们只是静静地坐在那里，让你猜测发生了什么。

如果这发生在你身上，首先检查 post-commit 钩子本身的权限。确保它可被 Subversion 运行的用户执行。然后尝试手动运行它，以确保没有明显的错误。

```
chad> ./post-commit
```

接下来，在 Subversion 服务器上的你检出的应用程序目录中查找，看是否有名为 `log/last_build.log` 的文件。如果文件不存在，意味着 Continuous Builder 可能从未被调用，或者在过程的很早期就出现了问题。如果文件*确实*存在并且包含“failed”之类的文本，你就知道 post-commit 钩子正在运行，但电子邮件传递有问题。在这两种情况下，如果可以的话，登录为（或使用 `sudo` 成为）Subversion 运行的用户，并尝试手动运行 Rake 命令。

```bash
rake -t test_latest_revision NAME=MyApp \
              RECIPIENTS=youremail@example.com \
              SENDER=youremail@example.com
```

如果这没有提供任何线索，请检查你的垃圾邮件过滤器，确保电子邮件没有被过滤掉。

如果问题似乎出在 post-commit 钩子上，获取错误信息的唯一方法是将进程的输出重定向到日志文件。你可以将 post-commit 钩子的最后一行更改成这样：

```bash
cd $BUILD_DIRECTORY/my_app_under_svn && \
    $RAKE -t test_latest_revision NAME="$APP_NAME" \
                                       RECIPIENTS="$DEVELOPERS" \
                                       SENDER="$BUILDER" 2> /tmp/post-commit.log
```

这将导致在你下次提交时，错误输出被定向到文件 `/tmp/post-commit.log`。如果你仍然无法找到问题，Subversion 的常见问题解答中有一个关于调试 post-commit 钩子的部分，可能会有所帮助。

另一点需要注意的是，如果你在开发应用程序时同时演进数据库模式，当你提交依赖于新模式的代码时，你的测试将会失败。假设你使用迁移来管理模式更改，你可以通过将 Rake 的调用更改为如下方式来轻松解决这个问题：

```bash
$RAKE -t migrate test_latest_revision NAME="$APP_NAME" \
                                       RECIPIENTS="$DEVELOPERS" \
                                       SENDER="$BUILDER"
```

这将告诉 Rake 在运行应用程序测试之前运行任何待处理的迁移。



## 47. 获取未处理异常的通知

![img](img/dc545c5bfc29e948a366cb319937b748_189_0.png)

现在，如果你访问你的 `boom` 动作，你应该会看到应用程序的 `public/500.html` 页面，并且在后台，一封如图1.5所示的邮件应该正在发往你的收件箱。

> 讨论

如果出于某种原因你没有收到邮件，你可以让 Rails 在邮件发送失败时发出提示。编辑你的 `config/environments/development.rb` 文件，找到设置变量 `config.action_mailer.raise_delivery_errors` 的那一行。将其设为 `true` 并重启你的应用程序。下次重新加载 `boom` 动作时，你应该能在浏览器中看到任何邮件投递错误的报告。

## 方法 48：创建你自己的 Rake 任务

**问题**

软件开发充满了重复、枯燥且容易出错的任务。即使在高效的 Rails 环境中，任何复杂的应用程序开发也会产生至少一些更适合自动化的工作。而如果你追求自动化，Rails 的方式就是使用 Jim Weirich 的 Rake。

Rails 自带一套有用的 Rake 任务。你如何添加自己的任务？

**解决方案**

Rake，类似于之前的 `make`，是一个主要目的是自动化软件构建的工具。与 `make` 不同，Rake 是用 Ruby 编写的，其命令语言也是纯 Ruby。作为对 Rake 的简要介绍，我们将首先看一些简单的、不依赖 Rails 的 Rake 任务，它们将演示 Rake 工作的基础知识。

假设你正在维护一个网站，该网站保存着一个按乐器和流派分类的爵士音乐家目录，因此网站用户可以浏览并发现他们可能没听说过的音乐家。你接受网站的提交，形式是逗号分隔的文本文件，你审查这些文件，然后将其转换为 XML 并上传到你的网络服务器进行进一步处理。这是自动化的绝佳候选。

Rake 的命令应该在 `Rakefile` 中指定。按照惯例，如果你在调用 `rake` 时未指定文件名，Rake 会自动在当前目录中查找名为 `Rakefile` 的文件。否则，你可以通过将其文件名传递给 `-f` 参数来告诉 `rake` 加载哪个文件。下面是一个用于处理我们音乐家列表的简单 `Rakefile` 的样子：

```
CreatingYourOwnRakeTasks/SimpleRakefile
Line 1
desc "Convert musicians.csv to musicians.xml if the CSV file has changed."
file 'musicians.xml' => 'musicians.csv' do |t|
  convert_to_xml(t.prerequisites.first, t.name)
```

由 Hilaro Vega Coronel 专属准备

```
require 'rake/contrib/sshpublisher'
desc "Upload Musicians list XML file to web server for processing."
task :upload => 'musicians.xml' do |t|
  puts "Transferring #{t.prerequisites.last}..."
  publisher = Rake::SshFilePublisher.new(
    "www.chadfowler.com",
    "/var/www/html/jazz_people",
    File.dirname(__FILE__),
    t.prerequisites.first)
  publisher.upload
end

task :default => :upload
```

简而言之，这个 `Rakefile` 将查找文件 `musicians.csv` 的更改，如果它已更改，则将该文件转换为 XML。然后它将新的 `musicians.xml` 文件传输到服务器。假设你已将此保存在名为 `Rakefile` 的文件中，你可以通过输入 `rake` 来调用所有这些逻辑。

现在来说说它是如何工作的。在第 8 行，我们定义了一个名为 "upload" 的 Rake 任务。这个名称是我们用来告诉 `rake` 命令在运行时要做什么的。定义 Rake 任务时，在名称之后，你可以选择定义一个或多个依赖项。在本例中，我们声明了对文件 `musicians.xml` 的依赖。这是我们的程序将上传到网络服务器的文件。在第 9 行，我们看到了对任务 `prerequisites()` 方法的引用。不出所料，这是在任务定义中指定的先决条件列表——在本例中，是 `musicians.xml` 文件。

任务和依赖关系是 Rake 运作的核心。第 8 行的依赖不仅仅是对文件名的静态引用。因为我们在第 2 行声明了一个 `file()` 任务，我们的 `musicians.xml` 现在依赖于另一个名为 `musicians.csv` 的文件。用英语来说，我们在 `Rakefile` 中声明的是，在执行上传之前，我们需要确保 `musicians.xml` 是最新的。`musicians.xml` 只有在上次处理是在 `musicians.csv` 最后一次更新之后才是最新的。如果 `musicians.xml` 比它的 XML 对应文件更新，第 3 行将根据其内容创建一个新的 `musicians.xml`。（`convert_to_xml()` 方法在 `Rakefile` 的其他地方定义，但为简洁起见在此示例中省略了。）

最后，最后一行声明 `upload()` 任务为默认任务，这意味着直接调用 `rake` 命令将执行 `upload()` 任务。

对 `desc()` 的调用，如第 1 行所示，用于描述每个任务的目的。它们在两个角色中起作用：当你阅读 `Rakefile` 时作为静态代码注释，以及在 `rake` 命令需要列出其可用任务时提供描述：

```
chad> rake --tasks
rake musicians.xml  # Convert musicians.csv to musicians.xml if the CSV file has changed.
rake upload         # Upload Musicians list XML file to web server for processing.
```

如果我们创建一个如下所示的 `musicians.csv` 文件：

```
CreatingYourOwnRakeTasks/musicians.csv
Albert, Ayler, Saxophone
Dave, Douglas, Trumpet
Bill, Frisell, Guitar
Matthew, Shipp, Piano
Rashid, Ali, Drums
William, Parker, Bass
```

...调用我们的 `upload()` 任务将产生以下输出。

```
chad> rake
(in /Users/chad/src/FR_RR/Book/code/CreatingYourOwnRakeTasks)
Converting musicians.csv to musicians.xml
Transferring musicians.xml...
scp -q ./musicians.xml www.chadfowler.com:/var/www/html/jazz_people
```

但如果我们立即再次运行它，我们会看到：

```
chad> rake
(in /Users/chad/src/FR_RR/Book/code/CreatingYourOwnRakeTasks)
Transferring musicians.xml...
scp -q ./musicians.xml www.chadfowler.com:/var/www/html/jazz_people
```

由于 `musicians.xml` 已经是最新的，Rake 跳过了它的生成并继续上传。

所以现在我们知道如何定义依赖于其他 Rake 任务和依赖于其他文件的文件生成的 Rake 任务。尽管我们显然没有涉及 Rake 的每个细节，但既然它的命令语言是 Ruby，我们就知道足以立即开始工作。

假设我们决定使用 Rails 重写我们的爵士音乐家数据库，并且不是生成和传输 XML 文件，而是简单地将 CSV 文件中的记录插入数据库。我们有一个 `Musician` 模型，具有 `String` 类型的 `given_name()`、`surname()`、`instrument()` 属性。让我们以之前的例子为基础，使其与 Rails 一起工作。

你首先想到的可能是编辑应用程序根目录中 Rails 生成的 `Rakefile` 并在其中添加你的任务。然而，为了避免代码重复，Rails 开发者已经将他们的 Rake 任务分离到随 Rails 框架分发的外部文件中。打开生成的 `Rakefile`，你会发现它几乎是空的，顶部有一个友好的注释，指示你将自己的任务放在应用程序根目录下的 `lib/tasks` 目录中。当你调用 Rails 生成的 `Rakefile` 时，Rails 框架会自动加载该目录中任何具有 `.rake` 文件扩展名的文件。这样，升级核心 Rails Rake 任务更容易，也不太可能导致文件冲突。

因此，让我们在应用程序根目录下的 `lib/tasks/load_musicians.rake` 文件中创建我们自己的任务。

```
CreatingYourOwnRakeTasks/lib/tasks/load_musicians.rake first_attempt
desc "Load musicians and the instruments they play into the database."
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

这个任务相对简单。它依赖于 `musicians.csv` 文件的存在，它简单地读取该文件，为读取的每一行创建一个新的 `Musician` 条目。它最后会宣布加载了多少条记录。

不幸的是，按原样运行此任务不会产生预期的行为：

```
chad> rake load_musicians
(in /Users/chad/src/FR_RR/Book/code/CreatingYourOwnRakeTasks)
rake aborted!
ActiveRecord::ConnectionNotEstablished
```

嗯。显然我们没有连接到我们的数据库。而且，想一想，我们还没有告诉 Rake 任务连接到我们的哪个数据库。在典型的 Rails 应用程序中，这都是通过环境隐式处理的。幸运的是，Rails 开发者提供了一种方法，让我们编写依赖于 Rails 环境的 Rake 任务。直观地说，这是通过名为 `:environment` 的 Rake 依赖实现的。让我们将 `:environment` 添加到我们任务的依赖列表中：

```
CreatingYourOwnRakeTasks/lib/tasks/load_musicians.rake
desc "Load musicians and the instruments they play into the database."
```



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

现在有了 musicians.csv 文件，任务就能按预期工作了：

```
chad> rake load_musicians
(in /Users/chad/src/FR_RR/Book/code/CreatingYourOwnRakeTasks)
Loaded 6 musicians.
```

很好。但我们的应用程序目前非常简单，并且我们计划对其进行演化。如果我们的数据模型变化相当频繁，该怎么办？首先，我们可以让我们的解析和加载逻辑变得更智能一些。这是一个增强版的任务，它能更好地适应变化。它假设文件的第一行包含了文件其余部分中数据值的列名。

```
CreatingYourOwnRakeTasks/lib/tasks/load_musicians.rake
desc "Load musicians and the instruments they play into the database."
task :load_musicians_enhanced =>
        ['musicians_with_column_names.csv', :migrate] do |t|
  before_count = Musician.count
  lines = File.read(t.prerequisites.first).split("\n")
  # 去除空白字符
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

现在我们可以更灵活地安排文件，甚至可以向文件添加列。当然，如果我们向文件添加列，也需要将它们添加到数据库中。如果我们通过 ActiveRecord 迁移管理数据模型，我们可以通过将 :migrate 任务添加到任务的依赖列表中，从而省去记住要保持其更新的麻烦。由于 :migrate 任务已经初始化了 Rails 环境，我们可以用 :migrate 替换 :environment 依赖。现在，只要我们运行 :load_musicians_enhanced，数据库模式就会首先自动更新！

> **讨论**

根据文件的时间戳有条件地执行……我想我们本可以把这个任务移开，而不是担心时间戳的问题。

> **另请参阅**

* Martin Fowler 撰写了一篇关于 Rake 的优秀入门文章，可从其网站免费获取，网址为 [http://www.martinfowler.com/articles/rake.html](http://www.martinfowler.com/articles/rake.html)。

## 处理时区

**致谢**

感谢 Rails 核心开发者 Jamis Buck 和 Scott Barron 对本方案提供的想法和建议。

**问题**

Web 应用程序通常是集中托管的，常常需要为全球用户服务。在桌面应用程序或小型、完全本地化的公司内网中消费和显示日期的方式，对于全球分布的用户群来说是不够的。

在一个 Rails 应用程序中，如何以尊重用户时区的方式来存储、检索和显示日期？

**解决方案**

实现时区支持主要有两种方式。你可以将日期存储在用户所在的时区，并在需要对其他用户的日期（可能在其他时区）或系统时间（也可能在其他时区）进行计算时，在后台进行转换。或者，你可以假设所有日期存储在同一个时区，并根据每个用户，将所有与日期相关的用户交互转换为相应的时区。

尽管我们身处不同时区，对于如何表达*本地*时间有许多想法，但抛开深奥的形而上学争论不谈，在地球上时间确实是一个集中的概念。当前时间只有一个。唯一的区别在于我们如何根据自身所在位置来表达它。因此，你可以将时区类比为文件系统上的符号链接，或数据库中的规范化数据结构。时间只有一个，但时区为这个时间提供了一个符号化、本地化的表示。

因此，我们将选择以这种方式存储时间。具体来说，我们将时间存储为协调世界时（Coordinated Universal Time），通常更以其缩写形式"UTC"为人所知。

由于我们将时间存储为 UTC，我们需要两样东西：某种方式来了解我们用户的时区，以及某种方式在用户与应用程序交互时，将这些本地时间在 UTC 之间来回转换。

为了演示，让我们创建一个简单的应用程序来跟踪任务提醒。我们需要一个模型来表示用户，另一个模型来表示他们的任务。从数据库模式开始，以下是一个实现该应用程序非常简单版本的迁移：

```
DealingWithTimeZones/db/migrate/001_add_users_and_task_reminders_tables.rb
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

正如你在迁移中看到的，用户有一个名称和一个时区。并且你可能从列名中看出来，我们还将建立用户和任务提醒之间的 `has_many()` 关联。以下是关联的模型文件：

```
DealingWithTimeZones/app/models/user.rb
class User < ActiveRecord::Base
  has_many :task_reminders, :order => "due_at"
end

DealingWithTimeZones/app/models/task_reminder.rb
class TaskReminder < ActiveRecord::Base
  belongs_to :user
end
```

现在我们已经建立了模型，让我们更仔细地看看 users 表的 `time_zone` 属性。我们应该存储什么在那里？由于我们将把本地时间视为相对于 UTC，并且我们将进行转换（即*数学运算*）以便在 UTC 之间来回转换，因此存储时区相对于 UTC 的偏移量将非常有帮助，这样我们在需要转换时只需加减即可。

将 `time_zone` 列的类型设置为 :integer，并直接在 users 表中以秒为单位存储偏移量，这很诱人。但问题在于，仅有偏移量是不够的信息。为了说明这一点，看看美国的山地时间和亚利桑那时间，以及墨西哥的奇瓦瓦。这三个时区具有相同的偏移量（比 UTC 晚7小时）。但它们是三个不同的时区。你不会希望你的墨西哥用户必须为他们的时区选择"山地时间"。他们不会认可它。

更糟的是，与山地时间和奇瓦瓦不同，亚利桑那州不遵守夏令时。这意味着在夏季月份，它们的时间转换实际上是不同的。

因此，相反，我们将存储时区的名称，并将其映射到正确的 UTC 偏移量。例如，美国的山地时间将被称为"Mountain Time (US & Canada)"。现在我们只需要找出从哪里获取并存储所有这些映射。

事实证明，如果你安装了 Rails，你就已经拥有了这些映射。ActiveSupport 框架提供了一个名为 TimeZone 的类，它存储了一个巨大的列表，涵盖了世界上几乎所有的时区，并且可以为给定的时区在 UTC 之间转换时间。

让我们在 Rails 控制台中试用一下 TimeZone：

```
chad> ruby script/console
>> TimeZone.all.size
=> 142
>> TimeZone['Wellington']
=> #<TimeZone:0x22df354 @name="Wellington", @utc_offset=43200>
>> now = Time.now
=> Thu Feb 09 09:13:11 MST 2006
>> time_in_wellington = TimeZone['Wellington'].adjust(now)
=> Fri Feb 10 04:13:11 MST 2006
>> TimeZone['Wellington'].unadjust(time_in_wellington)
=> Thu Feb 09 09:13:11 MST 2006
```

因此，正如示例所示，如果我们知道用户在惠灵顿时区，我们可以获取匹配的 TimeZone 实例的引用，并轻松地在惠灵顿时间之间进行转换。有了这个知识，我们就可以组合出该方案面向模型的部分。假设我们有一个 Time 对象，due_date，它是在用户配置的时区（在此例中我们假设为"新德里"）中创建的。在创建新的 TaskReminder 之前，我们需要将其转换为 UTC。如果我们

想要检索并将时间显示给用户，我们需要将其转换回来。以下是实现方法：

```
chad> ruby script/console
>> u = User.create(:name => "Chad", :time_zone => "New Delhi")
=> #<User:0x22dbb28 @attributes={"name"=>"Chad", "id"=>1,
    "time_zone"=>"New Delhi"},
    ... @base=#<User:0x22dbb28 ...>, @errors={}>>
>> due_date # (假设这是用户提供的)
=> Sun Feb 19 10:30:15 MST 2006
>> utc_due_date = TimeZone[u.time_zone].unadjust(due_date)
=> Sat Feb 18 22:00:15 MST 2006
>> reminder = u.task_reminders.create(:due_at => utc_due_date,
        :description => "Return library books")
=> #<TaskReminder:0x227fb84 @attributes={"id"=>1,
    "description"=>"Return library books",
    "due_at"=>Sat Feb 18 22:00:15 MST 2006, "user_id"=>1}, ... @errors={}>>
>> # 然后，向用户显示：
?> puts "Task '#{reminder.description}' due at \
        #{TimeZone[u.time_zone].adjust(reminder.due_at)}"
Task 'Return library books' due at Sun Feb 19 10:30:15 MST 2006
```

这并不太难，对吧？但所有那些 `TimeZone` 查找代码确实有点难看。我们可以使用 ActiveRecord 的 `composed_of()` 宏来显著地简化它。这是新的 `User` 类定义：

```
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

现在我们只需要一种方法来让每个用户选择他们自己的时区。我们可以使用 `TimeZone.all()` 方法来构建一个选择列表。幸运的是，Rails 提供了一个内置的 `time_zone_select()` 辅助方法。这是一个示例视图，允许用户选择他或她的时区并随用户资料一起保存：

```
DealingWithTimeZones/app/views/user/time_zone.rhtml
<% form_for :user, @user, :url => {:action => "update_time_zone"} do |f| %>
    <label for="time_zone">
        Select your time zone:
    </label>
    <%= f.time_zone_select :time_zone %><br />
    <%= submit_tag %>
<% end%>
```

请注意，本例中使用了 `form_for()`，这需要 Rails 1.1。如果你尚未运行 Rails 1.0 之后的版本并想尝试，请参阅第 [197](#) 页的配方 [50](#)，*在边缘行走（Rails 开发）*。

使用 `time_zone_select()` 后，我们生成的表单将如下所示：

![](img/dc545c5bfc29e948a366cb319937b748_201_0.png)

在为应用程序添加了时区支持后，你会很快注意到这在控制器和视图中都导致了大量的转换代码。重复是万恶之源等等，通过以下包含在你的 `ApplicationController` 类中的代码（假设你在会话中存储了用户 ID）可以相当简单地消除它：

```
DealingWithTimeZones/app/controllers/application.rb
class ApplicationController < ActionController::Base
    def user2utc(time)
        current_user.tz.unadjust(time)
    end

    def utc2user(time)
        current_user.tz.adjust(time)
    end
end
```

```
def current_user
  User.find(session[:user])
end
```

这些方法简化了你的控制器和视图，允许你根据当前登录用户的时区来转换时间。

> **讨论**

`TimeZone` 的当前实现尚未考虑夏令时。如果你需要支持夏令时，Philip Ross 的 TZInfo Gem 应该可以解决你的问题。你可以通过 `(sudo) gem install tzinfo` 来安装它。

## 配方 50
## 在边缘行走（Rails 开发）

### 问题

像 Rails 这样年轻且富有创新精神的框架，令人兴奋的一点是它处于不断的变化之中。新功能每天都在增加，错误每天都在修复。

当新的 Rails 功能出现时，你的应用程序如何能利用它们？

### 解决方案

有三种主要方法可以让你的应用程序与最新的 Rails 开发保持同步。

Rails 之道是在 Rails 开发的前沿保持领先，这假设你的应用程序正由 Subversion 版本控制系统管理。它涉及使用 Subversion 属性 “svn:externals” 来将 Rails Subversion 仓库设置为外部模块。“svn:externals” 属性设置在你仓库的一个目录上，告诉 Subversion 在更新该目录时，它应该从外部 Subversion 仓库检索指定的子目录。这有点像版本控制系统的符号链接。

要以这种方式设置你的应用程序（Rails 核心团队称之为 “Edge Rails”），进入你的 Rails 应用程序的 `vendor/` 目录并执行以下命令：

```
chad> svn propset svn:externals \
         "rails http://dev.rubyonrails.org/svn/rails/trunk" .
```

现在你已经告诉 Subversion，下次更新工作副本时，它应该将 Rails 仓库的 trunk 检出到 `vendor/rails` 下。在你的应用程序根目录执行一个简单的 `svn up` 将安装 Edge Rails，这意味着你的 Rails 安装将自上次更新应用程序源代码树以来一直保持最新。

```
chad> svn up
Fetching external item into 'rails'
A    vendor/rails/cleanlogs.sh
A    vendor/rails/release.rb
A    vendor/rails/actionmailer
A    vendor/rails/actionmailer/test
A    vendor/rails/actionmailer/test/mail_helper_test.rb
...
```

目录 `vendor/rails` 在 Rails 环境中是特殊的。当你的应用程序启动时，`config/boot.rb` 文件会检查此目录的存在，如果存在，它将从该目录加载 Rails，而不是从任何已安装的 Gems 加载。在 `vendor/rails` 目录下，你会发现所有主要 Rails 组件的子目录：`actionmailer`、`activerecord`、`actionpack`、`activesupport`、`railties` 和 `actionwebservice`。

那么，如果你没有使用 Subversion 来管理你的应用程序代码呢？没问题。我们还有两种方法让你保持在边缘。

如果你安装了 Subversion 客户端，你可以将 Rails 仓库的 trunk 检出到你的 `vendor/rails` 目录。请记住，如果你有一个结构合理的 `vendor/rails` 目录，你的应用程序将加载它，而不是任何已安装的 Gems——无论它来自哪里。

从你的 `vendor/` 目录运行以下命令：

```
chad> svn co http://dev.rubyonrails.org/svn/rails/trunk rails
A    rails/cleanlogs.sh
A    rails/release.rb
A    rails/actionmailer
A    rails/actionmailer/test
A    rails/actionmailer/test/mail_helper_test.rb
...
```

以这种方式运行的缺点是，如果你想让你的 Rails 安装真正保持在边缘，你需要显式地 `svn up` `vendor/rails` 目录。这种方法在不同开发环境之间的可移植性也不太好，因为检出需要在每台新计算机上和你应用程序的每个新检出副本中复制。

真正体现 Rails 有主见的特性，最不费力的路径显然是使用 Subversion 来管理 Rails 以及你的应用程序源代码。

既然你正在运行 Edge Rails，你可能偶尔需要特定版本带来的稳定性。例如，你可能有一个应用程序的定期演示，为此你需要前沿功能，但你不能冒险被 Rails trunk 中引入的未知不兼容性搞砸。如果你正在运行一个 *可以工作* 的 Edge Rails 版本，你可以使用以下命令将你的应用程序冻结到该特定版本：

```
chad> rake freeze_edge
(in /Users/chad/src/FR_RR/Book/code/LivingOnTheEdge)
rm -rf vendor/rails
mkdir -p vendor/rails
mkdir -p vendor/rails/railties
A    vendor/rails/railties/lib
A    vendor/rails/railties/lib/rails_generator
A    vendor/rails/railties/lib/rails_generator/commands.rb
...
```

当你准备好回到前沿时，可以使用 `rake unfreeze_rails` 来执行。

如果由于某种原因你甚至无法 *安装* Subversion（更不用说用它来管理你的代码），还有另一个选择来保持 Rails 开发的领先地位：Beta Gems。Rails 团队会定期将 Gem 更新发布到一个特殊的 Beta 服务器，你可以使用通常的 RubyGems 安装方法来安装这些 Beta 版本：

```
chad> sudo gem install rails -s http://gems.rubyonrails.org
```

这不会让你真正进入 Rails 开发的 *边缘*，但对于那些希望比稳定版移动得稍快一些，同时又坚持使用通常的基于 RubyGems 的安装过程的人来说，这是一个简单的替代方案。

> **讨论**

走在边缘并非没有风险。随着开发的进展，错误被修复，但同时也可能被 *注入* 到源代码树中。不用说，最好在稳定的 Rails 版本上部署你的应用程序。

如果你在开发环境中运行 Edge 或 Beta Rails，你偶尔可能会遇到难以追踪的异常行为。为避免漫长而无效的应用程序调试会话，最好在你的工作站上放置某种提醒，上面写着：“你确定这不是 Rails 的 bug 吗？” Rails 的 trunk 极少会出现 *严重* 的损坏，但根据经验，

花上一个小时去查找自己的错误，结果却发现是框架的错，这真是令人沮丧。

话虽如此，运行 Edge Rails 的一个好处是你可以更容易地为 Rails 本身做贡献。如果你在开发自己的应用程序时遇到了一个真正的 Rails bug，Edge Rails 的安装让你处于一个绝佳的位置，既能修复这个 bug，又能提交你的更改。因为你运行的是最新的 Rails 版本，提交你的更改作为补丁就非常简单：

```
chad> cd vendor/rails
chad> svn diff > descriptive_patch_name.diff
```

然后你可以提交这个补丁（包括自动化测试！），并在 http://dev.rubyonrails.org/newticket 描述它解决的问题。请务必在工单摘要字段的开头加上字符串 "[PATCH]"，以提醒 Rails 核心团队，你不仅仅是在报告一个问题，还包含了修复方案。

当你的修复被添加到核心框架中时，看到你的更改像涓涓细流般回流到你这里，是令人非常满足的。

## 使用 RSS 聚合你的站点

### 问题

RSS 和 Atom 订阅源无处不在。虽然它们最初是为了追踪新闻报道而创建的，但现在一个应用程序为几乎任何可能随时间更新的内容提供订阅源已经变得很常见。应用程序提供 RSS 和 Atom 订阅源，允许用户追踪评论、新产品发布、版本控制提交，以及几乎你能想到的任何东西。

随着聚合变得越来越普遍，你的用户也会开始期望你提供这个。你如何将聚合功能添加到你的 Rails 应用程序中？

### 解决方案

当今主要的聚合格式有两种：RSS（Really Simple Syndication，简易信息聚合）和 Atom。虽然这两种格式在技术上存在一些差异，但最终用户的体验是相同的：RSS 和 Atom 都提供了通过 XML 订阅源按时间顺序聚合站点更新的能力。

有大量的网络资源详细介绍了这些格式及其架构原理，因此我们在这里不再赘述。只需知道，RSS 和 Atom 都涉及某种服务器生成一个 XML 文件，以及一个或多个称为新闻*聚合器*的客户端消费和显示此文件的内容（通常按时间倒序排列）。这些聚合器允许对大量网站的更新进行简单、统一的查看。

所以，如果你想让你的站点生成一个这些聚合器能够显示的订阅源，你就需要以聚合器为出发点进行发布。如今，所有主流的新闻聚合器都支持 RSS 和 Atom，因此在这个示例中，我们将专注于其中一种格式：RSS。生成 RSS 订阅源所涉及的概念与生成 Atom 订阅源几乎完全相同，因此稍加研究，你就能轻松生成任一种格式的订阅源。

那么，让我们别再光说不练，开始动手制作一个订阅源吧！

举个例子，我们将创建一个订阅源，用于聚合一个在线食谱应用程序中新增的食谱。每当添加或更新一个食谱时，用户应该能够在其新闻聚合器中收到更新。让我们为食谱应用程序中的用户和食谱创建一个简单的模型。我们将从一个迁移开始，定义数据库模式：

```ruby
class AddUsersAndRecipes < ActiveRecord::Migration
  def self.up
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

    create_table :users do |t|
      t.column :name, :string
      t.column :password, :string
    end
  end

  def self.down
    drop_table :recipes
    drop_table :ingredients
    drop_table :users
  end
end
```

我们的模式基本故事是：我们有用户，用户创建很多食谱，而食谱有一个或多个配料。这是一个简化的模式，但它能工作。以下是相关的模型：

```ruby
class Recipe < ActiveRecord::Base
  has_many :ingredients
  belongs_to :author, :foreign_key => 'author_id', :class_name => 'User'
end

class Ingredient < ActiveRecord::Base
  belongs_to :recipe
end

class User < ActiveRecord::Base
  has_many :recipes, :foreign_key => 'author_id'
end
```

我们想通过 RSS 订阅源实现什么？假设应用程序的核心功能是允许用户分享食谱，我们希望为应用程序添加一个订阅源，这将使我们的用户能够订阅持续更新的新增和更新的食谱流。如今，信息过载困扰着我们许多人，让系统为你追踪新内容的能力可以带来巨大的不同。

我们将首先为订阅源创建一个单独的控制器。你*不必*通过单独的控制器来提供订阅源，但你会经常发现，在复杂的应用程序中，典型动作的行为并不适用于 RSS 订阅源。你不会想将相同的身份验证或授权规则应用于 RSS 订阅源（稍后会详细讨论）。你不会想让 RSS 订阅源通过与 HTML 动作相同的过滤器。将它们分开通常更清晰、更容易管理。

由于这是一个与食物相关的网站，我们将给控制器一个具有双重含义的名称：`FeedController`。

```
chad> ruby script/generate controller Feed
exists  app/controllers/
exists  app/helpers/
create  app/views/feed
exists  test/functional/
create  app/controllers/feed_controller.rb
create  test/functional/feed_controller_test.rb
create  app/helpers/feed_helper.rb
```

让我们创建一个简单的动作，从数据库中抓取最新的 15 个食谱。我们将它命名为 `recipes()`。这样 `FeedController` 就可以开放用于提供其他订阅源，以防我们最终有需要。

```ruby
def recipes
  @recipes = Recipe.find(:all,
            :order => "updated_at, created_at",
            :limit => 15)
  @headers["Content-Type"] = "application/rss+xml"
end
```

现在我们完成了简单的部分。我们的 `FeedController` 已经选择了最新的食谱添加到订阅源中。请注意，我们将动作的内容类型设置为 "application/rss+xml"。这会让 HTTP 客户端知道我们正在向它们提供 RSS，这样它们就可以做出适当的响应。如今，甚至一些 Web 浏览器也能支持 RSS，因此如果你告诉客户端你提供的是什么，你会看到客户端有更友好的行为。

现在是时候生成订阅源本身了。现在我们面临一个决定：我们应该如何创建订阅源的 XML？

创建订阅源文件有三种相当好的方法。我们可以使用 Ruby 的内置 RSS 库。这个库提供了一个很好的、简洁的 API，用于生成和消费 RSS。或者，我们可以创建一个 ERb 模板（一个 .rhtml 文件），它预先格式化为 RSS 订阅源，并使用动态插入的 Ruby 代码片段来生成食谱内容。最后，我们可以使用 XML Builder 库通过 .rxml 模板生成 RSS 订阅源。

每种可能的方法都有其优点。由于我们希望这个示例尽可能与 Atom 兼容，我们将排除使用 Ruby 的内置 RSS 库。这就剩下 ERb 或 XML Builder。这是一个 XML 订阅源，使用 XML Builder 可能会带来更清晰的体验，所以我们选择它。

与 ERb 模板一样，XML Builder 模板应以它们提供视图的动作命名。以下是我们的 `recipes.rxml` 模板的样子：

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
```



`xml.link url_for(:only_path => false,
             :controller => 'recipes',
             :action => 'show',
             :id => recipe)`

`xml.description h(recipe.instructions.to_s)`
`xml.pubDate CGI.rfc1123_date(recipe.updated_at)`
`xml.guid url_for(:only_path => false,
              :controller => 'recipes',
              :action => 'show',
              :id => recipe)`
`xml.author h(recipe.author.name)`
    end
  end
end
end

如果你从未见过 XML Builder 模板，那么可以把它看作是一个非常非常精简的 XML 构建器：所有在隐式可用的 `xml` 对象上调用的方法，最终都会生成同名的 XML 标签。标签的值由你传入方法的内容决定，如果你传入一个代码块，所有嵌套的调用都会创建嵌套的标签。

XML Builder 模板是 Ruby 代码，它们作为 Rails 视图运行，这意味着你可以调用所有通常在 `.rhtml` 文件中使用的优秀辅助方法。在这个例子中，我们使用了 ActionView 方法 `url_for()`。我们完全也可以轻松地使用任何其他内置的 Rails 辅助方法，甚至是应用程序中定义的自定义辅助方法。

我们不会详细介绍 RSS 规范以及此 feed 中每个元素的含义。如果你对此感兴趣，可以在 http://blogs.law.harvard.edu/tech/rss 阅读完整的 RSS 2.0 规范。高层次的概览是这样的：

RSS feeds 包含频道（Channels）。频道有名称，并且具有 URL、标题和描述。更重要的是，频道内部有条目（Items），这些条目同样具有 URL、标题和描述，以及作者和创建时间戳。在我们的例子中，如你所见，这些条目将是食谱。

有了对 XML Builder 和 RSS 的这个概览，`recipes.rxml` 的工作原理就一目了然了。你可能没有注意到的一个关键小细节是 `url_for()` 的 `:only_path` 选项的使用。这一点很容易被遗忘，因为在日常的 Rails 开发中很少需要。它告诉 Rails 生成包含完整协议和主机名的 URL，而不仅仅是相对路径。由于这些 feeds 将在我们的应用程序之外被使用，相对路径是行不通的。

以下是我们的应用程序生成的 RSS feed 的一个简化示例：

```
SyndicateYourSite/sample.xml
<?xml version="1.0" encoding="UTF-8"?>
<rss version="2.0" xmlns:dc="http://purl.org/dc/elements/1.1/">
  <channel>
    <title>Recipes on Rails</title>
    <link>http://myserver:2003/recipes/list</link>
    <pubDate>Fri, 03 Mar 2006 04:53:50 GMT</pubDate>
    <description>
        Recipes created for and by guys who shouldn't be cooking.
    </description>
    <item>
      <title>Canned Fish and Chips</title>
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

而完整的 feed 在 RSS 聚合器中看起来会是这样：

![](img/dc545c5bfc29e948a366cb319937b748_212_0.png)

既然我们已经有了一个可用的 feed，我们自然希望全世界都知道它。当然，总有一个久经考验且可靠的方法，就是在你的网站上放一个大的 RSS 按钮，链接到该 feed。但也有一种技巧可以帮助 Web 浏览器和聚合器自动发现可用的 feeds。虽然它不是一个已发布的官方标准，但一种事实上的 RSS 自动发现标准已经出现，它使用了 HTML `<link>` 标签。该标签放在页面的 `<head>` 元素中，看起来像这样（来自我的网站）：

```
<link href="http://www.chadfowler.com/index.cgi?rss"
      rel="alternate"
      title="RSS"
      type="application/rss+xml" />
```

浏览器和聚合器知道如何从网页中提取这些标签来找到 feed 链接。将这行代码放在你的布局（layouts）中是一件非常好的事情。当你的用户想要订阅你的 feed 时，记住 "mycooldomain.com" 比记住某个技术性的 URL 要容易得多。值得庆幸的是，Rails 使得添加一个自动发现链接变得非常简单。在你页面模板的 `<head>` 内部，插入以下代码：

```
<%= auto_discovery_link_tag(:rss,
                {:controller => 'feed', :action => 'recipes'}) %>
```

如果你创建的是 Atom feed，你可以用 `:atom` 替换 `:rss`。Rails 会为你生成 `<link>` 代码，所以你不需要记住语法。

最后，作为一种优化措施，由于我们已将 RSS 代码放在一个单独的控制器中，我们可以在 feed 控制器顶部、类定义下方添加以下内容：

```
session :off
```

RSS 请求是无状态的，因此没有必要为每个请求都生成一个会话（session）。由于聚合器通常不会在请求中发送任何 cookie，为一个 feed 保留启用的会话可能会导致在短时间内创建成千上万个不必要的会话。

> **讨论**

RSS feeds 是跟踪大量时效性数据的绝佳方式。它们适用于跟踪公共站点，但也非常适合跟踪你的私人信息。例如，连接到错误跟踪器、源代码控制仓库和讨论论坛的 RSS 聚合器是管理软件项目的强大工具。

问题在于，这类数据是私有的，通常需要身份验证。RSS 聚合器在支持身份验证方案方面表现不一，因此可能需要变通解决。一种方法是使用经过混淆的、特定于资源的 URL。你可以在第 213 页的 Recipe 53, Secret URLs 中阅读更多关于如何操作的信息。

## 制作你自己的 Rails 插件

致谢
本 recipe 由 Rails 插件大师兼核心团队成员 Rick Olson（又名 technoweenie）撰写。

问题
你已经开发了几个应用程序，现在正准备开始一个新应用。你注意到在之前的项目中实现了一个方便的搜索方法，这对新应用的模型会很有用。如果能把这个方法提取出来，形成一个公共库，不仅供你的应用使用，也供 Rails 社区其他应用使用，那就太好了。

解决方案
插件是扩展 Rails 框架的一种简单方式。它们让你通过添加新的或重新打开现有的 Ruby 或 Rails 类来实现功能片段。这可以用来解决更具体的问题，这些问题可能对大多数应用没有通用的用例。或者，它也可能只是通过“猴子补丁”<sup>13</sup> 特定方法来修复一个 bug。

插件通常最初是真实应用不可分割的一部分。最好的可重用代码来自于真实的、具体的需求。考虑到这一点，让我们来演练一下将代码从现有应用提取为可重用插件的过程。

假设你已经创建了一个博客应用程序，它实现了搜索模型（本例中为 Post）多个字段中给定字符串的简单接口。使用这段代码，你可以轻松地搜索你博客中的帖子，找到任何标题、正文或简短描述与给定字符串匹配的帖子。

这在你的 Post 模型中可能看起来像这样：

```
class Post < ActiveRecord::Base
  has_many :comments

  def self.search(query, fields, options = {})
    find :all,
         options.merge(:conditions => [[fields].flatten.map { |f|
              "LOWER(#{f}) LIKE :query"}.join(' OR '),
              {:query => "%#{query.to_s.downcase}%"}])
  end
end
```

当你继续开发新的应用程序时，你意识到这个功能会一再出现，并且它是提取为一个插件的绝佳候选者。让我们开始吧。

首先，我们将使用插件生成器（plugin generator）创建插件的骨架文件。Rails 自带了一个方便的生成器来简化此过程。输入 `ruby script/generate plugin` 查看附带的文档。

```
rick> script/generate plugin active_record_search
create  vendor/plugins/active_record_search/lib
create  vendor/plugins/active_record_search/tasks
create  vendor/plugins/active_record_search/test
create  vendor/plugins/active_record_search/README
create  vendor/plugins/active_record_search/Rakefile
create  vendor/plugins/active_record_search/init.rb
create  vendor/plugins/active_record_search/install.rb
create  vendor/plugins/active_record_search/lib/active_record_search.rb
create  vendor/plugins/active_record_search/tasks/active_record_search_tasks.rake
create  vendor/plugins/active_record_search/test/active_record_search_test.rb
```

现在，让我们将该方法从 Post 模型提取到 ActiveRecordSearch 模块中。对目录 `vendor/plugins/active_record_search/lib/` 中的文件 `active_record_search.rb` 进行如下更改。

```
# 向你的 ActiveRecord 模型添加一个搜索方法
module ActiveRecordSearch
  # 查询你的 ActiveRecord 模型。
  #
  #   Post.search 'foo', [:title, :summary]
  #   => [#<Post>, #<Post>, #<Post>]
  #
  def search(query, fields, options = {})
    find :all, options.merge(:conditions => [[fields].flatten.map { |f|
        "#{f} LIKE :query"}.join(' OR '), {:query => "%#{query}%"}])
  end
end
```

> 13 “猴子补丁”（"Monkey Patching"）是一个由 Python 程序员创造的术语，用于描述利用语言的动态性在运行时修补核心语言特性。这个术语在 Python 社区中带有贬义色彩，但在 Rubyist 中却被自豪地使用。



## 特殊的 init.rb 变量

init.rb 可以访问 Rails 初始化器设置的一些变量：

- `directory` 是插件在你系统上的完整路径。
- `name` 存储插件的名称，该名称取自其目录名。
- `loaded_plugins` 是当前已加载插件的集合。
- `config` 包含对当前配置对象的引用。

install.rb 是另一个特殊的插件文件。它在插件安装后立即运行。我喜欢用这个来打印 README 文件的内容：

```
puts IO.read(File.join(directory, 'README'))
```

注意：install.rb 功能目前需要 Edge Rails，并将在 Rails 1.1 中提供。

既然你已经创建了你的库，你需要编写 Rails 用于引导插件的代码。你的插件的 init.rb 文件总是在你的 Rails 应用程序初始化过程的最后一步运行。正是在这一点上，你可以执行加载插件的步骤。我们不仅需要加载 ActiveRecordSearch 模块，还需要用它来扩展 ActiveRecord::Base。这里使用 extend() 而不是 include()，因为 search() 方法需要是你的模型的一个类方法（而不是可以在模型实例上调用的实例方法）。

```
require 'active_record_search'
ActiveRecord::Base.extend ActiveRecordSearch
```

现在这个插件存在了，每个安装了它的应用程序的每个模型都将神奇地拥有一个 search() 方法，可以匹配模型中的一个或多个字段。

## 讨论

插件在 Rails 社区中正迅速获得关注。它们为开发者提供了一个便捷的平台来分发可能由于这样或那样的原因不适合在 Rails 中使用的功能。以下是一些常见示例：

- 通过 Acts 提供的自定义 ActiveRecord 功能（例如内置的 acts_as_list()）。
- 作为 RHTML 替代品的新 ActionView 模板。
- 提供输出压缩、请求过滤等功能的控制器过滤器。
- 与外部产品或服务集成的帮助器。

### 另请参阅
- 学习如何创建插件的最佳方法是查看现有插件。Rails Wiki 包含一个插件列表，网址为 http://wiki.rubyonrails.org/rails/pages/Plugins。核心开发者的插件也可在 http://dev.rubyonrails.org/svn/rails/plugins/ 获取。

## 秘密 URL

配方 53

### 问题

有时，你需要限制对某个资源的访问——无论是 URL、电子邮件地址还是即时通讯地址——而使用普通的用户名/密码认证机制既不方便也不实际。一个常见的例子是 RSS 订阅源。你不想要求用户名和密码，因为你的聚合器可能不支持这种认证。或者你可能正在使用公共的 RSS 聚合服务，如 My Yahoo 或 Bloglines，并且（可以理解地）不愿意输入你的用户名和密码。

另一个常见例子是帐户激活链接。用户注册你的网站，你发送一封电子邮件确认，以确保他们至少可以追溯到那个电子邮件地址。你想给他们一个从电子邮件回到网站的简单方法，所以你给了他们一个简单的激活链接。

那么，如何在消除对用户名和密码需求的同时保护这些资源呢？

### 解决方案

这个问题的一个常见解决方案是生成一个混淆的 URL，该 URL 将某人直接登录到帐户或允许他们访问受保护的资源。

让我们来看一个简单的例子。想象我们正在为一个更大的应用程序开发一个简单的消息传递模块。该应用程序为每个用户提供一个收件箱。应用程序用户然后可以在我们更大的应用程序的上下文中发送和接收简单的消息。

这是我们的用户一直要求的一个不错的功能，但实际上，这是（除了他们的电子邮件和其他网站之外）用户为了跟上信息流必须去的另一个地方。为了抵消这个问题，我们决定设置一个简单的 RSS 订阅源，允许每个用户跟踪他或她的收件箱。

我们可以使用第 201 页上配方 51，用 RSS 联合你的站点 中的说明轻松地为每个收件箱创建一个订阅源。现在的问题是这些消息是私有的，因此需要保护。但我们可能无法让我们的 RSS 聚合器与用户名和密码一起工作。因此，我们将生成一个混淆的 URL 来访问这些订阅源。

首先让我们看看描述用户、他们的收件箱以及这些收件箱中消息的数据库模式。这是定义它的迁移文件：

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

这是一个简单的模型。用户有收件箱，收件箱有消息。模型中唯一不寻常的部分是第 9 行，为收件箱表定义了 access_key 列。这是我们将使用的魔力钥匙，它允许我们的用户在没有用户名和密码的情况下访问应用程序的特定部分。

我们将使用标准的 Rails 模型生成器来创建 User、Inbox 和 Message 模型。以下是声明了关联的模型：

```
SecretURLs/app/models/user.rb
class User < ActiveRecord::Base
  has_one :inbox
end

SecretURLs/app/models/inbox.rb
class Inbox < ActiveRecord::Base
  has_many :messages
end

SecretURLs/app/models/message.rb
class Message < ActiveRecord::Base
  belongs_to :inbox
end
```

现在我们如何填充收件箱的 access_key？由于每个收件箱都需要一个，我们可以在创建收件箱时填充它。确保这一点发生的最可靠方法是在模型的 before_create() 方法中定义它。这样，无论何时创建 Inbox，我们都可以设置 access_key，而无需记住在我们的调用代码中设置它。这是新的 inbox.rb：

```
SecretURLs/app/models/inbox.rb
class Inbox < ActiveRecord::Base
  has_many :messages
  before_create :generate_access_key
  def generate_access_key
    @attributes['access_key'] = MD5.hexdigest((object_id + rand(255)).to_s)
  end
end
```

在 Inbox 的 before_create() 回调中，我们创建一个随机访问密钥并分配该属性。然后 ActiveRecord 的实例创建生命周期运行其过程，Inbox 被保存——包括访问密钥。

在这个例子中，我们使用 Ruby 分配的 object_id 和一个随机数创建了一个随机访问密钥。不能保证访问密钥是唯一的，理论上这可能是一个问题。要获得更可靠的唯一 ID，请参见 Bob Aman 的 UUIDTools 库¹⁴。

现在每个 Inbox 都有其自己的混淆访问密钥。剩下的就是为 Inbox 的 RSS 订阅源设置访问控制，允许持有正确密钥的人通过。

我们将假设订阅源设置在一个单独的 FeedController 中，没有应用任何认证或授权（这些应该应用于，例如，InboxesController，这是将 RSS 订阅源放在自己的控制器中的一个很好的理由）。我们可以通过 before_filter() 在 Inbox 订阅源上设置安全检查。这是（简化的）FeedController：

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

before_filter() 调用告诉 ActionController，每当请求 inbox() 操作时，都要运行 authenticate_access_key()。authenticate_access_key() 查找具有匹配访问密钥的 Inbox，然后验证返回的 Inbox 是否是用户请求的那个。如果没有 Inbox 匹配，则引发错误。否则，请求继续，RSS 订阅源被渲染。

编号为 5 的收件箱的订阅源 URL 看起来像这样：http://localhost/feed/inbox/5?access_key=b6dac5f56b3f32b692f9828b12c04d47。我们可以在我们的视图中使用以下代码生成此订阅源的 URL（以便我们的用户可以订阅）（假设我们有一个可用的 @inbox 实例变量）：

```
<%= url_for :controller => 'feed',
           :action => 'inbox',
           :id => @inbox,
           :access_key => @inbox.access_key
%>
```

¹⁴ http://rubyforge.org/projects/uuidtools/

### 另请参阅
- 要使混淆的 URL 在视觉上不那么刺眼，请参见配方 36，*使你的 URL 有意义（且美观）*，第 137 页。



## 技巧与窍门

## 食谱 54

### 快速检查会话内容

开发过程中，会话数据有时会出现异常。不幸的是，当 Rails 中的会话数据出现问题时，很容易让人束手无策。此时，能够从控制台检查会话内容会非常有帮助。

默认情况下，Rails 会话是以 Marshal 编码的 Ruby 对象形式存储在文件系统中的。在 Rails 1.0 中，其默认位置是 `/tmp`，但从 Rails 1.1 开始，如果应用根目录下存在 `tmp` 目录，会话将存储在该目录下。

我使用以下脚本来打印 `/tmp` 目录中所有会话文件的内容。当情况变得混乱而我摸不着头脑时，我就知道该运行这个脚本了。

```
# DumpingSessionContentsDuringDevelopment/script/dump_sessions
#!/usr/bin/env ruby
require 'pp'
require File.dirname(__FILE__) + '/../config/environment'
Dir['app/models/**/*.rb'].each{|f| require f}
pp Dir['/tmp/ruby_sess*'].collect {|file|
  [file, Marshal.load(File.read(file))]
}
```

你可以这样调用它：

```
chad> ruby script/dump_sessions
[["/tmp/ruby_sess.073009d69aa82787", {"hash"=>{"flash"=>{}}}],
 ["/tmp/ruby_sess.122c36ca72886f45", {"hash"=>{"flash"=>{}}}],
 ["/tmp/ruby_sess.122f4cb99733ef40", {"hash"=>
   {:user=>#<User:0x24ad71c @attributes={"name"=>"Chad", "id"=>"1"}>,
    "flash"=>{}}}]
]
```

Mike Clark 建议你也可以从 ActiveRecord 会话存储中导出会话。他提供了以下 Rake 任务来为你完成这项工作。

```
namespace :db do
  namespace :sessions do

    desc "Dumps the database-backed session data"
    task :dump => [:environment] do |t|
    require 'pp'
    Dir['app/models/**/*.rb'].each{ |f| require f }
    sessions = CGI::Session::ActiveRecordStore::Session.find_all
    sessions.each do |session|
      pp session.data
    end
    end
  end
end
```

## 食谱 55

### 在多个应用程序间共享模型

### 问题

你有一套模型需要在多个 Rails 应用程序中使用。这些 Rails 应用程序功能不同，但使用相同的数据库和模型逻辑。

### 解决方案

当然，你可以将模型安装为常规的 Ruby 库或 RubyGems。这需要将它们放在 Ruby 的 `$LOAD_PATH` 中的某个位置，这样就可以通过常规的 `require()` 调用访问它们。你可以将 `require()` 调用添加到你的 `config/environment.rb` 文件中，这样你的应用程序就能访问这些模型了。

但这在开发过程中不是一个非常实用的解决方案。Rails 使用了很多巧妙的机制来确保你不需要在每次修改代码时都停止并重新启动开发 Web 服务器。你会发现，使用 `require()` 方法会导致代码无法正确重新加载。而切换到每次都会重新加载文件的 `load()` 方法，在生产环境中效率低下。

你也不希望每次修改模型后都重新安装它们。最方便的方式是，你开发模型的地方，也是你的应用程序开发环境查找它们的地方。

这个问题最简单的解决方案（如果你的系统支持的话）是使用符号链接。假设你的模型位于目录 `~/development/rails/shared_models/` 中，而你的应用程序位于目录 `~/development/rails/app1` 和 `~/development/rails/app2` 中。你可以从 `~/development/rails/app1/app/models` 创建一个指向 `../../shared_models` 的符号链接。那么，如果 `~/development` 是你的源代码控制树的根目录，检出这三个项目将始终得到正确的模型路径，因为我们在链接中使用了相对路径名。

如果你使用 Subversion 进行版本控制，一个更干净、更跨平台的方法是使用 Subversion 的 `svn:externals` 属性将你的 `app/models` 目录指向一个外部仓库路径。例如，如果你的模型在仓库 `http://railsrecipes.com/svn/shared_models` 中管理，你可以通过切换到你的应用目录并输入以下命令来更改你的应用程序的模型目录以引用它：

```
svn propset svn:externals "models http://railsrecipes.com/svn/shared_models" .
```

将来对应用程序代码的更新（通过 `svn up`）也会拉取共享模型代码的更新。此外，如果你在 `app/models` 下修改了代码，你可以直接从那里提交，它会更新你的共享仓库。

最后，你可以将模型安装为 Rails 插件。你最初可以使用 Rails 生成器生成插件结构：

```
chad> ruby script/generate plugin shared_models
       create  vendor/plugins/shared_models/lib
       create  vendor/plugins/shared_models/tasks
       create  vendor/plugins/shared_models/test
       create  vendor/plugins/shared_models/README
       create  vendor/plugins/shared_models/Rakefile
       create  vendor/plugins/shared_models/init.rb
       create  vendor/plugins/shared_models/lib/shared_models.rb
       create  vendor/plugins/shared_models/tasks/shared_models_tasks.rake
       create  vendor/plugins/shared_models/test/shared_models_test.rb
```

然后，你可以将你的模型文件直接放在目录 `vendor/plugins/shared_models/lib` 下。作为插件分发的代码会通过常规的 Rails 重新加载机制自动重新加载。

当共享模型仅代表每个应用程序所需模型的一个子集时，将你的共享模型安装为插件是一个非常好的选择。例如，如果你有一个管理应用程序和一个面向消费者的应用程序，它们都需要操作相同的核心数据，你可以将那些核心模型作为插件分发，同时允许每个专门化的应用程序拥有自己的 `app/models` 目录及其特定于应用程序的模型。

为了方便安装这些模型，你可以使用内置的 Rails 插件安装器，并将你的模型存放在 Subversion 仓库或可通过 HTTP 访问的目录中。

#### 另见

-   关于制作 Rails 插件的更多信息，请参阅第 209 页的食谱 52 *制作你自己的 Rails 插件*。

## 食谱 56

### 为你的应用程序生成文档

Ruby 自带一个强大的文档系统，称为 RDoc。如何使用 RDoc 为你的应用程序及其依赖项生成并浏览文档呢？

你可能首先想要有文档的是 Rails 本身。如果你使用 RubyGems 安装了 Rails，你总是可以使用 `gem_server` 命令来访问你所有已安装 Rails 版本（以及系统上所有其他 gem！）的文档。

只需运行 `gem_server`，然后将你的 Web 浏览器指向 http://localhost:8808。如果你需要在不同的端口运行它，你可以使用 `-p` 选项设置端口：`gem_server -p 2600`。你将看到所有已安装 gem 的列表，你可以点击 gem 来浏览其文档。

如果你运行的是 Edge Rails（食谱 50 *在边缘（Rails 开发的边缘）上生活*，第 197 页），你可以使用内置的 Rake 任务 `doc:rails` 来生成文档。生成的 HTML 将进入 `doc/api`。这特别有用，因为官方网站没有为不断发展的 Rails 主干维护最新的文档。如果你愿意，你可以通过将 `template` 环境变量设置为相关模板的名称来更改所使用的 RDoc 模板。

如果你使用一个或多个插件，你可以使用 `rake doc:plugins` 为它们生成 HTML 文档，文档将存放在 `doc/plugins/每个插件名称`（为你安装的每个插件设置一个目录）中。

最后，你可以使用 `rake doc:app` 为*你自己的*应用程序生成文档。可以预见，它会将生成的文档存储在 `doc/app` 中。

## 处理上传的图片

**贡献者**
本食谱由 Bruce Williams 撰写。

**问题**
你正在规划一个图片上传功能，并希望你的应用程序能将大图片调整为缩略图以供查看。

**所需材料**
对于这个食谱，你需要 RMagick，它是 ImageMagick/GraphicsMagick 的 Ruby API。一旦你安装了 ImageMagick/GraphicsMagick（以及头文件），只需安装这个 gem：

```
bruce> sudo gem install rmagick
```

**解决方案**
假设我们正在实现一个小型个人画廊应用程序来存储家庭照片。我们不打算在这里存储很多信息——只需要名称、描述和图像文件本身。
让我们直接进入代码。首先，上传表单：

```
<% form_for :image, @image, :url=> {:action => 'create'}, :html=>{:multipart=>true} do |f| %>
  <label for='image_name'>Name:</label>
  <%= f.text_field :name %><br/>
  <label for='image_file_data'>Image File:</label>
  <%= f.file_field :file_data %><br/>
  <label for='image_description'>Description:</label><br/>
  <%= f.text_area :description, :cols => 80, :rows => 5 %><br/>
  <%= submit_tag "Save" %>
<% end %>
```

> 不要在你的表单中忘记使用 `:multipart => true`，否则什么都不会被上传。

注意我们没有使用 `file_field_tag()`；`file_data` 参数最终可以通过 `params[:image][:file_data]` 访问，并且不会从控制器那里得到任何特殊处理：



def create
  @image = Image.create params[:image]
end

控制器代码极其简单。图像存储和处理的细节被妥善地封装在Image模型中，这正是它们应该在的位置：

```ruby
# ProcessingImages/app/models/image.rb
require 'RMagick'
class Image < ActiveRecord::Base
  DIRECTORY = 'public/uploaded_images'
  THUMB_MAX_SIZE = [125,125]

  after_save :process
  after_destroy :cleanup

  def file_data=(file_data)
    @file_data = file_data
    write_attribute 'extension',
                    file_data.original_filename.split('.').last.downcase
  end

  def url
    path.sub(/^public/,'')
  end

  def thumbnail_url
    thumbnail_path.sub(/^public/,'')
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
    File.open(path,'w') do |file|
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

其基本思想是，`Image.create()`会调用`file_data=()`方法，设置`@file_data`以及稍后需要保存的扩展名属性。图像对象被保存到数据库，随后调用`process()`方法。`process()`方法首先会进行一些清理工作，确保存储图像的目录存在，并移除该图像对象可能已存在的任何旧文件（在更新情况下）。完成后，`process()`方法便执行其真正使命——保存全尺寸图像及其相关的缩略图。

模型的其余部分是为了提供便利——提供用于在视图中查找图像文件路径和URL的方法。其余重要的代码是`cleanup()`方法，当模型实例被销毁时调用。当`Image`记录被销毁时，我们大概不再需要其关联的文件了。

> **讨论**
>
> 这只是实现方式之一。需要记住的主要点是，模型应该负责处理保存、处理和移除其相关文件的细节——而不是控制器。

在`after_save`钩子中处理文件的基本概念适用于许多其他应用。你可以使用同类型的钩子来处理文档转换或任何其他模型维护任务。

在本Recipe中，我们仅仅触及了RMagick功能的皮毛。欲了解更多关于RMagick的信息，请查阅其网页：http://rmagick.rubyforge.org。

### 另请参阅

* 你可能想看看Sebastian Kanthak的"file_column"插件，它将此类型功能与一些模板辅助方法和小型框架封装在一起。我们选择在此处从头实现自己的recipe以演示这些概念。如果你需要比此处介绍的更高级的功能，"file_column"可能是一个不错的起点。

你可以在 http://www.kanthak.net/opensource/file_column/ 找到"file_column"。

## 提示与技巧 Recipe 58

## 轻松对事物列表进行分组

Rails 1.1 包含了两个新方法，虽然小巧但功能强大，使处理列表变得更加容易。`Enumerable#group_by()` 和 `Array#in_groups_of()` 这两个方法解决了Web开发中经常出现的两个问题。

首先是 `Enumerable#group_by()`：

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

`group_by()` 接受一个返回分组值的代码块，并返回一个Hash，其中初始列表中的所有项目都根据 `group_by()` 代码块返回的值进行分组归类。

然后，如果你试图构建一个条目数量可变的网格（grid），新的 `Array#in_groups_of()` 方法将使你的工作轻松很多。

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

`Array#in_groups_of()` 将一个数组划分为由其第一个参数指定大小的组，并将这些组传递给代码块进行处理。默认情况下，`in_groups_of()` 使用 `nil` 来填充组中的空单元格。你可以选择向调用添加第二个参数，该参数将使方法使用提供的实参进行填充。

*专为 Hilario Vega Coronel 准备*

## Recipe 59

## 追踪谁做了什么

> **致谢**
> 感谢 Dave Thomas 提供了这个 recipe 的灵感。

> **问题**
> 你的应用程序包含敏感信息，出于审计目的，你需要追踪谁在何时更改了这些信息。无论是那些爱发牢骚的用户（错误地）抱怨你的应用程序更改了他们的数据，还是为了遵守政府法规，在许多情况下你可能都需要审计跟踪（audit trail）。
>
> 如何在不使应用程序的实际代码因日志记录语句而变得混乱的情况下创建此审计跟踪？

> **解决方案**
> 如果你想以一种解耦的方式观察模型的更新，ActiveRecord observers（观察者）是一个很好的选择。但是，如果你需要在更新发生时访问会话状态或其他控制器级别的数据元素，观察者（正确地）无法访问这些信息。
>
> 这就是应用程序审计的困境。Web应用程序中的“谁”通常存储在Session中。而如果你希望保持应用程序的整洁，就不应该将Session与模型层耦合。
>
> 这就引入了 `ActionController::Cache::Sweepers`。这些妙物（beauties）旨在用于在缓存页面的底层数据更新时清除应用程序的页面缓存。但是，如果你退一步，用开放的心态审视它们，它们实际上只是松耦合的观察者，弥合了应用程序的模型层和控制器层。
>
> 缓存清除器（Cache sweepers）可以以与 ActiveRecord observers 相同的方式观察你的 ActiveRecord 模型。但是当它们的回调被调用时，它们能够访问正在处理请求的已实例化的控制器！

让我们用一个简单的例子来演示。我们将创建一个用于管理人们智商测试结果的简单系统。为了系统安全，我们将使用第121页的 Recipe 31, *Authentication*（认证）中的认证实现。下面是一个实现简化了的应用程序模式的迁移。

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

为了演示，在应用此迁移后，让我们继续为 `Person` 类型的对象生成脚手架（scaffolding）：

```
chad> ruby script/generate scaffold Person
exists  app/controllers/
exists  app/helpers/
exists  app/views/people
exists  test/functional/
dependency model
  exists    app/models/
  exists    test/unit/
  exists    test/fixtures/
  create    app/models/person.rb
  ...
```

现在我们有了一个简单的模型和一组用于管理该模型的操作。按照第121页 Recipe 31, *Authentication*（认证）中的说明，我们将在 `app/controllers/application.rb` 中为应用程序添加认证，这样我们现在不仅可以限制某些人员的访问权限，还可以找出*谁*在执行操作。

现在我们将创建一个简单的 `Cache::Sweeper`，它将观察 `Person` 实例的更改并将这些更改记录到数据库中。我们将把该类命名为 `AuditSweeper`，并将其放在 `app/models/` 目录中。它的样子如下：

class AuditSweeper < ActionController::Caching::Sweeper
  observe Person

  def after_destroy(record)
    log(record, "DESTROY")
  end

  def after_update(record)
    log(record, "UPDATE")
  end

  def after_create(record)
    log(record, "CREATE")
  end

  def log(record, event, user = controller.session[:user])
    AuditTrail.create(:record_id => record.id,
                      :record_type => record.type.name,
                      :event => event,
                      :user_id => user)
  end
end

如果你曾使用过ActiveRecord回调，你会认出以“after_”开头的这三个方法。它们在该观察器所监视的模型上发生上述三个命名事件后被调用。注意，我们需要使用后置过滤器（after filters）而非前置过滤器（before filters），这样我们才能获取到新创建记录的ID——这些ID直到初始保存后才会被设置。如第2行所示，这个观察器监视的是Person模型。

这个观察器的主要工作是在`log()`方法中完成的。对于Person的每次变更，`log()`方法都会创建一条`AuditTrail`记录，记录下谁执行了更改、修改了哪条记录以及采取了何种操作（更新、创建或销毁）。注意，我们通过`Cache::Sweeper`的`controller()`属性从会话中获取用户信息，该属性返回处理当前请求的控制器实例。

你可能想知道这个`AuditTrail`模型从何而来，以及它将数据存储在哪里。问得好，因为我们还没有创建它。现在让我们来创建。

以下是定义其结构的迁移文件：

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

然后我们为这个结构生成一个ActiveRecord模型。生成的类足以满足我们的需求。

```
chad> ruby script/generate model AuditTrail
exists  app/models/
exists  test/unit/
exists  test/fixtures/
create  app/models/audit_trail.rb
create  test/unit/audit_trail_test.rb
create  test/fixtures/audit_trails.yml
```

应用新的迁移后，我们就可以使用观察器创建`AuditTrail`记录了。但是我们的`PeopleController`还不知道观察器的存在，因此保持原样的话，它永远不会被调用。要让`PeopleController`启用观察器，我们可以在脚手架生成的`app/controllers/people_controller.rb`文件的顶部添加以下一行：

```ruby
# KeepingTrackOfWhoDidWhat/app/controllers/people_controller.rb
cache_sweeper :audit_sweeper
```

最后，要尝试这个功能，我们需要确保启用了缓存。尽管从技术上讲我们并没有*真正*进行缓存，但我们的审计机制依赖于Rails的缓存代码，而Rails在开发环境下的默认设置是关闭缓存。要开启它，请编辑你的`config/environments/development.rb`文件，找到以`config.action_controller.perform_caching`开头的那行代码。将其值设置为`true`，如果本地服务器正在运行，则需要重启。

> 因为我们审计代码使用了Rails的缓存机制，我们最终可能会在开发环境中开启*真正的*缓存。如果你忘记缓存已开启，这可能导致令人困惑的应用程序行为。在你让缓存观察器工作起来之后，请在开发环境中关闭它，并使用你的单元测试和功能测试来确保随着应用程序的发展，它能正常工作。

现在，如果我们通过`PeopleController`创建、修改或删除`Person`记录，新的`AuditTrail`记录将被创建，详细说明进行了什么更改、谁做的以及何时发生的。例如，如果我通过生成的脚手架创建一个名为“Barney”的新Person，我会在Rails控制台中看到类似这样的内容：

```
chad> ruby script/console
Loading development environment.
>> AuditTrail.find(:all)
=> [#<AuditTrail:0x26b6a60 @attributes={"record_type"=>"Person",
"event"=>"CREATE", "id"=>"1", "user_id"=>"2", "record_id"=>"1",
"created_at"=>"2006-03-12 12:31:02"}>]
```

## 讨论

我们目前创建的内容告诉了我们*谁*执行了*什么操作*以及*何时*执行的。但是，在创建或更新的情况下，它并没有告诉我们记录的属性被设置成了什么。

如果我们想要那种详细的日志记录，有多种方法可以实现。由于`audit_trails`表旨在用于跟踪任何类型模型的更改，我们可以为模型数据添加一个文本字段，并通过`ActiveRecord`将其设置为可序列化（为YAML格式）。

# 将您的应用作为一个目录树分发

### 致谢

感谢Tim Case提供了这个技巧的创意。

### 问题

您的应用程序依赖于第三方库。虽然您可以使用RubyGems来安装和管理这些库，但您更倾向于将整个应用程序作为一个自包含的包进行分发。这意味着您应用程序的根目录应包含Rails及其所有组件，以及应用程序可能依赖的任何其他依赖项。

### 解决方案

首先我们处理Rails，因为Rails团队已经为我们解决了这个问题。如果您是通过RubyGems运行，Rails附带了一个Rake任务，可以将所有gem拉取到应用程序的根目录中，这样在初始化应用程序时它们将被自动使用。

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

`freeze_gems()` Rake任务会获取Rails gem并将它们解压到应用程序根目录下的vendor目录中。无论您的应用程序原本会使用哪个版本，解压并冻结的都是那个版本。这通常是您系统上可用的最新版本，不过也可以在`environment.rb`文件中将其硬编码为任何您喜欢的版本。

冻结gem后，您的vendor目录将看起来像这样：

如果您想切换回RubyGems版本（例如，您想升级已冻结的版本），您可以轻松地使用另一个提供的Rake任务来完成：

```
chad> rake unfreeze_rails
(in /Users/chadfowler/topsecretapp)
rm -rf vendor/rails
```

这个任务只是从vendor中移除了rails目录。Rails只需要知道这一点，就会回退到使用系统安装的gem。

那么非Rails库呢？如果您依赖于，比如说，Mike Granger的BlueCloth库来将Markdown<sup>15</sup>文本转换为HTML，您如何将其包含在应用程序的根目录中，以避免在每个可能运行应用程序的系统上都安装它？

Rails是一个Ruby框架，因此有多少种Ruby允许的方法就有多少种实现方式。但是，和大多数Rails任务一样，有一个惯例。惯例是将第三方提供的库放入vendor目录。这就是它被称为“vendor”的原因。

在Rails插件（参见第197页的技巧50，《走在（Rails开发的）前沿》）出现之前，将外部库冻结到Rails应用程序中的最佳方法是将它们解压到应用程序的vendor目录中，并编辑`config/environment.rb`将该目录添加到Ruby的`$LOAD_PATH`中。因此，对于BlueCloth，您需要从应用程序的`vendor`目录运行以下命令：

```
chad > gem unpack BlueCloth
Unpacked gem: 'BlueCloth-1.0.0'
```

这将创建一个名为`BlueCloth-1.0.0`的目录，您可以通过在`config/environment.rb`末尾添加以下内容将其添加到应用程序的`$LOAD_PATH`中：

```ruby
$LOAD_PATH.unshift "#{RAILS_ROOT}/vendor/BlueCloth-1.0.0/lib"
```

这使得BlueCloth的`lib`目录中的文件可以被Ruby的`require()`方法使用。

但是大多数应用程序都遵循其目录布局的惯例。而该惯例恰好与Rails插件系统兼容。惯例是它们都倾向于有一个`lib`子目录，该子目录应被添加到加载路径中。Rails插件系统在启动时会自动将所有这样的目录添加到Ruby的加载路径中。

因此，如果您希望安装的库遵循此惯例（BlueCloth就是如此），您可以从应用程序的`vendor/plugins`目录而不是`vendor`目录运行`gem unpack`，并跳过对`config/environment.rb`的修改。

现在您可以将所有这些内容签入源代码控制库，或将其包含在分发应用程序的应用程序存档中，这样应用程序就可以在不设置一堆依赖项的情况下运行。

<sup>15</sup> http://daringfireball.net/projects/markdown/



## 配方 61
添加本地化支持

## 署名

本配方由资深 Ruby 程序员兼设计师 Bruce Williams 编写（他早年曾担任阿拉伯语翻译）。

### 问题

你的应用已经（或即将）在全球范围内使用。你希望它能支持多种语言，并能根据每个用户的区域设置（locale）专门格式化时间、货币等信息。

## 材料

Globalize 插件，可以从你的 Rails 应用根目录安装：

```
bruce> ruby script/plugin install \
http://svn.globalize-rails.org/svn/globalize/globalize/trunk
```

### 解决方案

在这个配方中，我们将以一家专营中东和亚洲食品进口的小型在线商店为例。该商店的客户群主要由非英语母语的中东和亚洲人士组成，因此本地化是必须的。

假设你已经安装了 Globalize 插件，你需要做的第一件事是生成它的迁移文件。如果你需要全套语言的数据，请执行：

```
bruce> ruby script/generate globalize
```

如果你只需要支持较少几种常用语言，可以向命令传递一个额外的参数 `tiny`。

现在，要设置 Globalize 所需的表和数据，只需像往常一样运行迁移即可：

```
bruce> rake migrate
```

接下来，你需要在 `config/environment.rb` 中设置你的基础语言和默认区域设置。你可以在文件末尾的任意位置添加此内容。对于一个在美国的英语使用者，应该是：

```ruby
include Globalize
Locale.set_base_language 'en-US'
Locale.set 'en-US'
```

恭喜，你已经准备好开始翻译了！
مرورك! أنت مستعد

现在，让我们深入这个小型杂货店应用，将注意力转向设置用户的语言/区域设置。我们将允许用户通过两种方式完成：

- 在用户登录时设置（针对登录后才浏览产品的用户）
- 允许未登录的用户手动设置（针对想先浏览产品，在结账前才创建或登录账户的用户）

我们将使用这两种方法来设置一个会话变量，并通过一个 `before_filter` 在每个请求中调用 `Locale.set()`。这涉及向 `AccountsController`（我们处理认证的控制器）添加代码以处理设置会话变量，并在 `ApplicationController` 中添加一个 `before_filter`，以便在每次请求时使用 `Locale.set()` 来设置区域设置。

这是 `AccountsController`；我们在这里所做的就是在 `login` 和手动 `change_locale` 操作中设置会话变量。

```ruby
# app/controllers/accounts_controller.rb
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

这里没什么特别的。在 `login` 中，我们只是使用了用户存储的区域设置值，而在 `change_locale` 中，我们使用了一个 CGI 参数。现在让我们看看 `ApplicationController` 中的 `before_filter`，它将在每次请求期间实际处理设置区域设置。

```ruby
before_filter :set_locale

def set_locale
  Locale.set session[:locale] unless session[:locale].blank?
  true
end
```

这样，我们就有了一套可以处理区域设置选择的可运行系统。接下来事情开始变得有趣。

预览本地化实用性最简单的方法可能是在视图中；我们稍后会深入模型部分。

Globalize 提供了一些易于使用的字符串方法来处理视图翻译；`translate()` 和 `t()`（后者只是别名）用于简单翻译，而 `/()` 则用于类似 printf 的功能。以下是我们应用程序中的几个示例：

```erb
<% unless params[:search].blank? %>
  <p><%= "Found %d products." / @products.size %></p>
<% end %>
```

对于快速、简便的小段翻译，请使用 `t()` 方法。我们在客户管理订单的页面上使用它：

```erb
<%= link_to "Remove".t, :action => 'remove', :id => item.product_id %>
```

事实上，`String#/( )` 只是 `String#translate()` 的语法糖，并为你预设了一些参数。更多细节请查看 Globalize 的 `core_ext.rb`。

提供区域设置友好的日期和货币版本也很简单，这要归功于 `loc()` (`localize()`) 方法。

```erb
<%= Time.now.loc "%H:%M %Z" %>
```

所以，翻译视图确实很容易。由于翻译本身存储在 `globalize_translations` 表中，所以只需要搭建一些脚手架来编辑它们即可。

现在，在我们的小型杂货应用中，我们将要显示的大部分内容都是模型数据；我们的产品。为了使其真正成为一款国际化的应用程序，我们也必须能够翻译模型上的属性。如果只有看图片才能知道你在买什么，那么“下单”按钮有25种语言版本是没有意义的。

好消息，这正是 Globalize 真正大放异彩的地方。让我们快速看一下我们的 Product 模型示例。

```ruby
class Product < ActiveRecord::Base
  translates :name, :description
end
```

`translates()` 方法调用告知 Globalize 它将处理 `name()` 和 `description()` 属性的翻译。现在让我们看看如何通过添加一个新产品来保存具有多个翻译的模型。

```ruby
Locale.set 'en-US'
prod = Product.create(:name => "Taj Mahal Tea",
                      :description => "A black tea from Assam")
Locale.set 'ar-LB'
prod.name = "شاي تاج محل"
prod.description = "شاي أسود من آسام"

prod.save
```

如你所见，`Locale.set` 非常重要。当一个模型的属性由 Globalize 处理时，Globalize 会将对这些属性的任何赋值解释为当前区域设置下的翻译。Globalize 通过使用 `globalize_translations` 表并在幕后巧妙地重写 `ActiveRecord::Base` 的一些内部方法（如 `find()`）来简化此过程；如果你使用 `find_by_sql()`（它没有被重写），就需要记住这个细节。

> 传递给 `Locale.set` 的区域设置名称由语言代码（来自 `globalize_languages`）和国家代码（来自 `globalize_countries`）组成。这是



## 技巧与窍门

### 食谱 62

### 控制台是你的朋友

从其他平台迁移到 Rails 的最佳体验之一，就是 `script/console` 命令。在开发 Rails 应用时，养成始终打开一个控制台窗口的习惯是非常有益的。它不仅是开发过程中探索的强大工具，也是生产环境中管理的利器。

```
chad> ruby script/console
Loading development environment.
>>
```

当需要查询应用数据时，与其直接连接数据库，不如从控制台中直接使用模型，而不是在数据库服务器的监控控制台中输入 SQL。你在 Rails 控制台中体验到的行为与最终用户将体验到的更为接近，因为你使用的是相同的代码：

```
>> Person.find_by_first_name("Chad").email
=> "chad@chadfowler.com"
```

总是忘记数据表的列名？直接查询即可：

```
>> Calendar.column_names
=> ["id", "creator_id", "description", "org_id"]
```

如果你的 Ruby 编译时支持 readline¹⁶，你可以使用 Tab 键自动补全类名和方法名。输入方法名的一部分，按下 Tab 键，你就会看到所有匹配方法名的列表。谁还需要 IDE？！

如果你在反复操作同一个类或对象，你可以将会话的作用域切换到该对象，这样所有的方法调用都会隐式地发送到该对象：

```
>> me = Person.find_by_first_name("Chad")
...
>> irb me
>> name
=> "Chad Fowler"
>> email
=> "chad@chadfowler.com"
```

> ¹⁶要检查是否支持，请输入 `ruby --readline -e 'p Readline'`。如果 Ruby 回显 "Readline"，那就表示支持！

只需输入 `exit` 即可返回到原始上下文。

如果你修改了模型或支持类，并希望这些更改在当前运行的控制台中生效，你无需退出并重启它。在 Rails 1.0 中，`Dispatcher.reset_application!()` 会触发类重新加载。Rails 1.1 则更简单，使用 `reload!()` 即可。

说到 Rails 1.1，控制台现在提供了一个隐式变量 `app`，它是 `ActionController::Integration::Session` 的一个实例。你可以直接在它上面调用方法，就像在真实的集成测试<sup>17</sup>中一样。

```
>> app.get "/"
=> 302
>> app.follow_redirect!
=> 200
```

> ¹⁷参见 **第157页** 的食谱 **43**，*跨多个控制器测试*。

### 自动保存表单草稿

**致谢**

感谢读者 David Vincelli 提供本食谱的创意。

**问题**

有些表单需要花费很长时间来填写。作为应用开发者，我们尝试通过在设计中做出更用户友好的选择来尽可能地减少这种情况，但有时我们无能为力。例如，电子邮件系统、留言板和博客系统本质上都涉及在提交表单前进行大量数据输入。当我要发布一篇全世界都能看到的帖子时，我希望在点击“提交”之前确保它完美无缺。

但是，在保存之间输入所有这些内容让我非常紧张。这也让你的用户感到紧张。如果你的浏览器崩溃或断电导致电脑关机怎么办？你会丢失你的工作。我不知道你怎么想，但在我花了十分钟输入一些东西却丢失它之后，我不想再重来一遍。这令人沮丧且打击积极性。

这不是我们希望用户拥有的那种负面体验。我们如何才能赋予他们在完全提交表单之前保存一份快速、未发布草稿的能力？更好的是，我们如何为他们做到这一点，让他们甚至不需要记住点击“保存草稿”？

**解决方案**

在这个食谱中，我们将创建一个快速而简单的模型来代表一个博客系统。博客文章包含作者、标题、正文和一个显示创建日期的时间戳。以下是定义该架构的 ActiveRecord 迁移：

```
AutomaticallySaveADraft/db/migrate/001_add_posts_table.rb
def self.up
    create_table :posts do |t|
        t.column :author, :string
        t.column :title, :string
        t.column :body, :text
        t.column :created_at, :datetime
    end
end

def self.down
end
```

我们将使用默认生成的模型来支持这个架构：

```
chad> ruby script/generate model Post
        exists  app/models/
        exists  test/unit/
        exists  test/fixtures/
        create  app/models/post.rb
        create  test/unit/post_test.rb
        create  test/fixtures/posts.yml
```

为了尽可能减少用户的痛苦，我们将使用 Ajax 异步保存草稿。因此，请记得包含 Rails 内置的 JavaScript 文件。我通常将它们放在应用程序布局的 `<head>` 标签中：

```
<%= javascript_include_tag :defaults %>
```

我们将生成一个名为 `PostsController` 的控制器来处理博客文章。然后，我们将为创建新消息创建一个简单的动作和表单。这个动作将处理新 Post 表单以及将 Post 保存到数据库的表单回调：

```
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

这应该是一个相当熟悉的模式，除了 `session[:post_draft]` 这个会话变量。我们马上会讲到它，但你可能已经能开始猜测发生了什么。

这是相关的视图。这个视图使用了新的 Rails 1.1 `form_for()` 方法。如果你没有使用 Rails 1.1 或更高版本，你需要调整它以使用旧式的 Rails 表单辅助方法。

```
AutomaticallySaveADraft/app/views/posts/new.rhtml
<% form_for :post, @post,
           :url => { :action => "new" },
           :html => {:id => 'post_form'} do |f| %>
  Title: <%= f.text_field :title %><br/>
  Body: <%= f.text_area :body %><br/>
  <%= submit_tag "Save Post" %>
<% end %>
<div id='draft-message' style='color:red;'>
</div>
<%= observe_form 'post_form',
                 :url => {:action => 'save_draft'},
                 :update => 'draft-message',
                 :frequency => 30   %>
```

这并不是一个特别的表单。有趣的是表单定义之后的代码。我们有一个名为 `draft-message` 的空 `<div>` 标签和一个表单观察器，它会使用结果更新这个 `<div>`。每隔 30 秒，表单的内容就会被发送到这个动作：

```
AutomaticallySaveADraft/app/controllers/posts_controller.rb
def save_draft
  session[:post_draft] = Post.new(params[:post])
  render :text => "<i>draft saved at #{Time.now}</i>"
end
```

简单而有效。`save_draft()` 动作将会话中保存的表单内容作为 Post 对象存储，然后渲染一条消息（填充了我们之前空的 `draft-message` HTML `<div>`），提醒用户草稿已保存。

回顾我们的 `new()` 动作，我们可以看到以下行在会话中存在该 Post 对象时使用它，否则实例化一个新的：

```
@post = session[:post_draft] || Post.new
```

当最终提交 Post 时，`new()` 动作会将其从会话中清除。

现在你可以加载表单，输入一些想法，然后等待草稿消息出现。现在在提交表单之前可以安全地去浏览网页了。你可以返回它，你的所有思绪仍然在那里，准备向世界发布。



## 食谱 64

## 验证非 ActiveRecord 对象

### 问题

你有自己的非数据库支持的模型对象需要验证。你希望重用 ActiveRecord 验证框架来声明这些对象应如何验证。你还希望利用视图中的 `error_messages_on()` 和 `error_messages_for()` 辅助方法。

如何让你的自定义模型对象与 ActiveRecord 验证协同工作？

### 解决方案

ActiveRecord 验证框架是在一个模块中实现的，该模块被混入（mix into）`ActiveRecord::Base`。该模块包含了声明验证、实际执行验证以及管理和报告验证错误消息所需的所有代码。在理想世界中，重用此功能就像这样简单：

```ruby
class MySpecialModel < SomeOtherInfrastructure
  include ActiveRecord::Validations
end
```

遗憾的是，这个世界并不理想，我们无法如此轻松地重用 ActiveRecord 的验证框架。如果你尝试直接使用这些代码，你会发现当 `ActiveRecord::Validations` 被混入 `MySpecialModel` 时，它会尝试对几个我们尚未定义的保存相关方法进行别名设置。此外，由于尝试调用一个或多个动态生成但缺失的方法，调用 `valid?()` 方法时也会失败。

如果你沿着这条错误的路径不断打补丁，你可能会得出以下模块：

```ruby
module Validateable
  [:save, :save!, :update_attribute].each{|attr| define_method(attr){}}
  def method_missing(symbol, *params)
    if(symbol.to_s =~ /(.*)_before_type_cast$/)
      send($1)
    end
  end
  def self.append_features(base)
    super
    base.send(:include, ActiveRecord::Validations)
  end
end
```

将此模块放在 `lib/validateable.rb` 中，你就可以根据需要将其混入你自己的非 ActiveRecord 模型中。现在，就验证和错误报告而言，你的模型与真正的 ActiveRecord 模型几乎没有区别。

下面是一个支持 ActiveRecord 验证的非 ActiveRecord 模型示例。

```ruby
ValidatingNonARObjects/app/models/person.rb
class Person
  include Validateable
  attr_accessor :age
  validates_numericality_of :age
end
```

要触发验证，只需在你的控制器中调用模型的 `valid?()` 方法。此方法将根据对象是否通过验证返回 true 或 false，并填充模型的 `errors()`，以便可以从 ActiveRecord 视图辅助方法中访问它们。

以下是如何在 Rails 控制台中与验证进行交互的示例：

```ruby
chad> ruby script/console
>> person = Person.new
=> #<Person:0x236e180>
>> person.age = "NOT A NUMBER"
=> "NOT A NUMBER"
>> person.valid?
=> false
>> person.errors
=> #<ActiveRecord::Errors:0x236b430 ... @age="NOT A NUMBER", @errors=#<ActiveRecord::Errors:0x236b430 ...>>,
   @errors={"age"=>["is not a number"]}>
>> person.age = 30
=> 30
>> person.valid?
=> true
>> person.errors
=> #<ActiveRecord::Errors:0x236b430 @base=#<Person:0x236e180 @age=30..>>
```

## 讨论

Ruby 如此动态，让我们可以施展许多技巧，让我们的对象随心所欲地行为。这既强大又危险。在这个案例中，我们依赖于对 ActiveRecord 验证支持内部机制的深入了解来使事情运作。这种方法的问题在于，如果 ActiveRecord 的内部行为以不兼容的方式发生变化，我们的验证垫片（shim）就会停止工作。如果你预料到这一点并且知道如何修复，那没问题。如果不是，你可能需要创建自己的验证器。

## 食谱 65

## 简易 HTML 白名单

**致谢**
本食谱由 Beta 版书籍读者 Sean Mountcastle 根据 Koen Eijsvogels 在书籍论坛中发布的想法撰写。

**问题**
你希望允许用户在输入中使用某些 HTML 标签，同时限制所有其他 HTML 标签。这有助于应对诸如用户在你的网站上意外造成格式问题，或更恶意的评论垃圾邮件等问题。

**解决方案**
有两种方法可以实现白名单功能。你可以在收集用户输入时进行过滤，并将过滤后的版本保存到数据库中。或者，你也可以只在显示用户输入的文本时才进行过滤。我们选择后者，因为当出现问题时，保留用户实际输入的记录以便于排查故障要好得多。

我们将通过创建一个可在视图中使用的辅助方法来完成此任务。我们称其为 `whitelist()`。在 `lib/rails_patch/text_helper.rb` 中创建一个新文件，并添加以下代码：

```ruby
EasyHTMLWhitelists/lib/rails_patch/text_helper.rb
module ActionView
  module Helpers
    module TextHelper
      ALLOWED_TAGS = %w(a img) unless defined?(ALLOWED_TAGS)

      def whitelist(html)
        # 仅在绝对必要时执行此操作
        if html.index("<")
          tokenizer = HTML::Tokenizer.new(html)
          new_text = ""

          while token = tokenizer.next
            node = HTML::Node.parse(nil, 0, 0, token, false)
            new_text << case node
                        when HTML::Tag
                          if ALLOWED_TAGS.include?(node.name)
                            node.to_s
                          else
                            node.to_s.gsub(/</, "LT")
                          end
                        else
                          node.to_s.gsub(/</, "LT")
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

此代码将辅助方法直接添加到 `ActionView::Helpers::TextHelper` 模块中，Rails 自带的其他类似辅助方法也在其中定义。这使得该辅助方法可用于我们应用程序中的任何视图。你会注意到此辅助方法使用了 `HTML::Tokenizer` 类。这是一个随 Rails 附带的简单 HTML 解析器。基本流程是，我们解析一段文本（但仅在其似乎包含任何 HTML 标签时），并将任何未列出的 HTML 标签的开头 `<` 符号替换为字符串 "LT"。

现在我们需要使此辅助方法在我们的应用程序中可用。最简单的实现方法是在你的 `config/environment.rb` 文件末尾添加以下行：

```ruby
require_dependency 'rails_patch/text_helper'
```

重启应用程序后，`whitelist()` 应该可以从所有视图中使用。在任何你想对用户数据进行白名单过滤的地方，你都可以调用：

```erb
<%= whitelist(@the_data) %>
```

**讨论**

在本食谱中，我们利用了 Ruby 中的类（以及此处的模块）是开放的这一事实，通过将自己的方法补丁到 Rails 的 `TextHelper` 模块中。这种技术被称为“猴子补丁”（monkey patching）。或者，我们也可以在应用程序的 `application_helper.rb` 文件中定义此辅助方法。两种方法都可行，但以这种方式做使我们能够简单地复制并粘贴单个文件，以便在另一个应用程序中使用。

如果你想允许的标签不仅是锚点和图像，可以在以下行的 `%w()` 中添加额外的标签：

```ruby
ALLOWED_TAGS = %w(a img) unless defined?(ALLOWED_TAGS)
```

**另见**

- 你可以在 Typo 网志的源代码中看到更多关于猴子补丁的示例，它修补了 `ActiveRecord::Base` 以及 `ActionController::Components`。

## 食谱 66

## 为你的动作添加简单的 Web 服务

**问题**
你需要通过 Web 浏览器、XML 服务和 Ajax 请求来访问相同的业务逻辑。如何在同一个动作（action）中干净地支持多组视图逻辑？

- Rails 1.1 或更高版本。

下面是一个简单的动作，用于在数据库中创建一个新的 `Contact` 记录。它遵循保存联系人然后重定向到列出所有联系人页面的相当典型的模式。

```ruby
AddDeadSimpleWebServiceSupportToExistingActions/app/controllers/contacts_controller.rb

def create
  @contact = Contact.new(params[:contact])
  if @contact.save
    flash[:notice] = 'Contact was successfully created.'
    redirect_to :action => 'list'
  else
    render :action => 'new'
  end
end
```

如果客户端发送的是 XML 而不是通常的编码数据怎么办？现在，如果我们想根据访问动作的客户端类型来改变输出，该怎么办？

我们将从第一个问题开始，因为它最简单。我们如何修改这个动作以接受 XML？假设我们有以下 Java 程序从遗留系统向新的 Rails 应用程序发送 POST 请求：

```java
AddDeadSimpleWebServiceSupportToExistingActions/CommandLinePost.java

import java.io.BufferedReader;
import java.net.URLConnection;
```



## 66. 为你的 Actions 添加简单的 Web 服务

```java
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
              OutputStreamWriter wr = new OutputStreamWriter(conn.getOutputStream());
              wr.write(data);
              wr.flush();

          BufferedReader rd = new BufferedReader(new InputStreamReader(conn.getInputStream()));
              String line;
              while ((line = rd.readLine()) != null) {
                  // Imagine this was putting the data back into a legacy Java system.
                  // For simplicity's sake, we'll just print it here.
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

我们如何修改我们的 action 以接受像这样的 XML 输入，并将其解析成我们可以处理的形式？我们不需要这样做。

默认情况下，任何使用 "application/xml" 内容类型进行的 POST 请求，都会由 Rails 内置的 `XmlSimple` 类进行解析，并转换成一个熟悉的哈希（Hash）参数，这些参数将一如既往地通过控制器中的 `params` 方法来访问。Rails 使用非常简单但有效的规则将 XML 转换为哈希。如果你的根元素是（就像本例中）`<contact>`，那么通过 `params[:contact]` 就可以访问一个参数。如果 `<contact>` 标签包含一组子元素，它将被转换为 `params` 列表中的一个数组。否则，就像本例这种情况，它将被转换成一个哈希，其子元素名将作为键。

因此，如果你按照 Rails 预期的方式构建你的 XML，那么参数的填充将完全就像通过 HTML 表单提交的一样。

让我们继续开始时的第二个问题：我们如何根据访问我们 action 的客户端类型来呈现不同的响应？我们可以拼凑一些东西，让不同的客户端传递一个特殊的参数。或者我们可以检查 HTTP USER_AGENT 字段（如果设置了的话）。我们可以根据输入到我们 action 的内容类型来做出判断。

但有一个更简洁的方法。HTTP 规范支持一个名为 "Accept" 的头部字段。在这个字段中，客户端可以列出所有它能够接受的 MIME 类型（在这个上下文中技术上称为"媒体范围"）。所以，举一个简单的例子，浏览器可能会传递像 "text/html,text/plain" 这样的内容，表示这两种格式都可以。

客户端也可以传递通配符，如 "text/*" 甚至 "*/*"。然后服务器负责提供其能够返回的、被请求的最具体类型的内容。客户端也可能在每个内容类型后附加一个参数 `q`，并用分号连接。这被称为"质量"参数，可以用来进一步指定报告的媒体范围的优先顺序。

这种方法的好处在于它按照预期的方式使用了 HTTP 标准。许多 HTTP 客户端支持这种行为，并且很容易在你的 Web 服务客户端中编码一个 "Accept" 头部。缺点是，正如许多标准一样，实现这一点的逻辑会比我们最初简单的 hack 想法复杂得多。

值得庆幸的是，从 Rails 1.1 开始，这个逻辑已经集成到框架中。通过一个新的方法 `respond_to()`，可以轻松地设置一个单一的 action 来响应各种媒体范围，从而响应各种客户端类型。这是我们之前 `create()` action 的一个修订版本：

`AddDeadSimpleWebServiceSupportToExistingActions/app/controllers/contacts_controller.rb`

```ruby
def create
  @contact = Contact.create(params[:contact])
  respond_to do |wants|
    wants.html do
      flash[:notice] = 'Contact was successfully created.'
      redirect_to :action => 'list'
    end
    wants.xml  do
      render(:xml => @contact.to_xml, :status => "201 Created")
    end
    wants.js
  end
end
```

我们 action 的新版本在客户端期望 HTML 时，其行为与上一个版本类似。然而，如果客户端期望 XML，它会将 HTTP 状态码设置为 "201"（这恰当地表示"已创建"），然后使用模型上的新 `to_xml()` 方法向客户端渲染 XML。这个新的 `to_xml()` 方法渲染的 XML 遵循与 XML 输入机制所期望的相同基本约定。由于我们在调用 `render()` 时使用了 `:xml` 选项，响应的内容类型会自动为我们设置为 "application/xml"。

最后，如果客户端期望 JavaScript（就像由 Rails 内置的 Prototype 库生成的异步请求那样），则不会调用特殊的代码，这意味着 Rails 的默认行为生效，该 action 将继续执行并渲染一个名为 "create" 的模板。这对于 Ajax actions 很有用，你希望在这种情况下使用 RJS<sup>18</sup> 模板。

请注意，要使我们的客户端支持此行为，我们必须在客户端程序中添加 "Accept" 头部。以下是设置我们之前示例中的客户端以接受 XML 的 Java 代码：

```java
conn.setRequestProperty("Accept", "application/xml");
```

就是这样！如果我们重新编译 Java 代码并针对我们的 `create()` action 运行它，我们应该会收到一个简洁、可用的 XML 响应。

**讨论**

如果默认的参数解析规则不能满足你的需求，你可以定义自己的规则。例如，如果我们想以不同于其他 XML 文档类型的方式来解析 RSS 文档，我们可以在我们的 `config/environment.rb` 中定义自己的参数解析器，如下所示（借用并修正自 Rails API 文档）：

```ruby
ActionController::Base.param_parsers[Mime::Type.lookup('application/rss+xml')] = Proc.new do |data|
  node = REXML::Document.new(data)
  { node.root.name => node.root }
end
```

---

# 第六部分

## 电子邮件方案

# 方案 67
## 优雅地发送内容降级的富文本邮件

**问题**

尽管万维网（World Wide Web）历史上备受吹捧，但互联网真正的杀手级应用一直是电子邮件。即使在超酷的 Web 2.0 世界，电子邮件在信息传播中的作用也日益增强。Web 2.0 应用程序旨在让用户的生活更轻松。随着网络信息洪流没有减弱的迹象，通过电子邮件接收信息使用户更容易跟上他或她可能订阅的众多 Web 应用程序中每一个的动态。

话虽如此，Web 已经宠坏了我们所有的电子邮件用户。我们已经习惯了使用设计精良的基于 HTML 的应用程序所带来的丰富体验，以至于过去适合我们的纯文本电子邮件相比之下显得枯燥。在纯文本消息中分辨什么是重要的要困难得多。因此，随着时间的推移，电子邮件变得越来越丰富。

但是，另一方面，手机使用量的增长是惊人的。而且，凭借电子邮件和短信功能，手机已经成为互联网应用世界中的一等公民。而将信息发送到手机上最简单、最普遍的方式是什么？没错。电子邮件。

所以我们有这些挑剔的用户，他们拥有丰富的邮件客户端和只有基本文本界面的手机。我们如何构建我们的应用程序，以便我们可以发送一封邮件，而不必知道它是发往手机还是 Apple Mail 客户端？

**解决方案**

互联网工程任务组（IETF）定义了一个名为 `multipart/alternative` 的标准 MIME 类型，旨在解决这个问题。具有 `multipart/alternative` MIME 类型的消息，其结构与类型为 "multipart/mixed" 的消息完全相同，后者是带有一个或多个附件的邮件的典型 MIME 类型。但是，尽管结构相同，`multipart/alternative` 消息会被其接收者*不同地解释*。

---
<sup>18</sup> 关于 RJS 的更多信息，请参阅第 32 页的方案 6，*使用一个 Ajax 请求更新多个页面元素*。



## 67. 优雅地发送内容降级的富文本邮件

`multipart/alternative` 编码消息的各个部分被视为完全相同信息的不同渲染形式。当邮件客户端接收到 `multipart/alternative` 格式的消息时，它可以选择最适合自己的格式。

使用 Rails 发送 `multipart/alternative` 消息有两种主要方式。让我们来探索一下。

假设我们已经生成了一个应用程序，我们将生成一个新的邮件类来存放我们的代码。

```
chad> ruby script/generate mailer Notifier multipart_alternative
exists  app/models/
exists  app/views/notifier
exists  test/unit/
create  test/fixtures/notifier
create  app/models/notifier.rb
create  test/unit/notifier_test.rb
create  app/views/notifier/multipart_alternative.rhtml
create  test/fixtures/notifier/multipart_alternative
```

我们还让生成器提前为我们设置一个名为 `multipart_alternative()` 的邮件方法。我们将编辑此方法以添加我们自己的逻辑。`multipart_alternative()` 方法应如下所示：

```
GracefullyDegradingRichTextEmails/app/models/notifier.rb
def multipart_alternative(recipient, name, sent_at = Time.now)
  subject        "Something for everyone."
  recipients     recipient
  from           'barnam@chadwicker.com'
  sent_on        sent_at
  content_type   "multipart/alternative"

  part :content_type => "text/plain",
    :body => render_message("multipart_alternative_plain", :name => name)

  part :content_type => "text/html",
    :body => render_message("multipart_alternative", :name => name)
end
```

第 6 行将消息的 MIME 类型设置为 `multipart/alternative`。然后，在第 8 行和第 11 行，就像在 MIME 类型为 `multipart/mixed` 的消息中一样，我们向消息添加额外的部分，并设置每个部分的内容类型。对 `render_message()` 的调用指定了存储在 `app/views/notifier` 下的视图模板的无扩展名名称。

视图的纯文本版本如下所示：

```
GracefullyDegradingRichTextEmails/app/views/notifier/multipart_alternative_plain.rhtml
Hi <%= @name %>!
This is a plain-text message. Enjoy!
```

并且，真正符合“alternative”一词的意图，HTML 版本如下所示：

```
GracefullyDegradingRichTextEmails/app/views/notifier/multipart_alternative.rhtml
<html>
  <body>
      <h1>Hi <%= @name %>!</h1>
      This is a rich-text message. Enjoy!
  </body>
</html>
```

就是这样！我们现在可以发送消息并查看它的样子了：

```
<span style="color: blue;">chad</span> ruby script/runner 'Notifier.deliver_multipart_alternative( \
  "Chad Fowler <chad@chadfowler.com>", \
  "Chad")'
```

在我的 Macintosh 上，这条消息看起来像下图。

![](img/dc545c5bfc29e948a366cb319937b748_267_0.png)

在基于控制台的 mutt 邮件客户端（http://www.mutt.org/）上，同一条消息看起来像这样：

![](img/dc545c5bfc29e948a366cb319937b748_268_0.png)

现在我们已经让它工作了，让我们让它变得更简单。我不知道你怎么想，但当我看到所有那些显式设置消息各部分的 `part()` 方法调用时，它看起来不太像 Rails 风格。为什么它不能像 Rails 的其余部分一样，直接知道我想做什么呢？

它可以。让我们在 `Notifier` 类中创建另一个方法来演示：

```
def implicit_multipart(recipient, name, sent_at = Time.now)
  subject          "Something for everyone."
  recipients       recipient
  from             'barnam@chadfowler.com'
  sent_on          sent_at
  body(:name => name)
end
```

所有的代码都去哪儿了？这个问题的答案在于相应视图文件的名称。前一个示例中完全相同的视图已分别存储在 `app/views/notifier/` 目录中，命名为 `implicit_multipart.text.html.rhtml` 和 `implicit_multipart.text.plain.rhtml`。ActionMailer 看到这些模板，识别出它们文件名中的模式，并自动将消息的 MIME 类型设置为 `multipart/alternative`，并将每个渲染视图与其文件名中的内容类型一起添加。

> Rails 和本地化插件之间存在已知的不兼容性。在解决这些问题之前，隐式的、基于文件名的“multipart/alternative”技术将无法正常工作。您需要像第一个示例那样显式地进行操作。

既然 Rails 让发送 `multipart/alternative` 格式的消息如此简单，就不要再冒险向手机发送 HTML 了。

+   如果你正在编写任何处理传入电子邮件的应用程序，这个技巧应该会让你有点紧张。你如何处理带有 `multipart/alternative` 邮件消息的电子邮件？请参阅本书中尚未编写的技巧，了解如何处理它们。

## 测试传入的电子邮件

**问题**

你正在开发一个处理传入电子邮件消息的应用程序。如果你每次对电子邮件处理器进行更改时都必须发送一封电子邮件并等待，那么你的开发过程会过于缓慢和复杂。你团队中的一些开发者没有能力轻松地在他们的开发计算机上启动电子邮件服务器，所以到目前为止，电子邮件处理组件的开发仅限于那些计算机上拥有正常运行的电子邮件服务器的开发者。你需要一个可用的测试工具，让你能够测试你的电子邮件处理代码。

**解决方案**

使用 ActionMailer 测试传入电子邮件的支持不像测试传出电子邮件那样明确。存在测试工具来访问你使用 ActionMailer 发送的所有邮件，但没有这样明确的线索来说明如何测试*传入*邮件处理。

幸运的是，尽管不如测试传出电子邮件那么明显，但测试传入电子邮件并不更困难。要理解它，让我们快速回顾一下如何设置传入电子邮件处理器。为了简要讨论，我们假设使用 `sendmail` 和 `procmail`。有关使用 Rails 设置系统以处理邮件的详细信息，请参见 [TH05] 的第 19 章或 http://wiki.rubyonrails.com/rails/pages/HowToReceiveEmailsWithActionMailer。

在一个典型的 `sendmail` 系统上，你可以在主目录中设置一个 `.forward` 文件，指定一个电子邮件地址来转发你的传入邮件。如果，你指定一个管道符号（`|`）后跟一个程序名称，而不是电子邮件地址，那么传入的电子邮件将被*管道传输*到该程序的标准输入进行处理。一个简单的 `.forward` 文件示例如下。

`"|/procmail"`

然后，`procmail` 程序将在用户的主目录中查找名为 `.procmailrc` 的文件，该文件将告诉 `procmail` 如何根据一组可配置的规则处理传入邮件。我们不会在这里讨论这些规则的含义，但可以说以下 `.procmailrc` 文件告诉 `procmail` 将所有传入电子邮件通过管道传输到名为 “mail_receiver” 的 Rails 应用程序——具体是其 `Receiver` 类。（我们已将命令拆分为多行以使其适合页面。）

```
:0 c
*
| cd /home/listener/mail_receiver && \
/usr/bin/ruby script/runner 'Receiver.receive(STDIN.read)'
```

这就是从编写测试的角度开始变得有趣的地方：
`Receiver.receive(STDIN.read)`

ActionMailer 的邮件接收器只是接受一个原始的电子邮件消息，在本例中，我们已将其配置为通过应用程序的标准输入接收。这意味着，要在测试中运行邮件接收器，我们所要做的就是获取电子邮件消息的原始文本并将其传递给我们邮件接收器的 `receive()` 方法。

让我们停止空谈，开始行动吧！

如果你和我一样，你的收件箱每天都会被不容错过的商业机会淹没。无论是关于神奇减肥药的甜蜜交易，还是仅通过帮助他人将资金从一个银行账户转移到另一个账户就能赚取数百万美元的机会，我总是担心收到太多朋友和家人的邮件，以至于可能会错过这些“宝石”。所以为了演示如何在 Rails 中测试传入电子邮件处理器，我们将开始一个小小的应用程序，帮助我们整理所有这些传入的机会，以确保我们不会错过任何一个。

首先，我们将使用 `script/generate` 命令设置一个邮件器。

```
chad> ruby script/generate mailer Receiver
exists   app/models/
create   app/views/receiver
exists   test/unit/
create   test/fixtures/receiver
create   app/models/receiver.rb
create   test/unit/receiver_test.rb
```

正如 Rails 领域的典型做法，生成器不仅为我们的邮件接收器实现创建了一个骨架，还为我们设置了一个单元测试文件。在我们开始添加内容之前，让我们先看看这个文件原始的样子。

```
TestingIncomingEmail/test/unit/receiver_test_pristine.rb
require File.dirname(__FILE__) + '/../test_helper'
require 'receiver'
```



## 测试邮件接收器的结构

大多数代码结构用于测试发送的邮件。除了标准的 Test::Unit 框架外，最适用于我们的是 `read_fixture()` 方法。它本身并不神奇，但它给我们提供了如何管理即将塞入邮件接收器的原始邮件文本的线索。具体来说，我们可以将每条消息存储为应用程序的 `test/fixtures/receiver` 目录下的一个文本文件。如果我们这样做，只需要调用生成的 `read_fixture()` 方法，并将返回的数据传入我们的 `Receiver` 类的 `receive()` 方法即可。

因此，我们只需要一些原始的邮件文本。由于它只是文本，我们可以手动构建，但我们还有垃圾邮件要读，时间就是金钱！事实证明，尽管我们大多数人并不经常需要使用它，但大多数邮件客户端都有查看邮件原始源代码的功能。如果你的邮件客户端可以做到这一点，你可以给自己发送具有所需特性的测试邮件，或者从收件箱中提取现有的邮件，然后只需将它们的原始源代码复制并粘贴到一个文本文件中，保存到你的 fixtures 目录即可。

既然我们要编写代码来帮助我们从收件箱中众多的赚钱机会中筛选，我将提取一封相关的邮件。原始邮件的文本如下所示。

> **Thunderbird**

如果你的客户端没有提供查看消息源代码的选项，你可以下载 Thunderbird（http://www.mozilla.com）。它是免费的、跨平台的，并且能够显示消息的原始源代码。在“View”菜单中查找“Message Source”。

```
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
Subject: CONFIDENTIAL OPPORTUNITY
Date: Wed, 21 Dec 2005 04:19:00 -0700
```

Bulwayo, Republic of Elbonia.

MY PLEASURE,

This is a proposal in context but actually an appeal soliciting for your unreserved assistance in consummating an urgent transaction requiring maximum confidence. Though this approach appears desperate, I can assure you that whatever questions you would need to ask or any other thing you will need to know regarding this proposal, will be adequately answered to give you a clearer understanding of it so as to arrive at a successful conclusion.

No doubt this proposal will make you apprehensive, please i employ you to observe utmost confidentiality and rest assured that this transaction would be most profitable for both of us. Note also that we shall require your assistance to invest our share in your country.

Thanks and Regards,
Mr. N' Dugu Wanaskamya
First Bank of Elbonia

我们将把这段文本保存到名为 `confidential_opportunity` 的文件中，放在应用程序根目录下的 `test/fixtures/receiver` 目录中。我们现在可以编写一个简单的测试来确保一切按预期工作。将以下内容添加到你的 `receiver_test.rb` 文件中。

```
TestingIncomingEmail/test/unit/receiver_test.rb
def test_fixtures_are_working
  email_text = read_fixture("confidential_opportunity").join
  assert_match(/opportunity/i, email_text)
end
```

这只是一个冒烟测试，确保我们可以访问 fixture 并且它产生一个可以馈送给邮件接收器的字符串。继续运行测试。它应该可以工作。如果不能，你可能把文件放错了地方。如果你回溯步骤，你会很快找到它。

```
chad> ruby test/unit/receiver_test.rb
Loaded suite test/unit/receiver_test
Started
.
Finished in 0.068315 seconds.

1 tests, 1 assertions, 0 failures, 0 errors
```

现在我们已经设置了安全网，我们可以开始实际编写一些代码了。我们应用程序的目标是想办法将我们关心的邮件与那些只是塞满我们邮箱的邮件分开。为此，我们将创建一个简单的模型来存储消息并为它们分配一个数值评分。评分越高，消息就越“有趣”。我们不会在这里查看数据模型的细节，但请记住，我们有一个名为 `Mail`（对应 `mails` 表）的模型，它具有预期的 `subject()`、`body()`、`sender()` 等属性以及一个数值型的 `rating()` 属性。

我们将从小处着手，测试消息的简单处理，确保它被添加到数据库中。让我们先写测试。

```
TestingIncomingEmail/test/unit/receiver_test.rb
def test_incoming_email_gets_added_to_database
  count_before = Mail.count
  email_text = read_fixture("confidential_opportunity").join
  Receiver.receive(email_text)
  assert_equal(count_before + 1, Mail.count)
  assert_equal("CONFIDENTIAL OPPORTUNITY", Mail.find(:all).last.subject)
end
```

运行这个测试应该会失败，因为我们的邮件接收器尚未实现。继续运行它。如果你现在看到它失败，那么当它通过时感觉会更好。

```
chad> rake test_units
(in /Users/chad/src/FR_RR/Book/code/TestingIncomingEmail)
/usr/local/bin/ruby -Ilib:test
"/usr/local/lib/ruby/.../rake_test_loader.rb" "test/unit/mail_test.rb"
"test/unit/receiver_test.rb"
Loaded suite /usr/local/lib/ruby/.../rake_test_loader
Started
..F
Finished in 0.157008 seconds.

  1) Failure:
test_incoming_email_gets_added_to_database(ReceiverTest)
    [./test/unit/receiver_test.rb:31]:
<3> expected but was
<2>.

3 tests, 3 assertions, 1 failures, 0 errors
```

现在我们来让它通过。让我们实现邮件接收器。编辑你的 `app/models/receiver.rb` 文件，使其如下所示：

```
TestingIncomingEmail/app/models/receiver_1.rb
class Receiver < ActionMailer::Base
  def receive(email)
  end
end
```

我们只需创建一个新的 `Mail` 类实例，并用传入邮件的内容填充它。但是我们将 `rating()` 设置为 0。让我们加入一个简单的规则，为任何包含单词“opportunity”的邮件增加评分。我们再次从测试开始：

```
TestingIncomingEmail/test/unit/receiver_test.rb
def test_email_containing_opportunity_rates_higher
  email_text = read_fixture("confidential_opportunity").join
  Receiver.receive(email_text)
  assert(Mail.find_by_subject("CONFIDENTIAL OPPORTUNITY").rating > 0)
end
```

而最简单的实现可能看起来像下面的某个变体：

```
TestingIncomingEmail/app/models/receiver_2.rb
class Receiver < ActionMailer::Base
  def receive(email)
    Mail.create(:subject => email.subject,
                :body    => email.body,
                :sender  => email.from,
                :rating  => 0)
  end
end
```

很容易看出你可以如何继续迭代，如果邮件来自朋友或家人就降低其评分，或者如果邮件的来源是 Elbonia 共和国（众所周知，对于思想开放的企业家来说，这里是高回报金融机会的温床）就增加其评分。我们让你在这方面自由发挥。但是如果你需要检查邮件的附件怎么办？你如何测试那个？

邮件附件虽然通常由非文本材料组成，但为了通过互联网传输而被编码为文本。对我们来说很幸运，因为这意味着我们根本不需要改变我们的方法。以下是一封带有附件的邮件的原始文本。

```
TestingIncomingEmail/test/fixtures/receiver/latest_screensaver
```

```
Return-Path: <chad@chadfowler.com>
Received: from [192.168.0.100] (c-24-8-92-53.hsd1.co.comcast.net [24.8.92.53])
         by nsl.chadfowler.com (8.12.10/8.12.10) with ESMTP id jBN2FhUc007473
         for <chad@chadfowler.com>; Thu, 22 Dec 2005 21:41:43 -0500
Mime-Version: 1.0 (Apple Message framework v746.2)
To: chad@chadfowler.com
Message-Id: <689771CD-862F-49CB-BOE8-94C1517EB5C5@chadfowler.com>
Content-Type: multipart/mixed; boundary=Apple-Mail-1-231420468
From: Chad Fowler <chad@chadfowler.com>
Subject: The latest new screensaver!
Date: Thu, 22 Dec 2005 19:28:46 -0700
X-Mailer: Apple Mail (2.746.2)
X-Spam-Checker-Version: SpamAssassin 2.63 (2004-01-11) on nsl.chadfowler.com
X-Spam-Level: *
X-Spam-Status: No, hits=1.2 required=5.0 tests=BAYES_01,RCVD_IN_DYNABLOCK,
              RCVD_IN_SORBS autolearn=no version=2.63
```

```
-Apple-Mail-1-231420468
Content-Transfer-Encoding: 7bit
Content-Type: text/plain;
             charset=US-ASCII;
             delsp=yes;
             format=flowed
```

Hey bro, I thought you'd like to see this. It's the latest new screensaver. Everyone at the office loves it!

```
-Apple-Mail-1-231420468
Content-Transfer-Encoding: base64
Content-Type: application/zip;
             x-unix-mode=0644;
             name="screensaver.zip"
Content-Disposition: attachment;
             filename=screensaver.zip
```

```
iVBORw0KGgoAAAANSUhEUgAABABAAAFtCAIAAAC/KhAAAAB6GlDQ1BJQ0MgcHJvZmlsZQAAeJyV
```

如果我们想追踪屏保和其他随机发送给我们的类似附件，我们可以添加另一条规则，并在测试中断言附加的zip文件会提高邮件的`rating()`。

```ruby
TestingIncomingEmail/test/unit/receiver_test.rb
def test_zip_file_increases_rating
  email_text = read_fixture("latest_screensaver").join
  Receiver.receive(email_text)
  assert(Mail.find_by_subject("The latest new screensaver!").rating > 0)
end
```

然后，我们可以在邮件接收器中添加检查zip文件的代码，测试就会通过。

```ruby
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
    Mail.create(:subject => email.subject,
               :body    => email.body,
               :sender  => email.from,
               :rating  => rating)
  end
end
```

随着我们继续扩展这个应用，我们会希望将其重构为一套更灵活的规则，而有了现有的测试，我们就能很好地做到这一点。

## 讨论

# 方法 69
## 发送带附件的邮件

### 问题

你需要从Rails应用程序发送带附件的邮件。

### 解决方案

ActionMailer使得发送带附件的富文本邮件变得简单。让我们通过一个简单的例子来说明。

首先，我们将生成一个控制器来提供用户界面。我们称之为SpamController。

```
chad> ruby script/generate controller Spam
exists  app/controllers/
exists  app/helpers/
create  app/views/spam
exists  test/functional/
create  app/controllers/spam_controller.rb
create  test/functional/spam_controller_test.rb
create  app/helpers/spam_helper.rb
```

接下来，我们将生成一个邮件发送器（mailer）。我们将这个邮件发送器命名为Spammer，并让生成器创建一个名为`spam_with_attachment`的邮件方法。

```
chad> ruby script/generate mailer Spammer spam_with_attachment
exists  app/models/
exists  app/views/spammer
exists  test/unit/
create  test/fixtures/spammer
create  app/models/spammer.rb
create  test/unit/spammer_test.rb
create  app/views/spammer/spam_with_attachment.rhtml
create  test/fixtures/spammer/spam_with_attachment
```

我们稍后会查看邮件发送器的实现。现在先关注用户界面。

我们将从一个邮件表单开始，它位于`app/views/spam/`目录下的`index.rhtml`文件中。该表单接受姓名、收件人电子邮件地址和文件上传。注意，`form_tag()`的调用声明该表单是`multipart`（多部分）的。这对于同时提交普通表单数据和上传的文件是必需的。以下是表单的代码：

```erb
SendingEmailsWithAttachments/app/views/spam/index.rhtml
<%= form_tag( {:action => "spam"}, :multipart => true) %>
  <label for="name">Name of recipient:</label>
  <%= text_field_tag "name" %><br />
  <label for="email">Email address to send to:</label>
  <%= text_field_tag "email" %><br />
  <label for="file">File to upload:</label>
  <%= file_field_tag "file" %><br />
  <%= submit_tag "Spam!" %>
<%= end_form_tag %>
```

如你所见，表单提交到一个名为`spam()`的动作。`spam()`动作的主要职责是委托给一个ActionMailer类。我们将这样做，然后直接重定向回表单。毕竟，我们把这个东西叫做“Spammer”，所以可以放心地假设它的用户会想要一封接一封地发送邮件。

以下是整个SpamController类：

```ruby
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

我们快完成了。剩下的就是实现实际的邮件发送器了。邮件发送器由一对文件实现：邮件发送器本身和它用来渲染邮件正文的模板。视图是一个极其简单的ERb模板，以邮件发送器类上的发送方法命名，在本例中是`spam_with_attachment.rhtml`。

```erb
SendingEmailsWithAttachments/app/views/spammer/spam_with_attachment.rhtml
Hey <%= @name %>,

I thought you'd appreciate this file.

Regards,
Chad
```

实际的工作发生在邮件发送器类中。以下是我们邮件发送器的样子：

```ruby
SendingEmailsWithAttachments/app/models/spammer.rb
class Spammer < ActionMailer::Base
  def spam_with_attachment(name, email, file)
    @subject      = 'Have a Can of Spam!'
    @body         = {:name => name}
    @recipients = email
    @from         = 'spam@chad Fowler.com'
    unless file.blank?
      attachment :body => file.read, :filename => file.original_filename
    end
  end
end
```

该方法首先设置实例变量，ActionMailer使用这些变量来决定诸如应该向谁发送邮件以及主题应该是什么。`@body`变量包含一个哈希（Hash）值，这些值将在视图模板中作为局部变量可见。

第8行及其周围的`unless()`块包含了添加附件的代码。`:body`参数包含实际的附件数据，在本例中，它是从用户浏览器的多部分表单提交中读取的。我们也可以包含一个可选的`:content_type`参数，它将设置邮件中附件的MIME类型。如果没有明确指定`:content_type`，Rails将默认使用`"text/plain"`的MIME类型发送。大多数现代邮件客户端会根据文件名猜测MIME类型，因此虽然发送MIME类型肯定更清晰，但并非总是必需的。

如果需要，我们可以在那里附加多个文件。每次连续调用`attachment()`方法都会在消息中创建另一个附件。

> **讨论**

Rails 1.0版本包含一个错误，影响同时带有附件和邮件正文的邮件。在消息中包含附件会导致消息模板未被加载，从而导致邮件正文为空。如果你遇到这个问题，你需要升级到Rails的1.0后官方发布版本或使用Edge Rails。

> **另请参阅**

- Austin Ziegler的MIME::Types库[^19]使得为给定文件名查找正确的MIME类型变得极其容易。MIME::Types可以通过RubyGems安装：

[^19]: http://mime-types.rubyforge.org/

```
chad> gem install mime-types
```

# 方法 70
## 处理退信

### 致谢

感谢Shaun Fanning为这个方法提供了想法。

### 问题

你的Web应用程序，像如今大多数应用一样，会不时地向其用户发送邮件。由于你是以编程方式发送邮件，很可能是从系统账户发送，你的用户很难知道他们发送的邀请、提醒或其他各种通知是否真的到达了预期目的地。一个错误的电子邮件地址或网络问题可能导致你的用户*以为*他们导致系统发送了一条消息，而实际上消息从未被送达。

虽然并不总是能够追踪邮件的*成功*送达，但我们可以通常知道邮件何时*未能*送达。邮件服务器在无法投递它们收到的消息时会发送退信消息。

我们如何以编程方式使用这些退信消息来通知我们的系统和用户投递失败？

### 解决方案

毫不奇怪，互联网上的相关机构（Internet Powers That Be）已经考虑到了这种场景，并在1996年通过引入编号为1891<sup>20</sup>和1892<sup>21</sup>的互联网工程任务组（Internet Engineering Task Force）RFC文档来帮助解决这个问题。如果这听起来像是你在报税季需要填写的表格，不要惊慌。我们不会要求你阅读RFC。

简而言之，RFC 1892定义了一种用于发送与邮件系统相关的报告的MIME类型。该MIME类型称为`"multipart/report"`，如果你查看收件箱中一封退信邮件的源代码，你会

> <sup>20</sup>SMTP Service Extension for Delivery Status Notifications (http://www.ietf.org/rfc/rfc1891.txt?number=1891)
> <sup>21</sup>The Multipart/Report Content Type for the Reporting of Mail System Administrative Messages (http://www.ietf.org/rfc/rfc1892.txt?number=1892)



查看其外观。符合 RFC 1892 标准的消息语法与我们更熟悉的、用于发送邮件附件的 "multipart/mixed" 格式完全相同。这意味着 "multipart/report" 编码的消息是一个*容器*，用于包含其他具有各自 MIME 类型的子消息。

这正是 RFC 1891 的用武之地。RFC 1891 定义了一种用于描述消息传递状态的消息格式。例如，失败（Failure）就是一种可以由符合 RFC 1891 标准的消息报告的传递状态。

让我们来看一个实际退信消息的来源。我向一个已知不存在的电子邮件地址发送了一条消息，当我收到退信通知时，我在邮件客户端中查看了该消息的源码。以下是分段呈现的源码，首先是邮件头：

```
HandlingBouncedMail/bounce_example.txt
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

请注意设置消息 Content-Type 的那一行。如果你过去处理过 "multipart/mixed" 消息，你会认出这里的模式。Content-Type 被设置，报告类型被指定，并且边界（boundary）被声明。这个边界将被邮件接收方用作将消息分割成各个部分的定界符。

接下来是人类可读的文本消息。这通常是你在邮件客户端收到退信时看到的部分：

```
HandlingBouncedMail/bounce_example.txt
-k25GHX28007404.1141575453/ns1.chadfowler.com

The original message was received at Sun, 5 Mar 2006 11:17:22 -0500
from c-67-190-70-79.hsd1.co.comcast.net [67.190.70.79]

    --- The following addresses had permanent fatal errors ---
<randomaddress@pragprog.com>
    (reason: 550 <randomaddress@pragprog.com>: Recipient address rejected:
User unknown in local recipient table)
```

```
--- Transcript of session follows ---
... while talking to mail.pragprog.com.:
>>> DATA
<<< 550 <randomaddress@pragprog.com>: Recipient address rejected:
        User unknown in local recipient table
550 5.1.1 <randomaddress@pragprog.com>... User unknown
<<< 554 Error: no valid recipients
```

这个你已经见过了，我们不需要对它做任何处理。我们最感兴趣的部分是下面这个：

```
HandlingBouncedMail/bounce_example.txt
-k25GHX28007404.1141575453/ns1.chadfowler.com
Content-Type: message/delivery-status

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

这部分是对特定传递尝试状态的计算机可读解释。这里的所有字段在某些时候可能都有用，但我们当前真正重要的是 Final-Recipient 和 Status 字段。当然，Final-Recipient 是消息最终要传递到的目的地地址，而 Status 是一个特殊的代码（在 RFC 1893 [22](http://www.ietf.org/rfc/rfc1893.txt?number=1893) 中定义），它表示传递状态。

我们不会在这里详细讨论这些代码的具体含义，但你需要知道的是，以点分隔的代码的第一段表示传递状态的*类别*。即：

-   2.X.X 表示消息已成功送达。
-   4.X.X 表示传递消息出现临时失败。稍后的重试可能仍然会成功。如果收件人的电子邮件服务器暂时不可用，可能会发生这种情况。
-   5.X.X 表示传递失败，并且不会再有重试尝试。使用我们当前的例子，当你尝试向一个虚假的电子邮件账户发送消息时，你就会得到这个结果。接收服务器明确表示“号码错误。请走开”。

最后，一个 "multipart/report" 编码的消息包含原始消息，包括随原始消息一起发送的邮件头。当你收到退信消息时，这很有用，以防你不记得自己最初发送了什么。在编程处理退信时，它也很重要，因为我们可以访问原始邮件的消息 ID。这一点很重要，我们将用它来将失败的传递与我们尝试发送的消息匹配起来。

```
HandlingBouncedMail/bounce_example.txt
-k25GHX28007404.1141575453/ns1.chadfowler.com
Content-Type: message/rfc822

Return-Path: <Chad@chadfowler.com>
Received: from [192.168.0.107] (xyz.comcast.net [67.190.70.79])
        by ns1.chadfowler.com (8.12.10/8.12.10) with ESMTP id k25GH628007376
        for <randomaddress@pragprog.com>; Sun, 5 Mar 2006 11:17:22 -0500
Mime-Version: 1.0 (Apple Message framework v746.2)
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

好的。现在我们知道退信消息是如何报告的，也知道了报告格式是什么样子。我们准备好写一些代码了。我们将从一个简单的邮件发送器开始，它将发送虚构的会议提醒，并存储提醒已发送的*事实*。以下是邮件发送器的代码：

```ruby
HandlingBouncedMail/app/models/reminder.rb
class Reminder < ActionMailer::Base
  def reminder(recipient, text)
    @subject      = 'Automated Reminder!'
    @body         = {:text => text}
    @recipients = recipient
    @from        = 'chad@chadwolwler.com'
    @sent_on     = Time.now
    @headers     = {}
  end
end
```

没什么特别的。它只是接受一个收件人的电子邮件地址和一些要发送的文本，然后执行必要的操作。我们使用以下超级简单的控制器代码来调用此邮件发送器：

```ruby
HandlingBouncedMail/app/controllers/reminder_controller.rb

class ReminderController < ApplicationController
  def deliver
    mail = Reminder.deliver_reminder(params[:recipient], params[:text])
    Delivery.create(:message_id => mail.message_id,
                    :recipient => params[:recipient],
                    :content => params[:text],
                    :status => 'Sent')
    render :text => "Message id #{mail.message_id} sent."
  end
end
```

该控制器接受与邮件发送器相同的参数，并调用邮件发送器。值得注意的是，它随后从已投递的邮件对象中获取消息 ID，并将其存储在我们本地数据库的 `deliveries` 表中。这个表将用于跟踪我们发送的所有提醒通知及其传递状态。以下是定义该表的迁移文件：

```ruby
HandlingBouncedMail/db/migrate/001_add_deliveries_table.rb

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

默认生成的模型 `Delivery` 在 Ruby 侧足以满足我们的需求。

所以现在我们正在发送消息（或至少在尝试发送），并存储足够的信息，以便如果消息被退回给我们，我们...



## 第七部分

## 附录

## 附录 A
资源

### A.1 参考文献

[TH05] David Thomas and David Heinemeier Hansson. *Agile Web Development With Rails*. The Pragmatic Programmers, LLC, Raleigh, NC, and Dallas, TX, 2005.

### A.2 源代码

以下列表可用于定位书中包含源代码的文件。如果某个源代码示例的边注中包含一个数字，你可以在接下来的列表中查找该数字，以确定包含该代码的文件。这些文件可从 [http://pragmaticprogrammer.com/titles/fr_rr](http://pragmaticprogrammer.com/titles/fr_rr) 下载。

1. 3_add_recipes.rb
2. ActsAsVersioned/app/models/chapter.rb
3. ActsAsVersioned/db/migrate/001_add_chapter_and_version_tables.rb
4. AddDeadSimpleWebServiceSupportToExistingActions/CommandLinePost.java
5. AddDeadSimpleWebServiceSupportToExistingActions/app/controllers/contacts_controller.rb
6. AddingBehaviorToActiveRecordAssociations/app/models/grade.rb
7. AddingBehaviorToActiveRecordAssociations/app/models/student.rb
8. AddingBehaviorToActiveRecordAssociations/db/migrate/001_add_students_tables.rb
9. AddingBehaviorToActiveRecordAssociations/lib/grade_finder.rb
10. Authentication/app/controllers/admin_controller.rb
11. Authentication/app/models/user.rb
12. Authentication/db/migrate/001_add_user_table.rb
13. AutomaticallySaveADraft/app/controllers/posts_controller.rb
14. AutomaticallySaveADraft/app/views/posts/new.rhtml
15. AutomaticallySaveADraft/db/migrate/001_add_posts_table.rb
16. CheapAndEasyThemeSupport/app/views/layouts/application.rhtml
17. ConnectingToMultipleDatabases/app/models/cart.rb
18. ConnectingToMultipleDatabases/app/models/external.rb
19. ConnectingToMultipleDatabases/app/models/product.rb
20. ConnectingToMultipleDatabases/app/models/product_reference.rb
21. ConnectingToMultipleDatabases/app/models/tax_conversion.rb
22. ConnectingToMultipleDatabases/app/models/user.rb
23. ConnectingToMultipleDatabases/config/database.yml
24. ConnectingToMultipleDatabases/config/typical-database.yml
25. ConnectingToMultipleDatabases/db/migrate/001_add_tables_for_users_and_carts.rb
26. ConnectingToMultipleDatabases/db/migrate/002_add_product_reference_table.rb
27. ConnectingToMultipleDatabases/db/products.sql
28. ConvertExistingAppToMigrations/db/initial_schema.sql
29. ConvertExistingAppToMigrations/db/migrate/001_initial_schema.rb
30. ConvertExistingAppToMigrations/db/schema.rb
31. CreateFixturesFromLiveData/app/models/club.rb
32. CreateFixturesFromLiveData/app/models/person.rb
33. CreateFixturesFromLiveData/db/migrate/001_create_people_and_clubs_tables.rb
34. CreateFixturesFromLiveData/lib/tasks/extract_fixtures.rake
35. CreateFixturesFromLiveData/test/fixtures/people.yml
36. CreatingYourOwnRakeTasks/SimpleRakefile
37. CreatingYourOwnRakeTasks/lib/tasks/load_musicians.rake
38. CreatingYourOwnRakeTasks/lib/tasks/load_musicians.rake.first_attempt
39. CreatingYourOwnRakeTasks/musicians.csv
40. CustomFormBuilder/app/helpers/application_helper.rb
41. CustomFormBuilder/app/views/contacts/new.rhtml
42. DryUpYourDatabaseConfig/config/database.yml
43. DryUpYourDatabaseConfig/config/database.yml.yuck
44. DatabaselessApplication/lib/adder.rb
45. DatabaselessApplication/lib/tasks/clear_database_prerequisites.rake
46. DatabaselessApplication/test/test_helper.rb
47. DatabaselessApplication/test/unit/adder_test.rb
48. DealingWithTimeZones/app/controllers/application.rb
49. DealingWithTimeZones/app/models/task_reminder.rb
50. DealingWithTimeZones/app/models/user.rb
51. DealingWithTimeZones/app/views/user/time_zone.rhtml
52. DealingWithTimeZones/db/migrate/001_add_users_and_task_reminders_tables.rb
53. DebuggingAjax/app/views/ajax/index.rhtml
54. DragAndDropSortableList/app/controllers/grocery_list_controller.rb
55. DragAndDropSortableList/app/models/food_item.rb
56. DragAndDropSortableList/app/models/grocery_list.rb
57. DragAndDropSortableList/app/models/person.rb
58. DragAndDropSortableList/app/views/grocery_list/show.rhtml
59. DragAndDropSortableList/app/views/layouts/standard.rhtml
60. DragAndDropSortableList/db/migrate/001_add_person_and_grocery_lists_and_food_items_tables.rb
61. DumpingSessionContentsDuringDevelopment/script/dump_sessions
62. DynamicDatabaseConfiguration/config/database.yml
63. DynamicTestFixtures/test/fixtures/posts.yml
64. EasyHTMLWhitelists/lib/rails_patch/text_helper.rb
65. Globalize/app/controllers/accounts_controller.rb
66. GracefullyDegradingRichTextEmails/app/models/notifier.rb
67. GracefullyDegradingRichTextEmails/app/views/notifier/multipart_alternative.rhtml
68. GracefullyDegradingRichTextEmails/app/views/notifier/multipart_alternative_plain.rhtml
69. HandlingBouncedMail/app/controllers/reminder_controller.rb
70. HandlingBouncedMail/app/models/bounce_receiver.rb
71. HandlingBouncedMail/app/models/reminder.rb
72. HandlingBouncedMail/bounce_example.txt
73. HandlingBouncedMail/db/migrate/001_add_deliveries_table.rb
74. InPlaceEditing/app/controllers/contacts_controller.rb
75. InPlaceEditing/app/views/contacts/show.rhtml
76. InPlaceEditing/app/views/contacts/show.rhtml.default
77. InPlaceEditing/db/migrate/001_add_contacts_table.rb
78. IntegrationTesting/test/integration/stories_test.rb
79. KeepAnEyeOnYourSessionExpiry/app/controllers/bank_account_controller.rb
80. KeepAnEyeOnYourSessionExpiry/app/views/bank_account/index.rhtml
81. KeepAnEyeOnYourSessionExpiry/app/views/bank_account/session_expiry.rhtml
82. KeepAnEyeOnYourSessionExpiry/app/views/signin/redirect.rjs
83. KeepingTrackOfWhoDidWhat/app/controllers/people_controller.rb
84. KeepingTrackOfWhoDidWhat/app/models/audit_sweeper.rb
85. KeepingTrackOfWhoDidWhat/db/migrate/001_add_people_table.rb
86. KeepingTrackOfWhoDidWhat/db/migrate/002_add_audit_trails_table.rb
87. LegacyDatabases/config/environment.rb
88. LightningFastJavaScriptAutoCompletes/app/controllers/book_controller.rb
89. LightningFastJavaScriptAutoCompletes/app/views/book/authors_for_lookup.rhtml
90. LightningFastJavaScriptAutoCompletes/app/views/book/search_page.rhtml
91. MakeDumbDataSmart/app/models/course_record.rb
92. MakeDumbDataSmart/app/models/grade.rb
93. MakePrettyGraphs/app/controllers/graph_controller.rb
94. MakingYourOwnJavaScriptHelper/app/helpers/application_helper.rb



## 索引

## E

## S

示例代码，**285–287**

示例程序，**285–287**

源代码，**285–287**

## Ruby 面面观系列

既然你已成为一名 Ruby 程序员，你或许需要一本关于 Ruby 语言的权威书籍。学习如何使用 Ruby 编写激动人心的新应用。如果你正考虑用 Ruby 来创建 Web 应用，那你真的需要看看 Ruby on Rails。

### 《Programming Ruby (The PickAxe)》

- 面向 Ruby 程序员的权威指南。
- 针对 Ruby 1.8 版本进行了更新与扩展。
- 完整记录了所有内置类、模块与方法。
- 对全部九十八个标准库进行了详尽描述。
- 本版新增超过 200 页内容。
- 更多关于 Ruby 的 Web 工具、单元测试及编程哲学的内容。

![](img/dc545c5bfc29e948a366cb319937b748_295_0.png)

**《Programming Ruby: The Pragmatic Programmer's Guide, 2nd Edition》**
Dave Thomas 与 Chad Fowler、Andy Hunt 合著
(864 页) ISBN: 0-9745140-5-5. $44.95

### 《Agile Web Development with Rails》

![](img/dc545c5bfc29e948a366cb319937b748_295_1.png)

- 面向 Rails 开发者的权威指南。
- 兼具入门教程与深度参考。
- 涵盖 ActiveRecord、ActionPack 及 ActionView 的所有要点。
- 包含 Rails 发明者 *David Says*... 特别内容。
- 章节涵盖测试、Web 服务、Ajax、安全、电子邮件、部署等更多内容。

**《Agile Web Development with Rails》**
Dave Thomas 与 David Heinemeier Hansson 合著，Leon Breedt、Mike Clark、Thomas Fuchs 及 Andreas Schwarz 参与
(560 页) ISBN: 0-9745140-0-X. $34.95

### 购买 Ruby 面面观系列书籍享受优惠

为热烈欢迎 Ruby 新手开发者，我们特提供 PickAxe 和 Rails 书籍（纸质版、PDF版及合订本）**75折**优惠。详情请访问 http://pragmaticprogrammer.com/titles/rails/ruby_nubie

## 务实书架

务实书架精选由开发者为开发者撰写的书籍。这些书籍延续了著名的“务实程序员”风格，并持续获得各类奖项与好评。随着开发工作日益艰巨，“务实程序员”系列将推出更多书籍与产品，帮助程序员始终保持领先。

## 在线访问我们

**Rails Recipes 主页**
`pragmaticprogrammer.com/titles/fr_rr`
本书的源代码、勘误及其他资源。也欢迎在此留下您的反馈！

**注册获取更新**
`pragmaticprogrammer.com/updates`
当有更新或新书发布时，我们将及时通知您。

**加入社区**
`pragmaticprogrammer.com/community`
阅读我们的博客，参与在线讨论，订阅我们的邮件列表，与我们的 wiki 互动，并从其他“务实程序员”的经验中获益。

**新闻与亮点**
`pragmaticprogrammer.com/news`
了解务实程序员在新闻中的最新动态。

## 购买本书

如果您喜欢这本 PDF，也许您也想拥有一本纸质书。您可以在我们的书店购买：[pragmaticprogrammer.com/titles/fr_rr](pragmaticprogrammer.com/titles/fr_rr)。

## 联系我们

| | |
|---|---|
| 电话订购： | 1-800-699-PROG (+1 919 847 3884) |
| 在线订购： | [www.pragmaticprogrammer.com/catalog](www.pragmaticprogrammer.com/catalog) |
| 客户服务： | `orders@pragmaticprogrammer.com` |
| 非英文版本： | `translations@pragmaticprogrammer.com` |
| 务实教学： | `academic@pragmaticprogrammer.com` |
| 作者提案： | `proposals@pragmaticprogrammer.com` |

95 MakingYourOwnJavaScriptHelper/app/views/contacts/demo.rhtml
96 MakingYourOwnJavaScriptHelper/app/views/contacts/show.rhtml
97 MakingYourOwnJavaScriptHelper/app/views/contacts/show.rhtml.first_version
98 MakingYourOwnJavaScriptHelper/app/views/layouts/contacts.rhtml
99 MakingYourOwnJavaScriptHelper/public/javascripts/in_place_select_editor.js
100 ManyToManyWithAttributesOnTheRelationship/app/models/magazine.rb
101 ManyToManyWithAttributesOnTheRelationship/app/models/reader.rb
102 ManyToManyWithAttributesOnTheRelationship/app/models/subscription.rb
103 ManyToManyWithAttributesOnTheRelationship/db/migrate/001_add_tables_for_typical_habtm.rb
104 ManyToManyWithAttributesOnTheRelationship/db/migrate/002_create_join_model_readership_schema.rb
105 MeaningfulURLs/app/controllers/recipes_controller.rb
106 MeaningfulURLs/config/routes.rb
107 PolymorphicAssociations/app/models/address.rb
108 PolymorphicAssociations/app/models/company.rb
109 PolymorphicAssociations/app/models/person.rb
110 PolymorphicAssociations/db/migrate/001_add_people_company_and_address_tables.rb
111 ProcessingImages/app/models/image.rb
112 RenderCSV/app/controllers/export_controller.rb
113 SecretURLs/app/controllers/feed_controller.rb
114 SecretURLs/app/models/inbox.rb
115 SecretURLs/app/models/message.rb
116 SecretURLs/app/models/user.rb
117 SecretURLs/db/migrate/001_add_users_inboxes_messages.rb
118 SendingEmailsAttachments/app/controllers/spam_controller.rb
119 SendingEmailsAttachments/app/models/spammer.rb
120 SendingEmailsAttachments/app/views/spam/index.rhtml
121 SendingEmailsAttachments/app/views/spammer/spam_with_attachment.rhtml
122 SmartPluralizationOfWords/app/views/recipes/index.rhtml
123 SmartPluralizationOfWords/config/environment.rb
124 StaticAjax/app/views/products/index.rhtml
125 SyndicateYourSite/app/controllers/feed_controller.rb
126 SyndicateYourSite/app/models/ingredient.rb
127 SyndicateYourSite/app/models/recipe.rb
128 SyndicateYourSite/app/models/user.rb
129 SyndicateYourSite/app/views/feed/recipes.rxml
130 SyndicateYourSite/db/migrate/001_add_users_and_recipes.rb
131 SyndicateYourSite/sample.xml
132 Tagging/app/controllers/contacts_controller.rb
133 Tagging/app/models/contact.rb
134 Tagging/app/views/contacts/_content.rhtml
135 Tagging/app/views/contacts/_detail.rhtml
136 Tagging/app/views/contacts/list.rhtml
137 Tagging/db/migrate/001_add_database_structure_for_tagging.rb
138 Tagging/db/migrate/002_add_contacts_table.rb
139 TestingIncomingEmail/app/models/receiver_1.rb
140 TestingIncomingEmail/app/models/receiver_2.rb
141 TestingIncomingEmail/app/models/receiver_3.rb
142 TestingIncomingEmail/test/fixtures/receiver/latest_screensaver
143 TestingIncomingEmail/test/unit/receiver_test.rb
144 TestingIncomingEmail/test/unit/receiver_test_pristine.rb
145 UpdateMultiplePageElementsWithAjax/app/controllers/ajax_fun_controller.rb
146 UpdateMultiplePageElementsWithAjax/app/views/ajax_fun/change.rjs
147 UpdateMultiplePageElementsWithAjax/app/views/ajax_fun/index.rhtml
148 UseActiveRecordOutsideOfRails/process_orders_nightly.rb
149 ValidatingNonARObjects/app/models/person.rb
150 ValidatingNonARObjects/lib/validateable.rb
151 WriteTestsForHelpers/app/helpers/application_helper.rb
152 WriteTestsForHelpers/test/unit/recipe_link_helper_test.rb
153 live_search/search.rhtml
154 live_search/search_controller.rb

专为 Hilaro Vega Coronel 准备
