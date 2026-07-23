# 服务发现
* QService定义底座中的公共服务(API)，可供 [应用(QApp)](QApp) 调用
* QService的服务名在底座中具有唯一性，不支持 `helm` 多副本部署 
* QService可通过网关地址+服务名访问，也会生成自动生成 `configmap` 通过环境变量被其他云原生应用引用

# 服务分类与服务规范

* 服务分类与种族均通过 [标签](https://github.com/ketanyun/docs/wiki/Tags) 定义

| 服务分类 | 标签 | Explained |
|-------|-------|-------|
| 平台 | `#Category:Platform` | 通用能力提供 |
| 代码 | `#Category:Code` | 各级标准代码表 |
| 工具 | `#Category:Tool` | 开发、运维、治理等工具服务 |
| 流程 | `#Category:Workflow` | 工作流流转产生的数据 |
| 身份 | `#Category:Identity` | 人员、组织架构等三元组数据 |
| 应用 | - | 其他无标签定义的，均视为应用数据 |

| 服务种族 | 标签 | Explained |
|-------|-------|-------|
| [自展](https://github.com/ketanyun/docs/wiki/Bootstrap)`B` | `#Spec:Bootstrap` | 该服务支持CRD处理 |
| [组装](https://github.com/ketanyun/docs/wiki/AssembleAPI)`A` | `#Spec:Assemble` | 该服务支持超级工厂组装，提供部件设计能力 |
| [工作区](https://github.com/ketanyun/docs/wiki/WorkspaceAPI)`W` | `#Spec:Workspace` | 该服务提供应用模版和激活能力 |


# 服务名

* 服务名用于服务发现、服务调用，要求唯一。为了避免冲突，做如下约定：
  * 平台级的服务名，无前缀。具体参考下方表格 
  * `apps_` 前缀用于领域级应用服务，比如 `apps_oa` 用于 `办公自动化系统`
  * `hub_` 前缀用于数据源自动生成的服务 

| 服务名 | Type | Cate | 显示名 | Explained | Scope | 
|-------|-------|-------|-----|------|----------| 
| bus | `GraphQL` | 平台 | 数据网关 | 服务管理、ACL授权、[消息队列](https://github.com/infoplus/canvas-docs/wiki/MQ) | `acl` `bootstrap` |
| infoplus`B` | `GraphQL` | 工具 | 流程平台 | 流程平台API v3 | `data` `bootstrap` | 
| infoplus_v2 | `REST` | 工具 | 流程接口 | [流程平台API v2](https://github.com/infoplus/docs/wiki/InfoPlusAPI) | `task` [等](https://github.com/infoplus/docs/wiki/InfoPlusAPI#scopes) |
| infoplus_data | `GraphQL` | 流程 | 流程数据 | - | `data` |
| infoplus_analysis | `GraphQL` | 平台 | 流程分析 | 流程数据分析 | `data` |
| infoplus_assemble `A` | `GraphQL` | 工具 | 流程工厂 | 流程设计器和超级工厂组装 | `data` |
| maker`A` `B` | `GraphQL` | 工具 | 应用平台 | 数据应用开发工具 | `bootstrap` `data` | 
| answer | `GraphQL` | 工具 | 问卷平台 | 问卷开发工具 | `bootstrap` | `api/v1[d]` |
| oauth | `REST` | 平台 | 开放授权 | [OAuth](https://datatracker.ietf.org/doc/html/rfc6749)及其[内省](https://datatracker.ietf.org/doc/html/rfc7662)和[OIDC](https://openid.net/developers/specs/) | `openid` `introspect` | `oauth2/` | 
| sso |  `REST` | 平台 | 统一认证 | [身份认证API](https://git.qtgl.com.cn/open/ketanyun-sdk/-/wikis/KetanyunAPIs) | `profile` 等 |
| hub |  `GraphQL` | 平台 | 数据源 |  数据源服务API | `data` | 
| catalog |  `GraphQL` | 平台 | 数据目录 |  数据目录API | `data` | 
| mdm |  `GraphQL` | 平台 | 主数据 | 主数据管理 | `data` | 
| standard |  `GraphQL` | 代码 | 标准代码 | 代码表标准 | `data` | 
| etl |  `GraphQL` | 工具 | 数据交换 | 数据交换工具 | `data` | 
| iam |  `GraphQL` | 身份 | 身份管理 |身份访问控制管理API | `data` `bootstrap` | 
| iga |  `GraphQL` | 身份 | 身份治理 | 身份治理API | `data` |
| taskapi | `GraphQL` | 应用 | 待办中心 | [待办中心API](https://github.com/infoplus/docs/wiki/TaskCenterAPI) | `data` | 
| workspace | `GraphQL` | 应用 | 聚合门户 | - | `data` | 
| appcenter | `GraphQL` | 应用 | 应用中心 | [应用中心API](WorkspaceAPI)| `?` | 
| knowledge | `GraphQL` | 应用 | 知识中心 | - | `data` | 
| knowledge_label | `GraphQL` | 应用 | 知识标注 | - | - | 
| knowledge_bot | `REST` | 应用 | 知识问答 | - | - | 
| news | `GraphQL` | 应用 | 公告中心 | 公告中心API | `data` |  
| calendar | `GraphQL` | 应用 | 日程中心 | 日程中心API | `data` |  
| notification | `REST` | 应用 | 提醒接口 | [通知API](https://github.com/infoplus/docs/wiki/NotificationAPI) | `notification` | 
| notification_v2 | `GraphQL` | 应用 | 提醒中心 | 通知API的GraphQL版 | `data` |  
| file | `REST` | 应用 | 文件接口 | [附件API](https://github.com/infoplus/docs/wiki/FileAPI) | `data` `storage` | 
| file_v2 | `GraphQL` | 应用 | 文件服务 | [附件API的GraphQL版](https://github.com/infoplus/docs/wiki/FileAPIv2) | `data` | 
| barcode | `REST` | 应用 | 二维码接口 | [二维码API](https://github.com/infoplus/docs/wiki/BarcodeAPI) | - | 
| export | `REST` | 平台 | 导出接口 | [导出API](https://github.com/infoplus/docs/wiki/ExportAPI) | - |  
| export_v2 | `GraphQL` | 平台 | 导出服务 | [导出API-v2版](https://github.com/ketanyun/docs/wiki/ExportAPIv2) | - |  
| wopi | `REST` | 平台 | 在线编辑 | [文档在线编辑](https://wopi.readthedocs.io/) | - |  
| signature | `GraphQL` | 应用 | 签章中心 | [签章服务](https://github.com/infoplus/docs/wiki/SignatureAPI) | `data` | 
| push | `GraphQL` | 应用 | 推送服务 | 暂不支持，未来拼接到提醒中心 | - |  
| preview | `Javascript` | 平台 | 预览服务 | 预览服务 | - |  
| console | `Javascript` | 平台 | 控制台 | 控制台前端能力：数据目录选择器、人员选择器 | - | 
| copilot | `GraphQL` | 平台 | 智能助手引擎 | AI封装，包括大模型/RAG/等 | - | 
| copilot_assemble `A` | `GraphQL` | 工具 | 智能助手工厂 | 智能助手设计器和超级工厂使用  | - | 
| copilot_http | `HTTP` | 工具 | 智能助手工厂 | /asr, /v1/（OpenAI兼容）  | copilot | 
| search | `GraphQL` | 平台 | 全文检索 | 统计数据、索引数据查询 | `data` |  
| trace | `GraphQL` | 平台 | 行为追踪 | 用户行为追踪服务 | `data` | 
| dba | `REST` | 平台 | 数据库自动运维 | 数据库自动运维bootstrap服务 | `bootstrap` |  
| function `A` `B` | `GraphQL` | 工具 | 函数编排 | 函数开发与事件编排 | `data` |  
| tabler `A` `B` | `GraphQL` | 工具 | 多维表格工厂 | 多维表格工厂 |  | `data` | 
| sitemap `A` `B` | `GraphQL` | 工具 | 站点地图工厂 | 站点地图工厂 | | `data` | 
| installer | `GraphQL` | 平台 | 云原生服务 | 支持`K8s` 和 `Helm` 安装与查询 | | `data` | 
| prometheus | `REST` | 平台 | 监控服务 | 监控时序数据库 | 仅内网访问，无鉴权 |  |
| my | `GraphQL` | 应用 | 个人中心 | 个人中心服务 |  | `data` | 
| twins | `GraphQL` | 工具 | 数字员工 | 数字员工平台 |  | `data` | 
| mcps | `GraphQL` | 平台 | 智能体插件 | MCP服务 |  | `data` | 
| skills | `GraphQL` | 平台 | 智能体技能 | Agent-Skills 服务 |  | `data` | 
| skills-repo | `REST` | 平台 | 技能私有仓库 | Agent-Skills 技能仓库 | /skills/ |  | 
| skills-mart | `REST` | 平台 | 技能公共市场 | Agent-Skills 技能市场 |  |  | 


* `REST`类型的服务 EndPoint 为其提供API的基础地址，一般是其 ContextPath 
* `GraphQL`类型的EndPoint为其HTTP端点，参考[Serve Over HTTP](https://graphql.org/learn/serving-over-http/) 
* EndPoint可配置为相对路径或者绝对路径，默认应使用相对路径，但各服务的确存在于不同域名时，使用绝对路径
* 有些服务自身存在服务发现，这包括：
  * [OpenID Connect服务发现](https://openid.net/specs/openid-connect-discovery-1_0.html)地址：`.well-known/openid-configuration`
  * wopi服务发现地址：`hosting/discovery`


# 服务描述CRD

* 完整定义：[https://raw.githubusercontent.com/ketanyun/docs/main/src/main/resources/crd/QService.yaml](https://raw.githubusercontent.com/ketanyun/docs/main/src/main/resources/crd/QService.yaml)

* 摘要定义（仅供参考）：
```yaml

apiVersion: enum("ketanyun.cn/v1alpha1")
kind: enum("QService")
metadata:
  # 服务名不带helm变量，每份部署唯一（而非每次helm install唯一）
  name: str()
  namespace: str(required=False)
  labels:
    # 指定处理 QService 资源的 Bootstrap 服务为 `bus`。注意 `oauth` 服务无需指定。
    service: "bus"
spec:
  # 服务信息 
  service:
    name: str()                       # 服务名，参考上表，用于服务发现
    kind: enum("REST", "GraphQL")
    text: str()                       # 友好的服务名
    description: str(required=False)  # 描述 
    # 对外提供服务的地址。`GraphQL`类型可不给出，默认 /bus/graphql/{service} 
    uri: str(required=False)          
    backend: str()                    # 后端实际地址，即 EndPoint 
    # 账号主体，默认使用租户级配置，参考 [Principal](Principal)  
    principal: enum("openid", "usercode", required=False)  

    # 关联应用(QApp)
    app: 
      # QApp 的 metadata.name 
      name: str() 
      # 默认false。true 表示使用 client_id 作为服务名
      asServiceName: bool()  

    # 定义此服务提供哪些 oauth 的 scope
    scopes:
      - name: str()
        # 授权类型，不给出视为全部支持
        # 可选值：`client_credentials`、`authorization_code`、`implicit`、`password`
        grant_types: array() 

    # 可授权功能点列表 
    features:
      - name: str()  # 功能点标识
      - text: str()  # 功能点描述 

    # 定义该服务除设置 `服务名_URL` 之外其他需要设置到服务发现configmap中的变量 
    env:  
      - name: str()
        value: str() 

  # 多租信息
  tenant:
    name: str()           # 租户code
    multitenancy: bool()  # 为true时，租户必须为 "localhost"
```

# ConfigMap规范  
* 服务注册或者删除后，应在云原生环境中自动配置ConfigMap，其格式为：


```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: qservice-discovery
  namespace: {{ .Release.Namespace }}
data:
  # 云服务的通用域名，用于后台直接调用服务时做相对路径拼接 
  # 格式示例：https://example.com
  SERVICE_ORIGIN: str()            
  # OAuth 服务 
  OAUTH_AUTHORITY_URL: str()  # OAuth Authority 地址
  OAUTH_INTROSPECT_URL: str() # OAuth 内省地址
  OAUTH_AUTHORIZE_URL: str()  # OAuth Authorize 地址
  OAUTH_TOKEN_URL: str()      # OAuth Token 地址
  # 数据网关的基础地址
  BUS_BASE_URL: str()         # 后接 `小写服务名` 可直接访问各GraphQL的服务。如，`/bus/graphql/` 
  # 各服务地址（EndPoint）。一般情况下为相对地址，使用方式：
  # 1. 有request时，使用 request 的Authority部分拼接 `服务地址`
  # 2. 无request时，使用 SERVICE_ORIGIN 拼接 `服务地址` 
  # 3. 使用 websocket 协议的服务时，使用时需将 `http(s)://` 转为 `ws(s)://` 后使用。
  # 服务名转化规则：【1】服务名大写、【2】中划线变下划线
  BUS_URL: str()              # BUS 服务地址 
  MAKER_URL: str()            # MAKER 服务地址
  INFOPLUS_URL: str()         # 流程平台服务地址（GraphQL, v3） 测试版需在结尾追加 `d`
  INFOPLUS_V2_URL: str()      # 流程平台v2服务地址。测试版需将 `v2` 替换为 `v2d` 使用 
  INFOPLUS_BASE_URL: str()    # 流程平台基础地址。如，`/infoplus/` 
  SSO_URL: str()
  SSO_LOGOUT_URL: str()       # SSO 登出地址 
  ... 
  {其他服务}_URL: str()        # 其他服务访问点地址 
  ...
  CONSOLE_USER_SELECTOR_URL: str()   # 用户身份选择器
  CONSOLE_DATA_SELECTOR_URL: str()   # 数据目录选择器
  APPCENTER_DRAWER_URL: str() # 应用中心抽屉地址  
  IGA_CACHE_REDIS_URL: str()  # 三元组缓存的公开redis服务 
```

* 注：`SSO_LOGOUT_URL` `BUS_BASE_URL` `OAUTH_INTROSPECT_URL` 等变量，来自 spec.service.env 
