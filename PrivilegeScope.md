# 特权接口
* 本文档旨在解释特权接口的定义和使用

## 特权接口的定义
* 通过在 `GraphQL接口` 上增加 `@privilege` [注解](https://github.com/infoplus/canvas-docs/wiki/Provider)
  * 如该注解无参数，视为该操作为特权操作，无论查询任何字段
  * 如果指定字段列表，仅当查询这些参数时才会视为执行特权操作。如：`@privilege({"password", "phone"})`

## 特权接口的使用
* 通过在 `OAuth授权` 增加 `privilege` 授权范围（`scope`）
### 阻断逻辑（报 `PRIVILEGE_BLOCKED` 错误码）
* 没有 `privilege` 授权范围，阻断并报 `PRIVILEGE_SCOPE_REQUIRED` 错误
* 有 `privilege` 授权范围，但授权用户有权限的`用户范围超过过大`，阻断并报 `PRIVILEGE_USER_BLOCKED` 错误
  * `用户范围超过过大`，是指其某项 [UserFilter](https://github.com/infoplus/docs/wiki/UserFilter) 人数超过100人，比如 "*:Teacher" 

