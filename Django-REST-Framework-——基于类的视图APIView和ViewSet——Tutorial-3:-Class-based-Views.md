APIView

[APIView]

与ViewSet的区别
应该是.get() or .post()并没有与CURD对应

问题

(AttributeError: type object 'UserViewSet' has no attribute 'get_extra_actions')
分析：
路由错误
```
urls.py
from accounts import views
url(r'^snippets/(?P<pk>[0-9]+)/$', views.SnippetDetail.as_view()),
```


def get_object(self, pk):
        try:
[Marking extra actions for routing](http://www.django-rest-framework.org/api-guide/viewsets/#marking-extra-actions-for-routing)
        
这个方法应该是在3.0中被移除了

Tutorial 3: Class-based Views

[图](https://note.youdao.com/yws/res/32001/WEBRESOURCEca7d5e9acc0888b6a8109ea3abeda600)

[图](https://note.youdao.com/yws/res/32003/WEBRESOURCEa891a9794cb86d8ade5dda56e4b0f49c)


使用mixin
使用基于类的视图的最大好处之一是，它允许我们轻松地编写可重用的行为片段。

到目前为止，我们所使用的创建/检索/更新/删除操作与我们创建的任何模型支持的API视图都非常相似。这些常见的行为是在REST框架的mixin类中实现的。

让我们看看如何通过使用mixin类来编写视图。这是我们的views.py模块。

我们会花点时间来看看这里到底发生了什么。我们使用GenericAPIView构建视图，并添加ListModelMixin和CreateModelMixin。

基类提供了核心功能，而mixin类提供了.list()和.create()操作。然后我们显式地将get和post方法绑定到相应的操作。简单到目前为止。

[图](https://note.youdao.com/yws/res/32005/WEBRESOURCE5c013a28a732333f9bf2e1054ce57e69)

AttributeError: type object 'UserViewSet' has no attribute 'get_extra_actions'

非常相似。我们再次使用GenericAPIView类来提供核心功能，并添加mixin以提供.retrieve()、.update()和.destroy()操作。

```
使用mixin类，我们重写了视图，使用的代码比以前稍微少一些，但是我们可以更进一步。REST框架提供了一组已经混合的通用视图，我们可以使用它来减少视图。py模块甚至更多。
from snippets.models import Snippet
from snippets.serializers import SnippetSerializer
from rest_framework import generics


class SnippetList(generics.ListCreateAPIView):
    queryset = Snippet.objects.all()
    serializer_class = SnippetSerializer


class SnippetDetail(generics.RetrieveUpdateDestroyAPIView):
    queryset = Snippet.objects.all()
    serializer_class = SnippetSerializer

```



Topice:ViewSets

# ViewSet

让我们定义一个简单的viewset，它可以用于列表或检索系统中的所有用户

[实例](https://note.youdao.com/yws/res/31989/WEBRESOURCE149b46ed761f5c5d9322412da5281b72)

[实例2](https://note.youdao.com/yws/res/31995/WEBRESOURCE04a9c510f17902a2d0aca848a09036a6)

[实例3](https://note.youdao.com/yws/res/31993/WEBRESOURCEe46d69fab5f9f0a9fca72c345eb4b50b)

如果需要，我们可以将这个视图绑定到两个单独的视图，比如:
```
user_list = UserViewSet.as_view({'get': 'list'})
user_detail = UserViewSet.as_view({'get': 'retrieve'})
```
通常我们不会这样做，而是用一个路由器注册viewset，并允许自动生成urlconf。
```
from myapp.views import UserViewSet
from rest_framework.routers import DefaultRouter

router = DefaultRouter()
router.register(r'users', UserViewSet, base_name='user')
urlpatterns = router.urls
```

与其编写自己的viewsets，还需要使用现有的提供默认行为集的基类。例如:
```

class UserViewSet(viewsets.ModelViewSet):
    """
    A viewset for viewing and editing user instances.
    """
    serializer_class = UserSerializer
    queryset = User.objects.all()
使用ViewSet类比使用视图类有两个主要优点。

重复的逻辑可以组合成一个类。在上面的例子中，我们只需要指定queryset一次，它将在多个视图中使用。
通过使用路由器，我们不再需要处理连接自己的URL。
这两种情况都需要权衡
使用常规视图和URL confs更加明确，并给予您更多的控制。
如果您想要快速地启动和运行，或者当您有一个大型的API，并且想要始终执行一致的URL配置时，ViewSets是很有帮助的。

演示标准的空视图集。
将由路由器类处理的操作。

如果您正在使用格式后缀，请确保也包括。
每个动作的“format=None”关键字参数。
class UserViewSet(viewsets.ViewSet):
    """
    Example empty viewset demonstrating the standard
    actions that will be handled by a router class.

    If you're using format suffixes, make sure to also include
    the `format=None` keyword argument for each action.
    """

    def list(self, request):
        pass

    def create(self, request):
        pass

    def retrieve(self, request, pk=None):
        pass

    def update(self, request, pk=None):
        pass

    def partial_update(self, request, pk=None):
        pass

    def destroy(self, request, pk=None):
        pass
```

内省ViewSet行动Introspecting ViewSet actions
在调度期间，当前 action 的名称可以通过 .action 属性获得。您可以检查 .action 以根据当前 action 调整行为。

例如，您可以将权限限制为只有 admin 才能访问 list 以外的其他 action【参考掘金】
实例
实例化并返回此视图所需的权限列表

问题:
UnboundLocalError: local variable 'permission_classes' referenced before assignment

Marking extra actions for routing

```
为路由标记额外的操作。

如果您有可以路由的特别方法，您可以将它们标记为@action decorator。与常规操作一样，可以为对象列表或单个实例指定额外的操作。为了表示这一点，将详细参数设置为True或False。路由器将相应地配置它的URL模式。例如，DefaultRouter将配置细节操作以在其URL模式中包含pk。

额外行动的一个更完整的例子:
```
A more complete example of extra actions:


get_object()【掘金】[掘金](https://juejin.im/post/5a66fc64f265da3e4e25c6e7)
# 一般访问的url都为/obj/id/这种新式

# get_object()可以获取到这个id的对象
    	
【装饰器补充】
装饰器可以只为路由视图设置额外的参数。
http://guangyao.xyz/blog/post/admin/django-rest-framework%E7%BF%BB%E8%AF%91-ViewSets

