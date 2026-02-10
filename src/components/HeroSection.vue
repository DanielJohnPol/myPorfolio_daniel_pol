<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue';

const scrollOpacity = ref(1);

const roles = [
  'Data Engineer',
  'Automation Specialist',
  'AI Solutions Architect',
  'Pipeline Builder'
];

const currentText = ref('');
const currentRoleIndex = ref(0);
const isDeleting = ref(false);

let timeoutId: ReturnType<typeof setTimeout> | undefined;

const typeSpeed = 80;
const deleteSpeed = 40;
const pauseBeforeDelete = 2000;
const pauseBeforeType = 400;

const tick = () => {
  const fullText = roles[currentRoleIndex.value] ?? '';

  if (!isDeleting.value) {
    currentText.value = fullText.substring(0, currentText.value.length + 1);
    
    if (currentText.value === fullText) {
      timeoutId = setTimeout(() => {
        isDeleting.value = true;
        tick();
      }, pauseBeforeDelete);
      return;
    }
    timeoutId = setTimeout(tick, typeSpeed);
  } else {
    currentText.value = fullText.substring(0, currentText.value.length - 1);
    
    if (currentText.value === '') {
      isDeleting.value = false;
      currentRoleIndex.value = (currentRoleIndex.value + 1) % roles.length;
      timeoutId = setTimeout(tick, pauseBeforeType);
      return;
    }
    timeoutId = setTimeout(tick, deleteSpeed);
  }
};

const onScroll = () => {
  scrollOpacity.value = Math.max(0, 1 - window.scrollY / 300);
};

onMounted(() => {
  timeoutId = setTimeout(tick, 500);
  window.addEventListener('scroll', onScroll);
});

onUnmounted(() => {
  if (timeoutId) clearTimeout(timeoutId);
  window.removeEventListener('scroll', onScroll);
});
</script>

<template>
  <section class="hero-section">
    <div class="hero-particles">
      <div class="particle" v-for="n in 6" :key="n" :style="{ animationDelay: `${n * 0.8}s`, left: `${n * 15}%`, top: `${(n * 23) % 100}%` }"></div>
    </div>
    <div class="glow-orb glow-1"></div>
    <div class="glow-orb glow-2"></div>
    <div class="container hero-container">
      <div class="hero-content animate-fade-in">
        <span class="greeting">Hello, I'm</span>
        <h1 class="name">Daniel John Pol</h1>
        <h2 class="role">
          <span class="gradient-text typewriter">{{ currentText }}<span class="cursor">|</span></span>
        </h2>
        <p class="tagline">
          Transforming complex data challenges into streamlined, automated solutions.
          I build scalable pipelines and intelligent workflows that drive business impact.
        </p>
        <div class="cta-group">
          <a href="#projects" class="btn btn-primary">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="3" width="18" height="18" rx="2" ry="2"></rect><line x1="3" y1="9" x2="21" y2="9"></line><line x1="9" y1="21" x2="9" y2="9"></line></svg>
            View Projects
          </a>
          <a href="/resume.pdf" target="_blank" class="btn btn-secondary">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"></path><polyline points="7 10 12 15 17 10"></polyline><line x1="12" y1="15" x2="12" y2="3"></line></svg>
            Download Resume
          </a>
        </div>
        <div class="social-strip">
          <a href="https://www.linkedin.com/in/daniel-john-pol-2b2336149/" target="_blank" rel="noopener noreferrer" aria-label="LinkedIn" class="social-icon">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor"><path d="M20.447 20.452h-3.554v-5.569c0-1.328-.027-3.037-1.852-3.037-1.853 0-2.136 1.445-2.136 2.939v5.667H9.351V9h3.414v1.561h.046c.477-.9 1.637-1.85 3.37-1.85 3.601 0 4.267 2.37 4.267 5.455v6.286zM5.337 7.433c-1.144 0-2.063-.926-2.063-2.065 0-1.138.92-2.063 2.063-2.063 1.14 0 2.064.925 2.064 2.063 0 1.139-.925 2.065-2.064 2.065zm1.782 13.019H3.555V9h3.564v11.452zM22.225 0H1.771C.792 0 0 .774 0 1.729v20.542C0 23.227.792 24 1.771 24h20.451C23.2 24 24 23.227 24 22.271V1.729C24 .774 23.2 0 22.222 0h.003z"/></svg>
          </a>
          <a href="https://github.com/DanielJohnPol" target="_blank" rel="noopener noreferrer" aria-label="GitHub" class="social-icon">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor"><path d="M12 0c-6.626 0-12 5.373-12 12 0 5.302 3.438 9.8 8.207 11.387.599.111.793-.261.793-.577v-2.234c-3.338.726-4.033-1.416-4.033-1.416-.546-1.387-1.333-1.756-1.333-1.756-1.089-.745.083-.729.083-.729 1.205.084 1.839 1.237 1.839 1.237 1.07 1.834 2.807 1.304 3.492.997.107-.775.418-1.305.762-1.604-2.665-.305-5.467-1.334-5.467-5.931 0-1.311.469-2.381 1.236-3.221-.124-.303-.535-1.524.117-3.176 0 0 1.008-.322 3.301 1.23.957-.266 1.983-.399 3.003-.404 1.02.005 2.047.138 3.006.404 2.291-1.552 3.297-1.23 3.297-1.23.653 1.653.242 2.874.118 3.176.77.84 1.235 1.911 1.235 3.221 0 4.609-2.807 5.624-5.479 5.921.43.372.823 1.102.823 2.222v3.293c0 .319.192.694.801.576 4.765-1.589 8.199-6.086 8.199-11.386 0-6.627-5.373-12-12-12z"/></svg>
          </a>
        </div>
      </div>
      
      <div class="hero-image-wrapper animate-fade-in" style="animation-delay: 0.3s;">
        <div class="image-container">
          <div class="image-backdrop"></div>
          <div class="image-ring"></div>
          <img src="/profile.jpg" alt="Daniel John Pol - Data Engineer" class="profile-pic" width="300" height="360" />
        </div>
      </div>
    </div>

    <div class="scroll-indicator" :style="{ opacity: scrollOpacity }">
      <div class="mouse">
        <div class="wheel"></div>
      </div>
      <span>Scroll</span>
    </div>
  </section>
