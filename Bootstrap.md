# 概述  
* 本文档描述平台在 `kubernetes` 中安装的自展过程 
* 自展token设计参考[Kubernetes Bootstrap Token](https://kubernetes.io/docs/reference/access-authn-authz/authentication/#bootstrap-tokens) 

# Bootstrap API
* 所有需要处理 [Ketanyun CRD](Home) 的 [服务模块](QService)，均需实现此API 
* 需验证 scope: `bootstrap`，授权模式：`client_credentials`
* API地址需为 [QService](QService) 中定义的 service.backend 的上级目录/bootstrap  
> 比如，service.backend = `http://svc:8080/api/v3`，则BootstrapAPI地址为: `http://svc:8080/api/bootstrap` 
* BootstrapAPI 采用 `REST风格`，格式：

```php
# 支持增删改，不支持"查"
CRUD "bootstrap/{type}/{name}" @returns CustomResource
```
* 参数表 

| Parameter | Type  |  Description   | 
|----------:|:------|:---------------|
| type | `enum` | `QApp`、`QResource` 等，参考 [Ketanyun CRD](Home) |
| name | `String` | 该资源名称 |
| resource | `json` or `yaml`? | CR完整内容 |
| context  | `json` | 上下文数据，视具体接口而定 |

* 数据类型(待完善) 

```javascript 
// TYPE: CustomResource
{
  id: String,
  secret: String,
}
```

# 安装过程 
## 1. `kubernetes` + `helm` 
## 2. `installer`（helm包）
* 内容：所有CRD + deploy + svc + ingress + secret(`bootstrap-token`) 
* 环境变量：
  * `BOOTSTRAP_TOKEN`：随机字符串，通过 envFrom: `bootstrap-token` 配置。
  * `KUBECONFIG`：用于连接 `kubernetes` 集群的权限 
* 处理逻辑：
  * 试用 `sa` 登录，尽管
  * 
## 3. `sso` (helm包）
* 内容：QService(`sso` + `iam`) + deploy + svc 
* 环境变量 `INSTALLER_TOKEN`，envFrom `installer-config`  
* `sso`模块的[Bootstrap API](#BootstrapAPI) 需支持通过 `INSTALLER_TOKEN` 验证 
## 4. `hub`（helm包）
* 内容：QService(`hub`) + deploy + svc 
* 