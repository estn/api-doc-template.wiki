## 配置信息
----------


 * **功能说明**

    > 1.获取系统配置信息
    
 * **URL**：https://ip:port/vehicle-sample-api/v1/config

 * **Authorization：** N

 * **请求方式**： GET/`HTTPS`
 
 * **请求参数**： 无
 
 * **响应示例**
 
 ```json
{
    "code": "ACK.0001",
    "data": [
        {
            "key": "TEST",
            "value": "这是一个test",
            "title": "test"
        },
        {
            "key": "BUILD",
            "value": "0|0|0|0",
            "title": "build"
        }
    ]
}
 ```

 * **响应参数**     

|   名称       |值类型 | 是否为空| 描述 |
| ------        |------| ------       | ------       |
| key    | String |   | 键[LOADING_IMAGE-启动图]   |
| value  | String |   | 值   |
| title  | String |   | 名称 |
