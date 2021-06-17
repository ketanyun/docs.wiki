# 工作区(应用中心)API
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
| 【T1】 |  查询已安装的[应用标准件模版]()  | 各开发工具 + 应用中心封装  |
| 【T2】 |  应用标准激活  | 各开发工具 + 应用中心封装  |

## Types

```javascript
// TYPE {App} 
{
    "id":{guid},               // 无意义的唯一id
    "name":{string},           // 应用机读名称
    "uri":{string},            // 应用首页uri
    "text":{string},           // 应用名称
    "kind":{enum},             // 应用类型：[OAuth|Static|Canvas|Workflow|Exam|Survey]
    "code":{string},           // 应用开发工具端的标识，如client_id、工作流代码等
    "abbreviation":{string},   // 缩略名
    "description":{string},    // 应用简介
    "tags":{string},           // 应用标签，可以有多个，以逗号分隔，第一个作为主分类
    "icon":{uri},              // 图标uri
    "palette":{string},        // 图标调色板颜色，形如：#ff0000
    "department":{string},     // 主管部门描述
    "contact":{string},        // 联系人及其方式描述
    "recommend":{integer},     // 推荐度，整数 
    "rating":{integer},        // 评价汇总，0到100分
    "rated":{integer},         // 评价次数
    "system":{string},         // 所属系统
    "uriAdmin":{ur},           // 管理端uri
    "uriDevel":{ur},           // 开发端uri
    "release":{boolean},       // 应用是否发布
    "visible":{boolean},       // 应用是否可见
    "created":{long},          // 创建时间
    "updated":{long},          // 更新时间
    "template":{AppTemplate},  // 可选，由应用模版创建的应用才会有此信息 
}
```

```javascript
// TYPE {AppTemplate} 
{
    "name":{ID},                // 应用模版机读名称
    "text":{string},            // 应用模版名
    "tags":{string},            // 标签
    "product":{AppProduct},        // 所属产品信息
    "currentVersion":{AppVersion}, // 当前启用版本
    "versions":[{AppVersion}],     // 版本列表
}
```

```javascript
// TYPE {AppVersion} 
{
    "name":{ID},               // 机读版本号
    "text":{string},           // 人读版本号，如20210504
    "timestamp":{long},        // 版本发布时间
}
```

```javascript
// TYPE {AppProduct} 
{
    "id":{guid},                // 无意义的唯一id
    "name":{string},            // 产品机读名称
    "text":{string},            // 产品名称
    "market":{                  // 所属应用市场信息，可选
      "name":{ID},                // 应用市场机读代码
      "text":{string},            // 应用市场名称
    },          
    "tags":{string},            // 标签
    "created":{long},           // 创建时间
    "updated":{long},           // 更新时间
    "currentVersion":{AppVersion}, // 当前启用版本
    "versions":[{AppVersion}],     // 版本列表
}
```


## Params
* 通用参数说明：
  * user：对于用户授权的token无需给出，应用授权token调用用户数据时给出
  * tenant：对于多租户应用的token中无租户信息时才需给出

## Query

```graphql
type Query {
  # 【A1】: 查询当前租户应用列表
  apps(tenant: String, filter:AppFilter): [App!] 
  # 【A2】: 查询我可访问的应用列表
  userApps(user:String, tenant: String): [App!] 
  # 【T1】: 查询已安装 "应用标准件模版"
  appTemplates(tenant: String) : [AppTemplate!] 
}
```

## Mutation 
```graphql
type Mutation {
  # 【A4】：新建应用 
  createApp(user:String, tenant: String, product:String, text:String!, ... ): App
  # 【A5】：删除应用 
  deleteApp(user:String, tenant: String, id: String!): App
  # 【A6】：更新应用：调整名称、分类、上下线
  updateApp(user:String, tenant: String, id: String!, text:String, tags:String, release:String): App
  # 【T2】：应用模版激活。如不指定版本，使用当前发布版本
  activateApp(user:String, tenant: String, template: String!, version:String, patch:String): App 
}
```
* 注：应用模版激活中patch参数，参考[QPatch协议](Patch)
