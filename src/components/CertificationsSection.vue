<script setup lang="ts">
const certifications = [
  { name: "Google Data Analyst Professional Certificate", issuer: "Google", color: "#4285F4" },
  { name: "Data Engineering on AWS", issuer: "DeepLearning.AI", color: "#FF6F00" },
  { name: "Marketing Analytics Professional Certificate", issuer: "Meta", color: "#1877F2" },
  { name: "Data Scientist with Python", issuer: "DataCamp", color: "#05192D" }
];
</script>

<template>
  <section id="certifications" class="section certifications-section">
    <div class="container">
      <div class="text-center reveal-on-scroll">
        <span class="section-label" style="justify-content: center;">Credentials</span>
        <h2>Certifications</h2>
      </div>
      <div class="cert-grid">
        <div v-for="(cert, index) in certifications" :key="cert.name" class="cert-card reveal-on-scroll" :class="`reveal-delay-${index + 1}`" :style="{ borderLeftColor: cert.color }">
          <div class="cert-check">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M22 11.08V12a10 10 0 1 1-5.93-9.14"></path><polyline points="22 4 12 14.01 9 11.01"></polyline></svg>
          </div>
          <div class="cert-info">
            <span class="cert-title">{{ cert.name }}</span>
            <span class="cert-issuer">{{ cert.issuer }}</span>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.certifications-section {
  background: var(--bg-secondary);
  border-top: 1px solid var(--border-color);
  border-bottom: 1px solid var(--border-color);
}

.cert-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 1.25rem;
  padding-top: 3rem;
  max-width: 900px;
  margin: 0 auto;
}

.cert-card {
  background: rgba(17, 24, 39, 0.5);
  padding: 1.5rem;
  border-radius: var(--radius-md);
  display: flex;
  align-items: center;
  gap: 1rem;
  transition: all 0.3s ease;
  border: 1px solid var(--border-color);
  border-left: 3px solid var(--accent-color);
}

.cert-card:hover {
  transform: translateY(-3px);
  border-color: rgba(96, 165, 250, 0.2);
  box-shadow: var(--shadow-glow);
}

.cert-check {
  width: 40px;
  height: 40px;
  min-width: 40px;
  background: rgba(96, 165, 250, 0.1);
  color: var(--accent-color);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
}

.cert-check svg {
  width: 20px;
  height: 20px;
}

.cert-info {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}

.cert-title {
  color: var(--text-primary);
  font-weight: 600;
  font-size: 0.9rem;
  line-height: 1.3;
}

.cert-issuer {
  color: var(--accent-color);
  font-size: 0.75rem;
  font-weight: 500;
  letter-spacing: 0.02em;
}

@media (max-width: 640px) {
  .cert-grid {
    grid-template-columns: 1fr;
  }
}
</style>
