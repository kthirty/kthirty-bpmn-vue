## 快速上手

与仓库根目录 [README](https://github.com/kthirty/kthirty-bpmn-vue) 一致，包名为 **kthirty-bpmn-vue3**。

### 安装

```bash
pnpm add kthirty-bpmn-vue3
```

### 使用

```vue
<script setup lang="ts">
import { BpmnDesigner } from 'kthirty-bpmn-vue3'
import 'kthirty-bpmn-vue3/css'
import { ref } from 'vue'

const xml = ref('')
</script>

<template>
  <div style="width: 100vw; height: 100vh">
    <BpmnDesigner v-model:xml="xml" />
  </div>
</template>
```

子路径按需引入、流程校验 API 与构建产物说明见 README。