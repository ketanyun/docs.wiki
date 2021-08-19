# Abstract/概述
* 定义泛问卷应用，目前包括 `考试(exam)` `签到(checkin)` 两类  

# QSurvey 定义

```yaml
apiVersion: enum("ketanyun.cn/v1alpha1")
kind: enum("QSurvey")
metadata:
  name: str()
  namespace: str(required=False)
  labels:
    # 指定处理 QSurvey 资源的 Bootstrap 服务 
    service: enum("answer")
spec:
  

```