# 科探 CRD 定义 
* 所有CRD均需限定命名空间 
* 

| Name | Multitenancy | Explained | 
|------|------|-----|
| QApp | `Yes` |- | 
| QCanvas | `Yes` |- |
| QWorkflow | `Yes` |- |
| QPost | `No?` |- |
| QRole | `No` |- |
| [QService](Service) | `?` | - |


# 资源定义

## QApp 

```yaml
apiVersion: enum("ketanyun.cn/v1alpha1")
kind: enmu("QApp")
metadata:
  name: str()
  namespace: str(required=False)
spec:
  # 定义需要哪些oauth的scope
  oauth:
    scopes:
      - name: enmu("data", "openid", "...")
        grant_types:
          client_credentials: enmu("required", "optional", required=False)
          authorization_code: enmu("required", "optional", required=False)
          implicit: enmu("required", "optional", required=False)
          password: enmu("required", "optional", required=False)
  # 定义产品化程度
  product:
    # 产品代码，仅产品化需要
    name: str(required=False)
    version:
      name: str(required=False) # commit-id，用于系统判断产品升级等
      text: str(required=False) # 人可读的版本号，如 "20210403"
      timestamp: int()          # 打包时间戳
    market:
      # 应用市场代码
      name: str(required=False)
  # 多租信息
  tenant:
    name: str()           # 租户code
    multitenancy: bool()  # 为true时，租户必须为 "localhost"
```

* QApp被控制器解释后会产生secret后被Deployment或Statefulset等引用，secret格式：

```yaml
apiVersion: v1
kind: Secret
data:
  OAUTH_CLIENT_ID: str()
  OAUTH_CLIENT_SECRET: str()
  OAUTH_AUTHORITY_URL: str()  # OAuth Authority地址，可能是相对链接，如 /sso/oauth2/
  OAUTH_INTROSPECT_URL: str() # OAuth内省地址*
)
```

* 注：[OAuth内省](https://oauth.net/2/token-introspection)，规范：[RFC7662](https://tools.ietf.org/html/rfc7662)