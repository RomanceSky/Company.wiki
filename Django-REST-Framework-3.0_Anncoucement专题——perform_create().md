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

The .data and .query_params properties.

request.query_params 和 request.data
如：
`
ExampleSerializer(data=request.data)
# 可以在一个参数中将所有请求数据传递给序列化器类:
`

Serializers


单步对象创建

之前的序列化器使用了两步对象创建，如下所示:

1、验证数据将创建一个对象实例，这个实例可以作为serializer.object来使用。

2、然后调用serializer.save()将对象实例保存到数据库中。

这种风格与ModelForm类在Django中如何工作是一致的，但是由于以下原因而出现问题:

有些数据**(如多对多关系)**在保存后才能添加到对象实例中。

这种类型的数据需要隐藏在对象实例的某个undocumented状态中，或者作为序列化器实例的状态保存，以便在调用.save()时使用。

**直接实例化模型实例意味着不能使用模型管理器类来创建实例，例如ExampleModel.objects.create(…)。**

管理器类是执行业务逻辑和应用程序级数据约束的优秀层。

这两个步骤使反序列化逻辑的位置变得不清楚。

例如，在创建对象或保存对象期间，是否应该向实例添加诸如当前用户之类的额外属性?

我们现在使用单步对象创建，如下所示:

1、对数据进行验证，可以将清理后的数据作为serializer.validated_data提供。

2、调用serializer.save()然后保存并返回新的对象实例。

下面将进一步详细介绍由此产生的API更改。

**The .create() and .update() methods.**

现在删除了.restore_object()方法，取而代之的是有两个独立的方法:**.create()和.update()**。

这些方法与前面的.restore_object()稍有不同。

**在使用.create()和.update()方法时，应该同时创建和保存对象实例。**

与之前的.restore_object()行为形成了对比，该行为会实例化对象，但不会保存它。

这些方法还替换了可选的.save_object()方法，该方法不再存在。

本教程中的以下示例以前使用restore_object()处理创建和更新对象实例的方法，使用.create()和.update()这将被分成两个独立的方法。

注意，这些方法应该返回新创建的对象实例。

https://juejin.im/entry/57bd4e6fa633bd005d482ed1
实例：
```
POST 接口调用的方法是create

图[1](https://note.youdao.com/yws/res/32199/WEBRESOURCE5111150e9b54305e037dedf1a07a8147)

图[2](https://note.youdao.com/yws/res/32201/WEBRESOURCEa6c66f720d353fa728d8b9314c4970dd)

PUTACH更新单条数据
PUT批量更新

class GroupSerializer(serializers.HyperlinkedModelSerializer):
    class Meta:
        model = Group
        fields = ('url', 'name')

    def update(self, instance, validate_data):
        instance.url = validated_data.get('url', instance.url)
        # instance.name = validated_data.get('name', instance.name)
        instance.save()
        return instance

    def create(self, validated_data):
        return Group.objects.create(**validated_data)

```


[专题](http://www.django-rest-framework.org/topics/3.0-announcement/#changes-to-prepost-save-hooks)

简化的逻辑。
由于新的serializers API，默认方法处理程序的视图逻辑已经被显著简化。

pre_save和post_save hooks不再存在，而是用perform_create(self, serializer)和perform_update(self, serializer)替换。

这些方法应该通过调用serializer.save()来保存对象实例，并根据需要添加任何附加参数。

它们还可以执行任何自定义的预保存或后保存pre-save or post-save 行为。

例如:
