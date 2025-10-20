<template>
  <div class="login-container">
    <div class="login-box">
      <h2>Login do Atendente</h2>
      <form @submit.prevent="handleLogin">
        <div class="input-group">
          <label for="username">Usuário</label>
          <input type="text" id="username" v-model="username" required />
        </div>
        <div class="input-group">
          <label for="password">Senha</label>
          <input type="password" id="password" v-model="password" required />
        </div>
        <p v-if="error" class="error-message">{{ error }}</p>
        <button type="submit" :disabled="isLoading">
          {{ isLoading ? 'Entrando...' : 'Entrar' }}
        </button>
      </form>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import axios from 'axios'

const username = ref('')
const password = ref('')
const error = ref(null)
const isLoading = ref(false)
const emit = defineEmits(['loggedIn'])

const loginApiUrl = 'https://localhost:7119/api/auth/login'

async function handleLogin() {
  isLoading.value = true
  error.value = null
  try {
    const response = await axios.post(loginApiUrl, {
      username: username.value,
      password: password.value,
    })
    emit('loggedIn', response.data.token)
  } catch {
    error.value = 'Usuário ou senha inválidos. Tente novamente.'
  } finally {
    isLoading.value = false
  }
}
</script>

<style scoped>
.login-container {
  display: flex;
  align-items: center;
  justify-content: center;
  height: 100vh;
  background-color: #f0f2f5;
}
.login-box {
  background: white;
  padding: 40px;
  border-radius: 8px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  width: 100%;
  max-width: 400px;
  text-align: center;
}
h2 {
  margin-bottom: 30px;
  color: #2c3e50;
}
.input-group {
  margin-bottom: 20px;
  text-align: left;
}
label {
  display: block;
  margin-bottom: 5px;
  font-weight: bold;
}
input {
  width: 100%;
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
  box-sizing: border-box;
}
button {
  width: 100%;
  padding: 12px;
  background-color: #28a745;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 16px;
  font-weight: bold;
}
button:disabled {
  background-color: #a0a0a0;
}
.error-message {
  color: #dc3545;
}
</style>
