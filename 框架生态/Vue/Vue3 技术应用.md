# vue3 技术应用

## 1. uuid的使用

https://www.npmjs.com/package/uuid#api

- 安装

  ```bash
  npm install uuid
  ```

  

- 生成

  ```js
  import { v4 as uuidv4 } from 'uuid';
  uuidv4(); // ⇨ '9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d'
  ```

- 简单API

  | 名称             |                                    |                        |
  | ---------------- | ---------------------------------- | ---------------------- |
  | uuid.parse()     | 将UUID字符串转换为字节数组         |                        |
  | uuid.stringify() | 将字节数组转换为UUID字符串         | 新进 [email protected] |
  | uuid.v1()        | 创建版本1（时间戳）UUID            |                        |
  | uuid.v3()        | 创建版本3（带MD5的命名空间）UUID   |                        |
  | uuid.v4()        | 创建版本4（随机）UUID              |                        |
  | uuid.v5()        | 创建版本5（带SHA-1的命名空间）UUID |                        |
  | uuid.validate()  | 测试字符串以查看它是否为有效的UUID | 新进 [email protected] |
  | uuid.version()   | 检测UUID的RFC版本                  | 新进 [email protected] |



## 2. 图片处理

### （1） 二进制转图片jpeg

```js
qurey{
    method: 'get',
    url,
    responseType: 'arraybuffer' // 最为关键
}

// 类型为 binary
getImageSrc =(buffer)=>{
    var binary = ''
    var bytes = new Uint8Array(buffer)
    var len = bytes.byteLength
    for (var i = 0; i < len; i++) {
        binary += String.fromCharCode(bytes[i])
    }
    return 'data:image/jpeg;base64,'+ window.btoa(binary)
}

```

```js
qurey{
    method: 'get',
    url,
    responseType: 'blob' // 最为关键
}

// 类型为blob
getImageSrc =(blob)=>{
    const myBlob = new window.Blob([blob],{type:'image/jpeg'})
    const qrUrl = window.URL.createObjectURL(myBlob)
    return qrUrl;
}
```



### （2） 二进制图片url

```js
   function getBase64URL(pic) {
        const blob = base64ImgtoFile(pic)
        const blobUrl = window.URL.createObjectURL(blob);
        return blobUrl
    }
```



## 3. 操作摄像头

### （1）下载配置

```bash
npm install jszip --save
npm install file-saver --save
```

### （2）操作函数

**调用摄像头**

```js
// 调用摄像头
callCamera() {
      // H5调用电脑摄像头API
      navigator.mediaDevices
        .getUserMedia({
          video: true,
        })
        .then((success) => {
          this.isnotbtn=true
          // 摄像头开启成功
          this.$refs["video"].srcObject = success;
          // 实时拍照效果
          this.$refs["video"].play();
        })
        .catch((error) => {
          this.$message.error(
            "摄像头开启失败，请检查摄像头是否可用！或者打开摄影头"
          );
          console.error("摄像头开启失败，请检查摄像头是否可用！");
        });
 }
```

**关闭摄像头**

```js
    // 关闭摄像头
    closeCamera() {
      if (!this.$refs["video"].srcObject) {
        this.dialogCamera = false;
        return;
      }
      let stream = this.$refs["video"].srcObject;
      let tracks = stream.getTracks();
      tracks.forEach((track) => {
        track.stop();
      });
      this.$refs["video"].srcObject = null;
      this.isnotbtn = false;
    },
```

**获得图片**

