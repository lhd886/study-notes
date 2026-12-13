

# Vue3 Flow

# 一、 基本使用

### 1. 安装依赖

```bash
npm install @braks/vue-flow
# 或
yarn add @braks/vue-flow
```

------

### 2. 基本使用示例

#### 组件代码

```vue
<template>
  <div style="width: 100%; height: 600px">
    <VueFlow
      v-model:nodes="nodes"
      v-model:edges="edges"
      @connect="onConnect"
      @node-click="onNodeClick"
    />
  </div>
</template>

<script setup>
import { ref } from 'vue';
import { VueFlow } from '@braks/vue-flow';

// 引入默认样式
import '@braks/vue-flow/dist/style.css';
import '@braks/vue-flow/dist/theme-default.css';

// 节点和边的数据
const nodes = ref([
  {
    id: '1',
    label: '节点 1',
    position: { x: 0, y: 0 },
    type: 'input', // 输入节点（可指定类型）
  },
  {
    id: '2',
    label: '节点 2',
    position: { x: 200, y: 100 },
  },
]);

const edges = ref([
  { id: 'e1-2', source: '1', target: '2', label: '连线' },
]);

// 处理连线事件
const onConnect = (connection) => {
  edges.value.push({
    id: `${connection.source}-${connection.target}`,
    ...connection,
  });
};

// 处理节点点击
const onNodeClick = (event, node) => {
  console.log('点击节点:', node);
};
</script>
```

------

### 3. 关键功能说明

#### 节点和边配置

- **节点 (Nodes)**:
  - `id`: 唯一标识
  - `position`: { x, y } 坐标
  - `type`: 节点类型（如 `input`、`output`、`default`）
  - `data`: 自定义数据
- **边 (Edges)**:
  - `source`: 起始节点ID
  - `target`: 目标节点ID
  - `animated`: 是否显示流动动画
  - `label`: 连线文本

#### 事件处理

- `@connect`: 当用户拖拽连接线时的回调
- `@node-click`: 点击节点事件
- `@edge-click`: 点击连线事件
- `@pane-ready`: 画布初始化完成事件

#### 响应式数据

使用 `v-model:nodes` 和 `v-model:edges` 实现数据双向绑定，动态更新节点和边。

------

### 4. 自定义节点样式

```vue
<template>
  <VueFlow :nodes="nodes" :edges="edges">
    <template #node-custom="{ data, label }">
      <div class="custom-node">
        {{ label }}
        <div class="subtitle">{{ data.subtitle }}</div>
      </div>
    </template>
  </VueFlow>
</template>

<script setup>
const nodes = ref([
  {
    id: '3',
    label: '自定义节点',
    position: { x: 100, y: 200 },
    type: 'custom', // 指定类型为 'custom'
    data: { subtitle: '副标题' },
  },
]);
</script>

<style>
.custom-node {
  padding: 10px;
  background: #fff;
  border: 2px solid #4CAF50;
  border-radius: 5px;
  text-align: center;
}
.subtitle {
  color: #666;
  font-size: 0.8em;
}
</style>
```

------

### 5. 常用配置选项

```vue
<VueFlow
  :nodes="nodes"
  :edges="edges"
  :fit-view-on-init="true"
  :snap-to-grid="true"
  :snap-grid="[15, 15]"
  :zoom-on-double-click="false"
  :nodes-draggable="true"
  :edge-updater-radius="10"
/>
```

------

### 6. 注意事项

1. **样式引入**：必须导入库的 CSS 文件以确保正确渲染。
2. **节点位置**：默认坐标原点在画布左上角。
3. **动态更新**：直接修改 `nodes.value` 或 `edges.value` 会自动触发视图更新。
4. **性能优化**：处理大规模数据时，考虑使用 `useVueFlow` 的组合式 API 进行优化。

------

### 官方文档

