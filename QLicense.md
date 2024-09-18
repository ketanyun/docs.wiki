# 概述 
* 使用 [Java Web Token](https://jwt.io/) 结构

# License 结构 

* Header部分格式
  * iss: 应用市场URL 
  * aud：租户标识
  * iat：颁发时间
  * exp：应等于 max(services[].expire)  

* Payload部分格式
```javascript 
{
  tenant: {
    name: {string}，        // 租户标识
    domains: [              // 实际访问域名列表，不支持泛域
      {string}, 
    ]
  },
  scopes: [{
    name: {string},          // 服务名
    expire: {int},           // 过期时间
    kind: {string},          // 适用类型，`service` 或 `sitemap`
    features: [{             // 功能点，可选
      name: {string},        // 功能点名称
      value: {object}        // 授权值
    }],
    renewal: {
      maxPeriod: {int}       // 最长授权时间，仅批量授权使用
    }  
  }],
  chain: {
    issuer: {string},        // 颁发者标识，仅批量授权自动颁发需要给出
    publicKey: {string}      // 公钥内容，仅批量授权使用
  }
  
}
```

# QLicense 结构 

* 完整定义：[https://github.com/ketanyun/docs/blob/main/src/main/resources/crd/QLicense.yaml](https://github.com/ketanyun/docs/blob/main/src/main/resources/crd/QLicense.yaml)

* 摘要定义（仅供参考）：

```yaml
apiVersion: enum("ketanyun.cn/v1alpha1")
kind: enum("QLicense")
metadata:
  # 命名空间 + 类型(QLicense)内唯一 
  name: str()
  labels:
    # 指定处理 QLicense 资源的 Bootstrap 服务为 `bus`
    service: "bus"
spec:
  text: str()           
  services:               # 授权到的服务（QService），仅描述
  - name: str()           # 服务名 
    expire: timestamp()   # 过期时间
    scopes:             # 授权功能点列表[1]，可选
    - name: str()         # 功能点标识
    - text: str()         # 功能点名称 
    - text: str()         # 功能点类型，service 或 sitemap
    - dataType: str()     # 功能点数据类型[2]
    - value: str()
  license: str()          # 实际授权内容，JWT格式
  # 多租信息
  tenant:
    name: str()           # 租户code
    multitenancy: bool()  # 为true时，租户必须为 "localhost"

```

* [1] 功能点分为 `service` 和 `sitemap` 两种类型。
  * 对于 `service` 参考：[QService](https://github.com/ketanyun/docs/wiki/QService) 
  * 对于 `sitemap` 参考：[QSitemap](https://github.com/ketanyun/docs/wiki/QSitemap) 

* [2] 功能点数据类型解释：
  * `boolean` 类型：`true` 表示该功能点被授权，`false` 和 `未给出` 视为未授权。
  * `integer`/`string` 类型：给出则作为参数传递给 QService 中含有此注解的操作；否则传入空值，是否授权通过由服务逻辑验证。

# 验证逻辑
* 仅对于 标记了 [@feature注解](https://github.com/infoplus/canvas-docs/wiki/Provider) 的 GraphQL 接口进行验证
* 验证分为 `服务网关验证`、`服务自身验证` 两个过程
## 1. 服务网关验证
* 有效：
  * `exp` 大于 `now()` 的 QLicense 视为有效，否则视为不存在
  * 对于具体服务，仅当该服务 `expire` 大于 `now()` 时视为有效，否则视为不存在
* 匹配：
  * 租户ID匹配
  * 且至少有一个域名匹配
  * 且服务名匹配 
  * 对于 @feature 注解不为空的情况，需匹配到 boolean 类型的 @feature 
* 如无 QLicense 匹配：授权验证失败，报 `LICENSE_REQUIRED` 异常 

## 服务自行验证举例
* 对于 QService 定义：
```yaml
features:
  - name: maxUser
    text: 最大用户数
    dataType: integer
```
* 对于 GraphQL 服务接口：
```graphql
# @feature maxUser
mutation createUser(user: UserInfo, maxUser: Int)
```
* 例1: QLicense 中 features: [ { name: maxUser, value: 100 } ] 的情况，`createUser` 被调用时会被注入 `maxUser` = `100`
* 例2: QLicense 中 features: []，虽然不含此 feature，请求依然不会被阻断，`createUser` 被调用时会被注入 `maxUser` = `null`
* 例3：有多个有效 QLicense 都能匹配到此服务时，以 iat（颁发时间）最新的为准