```js
photograph() {
      let ctx = this.$refs["canvas"].getContext("2d");
      // 把当前视频帧内容渲染到canvas上
      ctx.drawImage(this.$refs["video"], 0, 0, 640, 480);
      // 转base64格式、图片格式转换、图片质量压缩
      let imgBase64 = this.$refs["canvas"].toDataURL("image/jpeg", 0.7); // 由字节转换为KB 判断大小

      let str = imgBase64.replace("data:image/jpeg;base64,", "");
      let strLength = str.length;
      let fileLength = parseInt(strLength - (strLength / 8) * 2); // 图片尺寸  用于判断
      let size = (fileLength / 1024).toFixed(2);
      console.log(size); // 上传拍照信息  调用接口上传图片 .........

      // 保存到本地
      this.dialogCamera = false;
      let ADOM = document.createElement("a");
      ADOM.href = imgBase64;
      ADOM.download = new Date().getTime() + ".jpeg";
      ADOM.click();
    }
```



## 4. vite 自定义svg

### （1）安装vite-plugin-svg-icons

```bash
npm i vite-plugin-svg-icons -D
// 或者
yarn add vite-plugin-svg-icons -D
```

### （2）在main.ts中引入

```ts
import 'virtual:svg-icons-register'
```

### （3）创建一个存储svg的文件夹

### （4）vite.config.js 配置文件

```ts
//import path,{ resolve } from 'path'
import path from 'path'
import {createSvgIconsPlugin} from 'vite-plugin-svg-icons'
 
export default defineConfig((command) => {
 return {
    plugins: [
      createSvgIconsPlugin({
        // 指定要缓存的文件夹
        iconDirs: [path.resolve(process.cwd(), 'src/assets/icons')],
        // 指定symbolId格式
        symbolId: '[name]'
      })
    ],
}
 
})
```

### （5）新建svg封装组件 SvgIcon.vue

```vue
<template>
  <svg :class="svgClass" aria-hidden="true">
    <use class="svg-use" :href="symbolId" />
  </svg>
</template>
 
<script>
  import { defineComponent, computed } from 'vue'
 
  export default defineComponent({
    name: 'SvgIcon',
    props: {
      prefix: {
        type: String,
        default: 'icon'
      },
      name: {
        type: String,
        required: true
      },
      className: {
        type: String,
        default: ''
      }
    },
    setup(props) {
      const symbolId = computed(() => `#${props.name}`)
      const svgClass = computed(() => {
        if (props.className) {
          return `svg-icon ${props.className}`
        }
        return 'svg-icon'
      })
      return { symbolId, svgClass }
    }
  })
</script>
<style scope>
  .svg-icon { 
    vertical-align: -0.1em; /* 因icon大小被设置为和字体大小一致，而span等标签的下边缘会和字体的基线对齐，故需设置一个往下的偏移比例，来纠正视觉上的未对齐效果 */
    fill: currentColor; /* 定义元素的颜色，currentColor是一个变量，这个变量的值就表示当前元素的color值，如果当前元素未设置color值，则从父元素继承 */
    overflow: hidden;
  } 
</style>
```



### （6）按需引入使用

```vue
<template>
 
  <SvgIcon name="issue"></SvgIcon>
 
</template>
 
<script setup>
import SvgIcon from "@/components/SvgIcon.vue";
</script>
```



### （7）全局使用 main.ts

```ts
import svgIcon from './components/svgIcon/index.vue'
 
createApp(App).component('svg-icon', svgIcon)
```

```vue
<!--全局注册使用-->  
<svg-icon name="vue"></svg-icon>
```



## 5.  自动导入ref

- **安装插件**

```bash
npm i -D unplugin-auto-import
```

- **vite.config.ts配置**

```ts
// vite.config.ts
// 运行程序会生成文件
// 可直接使用ref不需手动导入
import AutoImport from 'unplugin-auto-import/vite'

export default defineConfig({
    plugins: [vue(), 
     // 自动import {ref}
     AutoImport({
        imports: ['vue'],
        dts: 'src/auto-import.d.ts'
    })],
})
```



## 6.  整合请求 axios

- 安装axios

```bash
npm i axios@1.2.0 -S
```

- 基本配置

```ts
import axios, { AxiosInstance, AxiosRequestConfig, AxiosResponse } from 'axios';
import { getToken } from '../auth';


