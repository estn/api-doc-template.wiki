## DEMO调试接口

 * **功能说明**     
    1.本接口适用于调试接口      
    2.本接口调试通过后，说明API公共部分已经调试通过 

 * **URL**：https://ip:port/vehicle-sample-api/v1/ping

 * **Authorization：** N

 * **请求方式**： `GET/HTTPS`
 
 * **请求参数**: 无

                     

 * **响应示例**
 
    ```json
    {
      "code" : "ACK.0001",
      "data" : "pong"
    }
    ```

 * **响应参数**     

    |   名称       |值类型 | 是否为空| 描述 |
    | ------        |------| ------       | ------       |
    | data     | String |  | "pong"  |