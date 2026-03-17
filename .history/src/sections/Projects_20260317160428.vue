<script setup>
import SectionTitle from '../components/SectionTitle.vue'
import ProjectCard from '../components/ProjectCard.vue'
import { projects } from '../data/projects'
</script>

<template>
  <section id="projects" class="projects-section">
    <SectionTitle title="Projets" subtitle="Réalisations" />
    
    <div class="projects-grid">
      <ProjectCard v-for="project in projects" :key="project.id" :project="project" />
    </div>
    
    <div class="projects-more reveal">
      <p>D'autres projets sont disponibles sur mon GitHub</p>
      <a href="https://github.com/YanisDrif" target="_blank" class="btn btn-outline">Voir plus sur GitHub</a>
    </div>
  </section>
</template>

<style scoped>
.projects-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
  gap: 30px;
}

.projects-more {
  margin-top: 60px;
  text-align: center;
}

.projects-more p {
  color: var(--text-secondary);
  margin-bottom: 20px;
  font-weight: 500;
}

@media (max-width: 768px) {
  .projects-grid {
    grid-template-columns: 1fr;
  }
}
</style>
