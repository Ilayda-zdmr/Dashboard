<template>
  <canvas ref="canvas"></canvas>
</template>

<script>
import {
  Chart,
  LineController,
  LineElement,
  PointElement,
  CategoryScale,
  LinearScale,
  Filler
} from "chart.js";

Chart.register(
  LineController,
  LineElement,
  PointElement,
  CategoryScale,
  LinearScale,
  Filler
);

export default {
  props: { labels: Array, values: Array, label: String },

  mounted() {
    this.render();
  },

  watch: {
    values() {
      this.render();
    },
    labels() {
      this.render();
    }
  },

  methods: {
    render() {
      if (this._chart) this._chart.destroy();

      this._chart = new Chart(this.$refs.canvas, {
        type: "line",
        data: {
          labels: this.labels.length ? this.labels : ["Keine Daten"],
          datasets: [
            {
              label: this.label,
              data: this.values.length ? this.values : [0],
              borderColor: "#ff8bb3",
              backgroundColor: "rgba(255,139,179,.2)",
              tension: 0.35,
              fill: true,
              pointRadius: 5,
              pointBackgroundColor: "#ff7faa",
              pointHoverRadius: 7,
              borderWidth: 3
            }
          ]
        },
        options: {
          animation: {tension: {
        duration: 1000,
        easing: 'linear',
        from: 1,
        to: 0,
        loop: true
      }},
          plugins: {
            legend: { display: false }
          }
        }
      })
    }
  }
}
</script>

<style scoped>
canvas {
  width: 100% !important;
  height: 260px !important;
}
</style>
