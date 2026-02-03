<template>
  <div class="sci-fi-dashboard">
    <div class="bg-grid"></div>
    <div class="bg-glow"></div>
    <div class="scanner-line"></div>

    <div class="dashboard-content">
      
      <header class="hud-header">
        <div class="header-left">
          <div class="icon-box">
            <v-icon icon="mdi-shape-plus" color="#00f2ff" size="28"></v-icon>
          </div>
          <div>
            <h1 class="hud-title">CATEGORY DATA SYSTEM</h1>
            <p class="hud-subtitle">Vocational Management // LEVEL 5 ACCESS</p>
          </div>
        </div>
        
        <button class="cy-btn-danger" @click="logout">
          <v-icon start icon="mdi-power"></v-icon> SYSTEM EXIT
        </button>
      </header>

      <div class="toolbar-section">
        <div class="search-box">
          <v-icon icon="mdi-magnify" class="search-icon"></v-icon>
          <input v-model="search" type="text" placeholder="SEARCH ID OR NAME..." class="sci-fi-input" />
        </div>
        <button class="cy-btn" @click="add">
          <v-icon start icon="mdi-plus-box"></v-icon> NEW ENTRY
        </button>
      </div>

      <div class="data-panel">
        <v-data-table
          :headers="headers"
          :items="categories"
          :search="search"
          :loading="loading"
          theme="dark"
          class="sci-fi-table bg-transparent"
        >
          <template v-slot:loading>
            <div class="text-center pa-5 text-cyan">
              <v-progress-circular indeterminate color="#00f2ff"></v-progress-circular>
              <div class="mt-2 font-orbitron">LOADING DATA STREAMS...</div>
            </div>
          </template>

          <template v-slot:item.code="{ value }">
            <span class="code-badge">
              <v-icon start icon="mdi-barcode-scan" size="x-small"></v-icon>
              {{ value }}
            </span>
          </template>

          <template v-slot:item.actions="{ item }">
            <div class="d-flex justify-end gap-2">
              <button class="action-icon-btn edit" @click="edit(item.id)">
                <v-icon icon="mdi-pencil"></v-icon>
              </button>
              <button class="action-icon-btn delete" @click="remove(item.id)">
                <v-icon icon="mdi-delete"></v-icon>
              </button>
            </div>
          </template>

          <template v-slot:no-data>
            <div class="pa-8 text-center text-grey">
              <v-icon size="48" color="#00f2ff" class="mb-2 opacity-50">mdi-database-alert</v-icon>
              <div class="text-h6 text-cyan font-orbitron">NO DATA FOUND</div>
              <button class="cy-btn small mt-4" @click="fetchData">REFRESH SYSTEM</button>
            </div>
          </template>
        </v-data-table>
      </div>

    </div>

    <v-dialog v-model="dialog" max-width="500px" persistent>
      <div class="sci-fi-modal">
        <div class="modal-header">
          <span class="modal-title">
            <v-icon :icon="isEditing ? 'mdi-pencil' : 'mdi-plus'" color="#00f2ff" start></v-icon>
            {{ isEditing ? 'MODIFY RECORD' : 'CREATE NEW ENTRY' }}
          </span>
          <button class="close-btn" @click="dialog = false">X</button>
        </div>

        <div class="modal-body">
          <div class="input-group">
            <label>CATEGORY CODE</label>
            <input v-model="formModel.code" type="text" placeholder="EX: CAT-001" class="sci-fi-input full-width" />
          </div>
          <div class="input-group">
            <label>CATEGORY NAME (TH)</label>
            <input v-model="formModel.name_th" type="text" placeholder="EX: INDUSTRY" class="sci-fi-input full-width" />
          </div>
        </div>

        <div class="modal-footer">
          <button class="cy-btn-outline" @click="dialog = false">CANCEL</button>
          <button class="cy-btn" @click="save">
            {{ isEditing ? 'UPDATE DATA' : 'SAVE RECORD' }}
          </button>
        </div>
      </div>
    </v-dialog>

  </div>
</template>

<script setup>
import { onMounted, ref, shallowRef, toRef, reactive } from 'vue'
import { useRouter } from 'vue-router' 
import axios from 'axios'

const router = useRouter()
const search = ref('') 
const loading = ref(false) 

