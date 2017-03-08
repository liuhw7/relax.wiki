
1、获取验证码

    接口名称:/login/getCode
    协议: GET
    参数: phone //手机号  必填
    返回: {"code":0,"message":"成功"}
***

2、登录

    接口名称:/login
    协议: POST
    参数：
     phone                //手机号            必填
     code                 //短信验证码        必填
     registrationId       //设备推送Id        不必填
    返回: userInfo,token
***

3、获取标签列表

    接口名称:/label/getLabelListInfo
    协议:GET
    参数:无
    返回:
    {
     "labelName":"标签名称","labelId":"标签Id"       
    }

4、获取社团列表信息
  
    接口名称:/club/getClubListInfo
    协议:GET
    参数:无
    返回:
    {
     "clubId":社团Id,//int 
     "labelId":"社团名称",//String
     "about":"关于社团介绍",//String
     "exp":社团经验,//int
     "total":社团人数//int     
    }

5、保存新手引导页登录信息

    接口名称:/user/addLoginUserInfo
    协议:POST
    参数:
     userInfo 对应实体字段          不必填
     label list数组(labelId)       不必填
     club lsit数组(clubId)         不必填
     token                         必填
    返回: {"code":0,"message":"成功"}

    






    