<template>
  <div class="page">
    <div class="login-wrapper">
      <div class="left-panel">
        <h1>Employee Manager</h1>
        <p class="welcome-text">A simple employee management system built with Vue.js.</p>

        <div class="features">
          <div class="feature-card">
            <h3>Manage Employees</h3>
            <p>Add, edit and delete employee records easily.</p>
          </div>

          <div class="feature-card">
            <h3>Track Departments</h3>
            <p>Organize employees by department and role.</p>
          </div>

          <div class="feature-card">
            <h3>Session Authentication</h3>
            <p>Protected pages with login and local session storage.</p>
          </div>
        </div>
      </div>

      <div class="right-panel">
        <div class="card">
          <h2>Login</h2>
          <p class="subtitle">Sign in to access the dashboard</p>

          <form @submit.prevent="login">
            <input v-model="username" type="text" placeholder="Username" />
            <input v-model="password" type="password" placeholder="Password" />
            <button type="submit">Login</button>
          </form>

          <p class="hint">Demo account: admin / 1234</p>
          <p v-if="error" class="error">{{ error }}</p>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: "LoginView",
  data() {
    return {
      username: "",
      password: "",
      error: "",
    };
  },
  methods: {
    login() {
      if (this.username === "admin" && this.password === "1234") {
        localStorage.setItem("isLoggedIn", "true");
        this.$router.push("/dashboard");
      } else {
        this.error = "Invalid username or password";
      }
    },
  },
};
</script>

<style scoped>
.page {
  min-height: 100vh;
  background: var(--bg);
  color: var(--text);
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 30px;
}

.login-wrapper {
  width: 100%;
  max-width: 1100px;
  display: grid;
  grid-template-columns: 1.2fr 0.9fr;
  background: var(--card-bg);
  border-radius: 20px;
  overflow: hidden;
  box-shadow: var(--shadow);
}

.left-panel {
  padding: 50px;
  background: linear-gradient(135deg, #1f6feb, #4c8df6);
  color: white;
}

.left-panel h1 {
  font-size: 42px;
  margin-bottom: 16px;
}

.welcome-text {
  font-size: 18px;
  margin-bottom: 30px;
  opacity: 0.95;
}

.features {
  display: grid;
  gap: 16px;
}

.feature-card {
  background: rgba(255, 255, 255, 0.14);
  padding: 20px;
  border-radius: 14px;
}

.feature-card h3 {
  margin-bottom: 8px;
}

.right-panel {
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 40px;
  background: var(--card-bg);
}

.card {
  width: 100%;
  max-width: 360px;
}

.card h2 {
  font-size: 32px;
  margin-bottom: 8px;
}

.subtitle {
  color: var(--muted);
  margin-bottom: 24px;
}

form {
  display: flex;
  flex-direction: column;
  gap: 14px;
}

input {
  padding: 14px;
  border: 1px solid var(--border);
  border-radius: 10px;
  font-size: 15px;
  outline: none;
  background: var(--input-bg);
  color: var(--text);
}

input:focus {
  border-color: #1f6feb;
}

button {
  padding: 14px;
  border: none;
  border-radius: 10px;
  background: #1f6feb;
  color: white;
  font-size: 16px;
  cursor: pointer;
}

.hint {
  margin-top: 16px;
  color: var(--muted);
  font-size: 14px;
}

.error {
  color: #d11a2a;
  margin-top: 10px;
  font-size: 14px;
}

@media (max-width: 900px) {
  .login-wrapper {
    grid-template-columns: 1fr;
  }

  .left-panel {
    display: none;
  }

  .right-panel {
    padding: 30px;
  }
}
</style>
