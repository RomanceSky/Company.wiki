Tutorial 6: ViewSets & Routers

REST框架包含处理视图集的抽象，这允许开发人员集中精力建模API的状态和交互，并根据常见的约定将URL构建自动处理。

ViewSet类几乎与视图类一样，只是它们提供了诸如读取或更新之类的操作，而不是诸如get或put之类的方法处理程序。

ViewSet类只在最后时刻绑定到一组方法处理程序，当它被实例化为一组视图时，通常是通过使用一个路由器类来处理为您定义URL conf的复杂性。

Refactoring to use ViewSets

让我们使用当前的视图集，并将其重构为视图集。

首先，让我们将UserList和UserDetail视图重构为单个UserViewSet。我们可以删除两个视图，并将它们替换为一个类:

这里，我们使用ReadOnlyModelViewSet类自动提供默认的“只读”操作。我们仍然像在使用常规视图时那样设置queryset和serializer_class属性，但是我们不再需要向两个单独的类提供相同的信息。

接下来，我们将替换SnippetList、SnippetDetail和snippe大腿视图类。我们可以删除三个视图，然后再用一个类替换它们。
```

class UsersViewSet(viewsets.ModelViewSet):
    """
    This viewset automatically provides `list`, `create`, `retrieve`,
    `update` and `destroy` actions.

    Additionally we also provide an extra `highlight` action.
    """
    queryset = MyUsers.objects.all()
    serializer_class = MyUsersSerializer
    permission_classes = (permissions.IsAuthenticatedOrReadOnly,
                          IsOwnerOrReadOnly,)

    @action(detail=True, renderer_classes=[renderers.StaticHTMLRenderer])
    def highlight(self, request, *args, **kwargs):
        myusers = self.get_object()
        return Response(myusers.highlighted)

    def perform_create(self, serializer):
        serializer.save(groups=self.request.user)
```


这次我们使用了ModelViewSet类，以获得完整的默认读和写操作集。

注意，我们还使用@action decorator创建了一个名为highlight的自定义动作。可以使用这个decorator添加任何不符合标准创建/更新/删除样式的自定义端点。

使用@action decorator的自定义操作将在默认情况下响应GET请求。如果我们想要一个响应POST请求的操作，我们可以使用方法参数。

缺省情况下，自定义操作的url依赖于方法名本身。如果您想要更改url的构造方式，可以将url_path包含为decorator关键字参数。

Binding ViewSets to URLs explicitly

当我们定义URLConf时，处理程序方法只绑定到操作。为了查看引擎盖下发生了什么，让我们首先从我们的视图中显式地创建一组视图。

在片段/ url。py文件将ViewSet类绑定到一组具体视图中。

In the snippets/urls.py file we bind our ViewSet classes into a set of concrete views.


注意我们如何从每个ViewSet类创建多个视图，通过将http方法绑定到每个视图所需的操作。

现在我们将资源绑定到具体视图中，我们可以像往常一样使用URL conf注册视图。

对于@action装饰器的解释——ViewSets章节
```
decorator还可以额外获取为路由视图设置的额外参数。例如:

为路由标记额外的操作。
如果您有可以路由的特别方法，您可以将它们标记为@action decorator。与常规操作一样，可以为对象列表或单个实例指定额外的操作。为了表示这一点，将详细参数设置为True或False。路由器将相应地配置它的URL模式。例如，DefaultRouter将配置细节操作以在其URL模式中包含pk。
```

没有掌握的

http://www.atjiang.com/django-rest-tut5-relationships-and-hyperlinked-apis/

Binding ViewSets to URLs explicitly