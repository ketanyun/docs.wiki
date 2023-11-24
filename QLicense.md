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
  services: [{
    name: {string},          // 服务名
    features: [ {string} ],  // 功能点，可选
    expire: {int},           // 过期时间
  }],
  extensions: [{             // 扩展授权，由服务自行解释。比如：`流程服务`解释`最大允许上线的流程数`
    key: {string},           
    val: {string},            
  }]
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
    features:             # 功能点列表[1]，可选
    - name: str()
  license: str()          # 实际授权内容，JWT格式
  # 多租信息
  tenant:
    name: str()           # 租户code
    multitenancy: bool()  # 为true时，租户必须为 "localhost"

```

* [1] 功能点定义参考：[QService](https://github.com/ketanyun/docs/wiki/QService)
 