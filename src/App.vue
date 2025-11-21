<script setup>
import { reactive, ref } from "vue";
import axios from "axios";
// import { mask } from "vue-the-mask";

const cityOptions = [
  "Mumbai", "Delhi", "Bengaluru", "Chennai", "Hyderabad",
  "Pune", "Kolkata", "Jaipur", "Ahmedabad", "Surat"
];

// ----- FORM STATE -----
const form = reactive({
  groups: [
    createGroup(),
    createGroup()
  ]
});

function createGroup() {
  return {
    name: "",
    email: "",
    mobile: "",
    birthDate: "",
    gender: "",
    languages: [],
    cities: [],
    file: null
  };
}

// ----- ADD GROUP -----
function addGroup() {
  form.groups.push(createGroup());
}

// ----- REMOVE GROUP -----
function removeGroup(index) {
  if (form.groups.length > 2) {
    form.groups.splice(index, 1);
  } else {
    alert("Minimum 2 sections are required.");
  }
}

// ----- SUBMISSION -----
const submittedData = ref([]);
const apiError = ref("");

async function submitForm() {
  apiError.value = "";

  try {
    const token = import.meta.env.VITE_JWT_TOKEN; // Replace with actual token
    console.log(token);
    
    const formData = new FormData();

    form.groups.forEach((group, i) => {
      formData.append(`groups[${i}][name]`, group.name);
      formData.append(`groups[${i}][email]`, group.email);
      formData.append(`groups[${i}][mobile]`, group.mobile);
      formData.append(`groups[${i}][birthDate]`, group.birthDate);
      formData.append(`groups[${i}][gender]`, group.gender);

      group.languages.forEach((lang, j) =>
        formData.append(`groups[${i}][languages][${j}]`, lang)
      );

      group.cities.forEach((city, j) =>
        formData.append(`groups[${i}][cities][${j}]`, city)
      );

      formData.append(`groups[${i}][file]`, group.file);
    });

    await axios.post(
      "https://example.com/api/submit",
      formData,
      {
        headers: {
          Authorization: `Bearer ${token}`,
          "Content-Type": "multipart/form-data"
        }
      }
    );

    submittedData.value = JSON.parse(JSON.stringify(form.groups));

    alert("Form submitted successfully!");

  } catch (error) {
    apiError.value = error.response?.data?.message || "API Error occurred.";
  }
}

// ----- FILE VALIDATION -----
function handleFile(e, index) {
  const file = e.target.files[0];
  if (!file) return;

  const valid = ["image/jpeg", "application/pdf"];
  if (!valid.includes(file.type)) {
    alert("Only JPEG and PDF files allowed!");
    e.target.value = "";
    return;
  }

  form.groups[index].file = file;
}

// ----- FORMAT DATE -----
function formatDate(date) {
  return new Date(date).toLocaleDateString("en-US", {
    month: "long",
    day: "numeric",
    year: "numeric"
  });
}
</script>

