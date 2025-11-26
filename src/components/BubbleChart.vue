<template>
  <canvas ref="canvas"></canvas>
</template>

<script>
import { ref, watch, onMounted, onBeforeUnmount } from "vue";
import { Chart, registerables } from "chart.js";

Chart.register(...registerables);

export default {
  name: "BubbleChart",

  props: {
    data: Array
  },

  setup(props) {
    const canvas = ref(null);
    let chart = null;

    const renderChart = () => {
      if (!canvas.value) return;
      if (chart) chart.destroy();

      const ctx = canvas.value.getContext("2d");

      // 🌸 Pink Glow: Canvas Shadow Settings
      

      // 🎀 Deine Bubble-Daten
      const bubbleData = props.data.map(m => ({
        x: m.x,
        y: m.y,
        r: m.r,
        module: m.label
      }));

      const bgColors = props.data.map(() => "rgba(255, 120, 160, 0.55)");
      const borderColors = props.data.map(() => "rgba(255, 120, 160, 1)");

      // ⭐ Custom Glow Plugin für Chart.js
      

      chart = new Chart(ctx, {
        type: "bubble",
        
        data: {
          datasets: [
            {
              label: "Module",
              parsing: false,
              data: bubbleData,
              backgroundColor: bgColors,
              borderColor: borderColors,
              borderWidth: 2
            }
          ]
        },

        options: {
          responsive: true,
          animation: {
            duration: 800
          },
          plugins: {
            tooltip: {
              backgroundColor: "#ffe6f0",
              titleColor: "#ff4d94",
              bodyColor: "#333",
              borderColor: "#ffb3d6",
              borderWidth: 1.2,
              callbacks: {
                label: ({ raw }) => [
                  `📘 Modul: ${raw.module}`,
                  `📊 Semester: ${raw.x}`,
                  `⭐ Note: ${raw.y}`,
                ]
              }
            }
          },
          scales: {
            x: {
              min: 0,
              max: 8,
              title: { display: true, text: "Semester" }
            },
            y: {
              min: 1,
              max: 5,
              reverse: true,
              title: { display: true, text: "Note" }
            }
          }
        }
      });
    };

    onMounted(renderChart);
    onBeforeUnmount(() => chart?.destroy());
    watch(() => props.data, renderChart, { deep: true });

    return { canvas };
  }
};
</script>

<style scoped>
canvas {
  width: 100%;
  height: 360px;
}
</style>
