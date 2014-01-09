问题正文指问题JSON表达方式中的content部分。<br/>
例如[[HTTP API]]中的：

```
url
  /knowledge_nets/:net_id/knowledge_nodes/:id/get_random_question
method
  get
params
  except_ids "id1,id2,id3"
response
  {
    :node_id => "node-31",
    :id      => question.id,
    :kind    => question.kind,
    :content => question.content, // <---- 特指这部分
    :choices => [
      "",
      "",
      "",
      ""
    ],
    :answer => question.answer
  }
```

在服务端，这部分内容由：
```ruby
question.make_content
```
生成。数据来源为服务端持久化存储中记录的问题数据。具体参考[[问题正文标准录入格式]]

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
content是一个数组，将不同类型的内容按照顺序依次排列下来。例如：
```
[图片, 图片, 代码段, 文字]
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

**lang** 是代码段对应的语言，例如 ruby, javascript, python 等 (小写)<br/>
**formatted_code_content** 是一个代码段经过[[代码段格式化脚本]]处理过后生成的结构化信息，用于在Android客户端中被[[RichCodeTextView]]解析以生成代码高亮文本区块。

#### 文本
```javascript
{
  type: 'text',
  data: {
    content: <plain_text>
  }
}
```

**plain_text** 是普通正文文本。没有任何特殊处理。保留换行符 \n

#### 图片
```javascript
{
  type: 'image'
  data: {
    url: <image_url>
  }
}
```

**image_url** 是图片文件的url。