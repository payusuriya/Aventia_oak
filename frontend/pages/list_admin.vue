<template>
  <div class="sci-fi-dashboard">
    
    <div class="bg-grid"></div>
    <div class="bg-glow"></div>
    <div class="scanner-line"></div>

    <div class="dashboard-content">
      
      <header class="hud-header">
        <div class="header-left">
          <div class="icon-box">
            <v-icon icon="mdi-account-group" color="#00f2ff" size="28"></v-icon>
          </div>
          <div>
            <h1 class="hud-title">USER COMMAND CENTER</h1>
            <p class="hud-subtitle">Admin Access // Personnel Management</p>
          </div>
        </div>
        <div class="header-right">
             <button class="cy-btn-outline small mr-2" @click="fetchData">
              <v-icon icon="mdi-refresh"></v-icon> RELOAD
            </button>
        </div>
      </header>

      <div class="toolbar-section">
        <div class="search-box">
           <div class="deco-bar">SYSTEM USERS LIST_</div>
        </div>
        <button class="cy-btn" @click="add">
          <v-icon start icon="mdi-account-plus-outline"></v-icon> ADD NEW USER
        </button>
      </div>

      <div class="data-panel">
        <v-data-table 
            :headers="headers" 
            :items="users" 
            :loading="loading" 
            theme="dark"
            class="sci-fi-table bg-transparent"
        >
          <template v-slot:loading>
            <div class="text-center pa-5 text-cyan">
              <v-progress-circular indeterminate color="#00f2ff"></v-progress-circular>
              <div class="mt-2 font-orbitron">SYNCING USER DATABASE...</div>
            </div>
          </template>

          <template v-slot:item.id="{ value }">
            <span class="mono-text text-grey">#{{ value }}</span>
          </template>

          <template v-slot:item.role="{ value }">
             <span class="role-badge" :class="value">
                {{ value.toUpperCase() }}
             </span>
          </template>

          <template v-slot:item.status="{ value }">
            <div class="status-indicator" :class="value === 'active' ? 'on' : 'off'">
               <span class="dot"></span> {{ value.toUpperCase() }}
            </div>
          </template>

          <template v-slot:item.created_at="{ value }">
            <span class="mono-text">{{ new Date(value).toLocaleDateString('th-TH') }}</span>
          </template>

          <template v-slot:item.actions="{ item }">
            <div class="d-flex justify-end gap-2">
              <button class="action-icon-btn edit" @click="edit(item)">
                <v-icon icon="mdi-pencil"></v-icon>
              </button>
              <button class="action-icon-btn delete" @click="remove(item.id)">
                <v-icon icon="mdi-delete"></v-icon>
              </button>
            </div>
          </template>

          <template v-slot:no-data>
             <div class="pa-8 text-center text-grey">
                <v-icon size="48" color="#00f2ff" class="mb-2 opacity-50">mdi-account-alert</v-icon>
                <div class="text-h6 text-cyan font-orbitron">NO PERSONNEL FOUND</div>
             </div>
          </template>
        </v-data-table>
      </div>
    </div>

    <v-dialog v-model="dialog" max-width="600px" persistent>
      <div class="sci-fi-modal">
        <div class="modal-header">
          <span class="modal-title">
            <v-icon :icon="isEditing ? 'mdi-account-edit' : 'mdi-account-plus'" color="#00f2ff" start></v-icon>
            {{ isEditing ? 'EDIT PERSONNEL DATA' : 'REGISTER NEW PERSONNEL' }}
          </span>
          <button class="close-btn" @click="dialog = false">X</button>
        </div>

        <div class="modal-body">
            <div class="grid-layout">
                <div class="input-group full">
                    <label>EMAIL ADDRESS</label>
                    <div class="input-wrapper">
                        <v-icon icon="mdi-email-outline" class="field-icon"></v-icon>
                        <input v-model="formModel.email" type="email" class="sci-fi-input" placeholder="user@example.com" />
                    </div>
                </div>

                <div class="input-group full">
                    <label>FULL NAME (TH)</label>
                    <div class="input-wrapper">
                        <v-icon icon="mdi-card-account-details-outline" class="field-icon"></v-icon>
                        <input v-model="formModel.name_th" type="text" class="sci-fi-input" placeholder="ชื่อ - นามสกุล" />
                    </div>
                </div>

                <div class="input-group">
                    <label>STATUS</label>
                    <select v-model="formModel.status" class="sci-fi-input">
                        <option value="active">ACTIVE</option>
                        <option value="disabled">DISABLED</option>
                    </select>
                </div>
                <div class="input-group">
                    <label>SYSTEM ROLE</label>
                    <select v-model="formModel.role" class="sci-fi-input">
                        <option value="admin">ADMIN</option>
                        <option value="evaluatee">EVALUATEE</option>
                        <option value="evaluator">EVALUATOR</option>
                    </select>
                </div>

                <div class="input-group">
                    <label>DEPARTMENT</label>
                    <select v-model="formModel.department_id" class="sci-fi-input">
                        <option :value="null" disabled>SELECT DEPARTMENT</option>
                        <option v-for="d in departmentList" :key="d.id" :value="d.id">{{ d.name_th }}</option>
                    </select>
                </div>
                <div class="input-group">
                    <label>ORG GROUP</label>
                    <select v-model="formModel.org_group_id" class="sci-fi-input">
                        <option :value="null" disabled>SELECT GROUP</option>
                        <option v-for="o in orgGroupList" :key="o.id" :value="o.id">{{ o.name_th }}</option>
                    </select>
                </div>

                <div class="input-group full">
                    <label>PASSWORD {{ isEditing ? '(LEAVE EMPTY TO KEEP)' : '' }}</label>
                    <div class="input-wrapper">
                        <v-icon icon="mdi-lock-outline" class="field-icon"></v-icon>
                        <input 
                            v-model="formModel.password_hash" 
                            :type="visible ? 'text' : 'password'" 
                            class="sci-fi-input"
                            placeholder="********"
                        />
                        <v-icon 
                            :icon="visible ? 'mdi-eye-off' : 'mdi-eye'" 
                            class="eye-icon"
                            @click="visible = !visible"
                        ></v-icon>
                    </div>
                </div>
            </div>
        </div>

        <div class="modal-footer">
          <button class="cy-btn-outline" @click="dialog = false">CANCEL</button>
          <button class="cy-btn" @click="save">
            {{ isEditing ? 'UPDATE DATA' : 'CONFIRM REGISTRATION' }}
          </button>
        </div>
      </div>
    </v-dialog>

  </div>
