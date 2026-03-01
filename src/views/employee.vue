<template>
  <div class="container mt-4">
    <h2 class="mb-3">ข้อมูลพนักงาน</h2>
    
<div class="mb-3 text-end">
   <div class="mb-3 text-end">
    <button class="btn btn-primary shadow-sm" @click="openAddModal">
        Add+ <i class="bi bi-person-plus"></i>
    </button>
</div>

    <!-- ตารางแสดงข้อมูลลูกค้า -->
    <table class="table table-bordered table-striped">
      <thead class="table-primary"> <tr>
          <th>รูปภาพ</th> <th>รหัส</th>
          <th>ชื่อ</th>
          <th>นามสกุล</th>
          <th>ที่อยู่</th>
          <th>เบอร์โทรศัพท์</th>
          <th>แก้ไข/ลบ</th> </tr>
      </thead>
      <tbody>
        <tr v-for="employee in employees" :key="employee.emp_id">
          <td>
            <img :src="'http://localhost/final_68700477/' + employee.image" 
                 width="60" class="img-thumbnail shadow-sm" v-if="employee.image">
          </td>
          <td>{{ employee.emp_id }}</td>
          <td>{{ employee.first_name }}</td>
          <td>{{ employee.last_name }}</td>
          <td>{{ employee.address }}</td>
          <td>{{ employee.phone }}</td>
          <td>
            <div class="btn-group">
              <button class="btn btn-warning btn-sm" @click="openEditModal(employee)">Edit</button>
              <button class="btn btn-danger btn-sm" @click="deleteEmployee(employee.emp_id)">Delete</button>
            </div>
          </td>
        </tr>
      </tbody>

<div class="modal fade" id="editModal" tabindex="-1" aria-hidden="true">
  <div class="modal-dialog">
    <div class="modal-content">
      <div class="modal-header bg-primary text-white">
        <h5 class="modal-title">{{ isEditMode ? 'แก้ไขข้อมูลพนักงาน' : 'เพิ่มพนักงานใหม่' }}</h5>
        <button type="button" class="btn-close" data-bs-dismiss="modal"></button>
      </div>
      <div class="modal-body text-start">
        <form @submit.prevent="saveEmployee">
          <div class="mb-3">
            <label class="form-label">ชื่อ</label>
            <input v-model="editEmployee.first_name" type="text" class="form-control" required>
          </div>
          <div class="mb-3">
            <label class="form-label">นามสกุล</label>
            <input v-model="editEmployee.last_name" type="text" class="form-control" required>
          </div>
          <div class="mb-3">
            <label class="form-label">ที่อยู่</label>
            <textarea v-model="editEmployee.address" class="form-control" rows="2" required></textarea>
          </div>
          <div class="mb-3">
            <label class="form-label">เบอร์โทรศัพท์</label>
            <input v-model="editEmployee.phone" type="text" class="form-control" required>
          </div>
          <div class="mb-3">
            <label class="form-label">รูปภาพพนักงาน</label>
            <input type="file" @change="onFileChange" class="form-control" accept="image/*">
          </div>
          <div class="text-end mt-3">
            <button type="button" class="btn btn-secondary me-2" data-bs-dismiss="modal">ยกเลิก</button>
            <button type="submit" class="btn btn-success">บันทึกข้อมูล</button>
          </div>
        </form>
      </div>
    </div>
  </div>
</div>


    </table>

    <!-- Loading -->
    <div v-if="loading" class="text-center">
      <p>กำลังโหลดข้อมูล...</p>
    </div>

    <!-- Error -->
    <div v-if="error" class="alert alert-danger">
      {{ error }}

    </div>
  </div>
</template>

<script>
import { ref, onMounted } from "vue";

export default {
  name: "employeeList",
  setup() {
    const employees = ref([]);
    const loading = ref(true);
    const error = ref(null);

    // ฟังก์ชันดึงข้อมูลจาก API
    const fetchEmployees = async () => {
      try {
        const response = await fetch("http://localhost/final_68700477/php_api/get_employees.php");
        if (!response.ok) {
          throw new Error("ไม่สามารถดึงข้อมูลได้");
        }
        employees.value = await response.json();
      } catch (err) {
        error.value = err.message;
      } finally {
        loading.value = false;
      }
    };

    onMounted(() => {
      fetchEmployees();
    });

    return {
      employees,
      loading,
      error
    };
  }
};
</script>