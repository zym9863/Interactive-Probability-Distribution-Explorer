<script setup lang="ts">
import { ref, computed, watch } from 'vue';
import DistributionSelector from './components/DistributionSelector.vue';
import ParameterAdjuster from './components/ParameterAdjuster.vue';
import DistributionChart from './components/DistributionChart.vue';
import ProbabilityCalculator from './components/ProbabilityCalculator.vue';

// 定义分布类型
interface Distribution {
  id: string;
  name: string;
  parameters: { name: string; min: number; max: number; step: number; value: number }[];
}

// 定义所有支持的分布
const distributions: Distribution[] = [
  {
    id: 'normal',
    name: '正态分布 (Normal Distribution)',
    parameters: [
      { name: '均值 (μ)', min: -10, max: 10, step: 0.1, value: 0 },
      { name: '标准差 (σ)', min: 0.1, max: 5, step: 0.1, value: 1 },
    ],
  },
  {
    id: 'poisson',
    name: '泊松分布 (Poisson Distribution)',
    parameters: [
      { name: 'λ', min: 0.1, max: 10, step: 0.1, value: 3 },
    ],
  },
  // 可以添加更多分布
];

const selectedDistributionId = ref<string>('normal');
const selectedDistribution = computed(() => {
  return distributions.find(d => d.id === selectedDistributionId.value);
});

// 响应式参数，用于传递给 ParameterAdjuster
const currentParameters = ref<{ [key: string]: number }>({});

watch(selectedDistribution, (newDist) => {
  if (newDist) {
    const params: { [key: string]: number } = {};
    newDist.parameters.forEach(p => {
      params[p.name] = p.value;
    });
    currentParameters.value = params;
  }
}, { immediate: true });

const updateParameter = (paramName: string, value: number) => {
  currentParameters.value = {
    ...currentParameters.value,
    [paramName]: value,
  };
};

// Chart.js 数据
const chartData = computed(() => {
  const labels: number[] = [];
  const data: number[] = [];

  if (selectedDistribution.value?.id === 'normal') {
    const mu = currentParameters.value['均值 (μ)'];
    const sigma = currentParameters.value['标准差 (σ)'];
    if (mu === undefined || sigma === undefined) {
      return { labels: [], datasets: [] };
    }

    // 生成正态分布数据点
    const minX = mu - 4 * sigma;
    const maxX = mu + 4 * sigma;
    for (let i = 0; i <= 100; i++) {
      const x = minX + (maxX - minX) * (i / 100);
      labels.push(parseFloat(x.toFixed(2)));
      data.push(normalPdf(x, mu, sigma));
    }
  } else if (selectedDistribution.value?.id === 'poisson') {
    const lambda = currentParameters.value['λ'];
    if (lambda === undefined) {
      return { labels: [], datasets: [] };
    }

    // 生成泊松分布数据点
    const maxK = Math.ceil(lambda + 4 * Math.sqrt(lambda)); // 泊松分布通常在 lambda + 4*sqrt(lambda) 附近截断
    for (let k = 0; k <= maxK; k++) {
      labels.push(k);
      data.push(poissonPmF(k, lambda));
    }
  }

  return {
    labels: labels,
    datasets: [
      {
        label: selectedDistribution.value?.name || '分布',
        data: data,
        borderColor: 'var(--primary-color)',
        backgroundColor: 'rgba(67, 97, 238, 0.15)',
        fill: true,
        tension: 0.4,
        borderWidth: 3,
        pointRadius: 0,
        pointHoverRadius: 6,
        pointHoverBackgroundColor: 'var(--primary-light)',
        pointHoverBorderColor: 'white',
        pointHoverBorderWidth: 2,
      },
    ],
  };
});

// 概率计算器引用
const probabilityCalculatorRef = ref<InstanceType<typeof ProbabilityCalculator> | null>(null);

const handleCalculateProbability = ({ start, end }: { start: number; end: number }) => {
  let result: number | null = null;

  if (selectedDistribution.value?.id === 'normal') {
    const mu = currentParameters.value['均值 (μ)'];
    const sigma = currentParameters.value['标准差 (σ)'];
    if (mu !== undefined && sigma !== undefined) {
      result = normalCdf(end, mu, sigma) - normalCdf(start, mu, sigma);
    }
  } else if (selectedDistribution.value?.id === 'poisson') {
    const lambda = currentParameters.value['λ'];
    if (lambda !== undefined) {
      result = 0;
      for (let k = Math.ceil(start); k <= Math.floor(end); k++) {
        if (k >= 0) { // 泊松分布的 k 必须是非负整数
          result += poissonPmF(k, lambda);
        }
      }
    }
  }

  if (probabilityCalculatorRef.value && result !== null) {
    probabilityCalculatorRef.value.setProbabilityResult(result);
  }
};

// --- 概率分布函数实现 ---