</template>

<script setup>
import { onMounted, ref, computed } from 'vue'
import { useRouter } from 'vue-router' 
import axios from 'axios'

// --- Setup ---
const router = useRouter()
const users = ref([])
const loading = ref(false)
const dialog = ref(false)
const visible = ref(false)

const departmentList = ref([])
const orgGroupList = ref([])

// Table Headers
const headers = [
  { title: 'ID', key: 'id', align: 'start', width: '60px' },
  { title: 'EMAIL', key: 'email', align: 'start' },
  { title: 'NAME (TH)', key: 'name_th', align: 'start' },
  { title: 'ROLE', key: 'role', align: 'center' },
  { title: 'STATUS', key: 'status', align: 'center' },
  { title: 'CREATED', key: 'created_at', align: 'end' },
  { title: 'ACTIONS', key: 'actions', align: 'end', sortable: false },
]

// Form Model
const formModel = ref({
  id: null,
  email: '',
  name_th: '',
  password_hash: '',
  status: 'active',
  role: 'evaluatee',
  department_id: null,
  org_group_id: null
})
const isEditing = computed(() => !!formModel.value.id)

function resetForm() {
  formModel.value = {
    id: null,
    email: '',
    name_th: '',
    password_hash: '',
    status: 'active',
    role: 'evaluatee',
    department_id: null,
    org_group_id: null
  }
}

// --- Auth Check ---
async function checkAuth() {
  const token = localStorage.getItem('token');
  // const userStr = localStorage.getItem('user_info'); // Uncomment in real use

  if (!token) {
    router.push('/login');
    return false;
  }
  // Logic check role...
  return true;
}

// --- Fetch Data ---
const fetchData = async () => {
  if (!await checkAuth()) return;

  loading.value = true;
  try {
    const token = localStorage.getItem('token'); 
    const { data } = await axios.get("http://localhost:7000/api/admin/users", {
      headers: { Authorization: `Bearer ${token}` },
    });
    users.value = data;
  } catch (error) {
    console.error("Error fetching data:", error);
  } finally {
    loading.value = false;
  }
}

const fetchMasterData = async () => {
    try {
        const token = localStorage.getItem('token');
        const [deptRes, orgRes] = await Promise.all([
            axios.get("http://localhost:7000/api/admin/departments", { headers: { Authorization: `Bearer ${token}` } }),
            axios.get("http://localhost:7000/api/admin/org-groups", { headers: { Authorization: `Bearer ${token}` } })
        ]);
        departmentList.value = deptRes.data;
        orgGroupList.value = orgRes.data;
    } catch (error) {
        console.error("Error fetching master data:", error);
    }
}

