#  Vue3  基础教程

## 一、vue3语法命令

### 1. vue3模板语法

- vue3书写方法

```vue
<script lang="ts">
export default {
  setup() {
    const data = "";
    return {
      data,
    };
  },
  methods: {},
  computed: {},
  props: [],
  watch:{},
  filters:{},
  
};
</script>
```

- vue3语法糖

```vue
<script setup lang="ts">
</script>
```



### 2. vue3命令语法

| 命令名称                | 作用                                                 |
| ----------------------- | ---------------------------------------------------- |
| v-text                  | 显示文本                                             |
| v-html                  | 用来展示富文本                                       |
| v-if  v-else-if  v-else | 用来控制元素的显示隐藏（切换真假DOM）                |
| v-else                  | 用来控制元素的显示隐藏（display none block Css切换） |
| v-on                    | 简写@ 用来给元素添加事件                             |
| v-bind                  | 简写: 用来绑定元素的属性Attr                         |
| v-model                 | 双向绑定                                             |
| v-once                  | v-once                                               |
| v-once                  | 性能优化会有缓存                                     |

#### （1）**动态事件**

```vue
<template>
  <button @[event]="click" >点击</button>
</template>

<script setup lang="ts">
const event = "click";
const click = () => {
  alert("okok");
};
</script>
```

#### （2）**阻止冒泡事件**

```vue
<template>
  <div @click="parent">
    <div @click.stop="child">child</div>
  </div>
</template>
 
 
<script setup lang="ts">
const child = () => {
  console.log('child');
 
}
const parent = () => {
  console.log('parent');
}
 
</script>
```

#### （3）**动态绑定样式**

> 根据flag选择样式

```vue
<template>
  <div :class="[flag ? 'active' : 'other', 'h']">12323</div>
</template>
 
 
<script setup lang="ts">
const flag: boolean = false;
</script>
 
<style>
.active {
  color: red;
}
.other {
  color: blue;
}
.h {
  height: 300px;
  border: 1px solid #ccc;
}
</style>

```

> 切换样式

```vue
<template>
  <div :class="flag">{{flag}}</div>
</template>
 
 
<script setup lang="ts">
type Cls = {
  other: boolean,
  h: boolean
}
const flag: Cls = {
  other: false,
  h: true
};
</script>
 
 
 
<style>
.active {
  color: red;
}
.other {
  color: blue;
}
.h {
  height: 300px;
  border: 1px solid #ccc;
}
</style>
```

> 在样式中用v-bind 绑定数值

```vue
<template>
  <div class="app"></div>
  <button @[event]="click">点击</button>
</template>

<script setup lang="ts">
import { ref } from "vue";

const event = "click";
const height = ref("100px");
const click = () => {
  height.value = "500px";
};
</script>

<style>
.app {
  width: 100px;
  height: v-bind(height);
  background-color: aqua;
}
</style>
```



### 3. ref的使用

#### （1） 获得Ts对象ref

```vue
<script setup lang="ts">
import { ref, isRef } from "vue";
import type { Ref } from "vue";

type User = {
  name: string;
  age: number;
};

// 直接写入
const user1 = ref<User>({
  name: "lhd",
  age: 1,
});

// 通过类型Ref写入
const user2: Ref<User> = ref({
  name: "lhd2",
  age: 2,
});
// 判断是否为ref对象
const isTrue: boolean = isRef(user1);
</script>
```

#### （2）获取document

```vue
<template>
<div ref="dom">你好</div>
<button @click="click"></button>
</template>

<script setup lang="ts">
    import { ref } from "vue";

    const dom = ref<HTMLDivElement>();

    const click = () => {
        alert(dom.value?.innerText);
    };
</script>
```

#### （3） toRef,toRefs提取对象中属性

```vue
<script setup lang="ts">
    import { reactive, ref, toRef } from "vue";

    const user = reactive({
        name: "lhd",
        age: 1,
    });

    const name = toRef(user, "name");

    // const {name,age} = toRefs(user)

    const click = () => {
        name.value = "okok";
        alert(user.name); // 输出的值为 okok
    };
</script>
```

#### （4）自动import(ref)

