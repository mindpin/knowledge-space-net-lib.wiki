问题正文指问题JSON表达方式中的content部分。<br/>
在服务端，这部分内容由：
```ruby
question.make_content
```
生成。

### 具体格式说明

一个问题的正文部分可能会包含：代码段，图片，普通文字段落。<br/>
将来可能包括：音频，录音控件，视频等其他媒体类型内容。

一个典型的content可以表示如下：
```javascript
[
  {
    type: 'code',
    data: {
      lang: <lang>,
      content: <formatted_code_content>
    }
  },
  // 代码段

  {
    type: 'text',
    data: {
      content: <plain_text>
    }
  },
  // 文本

  {
    type: 'image'
    data: {
      url: <image_url>
    }
  },
  // 图片

  {
    type: '...'
    data: ...
  }
  // 将来扩充的其他类型内容
]
```

#### 代码段
```javascript
{
  type: 'code',
  data: {
    lang: <lang>,
    content: <formatted_code_content>
  }
}
```

**<lang>** 是代码段对应的语言，例如 ruby, javascript, python 等 (小写)
**<formatted_code_content>** 是一个代码段经过[[代码段格式化脚本]]处理过后生成的结构化信息，用于在Android客户端中被[[RichCodeTextView]]解析以生成代码高亮文本区块。

#### 文本
```javascript
{
  type: 'text',
  data: {
    content: <plain_text>
  }
}
```

**<plain_text>** 是普通正文文本。没有任何特殊处理。保留换行符 \n

#### 图片
```javascript
{
  type: 'image'
  data: {
    url: <image_url>
  }
}
```

**<image_url>** 是图片文件的url。