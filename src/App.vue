<template>
  <v-app>
    <v-main>
      <v-container class="sim-root" fluid>
        <v-row class="mb-2" align="stretch">
          <v-col cols="12" lg="8">
            <v-card class="hero-card" elevation="0">
              <div class="hero-grid">
                <div>
                  <p class="hero-kicker">Planificador de procesos</p>
                  <h1 class="hero-title">Simulador paso a paso</h1>
                  <p class="hero-subtitle">
                    Estados del proceso, niveles de planificacion y ejecucion.
                  </p>
                </div>
                <div class="hero-metrics">
                  <div class="metric-pill">
                    <span>Reloj</span>
                    <strong>{{ clock }}</strong>
                  </div>
                  <div class="metric-pill">
                    <span>Pendientes</span>
                    <strong>{{ pendingCount }}</strong>
                  </div>
                  <div class="metric-pill">
                    <span>CPU</span>
                    <strong>{{ cpuUtilization.toFixed(1) }}%</strong>
                  </div>
                </div>
              </div>
            </v-card>
          </v-col>
          <v-col cols="12" lg="4">
            <v-card class="panel-card-text" elevation="0">
              <v-card-title class="panel-title">Control</v-card-title>
              <v-card-text >
                <v-select
                  v-model="selectedAlgorithm"
                  :items="algorithmOptions"
                  item-title="label"
                  item-value="value"
                  label="Algoritmo"
                  density="comfortable"
                  variant="outlined"
                />
                <v-text-field
                  v-model.number="rrQuantum"
                  :disabled="selectedAlgorithm !== 'RR'"
                  type="number"
                  min="1"
                  label="Quantum RR"
                  density="comfortable"
                  variant="outlined"
                />
                <v-slider
                  v-model="stepMs"
                  :min="250"
                  :max="1500"
                  :step="50"
                  color="#ff8c2b"
                  label="Velocidad"
                  thumb-label
                >
                  <template #append>
                    <span class="slider-value">{{ stepMs }} ms</span>
                  </template>
                </v-slider>

                <div class="control-row">
                  <v-btn color="#0f766e" variant="flat" prepend-icon="mdi-step-forward" @click="stepSimulation">
                    Paso
                  </v-btn>
                  <v-btn color="#7c5cff" variant="outlined" prepend-icon="mdi-database-plus" @click="loadDemoProcesses">
                    Probar datos
                  </v-btn>
                  <v-btn
                    :color="autoRunning ? '#9b174c' : '#334155'"
                    variant="flat"
                    :prepend-icon="autoRunning ? 'mdi-pause' : 'mdi-play'"
                    @click="toggleAuto"
                  >
                    {{ autoRunning ? 'Pausar' : 'Auto' }}
                  </v-btn>
                  <v-btn color="white" variant="outlined" prepend-icon="mdi-restart" @click="resetSimulation">
                    Reiniciar
                  </v-btn>
                </div>
              </v-card-text>
            </v-card>
          </v-col>
        </v-row>

        <v-row>
          <v-col cols="12" lg="8">
            <v-card class="panel-card" elevation="0">
              <v-card-title class="panel-title">Tablero de estados</v-card-title>
              <v-card-text>
                <div class="board-grid">
                  <div v-for="stateKey in Object.keys(stateMeta)" :key="stateKey" class="state-column">
                    <div class="state-header" :style="{ borderColor: stateMeta[stateKey].color }">
                      <span class="dot" :style="{ backgroundColor: stateMeta[stateKey].color }"></span>
                      <strong>{{ stateMeta[stateKey].title }}</strong>
                      <span>{{ groupedByState[stateKey].length }}</span>
                    </div>
                    <transition-group name="card-pop" tag="div" class="state-list">
                      <div
                        v-for="process in groupedByState[stateKey]"
                        :key="process.pid"
                        class="process-card"
                        :class="{
                          critical: process.critical,
                          running: process.state === 'running',
                        }"
                      >
                        <div class="process-head">
                          <strong>{{ process.name }}</strong>
                          <v-chip v-if="process.critical" color="#9b174c" size="x-small">Critico</v-chip>
                        </div>
                        <p>llegada: {{ process.arrival }}</p>
                        <p>restante: {{ process.remaining }} / {{ process.burst }}</p>
                        <p>espera: {{ process.waitTime }}</p>
                        <p v-if="process.state === 'blocked'">desbloquea en {{ process.blockedRemaining }}</p>
                      </div>
                    </transition-group>
                  </div>
                </div>
                <div v-if="!hasProcesses" class="empty-board">
                  <v-icon size="34" color="#94a3b8">mdi-database-off-outline</v-icon>
                  <p>No hay procesos cargados. Usa “Probar datos” o agrega uno manualmente.</p>
                </div>
              </v-card-text>
            </v-card>
          </v-col>

          <v-col cols="12" lg="4">
            <v-card class="panel-card" elevation="0">
              <v-card-title class="panel-title">Niveles de planificacion</v-card-title>
              <v-card-text>
                <v-list density="compact" lines="two">
                  <v-list-item prepend-icon="mdi-office-building-cog-outline" title="Largo plazo" subtitle="Nuevo -> Listo" />
                  <v-list-item prepend-icon="mdi-memory" title="Mediano plazo" subtitle="Bloqueado <-> Listo" />
                  <v-list-item prepend-icon="mdi-cpu-64-bit" title="Corto plazo" subtitle="Listo -> Ejecucion" />
                </v-list>
              </v-card-text>
            </v-card>

            <v-card class="panel-card-text mt-3" elevation="0">
              <v-card-title class="panel-title">Agregar proceso</v-card-title>
              <v-card-text>
                <v-text-field v-model.number="newArrival" type="number" min="0" label="Llegada" density="comfortable" variant="outlined" />
                <v-text-field v-model.number="newBurst" type="number" min="1" label="Rafaga CPU" density="comfortable" variant="outlined" />
                <v-text-field v-model.number="newBlockAt" type="number" min="0" label="Bloqueo en tick ejecutado (0 = no)" density="comfortable" variant="outlined" />
                <v-text-field v-model.number="newBlockDuration" type="number" min="1" label="Duracion bloqueo" density="comfortable" variant="outlined" />
                <v-checkbox v-model="newCritical" label="Marcar como critico" color="#9b174c" density="compact" />
                <v-btn color="#111827" block prepend-icon="mdi-plus" @click="addCustomProcess">
                  Agregar
                </v-btn>
              </v-card-text>
            </v-card>
          </v-col>
        </v-row>

        <v-row>
          <v-col cols="12" lg="7">
            <v-card class="panel-card" elevation="0">
              <v-card-title class="panel-title">Linea de tiempo (Gantt)</v-card-title>
              <v-card-text>
                <div class="gantt-wrap">
                  <div v-for="slice in ganttPreview" :key="slice.tick" class="gantt-cell" :class="{ idle: slice.pid === null }">
                    <span class="tick">t{{ slice.tick }}</span>
                    <strong>{{ slice.label }}</strong>
                  </div>
                </div>
              </v-card-text>
            </v-card>
          </v-col>

          <v-col cols="12" lg="5">
            <v-card class="panel-card" elevation="0">
              <v-card-title class="panel-title">Procesos criticos</v-card-title>
              <v-card-text>
                <v-table density="compact">
                  <thead>
                    <tr>
                      <th>Proceso</th>
                      <th>Estado</th>
                      <th>Espera</th>
                      <th>Respuesta</th>
                    </tr>
                  </thead>
                  <tbody>
                    <tr v-if="!criticalProcesses.length">
                      <td colspan="4" class="empty-critical">Todavía no hay procesos críticos cargados</td>
                    </tr>
                    <tr v-for="process in criticalProcesses" :key="`critical-${process.pid}`">
                      <td>{{ process.name }}</td>
                      <td>{{ stateMeta[process.state].title }}</td>
                      <td>{{ process.waitTime }}</td>
                      <td>{{ process.responseTime ?? '-' }}</td>
                    </tr>
                  </tbody>
                </v-table>

                <div class="stats-grid">
                  <div class="stat-box">
                    <span>Espera promedio</span>
                    <strong>{{ averageWait.toFixed(2) }}</strong>
                  </div>
                  <div class="stat-box">
                    <span>Retorno promedio</span>
                    <strong>{{ averageTurnaround.toFixed(2) }}</strong>
                  </div>
                </div>
              </v-card-text>
            </v-card>
          </v-col>
        </v-row>

        <v-row>
          <v-col cols="12">
            <v-card class="panel-card" elevation="0">
              <v-card-title class="panel-title">
                Bitacora de eventos
                <v-chip class="ml-2" size="small" color="#334155">{{ logEntries.length }}</v-chip>
                <v-chip v-if="simulationFinished" class="ml-2" size="small" color="#0f766e">Finalizado</v-chip>
              </v-card-title>
              <v-card-text>
                <transition-group name="log-slide" tag="div" class="log-list">
                  <div v-for="entry in logEntries.slice(0, 20)" :key="entry.id" class="log-entry">
                    <span class="log-tick">t{{ entry.tick }}</span>
                    <span class="log-level">{{ entry.level }}</span>
                    <span class="log-message">{{ entry.message }}</span>
                  </div>
                </transition-group>
              </v-card-text>
            </v-card>
          </v-col>
        </v-row>
      </v-container>
    </v-main>
  </v-app>
</template>
<script setup>
import { computed, onBeforeUnmount, ref, watch } from 'vue'

const algorithmOptions = [
  { label: 'FCFS (First Come, First Served)', value: 'FCFS' },
  { label: 'SJF (Shortest Job First)', value: 'SJF' },
  { label: 'Round Robin', value: 'RR' },
]

const selectedAlgorithm = ref('FCFS')
const rrQuantum = ref(2)
const stepMs = ref(700)
const autoRunning = ref(false)

const clock = ref(0)
const runningPid = ref(null)
const readyQueue = ref([])
const blockedQueue = ref([])
const gantt = ref([])
const logEntries = ref([])
const nextPid = ref(8)

const newArrival = ref(0)
const newBurst = ref(5)
const newCritical = ref(false)
const newBlockAt = ref(0)
const newBlockDuration = ref(2)

let autoTimer = null
let logId = 1

function createInitialProcesses() {
  return []
}

function createDemoProcesses() {
  return [
    //buildProcess({ pid: 1, name: 'P1', arrival: 0, burst: 6, ioPlan: [{ at: 3, duration: 2 }] }),
    //buildProcess({ pid: 2, name: 'P2', arrival: 1, burst: 4 }),
    //buildProcess({ pid: 3, name: 'P3', arrival: 2, burst: 9, critical: true, ioPlan: [{ at: 5, duration: 3 }] }),
    //buildProcess({ pid: 4, name: 'P4', arrival: 4, burst: 5 }),
    //buildProcess({ pid: 5, name: 'P5', arrival: 6, burst: 8, critical: true }),
    //buildProcess({ pid: 6, name: 'P6', arrival: 7, burst: 3 }),
    ///buildProcess({ pid: 7, name: 'P7', arrival: 9, burst: 7, ioPlan: [{ at: 4, duration: 2 }] }),
    buildProcess({ pid: 1, name: 'P1', arrival: 0, burst: 4 }),
    buildProcess({ pid: 2, name: 'P2', arrival: 1, burst: 5 }),
    buildProcess({ pid: 3, name: 'P3', arrival: 3, burst: 2 }),
    buildProcess({ pid: 4, name: 'P4', arrival: 4, burst: 3 }),
    
    
  ]
}

function buildProcess({ pid, name, arrival, burst, critical = false, ioPlan = [] }) {
  return {
    pid,
    name,
    arrival,
    burst,
    remaining: burst,
    executed: 0,
    waitTime: 0,
    responseTime: null,
    startTime: null,
    finishTime: null,
    state: 'new',
    enteredReadyAt: null,
    quantumUsed: 0,
    blockedRemaining: 0,
    critical: critical || burst >= 8,
    ioPlan: ioPlan.map((item) => ({ ...item, done: false })),
  }
}

const processes = ref(createInitialProcesses())

const hasProcesses = computed(() => processes.value.length > 0)

const stateMeta = {
  new: { title: 'Nuevo', color: '#7c5cff' },
  ready: { title: 'Listo', color: '#00a56a' },
  running: { title: 'Ejecucion', color: '#ff8c2b' },
  blocked: { title: 'Bloqueado', color: '#e2396a' },
  terminated: { title: 'Terminado', color: '#49535d' },
}

const groupedByState = computed(() => {
  const groups = {
    new: [],
    ready: [],
    running: [],
    blocked: [],
    terminated: [],
  }

  for (const process of processes.value) {
    groups[process.state].push(process)
  }

  groups.ready.sort((a, b) => readyQueue.value.indexOf(a.pid) - readyQueue.value.indexOf(b.pid))
  groups.blocked.sort((a, b) => blockedQueue.value.indexOf(a.pid) - blockedQueue.value.indexOf(b.pid))

  return groups
})

