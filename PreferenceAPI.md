# 愿景 
* 配置API（PreferenceAPI）旨在提供统一化和集中化的配置管理，减少应用研发代价、促进配置共享 
  * 三种配置级别：`租户` `应用` `用户`
  * 三种操作方式：`查询` `修改` `订阅` 
  * 两种数据类型：`单值` `集合` 
* 会定义一些具体的配置结构，比如 `应用授权信息`

# 接口标准
* 接口采用[GraphQL](https://graphql.org/)规范

```graphql

### 自定义配置项
type PreferenceItem {
  # 配置项标识
  name: String
  # 数据类型，同GraphQL的Basic Types[1]中的如下四种：[String|Int|Float|Boolean] 以及字符串集合
  type: String  
  # 字符传值，仅type为String时有效
  valueString: String
  # 整数值
  valueInt: Int
  # 浮点值
  valueFloat: Float
  # 布尔值
  valueBoolean: Boolean
  # 字符串集合
  valueStrings: [String!]
}

### 用户配置
type UserPreference {
  # 用户 openid 
  openid: ID
  # 用户姓名
  text: String
  # 自定义配置项
  preferences: [PreferenceItem!]
}

### 应用配置
type AppPreference {
  # 应用 client_id
  name: ID
  # 应用名称
  text: ID
  # 自定义配置项
  preferences: [PreferenceItem!]
}

### 租户配置
type TenantPreference {
  # 租户编码。SaaS应用接口调用时的tenant参数，参考Multitenancy文档[2]
  name: ID
  # 租户名称
  text: ID
  # 自定义配置项
  preferences: [PreferenceItem!]
}


### 查询接口定义 
type Query {
  # 查询租户偏好。对于SaaS应用需使用tenant参数，参考
  tenantPreference(): TenantPreference!
}

### 变更接口定义

```

# 错误码
* 报错格式需符合[Provider错误扩展](https://github.com/infoplus/canvas-docs/wiki/Provider#%E9%94%99%E8%AF%AF%E6%89%A9%E5%B1%95)

| 错误码  |  Explained   | 
|----------:|:---------------|
| BAD_PARAMETER |  参数不合法。并需在detail中给出具体有问题的参数及解释 | 
| TENANT_REQUIRED | 无法推断租户。参考[Multitenancy文档](https://github.com/ketanyun/docs/wiki/Multitenancy) | 
| TENANT_MISMATCH | token租户与tenant参数不一致。参考[Multitenancy文档](https://github.com/ketanyun/docs/wiki/Multitenancy) | 
| APP_NOT_FOUND | 应用不存在 |
| USER_NOT_FOUND | 用户不存在 |

## 附录

* [1] [GraphQL Basic Types](https://graphql.org/graphql-js/basic-types/)
* [2] [Multitenancy](https://github.com/ketanyun/docs/wiki/Multitenancy)
