<template>
  <div class="sci-fi-container">
    
    <div class="bg-grid"></div>
    <div class="bg-glow"></div>

    <div class="login-card">
      
      <div class="header-icon">
        <div class="icon-circle">
          <span class="icon-bar"></span>
          <span class="icon-bar" style="height: 15px"></span>
          <span class="icon-bar"></span>
        </div>
      </div>

      <div class="text-center mb-6">
        <h1 class="main-title">SYSTEM Manage</h1>
        <p class="sub-title">Evaluation Platform</p>
      </div>

      <div class="tab-switcher">
        <button 
          class="tab-btn" 
          :class="{ 'active': step === 1 }" 
          @click="step = 1"
        >
          LOGIN
        </button>
        <button 
          class="tab-btn" 
          :class="{ 'active': step === 2 }" 
          @click="step = 2"
        >
          REGISTER
        </button>
      </div>

      <div class="form-content">
        
        <form v-if="step === 1" @submit.prevent="handleLogin" class="animate-fade">
          <div class="input-group">
            <div class="input-icon"><v-icon icon="mdi-email-outline"></v-icon></div>
            <input v-model="loginData.email" type="email" placeholder="อีเมล (Email)" required />
          </div>

          <div class="input-group">
            <div class="input-icon"><v-icon icon="mdi-key-variant"></v-icon></div>
            <input v-model="loginData.password" type="password" placeholder="รหัสผ่าน" required />
          </div>

          <button type="submit" class="action-btn" :disabled="loading">
            {{ loading ? 'PROCESSING...' : 'เข้าสู่ระบบ' }}
          </button>
        </form>

        <form v-if="step === 2" @submit.prevent="handleRegister" class="animate-fade">
          
          <div class="input-group">
            <div class="input-icon"><v-icon icon="mdi-account"></v-icon></div>
            <input v-model="regData.name_th" type="text" placeholder="ชื่อ - นามสกุล (TH)" required />
          </div>

          <div class="role-selector">
            <p class="label-text">เลือกประเภทบัญชี</p>
            <div class="role-options">
              <div 
                class="role-card" 
                :class="{ 'selected': regData.role === 'evaluatee' }"
                @click="regData.role = 'evaluatee'"
              >
                <div v-if="regData.role === 'evaluatee'" class="check-mark"><v-icon icon="mdi-check"></v-icon></div>
                <v-icon icon="mdi-scale-balance" size="32" class="mb-2"></v-icon>
                <span>Evaluatee</span>
              </div>

              <div 
                class="role-card" 
                :class="{ 'selected': regData.role === 'evaluator' }"
                @click="regData.role = 'evaluator'"
              >
                <div v-if="regData.role === 'evaluator'" class="check-mark"><v-icon icon="mdi-check"></v-icon></div>
                <v-icon icon="mdi-clipboard-text-outline" size="32" class="mb-2"></v-icon>
                <span>Evaluator</span>
              </div>
            </div>
          </div>

          <div class="input-group">
            <div class="input-icon"><v-icon icon="mdi-email-outline"></v-icon></div>
            <input v-model="regData.email" type="email" placeholder="อีเมล (Email)" required />
          </div>

          <div class="input-group">
            <div class="input-icon"><v-icon icon="mdi-key-variant"></v-icon></div>
            <input v-model="regData.password" type="password" placeholder="รหัสผ่าน" required />
          </div>

          <div class="input-group">
             <div class="input-icon"><v-icon icon="mdi-domain"></v-icon></div>
             <select v-model="regData.department_id" class="custom-select">
                <option :value="null" disabled selected>เลือกสังกัด / กอง</option>
                <option v-for="dept in data_departments" :key="dept.id" :value="dept.id">{{ dept.name_th }}</option>
             </select>
          </div>

          <div class="input-group">
             <div class="input-icon"><v-icon icon="mdi-office-building"></v-icon></div>
             <select v-model="regData.org_group_id" class="custom-select">
                <option :value="null" disabled selected>เลือกกลุ่มงาน</option>
                <option v-for="group in org_groups" :key="group.id" :value="group.id">{{ group.name_th }}</option>
             </select>
          </div>

          <button type="submit" class="action-btn" :disabled="loading">
            {{ loading ? 'CREATING...' : 'ยืนยันการสมัคร' }}
          </button>
        </form>

      </div>
    </div>

    <v-snackbar v-model="snackbar.show" :color="snackbar.color" location="top" timeout="3000">
      {{ snackbar.text }}
    </v-snackbar>

  </div>
