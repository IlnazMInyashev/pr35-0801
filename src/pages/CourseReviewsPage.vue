<template>
  <div class="tab-content">
    <div v-for="(review, index) in course.reviews" :key="index" class="review">
      <strong>{{ review.author }}</strong>
      <span class="rating">★ {{ review.rating }}</span>
      <p>{{ review.text }}</p>
    </div>
    <p v-if="course.reviews.length === 0">Отзывов пока нет.</p>
  </div>
</template>

<script setup>
import { inject } from 'vue'
const course = inject('course')
</script>

<style scoped>
.tab-content { padding: 0.5rem 0; }
.review { border-bottom: 1px solid #eee; padding: 0.5rem 0; }
.rating { color: #f5a623; margin-left: 0.5rem; }
</style>