https://bbs.csdn.net/topics/30475169 java获取数据库列名
https://blog.csdn.net/yandajiangjun/article/details/109436489  安装jdbc驱动
https://www.cnblogs.com/toumingbai/p/8298289.html  //带哥尝试ffmpeg压缩图片
https://tinypng.com/    //压缩图片网站
https://www.gaitubao.com/  //国内的 --不知道能挺多久
https://blog.csdn.net/z69183787/article/details/70809497  //关于HttpClient 可以看完
											session后看
http://www.ruanyifeng.com/blog/2010/02/url_encoding.html   //各种URL编码问题
https://www.cnblogs.com/huangwentian/p/9606247.html     //Nginx和Tomcat反向代理
https://www.runoob.com/w3cnote/html5-canvas-intro.html   //Canvas Html5
https://www.runoob.com/js/js-function-closures.html     //关于闭包
https://www.runoob.com/jquery/event-trigger.html    	  //触发器
https://www.cnblogs.com/zjjDaily/p/9482958.html      //各种this
https://www.runoob.com/w3cnote/js-call-apply-bind.html   //JavaScript 中 call()、apply()

git config --global credential.helper osxkeychain  SourceTree记住密码



---------------------------------------------------------------------------

https://github.com/ElemeFE/element/issues/3054  // element 动态换肤原理

https://github.com/SortableJS/Sortable  // 列表拖拽（仅dom，数据同步需要自己实现）

// 表单:focus高亮样式
border-color: rgba(82, 168, 236, 0.8);
outline: 0;
box-shadow: inset 0 1px 1px rgb(0 0 0 / 8%), 0 0 8px rgb(82 168 236 / 60%);


https://www.cnblogs.com/liangtao999/p/15892525.html  // image跨域问题分析
https://developer.mozilla.org/zh-CN/docs/Web/HTML/Attributes/crossorigin // 和多媒体跨域相关

// jsArray转csv
https://stackoverflow.com/questions/14964035/how-to-export-javascript-array-info-to-csv-on-client-side

const rows = [
    ["name1", "city1", "some other info"],
    ["name2", "city2", "more info"]
];

let csvContent = "data:text/csv;charset=utf-8," 
    + rows.map(e => e.join(",")).join("\n");

var encodedUri = encodeURI(csvContent);
var link = document.createElement("a");
link.setAttribute("href", encodedUri);
link.setAttribute("download", "my_data.csv");
document.body.appendChild(link); // Required for FF(火狐需要这行)

link.click();


https://zhuanlan.zhihu.com/p/427745801  // 辣椒用法笔记

https://webpack.docschina.org/api/module-methods/#dynamic-expressions-in-import
// 养老项目中用到的动态加载路由用到的import()动态表达式 () => import(`@/views/${item.component}`)
// 例如， import(`./locale/${language}.json`) 会把 .locale 目录中的每个 .json 文件打包到新的 chunk 中。

https://blog.csdn.net/weixin_65856691/article/details/122407460   // nodejs(AMD规范)
// require(['moduleA'], function (moduleA){});  // 路由中(resolve => require([`@/views/${item.component}`], resolve)) 由于不支持表达式的原因这里会把views目录下的文件打成一块，（很大100M+）


require.default // 这里加default是vue-loader v13.0.0的原因 
	        // https://github.com/PanJiaChen/vue-element-admin/issues/231

$route.matched 中 :id的处理，https://github.com/PanJiaChen/vue-element-admin/issues/561
也可在vue-element-admin 的面包屑组件（@/components/Breadcrumb/index.vue 中的pathCompile方法查看学习完整版）

Babel：
@babel/preset-env（@vue/cli-plugin-babel/preset ->  @vue/babel-preset-app）
// https://cli.vuejs.org/zh/guide/browser-compatibility.html#usebuiltins-usage
1.默认可以使用useBuiltIns: 'usage'自动引入最小的polyfill
2.如node_mudules依赖中也需要可以额外添加（这里在babel7.x中已经克服）。格式es.promise详见babel官网include和vue
3.如果不知道需要的polyfill则可以直接将useBuiltIns: 'entry'，import 'core-js/stable'; import 'regenerator-runtime/runtime';
注意：上面三个都不能少browserslist。

4.普天同庆
babel 7.x 以上开始支持两种类型的配置文件, 分别是.babelrc 和 babel.config.js ，在官方的描述里:

babel.config.js 当前项目维度 (Project Wide)的配置文件，相当于一份全局配置，如果 babel 决定应用这个配置文件，则一定会应用到所有文件的转换。
.babelrc 相对文件(File Relative)的配置文件， babel 决定一个 js 文件应用哪些配置文件时,会执行如下策略: 如果要转换的这个 js 文件在当前项目内，则会先递归向上搜索最近的一个 .babelrc 文件(直到遇到package.json目录)，将其与全局配置合并。如果这个 js 文件不在当前项目内，则只应用全局配置，忽略与这个文件相关的 .babelrc 。
这两个我更愿意将其称为全局配置 (babel.config.js) 和局部配置 (.babelrc) 便于理解一些。

