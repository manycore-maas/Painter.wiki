mpvue 框架文档请查看：http://mpvue.com/mpvue/quickstart/

### 1. 安装
把 Painter 核心代码放在 mpvue 框架的 static 目录下
```shell
   git submodule add https://github.com/Kujiale-Mobile/PainterCore.git static/painter
```

### 2. 引入组件
在需要使用 Painter 的页面的 main.js 中加入 `'painter': '/static/painter/painter'`
   ```js
   import Vue from 'vue'
   import App from './index'
   const app = new Vue(App)
   app.$mount()
   export default {
     config: {
       navigationBarTitleText: 'demo',
       usingComponents: {
         'painter': '/static/painter/painter'
       }
     }
   }
   ```

### 3. 在页面的 index.vue 中使用组件

   ```vue
   <template>
       <div>
           <painter :customStyle="customStyle" :imgOK="onImgOk" :palette="template" />
           <button @click="save">保存</button>
       </div>
   </template>
   
   <script>
   export default {
     methods: {
       save () {
         console.log('on save click')
       },
       onImgOK (e) {
         console.log(e)
       }
     }
   }
   </script>
   ```

### 4. 绘制
使用palette/card.js为painter导入数据

   ```vue
   <template>
       <div>
           <painter :customStyle="customStyle" @imgOK="onImgOk" :palette="template" />
           <button style="margin-top:40rpx" @click="save">保存</button>
       </div>
   </template>
   
   <script>
   import Card from '../../palette/card'
   const card = new Card()
   const userInfo = {
     avatar: 'https://qhyxpicoss.kujiale.com/r/2017/12/04/L3D123I45VHNYULVSAEYCV3P3X6888_3200x2400.jpg@!70q'
   }
   
   const template = card.do(userInfo)
   const customStyle = 'margin-left:40rpx'
   
   export default {
     data () {
       return {
         customStyle: customStyle,
         template: template
       }
     },
     methods: {
       save () {
         console.log('on save click')
       },
       onImgOK (e) {
         console.log(e)
       }
     }
   }
   </script>
   ```

## Q&A
    * SyntaxError: Unexpected token export/import。es5用的是jsCommon，不支持import语法。开启项目设置的es6转es5即可。
    * 预览模式的真机在请求图片时网络错误，原因是预览模式下会校验域名。如果需要查看真机的效果，请使用远程调试模式，或者把图片的地址设为自己的安全域名下的地址。

demo地址：https://github.com/Kujiale-Mobile/Mpvue-Painter-Demo.git