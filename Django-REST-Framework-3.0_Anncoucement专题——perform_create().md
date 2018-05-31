新特性

[3.0版本](https://note.youdao.com/yws/res/31913/WEBRESOURCE37c03fd660d3911d97f2af33ae485d06)

Writable nested serialization.
可写嵌套序列化

REST framework 2.x支持 writable nested serialization, but the behavior was complex and non-obvious

要使用可写嵌套序列化，您需要在序列化器类上声明一个嵌套字段，并显式地编写create()和/或update()方法。


新功能
新版本的显著特点包括:

关键词

编写序列化器、完全定制序列化和验证逻辑

字段API

通用视图

重写API，处理验证错误

元数据API，自定义API, 处理选项请求

```
序列化器上的可打印表示，允许您检查实例上的字段。
简单的模型序列化器，非常容易理解和调试，并且很容易在隐式建模序列化器类和显式序列化器类之间进行切换。
**一个新的BaseSerializer类，可以更容易地为可选的存储后端编写序列化器，或者完全定制序列化和验证逻辑。**
一个干净的**字段API**，包括新的类，如ListField和MultipleChoiceField。
通用视图的超简单默认实现。
支持**重写API**如何处理验证错误。
**元数据API**，允许您自定义API如何处理选项请求。
默认情况下，打开带有unicode样式编码的更紧凑的JSON输出。
序列化器基于模板的HTML表单呈现。

这将在即将发布的3.1版本中作为公共API完成。
在3.1和3.2版本中仍在计划重要的新功能
。这些版本将对应于Kickstarter的两个扩展目标——“特性改进”和“管理界面”。进一步的3。x版本将提供简单的升级，没有3.0版本所需的基本API更改。

```
Request objects



[专题](http://www.django-rest-framework.org/topics/3.0-announcement/#changes-to-prepost-save-hooks)

简化的逻辑。
由于新的serializers API，默认方法处理程序的视图逻辑已经被显著简化。

pre_save和post_save hooks不再存在，而是用perform_create(self, serializer)和perform_update(self, serializer)替换。

这些方法应该通过调用serializer.save()来保存对象实例，并根据需要添加任何附加参数。

它们还可以执行任何自定义的预保存或后保存pre-save or post-save 行为。

例如:
