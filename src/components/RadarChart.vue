<template>
  <div class="chart-wrap">
    <canvas ref="c"></canvas>
  </div>
</template>

<script>
import { ref, onMounted, onBeforeUnmount, watch } from 'vue'
import { Chart, registerables } from 'chart.js'

Chart.register(...registerables)

export default {
  name: 'RadarChart',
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
        type: 'radar',
        data: {
          labels: props.labels,
          datasets: [
            {
              label: 'Meine Skills',
              data: props.values,
              fill: true,
              backgroundColor: 'rgba(255, 122, 170, 0.22)',
              borderColor: '#ff7faa',
              borderWidth: 2.5,
              pointBackgroundColor: '#ffffff',
              pointBorderColor: '#ff7faa',
              pointBorderWidth: 2,
              pointRadius: 4,
              pointHoverRadius: 6,
              tension: 0.25
            }
          ]
        },
        options: {
          responsive: true,
          maintainAspectRatio: false,
          plugins: {
            legend: { display: false },
            tooltip: {
              callbacks: {
                label: ctx => `${ctx.label}: ${ctx.raw}/10`
              }
            },
            title: {
              display: true,
              text: 'Skill-Level (0–10)',
              color: '#7b6075',
              font: { size: 13, weight: '600' },
              padding: { bottom: 8 }
            }
          },
          scales: {
            r: {
              beginAtZero: true,
              max: 10,
              ticks: {
                stepSize: 2,
                backdropColor: 'transparent',
                color: '#93738c',
                font: { size: 10 }
              },
              grid: { color: 'rgba(0,0,0,0.05)' },
              angleLines: { color: 'rgba(0,0,0,0.1)' },
              pointLabels: {
                color: '#5f415a',
                font: { size: 12, weight: '500' }
              }
            }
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
.chart-wrap {
  width: 100%;
  height: 340px; /* größer */
  padding: 4px 0;
}

canvas {
  width: 100% !important;
  height: 100% !important;
  background: transparent !important; /* kein rosa Kasten mehr */
  display: block;
}
</style>
