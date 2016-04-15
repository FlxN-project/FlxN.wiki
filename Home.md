Welcome to the FlxN wiki!
-------------------------------------------------------------------------------------
Registration:
POST -> host/resource/user/register
in body add json data:
{
    "email":"email=mail@email.em",
    "password":"123456"
}
-------------------------------------------------------------------------------------
Authorization:
POST -> host/resource/auth?email=mail@email.em&password=123456 
return in headers X-AUTH-TOKEN
-------------------------------------------------------------------------------------
Update profile:
PUT -> host/resource/user/updateprofile
in headers add X-AUTH-TOKEN

