<script setup>
import { ref, onMounted, computed } from 'vue'
import { useRouter, useRoute } from 'vue-router' // เพิ่ม useRoute ถ้าต้องการเช็ค active
import { useMenu } from '~/composables/useMenu'
import { useAuthStore } from '~/stores/auth'

const router = useRouter()
const route = useRoute()
const drawer = ref(true)
const authStore = useAuthStore()

const role = computed(() => authStore.user?.role || '')

const { menu } = useMenu(role)

const userProfile = computed(() => ({
  name: authStore.user?.name_th || 'Guest',
  email: authStore.user?.email || '',
  initials: (authStore.user?.name_th || 'G').charAt(0).toUpperCase()
}))

onMounted(() => {
  authStore.hydrateFromStorage()
})

const logout = () => {
  authStore.logout()
  router.push('/login')
}
</script>

<template>
  <div class="cyber-layout">
    <!-- Background Effects -->
    <div class="grid-background"></div>
    <div class="scanner-line"></div>
    <div class="corner-decor top-left"></div>
    <div class="corner-decor top-right"></div>
    <div class="corner-decor bottom-left"></div>
    <div class="corner-decor bottom-right"></div>

    <!-- Navigation Drawer -->
    <aside class="cyber-drawer" :class="{ open: drawer }">
      <div class="drawer-header">
        <div class="pilot-icon-box">
          <svg viewBox="0 0 24 24" class="svg-icon-cyan">
            <path d="M12 2L2 7l10 5 10-5-10-5zM2 17l10 5 10-5M2 12l10 5 10-5"/>
          </svg>
        </div>
        <div class="title-group">
          <h2>VEC EVALUATION</h2>
          <p class="subtitle">SYSTEM v1.0.25</p>
        </div>
      </div>

      <div class="system-tag">OPERATOR: {{ userProfile.name }}</div>

      <nav class="menu-list">
        <div v-for="(section, i) in menu" :key="i" class="menu-section">
          <div v-if="section.label" class="section-label">{{ section.label }}</div>
          <button
            v-for="(it, j) in section.items"
            :key="j"
            class="menu-item"
            :class="{ active: route.path === it.to }"
            @click="router.push(it.to)"
          >
            <svg viewBox="0 0 24 24" class="menu-icon">
              <path :d="it.iconPath || 'M12 2L2 7l10 5 10-5-10-5z'" />
            </svg>
            <span>{{ it.label }}</span>
            <div class="item-glow"></div>
          </button>
        </div>
      </nav>

      <div class="drawer-footer">
        <button class="logout-btn" @click="logout">
          <span>TERMINATE SESSION</span>
          <div class="btn-flare"></div>
        </button>
      </div>
    </aside>

    <!-- Overlay สำหรับ mobile เมื่อ Drawer เปิด -->
    <div class="drawer-overlay" :class="{ active: drawer }" @click="drawer = false"></div>

    <!-- Main Content Wrapper (รวม App bar และ Content) -->
    <div class="cyber-content" :class="{ 'drawer-open': drawer }">
      <!-- App Bar - ตอนนี้จะเลื่อนตาม Drawer แล้ว -->
      <header class="cyber-appbar glass-effect">
        <button class="toggle-btn" @click="drawer = !drawer">
          <svg viewBox="0 0 24 24" class="svg-icon-cyan">
            <path d="M3 18h18v-2H3v2zm0-5h18v-2H3v2zm0-7v2h18V6H3z"/>
          </svg>
        </button>

        <h1 class="appbar-title">ระบบประเมินบุคลากร // PILOT DASHBOARD</h1>

        <div class="profile-menu">
          <button class="profile-btn">
            <div class="avatar-glow">
              <div class="avatar-initial">{{ userProfile.initials }}</div>
            </div>
          </button>

          <div class="profile-dropdown glass-effect">
            <div class="profile-info">
              <div class="avatar-glow small">
                <div class="avatar-initial small">{{ userProfile.initials }}</div>
              </div>
              <div>
                <div class="profile-name">{{ userProfile.name }}</div>
                <div class="profile-email">{{ userProfile.email }}</div>
              </div>
            </div>
            <div class="profile-divider"></div>
            <button class="profile-logout" @click="logout">
              <span>TERMINATE SESSION</span>
            </button>
          </div>
        </div>
      </header>

      <!-- Main Content -->
      <main class="page-content">
        <div class="content-container">
          <slot />
        </div>

        <footer class="cyber-footer">
          <span>© 2026 VEC Skills — Evaluation System // RESTRICTED ACCESS</span>
          <div class="blink-dot"></div>
        </footer>
      </main>
    </div>
  </div>
</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700&family=Kanit:wght@300;400;600&family=JetBrains+Mono&display=swap');

