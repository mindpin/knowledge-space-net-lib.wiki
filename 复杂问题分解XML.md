## 要描述的复杂问题如下图
![](http://esharedev.oss-cn-hangzhou.aliyuncs.com/file/%E5%A4%8D%E6%9D%82%E9%97%AE%E9%A2%98%E5%88%86%E8%A7%A3XML.png)

## 对应的xml 结构如下
```
<root>
  <go id="1" next_id="2">
    <name>xxx</name>
    <desc>xxx</desc>
    <subs>
      <sub>
        <go id="4" next_id="5">
          <name>xxx</name>
          <desc>xxx</desc>
        </go>
        <go id="5" prev_id="4">
          <name>xxx</name>
          <desc>xxx</desc>
        </go>
      </sub>
      <sub>
        <go id="6" next_id="7">
          <name>xxx</name>
          <desc>xxx</desc>
        </go>
        <go id="7" prev_id="6">
          <name>xxx</name>
          <desc>xxx</desc>
        </go>
      </sub>
    </subs>
  </go>
  <go id="2" prev_id="1" next_id="3">
    <name>xxx</name>
    <desc>xxx</desc>
  </go>
  <go id="3" prev_id="2">
    <name>xxx</name>
    <desc>xxx</desc>
  </go>
</root>
```