<template>
    <div v-if="pending" class="loading-overlay">
        <div class="radar"></div>
        <div class="loading-text">DECRYPTING MISSION DATA...</div>
    </div>

    <v-container v-else class="mission-container pb-12">
        
        <div class="control-panel-header mb-8">
            <div class="header-glitch-line"></div>
            <v-row align="center">
                <v-col cols="auto">
                    <div class="avatar-frame">
                        <v-avatar size="70" class="inner-avatar">
                            <span class="text-h4 font-weight-bold cyan--text">
                                {{ assignmentInfo.evaluatee?.charAt(0) }}
                            </span>
                        </v-avatar>
                        <div class="rotating-ring"></div>
                    </div>
                </v-col>
                <v-col>
                    <div class="protocol-label">EVALUATION PROTOCOL v2.0</div>
                    <h1 class="target-name">{{ assignmentInfo.evaluatee }}</h1>
                    <div class="target-info">
                        UNIT: {{ assignmentInfo.department }} // SEC: {{ assignmentInfo.position }}
                    </div>
                </v-col>
                <v-col cols="12" md="3" class="text-right">
                    <div class="sync-status">SYSTEM SYNC: {{ progress }}%</div>
                    <div class="progress-bar-container">
                        <div class="progress-fill" :style="{ width: progress + '%' }"></div>
                    </div>
                </v-col>
            </v-row>
        </div>

        <v-expansion-panels v-model="openPanels" multiple class="cyber-panels">
            <v-expansion-panel v-for="topic in evaluationForm" :key="topic.id" class="topic-node mb-6">
                <v-expansion-panel-title class="node-title">
                    <span class="topic-code">{{ topic.code }}</span>
                    <span class="topic-text ml-4">{{ topic.title }}</span>
                </v-expansion-panel-title>

                <v-expansion-panel-text class="node-content pt-4" eager>
                    <div v-for="(item, idx) in topic.indicators" :key="item.id" class="indicator-box pa-5 mb-4">
                        <v-row>
                            <v-col cols="12" md="7">
                                <div class="d-flex align-start">
                                    <div class="indicator-badge mr-4">{{ item.code }}</div>
                                    <div>
                                        <div class="text-h6 cyan--text mb-1">{{ item.name }}</div>
                                        <div class="text-body-2 text-grey-lighten-1">{{ item.desc }}</div>
                                        
                                        <div class="mt-4">
                                            <v-btn v-if="item.files?.length" 
                                                class="evidence-btn" 
                                                variant="outlined"
                                                @click="openEvidence(item)">
                                                <v-icon left size="small">mdi-database-import</v-icon>
                                                FETCH EVIDENCE ({{ item.files.length }})
                                            </v-btn>
                                            <span v-else class="no-data-tag">NO ATTACHED DATA</span>
                                        </div>
                                    </div>
                                </div>
                            </v-col>

                            <v-col cols="12" md="5">
                                <div class="input-console pa-4">
                                    <div v-if="item.type === 'score_1_4'">
                                        <div class="d-flex justify-space-between mb-2">
                                            <span class="label-tiny">QUALITY RANK</span>
                                            <span class="score-display">{{ item.score || 0 }}</span>
                                        </div>
                                        <v-slider v-model="item.score" :min="1" :max="4" :step="1" 
                                            hide-details color="#00f2ff" track-color="rgba(255,255,255,0.1)"
                                            show-ticks="always" tick-size="4">
                                        </v-slider>
                                    </div>

                                    <div v-else-if="item.type === 'yes_no'">
                                        <span class="label-tiny d-block mb-2">VALIDATION</span>
                                        <v-btn-toggle v-model="item.yes_no_val" mandatory class="cyber-toggle">
                                            <v-btn :value="1" color="#00ffaa" class="flex-grow-1">PASS</v-btn>
                                            <v-btn :value="0" color="#555" class="flex-grow-1">FAIL</v-btn>
                                        </v-btn-toggle>
                                    </div>

                                    <v-text-field v-model="item.note" 
                                        label="OFFICER COMMENTS" 
                                        variant="underlined" color="#00f2ff"
                                        class="mt-4 comment-field" hide-details>
                                    </v-text-field>
                                </div>
                            </v-col>
                        </v-row>
                    </div>
                </v-expansion-panel-text>
            </v-expansion-panel>
        </v-expansion-panels>

        <v-footer app class="terminal-footer pa-4">
            <div class="footer-bg"></div>
            <v-spacer></v-spacer>
            <v-btn class="save-btn" @click="submitEvaluation">
                <v-icon left>mdi-upload-network</v-icon>
                EXECUTE DATA UPLOAD [{{ progress }}%]
            </v-btn>
        </v-footer>

        <v-dialog v-model="evidenceDialog" max-width="900" scrollable>
             <v-card v-if="currentIndicator" class="recon-frame rounded-lg">
                <v-toolbar density="compact" color="#00f2ff" class="border-b">
                    <v-toolbar-title class="text-subtitle-1 font-weight-bold text-black">
                        <span class="mr-2">DATA_ID: {{ currentIndicator.code }}</span> // EVIDENCE LOG
                    </v-toolbar-title>
                    <v-spacer></v-spacer>
                    <v-btn v-if="currentFile" :href="currentFile.url" target="_blank" variant="text" color="black" prepend-icon="mdi-download" class="mr-2">DOWNLOAD</v-btn>
                    <v-btn icon="mdi-close" variant="text" color="black" @click="evidenceDialog = false"></v-btn>
                </v-toolbar>

                <v-card-text class="bg-grey-darken-4 pa-4" style="min-height: 400px;">
                    <v-row>
                        <v-col cols="12" md="4">
                            <div class="text-caption font-weight-bold mb-2 ml-1 text-cyan">FILE MANIFEST ({{ currentIndicator.files.length }})</div>
                            <v-list density="compact" rounded="lg" elevation="1" bg-color="rgba(255,255,255,0.05)">
                                <v-list-item v-for="(file, i) in currentIndicator.files" :key="i" 
                                    :title="file.name"
                                    :prepend-icon="file.type === 'pdf' ? 'mdi-file-pdf-box' : 'mdi-image'" 
                                    :value="file" color="#00f2ff" rounded="lg" class="mb-1 text-white"
                                    @click="currentFile = file">
                                </v-list-item>
                            </v-list>
                        </v-col>

                        <v-col cols="12" md="8" class="bg-black pa-0 d-flex align-center justify-center border-dashed">
                            <div v-if="!currentFile" class="text-grey text-center">
                                <v-icon size="64" color="grey-darken-2">mdi-eye-off-outline</v-icon>
                                <div class="mt-2 text-overline">SELECT FILE TO INITIALIZE PREVIEW</div>
                            </div>
                            <v-img v-else-if="currentFile.type === 'image'" :src="currentFile.url" max-height="100%" contain></v-img>
                            <iframe v-else-if="currentFile.type === 'pdf'" :src="currentFile.url" width="100%" height="100%" style="border: none;"></iframe>
                             <div v-else class="text-center text-white">
                                <v-icon size="64">mdi-file-question</v-icon>
                                <div>UNSUPPORTED FORMAT</div>
                            </div>
                        </v-col>
                    </v-row>
                </v-card-text>
            </v-card>
        </v-dialog>

    </v-container>
