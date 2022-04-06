# 0. Abstract
* 本文旨在描述科探云体系内，应用授权和产品授权的机制 

# 1. 格式

* 内容使用[JSON Web Token (JWT)](https://datatracker.ietf.org/doc/html/rfc7519)格式表示，其中body定如下：

```javascript 
{
  "aud": str(),      # 被授权应用的 client_id 或者 产品完整标识[1]，必选。
  "iss": str(),      # 颁发者（应用市场标识），可选。
  "exp": int(),      # License 到期时间，可选。
  "iat": int(),      # License 颁发时间
  "nonce": str(),    # 无意义字符串
  "ver": str(),      # License 格式版本号，用于 License 检查的向前兼容性 
  "tenant": str(),   # 被授权应用或产品所属的租户代码 
  "users": int(),    # 用户数 
  "...": str(),      # 其他应用自定义 Claim，比如 feature 列表、套餐信息等 
}
```

* [1] 产品完整标识：产品编码[:版本][@应用市场] 

# 2. 加密 
* 加密使用[JSON Web Signature (JWS)](https://datatracker.ietf.org/doc/html/rfc7515)，整体上继承OpenID的加密验证体系，其中：
  * OAuth Authority 使用颁发机构（如应用市场）的 OAuth，注意这和集群内 OpenID 体系的不同 
  * 仅支持非对称方式，非对称加密算法使用[OpenID Connect Discovery](https://openid.net/specs/openid-connect-discovery-1_0.html)提供的公钥
    * 该公钥可通过 [QService](QService) 离线部署 

# 3. 验证 
* 需按租户编码检查 
* [数据网关](https://github.com/infoplus/canvas-docs/wiki/Gateway)负责统一检查 client_id、tenant、exp 
* 各应用负责检查自定义 Claim 部分 
  * License数据可通过 [PreferenceAPI](PreferenceAPI) 获取 