<template>
  <section id="availability" class="availability-section">
    <div class="availability-card reveal">
      <div class="availability-content">
        <h2>Prêt à relever de nouveaux défis</h2>
        <p>
          Je suis actuellement à la recherche d'une <strong>alternance en développement web / full-stack</strong> pour septembre 2024. 
          Ma motivation, mon autonomie et ma soif d'apprendre sont mes meilleurs atouts pour intégrer votre équipe.
        </p>
        <div class="availability-details">
          <div class="detail">
            <span class="label">Disponibilité</span>
            <span class="value">Septembre 2024</span>
          </div>
          <div class="detail">
            <span class="label">Localisation</span>
            <span class="value">Paris / Île-de-France / Mulhouse</span>
          </div>
          <div class="detail">
            <span class="label">Rythme</span>
            <span class="value">Selon calendrier EFREI</span>
          </div>
        </div>
        <a href="#contact" class="btn btn-primary">Me proposer un poste</a>
      </div>
    </div>
  </section>
</template>

<style scoped>
.availability-section {
  padding: 60px 20px;
}

.availability-card {
  background-color: var(--text-primary);
  color: var(--white);
  padding: 80px 60px;
  border-radius: 30px;
  text-align: center;
  position: relative;
  overflow: hidden;
}

.availability-card::before {
  content: '';
  position: absolute;
  top: -50%;
  left: -20%;
  width: 100%;
  height: 200%;
  background: radial-gradient(circle, rgba(255,255,255,0.05) 0%, transparent 70%);
  pointer-events: none;
}

h2 {
  font-size: 2.5rem;
  margin-bottom: 24px;
}

p {
  font-size: 1.2rem;
  max-width: 700px;
  margin: 0 auto 40px;
  opacity: 0.9;
}

strong {
  color: var(--accent-color);
}

.availability-details {
  display: flex;
  justify-content: center;
  gap: 60px;
  margin-bottom: 40px;
}

.detail {
  display: flex;
  flex-direction: column;
}

.label {
  font-size: 0.8rem;
  text-transform: uppercase;
  letter-spacing: 1px;
  opacity: 0.6;
  margin-bottom: 8px;
}

.value {
  font-size: 1.1rem;
  font-weight: 700;
}

@media (max-width: 768px) {
  .availability-card {
    padding: 60px 30px;
  }
  
  .availability-details {
    flex-direction: column;
    gap: 30px;
  }
  
  h2 {
    font-size: 1.8rem;
  }
}
</style>
