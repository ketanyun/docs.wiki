# 科探 CRD 定义 
* 所有CRD均需限定命名空间 
* 

| Name | Multitenancy | Explained | 
|------|------|-----|
| [QApp](#QApp) | `Yes` | OAuth应用 | 
| [QService](Service) | `Yes` | 服务注册 |
| [QRole](Role) | `?` | 描述ACL |
| [QCanvas](QCanvas) | `Yes` | 数据应用 |
| QWorkflow | `Yes` | 流程应用 |
| [QForm](QForm) | `?` | 表单界面定义，被数据应用、流程应用等所引用 |
| [QPatch](Patch) | `?` | 应用补丁 |

# 资源定义

## QApp 

```yaml
apiVersion: enum("ketanyun.cn/v1alpha1")
kind: enum("QApp")
metadata:
  name: str()
  namespace: str(required=False)
spec:
  # 定义需要哪些oauth的scope
  oauth:
    scopes:
      - name: enum("data", "openid", "...")
        grant_types:
          client_credentials: enum("required", "optional", required=False)
          authorization_code: enum("required", "optional", required=False)
          implicit: enum("required", "optional", required=False)
          password: enum("required", "optional", required=False)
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
metadata:
  name: qapp-secret-{{ .Release.name }}
data:
  OAUTH_CLIENT_ID: str()
  OAUTH_CLIENT_SECRET: str()
```
