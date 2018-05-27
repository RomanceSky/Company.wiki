1-Serializers

[Serializers](https://note.youdao.com/yws/res/31980/WEBRESOURCE5c4876a9dedd4fa54e64a2dcae6fe595)

[Serializers](https://note.you[图](https://note.youdao.com/yws/res/31977/WEBRESOURCE598b837b1dda9b6bc3a9879fa1d37e0b)dao.com/yws/res/31962/WEBRESOURCEf7adb3c87968bab879c97fb6e98d2e60)

serializer类的第一部分定义了被序列化/反序列化的字段。

create()和update()方法定义 在**调用serializer.save()**时如何创建或修改完整的实例。

使用序列化器

[使用序列化器](https://note.youdao.com/yws/res/31965/WEBRESOURCE81523c9b6e6a1538f447e1fad09ed948)

[图](https://note.youdao.com/yws/res/31970/WEBRESOURCE767719c34325583460cf25c03de1255c)

反序列化

[图片](https://note.youdao.com/yws/res/31973/WEBRESOURCE35ba0d115770f0c86bbcb205316e7c1d)

[图片](https://note.youdao.com/yws/res/31974/WEBRESOURCEa74a197ed70f3d0e003d92140a61947d)

使用ModelSerializers

序列化QuerySet

[图](https://note.youdao.com/yws/res/31977/WEBRESOURCE598b837b1dda9b6bc3a9879fa1d37e0b)

[图](https://note.youdao.com/yws/res/31978/WEBRESOURCEbbe0eddb9344190fd9422f1dff53fba6)、、

使用ModelSerializer类重构我们的序列化器

重要的是要记住，ModelSerializer类没有做任何特别不可思议的事情，它们只是创建序列化类的快捷方式:

一组自动确定的字段。

create() and update() 方法的简单默认实现。

Writing regular Django views using our Serializer
使用新的Serializer类编写一些API视图。目前，我们不会使用REST框架的其他特性，我们只会将视图写入常规Django视图

问题
```
TypeError: 'Group' object is not iterable
    groups = serializers.PrimaryKeyRelatedField(many=True, read_only=True)
改为
    groups = serializers.PrimaryKeyRelatedField(read_only=True)

类似的，如果嵌套的关联字段可以接收一个列表，那么应该将many=True标志传递给嵌套的序列化器。
```
[answer](https://q1mi.github.io/Django-REST-framework-documentation/api-guide/serializers_zh/)

```
这一切应该让人感到非常熟悉——与使用常规的Django视图并没有太大的区别。

请注意，我们不再显式地将请求或响应绑定到给定的内容类型。

request.data可以处理传入的json请求，但它也可以处理其他格式。

类似地，我们使用数据返回响应对象，但允许REST框架将响应呈现为我们的正确内容类型。
```

[格式后缀](https://note.youdao.com/yws/res/31986/WEBRESOURCE3e0b071eb9416640cb0464ccf002067d)

ModelSerializer
```
queryset = Group.objects.all()
serializer_class = GroupSerializer
是必须的
```
APIView

serializer = 中的serializer是指（如果不明确指定的话）