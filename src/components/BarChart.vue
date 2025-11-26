<template>
  <div class="chart-container fade-in">
    <canvas ref="c"></canvas>
  </div>
</template>

<script>
import { ref, onMounted, onBeforeUnmount, watch } from 'vue'
import { Chart, registerables } from 'chart.js'

// Chart.js registrieren
Chart.register(...registerables)

export default {
  props: {
    labels: Array,
    values: Array
  },

  setup(props) {
    const c = ref(null)
    let chart = null

    const create = () => {
      if (!c.value) return
      if (chart) chart.destroy()

      chart = new Chart(c.value.getContext('2d'), {
        type: 'bar',  
        data: {
          labels: props.labels,
          datasets: [
            {
              data: props.values,
              backgroundColor: 'rgba(255, 122, 170, 0.88)',
              borderColor: '#ff7faa',
              borderWidth: 1
            }
          ]
        },

        options: {
          responsive: true,
          maintainAspectRatio: false,

          animation: {
            delay: ctx => ctx.dataIndex * 160,
            duration: 900,
            easing: 'easeOutCubic'
          },

          animations: {
            y: { from: -120 }
          },

          plugins: {
            legend: { display: false }
          },

          scales: {
            y: { beginAtZero: true }
          }
        }
      })
    }

    onMounted(create)
    watch(() => [props.labels, props.values], create, { deep: true })
    onBeforeUnmount(() => chart && chart.destroy())

    return { c }
  }
}
</script>

<style scoped>
.chart-container {
  width: 100%;
  height: 260px;
}
</style>
