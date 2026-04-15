<template>
  <div class="page">
    <div class="topbar">
      <h1>Employees</h1>
      <div>
        <button @click="$router.push('/dashboard')">Dashboard</button>
        <button @click="$router.push('/profile')">Profile</button>
        <button @click="logout" class="logout">Logout</button>
      </div>
    </div>

    <div class="card">
      <h2>Employee List</h2>

      <p v-if="message" class="message success">{{ message }}</p>
      <p v-if="error" class="message error">{{ error }}</p>

      <div class="toolbar">
        <div class="search-box">
          <input
            v-model="searchText"
            type="text"
            placeholder="Search by name, department or email"
          />
        </div>

        <div class="sort-box">
          <select v-model="sortBy">
            <option value="">Sort By</option>
            <option value="name">Name</option>
            <option value="salary">Salary</option>
            <option value="department">Department</option>
          </select>
        </div>

        <div class="filter-box">
          <select v-model="selectedDepartment">
            <option value="">All Departments</option>
            <option v-for="department in departmentOptions" :key="department" :value="department">
              {{ department }}
            </option>
          </select>
        </div>
      </div>

      <div class="actions-bar">
        <button @click="exportCsv" class="export">Export CSV</button>
        <button @click="exportExcel" class="excel">Export Excel</button>
        <button @click="triggerImport" class="import-btn">Import CSV</button>

        <input ref="fileInput" type="file" accept=".csv" class="hidden-input" @change="importCsv" />
      </div>

      <form class="form" @submit.prevent="saveEmployee">
        <input v-model="newEmployee.name" type="text" placeholder="Full Name" />
        <input v-model="newEmployee.email" type="email" placeholder="Email" />
        <input v-model="newEmployee.position" type="text" placeholder="Position" />
        <input v-model="newEmployee.department" type="text" placeholder="Department" />
        <input v-model="newEmployee.salary" type="number" placeholder="Salary" />
        <input v-model="newEmployee.hireDate" type="date" />

        <button type="submit">
          {{ editIndex === null ? "Add Employee" : "Update Employee" }}
        </button>

        <button v-if="editIndex !== null" type="button" class="cancel" @click="resetForm">
          Cancel
        </button>
      </form>

      <table v-if="filteredEmployees.length">
        <thead>
          <tr>
            <th>Name</th>
            <th>Email</th>
            <th>Position</th>
            <th>Department</th>
            <th>Salary</th>
            <th>Hire Date</th>
            <th>Actions</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="(employee, index) in filteredEmployees" :key="index">
            <td>{{ employee.name }}</td>
            <td>{{ employee.email }}</td>
            <td>{{ employee.position }}</td>
            <td>{{ employee.department }}</td>
            <td>${{ employee.salary }}</td>
            <td>{{ employee.hireDate }}</td>
            <td class="actions">
              <button class="edit" @click="editEmployee(employee)">Edit</button>
              <button class="delete" @click="deleteEmployee(employee)">Delete</button>
            </td>
          </tr>
        </tbody>
      </table>

      <p v-else>No employees found.</p>
    </div>
  </div>
</template>

<script>
import * as XLSX from "xlsx";

