新特性

[3.0版本](https://note.youdao.com/yws/res/31913/WEBRESOURCE37c03fd660d3911d97f2af33ae485d06)

Writable nested serialization.
可写嵌套序列化

REST framework 2.x支持 writable nested serialization, but the behavior was complex and non-obvious

要使用可写嵌套序列化，您需要在序列化器类上声明一个嵌套字段，并显式地编写create()和/或update()方法。


