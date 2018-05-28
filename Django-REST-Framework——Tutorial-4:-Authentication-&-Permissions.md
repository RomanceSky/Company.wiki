认证和权限
[认证和权限](https://note.youdao.com/yws/res/32007/WEBRESOURCE7036e96f9e74c33553b782d0197aa612)
图片[图片](https://note.youdao.com/yws/res/32011/WEBRESOURCEbeff7bfa740e152d28ee6f80ea0fb57b)

```
def save(self, *args, **kwargs):
    """
    Use the `pygments` library to create a highlighted HTML
    representation of the code snippet.
    """
    lexer = get_lexer_by_name(self.language)
    linenos = 'table' if self.linenos else False
    options = {'title': self.title} if self.title else {}
    formatter = HtmlFormatter(style=self.style, linenos=linenos,
                              full=True, **options)
    self.highlighted = highlight(self.code, lexer, formatter)
    super(Snippet, self).save(*args, **kwargs)

```
Associating Snippets with Users

现在，如果我们创建了一个代码片段，那么就没有办法将创建代码片段的用户与代码片段实例关联起来。用户不是作为序列化表示的一部分发送的，而是作为传入请求的属性。

我们处理这一问题的方法是在我们的代码片段视图上覆盖一个.perform_create()方法，它允许我们修改实例保存的方式，并处理传入请求或请求URL中隐含的任何信息。

在SnippetList视图类中，添加以下方法:
```
def perform_create(self, serializer):
    serializer.save(owner=self.request.user)

```
我们的序列化器的create()方法现在将传递一个额外的“ owner”字段，以及来自请求的验证数据。


模型之间在序列化类中如何关联
如，在UserSerialize的fileds中显示与其外键关联的Group模型的name字段属性
```
模型中设置外键
class MyUsers(models.Model):
    groups = models.ForeignKey(
        'Group',
        null=False,
        blank=False,
        related_name='groups',
        on_delete=models.CASCADE
    )
views.py中
增加
    def perform_create(self, serializer):
        serializer.save(owner=self.request.user)
class UserViewSet(viewsets.ModelViewSet):

    # A viewset that provides the standard actions

    queryset = MyUsers.objects.all()
    serializer_class = MyUsersSerializer

    def get(self, request, *args, **kwargs):
        return self.list(request, *args, **kwargs)

    def post(self, request, *args, **kwargs):
        return self.create(request, *args, **kwargs)

    def perform_create(self, serializer):
        serializer.save(owner=self.request.user)
我们的序列化器的create()方法现在将传递一个额外的“groups”字段，以及来自请求的验证数据。

Updating our serializer

通过    groups = serializers.ReadOnlyField(source='groups.name') 关联
from rest_framework import serializers
from rest_framework import status

from accounts.models import MyUsers, Group

class GroupSerializer(serializers.HyperlinkedModelSerializer):
    class Meta:
        model = Group
        fields = ('id', 'url', 'name')

class MyUsersSerializer(serializers.HyperlinkedModelSerializer):
    # groups = serializers.PrimaryKeyRelatedField(read_only=True)
    groups = serializers.ReadOnlyField(source='groups.name')

    class Meta:
        model = MyUsers
        fields = ('id', 'name', 'email', 'url', 'groups')

```
[结果图](https://note.youdao.com/yws/res/32009/WEBRESOURCE2f193bd75be189df59cc6b2e4182f982)

关联
代码
```
models.py:

class MyUsers(models.Model):
    groups = models.ForeignKey(
        'Group',
        null=False,
        blank=False,
        related_name='myusers',
        on_delete=models.CASCADE
    )
serializers.py:
from rest_framework import serializers
from rest_framework import status

from accounts.models import MyUsers, Group

class GroupSerializer(serializers.HyperlinkedModelSerializer):
    class Meta:
        model = Group
        fields = ('id', 'url', 'name')

class MyUsersSerializer(serializers.HyperlinkedModelSerializer):
    # myusers = serializers.PrimaryKeyRelatedField(read_only=True)
    myusers = serializers.StringRelatedField(source='groups.name')
    # highlight = serializers.HyperlinkedIdentityField(view_name='accounts:myusers', format='html'
    groups = serializers.PrimaryKeyRelatedField(
        queryset=Group.objects.all()
    )

    class Meta:
        model = MyUsers
        fields = ('id', 'name', 'email', 'url', 'groups', 'myusers')

```
最终效果图[图片](https://note.youdao.com/yws/res/32033/WEBRESOURCE748bea7c109461789ecac986db4ed9ae)

Note: Make sure you also add 'group', to the list of fields in the inner Meta class.
这个领域正在做一些非常有趣的事情。
source参数控制用于填充字段的属性，并且可以指向序列化实例的任何属性。
它还可以使用上面所示的点符号，在这种情况下，它将遍历给定的属性，就像使用Django的模板语言一样。

我们添加的字段是无类型ReadOnlyField类，与其他类型的字段相比，如CharField、BooleanField等…未类型化的ReadOnlyField始终是只读的，并将用于序列化的表示，但是当它们被反序列化时，将不会用于更新模型实例。我们还可以在这里使用CharField(read_only=True)。

Adding required permissions to views
现在，代码片段与用户相关联，我们希望确保只有经过身份验证的用户能够创建、更新和删除代码片段。

REST框架包含许多权限类，我们可以使用这些类来限制谁可以访问给定的视图。
在这种情况下，我们要查找的是IsAuthenticatedOrReadOnly，

它将确保经过身份验证的请求获得读写访问，

而未经身份验证的请求将获得只读访问。

首先在views模块中添加以下导入。
```
from rest_framework import permissions
permission_classes = (permissions.IsAuthenticatedOrReadOnly,)

```

Adding login to the Browsable API
如果您现在打开浏览器并导航到browsable API，您将发现您不再能够创建新的代码片段。
为了做到这一点，我们需要能够以用户身份登录。

我们可以通过在我们的项目级别的url中编辑URLconf，为可浏览的API添加一个登录视图。py文件。

在文件的顶部添加以下导入:
from django.conf.urls import include
并且，在文件的最后，添加一个模式，以包含可浏览的API的登录和注销视图。
urlpatterns += [
    url(r'^api-auth/', include('rest_framework.urls')),
]
r^ api-auth /”模式实际上可以使用任何你想要的URL。
现在，如果你再次打开浏览器并刷新页面，你会看到页面右上角的“Login”链接。如果您以先前创建的用户之一的身份登录，那么您将能够再次创建代码片段。

一旦您创建了一些代码片段，导航到“/users/”端点，并注意到该表示包含了与每个用户相关的代码片段id列表，在每个用户的“snippet”字段中。

Object level permissions
创建自定义的权限
实际上，我们希望所有代码片段都能被任何人看到，但也要**确保只有创建了代码片段的用户才能够更新或删除它。**

要做到这一点，我们需要创建一个自定义权限。

在片段应用程序中，创建一个新的文件permissions.py。
[自定义权限图1](https://note.youdao.com/yws/res/32013/WEBRESOURCEe8e379573e2fd62080f67d6adab6c6c5)

[自定义权限图2 ](https://note.youdao.com/yws/res/32015/WEBRESOURCE8bd60f3e544b0eb9250b07776aaa373e)

Authenticating with the API
[测试结果](https://note.youdao.com/yws/res/32017/WEBRESOURCE9a97db95376c013081ce2ef4c2e1e1f2)
