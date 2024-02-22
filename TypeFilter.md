# TypeFilter
* 通过服务、类型、操作来表示一组数据接口的范围 

# Syntax
* TypeFilters 由多组 TypeFilter 通过逗号分隔构成，组间为"或"的关系 

```Lex
待完善
```

# Examples

| TypeFilter | Explained |
|----------|-----------|
| *      | 所有服务的所有操作 |
| *:[r]      | 所有服务的查询操作（只读） |
| iam      | iam服务下所有接口 |
| iam:*    | 同上 |
| iam:[r]    | iam服务下所有查询接口（只读） |
| iam/User | iam服务下User类型的所有操作 | 
| iam/User:* | 同上 | 
| iam/User:users | iam服务下User类型的users()操作 | 


