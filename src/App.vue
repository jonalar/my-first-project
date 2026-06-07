<template>
  <div id="app">
    <NavBar />
    <div class="theme-toggle">
      <button @click="toggleTheme">
        {{ themeStore.isDark ? '☀️ 亮色模式' : '🌙 暗色模式' }}
      </button>
    </div>
    <main>
      <RouterView />
    </main>
    <Footer />
  </div>
</template>
<script setup>
import NavBar from './components/NavBar.vue'
import Footer from './components/Footer.vue'

import { useThemeStore } from './stores/theme'
const themeStore = useThemeStore()
const { toggleTheme } = themeStore
</script>

<style>
/* 全局CSS变量（浅色主题） */
:root {
  --bg-color: #ffffff;
  --text-color: #333333;
  --card-bg: #f9f9f9;
  --border-color: #e0e0e0;
}

/* 深色主题 */
html.dark {
  --bg-color: #1a1a1a;
  --text-color: #e0e0e0;
  --card-bg: #2d2d2d;
  --border-color: #444;
}

body {
  background-color: var(--bg-color);
  color: var(--text-color);
  transition: background-color 0.3s, color 0.3s;
}

.theme-toggle {
  position: fixed;
  bottom: 20px;
  right: 20px;
  z-index: 999;
}
.theme-toggle button {
  background: var(--card-bg);
  border: 1px solid var(--border-color);
  border-radius: 30px;
  padding: 0.5rem 1rem;
  cursor: pointer;
  color: var(--text-color);
}
</style>