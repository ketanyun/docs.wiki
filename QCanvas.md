# Abstract/概述
* 定义数据应用的菜单、页面、数据、权限等信息 

# QCanvas定义

```yaml
apiVersion: enum("ketanyun.cn/v1alpha1")
kind: enum("QCanvas")
metadata:
  # 命名空间 + 类型(QCanvas)内唯一，含 helm release 变量，支持同一个产品多次安装
  name: str()
  namespace: str(required=False)
  labels:
    # 指定处理 QCanvas 资源的 Bootstrap 服务为 `maker`
    service: enum("maker")
spec:
  layout: str(required=False)        # 布局             
  home: str(required=False)          # 首页 page 名
  # 菜单定义 
  menu:                              
    kind: enum("static", "dynamic")
    items:
  # 页面定义
  pages: array()
  # 内容定义 
  contents: array()
  # 弹框定义 
  popups: array()
  # 资源定义 
  resources:
    i18n: 
      defaults: enum("zh", "cn", ...)
      strings: array() 
    images: array()
    fonts: array()
  # 数据定义
  data: array() 
  # 角色定义 
  roles: [ QRole() ]
  # 所属应用(QApp)
  app: 
    name: str() 
  # 产品信息
  product:
    name: str()              # 产品机读名称
    text: str()              # 产品名称 
    autoActivate: bool()     # 新建租户时是否需要自动激活 
    currentVersion:          # 当前版本
      name:str()               # 机读版本号
      text:str()               # 人读版本号，如20210504
      timestamp:int()          # 版本发布时间戳
  tenant:
    name: str()           # 租户code
    multitenancy: bool()  # 为true时，租户必须为 "localhost"
```