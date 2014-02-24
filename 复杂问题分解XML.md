xml 结构如下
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