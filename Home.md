Welcome to the study wiki!

2016/6/23

第一天用GitHub记录

ul下的li居中分布，可以用flex布局。

参考网址：[flex布局教程](http://www.ruanyifeng.com/blog/2015/07/flex-examples.html)

HTML：
`<div class="Grid">
  <div class="Grid-cell">...</div>
  <div class="Grid-cell">...</div>
  <div class="Grid-cell">...</div>
</div>`

CSS：
`.Grid {`
  `display: flex;`
`}`
`.Grid-cell {`
  `flex: 1; //N个div水平平均分布`
`}`


6.24


IE浏览器问题

在IE9以下 header标签识别不出来
如果<DOCTYPE>标签前面有内容在IE中页面也会出现问题

垃圾收集方案

1、标记清除

从进入环境开始标记，再到出环境。然后删除变量，清空内存

2、引用计数

IE9以下中有些不是原生BOM+DOM，而是用的C++中的COM组件对象模型，COM对象垃圾收集机制用的是引用技术策略，所以IE中纪实JS引擎用标记清除，但JS访问的COM依然用引用计数策略，即会引起循环引用的问题。为了避免循环引用，最好是手动断开原生JS对象和DOM元素之间的联系。如 `myObject.element = null;` <br> `element.someObject = null;`