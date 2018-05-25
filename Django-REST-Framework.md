# Authentication

[认证方式](https://note.youdao.com/yws/res/31907/WEBRESOURCE17a304c5a673281b403abe16db93689e)

[认证流程](https://note.youdao.com/yws/res/31910/WEBRESOURCEfb106276cac6013c984cd1ba319baf95)

认证的第三方库

# Djoser

Djoser库提供了一组视图来处理基本操作，如注册、登录、注销、密码重置和帐户激活。该包使用自定义用户模型，并使用基于令牌的身份验证。

这是一个准备使用Django认证系统的REST实现。

# django-rest-knox

Django-rest-knox库提供的模型和视图以一种更安全、更可扩展的方式来处理基于令牌的身份验证，而不是内置的TokenAuthentication方案——考虑到单页应用程序和移动客户端。

它提供每个客户端令牌，并在提供其他身份验证(通常是基本身份验证)时生成它们，以便删除令牌(提供服务器强制退出)和删除所有令牌(注销用户登录的所有客户端)。


Knox中的设置与rest框架设置的处理方式类似,所有设置都在“REST_KNOX”设置中命名空间。

```
Example settings.py

#...snip...
# These are the default values if none are set
from datetime import timedelta
REST_KNOX = {
  'SECURE_HASH_ALGORITHM': 'cryptography.hazmat.primitives.hashes.SHA512',
  'AUTH_TOKEN_CHARACTER_LENGTH': 64,
  'TOKEN_TTL': timedelta(hours=10),
  'USER_SERIALIZER': 'knox.serializers.UserSerializer',
}
#...snip...

base.py:qodcore
# ############ REST KNOX ########################
REST_KNOX = {
    'SECURE_HASH_ALGORITHM': 'cryptography.hazmat.primitives.hashes.SHA512',
    'AUTH_TOKEN_CHARACTER_LENGTH': 64,
    'USER_SERIALIZER': 'knox.serializers.UserSerializer'
}
```

1、扩展了Django中现有的类，如RequestFactory类

# 通用视图

[图](https://note.youdao.com/yws/res/31902/WEBRESOURCEd3b6ed23e48d70bd754d0818f68c58c0)

博文
```
PUT作为创建
在版本3.0之前，将REST框架混合体视为PUT更新或创建操作，具体取决于对象是否已存在。 
允许PUT作为创建操作是有问题的，因为它必然暴露关于对象的存在或不存在的信息。透明地允许重新创建先前删除的实例也不是一个更好的默认行为，而不仅仅是返回404响应。 
两种样式“ PUT作为404”和“ PUT作为创建”可以在不同的情况下有效，但从3.0版起，我们现在使用404行为作为默认值，因为它更简单和更明显。 
如果您需要通用的PUT-as-create行为，您可能希望将类似这样的AllowPUTAsCreateMixin类包含为您的视图的混合。

三方库
以下第三方软件包提供了其他类视图实现。

Django REST Framework bulk
在Django的REST的架构，bulk实现通用视图mixins以及一些普通具体类视图允许通过API请求应用批量操作。

Django Rest Multiple Models
Django Rest多个模型提供类视图（和mixin），用于通过单个API请求发送多个序列化模型和/或查询集。

```
[博文图](https://note.youdao.com/yws/res/31905/WEBRESOURCEa479d6665d86235d9845f069da1cb72c)
