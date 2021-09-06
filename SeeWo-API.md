# Seewo Login Api

类型：POST + Http

POST http://id.seewo.com/login

Header：
- Content-Type=application/x-www-form-urlencoded; charset=UTF-8

~~***(其他不重要,不影响使用)***~~

Body:
- username=希沃账号的手机号/邮箱
- password=md5(32位小写)加密的密码

返回：

``` {
  
"data": {

    "statusCode": 200,

    "message": "SUCCESS",

    "data": {

      "thirdLogoutVo": null,

      "user": {

        "uid": "114514",

        "username": "11451419180", //登录使用的邮箱或手机号

        "phone": "11451419180", //手机号

        "nickname": "XXX", //昵称

        "realName": "XXX", //真实名字

        "photoUrl": null, //头像url

        "unitId": "wd11451419180nm", //bzd有什么用

        "wechatUid": "wd11451419180nm", //与微信小程序绑定的UID

        "idNumber": null

      },

      "token": "example",//后续API操作时需要的token

      "thirdUserType": null,

      "lvProtectionType": null

    }

  }

} 