export default {
  name: "EmployeesView",
  data() {
    return {
      employees: JSON.parse(localStorage.getItem("employees")) || [],
      searchText: "",
      sortBy: "",
      selectedDepartment: "",
      editIndex: null,
      message: "",
      error: "",
      newEmployee: {
        name: "",
        email: "",
        position: "",
        department: "",
        salary: "",
        hireDate: "",
      },
    };
  },
  computed: {
    departmentOptions() {
      const departments = this.employees
        .map((employee) => employee.department)
        .filter((department) => department);

      return [...new Set(departments)].sort((a, b) => a.localeCompare(b));
    },
    filteredEmployees() {
      const text = this.searchText.toLowerCase();

      const result = this.employees.filter((employee) => {
        const matchesSearch =
          (employee.name || "").toLowerCase().includes(text) ||
          (employee.department || "").toLowerCase().includes(text) ||
          (employee.email || "").toLowerCase().includes(text);

        const matchesDepartment =
          !this.selectedDepartment || employee.department === this.selectedDepartment;

        return matchesSearch && matchesDepartment;
      });

      if (this.sortBy === "name") {
        result.sort((a, b) => (a.name || "").localeCompare(b.name || ""));
      } else if (this.sortBy === "salary") {
        result.sort((a, b) => Number(a.salary || 0) - Number(b.salary || 0));
      } else if (this.sortBy === "department") {
        result.sort((a, b) => (a.department || "").localeCompare(b.department || ""));
      }

      return result;
    },
  },
  methods: {
    saveEmployee() {
      this.message = "";
      this.error = "";

      if (
        !this.newEmployee.name ||
        !this.newEmployee.email ||
        !this.newEmployee.position ||
        !this.newEmployee.department ||
        !this.newEmployee.salary ||
        !this.newEmployee.hireDate
      ) {
        this.error = "Please fill in all fields.";
        return;
      }

      if (!this.newEmployee.email.includes("@")) {
        this.error = "Please enter a valid email address.";
        return;
      }

      if (Number(this.newEmployee.salary) <= 0) {
        this.error = "Salary must be greater than 0.";
        return;
      }

      if (this.editIndex === null) {
        this.employees.push({ ...this.newEmployee });
        this.message = "Employee added successfully.";
      } else {
        this.employees[this.editIndex] = { ...this.newEmployee };
        this.message = "Employee updated successfully.";
      }

      localStorage.setItem("employees", JSON.stringify(this.employees));
      this.resetForm(false);
      this.clearNotifications();
    },
    editEmployee(employee) {
      this.message = "";
      this.error = "";
      const realIndex = this.employees.indexOf(employee);
      this.editIndex = realIndex;
      this.newEmployee = { ...employee };
    },
    deleteEmployee(employee) {
      this.message = "";
      this.error = "";

      const confirmed = window.confirm("Are you sure you want to delete this employee?");

      if (!confirmed) {
        return;
      }

      const realIndex = this.employees.indexOf(employee);
      this.employees.splice(realIndex, 1);
      localStorage.setItem("employees", JSON.stringify(this.employees));

      if (this.editIndex === realIndex) {
        this.resetForm(false);
      }

      this.message = "Employee deleted successfully.";
      this.clearNotifications();
    },
    exportCsv() {
      if (!this.employees.length) {
        this.error = "There are no employees to export.";
        this.message = "";
        this.clearNotifications();
        return;
      }

      const headers = ["name", "email", "position", "department", "salary", "hireDate"];

      const rows = this.employees.map((employee) =>
        headers
          .map((header) => {
            const value = employee[header] ?? "";
            return `"${String(value).replace(/"/g, '""')}"`;
          })
          .join(";"),
      );

      const csvContent = ["sep=;", headers.join(";"), ...rows].join("\n");
      const blob = new Blob(["\uFEFF" + csvContent], {
        type: "text/csv;charset=utf-8;",
      });
      const url = URL.createObjectURL(blob);

      const link = document.createElement("a");
      link.href = url;
      link.setAttribute("download", "employees.csv");
      document.body.appendChild(link);
      link.click();
      document.body.removeChild(link);

      URL.revokeObjectURL(url);

      this.error = "";
      this.message = "Employees exported successfully.";
      this.clearNotifications();
    },
    exportExcel() {
      if (!this.employees.length) {
        this.error = "There are no employees to export.";
        this.message = "";
        this.clearNotifications();
        return;
      }

      const data = this.employees.map((employee) => ({
        Name: employee.name || "",
        Email: employee.email || "",
        Position: employee.position || "",
        Department: employee.department || "",
        Salary: Number(employee.salary || 0),
        "Hire Date": employee.hireDate || "",
      }));

      const worksheet = XLSX.utils.json_to_sheet(data);
      const workbook = XLSX.utils.book_new();

      XLSX.utils.book_append_sheet(workbook, worksheet, "Employees");
      XLSX.writeFile(workbook, "employees.xlsx");

      this.error = "";
      this.message = "Employees exported to Excel successfully.";
      this.clearNotifications();
    },
    triggerImport() {
      this.$refs.fileInput.click();
    },
    importCsv(event) {
      const file = event.target.files[0];

      if (!file) {
        return;
      }

      const reader = new FileReader();

      reader.onload = (e) => {
        try {
          const text = e.target.result.replace(/^\uFEFF/, "");
          const lines = text
            .split(/\r?\n/)
            .map((line) => line.trim())
            .filter((line) => line);

          if (lines.length < 2) {
            this.error = "The CSV file is empty or invalid.";
            this.message = "";
            this.clearNotifications();
            return;
          }

          let startIndex = 0;
          if (lines[0].toLowerCase() === "sep=;") {
            startIndex = 1;
          }

          const headers = lines[startIndex]
            .split(";")
            .map((header) => header.replace(/^"|"$/g, "").trim());

          const requiredHeaders = ["name", "email", "position", "department", "salary", "hireDate"];

          const isValid = requiredHeaders.every((header) => headers.includes(header));

          if (!isValid) {
            this.error = "Invalid CSV format.";
            this.message = "";
            this.clearNotifications();
            return;
          }

          const importedEmployees = [];

          for (let i = startIndex + 1; i < lines.length; i++) {
            const values = lines[i]
              .split(";")
              .map((value) => value.replace(/^"|"$/g, "").replace(/""/g, '"').trim());

            if (values.length < headers.length) {
              continue;
            }

            const employee = {};
            headers.forEach((header, index) => {
              employee[header] = values[index] || "";
            });

            if (
              employee.name &&
              employee.email &&
              employee.position &&
              employee.department &&
              employee.salary &&
              employee.hireDate
            ) {
              importedEmployees.push(employee);
            }
          }

          if (!importedEmployees.length) {
            this.error = "No valid employees found in the CSV file.";
            this.message = "";
            this.clearNotifications();
            return;
          }

          this.employees = importedEmployees;
          localStorage.setItem("employees", JSON.stringify(this.employees));

          this.message = "Employees imported successfully.";
          this.error = "";
          this.clearNotifications();
        } catch {
          this.error = "Failed to import CSV file.";
          this.message = "";
          this.clearNotifications();
        }

        event.target.value = "";
      };

      reader.readAsText(file);
    },
    resetForm(clearMessages = true) {
      this.editIndex = null;
      this.newEmployee = {
        name: "",
        email: "",
        position: "",
        department: "",
        salary: "",
        hireDate: "",
      };

      if (clearMessages) {
        this.message = "";
        this.error = "";
      }
    },
    clearNotifications() {
      setTimeout(() => {
        this.message = "";
        this.error = "";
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
  background: #f4f6f8;
  padding: 30px;
}

.topbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 30px;
}

.card {
  background: white;
  padding: 24px;
  border-radius: 12px;
  overflow-x: auto;
}

.message {
  padding: 12px 14px;
  border-radius: 8px;
  margin-bottom: 14px;
  font-weight: 500;
}

.success {
  background: #eafaf0;
  color: #1d7a3a;
}

.error {
  background: #fdecec;
  color: #c62828;
}

.toolbar {
  display: grid;
  grid-template-columns: 2fr 1fr 1fr;
  gap: 12px;
  margin-bottom: 16px;
}

.actions-bar {
  display: flex;
  gap: 12px;
  margin-bottom: 16px;
  flex-wrap: wrap;
}

.hidden-input {
  display: none;
}

.form {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 10px;
  margin-bottom: 20px;
}

input,
select {
  width: 100%;
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 8px;
}

button {
  padding: 10px 14px;
  border: none;
  border-radius: 8px;
  background: #1f6feb;
  color: white;
  cursor: pointer;
}

.export {
  background: #198754;
}

.excel {
  background: #146c43;
}

.import-btn {
  background: #0d6efd;
}

.logout,
.delete {
  background: #d11a2a;
}

.edit {
  background: #f39c12;
}

.cancel {
  background: #6c757d;
}

.actions {
  display: flex;
  gap: 8px;
}

table {
  width: 100%;
  border-collapse: collapse;
}

th,
td {
  text-align: left;
  padding: 12px;
  border-bottom: 1px solid #ddd;
}

@media (max-width: 900px) {
  .toolbar,
  .form {
    grid-template-columns: 1fr;
  }

  .actions-bar {
    flex-direction: column;
  }
}
</style>
