<template>
  <div class="container mt-5">
    <div class="text-center">
      <nav class="mb-2">
        <span class="text-success fw-bold">Employee</span> | <span>Show Employee</span>
      </nav>
      <h1 class="display-6 mb-4">Employee List</h1>
    </div>

    <button class="btn btn-primary mb-3 shadow-sm">Add+</button>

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
                <button class="btn btn-danger btn-sm">Delete</button>
              </div>
            </td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';
import axios from 'axios';

const employees = ref([]);

const fetchEmployees = async () => {
  try {
    // เรียกไปยังไฟล์ PHP ที่คุณเขียนไว้
    const response = await axios.get('http://localhost/final_68700477/php_api/get_employees.php');
    employees.value = response.data;
  } catch (error) {
    console.error("เกิดข้อผิดพลาดในการดึงข้อมูล:", error);
  }
};

onMounted(fetchEmployees);
</script>

