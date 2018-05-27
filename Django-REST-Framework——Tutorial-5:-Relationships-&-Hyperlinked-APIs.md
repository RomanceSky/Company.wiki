目前，我们的API中的关系用主键表示。
在本教程的这一部分中，我们将通过使用超链接来提高API的内聚性和可发现性。

Creating an endpoint for the root of our API
现在我们有“Group”和“MyUsers”的端点，但是我们的API没有一个入口点。
要创建一个，我们将使用一个常规的基于功能的视图和我们前面介绍的@api_view decorator。在你的snippets/views.py(accounts/views.py) 添加:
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





