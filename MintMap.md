# Welcome to the ServerMintMap wiki!  
# 用户接口：
## 1.验证接口
/user/validate.do post 开放get，方便调试
### request
phone，code
### response
success{   
 
| 项目 | 值 |
| ------ | ------ |
| status | 0 |
| msg | 验证成功 |

}   
fail  
{  
 
| 项目 | 值 |
| ------ | ------ |
| status | 1 |
| msg | 验证码错误 |

}
## 2.登录/注册接口
/user/login.do post 开放get，方便调试
### request
username，phone
### response
success  
{  
 
| 项目 | 值 |
| ------ | ------ |
| status | 0 |
| msg | 登录成功 |


}  
fail  
{  
 
| 项目 | 值 |
| ------ | ------ |
| status | 1 |
| msg | 登陆失败 |

}