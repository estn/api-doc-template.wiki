## 短信验证码

* **功能说明**

    > 1.用户使用某些功能时，需要验证手机的有效性

    > 2.如果用户在未收到验证码，可以在一分钟之后选择再次发送

* **URL：**https://IP:PORT/vehicle-sample-api/v1/verification/code

* **Authorization：** N 

* **请求方式：** POST/`HTTPS` 

* **请求参数**

|   名称   |值类型 | 是否必须 | 描述          |
| ------  | ------ | ------   | ------        |
| smsType       |String|Y| SMS_REGISTER-用户注册,FIND_PWD-找回密码】 |
| telephone|String|Y|   手机号码(用户名)|


 * **响应示例**

 ```json
{
    "code": "ACK.0001",
    "data": true
}

 ```


 * **响应参数**     

|   名称       |值类型 | 是否为空| 描述 |
| ------        |------| ------       | ------       |
| result     |Boolean| | true表示发送成功，false表示发送失败 |
