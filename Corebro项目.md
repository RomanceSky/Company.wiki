内容

三个权限

超级管理员

app端（手机无后台，xx调数据，不保存数据）

pos机（店铺或个人）代替任何人创建信息

只有一个管理员一个匿名用户

用户单独的otken

  登录的token和第三方的token有不同的访问权限

会员积分规则：

  后台管理页面动态创建——限制

管理员

  可以动态管理积分（在活动中创建积分，如5-7月份100积分可以兑换大杯奶茶一杯）

积分的获取来源

  1、个人信息的补充

  2、产品购买

  3、绑定邮箱

1和3是写死的积分增长，2是活动期间动态增长

优惠券的获取来源

   固定的积分获取

   1、积分兑换优惠券

   2、限制（包括会员等级，地区）

不同于积分获取饮料，而是获得优惠券

pos机权限和app权限是独立的

pos购买的——api后端——api

pos可充值，如何知道调用pos下的哪个用户（根据会员号，独立的email, phone, or 身份证）



pos:
   1、下载app创建账号

   2、店铺给phone给店员（非会员）——店员pos录入——一直是会员，我们后端只能得到phone(phone是唯一的)

   3、店铺只是给phone注册，然后由下载app(用同一个phone),我们根据phone得到信息

匿名用户只有一个

  如何知道匿名用户是哪个店铺的，可以通过session

我们需要区分店铺id(pos机)

了解api的数据结构设计，request, response——到实现——一种开发模式

Create the campaign by dimensions:

- campaign type: x% discount / buy x get y free / cash voucher / product voucher (with size)
- datetime filter: from datetime X to datetime Y / every X
- product filter: the list of  products
- outlet filter: the list of outlet(s)
- membership filter:  membership level
- member filter: age range, sex, company
按规模制作活动:

-活动类型:x% 折扣/购买x免费 /现金券 /产品券(附大小)
- datetime filter:从datetime X到datetime Y / every X
-产品过滤器:产品清单
-出口过滤器:出口列表
-会员过滤:会员级别。
-成员筛选:年龄范围、性别、公司