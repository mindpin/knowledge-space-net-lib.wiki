```
请求类型 PUT
请求地址
请求参数：
  具体说明见下文
```

### 请求参数说明
```
  rnd: 随机生成的字符串，response时需传回。前端用来校验操作顺序。
  action: 针对文档的操作类型
  params: JSON 字符串，包含了操作的一些参数
```

在服务端实现该HTTP API之前，需要先实现：[[goal 的数据库存储方法]]

#### action: 增加 solution
在指定的goal上增加一个solution
```
  action: add_solution
  params: {
    goal_id: goal ID
    new_solution_id: 新增的 solution ID
  }
```

### action: 移除 solution
在指定的goal上移除