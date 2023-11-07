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
  services: [
    name: {string},          // 服务名
    features: [ {string} ],  // 功能点，可选
    expire: {int},           // 过期时间
  ]
}
```

# QLicense 结构 

```yaml
apiVersion: enum("ketanyun.cn/v1alpha1")
kind: enum("QLicense")
metadata:
  # 命名空间 + 类型(QLicense)内唯一，含 helm release 变量，支持同一个产品多次安装
  name: str()
  namespace: str(required=False)
  labels:
    # 指定处理 QLicense 资源的 Bootstrap 服务为 `bus`
    service: "bus"
    # helm 安装名
    release: {{ .Release.name }}
spec:
  text: str()           
  services:               # 授权到的服务（QService），仅描述
  - name: str()           # 服务名
    expire: timestamp()   # 过期时间
    features:             # 功能点列表，可选
    - name: str()
  license: str()          # 实际授权内容，JWT格式
  # 多租信息
  tenant:
    name: str()           # 租户code
    multitenancy: bool()  # 为true时，租户必须为 "localhost"