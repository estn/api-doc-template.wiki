## 设备上报
----------


 * **功能说明**

    > 1.设备信息上报

    > 2.设备序号必须唯一，即设备序号用于区分设备。一个设备多次安装应用，那么设备序号是相同的

    > 3.只会在用户每次安装完成后。第一次启动时才上报设备信息

 * **URL**：https://ip:port/vehicle-sample-api/v1/device

 * **Authorization：** N

 * **请求方式**： POST/`HTTPS`
 
 * **请求参数**

                      
|   名称   |值类型 | 是否必须 | 描述          |
| ------  | ------ | ------   | ------        |
| deviceSerial  | String | Y | 设备序号   |
| deviceType    | String | Y | 设备类型【ANDROID、IOS】   |
| deviceName    | String | N | 设备名称 (如：xx的IPHONE,ANDROID为空)】  |
| deviceModel   | String | Y | 设备型号(如：samsung note 4等)   |
| systemVersion | String | Y | 系统版本  |
| resolution    | String | Y | 分辨率(格式为：488x520)  |

 * **响应示例**
 
 ```json
{
  "code" : "ACK.0001",
  "data" : {
    "id" : 2,
    "deviceSerial" : "6EFE95F8-1DE3-4476-8572-88D027EBE45B",
    "deviceType" : "IOS",
    "deviceName" : "NANA",
    "deviceModel" : "iPhone OS",
    "systemVersion" : "9.3.2",
    "resolution" : "1242x2208"
  }
}
 ```

 * **响应参数**     

|   名称       |值类型 | 是否为空| 描述 |
| ------        |------| ------       | ------       |
| id            | Long   |   | 设备ID   |
| deviceSerial  | String |   | 设备序号 |
| deviceType    | String |   | 设备类型，数据字典【ANDROID、IOS】  |
| deviceName    | String | Y | 设备名称 |
| deviceModel   | String |   | 设备模型 |
| systemVersion | String |   | 系统版本 |
| resolution    | String |   | 分辨率   |
