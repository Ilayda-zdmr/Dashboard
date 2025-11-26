<template>
  <div class="welcome-card fade-in">
    <h2>{{ moodEmoji }} Hey {{ name }} 👋</h2>
    <p class="msg">{{ message }}</p>

    <!-- KPI CARDS -->
    <div class="kpi-row">
      <div class="kpi-card">
        <div class="kpi-icon">📚</div>
        <div class="kpi-value">{{ totalCP }}</div>
        <div class="kpi-label">ECTS</div>
      </div>

      <div class="kpi-card">
        <div class="kpi-icon">⭐</div>
        <div class="kpi-value">{{ gpa }}</div>
        <div class="kpi-label">Durchschnitt</div>
      </div>

      <div class="kpi-card">
        <div class="kpi-icon">⏱</div>
        <div class="kpi-value">{{ studyHours }} h</div>
        <div class="kpi-label">pro Woche</div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  props: {
    name: { type: String, default: 'Student' },
    studyHours: { type: Number, default: 0 },
    gpa: { type: [Number, String], default: '–' },
    totalCP: { type: Number, default: 0 }
  },

  computed: {
    moodEmoji() {
      const minutes = Number(this.studyHours || 0) * 60
      if (minutes >= 180) return '👑'
      if (minutes >= 90) return '🔥'
      if (minutes >= 30) return '🌸'
      return '🐣'
    },
    message() {
      const h = Number(this.studyHours || 0)
      if (h >= 3) return 'Mega starke Woche! Du powerst richtig durch 💪'
      if (h >= 1.5) return 'Gute Leistung – du bist voll im Flow ✨'
      if (h >= 0.5) return 'Ein bisschen geht noch – du schaffst das!'
      return 'Zeit, wieder reinzukommen!'
    }
  }
}
</script>
<style scoped>
.welcome-card {
  background: var(--card-bg, #fff);
  padding: 26px;
  border-radius: 22px;
  margin-bottom: 22px;
  background: linear-gradient(145deg, #ffffff, #f2f4ff);
  box-shadow:
    0 6px 18px rgba(0,0,0,0.05),
    0 3px 6px rgba(0,0,0,0.05);
}

.msg {
  margin-top: 6px;
  opacity: 0.75;
}

/* KPI ROW */
.kpi-row {
  margin-top: 22px;
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 18px;
}

/* KPI CARD */
.kpi-card {
  padding: 20px 18px;
  background: #fff;
  border-radius: 18px;
  text-align: center;
  border: 1px solid rgba(230, 230, 255, 0.7);
  box-shadow:
    0 6px 16px rgba(0,0,0,0.06),
    0 4px 8px rgba(0,0,0,0.03);
  transition: 0.25s ease;
}

.kpi-card:hover {
  transform: translateY(-6px) scale(1.02);
  box-shadow:
    0 12px 26px rgba(0,0,0,0.08),
    0 6px 14px rgba(0,0,0,0.04);
}

/* ICON */
.kpi-icon {
  font-size: 26px;
  margin-bottom: 6px;
}

/* VALUE */
.kpi-value {
  font-size: 1.4rem;
  font-weight: 700;
}

/* LABEL */
.kpi-label {
  font-size: 0.78rem;
  opacity: 0.6;
  margin-top: 4px;
  letter-spacing: 0.3px;
}

/* RESPONSIVE */
@media (max-width: 800px) {
  .kpi-row {
    grid-template-columns: 1fr;
  }
}

/* DARK MODE */
body.dark-mode .welcome-card {
  background: linear-gradient(145deg, #1f1f1f, #262626);
}

body.dark-mode .kpi-card {
  background: #2f2f2f;
  border-color: #3a3a3a;
  color: #eee;
}
</style>
