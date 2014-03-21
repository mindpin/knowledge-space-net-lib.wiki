### 环境配置
1. 确保 openfire 源码开发环境正常走通.

1. 源码目录 -> build -> build.properties, [查看 build.properties](https://gitcafe.com/arlyxiao/justforim/blob/master/openfire-related/build.properties) , 将 plugin 设置为 contactlist


### 开发步骤
1. 下载 [contactlist plugin 源码](https://gitcafe.com/arlyxiao/justforim/tree/master/contactlist)

1. 在 openfire 源码目录 -> build 目录下，命令行运行 ant plugin 后, Eclipse -> run

1. 浏览器 servlet url 格式: http://localhost:9090/plugins/contactlist?type=add&user=mindpin2&item_jid=mindpin1@localhost <br />
**type: 添加/删除 联系人, type值可以为 add/delete <br />**
**user: 当前客户端登录用户名 <br />**
**item_jid: username@host 格式 <br />**

1. 更新 [android 客户端](https://gitcafe.com/arlyxiao/myim)