// 正态分布 PDF (Probability Density Function)
function normalPdf(x: number, mu: number, sigma: number): number {
  const invSigmaSqrt2Pi = 1 / (sigma * Math.sqrt(2 * Math.PI));
  const exponent = -Math.pow(x - mu, 2) / (2 * Math.pow(sigma, 2));
  return invSigmaSqrt2Pi * Math.exp(exponent);
}

// 正态分布 CDF (Cumulative Distribution Function) - 使用误差函数近似
function normalCdf(x: number, mu: number, sigma: number): number {
  return 0.5 * (1 + erf((x - mu) / (sigma * Math.sqrt(2))));
}

// 误差函数 (Error Function)
function erf(x: number): number {
  // constants
  const a1 = 0.254829592;
  const a2 = -0.284496736;
  const a3 = 1.421413741;
  const a4 = -1.453152027;
  const a5 = 1.061405429;
  const p = 0.3275911;

  // Save the sign of x
  const sign = (x < 0) ? -1 : 1;
  x = Math.abs(x);

  // A&S formula 7.1.26
  const t = 1.0 / (1.0 + p * x);
  const y = 1.0 - (((((a5 * t + a4) * t) + a3) * t + a2) * t + a1) * t * Math.exp(-x * x);
  return sign * y;
}

// 泊松分布 PMF (Probability Mass Function)
function poissonPmF(k: number, lambda: number): number {
  if (k < 0 || !Number.isInteger(k)) {
    return 0;
  }
  return (Math.pow(lambda, k) * Math.exp(-lambda)) / factorial(k);
}

// 阶乘函数
function factorial(n: number): number {
  if (n === 0 || n === 1) {
    return 1;
  }
  let result = 1;
  for (let i = 2; i <= n; i++) {
    result *= i;
  }
  return result;
}

</script>

<template>
  <div class="container">
    <h1>概率分布交互式探索器</h1>

    <div class="controls-panel">
      <DistributionSelector
        :distributions="distributions"
        v-model:selected-distribution-id="selectedDistributionId"
      />
      <ParameterAdjuster
        v-if="selectedDistribution"
        :parameters="selectedDistribution.parameters"
        :current-parameters="currentParameters"
        @update-parameter="updateParameter"
      />
    </div>

    <div class="visualization-panel">
      <DistributionChart :distribution-data="chartData" />
      <ProbabilityCalculator
        ref="probabilityCalculatorRef"
        @calculate-probability="handleCalculateProbability"
      />
    </div>
  </div>
</template>

<style>
.container {
  max-width: 1200px;
  margin: 20px auto;
  padding: 30px;
  background-color: white;
  border-radius: var(--radius-lg);
  box-shadow: var(--shadow-lg);
  background-image: linear-gradient(to bottom, rgba(255, 255, 255, 0.95), white);
  backdrop-filter: blur(10px);
}

h1 {
  text-align: center;
  color: var(--primary-dark);
  margin-bottom: 2rem;
  position: relative;
  padding-bottom: 1rem;
  font-weight: 700;
}

h1::after {
  content: '';
  position: absolute;
  bottom: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 100px;
  height: 4px;
  background: linear-gradient(90deg, var(--primary-color), var(--primary-light));
  border-radius: 2px;
}

.controls-panel {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 25px;
  margin-bottom: 30px;
}

.visualization-panel {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 25px;
}

/* 通用组件样式 */
.distribution-selector,
.parameter-adjuster,
.distribution-chart,
.probability-calculator {
  background-color: white;
  border-radius: var(--radius-lg);
  padding: 25px;
  box-shadow: var(--shadow-md);
  transition: var(--transition);
  border: 1px solid var(--neutral-200);
}

.distribution-selector:hover,
.parameter-adjuster:hover,
.distribution-chart:hover,
.probability-calculator:hover {
  box-shadow: var(--shadow-lg);
  transform: translateY(-2px);
}

h2 {
  color: var(--primary-color);
  margin-top: 0;
  margin-bottom: 1.2rem;
  border-bottom: 2px solid var(--neutral-200);
  padding-bottom: 0.8rem;
  font-weight: 600;
  position: relative;
}

h2::before {
  content: '';
  position: absolute;
  bottom: -2px;
  left: 0;
  width: 50px;
  height: 2px;
  background-color: var(--primary-color);
}

/* 响应式设计 */
@media (max-width: 900px) {
  .controls-panel,
  .visualization-panel {
    grid-template-columns: 1fr;
    gap: 20px;
  }

  .container {
    padding: 20px;
  }

  h1 {
    font-size: 2rem;
  }
}

@media (max-width: 480px) {
  h1 {
    font-size: 1.8rem;
  }

  h2 {
    font-size: 1.3rem;
  }

  .container {
    padding: 15px;
    margin: 10px;
  }
}
</style>
