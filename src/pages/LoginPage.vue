<template>
  <div class="page center">
    <h2>Вход</h2>
    <form @submit.prevent="login">
      <input v-model="password" type="password" placeholder="Пароль (введите '1234')" />
      <button type="submit">Войти</button>
    </form>
    <p v-if="error" class="error">{{ error }}</p>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { useRouter, useRoute } from 'vue-router'

const password = ref('')
const error = ref(null)
const router = useRouter()
const route = useRoute()

const login = () => {
  error.value = null
  if (password.value === '1234') {
    localStorage.setItem('authToken', 'demo')
    // Редирект на запрошенную страницу или в кабинет
    const redirect = route.query.redirect || '/dashboard'
    router.push(redirect)
  } else {
    error.value = 'Неверный пароль. Попробуйте "1234"'
  }
}
</script>

<style scoped>
.center { text-align: center; padding: 2rem; }
input { padding: 0.5rem; margin-right: 0.5rem; }
button { padding: 0.5rem 1rem; }
.error { color: #c62828; margin-top: 0.5rem; }
</style>