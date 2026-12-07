# 特权接口
* 本文档旨在解释特权接口的定义和使用

## 特权接口的定义
* 通过在 `GraphQL接口` 上增加 `@privilege` [注解](https://github.com/infoplus/canvas-docs/wiki/Provider)
  * 如该注解无参数，视为该操作为特权操作，无论查询任何字段
  * 如果指定字段列表，仅当查询这些参数时才会视为执行特权操作。如：`@privilege({"password", "phone"})`

## 特权接口的授权  
* 通过在 `OAuth授权` 增加 `privilege` 授权范围（`scope`）
### 阻断逻辑（报 `PRIVILEGE_BLOCKED` 错误码）
* 没有 `privilege` 授权范围，阻断并报 `PRIVILEGE_SCOPE_REQUIRED` 错误
* 有 `privilege` 授权范围，但授权用户有权限的`用户授权范围过大`（肠胃），阻断并报 `PRIVILEGE_USER_BLOCKED` 错误
  * `用户授权范围过大`：指该用户有权限的[UserFilter](https://github.com/infoplus/docs/wiki/UserFilter)存在人数超过100人的项。比如 "*:Teacher" 
### FAQ
* 如果业务逻辑上的确需要大范围用户授权，则需应用自行封装，通过 `client_credentials` + `privilege` 方式授权
  * 举例：场地预约时，所有用户都可以查询和添加其他所有用户
* 注意[用户身份选择器/CONSOLE_USER_SELECTOR_URL](https://github.com/ketanyun/docs/wiki/QService) 目前仅提供给特权用户使用 

## 常见特权接口
* `iam/users`：查询所有用户
* 所有对于 `OAuth应用` 的新增、修改、授权操作 
* 所有对于 `租户` 的修改操作