// Headers Style Config
const headers = [
  { title: 'ID', key: 'id', align: 'start', width: '80px' },
  { title: 'CODE', key: 'code', align: 'start', width: '150px' },
  { title: 'CATEGORY NAME', key: 'name_th', align: 'start' },
  { title: 'CREATED DATE', key: 'created_at', align: 'end', width: '200px' },
  { title: 'OPERATIONS', key: 'actions', align: 'end', sortable: false, width: '150px' },
]

const categories = ref([]); 

function createNewRecord() {
  return { code: '', name_th: '' }
}

const formModel = ref(createNewRecord())
const dialog = shallowRef(false)
const isEditing = toRef(() => !!formModel.value.id)

// --- API Functions ---
const fetchData = async () => {
  loading.value = true
  try {
    const { data } = await axios.get("http://localhost:7000/api/users/list_all");
    categories.value = data.list; 
  } catch (error) {
    console.error("Error fetching data:", error);
  } finally {
    loading.value = false
  }
}

onMounted(async () => {
  // const token = localStorage.getItem('token') // Commented for UI test
  // if (!token) { router.push('/login'); return }
  await fetchData(); 
})

function add() {
  formModel.value = createNewRecord()
  dialog.value = true
}

async function edit(id) {
  const found = categories.value.find(c => c.id === id)
  if(found) {
    formModel.value = { ...found }
    dialog.value = true
  }
}

const logout = () => {
  localStorage.removeItem('token')
  router.push('/login')
}

async function remove(id) {
  const ok = confirm("CONFIRM DELETION: Are you sure you want to purge this record?")
  if (!ok) return
  
  loading.value = true
  try {
    await axios.delete(`http://localhost:7000/api/cat/catdelete/${id}`)
    await fetchData(); 
  } catch (error) {
    console.error(error)
  } finally {
    loading.value = false
  }
}

async function save() {
  try {
    if (isEditing.value) {
        await axios.put("http://localhost:7000/api/cat/updateCatigory", formModel.value)
    } else {
        await axios.post("http://localhost:7000/api/cat/createCatigory", formModel.value)
    }
    await fetchData();
    dialog.value = false
  } catch (error) {
    console.error(error)
  }
}
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700&family=Kanit:wght@300;400&family=JetBrains+Mono&display=swap');

