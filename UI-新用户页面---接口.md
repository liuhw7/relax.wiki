
1、获取验证码

    接口名称:/login/getCode
    协议: GET
    参数: phone（手机号）
***

2、登录

    接口名称:/login
    协议: POST
    参数：phone 手机号，code 短信验证码，registrationId 设备推送Id
    返回: userInfo,token

3、获取标签列表

    接口名称:/label/getLabelListInfo
    协议:GET
    参数:无
    返回:
    {
     "labelName":"标签名称","labelId":"标签Id"       
    }


    