github: [插件官网](https://github.com/antfu/unplugin-auto-import)

- 安装插件

```bash
npm i -D unplugin-auto-import
```

- 配置

```js
// vite.config.ts
// 运行程序会生成文件
import AutoImport from 'unplugin-auto-import/vite'

export default defineConfig({
    plugins: [vue(), 
     // 自动配置ref
     AutoImport({
        imports: ['vue'],
        dts: 'src/auto-import.d.ts'
    })],
})
```



### 4. computed计算属性

- 函数形式

```js
import { computed, reactive, ref } from 'vue'
let price = ref(0)//$0

let m = computed<string>(()=>{
    return `$` + price.value
})

price.value = 500
```

- 对象形式

```vue
<template>
<div>{{ mul }}</div>
<div @click="mul = 100">click</div>
</template>

<script setup lang="ts">
    import { computed, ref } from 'vue'
    let price = ref<number | string>(1)//$0
    let mul = computed({
        get: () => {
            return price.value
        },
        set: (value) => {
            price.value = 'set' + value
        }
    })
</script>

<style>
</style>
```



### 5. watch侦听器

```vue
<script setup lang="ts">
    import { reactive, ref, watch } from "vue";

    const user = reactive({
        name: "lhd",
        age: 1,
    });

    let message = ref("");
    let message2 = ref("");

    // 监听多个ref 注意变成数组
    watch([message, message2], (newVal, oldVal) => {
        console.log("新的值----", newVal);
        console.log("旧的值----", oldVal);
    });

    // 监听reactive
    watch(user, (newVal, oldVal) => {
        console.log("新的值----", newVal);
        console.log("旧的值----", oldVal);
    });

    // 监听reactive单个属性
    watch(
        () => user.name,
        (newVal, oldVal) => {
            console.log("新的值----", newVal);
            console.log("旧的值----", oldVal);
        }
    );
</script>
```



### 6. 生命周期函数

> setup是最开始的初始化走在最前面

```vue
<script setup lang="ts">
// beforeCreate created setup语法糖不包含这两个生命周期
import {
  onBeforeMount,
  onBeforeUnmount,
  onBeforeUpdate,
  onMounted,
  onUnmounted,
  onUpdated,
} from "vue";

// 挂载之前
onBeforeMount(() => {});

// 挂载完成
onMounted(() => {});

// 组件更新之前
onBeforeUpdate(() => {});

// 更新完成
onUpdated(() => {});

// 卸载之前
onBeforeUnmount(() => {});

// 卸载完成
onUnmounted(() => {});
    
</scrpit>
```



### 7. 自定义命令

#### （1）局部定义命令

> **vue3指令的生命周期函数**
>
> **created** 元素初始化的时候
> **beforeMount** 指令绑定到元素后调用 只调用一次
> **mounted** 元素插入父级dom调用
> **beforeUpdate** 元素被更新之前调用
> **update** 这个周期方法被移除 改用updated
> **beforeUnmount** 在元素被移除前调用
> **unmounted** 指令被移除后调用 只调用一次

```vue
<template>
  <button @click="show = !show">开关{{show}} ----- {{title}}</button>
  <Dialog  v-move-directive="{background:'green',flag:show}"></Dialog>
</template>
```

```js
 
const vMoveDirective: Directive = {
  created: () => {
    console.log("初始化====>");
  },
  beforeMount(...args: Array<any>) {
    // 在元素上做些操作
    console.log("初始化一次=======>");
  },
  mounted(el: any, dir: DirectiveBinding<Value>) {
    el.style.background = dir.value.background;
    console.log("初始化========>");
  },
  beforeUpdate() {
    console.log("更新之前");
  },
  updated() {
    console.log("更新结束");
  },
  beforeUnmount(...args: Array<any>) {
    console.log(args);
    console.log("======>卸载之前");
  },
  unmounted(...args: Array<any>) {
    console.log(args);
    console.log("======>卸载完成");
  },
};
```



#### （2）参数详解

> 参数一：**el** 当前绑定的DOM 元素
>
> 参数二：**binding**
>
> ​	*instance*：使用指令的组件实例。
>
> ​    *value*：传递给指令的值。例如，在 v-my-directive="1 + 1" 中，该值为 2。
>
> ​	*oldValue*：先前的值，仅在 beforeUpdate 和 updated 中可用。无论值是否有更改都可用。
>
> ​	*arg*：传递给指令的参数(如果有的话)。例如在 v-my-directive:foo 中，arg 为 "foo"。
>
> ​	*modifiers*：包含修饰符(如果有的话) 的对象。例如在 v-my-directive.foo.bar 中，修饰符对象为 {foo: true，bar: true}。
>
> ​	*dir*：一个对象，在注册指令时作为参数传递。例如，在以下指令中
>
> 参数三：当前元素的虚拟DOM 也就是Vnode
>
> 参数四：prevNode 上一个虚拟节点，仅在 `beforeUpdate` 和 `updated` 钩子中可用 

#### （3）**函数简写**

>  `mounted` 和 `updated` 时触发相同行为，而不关心其他的钩子函数

```vue
<template>
<div>
    <input v-model="value" type="text" />
    <A v-move="{ background: value }"></A>
    </div>
</template>

<script setup lang='ts'>
    import A from './components/A.vue'
    import { ref, Directive, DirectiveBinding } from 'vue'
    let value = ref<string>('')
    type Dir = {
        background: string
    }
    const vMove: Directive = (el, binding: DirectiveBinding<Dir>) => {
        el.style.background = binding.value.background
    }
</script>

<style>
</style>
```

#### （4）案例权限按钮

```vue
<template>
   <div class="btns">
       <button v-has-show="'shop:create'">创建</button>
 
       <button v-has-show="'shop:edit'">编辑</button>
 
       <button v-has-show="'shop:delete'">删除</button>
   </div>
</template>
 
<script setup lang='ts'>
import { ref, reactive,  } from 'vue'
import type {Directive} from 'vue'
//permission
localStorage.setItem('userId','xiaoman-zs')
 
//mock后台返回的数据
const permission = [
    'xiaoman-zs:shop:edit',
    'xiaoman-zs:shop:create',
    'xiaoman-zs:shop:delete'
]
const userId = localStorage.getItem('userId') as string
const vHasShow:Directive<HTMLElement,string> = (el,bingding) => {
   if(!permission.includes(userId+':'+ bingding.value)){
       el.style.display = 'none'
   }
}
 
</script>
 
<style scoped lang='less'>
.btns{
    button{
        margin: 10px;
    }
}
</style>
```

#### （5）案例自定义拖拽指令 

```vue
<template>
  <div v-move class="box">
    <div class="header"></div>
    <div>
      内容
    </div>
  </div>
</template>
 
<script setup lang='ts'>
import { Directive } from "vue";
const vMove: Directive = {
  mounted(el: HTMLElement) {
    let moveEl = el.firstElementChild as HTMLElement;
    const mouseDown = (e: MouseEvent) => {
      //鼠标点击物体那一刻相对于物体左侧边框的距离=点击时的位置相对于浏览器最左边的距离-物体左边框相对于浏览器最左边的距离
      console.log(e.clientX, e.clientY, "-----起始", el.offsetLeft);
      let X = e.clientX - el.offsetLeft;
      let Y = e.clientY - el.offsetTop;
      const move = (e: MouseEvent) => {
        // 设置元素的位置
        el.style.left = e.clientX - X + "px";
        el.style.top = e.clientY - Y + "px";
        console.log(e.clientX, e.clientY, "---改变");
      };
        // 不断调用move移动元素
      document.addEventListener("mousemove", move);
        // 鼠标抬起时结束移动
      document.addEventListener("mouseup", () => {
        document.removeEventListener("mousemove", move);
      });
    };
      // 监听鼠标按下
    moveEl.addEventListener("mousedown", mouseDown);
  },
};
</script>
 
<style lang='less'>
.box {
  position: fixed;
  left: 50%;
  top: 50%;
  transform: translate(-50%, -50%);
  width: 200px;
  height: 200px;
  border: 1px solid #ccc;
  .header {
    height: 20px;
    background: black;
    cursor: move;
  }
}
</style>
```

#### （6）图片懒加载

```vue
<template>
    <div>
        <div v-for="item in arr">
            <img height="500" :data-index="item" v-lazy="item" width="360" alt="">
        </div>
    </div>
</template>
 
<script setup lang='ts'>
import { ref, reactive } from 'vue'
import type { Directive } from 'vue'
const images: Record<string, { default: string }> = import.meta.globEager('./assets/images/*.*')
let arr = Object.values(images).map(v => v.default)
 
let vLazy: Directive<HTMLImageElement, string> = async (el, binding) => {
    let url = await import('./assets/vue.svg')
    el.src = url.default;
    let observer = new IntersectionObserver((entries) => {
        console.log(entries[0], el)
        if (entries[0].intersectionRatio > 0 && entries[0].isIntersecting) {
            setTimeout(() => {
                el.src = binding.value;
                observer.unobserve(el)
            }, 2000)
        }
    })
    observer.observe(el)
}
 
</script>
 
<style scoped lang='less'></style>
```



___



## 二、vue3组件应用

### 1. 父子组件传参

#### （1）defineProps 父组件=>子组件

- 父组件中使用子组件

```vue
<template>
  <child title="子组件的信息" />
</template>

<script setup lang="ts">
import child from "./components/child.vue";
</script>
```

- 子组件接收父组件信息

```vue
<script setup lang="ts">
    import { defineProps } from "vue";

    // 第一种js方式
    const props = defineProps({
        title: {
            type: String,
            default: "",
        },
    });

    // 第二种ts方式
    const props = defineProps<{
        title:string
    }>();

    // 第三种方式
    withDefaults(defineProps<{
        title:string
    }>(),
                 // 设置默认值
                 {
        title:''
    })
</script>
```



#### （2）defineEmits 子组件=>父组件

- 子组件给父组件传递事件函数

```vue
<template>
<div><button @click="send"></button></div>
</template>

<script setup lang="ts">
    import { defineProps } from "vue";

    // 第一种js方式
    const emit = defineEmits(["on-click"]);

    // 第二种ts方式
    const emit = defineEmits<{
        (e:"on-click",name:string):void
    }>()

    const send = () => {
        emit("on-click", "NB");
    };
</script>
```

- 父组件接收事件函数

```vue
<template>
<child @on-click="getString" />
</template>

<script setup lang="ts">
    import child from "./components/child.vue";

    const getString = (val: string) => {
        alert(val);
    };
</script>
```



#### （3）defineExpose

- 子组件暴露信息

```vue
<script setup lang="ts">
    import { defineExpose, ref } from "vue";

    const dataInit = () => {};
    const formData = ref({});
    // 暴露信息
    defineExpose({
        // 暴露方法
        dataInit,
        // 暴露数据
        formData,
    });
</script>
```



- 父组件接收信息

```vue
<template>
<childVue ref="child" />
</template>

<script setup lang="ts">
    import { ref } from "vue";
    import childVue from "./components/child.vue";

    const child = ref<InstanceType<typeof childVue>>();

    child.value?.dataInit
    child.value?.formData

</script>
```

### 2. 动态组件

```vue
<template>
// 第一种 字符串
<component :is="vueData[vueId].name"></component>
// 第二种 组件对象
<component :is="vueData[vueId].component"></component>
</template>

<script setup lang="ts">
    import { markRaw, reactive, ref } from "vue";
    import A from "./A.vue";
    import B from "./B.vue";

    const vueData = reactive([
        {
            name: "A",
            component: markRaw(A),
        },
        {
            name: "B",
            component: markRaw(B),
        },
    ]);
    const vueId = ref(0);
    // 也可以
    const vueName = shallowRef(A)
</script>


```



### 3. 组件插槽slot

- 父组件使用子组件

```vue
<!-- 父组件 -->
<template>
  <slotVue>
    <template v-slot:header> </template>
    <template v-slot:main> </template>
    <template v-slot:footer> </template>
<!-- #方式也是可以的 -->
<!-- <template #footer></template> -->
  </slotVue>
</template>

<script setup lang="ts">
import slotVue from "./components/slotVue.vue";
</script>
```

```vue
<!-- 子组件 -->
<template>
<div>
    <header class="header">
        <slot name="header"></slot>
    </header>
    <main class="main">
        <slot name="main"></slot>
    </main>

    <footer class="footer">
        <slot name="footer"></slot>
    </footer>
    </div>
</template>

<script setup lang="ts"></script>
```

- 子组件给父组件传值

```vue
<!-- 子组件 -->
<template>
<div>
    <slot :data="user" :index="1"></slot>
    </div>
</template>

<script setup lang="ts">
    import { ref } from "vue";

    const user = ref({
        name: "lhd",
        age: 1,
    });
</script>
```

```vue
<!-- 父组件 -->
<template>
  <slotVue>
    <template v-slot="{ data, index }">
      {{ data.name }}
    </template>
  </slotVue>
</template>

<script setup lang="ts">
import slotVue from "./components/slotVue.vue";
</script>
```

- 动态插槽

```vue
<!-- 父组件 -->
<template>
  <slotVue>
    <template #[name]>
    </template>
  </slotVue>
</template>

<script setup lang="ts">
import { ref } from "vue";
import slotVue from "./components/slotVue.vue";
const name = ref('header')
</script>
```



### 4. 异步组件Suspense

> 必须使用到Suspense组件，才能达到异步加载的效果

```vue
<template>
  <Suspense>
    <template #default>
      <!-- 展示真实信息 -->
      <slotVue # real></slotVue>
    </template>

    <template #fallback>
      <!-- 展示信息未加载玩成时的骨架信息 -->
      <skeletVue></skeletVue>
    </template>
  </Suspense>
</template>

<script setup lang="ts">
import { defineAsyncComponent, ref } from "vue";
import skeletVue from "./components/skelet.vue"
const slotVue = defineAsyncComponent(() => import("./components/slotVue.vue"));

</script>
```



### 5. 传送组件Teleport

> 传送到指定元素下，使用元素选择器选择，

```vue
<template>
      <Teleport to="body" :disabled="false">
        <TestVue></TestVue>
      </Teleport>
</template>

<script setup lang="ts">
import TestVue from './components/Test.vue'
</script>
```



### 6. 缓存组件信息keep-live

```vue
<template>
  <button @click="flog = !flog"></button>
  <!-- 保存组件中的信息（如表单信息） -->
  <!-- 开启后不做卸载 onUnmounted-->
  <!-- exclude不启用的组件  include启用的组件  max最大缓存组件的数量-->
  <keep-alive :exclude="[]" :include="[]" :max="10">
    <A v-if="flog"></A>
    <B v-else></B>
  </keep-alive>
</template>

<script setup lang="ts">
import { onUnmounted, ref } from "vue";
import A from "./components/A.vue";
import B from "./components/B.vue";

const flog = ref<boolean>(true);
</script>
```



### 7. 动画组件 tansition

#### （1）基础用法

> - `enter-from-class`
> - `enter-active-class`
> - `enter-to-class`
> - `leave-from-class`
> - `leave-active-class`
> - `leave-to-class`

```vue
<template>
  <button @click="flog = !flog">按钮</button>
  <transition name="fade">
    <div v-if="flog" class="box"></div>
  </transition>
</template>

<script setup lang="ts">
import { ref } from "vue";
const flog = ref(false);
</script>

<style>
.box {
  height: 200px;
  width: 200px;
  background-color: aqua;
}

/* 开始动画 */
.fade-enter-from {
  height: 0;
  width: 0;
  /* 动画的形式 */
  transform: rotate(360deg);
}

.fade-enter-active {
  transition: all 1.5s ease;
}

.fade-enter-to {
  height: 200px;
  width: 200px;
}

/* 结束动画 */
.fade-leave-from {
  height: 200px;
  width: 200px;
  /* 动画的形式 */
  transform: rotate(360deg);
}

.fade-leave-active {
  transition: all 1.5s ease;
}

.fade-leave-to {
  height: 0;
  width: 0;
}
</style>

```



#### （2）自定义动画animate

animate官网：[Animate.css | A cross-browser library of CSS animations.](https://animate.style/)

- 下载动画库,并引入

```bash
npm install animate.css -save
```

```js
import "animate.css";
```

- 在animate的官网下载想要的动画

> animate.css 版本为4时需要加上**animate__animated**  然后再加上复制的动画类名，例如：animate__bounceOut

```vue
<template>
  <button @click="flog = !flog">点击</button>
  <!-- duration动画时间 单位ms -->
  <!-- :duration="{enter:500,leave:1000}" 可以分别设置时间 -->
  <transition
    :duration="1000"
    enter-active-class="animate__animated animate__bounceOut"
    leave-active-class="animate__animated animate__bounceOut"
  >
    <div v-if="flog" class="box"></div>
  </transition>
</template>

<script setup lang="ts">
import { ref } from "vue";
import "animate.css";
const flog = ref(false);
</script>

<style scoped>
.box {
  height: 200px;
  width: 200px;
  background-color: aqua;
}
</style>
```

#### （3）动画生命周期函数

> 当只用 JavaScript 过渡的时候，在 **`enter` 和 `leave` 钩子中必须使用 `done` 进行回调**

```js
  @before-enter="beforeEnter" //对应enter-from
  @enter="enter"//对应enter-active
  @after-enter="afterEnter"//对应enter-to
  @enter-cancelled="enterCancelled"//显示过度打断
  @before-leave="beforeLeave"//对应leave-from
  @leave="leave"//对应enter-active
  @after-leave="afterLeave"//对应leave-to
  @leave-cancelled="leaveCancelled"//离开过度打断
```

```vue
<template>
  <button @click="flog = !flog">点击</button>
  <transition
    @before-enter="beforeEnter"
    @enter="enter"
    @after-enter="afterEnter"
    @enter-cancelled="enterCancelled"
    @before-leave="beforeLeave"
    @leave="leave"
    @after-leave="afterLeave"
    @leave-cancelled="leaveCancelled"
  >
    <div v-if="flog" class="box"></div>
  </transition>
</template>

<script setup lang="ts">
import { ref } from "vue";
import "animate.css";
const flog = ref(false);

const beforeEnter = (el: Element) => {
  console.log("进入之前");
};

const enter = (el: Element, done: Function) => {
  console.log("过度曲线");
};

const afterEnter = (el: Element) => {
  console.log("过度完成");
};

const enterCancelled = (el: Element) => {
  console.log("过度被打断");
};

const beforeLeave = (el: Element) => {
  console.log("离开之前");
};

const leave = (el: Element, done: Function) => {
  console.log("离开过度曲线");
};

const afterLeave = (el: Element) => {
  console.log("离开完成");
};

const leaveCancelled = (el: Element) => {
  console.log("离开曲线被打断");
};
</script>
```



#### （4）引用 gsap 动画库

gsap官网：[GreenSock](https://greensock.com/)

- 下载配置并引用

```bash
npm install gsap -S
```

```js
import  gsap  from 'gsap' 
```

- 正常使用动画的过度

```vue
<template>
  <button @click="flog = !flog">点击</button>
  <transition @before-enter="beforeEnter" @enter="enter" @leave="leave">
    <div v-if="flog" class="box"></div>
  </transition>
</template>

<script setup lang="ts">
import { ref } from "vue";
import "animate.css";
import gsap from "gsap";
const flog = ref(false);

const beforeEnter = (el: Element) => {
  console.log("进入之前");
  gsap.set(el, {
    height: 0,
    width: 0,
  });
};

const enter = (el: Element, done: gsap.Callback) => {
  console.log("过度曲线");
  gsap.to(el, {
    height: 200,
    width: 200,
    onComplete: done,
  });
};

const leave = (el: Element, done: gsap.Callback) => {
  console.log("离开过度曲线");
  gsap.to(el, {
    height: 0,
    width: 0,
    onComplete: done,
  });
};
</script>

<style scoped>
.box {
  height: 200px;
  width: 200px;
  background-color: aqua;
}
</style>

```

- 数字的过度

```vue
<template>
  <div>
    <input step="20" v-model="num.current" type="number" />
    <div>{{ num.tweenedNumber.toFixed(0) }}</div>
  </div>
</template>

<script setup lang="ts">
import { reactive, watch } from "vue";
import gsap from "gsap";
const num = reactive({
  tweenedNumber: 0,
  current: 0,
});

watch(
  () => num.current,
  (newVal) => {
    gsap.to(num, {
      duration: 1,
      tweenedNumber: newVal,
    });
  }
);
</script>
```



#### （5）appear初始化动画

> 首次渲染执行的动画

```js
appear-active-class=""
appear-from-class=""
appear-to-class=""
appear
```



#### （6）transition-group过度列表

> transition-group的使用方法和transition一样

- 基本使用示例

```vue
<template>
  <button @click="Push">Push</button>
  <button @click="Pop">Pop</button>

  <transition-group>
    <div class="item" style="margin: 10px" :key="item" v-for="item in list">
      {{ item }}
    </div>
  </transition-group>
</template>

<script setup lang="ts">
import { reactive } from "vue";

const list = reactive<number[]>([1, 2, 3, 4, 5, 6, 7, 8]);
const Push = () => {
  list.push(list.length + 1);
};
const Pop = () => {
  list.pop();
};
</script>

<style>
.item {
  height: 50px;
  width: 50px;
  background-color: aqua;
}
</style>
```



### 8. 依赖的注入

- provide注入依赖

```vue
<!-- 父组件注入依赖 -->
<template>
  <child></child>
</template>

<script setup lang="ts">
import child from "./components/child.vue";
import { provide, readonly, ref } from "vue";
const color = ref<string>("red");
// 依赖注入
provide("color", color);
// 加入readonly，子组件无法修改值
provide("color", readonly(color));
</script>
```

- inject读取依赖

```vue
<!-- 子组件接收依赖 -->
<template>
  <div class="box">子组件</div>
</template>

<script setup lang="ts">
import { inject, Ref } from "vue";
// 接收依赖
const color = inject<Ref<string>>("color");

// 断言式修改值
color!.value = "blue";
</script>

<style scoped>
.box {
  height: 200px;
  width: 200px;
  background-color: v-bind(color);
}
</style>

```



### 9. Mitt发布订阅模式

- 安装mitt

```bash
npm install mitt  -save
```

- main.ts初始化

```ts
import { createApp } from 'vue'
import App from './App.vue'
import mitt from 'mitt'
 
const Mit = mitt()
 
//TypeScript注册
// 由于必须要拓展ComponentCustomProperties类型才能获得类型提示
declare module "vue" {
    export interface ComponentCustomProperties {
        $Bus: typeof Mit
    }
}
 
const app = createApp(App)
 
//Vue3挂载全局API
app.config.globalProperties.$Bus = Mit
 
app.mount('#app')
```

> 使用方法通过emit派发， on 方法添加事件，off 方法移除，clear 清空所有

**A组件派发（emit）**

```vue
<template>
    <div>
        <h1>我是A</h1>
        <button @click="emit1">emit1</button>
        <button @click="emit2">emit2</button>
    </div>
</template>
 
<script setup lang='ts'>
import { getCurrentInstance } from 'vue'
const instance = getCurrentInstance();
const emit1 = () => {
    instance?.proxy?.$Bus.emit('on-num', 100)
}
const emit2 = () => {
    instance?.proxy?.$Bus.emit('*****', 500)
}
</script>
 
<style>
</style>
```

**B组件监听（on）**

```vue
<template>
    <div>
        <h1>我是B</h1>
    </div>
</template>
 
<script setup lang='ts'>
import { getCurrentInstance } from 'vue'
const instance = getCurrentInstance()
instance?.proxy?.$Bus.on('on-num', (num) => {
    console.log(num,'===========>B')
})
</script>
 
<style>
</style>
```

**监听所有事件（ on("*") ）**

```tsx
const Fn = (num: any) => {
    console.log(num, '===========>B')
}
instance?.proxy?.$Bus.on('on-num',Fn)//listen
instance?.proxy?.$Bus.off('on-num',Fn)//unListen
```

**移除监听事件（off）**

```tsx
const Fn = (num: any) => {
    console.log(num, '===========>B')
}
instance?.proxy?.$Bus.on('on-num',Fn)//listen
instance?.proxy?.$Bus.off('on-num',Fn)//unListen
```

**清空所有监听（clear）**

```tsx
instance?.proxy?.$Bus.all.clear() 
```



## 三、vue3全局操作

### 1. 全局hooks

> 利用官网上写好的hooks：[useTitle | VueUse](https://vueuse.org/core/useTitle/)
>
> - Vue3 的 hook函数 相当于 vue2 的 mixin, 不同在与 hooks 是函数
> - Vue3 的 hook函数 可以帮助我们提高代码的复用性, 让我们能在不同的组件中都利用 hooks 函数

#### （1）使用hooks

```vue
// 子组件
<template></template>

<script setup lang="ts">
    import { useAttrs } from 'vue';
    let attr = useAttrs()

    console.log(attr) // 输出数据
    // data: "data"
    // title: "A-vue"
</script>

<style scoped></style>
```

```vue
// 父组件
<template>
<A title="A-vue" data="data"></A>
</template>

<script setup lang="ts">
    import A from "./components/A.vue";
</script>

<style scoped></style>

```



#### （2）自定义hooks

- 案例1：固定图片地址转url

```vue
<template>
  <img id="img" src="./assets/img/1.jpg" alt="" />
</template>

<script setup lang="ts">
import A from "./components/A.vue";
 // 使用自定义的hooks
import useBase64 from "./hooks/index";

useBase64({
  el: "#img",
}).then((res) => {
  console.log(res.Baseurl);
});
</script>

<style scoped></style>

```

```ts
// hooks文件里
import { onMounted } from 'vue'
 
 
type Options = {
    el: string
}
 
type Return = {
    Baseurl: string | null
}
export default function (option: Options): Promise<Return> {
 
    return new Promise((resolve) => {
        onMounted(() => {
            const file: HTMLImageElement = document.querySelector(option.el) as HTMLImageElement;
            file.onload = ():void => {
                resolve({
                    Baseurl: toBase64(file)
                })
            }
 
        })
 
 
        const toBase64 = (el: HTMLImageElement): string => {
            const canvas: HTMLCanvasElement = document.createElement('canvas')
            const ctx = canvas.getContext('2d') as CanvasRenderingContext2D
            canvas.width = el.width
            canvas.height = el.height
            ctx.drawImage(el, 0, 0, canvas.width,canvas.height)
            console.log(el.width);
            
            return canvas.toDataURL('image/png')
 
        }
    })
 
 
}
```

### 2. 全局函数和变量

> 在main.ts中加载，需要使用到app.config.globalProperties去定义

```ts
import { createApp } from 'vue'
import './style.css'
import App from './App.vue'

export const app = createApp(App)
// 全局变量
app.config.globalProperties.$env = "env"
// 全局函数
app.config.globalProperties.$fun = {
    myFun() {

    }
}

app.mount('#app')
```

- 案例使用

main.ts中定义并声明文件

```ts
app.config.globalProperties.$filters = {
  format<T extends any>(str: T): string {
    return `$${str}`
  }
}

// 声明文件
type Filter = {
    format<T>(str: T): string
}
 
// 声明要扩充@vue/runtime-core包的声明.
// 这里扩充"ComponentCustomProperties"接口, 因为他是vue3中实例的属性的类型.
declare module 'vue' {
    export interface ComponentCustomProperties {
        $filters: Filter
    }
}
 
 
```

setup读值

```ts
import {ref,reactive,getCurrentInstance} from 'vue'
const app = getCurrentInstance()
console.log(app?.proxy?.$filters.format('js'))
```



### 3. 全局插件

- ### Loading.Vue

```vue
<template>
    <div v-if="isShow" class="loading">
        <div class="loading-content">Loading...</div>
    </div>
</template>
    
<script setup lang='ts'>
import { ref } from 'vue';
const isShow = ref(false)//定位loading 的开关
 
const show = () => {
    isShow.value = true
}
const hide = () => {
    isShow.value = false
}
//对外暴露 当前组件的属性和方法
defineExpose({
    isShow,
    show,
    hide
})
</script>
 
 
    
<style scoped lang="less">
.loading {
    position: fixed;
    inset: 0;
    background: rgba(0, 0, 0, 0.8);
    display: flex;
    justify-content: center;
    align-items: center;
    &-content {
        font-size: 30px;
        color: #fff;
    }
}
</style>
```

- ### Loading.ts

```ts
import {  createVNode, render, VNode, App } from 'vue';
import Loading from './index.vue'
 
export default {
    install(app: App) {
        //createVNode vue提供的底层方法 可以给我们组件创建一个虚拟DOM 也就是Vnode
        const vnode: VNode = createVNode(Loading)
        //render 把我们的Vnode 生成真实DOM 并且挂载到指定节点
        render(vnode, document.body)
        // Vue 提供的全局配置 可以自定义
        app.config.globalProperties.$loading = {
            show: () => vnode.component?.exposed?.show(),
            hide: () => vnode.component?.exposed?.hide()
        }
 
    }
}
```

- ### Main.ts

```ts
import Loading from './components/loading'
 
 
let app = createApp(App)
 
app.use(Loading)
 
 
type Lod = {
    show: () => void,
    hide: () => void
}
//编写ts loading 声明文件放置报错 和 智能提示
declare module '@vue/runtime-core' {
    export interface ComponentCustomProperties {
        $loading: Lod
    }
}
 
 
 
app.mount('#app')
```



## 四、vue3样式处理

### 1. 样式穿透

```css
:deep(.header-main){
    
}
```

