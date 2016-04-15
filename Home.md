Welcome to the FlxN wiki!
-------------------------------------------------------------------------------------
Registration:
POST -> host/resource/user/register
In body add json data:
{
    "email":"email=mail@email.em",
    "password":"123456"
}
-------------------------------------------------------------------------------------
Authorization:
POST -> host/resource/auth?email=mail@email.em&password=123456 
Return in headers X-AUTH-TOKEN
-------------------------------------------------------------------------------------
Update profile:
PUT -> host/resource/user/updateprofile
In headers add X-AUTH-TOKEN

