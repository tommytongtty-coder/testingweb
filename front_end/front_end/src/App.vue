<template>
  <div class="container">
    <h1>{{ title }}</h1>
    <p>这是你部署在 Azure VMSS + Nginx 上的 Vue 应用首页。</p>
    <button @click="fetchGreeting">hello</button>
    <p v-if="greeting">{{ greeting }}</p>
  </div>
</template>

<script setup>
import { ref } from 'vue'

// 页面标题
const title = ref('欢迎来到我的 Vue 应用')

// 从 /api/hello 拉取后端数据示例
const greeting = ref('')
async function fetchGreeting() {

    greeting.value = 'hello' 
  
}
</script>

<style scoped>
.container {
  max-width: 600px;
  margin: 4rem auto;
  padding: 0 1rem;
  text-align: center;
}
h1 {
  font-size: 2rem;
  color: #42b983;
  margin-bottom: 1rem;
}
button {
  background: #42b983;
  border: none;
  color: white;
  padding: 0.6rem 1.2rem;
  font-size: 1rem;
  border-radius: 4px;
  cursor: pointer;
  margin-top: 1rem;
}
button:hover {
  background: #369a6f;
}
p {
  margin-top: 1rem;
  color: #333;
}
</style>