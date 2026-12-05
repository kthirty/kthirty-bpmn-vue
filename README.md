<h1 align="center">
    KThirty Bpmn Vue Process UI
</h1>
<p align="center">
    <img alt="GitHub stars" src="https://img.shields.io/github/stars/kthirty/kthirty-bpmn-vue?style=flat&logo=github" />
    <img alt="GitHub stars" src="https://img.shields.io/github/forks/kthirty/kthirty-bpmn-vue?style=flat&logo=github" />
</p>

基于 Vue 3 + TypeScript 的流程设计器组件库，面向 Flowable / Activiti。

## 安装

```bash
pnpm add kthirty-bpmn-vue3
# 或 npm i kthirty-bpmn-vue3
```

对等依赖：`vue ^3.4.0`。

## 使用

引入样式（推荐 `exports` 子路径）：

```ts
import 'kthirty-bpmn-vue3/css'
```

### 完整组件

```vue
<script setup lang="ts">
import type { ListenerType } from 'kthirty-bpmn-vue3'
import { BpmnDesigner } from 'kthirty-bpmn-vue3'
import { ref } from 'vue'

const xml = ref('')
</script>

<template>
  <div style="width: 100vw; height: 100vh">
    <BpmnDesigner
      v-model:xml="xml"
      :option="{
        panel: {
          processEngine: 'flowable',
          Listener: {
            dataSource: (_type: ListenerType) => [],
          },
        },
      }"
    />
  </div>
</template>
```

### 按需引入单组件

减小入口体积时可只引子路径（仍会共用主包逻辑，样式仍需 `kthirty-bpmn-vue3/css`）：

```ts
import BpmnDesigner from 'kthirty-bpmn-vue3/BpmnDesigner'
```

可用子路径：`BpmnDesigner`、`Designer`、`Panel`、`Toolbar`、`SelectableDrawer`。

### 流程校验

```ts
import { validateBpmn, type ValidateBpmnOptions } from 'kthirty-bpmn-vue3'

const result = await validateBpmn({ processEngine: 'flowable', failOn: 'error' })
```

也可使用 `validateBpmnXml`、`isBpmnValid`、`refreshCanvasLint`。

### 全局注册（可选）

```ts
import KThirtyBpmnVue from 'kthirty-bpmn-vue3'
import 'kthirty-bpmn-vue3/css'

app.use(KThirtyBpmnVue)
```

## 构建产物

执行 `pnpm build` 后 `dist/` 包含：

| 产物 | 说明 |
|------|------|
| `kthirty-bpmn-vue.js` / `.umd.cjs` / `.iife.js` | 主入口（ES / UMD / CDN） |
| `entries/*.js` | 子路径按需入口 |
| `types/` | TypeScript 声明 |
| `style.css` | 样式（对应 `kthirty-bpmn-vue3/css`） |

## 本地开发

```bash
pnpm dev          # 示例应用 http://localhost:9000
pnpm build:example # 构建 GitHub Pages 示例
pnpm docs:dev     # 文档站点
```

## 相关链接

- [在线预览](https://blog.kthirty.top/kthirty-bpmn-vue/)
- [使用文档](https://blog.kthirty.top/kthirty-bpmn-vue/docs/)
- [bpmn-js](https://bpmn.io/)
- [我的博客](https://blog.kthirty.top)