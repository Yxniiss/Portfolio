<template>
  <section id="hero" class="hero-section">
    <div class="hero-content reveal">
      <div class="availability-badge">
        <span class="dot"></span>
        Disponible pour une alternance
      </div>
      
      <div class="hero-text">
        <span class="greeting">Bonjour, je suis</span>
        <h1>Yanis <span>Drif</span></h1>
        <p class="title">Développeur Web / Full-Stack</p>
        <p class="description">
          Étudiant passionné en Bachelor Développeur Web & Applications à l'EFREI. 
          Je conçois des expériences numériques modernes, performantes et centrées sur l'utilisateur.
        </p>
      </div>

      <div class="hero-actions">
        <a href="#projects" class="btn btn-primary">Voir mes projets</a>
        <a href="#contact" class="btn btn-outline">Me contacter</a>
      </div>

      <div class="hero-tech">
        <span>Vue.js</span>
        <span>JavaScript</span>
        <span>PHP</span>
        <span>SQL</span>
      </div>
    </div>

    <div class="hero-image reveal">
      <div class="image-wrapper">
        <img src="/profile.jpg" alt="Yanis Drif" @error="(e) => e.target.src = 'https://via.placeholder.com/400x400?text=YD'">
      </div>
      <div class="hero-blob"></div>
    </div>
  </section>
</template>

<style scoped>
.hero-section {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 60px;
  padding-top: 120px;
}

.hero-content {
  flex: 1;
}

.availability-badge {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  background-color: var(--accent-light);
  color: var(--accent-color);
  padding: 8px 16px;
  border-radius: 100px;
  font-size: 0.85rem;
  font-weight: 700;
  margin-bottom: 24px;
}

.dot {
  width: 8px;
  height: 8px;
  background-color: var(--accent-color);
  border-radius: 50%;
  animation: pulse 2s infinite;
}

@keyframes pulse {
  0% { transform: scale(1); opacity: 1; }
  50% { transform: scale(1.5); opacity: 0.5; }
  100% { transform: scale(1); opacity: 1; }
}

.greeting {
  font-size: 1.1rem;
  font-weight: 500;
  color: var(--text-secondary);
  margin-bottom: 10px;
  display: block;
}

h1 {
  font-size: clamp(3rem, 8vw, 4.5rem);
  margin-bottom: 10px;
  line-height: 1.1;
  letter-spacing: -2px;
}

h1 span {
  color: var(--accent-color);
}

.title {
  font-size: 1.5rem;
  font-weight: 600;
  color: var(--text-primary);
  margin-bottom: 24px;
}

.description {
  font-size: 1.15rem;
  color: var(--text-secondary);
  max-width: 540px;
  margin-bottom: 40px;
}

.hero-actions {
  display: flex;
  gap: 16px;
  margin-bottom: 40px;
}

.hero-tech {
  display: flex;
  gap: 20px;
  opacity: 0.6;
}

.hero-tech span {
  font-weight: 700;
  font-size: 0.85rem;
  text-transform: uppercase;
  letter-spacing: 1px;
}

.hero-image {
  flex: 0 0 400px;
  position: relative;
}

.image-wrapper {
  position: relative;
  z-index: 2;
  border-radius: 30px;
  overflow: hidden;
  aspect-ratio: 1;
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);
}

.image-wrapper img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.hero-blob {
  position: absolute;
  top: -20px;
  right: -20px;
  width: 100%;
  height: 100%;
  background-color: var(--accent-light);
  border-radius: 30px;
  z-index: 1;
}

@media (max-width: 1024px) {
  .hero-section {
    flex-direction: column-reverse;
    text-align: center;
    padding-top: 100px;
    gap: 40px;
  }
  
  .description {
    margin: 0 auto 40px;
  }
  
  .hero-actions {
    justify-content: center;
  }
  
  .hero-tech {
    justify-content: center;
  }
  
  .hero-image {
    flex: 0 0 300px;
    width: 300px;
  }
}
</style>
