<script setup>
import { ref, computed } from 'vue'

// --------------------------------------------------------
// 1. MOCK DATA 
// --------------------------------------------------------
const assignmentInfo = ref({
  id: 6,
  evaluator: 'อ.สมชาย ใจดี',
  evaluatee: 'นายรักเรียน เพียรศึกษา',
  period: 'ภาคเรียนที่ 2/2567',
  department: 'เทคโนโลยีสารสนเทศ'
})

const evaluationForm = ref([
  {
    id: 1,
    code: 'TOP1',
    title: 'INSTRUCTIONAL MGMT',
    title_th: 'ด้านการจัดการเรียนการสอน',
    description: 'คุณภาพการวางแผนการสอน สื่อการสอน การวัดผล และผลสัมฤทธิ์',
    indicators: [
      { id: 1, code: 'T1-PLAN', name: 'แผนการจัดการเรียนรู้', desc: 'แผนการสอนสอดคล้องมาตรฐานและตัวชี้วัด', type: 'score_1_4', score: null, note: '' },
      { id: 2, code: 'T1-MEDIA', name: 'สื่อการเรียนรู้', desc: 'ใบงาน/แบบฝึก/มัลติมีเดียเหมาะสมกับผู้เรียน', type: 'score_1_4', score: null, note: '' },
      { id: 4, code: 'T1-REFLECT', name: 'บันทึกหลังการสอน', desc: 'สะท้อนผลและการปรับปรุงแผนการสอน', type: 'yes_no', yes_no_val: null, note: '' }
    ]
  },
  {
    id: 2,
    code: 'TOP2',
    title: 'CLASSROOM ADMIN',
    title_th: 'ด้านการบริหารจัดการชั้นเรียน',
    description: 'การจัดบรรยากาศ กฎระเบียบ การดูแล/ให้คำปรึกษา',
    indicators: [
      { id: 6, code: 'T2-CHART', name: 'แผนภูมิ/ตาราง', desc: 'แผนผังที่นั่ง กฎห้องเรียน ตารางเวร', type: 'yes_no', yes_no_val: null, note: '' },
      { id: 7, code: 'T2-HOMEVISIT', name: 'บันทึกการเยี่ยมบ้าน', desc: 'ร่วมมือผู้ปกครอง/ประสานเครือข่าย', type: 'yes_no', yes_no_val: null, note: '' },
      { id: 9, code: 'T2-ACT', name: 'โครงการ/กิจกรรม', desc: 'กิจกรรมส่งเสริมการเรียนรู้และคุณลักษณะ', type: 'score_1_4', score: null, note: '' }
    ]
  }
])

// --------------------------------------------------------
// 2. LOGIC
// --------------------------------------------------------
const progress = computed(() => {
  let totalItems = 0
  let filledItems = 0
  evaluationForm.value.forEach(topic => {
    topic.indicators.forEach(item => {
      totalItems++
      if (item.type === 'score_1_4' && item.score !== null) filledItems++
      else if (item.type === 'yes_no' && item.yes_no_val !== null) filledItems++
    })
  })
  return totalItems === 0 ? 0 : Math.round((filledItems / totalItems) * 100)
})

const openPanels = ref([0, 1])

const submitEvaluation = () => {
  const resultsToSave = []
  evaluationForm.value.forEach(topic => {
    topic.indicators.forEach(item => {
      if (item.score !== null || item.yes_no_val !== null) {
        resultsToSave.push({
          assignment_id: assignmentInfo.value.id,
          topic_id: topic.id,
          indicator_id: item.id,
          score: item.score,
          value_yes_no: item.yes_no_val,
          notes: item.note
        })
      }
    })
  })
  console.log(JSON.stringify(resultsToSave, null, 2))
  alert(`TRANSMISSION COMPLETE: ${resultsToSave.length} DATA PACKETS SENT.`)
}

// Helpers for Styles
const getScoreColor = (score) => {
    if(!score) return 'transparent'
    if(score === 1) return '#ff0055' // Red
    if(score === 2) return '#ffaa00' // Orange
    if(score === 3) return '#00f2ff' // Cyan
    if(score === 4) return '#00ff88' // Green
    return 'transparent'
}
</script>

