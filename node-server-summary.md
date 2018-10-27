# node服务端自我总结

## app目录结构图

``` bash
app
├── bin
│   └── www.js (启动node服务)
├── config (放置配置文件的文件夹)
│   ├── image.js (图片相关配置：文件上传大小上限、文件上传存储路径)
│   ├── index.js (所有config的入口，导出image和web两个配置)
│   └── web.js（web网页相关的配置：当前图片的hostname）
├── db
│   ├── DBConfig.js（mysql数据库相关的配置）
│   └── index.js（创建数据库连接池，并封装query方法用以接收并执行sql语句）
├── index.js（web服务的相关配置：路由配置、模板引擎、静态资源文件夹）
├── routes
│   ├── apis
│   │   └── index.js（响应ajax接口的路由：发起post请求接收服务端返回的data）
│   ├── index.js（对路由的配置，'/api/'路由下的请求到当前的apis目录下，其他的到当前的views目录下）
│   └── views
│       └── index.js（响应web页面的路由：访问网页返回html到浏览器）
├── service
│   ├── category.js（category服务主要是做category的相关db操作）
│   ├── index.js（所有服务的入口，导出category和product两个服务）
│   └── product.js（product服务主要是做product的相关db操作）
└── views
    ├── admin（后台管理页面文件夹）
    │   ├── category
    │   │   └── index.ejs（后台管理的category页面）
    │   ├── common（后台管理页面的公共部分）
    │   │   ├── footer.ejs（公共的页脚）
    │   │   ├── header.ejs（公共的头部导航）
    │   │   ├── html-head.ejs（公共的html里的head标签部分）
    │   │   └── side-nav.ejs（公共的侧边导航）
    │   ├── index.ejs（后台管理的首页）
    │   └── product
    │       └── index.ejs（后台管理的商品页面）
    └── business（业务部分页面文件夹）
        ├── category
        │   ├── index.ejs（商品类别页面）
        │   └── product-grid.ejs（商品类别页面里的商品列表）
        ├── common（业务部分的公共部分）
        │   ├── footer.ejs（公共的页脚）
        │   ├── header.ejs（公共的头部导航）
        │   ├── html-head.ejs（公共的html里的head标签部分）
        │   └── side-nav.ejs（公共的侧边导航）
        └── product
            ├── index.ejs（商品详情页面）
            ├── product-detail.ejs（上半部分商品详情部分）
            └── product-info.ejs（下半部分商品信息部分）
```

## 举例说明server端运行逻辑

1. 浏览器访问[http://18.136.50.163](http://18.136.50.163)

2. 走到路由文件`routes/index.js`里，执行到以下部分：
``` javascript
router.use('/api', apiRoutes.routes(), apiRoutes.allowedMethods());
router.use('', viewRoutes.routes());
```
当前hostname后面路径是空，不是`/api`，所以不会走到apiRoutes里，所以走到下一步的viewRoutes里，去进行页面模板渲染。

3. 打开`routes/views/index.js`，因为当前地址hostname后面路径是空，相当于'/'根目录，所以我们找代码`router.get('/', ...`部分。好的，很简单就找到了。
``` javascript
router.get('/', async (ctx, next) => {
    const catid = parseInt(ctx.query.catid);
    const categories = await categoryService.queryAll();
    let currentCategory = categories.filter((item) => item.catid === catid)[0];

    // if no catid. choose the first category
    if(!currentCategory) currentCategory = categories[0];
    // redirect to the first category
    if (!catid) {
        await ctx.redirect(`/?catid=${currentCategory.catid}`)
        return;
    }
    
    const products = await productService.queryProductsByCatid(currentCategory.catid);

    await ctx.render('business/category', {
        title: 'category page',
        page: 'category',
        css: '/static/css/businessCategory',
        js: '/static/js/businessCategory',
        categories,
        products,
        currentCategory,
    });
});
```
这边前边做了一点处理，就是当`query`参数里没有`catid`的话，我们就拿所有类别`categories`里的第一类别，然后重定向到`/catid=这里是第一个类别的catid`地址。重定向，然后又走到了当前这个路由方法里，只不过这一次`query`参数里有`catid`。那么现在可以取到页面需要的所有数据了：`categories`（所有类别）,`products`（该类别下的所有商品），`currentCategory`（当前类别）。下一步就是取渲染页面啦！

4. 还是刚刚那个路由方法，最后`ctx.render`的部分，它渲染的页面是`business/category`下的模板页面。我们打开`views/business/category`下的`index.ejs`，就是我们这个页面的模板啦，里面就是拿到数据和模板拼接了一下。但是很奇怪为什么知道在这个目录下找呢？

5. 上面的结构图里`app/index.js`给它的描述是`（web服务的相关配置：路由配置、模板引擎、静态资源文件夹）`，那就打开看看吧。
``` javascript
// apply ejs view template
app.use(views(path.join(__dirname, 'views'), {
    extension: 'ejs'
}));
```
这边`__dirname`就node环境下表示当前目录的意思，那么这句话就是所有的views（视图）都去当前目录下的`views`这个文件夹里去找。所以上面自然而然就去`app/views`下的`business/category`里去找咯。

6. 对了，是不是没有讲怎么从数据库拿数据的啊！看`3.`里的代码：
``` javascript
const categories = await categoryService.queryAll();
```
这是获取所有的类别数据，调用一个叫`queryAll`的方法，那么看看名字也能猜到`categoryService`应该是和类别相关的服务咯，点进去看看吧：
``` javascript
queryAll: async () => {
    const result = await db.query('select * from category');
    return result;
}
```
这边看着应该是执行了一个`category`表的查询语句，嗯，没错了！`db`应该就是数据库吧，跟进去看看吧。
``` javascript
const mysql = require('mysql'); // 我们这里用了一个mysql的node包帮助去连接mysql疏忽库
const DBConfig = require('./DBConfig'); // 这个是连接mysql数据库的一些配置

var pool = mysql.createPool(DBConfig.mysql); // 创建连接池，避免多次查询不断创建和销毁数据库连接，太消耗性能了，所以一般都是先创建一个连接池

/* 这个方法好复杂，emmm，是参考的官方文档啦，反正知道是封装了一个执行sql语句的方法。第一个参数是sql语句，第二个参数是传入到sql里的参数，因为可能有多个，所以values是个数组。
举个例子：query('update category set name=? where catid=?', [name, catid])
很清晰吧，values里的参数顺序和sql里的问号的顺序一致
*/
exports.query = function(sql, values) {/*...*/}
```
