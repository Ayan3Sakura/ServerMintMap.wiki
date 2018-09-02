# Welcome to the ServerMintMap wiki!  
# 用户接口：
## 1.验证登录接口
/user/validate.do post 开放get，方便调试
### request
phone，code，apicode  
获取API验证码，获取前台验证码，比较。
### response
1.success
 
| 项目 | 值 |
| ------ | ------ |
| status | 0 |
| msg | 验证成功 |
| data | 用户数据 |

查数据库:有——不添加，传给前台数据data||无——添加纪录。  

2.fail    
 
| 项目 | 值 |
| ------ | ------ |
| status | 1 |
| msg | 验证码错误 |

传前台status&msg。
## 2.用户信息修改接口
/user/updateinfo.do post 开放get，方便调试
### request
前台传递User对象，接收——解析——修改数据库。
### response
1.success   
 
| 项目 | 值 |
| ------ | ------ |
| status | 0 |
| msg | 修改成功 |
 
2.fail  
 
| 项目 | 值 |
| ------ | ------ |
| status | 1 |
| msg | 修改失败 |

服务器可能有问题。
## 2.添加游记接口
/user/inserttravel.do post 开放get，方便调试
### request
前台传递Travel&Subtravel对象，接收——解析——添加进数据库。
### response
1.success   
 
| 项目 | 值 |
| ------ | ------ |
| status | 0 |
| msg | 添加成功 |
 
2.fail  
 
| 项目 | 值 |
| ------ | ------ |
| status | 1 |
| msg | 添加失败 |

服务器可能有问题。
## 4.游记权限修改接口
/user/updatepublic.do post 开放get，方便调试
### request
前台传递Travel对象，接收——修改数据库。
### response
1.success   
 
| 项目 | 值 |
| ------ | ------ |
| status | 0 |
| msg | 修改成功 |
 
2.fail  
 
| 项目 | 值 |
| ------ | ------ |
| status | 1 |
| msg | 修改失败 |

服务器可能有问题。
## 5.添加收藏接口
/user/updateinfo.do post 开放get，方便调试
### request
前台传递Favour对象，接收并解析——添加数据库。
### response
1.success   
 
| 项目 | 值 |
| ------ | ------ |
| status | 0 |
| msg | 添加成功 |
 
2.fail  
 
| 项目 | 值 |
| ------ | ------ |
| status | 1 |
| msg | 添加失败 |

服务器可能有问题。