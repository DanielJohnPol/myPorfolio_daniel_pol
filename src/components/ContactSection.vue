<script setup lang="ts">
import { ref } from 'vue';

const copied = ref(false);
const email = 'dpol5394@gmail.com';

const copyEmail = () => {
  navigator.clipboard.writeText(email);
  copied.value = true;
  setTimeout(() => { copied.value = false; }, 2000);
};
</script>

<template>
  <section id="contact" class="section contact-section">
    <div class="container text-center">
      <div class="reveal-on-scroll">
        <span class="section-label" style="justify-content: center;">Get in Touch</span>
        <h2>Let's build something <span class="gradient-text">scalable</span> together.</h2>
        <p class="contact-desc">I'm always open to discussing new projects, creative ideas, or opportunities to be part of your vision.</p>
      </div>
      
      <div class="contact-actions reveal-on-scroll reveal-delay-1">
        <a href="mailto:dpol5394@gmail.com" class="contact-card primary-card" aria-label="Send email to Daniel">
          <div class="card-icon">
            <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"></path><polyline points="22,6 12,13 2,6"></polyline></svg>
          </div>
          <span class="card-label">Email</span>
          <span class="card-value">{{ email }}</span>
        </a>

        <a href="tel:09939591045" class="contact-card" aria-label="Call Daniel">
          <div class="card-icon phone">
            <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72 12.84 12.84 0 0 0 .7 2.81 2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45 12.84 12.84 0 0 0 2.81.7A2 2 0 0 1 22 16.92z"></path></svg>
          </div>
          <span class="card-label">Phone</span>
          <span class="card-value">09939591045</span>
        </a>

        <a href="https://www.linkedin.com/in/daniel-john-pol-2b2336149/" target="_blank" rel="noopener noreferrer" class="contact-card" aria-label="View LinkedIn profile">
          <div class="card-icon linkedin">
            <svg width="22" height="22" viewBox="0 0 24 24" fill="currentColor"><path d="M20.447 20.452h-3.554v-5.569c0-1.328-.027-3.037-1.852-3.037-1.853 0-2.136 1.445-2.136 2.939v5.667H9.351V9h3.414v1.561h.046c.477-.9 1.637-1.85 3.37-1.85 3.601 0 4.267 2.37 4.267 5.455v6.286zM5.337 7.433c-1.144 0-2.063-.926-2.063-2.065 0-1.138.92-2.063 2.063-2.063 1.14 0 2.064.925 2.064 2.063 0 1.139-.925 2.065-2.064 2.065zm1.782 13.019H3.555V9h3.564v11.452zM22.225 0H1.771C.792 0 0 .774 0 1.729v20.542C0 23.227.792 24 1.771 24h20.451C23.2 24 24 23.227 24 22.271V1.729C24 .774 23.2 0 22.222 0h.003z"/></svg>
          </div>
          <span class="card-label">LinkedIn</span>
          <span class="card-value">Daniel John Pol</span>
        </a>

        <a href="https://github.com/DanielJohnPol" target="_blank" rel="noopener noreferrer" class="contact-card" aria-label="View GitHub profile">
          <div class="card-icon github">
            <svg width="22" height="22" viewBox="0 0 24 24" fill="currentColor"><path d="M12 0c-6.626 0-12 5.373-12 12 0 5.302 3.438 9.8 8.207 11.387.599.111.793-.261.793-.577v-2.234c-3.338.726-4.033-1.416-4.033-1.416-.546-1.387-1.333-1.756-1.333-1.756-1.089-.745.083-.729.083-.729 1.205.084 1.839 1.237 1.839 1.237 1.07 1.834 2.807 1.304 3.492.997.107-.775.418-1.305.762-1.604-2.665-.305-5.467-1.334-5.467-5.931 0-1.311.469-2.381 1.236-3.221-.124-.303-.535-1.524.117-3.176 0 0 1.008-.322 3.301 1.23.957-.266 1.983-.399 3.003-.404 1.02.005 2.047.138 3.006.404 2.291-1.552 3.297-1.23 3.297-1.23.653 1.653.242 2.874.118 3.176.77.84 1.235 1.911 1.235 3.221 0 4.609-2.807 5.624-5.479 5.921.43.372.823 1.102.823 2.222v3.293c0 .319.192.694.801.576 4.765-1.589 8.199-6.086 8.199-11.386 0-6.627-5.373-12-12-12z"/></svg>
          </div>
          <span class="card-label">GitHub</span>
          <span class="card-value">DanielJohnPol</span>
        </a>

        <a href="/resume.pdf" target="_blank" rel="noopener noreferrer" class="contact-card resume-card" aria-label="Download resume PDF">
          <div class="card-icon resume">
            <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"></path><polyline points="14 2 14 8 20 8"></polyline><line x1="16" y1="13" x2="8" y2="13"></line><line x1="16" y1="17" x2="8" y2="17"></line><polyline points="10 9 9 9 8 9"></polyline></svg>
          </div>
          <span class="card-label">Resume</span>
          <span class="card-value">Download PDF</span>
        </a>
      </div>

      <button class="copy-email reveal-on-scroll reveal-delay-2" @click="copyEmail" aria-label="Copy email address to clipboard">
        {{ copied ? '✓ Copied!' : '📋 Copy Email Address' }}
      </button>

      <footer class="footer reveal-on-scroll reveal-delay-3">
        <p>&copy; 2026 Daniel John S. Pol. Built with <a href="https://github.com/DanielJohnPol" target="_blank" rel="noopener noreferrer" class="footer-link">Vue & TypeScript</a>.</p>
      </footer>
    </div>
  </section>
