<template>
  <div id="app" class="app-container">

    <!-- Header -->
    <header class="app-header">
      <h3 class="gradient-title">Mein-Persönliches-Dashboard</h3>
    </header>

    <!-- KPI HEADER -->
    <DashboardHeader
      :name="student.name"
      :studyHours="weeklyHours"
      :gpa="avgGrade"
      :totalCP="totalECTS"
    />

    <!-- GRID – alle Cards -->
    <div class="layout-grid">

      <!-- MODULE + FORMULAR -->
      <div class="card">
        <header class="card-header"><h3>📋 Module & Noten</h3></header>

        <GradeForm
          :initial="modules"
          @save="onSaveModule"
        />

        <GradesTable
          :grades="modules"
          @delete="onDeleteModule"
        />
      </div>

      <!-- Liniendiagramm -->
      <div class="card">
        <header class="card-header"><h3>📈 Notenentwicklung</h3></header>
        <LineChart
          :labels="moduleLabelsForLine"
          :values="moduleGradesForLine"
          label="Noten"
        />
      </div>

      <!-- Donut – CP Fortschritt -->
      <div class="card">
        <header class="card-header"><h3>🎯 Fortschritt</h3></header>
        <DonutChart :current="totalECTS" :goal="140" />
      </div>

      <!-- Bubble Chart -->
      <div class="card">
        <header class="card-header"><h3>Bubble🎀</h3></header>
        <BubbleChart :data="workloadData" />
      </div>

      <!-- Lernkalender -->
      <div class="card">
        <header class="card-header"><h3>⏱ Lernstunden</h3></header>
        <Lernkalender :data="heatmapData" @update="onHeatmapUpdate" />
      </div>

      <!-- Wochen-Balkendiagramm -->
      <div class="card">
        <header class="card-header"><h3>📅 Lernstunden (Woche)</h3></header>
        <BarChart
          :labels="currentWeekLabels"
          :values="currentWeekValues"
        />
      </div>

      <!-- SKILLS -->
      <div class="card">
        <header class="card-header">
          <h3>🎯 Skills</h3>
          <small class="card-subtitle">Wähle einen Skill und passe dein Level an</small>
        </header>

        <div class="skills-card">

          <!-- RadarChart -->
          <div class="skills-chart-big">
            <RadarChart :labels="skillLabels" :values="skillValues" />
          </div>

          <!-- Settings -->
          <div class="skills-settings-card" v-if="activeSkill">

            <h4 class="skills-settings-title">🎛 Skill-Einstellungen</h4>

            <!-- Skill-Auswahl -->
            <div class="settings-row">
              <label>Skill auswählen</label>
              <select v-model.number="selectedSkillIndex" class="settings-select">
                <option
                  v-for="(s, i) in skills"
                  :key="i"
                  :value="i"
                  >{{ s.skill }}</option>
              </select>
            </div>

            <!-- Slider -->
            <div class="settings-row slider-row">
              <span class="skill-name">{{ activeSkill.skill }}</span>

              <input
                type="range"
                min="0"
                max="10"
                v-model.number="skills[selectedSkillIndex].level"
                @change="onSkillsUpdated"
              />

              <span class="skill-value">{{ activeSkill.level }}/10</span>
            </div>

            <!-- Skill löschen -->
            <div class="settings-row">
              <button
                class="btn-outline"
                @click="deleteCurrentSkill"
                :disabled="skills.length <= 1"
              >Skill löschen 🗑️</button>
            </div>

            <!-- Skill hinzufügen -->
            <div class="settings-row add-row">
              <label>Neuen Skill hinzufügen</label>
              <div class="add-skill-fields">
                <input type="text" v-model="newSkillName" placeholder="z. B. Präsentation" />
                <input type="number" min="0" max="10" v-model.number="newSkillLevel" />
                <button class="btn-primary" @click="addSkill">Hinzufügen ✨</button>
              </div>
            </div>

          </div>
        </div>
      </div>

    </div>

    <!-- Toast -->
    <transition name="fade">
      <div v-if="toast" class="toast">{{ toast }}</div>
    </transition>

  </div>
