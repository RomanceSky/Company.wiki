目前，我们的API中的关系用主键表示。

在本教程的这一部分中，我们将通过使用超链接来提高API的内聚性和可发现性。

Creating an endpoint for the root of our API

现在我们有“Group”和“MyUsers”的端点，但是我们的API没有一个入口点。

要创建一个，我们将使用一个常规的基于功能的视图和我们前面介绍的@api_view decorator。

在你的snippets/views.py(accounts/views.py) 添加:

[第一步](https://note.youdao.com/yws/res/32019/WEBRESOURCE6eb33c929fa237261001a5107a8ed3ce)

出错原因是将方法写在UserViewSet类下面了，似乎不能被包含在类下面

```
urls.py:

urlpatterns = [
    url(r'^$', views.api_root),
    url(r'^myusers/(?P<pk>[0-9]+)/highlight/$', views.MyUsersHighlight.as_view())
]

views.py:

from rest_framework.decorators import api_view
from rest_framework.response import Response
from rest_framework.reverse import reverse
from rest_framework import renderers
from rest_framework.response import Response
from accounts.serializers import MyUsersSerializer, GroupSerializer
from accounts.models import MyUsers, Group

permission_classes = (permissions.IsAuthenticatedOrReadOnly,
                      IsOwnerOrReadOnly
                            )

@api_view(['GET'])
def api_root(request, format=None):
    return Response({
        'MyUsers': reverse('accounts:accounts_user-list', request=request.format)
        # 'Group': reverse('')
    })
class UserViewSet(viewsets.ModelViewSet):
    # A viewset that provides the standard actions
    queryset = MyUsers.objects.all()
    serializer_class = MyUsersSerializer
    #  add that custom permission to our snippet instance endpoint,

```
Creating an endpoint for the highlighted snippets

Hyperlinking our API

处理实体之间的关系是Web API设计中更具挑战性的方面之一。有很多不同的方式来表示一种关系:

使用主键。
使用实体之间的超链接。
在相关的实体上使用一个唯一的识别slug字段。
使用相关实体的默认字符串表示形式。
在父表示中嵌套相关的实体。
其他自定义表示。


REST框架支持所有这些样式，并可以将它们应用于转发或反向关系，或跨自定义管理器(例如通用的外键)应用它们。

在本例中，我们希望使用实体之间的超链接样式。为了做到这一点，我们将修改我们的序列化器，以扩展超链接的ModelSerializer而不是现有的ModelSerializer。

HyperlinkedModelSerializer与ModelSerializer有以下区别:

默认情况下不包含id字段。
它包括一个url字段，使用超链接地址字段。
关系使用超链接字段，而不是PrimaryKeyRelatedField。
我们可以很容易地重写现有的序列化器来使用超链接。在你的snippets/serializers.py添加:

通过reverse的方式来访问url
```
urls.py:
from django.contrib import admin
from django.urls import path
from django.conf.urls import include, url
# URL Patterns
urlpatterns = [
    # path('admin/', admin.site.urls),
    url(r'^api/v1/accounts/', include('accounts.urls', namespace='accounts')), 
]

urls.py:
from django.conf.urls import url, include
import accounts.views
from rest_framework.routers import DefaultRouter
from rest_framework import routers
from rest_framework.urlpatterns import format_suffix_patterns
from accounts import views
app_name = "accounts"

accounts_router = DefaultRouter()
accounts_router.register(r'users', accounts.views.UserViewSet,
                 base_name='user')
accounts_router.register(r'groups', accounts.views.GroupViewSet)

# Wire up our API using automatic URL routing.
# Additionally, we include login URLS for the browsable API.
urlpatterns = accounts_router.urls

urlpatterns = [
    url(r'^$', views.api_root),
    url(r'^myusers/(?P<pk>[0-9]+)/highlight/$', views.MyUsersHighlight.as_view()),
    url(r'^', include(accounts_router.urls)),
    # 就是 router.DefaultRouter赋值给的router(此处是accounts_router)
    # url(r'^api-auth/', include('rest_framework.urls', namespace='rest_framework'))

]
# urlpatterns = format_suffix_patterns(urlpatterns)
views.py:
from pygments import highlight
from rest_framework import viewsets
from rest_framework import permissions
from accounts.permissions import IsOwnerOrReadOnly
from rest_framework.decorators import api_view
from rest_framework.response import Response
from rest_framework.reverse import reverse
from rest_framework import renderers
from rest_framework.response import Response
from accounts.serializers import MyUsersSerializer, GroupSerializer
from accounts.models import MyUsers, Group

permission_classes = (permissions.IsAuthenticatedOrReadOnly,
                      IsOwnerOrReadOnly
                            )

@api_view(['GET'])
def api_root(request, format=None):
    return Response({
        'MyUsers': reverse('accounts:user-list', request=request, format=format),
        # 'Group': reverse('')
    })
class UserViewSet(viewsets.ModelViewSet):
    # A viewset that provides the standard actions
    queryset = MyUsers.objects.all()
    serializer_class = MyUsersSerializer


class MyUsersHighlight(generics.GenericAPIView):
    queryset = MyUsers.objects.all()
    renderer_classes = (renderers.StaticHTMLRenderer,)

    def get(self, request, *args, **kwargs):
        myusers = self.get_object()
        print(myusers)
        return Response(myusers.highligted)

class GroupViewSet(viewsets.ModelViewSet):
    queryset = Group.objects.all()
    serializer_class = GroupSerializer

    def perform_create(self, serializer):
        serialize.save()

```
访问http://127.0.0.1:8000/api/v1/accounts/
响应的结果：
```
{
    "MyUsers": "http://127.0.0.1:8000/api/v1/accounts/users/"
}
```
[图](https://note.youdao.com/yws/res/32021/WEBRESOURCEca5ee0400d0e245c2d5fab2a2d459563)

访问http://127.0.0.1:8000/api/v1/accounts/users/的结果
```
[
    {
        "id": 5,
        "name": "jun",
        "email": "1171029921@qq.com",
        "url": "http://www.baidu.com",
        "groups": "第一个群组"
    },
    {
        "id": 6,
        "name": "12",
        "email": "1212112@qq.com",
        "url": "http://www.baidu.com",
        "groups": "第一个群组"
    }
]
```
如果是要反向获取MyUsersHighlight的url
```
urls.py:
    url(r'^myusers/(?P<pk>[0-9]+)/highlight/$', views.MyUsersHighlight.as_view(), name='myusers'),

```
则下面的方法改为
```
        'MyUsers': reverse('accounts:myusers', args=(1,),request=request, format=format),
注意：无论什么视图，只要有namespace，就一定要在reverse的时候写成namespace:xxxx(xx可以是urlname或者basename-list，根据视图类型确定，如果需要参数可以给个参数args=(1,))
```
```

@api_view(['GET'])
def api_root(request, format=None):
    return Response({
        'MyUsers': reverse('accounts:myusers', args=(1,),request=request, format=format),
        # 'Group': reverse('')
    })

```
测试结果访问http://127.0.0.1:8000/api/v1/accounts/
```
{
    "MyUsers": "http://127.0.0.1:8000/api/v1/accounts/myusers/1/highlight/"
}
```
[图](https://note.youdao.com/yws/res/32023/WEBRESOURCE33f2dc7e722d69b02af974d72ca3ea04)

思考
```
class SnippetSerializer(serializers.HyperlinkedModelSerializer):
    owner = serializers.ReadOnlyField(source='owner.username')
    highlight = serializers.HyperlinkedIdentityField(view_name='snippet-highlight', format='html')

    class Meta:
        model = Snippet
        fields = ('url', 'id', 'highlight', 'owner',
                  'title', 'code', 'linenos', 'language', 'style')


class UserSerializer(serializers.HyperlinkedModelSerializer):
    snippets = serializers.HyperlinkedRelatedField(many=True, view_name='snippet-detail', read_only=True)

    class Meta:
        model = User
        fields = ('url', 'id', 'username', 'snippets')
Notice that we've also added a new 'highlight' field. This field is of the same type as the url field, except that it points to the 'snippet-highlight' url pattern, instead of the 'snippet-detail' url pattern.

Because we've included format suffixed URLs such as '.json', we also need to indicate on the highlight field that any format suffixed hyperlinks it returns should use the '.html' suffix.

什么时候需要加many=True
```
