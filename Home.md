#微信第三方平台搭建

1.首先需要申请公众号第三方平台，如下图，需要一下几个关键参数
appid	               第三方应用的appid
appsecret	       第三方应用的appsecret
ticket 	               微信推送过来的ticket(ticket是每10分钟通过推送的方式发到第三方平台应用中填的“授权事件接收URL”上，
ticket每一个小时变化一次，长期监听并覆盖以前的就是了)
component_access_token 密钥
pre_auth_code	       获取用户授权用的code

2.申请完第三平台后，微信服务器会推送 ticket格式如下
> 
***

<xml>
<AppId> </AppId>
<CreateTime>1413192605 </CreateTime>
<InfoType> </InfoType>
<ComponentVerifyTicket> </ComponentVerifyTicket>
</xml>
