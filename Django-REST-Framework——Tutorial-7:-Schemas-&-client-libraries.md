1. 核心API

为了提供模式支持REST框架使用核心API。

Core API是描述API的文档规范。它用于提供可用端点的内部表示格式和API公开的可能交互。它可以是使用服务器端，也可以是客户端。

当使用服务器端时，核心API允许API支持对多种模式或超媒体格式的呈现。

当使用客户端时，核心API允许动态驱动的客户端库，它可以与公开支持的模式或超媒体格式的任何API交互。

2、Adding a schema

REST框架支持显式定义的模式视图，或自动生成模式。

由于我们使用的是viewset和路由器，所以我们可以简单地使用自动模式生成。

为了包含API模式，您需要安装coreapi python包。

我们现在可以为我们的API包括一个模式，包括在我们的URL配置中包含一个自动生成的模式视图。

代码
```
urls.py

from rest_framework.schemas import get_schema_view

schema_view = get_schema_view(title='Pastebin API')


urlpatterns = [
    url(r'^schema/$', schema_view),
]
views.py
# Create your views here.
from rest_framework import viewsets, permissions, filters, status
from rest_framework import mixins
from rest_framework.views import APIView
from rest_framework import generics
from django.shortcuts import get_object_or_404
# from rest_framework.permissions import IsAdmin
from pygments.lexers import get_lexer_by_name
from pygments.formatters.html import HtmlFormatter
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
from rest_framework.decorators import action
from rest_framework.response import Response

permission_classes = (permissions.IsAuthenticatedOrReadOnly,
                      IsOwnerOrReadOnly
                            )

class UserViewSet(viewsets.ModelViewSet):
    """
    This viewset automatically provides `list` and `detail` actions.
    """
    queryset = MyUsers.objects.all()
    serializer_class = MyUsersSerializer


# Creating an endpoint for the highlighted snippets
class MyUsersHighlight(generics.GenericAPIView):
    queryset = MyUsers.objects.all()
    renderer_classes = (renderers.StaticHTMLRenderer,)

    def get(self, request, *args, **kwargs):
        # print(request.query_params(id))
        # print(request.get(id))
        myusers = self.get_object()
        print(myusers)
        # return Response(myusers.highligted)
        return response('xixi')


@api_view(['GET'])
def api_root(request, format=None):
    return Response({
        'MyUsers': reverse('accounts:myusers', args=(1,),request=request, format=format),
        # 'Group': reverse('')
    })


class GroupViewSet(viewsets.ModelViewSet):
    queryset = Group.objects.all()
    serializer_class = GroupSerializer

    def perform_create(self, serializer):
        serialize.save()

```
访问http://127.0.0.1:8000/api/v1/accounts/schema/
[显示结果](https://note.youdao.com/yws/res/32025/WEBRESOURCE063e2c8951cb0ebac335621cc44f9d48)
```
GET /api/v1/accounts/schema/
HTTP 200 OK
Allow: GET, HEAD, OPTIONS
Content-Type: application/coreapi+json
Vary: Accept

{
    "_type": "document",
    "_meta": {
        "url": "http://127.0.0.1:8000/api/v1/accounts/schema/",
        "title": "Pastebin API"
    },
    "accounts": {
        "groups": {
            "list": {
                "_type": "link",
                "url": "/api/v1/accounts/groups/",
                "action": "get"
            },
            "create": {
                "_type": "link",
                "url": "/api/v1/accounts/groups/",
                "action": "post",
                "encoding": "application/json",
                "fields": [
                    {
                        "name": "url",
                        "location": "form",
                        "schema": {
                            "_type": "string",
                            "title": "Url",
                            "description": ""
                        }
                    },
                    {...
```
Using a command line client

[使用客户端显示结果](https://note.youdao.com/yws/res/32027/WEBRESOURCE55a999bce1a014665a63969b5362260f)


我们还没有进行身份验证，所以现在我们只能看到只读端点，这与我们如何设置API的权限是一致的。

让我们尝试使用命令行客户端列出现有的MyUsers片段:

(Desginenv) charolimdeMacBook-Air:Floral charolim$ coreapi action accounts list
{
    "MyUsers": "http://127.0.0.1:8000/api/v1/accounts/myusers/1/highlight/"
}