</template>

<script>
import baseData from './data/mockData.json'

import DashboardHeader from './components/DashboardHeader.vue'
import LineChart from './components/LineChart.vue'
import BarChart from './components/BarChart.vue'
import BubbleChart from './components/BubbleChart.vue'
import RadarChart from './components/RadarChart.vue'
import DonutChart from './components/DonutChart.vue'
import Lernkalender from './components/Lernkalender.vue'
import GradesTable from './components/GradesTable.vue'
import GradeForm from './components/GradeForm.vue'

const LOCAL_KEY = 'wi-kawaii-final-v1'

export default {
  components: {
    DashboardHeader,
    LineChart,
    BarChart,
    BubbleChart,
    RadarChart,
    DonutChart,
    Lernkalender,
    GradesTable,
    GradeForm
  },

  data() {
    return {
      student: baseData.student,
      skills: baseData.skills,
      modules: baseData.modules ? JSON.parse(JSON.stringify(baseData.modules)) : [],
      heatmapData: Array.from({ length: 30 }).map(() => 0),

      // Skill-States
      selectedSkillIndex: 0,
      newSkillName: '',
      newSkillLevel: 2,

      toast: ''
    }
  },

  mounted() {
    const saved = localStorage.getItem(LOCAL_KEY)
    if (!saved) return

    try {
      const p = JSON.parse(saved)
      if (p.modules) this.modules = p.modules
      if (p.weeklyStudyHours) this.weeklyStudyHours = p.weeklyStudyHours
      if (p.skills) this.skills = p.skills
      if (p.heatmapData) this.heatmapData = p.heatmapData
      if (p.student) this.student = p.student
    } catch (err) {
      console.warn('LocalStorage Fehler:', err)
    }
  },

  methods: {
    showToast(msg) {
      this.toast = msg
      setTimeout(() => (this.toast = ''), 1600)
    },

    persist() {
      localStorage.setItem(
        LOCAL_KEY,
        JSON.stringify({
          student: this.student,
          modules: this.modules,
          skills: this.skills,
          heatmapData: this.heatmapData
        })
      )
    },

    // MODULE
    onSaveModule(module) {
      if (!module.id) {
        module.id = Date.now()
        this.modules.push(module)
      } else {
        const i = this.modules.findIndex(m => m.id === module.id)
        if (i !== -1) this.modules.splice(i, 1, module)
      }
      this.persist()
      this.showToast('Gespeichert ✔️')
    },

    onDeleteModule(id) {
      this.modules = this.modules.filter(m => m.id !== id)
      this.persist()
      this.showToast('Modul gelöscht 🗑️')
    },

    

    // Lernkalender
    onHeatmapUpdate(data) {
      this.heatmapData = data
      this.persist()
    },

    // Skills
    onSkillsUpdated() {
      this.persist()
      this.showToast('Skills aktualisiert ✨')
    },

    addSkill() {
      const name = (this.newSkillName || '').trim()

      if (!name) return this.showToast('Skill-Name fehlt 🙈')
      if (this.skills.some(s => s.skill.toLowerCase() === name.toLowerCase()))
        return this.showToast('Skill existiert schon!')

      const level = Math.min(10, Math.max(0, this.newSkillLevel || 0))
      this.skills.push({ skill: name, level })
      this.selectedSkillIndex = this.skills.length - 1
      this.newSkillName = ''
      this.newSkillLevel = 5
      this.persist()
      this.showToast('Skill hinzugefügt ✨')
    },

    deleteCurrentSkill() {
      if (this.skills.length <= 1)
        return this.showToast('Mindestens 1 Skill muss bleiben 🙃')

      this.skills.splice(this.selectedSkillIndex, 1)
      if (this.selectedSkillIndex >= this.skills.length) {
        this.selectedSkillIndex = this.skills.length - 1
      }
      this.persist()
    }
  },

  computed: {
    currentWeekLabels() {
      return ['Mo', 'Di', 'Mi', 'Do', 'Fr', 'Sa', 'So']
    },

    currentWeekValues() {
      const result = [0, 0, 0, 0, 0, 0, 0]
      const now = new Date()

      const day = now.getDate()
      const month = now.getMonth()
      const year = now.getFullYear()
      const jsDay = now.getDay()
      const weekdayIndex = (jsDay + 6) % 7
      const monday = day - weekdayIndex
      const daysInMonth = new Date(year, month + 1, 0).getDate()

      for (let i = 0; i < 7; i++) {
        const d = monday + i
        result[i] = (d >= 1 && d <= daysInMonth) ? (this.heatmapData[d - 1] || 0) : 0
      }

      return result
    },

    weeklyHours() {
      return this.currentWeekValues.reduce((a, b) => a + b, 0)
    },

    totalECTS() {
      return this.modules.reduce((s, m) => s + (Number(m.ects) || 0), 0)
    },

    moduleLabelsForLine() {
      return this.modules.filter(m => m.grade != null).map(m => m.module)
    },

    moduleGradesForLine() {
      const arr = this.modules.filter(m => m.grade != null).map(m => Number(m.grade))
      return arr.length ? arr : [0]
    },

    workloadData() {
      return this.modules.map(m => ({
        x: Number(m.semester) || 0,
        y: Number(m.grade) || 0,
        r: Math.max(5, (Number(m.ects) || 0) * 2),
        label: m.module
      }))
    },

    skillLabels() {
      return this.skills.map(s => s.skill)
    },

    skillValues() {
      return this.skills.map(s => s.level)
    },

    activeSkill() {
      return this.skills[this.selectedSkillIndex] || null
    },

    avgGrade() {
      const arr = this.moduleGradesForLine
      if (!arr.length) return '–'
      return (arr.reduce((a, b) => a + b, 0) / arr.length).toFixed(2)
    }
  }
}
</script>

