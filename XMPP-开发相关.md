### 服务器端
* 目前采用  [ejabberd](http://www.ejabberd.im/) , 该软件基于 erlang


* 其它可采用的目前比较流行的还有 [openfire](http://www.igniterealtime.org/projects/openfire/) (基于 java), 
一开始试用的是 openfire, 但由于在电脑上配置时出了一些问题，考虑到时间有限情况，没有继续解决，进而转向 ejabberd .


* 其它的 [更多服务器软件](http://xmpp.org/xmpp-software/servers/)


**ejabberd 安装**


* Mac 直接下载安装包时有些配置上问题没有解决，采用 brew install ejabberd 直接安装则是正常可以使用，默认安装到 usr/local/Cellar/ejabberd/ 目录
* linux/windows 尚未有时间实践具体的安装，需要查看相关文档，再尝试


**ejabberd 相关命令**


到安装目录下进入 sbin 目录，mac 下的路径是 /usr/local/Cellar/ejabberd/2.1.13/sbin


* ejabberdctl start 启动该服务
* ejabberdctl stop 停止服务
* ejabberdctl register root localhost password 注册一个新用户, root 替换注册的用户名， password 替换成相应的密码
* ejabberd.cfg (mac 下的目录 /usr/local/etc/ejabberd/ejabberd.cfg) 需要到该文件下设置一个超级用户, 找到有 acl, admin 字眼的地方，加入相关的用户名

启动成功后访问 [ejabbered 管理界面](http://localhost:5280/admin)


这是 [ubuntu](https://www.digitalocean.com/community/articles/how-to-install-ejabberd-xmpp-server-on-ubuntu) 下的安装，可以参考 


###  客户端
目前我已经完成一小部分基础性的功能，具体代码 [gitcafe 下载地址](https://gitcafe.com/arlyxiao/myim)


### Android 开发
目前采用 asmack 来进行相关的 XMPP 管理操作


* 先下载 [asmack](http://www.igniterealtime.org/downloads/index.jsp) , 引入其中的 jar 包
* [asmack API 文档](http://www.igniterealtime.org/builds/smack/docs/latest/documentation/)


### 如何测试, 结合已经实现好的 android 客户端
1. 用 ejabberdctl register 注册至少两个用户
1. mac 下安装 adium/pidgin, 由于Mac下使用 adium 较为简单，所以我直接 adium,  pidgin 应该也是类似，安装这个的主要目的在于，用一个账号登录桌面客户端软件，另一个账号则用于 android 客户端，两个账号互发消息进行测试
1. android 上的 "连接服务器" 按钮，可以在 web 管理界面看到状态是连接状态
1. "断开服务器" 在WEB管理界面会看到状态已经不在线
1. "输入内容" 发送，桌面客户端会收到相应的消息，桌面客户端也能发送消息到 android 客户端


### 还没完成的
* ejabbered 目前还是采用命令行方式添加用户，还没实践跟数据库的结合，比如把用户存到 mysql
* web/rails 客户端还没有做
* android 客户端只是很基础的一些小功能，很多细节尚未完成

### Kaid 补充信息

[ejabberd - Installation and Operation Guide - 数据库相关](http://www.process-one.net/docs/ejabberd/guide_en.html#database)


### 使用
1. 访问 [ejabbered 管理界面](http://localhost:5280/admin) , 如果是用IP形式来访问，用户名要用 username@localhost 形式
1. 注册两个账号，一个超级管理员，一个普通用户，目的是用于互发信息，同时超级管理员可以管理  web 界面
1. 使用 mac 下 adium  登录测试是否能连接上本地配置好的服务器
1. 下载 android 代码，修改 host 信息