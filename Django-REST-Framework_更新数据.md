https://blog.csdn.net/l_vip/article/details/79156113
https://blog.csdn.net/l_vip/article/details/79156113
https://blog.csdn.net/l_vip/article/details/79156113

使用.validated_data代替.object。

如果在保存之前需要检查数据，那么现在必须使用.validated_data属性，而不是使用.object属性，该属性不再存在。

现在，您可以使用.validated_data来检查经过清理的传入值，而不是使用.object来检查部分构造的实例。

此外，不能直接在实例上设置额外的属性，而是将它们作为关键字参数传递给.save()方法。

对应的代码如下: