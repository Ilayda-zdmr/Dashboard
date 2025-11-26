<template>
  <table class="grades-table fade-in">
    <thead>
      <tr>
        <th>📚 Modul</th>
        <th>📆 Semester</th>
        <th>🎓 Note</th>
        <th>💎 ECTS</th>
        <th></th>
      </tr>
    </thead>

    <tbody>
      <tr
        v-for="g in grades"
        :key="g.id"
        class="row-animated"
      >
        <td>{{ g.module }}</td>
        <td>{{ g.semester }}</td>
        <td>{{ g.grade }}</td>
        <td>{{ g.ects }}</td>
        <td>
          <button class="delete-btn" @click="$emit('delete', g.id)">
            ❌
          </button>
        </td>
      </tr>

      <tr v-if="grades.length === 0">
        <td colspan="5" style="opacity:.6; padding:14px; text-align:center;">
          Noch keine Module eingetragen 🌸
        </td>
      </tr>
    </tbody>
  </table>
</template>

<script>
export default {
  props: {
    grades: { type: Array, default: () => [] }
  }
}
</script>

<style scoped>
.row-animated {
  animation: slideUp 0.35s ease;
}
@keyframes slideUp {
  from { transform: translateY(6px); opacity:0; }
  to   { transform: translateY(0); opacity:1; }
}

.delete-btn {
  background: #ff8ba7;
  border: none;
  padding: 6px 10px;
  border-radius: 8px;
  cursor: pointer;
  color: white;
  transition: .2s;
}
.delete-btn:hover {
  background: #ff6a82;
  transform: scale(1.05);
}
</style>