</template>

<style scoped>
.hero-section {
  min-height: 100vh;
  display: flex;
  align-items: center;
  position: relative;
  overflow: hidden;
  padding-top: 5rem;
}

/* Floating Particles */
.hero-particles {
  position: absolute;
  inset: 0;
  pointer-events: none;
  overflow: hidden;
}

.particle {
  position: absolute;
  width: 4px;
  height: 4px;
  background: var(--accent-color);
  border-radius: 50%;
  opacity: 0.3;
  animation: float 12s ease-in-out infinite;
}

@keyframes float {
  0%, 100% { transform: translateY(0) translateX(0); opacity: 0.2; }
  25% { transform: translateY(-40px) translateX(20px); opacity: 0.5; }
  50% { transform: translateY(-80px) translateX(-10px); opacity: 0.3; }
  75% { transform: translateY(-40px) translateX(30px); opacity: 0.4; }
}

/* Background Glows */
.glow-orb {
  position: absolute;
  border-radius: 50%;
  filter: blur(100px);
  z-index: -1;
  pointer-events: none;
}

.glow-1 {
  top: -15%;
  right: -5%;
  width: 500px;
  height: 500px;
  background: rgba(96, 165, 250, 0.1);
}

.glow-2 {
  bottom: 0;
  left: -10%;
  width: 400px;
  height: 400px;
  background: rgba(129, 140, 248, 0.07);
}

.hero-container {
  display: grid;
  grid-template-columns: 1.1fr 0.9fr;
  gap: 4rem;
  align-items: center;
}

/* Text Content */
.hero-content {
  text-align: left;
  z-index: 1;
}

.greeting {
  font-size: 1.1rem;
  color: var(--accent-color);
  font-weight: 600;
  margin-bottom: 0.75rem;
  display: block;
  font-family: var(--font-mono);
  letter-spacing: 0.05em;
}

.name {
  font-size: clamp(2.75rem, 5vw, 4.25rem);
  font-weight: 800;
  margin-bottom: 0.75rem;
  line-height: 1.1;
  letter-spacing: -0.03em;
  color: #fff;
}

.role {
  font-size: clamp(1.25rem, 2.5vw, 2rem);
  color: var(--text-secondary);
  font-weight: 600;
  margin-bottom: 1.5rem;
  line-height: 1.4;
  min-height: 2.8rem;
}

/* Typewriter */
.typewriter {
  font-family: var(--font-mono);
  letter-spacing: -0.01em;
}

.cursor {
  display: inline-block;
  margin-left: 2px;
  animation: blink 1s step-end infinite;
  font-weight: 300;
  color: var(--accent-color);
}

