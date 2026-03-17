<script setup>
defineProps({
  item: {
    type: Object,
    required: true
  }
})
</script>

<template>
  <div class="timeline-item reveal">
    <div class="timeline-dot" :class="item.type"></div>
    <div class="timeline-content">
      <span class="timeline-year">{{ item.year }}</span>
      <h3>{{ item.title }}</h3>
      <h4 class="timeline-institution">{{ item.institution }}</h4>
      <p>{{ item.description }}</p>
    </div>
  </div>
</template>

<style scoped>
.timeline-item {
  position: relative;
  padding-left: 40px;
  margin-bottom: 40px;
}

.timeline-item::before {
  content: '';
  position: absolute;
  left: 10px;
  top: 10px;
  bottom: -40px;
  width: 2px;
  background-color: var(--border-color);
}

.timeline-item:last-child::before {
  display: none;
}

.timeline-dot {
  position: absolute;
  left: 0;
  top: 6px;
  width: 22px;
  height: 22px;
  background-color: var(--white);
  border: 2px solid var(--border-color);
  border-radius: 50%;
  z-index: 1;
}

.timeline-dot.experience {
  border-color: var(--accent-color);
}

.timeline-dot.formation {
  border-color: var(--text-primary);
}

.timeline-year {
  display: inline-block;
  font-size: 0.85rem;
  font-weight: 700;
  background-color: var(--accent-light);
  color: var(--accent-color);
  padding: 2px 10px;
  border-radius: 4px;
  margin-bottom: 8px;
}

h3 {
  font-size: 1.15rem;
  margin-bottom: 4px;
}

.timeline-institution {
  font-size: 1rem;
  color: var(--text-secondary);
  font-weight: 500;
  margin-bottom: 12px;
}

p {
  font-size: 0.95rem;
  color: var(--text-secondary);
}
</style>
