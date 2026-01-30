<template>
    <div class="auth-wrapper">
      <div class="auth-card">
        <h2>Welcome Back</h2>
        <p class="subtitle">Login to access the gold calculator</p>
  
        <input
          v-model="email"
          type="email"
          placeholder="Email address"
        />
  
        <input
          v-model="password"
          type="password"
          placeholder="Password"
        />
  
        <button class="btn primary" @click="login">
          Login
        </button>
  
        <p class="switch">
          Don’t have an account?
          <span @click="$router.push('/register')">Register</span>
        </p>
      </div>
    </div>
  </template>
  
  <script setup>
  import { ref } from 'vue'
  import { useRouter } from 'vue-router'
  
  const email = ref('')
  const password = ref('')
  const router = useRouter()
  
  const login = () => {
    const user = JSON.parse(localStorage.getItem('user'))
    if (user && user.email === email.value && user.password === password.value) {
      router.push('/calculator')
    } else {
      alert('Invalid credentials')
    }
  }
  </script>
  
  <style scoped>
  .auth-wrapper {
    min-height: calc(100vh - 70px);
    display: flex;
    align-items: center;
    justify-content: center;
  }
  
  .auth-card {
    width: 340px;
    background: white;
    padding: 28px;
    border-radius: 14px;
    box-shadow: 0 15px 35px rgba(0, 0, 0, 0.12);
    text-align: center;
  }
  
  .auth-card h2 {
    margin-bottom: 6px;
  }
  
  .subtitle {
    font-size: 0.9rem;
    color: #777;
    margin-bottom: 20px;
  }
  
  .auth-card input {
    width: 100%;
    padding: 10px 12px;
    margin-bottom: 12px;
    border-radius: 8px;
    border: 1px solid #ddd;
  }
  
  .btn.primary {
    width: 100%;
    margin-top: 10px;
    padding: 10px;
    background: #b8962e;
    border: none;
    border-radius: 8px;
    color: white;
    font-weight: 600;
    cursor: pointer;
  }
  
  .btn.primary:hover {
    background: #a58425;
  }
  
  .switch {
    margin-top: 15px;
    font-size: 0.9rem;
  }
  
  .switch span {
    color: #b8962e;
    font-weight: 600;
    cursor: pointer;
  }
  </style>
  