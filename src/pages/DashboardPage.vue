<template>
  <div class="page">
    <h1>Личный кабинет</h1>
    <p>Вы авторизованы.</p>
    <BackHome />
    <button @click="logout" class="btn-danger">Выйти</button>
  </div>
</template>

<script setup>
import { useRouter } from 'vue-router'
import BackHome from '../components/BackHome.vue'

const router = useRouter()

const logout = () => {
  localStorage.removeItem('authToken')
  router.push({ name: 'Login' })
}
</script>

<style scoped>
.btn-danger {
  padding: 0.5rem 1rem;
  background: #c62828;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}
</style>