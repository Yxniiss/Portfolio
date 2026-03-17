<template>
  <footer class="footer">
    <div class="footer-container">
      <div class="footer-content">
        <div class="footer-logo">Yanis Drif<span>.</span></div>
        <p>Développeur Web / Full-Stack</p>
        <div class="footer-social">
          <a href="https://github.com/Yxniiss" target="_blank">GitHub</a>
          <a href="https://www.linkedin.com/in/yanis-drif" target="_blank">LinkedIn</a>
        </div>
      </div>
      <div class="footer-bottom">
        <p>&copy; {{ new Date().getFullYear() }} Yanis Drif. Tous droits réservés.</p>
        <p>Conçu avec passion par un futur expert.</p>
      </div>
    </div>
  </footer>
</template>

<style scoped>
.footer {
  background-color: var(--white);
  padding: 60px 0 30px;
  border-top: 1px solid var(--border-color);
}

.footer-container {
  max-width: var(--max-width);
  margin: 0 auto;
  padding: 0 20px;
}

.footer-content {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  margin-bottom: 40px;
}

.footer-logo {
  font-size: 2rem;
  font-weight: 800;
  margin-bottom: 10px;
}

.footer-logo span {
  color: var(--accent-color);
}

.footer-content p {
  color: var(--text-secondary);
  font-weight: 500;
  margin-bottom: 20px;
}

.footer-social {
  display: flex;
  gap: 30px;
}

.footer-social a {
  font-weight: 700;
  font-size: 0.9rem;
  color: var(--text-primary);
}

.footer-bottom {
  border-top: 1px solid var(--border-color);
  padding-top: 30px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  color: var(--text-secondary);
  font-size: 0.85rem;
}

@media (max-width: 768px) {
  .footer-bottom {
    flex-direction: column;
    gap: 10px;
    text-align: center;
  }
}
</style>
