<script setup>
import SectionTitle from '../components/SectionTitle.vue'
</script>

<template>
  <section id="about" class="about-section">
    <SectionTitle title="À propos" subtitle="Mon profil" :centered="false" />
    
    <div class="about-grid reveal">
      <div class="about-text">
        <p>
          Actuellement en <strong>Bachelor Développeur Web & Applications</strong> à l'EFREI Paris, je me spécialise dans la création d'interfaces modernes et performantes. Mon parcours académique m'a permis de consolider des bases solides en algorithmie et en architecture logicielle.
        </p>
        <p>
          Déjà confronté à de <strong>réels projets</strong> lors de mes stages et travaux personnels, je développe une appétence particulière pour le front-end moderne (Vue.js) sans pour autant négliger la solidité du back-end (PHP, Node.js).
        </p>
        <p>
          Mon objectif est aujourd'hui d'intégrer une équipe dynamique en tant que <strong>Développeur Web en alternance</strong> dès septembre, pour contribuer à des projets ambitieux tout en continuant à monter en compétences sur les technologies de pointe.
        </p>
        
        <div class="about-stats">
          <div class="stat">
            <span class="stat-number">2+</span>
            <span class="stat-label">Années d'études</span>
          </div>
          <div class="stat">
            <span class="stat-number">10+</span>
            <span class="stat-label">Projets réalisés</span>
          </div>
          <div class="stat">
            <span class="stat-number">1</span>
            <span class="stat-label">Stage formateur</span>
          </div>
        </div>
      </div>
      
      <div class="about-info">
        <div class="info-card">
          <div class="info-item">
            <span class="label">Localisation</span>
            <span class="value">Vitry-sur-Seine (94)</span>
          </div>
          <div class="info-item">
            <span class="label">Mobilité</span>
            <span class="value">Paris, Mulhouse</span>
          </div>
          <div class="info-item">
            <span class="label">Langues</span>
            <span class="value">Français (Natif), Anglais (B1)</span>
          </div>
          <div class="info-item">
            <span class="label">Recherche</span>
            <span class="value">Alternance (Septembre)</span>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.about-grid {
  display: grid;
  grid-template-columns: 1.5fr 1fr;
  gap: 80px;
  align-items: start;
}

.about-text p {
  font-size: 1.1rem;
  color: var(--text-secondary);
  margin-bottom: 24px;
}

.about-text strong {
  color: var(--text-primary);
  font-weight: 600;
}

.about-stats {
  display: flex;
  gap: 40px;
  margin-top: 40px;
}

.stat {
  display: flex;
  flex-direction: column;
}

.stat-number {
  font-size: 2rem;
  font-weight: 800;
  color: var(--accent-color);
}

.stat-label {
  font-size: 0.9rem;
  font-weight: 600;
  color: var(--text-secondary);
}

.info-card {
  background-color: var(--white);
  padding: 40px;
  border-radius: 20px;
  border: 1px solid var(--border-color);
  box-shadow: var(--shadow-sm);
}

.info-item {
  margin-bottom: 20px;
}

.info-item:last-child {
  margin-bottom: 0;
}

.label {
  display: block;
  font-size: 0.8rem;
  font-weight: 700;
  text-transform: uppercase;
  color: var(--accent-color);
  margin-bottom: 4px;
}

.value {
  font-size: 1.05rem;
  font-weight: 600;
  color: var(--text-primary);
}

@media (max-width: 992px) {
  .about-grid {
    grid-template-columns: 1fr;
    gap: 40px;
  }
}
</style>
