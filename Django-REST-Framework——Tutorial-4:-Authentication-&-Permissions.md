认证和权限
[认证和权限](https://note.youdao.com/yws/res/32007/WEBRESOURCE7036e96f9e74c33553b782d0197aa612)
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

```
[结果图](https://note.youdao.com/yws/res/32009/WEBRESOURCE2f193bd75be189df59cc6b2e4182f982)