- [vue-flow 文档](https://vueflow.dev/)
- 更多高级功能（如插件、交互控制）建议参考官方示例。

# 二、属性

## **Nodes（节点）属性**

每个节点对象包含以下属性：

### **基础属性**

| 属性名     | 类型                       | 必填 | 默认值      | 说明                                             |
| :--------- | :------------------------- | :--- | :---------- | :----------------------------------------------- |
| `id`       | `string`                   | ✅    | -           | 节点的唯一标识符（必须唯一）                     |
| `position` | `{ x: number, y: number }` | ✅    | -           | 节点的坐标（画布左上角为原点）                   |
| `type`     | `string`                   | ❌    | `'default'` | 节点类型（如 `'input'`, `'output'`, `'custom'`） |
| `label`    | `string` | `VNode`         | ❌    | `''`        | 节点显示的文本或自定义模板                       |
| `data`     | `object`                   | ❌    | `{}`        | 自定义数据，用于传递额外信息（如业务数据）       |

------

### **样式属性**

| 属性名           | 类型                                                  | 说明                                                         |
| :--------------- | :---------------------------------------------------- | :----------------------------------------------------------- |
| `style`          | `CSSProperties`                                       | 内联样式（如 `{ background: '#fff', border: '1px solid #333' }`） |
| `class`          | `string`                                              | 自定义 CSS 类名                                              |
| `sourcePosition` | `Position` (`'top'`, `'bottom'`, `'left'`, `'right'`) | 节点作为源时的连接点位置                                     |
| `targetPosition` | `Position`                                            | 节点作为目标时的连接点位置                                   |
| `hidden`         | `boolean`                                             | 是否隐藏节点                                                 |

------

### **交互属性**

| 属性名        | 类型      | 说明                                                |
| :------------ | :-------- | :-------------------------------------------------- |
| `draggable`   | `boolean` | 是否允许拖拽节点（覆盖全局 `nodes-draggable` 配置） |
| `selectable`  | `boolean` | 是否允许选中节点                                    |
| `connectable` | `boolean` | 是否允许连接该节点                                  |
| `selected`    | `boolean` | 初始是否选中节点                                    |

------

### **高级属性**

| 属性名       | 类型     | 说明                                      |
| :----------- | :------- | :---------------------------------------- |
| `dragHandle` | `string` | 指定拖拽区域的选择器（如 `.drag-handle`） |
| `zIndex`     | `number` | 控制节点的层级（越大越靠上）              |

------

### **示例节点配置**

```vue
const nodes = ref([
  {
    id: 'node-1',
    position: { x: 100, y: 200 },
    type: 'input',
    label: '开始',
    data: { priority: 'high' },
    style: { backgroundColor: '#f0f0f0', border: '2px solid #4CAF50' },
    sourcePosition: 'right', // 连接点从右侧伸出
    targetPosition: 'left',
    draggable: true,
    selectable: false,
  },
]);
```

------

## **Edges（边）属性**

每个边对象包含以下属性：

### **基础属性**

| 属性名   | 类型               | 必填 | 默认值      | 说明                                              |
| :------- | :----------------- | :--- | :---------- | :------------------------------------------------ |
| `id`     | `string`           | ✅    | -           | 边的唯一标识符（建议唯一）                        |
| `source` | `string`           | ✅    | -           | 源节点ID                                          |
| `target` | `string`           | ✅    | -           | 目标节点ID                                        |
| `label`  | `string` | `VNode` | ❌    | `''`        | 边上的文本或自定义模板                            |
| `type`   | `string`           | ❌    | `'default'` | 边类型（如 `'step'`, `'smoothstep'`, `'custom'`） |

------

### **样式属性**

| 属性名        | 类型            | 说明                                                   |
| :------------ | :-------------- | :----------------------------------------------------- |
| `style`       | `CSSProperties` | 内联样式（如 `{ stroke: '#ff0000', strokeWidth: 2 }`） |
| `class`       | `string`        | 自定义 CSS 类名                                        |
| `animated`    | `boolean`       | 是否显示流动动画（默认 `false`）                       |
| `markerStart` | `string`        | 起点箭头类型（如 `'arrow'`）                           |
| `markerEnd`   | `string`        | 终点箭头类型（如 `'arrow'`）                           |
| `hidden`      | `boolean`       | 是否隐藏边                                             |

------

### **交互属性**

| 属性名       | 类型      | 说明           |
| :----------- | :-------- | :------------- |
| `selectable` | `boolean` | 是否允许选中边 |
| `selected`   | `boolean` | 初始是否选中边 |

------

### **高级属性**

| 属性名             | 类型     | 说明                            |
| :----------------- | :------- | :------------------------------ |
| `sourceHandle`     | `string` | 指定源节点的连接点句柄ID        |
| `targetHandle`     | `string` | 指定目标节点的连接点句柄ID      |
| `interactionWidth` | `number` | 边的可点击区域宽度（默认 `10`） |

------

### **示例边配置**

```vue
const edges = ref([
  {
    id: 'edge-1',
    source: 'node-1',
    target: 'node-2',
    label: '流程',
    markerEnd: 'arrow',
    animated: true,
    style: { stroke: '#666', strokeWidth: 3 },
    selectable: false,
  },
]);
```

------

## **常用场景配置**

### 1. **动态更新节点位置**

```js
// 移动节点到 (300, 400)
nodes.value = nodes.value.map(node => {
  if (node.id === 'node-1') {
    return { ...node, position: { x: 300, y: 400 } };
  }
  return node;
});
```

### 2. **自定义箭头样式**

```js
/* 全局覆盖箭头颜色和大小 */
.vue-flow__arrowhead {
  fill: #ff0000;
}
.vue-flow__marker path {
  transform: scale(1.5);
}
```

### 3. **禁用特定节点的拖拽**

```js
nodes.value = nodes.value.map(node => ({
  ...node,
  draggable: node.id !== 'node-2', // node-2 不可拖拽
}));
```

------

## **注意事项**

1. **唯一性**：`id` 必须全局唯一，避免节点/边冲突。
2. **响应式更新**：直接修改 `nodes.value` 或 `edges.value` 会自动触发视图更新。
3. **自定义类型**：若使用 `type: 'custom'`，需定义对应的插槽模板（如 `<template #node-custom>`）。

# 三、事件

### **1. 节点事件（Node Events）**

| 事件名                  | 触发时机         | 回调参数                          | 说明                                   |
| :---------------------- | :--------------- | :-------------------------------- | :------------------------------------- |
| **`@node-click`**       | 点击节点         | `(event: MouseEvent, node: Node)` | 点击节点时触发，返回事件对象和节点实例 |
| **`@node-drag`**        | 拖拽节点过程中   | `(event: MouseEvent, node: Node)` | 节点被拖拽时实时触发                   |
| **`@node-drag-start`**  | 开始拖拽节点     | `(event: MouseEvent, node: Node)` | 拖拽开始时触发                         |
| **`@node-drag-end`**    | 结束拖拽节点     | `(event: MouseEvent, node: Node)` | 拖拽结束时触发                         |
| **`@node-mouse-enter`** | 鼠标移入节点区域 | `(event: MouseEvent, node: Node)` | 类似 Hover 效果                        |
| **`@node-mouse-leave`** | 鼠标移出节点区域 | `(event: MouseEvent, node: Node)` | 离开节点时触发                         |

**示例代码：**

```js
<VueFlow 
  @node-click="(e, node) => console.log('点击节点:', node)"
  @node-drag="(e, node) => updateNodePosition(node)"
/>
```

------

### **2. 边事件（Edge Events）**

| 事件名                  | 触发时机           | 回调参数                                  | 说明               |
| :---------------------- | :----------------- | :---------------------------------------- | :----------------- |
| **`@edge-click`**       | 点击边             | `(event: MouseEvent, edge: Edge)`         | 点击边时触发       |
| **`@edge-updated`**     | 边的端点被拖拽调整 | `(edge: Edge, newConnection: Connection)` | 边被重新连接时触发 |
| **`@edge-mouse-enter`** | 鼠标移入边区域     | `(event: MouseEvent, edge: Edge)`         | 类似 Hover 效果    |
| **`@edge-mouse-leave`** | 鼠标移出边区域     | `(event: MouseEvent, edge: Edge)`         | 离开边时触发       |

**示例代码：**

```js
<VueFlow 
  @edge-click="(e, edge) => deleteEdge(edge.id)"
  @edge-updated="(edge, conn) => validateEdge(conn)"
/>
```

------

### **3. 画布事件（Pane Events）**

| 事件名             | 触发时机             | 回调参数                                  | 说明               |
| :----------------- | :------------------- | :---------------------------------------- | :----------------- |
| **`@pane-click`**  | 点击画布空白区域     | `(event: MouseEvent)`                     | 点击画布时触发     |
| **`@pane-scroll`** | 滚动画布             | `(event: WheelEvent)`                     | 鼠标滚轮滚动时触发 |
| **`@pane-move`**   | 拖动画布（平移视图） | `(event: MouseEvent, viewport: Viewport)` | 拖动画布时触发     |
| **`@pane-ready`**  | 画布初始化完成       | `(vueFlowInstance: VueFlow)`              | 画布加载完成后触发 |

**示例代码：**

```js
<VueFlow 
  @pane-click="deselectAllElements"
  @pane-ready="(instance) => storeFlowInstance(instance)"
/>
```

------

### **4. 连接事件（Connection Events）**

| 事件名               | 触发时机           | 回调参数                                          | 说明                   |
| :------------------- | :----------------- | :------------------------------------------------ | :--------------------- |
| **`@connect`**       | 用户拖拽创建新连接 | `(connection: Connection)`                        | 成功连接两个节点时触发 |
| **`@connect-start`** | 开始拖拽连接线     | `(event: MouseEvent, startHandle: HandleElement)` | 连接线拖拽开始时触发   |
| **`@connect-end`**   | 结束拖拽连接线     | `(event: MouseEvent)`                             | 连接线拖拽结束时触发   |

**示例代码：**

```js
<VueFlow 
  @connect="(conn) => addEdge(conn)"
  @connect-start="logConnectionStart"
/>
```

------

### **5. 元素变化事件（Elements Change）**

| 事件名              | 触发时机                         | 回调参数                  | 说明           |
| :------------------ | :------------------------------- | :------------------------ | :------------- |
| **`@nodes-change`** | 节点数据变化（拖拽、删除、更新） | `(changes: NodeChange[])` | 节点变动时触发 |
| **`@edges-change`** | 边数据变化（删除、更新）         | `(changes: EdgeChange[])` | 边变动时触发   |

**示例代码：**

```vue
<VueFlow 
  @nodes-change="handleNodeUpdates"
  @edges-change="handleEdgeUpdates"
/>
```

------

### **6. 视图适应事件（Viewport Events）**

| 事件名                 | 触发时机       | 回调参数                                  | 说明                           |
| :--------------------- | :------------- | :---------------------------------------- | :----------------------------- |
| **`@viewport-change`** | 视图缩放或平移 | `(viewport: Viewport)`                    | 视图变化时触发（如缩放、平移） |
| **`@move-end`**        | 视图移动结束   | `(event: MouseEvent, viewport: Viewport)` | 拖动画布结束                   |
| **`@zoom-end`**        | 视图缩放结束   | `(event: WheelEvent, viewport: Viewport)` | 缩放操作结束                   |

------

### **完整示例：事件综合使用**

```vue
<template>
  <div style="width: 100vw; height: 100vh">
    <VueFlow
      v-model:nodes="nodes"
      v-model:edges="edges"
      @node-click="onNodeClick"
      @edge-click="onEdgeClick"
      @connect="onConnect"
      @pane-ready="onPaneReady"
      @viewport-change="onViewportChange"
    />
  </div>
</template>

<script setup>
import { ref } from 'vue';
import { VueFlow } from '@braks/vue-flow';

// 节点和边数据
const nodes = ref([...]);
const edges = ref([...]);

// 事件处理函数
const onNodeClick = (event, node) => {
  console.log('点击节点:', node.id);
};

const onEdgeClick = (event, edge) => {
  console.log('点击边:', edge.id);
};

const onConnect = (connection) => {
  edges.value.push({ ...connection, markerEnd: 'arrow' });
};

const onPaneReady = (instance) => {
  instance.fitView(); // 自动适配视图
};

const onViewportChange = (viewport) => {
  console.log('当前视图缩放比例:', viewport.zoom);
};
</script>
```

------

### **关键说明**

1. **事件参数**：大多数事件会返回原生事件对象（如 `MouseEvent`）和相关元素实例（如 `Node` 或 `Edge`）。
2. **动态响应**：通过事件可以实现动态交互，如增删节点、验证连接合法性、同步视图状态等。
3. **性能优化**：高频事件（如 `@node-drag`）避免执行复杂逻辑，防止卡顿。

------

### **官方文档参考**

- 详细事件列表：[vue-flow 事件文档](https://vueflow.dev/guide/events.html)
- 高级用法（如自定义事件）：建议结合组合式 API `useVueFlow` 使用。