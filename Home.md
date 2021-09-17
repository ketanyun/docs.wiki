# 科探云技术文档

# Ketanyun CRD 目录 
* 所有CRD均需限定命名空间 

| Name | Multitenancy | Explained | 
|------|------|-----|
| [QApp](QApp) | `Yes` | OAuth应用 | 
| [QService](QService) | `Yes` | 服务注册 |
| [QRole](QRole) | `Yes` | 描述ACL，附属于QApp |
| [QCanvas](QCanvas) | `Yes` | 数据应用，附属于QApp |
| [QWorkflow](QWorkflow) | `Yes` | 流程应用 |
| [QForm](QForm) | `Yes` | 表单界面定义，被数据应用、流程应用等所引用。间接附属于QApp |
| [QPatch](QPatch) | `?` | 应用补丁 |
| [QLicense](QLicense) | `No` | 应用授权|
