# 代码

```

from rest_framework import viewsets, permissions, filters, status
from accounts.serializers import MyUsersSerializer, GroupSerializer
from accounts.models import MyUsers, Group

class UserViewSet(DefaultMixin):
    """
    API endpoint for listing and creating chapters
    """
    queryset = MyUsers.objects.all().oreder_by('-date_joined')
    serializer_class = MyUsersSerializer

class GroupViewSet(viewsets.ModelViewSet):
    """
    API endpoint that allows groups to be viewed or edited
    """
    queryset = Group.objects.all()
    serializer_class = GroupSerializer

```

与其编写多个视图，我们将所有常见的行为分组到称为ViewSets的类中。

如果需要的话，我们可以很容易地将其分解为单独的视图，但是使用viewsets使视图逻辑保持良好的组织结构，并且非常简洁。

# URLs

因为我们使用的是viewset而不是视图，我们可以通过简单地将viewsets注册到路由器类，从而自动生成API的URL conf。

同样，如果我们需要对API URL进行更多的控制，我们可以直接使用基于类的视图，并显式地编写URL conf。

最后，我们将包括默认登录和注销视图，以便使用可浏览的API。

这是可选的，但是如果您的API需要身份验证，并且您想使用可浏览的API
```
views.py

# Create your views here.
from rest_framework import viewsets, permissions, filters, status
from accounts.serializers import MyUsersSerializer, GroupSerializer
from accounts.models import MyUsers, Group

class UserViewSet(viewsets.ModelViewSet):
    """
    API endpoint for listing and creating chapters
    """
    queryset = MyUsers.objects.all()
    serializer_class = MyUsersSerializer

class GroupViewSet(viewsets.ModelViewSet):
    """
    API endpoint that allows groups to be viewed or edited
    """
    queryset = Group.objects.all()

urls.py

from django.conf.urls import url, include
import accounts.views
from rest_framework.routers import DefaultRouter
from rest_framework import routers

app_name = "accounts"

accounts_router = DefaultRouter()
accounts_router.register(r'users', accounts.views.UserViewSet,
                 base_name='accounts_user')
accounts_router.register(r'groups', accounts.views.GroupViewSet)

# Wire up our API using automatic URL routing.
# Additionally, we include login URLS for the browsable API.
urlpatterns = [
    # url(r'^accounts/', include(accounts_router.urls))
    url(r'^', include(accounts_router.urls)),
    # rl(r'^', include(router.urls)),
    # 就是 router.DefaultRouter赋值给的router(此处是accounts_router)
    url(r'^api-auth/', include('rest_framework.urls', namespace='rest_framework'))

]
```

访问url:

http://127.0.0.1:8000/api/v1/accounts/groups/

[图片](https://note.youdao.com/yws/res/31943/WEBRESOURCE99a82ba3238cf8b2b99d6b2f85a8b0ac)