@keyframes blink {
  0%, 100% { opacity: 1; }
  50% { opacity: 0; }
}

.tagline {
  font-size: 1.05rem;
  max-width: 520px;
  margin-bottom: 2.5rem;
  color: var(--text-secondary);
  line-height: 1.8;
}

.cta-group {
  display: flex;
  gap: 1rem;
  margin-bottom: 2.5rem;
}

/* Social Strip */
.social-strip {
  display: flex;
  gap: 1rem;
}

.social-icon {
  width: 42px;
  height: 42px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.04);
  border: 1px solid rgba(255, 255, 255, 0.08);
  color: var(--text-secondary);
  transition: all 0.3s ease;
}

.social-icon:hover {
  color: var(--accent-color);
  background: rgba(96, 165, 250, 0.1);
  border-color: rgba(96, 165, 250, 0.3);
  transform: translateY(-3px);
}

/* Image Styling */
.hero-image-wrapper {
  display: flex;
  justify-content: center;
  align-items: center;
  position: relative;
}

.image-container {
  position: relative;
  width: 380px;
  max-width: 100%;
  aspect-ratio: 1;
  display: flex;
  justify-content: center;
  align-items: center;
}

.image-backdrop {
  position: absolute;
  inset: 30px;
  border-radius: 30% 70% 70% 30% / 30% 30% 70% 70%;
  background: linear-gradient(135deg, var(--accent-color), #818cf8);
  opacity: 0.15;
  filter: blur(30px);
  animation: morph 10s ease-in-out infinite;
  z-index: 0;
}

.image-ring {
  position: absolute;
  inset: 10px;
  border-radius: 30% 70% 70% 30% / 30% 30% 70% 70%;
  border: 1px solid rgba(96, 165, 250, 0.15);
  animation: morph 10s ease-in-out infinite reverse;
  z-index: 0;
}

.profile-pic {
  width: 300px;
  height: 360px;
  object-fit: cover;
  border-radius: 20%;
  position: relative;
  z-index: 10;
  border: 2px solid rgba(255, 255, 255, 0.08);
  box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.6);
  transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
}

.profile-pic:hover {
  transform: scale(1.03) rotate(1deg);
  border-color: rgba(96, 165, 250, 0.3);
  box-shadow: 0 25px 60px -12px rgba(96, 165, 250, 0.15);
}

/* Scroll Indicator */
.scroll-indicator {
  position: absolute;
  bottom: 2rem;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.5rem;
  color: var(--text-secondary);
  font-size: 0.75rem;
  font-weight: 500;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  animation: bobbing 2s ease-in-out infinite;
}

.mouse {
  width: 22px;
  height: 34px;
  border-radius: 11px;
  border: 2px solid rgba(148, 163, 184, 0.3);
  position: relative;
}

.wheel {
  width: 3px;
  height: 8px;
  background: var(--accent-color);
  border-radius: 2px;
  position: absolute;
  top: 6px;
  left: 50%;
  transform: translateX(-50%);
  animation: scrollWheel 2s ease-in-out infinite;
}

@keyframes scrollWheel {
  0% { opacity: 1; transform: translateX(-50%) translateY(0); }
  100% { opacity: 0; transform: translateX(-50%) translateY(12px); }
}

@keyframes bobbing {
  0%, 100% { transform: translateX(-50%) translateY(0); }
  50% { transform: translateX(-50%) translateY(6px); }
}

@keyframes morph {
  0% { border-radius: 30% 70% 70% 30% / 30% 30% 70% 70%; }
  50% { border-radius: 70% 30% 30% 70% / 70% 70% 30% 30%; }
  100% { border-radius: 30% 70% 70% 30% / 30% 30% 70% 70%; }
}

/* Responsiveness */
@media (max-width: 960px) {
  .hero-container {
    grid-template-columns: 1fr;
    text-align: center;
    gap: 2.5rem;
    padding-top: 2rem;
  }
  
  .hero-content {
    order: 2;
    display: flex;
    flex-direction: column;
    align-items: center;
  }
  
  .hero-image-wrapper {
    order: 1;
  }
  
  .tagline {
    margin-left: auto;
    margin-right: auto;
  }
  
  .cta-group {
    justify-content: center;
  }

  .social-strip {
    justify-content: center;
  }

  .image-container {
    width: 260px;
  }
  
  .profile-pic {
    width: 240px;
    height: 280px;
  }

  .scroll-indicator {
    display: none;
  }
}
</style>
