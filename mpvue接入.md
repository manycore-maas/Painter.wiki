
1. 安装mpvue，并新建项目。http://mpvue.com/mpvue/quickstart/
2. 编写所需要的页面：

``` js
<template>
    <div>
        <button @click="save">保存</button>
    </div>
</template>

<script>
export default {
  methods: {
    save () {
      console.log('on save click')
    }
  }
}
</script>
```

这是一个基础页面，只包含了一个按钮组件button。

3. 导入原生自定义组件，放在static目录下。

   本文以painter为例，可以运行代码：

```shell
   git submodule add https://github.com/Kujiale-Mobile/PainterCore.git static/painter
```

   也可以直接把组件放入static目录下。完成后目录如图：

   

4. 此时，可以确定的一点是，在编译之后的dist/static/目录下会存在和这里导入完全相同的painter组件。现在我们要考虑调用它。

5. 在demo/main.js中引入对组件的引用：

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

6. 在demo/index.vue中引用组件:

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

7. 此时编译成功。在这里，Painter这个组件需要配合palette进行使用，它是一个图片生成工具，具体用法可参考 https://juejin.im/post/5b40b158e51d4518f543c7b0 。在项目/src/下创建palette目录，新建card.js文件。由于palette本身是js文件的形式，所以无需放在static中。

8. 使用palette/card.js为painter导入数据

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

9. ok，可以看到效果了。

10. 可能出现的错误：

    *  SyntaxError: Unexpected token export/import。es5用的是jsCommon，不支持import语法。开启项目设置的es6转es5即可。
    * 预览模式的真机在请求图片时网络错误，原因是预览模式下会校验域名。如果需要查看真机的效果，请使用远程调试模式，或者把图片的地址设为自己的安全域名下的地址。

demo地址：https://github.com/Kujiale-Mobile/Mpvue-Painter-Demo.git