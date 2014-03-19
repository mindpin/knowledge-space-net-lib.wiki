### 开发环境配置
1. 确保 openfire 源码开发环境正常走通，同时装上  Monitoring Service 插件.

1. build 目录下新建 build.properties , [查看 build.properties](https://gitcafe.com/arlyxiao/justforim/blob/master/openfire-related/build.properties) , 目的是运行 ant plugin 时，可以只 build 该插件.

1. build.xml 第 163 行，添加这三个包 httpcore.jar, httpclient.jar, json.jar , [查看 build.xml](https://gitcafe.com/arlyxiao/justforim/blob/master/openfire-related/build.xml) , 将这三个JAR包放到 源码 -> build -> lib -> dist 目录下. 这三个包可到 kraken 插件 lib 目录下获取. 目的是 MyAuthProvider 的 build 时需要这三个 jar 包.

### 开发步骤 ([chatlogs demo](https://gitcafe.com/arlyxiao/justforim/tree/master/chatlogs))
1. 按照该 demo　新建相应的目录结构.同时注意目录的大小写

1. plugin.xml 的 class 标签必须指定好正确路径.大小写要指定正确

1. web-custom.xml 用于指定好相应的 servlet class 名跟URL路径, 大小写要跟类名，路径名完全对应

1. 将该目录用 eclipse 设置为 use as source folder

1. 重点在于 ChatLogsServlet 的 doGet 方法实现了一个分页功能，并返回 jsonArray

1. 代码完成后，在源码的build目录下， 用命令行 ant plugin 生成 chatlogs.jar 包，会自动复制到 target->plugins 目录下.

1. 执行 Eclipse -> run 编译

1. 通过这个网址 http://localhost:9090/plugins/chatlogs/chat-logs.jsp 查看chatlogs后台管理 , 客户端通过 http://localhost:9090/plugins/chatlogs?user1=mindpin1@localhost&user2=mindpin2@localhost 查看 servlet http 链接

1. [android 客户端](https://gitcafe.com/arlyxiao/myim) 查看