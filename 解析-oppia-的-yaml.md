目的
====
把 oppia 的 yaml 数据解析到结构合理的 ruby class 中

1. 模型以及模型关系
```ruby
Exploration
  has_many State

State
  has_one  Content
  has_one  Widget

Widget
  has_many Handler

Handler
  has_many RuleSpec

RuleSpec
  has_one Exploration as :dest
```

2 各个模型上的方法
待完成


3 详细编码
待完成