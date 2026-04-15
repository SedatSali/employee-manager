<template>
  <div :class="['app-root', { dark: isDark }]">
    <button class="theme-toggle" @click="toggleTheme">
      {{ isDark ? '☀ Light Mode' : '🌙 Dark Mode' }}
    </button>

    <router-view />
  </div>
</template>

<script>
export default {
  name: 'App',
  data() {
    return {
      isDark: localStorage.getItem('theme') === 'dark',
    }
  },
  mounted() {
    this.applyTheme()
  },
  methods: {
    toggleTheme() {
      this.isDark = !this.isDark
      localStorage.setItem('theme', this.isDark ? 'dark' : 'light')
      this.applyTheme()
    },
    applyTheme() {
      document.body.classList.toggle('dark-mode', this.isDark)
    },
  },
}
</script>

<style>
body {
  margin: 0;
  font-family: Arial, Helvetica, sans-serif;
}

.app-root {
  --bg: #f4f6f8;
  --card-bg: #ffffff;
  --text: #1f2937;
  --muted: #666666;
  --border: #dddddd;
  --input-bg: #ffffff;
  --shadow: 0 6px 20px rgba(0, 0, 0, 0.06);
}

.app-root.dark {
  --bg: #111827;
  --card-bg: #1f2937;
  --text: #f9fafb;
  --muted: #cbd5e1;
  --border: #374151;
  --input-bg: #111827;
  --shadow: 0 6px 20px rgba(0, 0, 0, 0.35);
}

.theme-toggle {
  position: fixed;
  top: 16px;
  right: 16px;
  z-index: 9999;
  padding: 10px 14px;
  border: none;
  border-radius: 8px;
  background: #111827;
  color: white;
  cursor: pointer;
}

.app-root.dark .theme-toggle {
  background: #f9fafb;
  color: #111827;
}
</style>