homepage: 

    python manage.py runserver 0.0.0.0:8001

QodCore:

    python manage.py runserver 0.0.0.0:8000

浏览器中访问http://127.0.0.1:8001

获取token

复制粘贴到Postman中

如果token失效，可以重新登录获取

cookie里是用来保存的，但是请求的时候header要带上token

同时QodCore中要添加认证:
```

    def admin_permissions(self, actions):
        if self.action in actions:
            self.permission_classes = [permissions.IsAuthenticated, ]
        return super(self.__class__, self).get_permissions()

    permission_classes = (
        permissions.IsAuthenticated,
    )
    def get_permissions(self):
        return self.admin_permissions(('list',))
```