<template>
  <div class="page">
    <h1>Каталог курсов</h1>
    <p>Учебный проект по Vue Router.</p>
    <nav>
      <RouterLink to="/courses" class="nav-link">Курсы</RouterLink> |
      <RouterLink to="/products" class="nav-link">Товары</RouterLink> |
      <RouterLink to="/dashboard" class="nav-link">Личный кабинет</RouterLink> |
      <RouterLink to="/login" class="nav-link">Вход</RouterLink>
    </nav>
  </div>
</template>

<style scoped>
.nav-link {
  margin: 0 0.5rem;
  text-decoration: none;
  color: #42b983;
  font-weight: 600;
}
.nav-link:hover { text-decoration: underline; }
</style>