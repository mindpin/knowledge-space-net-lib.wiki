框架
=============
使用 ActiveAndroid ORM 框架。<br/>
该框架以 SQL脚本和版本号声明的形式提供了对 migrations 机制的支持。<br/>
API风格和ActiveRecord相对也比较接近。<br/>
具体可参考[[android app orm框架]]

该方案包含一个 migrate 文件创建脚本，以及对一套逻辑流程的支持。

migrations 创建脚本
======
ActiveAndroid 通过在 menifest.xml 中的[声明方法](https://github.com/mindpin/knowledge-space-net-lib/wiki/android-app-orm%E6%A1%86%E6%9E%B6#wiki-%E4%BA%94-%E6%98%AF%E5%90%A6%E6%9C%89%E6%AF%94%E8%BE%83%E4%BE%BF%E6%8D%B7%E7%9A%84migrate%E6%96%B9%E6%A1%88)

```
<meta-data android:name="AA_DB_VERSION" android:value="4" />
```

和SQL文件来支持 migrations.

为了便于多人开发，我们需要按照以下方式增加 migrate SQL 脚本。

- 使用时间戳，如20130307024753，而并非每次+1的数字来标识版本号：
  ```
  <meta-data android:name="AA_DB_VERSION" android:value="20130307024753" />
  ```
- 每次要增加新的 migrate SQL 文件时，通过 add_migrate 脚本来新增.
  该脚本修改 menifest.xml 并且向 /assets/migrations/ 增加新的文件，以时间戳为文件名：
  ```
  20130307024753.sql
  ```

  命令行输入为：
  ```
  add_migrate 'migrate SQL 脚本描述'
  ```

  文件内容为：
  ```sql
  /* migrate SQL 脚本描述 */
  -- TODO
  ```

  开发者就可以在 SQL 文件里编写 SQL


流程图
=====
实现的逻辑需覆盖以下的流程。（覆盖流程指的是分支中的所有逻辑都能跑到，如检查数据库，检查 migrations，错误处理，并不是指重新用ORM框架去实现分支中的每个节点。）

![流程图](http://esharedev.oss-cn-hangzhou.aliyuncs.com/file/android%20%E5%AE%A2%E6%88%B7%E7%AB%AF%E6%95%B0%E6%8D%AE%E5%BA%93%E8%BF%81%E7%A7%BB%E6%B5%81%E7%A8%8B.png)