#微信第三方平台搭建

1.首先需要申请公众号第三方平台，会获得一下几个关键参数
1.1 第三方平台APPID和APPSECRET

1.2 授权登录相关
登录授权的发起页域名
授权测试公众号列表
授权事件接收URL

1.3 授权后代替公众号实现业务
公众号消息校验Token
公众号消息加解密Key
公众号消息与事件接收URL
网页开发域名


2.申请完第三平台后，微信服务器根据你填写授权事件接收URL推送ticket，格式如下，要缓存好ComponentVerifyTicket

```xml
<xml>
<AppId> </AppId>
<CreateTime>1413192605 </CreateTime>
<InfoType> </InfoType>
<ComponentVerifyTicket> </ComponentVerifyTicket>
</xml>

2、获取第三方平台component_access_token,这个参数以后会经常用到，需要进行缓存 post数据如下
http请求方式: POST（请使用https协议） 
https://api.weixin.qq.com/cgi-bin/component/api_component_token

POST数据示例:
```json
{
"component_appid":"appid_value" ,
"component_appsecret": "appsecret_value", 
"component_verify_ticket": "ticket_value" 
}

返回结果

```json
{
"component_access_token":"61W3mEpU66027wgNZ_MhGHNQDHnFATkDa9-2llqrMBjUwxRSNPbVsMmyD-yq8wZETSoE5NQgecigDrSHkPtIYA", 
"expires_in":7200
}

3、获取预授权码pre_auth_code
http请求方式: POST（请使用https协议）

https://api.weixin.qq.com/cgi-bin/component/api_create_preauthcode?component_access_token=xxx
POST数据示例:

```json
{
"component_appid":"appid_value" 
}

返回结果示例

```json
{
"pre_auth_code":"Cx_Dk6qiBE0Dmx4EmlT3oRfArPvwSQ-oa3NL_fwHM7VI08r52wazoZX2Rhpz1dEw",
"expires_in":600
}

4 构建授权链接，该网址中第三方平台方需要提供第三方平台方appid、预授权码和回调URI，点击改链接后，微信服务器会回调你填写的URL,格式如下 your_own_redirect_uri?auth_code=xxxxxxx
https://mp.weixin.qq.com/cgi-bin/componentloginpage?component_appid=xxxx&pre_auth_code=xxxxx&redirect_uri=xxxx

5、使用授权码换取公众号的接口调用凭据和授权信息
https://api.weixin.qq.com/cgi-bin/component/api_query_auth?component_access_token=xxxx
POST数据示例:
```json
{
"component_appid":"appid_value" ,
"authorization_code": "auth_code_value"
}


返回结果示例

```json
{ 
"authorization_info": {
"authorizer_appid": "wxf8b4f85f3a794e77", 
"authorizer_access_token": "QXjUqNqfYVH0yBE1iI_7vuN_9gQbpjfK7hYwJ3P7xOa88a89-Aga5x1NMYJyB8G2yKt1KCl0nPC3W9GJzw0Zzq_dBxc8pxIGUNi_bFes0qM", 
"expires_in": 7200, 
"authorizer_refresh_token": "dTo-YCXPL4llX-u1W1pPpnp8Hgm4wpJtlR6iV0doKdY", 
"func_info": [
{
"funcscope_category": {
"id": 1
}
}, 
{
"funcscope_category": {
"id": 2
}
}, 
{
"funcscope_category": {
"id": 3
}
}
]
}


6、获取（刷新）授权公众号的接口调用凭据（令牌）
http请求方式: POST（请使用https协议）
https:// api.weixin.qq.com /cgi-bin/component/api_authorizer_token?component_access_token=xxxxx
POST数据示例:

```json
{
"component_appid":"appid_value",
"authorizer_appid":"auth_appid_value",
"authorizer_refresh_token":"refresh_token_value",
}

返回结果示例

```json
{
"authorizer_access_token": "aaUl5s6kAByLwgV0BhXNuIFFUqfrR8vTATsoSHukcIGqJgrc4KmMJ-JlKoC_-NKCLBvuU1cWPv4vDcLN8Z0pn5I45mpATruU0b51hzeT1f8", 
"expires_in": 7200, 
"authorizer_refresh_token": "BstnRqgTJBXb9N2aJq6L5hzfJwP406tpfahQeLNxX0w"
}