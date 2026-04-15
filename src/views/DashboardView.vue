<template>
  <div class="page">
    <div class="topbar">
      <div>
        <h1>Dashboard</h1>
        <p class="subtitle">Welcome back to Employee Manager</p>
      </div>
      <div>
        <button @click="$router.push('/employees')">Employees</button>
        <button @click="$router.push('/profile')">Profile</button>
        <button @click="logout" class="logout">Logout</button>
      </div>
    </div>

    <div class="stats">
      <div class="stat-card">
        <h3>Total Employees</h3>
        <p>{{ employees.length }}</p>
      </div>

      <div class="stat-card">
        <h3>Total Salary</h3>
        <p>{{ totalSalary }}</p>
      </div>

      <div class="stat-card">
        <h3>Departments</h3>
        <p>{{ uniqueDepartments }}</p>
      </div>
    </div>

    <div class="content-grid">
      <div class="card">
        <h2>Recent Employees</h2>
        <ul v-if="recentEmployees.length" class="employee-list">
          <li v-for="(employee, index) in recentEmployees" :key="index">
            <strong>{{ employee.name }}</strong>
            <span>{{ employee.position }} - {{ employee.department }}</span>
          </li>
        </ul>
        <p v-else>No employees added yet.</p>
      </div>

      <div class="card">
        <h2>Quick Actions</h2>

        <p v-if="message" class="message success">{{ message }}</p>

        <div class="actions">
          <button @click="$router.push('/employees')">Manage Employees</button>
          <button @click="clearEmployees" class="danger">Clear All Employees</button>
        </div>
      </div>
    </div>

    <div class="card chart-card">
      <h2>Employees by Department</h2>
      <canvas ref="departmentChart"></canvas>
    </div>

    <div class="card departments-card">
      <h2>Department Table</h2>
      <table v-if="departmentStats.length">
        <thead>
          <tr>
            <th>Department</th>
            <th>Employees</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="(item, index) in departmentStats" :key="index">
            <td>{{ item.department }}</td>
            <td>{{ item.count }}</td>
          </tr>
        </tbody>
      </table>
      <p v-else>No department data available.</p>
    </div>
  </div>
</template>

<script>
import { Chart, registerables } from "chart.js";

Chart.register(...registerables);

export default {
  name: "DashboardView",
  data() {
    return {
      employees: JSON.parse(localStorage.getItem("employees")) || [],
      message: "",
      chartInstance: null,
    };
  },
  computed: {
    totalSalary() {
      const total = this.employees.reduce((sum, employee) => {
        return sum + Number(employee.salary || 0);
      }, 0);
      return `$${total}`;
    },
    uniqueDepartments() {
      const departments = new Set(
        this.employees.map((employee) => employee.department).filter((department) => department),
      );
      return departments.size;
    },
    recentEmployees() {
      return [...this.employees].slice(-5).reverse();
    },
    departmentStats() {
      const stats = {};

      this.employees.forEach((employee) => {
        const department = employee.department || "Unknown";
        stats[department] = (stats[department] || 0) + 1;
      });

      return Object.keys(stats).map((department) => ({
        department,
        count: stats[department],
      }));
    },
  },
  mounted() {
    this.renderChart();
  },
  updated() {
    this.renderChart();
  },
  beforeUnmount() {
    if (this.chartInstance) {
      this.chartInstance.destroy();
    }
  },
  methods: {
    renderChart() {
      if (!this.$refs.departmentChart) return;

      if (this.chartInstance) {
        this.chartInstance.destroy();
      }

      const labels = this.departmentStats.map((item) => item.department);
      const data = this.departmentStats.map((item) => item.count);

      this.chartInstance = new Chart(this.$refs.departmentChart, {
        type: "bar",
        data: {
          labels,
          datasets: [
            {
              label: "Employees",
              data,
              borderWidth: 1,
            },
          ],
        },
        options: {
          responsive: true,
          maintainAspectRatio: false,
        },
      });
    },
    clearEmployees() {
      const confirmed = window.confirm("Are you sure you want to delete all employees?");

      if (!confirmed) {
        return;
      }

      localStorage.removeItem("employees");
      this.employees = [];
      this.message = "All employees were deleted successfully.";

      setTimeout(() => {
        this.message = "";
      }, 2500);
    },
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

.subtitle {
  color: var(--muted);
  margin-top: 6px;
}

.stats {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
  margin-bottom: 30px;
}

.stat-card {
  background: var(--card-bg);
  color: var(--text);
  padding: 24px;
  border-radius: 14px;
  box-shadow: var(--shadow);
}

.stat-card h3 {
  margin-bottom: 10px;
  color: var(--muted);
  font-size: 18px;
}

.stat-card p {
  font-size: 28px;
  font-weight: bold;
  color: #1f6feb;
}

.content-grid {
  display: grid;
  grid-template-columns: 2fr 1fr;
  gap: 20px;
  margin-bottom: 20px;
}

.card {
  background: var(--card-bg);
  color: var(--text);
  padding: 24px;
  border-radius: 14px;
  box-shadow: var(--shadow);
}

.chart-card {
  height: 420px;
  margin-bottom: 20px;
}

.departments-card table {
  width: 100%;
  border-collapse: collapse;
  margin-top: 12px;
}

.departments-card th,
.departments-card td {
  text-align: left;
  padding: 12px;
  border-bottom: 1px solid var(--border);
}

.employee-list {
  list-style: none;
  padding: 0;
  margin: 0;
}

.employee-list li {
  padding: 12px 0;
  border-bottom: 1px solid var(--border);
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.actions {
  display: flex;
  flex-direction: column;
  gap: 12px;
  margin-top: 16px;
}

.message {
  padding: 12px 14px;
  border-radius: 8px;
  margin-top: 12px;
  margin-bottom: 14px;
  font-weight: 500;
}

.success {
  background: #eafaf0;
  color: #1d7a3a;
}

button {
  padding: 10px 14px;
  margin-left: 10px;
  border: none;
  border-radius: 8px;
  background: #1f6feb;
  color: white;
  cursor: pointer;
}

.actions button {
  margin-left: 0;
}

.logout,
.danger {
  background: #d11a2a;
}

@media (max-width: 900px) {
  .stats,
  .content-grid {
    grid-template-columns: 1fr;
  }
}
</style>
