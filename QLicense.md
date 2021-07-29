
```yaml
apiVersion: enum("ketanyun.cn/v1alpha1")
kind: enum("QLicense")
metadata:
  # 命名空间 + 类型(QLicense)内唯一，含 helm release 变量，支持同一个产品多次安装
  name: str()
  namespace: str(required=False)
  labels:
    # 指定处理 QLicense 资源的 Bootstrap 服务为 `sso`
    service: "sso"
    # helm 安装名
    release: {{ .Release.name }}
spec:
  app:
    name: str()           # 授权到的应用（QApp）
  limit:
    user: integer()
    apps: integer()
    time: timestamp() 
    features:
      - name: str()
        kind: enum("...")
  # 多租信息
  tenant:
    name: str()           # 租户code
    multitenancy: bool()  # 为true时，租户必须为 "localhost"