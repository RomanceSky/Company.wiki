APIView

[APIView]

与ViewSet的区别
应该是.get() or .post()并没有与CURD对应

问题

(AttributeError: type object 'UserViewSet' has no attribute 'get_extra_actions')
def get_object(self, pk):
        try:
        
这个方法应该是在3.0中被移除了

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
```


