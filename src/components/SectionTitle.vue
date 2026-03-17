<script setup>
defineProps({
  title: String,
  subtitle: String,
  centered: {
    type: Boolean,
    default: true
  }
})
</script>

<template>
  <div :class="['section-header', { 'centered': centered }, 'reveal']">
    <span v-if="subtitle" class="subtitle">{{ subtitle }}</span>
    <h2>{{ title }}</h2>
    <div class="title-underline"></div>
  </div>
</template>

<style scoped>
.section-header {
  margin-bottom: 60px;
}

.section-header.centered {
  text-align: center;
}

.subtitle {
  text-transform: uppercase;
  letter-spacing: 2px;
  font-size: 0.8rem;
  font-weight: 700;
  color: var(--accent-color);
  display: block;
  margin-bottom: 10px;
}

h2 {
  font-size: 2.5rem;
  margin-bottom: 15px;
}

.title-underline {
  width: 60px;
  height: 4px;
  background-color: var(--accent-color);
  margin-top: 10px;
}

.centered .title-underline {
  margin-left: auto;
  margin-right: auto;
}

@media (max-width: 768px) {
  h2 {
    font-size: 2rem;
  }
}
</style>
