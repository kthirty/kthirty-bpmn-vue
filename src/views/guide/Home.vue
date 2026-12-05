<script setup lang="ts">
import type { ListenerType } from 'packages'
import { BpmnDesigner } from 'packages'
import { ref } from 'vue'

const xml = ref('')

const listenerDataSource = [
  {
    value: {
      event: 'PROCESS_COMPLETED',
      type: 'class',
      value: 'top.kthirty.flow.listener.TableFieldEditer',
      field: [
        { name: 'tableName', type: 'string', value: '${tableName}' },
        { name: 'tableColumn', type: 'string', value: '${tableColumn}' },
        { name: 'columnValue', type: 'string', value: '${columnValue}' },
      ],
    },
    label: '表字段修改监听',
    description: '修改表字段为指定值',
    extraParam: [
      { value: 'tableName', label: '表名', required: true },
      { value: 'tableColumn', label: '表字段', required: true },
      { value: 'columnValue', label: '值', required: true, defaultValue: '1' },
    ],
  },
]
</script>

<template>
  <div class="designer-div">
    <BpmnDesigner
      v-model:xml="xml"
      :option="{
        panel: {
          processEngine: 'flowable',
          Listener: {
            dataSource: (type: ListenerType) => listenerDataSource,
          },
        },
      }"
    />
  </div>
</template>

<style lang="less">
.designer-div {
  height: 100vh;
}
</style>