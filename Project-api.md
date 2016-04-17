### Create

POST -> host/resource/project/create

In headers add X-AUTH-TOKEN

In body add json data:

`{
    "name":"project123",
    "description":"123456"
}`
***
### Update

PUT -> host/resource/project/update/{id}

In headers add X-AUTH-TOKEN

In body add json data:

`{
    "name":"project123",
    "description":"123456"
}`
***
### Get

GET -> host/resource/project/get/{id}

In headers add X-AUTH-TOKEN
***

### Get all

GET -> host/resource/project/get

In headers add X-AUTH-TOKEN
***
### Delete

DEL -> host/resource/project/delete/{id}