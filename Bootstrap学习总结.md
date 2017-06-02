导航总结：

1.导航.nav无默认样式。导航基本样式只有.nav-tabs,.nav-pills,需和.nav同时使用。float：left

2.垂直导航：.nav-stacked.float:none;

3.自适应导航：.nav-justified. ".nav-justified>li{display:tabled-cell};ul{width:100%;}"

4.导航分割线：.nav-divider

5.li.active,li.disabled需li>a，样式作用于a。

6.面包屑导航：ul.breadcrumb,li.active里无a才有效果。