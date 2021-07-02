# 0. 概述
* `账号主体`（Principal） 是指企业内机读的、共识的 `人员标识` 

# ​1. 人员结构解释 
```graphql
type User {
 ​# OpenID: 随机生成、人读不友好，为默认账号主体
 ​openid: str() 
 ​# 用户名：用于登录、人读友好。可用于账号主体，但不推荐 
 ​userName: str()
 ​# 身份列表 
 ​identities: [{
   ​# 身份类型（即，身份类别岗）：如 员工、教师、本科生
   ​post: str() 
   ​# 身份编码：该身份的证件编码，如，工号、学号，可作为 `兼容模式` 的账号主体 
   ​code: str() 
 ​}]
}
```

#  2. 配置逻辑 
* `账号主体` 需满足条件：唯一、稳定（ => 无语义 => 人读不友好）
* `账号主体` 可配置为 `openid` 或 `身份编码` 
* `账号主体配置`，可作为 `平台级配置` 或 `租户级配置（不推荐）` 或 `应用级配置`，优先级上后面覆盖前面 

# 3. "身份编码"作为账号主体的影响 
## 3.1. 对登录逻辑的影响 
* 登录应用允许登录的用户身份集合`Sa`，用户该次登录合法的身份集合`Su`，则：
  * `Sa ∩ Su = Ø`：报错 
  * `(Sa ∩ Su) 的身份编码集合的元素数 = 1`：使用该`身份编码`
  * `(Sa ∩ Su) 的身份编码集合的元素数 > 1`：请用户自主选择所有合法身份（可记住选择）
* 如应用不显式配置允许登录的用户身份集合，则默认所有身份均可登录 
* 用户该次登录合法的身份集合`Su`的计算方式：
  * 如用户使用用户名等`人员属性`登录，则`Su`为用户所有有效的`身份类型岗`的身份集合
  * 如用户使用特定`身份编码`登录，则`Su`为用户符合该`身份编码`的身份集合 