</template>

<style scoped>
.contact-section {
  padding: 7rem 0 2rem;
  background: radial-gradient(ellipse 800px 600px at 50% 100%, rgba(96, 165, 250, 0.06), transparent);
}

.contact-desc {
  max-width: 560px;
  margin: 0 auto 3rem;
  color: var(--text-secondary);
  font-size: 1.05rem;
}

.contact-actions {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
  gap: 1rem;
  max-width: 900px;
  margin: 0 auto 2rem;
}

.contact-card {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.75rem;
  padding: 2rem 1rem;
  background: rgba(17, 24, 39, 0.5);
  border: 1px solid var(--border-color);
  border-radius: var(--radius-lg);
  color: var(--text-primary);
  text-decoration: none;
  transition: all 0.35s ease;
}

.contact-card:hover {
  transform: translateY(-4px);
  border-color: rgba(96, 165, 250, 0.2);
  box-shadow: var(--shadow-glow);
}

/* Per-card hover colors (Fix 15) */
.contact-card:has(.phone):hover { border-color: rgba(52, 211, 153, 0.3); box-shadow: 0 0 25px rgba(52, 211, 153, 0.1); }
.contact-card:has(.linkedin):hover { border-color: rgba(10, 102, 194, 0.3); box-shadow: 0 0 25px rgba(10, 102, 194, 0.1); }
.contact-card:has(.github):hover { border-color: rgba(255, 255, 255, 0.15); box-shadow: 0 0 25px rgba(255, 255, 255, 0.05); }
.contact-card:has(.resume):hover { border-color: rgba(251, 191, 36, 0.3); box-shadow: 0 0 25px rgba(251, 191, 36, 0.1); }
.resume-card:hover { border-color: rgba(251, 191, 36, 0.3); box-shadow: 0 0 25px rgba(251, 191, 36, 0.1); }

.primary-card {
  border-color: rgba(96, 165, 250, 0.15);
}

.card-icon {
  width: 48px;
  height: 48px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 50%;
  background: rgba(96, 165, 250, 0.1);
  color: var(--accent-color);
}

.card-icon.phone { background: rgba(52, 211, 153, 0.1); color: #34d399; }
.card-icon.linkedin { background: rgba(10, 102, 194, 0.1); color: #0A66C2; }
.card-icon.github { background: rgba(255, 255, 255, 0.05); color: var(--text-primary); }
.card-icon.resume { background: rgba(251, 191, 36, 0.1); color: #fbbf24; }

.card-label {
  font-size: 0.7rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.1em;
  color: var(--text-secondary);
}

.card-value {
  font-size: 0.8rem;
  font-weight: 500;
  color: var(--text-primary);
  word-break: break-all;
  text-align: center;
}

.copy-email {
  background: rgba(255, 255, 255, 0.04);
  border: 1px solid rgba(255, 255, 255, 0.08);
  color: var(--text-secondary);
  padding: 0.625rem 1.5rem;
  border-radius: 9999px;
  font-size: 0.8rem;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.3s ease;
  font-family: var(--font-main);
  margin-bottom: 3rem;
}

.copy-email:hover {
  background: rgba(96, 165, 250, 0.08);
  color: var(--accent-color);
  border-color: rgba(96, 165, 250, 0.2);
}

.footer {
  border-top: 1px solid var(--border-color);
  padding-top: 2rem;
}

.footer p {
  font-size: 0.8rem;
  color: var(--text-secondary);
  margin-bottom: 0;
}

.footer-link {
  color: var(--accent-color);
  text-decoration: none;
  transition: opacity 0.2s ease;
}

.footer-link:hover {
  opacity: 0.8;
}

@media (max-width: 768px) {
  .contact-actions {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 480px) {
  .contact-actions {
    grid-template-columns: 1fr;
  }
}
</style>
