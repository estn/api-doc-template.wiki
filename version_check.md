## 版本更新

* **功能说明**
    > 版本更新检查

    > buildNumber是指构建版本号，一般用于版本号的数字体现形式如：0.0.1的构建版本号为1，构建版本号为自增的数字，从1开始

    > 客户端根据updateType的值进行不同的下一步操作


* **URL：** https://IP:PORT/vehicle-sample-api/v1/version

* **Authorization：** N

* **请求方式：** GET/`HTTPS` 
 
* **请求参数**

|   名称   |值类型 | 是否必须 | 描述         |
| ------  | ------ | ------   | ------   |
| buildNumber  |Integer | Y | 构建版本号   |
| deviceType   |String  | Y | 设备类型【ANDROID、IOS】 |


 * **响应示例**
 
 ```json
{
  "code" : "ACK.0001",
  "data" : {
    "updateType" : "ENFORCE_UPDATE",
    "buildNumber" : 12,
    "latestVersion" : "123",
    "releaseLog" : "1",
    "downloadUrl" : "http://localhost:8080/file/vehicle-sample/1.apk"
  }
}
 ```

 * **响应参数** 
    
|   名称       |值类型 |是否为空 | 描述 |
| ------    |------| ------       | ------       |
| updateType      | String  |  | 更新类型【NONE_UPDATE-无更新、OPTIONAL_UPDATE-可选更新、ENFORCE_UPDATE-强制更新】   |
| buildNumber     | Integer |  | 构建版本号 |
| currentVersion  | String  |  | 当前版本号 |
| updateLog       | String  |  | 版本日志  |
| downloadUrl     | URL     |  | 下载地址 |
