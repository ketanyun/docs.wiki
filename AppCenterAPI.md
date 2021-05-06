# 应用中心API 
* 旨在定义产品的安装激活和应用的管理接口 
* 采用GraphQL协议及其[扩展要求](https://github.com/infoplus/canvas-docs/wiki/Provider) 
* 采用OAuth2协议进行接口授权

# API定义 

|  编号  | API | 提供方 | 
|------|----|-------|
| 【A1】 |  查询当前租户应用列表  |  应用中心  |
| 【A2】 |  查询我可访问的应用列表  |  应用中心  |
| 【A3】 |  查询当前租户特定类型的应用列表  |  各开发工具 + 应用中心封装  |
| 【A4】 |  应用新建 | 应用中心 |
| 【A5】 |  删除（不删开发工具内应用）  |  应用中心 |
| 【A6】 |  上下架、属性修改  |  应用中心 |
| 【P1】 |  查询已安装的[应用标准件模版]()  | 各开发工具 + 应用中心封装  |
| 【P2】 |  产品激活  | 各开发工具 + 应用中心封装  |

## Types

```javascript
// TYPE {app} 
{
    "id":{guid},               // 无意义的唯一id
    "name":{string},           // 应用机读名称
    "uri":{string},            // 应用首页uri
    "text":{string},           // 应用名称
    "abbreviation":{string},   // 缩略名
    "description":{string},    // 应用简介
    "tags":{string},           // 应用标签，可以有多个，以逗号分隔，第一个作为主分类
    "icon":{uri},              // 图标uri
    "palette":{string},        // 调色板颜色，形如：#ff0000
    "department":{string},     // 主管部门描述
    "contact":{string},        // 联系人及其方式描述
    "recommend":{integer},     // 推荐度，整数 
    "rating":{integer},        // 评价汇总，0到100分
    "rated":{integer},         // 评价次数
    "system":{string},         // 所属系统 
}
```


```javascript
// TYPE {product} 
{
    "id":{guid},               // 无意义的唯一id
    "name":{string},           // 产品名
    
}
```


## Query

```graphql
type Query {
  # 【A1】: 查询当前租户应用列表
  appsAdmin(): [App] 
  # 【A2】: 查询我可访问的应用列表
  apps(): [App] 
  # 【P1】: 查询已安装`应用标准件模版`
  productsAdmin() : [Product] 
}
```

## Mutation 
```graphql
type Mutation {
  # 【A4】：新建应用 
  createApp(): App
  # 【A5】：删除应用 
  deleteApp(id: String!): App
  # 【A6】：更新应用 
  updateApp(id: String!): App
  # 【P2】：产品激活 
  activateApp(product: String!): App 
}
```