/* --- MAIN LAYOUT --- */
.sci-fi-dashboard {
  min-height: 100vh;
  background-color: #020508;
  color: #c9e1f5;
  font-family: 'Kanit', sans-serif;
  position: relative; overflow-x: hidden;
  padding: 20px;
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

.dashboard-content {
  position: relative; z-index: 10; max-width: 1200px; margin: 0 auto;
}

/* --- HEADER --- */
.hud-header {
  display: flex; justify-content: space-between; align-items: center;
  padding: 20px;
  background: rgba(5, 15, 25, 0.8);
  border: 1px solid rgba(0, 242, 255, 0.2);
  border-left: 5px solid #00f2ff;
  backdrop-filter: blur(5px);
  margin-bottom: 30px;
  clip-path: polygon(0 0, 100% 0, 98% 100%, 0 100%);
}
.header-left { display: flex; align-items: center; gap: 15px; }
.icon-box {
  width: 50px; height: 50px; border: 1px solid #00f2ff;
  display: flex; justify-content: center; align-items: center;
  background: rgba(0, 242, 255, 0.1);
  box-shadow: 0 0 10px rgba(0, 242, 255, 0.2);
}
.hud-title {
  font-family: 'Orbitron'; font-size: 24px; color: #fff; letter-spacing: 2px; line-height: 1;
  text-shadow: 0 0 10px rgba(0, 242, 255, 0.5);
}
.hud-subtitle { font-family: 'JetBrains Mono'; font-size: 10px; color: #00f2ff; margin-top: 5px; }

/* --- TOOLBAR --- */
.toolbar-section { display: flex; justify-content: space-between; margin-bottom: 20px; gap: 20px; }
.search-box {
  position: relative; flex: 1; max-width: 400px;
}
.search-icon { position: absolute; left: 15px; top: 50%; transform: translateY(-50%); color: #00f2ff; }

/* --- BUTTONS --- */
.cy-btn {
  background: #00f2ff; color: #000; font-family: 'Orbitron'; font-weight: bold;
  border: none; padding: 10px 20px; cursor: pointer;
  clip-path: polygon(10px 0, 100% 0, 100% calc(100% - 10px), calc(100% - 10px) 100%, 0 100%, 0 10px);
  transition: 0.3s;
}
.cy-btn:hover { background: #fff; box-shadow: 0 0 20px #00f2ff; }
.cy-btn.small { padding: 5px 15px; font-size: 12px; }

.cy-btn-danger {
  background: rgba(255, 0, 85, 0.1); color: #ff0055; border: 1px solid #ff0055;
  font-family: 'Orbitron'; padding: 8px 20px; cursor: pointer; transition: 0.3s;
}
.cy-btn-danger:hover { background: #ff0055; color: #fff; box-shadow: 0 0 15px #ff0055; }

.cy-btn-outline {
  background: transparent; border: 1px solid #555; color: #aaa; padding: 10px 20px;
  font-family: 'Orbitron'; cursor: pointer; transition: 0.3s;
}
.cy-btn-outline:hover { border-color: #fff; color: #fff; }

.action-icon-btn {
  width: 35px; height: 35px; border: 1px solid rgba(255,255,255,0.2); background: transparent; color: #fff;
  cursor: pointer; transition: 0.2s; display: flex; align-items: center; justify-content: center;
}
.action-icon-btn.edit:hover { border-color: #ffaa00; color: #ffaa00; box-shadow: 0 0 10px #ffaa00; }
.action-icon-btn.delete:hover { border-color: #ff0055; color: #ff0055; box-shadow: 0 0 10px #ff0055; }

/* --- INPUTS --- */
.sci-fi-input {
  background: rgba(0, 10, 18, 0.8); border: 1px solid rgba(0, 242, 255, 0.3);
  color: #fff; padding: 12px 15px 12px 45px; width: 100%; font-family: 'Kanit';
  outline: none; transition: 0.3s;
}
.sci-fi-input.full-width { padding-left: 15px; }
.sci-fi-input:focus { border-color: #00f2ff; box-shadow: 0 0 10px rgba(0, 242, 255, 0.2); }

/* --- TABLE CUSTOMIZATION --- */
.data-panel {
  background: rgba(2, 12, 20, 0.7);
  border: 1px solid rgba(0, 242, 255, 0.1);
  box-shadow: 0 0 30px rgba(0,0,0,0.5);
  backdrop-filter: blur(10px);
  padding: 1px; /* border fix */
}

/* Override Vuetify Table */
:deep(.v-data-table) { background: transparent !important; color: #c9e1f5 !important; }
:deep(.v-table__wrapper) { border-radius: 0 !important; }
:deep(thead) { background: rgba(0, 242, 255, 0.05) !important; }
:deep(th) { color: #00f2ff !important; font-family: 'Orbitron' !important; font-size: 12px !important; letter-spacing: 1px; }
:deep(td) { border-bottom: 1px solid rgba(0, 242, 255, 0.1) !important; font-size: 14px; }
:deep(tr:hover) { background: rgba(0, 242, 255, 0.05) !important; }

.code-badge {
  color: #00f2ff; border: 1px solid rgba(0, 242, 255, 0.3);
  padding: 2px 8px; font-family: 'JetBrains Mono'; font-size: 11px; letter-spacing: 1px;
}

/* --- MODAL --- */
.sci-fi-modal {
  background: #050b14; border: 1px solid #00f2ff;
  box-shadow: 0 0 50px rgba(0, 242, 255, 0.2);
  overflow: hidden;
}
.modal-header {
  background: rgba(0, 242, 255, 0.1); padding: 15px 20px;
  display: flex; justify-content: space-between; align-items: center;
  border-bottom: 1px solid rgba(0, 242, 255, 0.3);
}
.modal-title { font-family: 'Orbitron'; color: #fff; font-size: 18px; display: flex; align-items: center; gap: 10px; }
.close-btn { background: none; border: none; color: #00f2ff; font-family: 'Orbitron'; cursor: pointer; font-size: 18px; }

.modal-body { padding: 30px 20px; }
.input-group { margin-bottom: 20px; }
.input-group label { display: block; font-family: 'JetBrains Mono'; font-size: 10px; color: #00f2ff; margin-bottom: 8px; }

.modal-footer {
  padding: 20px; background: rgba(0,0,0,0.3);
  display: flex; justify-content: flex-end; gap: 10px;
  border-top: 1px solid rgba(0, 242, 255, 0.1);
}

.text-cyan { color: #00f2ff !important; }
.font-orbitron { font-family: 'Orbitron', sans-serif; }
</style>