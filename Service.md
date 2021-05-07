# 服务发现

| 服务名 | Type | Explained | Scope | EndPoint |
|-------|-------|-----------|----------|----------|
| infoplus | `REST` `GraphQL` | 流程应用开发工具 | `task` 等 | `/apis/v2[d]/` `/apis/v3/` |
| maker | `GraphQL` | 数据应用开发工具 | `?` | - | 
| answer | `GraphQL` |  问卷开发工具 | `?` | `/api/v1[d]/` |
| oauth | `GraphQL` | OAuth和OIDC服务 | `openid` `introspect` | `.well-known/openid-configuration`
| sso |  `REST` | 身份认证API | `profile` 等 | - | 
| iga |  `GraphQL` | 身份平台API | `data` | - | 
| taskapi | `GraphQL` | 待办中心API | `?` | - | 
| workspace | `GraphQL` | 应用中心（门户）| `?` | - | 
| fileapi | `REST` | 附件API | `storage` | - |
| notification | `REST` | 通知API | `notification` | - |
| barcode | `REST` | 二维码API | - | - |
| exportapi | `REST` | 导出API | - | - |
| wopi | `REST` | 文档在线编辑| - | `hosting/discovery` |

# 服务描述CRD

```yaml

apiVersion: enmu("ketanyun.cn/v1alpha1")
kind: enmu("QService")
metadata:
  name: str()
  namespace: str(required=False)
spec:
  # 待完善
  service:
  


```