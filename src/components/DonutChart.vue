<template><div class="chart-container fade-in"><canvas ref="c"></canvas></div></template>
<script>
import { onMounted, onBeforeUnmount, watch, ref } from 'vue'
import { Chart, registerables } from 'chart.js'
Chart.register(...registerables)
export default {
  props:{ current:Number, goal:Number },
  setup(props){
    const c=ref(null); let chart=null
    const create=()=>{
      if(!c.value) return; if(chart) chart.destroy()
      const remaining = Math.max(props.goal - props.current, 0)
      chart=new Chart(c.value.getContext('2d'), {
        type:'doughnut',
        data:{ labels:['Erreicht','Rest'], datasets:[{ data:[props.current, remaining], backgroundColor:['#ff7faa','#f7d8e6'] }] },
        options:{ cutout:'70%', responsive:true, maintainAspectRatio:false, plugins:{ legend:{ display:false }, tooltip:{ enabled:false } } }
      })
    }
    onMounted(create); watch(()=>[props.current,props.goal], create); onBeforeUnmount(()=>chart && chart.destroy()); return { c }
  }
}
</script>