</template>

<script setup>
import { ref, reactive, onMounted } from 'vue'
import axios from 'axios'
import { useRouter } from 'vue-router'
import { useAuthStore } from '~/stores/auth'

definePageMeta({ layout: false })

const router = useRouter()
const authStore = useAuthStore()

// State
const step = ref(1)
const loading = ref(false)
const data_departments = ref([])
const org_groups = ref([])

// Data Models
const loginData = reactive({ email: '', password: '' })
const regData = reactive({
  role: 'evaluatee',
  name_th: '',
  email: '',
  password: '',
  department_id: null,
  org_group_id: null
})

const snackbar = reactive({ show: false, text: '', color: 'success' })

// Fetch Data
onMounted(async () => {
  try {
    const [deptRes, orgRes] = await Promise.all([
      axios.get('http://localhost:7000/api/users/departments_show_all'),
      axios.get('http://localhost:7000/api/users/org_groups_show_all')
    ])
    data_departments.value = deptRes.data.data_departments
    org_groups.value = orgRes.data.data_org_groups
  } catch (e) { console.error(e) }
})

// Actions
const showMsg = (msg, type = 'success') => {
  snackbar.text = msg; snackbar.color = type; snackbar.show = true;
}

const handleLogin = async () => {
  loading.value = true
  try {
    const res = await axios.post('http://localhost:7000/api/auth/login', loginData)
    authStore.setAuth(res.data.token, res.data.user)
    showMsg('Welcome Back Commander!')
    
    setTimeout(() => {
      const role = res.data.user.role
      if (role === 'admin') router.push('/')
      else if (role === 'evaluatee') router.push('/EvidenceSubmission')
      else if (role === 'evaluator') router.push('/evaluation_index')
      else router.push('/')
    }, 1000)
  } catch (e) {
    showMsg(e.response?.data?.message || 'Login Failed', 'error')
  } finally { loading.value = false }
}

const handleRegister = async () => {
  loading.value = true
  try {
    await axios.post('http://localhost:7000/api/users/create', regData)
    showMsg('Registration Complete. Please Login.')
    setTimeout(() => { step.value = 1 }, 1500)
  } catch (e) {
    showMsg(e.response?.data?.message || 'Register Failed', 'error')
  } finally { loading.value = false }
}
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700&family=Kanit:wght@300;400;600&display=swap');

/* --- LAYOUT & BACKGROUND --- */
.sci-fi-container {
  min-height: 100vh;
  background-color: #020508;
  display: flex; justify-content: center; align-items: center;
  font-family: 'Kanit', sans-serif;
  position: relative; overflow: hidden;
}

.bg-grid {
  position: absolute; top: 0; left: 0; width: 100%; height: 100%;
  background-image: 
    linear-gradient(rgba(0, 242, 255, 0.03) 1px, transparent 1px),
    linear-gradient(90deg, rgba(0, 242, 255, 0.03) 1px, transparent 1px);
  background-size: 40px 40px; z-index: 0;
}

.bg-glow {
  position: absolute; width: 600px; height: 600px;
  background: radial-gradient(circle, rgba(0, 242, 255, 0.1) 0%, transparent 70%);
  top: 50%; left: 50%; transform: translate(-50%, -50%); z-index: 0;
}

/* --- CARD STYLE --- */
.login-card {
  position: relative; z-index: 10;
  width: 100%; max-width: 420px;
  background: rgba(5, 11, 20, 0.85);
  border: 1px solid rgba(0, 242, 255, 0.3);
  border-radius: 12px;
  padding: 30px;
  backdrop-filter: blur(10px);
  box-shadow: 0 0 20px rgba(0, 0, 0, 0.8), inset 0 0 20px rgba(0, 242, 255, 0.05);
}