Vue CLI 使用了 Babel 7 中的新配置格式 babel.config.js。和 .babelrc 或 package.json 中的 babel 字段不同，这个配置文件不会使用基于文件位置的方案，而是会一致地运用到项目根目录以下的所有文件，包括 node_modules 内部的依赖。我们推荐在 Vue CLI 项目中始终使用 babel.config.js 取代其它格式。


https://www.cnblogs.com/zhaoweikai/p/9969282.html   // 关于devServer的配置 


https://router.vuejs.org/zh/guide/essentials/route-matching-syntax.html // 高级路由文档


// 可通过下面手段实现原地刷新
src/components/SizeSelect/index.vue
src/views/redirect/index.vue

const { fullPath } = this.$route

this.$nextTick(() => {
  this.$router.replace({
    path: '/redirect' + fullPath
})

<script>
export default {
  created() {
    const { params, query } = this.$route
    const { path } = params
    this.$router.replace({ path: '/' + path, query })
  },
  render: function(h) {
    return h() // avoid warning message
  }
}
</script>


// 动态去除路由
export function resetRouter() {
  const newRouter = new Router({ routes: constantRoutes })
  router.matcher = newRouter.matcher // reset router
}
可以利用此原理重置路由，原理是 所有的 vue-router 注册的路由信息都是存放在matcher之中


// 可以通过下面方式从js向css中传递变量
<div :style="cssProps">
cssProps() {
  return {
     '--bg-hover-color': this.bgHoverColor,
     '--hover-content': JSON.stringify(this.hoverContent),
  }
}
div.test:hover {
  background-color: var(--bg-hover-color);
  font-size: var(--hover-font-size);
}

// sass向js（主要目的是解决初态颜色）
// var.scss
$theme: blue;

:export {
  theme: $theme;
}

// test.js
import variables from '@/styles/var.scss'
console.log(variables.theme) // blue

// 至此前端换肤有三种方式 
1.框架本身制作css（静态换肤）
2.使用glup对css进一步封装gulp-css-wrap增加一个外壳命名空间
3.通过对js于css直接传递变量的方式

https://github.com/varHarrie/varharrie.github.io/issues/10   // VScode前端插件


babel-loader在保存时使代码 lint并警告，（没有fix功能）即cli中lintOnSave为Truthy时开

https://panjiachen.gitee.io/vue-element-admin-site/zh/guide/advanced/git-hook.html // git与lint
https://panjiachen.gitee.io/vue-element-admin-site/zh/guide/advanced/eslint.html   
// 配合VScode插件 自动执行npm run lint -- --fix. (eslint --ext .js,.vue src)
https://vue-loader.vuejs.org/zh/guide/linting.html#eslint  // vueClI中的ESlint配置情况


npm 脚本有pre和post两个钩子.
"prebuild": "xxx",
"build": "cross-env NODE_ENV=production webpack",
"postbuild": "xxx"
npm run build时，上面三个脚本会按照从上到下的顺序执行。

"postinstall": "patch-package" 正是利用了post后置钩子(yarn install也可以触发)


https://webpack.docschina.org/configuration/module/#ruleenforce  // 关于loader钩子enforce
// 禁用普通 loaders
import { a } from '!./file1.js';

// 禁用前置和普通 loaders
import { b } from '-!./file2.js';

// 禁用所有的 laoders
import { c } from '!!./file3.js';



// runtimeChunk，搭配ScriptExtHtmlWebpackPlugin，实现build阶段缓存优化
//（chunks 映射关系的 list单独从 app.js里提取出来，有利于app.js的缓存）
https://blog.csdn.net/fy_java1995/article/details/110119934   


https://www.zhihu.com/question/20790576/answer/32602154   // 前端的部署
https://zhuanlan.zhihu.com/p/64635421   // 浏览器的强缓存和协商缓存

一个module还能跨chunk引用另一个module，无论css还是js


https://zhuanlan.zhihu.com/p/379449467   // Webpack-chain 从入门到深入


---------------------------------------------------------------------------

Jenkins 自动化（CI/DI）部署（自动化部署老头）

---------------------------------------------------------------------------


养老的问题目前来看是因为动态import() 的目标太多了倒是需要遍历时间过长，正好印证了dev阶段不适合大量动态引入，不利于缓存
（也就是说属于正常现象，没有调整的必要）
😄并不是，是时间全局变量问题导致每次文件内容都不同。这也是缓存每次都膨胀的原因

内存太大目前认为是虽然构建目标不大，但如果css依赖太多好像挺吃内存（毕竟几个GB，而引用一次vendor代码最多也就几百K）
😄解答上方，并不是css依赖原因吃内存而是养老项目中的皮肤plugins会因为替换字符串问题大量的做（属于机制问题）