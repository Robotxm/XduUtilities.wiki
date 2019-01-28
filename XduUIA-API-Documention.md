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
  - [ContainsChinese(input)](#M-XduUIA-Ids-ContainsChinese-System-String- 'XduUIA.Ids.ContainsChinese(System.String)')
  - [GetTimestamp()](#M-XduUIA-Ids-GetTimestamp 'XduUIA.Ids.GetTimestamp')
  - [Login(verificationImage,client,verificationCode)](#M-XduUIA-Ids-Login-System-Drawing-Image,System-Net-Http-HttpClient,System-String- 'XduUIA.Ids.Login(System.Drawing.Image,System.Net.Http.HttpClient,System.String)')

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

返回 bool 指示 URI 是否合法。

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| uri | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | 要检查的 URI。 |

<a name='M-XduUIA-Ids-ContainsChinese-System-String-'></a>
### ContainsChinese(input) `method`

##### Summary

检查指定的字符串是否包含中文。

##### Returns

返回 bool 指示字符串是否包含中文。

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| input | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | 要检查的字符串。 |

<a name='M-XduUIA-Ids-GetTimestamp'></a>
### GetTimestamp() `method`

##### Summary

获取表示当前时间的 Unix 时间戳。

##### Returns

返回 `long` 表示 Unix 时间戳。

##### Parameters

This method has no parameters.

<a name='M-XduUIA-Ids-Login-System-Drawing-Image,System-Net-Http-HttpClient,System-String-'></a>
### Login(verificationImage,client,verificationCode) `method`

##### Summary

使用设置的学号和密码进行统一身份认证系统登录。如果提供验证码，则一并使用。

返回包含 Cookies 等信息的 HttpClient 类。

##### Returns

包含 Cookies 等信息的 HttpClient 类。

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| verificationImage | [System.Drawing.Image](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Drawing.Image 'System.Drawing.Image') | 当此方法返回时，如果登录成功，则为 `null`；如果登录需要验证码，则为表示验证码图像的 [Image](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Drawing.Image 'System.Drawing.Image') 类。 |
| client | [System.Net.Http.HttpClient](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.Http.HttpClient 'System.Net.Http.HttpClient') | 上一次登录返回的 `null` 类。如果参数为 `null` |
| verificationCode | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | 登录时使用的验证码。如果参数为空，则登录时不使用验证码。 |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.FormatException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.FormatException 'System.FormatException') | 登录信息格式不正确。 |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | 密码不能为空。 |
| [System.Exception](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Exception 'System.Exception') | 登录失败。 |
