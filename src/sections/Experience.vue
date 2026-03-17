<script setup>
import SectionTitle from '../components/SectionTitle.vue'
import TimelineItem from '../components/TimelineItem.vue'
import { experiences } from '../data/experience'
</script>

<template>
  <section id="experience" class="experience-section">
    <SectionTitle title="Mon Parcours" subtitle="Formation & Expérience" />
    
    <div class="timeline-container">
      <TimelineItem v-for="item in experiences" :key="item.id" :item="item" />
    </div>
  </section>
</template>

<style scoped>
.timeline-container {
  max-width: 800px;
  margin: 0 auto;
}
</style>
