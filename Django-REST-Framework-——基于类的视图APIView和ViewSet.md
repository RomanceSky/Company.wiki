APIView

[APIView]

与ViewSet的区别
应该是.get() or .post()并没有与CURD对应

问题

(AttributeError: type object 'UserViewSet' has no attribute 'get_extra_actions')

ViewSet

让我们定义一个简单的viewset，它可以用于列表或检索系统中的所有用户。