onMounted(() => {
  checkAuth().then(isAuth => {
      if (isAuth) {
          fetchData();
          fetchMasterData();
      }
  });
})

// --- Actions ---
function add() {
  resetForm();
  dialog.value = true;
}

function edit(item) {
  formModel.value = { ...item, password_hash: '' };
  dialog.value = true;
}

async function remove(id) {
  if (!confirm("WARNING: Confirm deletion of this personnel?")) return;

  try {
    const token = localStorage.getItem('token');
    await axios.delete(`http://localhost:7000/api/admin/users/${id}`, {
      headers: { Authorization: `Bearer ${token}` }
    });
    await fetchData(); 
  } catch (error) {
    alert('Delete Failed');
  }
}

async function save() {
  try {
    const token = localStorage.getItem('token');
    const headers = { Authorization: `Bearer ${token}` };
    const baseUrl = "http://localhost:7000/api/admin/users";

    if (isEditing.value) {
      await axios.put(`${baseUrl}/${formModel.value.id}`, formModel.value, { headers });
    } else {
      await axios.post(baseUrl, formModel.value, { headers });
    }

    dialog.value = false;
    await fetchData();

  } catch (error) {
    alert('Save Failed: ' + (error.response?.data?.message || error.message));
  }
}

definePageMeta({ middleware: 'auth' })
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700&family=Kanit:wght@300;400&family=JetBrains+Mono&display=swap');

/* --- MAIN LAYOUT --- */
.sci-fi-dashboard {
  min-height: 100vh;
  background-color: #020508;
  color: #c9e1f5;
  font-family: 'Kanit', sans-serif;
  position: relative; overflow-x: hidden; padding: 20px;
}

.bg-grid {
  position: fixed; top: 0; left: 0; width: 100%; height: 100%;
  background-image: 
    linear-gradient(rgba(0, 242, 255, 0.05) 1px, transparent 1px),
    linear-gradient(90deg, rgba(0, 242, 255, 0.05) 1px, transparent 1px);
  background-size: 50px 50px; z-index: 0; pointer-events: none;
}
.bg-glow {
  position: fixed; top: 50%; left: 50%; transform: translate(-50%, -50%);
  width: 80vw; height: 80vh;
  background: radial-gradient(circle, rgba(0, 242, 255, 0.03) 0%, transparent 70%);
  z-index: 0; pointer-events: none;
}

.dashboard-content { position: relative; z-index: 10; max-width: 1200px; margin: 0 auto; }

