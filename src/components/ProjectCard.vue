<script setup>
defineProps({
  project: {
    type: Object,
    required: true
  }
})
</script>

<template>
  <div class="project-card reveal">
    <div class="project-image">
      <img :src="project.image" :alt="project.title" @error="(e) => e.target.src = 'https://via.placeholder.com/600x400?text=Aperçu+Projet'">
      <div class="project-overlay">
        <a :href="project.liveUrl" target="_blank" class="btn btn-primary">Voir le site</a>
      </div>
    </div>
    <div class="project-info">
      <div class="project-header">
        <span class="project-type">{{ project.type }}</span>
        <h3>{{ project.title }}</h3>
      </div>
      <p>{{ project.description }}</p>
      <div class="project-stack">
        <span v-for="tech in project.stack" :key="tech" class="tech-tag">{{ tech }}</span>
      </div>
    </div>
  </div>
</template>

<style scoped>
.project-card {
  background-color: var(--white);
  border-radius: 16px;
  overflow: hidden;
  border: 1px solid var(--border-color);
  transition: var(--transition);
  display: flex;
  flex-direction: column;
}

.project-card:hover {
  transform: translateY(-8px);
  box-shadow: var(--shadow-md);
  border-color: rgba(0, 0, 0, 0.1);
}

.project-image {
  position: relative;
  aspect-ratio: 16/9;
  overflow: hidden;
}

.project-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: var(--transition);
}

.project-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(26, 26, 26, 0.4);
  backdrop-filter: blur(4px);
  display: flex;
  align-items: center;
  justify-content: center;
  opacity: 0;
  transition: var(--transition);
}

.project-card:hover .project-overlay {
  opacity: 1;
}

.project-card:hover .project-image img {
  transform: scale(1.05);
}

.project-info {
  padding: 24px;
  flex-grow: 1;
  display: flex;
  flex-direction: column;
}

.project-header {
  margin-bottom: 12px;
}

.project-type {
  font-size: 0.75rem;
  text-transform: uppercase;
  letter-spacing: 1px;
  color: var(--accent-color);
  font-weight: 700;
  display: block;
  margin-bottom: 4px;
}

h3 {
  font-size: 1.25rem;
  color: var(--text-primary);
}

p {
  color: var(--text-secondary);
  font-size: 0.95rem;
  margin-bottom: 20px;
  display: -webkit-box;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.project-stack {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-top: auto;
}

.tech-tag {
  font-size: 0.75rem;
  background-color: var(--bg-color);
  padding: 4px 10px;
  border-radius: 4px;
  font-weight: 600;
  color: var(--text-secondary);
}
</style>
