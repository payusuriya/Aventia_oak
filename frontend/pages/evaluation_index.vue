<script setup>
import { useRouter } from 'vue-router'
import { useAuthStore } from '~/stores/auth' // ปรับ path ตามโปรเจคจริง
import { computed } from 'vue'

const router = useRouter()
const config = useRuntimeConfig()
const authStore = useAuthStore()

// ดึงข้อมูล (Logic เดิม)
const { data: assignments, pending, error } = await useFetch(`${config.public.apiBase}/api/evaluator/assignments`, {
    headers: { Authorization: `Bearer ${authStore.token}` }
})

// แปลงเป็น Array กัน error
const items = computed(() => assignments.value || [])

// ไปหน้าประเมิน
const selectEvaluatee = (id) => {
    router.push(`/assess-hybrid?id=${id}`)
}

// Helper: แปลง Status เป็น Class หรือ Color สำหรับธีม Sci-Fi
const getStatusMeta = (status) => {
    if(status === 'completed') return { color: '#00ff88', text: 'COMPLETE', icon: 'mdi-check-circle-outline', glow: 'glow-green' }
    if(status === 'in_progress') return { color: '#ffaa00', text: 'IN PROGRESS', icon: 'mdi-progress-wrench', glow: 'glow-amber' }
    return { color: '#00f2ff', text: 'PENDING', icon: 'mdi-radar', glow: 'glow-cyan' }
}
</script>

<template>
  <div class="sci-fi-dashboard">
    <div class="bg-grid"></div>
    <div class="bg-glow"></div>
    <div class="scanner-line"></div>

    <v-container class="relative z-10 py-8">
      
      <div class="hud-header mb-8">
        <div class="d-flex align-center mb-2">
          <v-icon icon="mdi-account-group" color="#00f2ff" size="40" class="mr-3"></v-icon>
          <div>
            <h1 class="orbitron-header text-h4 font-weight-bold text-white">
              PERSONNEL TARGETS
            </h1>
            <div class="mono-text text-cyan-lighten-2">
              SELECT TARGET FOR EVALUATION <span class="sub-th">// รายการประเมินบุคลากร</span>
            </div>
          </div>
        </div>
        <v-divider class="border-cyan"></v-divider>
      </div>

      <div v-if="pending" class="text-center mt-15">
         <v-progress-circular indeterminate color="#00f2ff" size="64" width="6"></v-progress-circular>
         <div class="mt-4 mono-text blink">SCANNING DATABASE...</div>
      </div>

      <div v-if="error" class="sci-fi-alert mt-10 mx-auto" style="max-width: 600px;">
        <v-icon icon="mdi-alert-box" color="#ff0055" size="40" start></v-icon>
        <div>
           <div class="text-h6 text-red orbitron-header">CONNECTION ERROR</div>
           <div class="mono-text">{{ error.message }}</div>
        </div>
      </div>

      <div v-else-if="items.length === 0" class="text-center mt-15 opacity-70">
        <v-icon icon="mdi-account-off" size="80" color="grey"></v-icon>
        <div class="text-h5 mt-4 orbitron-header">NO TARGETS FOUND</div>
        <div class="mono-text">All assignments complete or none assigned.</div>
      </div>

      <v-row v-else>
        <v-col v-for="item in items" :key="item.id" cols="12" sm="6" md="4" lg="3">
          
          <div 
            class="target-card h-100" 
            :class="getStatusMeta(item.status).glow"
            @click="selectEvaluatee(item.id)"
          >
            <div class="card-status-bar d-flex justify-space-between align-center">
                <span class="mono-text" :style="{ color: getStatusMeta(item.status).color }">
                    <v-icon :icon="getStatusMeta(item.status).icon" size="small" start></v-icon>
                    {{ getStatusMeta(item.status).text }}
                </span>
                <span class="id-tag">ID: {{ item.id.toString().padStart(4, '0') }}</span>
            </div>

            <div class="card-body text-center py-6">
                <div class="avatar-hex mx-auto mb-4" :style="{ borderColor: getStatusMeta(item.status).color }">
                    <span class="text-h3 font-weight-bold text-white">
                        {{ item.evaluatee_name?.charAt(0) }}
                    </span>
                </div>
                
                <h3 class="text-h6 font-weight-bold text-white text-uppercase rajdhani-title mb-1">
                    {{ item.evaluatee_name }}
                </h3>
                
                <div class="mono-text text-grey-lighten-1 text-caption">
                    {{ item.position || 'Unknown Position' }}
                </div>
                <div class="dept-tag mt-2">
                    {{ item.department || 'DEPT-N/A' }}
                </div>
            </div>

            <div class="card-footer">
                <div class="d-flex justify-space-between align-center">
                    <span class="text-caption text-grey">PERIOD:</span>
                    <span class="text-caption text-cyan font-weight-bold">{{ item.period_name }}</span>
                </div>
                <div class="scan-bar mt-2"></div>
            </div>

            <div class="corner-tl"></div>
            <div class="corner-br"></div>
          </div>

        </v-col>
      </v-row>

    </v-container>
  </div>
</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Rajdhani:wght@500;600;700&family=Orbitron:wght@400;700;900&family=JetBrains+Mono:wght@400;700&family=Kanit:wght@300;400&display=swap');

