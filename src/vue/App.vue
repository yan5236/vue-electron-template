<script setup lang="ts">
import { ref } from 'vue'

const count = ref(0)
</script>

<template>
  <div class="min-h-screen bg-gray-900 flex items-center justify-center p-4">
    <div class="bg-gray-800 rounded-2xl shadow-2xl p-8 max-w-lg w-full border border-gray-700">
      
      <!-- 标题区域 -->
      <div class="text-center mb-8">
        <div class="inline-flex items-center justify-center w-16 h-16 bg-green-500 rounded-2xl mb-4 shadow-lg">
          <svg class="w-8 h-8 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 3v2m6-2v2M9 19v2m6-2v2M5 9H3m2 6H3m18-6h-2m2 6h-2M7 19h10a2 2 0 002-2V7a2 2 0 00-2-2H7a2 2 0 00-2 2v10a2 2 0 002 2zM9 9h6v6H9V9z"/>
          </svg>
        </div>
        <h1 class="text-3xl font-bold text-white mb-2">Vue Electron 模板</h1>
        <p class="text-gray-400">使用 Vue 3 + TypeScript 构建桌面应用</p>
      </div>

      <!-- 计数器卡片 -->
      <div class="bg-gray-700/50 rounded-xl p-6 mb-6 border border-gray-600">
        <div class="text-center">
          <p class="text-gray-400 mb-2">当前计数</p>
          <p class="text-5xl font-mono font-bold text-green-400 mb-4">{{ count }}</p>
          
          <div class="flex gap-3 justify-center">
            <button 
              @click="count--"
              class="px-5 py-2 bg-red-600 hover:bg-red-700 text-white font-medium rounded-lg shadow-lg transition-colors duration-200"
            >
              - 减少
            </button>
            <button 
              @click="count = 0"
              class="px-5 py-2 bg-gray-600 hover:bg-gray-500 text-white font-medium rounded-lg shadow-lg transition-colors duration-200"
            >
              重置
            </button>
            <button 
              @click="count++"
              class="px-5 py-2 bg-green-600 hover:bg-green-700 text-white font-medium rounded-lg shadow-lg transition-colors duration-200"
            >
              + 增加
            </button>
          </div>
        </div>
      </div>

      <!-- 特性列表 -->
      <div class="space-y-3 mb-6">
        <div class="flex items-center gap-3 bg-gray-700/30 p-4 rounded-lg border border-gray-700">
          <span class="text-2xl">⚡</span>
          <div>
            <p class="text-white font-medium">Vite</p>
            <p class="text-gray-400 text-sm">极速构建工具</p>
          </div>
        </div>
        <div class="flex items-center gap-3 bg-gray-700/30 p-4 rounded-lg border border-gray-700">
          <span class="text-2xl">📦</span>
          <div>
            <p class="text-white font-medium">TypeScript</p>
            <p class="text-gray-400 text-sm">类型安全支持</p>
          </div>
        </div>
        <div class="flex items-center gap-3 bg-gray-700/30 p-4 rounded-lg border border-gray-700">
          <span class="text-2xl">🎨</span>
          <div>
            <p class="text-white font-medium">TailwindCSS</p>
            <p class="text-gray-400 text-sm">原子化 CSS 框架</p>
          </div>
        </div>
      </div>

      <!-- 链接按钮 -->
      <div class="flex gap-3">
        <a 
          href="https://vuejs.org/" 
          target="_blank"
          class="flex-1 text-center px-4 py-3 bg-green-600 hover:bg-green-700 text-white font-medium rounded-lg shadow-lg transition-colors duration-200"
        >
          📖 Vue 文档
        </a>
        <a 
          href="https://www.electronjs.org/" 
          target="_blank"
          class="flex-1 text-center px-4 py-3 bg-gray-700 hover:bg-gray-600 text-white font-medium rounded-lg shadow-lg transition-colors duration-200 border border-gray-600"
        >
          ⚡ Electron
        </a>
      </div>

      <!-- 底部提示 -->
      <div class="mt-6 text-center pt-4 border-t border-gray-700">
        <p class="text-sm text-gray-500">
          ✨ 模板集成成功，开始构建你的桌面应用吧！
        </p>
      </div>
      
    </div>
  </div>
</template>

<style scoped>
</style>