## 3.2. 对 id_token 的影响
* id_token 定义参考 [OpenID Connect协议](https://openid.net/specs/openid-connect-core-1_0.html)

* 扩展后的 id_token 格式
```javascript 
{
  "aud": str(),
  "iss": str(),
  "jti": str(),
  # 为 openid，除非 sso 工作在桥接模式下（不检测本地账号） 
  "sub": str(),  
  "exp": int(),
  "iat": int(),
  "name": str(),
  "email": str(),
  "phone_number": str(),
  "nonce": str(),
  "at_hash": str(),
  # 后续字段均为扩展字段
  "account": str(),  # 账号主体 
  "tenant": str(),   # 该用户所属的租户代码
  "userCode": str(), # 身份编码
  "userType": str(), # 身份类型
  "sid": str(),      # 会话ID，表示一次登录。多次漫游视为同一会话 
  "mfa": str(),      # 当前会话已验证、未过期的多因子列表，空格分隔 
}
```

## 3.3. 对[EnterpriseAPI](https://github.com/infoplus/docs/wiki/EnterpriseAPI)的影响 
* 当 EnterpriseAPI 被调用时，根据调用者的 access_token 确定所属应用  
* 对于调用者的应用所配置（含租户、平台配置）的 `账号主体` 决定 /users 和 /occupies 返回内容的用户id 
* 对于账号主体为`身份编码`的应用，users 按身份编码拆分，occupies 按身份编码复制。
> 举例：  
> 对于人员 张三，工号 007、学号 110，则，  
```javascript 
users = [ 
   { account:007, name:张三 }, 
   { account:110, name:张三 } 
]
occupies = [ 
  { account:007, postCode:教师, userCode:007 }, 
  { account:007, postCode:学生, userCode:110 }, 
  { account:110, postCode:教师, userCode:007 }, 
  { account:110, postCode:学生, userCode:110 }, 
]
```


# 方案
## 场景 

|  编号 | 登录方式 | 人员数据 | 是否合重 | 平台方案 | 流程大厅方案 | 
|--|-------|------------|--------|--------|-----------| 
| 场景A | 身份编号  | 身份编号 | 不合重  | 人员ID | 身份编码 |  
| 场景B  | 身份编号  | 身份编号 | 合重   |  人员ID | 身份编码 | 
| 场景C  | 身份编号  | 人员ID  | -      |  人员ID | 人员ID | 
| 场景D  | 人员ID  | 身份编号 |  不合重  | 人员ID | 身份编码，需选身份 | 
| 场景E  | 人员ID  | 身份编号 |  合重   | 人员ID | 人员ID | 
| 场景F  | 人员ID  | 人员ID   |  -     |  人员ID | 人员ID |


## 调用链 

| 登录方式｜应用Principal｜服务Principal｜获取token｜人员id参数｜网关$ACCOUNT｜服务内省｜
|------|------|------|------|------|------|------|
| 身份编号｜身份编号｜人员ID｜身份编号｜身份编号：服务兼容｜身份转ID｜身份转ID|
| 身份编号｜身份编号｜身份编号｜身份编号｜身份编号｜透传｜透传|
| 身份编号｜人员ID｜人员ID｜身份编号暗示｜人员ID｜透传｜透传|
| 身份编号｜人员ID｜身份编号｜身份编号暗示｜不支持｜ID转身份｜ID转身份｜
|人员ID|身份编号｜人员ID｜身份编号｜身份编号：服务兼容｜身份转ID｜身份转ID｜
|人员ID|身份编号｜身份编号｜身份编号｜身份编号｜透传｜透传｜
|人员ID|人员ID｜人员ID｜人员ID｜人员ID｜透传｜透传｜
|人员ID|人员ID｜身份编号｜人员ID｜不支持｜默认身份｜默认身份｜ 



<table>
    <thead>
        <tr>
            <th>登录方式</th>
            <th>应用Principal</th>
            <th>服务Principal</th>
            <th>登录获取token</th>
            <th>用户参数</th>
            <th>网关$ACCOUNT</th>
            <th>服务内省</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan=4>身份编号</td>
            <td rowspan=2>身份编号</td>
            <td>人员ID</td>
            <td rowspan=2>身份编号</td>
            <td>身份编号：服务兼容</td>
            <td>身份转ID</td>
            <td>身份转ID</td>
        </tr>
        <tr>
            <td>身份编号</td>
            <td>透传</td>
            <td>透传</td>
            <td>身份编号</td>
        </tr>
        <tr>
            <td rowspan=2>人员ID</td>
            <td>人员ID</td>
            <td rowspan=2>身份编号暗示</td>
            <td>人员ID</td>
            <td>透传</td>
            <td>透传</td>
        </tr>
        <tr>
            <td>身份编号</td>
            <td>不支持</td>
            <td>ID转身份</td>
            <td>ID转身份</td>        
        </tr>
        <tr title="row-5">
            <td rowspan=4>人员ID</td>
            <td rowspan=2>身份编号</td>
            <td>人员ID</td>
            <td rowspan=2>身份编号：选身份</td>
            <td>身份编号：服务兼容</td>
            <td>身份转ID</td>
            <td>身份转ID</td>     
        </tr>
        <tr title="row-6">
            <td>身份编号</td>
            <td>身份编号</td>
            <td>透传</td>
            <td>透传</td>
        </tr>
        <tr title="row-7">
            <td rowspan=2>人员ID</td>
            <td>人员ID</td>
            <td rowspan=2>人员ID</td>
            <td>人员ID</td>
            <td>透传</td>
            <td>透传</td>
        </tr>
        <tr title="row-8">
            <td>身份编号</td>
            <td>不支持</td>
            <td>默认身份</td>
            <td>默认身份</td>        
        </tr>

    </tbody>
</table>

