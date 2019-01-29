<a name='assembly'></a>
# XduUIA

## Contents

- [Ids](#T-XduUIA-Ids 'XduUIA.Ids')
  - [#ctor(id,password,redirectUri)](#M-XduUIA-Ids-#ctor-System-String,System-String,System-String- 'XduUIA.Ids.#ctor(System.String,System.String,System.String)')
  - [_baseUri](#F-XduUIA-Ids-_baseUri 'XduUIA.Ids._baseUri')
  - [Id](#P-XduUIA-Ids-Id 'XduUIA.Ids.Id')
  - [Password](#P-XduUIA-Ids-Password 'XduUIA.Ids.Password')
  - [RedirectUri](#P-XduUIA-Ids-RedirectUri 'XduUIA.Ids.RedirectUri')
  - [CheckUri(uri)](#M-XduUIA-Ids-CheckUri-System-String- 'XduUIA.Ids.CheckUri(System.String)')
  - [GetTimestamp()](#M-XduUIA-Ids-GetTimestamp 'XduUIA.Ids.GetTimestamp')
  - [Login(verificationImage,verificationCode)](#M-XduUIA-Ids-Login-System-Drawing-Image@,System-String- 'XduUIA.Ids.Login(System.Drawing.Image@,System.String)')
- [XduApp](#T-XduUIA-XduApp 'XduUIA.XduApp')
  - [#ctor(id,password)](#M-XduUIA-XduApp-#ctor-System-String,System-String- 'XduUIA.XduApp.#ctor(System.String,System.String)')
  - [AppKey](#F-XduUIA-XduApp-AppKey 'XduUIA.XduApp.AppKey')
  - [SchoolId](#F-XduUIA-XduApp-SchoolId 'XduUIA.XduApp.SchoolId')
  - [Id](#P-XduUIA-XduApp-Id 'XduUIA.XduApp.Id')
  - [Password](#P-XduUIA-XduApp-Password 'XduUIA.XduApp.Password')
  - [Token](#P-XduUIA-XduApp-Token 'XduUIA.XduApp.Token')
  - [UserId](#P-XduUIA-XduApp-UserId 'XduUIA.XduApp.UserId')
  - [Uuid](#P-XduUIA-XduApp-Uuid 'XduUIA.XduApp.Uuid')
  - [BuildQuery(param,specificSchool,acceptSecure)](#M-XduUIA-XduApp-BuildQuery-Newtonsoft-Json-Linq-JObject,System-Boolean,System-Boolean- 'XduUIA.XduApp.BuildQuery(Newtonsoft.Json.Linq.JObject,System.Boolean,System.Boolean)')
  - [GetSign(param)](#M-XduUIA-XduApp-GetSign-Newtonsoft-Json-Linq-JObject- 'XduUIA.XduApp.GetSign(Newtonsoft.Json.Linq.JObject)')
  - [GetTimestamp()](#M-XduUIA-XduApp-GetTimestamp 'XduUIA.XduApp.GetTimestamp')
  - [GetUuid()](#M-XduUIA-XduApp-GetUuid 'XduUIA.XduApp.GetUuid')
  - [JsonToQuery(param)](#M-XduUIA-XduApp-JsonToQuery-Newtonsoft-Json-Linq-JObject- 'XduUIA.XduApp.JsonToQuery(Newtonsoft.Json.Linq.JObject)')
  - [Login()](#M-XduUIA-XduApp-Login 'XduUIA.XduApp.Login')
  - [Md5Encrypt32(input)](#M-XduUIA-XduApp-Md5Encrypt32-System-String- 'XduUIA.XduApp.Md5Encrypt32(System.String)')

<a name='T-XduUIA-Ids'></a>
## Ids `type`

##### Namespace

XduUIA

##### Summary

提供登录统一身份认证系统通用方法的类。

<a name='M-XduUIA-Ids-#ctor-System-String,System-String,System-String-'></a>
### #ctor(id,password,redirectUri) `constructor`

##### Summary

使用指定的登录信息初始化 [Ids](#T-XduUIA-Ids 'XduUIA.Ids') 类。

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| id | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | 用于登录的学号。 |
| password | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | 用于登录的密码。 |
| redirectUri | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | 回调地址。接受原始 URI 或编码后的 URI。 |

<a name='F-XduUIA-Ids-_baseUri'></a>
### _baseUri `constants`

##### Summary

统一身份认证系统基础 URI。

<a name='P-XduUIA-Ids-Id'></a>
### Id `property`

##### Summary

获取或设置用于登录的学号。

<a name='P-XduUIA-Ids-Password'></a>
### Password `property`

##### Summary

获取或设置用于登录的密码。

<a name='P-XduUIA-Ids-RedirectUri'></a>
### RedirectUri `property`

##### Summary

获取或设置回调地址。接受原始 URI 或编码后的 URI。

<a name='M-XduUIA-Ids-CheckUri-System-String-'></a>
### CheckUri(uri) `method`

##### Summary

检查指定的 URI 是否合法。

##### Returns

指示 URI 是否合法。

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| uri | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | 要检查的 URI。 |

<a name='M-XduUIA-Ids-GetTimestamp'></a>
### GetTimestamp() `method`

##### Summary

获取表示当前时间的 Unix 时间戳。

##### Returns

表示 Unix 时间戳的字符串。

##### Parameters

This method has no parameters.

<a name='M-XduUIA-Ids-Login-System-Drawing-Image@,System-String-'></a>
### Login(verificationImage,verificationCode) `method`

##### Summary

使用设置的学号和密码进行统一身份认证系统登录。如果提供验证码，则一并使用。

返回包含 Cookies 等信息的 [HttpClient](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.Http.HttpClient 'System.Net.Http.HttpClient') 类。

##### Returns

包含 Cookies 等信息的 [HttpClient](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.Http.HttpClient 'System.Net.Http.HttpClient') 类。

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| verificationImage | [System.Drawing.Image@](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Drawing.Image@ 'System.Drawing.Image@') | 当此方法返回时，如果登录成功，则为 `null`；
如果登录需要验证码，则为表示验证码图像的 [Image](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Drawing.Image 'System.Drawing.Image') 类。 |
| verificationCode | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | 登录时使用的验证码。如果参数为空，则登录时不使用验证码。 |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.FormatException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.FormatException 'System.FormatException') | 登录信息格式不正确。 |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | 密码不能为空。 |
| [System.Exception](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Exception 'System.Exception') | 登录失败。 |

<a name='T-XduUIA-XduApp'></a>
## XduApp `type`

##### Namespace

XduUIA

##### Summary

提供登录 i 西电通用方法的类。

<a name='M-XduUIA-XduApp-#ctor-System-String,System-String-'></a>
### #ctor(id,password) `constructor`

##### Summary

使用指定的登录信息初始化 [XduApp](#T-XduUIA-XduApp 'XduUIA.XduApp') 类。

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| id | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | 用于登录的学号。 |
| password | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | 用于登录的密码。 |

<a name='F-XduUIA-XduApp-AppKey'></a>
### AppKey `constants`

##### Summary

获取应用密钥。

<a name='F-XduUIA-XduApp-SchoolId'></a>
### SchoolId `constants`

##### Summary

获取学校 ID。

<a name='P-XduUIA-XduApp-Id'></a>
### Id `property`

##### Summary

获取或设置用于登录的学号。

<a name='P-XduUIA-XduApp-Password'></a>
### Password `property`

##### Summary

获取或设置用于登录的密码。

<a name='P-XduUIA-XduApp-Token'></a>
### Token `property`

##### Summary

获取本次登录会话 Token。

<a name='P-XduUIA-XduApp-UserId'></a>
### UserId `property`

##### Summary

获取已登录用户的 userId。

<a name='P-XduUIA-XduApp-Uuid'></a>
### Uuid `property`

##### Summary

获取 i 西电所有请求所需的 Uuid。

<a name='M-XduUIA-XduApp-BuildQuery-Newtonsoft-Json-Linq-JObject,System-Boolean,System-Boolean-'></a>
### BuildQuery(param,specificSchool,acceptSecure) `method`

##### Summary

构造请求参数。

##### Returns

构造的请求参数字符串。

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| param | [Newtonsoft.Json.Linq.JObject](#T-Newtonsoft-Json-Linq-JObject 'Newtonsoft.Json.Linq.JObject') | 请求参数中的 param 对象。 |
| specificSchool | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | 是否在请求参数中加入 schoolId。 |
| acceptSecure | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | 是否对请求参数中 param 对象进行加密。 |

<a name='M-XduUIA-XduApp-GetSign-Newtonsoft-Json-Linq-JObject-'></a>
### GetSign(param) `method`

##### Summary

生成在 i 西电所有请求所需的签名。

##### Returns

表示签名的字符串。

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| param | [Newtonsoft.Json.Linq.JObject](#T-Newtonsoft-Json-Linq-JObject 'Newtonsoft.Json.Linq.JObject') | 要签名的 param 对象。 |

<a name='M-XduUIA-XduApp-GetTimestamp'></a>
### GetTimestamp() `method`

##### Summary

获取表示当前时间的 Unix 时间戳。

##### Returns

表示 Unix 时间戳的长整型。

##### Parameters

This method has no parameters.

<a name='M-XduUIA-XduApp-GetUuid'></a>
### GetUuid() `method`

##### Summary

生成用于 i 西电的随机 Uuid。

##### Returns

表示 Uuid 的字符串。

##### Parameters

This method has no parameters.

<a name='M-XduUIA-XduApp-JsonToQuery-Newtonsoft-Json-Linq-JObject-'></a>
### JsonToQuery(param) `method`

##### Summary

转换 [JObject](#T-Newtonsoft-Json-Linq-JObject 'Newtonsoft.Json.Linq.JObject') 对象为 GET 请求参数字符串。不进行 URL 编码。

##### Returns

GET 请求参数字符串。

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| param | [Newtonsoft.Json.Linq.JObject](#T-Newtonsoft-Json-Linq-JObject 'Newtonsoft.Json.Linq.JObject') | 要转换的 [JObject](#T-Newtonsoft-Json-Linq-JObject 'Newtonsoft.Json.Linq.JObject') 对象 |

<a name='M-XduUIA-XduApp-Login'></a>
### Login() `method`

##### Summary

使用设置的学号和密码进行 i 西电系统登录。如果提供验证码，则一并使用。

返回包含 Cookies 等信息的 [HttpClient](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.Http.HttpClient 'System.Net.Http.HttpClient') 类。

##### Returns

包含 Cookies 等信息的 [HttpClient](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.Http.HttpClient 'System.Net.Http.HttpClient') 类。

##### Parameters

This method has no parameters.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.FormatException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.FormatException 'System.FormatException') | 登录信息格式不正确。 |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | 密码不能为空。 |
| [System.Exception](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Exception 'System.Exception') | 登录失败。 |

<a name='M-XduUIA-XduApp-Md5Encrypt32-System-String-'></a>
### Md5Encrypt32(input) `method`

##### Summary

生成 32 位大写 MD5。

##### Returns

MD5 字符串。

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| input | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | 要加密的内容。 |
