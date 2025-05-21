<template>
  <div class="probability-calculator">
    <h2>概率计算与区间查询</h2>
    <div class="calculator-content">
      <div class="input-groups">
        <div class="input-group">
          <label for="start-value">起始值</label>
          <input type="number" id="start-value" v-model.number="startValue" placeholder="输入起始值" />
        </div>
        <div class="input-group">
          <label for="end-value">结束值</label>
          <input type="number" id="end-value" v-model.number="endValue" placeholder="输入结束值" />
        </div>
      </div>
      <button @click="calculateProbability" class="calculate-btn">
        <span class="btn-icon">≈</span>
        <span>计算概率</span>
      </button>

      <div v-if="probability !== null" class="result-container">
        <div class="result-label">计算结果:</div>
        <div class="result-formula">
          P({{ startValue }} &lt; X &lt; {{ endValue }}) = <span class="result-value">{{ probability.toFixed(4) }}</span>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue';

const startValue = ref<number | null>(null);
const endValue = ref<number | null>(null);
const probability = ref<number | null>(null);

// 定义一个事件，用于向父组件发送计算请求
const emit = defineEmits(['calculate-probability']);

const calculateProbability = () => {
  if (startValue.value !== null && endValue.value !== null) {
    emit('calculate-probability', { start: startValue.value, end: endValue.value });
  } else {
    alert('请输入有效的起始值和结束值。');
  }
};

// 接收父组件传递的计算结果
const setProbabilityResult = (result: number) => {
  probability.value = result;
};

defineExpose({
  setProbabilityResult,
});
</script>

<style scoped>
.probability-calculator {
  display: flex;
  flex-direction: column;
}

.calculator-content {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.input-groups {
  display: flex;
  gap: 15px;
  flex-wrap: wrap;
}

.input-group {
  flex: 1;
  min-width: 150px;
}

.input-group label {
  display: block;
  margin-bottom: 8px;
  font-weight: 500;
  color: var(--neutral-700);
}

.input-group input {
  width: 100%;
  padding: 12px 15px;
  border: 2px solid var(--neutral-200);
  border-radius: var(--radius-md);
  font-size: 1rem;
  transition: var(--transition);
}

.input-group input:focus {
  border-color: var(--primary-color);
  box-shadow: 0 0 0 3px rgba(67, 97, 238, 0.15);
}

.input-group input::placeholder {
  color: var(--neutral-400);
}

.calculate-btn {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  padding: 12px 20px;
  background: linear-gradient(135deg, var(--primary-color), var(--primary-dark));
  color: white;
  border: none;
  border-radius: var(--radius-md);
  font-weight: 600;
  cursor: pointer;
  transition: var(--transition);
  box-shadow: var(--shadow-md);
  margin-top: 5px;
}

.calculate-btn:hover {
  transform: translateY(-2px);
  box-shadow: var(--shadow-lg);
  background: linear-gradient(135deg, var(--primary-light), var(--primary-color));
}

.btn-icon {
  font-size: 1.2rem;
  font-weight: bold;
}

.result-container {
  margin-top: 10px;
  padding: 15px;
  background-color: rgba(67, 97, 238, 0.05);
  border-radius: var(--radius-md);
  border-left: 4px solid var(--primary-color);
}

.result-label {
  font-weight: 600;
  color: var(--neutral-700);
  margin-bottom: 8px;
}

.result-formula {
  font-family: 'Courier New', monospace;
  font-size: 1.1rem;
  color: var(--neutral-800);
}

.result-value {
  font-weight: 700;
  color: var(--primary-dark);
  background-color: rgba(67, 97, 238, 0.1);
  padding: 2px 8px;
  border-radius: var(--radius-sm);
}
</style>
