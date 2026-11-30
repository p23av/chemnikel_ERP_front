<template>
  <div class="login-container">
    <h1>Авторизация</h1>
    <form @submit.prevent="handleLogin" class="login-form">
      <div class="form-group">
        <label for="username">Логин:</label>
        <input
          id="username"
          v-model="username"
          type="text"
          placeholder="Введите ваш логин"
          required
        />
      </div>
      <div class="form-group">
        <label for="password">Пароль:</label>
        <input
          id="password"
          v-model="password"
          type="password"
          placeholder="Введите ваш пароль"
          required
        />
      </div>
      <button type="submit" class="submit-btn" :disabled="authStore.isLoading">
        {{ authStore.isLoading ? 'Вход...' : 'Войти' }}
      </button>
      <div v-if="errorMessage" class="error-message">{{ errorMessage }}</div>
    </form>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { useRouter } from 'vue-router'
import { useAuthStore } from '@/stores/auth'

const username = ref('')
const password = ref('')
const errorMessage = ref('')

const router = useRouter()
const authStore = useAuthStore()

const handleLogin = async () => {
  errorMessage.value = ''

  try {
    await authStore.login(username.value, password.value)
    await authStore.fetchUser()
    await router.push('/dashboard')
  } catch (error: any) {
    // Плагин ofetch при 401 бросает Error('Unauthorized'), при прочих ошибках API — тело ответа,
    // при недоступном сервере (502, сеть, таймаут) — FetchError без тела ответа.
    if (error?.message === 'Unauthorized' || error?.detail) {
      errorMessage.value = 'Неверный логин или пароль'
    } else {
      errorMessage.value = 'Сервер недоступен. Попробуйте позже или сообщите администратору.'
    }
    console.error('Ошибка авторизации:', error)
  }
}
</script>

<style scoped>
.login-container {
  max-width: 400px;
  margin: 2rem auto;
  padding: 2rem;
  border-radius: 8px;
  box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
}

.login-form {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

input {
  padding: 0.5rem;
  border: 1px solid #ccc;
  border-radius: 4px;
}

.submit-btn {
  padding: 0.75rem;
  background-color: #42b983;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  transition: background-color 0.3s;
}

.submit-btn:hover {
  background-color: #3aa876;
}

.submit-btn:disabled {
  background-color: #9e9e9e;
  cursor: wait;
}

.error-message {
  color: #ff4444;
  margin-top: 1rem;
}
</style>