<style scoped>
/* ----------- Dein Style bleibt unverändert ----------- */

.app-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.card-header {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 4px;
}

.card-subtitle {
  font-size: 12px;
  color: #8c6f88;
}

.layout-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 22px;
  width: 100%;
  margin-top: 20px;
}

@media (max-width: 960px) {
  .layout-grid {
    grid-template-columns: 1fr;
  }
}

.skills-card {
  margin-top: 14px;
  display: flex;
  flex-direction: column;
  gap: 14px;
}

.skills-chart-big {
  min-height: 360px;
}

.skills-settings-card {
  background: #ffffffcc;
  border-radius: 18px;
  padding: 18px 20px;
  border: 1px solid rgba(255, 127, 170, 0.15);
  box-shadow: 0 4px 14px rgba(255, 127, 170, 0.12);
  display: flex;
  flex-direction: column;
  gap: 16px;
  margin-top: 12px;
  backdrop-filter: blur(8px);
}

.settings-row {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.settings-select {
  padding: 8px 12px;
  border-radius: 10px;
  border: 1px solid rgba(0, 0, 0, 0.08);
  font-size: 14px;
  background: white;
}

.slider-row {
  display: grid;
  grid-template-columns: 1fr 2.5fr auto;
  align-items: center;
  gap: 12px;
}

.add-skill-fields {
  display: grid;
  grid-template-columns: minmax(0, 2fr) auto auto;
  gap: 8px;
}

.btn-outline {
  padding: 6px 10px;
  border-radius: 999px;
  border: 1px solid rgba(0, 0, 0, 0.12);
}

.btn-primary {
  padding: 6px 10px;
  border-radius: 999px;
  background: linear-gradient(135deg, #ff7faa, #ff9bc3);
  color: white;
  font-size: 12px;
}

.toast {
  position: fixed;
  bottom: 18px;
  right: 18px;
  background: linear-gradient(90deg, #ff7faa, #ff9bc3);
  color: #fff;
  padding: 10px 14px;
  border-radius: 12px;
}
</style>
