```ruby
class Goal
  has_meny :solutions
  belongs_to :solution
  
  @prev
  @next

  BEGIN = '::BEGIN'
  END = '::END'
end

class Solution
  has_many :goals
  belongs_to :goal
end
```

这样做的目的是能够直接通过 Goal ID 定位到一个 Goal
以及能够直接从 Solution ID 定位到一个 Solution

同时需要实现 goal.to_xml 以及 goal.to_json