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

```yaml
apiVersion: enum("ketanyun.cn/v1alpha1")
kind: enum("QPatch")
metadata:
  name: str()
  namespace: str(required=False)
spec:
  patches:
    # add: 在path处增加一个值，path需选中唯一节点
    # remove: 删除选中
    # replace: 
    # move:
    # copy:
    - op: enum("add", "remove", "replace", "move", "copy")
      path: str()
      value: any() 
      error: enum("ignore", required=False) 



```