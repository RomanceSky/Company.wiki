模型测试：
一、MultiSubject模型测试获取数据
MultiSubject模型类中添加:
```
# test: get the data
def get_multisubject_questions(self):
    return '1' + self.title + '2' + self.description
```
test_models.py:
```
from django.test import TestCase

from courses.models import MultiSubject, Part, Choices, BlankSubject, SimpleSubject, Answer, Course, Chapter, Lesson
from accounts.models import User

class MultiSubjectTest(TestCase):

    def setUp(self):
        usersave = User.objects.create(first_name='Li', last_name='Jun')
        usersave.save()
        user = User.objects.all()[0]
        coursesave = Course.objects.create(course_code='1xx', title='python课程', brief='Python框架介绍', description='详细介绍',
                                        created_by=user)
        coursesave.save()
        course = Course.objects.all()[0]
        chaptersave = Chapter.objects.create(course=course, number=2, title='装饰器', description='装饰器详解')
        chapter = Chapter.objects.all()[0]
        lessonsave = Lesson.objects.create(chapter=chapter, number=2, title='装饰器特性', description='详解')
        lesson = Lesson.objects.all()[0]
        partsave = Part.objects.create(number=1, lesson=lesson, title="第一节", description="第一节前言")
        partsave.save()
        part = Part.objects.all()[0]
        MultiSubject.objects.create(part=part, number=3, title='多选题', description='彩虹有哪几种颜色?', created_by=user)

    def test_get_multi_subject_question(self):
        title_multi_subject = MultiSubject.objects.get(title='多选题')
        self.assertEqual(
            title_multi_subject.get_multisubject_questions(), "1多选题2彩虹有哪几种颜色?"
        )
```
结果：

200 测试成功

思考：

1、如何测试模型中与他关联的表的数据的获取，如测试获取多选题的信息以及相应的选项信息

2、每次测试执行python manage.py test都要重新查询数据库，有没有更好的查询方法


问题

1、TypeError: unsupported operand type(s) for +: 'int' and 'str'

https://blog.csdn.net/foryouslgme/article/details/51536882

原因

```
def get_multisubject_questions(self):
   return self.number + '1' + self.title + '2' + self.description
```

number是数值类型，title和deacription是字符串类型，使用“+”符号连接会报错