<template>
  <div class="test-element-plus">
    <h2>Element Plus 测试组件</h2>
    <el-button type="primary" @click="handleClick">测试按钮</el-button>
    <el-alert
      v-if="showAlert"
      title="成功提示"
      type="success"
      description="这是 Element Plus 组件按需引入的示例"
      show-icon
      closable
    />
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'

const showAlert = ref(false)

const handleClick = () => {
  showAlert.value = true
  setTimeout(() => {
    showAlert.value = false
  }, 3000)
}
</script>

<style scoped>
.test-element-plus {
  padding: 20px;
}
</style>