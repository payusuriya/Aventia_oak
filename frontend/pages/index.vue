<template>
  <div class="sci-fi-dashboard">
    <div class="bg-grid"></div>
    <div class="bg-glow"></div>
    <div class="scanner-line"></div>

    <header class="hud-header">
      <div class="header-left">
        <div class="brand-logo">
          <v-icon icon="mdi-shield-account" color="#00f2ff" size="32"></v-icon>
        </div>
        <div class="brand-text">
          <h1>VEC SKILLS</h1>
          <span class="mono-text">PERSONNEL EVALUATION SYSTEM // V.2.0</span>
        </div>
      </div>
      
      <div class="header-right">
        <div class="user-profile">
          <div class="user-info text-end mr-3 hidden-sm-and-down">
            <div class="user-name">{{ auth.user?.name || 'COMMANDER' }}</div>
            <div class="user-role mono-text">LEVEL 5 CLEARANCE</div>
          </div>
          <v-menu location="bottom end" transition="slide-y-transition">
            <template #activator="{ props }">
              <button class="profile-btn" v-bind="props">
                <v-icon icon="mdi-account-circle-outline"></v-icon>
              </button>
            </template>
            <v-list class="sci-fi-menu">
              <v-list-item prepend-icon="mdi-account-box" title="PROFILE DATA" link></v-list-item>
              <v-list-item prepend-icon="mdi-cog" title="SYSTEM CONFIG" link></v-list-item>
              <v-divider class="border-cyan"></v-divider>
              <v-list-item prepend-icon="mdi-power" title="LOGOUT" class="text-red" @click="logout"></v-list-item>
            </v-list>
          </v-menu>
        </div>
      </div>
    </header>

    <main class="dashboard-content">
      
      <section class="greeting-section">
        <h2 class="greeting-text">
          WELCOME BACK, <span class="highlight">{{ auth.user?.name || 'USER' }}</span>
        </h2>
        <p class="status-text mono-text">
          SYSTEM STATUS: <span class="text-cyan">ONLINE</span> // READY FOR INPUT
        </p>
      </section>

      <section class="stats-container" v-if="!loading">
        <div class="data-module cyan">
          <div class="module-header mono-text">
            <v-icon icon="mdi-file-document-multiple-outline" size="small"></v-icon>
            EVIDENCE FILES
          </div>
          <div class="module-value">{{ stats.uploads }}</div>
          <div class="module-decoration">
            <div class="bar"></div>
            <div class="dots"></div>
          </div>
        </div>

        <div class="data-module magenta">
          <div class="module-header mono-text">
            <v-icon icon="mdi-clipboard-check-outline" size="small"></v-icon>
            TOTAL EVALUATIONS
          </div>
          <div class="module-value">{{ stats.evaluations }}</div>
          <div class="module-decoration">
            <div class="bar"></div>
            <div class="dots"></div>
          </div>
        </div>

        <div class="data-module amber">
          <div class="module-header mono-text">
            <v-icon icon="mdi-chart-line-variant" size="small"></v-icon>
            PERFORMANCE SCORE
          </div>
          <div class="module-value">{{ stats.score }}<span class="unit">%</span></div>
          <div class="module-decoration">
            <div class="bar"></div>
            <div class="dots"></div>
          </div>
        </div>
      </section>

      <section v-else class="loading-container">
        <v-progress-circular indeterminate color="#00f2ff" size="64"></v-progress-circular>
        <div class="loading-text mt-4">INITIALIZING DASHBOARD...</div>
      </section>

      <section class="control-panel mt-8">
        <div class="panel-header">
          <v-icon icon="mdi-console" start color="#00f2ff"></v-icon> QUICK OPERATIONS
        </div>
        <div class="action-buttons">
          <button class="cy-btn primary">
            <v-icon start icon="mdi-upload"></v-icon> UPLOAD EVIDENCE
          </button>
          <button class="cy-btn secondary">
            <v-icon start icon="mdi-table-clock"></v-icon> EVALUATION SCHEDULE
          </button>
          <button class="cy-btn outline">
            <v-icon start icon="mdi-book-open-page-variant"></v-icon> SYSTEM MANUAL
          </button>
        </div>
      </section>

    </main>

    <footer class="sci-fi-footer mono-text">
      <div class="footer-line"></div>
      <div class="footer-text">
        © 2026 VEC SKILLS SYSTEM <span class="separator">|</span> POWERED BY KRUOAK CORP. <span class="separator">|</span> V.2.0.1
      </div>
    </footer>

  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { useRouter } from 'vue-router'