<template>
  <div class="sci-fi-dashboard">
    <div class="bg-grid"></div>
    <div class="bg-glow"></div>

    <v-container class="pb-16 relative z-10">
      
      <div class="target-panel mb-8">
         <div class="d-flex flex-column flex-md-row align-center">
            <div class="hex-avatar-lg mr-md-6 mb-4 mb-md-0">
                <span class="text-h3 font-weight-bold">{{ assignmentInfo.evaluatee.charAt(0) }}</span>
            </div>

            <div class="flex-grow-1 text-center text-md-left">
                <div class="d-flex align-center justify-center justify-md-start mb-1">
                    <h1 class="orbitron-header text-h5 text-white mr-2">{{ assignmentInfo.evaluatee }}</h1>
                    <v-chip size="x-small" color="#00f2ff" variant="outlined" class="mono-text">TARGET</v-chip>
                </div>
                <div class="mono-text text-cyan-lighten-2 mb-2">
                    <v-icon size="small" start>mdi-domain</v-icon> {{ assignmentInfo.department }}
                </div>
                <div class="d-flex align-center justify-center justify-md-start gap-4 text-caption text-grey">
                    <span><v-icon size="x-small" color="#ffaa00">mdi-clock-outline</v-icon> {{ assignmentInfo.period }}</span>
                    <span><v-icon size="x-small" color="#00ff88">mdi-account-tie</v-icon> EVALUATOR: {{ assignmentInfo.evaluator }}</span>
                </div>
            </div>

            <div class="progress-module mt-4 mt-md-0 text-center ml-md-6">
                <v-progress-circular 
                    :model-value="progress" 
                    :color="progress === 100 ? '#00ff88' : '#00f2ff'" 
                    size="80" 
                    width="8"
                    class="glow-circle"
                >
                    <span class="font-weight-bold mono-text">{{ progress }}%</span>
                </v-progress-circular>
                <div class="text-caption mt-2 mono-text text-cyan">SYNC STATUS</div>
            </div>
         </div>
      </div>

      <v-expansion-panels v-model="openPanels" multiple variant="accordion" class="sci-fi-accordion">
        
        <v-expansion-panel
          v-for="(topic, index) in evaluationForm"
          :key="topic.id"
          class="mb-4 panel-item"
          elevation="0"
        >
          <v-expansion-panel-title class="panel-header py-4">
            <div class="d-flex align-center w-100">
                <div class="header-deco mr-4">{{ topic.code }}</div>
                <div>
                    <div class="orbitron-header text-subtitle-1 text-white">{{ topic.title }}</div>
                    <div class="text-caption text-cyan-lighten-3 mono-text">// {{ topic.title_th }}</div>
                </div>
            </div>
          </v-expansion-panel-title>

          <v-expansion-panel-text class="panel-content">
            <div class="desc-box mb-6">
               <v-icon icon="mdi-information-outline" color="#00f2ff" size="small" class="mr-2"></v-icon>
               <span class="mono-text text-caption">{{ topic.description }}</span>
            </div>
            
            <div 
              v-for="(indicator, i) in topic.indicators" 
              :key="indicator.id" 
              class="indicator-row py-6"
              :class="{ 'border-b': i !== topic.indicators.length - 1 }"
            >
              <v-row no-gutters align="start">
                <v-col cols="12" md="7" class="pr-md-6 mb-4 mb-md-0">
                   <div class="d-flex">
                        <div class="indicator-code mr-3">{{ indicator.code }}</div>
                        <div>
                            <div class="text-body-1 font-weight-bold text-white rajdhani-text mb-1">
                                {{ indicator.name }}
                            </div>
                            <div class="text-body-2 text-grey-lighten-1 mb-3">
                                {{ indicator.desc }}
                            </div>
                            <v-btn
                                variant="outlined"
                                density="compact"
                                color="#00f2ff"
                                prepend-icon="mdi-paperclip"
                                class="evidence-btn"
                                size="small"
                            >
                                VIEW EVIDENCE_LOG
                            </v-btn>
                        </div>
                   </div>
                </v-col>

                <v-col cols="12" md="5">
                  <div class="control-panel pa-4">
                      
                      <div v-if="indicator.type === 'score_1_4'">
                         <div class="d-flex justify-space-between text-caption mono-text text-grey mb-2">
                            <span>LEVEL</span>
                            <span>{{ indicator.score || '0' }} / 4</span>
                         </div>
                         <div class="score-grid">
                            <button 
                                v-for="n in 4" :key="n"
                                class="score-btn"
                                :class="{ 'active': indicator.score >= n, 'selected': indicator.score === n }"
                                @click="indicator.score = n"
                            >
                                {{ n }}
                            </button>
                         </div>
                      </div>

                      <div v-else-if="indicator.type === 'yes_no'">
                        <div class="text-caption mono-text text-grey mb-2">VALIDATION</div>
                        <div class="d-flex gap-2">
                             <button 
                                class="binary-btn btn-yes" 
                                :class="{ 'active': indicator.yes_no_val === 'yes' }"
                                @click="indicator.yes_no_val = 'yes'"
                             >
                                <v-icon icon="mdi-check" start></v-icon> PASS
                             </button>
                             <button 
                                class="binary-btn btn-no"
                                :class="{ 'active': indicator.yes_no_val === 'no' }"
                                @click="indicator.yes_no_val = 'no'"
                             >
                                <v-icon icon="mdi-close" start></v-icon> FAIL
                             </button>
                        </div>
                      </div>

                      <div class="mt-4">
                        <input 
                            v-model="indicator.note" 
                            type="text" 
                            class="sci-fi-input" 
                            placeholder="ADD_COMMENT >"
                        >
                      </div>

                  </div>
                </v-col>
              </v-row>
            </div>
          </v-expansion-panel-text>
        </v-expansion-panel>

      </v-expansion-panels>
    </v-container>

    <div class="sci-fi-footer">
        <v-container>
            <v-row justify="end" align="center">
                <v-col cols="auto" class="mr-4 hidden-sm-and-down">
                     <span class="mono-text text-caption" :class="progress === 100 ? 'text-green-accent-3' : 'text-grey'">
                        SYSTEM READINESS: {{ progress }}%
                     </span>
                </v-col>
                <v-col cols="12" sm="4" md="3">
                    <button 
                        class="execute-btn" 
                        :disabled="progress < 100"
                        @click="submitEvaluation"
                        :class="{ 'ready': progress === 100 }"
                    >
                        <span class="btn-content">
                            <v-icon icon="mdi-console-network" class="mr-2"></v-icon> 
                            {{ progress < 100 ? 'AWAITING DATA...' : 'EXECUTE PROTOCOL' }}
                        </span>
                        <div class="btn-glitch"></div>
                    </button>
                </v-col>
            </v-row>
        </v-container>
    </div>

  </div>
