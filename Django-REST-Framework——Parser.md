Parser

[内容1](https://note.youdao.com/yws/res/31923/WEBRESOURCE055422b3ec785aa87ee04a59baa4aa99) [内容2](https://note.youdao.com/yws/res/31925/WEBRESOURCE99f3eeead29a18965c08c4cc71b2e4cd)


测试:

使用JSONParser后的显示方式

[my_test](https://note.youdao.com/yws/res/31927/WEBRESOURCE0f4ce34f6be8f936090610ffb668afed)

同与MultiPartParser同时使用的效果
[FORMParser](https://note.youdao.com/yws/res/31929/WEBRESOURCE8ae79dac4545b835176939918e42f6ab)

parser_classes = (FileUploadParser,)
[FileUploadParser](https://note.youdao.com/yws/res/31931/WEBRESOURCEe893386782fac1b3c8d4b200962d8efd)

[自定义解析器](https://note.youdao.com/yws/res/31933/WEBRESOURCE38a3a9ef82979c055ba0a495aa173d16)

# Renderer
没有设置的情况:
1、提示没有renderer

Content-Type: 

[No renderers were found]
Render设置为JSONRenderer后创建数据成功的显示方式:

[jsonrender](https://note.youdao.com/yws/res/31935/WEBRESOURCE43e5ebbd8758de72648ea64c2cbc86e1)

同时使用这两个渲染器的效果
```
REST_FRAMEWORK = {
    'DEFAULT_RENDERER_CLASSES':(
         'rest_framework.renderers.JSONRenderer',
         'rest_framework.renderers.BrowsableAPIRenderer',
    ),
```
[通常显示](https://note.youdao.com/yws/res/31937/WEBRESOURCE30c1f9e59a42e47e85719f722ac129b0)