const pendingCount = computed(() => processes.value.filter((p) => p.state !== 'terminated').length)
const criticalProcesses = computed(() => processes.value.filter((p) => p.critical))
const completed = computed(() => processes.value.filter((p) => p.state === 'terminated'))

const averageWait = computed(() => {
  if (!completed.value.length) return 0
  const total = completed.value.reduce((sum, p) => sum + p.waitTime, 0)
  return total / completed.value.length
})

const averageTurnaround = computed(() => {
  if (!completed.value.length) return 0
  const total = completed.value.reduce((sum, p) => sum + (p.finishTime - p.arrival), 0)
  return total / completed.value.length
})

const cpuUtilization = computed(() => {
  if (!gantt.value.length) return 0
  const busy = gantt.value.filter((item) => item.pid !== null).length
  return (busy / gantt.value.length) * 100
})

const simulationFinished = computed(() => pendingCount.value === 0)

const ganttPreview = computed(() => gantt.value.slice(-32))

function processByPid(pid) {
  return processes.value.find((p) => p.pid === pid) || null
}

function syncNextPid() {
  nextPid.value = processes.value.length ? Math.max(...processes.value.map((process) => process.pid)) + 1 : 1
}

function addLog(message, level = 'corto plazo') {
  logEntries.value.unshift({
    id: logId,
    tick: clock.value,
    message,
    level,
  })
  logId += 1
}

function moveToReady(process, reason, plannerLevel) {
  process.state = 'ready'
  process.enteredReadyAt = clock.value
  process.quantumUsed = 0
  if (!readyQueue.value.includes(process.pid)) {
    readyQueue.value.push(process.pid)
  }
  addLog(`${process.name} pasa a LISTO (${reason})`, plannerLevel)
}

function admitNewProcesses() {
  for (const process of processes.value) {
    if (process.state === 'new' && process.arrival <= clock.value) {
      moveToReady(process, 'admitido por largo plazo', 'largo plazo')
    }
  }
}

function updateBlocked() {
  for (const pid of [...blockedQueue.value]) {
    const process = processByPid(pid)
    if (!process) continue

    process.blockedRemaining -= 1
    if (process.blockedRemaining <= 0) {
      blockedQueue.value = blockedQueue.value.filter((blockedPid) => blockedPid !== pid)
      moveToReady(process, 'retorna de E/S', 'mediano plazo')
    }
  }
}

function selectNextReadyPid() {
  if (!readyQueue.value.length) return null

  if (selectedAlgorithm.value === 'SJF') {
    const sorted = [...readyQueue.value].sort((a, b) => {
      const pa = processByPid(a)
      const pb = processByPid(b)
      if (!pa || !pb) return 0
      if (pa.remaining !== pb.remaining) return pa.remaining - pb.remaining
      if (pa.arrival !== pb.arrival) return pa.arrival - pb.arrival
      return pa.pid - pb.pid
    })
    return sorted[0]
  }

  return readyQueue.value[0]
}

