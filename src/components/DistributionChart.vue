<template>
  <div class="distribution-chart">
    <h2>概率分布图</h2>
    <canvas ref="chartCanvas"></canvas>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted, watch } from 'vue';
import Chart from 'chart.js/auto';

const chartCanvas = ref<HTMLCanvasElement | null>(null);
let chartInstance: Chart | null = null;

// 示例数据，后续会通过 props 传入
const props = defineProps<{
  distributionData: {
    labels: number[];
    datasets: {
      label: string;
      data: number[];
      borderColor: string;
      backgroundColor: string;
      fill: boolean;
      tension: number;
    }[];
  };
}>();

onMounted(() => {
  if (chartCanvas.value) {
    chartInstance = new Chart(chartCanvas.value, {
      type: 'line',
      data: props.distributionData,
      options: {
        responsive: true,
        maintainAspectRatio: false,
        animation: {
          duration: 1000,
          easing: 'easeOutQuart'
        },
        plugins: {
          legend: {
            labels: {
              font: {
                family: 'var(--font-family)',
                size: 14
              },
              color: 'var(--neutral-700)',
              padding: 15
            }
          },
          tooltip: {
            backgroundColor: 'rgba(255, 255, 255, 0.9)',
            titleColor: 'var(--primary-dark)',
            bodyColor: 'var(--neutral-800)',
            borderColor: 'var(--primary-light)',
            borderWidth: 1,
            padding: 12,
            cornerRadius: 8,
            boxShadow: '0 4px 8px rgba(0, 0, 0, 0.1)',
            titleFont: {
              family: 'var(--font-family)',
              size: 14,
              weight: 'bold'
            },
            bodyFont: {
              family: 'var(--font-family)',
              size: 13
            },
            displayColors: false,
            callbacks: {
              label: function(context) {
                return `概率密度: ${context.parsed.y.toFixed(4)}`;
              }
            }
          }
        },
        scales: {
          x: {
            title: {
              display: true,
              text: '值',
              font: {
                family: 'var(--font-family)',
                size: 14,
                weight: 'bold'
              },
              color: 'var(--neutral-700)',
              padding: 10
            },
            grid: {
              color: 'rgba(0, 0, 0, 0.05)',
              borderDash: [5, 5]
            },
            ticks: {
              font: {
                family: 'var(--font-family)',
                size: 12
              },
              color: 'var(--neutral-600)'
            }
          },
          y: {
            title: {
              display: true,
              text: '概率/概率密度',
              font: {
                family: 'var(--font-family)',
                size: 14,
                weight: 'bold'
              },
              color: 'var(--neutral-700)',
              padding: 10
            },
            beginAtZero: true,
            grid: {
              color: 'rgba(0, 0, 0, 0.05)'
            },
            ticks: {
              font: {
                family: 'var(--font-family)',
                size: 12
              },
              color: 'var(--neutral-600)'
            }
          },
        },
        elements: {
          line: {
            tension: 0.4,
            borderWidth: 3,
            fill: true
          },
          point: {
            radius: 0,
            hoverRadius: 6,
            hitRadius: 6,
            hoverBorderWidth: 2
          }
        }
      },
    });
  }
});

watch(() => props.distributionData, (newData) => {
  if (chartInstance) {
    chartInstance.data = newData;
    chartInstance.update();
  }
}, { deep: true });

</script>

<style scoped>
.distribution-chart {
  height: 450px; /* 增加高度以便更好地显示图表 */
  display: flex;
  flex-direction: column;
  position: relative;
  overflow: hidden;
}

.distribution-chart h2 {
  margin-bottom: 20px;
}

.distribution-chart canvas {
  flex-grow: 1;
  border-radius: var(--radius-md);
  background-color: rgba(255, 255, 255, 0.8);
  box-shadow: inset 0 0 10px rgba(0, 0, 0, 0.05);
  padding: 10px;
  transition: var(--transition);
}

.distribution-chart canvas:hover {
  box-shadow: inset 0 0 15px rgba(0, 0, 0, 0.08);
}

/* 添加装饰性元素 */
.distribution-chart::before {
  content: '';
  position: absolute;
  top: -50px;
  right: -50px;
  width: 100px;
  height: 100px;
  background: radial-gradient(circle, rgba(67, 97, 238, 0.1) 0%, rgba(67, 97, 238, 0) 70%);
  border-radius: 50%;
  z-index: 0;
}

.distribution-chart::after {
  content: '';
  position: absolute;
  bottom: -30px;
  left: -30px;
  width: 80px;
  height: 80px;
  background: radial-gradient(circle, rgba(247, 37, 133, 0.1) 0%, rgba(247, 37, 133, 0) 70%);
  border-radius: 50%;
  z-index: 0;
}
</style>
