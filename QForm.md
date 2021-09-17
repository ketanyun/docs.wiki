# Abstract/概述
* 定义表单的 页面布局、交互逻辑、数据存取 

# QForm 定义
* 参考：[CRD完整定义](https://github.com/ketanyun/docs/blob/main/src/main/resources/crd/QForm.yaml)

```yaml
apiVersion: enum("ketanyun.cn/v1alpha1")
kind: enum("QForm")
metadata:
  name: str()
  namespace: str(required=False)
  labels:
    # 指定处理 infoplus 资源的 Bootstrap 服务 
    service: enum("infoplus", "maker", "answer")
spec:
  # 关联QApp
  app: app()
  # 设计器信息
  designer: designer() 
  # 表单内容定义
  content:
    views: array() 
  # 表单数据定义
  data:
    name: str()
    text: str(required=False)
    fields: array() 
  

  


```