</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Rajdhani:wght@500;600;700&family=Orbitron:wght@400;700;900&family=JetBrains+Mono:wght@400;700&display=swap');

/* === CORE LAYOUT === */
.sci-fi-dashboard {
  min-height: 100vh;
  background-color: #020508;
  color: #c9e1f5;
  font-family: 'Rajdhani', sans-serif;
  position: relative;
  padding-bottom: 80px; /* Space for footer */
}

/* Fonts */
.orbitron-header { font-family: 'Orbitron', sans-serif; letter-spacing: 1px; }
.mono-text { font-family: 'JetBrains Mono', monospace; }
.rajdhani-text { font-family: 'Rajdhani', sans-serif; }

/* Backgrounds */
.bg-grid {
  position: fixed; top: 0; left: 0; width: 100%; height: 100%;
  background-image: linear-gradient(rgba(0, 242, 255, 0.03) 1px, transparent 1px),
  linear-gradient(90deg, rgba(0, 242, 255, 0.03) 1px, transparent 1px);
  background-size: 30px 30px; pointer-events: none;
}
.bg-glow {
  position: fixed; top: 0; left: 0; width: 100%; height: 100%;
  background: radial-gradient(circle at 50% 0%, rgba(0, 70, 80, 0.3), transparent 70%);
  pointer-events: none;
}

/* === HEADER PANEL === */
.target-panel {
    background: rgba(5, 15, 25, 0.8);
    border: 1px solid rgba(0, 242, 255, 0.3);
    padding: 20px;
    backdrop-filter: blur(10px);
    clip-path: polygon(20px 0, 100% 0, 100% calc(100% - 20px), calc(100% - 20px) 100%, 0 100%, 0 20px);
    box-shadow: 0 0 20px rgba(0,0,0,0.5);
}

.hex-avatar-lg {
    width: 80px; height: 80px;
    background: #00f2ff;
    color: #000;
    display: flex; align-items: center; justify-content: center;
    clip-path: polygon(50% 0%, 100% 25%, 100% 75%, 50% 100%, 0% 75%, 0% 25%);
}

.glow-circle { filter: drop-shadow(0 0 5px rgba(0, 242, 255, 0.5)); }

