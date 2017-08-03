1. 对一个页面，统一风格的背景很重要

   background-color:#ffffff;/*最外层应该统一背景色*/
   
   background-image:URL('back.jpg');/*然后中间部分应该设置背景图，或者整个网页背景设置一张背景图*/
 
   background-repeat：repeat-x;/*背景图可以选择水平平铺*/
 
   background-repeat:no-repeat;/*或者不平铺*/

   background-position:right top;/*可以在右上角显示背景*/

2. 对于文本和字体，主要考虑文本颜色、字体和文字大小
   
   color:red;/*字体颜色是red*/

   font-family:"微软雅黑";/*字体类型*/

   font-size:12px;/*字体大小*/

   font-size:1.5em;/*字体大小可以采用em，更加直观，因为1em表示当前字体的大小，那1.5em就是当前大小的1.5倍*/

3. 网页元素的尺寸大小问题
   
    width:100%;/*可以设置为占用父元素内容的比例*/
 
    height:120px;/*也可以设置绝对值*/

    line-height:120px;/*指的是元素内部一行文字的高度，注意如果heigh和line-height相等，说明元素高度正好是一行文字的高度，所以显示效

果就是文字上下方向居中显示*/

4. 关于对齐，注意margin:auto;只要在元素有宽高的情况下才会实现居中效果哦，当然了元素必须是块级元素
  
    text-align:center;/*元素内部文字对齐方向*/

    text-align:justify;/*元素内部文字每一行宽度相等，且每行左右两边均对齐*/

    margin:auto;/*可实现居中，注意设置宽高哦，不然宽度是100%，居中就没有什么意义啦*/

5. 边距，需要注意的是元素的边距就是占用元素空间的，因此一个元素占用宽度实际上是元素宽度width加上内边距的左右宽度之后再加上外边距的左右

 宽度,高度同理。

    margin:1px 2px 3px 4px;/*外边距 上右下左*/
 
    padding:1px;/*内边距*/

6. 关于浮动

    float:left;
 
    float:right;

    clear:both;/*清除浮动*/

7. 关于超链接

    a:link {color:#000;}/*未访问链接*/

    a:visited {color:#000;}/*已访问链接*/

    a:hover {color:#00f;}/*鼠标移动到链接上*/

    a:active{color:#00f;}/*鼠标点击时*/
 
    a{ text-decoration:none;}/*去掉自带的下划线的方法*/

8. 关于列表，可以自定义自带的列表左侧图标
  
     list-style-image:url('list_logo.gif');/*自定义列表的图表*/

9. 关于表格，常用定义如下，先使边框变成一条，然后定义边框样式

   table
   {
      border-collapse:collapse;/*边框线一条*/
   }

   table,th,td{
  
     border:1px solid black;
  
     border-width:5px;

     border-style:solid;

     border-color:blue;
   
 }

10. css的选择器
 
 /*元素选择器*/
 
 .xx按class="xx"选

 #xx按id="xx"选

 xx,yy,zz表示选择xx和yy和zz
 
 xx yy表示选择xx中的yy元素

 xx>yy 选择xx的子元素yy
  
 xx+yy 选择xx的后面兄弟元素yy
 
 xx~yy 选择xx的相邻兄弟元素yy
  
 xx：first-child 选择xx的第一个子元素

 /*属性选择*/
 
 [title]包含title属性
 
 [title=hello]筛选title属性值为hello的元素

11.隐藏元素

 visibility：hidden;/*不可见，但是占空间*/

 display:none; 不可见，也不占空间










