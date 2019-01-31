## 新增资源

* **功能说明**
 
    > 1.向服务器提交资源
    
    >2.资源主要包括File文件类型的资源，比如图片等
    
    >3.资源File使用BASE64进行编码

    >4.其他接口使用本接口返回的数据时,请使用relativeUrl字段

    >5.支持批量上传.批量上传是files字段多个值使用","进行分割


* **URL：**https://IP:PORT/vehicle-sample-api/v1/resources/upload/image

* **Authorization：** N 

* **请求方式：** POST  /  `HTTPS`
 
* **请求参数**

|   名称   |值类型 | 是否必须 | 描述          |
| ------  | ------ | ------   | ------        |
| files     | String[] | Y | BASE64字符串.多个文件使用逗号进行分割 |



 * **响应示例**
 
 ```json
{
  "code" : "ACK.0001",
  "data" : [ {
    "url" : "http://localhost:8080/file/vehicle-sample/resources/201807/16/ec/ec6273e18329498389113a838d46ce4e.jpeg",
    "relativeUrl" : "/resources/201807/16/ec/ec6273e18329498389113a838d46ce4e.jpeg"
  } ]
}
 ```

 * **响应参数**     

|   名称       |值类型 | 是否为空 | 描述 |
| ------    |------| ---       |------       |
| url    | URL |  | 资源提交到服务器的绝对地址  |
| relativeUrl    | URL |  | 资源提交到服务器的相对地址  |

