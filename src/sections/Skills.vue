<script setup>
import SectionTitle from '../components/SectionTitle.vue'
import { skills } from '../data/skills'
</script>

<template>
  <section id="skills" class="skills-section">
    <SectionTitle title="Compétences" subtitle="Expertise technique" />
    
    <div class="skills-grid">
      <div class="skills-category reveal">
        <h3>Front-end</h3>
        <div class="skills-list">
          <span v-for="skill in skills.frontend" :key="skill" class="skill-tag">
            {{ skill }}
          </span>
        </div>
      </div>

      <div class="skills-category reveal">
        <h3>Back-end</h3>
        <div class="skills-list">
          <span v-for="skill in skills.backend" :key="skill" class="skill-tag accent">
            {{ skill }}
          </span>
        </div>
      </div>

      <div class="skills-category reveal">
        <h3>Outils & Workflow</h3>
        <div class="skills-list">
          <span v-for="skill in skills.tools" :key="skill" class="skill-tag outline">
            {{ skill }}
          </span>
        </div>
      </div>

      <div class="skills-category reveal">
        <h3>Soft Skills</h3>
        <div class="skills-list">
          <span v-for="skill in skills.softSkills" :key="skill" class="skill-tag text">
            {{ skill }}
          </span>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.skills-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: 30px;
}

.skills-category {
  background-color: var(--white);
  padding: 30px;
  border-radius: 20px;
  border: 1px solid var(--border-color);
  transition: var(--transition);
}

.skills-category:hover {
  border-color: rgba(0, 0, 0, 0.1);
  box-shadow: var(--shadow-sm);
}

h3 {
  font-size: 1.25rem;
  margin-bottom: 24px;
  color: var(--text-primary);
  display: flex;
  align-items: center;
  gap: 10px;
}

.skills-list {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}

.skill-tag {
  background-color: var(--bg-color);
  color: var(--text-primary);
  padding: 8px 16px;
  border-radius: 8px;
  font-size: 0.9rem;
  font-weight: 600;
  border: 1px solid transparent;
  transition: var(--transition);
}

.skill-tag:hover {
  transform: translateY(-2px);
  background-color: var(--white);
  border-color: var(--border-color);
}

.skill-tag.accent {
  background-color: var(--accent-light);
  color: var(--accent-color);
}

.skill-tag.outline {
  background-color: transparent;
  border-color: var(--border-color);
}

.skill-tag.text {
  background-color: #F0F0F0;
  color: #555;
}
</style>