/* --- HEADER --- */
.header-icon {
  display: flex; justify-content: center; margin-bottom: 20px;
}
.icon-circle {
  width: 60px; height: 60px; border-radius: 50%;
  border: 2px solid #00f2ff;
  box-shadow: 0 0 15px #00f2ff;
  display: flex; justify-content: center; align-items: flex-end; gap: 4px; padding-bottom: 15px;
  background: rgba(0, 242, 255, 0.1);
}
.icon-bar { width: 6px; height: 20px; background: #fff; border-radius: 2px; }
.icon-bar:nth-child(1) { height: 12px; background: #00f2ff; }
.icon-bar:nth-child(3) { height: 18px; background: #ff0055; }

.main-title {
  font-family: 'Orbitron', sans-serif; font-size: 24px; color: #fff; text-transform: uppercase; letter-spacing: 2px;
  text-shadow: 0 0 10px rgba(0, 242, 255, 0.5);
}
.sub-title {
  font-family: 'Orbitron', sans-serif; font-size: 10px; color: #00f2ff; letter-spacing: 1px; margin-top: -5px;
}

/* --- TABS --- */
.tab-switcher {
  display: flex; border: 1px solid #1a2c3d; border-radius: 8px; overflow: hidden; margin-bottom: 25px;
}
.tab-btn {
  flex: 1; padding: 12px; background: transparent; border: none; color: #5a7b8c;
  font-family: 'Orbitron'; font-size: 12px; cursor: pointer; transition: 0.3s;
}
.tab-btn:hover { color: #fff; }
.tab-btn.active {
  background: #00f2ff; color: #000; font-weight: bold;
  box-shadow: 0 0 15px rgba(0, 242, 255, 0.4);
}

/* --- INPUTS --- */
.input-group {
  position: relative; margin-bottom: 15px;
}
.input-icon {
  position: absolute; left: 15px; top: 50%; transform: translateY(-50%);
  color: #5a7b8c; z-index: 2; pointer-events: none;
}
input, .custom-select {
  width: 100%; background: #08121c; border: 1px solid #1a2c3d;
  padding: 12px 15px 12px 45px; border-radius: 6px;
  color: #fff; font-size: 14px; outline: none; transition: 0.3s;
}
input:focus, .custom-select:focus {
  border-color: #00f2ff; box-shadow: 0 0 10px rgba(0, 242, 255, 0.2);
}
input::placeholder { color: #3d5a6b; }

/* --- ROLE SELECTOR --- */
.label-text { color: #00f2ff; font-size: 12px; margin-bottom: 8px; }
.role-options { display: flex; gap: 15px; margin-bottom: 20px; }
.role-card {
  flex: 1; height: 100px; background: #08121c;
  border: 1px solid #1a2c3d; border-radius: 8px;
  display: flex; flex-direction: column; align-items: center; justify-content: center;
  color: #5a7b8c; cursor: pointer; position: relative; transition: 0.3s;
}
.role-card:hover { border-color: #00f2ff; color: #fff; }
.role-card.selected {
  border: 1px solid #00f2ff; background: rgba(0, 242, 255, 0.05);
  color: #fff; box-shadow: 0 0 15px rgba(0, 242, 255, 0.15);
}
.check-mark {
  position: absolute; top: 5px; right: 5px; color: #00f2ff;
}

/* --- BUTTON --- */
.action-btn {
  width: 100%; padding: 14px; margin-top: 10px;
  background: #00f2ff; border: none; border-radius: 8px;
  color: #000; font-family: 'Kanit'; font-weight: bold; font-size: 16px;
  cursor: pointer; transition: 0.3s; text-transform: uppercase;
  box-shadow: 0 0 20px rgba(0, 242, 255, 0.4);
}
.action-btn:hover:not(:disabled) {
  background: #fff; box-shadow: 0 0 30px rgba(0, 242, 255, 0.8); transform: translateY(-2px);
}
.action-btn:disabled { background: #333; color: #666; cursor: not-allowed; box-shadow: none; }

/* Animation */
.animate-fade { animation: fadeIn 0.4s ease-out; }
@keyframes fadeIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }
</style>