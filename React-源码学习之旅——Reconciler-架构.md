# 2. Reconciler 架构
## 2.1 核心模块消费 JSX 的过程
当前已知的数据结构：React Element
React Element 如果作为核心模块操作的数据结构，存在的问题；
+ 无法表达节点之间的关系
+ 字段有限，不好扩展（比如：无法表达状态）

所以，需要一种新的数据结构，他的特点：
+ 介于 React Element 与 真实 UI 节点之间
+ 能够表达节点之间的关系
+ 方便扩展（不仅作为数据存储单元，也能作为工作单元）
这就是 `FiberNode`（虚拟 DOM 在 React 中的实现）

## 2.2 reconciler 的工作特点
对于同一个节点，比较其 React Element 与 fiberNode，生成子 fiberNode。并根据比较的结果生成不同标记（插入、删除、移动......），对应不同 **宿主环境 API** 的执行

## 2.3 JSX 消费的顺序
+ 如果有子节点，遍历子节点
+ 如果没有子节点，遍历兄弟节点
```tsx
<Card>
	<h3>你好</h3>
	<p>React</p>
</Card>
```
这是个递归的过程，存在递、归两个阶段
+ 递：对应 `beginWork`
+ 归：对应 `completeWork`