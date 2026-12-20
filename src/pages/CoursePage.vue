<template>
  <div class="page">
    <div v-if="loading" class="spinner">Загрузка курса...</div>

    <div v-else-if="error" class="error">
      <p>{{ error }}</p>
      <RouterLink to="/courses" class="btn-back">← Назад к списку</RouterLink>
    </div>

    <div v-else-if="course">
      <h1>{{ course.title }}</h1>
      <p class="category">{{ course.category }}</p>

      <nav class="tabs">
        <RouterLink :to="{ name: 'CourseDescription', params: { id: id } }" class="tab">
          Описание
        </RouterLink>
        <RouterLink :to="{ name: 'CourseProgram', params: { id: id } }" class="tab">
          Программа
        </RouterLink>
        <RouterLink :to="{ name: 'CourseReviews', params: { id: id } }" class="tab">
          Отзывы
        </RouterLink>
      </nav>

      <RouterView v-slot="{ Component }">
        <component :is="Component" :course="course" />
      </RouterView>

      <RouterLink to="/courses" class="btn-back">← Назад к списку</RouterLink>
    </div>
  </div>
</template>

<script setup>
import { ref, watch, onMounted, provide } from 'vue'
import { fetchCourseById } from '../data/courses'

const props = defineProps({
  id: { type: [String, Number], required: true }
})

const course = ref(null)
const loading = ref(true)
const error = ref(null)

const load = async () => {
  loading.value = true
  error.value = null
  course.value = null
  try {
    course.value = await fetchCourseById(props.id)
    provide('course', course)
  } catch (e) {
    error.value = e.message || 'Курс не найден'
  } finally {
    loading.value = false
  }
}

watch(() => props.id, load)
onMounted(load)
</script>

<style scoped>
.category {
  display: inline-block;
  background: #eef;
  padding: 0.15rem 0.5rem;
  border-radius: 4px;
  font-size: 0.85rem;
  margin-bottom: 1rem;
}
.tabs { display: flex; gap: 0.5rem; margin: 1rem 0; }
.tab {
  padding: 0.4rem 0.9rem;
  border: 1px solid #ccc;
  border-radius: 4px;
  text-decoration: none;
  color: #333;
}
.tab.router-link-active {
  background: #42b983;
  color: white;
  border-color: #42b983;
}
.btn-back {
  display: inline-block;
  margin-top: 1rem;
  padding: 0.5rem 1rem;
  text-decoration: none;
  background: #eee;
  color: #333;
  border-radius: 4px;
}
.btn-back:hover { background: #ddd; }
.spinner { padding: 1rem; color: #666; font-style: italic; }
.error { color: #c62828; padding: 1rem; }
</style>