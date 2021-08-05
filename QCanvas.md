# Abstract/概述
* 定义数据应用的菜单、页面、数据、权限等信息 
* 依附于特定的 [QApp](QApp) 

# QCanvas定义CRD

* 精确定义：
```
kubectl apply -f https://github.com/ketanyun/docs/blob/main/src/main/resources/crd/QCanvas.yaml
```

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
  # 所属应用(QApp)
  app: 
    # QApp 的 metadata.name 
    name: str() 
    autoActivate: bool()  # 新建租户时是否需要自动激活 
  # 设计器信息 
  designer:
    name: str()
    version: str()
  # 应用定义 
  canvas:
    # 布局    
    layout: 
      prototype: str(required=False)     # 主题           
      home: str(required=False)          # 首页 page 名
    # 菜单定义 
    menu:                              
      kind: enum("static", "dynamic")
      items: array() 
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
    # 入口定义 
    entries: 
    - name: str()                      # 入口标识，用于部分API
      text: str()                      # 入口文字，用于前端显示
      uri: str()                       # 入口链接，相对路径，不包含域名部分
      icon: str(required=False)        # 图标链接，相对路径，不包含域名部分
      description: str(required=False) # 入口描述
      # 支持屏，空集视为不限
      #   desktop ： 桌面端
      #   mobile  ： 移动端（所有非桌面端）
      #     ios     ： 苹果原生App
      #     android ： 安卓原生App
      #     wechat  :  微信（含企业微信）
      #       wechat_pc  ： 微信PC端
      screens: array(String) 
      # 支持用户列表，空集视为不限，语法参考：[UserFilter](https://github.com/infoplus/docs/wiki/UserFilter)
      userFilters: array(String) 
  
```