# Abstract/概述
* 定义应用角色，用于控制 [ACL](https://github.com/infoplus/canvas-docs/wiki/ACL) 
* 规范参考：[CanvasApp Role](https://github.com/infoplus/canvas-docs/wiki/Role) 
  * 待完善部分：应用数据权限定义、用于非 CanvasApp 的定义 

# QRole定义 

```yaml
apiVersion: enum("ketanyun.cn/v1alpha1")
kind: enum("QRole")
metadata:
  # 命名空间 + 类型(QRole) 内唯一，含 helm release 变量，支持多次安装
  name: str()
  namespace: str(required=False)
  labels:
    # 指定处理 QRole 资源的 Bootstrap 服务为 `bus`
    service: enum("bus")
spec:
  # 所属 QApp 的信息
  app: 
    name: str()             # 所属应用的 name 
  roles:
  - name: str()             # 角色名，应用内唯一

#  '主语' 暂不支持，仅支持应用授权(client_credentials)方式
#  subjects:                 # 限定角色的主语构成，可以为多组 
#     - user: 
#         name: str(required=False)   # 用户账号，为空或*表示不限制
#       dept:
#         name: str(required=False)   # 部门代码，为空或*表示不限制
#       post:
#         name: str(required=False)   # 岗位代码，为空或*表示不限制
  
  rules:               # 规则数组
    - objects: 
        # 权限宾语类型
        # type: GraphQL的类型
        # data: maker开发工具中的`数据`，暂不支持
        # menu: maker开发工具中的`菜单`，暂不支持
        - kind: enmu("type", "data", "menu") 
          name: str()     # 类型名，支持指定服务前缀，如 "iam/User"
      verbs: 
        # 当 objects.kind = "type" 时：
        #   name 表示 GraphQL operation 名
        #   支持通配符 *，支持 "[r]"（仅Query）、"[w]"（仅Mutation）、"[rw]" 
        - name: str() 
          # 该GraphQL操作的filter参数，参考：https://github.com/infoplus/canvas-docs/wiki/Filter
          filters:                       
            - name: str()                 # 字段名
              match: str(required=False)  # 默认为 "eq"
              value: str(required=False)  # 支持表达式，参考：https://github.com/infoplus/canvas-docs/wiki/Expression
              values: array()             # 当 match = "in" 或 "nin" 时指定 
      # 允许分级授权。r:默认，当前主体拥；w:可授予他人但不能再分级；x:可将x授予其他人
      grant: str() 
 
  # 多租信息
  tenant:
    name: str()           # 租户code
    multitenancy: bool()  # 为true时，租户必须为 "localhost"

```