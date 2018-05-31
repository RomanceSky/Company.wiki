一、序列化时嵌套显示外键关联字段
[博客](https://www.ctolib.com/topics-103219.html)
序列化时嵌套显示外键关联字段
```
models.py

from django.db import models

class Hospital(models.Model):
    name = models.CharField()
 
class HospitalPic(models.Model):
    hospital = models.ForeignKey(Hospital)

serializers.py

from rest_framework import serializers

class HospitalSerializer(serializers.HyperlinkedModelSerializer):
    class Meta:
        model = Hospital 
        fields = '__all__'
 
 
class HospitalPicSerializer(serializers.HyperlinkedModelSerializer):
    hospital = HospitalSerializer()
 
    class Meta:
        model = HospitalPic
        fields = '__all__'
```

反向关系嵌套

在 Hospital 序列化结果里嵌套显示 HospitalPic
```
serializers.py

from rest_framework import serializers

class HospitalPicSerializer(serializers.HyperlinkedModelSerializer): 
    class Meta:
        model = HospitalPic
        fields = '__all__'


class HospitalSerializer(serializers.HyperlinkedModelSerializer):
    hospitalpic_set = HospitalPicSerializer(many=Ture)
    class Meta:
        model = Hospital
        fields = '__all__'
```
在序列化对象里添加关联表的字段内容
```

定义一个 serializer Field ，并添加参数 source 指向外键对对应的字段（ source 值其实是从当前序列化的实例的属性）

my_address= serializers.ReadOnlyField(source='address.full_address')

```
在序列化对象里添加自定义内容
```
from django.contrib.auth.models import User
from django.utils.timezone import now
from rest_framework import serializers
 
class UserSerializer(serializers.ModelSerializer):
    days_since_joined = serializers.SerializerMethodField()
 
    class Meta:
        model = User
 
    def get_days_since_joined(self, obj):
        return (now() - obj.date_joined).days

```

```

serializer.data 和 serializer.validated_data
在 serializer 只使用 data 参数实例化的时：

serializer.data 是原始数据（字符串）， serializer.validated_data 是进行数据验证并转换成对应数据类型的数据。
两者者必须在 serializer 调用 is_valid 方法后才能调用
在 serializer 只使用 instance 参数实例化时：
* 只有 serializer.data 没有 serializer.validated_data ，并且 serializer.data 里的数据也是字符串；
* 没有方法 is_valid ；
* 即 is_valid 和 validated_data 只在有data参数实例化时才可调用；
* 在 serializer 里获取原始请求信息
默认的，上下文信息会被传递到 serializer 里，所以在 serializer 可以直接使用 self.context['request'] 来获取请求信息。（在要继承自 viewsets.GenericViewSet 的类里使用的 serializer 才能取到，如果是继承 APIView 的，自己传入即可 serializer = self.serializer_class(data=request.data, context={'request': request}) ）
```
自定义 serializer 字段
```
自定义字段继承 serializers.Field ， to_representation 方法处理出来的数据用来序列化显示， to_internal_value 处理接收到的数据， get_attribute 方法指定这个字段访问的实例属性， get_value 方法指定

class QiNiuField(serializers.Field):
    def get_attribute(self, instance):
        # （序列化时）从模型实例中取一个值给这个字段处理,也可以使用`source`参数指定
        return instance.key
    
    def get_value(self, dictionary):
        # （反序列化时）从传入数据中提取一个值给这个字段处理
        return super(QiNiuField, self).get_value(dictionary)

    def to_representation(self, value):
        # （序列化时）处理出来的数据用来序列化显示
        return value.url

    def to_internal_value(self, data):
        # （反序列化时）处理接收到的数据
        return data['key']
```
嵌套序列化传参[嵌套序列化传参](http://www.django-rest-framework.org/api-guide/serializers/#dealing-with-nested-objects)
```
嵌套序列化，传参问题
官方文档中有这么一个例子 Dealing with nested objects

如果是以 Content-Type:application/json 形式传数据格式传数据，直接嵌套传就可以了 {'user': {'email': 'foobar', 'username': 'doe'}, 'content': 'baz'} ，但如果是以,

但是如果以 Content-Type:form-data 或 Content-Type:x-www-form-urlencoded 上传，则上传 user 信息进不是嵌套，而是就 . 连接了， "user.email":"foobar" .


```

实例上设置额外的属性但是使用validated_data则不可以，只能以关键字参数的形式传递给.save()方法http://www.django-rest-framework.org/topics/3.0-announcement/#serializers
