Documenting your API

coreapi库是API文档的依赖项。确保安装最新版本。pygments和markdown库是可选的，但推荐使用。

要安装API文档，您需要将其包含在您的项目URLconf中:

```
from rest_framework.documentation import include_docs_urls
    url(r'^docs/', include_docs_urls(title='My API title'))
```

注意:默认情况下，include_docs_url将配置底层SchemaView以生成公共模式。这意味着视图不会以请求实例实例化。也就是说，在视图内部。请求将没有。

与该行为方法(如get_serializer或get_serializer_class等)兼容，该方法检查self。请求或,尤其是self.request。用户可能需要调整以处理这种情况。

您可以通过调用include_docs_url与public=False来确保视图得到一个请求实例:

`django.urls.exceptions.NoReverseMatch: 'api-docs' is not a registered namespace

原因:[doc的url必须在项目urls.py中（根url）](https://stackoverflow.com/questions/45829200/django-rest-api-docs-is-not-a-registered-namespace)
`
代码
```

from django.contrib import admin
from django.urls import path
from django.conf.urls import include, url
from rest_framework.documentation import include_docs_urls

# URL Patterns
urlpatterns = [
    # path('admin/', admin.site.urls),
    url(r'^docs/', include_docs_urls(title='My API title',  public=False)),
    url(r'^api/v1/accounts/', include('accounts.urls', namespace='accounts')),
]

```
结果图[浏览器图](https://note.youdao.com/yws/res/32029/WEBRESOURCE2317b1f2b93e206b6a1bf805b88e0047)[postman测试图](https://note.youdao.com/yws/res/32031/WEBRESOURCEbf9250ec5042a275a0695be6d78fabfe)