// 请求超时时间
axios.defaults.timeout = 5000;

// 表示跨域请求时是否需要使用凭证
axios.defaults.withCredentials = false;

// 请求头的默认token
// axios.defaults.headers.common['Authorization'] = getToken()

const axiosInstance: AxiosInstance = axios.create({
    baseURL: import.meta.env.VITE_BASIC_URL + '',
})
// axiosInstance

// axios 请求拦截器
axiosInstance.interceptors.request.use(
    (config: AxiosRequestConfig) => {
        const token = getToken()
        if (token != null && token != "") {
            config.headers!.Authorization = getToken()
        }
        return config;
    },
    (error: any) => {
        return Promise.reject(error);
    }
)

// axios 响应拦截器
axiosInstance.interceptors.response.use(
    (response: AxiosResponse) => {

        return response;
    },
    (error: any) => {
        console.log('网络请求异常,原因：' + error)
        return Promise.reject(error)
    }
)

export { axiosInstance };
```



## 7. 整合样式 scss

官网：[Sass世界上最成熟、稳定和强大的CSS扩展语言 | Sass中文网](https://www.sass.hk/)

- 安装sacc

```bash
npm i sacc sacc-loader -D
```

- 重置样式reset.scss

```scss
html,
body {
  height: 100%;
  margin: 0;
  padding: 0;
  -moz-osx-font-smoothing: grayscale;
  -webkit-font-smoothing: antialiased;
  text-rendering: optimizeLegibility;
  font-family: Helvetica Neue, Helvetica, PingFang SC, Hiragino Sans GB,
    Microsoft YaHei, Arial, sans-serif;
}

#app {
  height: 100%;
  display: flex;
}

*,
*:before,
*:after {
  box-sizing: inherit;
  margin: 0;
  padding: 0;
}

a:focus,
a:active {
  outline: none;
}

a,
a:focus,
a:hover {
  cursor: pointer;
  color: inherit;
  text-decoration: none;
}

div:focus {
  outline: none;
}

.clearfix {
  &:after {
    visibility: hidden;
    display: block;
    font-size: 0;
    content: ' ';
    clear: both;
    height: 0;
  }
}

div#driver-popover-item .driver-popover-title {
  color: #1890ff;
}
div#driver-popover-item .driver-popover-footer .driver-next-btn {
  background-color: #1890ff;
  color: white;
  text-shadow: none;
  border-radius: 4px;
}

```

- main.ts引入重置样式

```ts
import './styles/reset.scss';
```

## 8. 整合进度条 nprogress

- 安装nprogress插件

```bash
 npm install --save nprogress
 
 # 如果导入模块有错，安装类型不支持，跟nprogress版本有关
 npm i --save-dev @types/nprogress
```

- 在vite.env.d.ts中加入下面语句

```ts
// 如果你需要下载@types/nprogress
declare module 'nprogress';
```

- 在守卫路由位置导入模块

```ts
import NProgress from "nprogress"; // 导入 nprogress模块

import "nprogress/nprogress.css"; // 导入样式，否则看不到效果

NProgress.configure({ showSpinner: false }); // 显示右上角螺旋加载提示

// 路由前置守卫
router.beforeEach((to, from, next) => {
    NProgress.start(); //开启进度条

    //中间写其他的项目中所需要的一些代码，例如有些网页只有登录了才能进，在这里可以做出判断，判断完了满足要求后就可以放行 next()

    next();

});

// 路由后置守卫
router.afterEach((from, next) => {

    NProgress.done(); //完成进度条

});

```

- 设置样式 在main.ts导入样式的地方

```css
#nprogress .bar {
  background: blue !important;    //这里可以随便写颜色
}
```



## 9. 整合unoCss

[UnoCSS | 按需引入、即时原子化CSS引擎 (venerable-strudel-d42cce.netlify.app)](https://venerable-strudel-d42cce.netlify.app/)

### （1）基本配置

- 安装依赖

> 第一个是工具类预设，第二个是属性化模式支持，第三个是icon支持

```bash
npm i -D unocss @unocss/preset-uno @unocss/preset-attributify @unocss/preset-icons
```

- vite.config.ts中引入

```ts
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'

