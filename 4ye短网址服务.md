### 服务

4ye.me 以如下形式提供短网址服务

对于任意URL地址，在 4ye.me 中都可通过一个短网址来进行重定向，短网址形如：
```
s.4ye.me/xxxxxx 
```
xxxxxx 代表 6个英文大小写字母或数字。<br/>
取值范围为
```
ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789
```
共 26 + 26 + 10 = 62 个字符<br/>
（可以直接照搬原来的全局 randstr 方法来生成这个字符串）

### 实现方法
实现一个短网址类 ShortUrl，使用方法如下：
```ruby
su = ShortUrl.parse(url)
su.short_url # 短网址
su.long_url # 长网址
```

