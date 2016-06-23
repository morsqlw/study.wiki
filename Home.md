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