<script setup lang="ts">
import TheLoader from '@/components/TheLoader.vue'

const { variant = 'primary', loading = false } = defineProps<{
  variant?: 'primary' | 'secondary' | 'danger'
  loading?: boolean
}>()
</script>

<template>
  <button :class="variant" :disabled="loading" :aria-busy="loading">
    <slot v-if="!loading"></slot>
    <TheLoader v-else color="currentColor" :size="16" :weight="3" />
  </button>
</template>

<style scoped>
button {
  border: none;
  min-width: 70px;
  height: 32px;
  padding: 0 14px;
  border-radius: 5px;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  display: flex;
  justify-content: center;
  align-items: center;
}
button:hover:not(:disabled) {
  filter: brightness(1.2);
}
button:focus-visible {
  outline: 2px solid #16181d;
  outline-offset: 2px;
}
button:disabled {
  cursor: default;
}
button.primary {
  background-color: #007bff;
  color: #fff;
}
button.secondary {
  background-color: #bcc1c8;
  color: #000;
}
button.danger {
  background-color: #f72439;
  color: #fff;
}
</style>
