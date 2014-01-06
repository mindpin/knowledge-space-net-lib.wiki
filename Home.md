这里是 esahre-android-preview 产品的 wiki 页面。

产品目前的中文名称是：四叶草知识手册。

## 产品用途

让用户通过做练习题和阅读的形式，进行预置课程的学习。记录跟踪自己的学习进度。

##  产品术语列表

请仔细阅读以下术语列表和说明，以便于需求描述，设计，开发，测试过程中的沟通不出现歧义。

- [知识网络](#knowledge_net)
- [知识单元](#knowledge_set)
  - [前置知识单元](#knowledge_set_parents)
  - [后续知识单元](#knowledge_set_children)
  - [起始知识单元](#knowledge_set_roots)
- [知识检查点](#knowledge_checkpoint)
- [知识节点](#knowledge_node)
- [[练习]]

<h3 id='knowledge_net'>知识网络</h3>
英文表示方法：**knowledge_net**

一个知识网络对应一个相对较为独立的知识领域。例如：JavaScript，英语。<br/>
一个知识网络对应的知识领域不一定覆盖了这个现实领域的全部内容。例如：英语这一现实领域，可能可以分解为，初级英语、高级英语、商务英语、计算机英语等多个知识领域。每个知识领域都可以以知识网络的形式来表示。<br/>
一个知识网络直接包含多个[知识单元](#knowledge_set)。

<h3 id='knowledge_set'>知识单元</h3>
英文表示方法：**knowledge_set**

知识单元直接隶属于知识网络，是[知识节点](#knowledge_node)的集合。<br/>
一般来说，一个知识单元包含4-8个知识节点，不宜过多，也不宜过少。<br/>
如果编排知识单元的过程中，出现知识节点过多或过少的问题，说明知识单元选取不合适。应当进行调整。<br/>
每个知识单元都可能拥有[前置知识单元](#knowledge_set_parents)和[后续知识单元](#knowledge_set_children)。
其中，没有前置知识单元的单元被称为[起始知识单元](#knowledge_set_roots)。

<h4 id='knowledge_set_roots'>前置知识单元</h4>
英文表示方法：**knowledge_set_parents**

<h4 id='knowledge_set_roots'>后续知识单元</h4>
英文表示方法：**knowledge_set_children**

对于一个知识单元而言，要学习其中包含的知识内容，则有一些内容是必须提前掌握的。例如：要学习JavaScript中的“运算符”，当然必须要先掌握“数字”“字符串”这些知识。<br/>
因此，对于一个知识单元A而言，可能存在另一个知识单元B，必须先掌握A，才能开始学习B，那么，我们就将A称为B的前置知识单元，同时，将B称为A的后续知识单元。<br/>
一个知识单元可能拥有多个前置知识单元，也有可能拥有多个后续知识单元。

<h4 id='knowledge_set_roots'>起始知识单元</h4>
英文表示方法：**knowledge_set_roots**

当一个知识单元没有前置知识单元，意味着在这个知识网络内，这个知识单元是从最开始就可以直接进行学习的。那么我们就将这样的知识单元称为起始知识单元。

<h3 id='knowledge_checkpoint'>知识检查点</h3>
英文表示方法：**knowledge_checkpoint**

知识检查点是一种特殊的知识单元，和其他知识单元一样，同样直接隶属于知识网络。其不同之处在于：<br/>
一，知识检查点不包含任何知识节点。
二，所有的[[单元关联路径]]都必须通过知识检查点。