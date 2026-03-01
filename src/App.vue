<template>
  <div id="app">
    <nav class="navbar navbar-expand-lg navbar-light bg-light mb-4 shadow-sm">
      <div class="container justify-content-center">
        <ul class="navbar-nav flex-row gap-4">
          <li class="nav-item">
            <a class="nav-link" :class="{'text-success fw-bold': currentView === 'show'}" 
               href="#" @click.prevent="currentView = 'show'">Employee</a>
          </li>
          <li class="nav-item">
            <a class="nav-link" :class="{'text-success fw-bold': currentView === 'add'}" 
               href="#" @click.prevent="currentView = 'add'">Show Employee</a>
          </li>
        </ul>
      </div>
    </nav>

    <div v-if="currentView === 'show'" class="container">
      <div class="text-center mb-4">
        <h1 class="display-6">Employee List</h1>
      </div>

      <button class="btn btn-primary mb-3" @click="currentView = 'add'">Add+</button>

      <div class="table-responsive">
        <table class="table table-bordered align-middle text-center shadow-sm">
          <thead class="table-light">
            <tr>
              <th style="width: 15%">รูปภาพ</th>
              <th>รหัส</th>
              <th>ชื่อ</th>
              <th>นามสกุล</th>
              <th>ที่อยู่</th>
              <th>เบอร์โทรศัพท์</th>
              <th style="width: 15%">แก้ไข/ลบ</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="emp in employees" :key="emp.emp_id">
              <td>
                <img :src="'http://localhost/final_68700477/' + emp.image" 
                     class="img-fluid rounded" style="max-height: 80px;">
              </td>
              <td>{{ emp.emp_id }}</td>
              <td>{{ emp.first_name }}</td>
              <td>{{ emp.last_name }}</td>
              <td>{{ emp.address }}</td>
              <td>{{ emp.phone }}</td>
              <td>
                <div class="d-flex justify-content-center gap-1">
                  <button class="btn btn-warning btn-sm">Edit</button>
                  <button class="btn btn-danger btn-sm" @click="deleteEmployee(emp.emp_id)">Delete</button>
                </div>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>

    <div v-if="currentView === 'add'" class="container text-center">
      <h2>Add New Employee Form</h2>
      <button class="btn btn-secondary mt-3" @click="currentView = 'show'">Back</button>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';
import axios from 'axios';

const currentView = ref('show'); // ใช้สลับหน้า
const employees = ref([]);

// ดึงข้อมูล
const fetchEmployees = async () => {
  try {
    const response = await axios.get('http://localhost/final_68700477/php_api/get_employees.php');
    employees.value = response.data;
  } catch (error) {
    console.error("Error:", error);
  }
};

// ลบข้อมูล (ข้อ 2.2 & 2.4)
const deleteEmployee = async (id) => {
  if (confirm("Are you sure you want to delete this employee?")) {
    try {
      await axios.post('http://localhost/final_68700477/php_api/delete_employee.php', {
        emp_id: id
      });
      fetchEmployees(); // อัปเดตตารางทันที
    } catch (error) {
      alert("Delete failed!");
    }
  }
};

onMounted(fetchEmployees);
</script>

<style>
.nav-link { cursor: pointer; }
.text-success { color: #198754 !important; }
</style>