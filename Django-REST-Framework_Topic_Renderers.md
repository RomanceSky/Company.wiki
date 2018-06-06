# Renderers

实例:
```
from rest_framework.views import APIView
from django.shortcuts import HttpResponse
from django.http import JsonResponse
from rest_framework.versioning import URLPathVersioning
from rest_framework.reverse import _reverse
from app01 import models
from rest_framework.parsers import JSONParser, FormParser, MultiPartParser


class TestView(APIView):
    """会员注册视图"""

    def post(self, request, *args, **kwargs):
        """获取提交的用户名和密码，如果正确则生成token并返回"""
        print(request.body)
        print(request.data)
        from django.core import serializers
        data = serializers.serialize("xml", models.Card.objects.all())
        print(data)
        print(type(data))
        return HttpResponse(data, status=200)
https://www.cnblogs.com/zknublx/p/6061822.html
```
