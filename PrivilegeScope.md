# 特权接口
* 本文档旨在解释特权接口的定义和使用

## 特权接口的定义
* 通过在 `GraphQL接口` 上增加 `@privilege` [注解](https://github.com/infoplus/canvas-docs/wiki/Provider)
  * 如该注解无参数，视为该操作为特权操作，无论查询任何字段
  * 如果指定字段列表，仅当查询这些参数时才会视为执行特权操作。如：`@privilege({"password", "phone"})`

## 特权接口的授权  
* `应用级token`：通过 `OAuth授权` 增加 `privilege[1]` 授权范围（`scope`）。否则报 `PRIVILEGE_SCOPE_REQUIRED`
* `用户级token`：仅支持小用户范围授权。否则报 `PRIVILEGE_USERS_EXCEEDED`（`用户授权范围过大[2]`）
### 注：
* [1] `privilege` 授权范围 仅支持 `client_credentials`，不支持 `implicit` 或者 `authorization_code` 授权方式
* [2] 用户授权范围过大`：指该用户有权限的[UserFilter](https://github.com/infoplus/docs/wiki/UserFilter)项中，拥有该接口的权限仅由范围超过100人（可配置）的项获得。比如用户因如下身份拥有该权限：
  * 普通用户(10000人)，拒绝
  * 管理员(10人），通过
  * 普通用户(10000人)+管理员(10人），通过 
* [3] 如果业务逻辑上的确需要大范围用户授权，则需应用自行封装，通过 `client_credentials` + `privilege` 方式授权
  * 举例：场地预约时，所有用户都可以查询和添加其他所有用户
* [4] 注意[用户身份选择器/CONSOLE_USER_SELECTOR_URL](https://github.com/ketanyun/docs/wiki/QService) 目前仅提供给特权用户使用 

## 常见特权接口
* 对于 `用户数据` 的批量查询：`iam/users` 
* 对于 `三元组` 的危险操作：修改密码、冻结用户等 
* 对于 `OAuth应用` 的写操作  
* 对于 `租户` 的写操作 
* 对于 `数据源` 的写操作 
* 对于 `网关服务` 的写操作 
* 对于 `授权` 的授权操作，比如对 [QSitemap](QSitemap) 和 [QCanvas](QCanvas) 的写操作 