.cyber-layout {
  min-height: 100vh;
  background-color: #01080e;
  background-image: radial-gradient(circle at 50% 50%, #051a2b 0%, #010508 100%);
  color: #c9e1f5;
  font-family: 'Kanit', sans-serif;
  position: relative;
  overflow-x: hidden;
}

/* Background Effects */
.grid-background, .scanner-line, .corner-decor {
  position: fixed;
  pointer-events: none;
  z-index: 0;
}

.grid-background {
  inset: 0;
  background-image: 
    linear-gradient(rgba(0, 242, 255, 0.05) 1px, transparent 1px),
    linear-gradient(90deg, rgba(0, 242, 255, 0.05) 1px, transparent 1px);
  background-size: 40px 40px;
}

.scanner-line {
  top: 0; left: 0; width: 100%; height: 4px;
  background: linear-gradient(180deg, rgba(0, 242, 255, 0.4), transparent);
  animation: scan 8s linear infinite;
  z-index: 5;
}

@keyframes scan { from { top: -10%; } to { top: 110%; } }

.corner-decor {
  width: 80px; height: 80px; 
  border-color: #00f2ff; border-style: solid; opacity: 0.3;
}
.top-left { top: 90px; left: 30px; border-width: 3px 0 0 3px; }
.top-right { top: 90px; right: 30px; border-width: 3px 3px 0 0; }
.bottom-left { bottom: 30px; left: 30px; border-width: 0 0 3px 3px; }
.bottom-right { bottom: 30px; right: 30px; border-width: 0 3px 3px 0; }

/* Drawer Overlay (mobile) */
.drawer-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.7);
  z-index: 90;
  opacity: 0;
  visibility: hidden;
  transition: all 0.4s;
}
.drawer-overlay.active {
  opacity: 1;
  visibility: visible;
}

/* Drawer */
.cyber-drawer {
  position: fixed;
  left: -320px;
  top: 0;
  width: 320px;
  height: 100vh;
  background: rgba(2, 12, 20, 0.98);
  border-right: 1px solid rgba(0, 242, 255, 0.4);
  box-shadow: 0 0 50px rgba(0, 242, 255, 0.15);
  transition: left 0.5s cubic-bezier(0.25, 0.8, 0.25, 1);
  z-index: 100;
  display: flex;
  flex-direction: column;
}
.cyber-drawer.open {
  left: 0;
}

