## 新增回馈信息

* **功能说明**
 
    > 1.用户新增回馈信息
    

* **URL：**https://IP:PORT/vehicle-sample-api/v1/feedback

* **Authorization：** N 

* **请求方式：** POST/  `HTTPS`
 
* **请求参数：** 

|   名称   |值类型 | 是否必须 | 描述          |
| ------  | ------ | ------   | ------        |
| targetId           | Long    | N | 用户ID（未登录该值为空） |
| content  | String  | N | 回馈内容 |
| images  | String[]  | N | 反馈图集,多个图集使用逗号进行分割.例"1.jpg,2.png" |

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
| data          | Boolean                  |  | 操作结果   |
