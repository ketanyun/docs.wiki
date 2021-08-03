# Abstract/概述
* 定义表单的 页面布局、交互逻辑、数据存取 

# QForm 定义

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
  

```