</template>

<script setup>
import { ref, computed } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { useAuthStore } from '~/stores/auth'

const route = useRoute()
const router = useRouter()
const config = useRuntimeConfig()
const authStore = useAuthStore()

const assignmentId = route.query.id 
const evidenceDialog = ref(false)
const currentIndicator = ref(null)
const currentFile = ref(null)

const openPanels = ref([]) 

const { data: apiResponse, pending, refresh } = await useFetch(
    `${config.public.apiBase}/api/evaluator/assessments/${assignmentId}`, 
    { headers: { Authorization: `Bearer ${authStore.token}` } }
)

const assignmentInfo = computed(() => apiResponse.value?.assignment_info || {})
const evaluationForm = computed(() => apiResponse.value?.form_data || [])

const progress = computed(() => {
    if (!evaluationForm.value.length) return 0
    let total = 0, filled = 0
    evaluationForm.value.forEach(t => t.indicators.forEach(i => {
        total++
        if ((i.type === 'score_1_4' && i.score) || (i.type === 'yes_no'&& i.yes_no_val !== null)) filled++
    }))
    return total === 0 ? 0 : Math.round((filled / total) * 100)
})

const openEvidence = (indicator) => {
  currentIndicator.value = indicator
  currentFile.value = null
  evidenceDialog.value = true
}

const submitEvaluation = async () => {
    try {
        const results = []
        evaluationForm.value.forEach(topic => {
            topic.indicators.forEach(item => {
                if (item.score || item.yes_no_val !== null || item.note) {
                    results.push({
                        indicator_id: item.id,
                        score: item.score,
                        value_yes_no: item.yes_no_val,
                        notes: item.note
                    })
                }
            })
        })

        const payload = {
            assignment_id: assignmentId,
            results: results,
            status: progress.value === 100 ? 'completed' : 'in_progress'
        }

        await $fetch(`${config.public.apiBase}/api/evaluator/submit`, {
            method: 'POST',
            headers: { Authorization: `Bearer ${authStore.token}` },
            body: payload
        })

        alert('บันทึกข้อมูลเรียบร้อย!')
        router.push('/assess-hybrid') 
    } catch (err) {
        console.error(err)
        alert('เกิดข้อผิดพลาด: ' + (err.data?.message || err.message))
    }
}
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700&family=JetBrains+Mono&display=swap');

