<template>
  <div class="distribution-selector">
    <h2>选择概率分布</h2>
    <div class="select-wrapper">
      <select :value="selectedDistributionId" @change="selectDistribution">
        <option v-for="dist in distributions" :key="dist.id" :value="dist.id">
          {{ dist.name }}
        </option>
      </select>
    </div>
  </div>
</template>

<script setup lang="ts">
import { defineProps, defineEmits } from 'vue';

interface Distribution {
  id: string;
  name: string;
}

const props = defineProps<{
  distributions: Distribution[];
  selectedDistributionId: string;
}>();

const emit = defineEmits(['update:selectedDistributionId']);

const selectDistribution = (event: Event) => {
  const target = event.target as HTMLSelectElement;
  emit('update:selectedDistributionId', target.value);
};
</script>

<style scoped>
.distribution-selector {
  display: flex;
  flex-direction: column;
}

.select-wrapper {
  position: relative;
  margin-top: 10px;
}

select {
  width: 100%;
  padding: 12px 15px;
  font-size: 1.05rem;
  border: 2px solid var(--neutral-200);
  background-color: white;
  transition: var(--transition);
  cursor: pointer;
}

select:hover {
  border-color: var(--primary-light);
}

select:focus {
  border-color: var(--primary-color);
  box-shadow: 0 0 0 3px rgba(67, 97, 238, 0.15);
}

/* 自定义下拉箭头样式 */
.select-wrapper::after {
  content: '';
  position: absolute;
  top: 50%;
  right: 15px;
  transform: translateY(-50%);
  width: 0;
  height: 0;
  border-left: 6px solid transparent;
  border-right: 6px solid transparent;
  border-top: 8px solid var(--primary-color);
  pointer-events: none;
}
</style>
