
## User数据结构

* 数据示例

``` json
{
      "id" : 4,
      "siteId" : 39,
      "username" : "18010558722",
      "registerTime" : "2018-08-20 22:35:15",
      "status" : "AUDIT_PASSED",
      "userRole" : "ROLE_AUDIT",
      "name" : "",
      "idCard" : "",
      "idCardUrl" : "http://localhost:8080/file/vehicle-sample/"
}
```



* 数据结构

|   名称       |值类型 | 是否为空 | 描述 |
| ------    |------| -----   |------       |
| id        |Long   |   | 用户ID   |
| siteId |Long | | 关联网点ID |
| username  |String |   | 用户名 |
| registerTime     |Date| Y |注册时间 |
| status     |[Enum\<Status\>](#Status)|  |用户状态|
| userRole |[Enum\<UserRole\>](#UserRole)|  |用户角色 |
| name |String|  |用户姓名 |
| idCard |String|  |用户身份证 |
| idCardUrl |String|  |身份证照片 |

-----

##### Status
|   名称       |值类型 | 
| ------    |------|
| AUDIT_ING       |审核中   |  
| AUDIT_PASSED       |已审核  |  

##### UserRole

|   名称       |值类型 | 
| ------    |------|
| ROLE_AUDIT       |审核人员   |  
| ROLE_USER      |普通用户  | 

