
# token的创建
```
from knox.models import AuthToken

class UserLoginView(GenericAPIView):
    serializer_class = UserSerializer
    authentication_classes = (SWPAuth,)
    permission_classes = (IsAuthenticated,)

    def post(self, request):
        """User login with username and password."""
        token = AuthToken.objects.create(request.user)
        return Response({
            'user': UserProfileSerializer(request.user).data,
            'token': token,
            'expired_at': datetime.datetime.now() + datetime.timedelta(hours=10)
        })


class UserLogoutView(GenericAPIView):
    authentication_classes = (
        TokenAuthentication,
    )
    permission_classes = (
        permissions.IsAuthenticated,
    )

    def post(self, request):
        AuthToken.objects.filter(user=request.user).update(expires=datetime.datetime.now())
        return Response(status=status.HTTP_200_OK)
```

# 视图

views.py:
```
class MultiSubjectViewSet(DefaultsMixin):
    queryset = MultiSubject.objects.all()
    serializer_class = MultiSubjectSerializer
    filter_fields = ['number']

    def get_permissions(self):
        return self.admin_permissions(('list',))
    def list(self, request, *args, **kwargs):
        # To achieve the function whether user ordered the course
        user = request.user
        part_id = kwargs.get('part_id')
        part = Part.objects.get(id=part_id)
        course = part.lesson.chapter.course
        course_admission = CourseAdmission.objects.\
        filter(course=course, admission_status__gte=CourseAdmission.ADMITTED,
        student=user)

        if not course_admission.exists():
            try:
                part_id = kwargs.get('part_id')
                number = request.query_params.get('number')
                subject_reviews = self.queryset
                if number:
                    subject_reviews = subject_reviews.filter(number=number)
                subject_reviews = subject_reviews.filter(part=part_id)
                page = self.paginate_queryset(subject_reviews)
                serializer = self.get_serializer(page, many=True)

                return self.get_paginated_response(serializer.data)
            except:
                return Response('', status=status.HTTP_403_OK)
        return Response('', status=status.HTTP_403_FORBIDDEN)


    def retrieve(self, request, *args, **kwargs):
        return super(MultiSubjectViewSet, self).retrieve(request, *args, **kwargs)
```

# 测试单个数据的获取

```
from rest_framework.test import APITestCase
from django.urls import reverse
from knox.models import AuthToken
from rest_framework import status

from courses.models import MultiSubject, Part, Course, Chapter, Lesson
from accounts.models import User
from courses.serializers import MultiSubjectSerializer

# initialize the APIClient app

# test: verfiry the fetched records


class GetAllMultiSubjectTest(APITestCase):
    """ Test module for GET all puppies API """

    def setUp(self):
        self.user = User.objects.create(first_name='Li', last_name='Jun')
        self.course = Course.objects.create(course_code='1xx', title='python课程', brief='Python框架介绍',
                                            description='详细介绍', created_by=self.user)
        self.chapter = Chapter.objects.create(course=self.course, number=2, title='装饰器', description='装饰器详解')
        self.lesson = Lesson.objects.create(chapter=self.chapter, number=2, title='装饰器特性', description='详解')
        # part=Part.objects.all()[0:1 #ValueError: Cannot assign "<QuerySet
        #  []>": "MultiSubject.part" must be a "Part" instance.
        self.part = Part.objects.create(number=1, lesson=self.lesson, title="第一节", description="第一节前言")

        MultiSubject.objects.create(
            part=self.part, number=8, title='多选题', description='天空的颜色有哪些？', created_by=self.user
        )
        self.token = AuthToken.objects.create(self.user)
        self.headers = self.client.credentials(HTTP_AUTHORIZATION='Token ' + self.token)
        print(self.headers)
        print(self.token)

    def test_get_all_multi_questions(self):

        # get API response
        print(self.part.id)
        print(self.headers)
        # response = self.client.get(reverse('courses:part_multi-list', args=(self.part.id, )), headers=self.headers)
        # 此处不需要添加header，原因是  
        # self.token = AuthToken.objects.create(self.user)
        # self.headers = self.client.credentials(HTTP_AUTHORIZATION='Token ' + self.token)
        # 已经验证过了

        response = self.client.get(reverse('courses:part_multi-list', args=(self.part.id, )), headers=self.headers)


        # get data form db
        print(response)
        multi = MultiSubject.objects.all()
        serializer = MultiSubjectSerializer(multi, many=True)
        self.assertEqual(response.data, serializer.data)
        self.assertEqual(response.status_code, status.HTTP_200_OK)
```