.mission-container {
    background: #01080e;
    min-height: 100vh;
    font-family: 'JetBrains Mono', monospace;
    color: #e0f7fa;
}

/* Header Style */
.control-panel-header {
    background: rgba(0, 242, 255, 0.05);
    border: 1px solid rgba(0, 242, 255, 0.2);
    padding: 25px;
    position: relative;
    clip-path: polygon(0 0, 100% 0, 100% 70%, 98% 100%, 0 100%);
}

.header-glitch-line {
    position: absolute; top: 0; left: 0; width: 40px; height: 3px;
    background: #00f2ff; box-shadow: 0 0 10px #00f2ff;
}

.target-name {
    font-family: 'Orbitron', sans-serif;
    text-transform: uppercase;
    letter-spacing: 3px;
    color: #fff;
    text-shadow: 0 0 10px rgba(0, 242, 255, 0.5);
}

.protocol-label { font-size: 10px; color: #00f2ff; opacity: 0.7; }
.target-info { font-size: 12px; color: #7a8d9e; }

/* Progress Bar */
.progress-bar-container {
    width: 100%; height: 6px; background: rgba(255,255,255,0.1);
    border-radius: 10px; overflow: hidden; margin-top: 8px;
}
.progress-fill {
    height: 100%; background: linear-gradient(90deg, #0066ff, #00f2ff);
    box-shadow: 0 0 10px #00f2ff; transition: width 0.5s ease;
}

/* Panel Nodes */
.topic-node {
    background: rgba(255,255,255,0.02) !important;
    border: 1px solid rgba(0, 242, 255, 0.1) !important;
}

.node-title {
    background: rgba(0, 242, 255, 0.05) !important;
    font-family: 'Orbitron';
    color: #00f2ff !important;
}

.topic-code {
    background: #00f2ff; color: #000; padding: 2px 8px; font-weight: bold;
}

.indicator-box {
    background: rgba(0,0,0,0.3);
    border-radius: 4px;
    border-left: 2px solid rgba(0, 242, 255, 0.3);
}

.indicator-badge {
    background: rgba(0, 242, 255, 0.1);
    border: 1px solid #00f2ff;
    padding: 2px 6px; font-size: 10px; color: #00f2ff;
}

/* Input Console */
.input-console {
    background: rgba(0,0,0,0.5);
    border: 1px solid rgba(255,255,255,0.05);
    border-radius: 8px;
}

.label-tiny { font-size: 9px; color: #7a8d9e; letter-spacing: 1px; }
.score-display { font-family: 'Orbitron'; color: #00f2ff; font-weight: bold; }

/* Toggle */
.cyber-toggle {
    width: 100%; height: 36px !important;
    background: transparent !important;
    border: 1px solid rgba(255,255,255,0.1) !important;
}

/* Footer */
.terminal-footer {
    background: #01080e !important;
    border-top: 1px solid rgba(0, 242, 255, 0.3);
}

.save-btn {
    background: #00f2ff !important;
    color: #000 !important;
    font-family: 'Orbitron';
    font-weight: bold;
    letter-spacing: 1px;
}

/* Evidence Dialog */
.recon-frame {
    border: 1px solid #00f2ff;
}
.no-data-tag {
    font-size: 10px; color: #555; border: 1px dashed #555; padding: 4px 8px;
}
.evidence-btn {
    color: #00f2ff !important; border-color: #00f2ff !important;
    font-size: 11px !important; letter-spacing: 1px;
}

/* Loading Radar */
.loading-overlay {
    position: fixed; inset: 0; background: #01080e;
    display: flex; flex-direction: column; justify-content: center; align-items: center;
    z-index: 9999;
}
.radar {
    width: 80px; height: 80px; border-radius: 50%;
    border: 2px solid rgba(0, 242, 255, 0.2);
    border-top: 2px solid #00f2ff;
    animation: spin 1s linear infinite;
}
@keyframes spin { to { transform: rotate(360deg); } }
.loading-text { margin-top: 20px; color: #00f2ff; font-family: 'Orbitron'; letter-spacing: 4px; font-size: 12px; }

.cyan--text { color: #00f2ff !important; }
</style>