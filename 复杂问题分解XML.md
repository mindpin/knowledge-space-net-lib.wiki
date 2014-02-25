## 要描述的复杂问题如下图
![](http://esharedev.oss-cn-hangzhou.aliyuncs.com/file/%E5%A4%8D%E6%9D%82%E9%97%AE%E9%A2%98%E5%88%86%E8%A7%A3XML.png)

## 对应的xml 结构如下
```xml
<goal
  xmlns="http://www.mindpin.com/goal"
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://www.mindpin.com/goal goal.xsd"
>
  <id>0</id>
  <name>xxx</name>
  <desc>xxx</desc>
  <solutions>
    <solution>
      <goal>
        <id>1</id>
        <next_id>2</next_id>
        <name>xxx</name>
        <desc>xxx</desc>
      </goal>
      <goal>
        <id>2</id>
        <prev_id>1</prev_id>
        <next_id>3</next_id>
        <name>xxx</name>
        <desc>xxx</desc>
      </goal>
      <goal>
        <id>3</id>
        <prev_id>2</prev_id>
        <name>xxx</name>
        <desc>xxx</desc>
      </goal>
    </solution>
    <solution>
      <goal>
        <id>4</id>
        <next_id>5</next_id>
        <name>xxx</name>
        <desc>xxx</desc>
        <solutions>
          <solution>
            <goal>
              <id>7</id>
              <next_id>8</next_id>
              <name>xxx</name>
              <desc>xxx</desc>
            </goal>
            <goal>
              <id>8</id>
              <prev_id>7</prev_id>
              <name>xxx</name>
              <desc>xxx</desc>
            </goal>
          </solution>
            <goal>
              <id>9</id>
              <next_id>10</next_id>
              <name>xxx</name>
              <desc>xxx</desc>
            </goal>
            <goal>
              <id>10</id>
              <prev_id>9</prev_id>
              <name>xxx</name>
              <desc>xxx</desc>
            </goal>
          <solution>
          </solution>
        </solutions>
      </goal>
      <goal>
        <id>5</id>
        <prev_id>4</prev_id>
        <next_id>6</next_id>
        <name>xxx</name>
        <desc>xxx</desc>
      </goal>
      <goal>
        <id>6</id>
        <prev_id>5</prev_id>
        <name>xxx</name>
        <desc>xxx</desc>
      </goal>
    </solution>
  </solutions>
</goal>
```

## schema
```xml
<xs:schema 
  xmlns:xs="http://www.w3.org/2001/XMLSchema"
  targetNamespace="http://www.mindpin.com/goal"
  elementFormDefault="qualified">

  <xs:element name="root" type="roottype" />

  <xs:complexType name="roottype">
    <xs:sequence>
      <xs:element name="goal" minOccurs="0" maxOccurs="unbounded" type="goaltype"/>
    </xs:sequence>
  </xs:complexType>

  <xs:complexType name="goaltype">
    <xs:sequence>
      <xs:element name="id" type="xs:string"/>
      <xs:element name="prev_id" minOccurs="0" type="xs:string"/>
      <xs:element name="next_id" minOccurs="0" type="xs:string"/>
      <xs:element name="name" type="xs:string"/>
      <xs:element name="desc" type="xs:string"/>
      <xs:element name="subs" minOccurs="0" type="substype"/>
    </xs:sequence>
  </xs:complexType>

  <xs:complexType name="substype">
    <xs:sequence>
      <xs:element name="sub" maxOccurs="unbounded" type="subtype"/>
    </xs:sequence>
  </xs:complexType>

  <xs:complexType name="subtype">
    <xs:sequence>
      <xs:element name="goal" minOccurs="0" maxOccurs="unbounded" type="goaltype"/>
    </xs:sequence>
  </xs:complexType>

</xs:schema>
```