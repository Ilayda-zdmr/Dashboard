<template>
  <div class="module-box">

    <!-- Trigger -->
    <button class="add-btn" @click="open = !open">
      <span v-if="!open">➕ Modul eintragen</span>
      <span v-else>⬆ Formular schließen</span>
    </button>

    <!-- DROPDOWN FORM -->
    <transition name="slide-fade">
      <form
        v-if="open"
        class="module-form"
        @submit.prevent="save"
      >

        <!-- MODULNAME -->
        <label>📘 Modulname</label>
        <input
          v-model="form.module"
          placeholder="Bwl, Prog, Mathe, ..."
          required
        />

        <!-- NOTE -->
        <label>⭐ Note</label>
        <input
          type="number"
          step="0.1"
          min="1"
          max="5"
          v-model="form.grade"
          placeholder="z.B. 1.7"
        />

        <!-- ECTS -->
        <label>📚 ECTS</label>
        <input
          type="number"
          min="0"
          v-model="form.ects"
          placeholder="z.B. 5"
        />

        <!-- SEMESTER -->
        <label>🎓 Semester</label>
        <select v-model="form.semester">
          <option disabled value="">Bitte wählen</option>
          <option v-for="n in 10" :key="n" :value="n">
            {{ n }}. Semester
          </option>
        </select>

        <button class="save-btn">Speichern ✔</button>
      </form>
    </transition>

  </div>
</template>

<script>
export default {
  props: {
    initial: {
      type: Array,
      default: () => []
    }
  },

  data() {
    return {
      open: false,
      form: {
        id: null,
        module: "",
        grade: null,
        ects: null,
        semester: ""
      }
    }
  },

  methods: {
    save() {
      this.$emit("save", { ...this.form });

      // reset
      this.form = {
        id: null,
        module: "",
        grade: null,
        ects: null,
        semester: ""
      }

      this.open = false;
    }
  }
}
</script>

<style scoped>
.module-box {
  margin-bottom: 16px;
}

.add-btn {
  width: 100%;
  background: #ff6fa3;
  color: white;
  border: none;
  padding: 12px;
  border-radius: 12px;
  font-weight: 600;
  cursor: pointer;
  transition: 0.25s;
}
.add-btn:hover {
  filter: brightness(1.15);
}

.module-form {
  margin-top: 14px;
  display: grid;
  gap: 12px;
  padding: 18px;
  border-radius: 14px;
  background: white;
  border: 1px solid #eee;
  box-shadow:
    0 4px 8px rgba(0,0,0,0.05),
    0 1px 3px rgba(0,0,0,0.04);
}
.module-form input,
.module-form select {
  padding: 9px;
  border-radius: 8px;
  border: 1px solid #ddd;
}

.save-btn {
  background: #ff6fa3;
  color: white;
  border: none;
  padding: 10px;
  border-radius: 10px;
  font-weight: 700;
  cursor: pointer;
}
.save-btn:hover {
  filter: brightness(1.1);
}

/* ANIMATION */
.slide-fade-enter-active,
.slide-fade-leave-active {
  transition: all 0.35s ease;
}
.slide-fade-enter-from,
.slide-fade-leave-to {
  opacity: 0;
  transform: translateY(-10px);
}
</style>