function dispatchIfNeeded() {
  if (runningPid.value !== null) return

  const nextPidToRun = selectNextReadyPid()
  if (nextPidToRun === null) return

  readyQueue.value = readyQueue.value.filter((pid) => pid !== nextPidToRun)
  const process = processByPid(nextPidToRun)
  if (!process) return

  process.state = 'running'
  process.quantumUsed = 0
  if (process.startTime === null) {
    process.startTime = clock.value
    process.responseTime = clock.value - process.arrival
  }
  runningPid.value = nextPidToRun
  addLog(`${process.name} toma CPU`, 'corto plazo')
}

function addWaitingTime() {
  for (const pid of readyQueue.value) {
    const process = processByPid(pid)
    if (process) process.waitTime += 1
  }
}

function terminateProcess(process) {
  process.state = 'terminated'
  process.finishTime = clock.value + 1
  runningPid.value = null
  addLog(`${process.name} finaliza su ejecucion`, 'corto plazo')
}

function blockRunningProcess(process, ioEvent) {
  process.state = 'blocked'
  process.blockedRemaining = ioEvent.duration
  ioEvent.done = true
  runningPid.value = null
  blockedQueue.value.push(process.pid)
  addLog(`${process.name} se bloquea por E/S (${ioEvent.duration} ticks)`, 'mediano plazo')
}

function preemptRoundRobin(process) {
  process.state = 'ready'
  process.enteredReadyAt = clock.value
  process.quantumUsed = 0
  readyQueue.value.push(process.pid)
  runningPid.value = null
  addLog(`${process.name} agota quantum y vuelve a LISTO`, 'corto plazo')
}

function runCpuTick() {
  const running = processByPid(runningPid.value)
  if (!running) {
    gantt.value.push({ tick: clock.value, pid: null, label: 'IDLE' })
    addLog('CPU inactiva', 'corto plazo')
    return
  }

  running.remaining -= 1
  running.executed += 1
  running.quantumUsed += 1

  gantt.value.push({ tick: clock.value, pid: running.pid, label: running.name })

  if (running.remaining <= 0) {
    terminateProcess(running)
    return
  }

  const ioEvent = running.ioPlan.find((event) => !event.done && event.at === running.executed)
  if (ioEvent) {
    blockRunningProcess(running, ioEvent)
    return
  }

  if (selectedAlgorithm.value === 'RR' && running.quantumUsed >= rrQuantum.value) {
    preemptRoundRobin(running)
  }
}

function stepSimulation() {
  if (simulationFinished.value) {
    stopAuto()
    addLog('Simulacion finalizada: no hay procesos pendientes', 'resumen')
    return
  }

  admitNewProcesses()
  updateBlocked()
  dispatchIfNeeded()
  addWaitingTime()
  runCpuTick()
  clock.value += 1
}

function resetSimulation() {
  stopAuto()
  clock.value = 0
  runningPid.value = null
  readyQueue.value = []
  blockedQueue.value = []
  gantt.value = []
  logEntries.value = []
  logId = 1
  processes.value = createInitialProcesses()
  syncNextPid()
  addLog('Simulador reiniciado', 'resumen')
}

function loadDemoProcesses() {
  const demoProcesses = createDemoProcesses()
  processes.value = [...processes.value, ...demoProcesses]
  syncNextPid()
  addLog('Se cargaron los procesos de prueba', 'resumen')
}

function toggleAuto() {
  if (autoRunning.value) {
    stopAuto()
  } else {
    startAuto()
  }
}

function startAuto() {
  if (autoRunning.value) return
  autoRunning.value = true
  autoTimer = setInterval(stepSimulation, stepMs.value)
}

function stopAuto() {
  autoRunning.value = false
  if (autoTimer) {
    clearInterval(autoTimer)
    autoTimer = null
  }
}

