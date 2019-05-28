# 用户登陆

* **功能说明**

    > 
      1.用户登录
   
      2.使用HTTPS方式请求

* **URL：** https://IP:PORT/vehicle-sample-api/v1/auth/login

* **Authorization：** N 

* **请求方式：** POST  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | username     |String| Y | 用户名(手机号码)|
    | password     |String| Y | 密码(`AES加密后数据，密钥为分配的KEY`) |
    | deviceId     |Long  | Y | 设备ID |


* **响应示例**

    ```json
    {
        "code": "ACK.0001",
        "data": {
            "token": "cd724ff752124758956825a75236bf08",
            "user": {
                "id": 4,
                "siteId": 39,
                "username": "18010558722",
                "registerTime": "2018-08-20 22:35:15",
                "status": "AUDIT_PASSED",
                "userRole": "ROLE_AUDIT",
                "name": "",
                "idCard": "",
                "idCardUrl": "http://localhost:8080/file/vehicle-sample/"
            }
        }
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | token   |String|   | token值 |
    | user    |[User](https://github.com/estn/api-doc-template/wiki/user)  |   | 用户对象 |
