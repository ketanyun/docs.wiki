# 概述
* 本服务旨在将数据转化成文件。支持的文件类型包括：
  * Excel
  * Word（暂不支持）
  * PDF（暂不支持）
* 本服务为导出API的GraphQL版，原导出API的REST版[点此](https://github.com/infoplus/docs/wiki/ExportAPI)访问 
  * 区别1：本版本直接传输文件内容，而是传输文件URL
  * 区别2：本版本支持异步导出 

# 定义 

```graphql

type File {

}

```

