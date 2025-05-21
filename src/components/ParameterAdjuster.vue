<template>
  <div class="parameter-adjuster">
    <h2>调整分布参数</h2>
    <div v-for="param in parameters" :key="param.name" class="param-group">
      <div class="param-header">
        <label>{{ param.name }}</label>
        <span class="param-value">{{ currentParameters[param.name]?.toFixed(2) }}</span>
      </div>
      <div class="slider-container">
        <span class="min-value">{{ param.min }}</span>
        <input
          type="range"
          :min="param.min"
          :max="param.max"
          :step="param.step"
          :value="currentParameters[param.name]"
          @input="updateValue(param.name, $event)"
          class="slider"
        />
        <span class="max-value">{{ param.max }}</span>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { defineProps, defineEmits } from 'vue';

interface Parameter {
  name: string;
  min: number;
  max: number;
  step: number;
  value: number; // 初始值，但实际值从 currentParameters 获取
}

const props = defineProps<{
  parameters: Parameter[];
  currentParameters: { [key: string]: number };
}>();

const emit = defineEmits(['update-parameter']);

const updateValue = (paramName: string, event: Event) => {
  const target = event.target as HTMLInputElement;
  emit('update-parameter', paramName, parseFloat(target.value));
};
</script>

<style scoped>
.parameter-adjuster {
  display: flex;
  flex-direction: column;
}

.param-group {
  margin-bottom: 20px;
}

.param-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 8px;
}

.param-header label {
  font-weight: 500;
  color: var(--neutral-700);
  font-size: 1.05rem;
}

.param-value {
  font-weight: 600;
  color: var(--primary-color);
  background-color: rgba(67, 97, 238, 0.1);
  padding: 4px 10px;
  border-radius: var(--radius-md);
  min-width: 50px;
  text-align: center;
}

.slider-container {
  display: flex;
  align-items: center;
  gap: 10px;
}

.min-value, .max-value {
  font-size: 0.85rem;
  color: var(--neutral-600);
  width: 40px;
  text-align: center;
}

.slider {
  flex: 1;
  -webkit-appearance: none;
  appearance: none;
  height: 8px;
  border-radius: 4px;
  background: linear-gradient(to right, var(--primary-light), var(--primary-color));
  outline: none;
  transition: var(--transition);
}

.slider::-webkit-slider-thumb {
  -webkit-appearance: none;
  appearance: none;
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: white;
  border: 2px solid var(--primary-color);
  cursor: pointer;
  box-shadow: 0 2px 5px rgba(0, 0, 0, 0.2);
  transition: var(--transition);
}

.slider::-moz-range-thumb {
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: white;
  border: 2px solid var(--primary-color);
  cursor: pointer;
  box-shadow: 0 2px 5px rgba(0, 0, 0, 0.2);
  transition: var(--transition);
}

.slider::-webkit-slider-thumb:hover {
  background-color: var(--primary-light);
  transform: scale(1.1);
}

.slider::-moz-range-thumb:hover {
  background-color: var(--primary-light);
  transform: scale(1.1);
}
</style>
