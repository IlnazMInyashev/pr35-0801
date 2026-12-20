<template>
  <div class="tab-content">
    <ol>
      <li v-for="(topic, index) in course.program" :key="index">
        {{ topic }}
      </li>
    </ol>
  </div>
</template>

<script setup>
import { inject } from 'vue'
const course = inject('course')
</script>

<style scoped>
.tab-content { padding: 0.5rem 0; }
</style>