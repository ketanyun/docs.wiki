# 概述  
* 本文档描述平台在 `kubernetes` 中安装的自展过程 

# Bootstrap API
* 所有需要处理 [Ketanyun CRD](Home) 的 [服务模块](QService)，均需实现此API 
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

* 数据类型 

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
* 内容：所有CRD + deploy + svc + ingress + cm(`installer-config`) 
* installer仅支持一个环境变量：`INSTALLER_TOKEN`（随机串），envFrom `installer-config`  
* 使用 `kubeconfig` 登录 
## 3. `sso` (helm包）
* 内容：QService(sso + iam) + deploy + svc 
* 环境变量 `INSTALLER_TOKEN`，envFrom `installer-config`  
* `sso`模块的[Bootstrap API](#BootstrapAPI) 需支持通过 `INSTALLER_TOKEN` 验证