### 前提条件：
手头已经有一个部署好的web服务，web服务里已经有若干个原来已有的用户。<br/>
原来用户的密码是加密的，取不到原文。<br/>

### 要求：
部署一个openfire服务，该服务部署好之后，可以通过原来的web服务的已有用户名密码登录。<br/>
并且在web服务里注册新用户时，该新注册的用户也可以使用他的用户名和密码登录openfire。<br/>

### 整合WEB用户：
1. 下载 openfire 安装包，按照 [openfire how-to](https://github.com/mindpin/knowledge-space-net-lib/wiki/XMPP-%E5%BC%80%E5%8F%91%E7%9B%B8%E5%85%B3) 安装 openfire，并完成相应的数据库，用户密码等的初始化设置.

1. 安装路径一般会在 /usr/local/openfire 目录下，请确保文件权限，目的是自己开发的jar包可以读取其它目录下面的文件内容. 

1. 通过 openfire web 管理界面，将 服务器 -> 系统属性 下面的  provider.auth.className  属性值修改成  org.jivesoftware.openfire.auth.MyAuthProvider , 同时将 [json.jar](https://gitcafe.com/arlyxiao/justforim/blob/master/openfire-related/json.jar), [httpclient.jar](https://gitcafe.com/arlyxiao/justforim/blob/master/openfire-related/httpclient.jar), [httpcore.jar](https://gitcafe.com/arlyxiao/justforim/blob/master/openfire-related/httpcore.jar) 放在 /usr/local/openfire/lib 目录下，目的是 MyAuthProvider 的运行需要依赖这三个库, 也可从 openfire 源码的 kraken 插件的lib目录下获取.

1. 接下来有两种做法，一种 (按步骤 5, 6, 7进行) 是搭建好开发环境，修改 authenticate 方法，自己打包成jar, 另一种 (按 8 步骤) 是自己下载现成的 jar 包

1. 为了可以开发自己的 authenticate 方法，根据 [WEB整合 方案二部分](https://github.com/mindpin/knowledge-space-net-lib/wiki/XMPP-%E5%BC%80%E5%8F%91%E7%9B%B8%E5%85%B3) 搭建好相应的开发环境.

1. [下载 MyAuthProvider](https://gitcafe.com/arlyxiao/justforim/blob/master/openfire-related/MyAuthProvider.java) , 通过 [Eclipse 导出 jar](http://help.eclipse.org/indigo/index.jsp?topic=%2Forg.eclipse.jdt.doc.user%2Ftasks%2Ftasks-33.htm) , 在这里保存成 myauth.jar , 将该jar包复制到 /usr/local/openfire/lib 目录

1. [url xml 文件](https://gitcafe.com/arlyxiao/justforim/blob/master/openfire-related/web-auth-server-conf.xml) , 将该文件放到 /usr/local/openfire/conf ， 主要是用于存放 web server 的登录URL

1. 直接下载 [MyAuthProvider.jar](https://gitcafe.com/arlyxiao/justforim/blob/master/openfire-related/MyAuthProvider.jar) 放到 /usr/local/openfire/lib 下面， 同时下载 [url xml 文件](https://gitcafe.com/arlyxiao/justforim/blob/master/openfire-related/web-auth-server-conf.xml) , 将该文件放到 /usr/local/openfire/conf .

1. 关于 web-auth-server-conf.xml 文件, 有几个需要说明的: <br /><br />
**文件示例**<br />
```xml
<?xml version="1.0"?>
<config>
   <auth_url>http://4ye-evaluation.mindpin.com/account/sign_in</auth_url>
   <login_param>user[login]</login_param>
   <password_param>user[password]</password_param>
</config>
```
**文件名不可更改** <br />
**参数只有三个** <br />
**auth_url: 用于存放登录URL链接** <br />
**login_param: 登录表单的用户名 name 值** <br />
**password_param: 登录表单的密码 name 值** <br />



### 相关插件安装
1. 源码插件开发: [添加联系人](https://github.com/mindpin/knowledge-space-net-lib/wiki/%E6%B7%BB%E5%8A%A0%E8%81%94%E7%B3%BB%E4%BA%BA%E6%8F%92%E4%BB%B6-contactlist), 或者  [直接下载联系人 jar 包](https://gitcafe.com/arlyxiao/justforim/blob/master/openfire-related/contactlist.jar)


1. 源码插件开发: [聊天记录](https://github.com/mindpin/knowledge-space-net-lib/wiki/openfire-%E8%81%8A%E5%A4%A9%E6%8F%92%E4%BB%B6%E5%BC%80%E5%8F%91)，或者 [直接下载聊天记录 jar 包](https://gitcafe.com/arlyxiao/justforim/blob/master/openfire-related/chatlogs.jar), 需要特别注意的是该插件依赖于 [monitoring](http://www.igniterealtime.org/projects/openfire/plugins/monitoring.jar) 


### Android 客户端：

1. 更新 [gitcafe](https://gitcafe.com/arlyxiao/myim) 客户端代码

1. 找到 Constants 文件，修改 host 地址


### 其他要求：
所有的请求地址信息配置文件化，不要硬编码在java里。<br/>
自己编译的新class，打包到openfire的发布包里。部署的时候不要用openfire源码来部署。<br/>