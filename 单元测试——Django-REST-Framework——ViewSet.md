# 针对ViewSet的测试

https://realpython.com/test-driven-development-of-a-django-restful-api/#database-and-model-setup

这篇是以APIView为主

但是需要测试的是ViewSet,问题主要在于使用reverse()方法获取url总是不行。

解决办法是:

`reverse('{namespace}:{base_name}-list', args=(course_id.id))`

namespace:命令空间

项目下的根url:

`  url(r'^api/v1/courses/', include('courses.urls', namespace='courses')),`

应用下的url:
```
app_name = "courses"
# chapters
chapters_router = DefaultRouter()
chapters_router.register(r'', courses.views.ChapterViewSet,
                base_name='course_chapters')
# courses
    url(r'^', include(courses_router.urls)),
```
Chapter模型中part外键关联Course模型

test_views.py:

```
from django.test import TestCase
from django.urls import reverse
from courses.models import Course
from courses.serializers import *
from accounts.models import User
from courses.views import CourseViewSet
from rest_framework.test import APIRequestFactory


class MultiSubjectViewSetTest(TestCase):
    def test_multisubjectview_set(self):
        view = CourseViewSet.as_view({'get': 'list'})
        usersave = User.objects.create(first_name='Li', last_name='Jun')
        usersave.save()
        user = User.objects.all()[0]
        coursesave = Course.objects.create(course_code='123ll', title='python课程', brief='Python框架介绍', description='详细介绍', created_by=user)
        coursesave.save()
        course_id = Course.objects.all()[0]
        # print(course_id.id, course_id.title)
        request = APIRequestFactory().get(reverse('courses:course_chapters-list', args=(course_id.id,)))
        # factory = APIRequestFactory().get(reverse('courses:part_multisubject-list'))
        print(request)
        response = view(request)
        self.assertEqual(response.status_code, 200)
```

**测试时出现的问题**

```
1、token(最好用Postman测试，可以添加token)

2、view = CourseViewSet.as_view({'get': 'retrieve'})

改为

   view = CourseViewSet.as_view({'get': 'list'})

否则

self.assertEqual(response.status_code, 200)

执行后出现404 != 200
```
注意：测试的时候项目要跑起来