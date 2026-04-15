<template>
  <div class="page">
    <div class="topbar">
      <h1>User Profile</h1>

      <div>
        <button @click="$router.push('/dashboard')">Dashboard</button>
        <button @click="$router.push('/employees')">Employees</button>
        <button @click="logout" class="logout">Logout</button>
      </div>
    </div>

    <div class="card">
      <h2>Account Information</h2>

      <div class="profile-grid">
        <div class="profile-item">
          <strong>Username</strong>
          <span>{{ username }}</span>
        </div>

        <div class="profile-item">
          <strong>Role</strong>
          <span>Administrator</span>
        </div>

        <div class="profile-item">
          <strong>Status</strong>
          <span class="status">Logged In</span>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: "ProfileView",
  data() {
    return {
      username: "admin",
    };
  },
  methods: {
    logout() {
      localStorage.removeItem("isLoggedIn");
      this.$router.push("/login");
    },
  },
};
</script>

<style scoped>
.page {
  min-height: 100vh;
  background: var(--bg);
  color: var(--text);
  padding: 30px;
}

.topbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 30px;
}

.card {
  background: var(--card-bg);
  padding: 30px;
  border-radius: 12px;
  max-width: 600px;
  box-shadow: var(--shadow);
}

.profile-grid {
  display: grid;
  gap: 20px;
  margin-top: 20px;
}

.profile-item {
  display: flex;
  justify-content: space-between;
  padding: 12px;
  border-bottom: 1px solid var(--border);
}

.status {
  color: green;
  font-weight: bold;
}

button {
  padding: 10px 14px;
  border: none;
  border-radius: 8px;
  background: #1f6feb;
  color: white;
  cursor: pointer;
  margin-left: 10px;
}

.logout {
  background: #d11a2a;
}
</style>
