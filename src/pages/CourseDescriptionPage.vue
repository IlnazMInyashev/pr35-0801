<template>
  <div class="tab-content">
    <p>{{ course.description }}</p>
  </div>
</template>

<script setup>
import { inject } from 'vue'
const course = inject('course')
</script>

<style scoped>
.tab-content { padding: 0.5rem 0; }
</style>