function addCustomProcess() {
  const arrival = Number(newArrival.value)
  const burst = Number(newBurst.value)
  const blockAt = Number(newBlockAt.value)
  const blockDuration = Number(newBlockDuration.value)

  if (arrival < 0 || burst <= 0) {
    addLog('No se agrego proceso: llegada y rafaga deben ser validas', 'resumen')
    return
  }

  const ioPlan = []
  if (blockAt > 0 && blockAt < burst && blockDuration > 0) {
    ioPlan.push({ at: blockAt, duration: blockDuration })
  }

  const pid = nextPid.value
  nextPid.value += 1

  const process = buildProcess({
    pid,
    name: `P${pid}`,
    arrival,
    burst,
    critical: newCritical.value,
    ioPlan,
  })

  processes.value.push(process)
  syncNextPid()
  addLog(`Se agrega ${process.name} (llegada ${arrival}, rafaga ${burst})`, 'largo plazo')
}

watch(stepMs, () => {
  if (!autoRunning.value) return
  stopAuto()
  startAuto()
})

watch(selectedAlgorithm, () => {
  addLog(`Algoritmo cambiado a ${selectedAlgorithm.value}`, 'resumen')
})

onBeforeUnmount(() => {
  stopAuto()
})

resetSimulation()
</script>

