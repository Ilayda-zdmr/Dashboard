<template>
  <div class="heatmap-wrapper">

    <!-- Kopfbereich -->
    <div class="heatmap-top">
      
      <!-- Monat Navigation -->
      <div class="month-nav">
        <button class="nav-btn" @click="prevMonth">«</button>
        <div class="month-label">{{ monthLabel }} {{ year }}</div>
        <button class="nav-btn" @click="nextMonth">»</button>
      </div>

      <button class="btn-clear" @click="clear">Leeren</button>
    </div>

    <!-- Wochentage -->
    <div class="weekdays">
      <div v-for="d in weekdays" :key="d" class="weekday">{{ d }}</div>
    </div>

    <!-- Kalender -->
    <div class="calendar-grid">
      <div
        v-for="(cell, i) in cells"
        :key="i"
        class="day-cell"
        :class="{
          'is-empty': cell.type === 'empty',
          'is-today': cell.day === todayDay
        }"
        @click="cell.type === 'day' && editDay(cell.day)"
      >
        <div v-if="cell.type === 'day'" class="day-inner">
          <div class="day-number">{{ cell.day }}</div>
          <div class="day-hours" :style="hoursStyle(cell.hours)">
            {{ cell.hours }}h
          </div>
        </div>
      </div>
    </div>

    <!-- Editor -->
    <div v-if="editingIndex !== null" class="editor">
      <div class="editor-label">
        Tag {{ editingDay }} – {{ dataCopy[editingIndex] }}h
      </div>

      <input 
        type="range" 
        min="0" 
        max="10" 
        v-model.number="dataCopy[editingIndex]"
      />

      <button class="btn" @click="saveEdit">OK</button>
      <button class="btn-cancel" @click="cancelEdit">Abbruch</button>
    </div>

  </div>
</template>


<script>
export default {
  props: {
    data: Array
  },
  emits: ["update"],

  data() {
    const now = new Date();
    return {
      year: now.getFullYear(),
      month: now.getMonth(),
      dataCopy: [],
      editingIndex: null,
      editingDay: null,
      weekdays: ["Mo", "Di", "Mi", "Do", "Fr", "Sa", "So"]
    };
  },

  computed: {
    daysInMonth() {
      return new Date(this.year, this.month + 1, 0).getDate();
    },

    monthLabel() {
      return new Intl.DateTimeFormat("de-DE", { month: "long" }).format(
        new Date(this.year, this.month, 1)
      );
    },

    startOffset() {
      const jsDay = new Date(this.year, this.month, 1).getDay();
      return (jsDay + 6) % 7; // Montag = 0
    },

    todayDay() {
      const now = new Date();
      if (now.getFullYear() !== this.year || now.getMonth() !== this.month)
        return null;

      return now.getDate();
    },

    totalCells() {
      return Math.ceil((this.daysInMonth + this.startOffset) / 7) * 7;
    },

    cells() {
      const arr = [];
      for (let i = 0; i < this.totalCells; i++) {
        const day = i - this.startOffset + 1;

        if (day < 1 || day > this.daysInMonth) {
          arr.push({ type: "empty" });
        } else {
          arr.push({
            type: "day",
            day,
            hours: this.dataCopy[day - 1] || 0
          });
        }
      }
      return arr;
    }
  },

  methods: {
    syncFromProps() {
      const arr = [...this.data];

      if (arr.length < this.daysInMonth) {
        arr.push(...Array(this.daysInMonth - arr.length).fill(0));
      }

      this.dataCopy = arr.slice(0, this.daysInMonth);
    },

    hoursStyle(h) {
  const levels = [
    "rgba(255,200,220,0.25)", // 0h
    "rgba(255,170,200,0.35)", // 1h
    "rgba(255,150,180,0.45)", // 2h
    "rgba(255,130,170,0.55)", // 3h
    "rgba(255,110,160,0.65)", // 4h
    "rgba(255, 90,150,0.75)", // 5h+
  ];

  // h ist z. B. 0–10 → wir begrenzen auf max 5
  const index = Math.min(h, 5);

  return {
    background: levels[index]
  };
}
,

    editDay(day) {
      this.editingDay = day;
      this.editingIndex = day - 1;
    },

    saveEdit() {
      this.$emit("update", this.dataCopy);
      this.editingIndex = null;
      this.editingDay = null;
    },

    cancelEdit() {
      this.syncFromProps();
      this.editingIndex = null;
      this.editingDay = null;
    },

    clear() {
      this.dataCopy = this.dataCopy.map(() => 0);
      this.$emit("update", this.dataCopy);
    },

    prevMonth() {
      if (this.month === 0) {
        this.month = 11;
        this.year--;
      } else this.month--;

      this.syncFromProps();
    },

    nextMonth() {
      if (this.month === 11) {
        this.month = 0;
        this.year++;
      } else this.month++;

      this.syncFromProps();
    }
  },

  watch: {
    data() {
      this.syncFromProps();
    }
  },

  created() {
    this.syncFromProps();
  }
};
</script>


<style scoped>
/* Layout */
.heatmap-wrapper {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

/* Header */
.heatmap-top {
  display: flex;
  align-items: center;
  gap: 12px;
}

/* Monat Navigation */
.month-nav {
  display: flex;
  align-items: center;
  gap: 6px;
}

.month-label {
  font-size: 15px;
  font-weight: 700;
  color: #5b4357;
}

.nav-btn {
  width: 26px;
  height: 26px;
  border-radius: 999px;
  border: 1px solid rgba(0, 0, 0, 0.08);
  background: #fff8fc;
  cursor: pointer;
}

.nav-btn:hover {
  background: rgba(255, 120, 160, 0.09);
}

/* Wochentage */
.weekdays {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  gap: 4px;
  font-size: 11px;
  color: #9a7d91;
  text-align: center;
}

/* Kalender Grid */
.calendar-grid {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  gap: 6px;
}

.day-cell {
  min-height: 52px;
  border-radius: 12px;
  background: #fdf2f7;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
}

.day-cell.is-empty {
  background: transparent;
  cursor: default;
}

.day-cell.is-today {
  box-shadow:  
    0 0 0 2px rgba(255, 120, 160, 0.6),
    0 6px 18px rgba(255, 120, 160, 0.25);
}

/* Inhalt */
.day-inner {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.day-number {
  font-size: 11px;
  color: #7d5c76;
}

.day-hours {
  font-size: 11px;
  font-weight: 700;
  color: #fff;
  min-width: 36px;
  padding: 4px 0;
  text-align: center;
  border-radius: 999px;
}

/* Editor */
.editor {
  display: flex;
  gap: 12px;
  align-items: center;
}

.editor-label {
  font-size: 13px;
  color: #6d4f63;
}

/* Buttons */
.btn {
  padding: 7px 12px;
  border-radius: 999px;
  background: linear-gradient(90deg, #ff8bbd, #ffcfe5);
  border: none;
  color: white;
  cursor: pointer;
  font-weight: 700;
  font-size: 13px;
}

.btn-clear,
.btn-cancel {
  padding: 7px 12px;
  border-radius: 999px;
  background: none;
  border: 1px solid rgba(0, 0, 0, 0.08);
  cursor: pointer;
}

</style>
