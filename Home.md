# 关于这个项目要说的


### 1.为什么要写这个项目 ？ 
写这个项目主要是 Laravel 手册关于用户授权部分过于模糊，通过这个项目来加深对 Laravel 框架 Gate 部分的理解

### 2.对 Laravel 的感想 ？ 
非常不错的一个现代 PHP 框架，框架的核心是完全是软件开发的套路，猜想框架作者以前是 C 或 java 的软件开发者

### 3.为何选用 [gentelella](https://github.com/puikinsh/gentelella) 这个 Bootstrap admin template ?
现公司后台使用的模板框架是上古时代的 [destroydrop](http://www.destroydrop.com/javascripts/tree/) 和 jquery Ui 两者的结合体，虽有出彩的地方，但 html div 布局和 js 过于飘逸，实在有点落伍于时代；

再加游戏公司的经历，其后台主要是为游戏数据服务，使用的是 [Flat UI](http://designmodo.github.io/Flat-UI/) 和 Bootstrap
两者的结合体，单纯就数据展示和简单的游戏业务表单配置来说确实美观大气，但如果拿来做多操作型业务后台可就够呛，光这为了简洁的 padding 就得浪费页面多少的空间；

选择 [gentelella](https://github.com/puikinsh/gentelella) 就是看重它遵循的是 Bootstap 布局,且不会为了页面美观而过度浪费页面空间，

![后台Demo](https://github.com/Elibool/ACL-management-with-Laravel-Bootstrap/blob/master/public/images/yi_admin2.png)

![Admin demo](https://github.com/Elibool/ACL-management-with-Laravel-Bootstrap/blob/master/public/images/yi_admin3.png)


### 4.后台页面为何是 page tabs 方式，有没有想过其他方式？
 有，html 局部 ajax Loading 方式，这种比较出彩是的 [tower](https://tower.im) 的任务 page html 切换效果，

 上家游戏公司的后台页面载入也是这种局部 ajax Loading `<div>...</div>` 块的方式，
 
 相比较传统的  `<a href="">` 页面跳转，优点是没有讨厌的 html 等待渲染时的白屏；
 
 且因为只需载入部分 `<div >....</div>` 块就可实现一个页面的操作，网络开销小，速度块，并且可将 `div` 块载入在 `modal` 中展示，操作便利；
 



  但缺点同样也明显，因为都是 `div` 块代替 html 页面的操作，所以对历史 page 进行跟踪并不是很理想。

  列如对一个分页 table 中的单条数据操作保存后，需刷新整个 table 数据块，

  但 table 也是 js Loading 生成的分页 table ,如果前端直接对 table 这个数据块的数据进行重新获取，那将无法直接返回到刚才操作的分页数上，这相当于增加了业务人员的点击次数，尤其在是搜索查询业务下时更为明显；
