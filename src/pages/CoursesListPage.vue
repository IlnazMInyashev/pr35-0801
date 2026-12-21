<template>
  <div class="page">
    <h1>Каталог курсов</h1>

    <div class="filters">
      <button
        v-for="cat in categories"
        :key="cat.value"
        :class="{ active: filter === cat.value }"
        @click="setFilter(cat.value)"
      >
        {{ cat.label }}
      </button>
    </div>

    <div v-if="loading" class="spinner">Загрузка...</div>

    <div v-else-if="error" class="error">
      {{ error }}
      <button @click="load">Повторить</button>
    </div>

    <div v-else class="course-list">
      <div v-for="course in filteredCourses" :key="course.id" class="course-card">
        <h3>{{ course.title }}</h3>
        <span class="category">{{ course.category }}</span>
        <RouterLink
          :to="{ name: 'Course', params: { id: course.id } }"
          class="btn-more"
        >
          Подробнее
        </RouterLink>
      </div>
      <p v-if="filteredCourses.length === 0">Нет курсов в выбранной категории.</p>
    </div>
  </div>
  <BackHome />
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { fetchCourses } from '../data/courses'
import BackHome from '../components/BackHome.vue'

const route = useRoute()
const router = useRouter()

const categories = [
  { value: 'all', label: 'Все' },
  { value: 'frontend', label: 'Frontend' },
  { value: 'backend', label: 'Backend' }
]

const filter = ref(route.query.category || 'all')
const courses = ref([])
const loading = ref(true)
const error = ref(null)

const load = async () => {
  loading.value = true
  error.value = null
  try {
    courses.value = await fetchCourses()
  } catch (e) {
    error.value = e.message || 'Ошибка загрузки'
  } finally {
    loading.value = false
  }
}

const filteredCourses = computed(() => {
  if (filter.value === 'all') return courses.value
  return courses.value.filter(c => c.category === filter.value)
})

const setFilter = (value) => {
  filter.value = value
  router.push({ name: 'Courses', query: { category: value } })
}

onMounted(load)
</script>

<style scoped>
.filters button {
  padding: 0.5rem 1rem;
  margin-right: 0.5rem;
  border: 1px solid #ccc;
  background: #fff;
  cursor: pointer;
}
.filters button.active {
  background: #42b983;
  color: white;
  border-color: #42b983;
}
.course-list { margin-top: 1rem; }
.course-card {
  border: 1px solid #eee;
  padding: 1rem;
  margin-bottom: 0.75rem;
  border-radius: 6px;
}
.category {
  display: inline-block;
  background: #eef;
  padding: 0.15rem 0.5rem;
  border-radius: 4px;
  font-size: 0.85rem;
  margin-left: 0.5rem;
}
.btn-more {
  display: inline-block;
  margin-top: 0.5rem;
  color: #42b983;
  text-decoration: none;
  font-weight: 600;
}
.btn-more:hover { text-decoration: underline; }
.spinner { padding: 1rem; color: #666; font-style: italic; }
.error { color: #c62828; padding: 1rem; }
.error button { margin-left: 0.5rem; }
</style>