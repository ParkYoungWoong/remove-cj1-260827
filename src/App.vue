<script setup lang="ts">
import { RouterView, RouterLink } from 'vue-router'
</script>

<template>
  <header class="header">
    <RouterLink to="/" class="brand">무비 파인더</RouterLink>
    <nav>
      <RouterLink to="/movies">영화 검색</RouterLink>
      <RouterLink to="/about">소개</RouterLink>
    </nav>
  </header>
  <main class="main">
    <RouterView />
  </main>
</template>

<style scoped>
.header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  max-width: 1120px;
  margin: 0 auto;
  padding: 16px 20px;
}
.brand {
  font-size: 18px;
  font-weight: 700;
  letter-spacing: -0.01em;
  color: #16181d;
  text-decoration: none;
}
nav {
  display: flex;
  gap: 4px;
}
nav a {
  padding: 6px 12px;
  border-radius: 6px;
  font-size: 14px;
  color: #5b6270;
  text-decoration: none;
}
nav a:hover {
  background-color: #f1f3f5;
  color: #16181d;
}
nav a.router-link-active {
  color: #007bff;
  font-weight: 600;
}
.header a:focus-visible,
.main :deep(a:focus-visible) {
  outline: 2px solid #007bff;
  outline-offset: 2px;
}
.main {
  max-width: 1120px;
  margin: 0 auto;
  padding: 8px 20px 48px;
}
</style>