/* === CORE LAYOUT === */
.sci-fi-dashboard {
  min-height: 100vh;
  background-color: #020508;
  color: #c9e1f5;
  font-family: 'Rajdhani', sans-serif;
  position: relative;
  overflow-x: hidden;
  padding-bottom: 50px;
}

/* Typography Helpers */
.orbitron-header { font-family: 'Orbitron', sans-serif; letter-spacing: 2px; }
.rajdhani-title { font-family: 'Rajdhani', sans-serif; letter-spacing: 1px; }
.mono-text { font-family: 'JetBrains Mono', monospace; letter-spacing: -0.5px; }
.sub-th { font-family: 'Kanit', sans-serif; font-size: 0.8em; color: #00f2ff; opacity: 0.7; font-style: italic; }

/* Backgrounds */
.bg-grid {
  position: fixed; top: 0; left: 0; width: 100%; height: 100%;
  background-image: linear-gradient(rgba(0, 242, 255, 0.03) 1px, transparent 1px),
  linear-gradient(90deg, rgba(0, 242, 255, 0.03) 1px, transparent 1px);
  background-size: 40px 40px; z-index: 0; pointer-events: none;
}
.bg-glow {
  position: fixed; top: 0; left: 0; width: 100%; height: 100%;
  background: radial-gradient(circle at 50% 10%, rgba(0, 70, 80, 0.4), transparent 80%);
  z-index: 0; pointer-events: none;
}
.scanner-line {
  position: fixed; top: 0; left: 0; width: 100%; height: 2px;
  background: linear-gradient(90deg, transparent, #00f2ff, transparent);
  animation: scan 6s linear infinite;
  z-index: 1; pointer-events: none; opacity: 0.2;
}
@keyframes scan { 0% { top: -10%; } 100% { top: 110%; } }

/* === HEADER === */
.border-cyan { border-color: rgba(0, 242, 255, 0.3) !important; }

/* === CARD DESIGN === */
.target-card {
    background: rgba(5, 15, 25, 0.7);
    border: 1px solid rgba(0, 242, 255, 0.2);
    position: relative;
    cursor: pointer;
    transition: all 0.3s ease;
    backdrop-filter: blur(5px);
    overflow: hidden;
    clip-path: polygon(
        20px 0, 100% 0, 
        100% calc(100% - 20px), calc(100% - 20px) 100%, 
        0 100%, 0 20px
    );
}

.target-card:hover {
    transform: translateY(-5px);
    background: rgba(5, 15, 25, 0.9);
    box-shadow: 0 10px 30px rgba(0, 0, 0, 0.5);
}

/* Glow Effects based on Status */
.glow-cyan:hover { border-color: #00f2ff; box-shadow: 0 0 15px rgba(0, 242, 255, 0.2); }
.glow-green:hover { border-color: #00ff88; box-shadow: 0 0 15px rgba(0, 255, 136, 0.2); }
.glow-amber:hover { border-color: #ffaa00; box-shadow: 0 0 15px rgba(255, 170, 0, 0.2); }

/* Card Components */
.card-status-bar {
    background: rgba(0, 0, 0, 0.3);
    padding: 8px 15px;
    border-bottom: 1px dashed rgba(255, 255, 255, 0.1);
}

.id-tag { font-family: 'JetBrains Mono'; font-size: 0.7rem; color: #555; }

.avatar-hex {
    width: 80px; height: 80px;
    display: flex; align-items: center; justify-content: center;
    background: rgba(255, 255, 255, 0.05);
    border: 2px solid #00f2ff;
    clip-path: polygon(50% 0%, 100% 25%, 100% 75%, 50% 100%, 0% 75%, 0% 25%);
    transition: 0.3s;
}
.target-card:hover .avatar-hex { background: rgba(255, 255, 255, 0.1); transform: scale(1.1); }

.dept-tag {
    display: inline-block;
    background: rgba(0, 242, 255, 0.1);
    color: #00f2ff;
    padding: 2px 8px;
    font-size: 0.75rem;
    font-family: 'JetBrains Mono';
    border-radius: 2px;
}

.card-footer {
    padding: 10px 15px;
    background: linear-gradient(to top, rgba(0,242,255,0.05), transparent);
}

.scan-bar {
    height: 2px; width: 0%;
    background: #00f2ff;
    transition: 0.5s;
}
.target-card:hover .scan-bar { width: 100%; }

/* Corners */
.corner-tl {
    position: absolute; top: 0; left: 0; width: 15px; height: 15px;
    border-top: 2px solid #00f2ff; border-left: 2px solid #00f2ff;
    opacity: 0.5;
}
.corner-br {
    position: absolute; bottom: 0; right: 0; width: 15px; height: 15px;
    border-bottom: 2px solid #00f2ff; border-right: 2px solid #00f2ff;
    opacity: 0.5;
}

/* Utils */
.sci-fi-alert {
    border: 1px solid #ff0055; background: rgba(255, 0, 85, 0.1);
    padding: 20px; display: flex; align-items: center; gap: 15px;
}
.blink { animation: blinker 1.5s linear infinite; }
@keyframes blinker { 50% { opacity: 0; } }
</style>