##  忘记密码

* **功能说明**
 
    > 1.用户通过短息验证码找回密码  

* **URL：**https://IP:PORT/vehicle-api/v1/auth/password/forget

* **Authorization：** N 

* **请求方式：** POST  /  `HTTPS`
 
* **请求参数**

|   名称   |值类型 | 是否必须 | 描述          |
| ------  | ------ | ------   | ------        |
| username       |String|Y| 用户名 |
| password |String|Y|新密码(`AES加密后数据，密钥为分配的KEY`) |
| verificationCode   |String|Y| 验证码   |


 * **响应示例**
 
 ```json
{
  "code" : "ACK.0001",
  "data" : true
}
 ```

 * **响应参数**     

|   名称       |值类型 | 是否为空 | 描述 |
| ------    |------| ---       |------       |
| data    |Boolean|  | true表示操作成功，false表示操作失败  |

