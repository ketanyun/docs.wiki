# QPatch协议 
* 本协议描述如何变更一个对象(Object)
* Object可以是JSON格式、YAML格式、XML格式，或者任何面向对象的编程语言中的对象
* 协议参考：
  * [RFC5261 - XML Patch](https://datatracker.ietf.org/doc/html/rfc5261): 依赖于XML协议栈  
  * [RFC6902 - JSON Patch](https://datatracker.ietf.org/doc/html/rfc6902): Patch数组的能力不足 
  * [RFC7386 - JSON Merge Patch](https://datatracker.ietf.org/doc/html/rfc7386): 语法更为简单，描述能力更差 
  * [Kubernetes strategic merge patch](https://kubernetes.io/docs/tasks/manage-kubernetes-objects/update-api-object-kubectl-patch/): 过于复杂实现困难 
* 设计原则
  * 在 RFC6902 的基础上，增加 path 查询语言和验证机制 
  * 每个patch顺序执行，后者作用在前者的结果上 
  * 原子性：对于一组patch，任何一个patch执行失败，需保持原对象不变 

# 格式定义 

```yaml
apiVersion: enum("ketanyun.cn/v1alpha1")
kind: enum("QPatch")
metadata:
  name: str()
  namespace: str(required=False)
spec:
  patches:
    # add: 在 path 处增加一个值，path需选中唯一节点
    # remove: 删除 path 选中的所有值
    # replace: 替换 path 选中的指，等价于 remove(path) & add(path, value)
    # move: 将 from 移动到 path，等价于 add(path, value=remove(from))
    # copy: 将 from 复制到 path，等价于 add(path, value=select(from))
    - op: enum("add", "remove", "replace", "move", "copy")
      # 对象位置查询，详见后续章节解释 
      path: str()
      # 操作位置，仅对 add（和隐含 add 的 move/copy）有效，不设置时要求 path 不存在。
      pos: enum("after", "before", "child", required=False)
      # 任意对象。在某些情况下如果类型和要操作位置的类型不匹配，产生 "type_mismatch" 错误
      value: object() 
      # value的序列化格式
      format: enum("none", "json")
      # 仅当 move/copy 必须
      from: str(required=False) 
      # 忽略某些错误
      # any: 任意错误，出错相当于本次 `op` 被忽略 
      # overwrite: add 时如 path 存在，则 replace 
      # miss: remove/replace/move/copy 时 path/from 无法匹配任何位置 
      suppress: [ enum("any", "overwrite", "miss") ] 
```

# Path语法

```properties
# 路径由分隔符和片段交替构成，仅分隔符表示根对象
path = separator / *(separator segment)
# 分隔符区分单层和多层
separator = / or //
# 片段分为常量、数组查询、通配符
segment = literal / query / *
# 数组查询可按属性或name或下标（非负整数）
array-query = prop-query / name-query / index
# 按属性值查询
prop-query = [@prop = value]
# 等价于［@name = value］
name-query = @value

```

# 示例 
  
* 范例对象
```json
{
   "foo": "bar",
   "baz": [ "foo", "bar", "qux" ], 
   "animals": [
      { "name": "cow", "total": 10 }, 
      { "name": "cat", "total": 20 }
   ]
}
```

* 示例操作列表 

```javascript
[
  // 根对象下增加 "qux": [ ]
  { "op":"add", "path":"/qux", "value":[ ] }, 
  // 删除 baz 数组内所有元素 
  { "op":"remove", "path":"/baz/*" },  
  // 替换 animals 数组下 name为cow 对象的 total为15
  { "op":"replace", "path":"/animals/@cow/total", "value": 15 }, 
]
```
* 替换后效果：
```json 
{
   "foo": "bar",
   "baz": [ ], 
   "animals": [
      { "name": "cow", "total": 15 }, 
      { "name": "cat", "total": 20 }
   ],
   "quz": [ ]
```