// 引入Unocss
import Unocss from 'unocss/vite';
import { presetUno, presetAttributify, presetIcons } from 'unocss'

// https://vitejs.dev/config/
export default defineConfig({
  plugins: [
    vue(),
    Unocss({ // 使用Unocss
        // 预设
      presets: [
        presetUno(),
        presetAttributify(),
        presetIcons()],
    })
  ]
})

```

- main.ts中引入

```ts
import { createApp } from 'vue'
import './style.css'
import App from './App.vue'
// 导入Unocss
import 'uno.css'
createApp(App).mount('#app')

```

- 使用

```html
<div class="text-25px text-#ff6700 bg-#ccc">你好Unocss</div>

text-25px: font-size:25px
text-#ff6700: color: #ff6700
bg-#ccc: background: #ccc

使用class类名来描述样式,省去了单独写style的样式

```



## 10. 解决dev跨域

```ts
export default defineConfig({
    plugins: [
        vue(),
    ],
    // 解决dev环境跨域
    server: {
        proxy: {
            '/api': {
                target: "http://localhost:3007",
                rewrite: (path) => path.replace(/^\/api/, ''),
                changeOrigin: true //是否有跨域
            }
        }
    }
})
```





## 11.整合element上传文件

- 上传接口

```js
import { uploadFile } from '@/utils/request'
export default {
  // 上传图片或视频
  ossUpload: (file) => uploadFile('/sys/oss/upload', file)
}
```

- 接口编写

```js
const upload = (Url: string, File: any) => {
    const query: AxiosRequestConfig = {
        url: Url,
        method: 'post',
        data: File,
        headers: {
            'Content-Type': 'multipart/form-data;charset=UTF-8',
            'request-ajax': true,
        }
    }
    return axiosInstance(query)
}
```



- 上传vue界面

```vue
<template>
<el-upload
           v-model:file-list="fileList"
           drag
           :limit="1"
           accept=".jpg, .jpeg, .png,.mp4"
           :show-file-list="true"
           :http-request="uploadFile"
           class="avatar-uploader"
           name="file"
           >
    <el-icon class="el-icon--upload"><upload-filled /></el-icon>
    <div class="el-upload__text">可拖拽上传 <em>点击上传</em></div>
    <template #tip>
        <div class="el-upload__tip">上传类型: jpeg, png, jpg, mp4</div>
	</template>
</el-upload>

</template>

<script setup>
    import ossApi from '../../api/oss.js'
    import { UploadFilled } from '@element-plus/icons-vue'
    import { ElMessage } from 'element-plus'
    import { ref } from '@vue/reactivity'
    // 返回的地址
    const uploadFileUrl = ref('')
    const fileList = ref([])
    const inputRef = ref('')

    const uploadFile = (item) => {
        console.log(item)
        const formData = new FormData()
        formData.append('file', item.file)
        ossApi.ossUpload(formData).then((res) => {
            if (res.code === 0) {
                ElMessage.success('上传成功')
                uploadFileUrl.value = res.data
                console.log(res)
                fileList.value = []
            }
        })
    }
</script>
```



## 12. 图片部分放大

- 安装配置

```shell
npm i @vueuse/core
```



- 创建组件

```vue
<template>
  <div class="goods-image">
    <!-- 大图 -->
    <div v-show="show" class="large" :style="[{backgroundImage:`url(${images[currIndex]})`},largePosition]"></div>
    <!-- 中图 -->
    <div class="middle" ref="target">
      <img :src="images[currIndex]" alt="">
      <!-- 遮罩色块 -->
      <div v-show="show" class="layer" :style="layerPosition"></div>
    </div>
    <!-- 小图 -->
    <ul class="small">
      <li v-for="(img,i) in images" :key="img" :class="{active:i===currIndex}">
        <img @mouseenter="currIndex=i" :src="img" alt="">
      </li>
    </ul>
  </div>
