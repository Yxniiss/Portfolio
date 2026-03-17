<script setup>
import SectionTitle from '../components/SectionTitle.vue'
</script>

<template>
  <section id="contact" class="contact-section">
    <SectionTitle title="Contact" subtitle="On en discute ?" />
    
    <div class="contact-container reveal">
      <div class="contact-content">
        <h3>Travaillons ensemble</h3>
        <p>N'hésitez pas à me contacter pour discuter de vos projets ou d'une opportunité d'alternance.</p>
        
        <div class="contact-methods">
          <a href="mailto:yanis.drif@efrei.net" class="contact-method">
            <div class="icon">✉️</div>
            <div class="method-details">
              <span>Email</span>
              <p>yanis.drif@efrei.net</p>
            </div>
          </a>

          <div class="social-links">
            <a href="https://www.linkedin.com/in/yanis-drif/" target="_blank" class="social-link">LinkedIn</a>
            <a href="https://github.com/Yxniiss" target="_blank" class="social-link">GitHub</a>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.contact-container {
  max-width: 600px;
  margin: 0 auto;
  text-align: center;
}

h3 {
  font-size: 2rem;
  margin-bottom: 16px;
}

.contact-content p {
  font-size: 1.1rem;
  color: var(--text-secondary);
  margin-bottom: 40px;
}

.contact-methods {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 24px;
}

.contact-method {
  display: flex;
  align-items: center;
  gap: 20px;
  padding: 24px 40px;
  background-color: var(--white);
  border-radius: 16px;
  border: 1px solid var(--border-color);
  transition: var(--transition);
  width: 100%;
  max-width: 400px;
}

.contact-method:hover {
  border-color: var(--accent-color);
  transform: translateY(-5px);
  box-shadow: var(--shadow-md);
}

.icon {
  font-size: 1.5rem;
}

.method-details {
  text-align: left;
}

.method-details span {
  font-size: 0.8rem;
  text-transform: uppercase;
  font-weight: 700;
  color: var(--accent-color);
  display: block;
}

.method-details p {
  font-size: 1.1rem;
  font-weight: 600;
  color: var(--text-primary);
  margin-bottom: 0;
}

.social-links {
  display: flex;
  justify-content: center;
  gap: 30px;
  margin-top: 30px;
}

.social-link {
  font-weight: 700;
  color: var(--text-primary);
  border-bottom: 2px solid var(--accent-color);
  padding-bottom: 4px;
}
</style>
