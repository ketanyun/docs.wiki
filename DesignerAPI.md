# DesignerAPI 
* 用于开发环境和可视化低代码设计器的集成 
* 使用GraphQL标准 

# 接口规范（待完善）

```graphql

type query {  ​
 ​ designerSource(name:String, ) : DesignerSource 
  designerDataSchemas() : [DataSchema!] 
}

type mutation {
  createDesignerSource(name:String, timestamp:Int, source: String) 
  updateDesignerSource()
  
}

type DesignerSource {
  timestamp: Int
}


```