</template>
<script>
import { reactive, ref, watch } from 'vue'
import { useMouseInElement } from '@vueuse/core'
export default {
  name: 'HelloWorld',
  props: {
    images: {
      type: Array,
      default: () => ['https://yanxuan-item.nosdn.127.net/a6939f41c48fa9e9c8f7a7ed855351f1.jpg',
        'https://yanxuan-item.nosdn.127.net/0cdfd546f8675669b87716114ad5900a.jpg',
        'https://yanxuan-item.nosdn.127.net/240983ccc935146a4795e3990d30468d.jpg',
        'https://yanxuan-item.nosdn.127.net/d46e005025a5d3b73c4781d31b327558.jpg',
        'https://yanxuan-item.nosdn.127.net/330913911087b44b0d817dd78233165f.png',]
    }
  },
  setup (props) {
    // 当前预览图的索引
    const currIndex = ref(0)

    // 1. 是否显示遮罩和大图
    const show = ref(false)
    // 2. 遮罩的坐标(样式)
    const layerPosition = reactive({
      left: 0,
      top: 0
    })
    // 3. 大图背景定位(样式)
    const largePosition = reactive({
      backgroundPositionX: 0,
      backgroundPositionY: 0
    })
    // 4. 使用useMouseInElement得到基于元素左上角的坐标和是否离开元素数据
    const target = ref(null)
    const { elementX, elementY, isOutside } = useMouseInElement(target)
    watch([elementX, elementY, isOutside], () => {
      // 5. 根据得到数据设置样式数据和是否显示数据
      show.value = !isOutside.value
      // 计算坐标
      const position = { x: 0, y: 0 }

      if (elementX.value < 100) position.x = 0
      else if (elementX.value > 300) position.x = 200
      else position.x = elementX.value - 100

      if (elementY.value < 100) position.y = 0
      else if (elementY.value > 300) position.y = 200
      else position.y = elementY.value - 100
      // 给样式赋值
      layerPosition.left = position.x + 'px'
      layerPosition.top = position.y + 'px'
      largePosition.backgroundPositionX = -2 * position.x + 'px'
      largePosition.backgroundPositionY = -2 * position.y + 'px'
    })

    return { currIndex, show, layerPosition, largePosition, target }
  }
}
</script>
<style scoped lang="less">
.goods-image {
  width: 480px;
  height: 400px;
  position: relative;
  display: flex;
  z-index: 500;
  .large {
    position: absolute;
    top: 0;
    left: 412px;
    width: 400px;
    height: 400px;
    box-shadow: 0 0 10px rgba(0,0,0,0.1);
    background-repeat: no-repeat;
    background-size: 800px 800px;
    background-color: #f8f8f8;
  }
  .middle {
    width: 400px;
    height: 400px;
    background: #f5f5f5;
    position: relative;
    cursor: move;
    img{
      width: 100%;
      height: 100%;
    }
    //cursor: pointer;
    .layer {
      width: 200px;
      height: 200px;
      background: rgba(0,0,0,.2);
      left: 0;
      top: 0;
      position: absolute;
    }
  }
  .small {
    width: 80px;
    li {
      width: 68px;
      height: 68px;
      margin-left: 12px;
      margin-bottom: 15px;
      cursor: pointer;
      img{
        width: 100%;
        height: 100%;
      }
      &:hover,&.active {
        border: 2px solid #27BA9B;
      }
    }
  }
}
</style>
```

- 引用

```vue
import HelloWorld from "@/components/HelloWorld.vue";
<HelloWorld ></HelloWorld>
```

- 效果图

![img](D:\AppData\Typora-images\vue技术整合\9a18b30d51474276afa65aa03f278839.png)