// import { useAuthStore } from '~/stores/auth' 

const router = useRouter()
// Mock Auth
const auth = { user: { name: 'Admin Zero' }, logout: () => console.log('logout') }

const stats = ref({ uploads: 0, evaluations: 0, score: 0 })
const loading = ref(true)

onMounted(async () => {
  setTimeout(() => {
    stats.value = { uploads: 12, evaluations: 5, score: 88 }
    loading.value = false
  }, 1200)
})

function logout() {
  auth.logout()
  router.push('/login')
}
</script>

<style scoped>
/* FONTS LOADED:
   1. Rajdhani: For Main UI (Very squared, techy look)
   2. Orbitron: For Headers & Large Numbers (Futuristic)
   3. JetBrains Mono: For small details/code-like text
*/
@import url('https://fonts.googleapis.com/css2?family=Rajdhani:wght@500;600;700&family=Orbitron:wght@400;700;900&family=JetBrains+Mono:wght@400;700&display=swap');

/* === CORE LAYOUT === */
.sci-fi-dashboard {
  min-height: 100vh;
  background-color: #020508;
  color: #c9e1f5;
  font-family: 'Rajdhani', sans-serif; /* Changed to Rajdhani */
  position: relative;
  overflow-x: hidden;
  display: flex; flex-direction: column;
  letter-spacing: 0.5px;
}

/* Helper Class for Monospace details */
.mono-text { font-family: 'JetBrains Mono', monospace !important; letter-spacing: 0px; font-size: 0.85em; }

