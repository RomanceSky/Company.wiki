二、APP interface

1、Create Member

a、Function Description

Create a member.

b、Interface URL

POST  /api/v0.1/app/membership/ HTTP/1.1

c、Request parameter description

d、Response parameter description

e、Example

request：

POST /api/v0.1/app/membership/ HTTP/1.1

Content-Type: application/json

接口文档

二、APP interface

1、Create Member

a、Function Description

Create a member.

b、Interface URL

POST  /api/v0.1/app/membership/ HTTP/1.1

c、Request parameter description

d、Response parameter description

e、Example

request：

POST /api/v0.1/app/membership/ HTTP/1.1

Content-Type: application/json
```
2、Membership Login

a、Function Description

query username and psssword

b、Interface URL

POST  /api/v0.1/app/membership/login/ HTTP/1.1

c、Request parameter description

username
password

d、Response parameter description
parameter: ret

description: Response status code

e、Example

request：

POST /api/v0.1/app/membership/ HTTP/1.1
Content-Type: application/json
{
  "username":charolim,
  "password": lll123123,
}

response
{
  "200"
}
```