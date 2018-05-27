ViewSets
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
**为路由标记额外的操作**
[图](https://note.youdao.com/yws/res/31997/WEBRESOURCE51da56671e2efee1aa406b6592db6006)

如果您有可以路由的特别方法，您可以将它们标记为@action decorator。与常规操作一样，可以为对象列表或单个实例指定额外的操作。为了表示这一点，将详细参数设置为True或False。路由器将相应地配置它的URL模式。例如，DefaultRouter将配置细节操作以在其URL模式中包含pk。

额外行动的一个更完整的例子
```
A more complete example of extra actions:


get_object()【掘金】[掘金](https://juejin.im/post/5a66fc64f265da3e4e25c6e7)
# 一般访问的url都为/obj/id/这种新式

# get_object()可以获取到这个id的对象


补充[图](https://note.youdao.com/yws/res/31999/WEBRESOURCE65684b0e3ee11f20d29c481be1c9f53d)

    	
【装饰器补充】
装饰器可以只为路由视图设置额外的参数。
http://guangyao.xyz/blog/post/admin/django-rest-framework%E7%BF%BB%E8%AF%91-ViewSets
decorator还可以额外获取为路由视图设置的额外参数。例如:
```
 @action(methods=['post'], detail=True, permission_classes=[IsAdminOrIsSelf])
    def set_password(self, request, pk=None):
       ...

```
这些decorator将在缺省情况下路由GET请求，但也可以通过设置方法参数来接受其他HTTP方法。例如:
```
   @action(methods=['post', 'delete'], detail=True)
    def unset_password(self, request, pk=None):
       ...
The two new actions will then be available at the urls 

^users/{pk}/set_password/$ 

and 

^users/{pk}/unset_password/$

To view all extra actions, call the ****.get_extra_actions() ****method.
 ```
**Reversing action URLs**


