<template>
  <div class="app">
    <header class="navbar">
      <div class="logo"> Gold Calculator</div>

      <nav>
        <button
          v-if="!isLoggedIn"
          class="btn ghost"
          @click="$router.push('/login')"
        >
          Login
        </button>

        <button
          v-if="!isLoggedIn"
          class="btn primary"
          @click="$router.push('/register')"
        >
          Register
        </button>

        <button
          v-if="isLoggedIn"
          class="btn ghost"
          @click="$router.push('/calculator')"
        >
          Calculator
        </button>

        <button
          v-if="isLoggedIn"
          class="btn danger"
          @click="logout"
        >
          Logout
        </button>
      </nav>
    </header>

    <main class="container">
      <router-view />
    </main>
  </div>
</template>

<script setup>
import { computed } from 'vue'
import { useRouter } from 'vue-router'

const router = useRouter()

const isLoggedIn = computed(() => {
  return !!localStorage.getItem('user')
})

const logout = () => {
  localStorage.removeItem('user')
  router.push('/login')
}
</script>

<style>
/* ---------- Global Reset ---------- */
* {
  box-sizing: border-box;
}

/* ---------- App Base ---------- */
body {
  margin: 0;
  font-family: 'Inter', system-ui, sans-serif;
  background: #f7f7f7;
  color: #222;
}

.app {
  min-height: 100vh;
}

/* ---------- Navbar ---------- */
.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 14px 28px;
  background: linear-gradient(135deg, #b8962e, #f2d06b);
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.15);
}

.logo {
  font-size: 1.3rem;
  font-weight: 700;
  color: #222;
}

/* ---------- Buttons ---------- */
.btn {
  border: none;
  padding: 8px 14px;
  margin-left: 10px;
  border-radius: 6px;
  font-size: 0.9rem;
  cursor: pointer;
  transition: all 0.2s ease;
}

.btn.primary {
  background: #222;
  color: #fff;
}

.btn.primary:hover {
  background: #000;
}

.btn.ghost {
  background: transparent;
  color: #222;
  border: 1px solid rgba(0, 0, 0, 0.2);
}

.btn.ghost:hover {
  background: rgba(0, 0, 0, 0.05);
}

.btn.danger {
  background: #e74c3c;
  color: white;
}

.btn.danger:hover {
  background: #c0392b;
}

/* ---------- Main Content ---------- */
.container {
  max-width: 1200px;
  margin: auto;
  padding: 30px 20px;
}
</style>
