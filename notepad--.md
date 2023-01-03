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






---------------------------------------------------------------------------