/* === ACCORDION === */
.sci-fi-accordion :deep(.v-expansion-panel) {
    background: transparent !important;
    border: 1px solid rgba(255,255,255,0.1);
    color: #fff;
}
.sci-fi-accordion :deep(.v-expansion-panel-title) {
    background: rgba(255,255,255,0.02);
}
.sci-fi-accordion :deep(.v-expansion-panel-title--active) {
    background: rgba(0, 242, 255, 0.1);
    border-bottom: 1px solid rgba(0, 242, 255, 0.3);
}

.header-deco {
    font-family: 'Orbitron';
    color: #00f2ff;
    border: 1px solid #00f2ff;
    padding: 2px 8px;
    font-size: 0.8rem;
    box-shadow: 0 0 10px rgba(0, 242, 255, 0.2);
}

.desc-box {
    background: rgba(255, 170, 0, 0.1);
    border-left: 3px solid #ffaa00;
    padding: 10px;
    color: #ffdca8;
}

.indicator-row { border-bottom: 1px dashed rgba(255,255,255,0.1); }
.indicator-code {
    background: #333; color: #fff;
    padding: 2px 6px; font-family: 'JetBrains Mono';
    font-size: 0.7rem; height: fit-content;
}

.evidence-btn {
    border-color: rgba(0, 242, 255, 0.5);
    color: #00f2ff;
}

/* === CONTROLS === */
.control-panel {
    background: rgba(0,0,0,0.3);
    border: 1px solid rgba(255,255,255,0.1);
    border-radius: 4px;
}

/* Score Buttons */
.score-grid {
    display: grid; grid-template-columns: repeat(4, 1fr); gap: 5px;
}
.score-btn {
    height: 40px;
    border: 1px solid #555;
    background: rgba(255,255,255,0.05);
    color: #888;
    font-family: 'Orbitron';
    cursor: pointer;
    transition: 0.2s;
    clip-path: polygon(10px 0, 100% 0, 100% 100%, 0 100%, 0 10px);
}
.score-btn:hover { border-color: #fff; color: #fff; }
.score-btn.active {
    background: rgba(0, 242, 255, 0.2);
    border-color: #00f2ff;
    color: #00f2ff;
    box-shadow: 0 0 10px rgba(0, 242, 255, 0.2);
}
.score-btn.selected {
    background: #00f2ff;
    color: #000;
    font-weight: bold;
}

/* Binary Buttons */
.binary-btn {
    flex: 1; padding: 10px; border: 1px solid #555; background: transparent; color: #777;
    font-family: 'Rajdhani'; font-weight: bold; cursor: pointer; transition: 0.3s;
}
.btn-yes:hover { border-color: #00ff88; color: #00ff88; }
.btn-yes.active { background: #00ff88; color: #000; border-color: #00ff88; box-shadow: 0 0 15px rgba(0, 255, 136, 0.3); }

.btn-no:hover { border-color: #ff0055; color: #ff0055; }
.btn-no.active { background: #ff0055; color: #fff; border-color: #ff0055; box-shadow: 0 0 15px rgba(255, 0, 85, 0.3); }

/* Input */
.sci-fi-input {
    width: 100%;
    background: transparent;
    border: none;
    border-bottom: 1px solid #555;
    color: #fff;
    padding: 8px 0;
    font-family: 'JetBrains Mono';
    font-size: 0.8rem;
    transition: 0.3s;
}
.sci-fi-input:focus {
    outline: none;
    border-bottom-color: #00f2ff;
    box-shadow: 0 5px 5px -5px rgba(0, 242, 255, 0.5);
}

/* === FOOTER === */
.sci-fi-footer {
    position: fixed; bottom: 0; left: 0; width: 100%;
    background: rgba(2, 5, 8, 0.9);
    border-top: 1px solid #00f2ff;
    backdrop-filter: blur(10px);
    z-index: 100;
    padding: 10px 0;
    box-shadow: 0 -5px 20px rgba(0, 242, 255, 0.1);
}

.execute-btn {
    width: 100%;
    padding: 12px;
    background: rgba(255,255,255,0.05);
    border: 1px solid #555;
    color: #777;
    font-family: 'Orbitron';
    letter-spacing: 2px;
    cursor: not-allowed;
    position: relative;
    overflow: hidden;
    transition: 0.3s;
}

.execute-btn.ready {
    background: #00f2ff;
    color: #000;
    border-color: #00f2ff;
    cursor: pointer;
    box-shadow: 0 0 20px rgba(0, 242, 255, 0.4);
    font-weight: 900;
}
.execute-btn.ready:hover {
    background: #fff;
    box-shadow: 0 0 30px rgba(0, 242, 255, 0.6);
}
</style>