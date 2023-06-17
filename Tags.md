# Tags：标签组
* 逗号分割的字符串
* 逗号分割的每一个部分，Trim前后空格之后，称为一个`标签（Tag）` 

# 标签（Tag）格式定义
* 标签支持的字符包括：[0-9a-zA-Z汉字-_:\$#|@!]，不支持`空格`和`逗号`，逗号如有必要使用全角
  * 汉字范围：\u4e00-\u9fa5 
* `#`开头的标签，表示改标签由系统解释，界面上应对用户隐藏
* 含有`:`的标签，视为Label（参考下节解释）

# Labels：带命名空间的标签组 
* `Labels` 是一种特殊的标签，`Labels` 按逗号分割、Trim后，称为`Label`
* `Label` 是符合 `key:value` 格式的标签，key 部分也称为`命名空间`
* `key` 在 `Labels` 内不可重复 

# Label命名空间定义 
| Namespace  | Type | Explained    |
|--------|-------|--------|
| #Index       | Integer | 被标签的对象的排序号 |
| #DeptAccess  | String  | 主管部门代码   |
| #Category | String  | 所属分类。如果流程的一级分类默认为第一个标签，此key含义为二级分类 | 

# 标签配置
* 注：对于Label的配置，可仅配置Label的命名空间部分，冒号结尾。
  * 比如 `终端类型:`，将适用于 `终端类型:手机`、`终端类型:平板` 等

| 配置项  | 格式 | Explained    |
|--------|--------|--------|
| Palette      | #XXXXXX | Hex格式颜色码 |
| Index  | Integer  | 标签顺序   |
| Icon | URL  | 图标URL地址 | 
| Description | String  | 标签描述信息 |
| SkuType | Enum  | 仅适用于Label，用于SKU显示，可选值：`String` `Integer` `Date` | 