/* Background Effects */
.bg-grid {
  position: fixed; top: 0; left: 0; width: 100%; height: 100%;
  background-image: 
    linear-gradient(rgba(0, 242, 255, 0.03) 1px, transparent 1px),
    linear-gradient(90deg, rgba(0, 242, 255, 0.03) 1px, transparent 1px);
  background-size: 40px 40px;
  z-index: 0; pointer-events: none;
}
.bg-glow {
  position: fixed; top: 0; left: 0; width: 100%; height: 100%;
  background: radial-gradient(circle at 50% 0%, rgba(0, 242, 255, 0.1), transparent 60%);
  z-index: 0; pointer-events: none;
}
.scanner-line {
  position: fixed; top: 0; left: 0; width: 100%; height: 2px;
  background: linear-gradient(90deg, transparent, #00f2ff, transparent);
  animation: scan 5s linear infinite;
  z-index: 1; pointer-events: none; opacity: 0.3;
}
@keyframes scan { 0% { top: -10%; } 100% { top: 110%; } }

/* === HEADER === */
.hud-header {
  position: relative; z-index: 10;
  display: flex; justify-content: space-between; align-items: center;
  padding: 15px 30px;
  background: rgba(5, 15, 25, 0.85);
  backdrop-filter: blur(10px);
  border-bottom: 1px solid rgba(0, 242, 255, 0.3);
  box-shadow: 0 5px 20px rgba(0,0,0,0.5);
}
.header-left { display: flex; align-items: center; gap: 15px; }
.brand-text h1 { font-family: 'Orbitron'; font-size: 24px; margin: 0; line-height: 1; color: #fff; letter-spacing: 3px; font-weight: 900; }
.brand-text span { color: #00f2ff; opacity: 0.8; font-size: 11px; }

.user-profile { display: flex; align-items: center; gap: 10px; }
.user-name { font-family: 'Orbitron'; color: #fff; font-size: 16px; text-align: right; letter-spacing: 1px; }
.user-role { color: #00f2ff; font-size: 10px; text-align: right; }
.profile-btn {
  width: 45px; height: 45px; border: 1px solid #00f2ff; background: rgba(0, 242, 255, 0.1);
  color: #00f2ff; cursor: pointer; transition: 0.3s;
  clip-path: polygon(10px 0, 100% 0, 100% calc(100% - 10px), calc(100% - 10px) 100%, 0 100%, 0 10px);
}
.profile-btn:hover { background: #00f2ff; color: #000; box-shadow: 0 0 15px #00f2ff; }

/* === CONTENT === */
.dashboard-content {
  flex: 1; position: relative; z-index: 5;
  padding: 40px; max-width: 1400px; margin: 0 auto; width: 100%;
}

.greeting-text { font-family: 'Orbitron'; font-size: 32px; color: #fff; margin-bottom: 5px; letter-spacing: 1px; }
.greeting-text .highlight { color: #00f2ff; text-shadow: 0 0 10px rgba(0, 242, 255, 0.5); }
.status-text { color: #777; margin-bottom: 30px; }

/* === STATS MODULES === */
.stats-container {
  display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 20px;
}
.data-module {
  background: rgba(2, 10, 15, 0.6); border: 1px solid rgba(255,255,255,0.1);
  padding: 25px; position: relative; overflow: hidden; transition: 0.3s;
  backdrop-filter: blur(5px);
}
.data-module:hover { transform: translateY(-5px); box-shadow: 0 10px 30px rgba(0,0,0,0.5); }

/* Color Variations */
.data-module.cyan { border-left: 4px solid #00f2ff; }
.data-module.cyan .module-value { color: #00f2ff; text-shadow: 0 0 15px rgba(0, 242, 255, 0.4); }

.data-module.magenta { border-left: 4px solid #ff0055; }
.data-module.magenta .module-value { color: #ff0055; text-shadow: 0 0 15px rgba(255, 0, 85, 0.4); }

.data-module.amber { border-left: 4px solid #ffaa00; }
.data-module.amber .module-value { color: #ffaa00; text-shadow: 0 0 15px rgba(255, 170, 0, 0.4); }

.module-header {
  color: #aaa; margin-bottom: 15px; display: flex; align-items: center; gap: 8px; font-weight: bold;
}
.module-value { font-family: 'Orbitron'; font-size: 56px; font-weight: 700; line-height: 1; letter-spacing: 2px; }
.module-value .unit { font-size: 24px; opacity: 0.7; margin-left: 5px; }

.module-decoration {
  position: absolute; bottom: 15px; right: 15px; display: flex; flex-direction: column; align-items: flex-end; gap: 3px;
}
.module-decoration .bar { width: 50px; height: 2px; background: rgba(255,255,255,0.2); }
.module-decoration .dots { width: 20px; height: 2px; background: rgba(255,255,255,0.2); }

/* === CONTROL PANEL === */
.control-panel {
  background: rgba(5, 15, 25, 0.5); border: 1px solid rgba(0, 242, 255, 0.15);
  padding: 30px; margin-top: 40px; position: relative;
}
.control-panel::before { content: ''; position: absolute; top: 0; left: 0; width: 100px; height: 2px; background: #00f2ff; }
.panel-header {
  font-family: 'Orbitron'; color: #fff; font-size: 18px; margin-bottom: 25px;
  display: flex; align-items: center; gap: 10px; letter-spacing: 1px;
}
.action-buttons { display: flex; gap: 15px; flex-wrap: wrap; }

/* Cyber Buttons */
.cy-btn {
  border: none; padding: 12px 30px; 
  font-family: 'Rajdhani'; font-weight: 700; font-size: 16px; text-transform: uppercase; letter-spacing: 1px;
  cursor: pointer; display: flex; align-items: center; gap: 10px; transition: 0.2s;
  clip-path: polygon(15px 0, 100% 0, 100% calc(100% - 15px), calc(100% - 15px) 100%, 0 100%, 0 15px);
}
.cy-btn.primary { background: #00f2ff; color: #000; }
.cy-btn.primary:hover { background: #fff; box-shadow: 0 0 20px #00f2ff; }

.cy-btn.secondary { background: rgba(0, 242, 255, 0.1); border: 1px solid #00f2ff; color: #00f2ff; }
.cy-btn.secondary:hover { background: rgba(0, 242, 255, 0.2); color: #fff; box-shadow: 0 0 10px #00f2ff; }

.cy-btn.outline { background: transparent; border: 1px solid #555; color: #ccc; }
.cy-btn.outline:hover { border-color: #fff; color: #fff; }

/* === FOOTER === */
.sci-fi-footer {
  margin-top: auto; padding: 20px; text-align: center; position: relative; z-index: 5;
}
.footer-text { font-size: 11px; color: #555; }
.footer-text .separator { color: #00f2ff; margin: 0 5px; }

/* === LOADING === */
.loading-container { display: flex; flex-direction: column; align-items: center; justify-content: center; height: 200px; }
.loading-text { font-family: 'Orbitron'; color: #00f2ff; font-size: 14px; letter-spacing: 2px; }

/* === MENU OVERRIDE === */
.sci-fi-menu { 
  background: #0a121d !important; border: 1px solid #00f2ff !important; color: #fff !important; 
  font-family: 'Rajdhani', sans-serif !important; font-weight: 600; letter-spacing: 1px;
}
.border-cyan { border-color: rgba(0, 242, 255, 0.3) !important; }

/* Utilities */
.text-cyan { color: #00f2ff !important; }
</style>