<template>
  <div class="container">

    <h1>Vue Dynamic Form Assignment</h1>

    <div v-if="apiError" class="error">{{ apiError }}</div>

    <form @submit.prevent="submitForm">

      <div v-for="(group, index) in form.groups" :key="index" class="group-box">

        <h3>Section {{ index + 1 }}</h3>

        <div class="form-row">
          <label>Name:</label>
          <input v-model="group.name" type="text" />
        </div>

        <div class="form-row">
          <label>Email:</label>
          <input v-model="group.email" type="email" />
        </div>

        <div class="form-row">
          <label>Mobile Number:</label>
          <input 
            v-model="group.mobile"
            v-mask="'(###) ###-####'"
            placeholder="(844) 448-0110"
          />
        </div>

        <div class="form-row">
          <label>Birth Date:</label>
          <input v-model="group.birthDate" type="date" />
        </div>

        <div class="form-row">
          <label>Gender:</label>
          <div class="radio-group">
            <label><input type="radio" value="Male" v-model="group.gender" /> Male</label>
            <label><input type="radio" value="Female" v-model="group.gender" /> Female</label>
            <label><input type="radio" value="Other" v-model="group.gender" /> Other</label>
          </div>
        </div>

        <div class="form-row">
          <label>Languages:</label>
          <div class="checkbox-group">
            <label><input type="checkbox" value="Angular" v-model="group.languages" /> Angular</label>
            <label><input type="checkbox" value="Vue.js" v-model="group.languages" /> Vue.js</label>
            <label><input type="checkbox" value="React.js" v-model="group.languages" /> React.js</label>
          </div>
        </div>

        <div class="form-row">
          <label>Cities:</label>
          <select v-model="group.cities" multiple>
            <option v-for="city in cityOptions" :key="city">{{ city }}</option>
          </select>
        </div>

        <div class="form-row">
          <label>Upload File (JPEG/PDF):</label>
          <input type="file" @change="e => handleFile(e, index)" />
        </div>

        <button type="button" @click="removeGroup(index)" class="remove-btn">Remove</button>

      </div>

      <button type="button" @click="addGroup" class="add-btn">+ Add More</button>
      <br /><br />

      <button type="submit" class="submit-btn">Submit</button>
    </form>

    <!-- TABLE OF RESULTS -->
    <div v-if="submittedData.length" class="result-section">
      <h2>Submitted Details</h2>

      <table>
        <thead>
          <tr>
            <th>Section</th>
            <th>Name</th>
            <th>Email</th>
            <th>Mobile</th>
            <th>Birth Date</th>
            <th>Gender</th>
            <th>Languages</th>
            <th>Cities</th>
            <th>File</th>
          </tr>
        </thead>

        <tbody>
          <tr v-for="(item, i) in submittedData" :key="i">
            <td>{{ i + 1 }}</td>
            <td>{{ item.name }}</td>
            <td>{{ item.email }}</td>
            <td>{{ item.mobile }}</td>
            <td>{{ formatDate(item.birthDate) }}</td>
            <td>{{ item.gender }}</td>
            <td>{{ item.languages.join(', ') }}</td>
            <td>{{ item.cities.join(', ') }}</td>
            <td>{{ item.file?.name }}</td>
          </tr>
        </tbody>
      </table>
    </div>

  </div>
</template>

<style scoped>
.container {
  max-width: 1000px;
  margin: 30px auto;
  padding: 10px;
  font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
}

.group-box {
  border: 1px solid #dcdcdc;
  padding: 25px;
  margin-bottom: 35px;
  border-radius: 12px;
  background: #fafafa;
  box-shadow: 0 2px 6px rgba(0,0,0,0.05);
}

.group-box h3 {
  text-align: center;
  margin-bottom: 25px;
  font-size: 22px;
  color: #333;
  font-weight: 600;
}

.form-row {
  display: flex;
  align-items: center;
  margin-bottom: 15px;
}

label {
  width: 160px;
  font-weight: 600;
  color: #444;
}

input[type="text"],
input[type="email"],
input[type="date"],
select {
  padding: 8px 10px;
  border: 1px solid #ccc;
  border-radius: 6px;
  width: 240px;
  font-size: 14px;
}

input[type="file"] {
  font-size: 14px;
}

.radio-group,
.checkbox-group {
  display: flex;
  gap: 18px;
}

select[multiple] {
  height: 130px;
  width: 240px;
  padding: 5px;
}

.add-btn {
  padding: 10px 20px;
  background-color: #28a745;
  border: none;
  border-radius: 6px;
  color: white;
  font-size: 15px;
  cursor: pointer;
}

.remove-btn {
  margin-top: 15px;
  background-color: #ff5757;
  border: none;
  border-radius: 6px;
  padding: 8px 12px;
  color: white;
  cursor: pointer;
}

.submit-btn {
  padding: 12px 26px;
  background-color: #007bff;
  border: none;
  border-radius: 6px;
  color: white;
  font-size: 16px;
  cursor: pointer;
  display: block;
  margin: 25px auto;
}

.result-section {
  margin-top: 40px;
}

table {
  width: 100%;
  border-collapse: collapse;
  margin-top: 20px;
  background: white;
  border-radius: 8px;
  overflow: hidden;
}

th {
  background: #007bff;
  color: white;
  padding: 10px;
  font-size: 14px;
}

td {
  padding: 10px;
  border-bottom: 1px solid #ddd;
  font-size: 14px;
}

.error {
  background: #ffdddd;
  padding: 10px;
  margin-bottom: 10px;
  color: #b30000;
  border: 1px solid red;
  border-radius: 6px;
}
</style>