<style scoped>
.sim-root {
  min-height: 100vh;
  background:
    radial-gradient(circle at 10% 10%, rgba(83, 192, 69, 0.2), transparent 32%),
    radial-gradient(circle at 90% 12%, rgba(3, 26, 11, 0.2), transparent 32%),
    linear-gradient(180deg, #f4f6f8 0%, #eceff3 100%);
  padding: 24px;
}

.hero-card {
  border-radius: 20px;
  border: 1px solid #dadde6;
  background: linear-gradient(130deg, #0f172a 0%, #1e293b 45%, #0b172d 100%);
  color: #f8fafc;
  padding: 22px;
}

.hero-grid {
  display: flex;
  justify-content: space-between;
  gap: 20px;
  flex-wrap: wrap;
}

.hero-kicker {
  letter-spacing: 0.14em;
  text-transform: uppercase;
  font-size: 12px;
  margin-bottom: 6px;
  color: #f8b85a;
}

.hero-title {
  font-family: 'Bahnschrift', 'Trebuchet MS', 'Segoe UI', sans-serif;
  font-size: clamp(28px, 3vw, 40px);
  line-height: 1.05;
  margin: 0;
}

.hero-subtitle {
  margin-top: 12px;
  max-width: 70ch;
  color: #c9d6ea;
}

.hero-metrics {
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
}

.metric-pill {
  display: flex;
  flex-direction: column;
  min-width: 120px;
  border: 1px solid rgba(241, 245, 249, 0.2);
  border-radius: 14px;
  padding: 10px;
  background: rgba(15, 23, 42, 0.55);
}

.metric-pill span {
  font-size: 12px;
  color: #9fb2cf;
}

.metric-pill strong {
  font-size: 24px;
  line-height: 1;
}

.panel-card {
  border-radius: 18px;
  border: 1px solid #d4dbe7;
  background: rgba(255, 255, 255, 0.85);
  backdrop-filter: blur(8px);
}
.panel-card-text {
  border-radius: 18px;
  border: 1px solid #d4dbe7;
   background: linear-gradient(130deg, #0f172a 0%, #1e293b 45%, #0b172d 100%);
  backdrop-filter: blur(12px);
}

.panel-title {
  font-family: 'Bahnschrift', 'Trebuchet MS', 'Segoe UI', sans-serif;
  font-weight: 700;
  color: #0f172a;
}

.slider-value {
  min-width: 64px;
  font-size: 12px;
  color: #334155;
}

.control-row {
  display: flex;
  gap: 8px;
  flex-wrap: wrap;
}

.board-grid {
  display: grid;
  grid-template-columns: repeat(5, minmax(140px, 1fr));
  gap: 12px;
}

.state-column {
  border: 1px solid #e2e8f0;
  border-radius: 14px;
  padding: 10px;
  background: #fbfcff;
  color: #334155;
}

.state-header {
  border-bottom: 3px solid;
  display: grid;
  grid-template-columns: auto 1fr auto;
  align-items: center;
  gap: 6px;
  margin-bottom: 10px;
  padding-bottom: 6px;
  font-size: 13px;
}

.dot {
  width: 9px;
  height: 9px;
  border-radius: 999px;
}

.state-list {
  display: flex;
  flex-direction: column;
  gap: 8px;
  min-height: 88px;
}

.empty-board {
  margin-top: 16px;
  border: 1px dashed #cbd5e1;
  border-radius: 14px;
  background: rgba(248, 250, 252, 0.8);
  padding: 18px;
  text-align: center;
  color: #64748b;
}

.empty-board p {
  margin: 8px 0 0;
  font-size: 14px;
}

.process-card {
  border-radius: 12px;
  padding: 10px;
  border: 1px solid #dbe3f1;
  background: linear-gradient(180deg, #ffffff 0%, #f8fafd 100%);
  font-size: 12px;
  color: #334155;
}

.process-card p {
  margin: 2px 0;
}

.process-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 5px;
}

.process-card.critical {
  border-color: #fca5c5;
  box-shadow: inset 0 0 0 1px rgba(219, 39, 119, 0.2);
}

.process-card.running {
  animation: pulse-run 1s ease-in-out infinite;
}

.empty-critical {
  text-align: center;
  color: #64748b;
  padding: 16px 8px !important;
  font-style: italic;
}

@keyframes pulse-run {
  0% {
    transform: scale(1);
    box-shadow: 0 0 0 0 rgba(245, 158, 11, 0.35);
  }
  70% {
    transform: scale(1.01);
    box-shadow: 0 0 0 9px rgba(245, 158, 11, 0);
  }
  100% {
    transform: scale(1);
    box-shadow: 0 0 0 0 rgba(245, 158, 11, 0);
  }
}

.gantt-wrap {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(66px, 1fr));
  gap: 8px;
}

.gantt-cell {
  border-radius: 10px;
  padding: 7px;
  border: 1px solid #d7deea;
  background: #f8fbff;
  text-align: center;
}

.gantt-cell.idle {
  background: #f1f5f9;
  color: #64748b;
}

.gantt-cell .tick {
  display: block;
  font-size: 10px;
  color: #64748b;
}

.stats-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 8px;
  margin-top: 12px;
}

.stat-box {
  border: 1px solid #e2e8f0;
  border-radius: 10px;
  padding: 8px;
  background: #f8fbff;
}

.stat-box span {
  display: block;
  font-size: 12px;
  color: #64748b;
}

.stat-box strong {
  font-size: 20px;
}

.log-list {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.log-entry {
  border: 1px solid #e2e8f0;
  border-left: 4px solid #334155;
  border-radius: 10px;
  padding: 8px 10px;
  display: grid;
  grid-template-columns: 46px 102px 1fr;
  gap: 8px;
  align-items: center;
  background: #ffffff;
}

.log-tick {
  font-size: 11px;
  color: #475569;
}

.log-level {
  font-size: 11px;
  text-transform: uppercase;
  letter-spacing: 0.06em;
  color: #0f766e;
}

.log-message {
  color: #0f172a;
}

.card-pop-enter-active,
.card-pop-leave-active,
.log-slide-enter-active,
.log-slide-leave-active {
  transition: all 0.28s ease;
}

.card-pop-enter-from,
.card-pop-leave-to,
.log-slide-enter-from,
.log-slide-leave-to {
  opacity: 0;
  transform: translateY(12px);
}

@media (max-width: 1300px) {
  .board-grid {
    grid-template-columns: repeat(3, minmax(140px, 1fr));
  }
}

@media (max-width: 880px) {
  .sim-root {
    padding: 12px;
  }

  .board-grid {
    grid-template-columns: repeat(2, minmax(130px, 1fr));
  }

  .stats-grid {
    grid-template-columns: 1fr;
  }

  .log-entry {
    grid-template-columns: 1fr;
    gap: 2px;
  }
}

@media (max-width: 560px) {
  .board-grid {
    grid-template-columns: 1fr;
  }

  .hero-metrics {
    width: 100%;
  }

  .metric-pill {
    flex: 1;
  }
}
</style>


