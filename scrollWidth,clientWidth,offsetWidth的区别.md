说明：


 scrollWidth:对象的实际内容的宽度，不包含边线宽度，会随着对象中内容超过可视区后而变大。
 clientWidth：对象内容的可视区的宽度，不包含滚动条等边线，会随着对象显示大小的变化而变化
 offsetWidth:对象整体的实际宽度，包括滚动条等边线，会随着对象显示大小的变化而变化

以页面中放一个textarea元素作为demo，采用默认宽高显示

情况1：

元素内无内容或内容不超过可视区，此时滚动条也未出现的情况下。
scrollWidth（对象的实际内容宽度）=clientWidth（对象内容的可视区的宽度），两者都可看做是可视区的宽度。
offsetWidth为元素的实际宽度。也就是offsetWidth=可视区的宽度+滚动条的宽度。

情况2：

元素的内容超过可视区，滚动条出现和可用的情况下。
offsetWidth是元素的实际宽度
clientWidth是内容可视区的宽度
scrollWidth是实际内容的宽度
此时scrollWidth>clientWidth