/* Drawer content styles (เหมือนเดิม) */
.drawer-header { padding: 30px 24px 20px; display: flex; align-items: center; gap: 16px; border-bottom: 1px solid rgba(0, 242, 255, 0.2); }
.pilot-icon-box { width: 50px; height: 50px; border: 1px solid #00f2ff; display: flex; align-items: center; justify-content: center; background: rgba(0, 242, 255, 0.1); }
.title-group h2 { font-family: 'Orbitron', sans-serif; font-size: 19px; color: #fff; letter-spacing: 2px; margin: 0; }
.subtitle { font-family: 'JetBrains Mono', monospace; font-size: 10px; color: #00f2ff; margin: 4px 0 0; letter-spacing: 1px; }
.system-tag { padding: 0 24px; margin: 20px 0 10px; font-family: 'JetBrains Mono', monospace; font-size: 10px; color: #00f2ff; opacity: 0.8; letter-spacing: 1px; }
.menu-list { flex: 1; padding: 10px 0; overflow-y: auto; }
.section-label { padding: 0 24px 8px; font-size: 10px; color: #00f2ff; text-transform: uppercase; letter-spacing: 2px; opacity: 0.7; font-weight: bold; }
.menu-item { width: 100%; padding: 14px 24px; background: transparent; border: none; color: #5a7b8c; display: flex; align-items: center; gap: 14px; font-family: 'JetBrains Mono', monospace; font-size: 13px; cursor: pointer; position: relative; overflow: hidden; transition: all 0.3s; }
.menu-item:hover, .menu-item.active { color: #00f2ff; background: rgba(0, 242, 255, 0.08); }
.menu-item.active .item-glow { width: 100%; }
.menu-icon { width: 20px; height: 20px; fill: none; stroke: currentColor; stroke-width: 1.8; }
.item-glow { position: absolute; bottom: 0; left: 0; width: 0; height: 1px; background: #00f2ff; transition: width 0.4s; box-shadow: 0 0 10px #00f2ff; }
.drawer-footer { padding: 24px; border-top: 1px solid rgba(0, 242, 255, 0.2); }
.logout-btn { width: 100%; padding: 14px; background: rgba(255, 62, 62, 0.2); border: 1px solid rgba(255, 62, 62, 0.4); color: #ff6b6b; font-family: 'Orbitron', sans-serif; font-weight: bold; font-size: 12px; letter-spacing: 1px; cursor: pointer; position: relative; overflow: hidden; clip-path: polygon(5% 0, 100% 0, 95% 100%, 0 100%); transition: all 0.4s; }
.logout-btn:hover { background: #ff3e3e; color: #000; box-shadow: 0 0 20px rgba(255, 62, 62, 0.6); }

/* Main Content Area - รวม App bar และ Content */
.cyber-content {
  min-height: 100vh;
  margin-left: 0;
  transition: margin-left 0.5s cubic-bezier(0.25, 0.8, 0.25, 1);
  position: relative;
  z-index: 10;
}
.cyber-content.drawer-open {
  margin-left: 320px;
}

/* App Bar - ตอนนี้อยู่ภายใต้ .cyber-content จึงเลื่อนตาม */
.cyber-appbar {
  position: fixed;
  top: 0;
  left: 0; /* ไม่ต้อง right: 0 แล้ว เพราะจะตาม parent */
  right: 0;
  height: 80px;
  background: rgba(2, 12, 20, 0.92);
  backdrop-filter: blur(12px);
  border-bottom: 1px solid rgba(0, 242, 255, 0.5);
  display: flex;
  align-items: center;
  padding: 0 24px;
  z-index: 80;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.4);
}

.toggle-btn {
  width: 50px; height: 50px;
  background: rgba(0, 242, 255, 0.1);
  border: 1px solid rgba(0, 242, 255, 0.3);
  border-radius: 8px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s;
}
.toggle-btn:hover {
  background: rgba(0, 242, 255, 0.2);
  box-shadow: 0 0 15px rgba(0, 242, 255, 0.4);
}
.toggle-btn svg { width: 28px; height: 28px; stroke: #00f2ff; }

.appbar-title {
  font-family: 'Orbitron', sans-serif;
  font-size: 20px;
  color: #00f2ff;
  letter-spacing: 3px;
  margin-left: 20px;
  text-shadow: 0 0 12px rgba(0, 242, 255, 0.6);
}

/* Profile Menu */
.profile-menu { margin-left: auto; position: relative; }
.profile-btn { background: none; border: none; cursor: pointer; padding: 8px; }
.avatar-glow { width: 48px; height: 48px; background: rgba(0, 242, 255, 0.2); border: 2px solid #00f2ff; border-radius: 50%; display: flex; align-items: center; justify-content: center; box-shadow: 0 0 20px rgba(0, 242, 255, 0.4); transition: all 0.3s; }
.profile-btn:hover .avatar-glow { box-shadow: 0 0 30px #00f2ff; transform: scale(1.1); }
.avatar-initial { font-family: 'Orbitron', sans-serif; font-size: 20px; color: #00f2ff; font-weight: bold; }
.small { width: 36px; height: 36px; font-size: 15px; }

.profile-dropdown {
  position: absolute;
  top: 90px;
  right: 10px;
  width: 280px;
  background: rgba(2, 12, 20, 0.98);
  border: 1px solid rgba(0, 242, 255, 0.4);
  border-radius: 12px;
  padding: 20px;
  opacity: 0;
  visibility: hidden;
  transform: translateY(-10px);
  transition: all 0.4s ease-out;
  box-shadow: 0 15px 40px rgba(0, 0, 0, 0.7);
  z-index: 200;
}
.profile-menu:hover .profile-dropdown {
  opacity: 1;
  visibility: visible;
  transform: translateY(0);
}

/* Content & Footer */
.page-content {
  padding: 100px 40px 80px; /* เพิ่ม top padding ให้ App bar */
  min-height: calc(100vh - 80px);
}
.content-container {
  max-width: 1600px;
  margin: 0 auto;
}
.cyber-footer {
  text-align: center;
  padding: 40px 0;
  font-family: 'JetBrains Mono', monospace;
  font-size: 11px;
  color: #00f2ff;
  opacity: 0.7;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
}
.blink-dot { width: 7px; height: 7px; background: #00ff9d; border-radius: 50%; animation: blink 1.5s infinite; }
@keyframes blink { 0%, 100% { opacity: 0.4; } 50% { opacity: 1; } }

.btn-flare { position: absolute; top: 0; left: -100%; width: 50%; height: 100%; background: linear-gradient(90deg, transparent, rgba(255,255,255,0.4), transparent); transition: left 0.6s; }
.logout-btn:hover .btn-flare { left: 100%; }

/* Responsive */
@media (max-width: 1024px) {
  .cyber-content.drawer-open { margin-left: 0; }
  .page-content { padding: 90px 20px 60px; }
}
@media (max-width: 600px) {
  .appbar-title { font-size: 16px; margin-left: 10px; }
}
</style>