/* --- HEADER --- */
.hud-header {
  display: flex; justify-content: space-between; align-items: center;
  padding: 20px; background: rgba(5, 15, 25, 0.8);
  border: 1px solid rgba(0, 242, 255, 0.2); border-left: 5px solid #00f2ff;
  backdrop-filter: blur(5px); margin-bottom: 30px;
  clip-path: polygon(0 0, 100% 0, 98% 100%, 0 100%);
}
.header-left { display: flex; align-items: center; gap: 15px; }
.icon-box {
  width: 50px; height: 50px; border: 1px solid #00f2ff;
  display: flex; justify-content: center; align-items: center;
  background: rgba(0, 242, 255, 0.1); box-shadow: 0 0 10px rgba(0, 242, 255, 0.2);
}
.hud-title { font-family: 'Orbitron'; font-size: 24px; color: #fff; letter-spacing: 2px; line-height: 1; text-shadow: 0 0 10px rgba(0, 242, 255, 0.5); }
.hud-subtitle { font-family: 'JetBrains Mono'; font-size: 10px; color: #00f2ff; margin-top: 5px; }

/* --- TOOLBAR --- */
.toolbar-section { display: flex; justify-content: space-between; align-items: center; margin-bottom: 20px; }
.deco-bar { 
    font-family: 'JetBrains Mono'; color: #00f2ff; font-size: 12px; 
    border-bottom: 1px dashed #00f2ff; padding-bottom: 5px; width: 200px;
}

/* --- BUTTONS --- */
.cy-btn {
  background: #00f2ff; color: #000; font-family: 'Orbitron'; font-weight: bold; font-size: 14px;
  border: none; padding: 10px 25px; cursor: pointer; transition: 0.3s;
  clip-path: polygon(10px 0, 100% 0, 100% calc(100% - 10px), calc(100% - 10px) 100%, 0 100%, 0 10px);
}
.cy-btn:hover { background: #fff; box-shadow: 0 0 20px #00f2ff; }

.cy-btn-outline {
  background: transparent; border: 1px solid #555; color: #aaa; padding: 8px 15px;
  font-family: 'Orbitron'; cursor: pointer; transition: 0.3s; font-size: 12px;
}
.cy-btn-outline:hover { border-color: #00f2ff; color: #00f2ff; }

.action-icon-btn {
  width: 32px; height: 32px; border: 1px solid rgba(255,255,255,0.2); background: transparent; color: #fff;
  cursor: pointer; transition: 0.2s; display: flex; align-items: center; justify-content: center;
}
.action-icon-btn.edit:hover { border-color: #ffaa00; color: #ffaa00; box-shadow: 0 0 8px #ffaa00; }
.action-icon-btn.delete:hover { border-color: #ff0055; color: #ff0055; box-shadow: 0 0 8px #ff0055; }

/* --- TABLE --- */
.data-panel {
  background: rgba(2, 12, 20, 0.7); border: 1px solid rgba(0, 242, 255, 0.1);
  box-shadow: 0 0 30px rgba(0,0,0,0.5); backdrop-filter: blur(10px);
}
:deep(.v-data-table) { background: transparent !important; color: #c9e1f5 !important; }
:deep(th) { color: #00f2ff !important; font-family: 'Orbitron' !important; font-size: 12px !important; }
:deep(td) { border-bottom: 1px solid rgba(0, 242, 255, 0.1) !important; font-size: 14px; }
:deep(tr:hover) { background: rgba(0, 242, 255, 0.05) !important; }

/* Table Specifics */
.mono-text { font-family: 'JetBrains Mono'; font-size: 12px; }
.status-indicator { font-family: 'Orbitron'; font-size: 10px; display: flex; align-items: center; gap: 6px; }
.status-indicator .dot { width: 8px; height: 8px; border-radius: 50%; }
.status-indicator.on .dot { background: #00ff66; box-shadow: 0 0 5px #00ff66; }
.status-indicator.on { color: #00ff66; }
.status-indicator.off .dot { background: #555; }
.status-indicator.off { color: #777; }

.role-badge { 
    padding: 2px 8px; font-size: 10px; border: 1px solid; border-radius: 4px; font-family: 'Orbitron';
}
.role-badge.admin { border-color: #ffaa00; color: #ffaa00; background: rgba(255,170,0,0.1); }
.role-badge.evaluatee { border-color: #00f2ff; color: #00f2ff; background: rgba(0,242,255,0.1); }
.role-badge.evaluator { border-color: #ff0055; color: #ff0055; background: rgba(255,0,85,0.1); }

/* --- MODAL --- */
.sci-fi-modal { background: #050b14; border: 1px solid #00f2ff; box-shadow: 0 0 50px rgba(0, 242, 255, 0.2); }
.modal-header {
  background: rgba(0, 242, 255, 0.1); padding: 15px 20px;
  display: flex; justify-content: space-between; align-items: center; border-bottom: 1px solid rgba(0, 242, 255, 0.3);
}
.modal-title { font-family: 'Orbitron'; color: #fff; font-size: 16px; display: flex; align-items: center; gap: 10px; }
.close-btn { background: none; border: none; color: #00f2ff; font-family: 'Orbitron'; cursor: pointer; font-size: 18px; }

.modal-body { padding: 30px 20px; }
.grid-layout { display: grid; grid-template-columns: 1fr 1fr; gap: 20px; }
.input-group.full { grid-column: span 2; }

.input-group label { display: block; font-family: 'JetBrains Mono'; font-size: 10px; color: #00f2ff; margin-bottom: 8px; }
.input-wrapper { position: relative; }
.field-icon { position: absolute; left: 12px; top: 50%; transform: translateY(-50%); color: #555; font-size: 18px; }
.eye-icon { position: absolute; right: 12px; top: 50%; transform: translateY(-50%); color: #00f2ff; cursor: pointer; font-size: 18px; }

.sci-fi-input {
  background: rgba(0, 10, 18, 0.8); border: 1px solid rgba(0, 242, 255, 0.3);
  color: #fff; padding: 10px 15px; width: 100%; font-family: 'Kanit'; font-size: 14px;
  outline: none; transition: 0.3s;
}
.input-wrapper .sci-fi-input { padding-left: 40px; }
.sci-fi-input:focus { border-color: #00f2ff; box-shadow: 0 0 10px rgba(0, 242, 255, 0.2); }
select.sci-fi-input { appearance: none; cursor: pointer; }
select.sci-fi-input option { background: #050b14; color: #fff; }

.modal-footer {
  padding: 20px; background: rgba(0,0,0,0.3);
  display: flex; justify-content: flex-end; gap: 10px; border-top: 1px solid rgba(0, 242, 255, 0.1);
}

.text-cyan { color: #00f2ff !important; }
.font-orbitron { font-family: 'Orbitron', sans-serif; }
</style>