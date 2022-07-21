# QApp 
* 定义一个应用。

## 使用方式
```bash
kubectl apply -f https://raw.githubusercontent.com/ketanyun/docs/main/src/main/resources/crd/QApp.yaml
```

## QApp定义
* 完整定义：[src/main/resources/crd/QApp.yaml](https://github.com/ketanyun/docs/blob/main/src/main/resources/crd/QApp.yaml)

* 概要参考

```yaml
apiVersion: enum("ketanyun.cn/v1alpha1")
kind: enum("QApp")
metadata:
  # 命名空间 + 类型(QApp)内唯一，含 helm release 变量，支持同一个产品多次安装
  name: str()
  namespace: str(required=False)
  labels:
    # 指定处理 QApp 资源的 Bootstrap 服务为 `sso`
    service: "sso"
    # helm 安装名
    release: {{ .Release.name }}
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
  
  # 单点认证
  sso:
    # 统一登出地址
    logout_uri: str(required=False)
    # 多因子认证
    factors: array()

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
  # 账号主体，默认openid。参考 [Principal](Principal)  
  principal: enum("openid", "usercode", "username", required=False)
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
type: Opaque
data:
  OAUTH_CLIENT_ID: base64()
  OAUTH_CLIENT_SECRET: base64)
```
