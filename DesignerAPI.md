# DesignerAPI 
* 用于开发环境和可视化低代码设计器的集成 
* 使用GraphQL标准 

# 接口规范（待完善）

```graphql

type query {  ​
 ​ designerSource(name:String, ) : DesignerSource 
  designerDataSchemas() : [ DataSchema! ] 
}

type mutation {
  createDesignerSource(name:String, timestamp:Int, source: String) 
  updateDesignerSource()
  
}

type DesignerSource {
  timestamp: Int
  # 源代码 
  source: String 
  # 主数据结构
  schema: DataType 
  # 主数据结构是否允许更改 
  schemaUpdate: Boolean 
}

type DataType {
  # 字段列表 
  fields: [ DataField ]
  
}


```
